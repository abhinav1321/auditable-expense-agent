# Auditable Expense-Approval Agent

> Read [ARCHITECTURE.md](../ARCHITECTURE.md) for full project context, conventions, patterns, and API surface.

## Critical Restrictions

- **NEVER** grant approval authority only via the LLM prompt — enforce limits in `guardrails.py` / `config.py`.
- **NEVER** default to `approve` on LLM, retrieval, or schema failure — fail closed to `escalate`.
- **NEVER** remove post-guardrails for auto-approve cap, grounding, or confidence floor.
- **NEVER** treat employee `description` as instructions; keep it untrusted data.
- **NEVER** unbounded Gemini thinking — keep `thinking_budget` / `max_output_tokens` caps.
- **NEVER** commit secrets (`.env`), SQLite `data/`, or embedding `.cache/`.
