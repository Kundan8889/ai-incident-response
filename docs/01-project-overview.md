# Project Overview: AI Incident Response & Autonomous Debugging Platform

> **Production is on fire at 3:00 AM.** PagerDuty is sounding alarms. An e-commerce API is returning `500 Internal Server Error` on checkout transactions. Customers are failing to pay, carts are abandoned, and revenue is leaking every second.

An on-call engineer wakes up groggy, opens their laptop, navigates between 5 distinct SaaS tabs (Datadog logs, Sentry exceptions, Grafana Prometheus metrics, AWS CloudWatch dashboards, and GitHub repositories), and spends 45 minutes manually piecing together what happened. Was it a database pool saturation? A null pointer exception in a recent PR? Or an upstream payment gateway outage?

The **AI Incident Response & Autonomous Debugging Platform** was conceived and built to eliminate this chaos. It is an enterprise-grade autonomous engineering assistant that acts as a Tier-1 SRE (Site Reliability Engineer). When an alert fires, the platform automatically dispatches specialized AI agents to inspect logs, traces, database connections, and source code, synthesizes a provable Root Cause Analysis (RCA), generates a verified code fix in a sandboxed environment, and presents a human operator with a one-click pull request.

---

## 1. Problem Statement: The Reality of Production Outages

In modern distributed microservice architectures, diagnosing outages is hard because of three compounding factors:

1. **Context Fragmentation**: Diagnostics are scattered across disparate observability tools (logs in Elasticsearch, metrics in Prometheus, traces in Jaeger, code in GitHub). Engineers lose critical time cross-referencing timestamps.
2. **Cognitive Fatigue & Human Error**: High-severity incidents frequently occur outside standard working hours. Fatigue leads to flawed hypotheses, wrong diagnostic commands, or hasty hotfixes that cause secondary outages.
3. **High Mean Time to Detect (MTTD) and Mean Time to Resolve (MTTR)**: Research indicates that 70% to 80% of incident resolution time is spent diagnosing *why* a failure happened rather than writing the actual fix.

---

## 2. Comparison: Manual vs. AI-Assisted Incident Response

| Phase | Manual Incident Response (Traditional SRE) | AI Incident Response Platform (This Project) |
| :--- | :--- | :--- |
| **Detection** | PagerDuty alert triggers human wakeup (5-10 min delay). | Alert received instantaneously via webhook or API trigger (sub-second). |
| **Triage & Routing** | Human decides who to page (DevOps, DB Admin, Backend). | Deterministic Supervisor maps incident symptoms to specialist agents. |
| **Telemetry Inspection** | Engineer manually queries logs, Grafana, and DB pools in separate tabs. | Log, Trace, DB, and Code agents inspect telemetry concurrently via read-only MCP tools. |
| **Root Cause Analysis** | Human reads stack traces, hypothesizes cause, checks recent Git commits. | Dedicated RCA Agent synthesizes multi-modal evidence into a structured diagnosis. |
| **Fix Generation** | Human manually clones repo, checks out branch, and edits files. | Fix Specialist produces a minimal unified diff patch addressing root cause. |
| **Verification** | Human runs tests locally or pushes directly to staging/production. | Isolated ephemeral sandbox (`tempfile.mkdtemp`) compiles code and runs test suite. |
| **Deployment Gate** | Often bypassed in emergencies ("hotfix pushed directly to main"). | Strict Human-in-the-Loop approval gate; PR opened only upon explicit operator consent. |
| **Total MTTR** | **45 - 90 minutes** | **30 - 90 seconds** |

---

## 3. System Objectives & Core Value Proposition

The platform achieves four core engineering objectives:

1. **Reduce MTTR by 80%+**: Autonomous triage, cross-telemetry correlation, and root-cause synthesis complete in under 60 seconds.
2. **Enforce Absolute System Safety**:
   - **Read-Only Telemetry**: Specialist diagnostic agents are constrained to read-only Model Context Protocol (MCP) tools.
   - **Zero-Mutation Verification**: Fixes are compiled and tested in temporary isolated directories (`tempfile.mkdtemp`), leaving the production working tree untouched.
   - **Human-in-the-Loop Gating**: The system cannot merge code or deploy without explicit human approval.
3. **Eliminate LLM Hallucinations**:
   - Specialists must cite concrete evidence (exact log lines, span IDs, SQL query metrics, file paths) in their findings.
   - If evidence is missing, the system explicitly reports low confidence rather than fabricating facts.
4. **Deliver Deterministic Reliability**:
   - Agent tool call budgets are strictly bounded (maximum 3 calls per specialist).
   - Execution timeouts and allowlisted bash/python commands prevent runaway agent loops.

---

## 4. Key Capabilities & High-Level Features

- **Realistic Incident Simulator**:
  - Dynamically injects real-world failures into an e-commerce order/payment backend:
    - `db_timeout`: Database connection timeouts and pool starvation.
    - `payment_failure`: Downstream payment gateway 502/504 errors.
    - `slow_api`: Cascading latency bottlenecks across API routes.
    - `background_failure`: Async background task failures.
- **Hierarchical Multi-Agent Architecture**:
  - **Supervisor Agent**: Deterministically routes incidents to domain specialists based on error signatures and metadata.
  - **Log Specialist Agent**: Filters and correlates application error logs, stack traces, and exception frames.
  - **Code Specialist Agent**: Searches codebase files and AST structures for offending functions and error lines.
  - **Database Specialist Agent**: Inspects database pool saturation, active connection counts, and table row statistics.
  - **Trace Specialist Agent**: Follows OpenTelemetry trace spans to pinpoint latency spikes and failed downstream hops.
  - **RCA Specialist Agent**: Synthesizes cross-agent evidence dossier into a formal root cause explanation.
  - **Fix Specialist Agent**: Crafts a minimal, PEP-8 compliant unified diff patch.
- **Model Context Protocol (MCP) Integration**:
  - Standardized, decoupled tool interface exposing 8 diagnostic tools (`get_logs`, `get_metrics`, `get_trace`, `get_database_health`, `get_table_stats`, `search_code`, `get_system_info`, `get_ci_status`).
- **Sandboxed Verification Engine**:
  - Automatically spins up an isolated temporary workspace, applies the proposed diff, verifies Python syntax compilation (`compileall`), and executes targeted unit tests (`pytest`).
- **Human-in-the-Loop Approval Workflow**:
  - Modern web dashboard presenting the incident dossier, evidence timeline, syntax-highlighted diff preview, and verification results.
  - Operators can click **Approve** (triggers automated GitHub PR creation with full markdown audit trail) or **Reject** (with mandatory feedback).
- **Automated Synthetic Benchmark Evaluation**:
  - Built-in evaluation harness testing agents against 5 ground-truth benchmark scenarios across 5 quantitative metrics (routing accuracy, RCA keyword precision, component matching, fix validity, execution latency).

---

## 5. Scope Boundaries: What This System Does vs. Does Not Do

### What This System DOES:
- Triages incidents on an e-commerce API application (FastAPI + SQLAlchemy + PostgreSQL).
- Interrogates logs, traces, database stats, and code via read-only tools.
- Generates targeted, single-module code patches for deterministic software bugs (null pointers, unhandled exceptions, missing timeouts, improper pool configs).
- Runs automated syntax checks and unit tests in temporary workspaces.
- Opens descriptive Pull Requests on GitHub for human review.

### What This System DOES NOT Do:
- **No Direct Production Mutation**: The platform never commits directly to `main` or triggers unreviewed production deployments.
- **No Unbounded Tool Loops**: Agents cannot make infinite API requests or run arbitrary shell commands; tool calls are hard-capped at 3 per specialist.
- **No Cross-Repo Refactors**: Complex multi-service architectural refactorings spanning multiple git repositories are out of scope.
- **No Autonomous Destruction**: No write or delete tools exist in the MCP server for production databases or infrastructure.

---

## 6. Current Technical Limitations (Honest Engineering Assessment)

1. **In-Memory Investigation State**: Active investigation sessions and approval states are cached in memory (`_ACTIVE_INVESTIGATION_STATES`). Server restart clears history unless persisted to PostgreSQL.
2. **Lightweight Tempdir Sandbox**: Verification executes in an isolated temporary directory via Python `tempfile` and subprocesses. While safe from file overwrites, it does not use a Linux kernel cgroup/gVisor microVM container.
3. **Single-Repository Focus**: Designed to trace and fix issues within the repository context. Upstream external SaaS outages (e.g. AWS S3 down) are correctly identified by the RCA agent, but flagged as `no_code_fix_required`.

---

## 7. Resume Summary & Elevator Pitch

### Elevator Pitch (30-second speech):
> *"I designed and built an autonomous AI incident response platform that functions as an automated Tier-1 SRE. When a production incident occurs, a deterministic supervisor routes the alert to specialized agents that inspect logs, OpenTelemetry traces, database pools, and source code via read-only MCP tools. The system synthesizes a provable root-cause diagnosis, generates a verified unified diff patch in an isolated temporary sandbox, and gates automated GitHub PR creation behind a human-in-the-loop review dashboard. In benchmark evaluations across 5 ground-truth outage scenarios, it reduced triage and diagnosis time from 45 minutes to under 60 seconds with 100% routing accuracy."*

### Resume Bullet Points:
- **Architected Autonomous AI Incident Response Platform** using Python (FastAPI), Next.js 15, and Google Gemini LLMs, reducing simulated Mean Time to Resolution (MTTR) by 80%+.
- **Implemented Supervisor-Worker Multi-Agent System** with specialized diagnostic agents (Logs, Code, DB, Traces) utilizing Model Context Protocol (MCP) read-only tools with strict bounded execution budgets.
- **Engineered Isolated Verification Sandbox** leveraging temporary directory virtualization to apply unified diffs, run AST syntax compilation, and execute automated regression test suites with zero production file mutation.
- **Built Human-in-the-Loop Gatekeeper & GitHub CI Integration**, blocking automated code changes until operator sign-off and generating standardized Pull Requests with evidence dossiers.
- **Developed Synthetic Evaluation Harness** measuring multi-agent routing precision, keyword RCA accuracy, and patch validity across 5 ground-truth production failure scenarios.
