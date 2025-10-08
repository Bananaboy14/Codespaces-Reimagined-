# DevSphere: Contributor Agent Specification

## Overview

The **DevSphere Contributor Agent** is a lightweight, secure daemon that runs on contributor machines to:
- Profile hardware capabilities and estimate earnings
- Securely register with the control plane
- Execute sandboxed developer workspaces within user-defined resource limits
- Monitor system health and report telemetry
- Respect user controls for pause/resume, scheduling, and safety thresholds

---

## Agent Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Contributor Agent (Local)                     │
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Profiler   │  │  Scheduler   │  │  Telemetry   │          │
│  │  (Hardware)  │  │  (Capacity)  │  │  Collector   │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                  │                  │                  │
│  ┌──────▼──────────────────▼──────────────────▼───────┐         │
│  │            Control Loop (Main Thread)              │         │
│  └──────┬─────────────────────────────────────────────┘         │
│         │                                                        │
│  ┌──────▼───────────────────────────────────────────┐           │
│  │         Sandbox Runtime Manager                  │           │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐ │           │
│  │  │ Firecracker│  │   gVisor   │  │   Docker   │ │           │
│  │  │  (Linux)   │  │ (macOS/Win)│  │ (Fallback) │ │           │
│  │  └────────────┘  └────────────┘  └────────────┘ │           │
│  └──────────────────────────────────────────────────┘           │
│                                                                   │
│  ┌────────────────────────────────────────────────────┐         │
│  │              Local UI (Web/System Tray)            │         │
│  │  - Real-time stats    - Earnings dashboard         │         │
│  │  - Pause/Resume       - Job history                │         │
│  │  - Settings           - Logs                       │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────────┬───────────────────────────────┘
                                │ Mutual TLS Tunnel
                                │
                  ┌─────────────▼─────────────┐
                  │  DevSphere Control Plane  │
                  │  (Job Assignment, Auth)   │
                  └───────────────────────────┘
```

---

## Installation and Setup

### System Requirements

**Operating Systems:**
- Linux: Ubuntu 20.04+, Debian 11+, CentOS 8+, Fedora 35+ (x86_64, ARM64)
- macOS: 11.0 (Big Sur) or later (Intel, Apple Silicon)
- Windows: 10/11 with WSL2 (experimental)

**Minimum Hardware:**
- CPU: 4 cores
- RAM: 8 GB
- Disk: 50 GB free
- Network: 10 Mbps upload, < 100 ms latency to control plane

**Software Dependencies:**
- Linux: KVM support for Firecracker (check: `lsmod | grep kvm`)
- macOS: Hypervisor framework (built-in)
- Windows: WSL2 with systemd

---

### Installation Steps

#### 1. Download Agent Binary

**Linux (x86_64):**
```bash
curl -fsSL https://cdn.devsphere.io/agent/latest/linux-amd64/devsphere-agent -o devsphere-agent
chmod +x devsphere-agent
sudo mv devsphere-agent /usr/local/bin/
```

**macOS (Universal):**
```bash
curl -fsSL https://cdn.devsphere.io/agent/latest/darwin-universal/devsphere-agent -o devsphere-agent
chmod +x devsphere-agent
sudo mv devsphere-agent /usr/local/bin/
```

**Windows (WSL2):**
```powershell
wsl --install -d Ubuntu-22.04
wsl
curl -fsSL https://cdn.devsphere.io/agent/latest/linux-amd64/devsphere-agent -o devsphere-agent
chmod +x devsphere-agent
sudo mv devsphere-agent /usr/local/bin/
```

---

#### 2. Initial Registration

Run the agent setup wizard:

```bash
devsphere-agent register
```

**Interactive Prompts:**
1. **Login:** Enter email and password (or OAuth token)
2. **Hardware Profiling:** Detect CPU, RAM, GPU, disk, network
3. **Benchmark:** Run 2-minute CPU benchmark (PassMark equivalent)
4. **Configuration:** Set resource caps and scheduling windows
5. **Earnings Estimate:** Display projected monthly earnings
6. **Consent:** Review and accept contributor agreement
7. **Keypair Generation:** Create RSA 4096-bit keypair for mutual TLS
8. **Registration:** Send public key and specs to control plane

**Example Output:**
```
✓ Detected: 8-core AMD Ryzen 7 5800X, 16 GB RAM, no GPU
✓ Benchmark score: 21,453 (PassMark equivalent)
✓ Estimated earnings: $80-$120/month (50% CPU cap, 12h/day)

Configuration:
  CPU Cap: 50% (4 cores)
  RAM Cap: 8 GB (50% of total)
  GPU Cap: Disabled
  Schedule: Mon-Fri 6pm-8am, Sat-Sun all day

⚠ Warning: Your hardware will run third-party code in isolated sandboxes.
   Review the security model: https://devsphere.io/security

Accept terms? [y/N]: y

✓ Agent registered successfully!
  Node ID: node-abc12345
  Token saved to: ~/.devsphere/agent.key
  
Start agent now? [Y/n]: y
```

---

#### 3. Install as System Service

**Linux (systemd):**
```bash
sudo devsphere-agent install-service
sudo systemctl enable devsphere-agent
sudo systemctl start devsphere-agent
sudo systemctl status devsphere-agent
```

**macOS (launchd):**
```bash
devsphere-agent install-service
launchctl load ~/Library/LaunchAgents/io.devsphere.agent.plist
```

**Windows (WSL2 systemd):**
```bash
sudo devsphere-agent install-service
sudo systemctl enable devsphere-agent
sudo systemctl start devsphere-agent
```

---

## Configuration

### Config File Location

- Linux: `~/.devsphere/config.yaml`
- macOS: `~/Library/Application Support/DevSphere/config.yaml`
- Windows (WSL2): `~/.devsphere/config.yaml`

### Example Configuration

```yaml
version: 1
node_id: "node-abc12345"
control_plane_url: "wss://api.devsphere.io/agent"

# Resource Limits
caps:
  cpu_percent_max: 50        # Max 50% CPU usage (4 of 8 cores)
  ram_gb_max: 8              # Max 8 GB RAM (50% of 16 GB)
  gpu_percent_max: 0         # GPU disabled
  disk_gb_max: 100           # Max 100 GB disk for workspaces
  network_mbps_max: 10       # Max 10 Mbps egress

# Scheduling Windows (UTC timezone)
schedule:
  - day: "mon-fri"
    start: "18:00"           # 6 PM
    end: "08:00"             # 8 AM next day
  - day: "sat-sun"
    start: "00:00"
    end: "23:59"

# Auto-Pause Triggers
auto_pause:
  cpu_temp_max: 85           # Celsius
  battery_min: 20            # Percent (laptops only)
  user_activity_timeout: 60  # Seconds (pause if keyboard/mouse detected)
  enabled: true

# Pricing
pricing:
  cpu_per_hour: 0.01         # USD per vCPU-hour
  ram_per_hour: 0.005        # USD per GB-hour
  disk_per_hour: 0.001       # USD per GB-hour
  gpu_per_hour: 0.00         # GPU disabled

# Security
security:
  sandbox_runtime: "firecracker"  # firecracker, gvisor, docker
  network_egress_mode: "whitelist"  # whitelist, blacklist, deny_all
  network_whitelist:
    - "*.npmjs.com"
    - "*.pypi.org"
    - "*.github.com"
    - "*.githubusercontent.com"
    - "*.docker.io"
  image_verification: true         # Verify cosign signatures
  attestation_enabled: false       # Remote attestation (TPM, requires hw support)

# Telemetry
telemetry:
  report_interval: 30              # Seconds
  log_level: "info"                # debug, info, warn, error
  metrics_retention: 7             # Days

# Local UI
local_ui:
  enabled: true
  port: 8090
  bind_address: "127.0.0.1"
```

---

## Runtime Behavior

### Sandbox Execution

#### Firecracker (Linux with KVM)

**Advantages:**
- Hardware-level isolation via KVM
- Minimal overhead (~5% CPU, 125 MB RAM per microVM)
- Strong security: no shared kernel

**Requirements:**
- KVM support: `lsmod | grep kvm` returns `kvm_intel` or `kvm_amd`
- User in `kvm` group: `sudo usermod -aG kvm $USER`

**Execution Flow:**
1. Agent receives job from control plane
2. Downloads OCI image, verifies cosign signature
3. Converts image to ext4 rootfs
4. Spawns Firecracker microVM: 2 vCPU, 4 GB RAM, network tap
5. Configures cgroup limits: CPU quota, RAM limit, block I/O throttle
6. Sets up iptables rules: deny egress except whitelist
7. Boots microVM, runs workspace container inside
8. Streams logs to control plane via WebSocket
9. On job completion: graceful shutdown, cleanup, report usage

**Resource Isolation:**
- CPU: cgroup v2 CPU quota (e.g., 2000000 µs per 1000000 µs period = 2 vCPU)
- RAM: cgroup v2 memory limit (e.g., 4 GB hard limit, OOM killer enabled)
- Disk: cgroup v2 block I/O throttle (e.g., 100 MB/s read, 50 MB/s write)
- Network: tc (traffic control) for bandwidth shaping

---

#### gVisor (macOS, Windows, Linux without KVM)

**Advantages:**
- User-space kernel: no KVM required
- Cross-platform: works on macOS, WSL2
- Good security: syscall filtering, no direct kernel access

**Limitations:**
- Higher overhead: ~15% CPU, 200 MB RAM per container
- No GPU passthrough support

**Execution Flow:**
1. Agent receives job, verifies image signature
2. Creates runsc (gVisor runtime) container with seccomp profile
3. Mounts workspace volume (encrypted tmpfs or local directory)
4. Applies cgroup limits (CPU, RAM, I/O)
5. Runs container with network namespace isolation
6. Monitors via runsc events API

---

#### Docker (Fallback)

**Use Case:** Development/testing, non-KVM Linux  
**Security:** Weaker than Firecracker/gVisor (shared kernel, root required for some operations)

**Note:** Docker fallback is **not recommended for production** due to limited isolation. Used only for agent development and testing.

---

### Telemetry Collection

Agent collects and reports metrics every 30 seconds:

**System Metrics:**
- CPU usage per core (%)
- RAM usage (used/total GB)
- Disk usage (used/total GB)
- CPU temperature (lm-sensors on Linux, powermetrics on macOS)
- Power draw (if available via RAPL on Linux, powermetrics on macOS)
- Network traffic (RX/TX Mbps)

**Job Metrics:**
- Active job count
- CPU-seconds consumed per job
- RAM-GB-seconds consumed per job
- Disk I/O per job (MB read/written)
- Network I/O per job (MB sent/received)

**Earnings Metrics:**
- Total earnings today/week/month
- Earnings per job
- Fill rate (% of available capacity utilized)

**Telemetry Endpoint:**
```
POST https://api.devsphere.io/v1/telemetry/node-report
Content-Type: application/json
Authorization: Bearer <agent_token>

{
  "node_id": "node-abc12345",
  "timestamp": "2024-01-15T11:00:00Z",
  "system": {
    "cpu_usage": 0.45,
    "ram_usage": 0.60,
    "disk_usage": 0.30,
    "cpu_temp": 65,
    "power_watts": 120
  },
  "jobs": [
    {
      "job_id": "job-xyz789",
      "cpu_seconds": 120,
      "ram_gb_seconds": 240,
      "status": "running"
    }
  ]
}
```

---

### Auto-Pause Logic

Agent automatically pauses job execution when:

1. **CPU Temperature > 85°C:**
   - Kill all active jobs gracefully (SIGTERM, 30s timeout, then SIGKILL)
   - Mark node as `paused_thermal`
   - Resume when temp < 75°C for 2 consecutive readings (1 minute)

2. **Battery < 20% (laptops):**
   - Pause new job assignments
   - Continue existing jobs until completion or battery < 10% (force kill)
   - Resume when battery > 30%

3. **User Activity Detected:**
   - Monitor keyboard/mouse input (via uinput on Linux, IOKit on macOS)
   - If activity detected within last 60 seconds: pause new jobs
   - Resume after 5 minutes of inactivity

4. **Scheduled Downtime:**
   - Outside configured schedule windows: mark node `offline`
   - Jobs are not terminated abruptly; new jobs not accepted

**Notification:**
- Desktop notification: "DevSphere: Paused due to high CPU temperature (87°C)"
- Local UI: red banner with pause reason
- Control plane updated: node status changed to `paused`

---

## Local UI

### Access

- URL: `http://localhost:8090`
- Authentication: Local session token (no password required, bound to localhost)

### Dashboard

**Overview Tab:**
- Real-time stats: CPU/RAM/disk usage, temperature, active jobs
- Earnings: today ($2.40), this week ($14.50), this month ($58.20)
- Fill rate: 67% (16h active out of 24h available)
- Status: ✓ Online, 2 active jobs

**Jobs Tab:**
- Active jobs: job_id, workspace_id, uptime, CPU%, RAM, earnings
- Recent jobs: last 50 completed jobs with earnings and runtime
- Job details: logs, resource usage charts

**Earnings Tab:**
- Charts: daily earnings (last 30 days), hourly fill rate
- Breakdown: workspace hosting ($55), referral bonuses ($3.20)
- Comparison: your earnings vs network average ($62/month)

**Settings Tab:**
- Resource caps: sliders for CPU%, RAM GB, disk GB
- Scheduling: visual calendar editor for availability windows
- Auto-pause: checkboxes for thermal/battery/user-activity triggers
- Pricing: manual override for hourly rates (default: platform suggested)

**Controls:**
- **Pause All Jobs:** Gracefully stop accepting new jobs, complete existing ones
- **Resume:** Re-enable job assignments
- **Emergency Stop:** Immediately kill all jobs (use for debugging only)
- **Uninstall Agent:** Remove agent, revoke token, optionally delete config

---

## Security and Attestation

### Signed Manifests

All workspace images must be signed with cosign (Sigstore):

**Verification Flow:**
1. Agent receives job with `image_url` and `image_signature`
2. Downloads image from OCI registry
3. Runs: `cosign verify --key devsphere-public.pem <image_url>`
4. If verification fails: reject job, report to control plane

**Platform Public Key:**
- Embedded in agent binary
- Also available at: `https://api.devsphere.io/.well-known/cosign.pub`

---

### Network Egress Control

**Whitelist Mode (Default):**
- Allow: package registries (npm, PyPI, RubyGems, Maven)
- Allow: git hosts (github.com, gitlab.com, bitbucket.org)
- Allow: CDNs (cloudflare.com, amazonaws.com, googleapis.com)
- Deny: all other domains

**Implementation (Linux iptables):**
```bash
# Default deny
iptables -A FORWARD -o eth0 -j DROP

# Allow DNS
iptables -A FORWARD -p udp --dport 53 -j ACCEPT
iptables -A FORWARD -p tcp --dport 53 -j ACCEPT

# Allow HTTPS to whitelisted domains (via DNS-based filtering)
iptables -A FORWARD -p tcp --dport 443 -m string --string "npmjs.com" --algo bm -j ACCEPT
# ... (repeated for each domain)

# Allow control plane tunnel
iptables -A FORWARD -d <control_plane_ip> -j ACCEPT
```

---

### Mining Detection

Agent monitors for unauthorized crypto mining:

**Heuristics:**
1. **CPU Pattern:** CPU usage > 90% for > 5 minutes + low I/O + no network activity
2. **Binary Signatures:** Scan for known mining binaries (xmrig, ethminer, PhoenixMiner, etc.)
3. **Network Connections:** Detect outbound connections to known mining pools (sparkpool.com, f2pool.com, etc.)
4. **GPU Kernels:** Monitor CUDA/OpenCL kernel launch patterns (high frequency, specific hash functions)

**Remediation:**
1. **Detection:** Flag job as suspicious
2. **Immediate:** Kill job (SIGKILL), take memory dump for analysis
3. **Report:** Send incident report to control plane with evidence
4. **User:** Desktop notification: "Blocked mining workload from workspace ws-123"
5. **Platform:** User account suspended (1st: warning, 2nd: 30-day ban, 3rd: permanent)

**Whitelist Exceptions:**
- Legitimate compute-intensive workloads (ML training, video encoding, scientific simulations)
- User can manually approve flagged jobs after review

---

### Remote Attestation (Optional)

For contributors with TPM 2.0 hardware:

**Enrollment:**
1. Agent generates attestation keypair in TPM
2. Sends endorsement key (EK) certificate to control plane
3. Control plane verifies EK against manufacturer database

**Runtime Attestation:**
1. Control plane sends nonce to agent
2. Agent creates attestation quote: hash of (kernel, agent binary, config) signed by TPM
3. Control plane verifies quote, ensures no tampering
4. Jobs with "high-security" flag only run on attested nodes

**Benefits:**
- Proof that agent is running unmodified software
- Proof that sandbox is enabled (not bypassed)
- Premium pricing: 10% higher rates for attested nodes

---

## Updates and Maintenance

### Automatic Updates

Agent checks for updates every 6 hours:

**Update Flow:**
1. Agent queries: `GET https://api.devsphere.io/v1/agent/latest-version`
2. If new version available: download binary, verify GPG signature
3. Wait for all active jobs to complete (or max 2 hours)
4. Stop agent process, replace binary, restart
5. Verify health: reconnect to control plane, resume operations

**Manual Update:**
```bash
devsphere-agent update
# or
sudo systemctl restart devsphere-agent  # will auto-update on restart
```

---

### Logs

**Location:**
- Linux: `/var/log/devsphere-agent.log`
- macOS: `~/Library/Logs/DevSphere/agent.log`
- Windows (WSL2): `~/.devsphere/logs/agent.log`

**Log Rotation:**
- Max size: 100 MB per file
- Keep last 5 rotated files
- Compress old logs with gzip

**Log Levels:**
```yaml
# config.yaml
telemetry:
  log_level: "info"  # debug, info, warn, error
```

**Example Logs:**
```
2024-01-15T11:00:00Z INFO  Agent started, node_id=node-abc12345
2024-01-15T11:00:05Z INFO  Connected to control plane
2024-01-15T11:01:30Z INFO  Job assigned: job_id=job-xyz789, workspace_id=ws-123
2024-01-15T11:01:35Z INFO  Firecracker microVM started, pid=12345
2024-01-15T11:05:42Z WARN  CPU temp 82°C, approaching threshold
2024-01-15T12:10:15Z INFO  Job completed: job_id=job-xyz789, runtime=65m, earned=$0.12
```

---

## Troubleshooting

### Common Issues

**Issue: Agent fails to register**
- **Cause:** Firewall blocking WSS connection to control plane
- **Fix:** Whitelist `api.devsphere.io:443` in firewall

**Issue: Jobs fail with "sandbox runtime unavailable"**
- **Cause:** KVM not enabled or missing permissions
- **Fix (Linux):** `sudo modprobe kvm_intel && sudo usermod -aG kvm $USER`

**Issue: High CPU temperature, agent keeps pausing**
- **Cause:** Insufficient cooling, dust in fans, thermal paste degraded
- **Fix:** Clean hardware, reduce `cpu_percent_max` in config (e.g., 30%)

**Issue: Low earnings, fill rate < 20%**
- **Cause:** Pricing too high, or low availability hours
- **Fix:** Lower pricing to match market average, expand schedule windows

---

### Support

**Debugging Mode:**
```bash
devsphere-agent --log-level=debug
```

**Collect Diagnostics:**
```bash
devsphere-agent diagnose > diagnostics.txt
# Includes: system info, config, recent logs, active jobs
```

**Contact Support:**
- Discord: discord.gg/devsphere
- Email: support@devsphere.io
- Docs: docs.devsphere.io/agent

---

## Uninstallation

**Stop Agent:**
```bash
sudo systemctl stop devsphere-agent
sudo systemctl disable devsphere-agent
```

**Remove Service:**
```bash
sudo devsphere-agent uninstall-service
```

**Delete Files:**
```bash
sudo rm /usr/local/bin/devsphere-agent
rm -rf ~/.devsphere
rm -rf /var/log/devsphere-agent.log
```

**Revoke Token:**
```bash
devsphere-agent revoke-token
# or manually at: https://devsphere.io/settings/nodes
```

---

**Version:** 1.0  
**Last Updated:** [YYYY-MM-DD]
