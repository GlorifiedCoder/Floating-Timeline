---
name: tauri-desktop-development
description: Use when designing, implementing, debugging or packaging the Tauri 2 desktop shell, native windows, tray, shortcuts, startup, notifications or platform integration for this project.
---

# Tauri Desktop Development Skill

1. Read the root `AGENTS.md` and `docs/05-TECHNICAL-ARCHITECTURE.md`.
2. Identify target operating system and distinguish Linux development behavior from Windows release behavior.
3. Check current official Tauri v2 documentation before using window APIs, plugins, configuration keys or permissions.
4. Prefer official maintained Tauri plugins when they fit; verify version compatibility and exact capability permissions.
5. Keep platform-specific code isolated from domain logic.
6. Keep capabilities least-privilege and scoped to the window that needs them.
7. Do not add arbitrary shell execution or broad filesystem access.
8. Add tests or a reproducible manual verification checklist for every native behavior.
9. Verify Windows-specific changes on a Windows runner/device; never claim Linux success proves Windows behavior.
10. Update architecture decisions, changelog and development status.

Expected output: implementation summary, relevant official references, files changed, test evidence, platform limitations and remaining Windows checks.
