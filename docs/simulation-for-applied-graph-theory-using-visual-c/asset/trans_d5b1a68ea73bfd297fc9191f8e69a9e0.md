

| 变量 | 类型 | 描述 |
| :--- | :--- | :--- |
| N | 常量 | 图中的节点数量 |
| R | 常量 | 图中两个节点之间邻接的范围 |
| nEdges | int | 图中的边数量 |
| graph_edge[N+1][N+1] | int | 1表示e的起始节点，2表示e的终止节点，3表示分配给e的权重 |
| tree[N+1][N+1] | int | 最小生成树所选边的权重 |
| sets[N+1][N+1] | int | 列表中的路径 |
| top[N+1] | int | 最高优先级的节点 |
| d[N+1][N+1], W | int | v_i和v_j之间的权重 |
| Home, End | CPoint | 绘图区域的左上角和右下角 |
| bNGraph | CButton | 生成新图的按钮 |
| bCompute | CButton | 计算最小生成树的按钮 |

名为bNGraph（用于新建图）和bCompute（用于计算）的对象。其他重要对象和变量在表5.1中简要描述。

Code5A的组织结构如图5.6所示。该图显示了项目中涉及的所有函数。处理从构造函数CCode5A()开始，它绘制主窗口以及“新建图”和“计算”按钮。构造函数调用Initialize()，该函数通过为边分配随机坐标和权重来创建具有N个节点的新图。每个节点使用UpdateNodes()绘制，整个图通过OnPaint()在绘图区域内绘制。一旦单击“计算”按钮，函数OnCompute()将调用Kruskal()来计算最小生成树，并调用ShowResults()来显示结果。

主引擎是Kruskal()，它应用Kruskal算法来计算最小生成树。以权重矩阵、生成树矩阵和从图生成的最小生成树的代价形式表示的最小生成树结果，通过ShowResults()显示。在计算最小生成树时，Kruskal()调用SortEdges()将所有边按升序排序。所选边以蓝色绘制，同时其权重值被迭代累加并存储在MST_cost中。由Initialize()生成一个在Windows中位置随机且边权重随机确定的新图。该图随后通过OnPaint()在Windows中绘制。另一个函数UpdateNodes()用于绘制其参数中指定的节点。

```cpp
// Code5A.h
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
```

![](img/a8606142bc4a7ea7790e3e66c279b754_156_0.png)

## 图5.6 Code5A的组织结构。

```cpp
class CCode5A: public CFrameWnd
{
private:
    CButton bNGraph, bCompute;
    CPoint Home, End;
    CFont fCourier, fArial;
    CListCtrl tWeight, tST;
    int mEdges;
    int graph_edge[N+1][N+1];
    int tree[N+1][N+1];
    int sets[N+1][N+1];
    int top[N+1];
    int MSTcost;
public:
    CCode5A();
    ~CCode5A();
    afx_msg void OnPaint();
    afx_msg void OnCompute();
    afx_msg void OnNewGraph();
    void Kruskal(), ShowResults(), SortEdges(), Initialize(), UpdateNodes();
    void InitToolBar(int);
    DECLARE_MESSAGE_MAP();
};
```

```cpp
typedef struct
{
    CPoint Home;
    CRect rct;
} NODE;
NODE v[N+1];
```

```cpp
typedef struct
{
    int Wt;
    bool ST;
} EDGE;
EDGE e[N+1][N+1];
```

```cpp
class CMyWinApp: public CWinApp
{
public:
    virtual BOOL InitInstance();
};
CMyWinApp MyApplication;

BOOL CMyWinApp::InitInstance()
{
    m_pMainWnd = new CCode5A;
    m_pMainWnd->ShowWindow(m_nCmdShow);
    return TRUE;
}
```

```cpp
// Code5A.cpp
#include "Code5A.h"
BEGIN_MESSAGE_MAP(CCode5A, CFrameWnd)
    ON_WM_PAINT()
    ON_BN_CLICKED(IDC_COMPUTE, OnCompute)
    ON_BN_CLICKED(IDC_NGRAPH, OnNewGraph)
END_MESSAGE_MAP()

CCode5A::CCode5A()
{
    Home = CPoint(30, 100);
    End = CPoint(500, 700);
    Create(NULL, L"Kruskal's Algorithm for Minimum Spanning Tree",
           WS_OVERLAPPEDWINDOW, CRect(0, 0, 1000, 800));
    bNGraph.Create(L"New Graph", WS_CHILD | WS_VISIBLE | BS_DEFPUSHBUTTON,
                   CRect(CPoint(30, 30), CSize(180, 40)), this, IDC_NGRAPH);
    bCompute.Create(L"Compute", WS_CHILD | WS_VISIBLE | BS_DEFPUSHBUTTON,
                    CRect(CPoint(Home.x + 200, 30), CSize(180, 40)),
                    this, IDC_COMPUTE);
    fArial.CreatePointFont(100, L"Arial");
    fCourier.CreatePointFont(60, L"Courier");
    Initialize();
}
```

```cpp
void CCode5A::Initialize()
{
    int i, j;
    double distance;
    tWeight.DestroyWindow();
    tST.DestroyWindow();
    srand(time(0));
    for (i = 1; i <= N; i++)
    {
        v[i].Home.x = Home.x + 20 + rand() % (End.x - Home.x - 50);
        v[i].Home.y = Home.y + 20 + rand() % (End.y - Home.y - 50);
        v[i].rect = CRect(CPoint(v[i].Home.x - 10, v[i].Home.y - 10),
                          CSize(25, 25));
    }
    nEdges = 0;
    for (i = 1; i <= N; i++)
    {
        e[i][i].Wt = 0;
        e[i][i].ST = 0;
        for (j = i + 1; j <= N; j++)
        {
            distance = sqrt(pow(double(v[i].Home.x - v[j].Home.x), 2)
                            + pow(double(v[i].Home.y - v[j].Home.y), 2));
            e[i][j].ST = 0;
            e[j][i].ST = 0;
            if (distance < R)
            {
                e[i][j].Wt = 1 + rand() % 99;
                nEdges++;
                graph_edge[nEdges][1] = i;
                graph_edge[nEdges][2] = j;
                graph_edge[nEdges][3] = e[i][j].Wt;
            }
            else
                e[i][j].Wt = 99;
            e[j][i].Wt = e[i][j].Wt;
        }
    }
}
```

```cpp
void CCode5A::OnNewGraph()
{
    Initialize();
    Invalidate();
}
```

```cpp
void CCode5A::OnPaint()
{
    CPaintDC dc(this);
    CString s;
    int i, j;

    CPoint mPoint;
    CPen mPen(PS_SOLID, 3, RGB(0, 0, 0));
    CPen qPen(PS_SOLID, 1, RGB(150, 150, 150));
    dc.SelectObject(mPen);
    dc.Rectangle(Home.x - 10, Home.y - 10, End.x + 10, End.y + 10);
    dc.SelectObject(qPen);
    dc.SelectObject(fCourier);
    for (i = 1; i <= N; i++)
    {
        for (j = 1; j <= N; j++)
        {
            if (e[i][j].Wt != 99)
            {
                dc.MoveTo(v[i].Home);
                dc.LineTo(v[j].Home);
                s.Format(L"%d", e[i][j].Wt);
                dc.TextOut((v[i].Home.x + v[j].Home.x) / 2,
                           (v[i].Home.y + v[j].Home.y) / 2, s);
                mPoint = CPoint((v[i].Home.x + v[j].Home.x) / 2,
                                (v[i].Home.y + v[j].Home.y) / 2);
            }
        }
    }
    UpdateNodes();
}
```

```cpp
void CCode5A::UpdateNodes()
{
    CClientDC dc(this);
    CString s;
    CPen mPen(PS_SOLID, 3, RGB(0, 0, 0));
    dc.SelectObject(mPen);
    dc.SelectObject(fArial);
    for (int i = 1; i <= N; i++)
    {
        dc.Rectangle(v[i].rect);
        s.Format(L"%d", i);
        dc.TextOut(v[i].Home.x - 5, v[i].Home.y - 5, s);
    }
}
```

```cpp
void CCode5A::ShowResults()
{
    CClientDC dc(this);
    CString s;
    int i, j;
    tWeight.Create(WS_VISIBLE | WS_CHILD | WS_DLGFRAME | LVS_REPORT |
                   LVS_NOSORTHEADER,
                   CRect(CPoint(End.x - 30, Home.y), CSize(355, 200)),
                   this, IDC_TWEIGHT);
    tWeight.InsertColumn(0, L"", LVCFMT_CENTER, 1);
    tST.Create(WS_VISIBLE | WS_CHILD | WS_DLGFRAME | LVS_REPORT |
               LVS_NOSORTHEADER,
               CRect(CPoint(End.x + 30, Home.y - 250), CSize(355, 200)),
               this, IDC_TST);
    tST.InsertColumn(0, L"", LVCFMT_CENTER, 1);
    for (j = 1; j <= N; j++)
    {
        s.Format(L"%d", j);
        tWeight.InsertColumn(j, s, LVCFMT_CENTER, 35);
        s.Format(L"%d*", j);
        tST.InsertColumn(j, s, LVCFMT_CENTER, 35);
    }
    for (i = 1; i <= N; i++)
    {
        for (j = 0; j <= N; j++)
        {
            if (j == 0)
            {
                s.Format(L"%d", i);
                tWeight.InsertItem(i - 1, s, 0);
                s.Format(L"%d*", i);
                tST.InsertItem(i - 1, s, 0);
            }
            if (j > 0)
            {
                s.Format(L"%d*", e[i][j].Wt);
                tWeight.SetItemText(i - 1, j, s);
                s.Format(L"%d*", (e[i][j].ST ? e[i][j].Wt : 0));
                tST.SetItemText(i - 1, j, s);
            }
        }
    }
    UpdateNodes();
    s.Format(L"Cost=%d", MSTcost);
    dc.TextOut(End.x + 30, Home.y - 50, s);
    dc.TextOut(End.x + 30, Home.y - 20, L"Weight Matrix*");
    dc.TextOut(End.x + 30, Home.y + 230, L"Spanning Tree matrix");
}
```

```cpp
void CCode5A::OnCompute()
{
    Kruskal();
    ShowResults();
}
```

```cpp
void CCode5A::SortEdges()
{
    int i, j, t;
    for (i = 1; i <= nEdges - 1; i++)
    {
        for (j = 1; j <= nEdges - 1; j++)
        {
            if (graph_edge[j][3] > graph_edge[j + 1][3])
            {
                t = graph_edge[j][1];
                graph_edge[j][1] = graph_edge[j + 1][1];
                graph_edge[j + 1][1] = t;
                t = graph_edge[j][2];
                graph_edge[j][2] = graph_edge[j + 1][2];
                graph_edge[j + 1][2] = t;
                t = graph_edge[j][3];
                graph_edge[j][3] = graph_edge[j + 1][3];
                graph_edge[j + 1][3] = t;
            }
        }
    }
}
```

