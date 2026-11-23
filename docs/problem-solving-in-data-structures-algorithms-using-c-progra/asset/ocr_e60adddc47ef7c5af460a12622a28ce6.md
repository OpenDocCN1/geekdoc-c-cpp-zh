# Introduction

While solving problems using Divide-and-Conquer method, there may be a case when recursively sub-problems can result in the same computation being performed multiple times. This problem arises when there are identical sub-problems arise repeatedly in a recursion.

Dynamic programming is used to avoid the requirement of repeated calculation of same sub-problem. In this method, we usually store the result of sub - problems in some data structure (like a table) and refer it to find if we have already calculated the solution of sub - problems before calculating it again.

+   Dynamic programming is applied to solve problems with the following properties:
+   1. Optimal Substructure: An optimal solution constructed from the optimal solutions of its sub-problems.
+   2. Overlapping Sub problems: While calculating the optimal solution of sub problems same computation is repeated again and again.

+   Examples:
+   1. Fibonacci numbers computed by iteration.
+   2. Assembly-line Scheduling
+   3. Matrix-chain Multiplication
+   4. 0/1 Knapsack Problem
+   5. Longest Common Subsequence
+   6. Optimal Binary Tree
+   7. Warshall's algorithm for transitive closure implemented by iterations
+   8. Floyd's algorithms for all-pairs shortest paths
+   9. Optimal Polygon Triangulation
+   10. Floyd-Warshall's Algorithm

+   Steps for solving / recognizing if DP applies.
+   1. Optimal Substructure: Try to find if there is a recursive relation between problem and sub-problem.
+   2. Write recursive relation of the problem. (Observe Overlapping Sub