# 01 — Project Overview

## Product in one sentence

A minimal, always-on-top Windows desktop timeline that shows the user's daily activities as a horizontal segmented bar, points to the current time, and opens lightweight task popups when a segment is hovered or clicked.

## Problem

A conventional calendar or task manager requires the user to switch windows to understand what they should be doing now. The product should keep the schedule in peripheral vision and make common actions available directly from the timeline.

## Core promise

At a glance, the user can answer:
- What activity is scheduled now?
- Where is the current time inside today's schedule?
- How much time remains in this activity?
- Is the remaining workload realistic for the available time?
- What tasks are next?

## Product principles

1. **Timeline first:** the timeline, not a dashboard, is the core interface.
2. **Peripheral, not intrusive:** occupy little screen space and avoid taking focus unnecessarily.
3. **Time truth:** all time values derive from real timestamps and schedule definitions.
4. **Actionable status:** color is driven by remaining estimated workload versus available time.
5. **User control:** never silently discard or replace unfinished tasks.
6. **Local-first:** personal schedules remain on the device in the MVP.
7. **Windows-native behavior:** build and test the actual overlay behavior on Windows.
8. **Progressive disclosure:** compact bar by default; reveal details only on hover/click.

## Primary persona

An individual who works or studies at a computer and wants a persistent visual representation of a planned day without opening a large planner.

## Primary target

Windows desktop, initially x64. Linux is the development host, not the primary release target. A Linux development build may be used to test general UI and domain logic, but it does not prove Windows-specific behavior.

## MVP boundary

Included:
- Floating timeline window.
- Activity segments and unscheduled gaps.
- Current-time marker.
- Hover scale and tooltip.
- Segment click popup.
- Tasks within activities.
- Finish, edit, reschedule, skip and suggested replacement actions.
- Green/yellow/red workload state.
- Separate planner and settings windows.
- Local SQLite persistence.
- Windows startup, system tray and notifications after core overlay is stable.
- Windows CI packaging.

Excluded until later approval:
- AI-generated plans.
- Cloud accounts and synchronization.
- Team collaboration.
- Website or mobile companion.
- Monitoring active application/window titles.
- Screen capture, keylogging or productivity surveillance.
- Analytics, telemetry or third-party tracking.

## Source design references

See `design-references/`:
- Sketch 01: daily bar, activity blocks, remaining-time idea, color changes, hover/time details and settings affordance.
- Sketch 02: current-time indicator, hover time scale, click-to-open task popup, example tasks such as reading and writing, and settings.

These sketches are concept references, not exact pixel specifications. Preserve their interaction model and horizontal segmented structure.
