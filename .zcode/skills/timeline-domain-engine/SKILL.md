---
name: timeline-domain-engine
description: Use when implementing or reviewing schedules, activities, recurrence, timeline geometry, current-time markers, countdowns, workload ratios, colors, task ordering or date/time edge cases.
---

# Timeline Domain Engine Skill

1. Read `docs/06-DOMAIN-MODEL-AND-TIME-ENGINE.md` and `docs/03-PRODUCT-REQUIREMENTS.md`.
2. Keep schedule intent separate from resolved occurrences.
3. Use unambiguous instants for countdown math and retain timezone information for recurrence/display.
4. Never decrement a stored countdown as the source of truth.
5. Define behavior for gaps, overlaps, midnight, timezone changes, DST, system clock changes and sleep/resume.
6. Keep task completion, activity time position and workload status separate.
7. Handle missing estimates, all-complete tasks, zero remaining session and overdue activities explicitly.
8. Implement pure functions where possible and write boundary tests before UI integration.
9. Do not silently move or discard unfinished tasks.
10. Explain that workload color is based on estimates, not measured productivity.

Expected output: domain types, formulas, test cases, edge-case behavior and updated specification/status.
