| $v_i$ | $v_j$ | Transmission Power | $P_{i,j}$ |
|---|---|---|---|
| 1 | 3 | 10 | 1 |
| 2 | 3 | 5 | 2 |
| 3 | 4 | 10 | 2 |
| 4 | 5 | 7 | 2 |
| 5 | 8 | 9 | 2 |
| 6 | 6 | 10 | 3 |
| 7 | 6 | 9 | 5 |
| 8 | 2 | 10 | 6 |
| 9 | 1 | 8 | 7 |

10 randomly scattered nodes representing the wireless device units. The minimum spanning tree for the broadcasting problem in the network using Kruskal's algorithm is computed once the push button is clicked.

The output of Code5C shows four tables. The first table is the transmission cost matrix, which displays the power strength needed to have a link between the nodes, and the second one is the bottom left table, which displays the matrix for selected edges forming the minimum spanning tree together with its weight on the edge representing the power strength or energy value. These edges are also displayed in the bottom-right table, where $p$ is the transmission node and $q$ is the receiver node associated with the cost for each link. The top-right table is the one that extracts only the transmission nodes and the maximum transmission power at each transmission node. It must be noted that this table uses Equation 5.3 to obtain each single maximum transmission power at each transmission node. The total cost of transmission power in the ad hoc wireless network which uses Equation 5.4 is displayed at the top of the interface. The interface also allows a new graph to be generated at any time.

Code5C has two source files, Code5C.h and Code5C.cpp. The nodes and edges of the graph are represented by the structures NODE and EDGE, respectively. There are also two button objects called bNGraph for Ad Hoc Wireless Network and bCompute for Compute Minimum Cost. Other important objects and variables are briefly described in Table 5.5.

The organization of Code5C is shown in Figure 5.13. The figure shows all the functions involved in the project. The processing starts with the constructor CCode5C(), which draws the main window and the Ad Hoc Wireless Network and Compute Minimum Cost buttons. The constructor calls Initialize(), which creates a new graph with N nodes by assigning random coordinates and weights to the edges. Each node is drawn using UpdateNode() and the whole graph is drawn inside the drawing area through OnPaint(). Once the Compute button is pushed, the function OnCompute() will then call Kruskal() to compute the minimum spanning tree for broadcasting in the ad hoc wireless network and ShowResults() to show the results.

The main engine is Kruskal(), which applies Kruskal's algorithm for computing the minimum spanning tree in order to determine the minimum cost of broadcasting in the ad hoc wireless network. The result of the minimum spanning tree generated from the graph is displayed through ShowResults(). In computing the minimum spanning tree, Kruskal() calls SortEdges() to sort all the edges in ascending order. The selected edge for the minimum spanning tree is drawn in red. The determination of the transmission node as well as the maximum power required as in Equation 5.3 is computed. The evaluation of the minimum energy expenditure for broadcasting in the network using Equation 5.4 is stored in total_cost. A new