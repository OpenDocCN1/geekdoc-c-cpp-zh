# Code5C
Kruskal's algorithm for computing minimum spanning tree

+   - Code5C.h
+   - Code5C.cpp
+   - Class name: CCode5C

+   - **CCode5C()**: Creates the main window and buttons and also calls Initialize()
+   - **Kruskal()**: Computes the minimum spanning tree using Kruskal's algorithm
+   - **ShowResults()**: Shows the result of the weight matrix and the spanning tree matrix
+   - **SortEdges()**: Sorts the edges in ascending order
+   - **UpdateNodes()**: Updates and draws the node as a rectangle with a node number
+   - **Initialize()**: Defines a new graph with randomly scattered nodes and random weights on the edges
+   - **FindNode()**: Gets the nodes for the initial node and terminal nodes of the edge
+   - **OnCompute()**: Computes the minimum spanning tree by calling Kruskal() and shows the results by calling ShowResults()
+   - **OnNewGraph()**: Creates and display a new graph by calling Initialize() and OnPaint()
+   - **OnPaint()**: Draws the graph

FIGURE 5.13 Organization of Code5C.

```
CRect rct;
NODE;
NODE v[N+1];
typedef struct
{
    int Wt;
    bool ST;
} EDGE, EDGE e[N+1][N+1];

public:
CCode5C();
~CCode5C() { }
```