# 08 — Windows Build and Testing Guide

## Why Windows is a separate stage

The source code can be authored on Linux, but native Windows behavior and Windows packaging must be checked on Windows. Do not claim a Windows release is verified until the artifact has been installed and tested on a Windows machine.

## Recommended pipeline

1. Develop on Ubuntu/Linux.
2. Commit and push source to GitHub.
3. GitHub Actions checks out the repository on `windows-latest`.
4. The runner installs Node/pnpm and Rust, then builds Tauri.
5. CI uploads the resulting NSIS `.exe` as an artifact.
6. Download the artifact and install it on the Windows test machine.
7. Log bugs and fix them in the Linux development workspace.

## Does Linux need Visual Studio?

No. The Linux development machine does not need Visual Studio or Visual Studio Build Tools.

For a local Windows build, Tauri's Windows prerequisites require Microsoft's C++ Build Tools with the **Desktop development with C++** workload and the Windows SDK. Microsoft Edge WebView2 is used by Tauri; it is already present on many modern Windows 10/11 installations, but the installer must handle the runtime appropriately.

The GitHub-hosted `windows-latest` image provides a Windows build environment. Check the image contents and current Tauri requirements if the workflow fails.

## First distribution format

Recommended first target: NSIS setup `.exe` built by the Windows runner.

Why:
- It fits a familiar downloadable Windows installer flow.
- It avoids starting with a separate MSI-specific requirement.
- It keeps the initial build pipeline straightforward.

Optional later target: MSI. Tauri's current documentation notes MSI packaging requires Windows and may require the Windows optional VBSCRIPT feature. Do not promise MSI until a Windows CI build has verified it.

## Example Windows build workflow

See `.github/workflows/windows-build.yml`. It is a template, not a guaranteed drop-in file before the app scaffold exists. The actual project must contain:
- `package.json` with `tauri` script/dependency;
- `pnpm-lock.yaml`;
- `src-tauri/tauri.conf.json`;
- `bundle.targets` configured for NSIS or a supported CLI `--bundles nsis` option.

The workflow is intentionally artifact-only. It does not automatically publish a public release.

## Windows acceptance checklist

### Install and launch
- [ ] Installer runs on a clean Windows user account.
- [ ] App launches without a developer terminal.
- [ ] WebView2 prerequisite is handled.
- [ ] No admin permission is requested unless genuinely needed.
- [ ] Uninstaller removes app files cleanly and preserves user data only according to documented policy.

### Overlay
- [ ] Timeline remains above normal windows.
- [ ] It does not steal focus on hover.
- [ ] Drag works without accidental segment clicks.
- [ ] Resize works and preserves usable dimensions.
- [ ] Widget restores to a visible position if a monitor is disconnected.
- [ ] Taskbar behavior is intentional.
- [ ] Popup remains inside the visible work area.
- [ ] Escape/outside click behavior works.

### Time and schedules
- [ ] Current marker tracks local time.
- [ ] Countdown remains correct after app restart.
- [ ] Countdown catches up after sleep/resume.
- [ ] Time scale labels do not overlap at min/normal/max width.
- [ ] Gaps and different activity durations render correctly.
- [ ] Midnight and timezone edge cases are tested.

### Display and desktop integration
- [ ] 100%, 125%, 150% and 200% display scaling checked where available.
- [ ] Single monitor checked.
- [ ] Multiple monitors checked, including different scaling factors if possible.
- [ ] Keyboard navigation works.
- [ ] System tray open/hide/quit behavior works.
- [ ] Startup preference works after user opt-in.
- [ ] Notifications respect user preferences.

### Data
- [ ] Activities survive restart.
- [ ] Tasks survive restart.
- [ ] Completing a task records the right task and timestamp.
- [ ] Replace/reschedule actions do not lose unfinished work.
- [ ] App update does not reset the database.
- [ ] Failed migration has a documented recovery path.

## Important platform limitation

“Always on top” means above ordinary windows according to Windows window manager behavior. Do not claim that the overlay can appear above secure desktop/UAC prompts or every exclusive-fullscreen game/application.
