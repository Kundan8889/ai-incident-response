# Observability: Logs, Metrics, Traces & Grafana

This document details the Three Pillars of Observability implemented across the platform: **Structured JSON Logging**, **Prometheus Time-Series Metrics**, **OpenTelemetry Distributed Tracing**, and **Grafana Visualization Dashboards**.

---

## 1. The Three Pillars of Observability

| Pillar | Technology | Implementation File | Role in Incident Response |
| :--- | :--- | :--- | :--- |
| **Logs** | Python `logging` + JSON formatter | `backend/app/core/logging.py` | Captures discrete error events, stack traces, and agent audit trails. |
| **Metrics** | Prometheus Client + Instrumentator | `backend/app/main.py` | Tracks quantitative rates: requests/sec, error counts, latency histograms. |
| **Traces** | OpenTelemetry Python SDK | `backend/app/core/telemetry.py` | Tracks request journeys across handlers, database queries, and external APIs. |

---

## 2. Structured JSON Logging (`core/logging.py`)

All backend logs are emitted as structured JSON objects with contextual correlation tags:

```json
{
  "timestamp": "2026-10-31T12:00:00.123Z",
  "level": "ERROR",
  "event": "database_connection_timeout",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "request_id": "req-98213",
  "incident_id": "inc-eval-002",
  "duration_ms": 30002.5,
  "message": "AsyncPG connection pool timeout: failed to acquire connection within 30.0s."
}
```

### Why Structured JSON?
- Eliminates regex parsing overhead for log ingestion engines (Elasticsearch, Datadog).
- Enables the `LogSpecialistAgent` to filter logs deterministically by JSON key (`level`, `event`, `trace_id`).

---

## 3. Prometheus Metrics & Custom Counters (`main.py`)

The platform defines custom incident and throughput metrics:

```python
# Custom Incident Counter
incident_simulation_counter = Counter(
    "simulated_incidents_total",
    "Total count of simulated incident scenarios triggered",
    ["scenario"]
)

# Standard HTTP Metrics
http_requests_total = Counter(
    "http_requests_total",
    "Total HTTP requests processed by endpoint and status code",
    ["method", "path", "status_code"]
)

http_request_duration_seconds = Histogram(
    "http_request_duration_seconds",
    "HTTP request latency in seconds",
    ["method", "path"],
    buckets=(0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0)
)
```

These metrics are scraped periodically by Prometheus at `http://localhost:8000/metrics`.

---

## 4. OpenTelemetry Tracing (`core/telemetry.py`)

Distributed tracing instruments every incoming HTTP request and database operation:

```python
def setup_telemetry(app: FastAPI, engine: AsyncEngine):
    tracer_provider = TracerProvider(
        resource=Resource.create({SERVICE_NAME: "ai-incident-response-backend"})
    )
    trace.set_tracer_provider(tracer_provider)
    
    # Auto-instrument FastAPI
    FastAPIInstrumentor.instrument_app(app, tracer_provider=tracer_provider)
    
    # Auto-instrument SQLAlchemy Database Engine
    SQLAlchemyInstrumentor().instrument(engine=engine.sync_engine)
```

### Trace Context Propagation:
When an order request fails, OpenTelemetry spans record the exact breakdown of time spent:
- `checkout_endpoint`: 30,050 ms
  - `auth_middleware`: 2 ms
  - `sqlalchemy_query`: 30,000 ms (TIMEOUT)
The `TraceSpecialistAgent` reads this span hierarchy via `mcp: get_trace` to prove that the database, not business logic, was the bottleneck.

---

## 5. Grafana Dashboard Integration (`infrastructure/docker-compose.yml`)

Prometheus and Grafana are orchestrated locally via Docker Compose:
- **Prometheus** on `http://localhost:9090`
- **Grafana** on `http://localhost:3001` (Default credentials: `admin` / `admin`)

### Pre-Configured Dashboards:
1. **API Health & Traffic**: Real-time QPS, HTTP 2xx vs 5xx error ratios.
2. **Incident Timeline**: Spike frequency across simulated scenarios (`db_timeout`, `slow_api`, `payment_failure`).
3. **Database Health**: Active connections, pool wait times, query durations.
4. **Agent Diagnostics**: Duration of specialist runs and tool call distributions.
