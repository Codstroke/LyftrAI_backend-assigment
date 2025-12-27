# Lyftr Messaging Intake Service

A compact FastAPI backend that authenticates inbound webhooks, stores SMS-style messages in SQLite, and exposes recruiter-friendly APIs and metrics. Everything (app, database, metrics, web docs) runs out of a single Docker container so reviewers can spin it up quickly.

## Why this project stands out

- Signed webhook ingestion with idempotent inserts so duplicate deliveries never pollute analytics
- Queryable message log with pagination, sender filtering, time slicing, and full text search
- Realtime stats endpoint for dashboards plus Prometheus-style metrics for ops
- Deterministic SQLite persistence that travels with the container volume, no external DB needed
- Thorough test coverage of the webhook, listing, and stats flows to showcase reliability

## System sketch

```
Provider -> /webhook (HMAC + Pydantic validation)
        -> SQLite storage (app/storage.py)
Recruiter -> /messages, /stats, /metrics, docs
```

The server boots through `app.main:create_app`, wires a single database connection, attaches structured logging middleware, and exposes FastAPI routers. Requests are logged with per-request IDs and mirrored to the custom `MetricsRegistry` for later scraping.

## Code structure

```
app/
  config.py         # Env-driven settings cached for speed
  logging_utils.py  # JSON logging + middleware level metrics
  main.py           # FastAPI wiring and request handlers
  metrics.py        # In-memory counters rendered as Prometheus text
  models.py         # Pydantic model for webhook payloads
  storage.py        # SQLite helper with filters and aggregates
tests/
  test_webhook.py   # Signature checks + idempotency
  test_messages.py  # Listing, filtering, pagination
  test_stats.py     # Aggregate calculations + readiness guard
Dockerfile          # uvicorn-based image (python:3.11-slim)
docker-compose.yml  # API service with persistent /data volume
Makefile            # Helper targets for compose + pytest
```

## Configuration knobs

| Variable         | Purpose                                                                 | Default          |
| ---------------- | ----------------------------------------------------------------------- | ---------------- |
| `DATABASE_URL`   | SQLite URL pointing to the `.db` file. Supports Windows friendly paths. | required         |
| `WEBHOOK_SECRET` | Shared secret used to HMAC every webhook body.                          | required in prod |
| `LOG_LEVEL`      | Logging level for structured middleware logs.                           | `INFO`           |

## Data layer

- Storage is handled by `app.storage.Database`
- Tables are created on startup via `init_db()` and live under `/data` inside the container
- Records capture `message_id`, direction, timestamps, optional text, and creation audit fields
- The `stats()` helper precomputes totals, unique senders, min/max timestamps, and top senders

## API reference

| Method | Path            | Summary                                                                 |
| ------ | --------------- | ----------------------------------------------------------------------- |
| GET    | `/`             | Friendly landing payload pointing to docs and health probes             |
| GET    | `/health/live`  | Basic liveness check                                                    |
| GET    | `/health/ready` | Verifies SQLite is reachable and `WEBHOOK_SECRET` is set                |
| POST   | `/webhook`      | Validates HMAC + schema, inserts or ignores duplicates                  |
| GET    | `/messages`     | Lists messages with `limit`, `offset`, `from`, `since`, and `q` filters |
| GET    | `/stats`        | Aggregated counts and per-sender breakdown                              |
| GET    | `/metrics`      | Prometheus exposition of HTTP, webhook, and latency counters            |

### Webhook contract

Sample payload:

```json
{
  "message_id": "msg-123",
  "from": "+12025550123",
  "to": "+12025550999",
  "ts": "2024-03-01T12:00:00Z",
  "text": "Lyftr demo ping"
}
```

Headers must include `X-Signature` containing `hex(hmac_sha256(WEBHOOK_SECRET, raw_body))`. Invalid or missing signatures return `401` and increment the `invalid_signature` metric bucket.

### Messages endpoint

`GET /messages?limit=20&offset=0&from=+12025550123&since=2024-03-01T00:00:00Z&q=demo`
returns paginated data plus total count for recruiter dashboards.

## Observability

- `RequestLoggerMiddleware` adds UUID request IDs, JSON lines, timing, and contextual fields like `message_id` and webhook result
- `MetricsRegistry` keeps in-memory counters and latency stats, exposed in Prometheus text format via `/metrics`

## Local development workflow

1. Create a virtual environment and install deps
   ```bash
   python -m venv .venv
   .venv/Scripts/activate  # Windows
   pip install -r requirements.txt  # if you freeze deps
   pip install fastapi uvicorn[standard] pytest
   ```
2. Export env vars
   ```bash
   set DATABASE_URL=sqlite:///./local.db
   set WEBHOOK_SECRET=devsecret
   set LOG_LEVEL=DEBUG
   ```
3. Launch the app
   ```bash
   uvicorn app.main:app --reload
   ```
4. Visit `http://127.0.0.1:8000/docs` for Swagger.

## Docker and docker compose

- `docker compose up -d --build` (or `make up`) builds the image, runs `uvicorn`, mounts a named volume `api-data` at `/data`, and forwards port 8000
- Environment variables are injected from your shell. Update `.env` or inline values before running compose
- `docker compose logs -f api` (or `make logs`) tail structured logs
- `docker compose down -v` (or `make down`) stops the service and clears the volume when you want a fresh database

## Testing story

Run `pytest` locally or through `make test`. The suite spins up a temp SQLite file, injects secrets, and validates:

- `/webhook` rejects bad signatures and stays idempotent
- `/messages` pagination, filtering, and text search
- `/stats` aggregates and readiness behavior when secrets are missing

## Recruiter notes

I implemented every module end-to-end: FastAPI wiring, storage layer, metrics, structured logging, Docker packaging, and the regression tests. Focus areas included defensive validation, consistent UTC handling, and ensuring the developer experience is only a single `docker compose up` away.
