**Definition 16.4** For a tree $T$, let $V(T)$ denote the set of its vertices. For $v \in V(T)$, let $d(v)$ denote the depth of $v$ (distance from $v$ to the root $r$ of tree $T$). For example, $d(r) = 0$, and its children have depth 1. Given an execution $E$, now we define a witness tree $T(t)$ for each step $t$ of $E$ as follows.

```
Algorithm 2: Witness Tree
1 Label the root of tree $T(t)$ with event $E(t)$;
2 for $t' \leftarrow t - 1$ to 1 do
3   if $\exists$ a vertex in the current tree with label $E[i]$ such that $E[t'] \in D^+(E[i])$ then
4     Choose among all such vertices the one which has the maximum depth, and break ties arbitrarily;
5     Add $E(t')$ as a child of the vertex;
6   else
7     Do not add a vertex for $E[t']$ to tree $T(t)$;
```

**Claim 16.5** In a witness tree, the labels on all children of any vertex are distinct and independent. Besides, at each depth, an event $\mathcal{B}_i$ occurs at most once and all labels are independent.

**Proof:** When adding $\mathcal{B}_i$, if it already occurs at depth $d$, then we can add $\mathcal{B}_i$ as a child of that vertex at depth $d$ or a vertex with higher depth. Thus the labels on all children of any vertex are distinct and an event $\mathcal{B}_i$ occurs at most once at each depth.

If there is an event $\mathcal{B}_j$ at depth $d$ and $\mathcal{B}_j$ is dependent with $\mathcal{B}_i$, then we can add $\mathcal{B}_i$ as a child of the vertex at depth $d$ or a vertex with higher depth. Thus the labels on all children of any vertex are independent and all labels are independent at each level.

We say that a witness tree $T$ appears in $E$ if $T = T(t)$ for some $t$.

**Lemma 16.6** Let $T$ be a witness tree and $E$ a random execution of the algorithm. Then

\(\text{Pr}(T \text{ appears in } E) \le \prod_{v \in V(T)} \text{Pr}(\mathcal{B}_v)\)

where $\mathcal{B}_v$ denotes the event labeling node $v \in V(T)$. 

**Proof:** Fix a witness tree $T$.

Define an evaluation for $T$. In reverse BFS order, visit $v \in V(T)$ and resample their variables $\text{vbl}(\mathcal{B}_v)$ (independent of previous resamplings).

We say that $T$ was violated, if for all $v \in V(T)$, event $\mathcal{B}_v$ was violated by resampling of $\mathcal{B}_v$. Obviously,

\(\text{Pr}(T \text{ was violated}) = \prod_{v \in V(T)} \text{Pr}(\mathcal{B}_v)\)

For each variable $x_j$, image an infinite list of independent random resamplings. Then, when $x_j$ needs to be resampled, it takes the next value in this sequence, and thus the Moser-Tardos Algorithm and the evaluation both take the same value for a given variable if it has been sampled the same number of times in