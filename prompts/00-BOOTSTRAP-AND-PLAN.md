# Prompt 00 — Bootstrap and Plan (Do Not Implement Yet)

You are the lead architect for the Floating Timeline desktop application. The repository is a guidance package. Read the root `AGENTS.md` and all relevant docs before acting.

## Product summary

Build a Windows-first, local-first desktop productivity assistant. Its primary interface is a minimal horizontal floating timeline divided into scheduled activity segments. A current-time arrow indicates the current position. Hovering reveals the full time scale and a contextual tooltip simultaneously (Option C, confirmed). Clicking a segment opens a task popup. The timeline is the product's central interface; do not redesign it into a dashboard.

## Environment

- Primary development machine: Ubuntu/Linux.
- AI coding agent: ZCode.
- Target: Windows x64 desktop.
- Stack: Tauri 2 + React + TypeScript + Vite + Rust + SQLite.
- Windows packaging: GitHub Actions hosted Windows runner.
- First proposed installer: NSIS setup `.exe`.
- MVP: offline/local-first; no account, cloud sync, FastAPI, Supabase or AI API.

## Your assignment

1. Read all documents in `docs/` and inspect both sketches in `design-references/`.
2. Inspect the actual environment and repository. Do not assume there is already an application scaffold.
3. Identify decisions still open in `docs/10-DECISIONS-AND-OPEN-QUESTIONS.md`.
4. Propose an architecture and project folder layout.
5. Recommend specific maintained libraries for styling, state, tests, SQLite, native tray/shortcut/notifications and time handling. Verify current compatibility with Tauri 2 and cite official docs/links in your plan.
6. Identify which features need Windows-only testing.
7. Draft architecture decision records for the high-impact technical choices.
8. Produce a phased implementation plan with acceptance criteria and a risk register.
9. Update `docs/11-DEVELOPMENT-STATUS.md` to show that planning is complete, but do not claim code exists.

## Restrictions

- Plan mode only: do not create the application scaffold or implement UI yet.
- Do not change the visual concept.
- Do not add cloud services, analytics, telemetry, app surveillance or AI features.
- Do not add dependencies before giving the reason and checking maintenance/compatibility.
- Ask for approval before implementing decisions that materially change the architecture or product behavior.

## Deliverable

Return a concise architecture recommendation, exact phase plan, environment check results, unresolved questions and suggested next prompt. Save the plan in `docs/` so it persists between agent sessions.
