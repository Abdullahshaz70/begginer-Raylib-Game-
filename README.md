# Beginner Raylib Game — Fruit Catch

A small 2D game in C++ built with [raylib](https://www.raylib.com/) as a first step into game development. Move the basket to catch falling fruit before it hits the ground.

> *"KISS — Keep It Simple, Stupid."* — the guiding idea for this one.

## Gameplay

- Fruit spawns at the top at a random x position and falls
- Move the basket left/right to catch it
- Simple textures for background, fruit, and basket

## Build & run

Requires [raylib](https://www.raylib.com/). Runs at 1200×800.

- **Visual Studio:** open `Raylib egg.sln` and run.
- **Command line:**
  ```bash
  g++ Source.cpp -o game -lraylib -lopengl32 -lgdi32 -lwinmm
  ./game
  ```
