### 1. "User vs. Algorithm" Interactive Mode
One of the most anticipated features is a gamified mode where users can attempt to solve the generated maze themselves before running the computer algorithm.
* **Analytics & Comparison:** Once the user navigate their own path, they can trigger A* or BFS. The system will then overlay the optimal route and compare the user's path length against the computer's optimal solution, providing a "Path Efficiency Score".

### 2. Expanding the Algorithm Library
To further demonstrate the nuances of pathfinding and graph theory, the algorithm suite will be expanded to include:
* **Greedy Best-First Search:** To clearly showcase the visual difference between an algorithm that prioritizes *only* the heuristic (Greedy) versus one that balances both cost and heuristic (A*).
* **Bidirectional Search:** Running two simultaneous searches from both the start and end nodes to visualize how they efficiently meet in the middle.

### 3. Advanced Maze Customization
* **Weighted Terrains:** Introducing different types of cells with varying "movement costs" (e.g., representing mud, water, or highways). This will truly highlight the power and necessity of Dijkstra's algorithm over standard BFS.
* **Interactive Grid Editing:** Allowing users to click on the grid to manually add or remove walls before running the solver, enabling them to test how algorithms react to custom-built traps or open rooms.