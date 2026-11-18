
**Proposition 4** ([4]). A graph is a split graph if and only if it is a $2K_2$-free chordal graph.

A complete split graph is a split graph $G = (V, E)$ admitting a partition $V = Q \cup S$ into clique $Q$ and independent set $S$ such that every vertex in $Q$ is adjacent to every vertex in $S$. Such a partition is also called a *complete split partition* of a split graph. Note that if the complete split graph $G = (V, E)$ is not a clique, then $G$ has exactly one complete split partition $V = Q \cup S$.

**Proposition 5** ([9]). The following statements are equivalent.

- (i) $G$ is a probe complete graph;
- (ii) $G$ is a $\{K_2 + K_1, C_4\}$-free graph;
- (iii) $G$ is a complete split graph.

Given a graph $G = (V, E)$ together with an independent set $\mathbb{N} \subseteq V$, the *enhanced graph* $G^* = (V, E^*)$ is obtained from $G$ by adding all edges between two vertices in $\mathbb{N}$ that are two vertices of an induced diamond in $G$. Partitioned probe block graphs can be characterized as follows:

**Theorem 1** ([9]). Let $G = (V, E)$ be a graph with a partition $V = \mathbb{P} \cup \mathbb{N}$, where $\mathbb{N}$ is an independent set. Then the following statements are equivalent:

- (i) $G = (\mathbb{P} \cup \mathbb{N}, E)$ is a partitioned probe block graph;
- (ii) $G$ is a ptolemaic graph and satisfies the property that the two non-adjacent vertices of any induced diamond in $G$ belong to $\mathbb{N}$;
- (iii) Every block $B$ of $G$ is a complete split graph with $B = (B \cap \mathbb{P}) \cup (B \cap \mathbb{N})$ a complete split partition;
- (iv) $G^*$ is a block graph.

Note that condition (ii) in Theorem 1 above can be equivalently stated using three partitioned induced forbidden diamonds (cf. [9]). Probe block graphs can be characterized as follows; see Fig. 1 for the graphs $F_1, F_2$ and $F_3$.

**Theorem 2** ([9]). The following statements are equivalent for any graph $G$:

- (i) $G$ is a probe block graph;
- (ii) $G$ is an $\{F_1, F_2, F_3\}$-free ptolemaic graph;
- (iii) $G$ is an $\{F_2, F_3\}$-free graph in which every block is a probe complete graph.

![](img/207b1156b3e1975e9436d1783250becc_57_0.png)

Fig. 1: Forbidden induced subgraphs for unpartitioned probe block graphs.

**Theorem 3** ([9]). Partitioned and unpartitioned probe block graphs can be recognized in linear time.

Condition (ii) in Theorem 2 above can be interpreted as follows: The block structure is described by forbidding $F_1$, the gluing conditions for the blocks are given by forbidding $F_2$ and $F_3$.

## 3 2-probe complete graphs

For fixed k, it was shown in [3] that, by a non-constructive proof, k-probe complete graphs can be characterized by at most $2^{k+1} + 1$ obstructions, and that k-probe complete graphs can be recognized in cubic time. Here, in Theorem 4 below, we give the complete list of five obstructions for 2-probe complete graphs, and provide a second characterization of 2-probe complete graphs. These results imply a linear time recognition algorithm for 2-probe complete graphs, and are important when discussing 2-probe block graphs later.

**Definition 1.** A Graph $G = (V, E)$ is called a (Q, X, Y, Z)-graph, written $G = (Q, X, Y, Z)$, if V can be partitioned into disjoint (possibly empty) subsets Q, X, Y and Z such that

- Q is a clique and $X \cup Z$, $Y \cup Z$ are independent sets,
- every vertex in Q is adjacent to every vertex in $X \cup Y \cup Z$,
- every vertex in X is adjacent to every vertex in Y.

Note that if $X = \emptyset$ or $Y = \emptyset$, or $Z = \emptyset$ and $|X| \le 1$ or $|Y| \le 1$, then a (Q, X, Y, Z)-graph is a complete split graph.

**Theorem 4.** The following statements are equivalent for any graph $G$:

- (i) $G$ is a 2-probe complete graph;
- (ii) $G$ is $\{P_4, 2K_2, K_3 + K_1, (K_2 + K_1) * 2K_1, C_4 * 2K_1\}$-free;
- (iii) $G$ is a (Q, X, Y, Z)-graph.

Due to the limitation of space, we omit the proof of Theorem 4.

**Corollary 1.** 2-probe block graphs are distance-hereditary.

Proof. A slightly stronger statement holds. Each block of a 2-probe block graph is clearly a 2-probe complete graph. By Theorem 4, each block of a 2-probe block graph is therefore a cograph.

Partitioned 2-probe complete graphs can be described as follows. It follows immediately from definition that if $G = (P, N_1, N_2, E)$ is a partitioned 2-probe complete graph, then $G$ is a (Q, X, Y, Z)-graph with $Q = P$, $Z = N_1 \cap N_2$, $X = N_1 \setminus Z$, and $Y = N_2 \setminus Z$. Thus, we have:

**Theorem 5.** Let $G = (V, E)$ be a graph with two independent sets $N_1, N_2$ and $P = V \setminus (N_1 \cup N_2)$. Then $G = (P, N_1, N_2, E)$ is a partitioned 2-probe complete graph if and only if $G$ is a (Q, X, Y, Z)-graph such that $N_1 = X \cup Z$ and $N_2 = Y \cup Z$.

The following fact on (Q, X, Y, Z)-graphs follows immediately from definition, and will be used later on.

**Proposition 6.** A graph $G$ is a (Q, X, Y, Z)-graph if and only if the graph obtained from $G$ by deleting all universal vertices has at most one nontrivial connected component which is a complete bipartite graph.

It follows that (Q, X, Y, Z)-graphs can be recognized in linear time. Hence, Theorems 4 and 5 imply:

**Corollary 2.** Unpartitioned and partitioned 2-probe complete graphs can be recognized in linear time.

## 4 Partitioned 2-probe block graphs

Let $G = (V, E)$ be a graph with two given independent sets $N_1, N_2 \subseteq V$. Suppose there exists a set $E' \subseteq \binom{N_1}{2} \cup \binom{N_2}{2}$ such that the graph $G = (V, E \cup E')$ is a block graph, that is, $G$ is a partitioned 2-probe block graph with respect to the given independent sets $N_1, N_2$. Then, clearly, the two non-adjacent vertices $x, y$ of any induced diamond in $G$ must belong to one of $N_1, N_2$ and $\{x, y\}$ must belong to $E'$. Similarly, any two non-adjacent vertices $x, y$ of any induced 4-cycle in $G$ must belong to one of $N_1, N_2$ and $\{x, y\}$ must belong to $E'$.

In what follows, given a graph $G = (V, E)$ together with two given independent sets $N_1, N_2$, the enhanced graph $G^* = (V, E^*)$ is obtained from $G$ by adding all edges between two vertices both in $N_1$ or both in $N_2$ that are two vertices of an induced diamond or of an induced $C_4$ in $G$.

Partitioned probe block graphs can be characterized as follows.

**Theorem 6.** Let $G = (V, E)$ be a graph with two independent sets $N_1, N_2$ and $P = V \setminus (N_1 \cup N_2)$. Then the following statements are equivalent:

- (i) $G = (P, N_1, N_2, E)$ is a partitioned 2-probe block graph;
- (ii) Every block $B$ of $G$ is a $(Q_B, X_B, Y_B, Z_B)$-graph such that $N_1 \cap B = X_B \cup Z_B$ and $N_2 \cap B = Y_B \cup Z_B$;
- (iii) The enhanced graph $G^*$ of $G$ is a block graph.

Proof. (i) $\Rightarrow$ (ii): Since every block $B$ of $G$ is contained in a block of any block embedding of $G$, $B$ is a partitioned 2-probe complete graph. Hence (ii) follows by Theorem 5.

(ii) $\Rightarrow$ (iii): Note that every diamond and every $C_4$ is contained in a block $B = (Q_B, X_B, Y_B, Z_B)$ of $G$, and the non-adjacent vertices of the diamond or $C_4$ belong to $X_B \cup Z_B$ or $Y_B \cup Z_B$. Conversely, every two non-adjacent vertices in a block $B = (Q_B, X_B, Y_B, Z_B)$ of $G$ are in $X_B \cup Z_B$ or in $Y_B \cup Z_B$, and they are contained in a diamond or a $C_4$ (as $B$ is 2-connected). Thus, by definition of $G^*$, each block of $G^*$ is a clique, that is, $G^*$ is a block graph. (iii) $\Rightarrow$ (i): This implication is obvious.

Since the blocks of a graph can be computed in linear time, and $(Q, X, Y, Z)$-graphs can be recognized in linear time, Theorem 6 (ii) implies.

**Corollary 3.** Partitioned 2-probe block graphs can be recognized in linear time.

## 5 Unpartitioned 2-probe block graphs

In this section, we characterize 2-probe block graphs in terms of their block structure and gluing conditions. The characterization reminds the one of 1-probe block graphs (Theorem 2), but it is considerably more involved. It turns out that the blocks are 2-probe complete graphs and can be described by six forbidden induced subgraphs depicted in Fig. 2, and the gluing conditions can be expressed in terms of the other sixteen forbidden induced subgraphs depicted in Fig. 3.

**Theorem 7.** The following statements are equivalent for any graph $G$:

- (i) $G$ is a 2-probe block graph;
- (ii) $G$ is $\{B_1, \dots, B_6, G_1, \dots, G_{16}\}$-free distance-hereditary graph;
- (iii) $G$ is a $\{G_1, \dots, G_{16}\}$-free graph in which every block is a 2-probe complete graph.

Due to the limitation of space, we omit the proof of Theorem 7.

![](img/207b1156b3e1975e9436d1783250becc_60_0.png)

Fig. 2: Block structure: 2-connected forbidden induced subgraphs for unpartitioned 2-probe block graphs.

## 6 A linear time recognition for unpartitioned 2-probe block graphs

Based on Theorem 7 and its proof, we describe briefly in this section how to recognize in linear time whether a given graph is a 2-probe block graph, and if so, give a partition into nonprobe sets $N_1, N_2$ and probe set $P = V \setminus (N_1 \cup N_2)$. Let $G = (V, E)$ be the input graph.
