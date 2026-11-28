# Floating Timeline — AI Development Starter Kit

**Purpose:** A local-first Windows desktop productivity assistant built around a minimal, always-on-top horizontal daily timeline.

**Recommended development setup:** Ubuntu/Linux + ZCode Agent + Tauri 2 + React + TypeScript + Rust + SQLite.  
**Windows packaging:** GitHub Actions on a hosted Windows runner.  
**Primary Windows deliverable for the first release:** NSIS setup `.exe`.  
**Documentation checked:** 28 November 2026.

> This ZIP is a project guidance and agent-instruction kit. It is not a prebuilt application and does not contain a compiled installer. Use it as the starting repository contents, then ask ZCode Agent to inspect the package and scaffold the actual application in controlled phases.

## Start here

1. Read [`docs/01-PROJECT-OVERVIEW.md`](docs/01-PROJECT-OVERVIEW.md).
2. Follow [`docs/02-LINUX-SETUP.md`](docs/02-LINUX-SETUP.md) on your Ubuntu/Linux machine.
3. Open the extracted folder as a project/workspace in ZCode.
4. Ensure ZCode reads the root [`AGENTS.md`](AGENTS.md).
5. Start with [`prompts/00-BOOTSTRAP-AND-PLAN.md`](prompts/00-BOOTSTRAP-AND-PLAN.md). Do not ask the agent to implement every feature in one run.
6. Follow the phase prompts in [`prompts/`](prompts/).
7. Set up the Windows workflow from [`.github/workflows/windows-build.yml`](.github/workflows/windows-build.yml) after the agent creates the Tauri project and lockfiles.
8. Test the resulting build on a real Windows machine using [`docs/08-WINDOWS-TESTING.md`](docs/08-WINDOWS-TESTING.md).

## Package map

| Path | What it is for |
|---|---|
| `AGENTS.md` | Root-level rules for ZCode and other coding agents |
| `docs/` | Product, UX, architecture, data, workflow, testing, release and official reference guidance |
| `prompts/` | Copy-ready instructions for each development phase |
| `.zcode/skills/` | Reusable project skills in ZCode's project skill location |
| `.github/workflows/` | Example Windows CI build workflow; adapt after scaffolding |
| `design-references/` | Your two sketches, including upright viewing copies |

## Important decisions already established

- Product is a **Windows-first desktop app**, not a normal browser-only web app.
- Main UI is a **single compact horizontal floating timeline**.
- Timeline segments represent scheduled activities and are proportional to their durations within the visible time range.
- A marker indicates the current time independently of the selected segment.
- Hover reveals **both** the full time scale and a contextual tooltip.
- Clicking a segment opens its activity/task popup.
- Green/yellow/red indicates workload status; it must not be confused with task completion.
- Settings and the full planner open in separate application windows.
- Initial version works offline and does not require accounts, an AI API, FastAPI or Supabase.
- Main development machine is Linux. Windows installers are built on a Windows runner and tested on Windows.

## Important not-yet-finalized items

See [`docs/10-DECISIONS-AND-OPEN-QUESTIONS.md`](docs/10-DECISIONS-AND-OPEN-QUESTIONS.md). The agent must not silently invent permanent product decisions for those items. Use sensible temporary defaults in prototypes and record them for review.

## Official references

- Tauri prerequisites: https://v2.tauri.app/start/prerequisites/
- Tauri Windows installer: https://v2.tauri.app/distribute/windows-installer/
- Tauri GitHub Actions pipeline: https://v2.tauri.app/distribute/pipelines/github/
- ZCode Agent and `AGENTS.md`: https://zcode.z.ai/en/docs/agents
- ZCode Skills: https://zcode.z.ai/en/docs/skill

Always re-check official documentation when implementing a dependency or platform integration. Do not blindly copy old commands from blog posts.
