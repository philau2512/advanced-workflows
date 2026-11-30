---
description: Cursor-native phased planning. Grounds every path in real files, then publishes exactly ONE plan into the Cursor plan UI: each phase becomes a checklist item carrying full implementation contracts, and live progress ticks update it in place.
argument-hint: "[feature or task]"
---

# /plan-cursor - Phased Planning for the Cursor Plan UI

$ARGUMENTS

## Purpose & Core Invariants

Produce a grounded, implementation-ready plan whose **only deliverable is the Cursor plan UI** (no `plans/` folder, no phase files, no flags):
1. **Zero Hallucinated Paths:** Read every cited file, model, class, and function during Stage 1 before citing it.
2. **Single `CreatePlan` Artifact:** Publish once via `CreatePlan`; write nothing to the repo during planning. Never begin implementation before `create plan success uri=...`.
3. **1:1 Checklist Parity:** Every `## Phase NN — <Title>` heading maps 1:1 to a checklist item with exact id `phase-NN-<slug>`.
4. **Contract Depth, Not Prose:** Earn space with signatures, types, file lists, verify commands, and rollback lines—cut intent paragraphs first.
5. **Atomic Phases & Schema Safety:** Each phase leaves the repo working, tags files `[NEW]`/`[MODIFY]`/`[DELETE]`, and uses **Expand & Contract** for DB migrations (nullable/default -> dual write -> backfill -> read switch -> drop).
6. **Budget & Ticking:** Fit remaining output budget (split phases or use tables if needed, never drop required elements). Update progress solely via `TodoWrite merge=true`.

If `$ARGUMENTS` is empty or ambiguous, ask **one** clarifying question before starting.

---

## 3-Stage Protocol

### Stage 1 — Ground in Codebase Reality
- Inspect entry points, models, services, handlers, and affected call sites (`fast_context_search`, `grep_search`, symbol lookup) to bound blast radius.
- Locate existing tests and exact runner commands (`Taskfile.yml` / `package.json` / `pytest.ini`); record what is already implemented so it isn't re-planned.

### Stage 2 — Compose the Plan
- Split into **3–6 sequential phases** (e.g., Foundation & Contracts -> Core Domain Logic -> Integration & Presentation -> Verification & Polish).
- Follow the **Phase Section Spec** (mark N/A items explicitly as `None — <reason>`). Compress prose into tables; draft `todos` last so ids/headings match 1:1.

### Stage 3 — Completeness Gate & Publish
Run the **8-Point Gate**, then call `CreatePlan` **once**. Verify `create plan success uri=...`; if error/empty uri, fix and resend.

---

## Publish Contract (`CreatePlan`) & Budget

```jsonc
{
  "name": "<feature-slug>",
  "overview": "<one-sentence delivered outcome>",
  "plan": "<markdown body>",
  "todos": [
    { "id": "phase-01-foundation", "content": "Phase 1: Foundation & Contracts", "status": "pending" }
  ]
}
```

- **Hard Schema Rules:** Only `name`, `overview`, `plan`, `todos` exist (`phases`/`is_project` are ignored by UI). All 4 fields required (`todos >= 1`, statuses: `pending` | `in_progress` | `completed` | `cancelled` with underscores). Checklist ids must match `phase-NN-<slug>` or progress sync fails silently. Never call `CreatePlan` twice (resets ticks and drops `name`).
- **Payload Budget:** Effective limit is `contextWindow - promptTokens - 1024` (default max `65536`, safety margin `1024`). Keep the `CreatePlan` call under **~4K tokens** (~300–400 lines); late in a session, split into two plans by area rather than truncating required elements.

---

## Phase Section Spec (30–60 lines per phase)

Every `## Phase NN — <Title>` **must** include these 7 non-cuttable elements in order:

| # | Element | Minimum Content |
| :-: | :--- | :--- |
| 1 | **Deliverable** | One observable output (migration, exported type, passing endpoint) |
| 2 | **Files** | Every path tagged `[NEW]`/`[MODIFY]`/`[DELETE]` + one-line purpose |
| 3 | **Contract** | Signatures, struct/interface/props shapes, or schema/config diff (no full function bodies) |
| 4 | **Steps** | 3–7 ordered actions naming symbol/file + edge-case notes (`null`, `0`, duplicates) |
| 5 | **Verify** | Exact runnable repo command + expected pass result |
| 6 | **Risk & Rollback** | Most likely failure mode + exact undo command/step |
| 7 | **Depends on** | Prior phase ids or `None` |

---

## Plan Body Template (`plan` argument)

- `# Implementation Plan: [Feature Name]`
- `## Goal & Outcome`: Goal, Observable outcome, Effort | Priority (`P1|P2|P3`), Non-goals.
- `## Verified Baseline`: `[path]` — current behavior / data shape / test command (read this session).
- `## Architecture & Data Flow`: Mermaid `graph TD`.
- `## Phase Map`: Table `Phase | Checklist id (phase-NN-<slug>) | Deliverable | Depends on | Effort`.
- `## Cross-Cutting Concerns`: Security/auth/tenant scope, Performance (indexes/N+1/pagination), Observability, Data integrity (transactions/idempotency).
- `## Phase 01 — <Title>` .. `## Phase NN — Verification & Polish`: Identical 7-element structure (`Deliverable`, `Depends on`, `Files`, `Contract`, `Steps`, `Verify`, `Risk & Rollback`). Final phase includes a `Scenario | Input | Expected | Failure guard` verification matrix.

---

## Execution Ticking & Completeness Gate

**Live Ticking (`TodoWrite`):**
- Before starting a phase: `TodoWrite` (`merge=true`) with `{ "id": "phase-NN-...", "status": "in_progress" }`.
- Only after **Verify** passes: `{ "id": "phase-NN-...", "status": "completed" }` (or `cancelled` if dropped). Never send the whole list, never use `merge=false`, never republish.

**8-Point Gate (run before `CreatePlan`):**
1. **Fact:** Every path/symbol read in Stage 1.
2. **Contract:** Signature changes list all affected call sites.
3. **Parity:** Headings `## Phase NN — ...` match `todos` ids (`phase-NN-<slug>`) 1:1.
4. **Seven Elements:** All 7 elements present in every phase.
5. **Verify:** Real repo commands + expected output.
6. **Schema Safety:** DB changes follow Expand & Contract.
7. **Budget:** Under ~4K tokens (split if larger, never strip elements).
8. **Payload:** Only `name`, `overview`, `plan`, `todos`; all statuses `pending`.
