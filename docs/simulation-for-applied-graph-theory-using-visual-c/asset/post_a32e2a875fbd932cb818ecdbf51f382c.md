
$q[2].Seg[j].se$, respectively. The energy of the segment of the net is $q[2].Seg[j].E$. From Figure 10.6, the following values are obtained:

| q[2].nSeg = 3 | q[2].Seg[1].c = 6 | q[2].Seg[1].E = +2 |
| q[2].Seg[1].b = 4 | q[2].Seg[2].c = 7 | q[2].Seg[2].E = -1 |
| q[2].Seg[2].b = 5 | q[2].Seg[3].c = 10 | q[2].Seg[3].E = +1 |
| q[2].Seg[3].b = 6 | | |

Functions in Code10B are created according to specific jobs. Figure 10.10 is the organization of Code10B showing all the functions.

Code10B starts with the constructor CCode10B(), which creates the main window and defines the initial values of the left and right points of the single-row axis (home and end). The function also defines the values of the left points in the selection (Home) and energy scheme (eHome) areas. With these values, the width of each interval wnt of the single-row axis is computed.

The constructor calls Initialize() to initialize the values of the pins and several other variables. With these values, OnPaint() displays the boxes representing the pins in the selection area. This allows the selection of pins as pairs to form the nets through the left clicks of the mouse in OnLButtonDown(). A variable called bFlag changes values to indicate the control from the mouse click: bFlag = 0 means no activity, bFlag = 1 selects the left pin, while bFlag = 2 selects the right pin that completes the pairing. The number of selected nets is updated as nNets, which corresponds to the number of pairs of pins.

![](img/a8606142bc4a7ea7790e3e66c279b754_333_0.png)

FIGURE 10.10 Organization of Code10B.

The equality nNets = m/2 indicates that all the nets formed from the pins have been selected. This triggers EnergyScheme(), which computes the energies of the segments in every net. The energy scheme starts by placing the nets according to their priority orders from top to bottom. The nets are drawn as horizontal lines in the intervals from their left to right pins. Reference lines are then drawn continuously starting from the first pin, to the second, third, and so forth until the last pin. In running from left to right, the reference lines cross the horizontal lines at several points, which are referred to as doglegs. In this case, the doglegs are said to have partitioned the nets into segments. The following codes in EnergyScheme() create the doglegs and segments:

```
for (k=1;k<=nNets;k++)
{
    q[k].nSeg=0;
    q[k].DL[0]=0; r=1;
    q[k].DL[r]=q[k].e;
    q[k].Seg[r].b=q[k].b;
    for (j=q[k].b+1;j<=q[k].e;j++)
        if ((q[k].order<q[p[j]].net.order && q[k].order>q[p[j+1]].net.order)
            ||
            (q[k].order>q[p[j]].net.order && q[k].order<q[p[j+1]].net.order))
        {
            q[k].DL[r]=j; q[k].DL[0]++;
            w+=p[j].DL[0]; p[j].DL[w]=k;
            q[k].Seg[r].e=j+1;
            q[k].nSeg++;
            r++;
            q[k].Seg[r].b=j;
        }
    q[k].Seg[r].e=q[k].e; q[k].nSeg++;
    D += q[k].DL[0];
}
```

Next, the energy of each segment is computed according to the maximum of the heights from the pins bounded in the segment. The energy has a positive value if the net lies above the bounded pins and a negative value if the net is below. The absolute value sum of the energies gives the total energy E. At the same time, the congestion Q and the total number of doglegs are also computed. The following codes show how these activities are performed:

```
for (k=1;k<=nNets;k++)
    for (i=1;i<=q[k].nSeg;i++)
    {
        max=0;
        for (j=q[k].Seg[i].b+1;j<=q[k].Seg[i].e;j++)
        {
            r=1;
            for (w=1;w<=nNets;w++)
                if ((q[w].order > q[k].order && q[w].order < q[p[j]].net.order)
                    || (q[w].order < q[k].order && q[w].order < q[p[j]].net.order))
                    r++;
            max = (max < r ? r : max);
        }
        q[k].Seg[i].E = ((q[k].order < q[p[q[k].Seg[i].b+1].net].order) ? max : -max);
        q[k].Seg[i].sb.y = p[q[k].Seg[i].b].home.y - 20 * q[k].Seg[i].E;
        q[k].Seg[i].se.y = q[k].Seg[i].sb.y;
        E += abs(q[k].Seg[i].E);
        if (Q < abs(q[k].Seg[i].E))
            Q = abs(q[k].Seg[i].E);
    }
```

The doglegs are quite tricky to draw. In a single-pin interval, one or more doglegs may exist. Therefore, the pin interval will have to be subdivided into several subintervals based on the number of doglegs to allow each dogleg to cross the axis comfortably. For r doglegs inside \((p_a p_{is})\) it is necessary to divide this interval into r + 1 subintervals so that the tracks from the nets will not cross each other. For a dogleg \(d = (d.x, d.y)\) between \(p_i = (p_i.x, p_i.y)\) and \(p_{i+1} = (p_{i+1}.x, p_{i+1}.y)\) the x-coordinate of the dogleg, d.x, is obtained by comparing their gradients that have the same value, as follows:

![](img/a8606142bc4a7ea7790e3e66c279b754_335_0.png)

Since d lies on the single-row axis,

![](img/a8606142bc4a7ea7790e3e66c279b754_335_1.png)

This gives

![](img/a8606142bc4a7ea7790e3e66c279b754_335_2.png)

We can now redraw the segments using the true coordinates of the doglegs. For a net having r doglegs there are r + 1 segments. The segments are

![](img/a8606142bc4a7ea7790e3e66c279b754_335_3.png)

The energies of the segments discussed earlier will now apply to the segments based on their true x- and y-coordinates. With these properly assigned coordinates, the tracks of each net can now be drawn from the left to right pins passing through doglegs, if any, to produce the final realization. The following codes show how this is done:

```
for (k=1;k<=nNets;k++)
    for (i=1;i<=q[k].nSeg;i++)
    {
        if (i==1)
        {
            q[k].Seg[i].sb.x = p[q[k].b].home.x;
            q[k].Seg[i].se.x = p[q[k].DL[i]].home.x;
            if (q[k].DL[i] == q[k].Seg[i].e)
            {
                tmp = (double)(p[q[k].DL[i]].home.x + (home.y - q[k].Seg[i].se.y)
                    * (p[q[k].DL[i+1]].home.x - p[q[k].DL[i]].home.x)
                    / (q[k].Seg[i+1].sb.y - q[k].Seg[i].se.y));
                q[k].Seg[i].se.x = (int)tmp;
            }
        }
        if (i > 1 && i < q[k].nSeg)
        {
            q[k].Seg[i].sb.x = q[k].Seg[i-1].se.x;
            q[k].Seg[i].se.x = p[q[k].DL[i]].home.x;
            if (q[k].DL[i] < q[k].Seg[i].e)
            {
                tmp = (double)(p[q[k].DL[i]].home.x + (home.y - q[k].Seg[i].se.y)
                    * (p[q[k].DL[i+1]].home.x - p[q[k].DL[i]].home.x)
                    / (q[k].Seg[i+1].sb.y - q[k].Seg[i].se.y));
                q[k].Seg[i].se.x = (int)tmp;
            }
        }
        if (i == q[k].nSeg)
        {
            if (i > 1)
            {
                q[k].Seg[i].sb.x = q[k].Seg[i-1].se.x;
                q[k].Seg[i].se.x = p[q[k].e].home.x;
            }
            dc.SelectObject(fHelvetica);
            s.Format("%d", k);
            dc.TextOutW(q[k].Seg[i].se.x + 5, q[k].Seg[i].se.y - 5, s);
            dc.SelectObject(fArial);
            dc.SetTextColor(RGB(200, 0, 0));
            s.Format("%d*", q[k].Seg[i].B);
            dc.TextOutW((q[k].Seg[i].sb.x + q[k].Seg[i].se.x) / 2,
                eHome.y - 10 * 3 * (k - 1), s);
            dc.SetTextColor(RGB(0, 0, 0));
            dc.MoveTo(q[k].Seg[i].sb.x, home.y);
            dc.LineTo(q[k].Seg[i].sb);
            dc.LineTo(q[k].Seg[i].se);
            dc.LineTo(q[k].Seg[i].se.x, home.y);
        }
    }
```

The full listing of the codes are given below:

```
// Code10B.h
#include <afxwin.h>
#define m 20     // #pins
#define IDC_RESET 301
using namespace std;

class CCode10B : public CFrameWnd
{
private:
    CPoint home, end;   // axis home, end
    CPoint cHome;       // click home
    CPoint eHome;       // energy diagram home
    int nNets;          // selected nets
    int wnt;            // width of intervals in axis
    int bFlag;          // button flag
    int Q, D, E;        // Q-congestion, E-energy, D-doglegs
    CButton Reset;
    CFont fArial, fHelvetica;

    typedef struct
    {
        int b, e;
        int E;
        CPoint sb, se;
    } SEGMENT;

    typedef struct
    {
        CPoint home;       // pin home at axis
        CPoint eHome;      // energy home
        CPoint cHome;      // click home
        CRect rct;         // rectangular object
        int net;           // net where p belongs
        int DL[m + 1];     // dogleg
    } PIN;
    PIN p[m + 1];

    typedef struct
    {
        int b, e;
        int B[m + 1];
        int order;
        int DL[m + 1];     // doglegs
        SEGMENT Seg[m + 1];
        int nSeg;
    } NET;
    NET q[m + 1];

public:
    CCode10B();
    ~CCode10B() {}
    afx_msg void OnPaint();
