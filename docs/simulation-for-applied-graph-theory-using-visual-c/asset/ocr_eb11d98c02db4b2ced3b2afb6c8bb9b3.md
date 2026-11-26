New Graph Compute

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 2 | 99 | 99 | 99 | 2 | 99 | 99 | 99 | 99 |
| 2 | 2 | 0 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 3 | 99 | 99 | 0 | 9 | 99 | 99 | 99 | 99 | 2 | 9 |
| 4 | 99 | 99 | 9 | 0 | 99 | 99 | 3 | 99 | 99 | 4 |
| 5 | 99 | 99 | 99 | 99 | 0 | 99 | 99 | 99 | 99 | 8 |
| 6 | 2 | 99 | 99 | 99 | 99 | 0 | 99 | 1 | 99 | 99 |
| 7 | 99 | 99 | 99 | 99 | 99 | 99 | 0 | 99 | 4 | 99 |
| 8 | 99 | 99 | 99 | 99 | 99 | 1 | 99 | 0 | 9 | 99 |
| 9 | 99 | 99 | 2 | 99 | 99 | 99 | 4 | 9 | 0 | 8 |
| 10 | 99 | 99 | 9 | 4 | 99 | 99 | 99 | 99 | 8 | 0 |

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 |
| 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 |
| 4 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 0 |
| 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 6 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 |
| 8 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 9 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 0 |
| 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

![](bbox=[0.11, 0.15, 0.54, 0.54])

# FIGURE 5.5 Output of Code5A.

10 randomly scattered nodes and 17 edges. The minimum spanning tree of the generated graph is computed once the push button Compute is clicked. The interface also allows a new graph to be generated at any time. In the output, a blue line is used to show the minimum spanning tree.

The weight matrix shows the weight of the edges connected by the pairing nodes. For example, the edge (v2, v10) has weight w2,10 = 8. It can be seen that some of the elements in the weight matrix are being assigned as 99 in order to denote that the pairing nodes are not adjacent to each other. In the spanning tree matrix, the element that denotes values other than 0 is the pairing nodes that form edges in the minimum spanning tree. Obviously, the minimum spanning tree T(V, E') where: E' = {(v5, v6), (v5, v6), (v1, v6), (v1, v2), (v1, v3), (v3, v9), (v4, v7), (v2, v8), (v6, v8), (v7, v9)}.

The total cost of the minimum spanning tree is
MST_{cost} = w_{5,6} + w_{8,5} + w_{1,6} + w_{1,2} + w_{3,9} + w_{4,7} + w_{5,10} + w_{8,9} + w_{7,10}
= 1 + 1 + 2 + 2 + 3 + 4 + 4 + 4 + 5
= 24.

Code5A has two source files, Code5A.h and Code5A.cpp. The nodes and edges of the graph are represented by the structures NODE and EDGE, respectively. There are also two button