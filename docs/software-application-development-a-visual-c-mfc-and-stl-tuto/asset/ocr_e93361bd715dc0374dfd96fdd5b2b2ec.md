```
UpdateAllViews(NULL); // indicate that sys. should redraw.
        break;
    }
}
// Return flag indicating if an item was tracked: 0 => not tracked,
// 1 => tracked.
return tracker_flag;
}
```

# 28.4.2.2 CDiagramEngDoc::TrackConnectionBendPoint()

The changes to be made to the TrackConnectionBendPoint() function, shown in bold in the following, are ver similar to those made for the TrackBlock() function earlier, i.e., (1) a local CPoint object to record a logical point is initialized, (2) the device context is constructed, (3) the attributes of the device context are set, (4) the cursor point in device units is converted to logical units (DPtoLP()), (5) the Euclidean distance between the logical point ("ptLogical") and a connection bend point ("bend_pt") is determined, (6) the "m_RectTracker" bounding coordinates, "top_left" and "bottom_right", determined using the logical bend point position, are converted from logical to device units, and, finally, (7) after the bend point is moved, the bend point position (CenterPoint()) is converted from device units back to the underlying document-based logical units.

```
int CDiagramEngDoc::TrackConnectionBendPoint(CPoint point, CWnd *pWnd)
{
    int delta = (int) (0.25*m_dDeltaLength); // integer increment
    int tracker_flag = 0;
    double disc_r = 0.1*m_dDeltaLength;
    double dist;
    CPoint bend_pt;
    CPoint bottom_right;
    CPoint top_left;
    list<CConnection*>::iterator it_con;
    list<CConnection*> con_list = GetSystemModel().GetConnectionList();
    list<CPoint>::iterator it_pt;

    // CScrollView-related change
    CPoint ptLogical = point; // local point to record the point in
    logical units
    CClientDC dc(pWnd); // create a device context using the
    pointer-to-CWnd pWnd.
    (CScrollView*)pWnd) ->OnPrepareDC(&dc); // prepare the device
    context casting pWnd to ptR-to-CScrollView
    dc.DPtoLP(&ptLogical); // use the dc to convert ptLogical from
    device to logical units

    // Iterate through connection list
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
    {
        // Get connection bend pts.
        list<CPoint> &bend_pts_list = (*it_con)->
        >GetConnectionBendPointsList();

        // Iterate through all bend pts. for this connection
        for(it_pt = bend_pts_list.begin(); it_pt != bend_pts_list.end();
        it_pt++)
        {
            bend_pt = *it_pt;
```