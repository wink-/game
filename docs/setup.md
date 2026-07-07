---
type: Setup
title: Setup
description: Install, run, test, and build notes for the JRPG Island project.
tags: [setup, godot, validation]
timestamp: 2026-07-06T00:00:00Z
---

# Setup

## Requirements

- Godot 4.6 or newer.
- `xvfb-run` only when rendering screenshots in a headless environment.

## Run

Open `project.godot` in Godot and run `scenes/main.tscn`, or use:

```bash
godot --headless --path .
```

## Validate

```bash
git diff --check
godot --headless --import
```

Expected benign noise can include runtime texture import warnings, missing `assets/icon.png`, and ALSA warnings. Treat `SCRIPT ERROR` and `Parse Error` as real failures.

There is no configured package manager, test runner, or export/build preset in the current project files.

## Rebuild Generated Scene

```bash
godot --headless --script scripts/build_island.gd
```

## Render Screenshot

```bash
xvfb-run -a -s "-screen 0 1280x720x24" godot res://scenes/render_test.tscn
```
