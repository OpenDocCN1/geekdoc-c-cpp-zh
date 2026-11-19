# 11.1.3 Drawing and panning with mouse functions

We have used normal mouse interactions for drawing operations in the ZoomDraw project. This, of course, follows the pattern of our initial drawing projects of Chapter 5. However, in addition, we have added a few special considerations for touch screen operations. First, the GetMessageExtraInfo function has been used to inhibit drawing by an inadvertent touch of the screen (recall that a screen touch can be a left mouse click). Second, we have included corrections for zooming and panning so that when a mouse click is received, the intended image point is determined from the cursor position. And, third, we have made it possible to pan by screen touch when OnMouseMove is active.

Table 11.4 shows the message handler for OnLButtonDown. Here you can see in line 06 that we are concerned with obtaining button click details. As we have mentioned earlier, the Info variable is zero for a

# Table 11.4 Listing of OnLButtonDown from ZoomDrawView.cpp

```
01 /* * This is a listing of OnLButtonDown *\/
02 void CZoomDrawView::OnLButtonDown(UINT nFlags, CPoint point)
03 {
04     // TODO: Add your message handler code here and/or call default
05     CZoomDrawDoc* pDoc = GetDocument();
06     long Info = GetMessageExtraInfo();
07     if (Info == 0) {
08         int i = pDoc->NumLines();
09         pDoc->>Point[i].j.x = int (.5 + ((point.x - m_ZShiftX - m_ShiftX) /
10         m_ZoomMult());
11         pDoc->>Point[i].j.y = int (.5 + ((point.y - m_ZShiftY - m_ShiftY) /
12         m_ZoomMult());
13         pDoc->>Point[i].j + 1] = pDoc->>Point[i];
14         pDoc->NumLines++;
15         pDoc->>UpdateAllViews(NULL);
16     }
17     if (Info == 0) {
18         m_LDown = true;
19         m_SaveX = point.x;
20         m_SaveY = point.y;
21     }
22     CView::OnLButtonDown(nFlags, point);
23 }
```