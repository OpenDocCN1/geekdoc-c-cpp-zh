```
```cpp
{
    LineFlag++;
    if (LineFlag=1 && K<=NY)
    {
        Sv=k; dc.Rectangle (v[Sv] .rct);
        s.Format (L"%d",Sv);
        dc.TextOut (v[Sv] .home.x-15,
        v[Sv] .home.y-18,s);
    }
    if (LineFlag=2 && (k>Ny && K<=2*NY))
    {
        Dv=k;
        dc.Rectangle (v[Dv] .rct);
        Dj[kstra] ;
        if (v[Sv] .sp [Dv] !=99)
        {
            nBus++; DrawPath (); ShowTable ();
            Initialize ();
            s.Format (L"%d",Dv);
            dc.TextOut (v[Dv] .home.x-15,
            v[Dv] .home.y-18,s);
            v[Dv] .home;
        }
    else
    {
        LineFlag=0;
        dc.SelectObject (pBus [0]) ;
        dc.Rectangle (v[Sv] .rct) ;
        dc.Rectangle (v[Dv] .rct) ;
        s.Format (L"%d",Sv) ;
        dc.TextOut (v[Sv] .home.x-15,
        v[Sv] .home.y-18,s) ;
        s.Format (L"%d",Dv);
        dc.TextOut (v[Dv] .home.x-15,
        v[Dv] .home.y-18,s) ;
    }
    }
    if (LineFlag=2)
    LineFlag=0;
}
```
```

```
```cpp
void CCode4D::ShowTable ()
{
    int i,k,w,u;
    CString s,s;
    For (i=1;i<=nBus;i++)
    {
        table.DeleteItem (i-1);
        s.Format (L"%d",i); table.InsertItem (i-1,s,0);
        s.Format (L"%d",Bus [i] .Path [i]) ; table.SetItemText (i-1,1,s) ;
        w=Bus [i] .Nodes;
        s.Format (L"%d",Bus [i] .Path [w]) ; table.SetItemText (i-1,2,s) ;
        u=Bus [i] .Path [i] ; w=Bus [i] .Path [w];
        s.Format (L"%d",v[u] .sp [w]) ; table.SetItemText (i-1,3,s) ;
    }
}
```
```