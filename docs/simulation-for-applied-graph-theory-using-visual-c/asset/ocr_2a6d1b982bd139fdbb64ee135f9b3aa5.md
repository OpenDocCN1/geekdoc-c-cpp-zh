```
dc.TextOutW(end.x+35+30*vChannel[v[i].channel], home.y+3+25*v[i].
channel,s);
s.Format(L"%# Colors=%d",kMax); dc.TextOutW(end.x+30,home.y-3,s);
}

void CCode3C::ShowTable()
{
    CString s;
    int i,j;
    cocTable.DestroyWindow(); adjTable.DestroyWindow();
    CRect rct;

    //creates the list view window
    rct=CRect (CPoint(end.x+220,home.y-10),CSize(250,300));
    adjTable.Create (WS_VISIBLE | WS_CHILD | WS_DLGFRAME | LVS_REPORT
    | LVS_NOSORTHEADER, rct, this, idc++);
    rct=CRect (CPoint(end.x+220,home.y+300),CSize(250,300));
    cocTable.Create (WS_VISIBLE | WS_CHILD | WS_DLGFRAME | LVS_REPORT
    | LVS_NOSORTHEADER, rct, this, idc++);

    for (j=0;j<n;j++)
    {
        s.Format (j==0 ? L"Adj" : L"%d",j);
        adjTable.InsertColumn (j, s, LVCFMT_CENTER, (j==0 ? 35:30));
        s.Format ((i==0) ? L"Coc" : L"%d",j);
        cocTable.InsertColumn (j, s, LVCFMT_CENTER, (j==0 ? 35:30));
    }
    for (i=1;i<n;i++)
    {
        s.Format (L"%d",i); adjTable.InsertItem(i-1,s,0);
        s.Format (L"%d",i); cocTable.InsertItem(i-1,s,0);
        for (j=1;j<n;j++)
        {
            (i-1,j,s);
            s.Format (L"%d",v[i].adj[j]); adjTable.SetItemText
            (i-1,j,s);
            s.Format (L"%d",v[i].coc[j]); cocTable.SetItemText
        }
    }
}
```