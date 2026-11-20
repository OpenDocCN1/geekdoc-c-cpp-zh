
![](img/d08f1a80fbb331dd1e331a465c5a9238_547_0.png)

![](img/d08f1a80fbb331dd1e331a465c5a9238_547_1.png)

Figure 10.8: Illustration of planar embeddings of planar graphs. Both graphs are planar, but only the bottom graph is outerplanar.

then compute the two entries for u. Clearly if u is included in the independent set for T_u, then v_1, ..., v_k must be excluded, so the maximum independent set for T_u including u is u plus the union of the maximum independent sets for the T_{v_i} excluding v_i; that is,

I(T_u; u) = w_u + \sum_{i=1}^k I(T_{v_i}; \emptyset).

If u is excluded from the independent set for T_u, then we have the choice for each child v_i about whether we should take the maximum independent set of T_{v_i} including v_i or excluding v_i. Since there are no edges from any T_{v_i} to T_{v_j} for i \neq j, the decision for T_{v_i} can be made independently from that for T_{v_j}, and we can choose either possibility; we simply pick the set of largest weight for each v_i, and this gives the maximum independent set for T_u excluding u. Thus I(T_u; \emptyset) = \sum_{i=1}^k \max(I(T_{v_i}; v_i), I(T_{v_i}; \emptyset)). Once we have computed both entries for the root vertex r, we take the entry that has largest weight, and this gives the maximum independent set for the entire tree.

Trees are a very restricted class of graphs; we would like to be able to devise good algorithms for larger classes of graphs. In this section, we will show that for planar graphs, it is possible to get a polynomial-time approximation scheme for the maximum independent set problem. Planar graphs are graphs which can be drawn in the Euclidean plane without crossing edges. More precisely, we correspond each vertex of the graph to some Euclidean point in the plane, and each edge (i, j) of the graph to a curve in the plane joining the points corresponding to i and j. The graph is planar if it is possible to do this such that no two curves corresponding to edges intersect. The mapping of the graph G to points and curves is called a planar embedding for planar graphs G. A graph G is outerplanar if it has a planar embedding such that all the vertices lie on the exterior face of the embedding; roughly speaking they are all on the "outside" of the drawing of the graph. See Figure 10.8 for examples of planar and outerplanar graphs.

To obtain the PTAS for planar graphs, we will need to define the concept of a k-outerplanar graph. Given a planar embedding of a graph G, we say that all the vertices on the exterior face are level 1 vertices of the graph. Then in general the level i vertices of the graph are all the vertices on the exterior face of the same planar embedding of G after removing all levels 1, ..., i - 1 vertices and incident edges. A graph G is k-outerplanar if there exists a planar embedding of G such that all the vertices of the graph are level k or less; see Figure 10.9 for examples of k-outerplanar graphs. It is possible to determine whether a graph G is k-outerplanar in time polynomial in k and n, but the proof of this is outside the scope of this book.

![](img/d08f1a80fbb331dd1e331a465c5a9238_548_0.png)

**Figure 10.9:** A 2-outerplanar graph and a 3-outerplanar graph. The levels of the vertices in the 2-outerplanar graph are labelled.

The central theorem we will need to prove the PTAS for planar graphs is the following.

**Theorem 10.10:** There is a dynamic programming algorithm for finding the maximum independent set in k-outerplanar graphs with running time \(O(2^{2(k)n^2})\).

The key to proving this theorem is to show that k-outerplanar graphs can be decomposed into a tree-like structure, so that we can run a dynamic programming algorithm similar to the one given above for trees.

Given the theorem, it is relatively simple to obtain the approximation scheme.

**Theorem 10.11:** There is a polynomial-time approximation scheme for the maximum independent set problem in planar graphs running in time \(O(2^{O(1/\epsilon)}n^2)\).

Proof. Given a planar graph G with a planar embedding of G, we let L_i denote all the level i vertices of G. Observe that by the definition of level, it cannot be the case that an edge has endpoints that differ in level by two or more, since then in the embedding the curve corresponding to the edge would intersect the curves corresponding to edges connecting intermediate level vertices.

If we want a \((1 - \epsilon)\)-approximation algorithm, let k be the smallest positive integer such that \(1/k \le \epsilon\). Let S_i be the set of all vertices whose level is (i mod k), for i = 0, ..., k - 1. Now consider the graphs G_i induced on all vertices except those in S_i; that is, G_i = G[V - S_i]. For each i = 0, ..., k - 1, by removing all the vertices in S_i and edges incident on it, we obtain a graph \( G_i \) for which each connected component is a \( k \)-outerplanar graph. For instance, in \( G_0 \), we remove vertices from levels \( k, 2k, 3k \), and so on. Thus the vertices in \( L_1, \dots, L_{k-1} \) are disconnected from all other vertices in \( G_i \), and these form a \( k \)-outerplanar graph. Similarly, the vertices in \( L_{k+1}, \dots, L_{2k-1} \) are also disconnected from other vertices in \( G_i \), and these also form a \( k \)-outerplanar graph, and so on. We use the algorithm of Theorem 10.10 to find a maximum independent set for each connected component of \( G_i \) separately, and the union of these independent sets gives a maximum independent set \( X_i \) for \( G_i \). The running time is \( O(2^{O(1/\epsilon)}n^2) \). Note that any independent set \( X_i \) for \( G_i \) is also independent for the original graph \( G \). Then we return as our solution the independent set \( X_i \) whose weight is the largest.

Let \( O \) be a maximum independent set for \( G \), so that \( w(O) = \text{OPT} \). We observe that since the \( S_i \) partition all the vertices in \( V \) into \( k \) sets, there exists some \( j \) such that \( w(O \cap S_j) \le w(O)/k \). Since \( O - S_j \) is an independent set for \( G_j \), the weight of the independent set \( X_j \) found by the algorithm for \( G_j \) must be at least

\( w(O - S_j) = w(O) - w(O \cap S_j) \ge \left( 1 - \frac{1}{k} \right) w(O) \ge (1 - \epsilon) \text{OPT} \).

Thus the algorithm will return a solution of weight at least \( (1 - \epsilon) \text{OPT} \) in \( O(2^{O(1/\epsilon)}n^2) \) time. \(\square\)

We now turn to the proof of Theorem 10.10. To do this, we shall introduce another concept, called the _treewidth_ of a graph. The treewidth of a graph in some sense measures how close the graph is to being a tree. Our proof agenda then will be to show that any graph with treewidth \( t \) has a dynamic programming algorithm to solve the maximum independent set problem in time exponential in \( t \) but polynomial in \( n \), and to show that \( k \)-outerplanar graphs have treewidth at most \( 3k + 2 \).

Given an undirected graph \( G = (V, E) \), a _tree decomposition_ of \( G \) is a spanning tree \( T \) on a new set of nodes \( V' \), where each \( i \in V' \) corresponds to a subset \( X_i \) of vertices of \( V \). The tree decomposition has the following three properties:

- 1. For every vertex \( u \in V \), there is some \( i \in V' \) such that \( u \in X_i \);
- 2. For every edge \( (u, v) \in E \), there is some \( i \in V' \) such that both \( u, v \in X_i \); and
- 3. For \( i, j, k \in V' \), if \( j \) lies on the path in \( T \) from \( i \) to \( k \), then \( X_i \cap X_k \subseteq X_j \).

As an example, suppose that the original graph \( G \) is itself a tree. Then we can make a tree decomposition of \( G \) by creating a node \( i_u \) in \( V' \) for each node \( u \in V \) and a node \( i_e \) for each edge \( e \in E \). The tree \( T \) will have edges \( (i_u, i_e) \) for all \( u \in V \) and \( e \in E \) such that \( u \) is an endpoint of \( e \); note that this gives a tree since \( G \) itself is a tree. The node \( i_u \in V' \) will have corresponding subset \( X_{i_u} = \{u\} \), and the node \( i_e \in V' \) for edge \( e = (u, v) \in E \) will have corresponding subset \( X_{i_e} = \{u, v\} \). It can then be seen that this decomposition obeys all three properties of a tree decomposition. See Figure 10.10 for an example of a tree decomposition of a graph.

The _treewidth_ of a tree decomposition of \( G \) is the maximum over all \( i \in V' \) of \( |X_i| - 1 \), and the treewidth of a graph \( G \) is the minimum treewidth over all tree decompositions of \( G \). One might wonder about the \(-1\) term in the definition, but note that given the tree decomposition of a tree given above, this definition yields that trees have a treewidth of 1; since the second property of tree decomposition requires that each edge of the graph have both endpoints in some subset of the decomposition, no smaller treewidth is possible unless the graph has no edges.
