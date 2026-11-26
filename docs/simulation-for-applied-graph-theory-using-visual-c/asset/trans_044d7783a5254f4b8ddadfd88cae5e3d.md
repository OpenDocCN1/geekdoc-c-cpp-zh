

```cpp
v[u].act = v[u].ast + v[u].len;
v[u].sta = 1;
PE[AsPEI].v[0]++;
PE[AsPEI].v[1] = u;
PE[AsPEI].prt = v[u].act;
PE[AsPEI].pel += v[u].len;
}
}
}
```

```cpp
void CCode88::Scheduler()
{
    CClientDC dc(this);
    CString s;
    CRect rtc;
    int u, i, j, k, r, m, AsPE;
    int HiDom, HiDomIndex, HiDomPE, LoDom, LoDomIndex, tmp;
    CPen penGray(PS_SOLID, 1, TextColor);

    dc.SelectObject(penGray);
    for (j = 1; j <= n; j++)
    {
        u = v[j].sort;
        if (v[u].sta)
        {
            // calculate hrt
            HiDomIndex = 1;
            HiDom = v[u].pre[HiDomIndex];
            v[u].hrt = v[HiDom].act + v[u].preCom[HiDomIndex];
            for (i = 1; i <= v[u].pre[0]; i++)
            {
                r = v[u].pre[i];
                if (v[u].hrt < v[r].act + v[u].preCom[i])
                    v[u].hrt = v[r].act + v[u].preCom[i];
                HiDomIndex = i;
            }
        }
        // calculate lrt
        // (v[u].pre[0]=1)
        else
        {
            LoDomIndex = (HiDomIndex == 1) ? 2 : 1;
            LoDom = v[u].pre[LoDomIndex];
            v[u].lrt = v[LoDom].act + v[u].preCom[LoDomIndex];
            for (i = 1; i <= v[u].pre[0]; i++)
            {
                if (i != HiDomIndex)
                {
                    r = v[u].pre[i];
                    if (v[u].lrt < v[r].act + v[u].preCom[i])
                        v[u].lrt = v[r].act + v[u].preCom[i];
                }
            }
        }
    }
}
```

```cpp
HiDomPE = v[HiDom].aPE;
if (PE[HiDomPE].prt <= v[u].hrt)
{
    AsPE = HiDomPE;
    v[u].aPE = AsPE;
    if (v[u].pre[0] == 1)
    {
        v[u].ast = PE[HiDomPE].prt;
    }
    else
    {
        v[u].ast = (PE[HiDomPE].prt >= v[u].lrt ? PE[HiDomPE].prt : v[u].lrt);
        v[u].act = v[u].ast + v[u].len;
        v[u].sta = 1;
        PE[AsPE].prt = v[u].act;
        r = ++PE[AsPE].v[0];
        PE[AsPE].v[r] = u;
        PE[AsPE].pel += v[u].len;
    }
}
else
{
    AsPE = (HiDomPE == 1) ? 2 : 1;
    tmp = PE[AsPE].pel;
    for (k = 1; k <= nPE; k++)
    {
        if (k != HiDomPE)
        {
            if (tmp > PE[k].pel)
            {
                AsPE = k;
                tmp = PE[k].pel;
            }
        }
        v[u].aPE = AsPE;
        v[u].ast = (PE[AsPE].prt >= v[u].hrt ? PE[AsPE].prt : v[u].lrt);
        v[u].act = v[u].ast + v[u].len;
        v[u].sta = 1;
        PE[AsPE].prt = v[u].act;
        r = ++PE[AsPE].v[0];
        PE[AsPE].v[r] = u;
        PE[AsPE].pel += v[u].len;
    }
}
```

```cpp
dc.SelectObject(fCourier);
dc.SetTextColor(TextColor);
for (i = 1; i <= n; i++)
{
    m = v[i].aPE;
    v[i].GHome = CPoint(30 * PE[m].WHome.x + 20 * v[i].ast, PE[m].WHome.y);
    rect = CRect(v[i].GHome.x, v[i].GHome.y, v[i].GHome.x + 20 * v[i].len, v[i].GHome.y + 25);
    dc.Rectangle(rect);
    s.Format("%d", i);
    dc.TextOut(2 + v[i].GHome.x, 5 + v[i].GHome.y, s);
}
}
```

```cpp
void CCode8::DrawNode(int u)
{
    CClientDC dc(this);
    CString s;
    CPen pBlack(PS_SOLID, 2, RGB(0, 0, 0));
    dc.SelectObject(pBlack);
    dc.Rectangle(v[n].rt);
    v[n].len1 = rand();
    s.Format(L"%d %d", n, v[n].len);
    dc.TextOut(v[n].WHome.x + 3, v[n].WHome.y + 3, s);
}
```

```cpp
void CCode8B::DrawLine()
{
    CClientDC dc(this);
    double theta;
    CString s;
    PT a, b, c, d;
    CPoint A, B, C, D, mPoint;
    dc.MoveTo(CPoint(v[pt1].WHome));
    dc.LineTo(CPoint(v[pt2].WHome));
    v[pt1].CHome = ConvertWC(v[pt1].WHome);
    v[pt2].CHome = ConvertWC(v[pt2].WHome);
    // Draw arrow
    A = CPoint((v[pt1].WHome.x * 3 + v[pt2].WHome.x) / 4, (v[pt1].WHome.y * 3 + v[pt2].WHome.y) / 4);
    if (v[pt1].CHome.x < v[pt2].CHome.x && v[pt1].CHome.y < v[pt2].CHome.y)
    {
        theta = atan((v[pt2].CHome.y - v[pt1].CHome.y) / (v[pt2].CHome.x - v[pt1].CHome.x));
        b.x = a.x + L * sin(theta); b.y = a.y + L * cos(theta); B = ConvertCW(b);
        c.x = a.x - L * cos(theta); c.y = a.y + L * sin(theta); C = ConvertCW(c);
        d.x = a.x + L * sin(theta); d.y = a.y + L * cos(theta); D = ConvertCW(d);
    }
    if (v[pt1].CHome.x > v[pt2].CHome.x && v[pt1].CHome.y > v[pt2].CHome.y)
    {
        theta = atan((v[pt1].CHome.y - v[pt2].CHome.y) / (v[pt1].CHome.x - v[pt2].CHome.x));
        b.x = a.x + L * sin(theta); b.y = a.y + L * cos(theta); B = ConvertCW(b);
        c.x = a.x - L * cos(theta); c.y = a.y + L * sin(theta); C = ConvertCW(c);
        d.x = a.x + L * sin(theta); d.y = a.y + L * cos(theta); D = ConvertCW(d);
    }
    if (v[pt1].CHome.x > v[pt2].CHome.x && v[pt1].CHome.y < v[pt2].CHome.y)
    {
        theta = atan((v[pt2].CHome.y - v[pt1].CHome.y) / (v[pt1].CHome.x - v[pt2].CHome.x));
    }
    b.x = a.x + L * sin(theta); b.y = a.y + L * cos(theta); B = ConvertCW(b);
    c.x = a.x - L * cos(theta); c.y = a.y + L * sin(theta); C = ConvertCW(c);
    d.x = a.x - L * sin(theta); d.y = a.y - L * cos(theta); D = ConvertCW(d);
}
if (v[pt1].CHome.x <= v[pt2].CHome.x && v[pt1].CHome.y >= v[pt2].CHome.y)
{
    theta = atan((v[pt1].CHome.y - v[pt2].CHome.y) / (v[pt2].CHome.x - v[pt1].CHome.x));
    b.x = a.x + L * sin(theta); b.y = a.y + L * cos(theta); B = ConvertCW(b);
    c.x = a.x + L * cos(theta); c.y = a.y - L * sin(theta); C = ConvertCW(c);
    d.x = a.x - L * sin(theta); d.y = a.y - L * cos(theta); D = ConvertCW(d);
}
dc.MoveTo(B);
dc.LineTo(C);
dc.LineTo(D);
int u, w, v;
r = v[pt2].pre[0];
u = (v[pt1].WHome.x + v[pt2].WHome.x) / 2;
w = (v[pt1].WHome.y + v[pt2].WHome.y) / 2;
dc.SelectObject(ftLines);
s.Format(L"%d", v[pt2].preCom[r]);
dc.TextOut(u, w, s);
}
```

```cpp
CPoint CCodeB8::ConvertCW(PT p) // converts C to W
{
    CPoint px;
    double m1, c1, m2, c2;
    m1 = (double)(WEnd.x - WHome.x) / (CEnd.x - CHome.x);
    c1 = (double)(WHome.x - CHome.x * m1);
    m2 = (double)(WEnd.y - WHome.y) / (CEnd.y - CHome.y);
    c2 = (double)(WHome.y - CHome.y * m2);
    px.x = p.x * m1 + c1; px.y = p.y * m2 + c2;
    return px;
}
```

```cpp
PT CCodeB8::ConvertWC(CPoint p) // converts W to C
{
    double m1, c1, m2, c2;
    PT q;
    m1 = (CEnd.x - CHome.x) / ((double)(WEnd.x - WHome.x));
    c1 = (CHome.x - (double)WHome.x * m1);
    m2 = (CEnd.y - CHome.y) / ((double)WEnd.y - WHome.y);
    c2 = (CHome.y - (double)WHome.y * m2);
    q.x = (double)p.x * m1 + c1; q.y = (double)p.y * m2 + c2;
    return q;
}
```

![](img/a8606142bc4a7ea7790e3e66c279b754_284_0.png)

## 泰勒与弗朗西斯

## 泰勒与弗朗西斯集团

http://taylorandfrancis.com

## 目标检测应用

### 9.1 目标检测问题

当今图论的一项活跃应用是在某些关键地理区域内检测目标。目标可以是安全区域内的入侵者和未经授权的车辆、电子设备发出的可见和不可见射线，或泄漏产生的危险化学品。及早发现目标有助于防止可能对财产和人员造成重大损害的重大灾难发生。

通常，目标检测问题可以通过将问题中的实体视为网络，归约为图模型。在最简单的情况下，目标被建模为图的节点。边是根据目标之间的交互方式表示的。例如，当一个目标通过无线电频率与另一个目标通信时，就会形成一条边。因此，该图是该区域内目标的网络。由此可见，将目标网络归约为图意味着可以应用图的若干属性来解决目标检测问题。

目标检测是指利用传感器、计算机、摄像头和其他技术资源，出于安全、监控和情报目的来检测特定目标。目标可能深藏在某个区域内，无法通过常规手段轻易追踪。例如，高分辨率摄像头可用于在其拍摄范围内识别捕获图像中的目标。摄像头拍摄的图像可用于实时或离线处理分析。如果目标不在其范围内，摄像头的能力将受到限制。此外，有些目标无法被标准摄像头检测到。可以使用安装在摄像头上的专用传感器来检测红外线、紫外线和其他不可见射线。

尽管存在这些限制，摄像头仍然是检测目标的高效工具。为了检测其范围外的目标，摄像头可以与传感器结合，作为目标检测系统的一部分。例如，可以通过将摄像头安装在直升机上来拍摄地面的一系列航空图像。然后对这些图像进行分析，以描述该区域，用于检测某些异常物体或模式等目的。这些图像还可以组织起来，生成飞越该区域的航空动画。

最近，已部署多种高科技设备用于目标检测。能够检测超声波、红外线和多光谱射线的摄像头和传感器是常用设备之一。带有传感器的摄像头已广泛用于无人驾驶航空器（UAV，更常被称为无人机），用于拍摄地面图像。无人机是一种无人遥控车辆，能够从基地飞行数公里。该车辆从地面控制，其尺寸从小如一本书到大如普通飞机不等。在许多情况下，该设备已预先编程，按飞行路径飞行。由于其通常尺寸较小，无人机

