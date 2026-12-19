# Week 2 — Dijkstra's Algorithm and Minimum Spanning Trees

This week is full of problem solving. Face the tough ones and become tougher.

## 1. Shortest Paths in Weighted Graphs

* Weighted graphs in code: adjacency lists of `(neighbour, weight)` tuples (`[[] for _ in range(n)]`)
* Why BFS stops working once edges have different weights
* Dijkstra's Algorithm with a priority queue (`heapq`, a min-heap of `(distance, node)` tuples)
* Skipping outdated heap entries (`if d > dist[u]: continue`) instead of updating them in place
* Reconstructing the actual path with a `parent` array
* Time and space complexity: `O((V + E) log V)`
* Why Dijkstra needs non-negative weights
* Python tips: use `float('inf')` (or `10**18`) for "unreached", and read large inputs with `sys.stdin.readline`

## 2. Greedy Strategies in Graphs

* What a greedy strategy is, and why it works for some problems and fails for others
* Local vs. global optimums in graph problems
* Proving a greedy choice is safe (the idea behind the exchange argument)

## 3. Minimum Spanning Trees (MST)

* What a spanning tree is, and what "minimum" means
* The cut property and the cycle property: why greedy works for MSTs
* Prim's Algorithm: growing the tree from one node with a heap
* Time and space complexity of Prim's Algorithm

## 4. 🌟 Bonus: Kruskal's Algorithm and MST via DSU

* Kruskal's Algorithm: sort the edges, add the cheapest one that does not make a cycle
* Using the Disjoint Set Union (DSU) from Week 1 to detect cycles
* Iterative `find` with path compression, so deep trees cannot overflow the recursion limit
* Prim vs Kruskal: when to use which

If you skipped the DSU bonus last week, read it now. Kruskal's Algorithm needs it (Prim's does not).

## 5. Optimization Applications

* Network routing and cheapest routes between cities
* Cost minimization in wiring and connecting places
* Clustering: stop Kruskal's Algorithm early to split points into groups

Learning Objectives
By the end of this week, students should be able to:

* Implement Dijkstra's Algorithm with `heapq` and recover the shortest path itself
* Explain why Dijkstra's greedy choice is correct, and why negative weights break it
* Analyze the time and space complexity of Dijkstra's, Prim's and Kruskal's algorithms
* Implement Prim's Algorithm for a minimum spanning tree
* (Bonus) Implement Kruskal's Algorithm using DSU, and choose between Prim and Kruskal for a given problem
* Recognize when a problem is a shortest-path problem, a spanning-tree problem, or neither

Resources

* Competitive Programmer's Handbook [`(CPH)`](../Resources/CPH.pdf) : Chapter 13 (Shortest Paths) and Chapter 15 (Spanning Trees, including the Union-Find structure)
* C++ → Python [`cheatsheet`](../Resources/cpp_to_python_cheatsheet.pdf) : `heapq`, `deque`, tuples and sorting with a key

Additional Resources

* Introduction to Algorithms [`(CLRS)`](../Resources/Cormen%20Introduction%20to%20Algorithms.pdf) : Chapter 23 (Minimum Spanning Trees) and Chapter 24 (Single-Source Shortest Paths)
* [DSA Slides](https://www.cse.iitb.ac.in/~akg/courses/2025-ds/) to better understand Union-Find and other graph algorithms
* [cp-algorithms: Dijkstra](https://cp-algorithms.com/graph/dijkstra.html), [Prim's algorithm](https://cp-algorithms.com/graph/mst_prim.html) and [Kruskal's algorithm](https://cp-algorithms.com/graph/mst_kruskal.html)

Useful extensions while solving codeforces problems: [Competitive Companion](https://chromewebstore.google.com/detail/competitive-companion/cjnmckjndlpiamhfimnnjmnckgghkjbl?hl=en-GB&utm_source=ext_sidebar)


❗️ Note
It is highly recommended that you share your doubts, methods, progress, and problems related to the questions and/or content on the WhatsApp group.
