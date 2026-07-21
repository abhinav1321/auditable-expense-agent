---
name: run-local
description: Run the expense-agent demo or FastAPI server locally. Use when demonstrating or exercising the full pipeline (needs GOOGLE_API_KEY).
disable-model-invocation: false
---

# Run locally

With `.env` containing `GOOGLE_API_KEY`:

```bash
# Four end-to-end scenarios
python -m scripts.demo
# or: make demo

# REST API
uvicorn expense_agent.api:app --reload
# or: make api

# 50-case eval scorecard
python -m eval.run_eval
# or: make eval
```

Payload examples: `docs/DATA_EXAMPLES.md`.
