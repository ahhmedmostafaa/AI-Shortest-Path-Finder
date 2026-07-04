# Shortest Path Finder — UCS vs A* Comparison

An interactive GUI comparing **Uniform Cost Search (Dijkstra's algorithm)** against **A\* Search** on the same weighted graph, visualizing both paths side-by-side and measuring search efficiency.

## Why compare them?
Both algorithms guarantee the optimal path on a graph with non-negative edge weights, but they explore the search space differently. This project makes that difference visible and measurable rather than just theoretical.

## How it works
- A sample graph of 6 cities (with 2D coordinates and weighted road connections) is defined
- **UCS** expands nodes purely by accumulated path cost (no lookahead)
- **A\*** uses the same cost function plus a **Euclidean distance heuristic** to the goal, guiding the search more directly
- The app runs both algorithms for a user-selected start/goal pair and reports, for each: the resulting path, its total cost, and the **number of nodes expanded** — a direct measure of search efficiency
- Both paths are rendered on two side-by-side graph plots for visual comparison

## Features
- Interactive GUI (Tkinter) — pick any start/goal city pair from dropdowns
- Live graph visualization (NetworkX + Matplotlib) with the UCS path highlighted in red and the A* path in green
- Efficiency comparison via nodes-expanded count

## Tech Stack
- Python
- `heapq` (priority queue for both search algorithms)
- `networkx` (graph modeling & visualization)
- `matplotlib` (embedded plots)
- `tkinter` (GUI)

## How to Run
```bash
pip install networkx matplotlib
jupyter notebook Shortest_Path_Finder.ipynb
```

## Roadmap
- [ ] Let the user define a custom graph instead of the hardcoded sample
- [ ] Add more algorithms for comparison (Bellman-Ford, Greedy Best-First)
- [ ] Log and chart nodes-expanded across multiple start/goal pairs to show the efficiency gap more clearly
