# DevSphere: Core API Specification

## Base URL

**Production:** `https://api.devsphere.io/v1`  
**Staging:** `https://api-staging.devsphere.io/v1`

## Authentication

All authenticated endpoints require a `Bearer` token in the `Authorization` header:

```
Authorization: Bearer <JWT_ACCESS_TOKEN>
```

**Token Format:** JWT (RS256)  
**Access Token Expiry:** 15 minutes  
**Refresh Token Expiry:** 7 days

---

## API Endpoints

### Authentication

#### `POST /auth/signup`

Register a new user account.

**Request Body:**
```json
{
  "email": "alice@example.com",
  "password": "SecurePass123!",
  "role": "developer",  // or "contributor"
  "referrer_id": "ALICE-X7F3"  // optional
}
```

**Response (201 Created):**
```json
{
  "user_id": "uuid-1234",
  "email": "alice@example.com",
  "role": "developer",
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 900
}
```

**Errors:**
- `400 Bad Request`: Invalid email or weak password
- `409 Conflict`: Email already registered

---

#### `POST /auth/login`

Authenticate and receive JWT tokens.

**Request Body:**
```json
{
  "email": "alice@example.com",
  "password": "SecurePass123!"
}
```

**Response (200 OK):**
```json
{
  "user_id": "uuid-1234",
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 900
}
```

**Errors:**
- `401 Unauthorized`: Invalid credentials
- `429 Too Many Requests`: Rate limit exceeded (10 attempts/hour)

---

#### `POST /auth/refresh`

Refresh an expired access token.

**Request Body:**
```json
{
  "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 900
}
```

**Errors:**
- `401 Unauthorized`: Invalid or expired refresh token

---

#### `POST /auth/logout`

Invalidate current session.

**Headers:** `Authorization: Bearer <token>`

**Response (204 No Content)**

---

### Workspaces

#### `POST /workspaces/create`

Provision a new workspace.

**Headers:** `Authorization: Bearer <token>`

**Request Body:**
```json
{
  "template_id": "nodejs-18",
  "size": "medium",  // small, medium, large
  "preemptible": false,
  "name": "My Project",
  "env_vars": {
    "NODE_ENV": "development"
  }
}
```

**Response (201 Created):**
```json
{
  "workspace_id": "ws-uuid-5678",
  "status": "provisioning",
  "estimated_cost_per_hour": 0.06,
  "eta_seconds": 60,
  "created_at": "2024-01-15T10:30:00Z"
}
```

**Errors:**
- `400 Bad Request`: Invalid template or size
- `402 Payment Required`: Insufficient credits
- `503 Service Unavailable`: No capacity available

---

#### `GET /workspaces/:id/status`

Get workspace details and status.

**Headers:** `Authorization: Bearer <token>`

**Response (200 OK):**
```json
{
  "workspace_id": "ws-uuid-5678",
  "status": "running",  // provisioning, running, stopped, failed
  "url": "https://ws-uuid-5678.devsphere.io",
  "node_id": "node-uuid-9012",
  "node_type": "contributor",  // or "company_pool"
  "size": "medium",
  "preemptible": false,
  "uptime_seconds": 3600,
  "cost_so_far": 0.06,
  "created_at": "2024-01-15T10:30:00Z",
  "last_activity": "2024-01-15T11:00:00Z"
}
```

**Errors:**
- `404 Not Found`: Workspace does not exist

---

#### `POST /workspaces/:id/stop`

Stop a running workspace and save snapshot.

**Headers:** `Authorization: Bearer <token>`

**Response (202 Accepted):**
```json
{
  "workspace_id": "ws-uuid-5678",
  "status": "stopping",
  "snapshot_id": "snap-uuid-3456"
}
```

---

#### `DELETE /workspaces/:id`

Permanently delete a workspace.

**Headers:** `Authorization: Bearer <token>`

**Response (204 No Content)**

---

#### `GET /workspaces/:id/url`

Get VS Code web access URL.

**Headers:** `Authorization: Bearer <token>`

**Response (200 OK):**
```json
{
  "url": "https://ws-uuid-5678.devsphere.io?token=access_token_here",
  "expires_at": "2024-01-15T12:30:00Z"
}
```

---

### Templates

#### `GET /templates`

List available workspace templates.

**Response (200 OK):**
```json
{
  "templates": [
    {
      "id": "blank",
      "name": "Blank Ubuntu",
      "description": "Ubuntu 22.04 with basic tools",
      "image_url": "registry.devsphere.io/templates/blank:latest",
      "default_size": "small",
      "icon": "ubuntu",
      "tags": ["linux", "general"]
    },
    {
      "id": "nodejs-18",
      "name": "Node.js 18",
      "description": "Node.js 18 LTS with npm and Yarn",
      "image_url": "registry.devsphere.io/templates/nodejs:18",
      "default_size": "medium",
      "icon": "nodejs",
      "tags": ["javascript", "nodejs"]
    }
  ]
}
```

---

### Marketplace

#### `POST /marketplace/match`

Match a workspace request to available nodes.

**Headers:** `Authorization: Bearer <token>`

**Request Body:**
```json
{
  "specs": {
    "cpu_cores": 2,
    "ram_gb": 4,
    "disk_gb": 10,
    "gpu": false
  },
  "geo_pref": "us-east",  // us-east, us-west, eu-west, ap-south, any
  "max_price_per_hour": 0.10,
  "preemptible": false
}
```

**Response (200 OK):**
```json
{
  "matches": [
    {
      "node_id": "node-uuid-9012",
      "node_type": "contributor",
      "location": "us-east-1",
      "price_per_hour": 0.05,
      "reliability_score": 0.95,
      "latency_ms": 45,
      "eta_seconds": 60
    },
    {
      "node_id": "company-pool-1",
      "node_type": "company_pool",
      "location": "us-east-1",
      "price_per_hour": 0.08,
      "reliability_score": 0.99,
      "latency_ms": 30,
      "eta_seconds": 30
    }
  ],
  "surge_multiplier": 1.0  // 1.0 = normal, 1.5 = high demand, 2.0 = peak
}
```

**Errors:**
- `503 Service Unavailable`: No nodes match criteria

---

#### `GET /marketplace/nodes`

List all available contributor nodes and company pools (admin only).

**Headers:** `Authorization: Bearer <token>`

**Response (200 OK):**
```json
{
  "nodes": [
    {
      "node_id": "node-uuid-9012",
      "type": "contributor",
      "specs": {
        "cpu_cores": 8,
        "ram_gb": 16,
        "disk_gb": 500,
        "gpu_model": null
      },
      "location": "us-east-1",
      "price_per_hour": 0.05,
      "reliability_score": 0.95,
      "state": "available",  // available, busy, offline
      "fill_rate": 0.67,
      "last_heartbeat": "2024-01-15T11:00:00Z"
    }
  ],
  "total": 523,
  "available": 312
}
```

---

#### `POST /marketplace/nodes/register`

Register a new contributor node (called by agent).

**Headers:** `Authorization: Bearer <token>`

**Request Body:**
```json
{
  "specs": {
    "cpu_cores": 8,
    "ram_gb": 16,
    "disk_gb": 500,
    "gpu_model": null
  },
  "benchmark_score": 15234,  // PassMark CPU score
  "location": "us-east-1",
  "price_per_hour": 0.05
}
```

**Response (201 Created):**
```json
{
  "node_id": "node-uuid-9012",
  "agent_token": "secure_token_for_mutual_tls",
  "tunnel_endpoint": "wss://tunnel.devsphere.io/nodes/node-uuid-9012"
}
```

---

#### `POST /marketplace/nodes/:id/heartbeat`

Update node health status (called by agent every 30s).

**Headers:** `Authorization: Bearer <agent_token>`

**Request Body:**
```json
{
  "cpu_usage": 0.45,
  "ram_usage": 0.60,
  "temp_celsius": 65,
  "power_watts": 120,
  "active_jobs": 2,
  "state": "available"
}
```

**Response (200 OK):**
```json
{
  "acknowledged": true,
  "pending_jobs": []  // array of job assignments
}
```

---

### Jobs (Internal API for Agents)

#### `POST /jobs/start`

Start a job on a contributor node.

**Headers:** `Authorization: Bearer <agent_token>`

**Request Body:**
```json
{
  "job_id": "job-uuid-1111",
  "workspace_id": "ws-uuid-5678",
  "image_url": "registry.devsphere.io/templates/nodejs:18",
  "image_signature": "sha256:abcd1234...",
  "limits": {
    "cpu_millicores": 2000,
    "ram_mb": 4096,
    "disk_gb": 10,
    "network_mbps": 10
  },
  "env_vars": {
    "NODE_ENV": "development"
  }
}
```

**Response (202 Accepted):**
```json
{
  "job_id": "job-uuid-1111",
  "status": "starting"
}
```

---

#### `POST /jobs/stop`

Stop a running job.

**Headers:** `Authorization: Bearer <agent_token>`

**Request Body:**
```json
{
  "job_id": "job-uuid-1111",
  "reason": "user_requested"  // user_requested, eviction, policy_violation
}
```

**Response (200 OK):**
```json
{
  "job_id": "job-uuid-1111",
  "status": "stopped",
  "exit_code": 0,
  "runtime_seconds": 3600,
  "cpu_seconds_used": 7200,
  "ram_gb_seconds_used": 14400
}
```

---

### Billing

#### `GET /billing/estimate`

Estimate cost for a workspace configuration.

**Headers:** `Authorization: Bearer <token>`

**Query Parameters:**
- `size`: small, medium, large
- `hours`: number (default: 1)
- `preemptible`: true/false (default: false)

**Example:** `GET /billing/estimate?size=medium&hours=40&preemptible=false`

**Response (200 OK):**
```json
{
  "size": "medium",
  "hours": 40,
  "preemptible": false,
  "price_per_hour": 0.06,
  "total_cost": 2.40,
  "breakdown": {
    "compute": 2.00,
    "storage": 0.20,
    "network": 0.20
  }
}
```

---

#### `POST /billing/credits/add`

Add prepaid credits to user account.

**Headers:** `Authorization: Bearer <token>`

**Request Body:**
```json
{
  "amount": 50.00,
  "payment_method_id": "pm_stripe_abc123"  // Stripe payment method
}
```

**Response (200 OK):**
```json
{
  "transaction_id": "txn-uuid-2222",
  "amount": 50.00,
  "bonus": 5.00,  // 10% bonus on $50+ deposits
  "new_balance": 55.00
}
```

---

#### `GET /billing/balance`

Get current prepaid credit balance.

**Headers:** `Authorization: Bearer <token>`

**Response (200 OK):**
```json
{
  "balance": 55.00,
  "pending_charges": 2.40,
  "available": 52.60
}
```

---

#### `GET /billing/invoices`

List invoices for the user.

**Headers:** `Authorization: Bearer <token>`

**Query Parameters:**
- `page`: number (default: 1)
- `per_page`: number (default: 20, max: 100)

**Response (200 OK):**
```json
{
  "invoices": [
    {
      "invoice_id": "inv-uuid-3333",
      "period_start": "2024-01-01T00:00:00Z",
      "period_end": "2024-01-31T23:59:59Z",
      "total": 42.50,
      "status": "paid",
      "pdf_url": "https://s3.amazonaws.com/devsphere-invoices/inv-uuid-3333.pdf",
      "created_at": "2024-02-01T00:00:00Z"
    }
  ],
  "total": 12,
  "page": 1,
  "per_page": 20
}
```

---

#### `GET /billing/usage`

Get real-time usage for active workspaces.

**Headers:** `Authorization: Bearer <token>`

**Response (200 OK):**
```json
{
  "workspaces": [
    {
      "workspace_id": "ws-uuid-5678",
      "name": "My Project",
      "uptime_seconds": 3600,
      "cost_so_far": 0.06,
      "cpu_usage_avg": 0.45,
      "ram_usage_avg": 0.60
    }
  ],
  "total_cost_today": 0.18
}
```

---

### Payments (Contributors)

#### `POST /payments/payout-request`

Request a payout of earnings.

**Headers:** `Authorization: Bearer <token>`

**Request Body:**
```json
{
  "method": "bank_transfer",  // bank_transfer, paypal, usdc
  "amount": 150.00,
  "currency": "USD"
}
```

**Response (202 Accepted):**
```json
{
  "payout_id": "payout-uuid-4444",
  "status": "pending",  // pending, processing, completed, failed
  "amount": 150.00,
  "method": "bank_transfer",
  "estimated_arrival": "2024-01-22T00:00:00Z"
}
```

**Errors:**
- `400 Bad Request`: Amount below minimum ($50)
- `403 Forbidden`: KYC not completed
- `422 Unprocessable Entity`: Insufficient balance

---

#### `GET /payments/earnings`

Get contributor earnings summary.

**Headers:** `Authorization: Bearer <token>`

**Response (200 OK):**
```json
{
  "total_earned": 1250.00,
  "pending_balance": 150.00,
  "lifetime_payouts": 1100.00,
  "current_month": 180.00,
  "breakdown": {
    "workspace_hosting": 1200.00,
    "referral_bonuses": 50.00
  }
}
```

---

### Referrals

#### `POST /referrals/create`

Generate a referral link.

**Headers:** `Authorization: Bearer <token>`

**Response (201 Created):**
```json
{
  "referral_code": "ALICE-X7F3",
  "referral_url": "https://devsphere.io/signup?ref=ALICE-X7F3",
  "created_at": "2024-01-15T10:30:00Z"
}
```

---

#### `GET /referrals/:id/status`

Get referral details and earnings.

**Headers:** `Authorization: Bearer <token>`

**Response (200 OK):**
```json
{
  "referral_code": "ALICE-X7F3",
  "total_referrals": 12,
  "active_referrals": 8,
  "pending_referrals": 4,
  "total_earned": 250.00,
  "vested_earned": 180.00,
  "pending_vest": 70.00,
  "referrals": [
    {
      "referee_email": "bob@example.com",
      "status": "active",
      "activated_at": "2024-01-10T00:00:00Z",
      "credited_amount": 25.00,
      "recurring_earned": 15.00
    }
  ]
}
```

---

#### `GET /referrals/earnings`

Get referral earnings breakdown.

**Headers:** `Authorization: Bearer <token>`

**Response (200 OK):**
```json
{
  "signup_credits": 200.00,
  "recurring_commissions": 50.00,
  "total": 250.00,
  "vested": 180.00,
  "unvested": 70.00
}
```

---

### Compliance

#### `POST /compliance/kyc-upload`

Upload KYC documents for verification.

**Headers:** `Authorization: Bearer <token>`

**Request Body (multipart/form-data):**
```
document_type: "drivers_license"  // drivers_license, passport, national_id
document_front: <file>
document_back: <file>  // optional for passport
selfie: <file>
```

**Response (202 Accepted):**
```json
{
  "kyc_id": "kyc-uuid-5555",
  "status": "pending",
  "estimated_verification_time": "2-5 minutes"
}
```

---

#### `GET /compliance/kyc-status`

Check KYC verification status.

**Headers:** `Authorization: Bearer <token>`

**Response (200 OK):**
```json
{
  "status": "verified",  // pending, verified, rejected
  "verified_at": "2024-01-15T10:35:00Z",
  "next_renewal": "2025-01-15T00:00:00Z"
}
```

---

#### `POST /compliance/incidents/report`

Report an SLA breach or issue.

**Headers:** `Authorization: Bearer <token>`

**Request Body:**
```json
{
  "workspace_id": "ws-uuid-5678",
  "incident_type": "sla_breach",  // sla_breach, data_loss, security_issue
  "description": "Workspace unavailable for 2 hours",
  "occurred_at": "2024-01-15T08:00:00Z"
}
```

**Response (201 Created):**
```json
{
  "incident_id": "inc-uuid-6666",
  "status": "investigating",
  "estimated_resolution": "2024-01-16T00:00:00Z"
}
```

---

#### `GET /compliance/tax-docs`

Get tax documents (1099-MISC for US contributors).

**Headers:** `Authorization: Bearer <token>`

**Query Parameters:**
- `year`: number (e.g., 2024)

**Response (200 OK):**
```json
{
  "documents": [
    {
      "year": 2024,
      "form_type": "1099-MISC",
      "total_earnings": 12500.00,
      "pdf_url": "https://s3.amazonaws.com/devsphere-tax/1099-MISC-2024.pdf",
      "created_at": "2025-01-31T00:00:00Z"
    }
  ]
}
```

---

### Telemetry (Agent → Control Plane)

#### `POST /telemetry/node-report`

Report node health and metrics.

**Headers:** `Authorization: Bearer <agent_token>`

**Request Body:**
```json
{
  "node_id": "node-uuid-9012",
  "timestamp": "2024-01-15T11:00:00Z",
  "metrics": {
    "cpu_usage": 0.45,
    "ram_usage": 0.60,
    "disk_usage": 0.30,
    "temp_celsius": 65,
    "power_watts": 120,
    "network_rx_mbps": 5.2,
    "network_tx_mbps": 3.8
  },
  "active_jobs": ["job-uuid-1111", "job-uuid-2222"]
}
```

**Response (200 OK):**
```json
{
  "acknowledged": true
}
```

---

## Rate Limits

| Endpoint | Limit |
|----------|-------|
| `POST /auth/login` | 10 requests/hour per IP |
| `POST /auth/signup` | 5 requests/hour per IP |
| Authenticated APIs | 100 requests/minute per user |
| `POST /marketplace/nodes/:id/heartbeat` | 120 requests/hour per node |

**Rate Limit Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1610726400
```

**Response (429 Too Many Requests):**
```json
{
  "error": "rate_limit_exceeded",
  "message": "Rate limit exceeded. Try again in 42 seconds.",
  "retry_after": 42
}
```

---

## Error Responses

All errors follow this format:

```json
{
  "error": "error_code",
  "message": "Human-readable error message",
  "details": {
    "field": "Specific field error (optional)"
  }
}
```

**Common Error Codes:**
- `unauthorized`: Missing or invalid authentication
- `forbidden`: Insufficient permissions
- `not_found`: Resource does not exist
- `validation_error`: Invalid request parameters
- `insufficient_funds`: Not enough credits
- `rate_limit_exceeded`: Too many requests

---

## Webhooks

DevSphere can send webhooks for important events:

**Workspace Events:**
- `workspace.created`
- `workspace.started`
- `workspace.stopped`
- `workspace.failed`

**Payout Events:**
- `payout.pending`
- `payout.completed`
- `payout.failed`

**Referral Events:**
- `referral.activated`
- `referral.credited`

**Webhook Payload:**
```json
{
  "event": "workspace.started",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "workspace_id": "ws-uuid-5678",
    "url": "https://ws-uuid-5678.devsphere.io"
  }
}
```

**Signature Verification:** HMAC-SHA256 with webhook secret in `X-DevSphere-Signature` header

---

**Version:** 1.0  
**Last Updated:** [YYYY-MM-DD]
