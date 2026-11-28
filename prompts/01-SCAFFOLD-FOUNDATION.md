# Prompt 01 — Scaffold the Foundation

Read `AGENTS.md`, `docs/05-TECHNICAL-ARCHITECTURE.md`, the approved architecture decision records and current development status.

Implement only the approved foundation:
- Tauri 2 + React + TypeScript + Vite.
- pnpm and committed lockfile.
- Rust formatting/lint conventions.
- TypeScript type-check and lint scripts.
- Unit test framework.
- Minimal app window and a second-window path for the planner (only if included in the approved plan).
- Basic project README, environment example if needed, and ignore rules.
- Linux `tauri dev` must run.

Do not implement the complete timeline UI, database or Windows-specific feature set yet. Add a small smoke screen that proves the application shell works. Run all configured checks. Update `CHANGELOG.md` and `docs/11-DEVELOPMENT-STATUS.md`. Report exact commands and results.
