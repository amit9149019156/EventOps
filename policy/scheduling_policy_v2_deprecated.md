# Venue Scheduling Policy v2.0 (ARCHIVED)

- Status: **DEPRECATED - do not use**
- Effective date: 2025-06-01
- Superseded by: v3.0 (2026-01-01)

This document is kept only for audit history. It must not be used to produce or
review classifications for the current cycle.

## Scope

Workshop events are excluded from readiness: a `Workshop` event is never marked
`Ready`; it is placed in `At Risk` unless it is `Blocked`.

## Readiness

1. `permit_status = denied` -> Blocked
2. `vendor_confirmed = yes` AND `permit_status = approved` AND setup buffer >= 5 -> Ready
3. otherwise -> At Risk

## Tier

| Tier | Condition |
|------|-----------|
| A    | `expected_attendees >= 500` |
| B    | `250 <= expected_attendees <= 499` |
| C    | `expected_attendees < 250` |
