# 12-Week Data FDE Roadmap

**Capacity:** 5–7 hours/week; plan around 6.

## Weeks 1–4: Enterprise integration

### Week 1 — Python and backend foundations
Refresh typing, exceptions, logging, packaging and tests. Build FastAPI health and ingestion endpoints with Pydantic and pytest.

**Deliverable:** tested API skeleton.

### Week 2 — APIs and persistence
Implement pagination, authentication, timeouts, HTTP 429 handling, retries, idempotency and checkpoints. Add mocked tests.

**Deliverable:** resilient API client.

### Week 3 — Warehouse and data quality
Design raw, staging and curated layers. Use Snowflake and dbt incremental models. Add uniqueness, null and reconciliation checks.

**Deliverable:** repeatable ELT workflow.

### Week 4 — AWS and end-to-end demo
Add S3 landing, Lambda or Glue where practical, least-privilege IAM, structured logs and an operational runbook.

**Deliverable:** Enterprise Data Integration Platform demo.

## Weeks 5–8: Applied AI

### Week 5 — LLM application foundations
Integrate an LLM API, structured outputs, tool calling, validation and cost/latency logging.

**Deliverable:** tested LLM endpoint.

### Week 6 — Retrieval-augmented generation
Implement document ingestion, chunking, embeddings, retrieval and citations. Evaluate against a fixed question set.

**Deliverable:** RAG prototype.

### Week 7 — Tools and guarded data access
Add metadata tools and guarded read-only SQL. Allow-list schemas/tables, reject unsafe SQL, enforce row limits and timeouts, and add approval gates. Use LangGraph only if multi-step orchestration warrants it.

**Deliverable:** controlled AI data assistant.

### Week 8 — Deployment and reliability
Containerize with Docker, manage configuration safely, add CI, deploy locally or to a small AWS environment, and document threat model and cost assumptions.

**Deliverable:** AI assistant demo. Begin applying to suitable roles.

## Weeks 9–12: Delivery and interviews

### Week 9 — Data platform system design
Cover ingestion, batch and streaming, backfills, schema evolution, idempotency, observability and recovery.

**Deliverable:** two system design write-ups.

### Week 10 — Customer discovery and solution design
Practise requirements discovery, constraints, success metrics, technical proposals and UAT planning.

**Deliverable:** customer-style case study.

### Week 11 — Production readiness
Cover PII, IAM, audit logs, tenant isolation, alerts, runbooks and failure simulations.

**Deliverable:** production-readiness checklist.

### Week 12 — Portfolio and interview readiness
Polish READMEs, diagrams, tests and demos. Practise Python, SQL, system design and customer scenarios.

**Deliverable:** portfolio and application tracker.

## Prioritise

Python service quality, APIs, SQL/dbt, validation, AWS fundamentals, LLM integration, RAG, security and communication.

## Defer unless target job descriptions require them

Advanced Kubernetes/EKS, deep Kafka internals, multi-cloud breadth, model training, elaborate multi-agent systems and certifications.

## Application note

“Remote” does not necessarily mean worldwide. Check country eligibility, work authorisation and customer-site travel requirements for every role.
