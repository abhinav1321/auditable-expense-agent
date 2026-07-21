---
name: run-tests
description: Run the expense-agent unit tests (pytest, no API key). Use when verifying guardrail or graph changes.
disable-model-invocation: false
---

# Run unit tests

```bash
pytest tests/ -q
# or
make test
```

These cover the deterministic layer and do not require `GOOGLE_API_KEY`.
