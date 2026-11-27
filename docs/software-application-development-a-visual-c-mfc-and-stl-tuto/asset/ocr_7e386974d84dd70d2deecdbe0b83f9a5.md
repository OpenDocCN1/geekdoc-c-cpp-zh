```
UpdateAllViews( NULL ); // this fn calls OnDraw to redraw the
 system model.
 SetModifiedFlag( TRUE ); // prompt the user to save
 }
 }

 return move_flag;
}
```

The developer will notice that FineMoveAnnotation() is of the same structure as FineMoveBlock() and FineMoveConnectionBendPoint(). However, the integer flag-like variable, "m_iFineMoveFlag", is set to four in the code given earlier, to indicate that an annotation is being moved; in FineMoveBlock(), this variable is set to two, and in FineMoveConnectionBendPoint(), it is set to three, denoting the (consistent) independent movement of blocks and bend points respectively.

# 30.6.2 DIRECT MOVEMENT OF AN ANNOTATION

The software user needs to also be able to left-click an annotation and move it directly, in the same way a block can be selected and moved via a left-button-down action. The flow of control for the direct movement of a block involves the following function calls: (1) CDiagramEngView::OnLButtonDown(), (2) CDiagramEngDoc::TrackItem(), and (3) CDiagramEngDoc::TrackClick(), wherein the latter, the CRectTracker object, "m_RectTracker", is used to update the block position. Here, the CDiagramEngDoc::TrackItem() function should be augmented as shown in bold in the following to call the CDiagramEngDoc::TrackAnnotation() function to be added next.

```
int CDiagramEngDoc::TrackItem(CPoint point, CWnd *pWnd)
{
 int tracker_flag = 0;
 // Track block
 tracker_flag = TrackBlock(point, pWnd);
 if(tracker_flag != 0)
 {
 GetSystemModel().NullifyNegativeCoordinates();
 // CScrollView-related change
 return tracker_flag; // return since an item was tracked
 }
 // Track connection end point
 tracker_flag = TrackConnectionBendPoint(point, pWnd);
 if(tracker_flag != 0)
 {
 GetSystemModel().NullifyNegativeCoordinates();
 // CScrollView-related change
 return tracker_flag; // return since an item was tracked
 }
 // Track connection bend point
 tracker_flag = TrackConnectionBendPoint(point, pWnd);
 if(tracker_flag != 0)
```