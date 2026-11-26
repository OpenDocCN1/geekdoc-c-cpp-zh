| Variable | Type | Description |
|---|---|---|
| N | constant | Number of nodes in the graph |
| e[i][j] | int | Adjacency value between (v_i, v_j) |
| vClique[] | int | Nodes in the clique |
| max[] | int | The number of nodes in each clique |
| nCliq | int | The number of nodes in the maximum clique |
| LinkRange | constant | Range for adjacency between two nodes in the graph |
| p[] | int array | Predecessor node to the currently marked node |
| Home, End | CPoint | Top-left and bottom-right corners of the drawing area |
| INGraph | CButton | Button for generating a new graph |
| bCompute | CButton | Button for computing the maximum clique |

![](bbox=[0.155, 0.362, 0.855, 0.782])

FIGURE 6.4 Organization of Code6A.

to obtain the nodes belonging to the maximum clique as well as the total number of nodes of the maximum clique. A new graph with randomly located positions in Windows and randomly determined weights on the edges is produced by Initialize(). This graph is later drawn in Windows through OnPaint(). This function also serves to draw the node specified in its argument.