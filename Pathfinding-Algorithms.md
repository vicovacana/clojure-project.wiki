The application supports two search algorithms for solving the maze. All algorithms are implemented in Clojure using immutable data structures to ensure side-effect-free execution.

## 1. Breadth-First Search (BFS)
Data Structure: Queue (FIFO).

How it works: Explores the grid equally in all directions, like a ripple of water. It guarantees that it will check all nodes 1 step away before checking nodes 2 steps away.

Characteristics: Guarantees the shortest path, but is computationally expensive because it explores a massive number of cells.

## 2. A* (A-Star) Search
Data Structure: Priority Queue with Heuristics.

How it works: Uses the formula f = g + h. g is the exact distance from the start, and h is the heuristic (we use Manhattan Distance) that estimates the straight-line distance to the target.

Characteristics: The smartest algorithm in the suite. Guarantees the shortest path, but finds it significantly faster than BFS by prioritizing cells that move geographically closer to the finish line.