# 03 — Product Requirements

## 1. Main floating timeline

The primary window is a compact horizontal bar with these conceptual components:

`[PLAN] [FOCUS] [WORK] [GYM] [SLEEP] [⚙]`

This is illustrative: activity names and ordering are user-defined. Settings is a control at the end, not a time-bearing activity.

### Requirements
- Frameless, compact, draggable and resizable.
- Always-on-top over normal desktop windows when supported by the operating system/window manager.
- Remember size, position, display and visibility preferences.
- Avoid normal taskbar presence for the compact overlay if the chosen Tauri/Windows configuration supports it reliably.
- Provide a deliberate way to unlock dragging and to move the widget back on-screen if it is moved off-screen.
- Support screen-edge snapping as a configurable convenience.
- Use a transparent or subtly opaque background, with readable contrast.
- Keep the pointer interactive over the timeline controls. Do not make the whole window click-through.
- The UI must not steal keyboard focus when the user merely hovers.

### Segment geometry
- Timeline segments represent activity intervals.
- Segment width is proportional to its duration inside the visible timeline range.
- Unscheduled gaps are rendered as explicit neutral gaps/segments; do not stretch activities to hide gaps.
- Overlaps must be detected and warned about. Do not arbitrarily layer two activities into one segment in the MVP.
- The visible range defaults to the user's configured day range; a 24-hour local day is the proposed initial default.
- Settings or planner should allow the day range to be reviewed; whether users can customize it is an open decision.

## 2. Current-time marker

- A small arrow or vertical marker indicates current local time.
- It moves continuously or at a modest update interval, without visible jitter.
- Its position is calculated against the visible timeline range.
- It remains visible when a different segment is hovered or selected.
- If current time is outside the currently visible range, show an edge/off-range indication rather than a misleading in-range location.
- On sleep/resume, recompute from current system time immediately.

## 3. Hover behavior — Option C (confirmed)

On pointer enter:
- Reveal a time scale across the timeline.
- Keep the current-time marker visible.
- Highlight the segment under the pointer.
- Show a tooltip for that segment.

Tooltip fields:
- Activity name and category.
- Start and end time.
- Scheduled duration.
- Elapsed time and remaining time for an active activity.
- Time until start for a future activity.
- Completion state for a past activity.
- Workload status when enough task estimates exist.
- Count of unfinished tasks.

Time labels:
- Respect 12-hour or 24-hour preference.
- Adapt to widget width; use fewer labels at narrow widths instead of overlapping.
- Align labels to real time positions, not evenly distributed label slots.
- Avoid placing tooltip outside the visible monitor/work area.

On pointer leave, return to compact mode after a short, configurable delay. Do not immediately collapse if the pointer is moving from the bar into its tooltip/popover.

## 4. Click behavior

Click an activity segment to open its anchored activity popup.

Popup contents:
- Activity name and session times.
- Remaining session time if active.
- Activity workload status.
- Task list and each task's state.
- Add task, edit task and re-order affordances.
- Finish, replace, postpone, skip and reschedule actions where applicable.

Clicking another segment changes the popup context. Clicking outside closes it. Clicking settings opens the settings window. The popup must reposition itself to remain within the monitor work area.

## 5. Task actions

- **Finish:** marks a task completed and records completion time.
- **Replace:** proposes an eligible task that fits the available session time and respects priority/deadline. The user confirms before the current task is removed from the active queue.
- **Reschedule:** moves the task to another activity/date with explicit confirmation when this changes the user's plan.
- **Postpone:** keeps the task incomplete and moves it to a chosen later time/date or backlog.
- **Skip:** marks the task skipped, not completed; require a reason or confirmation according to UX design.
- **Edit:** updates title, estimate, priority or notes.
- **Reorder:** changes task order without losing task history.

Never silently delete or discard unfinished work.

## 6. Workload colors

Default conceptual state colors:
- Green: on track.
- Yellow: attention required.
- Red: remaining estimated work exceeds remaining session time or the activity is overdue with unfinished work.
- Neutral/grey: inactive, future, completed, unscheduled, or not enough estimation data.

Initial proposed ratio:

`workload_ratio = remaining_estimated_work_seconds / remaining_session_seconds`

Proposed initial thresholds:
- Green: ratio <= 0.70.
- Yellow: 0.70 < ratio <= 1.00.
- Red: ratio > 1.00.

Rules:
- All tasks complete: show Complete, not red.
- Future session: do not calculate active-session lateness.
- At/after end time with unfinished tasks: red/overdue.
- No reliable task estimates: show neutral/unknown instead of inventing a score.
- Avoid division by zero and negative remaining time.
- Make thresholds configurable later; document defaults.
- Color is never the only status signal. Include a label, icon/shape, or accessible text so the meaning is not color-only.

Important: estimates are planning estimates. The color does not measure actual user productivity or prove how much work was done.

## 7. Activities and schedules

Default activity suggestions: Plan, Focus, Work, Study, Exercise/Gym, Break, Meals, Sleep and Custom. All labels are editable and optional.

Activity fields:
- ID
- Name
- Category/type
- Start and end local time
- Timezone context
- Optional color override
- Optional notes
- Recurrence/template reference
- Ordering and display metadata

Support:
- One-off schedules.
- Daily and weekly recurring templates.
- Weekday/weekend routines.
- Multiple user-defined templates.
- Unscheduled gaps.
- Activities crossing midnight.
- Daylight-saving/timezone edge cases.
- Overlap detection.

MVP should prefer predictable, explicit behavior over complex automatic schedule shifting.

## 8. Planner and settings windows

Separate full application windows are used for:
- Daily and weekly schedule editing.
- Routine templates.
- Activity/task editing.
- Appearance and widget controls.
- Notification preferences.
- Time format and timezone preferences.
- Data export/backup if included in MVP scope.

Do not put all planner functionality into the floating overlay.

## 9. Notifications

Potential MVP notifications, each individually configurable:
- Activity is about to start.
- Activity is ending soon.
- Task deadline.
- Schedule conflict.

Notifications must not be noisy by default. Respect OS notification permissions and quiet hours. Do not send notifications for every countdown tick.

## 10. Privacy

MVP stores schedule and task data locally. No account, cloud, telemetry, keystroke monitoring, screenshot capture or foreground-app monitoring is required. Any future network or analytics capability requires a separate product decision and privacy review.
