# SDD in Teams (1–10 People)

> What changes when a second person joins. Not much: every document gets one owner, someone else reads the spec, and docs change in the same PR as the code.

---

## Table of Contents

1. [What changes when you add people](#what-changes-when-you-add-people)
2. [Who owns what — one name per artifact](#who-owns-what--one-name-per-artifact)
3. [How review works](#how-review-works)
4. [Spec lifecycle](#spec-lifecycle)
5. [ADRs: the shared decision log](#adrs-the-shared-decision-log)
6. [The solo case (the floor)](#the-solo-case-the-floor)
7. [Onboarding someone new](#onboarding-someone-new)
8. [Failure modes that actually hit small teams](#failure-modes-that-actually-hit-small-teams)

---

## What changes when you add people

Alone, the only victim of a stale document is future-you. With two people, the documents are how you avoid stepping on each other and reopening settled questions. So three things start to matter: who owns each document, that the spec comes *before* the code (otherwise there's nothing to review against), and that docs get updated along with the code.

The test for any rule here: *would it help two people?* If not, skip it.

---

## Who owns what — one name per artifact

In a team of 1–10, everyone wears several hats. Job titles don't matter; one thing does: **each artifact has one named owner, never "the team."** A document the whole team owns is one nobody updates.

You don't need nine roles. In practice a small team has three hats, and one person often wears two:

- **Driver** — whoever's making the change. Writes the spec/plan/tasks, implements, merges it.
- **Reviewer** — someone *other than* the driver. Checks scope ("is this what we meant to build?") and sanity ("does the plan fight an ADR?").
- **Keeper** — the most senior engineer or the founder. Owns the stable layer (`CLAUDE.md`, `ARCHITECTURE.md`, the active-ADR list) and breaks ties.

A rough owner per artifact:

| Artifact | Owner |
|----------|-------|
| `SPEC.md` / `PLAN.md` / `TASKS.md` | the driver of that change |
| an ADR | the engineer who proposed it (until accepted) |
| `CLAUDE.md`, `ARCHITECTURE.md`, active-ADR list | the keeper |
| `PRD.md` | the founder or PM (frozen after v1) |
| `DOMAIN.md` / glossary | whoever knows the domain best |
| a runbook entry | whoever resolved the incident |

You don't need owner or status headers in the files: `git blame` and the PR already say who and when. Add an `Owner:` line if it really isn't obvious.

---

## How review works

**Review the spec before the code, not with it.** When `/sdd-spec` shows you the spec, tell it to commit the spec on a branch and stop there. Push it and open a draft PR. The other person answers one question: *is this what we want?* It takes ten minutes, and it's the only review that can stop you building the wrong thing. Once it's agreed, `/sdd-spec specs/<slug>` carries on with the plan. For a bug fix, skip this.

**Then review the code against the spec.** Does each criterion hold? Is there anything nobody asked for?

If nobody gets to it within a day, ask once, then go ahead with the build. A spec nobody read is a risk you can take knowingly; a week of waiting is worse.

A checklist in the PR template keeps the docs moving with the code:

```markdown
- [ ] Implements: specs/YYYY-MM-slug
- [ ] CLAUDE.md / ARCHITECTURE.md / DOMAIN.md updated, or nothing changed there
```

---

## Spec lifecycle

On a branch, a spec is a draft and may change. Merged, it's history. There's no status to maintain. ([Details](spec-driven-development-guide.md#spec-status-lifecycle).)

When two people collide:

- **Two specs overlap** — the keeper decides who does what before either gets built.
- **You disagree about scope** — the keeper decides, the same day.
- **It's someone else's spec** — comment, don't edit.

---

## ADRs: the shared decision log

ADRs pay off most in a team: a decision that's written down doesn't get reopened every time someone new reads the code. Whoever makes the decision writes the ADR; the keeper agrees by approving the PR. A `Proposed` ADR that sits for weeks is worse than none, because people start working around it. Decide or drop it. → [`adr-guide.md`](adr-guide.md)

---

## The solo case (the floor)

**`CLAUDE.md`, specs, and an ADR now and then.** Skip the PRD and everything about owners and reviews.

What you lose is the second pair of eyes on the spec. The closest substitute is `/sdd-check` in a fresh session, or sleeping on the acceptance criteria.

---

## Onboarding someone new

Keep it to a day, not a reading week:

1. `README.md` → `CLAUDE.md` → `ARCHITECTURE.md` — what it is, the conventions, the shape.
2. Skim the active ADRs; read the 2–3 most relevant in full.
3. Browse the last few shipped specs in `specs/` for real examples.
4. Ship a small first PR *with* a real spec — even 20 lines — so they run the spec → PR → docs-update loop once.

If they get stuck, the docs have a gap. Have them fix it; that's their second PR.

---

## Failure modes that actually hit small teams

1. **"The team owns it."** Nobody does. One name per document.
2. **Specs written after the code**, to satisfy the process. If that's what happens, the change didn't need a spec, or the process isn't helping. Find out which.
3. **One person writes all the docs.** When they leave, it stops. Whoever makes the change writes its spec.
4. **Docs updated "later".** Same PR, or it won't happen.

Past about ten people you'll want more: who's responsible for what in writing, rules between teams, sign-offs. Add the one piece you need, when you need it.

---

*Related: [`spec-plan-tasks-guide.md`](spec-plan-tasks-guide.md), [`adr-guide.md`](adr-guide.md), [`claude-md-guide.md`](claude-md-guide.md).*
