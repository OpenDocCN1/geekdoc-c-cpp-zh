```
{
    dc.MoveTo (CPoint (v[i].home));
    dc.LineTo (CPoint (v[j].home));
    mPoint=CPoint ((v[i].home.x+v[j].home.x)/2,
    (v[i].home.y+v[j].home.y)/2);
    s.Format (L"%d*", v[i].wt[j]);
    dc.TextOut (mPoint.x, mPoint.y,s);
}
dc.SelectObject (fHelvetica); dc.SelectObject (mPen);
for (i=1;i<=N;++i)
{
    DrawNode (i);
}
dc.TextOutW(home.x+70,end.y+20,L"Click any two nodes to see the
shortest path");
}
```

```
void CCode4b::FloydWarshall ()
{
    int i,j,k,m,x;
    for (i=1;i<=N;i++)
    for (j=1;j<=N;j++)
    for (k=1;k<=N;k++)
    if (v[j].sp[i]!=99 || v[i].sp[k]!=99 || v[j].sp[k]!=99)
    if (v[j].sp[i]+v[i].sp[k]<v[j].sp[k])
    {
        r=1;
        v[j].sp[k]=v[j].sp[i+v[i].sp[k];
        for (m=1;m<=N;m++)
        alpha[j][k] [m]=99;
        for (m=1; m<=N; m++)
        if (alpha[j][i] [m]!=99)
        alpha[j][k] [r++]=alpha[j] [i] [m];
        for (m=1; m<=N; m++)
        if (alpha[i][k] [m]!=99)
        alpha[j][k] [r++]=alpha[i] [k] [m];
    }
}
```

```
void CCode4b::Compute ()
{
    CClientDC dc (this);
    CString s;
    CPen pBlue (PS_SOLID, 3, RGB (0, 0, 200));
    int k,u,w,r;
    dc.SelectObject (fHelvetica);
    s.Format (L"Total Costs:%d", v[Sv] .sp[Dv]);
    dc.TextOut (end.x+20, y.y+10,s);
    r=1;
    DrawWPath (r,Sv,0);
    dc.SelectObject (pBlue);
    w=Sv; dc.MoveTo (v[w].home);
    for (k=1; k<=N; k++)
    {
    u=alpha[Sv] [Dv] [k];
```