# 13 — Official Documentation References

**Checked:** 28 November 2026.  
Product and framework documentation can change. Re-open these official sources before implementing commands, APIs, plugins or workflows.

## Tauri 2

- Prerequisites (Linux, Windows, Rust and Node.js): https://v2.tauri.app/start/prerequisites/
- Create a project: https://v2.tauri.app/start/create-project/
- Tauri configuration: https://v2.tauri.app/reference/config/
- Window customization: https://v2.tauri.app/learn/window-customization/
- System tray: https://v2.tauri.app/learn/system-tray/
- Global shortcut plugin: https://v2.tauri.app/plugin/global-shortcut/
- Autostart plugin: https://v2.tauri.app/plugin/autostart/
- Notifications plugin: https://v2.tauri.app/plugin/notification/
- SQL plugin: https://v2.tauri.app/plugin/sql/
- Windows installer: https://v2.tauri.app/distribute/windows-installer/
- GitHub Actions pipeline: https://v2.tauri.app/distribute/pipelines/github/

## ZCode

- Welcome and install: https://zcode.z.ai/en/docs/welcome
- ZCode Agent and project instructions: https://zcode.z.ai/en/docs/agents
- Skills: https://zcode.z.ai/en/docs/skill

ZCode's current documentation checked on this date describes:
- Root `AGENTS.md` for workspace instructions.
- Global instructions at `~/.zcode/AGENTS.md`.
- Project skills under `.zcode/skills/<skill-name>/SKILL.md`.
- Plan mode and execution modes for different levels of agent autonomy.

The documentation currently highlights GLM-5.4 as the recommended model for complex engineering tasks. This is not a requirement for the project; choose the strongest coding model actually available in the user's account and keep project instructions model-independent.

## Toolchain

- Rust installation: https://www.rust-lang.org/tools/install
- Node.js: https://nodejs.org/en/download
- pnpm: https://pnpm.io/installation
- Git: https://git-scm.com/downloads
- GitHub Actions: https://docs.github.com/actions

## Verified platform guidance captured in this package

- Tauri's Ubuntu/Debian development prerequisite list includes `libwebkit2gtk-4.1-dev`, `build-essential`, `curl`, `wget`, `file`, `libxdo-dev`, `libssl-dev`, `libayatana-appindicator3-dev` and `librsvg2-dev`.
- Tauri Windows development uses Microsoft C++ Build Tools with the Desktop development with C++ workload and WebView2.
- Tauri's Windows installer documentation states MSI packages must be built on Windows. Cross-compiling Windows installers from Linux is possible with caveats and should not be the primary approach when Windows CI is available.
- Tauri's GitHub pipeline documentation demonstrates a hosted Windows runner and `tauri-action` as one release workflow. This package instead provides an artifact-only starter workflow so a CI build does not automatically publish a public release.

Always check exact current details; actions versions, toolchain requirements, APIs and plugin names may change.
