How to find S? Every vertex \( v \in G' \) adds itself to S with probability \( p(v) \) independently (or pairwise independently). To make sure that S is an independent set: For all edges \( (v, w) \in E \), if v and w are in S, then remove the lower degree vertex from S. This idea yields the following algorithm:

```
**Algorithm 2: Parallel Algorithm for Maximal Independent Set**
**input :** A graph \( G = (V, E) \)
**output :** A maximal independent set I
1 Initialization: \( I = \emptyset, G' = G, V' = V \);
2 while \( V' \neq \emptyset \) do
  3 Set \( S = \emptyset \);
  4 for each \( v \in V' \) do
**5**
Add
v
to
S
with
probability
\(\frac{1}{2d_{G'}(v)}\)
,
where
\(d_{G'}(v)\)
is
the
degree
of
v
in
\(G'\)
;
  6 for each edge \( (v, w) \in G' \) do
    7 if \( v \in S, w \in S \) then
**8**
Drop
the
lower
degree
vertex
in
\(\{v, w\}\)
(If
tie,
pick
a
random
one);
  9 Let \( S' \) be the remaining vertices;
  10 \( I \leftarrow I \cup S', V' \leftarrow V' \setminus (\{s\} \cup N(S')), G' = \) induced subgraph on \( V' \);
11 Output I;
```

# **Lemma 7.3** Let \( G_j = (V_j, E_j) \) be the graph after round \( j \) and \( G_0 = G \). Then \( \mathbb{E}[|E_{j+1}| \, | \, E_j] < |E_j|(1 - \frac{1}{24}) \).

# **Corollary 7.4** With \( l = O(\log n) \), \( G_l = \emptyset \).

# **Proof:** [Proof of corollary 7.4]

```
\(\mathbb{E}[|E_j|] \le |E_0|(1 - \frac{1}{12})^j\)
\(\le m \exp(-\frac{j}{12})\)
\(\le 1 \quad \text{for } j > 12 \log m\)
(7.1)
```

Moreover,

```
\(\text{Pr}(E_j \neq \emptyset) = \text{Pr}(E_j \ge 1)\)
\(\le \mathbb{E}[|E_j|]\)
\(\le \frac{1}{4} \quad \text{for } j > 48 \log m\)
(7.2)
```

Thus, with probability at least 3/4, we have \( O(\log n) \) rounds. (This is an RNC algorithm for MIS.) \(\blacksquare\)

# **Proof:** [Proof of Lemma 7.3]

For \( v \in V_j \), define \( H(v) = \{w \in N_{G_j}(v) : d_{G_j}(w) > d_{G_j}(v) \} \) and \( L(v) = \{w \in N_{G_j}(v) : d_{G_j}(w) \le d_{G_j}(v) \} \), where \( N_{G_j}(v) \) denotes the neighborhood of v in the induced subgraph \( G' \).