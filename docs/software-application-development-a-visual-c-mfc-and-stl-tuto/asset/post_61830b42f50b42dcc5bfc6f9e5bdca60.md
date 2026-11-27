
```cpp
m_pRefFromPort = NULL;    // from-port ref.
m_pRefToPort = NULL;      // to-port ref.
m_pSignal = new CSignal;  // contained ptr-to-CSignal
}
```

Now, when the code is compiled and run, the tail point of one connection may be snapped to a bend point of another, and when the bend point is moved, the tail point moves with the bend point as shown in Figure 8.3.

In addition, in the DrawConnection() function, the call to DrawArrowHead(pDC, final_pt, m_ptHead) uses the “final_pt” and the “m_ptHead” to determine the angular orientation of the arrowhead. The developer will recall that “final_pt” is either the tail point or the final bend point on the connection object prior to the head point. However, when a tail point is connected to another connection object’s bend point, the tail point position must be updated if the bend point to which it is attached is moved. Hence, code should be added that explicitly sets the value of the CConnection member variable, “m_ptTail”.

Hence, add a public member function to the CSystemModel class with the prototype void CSystemModel::UpdateConnectionPointTailToBendPoint(CPoint *bend_pt), and edit it as shown in the following:

```cpp
void CSystemModel::UpdateConnectionPointTailToBendPoint(CPoint *bend_pt)
{
    list<CConnection*>::iterator it_con;
    // Iterate through the list of connections
    for(it_con = m_lstConnection.begin(); it_con != m_lstConnection.end(); it_con++)
    {
        // If current connection tail point is associated with another
        // connection’s bend point
        if((*it_con)->GetRefFromPoint() == bend_pt)
        {
            // Update the tail point (member variable) with the new bend
            // point position.
            (*it_con)->SetConnectionPointTail(*bend_pt);
        }
    }
}
```

![](img/6111abe16905abce988c6281cdf49178_223_0.png)

FIGURE 8.3 Movement of a tail point with a bend point: (a) tail point connected to a bend point and (b) tail point moves with the moving bend point.

Now, make a call from within the TrackConnectionBendPoint() function to update the connection tail end point given its association to another connection's bend point, i.e., add the code after getting the new tracker position, and before the setting of flags, as shown in bold in the following:

```cpp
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

        // Get the new tracker position and update the connection bend point position with the tracker position.
        *it_pt = m_RectTracker.m_rect.CenterPoint();

        // Update any connection's tail point if it was connected to this bend point
        m_SystemModel.UpdateConnectionPointTailToBendPoint(&(*it_pt));

        // Set flags
        SetModifiedFlag(TRUE); // set the document as having been modified to prompt user to save
        UpdateAllViews(NULL); // indicate that system should redraw.
        break;
    } // end if dist
    ...
}
```

Hence, the code that was altered (shown in bold in the following) in the DrawConnection() function to take into consideration any connection tail points that may have been associated with a connection bend point, i.e.,

```cpp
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
        pDC->MoveTo(*m_pRefFromPoint);
    }
    else
    {
        // Move to the tail point.
        pDC->MoveTo(m_ptTail);
    }
    ...
}
```

can now be replaced with the following single line (shown in bold), since now the CConnection member variable “m_ptTail” has been updated explicitly using the call to the function UpdateConnectionPointTailToBendPoint(). The redundant code is commented out.

```cpp
void CConnection::DrawConnection(CDC *pDC)
{
    int pen_color = RGB(0,0,0); // White = RGB(255, 255, 255),
    Black = RGB(0,0,0);
    int pen_width = 1; // pen width
    double dDeltaLength; // std default reference delta length
    double length; // length of side of rectangle bounding ellipse
    CPoint bend_pt; // temp point to hold bend point.
    CPoint bottom_right; // bottom right corner coord. of rectangle bounding ellipse
    CPoint final_pt = m_ptTail; // init as tail point in case there are no bend points.
    CPoint top_left; // top left corner coord. of rectangle bounding ellipse
    list<CPoint>::iterator it_pt;
    // Set length
    dDeltaLength = GetDocumentGlobalFn()->GetDeltaLength();
    length = 0.2*dDeltaLength;
    // Create the pen
    CPen iPen(PS_SOLID, pen_width, pen_color);
    // Select the pen as the drawing obj.
    // The value returned by SelectObject() is a ptr to the obj. being
    // replaced, i.e. an old-pen.ptr.
    CPen *pOldPen = pDC->SelectObject(&iPen);
    /*if(m_pRefFromPoint != NULL)
    {
    // Move to the bend point to which the tail point is connected
    // (if it's connected.
    pDC->MoveTo(*m_pRefFromPoint);
    }
    else
    {
    // Move to the tail point.
    pDC->MoveTo(m_ptTail);
    }*/
    // Move to the tail point. (m_ptTail always updated so can use just this line rather than the above).
    pDC->MoveTo(m_ptTail);

    // Iterate through the bend points drawing lines between them.
    for(it_pt = m_lastBendPoints.begin(); it_pt != m_lastBendPoints.end(); it_pt++)
    {
        // Draw a line to the bend point.
        pDC->LineTo(*it_pt);
        // Set the current bend point as the point prior to the head_pt: used for DrawArrowHead().
        final_pt = *it_pt;
    }
    // Line to head point.
    pDC->LineTo(m_ptHead);
    // Iterate through the bend points drawing ellipses at each point.
    for(it_pt = m_lastBendPoints.begin(); it_pt != m_lastBendPoints.end(); it_pt++)
    {
        // Draw an ellipse about the bend point.
        bend_pt = *it_pt;
        top_left.x = (int) (bend_pt.x - length*0.5);
        top_left.y = (int) (bend_pt.y - length*0.5);
        bottom_right.x = (int) (bend_pt.x + length*0.5);
        bottom_right.y = (int) (bend_pt.y + length*0.5);
        pDC->Ellipse(top_left.x, top_left.y, bottom_right.x,
        bottom_right.y);
    }
    // Reset the previous pen
    pDC->SelectObject(pOldPen);
    // Draw arrowhead
    DrawArrowhead(pDC, final_pt, m_ptHead);
}
```

These changes do not reflect a perfect design. This may be a suboptimal workaround, but allows the code to continue to evolve in a consistent manner, i.e., consistent with previous design decisions.

## 8.3 DELETION OF A BEND POINT TO WHICH A CONNECTION IS ATTACHED

The current state of the DeleteConnectionBendPoint() function allows simple deletion of a bend point from a existing connection line. However, now with the additional complexity of the possibility of a secondary connection's tail point being attached to a primary connection's bend point, a check is required to determine whether the reference-from-point, "m_pRefFromPoint", of the secondary connection is the bend point of another primary connection object. The following changes are necessary:

- 1. Add a public member function to the CDiagramEngDoc class with the prototype: void CDiagramEngDoc::DisconnectTailPointFromBendPoint(CPoint* bend_pt).
- 2. Add a call to this function from within the DeleteConnectionBendPoint() function as shown in the if statement concerning bend point deletion in bold:

```cpp
int CDiagramEngDoc::DeleteConnectionBendPoint()
{
...
// Delete the item in the list
```
