# Python Interview Preparation

## Core topics

- Built-in data structures, mutability and complexity.
- Iterators, generators and comprehensions.
- Functions, closures, decorators and context managers.
- Exceptions and custom exception design.
- Type hints, dataclasses and Pydantic validation.
- Modules, packaging, virtual environments and dependency management.
- Logging, configuration and secrets management.
- pytest, fixtures, mocking and test design.
- HTTP clients, pagination, retries, timeouts and rate limiting.
- Async I/O versus threads and processes.

## Data engineering exercises

1. Write a paginated API extractor that handles 429 and 5xx responses.
2. Make ingestion idempotent using a stable business key.
3. Stream a large JSONL file without loading it all into memory.
4. Validate records and route malformed rows to a quarantine file.
5. Write unit tests for retries, pagination and checkpoint recovery.

## Interview prompts

- When would you use a generator instead of returning a list?
- How do you prevent retry storms?
- How would you structure a reusable ingestion package?
- How do you test code that depends on an unreliable external API?
- What belongs in logs, and what must never be logged?

Explain trade-offs and edge cases, not only syntax.
