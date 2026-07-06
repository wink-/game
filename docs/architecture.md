---
type: Architecture
title: Architecture
description: Runtime shape and key files for the JRPG Island Godot prototype.
tags: [architecture, godot, gdscript, game]
timestamp: 2026-07-06T00:00:00Z
---

# Architecture

## Runtime Shape

- Godot 4.6 project using the Compatibility renderer and a 1280x720 viewport.
- `scenes/main.tscn` is the main playable scene with terrain, props, player, interactables, camera, and dialogue UI.
- Movement is tile-by-tile and grid-snapped; water tiles block movement.
- Interactions are facing-aware and use metadata on interactable sprites.

## Subsystems

- Scene generation: `scripts/build_island.gd` regenerates `assets/tilesets/island.tres` and `scenes/main.tscn`.
- Player control: `scripts/player.gd` handles grid movement and `interact` input.
- Dialogue: `scripts/dialogue_box.gd` and `scenes/dialogue_box.tscn` implement typewriter dialogue.
- World helpers: `scripts/global.gd` is the autoload for tile size and coordinate helpers.
- Rendering checks: `scenes/render_test.tscn` and `scripts/render_scene.gd` produce `render_output.png` through a virtual display.

## Asset Model

- Sprites and generated tilesets are committed under `assets/`.
- Godot `.import` and `.uid` artifacts are intentionally omitted because textures load at runtime with `Image.load_from_file()`.
