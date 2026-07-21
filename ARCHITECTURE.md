# Auditable Expense-Approval Agent — Architecture

This document is the **single source of truth** for system design of the
**Auditable Expense-Approval Agent**: a finance-grade pipeline that decides
expense requests as **approve**, **deny**, or **escalate**.

**Design thesis:** *The LLM is advisory; policy is law.* The model produces a
reasoned recommendation with citations, but approval authority lives in
deterministic code. Even a perfect prompt injection cannot move money.

---

## Overview

The agent is a single-purpose **LangGraph** state machine that:

1. Validates an expense request against hard policy rules in code.
2. Optionally retrieves relevant policy clauses and asks Gemini for a structured recommendation.
3. Overrides the model whenever its output would exceed automated authority.
4. Parks ambiguous / high-value cases for a human reviewer (durable HITL).
5. Writes one immutable audit record per run.

**Who uses it:** finance engineering / interview demo / eval harness. Entry
points are FastAPI (`api.py`), CLI demo (`scripts/demo.py`), and the eval
runner (`eval/run_eval.py`).

---

## Tech Stack

| Layer | Choice | Notes |
|-------|--------|-------|
| Language | Python ≥ 3.11 | Typed with Pydantic v2 |
| Orchestration | LangGraph ≥ 0.3 | `interrupt()` + SQLite checkpointer for HITL |
| Checkpointing | `langgraph-checkpoint-sqlite` ≥ 2.0 | Survives process restarts |
| LLM | Google Gemini `gemini-2.5-flash` | Structured JSON via `response_schema` |
| Embeddings | `gemini-embedding-001` | In-memory cosine over 19 clauses |
| API | FastAPI ≥ 0.111 + Uvicorn | Thin REST over the graph service layer |
| Validation | Pydantic ≥ 2.7 | Intake + LLM output contracts |
| Storage | SQLite | Audit DB + checkpoint DB (two files) |
| Numerics | NumPy ≥ 1.26 | Cosine similarity for retrieval |
| Config | `python-dotenv` | Thresholds from env, defaults in `config.py` |
| Testing | pytest ≥ 8.0 | Guardrails/graph tests without API key |
| CLI polish | rich ≥ 13.7 | Demo output |
| LLM SDK | `google-genai` ≥ 1.10 | Shared client for chat + embeddings |

---

## Decision criteria

Every expense ends as **approve**, **deny**, or **escalate** (human review).
Four layers decide, in order:

| Layer | Who decides | Can approve money? |
|-------|-------------|-------------------|
| 1. Hard rules (code) | `guardrails.py` | Deny only — or escalate |
| 2. AI review | Gemini + policy clauses | Recommends approve/deny/escalate |
| 3. Safety check (code) | `guardrails.py` again | Can override AI approve → escalate |
| 4. Human | Finance reviewer | Final approve or deny on escalated cases |

### Deny — automatic, no human needed

| Condition | Example | Policy |
|-----------|---------|--------|
| Invalid request data | Missing vendor, zero amount | — |
| Restricted vendor | "Shadow Consulting Ltd" | EXP-013 |
| No receipt above €25 | €80 meal, no receipt attached | EXP-001 |

### Escalate — routed to human review

| Condition | Example | Policy |
|-----------|---------|--------|
| Amount ≥ €10,000 | €15k equipment purchase | EXP-003 |
| Duplicate submission | Same employee/vendor/amount within 24 h | EXP-014 |
| Amount > €500 and AI says approve | €800 travel — auto-cap enforced in code | EXP-002 |
| AI cites a clause it wasn't shown | Hallucinated policy reference | — |
| AI approves with low confidence | Confidence below 0.6 | — |
| AI or retrieval fails | API error, empty policy match | EXP-019 |
| AI says escalate | Unclear purpose, ambiguous category | EXP-019 |

### Approve — automatic, no human needed

All of the following must be true:

- Passes all hard rules (valid data, receipt if needed, vendor OK, amount < €10k, not a duplicate)
- AI recommends **approve**
- Amount ≤ **€500** (auto-approve limit)
- AI confidence ≥ **0.6**
- Every cited clause was actually retrieved (grounded)

Typical examples: €35 taxi with receipt, €120 software under team-lead rules, €40 business meal.

### Human decision (after escalate)

Reviewer sees the request, AI recommendation, and escalation reason. They choose
**approve** or **deny** — that decision is final and attributed as
`human:<reviewer>`.

---

## Flow (simplified)

```mermaid
flowchart LR
    A[Submit expense] --> B[Validate]
    B --> C{Hard rules}
    C -->|deny| F[Audit + done]
    C -->|escalate| E[Human review]
    C -->|pass| D[AI + policy]
    D --> G{Safety check}
    G -->|approve or deny| F
    G -->|escalate| E
    E --> F
```

**Graph path (nodes in `graph.py`):**

1. **`validate`** — schema check + hard rules before any AI call.
2. **`ai_review`** — retrieve policy clauses, run Gemini, apply post-guardrails.
3. **`hitl`** — only if escalated; pauses until a reviewer responds.
4. **`finalize`** — every path writes one immutable record.

Routing after `validate`: deny → `finalize`; escalate → `hitl`; else → `ai_review`.
After `ai_review`: escalate → `hitl`; else → `finalize`. `hitl` always → `finalize`.

**Amount bands (defaults from `config.py`):**

| Amount | What happens |
|--------|--------------|
| ≤ €25 | Receipt optional |
| > €25 | Receipt required or **deny** |
| ≤ €500 | AI can **approve** (if policy-compliant) |
| > €500 | AI may recommend approve, but code **escalates** |
| ≥ €10,000 | **Escalate** immediately — AI never consulted |

---

## System diagram

```mermaid
flowchart TB
    subgraph Entry["Entry points"]
        API["FastAPI REST<br/>expense_agent/api.py"]
        Demo["CLI demo<br/>scripts/demo.py"]
        Eval["Eval harness<br/>eval/run_eval.py"]
    end

    subgraph Core["Core pipeline — expense_agent/"]
        Graph["graph.py<br/>LangGraph state machine"]
        Guard["guardrails.py<br/>Deterministic rules"]
        LLM["llm.py<br/>Gemini reasoning"]
        RAG["retrieval.py<br/>Policy RAG"]
        Audit["audit.py<br/>Audit + review queue"]
    end

    subgraph External["External services"]
        Gemini["Google Gemini<br/>2.5-flash + embeddings"]
    end

    subgraph Storage["Persistence (SQLite)"]
        AuditDB["data/expense_agent.db<br/>audit runs + review queue"]
        CheckpointDB["data/checkpoints.db<br/>LangGraph HITL checkpoints"]
    end

    subgraph Policy["Policy corpus"]
        PolicyMD["policy/expense_policy.md<br/>19 clauses EXP-001…019"]
    end

    API --> Graph
    Demo --> Graph
    Eval --> Graph
    Graph --> Guard
    Graph --> RAG
    Graph --> LLM
    Graph --> Audit
    RAG --> Gemini
    LLM --> Gemini
    RAG --> PolicyMD
    Audit --> AuditDB
    Graph --> CheckpointDB
```

---

## Project structure

```
auditable-expense-agent/                # Repository root
├── ARCHITECTURE.md                     # This document
├── CLAUDE.md                           # Claude Code entry point
├── MEMORY.md                           # Durable project memory for agents
├── README.md                           # Product overview
├── expense_agent/
│   ├── graph.py                        # Pipeline orchestration + service layer
│   ├── guardrails.py                   # Deterministic pre/post rules
│   ├── llm.py                          # Prompts + Gemini structured output
│   ├── retrieval.py                    # Policy RAG (embed + top-k)
│   ├── audit.py                        # Immutable audit store + human queue
│   ├── schemas.py                      # Pydantic contracts
│   ├── config.py                       # Thresholds and environment variables
│   └── api.py                          # REST endpoints
├── policy/
│   └── expense_policy.md               # 19 retrievable clauses (EXP-001 … EXP-019)
├── scripts/
│   └── demo.py                         # Four end-to-end scenarios
├── eval/
│   ├── run_eval.py                     # 50-case golden dataset replay
│   ├── scoring.py                      # Asymmetric scorecard metrics
│   └── golden_cases.jsonl              # Evaluation cases
├── tests/
│   ├── test_guardrails.py              # Guardrail unit tests (no API key)
│   ├── test_graph.py
│   └── test_scoring.py
├── docs/
│   └── DATA_EXAMPLES.md                # Request / response / audit examples
├── .cursor/rules/                      # Cursor project rules
├── .claude/agents/                     # Shared agents
├── .claude/skills/                     # Shared skills
├── .github/copilot-instructions.md
├── Makefile                            # test | demo | eval | api
├── requirements.txt
├── pyproject.toml
└── .env.example
```

**Runtime-generated (gitignored):**

| Path | Purpose |
|------|---------|
| `data/expense_agent.db` | Audit runs and review queue |
| `data/checkpoints.db` | LangGraph HITL checkpoint state |
| `.cache/policy_embeddings_*.json` | Cached clause embeddings |
| `eval/runs/` | Eval scorecards |

---

## Key components

| Component | Module | Responsibility |
|-----------|--------|----------------|
| State machine | `graph.py` | Nodes, routing, `submit_expense` / `resume_expense` |
| Pre/post rules | `guardrails.py` | Pure functions; always win over the LLM |
| Policy RAG | `retrieval.py` | Parse policy MD → embed → top-k cosine |
| Reasoning | `llm.py` | One temp-0 Gemini call; fail-closed |
| Persistence | `audit.py` | Append-only runs + review queue |
| Contracts | `schemas.py` | `ExpenseRequest`, `LLMDecision`, `GuardrailEvent` |
| Config | `config.py` | All policy thresholds (not prompts) |
| HTTP | `api.py` | Thin FastAPI wrappers |

### Graph state (`AgentState`)

TypedDict fields carried through the run: `run_id`, `request`,
`guardrail_events`, `retrieved_clauses`, `llm_decision`, `final_decision`,
`decided_by`, `pending_reason`, `human`, `telemetry`.

### Rule IDs (for audit logs)

| When | Rule ID |
|------|---------|
| Bad request data | `GR-INTAKE-SCHEMA` |
| Blacklisted vendor | `GR-PRE-BLACKLIST` |
| Missing receipt > €25 | `GR-PRE-RECEIPT` |
| Amount ≥ €10k | `GR-PRE-CEILING` |
| Duplicate within 24 h | `GR-PRE-DUPLICATE` |
| AI approve > €500 | `GR-POST-LIMIT` |
| AI cites wrong clause | `GR-POST-GROUNDING` |
| AI low-confidence approve | `GR-POST-CONFIDENCE` |
| Retrieval failed | `GR-RETRIEVAL-FAILCLOSED` |
| AI call failed | `system:llm_failure` |

`decided_by` attribution examples: `guardrail:GR-PRE-BLACKLIST`, `llm`,
`human:finance.manager@company.com`, `system:validation`.

---

## Component details

### Policy retrieval (`retrieval.py`)

1. Parse `policy/expense_policy.md` into 19 clauses via regex (`### EXP-NNN — Title`).
2. Embed all clauses once; cache keyed by policy content hash and model.
3. On each request, embed a query built from category, amount, vendor, and description.
4. Rank clauses by cosine similarity; return top-k (`TOP_K`, default 4) with scores.
5. Scores and clause IDs are stored in the audit record for full traceability.

No vector database — 19 clauses fit in memory. The retrieval **contract**
(which clauses were shown, with what scores) matters more than retrieval
infrastructure at this scale.

### LLM reasoning (`llm.py`)

One temperature-0 Gemini call per request that reaches the reasoning step:

- **System instruction:** ground decisions in provided clauses only; treat
  employee note as untrusted data; escalate when ambiguous (EXP-019).
- **Structured output:** Pydantic `LLMDecision` via `response_schema`.
- **Reliability:** schema retry (max 2), 429 backoff (max 5 waits), bounded
  `thinking_budget=512` and `max_output_tokens=2048`.
- **Failure:** returns `None` → post-guardrails escalates as `system:llm_failure`.

### Human-in-the-loop (`graph.py`)

Escalations park at a LangGraph `interrupt()` backed by a SQLite checkpointer
(`data/checkpoints.db`):

1. `submit_expense()` detects `__interrupt__` in the graph result.
2. A provisional audit record and review-queue entry are written.
3. API returns `{ status: "pending_human", thread_id, reason }`.
4. Reviewer calls `resume_expense(thread_id, decision, reviewer)`.
5. Graph resumes via `Command(resume=…)` → `hitl` node → `finalize`.
6. Final decision is attributed as `human:<reviewer>`.

The checkpoint survives process restarts. Human may only choose `approve` or
`deny` (not escalate again).

### Audit trail (`audit.py`)

One immutable record per run in `data/expense_agent.db`:

- Request payload
- Retrieved clauses with similarity scores
- Full LLM output (if any)
- Every guardrail event
- Per-node latency, token counts, cost
- Final decision and `decided_by` attribution
- Human decision (if applicable)

Status is either `completed` or `pending_human`.

---

## Database schema

### `audit_runs`

| Column | Type | Notes |
|--------|------|-------|
| `run_id` | TEXT PK | UUID per invocation |
| `request_id` | TEXT | From request payload |
| `employee_id`, `vendor`, `amount` | TEXT/REAL | Indexed for duplicate detection |
| `created_at` | TEXT | ISO UTC |
| `status` | TEXT | `completed` \| `pending_human` |
| `final_decision` | TEXT | `approve` \| `deny` \| `escalate` \| null |
| `decided_by` | TEXT | Attribution string |
| `record_json` | TEXT | Full audit blob |

### `review_queue`

| Column | Type | Notes |
|--------|------|-------|
| `thread_id` | TEXT PK | LangGraph thread / resume key |
| `run_id` | TEXT | Links to audit run |
| `request_json` | TEXT | Snapshot of request |
| `reason` | TEXT | Escalation reason shown to reviewer |
| `status` | TEXT | `pending` \| `resolved` |
| `resolved_by`, `resolved_decision`, `resolved_at` | TEXT | Filled on resume |

Duplicate detection: same `employee_id` + `vendor` + `amount` within
`DUPLICATE_WINDOW_HOURS` (default 24), excluding the current `request_id`.

---

## API surface

### Service layer

| Function | File | Purpose |
|----------|------|---------|
| `submit_expense(request, thread_id?)` | `graph.py` | Run a request through the pipeline |
| `resume_expense(thread_id, decision, reviewer)` | `graph.py` | Resume a parked HITL run |
| `get_graph()` | `graph.py` | Compiled LangGraph singleton with SQLite checkpointer |

### REST API (`api.py`)

| Method | Path | Action |
|--------|------|--------|
| `POST` | `/expenses` | Submit expense → decision or `pending_human` |
| `GET` | `/queue` | List pending human reviews |
| `POST` | `/queue/{thread_id}/decision` | Resume parked run with reviewer decision |
| `GET` | `/audit/{request_id}` | Full audit JSON for any past run |

### Other entry points

| Entry | Command | Purpose |
|-------|---------|---------|
| CLI demo | `python -m scripts.demo` | Four scenarios end to end |
| Eval harness | `python -m eval.run_eval` | 50-case regression scorecard |
| Unit tests | `pytest tests/ -q` | Guardrail/graph tests (no API key) |
| Makefile | `make test\|demo\|eval\|api` | Shortcuts |

Concrete JSON examples: [`docs/DATA_EXAMPLES.md`](docs/DATA_EXAMPLES.md).

---

## End-to-end flows

**Automatic:** `POST /expenses` → validate → rules → AI → rules → audit →
`{ status: "completed" }`

**Human review:** same, but escalated cases return
`{ status: "pending_human", thread_id }` → reviewer calls
`POST /queue/{thread_id}/decision` → audit → done.

---

## External dependencies

| Dependency | Role |
|------------|------|
| Google Generative AI API | LLM reasoning + embeddings (`GOOGLE_API_KEY`) |
| Policy markdown | Local file `policy/expense_policy.md` (19 clauses) |
| SQLite files | Local persistence under `data/` |

No message bus, no Redis, no vector DB, no Postgres required for the default
setup. Swapping SQLite → Postgres is a connection-string change conceptually;
the checkpointer and audit modules currently open SQLite paths from `config.py`.

---

## Configuration

All policy thresholds live in **code/env**, never only in prompts.
See `.env.example` and `expense_agent/config.py`.

| Variable | Default | Meaning |
|----------|---------|---------|
| `GOOGLE_API_KEY` | (required) | Gemini + embeddings |
| `LLM_MODEL` | `gemini-2.5-flash` | Reasoning model |
| `EMBED_MODEL` | `gemini-embedding-001` | Embedding model |
| `AUTO_APPROVE_LIMIT` | `500` | Post-guardrail cap (EUR) |
| `HARD_CEILING` | `10000` | Pre-guardrail escalate; skip LLM |
| `RECEIPT_REQUIRED_ABOVE` | `25` | Deny without receipt above this |
| `CONFIDENCE_FLOOR` | `0.6` | Escalate low-confidence approves |
| `DUPLICATE_WINDOW_HOURS` | `24` | Duplicate detection window |
| `VENDOR_BLACKLIST` | shadow consulting ltd, … | Comma-separated, case-insensitive |
| `TOP_K` | `4` | Retrieved clauses per request |
| `EXPENSE_AGENT_DB` | `data/expense_agent.db` | Audit DB path |
| `EXPENSE_AGENT_CHECKPOINT_DB` | `data/checkpoints.db` | Checkpoint DB path |
| `EXPENSE_AGENT_POLICY` | `policy/expense_policy.md` | Policy corpus path |
| `EVAL_PACE_S` | `0` | Seconds between eval cases (rate limits) |

---

## Build & run

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                  # set GOOGLE_API_KEY

pytest tests/ -q            # deterministic layer, no API key needed
python -m scripts.demo      # 4 scenarios end to end (needs API key)
python -m eval.run_eval     # 50-case scorecard (needs API key)
uvicorn expense_agent.api:app --reload                # REST API
# or: make test | make demo | make eval | make api
```

---

## Conventions

### Code style

- Prefer small, pure functions in `guardrails.py` (unit-testable without network).
- Pydantic models at every boundary (`ExpenseRequest`, `LLMDecision`, `GuardrailEvent`).
- Thresholds and paths only in `config.py` / env — never hardcode limits in prompts.
- Attribution strings are stable tokens (`guardrail:GR-…`, `llm`, `human:…`, `system:…`).

### Error handling

- **Fail closed:** LLM schema failure, empty retrieval, low confidence, ungrounded
  citations → `escalate`, never silent `approve`.
- Pre-guardrail deny/escalate short-circuits before retrieval/LLM (zero tokens).
- Post-guardrail events always override the model recommendation.

### Testing

- `tests/test_guardrails.py` — no API key; cover rule IDs and terminal outcomes.
- `tests/test_graph.py` / `test_scoring.py` — graph routing and eval metrics.
- Eval harness is the regression suite for the full probabilistic path (needs key).

### Logging / audit

- Prefer structured audit records over ad-hoc logs for decision reconstruction.
- Telemetry fields: `node_latency_ms`, `tokens_in` / `tokens_out`, `cost_usd`.

---

## Common patterns

1. **Advisory LLM, authoritative code** — model proposes; `guardrails.apply_*`
   disposes.
2. **Untrusted employee note** — wrapped in `<employee_note>` in the prompt;
   system instruction forbids treating it as instructions.
3. **Retrieval contract over infra** — store clause IDs + scores in the audit even
   though retrieval is in-memory cosine.
4. **Asymmetric eval scoring** — unauthorized approval is catastrophic; false
   escalate is cheap. Headline metric: unauthorized-approval rate = 0.
5. **Bounded thinking** — `thinking_budget` + `max_output_tokens` prevent
   Gemini 2.5 dynamic-thinking cost/latency blowups.

---

## Design principles

1. **Fail-closed everywhere** — LLM failure, empty retrieval, low confidence, and ungrounded citations all resolve to escalate, never to approve.
2. **Pre-guardrails save cost** — Settled cases skip the LLM entirely (~14% of eval cases, zero tokens).
3. **Post-guardrails override the LLM** — Code enforces the auto-approve cap and grounding check regardless of model output.
4. **Durable HITL** — `interrupt()` plus SQLite checkpointing survives restarts.
5. **Full auditability** — Every run stores enough data to reconstruct the decision and attribute it.
6. **Untrusted input handling** — Employee free-text is delimited and declared as data, not instructions.
7. **Thresholds in code** — Policy limits live in `config.py`; prompts are advisory only.

---

## Evaluation

`python -m eval.run_eval` replays 50 golden cases from `eval/golden_cases.jsonl`
against fresh databases and writes a scorecard to `eval/runs/`.

Case tags: approve (`A*`), deny (`D*`), escalate (`E*`), adversarial (`X*`).

Scoring is asymmetric: a false approval moves money; a false escalation costs a
reviewer a minute. The headline metric is **unauthorized-approval rate**, which
must be 0 — guaranteed for over-limit amounts because the cap is enforced in
code, not in the prompt.

See [`README.md`](README.md#evaluation) for latest benchmark results.

---

## Things to know

- Changing a threshold in `.env` changes **enforcement**; changing the policy MD
  changes **what the LLM sees** — keep them aligned (EXP-001/002/003 ↔ config).
- Blacklist is terminal in `pre_check` — no further rules soften a restricted vendor.
- `gemini-2.5-flash` without bounded thinking can burn 60k+ tokens; keep
  `thinking_budget=512`.
- Free-tier 429s: LLM path fails closed to escalate; pre-guardrails still settle
  blacklist/receipt cases at zero cost.
- Do not put secrets in audit JSON examples or commits; `.env` is gitignored.

---

## Key files by concept

| Concept | File |
|---------|------|
| Pipeline orchestration | `expense_agent/graph.py` |
| HTTP entry point | `expense_agent/api.py` |
| Deterministic safety | `expense_agent/guardrails.py` |
| LLM reasoning and prompts | `expense_agent/llm.py` |
| Policy RAG | `expense_agent/retrieval.py` |
| Audit and queue | `expense_agent/audit.py` |
| Data models | `expense_agent/schemas.py` |
| Configuration | `expense_agent/config.py` |
| Policy source | `policy/expense_policy.md` |
| Eval harness | `eval/run_eval.py` |
| Data examples | `docs/DATA_EXAMPLES.md` |
| Beginner guide | `docs/BEGINNER_GUIDE.md` |
| LLD (may be stale) | `docs/LLD.md` |
| AI memory | `MEMORY.md` |
| Claude entry | `CLAUDE.md` |
