# 07 — AI-Agent Development Workflow

## General rule

Use one primary ZCode Agent to coordinate the repository. Separate skills or subagents may assist with isolated tasks, but do not let multiple agents independently edit the same core files at the same time.

## ZCode setup

1. Extract this ZIP into a stable development folder.
2. Open the extracted folder as a ZCode project/workspace.
3. Verify the root `AGENTS.md` is visible to the agent.
4. Keep the project skills under `.zcode/skills/` and enable/import them in ZCode if the UI requires it.
5. Use Plan mode for architecture and high-risk changes.
6. Use Ask before changes during initial scaffolding.
7. Review every diff and terminal command that can delete, overwrite or alter system state.

ZCode documentation currently describes root-level `AGENTS.md` project instructions and `.zcode/skills/` project skills. Check the installed ZCode version's UI because available controls can change.

## Project phase sequence

### Phase 0 — Inspect and plan only
- Read all docs and design references.
- Inspect Linux toolchain.
- Identify unknowns and conflicts.
- Propose repository layout, dependency choices and ADRs.
- Do not implement feature UI yet.
- Deliver a plan and risk list for approval.

### Phase 1 — Scaffold and verification foundation
- Create Vite + React + TypeScript + Tauri 2 application.
- Establish pnpm scripts, Rust formatting/linting, TypeScript checks and test framework.
- Configure app identifier, name, version, icons placeholder and windows.
- Make a minimal app run on Linux.
- Add CI skeleton only after lockfiles and scripts exist.
- Update README and status log.

### Phase 2 — Visual prototype (mock data only)
- Build compact horizontal timeline with Plan/Focus/Work/Gym/Sleep example segments.
- Add responsive proportional segments and current-time marker.
- Implement compact and hover states.
- Hover must show full scale plus tooltip.
- Click opens activity popup.
- Implement popup placement/overflow handling.
- Use mock in-memory data only; no database yet.
- Compare screenshots against user's sketches.
- Ask approval before substantial visual deviation.

### Phase 3 — Domain logic
- Implement typed activity, occurrence, task and status types.
- Implement timeline coordinate calculation.
- Implement clock/countdown calculation using absolute time.
- Implement status calculation and edge cases.
- Add unit tests before connecting real storage.

### Phase 4 — Persistence
- Select SQLite integration and document the choice.
- Add migrations and repositories.
- Persist routines, activities, tasks, settings and task history.
- Add backup/export only if planned and approved.

### Phase 5 — Task interactions
- Complete task.
- Edit/reorder task.
- Replace suggestion and confirmation.
- Reschedule/postpone/skip.
- Verify task history and no silent data loss.

### Phase 6 — Native Windows behavior
- Always-on-top, frameless/transparent, drag/resize.
- Remember position/size and recover off-screen.
- System tray and global shortcut.
- Startup option.
- Native notifications if approved.
- Keep Windows-only code behind a platform abstraction.

### Phase 7 — Planner and settings
- Daily/weekly schedule editing.
- Routine templates.
- Appearance and behavior settings.
- Time format and notification settings.

### Phase 8 — Windows CI and real-device verification
- Configure Windows GitHub Actions runner.
- Produce NSIS installer `.exe` first.
- Download installer artifact.
- Test fresh install, launch, persistence, upgrade/reinstall and uninstall on Windows.
- Test multi-monitor and DPI.

### Phase 9 — Release hardening
- Fix issues found on Windows.
- Review permissions and privacy.
- Review startup/uninstall behavior.
- Add versioned changelog and release notes.
- Add code signing only when a signing certificate and distribution need are known.

## Rules for every feature task

The agent must state:
- user-visible behavior being added;
- acceptance criteria;
- files/components expected to change;
- data model or migration impact;
- OS-specific risks;
- tests to run;
- documentation to update.

After coding, report:
- summary;
- files changed;
- commands/tests run and their real result;
- known limitations;
- whether Linux-only or Windows-tested;
- updated version/phase notes.

## Do not do these

- Do not build all features in one huge task.
- Do not silently redesign the bar.
- Do not add cloud/auth/AI functionality to the MVP.
- Do not treat Linux success as Windows sign-off.
- Do not update dependencies randomly without a compatibility reason.
- Do not skip tests because the UI “looks right”.
