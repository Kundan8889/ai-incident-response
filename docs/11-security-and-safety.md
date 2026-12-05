# Security, Safety Guardrails & Threat Modeling

In an autonomous AI engineering system that diagnoses code and generates fixes, security cannot be an afterthought. Without strict guardrails, an autonomous agent could delete production databases, enter runaway API loops, or introduce supply-chain vulnerabilities via untrusted code edits.

This document outlines the defense-in-depth safety architecture implemented across the platform.

---

## 1. Core Security Principles

1. **Least Privilege**: Agents are granted only the minimum necessary tool access. Diagnostic agents can read telemetry, but cannot write files or drop tables.
2. **Zero-Mutation Verification**: Code fixes are compiled and tested in temporary, isolated directories (`tempfile.mkdtemp`). The working repository is never modified directly.
3. **Deterministic Guardrails Over LLM Self-Policing**: We do not rely on asking the LLM to "be careful". Guardrails (budgets, allowlists, path traversal blocks) are enforced in hard Python code.
4. **Mandatory Human-in-the-Loop Gate**: Autonomous agents cannot push git commits, merge pull requests, or deploy code to production without an explicit human review decision.

---

## 2. Threat Modeling Matrix

| Threat / Attack Vector | Risk | Potential Impact | Platform Mitigation Strategy | Implementation File |
| :--- | :--- | :--- | :--- | :--- |
| **Prompt Injection via Incident Payload** | High | Attacker injects instructions into incident description to bypass tools. | Incident strings are treated as untrusted data parameters, not system prompt overrides. Tools are bounded by Python allowlists. | `app/agent/specialists/base.py` |
| **Path Traversal in Code Search** | High | Agent or attacker queries `../../etc/passwd` or `.env` secrets. | `search_code` validates input paths and rejects any string containing `..` or absolute filesystem escapes. | `app/mcp/tools/code.py` |
| **Production File Overwrite / Corruption** | Critical | Fix agent writes untested code directly to production modules. | `FixSpecialistAgent` only returns diff strings. Diff application is tested exclusively in an ephemeral tempdir. | `app/agent/verification.py` |
| **Infinite Agent Execution Loop** | Medium | Agent gets stuck in a loop calling tools, racking up LLM API bills. | Hard limit of 3 tool calls per specialist (`MAX_TOOL_CALLS = 3`) and 30-second timeouts. | `app/agent/orchestrator.py` |
| **Unauthorized Git Pushes** | Critical | Automated commit pushed directly to `main` branch. | Blocked at the architectural level. `ApprovalWorkflow` enforces `status == "approved"` before invoking GitHub API. | `app/agent/approval.py` |
| **Credential / Secret Leaks** | High | Gemini API keys or GitHub tokens printed in logs or tool returns. | Environment variables loaded via Pydantic `BaseSettings`. Logs redact sensitive authentication headers. | `app/core/logging.py` |

---

## 3. Sandboxed Verification Architecture

```mermaid
flowchart TD
    A[Fix Proposal Generated] --> B[Create tempfile.TemporaryDirectory]
    B --> C[Copy minimal source files: app/ & tests/]
    C --> D[Apply Unified Diff Patch]
    
    D --> E{Did Diff Apply Cleanly?}
    E -->|No| F[Fail Verification: Malformed Patch]
    E -->|Yes| G[Run AST Syntax Check:<br/>python -m compileall -q]
    
    G --> H{Syntax Valid?}
    H -->|Syntax Error| I[Fail Verification: Syntax Error]
    H -->|Syntax Passed| J[Run Allowlisted Test Suite:<br/>pytest -k test_target --timeout=30]
    
    J --> K{Tests Passed?}
    K -->|Failure| L[Fail Verification: Test Regression]
    K -->|Pass| M[Pass Verification: Ready for Human Gate]
    
    F & I & L & M --> N[Delete Temporary Directory]
```

### Why Standard Library `tempfile`?
Rather than requiring heavy Docker-in-Docker daemons for lightweight Python syntax checks, `tempfile.TemporaryDirectory` provides fast, hermetic workspace isolation with sub-second creation and automatic cleanup.

---

## 4. Bounded Agent Tool Budgets

```python
# Hard limits in specialist execution
MAX_LOG_TOOL_CALLS = 3
MAX_CODE_TOOL_CALLS = 3
MAX_DATABASE_TOOL_CALLS = 3
MAX_TRACE_TOOL_CALLS = 3

if current_tool_calls >= MAX_TOOL_CALLS:
    logger.warning("Tool call budget exceeded for agent %s", agent_name)
    return "Budget exceeded: maximum 3 diagnostic tool calls allowed."
```
