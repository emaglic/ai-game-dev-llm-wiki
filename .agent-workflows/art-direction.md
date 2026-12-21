# Art Direction Workflow

Use this provider-neutral workflow for `/art-direction` or requests to establish or update a game's visual style. The command is a plain-text trigger, not a requirement for a provider-specific skill. Cover visuals only: gameplay artwork, environments, effects, menus, HUD, typography, and icons. Sound effects and music are outside this workflow.

Art direction can start before gameplay exists, during prototyping, or later. Do not invoke initialization or replace an existing scaffold merely to establish a style. Follow shared wiki coordination and game write-lock rules during actual game work. Template maintenance does not execute this workflow or populate the wiki.

## Explore the intent

Read the game's relevant design, asset, architecture, and existing art direction notes when available. Inspect representative current visuals and user-supplied references. Preserve human source assets in root `assets/`.

Start with the user's description. Ask focused questions about consequential unknowns: mood, audience, perspective, 2D/3D treatment, references, priorities, things to avoid, and existing visuals to retain. Account for screen sizes, renderer capabilities, performance, asset budget, and gameplay readability. Do not require a long questionnaire.

Develop one direction initially; explore alternatives when requested. Simple prototype graphics remain valid when the user defers production art. Deferral does not approve a permanent style.

Prioritize cohesion and intentional detail over complexity. A minimalist direction can be complete and distinctive. Choose the amount of ornament, texture, and effects to support the user's goals, readability, and production budget.

## Show and refine a direction

When the user is ready, use available image-generation tools to create a coherent sample board or small image set. Show a representative gameplay scene, asset studies, a menu, and a HUD sharing the same direction. Adapt examples to the concept rather than inventing mandatory screens or characters. Demonstrate palette, shapes, materials, typography treatment, and hierarchy where useful.

These are concepts, not screenshots of implemented gameplay or production-ready sprite sheets. Reflect the intended camera and plausible runtime detail. Show interfaces at realistic reading sizes; generated lettering does not select an actual font or prove readability. Explain which parts require separate assets, code, fonts, animation, or renderer effects.

Explore complete screen compositions as well as assets: focal points, hierarchy, framing, background treatment, and breathing room. Include title/logo treatment and recurring visual motifs when relevant. Show one representative secondary screen, such as selection, inventory, shop, or progression, if the game calls for one; do not add features merely to fill the board. Illustrate meaningful feedback such as selection, damage, rewards, victory, or transitions. Describe intended motion or use key frames when still images cannot communicate it; they do not verify animation quality.

If image generation is unavailable, explain the limitation and provide a concrete visual brief and reusable prompts. Continue useful planning with supplied references where available. Do not claim unseen images were generated or approved. Do not silently install tools, incur service costs, or require a particular provider.

Ask what to retain, change, or remove, and iterate on relevant examples. Carry accepted choices forward, distinguish experiments from approved references, and resolve material questions without repeatedly asking settled ones.

## Approve and record

Once the direction is coherent and material questions are resolved, summarize it for explicit user approval. Agent confidence alone is not approval. A user can approve and request implementation in the same message; do not ask again when authorization is clear.

Maintain `wiki/art-direction.md` as the game's canonical guide. Label proposals as drafts and keep the current approved revision authoritative until its replacement is approved. Keep the guide concise and actionable:

- Status, revision/date, approved decisions, pending proposals, and open questions.
- Mood, defining principles, concrete examples of what fits, and things to avoid.
- Visual identity: title/logo treatment, recurring motifs, and distinctive choices connecting artwork and interfaces.
- Screen composition: focal hierarchy, framing, backgrounds, visual density, and breathing room across gameplay and relevant primary/secondary screens.
- Palette values and semantic roles such as danger, interaction, selection, and focus. Important distinctions must not rely on color alone.
- Shapes, proportions, silhouettes, outlines, textures/materials, lighting, perspective, animation, and visual-effect treatment as applicable.
- Menus and HUD: typography and actual fonts when known, panels, buttons, icons, spacing, borders, focus/selected/disabled states, and their relationship to gameplay artwork.
- Event feedback: relevant selection, damage, reward, victory, and transition treatments, including timing/motion principles and reduced-motion alternatives where applicable.
- Controlled variation: what stays consistent and what may vary across areas, modes, or asset families while preserving the game's identity. Do not require identical colors or compositions everywhere.
- Relevant production specifications: dimensions, pixel density, sprite-sheet layout, transparency, pivots, tiling, scaling/filtering, and rendering constraints. Mark unknowns rather than inventing precision.
- Approved reference links and reusable generation guidance, including constraints and references to carry into future prompts. Record provenance and licensing when known; do not invent it.
- Implementation status: what is applied, provisional, intentionally different, or deferred.

Store approved boards/reference images under `wiki/art-direction/` and link them from the guide. Experiments may use `temp/`, but copy approved references to durable storage before relying on them. Do not write generated material into human-owned root `assets/`. Runtime artwork goes under `game/assets/` when implementation is requested. Link the guide from an appropriate existing wiki overview/design page.

If this is the first work on an actual game, create only useful art direction notes and necessary coordination records; do not scaffold gameplay or unrelated wiki pages. Later initialization must preserve these notes. If art direction is deferred during initialization, a short note in the project brief/tasks suffices; do not create an empty guide.

## Apply when requested

Approval permits recording the direction; it does not alone request a game-wide overhaul. Implement when requested, proceeding without another approval step if authorization is already clear.

Inspect the current game and summarize the concrete scope. For a mid-development change, identify affected assets, menus, HUD, effects, fonts/icons, and renderer features. Clarify complete versus gradual adoption only if the request leaves material ambiguity. Preserve mechanics, controls, object IDs, authored levels, collisions, and human assets unless their modification is requested. Keep appearance and hitboxes independent where appropriate.

Use approved references and constraints in generation briefs and interface implementation. Establish reusable palette, typography, spacing, and component values in the existing styling/rendering system where useful. Keep fonts and icons consistent with the direction and ship dependencies locally under shared guidelines, recording provenance. Prepare runtime assets separately from concept boards; verify transparency, frames, dimensions, and integration.

Compare the rendered game with approved references across representative gameplay, menus, HUD, supported viewports, and applicable input states. Check readability, silhouettes, contrast, focus visibility, loading, and practical performance. State verification gaps. Update the guide's implementation status and asset notes to reflect actual results.

Within the requested scope, check completeness across title presentation, secondary screens, dialogs, icons, backgrounds, and event feedback as applicable. Identify leftover provisional or inconsistent elements and mark them as deferred or address them when authorized. Do not expand a focused request into an unrelated overhaul. Verify motion during play when possible; static screenshots alone cannot establish timing, transitions, or responsiveness.

## Maintain or change direction

Future assets and interfaces consult the approved guide automatically without restarting this workshop for routine additions. Raise specific conflicts or substantial new decisions and resolve them with the user rather than silently changing the style.

On later invocation, start from the guide and identify what is retained and what changes. Iterate only where needed. Preserve enough previous decision/reference history to explain intentional changes without collecting every rejected image. Track implementation separately so approval of a revised guide is not mistaken for a completed overhaul.
