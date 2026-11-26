```
void CCode9B::Initialize()
{
    int i,j;
    t=0;
    srand(time(0));
    for (i=1;i<=m;i++,i++)
    {
        sv[i].DestroyWindow(); sPow[i].DestroyWindow();
        sA[i].DestroyWindow(); sB[i].DestroyWindow();
        for (j=1;j<=N;j++,j++)
        {
            sR[i][j].DestroyWindow();
        }
        v[i].WHome.x=WHome.x+10+rand() % (WEnd.x-WHome.x-30);
        v[i].WHome.y=WHome.y+10+rand() % (WEnd.y-WHome.y-30);
        v[i].CHome=ConvertWC(v[i].WHome);
        v[i].Power=10.0; v[i].Re=3.0;
        v[i].nR[0]=0;
    }
    for (i=1;i<=N;i++)
    {
        u[i].WHome.x=WHome.x+10+rand() % (WEnd.x-WHome.x-30);
        u[i].WHome.y=WHome.y+10+rand() % (WEnd.y-WHome.y-30);
        u[i].CHome=ConvertWC(u[i].WHome);
    }
    sPow[0].DestroyWindow(); sSensor.DestroyWindow();
    sTime.DestroyWindow(); sA[0].DestroyWindow(); sB[0].DestroyWindow();
}
```

```
CPoint CCode9B::ConvertCW(PT p) //converts C to W
{
    CPoint q;
    double m1,c1,m2,c2;
    m1=(double)(WEnd.x-WHome.x)/(CEnd.x-CHome.x);
    c1=(double)(WHome.x-CHome.x*m1);
    m2=(double)(WEnd.y-WHome.y)/(CEnd.y-CHome.y);
    c2=(double)(WHome.y-CHome.y*m2);
    q.x=xp.x*m1+c1;
    q.y=yp.y*m2+c2;
    return q;
}
```

```
PT CCode9B::ConvertWC(CPoint q) //converts C to W
{
    PT p;
    double m1,c1,m2,c2;
    m1=(CEnd.x-CHome.x)/(WEnd.x-WHome.x);
    c1=CHome.x-(double)WHome.x*m1;
    m2=(CEnd.y-CHome.y)/(WEnd.y-WHome.y);
    c2=CHome.y-(double)WHome.y*m2;
    p.x=q.x*m1+c1; p.y=q.y*m1+c2;
    return p;
}
```