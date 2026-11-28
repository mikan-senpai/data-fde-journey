# Project 2 — AI Data Assistant

## Objective

Build an assistant that answers questions over business documentation and approved warehouse metadata, with evidence and controlled access to data.

## Suggested capabilities

- Document ingestion and parsing.
- Chunking, embeddings and vector retrieval.
- Answers grounded in retrieved passages with citations.
- Metadata tools for approved databases, schemas and tables.
- Optional read-only SQL generation and execution behind strict controls.
- Evaluation dataset for answer quality and retrieval quality.

## Safety and access controls

- Allow-list schemas, tables and columns.
- Use a read-only database role.
- Parse and validate generated SQL; reject DDL, DML and multi-statement requests.
- Enforce row limits, query timeouts and cost controls.
- Do not expose secrets or unrestricted metadata.
- Require human approval for sensitive or high-impact operations.
- Log tool calls and decisions without storing unnecessary PII.

## Evaluation

Create a fixed set of representative questions. Track retrieval relevance, citation correctness, answer faithfulness, refusal behavior, latency and token cost.

## Suggested modules

```text
app/
  api/
  retrieval/
  llm/
  tools/
  guardrails/
  evaluation/
tests/
docs/
```

## Acceptance criteria

- Answers cite the retrieved source passages.
- Unknown or unsupported questions are handled honestly.
- Unsafe SQL is rejected before execution.
- Tool permissions and limits are tested.
- Evaluation results and known limitations are documented.

## Stretch goals

Add feedback capture, hybrid search, reranking and tracing across retrieval and tool calls. Introduce an agent framework only when the workflow needs multi-step orchestration.
