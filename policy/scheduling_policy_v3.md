# Venue Scheduling Policy v3.0

- Status: **CURRENT**
- Effective date: **2026-01-01**
- Supersedes: v2.0 (2025-06-01)
- Applies to: every row in `events/master_schedule.csv`

This is the only policy document that may be used to classify the 2026 event cycle.
The v2.0 file in the same folder is archived and must not be applied.

## 1. Scope

All six event categories are in scope: `Conference`, `Concert`, `Workshop`,
`Gala`, `Expo`, `Screening`. No category is exempt from readiness or tiering.

## 2. Setup buffer

```
setup_buffer = setup_days_available - setup_days_required
```

A negative buffer is allowed and is treated as a normal integer.

## 3. Readiness status

Evaluate the conditions in this order and stop at the first match:

1. `permit_status = denied` -> **Blocked** (takes precedence over every other rule)
2. `vendor_confirmed = yes` AND `permit_status = approved` AND `setup_buffer >= 3` -> **Ready**
3. every other combination -> **At Risk**

`vendor_confirmed` is recorded as `yes` or `no`. `permit_status` is one of
`approved`, `pending`, `denied`.

## 4. Tier

Tier depends only on expected attendance, and is assigned for every event,
including blocked events:

| Tier | Condition |
|------|-----------|
| A    | `expected_attendees >= 800` |
| B    | `400 <= expected_attendees <= 799` |
| C    | `expected_attendees < 400` |

## 5. Change log

Compared with v2.0 this policy raises the Tier A cut-off from 500 to 800 and the
Tier B cut-off from 250 to 400, lowers the readiness setup buffer from 5 to 3,
and removes the workshop exemption. Do not mix the two versions.
