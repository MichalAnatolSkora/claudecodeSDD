# The Feature Trio: spec → plan → tasks

> **The core of the method, and the one guide to read if you read only one.** Three short pieces, written in order: the spec (what and why), the plan (how), the tasks (in what order). Each settles what the next one needs. They can be three files or three sections in one file. The order is what matters.

---

## Table of Contents

1. [Why the order](#why-the-order)
2. [What goes in each piece](#what-goes-in-each-piece)
3. [When to skip parts of the trio](#when-to-skip-parts-of-the-trio)
4. [Writing it with the commands](#writing-it-with-the-commands)
5. [Sharpening the acceptance criteria](#sharpening-the-acceptance-criteria)
6. [When you can't write the acceptance criteria yet](#when-you-cant-write-the-acceptance-criteria-yet)
7. [When the code shows the spec was wrong](#when-the-code-shows-the-spec-was-wrong)
8. [What goes wrong](#what-goes-wrong)
9. [Worked example 1 — Rate limiting on the orders endpoint](#worked-example-1--rate-limiting-on-the-orders-endpoint)
10. [Worked example 2 — the whole trio in one file](#worked-example-2--the-whole-trio-in-one-file)
11. [Worked example 3 — discovery (the first spec was wrong)](#worked-example-3--discovery-the-first-spec-was-wrong)

In a hurry? Read [Worked example 2](#worked-example-2--the-whole-trio-in-one-file) first. Most changes look like that.

---

## Why the order

```
vague idea
   ↓
spec     settles WHAT, WHY, and how we'll know it works
   ↓
plan     settles HOW, and in which files
   ↓
tasks    settles in WHAT ORDER, with a check per step
   ↓
code
```

The order forces decisions before code. A plan written before the spec is settled locks in answers to questions nobody asked yet. A spec written after the code only describes what got built, bugs included.

**The order holds inside one slice. Between slices you loop:** ship the thinnest version, learn, spec the next. Where slices come from: [`prd-guide.md` § Slicing](prd-guide.md#slicing-the-prd-into-features).

---

## What goes in each piece

Start with the minimum. Add a section when its absence costs you something.

### `SPEC.md` — what and why

| Section | | Why |
|---------|---|-----|
| **Goal** | always | What problem, for whom. Without it the agent optimises for the wrong thing. |
| **Acceptance criteria** | always | The definition of done, one test each. |
| **Out of scope** | always | *"What we're not doing"* holds an agent back better than any positive instruction. |
| In scope | if the Goal is ambiguous | Makes the boundary explicit. |
| Impact on existing code | if it touches several places | Catches surprises before code. |
| Open questions | if something's undecided | Otherwise the agent guesses, and you find the guess in the diff. |
| References | if there are any | ADRs, earlier specs, integration docs. |

### `PLAN.md` — how

| Section | | Why |
|---------|---|-----|
| **Technical decisions** | always | Otherwise the agent picks defaults that may fight your architecture. Cite the ADR where one applies. |
| **File structure** | always | Every file to create or change. It stops the agent inventing a layout. |
| **Constraints** | always | The "do NOT" list: known traps. |
| Data model | if stored data changes | The part that's hardest to undo. |

### `TASKS.md` — in what order

| Section | | Why |
|---------|---|-----|
| **Implementation** | always | Ordered steps, each a test plus the code that passes it, ending in ` → verify:`. The suite is green after every step, so you can stop anywhere. |
| **Verification** | in a separate `TASKS.md` | Maps every acceptance criterion to the task that proves it. In a one-file trio, naming the criterion in the task is enough. |
| Post-merge | if something follows | The runbook, a line in `CLAUDE.md`. |
| **Notes** | fills up as you build | Dated lines on what surprised you. The cheapest answer to *"why did we do that?"* |

Rough sizes: a spec past ~150 lines is usually two specs. A task you couldn't review in one sitting is two tasks.

### Mockups and visual artifacts

When a change has a UI, the mockup attaches to the spec — with one rule: **the mockup is a reference, not the contract.** Acceptance criteria stay text; extract them from the mockup, so the agent (and a reviewer who never opens the image) still has the testable definition:

```markdown
- [ ] AC3: list view renders the columns from mockup-list-view.png
      (order id, status, created_at), default sort created_at DESC
- [ ] AC4: empty state shows the "no orders yet" panel (per mockup), not an empty table
```

Where it lives: a **frozen export** (`mockup-list-view.png`) sits in the spec's folder and freezes with it; the live design file (Figma etc.) never enters the repo — link it from References with the export date:

```markdown
## References
- `mockup-list-view.png` — frozen export 2026-06-13 of [Figma file](https://figma.com/file/...)
  (the live file may drift; this spec implements the snapshot)
```

Match the weight to the need, lightest first:

| Form | Reach for it when |
|------|-------------------|
| ASCII wireframe inline in `SPEC.md` | Layout intent is enough — grepable, diffable, costs nothing. |
| Mermaid diagram inline | Flows and screen states. |
| Frozen PNG in the spec folder + live link in References | Pixels matter. The agent can read the image during `/sdd-build`. |
| Throwaway HTML mockup (a spike) | The UX itself is an open question — click it, resolve the Open Question into the spec, and the spike never becomes production code. |

A visual check is done by a person, so say so in the task: `→ verify: I compare the screen with mockup-list-view.png`. Mockups of the whole product go with the PRD, in `docs/prd/assets/`.

---

## When to skip parts of the trio

| Change | Write |
|--------|-------|
| Typo, config tweak | Just the PR. |
| Bug fix | A short spec: goal, out of scope, acceptance criteria. |
| Small feature (1–3 files) | One file with spec, plan and tasks ([example 2](#worked-example-2--the-whole-trio-in-one-file)). |
| Bigger feature | Three files in a folder ([example 1](#worked-example-1--rate-limiting-on-the-orders-endpoint)). |
| Refactor | Short spec (*"nothing changes for users, these tests stay green"*), full plan and tasks. |
| You don't know what you want yet | [Spike first](#when-you-cant-write-the-acceptance-criteria-yet). |

The test: **if it's a bug fix, or you couldn't explain the change in a one-paragraph PR description, write a spec.** When in doubt, take the smaller form. One file splits into three later without rewriting anything.

---

## Writing it with the commands

The agent types, you judge. The prompts live in the command files and nowhere else, so read those if you want the exact wording or use another agent: [`/sdd-spec`](../templates/.claude/commands/sdd-spec.md), [`/sdd-build`](../templates/.claude/commands/sdd-build.md), [`/sdd-check`](../templates/.claude/commands/sdd-check.md).

1. **`/sdd-spec "<idea>"`** reads your code, drafts the spec, and stops.
2. **You confirm the spec.** This is the most important minute in the whole method. Everything after it checks the code against the spec; nothing checks the spec against what you meant. Ask: *if exactly these criteria passed and nothing else, would I have what I want?*
3. **It drafts the plan and tasks** and stops again. Read the file list and the decisions. Skim the rest.
4. **`/sdd-build`** checks that it all fits together, then builds: failing test, code, commit, next.

A fluent draft looks finished even when it's wrong. Be most suspicious of the acceptance criteria, of the reasons given for a decision, and of anything marked `[VERIFY]`.

`/sdd-check` is there for a second opinion on a big or risky change. Run it in a fresh session: an agent that didn't write the draft finds more.

### Cross-artifact consistency checks

What the check looks for, in short: every criterion has a task and every task serves the spec; the plan lists every file the tasks touch; nothing from Out of scope sneaks back in; no open question is left; nothing contradicts an Accepted ADR. The full list is in [`sdd-check.md`](../templates/.claude/commands/sdd-check.md).

---

## Sharpening the acceptance criteria

First drafts are vague. For each line, ask whether you could write a test from it as it stands:

| Can only be argued about | Can be tested |
|--------------------------|---------------|
| Goal: *"Add rate limiting to the API"* | Goal: *"Stop partner retry storms from flooding `POST /api/orders`"* |
| *"The endpoint works correctly under load"* | *"A partner exceeding N requests in window W gets 429 with `Retry-After` in seconds"* |
| *"Handle errors properly"* | *"Missing `X-Partner-Id` → 400"* |
| Out of scope: *(empty)* | Out of scope: *"GET endpoints, distributed limiting, IP-based limits"* |

If a draft is still soft, **prompt:**

```text
For each acceptance criterion: could you write a test from this line as it stands?
If not, quote it and propose a version you could. Then list what a reader might
assume is included that we haven't ruled out. Don't edit the file.
```

---

## When you can't write the acceptance criteria yet

A new UX, an unfamiliar integration, an algorithm you have to feel out: sometimes you don't know what "right" is until you've seen something run. Criteria written then are guesses. So **spike first, then write the spec.**

1. **Spike.** Build the smallest thing that answers the question: a script, an HTML mockup, a branch you'll delete. Its only job is to teach you the acceptance criteria.
2. **Write the spec** from what you learned, and go on as usual. Delete the spike. It never becomes the code.

[Worked example 3](#worked-example-3--discovery-the-first-spec-was-wrong) shows this, including the part where the first spec was still wrong.

---

## When the code shows the spec was wrong

You start building and a criterion turns out wrong. That's normal, and cheap while the spec isn't merged: **fix it in place, add a dated line to Notes saying what changed and why, adjust the plan and tasks, carry on.**

The freeze starts at merge. After that, a change to the feature gets a new spec. (What a frozen spec means, and what to do when one goes stale: [overview § Spec status lifecycle](spec-driven-development-guide.md#spec-status-lifecycle).)

If instead the agent can't build from a spec that's right, it's usually missing something: [when the agent can't build from the spec](working-with-agents-guide.md#when-the-agent-cant-build-from-the-spec).

---

## What goes wrong

1. **Everything generated in one go.** Spec, plan and tasks from a single prompt agree with each other and are wrong together. Confirm the spec before there's a plan.
2. **The spec written after the code.** It's a description that claims to be an intention. Put it in `docs/<feature>.md` if you need it, not in `specs/`.
3. **Padding.** Out-of-scope items nobody would have assumed, open questions with obvious answers, a plan that repeats `CLAUDE.md`. Every filler line makes the real ones easier to miss.
4. **A plan that quietly contradicts an ADR.** The check catches it, if the ADR is written down.
5. **Tidying up afterwards.** Leave the Notes messy. They're worth more than a clean rewrite.

---

## Worked example 1 — Rate limiting on the orders endpoint

The scenario: partner integrations occasionally enter retry storms, and the orders endpoint gets pummeled. We need per-partner rate limiting with proper 429 responses and observability.

All three documents as they looked at merge: boxes ticked, Notes left messy. Each one cites the one before it (*"per spec § Open Q1"*), so any decision can be traced back.

### `specs/2026-05-orders-rate-limit/spec.md`

```markdown
# Rate limiting for the orders API

## Goal

Add per-partner rate limiting to `POST /api/orders` to prevent partner integrations
from accidentally flooding the system during retry storms. The limit must be
configurable per partner and observable in production.

## In scope

- Rate limiting on `POST /api/orders` only
- Per-partner limits, configurable in `appsettings.json`
- 429 response with `Retry-After` header on limit breach
- Metrics for limit breaches (Prometheus counter via existing telemetry)

## Out of scope (deliberately, not now)

- Rate limiting on GET endpoints (no abuse vector identified)
- Distributed rate limiting (single-instance is fine for current load)
- IP-based limits (per-partner is the abuse vector we care about)
- Sliding-window algorithms (fixed window is enough)
- Customer-facing UI for limit configuration

## Acceptance criteria

- [x] AC1: `POST /api/orders` with valid `X-Partner-Id` returns 201 on the first N requests within window W
- [x] AC2: Same partner exceeding N requests in window W gets 429 with `Retry-After` header containing seconds-until-reset
- [x] AC3: Different partners have independent counters (one partner's burst does not affect another)
- [x] AC4: Missing `X-Partner-Id` header → 400 Bad Request (existing behavior preserved)
- [x] AC5: Limits come from `appsettings.json` § `RateLimits:Orders`; a partner with its own entry gets that limit, the others get the default
- [x] AC6: Prometheus counter `orders_rate_limit_breaches_total{partner_id}` increments on each 429

## Impact on existing code

- `src/Api/Controllers/OrdersController.cs` — wraps `POST` with rate-limit middleware
- `src/Api/Middleware/` — new `RateLimitMiddleware.cs`
- `src/Api/Configuration/` — new `RateLimitOptions.cs` bound to `appsettings.json`
- `appsettings.json` — new `RateLimits:Orders` section
- No changes to `src/Domain/` or `src/Infrastructure/` (rate limiting is an API concern)

## Open questions

- [x] In-memory store sufficient, or do we need Redis? → **Resolved**: single-instance fine for current load; Redis waits for a second instance
- [x] Burst allowance (token bucket) vs strict fixed window? → **Resolved**: fixed window for v1
- [x] What to log on breach beyond Prometheus? → **Resolved**: Serilog Information level with `partner_id`, no body
- [x] What's the default limit, and can partners negotiate higher? → **Resolved**: default 100 req / 60s; per-partner overrides in `appsettings.json` keyed by `partner_id`; no runtime changes in v1 (config reload deferred)

## References

- ADR-001: Repository per aggregate (informs service layer placement)
- ADR-007: Dapper for data access (no DB change here, but consistent with stack)
- `docs/runbooks/orders-api-degraded.md` (will get a new diagnostic step)
- `docs/integrations/sftp-acme-bank.md` (partner contract referenced for retry behavior)
- Upstream cause: spec `2026-03-partner-retry-backoff`
```

### `specs/2026-05-orders-rate-limit/plan.md`

```markdown
# Plan: Rate limiting for the orders API

## Technical decisions

- Stack: .NET 8 ASP.NET Core middleware (consistent with the existing middleware in `src/Api/Middleware/` — see `AuthMiddleware`)
- Store: in-memory `ConcurrentDictionary`, expired buckets cleaned up by the service (single instance, per spec § Open Q1 resolution)
- Algorithm: fixed window, 60-second buckets per `partner_id` (per spec § Open Q2 resolution)
- Config binding: Options pattern; `RateLimitOptions` bound to `RateLimits:Orders` section
- Metrics: use existing `IMetricsCollector` interface (avoid adding a new dependency)
- Logging: Serilog Information on each 429 (per spec § Open Q3 resolution)

## Data model

No persistent storage. In-memory counter structure:

```
ConcurrentDictionary<string partnerId, RateLimitBucket>
  RateLimitBucket: { Count, WindowStart, ResetAt }
```

A bucket expires when `ResetAt < UtcNow`; the service drops it on the next call.

## File structure

```
src/Api/
├── Configuration/
│   └── RateLimitOptions.cs           # new — Options pattern binding
├── Middleware/
│   └── RateLimitMiddleware.cs        # new — the actual middleware
├── Services/
│   └── RateLimitService.cs           # new — counter logic, testable in isolation
├── Controllers/
│   └── OrdersController.cs           # modified — wire middleware
├── Program.cs                        # modified — register middleware + options
└── appsettings.json                  # modified — RateLimits:Orders section

tests/
├── Api.Unit/RateLimitServiceTests.cs     # new — window logic, options binding
└── Api.Integration/RateLimitTests.cs     # new — covers AC1–AC4, AC6
```

## Constraints

- Do NOT add Redis dependency (single-instance per spec)
- Do NOT use ASP.NET Core's built-in rate limiter for v1 — we keep a small custom middleware for consistency with the existing `AuthMiddleware` pattern; revisit if requirements outgrow it
- Do NOT block on GETs (only `POST /api/orders`)
- `Retry-After` MUST be integer seconds, not an HTTP-date — a partner client can't parse the date form (see `docs/integrations/sftp-acme-bank.md`)
- Counter mutations must be atomic per `partner_id` — naive read-then-increment races under load (added after load test; see `tasks.md` notes)
- Maintain consistency with existing middleware patterns in `src/Api/Middleware/AuthMiddleware.cs`

## Open questions

None — all resolved during spec review (see `spec.md` § Open questions).

## References

- `spec.md` (this folder)
- ADR-001 — Repository per aggregate
- `src/Api/Middleware/AuthMiddleware.cs` — middleware pattern to mirror
```

### `specs/2026-05-orders-rate-limit/tasks.md`

```markdown
# Tasks: Rate limiting for the orders API

## Implementation (in execution order)

- [x] 1. `RateLimitOptions.cs` + `appsettings.json` § `RateLimits:Orders` → verify: binding test passes, including a per-partner override
- [x] 2. `RateLimitService.IsAllowed(partnerId)` → verify: unit tests for under / at / over the limit, two partners, window rollover
- [x] 3. `RateLimitMiddleware` calling the service, wired to `POST /api/orders` only → verify: AC2 integration test passes (before this task it got 201); `GET /api/orders` unaffected
- [x] 4. Tests for AC1, AC3, AC4 → verify: green right away, since tasks 2–3 already cover them; each goes red when its rule is broken
- [x] 5. Counter `orders_rate_limit_breaches_total{partner_id}` → verify: test sees it go up by one per 429
- [x] 6. Serilog Information line on each 429 with `partner_id`, no body → verify: test finds the line in the log output

## Verification (against acceptance criteria)

- [x] AC1: first N requests return 201 — task 4
- [x] AC2: request N+1 gets 429 + `Retry-After` — task 3
- [x] AC3: independent counters per partner — tasks 2, 4
- [x] AC4: missing `X-Partner-Id` → 400 — task 4
- [x] AC5: limits come from `appsettings.json` — task 1
- [x] AC6: breach counter increments — task 5

## Post-merge

- [x] Update `docs/runbooks/orders-api-degraded.md` with a new "check rate-limit breaches" diagnostic step
- [x] Add a line to `CLAUDE.md` § Conventions: *"Per-endpoint middleware → `src/Api/Middleware/` with options bound from `appsettings.json`"*

## Notes (append as you work)

- [2026-05-15]: AC4 (missing `X-Partner-Id` → 400) is already enforced by existing `AuthMiddleware`. The AC4 test in task 4 is just a regression guard.
- [2026-05-16]: `MemoryCache` expiry had a timing edge case in tests. Switched to a dictionary with explicit cleanup; updated `plan.md`.
- [2026-05-16]: Load test (500 rps, single partner) exposed a race — two threads read-then-incremented the counter and both passed the limit. Switched to a per-`partner_id` lock in `RateLimitService`; added the atomicity constraint to `plan.md`.
- [2026-05-17]: The AC2 window-boundary test was flaky — it depended on wall-clock and failed when the 60s window rolled mid-test. Injected an `IClock` and froze time in the test, instead of a `Thread.Sleep` hack.
```

---

## Worked example 2 — the whole trio in one file

Pagination on a list endpoint: big enough to need decisions about *how* and *in what order*, too small for a folder. One file, `specs/2026-06-orders-pagination.md`:

```markdown
# Add pagination to `GET /api/orders`

## Spec — what & why

**Goal.** `GET /api/orders` returns every order in one response; for large partners
that means multi-megabyte payloads and slow queries. Add offset-based pagination with
sane defaults.

**In scope**
- `?page` and `?pageSize` query params on `GET /api/orders`
- Default `pageSize=50`; reject `pageSize > 200` with a 400
- Response envelope gains `page`, `pageSize`, `totalCount`

**Out of scope**
- Cursor / keyset pagination (offset is fine at current scale)
- Pagination on any other endpoint
- Sort controls (separate change)

**Acceptance criteria**
- [x] AC1: no params → first 50 orders + envelope (`page=1`, `pageSize=50`, `totalCount=N`)
- [x] AC2: `?page=2&pageSize=20` → orders 21–40
- [x] AC3: `?pageSize=500` → 400, message "pageSize exceeds max of 200"
- [x] AC4: `?page=999` past the end → 200 with an empty list (not an error)

## Plan — how

- Bind params via a `PaginationQuery` record with `[Range]` validation (max 200)
- Page in SQL, never in memory: `ORDER BY created_at DESC, id DESC OFFSET @skip ROWS FETCH NEXT @take ROWS ONLY` (Dapper) — the `id` tiebreaker keeps paging deterministic (see Notes)
- Get `totalCount` from a second statement in the same Dapper multi-query (one round trip)
- Wrap the existing `OrderDto[]` in a `PagedResult<OrderDto>` envelope
- Touch only: new `PaginationQuery.cs` + `PagedResult.cs`; modify `OrdersController.Get` and `OrderRepository.List`

## Tasks — in what order

- [x] 1. `PaginationQuery` + `PagedResult` records → verify: unit tests for the defaults and the 200 limit (AC3)
- [x] 2. `OrderRepository.List(skip, take)` with OFFSET/FETCH + count → verify: repo tests for the right slice, the total, and a page past the end (AC2, AC4)
- [x] 3. `OrdersController.Get` binds the query and returns `PagedResult` → verify: integration tests for AC1–AC4 over HTTP pass

## Notes

- Load test caught it: `ORDER BY created_at DESC` alone isn't deterministic (`created_at` isn't unique), so a boundary row jumped between pages 1 and 2. Added the `id` tiebreaker — folded into the Plan line above.
- Deep pages (`?page=900`) are slow: OFFSET scans then discards rows. Fine now (partners page shallow); when it bites, switch to the keyset pagination already parked in *Out of scope*.
```

The three sections still come in order, which is the point; the file count isn't. If the change grows, move the sections into `spec.md`, `plan.md` and `tasks.md` in a folder of the same name. Nothing gets rewritten. Go for three files when the plan or tasks get long, or when more than one person edits them.

---

## Worked example 3 — discovery (the first spec was wrong)

Not every feature can be specced up front. Ops asks for *"a view of which export batches need attention."* You can't write the acceptance criteria — **nobody knows what "needs attention" means** until someone looks at real batches. So [spike first, then write the spec](#when-you-cant-write-the-acceptance-criteria-yet).

**Spike (throwaway).** A half-day branch dumps every batch with its order statuses and age into a plain table; an ops operator looks at it. What you learn: they don't care about *status* — they scan for **stuck** batches (orders still `RDY` more than 2 h after the batch was created) and **partial** ones (some orders `SENT`, some still `RDY`). *"Needs attention"* just got a definition. Delete the branch.

**Then the thin spec** — a one-file trio. The part worth seeing is its acceptance criteria, and the Notes line implementation added:

```markdown
**Acceptance criteria**
- [x] AC1: a batch whose orders are still `RDY` more than 2h after it was created shows as `stuck`, with the hours-idle
- [x] AC2: a batch with some orders `SENT` and some still `RDY` shows as `partial`, with the unsent count
- [x] AC3: fully-sent batches are absent (not greyed out, not zero-count rows)

## Notes

- [2026-03-04]: **AC1 was wrong.** The first draft said *"list all batches ordered by
  status, newest first."* Building it, the ops reviewer pointed out they'd still have
  to eyeball every row to find the bad ones — a list of statuses isn't a "needs
  attention" view. Replaced it with the `stuck` / `partial` signals the spike had
  actually surfaced. Not merged yet, so not frozen: an in-place edit,
  not a new spec.
```

The whole file — spec, plan, and tasks, with the spike recorded as step 0 — is in the example app: [`examples/order-export/specs/2026-03-batch-status-view.md`](../examples/order-export/specs/2026-03-batch-status-view.md). There it also shows re-slicing: the feature was pulled ahead of another one once operators kept asking *"did my batch actually go out?"*

Even after the spike, the first criterion was wrong. That's ordinary. The spec wasn't merged, so fixing it took an edit and one dated line ([§ When the code shows the spec was wrong](#when-the-code-shows-the-spec-was-wrong)). Keep that line: it tells the next reader why the obvious list view isn't there.

---

*Related: [`flow-guide.md`](flow-guide.md) (the steps around this one), [`testing-guide.md`](testing-guide.md) (making the tests trustworthy), [`sdd-in-teams-guide.md`](sdd-in-teams-guide.md) (doing this with other people).*
