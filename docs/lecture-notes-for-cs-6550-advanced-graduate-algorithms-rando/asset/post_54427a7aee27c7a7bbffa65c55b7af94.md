
![](img/d08f1a80fbb331dd1e331a465c5a9238_580_0.png)

Thus at least one edge must be in $E_{cc}$, $E_{cp}$, or $E_{po}$; $S$ receives a positive charge for each such edge, and the total charge received is $|E_{cc}| - 2x(E_{cc}) + |E_{cp}| - x(E_{cp}) + x(E_{po}) > 0$. By the definitions of the edge sets above, we note that

$x(\delta(S)) - \sum_{i=1}^k x(\delta(C_i)) = x(E_{po}) - x(E_{cp}) - 2x(E_{cc})$.

Then we have that the total charge received by $S$ is

$|E_{cc}| - 2x(E_{cc}) + |E_{cp}| - x(E_{cp}) + x(E_{po}) = |E_{cc}| + |E_{cp}| + \left( x(\delta(S)) - \sum_{i=1}^k x(\delta(C_i)) \right)$.

Since all sets are tight, this total charge is equal to

$|E_{cc}| + |E_{cp}| + \left( f(S) - \sum_{i=1}^k f(C_i) \right)$.

Since this last expression is a sum of integers, and we know the total charge is positive, the total charge must be at least one.

Thus each $S \in \mathcal{L}$ gets a charge of at least one, for a total charge of at least $|\mathcal{L}| = |E|$, but we distributed a total charge of strictly less than $|E|$, which gives the contradiction.

As we observed at the end of Section 7.4, the linear programming relaxation for the generalized Steiner tree problem has an integrality gap that is essentially 2. Since the generalized Steiner tree problem is a special case of the survivable network design problem, and the linear program used for the generalized Steiner tree problem is a special case of the linear program (11.17) we use for the survivable network design problem, the integrality gap of (11.17) is also essentially 2. Thus we cannot obtain any better performance guarantee by comparing the value of the algorithm's solution to the value of the LP relaxation as we do in the deterministic rounding argument above.

As was mentioned at the beginning of the chapter, the motivation for studying the survivable network design problem comes from wanting to design low-cost networks that can survive failures in the edges of the network. Suppose we wish to design networks that can also survive failures in the vertices? In that case, we may wish for there to be $r_{ij}$ vertex-disjoint paths between \(i\) and \(j\) for all \(i, j \in V\). In Section 16.4, we show that this variant of the survivable network design problem is substantially harder to approximate than the edge-disjoint version we have considered above.

## Exercises

### 11.1 We consider a variant of the generalized assignment problem without costs. Suppose we are given a set of \(n\) jobs to be assigned to \(m\) machines. Each job \(j\) is to be scheduled on exactly one machine. If job \(j\) is scheduled on machine \(i\), then it requires \(p_{ij}\) units of processing time. The goal is to find a schedule of minimum length, which is equivalent to finding an assignment of jobs to machines that minimizes the maximum total processing time required by a machine. This problem is sometimes called scheduling unrelated parallel machines so as to minimize the makespan. We show that deterministic rounding of a linear program can be used to develop a polynomial-time 2-relaxed decision procedure (recall the definition of a relaxed decision procedure from Exercise 2.4).

Consider the following set of linear inequalities for a parameter \(T\):

```
\(\sum_{i=1}^m x_{ij} = 1, \quad j = 1, \dots, n,\)

\(\sum_{j=1}^n p_{ij} x_{ij} \le T, \quad i = 1, \dots, m,\)

\(x_{ij} \ge 0, \quad i = 1, \dots, m, j = 1, \dots, n\)

\(x_{ij} = 0, \quad \text{if } p_{ij} > T.\)
```

If a feasible solution exists, let \(x\) be a basic feasible solution for this set of linear inequalities. Consider the bipartite graph \(G\) on machine nodes \(M_1, \dots, M_m\) and job nodes \(N_1, \dots, N_n\) with edges \((M_i, N_j)\) for each variable \(x_{ij} > 0\).

- (a) Prove that the linear inequalities are a relaxation of the problem, in the sense that if the length of the optimal schedule is \(T\), then there is a feasible solution to the linear inequalities.
- (b) Prove that each connected component of \(G\) of \(k\) nodes has exactly \(k\) edges, and so is a tree plus one additional edge.
- (c) If \(x_{ij} = 1\), assign job \(j\) to machine \(i\). Once all of these jobs are assigned, use the structure of the previous part to show that it is possible to assign at most one additional job to any machine. Argue that this results in a schedule of length at most \(2T\).
- (d) Use the previous parts to give a polynomial-time 2-relaxed decision procedure, and conclude that there is a polynomial-time 2-approximation algorithm for scheduling unrelated parallel machines to minimize the makespan.

### 11.2 In this exercise, we prove Theorem 11.27.

- (a) First, prove the following. Given two tight sets \(A\) and \(B\), one of the following two statements must hold:
  - \(A \cup B\) and \(A \cap B\) are tight, and \(x(\delta(A)) + x(\delta(B)) = x(\delta(A \cap B)) + x(\delta(A \cup B))\); or
  - \(A - B\) and \(B - A\) are tight, and \(x(\delta(A)) + x(\delta(B)) = x(\delta(A-B)) + x(\delta(B-A))\).
- (b) Use the above to prove Theorem 11.27.

### 11.3 Consider the following LP relaxation for the traveling salesman problem:

```
minimize \(\sum_{e \in E} c_e x_e\)
subject to \(\sum_{e \in \delta(S)} x_e \ge 2, \quad \forall S \subset V, S \neq \emptyset,\)
\(0 \le x_e \le 1, \quad \forall e \in E.\)
```

Show that for any basic feasible solution $x$ to the linear program, there must exist some \(e \in E\) such that \(x_e = 1\).

### 11.4 Recall the definition of a branching from Exercise 7.5: We are given a directed graph \(G = (V, A)\), and a designated root vertex \(r \in V\). A branching is a subset \(F \subseteq A\) of arcs such that for every \(v \in V\), there is exactly one directed path from \(r\) to \(v\). Note that this implies that in \(F\) the indegree of any node (except the root) is 1.

In the *bounded-degree branching problem*, we are given degree bounds \(b_v\), and the goal is to find a branching such that the outdegree of \(v\) is at most \(b_v\) for all \(v \in V\). In the following, we will give a polynomial-time algorithm to compute a branching in which the outdegree of \(v\) is at most \(b_v + 2\) for all \(v \in V\), given that a branching exists with outdegree \(b_v\), for all \(v \in V\).

Given the input graph \(G = (V, A)\) and any subset \(F \subseteq A\), let \(\delta^+(S)\) be the set of all arcs in \(A\) with their tails in \(S\) and heads not in \(S\), and let \(\delta^-(S)\) be the set of all arcs in \(A\) with their heads in \(S\) and their tails not in \(S\), \(\delta_F^+(S) = \delta^+(S) \cap F\), and \(\delta_F^-(S) = \delta^-(S) \cap F\). Then consider the following linear programming relaxation, defined for a given set of arcs \(A\), \(F \subseteq A\) and \(W \subseteq V\):

```
minimize \(\sum_{a \in A} x_a\)
subject to \(\sum_{a \in \delta^+(S)} x_a \ge 1 - |\delta_F^-(S)|, \quad \forall S \subseteq V - r,\)
\(\sum_{a \in \delta^+(v)} x_a \le b_v - |\delta_F^-(v)|, \quad \forall v \in W,\)
\(0 \le x_a \le 1 \quad \forall a \in A - F.\)
```

Consider the following algorithm for the problem. Initially, \(F = \emptyset\) and \(W = V\). While \(A - F \neq \emptyset\), find a solution to the linear programming relaxation for \(A\), \(F\), and \(W\). Remove from \(A\) any arc \(a \in A - F\) such that \(x_a = 0\). Add to \(F\) any arc \(a \in A - F\) such that \(x_a = 1\). Then for any \(v \in W\) such that there are at most \(b_v - |\delta_F^-(v)| + 2\) arcs coming out of \(v\) in \(A - F\), remove \(v\) from \(W\) and add to \(F\) all outgoing arcs from \(v\) in \(A - F\). When \(A - F = \emptyset\), then output any branching rooted at \(r\) in \(F\).

- (a) Prove that the linear programming relaxation is a relaxation to the problem in the sense that if there is a feasible solution to the problem given the degree bounds, then there is a feasible solution to the linear programming relaxation.
- (b) Prove that the following is true for any basic feasible solution \( x \) to the linear programming relaxation, for any \( A, F \subseteq A \), and \( W \subseteq V \): If \( 0 < x_a < 1 \) for all \( a \in A - F \), then there exists a set \( Z \subseteq W \) and a collection \( \mathcal{L} \) of subsets of \( V \) such that:
  - 1. \( x(\delta^-(S)) = 1 \) for all \( S \in \mathcal{L} \) and \( x(\delta^+(v)) = b_v - |\delta^+(v)| \) for all \( v \in Z \);
  - 2. The characteristic vectors \( \chi_{\delta^-(S)} \) over all \( S \in \mathcal{L} \) and \( \chi_{\delta^+(v)} \) over all \( v \in Z \) are linearly independent;
  - 3. \( |A - F| = |\mathcal{L}| + |Z| \);
  - 4. \( \mathcal{L} \) is laminar.
- (c) Show that at the start of any iteration of the algorithm, every arc \( a \in A - F \) has its tail in \( W \).
- (d) Prove that in each iteration, there must exist some \( v \in W \) such that there are at most \( b_v - |\delta^+(v)| + 2 \) arcs coming out of \( v \) in \( A - F \). (Hint: first show that if \( |\mathcal{L}| < \sum_{a \in A - F} x_a + 2|W| \), then such a vertex in \( W \) must exist. Then design a charging argument that charges a total strictly less than \( \sum_{a \in A - F} x_a + 2|W| \) such that each \( S \in \mathcal{L} \) gets at least one unit of charge.)
- (e) Prove that the algorithm runs in polynomial time and produces the desired output.

### 11.5 The minimum k-edge-connected subgraph problem takes as input an undirected graph \( G = (V, E) \) and a positive integer \( k \). The goal is to find the smallest set of edges \( F \subseteq E \) such that there are at least \( k \) edge-disjoint paths between each pair of vertices.

Consider the following linear programming relaxation of the problem:

```
minimize \(\sum_{e \in E} x_e\)
subject to \(\sum_{e \in \delta(S)} x_e \ge k, \quad \forall S \subseteq V,\)
\( 0 \le x_e \le 1 \quad e \in E.\)
```

- (a) Prove that the linear program is indeed a relaxation of the problem.
- (b) Prove that the linear program can be solved in polynomial time.
- (c) Suppose we obtain a basic optimal solution to the LP relaxation and round up every fractional variable to 1. Prove that this gives a \( (1 + \frac{1}{k}) \)-approximation algorithm for the problem.

### 11.6 In this problem, we revisit the generalized assignment problem from Section 11.1 and give an iterated rounding algorithm for it. We consider a slight generalization of the problem in which for each machine \( i \) there can be at most \( T_i \) units of processing assigned to \( i \).

We now modify the linear programming relaxation of the problem given in Section 11.1. We let \( E \) denote a set of possible \( (i, j) \) pairs for which we can assign job \( j \) to machine \( i \). Let \( M = \{1, \dots, m\} \) be the set of machines and \( J = \{1, \dots, n\} \) be the set of jobs. Initially, \( E \) consists of all \( (i, j) \) such that \( i \in M, j \in J \) and \( p_{ij} \le T_i \). We also have a subset \( M' \subseteq M \), where initially \( M' = M \), and a subset \( J' \subseteq J \), where initially \( J' = J \). We also have a total amount of processing \( T'_i \) that can be assigned to machine \( i \in M' \),
