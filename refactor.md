---
description: Behavior-Preserving Refactoring & Safe File Splitting Engine with Plan-First Review, Persistent .bak Snapshot & Parity Reconciliation.
argument-hint: "[target-path] [--split] [--changed] [--strict] [--tdd]"
---

# /refactor - Behavior-Preserving Refactoring & File-Splitting Engine

$ARGUMENTS

## Core Invariants

1. **Strictly Behavior-Preserving:** Improve structure and boundaries without altering external contracts, public APIs, error payloads, or DB persistence semantics.
2. **Plan-First Approval Gate:** Never modify code or create `.bak` files until you inspect targets, present the Refactoring Plan, and receive explicit user approval ("ok", "proceed", "tiến hành").
3. **Persistent `.bak` Snapshot:** Immediately after approval, snapshot every target (`cp <target> <target>.bak`). **NEVER auto-delete `.bak` files**—only delete when the user explicitly commands (`"xóa file bak"`), or restore on rollback (`cp <target>.bak <target>`).
4. **Type & Boundary Integrity:** Never downgrade strong types to `any`/`unknown`. Preserve ORM schemas, `@Transactional` boundaries, auth guards, and server/client secret boundaries.

## Usage & Flags

- Standard refactor: `/refactor <path> [--tdd] [--changed] [--strict]`
- Monolithic file split (>500 LOC): `/refactor --split <path> [--out-dir <dir>]`
- Flags: `--split` (staged decomposition), `--changed` (git-modified files + direct callers only), `--strict` (minor naming/cleanup debt), `--tdd` (characterization tests before edits + targeted run per step).

---

## Stage 1 — Discovery & Refactoring Plan (Approval Gate)

1. Read target file(s), exported API surface, dependencies, cyclomatic complexity, and code smells.
2. Run baseline typecheck (`tsc --noEmit` or equivalent) and targeted tests to confirm green status.
3. Output **Template A** and **STOP** for user approval. Do not touch files or create `.bak` yet.

## Stage 2 — Approved Snapshot Creation

Only after explicit user approval:
1. Create byte-identical snapshots: `cp <target> <target>.bak` (verify existence).
2. Confirm working tree & baseline tests are clean.

## Stage 3 — Phased Refactoring Execution

### Mode A: Targeted Logic Refactoring
- **Reduce Nesting:** Invert `if/else` into guard clauses with early `return`/`continue`/`throw`; flatten nested ternaries/callbacks into linear `async/await`.
- **Encapsulate Parameters:** Replace `>3` parameter clusters with typed Options/DTO objects; separate command inputs from injected dependencies.
- **Consolidate Duplication (DRY vs AHA):** Consolidate only when identical logic appears `>= 3` times with the **same domain owner** (*Rule of Three*). Keep coincidental similarities across distinct subdomains separate.
- **Pure Separation:** Eliminate input/global mutations; separate pure domain calculations from impure I/O.
- **Avoid:** 1-to-1 wrapper over-abstraction, fragmenting into 2-line micro-helpers, module top-level runtime side-effects (`process.env`/network at import), or weakening test assertions.

### Mode B: Staged File-Splitting (`--split`)

**Layer Matrix (strictly unidirectional top-down imports, zero circular deps):**
- **FE (React/Next/Vue):** `features/` (domain orchestration) -> `components/` (UI only, no direct API/DB) | `hooks/` (state/lifecycle, no JSX) | `services/` (API clients) | `store/` (global state) | `utils/` (pure helpers).
- **BE (Node/Nest/FastAPI/Spring):** `controller/router` (HTTP/validation only, no business logic) -> `service/` (domain orchestration) -> `repository/dao` (DB queries only, no business rules) | `model/entity` | `dto/schema` | `utils/` (pure helpers).

**Copy-First Sequence:**
1. Group functions by domain/lifecycle and plan target files per Layer Matrix.
2. Copy (do not delete original yet) in order: Types (`.types.ts`) -> Pure Utils (`.utils.ts`) -> Services/Hooks -> Subcomponents.
3. Wire new modules back into original file and replace unit-by-unit.
4. **Barrel Re-Export Guarantee:** Keep original file path active and re-export all public symbols so external consumers never break.

## Stage 4 — Deep Reconciliation vs `.bak` & Verification

Cross-audit refactored files against `<target>.bak`:
1. **Lost Code Audit:** Verify zero dropped branches, validations, logs, analytics triggers, or business comments.
2. **5 Semantic Traps Check:**

| Trap | Risk Scenario | Safe Rule |
|---|---|---|
| **1. Falsy vs Nullish** | `if (!x)` -> `x == null` or `??` -> `\|\|` swallows `0`, `""`, `false` | Explicitly distinguish `null`/`undefined` vs falsy |
| **2. Short-Circuiting** | Extracting sub-expressions runs I/O/DB calls prematurely | Keep side-effect expressions inside conditional branches |
| **3. Default Params** | Options object drops defaults or breaks `undefined` callers | Preserve exact optionality and parameter defaults |
| **4. Closures & `this`** | Method -> standalone/arrow strips `this` or breaks closure | Bind or pass context explicitly |
| **5. Error Propagation** | Simplifying `try/catch` loses typed errors/HTTP mappings | Preserve original stack trace, code, and status |

3. **Immediate Remediation:** Fix any detected gap immediately before validation.
4. **10-Point Gate:**
   - [ ] Zero syntax errors & zero circular imports (`A -> B -> A`; shared types in `types.ts`).
   - [ ] Execution order, middleware pipeline, and argument mappings 100% identical.
   - [ ] State mutations, closures, logging, and caching calls intact.
   - [ ] `await` chains intact; no race conditions or unhandled rejections.
   - [ ] Server/Client boundary safe (no secrets/DB clients in `"use client"`).
   - [ ] CSS cascade, specificity, and flex/grid DOM hierarchy preserved.
   - [ ] Barrel re-exports intact for all external callers.
   - [ ] Typecheck (`tsc --noEmit`/linter) clean + characterization tests PASS.
   - [ ] DB transactions (`tx`), Tenant ID, and request contexts propagated.
   - [ ] Test mock surfaces (`jest.spyOn`, `vi.mock`) and module load order (no TDZ) intact.

## Stage 5 — Final Report & `.bak` Retention

Output **Template B**. Explicitly remind the user that `<target>.bak` files are preserved for inspection (`"xóa file bak"` to delete, `"rollback"` to restore).

---

## Output Templates

### Template A: Refactoring Plan (Stage 1)
- **1. Current State:** Target file (~LOC), baseline typecheck/tests, identified smells/debt.
- **2. Proposed Plan (Table):** `Step | Target Action | New File/Module | Rationale`.
- **3. Behavior Preservation & Risks:** Public API/barrel strategy, edge cases (`try/catch`, short-circuits), `.bak` safety.
- **Halt prompt:** *"Kế hoạch refactor chi tiết đã sẵn sàng. Vui lòng xem xét và phản hồi 'OK' hoặc góp ý điều chỉnh để tiến hành thực hiện."*

### Template B: Execution & Reconciliation Report (Stage 5)
- **1. Scope & Backup:** Target, Mode (Targeted / Split), `<target>.bak` (**PRESERVED**), baseline status.
- **2. Structural Changes (Table):** `File | Layer/Type | Improvements Applied`.
- **3. Reconciliation vs `.bak`:** Checklist (branches, errors, side-effects, 5 Semantic Traps) + any gaps discovered & remediated.
- **4. Verification Gate:** Circular deps, server/client boundary, barrel exports, `tx`/context, mock surfaces, Typecheck & Test command outputs.
- **5. Backup Next Actions:** Note `.bak` retained; reply `"xóa file bak"` to clean up or `"rollback"` to restore.
