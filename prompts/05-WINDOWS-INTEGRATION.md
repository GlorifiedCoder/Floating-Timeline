# Prompt 05 — Windows-Native Integration

Implement Windows-specific behavior behind a clearly separated platform integration layer. First inspect current Tauri 2 docs and verify the relevant APIs/plugins. Before changing permissions or app lifecycle behavior, present the plan.

Requirements:
- Always-on-top timeline window over normal windows.
- Frameless and transparent/semi-transparent rendering.
- Drag and resize with no accidental clicks.
- Persist position/size and recover if monitor topology changes.
- System tray open/hide/quit actions.
- Optional global shortcut.
- Optional startup integration, opt-in by user.
- Optional native notifications, user-configurable.
- Multi-monitor and display scaling support.

Do not claim it can cover UAC secure desktop or every exclusive-fullscreen app. Verify on a real Windows machine. Do not substitute Linux results for Windows verification. Update acceptance checklist.
