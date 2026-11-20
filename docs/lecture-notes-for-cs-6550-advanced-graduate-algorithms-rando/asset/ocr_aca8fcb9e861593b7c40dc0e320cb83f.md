# Idea! Contract until 2 vertices remain.

The last 2 vertices v & w correspond to a cut (S, S_bar) in the original graph G.

# Which edges to contract?

Fix a cut (S, S_bar) in G.

Don't want to choose edges e in delta(S) to contract.

If |delta(S)| is min size, then it's small

So choose a random edge from E.

# Karger's min-cut algorithm:

Let G = (V, E) be the input graph.

Repeat until |V| = 2:

+   1. Choose an edge e=(v,w) uniformly at random from E.

+   2. Set G = G/e.

Output the cut corresponding to the final 2 vertices.