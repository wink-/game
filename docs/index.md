---
okf_version: "0.1"
---

# JRPG Island Docs

Documentation for the Godot 4.6 top-down JRPG island prototype.

## Start Here

- [Architecture](architecture.md) - scenes, scripts, assets, and generation flow.
- [Setup](setup.md) - Godot commands and validation.
- [Status](status.md) - current phase, next tasks, and blockers.
- [Notes](notes.md) - repo conventions and gotchas.
- [Log](log.md) - chronological documentation/project history.

## Source Files

- `project.godot` - Godot project settings, input map, renderer, and autoloads.
- `scenes/main.tscn` - generated island scene.
- `scripts/build_island.gd` - headless island scene generator.
- `scripts/player.gd` - grid movement and facing-aware interaction.
- `assets/` - committed pixel-art sprites and tilesets.
