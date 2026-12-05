# Local Setup, Configuration & Deployment Guide

This guide provides step-by-step instructions for running the complete AI Incident Response Platform locally on Windows, macOS, or Linux, using either native Python/Node.js or Docker Compose.

---

## 1. System Prerequisites

- **Python**: Version `3.11` or higher
- **Node.js**: Version `18.18+` or `20+` (with `npm`)
- **Docker & Docker Compose**: (Optional, for running PostgreSQL, Prometheus & Grafana in containers)
- **Git**: For version control

---

## 2. Step-by-Step Local Setup

### Step 1: Clone Repository
```bash
git clone https://github.com/your-username/ai-incident-response.git
cd ai-incident-response
```

### Step 2: Configure Environment Variables
Copy example files to active environment configurations:
```bash
# In backend directory
cp backend/.env.example backend/.env

# In frontend directory
cp frontend/.env.example frontend/.env.local
```

Edit `backend/.env` to configure your keys:
```ini
PROJECT_NAME="AI Incident Response - Simulated Production App"
ENVIRONMENT="development"
DEBUG=True

# Database (PostgreSQL via asyncpg)
DATABASE_URL="postgresql+asyncpg://postgres@localhost:5432/incident_response_db"

# LLM Configuration (Set your Gemini API key or use Mock Provider)
GEMINI_API_KEY=""
LLM_PROVIDER="gemini" # Options: "gemini" or "mock"

# GitHub Integration (Optional: leave blank for mock PR mode)
GITHUB_TOKEN=""
```

### Step 3: Ensure PostgreSQL Is Running & Start Monitoring Stack
Ensure a PostgreSQL instance is running on `localhost:5432` matching `DATABASE_URL`, then start Prometheus and Grafana via Docker Compose:
```bash
docker-compose -f infrastructure/docker-compose.yml up -d
```
This launches:
- **Prometheus** on `localhost:9090`
- **Grafana** on `localhost:3001` (Credentials: `admin` / `admin`)

### Step 4: Backend Setup & Launch
```bash
# Navigate to backend directory
cd backend

# Create and activate Python virtual environment
python -m venv venv

# Windows PowerShell:
.\venv\Scripts\Activate.ps1
# macOS / Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run database table initialization
python scripts/init_db.py

# Launch FastAPI development server
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```
Backend API will be available at: `http://localhost:8000`  
Interactive Swagger docs: `http://localhost:8000/docs`

### Step 5: Frontend Setup & Launch
```bash
# Open a new terminal and navigate to frontend directory
cd frontend

# Install Node modules
npm install

# Launch Next.js development server
npm run dev
```
Frontend web dashboard will be available at: `http://localhost:3000`

---

## 3. Environment Variable Reference Table

| Variable Name | Default Value | Description | Required? |
| :--- | :--- | :--- | :--- |
| `PROJECT_NAME` | `AI Incident Response Platform` | Application display name | No |
| `ENVIRONMENT` | `development` | Runtime environment (`development`, `production`) | No |
| `DEBUG` | `True` | Enables detailed stack traces and Swagger docs | No |
| `DATABASE_URL` | `postgresql+asyncpg://...` | Asynchronous Postgres connection string | Yes |
| `GEMINI_API_KEY` | `None` | Google Gemini API key (`MockLLMProvider` available for offline testing) | Optional |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | Default Gemini model used by `GeminiProvider` | No |
| `LLM_PROVIDER` | `gemini` | Active LLM provider (`gemini` or `mock`) | No |
| `GITHUB_TOKEN` | `""` | GitHub Personal Access Token for live PR creation (optional env var) | Optional |
| `CORS_ORIGINS` | `["http://localhost:3000"]` | Allowed frontend origins for CORS headers | No |

---

## 4. Verification & Health Checks

Once running, verify all subsystems:
```bash
# 1. Check Backend Health
curl http://localhost:8000/health

# 2. Check Prometheus Metrics
curl http://localhost:8000/metrics

# 3. Run Agent Verification Tests
python backend/scripts/test_orchestrator.py

# 4. Run Benchmark Evaluation Suite
python backend/scripts/evaluate_agents.py
```
