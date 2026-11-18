$x$ in $G$ and any vertex $y$ in $H$. The complete graph with $n$ vertices is denoted by $K_n$. The path and cycle with $n$ vertices of length $n-1$, respectively, of length $n$, is denoted by $P_n$, respectively, $C_n$. Let $G = (V, E)$ be a graph. For a vertex $v \in V$ we write $N(v)$ for the set of its neighbors in $G$. A universal vertex $v$ is one such that $N(v) \cup \{v\} = V$. For a subset $U \subseteq V$ we write $G[U]$ for the subgraph of $G$ induced by $U$ and $G - U$ for the graph $G[V - U]$; for a vertex $v$ we write $G - v$ rather than $G[V \setminus \{v\}]$.

(A connected or not) graph is a block graph if each of its maximal 2-connected components, i.e., its blocks, is a clique. A chordal graph is one in which every cycle $C_\ell$ of length $\ell \ge 4$ has a chord. A diamond is the complete graph on four vertices minus an edge. It is well-known (and easy to see) that block graphs are exactly the chordal graphs without induced diamond.

**Proposition 1 (Folklore).** A graph is a block graph if and only if it is a diamond-free chordal graph.

Here, given a graph $F$, a graph is said to be $F$-free if it has no induced subgraph isomorphic to $F$. For a set of graphs $\mathcal{F}$, a graph is said to be $\mathcal{F}$-free if it is $F$-free for each $F \in \mathcal{F}$.

A graph $G$ is called distance-hereditary if for all vertices $u, v \in V(G)$ any induced path between $u$ and $v$ is a shortest path. A graph $G$ is called ptolemaic if, in any connected component of $G$, every four vertices satisfy the so-called ptolemaic inequality (cf. [8]).

# Proposition 2 (Folklore).

+   (i) Ptolemaic graphs, gem-free chordal graphs, and $C_4$-free distance-hereditary graphs coincide.

+   (ii) Distance-hereditary graphs are exactly the graphs without induced house, hole, domino, gem.

Here, a house is a 5-cycle with exactly one chord, a hole is an induced cycle $C_\ell$ of length $\ell \ge 5$, a domino is a 6-cycle with exactly one long chord, and a gem is the join $P_1 * K_1$.

Another graph class that will be important in our discussion is the class of $P_4$-free graphs, or cographs. Clearly, by Proposition 2, cographs are distance-hereditary, and we will often use the following well known fact.

**Proposition 3 (Folklore).** Any connected cograph $G$ with at least two vertices is the join $G = G_1 * G_2$ of two smaller cographs $G_1$ and $G_2$.

For graph classes not defined here see, for example, [1, 2, 5].

# Probe complete graphs and probe block graphs

A split graph is one whose vertex set can be partitioned into a clique and an independent set. It is well-known that split graphs are exactly the chordal graphs without induced $2K_2$.