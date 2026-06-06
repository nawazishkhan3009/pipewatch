# PipeWatch

> CI/CD pipeline monitoring across GitHub Actions — deployed on AWS and Oracle Cloud.

PipeWatch is a Go-based application that gives engineering teams a unified view of their GitHub Actions pipeline health across every repository in their organisation. Instead of clicking through the GitHub UI repo by repo, PipeWatch aggregates run statuses, surfaces failures in real time, and tracks trends over time — all from a single dashboard.

---

## Why PipeWatch

Large engineering orgs accumulate dozens of repositories, each with their own workflows. Spotting a broken deploy, a flaky test suite, or a blocked release means jumping between tabs or waiting for a Slack alert that may never come. PipeWatch solves this by pulling everything into one place:

- See all pipeline runs across your org at a glance
- Know immediately which repo, branch, and workflow is failing
- Track run history to identify consistently flaky pipelines
- Get notified before a broken build blocks a release

---

## Learnings

This is also a deliberate learning project. By building and deploying PipeWatch end to end, you will get hands-on experience with:

**Go development**
- Structuring a production-grade Go application (`cmd/`, `internal/`, `pkg/` layout)
- Writing a polling loop and handling rate limits against a third-party REST API (GitHub Actions API)
- Processing webhook payloads and verifying HMAC signatures
- Designing clean interfaces so the same business logic works with different storage backends

**Cloud infrastructure — AWS**
- Containerising a Go service and pushing images to ECR
- Running containers on ECS Fargate with task definitions, IAM roles, and VPC networking
- Storing time-series run data in DynamoDB (table design, GSIs, TTL for auto-expiry)
- Triggering scheduled tasks with EventBridge
- Serving a static frontend from S3 behind CloudFront
- Managing secrets safely with SSM Parameter Store

**Cloud infrastructure — Oracle Cloud (OCI)**
- Deploying the same workload using OCI Container Instances and the Ampere A1 ARM shape
- Using OCI NoSQL Database as a DynamoDB equivalent
- Wiring up OCI Functions + Events for scheduled ingestion
- Understanding how the same architecture maps to a different cloud provider's primitives

**Infrastructure as code**
- Writing Terraform modules for both AWS and OCI deployments
- Managing remote state, workspaces, and environment-specific variable files
- Practicing the plan → review → apply workflow

**Observability**
- Structured logging in Go with `log/slog`
- Emitting custom CloudWatch metrics (AWS) and OCI Monitoring metrics (OCI)
- Setting up basic alerting when pipelines fail or the ingestion service goes silent

**Software design patterns**
- Repository pattern for decoupling storage from business logic
- Polling vs. event-driven ingestion and the trade-offs between them
- Configuration-driven behaviour (watched repos, polling intervals, alert thresholds) via YAML

---

## Goals

- **Visibility** — a single dashboard showing the real-time status of every GitHub Actions workflow run across all watched repositories
- **Actionability** — surface failures with enough context (repo, branch, commit, actor) to act without opening GitHub
- **Trend awareness** — per-workflow run history and success rates to distinguish one-off failures from systemic problems
- **Multi-cloud deployment** — independent deployments on AWS and Oracle Cloud using each platform's native services; no cross-cloud dependencies
- **Operational simplicity** — a small Go binary, minimal infrastructure, and a plain YAML config file; nothing that requires a dedicated ops team to maintain

---

## Scope

### In scope

- GitHub Actions as the sole CI/CD source (v1)
- Org-wide monitoring: all repos listed in `pipewatch.yaml`, or an entire GitHub organisation via the org-level API
- Per-run detail: status, duration, triggering actor, branch, commit SHA, and workflow name
- Run history sparklines and per-workflow success rates
- Status filtering and repo/workflow search
- Deployment on AWS (v1), with Oracle Cloud to follow as an independent deployment target
- Webhook-based real-time updates with a polling fallback

### Out of scope (v1)

- Other CI/CD providers (CircleCI, GitLab CI, Jenkins, etc.)
- Deployment pipeline triggering or re-runs from within PipeWatch
- Custom alerting rules beyond basic failure notifications
- Multi-tenant / SaaS mode
- Fine-grained RBAC beyond GitHub token scoping
- Frontend / UI design — the dashboard UI is auto-generated and not hand-crafted; this project focuses on the backend, infrastructure, and deployment layers

---

## Architecture overview

```
GitHub Actions API  ──►  Ingestion service (Go)  ──►  Storage (DynamoDB / equivalent)
        │                        │                              │
   Webhooks (live)           Polling fallback              Query API (Go)
                                                               │
                                                         Web dashboard
```

Each cloud deployment uses that platform's native primitives:

| Layer | AWS | Oracle Cloud (OCI) |
|---|---|---|
| Compute | ECS Fargate | Container Instances |
| Storage | DynamoDB | NoSQL Database |
| Scheduling | EventBridge | Events + Functions |
| Secrets | SSM Parameter Store | Vault |
| CDN / hosting | S3 + CloudFront | Object Storage + CDN |

---

## Estimated monthly cost

These are approximate costs for a light workload: one ingestion container running 24/7 (0.25 vCPU / 512 MB), polling every 60 seconds across ~10 repos, with a low-traffic dashboard frontend. Costs will vary with usage.

### AWS

| Service | Usage assumption | Est. monthly cost |
|---|---|---|
| ECS Fargate | 1 task, 0.25 vCPU, 0.5 GB, 24/7 | ~$7–10 |
| DynamoDB | On-demand, <1 GB storage, light R/W | ~$1–3 |
| S3 + CloudFront | Static frontend, <1 GB, low traffic | ~$0.50–1 |
| SSM Parameter Store | Standard parameters | Free |
| EventBridge | Scheduled rules | Free (first 14M events/mo) |
| ECR | Container image storage | ~$0.10 |
| CloudWatch Logs | Basic log retention | ~$0.50–1 |
| **Total** | | **~$9–15 / month** |

**AWS free tier:** DynamoDB (25 GB storage, 200M requests/month), CloudFront (1 TB transfer, 10M requests/month), S3 (5 GB storage), Lambda (1M requests/month), and CloudWatch basic metrics are all always-free. ECS Fargate has no free tier — it is the main cost driver. New accounts (created after July 2025) receive $\$$100 in signup credits plus up to $100 from onboarding activities, which can cover several months of running this project.

### Oracle Cloud (OCI)

| Service | Usage assumption | Est. monthly cost |
|---|---|---|
| Container Instances (A1 Ampere) | 1 OCPU, 2 GB RAM, 24/7 | Free (within Always Free) |
| OCI NoSQL Database | 3 tables, <25 GB, light R/W | Free (within Always Free) |
| Object Storage | Static frontend | Free (20 GB Always Free) |
| OCI Functions + Events | Scheduled ingestion trigger | Free (2M invocations/mo) |
| OCI Vault | Secret storage | Free (20 keys Always Free) |
| Networking / egress | Low traffic | Free (10 TB egress/mo) |
| **Total** | | **~$0 / month** |

**OCI Always Free tier:** OCI's free tier is notably generous and permanent (no expiry). The Ampere A1 shape provides 3,000 OCPU-hours and 18,000 GB-hours per month at no cost — enough to run this workload indefinitely. OCI NoSQL Database includes 133M reads/writes per month and 25 GB per table across up to 3 tables. All of these limits are always-free, not trial credits. New accounts also receive $300 in trial credits valid for 30 days to experiment with paid services.

> **Note:** Costs above are estimates based on public list prices as of mid-2025. Always verify current pricing with the [AWS Pricing Calculator](https://calculator.aws) and [OCI Cost Estimator](https://www.oracle.com/cloud/costestimator.html) before planning a budget.

Watched repositories and org-level settings are defined in a single `pipewatch.yaml` file:

```yaml
github:
  token_secret: "ssm:/pipewatch/github-token"   # resolved at runtime from the secret store
  org: pipewatch                                 # watch all repos in this org, or…
  repos:                                         # …list specific repos instead
    - pipewatch/core
    - pipewatch/api-gateway
    - pipewatch/web-ui

polling:
  interval_seconds: 60
  webhook_enabled: true

alerts:
  slack_webhook_secret: "ssm:/pipewatch/slack-webhook"
  notify_on: [failure, cancelled]
```

---

## Getting started

> Prerequisites: Go 1.22+, AWS CLI configured, a GitHub token with `repo` and `read:org` scopes.

```bash
# Clone the repository
git clone https://github.com/your-org/pipewatch.git
cd pipewatch

# Copy and edit the config
cp pipewatch.example.yaml pipewatch.yaml

# Run locally
go run ./cmd/pipewatch --config pipewatch.yaml

# Build
go build -o pipewatch ./cmd/pipewatch
```

Infrastructure provisioning (Terraform) and container deployment instructions are in [`docs/deploy-aws.md`](docs/deploy-aws.md).

---

## Project status

| Milestone | Status |
|---|---|
| Dashboard UI (mock data) | ✅ Complete |
| Go project scaffold | 🔲 Planned |
| GitHub Actions polling layer | 🔲 Planned |
| Webhook ingestion | 🔲 Planned |
| AWS deployment (ECS + DynamoDB) | 🔲 Planned |
| Oracle Cloud deployment | 🔲 Planned |

---

## Tech stack

**Language**
- Go 1.22+ — core application, ingestion service, and query API

**APIs & integrations**
- GitHub Actions REST API — pipeline run data (`/repos/{owner}/{repo}/actions/runs`, `/orgs/{org}/actions/runs`)
- GitHub Webhooks — real-time push events with HMAC-SHA256 signature verification

**AWS (v1 deployment)**
- ECS Fargate — containerised Go service, no EC2 management
- DynamoDB — run history storage, on-demand capacity, TTL for auto-expiry
- EventBridge — scheduled polling trigger
- SSM Parameter Store — GitHub token and webhook secret storage
- S3 + CloudFront — static frontend hosting and CDN
- ECR — container image registry
- CloudWatch — logs and metrics

**Oracle Cloud / OCI (v2 deployment)**
- Container Instances (Ampere A1) — ARM-based container hosting, Always Free eligible
- OCI NoSQL Database — run history storage, equivalent to DynamoDB
- OCI Functions + Events — scheduled ingestion trigger
- OCI Vault — secret management
- Object Storage + CDN — static frontend hosting

**Infrastructure as code**
- Terraform — AWS and OCI modules, remote state, per-environment `.tfvars`

**Containerisation**
- Docker — multi-stage builds for a minimal Go binary image
- ECR (AWS) / OCIR (OCI) — container registries

**Observability**
- `log/slog` — structured logging (Go standard library, 1.21+)
- CloudWatch Logs + Metrics (AWS)
- OCI Logging + Monitoring (OCI)

**Frontend / UI**
- Auto-generated dashboard (not hand-crafted) — HTML, CSS, vanilla JS
- Served as a static site via S3/CloudFront (AWS) or Object Storage/CDN (OCI)

**Configuration**
- YAML (`pipewatch.yaml`) — watched repos, polling interval, alert targets
- Environment variables — runtime overrides for secrets and region settings