
a number of minimum $s$-$t$ cuts gives a 2-approximation algorithm. We then show that the randomized rounding of an LP solution along the lines described above improves this to a $\frac{3}{2}$-approximation algorithm. We consider the multicut problem in Section 8.3, which also uses an LP relaxation and a rounding technique as described above. For this problem, we introduce an important technique called "region growing" that relates the edges in the cut formed by a ball to the value of the LP solution on edges inside the ball. In the following section, we apply the region growing technique to the problem of finding small balanced cuts; balanced cuts are ones in which the two parts of the cut have roughly equal numbers of vertices. The final three sections of the chapter discuss the technique of approximating metrics by tree metrics, and present applications of this technique to the buy-at-bulk network design problem and the linear arrangement problem.

## 8.1 The multiway cut problem and a minimum-cut-based algorithm

We begin by considering a simple variety of cut problem, and give an approximation algorithm that does not require using a linear programming relaxation. We then show that using a linear programming relaxation and treating its solution as a metric on the set of vertices gives a better performance guarantee. The problem is known as the *multiway cut* problem. We are given an undirected graph $G = (V, E)$, costs $c_e \ge 0$ for all edges $e \in E$, and $k$ distinguished vertices $s_1, \dots, s_k$. The goal is to remove a minimum-cost set of edges $F$ such that no pair of distinguished vertices $s_i$ and $s_j$ for $i \neq j$ are in the same connected component of $(V, E - F)$.

One application of this problem arises in distributed computing. Each vertex represents an object, and an edge $e$ between them of cost $c_e$ represents the amount of communication between the objects. The objects need to be partitioned to reside on $k$ different machines, with special object $s_i$ needing to reside on the $i$th machine. The goal is to partition the objects onto the $k$ machines in such a way that communication between the machines is minimized.

Our algorithm for the multiway cut problem begins with some observations about the structure of any feasible solution $F$. Given a feasible $F$, let $C_i$ be the set of vertices reachable in $(V, E - F)$ from each distinguished vertex $s_i$. Let $F_i = \delta(C_i)$, where $\delta(S)$ is the set of all edges in $E$ with exactly one endpoint in $S$. Observe that each $F_i$ is a cut separating $s_i$ from $s_1, \dots, s_{i-1}, s_{i+1}, \dots, s_k$. We call $F_i$ an *isolating cut*: it isolates $s_i$ from the other distinguished vertices. Observe also that some edges might appear in two different $F_i$: an edge $e$ can have one endpoint in $C_i$ and the other in $C_j$ for some $j \neq i$, so that $e \in F_i$ and $e \in F_j$.

Our algorithm will compute a minimum isolating cut $F_i$ between $s_i$ and $s_1, \dots, s_{i-1}, s_{i+1}, \dots, s_k$ for each $i$: we can do this by adding a sink vertex $t$ to the graph with infinite cost edges from the distinguished vertices (other than $s_i$) to the sink, and then computing a minimum $s_i$-$t$ cut. We return as our solution $\bigcup_{i=1}^k F_i$.

### Theorem 8.1: The algorithm of computing a minimum cut between each $s_i$ and the other distinguished vertices is a 2-approximation algorithm for the multiway cut problem.

Proof. As above, let $F_i$ be the minimum isolating cut between $s_i$ and the other distinguished vertices. Let $F^*$ be an optimal solution, and let $F_i^*$ be the isolating cut in the optimal solution for $s_i$. For a subset of edges $A \subseteq E$, let $c(A) = \sum_{e \in A} c_e$. Because $F_i$ is a minimum isolating cut for $s_i$, we know that $c(F_i) \le c(F_i^*)$. Hence the cost of the solution of the algorithm is at most $\sum_{i=1}^k c(F_i) \le \sum_{i=1}^k c(F_i^*)$. We observed above that each edge in the optimal solution $F^*$ can be in at most two \(F_i^*\), so that

\(\sum_{i=1}^k c(F_i) \le \sum_{i=1}^k c(F_i^*) \le 2c(F^*) = 2 \text{ OPT}.\)

By being only slightly cleverer, we can improve the performance guarantee a little bit. Without loss of generality, let \(F_k\) be the costliest cut of \(F_1, \dots, F_k\). Note that the union of the first \(k-1\) isolating cuts, \(F = \bigcup_{i=1}^{k-1} F_i\), is also a feasible solution for the problem: if \(s_k\) can reach any other distinguished vertex \(s_i\) in \((V, E-F)\), then \(F_i\) was not an isolating cut for $s_i$. Then we have the following.

### Corollary 8.2: *The algorithm of returning the cheapest* \(k-1\) *minimum isolating cuts is a* \((2 - \frac{2}{k})\)*-approximation algorithm for the multiway cut problem.*

Proof. We use the same notation as in the proof above. Observe that the cost of our new solution \(F\) is at most \((1 - \frac{1}{k}) \sum_{i=1}^k c(F_i)\). Thus its cost is at most

\(\left(1 - \frac{1}{k}\right) \sum_{i=1}^k c(F_i) \le \left(1 - \frac{1}{k}\right) \sum_{i=1}^k c(F_i^*) \le 2 \left(1 - \frac{1}{k}\right) \text{ OPT}.\)

## 8.2 The multiway cut problem and an LP rounding algorithm

We now show that one can obtain a better approximation algorithm for the multiway cut problem via LP rounding.

First, we need to strengthen some of our observations above. We noted that for any feasible solution \(F\) to the problem, we can compute sets \(C_i\) of vertices reachable from each distinguished vertex \(s_i\). We claim for any minimal solution \(F\), the \(C_i\) must be a partition of the vertices \(V\). To see this, suppose we are given some solution \(F\) such that the corresponding sets \(C_i\) do not partition \(V\). Let \(S\) be all vertices not reachable from any $s_i$. Pick some $j$ arbitrarily and add $S$ to $C_j$. Let the new solution be $F' = \bigcup_{i=1}^k \delta(C_i)$. Then we claim that $F' \subseteq F$. Observe that for any $i \neq j$, $\delta(C_i)$ is in $F$. Furthermore, any edge $e \in \delta(C_j)$ must have some endpoint in some $C_i$ with $i \neq j$. Thus $e \in \delta(C_i)$ and is in $F$ also.

Therefore, another way of looking at the multiway cut problem is finding an optimal partition of $V$ into sets $C_i$ such that $s_i \in C_i$ for all $i$ and such that the cost of $F = \bigcup_{i=1}^k \delta(C_i)$ is minimized. Given this perspective, we formulate the problem as an integer program. For each vertex $u \in V$, we have $k$ different variables, $x_u^i$. The variable $x_u^i = 1$ if $u$ is assigned to the set $C_i$ and is 0 otherwise. We create a variable $z_e^i$ which will be 1 if $e \in \delta(C_i)$ and 0 otherwise. Since if $e \in \delta(C_i)$, it is also the case that $e \in \delta(C_j)$ for some $j \neq i$, the objective function of the integer program is then

\(\frac{1}{2} \sum_{e \in E} c_e \sum_{i=1}^k z_e^i.\)

this will give exactly the cost of the edges in the solution $F = \bigcup_{i=1}^k \delta(C_i)$ for the assignment of vertices to sets $C_i$ given by the variables $x_u^i$. Now we consider constraints for the program.

Obviously $s_i$ must be assigned to $C_i$, so we have $x_{s_i}^i = 1$ for all $i$. To enforce that $z_e^i = 1$ when $e \in \delta(C_i)$ for $e = (u, v)$, we add constraints $z_e^i \ge x_u^i - x_v^i$ and $z_e^i \ge x_v^i - x_u^i$; this enforces that $z^i \ge |x_u^i - x_v^i|$. Since the integer program will minimize the objective function and $z_e^i$ appears with a nonnegative coefficient in the objective function, at optimality we will have $z_e^i = |x_u^i - x_v^i|$. Thus $z_e^i = 1$ if one of the two endpoints of the edge $e = (u, v)$ is assigned to the set $C_i$ and the other is not. Then the overall integer program is as follows:

```
minimize \(\frac{1}{2} \sum_{e \in E} c_e \sum_{i=1}^k z_e^i\) (8.1)
subject to \(\sum_{i=1}^k x_u^i = 1, \quad \forall u \in V,\) (8.2)
\(z_e^i \ge x_u^i - x_v^i, \quad \forall e = (u, v) \in E,\)
\(z_e^i \ge x_v^i - x_u^i, \quad \forall e = (u, v) \in E,\)
\(x_{s_i}^i = 1, \quad i = 1, \dots, k,\)
\(x_u^i \in \{0, 1\}, \quad \forall u \in V, i = 1, \dots, k.\)
```

The linear programming relaxation of this integer program is closely connected with the \(\ell_1\) metric for measuring distances in Euclidean space. Let \(x, y \in \Re^n\), and suppose that \(x^i, y^i\) are the \(i\)th coordinates of $x$ and $y$. Then the \(\ell_1\) metric is as follows.

### Definition 8.3: Given \(x, y \in \Re^n\), the \(\ell_1\)-metric is a metric such that the distance between \(x\) and \(y\) is \(\|x - y\|_1 = \sum_{i=1}^n |x^i - y^i|\).

We relax the integer program above to a linear program by replacing the integrality condition \(x_u^i \in \{0, 1\}\) with \(x_u^i \ge 0\). Observe then that the linear program can be given a much more compact formulation. The variable \(x_u^i\) is the \(i\)th coordinate of a vector \(x_u\). Each \(x_u \in \Re^k\); in fact, because of constraint (8.2), each \(x_u\) lies in the \(k\)-simplex \(\Delta_k\), where \(\Delta_k = \{x \in \Re^k : \sum_{i=1}^k x^i = 1\}\). Each distinguished vertex $s_i$ has $x_{s_i} = e_i$, where $e_i$ is the vector with 1 in the \(i\)th coordinate and zeroes elsewhere. Finally, we observe that \(\sum_{i=1}^k z_e^i = \sum_{i=1}^k |x_u^i - x_v^i| = \|x_u - x_v\|_1\), which is just the distance between the points \(x_u\) and \(x_v\) under the \(\ell_1\) metric. Thus the linear programming relaxation becomes

```
minimize \(\frac{1}{2} \sum_{e=(u,v) \in E} c_e \|x_u - x_v\|_1\) (8.3)
subject to \(x_{s_i} = e_i, \quad i = 1, \dots, k,\)
\(x_u \in \Delta_k, \quad \forall u \in V.\)
```

In Figure 8.1, we give a geometric representation of an instance with \(k=3\).

We will give an approximation algorithm by the randomized rounding of the solution of the linear program. In particular, we will take all vertices that are close to the distinguished vertex \(s_i\) in the LP solution and put them in \(C_i\). For any \(r \ge 0\) and \(1 \le i \le k\), let \(B(e_i, r)\) be the set of vertices corresponding to the points \(x_u\) in a ball of radius \(r\) in the \(\ell_1\) metric around \(e_i\); that is, \(B(e_i, r) = \{u \in V : \|e_i - x_u\|_1 \le r\}\). We will sometimes write \(B(s_i, r)\) instead of \(B(e_i, r)\). We include the factor of \(1/2\) in the definition so that all vertices are within a ball of radius 1: \(B(e_i, 1) = V\) for all \(i\). See Figure 8.1 for an illustration.
