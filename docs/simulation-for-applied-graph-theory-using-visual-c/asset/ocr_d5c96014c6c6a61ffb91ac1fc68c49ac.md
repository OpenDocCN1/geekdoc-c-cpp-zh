```
CCode8A::CCode8A(){
hBar=8; sBar=3;
home=CPoint (150,0) ; end=CPoint (900, 200) ;
Create (NULL,L"Dynamic Machine Scheduling Model",
WS_OVERLAPPEDWINDOW,CRect (0,0,900,700)) ;
t=0; n0= nSuccessfulJobs=0;
for (int k=1;k<=MM;k++)
{
PE[k].status=0;
PE[k].totJobs=0;
PE[k].totExecTime=0;
}
mPE[1] [1] .home=CPoint (home.x+50,end.y+50) ;
mPE[1] [1] .rect=CRect (CPoint (mPE [1] [1] .home,CSize(50,50)) ;
for (int j=1;j<=M;j++)
for (int i=1;i<=j;i++)
{
mPE [i] [j] .home=mPE [1] [1] .home+CPoint (80*(i-1),
80*(j-1)) ;
mPE[i][j] .rect=CRect (mPE[i] [j] .home,mPE[i] [j] .
home+CPoint (40,40)) ;
}
fArial.CreatePointFont ( 70,L"Arial") ;
}
```

```
void CCode8A::OnPaint ()
{
CPaintDC dc (this) ;
CString s ;
dc.TextOut (home.x+100, 640,
"Press SPACEBAR to simulate the discrete event") ;
CPen pBlue (PS_SOLID,1,RGB (100,100,100)) ;
dc.SelectObject (&pBlue) ;
dc.Rectangle (CRect (home.x-140, home.y+10, home.x-30,635)) ;
dc.MoveTo (home.x-140, home.y+195) ; dc.LineTo (end.x-31,home.y+195) ;
dc.MoveTo (home.x-110, home.y+10) ; dc.LineTo (home.x-110, home.y+195) ;
dc.MoveTo (home.x-70, home.y+10) ; dc.LineTo (home.x-70, home.y+195) ;
dc.MoveTo (home.x-5, home.y+10) ; dc.LineTo (home.x-5, home.y+195) ;
dc.SelectObject (&fArial) ;
For (int i=1;i<=MM;i++)
s.Format (L"%d",i) ;
dc.TextOut (20,3+(hBar+sBar)*i,s) ;
DrawMesh () ;
}
```

```
void CCode8A::OnKeyDown (UINT nChar, UINT nRep, UINT nFlags)
{
CClientDC dc (this) ;
CString s ;
CRect rct ;
CBrush bWhite (RGB (255,255,255)) ;
```