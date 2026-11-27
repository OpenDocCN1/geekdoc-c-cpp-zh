
```cpp
// CScrollView-related change
dc.LPtoDP(&top_left); // convert logical pt based on
    logical block position to device pt
dc.LPtoDP(&bottom_right); // convert logical pt based on
    logical block position to device pt

// Set the rect tracker's position
m_RectTracker.m_rect.SetRect(top_left.x, top_left.y,
    bottom_right.y);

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
    ref_from_point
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

```cpp
// Set flags
SetModifiedFlag(TRUE); // set the doc. as having been
modified to prompt user to save
UpdateAllViews(NULL); // indicate that sys. should redraw.
break;
}

// If the head pt is clicked
if (dist_to_head <= disk_r)
{
    top_left.x = head_pt.x - delta;
    top_left.y = head_pt.y - delta;
    bottom_right.x = head_pt.x + delta;
    bottom_right.y = head_pt.y + delta;
}

// CScrollView-related change
// dc.LPtoDP(&top_left); // convert logical pt based on
logical block position to device pt
// dc.LPtoDP(&bottom_right); // convert logical pt based on
logical block position to device pt

// Set the rect tracker's position
m_RectTracker.m_rect.SetRect(top_left.x, top_left.y,
    bottom_right.x, bottom_right.y);

// Track the mouse's position till left mouse button up
tracker_flag = m_RectTracker.Track(pWnd, point, TRUE);
// 0 ==> item not tracked, 1 ==> item was tracked

// Get the new tracker position and update the new connection
end pt position with the tracker position
head_pt = m_RectTracker.m_rect.CenterPoint();

dc.DPtoLP(&head_pt); // CScrollView-related change convert
device units to logical units

// Check to snap connector to port
if ((*it_con)->GetRefToPort() == NULL) // If not already a
ref to port
{
    to_port = SnapConnectionHeadPointToPort(head_pt);
    // head_pt passed by ref. and may be updated.
    if (to_port != NULL)
    {
        (*it_con)->SetRefToPort(to_port);
    }
}
else // If already a ref-to-port, then the intention on
moving the end pt. is to break the assoc. with the port.
{
    (*it_con)->SetRefToPort(NULL);
}
(*it_con)->SetConnectionPointHead(head_pt);

// Set flags
SetModifiedFlag(TRUE); // set the doc. as having been
modified to prompt user to save
```

```cpp
UpdateAllViews(NULL); // indicate that sys. should redraw.
break;
}
// end for
// Return flag indicating if an item was tracked: 0 => not tracked,
1 => tracked.
return tracker_flag;
}
```

## 28.5 TRACKING OF MULTIPLE ITEMS

The tracking of multiple items is initiated from the CDiagramEngDoc::TrackItem() function wherein a call is made to CDiagramEngDoc::TrackMultipleItems(), passing in the mouse cursor CPoint, "point", and the pointer-to-CWnd, "pWnd", objects. Prior to making the necessary CScrollView-related changes, the reader should review the operation of the TrackMultipleItems() function, first presented in Chapter 11 in particular Section 11.6; a brief explanation is provided here for convenience.

The TrackMultipleItems() function allows the creation of a rubber band to enclose a region of items on the palette, and then the enclosed items may be selected by left-clicking the interior of the bounded region (rubber band), and all contained items may be moved, i.e., translated, to a new location. The function has three main conditional clauses: (1) if a rubber band has not been created, then it to be (initially created, (2) if a rubber band has been created but a left-click event subsequently occurs outside the rubber band region, then the region containing items cannot be moved, so no movement action is taken, and (3) if a rubber band has been created and a left-click event subsequently occurs inside the rubber band region, then the region containing items can be translated to a new location, and the positions of the contained items are updated accordingly. The complete action of the TrackMultipleItems() function requires two entries into the function: creation of the rubber band and a check of the location of the subsequent left-click event. In addition, DetermineCurrentAndIntersectRects() determines whether a diagram entity lies within the rubber band region, and DetermineTrackerPosition() determines the change in position (translation) of the rubber band region through the initial and final positions of the center point of the "m_RectTracker" object.

The changes to be made to the TrackMultipleItems() function to allow it to work properly in the context of the scroll view are shown in bold in the following and involve (1) creating a logical CPoint object, (2) converting the tracker's position from device to logical coordinates for manual drawing of the tracking rectangle, (3) using the logical point, "ptLogical", in conditional tests, and (4) calling DetermineTrackerDeltaPosition() with the logical point to determine the change in position of the tracking rectangle.

```cpp
int CDiagramEngDoc::TrackMultipleItems(CPoint point, CWnd *pWnd)
{
 int intersected = 0;
 int item_tracked = 0;
 int manual_rect = 1;
 int tracker_flag = 0;
 double blk_width;
 double delta = 0.25*m_dDeltaLength;
 static CPoint tracker_init; // require tracker_init for else clause on re-entry of OnButtonDown
 CPoint bend_pt;
 CPoint blk_posn;
 CPoint delta_posn;
 CPoint head_pt;
 CPoint tail_pt;
 CRectTracker temp_tracker;
 list<CBlock*>& bk_list = GetSystemModel().GetBlockList();
 list<CBlock*>::iterator it_blk;
 list<CConnection*>::iterator it_con;
 list<CConnection*>& con_list = GetSystemModel().GetConnectionList();
 list<CPoint>::iterator it_pt;
 CClientDC dc(pWnd);

// CScrollView-related change
CPoint ptLogical; // logical point given change in scroll position.
((CScrollView*)pWnd)->OnPrepareDC(&dc); // prepare the dc given usage of the CScrollView base class
ptLogical = point; // make a copy of the device point
dc.DPtoLP(&ptLogical); // change point from device to logical coords

// -- If A RUBBER BAND HAS NOT BEEN CREATED, THEN CREATE IT.
if (m_iRubberBandCreated == 0)
{
    // Create a rubber band
    m_RectTracker.TrackRubberBand(pWnd, point, TRUE);
    m_RectTracker.m_rect.NormalizeRect();
    dc.DPtoLP(&m_RectTracker.m_rect); // CScrollView-related change: change to logical coords
    tracker_init = m_RectTracker.m_rect.CenterPoint();

    // Create a temporary rectangle indicating where the initial CRectTracker rectangle was.
    // This is done, since the temporary CRectTracker rectangle disappears upon fn exit.
    if(manual_rect) // Manually create a red, dotted lined rectangle
    {
        CPen len(PS_DOT, 1, RGB(255,0,0)); // create a pen
        CPen *pOldPen = dc.SelectObject(&len); // create a copy
        dc.SetROP2(R2_NOTXORPEN); // make the rectangle transparent
        dc.Rectangle(m_RectTracker.m_rect.TopLeft().x,
        m_RectTracker.m_rect.TopLeft().y, m_RectTracker.m_rect.
        BottomRight().x, m_RectTracker.m_rect.BottomRight().y);
        // create the rectangle using the m_RectTracker object coords.
        dc.SelectObject(pOldPen); // reset the old pen
    }
    else // Use the default black dotted lined rectangle
    {
        m_RectTracker.m_nStyle = CRectTracker::dottedLine;
        m_RectTracker.Draw(&dc);
    }
}

// Set flags.
m_iRubberBandCreated = 1; // rubber band state is active
tracker_flag = 1; // tracking of multiple items has commenced
return tracker_flag;
}
```
