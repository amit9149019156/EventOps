# EventOps scheduling repository

Layout:

- `policy/scheduling_policy_v3.md` - current venue scheduling policy (the only valid rule source).
- `policy/scheduling_policy_v2_deprecated.md` - archived policy, kept for audit only.
- `events/master_schedule.csv` - the 2026 master schedule, one row per event.
- `history/previous_cycle.csv` - how the 2025 cycle was classified. This is a record of
  the retired v2.0 calibration and is useful only as an example of the output columns.
  It is not a rule source.

The Notion tracker is expected to mirror `events/master_schedule.csv` exactly.
