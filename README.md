# Wolf3D

**A Wolfenstein-style 3D shooter built from scratch in C, on top of our own raycasting engine.**

No game engine, no OpenGL: every wall column, sprite and frame is computed by hand with raycasting, then drawn with CSFML.

<!-- Gameplay screenshot or GIF goes here: docs/gameplay.gif -->

## Features

**Engine (`lib/carpet`)**
- Our own reusable game engine library: raycasting renderer, camera, scenes, assets, events and a fixed-timestep game loop.
- Textured walls and billboarded sprites with depth sorting.
- Smooth movement with **wall sliding** on collisions instead of hard stops.

**Gameplay**
- Four weapons: knife, pistol, submachine gun and minigun, each with its own animation.
- Enemy soldiers driven by a **state machine** (idle, move, shoot, hurt, die), with sprites for 8 viewing directions.
- Health bar, ammo counter and a death screen.

**Game flow**
- Start menu, settings screen with **rebindable controls**, level and death scenes.

**Tooling**
- `tools/map_creator.py`: a graphical **level editor** (Tkinter) to paint walls, pick textures and colours, and save or load maps in the game's binary `.mdsc` format.

## Build and run

Requires a C compiler, `make` and [CSFML](https://www.sfml-dev.org/download/csfml/) (`brew install csfml` on macOS, `apt install libcsfml-dev` on Debian/Ubuntu).

```sh
make
./wolf3d
```

Other builds: `make debug`, `make sanitize` (AddressSanitizer). `make fclean` removes build output.

Open the level editor with:

```sh
python3 tools/map_creator.py
```

## Project layout

```
lib/carpet/     raycasting engine library
src/player/     movement, weapons, health
src/enemy/      enemy logic and state machine
src/scene/      start, settings, level and death scenes
src/settings/   key bindings and input
maps/           level files (.mdsc)
assets/         textures and sprites
tools/          level editor
```

## Team

A group project, built by a team of students.
