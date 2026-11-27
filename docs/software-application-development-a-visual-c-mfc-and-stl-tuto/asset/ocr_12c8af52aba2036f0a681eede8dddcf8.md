# 28.4 DEVICE POINT TO LOGICAL POINT COORDINATE CONVERSIONS

Now that the CScrollView-based view structure is in place, the conversion from device points to logical points (DPtoLP()) and from logical points to device points (LPtoDP()) needs to be made where necessary in the functions that process user interaction. The functions that need to be altered are (in alphabetical order) the CDiagramEngView functions, OnContextMenu(), OnLButtonDblClk(), OnLButtonDown(), OnLButtonUp(), and OnMouseMove(), and the CDiagramEngDoc functions, TrackBlock(), TrackConnectionBendPoint(), and TrackConnectionEndPoint(). Later, changes will be made to the TrackMultipleItems() and DetermineTrackerDeltaPosition() functions of the CDiagramEngDoc class, where the CRecTracker ("m_RecTracker") object is used in the DPtoLP() conversion.

# 28.4.1 AMENDING THE CDiagramEngView-Based FUNCTIONS

The CDiagramEngView functions that need to be altered are OnContextMenu(), OnLButtonDblClk(), OnLButtonDown(), OnLButtonUp(), and OnMouseMove(). All require similar changes, i.e., the creation of a device context of type CClientDC, the preparation of the device context by calling OnPrepareDC(), and finally the conversion from device units to logical units, using DPtoLP().

# 28.4.1.1 CDiagramEngView::OnContextMenu()

The changes that need to be made to the OnContextMenu() function are shown in bold in the following. A device context, "dc", of type CClientDC is required in order to call the DPtoLP() conversion function to convert the CPoint, "ptClient", variable from device coordinates to logical coordinates. The conversion is required, as illustrated in Section 28.2, since if the user scrolls the view, then the appropriate logical coordinate (xL, yL) needs to be obtained using the device coordinate (xD, yD) and the amount scrolled in the horizontal (Δx) and vertical (Δy) directions, i.e., (xL, yL) = (xD + Δx, yD + Δy), where, here, the ith point is that at which the right-mouse-button-down event invokes the Context menu.

```
void CDiagramEngView::OnContextMenu(CWnd* pWnd, CPoint point)
{
    // TODO: Add your message handler code here

    // DiagramEng (start)
    CPoint ptClient; // used to store the converted screen pt coords
    to the client coord sys.
    CString sMsg; // main msg string
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0; // help context ID for the msg.

    // Print msg.
    //sMsg.Format("\n CDiagramEngView::OnContextMenu(), point (x,y) =
    //( %d, %d )\n", point.x, point.y);
    //AfxMessageBox(sMsg, nType, nIDHelp);

    // Declare a local menu obj.
    CMenu menu;

    // Load the context menu
    menu.LoadMenu(IDR_CONTEXTMENU);

    // Get the first sub-menu (the actual context menu has a 'space' to
    // diff. it from std. menus).
    CMenu *pContextMenu = menu.GetSubMenu(0);
}
```