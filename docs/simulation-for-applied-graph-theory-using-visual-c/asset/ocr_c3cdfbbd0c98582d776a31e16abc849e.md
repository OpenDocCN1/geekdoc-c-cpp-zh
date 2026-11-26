# TABLE 4.2
Important Objects/Variables in Code4B and Their Descriptions

| Variable | Type | Description |
|---|---|---|
| n | constant | Number of nodes in the graph |
| bNGraph | CButton | Button for generating a new graph |
| bFlag | int | Event flag for the left button of the mouse with bFlag = 0 indicates no event, bFlag = 1 indicates that the source node has been selected, and bFlag = 2 denotes that the destination node has been selected |
| LinkRange | constant | Range for adjacency between two nodes in the graph |
| So, Dv | int | Source, destination nodes |
| w[1..n][1..n] | int | Weight between (v_i, v_j) |
| p[1..n][1..n] | int | Shortest path between (v_i, v_j) |
| d[1][1..n][1..n] | int | Path between (v_i, v_j) through the intermediate node v_k |
| alpha[1..n][1..n] | int | Distance between (v_i, v_j) through the intermediate node v_k |
| table1 | CListCtrl | Top table displaying the shortest path matrix between (v_i, v_j) |
| table2 | CListCtrl | Bottom table displaying the edge weight matrix between (v_i, v_j) |
| home, end | CPoint | Top-left and bottom-right corners of the drawing area |

In activating the whole engine, the constructor calls Initialize() to construct the graph by assigning random coordinates to the nodes and random weights on the edges of the graph. After Initialize(), the graph is updated and displayed through OnPaint().

The shortest paths are computed offline through Initialize(). In computing the shortest paths, the function calls FloydWarshall(), which is the engine of Floyd-Warshall's algorithm. The results from the computation are displayed in the shortest path table through ShowTable().

The single shortest path between a pair of two nodes in the graph is displayed in the drawing area by first selecting the two nodes through the left clicks of the mouse. The event ON_WM_LBUTTONDOWN() detects the left clicks of the mouse for the two nodes, and this event is handled by OnButtonDown(). A Boolean variable called bFlag monitors the selected nodes: bFlag = 0 denotes no event, bFlag = 1 denotes that the source node has been selected, and bFlag = 2 denotes that the destination node has been selected. An MFC function called PtInRect() in OnButtonDown() detects the location of the click in Windows called pt, and the value returned by pt is compared to the rectangle v[j].rc that belongs to vj. The click at the destination node produces bFlag = 2, and this activates DrawNode() for redrawing the node.

A button called Compute calls OnCompute() to produce the visual display of the single shortest path between two nodes in the graph. In displaying the single shortest path between two nodes, OnCompute() calls DrawVCPath() to trace the path from the source to its destination node. The path is drawn in a thick red line showing all the nodes along its path.

The full listing of the codes are given below.

```
// Code4B.h
#include <afxwin.h>
#include <afxcmn.h>
#include <math.h>
#define N 20
#define LinkRange 200
#define IDC_NGRAPH 800
```