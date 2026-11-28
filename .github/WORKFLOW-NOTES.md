# Windows workflow notes

The file `workflows/windows-build.yml` is a template. Adapt it after the application is scaffolded.

Assumptions:
- `package.json` contains `typecheck`, `lint`, `test` and Tauri CLI scripts.
- `pnpm-lock.yaml` exists.
- `src-tauri/tauri.conf.json` configures the NSIS bundle.
- The Tauri build outputs the NSIS executable under `src-tauri/target/release/bundle/nsis/`.

If the generated project uses different scripts or paths, update the workflow to match the real repository. Do not delete checks merely to make CI green; fix or accurately rename them.

The workflow uses a Windows hosted runner. It does not install Visual Studio on the Linux development machine. Hosted runner images already contain a Microsoft build environment, but re-check the runner image documentation if the build fails.

This workflow uploads a private CI artifact; it does not publish a public GitHub Release. Review permissions and release policy before adding publishing.
