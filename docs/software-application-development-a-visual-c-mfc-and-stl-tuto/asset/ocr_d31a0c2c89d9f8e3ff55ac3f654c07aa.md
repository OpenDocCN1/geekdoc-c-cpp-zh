Now, make a call from within the TrackConnectionBendPoint() function to update the connection tail end point given its association to another connection's bend point, i.e., add the code after getting the new tracker position, and before the setting of flags, as shown in bold in the following:

```
int CDiagramEngDoc::TrackConnectionBendPoint(CPoint point, CWnd *pWnd)
{
    ...
    // If the bend pt is clicked
    // if (dist <= disc_r)
    {
        // Assign rectangle setting values
        top_left.x = bend_pt.x - delta;
        top_left.y = bend_pt.y - delta;
        bottom_right.x = bend_pt.x + delta;
        bottom_right.y = bend_pt.y + delta;

        // Set the rect tracker's position
        m_RectTracker.m_rect.SetRect(top_left.x, top_left.y,
        bottom_right.x, bottom_right.y);

        // Track the mouse's position till left mouse button up
        tracker_flag = m_RectTracker.Track(pWnd, point, TRUE);
        // 0 => item not tracked, 1 => item was tracked

        // Get the new tracker position and update the connection bend pt
        position with the tracker position.
        *it_pt = m_RectTracker.m_rect.CenterPoint();

        // Update any connection's tail point if it was connected to this
        bend point
        m_SystemModel.UpdateConnectionPointTailToBendPoint(&(*it_pt));

        // Set flags
        SetModifiedFlag(TRUE); // set the doc. as having been
        modified to prompt user to save
        UpdateAllViews(NULL); // indicate that sys. should redraw.
        break;
    } // end if dist
    ...
}
```

Hence, the code that was altered (shown in bold in the following) in the DrawConnection() function to take into consideration any connection tail points that may have been associated with a connection bend point, i.e.,

```
void CConnection::DrawConnection(CDC *pDC)
{
    int pen_color = RGB(0,0,0); // White = RGB(255,255,255),
    Black = RGB(0,0,0);
    ...
    // The value returned by SelectObject() is a ptr to the obj. being
    // replaced, i.e. an old-pen-ptr.
    CPen *pOldPen = pDC->SelectObject(&pen);

    if (m_pRefFromPoint != NULL)
    {
        // Move to the bend_point to which the tail point is connected
        // (if it's connected)
```