Table 5.1 An example of a Knapsack problem with a capacity constraint of c = 200 consisting of n = 4 items sorted by their value density. The optimal solution J* = {1, 2} among the 2^4 = 16 solution candidates with an accumulated value of 196 and a weight of 185 does not include item 0 despite being the most valuable item per weight.

| Item | Value | Weight | Value density |
| :--- | :--- | :--- | :--- |
| 0 | 97 | 91 | 1.06593 |
| 1 | 98 | 92 | 1.06522 |
| 2 | 98 | 93 | 1.05376 |
| 3 | 92 | 91 | 1.01099 |

# THE BINARY KNAPSACK PROBLEM

The Binary Knapsack Problem is an optimization task, where a thief tries to pack up to n objects h ∈ {0, ..., n − 1] of value V[h] and weight W[h] into a backpack of limited capacity c. For each object h, the thief may decide if he or she takes it or leaves it behind. The goal is to maximize the accumulated value of the chosen objects without violating the capacity constraint. Mathematically speaking, we are interested in the optimal subset J* ⊆ I among all index subsets J ⊆ I := {0, ..., n − 1} such that

```
J* := argmax_{J ⊆ I} ∑_{j ∈ J} V[j] subject to: ∑_{j ∈ J} W[j] ≤ c . (5.1)
```

An example is shown in Table 5.1.
For exclusively integral weights there exists a pseudo-polynomial algorithm, which solves this NP-complete problem in O(n · c) time and space with the help of dynamic programming. However, we want to determine the optimal solution with a branch-and-bound algorithm that recursively explores the complete state space. Obviously, there are 2^n distinct possibilities to fill the backpack. Our program should be able to pack up to n = 32 objects such that we can store the container state in an unsigned integer variable. Moreover, we would like to remember the optimal accumulated value (global bound) of the objects in another unsigned integer. Thus, the global state and accumulated value can be packed into an atomic integer being 64 bits wide. Using CAS-loops, we can concurrently update the global state in a lock-free manner.

The state space can be represented as a binary tree (see Fig. 5.1). At each level h < n we decide either to pick item h or leave it behind. At each node we have to calculate the new accumulated value and weight of the candidate and afterwards compare it to the capacity c and the global state global_state. If the accumulated weight of a candidate exceeds the capacity limit, the state including its corresponding subtree can safely be pruned since it is impossible to generate a valid solution from it. Moreover, we define a local upper bound at each node by overoptimistically estimating the value of the future states. Assume the initial index set is sorted in such a manner that the associated value density is non-increasing, i.e.

```
V[0]/W[0] ≥ V[1]/W[1] ≥ ... ≥ V[h]/W[h] ≥ ... ≥ V[n-1]/W[n-1] . (5.2)
```