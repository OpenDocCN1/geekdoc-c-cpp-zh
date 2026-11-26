

## 计算最小生成树

```cpp
void CCode5A::Kruskal()
{
    CClientDC dc(this);
    CPaintDC ps;
    CPen mPSpath(PS_SOLID,3,RGB(0,100,200));
    int p1,p2,i,j;
    int p,q;
    SortEdges();
    for(i=1;i<=n;i++)
    {
        sets[i][1]=i;
        top[i]=1;
    }
    dc.SelectObject(mPSpath);
    MSTCost=0;
    for(i=1;i<=nEdges;i++)
    {
        p1=FindNode(graph_edge[i][1]);
        p2=FindNode(graph_edge[i][2]);
        if(p1!=p2)
        {
            p=graph_edge[i][1]; q=graph_edge[i][2];
            tree[graph_edge[i][1]][graph_edge[i][2]]=graph_edge[i][3];
            tree[graph_edge[i][2]][graph_edge[i][1]]=graph_edge[i][3];
            dc.MoveTo(v[p].Home);
            dc.LineTo(v[q].Home);
            MSTCost += graph_edge[i][3];
            e[p][q].ST=1; e[q][p].ST=1;
            for(j=1;j<=top[p];j++)
            {
                top[p1]++;
                sets[p1][top[p1]]=sets[p2][j];
            }
            top[p2]=0;
        }
    }
}

int CCode5A::FindNode(int n)
{
    int i,j;
    for(i=1;i<=n;i++)
        for(j=1;j<=top[i];j++)
            if(n==sets[i][j])
                return i;
    return -1;
}
```

## 5.3 路面施工问题案例研究

拥有一大块私人土地的业主在土地上经营着多项业务。其中一项业务是经营一个拥有10间小屋的露营地。这些小屋可供出租。为了增加露营地业务的利润，他计划通过开发路面来升级露营地。路面需要能够连接所有小屋。

业主已聘请承包商开发路面。目前，有多条路线连接所有小屋。为了将成本最小化，承包商需要只选择一条用于开发路面的路线来连接所有小屋。这个问题可以通过使用最小生成树的概念来解决。如果所选路线是距离最短的路线，则成本可以最小化。用于计算开发路面最小成本的最小生成树可以用以下方程表示：

```
Pavement cost = Min \sum_{ij} x_{ij} w_{ij} (5.2)

Subject to x_{ij} = \begin{cases} 1 \text{ if } e_{ij} \text{ is selected} \\ 0 \text{ otherwise} \end{cases}

i, j = 1, 2...n.
```

在上述方程中，x_{ij} 表示决策变量，e_{ij} 表示连接小屋 i 和 j 的路线，w_{ij} 是路线 v_i 到 v_j 的距离。路面成本以千米为单位。

### 5.3.1 Code5B：路面施工

Code5B 是一个应用 Kruskal 算法的路面开发模型的施工方案。Code5B 的输出如图 5.7 所示，由 10 个随机散布的节点组成，代表小屋的位置。单击按钮后，将使用 Kruskal 算法计算用于开发路面以连接所有小屋的最小生成树。界面还允许随时生成新图。最小成本（按距离计算）为 23 千米。最小生成树的选定边或路线以棕色绘制。

Code5B 有一个名为 CCode5B 的单一类，包含两个源文件 Code5B.h 和 Code5B.cpp。图的节点和边分别由结构 NODE 和 EDGE 表示。还有两个按钮对象，分别名为 bNGraph（用于新建图）和 bCompute（用于计算最小成本）。其他重要对象和变量在表 5.2 中简要描述。

Code5B 的组织结构如图 5.8 所示。该图显示了项目中涉及的所有函数。处理从构造函数 CCode5B() 开始，它绘制主窗口以及“新建图”和“计算最小成本”按钮。构造函数调用 Initialize()，该函数通过为边分配随机坐标和权重来创建带有 N 个节点的新图。每个节点使用 UpdateNodes() 绘制，整个图通过 OnPaint() 在绘图区域内绘制。一旦单击“计算最小成本”按钮，函数 OnCompute() 将调用 Kruskal() 来计算最小生成树以确定最小成本路径，并调用 ShowResults() 来显示结果。

### 路面施工的最小成本 = 23

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 99 | 1 | 99 | 5 | 99 | 99 | 99 | 99 | 1 |
| 99 | 0 | 99 | 99 | 99 | 9 | 99 | 99 | 4 | 99 |
| 1 | 99 | 0 | 99 | 99 | 98 | 8 | 99 | 96 | 8 |
| 99 | 99 | 99 | 0 | 99 | 99 | 99 | 99 | 6 | 8 |
| 5 | 99 | 99 | 99 | 0 | 99 | 99 | 99 | 7 | 5 |
| 99 | 9 | 98 | 99 | 99 | 0 | 99 | 99 | 7 | 5 |
| 99 | 99 | 8 | 99 | 99 | 99 | 0 | 99 | 99 | 4 |
| 99 | 99 | 99 | 99 | 99 | 99 | 99 | 0 | 99 | 99 |
| 99 | 4 | 96 | 6 | 7 | 7 | 99 | 99 | 0 | 5 |
| 1 | 99 | 8 | 8 | 5 | 5 | 4 | 99 | 5 | 0 |

### 最小路面施工的生成树矩阵

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 4 | 0 | 0 | 5 | 0 | 0 | 0 | 1 | 0 |

![](img/a8606142bc4a7ea7790e3e66c279b754_163_0.png)

### 图 5.7 Code5B 的输出。

### 表 5.2 Code5B 中的重要对象/变量及其描述

| 变量 | 类型 | 描述 |
|---|---|---|
| N | 常量 | 图中的节点数量 |
| R | 常量 | 图中两个节点之间邻接的范围 |
| nEdges | int | 图中的边数 |
| graph_edge[i][j] | int | 如果 j = 1：边 i 的起始节点 <br> 如果 j = 2：边 i 的终止节点 <br> 如果 j = 3：分配给边 i 的权重 |
| tree[i][j] | int | 最小生成树选定边的权重 |
| sets[i][j] | int | 列表中的路径 |
| top[i] | int | 优先级最高的节点 |
| MST_cost | int | 最小生成树的总权重 |
| d[i][j].Wt | int | 边 (v_i, v_j) 上的权重 |
| Home, End | CPoint | 绘图区域的左上角和右下角 |
| bNGraph | CButton | 用于生成新图的按钮 |
| bCompute | CButton | 用于计算最小生成树的按钮 |

![](img/a8606142bc4a7ea7790e3e66c279b754_164_0.png)

### 图 5.8 Code5B 的组织结构。

主引擎是 Kruskal()，它应用 Kruskal 算法来计算最小生成树，以确定路面施工的最小成本。路面施工最小成本的结果，连同最小路面施工的成本路线矩阵和生成树矩阵，通过 ShowResults() 显示。在计算最小成本施工时，Kruskal() 调用 SortEdges() 将所有边按升序排序。选定的边以棕色绘制，同时其权重值被迭代累加并存储在 MSTCost 中。由 Initialize() 生成一个带有 Windows 中随机位置和边上随机确定权重的新图。该图随后通过 OnPaint() 在 Windows 中绘制。另一个函数 UpdateNodes() 用于绘制其参数中指定的节点。

```cpp
//Code5B.h
#include <afxwin.h>
#include <afxcmn.h>
#include <math.h>
#include <time.h>
#define N 10
#define R 250
#define IDC_NGRAPH 501
#define IDC_TWEIGHT 502
#define IDC_TST 503
#define IDC_COMPUTE 600

class CCode5B: public CFrameWnd
{
private:
    CButton bNGraph,bCompute;
    CPoint Home,End;
    CFont fCourier,fArial;
    CListCtrl tWeight,tST;
    int msgEdge;
    int graph_edge[N+1][N+1];
    int tree[N+1][N+1];
    int sets[N+1][N+1];
    int top[N+1];
    int MSTcost;

    typedef struct
    {
        CPoint Home;
        CRect rct;
    } NODE;
    NODE v[N+1];

    typedef struct
    {
        int Wt;
        bool ST;
    } EDGE;
    EDGE e[N+1][N+1];

public:
    CCode5B();
    ~CCode5B() {}
    afx_msg void OnPaint();
    afx_msg void OnCompute();
    afx_msg void OnNewGraph();
    virtual BOOL PreCreateWindow();
    void Kruskal(),ShowResults(),SortEdges(),Initialize(),UpdateNodes();
    int FindNode(int);
    DECLARE_MESSAGE_MAP();
};

class CMyWinApp: public CWinApp
{
public:
    virtual BOOL InitInstance();
};
```

