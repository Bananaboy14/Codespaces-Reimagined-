# DevSphere: Decentralized Compute Marketplace

**A production-ready specification for a decentralized, opt-in compute marketplace and browser IDE that provisions ephemeral developer environments on contributor-hosted nodes and company-managed pools.**

## Vision

DevSphere democratizes cloud development by enabling:
- **Developers:** Access affordable, flexible compute resources with a browser-based IDE experience (50-70% cheaper than traditional cloud providers)
- **Contributors:** Monetize idle desktop/server capacity with transparent earnings and full control
- **Enterprises:** Cost-effective, scalable development environments with SLA guarantees

## Core Principles

✅ **Explicit Consent:** Contributors opt-in with full transparency  
✅ **Transparent Economics:** Clear billing, earnings, and marketplace pricing  
✅ **Security First:** Sandboxed execution, signed manifests, mining detection  
✅ **Legal Compliance:** KYC/AML, GDPR/CCPA, export controls, geo-blocking  
✅ **Fair Incentives:** Referral program with anti-abuse measures and vesting  
✅ **Zero Mining Tolerance:** Automated detection and strict enforcement

## Documentation

This repository contains comprehensive specifications and planning documents for DevSphere:

### Core Product Documents

📋 **[Product Requirements Document (PRD)](docs/PRD.md)**  
One-page PRD with prioritized user stories, acceptance criteria, and success metrics.

🗓️ **[12-Week MVP Backlog](docs/MVP_BACKLOG.md)**  
Sprint-by-sprint breakdown with milestones, story points, and definition of done.

🏗️ **[Architecture Documentation](docs/ARCHITECTURE.md)**  
High-level system design, component responsibilities, data flows, and technology stack.

🔌 **[API Specification](docs/API_SPEC.md)**  
Complete API surface with endpoints, request/response schemas, authentication, and examples.

### Technical Specifications

🤖 **[Contributor Agent Specification](docs/CONTRIBUTOR_AGENT.md)**  
Agent runtime, sandboxing, telemetry, resource controls, security measures, and local UI.

💰 **[Referral and Incentives Program](docs/REFERRALS_INCENTIVES.md)**  
Signup bonuses, recurring commissions, vesting schedules, anti-abuse measures, and payout mechanics.

🔒 **[Security, Privacy, and Compliance](docs/SECURITY_COMPLIANCE.md)**  
Comprehensive security architecture, privacy controls, compliance checklist, and audit requirements.

### Business and Operations

🎨 **[UX Flows and Core Screens](docs/UX_FLOWS.md)**  
8 core user flows with screen annotations covering developer and contributor experiences.

💵 **[Monetization and Pricing](docs/MONETIZATION_PRICING.md)**  
Pricing tiers, unit economics, marketplace fees, value-added services, and revenue projections.

📈 **[6-18 Month Growth Playbook](docs/GROWTH_PLAYBOOK.md)**  
Go-to-market strategy, acquisition channels, retention tactics, and scaling milestones.

⚠️ **[Risk Matrix and Legal Guardrails](docs/RISK_MATRIX.md)**  
Major risks (mining, fraud, compliance), mitigations, legal framework, and insurance coverage.

🚀 **[Launch Roadmap with KPIs](docs/LAUNCH_ROADMAP.md)**  
Phase-by-phase milestones, success criteria, metrics dashboard, and fundraising timeline.

## Key Features

### For Developers

- **Browser IDE:** VS Code web with extensions, terminal access, port forwarding, and git integration
- **Instant Provisioning:** Workspaces ready in 60-90 seconds
- **Template Gallery:** Pre-built environments (Node.js, Python, React, Jupyter, etc.)
- **Flexible Pricing:** Free tier (10h/month), Pro ($20/month + usage), Enterprise (custom)
- **Preemptible Instances:** 50% discount for interruptible workloads
- **Real-time Metering:** Live usage and cost tracking

### For Contributors

- **Transparent Earnings:** ROI calculator, real-time earnings dashboard, competitive pricing suggestions
- **Full Control:** Set CPU/RAM/GPU caps, availability schedules, auto-pause triggers
- **Security Guarantees:** Sandboxed workloads (Firecracker/gVisor), signed manifests, network isolation
- **Easy Setup:** One-command agent install, automated benchmarking, web-based dashboard
- **Flexible Payouts:** Weekly/biweekly via bank, PayPal, or stablecoin (USDC)
- **Referral Earnings:** $25 signup credit + 5% recurring commission for 6 months

### For the Platform

- **Marketplace Matching:** Intelligent node selection based on latency, reliability, and price
- **Surge Pricing:** Dynamic pricing during high demand (1.5-2× multipliers)
- **Mining Detection:** Multi-layer heuristics (CPU patterns, binary scanning, network monitoring)
- **Compliance:** KYC/AML, geo-blocking, GDPR/CCPA, SOC 2 Type II (roadmap)
- **Observability:** Prometheus metrics, distributed tracing, centralized logging

## Technology Stack

**Control Plane:**
- API Gateway: Kong or AWS API Gateway
- Services: Go microservices (Auth, Workspace, Marketplace, Billing, Referral, Compliance)
- Database: PostgreSQL (RDS), Redis (ElastiCache), TimescaleDB (metrics)
- Storage: S3/GCS for snapshots, EBS/GCE PD for persistent volumes

**Edge (Contributor Nodes):**
- Agent: Go or Rust, runs as system service
- Sandbox: Firecracker (Linux KVM) or gVisor (macOS/Windows)
- Telemetry: CPU/RAM/GPU usage, temperature, power, earnings
- Local UI: Web dashboard (localhost:8090)

**Runtime:**
- Orchestration: Kubernetes (company pools), direct microVM/container spawn (contributors)
- Networking: Mutual TLS tunnels, egress whitelist enforcement
- Security: Signed images (cosign), vulnerability scanning (Trivy), remote attestation (optional)

## Non-Goals and Constraints

❌ **No Background Mining:** Explicit prohibition and automated enforcement  
❌ **No Securities Traits:** If token introduced, must be utility-only with legal review  
❌ **No Multi-Level Marketing:** Referral commissions limited to 1 level (direct referrals only)  
❌ **No Sanctioned Jurisdictions:** Geo-blocking for OFAC/EU sanctioned countries

## Getting Started (Future Implementation)

When DevSphere launches, users will be able to:

**Developers:**
1. Sign up at https://devsphere.io
2. Select a template (Node.js, Python, React, etc.)
3. Create workspace → Open VS Code in browser
4. Start coding immediately

**Contributors:**
1. Sign up and visit earnings calculator
2. Download agent: `curl -fsSL https://install.devsphere.io | bash`
3. Run registration: `devsphere-agent register`
4. Start earning as workspaces are assigned

## Roadmap Highlights

**Month 0-3 (MVP):** 100 developers, 200 contributors, $400 MRR  
**Month 4-6 (Traction):** 1,000 developers, 500 contributors, $11K MRR  
**Month 7-12 (Scale):** 10,000 developers, 5,000 contributors, $155K MRR  
**Month 13-18 (Expansion):** 30,000 developers, 15,000 contributors, $500K MRR, SOC 2 Type II

## Success Metrics

**North Star:** Gross Marketplace Volume (GMV)  
**Primary KPIs:**
- Fill Rate (contributor node utilization): 60% → 75%
- ARPU (Average Revenue Per User): $4 → $20
- LTV/CAC (Lifetime Value / Customer Acquisition Cost): 9:1 → 18:1
- NPS (Net Promoter Score): 50 → 65
- Monthly Churn: 10% → 4%

## License

This specification is provided for planning and development purposes. All rights reserved.

## Contact

For questions, feedback, or collaboration opportunities:
- **Website:** https://devsphere.io (placeholder)
- **Email:** hello@devsphere.io (placeholder)
- **Discord:** discord.gg/devsphere (placeholder)

---

**Version:** 1.0  
**Status:** Specification Complete  
**Last Updated:** 2024
