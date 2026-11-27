```
// Check to see if the left mouse btn. is down
if ((nFlags & MK_LBUTTON) == MK_LBUTTON)
{
    // Check to see if mouse is captured
    if(GetCapture() == this) // if what has been captured is the
    // obj. upon which the present fn is called.
    {
        // Get the device context
        CClientDC dc(this);

        // Reverse the pixel color from the original pt to the prev pt.
        // SetROP2() sets the current foreground mix mode.
        dc.SetROP2(R2_NOT); // R2_NOT => pixel is the inverse of
        // the screen color

        // Declare a CConnection obj in order to call
        DrawConnection()
        CConnection con_obj1(m_ptOrigin, m_ptPrevPos);
        con_obj1.DrawConnection(sdc);
        //dc.MoveTo(m_ptOrigin);
        //dc.LineTo(m_ptPrevPos);

        // Declare a CConnection obj in order to call DrawConnection()
        // Draw the current stretch of line (but don't save it until
        OnLButtonUp()).
        CConnection con_obj2(m_ptOrigin, point);
        con_obj2.DrawConnection(sdc);
        //dc.MoveTo(m_ptOrigin);
        //dc.LineTo(point);

        // Save the current pt (point) as the prev. pt (m_ptPrevPos)
        // of the CView class.
        m_ptPrevPos = point;
    }
}
// DiagramEng (end)
CView::OnMouseMove(nFlags, point);
}
```

The OnMouseMove() function declares two local objects of class CConnection, where the to-be-added DrawConnection() function is called on those objects. The first CConnection object, "con_obj1", is used to effectively erase the previous line drawn on a prior call to the OnMouseMove() function; otherwise, it would remain on the screen. This is performed by reversing the color, using SetROP2(R2_NOT) and overdrawing the old line defined by the points: "m_ptOrigin" and "m_ptPrevPos". The second CConnection object, "con_obj2", defining the present connection line, with the starting and ending points, "m_ptOrigin" and "point", respectively, is drawn as normal. With DrawConnection(). Finally, the current mouse cursor point, "point", is assigned to "m_ptPrevPos" to make a record of what will become the previous point, to be subsequently used when overdrawing the line on the next entry into the OnMouseMove() function.

# 5.2.6 Add an OnLButtonUp() Function

The left-button-up event signifies the end of the connection-drawing process, at which time the drawn connection should be added to the list of connections. Hence, invoke the ClassWizard and choose CDiagramEngView as the class, select WM_LBUTTONUP as the event message and add an