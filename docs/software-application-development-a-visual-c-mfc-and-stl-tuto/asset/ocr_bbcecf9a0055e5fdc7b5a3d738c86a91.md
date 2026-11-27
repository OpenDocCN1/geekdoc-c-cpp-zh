```
// CScrollView-related change
dc.LPtoDP(&top_left); // convert logical pt based on
    logical block position to device pt
dc.LPtoDP(&bottom_right); // convert logical pt based on
    logical block position to device pt

// Set the rect tracker's position
m_RectTracker.m_rect.SetRect(top_left.x, top_left.y,
    bottom.right.y);

// Track the mouse's position till left mouse button up
tracker_flag = m_RectTracker.Track(pWnd, point, TRUE);
// 0 == item not tracked, 1 == item was tracked

// Get the new tracker position and update the new connection
end pt position with the tracker position
tail_pt = m_RectTracker.m_rect.CenterPoint();

dc.DPtoLP(&tail_pt); // CScrollView-related change convert
device units to logical units

// Check to snap connector to port
if ((*it_con)->GetRefFromPort() == NULL) // If not already a
    ref_from_port
{
    from_port = SnapConnectionTailPointToPort(tail_pt);
    // tail_pt passed by ref. and may be updated.
    if (from_port != NULL)
    {
        (*it_con)->SetRefFromPort(from_port);
    }
}
else // If already a ref-from-port, then the intention on
    moving the end pt. is to break the assoc. with the port.
{
    (*it_con)->SetRefFromPort(NULL);
    (*it_con)->SetConnectionPointTail(tail_pt);
}

// Check to snap connector to bend point
if ((*it_con)->GetRefFromPoint() == NULL) // If not already a
    ref_from point
{
    from_point = SnapConnectionTailPointToBendPoint(tail_pt);
    // tail_pt passed by ref. and may be updated.
    if (from_point != NULL)
    {
        (*it_con)->SetRefFromPoint(from_point);
    }
}
else // If already a ref-from-point, then the intention on
    moving the end pt. is to break the assoc. with the point.
{
    (*it_con)->SetRefFromPoint(NULL);
    (*it_con)->SetConnectionPointTail(tail_pt);
}
```