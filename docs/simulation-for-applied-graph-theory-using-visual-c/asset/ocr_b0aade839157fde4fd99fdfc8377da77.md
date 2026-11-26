```
a.y=c.y+radius*sin(alpha);
A=ConvertCW(a);
beta=alpha;
while (beta<=alpha+theta)
{
    b.x=c.x+radius*cos(beta);
    b.y=c.y+radius*sin(beta);
    B=ConvertCW(b); dc.SetPixel(B.X,B.Y,RGB(200,0,0));
    beta +=0.01;
}
if (flag)
{
    dc.MoveTo(C); dc.LineTo(A);
    dc.MoveTo(B); dc.LineTo(C);
}
s.Format(L"t=%.8d",t); dc.TextOutW(end.x+50,home.y-30,s);

//determine if u[i] inside the sector
z=0;
for (i=1;i<=m;i++)
{
    tau=atan(u[i].Home.y-c.y)/(u[i].Home.x-c.x);
    if (u[i].Home.x>=c.x && u[i].Home.y>=c.y)
        phi=fabs(tau);
    if (u[i].Home.x<c.x && u[i].Home.y>=c.y)
        phi=PI-fabs(tau);
    if (u[i].Home.x<c.x && u[i].Home.y<c.y)
        phi=PI+fabs(tau);
    if (u[i].Home.x>=c.x && u[i].Home.y<c.y)
        phi=2*PI-fabs(tau);
    tmp=sqrt(pow(u[i].Home.x-c.x,2)+pow(u[i].Home.y-c.y,2));
    if ((phi >alpha && phi<=beta) && (tmp<=radius))
    {
        z++;
        Q[z][t]=i;
    }
}
ShowTable();
}
```

```
void CCode9A::ShowTable()
{
    CString s;
    int i,j;
    table.DestroyWindow();
    table.Create(WS_VISIBLE | WS_CHILD | WS_BORDER | LVS_REPORT
        | LVS_NOSORTHEADER,CRect(end.x+20,home.y+200,
        end.x+350,end.y),this,idc++);
    for (j=0;j<=t;j++) //j=column
    {
        s.Format(L"%d",j);
        table.InsertColumn(j,s,LVFCMT_CENTER,30);
    }
}
```