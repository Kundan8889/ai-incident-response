# Backend Architecture & API Request Lifecycle

The backend is built with **Python 3.11+** and **FastAPI**, engineered following clean architectural principles: clear separation of concerns, dependency injection, asynchronous I/O, and rigorous boundary validation.

---

## 1. Directory Structure

```
backend/
├── app/
│   ├── main.py                  # FastAPI application entrypoint, lifespan, CORS, middleware
│   ├── api/
│   │   └── v1/
│   │       ├── incidents.py     # Simulation control, investigation, approval endpoints
│   │       ├── orders.py        # E-commerce order creation and query endpoints
│   │       └── payments.py      # Payment processing and webhook simulation
│   ├── agent/                   # Multi-agent orchestration framework
│   │   ├── orchestrator.py      # InvestigationOrchestrator pipeline coordinator
│   │   ├── supervisor.py        # DeterministicSupervisor & MockSupervisor
│   │   ├── registry.py          # AgentRegistry for dynamic specialist discovery
│   │   ├── verification.py      # Isolated sandbox verification engine
│   │   ├── approval.py          # Human-in-the-loop approval workflow manager
│   │   ├── providers/           # LLM Providers (GeminiProvider, MockLLMProvider)
│   │   └── specialists/         # Domain agents (Log, Code, DB, Trace, RCA, Fix)
│   ├── mcp/                     # Model Context Protocol server and tool implementations
│   │   ├── server.py            # FastMCP server registration
│   │   └── tools/               # 8 diagnostic tools (logs, metrics, db, trace, code, etc.)
│   ├── core/                    # Cross-cutting concerns
│   │   ├── config.py            # Pydantic BaseSettings environment configuration
│   │   ├── logging.py           # Structured JSON logging with trace context
│   │   ├── middleware.py        # Request tracing and Prometheus metrics middleware
│   │   └── telemetry.py         # OpenTelemetry TracerProvider initialization
│   ├── db/                      # Database infrastructure
│   │   ├── base.py              # DeclarativeBase SQLAlchemy metadata
│   │   └── session.py           # AsyncEngine and async_sessionmaker setup
│   ├── models/                  # SQLAlchemy ORM models (Order, Payment)
│   ├── schemas/                 # Pydantic validation schemas
│   └── services/                # Business logic (OrderService, IncidentSimulator, GitHubService)
├── scripts/                     # Test runners, evaluators, and benchmark execution scripts
├── requirements.txt             # Python dependencies
└── Dockerfile                   # Production container definition
```

---

## 2. Application Lifespan & Startup Sequence (`main.py`)

FastAPI uses modern `asynccontextmanager` lifespans to guarantee that external resources are initialized and gracefully closed:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # 1. Startup: Verify database connectivity and create tables
    logger.info("Initializing database connection and tables...")
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    logger.info("Database schema verified.")
    
    yield  # Application serves incoming requests
    
    # 2. Shutdown: Dispose connection pools
    logger.info("Closing database engine connections...")
    await engine.dispose()
    logger.info("Shutdown complete.")
```

During startup:
1. OpenTelemetry instrumentation hooks into FastAPI and the SQLAlchemy engine.
2. Prometheus `Instrumentator` registers default HTTP latency histograms and counters.
3. Database tables (`orders`, `payments`) are verified or created synchronously via `Base.metadata.create_all`.

---

## 3. Middleware Stack

Incoming HTTP requests pass through three layers of middleware before reaching API route handlers:

1. **`RequestTracingMiddleware` (`app/core/middleware.py`)**:
   - Extracts or generates a unique `X-Request-ID`.
   - Injects correlation IDs into log records and OpenTelemetry spans.
   - Measures exact request duration and records Prometheus HTTP metrics.
2. **`CORSMiddleware`**:
   - Governs allowed origins (`http://localhost:3000`, `http://127.0.0.1:3000`), headers, and credentials for secure frontend communication.
3. **`Prometheus Instrumentator`**:
   - Exposes request metrics at `/metrics` for automated scraping.

---

## 4. Complete Request Lifecycle Walkthrough

To understand how the backend processes requests, let us trace a call to `POST /api/v1/incidents/multi-agent-investigate`:

```mermaid
sequenceDiagram
    autonumber
    participant Client as Frontend / HTTP Client
    participant MW as RequestTracingMiddleware
    participant Router as Incidents Router (incidents.py)
    participant Orch as InvestigationOrchestrator
    participant Sup as DeterministicSupervisor
    participant Reg as AgentRegistry
    participant Spec as Specialist Agents
    participant Verif as VerificationService
    participant Appr as ApprovalWorkflow

    Client->>MW: POST /api/v1/incidents/multi-agent-investigate
    MW->>MW: Generate X-Request-ID & Start Timer
    MW->>Router: Forward Request with Validated Pydantic Schema
    Router->>Orch: orchestrate(incident, auto_rca=True, auto_fix=True)
    
    Orch->>Sup: decide_routing(incident)
    Sup-->>Orch: SupervisorDecision(selected_agents=['log_agent', 'code_agent'])
    
    Orch->>Reg: Lookup specialist agent instances
    Reg-->>Orch: [LogSpecialistAgent, CodeSpecialistAgent]
    
    par Run Log Specialist
        Orch->>Spec: LogSpecialistAgent.investigate()
        Spec-->>Orch: AgentResult(findings, evidence)
    and Run Code Specialist
        Orch->>Spec: CodeSpecialistAgent.investigate()
        Spec-->>Orch: AgentResult(findings, evidence)
    end

    Orch->>Spec: RCASpecialistAgent.investigate()
    Spec-->>Orch: RootCauseAnalysis
    
    Orch->>Spec: FixSpecialistAgent.investigate()
    Spec-->>Orch: FixProposal (Unified Diff)
    
    Orch->>Verif: verify_fix(diff, target_files)
    Verif-->>Orch: VerificationResult(build='passed', tests=1)
    
    Orch->>Appr: create_approval_request()
    Appr-->>Orch: ApprovalRequest(status='pending')
    
    Orch-->>Router: MultiAgentInvestigationState
    Router-->>MW: MultiAgentInvestigationResponse JSON
    MW->>MW: Record Duration Histogram & Status Code
    MW-->>Client: 200 OK Response
```

---

## 5. Dependency Injection Architecture

The backend adheres strictly to FastAPI's dependency injection (`Depends`) paradigm:
- **Database Sessions**: `get_db` yields an isolated `AsyncSession` per request and guarantees session closure or rollback on exception.
- **Service Decoupling**: Business services (`OrderService`, `PaymentService`, `GitHubService`) are decoupled from controllers, enabling rapid unit testing with mock dependencies.
