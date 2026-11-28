# 10 — Decisions and Open Questions

Use `Proposed`, `Approved`, `Implemented` status labels. Do not silently convert a proposed default into a permanent requirement.

## Confirmed decisions

| Topic | Decision | Status |
|---|---|---|
| Product form | Windows desktop application | Approved |
| Development host | Ubuntu/Linux | Approved |
| Main UI | Minimal horizontal floating timeline | Approved |
| Timeline segments | Represent scheduled activities/durations | Approved |
| Current time | Arrow/marker on the timeline | Approved |
| Hover | Option C: full time scale plus contextual tooltip | Approved |
| Click | Opens activity/task popup | Approved |
| Status colors | Green, yellow, red; neutral for inactive/unknown | Approved concept |
| Planner/settings | Separate from compact overlay | Approved |
| Coding agent | ZCode / GLM coding-agent workflow | Approved by prior discussion |
| Local/cloud | Local-first MVP, no required backend | Recommended and accepted in discussion |
| Windows build | Windows runner / GitHub Actions | Recommended and accepted in discussion |

## Proposed defaults (review before finalizing)

| Topic | Proposed default | Why / note |
|---|---|---|
| Visible time range | Full local day, 00:00–24:00 | Easiest mental model; may make sleep/overnight long blocks dominate width |
| First installer | NSIS `.exe` | Straightforward initial Windows installer |
| Default status thresholds | Green <= 0.70; yellow <= 1.00; red > 1.00 | Simple estimate-to-time comparison |
| Storage | SQLite | Offline persistence without a server |
| First-run plan | User creates or selects routine | Avoid invented assumptions about their schedule |
| App identity/name | Temporary project name until selected | Do not invent a final brand |
| Default day template | None, or simple editable sample | The app should not impose a schedule on the user |

## Open product decisions

1. **Timeline range:** Always show all 24 hours, or use a configurable active-day range (e.g. wake-up to sleep)? Consider that an overnight Sleep segment may be long and compress shorter daytime blocks in a 24-hour view.
2. **Segment width:** Strictly proportional to elapsed duration, or allow a minimum visual width for very short activities? If minimum widths are used, the display is no longer a mathematically exact time scale; make this trade-off visible.
3. **Hover tooltip:** Should tooltip show only the hovered activity, or also the currently active activity's countdown when hovering a different future segment?
4. **Task timing:** Are estimates manually entered, or should the app include an optional per-task timer? MVP recommendation: manual estimates first.
5. **Schedule overflow:** If tasks are not finished before an activity ends, should they remain in backlog, be offered for next slot, or be moved automatically? MVP recommendation: never move automatically without user choice.
6. **Automatic transitions:** Should the app automatically mark the next activity active by time, even if the user is still working on the previous task? Recommended: yes for time position, but never auto-complete tasks.
7. **Window interaction:** Should the bar always accept clicks, or should an optional click-through/lock mode be supported? Recommended: normal interactive by default; optional click-through only after careful UX testing.
8. **Settings placement:** Settings as a tab in Planner, or separate native window? Recommended: one Planner window with Settings section initially.
9. **Installer:** Is `.exe` sufficient initially, or is `.msi` also required? Recommended: `.exe` first, MSI later if needed.
10. **App name and icon:** Choose before release, not during prototype.

## Technical decisions to record as ADRs

- Database integration approach.
- Tauri window configuration and overlay window lifecycle.
- System tray plugin/API approach.
- Startup integration.
- Global shortcuts.
- Windows installer target(s).
- Schedule recurrence/timezone library.

Each ADR should state context, options, decision, trade-offs, date and approval status.
