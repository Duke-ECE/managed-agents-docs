# Frontend (managed-agents-frontend)

React 19 + Vite 7 + Tailwind 4 SPA (PolyAgent Console), served by
nginx. The web console signs in through Supabase email/password or GitHub OAuth
and offers Google OAuth. OAuth has
deep-link restore (the intended path survives the OAuth round-trip).
First-time OAuth sign-in creates an account. It does not grant platform LLM
access; an administrator must still grant the member role, or the user can
use an own-key agent. There is no email registration control in the web UI.

## Routes

`/` is the public product homepage; `/login` is public. `/console` is the
signed-in Overview page for starting a chat and reopening recent sessions. The guarded
console routes are Chat (`/chat`, `/chat/:id`), Projects (`/workspaces`),
Sandbox (`/sandboxes`), Sessions (`/sessions`), Agents (`/agents`), API Keys
(`/keys`), and admin-only LLM Access (`/admin`). Projects and Sandbox appear
when the workspace lifecycle feature is enabled and are available to every
signed-in user. A direct login defaults to `/console`; guarded deep links
return to their intended route after sign-in. Older `/keys?tab=docs` links redirect to the public
[API guide](../developers/api-guide). Unknown frontend paths show a 404 page.

**Every remaining page talks to the real backend** — the mock pages
(Dashboard, Sandboxes, Agents, Tasks, Orchestrations, SessionDetail)
and `src/mocks/` were deleted (2026-08-07); their designs stay
recoverable via git history and the qoder-preview repo for when they
return with real backends. Backend responses are snake_case protojson
(`UseProtoNames`), matching the session.v1 proto field names.

## The Sandbox page

Projects is the project and chat directory. Sandbox is available to every
signed-in user and is scoped to that user's own sandboxes. It reads complete
owner usage from `GET /api/sandboxes/usage` (current sandboxes, file-save state,
deadlines, active tasks, and counts) and the owner policy from
`GET /api/sandboxes/policy`. Project links open Projects; the page does not
duplicate the project directory or load every chat page. The TypeScript SDK
remains focused on session operations.

## The LLM Access page

Whitelist management (`team_members`): list/add/remove members, pick
roles. The nav item appears only when `GET /api/me` reports `is_admin`;
the backend enforces admin regardless. Whitelisted members may use the
platform-default LLM provider; everyone else must configure their own
key in a private agent template.

The same page has an optional **Title generation provider** form: Base URL,
model, and a write-only API key. Saving it makes automatic chat titles use
that provider; chat replies still use each chat's own model. An existing key
is shown only as stored (the field stays blank to keep it), and the provider
can be removed to restore the chat-model title fallback. This setting is
separate from the platform chat default and is useful when titles should use
a smaller or differently provisioned model.

The administrator role exists for account and platform LLM provider management.
It does not unlock Projects, chats, sandboxes, or sandbox policy: those remain
owner-scoped for administrators and ordinary users alike.

## The chat page

ChatGPT-style: the app navigation collapses to an icon rail on chat routes,
the open session title lives in the top header, and a resizable chat list
sits beside the conversation. Chat is reached through `/chat` →
`/chat/:id` routing.

- Sessions + SSE via `src/lib/chat-api.ts` (manual SSE parsing over
  `fetch` — EventSource can't POST). Every request carries the Supabase
  access token; a 401 clears the local session and routes to `/login`.
- Sessions are created lazily on the first message, which adopts the new
  session id in the URL; opening `/chat/:id` loads the durable
  transcript (`GET /api/sessions/:id/messages`) and continues streaming
  into the same view, so a refresh restores the conversation. 410
  (ended), 404 and 403 get dedicated banners.
- The chat list comes from `GET /api/sessions`. Project-bound chats group
  under **Projects** and other chats under **Recents**. Every project is
  listed, including projects with a single chat; projects start collapsed
  and toggle in place, and a search expands matching groups. Membership comes
  from the owner usage projection (`GET /api/sandboxes/usage`) and is cached
  per owner in the browser. While it loads the list shows a skeleton; when
  shared workspace identity is unavailable the list stays flat.
- Chat titles and project names are editable independently. Project names are
  owner-scoped display names stored through
  `PATCH /api/workspaces/:id/title` and can be changed in the chat list or
  the Projects page; renaming a project does not change its chats. The chat
  list divider supports pointer drag, keyboard adjustment, and double-click
  reset, and remembers its width per browser. Chat rows do not display a
  relative timestamp inline; hovering the row shows it in the tooltip. Each
  chat row keeps rename directly on hover and collects **End chat** and
  **Delete permanently** under a three-dot menu (outside-click and Escape
  dismiss, with delete still behind a confirmation dialog). Each project row
  exposes a **New chat in this project** action beside rename, which opens a
  new chat with that project preselected.
  Project rows are 36 px high and chat rows are 32 px high; an ended chat
  shows its `ended` badge inline on the title row.
- Choose an agent and project in the composer footer. A new chat shows
  selectable Agent and Project controls; an existing chat shows the fixed
  Agent and Project chips with project actions. The composer also shows a
  **Read Only / Project Write** permission chip. New chats choose it before
  sending; existing active chats can switch it, and the durable value is
  restored after reload. Switching is disabled during a turn or after the chat
  ends, and a failed switch is reported inline. The client reads an old
  chat's record through `GET /api/sessions/:id` when it is not in the loaded
  first page, so the permission chip reflects the durable value. There is no separate Context
  dialog. When `VITE_WORKSPACE_UPLOADS=1` and shared workspaces are enabled,
  a `+` button left of the composer controls opens **Upload files** and
  **Upload folder**. The queue above the input shows the selected root folder,
  file count and total size, per-file upload percentage, remove, remove-all,
  and retry-failed controls. Files are staged before Send; a ready batch can
  be sent with empty text using `List the uploaded project files.`. Read Only
  and ended chats disable uploads with an explanation, and the server enforces
  the same rule. An import error before the turn starts keeps the draft and
  files for retry. User messages in Chat and Trajectory show read-only file
  chips with the relative path and size, including after reload. Each completed
  Chat turn shows a **Completed in …** process
  disclosure (the latest turn opens expanded by default, or is a static
  **Completed in …** line when nothing new was injected). It lists only context
  newly recorded for that turn: a system prompt, frozen model configuration
  (API keys are never shown), tool definitions with descriptions and parameter
  JSON Schema, or context entries are shown on the turn they were first
  recorded or changed, and unchanged records are not repeated. Actual injected
  context entries (for example a root `AGENTS.md`) appear under a **Context
  injection** label; missing or unavailable reads are not shown as injected.
  Only recorded context is shown and the agent template prompt is not used as
  a fallback. Live turns attach the persisted records after the turn completes;
  truncated transcript windows backfill per-turn records without changing the
  loaded message window.
- Consecutive tool calls and results appear before the final answer as one
  two-level **Execution steps** group. The outer control reveals the step
  rows, which list each tool, its argument summary, and running/failed/success
  state; each row expands independently to show full arguments and output.
  Write/edit steps include the full file content in their arguments, and a
  fully successful legacy group keeps a **Completed** fallback when its turn has
  no measurable duration. The group header summarizes ranked tool categories,
  for example "Ran 2 commands and updated 1 file", and each expanded row shows
  its measured call-to-result time. System prompt, config, instruction, and
  tool-definition records remain out of the chat message text and surface in
  the turn process and Trajectory instead.
- Existing sessions show **Chat / Trajectory** tabs in the session header. The
  selected view is in the URL (`?view=trajectory`; Chat is the default) so a
  refresh or shared link opens the same view. The read-only **Trajectory** view
  loads the full durable transcript and lists every saved turn with its user
  prompt, injected context, assistant reply, tool steps, completion duration
  when measurable, and token usage; a Refresh action reloads the recorded
  turns. The user prompt is labeled **You** and right-aligned in an accent
  bubble; the assistant reply is labeled **Assistant** and left-aligned in a
  neutral bubble, so the two roles are visually distinct without tool steps.
  In-flight turns are not persisted and appear only after they are
  saved. The composer remains
  available, and sending from Trajectory returns to Chat. Durations come from
  preserved per-event timestamps and are omitted for older transcripts whose
  records share one append time. Selecting another chat from the sidebar while
  Trajectory is active opens that chat's Trajectory view as well.
- Console dropdowns (the header theme menu, Sessions time range, composer
  Agent and Permission controls, Projects project picker, and LLM Access role
  pickers) use the shared `Select` primitive. Each popup is portal-rendered
  with the same neutral surface, border, and shadow as the other console
  menus, so table and card containers do not clip it; the checked row uses a
  neutral fill and a check mark instead of the browser's native blue
  highlight. Menus near the composer open upward and stay within the
  viewport, and arrow-key opening, Escape dismissal, and mouse selection all
  work.
- A compact status line above the composer covers response generation,
  starting sandbox, running tool steps, interrupted turns that were not
  saved, and the last turn's input/output token counts. Assistant messages no
  longer repeat token usage inline. The first tool call of a session keeps
  the dedicated "Starting sandbox" animation in the assistant status and
  tool row until the first tool result arrives; other waits keep the normal
  thinking and running indicators.

## Find a session

Overview shows recent activity. On the Sessions page, search by
title or session ID. Search loads older pages on demand. Open a matching
session to read its transcript.

The Expo app has its own [mobile guide](./mobile).

## Build-time environment

`VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are baked in via Docker
`--build-arg` (repo variables). `VITE_API_URL` defaults to the
production backend URL in code.

## Known stale names

Scaffolding leftovers: the k8s Deployment/Service and the ghcr image are
still called `react-template`. Harmless; rename when touching that
manifest next.

Repo: [Duke-ECE/managed-agents-frontend](https://github.com/Duke-ECE/managed-agents-frontend)
