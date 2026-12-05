# Complete REST API Reference & Endpoint Specifications

This document catalogs every REST endpoint exposed by the FastAPI backend, complete with HTTP methods, request headers, schemas, real JSON payloads, and response status codes.

Base URL: `http://localhost:8000` (or `http://localhost:8000/api/v1`)

---

## 1. System Health & Observability Endpoints

### A. Health Check
- **Endpoint**: `GET /health`
- **Description**: Verifies API availability, active environment, and observability hooks.
- **Response `200 OK`**:
  ```json
  {
    "status": "ok",
    "project": "AI Incident Response Platform",
    "environment": "development",
    "observability": {
      "metrics": "/metrics",
      "tracing": "OpenTelemetry enabled",
      "database": "PostgreSQL (instrumented)"
    }
  }
  ```

### B. Prometheus Metrics
- **Endpoint**: `GET /metrics`
- **Description**: Exposes real-time Prometheus scrape metrics.
- **Content-Type**: `text/plain; version=0.0.4; charset=utf-8`

---

## 2. Incident Simulation Controller Endpoints

### A. Get Current Simulation State
- **Endpoint**: `GET /api/v1/incidents/config`
- **Response `200 OK`**:
  ```json
  {
    "active_scenarios": {
      "simulate_db_timeout": false,
      "simulate_payment_failure": false,
      "simulate_slow_api": false,
      "simulate_slow_api_latency_ms": 2000,
      "simulate_background_failure": false
    }
  }
  ```

### B. Update Simulation State
- **Endpoint**: `POST /api/v1/incidents/config`
- **Request Body**:
  ```json
  {
    "simulate_db_timeout": true,
    "simulate_slow_api": true,
    "simulate_slow_api_latency_ms": 3500
  }
  ```
- **Response `200 OK`**: Updated `IncidentScenarioStatus`.

### C. Reset Simulation to Normal
- **Endpoint**: `POST /api/v1/incidents/reset`
- **Response `200 OK`**: Returns all flags set to `false`.

---

## 3. Investigation & Multi-Agent Orchestration Endpoints

### A. Launch Multi-Agent Investigation
- **Endpoint**: `POST /api/v1/incidents/multi-agent-investigate`
- **Request Body**:
  ```json
  {
    "incident": {
      "incident_id": "inc-prod-8821",
      "title": "Spike in 500 errors on checkout due to NoneType in auth header",
      "description": "Users reporting 500 errors on /api/orders. Logs show AttributeError: 'NoneType' object has no attribute 'startswith'.",
      "service": "order-service",
      "severity": "critical",
      "scenario": "auth_failure"
    },
    "supervisor_type": "deterministic",
    "auto_rca": true,
    "auto_propose_fix": true,
    "auto_verify_fix": true
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "status": "in_progress",
    "investigation_id": "orch_a1b2c3d4e5f6",
    "supervisor_decision": {
      "selected_agents": ["log_agent", "code_agent"],
      "priority_order": ["log_agent", "code_agent"],
      "reasoning_summary": "Detected 500 error and exception stack trace; scheduled log and code agents."
    },
    "agent_results": [
      {
        "agent_name": "log_agent",
        "status": "completed",
        "summary": "Located unhandled exception in order_service.py line 42",
        "findings": ["NoneType has no attribute 'startswith' when Authorization header is absent"],
        "confidence": "HIGH",
        "duration_ms": 240.5
      }
    ],
    "total_evidence_count": 3,
    "rca": {
      "root_cause": "Missing null check for Authorization header in request guard.",
      "affected_component": "order-service (auth guard)",
      "severity": "critical",
      "confidence": "HIGH",
      "recommended_next_action": "Apply safe optional header check before calling .startswith()"
    },
    "fix_proposal": {
      "proposal_id": "fix_9921",
      "summary": "Add safe None check for authorization header",
      "affected_files": ["backend/app/services/order_service.py"],
      "unified_diff": "--- a/order_service.py\n+++ b/order_service.py\n@@ -42,1 +42,1 @@\n-if auth_header.startswith('Bearer '):\n+if auth_header and auth_header.startswith('Bearer '):",
      "risk_level": "LOW",
      "status": "proposed"
    },
    "verification_result": {
      "verification_id": "verif-7712",
      "status": "passed",
      "tests_run": 1,
      "tests_passed": 1,
      "build_status": "passed"
    },
    "approval": {
      "approval_id": "appr-3301",
      "status": "pending",
      "risk_level": "LOW"
    }
  }
  ```

### B. Get Investigation State by ID
- **Endpoint**: `GET /api/v1/incidents/investigations/{investigation_id}`
- **Response `200 OK`**: Returns current cached `MultiAgentInvestigationResponse`.
- **Response `404 Not Found`**: If investigation ID is missing or expired.

### C. Process Human Approval / Rejection
- **Endpoint**: `POST /api/v1/incidents/approval/{investigation_id}`
- **Request Body (Approve)**:
  ```json
  {
    "decision": "approve",
    "reviewed_by": "lead-sre-sarah",
    "target_repo": "my-org/ai-incident-response",
    "target_branch": "main"
  }
  ```
- **Request Body (Reject)**:
  ```json
  {
    "decision": "reject",
    "reviewed_by": "lead-sre-sarah",
    "rejection_reason": "Root cause accurate, but fix requires migration update."
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "approval_id": "appr-3301",
    "status": "approved",
    "reviewed_by": "lead-sre-sarah",
    "reviewed_at": "2026-10-31T12:05:00Z",
    "pr_url": "https://github.com/my-org/ai-incident-response/pull/42",
    "pr_number": 42
  }
  ```

### D. Re-Verify Fix On-Demand
- **Endpoint**: `POST /api/v1/incidents/verify/{investigation_id}`
- **Description**: Re-runs the isolated sandbox compilation and pytest suite.
- **Response `200 OK`**: Updated `VerificationResult`.

---

## 4. E-Commerce Domain Endpoints (Orders & Payments)

### A. Create Order
- **Endpoint**: `POST /api/v1/orders`
- **Request Body**:
  ```json
  {
    "customer_id": "cust_9921",
    "amount": 149.99,
    "currency": "USD",
    "items": [{"sku": "PROD-1", "quantity": 1, "price": 149.99}]
  }
  ```
- **Response `201 Created`**: Order object with generated `id` (`ord_xxxxxxxxxxxx`).

### B. Process Payment
- **Endpoint**: `POST /api/v1/payments`
- **Request Body**:
  ```json
  {
    "order_id": "ord_a1b2c3d4e5f6",
    "amount": 149.99,
    "currency": "USD",
    "provider": "mock_stripe"
  }
  ```
- **Response `201 Created`**: Payment object with status `SUCCESS` or simulated `FAILED`.
