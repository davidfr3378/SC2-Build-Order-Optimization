# SC2 Build Order Optimization

A proof-of-concept/experimental framework for finding theoretically optimal (or near-optimal) build orders in StarCraft 2 using graph theory and shortest-path algorithms.

StarCraft 2 is a real-time strategy game with an enormous action space and complex resource/time dependencies. The goal of this project is to model the entire early-game decision tree as a **weighted directed acyclic graph (DAG)** and use classic graph algorithms (currently Dijkstra and A*) to discover the fastest possible way to reach a desired game state — e.g., "2-Barracks and Battle Cruiser" or "maximum army supply".

By representing every possible action (build unit, construct building, research upgrade, chronoboost, etc.) as a timed, weighted edge and every resulting game state as a node, we turn build-order optimization into a shortest-path problem in a massive graph.

## Table of Contents

<!-- Placeholder - fill in as the project grows -->
- [Data Structure Overview](#data-structure-overview)
- [Current Features](#current-features)
- [Limitations & Known Issues](#limitations--known-issues)
- [Future Ideas](#future-ideas)
- [Contributing](#contributing)
- [License](#license)

## Installation / Setup

*(To be filled once the project is in a runnable state)*  
For now: good luck ¯\_(ツ)_/¯  

## Usage Examples

*(Will be added once a clean CLI or example scripts exist)*

## Data Structure Overview

The entire game state space is modeled as a **Weighted Directed Acyclic Graph (DAG)** with the following design:

- **Nodes** = complete game states at a specific point in time  
  Each node stores everything that matters for future decisions: supply used/available, mineral/vespene counts, building/unit counts, upgrade status, current game time (in seconds), etc.

- **Edges** = player actions  
  Every possible action (SCV → Command Center, build Marine, start +1 attack, etc.) is an edge with:
  - a **duration** (build time / research time / travel time)
  - a **cost** (minerals, vespene, supply, etc.)
  - side effects (adds new units/buildings, starts upgrade timers, etc.)

- **Graph implementation** = adjacency list (dictionary of lists/dicts)  
  This keeps memory usage reasonable and allows fast neighbor generation.

Because actions always move the game forward in time and you can never "go back", the graph is naturally acyclic → we can safely use DAG-specific algorithms and topological ideas later.


## Current Features

- hehe

## Limitations & Known Issues

- 

## Future Ideas

- Parallelization (multiprocessing or GPU)


## Contributing

Contributions are very welcome!

Just open an issue.

## License

MIT License — feel free to use, modify, and share.
