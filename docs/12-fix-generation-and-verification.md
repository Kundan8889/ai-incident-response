# Automated Fix Generation & Sandboxed Verification

This document details how the platform transforms a high-level Root Cause Analysis (RCA) into a syntactically correct, verified code patch formatted as a standard unified diff.

---

## 1. From RCA to Fix Proposal

Once the `RCASpecialistAgent` synthesizes multi-agent evidence into a concrete diagnosis, the `FixSpecialistAgent` is triggered:
- **Input**: The incident details, affected component, and the RCA diagnosis.
- **Constraints**:
  - Must produce a standard unified diff (`--- a/path` / `+++ b/path`).
  - Must not rewrite entire files; edits must be minimal and localized.
  - If the issue is external (e.g. third-party vendor outage), must set status to `no_code_fix_required`.

### Sample Generated Unified Diff:
```diff
--- a/backend/app/services/order_service.py
+++ b/backend/app/services/order_service.py
@@ -42,1 +42,1 @@
-    if auth_header.startswith("Bearer "):
+    if auth_header and auth_header.startswith("Bearer "):
```

---

## 2. Sandboxed Verification Pipeline (`app/agent/verification.py`)

The `VerificationService` guarantees that no patch reaches a human reviewer unless it has passed automated compilation and unit testing.

### Step-by-Step Execution:
1. **Workspace Virtualization**:
   Creates an isolated temporary directory using `tempfile.TemporaryDirectory(prefix="ai_incident_verify_")`.
2. **File Staging**:
   Copies target source modules and test files from the main project tree into the temporary directory.
3. **Patch Application**:
   Parses the unified diff and applies hunk additions/deletions directly to the staged files. If hunks do not match, the verification fails immediately with `status="failed"`.
4. **Syntax Compilation**:
   Executes `python -m compileall -q <temp_dir>`. This checks Python AST grammar without executing code, catching syntax errors, unescaped quotes, or indentation mistakes.
5. **Targeted Test Execution**:
   Executes `pytest -k <test_target> --timeout=30`. If tests fail or timeout, the failure trace is recorded.
6. **Automatic Cleanup**:
   Exiting the `with tempfile.TemporaryDirectory()` block guarantees that all staged files and temp artifacts are wiped from disk.

---

## 3. Verification Result Schema

```python
class VerificationResult(BaseModel):
    verification_id: str
    incident_id: str
    status: str                 # "passed", "failed", "skipped"
    tests_run: int = 0
    tests_passed: int = 0
    tests_failed: int = 0
    build_status: str           # "passed", "failed", "syntax_error", "skipped"
    errors: List[str] = Field(default_factory=list)
    duration_ms: float = 0.0
    retry_count: int = 0
    final_recommendation: str
    executed_commands: List[str] = Field(default_factory=list)
```

---

## 4. Verification Failure & Retry Safeguards

- If verification fails due to a syntax error or test regression, the platform records the error in the investigation state.
- Bounded retry loops (`MAX_FIX_VERIFICATION_ATTEMPTS = 2`) allow one re-generation attempt before halting and marking the proposal as `fix_verification_failed`.
- The human operator is shown the exact test failure output on the web dashboard to assist manual debugging.
