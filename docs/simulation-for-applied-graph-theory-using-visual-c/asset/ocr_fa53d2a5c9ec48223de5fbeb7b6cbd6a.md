![](bbox=[0.22, 0.11, 0.78, 0.19])

# FIGURE 5.1 (a) A cyclic graph and (b) spanning trees for a cyclic graph.

![](bbox=[0.18, 0.25, 0.82, 0.4])

# FIGURE 5.2 (a) A diamond graph and (b) spanning trees for a diamond graph.

# 5.2 Algorithms for Computing Minimum Spanning Tree

The minimum spanning tree problem has its solutions in the form of a greedy algorithm; the most common are Kruskal's algorithm and Prim's algorithm. Kruskal's algorithm focuses on the selection of edges while Prim's algorithm is based on the selection of nodes.

# 5.2.1 Kruskal's Algorithm

Kruskal's algorithm is a greedy algorithm, which is the easiest method for finding the minimum spanning tree of a graph. The idea of Kruskal's algorithm is to find the minimum spanning tree by initially having each node as its own component with no edges. An edge with minimum weight will be added to merge the components or nodes. This procedure is repeated until all the nodes are connected and become a tree. The selection of the edges continues until the total number of edges becomes n – 1. Note that the selection of edges during the procedure must not create a cycle.

Figure 5.3a through f illustrates the execution of Kruskal's algorithm. In (a) weight w_ij is assigned to the graph G(V, E) with V = {v_i} and E = {e_ij} where i, j = 1, 2, ... 5. In order to find the minimum spanning tree, T(V, E) using Kruskal's algorithm, it is necessary to sort the edges in ascending order based on the assigned weight. Therefore, the list of edges in ascending order for this example is

```
e_34 = 2
e_15 = 3
e_14 = 5
e_54 = 7
```