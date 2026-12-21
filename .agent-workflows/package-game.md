# Package Game Workflow

Use this provider-neutral workflow for `/package-game` or requests to package the browser game as a desktop application. Electron is the initial supported method. Codex provides `$package-game` as a thin adapter. This is optional: ordinary development and preview continue under `game/` without requiring Node.js, npm, Electron, or a bundler.

Do not run packaging during initialization or template maintenance. This document defines future behavior; it does not install tools or scaffold a desktop application in the unused template. For actual game projects, follow shared wiki coordination and game write-lock rules. Preserve existing packaging configuration and human edits on repeated invocation.

## Establish scope and inspect prerequisites

Inspect the existing game entrypoint, runtime dependencies, asset/data loading, saved data, and any desktop configuration. If there is no runnable game, explain what is missing without initializing one. Use target OS, architecture, and output type supplied by the user; ask only for consequential missing choices. Otherwise default to a local packaged application for the host OS/architecture, explaining the default. Distinguish an application bundle from an installer or distribution archive.

Read current official requirements for the chosen maintained Electron release, Electron Forge, and requested makers before selecting versions. Check installed Node.js and npm versions, host OS/architecture, and relevant platform tools against those requirements and package engine ranges. Do not hardcode a permanent minimum version here or assume that finding a `node` command proves compatibility. Existing projects should retain compatible locked versions unless an upgrade is needed.

If prerequisites are missing or incompatible, report installed versus required versions, what each missing tool does, official download links, and OS-appropriate installation steps. Recommend a compatible Node LTS release with npm where appropriate, explain reopening the terminal after installation, and provide commands to recheck. Do not silently install system software or modify PATH. Complete any independent assessment, but stop dependent setup/build steps until prerequisites are available. Missing prerequisites are a normal supported outcome, not a reason to introduce Node into browser development.

Evaluate each target separately. Cross-platform packaging and installer generation have maker-specific limitations; do not promise all OS builds from one machine. Explain which targets are possible locally and which need another OS or additional tooling. Offer CI as an alternative where useful, without creating external resources or publishing builds unless requested. Report successful, blocked, and untested targets separately.

## Create an isolated desktop setup

When prerequisites and scope permit, create or adapt `desktop/` containing the wrapper, package manifest, dependency lockfile, build configuration, and reusable build scripts. Prefer Electron Forge unless the existing project has a suitable packaging tool. Use project-local dependencies and reproducible installs; do not require a global Forge installation. No frontend bundler is required merely to wrap browser-native modules. Keep dependency installs, caches, and intermediate outputs out of Git; retain configuration, scripts, and the lockfile. Document selected versions and their supported Node/npm requirements.

Bundle the latest saved `game/` runtime content on every build, using an explicit inclusion/staging process rather than copying the repository wholesale. Include necessary local vendors, licenses, assets, and data. Exclude wiki, editor, source asset inbox, temporary files, credentials, export outputs, and unrelated development files. Do not maintain a separately edited duplicate game. Keep generated staging files separate from sources and prevent recursive inclusion of prior exports.

Preserve browser compatibility and the existing browser preview commands. Choose a local loading approach that supports the game's ES modules, fetch calls, relative asset paths, and storage. Prefer a confined standard/secure application protocol when appropriate; verify its fetch capabilities and path boundaries. Do not assume `file://` reproduces HTTP behavior or require Python/a separately launched preview server in the packaged app. Assess service-worker/cache behavior so desktop builds do not serve stale game content. Keep saves in an appropriate writable user location or persistent browser storage, not inside the read-only installed application. Explain whether browser saves are separate; do not promise automatic migration.

Use Electron's secure renderer configuration: disable renderer Node integration, retain context isolation and sandboxing, expose only narrow validated preload/IPC APIs if needed, and restrict unexpected navigation/window creation. Do not disable web security to bypass loading problems. Keep the wrapper small; desktop features and auto-updates are optional, not implicit additions.

## Repeatable user-operated builds

Generate documented commands runnable from the repository root:

```text
npm --prefix desktop ci
npm --prefix desktop run desktop:package
npm --prefix desktop run desktop:make
```

Implement these scripts in `desktop/package.json`: `desktop:package` creates a runnable application bundle, while `desktop:make` creates the configured installer/distribution formats. Explain that `ci` installs locked dependencies for first use or after lockfile changes; normal builds do not need to reinstall them. The first dependency install may need to generate the lockfile. Document target-selection arguments or separate scripts and make unsupported targets fail clearly rather than silently building the host target.

For Windows users, also create a root `package-game.bat` convenience launcher when establishing packaging. It must work from any current directory, quote paths, check prerequisites/dependency availability, call the documented scripts, propagate failures, and print the exact output path. Default to the local packaged app, offer a documented make/installer option, and preserve an existing launcher. Neither launcher nor commands should silently install system prerequisites, change dependency versions, publish artifacts, or require an agent. Provide actionable errors for missing dependencies and stale configuration. Test launchers and underlying commands appropriately.

## Export layout

Use this repository-relative output contract, creating only requested targets and formats:

```text
executables/
|-- .gitkeep
|-- windows/
|   `-- x64/
|       |-- app/
|       `-- installers/
|-- macos/
|   `-- arm64/
|       |-- app/
|       `-- installers/
`-- linux/
    `-- x64/
        |-- app/
        `-- installers/
```

`app/` contains the complete runnable bundle, including support files, not just an isolated executable. `installers/` contains requested installer or distribution archives; explain their actual format. Normalize tooling platform identifiers to these folder names and use explicit architecture names, including `universal` only for an actual universal build. Keep intermediate work outside final target folders and expose only successful build outputs as current results. Make artifact collection deterministic so stale files are not reported as newly built.

Preserve `.gitkeep` and ignore generated exports in Git. Before cleaning/replacing generated files, resolve and validate target paths within the intended build/export workspace. Do not wipe all exports, other OS/architecture builds, or arbitrary user files to rebuild one target. Report build failures honestly and preserve sources.

## Verify and hand off

Launch the packaged application where available and verify startup without a development server, modules/data/assets, offline behavior when supported, saves across relaunch, fullscreen, resizing, controller/menu input, and relevant desktop lifecycle behavior. Confirm only runtime files were shipped and the browser game still works after any integration changes. State which OS/architectures were built versus actually launched and any unavailable hardware checks.

Local unsigned builds are acceptable for testing. Explain platform warnings and signing/notarization requirements when public distribution is requested; do not claim an unsigned build is signed or release-ready. Keep credentials outside committed files. Do not publish, configure paid signing services, or add auto-updates without authorization.

Report exact application/installer paths, build commands, versions, and blockers. For an actual game, document durable packaging setup and repeat-build instructions in `desktop/README.md` and link them from relevant wiki architecture notes; update the game's asset/license notes when needed. Do not create these game-specific records during template maintenance.

## Official references

Consult these at execution time for current requirements and platform details:

- [Node.js downloads](https://nodejs.org/en/download)
- [Electron prerequisites](https://www.electronjs.org/docs/latest/tutorial/tutorial-prerequisites)
- [Forge prerequisites](https://forge.electronjs.org/getting-started/)
- [Forge build lifecycle and cross-platform limitations](https://forge.electronjs.org/core-concepts/build-lifecycle/)
- [Forge makers](https://forge.electronjs.org/config/makers/)
- [Electron application protocols](https://www.electronjs.org/docs/latest/api/protocol)
- [Electron security](https://www.electronjs.org/docs/latest/tutorial/security)
- [Packaging and signing](https://www.electronjs.org/docs/latest/tutorial/tutorial-packaging)
