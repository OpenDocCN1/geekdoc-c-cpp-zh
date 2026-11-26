
```cpp
for (i=1;i<=N;i++)
{
    Node[i][j].home=Node[i][1].home
    +CPoint((rSIZE+rSPACING)*(i-1),
    (rSIZE+rSPACING)*(j-1));
    Node[i][j].rect=CRect(Node[i][j].home,
    Node[i][j].home+CPoint(rSIZE,rSIZE));
    Node[i][j].w=Node[i][j].home+CPoint(0,rSIZE/2);
    Node[i][j].e=Node[i][j].home+CPoint(rSIZE,rSIZE/2);
    Node[i][j].n=Node[i][j].home+CPoint(rSIZE/2,0);
    Node[i][j].s=Node[i][j].home+CPoint(rSIZE/2,rSIZE);
}
for (i=0;i<=9;i++)
    pBus[i].CreatePen(PS_SOLID,2,pColor[i]);
}

void CCode10A::OnPaint()
{
    int i,j;
    CString s;
    CRect cPort;
    CPoint a,b;
    CPaintDC dc(this);
    CFont fArial;
    fArial.CreatePointFont(60,L"Arial");

    //draw the PEs and their ports
    dc.SelectObject(fArial);
    for (j=1;j<=N;j++)
    for (i=1;i<=N;i++)
    {
        dc.Rectangle(&Node[i][j].rect);
        s.Format(L"%d",i+j);
        dc.TextOutW(Node[i][j].home.x,Node[i][j].home.y-10,s);
        DrawPort(i,j,Node[i][j].w);
        DrawPort(i,j,Node[i][j].e);
        DrawPort(i,j,Node[i][j].n);
        DrawPort(i,j,Node[i][j].s);
    }

    //draw the grid lines
    for (j=1;j<=N;j++)
    for (i=1;i<=N;i++)
    {
        //horizontal grids
        if (i!=N)
        {
            a=Node[i][j].e+CSize(pSIZE/2,0);
            b=Node[i+1][j].w-CSize(pSIZE/2,0);
            dc.MoveTo(a); dc.LineTo(b);
        }
        //vertical grids
        if (j!=M)
        {
            a=Node[i][j].s+CSize(0,pSIZE/2);
            b=Node[i][j+1].n-CSize(0,pSIZE/2);
            dc.MoveTo(a); dc.LineTo(b);
        }
    }
}

//draw the buses whenever a PE is clicked
if (cPos.status) //if active
{
    dc.SelectObject(&pBus[BusColor]);
    dc.MoveTo(cPos.joint);
    dc.LineTo(cPos.A); dc.LineTo(cPos.B);
    if (cPos.dir==1) //eastbound
        cPos.jointPort=2;
    if (cPos.dir==2) //westbound
        cPos.jointPort=1;
    if (cPos.dir==4) //southbound
        cPos.jointPort=3;
    if (cPos.dir==3) //northbound
        cPos.jointPort=4;
}
if (cPos.status) //first time clicked
{
    dc.SelectObject(&pBus[BusColor]);
    if (cPos.dir==5) //terminate eastward
    {
        dc.MoveTo(cPos.joint);
        dc.LineTo(cPos.A); dc.LineTo(cPos.B);
    }
    if ((cPos.cI==1 || cPos.cI==N) || (cPos.cJ==1 || cPos.cJ==M))
    {
        if (cPos.cI==1)
            cPos.jointPort=2;
        if (cPos.cI==N)
            cPos.jointPort=1;
        if (cPos.cJ==1)
            cPos.jointPort=3;
        if (cPos.cJ==M)
            cPos.jointPort=4;
        dc.MoveTo(cPos.A); dc.LineTo(cPos.B);
        cPos.status=1;
    }
}

void CCode10A::DrawPort(int i,int j,CPoint Q)
{
    CClientDC dc(this);
    CRect rect;
    rect=CRect(Q.CSize(pSIZE/2,pSIZE/2),Q.CSize(pSIZE/2,pSIZE/2));
    dc.Ellipse(&rect);
}

void CCode10A::OnLButtonDown(UINT nFlags,CPoint pt)
{
    int i,j;
    CPoint OutUpLeft,OutDownRight;
    CPoint InUpLeft,InDownRight;
    CRect OutsideRect,InsideRect;
    cPos.pI=cPos.cI; cPos.pJ=cPos.cJ;
    cPos.cI=(pt.x-30)/(rSIZE+2*SPACING);
    cPos.cJ=(pt.y-30)/(rSIZE+2*SPACING);
    if (Node[cPos.cI][cPos.cJ].rect.PtInRect(pt))
    {
        if (cPos.status)
        {
            if (cPos.cI-cPos.pI==1 && cPos.cJ==cPos.pJ)
            {
                cPos.dir=1; //eastbound
                cPos.joint=cPos.B;
                cPos.A=Node[cPos.pI][cPos.pJ].e;
                cPos.B=Node[cPos.cI][cPos.cJ].w;
                if (cPos.jointPort==3)
                {
                    InUpLeft=cPos.joint;
                    InDownRight=cPos.A;
                }
                if (cPos.jointPort==2)
                {
                    InUpLeft=cPos.joint+CPoint(0,-1);
                    InDownRight=cPos.A+CPoint(0,1);
                }
                if (cPos.jointPort==4)
                {
                    InUpLeft=cPos.joint+CPoint(0,-rSIZE/2);
                    InDownRight=cPos.A+CPoint(0,rSIZE/2);
                }
                OutUpLeft=cPos.A+CPoint(0,-rSIZE/2);
                OutDownRight=cPos.B+CPoint(0,rSIZE/2);
            }
            if (cPos.cI-cPos.pI==-1 && cPos.cJ==cPos.pJ)
            {
                cPos.dir=2; //westbound
                cPos.joint=cPos.B;
                cPos.A=Node[cPos.pI][cPos.cJ].w;
                cPos.B=Node[cPos.cI][cPos.cJ].e;
                if (cPos.jointPort==3)
                {
                    InUpLeft=cPos.joint+CPoint(-rSIZE/2,0);
                    InDownRight=cPos.A+CPoint(rSIZE/2,0);
                }
                if (cPos.jointPort==1)
                {
                    InUpLeft=cPos.A+CPoint(0,-1);
                    InDownRight=cPos.joint+CPoint(0,1);
                }
                if (cPos.jointPort==4)
                {
                    InUpLeft=cPos.A;
                    InDownRight=cPos.joint;
                }
                OutUpLeft=cPos.B+CPoint(0,-rSIZE/2);
                OutDownRight=cPos.A+CPoint(0,rSIZE/2);
            }
            if (cPos.cI==cPos.pI && cPos.cJ-cPos.pJ==1)
            {
                cPos.dir=4;    //southbound
                cPos.joint=cPos.B;
                cPos.A=Node[cPos.pI][cPos.pJ].s;
                cPos.B=Node[cPos.cI][cPos.cJ].n;
                if (cPos.jointPort==2)
                {
                    InUpLeft=cPos.joint;
                    InDownRight=cPos.A;
                }
                if (cPos.jointPort==1)
                {
                    InUpLeft=cPos.A+CPoint(0,-rSIZE/2);
                    InDownRight=cPos.joint+CPoint(0,rSIZE/2);
                }
                if (cPos.jointPort==3)
                {
                    InUpLeft=cPos.joint+CPoint(-1,0);
                    InDownRight=cPos.A+CPoint(1,0);
                }
                OutUpLeft=cPos.A+CPoint(-rSIZE/2,0);
                OutDownRight=cPos.B+CPoint(rSIZE/2,0);
            }
            if (cPos.cI==cPos.pI && cPos.cJ-cPos.pJ==-1)
            {
                cPos.dir=3;    //northbound
                cPos.joint=cPos.B;
                cPos.A=Node[cPos.pI][cPos.pJ].n;
                cPos.B=Node[cPos.cI][cPos.cJ].s;
                if (cPos.jointPort==1)
                {
                    InUpLeft=cPos.A;
                    InDownRight=cPos.A+CPoint(rSIZE/2,rSIZE/2);
                }
                if (cPos.jointPort==4)
                {
                    InUpLeft=cPos.A+CPoint(-1,0);
                    InDownRight=cPos.A+CPoint(2,rSIZE);
                }
                if (cPos.jointPort==2)
                {
                    InUpLeft=cPos.A+CPoint(-rSIZE/2,0);
                    InDownRight=cPos.A+CPoint(0,rSIZE/2);
                }
                OutUpLeft=cPos.B+CPoint(-rSIZE/2,0);
                OutDownRight=cPos.A+CPoint(rSIZE/2,0);
            }
        }

        InsideRect=CRect(InUpLeft,InDownRight);
        InvalidateRect(InsideRect);
        OutsideRect=CRect(OutUpLeft,OutDownRight);
        InvalidateRect(OutsideRect);

        int SumSquare=(cPos.cI-cPos.pI)*(cPos.cI-cPos.pI)
        +(cPos.cJ-cPos.pJ)*(cPos.cJ-cPos.pJ);
        if (SumSquare==1)
        {
            cPos.status=0;
            BusColor++;
            if (BusColor==10)
                BusColor=0;
        }

        if (!cPos.status)
        {
            cPos.pI=cPos.cI; i=cPos.pI;
            cPos.pJ=cPos.cJ; j=cPos.pJ;
            if (cPos.cI==1) //starting from west
            {
                cPos.B=Node[i][j].w;
                cPos.A=cPos.B+CPoint(-10,0);
                OutUpLeft=Node[i][j].home+CPoint(-10,0);
                OutDownRight=Node[i][j].home+CPoint(0,rSIZE);
            }
            if (cPos.cI==N) //starting from east
            {
                cPos.B=Node[i][j].e;
                cPos.A=cPos.B+CPoint(10,0);
                OutUpLeft=Node[i][j].home+CPoint(rSIZE,0);
                OutDownRight=Node[i][j].home+CPoint(rSIZE+10,rSIZE);
            }
            if (cPos.cJ==1) //starting from north
            {
                cPos.B=Node[i][j].n;
                cPos.A=cPos.B+CPoint(0,-10);
                OutUpLeft=Node[i][j].home+CPoint(0,-10);
                OutDownRight=Node[i][j].home+CPoint(rSIZE,0);
            }
            if (cPos.cJ==M) //starting from south
            {
                cPos.B=Node[i][j].s;
                cPos.A=cPos.B+CPoint(0,10);
                OutUpLeft=Node[i][j].home+CPoint(0,rSIZE);
                OutDownRight=Node[i][j].home+CPoint(rSIZE,rSIZE+10);
            }
            cPos.joint=cPos.B;
            OutsideRect=CRect(OutUpLeft,OutDownRight);
            InvalidateRect(OutsideRect);
        }
    }
}
```

## 10.3 单行布线

单行布线是一个组合优化问题，可被归类为NP完全问题。一般来说，该问题可定义为绘制排列在单一轴上的引脚对的路径（称为网络），使得网络不会相互交叉。该问题的主要应用在于多层印刷电路板的设计，用于在电路的多个层间布线引脚和过孔。典型的PCB包含数百到数百万个电子元件，其设计需要合理规划。这些元件的设计包含两个主要问题：元件的布置和元件之间的布线。显然，元件的布置类似于图中节点的布置。在优化中，设施布局问题讨论了为战略性地放置元件获得最优网络的技术，这涉及图建模。元件之间的布线涉及常见的图论问题，如哈密顿路径、最小生成树和最短路径问题。

单行布线的主要目标是产生一种可实现方案，以最小化网络中的拥塞。单行布线问题的表述如下：给定一组均匀间距的引脚（端子或过孔），$p_i$ 为 $i = 1, 2, ..., m$，水平从左到右排列在一行中，称为*单行轴*，问题是绘制连接引脚对的路径，以最小化网络中的拥塞。连接一对引脚的每条路径称为一个*网络*，网络 $k$ 表示为 $n_k$。路径不能相互交叉，且必须从左到右绘制，不允许反向。

图 10.5 是一个具有 $m = 10$ 个引脚的单行网络示例。该图展示了从五个引脚配对的初始需求出发的单行网络实现，如下：

- $n_1 = (p_2 p_{10})$
- $n_2 = (p_4 p_{10})$
- $n_3 = (p_7 p_4)$
- $n_4 = (p_5 p_3)$
- 以及
- $n_5 = (p_2 p_6)$

![](img/a8606142bc4a7ea7790e3e66c279b754_325_0.png)

图 10.5 带有 10 个引脚的单行布线实现。
