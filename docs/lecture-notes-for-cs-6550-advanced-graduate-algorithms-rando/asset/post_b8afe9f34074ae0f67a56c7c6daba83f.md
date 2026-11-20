
## Algorithm 8.5: Algorithm for the buy-at-bulk network design problem in a tree \( T \).

```
Set \( P_i \) to be the unique \( s_i \)-\( t_i \) path in \( T \)
Set \( c_e = \sum_{i:e \in P_i} d_i \) for all \( e \in T \)
```

problem. In this problem, we are given an undirected graph \( G = (V, E) \) with lengths \( \ell_e \ge 0 \) for each \( e \in E \). There are \( k \) source-sink pairs \( s_i \)-\( t_i \), with \( s_i, t_i \in V \), and each pair has an associated demand \( d_i \). We can purchase a capacity \( u \) on any edge at a cost of \( f(u) \) per unit distance. We assume that \( f(0) = 0 \) and that \( f \) is nondecreasing; as we purchase more capacity, the total cost does not go down. We further assume that the function \( f \) obeys economies of scale: the cost per unit of capacity does not increase as the desired capacity increases. Note that this implies that \( f \) is subadditive: \( f(u_1 + u_2) \le f(u_1) + f(u_2) \) (see Exercise 8.9 for an alternate assumption about how capacity is purchased). The goal of the problem is to find a path \( P_i \) from \( s_i \) to \( t_i \) for each \( i \) and a minimum-cost set of capacities \( c_e \) for all edges \( e \in E \) such that a multicommodity flow can be routed in the graph of non-zero capacities; that is, such that we can send \( d_i \) units of commodity \( i \) from \( s_i \) to \( t_i \) on path \( P_i \) for all \( i \) using the capacities \( c_e \). The cost of the solution is \( \sum_{e \in E} f(e)c_e \).

Observe that the problem is easy to solve in a tree metric \( T \); let \( T_{uv} \) be the length of the unique path in \( T \) between \( u \) and \( v \). Because there is only one path \( P_i \) in \( T \) between any \( s_i \) and \( t_i \), the desired capacity on a given edge in the tree is simply the sum of the demands of the commodities whose unique path uses the edge. This algorithm is summarized in Algorithm 8.5. Thus given the algorithm of the previous section which approximates general metrics \( d \) by tree metrics, a straightforward idea presents itself. Let \( d_{uv} \) be the length of the shortest path in \( G \) between \( u \) and \( v \) using lengths \( \ell_e \). Use the algorithm to probabilistically approximate \( d \) by a tree metric \( T \), then run the algorithm on the tree \( T \). There is a slight problem in that since the tree metric is over a set of vertices \( V' \supseteq V \), it is not clear how we translate a result on the tree metric \( (V', T) \) back into one on the original graph. To do this, we will use the following theorem.

## Theorem 8.19: For any tree metric \( (V', T) \) with \( V \subseteq V' \) defined by a hierarchical cut decomposition, with the vertices in \( V \) as the leaves of \( T \), we can find in polynomial time another tree metric \( (V, T') \) such that \( T_{uv} \le T'_{uv} \le 4T_{uv} \).

### Proof.

Pick any \( v \in V \) such that the parent \( w \) of \( v \) in the tree \( T \) is not in \( V \) (that is, \( w \in V' - V \)). We contract the edge \( (v, w) \), merging the subtree at \( v \) into its parent \( w \), and identify the newly merged node as \( v \). Repeat this process until every vertex in the tree is a vertex of \( V \). Finally, multiply the length of every remaining edge by four. Let \( T' \) denote the resulting tree.

Clearly \( T'_{uv} \le 4T_{uv} \) since the distance between \( u \) and \( v \) could have only decreased during the contraction of edges, and then increased by a factor of four when the edge lengths were multiplied. Now suppose that the least common ancestor of \( u \) and \( v \) in the original tree \( T \) was a node \( w \) at level \( i \) so that \( T_{uv} = 2^{i+2} - 4 \), as shown in the proof of Lemma 8.18. Then since the contraction process only moves \( u \) and \( v \) upwards in \( T \), and does not identify the nodes \( u \) and \( v \), the distance \( T'_{uv} \) in \( T' \) must be at least four times the length of the edge from \( w \) to one of its children, which is \( 4 \cdot 2^i = 2^{i+2} \). Thus \( T'_{uv} \ge T_{uv} \).

We thus obtain the following corollary from Theorem 8.17.

## Corollary 8.20: Given a distance metric \( (V, d) \), such that \( d_{uv} \ge 1 \) for all \( u \neq v, u, v \in V \), there is a randomized, polynomial-time algorithm that produces a tree metric \( (V, T') \), such that

```
Apply Corollary 8.20 to find tree metric $(V, T')$ that approximates input metric $d$
Find shortest path $P_{xy}$ in $G$ for each $(x, y) \in T'$
Let $P'_{s_i t_i}$ be unique $s_i-t_i$ path in $T'$ for all $i$
Let $P_i$ be concatenation of paths $P_{xy}$ for all $(x, y) \in P'_{s_i t_i}$ for all $i$
Set \( c_e = \sum_{i:e \in P_i} d_i \) for all \( e \in E \)
```

## Algorithm 8.6: Algorithm for the buy-at-bulk network design problem for general metrics \( d \).

for all \( u, v \in V, d_{uv} \le T'_{uv} \) and \( E[T'_{uv}] \le O(\log n)d_{uv} \).

### Proof.

By the proof of Lemma 8.18, the least common ancestor of \( u \) and \( v \) in the tree \( T \) obtained from a hierarchical cut decomposition must be on level \( \lfloor \log_2 d_{uv} \rfloor \) or higher. By the proof of Theorem 8.19, the distance \( T'_{uv} \ge 2^{i+2} \) for vertices in \( u \) and \( v \) that have their least common ancestor at level \( i \) in tree \( T \). Thus \( T'_{uv} \ge d_{uv} \). The other statements follow immediately.

Thus our algorithm now uses the algorithm of Corollary 8.20 to find a tree metric \( T' \), then uses Algorithm 8.5 to solve the buy-at-bulk problem on \( T' \). For each edge \( (x, y) \in T' \), we find a corresponding shortest path \( P_{xy} \) in our input graph \( G \). Then we output path \( P_i \) from \( s_i \) to \( t_i \) in our input metric is the concatenation of the paths \( P_{xy} \) for all edges \( (x, y) \in T' \) on the path from \( s_i \) to \( t_i \) in the tree \( T' \). Given the paths \( P_i \), we set the capacity of edge \( e \) to be the sum of the demands routed on paths that use \( e \), so that \( c_e = \sum_{i:e \in P_i} d_i \). This algorithm is summarized in Algorithm 8.6. Thus the cost of our solution is \( \sum_{e \in E} f_e(c_e) \).

We will now show in a sequence of lemmas that Algorithm 8.6 is an \( O(\log n) \)-approximation algorithm for the buy-at-bulk network design problem. We do this by relating both the cost of our algorithm's solution and the cost of an optimal solution to the cost of a solution in \( T' \). First, we give a bit of notation. Let \( P_{uv} \) denote the set of edges in a fixed shortest path from \( u \) to \( v \) in \( G \), and let \( P'_{xy} \) denote the set of edges in the unique path from \( x \) to \( y \) in \( T' \). Let \( c'_{xy} \) for edges \( (x, y) \in T' \) be the capacity used by our algorithm on edge \( (x, y) \) of the tree \( T' \); that is, \( c'_{xy} = \sum_{i:(x,y) \in P'_i} d_i \).

Recall that our algorithm first finds a solution in \( T' \), then translates the solution into \( G \). We first show that the cost of the solution can only decrease with this translation.

## Lemma 8.21: The cost of the solution given by the algorithm is at most \( \sum_{(x,y) \in T'} T'_{xy} f(c'_{xy}) \).

### Proof.

For each \( (x, y) \in T' \), our algorithm finds a shortest \( x \)-\( y \) path in \( G \), \( P_{xy} \). We know that every demand \( i \) that uses \( (x, y) \) in \( T' \) will send its demand along this path from \( T' \), so that \( c'_{xy} \) demand is sent along this path at a cost of \( d_{xy} f(c'_{xy}) \le T_{xy} f(c'_{xy}) \). Note that it is possible that some edge \( e \) in \( G \) is contained in more than one shortest path corresponding to edges from \( T' \); for example, \( e \) might be contained in \( P_{xy} \) and \( P_{vw} \) corresponding to two edges \( (x, y) \) and \( (v, w) \) from \( T' \). Then we will route demand \( c'_{xy} + c'_{vw} \) across \( e \). However, by the subadditivity of \( f \), we know that routing multiple paths on \( e \) cannot increase the total cost of the solution since \( f(c'_{xy} + c'_{vw}) \le f(c'_{xy}) + f(c'_{vw}) \). Thus we claim that the cost of the solution in \( T' \) does not increase when mapped to \( G \).

Arguing more precisely, we have that

```
\sum_{(x,y)\in T'} T'_{xy} f(c'_{xy}) \ge \sum_{(x,y)\in T'} d_{xy} f(c'_{xy})
= \sum_{(x,y)\in T'} f(c'_{xy}) \sum_{e \in P_{xy}} \ell_e
= \sum_{e \in E} \ell_e \sum_{(x,y)\in T': e \in P_{xy}} f(c'_{xy})
\ge \sum_{e \in E} \ell_e f \left( \sum_{(x,y)\in T': e \in P_{xy}} c'_{xy} \right)
= \sum_{e \in E} \ell_e f(c_e),
```

as desired.

Now suppose that an optimal solution uses paths \( P_s^* \) in \( G \). Then the optimal solution uses capacity \( c_e^* = \sum_{i:e \in P_i} d_i \) on edge \( e \), and has cost \( \text{OPT} = \sum_{e \in E} \ell_e f(c_e^*) \). In order to compare the cost of the optimal solution with the cost on our solution the tree \( T' \), we think about how to translate the optimal solution in \( G \) to a solution on \( T' \). For each edge \( e = (u,v) \in E \), we'll install \( c_e^* \) units of capacity on all edges in the unique \( u-v \) path in \( T' \). We now show that the cost of this translated optimal solution on \( T' \) must cost at least as much as our solution on \( T' \).

## Lemma 8.22: The cost of the optimal solution in \( G \) translated to \( T' \) is at least \( \sum_{(x,y) \in T'} T'_{xy} f(c'_{xy}) \).

### Proof.

To see this, we observe that for any edge \( (x,y) \in T' \), our solution uses capacity \( c'_{xy} \), which is exactly equal to the demands of all \( s_i \)-\( t_i \) pairs that would be separated in \( T' \) if we removed \( (x,y) \) from \( T' \). Any other solution in \( T' \) sending \( d_i \) units of demand from \( s_i \) to \( t_i \) for every \( i \) must use capacity at least this much; so the translation of the optimal solution must use capacity at least \( c'_{xy} \) on edge \( (x,y) \). Thus since \( f \) is nondecreasing, and the translation into \( T' \) of the optimal solution uses capacity at least \( c'_{xy} \) on edge \( (x,y) \in T' \) for all \( (x,y) \in T' \), the cost of the optimal solution in \( G \) translated to \( T' \) must be at least \( \sum_{(x,y) \in T'} T'_{xy} f(c'_{xy}) \).

We can now prove the main theorem.

## Theorem 8.23: The above randomized algorithm gives an \( O(\log n) \)-approximation algorithm for the buy-at-bulk network design problem.

### Proof.

By combining Lemmas 8.21 and 8.22, we see that the cost of the solution given by the algorithm is at most the cost of the optimal solution in \( G \) translated to \( T' \). We now only need to show that this cost, in expectation, is at most \( O(\log n) \text{OPT} \).

We first claim that the cost of the optimal solution in \( G \) translated to \( T' \) is at most \( \sum_{e=(u,v) \in E} f(c_e^*) T'_{uv} \). Given the claim, the theorem follows since then the expected cost of the solution is at most

```
E \left[ \sum_{e=(u,v) \in E} f(c_e^*) T'_{uv} \right] \le O(\log n) \sum_{e=(u,v) \in E} f(c_e^*) d_{uv} \le O(\log n) \sum_{e \in E} f(c_e^*) \ell_e = O(\log n) \text{OPT} .
```
