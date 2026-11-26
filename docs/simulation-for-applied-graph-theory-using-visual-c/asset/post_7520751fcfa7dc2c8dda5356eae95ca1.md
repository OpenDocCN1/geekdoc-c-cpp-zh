
![](img/a8606142bc4a7ea7790e3e66c279b754_305_0.png)

### FIGURE 9.9 Organization of Code9B.

The Activate Sensor button is an event that is handled by the function ActivateSensor(). The function is the main engine in this application as it activates a random number of sensors to perform the directional transmissions for detecting the targets. Each selected sensor v is assigned with an alpha value as the starting angle for the sectorial sweep of theta. A target can be verified to be in the coverage sector by comparing its coordinates relative to the sensor's coordinates. The relative position can be in the first, second, third, or fourth angular quadrants. The exact quadrant of the target's position is determined through Cover().

An activated sensor at time t has its power level reduced by one unit. Every detected target u_i by the sensor at time t updates the value of Q[i][t] and this matrix value is displayed through ShowTable().

The full listing of the codes are given below:

```cpp
//Code9A.h
#include <afxwin.h>
#include <fstream>
#define IDC_COMPUTE 500
#define IDC_ANGLE 501
#define M 15 //max #sensors
#define N 5 //max #targets
using namespace std;
typedef struct //Cartesian points
{
    double x, y;
} PT;
typedef struct
{
    PT CHome;
    CPoint WHome;
    double alpha, beta; // alpha=start, beta=WEnd
    double R; // radius
    double Power;
    int status; // 0=sleep, 1=active, 2=dead
    int MK[M + 1];
} SENSOR;
typedef struct
{
    PT CHome;
    CPoint WHome;
} TARGET;
class CCode9B : public CFrameWnd
{
private:
    SENSOR v[M + 1];
    TARGET u[N + 1];
    int idc, m, n, t;
    CEdit ens, ent;
    CStatic sv[M + 1], sPow[M + 1], sA[M + 1], sB[M + 1], sR[M + 1][N + 1], sTime;
    CButton bCompute, bSensor;
    CPoint WHome, WEnd; // Windows WHome, WEnd
    CFont fArial6, fArial8, fArial10;
    PT CHome, CEnd; // CHome, CEnd = Cartesian WHome, WEnd
public:
    CCode9B();
    ~CCode9B() {}
    void Initialize();
    CPoint ConvertCW(PT);
    PT ConvertWC(CPoint);
    void Cover(CPoint, CPoint, double);
    void DrawNodes();
    afx_msg void OnCompute();
    afx_msg void OnPaint();
    afx_msg void ActivateSensor();
    DECLARE_MESSAGE_MAP();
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
    m_pMainWnd = new CCode9B;
    m_pMainWnd->ShowWindow(m_nCmdShow);
    return TRUE;
}
```

```cpp
//Code9.cpp
// Include "Code9.h"
#define PI 3.142
```

```cpp
BEGIN_MESSAGE_MAP(CCode9B, CFrameWnd)
ON_WM_PAINT()
ON_BN_CLICKED(IDC_COMPUTE, OnCompute)
ON_BN_CLICKED(IDC_ANGLE, ActivateSensor)
END_MESSAGE_MAP()
```

```cpp
CCode9B::CCode9B()
{
    idc = 400;
    Create(NULL, L"WSN Target Coverage", WS_OVERLAPPEDWINDOW, CRect(0, 0, 1000, 800));
    WHome = CPoint(10, 70); WEnd = CPoint(600, 660);
    CHome.x = 5; CHome.y = 5; CEnd.x = 5; CEnd.y = 5;
    ens.Create(WS_CHILD | WS_VISIBLE | WS_BORDER | SS_CENTER,
        CRect(CPoint(WHome.x - 130, WHome.y - 50), CSize(100, 25)), this, idc++);
    ent.Create(WS_CHILD | WS_VISIBLE | WS_BORDER | SS_CENTER,
        CRect(CPoint(WHome.x + 400, WHome.y - 50), CSize(100, 25)), this, idc++);
    bCompute.Create(L"Compute", WS_CHILD | WS_VISIBLE | BS_DEFPUSHBUTTON,
        CRect(CPoint(WHome.x + 600, WHome.y - 50), CSize(150, 25)), this,
        IDC_COMPUTE);
    fArial6.CreatePointFont(60, L"Arial");
    fArial8.CreatePointFont(80, L"Arial");
    fArial10.CreatePointFont(100, L"Arial");
}
```

```cpp
void CCode9B::OnPaint()
{
    CPaintDC dc(this);
    CRect rct;
    CPen pBlack(PS_SOLID, 2, RGB(0, 0, 0));
    dc.SelectObject(pBlack);
    dc.TextOutW(WHome.x + 20, WHome.y - 50, L"#Sensors (2-15)");
    dc.TextOutW(WHome.x + 290, WHome.y - 50, L"#Targets (2-5)");
    rct = CRect(WHome.x - 2, WHome.y - 2, WEnd.x + 2, WEnd.y + 2);
    dc.SelectObject(pBlack);
    dc.Rectangle(rct);
}
```

```cpp
void CCode9B::OnCompute()
{
    CString s;
    int i, j;
    ens.GetWindowText(s); m = _ttoi(s);
    ent.GetWindowText(s); n = _ttoi(s);
    m = (m == 0) ? M : (m > M ? M : m);
    Initialize();
    sTime.Create(L"t=0", WS_CHILD | WS_VISIBLE | SS_CENTER,
        CRect(CPoint(WEnd.x + 30, WHome.y - 15), CSize(50, 20)), this, idc++);
    sA[0].Create(L"Alpha", WS_CHILD | WS_VISIBLE | WS_BORDER | SS_CENTER,
        CRect(CPoint(WEnd.x + 30, WHome.y - 20), CSize(50, 20)), this, idc++);
    sB[0].Create(L"Beta", WS_CHILD | WS_VISIBLE | WS_BORDER | SS_CENTER,
        CRect(CPoint(WEnd.x + 90, WHome.y - 20), CSize(50, 20)), this, idc++);
    sPow[0].Create(L"Pw", WS_CHILD | WS_VISIBLE | WS_BORDER | SS_CENTER,
        CRect(CPoint(WEnd.x + 150, WHome.y - 20), CSize(50, 20)), this, idc++);
    bSensor.Create(L"Activate Sensors", WS_CHILD | WS_VISIBLE |
        BS_DEFPUSHBUTTON,
        CRect(CPoint(WEnd.x + 10, WHome.y + 50 + 25 * m), CSize(200, 30)), this,
        IDC_ANGLE);
    for (i = 1; i <= m; i++)
    {
        s.Format(L"%d", i);
        sv[i].Create(s, WS_CHILD | WS_VISIBLE | SS_CENTER,
            CRect(CPoint(WEnd.x + 10, WHome.y + 50 + 25 * (i - 1)), CSize(18, 20)),
            this, idc++);
        sA[i].Create(L"", WS_CHILD | WS_VISIBLE | SS_CENTER,
            CRect(CPoint(WEnd.x + 30, WHome.y + 50 + 25 * (i - 1)),
                CSize(50, 20)), this, idc++);
        sB[i].Create(L"", WS_CHILD | WS_VISIBLE | SS_CENTER,
            CRect(CPoint(WEnd.x + 90, WHome.y + 50 + 25 * (i - 1)), CSize(50, 20)),
            this, idc++);
        s.Format(L"%lf", v[i].Power);
        sPow[i].Create(s, WS_CHILD | WS_VISIBLE | SS_CENTER,
            CRect(CPoint(WEnd.x + 150, WHome.y + 50 + 25 * (i - 1)), CSize(50, 20)),
            this, idc++);
        for (j = 1; j <= 5; j++)
        {
            sR[i][j].Create(L"", WS_CHILD | WS_VISIBLE | SS_CENTER,
                CRect(CPoint(WEnd.x + 210 + 30 * (j - 1),
                    WHome.y + 50 + 25 * (i - 1)), CSize(25, 20)), this, idc++);
        }
    }
    DrawNodes();
}
```

```cpp
void CCode9B::DrawNodes()
{
    CClientDC dc(this);
    CString s;
    int i;
    CBrush bGray(RGB(100, 100, 100));
    CBrush bWhite(RGB(255, 255, 255));
    CBrush bRed(RGB(200, 0, 0));
    CRect rect;
    rect = CRect(WHome.x, WHome.y, WEnd.x, WEnd.y);
    dc.FillRect(rect, &bWhite);
    dc.SelectObject(fArial6);
    for (i = 1; i <= m; i++)
    {
        rect = CRect(v[i].WHome.x, v[i].WHome.y, v[i].WHome.x + 5, v[i].WHome.y + 5);
        dc.FillRect(rect, &bGray);
        s.Format(L"%d", i); dc.TextOutW(v[i].WHome.x - 9, v[i].WHome.y - 8, s);
    }
    dc.SelectObject(bRed);
    dc.SetTextColor(RGB(200, 0, 0)); dc.SelectObject(fArial6);
    for (i = 1; i <= n; i++)
    {
        rect = CRect(u[i].WHome.x, u[i].WHome.y, u[i].WHome.x + 10, u[i].WHome.y + 10);
        s.Format(L"%d", i); dc.TextOutW(u[i].WHome.x - 8, u[i].WHome.y - 8, s);
        dc.Ellipse(rect);
    }
    dc.SetTextColor(RGB(0, 0, 0)); dc.SelectObject(fArial8);
}
```

```cpp
void CCode9B::ActivateSensor()
{
    CClientDC dc(this);
    CRect rect;
    CString s;
    int i, j, k;
    double h, tmp, phi, theta; // h is increment
    PT a, b, c;
    CPoint A, B, C; // C-center, A=begin, B=WEnd
    DrawNodes();
    s.Format(L"t=%d", t); sTime.SetWindowTextW(s);
    for (i = 1; i <= m; i++)
    {
        for (j = 1; j <= n; j++)
        {
            sR[i][j].SetWindowTextW(L"");
            if (v[i].status == 2)
                ;
            if (v[i].status == rand() % 2)
                ;
            if (v[i].status == 1)
            {
                v[i].Power--;
                if (v[i].Power < 0)
                {
                    v[i].Power = 0; v[i].status = 2;
                }
            }
        }
        v[i].alpha = (double)(1 + rand() % 360);
        theta = (double)(1 + rand() % 180);
        if (theta == 0.0)
            theta = 30.0;
        v[i].beta = v[i].alpha + theta;
        if ((v[i].beta > 360))
            v[i].beta = 360;
        s.Format(L"%f", v[i].alpha); sA[i].SetWindowTextW(s);
        s.Format(L"%f", v[i].beta); sB[i].SetWindowTextW(s);
        s.Format(L"v[i].Power=%d", v[i].Power);
        sPow[i].SetWindowTextW(s);
        v[i].alpha *= PI / 180; v[i].beta *= PI / 180;
        h = (v[i].beta - v[i].alpha) / 200;
        c = v[i].CHome; C = ConvertWC(c);
        a.x = c.x + v[i].R * cos(v[i].alpha);
        a.y = c.y + v[i].R * sin(v[i].alpha);
        dc.MoveTo(C);
        dc.LineTo((int)a.x, (int)a.y);
        rect = CRect(WHome.x + 3, WHome.y + 3, WEnd.x - 3, WEnd.y - 3);
        tmp = v[i].alpha;
        while (tmp <= v[i].beta)
        {
            b.x = c.x + v[i].R * cos(tmp);
            b.y = c.y + v[i].R * sin(tmp);
            B = ConvertWC(b);
            if (rect.PtInRect(B))
                dc.SetPixel(B.x, B.y, RGB(0, 0, 200));
            tmp += h;
        }
        Cover(B, C, v[i].beta);
        for (j = 1; j <= n; j++)
        {
            phi = atan((u[j].CHome.y - v[i].CHome.y) / (u[j].CHome.x - v[i].CHome.x));
            if ((u[j].CHome.x > v[i].CHome.x && u[j].CHome.y > v[i].CHome.y)
                phi = phi;
            if ((u[j].CHome.x < v[i].CHome.x && u[j].CHome.y >=
                v[i].CHome.y)
                phi = PI - fabs(phi);
            if ((u[j].CHome.x < v[i].CHome.x && u[j].CHome.y <=
                v[i].CHome.y)
                phi = PI + fabs(phi);
            if ((u[j].CHome.x > v[i].CHome.x && u[j].CHome.y <=
                v[i].CHome.y)
                phi = 2 * PI - fabs(phi);
            tmp = sqrt(pow(u[j].CHome.x - v[i].CHome.x, 2.0)
                + pow(u[j].CHome.y - v[i].CHome.y, 2.0));
            if ((phi >= v[i].alpha && phi <= v[i].beta && (tmp <=
                v[i].R))
        }
    }
}
