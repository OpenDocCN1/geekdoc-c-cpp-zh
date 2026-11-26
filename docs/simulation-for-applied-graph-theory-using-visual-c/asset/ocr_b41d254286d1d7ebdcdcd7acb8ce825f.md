```
}
m++;
}
```

```
void CCode3A::Multiply(int k)
{
    int i,j;
    double max,w[N+1];
    for (i=1; i<=n; i++)
    {
        w[i]=0;
        for (j=1;j<=n;j++)
            w[i] +=A[i][j] *Eigen[k] .v[j];
    }
    max=w[1];
    for (i=1;i<=n;i++)
        if (fabs(max)<fabs(w[i]))
        {
            max=w[i];
            lambda=max;
        }
    Eigen[k+1].lambda=max;
    for (i=1;i<=n;i++)
        Eigen[k+1] .v[i]=w[i]/Eigen [k+1] .lambda;
}
```

```
void CCode3A::ShowTable(double error [M+1],int m)
{
    CClientDC dc(this);
    CString s;
    CString S[]={"","v[1]","v[2]","v[3]","v[4]","v[5]","v[6]","v[7]",
"v[8]"};
    int i,k;
    CRect rcTable=CRect(60,50,960,500);
    table.DestroyWindow();
    //creates the list view window
    table.Create(WS_VISIBLE | WS_CHILD | WS_DLGFRAME | LVS_REPORT
    | LVS_NOSORTHEADER,rcTable,this,idc++);
    table.InsertColumn(0,L"",LVCFMT_CENTER,25);
    table.InsertColumn(1,L"Error",LVCFMT_CENTER,70);
    table.InsertColumn(2,L"Lambda",LVCFMT_CENTER,70);
    for (i=1;i<=n;i++)
    {
        table.InsertColumn(i+2,S[i],LVCFMT_CENTER,70);
    }
    for (k=0;k<=m+1;k++)
    {
        s.Format(L"%d",k); table.InsertItem(k,s,0);
        if (k>0)
        {
            s.Format(L"%lf",Eigen[k] .lambda); table.
            SetItemText (k,2,s);
            if (k<m+1)
            {
```