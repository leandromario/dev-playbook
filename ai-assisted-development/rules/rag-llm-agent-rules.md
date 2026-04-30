# RAG / LLM Rules

## Structure

Separate:

- prompt
- context building
- model call
- response parsing

---

## Example

```python
def generate_answer(context: str, question: str) -> Answer:
    prompt = build_prompt(context, question)
    raw = llm_client.generate(prompt)
    return parse_response(raw)
```
## Rules
- Do not mix prompt logic with business logic
- Always validate model output
- Prefer structured outputs (JSON, Pydantic)
- Avoid relying on LLM for critical deterministic logic
- Allow model/provider replacement

## Logging
- Log prompt size and metadata
- Avoid logging sensitive data

## Anti-pattern
```python
# ❌ wrong
answer = llm.generate(f"Answer this: {question}")
``` 
