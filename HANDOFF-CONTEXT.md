# DevBoard — handoff context for another AI assistant

## Who / what the user wants
- Developer learning DevOps hands-on. Wants to build the ENTIRE DevOps ladder themselves:
  cluster, delivery (CI/CD, GitOps), secrets, observability.
- The AI's role: mentor/reviewer. Explain, hint, review their work, unblock them.
  Do NOT hand over finished scripts/manifests unless asked. Prefer "what to do and how to
  verify it" over pasting full solutions.
- User prefers short, direct answers. Runs Windows 11 (PowerShell). Wants no Docker for
  running the app right now ("not via docker").

## The project
- Source: https://github.com/LondheShubham153/devboard (upstream, NOT the user's fork yet).
- Local copy: `C:\devboard-devops\devboard` (plain folder, NOT a git repo — no history).
- DevBoard = small task tracker (projects, tasks, kanban, search, AI assistant tab). No login.
  - `frontend/`   React 18 + Vite + Tailwind + React Query
  - `backend/`    Go (Gin), Postgres via database/sql + lib/pq. Routes at root: /health,
                  /projects, /tasks, /search. Env: PORT (default 8080), POSTGRES_URL
                  (default postgres://devboard:devboard@localhost:5432/devboard?sslmode=disable),
                  OTEL_SDK_DISABLED=true disables tracing.
  - `ai-service/` Python Flask, SSE streaming, talks to backend + Ollama (llama3.2:1b).
                  Env: TASK_SERVICE_URL, MODEL_API_BASE, MODEL_NAME, PORT (3005). Pinned for
                  Python 3.13. NOT set up/running.
  - `init/postgres/01_schema.sql, 02_seed.sql`  schema + seed (2 projects, 10 tasks).
- Vite dev server (5173) proxies `/api/*` -> localhost:8080 (prefix stripped) and
  `/api/ai/*` -> localhost:3005. Frontend install needs `npm ci --legacy-peer-deps`
  (plain npm install fails on a vite/plugin-react peer conflict; upstream Dockerfile did the same).

## Current state (as of 2026-12-08)
- Running natively, no Docker:
  - PostgreSQL 16 installed via winget, Windows service `postgresql-x64-16`, port 5432.
    DB `devboard`, user `devboard` / password `devboard`, schema + seed loaded.
    (A superuser `postgres` password was set at install time; not recorded here — reset it
    if needed.)
  - Go 1.27.4 installed via winget. Backend built to `backend\devboard-backend.exe`,
    run with OTEL_SDK_DISABLED=true on :8080.
  - Frontend: `npm run dev` on :5173. App URL: http://localhost:5173
    (:8080 is API only, so it 404s at "/" — expected.)
  - Background processes may need restarting after reboot (Postgres autostarts).
- Machine: 8 GB RAM, 8 threads (tight). Docker Desktop, kubectl, git, node 24, python 3.14
  installed. Missing: kind, helm, terraform, argocd CLI, jq, yq. WSL2 available
  (recommended for the bash-based DevOps tooling).

## What was deleted (on purpose)
All upstream DevOps material was removed from the local copy so the user builds it
themselves: all Dockerfiles/.dockerignore, docker-compose.yml, Makefile, local/, .env.example,
.github/ (CI workflows, dependabot), gitops/, k8s/, helm/, terraform/, ansible/, scripts/,
Deploy.md, docs/, sonar-project.properties.
Kept: frontend/, backend/, ai-service/, init/postgres/, README.md (still describes the
removed parts), .gitignore, LOCAL-DEVOPS-ROADMAP.md.
The upstream repo on GitHub still has all of it as a reference (it targets AWS EKS,
~$330/month — the user is NOT doing the AWS path; it's local/free).

## Agreed scope / decisions
- Local-first, $0: kind cluster (ideally created with Terraform), not EKS.
- Observability: Prometheus + Grafana ONLY (kube-prometheus-stack). NO Tempo, NO
  OpenTelemetry Collector, NO Loki. Keep Helm `observability.enabled: false`; use kubectl logs.
- Secrets: HashiCorp Vault (dev mode) + External Secrets Operator, Kubernetes auth
  (local analogue of AWS Secrets Manager + Pod Identity).
- Ingress: Envoy Gateway (Gateway API) + cloud-provider-kind or MetalLB; self-signed certs
  via cert-manager.
- GitOps: ArgoCD watching the USER'S FORK. CI: GitHub Actions -> Docker Hub -> commit image
  tag to Git -> ArgoCD deploys.
- AI feature last: run Ollama on the host, not in the cluster (RAM).

## Roadmap (full version in LOCAL-DEVOPS-ROADMAP.md)
0 fork + run app  1 containerize + push images  2 kind cluster via Terraform + metrics-server
3 raw k8s manifests by hand (Postgres StatefulSet, backend, frontend, HPA, RBAC)
4 Gateway API + TLS  5 Vault + ESO  6 ArgoCD (raw then Helm, app-of-apps)
7 CI/CD pipeline  8 Prometheus + Grafana + alerts  9 break & debug  10 extras (AI/Ollama, Ansible).
Note: the roadmap still references files that were deleted; those are now things the user
writes themselves (look at upstream GitHub for reference).

## Suggested next steps
1. Fork the repo on GitHub, init git in this folder (or clone the fork), commit the app-only
   code.
2. Phase 1: write Dockerfiles (multi-stage, non-root) for the 3 services; build, push to
   Docker Hub.
3. Install kind/helm/terraform (preferably inside WSL2) and start Phase 2.
