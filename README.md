# 🗺️ Pathfinding Visualizer: Dijkstra's Algorithm Implementation

## A dynamic web application built to visualize the Single-Source Shortest Path Problem on a 2D grid. This project serves as a practical demonstration of advanced Data Structures and Algorithms (DSA), utilizing Graph Theory and Priority Queue optimization.

### 🚀 DSA Focus & Application

This project is a direct application of core concepts taught in Data Structures and Algorithms, aiming to bridge theory with interactive execution.

1. Graph Modeling

The 25x25 grid is structurally modeled as an unweighted graph where:

Nodes (Vertices): Each individual cell on the grid.

Edges: Implicit connections between a node and its four immediate (Up, Down, Left, Right) non-wall neighbors.

2. Core Algorithm: Dijkstra's

The application implements Dijkstra's Algorithm, a greedy search algorithm guaranteed to find the shortest path between the start and end nodes. The visualization proves the correctness of the algorithm step-by-step.

3. Performance Optimization: Priority Queue

A crucial element of this project is the use of a Priority Queue (Min-Heap concept). This data structure ensures that the algorithm always selects the unvisited node closest to the starting point in $O(\log N)$ time, significantly optimizing the overall search process and demonstrating high-level DSA implementation.

### ✨ Features

Interactive Grid: User-defined 25x25 grid for creating custom mazes.

Wall Drawing: Left-click and drag to place custom obstacles (walls).

Dynamic Node Placement: Right-click to set or reset the Start (Green) and End (Red) nodes.

Animated Visualization: Watch the search wave (Blue) spread across the grid, followed by the final shortest path reconstruction (Yellow).

Shortest Path Output: Calculates and displays the distance of the found path.

### 🛠️ Technology Stack

Technology

Role

JavaScript (ES6)

Core logic, Dijkstra's implementation, and Node/Priority Queue data structures.

HTML5

Application structure and canvas container.

Tailwind CSS

Styling, responsive design, and clean aesthetics.

### 🏃 Getting Started (Run Locally)

Since the entire application is contained within a single HTML file with no external dependencies (besides Tailwind CSS via CDN), running the project is simple:

Download: Save the provided file (pathfinding_visualizer.html) to your local machine.

Open: Double-click the file. It will open directly in your default web browser (Chrome, Firefox, Edge, etc.).

🕹️ Usage Instructions

Set Start/End: Right-click on any cell to place the Start node (Green). Right-click on another cell to place the End node (Red).

Draw Walls: Left-click and drag across the grid to create walls (Black) and block off paths.


Start Search: Click the "Start Dijkstra's" button.

Observe: Watch the blue wave expand as the algorithm processes the nodes. The final solution will be highlighted in yellow.

Reset: Click "Clear Grid" to reset the entire board and start a new maze.

<img width="811" height="860" alt="Screenshot 2025-10-25 164554" src="https://github.com/user-attachments/assets/24cdd4ee-836d-40ea-8a13-efad352a1dcb" />

<img width="866" height="868" alt="Screenshot 2025-10-25 165332" src="https://github.com/user-attachments/assets/3452f08f-9b83-43ee-9123-e2bb2417aa48" />

<img width="645" height="855" alt="Screenshot 2025-10-25 192240" src="https://github.com/user-attachments/assets/51ca8110-84d7-482f-8191-5d6362c6ea61" />


