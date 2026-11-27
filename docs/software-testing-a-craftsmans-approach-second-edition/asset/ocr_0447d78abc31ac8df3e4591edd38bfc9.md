![](bbox=[0.26, 0.06, 0.7, 0.32])

Figure 9.7 McCabe's derived strongly connected graph.

Some confusion exists in the literature about the correct formula for cyclomatic complexity. Some sources give the formula as V(G) = e – n + p, while others use the formula V(G) = e – n + 2p; everyone agrees that e is the number of edges, n is the number of nodes, and p is the number of connected regions. The confusion apparently comes from the transformation of an arbitrary directed graph (such as the one in Figure 9.6) to a strongly connected, directed graph obtained by adding one edge from the sink to the source node (as in Figure 9.7). Adding an edge clearly affects value computed by the formula, but it should not affect the number of circuits. Here is a way to resolve the apparent inconsistency. The number of linearly independent paths from the source node to the sink node in Figure 9.6 is:

```
V(G) = e – n + 2p
= 10 – 7 + 2(1) = 5,
```

and the number of linearly independent circuits in the graph in Figure 9.7 is

```
V(G) = e – n + p
= 11 – 7 + 1 = 5,
```

The cyclomatic complexity of the strongly connected graph in Figure 9.7 is 5, thus there are five linearly independent circuits. If we now delete the added edge from node G to node A, these five circuits become five linearly independent paths from node A to node G. In small graphs, we can visually identify independent paths. Here, we identify paths as sequences of nodes:

+   p1: A, B, C, G
+   p2: A, B, C, B, C, G
+   p3: A, B, E, F, G
+   p4: A, D, E, F, G
+   p5: A, D, F, G