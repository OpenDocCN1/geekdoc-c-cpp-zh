to how far is their cost from the least possible one. If it can be shown that the cost of the returned solution is always less than \(k\) times the least possible cost, for some real number \(k > 1\), the heuristic is called a \(k\)-approximation algorithm. The data consist of weights assigned to the edges of a finite complete graph, and the objective is to find a Hamiltonian cycle, a cycle passing through all the vertices, of the graph while having the minimum total weight. \(c(A)\) denotes the total cost of the edges in the subset \(A \subseteq E\) :

\(c(A) = \sum_{(u,v) \in A} c(u,v)\) (3.1)

In many practical situations, the most costly way to go from a place \(u\) to a place \(w\) is to go directly, with no intermediate steps. The cost function \(c\) satisfies the triangle inequality if for all the vertices, \(u, v, w \in V\)

\(c(u,w) \le c(u,v) + c(v,w)\) (3.2)

This triangle inequality is satisfied in many applications, not all, it depends on the chosen cost. In this case, the minimum spanning tree can be used to create a tour whose cost is no more than twice of the minimum tree weight, as long as the cost function satisfies the triangle inequality. The pseudo-code of the TSP approach can be presented in Algorithm 2.

Lines 1 to 5 in Procedure MST-PRIM of Algorithm 2 set the key of each vertex to \(\infty\) (except for the root \(r\), whose key is set to 0 so that it will be the first vertex processed), set the parent of each vertex to NULL and initialize the min-priority queue \(Q\) to contain all the vertices. The algorithm maintains the following three-part loop invariant. Prior to each iteration of the while loop of lines 6 to 11 [17].

+   1. \(A = \{(v, v, \pi) : v \in V - \{r\} - Q\}\).

+   2. The vertices already placed into the minimum spanning tree are those in \(V - Q\).

+   3. For all vertices \(v \in Q\), if \(v.\pi \neq NULL\), then \(v.key < \infty\) and \(v.key\) is the weight of a light edge \((v, v, \pi)\) connecting \(v\) to some vertex, already placed into the minimum spanning tree.

Line 7 in the procedure identifies a vertex \(u \in Q\) incident on a light edge that crosses the cut \((V - Q, Q)\). Removing \(u\) from the set \(Q\) adds it to the set \(V - Q\) of vertices in the tree, thus adding \((u, u.\pi)\) to \(A\). The for loop of lines 8 to 11 updates the \(key\) and \(\pi\) attributes of every vertex \(v\) adjacent to \(u\) but not in the tree, thereby maintaining the third part of the loop invariant.

A generalization of the TSP is the **dynamic traveling repairman problem (DTRP)** for dynamic systems [45]. In the DTRP approach, customers are arising dynamically and randomly in a bounded region \(R\) and when customers arrive, they wait for the repairman to visit their location and offer a service