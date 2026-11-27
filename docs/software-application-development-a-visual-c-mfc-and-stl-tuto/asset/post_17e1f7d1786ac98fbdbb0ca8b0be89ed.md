
## 6 Moving Blocks and Connections

### 6.1 INTRODUCTION

At present, both blocks and simple connections may be drawn on the palette but they cannot be interactively moved by the user or connected together to form a system model. Here, an object of the CRectTracker class is instantiated and used to move a diagram item [1]. The topics presented include the moving of blocks and connection-based head, tail, and bend points, the snapping and unsnapping of connection end points to and from block ports, inserting and deleting connection-based bend points, and the deletion of whole connection objects.

### 6.2 MOVING BLOCKS

The movement of blocks and connections involves the creation of a CRectTracker object that may be used, through its member methods, to reposition a diagram entity, interactively selected using the mouse, on the palette.

### 6.2.1 CRectTracker Class

The CRectTracker class is provided by the Microsoft Visual C++ 6.0, Microsoft® Visual Studio™ 6.0 Development System (integrated development environment [IDE])[2] and may be used to display, move, and resize a GUI item [1]. More specifically, the CRectTracker class provides a user interface between rectangular items in an application and the user by providing a variety of display styles [1].

Introduce a CRectTracker object to the DiagramEng project by adding a private member variable to the CDiagramEngDoc class, of type, CRectTracker, named "m_RectTracker". Include the header file, "afxext.h", i.e., #include "afxext.h", at the top of the "DiagramEngDoc.cpp" source file, since it declares the CRectTracker class members and methods.

Add a public constant accessor function to the CDiagramEngDoc class, with the prototype, CRectTracker CDiagramEngDoc::GetRectTracker(void) const, to return the "m_RectTracker" object, and edit the function as follows:

```cpp
CRectTracker CDiagramEngDoc::GetRectTracker() const
{
// Return the CRectTracker member var.
return m_RectTracker;
}
```

### 6.2.2 Augmenting the OnLButtonDown() Function

The CDiagramEngView::OnLButtonDown() function currently captures the mouse and initializes two CPoint member variables with the mouse cursor, CPoint "point", argument, as indicated as follows.

```cpp
// DiagramEng (start)
// Capture the mouse so no other apps. can get it.
SetCapture();
// Save the pt that the cursor is at, upon left-btn-down,
// i.e. init member var with incoming CPoint var.
m_ptPrevPos = point; // Init the prev. pt, to be used in
// OnMouseMove(), to the current point
m_ptOrigin = point; // Init the origin of the ensuing line,
// to be drawn in OnMouseMove(), to be the starting pt.
// DiagramEng (end)
CView::OnLButtonDown(nFlags, point);
}
```

New functionality needs to be added to this function to differentiate between two actions triggered by a left-mouse-button click event: (1) the tracking or moving of a block or connection object (see TrackItem()) or (2) the construction of a connection object. Hence, modify the CDiagramEngView::OnLButtonDown() function as shown in bold in the following, such that upon a left-mouse-button down event, either a CRectTracker object is used (within TrackItem()), or a connection constructed, depending on the returned value of the tracker flag, "tracker_flag".

```cpp
void CDiagramEngView::OnLButtonDown(UINT nFlags, CPoint point)
{
// TODO: Add your message handler code here and/or call default

// DiagramEng (start)
int tracker_flag;
// 0 => no tracker and hence a connector,
1 => tracker and hence no connector
//AfxMessageBox("\n CDiagramEngView::OnLButtonDown()\n", MB_OK, 0);

// Assume an item is being tracked: if so tracker_flag = 1, if not:
tracker_flag = GetDocument()->TrackItem(point, this); // this is a
ptr-to-CWnd, i.e. CWnd *pWnd.

// If nothing was tracked, i.e. tracker_flag = 0, then record points
// to draw and construct a connector.
if(tracker_flag == 0)
{
    // Capture the mouse so no other apps. can get it.
    SetCapture();

    // Save the pt that the cursor is at, upon left-btn-down,
    // i.e. init member var with incoming CPoint var.
    m_ptPrevPos = point; // Init the prev. pt, to be used in
    // OnMouseMove(), to the current point
    m_ptOrigin = point; // Init the origin of the ensuing line,
    // to be drawn in OnMouseMove(), to be the starting pt.
}

// DiagramEng (end)
CView::OnLButtonDown(nFlags, point);
}
```

### 6.2.3 MOVING A BLOCK

The developer will have noticed the call to TrackItem() in the OnLButtonDown() function mentioned earlier that is used to move a diagram entity on the palette. Hence, add a new public member function to the CDiagramEngDoc class with the prototype. int CDiagramEngDoc::TrackItem(CPoint point, CWnd *pWnd), and edit the function as shown in the following.

```cpp
int CDiagramEngDoc::TrackItem(CPoint point, CWnd *pWnd)
{
    int tracker_flag = 0;
    tracker_flag = TrackBlock(point, pWnd);
    // Return flag indicating if an item was tracked: 0 => not tracked,
    // 1 => tracked.
    return tracker_flag;
}
```

The TrackItem() function is the main function that processes various item tracking calls, e.g. the tracking of blocks and connection-based head, tail, and bend points (to be added later). The flag-like variable, "tracker_flag", indicates whether an item was tracked (1) or not (0).

In the OnLButtonDown() function shown earlier, TrackItem(position, this) is called passing in the CPoint argument, "point", which is the current mouse cursor position, and the "this" pointer, pointing to the object upon which the function is called, i.e., a pointer-to-CWnd. These variables are then used in the various item tracking actions.

Now, add a public member function to the CDiagramEngDoc class with prototype. int CDiagramEngDoc::TrackBlock(CPoint point, CWnd *pWnd), passing in the CPoint and pointer-to-CWnd arguments, and edit it as shown in the following.

```cpp
int CDiagramEngDoc::TrackBlock(CPoint point, CWnd *pWnd)
{
    int delta; // integer increment
    int tracker_flag = 0;
    double blk_width;
    double dist;
    CPoint bottom_right;
    CPoint top_left;
    CPoint blk_posn;
    list<CBlk*>::iterator it_blk;
    list<CBlk*>* blk_list = GetSystemModel()->GetBlockList();
    // Iterate through block list
    for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
    {
        blk_posn = (*it_blk)->GetBlockPosition();
        blk_width = (*it_blk)->GetShape()->GetBlockWidth();
        dist = sqrt(pow(blk_posn.x - point.x,2) +
        pow(blk_posn.y - point.y,2));
        // If the block is clicked
        if(dist < 0.5*blk_width*0.5)
        {
            delta = (int)(blk_width*0.5);
            top_left.x = blk_posn.x - delta;
            top_left.y = blk_posn.y - delta;
            bottom_right.x = blk_posn.x + delta;
            bottom_right.y = blk_posn.y + delta;
        }
    }
}
```

```cpp
// Set the rect tracker's position
m_RectTracker.m_rect.SetRect (top_left.x, top_left.y,
bottom_right.x, bottom_right.y);

// Track the mouse's position till left mouse button up
tracker_flag = m_RectTracker.Track (pWnd, point, TRUE);
// 0 => item not tracked, 1 => item was tracked

// Get the new tracker position and update the new block
position with the tracker position
blk_posn = m_RectTracker.m_rect.CenterPoint ();
(*it_blk) ->SetBlockPosition (blk_posn);

// Set flags
SetModifiedFlag (TRUE); // set the doc. as having been
modified to prompt user to save
UpdateAllViews (NULL); // indicate that sys. should redraw.
break;
}

// Return flag indicating if an item was tracked: 0 => not tracked,
// 1 => tracked.
return tracker_flag;
}
```

The TrackBlock() function iterates through the list of blocks and determines whether a block is selected by the user through a left-button-down event. If the point at which the click occurred is sufficiently close to the block, then the CRectTracker object, "m_RectTracker" is set up, using SetRect() and then tracked using Track(), whereupon release of the left mouse button, the movement action is terminated and the block position updated using SetBlockPosition(). If the left-button-down event is not sufficiently close to a block, then the action is deemed to have taken place over white space on the palette and the drawing of a connection object intended.

### 6.2.4 SET BLOCK POSITION

The developer will have noticed in the TrackItem() function provided earlier, the call to SetBlockPosition() to update the block's position with the center point of the tracking rectangle. Hence, add a public member function to the CBlock class with the prototype, void CBlock::SetBlockPosition(CPoint blk_posn), and edit the function as follows:

```cpp
void CBlock::SetBlockPosition(CPoint blk_posn)
{
vector<CPort*>::iterator it_port; // vector iterator.

// Set the member var. to the incoming value.
m_ptBlockPosition = blk_posn;

// Calculate the position of the ports associated with this block since
its position has moved by iterating through the vector of I/o ports.
// Iterate through vec of input ports
for (it_port = m_vecInputPorts.begin(); it_port != m_vecInputPorts.end();
it_port++)
{
(*it_port) ->CalculatePortPosition();
}
}
```
