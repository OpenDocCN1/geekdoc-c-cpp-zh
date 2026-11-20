Proof. Let \(X^* \subseteq V\) be an optimal bisection of \(G\). We know that in each tree \(T_i\) we have found an optimal bisection \(X_i\), so that the cost of the bisection \(X^*\) costs at least as much; in other words, \(c_{T_i}(\delta(X_i)) \le c_{T_i}(\delta(X^*))\) for all trees \(T_i\) in the packing. Then by Lemma 15.15 we have that

\(\sum_i \lambda_i c(\delta(X_i)) \le \sum_i \lambda_i c_{T_i}(\delta(X_i)).\)

By the observation above,

\(\sum_i \lambda_i c_{T_i}(\delta(X_i)) \le \sum_i \lambda_i c_{T_i}(\delta(X^*)).\)

By Lemma 15.16 applied to the optimal bisection \(X^*\), we have

\(\sum_i \lambda_i c_{T_i}(\delta(X^*)) \le O(\log n)c(\delta(X^*)) = O(\log n) \text{ OPT}.\)

Putting these together we have that

\(\sum_i \lambda_i c(\delta(X_i)) \le O(\log n) \text{ OPT}.\)

Thus a convex combination of the costs of the bisections \(c(\delta(X_i))\) is at most \(O(\log n) \text{ OPT}\), which implies that at least one of the bisections \(X_i\) must have cost at most \(O(\log n) \text{ OPT}\). Since the algorithm returns \(X_i\) minimizing \(c(\delta(X_i))\), it is an \(O(\log n)\)-approximation algorithm.

To finish off the proof, we must show how to find a minimum bisection in trees. We do this using dynamic programming.

# Lemma 15.18: There is a polynomial-time algorithm to find a minimum bisection in a tree.

Proof. We assume that we are given as input a tree \(T\) on a set of vertices \(V\) with edge weights \(c_e \ge 0\) for all \(e \in T\). The algorithm we give below will work on rooted trees where internal nodes have either one or two children. If the tree has \(\ell\) leaves, it will output the optimal cut \(S\) such that there are exactly \(\lfloor \ell/2 \rfloor\) leaves in \(S\); we will call this a *leaf bisection* of the tree. First we must show that we can transform our input into an input on which this leaf bisection algorithm will work. For any vertex \(v \in V\) that is an internal node, we create a new node \(v'\) and put it in the place of \(v\), then add an edge \((v, v')\) of infinite cost. Now the leaves of the tree are all the vertices of \(V\). We pick an arbitrary internal node as the root. For any internal node with more than two children, we create extra nodes and infinite cost edges so that each node has at most two children. See Figure 15.3 for the transformation such that all original vertices become leaves and each internal node has at most two children. Note that any solution in the modified tree that does not have infinite cost and gives a leaf bisection has a corresponding solution in the original tree of the same cost, and vice versa. For any node with \(d \ge 3\) children, we end up creating \(d-2\) new nodes. Thus overall we may create \(O(n)\) new nodes, so any algorithm for finding a leaf bisection running in time polynomial in the number of nodes will also run in time polynomial in our original input size.

We now perform dynamic programming on the rooted tree, starting with the leaves and working our way up the tree, to find a minimum leaf bisection. For each internal node \(u\) with \(k\) leaves in its subtree, we create a table with entries for each integer \(i \in [0, k]\). The table will give the minimum-cost set of edges we need to remove from \(u\)'s subtree in order to have a cut with \(u\) on one side along with \(i\) leaves, and \(k-i\) leaves on the other side of the cut. For a given internal