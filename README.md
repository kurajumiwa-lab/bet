# bet

An operating system for the African collective economy: programmes that groups
use to organise, finance, execute and document activity together.

The social feed, newspaper, marketplace and events directory are how people find
us. The programmes are why they stay. A programme is a small, self-contained
application with members, rules, permissions, money, records, tasks, approvals
and reports — a chama, an estate water project, a buying club, a work crew, a
family obligations register.

## Status

**Pre-code.** This repository currently contains decisions and an economic
model, not an application. That is deliberate: three of the decisions below are
expensive to reverse, and one of them has more effect on the unit economics than
any pricing choice we are likely to make.

## The four findings that shaped the architecture

1. **On small tickets, the M-Pesa rail costs more than our fee earns.** Below
   ~KES 11,400 per transaction, a flat paybill fee exceeds a 0.5% platform fee.
   → we never take custody of funds. ([ADR 0002](docs/adr/0002-collection-model.md))
2. **That single choice moves payback 5–19×** on the programmes the business is
   built on, before any pricing change.
3. **Utility ARPU beats attention ARPU ~7×**, and it is contractual.
4. **KES 100M ARR is USD 0.78M.** Subscriptions cannot carry venture scale here;
   procurement take must.

All four are computed, not asserted: `python3 docs/economics/edge-model.py`.
Change a constant and they either survive or they don't.

## Decisions

| ADR | Decision |
|---|---|
| [0001](docs/adr/0001-record-architecture-decisions.md) | Record decisions as ADRs |
| [0002](docs/adr/0002-collection-model.md) | Group-owned collection rail; never take custody of funds |
| [0003](docs/adr/0003-ledger-design.md) | Double-entry, append-only, hash-chained journal |
| [0004](docs/adr/0004-payment-ingestion.md) | Idempotent ingestion and reconciliation first |
| [0005](docs/adr/0005-tenancy-identity-permissions.md) | One identity, per-programme profiles, RLS tenancy |
| [0006](docs/adr/0006-offline-and-sync.md) | Client-generated IDs and an offline mutation queue |
| [0007](docs/adr/0007-programme-execution-model.md) | Declarative rules engine; defer executable mini-apps |
| [0008](docs/adr/0008-notification-channels.md) | Channel routing is a margin control |

## Reference schema

`db/schema/` holds the shape of the ledger, payment ingestion and tenancy in
Postgres. **These are reference DDL, not applied migrations** — no database has
run them.

| File | Contents |
|---|---|
| [`0001_tenancy.sql`](db/schema/0001_tenancy.sql) | Accounts, programmes, members, RLS, `FORCE ROW LEVEL SECURITY` |
| [`0002_payments.sql`](db/schema/0002_payments.sql) | Provider events, idempotent ingest, exception queue |
| [`0003_ledger.sql`](db/schema/0003_ledger.sql) | Journal, deferred balance constraint, immutability, hash chain |

Apply in numeric order.

## Economics

`docs/economics/edge-model.py` — dependency-free, hard-coded, runnable.
See [docs/economics/README.md](docs/economics/README.md) for the findings, the
sourced inputs, and the assumptions that decide the answer.

```bash
python3 docs/economics/edge-model.py
```

## Design

Two prototypes, each a single self-contained HTML file with no dependencies —
open either in a browser, or serve `docs/design/` and browse both.

- [docs/design/wasta-discovery.md](docs/design/wasta-discovery.md) — the lower
  homepage as a **discovery dashboard**: desktop navigates, discover finds,
  network engages. [Prototype](docs/design/wasta-discovery/index.html) — toggle
  *New network / Established* to see why geography cannot be the primary feed at
  launch.
- [docs/design/wasta-news.md](docs/design/wasta-news.md) — the magazine layer
  (now Layer 3): news block plus four secondary screens and their byte budgets.
  [Prototype](docs/design/wasta-news/index.html)

## Testing

[docs/testing-strategy.md](docs/testing-strategy.md) — the assertions that
protect the two unrecoverable failure modes: a wrong balance and a cross-tenant
leak.

## Build order

1. **Chama**, end to end, with real reconciliation and exportable statements.
   Not because it is the biggest opportunity, but because it is the only vertical
   that forces the ledger, approvals, permissions and reconciliation to be
   correct. It produces the reference implementation.
2. **Group buying** — reuses members, orders, approvals, and is where the revenue
   actually is.
3. Work crew, events and fundraising, publishing — as manifests over the same
   blocks.

Do not build the programme marketplace (ADR 0007) until there are users to
justify it.
