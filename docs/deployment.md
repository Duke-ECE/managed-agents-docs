# Deployment

## Cluster

As of 2026-12-16, the recovered PolyAgent cluster has three Duke VCM nodes:
`vcm-53831.vm.duke.edu` (control plane, API at `67.159.65.172:6443`),
`vcm-52343.vm.duke.edu` (worker), and `vcm-55956.vm.duke.edu` (worker).
It uses kubeadm, Kubernetes v1.34.9, containerd, and Flannel. The former
control plane `vcm-53796` is offline.
The new cluster still has one control plane, so its API and etcd remain a
single point of failure.

Images live on `ghcr.io/duke-ece/*`; `default` and `pi-sandbox-system` have
the `ghcr-pull` imagePullSecret. ingress-nginx runs as a DaemonSet with
`hostNetwork`, so all three nodes serve ports 80/443. Both PolyAgent domains
remain bound to `vcm-52343` through Duke VCM aliases. TLS is issued by
cert-manager and Let's Encrypt.

An etcd snapshot is stored at `/var/lib/etcd/polyagent-recovery-20261216.db`
on the control plane and a root-only copy at
`/root/polyagent-recovery/etcd-snapshot-20261216.db` on `vcm-52343`.
These files contain Kubernetes Secrets and must remain private.

## Workloads

| Deployment | Namespace | Replicas | Port | Ingress host |
|------------|-----------|----------|------|--------------|
| `react-template` (frontend) | default | 2 | 80 | `managed-agents.colab.duke.edu` |
| `managed-agents-backend` | default | 2 | 8080 | `api-managed-agent.colab.duke.edu` |
| `agent-runtime` | default | 1 | 50052 | — |
| `session-manager` | default | 2 | 50053 | — |
| `sandbox-manager` | pi-sandbox-system | 1 | 50051 | — |

Sandboxes themselves run in `pi-sandbox` (default-deny NetworkPolicy,
no service-account token); sandbox-manager's Role is scoped to pod
operations in that namespace only.

## Secrets

| Secret | Used by | Contents |
|--------|---------|----------|
| `ghcr-pull` | all | ghcr pull credentials |
| `supabase-service-role` | backend, session-manager | Supabase service key (`key`) |
| `session-service-token` | session-manager, agent-runtime, sandbox-manager | shared `x-service-token`; copy exists in `default` and `pi-sandbox-system` |
| `cube-api-key` | sandbox-manager | Cube API key in `pi-sandbox-system` |
| `agent-runtime-llm` | agent-runtime (optional) | env LLM fallback key |
| `*-tls` | ingress | cert-manager issued |

Secrets are created with `kubectl create secret` — never committed.

## CI/CD pipeline (every service repo)

1. **On PR + push to `main`**: build + vet/lint + test.
2. **On push to `main` only**: docker buildx → push
   `ghcr.io/duke-ece/<repo>:{sha,latest}` → write the `KUBE_CONFIG`
   secret to a kubeconfig → `kubectl apply -f k8s.yaml` →
   `kubectl set image … :<sha>` → wait for rollout. The sandbox-manager
   workflow updates its existing Deployment image and waits for rollout;
   cluster-scoped namespace and RBAC changes require an administrator.

Exceptions: `protos` (CI = buf lint/breaking/drift + `go build`; shipped
via Go module tags), `managed-agents-docs` (this site → GitHub Pages),
`standards`/`teamSkills` (no deploy).

## Supabase

Project `managed_agents` (Canada Central). Used for:

- **Auth** — email/password, GitHub OAuth, and Google OAuth for the web console.
  The web console currently hides the email signup entry point. JWKS endpoint used
  by the backend; the CLI is linked in `managed-agents-backend` and
  `session-manager`.
- **Postgres** — `llm_providers`, `agent_sessions`, `agent_messages`,
  and the gateway's owner-scoped `workspace_titles` (project display names),
  all RLS-locked to the service role. Services reach it via PostgREST
  with a dedicated secret API key.

Project renaming requires the
`20261229233500_workspace_titles.sql` migration from
`managed-agents-backend/supabase/migrations/`.

The Admin → LLM Access title-generation provider requires
`20261230051500_llm_provider_purpose.sql` from the same migrations directory.
Apply it before deploying backend code that resolves `purpose='chat'` and
`purpose='title'` rows; existing provider rows are preserved as chat providers.

Project file uploads require `WORKSPACE_UPLOAD_TOKEN` on the sandbox-manager
and backend, a matching `WORKSPACE_UPLOAD_URL` (for local Compose,
`http://sandbox-manager:50054`), and `VITE_WORKSPACE_UPLOADS=1` for the web
build. They also require shared workspaces. The manager needs a persistent
`WORKSPACE_UPLOAD_STATE_DIR` volume and, for this first release, one replica
because batch metadata is local. Uploads require no database migration; the
web console's first composer flag build is the only other new input.

Migrations live per-repo under `supabase/migrations/` with **timestamped
versions** (`YYYYMMDDHHMMSS_name.sql`) — plain counters collide across
repos and `db push` silently skips the loser.
