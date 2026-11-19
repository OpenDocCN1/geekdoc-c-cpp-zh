# Table 11.1 Listing of OnDraw from ZoomDrawView.cpp

```
01 /* This is a listing of OnDraw */
02 void CZoomDrawView::OnDraw(CDC* pDC
03 {
04 CZoomDrawDoc* pDoc = GetDocument();
05 ASSERT_VALID(pDoc); if (!pDoc) return;
06 //TODO: add draw code for native data here
07 if (pDoc->JustStarting == true) StartUpDisplay();
08 pDoc->JustStarting = false;
09 double NFPointX[100], NFPointY[100], NLPointX[100], NLPointY[100];
10 for (int i = 0; i < pDoc->NumLines; i++) {
11 NFPointX[i] = m_ZoomMult*pDoc->FPoint[i].x + m_ZShiftX + m_ShifX;
12 NFPointY[i] = m_ZoomMult*pDoc->FPoint[i] + m_ZShiftY + m_ShifY;
13 NLPointX[i] = m_ZoomMult*pDoc->LPoint[i].x + m_ZShiftX + m_ShifX;
14 NLPointY[i] = m_ZoomMult*pDoc->LPoint[i]y + m_ZShiftY + m_ShifY;
15 }
16 pDC->SelectObject(&m_BluePen);
17 for (int i = 0; i < pDoc->NumLines; i++) {
18 pDC->MoveTo(int(NFPointX[i]), int(NFPointY[i]));
19 pDC->LineTo(int(NLPointX[i]), int(NLPointY[i]));
20 }
21 }
```

external triangle with this default size. Then the interior detail was completed with a tight zoom in effect. After a few gestures using the capabilities of zooming and panning, the full detail of the Figure 11.1 triangle image becomes apparent in Figure 11.2.

We'll now consider the programming behind the ZoomDraw project. Following our normal pattern, we will discuss details of the most critical aspects of the code with the reader invited to further explore the full detail of the project coding within the Visual Studio development environment. The OnNewDocument function has minimal content in ZoomDraw. It simply sets the JustStarting variable to true and initializes (to zero) the other document variables NumLines, FPoint[0].x and FPoint[0].y. As the project continues to execute, the OnDraw function takes initial effect and then OnDraw frequently executes during program operation in response to touch screen gestures. OnDraw is shown in Table 11.1. Line 07 executes the StartUpDisplay function which tests for touch screen capability and displays a few prompts as a reference for