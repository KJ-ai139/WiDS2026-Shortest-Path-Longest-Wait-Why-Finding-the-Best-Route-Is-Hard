# Week 2.5 (Buffer) — P vs NP, Basic DP, and Strings

This is a buffer week to catch up, build your DP and string fundamentals, and get a first look at why some graph problems are fundamentally hard.

## 1. Eulerian vs. Hamiltonian Cycles & TSP Introduction
- Eulerian cycles: visit every **edge** exactly once (vertices can be revisited); easy to check and build in $O(V + E)$ / $O(E)$ using Hierholzer's Algorithm
- Hamiltonian cycles: visit every **vertex** exactly once (edges can be skipped); no simple polynomial-time test exists
- The Travelling Salesman Problem (TSP): find the minimum-cost Hamiltonian cycle in a complete weighted graph
- Common variants: Symmetric, Asymmetric, Metric (triangle inequality), and Euclidean TSP
- Brute-force reality check: checking all $(n - 1)!$ permutations takes $O(n!)$ time — fast for $n \le 15$, ~3.9 years for $n = 20$, ~20 million years for $n = 25$, and longer than the age of the universe around $n = 30$ (at $10^9$ tours/sec)

## 2. P vs. NP and NP-Hardness
- **P**: problems that can be *solved* in polynomial time (e.g., Dijkstra's, sorting, checking for an Eulerian cycle)
- **NP**: problems where a proposed solution can be *verified* in polynomial time
- **NP-Hard**: at least as hard as the hardest problems in NP
- **NP-Complete**: both in NP and NP-Hard
- The P vs. NP question: if a solution can be verified quickly, can it always be found quickly?
- TSP Decision version ("is there a tour with cost $\le K$?") is NP-Complete; TSP Optimization version ("what is the shortest tour?") is NP-Hard

## 3. Basic Dynamic Programming (DP)
- Overlapping subproblems and optimal substructure: when DP applies
- Writing a 1D recurrence (Fibonacci-style transitions like Climbing Stairs)
- Adding transition costs and optimizing (memoization vs. bottom-up tabulation)
- Moving to 2D DP states (e.g., comparing two sequences in Longest Common Subsequence)
- Python tips: avoid deep recursion issues by using iterative bottom-up tables, or use `functools.lru_cache` / `sys.setrecursionlimit` when doing top-down DP

## 4. String Fundamentals
- Two-pointer techniques and character filtering (e.g., checking palindromes in $O(n)$ time and $O(1)$ space)
- Frequency counting and hashing for character comparison (e.g., anagrams using `collections.Counter` or fixed-size arrays)
- Combining strings with 2D DP for subsequence and matching problems

## 5. Real-World Applications
- Logistics and last-mile delivery (e.g., UPS/FedEx TSPTW routing)
- Food delivery routing (dynamic VRPTW)
- Printed Circuit Board (PCB) drilling and genome assembly
- The Chinese Postman Problem (Eulerian cycles in practice)

## Learning Objectives
By the end of this week, students should be able to:
- Tell the difference between Eulerian and Hamiltonian cycles and explain why their complexities differ so sharply
- Explain P, NP, NP-Complete, and NP-Hard, and classify both the decision and optimization versions of TSP
- Identify a basic 1D DP recurrence and implement it iteratively in Python
- Apply two pointers and frequency counting to common string problems
- (Optional) Combine strings with 2D DP (e.g., Longest Common Subsequence)

## Resources
- Week 2.5 Theory PDF: *Week 2.5: TSP Introduction*
- Competitive Programmer's Handbook (CPH) : Chapter 7 (Dynamic Programming)
- C++ → Python cheatsheet : `collections.Counter`, slicing, and string methods

## Additional Resources
- cp-algorithms: Dynamic Programming basics
- Visualgo / NeetCode DP & Strings playlists for step-by-step walkthroughs
- Google OR-Tools and Concorde TSP Solver (to see how TSP is tackled in practice)

**Useful extensions while solving codeforces problems:** Competitive Companion

❗️ **Note:** It is highly recommended that you share your doubts, methods, progress, and problems related to the questions and/or content on the WhatsApp group.
