# 12 — Release Checklist

## Before a beta build
- [ ] Product acceptance criteria reviewed.
- [ ] No known critical data-loss issue.
- [ ] Windows build passes on GitHub Actions.
- [ ] NSIS installer generated.
- [ ] Installer tested on a Windows machine.
- [ ] Overlay window behavior tested on Windows.
- [ ] Multi-monitor and DPI checks completed.
- [ ] Sleep/resume and restart behavior tested.
- [ ] App data location documented.
- [ ] Logs contain no private schedule/task content unless explicitly intended.
- [ ] Privacy statement matches actual behavior.
- [ ] Version and changelog updated.

## Before public release
- [ ] Final app name, icon and publisher identity selected.
- [ ] Installer metadata reviewed.
- [ ] Uninstall behavior tested.
- [ ] Upgrade from previous release tested.
- [ ] Database migration and backup/recovery strategy tested.
- [ ] Keyboard accessibility reviewed.
- [ ] Color is not the sole status indicator.
- [ ] No debug tools or development-only URLs remain enabled.
- [ ] Tauri capability permissions reviewed.
- [ ] Dependency licenses reviewed.
- [ ] Code signing decision made; unsigned installer warning documented if not signed.
- [ ] Release artifacts checksum/version documented.

## Release discipline

Do not publish directly from an unreviewed development branch. Use a version tag or approved release workflow. The provided CI template only builds and uploads an artifact; it does not publish a public GitHub Release by default.
