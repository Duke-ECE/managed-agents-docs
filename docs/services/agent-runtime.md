# agent-runtime

TypeScript (Node 22) gRPC server hosting agent sessions. Each session
embeds a pi agent (`@earendil-works/pi-agent-core` + `pi-ai`) pointed at
any OpenAI-compatible LLM endpoint.

## What it serves

`runtime.v1.AgentService`: `CreateSession` (adopts the session-manager's
`session_id` when provided), `SetSessionPermission`, `EndSession`,
`ListSessions`, and server-streaming `Chat`.

Chat stream events (translated 1:1 by the backend into SSE):
`text_delta`, `tool_call`, `tool_result`, `error`, `done` (with token
usage). A second concurrent turn on one session → `FAILED_PRECONDITION`.

## Sessions

Live sessions are in-memory (`sess-<hex>` ids, cap `MAX_SESSIONS`, idle
reaper every minute over `SESSION_TTL_MINUTES`) — a hydratable cache
over the durable state owned by session-manager (see write-through and
hydration below). Ownership is enforced in memory too (defense in
depth).

## Turn write-through

After each **completed** Chat turn, `SessionClient`
(`src/session-client.ts`, formerly `SessionWriter`) calls
`session.v1.AppendTurn` with the user message, aggregated assistant text,
and tool events (`x-service-token` metadata). Fire-and-log: failures
warn but never fail or delay the chat. Errored/aborted turns and client
disconnects skip the append. Disabled when `SESSION_MANAGER_ADDR` is unset.
Completed turns also record the current system prompt (when it changes) and
the frozen LLM configuration as `system` and `config` transcript records.
Each record carries an RFC 3339 event time: the system/config/user records use
the request start, the assistant record uses turn completion, and tool
call/result records use their execution start and completion.

## Project attachments

`ChatRequest.attachments` (protos `v0.17.0`) carries
`{name, path, size}` references for files the gateway imported into the
project before the turn. The runtime appends the structured references to the
model prompt so the agent can read the resolved sandbox paths with its tools,
and records the same list on the user transcript payload. The user message
text stays separate for display and title generation; attachment metadata never
replaces the chat text. Hydration restores persisted attachment objects (and
legacy path strings) to older history. Requests without attachments behave
unchanged, and metadata outside `/workspace/uploads/` or containing traversal
segments is rejected before the session lookup.

## Session titles

After the first completed Chat turn of a session that began empty, the runtime
makes one detached one-shot title request seeded with that turn's user message,
sanitizes the result, and reports it through `session.v1.SetTitle`. Failures
warn and never affect the chat; the current runtime makes one delayed retry.
The runtime reads the current platform title provider before each attempt
using `TITLE_PROVIDER_URL` and the dedicated
`TITLE_PROVIDER_SERVICE_TOKEN`. If lookup is disabled, the provider is
missing, or the lookup fails, titles use the session's own model. The chat
model, frozen session configuration, and transcript use `CreateSession.llm`. The title
request is not written into the conversation and does not affect the model's
context.

## Workspace instructions and tool definitions

At the start of each turn, inside the same workspace task lease that owns the
turn, the runtime reads the root `/workspace/AGENTS.md` through the managed
read-only tool path. The first turn may wake the workspace during this read.
The file is read each turn so edits made by tools take effect; retention is
bounded to 64 KiB with UTF-8-safe truncation, and the content is injected as an
escaped `<workspace_instructions>` section of the request's system prompt
without changing durable conversation messages. Read failures are recorded as
context states (missing, unavailable, truncated, empty) and never fabricate
instructions. When the runtime has no workspace read capability it does not
attempt the read.

The runtime records the instruction state as a `role: "instructions"`
transcript record when it changes, and the model-facing tool declarations
(name, description, parameter JSON Schema) as a `role: "tools"` record when
they change. These context records are consumed by the web turn process and
Trajectory view; they are not chat content.

## Hydration

When `CreateSession` carries a caller-provided `session_id` and no live
in-memory session exists, the runtime fetches the durable transcript via
token-only `session.v1.GetTranscript` (5s deadline) and `src/hydrate.ts`
maps it into pi messages that seed the new agent's
`initialState.messages`: user/assistant text is restored faithfully;
`tool_call` + `tool_result` pairs are rebuilt as an assistant toolCall
message plus a toolResult message linked by synthetic `hydrated-<seq>`
ids; usage is zeroed. Fail-open: any error starts the session with empty
history. Sessions thus survive runtime restarts and TTL eviction;
disabled when `SESSION_MANAGER_ADDR` is unset.

## LLM config resolution

Per-request `llm.{api_key, base_url, model}` wins per-field over the env
fallback (`LLM_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL`). With no key
anywhere, Chat emits an `error` event ("LLM is not configured").

## Tools

The runtime sends `read`, `write`, `bash`, and `edit` calls to the
sandbox manager's `sandbox.v3.SessionSandboxService` when
`SANDBOX_MANAGER_ADDR` is configured. Tool calls for the same session share
a CubeSandbox workspace during the bounded development pilot. An unset
address uses `NullExecutor` and reports that tool execution is unavailable.

`CreateSession` and `SetSessionPermission` accept `permission_mode`
(`read-only` or `workspace-write`; empty means `workspace-write`).
`read-only` keeps only the `read` tool from the agent template whitelist;
`bash` is disabled because its writes are not confined by a read-only mount.
`workspace-write` keeps the existing tool behavior. The runtime also adds a
request-time `fileAccess` system section describing the active mode, so the
model is told when tools are unavailable or restored. A live switch rebuilds
the tool set; an in-progress turn rejects it with `FAILED_PRECONDITION`.
Managed workspace tool calls use `WorkspaceLifecycleService.ExecuteWorkspaceTool`
under the turn's task lease and carry the same permission value.

The local Alibaba integration branch adds optional `SANDBOX_SERVICE_TOKEN`
support on ensure, execute and close RPCs. It is distinct from `SERVICE_TOKEN`
and from the provider API key. Unset preserves legacy Cube compatibility;
the authenticated Alibaba manager rejects absent/wrong tokens without fallback.
This client change was verified in a local Compose browser-to-Alibaba command
test under an explicit local-only CI exception, not a production rollout.

## Environment

| Var | Default | Notes |
|-----|---------|-------|
| `PORT` | `50052` | |
| `MAX_SESSIONS` | `20` | over-cap → `RESOURCE_EXHAUSTED` |
| `SESSION_TTL_MINUTES` | `30` | idle eviction |
| `LLM_API_KEY` | — | optional env fallback |
| `LLM_BASE_URL` | `https://api.openai.com/v1` | |
| `LLM_MODEL` | `gpt-4o-mini` | |
| `SESSION_MANAGER_ADDR` | — | unset = no write-through/hydration |
| `SANDBOX_MANAGER_ADDR` | — | sandbox manager gRPC address for session tools |
| `SERVICE_TOKEN` | — | `x-service-token` for AppendTurn/GetTranscript |

Quirks (documented in code): grpc-js needs `call.emit("error", err)`
instead of `call.destroy(err)` to deliver status; Google's
OpenAI-compatible endpoint requires `compat: { supportsStore: false }`.

Repo: [Duke-ECE/agent-runtime](https://github.com/Duke-ECE/agent-runtime)
