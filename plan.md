---
description: Enterprise multi-phase directory implementation planning & reality validation engine. Generates plan folder, master plan.md, comprehensive phase-NN-*.md files with full contract specs, and TDD matrices.
argument-hint: "[feature or task] [--deep] [--tdd] [--single] [--validate] [--fast]"
---

# /plan - Multi-Phase Implementation Planning & Reality Validation

$ARGUMENTS

## Iron Invariants

1. **Zero Hallucinated Paths:** Verify every cited file path, model, class, and function against actual workspace files before writing the plan.
2. **Multi-Phase Directory First:** For tasks spanning 2+ phases, create `plans/<YYYYMMDD>-<slug>/` with a master `plan.md` index and `phase-NN-<name>.md` files (use `--single` only for trivial localized edits).
3. **Status Tracking:** Master `plan.md` and every phase file must carry YAML frontmatter with `status: pending | in-progress | completed | cancelled`.
4. **Contract Depth, Not Prose Brevity:** Never write shallow 30–50 line phase stubs. Every phase file must be a self-contained contract with concrete data structures, signatures, step-by-step logic, edge cases, TDD commands, and rollback steps.
5. **Atomic Phases & Explicit Ownership:** Each phase leaves the repo working/testable and tags every file `[NEW]`, `[MODIFY]`, or `[DELETE]`.
6. **Zero-Downtime Schema Evolution:** DB changes must follow **Expand & Contract** (nullable/default column -> dual write -> backfill -> read switch -> drop old).
7. **Approval Gate:** Never start execution (`/cook`) before the master plan passes validation and is approved by the user.

## Usage & Flags

- Multi-phase plan: `/plan <task> [--deep] [--tdd]`
- Trivial single-file plan: `/plan <task> --single` or `/plan <task> --fast`
- Audit existing plan against code reality: `/plan --validate <path/to/plan.md or plans/<slug>/>`
- Flags: `--deep` (full signatures, DTO schemas, Mermaid flows, edge-case matrices, rollback), `--tdd` (failing tests before code edits per phase), `--single` (one file), `--fast` (minimal scouting), `--validate` (symbol/call-site/schema audit).

---

## 4-Stage Planning Protocol

### Stage 1 — Context & Reality Grounding
- Search codebase (`fast_context_search`, `grep_search`) for exact models, interfaces, serializers, services, routes, and existing test suites.
- Enumerate all affected call sites and consumers to measure blast radius.

### Stage 2 — Multi-File Directory Decomposition
Create `plans/<YYYYMMDD>-<feature-slug>/`:
- `plan.md` — Master index, architecture diagram, phases roadmap, cross-cutting concerns.
- `phase-01-<name>.md` .. `phase-NN-<name>.md` — Typically 2–4 sequential phases: (1) Foundation & Contracts, (2) Core Domain Logic, (3) Integration & Presentation, (4) Verification, Polish & Rollback.

### Stage 3 — TDD Verification Matrix
Every phase must declare target test files, exact runnable test/typecheck/lint commands, and a scenario matrix (happy path, boundary/limit, idempotency/failure guards).

### Stage 4 — 4-Role Reality Validation Gate (Self-Audit)
Before presenting the plan, verify:
1. **Fact Checker:** All cited paths and symbols exist in the repo.
2. **Contract Verifier:** Signature/DTO changes account for all callers.
3. **Layer Auditor:** Architectural boundaries respected (no presentation logic in domain, no DB in UI).
4. **Safety Auditor:** Rollback steps, transactions, Expand & Contract DB safety, and auth guards covered.

---

## Canonical Templates

### 1. Master Plan (`plans/<YYYYMMDD>-<slug>/plan.md`)

Must include:
- **YAML Frontmatter:** `title`, `description`, `status: pending`, `priority: P1|P2|P3`, `effort`, `tags`, `created: YYYY-MM-DD`.
- **1. Executive Summary & Delivery Contract:** Goal, Observable Outcome, Verified Codebase Baseline (exact paths).
- **2. User Review & Breaking Changes:** `[!IMPORTANT]` callout for API breaks, migrations, or architectural sign-off.
- **3. High-Level Architecture & Data Flow:** Mermaid `graph TD` diagram.
- **4. Dependency Graph & Phases Roadmap:** Mermaid dependency graph + table `Phase | File (descriptive link, never raw filename) | Status | Effort | Description`.
- **5. Cross-Cutting Concerns:** Security/RBAC/tenant isolation, Performance/indexes/N+1 guards, Observability.
- **6. Reality Validation Checklist:** Paths verified, callers accounted for, backward compatibility, rollback defined.
- **7. Handoff:** Ready for `/cook` starting Phase 1.

### 2. Phase Detail (`plans/<YYYYMMDD>-<slug>/phase-NN-<name>.md`)

Every phase file **MUST** contain all **11 sections** (do not truncate):
- **YAML Frontmatter:** `phase`, `title`, `status: pending`, `priority`, `effort`, `dependencies: [...]`.
1. **Phase Overview & Objective:** 2–3 sentences on technical significance + `Status` + `Target Deliverable`.
2. **Context & Codebase Grounding:** Related existing files (`path:lines`) + validated insights/assumptions.
3. **Requirements & Scope Boundaries:** Functional checklist, Non-functional targets (latency/query count/zero-downtime), Non-goals.
4. **Architecture & Data Flow:** Mermaid `sequenceDiagram` or `graph TD`.
5. **Related Code Files & Concrete Contracts:** Group by `[MODIFY]` / `[NEW]` / `[DELETE]` with exact paths and **concrete code signatures / DTOs / schema diffs** (not prose).
6. **Step-by-Step Implementation Guide:** Numbered steps naming exact file, logic/calculation, and edge-case handling (`null`, `0`, invalid input).
7. **Task Checklist:** `- [ ]` atomic implementation items.
8. **TDD Verification Matrix & Quality Gate:** Target test files, exact CLI commands (test, typecheck, lint), and table `Scenario | Input | Expected Output | Failure Guard`.
9. **Risk Assessment & Failure Modes:** Concrete risks + mitigations + exact **Rollback Procedure** (migration down / git revert).
10. **Security, Concurrency & Data Integrity:** Auth/RBAC checks, atomic transactions (`transaction.atomic()` / `tx`), input sanitization.
11. **Handoff & Next Steps:** Prerequisites delivered for Phase N+1 + trigger (`/cook`).
