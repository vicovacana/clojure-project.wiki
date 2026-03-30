This project separating the functional algorithms on the backend from the reactive UI on the frontend.

### Backend (Clojure)
The backend is strictly functional, utilizing immutable data structures to perform complex graph traversals safely and predictably.

* **Clojure:** The core language, chosen for its functional purity and robust standard library for collections (Sets, Queues, Vectors).
* **Ring:** The foundational HTTP server abstraction. Used as middleware to handle request/response cycles and automatically parse JSON payloads into native Clojure maps.
* **Compojure:** A concise routing library built on top of Ring, used to define clear, RESTful API endpoints (`/generate`, `/solve`).
* **Midje:** A Behavior-Driven Development (BDD) testing framework. Used to write highly readable, declarative tests for the core algorithms, ensuring mathematical correctness (e.g., verifying that BFS and Dijkstra return the exact same path length) without needing to mock HTTP requests.

### Frontend (Angular)
The frontend acts purely as a rendering client and state manager, completely decoupled from the algorithmic logic.

* **Angular:** The core component-based framework used to structure the UI and manage the application lifecycle.
* **TypeScript:** Provides strict static typing for the API payloads (e.g., `MazeData`, `Step`), preventing runtime errors when passing data from the backend to the UI components.
* **RxJS / HttpClient:** Used to handle asynchronous API calls to the Clojure backend via Observables.
* **Angular Material:** Utilized for implementing accessible, responsive, and highly polished UI components - modals.
* **angular-svg-icon:** Integrated to cleanly load, render, and style custom SVG vector graphics directly within the DOM, ensuring crisp visuals at any scale while allowing dynamic CSS manipulation.
* **CSS3 & HTML5:** Utilized for building the responsive grid and handling the interval-based, real-time animations of the algorithms exploring the maze.