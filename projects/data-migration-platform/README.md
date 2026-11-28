# Project 3 — Data Migration Platform

## Objective

Design a repeatable migration workflow that moves data between source and target systems while preserving correctness, traceability and recoverability.

## Core workflow

1. Source discovery and profiling.
2. Schema mapping and transformation specification.
3. Extract and stage source data.
4. Transform and load into the target.
5. Reconcile counts, aggregates and business keys.
6. Capture exceptions and support controlled re-runs.
7. Produce a migration report and sign-off evidence.

## Engineering concerns

- Full load versus incremental load.
- Watermarks, CDC concepts and late-arriving records.
- Type conversion, null handling and timezone consistency.
- Schema evolution and backward compatibility.
- Duplicate detection and idempotent writes.
- PII handling, encryption and access control.
- Throughput, parallelism, retry and rollback strategy.

## Deliverables

- Source-to-target mapping document.
- Architecture diagram and decision log.
- Reusable migration job.
- Reconciliation SQL and automated tests.
- Exception report and operational runbook.
- Demo dataset with documented assumptions.

## Acceptance criteria

- Source and target reconciliation is repeatable.
- Every rejected or transformed record is explainable.
- A failed batch can be resumed safely.
- Migration limitations and unresolved exceptions are visible.
