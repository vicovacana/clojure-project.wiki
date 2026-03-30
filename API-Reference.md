## API Reference & Data Flow

The Angular frontend and Clojure backend communicate via a RESTful JSON API.

### `POST /generate`
Generates a new maze grid.
* **Request Payload:** `null` (uses default size) OR `{ "size": 10 }`
* **Response:**
  * `grid`: The full grid state (wall boolean values for N, S, E, W).
  * `start` / `end`: Starting and ending coordinates.
  * `history`: An array of steps used for the maze-building animation on the frontend.

### `POST /solve`
Calculates the path from start to finish based on the requested algorithm.
* **Request Payload:**
  ```json
  {
    "grid": [[...]],
    "start": [9, 0],
    "end": [0, 9],
    "algorithm": "a-star" // Options: "a-star", "bfs", "dfs", "dijkstra"
  }
** Response:
 ** history: An array of coordinates representing the exact order in which the algorithm explored the cells.
 ** path: An array of coordinates representing the final, shortest route to the target.