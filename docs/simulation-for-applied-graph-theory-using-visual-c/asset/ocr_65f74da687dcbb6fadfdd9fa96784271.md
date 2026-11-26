```
Create(NULL, L"Delaunay Triangulation", WS_OVERLAPPEDWINDOW, CRect
(0, 0, 1200, 800));
WHome=CPoint (50, 50); WEnd=CPoint (600, 600);
CHome.x=-10; CHome.y=10; CEnd.x=10; CEnd.y=10;
eN.Create (WS_CHILD | WS_VISIBLE | WS_BORDER | SS_CENTER,
CRect (CPoint (WHome.x+140, WHome.y-40), CSize (70, 25)),
this, idc++);
Start.Create (L"Generate", WS_CHILD | WS_VISIBLE | BS_DEFPUSHBUTTON,
CRect (CPoint (WHome.x+250, WHome.y-40), CSize (150, 25)),
this, IDC_START);
fArial.CreatePointFont (80, L"Arial");
}
```

```
void CCode7b::OnPaint ()
{
CPaintDC dc (this);
CPen pBlack (PS_SOLID, 2, RGB (0, 0, 0));
dc.SelectObject (pBlack);
CRect rect=CRect (WHome.x, WHome.y, WEnd.x, WEnd.y);
dc.Rectangle (rect);
dc.SelectObject (fArial);
dc.TextOutW (WHome.x, WHome.y-35, L"#Nodes (3-20, Default: 15)");
}
```

```
void CCode7b::OnStart ()
{
CString s;
CClientDC dc (this);
CRect rect;
int i, rx, ry;
CPoint Q;
CBrush bkBrush (RGB (255, 255, 255));
rect=CRect (WHome.x+2, WHome.y+2, WEnd.x-2, WEnd.y-2);
dc.FillRect (rect, &bkBrush);
eN.GetWindowText (s); n=_ttoi (s);
n=(n<3 || n>20 ? 15:n);
srand (time (0));
dc.SelectObject (fArial);
for (i=1; i<=n; i++)
{
rx=WEnd.x-WHome.x-30; ry=WEnd.y-WHome.y-30;
Q.x=WHome.x+15+rand()%rx; Q.y=WHome.y+15+rand()%ry; P[i]
=ConvertWC (Q);
rect=CRect (Q.x, Q.y, Q.x+5, Q.y+5);
dc.FillSolidRect (rect, RGB (100, 100, 100)); dc.SetBkColor
(RGB (255, 255, 255));
s.Format (L"%d", i); dc.TextOutW (Q.x-10, Q.y-10, s);
s.Format (L"%d %.2f, %.2f", i, P[i].x, P[i].y);
dc.TextOutW (WHome.x+100, WHome.y+10*20*(i-1), s);
}
Triangulate ();
}
```

```
void CCode7b::Triangulate ()
{
CClientDC dc (this);
```