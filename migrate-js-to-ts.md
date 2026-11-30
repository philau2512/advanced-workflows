---
description: Hyper-Precise JS to TS/TSX Batch & Module Migration Engine with Zero Logic Omission, 1:1 Scratchpad Ledger, Auto Test Migration & Verification.
argument-hint: "[target-path]"
---

# /migrate-js-to-ts - JS to TS/TSX Parity Migration Engine

$ARGUMENTS

## Usage

Zero-flag execution — pass a single file or feature directory; companion tests (`*.test.js`, `*.spec.js`, `*.test.jsx`, `__tests__/*.js`) are auto-detected and migrated:
- `/migrate src/utils/calculateTax.js`
- `/migrate src/features/orders/`

## Iron Invariants

1. **Zero-Omission 1:1 Parity:** Convert logic 1-to-1. Never drop statements, `else` branches, local vars, event handlers, JSX render conditions, or business comments. **Strictly forbid** opportunistic refactoring, renaming, or deleting "unused" code.
2. **Auto Test Migration:** Always migrate companion test files (`*.test.js` -> `*.test.ts`/`tsx`), preserving 100% of `describe`/`it`/`test` cases, typing mocks (`jest.MockedFunction`, `vi.mock`), and achieving 100% PASS.
3. **Physical `.bak` Snapshot:** Backup before touching code (`cp <file>.js <file>.js.bak` or `cp -r <dir> <dir>.bak`). **NEVER auto-delete `.bak` or ledger files**; only delete when user explicitly commands (`"xóa file bak"`).
4. **Disk Scratchpad Ledger:** Before writing TS, write `<file>.migration-ledger.tmp.md` (single file) or `_MIGRATION_MANIFEST.tmp.md` (directory) to lock inventory counts for both source and tests.
5. **1:1 Reverse Reconciliation Gate:** After writing TS, cross-check every `[ ]` item in the ledger and mark `[x]` with new TS line numbers. Any remaining `[ ]` is a critical omission—patch immediately before validation.
6. **Zero-Lazy-Output & Zero-Any:** Never emit `// ... rest of code` or `// TODO`. Write 100% of every function body. Forbid loose `any`; use `unknown` + Type Guards (`isRecord`, `typeof`, `instanceof Error`) or explicit Interfaces/DTOs.
7. **File Extensions & Call Sites:** Files with JSX must be `.tsx`; pure logic must be `.ts`. Update all consumer imports from `.../foo.js` to `.../foo`.

---

## Topological 4-Wave Order (For Directories / Modules)

Migrate bottom-up in 4 sequential waves (each wave includes its companion tests):
- **Wave 1 (Foundation Leaf -> `.ts`):** Constants, enums, DTOs, types, pure utils + `*.test.ts`/`*.spec.ts`.
- **Wave 2 (Data & Business Logic -> `.ts`):** API services, Axios endpoints, Redux/Zustand stores, custom hooks + typed-mock service/slice tests.
- **Wave 3 (Atomic UI -> `.tsx`):** Sub-components, modals, buttons, tables, form fields + RTL/Vitest component tests.
- **Wave 4 (Integration & Barrels):** Pages/containers, routing, `index.ts` re-exports, integration/E2E tests, and external call-site import cleanup.

---

## 6-Stage Execution Pipeline

### Stage 1 — Pre-Flight Discovery & Snapshot
1. Identify scope (single file vs directory) and scan companion tests (`<name>.test.js`, `<name>.spec.js`, `<name>.test.jsx`, `__tests__/<name>.test.js`).
2. Create physical `.bak` backups immediately (`cp <file>.js <file>.js.bak` + test `.bak`, or `cp -r <dir> <dir>.bak`).
3. Scan all incoming imports (call sites) referencing target files.

### Stage 2 — Structural Scratchpad Ledger
Write `<filename>.migration-ledger.tmp.md` (or `_MIGRATION_MANIFEST.tmp.md`) containing:
1. **Quantified Baseline:** Total LOC (source + tests), count of functions/methods, React hooks (`useState`/`useEffect`/`useCallback`/`useMemo`/`useRef`), conditional branches (`if/else`, `switch`, `?:`), event handlers, JSX render branches/props, and **test suites/cases (`describe`, `it`, `test`)**.
2. **Detailed Checklist:** Every function, hook, and `it('...')` test case with original line numbers as `[ ]`.
3. **Trap & Mock Warnings:** Flag `==`, `||`, destructuring defaults, and mocks needing types (`jest.mock`, `spyOn`).

### Stage 3 — Type Contract Blueprint
1. Define explicit Interfaces, DTOs, Union types (`as const`), Component `Props` interfaces, API request/response DTOs, and Form types.
2. Type test mocks explicitly (e.g., `const mockedFn = fn as jest.MockedFunction<typeof fn>`).

### Stage 4 — Full-Body In-Place Migration
1. Write `.ts`/`.tsx` files with 100% full function bodies, error handling, logging, and business comments.
2. Migrate companion test files to `.test.ts`/`.test.tsx` with 100% of test cases and typed mocks.
3. Update all import call sites (`./foo.js` -> `./foo`).

### Stage 5 — 1:1 Reverse Reconciliation & 5 Semantic Traps Audit
1. Open the Scratchpad Ledger and verify every function, hook, branch, and `it(...)` test case in the new TS files, marking `[x]` + new line numbers. **Halt and patch immediately** if any `[ ]` remains.
2. Audit all **5 JS->TS Semantic Traps**:

| Trap | JS Behavior | Migration Bug | 1:1 Safe Conversion |
|---|---|---|---|
| **1. Loose `==`** | `item.id == id` matches string/number | Changing to `===` breaks match | `String(item.id) === String(id)` |
| **2. Fallback `\|\|`** | `val \|\| def` catches `""`, `0`, `false` | Changing to `??` leaks `""`/`0` | Keep `val \|\| def` unless intended |
| **3. Optional Params** | Missing arg receives `undefined` | Requiring all args breaks callers | Mark `param?: Type` or keep default |
| **4. Destructured Defaults** | `{ a = 1 }` leaves `a` as `null` if `obj.a === null` | Typing `a: number` hides `null` | Type `number \| null` + safe fallback |
| **5. `catch` Errors** | `catch (err) { alert(err.message) }` | Typing `err: any` or crashing TS | `catch (err: unknown)` + `err instanceof Error` |

### Stage 6 — Multi-Layer Validation Gate & Handover
1. Run `npx tsc --noEmit` -> **0 errors**.
2. Run migrated tests (`npm test -- --watchAll=false <migrated.test.ts>`) -> **100% PASS**.
3. Run linter (`ReadLints`) -> **0 errors**.
4. Retain all `.bak` and ledger files on disk; output the **Parity Reconciliation Report**.

---

## Parity Reconciliation Report Template
- **1. Scope & Snapshot:** Target path, `.bak` path (**PRESERVED**), ledger path (100% reconciled), migrated test file(s).
- **2. Quantified Parity Matrix (Table):** `Metric (Functions, Hooks/State, Branches, Handlers, Props/JSX, Test Cases) | Original (JS+Test) | New (TS+Test) | Match (100%)`.
- **3. Remediation Log:** Gaps caught via ledger, semantic traps handled, typed mocks.
- **4. Validation Gate:** `tsc --noEmit`, `npm test`, linter, and call-site import updates.
- **5. Snapshot Cleanup Guide:** Inform user `.bak` & ledger are retained for diff inspection; reply `"xóa file bak"` to delete or `"rollback"` to restore.
