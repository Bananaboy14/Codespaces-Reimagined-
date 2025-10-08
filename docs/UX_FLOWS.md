# DevSphere: UX Flows and Core Screens

## Overview

This document describes the 8 core user flows and screen designs for DevSphere, covering both developer and contributor experiences.

---

## Flow 1: Developer Onboarding

**Goal:** New developer signs up, adds payment, and creates first workspace.

### Steps

**1.1 Landing Page**
- Hero: "Ship Code Faster with Decentralized Cloud Workspaces"
- Value props: 50% cheaper than AWS, instant setup, VS Code in browser
- CTA: [Start Free] [See Pricing]

**1.2 Sign-Up Page**
- Email + password OR social OAuth (Google, GitHub)
- Optional: Referral code input
- Checkbox: "I agree to Terms of Service" (link to /terms)
- Submit → Email verification sent

**1.3 Email Verification**
- "Check your inbox! Click the link to verify alice@example.com"
- Link: https://devsphere.io/verify?token=abc123
- Click → Redirect to onboarding

**1.4 Plan Selection**
- **Free Tier:** 10 hours/month, community pool, no SLA
- **Pro Tier:** $20/month + usage, predictable pricing, 99.5% SLA
- **Enterprise:** Custom pricing, SSO, volume discounts
- CTA: [Start Free] or [Choose Pro]

**1.5 Payment Setup (Pro only)**
- Add credit card (Stripe Elements iframe)
- Or: Prepaid credits (add $50, get $5 bonus)
- Save payment method

**1.6 Dashboard Welcome**
- Empty state: "Create your first workspace"
- Quick start templates: Node.js, Python, React, Blank Ubuntu
- Tutorial video: "3-minute intro to DevSphere"

### Screen Annotations

**1.1 Landing Page:**
```
+----------------------------------------------------------+
|  [DevSphere Logo]         [Pricing] [Docs] [Log In]     |
+----------------------------------------------------------+
|                                                           |
|   Ship Code Faster with Decentralized Cloud Workspaces   |
|   ------------------------------------------------        |
|   50% cheaper than AWS • Instant setup • VS Code          |
|                                                           |
|   [Start Free]  [Watch Demo]                             |
|                                                           |
|   Trusted by 10,000+ developers                          |
|   [Company A]  [Company B]  [Company C]                  |
+----------------------------------------------------------+
```

**1.6 Dashboard Welcome:**
```
+----------------------------------------------------------+
|  [Logo] Dashboard | Workspaces | Billing | Settings     |
+----------------------------------------------------------+
| Welcome, Alice! 👋                                        |
|                                                           |
| Create your first workspace                              |
| Choose a template to get started:                        |
|                                                           |
|  [Node.js 18]  [Python 3.11]  [React]  [Blank]          |
|                                                           |
| 📹 Watch: 3-minute intro to DevSphere                    |
+----------------------------------------------------------+
```

---

## Flow 2: Workspace Creation

**Goal:** Developer provisions a workspace, sees cost estimate, and starts coding.

### Steps

**2.1 Template Selection**
- Gallery: filterable by language (JS, Python, Go, etc.)
- Cards: icon, name, description, default size
- Click template → Configuration page

**2.2 Configuration**
- **Workspace Name:** "My Project" (editable)
- **Size:** Small (1 vCPU, 2 GB RAM, $0.03/h) | Medium (2 vCPU, 4 GB, $0.06/h) | Large (4 vCPU, 8 GB, $0.12/h)
- **Preemptible:** Checkbox "Save 50%, may be interrupted" (default: off)
- **Region:** Auto (best latency) | US-East | EU-West | AP-South
- Cost estimate: "~$2.40 for 40 hours" (live calculation)

**2.3 Match and Provision**
- Loading: "Finding best node..." (animated spinner)
- Matched: "Assigned to contributor node in US-East (45ms latency)"
- Or: "Assigned to company pool (guaranteed 99.5% uptime)"
- ETA: "Provisioning... 32 seconds remaining"

**2.4 Workspace Ready**
- Success: "Workspace ready! 🎉"
- CTA: [Open in Browser] → VS Code web
- Details: URL (ws-abc123.devsphere.io), uptime, cost so far

### Screen Annotations

**2.2 Configuration:**
```
+----------------------------------------------------------+
|  Create Workspace: Node.js 18                            |
+----------------------------------------------------------+
| Workspace Name:  [My Node.js Project____________]        |
|                                                           |
| Size:  ○ Small ($0.03/h)  ● Medium ($0.06/h)  ○ Large   |
|                                                           |
| ☐ Preemptible (Save 50%, may be interrupted)            |
|                                                           |
| Region:  [Auto (best latency)  ▼]                        |
|                                                           |
| Cost Estimate: ~$2.40 for 40 hours                       |
|                                                           |
| [Cancel]  [Create Workspace ($0.06/hour)]                |
+----------------------------------------------------------+
```

**2.4 Workspace Ready:**
```
+----------------------------------------------------------+
| ✅ Workspace ready!                                       |
|                                                           |
| Name: My Node.js Project                                 |
| URL: ws-abc123.devsphere.io                              |
| Node: Contributor (US-East-1), 45ms latency              |
| Uptime: 2 minutes                                        |
| Cost so far: $0.002                                      |
|                                                           |
| [Open in Browser]  [Stop Workspace]  [Delete]           |
+----------------------------------------------------------+
```

---

## Flow 3: Contributor Onboarding

**Goal:** New contributor installs agent, profiles hardware, and earns first payment.

### Steps

**3.1 Sign-Up**
- Same as developer sign-up, but select role: "Contributor"
- After verification → Contributor dashboard

**3.2 Earnings Calculator**
- Input: CPU cores, RAM GB, GPU (Y/N), hours/week available
- Output: "Estimated $80-$120/month based on current rates"
- Breakdown: vCPU ($60), RAM ($30), GPU (disabled)
- Market rates: vCPU $0.01/hour, RAM $0.005/GB-hour

**3.3 Download Agent**
- OS detection: "Download for macOS" (or Linux, Windows)
- Download button → devsphere-agent binary
- Installation instructions: 
  ```bash
  curl -fsSL https://install.devsphere.io | bash
  # or manual: download, chmod +x, sudo mv to /usr/local/bin
  ```

**3.4 Agent Registration**
- Terminal: `devsphere-agent register`
- Login prompt → Enter email + password
- Hardware profiling: "Detected 8-core AMD Ryzen 7, 16 GB RAM"
- Benchmark: "Running CPU benchmark... 21,453 score"
- Earnings estimate: "$105/month (50% CPU cap, 12h/day)"

**3.5 Configuration**
- Interactive prompts:
  - CPU cap: 50% (4 of 8 cores)
  - RAM cap: 8 GB (50%)
  - GPU: Disabled (0%)
  - Schedule: Mon-Fri 6pm-8am, Sat-Sun all day
- Consent: "⚠ Your hardware will run third-party code. Review security: [link]"
- Accept terms → Agent registered

**3.6 First Job**
- Agent starts, waits for job assignment
- Email notification: "First job assigned! Earning $0.06/hour"
- Dashboard: Active jobs (1), earnings today ($0.12)

### Screen Annotations

**3.2 Earnings Calculator:**
```
+----------------------------------------------------------+
|  Estimate Your Earnings                                  |
+----------------------------------------------------------+
| CPU Cores:     [8 ▼]                                     |
| RAM (GB):      [16 ▼]                                    |
| GPU:           [None ▼]  (or NVIDIA RTX 3080)            |
| Hours/Week:    [84 ▼]  (Mon-Fri 6pm-8am, Sat-Sun all)   |
|                                                           |
| Estimated Monthly Earnings: $80 - $120                   |
|                                                           |
| Breakdown:                                               |
|   vCPU (4 cores × 84h/wk × $0.01/h):  ~$35/wk = $140/mo |
|   RAM (8 GB × 84h/wk × $0.005/h):     ~$17/wk = $68/mo  |
|   Adjusted for 60% fill rate:         $80-$120/mo       |
|                                                           |
| [Download Agent]                                         |
+----------------------------------------------------------+
```

**3.6 Dashboard (First Job):**
```
+----------------------------------------------------------+
|  [Logo] Dashboard | Earnings | Jobs | Settings          |
+----------------------------------------------------------+
| ✅ Agent Online                                           |
|                                                           |
| Active Jobs: 1                                           |
|  • Job ID: job-xyz789                                    |
|    Workspace: ws-abc123 (Node.js 18)                     |
|    Uptime: 15 minutes                                    |
|    CPU: 45% (1.8 vCPU)   RAM: 60% (2.4 GB)              |
|    Earnings: $0.015                                      |
|                                                           |
| Earnings Today: $0.12                                    |
| Fill Rate: 67% (16h active / 24h available)              |
|                                                           |
| [Pause All Jobs]  [View Logs]                            |
+----------------------------------------------------------+
```

---

## Flow 4: Marketplace Booking

**Goal:** Developer requests workspace, sees matched nodes, confirms, and provisions.

### Steps

**4.1 Advanced Workspace Creation**
- Click "Advanced Options" on workspace creation page
- Specify: vCPU, RAM, disk, GPU (Y/N), max price
- Geo preference: US-East, EU-West, or Any

**4.2 Matching Results**
- Shows top 3 matched nodes:
  1. Contributor node (US-East, 45ms, $0.05/h, 95% reliable)
  2. Contributor node (US-East, 50ms, $0.04/h, 90% reliable)
  3. Company pool (US-East, 30ms, $0.08/h, 99.5% SLA)
- Sort by: Price | Latency | Reliability

**4.3 Node Details**
- Click node → Expand details
- Specs: 8 vCPU, 16 GB RAM, 500 GB disk
- Uptime: 98.2% (last 30 days)
- Reviews: 4.8/5 stars (67 workspaces hosted)
- ETA: 60 seconds

**4.4 Confirm and Provision**
- Select node → [Confirm]
- Provisioning: "Contacting node... Spawning workspace... Installing VS Code..."
- Progress bar: 80% complete
- Ready: "Workspace ready! [Open]"

### Screen Annotations

**4.2 Matching Results:**
```
+----------------------------------------------------------+
| Matched Nodes (3 results)                 Sort: [Price ▼]|
+----------------------------------------------------------+
| ○ Contributor Node • US-East-1                           |
|   45ms latency • $0.05/hour • 95% reliable               |
|   ETA: 60 seconds                          [Select]      |
+----------------------------------------------------------+
| ○ Contributor Node • US-East-1                           |
|   50ms latency • $0.04/hour • 90% reliable               |
|   ETA: 75 seconds                          [Select]      |
+----------------------------------------------------------+
| ● Company Pool • US-East-1 (99.5% SLA)                   |
|   30ms latency • $0.08/hour • Guaranteed                 |
|   ETA: 30 seconds                          [Select]      |
+----------------------------------------------------------+
| [Cancel]  [Confirm Selection]                            |
+----------------------------------------------------------+
```

---

## Flow 5: Referrals Dashboard

**Goal:** User generates referral link, tracks pending/active referrals, and sees earnings.

### Steps

**5.1 Generate Link**
- Dashboard → Referrals tab
- Click "Generate Referral Link"
- Unique code: ALICE-X7F3
- Link: https://devsphere.io/signup?ref=ALICE-X7F3
- Share: Copy, Twitter, Email, WhatsApp

**5.2 Pending Referrals**
- Table: Referee email, Type (contributor/developer), Status, Progress
- Bob (contributor, pending): "8 / 10 paid hours (80%)"
- Charlie (developer, pending): "$35 / $50 spent (70%)"

**5.3 Active Referrals**
- Table: Referee, Activated date, Earnings (vested/unvested)
- Dave (contributor, Jan 10): $45 earned ($30 vested, $15 unvested)
- Charts: Monthly earnings, vesting timeline

**5.4 Vesting Schedule**
- Timeline: "Jan 2024: $35 earned, $5.83 vested"
- Progress bar: "Vesting: 40% complete"
- Next vest: "Feb 1: $12.50 vests"

### Screen Annotations

**5.1 Generate Link:**
```
+----------------------------------------------------------+
|  Referral Dashboard                                      |
+----------------------------------------------------------+
| Your Referral Code: ALICE-X7F3                           |
| Link: https://devsphere.io/signup?ref=ALICE-X7F3         |
|                                                           |
| [Copy Link]  [Share on Twitter]  [Email]                 |
|                                                           |
| Total Earned: $250 (vested: $180, unvested: $70)         |
| Active Referrals: 8 | Pending: 4                         |
+----------------------------------------------------------+
```

**5.3 Active Referrals:**
```
+----------------------------------------------------------+
| Active Referrals (8)                                     |
+----------------------------------------------------------+
| Referee       | Activated  | Earned | Vested | Unvested |
|---------------|------------|--------|--------|----------|
| bob@...       | Jan 10     | $45    | $30    | $15      |
| charlie@...   | Jan 15     | $20    | $20    | $0       |
| dave@...      | Dec 20     | $80    | $80    | $0       |
+----------------------------------------------------------+
```

---

## Flow 6: Payouts

**Goal:** Contributor requests payout, completes KYC, and receives payment.

### Steps

**6.1 Earnings Summary**
- Dashboard → Payouts tab
- Total earned: $1,250
- Pending balance: $150 (vested, withdrawable)
- Lifetime payouts: $1,100

**6.2 KYC Requirement**
- Click "Request Payout" → KYC required (first time)
- Upload ID: Driver's license, passport, or national ID
- Selfie: Take photo for liveness check
- Processing: 2-5 minutes
- Approved: "✅ Identity verified"

**6.3 Payout Request**
- Amount: $150 (max: pending balance)
- Method: Bank transfer | PayPal | USDC
- Bank: Enter routing + account number (ACH), or IBAN (SEPA)
- Confirm: "Payout will arrive in 3-5 business days"

**6.4 Payout Processing**
- Status: Pending → Processing → Completed
- Email notification: "Your $150 payout is on the way!"
- History: Table of past payouts with dates, amounts, methods

### Screen Annotations

**6.3 Payout Request:**
```
+----------------------------------------------------------+
| Request Payout                                           |
+----------------------------------------------------------+
| Pending Balance: $150.00                                 |
|                                                           |
| Amount: [$150.00_________]  (min $50, max $150)          |
|                                                           |
| Method: ● Bank Transfer  ○ PayPal  ○ USDC               |
|                                                           |
| Routing Number: [011000015________]                      |
| Account Number: [123456789________]                      |
|                                                           |
| Estimated Arrival: Jan 22, 2024 (3-5 business days)      |
|                                                           |
| [Cancel]  [Request Payout]                               |
+----------------------------------------------------------+
```

---

## Flow 7: Billing & Usage

**Goal:** Developer views per-workspace usage, invoices, and manages prepaid credits.

### Steps

**7.1 Usage Dashboard**
- Current billing period: Jan 1-31
- Total cost: $42.50 (estimate for full month)
- Credits: $55.00 available
- Breakdown: Per-workspace usage table

**7.2 Per-Workspace Breakdown**
- Table: Workspace name, uptime, CPU-hours, RAM-GB-hours, cost
- "My Project": 40h uptime, 80 vCPU-hours, 160 GB-hours, $2.40
- "Test Env": 10h uptime, 20 vCPU-hours, 40 GB-hours, $0.60
- Charts: Daily cost, resource usage over time

**7.3 Invoices**
- List: Month, total, status (paid/unpaid), PDF download
- Dec 2024: $38.20, Paid, [Download PDF]
- Jan 2024: $42.50 (estimate), Unpaid, "Invoice on Feb 1"

**7.4 Add Credits**
- Prepaid packages: $10 | $50 (+10% bonus) | $100 (+15% bonus)
- Payment method: Credit card (saved), or add new
- Auto-reload: Enable, threshold $20 → add $50

### Screen Annotations

**7.2 Per-Workspace Breakdown:**
```
+----------------------------------------------------------+
| Billing & Usage: January 2024                            |
+----------------------------------------------------------+
| Total Cost: $42.50 (estimate)                            |
| Credits Available: $55.00                                |
|                                                           |
| Workspace Usage:                                         |
| Name          | Uptime | CPU-h | RAM-GB-h | Cost      |
|---------------|--------|-------|----------|-----------|
| My Project    | 40h    | 80    | 160      | $2.40     |
| Test Env      | 10h    | 20    | 40       | $0.60     |
| AI Trainer    | 120h   | 480   | 960      | $28.80    |
+----------------------------------------------------------+
| [Add Credits]  [Download Invoice]  [Auto-Reload Setup]  |
+----------------------------------------------------------+
```

---

## Flow 8: Incident Reporting

**Goal:** User reports SLA breach, platform investigates, and issues refund/credit.

### Steps

**8.1 Report Incident**
- Dashboard → Support → Report Incident
- Type: SLA breach | Data loss | Security issue
- Workspace: Select from dropdown
- Description: "Workspace unavailable for 2 hours"
- Occurred at: Jan 15, 2024, 8:00 AM UTC
- Submit → Ticket created

**8.2 Investigation**
- Status: Investigating
- Timeline: 
  - Jan 15, 8:30 AM: Ticket received
  - Jan 15, 9:00 AM: Engineering team notified
  - Jan 15, 11:00 AM: Root cause identified (network partition)
- Updates via email

**8.3 Resolution**
- Status: Resolved
- Root cause: "Network partition in US-East-1, affected 12 nodes"
- Remediation: "Nodes migrated to US-East-2, monitoring enhanced"
- Compensation: $5 credit (2h downtime × $2.40/h ≈ $5)

**8.4 Post-Mortem**
- Public incident report: https://status.devsphere.io/incidents/2024-01-15
- Details: Timeline, impact, resolution, prevention measures
- Transparency: "We apologize for the disruption. Here's what we're doing to prevent future incidents..."

### Screen Annotations

**8.1 Report Incident:**
```
+----------------------------------------------------------+
| Report Incident                                          |
+----------------------------------------------------------+
| Incident Type:   [SLA Breach ▼]                          |
| Workspace:       [My Project ▼]                          |
| Description:                                             |
| [Workspace was unavailable from 8am-10am UTC. Could not_]|
| [access VS Code, got 502 error.____________________]     |
|                                                           |
| Occurred At:     [Jan 15, 2024] [08:00 AM] [UTC ▼]      |
|                                                           |
| [Cancel]  [Submit Incident Report]                       |
+----------------------------------------------------------+
```

**8.3 Resolution:**
```
+----------------------------------------------------------+
| Incident #2024-0115 - RESOLVED                           |
+----------------------------------------------------------+
| Type: SLA Breach (Workspace Unavailable)                 |
| Workspace: My Project (ws-abc123)                        |
| Duration: 2 hours (Jan 15, 8:00-10:00 AM UTC)            |
|                                                           |
| Root Cause: Network partition in US-East-1               |
| Resolution: Nodes migrated, monitoring enhanced          |
|                                                           |
| Compensation: $5.00 credit applied to your account       |
|                                                           |
| [View Public Post-Mortem]  [Close Ticket]                |
+----------------------------------------------------------+
```

---

## Design Principles

**1. Transparency:**
- Always show cost estimates before actions
- Real-time usage meters
- Clear explanations of preemptible vs guaranteed

**2. Empowerment:**
- User controls: pause/resume, resource caps, schedules
- Detailed breakdowns: earnings, usage, referrals
- Export data: invoices, tax docs, incident reports

**3. Speed:**
- Minimize clicks: 3 clicks from landing page to workspace
- Instant feedback: loading states, progress bars, ETAs
- Smart defaults: auto-select best node, medium size

**4. Trust:**
- Security indicators: "🔒 Encrypted", "✅ Verified"
- SLA badges: "99.5% Uptime Guaranteed"
- Public incident log: transparency builds trust

**5. Accessibility:**
- WCAG 2.1 AA compliant: keyboard navigation, screen readers
- High contrast: legible text, sufficient color contrast
- Responsive: mobile-friendly (contributor dashboard, earnings)

---

## Future Enhancements (Post-MVP)

- **Workspace Collaboration:** Invite teammates, shared terminals
- **Custom Templates:** Users create and share custom images
- **Mobile App:** Contributor monitoring on iOS/Android
- **Dark Mode:** Toggle light/dark themes
- **Notifications:** In-app notifications (job assigned, earnings milestone)

---

**Version:** 1.0  
**Last Updated:** [YYYY-MM-DD]
