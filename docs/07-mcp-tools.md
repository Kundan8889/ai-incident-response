# Model Context Protocol (MCP) & Diagnostic Tools Catalog

This document details the platform's implementation of Anthropic's **Model Context Protocol (MCP)**, the standalone tool server (`backend/app/mcp/server.py`), and the full catalog of 8 read-only diagnostic tools.

---

## 1. What is the Model Context Protocol (MCP)?

The **Model Context Protocol** is an open standard designed to connect LLM applications with data sources and execution tools via standardized JSON-RPC protocols.

### Why MCP over Standard Function Calling?
1. **Separation of Concerns**: In traditional setups, tool logic is coupled directly to the LLM agent client. With MCP, the tool server runs as an independent process or decoupled service.
2. **Protocol Agnostic**: Tools defined once in FastMCP can be consumed by Gemini, Claude, OpenAI, or local models without modifying tool code.
3. **Strict Security Boundaries**: Specialist agents are only given credentials and RPC interfaces to safe, read-only tools.

---

## 2. FastMCP Server Implementation (`app/mcp/server.py`)

```python
from mcp.server.fastmcp import FastMCP
from app.mcp.tools.system import get_system_info
from app.mcp.tools.logs import get_logs
from app.mcp.tools.metrics import get_metrics
from app.mcp.tools.trace import get_trace
from app.mcp.tools.db import get_database_health, get_table_stats
from app.mcp.tools.code import search_code
from app.mcp.tools.ci import get_ci_status

mcp = FastMCP("ai-incident-response")

# Register 8 Read-Only Diagnostic Tools
mcp.tool()(get_system_info)
mcp.tool()(get_logs)
mcp.tool()(get_metrics)
mcp.tool()(get_trace)
mcp.tool()(get_database_health)
mcp.tool()(get_table_stats)
mcp.tool()(search_code)
mcp.tool()(get_ci_status)
```

---

## 3. The 8 Diagnostic Tools Catalog

### Tool 1: `get_system_info`
- **Purpose**: Retrieves host environment details (OS, CPU cores, memory utilization, Python version).
- **Input Parameters**: None.
- **Output**: JSON object with `os`, `python_version`, `cpu_count`, `memory_available_gb`.

### Tool 2: `get_logs`
- **Purpose**: Fetches application logs from buffer, filtered by severity or query.
- **Input Parameters**:
  - `limit` (int, default 50): Maximum lines to return.
  - `severity` (str, optional): `"ERROR"`, `"CRITICAL"`, `"WARNING"`, `"INFO"`.
  - `query` (str, optional): Substring filter (e.g. `"NoneType"`, `"timeout"`).
- **Sample Invocation**: `get_logs(severity="ERROR", limit=5)`
- **Sample Return**:
  ```json
  {
    "total_logs": 2,
    "logs": [
      {"timestamp": "2026-10-31T12:00:01Z", "level": "ERROR", "message": "TypeError: 'NoneType' object has no attribute 'startswith' in auth guard", "service": "auth-service"}
    ]
  }
  ```

### Tool 3: `get_metrics`
- **Purpose**: Queries Prometheus metric snapshots for error rates, request throughput, and latency.
- **Input Parameters**:
  - `metric_name` (str): e.g. `"http_requests_total"`, `"simulated_incidents_total"`.
- **Sample Return**:
  ```json
  {"metric": "http_requests_total", "values": [{"status": "500", "count": 142}]}
  ```

### Tool 4: `get_trace`
- **Purpose**: Retrieves OpenTelemetry distributed trace spans for a given `trace_id` or recent failed requests.
- **Input Parameters**:
  - `trace_id` (str, optional): Target span root.
- **Sample Return**:
  ```json
  {
    "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
    "spans": [
      {"name": "checkout_endpoint", "duration_ms": 15200.4, "status": "ERROR"}
    ]
  }
  ```

### Tool 5: `get_database_health`
- **Purpose**: Checks PostgreSQL database connectivity, connection pool stats, and pool utilization.
- **Input Parameters**: None.
- **Sample Return**:
  ```json
  {
    "status": "connected",
    "pool_size": 10,
    "checked_out_connections": 10,
    "overflow_connections": 5,
    "pool_utilization": "100%",
    "active_queries": 15
  }
  ```

### Tool 6: `get_table_stats`
- **Purpose**: Queries row counts and storage metrics for database tables (`orders`, `payments`).
- **Input Parameters**:
  - `table_name` (str): e.g. `"orders"` or `"payments"`.
- **Sample Return**:
  ```json
  {"table": "orders", "row_count": 1420, "index_size_kb": 128}
  ```

### Tool 7: `search_code`
- **Purpose**: Performs AST and text search across the repository codebase.
- **Input Parameters**:
  - `query` (str): Function name, class, or keyword to locate.
  - `file_pattern` (str, default `"*.py"`): File glob filter.
- **Sample Return**:
  ```json
  {
    "matches": [
      {"file": "backend/app/services/order_service.py", "line": 42, "content": "if auth_header.startswith('Bearer '):"}
    ]
  }
  ```

### Tool 8: `get_ci_status`
- **Purpose**: Queries recent CI/CD build runs, test results, and deployment states.
- **Input Parameters**: None.
- **Sample Return**:
  ```json
  {"latest_build": "build-892", "status": "passed", "commit": "a1b2c3d"}
  ```

---

## 4. Security Matrix: Read-Only Tool Enforcement

| Tool Name | Operation Type | Can Mutate Disk? | Can Mutate DB? | Guardrail Policy |
| :--- | :--- | :--- | :--- | :--- |
| `get_system_info` | Read-only | No | No | Safe standard telemetry |
| `get_logs` | Read-only | No | No | Sanitize input query strings |
| `get_metrics` | Read-only | No | No | Read-only scrape |
| `get_trace` | Read-only | No | No | Read-only span fetch |
| `get_database_health` | Read-only | No | No | Read-only pool inspection |
| `get_table_stats` | Read-only | No | No | Allowlisted table names only |
| `search_code` | Read-only | No | No | Path traversal blocked (no `../`) |
| `get_ci_status` | Read-only | No | No | Read-only status report |
