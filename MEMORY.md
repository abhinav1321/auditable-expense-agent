# MEMORY.md

Durable project memory for AI agents working on the **Auditable Expense-Approval
Agent**. Prefer this file for stable facts; prefer `ARCHITECTURE.md` for full
design detail.

## What this repo is

- Product: LangGraph expense-approval agent (approve / deny / escalate)
- Thesis: **LLM recommends; deterministic guardrails decide**
- Repo root = runnable app (`expense_agent/`, `policy/`, `eval/`, `tests/`)

## Layout

| Path | Role |
|------|------|
| `ARCHITECTURE.md`, `CLAUDE.md`, `MEMORY.md`, `README.md` | Design + AI entry docs |
| `expense_agent/` | Application package |
| `docs/DATA_EXAMPLES.md` | JSON request/response examples |
| `.cursor/`, `.claude/`, `.github/` | Tool-specific AI config |

## Hard constraints (never violate)

1. Auto-approve only when amount ≤ `AUTO_APPROVE_LIMIT` (default €500) **and**
   post-guardrails pass (grounding + confidence).
2. Amount ≥ `HARD_CEILING` (default €10k) → escalate in pre-guardrails; **skip LLM**.
3. Missing receipt above `RECEIPT_REQUIRED_ABOVE` (default €25) → **deny**.
4. Blacklisted vendor → **deny** (terminal in `pre_check`).
5. Failures (LLM, retrieval, low confidence, hallucinated clause IDs) → **escalate**, never approve.
6. Bound Gemini thinking (`thinking_budget=512`, `max_output_tokens=2048`).

## Key modules

| Need | Open |
|------|------|
| Pipeline / HITL | `expense_agent/graph.py` |
| Rules | `expense_agent/guardrails.py` |
| Thresholds | `expense_agent/config.py` |
| Schemas | `expense_agent/schemas.py` |
| Policy text | `policy/expense_policy.md` |
| Golden cases | `eval/golden_cases.jsonl` |

## Eval facts worth remembering

- 50 golden cases: approve / deny / escalate / adversarial (`A*`, `D*`, `E*`, `X*`).
- Headline metric: **unauthorized-approval rate must be 0**.
- Pre-guardrails can settle ~14% of cases with zero LLM spend.
- Asymmetric scoring: false approve ≫ false escalate in severity.

## Working tips

- Unit tests: `pytest tests/ -q` (no API key).
- Demo / eval / API need `GOOGLE_API_KEY` in `.env`.
- Do not commit `.env`, `data/`, `.cache/`, or `eval/runs/`.
- When changing policy numbers in markdown, update matching env defaults and
  guardrail tests so code and prose stay aligned.
- **Do not refresh `docs/LLD.md` on every change** — it is a learning snapshot
  with an explicit stale warning; prefer updating code + ARCHITECTURE only when needed.

## Session notes

_Add short dated bullets here when a session discovers non-obvious facts worth
keeping. Prefer appending; do not duplicate ARCHITECTURE.md._
