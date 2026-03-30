The Angular frontend and Clojure backend communicate via a RESTful JSON API.

### **POST /generate**
* Request payload: null (uses default value) or {size: (number)}
* Response: Returns the full grid state (wall boolean values for N, S, E, W), the starting/ending coordinates, and the generation history array used for the building animation.

### **POST /solve**
* Request payload:
`{`
  `"grid": [[...]], `
  `"start": [9, 0],`
  `"end": [0, 9],`
  `"algorithm": "a-star" // Options: "a-star", "bfs"`
`}`
* Response:
**history**: An array of coordinates representing the order in which the algorithm explored the cells.
**path**: An array of coordinates representing the final, shortest route to the target.