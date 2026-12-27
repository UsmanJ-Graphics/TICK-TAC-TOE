<p align="center"><img src="assets/banner.svg" alt="Game Arena Pro" width="100%"></p>

# Game Arena Pro

**A C++/OpenGL educational arena that visualizes data structures and algorithms through interactive, game-like modules.**

![C++](https://img.shields.io/badge/C%2B%2B-informational?style=flat-square) ![OpenGL](https://img.shields.io/badge/OpenGL-informational?style=flat-square) ![GLFW](https://img.shields.io/badge/GLFW-informational?style=flat-square) ![Algorithms](https://img.shields.io/badge/Algorithms-informational?style=flat-square)

## Overview

Game Arena Pro is an interactive visualizer and educational tool demonstrating core data structures and algorithms through graphical simulations, with a custom GUI menu system navigating five educational modules. (The repository keeps its original `TICK-TAC-TOE` name from an earlier iteration.) A screen recording and a prebuilt `GameArenaPro.exe` are included.

## Features

- **Linked lists** — node-based visualization including doubly linked lists.
- **Stacks, queues & deque** — push/pop and rear-insertion demonstrations.
- **Algorithms** — merge-sort split/merge visualization for linked lists, recursive stack sorting, and more.
- **Custom GUI** — built-in menu system for modules (Parts 1–5), mouse input and typed input screens.
- **Text rendering** — `stb_easy_font` bitmap text inside the OpenGL scene; `stb_image` for textures.

## Demo preview

![Demo preview](assets/demo.svg)

*Animated preview illustrating the project's visuals (not a screen capture). Replace with a real capture when available.*

## Tech stack

- C++
- OpenGL
- GLFW
- Algorithms

## Build & run

Windows: run the included `GameArenaPro.exe`, or open `heartandbrain.cbp` in Code::Blocks (GLFW/OpenGL) and build from `Tick tack Toe/main.cpp`.

## Project structure

```text
Tick tack Toe/main.cpp   core app, GUI state, visualizations
Tick tack Toe/include|lib|src   GLFW/GLAD and sources
```

## Status

Complete coursework project. Animated demo preview is an illustrative preview; the included MP4 is a real recording.

---

Built by [Usman Javed](https://github.com/UsmanJ-Graphics) · Graphics programmer & systems developer
