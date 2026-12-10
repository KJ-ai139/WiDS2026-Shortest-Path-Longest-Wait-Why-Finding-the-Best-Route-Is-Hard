# Week 1 — Tools for Basic Graph Problems

## 1. Graph Representations
- Representing graphs in code (using Python lists, dicts, and sets — see the C++ → Python cheatsheet)
- Adjacency Matrix (`[[0] * n for _ in range(n)]`)
- Adjacency List (`[[] for _ in range(n)]`)
- Space and Time Complexity trade-offs
- Choosing the right representation for sparse vs dense graphs

## 2. Breadth-First Search (BFS) & Depth-First Search (DFS)
- Queue-based traversal using `collections.deque` (BFS)
- Level-order exploration and shortest paths in unweighted graphs
- Recursive DFS (and setting `sys.setrecursionlimit(10**6)` to avoid stack overflow on deep graphs)
- Iterative DFS using an explicit stack (`list`)
- Connected components and cycle detection
- BFS vs DFS: differences, complexity analysis, and when to use which approach

## 3. 🌟 Bonus: Disjoint Set Union (DSU)
- Union-Find data structure overview
- `find` and `union` operations
- Path Compression optimization
- Union by Rank / Size optimization
- Time complexity (amortized inverse Ackermann) and dynamic connectivity applications

## Learning Objectives
By the end of this week, students should be able to:
- Represent graphs efficiently in Python using adjacency lists and matrices
- Implement BFS and DFS (both recursively and iteratively) without hitting Python recursion/mutability pitfalls
- Analyze time and space complexity of graph traversals
- Solve foundational graph problems such as connected components, cycle detection, and unweighted shortest paths
- *(Bonus)* Implement DSU with path compression and union by rank/size to track connected components dynamically

## Resources
- **C++ → Python** [`cheatsheet`](../Resources/cpp_to_python_cheatsheet.pdf) : Syntax, containers (`deque`, `list`, `set`, `dict`), and Python pitfalls for graph implementations
- **Competitive Programmer’s Handbook** [`(CPH)`](../Resources/CPH.pdf) : Chapters 11 & 12 (Graphs & Graph Traversal), Chapter 15.2 (Union-Find Structure)

## Additional Resources
- **Introduction to Algorithms** [`(CLRS)`](../Resources/Cormen%20Introduction%20to%20algorithms.pdf) : Chapter 22: Elementary Graph Algorithms (pp. 589–611) & Chapter 21: Data Structures for Disjoint Sets (pp. 561–572)

Useful extensions while solving codeforces problems: [Competitive Companion](https://chromewebstore.google.com/detail/competitive-companion/cjnmckjndlpiamhfimnnjmnckgghkjbl?hl=en-GB&utm_source=ext_sidebar)
## ❗️ Note

> It is highly recommended that you share your doubts, methods, progress, and problems related to the questions and/or content on the **WhatsApp group**.

---
