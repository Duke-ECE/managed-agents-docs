# sandbox-manager

Go 1.25 gRPC server (:50051) owning all sandbox pods in the cluster.
Itself stateless — sandbox state lives on pod labels and annotations.

## Kubernetes sandbox services

- **`sandbox.v1.SandboxManagerService`** — `CreateSandbox`/`DeleteSandbox`,
  ops/debug lifecycle (ids `sb-<hex>`, TTL reaper).
- **`sandbox.v2.SandboxExecutorService`** — one RPC, `Execute`: run a
  single tool call synchronously in an anonymous, **single-use** sandbox
  that is destroyed immediately after. This is the API the agent-runtime
  will consume.

## Session workspaces

The bounded CubeSandbox development pilot serves
[`sandbox.v3.SessionSandboxService`](../contracts). Calls for the same session
share a workspace. The pilot allows two active workspaces and uses a
30-minute workspace TTL. After an accepted session end or purge, the
backend requests workspace closure. Workspace cleanup remains best effort,
and tracking lost workspaces across manager restarts is a rollout gate.

## Alibaba adapter: verified local pilot, not a production rollout

An independent local feature branch adds an opt-in Alibaba Cloud Agent Sandbox
Express provider behind the same v3 contract. Local HTTP/TCP tests and an
authorized live `base` template smoke in `cn-hangzhou` passed on 2026-12-28:
create, bash, write, edit, read and delete, followed by an empty owned-instance
check. A subsequent explicitly authorized local-only CI exception enabled the
Compose pilot: browser chat with the DeepSeek test agent emitted a successful
`bash` tool result for `pwd` (`/workspace`), and ending the chat released the
instance. This is not a public release or production rollout.
It does not change the deployed Cube pilot. The data plane uses instance-specific
hostnames; a shared E2B gateway override failed live initialization.

`SANDBOX_PROVIDER=aliyun` selects a v3-only server without Kubernetes/Cube startup.
It requires `POLYAGENT_ALI_SANDBOX` (manager-only API key), `ALI_SANDBOX_OWNER`
(stable deployment label), `ALI_SANDBOX_TEMPLATE_ID`, and a distinct
`SANDBOX_SERVICE_TOKEN`. `ALI_SANDBOX_REGION` defaults to `cn-hangzhou`.
New sandboxes allow outbound Internet access by default; set
`ALI_SANDBOX_INTERNET_ACCESS=0` to disable it.
All RPCs require `authorization: Bearer <SANDBOX_SERVICE_TOKEN>`; keep the
plaintext gRPC listener private and do not publish its host port.

The bounded pilot allows one concurrent instance per manager replica, requests
a 300-second instance timeout, caps commands at 30 seconds, and does not prewarm,
renew or resume instances. API creation requests can allow Internet access
(deployment-controlled through `ALI_SANDBOX_INTERNET_ACCESS`, default enabled)
and inject no database/model credentials. An uncertain create blocks additional
creates. Failed initialization or uncertain command execution attempts deletion;
TTL remains the fallback. These limits are not a monetary spending cap.

Because SDK reconnect can renew an instance, this pilot only uses handles created
by the running process. Untracked owned instances block startup after restart
until expiry/cleanup. There is no durable recovery, distributed quota or immediate
cloud drain on shutdown. Use one manager and disposable sessions.

The private local deployment repository has a separate `compose.aliyun.yaml`
override and `aliyun` profile. Default startup remains tools-off. The override
requires explicitly selected compatible manager/runtime/backend images and a
separate internal token. One local end-to-end browser command passed; general
release/review remains pending. Start a new chat after changing the agent prompt
or after the fixed sandbox lifetime expires. End the chat to request cleanup;
closing the browser alone does not release it. Live smoke tests are opt-in and
billable, disabled in normal tests and CI, and must not retry creates blindly.

### Lifecycle administration in local Compose

The opt-in lifecycle stack exposes **Projects** (`/workspaces`) and **Sandbox**
(`/sandboxes`) in the PolyAgent sidebar to every signed-in user. Projects is
the project and chat directory. Each project shows its sandbox runtime state
and file-save state; the chat's Project panel exposes the per-session status
and lifecycle actions.

The **Sandbox** page is owner-scoped. It shows the signed-in user's sandbox
usage summary, their current running/sleeping/transitioning sandboxes, and
their own policy. Each row links back to its project in Projects or to a chat;
the page intentionally does not repeat an "all workspaces" project directory.
Users can edit sleep-when-idle, idle timeout, and sleep retention within the
deployment's ranges. Changes apply to newly created sandboxes; existing
sandboxes keep the policy revision they started with.

The page and CLI read the complete owner projection through
`GET /api/sandboxes/usage`, which the gateway builds from the manager's
`ListOwnedSandboxes` RPC (proto `v0.14.0`). Chat/project titles and aggregate
counts are added by the gateway; usage is not assembled from a paginated chat
page and does not fan out per session. Owner usage requires shared workspace
identity (`SANDBOX_WORKSPACE_SHARING=1`); status and policy remain available
without it.

The `admin` role is not a sandbox superuser. It only adds account/platform LLM
access management and platform LLM provider management. Deployment-wide
settings such as instance capacity, provider lease, archive timeout, quotas,
and user-policy bounds are deployment configuration, not an administrator
Sandbox page. The previous browser-facing `/api/admin/sandboxes` and
`/api/admin/workspace-policy` routes are removed. The deployment instance
limit defaults to **Unlimited** and counts creating, running, and sleeping
instances at allocation time. The earlier bounded pilot above remains a
separate profile.

Runtime tool execution uses the manager's workspace task lease
(`BeginWorkspaceTask` / `RenewWorkspaceTask` / `EndWorkspaceTask`). A
read-only `ExecuteWorkspaceTool(read)` failure (for example a missing
`/workspace/AGENTS.md` probe) returns `NotFound` without marking the task lease
uncertain, so the remaining tool calls in the same turn can proceed. Other tool
failures retain the lease fencing behavior.

Workspace and legacy session tool requests also carry an optional
`permission_mode`. A `read-only` request may execute only the read tool;
write, edit, and bash are rejected with `PERMISSION_DENIED` before the manager
touches the sandbox. An empty or `workspace-write` value preserves the
previous behavior.

## Project upload staging and import

When `WORKSPACE_UPLOAD_TOKEN` is set, the lifecycle manager also serves a
private HTTP staging API on port 50054. The gateway authenticates the browser
and proxies `/api/uploads*` to this service using that token plus the
authenticated owner header; the service is not published to browsers. Batch
metadata is stored under the required `WORKSPACE_UPLOAD_STATE_DIR` (a
persistent volume in local Compose; the image creates
`/var/lib/polyagent/uploads` but the environment variable must name it), and
staged file bytes use the existing workspace bucket
under `<workspace-prefix>incoming/<owner>/<batch>/<item>`.

The staging service enforces 200 files, 1 MiB per file, 100 MiB per batch,
a 24-hour TTL, and per-owner active/retained quotas. Its hourly sweep removes
expired staging metadata and blobs. A batch is unbound until the gateway
imports it with a session; deleting a bound batch returns `409`. Import acquires
the workspace task lease, stages files under a temporary directory beneath
`/workspace/uploads`, verifies sizes and SHA-256 digests, and publishes with
`renameat2(RENAME_NOREPLACE)` so a retry never overwrites an existing batch.
The existing save/release archive flow persists imported files. This staging
metadata is local to one manager replica, so the current implementation
requires a single manager replica; multi-replica deployment needs shared
batch metadata.

## The pool

A controller (5s tick) keeps `POOL_SIZE` warm sandboxes. Pod label
`pool` tracks the phase: `pending → ready → in-use → deleted`. On
startup, orphaned `in-use` pods are deleted (recovery). Pool pods run
`sleep infinity`; `Execute` claims a ready pod (up to 10s wait,
`RESOURCE_EXHAUSTED` at capacity) and always deletes it afterwards.

## Execute semantics

- Tools map to command prefixes (built-ins `shell` → `/bin/sh -c`,
  `python` → `python3 -c`); unknown tool → `InvalidArgument`.
- Timeout: `EXEC_TIMEOUT_SECONDS` (default 60, capped 300) →
  `DeadlineExceeded`.
- Output: stdout/stderr each truncated at `MAX_OUTPUT_BYTES`; non-zero
  exit is a result (`exit_code`), not a transport error.
- Exec transport: Kubernetes `pods/exec` SPDY.

## Isolation

Sandboxes run in namespace `pi-sandbox` with a default-deny
NetworkPolicy (ingress + egress) and `automountServiceAccountToken:
false`. The manager runs in `pi-sandbox-system`; its Role allows only
pods CRUD + `pods/exec` + `pods/log` in `pi-sandbox`.

## Environment

| Var | Default |
|-----|---------|
| `SANDBOX_NAMESPACE` | `pi-sandbox` |
| `DEFAULT_IMAGE` | `busybox:1.36` (stand-in sandbox-worker image) |
| `MAX_SANDBOXES` | `10` |
| `DEFAULT_TTL_SECONDS` | `900` |
| `POOL_SIZE` | `3` |
| `EXEC_TIMEOUT_SECONDS` | `60` |
| `MAX_OUTPUT_BYTES` | `1048576` |
| `TOOLS` | JSON tool→prefix map |

Repo: [Duke-ECE/sandbox-manager](https://github.com/Duke-ECE/sandbox-manager)
