OnDraw function. In this SimpleAnimate program, NoseTip can be changed by various mouse or keyboard interactions as we will discuss in the following sections.

# 5.4.1 Movement by mouse inputs

When the user clicks the left mouse button in the SimpleAnimate program, the OnLButtonDown function listed in Table 5.15 is activated. This function sets the NoseTip coordinates to the mouse cursor position and immediately moves the drawing to that location. Specifically, line 05 obtains a pointer to the active document and line 06 uses the pointer to change the coordinate values of NoseTip. Line 07 sets the view class member variable m_LeftDown to “Yes” to record that the left button is being held down and preparing for possible mouse movements. On line 08, the function UpdateAllViews is called for the document. This MFC function (mentioned previously in Section 4.5) is provided within the document base class CDocument. With the argument NULL, it updates all of the device contexts carrying a view of the document. In our case, this means that the open window is erased and that the OnDraw function is called to redraw our face using the new NoseTip coordinates. Note that the initial value of m_LeftDown was set to “No” in the constructor function CSimpleAnimateView. When the left button is released again, the OnLButtonUp function (not listed here) simply sets m_LeftDown back to “No”.

Table 5.15 Listing of OnLButtonDown from SimpleAnimateView.cpp

| Line | Content |
|------|---------|
| 01 | /* This is the listing of OnLButtonDown */ |
| 02 | void CSimpleAnimateView::OnLButtonDown(UINT nFlags, CPoint point) |
| 03 | { |
| 04 | // TODO: Add your message handler code here and/or call default |
| 05 | CSimpleAnimateDoc* pDoc = GetDocument(); |
| 06 | pDoc->NoseTip = point; |
| 07 | m_LeftDown = "Yes"; |
| 08 | pDoc->UpdateAllViews(NULL); |
| 09 | CView::OnLButtonDown(nFlags, point); |
| 10 | } |