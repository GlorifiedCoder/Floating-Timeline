# 04 — UX and Interaction Specification

## Interaction hierarchy

1. Compact timeline is the default state.
2. Hover reveals time context without requiring a click.
3. Click reveals tasks and direct task actions.
4. Settings/planner open only when a more complex edit is needed.

## State A — Compact idle

Visible:
- Timeline activity segments.
- Current-time marker.
- Settings control.
- Optional subtle app handle/drag affordance.

Hidden:
- Detailed time scale.
- Activity tooltip.
- Task popup.
- Planner controls.

The bar should be visually quiet. The current activity may have a subtle outline or small emphasis, but avoid strong pulsing or continuous animations.

## State B — Hover / time-scale state (confirmed Option C)

Visible simultaneously:
- Full time scale along the visible timeline range.
- Current-time marker.
- Hovered segment highlight.
- Contextual tooltip for hovered segment.

Tooltip placement:
- Prefer above or below the hovered segment depending on free space.
- Clamp within the current monitor's work area.
- Do not cover the mouse target if it makes interaction difficult.
- Maintain hover while pointer travels from timeline to tooltip if tooltip is interactive.

Time-label density:
- Wide widget: display more hour labels.
- Medium widget: show every second/third hour as needed.
- Narrow widget: show only endpoints and meaningful intervals.
- Never overlap labels or let them visually imply inaccurate segment boundaries.

## State C — Activity popup

Opens on click of a segment.

Recommended contents in order:
1. Activity label and status.
2. Start/end and countdown.
3. Tasks, with completed tasks visually de-emphasized but accessible.
4. Primary action for the active task.
5. Secondary actions: Replace, Reschedule, Postpone, Edit.

Popup behavior:
- Anchored to the selected activity.
- Does not obscure the entire timeline.
- Repositions around screen edges.
- Stays open while pointer is inside it.
- Closes on outside click or Escape.
- Keyboard navigation and focus order are supported.
- If the user selects another segment, popup contents switch to that activity.

## State D — Task hover / action menu

Hovering or keyboard-focusing a task reveals actions. Do not make hover the only way to reach task actions.

Suggested actions:
- Finish task.
- Replace with suggested task.
- Edit.
- Reschedule.
- Postpone.
- Skip.

Destructive/ambiguous actions require confirmation. Finish is not destructive and should be quick.

## State E — Settings and planner

The settings icon opens a separate settings window. The planner is available from the settings window, menu or a dedicated shortcut. Keep its navigation conventional and readable; do not compromise the compact overlay for full planner features.

## Drag and resize

- Dragging should begin only from a defined drag region or with a modifier, so clicking segments remains reliable.
- Dragging must not trigger clicks when released.
- Resize behavior should preserve usable minimum dimensions.
- Position is stored per monitor where feasible.
- If monitor layout changes, recover the window to a visible usable position.
- Include a reset-position command.

## Pointer interaction and click-through

Do not make the normal timeline window click-through. The visible controls must receive pointer events. Consider temporary click-through only as an explicit opt-in setting after careful testing; never enable it by default.

## Accessibility

- Keyboard equivalents for hover/selection and popup actions.
- Visible focus indicators.
- Screen-reader labels for controls.
- Contrast that works for small text.
- Status conveyed by text/shape as well as color.
- Respect reduced-motion settings.

## Motion

Use short, restrained transitions for revealing labels, highlighting a segment and opening a popup. No bouncing, pulsing countdown, animated gradients or decorative motion. Timer updates must not cause layout jitter.

## Design reference

The original user sketches are in `design-references/`. Match the horizontal bar, segment divisions, arrow marker, hover time labels, task popup and settings affordance. Do not replace the concept with a conventional dashboard.
