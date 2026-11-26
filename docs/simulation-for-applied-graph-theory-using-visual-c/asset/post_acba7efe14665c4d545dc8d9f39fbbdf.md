
```cpp
afx_msg void OnLButtonDown(UINT, CPoint);
afx_msg void OnReset();
void Initialize();
void MarkPin(int);
void EnergyScheme();
DECLARE_MESSAGE_MAP()
};

class CMyWinApp : public CWinApp
{
public:
    virtual BOOL InitInstance();
};
CMyWinApp MyApplication;

BOOL CMyWinApp::InitInstance()
{
    m_pMainWnd = new CCode10B;
    m_pMainWnd->ShowWindow(m_nCmdShow);
    return TRUE;
}
// Code10B.cpp
#include "Code10B.h"

BEGIN_MESSAGE_MAP(CCode10B, CFrameWnd)
ON_WM_PAINT()
ON_WM_LBUTTONDOWN()
ON_BN_CLICKED(IDC_RESET, OnReset)
END_MESSAGE_MAP()

CCode10B::CCode10B()
{
    home = CPoint(30, 200);
    end = CPoint(750, 200);
    eHome = CPoint(home.x, 400);
    eHome = CPoint(home.x, 750);
    Create(NULL, L"Code10B: Single-row routing",
           WS_OVERLAPPEDWINDOW, CRect(0, 0, 1000, 850));
    fArial.CreatePointFont(60, L"Arial");
    fHelvetica.CreatePointFont(100, L"Helvetica");
    Reset.Create(L"Reset", WS_CHILD | WS_VISIBLE | BS_DEFPUSHBUTTON,
                 CRect(CPoint(end.x, 60), CSize(100, 30)), this, IDC_RESET);
    wInt = (end.x - home.x) / m;
    Initialize();
}

void CCode10B::OnPaint()
{
    CPaintDC dc(this);
    CString s;
    CRect rect;
    CBrush bRct(RGB(0, 0, 200));
    CPen pGray(PS_SOLID, 1, RGB(200, 200, 200));
    CPen pDark(PS_SOLID, 1, RGB(0, 0, 0));

    dc.SelectObject(pGray);
    for (int K = 1; K <= m; K++)
    {
        dc.MoveTo(p[1].home.x, p[1].home.y + 2);
        dc.LineTo(p[m].home.x, p[m].home.y + 2);
    }
    s.Format(L"Click on the nodes from left to right for pairings");
    dc.TextOutW(p[1].cHome.x, p[1].cHome.y + 30, s);
    dc.SelectObject(pDark);
    dc.SelectObject(fArial);
    for (int K = 1; K <= m; K++)
    {
        dc.FillRect(p[K].rt, &bRct);
        s.Format(L"%d", K);
        dc.TextOutW(p[K].home.x + 3, p[K].home.y + 5, s);
        rt = CRect(p[K].cHome, CSize(17, 17));
        dc.Rectangle(rt);
        dc.TextOutW(p[K].cHome.x + 3, p[K].cHome.y + 5, s);
    }
}

void CCode10B::OnReset()
{
    CClientDC dc(this);
    CBrush bClear(RGB(255, 255, 255));
    CRect rt;
    GetClientRect(rt);
    dc.FillRect(rt, &bClear);
    Initialize();
    Invalidate();
}

void CCode10B::Initialize()
{
    for (int i = 1; i <= m; i++)
    {
        p[i].home = CPoint(30 + wInt * (i - 1), home.y);
        p[i].rt = CRect(CPoint(p[i].home.x - 2, p[i].home.y), CSize(5, 5));
        p[i].cHome = CPoint(p[i].home.x, home.y);
        p[i].DL[0] = 0; // #doglegs at pin 1
    }
    bFlag = 0;
    nNets = 0;
    Q = 0;
    E = 0;
    D = 0;
}

void CCode10B::OnLButtonDown(UINT nFlags, CPoint pt)
{
    CClientDC dc(this);
    CString s;
    CRect rt;
    for (int K = 1; K <= m; K++)
    {
        rt = CRect(p[K].cHome, CSize(17, 17));
        if (rt.PtInRect(pt))
        {
            bFlag++;
        }
    }

    if (bFlag == 1)
    {
        nNets++;
        q[nNets].b = k;
        MarkPin(k);
    }
    if (bFlag == 2)
    {
        q[nNets].e = k;
        s.Format(L"%d: (%d, %d)", nNets, q[nNets].b, q[nNets].e);
        dc.TextOutW(end.x, 100 + 20 * (nNets - 1), s);
        MarkPin(k);
        if (nNets == m / 2)
            EnergyScheme();
        bFlag = 0;
    }
}

void CCode10B::EnergyScheme()
{
    CClientDC dc(this);
    CString s;
    CPen pBlue(PS_SOLID, 1, RGB(0, 0, 200));
    CPen pDark(PS_SOLID, 1, RGB(0, 0, 0));
    int i, j, k;
    int w, r, kmax;
    double tmp;
    for (k = 1; k <= nNets; k++)
    {
        q[k].order = k; // order from top to bottom
        p[q[k].b].net = k;
        p[q[k].e].net = k; // begin.end belongs to net
        p[q[k].b].eHome = CPoint(p[q[k].b].home.x, eHome.y + 30 * (k - 1));
        p[q[k].e].eHome = CPoint(p[q[k].e].home.x, eHome.y + 30 * (k - 1));
        dc.SelectObject(pDark);
        dc.MoveTo(p[q[k].b].eHome);
        dc.LineTo(p[q[k].e].eHome);
        dc.SelectObject(pArial);
        s.Format(L"%d", q[k].b);
        dc.TextOutW(p[q[k].b].home.x - 10, eHome.y - 10 + 30 * (k - 1), s);
        s.Format(L"%d", q[k].e);
        dc.TextOutW(p[q[k].e].home.x + 5, eHome.y + 30 * (k - 1), s);
        dc.SelectObject(fHelvetica);
        s.Format(L"%d", k);
        dc.TextOutW(p[q[k].b].eHome.x + 10, p[q[k].b].eHome.y - 20, s);
    }
    dc.SelectObject(pBlue);
    dc.MoveTo(p[1].eHome);
    for (i = 1; i <= m; i++)
        dc.LineTo(p[i + 1].eHome);

    // Determine the doglegs of every net, partition every net into segments
    for (k = 1; k <= nNets; k++)
    {
        q[k].nSeg = 0;
        q[k].DL[0] = 0;
        r = 1;
        q[k].DL[r] = q[k].e;
        q[k].Seg[r].b = q[k].b;
        for (j = q[k].b + 1; j <= q[k].e; j++)
            if ((q[k].order < q[p[j].net].order && q[k].order > q[p[j + 1].net].order) ||
                (q[k].order > q[p[j].net].order && q[k].order < q[p[j + 1].net].order))
            {
                q[k].DL[r] = j;
                q[k].DL[0]++;
                w = ++p[j].DL[0];
                p[j].DL[w] = k;
                q[k].Seg[r].e = j + 1;
                q[k].nSeg++;
                r++;
            }
        q[k].Seg[r].e = q[k].e;
        q[k].Seg[r].b = j;
        D += q[k].DL[0];
    }
    // determine the energy of segment i of net k
    for (k = 1; k <= nNets; k++)
        for (i = 1; i <= q[k].nSeg; i++)
        {
            max = 0;
            for (j = q[k].Seg[i].b + 1; j <= q[k].Seg[i].e; j++)
            {
                r = 1;
                for (w = 1; w <= nNets; w++)
                    if (w != k && w != p[j].net)
                        if (p[j].home.x < p[q[w].b].home.x &&
                            p[j].home.x < p[q[w].e].home.x)
                            if ((q[w].order < q[p[j].net].order &&
                                 q[w].order > q[p[j].net].order) ||
                                (q[w].order > q[p[j].net].order &&
                                 q[w].order < q[p[j].net].order))
                                r++;
                max = (max > r) ? max : r;
            }
            q[k].Seg[i].E = (q[k].order < q[p[q[k].Seg[i].b + 1].net].order ? max : max);
            q[k].Seg[i].ab.y = p[q[k].Seg[i].b].home.y - 20 * q[k].Seg[i].E;
            q[k].Seg[i].se.y = q[k].Seg[i].ab.y;
            E += abs(q[k].Seg[i].E);
            if (abs(q[k].Seg[i].E))
                Q = abs(q[k].Seg[i].E);
        }
    // compute the dogleg coordinates, draw the nets
    for (k = 1; k <= nNets; k++)
        for (i = 1; i <= q[k].nSeg; i++)
        {
            if (i == 1)
            {
                q[k].Seg[i].sb.x = p[q[k].DL[i]].home.x;
                q[k].Seg[i].se.x = p[q[k].DL[i]].home.x;
                if (q[k].DL[i] != q[k].Seg[i].e)
                {
                    tmp = (double)(p[q[k].DL[i]].home.x + (home.y -
                        q[k].Seg[i].se.y) *
                        (p[q[k].DL[i + 1]].home.x - p[q[k].DL[i]].home.x) /
                        (q[k].Seg[i + 1].sb.y - q[k].Seg[i].se.y));
                    q[k].Seg[i].se.x = (int)tmp;
                }
            }
            if (i > 1 && i < q[k].nSeg)
            {
                q[k].Seg[i].sb.x = q[k].Seg[i - 1].se.x;
                q[k].Seg[i].se.x = p[q[k].DL[i]].home.x;
                if (q[k].DL[i] != q[k].Seg[i].e)
                {
                    tmp = (double)(p[q[k].DL[i]].home.x + (home.y -
                        q[k].Seg[i].se.y) *
                        (p[q[k].DL[i + 1]].home.x - p[q[k].DL[i]].home.x) /
                        (q[k].Seg[i + 1].sb.y - q[k].Seg[i].se.y));
                    q[k].Seg[i].se.x = (int)tmp;
                }
            }
            if (i == q[k].nSeg)
            {
                if (i > 1)
                {
                    q[k].Seg[i].sb.x = q[k].Seg[i - 1].se.x;
                    q[k].Seg[i].se.x = p[q[k].e].home.x;
                }
                dc.SelectObject(fHelvetica);
                s.Format(L"%d", k);
                dc.TextOutW(q[k].Seg[i].se.x + 5, q[k].Seg[i].se.y - 5, s);
            }
            dc.SelectObject(fArial);
            dc.SetTextColor(RGB(200, 0, 0));
            s.Format(L"%d", q[k].Seg[i].E);
            dc.TextOutW(q[k].Seg[i].sb.x + q[k].Seg[i].se.x / 2,
                        eHome.y - 10 + 30 * (k - 1), s);
            dc.SetTextColor(RGB(0, 0, 0));
            dc.MoveTo(q[k].Seg[i].sb.x, home.y);
            dc.LineTo(q[k].Seg[i].sb);
            dc.LineTo(q[k].Seg[i].se);
            dc.LineTo(q[k].Seg[i].se.x, home.y);
        }
    dc.SelectObject(fHelvetica);
    s.Format(L"E=%d, Q=%d, D=%d", E, Q, D);
    dc.TextOutW(end.x + 30, home.y - 20);
}

void CCode10B::MarkPin(int k)
{
    CClientDC dc(this);
    CString s;
    CRect rect;
    CPen pNode[m + 1];
    int Color[] = {0, RGB(200, 0, 0), RGB(0, 200, 0), RGB(0, 0, 200),
                   RGB(200, 200, 0), RGB(200, 0, 200),
                   RGB(0, 200, 200), RGB(50, 200, 50), RGB(200, 50, 50),
                   RGB(50, 200, 50), RGB(100, 200, 50)};
    for (int i = 1; i <= m / 2; i++)
    {
        pNode[i].CreatePen(PS_SOLID, 2, Color[i]);
        rect = CRect(p[k].cHome, CSize(17, 17));
        dc.SelectObject(pNode[i]);
        dc.Rectangle(rect);
        dc.SelectObject(fArial);
        s.Format(L"%d", k);
        dc.TextOutW(p[k].cHome.x + 5, p[k].cHome.y + 3, s);
    }
}
```

![](img/a8606142bc4a7ea7790e3e66c279b754_344_0.png)

## Taylor & Francis

## Taylor & Francis Group

http://taylorandfrancis.com

## References

## Chapter 1

- 1. J. L. Gross and J. Yellen (2005), *Graph Theory and Its Applications*, Second Edition, CRC Press, Boca Raton, FL.
- 2. J. L. Gross and J. Yellen (eds.) (2003), *Handbook of Graph Theory*, CRC Press, Boca Raton, FL.
- 3. F. Harary (1972), *Graph Theory*, Addison-Wesley Longman, Reading, MA.

## Chapter 2

- 1. S. Salleh, A. Y. Zomaya, S. Olariu and B. Sarangi (2005), *Numerical Simulations and Case Studies Using Visual C++.Net*, Wiley-Interscience, Hoboken, NJ.
- 2. S. Salleh, A. Y. Zomaya and S. Abu Bakar (2008), *Computing for Numerical Methods Using Visual C++*, Wiley-Interscience, Hoboken, NJ.
- 3. R. M. Jones (2000), *Introduction to MFC Programming with Visual C++*, Prentice-Hall, Upper Saddle River, NJ.

## Chapter 3

- 1. D. E. Van de Bout and T. K. Miller (1990), Graph partitioning using neural network, *IEEE Trans. Neural Netw.*, 1(2): 192–202.
- 2. F. Harary (1994), *Graph Theory*, Westview Press, Boulder, CO (paperback).
- 3. J. L. Gross and J. Yellen (2005), *Graph Theory and its Applications*, Second Edition, CRC Press, Boca Raton, FL.
- 4. Z. Zhou, C. Li, C. Huang and R. Xu (2014), An exact algorithm with learning for the graph coloring problem, *Comput. Oper. Res.*, 51: 282–301.
- 5. I. Blochinger and N. Zufferey (2008), A graph coloring heuristic using partial solutions and a reactive tabu scheme, *Comput. Oper. Res.*, 35(9): 960–975.
- 6. S. M. Douiri and S. Elbernoussi (2015), Solving the graph coloring problem via hybrid genetic algorithm, *J. King Saud University—Engineering Sciences*, 27(1): 114–118.
- 7. D. B. Liu (1992), T-colorings of graphs, *Discrete Math.*, 101(1): 203–212.
- 8. A. Graff (1999), Distance graphs and T-coloring problem, *Discrete Math.*, 196(1): 153–166.
- 9. B. Aspvall and J. R. Gilbert (1983), Graph coloring using eigenvalue decomposition, Technical Report #83-345, Department of Computer Science, Cornell University.
- 10. R. L. Burden and J. D. Faires (2004), *Numerical Analysis*, Eighth Edition, Brooks Cole Publishing, Belmont, CA.
- 11. S. Salleh, A. Y. Zomaya and S. Abu Bakar (2008), *Computing for Numerical Methods Using Visual C++*, Wiley-Interscience, Hoboken, NJ.
