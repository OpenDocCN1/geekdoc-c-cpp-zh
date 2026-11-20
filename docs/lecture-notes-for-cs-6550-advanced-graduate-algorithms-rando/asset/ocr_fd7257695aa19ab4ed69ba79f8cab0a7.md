This lemma can be proved by some careful case checking, and we defer this to an exercise (Exercise 2.2). However, the consequence of the lemma is clear; no counterexample to the theorem can exist, and hence the theorem must be true.

In Section 3.2, we will see that it is possible to give a polynomial-time approximation scheme for this problem.

# ## 2.4 The traveling salesman problem

In the traveling salesman problem, or TSP, there is a given set of cities {1, 2, ..., n}, and the input consists of a symmetric n by n matrix C = (cij) that specifies the cost of traveling from city i to city j. By convention, we assume that the cost of traveling from any city to itself is equal to 0, and costs are nonnegative; the fact that the matrix is symmetric means that the cost of traveling from city i to city j is equal to the cost of traveling from j to i. (The asymmetric traveling salesman problem, where the restriction that the cost matrix be symmetric is relaxed, has already made an appearance in Exercise 1.3.) If we instead view the input as an undirected complete graph with a cost associated with each edge, then a feasible solution, or tour, consists of a Hamiltonian cycle in this graph; that is, we specify a cyclic permutation of the cities or, equivalently, a traversal of the cities in the order k(1), k(2), ..., k(n), where each city j is listed as a unique image k(i). The cost of the tour is equal to

```
$$c_{k(n)k(1)} + \sum_{i=1}^{n-1} c_{k(i)k(i+1)}.$$
```

Observe that each tour has n distinct representations, since it does not matter which city is selected as the one in which the tour starts.

The traveling salesman problem is one of the most well-studied combinatorial optimization problems, and this is certainly true from the point of view of approximation algorithms as well. There are severe limits on our ability to compute near-optimal tours, and we start with a discussion of these results. It is NP-complete to decide whether a given undirected graph G = (V, E) has a Hamiltonian cycle. An approximation algorithm for the TSP can be used to solve the Hamiltonian cycle problem in the following way: Given a graph G = (V, E), form an input to the TSP by setting, for each pair i, j, the cost cij equal to 1 if (i, j) \in E, and equal to n + 2 otherwise. If there is a Hamiltonian cycle in G, then there is a tour of cost n, and otherwise each tour costs at least 2n + 1. If there were to exist a 2-approximation algorithm for the TSP, then we could use this algorithm to distinguish graphs with Hamiltonian cycles from those without: run the approximation algorithm on the new TSP input, and if the tour computed has cost at most 2n, then there exists a Hamiltonian cycle in G, and otherwise there does not. Of course, there is nothing special about setting the cost for the "non-edges" to be n + 2; setting the cost to be \alpha n + 2 has a similarly inflated consequence, and we obtain an input to the TSP of polynomial size provided that, for example, \alpha = O(2^n). As a result, we obtain the following theorem.

**Theorem 2.9:** For any $\alpha > 1$, there does not exist an $\alpha$-approximation algorithm for the traveling salesman problem on $n$ cities, provided P $\neq$ NP. In fact, the existence of an $O(2^n)$-approximation algorithm for the TSP would similarly imply that P = NP.

But this is the end of the story? Clearly not. A natural assumption to make about the input to the TSP is to restrict attention to those inputs that are metric; that is, for each triple $i, j, k \in V$,