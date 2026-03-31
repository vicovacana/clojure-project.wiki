## 1. Depth-First Search (DFS) Generator
The base layout is generated using the DFS algorithm (specifically, the Recursive Backtracker method).

The algorithm starts at the initial cell and "carves" passages through the grid until it hits a dead end. When it gets stuck, it uses a Stack data structure to backtrack until it finds a new, unvisited path to explore.

The Result: This creates a "Perfect Maze" — a maze with no loops and exactly one path between any two points on the grid.

## 2. Braid Maze Modifier (Shortcuts)
Because "Perfect Mazes" are actually quite simple for smart algorithms like A* to solve, I added a custom modifier.
After the DFS generation is complete, a secondary function scans the grid and randomly knocks down a specific percentage (15%) of internal walls, strictly preserving the outer boundaries.

The Result: This introduces loops, shortcuts, and open spaces. It transforms the strict maze into a complex graph, forcing the pathfinding algorithms to actually weigh different options and find the absolute shortest path.