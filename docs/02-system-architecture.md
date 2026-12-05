# System Architecture & Workflow Specifications

This document provides a comprehensive technical breakdown of the architectural topology, data flow pipelines, state machines, and operational interactions powering the AI Incident Response Platform.

---

## 1. High-Level System Architecture

The platform is organized into four core layers:
1. **Presentation Layer**: Next.js 15 App Router web dashboard with real-time telemetry, specialist dossiers, diff viewer, and theme switching.
2. **API & Orchestration Layer**: FastAPI backend hosting REST controllers, OpenTelemetry middleware, and the `InvestigationOrchestrator`.
3. **Agent & Intelligence Layer**: Deterministic Supervisor, 6 Specialist Agents, LLM Providers (Gemini / Mock), and Model Context Protocol (MCP) server.
4. **Infrastructure & Data Layer**: PostgreSQL database, Prometheus metrics scraper, Grafana dashboard engine, and GitHub REST API integration.

```mermaid
graph TB
    subgraph Client ["Frontend Client (Next.js 15 / React 19)"]
        UI["Web Dashboard UI<br/>(Tailwind CSS, Lucide Icons)"]
        Theme["Theme Provider<br/>(Light / Dark / System)"]
        AppFrame["App Frame Layout<br/>(Sidebar, Header, Nav)"]
    end

    subgraph API_Layer ["Backend Gateway (FastAPI / Uvicorn)"]
        RouterIncidents["Incidents Router<br/>/api/v1/incidents"]
        RouterOrders["Orders & Payments Router<br/>/api/v1/orders"]
        Middleware["Telemetry & CORS Middleware<br/>(OTel Tracing, Prometheus)"]
    end

    subgraph Agent_Core ["Multi-Agent Orchestration Engine"]
        Orchestrator["InvestigationOrchestrator<br/>(app/agent/orchestrator.py)"]
        Supervisor["DeterministicSupervisor<br/>(app/agent/supervisor.py)"]
        Registry["AgentRegistry<br/>(app/agent/registry.py)"]
        LLM["LLM Provider<br/>(GeminiProvider / MockLLMProvider)"]
    end

    subgraph Specialists ["Specialist Investigation Agents"]
        AgentLog["Log Specialist<br/>(budget: 3 calls)"]
        AgentCode["Code Specialist<br/>(budget: 3 calls)"]
        AgentDB["Database Specialist<br/>(budget: 3 calls)"]
        AgentTrace["Trace Specialist<br/>(budget: 3 calls)"]
        AgentRCA["RCA Synthesizer<br/>(Multi-modal)"]
        AgentFix["Fix Specialist<br/>(Unified Diff)"]
    end

    subgraph MCP_Server ["Model Context Protocol (FastMCP)"]
        MCPEngine["MCP Tool Dispatcher<br/>(Read-Only Boundary)"]
        T_Sys["get_system_info"]
        T_Log["get_logs"]
        T_Met["get_metrics"]
        T_Tra["get_trace"]
        T_DBH["get_database_health"]
        T_DBS["get_table_stats"]
        T_Cod["search_code"]
        T_CI["get_ci_status"]
    end

    subgraph Safety_Gate ["Safety, Sandbox & Integration"]
        Verifier["VerificationService<br/>(tempfile.mkdtemp sandbox)"]
        Approval["ApprovalWorkflow<br/>(Human Gatekeeper)"]
        GitHub["GitHubService<br/>(Automated PR Creator)"]
    end

    subgraph Storage ["Persistence & Observability"]
        Postgres[(PostgreSQL Database<br/>orders, payments)]
        Prometheus["Prometheus Server<br/>(Port 9090)"]
        Grafana["Grafana Dashboards<br/>(Port 3001)"]
    end

    %% Wiring
    UI --> RouterIncidents
    UI --> RouterOrders
    RouterIncidents --> Orchestrator
    Orchestrator --> Supervisor
    Orchestrator --> Registry
    Registry --> Specialists
    Specialists --> LLM
    Specialists --> MCPEngine
    MCPEngine --> T_Sys & T_Log & T_Met & T_Tra & T_DBH & T_DBS & T_Cod & T_CI
    Orchestrator --> Verifier
    Orchestrator --> Approval
    Approval --> GitHub
    RouterOrders --> Postgres
    Middleware --> Prometheus
    Prometheus --> Grafana
```

---

## 2. Detailed Component Interaction Diagram

This diagram maps the step-by-step lifecycle from an incident trigger to final resolution.

```mermaid
sequenceDiagram
    autonumber
    actor Operator as Human SRE Operator
    participant UI as Next.js Dashboard
    participant API as FastAPI Backend (/api/v1/incidents)
    participant Orch as InvestigationOrchestrator
    participant Sup as DeterministicSupervisor
    participant Spec as Diagnostic Specialists (Log/Code/DB/Trace)
    participant MCP as MCP Tool Server
    participant RCA as RCA Specialist
    participant Fix as Fix Specialist
    participant Sandbox as VerificationService (Isolated Sandbox)
    participant Appr as ApprovalWorkflow
    participant GH as GitHub REST API

    Operator->>UI: Trigger Simulated Incident (e.g. db_timeout)
    UI->>API: POST /api/v1/incidents/multi-agent-investigate
    API->>Orch: orchestrate(incident)
    Orch->>Sup: decide_routing(incident, state)
    Sup-->>Orch: SupervisorDecision(selected_agents, priority, reasoning)
    
    loop For Each Scheduled Specialist
        Orch->>Spec: investigate(incident, shared_state)
        Spec->>MCP: Execute Read-Only Tool (e.g. get_logs, get_database_health)
        MCP-->>Spec: Tool Result JSON (bounded budget <= 3)
        Spec-->>Orch: AgentResult(findings, evidence, confidence)
    end

    Orch->>RCA: investigate(incident, shared_state)
    Note over RCA: Synthesizes evidence dossier without tool calls
    RCA-->>Orch: RootCauseAnalysis(root_cause, affected_component, confidence)

    Orch->>Fix: investigate(incident, shared_state)
    Note over Fix: Formulates PEP-8 compliant unified diff patch
    Fix-->>Orch: FixProposal(summary, unified_diff, risk_level)

    Orch->>Sandbox: verify_fix(incident, fix_proposal)
    Note over Sandbox: 1. Create temp directory<br/>2. Copy target files<br/>3. Apply diff<br/>4. python -m compileall<br/>5. Run pytest
    Sandbox-->>Orch: VerificationResult(build_status, tests_passed, status='passed')

    Orch->>Appr: create_approval_request(state)
    Appr-->>Orch: ApprovalRequest(status='pending', diff, rca)
    Orch-->>API: MultiAgentInvestigationResponse
    API-->>UI: Full Investigation Dossier & Diff Preview

    Note over Operator,UI: Human Operator reviews RCA evidence and verified diff
    Operator->>UI: Click "Approve Fix Proposal"
    UI->>API: POST /api/v1/incidents/approval/{id} (decision='approve')
    API->>Appr: process_decision(state, decision='approve')
    Appr->>GH: create_pull_request(branch, title, body, diff)
    GH-->>Appr: PR #42 Created (https://github.com/org/repo/pull/42)
    Appr-->>API: ApprovalRequest(status='approved', pr_url)
    API-->>UI: Render Success Banner with Clickable PR Link
```

---

## 3. Incident Trigger to Fix Proposal Flow

```mermaid
flowchart TD
    A([Incident Occurs / Simulated]) --> B[FastAPI Controller Ingests Incident]
    B --> C{Supervisor Evaluates Metadata & Context}
    
    C -->|Database / Timeout Error| D[Route to database_agent & log_agent]
    C -->|500 / Exception / NoneType| E[Route to log_agent & code_agent]
    C -->|High Latency / Cascade| F[Route to trace_agent & log_agent]
    C -->|Memory / OOMKilled| G[Route to log_agent & code_agent]
    
    D & E & F & G --> H[Specialists Execute MCP Tools Concurrently]
    H --> I[Collect Bounded Telemetry Evidence]
    I --> J[Compile Multi-Agent Shared Dossier]
    J --> K[RCA Specialist Analyzes Evidence]
    
    K --> L{Is Bug In Local Code?}
    L -->|Yes| M[Fix Specialist Generates Unified Diff]
    L -->|No / External Vendor Outage| N[Fix Specialist flags no_code_fix_required]
    
    M --> O[Isolated Sandbox Verification]
    N --> P[Human Operator Notified with Triage Report]
    O --> Q[Approval Request Staged for Operator]
```

---

## 4. Multi-Agent Orchestration Flow

```mermaid
flowchart LR
    subgraph Ingestion
        Inc[Incident Schema]
    end

    subgraph Supervisor_Layer
        Sup[Deterministic Supervisor]
        Rules[Routing Rules & Keyword Index]
    end

    subgraph Diagnostic_Workers
        A1[log_agent<br/>max_calls: 3]
        A2[code_agent<br/>max_calls: 3]
        A3[database_agent<br/>max_calls: 3]
        A4[trace_agent<br/>max_calls: 3]
    end

    subgraph Synthesis_Workers
        RCA[rca_agent<br/>zero tool calls]
        Fix[fix_agent<br/>zero tool calls]
    end

    subgraph Shared_Dossier
        State[(MultiAgentInvestigationState<br/>- evidence_collected<br/>- agent_results<br/>- history)]
    end

    Inc --> Sup
    Sup --- Rules
    Sup -->|Plan Execution| State
    State --> A1 & A2 & A3 & A4
    A1 & A2 & A3 & A4 -->|Append Evidence| State
    State --> RCA
    RCA -->|Append RCA| State
    State --> Fix
    Fix -->|Append Patch| State
```

---

## 5. Tool Execution Flow & Budget Guardrails

```mermaid
flowchart TD
    A[Specialist Agent Requests Tool Execution] --> B{Check Agent Call Budget}
    B -->|Calls >= 3| C[Reject Tool Request<br/>Return Budget Exceeded]
    B -->|Calls < 3| D{Check Tool In Agent Allowlist?}
    
    D -->|Tool Not Allowed| E[Reject Tool Request<br/>Return Permission Denied]
    D -->|Tool Allowed| F[Sanitize Tool Arguments]
    
    F --> G[Execute MCP Tool Handler]
    G --> H[Capture Execution Output & Latency]
    H --> I[Format Structured Tool Result]
    I --> J[Increment Agent Call Counter]
    J --> K[Store Evidence in Investigation State]
    K --> L[Return Output to Agent Prompt Loop]
```

---

## 6. Sandboxed Verification Pipeline Flow

```mermaid
flowchart TD
    A([Verification Triggered]) --> B[Generate Unique verification_id]
    B --> C[Create tempfile.TemporaryDirectory prefix='ai_incident_verify_']
    C --> D[Copy Project Target Files to Sandbox]
    D --> E[Parse & Apply Unified Diff Patch]
    
    E --> F{Did Patch Apply Cleanly?}
    F -->|No| G[Record Patch Failure Error<br/>Set build_status='failed']
    F -->|Yes| H[Execute Syntax Check:<br/>python -m compileall -q]
    
    H --> I{Syntax Valid?}
    I -->|Syntax Error| J[Record Syntax Error Trace<br/>Set build_status='syntax_error']
    I -->|Syntax Passed| K[Execute Allowlisted Tests:<br/>pytest -k test_target --timeout=30]
    
    K --> L{Tests Passed?}
    L -->|Failure| M[Record Test Failures<br/>Set status='failed']
    L -->|Pass| N[Set status='passed'<br/>build_status='passed']
    
    G & J & M & N --> O[Delete Sandbox Tempdir]
    O --> P[Return VerificationResult Schema]
```

---

## 7. Human Approval Flow & Gatekeeper State Machine

```mermaid
stateDiagram-v2
    [*] --> Pending: Fix Verified in Sandbox
    
    state Pending {
        [*] --> OperatorReviewing
        OperatorReviewing --> InspectingDiff: View Syntax Highlighted Patch
        OperatorReviewing --> InspectingRCA: Review Supporting Evidence
        OperatorReviewing --> CheckingSandbox: Verify pytest output
    }
    
    Pending --> Approved: Operator clicks "Approve"
    Pending --> Rejected: Operator clicks "Reject" (requires reason)
    
    state Approved {
        [*] --> TriggerGitHubPR
        TriggerGitHubPR --> PRCreated: Branch Created & Pushed
        PRCreated --> Complete: Return PR URL to UI
    }
    
    state Rejected {
        [*] --> LogRejectionReason
        LogRejectionReason --> Archived: Prevent Code Mutation
    }
    
    Approved --> [*]
    Rejected --> [*]
```

---

## 8. GitHub Pull Request Creation Flow

```mermaid
flowchart TD
    A[Approval Decision: 'approve'] --> B{Check GITHUB_TOKEN & GITHUB_REPO}
    
    B -->|Token Missing / Empty| C[Activate Hermetic Mock Mode]
    C --> D[Generate Mock PR URL:<br/>https://github.com/org/repo/pull/42]
    D --> E[Return Approval with Mock PR Details]
    
    B -->|Token Present| F[Initialize httpx.AsyncClient with Bearer Auth]
    F --> G[Get Default Branch SHA from GitHub API]
    G --> H[Create Fix Branch:<br/>fix/inc-1234-a1b2c3]
    H --> I[Commit Modified Files with Unified Diff Patch]
    I --> J[Post PR to /repos/{owner}/{repo}/pulls]
    J --> K[Attach Full Investigation Dossier & Markdown RCA to PR Description]
    K --> L[Return Live GitHub PR URL]
```

---

## 9. System Investigation State Machine

```mermaid
stateDiagram-v2
    [*] --> Idle: System Ready
    Idle --> InProgress: Incident Received
    
    state InProgress {
        [*] --> Routing: Supervisor evaluates
        Routing --> DiagnosticExecution: Specialists dispatched
        DiagnosticExecution --> RCASynthesis: Evidence assembled
        RCASynthesis --> FixGeneration: RCA confirmed
        FixGeneration --> SandboxedVerification: Diff generated
    }
    
    InProgress --> PendingApproval: Fix Verified Successfully
    InProgress --> Failed: Unhandled Exception / Timeout
    
    PendingApproval --> Approved: Operator Consent Granted
    PendingApproval --> Rejected: Operator Denied
    
    Approved --> Resolved: Pull Request Published
    Rejected --> Resolved: Incident Closed (Manual Resolution Required)
    Failed --> Resolved: Escalated to On-Call Human
    
    Resolved --> [*]
```

---

## 10. Data Flow Architecture

```mermaid
flowchart LR
    subgraph Inputs
        I1[Incident Trigger Payload]
        I2[Simulated Config HTTP Header]
    end

    subgraph Telemetry_Sources
        T1[(PostgreSQL DB Tables)]
        T2[Application Logs]
        T3[Prometheus Metric Counters]
        T4[OpenTelemetry Spans]
        T5[Source Code Repository]
    end

    subgraph Processing
        MCP[FastMCP Tool Gateway]
        Agents[Multi-Agent Pipeline]
        State[(In-Memory Investigation State)]
    end

    subgraph Outputs
        O1[Real-time Next.js Dashboard]
        O2[Structured JSON Audit Log]
        O3[GitHub Pull Request]
        O4[Prometheus Investigation Metrics]
    end

    Inputs --> Agents
    Telemetry_Sources --> MCP
    MCP --> Agents
    Agents <--> State
    State --> O1 & O2 & O3 & O4
```

---

## 11. Observability & Telemetry Flow

```mermaid
flowchart TD
    subgraph Application_Traffic
        Req[Incoming API Requests] --> Middleware[RequestTracingMiddleware]
        Middleware --> Router[Order & Payment Handlers]
    end

    subgraph Telemetry_Generation
        Router -->|Emit Span| OTel[OpenTelemetry Tracer]
        Router -->|Increment Counter| Prom[Prometheus Metrics Engine]
        Router -->|Structured Log| Log[JSON Logger with trace_id]
    end

    subgraph Collectors
        Prom -->|Scraped via /metrics| PromServer[Prometheus Container :9090]
        OTel -->|Trace Context Propagation| SpanCollector[Span Registry]
        Log -->|Stdout / File Stream| LogBuffer[Log Ring Buffer]
    end

    subgraph Agent_Access
        PromServer --> T_Met[mcp: get_metrics]
        SpanCollector --> T_Tra[mcp: get_trace]
        LogBuffer --> T_Log[mcp: get_logs]
    end

    subgraph Visualization
        PromServer --> Grafana[Grafana Dashboard :3001]
    end
```
