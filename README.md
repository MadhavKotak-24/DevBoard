# DevBoard — Cloud-Native Task Tracker & AI Assistant on AWS EKS

DevBoard is a 3-tier task tracker (projects, Kanban board, search, and a self-hosted AI assistant) built end-to-end from multi-stage Docker containers to a production-style AWS EKS deployment with GitOps, automated CI/CD, secrets management, and observability.

## Architecture

![DevBoard AWS EKS Architecture](architecture-diagram.jpg)

### How Traffic & Pipelines Flow
1. **CI/CD & GitOps** (`.github/workflows/ci-cd.yml`, `argocd/devboard-app.yaml`):
   - Pushing to `main` triggers **GitHub Actions**: **Gitleaks** secret scan + unit/lint tests for Go, React, and Python.
   - Builds multi-stage, non-root Docker images, scans them with **Trivy**, pushes to **Docker Hub** (`madhavkotak/*`), and commits updated SHA image tags back to `k8s/` (`[skip ci]`).
   - **ArgoCD** watches `k8s/` and automatically syncs changes into Amazon EKS.
2. **Edge & Networking** (`us-east-1`):
   - Custom VPC across 2 Availability Zones with 2 public subnets (ELB + NAT Gateway) and 2 private subnets (EKS worker nodes + RDS).
   - User traffic hits **Amazon CloudFront** (HTTPS) → **AWS ELB** (`type: LoadBalancer`) → `devboard-frontend` (Nginx).
   - Nginx serves the React UI on `/` and proxies `/api/*` to `devboard-backend` and `/api/ai/*` to `devboard-ai`.
3. **Runtime & Secrets on EKS**:
   - **EKS Managed Node Group** (`2× t3.large` EC2 instances backed by an Auto Scaling Group) runs `devboard-frontend`, `devboard-backend`, `devboard-ai`, and **Ollama** (`llama3.2:1b`).
   - **Amazon RDS PostgreSQL 16** runs in private subnets with SSL required (`?sslmode=require`).
   - Database credentials are stored in **AWS Secrets Manager** (`devboard/db`) and synced into Kubernetes Secrets by **External Secrets Operator** using **EKS Pod Identity** (zero secrets in Git).
4. **Monitoring** (`monitoring/values.yaml`):
   - **kube-prometheus-stack** provides **Prometheus**, **Alertmanager**, and **Grafana** dashboards for cluster, node, and pod metrics.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, Vite, Tailwind CSS, React Query, Nginx (`nginxinc/nginx-unprivileged`) |
| Backend | Go (Gin), PostgreSQL via `database/sql` + `lib/pq` |
| AI Service | Python 3.13, Flask + Gunicorn (SSE streaming), Ollama (`llama3.2:1b`) |
| Database | Amazon RDS PostgreSQL 16 (AWS) / `postgres:16-alpine` (local Docker) |
| Cloud & K8s | Amazon EKS, EC2 Managed Node Group + ASG, VPC, AWS ELB, CloudFront |
| Secrets | AWS Secrets Manager + External Secrets Operator + EKS Pod Identity |
| CI/CD & GitOps | GitHub Actions, Gitleaks, Trivy, Docker Hub, ArgoCD |
| Observability | Prometheus, Grafana, Alertmanager (`kube-prometheus-stack`) |

---

## Project Structure

```text
.
├── .github/workflows/ci-cd.yml   # CI/CD pipeline (tests, Gitleaks, Trivy, Docker Hub, GitOps bump)
├── ai-service/                   # Python Flask + Gunicorn AI service (Dockerfile, tests)
├── argocd/devboard-app.yaml      # ArgoCD Application watching k8s/
├── backend/                      # Go (Gin) REST API (multi-stage non-root Dockerfile)
├── frontend/                     # React + Vite UI & Nginx reverse proxy (multi-stage Dockerfile)
├── init/postgres/                # Database schema (01_schema.sql) and seed data (02_seed.sql)
├── k8s/                          # Kubernetes manifests synced by ArgoCD
│   ├── 00-namespace.yaml
│   ├── 02-backend.yaml
│   ├── 03-ai-service.yaml
│   ├── 04-frontend.yaml          # Exposes frontend via AWS ELB (type: LoadBalancer)
│   ├── 05-external-secret.yaml   # SecretStore + ExternalSecret (AWS Secrets Manager -> K8s Secret)
│   └── 06-ollama.yaml            # Self-hosted Ollama (llama3.2:1b)
├── monitoring/values.yaml        # Helm values for kube-prometheus-stack
├── docker-compose.yml            # Local full-stack container setup
└── architecture-diagram.jpg      # AWS EKS architecture diagram
```

---

## Quick Start (Local with Docker Compose)

Requires Docker Desktop.

```powershell
docker compose up --build -d
docker compose ps
```

- **Frontend (UI)**: `http://localhost:8081`
- **Backend API**: `http://localhost:8080/health`
- **Stop stack**: `docker compose down` *(add `-v` to wipe the Postgres volume)*

---

## AWS EKS Deployment Summary

1. **VPC (`us-east-1`)**: `10.0.0.0/16`, 2 public subnets (tagged `kubernetes.io/role/elb=1`, auto-assign public IPv4), 2 private subnets, 1 NAT Gateway.
2. **IAM Roles**: EKS Cluster role, EKS Node role, and Pod Identity role (`SecretsManagerReadWrite`) for External Secrets Operator.
3. **EKS & RDS**:
   - Create `devboard-eks` with `eks-pod-identity-agent` add-on + `2× t3.large` Managed Node Group in private subnets.
   - Create `devboard-db` (RDS PostgreSQL 16, private subnets, initial DB `devboard`) and allow port `5432` from the EKS Cluster Security Group.
   - Seed RDS using `init/postgres/01_schema.sql` and `02_seed.sql` (`?sslmode=require`).
4. **Secrets & Pod Identity**:
   - Store `username`, `password`, and `postgres_url` in AWS Secrets Manager (`devboard/db`).
   - Associate `external-secrets/external-secrets` ServiceAccount with the ESO IAM role via EKS Pod Identity.
5. **Helm Installs**:
   ```powershell
   helm install external-secrets external-secrets/external-secrets -n external-secrets --create-namespace --wait
   helm install argocd argo/argo-cd -n argocd --create-namespace --wait
   kubectl apply -f argocd/devboard-app.yaml
   helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace -f monitoring/values.yaml
   ```
6. **CloudFront**: Point CloudFront distribution to the ELB DNS (`HTTP only` origin, `Redirect HTTP to HTTPS`, `CachingDisabled`, `AllViewerExceptHostHeader`, all HTTP methods allowed).

### Accessing Dashboards
```powershell
# ArgoCD UI -> https://localhost:8085 (user: admin)
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
kubectl port-forward svc/argocd-server -n argocd 8085:443

# Grafana -> http://localhost:3000 (admin / admin)
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80

# Prometheus -> http://localhost:9090 | Alertmanager -> http://localhost:9093
kubectl port-forward svc/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090
kubectl port-forward svc/monitoring-kube-prometheus-alertmanager -n monitoring 9093:9093
```

---

## Teardown Order (Avoid Leftover AWS Charges)

1. `kubectl delete -f argocd/devboard-app.yaml` and `kubectl delete ns devboard` *(deletes the AWS ELB cleanly)*.
2. Disable and delete the **CloudFront** distribution.
3. Delete **EKS Managed Node Group** → delete **EKS Cluster**.
4. Delete **RDS** (`devboard-db`, skip final snapshot) and **Secrets Manager** secret (`devboard/db`).
5. Delete **NAT Gateway** → **Release Elastic IP** → delete **VPC**.
