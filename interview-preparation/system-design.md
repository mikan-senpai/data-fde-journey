# Data Platform System Design Interview Guide

## A repeatable approach

1. Clarify functional and non-functional requirements.
2. Estimate data volume, frequency, latency and retention.
3. Identify sources, consumers and data contracts.
4. Draw the high-level architecture.
5. Explain storage layout and data modeling.
6. Design orchestration, retries and idempotency.
7. Cover quality checks, observability and alerting.
8. Address security, privacy and cost.
9. Explain backfills, replay, disaster recovery and trade-offs.

## Topics to practise

- Batch versus streaming ingestion.
- API ingestion with pagination and rate limits.
- CDC and incremental processing.
- Data lake and warehouse/lakehouse boundaries.
- Schema evolution and data contracts.
- Exactly-once claims versus practical idempotent processing.
- Late and out-of-order events.
- Backfill without disrupting current workloads.
- Multi-tenant isolation and access control.
- Data quality SLAs and incident response.

## Design exercises

- Ingest a third-party API every hour into Snowflake.
- Process daily files with schema drift and late arrivals.
- Migrate a large relational database with minimal downtime.
- Build a governed analytics layer for multiple business teams.
- Design a searchable knowledge assistant over internal documents.

Always state assumptions and identify the main failure modes.
