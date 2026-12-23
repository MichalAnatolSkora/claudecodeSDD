# Writing a Good PRD (Per Era, For Humans)

> A page or two on what you're building and why, agreed before anyone writes a spec. How to write one, two worked examples, and how to cut it into features. (Where a PRD sits among the other documents: [overview § The PRD Layer](spec-driven-development-guide.md#the-prd-layer).)

---

## Table of Contents

1. [Why write a PRD — and when](#why-write-a-prd--and-when)
2. [PRD formats — pick the right shape](#prd-formats--pick-the-right-shape)
3. [Anatomy of a PRD, section by section](#anatomy-of-a-prd-section-by-section)
4. [Worked example 1 — Original launch (B2B billing platform)](#worked-example-1--original-launch-b2b-billing-platform)
5. [Worked example 2 — Era 2 (multi-currency expansion)](#worked-example-2--era-2-multi-currency-expansion)
6. [Era boundary heuristics — when do you need a new PRD?](#era-boundary-heuristics--when-do-you-need-a-new-prd)
7. [AI-assisted PRD authoring](#ai-assisted-prd-authoring)
8. [Review](#review)
9. [From PRD to features](#from-prd-to-features)
10. [PRD-specific anti-patterns](#prd-specific-anti-patterns)

---

## Why write a PRD — and when

**Write one when more than one person has to agree, or when building the wrong thing would be expensive.** Finding out on paper that you're solving the wrong problem costs an afternoon. Finding out in shipped code costs weeks.

**Skip it when** you're working alone, or the what and why fit in a paragraph. Put that paragraph in the spec's Goal and move on.

A PRD covers a product or a release *era*, not a feature. It's for people: the agent helps draft it and slices it into features, but builds from specs. Once the era ships it freezes, except for its Feature breakdown. New direction, new PRD.

Base it on something. *"About six customer conversations"* is honest and enough.

---

## PRD formats — pick the right shape

- **One page** when the decision is mostly made and you want everyone on the same version of it.
- **One or two pages** otherwise. This is what [`templates/PRD.md`](../templates/PRD.md) and `/sdd-prd` give you.
- **Big bet?** Borrow a trick from Amazon: write the press release first, as if it had already shipped. If you can't make it sound worth having, the idea isn't ready.

Longer formats exist for regulated industries and large organisations. A team of ten doesn't need one.

---

## Anatomy of a PRD, section by section

The sections of [`templates/PRD.md`](../templates/PRD.md), one by one.

### Problem (1–2 paragraphs)

What pain are you solving, *for whom*, and how does it manifest today? A good problem statement has:

- A specific user or user segment (not *"users"* generically)
- A concrete behavior / cost / friction they experience now
- A hint at why this hasn't already been solved

**Bad:** *"Users want better dashboards."*
**Good:** *"Mid-market finance teams (50–500 employees) currently export bank transactions to CSV and manually reconcile against invoices in Excel, losing 8–12 hours per month per controller. Existing accounting software handles the bookkeeping but lacks the reconciliation workflow."*

### Users

Who exactly is this for? Specificity matters more than feels natural.

- Job title (often)
- Company size / org size (B2B)
- Demographic (consumer)
- Skill level / sophistication
- Frequency of use (daily? occasional?)

If you can't list the user precisely, the rest of the PRD will drift.

### Success criteria

One number that captures the bet, at most two supporting ones, each with a date: *"50 paying companies within 12 months of launch"*.

If you can't put a number on it, it isn't a criterion: *"users love it"*, *"best in class"*, *"engagement"* without a definition. And don't confuse activity with outcome. People clicking the new button is a hint, not success.

### In scope (v1)

What you're going to build in this era, at the *product* level — not implementation. 3–5 sentences. Reference patterns the reader recognizes (*"like Stripe Dashboard, but for…"*) when it helps clarity.

Do **not** include:
- Specific libraries, frameworks, databases, ORMs
- File layouts, class names, API shapes
- Test strategies
- Anything an engineer would put in a spec or plan

If you find yourself writing those, you're writing a spec, not a PRD.

### Out of scope (deliberately, not now)

What you're *not* doing in this era, even if it's tempting. List what a reasonable reader might assume is included:

- Adjacent features that look related but aren't
- Platforms you're not supporting
- User segments you're explicitly not targeting
- Integrations you'll skip
- "Future" capabilities someone might confuse with this era

### Constraints

What's fixed, regardless of preference:

- **Technical** — must integrate with existing system X, must work offline, must run on legacy browsers
- **Legal/regulatory** — GDPR, HIPAA, SOC 2, country-specific data residency
- **Business** — budget, deadline, headcount, vendor contracts
- **Cultural** — *"can't break the current self-service flow"*, *"can't require a sales call"*

Constraints define the option space the team must work within. Without them, the spec writers will propose solutions that don't fit reality.

### Risks and unknowns

What could make this fail? What are you taking on faith?

- *"We assume partner banks will sign data-sharing agreements within 6 months"*
- *"We're betting the SMB segment will pay $X/month for this"*
- *"Risk: existing integrations team is at capacity; this depends on contractor pipeline"*

Surfacing these makes the unspoken explicit. Often resolves disagreements that would otherwise emerge during implementation.

### References (optional but useful)

- Customer interviews / research findings
- Competitive analysis
- Internal discussions / decision documents that led to this PRD
- Related prior PRDs (especially for era-2+ PRDs)
- Concept-level product mocks, if any — as frozen exports in `docs/prd/assets/`, frozen with the PRD; the live design file stays outside the repo, linked here. (Per-feature mockups belong to the feature's spec instead — see [`spec-plan-tasks-guide.md`](spec-plan-tasks-guide.md) § "Mockups and visual artifacts".)

---

## Worked example 1 — Original launch (B2B billing platform)

A neutral, fictional B2B billing platform. This is the *original era* PRD, the one that ships with v1.

```markdown
# PRD: Ledger — B2B Billing Reconciliation for Mid-Market Finance

**Date:** 2025-12-08

## Summary

Mid-market finance teams (50–500 employees) spend 8–12 hours per controller per
month manually reconciling bank transactions against invoices. Existing accounting
software handles bookkeeping but not reconciliation. **Ledger** is a SaaS workflow
tool that ingests bank-feed and accounting-system data, surfaces unmatched
transactions, and lets controllers reconcile in a fraction of the time.

## Problem

Finance teams use accounting platforms (QuickBooks, Xero, NetSuite) for the
ledger of record. They use bank feeds (Plaid, MX) to see incoming and outgoing
money. But **reconciliation is the gap**: matching what the bank says happened
against what the books say should have happened.

Today, controllers:
- Export bank feed to CSV
- Export accounting-system transactions to CSV
- VLOOKUP / sort / mentally diff in Excel
- Mark matches; investigate mismatches manually
- Re-import results into the accounting system

This takes 8–12 hours/month per controller (from interviews with 20
mid-market controllers, Q3 2025). The pain scales linearly with
transaction volume.

## Users

- **Primary:** Controllers at companies with 50–500 employees, transacting 500–5,000
  bank movements per month, using one of QuickBooks Online / Xero / NetSuite
- **Secondary:** Accounting managers who supervise the reconciliation process
- **NOT a target:** SMBs (<50 employees — too few transactions to justify the
  cost), enterprises (>500 employees — they need ERP integration, out of scope)

## In scope (era 1)

Web SaaS app. Users connect their accounting system and their bank feeds via
existing aggregator APIs. Ledger pulls transactions from both sides nightly,
runs a matching algorithm (exact match + heuristics for partial matches), and
presents an "unmatched queue" the controller works through in the UI. Confirmed
matches sync back to the accounting system.

## Success criteria (12 months post-launch)

- **Primary:** 50 paying companies on a $200–500/month tier (≈ $200k ARR)
- **Activation:** New customer reconciles their first month within 14 days of signup
- **Retention:** < 5% monthly churn after month 3

## Constraints

- **Technical:** Must integrate with QuickBooks Online, Xero, NetSuite (in that
  order of priority) and Plaid + MX. No on-prem version in era 1.
- **Legal:** SOC 2 Type 1 within 6 months of GA. GDPR compliance from day 1.
- **Business:** $1.2M seed budget; team of 5 engineers + 1 PM + 1 designer; ship
  v1 within Q1 2026.

## Out of scope (deliberately, era 1)

- Multi-currency support (US-only in era 1)
- Custom matching rules / per-customer ML (heuristics are enough for v1)
- Mobile app (web-only)
- ERP integrations (SAP, Oracle) — enterprise segment is era 2+
- Audit-trail export for tax purposes (post-v1 enhancement)
- White-label / OEM offering
- Direct integration with bank APIs (we rely on aggregators for v1)

## Risks and unknowns

- **Assumption:** Mid-market controllers will pay $200–500/month for reconciliation
  alone (separate from their accounting platform). Validated in 14/20 interview
  conversations; not yet validated commercially.
- **Risk:** Plaid / MX coverage of mid-market US banks is uneven; some prospects
  may have banks neither aggregator supports.
- **Risk:** Accounting-system APIs (QB / Xero / NetSuite) are notoriously
  inconsistent. We may need 60% of engineering effort on data plumbing, not UI.

## References

- Customer interviews 2025-Q3 (20 participants, summary in `docs/research/2025-Q3-finance-interviews.md`)
- Competitive analysis: Vic.ai, Centime, Botkeeper (`docs/research/2025-Q3-competitive.md`)
- Founder origin story / problem articulation: `docs/research/2025-08-founder-memo.md`
```

Nothing in it about languages, databases, file layout or tests. Those belong in specs, plans and ADRs.

---

## Worked example 2 — Era 2 (multi-currency expansion)

Same platform, two years later. The team has hit product-market fit in the US ($350k ARR, 75 customers); now they're expanding to European mid-market. This requires a new PRD because the user segment, regulatory constraints, and core matching logic all change.

```markdown
# PRD: Ledger Era 2 — Multi-Currency for European Mid-Market

**Date:** 2027-Q2 kickoff
**Builds on:** `docs/prd/2025-12-original-prd.md`

## Why this is a new PRD (not a feature in era 1)

European mid-market reconciliation differs from US in ways that touch every
layer of the product:

- **Multi-currency** in every transaction (US-only assumed single currency)
- **VAT reconciliation** as a first-class workflow (US has no VAT)
- **SEPA / IBAN payments** instead of ACH (different bank-feed semantics)
- **Pan-European customers** want consolidated reporting across countries
- **GDPR data residency** — some customers require EU-only data storage

These aren't "add a currency dropdown" features. They reshape the matching
engine, the schema, the bank-feed integration layer, and the reporting model.
A separate PRD makes the era boundary explicit.

## Summary

Extend Ledger to support EU mid-market finance teams, with first-class
multi-currency, VAT reconciliation, SEPA/IBAN bank-feed support, and EU data
residency. Target launch: Q4 2027 in the UK, DE, FR.

## Problem

EU mid-market finance teams have the same reconciliation pain as US controllers
(see era 1 PRD), but compounded by:
- Daily FX movements across customer / supplier accounts
- Quarterly VAT filing that requires matching transactions to VAT-classified
  invoices
- Pan-European operations: customers running ops across UK / DE / FR / NL want
  one view, in their reporting currency

Existing US reconciliation tools (us included) treat currency as an afterthought.
Local incumbents (e.g., per-country accounting tools) don't cross borders. A
unified EU offering is the gap.

## Users

- **Primary:** Controllers at companies with 50–500 employees operating in 2+
  EU countries, transacting in 2+ currencies (typically EUR + GBP, or EUR + USD
  via a US subsidiary)
- **Secondary:** Group financial controllers consolidating across subsidiaries
- **NOT a target:** Single-country, single-currency UK SMBs (existing UK
  accounting tools cover this segment well); enterprise (still out of scope)

## In scope (era 2)

Add multi-currency to the matching engine (with daily FX rate ingestion and
configurable rounding), build a SEPA/IBAN aggregator layer, add VAT
classification at the transaction level, build a consolidated reporting view
across currencies, and ship an EU data-residency tier (workloads pinned to
Frankfurt or Dublin region).

## Success criteria (12 months post-EU launch)

- **Primary:** 30 paying EU companies on a €250–600/month tier (≈ €120k EU ARR)
- **Activation:** EU customers complete their first cross-currency reconciliation
  within 21 days of signup (allowing for slower commercial onboarding)
- **Retention:** < 6% monthly churn (slightly higher than US benchmark; EU sales
  cycles run longer)
- **No regression:** US churn unchanged from era-1 baseline of 4%

## Constraints

- **Technical:** EU data residency for EU customers — workloads pinned to
  AWS eu-central-1 (DE) or eu-west-1 (IE). Cross-region traffic minimized.
- **Legal:** GDPR strict; explicit data-processing agreements with all bank-feed
  partners. UK-specific (post-Brexit) data handling for UK customers.
- **Business:** €2M EU expansion budget; hire local PM in DE and CSM in UK.
  Maintain US team velocity — EU expansion can't slow US roadmap.
- **Continuity:** Existing US customers experience zero disruption (no breaking
  schema migrations, no downtime, no UI changes that confuse them).

## Out of scope (deliberately, era 2)

- Asia-Pacific expansion (era 3, if ever)
- Cryptocurrency reconciliation (interesting but no demand signal yet)
- Enterprise segment (still era 3+)
- Localization beyond English (we'll ship English-only UI in EU for era 2; FR/DE
  localization is era 2.5 if customer demand warrants)
- Mobile app (still web-only)

## Risks and unknowns

- **Assumption:** Multi-currency support is the actual blocker for EU customers,
  not localization or sales presence. (Validated in 11/15 EU prospect conversations
  Q1 2027; not yet validated commercially.)
- **Risk:** SEPA aggregator landscape is more fragmented than Plaid/MX in the
  US. May need to support 3+ aggregators (Plaid is launching EU coverage but
  isn't comprehensive; Truelayer / Tink / Yapily are alternatives).
- **Risk:** VAT reconciliation might be too country-specific to handle generically;
  we may need per-country VAT rule packs (DE, UK, FR distinct).

## References

- Era 1 PRD: `docs/prd/2025-12-original-prd.md`
- EU prospect interviews 2027-Q1 (`docs/research/2027-Q1-eu-prospects.md`)
- SEPA aggregator landscape analysis (`docs/research/2027-Q1-sepa-aggregators.md`)
- Postmortem from failed German pilot, Q4 2026 (`docs/postmortems/2026-Q4-de-pilot.md`)
```

It says why it's a new PRD, builds on the old one instead of replacing it, and its risks are about new countries and rules rather than a new product. Both stay in the repo: the first explains why the US product looks the way it does.

---

## Era boundary heuristics — when do you need a new PRD?

Write a new one when the *direction* changes. Signs of that:

- The people buying it aren't the ones the PRD describes.
- You're deliberately building things its Out of scope ruled out.
- You compete against different alternatives than before.
- You'd have to explain the product differently to existing customers.

Another integration, a better algorithm, a settings page, performance work: those are specs. Most products have one PRD for years.

---

## AI-assisted PRD authoring

| You have | Run | What happens |
|----------|-----|--------------|
| an idea | `/sdd-prd "<idea>"` | It sketches the PRD, marks its guesses, and asks you what it can't know |
| a working PoC | `/sdd-prd <path>` | It reads *what* the code does and asks you *why*. It never writes specs for code that already exists |
| a draft | `/sdd-check <path>` in a fresh session | It lists what's vague, missing or contradictory |
| an accepted PRD | `/sdd-prd` | It proposes the [slices](#slicing-the-prd-into-features) |

The agent can't make product decisions. It will also happily invent competitors and statistics, so check every name and number.

After a PoC, the normal rules start with the *next* change: harden the prototype through a fresh spec, or treat it as existing code and write specs only for what you change.

---

## Review

One other person reads it in a PR, ideally whoever will build it. Merged means accepted; there's no status to flip. If it sits unmerged for weeks, decide: change it or drop it.

What they look for is the PRD list in [`/sdd-check`](../templates/.claude/commands/sdd-check.md), plus the one thing no list covers: *do I believe this?*

---

## From PRD to features

### Slicing the PRD into features

`/sdd-prd` on an accepted PRD drafts the list; you cut and reorder it. This is the hardest judgment call in the whole flow, and the agent knows less than you do about what depends on what. What to look for:

**Slice vertically.** Each feature runs through every layer and gives someone something they can see. For an order-export platform:

- *Bad first slice:* "build the database schema for every export type". Nobody can use it, and nothing proves it's right.
- *Good first slice:* "one partner's orders → XML → SFTP, triggered by hand". Thin and ugly, but it proves the whole path works.

**Start with the thinnest thing that works end to end** (the *walking skeleton*), even with the boring parts hardcoded. Then thicken it.

**Check it against the success criteria.** A criterion with no feature means you missed one. A feature that serves no criterion probably doesn't belong.

**A few days each.** Bigger, split it. A one-liner, fold it into a neighbour.

**Expect the list to change.** Shipping a slice tells you things the PRD couldn't. Re-run `/sdd-prd` after one ships and let it reorder what's left. If you're re-slicing without having shipped anything, stop and build the first one.

The list lives in the PRD's `## Feature breakdown`, or in your issue tracker if that's where you plan. No status column: what's merged under `specs/` is what shipped. Each row gets a spec when you pick it up, not before.

## PRD-specific anti-patterns

1. **Marketing copy.** *"Revolutionizing how modern teams reconcile…"* If a customer couldn't read it and say *"yes, that's me"*, rewrite it with a job title, a behaviour and a cost.
2. **Everything is in scope.** Twenty features, nothing ruled out. The missing exclusions are the arguments you'll have later.
3. **Technology in the PRD.** *"React and Postgres, with microservices"* settles things before anyone has thought about them. It belongs in a plan or an ADR.
4. **Vague risks.** *"Technical risk"* says nothing. *"If aggregator coverage is uneven, we can't serve about a third of prospects at launch"* does.
5. **Editing the old PRD for a new direction.** It ends up describing a product that never existed. Write a new one.

---

*Next: [`spec-plan-tasks-guide.md`](spec-plan-tasks-guide.md), for each feature you slice out.*
