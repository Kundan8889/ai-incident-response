# Multi-Agent System: Architecture, Roles & Guardrails

This document provides an exhaustive breakdown of the multi-agent system powering the platform, including agent roles, the supervisor-worker pattern, the shared evidence dossier, tool call budgets, and prompt contracts.

---

## 1. Conceptual Primer: What is an AI Agent?

A traditional LLM is a **passive text predictor**: you provide a prompt, and it generates a completion. It cannot take actions, query databases, read production logs, or execute tests.

An **AI Agent**, in contrast, operates in an autonomous feedback loop:
1. **Perceive**: Inspects the current state and task objective.
2. **Reason**: Analyzes options and determines which tool or action to execute next.
3. **Act**: Invokes external tools (via APIs or protocols like MCP).
4. **Observe**: Ingests tool outputs, evaluates whether the goal is achieved, and updates its strategy.

In our platform, we deploy a **Multi-Agent System (MAS)** rather than a monolithic single agent. In complex production outages, a single agent suffers from prompt bloat, high hallucination rates, and confused tool selection. By partitioning responsibility into specialized agents (Logs, Code, DB, Traces, RCA, Fix), each agent operates with focused context and strict tool allowlists.

---

## 2. Multi-Agent Hierarchy: The Supervisor-Worker Pattern

```mermaid
graph TD
    Inc([Incoming Production Incident]) --> Sup[Supervisor: DeterministicSupervisor]
    
    subgraph Routing_Plan ["Supervisor Decision"]
        P1[Selected Specialists]
        P2[Priority Order]
        P3[Reasoning Summary]
    end
    Sup --> Routing_Plan
    
    subgraph Diagnostic_Specialists ["Telemetry Specialists (Max 3 Tool Calls)"]
        A_Log[LogSpecialistAgent<br/>Tool: get_logs]
        A_Code[CodeSpecialistAgent<br/>Tool: search_code]
        A_DB[DatabaseSpecialistAgent<br/>Tools: get_database_health, get_table_stats]
        A_Trace[TraceSpecialistAgent<br/>Tool: get_trace]
    end
    Routing_Plan --> A_Log & A_Code & A_DB & A_Trace
    
    subgraph Dossier ["Shared Evidence Dossier (MultiAgentInvestigationState)"]
        D1[Collected Evidence Items]
        D2[Agent Findings]
        D3[Execution History & Timestamps]
    end
    A_Log & A_Code & A_DB & A_Trace -->|Write Evidence| Dossier
    
    subgraph Synthesis_Pipeline ["Synthesis & Patch Generation (Zero Tool Calls)"]
        A_RCA[RCASpecialistAgent<br/>Synthesizes Evidence into Root Cause]
        A_Fix[FixSpecialistAgent<br/>Generates Unified Diff Patch]
    end
    Dossier --> A_RCA
    A_RCA --> A_Fix
```

---

## 3. The Supervisor: Routing Logic & Algorithm (`supervisor.py`)

The platform implements two supervisor implementations:
1. **`DeterministicSupervisor`**: Production supervisor using deterministic keyword matching, error signatures, and symptom patterns to guarantee 100% routing repeatability.
2. **`MockSupervisor`**: Deterministic test supervisor for hermetic unit testing.

### Routing Rules Engine:
- If incident description or title mentions `"database"`, `"timeout"`, `"connection"`, `"pool"`, `"postgres"`, `"sql"`:
  - Dispatches: `["database_agent", "log_agent"]`
- If incident mentions `"500"`, `"exception"`, `"nonetype"`, `"syntax"`, `"error"`, `"crash"`:
  - Dispatches: `["log_agent", "code_agent"]`
- If incident mentions `"latency"`, `"slow"`, `"cascade"`, `"p99"`, `"upstream"`:
  - Dispatches: `["trace_agent", "log_agent"]`
- If incident mentions `"memory"`, `"oom"`, `"leak"`, `"heap"`, `"restart"`:
  - Dispatches: `["log_agent", "code_agent"]`
- Default Fallback: `["log_agent", "code_agent"]`

---

## 4. Specialist Agents Deep Dive

### A. Log Specialist Agent (`LogSpecialistAgent`)
- **Domain**: Application logs, stack traces, unhandled exceptions.
- **Allowed Tool**: `get_logs`
- **Call Budget**: Maximum 3 invocations.
- **Role**: Queries log buffers filtered by severity (`ERROR`, `CRITICAL`), extracts stack traces, and pinpoints exact source files and line numbers.

### B. Code Specialist Agent (`CodeSpecialistAgent`)
- **Domain**: Source code files, AST definitions, repository inspection.
- **Allowed Tool**: `search_code`
- **Call Budget**: Maximum 3 invocations.
- **Role**: Searches python source modules for failing classes, functions, or imports identified by the Log Agent.

### C. Database Specialist Agent (`DatabaseSpecialistAgent`)
- **Domain**: PostgreSQL connection pool, query health, table statistics.
- **Allowed Tools**: `get_database_health`, `get_table_stats`
- **Call Budget**: Maximum 3 invocations.
- **Role**: Verifies database connectivity, checks pool utilization percentage, detects active table locks, and flags slow queries.

### D. Trace Specialist Agent (`TraceSpecialistAgent`)
- **Domain**: OpenTelemetry distributed traces, span durations.
- **Allowed Tool**: `get_trace`
- **Call Budget**: Maximum 3 invocations.
- **Role**: Inspects distributed spans across microservices to isolate whether latency is local or caused by a downstream dependency.

### E. RCA Specialist Agent (`RCASpecialistAgent`)
- **Domain**: Multi-modal evidence synthesis.
- **Allowed Tools**: **None** (zero tool calls permitted).
- **Role**: Ingests all collected evidence items from diagnostic specialists and outputs a structured `RootCauseAnalysis` schema (root cause, affected component, confidence level, recommended remediation).

### F. Fix Specialist Agent (`FixSpecialistAgent`)
- **Domain**: Patch generation.
- **Allowed Tools**: **None** (zero tool calls permitted).
- **Role**: Generates a standard unified diff patch (`FixProposal`) based strictly on the verified root cause. Does **not** modify disk files directly.

---

## 5. Shared State & Evidence Dossier (`MultiAgentInvestigationState`)

As agents execute, they do not mutate independent data stores; instead, they contribute to a centralized, validated Pydantic model:

```python
class MultiAgentInvestigationState(BaseModel):
    investigation_id: str
    incident: Incident
    supervisor_decision: Optional[SupervisorDecision] = None
    agent_results: List[AgentResult] = Field(default_factory=list)
    evidence_collected: List[Evidence] = Field(default_factory=list)
    investigation_history: List[Dict[str, Any]] = Field(default_factory=list)
    rca: Optional[RootCauseAnalysis] = None
    fix_proposal: Optional[FixProposal] = None
    verification_result: Optional[VerificationResult] = None
    approval: Optional[ApprovalRequest] = None
    current_status: str = "in_progress"
```

---

## 6. Loop Prevention & Strict Budget Guardrails

To prevent infinite loops, runaway API costs, or stuck threads:
1. **Tool Budget Limit**: Each diagnostic specialist is hard-capped at 3 tool calls (`MAX_TOOL_CALLS = 3`).
2. **Execution Timeout**: HTTP requests and tool runs enforce strict 30-second timeouts.
3. **Zero Mutation Rule**: Diagnostic agents have no access to file modification or write tools.
