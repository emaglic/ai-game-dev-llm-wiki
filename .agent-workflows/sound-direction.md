# Sound Direction Workflow

Use this provider-neutral workflow for `/sound-direction` or requests to establish or revise the game's sound effects and music. It can happen before gameplay exists, during prototyping, or later. Effects and music can be developed together or independently. Do not initialize a game or replace an existing scaffold merely to establish audio direction. Follow shared coordination and game write-lock rules for actual game work; template maintenance does not populate the wiki or generate audio.

## Establish intent and capabilities

Apply [asset effort and gameplay confidence](../.agents/project-guidelines.md#asset-effort-and-gameplay-confidence) to audio production. Use existing or minimal audio for experiments likely to change cue requirements, but include representative sound when needed to evaluate timing or feel. Stable, reusable effects/music may be produced early even while gameplay values are being tuned. Mix temporary and finished cues where efficient, respecting the requested batch/individual-review mode and tracking deferred production work.

Read existing game design, architecture, asset, and sound direction notes when available. Understand the core actions, screens, important feedback, desired mood, sonic texture, instrumentation, intensity, and things to avoid. Consider the visual direction without assuming it dictates the music genre. Preserve human source assets. Ask focused questions about material unknowns, not a mandatory long questionnaire.

Check what audio generation, editing, and playback tools are actually available, distinguishing sound-effect capabilities from music capabilities. Explain missing capabilities and offer briefs/prompts, supplied audio, compatible licensed sources, or appropriate procedural effects as alternatives. Do not claim to generate or listen to audio without the required tools. Do not install services, incur unapproved costs, or require a particular provider. Describe any practical generation limits before committing to a batch.

Develop one direction initially unless alternatives are requested. Preview a small representative set, such as a UI sound, a gameplay effect, ambience, and a short music sketch, as relevant. Iterate using feedback. Avoid generating an entire soundtrack merely to explore the direction. When the user approves a verbal brief and requests population without previews, honor that authorization rather than forcing sample approval.

## Approve scope and choose a working mode

Distinguish the proposed direction, approved direction, and implemented audio. Agent confidence is not user approval. Approval of a direction alone permits recording it, not an unrequested game-wide implementation. Users may approve and request implementation together.

Support both modes, using the user's stated preference:

- **Batch creation and integration:** after the user requests population of an agreed scope, inventory the relevant game events/screens, generate or acquire a cohesive set, map assets to appropriate triggers and music contexts, and integrate without approval for every individual file. Use reasonable variations and transitions where useful. State remaining gaps and practical tool limits; do not add unrelated systems or generate arbitrary volume of assets.
- **Individual review:** generate the requested cue or track, let the user audition and approve/reject/request regeneration, and integrate only after approval or an existing explicit instruction to do so. Leave the current asset active while replacements are pending. Respect requests to review a whole batch before integration too.

If the mode is ambiguous and matters, ask one concise question. Switching modes later is supported. Users can refine a single cue without reopening the whole sound direction, and can request changes to music while retaining effects or vice versa.

## Durable direction and cue inventory

Maintain `wiki/sound-direction.md` as the canonical game guide, linking it from a relevant existing design/overview page. Record:

- Status/revision, approved mood and sound principles, proposed changes, references, and unresolved questions.
- Effects, UI, ambience, and music treatment: timbres/instruments, rhythm/tempo where useful, intensity, variation, and what to avoid.
- Cue inventory linking stable event/context names to assets, intended triggers, music transitions, priorities, cooldowns/variation, and implementation or review status. Map important gameplay feedback without adding sound to every event indiscriminately.
- Music loop specifications, relative loudness/mix priorities, separate music/effects controls, and relevant format/channel/sample-rate and loading constraints.
- Reusable generation briefs and approved references; asset source/tool/model/version and prompts when available, license evidence, commercial-use/distribution rights, attribution, and known restrictions.

Keep draft/reference audio separate from runtime assets. Experiments may live in `temp/`; retain approved reference excerpts under `wiki/sound-direction/` when useful, rather than relying on temporary paths or duplicating the full runtime library. Put integrated audio under `game/assets/audio/` or the existing runtime layout, never in the human-owned root `assets/`. Use existing asset notes for detailed provenance rather than maintaining competing records. For sound-only preparation before initialization, create only useful direction notes and coordination records, not unrelated wiki/game scaffolding. A deferred note in brief/tasks is enough when no direction is being developed.

## Rights and production quality

Prefer assets and tools permitting commercial game distribution without mandatory royalties or paid commercial licenses. Verify the terms applicable to the actual source, generated output, account/subscription tier, and intended redistribution; generation tools and generated assets need not share the same license. Record required notices and evidence of permissions, including any ongoing conditions. Do not assume generated means unrestricted or claim exclusive ownership without support. Raise unclear, incompatible, or consequential terms before adoption and offer alternatives, following the shared commercial-license guidance.

Music intended for ongoing gameplay, menus, or ambience should loop seamlessly by default. Request loopable material and prepare an intentional loop region with suitable boundaries, pacing, and matching tails. Avoid an abrupt cut, click, unintended gap, or ending cadence that reveals every repeat. Where needed, use a separate intro followed by a loop or intentional crossfade; short stingers and endings may be one-shot when appropriate. User direction can override defaults.

Audition multiple consecutive loops in the target playback system; a generation prompt or `loop` flag alone does not prove seamless playback. Verify codecs/encoding delays and loop metadata are handled as intended. Short music sketches communicate direction but are not automatically finished loop assets. Check effects for unwanted silence, clipping, harshness, and fatigue; balance levels and use sensible voice limits, cooldowns, and variation so repeated events do not overwhelm play.

## Integrate and refine

Use an audio manager or suitable established library where it simplifies loading, routing, mixing, and playback. Preserve browser-first development and follow shared dependency guidance. Initialize/resume browser audio from an appropriate user gesture, handle unavailable/blocked audio gracefully, and keep gameplay functional when muted or assets fail to load. Provide separate music/effects volume controls and mute options in settings, persisting preferences where appropriate. Avoid relying on sound alone for essential gameplay information.

Load appropriate audio for imminent screens/stages; avoid decoding an entire large soundtrack unnecessarily. Prevent accidental overlapping music, repeated event listeners, stuck loops, or accumulating audio on restarts. Define pause, resume, scene transitions, background/focus behavior, and asset lifetime intentionally. Keep cue identifiers stable so individual assets can be replaced without rewriting gameplay or changing unrelated triggers.

Verify event-to-cue mapping, transitions, repeated actions, loop seams, mix, settings persistence, mute, restarts, and relevant supported browsers/devices. Listen in actual gameplay where tools permit; code inspection or waveform analysis alone cannot establish perceived quality. Report what was generated, auditioned, integrated, pending approval, blocked, or deferred, and state tool/hardware verification gaps. Update implementation and provenance notes with actual results. Later requests may revise one sound, a family of effects, or the whole direction; preserve unaffected approvals and assets.
