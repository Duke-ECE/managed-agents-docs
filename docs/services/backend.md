# Backend (managed-agents-backend)

Go 1.25 + Gin. The thin HTTP→gRPC proxy: browser traffic (JSON + SSE)
becomes `session.v1.SessionService` and `runtime.v1.AgentService` calls.
Also owns auth, the platform default chat LLM provider, and the optional
title-generation provider.

Application developers should start with the [Developer Guide](../developers/)
and [API guide](../developers/api-guide). This page describes the backend's
internal behavior and service configuration.

## Endpoints

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/api/health` | no | Liveness |
| GET | `/api/message` | no | Demo payload (hostname, time) |
| GET | `/api/me` | yes | Caller profile: email, `can_use_platform_llm`, `is_admin` |
| POST | `/api/sessions` | yes | Create session (durable record + live agent) |
| GET | `/api/sessions` | yes | List the caller's sessions (session-manager) |
| GET | `/api/sessions/:id` | yes | One owner-scoped session record, including its permission preset |
| DELETE | `/api/sessions/:id` | yes | End session (session-manager first, runtime best-effort) |
| POST | `/api/sessions/:id/messages` | yes | Chat turn, SSE stream |
| GET | `/api/sessions/:id/messages` | yes | Transcript from session-manager |
| PATCH | `/api/sessions/:id/title` | yes | Rename an owned chat (session-manager owner path) |
| PATCH | `/api/sessions/:id/permission` | yes | Switch an active chat between `read-only` and `workspace-write`; `204` success |
| GET | `/api/workspaces` | yes | Owner workspace directory for the project picker |
| PATCH | `/api/workspaces/:id/title` | yes | Rename an owned project's display name; `204` success, `404` for a non-owned workspace |
| GET | `/api/sandboxes/usage` | yes | Owner-scoped sandbox usage and counts (requires shared workspace mode) |
| GET/PUT | `/api/sandboxes/policy` | yes | Owner-scoped user policy; deployment-owned fields stay manager configuration |
| GET | `/api/sessions/:id/workspace` | yes | Owner-scoped workspace state for a chat session |
| POST | `/api/sessions/:id/workspace/actions` | yes | Owner-scoped pause/resume/release action |
| GET | `/api/sessions/:id/workspace/operations/:op` | yes | Owner-scoped lifecycle operation status |
| POST | `/api/uploads` | yes | Create an owner-scoped upload batch manifest (gateway proxy to sandbox-manager staging) |
| GET | `/api/uploads/:id` | yes | Reconcile a batch's file upload state and expiry |
| PUT | `/api/uploads/:id/files/:fileID` | yes | Upload one file (1 MiB maximum) to the staged batch |
| DELETE | `/api/uploads/:id` | yes | Remove an unbound batch; a bound batch returns `409` |
| GET/POST/DELETE | `/api/admin/members` | admin | Whitelist CRUD (DELETE takes `/:email`) |
| GET/PUT/DELETE | `/api/admin/llm-providers/title` | admin | Read, save, or remove the optional title-generation provider; the API key is write-only |
| POST | `/api/sessions/:id/title/regenerate` | owner | Generate and persist a title from recent user messages using the configured title provider. Returns `{"title":"…"}`. |

Project display names are independent of workspace identity and chat titles.
The gateway stores owner-scoped overrides in the RLS-locked `workspace_titles`
table keyed by owner and workspace id; `GET /api/workspaces` and
`GET /api/sandboxes/usage` apply them, while session titles remain owned by
session-manager. Deploy
`20261229233500_workspace_titles.sql` before enabling project renaming. API
keys cannot call the `/api/workspaces` routes.

`POST /api/sessions` accepts `permission_mode` (`read-only` or
`workspace-write`; omitted or empty means `workspace-write`). The gateway
threads it to both the durable session-manager record and the runtime, and a
resume reuses the durable value. `PATCH /api/sessions/:id/permission` applies
the switch to the live runtime before persisting it; an ended session returns
`410`, and an in-progress turn returns an error instead of changing tools
mid-turn. `GET /api/sessions/:id` returns the owner's record, and list
responses include `permission_mode` for the permission chip.

Auth: Supabase JWT verified via JWKS
(`<SUPABASE_URL>/auth/v1/.well-known/jwks.json`); the JWT `sub` becomes
`user_id` and overrides any client-sent value. `SUPABASE_URL` unset →
open mode (local dev only, loud startup warning).

## Access model (team whitelist)

First-time OAuth sign-in may create an account, but the **platform
default LLM provider is gated** by the `team_members` table (RLS,
service-role only): a browser that sends no API key gets the default
injected only if its email is whitelisted — otherwise
`POST /api/sessions` answers 403 `platform LLM access not granted`.
User-supplied keys always pass. Members with `role='admin'` manage the
whitelist via `/api/admin/members`; the `internal/access/` slice owns
the rules, `internal/infrastructure/teammembers/` is the PostgREST
adapter. Open mode disables the gate.

The administrator role is limited to account/platform LLM access and platform
LLM provider management. It does not add Sandbox usage, user-policy, project,
or chat permissions; those routes remain owner-scoped for every signed-in
user, including administrators.

The web console retains email/password sign-in for existing accounts and offers
GitHub and Google OAuth. Google OAuth is enabled in Supabase and deployed in the frontend.
Supabase global signup stays enabled for first-time
OAuth users. The web console currently hides the email signup entry point.

gRPC→HTTP error mapping: `NOT_FOUND→404`, `PERMISSION_DENIED→403`,
`FAILED_PRECONDITION→410`, `RESOURCE_EXHAUSTED→429`, everything else→500.
A session-manager failure during creation is a 502 — never a silent
fallback to untracked sessions.

## Resume-on-404

When the runtime's `Chat` answers `NOT_FOUND` before any SSE frame (the
live session was lost to a runtime restart or TTL eviction), the backend
resumes instead of failing: it verifies ownership via session-manager
`GetSession`, refuses with 410 if the record is `ended` (ended is
terminal), re-creates the runtime session under the same id
(`ALREADY_EXISTS` from a concurrent resume is tolerated) — the runtime
hydrates from the durable transcript — and retries the turn once. A
mid-stream `NOT_FOUND` stays fatal. Domain errors gained
`KindFailedPrecondition`, mapped to HTTP 410.

## Default LLM provider

`internal/infrastructure/llmprovider` reads the active `purpose='chat'` row
from the Supabase `llm_providers` table via PostgREST (service key, 5-minute
cache, errors
not cached). When a session is created **without** a user API key, the
default config is injected into the runtime call. The key never reaches
the browser; the table is RLS-locked to the service role.

## Title-generation provider

`llm_providers` rows carry a `purpose` (`chat` or `title`), with the
`20261230051500_llm_provider_purpose.sql` migration preserving existing rows
as chat providers. The optional title provider is the `purpose='title'` row
(stored with `is_default=false`, so it can never become the chat default),
configured from Admin → LLM Access. `GET`, `PUT`, and `DELETE
/api/admin/llm-providers/title` are admin-only; reads return `base_url`,
`model`, `configured`, and `has_api_key` but never the API key. Creating a
provider requires an HTTPS Base URL and a key. An update without a key can
change the model while preserving the current key for the same Base URL.
Removing the provider restores the session-model fallback.

Before each title request and retry, the runtime reads the current provider
at `GET /internal/llm-providers/title`. The private route uses the dedicated
`TITLE_PROVIDER_SERVICE_TOKEN` and disables response caching. When the
provider is missing or unavailable, the runtime uses the session model. The provider receives only the user
message used to generate the title, not the rest of the conversation.

## Project uploads

The gateway owns upload authentication and chat orchestration; the
sandbox-manager's internal staging service owns the files, TTL, and import.
`WORKSPACE_UPLOAD_URL` points at that private service and
`WORKSPACE_UPLOAD_TOKEN` is the dedicated bearer secret shared with the
manager. When either is unset, `/api/uploads*` answers `503` and chat turns
without `upload_batch_id` behave as before.

The authenticated gateway injects the owner identity and proxies batch
creation, per-file upload, status, and cancellation. It never forwards user
credentials to the staging service and never sends its token, owner header,
OSS credentials, or file bytes to the browser. Batch manifests accept 200
files, 1 MiB per file, and 100 MiB per batch.

`POST /api/sessions/:id/messages` accepts an optional `upload_batch_id`. The
gateway verifies the owner, active session, and `workspace-write` permission,
imports the batch through the manager before opening the SSE stream, and sends
the structured `runtime.v1.ProjectAttachment` list in
`ChatRequest.attachments` (protos `v0.17.0`). An empty message with an upload
uses `List the uploaded project files.`. Import errors occur before the stream
opens so the composer can preserve its draft for retry. A read-only or ended
session is rejected with `409`; an already-bound batch cannot be deleted.

## Environment

The local Alibaba integration branch adds optional `SANDBOX_SERVICE_TOKEN` bearer
metadata to the dedicated `SANDBOX_MANAGER_ADDR` connection for session cleanup.
It replaces inherited authorization rather than forwarding browser credentials.
No token is sent on unrelated runtime/session-manager connections. Missing tokens
preserve legacy Cube behavior but are rejected by the Alibaba manager. Ownership
checks and successful durable end/purge still precede sandbox cleanup. These
changes are locally verified, not deployed.

| Var | Default | Notes |
|-----|---------|-------|
| `PORT` | `8080` | |
| `RUNTIME_ADDR` | `agent-runtime:50052` | lazy gRPC dial |
| `SESSION_MANAGER_ADDR` | `session-manager:50053` | unset = legacy runtime-backed sessions |
| `WORKSPACE_UPLOAD_URL` | — | private sandbox-manager upload service URL; unset disables uploads |
| `WORKSPACE_UPLOAD_TOKEN` | — | dedicated upload-service bearer secret; must match the manager |
| `SUPABASE_URL` | — | unset = auth disabled (open mode) |
| `SUPABASE_SERVICE_ROLE_KEY` | — | enables the default-provider feature (needs `SUPABASE_URL` too) |

Repo: [Duke-ECE/managed-agents-backend](https://github.com/Duke-ECE/managed-agents-backend)
