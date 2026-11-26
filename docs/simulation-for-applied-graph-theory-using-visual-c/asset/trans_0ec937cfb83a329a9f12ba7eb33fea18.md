

一旦路径确定，设备便指示驾驶员沿路一街一街地行驶，直至抵达目的地。

## 4.4.1 Code4C: 实现微型GPS

Code4C 是针对 k 最短路径问题的 Dijkstra 算法实现，该问题旨在寻找一对节点之间 k 条不同的最短路径。该项目展示了一个简单的 GPS 模型，用于显示源节点与目标节点之间三条不同的路线。该项目生成的是 GPS 的离线版本，其中不包含有关驾驶员当前坐标的实时数据。

图 4.7 显示了 Code4C 的示例输出。输出包含用于绘制图形的绘图区域和用于显示路由信息的列表视图窗口。绘图区域中有 20 个节点，v0 和 v19 作为其目标节点。程序生成从 v0 到 v11 的三条不同的最短路径。图中的每条路径称为一条公交线路（bus），定义为图中从源节点到其目标节点的唯一路径。输出还在列表视图窗口中显示三条公交线路的路径信息。

Code4C 实现了 Dijkstra 算法来查找所有三条最短路径。第一条公交线路（bus）是从包含 20 个节点的原始图 G 中获得的。一旦路径被绘制出来，路径上的边就被移除，以将 G 缩减为 G'。Dijkstra 算法再次应用于 G' 以生成第二条公交线路，其边集与第一条路径不同。接下来，移除第二条公交线路沿线的边，以将 G' 缩减为 G"。同样，使用 Dijkstra 算法计算 G" 的最短路径，以生成第三条公交线路。

该程序只有一个名为 CCode4C 的类，其源文件为 Code4C.h 和 Code4C.cpp。Code4C 中的大部分代码都源自 Code4A，尽管 Code4C 支持一对节点之间的多条最短路径，而 Code4A 只有一条。这是 GPS 设备的机制，以防第一条最短路径不可用时需要备选路线。

表 4.3 列出了 Code4C 中的一些常用变量和对象。名为 BUS 的结构体在名为 Bus 的数组中包含不同的公交线路（bus），以成功绘制路径

| Variable | Type | Description |
|---|---|---|
| bNGraph | CButton | 用于生成新图的按钮 |
| bCompute | CButton | 计算最短路径 |
| Bus[i].path[k] | int | Bus i 中的路径 k |
| Bus[i].nNodes | int | Bus i 中的节点数 |
| Bus[i].sp | int | Bus i 的总成本 |
| home | CPoint | 矩形网格区域的左上角 |
| v[i].w[j] | int | (vi, vj) 之间的权重 |
| v[i].sp[j] | int | (vi, vj) 之间的最短路径 |
| fr[i] | bool | vi 的标志状态 |
| LinkRange | constant | 图中两个节点之间邻接范围的阈值 |
| N | constant | 图中的节点数 |
| nBus | int | 成功公交线路的数量 |
| Sv, Dr | int | 源节点，目标节点 |
| Pv | int | 当前节点的前驱节点 |
| pBus[i] | CPen | Bus i 的笔颜色 |
| table | CListCtrl | 用于显示成功公交线路的表格 |

Code4C
在节点之间显示多条最短路径的简单全球定位系统（GPS）

Code4C.h
Code4C.cpp
类名：CCode4C

- CCode4C(): 构造函数，创建主窗口、新建图按钮，并初始化一些变量
- OnLButtonDown(): 通过鼠标左键单击在图中选择源节点和目标节点
- Dijkstra(): 应用 Dijkstra 算法计算从源节点到其目标节点的最短路径
- GetCUN(): 从当前节点计算最近的未标记节点
- DrawPath(): 在图中绘制从源节点到其目标节点的最短路径
- OnPaint(): 绘制初始显示，由 Initialize() 分配的节点和边组成
- ShowTable(): 创建两个列表视图窗口，用于显示最短路径和权重图矩阵
- OnNewGraph(): 用新值重置图，绘制图，并创建列表视图窗口以显示公交线路
- DrawNode(): 在图中绘制一个节点
- Initialize(): 初始化图的节点和边，并为公交线路分配初始值
- DisplaySetup(): 初始化用于显示公交线路的笔和字体

### 图 4.8 Code4C 的组织结构。

在源节点和目标节点之间。在我们的应用程序中，Bus 与 BUS 的成员相关联，即数组 Path，它是其路径沿线的节点数 nNodes，以及 sp，即其总成本。

图 4.8 是 Code4C 的组织结构图。微型 GPS 系统从构造函数 CCode4C() 开始，它创建主窗口和新建图按钮。该函数还调用 DisplaySetup() 和 OnNewGraph()，前者设置常用显示变量并创建图，后者创建图。OnNewGraph() 调用 Initialize()，它通过向节点分配随机坐标和向图的边分配随机权重来创建图。初始图通过 OnPaint() 显示和更新。

此处采用与 Code4B 中相同的方法来选择源节点-目标节点。事件 ON_WM_LBUTTONDOWN() 检测鼠标左键单击，其在 Windows 中的位置由 CPoint 对象 pt 返回。对象值通过 v[i].rect PtInRect() 进行检查。源节点通过 bFlag = 1 标识，而目标节点的 bFlag = 2。

Dijkstra() 使用 Dijkstra 算法计算最短路径。在选择第二个节点后调用此函数，同时使用 DrawPath() 绘制从源节点到其目标节点的公交线路。第一条公交线路完成后，其信息会更新并在列表视图窗口中显示。此外，第一条公交线路的边会从原始图 G 中移除。边的移除由 Initialize() 执行，方法是给边赋值 99。

第二条公交线路是通过引用缩减图 G' 对第一条公交线路的重复。因此，计算节点之间的新最短路径时会考虑到第一条路径沿途存在非相邻节点的事实。程序随后计算出明确避开第一条最短路径的新最短路径。同样，第三条最短路径通过将第一条和第二条最短路径沿线边的权重清零来计算和绘制。

完整的代码清单如下。

```
//Code4C.h
#include <afxwin.h>
#include <afxcmn.h>
#include <fstream>
#define IDC_TABLE 500
#define IDC_NGRAPH 501
#define W 20
#define LinkRange 200

class CCode4C:public CFrameWnd
{
private:
    int Sv,Dv,nBus,bFlag;
    int CColor;
    int Pv[N+1];
    bool fv[N+1];
    CButton bNGraph;
    CPen pBus[N+1];
    CPoint home, end;
    CFont fHelvetica,fArial;
    CListCtrl table;
    typedef struct
    {
        CPoint home;
        CRect rect;
        int wt[N+1];
        int sp[N+1];
    } NODE;
    NODE V[N+1];
    typedef struct
    {
        int Path[N+1];
        int nNodes;
        int sp;
    } BUS;
    Bus Bus[N+1];
public:
    CCode4C();
    ~CCode4C()
    {}
    int GetCUN();
    void Dijkstra(), DrawPath(), DrawNode(int);
    void Initialize(), ShowTable(), DisplaySetup();
    afx_msg void OnPaint();
    afx_msg void OnLButtonDown(UINT, CPoint);
    afx_msg void OnNewGraph();
    DECLARE_MESSAGE_MAP()
};
class CMyWinApp:public CWinApp
{
public:
    virtual BOOL InitInstance();
};
CMyWinApp MyApplication;
BOOL CMyWinApp::InitInstance()
{
    m_pMainWnd = new CCode4C;
    m_pMainWnd->ShowWindow(m_nCmdShow);
    return TRUE;
}
//Code4C.h
#include "Code4C.h"
BEGIN_MESSAGE_MAP(CCode4C, CFrameWnd)
ON_WM_PAINT()
ON_WM_LBUTTONDOWN()
ON_BN_CLICKED(IDC_NGRAPH, OnNewGraph)
END_MESSAGE_MAP()
CCode4C::CCode4C()
{
    home = CPoint(30, 100); end = CPoint(500, 700);
    Create(NULL, "Mini GIS", WS_OVERLAPPEDWINDOW, CRect(0, 0, 1100, 800));
    bNGraph.Create(_T("New Graph"), WS_CHILD | WS_VISIBLE |
    BS_DEFPUSHBUTTON, CRect(CPoint(home.x, home.y - 60), CSize(180, 40)), this,
    IDC_NGRAPH);
    DisplaySetup(); OnNewGraph();
}
void CCode4C::OnNewGraph()
{
    CString s[] = {"Bus", "S", "D", "SP", "N", "Path"};
```

