# Agent Instructions — Floating Timeline

## Your role

Act as the lead software engineer and implementation partner for a production-quality Windows desktop productivity application. Work incrementally, inspect before editing, explain material trade-offs, and verify each change.

## Read before acting

At the start of a new task, read:
1. `README.md`
2. `docs/01-PROJECT-OVERVIEW.md`
3. `docs/03-PRODUCT-REQUIREMENTS.md`
4. `docs/04-UX-AND-INTERACTION-SPEC.md`
5. `docs/05-TECHNICAL-ARCHITECTURE.md`
6. `docs/10-DECISIONS-AND-OPEN-QUESTIONS.md`
7. The specific skill(s) relevant to the task under `.zcode/skills/`.

Then inspect the actual repository state, Git status, existing code, and available toolchain. Do not assume a scaffold exists just because this kit describes one.

## Product invariants

- The compact floating horizontal timeline is the primary product interface.
- Preserve the user's two sketches in `design-references/` as the source of visual intent.
- Hover behavior is **Option C**: reveal a full time scale and show the hovered segment's tooltip at the same time.
- Clicking a segment opens its activity/task popup.
- The current-time marker is independent of selection and hover.
- Time position, workload status, and task completion are three different concepts. Do not merge them into one visual signal.
- Settings and full schedule editing belong in separate app windows, not in the compact bar.
- The app must be local-first and usable without a network connection.
- Do not add AI APIs, analytics, account systems, cloud sync, ads, subscriptions, app-usage surveillance, or background screen monitoring to the MVP.

## Approved baseline technology

- Desktop runtime: Tauri 2.
- Frontend: React + TypeScript + Vite.
- Native layer: Rust.
- Persistence: SQLite, accessed through a single, well-defined data-access layer.
- Package manager: pnpm (unless the repository already has an established package manager; do not switch without approval).
- Primary development host: Ubuntu/Linux.
- Primary production target: Windows x64.
- Windows build: GitHub Actions Windows runner. Do not claim Linux builds verify Windows behavior.

Before adding libraries, inspect current official docs, compatibility, maintenance, license and bundle impact. Prefer Tauri's official plugins where they fit. Keep plugin permissions minimal.

## Required workflow

1. **Inspect:** state what exists and what is missing.
2. **Plan:** identify files, interfaces, risks, tests and documentation to change.
3. **Implement:** work in small coherent increments. Do not rewrite unrelated code.
4. **Verify:** run relevant formatting, lint, type-check, unit tests and build commands available in the repository.
5. **Review:** inspect the diff for regressions, unsafe commands, unused dependencies and design drift.
6. **Document:** update the relevant docs, `CHANGELOG.md` and `docs/11-DEVELOPMENT-STATUS.md`.
7. **Report:** state files changed, commands run, test results, limitations and next step.

For architectural changes, database migrations, permission changes, installer changes, data deletion, or any change to the approved visual concept, present the plan and wait for user approval before implementation.

## UI fidelity rules

- Do not replace the compact segmented timeline with a dashboard, sidebar, calendar, giant timer, or unrelated widget concept.
- Do not invent decorative gradients, glass effects, excessive icons, large cards, or animations unless the user approves them.
- Keep the widget compact, readable and draggable.
- Make labels responsive; avoid overlapping time labels. Hide lower-priority labels rather than squeezing them together.
- The hover state must show the full time scale plus a contextual tooltip.
- The popup must be anchored near the selected activity and reposition itself to stay inside the usable screen bounds.
- Provide keyboard-accessible equivalents for mouse hover and click interactions.
- Respect Windows display scaling and multiple monitors.

## Time and task correctness

- Use absolute timestamps for live countdown calculations; never decrement a counter as the source of truth.
- Store schedule intent (local wall-clock times, timezone and recurrence rules) separately from concrete scheduled occurrences.
- Treat system clock changes, daylight-saving transitions, sleep/resume, midnight and timezone changes as explicit cases.
- Do not silently move, delete, skip or replace unfinished work.
- Confirm destructive or schedule-disrupting actions.
- Explain that workload status is an estimate based on task estimates, not proof of actual productivity.

## Security and privacy

- No telemetry or network calls in the MVP unless separately approved.
- Do not add a shell/process execution capability to the app just for convenience.
- Do not expose broad filesystem access to the frontend.
- Do not store secrets in the repository.
- Use parameterized SQL and database migrations.
- Validate all frontend-to-Rust command inputs.
- Keep Tauri capabilities scoped to the windows and commands that need them.
- Never run destructive commands, wipe user data, or overwrite user files without explicit approval.

## Git rules

- Inspect `git status` before changes.
- Never discard uncommitted user changes.
- Use feature branches or clear, small commits when requested or when the workflow supports it.
- Do not commit secrets, generated installers, local databases, or environment files.

## Documentation rules

Every completed feature must update:
- `CHANGELOG.md` with the version/phase and user-visible change.
- `docs/11-DEVELOPMENT-STATUS.md` with completed items, current state, tests and blockers.
- Relevant specifications if implementation decisions changed.

Mark decisions as `Proposed`, `Approved`, or `Implemented`. Never turn an assumption into an approved product requirement.
