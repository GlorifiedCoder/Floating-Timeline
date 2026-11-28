# 05 — Technical Architecture

## 1. Selected architecture

- Tauri 2: desktop shell, native window APIs and IPC boundary.
- React + TypeScript + Vite: interface and interaction states.
- Rust: native integration, schedule/time domain services and data commands.
- SQLite: local persistence.
- pnpm: JavaScript package management.
- GitHub Actions Windows runner: Windows packaging from the Linux-hosted source repository.

The agent must verify the current compatible stable versions when it scaffolds the project. Do not pin stale versions from this guidance file.

## 2. Application windows

Recommended windows:

### `timeline`
- Compact, frameless, transparent or semi-transparent.
- Always-on-top over normal windows on Windows.
- Small fixed/default height; configurable width.
- Does not appear as a normal taskbar app window if that can be done reliably without harming usability.
- Hosts timeline, hover scale, tooltip and activity popup.

### `planner`
- Conventional resizable application window.
- Full day/week planner and task editing.

### `settings`
- Can be a separate route inside the planner window or a separate native window. Choose the simplest approach and document it; do not create many small native windows unnecessarily.

Start with the timeline and planner windows. Settings can initially be a route/panel in planner if it keeps implementation smaller.

## 3. Frontend boundaries

Suggested folders (agent may adapt after documenting the final structure):

```text
src/
  app/
  components/
    timeline/
    popovers/
    controls/
  features/
    schedule/
    activities/
    tasks/
    settings/
  hooks/
  lib/
  styles/
  types/
```

Frontend responsibilities:
- Render timeline geometry from domain data.
- Manage hover, selection, popup placement and keyboard state.
- Format user-facing time/date values.
- Call typed Tauri commands for persisted/domain operations.
- Never implement a second conflicting source of truth for schedule math.

## 4. Rust boundaries

Suggested modules:

```text
src-tauri/src/
  main.rs
  lib.rs
  commands/
  domain/
    schedule.rs
    activity.rs
    task.rs
    workload.rs
  services/
    clock.rs
    schedule_service.rs
    task_service.rs
    window_service.rs
  persistence/
    database.rs
    migrations/
    repositories/
  platform/
    windows.rs
```

Rust responsibilities:
- Validate domain inputs.
- Compute schedule instances and workload statuses.
- Own persistent writes and migrations.
- Expose narrow commands to the frontend.
- Handle native window/tray/startup integration behind platform-specific modules.

Do not put all code in `main.rs` or a single giant React component.

## 5. Tauri plugins and permissions

Investigate official Tauri 2 plugins as needed:
- SQL plugin or a Rust-side SQLite library (choose one persistence route; do not mix two without reason).
- Store plugin for small non-sensitive settings if needed.
- Global Shortcut plugin.
- Autostart plugin.
- Notification plugin.
- Single Instance plugin if multiple launches must converge to one running process.
- Window State plugin only if it safely supports the chosen multi-window design.
- Tray support through Tauri APIs/plugins appropriate to the current stable release.

Choose the smallest set necessary. Define explicit capabilities for each window. Do not grant every permission to every window. Review plugin versions and permissions against the current Tauri v2 docs.

## 6. Persistence recommendation

Use SQLite as the only MVP database. Keep it local to the app's user data directory. Use versioned migrations. The Rust layer should be the authoritative repository/service boundary.

The agent should compare `rusqlite`, `sqlx` or the official Tauri SQL plugin before choosing. Record the choice, reasons, async implications, migration strategy and frontend access model in an architecture decision record. Prefer one access path, not multiple overlapping paths.

## 7. Time source of truth

Persist schedule templates as local-time intent plus timezone and recurrence information. Resolve them into concrete time-bounded occurrences for a given date. Persist event timestamps as UTC instants or another unambiguous representation. Keep the timezone identifier separately for display and recurrence evaluation.

For countdowns, recompute `end_instant - current_instant`. A one-second UI interval may refresh the display, but it must never be the source of truth.

## 8. IPC

Use typed request/response structures and narrow commands, for example:
- `get_timeline_snapshot(now)`
- `list_activity_tasks(activity_instance_id)`
- `complete_task(task_id)`
- `suggest_replacement(activity_instance_id, available_seconds)`
- `reschedule_task(...)`
- `update_window_preferences(...)`

Names are illustrative. Keep command payloads validated and explicit. Avoid generic commands that execute arbitrary SQL or shell commands.

## 9. Window behavior and OS constraints

Tauri window configuration supports many window options, but validate the chosen properties in the built Windows application. The agent must test:
- always-on-top behavior;
- frameless/transparent rendering;
- no unwanted taskbar button for the overlay;
- window dragging and resizing;
- popup anchoring and clamping;
- multi-monitor/DPI scaling;
- restore after sleep/resume;
- startup and tray lifecycle.

Do not claim that an always-on-top window can cover secure desktop/UAC prompts or all exclusive-fullscreen applications. The app should behave predictably over normal desktop windows and document OS limitations.

## 10. Linux development and Windows release

- Develop the UI/domain logic on Ubuntu/Linux.
- Run Linux Tauri builds for fast feedback where possible.
- Push source to GitHub.
- Use `windows-latest` GitHub Actions for Windows x64 build and packaging.
- Download the CI artifact and test it on a real Windows machine.
- Do not rely on Linux-to-Windows cross-compilation as the primary pipeline. Tauri documents it as a caveated, last-resort path; MSI packages require Windows.

## 11. No backend service in MVP

No FastAPI, Supabase, authentication or cloud service is needed for an offline personal schedule tool. Add remote services only when a specific approved requirement makes them necessary.
