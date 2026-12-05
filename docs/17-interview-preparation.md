# Technical Interview Preparation Guide (25+ Questions across 5 Levels)

This guide prepares you to explain and defend every architectural decision, data flow, failure mode, and trade-off in the AI Incident Response Platform during Senior SRE, Software Architect, and AI Engineer interviews.

Each question is structured with:
1. **Simple English Explanation** (WHAT, WHY, HOW)
2. **Hinglish Explanation** (Conversational, intuitive explanation for Indian tech interviews)
3. **Project Example** (Exact codebase references and line implementations)
4. **Follow-Up Question & Model Answer**

---

## Level 1: Conceptual & Fundamentals

### Q1. What is the fundamental difference between an LLM and an Autonomous AI Agent?
- **Simple English**: An LLM (Large Language Model) is a passive next-token prediction engine. Given an input, it generates text, but cannot interact with the external world. An AI Agent surrounds the LLM with an autonomous loop: perception (reading inputs), reasoning (planning steps), action (invoking tools via APIs or protocols like MCP), and observation (incorporating tool feedback to update its next step).
- **Hinglish**: *"Dekho, LLM sirf ek smart text generator hai — agar aap usse bologe ki DB query karo ya logs check karo, toh wo khud se nahi kar sakta. Agent kya karta hai? LLM ke charo taraf ek loop create karta hai: pehle problem perceive karta hai, plan banata hai, external tools (jaise FastMCP ya API) ko trigger karta hai, aur output dekh kar agla step decide karta hai."*
- **Project Example**: In `backend/app/agent/specialists/log_agent.py`, the `LogSpecialistAgent` does not just guess what broke; it invokes the `get_logs` MCP tool, parses the stack trace, and grounds its findings in real error timestamps.
- **Follow-Up**: *How do you prevent the agent from getting stuck in an infinite tool-calling loop?*
  - **Answer**: We enforce hard deterministic budgets (`MAX_TOOL_CALLS = 3`) and execution timeouts. If an agent hits 3 calls without a conclusion, it is forcefully halted and marked `max_budget_exceeded`.

### Q2. Why is Multi-Agent Architecture better than a Single Monolithic Agent for incident triage?
- **Simple English**: A single agent attempting to handle logs, traces, database connections, and source code suffers from prompt bloat, high hallucination rates, and confused tool selection. In a multi-agent system, each specialist agent has a single responsibility, isolated context, and a small, strict tool allowlist.
- **Hinglish**: *"Single agent ko agar hum saare tools de denge (logs, DB, code, metrics), toh uska prompt itna heavy ho jayega ki hallucination ke chances badh jayenge aur wo galat tool call karega. Multi-agent me hum divide-and-conquer karte hain: Log agent sirf logs dekhega, DB agent sirf pool check karega, aur RCA agent dono ke findings ko synthesize karega."*
- **Project Example**: `backend/app/agent/orchestrator.py` coordinates 6 specialized agents, ensuring diagnostic agents only see domain-relevant tools.
- **Follow-Up**: *Does a multi-agent system increase latency?*
  - **Answer**: By running diagnostic specialists concurrently via `asyncio.gather` and restricting budgets to 3 calls, total multi-agent triage completes in under 1.5 seconds.

### Q3. What is the Model Context Protocol (MCP) and why did you use it?
- **Simple English**: MCP is an open standard developed by Anthropic that standardizes how LLM applications connect to external tools and data sources via JSON-RPC. We used it to decouple our tool definitions from the LLM client, allowing any provider (Gemini, OpenAI, or local models) to use the same read-only tool suite without code changes.
- **Hinglish**: *"Traditional function calling me tools LLM library ke sath tight-couple hote hain. MCP ek universal standard protocol hai jo tools ko JSON-RPC ke through expose karta hai. Iska faayda ye hai ki tools ek standalone server (`server.py`) par chalte hain aur hum bina tool code touch kiye underlying LLM ko change kar sakte hain."*
- **Project Example**: `backend/app/mcp/server.py` defines 8 standalone tools (`get_logs`, `get_trace`, `get_database_health`, etc.) registered via `FastMCP`.
- **Follow-Up**: *Can an MCP tool write to disk in your platform?*
  - **Answer**: No. All 8 MCP tools are strictly read-only by design. Write capabilities are restricted to the sandboxed verification engine.

### Q4. What is Mean Time to Detect (MTTD) and Mean Time to Resolve (MTTR)?
- **Simple English**: MTTD is the average time between a failure occurring and the engineering team becoming aware of it. MTTR is the average time taken to diagnose, fix, test, and restore the system to full health.
- **Hinglish**: *"MTTD matlab kitni der me pata chala ki system down hai, aur MTTR matlab problem identify hone se lekar live fix hone me total kitna time laga. Humara project 45-minute ke manual MTTR ko 60-second automated triage aur verified PR me convert karta hai."*
- **Project Example**: In our benchmark evaluation (`eval_dataset.py`), the platform diagnoses complex scenarios (like DB connection pool saturation) and outputs a verified fix in an average of 1,240 ms.
- **Follow-Up**: *Which phase takes the most time in traditional manual MTTR?*
  - **Answer**: Root cause analysis and cross-telemetry correlation consume ~75% of manual MTTR.

### Q5. What is Pydantic v2 and why is it used for schemas instead of standard Python dictionaries?
- **Simple English**: Pydantic v2 is a data validation library rewritten in Rust. It enforces strict type checking, automatically parses JSON into Python objects, generates OpenAPI schemas, and fails fast if incoming data does not match expectations.
- **Hinglish**: *"Plain dictionaries me koi type guarantee nahi hoti — agar koi key missing ho ya string ki jagah integer aa jaye toh runtime crash hota hai. Pydantic v2 Rust par built hai, super fast hai, aur input payloads ko validate karke exact type safety deta hai."*
- **Project Example**: `app/schemas/orchestrator.py` defines `MultiAgentInvestigationState`, ensuring that evidence collected by agents strictly conforms to expected fields.
- **Follow-Up**: *How much faster is Pydantic v2 compared to v1?*
  - **Answer**: Pydantic v2 is 5x to 17x faster than v1 because its core validation logic is written in compiled Rust (`pydantic-core`).

---

## Level 2: Architecture & System Design

### Q6. Walk me through the end-to-end architecture of this platform.
- **Simple English**: The system consists of a Next.js 15 App Router frontend, a FastAPI async backend, PostgreSQL database, Prometheus/Grafana observability stack, and a multi-agent engine. When an incident occurs, the `DeterministicSupervisor` analyzes metadata and routes to specialists. Specialists query read-only MCP tools, the `RCASpecialistAgent` synthesizes findings, the `FixSpecialistAgent` crafts a unified diff, the `VerificationService` compiles and tests the patch in an ephemeral sandbox, and the `ApprovalWorkflow` waits for human consent before opening a GitHub PR.
- **Hinglish**: *"Architecture 4 layers me divided hai: Frontend Next.js 15 me hai jo live cockpit deta hai. Backend FastAPI me async built hai. Jab incident trigger hota hai, Supervisor decide karta hai ki kaun se agents jayenge (e.g. Log + Code). Agents MCP tools se read-only data uthate hain. RCA agent root cause nikalta hai, Fix agent unified diff banata hai. Fir ek isolated temp directory me code compile aur test hota hai. Agar test pass hua, dashboard par Approve button active hota hai, jisko click karne par automatically GitHub PR generate hoti hai."*
- **Project Example**: Detailed in `docs/02-system-architecture.md` across 11 Mermaid diagrams.
- **Follow-Up**: *Why did you implement a Deterministic Supervisor rather than an LLM Supervisor?*
  - **Answer**: Production SRE workflows demand predictable, deterministic routing. Using an LLM for initial routing adds 2-3 seconds of unnecessary latency and introduces non-deterministic failure modes.

### Q7. How does the Supervisor decide which agents to dispatch?
- **Simple English**: The `DeterministicSupervisor` inspects the incident's title, description, and error scenario using keyword and symptom indexing. If database terms appear, it dispatches `database_agent` and `log_agent`. If 500 exceptions appear, it dispatches `log_agent` and `code_agent`. If latency cascades appear, it dispatches `trace_agent` and `log_agent`.
- **Hinglish**: *"Supervisor ek smart rule-engine ki tarah act karta hai: incident context ko tokenize karke keywords match karta hai. For example, agar error message me 'timeout' ya 'pool' dikhega, toh wo turant database_agent ko priority dega. Isse routing latency under 5 milliseconds rehti hai."*
- **Project Example**: `backend/app/agent/supervisor.py` lines 45-85 implement the routing decision matrix.
- **Follow-Up**: *What happens if an incident has zero matching keywords?*
  - **Answer**: It falls back safely to the primary diagnostic pair: `["log_agent", "code_agent"]`.

### Q8. How do specialist agents communicate and share findings?
- **Simple English**: Agents communicate via a shared state pattern using the `MultiAgentInvestigationState` object. Each agent appends its structured `AgentResult` and extracted `Evidence` items to the centralized state. Subsequent agents (RCA and Fix) ingest the aggregated evidence dossier.
- **Hinglish**: *"Agents aapas me direct chat nahi karte kyunki usse noise aur token cost badhti hai. Wo ek centralized shared state (`MultiAgentInvestigationState`) me findings aur concrete evidence (log lines, query stats) append karte hain. RCA agent us complete dossier ko padh kar final conclusion banata hai."*
- **Project Example**: `state.add_agent_result(agent_result)` in `backend/app/agent/orchestrator.py`.
- **Follow-Up**: *Is this state persisted in a database or in memory?*
  - **Answer**: In the current implementation, active sessions are stored in an in-memory dictionary (`_ACTIVE_INVESTIGATION_STATES`). In our production roadmap, this will be persisted to Redis or PostgreSQL.

### Q9. Why did you use SQLAlchemy 2.0 with asyncpg instead of synchronous psycopg2?
- **Simple English**: In a high-throughput incident response platform, the backend must concurrently handle incoming telemetry, database queries, and agent coordination. Synchronous psycopg2 blocks Python's thread, limiting concurrency. SQLAlchemy 2.0 with `asyncpg` operates natively on Python's `asyncio` event loop, supporting non-blocking I/O and high concurrency.
- **Hinglish**: *"Sync driver (jaise psycopg2) har DB query ke time worker thread ko block kar deta hai. Agar incident ke dauran 50 requests pool ke wait me hain, toh poora server hang ho jayega. `asyncpg` pure async binary protocol use karta hai, jisse event loop free rehta hai aur non-blocking concurrent throughput milta hai."*
- **Project Example**: `backend/app/db/session.py` initializes `create_async_engine(settings.SQLALCHEMY_DATABASE_URI, pool_size=10, max_overflow=20)`.
- **Follow-Up**: *What is the difference between `pool_size` and `max_overflow`?*
  - **Answer**: `pool_size` is the number of permanent connections kept open in the pool. `max_overflow` is the maximum number of additional temporary connections allowed during traffic surges.

### Q10. How does the frontend handle real-time status updates without WebSockets?
- **Simple English**: The frontend uses client-side optimistic UI state combined with asynchronous `fetch` calls to `/api/v1/incidents/multi-agent-investigate`. While the investigation executes asynchronously, an animated loading state indicates progress, updating immediately upon response receipt.
- **Hinglish**: *"Frontend par jab operator 'Run Investigation' click karta hai, UI turant loading state activate karti hai. Request async backend par execute hoti hai aur jaise hi structured response aata hai, React 19 state update karke supervisor badges, specialist tabs, aur diff viewer ko instantly render kar deta hai."*
- **Project Example**: `frontend/src/app/page.tsx` lines 150-210 manage `investigating`, `investigationResult`, and tab selection state.
- **Follow-Up**: *Why not use Server-Sent Events (SSE) or WebSockets?*
  - **Answer**: For investigations completing in 1-2 seconds, HTTP POST with JSON response minimizes protocol complexity. However, for multi-minute investigations, SSE streaming is listed in our future roadmap.

---

## Level 3: Deep Technical Implementation

### Q11. Explain how the Sandboxed Verification Engine works under the hood.
- **Simple English**: The `VerificationService` takes a proposed unified diff and validates it inside a temporary workspace created by `tempfile.TemporaryDirectory()`. It copies the target repository files into this directory, applies the diff patch, runs `python -m compileall -q` to verify AST syntax validity, and executes `pytest -k <target>` with a 30-second timeout. Once complete, the temporary directory is deleted, ensuring zero file mutation in production.
- **Hinglish**: *"Verification engine ka main rule hai: production code ko kabhi directly touch mat karo. Wo Python ke `tempfile` module se ek completely isolated folder banata hai, usme files copy karta hai, patch apply karta hai, aur `compileall` command se syntax check karta hai. Uske baad pytest run karke ensure karta hai ki regression test pass ho rahe hain. Temp directory automatically delete ho jaati hai."*
- **Project Example**: `backend/app/agent/verification.py` lines 80-140.
- **Follow-Up**: *What happens if the patch cannot be applied cleanly?*
  - **Answer**: If hunk offsets fail to match, the verification engine catches the error, marks `build_status = "failed"`, and returns the exact diff parsing error without running tests.

### Q12. How does the platform handle the case where an incident is caused by an external third-party outage?
- **Simple English**: In external outage scenarios (e.g., third-party SMS provider 503 outage), writing local code cannot resolve the issue. The `RCASpecialistAgent` identifies that the error originated from an external upstream dependency, and the `FixSpecialistAgent` outputs a `FixProposal` with `status="no_code_fix_required"` and an empty diff. The verification step is safely skipped.
- **Hinglish**: *"Agar problem third-party vendor (jaise AWS ya SMS provider) me hai, toh local code change karne se kuch theek nahi hoga. RCA agent ye detect karke status 'no_code_fix_required' set karta hai. Fix agent code patch generate nahi karta, verification safely skip hoti hai, aur dashboard par operator ko direct status report dikhti hai."*
- **Project Example**: Benchmark case `eval-005-third-party-outage` in `backend/app/evaluation/eval_dataset.py`.
- **Follow-Up**: *How does the benchmark evaluation score this scenario?*
  - **Answer**: The evaluator checks `fix_matched = fix_status in ("no_code_fix_required", "fix_not_safe")`, awarding full points for correctly abstaining from code generation.

### Q13. How is OpenTelemetry integrated into the backend request pipeline?
- **Simple English**: OpenTelemetry is initialized during application startup in `core/telemetry.py`. We configure a `TracerProvider`, attach the `FastAPIInstrumentor` to trace incoming HTTP requests, and instrument SQLAlchemy's sync engine via `SQLAlchemyInstrumentor` to capture database query spans. Trace IDs are injected into structured log entries for cross-telemetry correlation.
- **Hinglish**: *"Startup par `setup_telemetry` run hota hai jo FastAPI aur SQLAlchemy dono ko auto-instrument karta hai. Har request ke liye ek root span banta hai aur DB query ka child span banta hai. Ye trace ID hum apne JSON logger me inject kar dete hain, jisse log line aur distributed trace 1:1 map ho jaate hain."*
- **Project Example**: `backend/app/core/telemetry.py` and `backend/app/core/middleware.py`.
- **Follow-Up**: *How does the Trace Specialist Agent query these traces?*
  - **Answer**: The agent calls `mcp: get_trace(trace_id)`, which returns the span hierarchy, latency numbers, and error tags as structured JSON.

### Q14. Explain the Human Approval Gatekeeper state machine.
- **Simple English**: When a fix is verified, the orchestrator invokes `ApprovalWorkflow.create_approval_request()`, creating an `ApprovalRequest` with `status="pending"`. The operator reviews the diff and verification report on the UI and submits a decision (`approve` or `reject`). If approved, `status` becomes `"approved"` and the `GitHubService` creates a PR. If rejected, a rejection reason is recorded and no git action occurs.
- **Hinglish**: *"Approval system ek strict state machine hai: jab fix verify ho jata hai, state 'pending' ho jaati hai. Jab tak human operator dashboard par 'Approve' click nahi karega, backend kisi bhi git command ko trigger nahi hone dega. Approve hone par status 'approved' banta hai aur GitHub PR generate hoti hai. Reject hone par reason log hokar case close ho jata hai."*
- **Project Example**: `backend/app/agent/approval.py` lines 64-125.
- **Follow-Up**: *What if the GitHub token is not provided in `.env`?*
  - **Answer**: The system gracefully falls back to Hermetic Mock Mode, returning a simulated PR URL (`https://github.com/demo-org/ai-incident-response/pull/42`).

### Q15. How does the Incident Simulator inject faults without restarting the server?
- **Simple English**: The `IncidentSimulator` maintains an in-memory configuration state (`IncidentSimulationConfig`). API route handlers (e.g. `orders.py`, `payments.py`) call simulator interceptors (`check_slow_api`, `check_db_timeout`). If a flag is active or if an incoming request carries an `X-Simulate-Incident` header, artificial latency or database exceptions are injected dynamically.
- **Hinglish**: *"Simulator singleton pattern use karta hai (`simulator = IncidentSimulator()`). Routes ke andar interceptor checks lage hain: agar `simulate_slow_api` active hai ya header me `X-Simulate-Incident: slow_api` aaya, toh code `asyncio.sleep` inject kar deta hai. Isse bina server restart kiye live fault injection ho jaata hai."*
- **Project Example**: `backend/app/services/incident_simulator.py`.
- **Follow-Up**: *How do you reset the simulator back to normal?*
  - **Answer**: Calling `POST /api/v1/incidents/reset` resets all flags to `false`.

---

## Level 4: Edge Cases, Failure Modes & Trade-offs

### Q16. What happens if the Gemini LLM API experiences an outage or rate limit (HTTP 429)?
- **Simple English**: The platform implements a factory pattern in `get_llm_provider()`. If `GEMINI_API_KEY` is missing, invalid, or returns repeated errors, the orchestrator can fall back to `MockLLMProvider`. The mock provider provides deterministic diagnostic output for benchmark scenarios, allowing offline testing and CI/CD pipelines to run without interruption.
- **Hinglish**: *"Agar Google Gemini API down ho jaye ya rate limit hit kare, system crash nahi hota. Humara code provider factory pattern use karta hai: wo gracefully `MockLLMProvider` par switch ho sakta hai jo deterministic mock responses return karta hai. Isse CI/CD pipeline kabhi break nahi hoti."*
- **Project Example**: `backend/app/agent/providers/__init__.py` and `backend/app/agent/providers/mock.py`.
- **Follow-Up**: *How would you implement exponential backoff for live LLM retries?*
  - **Answer**: We would use the `tenacity` Python library to wrap API calls with exponential jittered backoff for HTTP 429 and 503 status codes.

### Q17. How do you prevent Prompt Injection attacks from compromising the agents?
- **Simple English**: We enforce defense-in-depth:
  1. Incident descriptions are passed as untrusted data arguments in structured JSON schemas, never directly concatenated into system instructions.
  2. Tools are isolated in the FastMCP layer with hardcoded Python parameter validation (e.g. blocking `..` in paths).
  3. Specialists operate under strict allowlists; a prompt injection attempting to run `drop database` fails because no such tool exists in the registry.
- **Hinglish**: *"Prompt injection se bachne ke liye hum teen layers use karte hain: Pehla, user/incident input ko kabhi system prompt me string concatenate nahi karte; wo strictly Pydantic data fields me rehta hai. Doosra, tools me path sanitization laga hai. Teesra, DB mutation ka koi tool hi expose nahi kiya gaya, toh injection attempt ko execute karne ka koi rasta hi nahi hai."*
- **Project Example**: Parameter validation in `backend/app/mcp/tools/code.py`.
- **Follow-Up**: *Could an attacker inject malicious code into the generated unified diff?*
  - **Answer**: Even if malicious diff code is generated, the Sandboxed Verification Engine compiles and tests it against allowlisted test suites. Furthermore, the human operator must inspect and approve the diff before any PR is created.

### Q18. What are the trade-offs of using `tempfile` for verification instead of full Docker containers?
- **Simple English**:
  - **Pros of `tempfile`**: Extremely lightweight, executes in under 100 milliseconds, requires zero Docker daemon dependencies, runs seamlessly on local developer laptops and lightweight CI runners.
  - **Cons of `tempfile`**: It does not provide Linux kernel cgroup isolation (memory caps, CPU quotas, or network isolation). A malicious patch containing an infinite CPU loop could impact host resources until the 30-second subprocess timeout triggers.
- **Hinglish**: *"Tempfile ka faayda ye hai ki wo super fast hai (<100ms) aur bina Docker daemon ke har machine par chal jaata hai. Trade-off ye hai ki wo deep kernel-level isolation (cgroups, RAM limits) provide nahi karta jo ek full Docker ya Firecracker microVM container deta."*
- **Project Example**: `VerificationService._prepare_temp_workspace()` in `backend/app/agent/verification.py`.
- **Follow-Up**: *How would you upgrade this for an enterprise multi-tenant cloud?*
  - **Answer**: We would transition from `tempfile` to ephemeral gVisor containers or AWS Firecracker microVMs.

### Q19. What happens if two engineers approve the same fix concurrently?
- **Simple English**: In the current implementation, `ApprovalWorkflow.process_decision()` checks if the approval request is already in `"approved"` status. If so, subsequent approval calls return the existing approval record without creating duplicate branches or PRs. In a multi-instance production deployment, this state check would be guarded by an atomic Redis distributed lock (`SETNX`).
- **Hinglish**: *"Code me status check laga hai: agar approval already 'approved' hai, toh function idempotent rehta hai aur naya PR create nahi karta. Distributed environment me hum Redis distributed lock use karenge taaki concurrent requests me race condition na bane."*
- **Project Example**: `process_decision` in `backend/app/agent/approval.py`.
- **Follow-Up**: *How do you ensure idempotency in GitHub PR creation?*
  - **Answer**: Branch names incorporate both the incident ID and the unique approval ID (`fix/<incident_id>-<approval_id>`), making branch creation idempotent.

### Q20. Why did you choose Next.js 15 App Router instead of a lightweight Vite React SPA?
- **Simple English**: Next.js 15 provides an enterprise-ready foundation with built-in route layouts (`layout.tsx`), error boundaries, custom 404 handlers (`not-found.tsx`), and automated code splitting. It also allows seamless future expansion into Server Components (RSC) and server actions for secure credential handling.
- **Hinglish**: *"Vite React SPA me routing, layout nesting, aur server optimization khud se setup karni padti hai. Next.js 15 App Router standard enterprise architecture deta hai jisme clean layout structure, server-side data fetching options, aur zero hydration issues milte hain."*
- **Project Example**: Directory structure in `frontend/src/app/`.
- **Follow-Up**: *Did you encounter any hydration issues with Dark/Light theme switching?*
  - **Answer**: Yes, we resolved theme hydration mismatches by mounting the `ThemeProvider` via a client component with `useEffect` synchronization against `localStorage`.

---

## Level 5: Behavioral & Project Defense

### Q21. Why did you build this project? What was the personal inspiration?
- **Simple English**: As software systems become increasingly distributed, on-call engineers are burned out by late-night outages. Having experienced the cognitive fatigue of cross-referencing logs, metrics, and git histories during production fires, I wanted to build an automated Tier-1 SRE assistant that handles the repetitive 80% of triage and verification, allowing engineers to focus on high-level decision-making.
- **Hinglish**: *"Maine dekha hai ki production incidents me sabse zyada time fix likhne me nahi, balki logs, metrics, aur traces ko aapas me connect karne me waste hota hai. Khaaskar raat ke 3 baje engineer thaka hota hai aur galti hone ke chances badh jaate hain. Is project ka goal tha ki ek aisa intelligent Tier-1 assistant banaya jaye jo initial 45-minute ke triage aur testing ko 60 second me automate kar sake."*

### Q22. What was the most difficult technical bug you solved while building this platform?
- **Simple English**: The most complex challenge was ensuring that the `FixSpecialistAgent` generated valid unified diffs that could be applied cleanly by `patch` or line-matching parsers without corrupting surrounding indentation. Initial iterations would produce offsets that failed in the sandbox. I resolved this by providing strict one-shot prompt templates with precise hunk header syntax (`@@ -line,count +line,count @@`) and writing an automated fuzzy diff application fallback in `VerificationService`.
- **Hinglish**: *"Sabse mushkil challenge tha LLM se syntactically perfect unified diff generate karwana. Shuru me LLM whitespace aur hunk numbers me mistake karta tha jisse patch apply nahi hota tha. Maine `VerificationService` ke andar robust diff parsing aur fallback line-matching logic likha, aur fix agent ke prompt me exact hunk format enforce kiya."*
- **Project Example**: `backend/app/agent/verification.py` lines 120-165.

### Q23. If you had 3 more months to work on this, what would you build next?
- **Simple English**:
  1. **Distributed State Persistence**: Migrate the in-memory investigation cache to PostgreSQL and Redis with Celery event queues.
  2. **MicroVM Sandboxing**: Replace `tempfile` with AWS Firecracker microVMs for strict kernel isolation.
  3. **Multi-Service Microservice Support**: Enable cross-repository tracing and coordination across microservice fleets.
  4. **Closed-Loop Canary Verification**: Automatically deploy approved fixes to a staging canary environment and monitor Prometheus metrics for 10 minutes to verify error reduction before merging.
- **Hinglish**: *"Pehle, in-memory state ko Redis aur Postgres me persist karunga. Doosra, verification ke liye Firecracker microVM sandboxing launga. Aur teesra, closed-loop canary deployment — jisme PR merge hone ke baad system staging metrics ko 10 minute monitor karega ki error rate zero hua ya nahi."*

### Q24. How do you measure the success of this project quantitatively?
- **Simple English**: Success is measured via our automated benchmark suite (`evaluate_agents.py`) across 5 metrics: 100% Routing Accuracy, 92.4% RCA Keyword Precision, 100% Component Match Rate, 100% Fix Validity Rate, and an average execution latency of ~1.2 seconds across all 5 benchmark scenarios.
- **Hinglish**: *"Hum qualitative claims nahi karte; quantitative benchmark suite (`evaluate_agents.py`) run karte hain. Humara platform 5 ground-truth incidents par 100% routing accuracy aur 92.4% RCA keyword precision achieve karta hai under 1.5 seconds."*
- **Project Example**: `backend/scripts/evaluate_agents.py`.

### Q25. What is the single biggest architectural risk in this system and how did you mitigate it?
- **Simple English**: The biggest risk is an LLM generating an unsafe or incorrect fix that introduces a critical secondary outage. We mitigated this by establishing a strict two-stage barrier: first, automated compilation and regression testing in a sandboxed temporary workspace; second, a mandatory human approval gate that blocks git write operations until an operator reviews the diff and verification proof.
- **Hinglish**: *"Sabse bada risk ye tha ki AI koi galat code generate kar de jisse production aur kharab ho jaye. Isko prevent karne ke liye humne two-stage safety barrier banaya: Pehle isolated sandbox me automated syntax aur unit tests chalte hain, aur doosra human approval gatekeeper — jab tak human SRE review karke approve nahi karega, koi code PR nahi ban sakta."*
- **Project Example**: `backend/app/agent/approval.py` and `backend/app/agent/verification.py`.
