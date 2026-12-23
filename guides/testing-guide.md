# Testing in SDD: Tests the Agent Writes (and You Verify)

> The agent writes the tests; you make sure they'd notice if something broke. The spec's **acceptance criteria are the test contract**, and a green suite is a claim, not proof.

---

## Table of Contents

1. [Where testing lives in SDD](#where-testing-lives-in-sdd)
2. [TESTING.md — the conventions the agent reads](#testingmd--the-conventions-the-agent-reads)
3. [From acceptance criteria to tests](#from-acceptance-criteria-to-tests)
4. [TDD with an agent (red → green)](#tdd-with-an-agent-red--green)
5. [Getting good tests out of the agent](#getting-good-tests-out-of-the-agent)
6. [Don't trust green — verify the agent's tests](#dont-trust-green--verify-the-agents-tests)
7. [What to test (pragmatic coverage)](#what-to-test-pragmatic-coverage)
8. [AI-assisted testing prompts](#ai-assisted-testing-prompts)
9. [Anti-patterns](#anti-patterns)

---

## Where testing lives in SDD

- **The spec's acceptance criteria** are the tests, written in English first: *"POST /api/orders with no `X-Partner-Id` → 400"*.
- **The tasks** say when each gets written. A task is a test plus the code that passes it.
- **`TESTING.md`** tells the agent how tests are done here, so it doesn't make up its own style.
- **`/sdd-build`** runs the loop and breaks the code at the end.

---

## TESTING.md — the conventions the agent reads

`TESTING.md` is to tests what `CLAUDE.md` is to code: the short, durable file that stops the agent from inventing its own conventions. Without it, the agent picks a framework, a folder, a mocking style, and a naming scheme on every session — and they drift.

Keep it short. It should answer the questions the agent would otherwise guess:

- **Framework + runner** — what you use (xUnit / Jest / pytest / …) and how tests run (`dotnet test`, `npm test`).
- **Where tests live** — folder and naming (`tests/`, `*.Tests`, `*_test.py`), and how unit vs integration are separated.
- **Unit vs integration boundary** — what's a unit test here, what needs the real thing (DB, HTTP). *"Repository tests run against Testcontainers Postgres, not mocks."*
- **What to mock (and never mock)** — the rule that prevents over-mocking. *"Mock outbound HTTP and the clock; never mock the type under test or the database."*
- **Test data / fixtures** — how to build test data (builders, factories, fixtures) and where shared ones live.
- **What "done" means** — coverage expectations (a target, or "cover every AC + the gnarly paths") and what doesn't need a test (trivial getters, generated code).

A copy-pasteable starting point lives at [`templates/TESTING.md`](../templates/TESTING.md). Write it when you notice you're correcting the agent on the same test convention again. Until then the test command in `CLAUDE.md` is enough.

---

## From acceptance criteria to tests

The cleanest agent task in all of SDD is "turn these acceptance criteria into tests" — because the ACs are already concrete.

- **One AC → at least one test.** If an AC needs three cases (happy, missing field, over-limit), that's three tests, all tracing to the same AC.
- **Phrase ACs as test names.** *"Same partner over N requests in window W → 429 with `Retry-After`"* becomes a test name almost verbatim. Vague ACs (*"rate limiting works"*) produce vague or fake tests — sharpen the AC first.
- **The Verification section is the coverage gate.** `TASKS.md` maps every AC to its test; "ready to merge" means every row is green. You don't chase a coverage *percentage* — you chase *every AC has a test that would fail if the behaviour broke*.

If an AC is hard to write a test for, that's a signal the AC is vague or the design is untestable — fix it in the spec/plan, not by writing a weaker test.

---

## TDD with an agent (red → green)

This is what `/sdd-build` does for each task:

1. **Red** — write the failing test for the next AC *first*. Run it; confirm it fails **for the right reason** (the behaviour is missing — not a typo, not a missing import).
2. **Green** — implement the minimum to pass it. Run; confirm green.
3. **Next** — on to the next one. A test that passes straight away because earlier work already covered it is fine; keep it.

Why red-first matters with an agent specifically: a test written *after* the code tends to assert whatever the code already does — **including its bugs**. A test written *before* asserts what the AC says *should* happen. The order is a cheap guard against the agent rubber-stamping its own implementation.

**Prompt:**

```text
Implement only AC2 from spec.md. First write the failing test (name it after the AC),
run it, and show me it fails for the right reason. Then write the minimum code to
pass it, and run the suite. Don't touch other ACs.
```

**When NOT to test-first.** Red-first is the default for AC-driven work, not a universal law:

- **Spikes / prototypes** — you're going to throw the code away; tests on throwaway code are waste. Write what you *learned* into the spec instead.
- **Exploratory UI work** — you don't know what right looks like until you see it. Pin the behaviour with tests once it settles.
- **Legacy code without seams** — you can't red-first what you can't instantiate. Start with characterization tests (assert what it does *today*), then refactor toward testability.

---

## Getting good tests out of the agent

The agent's tests are the output **most likely to be confidently wrong** — plausible, green, and proving nothing. Know the failure modes and prompt against them:

- **Tautological / always-green** — asserting on a value the test computed the same way the code does, or `assert x == x`. *Guard:* the test must fail if you break the behaviour (next section).
- **Testing the implementation, not the behaviour** — asserting on private calls, internal state, or exact log strings. *Guard:* "assert on observable behaviour — the response, the persisted row, the return value — not on how it's computed."
- **Over-mocking** — mocking the very thing under test, or mocking so much the test only verifies the mocks. *Guard:* the `TESTING.md` mocking rule — mock the edges (HTTP, clock), never the unit under test or the DB.
- **Happy-path only** — one passing case, no edge or error cases. *Guard:* "for each AC, include the failure and boundary cases, not just the success."
- **Asserting incidental detail** — pinning exact timestamps, ordering, whitespace, full-object equality. *Guard:* assert the part the AC cares about; brittle tests get deleted, not maintained.

**Prompt:**

```text
Review these tests against the spec's acceptance criteria. For each test:
- does it assert observable behaviour, or implementation detail?
- would it still pass if the feature were broken? (if yes it's worthless — flag it)
- does it over-mock — mock the type under test or the database?
- are the error/boundary cases covered, not just the happy path?
List the weak tests and how to fix them. Don't rewrite yet.
```

---

## Don't trust green — verify the agent's tests

A passing suite proves nothing if the tests don't actually exercise the behaviour. The cheapest possible check:

> **Break the code on purpose. The test must go red.**

Comment out the rate-limit check, or return the wrong status, and run the test that's supposed to cover it. If it stays green, the test is theatre — it isn't testing what it claims. This is mutation testing by hand, and at 1–10 it's enough: you don't need a mutation framework, you need ten seconds of *"did this test even fire?"*

Treat the agent's tests like any other agent output: **review them.** The trio guide's rule applies — the agent's plausible-sounding fills are most likely wrong exactly where they matter (the assertions). A green checkmark from the agent is a claim, not a proof.

---

## What to test (pragmatic coverage)

Coverage targets are a trap for small teams. Test by *value at risk*, not by percentage:

- **Always:** every acceptance criterion; the gnarly/risky bits (money, auth, concurrency, data migrations — anything you'd be scared to break).
- **Usually:** integration tests over the real seams (DB, HTTP) where the bugs actually live — for a 1–10 team these catch more than a wall of mocked unit tests.
- **Skip:** trivial getters/setters, framework glue, generated code, and anything a type-checker already guarantees.
- **Don't** chase a percentage. Weak tests raise the number just as well as real ones.

The 1–10 default: **a thin layer of integration tests on the ACs and the scary paths, plus unit tests where the logic is dense.** Grow it when a class of bug keeps escaping.

**Integration tests need infrastructure.** Standing up the real thing (e.g. Testcontainers) means Docker has to be available *everywhere the suite runs* — your machine, CI, and the agent's environment; a suite the agent can't run is a loop it can't close. Keep the integration layer thin on purpose: real dependencies are slow, and a fat integration suite turns the run-fix loop into a wait. And put the exact run command (plus any setup, like starting Docker) in `TESTING.md`, so the agent can run the suite unaided.

---

## AI-assisted testing prompts

Beyond the review prompt above, two that come up:

- **Missing edge cases** — *"List the edge and error cases these tests don't cover (empty, null, boundary, concurrent, malformed). Don't write them yet."* Then pick.
- **Flaky test** — *"This test is flaky. Find what makes it non-deterministic (clock, order, shared state, real I/O) and fix that. Don't add a sleep."*

---

## Anti-patterns

1. **Tests written afterwards to hit a number.** They assert what the code does, bugs included.
2. **Hundreds of green tests that never go red.** Break something and see.
3. **Testing the mocks.** If everything is mocked, that's all you've tested.
4. **Snapshots of everything.** Nobody reads them; everybody re-approves them.

---

*Related: [`spec-plan-tasks-guide.md`](spec-plan-tasks-guide.md) (writing criteria you can test), [`templates/TESTING.md`](../templates/TESTING.md).*
