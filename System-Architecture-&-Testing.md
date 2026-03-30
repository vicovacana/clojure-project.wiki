The codebase is intentionally modular, consisting of four main layers:

1. **server.clj**: This file acts as the entry point and boundary of the application. It uses **Compojure** for routing and **Ring** for middleware. Its only responsibilities are:

- Intercepting incoming HTTP requests from the Angular frontend.
- Parsing JSON payloads into Clojure maps.
- Delegating the data to the correct algorithmic functions.
- Returning the processed data as a structured HTTP JSON response.

2. **maze.clj**: Contains functions for maze generation.

3. **maze_solver.clj**: Contains functions for search algorithms (solve-a-star, solve-bfs).

4. **maze_test.clj**: A dedicated test suite built using the Midje testing framework.