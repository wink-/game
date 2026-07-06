---
type: Notes
title: Notes
description: Gotchas and conventions for JRPG Island.
tags: [notes, godot, gotchas]
timestamp: 2026-07-06T00:00:00Z
---

# Notes

- Keep `scripts/player.gd` as the source of truth; `scripts/build_island.gd` no longer writes it.
- Dynamically added nodes in `build_island.gd` need `owner` set to the scene root or `PackedScene.pack()` will drop them.
- Runtime asset loading intentionally avoids committing Godot `.import` and `.uid` files.
- `render_output.png` is the current screenshot artifact produced by the render test.
