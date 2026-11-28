# Prompt 06 — Configure Windows CI and Package a Beta

Read `docs/08-WINDOWS-TESTING.md` and inspect the repository before editing the workflow.

Tasks:
1. Confirm package manager, lockfile, Tauri config, app version, bundle identifier and scripts.
2. Adapt `.github/workflows/windows-build.yml` to the actual project.
3. Use a Windows hosted runner to build the NSIS setup `.exe`.
4. Upload the installer as a CI artifact; do not create a public release automatically.
5. Run frontend checks, Rust checks and tests before packaging.
6. Document how to manually trigger the workflow and download the artifact.
7. List tests that still require a human Windows machine.

Do not add code signing secrets or public release publication unless the user explicitly approves and provides the required signing setup. Update release checklist and changelog.
