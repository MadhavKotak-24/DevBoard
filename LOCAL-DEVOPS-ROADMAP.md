# DevBoard — Local DevOps Roadmap (do-it-yourself)

The upstream repo teaches the path on **AWS EKS (~$11/day)**. This roadmap does the
same journey **on your laptop for $0**, swapping each AWS piece for a local one.
It tells you *what* to build and *how you know it works* — not the commands. Use
the repo's `gitops/NN-*.md` chapters as theory, and translate the AWS parts yourself.

## Your machine (checked)

| | Status |
|---|---|
| RAM / CPU | 8 GB / 8 threads — **tight**. Give Docker Desktop ~5–6 GB. Skip Ollama in-cluster until the end. |
| Docker Desktop, kubectl, git, node, python, WSL | installed (Docker engine was **not running**) |
| kind, helm, terraform, argocd CLI, go, jq, yq | **missing** |

**Recommendation:** do everything inside **WSL2 Ubuntu** with Docker Desktop's WSL
integration on. The repo's `scripts/*.sh` and `Makefile` are bash, and the tooling
is smoother there. Install the missing tools *inside WSL* (that's your first task).

## AWS → local translation table

| Upstream (AWS) | Local substitute | Repo files to adapt |
|---|---|---|
| Terraform VPC + EKS | **kind** cluster (1 control-plane + 2 workers), optionally created *by Terraform* (`tehcyx/kind` provider) | `terraform/eks.tf`, `vpc.tf` |
| S3 remote state | local state, or **MinIO** as an S3 backend (stretch) | `terraform/bootstrap/` |
| gp3 StorageClass | kind's `standard` (local-path) | `k8s/postgres-statefulset.yml:71`, `helm/devboard/values.yaml` |
| AWS ELB for Envoy Gateway | **cloud-provider-kind** or **MetalLB**, or kind `extraPortMappings` | `gitops/gateway/` |
| Let's Encrypt cert | cert-manager **self-signed ClusterIssuer** / mkcert CA | `gitops/cert-manager/` |
| AWS Secrets Manager + Pod Identity | **HashiCorp Vault (dev mode)** + ESO **Vault provider** with *Kubernetes auth* (the local analogue of Pod Identity) | `gitops/external-secrets/cluster-secret-store.yaml`, `k8s/external-secret.yml` |
| OTel Collector + Tempo + Loki + Prometheus + Grafana | **Prometheus + Grafana only** (kube-prometheus-stack); tracing/log stack dropped | `gitops/observability/`, `helm/devboard/values.yaml` (`observability.enabled: false`) |
| Docker Hub images | your own Docker Hub account (or a local registry `kind` can pull from) | `values.yaml`, `k8s/*-deployment.yml`, `.github/workflows/` |
| ArgoCD watching upstream | ArgoCD watching **your fork** | `gitops/argocd/*.yaml` |

---

## Phase 0 — Fork & run it plain (understand the app)
**Do:** Fork the repo to your GitHub (ArgoCD and CI must point at *your* repo). Clone
your fork. Copy `.env.example` → `.env`. Bring it up with Docker Compose.
**Learn:** 3 tiers (React → Go → Postgres), nginx as the "gateway", why the
`dhi.io` base images are overridden in `.env`, how `init/postgres/*.sql` seeds data.
**Done when:** `make smoke` (or the curls in it) returns backend health + tasks JSON,
and the UI loads at `http://localhost:8080`.

## Phase 1 — Containers by hand
**Do:** Read each `Dockerfile` (multi-stage, non-root?). Build all three images
yourself with `docker build`, tag them `<you>/devboard-*:v1`, push to your Docker Hub.
Scan one with Trivy.
**Done when:** your three images are on Docker Hub and you can explain every stage.

## Phase 2 — The cluster (IaC)
**Do:** Write a kind config (3 nodes, port mappings 80/443). Then — the real
exercise — create the *same* cluster with **Terraform** using a kind provider.
Install **metrics-server** (kind needs `--kubelet-insecure-tls`) so the HPA works later.
**Done when:** `terraform destroy && terraform apply` gives you a working cluster;
`kubectl top nodes` shows numbers.

## Phase 3 — Deploy raw manifests by hand (no Argo yet)
**Do:** Apply `k8s/` yourself, in an order *you* figure out (namespace → SA/RBAC →
secret → postgres → backend → frontend). For now, create the Postgres Secret
manually and skip `external-secret.yml`, `gateway.yml`, `certificate.yml`.
Fix the `gp3` storage class and image names. Reach the app with `kubectl port-forward`.
**Learn:** StatefulSet + PVC, readiness/liveness probes, Services/DNS, the
`intern-role` RBAC (test it with `kubectl auth can-i --as=...`).
**Done when:** the UI works via port-forward and the HPA shows real CPU targets.

## Phase 4 — Ingress: Gateway API
**Do:** Install Envoy Gateway + a LoadBalancer implementation for kind. Apply the
Gateway + HTTPRoutes. Then add cert-manager with a self-signed issuer for HTTPS.
**Done when:** `http://localhost/` (or a `*.localhost` / nip.io host) serves the app
through Envoy, and `/api/...` routes to the backend — no port-forward.

## Phase 5 — Secrets (no passwords in Git)
**Do:** Install Vault (Helm, dev mode) and External Secrets Operator. Store
`devboard/postgres` in Vault. Configure Vault's Kubernetes auth so ESO's
ServiceAccount can read *only* that path. Rewrite the `ClusterSecretStore` for the
Vault provider. Delete your hand-made Secret and let ESO create it.
**Stretch:** rotate the password in Vault and watch the Secret update
(`refreshInterval`). Try Sealed Secrets/SOPS and compare the trade-offs.
**Done when:** `grep -ri password k8s/ helm/` finds nothing real, and the app still works.

## Phase 6 — GitOps with ArgoCD
**Do:** Install ArgoCD (Helm, using `gitops/argocd/install-values.yaml` as reference).
Point `devboard-raw.yaml` at your fork. Then remove it and deploy via
`devboard-helm.yaml` with a `values-local.yaml` you write (storage class, images,
secret store name, `observability.enabled: false`). Try the "app of apps" in `platform.yaml`.
**Done when:** you change `replicas` in Git, push, and Argo rolls it out; a manual
`kubectl edit` gets reverted by self-heal.

## Phase 7 — CI/CD (GitHub Actions → Docker Hub → Git → Argo)
**Do:** Read `.github/workflows/`. Set repo secrets/vars in your fork
(`DOCKERHUB_USERNAME`, token). Get test → build → push → `gitops-bump` working so
a code change ends as a new `sha-` tag committed to Git, which Argo then deploys.
Disable the workflows you don't need yet (Sonar, DAST) and enable them one by one.
**Done when:** you edit a UI string, push, and see it live locally without touching kubectl.

## Phase 8 — Observability (Prometheus + Grafana only)
Scope: **metrics only** — no Tempo, OpenTelemetry Collector or Loki.
**Do:** Install **kube-prometheus-stack** via Argo (it brings Prometheus,
Alertmanager, Grafana, node-exporter, kube-state-metrics). Start from
`gitops/observability/prometheus-values.yaml` / `grafana-values.yaml` but **cut
resources/retention** for 8 GB. Keep `observability.enabled: false` in your Helm
values so the app doesn't try to send OTLP anywhere (also drop the
`httproute-otlp` route). Write ServiceMonitors for the backend and ai-service
`/metrics` endpoints and Envoy — use `gitops/observability/manifests/servicemonitors.yaml`
as reference, **deleting the `otel-collector-gateway` one**. Adapt
`prometheusrule-devboard.yaml` into alerts you understand.
**Learn:** scrape config via ServiceMonitor labels, PromQL (rate, histogram_quantile),
RED metrics, alert routing in Alertmanager.
**Done when:** a Grafana dashboard you built shows request rate, error rate and p95
latency for the backend, and an alert fires when you scale the backend to 0.
**Logs** for now: `kubectl logs` / `stern`.

## Phase 9 — Break it & debug (the best part)
**Do:** kill Postgres, set a bad image tag, give the backend 10 Mi memory, break a
NetworkPolicy you wrote, make the HPA scale with a load test (`hey`/`k6`). Find each
problem using only Grafana metrics, alerts, `kubectl describe/logs/events`, then
write a 3-line postmortem.

## Phase 10 — Extras (when RAM allows)
- AI feature: run Ollama on the **host** (not in kind) and point `ai.ollamaUrl` at it.
- Ansible: adapt `ansible/` to provision your WSL toolchain idempotently.
- Write your own `make local-up` / `local-down` that rebuilds the whole thing from zero.
- When confident: do the real EKS path once with a budget alert, then `15-cleanup.md`.

---

### Rules for yourself
1. Type commands; don't paste whole scripts. When stuck, read the upstream chapter, then ask.
2. Keep a `NOTES.md` per phase: what broke, how you found it.
3. Commit every working state to your fork — it's your GitOps source of truth anyway.
