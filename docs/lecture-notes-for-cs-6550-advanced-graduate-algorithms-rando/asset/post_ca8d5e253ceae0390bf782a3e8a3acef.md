
(c) A cycle is *semidisjoint* if at most one vertex of the cycle has degree greater than 2. Show that if every vertex of $G$ has degree at least 2 and $G$ contains no semidisjoint cycles, then for any minimal feedback vertex set $F$, $\sum_{v \in F} (d(v) - 1) \le 2g(S)$.

(d) Give a primal-dual algorithm for the problem based on the formulation above and prove that it is a 2-approximation algorithm (Hint: The algorithm will need to increase a different dual variable if the graph contains a semidisjoint cycle).

## 14.5

Consider the *prize-collecting generalized Steiner tree problem*. In this problem, we are given an undirected graph $G = (V, E)$ with nonnegative costs $c_e \ge 0$ on $e \in E$. We are also given $k$ source-sink pairs $s_i$-$t_i$, and a penalty $\pi_i \ge 0$ for each source-sink pair. We want to find a set of edges $F \subseteq E$ that minimizes the total cost of the edges in $F$ plus the sum of the penalties of the $s_i$-$t_i$ pairs that are not connected in $(V, F)$.

(a) Give an integer programming formulation of the problem with variables $y_e \in \{0, 1\}$ that indicate whether the pair $s_i$ and $t_i$ are connected in the solution. Using a linear programming relaxation of this formulation, give a randomized rounding $(1 - e^{-1/2})^{-1}$-approximation algorithm for the problem, where $(1 - e^{-1/2})^{-1} \approx 2.54$.

(b) Let $\mathcal{X}$ be a collection of subsets of vertices. Let $\mathcal{S}_i$ be the collection of all sets $S$ such that $|S \cap \{s_i, t_i\}| = 1$. We give another integer programming formulation of the problem. In our formulation, we will have 0-1 variables $z_\chi$, where $z_\chi = 1$ for $\mathcal{X}$ containing all sets $S$ such that we have selected no edge in $\delta(S)$. Let $\pi(\mathcal{X})$ be the sum of all penalties $\pi_i$ such that there exists some $S \in \mathcal{S}_i$ that is also in $\mathcal{X}$; that is, $\pi(\mathcal{X}) = \sum_{1 \le i \le k: \mathcal{X} \cap \mathcal{S}_i \neq \emptyset} \pi_i$.

Then our formulation is

minimize $\sum_{e \in E} c_e x_e + \sum_{\mathcal{X}} \pi(\mathcal{X}) z_\mathcal{X}$
subject to $\sum_{e \in \delta(S)} x_e + \sum_{\mathcal{X}: S \in \mathcal{X}} z_\mathcal{X} \ge 1, \quad \forall S \subseteq V,$
$x_e \in \{0, 1\}, \quad \forall e \in E,$
$z_\mathcal{X} \in \{0, 1\}, \quad \forall \mathcal{X}.$

Prove that this formulation models the prize-collecting generalized Steiner tree problem.

(c) Give a primal-dual 3-approximation algorithm for the prize-collecting generalized Steiner tree problem using the linear programming relaxation of the integer program above. For an easier variant of this problem, you do not need to explain how to detect in polynomial time when the dual constraint corresponding to the variables $z_\chi$ becomes tight.

## Chapter Notes

The prize-collecting Steiner tree algorithm of Section 14.1 is due to Goemans and Williamson [138].

The first 2-approximation algorithms for the feedback vertex set problem in undirected graphs are due to Becker and Geiger [41] and Bafna, Berman, and Fujito [29], and were stated in terms of the local ratio technique. These algorithms were translated into primal-dual approximation algorithms by Chudak, Goemans, Hochbaum, and Williamson [74]; Exercise 14.4 is from this paper. The algorithm given in Section 14.2 is based on another primal-dual 2-approximation algorithm for the problem due to Fujito [117].

The result of Exercise 14.1 is implicit in Goemans and Williamson [138], but made explicit independently by Blum, Ravi, and Vempala [51] and Goemans and Kleinberg [131]. The 5-approximation algorithm for the k-MST problem in Exercise 14.2 was first given by Garg [125]; the use of Lagrangian relaxation for the problem was made explicit by Chudak, Roughgarden, and Williamson [75]. The equivalence of the two prize-collecting Steiner tree formulations given in Exercise 14.3 is found in Williamson [287]. The prize-collecting generalized Steiner tree problem in Exercise 14.5 is defined by Hajijaghayi and Jain [154]; the two algorithms in the exercise are also from this paper.

## CHAPTER 15

### Further uses of cuts and metrics

In Section 8.5, we introduced the idea of approximating one kind of metric with another one; namely, we looked at the idea of approximating a general metric with a tree metric. Here we will consider approximating a general metric with another metric more general than a tree metric, namely an \(\ell_1\)-embeddable metric. We show that we can approximate any metric \((V, d)\) with an \(\ell_1\)-embeddable metric with distortion \(O(\log n)\), where \(n = |V|\). The \(\ell_1\)-embeddable metrics have a particularly close connection to cuts; we show that any such metric is a convex combination of the cut semimetrics we discussed at the beginning of Chapter 8. We show that the low distortion embeddings into \(\ell_1\)-embeddable metrics have applications to cut problems by giving an approximation algorithm for the sparsest cut problem.

In Section 15.2, we give an algorithm that finds a packing of trees called cut-trees into a graph; this packing allows us to solve a particular routing problem. In the subsequent section, we show that the cut-tree packing can be used in a way analogous to the probabilistic approximation of metrics by tree metrics in Section 8.5. In that section, we showed that given an algorithm to solve a problem on a tree metric, we could provide an approximate solution for the problem in a general metric with only an additional factor of \(O(\log n)\) in the performance guarantee. Here we show that given an algorithm to solve a cut problem on trees, we can use a cut-tree packing to find a cut in general graphs with only an additional factor of \(O(\log n)\) in the performance guarantee. We will see that the two results are intimately related. We use the algorithm to give an \(O(\log n)\)-approximation algorithm for the minimum bisection problem introduced in Section 8.4.

Finally, in Section 15.4, we return to a special case of the sparsest cut problem called the uniform sparsest cut problem, and we show how using a vector programming relaxation leads to an \(O(\sqrt{\log n})\)-approximation algorithm for the problem.

### 15.1 Low distortion embeddings and the sparsest cut problem

In Section 8.5, we considered the idea of approximating a metric with a tree metric. Here we will consider approximating a general metric with another metric more general than a tree metric, namely an \(\ell_1\)-embeddable metric. Recall that if \(x \in \Re^m\) and \(x^i\) is the \(i\)th component of the vector \(x\) then \(\|x\|_1 = \sum_{i=1}^m |x^i|\).

**Definition 15.1:** A metric $(V, d)$ is an $\ell_1$-embeddable metric (or embeds isometrically into $\ell_1$) if there exists a function $f : V \rightarrow \Re^m$ for some $m$ such that $d_{uv} = \|f(u) - f(v)\|_1$ for all $u, v \in V$.

The function $f$ is called the *embedding* of the metric into $\ell_1$. It is not too hard to show that any tree metric is an $\ell_1$-embeddable metric, and that the converse is not true; we leave this as an exercise to the reader (Exercise 15.1).

The $\ell_1$-embeddable metrics are very closely related to cuts. We will show that any $\ell_1$ metric $(V, d)$ is a weighted sum of cuts of the vertex set $V$. To be clearer about we mean, let $\chi_{\delta(S)}(u, v)$ be an indicator function for whether an edge $(u, v)$ is in the cut $S$; that is, $\chi_{\delta(S)}(u, v) = 1$ if exactly one of $u, v$ is in $S$ and is 0 otherwise. Then we can show the following.

**Lemma 15.2:** Let $(V, d)$ be an $\ell_1$-embeddable metric, and let $f : V \rightarrow \Re^m$ be the associated embedding. Then there exist $\lambda_S \ge 0$ for all $S \subseteq V$ such that for all $u, v \in V$,

\(\|f(u) - f(v)\|_1 = \sum_{S \subseteq V} \lambda_S \chi_{\delta(S)}(u, v).\)

Furthermore, at most $mn$ of the $\lambda_S$ are nonzero, and the $\lambda_S$ can be computed in polynomial time.

*Proof.* We start by considering the simple case that $f$ embeds $V$ into one dimension and $V = \{1, 2, \dots, n\}$; i.e. $f : \{1, \dots, n\} \rightarrow \Re$. Let $x_i = f(i)$, and assume without loss of generality that $x_1 \le x_2 \le \cdots \le x_n$. Then we consider cuts $\{1\}, \{1, 2\}, \dots, \{1, 2, \dots, n-1\}$, and let $\lambda_{\{1\}} = x_2 - x_1, \lambda_{\{1, 2\}} = x_3 - x_2, \dots, \lambda_{\{1, 2, \dots, n-1\}} = x_n - x_{n-1}$. Then observe that for any $i, j \in V$, where $i < j$,

\(|x_i - x_j| = x_j - x_i = \sum_{k=i}^{j-1} \lambda_{\{1, \dots, k\}} = \sum_{S \subseteq V} \lambda_S \chi_{\delta(S)}(i, j).\)

For embeddings $f$ into $m > 1$ dimensions, we generate the cuts and $\lambda_S$ in each dimension using the process above in the one-dimensional case; i.e. we sort the vertices by the value of their component in that dimension, consider cuts $S$ of the first $i$ points ordered in that dimension, and set $\lambda_S$ to be the distance in that dimension between the $(i+1)$st and $i$th points. Then certainly at most $mn$ of the $\lambda_S$ are nonzero. If $x_u = f(u)$, and $x_u^i$ is the $i$th coordinate of $x_u$, and $\lambda_S^i$ are the $\lambda$ generated in the process for dimension $i$, we showed above that for any $u, v \in V$, $|x_u^i - x_v^i| = \sum_{S \subseteq V} \lambda_S^i \chi_{\delta(S)}(u, v)$. Then we get that

\(\|f(u) - f(v)\|_1 = \sum_{i=1}^m |x_u^i - x_v^i| = \sum_{i=1}^m \sum_{S \subseteq V} \lambda_S^i \chi_{\delta(S)}(u, v) = \sum_{S \subseteq V} \lambda_S \chi_{\delta(S)}(u, v),\)

as desired. Clearly the $\lambda_S$ can be computed in polynomial time.

Not every metric is $\ell_1$-embeddable, but we will show that every metric is in some sense not too far from an $\ell_1$-embeddable metric. Consider the following definition.

**Definition 15.3:** A metric $(V, d)$ embeds into $\ell_1$ with distortion $\alpha$ if there exists a function $f : V \rightarrow \Re^m$ for some $m$ and $r$ such that

\(r \cdot d_{uv} \le \|f(u) - f(v)\|_1 \le r\alpha \cdot d_{uv}\)

for all $u, v \in V$.
