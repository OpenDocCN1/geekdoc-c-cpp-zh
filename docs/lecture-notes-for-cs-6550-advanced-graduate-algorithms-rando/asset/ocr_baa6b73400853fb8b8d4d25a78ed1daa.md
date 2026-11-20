![](bbox=[0.36, 0.1, 0.64, 0.28])

Figure 9.4: Illustration of the terms used in the statement of Lemma 9.8. The edges in F are shown in bold. Some edges in G that are not in the tree T are shown as dotted lines; note that they are not all incident on nodes in D_k \cup D_{k-1}. The components C are the components of the tree T remaining after the edges in F are removed.

Lemma 9.8: Let k = \Delta(T), let D_k be any nonempty subset of nodes of tree T with degree k and let D_{k-1} be any subset of nodes of tree T with degree k - 1. Let F be the edges of T incident on nodes in D_k \cup D_{k-1}, and let C be the collection of |F| + 1 connected components formed by removing the edges of F from T. If each edge of graph G that connects two different components in C has at least one endpoint in D_k \cup D_{k-1}, then \Delta(T) \le OPT + 1.

Proof. See Figure 9.4 for an illustration of the terms. We use the same idea as in the proof of Theorem 2.19 to obtain a lower bound on OPT. Since any spanning tree in G will need |F| edges of G to connect the components in C, the average degree of the nodes in D_k \cup D_{k-1} in any spanning tree is at least |F|/|D_k \cup D_{k-1}|. Thus OPT \ge |F|/|D_k \cup D_{k-1}|.

We now bound |F| in order to prove the lemma. The sum of the degrees of the nodes in D_k and D_{k-1} must be |D_k|k + |D_{k-1}|(k - 1). However, this sum of degrees may double count some edges of F which have both endpoints in D_k \cup D_{k-1}. Because T is acyclic, there can be at most |D_k| + |D_{k-1}| - 1 such edges. Hence, |F| \ge |D_k|k + |D_{k-1}|(k - 1) - (|D_k| + |D_{k-1}| - 1). Thus

OPT \ge \left\lceil \frac{|D_k|k + |D_{k-1}|(k - 1) - (|D_k| + |D_{k-1}| - 1)}{|D_k| + |D_{k-1}|} \right\rceil
\ge \left\lceil k - 1 - \frac{|D_{k-1}| - 1}{|D_k| + |D_{k-1}|} \right\rceil
\ge k - 1,

implying that k = \Delta(T) \le OPT + 1.

The goal of the local search algorithm is to continue to reduce the degree of the nodes of degree \Delta(T) while trying to attain the conditions of Lemma 9.8. The algorithm works in a sequence of phases, with each phase divided into subphases. At the beginning of the phase, for the current tree T, let k = \Delta(T). At the beginning of a subphase, we let D_k be all the degree k vertices in T, let D_{k-1} be all the degree k - 1 vertices in T, let F be the edges of T incident to D_k \cup D_{k-1}, and let C be the components of T formed if F is removed from T. The goal of each phase is to make local moves to remove all nodes of degree k from the tree;