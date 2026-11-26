
```
    Pv[i] = -1;
    v[SV].sp[i] = 99;
}
v[SV].sp[SV] = 0;
//compute
while (count < N)
{
    cur = GetCur();
    fv[cur] = true;
    for (int i = 1; i <= N; i++)
        if (((fv[i]) && (v[cur].wt[i] > 0))
        {
            if ((v[SV].sp[i] > v[SV].sp[cur] + v[cur].wt[i])
            {
                v[SV].sp[i] = v[SV].sp[cur] + v[cur].wt[i];
                Pv[i] = cur;
            }
        }
    count++;
}
}

void CCode4A::DrawPath()
{
    CClientDC dc(this);
    CString s;
    CPen rPen(PS_SOLID, 2, RGB(200, 0, 0));
    int i, u, w;

    //display the source
    dc.SelectObject(fHelvetica);
    dc.SetTextColor(RGB(0, 0, 0));
    dc.TextOut(end.x + 100, home.y, L"Path*");
    dc.TextOut(end.x + 150, home.y, L"Weight");
    s.Format(L"Total Costs: %d", v[SV].sp[DV]);
    dc.TextOut(end.x + 100, end.y, s);

    w = DV;
    dc.SelectObject(rPen);
    dc.MoveTo(v[w].home);
    DrawNode(w);
    s.Format(L"%d", DV); dc.TextOut(v[w].end.x + 100, v[w].end.y - 100, s);
    for (i = 1; i <= N; i++)
    {
        u = Pv[w];
        if (u == -1)
        {
            dc.LineTo(v[u].home);
            s.Format(L"%d", v[w].wt[u]);
            dc.TextOut(v[w].end.x + 150, end.y - 100 - 60 * i, s);
            w = u;
            DrawNode(u);
            s.Format(L"%d", w);
            dc.TextOut(v[w].end.x + 100, end.y - 130 - 60 * i, s);
        }
    }
}
```

void CCode4A::OnCompute()
{
    CString s;
    eSv.GetWindowText(s); Sv_atoi(s);
    eDv.GetWindowText(s); Dv_atoi(s);
    Dijkstra(); DrawPath();
}

void CCode4A::OnNewGraph()
{
    Initialize(); Invalidate();
}

## 4.3 Floyd-Warshall's Method for the All-Pairs Shortest Paths

Floyd-Warshall's algorithm computes the shortest paths between all pairs of nodes in the graph. The approach is dynamic programming and it has the complexity of O(n³) for computing the shortest paths of the graph G(V, E) having n nodes. Floyd-Warshall's algorithm is related to Dijkstra's by considering n multiplied by Dijkstra's O(n²) solution to produce Floyd-Warshall's O(n³).

Consider αᵢⱼ as the shortest path between (vₚ, v_q) for i, j = 1, 2, ..., n. The intermediate nodes between them are (vₚ, ..., v_q). If v_k is an intermediate node, then αᵢⱼ⁽ᵏ⁾ = αᵢₖ⁽ᵏ⁻¹⁾ + αₖⱼ⁽ᵏ⁻¹⁾; otherwise, αᵢⱼ⁽ᵏ⁾ = αᵢⱼ⁽ᵏ⁻¹⁾. That gives αᵢⱼ⁽ᵏ⁾ = min(αᵢₖ⁽ᵏ⁻¹⁾ + αₖⱼ⁽ᵏ⁻¹⁾, αᵢⱼ⁽ᵏ⁻¹⁾) in the case of k > 0 and αᵢⱼ⁽⁰⁾ = wᵢⱼ for k = 0. The idea summarizes the algorithm as follows:

- **Given:**
- The graph G(V, E) and weight matrix W = [wᵢⱼ] for i, j = 1, 2, ..., n.
-
- **Initialization:**
- D = [αᵢⱼ⁽⁰⁾] = [wᵢⱼ].
-
- **Process:**
- For k = 1 to n
-   For i = 1 to n
-     For j = 1 to n
-       Compute αᵢⱼ⁽ᵏ⁾ = min(αᵢⱼ⁽ᵏ⁻¹⁾, αᵢₖ⁽ᵏ⁻¹⁾ + αₖⱼ⁽ᵏ⁻¹⁾)
-     Endfor
-   Endfor
- Endfor
-
- **Output:** D = SP(vᵢ, vⱼ) = αᵢⱼ⁽ⁿ⁾ for i, j = 1, 2, ..., n.

The final matrix of D = SP(vᵢ, vⱼ) = αᵢⱼ⁽ⁿ⁾ stores the shortest paths of all the pairs of nodes. Floyd-Warshall's algorithm differs from Dijkstra's algorithm in that the shortest paths between all pairs of nodes in the former are computed using a single nested loop. Dijkstra's algorithm can also be used to compute the shortest paths of all pairs of nodes but this is done by calling Dijkstra() in Code4A n times, which may be quite tedious and not practical.

One practical application of Floyd-Warshall's algorithm is finding the transitive closure of a directed graph. In this problem, the idea is to construct a matrix for the reachability of the paths from v_i to v_j where the solution is already described in Floyd-Warshall's algorithm. The matrix is obtained by replacing the weights between the pairs of nodes with the binary values of 1 if the directed edge exists and 0 otherwise.

### 4.3.1 Code4B: Implementing Floyd-Warshall's Algorithm

Code4B is the implementation of Floyd-Warshall's algorithm for finding the shortest paths between all pairs of nodes in the weighted graph G(V, E) for n = |V| = 20. Figure 4.5 shows the output of Code4B, which displays the shortest paths between all the nodes as a matrix in the top list view table and its weight matrix at the bottom. The application allows the user to select a pair of source-destination nodes by left-clicking the mouse on the respective nodes, which draws the shortest path between them. The graph is generated randomly and is refreshed with the click of the New Graph button.

Code4B has a single class called CCode4B with source files Code4B.h and Code4B.cpp. Table 4.2 lists some important objects and variables in the program. One particular variable of interest is the three-dimensional array called alpha that computes the shortest path between the source and destination nodes represented by its first two elements. The path goes through several intermediate nodes that are represented as its third element in the array.

Figure 4.6 is the organization of Code4B showing all the functions. The application starts with the constructor CCode4B() that creates the main window and the New Graph button.

![](img/a8606142bc4a7ea7790e3e66c279b754_116_0.png)

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 99 | 0 | 13 | 10 | 6 | 12 | 11 | 9 | 9 | 9 |
| 99 | 99 | 0 | 7 | 4 | 5 | 15 | 15 | 9 | 9 |
| 99 | 10 | 10 | 0 | 5 | 5 | 6 | 12 | 3 | 3 |
| 99 | 99 | 99 | 99 | 0 | 5 | 12 | 13 | 3 | 3 |
| 6 | 99 | 12 | 2 | 5 | 7 | 0 | 14 | 5 | 5 |
| 99 | 99 | 11 | 2 | 5 | 6 | 0 | 13 | 5 | 5 |
| 8 | 99 | 11 | 15 | 10 | 14 | 13 | 0 | 10 | 11 |
| 99 | 99 | 99 | 4 | 3 | 4 | 5 | 3 | 11 | 0 |
| 11 | 99 | 8 | 4 | 3 | 4 | 5 | 3 | 10 | 4 |
| 99 | 99 | 8 | 6 | 5 | 3 | 7 | 3 | 10 | 4 |
| 11 | 99 | 8 | 6 | 5 | 3 | 7 | 3 | 10 | 4 |
| 13 | 99 | 1 | 12 | 9 | 4 | 11 | 10 | 3 | 0 |
| 14 | 99 | 1 | 12 | 9 | 4 | 11 | 10 | 3 | 0 |
| 14 | 99 | 4 | 5 | 4 | 8 | 6 | 7 | 15 | 5 |
| 16 | 99 | 4 | 5 | 4 | 8 | 6 | 7 | 15 | 5 |
| 16 | 99 | 7 | 6 | 3 | 2 | 5 | 4 | 9 | 2 |

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 99 | 0 | 99 | 99 | 99 | 99 | 2 | 99 | 99 | 99 |
| 99 | 99 | 0 | 99 | 99 | 99 | 2 | 3 | 99 | 99 |
| 99 | 99 | 99 | 0 | 99 | 99 | 99 | 99 | 99 | 99 |
| 99 | 99 | 99 | 0 | 99 | 99 | 99 | 99 | 99 | 99 |
| 6 | 99 | 99 | 2 | 99 | 0 | 99 | 99 | 99 | 99 |
| 99 | 99 | 99 | 99 | 99 | 99 | 0 | 99 | 99 | 99 |
| 8 | 99 | 99 | 99 | 99 | 99 | 99 | 0 | 99 | 99 |
| 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 0 | 99 |
| 10 | 99 | 99 | 7 | 99 | 6 | 1 | 99 | 99 | 99 |
| 11 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 12 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 13 | 99 | 1 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 14 | 99 | 1 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 15 | 99 | 99 | 99 | 4 | 99 | 1 | 4 | 99 | 99 |
| 16 | 99 | 99 | 8 | 99 | 99 | 5 | 4 | 99 | 99 |

### FIGURE 4.5 Output from Code4B.

### TABLE 4.2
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

The single shortest path between a pair of two nodes in the graph is displayed in the drawing area by first selecting the two nodes through the left clicks of the mouse. The event ON_WM_LBUTTONDOWN() detects the left clicks of the mouse for the two nodes, and this event is handled by OnButtonDown(). A Boolean variable called bFlag monitors the selected nodes: bFlag = 0 denotes no event, bFlag = 1 denotes that the source node has been selected, and bFlag = 2 denotes that the destination node has been selected. An MFC function called PtInRect() in OnButtonDown() detects the location of the click in Windows called pt, and the value returned by pt is compared to the rectangle v[j].rc that belongs to v[j]. The click at the destination node produces bFlag = 2, and this activates DrawNode() for redrawing the node.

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
