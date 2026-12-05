# Engineering Glossary & Terminology (30+ Terms)

A comprehensive dictionary explaining the key technical terms used across this project, featuring **Simple English definitions**, **Hinglish analogies**, and **Codebase usage examples**.

---

### 1. Large Language Model (LLM)
- **English**: A deep learning model trained on massive text corpora capable of understanding and generating human-like language and code.
- **Hinglish**: *"Ek bahut bada AI model jo language aur code predict karne me expert hota hai."*
- **Codebase**: `GoogleGenAI` in `backend/app/agent/providers/gemini.py`.

### 2. AI Agent
- **English**: An autonomous software entity that uses an LLM for reasoning, maintains an internal state, and invokes external tools to accomplish goals.
- **Hinglish**: *"Ek autonomous AI program jo sirf bolta nahi hai, balki tools use karke actual kaam perform karta hai."*
- **Codebase**: `BaseInvestigationAgent` in `backend/app/agent/specialists/base.py`.

### 3. Multi-Agent System (MAS)
- **English**: An architecture where multiple specialized agents collaborate, each handling a discrete sub-domain.
- **Hinglish**: *"Ek aisi team jisme alag-alag specialist agents (jaise Log expert, DB expert) milkar ek problem solve karte hain."*
- **Codebase**: `InvestigationOrchestrator` in `backend/app/agent/orchestrator.py`.

### 4. Supervisor Pattern
- **English**: An architectural pattern where a master coordinator agent evaluates incoming tasks and delegates them to specialized worker agents.
- **Hinglish**: *"Team lead pattern — jaha ek supervisor decide karta hai ki kaun sa specialist kaam karega."*
- **Codebase**: `DeterministicSupervisor` in `backend/app/agent/supervisor.py`.

### 5. Model Context Protocol (MCP)
- **English**: An open standard developed by Anthropic connecting AI agents to external tools and data sources via JSON-RPC.
- **Hinglish**: *"Ek standard protocol jo AI agents ko safe external tools connect karne ki suvidha deta hai."*
- **Codebase**: `backend/app/mcp/server.py`.

### 6. Tool Calling / Function Calling
- **English**: The mechanism allowing an LLM to request execution of specific software functions with structured JSON arguments.
- **Hinglish**: *"LLM ka code ko batana ki kaun sa function kaun se arguments ke sath run karna hai."*
- **Codebase**: `backend/app/agent/tools.py`.

### 7. Grounding
- **English**: The practice of anchoring LLM outputs in verified real-world evidence (logs, query results, code lines) to prevent hallucinations.
- **Hinglish**: *"AI ke jawab ko hawa me nahi, balki real logs aur code evidence ke sath jodna."*
- **Codebase**: `evidence_collected` in `MultiAgentInvestigationState`.

### 8. Hallucination
- **English**: A phenomenon where an LLM generates plausible-sounding but factually incorrect or fabricated statements.
- **Hinglish**: *"Jab AI confidence ke sath jhoothi ya fabricated baatein bolne lagta hai."*
- **Codebase**: Mitigated via read-only tools and bounded budgets.

### 9. Unified Diff
- **English**: A standardized file comparison format displaying line-by-line additions (`+`) and deletions (`-`) with hunk headers (`@@`).
- **Hinglish**: *"Git diff format jo dikhata hai ki file me kaun si line delete hui aur kaun si add hui."*
- **Codebase**: `FixProposal.unified_diff` in `backend/app/schemas/orchestrator.py`.

### 10. Sandboxing
- **English**: Isolating code execution within an ephemeral, restricted environment to prevent unintended side effects on the host system.
- **Hinglish**: *"Code ko ek alag temporary surakshit dabbe me run karna taaki main system ko koi nuksan na pahuche."*
- **Codebase**: `tempfile.TemporaryDirectory` in `backend/app/agent/verification.py`.

### 11. Human-in-the-Loop (HITL)
- **English**: A governance design where autonomous systems must obtain explicit human confirmation before executing high-risk write actions.
- **Hinglish**: *"Aisi policy jaha critical changes tabhi honge jab koi insaan usse review karke approve kare."*
- **Codebase**: `ApprovalWorkflow` in `backend/app/agent/approval.py`.

### 12. Root Cause Analysis (RCA)
- **English**: The structured engineering process of identifying the fundamental flaw that triggered an operational failure.
- **Hinglish**: *"Ye pata lagana ki asal me problem ki jad kya thi."*
- **Codebase**: `RCASpecialistAgent` in `backend/app/agent/specialists/rca_agent.py`.

### 13. Mean Time to Detect (MTTD)
- **English**: Average time from the moment an incident starts until it is identified by monitoring systems.
- **Hinglish**: *"Kharabi aane se lekar alert bajne tak ka average time."*

### 14. Mean Time to Resolve (MTTR)
- **English**: Average duration required to diagnose, repair, and verify an operational outage.
- **Hinglish**: *"Incident pata chalne se lekar live fix deploy hone tak ka total time."*

### 15. OpenTelemetry (OTel)
- **English**: A vendor-neutral open-source observability framework for creating and collecting distributed telemetry (traces, metrics, logs).
- **Hinglish**: *"Ek universal standard jo microservices me requests ki journey track karta hai."*
- **Codebase**: `setup_telemetry` in `backend/app/core/telemetry.py`.

### 16. Trace & Span
- **English**: A trace represents the end-to-end journey of a request; a span represents a single timed operation within that trace.
- **Hinglish**: *"Trace poora safar hai, aur span us safar ka ek chhota sa padav (jaise DB query ya HTTP call)."*
- **Codebase**: `get_trace` in `backend/app/mcp/tools/trace.py`.

### 17. Prometheus
- **English**: An open-source time-series monitoring system that collects numeric metrics via HTTP scraping.
- **Hinglish**: *"Ek database jo system ke numbers (QPS, error count, CPU) ko time ke hisab se save karta hai."*
- **Codebase**: `/metrics` endpoint in `backend/app/main.py`.

### 18. Grafana
- **English**: An open-source visualization and analytics software for querying time-series metrics.
- **Hinglish**: *"Ek sundar dashboard jo Prometheus ke metrics ko real-time charts me dikhata hai."*
- **Codebase**: `infrastructure/docker-compose.yml`.

### 19. Connection Pooling
- **English**: Maintaining a cache of active database connections to reuse across requests rather than opening a new socket connection each time.
- **Hinglish**: *"Pehle se open rakhe gaye DB connections ka pool, taaki har baar naya connection kholne ka time bache."*
- **Codebase**: `DATABASE_POOL_SIZE = 10` in `backend/app/core/config.py`.

### 20. asyncpg
- **English**: A fast, asynchronous PostgreSQL database client library for Python asyncio.
- **Hinglish**: *"Python ka sabse tezz async Postgres driver jo binary format me direct baat karta hai."*
- **Codebase**: `backend/app/db/session.py`.

### 21. Pydantic v2
- **English**: A high-performance data validation and serialization library for Python with a Rust core.
- **Hinglish**: *"Rust me likha gaya Python validator jo incoming JSON data ko strict types ke sath check karta hai."*
- **Codebase**: `backend/app/schemas/`.

### 22. Next.js App Router
- **English**: A modern React architecture featuring file-based routing, nested layouts, and Server Components.
- **Hinglish**: *"Next.js ka naya system jisme folder structure se direct web routes bante hain."*
- **Codebase**: `frontend/src/app/`.

### 23. Tailwind CSS
- **English**: A utility-first CSS framework for rapidly building custom user interfaces directly in markup.
- **Hinglish**: *"CSS classes ka aisa set jisse bina alag CSS file likhe direct design ban jati hai."*
- **Codebase**: `frontend/tailwind.config.js`.

### 24. Cross-Origin Resource Sharing (CORS)
- **English**: A browser security protocol governing whether a web page at one domain can request resources from a different domain.
- **Hinglish**: *"Browser ka security rule jo frontend (port 3000) ko backend (port 8000) se baat karne ki permission deta hai."*
- **Codebase**: `CORSMiddleware` in `backend/app/main.py`.

### 25. Rate Limiting
- **English**: Restricting the number of requests a client can submit to an API within a defined window.
- **Hinglish**: *"Ek time limit lagana taaki koi system par lakho requests bhej kar server crash na kare."*

### 26. Continuous Integration (CI)
- **English**: The automated practice of building, testing, and verifying code changes on every commit.
- **Hinglish**: *"Code commit hone par automatically tests chalana aur check karna ki kuch toota toh nahi."*
- **Codebase**: `.github/workflows/ci.yml`.

### 27. Synthetic Benchmark
- **English**: A controlled, deterministic test suite designed to evaluate system performance against standardized ground-truth criteria.
- **Hinglish**: *"Ek standard test paper jisse AI agents ki accuracy aur speed ko number diye jaate hain."*
- **Codebase**: `backend/app/evaluation/eval_dataset.py`.

### 28. Deterministic Routing
- **English**: Routing decisions based on reproducible, rule-based algorithms rather than non-deterministic random outputs.
- **Hinglish**: *"Aisa decision system jisme same input par hamesha exact same output aayega."*
- **Codebase**: `DeterministicSupervisor` in `backend/app/agent/supervisor.py`.

### 29. LLMOps
- **English**: The operational practices and evaluation pipelines used to deploy, monitor, and maintain LLM applications in production.
- **Hinglish**: *"Machine learning models ko production me manage, monitor aur evaluate karne ka process."*
- **Codebase**: `backend/app/evaluation/`.

### 30. Least Privilege
- **English**: The security principle that every module or user must have access only to the minimal resources needed for its function.
- **Hinglish**: *"Jisko jitne haq ki zaroorat hai, usse sirf utna hi access do — na kam, na zyada."*
- **Codebase**: Read-only MCP tool catalog in `backend/app/mcp/tools/`.
