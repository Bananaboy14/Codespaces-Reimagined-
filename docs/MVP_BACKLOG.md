# DevSphere: 12-Week MVP Backlog

## Sprint Overview

| Sprint | Weeks | Theme | Key Deliverables |
|--------|-------|-------|------------------|
| 1 | 1–2 | Foundation | Auth, control plane skeleton, legal policies |
| 2 | 3–4 | Developer Core | VS Code integration, company pool provisioning |
| 3 | 5–6 | Contributor Core | Agent install, profiling, sandbox runtime |
| 4 | 7–8 | Marketplace | Matching engine, preemptible instances, metering |
| 5 | 9–10 | Monetization | Stripe integration, referrals, anti-abuse |
| 6 | 11–12 | Launch Prep | Security hardening, KYC, pilot, launch checklist |

---

## Sprint 1: Foundation (Weeks 1–2)

### Goals
- Establish core infrastructure and authentication
- Create legal framework prohibiting unauthorized mining
- Deploy control plane skeleton

### Stories

**S1.1: Control Plane Infrastructure (8 pts)**
- Set up AWS/GCP project, VPC, security groups
- Deploy API gateway (Kong or AWS API Gateway)
- Configure PostgreSQL RDS (multi-AZ) for persistent data
- Set up Redis for session/cache layer
- Deploy monitoring stack: Prometheus + Grafana

**S1.2: Authentication and Authorization (5 pts)**
- Implement JWT-based auth with 24-hour expiry
- SSO integration: Google, GitHub OAuth
- Role-based access control (RBAC): developer, contributor, admin
- API endpoints: `POST /auth/signup`, `POST /auth/login`, `POST /auth/refresh`
- Password reset flow with email verification

**S1.3: Basic Web UI (3 pts)**
- React/Next.js scaffold with Tailwind CSS
- Landing page with value propositions
- Sign-up/login forms
- Empty dashboard placeholders (workspaces, billing, settings)

**S1.4: Legal and Policy Documents (3 pts)**
- Terms of Service: explicit mining prohibition, contributor consent, liability limitations
- Acceptable Use Policy: workload restrictions, egress rules, enforcement
- Privacy Policy: GDPR/CCPA compliance, data retention (30 days telemetry, 7 years financial)
- Contributor Agreement: revenue share, tax responsibilities, termination rights

**S1.5: Contributor Agent Stub (3 pts)**
- Golang or Rust CLI stub: `devsphere-agent --register`
- Hardware profiling: CPU cores, RAM, disk, GPU detection (nvidia-smi)
- Secure registration: generate agent keypair, exchange with control plane
- Placeholder for workload execution (returns mock metrics)

### Sprint 1 Acceptance Criteria
- [ ] User can sign up, log in, and see empty dashboard
- [ ] Legal documents accessible at /terms, /privacy, /aup
- [ ] Contributor can download agent and register node (no workloads yet)
- [ ] Control plane APIs respond with 200 OK for health checks
- [ ] Monitoring dashboards show API latency and error rates

---

## Sprint 2: Developer Core (Weeks 3–4)

### Goals
- Integrate VS Code web for browser IDE experience
- Enable workspace provisioning on company-managed pools
- Implement cost estimation

### Stories

**S2.1: VS Code Web Integration (8 pts)**
- Deploy code-server (open-source VS Code web)
- Dockerfile for workspace image: Ubuntu 22.04, Node.js 18, Python 3.11, git, common extensions
- Reverse proxy: NGINX with WebSocket support for terminal
- Port forwarding: expose workspace ports 3000-3010 via proxy

**S2.2: Company Pool Orchestration (8 pts)**
- Kubernetes cluster for company pools (EKS/GKE, 3 nodes, n2-standard-4)
- CRD for Workspace: spec (image, CPU, RAM, disk), status (running/stopped/failed)
- Controller reconciles Workspaces → Kubernetes Pods with Firecracker-based Kata Containers
- Persistent storage: EBS/GCE PD volumes, 10 GB per workspace

**S2.3: Workspace Lifecycle API (5 pts)**
- `POST /workspaces/create`: template_id, size (small/medium/large), preemptible (false for MVP)
- `GET /workspaces/:id/status`: returns URL, state, uptime, cost_so_far
- `POST /workspaces/:id/stop`: graceful shutdown, save snapshot to S3
- `DELETE /workspaces/:id`: destroy and clean up resources
- Auto-suspend: cron job stops workspaces idle > 30 minutes

**S2.4: Cost Estimation Engine (3 pts)**
- Pricing table: small ($0.03/hour), medium ($0.06/hour), large ($0.12/hour)
- `GET /billing/estimate?size=medium&hours=40` → returns total cost
- Display estimate on workspace creation form before confirm

**S2.5: Template Gallery (3 pts)**
- Seed database with 5 templates: Blank (Ubuntu), Node.js, Python, React, Python + Jupyter
- Template metadata: name, description, image_tag, default_size, icon
- Template selection UI with search and filters

### Sprint 2 Acceptance Criteria
- [ ] User can create a workspace, open VS Code in browser, and run code
- [ ] Workspace provisions within 60 seconds
- [ ] User sees cost estimate before creation
- [ ] User can stop/delete workspace from dashboard
- [ ] Workspace auto-suspends after 30 minutes of inactivity

---

## Sprint 3: Contributor Core (Weeks 5–6)

### Goals
- Full contributor agent installation and configuration
- Sandbox runtime with resource limits
- Earnings dashboard for contributors

### Stories

**S3.1: Contributor Agent Full Install (8 pts)**
- Installation wizard: OS detection (Linux/macOS/Windows), download binary, systemd/launchd service setup
- Configuration UI (web-based or TUI): set CPU/RAM/GPU caps, time windows, network limits
- Benchmark suite: measure vCPU performance (PassMark equivalent), network latency to control plane
- Secure tunnel: establish mutual TLS connection to control plane, heartbeat every 30 seconds

**S3.2: Sandbox Runtime (13 pts - largest story)**
- Firecracker integration: spawn microVM for each workspace, 2 vCPU, 4 GB RAM default
- gVisor alternative for non-KVM environments (macOS, WSL2)
- cgroup v2 limits: CPU quota, RAM limit, disk I/O throttling
- Network isolation: iptables rules deny all except whitelist (pypi.org, npmjs.com, github.com, *.amazonaws.com)
- Health telemetry: collect CPU temp (lm-sensors), power draw (if available), CPU/RAM usage every 30 seconds

**S3.3: Auto-Pause Logic (5 pts)**
- Pause triggers: CPU temp > 85°C, battery < 20%, user activity (mouse/keyboard within 60s)
- Resume conditions: temp < 75°C, battery > 30%, no user activity for 5 minutes
- Notification: desktop notification (notify-send/macOS Notification Center) on pause/resume

**S3.4: Contributor Dashboard (5 pts)**
- Web dashboard at /contributor/dashboard
- Real-time widgets: active jobs, current usage (CPU/RAM/GPU), earnings today/week/month
- Charts: fill rate over time, hourly revenue, comparison to network average
- Controls: pause/resume all jobs, adjust caps, view job history

**S3.5: Job Execution Flow (5 pts)**
- Control plane sends job to agent: `POST /agent/jobs/start` with image_url, limits, env_vars
- Agent pulls image (OCI registry), verifies signature (cosign), spawns microVM
- Job runs, agent streams logs to control plane
- Job completion: agent reports exit code, resource usage, cleanup

### Sprint 3 Acceptance Criteria
- [ ] Contributor can install agent on Linux/macOS
- [ ] Agent successfully benchmarks hardware and registers with control plane
- [ ] Agent spawns sandbox when assigned a job (mock workload)
- [ ] Contributor dashboard shows active jobs and mock earnings
- [ ] Auto-pause activates when temp exceeds threshold (test with stress tool)

---

## Sprint 4: Marketplace (Weeks 7–8)

### Goals
- Implement matching engine to assign workspaces to contributor nodes
- Enable preemptible instances
- Real-time usage metering

### Stories

**S4.1: Matching Engine (13 pts)**
- Matching algorithm: score nodes by (latency × 0.4 + reliability × 0.3 + price × 0.3)
- `POST /marketplace/match`: accepts specs (vCPU, RAM, gpu), geo_pref (us-east, eu-west, any), max_price
- Returns ranked list of 3 nodes with ETA, price, reliability score
- Fallback: if no contributor nodes available, assign to company pool
- Distributed lock: prevent double-booking nodes

**S4.2: Preemptible Instances (8 pts)**
- User can select "preemptible" flag on workspace creation (50% discount)
- Preemptible workspaces may be evicted if higher-priority guaranteed workspace requested
- Grace period: 60-second warning, auto-snapshot, then terminate
- Notification: email + in-app alert on eviction with snapshot restore link

**S4.3: Live Usage Metering (8 pts)**
- Metering service: consume telemetry from agents (CPU-seconds, RAM-GB-seconds) every 30 seconds
- Calculate cost: sum(resource_units × pricing_rate) over time window
- `GET /workspaces/:id/usage` → returns real-time usage and cost
- Store usage events in TimescaleDB or ClickHouse for analytics

**S4.4: Surge Pricing (3 pts)**
- Monitor global utilization: (active_workspaces / total_capacity)
- Apply multiplier: 1.5× at 80% utilization, 2× at 95%
- Display surge pricing indicator: "High demand: 1.5× pricing active"

**S4.5: Node Reliability Scoring (3 pts)**
- Track per-node: uptime %, job success rate, avg response time
- Reliability score = 0.5 × uptime + 0.3 × success_rate + 0.2 × (1 - normalized_latency)
- Nodes with score < 0.7 demoted to "preemptible only"

### Sprint 4 Acceptance Criteria
- [ ] User workspace request successfully matched to contributor node
- [ ] Workspace provisions on contributor node within 90 seconds
- [ ] Live usage meter updates every 30 seconds in UI
- [ ] Preemptible workspace evicted and restored from snapshot (manual test)
- [ ] Surge pricing activates when utilization > 80% (load test)

---

## Sprint 5: Monetization (Weeks 9–10)

### Goals
- Stripe integration for billing and payouts
- Referral tracking MVP
- Anti-abuse basics

### Stories

**S5.1: Stripe Connect Integration (8 pts)**
- Stripe Connect onboarding: collect bank/PayPal info, Stripe Identity KYC
- Payment methods: credit card (Stripe Elements), prepaid credit (store balance in DB)
- Billing flow: charge user at workspace creation (prepaid) or hourly (postpaid for Pro tier)
- Invoice generation: PDF with line items, send via email weekly

**S5.2: Contributor Payouts (8 pts)**
- Payout dashboard: pending balance, processing payouts, completed history
- `POST /payments/payout-request`: method (bank/paypal/usdc), amount
- Payout schedule: cron job Fridays, transfers ≥ $50 balances via Stripe payouts
- Hold period: 7 days after first job completion (chargeback protection)
- Tax documents: generate 1099-MISC for US contributors > $600/year

**S5.3: Referral Tracking MVP (5 pts)**
- `POST /referrals/create` → generates unique code (e.g., ALICE-X7F3)
- Track referee signups: store referrer_id in user record
- Activation logic: after referee completes 10 paid hours, credit referrer $25, referee $10
- Referral dashboard: pending/vested credits, referee status (pending/active)

**S5.4: Anti-Abuse Basics (5 pts)**
- Device fingerprinting: FingerprintJS to detect duplicate accounts
- Referral limits: max 10 referrals per user per quarter
- KYC enforcement: require Stripe Identity verification before first payout
- Admin tools: flag suspicious accounts, manual review queue

**S5.5: Prepaid Credit System (3 pts)**
- User can add credits: $10/$50/$100 packages (10% bonus on $100)
- Auto-reload: enable threshold-based reload ($20 remaining → add $50)
- Credit balance displayed on dashboard, deducted in real-time

### Sprint 5 Acceptance Criteria
- [ ] User can add $50 credit via Stripe, see balance update
- [ ] Contributor completes KYC and requests payout, receives ACH transfer (Stripe sandbox)
- [ ] Referral code generated, referee signup tracked, credits awarded after 10 hours
- [ ] Duplicate account creation blocked by fingerprinting (test with incognito)

---

## Sprint 6: Launch Prep (Weeks 11–12)

### Goals
- Security hardening and compliance
- Pilot with 20 early-access users
- Launch checklist and KPIs

### Stories

**S6.1: Security Hardening (8 pts)**
- Image scanning: integrate Trivy, reject images with HIGH/CRITICAL CVEs
- Binary detection: scan workspace images for known mining binaries (xmrig, ethminer)
- Runtime monitoring: detect CPU usage > 90% for 5+ minutes, GPU kernel anomalies
- Incident response: auto-terminate suspicious jobs, notify contributor, suspend user account
- Penetration test: hire external firm (deferred to Month 4, plan in Sprint 6)

**S6.2: KYC Flow (5 pts)**
- Stripe Identity integration: ID verification (driver's license, passport)
- Sanctions screening: check against OFAC list via Stripe or ComplyAdvantage
- Geo-blocking: deny signups from sanctioned countries (IP geolocation + billing address)
- Admin panel: manual review queue for flagged verifications

**S6.3: Mining Detection Heuristics (5 pts)**
- CPU pattern analysis: high utilization (>90%) + low I/O + no network activity = flag
- GPU kernel signatures: detect mining kernels via CUDA/OpenCL API telemetry
- Network flow: detect outbound connections to known mining pools (SparkPool, F2Pool)
- Remediation workflow: 1st offense → warning + job kill, 2nd → 30-day ban, 3rd → permanent

**S6.4: Pilot Program (5 pts)**
- Recruit 20 early-access users: 10 developers, 10 contributors
- Cohort: 5 indie devs, 5 bootcamp students, 5 desktop contributors, 5 homelab contributors
- Success criteria: ≥ 60% fill rate, ≥ 80% NPS, zero critical bugs
- Feedback sessions: 2 user interviews/week, iterate on UX pain points

**S6.5: Launch Checklist and KPIs (3 pts)**
- Checklist: legal review complete, SOC 2 prep started, bug bounty live, status page, support docs
- KPIs dashboard: GMV, active users, fill rate, CAC, NPS
- Launch announcement: blog post, Product Hunt submission, dev community outreach (Reddit, HN)
- Post-launch monitoring: on-call rotation, incident runbooks

**S6.6: Documentation and Support (3 pts)**
- Developer docs: quickstart, API reference, templates guide, pricing calculator
- Contributor docs: agent install, configuration, troubleshooting, payout FAQs
- Support channels: Discord community, email support (target: 24-hour response)
- Status page: uptime.devsphere.io with real-time incident updates

### Sprint 6 Acceptance Criteria
- [ ] Mining detection script flags test workload running xmrig
- [ ] User completes KYC, identity verified within 2 minutes
- [ ] Pilot program launches with 20 users, ≥ 15 active by end of week 2
- [ ] Launch checklist 100% complete, all docs published
- [ ] KPI dashboard live with real data

---

## Definition of Done (All Sprints)

- [ ] Code reviewed and approved by 2+ engineers
- [ ] Unit tests: ≥ 80% coverage for business logic
- [ ] Integration tests: API endpoints validated with Postman/Newman
- [ ] Security review: no HIGH/CRITICAL findings from linter (gosec, semgrep)
- [ ] Documentation: API changes documented in Swagger/OpenAPI
- [ ] Demo: feature demoed to product team in sprint review
- [ ] Deployed to staging: validated in staging environment
- [ ] Monitoring: alerts configured for new endpoints/services

---

## Sprint Velocity Assumptions

- Team: 5 engineers (2 backend, 1 frontend, 1 DevOps, 1 full-stack)
- Sprint capacity: 120 story points / 2 weeks (24 points/week/engineer)
- Story point scale: 1 = 2 hours, 3 = 0.5 day, 5 = 1 day, 8 = 2 days, 13 = 3 days

---

## Risk Mitigation

**Sprint 1–2 Risks:**
- VS Code web deployment complexity → Mitigation: use official code-server Helm chart
- Auth integration delays → Mitigation: use Auth0/Clerk SaaS instead of custom

**Sprint 3–4 Risks:**
- Firecracker performance issues on macOS (no KVM) → Mitigation: gVisor fallback
- Matching engine latency > 5s → Mitigation: cache node metadata in Redis, optimize query

**Sprint 5–6 Risks:**
- Stripe Connect approval delay (2-week SLA) → Mitigation: apply during Sprint 1
- Pilot user acquisition < 20 → Mitigation: leverage personal networks, offer $50 launch credit

---

## Post-MVP Roadmap (Weeks 13+)

**Month 4–6:**
- GPU workload support (NVIDIA T4, A100 passthrough)
- Enterprise tier: SSO (SAML/OKTA), custom SLAs, volume discounts
- Advanced referrals: recurring commission with vesting, tiered bonuses

**Month 7–12:**
- On-premises connector: hybrid cloud with enterprise-owned nodes
- Mobile app: iOS/Android contributor monitoring and earnings
- Token exploration: legal review for utility token (compute credits)

---

**Version:** 1.0  
**Last Updated:** [YYYY-MM-DD]  
**Sprint Start Date:** [YYYY-MM-DD]
