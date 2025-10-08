# DevSphere: High-Level Architecture

## Architecture Overview

DevSphere follows a distributed, microservices-based architecture with three primary layers:

1. **Control Plane:** Centralized management, orchestration, and API services
2. **Edge Layer:** Contributor-hosted agents running on decentralized nodes
3. **Data Layer:** Persistent storage, caching, and analytics

---

## Component Diagram (Text Description)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              INTERNET / CDN                                  │
└───────────────────────────────────┬─────────────────────────────────────────┘
                                    │
                  ┌─────────────────┴──────────────────┐
                  │                                     │
         ┌────────▼─────────┐              ┌──────────▼──────────┐
         │   Web Frontend    │              │   VS Code Web IDE   │
         │   (React/Next.js) │              │   (code-server)     │
         └────────┬──────────┘              └──────────┬──────────┘
                  │                                     │
         ┌────────▼─────────────────────────────────────▼──────────┐
         │              API Gateway (Kong / AWS API GW)             │
         │       (Rate Limiting, Auth, Routing, TLS Termination)   │
         └────────┬─────────────────────────────────────────────────┘
                  │
    ┌─────────────┼─────────────┬─────────────┬─────────────┬──────────────┐
    │             │             │             │             │              │
┌───▼────┐  ┌────▼─────┐  ┌────▼─────┐  ┌───▼─────┐  ┌────▼─────┐  ┌────▼─────┐
│ Auth   │  │ Workspace│  │Marketplace│  │ Billing │  │ Referral │  │Compliance│
│Service │  │ Service  │  │ Service   │  │ Service │  │ Service  │  │ Service  │
└───┬────┘  └────┬─────┘  └────┬─────┘  └───┬─────┘  └────┬─────┘  └────┬─────┘
    │            │             │            │             │             │
    └────────────┴──────┬──────┴────────────┴─────────────┴─────────────┘
                        │
                 ┌──────▼──────┐
                 │  PostgreSQL │
                 │  (Metadata) │
                 └──────┬──────┘
                        │
         ┌──────────────┼──────────────┬──────────────┐
         │              │              │              │
    ┌────▼─────┐  ┌────▼─────┐  ┌────▼─────┐  ┌────▼─────┐
    │  Redis   │  │TimescaleDB│ │  S3/GCS  │  │ Stripe   │
    │ (Cache)  │  │ (Metrics) │ │ (Storage)│  │(Payments)│
    └──────────┘  └───────────┘ └──────────┘  └────┬─────┘
                                                    │
    ┌───────────────────────────────────────────────┘
    │
┌───▼──────────────────────────────────────────────────────────────────────┐
│                          ORCHESTRATION LAYER                              │
│  ┌────────────────┐         ┌──────────────────┐                         │
│  │  Job Scheduler │◄────────┤  Matching Engine │                         │
│  │  (Queue/Worker)│         │  (Node Selector) │                         │
│  └────────┬───────┘         └──────────────────┘                         │
└───────────┼──────────────────────────────────────────────────────────────┘
            │
            │ (Mutual TLS Tunnel)
            │
    ┌───────┴────────┬────────────┬────────────┬────────────┐
    │                │            │            │            │
┌───▼─────────┐  ┌──▼──────────┐ ┌▼──────────┐ ┌▼──────────┐ ┌▼──────────┐
│ Company Pool│  │ Contributor │ │Contributor│ │Contributor│ │Contributor│
│ (Kubernetes)│  │  Node Agent │ │Node Agent │ │Node Agent │ │Node Agent │
│             │  │  + Sandbox  │ │ + Sandbox │ │ + Sandbox │ │ + Sandbox │
└─────────────┘  └─────────────┘ └───────────┘ └───────────┘ └───────────┘
     │                   │              │            │            │
     └───────────────────┴──────────────┴────────────┴────────────┘
                              │
                     ┌────────▼────────┐
                     │  Developer      │
                     │  Workspace      │
                     │ (MicroVM/       │
                     │  Container)     │
                     └─────────────────┘
```

---

## Core Components and Responsibilities

### 1. API Gateway

**Technology:** Kong, AWS API Gateway, or NGINX  
**Responsibilities:**
- TLS termination (Let's Encrypt / ACM certificates)
- Request routing to microservices
- Rate limiting: 100 req/min per user, 1000 req/min per IP
- Authentication: validate JWT tokens, enforce RBAC
- Request/response logging and distributed tracing (OpenTelemetry)

**Endpoints Exposed:**
- `/auth/*` → Auth Service
- `/workspaces/*` → Workspace Service
- `/marketplace/*` → Marketplace Service
- `/billing/*` → Billing Service
- `/referrals/*` → Referral Service
- `/compliance/*` → Compliance Service

---

### 2. Auth Service

**Technology:** Go or Node.js, JWT (RS256), OAuth 2.0  
**Responsibilities:**
- User registration and login
- Social auth: Google OAuth, GitHub OAuth
- JWT issuance and refresh (access token: 15 min, refresh token: 7 days)
- Password hashing: Argon2id
- Session management: Redis-backed with sliding expiration
- Role-based access control (RBAC): developer, contributor, admin

**Database Schema:**
- `users`: id, email, password_hash, role, referrer_id, created_at
- `sessions`: user_id, token_hash, expires_at

**Key APIs:**
- `POST /auth/signup` → Create user account
- `POST /auth/login` → Issue JWT tokens
- `POST /auth/refresh` → Refresh access token
- `POST /auth/logout` → Invalidate session

---

### 3. Workspace Service

**Technology:** Go, Kubernetes client-go, Firecracker SDK  
**Responsibilities:**
- Workspace lifecycle: create, start, stop, delete, snapshot
- Template management: store and retrieve workspace templates
- Provisioning orchestration: assign to company pool or contributor node
- Auto-suspend: stop workspaces idle > 30 minutes
- Port forwarding: proxy workspace ports to public URLs
- Snapshot management: save/restore to S3/GCS

**Database Schema:**
- `workspaces`: id, user_id, template_id, node_id, state, size, preemptible, created_at
- `templates`: id, name, description, image_url, default_size

**Key APIs:**
- `POST /workspaces/create` → Provision workspace
- `GET /workspaces/:id/status` → Get workspace details
- `POST /workspaces/:id/stop` → Stop workspace
- `DELETE /workspaces/:id` → Delete workspace
- `GET /workspaces/:id/url` → Get VS Code URL

**Integration Points:**
- Kubernetes API: for company pool orchestration
- Job Scheduler: enqueue job for contributor nodes
- Billing Service: report usage for metering

---

### 4. Marketplace Service

**Technology:** Go, Redis for caching  
**Responsibilities:**
- Node registry: track available contributor nodes and company pools
- Matching engine: score and rank nodes based on spec, price, latency, reliability
- Surge pricing: apply multipliers based on utilization
- Node health monitoring: heartbeat checks, mark unhealthy nodes unavailable
- Capacity planning: forecast demand and scale company pools

**Database Schema:**
- `nodes`: id, type (company/contributor), specs (cpu, ram, gpu), price, location, reliability_score, state
- `node_metrics`: node_id, timestamp, cpu_usage, ram_usage, fill_rate

**Key APIs:**
- `POST /marketplace/match` → Match request to nodes
- `GET /marketplace/nodes` → List available nodes
- `POST /marketplace/nodes/register` → Register contributor node
- `POST /marketplace/nodes/:id/heartbeat` → Update node health

**Matching Algorithm:**
```
score = (
    0.4 × (1 - normalized_latency) +
    0.3 × reliability_score +
    0.3 × (1 - normalized_price)
)
```

---

### 5. Billing Service

**Technology:** Go or Python, Stripe API  
**Responsibilities:**
- Cost estimation: calculate price before workspace creation
- Usage metering: consume telemetry, calculate charges
- Invoice generation: create monthly invoices with line items
- Prepaid credit: manage user balances, auto-reload
- Payment processing: charge credit cards via Stripe
- Accounting: track revenue, contributor earnings, platform fees

**Database Schema:**
- `billing_accounts`: user_id, balance, auto_reload_enabled, auto_reload_threshold
- `invoices`: id, user_id, period_start, period_end, total, status, pdf_url
- `usage_events`: workspace_id, timestamp, cpu_seconds, ram_gb_seconds, cost

**Key APIs:**
- `GET /billing/estimate` → Estimate cost
- `POST /billing/credits/add` → Add prepaid credits
- `GET /billing/invoices` → List invoices
- `GET /billing/usage` → Get real-time usage

**Integration Points:**
- Stripe API: charge users, process payouts
- TimescaleDB: query usage metrics

---

### 6. Referral Service

**Technology:** Go or Node.js  
**Responsibilities:**
- Referral code generation: unique codes per user
- Tracking: link referees to referrers
- Activation logic: credit after referee meets threshold (10 paid hours)
- Vesting: linear vesting over 6 months for recurring commissions
- Anti-abuse: enforce caps, detect fraud patterns
- Payout calculation: compute referrer earnings from referee activity

**Database Schema:**
- `referrals`: referrer_id, referee_id, code, status (pending/active/banned), activated_at
- `referral_credits`: user_id, amount, vested_amount, source (signup/recurring), created_at

**Key APIs:**
- `POST /referrals/create` → Generate referral code
- `GET /referrals/:id/status` → Get referral details
- `GET /referrals/earnings` → Get referrer earnings

**Activation Rules:**
- Signup credit: $25 to referrer, $10 to referee after 10 paid hours
- Recurring commission: 5% of referee earnings for 6 months, capped at $500, vested linearly

---

### 7. Compliance Service

**Technology:** Go or Python, Stripe Identity API  
**Responsibilities:**
- KYC verification: identity document validation
- Sanctions screening: check against OFAC, EU lists
- Geo-blocking: deny service in restricted jurisdictions
- Tax document generation: 1099-MISC for US contributors
- Audit logging: immutable log of compliance events
- Incident reporting: SLA breach tracking, refund processing

**Database Schema:**
- `kyc_records`: user_id, status (pending/verified/rejected), document_type, verified_at
- `compliance_events`: user_id, event_type, metadata, timestamp

**Key APIs:**
- `POST /compliance/kyc-upload` → Upload KYC documents
- `GET /compliance/kyc-status` → Check verification status
- `POST /compliance/incidents/report` → Report SLA breach
- `GET /compliance/tax-docs` → Get 1099 forms

**Integration Points:**
- Stripe Identity: ID verification
- ComplyAdvantage: sanctions screening
- MaxMind GeoIP: IP-based geo-blocking

---

### 8. Job Scheduler

**Technology:** RabbitMQ or AWS SQS, Go workers  
**Responsibilities:**
- Job queue: enqueue workspace provisioning jobs
- Distributed task processing: workers consume jobs from queue
- Job assignment: send jobs to contributor agents via gRPC
- Retry logic: exponential backoff for failed jobs (3 retries max)
- Dead letter queue: store permanently failed jobs for manual review

**Queue Structure:**
- `jobs.pending` → New jobs awaiting assignment
- `jobs.processing` → Jobs actively being processed
- `jobs.dead_letter` → Failed jobs for manual review

**Job Payload:**
```json
{
  "job_id": "uuid",
  "workspace_id": "uuid",
  "node_id": "uuid",
  "image_url": "registry.devsphere.io/templates/nodejs:18",
  "limits": {
    "cpu_millicores": 2000,
    "ram_mb": 4096,
    "disk_gb": 10
  },
  "env_vars": {"NODE_ENV": "development"}
}
```

---

### 9. Contributor Agent

**Technology:** Go or Rust, runs on contributor machines  
**Responsibilities:**
- Hardware profiling: CPU, RAM, GPU detection, benchmark
- Secure registration: keypair generation, mutual TLS setup
- Job execution: spawn sandboxed workloads (Firecracker/gVisor)
- Resource monitoring: cgroup limits, temp/power telemetry
- Health reporting: send metrics to control plane every 30s
- User controls: local UI for pause/resume, caps, schedules
- Auto-update: check for new agent versions, apply updates

**Configuration File (`~/.devsphere/config.yaml`):**
```yaml
node_id: "uuid"
control_plane_url: "wss://api.devsphere.io"
caps:
  cpu_percent_max: 50
  ram_gb_max: 8
  gpu_percent_max: 0  # GPU disabled by default
  network_mbps_max: 10
schedule:
  - day: "mon-fri"
    start: "18:00"
    end: "08:00"
  - day: "sat-sun"
    start: "00:00"
    end: "23:59"
auto_pause:
  cpu_temp_max: 85
  battery_min: 20
  user_activity_timeout: 60
```

**Key Components:**
- **Profiler:** Detect hardware capabilities, run benchmark suite
- **Sandbox Runtime:** Firecracker (Linux KVM) or gVisor (macOS/Windows)
- **Telemetry Collector:** CPU/RAM/GPU usage, temp, power draw
- **Local UI:** Web UI at `http://localhost:8090` or system tray app

**Security Measures:**
- Signed manifests: verify job images with cosign signatures
- Network isolation: iptables/nftables rules restrict egress
- Mutual TLS: encrypted tunnel to control plane
- Remote attestation: optional TPM-based attestation (future)

---

### 10. Company Pool (Kubernetes Cluster)

**Technology:** EKS/GKE, Kata Containers (Firecracker), Calico CNI  
**Responsibilities:**
- Run guaranteed workspaces with 99.5% SLA
- Autoscaling: horizontal pod autoscaler based on demand
- Persistent storage: EBS/GCE PD volumes for workspace data
- Networking: Calico for pod isolation, Istio for service mesh
- Monitoring: Prometheus for metrics, Grafana for dashboards

**Workspace Pod Spec:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: workspace-abc123
  labels:
    workspace_id: "abc123"
spec:
  runtimeClassName: kata  # Firecracker-based microVM
  containers:
  - name: code-server
    image: registry.devsphere.io/templates/nodejs:18
    resources:
      requests:
        cpu: "2000m"
        memory: "4Gi"
      limits:
        cpu: "2000m"
        memory: "4Gi"
    volumeMounts:
    - name: workspace-data
      mountPath: /workspace
  volumes:
  - name: workspace-data
    persistentVolumeClaim:
      claimName: workspace-abc123-pvc
```

---

## Data Layer

### PostgreSQL (Primary Database)

**Hosted:** AWS RDS, Google Cloud SQL (Multi-AZ, automated backups)  
**Schema:** Users, workspaces, nodes, billing accounts, referrals, compliance records  
**Backup:** Daily snapshots, 30-day retention, point-in-time recovery

### Redis (Cache and Session Store)

**Hosted:** AWS ElastiCache, Redis Labs  
**Use Cases:**
- Session tokens (15-minute TTL)
- Node metadata cache (1-minute TTL)
- Rate limiting counters
- Real-time usage metrics (before flush to TimescaleDB)

### TimescaleDB (Time-Series Metrics)

**Hosted:** Self-managed or Timescale Cloud  
**Schema:** `usage_events` (workspace_id, timestamp, cpu_seconds, ram_gb_seconds, cost)  
**Retention:** 90 days hot data, 2 years cold archive (compression)

### S3/GCS (Object Storage)

**Use Cases:**
- Workspace snapshots
- Container images (OCI registry)
- Invoice PDFs
- Compliance document uploads

---

## Security Architecture

### Zero-Trust Principles

1. **Mutual TLS:** All control plane ↔ agent communication encrypted
2. **Signed Manifests:** Container images signed with cosign, verified before execution
3. **Network Segmentation:** Workspaces isolated via VPC/VNet, egress restricted
4. **Least Privilege:** IAM roles with minimal permissions, no root containers

### Sandboxing Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| Hypervisor | Firecracker (KVM) | Hardware-level isolation |
| Seccomp | Linux syscall filtering | Block dangerous syscalls |
| cgroups v2 | Resource limits | CPU, RAM, I/O quotas |
| Netfilter | iptables/nftables | Egress whitelist enforcement |
| AppArmor/SELinux | Mandatory access control | Restrict file/network access |

### Encryption

- **In Transit:** TLS 1.3, mutual TLS for agent tunnel
- **At Rest:** AES-256 for S3/GCS, encrypted EBS/GCE PD volumes
- **Secrets:** AWS Secrets Manager or HashiCorp Vault for API keys

---

## Observability

### Metrics (Prometheus + Grafana)

- API latency (p50, p95, p99)
- Workspace provisioning time
- Node fill rate
- Billing revenue (GMV)
- Error rates (4xx, 5xx)

### Logging (ELK Stack or AWS CloudWatch)

- Centralized logging for all services
- Structured JSON logs (OpenTelemetry)
- Log retention: 30 days

### Tracing (Jaeger or AWS X-Ray)

- Distributed tracing for cross-service requests
- Identify bottlenecks in provisioning flow

### Alerting (PagerDuty or Opsgenie)

- API error rate > 1% → Page on-call engineer
- Workspace provisioning failure rate > 5% → Alert
- Node connectivity loss > 10% of fleet → Alert

---

## Scaling Strategy

### Horizontal Scaling

- **API Gateway:** Autoscale based on request rate (target: 70% CPU)
- **Microservices:** Kubernetes HPA (Horizontal Pod Autoscaler), 2-10 replicas per service
- **Company Pool:** Kubernetes Cluster Autoscaler, 3-100 nodes

### Database Scaling

- **PostgreSQL:** Read replicas for analytics queries, connection pooling (PgBouncer)
- **Redis:** Cluster mode for high throughput (sharding)
- **TimescaleDB:** Compression, continuous aggregates for rollups

### Edge Scaling

- **CDN:** CloudFront or Cloudflare for static assets, VS Code web bundles
- **Regional Deployment:** Multi-region control plane (us-east-1, eu-west-1, ap-south-1)

---

## Disaster Recovery

- **RTO (Recovery Time Objective):** 4 hours
- **RPO (Recovery Point Objective):** 1 hour (database backups)
- **Multi-Region Failover:** Active-passive setup, DNS failover via Route 53
- **Workspace Snapshots:** Auto-snapshot every 5 minutes, stored in S3 with cross-region replication

---

## Cost Assumptions (Monthly)

| Component | Provider | Cost |
|-----------|----------|------|
| API Gateway + ELB | AWS | $500 |
| PostgreSQL RDS | AWS (db.r6g.xlarge Multi-AZ) | $600 |
| Redis ElastiCache | AWS (cache.r6g.large) | $200 |
| TimescaleDB | Self-managed EC2 | $300 |
| S3 Storage | AWS (1 TB) | $25 |
| Company Pool K8s | AWS EKS (10 nodes) | $2000 |
| Bandwidth | AWS (10 TB) | $900 |
| **Total Infrastructure** | | **$4525/month** |

**Assumptions:** 1000 active workspaces, 60% on contributor nodes (40% on company pools)

---

**Version:** 1.0  
**Last Updated:** [YYYY-MM-DD]
