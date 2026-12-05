# Testing Strategy & Benchmark Evaluation Framework

This document outlines the testing methodologies used to validate the platform, covering unit testing, end-to-end integration tests, and the **Synthetic Benchmark Evaluation Engine** (`eval_dataset.py`, `evaluator.py`, `evaluate_agents.py`).

---

## 1. Testing Pyramid

```
           /\
          /  \    LLMOps Benchmark Evaluation (5 Ground-Truth Outages)
         /----\
        /      \   E2E Multi-Agent Orchestration & Sandbox Tests
       /--------\
      /          \  Unit Tests (Routers, Services, FastMCP Tools)
     /------------\
```

---

## 2. Test Scripts Inventory (`backend/scripts/`)

| Script Name | Purpose | What It Tests |
| :--- | :--- | :--- |
| `test_specialists.py` | Unit test specialist agents | Verifies Log, Code, DB, and Trace agents execute MCP tools within budget. |
| `test_orchestrator.py` | E2E orchestration test | Tests Supervisor -> Specialists -> RCA -> Fix generation pipeline. |
| `test_fix_and_verification.py`| Sandbox verification test | Validates diff application, `compileall`, and pytest runner in `tempfile`. |
| `test_approval_github.py` | Approval and PR test | Tests approval status transitions and GitHub PR service mock/live logic. |
| `test_gemini_e2e.py` | Cloud LLM integration test | Verifies live Gemini 2.5 Flash API calls and structured JSON response schemas. |
| `evaluate_agents.py` | Benchmark evaluation runner | Executes full benchmark against all 5 ground-truth evaluation cases. |

---

## 3. The 5 Benchmark Evaluation Scenarios (`app/evaluation/eval_dataset.py`)

| Case ID | Scenario | Symptom Description | Expected Agents | Expected Root Cause Keywords | Fix Required? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`eval-001`** | `auth_failure` | 500 error on `/checkout`. Logs show `TypeError: NoneType has no attribute startswith`. | `log_agent`, `code_agent` | `auth`, `header`, `token`, `none`, `parsing` | **Yes** |
| **`eval-002`** | `db_pool_exhaustion` | 30s timeouts on payments. Connection pool saturated at 100%. | `database_agent`, `log_agent` | `database`, `pool`, `connection`, `timeout` | **Yes** |
| **`eval-003`** | `downstream_latency` | 15s p99 latency spikes. Distributed traces show slow credit score API. | `trace_agent`, `log_agent` | `latency`, `timeout`, `downstream`, `slow` | **Yes** |
| **`eval-004`** | `memory_leak` | Kubernetes worker pods restarting every 2 hrs with Exit Code 137 (OOMKilled). | `log_agent`, `code_agent` | `memory`, `oom`, `cache`, `eviction`, `restart` | **Yes** |
| **`eval-005`** | `third_party_outage` | Upstream SMS provider 503 outage. Global notification delays. | `log_agent` | `third-party`, `vendor`, `outage`, `provider`, `503` | **No** (Vendor Outage) |

---

## 4. Benchmark Evaluation Metrics (`app/evaluation/evaluator.py`)

When `python backend/scripts/evaluate_agents.py` runs, it computes 5 quantitative metrics:

1. **Routing Accuracy**: Overlap ratio between Supervisor-selected agents and ground-truth expected agents:
   $$\text{Routing Accuracy} = \frac{|\text{Selected} \cap \text{Expected}|}{|\text{Expected}|}$$
2. **RCA Keyword Match Rate**: Percentage of ground-truth root cause keywords present in the synthesized RCA text.
3. **Component Match Rate**: Binary verification that the identified affected component matches ground truth.
4. **Fix Validity Rate**: Verifies that a code fix was generated when required, or correctly skipped for external vendor outages.
5. **Execution Latency**: Wall-clock duration in milliseconds per investigation lifecycle.

---

## 5. Running the Evaluation Suite

```bash
# Run the evaluation benchmark
python backend/scripts/evaluate_agents.py
```

### Output Format Printed by `evaluate_agents.py`:
The script executes `AgentEvaluationEngine.run_evaluation()` across all 5 cases in `EVAL_DATASET`, prints aggregate scores (`Routing Accuracy`, `RCA Keyword Precision`, `Component Match Rate`, `Fix Validity Rate`, `Verification Success Rate`, and `Average Execution Latency`), prints per-case `[PASS]` / `[FAIL]` breakdowns, and asserts `report.passed_cases >= 4`.

```text
============================================================
EVALUATION BENCHMARK SUMMARY REPORT
============================================================
Total Scenarios Evaluated:     5
Passed Scenarios:              <passed>/5 (<pct>%)
Average Routing Accuracy:      <routing_pct>%
Average RCA Keyword Precision: <rca_pct>%
Component Match Rate:          <component_pct>%
Fix Validity Rate:             <fix_pct>%
Verification Success Rate:     <verif_pct>%
Average Execution Latency:     <latency_ms> ms
============================================================
```
