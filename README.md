# AI Incident Response & Autonomous Debugging Platform

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688.svg)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-15.2.0-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.0.0-61dafb.svg)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791.svg)](https://www.postgresql.org/)
[![MCP](https://img.shields.io/badge/MCP-Read--Only%20Tools-8A2BE2.svg)](https://modelcontextprotocol.io/)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Instrumented-f5a800.svg)](https://opentelemetry.io/)
[![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-e6522c.svg)](https://prometheus.io/)

> **An AI-powered Tier-1 Site Reliability Engineer (SRE)** that investigates production outages across logs, code, database health, and distributed traces, builds a verified fix inside a temporary sandbox, and waits for **human approval** before opening a GitHub Pull Request.

---

## 1. What Is This Project? (Explained Simply)

Imagine an e-commerce app suddenly starts failing customer checkouts at **3:00 AM**:

- **The Old Manual Way:** An engineer wakes up, checks application logs in one tab, Prometheus charts in another, OpenTelemetry traces in a third, PostgreSQL stats in a fourth, and source code in GitHub. Just finding *why* it broke often takes **45–90 minutes** before writing a single line of fix.
- **This Platform's Way:** It works like an **automated AI SRE team** with strict safety guardrails:
  1. **Simulate or Receive an Incident:** An outage occurs on the simulated e-commerce Order & Payment service (e.g., DB timeout, 502 payment gateway failure, slow API cascade, or background worker crash).
  2. **Smart Triage (`DeterministicSupervisor`):** Like a Team Lead, the supervisor reads the incident symptoms and picks the right specialist agents instead of wasting time running everything blindly.
  3. **Safe Read-Only Inspection (`FastMCP`):** Specialist agents (`log_agent`, `code_agent`, `database_agent`, `trace_agent`) inspect real telemetry using **8 read-only MCP tools**, hard-capped at **3 tool calls per agent** so nothing loops forever.
  4. **Root Cause & Fix Proposal:** The `rca_agent` combines all evidence into a clear Root Cause Analysis (RCA), and the `fix_agent` writes a minimal **unified diff patch** (or cleanly reports `no_code_fix_required` if the issue is an external vendor outage).
  5. **Isolated Sandbox Verification:** `VerificationService` copies files into an isolated `tempfile.TemporaryDirectory`, applies the patch, runs syntax compilation (`python -m compileall`) and `pytest` — **never touching the real repository files**.
  6. **Human Approval Gate -> GitHub PR:** A human engineer reviews the evidence, diff, and test output in the Next.js dashboard and clicks **Approve** or **Reject**. Only after human approval does `GitHubService` open a Pull Request.

---

## 2. System Architecture

The platform is built in **four clean layers**: Presentation (`Next.js 15`), API & Orchestration (`FastAPI` + `InvestigationOrchestrator`), Multi-Agent + Read-Only MCP Tools (`Google Gemini` / `MockLLMProvider` + `FastMCP`), and Storage/Observability (`PostgreSQL 16`, `OpenTelemetry`, `Prometheus`, `Grafana`, `GitHub API`).

```mermaid
flowchart TB
    subgraph UI["Presentation Layer — Next.js 15 / React 19 / Tailwind CSS"]
        Cockpit["SRE Cockpit Dashboard<br/>(Incident Trigger, Evidence Dossier, Diff Viewer, Approval Gate)"]
    end

    subgraph API["API & Observability Layer — FastAPI + Middleware"]
        IncAPI["/api/v1/incidents/*<br/>(Config, Investigate, Verify, Approve)"]
        BizAPI["/api/v1/orders & /payments<br/>(Simulated Production E-Commerce API)"]
        ObsMW["RequestTracingMiddleware + OTel + Prometheus (/metrics)"]
    end

    subgraph Agents["Multi-Agent Orchestration — InvestigationOrchestrator"]
        Sup["DeterministicSupervisor<br/>(Symptom & Keyword Triage)"]
        Reg["AgentRegistry<br/>(Strict Capability Allowlist)"]

        subgraph Specialists["Diagnostic Specialists (Max 3 Tool Calls Each)"]
            LogA["log_agent"]
            CodeA["code_agent"]
            DBA["database_agent"]
            TraceA["trace_agent"]
        end

        RCA["rca_agent<br/>(Multi-Modal Evidence Synthesis)"]
        Fix["fix_agent<br/>(Unified Diff Proposal Only)"]
    end

    subgraph MCP["Read-Only Diagnostic Layer — FastMCP Server"]
        MCPTools["8 Read-Only Tools:<br/>get_logs | search_code | get_database_health | get_table_stats<br/>get_trace | get_metrics | get_system_info | get_ci_status"]
    end

    subgraph Safety["Safety Sandbox & Human Gate"]
        Sandbox["VerificationService<br/>(tempfile.TemporaryDirectory + compileall + pytest)"]
        Human["ApprovalWorkflow<br/>(Mandatory Human Consent)"]
        GH["GitHubService<br/>(Live GitHub PR or Hermetic Mock PR)"]
    end

    subgraph Infra["Persistence & Monitoring"]
        PG[("PostgreSQL 16<br/>orders & payments")]
        Prom["Prometheus (:9090) & Grafana (:3001)"]
    end

    Cockpit -->|REST JSON| IncAPI
    Cockpit -->|Simulate Traffic| BizAPI
    BizAPI -->|SQLAlchemy 2.0 Async| PG
    ObsMW -->|Scrape /metrics| Prom

    IncAPI --> Sup
    Sup --> Reg --> Specialists
    Specialists -->|Read-Only Queries| MCPTools
    MCPTools -.->|SELECT / Health| PG
    Specialists -->|Evidence Dossier| RCA --> Fix
    Fix --> Sandbox --> Human --> GH
```

### End-to-End Investigation Pipeline (`InvestigationOrchestrator`)

```mermaid
sequenceDiagram
    autonumber
    actor Engineer as Human SRE
    participant UI as Next.js Dashboard
    participant Orch as InvestigationOrchestrator
    participant Sup as DeterministicSupervisor
    participant Spec as Diagnostic Specialists
    participant MCP as FastMCP (Read-Only)
    participant RCA as rca_agent & fix_agent
    participant Sandbox as VerificationService
    participant Gate as ApprovalWorkflow & GitHub

    Engineer->>UI: Trigger Incident & Click Investigate
    UI->>Orch: POST /api/v1/incidents/multi-agent-investigate
    Orch->>Sup: decide_routing(incident)
    Sup-->>Orch: Selected specialists + priority order

    loop For each scheduled specialist (budget <= 3 calls)
        Orch->>Spec: investigate(incident, shared_state)
        Spec->>MCP: Call allowed read-only tool
        MCP-->>Spec: Telemetry / Logs / DB stats / Code match
        Spec-->>Orch: AgentResult + Evidence items
    end

    Orch->>RCA: Synthesize Root Cause -> Generate Unified Diff
    RCA-->>Orch: RootCauseAnalysis + FixProposal

    Orch->>Sandbox: Verify diff in isolated TemporaryDirectory
    Sandbox-->>Orch: VerificationResult (compileall + pytest)
    Orch-->>UI: Full Dossier, Diff & Pending Approval Request

    Engineer->>UI: Review Evidence & Click "Approve"
    UI->>Gate: POST /api/v1/incidents/approval/{id}
    Gate-->>UI: PR Created (GitHub API or Mock PR #42)
```

---

## 3. Database Design (`PostgreSQL 16` + `SQLAlchemy 2.0` + `asyncpg`)

The simulated production backend persists e-commerce transactions in PostgreSQL using asynchronous SQLAlchemy 2.0 declarative models (`backend/app/models/`) and `asyncpg` connection pooling (`backend/app/db/session.py`).

### Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    ORDERS ||--o{ PAYMENTS : "1 order has many payment attempts (ON DELETE CASCADE)"

    ORDERS {
        varchar(36) id PK "ord_xxxxxxxxxxxx"
        varchar(64) customer_id "NOT NULL, INDEXED"
        float amount "NOT NULL"
        varchar(3) currency "Default: USD"
        varchar(32) status "PENDING | PAID | FAILED (INDEXED)"
        text items_json "JSON array of line items"
        text error_message "Nullable failure reason"
        timestamptz created_at "UTC timestamp"
        timestamptz updated_at "UTC auto-updated"
    }

    PAYMENTS {
        varchar(36) id PK "pay_xxxxxxxxxxxx"
        varchar(36) order_id FK "FK -> orders.id (CASCADE), INDEXED"
        float amount "NOT NULL"
        varchar(3) currency "Default: USD"
        varchar(32) status "PENDING | SUCCESS | FAILED (INDEXED)"
        varchar(32) provider "Default: mock_stripe"
        varchar(64) transaction_id "Nullable txn_xxx ID"
        text error_message "Nullable 502/gateway error"
        timestamptz created_at "UTC timestamp"
        timestamptz updated_at "UTC auto-updated"
    }
```

### How the Database Layer Works

| Component | Implementation Details | File |
| :--- | :--- | :--- |
| **Order Table (`orders`)** | Stores customer orders (`ord_...`), serialized items (`items_json`), total `amount`, indexed `customer_id` & `status` (`PENDING`, `PAID`, `FAILED`), and failure `error_message`. | [`backend/app/models/order.py`](backend/app/models/order.py) |
| **Payment Table (`payments`)** | Tracks payment attempts (`pay_...`) linked via `order_id` foreign key with `ON DELETE CASCADE`, `provider` (`mock_stripe`), `transaction_id` (`txn_...`), and `status` (`PENDING`, `SUCCESS`, `FAILED`). | [`backend/app/models/payment.py`](backend/app/models/payment.py) |
| **Async Engine & Pool** | Uses `create_async_engine` with `asyncpg`, `pool_pre_ping=True`, `pool_size=10`, and `max_overflow=20`, yielding request-scoped `AsyncSession` instances with automatic rollback on exceptions. | [`backend/app/db/session.py`](backend/app/db/session.py) |
| **Order-to-Payment Flow** | `OrderService.create_order()` inserts a `PENDING` order, optionally triggers `PaymentService.process_payment()`, and updates the order to `PAID` on success or `FAILED` (storing the exception message) on `502 PaymentGatewayError`. | [`backend/app/services/order_service.py`](backend/app/services/order_service.py) |
| **Read-Only Agent Access** | AI agents **cannot run arbitrary SQL**. `database_agent` can only invoke `get_database_health()` (`SELECT version()`) and `get_table_stats()` (`COUNT(*)` and `GROUP BY status` aggregations) with credentials stripped. | [`backend/app/mcp/tools/db.py`](backend/app/mcp/tools/db.py) |
| **Session Persistence Note** | Transactional `orders` and `payments` live in PostgreSQL; active simulation flags and recent investigation states currently reside in memory (`_ACTIVE_INVESTIGATION_STATES`). | [`backend/app/api/v1/incidents.py`](backend/app/api/v1/incidents.py) |

> Full schema constraints, transaction sequence diagram, and SQL diagnostics details: **[Database Design Guide](docs/08-database-design.md)**.

---

## 4. Visual Platform Showcase

### Full Multi-Agent Investigation Cockpit
Shows supervisor routing, specialist evidence tabs, synthesized Root Cause Analysis (RCA), isolated verification status, and diff review controls.
![Full Investigation Cockpit](docs/assets/dashboard-full-investigation.png)

<details>
<summary><strong>More UI Screenshots (Dashboard Overview, Specialist Dossier, RCA Detail, Mobile View, Theme Settings)</strong></summary>

#### Real-Time Incident Simulation & Overview
![Dashboard Overview](docs/assets/dashboard-overview.png)

#### Specialist Agent Evidence Dossier
![Specialist Dossier](docs/assets/specialist-dossier.png)

#### Root Cause Analysis & Supporting Evidence
![RCA Evidence Detail](docs/assets/rca-evidence-detail.png)

#### Mobile Responsive View & Theme Customization
![Mobile Responsive](docs/assets/mobile-responsive.png)
![Settings & Theme](docs/assets/settings-theme.png)

</details>

---

## 5. Key Engineering & Safety Highlights

- **Strict Read-Only MCP Tool Boundary:** 8 diagnostic tools registered via `FastMCP` (`backend/app/mcp/server.py`). Path traversal (`..`), arbitrary SQL execution, and unapproved shell commands are blocked in Python code (`backend/app/mcp/tools/`).
- **Bounded Execution Budgets:** Every diagnostic specialist (`log_agent`, `code_agent`, `database_agent`, `trace_agent`) is capped at **3 tool calls** (`MAX_*_TOOL_CALLS = 3`), preventing infinite agent loops and runaway token costs.
- **Zero-Mutation Sandbox Verification:** `VerificationService` creates an isolated `tempfile.TemporaryDirectory`, stages target files, applies the unified diff, runs `python -m compileall -q` and allowlisted `pytest` checks (up to `MAX_FIX_VERIFICATION_ATTEMPTS = 2`, 30s timeout), and cleans up automatically.
- **Mandatory Human-in-the-Loop (HITL) Gate:** `ApprovalWorkflow` blocks automated PR creation until an operator explicitly submits `approve` or `reject`. Supports both real GitHub REST API PRs (`GITHUB_TOKEN`) and deterministic mock PRs (`#42`) for offline demos/CI.
- **Full-Stack Observability:** Structured JSON logs with correlation IDs, OpenTelemetry instrumentation for FastAPI & SQLAlchemy (`backend/app/core/telemetry.py`), Prometheus metrics at `/metrics`, and Docker Compose provisioning for Prometheus + Grafana.
- **Built-In Synthetic Evaluation Harness:** `AgentEvaluationEngine` tests routing accuracy, RCA keyword match rate, component matching, fix validity (`proposed` vs `no_code_fix_required`), verification status, and latency across 5 ground-truth scenarios in `backend/app/evaluation/eval_dataset.py` (`auth_failure`, `db_pool_exhaustion`, `downstream_latency`, `memory_leak`, `third_party_outage`).

---

## 6. Technology Stack

| Layer | Technologies | Key Files |
| :--- | :--- | :--- |
| **Frontend** | Next.js `15.2.0`, React `19.0.0`, TypeScript `5.7.3`, Tailwind CSS `3.4.17`, Lucide React | [`frontend/package.json`](frontend/package.json), [`frontend/src/app/page.tsx`](frontend/src/app/page.tsx) |
| **Backend API** | Python `3.11+`, FastAPI `>=0.115.0`, Uvicorn, Pydantic v2 `>=2.7.0` | [`backend/app/main.py`](backend/app/main.py), [`backend/app/api/v1/incidents.py`](backend/app/api/v1/incidents.py) |
| **AI & Agents** | Google GenAI SDK (`google-genai>=2.0.0`, default `gemini-3.5-flash-lite`), `MockLLMProvider`, FastMCP (`mcp>=1.0.0`), custom `InvestigationOrchestrator` | [`backend/app/agent/orchestrator.py`](backend/app/agent/orchestrator.py), [`backend/app/mcp/server.py`](backend/app/mcp/server.py) |
| **Database** | PostgreSQL `16`, SQLAlchemy `2.0+`, `asyncpg>=0.29.0`, `psycopg[binary]` | [`backend/app/db/session.py`](backend/app/db/session.py), [`backend/app/models/`](backend/app/models/) |
| **Observability** | OpenTelemetry SDK (FastAPI & SQLAlchemy instrumentation), Prometheus Client & Instrumentator, Grafana | [`backend/app/core/telemetry.py`](backend/app/core/telemetry.py), [`infrastructure/docker-compose.yml`](infrastructure/docker-compose.yml) |

---

## 7. Complete Technical Documentation (`docs/`)

Every subsystem is documented in beginner-friendly English (with **WHAT / WHY / HOW / PROJECT ROLE / EXAMPLE**) alongside architecture diagrams and an interview prep handbook:

| # | Document | Summary |
| :--- | :--- | :--- |
| **01** | [Project Overview](docs/01-project-overview.md) | Problem statement, Manual vs. AI SRE comparison, scope, elevator pitch |
| **02** | [System Architecture](docs/02-system-architecture.md) | 11 Mermaid diagrams covering end-to-end workflows and state machines |
| **03** | [Technology Stack](docs/03-technology-stack.md) | Verified stack inventory, versions, file mapping, architectural rationale |
| **04** | [Frontend Architecture](docs/04-frontend-architecture.md) | Next.js 15 App Router, responsive sidebar shell, Light/Dark/System theme |
| **05** | [Backend Architecture](docs/05-backend-architecture.md) | FastAPI lifespan, middleware pipeline, DI, request lifecycle |
| **06** | [Multi-Agent System](docs/06-multi-agent-system.md) | Supervisor routing, 6 specialist agents, shared state, tool budgets |
| **07** | [MCP Tools Catalog](docs/07-mcp-tools.md) | FastMCP server & all 8 read-only diagnostic tools with JSON examples |
| **08** | [Database Design](docs/08-database-design.md) | ER diagram, `orders` & `payments` schemas, transaction flow, `asyncpg` pool |
| **09** | [API Documentation](docs/09-api-documentation.md) | REST endpoints, schemas, HTTP status codes, JSON request/response bodies |
| **10** | [Observability](docs/10-observability.md) | Structured JSON logs, Prometheus counters/histograms, OTel spans, Grafana |
| **11** | [Security & Safety](docs/11-security-and-safety.md) | Threat model table, least privilege, path traversal & SQL injection defense |
| **12** | [Fix Generation & Verification](docs/12-fix-generation-and-verification.md) | Unified diff generation, isolated `tempfile` sandbox, `compileall` + `pytest` |
| **13** | [Human Approval & GitHub](docs/13-human-approval-and-github.md) | Approval gatekeeper workflow, live GitHub REST API vs. mock PR mode |
| **14** | [Testing & Evaluation](docs/14-testing-and-evaluation.md) | Test scripts, 5 benchmark scenarios (`eval_dataset.py`), evaluation metrics |
| **15** | [Setup & Deployment](docs/15-setup-and-deployment.md) | Local developer setup, Docker Compose, environment variables reference |
| **16** | [Troubleshooting](docs/16-troubleshooting.md) | Fixes for port collisions, DB pool errors, LLM quotas, CORS, hydration |
| **17** | [Interview Preparation](docs/17-interview-preparation.md) | 25+ Q&As across 5 difficulty levels (English + Hinglish + Code Examples) |
| **18** | [Glossary](docs/18-glossary.md) | 30+ key AI, SRE, and backend terms with English & Hinglish explanations |
| **19** | [Architecture Decision Records](docs/19-architecture-decisions.md) | Formal ADRs explaining FastAPI, Gemini, MCP, custom orchestrator, HITL |
| **20** | [Limitations & Future Work](docs/20-project-limitations-and-future-work.md) | Honest limitations (in-memory state, tempdir sandbox) & Phase 3–6 roadmap |

---

## 8. Quick Start

### 1. Clone & Configure Environment
```bash
git clone https://github.com/Kundan8889/ai-incident-response.git
cd ai-incident-response
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
```

### 2. Start Monitoring Stack (Prometheus & Grafana)
Ensure PostgreSQL 16 is running locally (default URI: `postgresql+asyncpg://postgres@localhost:5432/incident_response_db`), then launch Prometheus and Grafana:
```bash
docker-compose -f infrastructure/docker-compose.yml up -d
```

### 3. Run Backend (`FastAPI`)
```bash
cd backend
python -m venv venv
# Windows: .\venv\Scripts\Activate.ps1 | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python scripts/init_db.py
uvicorn app.main:app --port 8000 --reload
```
API docs: `http://localhost:8000/docs` | Health: `http://localhost:8000/health` | Metrics: `http://localhost:8000/metrics`

### 4. Run Frontend (`Next.js 15`)
```bash
cd ../frontend
npm install
npm run dev
```
Open **`http://localhost:3000`** to access the incident response cockpit.

### 5. Run Verification & Evaluation Scripts
```bash
cd backend
python -m scripts.test_mcp
python -m scripts.evaluate_agents
```
