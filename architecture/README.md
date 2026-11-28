# Architecture Notes

Use this folder for diagrams, architecture decision records (ADRs), data contracts and operational design notes.

## Recommended documents

- Enterprise integration: source API → ingestion service → S3 raw → Snowflake → dbt curated models.
- AI assistant: user → API → retrieval → LLM → guarded tools → approved data sources.
- Migration platform: source profiling → extract/stage → transform/load → reconciliation → sign-off.

## Architecture decision record template

### Context
What problem or constraint requires a decision?

### Decision
What option was selected?

### Alternatives
What other options were considered?

### Trade-offs
What are the benefits, costs and operational risks?

### Security and reliability
How are identity, secrets, data protection, retries, observability and recovery handled?

### Status
Proposed / Accepted / Superseded.
