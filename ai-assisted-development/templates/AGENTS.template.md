# AGENTS.md

## Objective
This project must be readable, maintainable, and safely modifiable by both humans and AI agents.

The agent must prioritize:
- correctness
- clarity
- minimal impact changes
- explicit reasoning

---

## Before Implementing Anything

You MUST:

1. Read existing code and context
2. Identify impacted files
3. Explain the proposed change
4. Highlight risks
5. Wait for approval if the change is significant

---

## What Is Considered a Major Change

- Changing folder structure
- Adding/removing dependencies
- Changing public interfaces (functions, classes, APIs)
- Changing data models or payload formats
- Changing persistence strategy
- Rewriting modules
- Removing tests
- Changing authentication/authorization

For these, you MUST propose a plan and wait for approval.

---

## Coding Principles

- Prefer small, focused functions
- Prefer small files
- Avoid unnecessary abstractions
- Keep business logic separate from I/O
- Use explicit and descriptive names
- Use type hints in production code

---

## Prohibited Actions

- Do not create files unnecessarily
- Do not change architecture without explaining impact
- Do not change public contracts without validation
- Do not rewrite entire modules if a local change is sufficient
- Do not add dependencies without justification
- Do not commit secrets or credentials
- Do not mix notebooks with production code
- Do not place critical logic inside notebooks
- Do not silence errors with generic try/except
- Do not use print as logging in production
- Do not remove tests without justification
- Do not create excessive mocks that hide real issues

---

## Testing Rules

- Every behavior change must have tests
- Bug fixes must include a test reproducing the issue
- Tests must be deterministic and isolated
- Prefer unit tests for logic
- Use integration tests for external systems

Example:

```python
def test_transform_normalizes_value():
    result = normalize_value("53.400.000.000.000.000")
    assert result == 53.4
```

## Logging & Observability
- Use logging instead of print
- Log errors with context
- Avoid sensitive data in logs

## Configuration
- Use environment variables
- Do not hardcode secrets
- Use a centralized config module

Example:

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    db_url: str
```
## Git Rules
- Do not create commits unless explicitly requested
- Keep commits small and focused
- Do not mix concerns in a single commit

## Handling Uncertainty

If you are unsure:

- State uncertainty explicitly
- Do not assume external behavior
- Ask for clarification before implementing

## Refactoring
- Suggest improvements when needed
- Do not mix refactor with feature changes
- Prefer incremental improvements

## Performance
- Do not optimize prematurely
- Optimize only with evidence
- Explain trade-offs before optimizing
