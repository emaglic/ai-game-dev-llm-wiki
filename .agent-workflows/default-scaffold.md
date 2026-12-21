# Default Scaffold

Use this reference when the init-game workflow is creating the first wiki and starter game structure for an uninitialized project.

## Wiki Files

Create only the wiki files that are useful for the user's chosen game. For a normal first initialization, prefer this set:

- `wiki/project-brief.md`: game concept, target platform, audience, controls, and current scope.
- `wiki/game-design.md`: core loop, player actions, win/loss conditions, progression, scoring, enemies, items, levels, and feel goals.
- `wiki/architecture.md`: technology choices, folder structure, major modules, runtime assumptions, and how to run locally.
- `wiki/assets.md`: source assets from root `assets/`, runtime copies in `game/assets/`, licensing/provenance if known, and usage notes.
- `wiki/level-format.md`: JSON structure for level data when the game has levels, maps, waves, rooms, encounters, or scripted scenes.
- `wiki/decisions.md`: dated durable decisions with short rationale.
- `wiki/tasks.md`: current build tasks, open questions, and next useful work.
- `wiki/activity/`: per-session activity logs used for non-blocking coordination between agents.

Keep the initial wiki concise. Empty headings are less useful than short, honest notes about what is known and unknown.

When art direction is being developed, maintain `wiki/art-direction.md` and approved images under `wiki/art-direction/` following [the art direction workflow](art-direction.md). Preserve direction established before initialization and link it from the game design or project brief. If deferred, note that in existing brief/tasks rather than creating an empty guide. Consult approved direction for starter artwork, menus, HUD, fonts, and icons; identify provisional implementation choices.

When sound direction is being developed, maintain `wiki/sound-direction.md` with approved principles, cue mappings, and implementation status, following [sound-direction.md](sound-direction.md). Preserve notes established before gameplay and link them from relevant design/overview notes. Do not create empty audio guides or generate audio for a deferred workflow. Integrated audio belongs in `game/assets/audio/` or the game's existing layout.

## Coordination Files

Create `wiki/activity/` for per-session activity logs. Keep `.agents/locks/` available for coordination locks, including `.agents/locks/game-write.lock` when an agent is actively editing files under `game/`.

Keep `.agents/runtime/` available for local runtime metadata such as `.agents/runtime/preview-server.json`. Runtime metadata and active lock files should be ignored by git, while `.gitkeep` placeholders may be committed to preserve the template directories.

Do not create an active game write lock during first initialization unless the agent is about to edit game files as part of that same task. Remove the lock when game-code edits are complete.

Do not create a preview server record during first initialization unless an agent actually starts a local preview server.

## Starter Game Files

For a browser-native starter that does not require NodeJS, use ES modules:

```text
game/
|-- index.html
|-- manifest.webmanifest
|-- sw.js
|-- data/
|-- styles/
|   `-- main.css
|-- src/
|   |-- main.js
|   |-- game.js
|   |-- input.js
|   |-- ui.js
|   `-- world.js
|-- vendor/
`-- assets/
```

In `index.html`, load JavaScript with:

```html
<script type="module" src="./src/main.js"></script>
```

In module files, use relative imports:

```js
import { Game } from "./game.js";
```

Document that browser ES modules generally need a static server. Do not require NodeJS. Suggest options such as Python's built-in HTTP server, VS Code Live Server, or any equivalent static server.

Keep loose files in `game/` to a minimum. Entry files such as `index.html`, `manifest.webmanifest`, and `sw.js` may live at the root; JavaScript, styles, runtime assets, level data, and third-party libraries should live in organized subdirectories.

For a 2D game, additionally create `game/game.project.json`, `game/data/settings.json`, `game/data/elements.json`, and individual files under `game/data/levels/`, following [the shared editor contract](../editor/2D/FORMAT.md). This layout is a default, not a path requirement: the manifest resolves paths relative to itself. Load this data in the runtime and verify editor saves affect runtime behavior. Keep the reusable editor under `editor/2D/`; do not copy the verification fixture into a game without adapting it to the chosen design.

Use manifest/settings/catalog version 1 and level version 2. Store tile positions and dimensions in whole pixels, with independent `tileSize` defaults and snapping grid spacing. Runtime loaders must interpret those pixels directly and use developer-editable level dimensions for room boundaries.

Follow [runtime libraries and reuse](../.agents/project-guidelines.md#runtime-libraries-and-reuse): evaluate maintained libraries/frameworks against custom infrastructure, obtain verified exact versions from official sources, and ship dependencies locally rather than relying on CDNs. Include transitive runtime resources and licenses. Record selection rationale, versions, provenance, and repeatable setup in `wiki/assets.md` or `wiki/architecture.md`. Validate foundational collision and rendering behavior before expanding the starter into extensive content. Browser-native modules do not prohibit libraries or mandate Node/npm.

## UI, Multiplayer, And Loading Defaults

Include a dedicated title screen on fresh launch, with Start/Play and Options/Settings as separate entries. Settings opens its own view and returns to its invoking context; Start proceeds through required lobby/selection or into gameplay. Reuse settings components without merging title navigation into a settings form. Verify launch, settings/back, and start flows under the shared menu baseline unless the developer requests another flow.

For selected dependencies and bundled resources, apply the shared preference for free, open-source, permissive licenses compatible with commercial game distribution. Verify relevant transitive licenses, preserve required notices in runtime files, and record obligations before adoption; do not defer license compatibility until packaging or release.

Start applicable menus with gamepad-first navigation plus keyboard, mouse, and touch support. Apply the shared menu baseline for tab grouping, styled toggles/sliders, focus-driven scrolling within sections, and clear focus/value-adjustment behavior. Keep the menu shell within the viewport and honor explicit developer overrides.

Follow the shared [console-style menu and icon baseline](../.agents/project-guidelines.md#console-style-menus-and-icons): keep menus in the viewport using tabs/pages/submenus, make every applicable flow controller-navigable, and ship a suitable icon library and license locally. Choose icon-only, text-only, or combined controls by context, with accessible names for icon-only buttons.

For local multiplayer, follow [controller ownership and lobby guidance](../.agents/project-guidelines.md#local-multiplayer-and-controller-ownership): support a gamepad per player, let Player 1 control shared menus and their own choices, and let everyone independently control their own choices. Usually provide a lobby for joining/leaving, selections, and readiness, unless another flow fits better. Handle controller assignment and disconnection recovery.

Plan [asset loading and lifetime](../.agents/project-guidelines.md#asset-loading-and-lifetime) from the starter: load what is needed soon, use brief loading transitions where useful, and release unused stage assets while retaining shared resources. Do not require a loading screen or whole-game preload for every game.

## Responsive Viewport Defaults

Design the initial game shell so the game is the primary page experience and uses as much of the available browser viewport as feasible.

Use 16:9 as the default target aspect ratio when a fixed gameplay aspect is helpful. Preserve aspect ratio when scaling, and use letterboxing or pillarboxing on mismatched screens instead of stretching or cropping.

Menus, HUD, buttons, and gameplay-critical UI should remain visible, reachable, and usable on desktop, tablet, and mobile. If the user's game concept suggests a portrait, square, ultrawide, or otherwise specialized format, propose that aspect ratio and let the user guide the choice.

## Iframe Compatibility

When practical, design the game shell so it can also run inside an iframe. This is a nice-to-have compatibility goal and should not make the standalone game feel less like a polished full-viewport app.

Prefer sizing from the game's own root container instead of assuming top-level page dimensions. Avoid relying on parent-page scripts or cross-origin parent access. Handle fullscreen restrictions gracefully when embedded.

## Input Defaults

For most games, include a browser Gamepad API input path in addition to keyboard, mouse, pointer, or touch controls as appropriate.

Use an Xbox-style controller as the default layout model. Typical defaults are left stick or D-pad for movement/navigation, A for confirm/jump/interact/primary action, B for cancel/back/secondary action, X/Y for extra actions, shoulder buttons/triggers for modifiers or genre-specific actions, and Start/Menu for pause.

Make gameplay and all menus usable with only a gamepad when supported. If the concept is a poor fit, gamepad support may be skipped for appropriate keyboard/mouse or direct touch input; ask only when suitability is unclear.

Document the chosen control scheme in the wiki and, when useful, in the game's controls/settings UI.

When gamepad-style controls make sense, include a virtual gamepad for touch devices. It should be enabled by default only on likely mobile/tablet touch devices, disabled by default on desktop, and controlled by a settings menu toggle.

Apply the shared [touch control ergonomics](../.agents/project-guidelines.md#touch-control-ergonomics) in the initial layout. Keep movement near lower left, the second stick/frequent actions within lower-right thumb reach, and less frequent actions slightly above where useful. Adapt for safe areas, device size, and simultaneous inputs; offer appropriate touch-specific alternatives for awkward combinations. Keep pause/settings reachable and account for thumb occlusion. Verify multi-touch and cancellation behavior and record any hardware verification limits.

## Settings Menu Defaults

Playable starters should include an in-game settings menu by default. Prefer a small gear icon button with an accessible label/title.

Include fullscreen and virtual gamepad controls by default when applicable. Fullscreen should degrade gracefully when the browser does not support it or restricts it.

## Preview Server

When asked to run, play, test, or preview the game, agents should serve `game/` locally and report the URL. They should reuse an existing valid preview server recorded in `.agents/runtime/preview-server.json` instead of opening a new port on each run.

If no valid server is running, start one rooted at `game/`, preferring Python or another non-Node static server when available. Record the root, URL, port, start time, and command in `.agents/runtime/preview-server.json`.

## PWA Defaults

Include a minimal PWA scaffold when it is useful and low-risk:

- `manifest.webmanifest` with the game name, display mode, theme colors, and icons if available.
- `sw.js` for basic offline caching only after there are stable assets to cache.
- A note in `wiki/architecture.md` explaining the current PWA status.

Do not overbuild service worker caching during the first pass if the game structure is still likely to change.

## Reinitialization Behavior

If the user runs `/init-game` again after initialization:

- Do not overwrite wiki pages or game files.
- Summarize existing pages and major game files.
- Ask what they want to change.
- Apply targeted edits only after the user names the desired change or confirms a proposed change.

