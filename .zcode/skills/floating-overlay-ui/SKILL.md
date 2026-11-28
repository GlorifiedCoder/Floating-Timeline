---
name: floating-overlay-ui
description: Use when implementing or reviewing the compact horizontal floating timeline, proportional segments, current-time marker, hover time scale, tooltip, activity popup, dragging, resizing or visual fidelity to the user's sketches.
---

# Floating Overlay UI Skill

1. Inspect both images in `design-references/` before changing the main UI.
2. Preserve the compact horizontal bar as the primary UI. Do not replace it with a dashboard.
3. Render segment width from actual scheduled duration within the visible range; show gaps explicitly.
4. Keep the current-time marker independent of hover and selected state.
5. Implement confirmed hover Option C: full timeline time scale and contextual tooltip appear together.
6. On click, open a task popup anchored to the activity segment.
7. Ensure popups/tooltips remain visible within the available screen bounds.
8. Make time-label density responsive; never allow overlap.
9. Keep drag regions separate from interactive controls and prevent drag-release click bugs.
10. Provide keyboard navigation and focus behavior equivalent to pointer interactions.
11. Keep transitions subtle and avoid decorative motion.
12. Capture screenshots at multiple widths and compare them with the sketches.

Expected output: component/state map, screenshots, test evidence and any visual deviations requiring user approval.
