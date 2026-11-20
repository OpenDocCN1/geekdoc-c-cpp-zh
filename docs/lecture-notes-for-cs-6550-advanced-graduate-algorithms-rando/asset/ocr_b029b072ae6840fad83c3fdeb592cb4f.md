an arborescence, simply remove the orientations and the resulting undirected edges form a spanning tree.

# 4.2.2 Markov chains

For simplicity, let us assume G is a d-regular graph.

Here is a simple Markov chain $\mathcal{MC}$ on the set of all arborescences $\Omega(\vec{G}) = \bigcup_{v \in V} \Omega_v(\vec{G})$. From $X_t \in \Omega(\vec{G})$ with root u,

+   Choose a random neighbor v of u.

+   Let $\vec{vw}$ denote the unique edge oriented away from v in X_t. Set

```
$X' = X_t \setminus \vec{vw} \bigcup \vec{uv}$.
```

Thus, X' is an arborescence rooted at v.

+   Let

```
$X_{t+1} = \begin{cases} X' & \text{with probability } 1/2 \\ X_t & \text{otherwise.} \end{cases}$
```

Since the graph is regular, the chain is symmetric. The “self-loop” probability of 1/2 (i.e., staying at the same state) ensures the chain is aperiodic. Therefore, the chain is ergodic and the unique stationary distribution is uniformly distributed over $\Omega(\vec{G})$.

The above chain was originally analyzed by Broder and Aldous. Propp and Wilson [5] introduced a slight variant of the above chain which we’ll use.

Given a root $r \in V$, the following chain $\mathcal{MC}_r$ has state space $\Omega_r(\vec{G})$. From $Y_t \in \Omega_r(\vec{G})$,

+   Run the chain $\mathcal{MC}$ with initial state $X_0 = Y_t$. Stop at the first time $t' > 0$ where $X_{t'} \in \Omega_r(\vec{G})$. In words, stop as soon as the root returns to r.

+   Set $Y_{t+1} = X_{t'}$.

**Exercise 4.2** For a regular graph G, prove that the stationary distribution of $\mathcal{MC}_r$ is uniformly distributed over $\Omega_r(\vec{G})$.