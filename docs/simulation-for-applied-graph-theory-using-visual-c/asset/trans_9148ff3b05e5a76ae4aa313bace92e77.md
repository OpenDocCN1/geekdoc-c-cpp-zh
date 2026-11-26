

![](img/a8606142bc4a7ea7790e3e66c279b754_87_0.png)

图 3.7 Code3B 的代码组织

```cpp
#include <afxcmn.h>
#define N 20
#define IDC_NGRAPH 500
#define IDC_COMPUTE 501
class CCode3B : public CFrameWnd
{
private:
    int idc, vColor[N + 1];
    int n, Kmax, adjRange;
    CPen pColor[N + 1];
    CButton BnGraph, bCompute;
    CPoint home, end;
    CFont fArial18, fArial10;
    CListCtrl table;
    CEdit eN, eAdj;
    CStatic sN, sAdj;
```

```cpp
typedef struct
{
    CPoint home;
    CRect rct;
    BOOL adj[N + 1];
    int color;
} NODE;
NODE v[N + 1];
```

```cpp
public:
    CCode3B();
    ~CCode3B();
    void Initialize(), NodeUpdate(int), ShowTable();
    afx_msg void OnPaint();
    afx_msg void OnLButtonDown(UINT, CPoint);
    afx_msg void OnNewGraph(), OnCompute();
    DECLARE_MESSAGE_MAP()
};
```

```cpp
class CMyWinApp : public CWinApp
{
public:
    virtual BOOL InitInstance();
};
CMyWinApp MyApplication;
```

```cpp
BOOL CMyWinApp::InitInstance()
{
    m_pMainWnd = new CCode3B;
    m_pMainWnd->ShowWindow(m_nCmdShow);
    return TRUE;
}
```

```cpp
// Code3B.cpp
#include "Code3B.h"
BEGIN_MESSAGE_MAP(CCode3B, CFrameWnd)
    ON_WM_PAINT()
    ON_BN_CLICKED(IDC_NGRAPH, OnNewGraph)
    ON_BN_CLICKED(IDC_COMPUTE, OnCompute)
END_MESSAGE_MAP()
```

```cpp
CCode3B::CCode3B()
{
    CPoint bHome = CPoint(30, 20);
    idc = 800;
    home = CPoint(30, 140);
    end = CPoint(500, 740);
    Create(NULL, L"Vertex coloring: Greedy algorithm",
        WS_OVERLAPPEDWINDOW, CRect(0, 0, 1000, 800));
    BnGraph.Create(L"New Graph", WS_CHILD | WS_VISIBLE |
        BS_DEFPUSHBUTTON,
        CRect(bHome, CSize(180, 40)), this, IDC_NGRAPH);
    bCompute.Create(L"Assign Colors", WS_CHILD | WS_VISIBLE |
        BS_DEFPUSHBUTTON,
        CRect(CPoint(bHome.x, bHome.y + 50), CSize(180, 40)), this, IDC_COMPUTE);
    sN.Create(L"#Nodes (5-20) ", WS_VISIBLE | SS_CENTERIMAGE |
        SS_RIGHT,
        CRect(CPoint(bHome.x + 200, bHome.y), CSize(200, 30)), this,
        IDC_STATIC);
    eN.Create(WS_CHILD | WS_VISIBLE | WS_BORDER | SS_CENTER,
        CRect(CPoint(bHome.x + 410, bHome.y), CSize(50, 30)), this,
        idc++);
    sAdj.Create(L"Adjacency Range (D:250) ", WS_VISIBLE |
        SS_CENTERIMAGE | SS_RIGHT, CRect(CPoint(bHome.x + 200, bHome.y + 35),
        CSize(200, 30)), this, IDC_STATIC);
    eAdj.Create(WS_CHILD | WS_VISIBLE | WS_BORDER | SS_CENTER,
        CRect(CPoint(bHome.x + 410, bHome.y + 35), CSize(50, 30)), this,
        idc++);
    fArial10.CreateFont(100, L"Arial");
    fArial18.CreateFont(80, L"Arial");
    int color[] = { RGB(150, 150, 150),
        RGB(0, 0, 0), RGB(0, 0, 200),
        RGB(0, 0, 0), RGB(0, 200, 0),
        RGB(200, 200, 0), RGB(0, 200, 200),
        RGB(200, 0, 200), RGB(200, 50, 150),
        RGB(100, 100, 255), RGB(250, 50, 255),
        RGB(100, 200, 50), RGB(250, 50, 0),
        RGB(0, 50, 250), RGB(100, 100, 255),
        RGB(250, 0, 50), RGB(50, 250, 0),
        RGB(50, 0, 250), RGB(0, 250, 50),
        RGB(255, 100, 100), RGB(100, 255, 100) };
    for (int i = 0; i < n; i++)
        if (i == 0)
            pColor[i].CreatePen(PS_SOLID, 1, color[i]);
        else
            pColor[i].CreatePen(PS_SOLID, 2, color[i]);
    Initialize();
}
```

```cpp
void CCode3B::Initialize()
{
    int i, j;
    double distance;
    CString s;
    s = "";
    eN.GetWindowText(s);
    n = _ttoi(s);
    n = ((n <= N) ? n : N);
    s = "";
    eAdj.GetWindowText(s);
    adjRange = _ttoi(s);
    adjRange = (adjRange == 0 ? 250 : adjRange);
    srand(time(0));
    for (i = 1; i <= n; i++)
    {
        v[i].home.x = home.x + 20 + rand() % (end.x - home.x - 50);
        v[i].home.y = home.y + 20 + rand() % (end.y - home.y - 50);
        v[i].rect = CRect(CPoint(v[i].home.x - 10, v[i].home.y - 10),
            CSize(25, 25));
    }
    for (i = 1; i <= n; i++)
    {
        v[i].adj[i] = 0;
        for (j = i + 1; j <= n; j++)
        {
            distance = sqrt(pow(double(v[i].home.x - v[j].home.x), 2)
                + pow(double(v[i].home.y - v[j].home.y), 2));
            v[i].adj[j] = v[j].adj[i] = (distance <= adjRange) ? 1 : 0;
            v[j].adj[i] = v[i].adj[j];
        }
    }
}
```

```cpp
void CCode3B::OnPaint()
{
    CPaintDC dc(this);
    CString s;
    int i, j;
    dc.SelectObject(&pColor[1]);
    dc.Rectangle(home.x - 10, home.y - 10, end.x + 10, end.y + 10);
    dc.SelectObject(&pColor[0]);
    for (i = 1; i <= n; i++)
        for (j = 1; j <= n; j++)
            if (v[i].adj[j])
            {
                dc.MoveTo(v[i].home);
                dc.LineTo(CPoint(v[j].home));
            }
    dc.SelectObject(&fArial10);
    dc.SelectObject(&pColor[1]);
    for (i = 1; i <= n; i++)
    {
        dc.Rectangle(v[i].rect);
        s.Format(L"%d", i);
        dc.TextOutW(v[i].home.x - 5, v[i].home.y - 5, s);
    }
}
```

```cpp
void CCode3B::OnNewGraph()
{
    Initialize();
    Invalidate();
}
```

```cpp
void CCode3B::OnCompute()
{
    int i, j, k;
    for (k = 1; k <= n; k++)
    {
        vColor[k] = 0;
        v[k].color = 0;
    }
    for (i = 1; i <= n; i++)
    {
        k = 1;
        if (i == 1)
            kMax = k;
        else
        {
            for (j = 1; j <= n; j++)
                if (v[i].adj[j])
                    if (k == v[j].color)
                        k++;
            v[i].color = k;
            vColor[k]++;
            if (kMax < k)
                kMax = k;
            NodeUpdate(i);
        }
    }
    ShowTable();
}
```

```cpp
void CCode3B::NodeUpdate(int i)
{
    CClientDC dc(this);
    CRect rt;
    CString s;
    int k = v[i].color;
    dc.SelectObject(&pColor[k]);
    dc.Rectangle(v[i].rect);
    s.Format(L"%d", i);    // display nodes in graph
    // display color info
    dc.TextOutW(v[i].home.x - 5, v[i].home.y - 5, s);
    rt = CRect(CPoint(end.x - 30, home.y - 25 * k), CSize(20, 20));
    dc.Rectangle(rt);
    dc.SelectObject(&fArial10);
    s.Format(L"%d", k);    // display channel number in rct
    dc.TextOutW(end.x + 35, home.y + 3 + 25 * k, s);
    // display nodes for given channel
    dc.TextOutW(end.x + 35 + 30 * k, home.y + 3 + 25 * k, s);
    s.Format(L"%d Colors", kMax);
    dc.TextOutW(end.x + 30, home.y - 3, s);
}
```

```cpp
void CCode3B::ShowTable()
{
    CString s;
    int i, j;
    CRect rt;
    table.DestroyWindow();
    // creates the list view window
    rt = CRect(CPoint(end.x + 220, home.y - 10), CSize(250, 300));
    table.Create(WS_VISIBLE | WS_CHILD | WS_DLGFRAME | LVS_REPORT
        | LVS_NOSORTHEADER, rt, this, idc++);
    rt = CRect(CPoint(end.x + 220, home.y + 300), CSize(250, 300));
    for (j = 0; j <= n; j++)
    {
        s.Format((j == 0) ? L"adj" : L"%d", j);
        table.InsertColumn(j, s, LVCFMT_CENTER, ((j == 0) ? 35 : 30));
    }
    for (i = 1; i <= n; i++)
    {
        s.Format(L"%d", i);
        table.InsertItem(i - 1, s, 0);
        for (j = 1; j <= n; j++)
        {
            s.Format(L"%d", v[i].adj[j]);
            table.SetItemText(i - 1, j, s);
        }
    }
}
```

## 3.4 无线 mesh 网络上的信道分配

图着色的另一个有趣应用是无线 mesh 网络（WMN）中的信道分配问题。WMN 是一种多跳无线网络，由称为 mesh 路由器、mesh 客户端和网关的节点组成，这些节点以 mesh 拓扑连接。在标准形式中，WMN 包括 Wi-Fi、ad hoc 网络、蜂窝电话系统和无线传感器网络。WMN 中的节点可以处于静态位置，也可以是移动位置，并且能够通过内置的无线电发射器和接收器与其他节点通信。

网络中的大多数通信是无线进行的，尽管某些节点之间仍然使用电缆。每个节点收发器（发射器和接收器）都有有限的传输范围，使其能够与其他节点发送和接收消息。Mesh 路由器通常位于固定位置，并为可以是静态或移动位置的 mesh 客户端提供覆盖。路由器的功能是转发流量消息，而网关将网络连接到 Internet。Mesh 客户端是笔记本电脑和蜂窝电话等常见电子设备，为系统提供输入和输出。

由于当前和潜在的应用（如社区网络、宽带家庭网络、点播（VoD）、最后一英里 Internet 接入和视频监控），WMN 被部署在许多应用中。最常见的形式是，Internet 是 WMN 的一个很好的示例，它提供了一个高效的网络来连接世界各地的人们。网络的一部分包括 Iridium 卫星系统，该系统有 66 颗卫星作为单个 WMN 相互通信。较小的 WMN 可以在大学校园、医院和酒店中看到。

无线通信的国际标准由一个名为电气和电子工程师学会（IEEE）的组织提供，该组织总部位于美国。多跳 WMN 中的通信是通过在 IEEE 提供的名为 802.11 的协议下运行的非重叠信道实现的。该协议是 IEEE 针对无线局域网（WLAN）的介质访问控制（MAC）和物理层标准。802.11 标准有多个版本；其中流行的有 802.11、802.11a、802.11b 和 802.11g。许多 Wi-Fi 和其他 mesh 网络使用的标准包括 802.11a 和 802.11g，它们支持 2.4-GHz 传输。在 IEEE 802.11b/g 中，有 14 个重叠和非重叠信道，标记为信道 1（中心频率为 2.412 GHz）、信道 2（2.417 GHz），依此类推，直到信道 14（2.484 GHz）。每个信道的宽度为 22 MHz，随着信道间距变小，吞吐量会降低。信道 1、6 和 11 互相正交，因为它们不重叠。

