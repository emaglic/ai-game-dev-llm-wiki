# Game Dev Template

This repo is a starter workspace for AI-assisted browser game development.

The goal is to give coding agents durable project context through a local wiki while keeping the runnable game, human-provided assets, and temporary handoff files clearly separated.

## Folders

- `assets/`: source assets supplied by the human developer. Agents should read from this folder but should not modify or link to these files directly from the game.
- `game/`: the runnable browser game. Agents write HTML, CSS, JavaScript, copied runtime assets, and game data here.
- `executables/`: optional desktop exports grouped by OS and architecture. Generated builds are ignored by Git; the placeholder keeps the directory in the template.
- `desktop/`: created only when desktop packaging is requested, for the wrapper, dependencies, configuration, and repeat-build instructions.
- `editor/`: reusable development tools. The [2D level editor](editor/2D/README.md) includes a verification fixture and a local save server; a future 3D editor can live alongside it.
- `wiki/`: durable project memory for game design, architecture, decisions, plans, asset notes, and level/data formats.
- `wiki/activity/`: per-session agent activity logs for non-blocking coordination.
- `temp/`: ephemeral files shared with agents, such as screenshots or throwaway notes.
- `.codex/skills/init-game/`: the repo-scoped Codex skill for initializing or revising a game project.
- `.agent-workflows/`: provider-neutral agent workflows shared by Codex, Claude, Gemini, and other tools.
- `.agents/`: shared agent-facing project conventions.
- `.agents/locks/`: coordination locks for agent work, including game-code write locks.
- `.agents/runtime/`: ignored runtime state, such as the current local preview server.
- `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`: provider-specific entry files that point agents to the shared project guidelines.

## Agent Provider Support

This template includes lightweight entry files for multiple coding agents:

- `AGENTS.md` for Codex-compatible agents.
- `CLAUDE.md` for Claude Code.
- `GEMINI.md` for Gemini CLI.

The shared source of truth for general agent behavior is `.agents/project-guidelines.md`. Provider-neutral task workflows live in `.agent-workflows/`.

Provider-specific files should stay short and point to the shared guidelines/workflows so the project does not grow competing instruction sets. Outside Codex, `/init-game` should be treated as a plain-text request to follow `.agent-workflows/init-game.md`, not as a reason to create a native command or skill.

The `/self-review` workflow asks an agent to review recent work for request fit, code risks, and this template's native-ish browser game goals. Agents should recommend it after meaningful work or before commits, but should ask before running it and briefly explain what it checks and why it is useful at that moment.

The [/ui-ux-review workflow](.agent-workflows/ui-ux-review.md) reviews usability, visual design and interaction consistency for **either the game or the editor**, one target per pass. It offers prioritized suggestions without making interface changes. It considers icon-only, text-only and combined controls case by case, including tooltips, colors and icon meanings. Use `/ui-ux-review editor` or `/ui-ux-review game`; if you omit the target, the agent asks which to review. Codex also provides the [repo-scoped skill](.codex/skills/ui-ux-review/SKILL.md) as `$ui-ux-review`.

## Initializing A Game

For a 2D game, initialization uses the [shared editor data contract](editor/2D/FORMAT.md). The game's runtime consumes the same manifest, settings, catalog and levels edited by the editor.

Use `/init-game` or `$init-game` with Codex to start a new game in this template.

On first use, the skill should ask about the game concept, target style, controls, visuals, and any assets to consider. It can then scaffold concise wiki pages and starter files under `game/`.

If `/init-game` is run again after the project has already been initialized, the skill should not overwrite the existing wiki or game scaffold. It should summarize what exists and ask what you want to change.

## Establishing And Updating Art Direction

After learning your gameplay concept during initialization, the agent offers to establish art direction now or defer it while you prototype. Deferral does not block initialization. Any direction established before initialization is preserved.

Ask for `/art-direction` or say "help me establish the game's visual style" to follow the [art direction workflow](.agent-workflows/art-direction.md). In Codex, invoke `$art-direction` using the included [repo-scoped skill](.codex/skills/art-direction/SKILL.md). Other providers can follow the same shared workflow without installing a native command or skill. Use it before gameplay exists or at any point during development. It covers visuals only, leaving music and sound effects for separate work.

Describe the mood, references, and existing assets you want to retain. The agent develops one direction initially; request alternatives if you want them. When you are ready and image generation is available, it creates sample images showing gameplay, assets, menus, and HUD in a cohesive style. Give feedback and iterate until you agree. If image generation is unavailable, the agent explains the limitation and can still create a visual brief and reusable prompts.

The approved direction lives in `wiki/art-direction.md`, with visual references under `wiki/art-direction/`. It provides practical rules for palette, shapes, textures, lighting, typography, icons, UI, and relevant production specifications. Future visual work consults it automatically. Concept boards are references; runtime assets still need preparation and verification.

Art direction supports 2D, 3D, and hybrid games, including sprites, models, materials, animation, and interfaces. Production requirements follow the game: sprite dimensions and filtering for 2D assets, or scale, geometry budgets, textures, rigs/animations, and export compatibility for models, as applicable. The agent checks available creation tools and explains limitations. Concept images can guide modeling but are not usable 3D models; actual assets need verification in the game's renderer. Hybrid games coordinate the different asset types within one visual identity.

The process also considers title/logo treatment, recurring motifs, complete screen composition, relevant secondary screens, and feedback for moments such as selection, damage, rewards, and transitions. Different areas or modes can vary while sharing a recognizable identity. Cohesion and intentional detail matter more than complexity, so simple visual styles are equally supported. When applying a direction, the agent identifies remaining provisional elements within the requested scope and records deferred work.

Approval and implementation are separate. Say "apply the approved art direction to the game" when ready, or request approval and implementation together. Simple prototype graphics can remain until then. The agent checks the affected assets and interfaces, preserves gameplay and authored content, and tracks what has actually been updated.

To change direction mid-development, use `/art-direction` again or explain what should change. The agent starts from the current guide, explores changes, and records the replacement after your approval. Request a complete overhaul or gradual transition when asking for implementation; approving a revised guide alone does not restyle the existing game.

## Establishing And Updating Sound Direction

Use `/sound-direction` or ask to establish the game's sound effects and music to follow the [sound direction workflow](.agent-workflows/sound-direction.md). During initialization, the agent offers this optionally alongside art direction. You can defer it while prototyping and return at any time, or establish effects and music separately.

Work with the agent on mood, sound texture, instrumentation, and representative samples when audio tools are available. The approved guide lives in `wiki/sound-direction.md`, including a cue inventory mapping sounds/music to events and screens. Ongoing music is designed and verified to loop seamlessly by default; one-shot stingers or endings remain possible.

Once ready, ask the agent to populate the game with effects and music. That authorizes creation and integration within the agreed scope without directing every asset individually. Alternatively, request one sound or track at a time, or a reviewable batch, to audition, approve, reject, or regenerate before integration. You can later refine individual cues without replacing the overall direction. Direction approval alone does not start a game-wide audio implementation.

Capabilities depend on available audio tools; the agent explains limitations and can provide briefs/prompts or help use suitable licensed audio when generation is unavailable. Commercial-use rights and attribution requirements are checked before adoption. Runtime audio is stored locally with separate music/effects settings, appropriate browser activation/loading behavior, and gameplay verification.

## Migrating An Existing Game

Use `/migrate-game` or `$migrate-game` after copying an existing project's `game/` and `wiki/` into a newer template clone, or updating the template in your existing game repository. The [shared workflow](.agent-workflows/migrate-game.md) and [Codex skill](.codex/skills/migrate-game/SKILL.md) ask how you prepared the project and offer instructions if needed; include those details in your request to skip redundant questions.

Migration checks compatibility, adapts the existing game and updates wiki pages in place without running initialization. It preserves the game's design and authored content, verifies editor/runtime integration, and avoids unnecessary changes when already compatible. It relies on your preparation details and actual compatibility checks, without adding template-version tracking records.

## Browser-First Development

To open the editor without initializing a game (choose Load example editor on the missing-project screen):

```powershell
python editor/2D/server.py --open
```

To edit a future game, add `--project game/game.project.json`. The server is local, confines saves to that manifest's project, and needs no dependencies. See the [editor guide](editor/2D/README.md) for controls, import/export, extensions and verification. Template-only editor work leaves `wiki/` unused.

This template does not require NodeJS by default.

Initial games should prefer browser-native ES modules:

```html
<script type="module" src="./src/main.js"></script>
```

JavaScript modules can import each other with relative paths:

```js
import { Game } from "./game.js";
```

Because browser modules usually need to be served over HTTP, run the game with any simple static server. NodeJS is optional. Python's built-in server, VS Code Live Server, or another static server is enough for the no-build starting point.

NodeJS may become useful later for bundling, TypeScript, asset pipelines, or packaging the game as a desktop executable with Electron.

## Optional Desktop Applications

Use `/package-game`, Codex's `$package-game` [skill](.codex/skills/package-game/SKILL.md), or ask to package your game as an Electron application. The [shared workflow](.agent-workflows/package-game.md) first checks your game, installed Node.js/npm versions, and the tools needed for your requested OS/architecture. Missing prerequisites are explained with official installation links and recheck instructions; system software is not installed automatically. Normal browser development still needs none of these packaging dependencies.

The default is a runnable application for the current OS/architecture. You can request installers or additional targets, but some formats require another operating system or additional tools. Signing/notarization and publishing are separate release steps. Players receive Electron's bundled runtime and do not need Node.js installed.

When packaging is set up for your game, the agent creates or adapts `desktop/` and documents repeatable commands you can run from the repository root:

```text
npm --prefix desktop ci
npm --prefix desktop run desktop:package
npm --prefix desktop run desktop:make
```

The first command installs locked dependencies for first use or after dependency changes. The other commands build the latest saved game as an application or configured installer/distribution formats. Windows users also receive `package-game.bat` as a convenience launcher. These commands and launcher are generated during packaging setup; they are not installed in the unused template.

Exports go to `executables/<os>/<architecture>/app/` and, when requested, `installers/`. OS folders are `windows`, `macos`, and `linux`; architectures distinguish builds such as `x64` and `arm64`. Keep the full application bundle together, including its support files. Packaging includes runtime game content rather than the wiki, editor, or source asset inbox. The agent reports exact output paths and what was tested.

## Game File Organization

Game files should be organized into directories under `game/` rather than scattered as loose files. The exact structure can fit the game, but common directories include:

- `src/` or `js/` for first-party JavaScript.
- `styles/` or `css/` for stylesheets.
- `assets/` for runtime asset copies.
- `data/` for levels and other JSON/data files.
- `vendor/` or `lib/` for third-party browser libraries.

Root-level files such as `index.html`, `manifest.webmanifest`, and `sw.js` are fine when needed.

Agents explicitly evaluate established libraries/frameworks against custom infrastructure and favor them when they simplify implementation and provide predictable behavior. Simple games can still use custom code. Browser-first development does not mean avoiding libraries or automatically requiring Node/npm.

Selected libraries should be well-established, actively maintained, supported, and non-deprecated, with current status checked against official sources. Agents obtain exact versions from verified official npm packages, upstream releases, or maintainer repositories, and ship runtime dependencies locally under `game/vendor/`, `game/lib/`, or local build output. Necessary supporting resources and licenses are included; CDN runtime dependencies require your explicit choice. Versions, sources, selection rationale, and repeatable setup are documented for the game. Any required build tooling is explained before introduction.

Library use still requires integration checks: agents should verify foundational collision, authored layer ordering, live entity placement, and saved editor changes in a small playable example before expanding content. See [runtime libraries and reuse](.agents/project-guidelines.md#runtime-libraries-and-reuse).

Agents should prefer free, open-source libraries with permissive licenses compatible with selling a game, including keeping your own game code closed source, without mandatory royalties or paid commercial licenses. License checks include the chosen versions, transitive dependencies, and bundled assets/fonts. Required credits, notices, and other obligations are documented and included where needed. Unclear or conflicting terms must be raised before adoption, with suitable alternatives; open source does not mean obligation-free, and copyleft does not inherently prohibit selling software.

## Responsive Game Viewport

Games built from this template should make the game the main focus of the page. By default, the game should use as much of the browser viewport as feasible, and fullscreen mode should use the full screen.

Agents should avoid tiny fixed-size game windows unless you explicitly ask for that style. Gameplay, menus, HUD, and controls should adapt for desktop, tablet, and mobile screens without being cut off or unreachable.

Use 16:9 as the default target aspect ratio when a fixed gameplay aspect is useful. It is not a hard rule: portrait games may use 9:16, square games may use 1:1, and other formats can be chosen based on the game. The game should preserve its aspect ratio and use letterboxing or pillarboxing when needed instead of stretching, squashing, or cropping.

Menus should feel like console-game menus: fit within the viewport and use tabs, pages, or submenus instead of long scrolling lists where practical, while preserving readability on small screens and with larger text.

By default, applicable game menus are designed for gamepad navigation first, with keyboard, mouse, and touch support too. Related options use tabs where useful; boolean settings prefer styled toggles and bounded numeric settings prefer styled sliders, with discrete selectors where appropriate. Moving focus to an offscreen option automatically scrolls its content section into view without selecting a scrollbar. Menu headings and navigation remain available where practical, with clear focus, input prompts, consistent confirm/back behavior, and separate mappings for tab switching and value adjustment. These are starting guidelines you can override for your game; see the [shared menu baseline](.agents/project-guidelines.md#console-style-menus-and-icons).

## Clear Gameplay And HUD

Gameplay, HUD, and menus should communicate with recognizable visuals, symbols, short labels, and concise prompts wherever sufficient. Agents should avoid redundant instructions and persistent explanatory paragraphs during play. Longer guidance and legends belong in an accessible How to Play section of the pause/settings menu, with brief contextual help for unfamiliar interactions when needed. Essential immediate feedback, accessible names, and game-specific narrative remain available. These are defaults you can override; see [player-facing communication](.agents/project-guidelines.md#concise-player-facing-communication).

## Iframe Compatibility

Games should be iframe-friendly when practical, so they can later be embedded on a personal site, itch.io, or another host.

This is a secondary goal. The default experience should still feel like a polished full-viewport game or app. Iframe support should not cause agents to design the game as a tiny widget.

Agents should avoid depending on parent-page scripts or cross-origin parent access, and fullscreen should degrade gracefully when iframe permissions or browser restrictions prevent it.

## Input And Gamepads

Most games built from this template should include gamepad support by default, using the browser Gamepad API and an Xbox-style controller layout as the baseline.

Agents can choose the exact mapping that fits the game. Common defaults are left stick or D-pad for movement/navigation, A for confirm/jump/interact, B for cancel/back/secondary action, X/Y for extra actions, shoulder buttons/triggers for modifiers or genre-specific actions, and Start/Menu for pause.

When gamepads fit the game, the complete experience should work using only a controller, including menus, settings, dialogs, pause, and results screens, with visible focus and consistent confirm/back actions. Keyboard, mouse, and touch remain available as appropriate. Games that do not suit gamepads may use suitable keyboard/mouse or direct touch input instead; agents should ask only when suitability is unclear.

When gamepad-style controls make sense, agents should also include a virtual gamepad for touch devices. It should be enabled by default only on likely mobile/tablet devices, disabled by default on desktop, and adjustable from the game's settings menu.

Virtual controls should be comfortable while holding the device: movement near the lower-left edge, a second stick or frequent actions within lower-right thumb reach, and less frequent actions slightly above where useful. An Xbox-style layout is the starting point, adapted to the game, device size, safe areas, and thumb reach rather than copied rigidly. Agents should check simultaneous touches, spacing, thumb occlusion, and release/cancellation behavior from the first implementation.

Touch screens cannot fully reproduce physical shoulder controls while both thumbs operate sticks. Agents can offer solutions suited to the game, such as automatic acceleration or a toggle instead of holding an accelerator. These adaptations are considered case by case, with consequential gameplay changes agreed with you and active states clearly shown. See the [touch control guidance](.agents/project-guidelines.md#touch-control-ergonomics). Agents should state when physical touch-device testing was unavailable.

## Local Multiplayer

For players sharing one device, support a gamepad per player when gamepad controls fit. Player 1 controls shared menus and their own choices; each other player controls their own character, team, and other choices independently using their assigned gamepad. Show clear ownership/focus and handle joining, leaving, controller disconnections, and Player 1 reassignment gracefully.

Most local multiplayer games should have a lobby for joining/leaving, required selections, and readiness before Player 1 starts the match. Games that work better without a lobby can use a more suitable flow.

## Icons And Asset Loading

Include a suitable icon library by default, such as Google's Material Icons, shipped locally with its license rather than loaded from a CDN. Agents should choose icons, text, or both to suit each control, and give icon-only controls accessible names.

Consider asset loading from the start. Preload what is needed for the initial screen or upcoming stage, use brief loading screens/transitions when useful, and release unused previous-stage assets while retaining shared resources. Small games may need only a simple initial load; avoid unnecessary loading screens and artificial delays.

## Settings Menu

By default, games launch to a dedicated title screen with Start/Play and Options/Settings. Start proceeds to any required lobby/selection or into play. Options opens a separate settings view, with Back returning to the title; the title screen is not a combined settings form. In-game settings can reuse that view while returning to the active session. You can explicitly request a different launch flow.

Playable games should include a settings menu by default, preferably opened with a small gear icon button with an accessible label/title.

By default, the settings menu should include fullscreen and virtual gamepad controls when applicable. Fullscreen should work where the browser supports it and degrade gracefully where it does not, especially on mobile browsers.

## Running The Game

On Windows, double-click `run-editor.bat` or `run-game.bat` in the repository root. Both launchers work from any current directory, detect Python (`python` or `py -3`), and keep the server in their console window. Open the printed URL and press Ctrl+C to stop.

The editor launcher uses `game/game.project.json` when present. Otherwise, the page explains that no game project exists and offers an explicit example/demo load. Example edits stay in memory; fixture saving is disabled in both editor and server. It accepts the editor server's flags, for example `run-editor.bat --open --port 8766` or `run-editor.bat --project path/to/game.project.json`. The game launcher serves `game/` at `http://127.0.0.1:8000/`; pass a different port with `run-game.bat 8001`. Until a game is created, that folder has no playable entry point.

You can ask Codex to run, play, or preview the game. Agents should serve the `game/` directory with a local static server and give you the localhost URL.

Agents should reuse an existing preview server when one is already running instead of starting a new server every time. Runtime server state belongs in `.agents/runtime/preview-server.json`, which is ignored by git.

The default preference is a non-Node static server, such as Python's built-in HTTP server, because NodeJS is not required by this template.


## Concurrent Agent Sessions

This template supports multiple agent sessions working in the same repository.

For wiki and documentation work, agents use optimistic coordination: they keep per-session logs in `wiki/activity/`, check recent activity before starting, and reread files before writing if the OS last modified timestamp changed since they last read them.

For game-code work, agents use a stronger lock: `.agents/locks/game-write.lock`. If that lock exists, another agent should not edit `game/`. If the lock looks stale, the agent should report its age and contents, then ask before clearing or overriding it.

## Asset Flow

Human-supplied assets begin in root `assets/`.

When an agent uses an asset, it should copy that file into `game/assets/` or a suitable subfolder under `game/`, then reference the copied file from game code.

This keeps the original source assets separate from the game's runtime assets.

## Wiki Expectations

Template maintenance does not initialize, read, or populate the game wiki or create game activity logs. Initialize the wiki when starting an actual game project.

During game development, the wiki should stay concise and durable. Good wiki material includes:

- Game concept and scope.
- Core mechanics and controls.
- Architecture and file responsibilities.
- Asset usage notes.
- Approved art direction and visual references, with implementation status.
- Level or data formats.
- Durable decisions and rationale.
- Current tasks and open questions.

Temporary debugging notes, raw command output, and one-off observations should not be added unless they become useful project knowledge.
