Hence, add code to the TrackItem() function as shown in bold in the following to call TrackConnectionBendPoint() and check the returned value of the flag-like “tracker_flag” variable.

```
int CDiagramEngDoc::TrackItem(CPoint point, CWnd *pWnd)
{
    int tracker_flag = 0;

    // Track block
    tracker_flag = TrackBlock(point, pWnd);
    if(tracker_flag == 1)
    {
        return tracker_flag;
    }

    // Track connection end point
    tracker_flag = TrackConnectionEndPoint(point, pWnd);
    if(tracker_flag == 1)
    {
        return tracker_flag;
    }

    // Track connection bend point
    tracker_flag = TrackConnectionBendPoint(point, pWnd);
    if(tracker_flag == 1)
    {
        return tracker_flag;
    }

    // Return flag indicating if an item was tracked: 0 => not tracked,
    // 1 => tracked.
    return tracker_flag;
}
```

Now, add a public member function to the CDiagramEngDoc class with the prototype, int CDiagramEngDoc::TrackConnectionBendPoint(CPoint point, CWnd *pWnd), and edit the function as shown in the following. The developer will notice that there are two for loops: the first iterates through the list of connections in the current diagram, and the second iterates through all the bend points on the current connection. The conditional statement checks to see whether the bend point has actually been selected, i.e., if the cursor position at the left-button-down event is within a disc of radius r of the center of the bend point.

```
int CDiagramEngDoc::TraceConnectionBendPoint(CPoint point, CWnd *pWnd)
{
    int delta = (int)(0.25*m_dDeltaLength); // integer increment
    int tracker_flag = 0;
    double disc_r = 0.25*m_dDeltaLength;
    double dist;
    CPoint bend_pt;
    CPoint bottom_right;
    CPoint top_left;
    list<CCConnection*>::iterator it_con;
    list<CCConnection*>::iterator con_list = GetSystemModel()->GetConnectionList();
    list<CPoint*>::iterator it_pt;

    // Iterate through connection list
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
```