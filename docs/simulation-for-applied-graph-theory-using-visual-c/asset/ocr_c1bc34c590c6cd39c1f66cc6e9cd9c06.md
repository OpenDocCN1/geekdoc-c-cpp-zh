# Computing the Minimum Spanning Tree

```
void CCode5A::Kruskal()
{
    CClientDC dc(this);
    CPaintDC ps;
    CPen mPSpath(PS_SOLID,3,RGB(0,100,200));
    int p1,p2,i,j;
    int p,q;
    SortEdges();
    for(i=1;i<=n;i;++i)
    {
        sets[i][1]=i;
        top[i]=1;
    }
    dc.SelectObject(pMSPath);
    MSTCost=0;
    for(i=1;i<=nEdges;i;++i)
    {
        p1=FindNode(graph_edge[i][1]);
        p2=FindNode(graph_edge[i][2]);
        if(p1!=p2)
        {
            p=graph_edge[i][1]; q=graph_edge[i][2];
            tree[graph_edge[i][1]][graph_edge[i][2]]=graph_edge[i][3];
            tree[graph_edge[i][2]][graph_edge[i][1]]=graph_edge[i][3];
            dc.MoveTo(v[p].Home); dc.LineTo(v[q].Home);
            MSTCost += graph_edge[i][3];
            e[p][q].ST=1; e[q][p].ST=1;
            for(j=1;j<=top[p];j;++)
            {
                top[p1]++;
                sets[p1][top[p1]]=sets[p2][j];
            }
            top[p2]=0;
        }
    }
}
```

```
int CCode5A::FindNode(int n)
{
    int i,j;
    for(i=1;i<=nEdges;i;++i)
        for(j=1;j<=top[i];j;++)
            if(n==sets[i][j])
                return 1;
    return -1;
}
```