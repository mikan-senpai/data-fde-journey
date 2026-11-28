# SQL Interview Preparation

## Core topics

- INNER, LEFT, RIGHT and FULL OUTER JOIN semantics.
- Duplicate keys and NULL join behavior.
- GROUP BY, HAVING and conditional aggregation.
- CTEs, subqueries and set operations.
- Window functions: OVER, PARTITION BY and ORDER BY.
- ROW_NUMBER, RANK, DENSE_RANK, LAG and LEAD.
- Deduplication and latest-record selection.
- NULL handling, date/time operations and type casting.
- Query plans, pruning, clustering concepts and warehouse cost.

## Practice problems

1. Find the latest record per customer, including deterministic tie-breaking.
2. Identify duplicate business keys and quantify affected rows.
3. Return departments with no employees.
4. Calculate a 7-day rolling total.
5. Compare source and target counts and grouped totals.
6. Detect records that arrived late relative to a watermark.
7. Explain how NULL values affect equality joins and filters.

## Snowflake and dbt topics

- Virtual warehouses and separation of storage/compute.
- Micro-partitions and pruning.
- Stages, file formats and COPY INTO.
- Incremental models and unique keys.
- Tests, sources, snapshots and documentation.
- Query history, warehouse sizing and resource monitors.

For every answer, state assumptions about duplicates, NULLs, ties and time zones.
