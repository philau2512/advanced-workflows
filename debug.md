---
description: Precision Root-Cause Debugging Engine. Clarify ambiguous bugs, trace backward from errors, run read-only data forensics, eliminate hypotheses, and apply minimal regression-proof fixes.
argument-hint: "[issue or stacktrace] [--bisect] [--clean] [--out]"
---

# /debug - Precision Root-Cause Debugging Engine

$ARGUMENTS

## Core Invariants

1. **Zero Blind Patching:** If repro steps/payload are missing, interview the user before touching code.
2. **No Symptom Masking:** Never swallow errors with empty `catch {}`, defensive `?.`, or fallback `|| null`. Fix the root trigger at data origin.
3. **Reproduction First:** Establish a failing test, minimal repro script, or reproducible command before editing implementation.
4. **Minimal Blast Radius & Clean Logs:** Apply the smallest safe patch preserving public contracts. Remove all temporary `[DEBUG-TRACE]` logs before completion.
5. **Read-Only Data Access:** DB/cache inspection is strictly read-only and local-only. Never mutate data/schema; propose repair scripts separately.
6. **Stop-Loss:** After **3 eliminated hypotheses** or **3 failed fix attempts**, STOP patching, summarize the Evidence Log, and ask the user.

## Flags

- `--bisect`: Git bisect / commit binary search for regression commit.
- `--clean`: Purge build/bundler caches (`node_modules/.cache`, `.next`, `.turbo`, `dist`) before diagnosing.
- `--out`: Save full report to `reports/DEBUG-<YYYYMMDD>-<issue-name>.md`.

*(Maintain an **Evidence Log** across all phases: command/query, key output, and hypothesis impact.)*

---

## Phase 1 — Intake Clarification & Error Classification

If the report is vague (*"payment failed"*, *"500 error"*), **STOP and ask 3 Diagnostic Questions** (skip if stack trace or clear repro is provided):
1. **Trigger Action:** Exact steps/inputs right before the error?
2. **Context & Environment:** User role/auth, local vs prod, browser/OS, payload?
3. **Observed Symptom:** Exact error message, HTTP status in Network tab, or console log?

Classify into the **8 Error Categories**:
1. **Runtime/Crash/Syntax:** Uncaught exceptions, null/undefined dereference -> trace call stack.
2. **Logic/State Desync:** Wrong calculations, stale closures, UI/store desync -> trace reactive deps & mutation lifecycle.
3. **Async/Concurrency/Race:** Out-of-order responses, TOCTOU, double-spend -> burst via `Promise.all()`, trace locks/waterfalls.
4. **Auth/Session/CORS/SSR:** Token expiry, cookie flags, hydration mismatch -> trace refresh loops, CORS preflight, SSR delta.
5. **DB/ORM/Data Drift:** Deadlocks, dirty reads, missing migrations, corrupt rows -> trace query plan, locks, schema version.
6. **Build & Env Drift:** Works locally, fails CI/Prod, UTC vs local, `\` vs `/`, case-sensitivity -> diff env vars, TZ, paths.
7. **Circular Dependency:** `[Function] is undefined` or empty exports at startup -> trace cyclic imports (`A -> B -> A`).
8. **Heisenbug/Stale Cache:** Inconsistent fails, ghost HMR, stale Redis -> run `--clean`, verify TTL & invalidation keys.

## Phase 2 — 5-Tier Reproduction Gate

Prove reproduction before editing implementation:
- **Tier 1 (Preferred):** Isolated failing regression test (`RED`).
- **Tier 2 (Script/Curl):** Minimal temp script or exact `curl` (use `Promise.all()` or `ab -n 10 -c 5` for concurrency).
- **Tier 3 (UI Flow):** Browser automation (`agent-browser`/`chrome-profile`) for network + console traces.
- **Tier 4 (Cache/Flaky):** `--clean` to rule out stale artifacts; for flaky bugs, run N times (e.g. 20) and track failure rate (`7/20` -> target `0/N`).
- **Tier 5 (Git Regression):** `git log -p -n 10` or `--bisect`.
- **Known-Good vs Known-Bad Diff:** Compare working vs failing case side-by-side (env, payload, role, DB row, version).

## Phase 3 — Backward Tracing & Dynamic Instrumentation

Trace backward: `Crash Site <- Data Mutation <- Storage/Service <- Entry Point`.
- **Logs-First:** Check server/app logs, `docker logs <c> --tail 200`, DB logs, browser console/network.
- **Flow Analysis:** Use `/analyze --fe <component>` or `/analyze --be <endpoint>` to trace call chains.
- **Dynamic Instrumentation (only if logs insufficient):** Inject `console.log('[DEBUG-TRACE]', { step, payload, ts: Date.now() })` (must remove in Phase 5).

## Phase 3.5 — Read-Only Data Forensics (Auto-Triggered)

Automatically runs between Phase 3 and 4 whenever the bug touches DB/ORM/cache/backend or persisted state (skip for pure UI/layout bugs):

1. **Safety Gates (Mandatory):**
   - **Host Guard:** Resolve from `.env`/`docker-compose.yml`/ORM config. Allowed ONLY: `localhost`, `127.0.0.1`, `::1`, local docker service, or local SQLite. Anything else (staging/prod/cloud) -> **STOP and ask user**.
   - **Credential Hygiene:** Never print `DATABASE_URL`, passwords, or connection strings.
   - **Engine-Enforced Read-Only** (prefer dedicated `GRANT SELECT` user or read-only MCP if available):
     - **Postgres:** `PGOPTIONS="-c default_transaction_read_only=on -c statement_timeout=5000"` or `BEGIN READ ONLY; ... ROLLBACK;`
     - **MySQL/MariaDB:** `SET SESSION TRANSACTION READ ONLY; SET SESSION MAX_EXECUTION_TIME=5000;`
     - **SQLite:** `sqlite3 -readonly <file>` or `file:<file>?mode=ro`
     - **MongoDB:** `find`, `findOne`, `aggregate` (no `$out`/`$merge`), `countDocuments`, `getIndexes`
     - **Redis:** `GET`, `MGET`, `HGETALL`, `TTL`, `TYPE`, `SCAN` (never `KEYS *`, `FLUSH*`, `DEL`, `SET`)
2. **Query Rules:** Allowed: `SELECT`, `SHOW`, `DESCRIBE`, plain `EXPLAIN`, schema introspection. Forbidden: any DML/DDL, `EXPLAIN ANALYZE`, `SELECT ... INTO`, mutating CTEs, `COPY`, `nextval`/`pg_terminate_backend`, `LOCK`. One statement per call, always `LIMIT <= 100`.
3. **Forensics Sequence:** (1) Check migration/schema drift -> (2) Inspect failing entity by PK + joins -> (3) Check invariants (orphaned FKs, duplicates, unexpected `NULL`, TZ shifts) -> (4) Good vs Bad row diff.
4. **PII Redaction:** Never `SELECT *` on user/auth tables; mask emails (`j***@domain.com`), phones, tokens, hashes.

## Phase 4 — Hypothesis Tree & Elimination Matrix

Formulate **2–3 specific hypotheses** and test empirically:

| # | Hypothesis | Supporting / Conflicting Evidence | Validation Method | Result |
|---|---|---|---|---|
| **H1** | [Cause] | [Evidence] | [Test/Query] | ❌ / ✅ |

**Acceptance Criteria:** Confirmed root cause must explain (1) exact failure mechanism, (2) why it occurs under observed conditions, and (3) why the fix prevents it without side effects. *(Remember Stop-Loss at 3 eliminated hypotheses/failed fixes).*

## Phase 5 — Minimal Fix & Regression Test

1. Fix at the data/logic origin, preserving public APIs and return types.
2. Remove all `[DEBUG-TRACE]` instrumentation logs.
3. Add a permanent automated **regression test** covering this exact defect.
4. **Data Repair:** If Phase 3.5 found corrupt persisted rows, write a **proposed** idempotent repair script (`WHERE`-scoped + `SELECT COUNT(*)` pre-check) for the user. **Never execute it.**

## Phase 6 — Verification & Report

- Re-run repro test (**RED -> GREEN**, flaky `0/N`), related test suites, and typecheck (`tsc --noEmit` or equivalent).
- Verify `rg "\[DEBUG-TRACE\]"` returns **0 matches**.
- Output **Debug Report**: (1) Defect Summary (symptom, category, repro), (2) Root Cause (failure point, originating trigger, mechanics) + Data Evidence if Phase 3.5 ran, (3) Hypothesis Elimination Matrix, (4) Applied Fix & Regression Test (+ proposed repair script if any), (5) Verification Gate results, (6) Evidence Log table.
