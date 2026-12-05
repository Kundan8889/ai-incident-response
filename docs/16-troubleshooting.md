# Troubleshooting & Operational Runbook

This runbook addresses common errors, operational edge cases, and diagnostic procedures when setting up or running the platform.

---

## 1. Backend & Server Startup Failures

### Issue: `Address already in use: Port 8000`
- **Symptom**: `OSError: [Errno 48] Address already in use` or Windows `10048`.
- **Cause**: An existing Uvicorn or Python process is still bound to port 8000.
- **Solution**:
  - Windows PowerShell:
    ```powershell
    Get-Process -Id (Get-NetTCPConnection -LocalPort 8000).OwningProcess | Stop-Process -Force
    ```
  - Linux / macOS:
    ```bash
    kill -9 $(lsof -t -i:8000)
    ```

### Issue: `ModuleNotFoundError: No module named 'app'`
- **Symptom**: Python cannot resolve imports when running scripts directly.
- **Cause**: `PYTHONPATH` does not include the `backend/` directory.
- **Solution**:
  - Execute scripts from the `backend/` folder:
    ```bash
    cd backend
    python -m scripts.evaluate_agents
    ```
  - Or set `PYTHONPATH`:
    ```powershell
    $env:PYTHONPATH="C:\Users\kundan\OneDrive\Desktop\ai-incident-response\backend"
    ```

---

## 2. Database & Connection Pool Errors

### Issue: `ConnectionRefusedError: [Errno 111] Connect call failed ('127.0.0.1', 5432)`
- **Symptom**: Backend crashes on startup during table verification.
- **Cause**: PostgreSQL is not running or Docker container is stopped.
- **Solution**:
  - Check container status: `docker ps`
  - Restart PostgreSQL container: `docker-compose -f infrastructure/docker-compose.yml up -d postgres`

### Issue: `asyncpg.exceptions.TooManyConnectionsError` or Pool Timeout
- **Symptom**: `TimeoutError: QueuePool limit of size 10 overflow 20 reached`.
- **Cause**: Simulated `db_timeout` incident left unclosed sessions or high concurrent load exhausted the pool.
- **Solution**:
  - Reset simulation state via API: `POST /api/v1/incidents/reset`.
  - Increase pool size in `.env`: `DATABASE_POOL_SIZE=20`, `DATABASE_MAX_OVERFLOW=40`.

---

## 3. Gemini LLM API & Provider Errors

### Issue: `google.genai.errors.APIError: 429 Resource Exhausted / Quota Exceeded`
- **Symptom**: Agent calls fail with rate limit warnings.
- **Cause**: Gemini API free-tier RPM (requests per minute) exceeded.
- **Solution**:
  - Switch to Mock Provider in `.env`: `LLM_PROVIDER="mock"`.
  - The `MockLLMProvider` generates deterministic diagnostic results without external network calls.

### Issue: `ValueError: GEMINI_API_KEY environment variable not set`
- **Symptom**: Starting the server with `LLM_PROVIDER="gemini"` fails.
- **Solution**:
  - Export key in `.env`: `GEMINI_API_KEY="AIzaSy..."`
  - Or let the backend fall back automatically to `MockLLMProvider`.

---

## 4. Frontend & Hydration Errors

### Issue: `CORS request blocked: No 'Access-Control-Allow-Origin' header present`
- **Symptom**: Browser console displays CORS errors when clicking buttons.
- **Cause**: Frontend is running on an unexpected port (e.g. 3001) not listed in `settings.CORS_ORIGINS`.
- **Solution**:
  - Add origin to `backend/app/core/config.py`:
    ```python
    CORS_ORIGINS: List[str] = ["http://localhost:3000", "http://localhost:3001", "http://127.0.0.1:3000"]
    ```

### Issue: Port 3000 Collision in Next.js
- **Symptom**: Next.js automatically switches to `http://localhost:3001`.
- **Solution**: Stop any background node processes using port 3000 or update `NEXT_PUBLIC_API_URL` in `frontend/.env.local`.
