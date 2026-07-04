# AI Shortest Path Finder

A graph-based pathfinding application that finds the shortest route between cities using **Dijkstra's algorithm**, with a visual map representation and an interactive GUI.

## Overview
This project models a network of cities as a weighted graph (nodes with coordinates, edges as roads) and computes the shortest path between two selected points. The result is rendered visually on a graph plot for easy interpretation.

## Tech Stack
- Python
- `heapq` (priority queue for Dijkstra's algorithm)
- `networkx` (graph modeling & visualization)
- `matplotlib` (plotting)
- `tkinter` (GUI)

## Features
- Custom graph implementation with weighted edges
- Dijkstra's shortest path algorithm
- Interactive GUI to select start/end nodes
- Visual rendering of the graph and the computed path

## How to Run
```bash
pip install networkx matplotlib
jupyter notebook Shortest_Path_Finder.ipynb
```

## Roadmap / Ideas for improvement
- [ ] Add more pathfinding algorithms (A*, Bellman-Ford) for comparison
- [ ] Load graph data from a file instead of hardcoded values
- [ ] Add unit tests

---
*This is a university project, further refined for demonstration purposes.*
