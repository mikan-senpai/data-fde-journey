# Project 1 — Enterprise Data Integration Platform

## Objective

Build a production-minded service that ingests data from an external REST API, lands raw data, transforms it for analytics and makes the pipeline observable and recoverable.

## Suggested architecture

1. FastAPI service or scheduled ingestion worker.
2. API client with authentication, pagination, timeouts and bounded retries.
3. S3 raw landing zone with date/source-based partitioning.
4. Snowflake raw and curated layers.
5. dbt transformations and data-quality tests.
6. Structured logs, metrics and an operational runbook.

## Core engineering requirements

- Idempotent ingestion and checkpointing.
- Correct handling of HTTP 429 and transient 5xx responses.
- Secrets stored outside source control.
- Schema validation and malformed-record quarantine.
- Replay/backfill support.
- Least-privilege IAM and clear environment separation.
- Unit and integration tests using mocked API responses.

## Suggested repository modules

```text
app/
  api/
  clients/
  ingestion/
  config/
  tests/
infra/
  terraform/
dbt/
docs/
  architecture.md
  runbook.md
```

## Acceptance criteria

- Re-running a completed ingestion window does not create duplicate business records.
- API failures are retried within configured limits and surfaced clearly.
- Raw inputs can be traced to curated outputs.
- Data-quality failures are visible and actionable.
- A new developer can run the project using the README.

## Stretch goals

Add incremental watermarking, schema-drift alerts, a dead-letter path and a cost/performance comparison of Lambda and Glue.
