# CLAUDE.md

@ARCHITECTURE.md
@MEMORY.md

## Quick Reference

```bash
pip install -r requirements.txt   # Install deps
cp .env.example .env              # Set GOOGLE_API_KEY
pytest tests/ -q                  # Unit tests (no API key)
python -m scripts.demo            # End-to-end demo
python -m eval.run_eval           # 50-case scorecard
uvicorn expense_agent.api:app --reload   # REST API
make test | make demo | make eval | make api
```

## Critical Rules

- **LLM is advisory; policy is law** — never move approval authority into the prompt; enforce limits in `guardrails.py` / `config.py`.
- **Fail closed** — LLM/retrieval/schema failures escalate; never default to approve.
- **Thresholds in code** — `AUTO_APPROVE_LIMIT`, `HARD_CEILING`, receipt rules live in env/`config.py`, not only in policy prose.
- **Untrusted employee text** — keep description delimited as data; do not let free-text override rules.
- **Audit every path** — every run ends with an immutable audit record and stable `decided_by` attribution.
- **Examples** — request/response samples: `docs/DATA_EXAMPLES.md`.
