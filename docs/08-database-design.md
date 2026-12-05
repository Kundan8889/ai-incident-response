# Database Architecture & Relational Data Models

The platform uses **PostgreSQL 16** via **SQLAlchemy 2.0** declarative asynchronous ORM mappings (`Mapped[]` / `mapped_column`) and **asyncpg** connection pooling. This document details the relational schema, Entity-Relationship diagram, transaction flow, indexing strategy, connection pool settings, and read-only MCP database diagnostics.

---

## 1. Entity-Relationship (ER) Diagram

Every simulated e-commerce checkout creates an **Order** record, which can have zero or more **Payment** attempts (1-to-Many relationship with cascading deletes).

```mermaid
erDiagram
    ORDERS ||--o{ PAYMENTS : "1-to-many (CASCADE)"

    ORDERS {
        varchar(36) id PK "ord_xxxxxxxxxxxx"
        varchar(64) customer_id "NOT NULL, INDEXED"
        float amount "NOT NULL"
        varchar(3) currency "Default: USD"
        varchar(32) status "PENDING | PAID | FAILED (INDEXED)"
        text items_json "JSON array of items"
        text error_message "Nullable failure details"
        timestamptz created_at "UTC timestamp"
        timestamptz updated_at "UTC auto-updated"
    }

    PAYMENTS {
        varchar(36) id PK "pay_xxxxxxxxxxxx"
        varchar(36) order_id FK "REFERENCES orders(id) ON DELETE CASCADE, INDEXED"
        float amount "NOT NULL"
        varchar(3) currency "Default: USD"
        varchar(32) status "PENDING | SUCCESS | FAILED (INDEXED)"
        varchar(32) provider "Default: mock_stripe"
        varchar(64) transaction_id "Nullable txn_xxx reference"
        text error_message "Nullable gateway error"
        timestamptz created_at "UTC timestamp"
        timestamptz updated_at "UTC auto-updated"
    }
```

---

## 2. Tables, Columns, Constraints & Indexes

### A. `orders` Table (`backend/app/models/order.py`)

| Column | SQL / Python Type | Constraints & Defaults | Index | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String(36)` | `PRIMARY KEY`, default `"ord_" + uuid.uuid4().hex[:12]` | PK | Unique order identifier |
| `customer_id` | `String(64)` | `NOT NULL` | `idx` | Customer reference for lookup |
| `amount` | `Float` | `NOT NULL` | - | Total order cost (`sum(price * quantity)`) |
| `currency` | `String(3)` | `NOT NULL`, default `"USD"` | - | ISO currency code |
| `status` | `String(32)` | `NOT NULL`, default `"PENDING"` | `idx` | Order lifecycle state (`PENDING`, `PAID`, `FAILED`) |
| `items_json` | `Text` | `NOT NULL`, default `"[]"` | - | JSON-serialized order items payload |
| `error_message` | `Text` | `NULL` | - | Stores payment/HTTP failure details on `FAILED` |
| `created_at` | `DateTime(timezone=True)` | `NOT NULL`, UTC `now()` | - | Record creation time |
| `updated_at` | `DateTime(timezone=True)` | `NOT NULL`, UTC `now()` on insert & update | - | Last update timestamp |

**Relationship**: `payments: Mapped[list["Payment"]] = relationship("Payment", back_populates="order", cascade="all, delete-orphan")`

### B. `payments` Table (`backend/app/models/payment.py`)

| Column | SQL / Python Type | Constraints & Defaults | Index | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String(36)` | `PRIMARY KEY`, default `"pay_" + uuid.uuid4().hex[:12]` | PK | Unique payment attempt identifier |
| `order_id` | `String(36)` | `FOREIGN KEY (orders.id) ON DELETE CASCADE`, `NOT NULL` | `idx` | Links payment attempt to parent order |
| `amount` | `Float` | `NOT NULL` | - | Payment amount charged |
| `currency` | `String(3)` | `NOT NULL`, default `"USD"` | - | ISO currency code |
| `status` | `String(32)` | `NOT NULL`, default `"PENDING"` | `idx` | Payment status (`PENDING`, `SUCCESS`, `FAILED`) |
| `provider` | `String(32)` | `NOT NULL`, default `"mock_stripe"` | - | Simulated gateway provider name |
| `transaction_id` | `String(64)` | `NULL` | - | `"txn_" + uuid.uuid4().hex[:16]` on success |
| `error_message` | `Text` | `NULL` | - | Stores `502 Bad Gateway` reason on failure |
| `created_at` | `DateTime(timezone=True)` | `NOT NULL`, UTC `now()` | - | Payment initiation timestamp |
| `updated_at` | `DateTime(timezone=True)` | `NOT NULL`, UTC `now()` on insert & update | - | Last update timestamp |

**Relationship**: `order: Mapped["Order"] = relationship("Order", back_populates="payments")`

---

## 3. Order & Payment Transaction Flow (`order_service.py` & `payment_service.py`)

```mermaid
sequenceDiagram
    autonumber
    participant Client as API Caller (/api/v1/orders)
    participant OrderSvc as OrderService
    participant Sim as IncidentSimulator
    participant PaySvc as PaymentService
    participant DB as PostgreSQL (orders, payments)

    Client->>OrderSvc: create_order(customer_id, items, auto_pay=true)
    OrderSvc->>Sim: check_slow_api() & check_db_timeout()
    Note over OrderSvc,DB: If db_timeout active -> raises simulated 503/504
    OrderSvc->>DB: INSERT INTO orders (status='PENDING')
    DB-->>OrderSvc: Order(id='ord_...')

    alt auto_pay == true
        OrderSvc->>PaySvc: process_payment(order_id, amount)
        PaySvc->>Sim: is_payment_failure_active()
        alt Payment Failure Simulation Active
            PaySvc->>DB: INSERT INTO payments (status='FAILED', provider='mock_stripe')
            PaySvc-->>OrderSvc: Raises HTTPException(502 PaymentGatewayError)
            OrderSvc->>DB: UPDATE orders SET status='FAILED', error_message=...
            OrderSvc-->>Client: 502 Bad Gateway
        else Normal Operation
            PaySvc->>DB: INSERT INTO payments (status='SUCCESS', transaction_id='txn_...')
            PaySvc-->>OrderSvc: Payment Record
            OrderSvc->>DB: UPDATE orders SET status='PAID'
            OrderSvc-->>Client: 201 Created (OrderResponse)
        end
    end
```

---

## 4. Connection Pooling & Async Engine (`backend/app/db/session.py`)

The application configures SQLAlchemy 2.0's `create_async_engine` using the binary `asyncpg` driver (`settings.DATABASE_URL` in `backend/app/core/config.py`, defaulting to `postgresql+asyncpg://postgres@localhost:5432/incident_response_db`):

```python
engine = create_async_engine(
    settings.DATABASE_URL,
    echo=False,
    future=True,
    pool_pre_ping=True,
    pool_size=10,
    max_overflow=20,
)

AsyncSessionLocal = async_sessionmaker(
    bind=engine,
    class_=AsyncSession,
    expire_on_commit=False,
    autoflush=False,
)
```

### Key Configuration Choices:
- **`pool_pre_ping=True`**: Validates each connection before checkout so stale/dropped database sockets are recycled automatically instead of failing user requests.
- **`pool_size=10, max_overflow=20`**: Keeps 10 warm connections open and allows up to 20 temporary burst connections during traffic spikes.
- **`get_db()` Dependency**: Yields an `AsyncSession` per HTTP request, rolls back automatically if an exception occurs, and closes the session in `finally`.
- **Startup Schema Verification**: In `backend/app/main.py` (`lifespan`), `Base.metadata.create_all` ensures tables exist cleanly at startup (and `scripts/init_db.py` supports explicit initialization).

---

## 5. Read-Only Database Diagnostics via MCP (`backend/app/mcp/tools/db.py`)

AI agents **never execute arbitrary SQL**. Instead, the `DatabaseInvestigationAgent` (`database_agent`) is restricted to two pre-written, read-only MCP functions:

1. **`get_database_health()`**:
   - Executes `SELECT version();` and measures ping `latency_ms`.
   - Scrubs credentials via `_get_safe_db_info()` (only returns `database_type`, `host`, `port`, `database_name` — passwords are never exposed).
2. **`get_table_stats()`**:
   - Executes fixed aggregation queries:
     - `SELECT COUNT(*) FROM orders;` & `SELECT status, COUNT(*) FROM orders GROUP BY status;`
     - `SELECT COUNT(*) FROM payments;` & `SELECT status, COUNT(*) FROM payments GROUP BY status;` & `SELECT provider, COUNT(*) FROM payments GROUP BY provider;`
   - Helps agents quickly detect surging `FAILED` orders/payments during an outage.

---

## 6. Current Persistence Scope

- **Stored in PostgreSQL**: Transactional e-commerce domain records (`orders` and `payments` tables).
- **Stored In-Memory**: Active incident simulation toggles (`IncidentSimulator.state`) and multi-agent investigation states (`_ACTIVE_INVESTIGATION_STATES` in `backend/app/api/v1/incidents.py`). Persisting investigation dossiers and approval audit logs to PostgreSQL is planned as part of the Phase 3 roadmap (see [Limitations & Future Work](20-project-limitations-and-future-work.md)).
