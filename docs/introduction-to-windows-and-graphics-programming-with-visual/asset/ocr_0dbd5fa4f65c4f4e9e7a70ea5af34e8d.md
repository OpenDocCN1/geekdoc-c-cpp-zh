# Table 5.6 Listing of OnDraw from SimpleDrawView.cpp

```
01 /* This is the listing of OnDraw */
02 void CSimpleDrawView::OnDraw(CDC* pDC)
03 {
04   CSimpleDrawDoc* pDoc = GetDocument();
05   ASSERT_VALID(pDoc);
06   if (!pDoc)return;
07   // TODO: add draw code for native data here
08   pDC->SelectObject(&m_BluePen);
09   for (int i=0; i < pDoc->NumLines; i++) {
10   pDC->MoveTo(pDoc->FPoint[i]);
11   pDC->LineTo(pDoc->LPoint[i]);
12   }
```

have been coded to increment NumLines and add points to the FPoint and LPoint arrays. Whenever the window is adjusted and must be redrawn, OnDraw executes and redraws the image stored in the document by NumLines and the arrays FPoint and LPoint.

The message handling functions for mouse clicks OnRButtonDown and OnLButtonDown were added to the view class CSimpleDrawView by using the Properties window of the CSimpleDrawView class. The right button function is listed in Table 5.7 and only serves to start a fresh line. It must, however, have access to the document and line 05 obtains the document pointer pDoc for that purpose. Line 06 is the only other line of homebrew code. It uses the document pointer to directly set the coordinates of the first point of the current line to “point” which is the present cursor position as received in the argument list of line 02. Notice

# Table 5.7 Listing of OnRButtonDown from SimpleDrawView.cpp

```
01 /* This is the listing of OnRButtonDown */
02 void CSimpleDrawView::OnRButtonDown(UINT nFlags, CPoint point)
03 {
04 // TODO: Add your message handler code here and/or call default
05 CSimpleDrawDoc* pDoc = GetDocument();
06 pDoc->FPoint[pDoc->NumLines] = point;
07 CView::OnRButtonDown(nFlags, point);
08 }
```