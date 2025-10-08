# DevSphere: Security, Privacy, and Compliance Checklist

## Executive Summary

This document outlines the security architecture, privacy controls, and compliance requirements for DevSphere. The platform must protect developer code, contributor systems, and user data while complying with global regulations.

---

## Security Architecture

### 1. Sandboxed Execution ✓

**Requirement:** All workspaces run in isolated environments with no access to host systems.

**Implementation:**
- **Primary:** Firecracker microVMs (KVM-based hardware isolation)
- **Secondary:** gVisor containers (user-space kernel, syscall filtering)
- **Fallback:** Docker with seccomp profiles (development only)

**Controls:**
- CPU/RAM/disk limits via cgroup v2
- Network isolation via network namespaces
- No raw device access (block /dev/*)
- No kernel module loading (CAP_SYS_MODULE denied)

**Testing:**
- [ ] Container escape tests: attempt to break out of sandbox (annual penetration test)
- [ ] Resource exhaustion: verify cgroup limits prevent DoS
- [ ] Privilege escalation: verify no path to host root access

---

### 2. Network Egress Controls ✓

**Requirement:** Workspaces can only access approved external services.

**Implementation:**
- **Whitelist Mode:** Allow only known package registries, git hosts, CDNs
- **iptables/nftables Rules:** Deny all egress except whitelist
- **DNS Filtering:** Block mining pool domains via DNS-level blacklist

**Approved Domains:**
- Package registries: `*.npmjs.com`, `*.pypi.org`, `*.rubygems.org`, `*.maven.org`
- Git hosts: `*.github.com`, `*.gitlab.com`, `*.bitbucket.org`
- CDNs: `*.cloudflare.com`, `*.amazonaws.com`, `*.googleapis.com`
- Control plane: `api.devsphere.io`

**Blocked Domains:**
- Known mining pools: `*.sparkpool.com`, `*.f2pool.com`, `*.ethermine.org`
- Tor exit nodes: `*.torproject.org` onion routing
- P2P networks: BitTorrent trackers, IPFS gateways (unless explicitly approved)

**Testing:**
- [ ] Verify whitelist: curl https://npmjs.com (should succeed)
- [ ] Verify blacklist: curl https://sparkpool.com (should fail)
- [ ] Verify default-deny: curl https://random-domain.com (should fail)

---

### 3. Signed Manifests and Image Verification ✓

**Requirement:** Only platform-verified images can run on contributor nodes.

**Implementation:**
- **Cosign (Sigstore):** All workspace images signed with platform private key
- **Verification:** Agent verifies signature before pulling image
- **Public Key Distribution:** Embedded in agent binary, also at `https://api.devsphere.io/.well-known/cosign.pub`

**Signing Process:**
```bash
# Platform CI/CD pipeline
cosign sign --key devsphere-private.key registry.devsphere.io/templates/nodejs:18
```

**Verification Process:**
```bash
# Contributor agent
cosign verify --key devsphere-public.pem registry.devsphere.io/templates/nodejs:18
```

**Testing:**
- [ ] Valid signature: verify official image passes
- [ ] Invalid signature: verify unsigned image rejected
- [ ] Tampered image: verify modified image rejected

---

### 4. Image Scanning for Vulnerabilities ✓

**Requirement:** All images scanned for CVEs before deployment.

**Implementation:**
- **Trivy:** Scan container images for vulnerabilities
- **Threshold:** Reject images with CRITICAL CVEs, warn on HIGH
- **Continuous Scanning:** Re-scan images weekly, notify if new CVEs found

**CI/CD Integration:**
```bash
trivy image --severity CRITICAL,HIGH --exit-code 1 registry.devsphere.io/templates/nodejs:18
```

**Testing:**
- [ ] Known vulnerability: verify image with CVE-2024-1234 rejected
- [ ] Clean image: verify patched image passes
- [ ] Auto-update: verify notification sent when new CVE discovered

---

### 5. Mutual TLS for Agent Communication ✓

**Requirement:** All control plane ↔ agent traffic encrypted and authenticated.

**Implementation:**
- **TLS 1.3:** Minimum version, AES-256-GCM cipher suite
- **Mutual Auth:** Both client (agent) and server (control plane) present certificates
- **Certificate Rotation:** Agents renew certs every 90 days

**Certificate Authority:**
- Platform runs internal CA (step-ca or AWS Private CA)
- Agent receives signed certificate during registration
- Control plane verifies agent certificate on each connection

**Testing:**
- [ ] TLS version: verify TLS 1.2 rejected, TLS 1.3 accepted
- [ ] Mutual auth: verify connection fails without client cert
- [ ] Rotation: verify agent auto-renews certificate at 30 days remaining

---

### 6. Remote Attestation (Optional) ✓

**Requirement:** High-security workspaces require proof of unmodified agent.

**Implementation:**
- **TPM 2.0:** Trusted Platform Module for hardware-based attestation
- **Enrollment:** Agent generates attestation keypair in TPM, sends EK certificate
- **Runtime:** Agent creates quote (hash of kernel + agent binary) signed by TPM
- **Verification:** Control plane verifies quote, ensures no tampering

**Use Case:**
- Enterprise customers with compliance requirements (HIPAA, PCI DSS)
- Premium pricing: 10% higher rates for attested nodes

**Testing:**
- [ ] Enrollment: verify EK certificate validated against manufacturer database
- [ ] Quote verification: verify quote with correct nonce accepted
- [ ] Tampering detection: verify modified agent binary fails attestation

---

### 7. No-Mining Policy Enforcement ✓

**Requirement:** Zero tolerance for unauthorized crypto mining.

**Detection Heuristics:**
1. **CPU Pattern:** CPU > 90% for 5+ minutes + low I/O + no network activity
2. **Binary Signatures:** Scan for xmrig, ethminer, PhoenixMiner, etc.
3. **Network Connections:** Detect outbound to mining pools (sparkpool.com, f2pool.com)
4. **GPU Kernels:** Monitor CUDA/OpenCL launch patterns (high frequency hash operations)

**Remediation:**
1. Immediate job termination (SIGKILL)
2. Memory dump for forensic analysis
3. Incident report to control plane
4. User account suspension: 1st warning, 2nd 30-day ban, 3rd permanent
5. Contributor notification: desktop alert + email

**Public Incident Log:**
- Anonymized log at `https://devsphere.io/security/incidents`
- Example: "Jan 15, 2024: Detected xmrig binary, job terminated, user suspended (2nd offense)"

**Testing:**
- [ ] CPU pattern: verify stress test at 100% CPU for 6 minutes triggers alert
- [ ] Binary scan: verify image with xmrig rejected during manifest verification
- [ ] Network: verify connection to sparkpool.com blocked and flagged
- [ ] GPU: verify test mining kernel triggers GPU usage alert

---

## Privacy Controls

### 8. Minimal Telemetry Collection ✓

**Principle:** Collect only what's necessary for billing, monitoring, and security.

**Data Collected:**
- **Billing:** Workspace ID, CPU-seconds, RAM-GB-seconds, disk usage, timestamps
- **Monitoring:** Node health (CPU%, RAM%, temp), job status, error logs
- **Security:** Network connections (destination IP, port, protocol), CPU/GPU usage patterns

**Data NOT Collected:**
- Source code or workspace file contents
- Developer keystrokes or screen captures
- Contributor's personal files or browsing history
- User location beyond IP-based geolocation (city-level, not GPS)

**Retention:**
- Telemetry: 30 days (then deleted)
- Billing records: 7 years (tax compliance)
- Security logs: 90 days (incident investigation)

**Testing:**
- [ ] Verify no source code leakage: inspect telemetry payloads for code snippets
- [ ] Verify retention: confirm 31-day-old telemetry auto-deleted
- [ ] Verify data minimization: audit telemetry fields against necessity

---

### 9. Encryption in Transit and at Rest ✓

**In Transit:**
- All API traffic: TLS 1.3 (Let's Encrypt certificates)
- Agent tunnel: mutual TLS with AES-256-GCM
- Database connections: TLS (RDS, CloudSQL enforce)

**At Rest:**
- Database: AES-256 encryption (RDS/CloudSQL managed encryption)
- Object storage: S3/GCS server-side encryption (SSE-S3, default AES-256)
- Workspace volumes: Encrypted EBS/GCE PD volumes (LUKS)
- Backups: Encrypted snapshots (AWS/GCP KMS)

**Key Management:**
- AWS KMS or Google Cloud KMS for master keys
- Key rotation: automatic every 365 days
- Access control: least privilege IAM policies

**Testing:**
- [ ] TLS: verify curl https://api.devsphere.io uses TLS 1.3
- [ ] S3: verify object metadata shows encryption enabled
- [ ] EBS: verify workspace volume encrypted (lsblk, check LUKS)

---

### 10. GDPR Compliance ✓

**Right to Access:**
- User can download all personal data: `GET /users/me/data-export`
- Includes: account info, billing history, telemetry (last 30 days)
- Format: JSON + CSV, delivered via email within 48 hours

**Right to Deletion:**
- User can delete account: `DELETE /users/me`
- Hard delete: remove all personal data within 30 days
- Billing records retained 7 years (legal requirement), anonymized (remove name/email)

**Consent Management:**
- Explicit opt-in for marketing emails (unchecked by default)
- Cookie consent banner for analytics (Google Analytics disabled until consent)
- Contributor agreement: explicit "I agree to host workloads" checkbox

**Data Protection Officer (DPO):**
- Contact: dpo@devsphere.io
- Responsibilities: handle GDPR requests, conduct DPIAs, liaise with regulators

**Testing:**
- [ ] Data export: request export, verify JSON includes expected data
- [ ] Deletion: delete account, verify data removed (check DB, S3, logs)
- [ ] Consent: verify marketing email not sent without opt-in

---

### 11. CCPA Compliance ✓

**Disclosure:**
- Privacy policy lists data collected: account info, billing, telemetry
- Purpose: billing, security, fraud prevention
- Third-party sharing: Stripe (payments), AWS/GCP (hosting), none sold

**Opt-Out:**
- User can opt out of data sale: "We do not sell personal information" (statement in privacy policy)
- User can request deletion: same as GDPR right to deletion

**Shine the Light:**
- Annual disclosure: list of third parties who received personal info (Stripe, AWS/GCP)

**Testing:**
- [ ] Privacy policy: verify disclosure of data collection practices
- [ ] Deletion: same as GDPR test
- [ ] No data sale: audit contracts, verify no revenue from data sales

---

## Compliance Requirements

### 12. KYC/AML for Payouts ✓

**Requirement:** Identity verification for payout requests ≥ $50 (cumulative).

**Implementation:**
- **Stripe Identity:** ID verification (driver's license, passport, national ID)
- **Liveness Check:** Selfie verification to prevent fake IDs
- **Address Proof:** Optional for high-value payouts (> $500)
- **Processing:** 2-5 minutes (automated)

**AML Screening:**
- **OFAC List:** Check against US sanctions list (North Korea, Iran, Syria, etc.)
- **EU Sanctions:** Check against EU consolidated list
- **PEP Screening:** Politically exposed persons flagged for enhanced due diligence
- **Provider:** Stripe built-in screening, or ComplyAdvantage API

**Testing:**
- [ ] KYC: upload valid ID, verify approval within 5 minutes
- [ ] Sanctions: test with OFAC-listed name, verify rejection
- [ ] PEP: test with known politician name, verify flagged for manual review

---

### 13. Geo-Blocking ✓

**Requirement:** Deny service in sanctioned jurisdictions.

**Blocked Countries:**
- North Korea, Iran, Syria, Cuba, Crimea (OFAC comprehensive sanctions)
- Myanmar, Venezuela (selective sanctions, allow with extra diligence)

**Implementation:**
- **IP Geolocation:** MaxMind GeoIP2 database
- **Billing Address:** Verify during payment setup (Stripe enforces)
- **Phone Number:** Country code check during registration (optional 2FA)

**Response:**
- Signup: "Service not available in your region" (403 Forbidden)
- Payment: Stripe rejects card (enforced at payment processor)

**Testing:**
- [ ] IP check: VPN to Iran, verify signup blocked
- [ ] Address check: billing address in Pyongyang, verify payment rejected
- [ ] Allowed: VPN to UK, verify signup succeeds

---

### 14. Export Control Compliance ✓

**Requirement:** No export of cryptographic software to restricted entities.

**Controls:**
- Geo-blocking: deny access in sanctioned countries (see above)
- KYC: verify user identity, screen against denied persons list
- Terms of Service: user attests not a restricted entity
- Encryption: use of encryption within platform (not export of crypto libs) is permissible under BIS license exception ENC

**Testing:**
- [ ] Verify sanctioned user cannot download agent binary
- [ ] Verify terms of service include export control attestation

---

### 15. SOC 2 Type II (Target: Month 18) ✓

**Scope:** Trust Services Criteria (Security, Availability, Confidentiality)

**Controls:**
- Security: access control, encryption, incident response
- Availability: 99.5% uptime SLA, disaster recovery plan
- Confidentiality: data classification, need-to-know access

**Audit Process:**
1. Month 0-6: Implement controls, document policies
2. Month 6-9: Internal audit, remediate gaps
3. Month 9-12: Engage external auditor (Big 4 or specialized firm)
4. Month 12-18: Observation period (6 months), collect evidence
5. Month 18: SOC 2 Type II report issued

**Testing:**
- [ ] Access control: verify MFA enforced for admins
- [ ] Encryption: verify all data encrypted (in transit, at rest)
- [ ] Incident response: conduct tabletop exercise, verify runbook followed

---

### 16. PCI DSS Not Required ✓

**Reasoning:** Stripe handles all card data; DevSphere never touches card numbers.

**Stripe Compliance:**
- Stripe is PCI DSS Level 1 certified
- Card data never sent to DevSphere servers
- Stripe Elements iframe isolates card input

**DevSphere Responsibilities:**
- Use Stripe.js / Stripe Elements (no raw card data in DOM)
- Serve checkout page over HTTPS
- Do not log Stripe tokens (treat as sensitive)

**Testing:**
- [ ] Verify payment page uses Stripe Elements iframe
- [ ] Verify no card data in DevSphere logs or database
- [ ] Verify checkout page HTTPS (TLS 1.3)

---

### 17. Bug Bounty Program ✓

**Purpose:** Crowdsource security testing, reward ethical hackers.

**Platform:** HackerOne or Bugcrowd

**Scope:**
- In-scope: api.devsphere.io, devsphere.io, agent binary
- Out-of-scope: social engineering, physical attacks, DoS

**Severity and Rewards:**
- **Critical:** Remote code execution, full system compromise → $5,000-$10,000
- **High:** Authentication bypass, SQL injection → $1,000-$5,000
- **Medium:** XSS, CSRF, information disclosure → $250-$1,000
- **Low:** Rate limiting bypass, open redirect → $100-$250

**Response Time:**
- First response: 48 hours
- Triage: 5 business days
- Fix and bounty payment: 30 days (critical), 90 days (lower severity)

**Testing:**
- [ ] Launch program: publish scope on HackerOne
- [ ] Respond to submission: verify 48-hour SLA met
- [ ] Fix and reward: verify critical bug fixed within 30 days

---

### 18. Incident Response Plan ✓

**Phases:**
1. **Detection:** Monitoring alerts, bug reports, user complaints
2. **Containment:** Isolate affected systems, revoke compromised credentials
3. **Eradication:** Remove malware, patch vulnerabilities
4. **Recovery:** Restore services, verify integrity
5. **Post-Mortem:** Root cause analysis, update runbooks

**Roles:**
- **Incident Commander:** Coordinates response, makes decisions
- **Engineering Lead:** Technical investigation and remediation
- **Communications Lead:** User notifications, status page updates
- **Legal Counsel:** Data breach notifications, regulatory reporting

**Notification Requirements:**
- **GDPR:** Report breach to DPA within 72 hours if user data affected
- **CCPA:** Notify users "without unreasonable delay" if SSN, financial data exposed
- **Users:** Status page update within 1 hour, detailed post-mortem within 7 days

**Testing:**
- [ ] Tabletop exercise: simulate data breach, follow runbook
- [ ] Verify roles: confirm incident commander and team on-call
- [ ] Verify notification: draft breach notification email, review with legal

---

## Security Best Practices

### 19. Least Privilege Access ✓

**Principle:** Users and services have minimum necessary permissions.

**Implementation:**
- **IAM Roles:** AWS/GCP IAM with least privilege policies
- **Database:** Read-only replicas for analytics, write access only for API service
- **SSH:** No SSH access to production; use AWS Systems Manager Session Manager
- **Secrets:** Store in AWS Secrets Manager or HashiCorp Vault, not in code

**Testing:**
- [ ] Verify API service cannot delete S3 buckets (only read/write objects)
- [ ] Verify analytics user cannot write to production database
- [ ] Verify secrets not in Git history (git log --all --full-history --source -- '*secret*')

---

### 20. Multi-Factor Authentication (MFA) ✓

**Requirement:** MFA enforced for admin accounts and high-value user actions.

**Implementation:**
- **Admin Portal:** TOTP (Google Authenticator, Authy) or hardware key (YubiKey)
- **User Accounts:** Optional MFA (encouraged with banner, not mandatory)
- **High-Value Actions:** Payout requests > $500 require MFA re-authentication

**Testing:**
- [ ] Admin login: verify MFA required (try without TOTP, should fail)
- [ ] User login: verify optional MFA works (enable, verify TOTP accepted)
- [ ] Payout: request $600, verify MFA re-auth prompt

---

### 21. Rate Limiting ✓

**Purpose:** Prevent brute-force attacks, API abuse, DoS.

**Limits:**
- `POST /auth/login`: 10 attempts/hour per IP (prevent password guessing)
- `POST /auth/signup`: 5 attempts/hour per IP (prevent fake accounts)
- Authenticated APIs: 100 requests/minute per user (prevent abuse)
- Agent heartbeat: 120 requests/hour per node (normal: 2/minute = 120/hour)

**Implementation:**
- Redis-based rate limiter (token bucket algorithm)
- Response headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- 429 status code: "Rate limit exceeded. Retry in 42 seconds."

**Testing:**
- [ ] Login: attempt 11 logins in 1 hour, verify 11th returns 429
- [ ] API: send 101 requests in 1 minute, verify 101st returns 429
- [ ] Headers: verify X-RateLimit-* headers present in response

---

### 22. Dependency Scanning ✓

**Purpose:** Detect vulnerabilities in third-party libraries.

**Tools:**
- **npm audit:** Scan Node.js dependencies
- **pip-audit:** Scan Python dependencies
- **Dependabot:** Auto-create PRs for dependency updates (GitHub)

**Process:**
- Weekly scan: CI/CD pipeline runs `npm audit`, `pip-audit`
- Critical CVEs: patch within 7 days
- High CVEs: patch within 30 days
- Auto-merge: low-risk updates (patch versions) auto-merged after CI passes

**Testing:**
- [ ] Run npm audit: verify no HIGH/CRITICAL vulnerabilities
- [ ] Introduce vulnerable dependency: verify CI fails, blocks merge
- [ ] Dependabot PR: verify auto-created PR for update

---

## Compliance Checklist Summary

| Requirement | Status | Notes |
|-------------|--------|-------|
| Sandboxed execution | ✓ | Firecracker/gVisor |
| Network egress controls | ✓ | Whitelist mode, iptables |
| Signed manifests | ✓ | Cosign, verified by agent |
| Image scanning | ✓ | Trivy, reject CRITICAL CVEs |
| Mutual TLS | ✓ | TLS 1.3, 90-day cert rotation |
| Remote attestation | ✓ | TPM 2.0 (optional) |
| No-mining enforcement | ✓ | Heuristics + binary scan |
| Minimal telemetry | ✓ | 30-day retention |
| Encryption in transit | ✓ | TLS 1.3 everywhere |
| Encryption at rest | ✓ | AES-256 (RDS, S3, EBS) |
| GDPR compliance | ✓ | Data export, deletion, DPO |
| CCPA compliance | ✓ | Disclosure, opt-out |
| KYC/AML | ✓ | Stripe Identity, OFAC screen |
| Geo-blocking | ✓ | MaxMind GeoIP2 |
| Export control | ✓ | Sanctions compliance |
| SOC 2 Type II | ⏳ | Target: Month 18 |
| PCI DSS | N/A | Stripe handles card data |
| Bug bounty | ✓ | HackerOne, $100-$10K |
| Incident response | ✓ | Runbook, on-call rotation |
| Least privilege | ✓ | IAM roles, no prod SSH |
| MFA | ✓ | Admin required, user optional |
| Rate limiting | ✓ | Redis token bucket |
| Dependency scanning | ✓ | npm audit, Dependabot |

---

## Annual Security Audit Schedule

| Month | Activity | Responsibility |
|-------|----------|----------------|
| Jan | Penetration test (external firm) | Security team |
| Mar | Dependency audit (npm, pip) | Engineering |
| Jun | SOC 2 evidence collection | Compliance team |
| Sep | Incident response drill | All hands |
| Dec | Policy review (update terms, privacy) | Legal + DPO |

---

**Version:** 1.0  
**Last Updated:** [YYYY-MM-DD]  
**Next Review:** [YYYY-MM-DD] (6 months)
