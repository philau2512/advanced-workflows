---
description: Code Health, Clean Code & Duplication Audit Engine. Inspect code quality across 16 clean-code dimensions, scan cross-file clones, evaluate architecture drift, and score technical debt with zero code mutations.
argument-hint: "[target-path] [--strict] [--dups-only] [--changed] [--out]"
---

# /audit - Code Health, Clean Code & Duplication Audit Engine

$ARGUMENTS

## Iron Invariants

1. **Strictly Read-Only:** Never mutate, format, or fix code during an audit. Remediation is deferred to `/refactor` or `/plan`.
2. **Evidence-Grounded:** Every finding must cite exact `file:line` and concrete code evidence. Never make vague claims.
3. **Severity Integrity (`P1`/`P2`/`P3`):** Never inflate `P3` style preferences into `P1` emergencies.
4. **AHA-Aware Duplication:** Distinguish harmful duplication from coincidental similarity across distinct bounded contexts.
5. **Actionable Handoff:** Pair every finding with a concrete, behavior-preserving remediation pattern for `/refactor`.

## Usage, Scope & Flags

- Full audit (auto-resolves `src/` -> `app/` -> `lib/` -> root): `/audit [--strict] [--out]`
- Targeted / Pre-PR / Clone scan: `/audit <path> [--strict] [--out]`, `/audit --changed [--strict]`, `/audit [path] --dups-only [--min-tokens 40]`
- Excludes: `node_modules/`, `dist/`, `build/`, `.git/`, `.next/`, `vendor/`, coverage dirs.
- Flags: `--strict` (include P3 naming/style debt), `--dups-only` (clone scan only), `--changed` (git-modified files + direct callers), `--min-tokens <n>` (default 40 tokens / ~10 lines), `--out` (`reports/AUDIT-<YYYYMMDD>-<slug>.md`).

---

## The 5 Audit Pillars

### Pillar 1: 16 Clean-Code Dimensions

| # | Dimension | Target Defect | Sev | Recommended Remediation |
|---|---|---|---|---|
| 1 | **SRP** | Functions doing >1 thing; mixing UI + DB | P2 | Extract domain helpers, hooks, or services |
| 2 | **Naming & Intent** | Generic names (`data`, `temp`, `handle`) | P3 | Rename to domain-specific verbs/nouns |
| 3 | **Parameters** | Parameter clusters (>3 params) | P2 | Group into typed Options / DTO object |
| 4 | **Nesting & Flow** | Deep indentation (>3 levels), nested `if/else` | P2 | Apply guard clauses & early returns |
| 5 | **Harmful DRY** | Repeated business rules/validation | P2 | Consolidate under single owner (Rule of Three) |
| 6 | **Abstraction** | 1-use speculative wrappers (over-engineering) | P3 | Inline unnecessary indirection (YAGNI/KISS) |
| 7 | **Error Handling** | Swallowed errors (`catch {}`), lost context | P1 | Re-throw with stack/context or structured error |
| 8 | **State & Side Effects** | Implicit mutations, hidden cache updates | P1 | Separate pure calculations from I/O |
| 9 | **Dead Code** | Zombie code, commented blocks, obvious comments | P3 | Delete dead code; keep "why" comments only |
| 10 | **Magic Literals** | Un-named numbers, timeouts, status strings | P2 | Centralize in enums / `as const` / constants |
| 11 | **Data Transforms** | Mutating input arguments directly | P1 | Enforce immutability; centralize DTO mappings |
| 12 | **CQS** | Queries mutating state | P2 | Separate pure queries from mutating commands |
| 13 | **Type Safety** | `any`, loose casts, missing return types | P1 | Explicit interfaces, discriminators, `?.` / `??` |
| 14 | **Async / Promises** | Callback hell, mixing `.then()` & `async/await` | P2 | Standardize `async/await` with localized `try/catch` |
| 15 | **Testability** | Hardcoded clocks, network, global singletons | P2 | Inject dependencies / parameterize external inputs |
| 16 | **Boundaries** | Lower layer importing higher layer, leaky transport | P1 | Enforce top-down dependency flow |

### Pillar 1B: Hardcoded Values & Localization Audit (6 Debt Classes)

| Category | High-Risk Pattern | Sev | Remediation |
|---|---|---|---|
| **1. Secrets/Credentials** | Hardcoded JWT secrets, API keys, fallback passwords | **P1** | Move to `.env` / Secret Manager + validated ConfigService |
| **2. URLs & Ports** | Hardcoded `"http://localhost:3000"` or API domains | **P1/P2** | Centralize in env config or API client builder |
| **3. Status & Roles** | Magic strings (`status === 'PENDING'`, `role === 'ADMIN'`) | **P2** | Typed `enum` or `as const` catalog |
| **4. Storage & Routes** | Raw strings (`localStorage.getItem("token")`, `"/admin"`) | **P2** | Typed `STORAGE_KEYS` and `ROUTES_MAP` |
| **5. Magic Numbers/Time** | Raw `86400000`, `0.0825`, `retry > 3` | **P2/P3** | Named domain constants (`ONE_DAY_MS`, `VAT_RATE`) |
| **6. Hard Text / Errors** | UI copy or thrown error text hardcoded in JSX/services | **P3** | Move to `i18n` keys or structured error catalogs |

### Pillar 2: Cross-File Duplication & Clones (DRY vs AHA)
- **Clone Types:** **Type 1** (verbatim copy-paste — run `npx jscpd <path> --min-tokens 40` if Node available), **Type 2** (renamed vars/types, identical flow), **Type 3** (re-invented utils like `formatDate`/`safeJsonParse`), **Type 4** (repeated test fixtures/mocks/seeds).
- **AHA Decision Matrix:** Consolidate ONLY when logic shares the **same business owner/change rate** AND appears **`>= 3` times** (*Rule of Three*). Preserve coincidental similarity across distinct bounded contexts to avoid premature coupling.

### Pillar 3: Architecture & Module Drift
- **Layer Violations:** Controller querying DB/ORM directly without Service; UI presentation component calling `fetch()`/SDK directly.
- **Circular Imports:** Cyclic `A -> B -> A` risking Temporal Dead Zone (TDZ) or bundler errors.
- **Server/Client Leaks:** `process.env.SECRET`, DB clients, or server SDKs imported into `"use client"` bundles.

### Pillar 4: Security, Dependencies & Runtime Fragility
- **Vulnerable Dependencies:** Check CVEs (`npm audit`, lockfiles), abandoned packages (`>2` yrs stale), license conflicts (e.g. GPL).
- **Injection & Unsanitized Input:** Raw SQL concatenation, unescaped HTML, unchecked path traversal.
- **Top-Level Side Effects & TX Leaks:** Network/DB init or dynamic `process.env` reads at module import time; DB calls inside transactions missing active `tx` client.

### Pillar 5: Test Quality & Fragility
- **Coverage Gaps:** Core domain/auth/payment branches lacking unit tests.
- **Flaky Signals:** Wall-clock `Date.now()`, unmocked `setTimeout`, `Math.random()`, leaky global state.
- **Mock Fragility & Weak Assertions:** Over-mocking private methods (`jest.spyOn(svc, 'private')`); asserting only `toBeDefined()` or `status === 200` without payload invariants.

---

## Standard Output Template

1. **Code Health Scorecard (Table):** `Pillar (Clean Code, Duplication, Architecture, Security/Runtime, Test Quality, OVERALL) | Grade (A-F) | P1 | P2 | P3 | Status`.
2. **Prioritized Findings Matrix (Table):** `ID (AUD-01) | Sev | Pillar | Location (file:line) | Defect & Evidence | Recommended Refactor | Risk`.
3. **Cross-File Clone Catalog (Table):** `Clone ID | Type (1-4) | Primary | Duplicates | Tokens/Lines | Decision (Consolidate / Keep + reason)`.
4. **Recommended Next Steps:** Immediate P1 fixes -> P2 `/refactor <file>` batches -> `/refactor --split <file>` for files `> 500` LOC.
