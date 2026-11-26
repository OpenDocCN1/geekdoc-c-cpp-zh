

![](img/a8606142bc4a7ea7790e3e66c279b754_107_0.png)

FIGURE 4.2 八节点图上的 Dijkstra 算法解。

与自身的代价设为 0。由于 $v_i$ 是其唯一邻居，该节点被标记为最小代价 5，即 $(v_1, v_j)$ 中的权重。接下来，计算从 $v_2$ 到其邻居 $\{v_3, v_4, v_5\}$ 的最小代价，得到 $C(v_2, v_3) = 14$、$C(v_2, v_4) = 12$ 和 $C(v_2, v_5) = 7$，其中 $C(v_2, v_7) = 7$ 最低。这标记了 $v_5$，并计算其到邻居 $\{v_7, v_8\}$ 的代价，得到 $C(v_5, v_7) = 11$、$C(v_5, v_8) = 12$ 和 $C(v_5, v_9) = 10$。在此例中，$C(v_5, v_7) = 11$ 覆盖了 $C(v_2, v_7) = 12$，因为前者更低。最后，代价 $C(v_9, v_{10}) = 12$ 和 $C(v_9, v_{11}) = 11$ 将路径带到 $v_4$，最终解为 $SP(v_1, v_4) = 11$，路径为 $v_1 \rightarrow v_2 \rightarrow v_5 \rightarrow v_9 \rightarrow v_4$。

## 4.2.2 Code4A：实现 Dijkstra 算法

Code4A 是 Dijkstra 算法的实现，用于查找图中一对节点之间的最短路径。Code4A 的输出如图 4.3 所示，显示了框内随机分布的 20

![](img/a8606142bc4a7ea7790e3e66c279b754_108_0.png)

FIGURE 4.3 Code4A 输出。

个随机散布的节点。两个用于收集源节点和目标节点的编辑框作为输入。一旦单击“Compute SP”按钮，两个节点之间的最短路径（本例中为 SP(v_s, v_d)）将被计算并在图中显示。界面还允许通过“New Graph”按钮生成新图。

Code4A 只有一个名为 CCode4A 的类，包含两个源文件 Code4A.h 和 Code4A.cpp。在 Code4A.h 中，Sv 和 Dv 分别代表源节点和目标节点，其值从两个编辑框中获取。图的节点和边由结构 NODE 及其内容表示。还有两个名为 bNGraph（用于 New Graph）和 bCompute（用于 Compute SP）的按钮对象。其他重要对象和变量在表 4.1 中简要描述。

图 4.4 展示了程序中所有函数的设计组织。应用程序从构造函数 Code4A() 开始，它绘制主窗口和 New Graph 按钮，并初始化一些变量。构造函数调用 Initialize()，该函数通过给边分配随机坐标和权重来创建带有 n 个节点的新图。每个节点使用 DrawNode() 绘制，整个图通过 OnPaint() 在绘图区内绘制。

该程序的输入分别是从编辑框 eSv 和 eDv 中收集的源节点和目标节点。编辑框位于 Initialize() 中，其值在 OnCompute() 中读取。

该应用程序的主引擎是 Dijkstra()，它应用 Dijkstra 算法来计算最短路径。从源节点到目标节点的最短路径通过 DrawPath() 显示。在计算最短路径时，Dijkstra() 反复调用 GetCUN() 从当前节点获取最近的未标记节点。

Initialize() 生成一个在 Windows 中随机定位且边上具有随机确定权重的新图。该图随后通过 OnPaint() 在 Windows 中绘制。另一个函数 DrawNode() 用于绘制其参数中指定的节点。

Code4A 的完整代码清单如下。

```
// Code4A.h
#include <afxwin.h>
#include <math.h>
#define N 20
#define LinkRange 200
#define IDC_NGRAPH 500
#define IDC_COMPUTE 501
```

表 4.1 Code4A 中的重要对象/变量及其描述

| 变量 | 类型 | 描述 |
| :--- | :--- | :--- |
| n | 常量 | 图中的节点数量 |
| LinkRange | 常量 | 图中两个节点之间邻接的范围 |
| Sv, Dv | int | 源节点，目标节点 |
| v[i][wl] | int | (v, v) 之间的权重 |
| v[i][sp[]] | int | (v, v) 之间的最短路径 |
| Pv | int 数组 | 当前标记节点的前驱节点 |
| fv | bool 数组 | 节点的标记状态，0 = 未标记，1 = 已标记 |
| home, end | CPoint | 绘图区域的左上角和右下角 |
| bNGraph | CButton | 用于生成新图的按钮 |
| bCompute | CButton | 用于计算最短路径的按钮 |

![](img/a8606142bc4a7ea7790e3e66c279b754_110_0.png)

FIGURE 4.4 显示所有函数的 Code4A 组织。

```
class CCode4A:public CFrameWnd
{
private:
    int idc;
    int Sv, Dv;
    int Pv[N+1];
    bool fv[N+1];
    CButton bNGraph, bCompute;
    CPoint home, end;
    CFont fHelvetica, fArial;
    CEdit eSv, eDv;
typedef struct
{
    CPoint home;
    CRect rc;
    int wt[N+1];
    int sp[N+1];
    NODE v[N+1];
};
public:
    CCode4A();
    ~CCode4A()    {}
    int GetCUN();
    void Dijkstra();
    void DrawPath(), Initialize(), DrawNode(int);
    afx_msg void OnPaint();
    afx_msg void OnNewGraph(), OnCompute();
    DECLARE_MESSAGE_MAP();
};
```

```
class CMyWinApp:public CWinApp
{
    public:
        virtual BOOL InitInstance();
    CMyWinApp MyApplication;
};
```

```
BOOL CMyWinApp::InitInstance()
{
    m_pMainWnd=new CCode4A;
    m_pMainWnd->ShowWindow(m_nCmdShow);
    return TRUE;
}
```

```
//Code4A.cpp
#include "Code4A.h"
```

```
BEGIN_MESSAGE_MAP(Code4A, CFrameWnd)
    ON_WM_PAINT()
    ON_BN_CLICKED(IDC_NGRAPH,OnNewGraph)
    ON_BN_CLICKED(IDC_COMPUTE,OnCompute)
END_MESSAGE_MAP()
```

```
CCode4A::CCode4A()
{
    idc=800;
    home=CPoint(30,100); end=CPoint(500,700);
    Create(NULL, "Dijkstra's Shortest Path Solution",
        WS_OVERLAPPEDWINDOW, CRect(0,0,1000,800));
    bNGraph.Create("New Graph","WS_CHILD | WS_VISIBLE |
    BS_DEFPUSHBUTTON, CRect(CPoint(30,30), CSize(180,40)), this, IDC_NGRAPH);
    Initialize();
    fArial.CreatePointFont(60, "Arial");
    fHelvetica.CreatePointFont(100, "Helvetica");
}
```

```
void CCode4A::Initialize()
{
    int i,j,K;
    double distance;
    eSv.DestroyWindow(); eDv.DestroyWindow(); bCompute.DestroyWindow();
    bCompute.Create(L"Compute SP",WS_CHILD | WS_VISIBLE
    | BS_DEFPUSHBUTTON,CRect (CPoint (end.x-50,30),CSize(180,40)),
    this,IDC_COMPUTE);
    eSv.Create(WS_CHILD | WS_VISIBLE | WS_BORDER | SS_CENTER,
    CRect(CPoint (home.x-350,20),CSize(50,25)),this,idc++);
    eDv.Create(WS_CHILD | WS_VISIBLE | WS_BORDER | SS_CENTER,
    CRect(CPoint(home.x+350,50),CSize(50,25)),this,idc++);
    srand(time(0));
    for (i=1;i<=n;i++)
    {
        v[i].home.x=home.x+20+rand()%(end.x-home.x-50);
        v[i].home.y=home.y+20+rand()%(end.y-home.y-50);
        v[i].rect=CRect(v[i].home.x,v[i].home.y,v[i].home.x+25,v[i].
        home.y+25);
    }
    for (i=1;i<=n;i++)
    {
        v[i].wt[i]=0;
        for (j=i+1;j<=n;j++)
        {
            distance=sqrt(pow((double)(v[i].home.x-v[j].
            home.x),2)+pow((double)(v[i].home.y-v[j].home.y),2));
            if (distance<=LinkRange)
            v[i].wt[j]=i+rand()%9;
            else
            {
                v[i].wt[j]=99;
                v[j].wt[i]=v[i].wt[j];
            }
        }
    }
    Sv=0; Dv=0;
}
```

```
void CCode4A::DrawNode(int u)
{
    CClientDC dc(this);
    CString s;
    CPen ps;
    CPen pBlack(PS_SOLID,2,RGB(0,0,0));
    CPen pRed(PS_SOLID,3,RGB(200,0,0));
    if (u==Sv || u==Dv)
    dc.SelectObject(pRed);
    else
    dc.SelectObject(pBlack);
    pt=v[u].home;
    dc.Rectangle(v[u].rect);
    s.Format(L"%d",u); dc.TextOut(pt.x+5,pt.y+5,s);
}
```

```
void CCode4A::OnPaint()
{
    CPaintDC dc(this);
    CString s;
    CRect rct;
    CPen rPen(PS_SOLID,3,RGB(0,0,0));
    CPen mPen(PS_SOLID,2,RGB(0,0,0));
    CPen qPen(PS_SOLID,1,RGB(100,100,100));
    CPoint mPoint,pt;
    int i,j;
    dc.SelectObject(rPen);
    dc.Rectangle(home.x-10, home.y-10, end.x+10, end.y+10);
    dc.SelectObject(qPen);
    dc.SelectObject(mPen);
    for (i=1;i<=N;i++)
        for (j=1;j<=N;j++)
        {
            if (v[i].wt[j])
            {
                dc.MoveTo(CPoint(v[i].home));
                dc.LineTo(CPoint(v[j].home));
                mPoint=CPoint((v[i].home.x+v[j].home.x)/2,
                (v[i].home.y+v[j].home.y)/2);
                s.Format(_T("%d"),v[i].wt[j]);
                dc.TextOut(mPoint.x,mPoint.y,s);
            }
        }
    dc.SelectObject(fHelvetica); dc.SelectObject(mPen);
    for (i=1;i<=N;i++)
        DrawNode(i);
    dc.TextOut(home.x+300,25,L"Source");
    dc.TextOut(home.x+280,55,L"Destination");
}
```

```
int CCode4A::GetCUN()
{
    int minDistance=99;
    int cun;
    for (int i=1;i<=N;i++)
        if ((!fv[i]) && (minDistance>=v[Sv].sp[i]))
        {
            minDistance=v[Sv].sp[i];
            cun=i;
        }
    return cun;
}
```

```
void CCode4A::Dijkstra()
{
    int cun; //closest unmarked node
    int count=0;
    //initialize
    for (int i=1;i<=N;i++)
        fv[i]=false;
}
```

