### Module Breakdown

The codebase is intentionally modular, consisting of four main layers. It follows the "Functional Core, Imperative Shell" pattern, strictly separating side-effects from pure business logic.

## Backend Architecture (Clojure)

The backend consists of four main layers:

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

## 🖥️ Frontend Architecture (Angular)

The frontend consists of four main layers:

### 1. The Routing Boundary (`game-wrapper` component)
This is the top-level structural component.
* It acts as the primary shell for the application view, handling the Angular Router outlet.
* Its main responsibility is to wrap the core game experience, manage route-level transitions, and provide the overarching layout scaffolding without getting involved in the game mechanics.

### 2. The State & Logic Container (`game` component)
This is the **"Smart"** component and the central nervous system of the frontend. It manages the entire application state. Its responsibilities include:
* Managing the internal game loop, state transitions, and user controls.
* Processing user inputs and passing the relevant data down to the presentation layer.

### 3. Communication with the server (`CallBroker` service)
Coordinates communication with the Clojure backend. Responsibilities: Fetching generated mazes and solution paths via HTTP services.

### 4. The Presentational & Animation Layer (`maze` component)
While primarily a presentational component, the `maze` component is specifically responsible for translating the game state into dynamic visual feedback.
* **State-to-DOM Mapping:** It receives the complex grid data structure and exploration history from the `game` component via `@Input()` bindings and maps that data to the DOM.
* **Animation Logic:** It contains the dedicated UI logic required to sequence, time, and render animations step-by-step (e.g., visualizing the generation process or the pathfinding traversal).