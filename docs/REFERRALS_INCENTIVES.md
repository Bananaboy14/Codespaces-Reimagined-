# DevSphere: Referral and Incentives Specification

## Overview

DevSphere's referral program is designed to incentivize organic growth while preventing abuse. The system rewards both referrers and referees with credits and recurring commissions, subject to vesting schedules and anti-fraud measures.

---

## Core Principles

1. **Mutual Benefit:** Both referrer and referee receive value
2. **Activation Threshold:** Credits unlock after meaningful engagement (not just signup)
3. **Vesting:** Recurring commissions vest linearly to prevent gaming
4. **Caps:** Hard limits prevent pyramid schemes and abuse
5. **Transparency:** All earnings and vesting schedules visible in dashboard
6. **Compliance:** KYC required for payouts, preventing fraud

---

## Referral Types

### 1. Contributor Referrals

**Target:** Desktop owners, homelab enthusiasts, university labs

**Signup Credit:**
- **Referrer receives:** $25 credit (usable for workspaces)
- **Referee receives:** $10 credit (usable for workspaces)
- **Activation condition:** Referee completes **10 paid hours** of workspace hosting within **30 days** of registration

**Recurring Commission:**
- **Referrer receives:** 5% of referee's gross earnings
- **Duration:** 6 months from activation date
- **Cap:** $500 maximum total commission per referral
- **Vesting:** Linear over 6 months (earn $X in month 1 → vest $X/6 immediately, remaining vests monthly)

**Example:**
```
Day 0:  Alice (referrer) shares link with Bob (referee)
Day 2:  Bob signs up, installs agent
Day 15: Bob completes 10 paid hours → activation triggered
Day 15: Alice receives $25 credit, Bob receives $10 credit
Month 1: Bob earns $100 → Alice earns 5% = $5 (vests $0.83/month over 6 months)
Month 2: Bob earns $120 → Alice earns 5% = $6 (vests $1.00/month over 6 months)
Month 6: Bob earns $80 → Alice earns 5% = $4 (total earned: $35)
Month 7: Commission period ends, vesting continues for previously earned amounts
```

---

### 2. Developer Referrals

**Target:** Fellow developers, bootcamp students, indie hackers

**Signup Credit:**
- **Referrer receives:** $20 credit
- **Referee receives:** $10 credit
- **Activation condition:** Referee spends **≥ $50** on workspace usage within **90 days** of registration

**No Recurring Commission:**
- Developer referrals receive one-time credit only (simpler, prevents privacy concerns about tracking developer spend)

**Example:**
```
Day 0:  Alice shares link with Charlie (developer)
Day 3:  Charlie signs up
Day 45: Charlie spends $50 on workspaces → activation triggered
Day 45: Alice receives $20 credit, Charlie receives $10 credit
```

---

## Anti-Abuse Measures

### 1. KYC Requirement

**Threshold:** Payout requests ≥ $50 (cumulative) require KYC verification

**Process:**
- Upload government-issued ID (driver's license, passport, national ID)
- Selfie verification (liveness check)
- Address proof (utility bill, bank statement)
- Processing time: 2-5 minutes (automated via Stripe Identity)

**Bypass Condition:**
- Credits earned but not withdrawn: no KYC required until payout requested

---

### 2. Device Fingerprinting

**Technology:** FingerprintJS Pro

**Purpose:** Detect multiple accounts from same device

**Implementation:**
- Collect: browser fingerprint, IP address, device ID (hashed)
- Flag: > 3 accounts created from same fingerprint within 30 days
- Action: Manual review queue, require additional verification (email, phone 2FA)

**Privacy:**
- Fingerprints hashed with salt, not reversible to identify individuals
- Stored for 90 days, then deleted

---

### 3. Referral Caps

**Per-User Limits:**
- **Contributor referrals:** Max 10 activations per quarter (resets every 3 months)
- **Developer referrals:** Max 5 activations per quarter
- **Total commission cap:** $5,000 per year (across all referrals)

**Reasoning:**
- Prevents professional referral farmers
- Encourages quality over quantity
- Aligns with organic growth patterns

**Exception:**
- Community leaders, bootcamp partnerships: custom caps negotiated (requires manual approval)

---

### 4. Self-Referral Detection

**Prohibited:**
- Referring your own alternate accounts
- Creating fake accounts to claim bonuses

**Detection:**
- Device fingerprint matching
- IP address clustering (> 3 signups from same IP within 7 days)
- Payment method matching (same credit card used for multiple accounts)
- Email pattern matching (alice+1@, alice+2@ Gmail aliases)

**Penalty:**
- All referral credits revoked
- Both accounts suspended (30-day ban)
- Repeat offense: permanent ban

---

### 5. Anomaly Detection

**Machine Learning Model:**
- Train on historical referral data (features: signup velocity, activation rate, geographic distribution)
- Flag outliers: e.g., user with 10 referrals in 1 day (99th percentile)

**Manual Review Triggers:**
- Referral activation rate > 80% (normal: 30-40%)
- All referees from same geographic region or IP range
- Referee accounts go inactive immediately after activation (hit-and-run pattern)

**Review Process:**
1. Flag sent to compliance team
2. Inspect: referee account activity, device fingerprints, payment methods
3. Decision: approve, request more info, or ban
4. Response time: 48 hours

---

## Vesting Mechanics

### Linear Vesting Schedule

**Purpose:** Prevent gaming where users churn after referral credit is claimed

**Implementation:**
```
Earned Amount: $60 (5% of $1,200 referee earnings over 6 months)
Vesting Period: 6 months from earnings date
Monthly Vest: $60 / 6 = $10/month

Timeline:
Month 1: Earn $60 → Vested: $10, Unvested: $50
Month 2: Vested: $20, Unvested: $40
Month 3: Vested: $30, Unvested: $30
Month 6: Vested: $60, Unvested: $0 (fully vested)
```

**Cliff vs Linear:**
- No cliff: vesting starts immediately (first month vests $10)
- Linear: smooth vesting reduces incentive to game

---

### Early Termination

**If Referee Churns:**
- Unvested commissions **do not** accelerate; they continue vesting on original schedule
- Example: Referee stops contributing after Month 3, but referrer's $50 unvested still vests $10/month until Month 6

**If Referrer Churns:**
- Unvested credits remain in account, can be withdrawn after vesting completes
- No penalty for inactivity

**If Fraud Detected:**
- All unvested credits immediately forfeited
- Vested credits remain (already earned legitimately)

---

## Payout Methods

### Supported Options

**1. Prepaid Credit Balance (Default):**
- Credits added to DevSphere account balance
- Usable for workspace purchases
- No withdrawal fee, instant

**2. Bank Transfer (ACH/SEPA):**
- Min withdrawal: $50
- Fee: $0 (absorbed by platform)
- Processing time: 3-5 business days
- Requires KYC + bank account verification (Stripe)

**3. PayPal:**
- Min withdrawal: $50
- Fee: 2% (PayPal standard)
- Processing time: 1-2 business days
- Requires KYC + PayPal email verification

**4. Stablecoin (USDC) - Optional:**
- Min withdrawal: $50
- Fee: blockchain gas fees (~$5-10 depending on network congestion)
- Processing time: 15 minutes (Ethereum/Polygon)
- Requires KYC + wallet address verification
- Not available in restricted jurisdictions (US: securities concern; consult legal)

---

### Payout Schedule

**Weekly Payouts (Fridays):**
- Balances ≥ $50 (vested) → automatic payout
- Email notification: "Your $120 payout is processing"

**Monthly Payouts (1st of month):**
- Balances $10-$49 (vested) → monthly batch
- Reduces transaction fees for small amounts

**On-Demand Payouts:**
- Min $50, max 1 request per week
- Manual request via dashboard: "Withdraw Now"
- Processing: within 24 hours (excluding weekends)

---

### Tax Reporting

**US Contributors (1099-MISC):**
- Earnings ≥ $600/year → 1099-MISC generated
- Issued by January 31st for previous tax year
- Includes: referral commissions + workspace hosting earnings

**International Contributors:**
- W-8BEN form collection (non-US tax residents)
- No 1099 required, but earnings statement provided
- Local tax obligations: user's responsibility

**VAT/GST:**
- EU/UK/Australia: VAT/GST added to withdrawal fees where applicable
- Example: €50 withdrawal → €0.50 VAT added to fee (if subject to VAT)

---

## Referral Dashboard

### Access

**URL:** `https://devsphere.io/referrals`

**Sections:**

#### 1. Overview
- **Total Referrals:** 12 (8 active, 4 pending)
- **Total Earned:** $250.00 (vested: $180.00, unvested: $70.00)
- **This Month:** $35.00
- **Pending Activation:** 4 referrals (need 10 paid hours)

#### 2. Generate Link
- **Your Referral Code:** `ALICE-X7F3`
- **Link:** `https://devsphere.io/signup?ref=ALICE-X7F3`
- **QR Code:** [Download]
- **Share:** [Copy] [Twitter] [Email] [WhatsApp]

#### 3. Referral List
| Referee | Type | Status | Activated | Earned | Vested | Unvested |
|---------|------|--------|-----------|--------|--------|----------|
| bob@... | Contributor | Active | Jan 10 | $45.00 | $30.00 | $15.00 |
| charlie@... | Developer | Active | Jan 15 | $20.00 | $20.00 | $0.00 |
| dave@... | Contributor | Pending | Jan 20 | $0.00 | $0.00 | $0.00 |

**Filters:**
- Status: All / Active / Pending / Expired
- Type: All / Contributor / Developer
- Date Range: Last 30 days / Last 90 days / All time

#### 4. Earnings Timeline
- **Chart:** Monthly earnings (last 12 months)
- **Breakdown:** Signup credits vs recurring commissions

#### 5. Vesting Schedule
| Month | Amount Earned | Vested This Month | Total Vested | Remaining |
|-------|---------------|-------------------|--------------|-----------|
| Jan 2024 | $35.00 | $5.83 | $5.83 | $29.17 |
| Feb 2024 | $40.00 | $12.50 | $18.33 | $56.67 |
| Mar 2024 | $30.00 | $15.00 | $33.33 | $71.67 |

---

## Token Design Constraints (Future Consideration)

**If a utility token is introduced (Month 12+), it must avoid securities characteristics:**

### Utility-Only Requirements

**1. No Investment Contract:**
- Token used exclusively for platform services (purchasing compute, paying contributors)
- No promise of profit from platform efforts
- No voting rights or governance (avoids Howey Test "common enterprise")

**2. Immediate Utility:**
- Token immediately usable for workspaces (no "launch in 6 months")
- Primary value: access to compute, not speculation

**3. No Marketing as Investment:**
- Messaging: "Use DVSPHERE tokens to pay for workspaces"
- Not: "Buy DVSPHERE, price will rise as network grows"

**4. Decentralized Distribution:**
- Earned through contribution (compute provision), not ICO/token sale
- No pre-mine beyond operational reserve (10% max)

**5. Vesting and Anti-Dump:**
- Contributor earnings: linear vest over 6 months (prevents dump)
- Large token movements (> 10K tokens) flagged, may trigger trading restrictions

**6. Legal Review:**
- US: Howey Test analysis by securities attorney
- EU: MiCA compliance (Markets in Crypto-Assets Regulation)
- Geo-block: restricted jurisdictions (US investors may be excluded)

### Example Token Economics

**Token Name:** DVSPHERE (utility token)  
**Total Supply:** 100,000,000 (fixed, no inflation)

**Allocation:**
- 50% Community Rewards (earned by contributors over 10 years)
- 20% Platform Reserve (pay for cloud costs, bug bounties)
- 15% Team (4-year vest, 1-year cliff)
- 10% Early Backers (2-year vest, 6-month cliff)
- 5% Ecosystem Fund (grants, partnerships)

**Use Cases:**
- Pay for workspaces (1 DVSPHERE = $0.01 equivalent)
- Tip contributors (bonus payments)
- Access premium features (priority queuing, extended storage)

**Not Use Cases:**
- Staking for interest (securities risk)
- Governance voting (securities risk)
- Speculative trading (discouraged via vesting)

---

## Growth Playbook Integration

### Month 1-3: Bootstrap Referrals

**Target:** 100 developers, 200 contributors

**Tactics:**
- Launch with 2x signup bonuses ($50 referrer, $20 referee)
- Partner with 5 tech bootcamps: bulk referral codes, track conversion
- Influencer program: 10 developer YouTubers, $500 + custom referral code

**KPI:** 50% of signups via referrals

---

### Month 4-6: Optimize Conversion

**Target:** 1,000 developers, 500 contributors

**Tactics:**
- A/B test: 5% vs 10% recurring commission, measure LTV impact
- Referral leaderboard: top 10 referrers monthly, $500 prize pool
- Email drip campaign: remind users of referral program, showcase earnings

**KPI:** 40% referral activation rate (pending → active)

---

### Month 7-12: Scale and Prevent Abuse

**Target:** 10,000 developers, 5,000 contributors

**Tactics:**
- Enhanced fraud detection: ML model trained on 6 months of data
- Quarterly referral contests: $10K prize pool, geographic leaderboards
- University partnerships: custom referral caps for .edu domains

**KPI:** < 1% fraud rate, 60% of growth organic (referral-driven)

---

## Risk Mitigation

### Risk: Pyramid Scheme Perception

**Mitigation:**
- Cap recurring commission at 1 level (no multi-level marketing)
- Transparent disclosure: "Earn up to $500 per referral over 6 months"
- Legal review: ensure compliance with FTC guidelines (US), analogous laws (EU)

---

### Risk: Fraud / Fake Accounts

**Mitigation:**
- KYC for payouts
- Device fingerprinting
- Email verification + phone 2FA for high-value accounts
- Manual review queue for anomalies

---

### Risk: Low Activation Rate

**Mitigation:**
- Onboarding: clear instructions, 10-paid-hour target visualized
- Email reminders: "8/10 hours complete, $25 credit waiting!"
- Lower threshold (testing): 5 hours instead of 10 (A/B test)

---

### Risk: Vesting Complexity Confuses Users

**Mitigation:**
- Dashboard visualization: progress bar "Vesting: 40% complete"
- Help docs: "What is vesting?" explainer with examples
- Email updates: monthly summary of vested amounts

---

## Compliance Checklist

- [ ] Terms of Service: referral program terms, fraud consequences
- [ ] Privacy Policy: device fingerprinting disclosure, data retention
- [ ] KYC/AML: Stripe Identity integration, sanctions screening
- [ ] Tax Reporting: 1099-MISC generation, W-8BEN collection
- [ ] FTC Compliance (US): clear disclosure of referral incentives
- [ ] GDPR/CCPA: right to deletion of referral data
- [ ] Securities Review: if token introduced, legal opinion on Howey Test

---

## Success Metrics

**Primary:**
- **Referral Conversion Rate:** 40% (pending → active)
- **CAC Payback:** < 6 months (referral-acquired users vs organic)

**Secondary:**
- Referral-driven signups: 50% of total
- Fraud rate: < 1% of referrals
- Average commission per referral: $100-200
- NPS from referred users: ≥ 50

---

**Version:** 1.0  
**Last Updated:** [YYYY-MM-DD]
