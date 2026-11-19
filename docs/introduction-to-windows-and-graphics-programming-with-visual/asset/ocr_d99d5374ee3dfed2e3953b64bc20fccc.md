# Table 10.23 Listing of OnDraw from ScribbleView.cpp

```
01 /* This is a listing of OnDraw */
02 void CScribbleView::OnDraw(CDC* pDC) {
03 CScribbleDoc* pDoc = GetDocument();
04 ASSERT_VALID(pDoc);
05 if (!pDoc) return;
06 // TODO: add draw code for native data here
07 (pDC)->JustStarting(StartUpDisplay());
08 pDC->JustStarting = false;
09 CPoint RectDraw pDoc->FPtoP(pDC->NumLines);
10 pDC->Rectangle(RectDraw.x - 5, RectDraw.y - 5, RectDraw.x + 5,
11 RectDraw.y + 5);
12 pDC->SelectObject(&m_BluePen);
13 for (int i = 0; i < pDC->NumLines; i++) {
14 pDC->MoveTo(pDC->FPtoP(i)); pDC->LineTo(pDC->LPtoP(i));
15 }
16 }
```

the start of a new line or a continuation of the previous line. It also draws a continuing line if that is appropriate and it moves on to begin a new line, refreshing the full line drawn image if that is required. In Table 10.24, as a touch input is being processed, lines 05–07 prepare to store data by obtaining the document pointer and also prepare to draw lines by getting the client device context and selecting the blue pen. Lines 08–11 then initialize a few variables used in deciding on an appropriate response to the touch input. Lines 12–20 are active if the touch (or movement of a touch) represents a new point on the screen. Line 12 is specifically checking the current touch point against the last touch point. If a changed point is being processed, lines 14–18 then consider whether the change represents a BigChange. Line 19 then updates the member variable m_LastPoint.

The next segment of the OnTouchPoint function deals with a change which is not a big change by drawing a line to the new point. If the change is a big change, the current drawing is redrawn and the first point of the next line is established. Lines 22–27 deal with the small change case. Lines 23 and 24 update the coordinates of LPoint and the next FPoint to the touched point values. Line 25 draws a line to the current