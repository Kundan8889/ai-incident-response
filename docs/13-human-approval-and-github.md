# Human-in-the-Loop Approval & GitHub Integration

This document explains the human gatekeeping layer and the automated GitHub Pull Request creation service.

---

## 1. Why Full Autonomy Is Dangerous

In software engineering, fully autonomous write operations present severe risks:
- AI models can misinterpret edge cases or generate subtle logical regressions.
- Automated hotfixes can trigger circular build failures or race conditions.
- Regulated environments (SOC 2, ISO 27001, HIPAA) require human audit trails for every code modification.

Our platform enforces **Human-in-the-Loop (HITL)** gating: the AI functions as an autonomous investigator, but acts only as an *advisor* for code changes.

---

## 2. Approval Workflow Architecture (`app/agent/approval.py`)

```mermaid
stateDiagram-v2
    [*] --> PendingApproval: Fix Verified in Sandbox
    
    PendingApproval --> Approved: Operator clicks "Approve"
    PendingApproval --> Rejected: Operator clicks "Reject" (requires reason)
    
    Approved --> GitHubPRCreated: GitHubService triggers PR
    GitHubPRCreated --> [*]
    
    Rejected --> Archived: Rejection Logged
    Archived --> [*]
```

### The Approval Gate Data Contract:
```python
class ApprovalRequest(BaseModel):
    approval_id: str
    incident_id: str
    root_cause: str
    confidence: str
    fix_summary: str
    diff: str
    verification_result: Optional[VerificationResult] = None
    risk_level: str             # "LOW", "MEDIUM", "HIGH"
    status: str                 # "pending", "approved", "rejected"
    reviewed_by: Optional[str] = None
    reviewed_at: Optional[str] = None
    rejection_reason: Optional[str] = None
    pr_url: Optional[str] = None
```

---

## 3. GitHub Service (`app/services/github_service.py`)

The `GitHubService` handles communication with the GitHub REST API (`https://api.github.com`).

### Dual Operating Modes:
1. **Live GitHub Mode** (when `GITHUB_TOKEN` is configured):
   - Authenticates via Bearer Token.
   - Fetches base branch reference (`refs/heads/main`).
   - Creates a new git branch: `fix/<incident_id>-<approval_id>`.
   - Commits the modified files.
   - Posts a Pull Request to `POST /repos/{owner}/{repo}/pulls`.
   - Populates PR description with a full markdown report:
     - Incident summary and severity.
     - Root cause analysis and supporting evidence.
     - Verification status and test execution summary.
     - Reviewer identity and timestamp.
2. **Hermetic Mock Mode** (default offline fallback):
   - When no token is configured, returns a deterministic mock PR object:
     `https://github.com/demo-org/ai-incident-response/pull/42`
   - Enables complete end-to-end testing and evaluation without internet access or real GitHub accounts.
