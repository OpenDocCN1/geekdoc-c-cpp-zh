# # Basis of Attacks: Background Knowledge of Adversary

In a social network, an individual may be identified based on the attribute values and also the relationships with other individuals [235]. Before we introduce the kinds of adversary's knowledge, we need some definitions.

**DEFINITION 15.1 Induced subgraph** Given a graph $G = (V, E)$, with node set $V$ and edge set $E$, let $S$ be a set of nodes in $V$, the induced subgraph of $G$ on $S$ is $G(S) = (S, E')$, where $E' = \{(u, v)|(u, v) \in E, u \in S, v \in S\}$.

**DEFINITION 15.2 1-neighborhood** Given a graph, $G = (V, E)$, if $(u, v) \in E$, then $u$ and $v$ are neighbors to each other. Suppose $u \in V$, let $W$ be the set of neighbors of $u$. The 1-neighborhood of $u \in V$ is the induced subgraph of $G$ on $\{u\} \cup W$.

# ## $\mathcal{H}_t$: Neighborhood Knowledge

Hay et al. [111, 110] consider a class of queries, of increasing power, which report on the local structure of the graph a target node. For example, Hay et al. [111, 110] define that

+   - $\mathcal{H}_0(x)$ returns the label of a node $x$ (in case of unlabeled social network, the nodes are not labeled, $\mathcal{H}_0(x) = \epsilon$),
+   - $\mathcal{H}_1(x)$ returns the degree of node $x$, and
+   - $\mathcal{H}_2(x)$ returns the multiset of the degrees of each neighbor of $x$.

For example, consider the node $x1$ in Figure 15.2.

```
$\mathcal{H}_0(x1) = A$
$\mathcal{H}_1(x1) = 2$
$\mathcal{H}_2(x1) = \{2, 4\}$
```

The queries can be defined iteratively, where $\mathcal{H}_t(x)$ could return the multiset of values which are the result of evaluating $\mathcal{H}_{t-1}(x)$ on the set of nodes adjacent to $x$. For example,

+   - $\mathcal{H}_t(x) = \{\mathcal{H}_{t-1}(z_1), \mathcal{H}_{t-1}(z_2), \dots, \mathcal{H}_{t-1}(z_m)\}$,

where $z_1, \dots, z_m$ are the neighbors of $x$.

# ## Subgraph Knowledge

Hay et al. [110] suggest that other than $\mathcal{H}_t$, a stronger and more realistic class of query is subgraph query, which asserts the existence of a subgraph