```
UpdateAllViews (NULL); // indicate that sys. should
redraw.
}
}// end for it_blk

// -- ITERATE THROUGH ALL CONNECTIONS (of this model)
for (it_con = con_list.begin(); it_con != con_list.end();
    it_con++)
{
    // TAIL POINT
    tail_pt = (*it_con)->GetConnectionPointTail();

    // Determine if item lies within rubber band
    intersected = DetermineCurrentAndIntersectRects
    (temp_tracker, tail_pt, delta);
    if(intersected)
    {
        if(item_tracked == 0)
        {
            // Determine the tracker's change in position
            // CScrollView-related change: use the logical point
            "ptLogical" rather than the device point "point"
            // item_tracked = DetermineTrackerDeltaPosition
            (pWnd, point, tracker_init, pson);
            item_tracked = DetermineTrackerDeltaPosition
            (pWnd, ptLogical, tracker_init, delta_pson);
        }

        // Check if the TAIL POINT is NOT CONNECTED to a PORT or
        // a BEND POINT: if so move it.
        if (((*it_con)->GetRefFromPort() == NULL) &&
            ((*it_con)->GetRefFromPort() == NULL))
        {
            // Update tail pt. posn.
            (*it_con)->SetConnectionPointTail
            (tail_pt + delta_pson);

            // Set flags
            SetModifiedFlag(TRUE); // set the doc. as having
            been modified to prompt user to save
            UpdateAllViews(NULL); // indicate that sys. should
            redraw.
        }
    }

    // HEAD POINT
    head_pt = (*it_con)->GetConnectionPointHead();

    // Determine if item lies within rubber band
    intersected = DetermineCurrentAndIntersectRects
    (temp_tracker, head_pt, delta);
    if(intersected)
    {
        if(item_tracked == 0)
        {
            // Determine the tracker's change in position
            // CScrollView-related change: use the logical point
            "ptLogical" rather than the device point "point"
```