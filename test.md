---
description: Comprehensive Test Audit, Mocking & Test Data Engine. Inventory test coverage gaps, generate automated test suites, build MSW API mocks, and create relational seed fixtures.
argument-hint: "[scope] [--mock] [--seed] [--write-tests] [--run] [--fe|--be|--full]"
---

# /test - Comprehensive Testing, Mocking & Fixture Engine

$ARGUMENTS

## Iron Invariants

1. **Behavior Over Coverage %:** Prioritize edge cases, validation bounds, and state mutations over superficial line coverage.
2. **Contract Fidelity:** Mocks and fixtures must strictly match TypeScript types, Zod schemas, or DB models.
3. **Relational Integrity & Determinism:** Seed parents before children; support idempotent `upsert`/`ON CONFLICT`; always initialize fixed seeds (`faker.seed(1234)`) — never unseeded randomness.
4. **Zero Prod Contamination:** Isolate mocks, seeders, and fixtures from production (`process.env.NODE_ENV !== 'production'`).
5. **Read-Only Audit by Default:** Never write/modify test files unless `--write-tests`, `--mock`, or `--seed` is passed.
6. **Mock Isolation & Teardown:** Every suite using spies or MSW must restore cleanly in `afterEach` (`vi.restoreAllMocks()`, `server.resetHandlers()`) to prevent cross-suite leaks.

## Usage & Flags

- Coverage Audit: `/test [--fe|--be|--full] [--changed] [--write-tests] [--run]`
- Flaky Stress Test: `/test --flaky [test-file] [--count 5]`
- Mock API / Seed Data: `/test --mock <endpoint/feature>`, `/test --seed <model/domain> [--count <N>] [--locale <vi|en>]`
- Flags: `--fe|--be|--full` (default full), `--changed` (git-modified + blast radius), `--write-tests` (generate Vitest/Jest/Playwright), `--run` (execute runner), `--mock` (MSW handlers), `--seed` (relational DB seeds), `--flaky` (repeat N runs, default 5).

---

## Mode A: Surface Inventory & Test Audit (Default)

Workflow: **1. Surface Inventory** -> **2. Scenario Matrix** -> **3. Gap Analysis** -> **4. Optional Execution (`--write-tests` / `--run`)**.

- **FE Surfaces (`--fe`):** Interactive inputs, loading/error/empty states, optimistic rollback, auth redirects, error boundaries, debounce/throttle, SSR hydration.
- **BE Surfaces (`--be`):** Input DTO validation, auth/RBAC guards, domain invariants, atomic DB transactions, 4xx/5xx codes, rate limits, webhooks.

| Dimension | Frontend Verification Scope | Backend Verification Scope |
|---|---|---|
| **1. Happy Path** | Valid submit, optimistic update, state sync | Valid JWT/payload, 200/201, DB record persisted |
| **2. Auth & Access** | Protected route redirects, hidden controls | 401 unauth, 403 forbidden, tenant boundary isolation |
| **3. Validation/Bounds** | Empty fields, min/max, regex, invalid format | Missing DTO keys, invalid types, payload size limits |
| **4. Failures/Errors** | 4xx/5xx handling, offline retry, network drop | DB drop, 3rd-party timeout, transaction rollback |
| **5. Concurrency/Race** | Rapid double-clicks, debounced search cancels | Concurrent balance updates, optimistic lock (`409`) |
| **6. State/Lifecycle** | Unmount cleanup, cache invalidation, SSR hydration | Cron failure, queue retry & dead-letter handling |

## Mode B: API Mocking & Network Simulation (`--mock`)

Generate contract-faithful MSW v2 handlers with realistic latency (`delay`), negative cases, stateful in-memory stores (`@mswjs/data` or Map) when needed, and explicit lifecycle teardown:

```typescript
import { http, HttpResponse, delay } from 'msw';
import { setupServer } from 'msw/node';

export const handlers = [
  http.post('/api/v1/orders', async ({ request }) => {
    await delay(300);
    const body = (await request.json()) as { items?: Array<{ id: string; qty: number }> };
    if (!body.items?.length) return HttpResponse.json({ error: 'Cart is empty' }, { status: 400 });
    return HttpResponse.json({ id: 'ord_mock_123', status: 'confirmed' }, { status: 201 });
  }),
];

export const server = setupServer(...handlers);
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => { server.resetHandlers(); vi.restoreAllMocks(); });
afterAll(() => server.close());
```

*(Wrap browser worker registration in `if (process.env.NODE_ENV === 'development')`.)*

## Mode C: Relational Synthetic Seed Data (`--seed`)

1. **Top-Down Order:** Seed parents before children (`User` -> `Org` -> `Order` -> `OrderItem`).
2. **Reverse Cleanup:** Delete children before parents to avoid FK violations.
3. **Idempotent Upserts:** Use `upsert` or `ON CONFLICT DO UPDATE/NOTHING` for safe re-runs.
4. **Deterministic Seed:** Fixed seed (`faker.seed(1234)`) for bit-for-bit reproducible fixtures.
5. **Batching & Guard:** Chunk inserts (`500`/batch) when `>1000` rows; abort immediately if `NODE_ENV === 'production'`.

## Mode D: Flaky Test Isolation (`--flaky`)

Run targeted tests repeatedly (5–10x) to expose non-determinism across **4 Root Causes**:
1. **Unmocked Time:** `Date.now()`/`new Date()` -> freeze with `vi.useFakeTimers()` + `vi.advanceTimersByTime(ms)`.
2. **Arbitrary Sleep:** `await sleep(100)` -> replace with `await waitFor(...)` or Playwright auto-retrying locators.
3. **Leaky State:** Shared singletons, un-restored spies, dirty DB -> enforce `vi.restoreAllMocks()`, `server.resetHandlers()`, `vi.resetModules()`, transactional rollbacks.
4. **Unseeded Randomness:** `Math.random()`/unseeded faker -> seed PRNG (`faker.seed(1234)`).

---

## Standard Output Template

1. **Surface Coverage & Gap Audit (Table):** `Layer | Surface/Endpoint | Existing Test | Coverage Gap | Risk`.
2. **Actions Taken:** `[MOCK GENERATED]`, `[SEED SCRIPT]`, `[TESTS WRITTEN]` with exact paths.
3. **Verification & Execution:** Exact test command + pass/fail results + checklist (mock isolation & deterministic seed verified).
