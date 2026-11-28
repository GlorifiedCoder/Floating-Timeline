# 09 — Test Plan

## Testing layers

1. Rust unit tests for domain logic and time calculations.
2. TypeScript component/unit tests for UI states and formatting.
3. Integration tests for commands and persistence.
4. Manual Linux development checks for rapid iteration.
5. Windows-native manual test pass for desktop behavior.
6. CI build on Windows for installer generation.

## Minimum automated test cases

### Timeline geometry
- Single activity covers full visible range.
- Two equal activities have equal widths.
- Unequal durations result in proportional widths.
- Unscheduled gap remains visible.
- Segment starts and ends line up with scale ticks.
- Out-of-range occurrence is clipped or represented according to the agreed design.
- Zero/negative duration is rejected.

### Hover and popup
- Hover reveals scale and tooltip together.
- Tooltip content changes when pointer crosses segments.
- Current-time marker remains independent of hover.
- Tooltip stays within screen/window bounds.
- Popup changes activity when another segment is clicked.
- Popup closes on outside click and Escape.
- Pointer movement from bar to tooltip does not cause flicker.

### Time engine
- Before start: future/not-started.
- At start: active.
- During session: countdown positive.
- At end: no negative displayed countdown; unfinished tasks are overdue.
- After app restart: remaining time recomputed from timestamps.
- After sleep/resume: marker and countdown catch up.
- System clock change handled.
- Timezone and DST tests included.

### Workload status
- No tasks/unknown estimates => neutral/unknown.
- All tasks complete => complete.
- Ratio <= 0.70 => green.
- Ratio > 0.70 and <= 1 => yellow.
- Ratio > 1 => red.
- Session ended with unfinished tasks => overdue/red.
- Missing estimate is not treated as zero.
- Zero remaining session avoids division by zero.

### Task operations
- Finish changes task state and stores completion time.
- Replace requires confirmation.
- No candidate fits: do not delete current task.
- Postpone preserves task and history.
- Reschedule updates correct occurrence.
- Skip is not marked complete.
- Reorder persists.

### Persistence
- Create/read/update/delete according to product rules.
- App restart restores current plan.
- Migration from previous schema works.
- Invalid command input is rejected.
- SQL operations are parameterized.

## Manual Windows checklist

Use `docs/08-WINDOWS-TESTING.md`. Do not mark Windows-specific acceptance criteria complete based on Linux tests or screenshots alone.

## Definition of done

A feature is not complete until:
- Acceptance criteria are met.
- Relevant automated tests pass.
- Type/lint/format/build checks pass where configured.
- Manual check has been performed for its interaction.
- Documentation and changelog are updated.
- Known limitations are explicitly recorded.
