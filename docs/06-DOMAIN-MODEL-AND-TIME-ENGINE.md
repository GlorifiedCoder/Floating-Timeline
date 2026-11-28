# 06 — Domain Model and Time Engine

This document defines the concepts and calculation rules. The final database schema and migrations must be authored by the agent and reviewed before they become permanent.

## 1. Core entities

### Activity template
Represents a reusable scheduled activity definition.

Proposed fields:
- `id`
- `name`
- `category`
- `default_color` (optional)
- `notes` (optional)
- `created_at`, `updated_at`

### Schedule rule / routine template
Represents when an activity should normally occur.

Proposed fields:
- `id`
- `activity_template_id`
- `local_start_time`
- `local_end_time`
- `timezone_id`
- recurrence rule (one-off, daily, selected weekdays, etc.)
- effective start/end dates (optional)
- ordering/display metadata

### Activity occurrence
A concrete instance of an activity on a specific date/time range.

Proposed fields:
- `id`
- `activity_template_id`
- `start_instant_utc`
- `end_instant_utc`
- `timezone_id`
- status (planned, active, completed, skipped, cancelled)
- optional actual start/end timestamps

### Task
Proposed fields:
- `id`
- `activity_occurrence_id` (nullable if in backlog)
- `title`
- `notes`
- `estimated_minutes`
- `priority`
- `deadline_instant_utc` (optional)
- `status` (todo, in_progress, completed, postponed, skipped)
- `sort_order`
- `completed_at` (optional)
- `created_at`, `updated_at`

### App preferences
- time format;
- visible timeline range;
- color/status thresholds;
- visual appearance;
- window size/position/display;
- startup and notification toggles.

### History
Record task transitions and activity completion events so the app can explain what changed. Do not build analytics dashboards in the MVP unless separately approved.

## 2. Time representation

Keep two distinct concepts:
1. **Schedule intent:** local wall-clock time, recurrence and timezone.
2. **Resolved occurrence:** unambiguous start/end instants for a specific date.

For a user in Dhaka, `Asia/Dhaka` is a valid timezone identifier, but the application should use the operating system's detected timezone by default and let the user change it. Do not hardcode the user's timezone into the product.

Store UTC instants for countdown math. Store the timezone ID for recurrence and display. Avoid storing ambiguous local strings as the only representation of an actual past/future occurrence.

## 3. Timeline coordinate calculation

Let:
- `range_start` be the start instant of the displayed timeline range.
- `range_end` be the end instant of that range.
- `x0` be the pixel position at the start of the usable bar.
- `W` be the usable bar width.
- `t` be an instant within the range.

Then:

`x(t) = x0 + ((t - range_start) / (range_end - range_start)) * W`

For an activity from `start` to `end`:

`segment_width = ((end - start) / (range_end - range_start)) * W`

Clamp or represent times outside the visible range explicitly. Do not create negative widths. Render unscheduled gaps from the interval complement of scheduled activities.

## 4. Current-time marker

`current_x = x(now)` when `now` is within the visible range.

The displayed countdown is:

`remaining_seconds = max(0, end_instant_utc - now_instant_utc)`

A refresh timer may update the UI once per second, but on each refresh it recomputes against the current instant. On resume, clock change or schedule edit, refresh immediately.

## 5. Activity status calculation

For an active occurrence:

`remaining_session_seconds = max(0, end_instant - now)`

`remaining_estimated_work_seconds = sum(estimated_remaining_seconds for unfinished tasks)`

Initial approximation: use each unfinished task's estimate as its remaining estimate unless the user explicitly adjusts it. Do not pretend to know actual task progress without user input or an approved timing feature.

`workload_ratio = remaining_estimated_work_seconds / remaining_session_seconds`

Initial proposed thresholds:
- Green: ratio <= 0.70.
- Yellow: 0.70 < ratio <= 1.00.
- Red: ratio > 1.00.

Edge cases:
- If all tasks are completed: status is complete.
- If there are no estimated unfinished tasks: status is unknown/neutral.
- If remaining session is zero and unfinished estimated work remains: overdue/red.
- For future activities: use planned/not-started, not active workload status.
- Negative times are clamped for display, but the occurrence must still be marked overdue in domain logic.
- If a task estimate is missing, either exclude it from the numeric sum and display “estimate incomplete”, or request an estimate; do not silently treat missing as zero.

## 6. Suggested replacement logic

When user selects Replace, build candidate list from eligible unfinished tasks in the backlog or configured next queue.

Rank candidates using documented deterministic criteria:
1. Fits remaining session time (preferred).
2. Higher priority.
3. Earlier deadline.
4. User queue order.
5. Stable tie-breaker.

Do not promise that a task will fit exactly. Display its estimate and why it was suggested. Never auto-replace without confirmation. If no task fits, offer the best candidate with a warning or leave the slot empty.

## 7. Schedule edits and conflicts

- Detect overlaps before saving.
- Offer explicit choices rather than silently truncating an activity.
- If a user edits a recurring rule, clarify whether the change applies to one occurrence or future occurrences.
- When an activity is extended, recalculate downstream visual positions; do not automatically move later activities unless the user chooses a schedule-adjustment action.
- Preserve original planned times in history if actual times diverge.

## 8. Required tests

Test at least:
- exact activity start and end;
- just before/after boundaries;
- gaps between activities;
- multiple activities with different durations;
- schedule crossing midnight;
- restart during an activity;
- computer sleep/resume;
- system clock adjustment;
- timezone change;
- daylight-saving transition in a timezone that observes DST;
- no task estimates;
- all tasks completed;
- no remaining session time;
- zero-duration/invalid interval rejection;
- overlapping activity rejection/warning;
- task replacement with no fitting candidate.
