# Boids: Finding Neighbors with a Quadtree

A flocking (boids) simulation in C with **raylib**, where each boid finds its neighbors
using a **quadtree** instead of checking every other boid. The project compares three methods
and measures when the tree actually pays off.

Developed as a Data Structures course project (Part III of a Boids series).
The simulation framework, tests and benchmark tool were provided as starter code;
**my work is the quadtree and its use in the simulation** (see below).

<!-- Screenshot/GIF will be added here -->

## What I Implemented

**`src/quadtree.c`**
- `qtCreate`, `qtFree` – create and free nodes (children freed before the parent)
- `split`, `qtInsert` – insert a boid; a full leaf (4 boids) splits into NW/NE/SW/SE, up to a max depth of 10
- `qtQuery` – range search that skips every box not touching the search area
- `qtHeight`, `qtCountNodes` – tree measurements
- `qtFindLeaf`, `merge`, `qtRemove` – remove a boid and merge sparse children back into their parent
- `qtNearest` – nearest-boid search that prunes boxes using the best distance found so far

**`src/boids.c`**
- `buildTree`, `findNeighborsQuadtree` – build a fresh tree each frame and query neighbors with it
- `updateTree` – keep a single tree for the whole run and only move boids that left their leaf (two-pass update)

All 55 provided checks pass, including the memory-leak checks, and the code compiles without warnings.

## Methods Compared

| Method | How neighbors are found |
|---|---|
| `brute` | Every boid checks every other boid: O(n²) |
| `quadtree` | A new quadtree is built every frame and queried |
| `update` | One quadtree is kept and updated as boids move |

## Benchmark Results

Measured on an Intel Core i7-12700H (Windows, GCC 16.2.0 via w64devkit) with the provided timing program:
seed 42, 20 warm-up frames, then the average of 200 timed frames.
Raw outputs are in [`benchmarks/`](benchmarks).

| Boids | Brute force (ms) | Quadtree (ms) | Update (ms) | Quadtree upkeep (ms) | Update upkeep (ms) |
|---:|---:|---:|---:|---:|---:|
| 100 | 0.009 | 0.022 | 0.011 | 0.010 | 0.002 |
| 500 | 0.212 | 0.239 | 0.211 | 0.050 | 0.017 |
| 1,000 | 0.809 | 0.758 | 0.614 | 0.123 | 0.031 |
| 2,000 | 2.932 | 2.138 | 1.935 | 0.215 | 0.062 |
| 5,000 | 16.548 | 9.539 | 9.433 | 0.548 | 0.167 |
| 10,000 | 65.708 | 27.942 | 27.346 | 0.869 | 0.314 |

**Findings**
- For small flocks, brute force is faster: building and freeing the tree every frame costs more than it saves.
  Repeating the runs at 500 and 1,000 boids three times confirmed it: brute force won every run at 500,
  the quadtree won every run at 1,000, so the crossover is between 500 and 1,000 boids.
- At 10,000 boids, the quadtree is about **2.4× faster** than brute force.
- Keeping one tree (`update`) cut the tree upkeep by about 64% at 10,000 boids,
  but the whole frame only got about 2% faster, because upkeep is a small part of the frame:
  most of the time goes into the neighbor searches themselves.
- 5,000 nearest-boid searches with 10,000 boids: **1.09 ms** with the quadtree vs. **53.70 ms** with brute force.
  The nearest search shrinks its search radius every time it finds a closer boid, so it skips far more boxes.
- With every boid on the same point, the tree reaches the maximum depth (height 10, 41 nodes):
  without the depth limit it would keep splitting forever, like a degenerate BST that turns into a linked list.

## How to Build and Run

You need a C compiler (`gcc`) and `make`. raylib is included in the `raylib/` folder, so you don't need to install it.

- **Windows:** download **w64devkit** from https://github.com/skeeto/w64devkit/releases,
  unpack it, run `w64devkit.exe` and use the terminal it opens.
- **macOS:** `xcode-select --install`
- **Linux (Ubuntu/Debian):**
  `sudo apt install build-essential libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev`

Then, in the project folder:

```
make          # builds the window program (raylib is built the first time, about a minute)
./boids       # run the simulation
make test     # run all checks
make bench    # build the timing program
./bench --method quadtree --n 1000
```

### Controls

| Key | Action |
|---|---|
| `M` | Switch method: brute → quadtree → update |
| `T` | Show the quadtree's boxes |
| `R` | Restart with a new flock |