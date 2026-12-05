# Project Limitations & Future Engineering Roadmap

An honest engineering appraisal of current system boundaries, edge cases, known limitations, and the phased development roadmap.

---

## 1. Current Engineering Limitations

1. **In-Memory Investigation State**:
   - *Limitation*: Active investigation states and approval requests are stored in an in-memory dictionary (`_ACTIVE_INVESTIGATION_STATES`).
   - *Impact*: Restarting the backend process clears active investigation history.
   - *Mitigation in Roadmap*: Persisting states to PostgreSQL with Redis pub/sub.

2. **Lightweight Tempdir Sandbox**:
   - *Limitation*: Verification runs in Python's standard `tempfile.TemporaryDirectory` with subprocess timeouts.
   - *Impact*: While file overwrites are prevented, host memory and CPU are shared.
   - *Mitigation in Roadmap*: Upgrading to containerized sandboxes (Firecracker microVMs or Docker).

3. **Single-Repository Scope**:
   - *Limitation*: The Code Specialist and Fix Specialist operate within the boundaries of the local backend repository.
   - *Impact*: Cross-service distributed refactorings spanning multiple separate Git repositories are not supported.

4. **Single-File Patch Bias**:
   - *Limitation*: The fix generation logic targets single-module bugs (e.g. null checks, missing timeouts, connection pool parameters).
   - *Impact*: Broad architectural redesigns requiring multi-file structural overhauls must be handled manually by human engineers.

---

## 2. Edge Cases & Known Failure Modes

| Edge Case / Failure Mode | Current Behavior | Target Future Behavior |
| :--- | :--- | :--- |
| **Flaky Unit Tests in Sandbox** | Marked as `build_status="failed"`. | Retry runner with test flakiness detector. |
| **Malformed LLM Unified Diff** | Caught by patch parser; triggers retry loop. | AST-based structured AST patcher. |
| **Concurrent Approvals** | Idempotent check returns existing approved record. | Distributed Redis lock (`SETNX`). |
| **External Cloud Provider Outage** | Detected by RCA; marked `no_code_fix_required`. | Automated status page subscriber & incident snooze. |

---

## 3. Phased Future Roadmap

### Phase 3: Distributed State & Enterprise Messaging
- Implement PostgreSQL persistence for all historical investigation dossiers and approval audit trails.
- Integrate Redis and Celery/BullMQ task queues for asynchronous background investigation processing.
- Add WebSocket / SSE streaming endpoints to stream real-time agent reasoning steps to the frontend cockpit.

### Phase 4: Containerized Sandboxing (MicroVMs)
- Transition from `tempfile` directory virtualization to **AWS Firecracker microVMs** or **gVisor** sandboxes.
- Enforce strict 512MB RAM caps and 1-vCPU compute quotas per verification run.

### Phase 5: Multi-Repo & Microservice Fleet Tracing
- Integrate with OpenTelemetry Collector agents across Kubernetes clusters.
- Support multi-repository GitHub App installations, allowing fixes across interdependent microservices.

### Phase 6: Closed-Loop Canary Verification
- Integrate with Kubernetes / Argo Rollouts or AWS ECS.
- Automatically deploy verified patches to a 5% canary deployment.
- Monitor real-time Prometheus error rates for 10 minutes post-deployment; automatically promote to 100% or roll back if errors persist.
