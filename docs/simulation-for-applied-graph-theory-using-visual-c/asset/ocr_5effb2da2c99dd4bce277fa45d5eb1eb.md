# TABLE 3.2 Important Objects and Variables in Code3B

| Variable | Type | Description |
| :--- | :--- | :--- |
| adjRange | int | The range for two nodes to be adjacent |
| bCompute, bNGraph | CButton | Buttons for computing the graph and redrawing a new graph |
| eN, eAdj | CEdit | Input for the number of nodes and adjacency range |
| home, end | CPoint | Top-left and bottom-right corners of the drawing area |
| idc | int | Ids of objects in the application |
| kMax | int | Maximum number of colors assigned to the nodes |
| n | int | Number of nodes in the graph |
| table | CListCtrl | List view window for displaying the adjacency matrix |
| vColor[] | int | Color assigned to vi |

are assigned with colors from the greedy algorithm. The output also displays the adjacency matrix of the graph in the list view window and the list of nodes assigned to the colors.

Input of Code3B consists of two edit boxes. The first edit box asks for the number of nodes for the graph, while the second asks for the adjacency range. The value in a adjacency range becomes the threshold value for the adjacency relationship between the pairs of nodes. This threshold value is compared with the Euclidean distance between a pair of nodes: if the distance is lower than the threshold value, then the two nodes are adjacent; otherwise, they are not. There are also two buttons, one for refreshing the drawing area for a new graph and another for assigning the colors to the nodes in the graph.

Code3B has the application class CCode3B in two files, Code3B.h and Code3B.cpp. A structure called NODE describes the members belonging to v, including the coordinates (home), the adjacency relationship with other nodes (adj), and the assigned color (color).

The main objects and variables are listed in Table 3.2. Input is obtained from the edit boxes eN and eAdj, which represent the number of nodes and the adjacency range for the nodes, respectively. There are two buttons, bCompute for the Compute button and bNGraph for the New Graph button. The main output is the drawing area that is bounded by home and end as its top-left and bottom-right coordinates. The color assigned to vi is denoted as vColor[].

Figure 3.7 is the organization of Code3B. There are seven application functions. The constructor CCode3B() creates the main window, two buttons, and two edit boxes for the input. The function also initializes some variables in the application. The initial node coordinates and edges linking them are defined in Initialize(). These values define the graph that is displayed and updated through OnPaint(). The graph is refreshed with new coordinates for the nodes and edges through OnNeuGraph().

The greedy algorithm is implemented in OnCompute(). The function starts by initializing the colors of all nodes to 0. A series of iterations is then performed in assigning the colors to the nodes. The iteration starts by assigning the first node v1 with the first color. The color k for vi is then compared to other nodes vj in the iterations, and if vj has the same color as vi and both nodes are adjacent then k is increased by one. The color value k is assigned to vj following this rule, and its maximum value is updated as kMax. With the assignment, the nodes are shown according to their assigned colors and this updates the graph in the drawing area.

The full codes for Code3B are listed as follows:

```
// Code3B.h
#include <afxwin.h>
#include <math.h>
```