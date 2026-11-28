# Forward Deployed Engineer Scenario Preparation

A Data FDE combines engineering delivery with customer discovery, solution design, integration and operational ownership.

## Customer discovery

- What decision or workflow is the customer trying to improve?
- Which systems are authoritative sources?
- What are the data owners, access constraints and compliance requirements?
- What does success mean, and how will it be measured?
- What is the acceptable latency, availability and freshness?

## Scenario 1 — API ingestion is failing

Explain how you would inspect status codes, rate limits, authentication, pagination, retries, checkpoints and logs. Separate transient failures from permanent data or contract errors.

## Scenario 2 — Dashboard numbers do not reconcile

Trace lineage from source to curated model. Check filters, joins, grain, duplicates, NULLs, timezone boundaries and incremental windows. Propose a reproducible reconciliation.

## Scenario 3 — Customer asks for an AI assistant over warehouse data

Clarify user workflows and data permissions. Propose retrieval and metadata discovery, then a guarded read-only query path with allow-lists, limits, auditability and evaluation.

## Scenario 4 — Migration deadline is at risk

Prioritize critical datasets, profile data early, agree on acceptance criteria, surface dependencies and exceptions, and define rollback and sign-off conditions.

## Communication structure

- Restate the business problem.
- Confirm assumptions and constraints.
- Present a simple design.
- Explain risks and trade-offs.
- Define milestones and acceptance criteria.
- Communicate what is known, unknown and blocked.

## Behavioural examples to prepare

Prepare concise STAR stories about debugging a production incident, handling an ambiguous requirement, explaining a technical trade-off, recovering from a failed delivery and collaborating with a customer or stakeholder.
