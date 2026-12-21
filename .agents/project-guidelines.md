# Agent Project Guidelines

This repository is a reusable template for AI-assisted browser game development.

This is the canonical shared instruction file for agents. Provider-specific entry files such as `AGENTS.md`, `CLAUDE.md`, and `GEMINI.md` should point here instead of duplicating these rules.

Provider-neutral workflows live in `.agent-workflows/`. Treat workflow names such as `/init-game` as plain-text triggers outside providers that natively support them. Do not create provider-specific commands, skills, memory files, or workflow systems unless the user explicitly asks for that provider integration.

For migrating an existing game/wiki to an updated template, follow [`.agent-workflows/migrate-game.md`](../.agent-workflows/migrate-game.md), rather than initialization. Establish preparation with the developer, inspect compatibility and preserve the existing wiki. Codex provides the repo-scoped adapter at [`.codex/skills/migrate-game/SKILL.md`](../.codex/skills/migrate-game/SKILL.md).

For focused UI/UX review requests, follow [`.agent-workflows/ui-ux-review.md`](../.agent-workflows/ui-ux-review.md). Review exactly one explicitly chosen target, game or editor; ask which if it is unspecified. This workflow suggests usability and visual improvements without implementing them. In Codex, `/ui-ux-review` can use the repo-scoped skill at [`.codex/skills/ui-ux-review/SKILL.md`](../.codex/skills/ui-ux-review/SKILL.md).

After meaningful feature work, refactors, visual/input changes, game scaffold changes, dependency changes, or before the human developer commits, recommend `/self-review`. Before running it, ask the human developer whether they want the review, briefly explain what it checks, and briefly explain why it is being recommended at that moment. Do not run it automatically unless the user has asked for it or agreed to it.

Agents should treat root-level directories as having distinct ownership:

- `assets/` is the human developer's source asset inbox. Read from it, but do not mutate it.
- `game/` is where agents create and maintain the runnable browser game.
- `editor/` contains reusable template editors. `editor/2D/fixture/` is verification data, not an initialized game. Reserve `editor/3D/` for a future editor.
- `wiki/` is durable project memory for design, architecture, plans, decisions, and useful implementation context.
- `temp/` is ephemeral. Copy any durable insight from temp files into `wiki/` before relying on it long-term.

Prefer browser-native ES modules for the initial project so NodeJS is not required. Use NodeJS-based tooling only when the user asks for it or the game has outgrown the no-build setup.

Before making game changes, inspect the relevant wiki pages. After making durable design or architecture decisions, update the wiki.

Template maintenance, including shared editor work, does not initialize a game. For template-only work, do not read or populate the wiki, create game session activity logs, or invoke initialization. Keep reusable documentation beside the editor or in shared workflows.

## Asset Effort And Gameplay Confidence

For each new feature, use judgment to match artwork/audio effort to the likelihood of asset rework, the cost of generation/integration, and the feedback needed to evaluate gameplay. Consider time, tokens, and service costs without making a mandatory prototype phase. Follow explicit user preferences and existing implementation authorization. Briefly explain consequential choices; routine decisions do not need repeated approval.

If a mechanic may be scrapped or changed in ways that alter its visual/audio requirements, prefer a small playable experiment with simple visuals, existing assets, and minimal or no new audio before producing an elaborate asset set. Include representative animation, effects, or sounds when their timing, readability, or impact is needed to assess the mechanic fairly. A hybrid approach can use finished reusable assets alongside temporary feature-specific ones.

Gameplay tuning alone is not a reason to defer finished assets. Assess whether the expected changes actually affect asset requirements: jump speed, height, or distance may need extensive adjustment while the player sprite and animations remain usable. When assets are likely to survive iteration, creating polished artwork/audio immediately can be efficient even while mechanics are unsettled. Reassess if tuning changes pose, timing, silhouette, or cue requirements rather than assuming assets can never be affected.

Keep provisional assets identifiable and compatible with approved art/sound direction where practical; placeholders do not redefine either direction. Once a feature is validated, reassess deferred presentation work and complete it when within the requested scope, or record it as pending. Do not silently expand a prototype request into a full production pass or postpone presentation indefinitely merely because some gameplay tuning remains.

## Game Art Direction

Follow [the art direction workflow](../.agent-workflows/art-direction.md) for `/art-direction` or requests to establish or revise a game's visual style. It covers visuals only, works before or during development, and develops one direction unless alternatives are requested. During initialization, offer it after learning the concept; allow deferral and explain how to start later.

Codex provides the [repo-scoped art-direction skill](../.codex/skills/art-direction/SKILL.md), invoked as `$art-direction`, as a thin adapter to that shared workflow.

For game visual work, consult `wiki/art-direction.md` and approved references when present. Carry that direction into new sprites, 3D models, materials, textures, environments, animations, effects, menus, HUD, typography, and icons, including relevant constraints in generation briefs. Select 2D, 3D, or hybrid production requirements based on the game; verify actual modeling/rigging/export capabilities before promising assets. Concept images do not constitute usable models. Preserve readability, accessible states, and supported inputs. The game's style does not impose a style on the shared editor.

Distinguish draft exploration, user-approved direction, and implemented visuals. Approval alone does not request a game-wide overhaul; implement when requested, respecting authorization already given. Keep implementation status current. If direction is deferred, use provisional visuals without treating them as final or repeatedly interrupting prototyping. Do not silently replace an approved style for a new feature.

Aim for a complete visual identity: relevant title treatment, recurring motifs, screen composition, secondary screens, and meaningful event feedback should share the direction. Allow deliberate variation between areas or modes while preserving defining rules. Cohesion and intentional detail matter more than complexity; minimalist styles are equally valid. Within the requested implementation scope, identify remaining provisional elements and record deferred work rather than claiming a complete visual pass.

## Game Sound Direction

Follow [the sound direction workflow](../.agent-workflows/sound-direction.md) for `/sound-direction` or requests to establish or revise effects/music. Offer it during initialization with an easy deferral path and explain how to return later. Consult `wiki/sound-direction.md` when present, keeping approved direction, cue mappings, and implementation status current.

Support authorized batch creation/integration without per-file approval, as well as individual audition/approval before use when requested. Approval of direction alone does not request implementation; respect combined approval and implementation requests. Check actual generation capabilities and commercial-use rights, explain limitations, and default ongoing music to verified seamless loops. Keep music/effects independently adjustable, preserve important non-audio feedback, and refine individual cues without reopening settled decisions. Template maintenance does not generate audio or initialize the wiki.

## Optional Desktop Packaging

Follow [the packaging workflow](../.agent-workflows/package-game.md) for `/package-game` or requests for Electron desktop exports. Codex provides the [package-game skill](../.codex/skills/package-game/SKILL.md) as `$package-game`. Keep browser development under `game/` independent of Node/npm and packaging; do not initialize packaging by default.

Check current tool/version and target-platform prerequisites before dependent setup or builds. Explain missing requirements with official installation links rather than silently installing system software. Keep wrapper/configuration in `desktop/` and generated exports in `executables/<os>/<architecture>/app/` or `installers/`, retaining only the export placeholder in Git. Generate repeatable commands and a Windows convenience launcher when setting up an actual game's packaging. Preserve runtime sources, existing exports for other targets, and browser compatibility. Report cross-platform limitations and distinguish built, tested, signed, and published artifacts.

## Shared 2D Editor Contract

During initialization, determine whether the game is 2D, 3D, or undecided. For 2D games for which the shared level editor is appropriate, read [the editor contract](../editor/2D/FORMAT.md) and [usage guide](../editor/2D/README.md). Build around its versioned manifest, global settings, element catalog, and level documents. Resolve paths relative to the manifest, allowing the game and editor to live in different directories.

The runtime must load the same JSON the editor edits; do not maintain a separate hardcoded world. Level format v2 stores tile x/y and width/height as whole world pixels, including off-grid and out-of-bounds positions. Grid X/Y and Snap are editor placement aids; never multiply v2 tile coordinates by the grid or assume tile dimensions equal grid spacing. Objects and declared positions use world pixels. Match runtime units, camera center/zoom, reference viewport, layer order and other semantics to the documented contract. Keep gameplay behavior in the runtime. Camera viewport handles edit the existing camera center/zoom and preserve the reference viewport aspect ratio; runtimes must honor saved zoom and declared defaults, rather than assuming a fixed camera rectangle. Layer renaming changes display names only: identify layers by stable IDs/kind, never user-editable names. Grid appearance/linking and workspace panels are local editor preferences and need no game integration.

For applicable 2D games using this editor, strongly prefer meaningful, clearly named layers organized by purpose and stacking order so human developers can inspect, edit and debug content. Separate players from enemies, backgrounds where their stacking differs, solid walls/collision/boundaries, background tiles, solid terrain, foreground decoration, and invisible triggers or other gameplay regions where useful. These are practical examples, not a mandatory layer list. Avoid collecting unrelated or overlapping content on one layer when it makes editing difficult; add layers only when they serve an editing or rendering purpose.

Honor layer order for the actual game, including live players/entities spawned from authored objects: render layers in array order (back-to-front), and render each entity at its owning object layer's position, not in a final pass above all tiles. The panel's topmost layer is frontmost. Verify a foreground tile layer above the player's layer visibly occludes the player; moving it below should put it behind the player. Rendering order is independent of collision behavior.

Background layers are a separate non-colliding type requiring level v3; existing pixel v2 levels remain supported. Implement the exact Background transform, inverse picking, scale/flip/repeat/clipping and anchored-resize rules in editor/2D/FORMAT.md. Background/foreground is determined only by array order, including occlusion of the live player. Parallax uses camera viewport top-left, not editor navigation. Keep game catalog v1 unchanged; Background image/color records are built-in authoring types. Before enabling Background layers in an existing game, upgrade its runtime for v3 and verify the same camera composition in editor and game. The explicit migration tool supports --target-version 3 with backups and adds no background content automatically.

Tile layers expose a `Solid` checkbox backed by optional boolean `solid`. Skip movement-blocking tile collisions when `layer.solid === false`; true or missing retains normal per-tile collision rules, including existing non-solid scenery types. Do not treat every tile as collidable merely because its layer is solid. Object behavior remains game-defined. Honor this in collision generation/queries and refresh collision caches when levels reload. Verify saved Solid changes in the actual game; editor visuals alone cannot establish correctness. See the migration workflow for adapting older collision implementations.

Level `width` and `height` are configurable by the human developer through the editor's Level settings. Use the loaded level dimensions for world boundaries, camera limits and any gameplay systems that depend on room size; do not hardcode the initial dimensions. Resizing changes the boundary without scaling or deleting authored content, so handle out-of-bounds content explicitly and preserve it when editing. Verify a saved dimension change is reflected correctly by the game's runtime.

Anchored level resizing translates authored content across every layer, including locked layers, to keep the chosen edge/center fixed. The camera and position properties explicitly marked `space: "world"` move with it. Mark absolute per-level/object positions as world space; use `space: "local"` for offsets, directions and vectors. Unmarked position properties remain unchanged to preserve existing catalogs. Declare unusual coordinate fields explicitly and adapt the resize operation if needed. Verify translated pixel data in the runtime; object IDs and references stay stable.

For existing v1 cell-based levels, use the explicit migration documented in editor/2D/FORMAT.md, retain backups, and update the runtime before loading converted data. Manifest/settings/catalog remain version 1; levels are version 2. Allow partial tiles and overlap at different pixel origins; array order determines drawing order. Declare integer tile placement sizes in the catalog or use the level tileSize defaults. Use a spatial index when game collision/query scale warrants it; storage in pixels does not require abandoning efficient spatial lookups.

When adding an element or level/global setting, declare editable properties in the catalog/settings: types, labels, defaults, constraints, help and appropriate controls. Prefer numbers/sliders, checkboxes, enums, colors, asset selectors, positions and object pickers over unstructured text. Add declarative overlays or documented custom controls/visualizations when useful. Preserve unknown extension fields and reject unsupported structural versions instead of converting them silently.

Give placed objects stable IDs. Validate references to objects and levels, including target types and cross-level destinations. Check that saved/exported levels reload in the editor and are consumed correctly by the game's runtime.

Provide representative artwork in catalog `visual` definitions for visible objects and tiles. Recommend a clear sprite-sheet frame and placement size, using actual runtime assets and source pixel coordinates. Set art bounds/fit explicitly when artwork and collision dimensions differ. Palette thumbnails and placed elements should resemble their runtime appearance. For gameplay-invisible collision regions, triggers, boundaries, spawn areas and similar objects, provide clear editor-only representations at their actual location, extent and shape, using translucent fills and clear borders with distinct, stable type colors where practical. Preserve intentional custom visuals. Use `visual.editorOnly` and declare `collision` geometry matching the actual runtime interaction area (rectangle, ellipse, or normalized polygon). Object dimensions and collision points must agree with runtime hitboxes; do not substitute a decorative icon for the true interaction bounds. Keep dynamically derived collision sizes in sync with edited properties, extending the shared geometry contract when needed. Verify appearance, frame bounds and collisions in both editor and runtime.

Use existing editor capabilities first. Agents may adapt and upgrade the shared editor for a game's needs. Before significant changes (schema versions, major editing tools, custom control systems, or saving behavior), notify the human developer of the intended change and compatibility impact. This is a notification requirement, not an approval requirement. Routine fixes and minor additions can proceed normally. Update editor documentation and meaningful compatibility tests when extending it.

Before maintaining the shared editor, including game-specific extensions in a cloned template, read [its maintenance guide](../editor/2D/MAINTAINING.md) for UI conventions, file responsibilities, interaction invariants, validators and verification. Follow its [Editor UI conventions](../editor/2D/MAINTAINING.md#editor-ui-conventions) by default. Explicit human developer instructions may override design conventions for the task/project; do not infer an approval requirement for intentional exceptions.

When using a root asset in the game, copy it into `game/assets/` or an appropriate subdirectory under `game/`; link runtime code only to the copied asset.

Use a modular file structure under `game/` and avoid placing all gameplay logic into one large file.

Keep `game/` organized with subdirectories such as `src/` or `js/` for first-party JavaScript, `styles/` or `css/` for styles, `assets/` for runtime assets, `data/` for JSON/data files, and `vendor/` or `lib/` for third-party browser libraries. The exact names can fit the game, but avoid scattering loose files in `game/` beyond entrypoint/runtime files such as `index.html`, `manifest.webmanifest`, and `sw.js`.

### Runtime Libraries And Reuse

During initial architecture selection and before building substantial new low-level systems, explicitly evaluate established libraries/frameworks against writing custom code. Favor a suitable maintained solution when it reduces bespoke rendering, collision/physics, input, animation, or loading infrastructure and makes behavior easier to verify. Compare fit, integration complexity, download/runtime cost, licensing, and toolchain requirements. Small custom solutions remain appropriate when simpler; do not add overlapping engines or dependencies without a concrete benefit. Browser-native/no-build does not mean library-free.

Choose well-established, actively maintained and supported projects and supported, non-deprecated releases. Verify current status using official documentation, repositories, release history, and package metadata rather than memory or popularity alone. Check compatibility with the intended browsers, renderer, editor contract, and other selected dependencies. Explain the choice briefly and record the rationale in the initialized game's architecture notes. Do not replace existing working libraries or upgrade them merely to make them newer.

Acquire exact versions from trusted upstream sources: the official npm package linked by the project's documentation, official release artifacts, or the maintainer's repository. Verify package identity and provenance; npm availability alone does not establish trust. Preserve licenses/notices, record version and source URL, and use lockfiles/integrity metadata when package tooling applies. Do not download arbitrary repackaged copies or depend on unversioned latest URLs.

Prefer free and open-source libraries with permissive licenses compatible with commercial game distribution, including closed-source games, without mandatory royalties or paid commercial licenses. Treat commercial distribution as a default selection requirement even if the developer has not yet decided to sell the game. Verify the actual license for the selected version and relevant transitive dependencies, bundled code, fonts, assets, and examples; a package's popularity, price, or top-level license label is not enough. Check compatibility with the intended distribution method, including browser delivery and optional packaged applications.

Record applicable obligations such as attribution, license/notice inclusion, modification notices, or source-distribution requirements, and fulfill them in shipped outputs. Do not equate open source with absence of obligations or assume copyleft automatically forbids sales. Prefer a suitable permissive alternative when obligations would conflict with the project's distribution/source model. If licensing is missing, ambiguous, incompatible, or requires consequential obligations or payment, explain the issue and alternatives before adoption; do not introduce that dependency without an informed developer decision. Do not promise legal certainty when terms remain unresolved.

Download and ship runtime libraries locally under `game/vendor/` or `game/lib/`, or include them in locally built output when a build pipeline is chosen. Include necessary transitive modules, workers, WASM, fonts, and other runtime resources; local entry scripts must not silently fetch their dependencies from CDNs. Remote runtime dependencies require an explicit user choice. Verify startup and representative gameplay without external library hosts available. Prefer browser-ready distributions when suitable; explain any required Node/npm/build-tool prerequisites and their tradeoffs before introducing them. Record library versions, provenance, licenses, and repeatable acquisition/build instructions in the initialized game's wiki.

Libraries do not replace editor/runtime integration checks. Define the mapping for authored layer order, live entity ownership, collision shapes, solid flags, and world units. Before expanding content, verify a small playable scene with relevant wall/corner collisions, movement speeds, and foreground/background occlusion, including saved editor changes. Keep rendering order independent of collisions. Provide focused collision/layer debug views when useful, and document verification limits rather than assuming engine defaults prove correctness.

Include a fullscreen option in playable game builds unless the user asks otherwise.

Playable games should include an in-game settings menu by default. The settings entry point should be visible but unobtrusive, preferably a gear icon button with an accessible label/title. By default, include fullscreen and virtual gamepad controls in this menu when those features apply.

## Concise Player-Facing Communication

Apply this guidance across gameplay, HUD, menus, lobbies, and overlays from the initial implementation. Keep the gameplay surface clean: prefer recognizable symbols, visual states, numbers, short labels, and concise input prompts over full-sentence explanations where they communicate enough. Evaluate each case for the intended audience and familiarity; neither extra prose nor icon-only presentation is universally better. Honor explicit developer choices.

Before adding explanatory text, ask what necessary information it contributes beyond existing visuals, labels, and prompts. Do not repeat an action prompt in a separate instruction or continuously explain familiar HUD elements. A minimap usually communicates its purpose through its presentation; a join prompt can already communicate both action and input. Avoid persistent instructional paragraphs that obscure or distract from play.

Put longer explanations, control references, and legends in an easy-to-find How to Play section of the pause or settings menu, reachable through supported input methods. Explain unfamiliar interactions with brief contextual/onboarding help when necessary, keeping detailed guidance available for later reference. Retain essential immediate objectives, warnings, consequences, and narrative text where the game needs them; do not hide time-critical information in help merely to reduce text. Preserve accessible names and necessary instructions, and do not depend on ambiguous symbols or mouse-hover-only help. Keep examples as decision aids rather than mandatory removals for every game.

## Console-Style Menus And Icons

By default, each fresh game launch reaches a dedicated title screen after any necessary loading or platform initialization. Present the game's title/identity and clear Start/Play and Options/Settings entries, usable with supported inputs. Do not launch directly into gameplay, a pause menu, or settings unless the developer explicitly requests a different flow. A user gesture to enable browser audio can be part of this screen without adding a mandatory extra splash screen.

Keep title navigation separate from settings content: Options opens a distinct settings view/submenu, and Back returns to the title with sensible focus. Shared components and the same settings view may be reused from the in-game pause menu, but do not combine the title screen and a long settings form into one catch-all screen. Start leads to the appropriate next step, such as a local multiplayer lobby, save/character selection, or gameplay; it does not require skipping necessary setup. Opening settings before starting must not begin a live match or leave gameplay running underneath unintentionally. In-game settings return to their invoking context without discarding the current session. Preserve settings choices when starting play.

Design game UI to feel like a console game. Keep menus within the available viewport; prefer tabs, pages, categories, and submenus over long scrolling lists. Preserve readability and access on small screens and with larger text rather than shrinking controls to force a fit. Where scrolling is necessary, keep it contained and navigable with the supported inputs.

These are starting defaults that explicit developer decisions can override. Design every game menu around gamepad navigation first when gamepad support applies, while also supporting keyboard, mouse, and touch. Retain the documented exceptions for games poorly suited to gamepads. Use established console interaction patterns with clear hierarchy and input prompts appropriate to the active input method.

Group related options into tabs where useful, with pages/categories/submenus for additional depth. Aim for one viewport-contained menu shell with headings, tabs, and back navigation available while only necessary content sections scroll. Avoid a single long page of menu options. Adapt organization at smaller sizes and larger text sizes rather than clipping content or shrinking controls excessively.

Directional navigation moves focus between options and automatically scrolls the relevant content section enough to keep the focused control and its label visible. Never require focusing or manipulating a scrollbar to reach menu options. Support mouse-wheel and touch scrolling too. Keep focus and scrolling coordinated when switching input methods, and avoid page scrolling or unrelated panel jumps.

Prefer stylized toggle switches for booleans and stylized range sliders for bounded numeric settings, matching the approved art direction when available. Use discrete selectors for named choices or precise steps when more appropriate. Keep labels, values/units, and on/off states clear, with accessible semantics and distinct focus, selected, and disabled states. Make the controls usable with every supported input, not merely visually styled.

Use predictable navigation: for a vertical settings list, up/down moves between rows and left/right adjusts a focused slider or selector; confirm toggles a focused boolean. Give tab switching a separate, clearly indicated mapping, such as shoulder buttons, without conflicting with value adjustment. Adapt mappings to the menu layout, provide keyboard/pointer/touch equivalents, and keep confirm/back consistent. Restore sensible focus on return from tabs, submenus, and dialogs, and prevent input from leaking through an open dialog to underlying menus or gameplay.

Verify representative complete menu flows, including offscreen options scrolling into view, tab changes, toggles, sliders, back navigation, focus restoration, and switching supported input methods. Check small viewports and larger text without requiring scrollbar selection. State any controller or touch hardware verification limits.

For games that support gamepads, make the entire experience usable with only a controller: main menus, settings, dialogs, pause screens, lobbies, gameplay, and results/retry flows. Provide visible focus, predictable navigation, consistent confirm/back actions, and a way to reach every applicable control without mouse hover, pointer clicks, or keyboard input. Restore sensible focus when opening/closing menus or switching tabs. Verify complete controller-only flows, not just movement during gameplay.

Include a suitable icon library by default, such as Google's Material Icons, so menus and HUD controls can use consistent icons. Download and ship the required icons/fonts/styles locally under `game/`, including their license; avoid third-party CDN dependencies or stylesheets that fetch remote fonts. Use an appropriate subset when practical. Record version, source, and license/provenance in the initialized game's wiki.

Choose icon-only, text-only, or icon-plus-text controls using UI/UX judgment and the human developer's direction. Use recognizable icons, give icon-only controls accessible names, and make their meaning discoverable with supported inputs rather than relying only on mouse-hover tooltips.

## Asset Loading And Lifetime

Plan asset loading and preloading from the start. Consider download size, decoding/upload time, memory, and transitions; preload assets needed for the initial screen and imminent gameplay rather than automatically loading the entire game up front.

When useful, show a brief loading screen or transition while preparing the next stage's assets. Show honest progress or an activity indicator, handle failures with useful feedback and recovery, and begin play only once required assets are ready. Release assets from previous stages when no longer needed, retaining shared or soon-needed resources and respecting engine/library ownership so active assets are not disposed accidentally.

Choose the strategy for the game's scale: small games may need only a simple initial load and no separate loading screen. Avoid artificial delays. Verify stage transitions, restarts, and load failures as applicable, and watch for repeated asset loads or growing memory usage.

## Responsive Game Viewport

The game should be the primary page experience and should use as much of the browser viewport as is feasible. Avoid presenting the game as a small fixed-size canvas or panel centered on an otherwise empty page unless the user explicitly asks for that style.

Plan gameplay, menus, HUD, and input around multiple screen sizes, including desktop, tablet, and mobile. Fullscreen mode should use the full available screen.

Use responsive layout, resize handling, canvas scaling, CSS viewport units, safe-area insets, and input adaptation as appropriate for the game. The gameplay surface and menus must remain visible, reachable, and usable within the available viewport.

Use 16:9 as the default target aspect ratio when a fixed gameplay aspect is useful, but treat it as a default rather than a hard rule. If the game is naturally portrait, square, ultrawide, or otherwise format-specific, propose a better aspect ratio such as 9:16 and let the human developer guide the choice.

Do not squash, stretch, or crop gameplay to fill the screen. On screens that do not match the target aspect ratio, scale the game as large as possible while preserving aspect ratio, using letterboxing or pillarboxing when needed.

## Iframe Compatibility

When practical, make games friendly to iframe embedding for sites such as itch.io or a human developer's website. This is a secondary compatibility goal and must not compromise the primary goal of making the standalone game feel like a polished, native-ish full-viewport app.

Prefer sizing the game from its own root container when reasonable so it adapts inside an iframe as well as in the top-level browser window. Do not depend on parent-page scripts or cross-origin parent access.

Handle iframe limitations gracefully. Fullscreen may require iframe permissions or may be blocked by the browser. Menus, HUD, touch controls, and gameplay should remain reachable within the iframe bounds when embedded at practical sizes.

## Input And Gamepad Support

Include gamepad support by default for most games, using the browser Gamepad API and an Xbox-style controller layout as the baseline.

Choose mappings that fit the genre, but use these defaults as a starting point:

- Left stick or D-pad: movement, cursor movement, or menu navigation.
- A: confirm, jump, interact, or primary action.
- B: cancel, back, dodge, or secondary action.
- X and Y: additional actions when useful.
- Shoulder buttons and triggers: modifiers, aim, dash, inventory, weapon swap, or other genre-specific actions.
- Start/Menu: pause or open the in-game menu.

Gamepad support should usually be additive alongside keyboard, mouse, pointer, and touch controls as appropriate. Do not assume a gamepad is connected; handle connection, disconnection, and absent gamepads gracefully.

If the game concept is genuinely a poor fit for gamepads, such as a typing or drawing game, gamepad support may be skipped in favor of keyboard/mouse or direct touch as appropriate. Follow the human developer's direction and ask only when suitability is unclear. Being menu-heavy or touch-first alone does not make a game unsuitable for gamepads.

Document the control scheme in the wiki and expose it in the game's controls/settings UI when useful.

When gamepad-style controls make sense, include a virtual gamepad for touch devices by default. It should be enabled by default only on likely mobile/tablet touch devices, and disabled by default on desktop. Provide a settings menu toggle so the user can show or hide it.

Follow the [touch control ergonomics](#touch-control-ergonomics) guidance from the first implementation so the default layout is usable without repeated developer corrections.

### Touch Control Ergonomics

Design for a player holding the device near its lower left and lower right edges. Strongly prefer an Xbox-style gamepad arrangement adapted to thumb reach: movement near the lower-left edge, a second virtual stick near the lower-right edge when needed, and frequent actions such as jump or attack within comfortable lower-right thumb reach. Less frequent actions such as weapon switching can sit slightly above or around the primary controls. Respect safe-area insets, system gesture zones, and comfortable edge margins rather than placing targets against the physical edge.

Use a D-pad, fewer buttons, or a different arrangement when the game benefits. A familiar diamond of action buttons is useful when the action count warrants it; touch controls need not reproduce a fixed controller button count or exact placement. Adapt target sizes, separation, stick travel, and placement to the device size and orientation. Keep pause/settings reachable and important gameplay/HUD information visible, accounting for the player's thumbs as well as the controls themselves.

Plan required simultaneous actions explicitly. Physical shoulder buttons/triggers can be operated while a thumb stays on a stick; a screen has no direct ergonomic equivalent. Do not assume a player can comfortably aim with the right stick and press a separate right-side action button at the same time. Recognize this limitation and choose practical compromises case by case rather than requiring awkward reaches or extra fingers by default.

Consider and offer touch-specific alternatives when they solve a concrete interaction problem: automatic acceleration, a tap-to-toggle accelerator instead of hold-to-accelerate, automatic firing, or contextual actions, for example. Explain effects on control, challenge, and player intent. These are options, not universal defaults; agree on consequential gameplay changes with the developer unless already authorized. Preserve other input schemes unless changes are requested. Make toggle/automatic states clear and provide an easy way to stop or override them; define sensible pause, restart, and input-loss behavior. Document chosen touch-specific behavior in the initialized game's control notes and explain it in the game's controls/settings UI where useful.

Verify representative simultaneous inputs, such as moving while jumping or steering while accelerating, with independent touch/pointer tracking. Handle release and cancellation without stuck actions and prevent browser scrolling/zoom gestures from interfering on the gameplay control surface while preserving ordinary menu interaction. Check reach, spacing, thumb occlusion, and orientation/resize behavior at realistic supported phone/tablet dimensions. Use actual touch hardware when available; state when verification was limited to emulation or desktop inspection, which cannot establish physical comfort.

If the game is a poor fit for physical gamepad support, virtual gamepad controls may also be skipped in favor of suitable direct touch or other input. Ask the human developer only when the appropriate approach is unclear.

Fullscreen should be available from the settings menu where the browser supports it. Handle unsupported or restricted fullscreen behavior gracefully, especially on mobile browsers.

## Local Multiplayer And Controller Ownership

For multiple players on the same device, support multiple physical gamepads when gamepad controls fit the game, so each player can use their own controller. Track controller-to-player assignments explicitly rather than sending every controller to Player 1. Handle joining, leaving, disconnection, and reconnection gracefully; preserve other players' assignments and choices and make reassignment understandable.

Assign a Player 1 to navigate main/shared menus and shared options, including starting the match. Each player controls their own choices, such as character, team, and ready status, using their assigned gamepad. Player 1 controls both their own choices and the shared menu options. Keep player-specific focus and input separate so one player's navigation does not change another player's selection. Make ownership and focus clear and avoid a single press activating both a personal choice and a shared action. Provide a clear recovery or reassignment flow if Player 1 leaves or disconnects.

Use a lobby as the usual starting point for local multiplayer games. Let players join/leave and complete the choices the game requires, such as character, team, loadout, or ready status, before starting. Display player slots, controller assignments, selections, and readiness clearly; keep shared controls with Player 1 while allowing independent player choices. A lobby is a recommendation, not a requirement for games that work better with immediate play or another joining flow.

Verify with multiple controllers where available: independent joining and selections, Player 1's access to both personal and shared controls, match start, and leave/disconnect/reconnect recovery. State any hardware verification limitations.

## Local Preview Server

When the user asks to run, play, test, or preview the game, serve the `game/` directory with a local static server and tell the user the URL.

After meaningful game changes, an agent may also start or reuse the preview server so the user can test immediately. Do not start a new server if a suitable one is already running.

Use `.agents/runtime/preview-server.json` for local preview server state. This file is runtime metadata and should not be committed.

Before starting a server:

- Check whether `.agents/runtime/preview-server.json` exists.
- If it exists, verify that the recorded URL still responds and that it points at this repo's `game/` directory.
- If the existing server is valid, reuse it and report the URL.
- If no valid server is running, start one rooted at `game/`.

Prefer non-Node options first because this template does not assume NodeJS is installed. Python's built-in static server is a good first choice when available. If the preferred port is busy, choose another available localhost port and record it.

The runtime record should include at least:

```json
{
  "root": "game",
  "url": "http://localhost:8000/",
  "port": 8000,
  "started_at": "YYYY-MM-DDTHH:MM:SS-07:00",
  "command": "python -m http.server 8000 -d game"
}
```

Provide the user a clickable localhost URL. Only launch the default browser when the user asks for it or grants permission.

## Concurrency

This template supports multiple agent sessions working in the same repository. Use optimistic coordination for wiki and documentation work, and an exclusive lock for game-code writes.

### Activity Logs

Each agent session should keep its own activity log in `wiki/activity/`, named with a timestamp and short session label when practical, such as `2026-10-12-1330-init-game.md`.

The activity log should record:

- Session start time.
- Current task.
- Files read.
- Files planned for edit.
- Files changed.
- Short handoff notes when the session finishes or pauses.

Before starting substantial work, check recent files in `wiki/activity/` to understand active or recent edits.

### Optimistic File Checks

When editing `wiki/`, `.agents/`, README files, or other documentation, record the file's last modified timestamp when you read it. Before writing, check whether the OS last modified timestamp changed since that read. If it changed, reread the file and fold your changes into the latest version instead of overwriting from stale context.

Use the same reread-before-write habit for game files too, even when holding the game write lock.

### Saved Editor Changes During Active Work

The human developer may save level, settings or catalog edits while an agent is working. These edits are project files on disk; unsaved browser edits are not visible to the agent. Check for relevant saved changes at sensible task checkpoints, not through continuous polling or background monitoring:

- At task start, inspect current project data and the working-tree state.
- Before writing related data or runtime code, check whether the manifest, referenced levels, settings or catalog changed since you last read them.
- Between meaningful stages of longer tasks, and before testing or finishing, recheck data that can affect the implementation or verification.

Use Git diffs where available, supplemented by file timestamps or content comparisons against the state observed at task start/last read. Git alone may not expose changes to ignored or untracked project files; follow the actual manifest paths. If a file changed, reread it and incorporate the latest authored data before proceeding. Avoid repeatedly reporting unchanged or unrelated files.

Preserve human edits to content, positions, dimensions, properties, references and layers, including deletions. Do not restore an earlier snapshot merely because it matches your assumptions, and do not attribute every working-tree change to the developer when another agent or your own work may explain it. Reassess affected runtime dependencies and tests. Resolve straightforward integration changes within the task's scope; ask when competing edits or a gameplay decision cannot be reconciled safely. These checks supplement the game write lock and reread-before-write rules; they do not bypass them or authorize overwriting concurrent edits.

Editor revision checks protect against stale editor saves, but do not replace agent-side checks before writing files. This guidance applies during active work; it promises no notifications or checks while the agent is idle.

### Game Write Lock

Before editing anything under `game/`, acquire `.agents/locks/game-write.lock` using an atomic create operation that fails if the file already exists. Do not overwrite an existing lock.

The lock should contain at least:

```json
{
  "session_id": "codex-YYYYMMDD-HHMM-short-label",
  "created_at": "YYYY-MM-DDTHH:MM:SS-07:00",
  "task": "Short description of the work",
  "files": ["game/src/main.js"]
}
```

While a game write lock exists, other agents may inspect files and update non-game documentation, but they must not edit `game/`.

If the lock exists, read it and check its age. Treat locks younger than 2 hours as active unless the user says otherwise. If the lock is older than 2 hours or appears abandoned, do not clear, replace, ignore, or bypass it automatically. Report the lock details to the user and ask for permission before clearing or overriding it.

Release the lock after completing or pausing game-code edits. If a session ends prematurely and leaves a stale lock behind, the next agent should follow the stale-lock permission rule above.
