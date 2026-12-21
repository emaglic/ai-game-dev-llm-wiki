---
name: package-game
description: Check desktop packaging prerequisites and set up or build optional Electron exports of this repository's browser game for requested operating systems and architectures.
---

# Package Game

Use for `$package-game`, `/package-game`, or requests to package the game as a desktop application.

Read and follow [the shared packaging workflow](../../../.agent-workflows/package-game.md) and [project guidelines](../../../.agents/project-guidelines.md). The shared workflow is the source of truth; do not duplicate it here.

Keep packaging optional and browser development independent. Check prerequisites before dependent work, explain missing requirements, and preserve existing setup. Template maintenance does not install dependencies, initialize a game, or generate a desktop wrapper.
