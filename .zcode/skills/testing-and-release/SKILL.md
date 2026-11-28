---
name: testing-and-release
description: Use when adding tests, verifying task/time logic, configuring GitHub Actions, building Windows installers, preparing beta releases or reviewing production readiness.
---

# Testing and Release Skill

1. Read `docs/09-TEST-PLAN.md`, `docs/08-WINDOWS-TESTING.md` and `docs/12-RELEASE-CHECKLIST.md`.
2. Identify which test layer applies: Rust unit, frontend unit, integration, Linux smoke test, Windows CI or manual Windows test.
3. Run all relevant checks and report exact commands/results.
4. Never treat a successful Linux build as Windows acceptance.
5. Use a Windows runner for Windows installer output.
6. Start with NSIS `.exe`; add MSI only after the Windows workflow is verified and the user approves it.
7. Keep CI artifact upload separate from public release publication.
8. Do not invent successful test results or sign-off.
9. Record known limitations and update release checklist/status/changelog.

Expected output: test matrix, CI artifact path/name, unresolved checks and release readiness assessment.
