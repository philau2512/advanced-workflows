---
description: 🧭 Cursor-native phased planning. Grounds every path in real files, then publishes exactly ONE plan into the Cursor plan UI: each phase becomes a checklist item carrying full implementation contracts, and live progress ticks update it in place.
argument-hint: "[feature or task]"
---

# /plan-cursor - Phased Planning for the Cursor Plan UI

$ARGUMENTS

---

## 🎯 Purpose

Produce a grounded, implementation-ready plan whose **only artifact is the Cursor plan UI**: one plan, one checklist, one item per phase, with real engineering depth inside each phase section. No `plans/` folder, no phase files, no flags — the request text alone decides depth.

> **IRON INVARIANTS:**
> 1. **ZERO HALLUCINATED PATHS:** Every file, model, class and function cited must be read during Stage 1 before it enters the plan.
> 2. **THE PLAN UI IS THE DELIVERABLE:** Exactly one `CreatePlan` call publishes the plan. Nothing is written to the repository during planning.
> 3. **PHASES ARE THE CHECKLIST:** Every phase is one checklist item with a stable id `phase-NN-<slug>`, matching its `## Phase NN — <Title>` heading 1:1.
> 4. **CONTRACT DEPTH, NOT PROSE DEPTH:** A phase earns its space with signatures, types, file lists, a verify command and a rollback line. Paragraphs of intent earn nothing and are cut first.
> 5. **ATOMIC, TESTABLE PHASES:** Each phase leaves the repo working, declares its own verification command, and tags file ownership `[NEW]` / `[MODIFY]` / `[DELETE]`.
> 6. **BUDGET-AWARE PUBLISHING:** The payload must fit the model's *remaining* output budget, which shrinks as the conversation grows. When it does not fit, split phases or compress into tables — never drop required elements.
> 7. **TICKS ARE THE ONLY PROGRESS CHANNEL:** Status changes go through `TodoWrite merge=true`; the plan is never re-published.

---

## ⚙️ Usage

```text
/plan-cursor <feature description or technical task>
```

There are no flags. If `$ARGUMENTS` is empty or the request has two plausible readings, ask **one** clarifying question, then run the protocol — never guess scope silently.

---

## 🔬 3-Stage Protocol

### Stage 1 — Ground in codebase reality

- Inspect with search tools (`fast_context_search`, `grep_search`, symbol lookup) before writing a single line of the plan.
- Pin down the real entry points, models, services, handlers and their exact paths.
- Enumerate every call-site for anything whose signature changes, so the blast radius is known, not assumed.
- Locate the test files that exist and the command that actually runs them in this repo (read `Taskfile.yml` / `package.json` / `pytest.ini` rather than inventing one).
- Record what is already implemented, so the plan does not re-plan existing work.

### Stage 2 — Compose the plan

- Decompose into **3 to 6 sequential phases**, each independently testable and each delivering one observable thing.
- Typical shape (adapt, never force): Foundation & Contracts → Core Domain Logic → Integration & Presentation → Verification & Polish.
- Write each phase section against the **Phase Section Spec** below; an element that does not apply gets an explicit `None — <reason>`, not silence.
- Compress prose, not structure: prefer one table row over three sentences.
- Draft the checklist items last, so ids and headings are copied, not remembered.

### Stage 3 — Self-check, then publish

Run the **Completeness Gate** (8 checks) at the bottom of this file, then call `CreatePlan`. Confirm the tool result reads `create plan success uri=…`; an error or an empty uri means the plan does **not** exist and must be resent, corrected.

---

## 📨 Publish Contract (`CreatePlan`)

```jsonc
{
  "name": "<feature-slug>",                       // e.g. "fleet-cost-hub"
  "overview": "<one sentence describing the delivered outcome>",
  "plan": "<the markdown body built from the spec below>",
  "todos": [
    { "id": "phase-01-foundation",   "content": "Phase 1: Foundation & Contracts",    "status": "pending" },
    { "id": "phase-02-domain-logic", "content": "Phase 2: Core Domain Logic",         "status": "pending" },
    { "id": "phase-03-integration",  "content": "Phase 3: Integration & Presentation","status": "pending" },
    { "id": "phase-04-verification", "content": "Phase 4: Verification & Rollback",   "status": "pending" }
  ]
}
```

**Hard rules — each comes from how this call is really consumed, not from taste:**

- `plan`, `overview` and `todos` are all required and `todos` must hold at least one item. An empty call is rejected outright and leaves the conversation believing a plan exists.
- Only `name`, `overview`, `plan`, `todos` are available. `phases` and `is_project` are **not** exposed by the tool schema — sending them yields a plan the UI ignores.
- Checklist ids must be exactly `phase-NN-<slug>` and must match the body headings. Progress is matched **by id** and fails **silently** on mismatch: no error, just an unticked list.
- Statuses are `pending` | `in_progress` | `completed` | `cancelled` (underscores, never hyphens).
- Call `CreatePlan` **once**. A second call resets ticks already in flight and drops the plan `name`. If scope changes mid-run, adjust in conversation and keep ticking — do not republish.

### Payload budget (grounded, not a style limit)

The whole argument is emitted inside **one model response**, and the backend applies no size cap of its own, so the limit is the provider's output budget:

| Quantity | Value | Source |
| :--- | :--- | :--- |
| Default output budget | `65536` tokens | `providerDefaultMaxOutputTokens` |
| Safety margin subtracted | `1024` tokens | `providerOutputSafetyTokens` |
| Effective budget, late session | `contextWindow − promptTokens − 1024` | dynamic |

Working rule: keep the entire `CreatePlan` call under **~4K tokens** (roughly 300–400 markdown lines). Early in a session that is trivial; after a long session the remaining budget can drop below 10K tokens, and a cut response loses the **whole plan**, not a paragraph. If the plan genuinely needs more, split it into two plans by area rather than one oversized call.

---

## 📐 Phase Section Spec (the depth requirement)

Every `## Phase NN — <Title>` section must contain these seven elements, in this order. This is what replaced the old per-phase files, so it is the actual depth bar:

| # | Element | Minimum content | Cuttable? |
| :-: | :--- | :--- | :---: |
| 1 | **Deliverable** | One observable thing (applied migration, exported type, passing endpoint) | No |
| 2 | **Files** | Every touched path with `[NEW]`/`[MODIFY]`/`[DELETE]` and a one-line purpose | No |
| 3 | **Contract** | Real signatures / struct or interface shapes / schema diff for what this phase introduces | No |
| 4 | **Steps** | 3–7 ordered actions, each naming the symbol or file it changes, with edge-case notes | No |
| 5 | **Verify** | The exact runnable command **plus** the expected result | No |
| 6 | **Risk & Rollback** | The failure mode most likely in this phase, and the command/step that undoes it | No |
| 7 | **Depends on** | Prior phase ids, or `None` | No |

Target: **30–60 lines per phase**. Below 30 lines the phase is a to-do, not a plan. Above 60 lines the phase is doing two jobs — split it.

### Contract element, by stack

- Backend / Go, Python, TS: the new or changed function signature, the struct/dataclass/interface shape, and the DB column or migration line.
- Frontend: the props/state contract of the changed component and the API shape it consumes.
- Tooling / config: the exact key being added and its consumer.

Write signatures, not implementations. A 60-line function body inside a plan is noise; a two-line signature plus an edge-case note is the contract.

---

## 📄 Plan Body Template

This markdown **is** the `plan` argument that the Cursor plan UI renders.

```markdown
# Implementation Plan: [Feature Name]

## Goal & Outcome
- **Goal:** [what exists when this plan is done]
- **Observable outcome:** [the behavior a user or a test can verify]
- **Effort:** [total estimate] | **Priority:** [P1|P2|P3]
- **Non-goals:** [explicitly out of scope, with the reason]

## Verified Baseline
- `[path/to/entry.ext]` — [what it does today, read this session]
- `[path/to/model.ext]` — [shape of the data being changed]
- `[path/to/test.ext]` — [existing coverage and the command that runs it]

## Architecture & Data Flow

\`\`\`mermaid
graph TD
    Client["Caller / UI"] --> API["Endpoint"]
    API --> Service["Domain Service"]
    Service --> DB[("Store")]
\`\`\`

## Phase Map

| Phase | Checklist id | Deliverable | Depends on | Effort |
| :---: | :--- | :--- | :--- | :---: |
| 1 | `phase-01-foundation` | [thing] | None | 1.5h |
| 2 | `phase-02-domain-logic` | [thing] | `phase-01-foundation` | 2h |

## Cross-Cutting Concerns
- **Security & authorization:** [where checks land, what is tenant-scoped]
- **Performance:** [index, query count, pagination, N+1 guards]
- **Observability:** [log keys, metrics, error surface]
- **Data integrity:** [transaction boundaries, idempotency]

---

## Phase 01 — Foundation & Contracts

**Deliverable:** [single observable output]
**Depends on:** None

**Files**
- `[NEW]` `path/to/file` — [purpose]
- `[MODIFY]` `path/to/file` — [exact change]

**Contract**

\`\`\`go
type CostSummary struct {
    VehicleID   int64
    TotalAmount decimal.Decimal
    SourceCount map[string]int
}
\`\`\`

**Steps**
1. [Action] — file `x`, symbol `y`; edge case: [null / zero / duplicate handling]
2. [Action] — [migration follows expand & contract: add nullable column, dual write, backfill]
3. [Action]

**Verify:** `go test ./internal/... -run TestCostSummary` → [expected: PASS on n cases]
**Risk & Rollback:** [risk] → [revert command / migration down]

---

## Phase 02 — Core Domain Logic

[Same seven elements, in the same order.]

---

## Phase NN — Verification & Polish

**Deliverable:** [full affected-suite green + edge cases covered]
**Verification matrix**

| Scenario | Input | Expected | Failure guard |
| :--- | :--- | :--- | :--- |
| Happy path | [valid data] | [success shape] | Fails if [null/zero] |
| Boundary | [over limit] | [split/ rejection] | Fails if [silent clamp] |
| Idempotency | [repeat submit] | [existing record returned] | Fails if [duplicate row] |

**Steps:** run affected suites → vet/typecheck → lint → manual check of the one user-visible path.
**Risk & Rollback:** [risk] → [revert the phase commits]
```

Keep every phase section structurally identical. The checklist proves *where* the agent is; the section proves *what it must do there*. Divergent shapes are where steps get skipped.

---

## ▶️ Ticking Progress During Execution

The plan UI is only useful if it moves. Per phase:

1. Before touching code: `TodoWrite` with `merge=true` and `{ "id": "phase-01-foundation", "status": "in_progress" }`.
2. After that phase's own **Verify** command actually passes: `{ "id": "phase-01-foundation", "status": "completed" }`. Never complete on assumption.
3. Send only `{ "id", "status" }` for ticks. Never resend the list, never use `merge=false` while an item is still active.
4. If the user changes direction and a phase is dead: mark it `cancelled` with `merge=true`. Do not republish the plan.
5. When every phase is terminal, report the result against the checklist instead of leaving items `pending`.

---

## ✅ Completeness Gate (run before `CreatePlan`)

1. **Fact:** every path and symbol in the body was read during Stage 1.
2. **Contract:** every signature change lists its affected call-sites.
3. **Parity:** each `## Phase NN — …` heading has exactly one checklist item, ids equal `phase-NN-<slug>`.
4. **Seven elements:** every phase carries Deliverable, Files, Contract, Steps, Verify, Risk & Rollback, Depends on — no silent omissions.
5. **Verify commands:** each is a command that exists in this repo, with a stated expected result.
6. **Schema safety:** any DB change is expand → dual write → backfill → switch reads → contract, never a destructive drop in one phase.
7. **Budget:** estimated call size under ~4K tokens; oversized plans split, not trimmed of required elements.
8. **Payload shape:** `name`, `overview`, `plan`, `todos` only; statuses in `pending` at publish time.

---

## 🛑 Anti-Patterns

- **DO NOT** create `plans/` folders, `plan.md`, or per-phase files. The deliverable is the plan UI.
- **DO NOT** write 3-line phases ("implement the API"). A phase without a Contract element is a to-do item, not a plan step.
- **DO NOT** delete required elements to fit the budget — compress wording, convert prose to tables, or split the phase.
- **DO NOT** paste full function bodies into the plan; signatures and shapes carry the contract, implementations belong to execution.
- **DO NOT** use ad-hoc checklist ids (`p1`, `task-3`, `Phase 1`): id mismatch breaks progress sync silently.
- **DO NOT** hyphenate statuses in the checklist (`in-progress`): that spelling is for frontmatter files, and there are none here.
- **DO NOT** track progress in prose or by editing the body text; only `TodoWrite` moves the UI.
- **DO NOT** call `CreatePlan` more than once per feature.
- **DO NOT** begin implementation before `CreatePlan` returns `create plan success uri=…`.
