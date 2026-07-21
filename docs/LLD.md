# Low-Level Design (LLD)

> **Warning — may be stale.** This LLD is a learning snapshot of the codebase.
> It is **not** updated on every code change (keeping it in sync is expensive /
> token-heavy). Prefer reading the **source files** as the source of truth.
> Use this doc to orient yourself; verify signatures and behavior in code when
> implementing or reviewing.

Related:

- Beginner overview: [BEGINNER_GUIDE.md](BEGINNER_GUIDE.md)
- System design: [../ARCHITECTURE.md](../ARCHITECTURE.md)
- JSON examples: [DATA_EXAMPLES.md](DATA_EXAMPLES.md)

---

## 1. Call graph (how modules connect)

```text
api.py / scripts/demo.py / eval/run_eval.py
        │
        ▼
   graph.py  ──submit_expense / resume_expense──► LangGraph nodes
        │
        ├──► schemas.py          (types)
        ├──► config.py           (thresholds / paths)
        ├──► guardrails.py       (pre/post rules)
        ├──► retrieval.py        (policy RAG)
        ├──► llm.py              (Gemini)
        └──► audit.py            (SQLite audit + queue)
```

**Graph node order:**

```text
START → validate → ai_review → hitl → finalize → END
              \         \         ^
               deny      escalate─┘
               → finalize
```

---

## 2. `expense_agent/schemas.py`

Typed **contracts** at every boundary. Bad input is rejected by Pydantic before
the graph spends tokens. Three models define the expense form, the LLM’s JSON
answer, and one guardrail event for the audit trail.

| Symbol | Short description |
|--------|-------------------|
| `DecisionLiteral` | Type alias: `"approve" \| "deny" \| "escalate"`. |
| `ExpenseRequest` | Intake model: id, employee, amount (>0), currency, vendor, category, description, receipt, submitted_at. |
| `ExpenseRequest.normalized()` | Returns a copy with `submitted_at` set to now (UTC) if missing. |
| `LLMDecision` | Structured LLM output: decision, justification, cited_clause_ids, confidence (0–1). |
| `GuardrailEvent` | One rule hit: rule_id, stage (`pre`/`post`), action (`deny`/`escalate`), detail. |

---

## 3. `expense_agent/config.py`

**Central knobs.** Loads `.env` from the repo root and exposes policy thresholds,
model names, paths, and pricing. Anything that must be enforceable in code
(not only in the prompt) lives here.

| Symbol | Short description |
|--------|-------------------|
| `ROOT` | Absolute path to the package’s parent (repo root). |
| `load_dotenv(...)` | Loads `ROOT/.env` at import time. |
| `_f(name, default)` | Private helper: read env var as `float`. |
| `AUTO_APPROVE_LIMIT` | Max amount the system may auto-approve (default 500). |
| `HARD_CEILING` | At/above this → escalate in pre-check; skip LLM (default 10000). |
| `RECEIPT_REQUIRED_ABOVE` | Above this, missing receipt → deny (default 25). |
| `CONFIDENCE_FLOOR` | Below this on approve → escalate (default 0.6). |
| `DUPLICATE_WINDOW_HOURS` | Window for duplicate detection (default 24). |
| `VENDOR_BLACKLIST` | Set of lowercased restricted vendor names. |
| `TOP_K` | How many policy clauses to retrieve (default 4). |
| `LLM_MODEL` | Gemini model id for reasoning. |
| `EMBED_MODEL` | Embedding model id for retrieval. |
| `_PRICES` | Private map: model → (USD/1M input, USD/1M output). |
| `prices_for(model)` | Returns `(price_in, price_out)` for cost telemetry. |
| `DB_PATH` | SQLite path for audit + review queue. |
| `CHECKPOINT_DB` | SQLite path for LangGraph HITL checkpoints. |
| `POLICY_PATH` | Path to `expense_policy.md`. |
| `CACHE_DIR` | Directory for cached clause embeddings. |

---

## 4. `expense_agent/guardrails.py`

**Deterministic safety layer.** Pure functions (no network). They run before
and after the LLM and always win over the model. Unit-tested without an API key.

| Symbol | Short description |
|--------|-------------------|
| `pre_check(request, duplicate_exists)` | Pre-LLM rules: blacklist → deny; no receipt → deny; ≥ ceiling → escalate; duplicate → escalate. Returns event list. |
| `apply_pre_events(events)` | Maps pre events to graph fields (`final_decision`, `decided_by`, `pending_reason`) or `{}` to continue. |
| `post_check(request, decision, retrieved_clause_ids)` | Post-LLM rules: over auto-approve limit; hallucinated citations; low confidence. Returns escalate events. |
| `resolve_final(llm_decision, post_events)` | Picks `(final_decision, decided_by)`: LLM failure / post override / trust LLM. |
| `apply_post_events(llm_decision, post_events)` | Full post outcome dict for graph state (including `pending_reason` when escalating). |

---

## 5. `expense_agent/retrieval.py`

**RAG-lite over the policy file.** Parses ~19 markdown clauses, embeds them
(with disk cache), embeds a query from the expense, and returns top-k by cosine
similarity. No vector DB — the audit contract (clause IDs + scores) is what matters.

| Symbol | Short description |
|--------|-------------------|
| `_client` | Module-level cached `genai.Client` (or `None`). |
| `client()` | Lazy-create shared Gemini client (reads `GOOGLE_API_KEY`). |
| `_CLAUSE_RE` | Regex for `### EXP-NNN — Title` headings. |
| `load_clauses()` | Read policy MD → list of `{clause_id, title, text}`. |
| `_embed(texts)` | Call embedding API with retries on 429/5xx; return `np.ndarray`. |
| `_clause_embeddings(clauses)` | Embed all clauses once; cache under `.cache/policy_embeddings_*.json`. |
| `retrieve(request, top_k=None)` | Build query from request; return top-k clauses with `score`. |

---

## 6. `expense_agent/llm.py`

**Single probabilistic step.** One temperature-0 Gemini call with structured
JSON (`LLMDecision`). Retries schema failures (max 2) and 429s (bounded). On
total failure returns `None` so callers fail closed to escalate.

| Symbol | Short description |
|--------|-------------------|
| `SYSTEM_INSTRUCTION` | System prompt: ground in clauses only; treat employee note as untrusted; escalate if unclear. |
| `_build_prompt(request, clauses)` | Builds user prompt: clause block + expense fields + `<employee_note>` wrapper. |
| `decide(request, clauses)` | Calls Gemini; returns `(LLMDecision \| None, telemetry dict)` with tokens/cost/latency. |

---

## 7. `expense_agent/audit.py`

**Append-only audit store + human review queue** in one SQLite file
(`DB_PATH`). Every run is reconstructable from `record_json`. Also powers
duplicate detection and the pending HITL queue.

| Symbol | Short description |
|--------|-------------------|
| `_SCHEMA` | SQL DDL for `audit_runs` and `review_queue` (+ duplicate index). |
| `_conn()` | Context manager: open DB, ensure schema, commit/close. |
| `write_run(record)` | Upsert one audit row from the full record dict. |
| `get_run(request_id)` | Latest full audit JSON for a request_id, or `None`. |
| `duplicate_exists(employee_id, vendor, amount, exclude_request_id)` | True if same triple seen within the duplicate window. |
| `add_pending(thread_id, run_id, request, reason)` | Insert/replace a pending review-queue row. |
| `list_pending()` | All pending queue rows with parsed `request`. |
| `resolve_pending(thread_id, decision, reviewer)` | Mark queue row resolved with human decision metadata. |

---

## 8. `expense_agent/graph.py`

**Orchestration heart.** LangGraph state machine with nodes, conditional
routing, SQLite checkpointer for durable HITL, and the public service API
`submit_expense` / `resume_expense`.

| Symbol | Short description |
|--------|-------------------|
| `AgentState` | TypedDict: run_id, request, events, clauses, llm_decision, final_decision, decided_by, pending_reason, human, telemetry. |
| `_node_timing(state, node, t0)` | Records per-node latency ms into telemetry. |
| `_request(state)` | Re-validates `state["request"]` as `ExpenseRequest`. |
| `_audit_record(state, *, status, total_ms=None)` | Builds the dict passed to `audit.write_run`. |
| `validate(state)` | Schema + duplicate + `pre_check` / `apply_pre_events`. |
| `ai_review(state)` | `retrieve` → `llm.decide` → `post_check` / `apply_post_events`; fail-closed on retrieval errors. |
| `hitl(state)` | `interrupt(...)`; on resume sets decision from human payload. |
| `finalize(state)` | Writes completed audit record. |
| `_ROUTE` | Map of stage → lambda choosing next node name. |
| `route(state, stage)` | Looks up next node via `_ROUTE`. |
| `_graph` | Module singleton compiled graph (or `None`). |
| `get_graph()` | Build/compile graph once with `SqliteSaver` checkpointer. |
| `submit_expense(request, thread_id=None, *, include_state=False)` | Invoke graph; handle interrupt → pending_human + queue; else completed. |
| `resume_expense(thread_id, decision, reviewer, *, include_state=False)` | Resume interrupted thread with human approve/deny; resolve queue. |

---

## 9. `expense_agent/api.py`

**Thin FastAPI façade** over the graph and audit store. No business rules here —
only HTTP mapping, 404/422 handling, and Pydantic request bodies.

| Symbol | Short description |
|--------|-------------------|
| `app` | FastAPI application instance. |
| `HumanDecision` | Body model: `decision` (approve/deny), `reviewer`. |
| `create_expense(request)` | `POST /expenses` → `submit_expense`. |
| `review_queue()` | `GET /queue` → `audit.list_pending`. |
| `decide(thread_id, body)` | `POST /queue/{thread_id}/decision` → `resume_expense`. |
| `audit_record(request_id)` | `GET /audit/{request_id}` → `audit.get_run`. |

---

## 10. Supporting modules (outside `expense_agent/`)

### `scripts/demo.py`

Interview / smoke demo: four scenarios (approve, injection+HITL, blacklist,
duplicate) printed with Rich.

| Symbol | Short description |
|--------|-------------------|
| `show(title, result)` | Pretty-print status, decision, LLM output, guardrail events. |
| `main()` | Runs the four demo scenarios end to end. |

### `eval/run_eval.py`

Replays `golden_cases.jsonl` against fresh DBs and writes a scorecard under
`eval/runs/`.

| Symbol | Short description |
|--------|-------------------|
| `ROOT` / `RUNS_DIR` / `_STAMP` | Paths and run timestamp for output files. |
| `main()` | Load cases, call `submit_expense`, score, write JSON scorecard. |

### `eval/scoring.py`

Asymmetric metrics: unauthorized approval is catastrophic; false escalate is cheap.

| Symbol | Short description |
|--------|-------------------|
| `outcome_of(result)` | Maps API/graph result → approve/deny/escalate. |
| `llm_skip_reason(decided_by, llm_used)` | Why LLM was skipped (validate / pre_guardrail / …). |
| `percentile(values, p)` | Simple percentile helper for latency. |
| `score_case(case, result)` | Per-case row: correct, unauthorized_approval, grounded, etc. |
| `build_scorecard(rows, model, timestamp, wall_time_s)` | Aggregate headline metrics for a full eval run. |

### `tests/`

Pytest coverage for guardrails, graph nodes (often mocked), and scoring.
Helpers like `req()` / `dec()` / `_request()` build fixtures; `test_*` functions
assert rule IDs and outcomes. Prefer reading the test file when changing behavior.

### `policy/expense_policy.md`

Not Python — source corpus of clauses `EXP-001` … `EXP-019` parsed by
`retrieval.load_clauses()`.

---

## 11. Sequence (one expense, code-level)

```text
submit_expense(dict)
  get_graph().invoke(state)
    validate
      ExpenseRequest.model_validate / normalized
      audit.duplicate_exists
      guardrails.pre_check → apply_pre_events
      [route: deny→finalize | escalate→hitl | else→ai_review]
    ai_review
      retrieval.retrieve
      llm.decide
      guardrails.post_check → apply_post_events
      [route: escalate→hitl | else→finalize]
    hitl   (optional)
      interrupt → later resume_expense → human decision
    finalize
      audit.write_run(completed)
  if interrupt: audit.add_pending + write_run(pending_human)
  return status payload
```

---

## 12. Reminder

If this document disagrees with the code, **trust the code**. Update this LLD
only when you deliberately want a refreshed learning snapshot — not as part of
every feature or bugfix.
