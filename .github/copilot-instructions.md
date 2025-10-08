# DevSphere: Decentralized Compute Marketplace & Browser IDE

## Product Requirements Document (PRD)

### Vision
DevSphere is a decentralized, opt-in compute marketplace and browser IDE that provisions ephemeral developer environments on contributor-hosted nodes and company-managed pools.

### Core Principles
- **Explicit Consent**: All contributors must explicitly opt in with full transparency
- **Transparent Economics**: Clear billing, earnings, and fee structures
- **Security First**: Sandboxed isolation, no unauthorized workloads
- **Legal Compliance**: KYC/AML, geo-blocking, GDPR/CCPA adherence
- **Anti-Abuse**: Detection and prevention of mining and referral fraud
- **Fair Payouts**: Transparent referral and contributor compensation

### User Stories (Prioritized)

#### P0 - Critical
1. **As a developer**, I need a browser-based VS Code IDE so I can code from anywhere without local setup
2. **As a contributor**, I need explicit control over my hardware contribution (CPU/GPU caps, schedules) so I maintain sovereignty over my machine
3. **As a developer**, I need upfront cost estimates and live usage meters so I can control spending
4. **As a platform**, we must detect and block crypto mining workloads to maintain trust and legality

#### P1 - High Priority
5. **As a contributor**, I need to see real-time earnings and request payouts so I'm compensated fairly
6. **As a developer**, I need environment templates and snapshots so I can start productive work quickly
7. **As an enterprise user**, I need SLA guarantees and priority access so I can rely on the platform
8. **As a referrer**, I need transparent referral tracking with anti-abuse protections so I'm incentivized to grow the platform

#### P2 - Medium Priority
9. **As a developer**, I need port forwarding and git integration so I can test web apps and manage code
10. **As a contributor**, I need thermal/power monitoring with auto-pause so my hardware stays safe
11. **As an admin**, I need KYC/AML workflows for high-value payouts to ensure regulatory compliance

### Acceptance Criteria
- Browser IDE loads within 5 seconds on 10Mbps connection
- Workspace provisioning completes within 60 seconds for standard instances
- 99.5% uptime for guaranteed instances, 95% for preemptible
- Mining detection accuracy >99% with <0.1% false positive rate
- Contributor earnings dashboard updates within 5 minutes of usage
- KYC verification completes within 24 hours for standard cases

---

## 12-Week MVP Backlog

### Sprint 1 (Weeks 1-2): Foundation
**Deliverables**:
- Control plane API skeleton (FastAPI/Express)
- Auth service with JWT/SSO integration
- Basic web UI shell (React/Vue)
- Legal terms banning unauthorized mining
- Contributor agent stub (Go/Rust)
- Database schema (PostgreSQL)

**Acceptance**: Auth flow works, basic UI renders, legal docs reviewed

### Sprint 2 (Weeks 3-4): Developer Core
**Deliverables**:
- VS Code web integration (code-server/OpenVSCode)
- Company pool workspace provisioning
- Template library (basic stacks: Node, Python, Java)
- Billing estimate API
- Workspace lifecycle management

**Acceptance**: Can create, access, and destroy workspace on company pool

### Sprint 3 (Weeks 5-6): Contributor Onboarding
**Deliverables**:
- Contributor agent full install (Windows/Mac/Linux)
- Hardware profiling and benchmarking
- Sandbox runtime (Docker/Firecracker)
- Earnings dashboard UI
- Local contributor controls UI

**Acceptance**: Contributor can install agent, see earnings estimate, set caps

### Sprint 4 (Weeks 7-8): Marketplace Matching
**Deliverables**:
- Matching engine (specs → available nodes)
- Contributor node integration
- Preemptible vs guaranteed instance types
- Live usage meter and billing
- Price calculation service

**Acceptance**: Developer can provision workspace on contributor node with cost tracking

### Sprint 5 (Weeks 9-10): Payments & Referrals
**Deliverables**:
- Stripe Connect integration (sandbox)
- Payout request flow
- Referral link generation and tracking
- Referral credit calculation
- Basic anti-abuse (rate limits, device fingerprinting)

**Acceptance**: Can request payout, generate referral link, track credits

### Sprint 6 (Weeks 11-12): Security & Pilot
**Deliverables**:
- Security hardening (egress rules, cgroups limits)
- Container image scanning (Trivy/Clair)
- Mining detection heuristics (CPU pattern analysis)
- KYC flow (identity verification partner)
- Partner pilot with 10 beta users
- Launch KPI dashboard

**Acceptance**: Pilot runs successfully, mining detection tested, KYC verified

---

## High-Level Architecture

### Components & Responsibilities

#### Control Plane
- **API Gateway**: Request routing, rate limiting, auth validation
- **Auth Service**: User management, SSO, JWT issuance
- **Workspace Orchestrator**: Lifecycle management, health checks
- **Matching Engine**: Marketplace logic, node selection, pricing
- **Billing Service**: Usage tracking, invoicing, estimates
- **Referral Service**: Link generation, credit calculation, fraud detection
- **Compliance Service**: KYC/AML workflows, geo-blocking
- **Monitoring Service**: Metrics aggregation, alerting, dashboards

#### Edge (Contributor Nodes)
- **Contributor Agent**: Secure daemon, hardware profiling, telemetry
- **Sandbox Runtime**: Container/microVM orchestration (Docker, Firecracker, gVisor)
- **Secure Tunnel**: Mutual TLS connection to control plane
- **Local UI**: System tray app for caps, schedules, earnings

#### Data Layer
- **Primary DB**: PostgreSQL (users, workspaces, billing, referrals)
- **Time-Series DB**: InfluxDB/TimescaleDB (metrics, telemetry)
- **Object Storage**: S3-compatible (templates, snapshots, artifacts)
- **Cache**: Redis (sessions, rate limits, hot data)

#### External Services
- **Payment Processing**: Stripe Connect, optional crypto rails
- **Identity Verification**: KYC/AML provider (Persona, Onfido)
- **Email/Notifications**: SendGrid, Twilio
- **CDN**: Cloudflare/CloudFront

---

## Core API Surface

### Authentication
- `POST /auth/signup` - User registration: `{email, password, role, referrer_id}`
- `POST /auth/login` - User login: `{email, password}`
- `POST /auth/sso/{provider}` - SSO authentication: `{provider, token}`
- `POST /auth/refresh` - Token refresh: `{refresh_token}`

### Workspaces
- `POST /workspaces/create` - Provision workspace: `{template_id, size, preemptible, max_price}`
- `GET /workspaces/{id}` - Get workspace details: `{id}`
- `GET /workspaces/{id}/status` - Check status: `{id}`
- `DELETE /workspaces/{id}` - Destroy workspace: `{id}`
- `POST /workspaces/{id}/snapshot` - Create snapshot: `{id, name}`
- `GET /workspaces` - List user workspaces: `{user_id, status}`

### Marketplace
- `POST /marketplace/match` - Match request to nodes: `{specs, geo_pref, max_price, preemptible}`
- `GET /marketplace/availability` - Check capacity: `{specs, region}`
- `GET /marketplace/pricing` - Get current pricing: `{specs, duration}`

### Jobs (Internal)
- `POST /jobs/start` - Start job on node: `{node_id, image, limits, workspace_id}`
- `POST /jobs/stop` - Stop job: `{job_id, reason}`
- `GET /jobs/{id}/status` - Job status: `{id}`
- `POST /jobs/{id}/heartbeat` - Health check: `{id, metrics}`

### Billing
- `GET /billing/estimate` - Cost estimate: `{spec, duration_hours}`
- `GET /billing/usage` - Current usage: `{workspace_id, period}`
- `GET /billing/invoices` - List invoices: `{user_id, start_date, end_date}`
- `GET /billing/invoice/{id}` - Invoice details: `{id}`

### Payments
- `POST /payments/method/add` - Add payment method: `{user_id, stripe_token}`
- `POST /payments/payout-request` - Request withdrawal: `{method, amount, destination}`
- `GET /payments/payouts` - Payout history: `{user_id, status}`
- `GET /payments/earnings` - Earnings summary: `{contributor_id, period}`

### Referrals
- `POST /referrals/create` - Generate referral link: `{referrer_id, type}`
- `GET /referrals/{id}/status` - Referral status: `{id, referrer_id}`
- `GET /referrals/stats` - Referral statistics: `{referrer_id}`
- `GET /referrals/pending` - Pending credits: `{user_id}`

### Contributor Nodes
- `POST /nodes/register` - Register node: `{hardware_profile, location, pricing}`
- `POST /nodes/{id}/heartbeat` - Node health: `{id, metrics, availability}`
- `PUT /nodes/{id}/config` - Update configuration: `{id, caps, schedule}`
- `GET /nodes/{id}/earnings` - Node earnings: `{id, period}`
- `POST /nodes/{id}/attestation` - Submit attestation: `{id, signed_manifest}`

### Telemetry
- `POST /telemetry/node-report` - Node metrics: `{node_id, cpu, memory, gpu, temp, power}`
- `POST /telemetry/workspace-metrics` - Workspace metrics: `{workspace_id, usage}`

### Compliance
- `POST /compliance/kyc-upload` - Submit KYC: `{user_id, document_type, file}`
- `GET /compliance/kyc-status` - KYC status: `{user_id}`
- `POST /compliance/report-abuse` - Report violation: `{resource_id, reason}`

---

## Contributor Agent Specification

### Runtime Environment
- **Languages**: Go (cross-platform) or Rust (performance)
- **Privileges**: Runs as user-space daemon, no root required for core functions
- **Platforms**: Windows 10+, macOS 11+, Linux (Ubuntu 20.04+, Fedora, Arch)

### Core Responsibilities

#### Hardware Profiling
- Detect CPU cores, frequency, architecture
- Measure RAM capacity and speed
- Identify GPU(s) with CUDA/Metal/Vulkan support
- Benchmark compute performance (FLOPS, memory bandwidth)
- Estimate earnings based on hardware and market rates

#### Sandboxing
- **Runtime**: Docker containers or Firecracker microVMs
- **Isolation**: cgroups for CPU/memory limits, network namespaces
- **GPU**: GPU passthrough with quota enforcement where available
- **Storage**: Ephemeral overlay filesystem, encrypted at rest
- **Network**: Egress filtering, no direct internet for workloads by default

#### Telemetry & Health
- Monitor CPU usage, temperature, power draw
- Track memory usage and swap
- GPU utilization and temperature
- Network bandwidth consumption
- Report to control plane every 30 seconds

#### User Controls
- **System Tray UI**: Status, earnings, pause/resume, quit
- **Caps**: Max CPU%, GPU%, RAM%, network bandwidth
- **Schedule**: Time windows (e.g., "weekdays 9am-5pm only")
- **Thermal/Power Limits**: Auto-pause if temp > threshold or power > limit
- **Emergency Stop**: Instant kill switch for all workloads

#### Security
- **Secure Registration**: Device keypair, signed challenges
- **Mutual TLS**: Control plane connection with certificate pinning
- **Image Verification**: Only run signed, scanned container images
- **Auto-Update**: Automatic security patches, user-approved major versions
- **Audit Logs**: Local log of all workloads run
- **Optional Remote Attestation**: TPM/secure enclave support where available

#### Anti-Mining Enforcement
- Monitor CPU patterns for mining signatures (high sustained usage, crypto libraries)
- Hash rate detection heuristics
- Automatic workload termination if mining detected
- Report violations to control plane for account ban

---

## Referral and Incentives Specification

### Referral Rules

#### Developer Referrals
- **Referrer Reward**: $10 credit when referred developer spends ≥$50 within 90 days
- **Referee Reward**: $5 credit on signup, valid after first $10 spend
- **Caps**: Max 50 referrals per month per referrer

#### Contributor Referrals
- **Signup Bonus**: $20 credit to referrer and $10 to referee after referee completes 50 paid hours within 60 days
- **Recurring Commission**: 5% of referred contributor earnings for first 6 months, capped at $500 total
- **Vesting**: Commission vests linearly over 6 months (1/6 per month)
- **Requirements**: Both referrer and referee must be KYC-verified for payouts >$100

#### Anti-Abuse Measures
- **Device Fingerprinting**: Detect multi-accounting
- **KYC Required**: For payouts above $100 threshold
- **Self-Referral Ban**: Automatic detection and account suspension
- **Velocity Limits**: Max 10 referrals per day, flagged for review
- **Behavioral Analysis**: ML models to detect collusion patterns
- **Claw-back Clause**: Reverse credits if fraud detected within 90 days

### Payout Mechanics
- **Frequency**: Weekly for balances >$50, biweekly for $25-$50
- **Methods**: Bank transfer (Stripe), PayPal, stablecoin (USDC)
- **Minimum**: $25 threshold
- **Tax Reporting**: 1099 forms for US contributors >$600/year
- **Currency**: USD for fiat, USDC for crypto

### Optional Token Design Constraints
- **Utility Only**: Tokens for platform credits, priority access, NOT securities
- **No Investment Promise**: Explicit disclaimers, no price guarantees
- **Vesting**: 12-month vesting for team/investor tokens
- **Anti-Dump**: Transfer restrictions for first 6 months
- **Legal Review**: Full securities counsel review before launch
- **Regulatory**: Avoid Howey Test triggers, no fundraising via token sales

---

## Security, Privacy, and Compliance Checklist

### Sandboxing & Isolation
- [x] Workloads run in containers (Docker) or microVMs (Firecracker/gVisor)
- [x] cgroups enforce CPU, memory, I/O limits
- [x] Network namespaces for isolation
- [x] Egress filtering (whitelist model where feasible)
- [x] Ephemeral storage with automatic cleanup
- [x] GPU isolation with quota enforcement

### Code & Image Security
- [x] Container image scanning (Trivy, Clair, Anchore)
- [x] Signed manifests for all images
- [x] Base image hardening (minimal distros, no unnecessary packages)
- [x] Regular security updates and patching
- [x] Secrets management (Vault, sealed secrets, not in images)

### Network Security
- [x] Mutual TLS for all agent-control plane communication
- [x] Certificate pinning to prevent MITM
- [x] API rate limiting and DDoS protection
- [x] WAF for web application firewall
- [x] Geo-blocking for sanctioned regions

### Anti-Mining
- [x] CPU pattern analysis (high sustained usage)
- [x] Process name detection (cryptomining executables)
- [x] Network heuristics (pool connections)
- [x] Memory pattern detection (mining DAG files)
- [x] Automatic termination and account ban
- [x] Contributor reporting in earnings dashboard

### Authentication & Authorization
- [x] JWT with short expiry (15 min access, 7 day refresh)
- [x] SSO integration (Google, GitHub, Microsoft)
- [x] MFA support (TOTP, SMS)
- [x] Role-based access control (RBAC)
- [x] API key management for programmatic access

### Data Protection
- [x] Encryption in transit (TLS 1.3)
- [x] Encryption at rest (AES-256)
- [x] Database encryption (PostgreSQL pgcrypto)
- [x] Object storage encryption (S3 SSE)
- [x] Ephemeral workspace data deletion on destroy
- [x] Minimal telemetry collection (only operational data)
- [x] Data retention policies (logs 90 days, user data per GDPR)

### Compliance & Legal
- [x] KYC/AML for payouts >$100 (identity verification partner)
- [x] Sanctions screening (OFAC, EU lists)
- [x] Geo-blocking (North Korea, Iran, Syria, Crimea)
- [x] GDPR compliance (data access, deletion, portability)
- [x] CCPA compliance (California privacy rights)
- [x] Terms of Service explicitly banning unauthorized mining
- [x] Privacy Policy detailing data collection and use
- [x] Cookie consent for EU users
- [x] Tax reporting (1099 generation for US contributors)

### Incident Response
- [x] Bug bounty program (HackerOne, Bugcrowd)
- [x] Security incident runbook
- [x] 24/7 on-call rotation for critical issues
- [x] Breach notification procedures (per GDPR, state laws)
- [x] Regular penetration testing (quarterly)
- [x] Security audit trail (immutable logs)

### Monitoring & Auditing
- [x] Centralized logging (ELK, Splunk, Datadog)
- [x] Anomaly detection (unusual usage patterns)
- [x] Compliance auditing (SOC 2, ISO 27001 roadmap)
- [x] User activity logs (API calls, workspaces, payouts)
- [x] Financial transaction audit trail

---

## UX Flows and 8 Core Screens

### 1. Developer Onboarding
**Flow**: Landing → Sign Up → Select Plan → Add Payment → Create First Workspace
**Screen**: 
- Hero: "Dev Environments in Seconds, Powered by Community"
- Social proof (testimonials, contributor count)
- Pricing comparison table
- GitHub/Google SSO buttons
- Referral code input (optional)

### 2. Workspace Creation
**Flow**: Dashboard → New Workspace → Template → Size → Confirm
**Screen**:
- Template gallery (React, Python, ML, blank)
- Size selector (vCPU, RAM, GPU)
- Preemptible toggle (lower cost, may be interrupted)
- Cost estimate: "$0.12/hr, ~$8.64/day"
- "Create Workspace" button
- Advanced options (custom image, persistent storage)

### 3. Workspace IDE
**Flow**: Workspace Created → VS Code Loads → Start Coding
**Screen**:
- Full VS Code interface (editor, terminal, extensions)
- Top bar: workspace name, usage meter ($2.34 used), pause/stop buttons
- Port forwarding panel for web previews
- Git panel for commits/push
- Status indicators (CPU, RAM, network)

### 4. Contributor Onboarding
**Flow**: Landing → Join as Contributor → Hardware Scan → Earnings Preview → Install Agent → Test Run
**Screen**:
- "Earn Money from Your Idle Computer"
- Hardware profiling: "4-core CPU, 16GB RAM detected"
- Earnings estimate: "~$50-80/month based on your hardware"
- Download button for agent (Windows/Mac/Linux)
- One-click test: "Run a 5-minute test and earn $0.10"
- Consent checkbox: "I authorize DevSphere to use my hardware per terms"

### 5. Marketplace Booking
**Flow**: New Workspace → Marketplace Matching → Select Node → Provision
**Screen**:
- List of available nodes with pricing
- Columns: Region, Price/hr, Latency, Reliability Score, ETA
- Filter: Location, max price, preemptible/guaranteed
- Node details on hover (CPU, RAM, GPU, uptime %)
- "Provision on This Node" button
- Fallback: "No match? Use Company Pool (guaranteed, $0.15/hr)"

### 6. Referrals Dashboard
**Flow**: Dashboard → Referrals → Generate Link → Share → Track
**Screen**:
- "Invite Friends, Earn Together"
- Generate referral link button
- Active referrals table: Name, Status, Earned, Vesting Schedule
- Total earnings: "$45 vested, $120 pending (4 months remaining)"
- Payout history
- Rules explanation (caps, vesting, anti-abuse)

### 7. Contributor Earnings & Payouts
**Flow**: Contributor Dashboard → Earnings → Request Payout
**Screen**:
- Summary cards: This Month ($42), Total ($318), Next Payout (7 days)
- Earnings graph (daily breakdown)
- Active workspaces: 3 running, 12 completed today
- Hardware status: CPU 45%, temp 62°C, OK
- "Request Payout" button
- Payout form: Amount, Method (Bank/PayPal/USDC), Submit
- KYC reminder if >$100

### 8. Billing & Usage
**Flow**: Dashboard → Billing → View Invoices → Per-Workspace Breakdown
**Screen**:
- Current month spend: "$127.43 of $200 budget"
- Budget alert setup
- Workspace breakdown table: Name, Hours, Cost, Status
- Payment methods on file (Visa ****1234)
- Invoice list with download links
- Usage alerts (email/SMS when >80% budget)

---

## Monetization and Pricing Outline

### Pricing Tiers

#### Free Tier
- **Price**: $0/month
- **Included**: 20 community hours/month (preemptible only)
- **Specs**: Up to 2 vCPU, 4GB RAM, no GPU
- **SLA**: Best effort, no uptime guarantee
- **Support**: Community forum only
- **Target**: Students, hobbyists, trial users

#### Pro Tier
- **Price**: $29/month + usage
- **Included**: 50 hours/month of 2 vCPU, 4GB RAM, then pay-as-you-go
- **Specs**: Up to 8 vCPU, 32GB RAM, optional GPU
- **SLA**: 99.5% uptime for guaranteed instances
- **Support**: Email, 24hr response
- **Target**: Indie developers, small teams

#### Team Tier
- **Price**: $99/month (5 users) + usage
- **Included**: 200 pooled hours/month
- **Specs**: Same as Pro, plus SSO
- **SLA**: 99.5% uptime, priority provisioning
- **Support**: Email, 12hr response, chat
- **Target**: Startups, agencies, bootcamps

#### Enterprise Tier
- **Price**: Custom, minimum $500/month
- **Included**: Reserved capacity, volume discounts
- **Specs**: Custom, private pools, on-prem connector
- **SLA**: 99.9% uptime, guaranteed capacity
- **Support**: Dedicated account manager, Slack channel
- **Target**: Large companies, high-usage teams

### Marketplace Fee Structure
- **Platform Fee**: 20% of gross transaction (paid by developer)
- **Contributor Payout**: 80% of gross transaction
- **Company Pool Premium**: $0.15/hr baseline (15% margin for platform)
- **Surge Pricing**: Up to 1.5x during peak demand
- **Reserved Instances**: 30% discount for 1-month commitment, 50% for 12-month

### Unit Economics Assumptions
- **Average Node**: 4 vCPU, 8GB RAM, $0.10/hr gross
- **Average Fill Rate**: 70% (node utilized 70% of available time)
- **ARPU per Node Hour**: $0.10 × 70% = $0.07
- **Contributor Payout**: $0.08 (80%)
- **Platform Take**: $0.02 (20%)
- **Monthly Revenue per Node**: $0.07/hr × 24hr × 30d × 0.7 = $35.28
- **Contributor Earnings per Node**: $0.056/hr × 24hr × 30d × 0.7 = $28.22
- **CAC Target**: <$20 for developers, <$30 for contributors
- **LTV Target**: >$600 developer, >$500 contributor (24 months)

### Value-Add Revenue Streams
- **Managed Clusters**: Private, dedicated pools for enterprise (+30% premium)
- **Persistent Storage**: $0.10/GB/month
- **Automated Backups**: $5/workspace/month
- **Private Networking**: VPN, VPC peering, $50/month base
- **Priority Support**: $199/month for 1hr SLA
- **GPU Premium**: 4x base pricing for GPU workloads

---

## 6-18 Month Growth Playbook

### Months 0-3: MVP Launch
**Developer Acquisition**:
- Product Hunt launch (aim for #1-3 product of the day)
- Hacker News post (Show HN: Rent spare compute for dev environments)
- Dev.to, HashNode, Medium articles
- VS Code extension (1-click launch DevSphere workspace)
- GitHub Action for CI/CD integration
- Partner with 2-3 coding bootcamps for student adoption

**Contributor Acquisition**:
- ROI calculator landing page (input hardware, see earnings)
- University lab partnerships (idle lab machines overnight)
- Coworking space partnerships (off-hours capacity)
- Reddit (r/beermoney, r/passive_income, r/buildapc)
- Gamified onboarding (badges, leaderboards for top earners)

**Metrics**: 100 developers, 200 contributors, $5K GMV

### Months 3-6: Product-Market Fit
**Product**:
- GPU support (ML/AI workloads)
- VS Code extensions marketplace integration
- Workspace sharing for pair programming
- Template marketplace (community templates)
- API for programmatic workspace management

**Growth**:
- Referral program launch (incentivize viral growth)
- Content marketing (case studies, tutorials)
- Conference sponsorships (local meetups, JSConf, PyCon)
- Integrate with Vercel, Netlify for seamless deploys
- Developer YouTube channel (tutorials, tips)

**Metrics**: 1K developers, 1K contributors, $50K GMV, 65% fill rate

### Months 6-12: Scale
**Enterprise**:
- 3-5 pilot enterprise customers
- Custom SSO, SAML integration
- Private pool management dashboard
- Volume discount automation
- Case studies and whitepapers

**Platform**:
- Multi-region expansion (US-East, US-West, EU, Asia)
- Advanced scheduling (reserve instances, spot pricing)
- Enhanced security (SOC 2 Type 1)
- Mobile app for contributors (iOS, Android)
- Advanced telemetry and cost optimization tools

**Metrics**: 10K developers, 5K contributors, $500K GMV, CAC:LTV 1:5

### Months 12-18: Maturity
**Scale & Efficiency**:
- SOC 2 Type 2 certification
- Series A fundraising (if not bootstrapped)
- International expansion (non-English markets)
- Education program (university curriculum partnerships)
- Open-source core components (agent runtime, billing libraries)

**New Markets**:
- ML training workloads (not just dev environments)
- CI/CD as a service (GitHub Actions alternative)
- Browser automation and testing
- Render farms for creative work (Blender, video encoding)

**Metrics**: 50K developers, 20K contributors, $3M GMV, profitability path clear

---

## Risk Matrix and Legal Guardrails

### Risk Matrix

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Unauthorized crypto mining | High | Critical | Automated detection, instant ban, legal terms |
| Pyramid referral scheme accusations | Medium | High | Caps, vesting, legal review, clear disclaimers |
| Token classified as security | High | Critical | Avoid token launch or full SEC counsel, utility-only design |
| Data breach / workspace exposure | Medium | Critical | Sandboxing, encryption, pentesting, bug bounty |
| Regulatory fines (KYC/AML) | Medium | High | KYC provider, sanctions screening, geo-blocking |
| Contributor hardware damage | Low | Medium | Thermal/power monitoring, user caps, insurance |
| Developer IP theft by contributors | Low | High | Encrypted workspaces, ephemeral data, audit logs |
| Platform abused for DDoS/spam | Medium | Medium | Egress filtering, rate limits, anomaly detection |
| Contributor collusion/fraud | Medium | Medium | Behavioral analysis, device fingerprinting, KYC |
| Market collapse (no demand) | Medium | High | Company pools for baseline capacity, diverse use cases |

### Legal Guardrails

#### Terms of Service (TOS)
- **Mining Ban**: "Users and contributors shall not run cryptocurrency mining or any unauthorized compute workloads. Violation results in immediate account termination and legal action."
- **Liability Limits**: Platform liability capped, force majeure clauses
- **Arbitration**: Disputes resolved via binding arbitration (not class action)
- **Jurisdiction**: Delaware or user's local jurisdiction (as applicable)

#### Contributor Agreement
- **Consent**: "I authorize DevSphere to provision workloads on my hardware within my specified caps and schedules."
- **Indemnification**: Platform indemnified for contributor hardware issues beyond negligence
- **Termination**: Either party may terminate with 7 days' notice
- **Earnings**: "Earnings are not guaranteed and depend on market demand."

#### Privacy Policy
- **Data Collection**: Minimal telemetry (hardware specs, usage, billing), no workspace content
- **GDPR Rights**: Access, deletion, portability requests honored within 30 days
- **Data Retention**: Logs 90 days, billing 7 years (IRS), user data until account deletion
- **Third Parties**: KYC provider, payment processor, analytics (anonymized)

#### KYC/AML Policy
- **Threshold**: KYC required for payouts >$100/month or $1000/year
- **Verification**: Government-issued ID, proof of address, selfie
- **Sanctions**: Automatic screening against OFAC, EU, UN lists
- **Reporting**: Suspicious activity reported to FinCEN (if US entity)

#### Token Legal (If Applicable)
- **No Securities**: Explicitly not an investment, no profit promise
- **Utility Only**: Tokens for platform credits, priority access, governance (if DAO)
- **Disclaimers**: "Tokens have no inherent value. Not available in US, China, or sanctioned regions."
- **Legal Review**: Full securities counsel (Cooley, Perkins Coie) before launch

#### Geo-Blocking
- **Prohibited**: North Korea, Iran, Syria, Crimea, Cuba (OFAC)
- **Restricted**: China (regulatory complexity), Russia (sanctions risk)
- **Method**: IP-based blocking + account verification

---

## Launch Roadmap with KPIs and Success Criteria

### Pre-Launch (Weeks -4 to 0)
**Activities**:
- Legal review of TOS, contributor agreement, privacy policy
- Security audit by third party
- Beta testing with 20 users (10 developers, 10 contributors)
- Marketing assets (landing page, demo video, docs)
- Press kit and outreach list

**KPIs**:
- 0 critical bugs in beta
- 100% beta users complete onboarding
- Legal docs approved by counsel

### Month 0-3: MVP Launch
**Activities**:
- Public launch on Product Hunt
- VS Code extension published
- Referral program live
- First enterprise pilot signed

**Success Criteria**:
- 100+ developers (target: 150)
- 200+ contributors (target: 250)
- $5K GMV (target: $7.5K)
- 60% fill rate (target: 65%)
- <3 critical incidents
- Net Promoter Score (NPS) >30

### Month 3-6: Product-Market Fit
**Activities**:
- GPU support launched
- 3 enterprise pilots
- SOC 2 Type 1 audit started
- Conference presence (2-3 events)

**Success Criteria**:
- 1K developers (target: 1.5K)
- 1K contributors (target: 1.2K)
- $50K GMV (target: $75K)
- 70% fill rate
- CAC <$25 (developer), <$35 (contributor)
- NPS >40

### Month 6-12: Growth
**Activities**:
- Multi-region expansion (3+ regions)
- 5 paying enterprise customers
- Fundraising (Series A or profitable)
- Team expansion (10 → 25 people)

**Success Criteria**:
- 10K developers (target: 12K)
- 5K contributors (target: 6K)
- $500K GMV (target: $600K)
- 75% fill rate
- LTV:CAC >3:1
- Monthly recurring revenue (MRR) growth 15%+ month-over-month
- NPS >50

### Month 12-18: Scale
**Activities**:
- SOC 2 Type 2 certification
- International markets (3+ countries)
- ML training workloads launched
- Open-source agent runtime

**Success Criteria**:
- 50K developers (target: 60K)
- 20K contributors (target: 25K)
- $3M GMV (target: $3.5M)
- 80% fill rate
- Profitability or clear path within 6 months
- NPS >55

### Key Performance Indicators (KPIs)

#### Growth Metrics
- Monthly Active Users (developers)
- Monthly Active Contributors
- New Signups (developers, contributors)
- Referral Conversion Rate (%)
- Churn Rate (monthly, annual)

#### Marketplace Metrics
- Fill Rate (% of contributor capacity utilized)
- Average Revenue per Node Hour (ARPU)
- Gross Merchandise Value (GMV)
- Platform Take Rate (%)

#### Financial Metrics
- Monthly Recurring Revenue (MRR)
- Customer Acquisition Cost (CAC)
- Lifetime Value (LTV)
- LTV:CAC Ratio
- Gross Margin (%)
- Burn Rate (if pre-profitable)

#### Quality Metrics
- Workspace Provisioning Time (p50, p95)
- Uptime (% for guaranteed instances)
- Mining Detection Accuracy (%, false positives)
- Support Ticket Resolution Time (median)
- Net Promoter Score (NPS)

#### Compliance Metrics
- KYC Verification Time (median)
- Sanctions Screening Pass Rate (%)
- Security Incidents (count, severity)
- Uptime for Compliance Systems (%)

---

## Constraints and Assumptions

### Non-Negotiable Constraints
1. **No Unauthorized Mining**: Platform must detect and prevent crypto mining workloads with >99% accuracy
2. **Explicit Consent**: Contributors must explicitly opt in with full transparency about hardware usage
3. **KYC for High Payouts**: Payouts >$100/month require identity verification
4. **Geo-Blocking**: Sanctioned regions must be blocked at account creation and transaction time
5. **Sandboxed Isolation**: All workloads run in containers or microVMs with strict resource limits
6. **Legal Review**: Terms, privacy policy, and any token design require counsel approval

### Key Assumptions
1. **Market Demand**: Developers value convenience over cost and will pay for instant environments
2. **Contributor Supply**: Desktop/laptop owners will contribute idle hardware for $30-80/month earnings
3. **Fill Rate**: 70%+ average utilization of contributor capacity achievable at scale
4. **Pricing Elasticity**: $0.08-0.15/hr for compute is competitive with AWS/GCP for dev use
5. **Trust**: Developers trust platform security (sandboxing) for non-production workloads
6. **Contributor Trust**: Contributors trust earnings reporting and payout systems
7. **Regulatory**: Operating as marketplace (not employer) avoids most labor law issues
8. **Technology**: Firecracker/Docker provides sufficient isolation for security
9. **Referral Impact**: Referral program drives 20-30% of new user acquisition
10. **Enterprise Adoption**: Companies will use for non-critical workloads (dev, test, CI/CD)

### Out of Scope (MVP)
- Production/critical workloads (initially dev/test only)
- Persistent stateful workloads (databases, long-lived services)
- Direct peer-to-peer transactions (all via platform)
- White-label/reseller program
- Mobile development environments (iOS/Android SDKs)
- Real-time collaboration (simultaneous multi-user editing)

---

## Implementation Guidelines for Developers

When working on DevSphere, follow these principles:

### Code Standards
- **Backend**: Use FastAPI (Python) or Express (Node.js) for control plane APIs
- **Agent**: Use Go or Rust for cross-platform contributor agent
- **Frontend**: React or Vue.js for web UI, React Native for mobile
- **Database**: PostgreSQL for transactional data, InfluxDB for time-series
- **Testing**: Jest/Pytest for unit tests, Cypress/Playwright for E2E, 80%+ coverage target

### Security First
- Never log sensitive data (credentials, tokens, workspace content)
- All external API calls must use TLS 1.3+
- Validate and sanitize all user inputs
- Use parameterized queries (prevent SQL injection)
- Rate limit all public endpoints
- Implement CSRF protection for state-changing operations

### Contributor Safety
- Never exceed user-specified CPU/GPU/RAM caps
- Implement thermal monitoring with auto-pause at 85°C
- Respect time windows strictly (never run outside allowed hours)
- Provide immediate kill switch in local UI
- Log all workload starts/stops for transparency

### Anti-Mining
- Hash CPU usage patterns every 60 seconds
- Flag workloads with >90% sustained CPU for >5 minutes
- Scan process names against known mining binaries
- Monitor network connections for mining pool IPs
- Terminate flagged workloads immediately, notify user and platform

### Fair Economics
- Calculate earnings in real-time, visible in dashboard
- Never delay payout without clear reason (KYC, fraud investigation)
- Provide detailed billing breakdown per workspace
- Apply referral credits automatically, no manual claims
- Transparent fee structure (20% platform fee) on all invoices

### Observability
- Instrument all critical paths with metrics (Prometheus/Datadog)
- Log errors with full context (request ID, user ID, stack trace)
- Alert on anomalies (fill rate drop, high error rate, abuse patterns)
- Dashboard for KPIs (GMV, fill rate, CAC, churn)

### Compliance
- Check sanctions lists before account creation and payout
- Enforce KYC threshold ($100/month) automatically
- Geo-block at application, API, and CDN layers
- Retain audit logs for 7 years (financial) or per GDPR
- Provide GDPR data export in machine-readable format

---

## Conclusion

DevSphere redefines developer environments by combining the convenience of cloud IDEs with the economics of decentralized compute. By prioritizing explicit consent, transparent economics, security, and legal compliance, we build trust with both developers and contributors. The referral system incentivizes growth while anti-abuse measures protect the platform. With a clear 12-week MVP roadmap and 18-month growth plan, DevSphere is positioned to disrupt the $10B+ cloud dev tools market while creating meaningful income opportunities for contributors worldwide.

**Next Steps**: Begin Sprint 1 with control plane skeleton, auth service, and legal documentation. Maintain focus on security, compliance, and user trust at every stage.
