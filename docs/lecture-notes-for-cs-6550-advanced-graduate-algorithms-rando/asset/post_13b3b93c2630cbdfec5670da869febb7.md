
This lemma can be proved by some careful case checking, and we defer this to an exercise (Exercise 2.2). However, the consequence of the lemma is clear; no counterexample to the theorem can exist, and hence the theorem must be true.

In Section 3.2, we will see that it is possible to give a polynomial-time approximation scheme for this problem.

## 2.4 The traveling salesman problem

In the traveling salesman problem, or TSP, there is a given set of cities {1, 2, ..., n}, and the input consists of a symmetric n by n matrix C = (cij) that specifies the cost of traveling from city i to city j. By convention, we assume that the cost of traveling from any city to itself is equal to 0, and costs are nonnegative; the fact that the matrix is symmetric means that the cost of traveling from city i to city j is equal to the cost of traveling from j to i. (The asymmetric traveling salesman problem, where the restriction that the cost matrix be symmetric is relaxed, has already made an appearance in Exercise 1.3.) If we instead view the input as an undirected complete graph with a cost associated with each edge, then a feasible solution, or tour, consists of a Hamiltonian cycle in this graph; that is, we specify a cyclic permutation of the cities or, equivalently, a traversal of the cities in the order k(1), k(2), ..., k(n), where each city j is listed as a unique image k(i). The cost of the tour is equal to

$$c_{k(n)k(1)} + \sum_{i=1}^{n-1} c_{k(i)k(i+1)}.$$

Observe that each tour has n distinct representations, since it does not matter which city is selected as the one in which the tour starts.

The traveling salesman problem is one of the most well-studied combinatorial optimization problems, and this is certainly true from the point of view of approximation algorithms as well. There are severe limits on our ability to compute near-optimal tours, and we start with a discussion of these results. It is NP-complete to decide whether a given undirected graph G = (V, E) has a Hamiltonian cycle. An approximation algorithm for the TSP can be used to solve the Hamiltonian cycle problem in the following way: Given a graph G = (V, E), form an input to the TSP by setting, for each pair i, j, the cost cij equal to 1 if (i, j) \in E, and equal to n + 2 otherwise. If there is a Hamiltonian cycle in G, then there is a tour of cost n, and otherwise each tour costs at least 2n + 1. If there were to exist a 2-approximation algorithm for the TSP, then we could use this algorithm to distinguish graphs with Hamiltonian cycles from those without: run the approximation algorithm on the new TSP input, and if the tour computed has cost at most 2n, then there exists a Hamiltonian cycle in G, and otherwise there does not. Of course, there is nothing special about setting the cost for the "non-edges" to be n + 2; setting the cost to be \alpha n + 2 has a similarly inflated consequence, and we obtain an input to the TSP of polynomial size provided that, for example, \alpha = O(2^n). As a result, we obtain the following theorem.

**Theorem 2.9:** For any $\alpha > 1$, there does not exist an $\alpha$-approximation algorithm for the traveling salesman problem on $n$ cities, provided P $\neq$ NP. In fact, the existence of an $O(2^n)$-approximation algorithm for the TSP would similarly imply that P = NP.

But this is the end of the story? Clearly not. A natural assumption to make about the input to the TSP is to restrict attention to those inputs that are metric; that is, for each triple $i, j, k \in V$,

![](img/d08f1a80fbb331dd1e331a465c5a9238_321_0.png)

we have that the triangle inequality

$$
c_{ik} \le c_{ij} + c_{jk}
$$

holds. This assumption rules out the construction used in the reduction for the Hamiltonian cycle problem above; the non-edges can be given cost at most 2 if we want the triangle inequality to hold, and this value is too small to yield a nontrivial nonapproximability result. We next give three approximation algorithms for this metric traveling salesman problem.

Here is a natural greedy heuristic to consider for the traveling salesman problem; this is often referred to as the nearest addition algorithm. Find the two closest cities, say i and j, and start by building a tour on that pair of cities; the tour consists of going from i to j and then back to i again. This is the first iteration. In each subsequent iteration, we extend the tour on the current subset S by including one additional city, until we include the full set of cities. In each iteration, we find a pair of cities i \in S and j \notin S for which the cost c_{ij} is minimum; let k be the city that follows i in the current tour on S. We add j to S, and insert j into the current tour between i and k. An illustration of this algorithm is shown in Figure 2.4.

The crux of the analysis of this algorithm is the relationship of this algorithm to Prim's algorithm for the minimum spanning tree in an undirected graph. A spanning tree of a connected graph G = (V, E) is a minimal subset of edges F \subseteq E such that each pair of nodes in G is connected by a path using edges only in F. A minimum spanning tree is a spanning tree for which the total edge cost is minimized. Prim's algorithm computes a minimum spanning tree by iteratively constructing a set S along with a tree T, starting with S = \{v\} for some (arbitrarily chosen) node v \in V and T = (S, F) with F = \emptyset. In each iteration, it determines the edge (i, j) such that i \in S and j \notin S is of minimum cost, and adds the edge (i, j) to F. Clearly, this is the same sequence of vertex pairs identified by the nearest addition algorithm. Furthermore, there is another important relationship between the minimum spanning tree problem and the traveling salesman problem.

> Lemma 2.10: For any input to the traveling salesman problem, the cost of the optimal tour is at least the cost of the minimum spanning tree on the same input.

Proof. The proof is quite simple. For any input with $n \ge 2$, start with the optimal tour. Delete any one edge from the tour. The result is a spanning tree (albeit a very special one), and this costs no more than the optimal tour. But the minimum spanning tree must cost no more than this special tree. Hence, the cost of the minimum spanning tree is at most the cost of the optimal tour.

By combining these observations, we can obtain the following result with just a bit more work.

**Theorem 2.11:** _The nearest addition algorithm for the metric traveling salesman problem is a 2-approximation algorithm._

Proof. Let $S_2, S_3, \dots, S_n = \{1, \dots, n\}$ be the subsets identified at the end of each iteration of the nearest addition algorithm (where $|S_\ell| = \ell$), and let $F = \{(i_2, j_2), (i_3, j_3), \dots, (i_n, j_n)\}$, where $(i_\ell, j_\ell)$ is the edge identified in iteration $\ell - 1$ (with $i_\ell \in S_{\ell-1}, \ell = 3, \dots, n$). As indicated above, we also know that $(\{1, \dots, n\}, F)$ is a minimum spanning tree for the original input, when viewed as a complete undirected graph with edge costs. Thus, if OPT is the optimal value for the TSP input, then

$$\text{OPT} \ge \sum_{\ell=2}^n c_{i_\ell j_\ell}.$$

The cost of the tour on the first two nodes $i_2$ and $j_2$ is exactly $2c_{i_2 j_2}$. Consider an iteration in which a city $j$ is inserted between cities $i$ and $k$ in the current tour. How much does the length of the tour increase? An easy calculation gives $c_{ij} + c_{jk} - c_{ik}$. By the triangle inequality, we have that $c_{jk} \le c_{ji} + c_{ik}$ or, equivalently, $c_{jk} - c_{ik} \le c_{ji}$. Hence, the increase in cost in this iteration is at most $c_{ij} + c_{ji} = 2c_{ij}$. Thus, overall, we know that the final tour has cost at most

$$2 \sum_{\ell=2}^n c_{i_\ell j_\ell} \le 2 \text{OPT},$$

and the theorem is proved.

In fact, this algorithm can be viewed from another perspective. Although this new perspective deviates from viewing the algorithm as a “greedy” procedure, this approach ultimately leads to a better algorithm. First we need some graph-theoretic preliminaries. A graph is said to be _Eulerian_ if there exists a permutation of its edges of the form $(i_0, i_1), (i_1, i_2), \dots, (i_{k-1}, i_k), (i_k, i_0)$; we will call this permutation a _traversal_ of the edges, since it allows us to visit every edge exactly once. A graph is Eulerian if and only if it is connected and each node has even degree (where the degree of a node $v$ is the number of edges with $v$ as one of its endpoints). Furthermore, if a graph is Eulerian, one can easily construct the required traversal of the edges, given the graph.

To find a good tour for a TSP input, suppose that we first compute a minimum spanning tree (for example, by Prim’s algorithm). Suppose that we then replace each edge by two copies of itself. The resulting (multi)graph has cost at most $2\text{OPT}$ and is Eulerian. We can construct a tour of the cities from the Eulerian traversal of the edges, $(i_0, i_1), (i_1, i_2), \dots, (i_{k-1}, i_k), (i_k, i_0)$. Consider the sequence of nodes, $i_0, i_1, \dots, i_k$, and remove all but the first occurrence of each city in this sequence. This yields a tour containing each city exactly once (assuming we then return to $i_0$ at the end). To bound the length of this tour, consider two consecutive cities in this tour, $i_\ell$ and $i_m$. We have omitted $i_{\ell+1}, \dots, i_{m-1}$ because these cities have already been visited “earlier” in the tour. However, by the triangle inequality, the cost of the edge $c_{i_\ell i_m}$ can be upper bounded by the total cost of the edges traversed in the Eulerian traversal between
