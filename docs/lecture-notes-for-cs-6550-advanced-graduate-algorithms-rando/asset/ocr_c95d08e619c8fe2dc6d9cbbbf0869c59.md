If we set \(z_{ij} = \arcsin(x_{ij}) - x_{ij}\), then it is equivalent to show that

\[ \frac{2}{\pi} \sum_{i,j} a_{ij} z_{ij} \ge 0. \]

This follows since \(Z = (z_{ij}) \succeq 0\) by Corollary 6.15 and thus \(\sum_{i,j} a_{ij} z_{ij} \ge 0\) by Corollary 6.14 since \(A \succeq 0\).

# 6.4 Finding a correlation clustering

In this section, we show that semidefinite programming can be used to obtain a good *correlation clustering* in an undirected graph. In this problem we are given an undirected graph in which each edge \((i,j) \in E\) is given two nonnegative weights, \(w_{ij}^+ \ge 0\) and \(w_{ij}^- \ge 0\). The goal is to *cluster* the vertices into sets of similar vertices; the degree to which \(i\) and \(j\) are similar is given by \(w_{ij}^+\) and the degree to which they are different is given by \(w_{ij}^-\). We represent a clustering of the vertices by a partition \(\mathcal{S}\) of the vertex set into non-empty subsets. Let \(\delta(\mathcal{S})\) be the set of edges that have endpoints in different sets of the partition, and let \(E(\mathcal{S})\) be the set of edges that have both endpoints in the same part of the partition. Then the goal of the problem is to find a partition \(\mathcal{S}\) that maximizes the total \(w^+\) weight of edges inside the sets of the partition plus the total \(w^-\) weight of edges between sets of the partition; in other words, we find \(\mathcal{S}\) to maximize

```
\[ \sum_{(i,j) \in E(\mathcal{S})} w_{ij}^+ + \sum_{(i,j) \in \delta(\mathcal{S})} w_{ij}^-. \]
```

Observe that it is easy to get a \(\frac{1}{2}\)-approximation algorithm for this problem. If we put all the vertices into a single cluster (that is, \(\mathcal{S} = \{V\}\)), then the value of this solution is \(\sum_{(i,j) \in E} w_{ij}^+\). If we make each vertex its own cluster (that is, \(\mathcal{S} = \{\{i\} : i \in V\}\)), then the value of this solution is \(\sum_{(i,j) \in E} w_{ij}^-\). Since OPT \(\le \sum_{(i,j) \in E} (w_{ij}^+ + w_{ij}^-)\), at least one of these two solutions has a value of at least \(\frac{1}{2}\) OPT.

We now show that we can obtain a \(\frac{3}{4}\)-approximation algorithm by using semidefinite programming. Here we model the problem as follows. Let \(e_k\) be the \(k\)th unit vector; that is, it has a one in the \(k\)th coordinate and zeros elsewhere. We will have a vector \(x_i\) for each vertex \(i \in V\); we set \(x_i = e_k\) if \(i\) is in the \(k\)th cluster. The model of the problem then becomes

```
maximize \(\sum_{(i,j) \in E} \left( w_{ij}^+(x_i \cdot x_j) + w_{ij}^-(1 - x_i \cdot x_j) \right)\)
subject to
\(x_i \in \{e_1, \dots, e_n\}, \quad \forall i,\)
```

since \(e_k \cdot e_l = 1\) if \(k=l\) and 0 otherwise. We can then relax this model to the following vector program:

```
maximize \(\sum_{(i,j) \in E} \left( w_{ij}^+(v_i \cdot v_j) + w_{ij}^-(1 - v_i \cdot v_j) \right)\) (6.7)
subject to
\(v_i \cdot v_i = 1, \quad \forall i,\)
\(v_i \cdot v_j \ge 0, \quad \forall i,j,\)
\(v_i \in \Re^n, \quad \forall i.\)
```