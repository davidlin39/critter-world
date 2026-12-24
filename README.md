# Critter World

Created by [David Lin](https://www.linkedin.com/in/david-lin-8015b1248/), [Caleb Shim](https://github.com/caleb-bit), and [Gordon Mei](https://github.com/gordonm0253/) as a semester-long project for **Cornell CS 2112 (Honors Object-Oriented Design & Data Structures)**, taught by Prof. Andrew Myers during the [Fall 2024 semester](https://www.cs.cornell.edu/courses/cs2112/2024fa/).

## Project Introduction

**Critter World** is an artificial-life ecosystem simulator on a hexagonal grid. The world is populated by **critters**—autonomous organisms whose entire behavior is governed by a program written in a custom rule-based language designed for this project. Every simulation tick, each critter evaluates its program to sense nearby food, rocks, and rivals, update internal memory, and choose an action: move, turn, eat, attack, grow, wait, serve food, bud, or mate.

When a critter reproduces, its Abstract Syntax Tree (AST) is deep-cloned to its offspring and subjected to stochastic structural mutations. Left running over hundreds of ticks, a population seeded from a handful of species diverges into distinct evolutionary niches—purely through mutation and natural selection, without changing the underlying physics of the world.

> **Academic Integrity Notice:** Critter World was completed as a graded project for Cornell CS 2112. To respect Cornell's academic-integrity policy, no Java source code is published in this repository. This document presents the revamped JavaFX interface, architecture, algorithms, and engineering decisions for portfolio purposes only. Code samples below are illustrative excerpts of the critter language itself.

![Critter World - Large World Simulation Example](docs/images/large-world.gif)

---

## Visual Tour

### Scenario Launcher & Ecosystem Dashboard

The revamped launcher lets you jump straight into four curated ecosystems (**Savanna Ecosystem**, **Predator Arena**, **Classic Small World**, and **Random Wilderness**) or load custom world/critter files, configure manna and AST mutation rules, toggle themes, and inspect built-in species before launching.

![Critter World — Scenario Launcher Dashboard](docs/images/menu-dashboard.png)

### Dual-Theme 2D & Interactive 3D Simulation Studio

The simulation studio replaces scene-graph hex nodes with a hardware-accelerated JavaFX `Canvas` renderer supporting both **2D** and **interactive 3D topographic** views (drag to orbit 360° and tilt, Shift+drag / right-drag / `WASD` to pan, `Q`/`E` to rotate, scroll to zoom), with elevated rock plateaus, stepped foothills, live population sparklines, species breakdown filtering, energy-ring overlays, and a real-time **Hex & Critter Inspector** showing memory registers, last executed rule, and full pretty-printed AST source. Both **Obsidian Lab (Dark)** and **Warm Parchment (Light)** themes are supported live.

![Critter World — Obsidian Lab Dark Simulation Studio](docs/images/simulation-dark.png)

![Critter World — Interactive 3D Topographic View in Dark Theme](docs/images/simulation-3d-dark.png)

![Critter World — Interactive 3D Topographic View in Warm Parchment Light Theme](docs/images/simulation-light.png)

### Example Simulation: Forager

A forager navigates the hexagonal world, searches for food, and manages its energy autonomously using its rule-based program.

![Forager simulation](docs/images/forager-critter.gif)

---

## Highlights & Tech Stack

| Layer | Technologies & Key Engineering Decisions |
| :--- | :--- |
| **Language & Runtime** | Java 21, Gradle, JUnit 5 (130+ unit and integration tests) |
| **Interpreter & AST** | Hand-written `BacktrackScanner` tokenizer, recursive-descent parser, well-formedness invariants (`classInv()`), round-trip pretty-printer |
| **Evolution Engine** | 6 structural AST mutation operators (`Insert`, `Remove`, `Replace`, `Swap`, `Duplicate`, `Transform`) with guaranteed grammar preservation |
| **Graph Search** | Dijkstra's shortest-path food search (`ping` / `smell`) over `(col, row, heading)` hex states backed by a custom adjustable-priority `BinaryHeap<E, P>` |
| **Simulation Architecture** | Contract-driven `ReadOnlyWorld` / `ReadOnlyCritter` boundaries decoupling UI rendering from simulation state, synchronized tick loop, immutable frame snapshots |
| **Graphical Interface** | JavaFX 21 `Canvas` renderer (2D & rotatable 3D topographic views), procedural articulated vector critters, deterministic species palette, live telemetry, keyboard shortcuts (`Space`, `→`, `F`, `WASD`, `Q`/`E`), PNG export |

---

## How We Built It

The project was engineered in three sequential stages—building from the language runtime up to the physics engine and interactive studio.

### Stage 1: The Critter Language & AST Mutation Engine

Each critter's brain is a sequence of `condition --> command;` rules evaluated top-to-bottom on every tick until an action executes (up to 999 passes per turn):

```critter
species: forager
memsize: 9
defense: 2
offense: 2
size: 2
energy: 500
posture: 12

ahead[1] < -1 and ENERGY < 500 * SIZE --> eat;
ENERGY > 1400 and ahead[-1] = 0 --> bud;
{smell / 1000 < 5 and smell mod 1000 = 0} and ahead[1] = 0 --> forward;
1 = 1 --> left;
```

![Critter Language Interpreter Pipeline](docs/images/interpreter-pipeline.svg)

- **Hand-Written Scanner & Parser:** Tokenizes keywords, sensors (`nearby`, `ahead`, `random`, `smell`), memory registers (`mem[i]`, `ENERGY`, `SIZE`, `POSTURE`), arithmetic/relational operators, and actions into a typed AST without external parser generators.
- **Round-Trip Pretty-Printer:** Every AST node serializes back into valid, canonical critter source code—making mutated offspring human-readable inside the live inspector and verifying `parse(prettyPrint(ast)) ≡ ast`.
- **Six Structural AST Mutations:** During budding and mating, offspring genomes undergo random structural edits while enforcing grammar and parent-pointer invariants at every step.

![AST-Level Genetic Mutation Engine](docs/images/ast-mutation.svg)

### Stage 2: The Hexagonal Simulation Engine & Dijkstra Food Search

The world models a staggered hexagonal grid with rocks, decaying/spawning manna food clusters, directional collisions, combat (`attack` scaled by `OFFENSE`, `DEFENSE`, and `SIZE`), and energy economics.

- **Custom Adjustable-Priority Binary Heap:** To power the `smell` / `ping` sensor, we implemented a generic `BinaryHeap<E, P>` with an internal hash map tracking element indices so `increasePriority` runs in $O(\log N)$ in-place—benchmarked up to 524,288 elements.
- **Energy-Weighted Hex Dijkstra:** Critters search over `(column, row, heading)` states where forward/backward moves cost $3 \times \text{SIZE}$ energy and turns cost $1 \times \text{SIZE}$ energy, returning an encoded `(minEnergyCost, firstStepDirection)` scalar to the critter's program.

![Dijkstra Shortest-Path Food Search on Hex Grid](docs/images/dijkstra-hex.svg)

### Stage 3: The Graphical User Interface

The final stage—and the focus of the latest revamp—turns the simulation engine into an interactive artificial-life studio:

- **Canvas-Accelerated Hex Renderer:** Renders the full hexagonal grid, faceted boulders, glowing food clusters, and articulated directional critters (sized proportionally to `SIZE`, colored deterministically by species, with optional energy rings and coordinate overlays) at 60 FPS with zero scene-graph node bloat.
- **Synchronized Snapshot Pipeline:** A dedicated simulation scheduler advances `ControllerImpl` at 1–60 ticks/sec while the JavaFX thread renders immutable `ReadOnlyWorld` snapshots—eliminating UI stalls and race conditions.
- **Real-Time Telemetry & Inspector:** Tracks step count, alive population, active species count, peak population sparkline, and per-species average energy. Clicking any hex opens the **Hex Inspector** with live memory registers, energy bars, last executed rule, and scrollable AST program source.
- **One-Click Presets & Export:** Includes four curated scenarios (`Savanna Ecosystem`, `Predator Arena`, `Classic Small World`, `Random Wilderness`), live species seeding (`Forager`, `Hunter`, `Grazer`, `Example`), dark/light theme switching, keyboard controls (`Space` play/pause, `→` single step, `F` fit grid), and high-resolution PNG snapshot export.
