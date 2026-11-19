# Table 10.24 Listing of OnTouchInput from ScribbleView.cpp

```
01 /* This is a listing of OnTouchInput */
02 BOOL CScribbleView::OnTouchInput(CPoint pt, int nInputNumber,
03 int nInputsCount, PTOUCHINPUT pInput)
04 {
05 CScribbleDoc* pDoc = GetDocument();
06 CClientDC aDC(this);
07 aDC.SelectObject(&m_BluePen);
08 double DistSq, Dist;
09 double BigDist = 20;
10 CString Change, BigChange;
11 Change = "no"; BigChange = "no";
12 if (pt := m_LastPoint) {
13 Change = "yes";
14 int dx = pt.x - m_LastPoint.x;
15 int dy = pt.y - m_LastPoint.y;
16 DistSq = dx*dx + dy*dy;
17 Dist = sqrt(DistSq);
18 if (Dist > BigDist) BigChange = "yes";
19 m_LastPoint = pt;
20 }
21 int i = PDoc->NumLines;
22 if ((Change == "yes") && (BigChange == "no")) {
23 pDoc->>LPoint[i] = m_LastPoint;
24 pDoc->>PPoint[i + 1] = m_LastPoint;
25 aDC.MoveTo(pDoc->>PPoint[i]); aDC.LineTo(pDoc->>LPoint[i]);
26 pDoc->>NumLines++;
27 }
28 if ((BigChange == "yes") || (Change == "no")) {
29 pDoc->>FPPoint[i] = m_LastPoint;
30 RedrawWindow();
31 }
32 return TRUE;
33 }
```

touched point (without using OnDraw). Line 26 increments NumLines. If a big change has occurred, line 29 begins a new line by updating FPoint and line 30 redraws the window executing OnDraw. The sensation that the user should receive is that finger motion results in the drawing of a continuous line while picking up the finger and touching again allows the beginning of a new line. We use the drawing functions in line 25 to draw the new line without delay because the use of OnDraw to refresh the full