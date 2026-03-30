### Module Breakdown

The codebase is intentionally modular, consisting of four main layers. It follows the "Functional Core, Imperative Shell" pattern, strictly separating side-effects from pure business logic.

* **The Imperative Shell (`server.clj`):**
  This file acts as the entry point and boundary of the application. It uses **Compojure** for routing and **Ring** for middleware. Its only responsibilities are:
  * Intercepting incoming HTTP requests from the Angular frontend.
  * Parsing JSON payloads into Clojure maps.
  * Delegating the data to the correct algorithmic functions.
  * Returning the processed data as a structured HTTP JSON response.

* **The Functional Core - Generation (`maze.clj`):**
  This module handles the creation of the environment. It contains pure functions responsible for generating the initial grid, executing the DFS Recursive Backtracker to carve out the "Perfect Maze", and applying the Braid modifier to knock down random walls and create loops. It safely manipulates state using immutable data structures and `loop/recur`.

* **The Functional Core - Pathfinding (`maze_solver.clj`):**
  This module is dedicated entirely to graph traversal and pathfinding algorithms (`solve-a-star`, `solve-bfs`, `solve-dijkstra`, `solve-dfs`). By isolating the solvers from the generators, the system remains highly scalable. These functions take an immutable grid state and coordinates as input, and calculate the shortest path and exploration history without ever mutating the original grid.

* **The Testing Layer (`maze_test.clj`):**
  A dedicated test suite built using the **Midje** testing framework. Because the business logic resides entirely in the Functional Core (`maze.clj` and `maze_solver.clj`), we can thoroughly test the mathematical accuracy of complex pathfinding algorithms without needing to spin up a mock server or fake HTTP requests.