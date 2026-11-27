```
m_ptPrevPos = ptLogical; // CScrollView-related change:
                           point changed to ptLogical
}
// DiagramEng (end)
//CView::OnMouseMove(nFlags, point);
CScrollView::OnMouseMove(nFlags, point); // DiagramEng: CView
                                               changed to CScrollView
}
```

# 28.4.2 AMENDING THE CDiagramEngDoc-Based FUNCTIONS

The CDiagramEngDoc functions that need to be modified, given the introduction of the CScrollView base class for CDiagramEngView, are TrackBlock(), TrackConnectionEndPoint(), and TrackConnectionEndPoint(). All three functions require similar changes to those made in the CDiagramEngView-based functions shown earlier, i.e., the creation of a CClientDC device context, the call to OnPrepareDC() to prepare the device context, and the use of the conversion functions DPtoLP() and/or LPtoDP(). The remaining CDiagramEngDoc functions, TrackMultipleItems() and DetermineTrackerDeltaPosition(), are considered in the following section.

# 28.4.2.1 CDiagramEngDoc::TrackBlock()

The CDiagramEngDoc::TrackBlock() function shown in the following is initially called from within the TrackItem() function of the same class to determine whether a block is being independently tracked/moved. The main for loop iterates over the list of blocks, and the conditional statement determines whether the block has been clicked; if so, the CRectTracker object, 'm_RectTracker', is set up (SetRect()), the mouse cursor position is tracked (Track()), and the final block position is set (CenterPoint()) and SetBlockPosition()). However, due to the presence of the CScrollView base class, a conversion needs to be made between the screen device coordinates and the underlying document logical coordinates. Initially a local CPoint object, 'ptLogical', is declared and initialized to that of the CPoint, 'point', object. Then the device context 'dc' is initially constructed using the pointer-to-CWnd, 'pWnd'. However, to call OnPrepareDC() from within the CDiagramEngDoc-based function, the pointer-to-CWnd, 'pWnd', is first cast to a pointer-to-CScrollView, and then the device context attributes are set. Thereafter, the cursor point is converted from device units to logical units in order to determine the Euclidean distance between the cursor point ('ptLogical') and the block position ('blk_posn'). If the block is clicked, the CRectTracker, 'm_RectTracker', object's top-left ('top_left') and bottom-right ('bottom_right') coordinates need to be set based upon the logical-units-based block position. Since the 'm_RectTracker' concerns the screen device coordinates, then the 'top_left' and 'bottom_right' coordinates need to be converted from the underlying logical coordinates to device coordinates using LPtoDP(). Finally, after the block has been moved, the block position, 'blk_posn', determined via CenterPoint() and hence in device units needs to be converted from device units to logical units using DPtoLP().

```
int CDiagramEngDoc::TrackBlock(CPoint point, CWnd *pWnd)
{
   int delta;
   int tracker_flag = 0; // integer increment
   double blk_width;
   double dist;
   CPoint bottom_right;
   CPoint top_left;
```