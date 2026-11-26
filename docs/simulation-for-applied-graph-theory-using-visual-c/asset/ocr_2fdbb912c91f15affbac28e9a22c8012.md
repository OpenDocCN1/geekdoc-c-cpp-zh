```
void CCode48::Initialize()
{
    int i,j,K;
    double distance;
    bFlag=0;
    srand(time(0));
    for (i=1;i<=N;i++)
    {
        v[i].home.x=home.x+20+rand() % (end.x-home.x-50);
        v[i].home.y=home.y+20+rand() % (end.y-home.y-50);
        v[i].rect=CRect(v[i].home.x,v[i].home.x+25,v[i].home.y,v[i].home.x+25,v[i].
        home.y+25);
    }
    for (i=1;i<=N;i++)
    {
        v[i].wt[i]=0;
        for (j=i+1;j<=N;j++)
        {
            distance=sqrt(pow((double)(v[i].home.x-v[j].
            home.x),2)+pow((double)(v[i].home.y-v[j].home.y),2));
            if (distance<=linkRange
                v[i].wt[j]=1+rand() % 9;
            else
                v[i].wt[j]=99;
            v[j].wt[i]=v[i].wt[j];
        }
    }
    for (i=1;i<=N;i++)
    {
        for (j=1;j<=N;j++)
        {
            v[i].sp[j]=v[i].wt[j];
            for (k=1;k<=N;k++)
            alpha[i][j][k]=99;
        }
    }
    FloydWarshall();
    ShowTable();
}
```

```
void CCode48::OnPaint()
{
    CPaintDC dc(this);
    CString a;
    CRect rect;
    CPen rPen(PS_SOLID, 3, RGB(0, 0, 0));
    CPen mPen(PS_SOLID, 2, RGB(0, 0, 0));
    CPen qPen(PS_SOLID, 1, RGB(100, 100, 100));
    CPoint mPoint,pt;
    int i,j;
    dc.SelectObject(rPen);
    dc.Rectangle(home.x-10, home.y-10, end.x+10, end.y+10);
    dc.SelectObject(qPen);
    dc.SelectObject(Farial);
    for (i=1;i<=N;i++)
    {
        for (j=i+1;j<=N;j++)
        {
            if (v[i].wt[j] != 99)
```