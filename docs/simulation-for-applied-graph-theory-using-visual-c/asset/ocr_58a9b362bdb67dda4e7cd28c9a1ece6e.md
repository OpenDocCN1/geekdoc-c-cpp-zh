```
Q=ConvertCW(h[i] [j].e);   dc.LineTo(Q);
Q=ConvertCW(h[i] [j].f);   dc.LineTo(Q);
Q=ConvertCW(h[i] [j].a);   dc.LineTo(Q);
}

k=1;
for (j=1;j<=n;j++)
{
    for (i=1;i<=m;i++)
    for (i=2; i<=1)
    {
        if (j==1)   //first column (f,e,a,d), last columns (b,c)
        {
            r=k+(j-1)*(m+1);   DrawNode (r);
            r++;   DrawNode (r);
            r=k+(j+1)*(m+1);   DrawNode (r);
            r++;   DrawNode (r);
            r=k+j*(m+1);   DrawNode (r);
            r++;   DrawNode (r);
            k+=2;
        }
        if (j>1)
        {
            if (j==2 && i==1)   //intermediate columns (b,c,a,d)
            {
                k++;
                r=k+(j+1)*(m+1);   DrawNode (r);
                r++;   DrawNode (r);
                r=k+(j+2)*(m+1);   DrawNode (r);
                r++;   DrawNode (r);
                k+=2;
            }
        }
    }
}
}
```

```
void CCode2D::DrawNode (int u)
{
CClientDC dc (this);
CString a;
CPoint pt;
CRect rect;
CPen pBlack (PS_SOLID,1,RGB (0,0,0));
dc.SelectObject (pBlack);
pt=ConvertCW (v[u].home);
rect=CRect (pt.x-7,pt.y-7,pt.x+10,pt.y+7);
dc.Rectangle (rect);
a.Format ("%d",u); dc.TextOut (pt.x-5,pt.y-5,a);
}
```

```
CPoint CCode2D::ConvertCW(PT p)   //converts C to W
{
CPoint px;
double m1,c1,m2,c2;
```