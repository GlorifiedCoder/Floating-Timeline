# Prompt 03 — Implement the Domain and Time Engine

Implement typed domain models and tested calculations from `docs/06-DOMAIN-MODEL-AND-TIME-ENGINE.md`.

Requirements:
- Activity template, occurrence, task, task status and workload status types.
- Timeline geometry calculation from actual instants and visible range.
- Explicit gaps and overlap detection.
- Countdown derived from end instant minus current instant.
- Sleep/resume and restart correctness.
- Workload estimate ratio with no-estimate, all-complete and overdue edge cases.
- Task replacement candidate ranking with explainable reasons and confirmation state.
- Timezone and midnight handling.

Keep the domain layer independent of React components. Add comprehensive Rust unit tests. Do not connect SQLite until the domain API is reviewed and tests pass. Update docs and status.
