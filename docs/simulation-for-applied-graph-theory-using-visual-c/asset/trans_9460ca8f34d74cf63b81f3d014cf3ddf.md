
```
{
    double x,y;
} PT;
typedef struct
{
    PT a,b,c;
    PT center;
    double radius;
    bool flag;
} TRIANGLE;
class CCode7B: public CFrameWnd
{
private:
    int idc,n;
    CFont fArial;
    CEdit en;
    CButton Start,Reset;
    CPoint WHome,WEnd; //Windows home, end
    PT P[N+1];
    TRIANGLE T[N*N+1];
    PT CHome,CEnd; //CHome,CEnd=Cartesian home,end
public:
    CCode7B();
    ~CCode7B(){}
    void Triangulate(),sort(int,int,int,int),SLE(int);
    PT ConvertWC(CPoint);
    CPoint ConvertCW(PT);
    afx_msg void OnStart();
    afx_msg void OnPaint();
    DECLARE_MESSAGE_MAP()
};

class CMyWinApp : public CWinApp
{
public:
    virtual BOOL InitInstance();
};
CMyWinApp MyApp;

BOOL CMyWinApp::InitInstance()
{
    m_pMainWnd=new CCode7B;
    m_pMainWnd->ShowWindow(m_nCmdShow);
    return TRUE;
}

//Code7B.cpp
#include "Code7B.h"
#define PI 3.142
BEGIN_MESSAGE_MAP(CCode7B,CFrameWnd)
    ON_BN_CLICKED(IDC_START,OnStart)
    ON_WM_PAINT()
END_MESSAGE_MAP()
CCode7B::CCode7B()
{
    idc=400;
    Create(NULL, L"Delaunay Triangulation", WS_OVERLAPPEDWINDOW, CRect(0, 0, 1200, 800));
    WHome=CPoint(50, 50); WEnd=CPoint(600, 600);
    CHome.x=-10; CHome.y=10; CEnd.x=10; CEnd.y=10;
    en.Create(WS_CHILD | WS_VISIBLE | WS_BORDER | SS_CENTER,
        CRect(CPoint(WHome.x+140, WHome.y-40), CSize(70, 25)),
        this, idc++);
    Start.Create(L"Generate", WS_CHILD | WS_VISIBLE | BS_DEFPUSHBUTTON,
        CRect(CPoint(WHome.x+250, WHome.y-40), CSize(150, 25)),
        this, IDC_START);
    fArial.CreatePointFont(80, L"Arial");
}

void CCode7B::OnPaint()
{
    CPaintDC dc(this);
    CPen pBlack(PS_SOLID, 2, RGB(0, 0, 0));
    dc.SelectObject(pBlack);
    CRect rect = CRect(WHome.x, WHome.y, WEnd.x, WEnd.y);
    dc.Rectangle(rect);
    dc.SelectObject(fArial);
    dc.TextOutW(WHome.x, WHome.y-35, L"#Nodes (3-20, Default: 15)");
}

void CCode7B::OnStart()
{
    CString s;
    CClientDC dc(this);
    CRect rect;
    int i, rx, ry;
    CPoint Q;
    CBrush bkBrush(RGB(255, 255, 255));
    rect = CRect(WHome.x+2, WHome.y+2, WEnd.x-2, WEnd.y-2);
    dc.FillRect(rect, &bkBrush);
    en.GetWindowText(s); n = _ttoi(s);
    n = (n<3 || n>20 ? 15 : n);
    srand(time(0));
    dc.SelectObject(fArial);
    for (i = 1; i <= n; i++)
    {
        rx = WEnd.x - WHome.x - 30; ry = WEnd.y - WHome.y - 30;
        Q.x = WHome.x + 15 + rand() % rx; Q.y = WHome.y + 15 + rand() % ry; P[i] = ConvertWC(Q);
        rect = CRect(Q.x, Q.y, Q.x+5, Q.y+5);
        dc.FillSolidRect(rect, RGB(100, 100, 100)); dc.SetBkColor(RGB(255, 255, 255));
        s.Format(L"%d", i); dc.TextOutW(Q.x-10, Q.y-10, s);
        s.Format(L"%d %.2f, %.2f", i, P[i].x, P[i].y);
        dc.TextOutW(WHome.x+100, WHome.y + 10 * 20 * (i-1), s);
    }
    Triangulate();
}

void CCode7B::Triangulate()
{
    CClientDC dc(this);
    CPoint Q;
    double rDistance;
    int i, j, k, ii, r = 1;
    for (i = 1; i <= n; i++)
        for (j = i + 1; j <= n; j++)
            for (k = j + 1; k <= n; k++)
            {
                T[r].flag = 1;
                sort(r, i, j, k);
                SLE(r);
                for (ii = 1; ii <= n; ii++)
                    if (ii != i && (ii != j && ii != k))
                    {
                        rDistance = sqrt(pow(T[r].center.x - P[ii].x, 2) + pow(T[r].center.y - P[ii].y, 2));
                        if (rDistance <= T[r].radius)
                        {
                            T[r].flag = 0; break;
                        }
                    }
                if (T[r].flag)
                {
                    Q = ConvertCW(T[r].a); dc.MoveTo(Q);
                    Q = ConvertCW(T[r].b); dc.LineTo(Q);
                    Q = ConvertCW(T[r].c); dc.LineTo(Q);
                    Q = ConvertCW(T[r].a); dc.LineTo(Q);
                }
                r++;
            }
}

void CCode7B::sort(int r, int u, int v, int z)
{
    double tmp1, w[4];
    int s[4], tmp2, i, k;
    s[1] = u; w[1] = P[u].x;
    s[2] = v; w[2] = P[v].x;
    s[3] = z; w[3] = P[z].x;
    for (k = 1; k <= 3; k++)
        for (i = 1; i <= 2; i++)
            if (w[i] > w[i+1])
            {
                tmp1 = w[i]; w[i] = w[i+1]; w[i+1] = tmp1;
                tmp2 = s[i]; s[i] = s[i+1]; s[i+1] = tmp2;
            }
    T[r].a = P[s[1]]; T[r].b = P[s[2]]; T[r].c = P[s[3]];
}

void CCode7B::SLE(int r)
{
    int i, j, k, nSle = 2;
    double a[3][3], b[3], xsle[3], Sum, p;
    a[1][1] = 2 * (T[r].a.x - T[r].b.x); a[1][2] = 2 * (T[r].a.y - T[r].b.y);
    a[2][1] = 2 * (T[r].a.x - T[r].c.x); a[2][2] = 2 * (T[r].a.y - T[r].c.y);
    b[1] = pow(T[r].a.x, 2) + pow(T[r].a.y, 2) - pow(T[r].b.x, 2) - pow(T[r].b.y, 2);
    b[2] = pow(T[r].a.x, 2) + pow(T[r].a.y, 2) - pow(T[r].c.x, 2) - pow(T[r].c.y, 2);
    for (k = 1; k <= nSle - 1; k++)
    {
        for (i = k + 1; i <= nSle; i++)
        {
            p = a[i][k] / a[k][k];
            for (j = 1; j <= nSle; j++)
            {
                a[i][j] -= p * a[k][j];
            }
            b[i] -= p * b[k];
        }
    }

    for (i = nSle; i >= 1; i--)
    {
        Sum = 0;
        xsle[i] = 0;
        for (j = i + 1; j <= nSle; j++)
            Sum += a[i][j] * xsle[j];
        xsle[i] = (b[i] - Sum) / a[i][i];
    }

    T[r].center.x = xsle[1]; T[r].center.y = xsle[2];
    T[r].radius = sqrt(pow(T[r].center.x - T[r].a.x, 2) + pow(T[r].center.y - T[r].a.y, 2));
}

PT CCode7B::ConvertWC(CPoint p) //converts W to C
{
    double m1, c1, m2, c2;
    PT q;
    m1 = (CEnd.x - CHome.x) / ((double)(WEnd.x - WHome.x));
    c1 = (CHome.x - (double)WHome.x * m1);
    m2 = (CEnd.y - CHome.y) / (WEnd.y - WHome.y);
    c2 = (CHome.y - (double)WHome.y * m1);
    c2 = (CHome.y - (double)WHome.y * m2);
    q.x = (double)p.x * m1 + c1; q.y = (double)p.y * m2 + c2;
    return q;
}

CPoint CCode7B::ConvertCW(PT p) //converts C to W
{
    CPoint px;
    double m1, c1, m2, c2;
    m1 = (double)(WEnd.x - WHome.x) / (CEnd.x - CHome.x);
    c1 = (double)WHome.x - CHome.x * m1;
    m2 = (double)(WEnd.y - WHome.y) / (CEnd.y - CHome.y);
    c2 = (double)WHome.y - CHome.y * m2;
    px.x = p.x * m1 + c1; px.y = p.y * m2 + c2;
    return px;
}
```

## 8 调度应用

### 8.1 调度问题

调度是图论的一种常见应用。在管理中，这一问题显而易见，即需要将人力和可用资源充分利用，以提高组织生产力、节省成本并最大化利润。一般来说，大多数调度问题本质上是非线性的，并被归类为NP完全或NP难问题 [1–4]。

调度是根据可用资源将客户分配给一组服务器或柜台，以实现一个或多个目标的过程。调度程序是一种将客户映射到服务器的程序或软件。这里的客户是指需要在服务器上得到服务的一项工作。在此问题中，服务器可以是银行的服务柜台、并行计算网络中的处理器，或是学校的教室。工作之间可以相互独立，这意味着它们可以按任何顺序自由调度。在许多情况下，工作之间按照部分顺序相互关联，要求调度必须按照该顺序进行。

调度的一个例子是客户到达银行等待在柜台接受服务。另一个例子是电话呼叫（客户）到达公共交换电话网（PSTN）交换机，等待被分配信道（柜台）。在这两个例子中，柜台数量有限，可能无法同时满足所有到达客户的需求。因此，只有少数客户会在到达时立即被分配到柜台。其余客户要么需要等待，要么被阻止接受服务，具体取决于所实现的系统类型。如果系统允许等待，则会形成一个队列，未成功的客户仍有机会得到服务。否则，在不允许等待的系统中，客户会被直接拒绝或阻止。

调度始终与优化相关联，其主要目标是最小化或最大化性能。调度中有许多目标。最常见的是最大化吞吐量或单位时间内的总工作量。实现这一目标的一种方法是达成完工时间，即所有作业的最优完成时间。另一个常见目标是将作业均匀分布在服务器上，即负载均衡。还有最小化响应时间和最小化作业延迟的目标。从销售角度来看，最明显的目标是制定一份可行的调度计划，以最小化运营成本并最大化利润。

在任何调度问题中，最优调度都不容易获得。许多不可预测的因素会影响系统性能，可能导致其执行延迟。在这种情况下，可行调度对大多数系统来说已经足够。可行调度是指完成时间可能不是最优的，但与此同时，它并不
