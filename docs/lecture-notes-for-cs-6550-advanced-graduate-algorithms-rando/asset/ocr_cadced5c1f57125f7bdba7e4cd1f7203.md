edge costs do not necessarily obey the triangle inequality. The goal is to find a minimum-cost collection of trees such that each tree has 0(mod $k$) vertices, and each vertex is in exactly one tree.

+   (a) Given an $\alpha$-approximation algorithm for the second problem, produce a $2\alpha(1 - \frac{1}{k})$-approximation algorithm for the first.
+   (b) Use the primal-dual method to give a 2-approximation algorithm for the second problem.
+   (c) Give a $4(1 - \frac{1}{k})$-approximation algorithm for the problem of partitioning a graph into cycles of length exactly $k$.

7.8 Show that the performance guarantee of the primal-dual algorithm for the uncapacitated facility location algorithm in Section 7.6 can be strengthened in the following way. Suppose that the algorithm opens the set $T'$ of facilities and constructs the dual solution $(v, w)$. Show that
$$\sum_{j \in D} \min_{i \in T'} c_{ij} + 3 \sum_{i \in T'} f_i \le 3 \sum_{j \in D} v_j.$$

7.9 Show that for the $k$-median problem as defined in Section 7.7, the optimal solution can be found in polynomial time if the optimum cost $\text{OPT}_k = 0$.

7.10 By using the method of conditional expectations, show that the randomized algorithm for choosing $k$ facilities in the $k$-median algorithm of Section 7.7 can be made deterministic.

# Chapter Notes

The primal-dual method for approximation algorithms is a generalization of the primal-dual method used for linear programming and combinatorial optimization problems such as the shortest s-t path problem, the maximum flow problem, the assignment problem, the minimum-cost branching problem, and others. For an overview of the primal-dual method and its application to these problems, see Papadimitriou and Steiglitz [238]. Edmonds [95] gives the primal-dual algorithm for the minimum-cost branching problem in Exercise 7.5. The idea of Section 7.3 that the shortest s-t path problem can be solved by an algorithm that greedily increases dual variables is due to Hoffman [168]. Dijkstra's algorithm for the same problem is due, of course, to Dijkstra [88].

The first use of the primal-dual method for approximation algorithms is due to Bar-Yehuda and Even [35]; they gave the algorithm of Section 7.1 for the set cover problem. Work in primal-dual approximation algorithms was revived by work on the generalized Steiner tree problem of Section 7.4. The first 2-approximation algorithm for the generalized Steiner tree problem is due to Agrawal, Klein, and Ravi [4], and the algorithm presented in Section 7.4 is essentially that of [4]. The use of linear programming and LP duality in the algorithm was made explicit by Goemans and Williamson [138], who extended the technique to other problems (such as the k-path partition problem of Exercise 7.7). The idea of depicting dual variables as moats is due to Jünger and Pulleyblank [180].

Several uses of the primal-dual method for approximation algorithms then followed. Bar-Yehuda, Geiger, Naor, and Roth [37] gave the feedback vertex set algorithm of Section 7.2, using Lemma 7.3, which is due to Erdős and Pósa [100]. Jain and Vazirani [177] developed the primal-dual algorithm for the uncapacitated facility location problem and the use of Lagrangean