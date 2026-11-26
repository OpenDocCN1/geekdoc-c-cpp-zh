```
```cpp
void CCode4A::OnPaint()
{
    CPaintDC dc(this);
    CScreen s;
    CRect rct;
    CPen rPen(PS_SOLID,3,RGB(0,0,0));
    CPen mPen(PS_SOLID,2,RGB(0,0,0));
    CPen qPen(PS_SOLID,1,RGB(100,100,100));
    CPoint mPoint,pt;
    int i,j;
    dc.SelectObject(rPen);
    dc.Rectangle(home.x-home.y-10,end.x+10,end.y+10);
    dc.SelectObject(qPen);
    dc.SelectObject(mPen);
    for (i=1;i<=N;i++)
        for (j=1;j<=N;j++)
        {
            if (v[i].wt[v[j].home])
            {
                dc.MoveTo(CPoint(v[i].home));
                dc.LineTo(CPoint(v[j].home));
                mPen=CPen((v[i].home.x+v[j].home.x)/2,
                (v[i].home.y+v[j].home.y)/2);
                s.Format(_T("%d"),v[i].wt[v[j]]);
                dc.TextOut(mPoint.x,mPoint.y,s);
            }
        }
    dc.SelectObject(fHelvetica); dc.SelectObject(mPen);
    for (i=1;i<=N;i++)
        DrawNode(i);
    dc.TextOut(home.x+300,25,L"Source");
    dc.TextOut(home.x+280,55,L"Destination");
}
```
```

```
```cpp
int CCode4A::GetCUN()
{
    int minDistance=99;
    int cun;
    for (int i=1;i<=N;i++)
        if ((!fv[i]) && (minDistance>=v[Sv].sp[i]))
        {
            minDistance=v[Sv].sp[i];
            cun=i;
        }
    return cun;
}
```
```

```
```cpp
void CCode4A::Dijkstra()
{
    int cun; //closest unmarked node
    int count=0;
    //initialize
    for (int i=1;i<=N;i++)
        fv[i]=false;
}
```
```