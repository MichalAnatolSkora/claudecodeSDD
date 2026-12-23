# PRD — Order Export platform

> Product requirements, humans-only (the agent reads specs, not this). See [`prd-guide.md`](../../../../guides/prd-guide.md). **Illustrative example**, part of `examples/order-export/`. The product is fictional.

**Date:** 2026-01

## Problem

We deliver daily order data to ~12 partner banks and logistics providers (e.g. `acme-bank`). Today an operator runs a manual export per partner, file formats vary, and a failed SFTP upload is often discovered hours later — sometimes by the partner. We keep no auditable record of what was sent, when, or whether it arrived. As we onboard more partners the manual process doesn't scale, and the missing audit trail is becoming a compliance problem.

## Users

- **Operations team** — trigger and monitor exports, chase failures. *Primary.*
- **Partner-integration engineers** — onboard a new partner, add or adjust a file format.
- *(Indirect)* **Partners** — receive the files; never touch the system.

## Success criteria (by the end of 2026)

1. **On-time delivery** — 99% of daily partner batches delivered within the agreed window, automatically.
2. **Auditable** — every batch has a record: which orders, which partner, when sent, success/failure, how many attempts.
3. **Resilient to transient failure** — a partner's SFTP being briefly down must not lose a batch; it retries and recovers with no manual work.
4. **Fast onboarding** — a new partner (format + schedule + credentials) is added in under a day, with no code change for a format we already support.

## In scope (v1)

- Scheduled exports per partner, in the partner's file format, delivered over SFTP.
- A record of every batch and every delivery attempt.
- Operators can see which batches need attention and trigger an export by hand.

## Out of scope

- No self-service partner portal.
- No real-time / streaming export — batch only.
- No parsing of partner-side acknowledgements (we confirm *delivery*, not downstream processing).

## Constraints

- Partners accept files over SFTP only, and set the format.
- Order data stays in the existing order database.

## Feature breakdown (slices → specs)

Vertical slices, walking-skeleton first. Each becomes one spec.

| # | Feature | Serves | Size | Depends on |
|---|---------|--------|------|------------|
| 1 | Walking skeleton: export one partner's `RDY` orders to XML, deliver by SFTP, record the batch | 1, 2 | M | — |
| 2 | CSV format option per partner | 4 | S | 1 |
| 3 | **Retry failed deliveries (backoff + dead-letter)** | **1, 3** | **M** | 1 |
| 5 | Operator batch-status view | 2 | M | 1 |
| 4 | Per-partner schedule configuration | 4 | S | 1 |

This example carries **feature 3** through the full trio (`spec → plan → tasks`) and the ADR it produced — see [`specs/2026-02-delivery-retry/`](../../specs/2026-02-delivery-retry/) and [`ADR-015`](../adr/ADR-015-delivery-retry-backoff.md).

> This table is the era's **backlog** — the one part of the PRD that stays editable after it freezes. Re-slicing re-orders it: feature 5 was pulled ahead of 4 once live exports showed operators needed visibility first. **No status column:** what's shipped is what's merged under `specs/`, and git already shows that (see [`prd-guide.md`](../../../../guides/prd-guide.md)).

## Risks and unknowns

- Partner SFTP reliability varies — the retry policy must be tunable per partner. *(Resolved in feature 3 / ADR-015.)*
- Order volume spikes at month-end — batch file sizes must stay within partner limits. *(Tracked; out of scope for feature 3.)*

---
*Illustrative PRD for the SDD examples set.*
