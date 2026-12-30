# Changelog

All notable changes to PolyAgent are documented here.

## 2026-12-30 — Upload files and folders into a project

- With `VITE_WORKSPACE_UPLOADS=1` and shared workspaces, the chat composer has
  an upload menu beside the Agent/Project/Permission controls. It supports
  multiple files and a folder (preserving relative paths), shows per-file
  upload progress and a count/size summary, and offers remove, remove-all, and
  retry-failed controls. Read Only and ended chats disable uploads with an
  explanation; the gateway enforces the same rule. A textless send with a
  ready batch uses `List the uploaded project files.`.
- Files are staged before Send through gateway-authenticated
  `/api/uploads*` routes backed by a private sandbox-manager staging service.
  Staging uses the existing workspace OSS bucket's `incoming/` prefix, a
  24-hour TTL, and per-owner quotas; imports happen under the workspace task
  lease before the model turn. Limits are 200 files, 1 MiB per file, and
  100 MiB per batch. Import verifies relative paths, sizes, and SHA-256 and
  publishes with no-overwrite semantics, so a retry cannot replace an existing
  batch.
- Protos `v0.17.0` adds `runtime.v1.ProjectAttachment {name, path, size}` and
  `ChatRequest.attachments`. The runtime gives the agent resolved file
  references and records the metadata on the saved user message; Chat and
  Trajectory render file chips, including after reload. An import failure
  before the SSE stream keeps the composer draft and staged files for retry.
- Staging metadata is local to one sandbox-manager replica in this release;
  multi-replica deployment needs shared metadata. The browser does not
  receive staging tokens, OSS credentials, or file bytes.

## 2026-12-30 — Title-generation LLM provider

- `llm_providers` rows now carry a `purpose` (`chat` or `title`), with the
  existing platform chat provider preserved as `purpose='chat'`.
  `20261230051500_llm_provider_purpose.sql` adds the column and a unique
  active-per-purpose index; the title provider is stored with
  `is_default=false` and is selected by purpose, so older backend queries
  cannot mistake it for the chat default.
- Admin → LLM Access can add, update, and remove an optional **Title
  generation provider** (Base URL, model, write-only API key). The API key is
  write-only key can be retained for model changes at the same HTTPS Base URL.
  Preview settings store only whether a key was entered.
- The runtime resolves the provider through a private, authenticated gateway
  lookup immediately before each title attempt. Removal takes effect on the
  next lookup, including a delayed retry. If lookup fails or the provider is
  absent, titles use the session model.
- The title provider receives only the user message used to generate the
  title, not the rest of the conversation, and its configuration never enters
  transcript or model context.

## 2026-12-30 — Consistent console dropdowns

- Console dropdowns now use a shared Radix-based `Select` instead of the
  browser's native `<select>`: the header theme menu, Sessions time range,
  composer Agent and Permission controls, Projects project picker, and LLM
  Access role pickers. Every popup uses the same rounded neutral surface,
  border, and shadow as the app's other menus, opens through a portal so table
  and card containers do not clip it, and marks the checked row with a neutral
  fill and a check mark instead of the native blue highlight.
- Menus near the composer open upward and stay within the viewport. Arrow-key
  opening, Escape dismissal, and mouse selection work on the new controls.

## 2026-12-30 — Trajectory role labels

- The read-only **Trajectory** view now labels each user prompt **You** and
  each assistant reply **Assistant**, using right/left Chat-style bubbles so
  the question and answer are distinguishable when a turn has no tool steps.

## 2026-12-30 — Per-chat Read Only and Project Write

- Chat now has a per-session file-access preset: **Read Only** or **Project
  Write**. The composer chip selects it for a new chat and switches it on an
  active chat; the durable value survives reload, and switching is disabled
  during a turn or after the chat ends. Read Only keeps only the inspection
  tool, while Project Write preserves the existing file and command tools.
- `session-manager` stores `permission_mode` on each session (migration
  `20261230010000_session_permission_mode.sql`, default `workspace-write`) and
  exposes `SetPermission`. The gateway accepts the mode on session creation,
  returns it from `GET /api/sessions/:id` and session lists, and switches it
  with `PATCH /api/sessions/:id/permission`; resume reuses the durable value.
- The runtime filters model-facing tools for the active mode and injects a
  request-time `fileAccess` system section, so the model is told which tools
  are available. The sandbox manager independently rejects write, edit, and
  command requests carrying `permission_mode=read-only`. The permission
  contract is additive in protos `v0.15.1`.
- The CLI exposes the same preset through `sessions create --permission`,
  `chat --permission` when it creates a session, `sessions list` (the
  `PERMISSION` column), `sessions info`, and
  `sessions permission <id> <mode>`. Unknown modes and `--permission` with an
  existing `--session` are rejected.

## 2026-12-29 — Chat timing, trajectory, and recorded context

- Completed turns now preserve real event times: `agent-runtime` stamps the
  system/config/user records with the request start and the assistant record
  with completion, tool call/result records keep their execution times, and
  `session-manager` stores valid caller-supplied `created_at` values while
  keeping its default for missing or malformed input. Older transcripts that
  share one append time remain readable and simply omit a duration.
- The chat view shows **Completed in …** for a completed turn and a measured
  call-to-result time for each expanded tool step. Execution step headers are
  summarized from ranked tool categories, such as "Ran 2 commands and updated
  1 file", while retaining failed-step markers. The session header now has
  **Chat / Trajectory** tabs (the selected view is preserved as
  `?view=trajectory`); the read-only **Trajectory** view lists every saved turn
  with its prompt, reply, tool steps, timing, and token usage, has a Refresh
  action, and leaves the composer available for sending back in Chat.
- Each completed Chat turn now shows only the context newly recorded for that
  turn inside its **Completed in …** process disclosure (latest turn open by
  default): a system prompt, frozen model configuration, or tool definitions
  appear when first recorded or changed, and actual injected context entries
  (such as a root `AGENTS.md`) appear under **Context injection**. Unchanged
  base context is not repeated on later turns; when nothing new is recorded the
  process is a plain completed line. The separate Context button and dialog are
  removed; the **Trajectory** view shows the same per-turn records. API keys
  are never displayed and unrecorded template prompts are not shown as
  fallbacks. When the sandbox workspace contains a root `AGENTS.md`, the runtime
  reads it inside the turn's workspace task lease and injects it into each
  model request (64 KiB cap). Missing or unavailable reads are not shown as
  injected context and no longer fence the turn.

## 2026-12-29 — Chat workspace UI, execution steps, and project names

- The chat page now uses an icon navigation rail, a session title in the top
  header, a resizable chat list, and Agent/Project controls in the composer
  footer. The chat list groups project-bound chats under **Projects** and
  ungrouped chats under **Recents**; projects start collapsed, search expands
  matching groups, and single-chat projects stay under Projects. Project
  membership comes from the owner usage projection and falls back to the flat
  list only when shared workspace identity is unavailable.
- Project display names are now independent owner-scoped data. The gateway
  stores them in `workspace_titles` (migration
  `20261229233500_workspace_titles.sql`) and exposes
  `PATCH /api/workspaces/:id/title`; renaming a project does not rename its
  chats. Both project and chat names can be edited in Chat and in the Projects
  page. Project grouping uses a per-owner browser cache so the sidebar does not
  flash flat while the usage projection loads.
- `sandbox-manager` loads owned workspace state concurrently with a bounded
  worker pool, reducing local `/api/sandboxes/usage` latency from about five
  seconds to about two seconds for the test owner after warm-up.
- Consecutive tool calls render as a two-level **Execution steps** group: the
  outer control reveals the step rows, and each row expands independently for
  full arguments (including written file content) and output, with
  running/failed/success status and a **Completed** summary for fully successful
  groups. Existing chats expose a read-only **Context** dialog for the active
  agent, model, provider, tools, project, and current system prompt. A
  composer-adjacent status line covers generating, starting sandbox, tool
  progress, interrupted turns, and the last turn's token usage; token counts
  are no longer repeated inside assistant messages. System prompt and config
  transcript records remain hidden from chat content.

## 2026-12-29 — Local staging: Projects and owner-scoped Sandbox

- The local staging lifecycle stack exposes **Projects** (`/workspaces`) as the
  project/chat directory and an owner-scoped **Sandbox** page (`/sandboxes`) to
  every signed-in user. Sandbox shows the user's own usage, current sandboxes,
  and sleep/idle/retention policy; project links open Projects or Chat instead
  of repeating an all-workspaces directory.
- `sandbox.v3.ListOwnedSandboxes` (protos `v0.14.0`) backs the new
  `GET /api/sandboxes/usage` endpoint. The gateway adds chat/project titles and
  usage counts, and the web page and CLI no longer iterate chat sessions.
  Owner usage requires shared workspace identity.
- The administrator role is limited to account/platform LLM access and platform
  LLM provider management. The previous browser-facing
  `/api/admin/sandboxes` and `/api/admin/workspace-policy` routes were removed.
- CLI sandbox commands are owner-scoped: `sandbox list` reads
  `/api/sandboxes/usage`, `sandbox policy show/set` use
  `/api/sandboxes/policy`, and the deployment-capacity/admin-inventory options
  were removed. The TypeScript SDK is unchanged because it exposes session
  operations only.
- Local staging verification used separate admin and member accounts; their
  credentials are local-only and are not committed.
- Alibaba sandboxes allow outbound Internet access by default. Deployments can
  set `ALI_SANDBOX_INTERNET_ACCESS=0` to disable it for new instances.
- The chat view shows a dedicated "Starting sandbox" animation while the first
  tool call of a session starts its sandbox, instead of the generic thinking
  spinner.

## 2026-11-21 — Google sign-in and homepage source link

- The web console keeps existing email/password sign-in and GitHub OAuth, with
  no email signup control. Google OAuth has been added to the login page and
  enabled in Supabase. The homepage links to the PolyAgent source repository. New
  users remain guests until granted platform LLM access. Email signup remains deferred.

## 2026-11-10 — PolyAgent console, mobile app, and Cube pilot

- PolyAgent is the product name across the console, mobile app, CLI, SDK,
  and documentation. Existing commands, package names, and URLs remain valid.
- The signed-in web console opens to Overview for starting chats and reopening
  recent sessions. The Sessions page supports search by title or ID. Web and mobile show expandable tool
  activity before the final assistant reply and after reopening a transcript.
- The [mobile app](./services/mobile) adds session ID search, a searchable agent picker, chat
  history, and account settings. Native device acceptance is pending.
- The CubeSandbox development pilot connects runtime tools to session
  workspaces. It is limited to two active workspaces with a 30-minute TTL.
  Durable workspace recovery and cleanup remain rollout gates.

## 2026-11-06 — Developer clients

- Added a [JavaScript SDK guide](./developers/sdk) for creating sessions,
  streaming chat responses, and reading transcripts.
- The [PolyAgent CLI](https://github.com/Duke-ECE/managed-agents-cli) supports
  user sign-in, chat, and management of agents, sessions, and integration keys.

## 2026-08-08 — Chat-page LLM settings removed

- **managed-agents-frontend@ca37c89** — LLM configuration now lives
  exclusively in agent templates. The chat header's settings button and
  panel, the browser-stored custom key, and the picker's "No agent"
  option are gone: every fresh chat creates its session with an
  `agent_id` (members default to the built-in Default assistant; others
  fall back to their first usable private template). When nothing is
  selectable — mainly non-members with no templates yet — a hint points
  to the Agents page and the composer stays disabled. The backend's
  ad-hoc `llm` request body remains supported for API compatibility;
  the console simply no longer uses it.

## 2026-08-08 — Marker recovery beyond the hydration window

- **agent-runtime@ff1e18f** — fix for an interaction between windowed
  hydration and the transcript markers: `system`/`config` turns sit at
  the transcript's head, so a long session's latest-N window may contain
  none, silently dropping the frozen-LLM guarantee (the request llm
  would take over — a model switch) and the deleted-template prompt
  fallback. When the window is truncated and a marker is missing, the
  runtime now makes one extra full-transcript fetch used ONLY to extract
  the markers; the model context still comes from the window. Verified
  live with `HYDRATION_MAX_TURNS=4`: a poisoned template (fake key)
  could not hijack a resumed session, and a deleted template's pirate
  persona survived — the runtime logs show "recovered system/config
  markers from beyond the window" for both.

## 2026-08-08 — Sessions never switch models (frozen LLM)

- **agent-runtime@d4b70a4** — a session's resolved LLM triple is
  persisted as transcript `role: "config"` turns and wins over the
  request llm on resume: the model is frozen at creation, so editing a
  template's LLM or the platform default never switches an existing
  session. Deliberately asymmetric with the system prompt, which keeps
  reference semantics (template edits still propagate on resume).
- **session-manager@e01b71f** — owner-path transcript reads strip
  `api_key` from config turns (the platform key must never reach a
  browser); the token path keeps the full triple for hydration.
- **managed-agents-frontend@3d6dafc** — config turns are skipped as
  session metadata (still counted for Load-earlier pagination).
- E2E verified live: session created on the platform model → template
  poisoned with a fake custom key → runtime restarted → resume answered
  normally with the frozen original triple (the fake key was never
  touched); owner transcript read showed the config turn with `api_key`
  absent.

## 2026-08-08 — Session scalability & management (protos v0.7.0)

- **Contracts (protos@v0.7.0)** — additive: `ListSessions` limit/offset +
  `has_more`; `GetTranscript` limit/before_seq latest-window reads +
  `has_more` (limit 0 keeps the legacy full fetch); new `DeleteSession`
  RPC (owner-scoped, removes session + transcript); `SetTitle` accepts
  the session owner alongside the service token.
- **session-manager@c495318** — pagination implemented via
  fetch-plus-one; `DeleteSession` (messages first, then the session);
  owner-path `SetTitle`; retention janitor (`RETENTION_DAYS`, default
  off, 30 in k8s) sweeps ended sessions past the cutoff daily.
- **agent-runtime@86a5d0a** — hydration fetches only the latest
  `HYDRATION_MAX_TURNS` (default 50) transcript messages, so long
  sessions no longer blow the context window on resume; assistant turns
  persist token usage in `content_json.usage` (same counts as the SSE
  done frame).
- **managed-agents-backend@a14c0d2** — `GET /api/sessions?limit=&offset=`
  and `GET /api/sessions/:id/messages?limit=&before_seq=` pass through
  with `has_more` (invalid values → 400); `PATCH /api/sessions/:id/title`
  (owner rename); `DELETE /api/sessions/:id?purge=true` hard-deletes
  (best-effort runtime teardown first); plain DELETE unchanged.
- **managed-agents-frontend@ef9c7f9** — sidebar search, Load more,
  inline rename, end + hard-delete (ConfirmDialog); transcript opens
  with the latest 50 messages and prepends older windows (Load
  earlier); the SWR transcript cache persists to sessionStorage;
  historical assistant usage renders from the persisted payload;
  interrupted replies show a "partial — not saved" mark.

## 2026-08-07 — System prompts persist in the transcript

- **agent-runtime@decc07d** — a session's system prompt is recorded in
  the durable transcript as `role: "system"` turns (first turn of a
  prompted session; re-recorded when a template edit changes the prompt
  between resumes — the last system turn is always the latest config).
  Resume precedence: request `system_prompt` (live template's current
  value) > transcript's last system turn > none. Deleting a template no
  longer silently drops the persona — the resumed session falls back to
  the transcript. Verified live: template deleted + runtime restarted →
  the pirate persona survived.
- **managed-agents-frontend@7e40ffe** — system turns render as a
  centered, truncated muted pill (full text on hover) instead of being
  silently dropped.
- session-manager/backend: no changes needed (transcript roles were
  already opaque pass-through strings).

## 2026-08-07 — Default prompts live in the database (platform templates)

- **agent-runtime@cb53464** — the built-in default system prompt is
  deleted from code; an absent `system_prompt` means no system prompt
  (pi-ai omits the system message for an empty value).
- **managed-agents-backend@2002463, @4b066e8** — `agents` gains
  `visibility` (`private` | `platform`). Platform templates are visible
  and usable by everyone, read-only through the API (PATCH/DELETE 404),
  and managed by migrations/ops SQL. Two seeds: `a000…0001` "Default
  assistant" (the prompt removed from the runtime) and `a000…0002` "Pi
  coding agent" (an adaptation of the pi coding-agent's prompt).
- **managed-agents-frontend@bc7f994** — platform templates get a
  Built-in badge with View (read-only drawer — the default prompt is
  finally visible in the UI) and Clone (pre-filled create form) actions;
  the chat picker default-selects the Default assistant for members and
  disables platform_default options for non-members.
- E2E verified live: the Default assistant's prompt was edited directly
  in the database (chess grandmaster), the runtime restarted, and the
  resumed session answered "Check, I am the king of the board…" —
  default behavior is fully database-driven. Platform-template PATCH
  returns 404.

## 2026-08-07 — Agent templates (P2: frontend)

- **managed-agents-frontend@c0940c4** — new Agents page (`/agents`):
  real CRUD against `/api/agents` in a drawer form. The `platform_default`
  mode is gated on `/api/me` (`can_use_platform_llm`); the API key field
  is write-only (edit + empty = keep the stored key); tools are four
  checkboxes where all-checked submits `[]` (= all tools). The chat page
  gains an agent picker on new chats: a selected template governs the
  session (local LLM settings are not sent) and shows as a name chip;
  existing sessions resolve `agent_id` to a name best-effort — a deleted
  template just hides the badge and never blocks the chat.

## 2026-08-07 — Agent templates (P1: contracts + backend)

User-owned, reusable agent configs: name, description, system prompt,
`llm_mode` (`platform_default` | `custom`) + LLM triple, tools whitelist.
A session references a template by id (reference semantics — re-resolved
at create/resume, never snapshotted; a deleted template degrades to a
template-less resume).

- **protos@v0.6.0** — additive: `runtime.v1.CreateSessionRequest` gains
  `system_prompt` + `tools`; `session.v1` gains `Session.agent_id` +
  `CreateSessionRequest.agent_id`.
- **session-manager@5810ade** — nullable `agent_id` column on
  `agent_sessions`, threaded through CreateSession and all Session
  responses.
- **agent-runtime@837f253** — CreateSession applies a caller system
  prompt (same path for fresh and hydrated sessions) and filters the
  built-in read/write/bash/edit tools to the whitelist; unknown tool
  names are INVALID_ARGUMENT before any session state exists.
- **managed-agents-backend@d3b8b9c, @e333bb9** — new `agents` table
  (RLS, service-role only) + `internal/agent` slice +
  `GET/POST /api/agents`, `GET/PATCH/DELETE /api/agents/:id` (user-scoped;
  `llm_api_key` is write-only — reads expose `has_api_key`). CreateSession
  and resume resolve the template: a custom template supplies its LLM
  triple, a platform_default template passes the whitelist gate like a
  key-less request. One production-found fix: a nil tools whitelist
  marshalled to JSON null and violated the column's not-null constraint
  (now sent as `[]`).
- E2E verified live: template → session → pirate persona answers →
  runtime restart → resume re-applies the template → template edited to a
  knight persona → next resume answers as a knight.

Frontend UI (Agents page, chat-time agent picker) is P2, not yet built.

## 2026-08-07 — Session titles + frontend polish

### Auto session titles

- **protos@v0.5.0** — additive: `session.v1.Session.title` + token-gated
  `SetTitle` RPC.
- **session-manager@f45b5d1** — `title` column on `agent_sessions`;
  `SetTitle` (service-token only, 120-rune cap, does not touch
  `last_active`, allowed on ended sessions).
- **agent-runtime@5247197, @5d8c48f, @9c3c699** — a session that began
  empty gets an LLM-generated title after its first completed turn
  (fire-and-log, never blocks chat; hydrated sessions are never titled).
  Two production-found fixes: reasoning models (gpt-oss) starved on a
  32-token budget → 1024, and one delayed retry for free-tier 429s.
- **managed-agents-backend@2cf55c1+** — protos bump; `title` flows
  through ListSessions automatically.

### Frontend polish (managed-agents-frontend@3e577f6)

- Assistant messages render GFM markdown (react-markdown; lockfile
  stays on registry.npmjs.org).
- Route-level code splitting (chat/sessions/admin lazy): main chunk
  back under 500 kB.
- Composer becomes a Stop button while streaming; token usage shows
  under finished assistant messages; dead topbar buttons removed;
  sidebar + Sessions page display the auto-generated title.
- Earlier @7d99c4e — console stripped to real pages only (mocks
  deleted, `/` → `/chat`).

## 2026-08-07 — Team whitelist: open sign-in, gated platform LLM

### Access control

- **managed-agents-backend@bec9894** — sign-in is open (email/password +
  GitHub OAuth), but the platform default LLM provider is now gated by
  the new `team_members` whitelist (RLS, service-role only): a browser
  that sends no API key must be whitelisted, otherwise
  `POST /api/sessions` answers 403 `platform LLM access not granted:
  configure your own API key or ask an admin`. User-supplied keys always
  pass. New `internal/access/` slice + `infrastructure/teammembers`
  PostgREST adapter; new endpoints `GET /api/me` and admin-only
  `GET/POST/DELETE /api/admin/members`. Seeds `weihao.li@duke.edu` and
  `admin@managed-agents.local` as admins, `tester@` as member. Verified
  live: stranger 403 → admin adds → 200 → admin removes → 403 again.

### Frontend

- **managed-agents-frontend@dd056f4** — GitHub OAuth sign-in button with
  deep-link restore (intended path survives the OAuth round-trip); new
  Admin page for whitelist management (nav item only for `is_admin`);
  chat settings hide the Default provider when `/api/me` says the
  account has no platform access. Earlier @d5cd353 — transcripts are
  cached in memory with stale-while-revalidate (instant session
  revisits) plus sidebar hover prefetch.

Note: the GitHub OAuth provider is enabled in Supabase separately (OAuth
App credentials via `supabase config push`); the frontend button reports
the provider error inline until then.

## 2026-08-01 — Session hydration: chats survive runtime restarts

### Session hydration & resume

- **agent-runtime@819da0a** — hydration: `CreateSession` with a
  caller-provided `session_id` fetches the durable transcript via
  `session.v1.GetTranscript` (`x-service-token` metadata, 5s deadline,
  fail-open to empty history) and seeds the pi Agent's
  `initialState.messages` through the new `src/hydrate.ts` mapper —
  user/assistant text restored faithfully, `tool_call` + `tool_result`
  pairs rebuilt as an assistant toolCall message + toolResult message
  linked by synthetic `hydrated-<seq>` ids, usage zeroed. `SessionWriter`
  renamed `SessionClient` (now AppendTurn + GetTranscript). Sessions
  survive runtime restarts and TTL eviction.
- **managed-agents-backend@8cc8603, @d10e8dd** — resume-on-404: when
  runtime `Chat` returns `NOT_FOUND` before any SSE frame (live session
  lost), the backend verifies ownership via session-manager `GetSession`,
  refuses with **410** if the record is `ended` (ended is terminal),
  re-creates the runtime session under the same id (`ALREADY_EXISTS`
  from a concurrent resume tolerated) and retries the turn once.
  Mid-stream `NOT_FOUND` stays fatal. Domain errors gained
  `KindFailedPrecondition` → HTTP 410.
- **session-manager@21af506** — `AppendTurn` rejects appends to `ended`
  sessions with `FAILED_PRECONDITION` (new `KindFailedPrecondition`
  domain error → `codes.FailedPrecondition`). Ended sessions remain
  readable; the `GetTranscript` owner path is unchanged.

### Frontend

- **managed-agents-frontend@60f258a** — ChatGPT-style chat: left sidebar
  fed by the real `GET /api/sessions` (new/select/end), session id in
  the URL (`/chat/:id`), history loaded from
  `GET /api/sessions/:id/messages` on open (410/404/403 get dedicated
  banners), refresh restores the conversation. The Sessions console page
  moved from mocks to real data with Open-in-chat and End actions. Only
  the Chat + Sessions pages talk to the real backend; the rest still
  mock. Backend marshals protojson with `UseProtoNames` → snake_case
  responses.

### Verification

- **managed-agents-backend@ac31037** — `test/live-smoke.sh`: env-driven
  (`SUPABASE_URL`/`SUPABASE_ANON_KEY`/`TEST_EMAIL`/`TEST_PASSWORD`,
  optional `RESTART_RUNTIME=1` for a kubectl rollout restart), verifies
  create → plant code word → restart → recall (hydration) → transcript
  depth → end → refusal. Green against production.

## 2026-07-26 — Platform build-out: auth, durable sessions, standards

### Auth & accounts

- Supabase project `managed_agents` wired in: JWT auth (JWKS) on all
  `/api/sessions*` routes; `sub` becomes `user_id` end-to-end. Frontend
  login gate with email/password sign-in. Admin account provisioned.

### Chat product

- agent-runtime (TypeScript, pi agent core) serves `runtime.v1.AgentService`
  with SSE-bridged chat; the Managed Agents frontend's chat page is live —
  all other console pages remain mock.
- **Default LLM provider**: OpenRouter (`openai/gpt-oss-20b:free`) stored
  in Supabase `llm_providers` (RLS-locked), injected server-side by the
  backend when the user brings no key. Frontend Default/Custom provider
  toggle.

### Durable sessions

- New **session-manager** service (Go, :50053): owns `agent_sessions` /
  `agent_messages` via PostgREST; ownership enforced on every RPC;
  runtime write-through (`AppendTurn`) with a shared service token.
  Backend session lifecycle routed through it; new transcript endpoint
  `GET /api/sessions/:id/messages`. E2E verified (cross-user 403,
  token-less AppendTurn rejected).
- protos **v0.4.0**: `session.v1.SessionService` + adoptable `session_id`
  in `runtime.v1`.

### Platform hygiene

- [Duke-ECE/standards](https://github.com/Duke-ECE/standards) created:
  engineering rules + canonical Go service template; pointer `AGENTS.md`
  added to all Go repos.
- Docs site reorganized: architecture, per-service pages, contracts,
  deployment, operations runbook (this release).
- Backend rewritten from Express to Go/Gin earlier in the cycle;
  sandbox-manager + pooled single-use sandboxes landed (tool wiring into
  the runtime is the next milestone).

## 2026-07-21 — Initial platform bring-up

### Team skills (repo created by Weihao)

- Created [Duke-ECE/teamSkills](https://github.com/Duke-ECE/teamSkills) with the
  **VM-connection** skill: how agents connect to and operate the team's 4-node
  Duke VCM Kubernetes cluster over non-interactive SSH, plus the
  `ssh-key-uploader` Go tool for installing team members' SSH keys.
- Tagged the repo with topic `managed-agents`.

### Cluster infrastructure

- Verified the kubeadm cluster (v1.34.9, containerd 2.2.1, Flannel) — all 4 nodes Ready.
- Installed `docker.io` on the control plane for image builds.
- Set up the container registry workflow under the **Duke-ECE** org:
  `ghcr.io/duke-ece/*`, with a cluster-wide `ghcr-pull` imagePullSecret.
- Created a namespace-scoped `github-actions` ServiceAccount + RBAC
  (deployments/services/ingresses in `default`) for CI deploys.
- Installed **ingress-nginx** (Helm) as a DaemonSet with `hostNetwork: true` —
  all nodes serve ports 80/443; reverted a temporary
  `--service-node-port-range` change in favor of the standard Ingress pattern.
- Registered two domains (CNAME → control plane VM):
  `managed-agents.colab.duke.edu` and `api-managed-agent.colab.duke.edu`.

### Frontend — [Duke-ECE/managed-agents-frontend](https://github.com/Duke-ECE/managed-agents-frontend)

- Scaffolded a Vite + React app; multi-stage Dockerfile (node build → nginx).
- Deployed to the cluster (2 replicas, ClusterIP + Ingress).
- Full CI/CD: PR build check → image push to ghcr (`:<sha>` + `:latest`) →
  `kubectl apply` + rollout on every push to `main`.
- Frontend now calls the backend API and renders its response.
- Public: <http://managed-agents.colab.duke.edu>

### Backend — [Duke-ECE/managed-agents-backend](https://github.com/Duke-ECE/managed-agents-backend)

- New Express API service: `GET /api/health`, `GET /api/message`, CORS locked
  to the frontend origin.
- Same CI/CD pattern as the frontend; ghcr package auto-created by `GITHUB_TOKEN`.
- Public: <http://api-managed-agent.colab.duke.edu>

### Docs — this site

- Created [Duke-ECE/managed-agents-docs](https://github.com/Duke-ECE/managed-agents-docs):
  VitePress site deployed to GitHub Pages via Actions.
