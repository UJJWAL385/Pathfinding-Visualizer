🚀 Pathfinding Visualizer

An interactive React application to visualize popular pathfinding algorithms in action.
Built with React + Tailwind CSS, this project demonstrates how algorithms like DFS, BFS, Dijkstra, and A* work in finding the shortest path on a grid.

<!-- replace with your own screenshot later -->

✨ Features

🎯 Visualize multiple pathfinding algorithms:

Depth First Search (DFS)

Breadth First Search (BFS)

Dijkstra’s Algorithm

A* Search

🧱 Add or remove walls manually to create obstacles.

🌀 Auto-generate random mazes (coming soon).

⚡ Adjustable animation speed.

📏 Displays shortest path length and visited nodes.

🔄 Reset grid with one click.

🛠️ Tech Stack

React – UI library

Tailwind CSS – styling

JavaScript (ES6+) – algorithm implementation

HTML5 Canvas / DOM – grid rendering

📦 Installation & Running Locally

Clone the repo and install dependencies:

git clone https://github.com/UJJWAL385/Pathfinding-Visualizer.git
cd Pathfinding-Visualizer
npm install
npm start


The app will run at http://localhost:3000
.

🎮 How to Use

Set a Start Node and End Node (already placed by default).

Draw walls by clicking/dragging on grid cells.

Select an algorithm from the options.

Click “Visualize” to see the algorithm in action.

Use Reset to clear paths or Clear Walls to remove obstacles.

📚 Algorithms Implemented

Depth First Search (DFS) – explores as far as possible along each branch.

Breadth First Search (BFS) – explores level by level (guarantees shortest path in unweighted grid).

Dijkstra’s Algorithm – finds shortest paths in weighted graphs.

A* – optimized version of Dijkstra with heuristics for speed.

🚀 Future Improvements

Maze generation (Recursive Division, Randomized Prim’s).

Weighted grids (different terrain costs).

Algorithm comparison (run two algorithms side by side).

Step-by-step execution mode.

📝 License

This project is open-source and available under the MIT License
.