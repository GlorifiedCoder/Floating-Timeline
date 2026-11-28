# 02 — Linux Development Setup

This guide assumes Ubuntu or a recent Ubuntu-based distribution. If the machine uses another distribution, use the matching Tauri prerequisites page instead of running Ubuntu commands.

## What belongs on Linux

Install the toolchain needed to develop and run the Tauri app on Linux:
- Git
- Node.js LTS
- pnpm
- Rust stable toolchain (`rustup`, `cargo`)
- Tauri Linux system dependencies
- ZCode Agent

You do **not** need Visual Studio or Visual Studio Build Tools on Linux. You also do not need Android Studio, Android SDK/NDK, Docker, FastAPI, Supabase or a database server for this desktop MVP.

## 1. Update packages

```bash
sudo apt update
sudo apt upgrade
```

## 2. Install Tauri Linux dependencies

```bash
sudo apt install -y \
  libwebkit2gtk-4.1-dev \
  build-essential \
  curl \
  wget \
  file \
  libxdo-dev \
  libssl-dev \
  libayatana-appindicator3-dev \
  librsvg2-dev
```

These are the Ubuntu/Debian dependencies currently listed by the official Tauri v2 prerequisites guide. Check the official page if package names change or the distribution is not Ubuntu.

## 3. Install Node.js LTS

Install a currently supported Node.js LTS release using the official Node.js download instructions or a maintained version manager. Avoid pinning the project to an old Node version just because a tutorial uses it.

Verify:

```bash
node --version
npm --version
```

## 4. Install pnpm

Use the current pnpm installation instructions. A common approach after installing Node.js is:

```bash
npm install --global pnpm
pnpm --version
```

The repository should commit `pnpm-lock.yaml`. The CI build should use `pnpm install --frozen-lockfile`.

## 5. Install Rust

Use the official rustup instructions. The standard installer command is:

```bash
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

Follow the installer prompts, then reload the shell if required:

```bash
source "$HOME/.cargo/env"
rustup update stable
rustup default stable
rustc --version
cargo --version
```

## 6. Install ZCode Agent

Install ZCode from its official website and open this extracted project folder as a workspace. Keep project-specific instructions in the root `AGENTS.md`. ZCode's current docs describe project instructions and project skills under `.zcode/skills/`.

Recommended ZCode use:
- Use Plan mode for architecture and high-risk changes.
- Use Ask before changes while creating the foundation.
- Use Autonomous mode only for small, well-scoped tasks after reviewing the plan.
- Turn on Workspace Memory only if you want ZCode to keep reusable project context between sessions; memory is local to ZCode and is not a substitute for committed documentation.
- Choose the strongest current coding model available in your ZCode workspace for architecture and difficult debugging. ZCode documentation checked on 28 Nov 2026 currently highlights GLM-5.4; model availability may differ by account.

## 7. Verify the Linux environment

```bash
which git
which node
which pnpm
which rustc
which cargo
```

After the AI agent scaffolds the Tauri app, verify its scripts from the actual `package.json`. Expected common scripts may include:

```bash
pnpm install
pnpm tauri dev
pnpm lint
pnpm test
pnpm tauri build
```

Do not assume these scripts exist until the agent creates them. Run the exact commands declared by the project.

## 8. Linux is not the Windows test environment

You can use Linux to:
- Build React components.
- Run TypeScript checks and unit tests.
- Develop Rust domain logic.
- Run the app in a Linux WebKitGTK window.
- Check general persistence and business rules.

You cannot use a Linux build alone to validate Windows-specific always-on-top, taskbar, multi-monitor, startup, notification, installer and window-compositor behavior. Those require a Windows runner and final testing on a real Windows machine.

## Official references

- Tauri prerequisites: https://v2.tauri.app/start/prerequisites/
- Rust: https://www.rust-lang.org/tools/install
- Node.js: https://nodejs.org/en/download
- pnpm: https://pnpm.io/installation
- ZCode: https://zcode.z.ai/en/docs/welcome
