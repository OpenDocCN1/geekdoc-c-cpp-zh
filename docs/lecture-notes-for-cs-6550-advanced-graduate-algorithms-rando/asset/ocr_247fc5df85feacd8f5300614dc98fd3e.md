# 4.1 Introduction

In this lecture we'll use the coupling method to get a priori bounds on the mixing time of various Markov chains. Our first example generates a random spanning tree. We then introduce the path coupling framework which simplifies our work. Finally, we apply path coupling to analyze a Markov chain for generating a random k-colorings of a graph.

# 4.2 Random Spanning Trees

# 4.2.1 Introduction

Given an undirected graph G = (V, E) we are interested in generating a spanning tree of G uniformly at random. A spanning tree is a subset S \subset E such that |S| = |V| - 1 and S contains no cycles, thus S has a unique path between every pair of vertices. Let \Omega(G) denote the set of spanning trees of G.

It is convenient to transform G to a directed graph \vec{G}, and look at arborescences of G. From G, we form \vec{G} by replacing each edge (u, v) by a pair of anti-parallel edges \vec{uv} and \vec{vu}. An arborescence rooted at a vertex r of a directed graph S is a subset S of edges, such that |S| = |V| - 1 and every vertex, except r, has exactly one edge directed away from it, thus S forms a tree rooted at r and all edges pointing towards r. Let \Omega_r(\vec{G}) denote the arborescences rooted at r.

It suffices to consider arborescences rooted at any vertex.

Lemma 4.1 For G = (V, E), r \in V, there is a bijection between \Omega(G) and \Omega_r(\vec{G}).

Proof: For a spanning tree S, form its associated arborescence by simply pointing all edges towards r (observe there is a unique way of doing this). For the reverse direction, given