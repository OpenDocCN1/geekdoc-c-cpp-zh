# 30.6.3 MULTIPLE ANNOTATION MOVEMENT

Multiple diagram entities may be moved simultaneously by first circumscribing them with a tracking rectangle and then clicking inside the rectangle followed by movement to an alternative location. The flow of control for the tracking of multiple items involves the following function calls: (1) CDiagramEngView::OnLButtonDown(), (2) CDiagramEngDoc::TrackItem(), and (3) CDiagramEngDoc::TrackMultipleItems(). The TrackMultipleItems() function may be augmented as shown in bold in the following, to iterate through the annotation list and update the annotation positions; the ellipsis (...) denotes omitted, unchanged code.

```
int CDiagramEngDoc::TrackMultipleItems(CPoint point, CWnd *pWnd)
{
    int intersected = 0;
    int item_tracked = 0;
    int manual_rect = 1;
    int tracker_flag = 0;
    double blk_width;
    double delta = 0.25*m_dDeltaLength;
    static CPoint tracker_init; // require tracker_init for else clause
    on re-entry of OnLButtonDown
    CPoint an_posn;
    CPoint bend_pt;
    CPoint blk_posn;
    CPoint con_pt_posn;
    CPoint head_pt;
    CPoint tail_pt;
    CRectTracker temp_tracker;
    list<CAnnotation*> &annotation_list = GetSystemModel().
    GetAnnotationList();
    list<CAnnotation*>::iterator it_an;
    list<CBlock*> &blk_list = GetSystemModel().GetBlockList();
    list<CBlock*>::iterator it_blk;
    list<CConnection*>::iterator it_con;
    list<CConnection*> &con_list = GetSystemModel().GetConnectionList();
    list<CPoint>::iterator it_pt;
    CClientDC dc(pWnd);
    // CScrollView-related change
    //
    // -- IF A RUBBER BAND HAS NOT BEEN CREATED, THEN CREATE IT.
    if (m_iRubberBandCreated == 0)
    {
    ...
    }
    // -- IF A RUBBER BAND HAS BEEN CREATED, BUT LEFT-CLICK OUTSIDE OF
    // ENCLOSING REGION, THEN END TRACK ACTION.
    // CScrollView-related change: use the logical point "ptLogical"
    // rather than the device point "point"
    else if ((m_RectTracker.HitTest(point) == CRectTracker::hitNothing)
    && (m_iRubberBandCreated == 1))
    else if ((m_RectTracker.HitTest(ptLogical) ==
    CRectTracker::hitNothing) && (m_iRubberBandCreated == 1))
    {
    ...
    }
}
```