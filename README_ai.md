# 🤖 Artificial Intelligence — Lab & Homework Notebooks

Lab tasks and homework assignments for the **Artificial Intelligence** course at King Faisal University, College of Computer Sciences and Information Technology.

All work is implemented in **Python** using Jupyter Notebooks.

---

## Contents

| Folder | Type | Topic |
|--------|------|-------|
| [lab-01](lab-01/) | Lab Task | Python Fundamentals — functions, lists, loops |
| [lab-02](lab-02/) | Lab Task | Python & NumPy — dictionaries, matrix operations |
| [lab-03](lab-03/) | Lab Task | Search Algorithms — DFS and BFS on graphs |
| [homework-01](homework-01/) | Homework | AI Agents — simple reflex agent & table-driven agent |

---

## Highlights

### 🔍 Lab 03 — Search Algorithms
Implemented graph traversal algorithms to find paths between nodes:
- **Depth-First Search (DFS)** — recursive path finding with backtracking
- **Breadth-First Search (BFS)** — shortest path using a queue
- Applied to a graph problem (island navigation) with adjacency list representation

### 🧠 Homework 01 — AI Agents
Simulated a vacuum cleaner world on a 10×10 grid with obstacles and dirt:
- **Simple Reflex Agent** — reacts to current percept, moves randomly to find and clean dirt
- **Table-Driven Agent** — follows a predefined move table
- Implemented environment functions: `move_left`, `move_right`, `move_up`, `move_down`, `isDirty`, `suck`
- Tracked agent score based on moves and dirt cleaned

---

## Tech Stack

- **Language:** Python 3
- **Libraries:** NumPy, Queue
- **Environment:** Jupyter Notebook (Anaconda Navigator)

---

## Setup

1. Install [Anaconda](https://www.anaconda.com/)
2. Clone the repository:
   ```bash
   git clone https://github.com/ranaalsubaie/ai-coursework.git
   cd ai-coursework
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open any folder and run the `.ipynb` file

---

## Course Info

**Course:** Artificial Intelligence
**Institution:** King Faisal University — College of Computer Sciences & Information Technology
**Instructor:** Dr. Hala Hamdon
