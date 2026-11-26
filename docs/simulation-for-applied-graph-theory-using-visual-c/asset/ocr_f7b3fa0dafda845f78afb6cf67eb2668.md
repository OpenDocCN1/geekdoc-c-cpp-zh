```
h[i][j].c.x=h[i][j].b.x;
h[i][j].c.y=h[i][j].a.y-L*sin(PI/6)-L;
h[i][j].d.x=h[i][j].a.x;
h[i][j].d.y=h[i][j].a.y-2*L*sin(PI/6)-L;
h[i][j].e.x=h[i][j].a.x-L*cos(PI/6) ; h[i][j].e.y=h[i]
[j].c.y;
h[i][j].f.x=h[i][j].e.x; h[i][j].f.y=h[i][j].b.y;
}

K=1;
for (j=1;j<=n;j++)
{
    for (i=1;i<=m;i++)
    if (i&2==1)
    {
        if (j==1) //first column (f,e,a,d) and last columns (b,c)
        {
        r=k=(j-1)*(m+1);
        h[i][j].f.p=r; v[r].home=h[i][j].f;
        r++;
        h[i][j].e.p=r; v[r].home=h[i][j].e;
        r++;
        h[i][j].a.p=r; v[r].home=h[i][j].a;
        r++;
        h[i][j].d.p=r; v[r].home=h[i][j].d;
        h[i+1][j].f.p=h[i][j].d.p;
        r=k+j*(m+1);
        h[i][m].b.p=r; v[r].home=h[i][n].b;
        r++;
        h[i][m].c.p=r; v[r].home=h[i][n].c;
        k+=2;
        }
        if (j>1) //intermediate columns (b,c,a,d)
        {
            if (j==2 && i==1)
            k++;
            r=k+(j+1)*(m+1); h[i][j].f.p=r;
            h[i][j-1].b.p=h[i][j].f.p;
            v[r].home=h[i][j].f;
            r++;
            h[i][j].e.p=r; v[r].home=h[i][j].e;
            h[i][j-1].c.p=h[i][j].e.p;
            r=k+(j+2)*(m+1); h[i][j].a.p=r;
            v[r].home=h[i][j].a;
            r++;
            h[i][j].d.p=r; v[r].home=h[i][j].d;
            k+=2;
        }
    }
}
for (i=1;i<=m;i+=2)
    for (j=1;j<=n-1;j++)
```