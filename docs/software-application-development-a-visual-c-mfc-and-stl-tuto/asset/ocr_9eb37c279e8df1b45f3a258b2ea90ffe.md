```
```cpp
// DiagramEng (end)
//CView::OnButtonDown(nFlags, point);
CScrollView::OnButtonDown(nFlags, point); // DiagramEng: CView
changed to CScrollView
}
```
```

# 28.4.1.4 CDiagramEngView::OnLButtonUp()

The OnLButtonUp() function is invoked upon releasing the left mouse button, whereupon the CPoint, "point", object is used to define the end point of a connection object if no mouse entity tracking is being performed (cf. OnLButtonDown()). The CScrollView-related changes are shown in bold in the following, where the three familiar steps are taken, i.e., the device context is constructed, and its attributes are defined and then used to convert the "point" object from device to logical units.

```
```cpp
void CDiagramEngView::OnLButtonUp(UINT nFlags, CPoint point)
{
 // TODO: Add your message handler code here and/or call default
 // DiagramEng (start)
 int valid = 0; // validity of connection object (length)
 // CScrollView-related change
 CClientDC dc(this); // create a device context using the
 pointer->CWnd "this"
 OnPrepareDC(&dc); // prepare the device context
 dc.DPtoLP(&point); // use the dc to convert point from device
 // to logical units
 // Check to see if mouse has been captured
 if(GetCapture() == this) // if what has been captured is the obj.
 {
 that the "this" ptr. is pointing to.
 // Add the connection to the connection list
 valid = GetDocument()->GetSystemModel().AddConnection(m_ptOrigin,
 point);
 if(valid)
 {
 // Attempt snapping of connection end points to ports or bend
 points
 GetDocument()->SnapConnectionEndPointsAfterInitialConstruct
 ion();
 }
 // Make the document redraw itself using either Invalidate(TRUE)
 or UpdateAllViews(NULL)
 //Invalidate(TRUE);
 GetDocument()->UpdateAllViews(NULL);
 // Release the capture so other apps. can have access to the
 mouse.
 ReleaseCapture();
 }
 // DiagramEng (end)
 //CView::OnButtonUp(nFlags, point); // DiagramEng: CView
 CScrollView::OnButtonUp(nFlags, point); // DiagramEng: CView
 changed to CScrollView
}
```
```