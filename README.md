<div align="center">

# Wolf3D

**A Wolfenstein-style shooter in C, running on a raycasting engine we wrote ourselves.**

![C](https://img.shields.io/badge/language-C-00599C?logo=c&logoColor=white)
![Build](https://img.shields.io/badge/build-make-427819?logo=gnu&logoColor=white)
![CSFML](https://img.shields.io/badge/graphics-CSFML-8CC445?logo=sfml&logoColor=white)

<img src="docs/gameplay.png" alt="Wolf3D gameplay: firing the submachine gun at a soldier down a blue stone corridor" width="900">

<sub>A real frame from <code>./wolf3d</code>: submachine gun firing, a soldier shooting back (the red tint means you are hit), minimap top left.</sub>

</div>

## Highlights

- **Own engine, `lib/carpet`**: raycasting renderer, camera, scenes, asset manager, events and a fixed-timestep loop. CSFML only puts pixels on screen.
- **Textured walls and billboarded sprites**, depth-tested against the wall buffer.
- **Wall sliding**: hit a wall at an angle and you glide along it instead of stopping dead.
- **Four weapons** (pistol, submachine gun, minigun, revolver), each with its own damage, fire rate and autofire, plus firing animations.
- **Soldiers with a state machine** (idle, move, attack, dead) and sprites for 8 viewing angles.
- **HUD**: health bar, ammo counter, live minimap, red flash when hurt.
- **Menus**: start screen, settings with **rebindable keys**, death screen.
- **Level editor**: `tools/map_creator.py` (Tkinter) paints walls and textures into the game's binary `.mdsc` map format.

<p align="center">
  <img src="docs/menu-and-level.png" alt="Start menu and the first corridor of level 1" width="900">
</p>

## Quickstart

```sh
sudo apt install libcsfml-dev     # macOS: brew install csfml
make
./wolf3d                          # opens fullscreen
```

Default keys (rebindable in Settings): `Z` / `S` move, `Q` / `D` turn, `Left Shift` sprint, `X` shoot, `A` / `E` switch weapon.

## How it works

```mermaid
flowchart LR
    A[CSFML events] --> B[scene<br/>start, settings, level, death]
    B --> C[fixed update<br/>player, enemies, animations]
    C --> D[raycaster<br/>one ray per screen column]
    D --> E[walls + depth buffer]
    E --> F[sprites sorted by distance]
    F --> G[HUD and minimap]
```

## Project layout

```
lib/carpet/    the engine: ray, camera, map, scene, assets, events
src/player/    movement, weapons, health
src/enemy/     soldiers and their state machine
src/scene/     start, settings, level and death scenes
src/settings/  key bindings and input
maps/          level files (.mdsc)
assets/        textures and sprites
tools/         level editor
```

`make debug` and `make sanitize` (AddressSanitizer) for development, `make fclean` to clean up.

## Team

A group project, built by a team of students.
