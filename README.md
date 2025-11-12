# 🧭 Maze Navigation System (BFS & A* Search)

A Python-based **Maze Navigation System** that demonstrates **pathfinding algorithms** — **Breadth-First Search (BFS)** and **A\*** — to find the shortest path from a **Start (S)** to a **Goal (G)** in a grid maze.  
It also allows **dynamic modification** of the maze during runtime.

---

## 🚀 Features

- 🧱 Create a custom maze of any size  
- 🧩 Mark **Start (S)**, **Goal (G)**, **Walls (#)**, and **Free paths (.)**  
- 🔍 Solve the maze using:
  - **BFS (Breadth-First Search)** — explores all possible paths level by level  
  - **A\* Search Algorithm** — uses a heuristic for faster pathfinding  
- 🛠 Modify the maze dynamically without restarting the program  
- 🎨 Visualizes the found path using `*` symbols

---

## 🧠 Algorithms Used

### 1. **Breadth-First Search (BFS)**
- Explores all neighboring cells evenly.
- Guarantees the shortest path in an unweighted maze.
- Time Complexity: `O(V + E)`  
- Space Complexity: `O(V)`

### 2. **A\* Search Algorithm**
- Uses **Manhattan Distance** as a heuristic.  
- Faster than BFS due to directed exploration toward the goal.
- Time Complexity: `O(E)` (depends on heuristic accuracy)  
- Space Complexity: `O(V)`

---

## 🗺️ Maze Representation

| Symbol | Meaning |
|:-------:|:--------|
| `S` | Start point |
| `G` | Goal point |
| `#` | Wall/Blocked cell |
| `.` | Open path |
| `*` | Path found by the algorithm |

---

## ⚙️ How to Run

### 🧩 Prerequisites
Make sure you have **Python 3.x** installed.

### ▶️ Steps to Execute
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
