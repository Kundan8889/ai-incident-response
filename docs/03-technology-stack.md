# Technology Stack: Comprehensive Architecture & Rationale

This document inventories every technology, framework, database, library, and tool utilized within the AI Incident Response Platform, detailing **WHAT** it is, **WHY** it was selected over alternatives, **HOW** it is implemented, and **WHERE** it lives in the codebase.

---

## 1. Complete Technology Inventory

| Category | Technology | Version | Purpose in Platform | Why Chosen Over Alternatives | Key Source File |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Backend Framework** | **FastAPI** | `>=0.115.0` | Core asynchronous REST API framework | Native async/await support, Pydantic v2 validation, automated OpenAPI docs, superior throughput to Flask/Django. | `backend/app/main.py` |
| **ASGI Web Server** | **Uvicorn** | `>=0.30.0` | High-performance ASGI production server | Lightning-fast uvloop/httptools implementation; enterprise standard for async Python microservices. | `backend/app/main.py` |
| **Data Validation** | **Pydantic v2** | `>=2.7.0` | Request/response schemas, state validation | Written in Rust (5x-10x faster than v1), strict type coercion, native JSON schema generation. | `backend/app/schemas/orchestrator.py` |
| **ORM / Database Access** | **SQLAlchemy** | `>=2.0.0` | Asynchronous relational database ORM | Declarative 2.0 style with `Mapped[]`, async session management, connection pooling, cross-engine portability. | `backend/app/db/session.py` |
| **Async Postgres Driver** | **asyncpg** | `>=0.29.0` | High-throughput asynchronous PostgreSQL driver | Direct binary protocol communication with Postgres, significantly faster than psycopg2. | `backend/app/db/session.py` |
| **Sync Postgres Driver** | **psycopg-binary** | `>=3.2.0` | Synchronous DB migrations and fallback checks | Robust cross-platform pre-compiled binaries for admin operations. | `backend/requirements.txt` |
| **LLM Provider (Cloud)** | **Google GenAI SDK** | `>=2.0.0` | Primary intelligence engine (`gemini-3.5-flash-lite` default) | Fast inference, structured tool calling, native JSON/schema workflows, with `MockLLMProvider` fallback. | `backend/app/agent/providers/gemini.py` |
| **Agent Tool Protocol** | **Model Context Protocol** | `>=1.0.0` | Standardized tool calling framework (`FastMCP`) | Industry standard protocol decoupling tool definitions from LLM providers; enforces strict boundary control. | `backend/app/mcp/server.py` |
| **Frontend Framework** | **Next.js** | `15.2.0` | Fullstack web application framework | React Server Components, App Router directory layout, built-in fast refresh, optimized production bundling. | `frontend/package.json` |
| **UI Component Library** | **React** | `19.0.0` | Declarative reactive UI rendering | Latest React primitives, concurrent rendering, seamless hooks support for client state. | `frontend/package.json` |
| **Styling Engine** | **Tailwind CSS** | `3.4.17` | Utility-first responsive CSS styling | Zero runtime overhead, easy theme customization via CSS variables, mobile-first responsive utilities. | `frontend/tailwind.config.js` |
| **Iconography** | **Lucide React** | `^0.475.0` | Modern SVG iconography | Consistent stroke weight, lightweight tree-shakeable icons matching GitHub/Vercel design aesthetics. | `frontend/src/app/page.tsx` |
| **Relational Database** | **PostgreSQL** | `16` | Persistent transaction store (orders, payments) | ACID transactions, foreign key cascades, reliable indexing and query diagnostics. | `backend/app/db/session.py` |
| **Metrics Engine** | **Prometheus** | `>=0.20.0` | Time-series metric collection and scraping | Industry standard for SRE monitoring; scrape pull model via `/metrics` endpoint. | `infrastructure/prometheus.yml` |
| **Telemetry Dashboard** | **Grafana** | `latest` | Visual dashboard for metrics and incident rates | Out-of-the-box Prometheus datasource support, rich time-series graphs and alert previews. | `infrastructure/docker-compose.yml` |
| **Distributed Tracing** | **OpenTelemetry SDK** | `>=1.27.0` | Request tracing and span propagation | Vendor-neutral tracing standard instrumenting FastAPI requests and SQLAlchemy queries. | `backend/app/core/telemetry.py` |
| **Testing Framework** | **Pytest** | `>=8.0.0` | Unit, integration, and agent benchmark tests | Fixture model, parameterized testing, fast async test plugins (`pytest-asyncio`). | `backend/scripts/evaluate_agents.py` |
| **Process Sandboxing** | **tempfile / subprocess** | Built-in | Ephemeral isolated verification sandbox | Standard library security: guarantees isolated test directory with zero workspace pollution. | `backend/app/agent/verification.py` |
| **Container Engine** | **Docker & Compose** | `3.8` | Multi-container local orchestration | Standardized development environments across Windows, Mac, and Linux. | `infrastructure/docker-compose.yml` |

---

## 2. Deep Dive: Architectural Rationale & Interview Defenses

### A. Why FastAPI over Flask or Django?
- **Asynchronous Concurrency**: In an incident response system, agents query logs, database statistics, and LLM APIs concurrently. Flask is fundamentally synchronous (WSGI), requiring threading or Celery workers for async operations. FastAPI is built natively on ASGI (`asyncio`/Starlette), handling concurrent I/O with minimal memory footprint.
- **Pydantic v2 Type Safety**: FastAPI automatically serializes, deserializes, and validates incoming JSON payloads using Pydantic v2 Rust-backed models. This prevents invalid agent parameters before reaching business logic.
- **Automated Documentation**: FastAPI automatically produces interactive OpenAPI (`/docs`) and ReDoc (`/redoc`) documentation from type annotations.

### B. Why Google Gemini 2.5 Flash over OpenAI GPT-4o or Local Ollama?
- **Speed & Latency**: Incident response requires rapid execution. Gemini 2.5 Flash delivers sub-second time-to-first-token (TTFT), completing multi-step agent reasoning in 3-5 seconds.
- **Context Window**: Gemini Flash's 1M+ token context window easily swallows lengthy raw stack traces, multi-hundred line git diffs, and large database query logs without truncation.
- **Native Structured Outputs**: Gemini reliably adheres to Pydantic JSON schemas, eliminating JSON parse errors during critical triage.
- **Deterministic Mock Fallback**: For environments without API keys or during offline CI, our codebase implements `MockLLMProvider`, guaranteeing 100% test pass rates without external network calls.

### C. Why Model Context Protocol (MCP) instead of Direct Function Calls?
- **Decoupled Architecture**: In standard LLM tool calling (e.g. OpenAI function calling), tools are hardcoded into the API client wrapper. If you switch LLMs or frameworks, you must rewrite all tools. MCP standardizes tools over JSON-RPC.
- **Security Boundaries**: MCP tools run as an isolated layer (`app/mcp/server.py`). Specialist agents only receive references to permitted read-only tools, preventing prompt injection attacks from mutating data.

### D. Why a Custom Orchestrator instead of LangChain or CrewAI?
- **Deterministic Control**: Third-party agent frameworks (LangChain, CrewAI, AutoGen) introduce heavy abstractions, hidden prompt wrappers, unpredictable retry loops, and excessive dependency bloat.
- **Zero Runaway Budgets**: Our `InvestigationOrchestrator` explicitly manages agent state transitions, tool call limits (`MAX_CALLS = 3`), and error fallbacks with 100% visibility.
- **Zero Black-Box Failures**: We have complete control over how evidence is accumulated into the shared dossier and how the unified diff is verified in the sandbox.

### E. Why Next.js 15 App Router instead of Plain React (Vite)?
- **Modern Enterprise Standard**: Next.js 15 App Router represents the modern standard for production frontend engineering.
- **Optimized Layouts & Transitions**: Enables robust layout nesting (`layout.tsx`), custom 404 boundaries (`not-found.tsx`), and responsive client components (`app-frame.tsx`) with zero flash of unstyled content (FOUC).
