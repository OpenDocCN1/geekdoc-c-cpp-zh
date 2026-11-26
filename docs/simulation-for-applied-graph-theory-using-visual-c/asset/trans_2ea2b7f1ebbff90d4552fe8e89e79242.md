
随机过程。只需在程序开始时初始化一次时钟即可。理想的做法是在构造函数中完成此操作。

随机数由 rand() 生成。该函数返回 0 到常量 RAND_MAX 之间的正整数值，RAND_MAX 的值为 32,767。有用的运算符 %（取模）增强了 rand()，用于在特定区间内生成随机数。这个数学运算符在一个数除以另一个数时返回一个数。

例如，

- rand()%10 生成 0 到 10 之间的数
- 50 + rand()%100 生成 50 到 149 之间的数
- (double)rand()/(1 + rand()) 生成 0 到 1 之间的 double 值
- sin((double)rand()) 生成 0 到 1 之间的 double 值

本书将大量使用函数 rand()，主要用于生成图中节点的 (x, y) 随机坐标。

## 2.7.4 Code2C: 显示图

Code2C 是一个用于创建和显示带界面的图的项目，使用了第 2.6 节讨论的 Windows 资源。该项目包含使用编辑框、按钮、列表视图窗口和绘图区域，以支持图的显示。该项目提供一个加权图，其大小可由用户通过在编辑框中输入来确定。图是通过随机散布的节点生成的。

节点之间的边根据节点的邻接状态绘制：如果一对节点之间的距离小于名为 LinkRange 的预定阈值，则存在一条边。如果边存在，则其权重随机给出。

图 2.20 显示了该项目的示例输出，展示了一个带有 n = |V| = 10 的图 G(V, E)，图的权重矩阵在列表视图窗口中显示为输出。图中节点的数量是从编辑框读取的输入值。图的绘图区域由 CPoint 对象 home 和 end 界定，分别位于左上角和右下角。

有两个名为“Draw Graph”和“New Graph”的推送按钮。单击第一个按钮时，它根据编辑框中的输入值绘制初始图。单击第二个按钮时，它销毁第一个按钮，并使用节点和边的新位置重新绘制图。任何 Windows 对象都可以通过名为 DestroyWindow() 的函数销毁。边的权重是随机生成的 1 到 9 之间的数字。值为 99 的边是象征性的；该值表示一对节点之间的边不存在。

项目 Code2C 的源文件为 Code2C.h 和 Code2C.cpp。应用程序类是 CCode2C。该应用程序关联三个事件，即主窗口中输出的显示、用于计算图的推送按钮单击，以及用于重新绘制图的另一个推送按钮单击。

表 2.4 描述了 Code2C 中的重要对象和变量，而项目的组织结构如图 2.21 所示。构造函数 Code2C() 构建窗口并创建 eNodes 以从用户处收集节点数量。它还创建 button1 以获取此值，并通过 Initialize() 继续创建图。后者函数为节点和节点之间的边生成随机位置。图通过 OnPaint() 显示，该函数通过 ShowTable() 生成权重矩阵。第二个按钮是 button2，它通过使用新的随机位置重置图来刷新窗口。

### 表 2.4 Code2C 中的重要对象和变量

| 变量 | 类型 | 描述 |
| :--- | :--- | :--- |
| eNodes | CEdit | 节点数量的输入 |
| button1, button2 | CButton | 用于计算图和重新绘制新图的按钮 |
| home, end | CPoint | 绘图区域的左上角和右下角 |
| table | CListCtrl | 用于显示权重矩阵的列表视图表 |
| v | NODE | 图的一个节点 |

![](img/a8606142bc4a7ea7790e3e66c279b754_55_0.png)

图 2.21 Code2C 的组织结构。

界面首先要求用户提供图中节点数量的输入值。使用该值后，单击“绘图”按钮会立即通过 Initialize() 和 OnPaint() 生成图。函数 Initialize() 通过生成节点坐标并使用随机数为边分配权重值来创建图。图通过 OnPaint() 显示，其中包括对 DrawNode() 的调用以绘制图的节点。每当单击“新建图”按钮时，图就会刷新，这会调用 Initialize() 和 Invalidate()。输出函数 ShowTable() 创建一个列表视图窗口以显示图的权重矩阵。

Code2C.h 和 Code2C.cpp 的完整代码清单如下：

```
//Code2C.h
#include <afxwin.h>
#include <afxcmn.h>
#include <fstream>
#define N 20        //max #nodes
#define LinkRange 200   //transmission range
#define IDC_BUTTON1 501
#define IDC_BUTTON2 502
```

```
class CCode2C: public CFrameWnd
{
private:
    int n;
    CEdit eNodes;
    CButton button1,button2;
    CPoint home,end;
    CFont fHelvetica,fArial;
    CListCtrl table;
    typedef struct
    {
        CPoint home;
        CRect rect;
        int wt[N+1];
    } NODES;
    NODES v[N+1];
public:
    CCode2C();
    ~CCode2C();
    void Initialize(),NewGraph(),DrawNode(int),ShowTable();
    afx_msg void OnPaint();
    afx_msg void OnCompute();
    DECLARE_MESSAGE_MAP()
};
```

```
class CMyWinApp:public CWinApp
{
public:
    virtual BOOL InitInstance();
};
CMyWinApp MyApplication;
```

```
BOOL CMyWinApp::InitInstance(void)
{
    m_pMainWnd=new CCode2C;
    m_pMainWnd->ShowWindow(m_nCmdShow);
    return TRUE;
}
```

```
//Code2C: Graph
#include "Code2C.h"
BEGIN_MESSAGE_MAP(CCode2C,CFrameWnd)
    ON_WM_PAINT()
    ON_BN_CLICKED (IDC_BUTTON1,OnCompute)
    ON_BN_CLICKED (IDC_BUTTON2,NewGraph)
END_MESSAGE_MAP()
```

```
CCode2C::CCode2C()
{
    CString s;
    home=CPoint(30,100); end=CPoint(500,700);
    fArial.CreatePointFont(60,L"Arial");
    fHelvetica.CreatePointFont(100,L"Helvetica");
    Create(NULL,L"Graph",WS_OVERLAPPEDWINDOW,CRect(0,0,1000,800));
    button1.Create(L"Draw Graph",WS_CHILD | WS_VISIBLE |
        BS_DEFPUSHBUTTON,
        CRect(CPoint(30,30),CSize(180,40)),this,IDC_BUTTON1);
    eNodes.Create(WS_CHILD | WS_VISIBLE | WS_BORDER | SS_CENTER,
        CRect(CPoint(home.x+30,home.y-60),CSize(100,25)),this,401);
}
```

```
void CCode2C::OnCompute()
{
    CString s;
    eNodes.GetWindowText(s); n=_ttoi(s);
    n=(n>N || n<=1)?N:n;
    Initialize();
}
```

```
void CCode2C::Initialize()
{
    int i,j;
    double distance;
    button1.DestroyWindow(); button2.DestroyWindow();
    button2.Create(L"New Graph",WS_CHILD | WS_VISIBLE |
        BS_DEFPUSHBUTTON,
        CRect(CPoint(30,30),CSize(180,40)),this,IDC_BUTTON2);
    srand(time(0));
    for (i=1;i<=n;i++)
    {
        v[i].home.x=home.x+20+rand()%(end.x-home.x-50);
        v[i].home.y=home.y+20+rand()%(end.y-home.y-50);
        v[i].rect=CRect(v[i].home,v[i].home.x+25,v[i].home.y+25);
    }
    for (i=1;i<n;i++)
    {
        v[i].wt[i]=0;
        for (j=i+1;j<=n;j++)
        {
            distance=sqrt( pow( (double) (v[i].home.x-v[j].home.x),2 )
            +pow( (double) (v[i].home.y-v[j].home.y),2 ));
            if (distance<=LinkRange)
                v[i].wt[j]=1+rand()%9;
            else
                v[i].wt[j]=99;
            v[j].wt[i]=v[i].wt[j];
        }
        Invalidate();
        ShowTable();
    }
}
```

```
void CCode2C::OnPaint()
{
    CPaintDC dc(this);
    CString s;
    CRect rct;
    CPen rPen(PS_SOLID,3,RGB(0,0,0));
    CPen mPen(PS_SOLID,2,RGB(0,0,0));
    CPen qPen(PS_SOLID,1,RGB(100,100,100));
    CPoint mPoint,pt;
    int i,j;
    dc.SelectObject(fHelvetica);
    dc.TextOutW(home.x+260,home.y-55,L"#Nodes (2-20)");
    dc.SelectObject(rPen);
    dc.Rectangle(home.x-10,home.y-10,end.x+10,end.y+10);
    dc.SelectObject(qPen);
    dc.SelectObject(fArial);
    for (i=1;i<=n;i++)
        for (j=i+1;j<=n;j++)
        {
            if (v[i].wt[j]!=99)
            {
                dc.MoveTo(CPoint(v[i].home));
                dc.LineTo(CPoint(v[j].home));
                mPoint=CPoint((v[i].home.x+v[j].home.x)/2,
                (v[i].home.y+v[j].home.y)/2);
                s.Format(L"%d",v[i].wt[j]);
                dc.TextOut(mPoint.x,mPoint.y,s);
            }
        }
    for (i=1;i<=n;i++)
        DrawNode(i);
}
```

```
void CCode2C::DrawNode(int u)
{
    CClientDC dc(this);
    CString s;
    CPoint pt;
}
```
