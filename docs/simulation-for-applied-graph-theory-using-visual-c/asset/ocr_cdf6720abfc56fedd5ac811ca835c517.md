+   - Researcher Network
+   - Compute

![](bbox=[0.11, 0.15, 0.51, 0.49])

Research Cluster 1 with total number of researchers : 17
Research Cluster 2 with total number of researchers : 15
Research Cluster 3 with total number of researchers : 12

| Research Cluster 1 | Research Cluster 2 | Research Cluster 3 |
|---|---|---|
| 47 | 43 | 23 |
| 3 | 2 | 5 |
| 8 | 11 | 12 |
| 9 | 18 | 14 |
| 10 | 20 | 15 |
| 13 | 21 | 17 |
| 16 | 24 | 25 |
| 22 | 26 | 33 |
| 23 | 27 | 34 |
| 33 | 28 | 42 |
| 36 | 30 | 44 |
| 37 | 31 | 46 |
| 38 | 35 | |
| 41 | 39 | |
| 45 | 48 | |
| 49 | | |
| 50 | | |

# FIGURE 6.10 Output of Code6C.

calls Research_Cluster() to obtain the nodes belonging to the multicliques as well as the total number of nodes of the clique. A new graph with randomly located positions in Windows and randomly determined weights on the edges is produced by Initialize(). This graph is later drawn in Windows through OnPaint(). This function also serves to draw the node specified in its argument.

# TABLE 6.4 Important Objects/Variables in Code6C and Their Descriptions

| Variable | Type | Description |
|---|---|---|
| N | constant | Number of nodes in the graph |
| e[i][j].adj | int | Adjacency value between (v_i, v_j) |
| vClique[] | int | Nodes in the clique |
| max[] | int | The number of nodes in each clique |
| nClique | int | The number of nodes in the top selected multicliques |
| LinkRange | constant | Range for adjacency between two nodes in the graph |
| p[] | int array | Predecessor node to the currently marked node |
| Home, End | CPoint | Top-left and bottom-right corners of the drawing area |
| BtnGraph | CButton | Button for generating a new graph |
| BtnCompute | CButton | Button for computing the maximum clique |