

```
for(it_con = m_lstConnection.begin(); it_con != m_lstConnection.end(); it_con++)
{
    if((*it_con) ->GetRefToPort() == port) // if m_pRefToPort =
    current port address
    {
    (*it_con) ->SetConnectionPointHead(port ->GetPortPosition());
    }
}
}
```

Add a public member function to the CSystemModel class, with the prototype, void CSystemModel::UpdateConnectionPointTail(CPort *port), and edit it as shown.

```
void CSystemModel::UpdateConnectionPointTail(CPort *port)
{
    list<CConnection*>::iterator it_con;
    // Iterate through the list of connections to check for connection
    // end pt. updating due to port associations
    for(it_con = m_lstConnection.begin(); it_con != m_lstConnection.end();
    it_con++)
    {
    if((*it_con) ->GetRefFromPort() == port) // if m_pRefFromPort =
    current port address
    {
    (*it_con) ->SetConnectionPointTail(port ->GetPortPosition());
    }
    }
}
```

### 6.3.3 UNSNAP CONNECTION END POINTS FROM A PORT

Blocks may be placed on a diagram, connections are constructed by a click-drag-release action on the palette, connection tail and head end points may be moved to the block output and input ports respectively, and then they are automatically snapped to their respective ports when within a disc of radius r from the eligible port. Then, when the blocks are moved, the connection end points remain affixed to their ports. However, when a connection end point is dragged away from its block port, it appears to be detached, but if the block to which it was previously connected is then moved, the detached connection end point suddenly snaps back to the port, regardless of its distance from the port concerned.

To prevent this reattachment of detached connection end points, the connection's pointer-to-CPort member variables, "m_pRefFromPort" and "m_pRefToPort", must be reassigned to nullity upon detachment, or equivalently when the connection end points are moved, regardless of how far they are moved away from the port. The logic here is that if a connection end point was attached to a port and hence has a non-null "m_pRefFromPort" or "m_pRefToPort", then any attempt to move the connection end point away from the port is regarded as an intention by the user to break the connection to the port.

Hence, in the TrackConnectionEndPoint() function, an else clause is added to both the "tail_pt" and "head_pt" parts of the code, wherein SetRefFromPort(NULL) and SetRefToPort(NULL) are called, respectively, as shown in bold in the following: otherwise, there are no further alterations (the ellipsis denotes omitted, yet unchanged code).

```
int CDiagramEngDoc::TrackConnectionEndPoint (CPoint point, CWnd *pWnd)
{
    int delta = (int) (0.25*m_dDeltaLength);      // integer increment
...
for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
{
    ...
    if(dist_to_tail <= disc_r)
    {
        ...
        // Check to snap connector to port
        if ((*it_con)->GetRefFromPort() == NULL)
        {
            from_port = SnapConnectionTailPointToPort(tail_pt);
            // tail_pt passed by ref. and may be updated.
            if (from_port == NULL)
            {
                (*it_con)->SetRefFromPort(from_port);
            }
        }
    else // If already a ref-from-port, then the intention on
        moving the end pt. is to break the assoc. with the port.
        {
            (*it_con)->SetRefFromPort(NULL);
        }
        (*it_con)->SetConnectionPointTail(tail_pt);
        ...
        break;
    }
    // If the head pt is clicked
    if(dist_to_head <= disc_r)
    {
        ...
        head_pt = m_RectTracker.m_rect.CenterPoint();
        // Check to snap connector to port
        if ((*it_con)->GetRefToPort() == NULL)
        {
            to_port = SnapConnectionHeadPointToPort(head_pt);
            // head_pt passed by ref. and may be updated.
            if (to_port == NULL)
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
        ...
        break;
    }
}// end for

// Return flag indicating if an item was tracked: 0 => not tracked,
// 1 => tracked.
return tracker_flag;
}
```

## 6.4 INSERTING AND MOVING CONNECTION-BASED BEND POINTS

A bend point is a point on a connection line where the angle of the line may change and is used to facilitate the drawing of orderly diagrams, in particular, those with feedback loops. It is placed manually on an existing connection by right-clicking the mouse to invoke the Context menu and selecting Insert Bend Point. If the mouse cursor is located close enough to the line, then a bend point will be placed at the point specified. The general steps to implement the bend point insertion functionality are as follows, where specific details are provided in the following sections.

- 1. Augment the Context menu with an Insert Bend Point operation
- 2. Drawing a connection with head, tail, and bend points
- 3. Moving a connection-based bend point

### 6.4.1 AUGMENT THE CONTEXT MENU WITH AN INSERT BEND POINT OPERATION

Navigate to the Menu Designer and select the menu with ID: IDR_CONTEXT_MENU. Drag the blank entry at the bottom of the Context menu list, i.e., the entry below Set Properties, and place this in between Delete Item and Set Properties. Add the menu entry listed in Table 6.1, with the ID, IDM_INSERT_BEND_POINT, named Insert Bend Point.

To attach functionality to the event message for the new entry, invoke the ClassWizard: if the dialog box shown in Figure 6.1 appears, just click cancel and ignore this message for now. Select the class name to be CDiagramEngDoc and choose the object ID: IDM_INSERT_BEND_POINT. Add a function to the Command message, naming it OnInsertBendPoint() and edit the code as shown.

```
void CDiagramEngDoc::OnInsertBendPoint()
{
    // TODO: Add your command handler code here
    // DiagramEng (start)
    double delta_x;
    double delta_y;
    double eps = 1.0*m_DeltaWidth;
    double gradient;
    double y_val;
    CPoint current_pt;
    CPoint head_pt;
    CPoint point = m_ptContextMenu;
    CPoint prev_pt;
}
```

TABLE 6.1 Context Menu Entries, IDs, Captions, and Prompts (Status Bar and Tooltips)

| ID | Caption | Prompt |
|---|---|---|
| IDM_DELETE_ITEM | &Delete Item | Delete selected item\nDelete selected item |
| IDM_INSERT_BEND_POINT | &Insert Bend Point | Insert bend point\nInsert bend point |
| IDM_SET_ITEM_PROPERTIES | &Set Properties | Set item properties\nSet item properties |

![](img/6111abe16905abce988c6281cdf49178_191_0.png)

FIGURE 6.1 Adding a Class dialog window as a result of an attempt to attach an event-handler function to a Context menu entry.

```
CPoint tail_pt;
list<CConnection*>& conn_list = GetSystemModel().GetConnectionList();
list<CConnection*>::iterator it_con;
list<CPoint> local_pts_list;
list<CPoint>::iterator it_loc;
list<CPoint>::iterator it_pt;
list<CPoint>::iterator temp_it;
CString sMsg; // string to be displayed
UINT nType = MB_OK; // style of msg. box
UINT nIDHelp = 0; // help context ID for the msg.

// Iterate through all connections
for(it_con = conn_list.begin(); it_con != conn_list.end(); it_con++)
{
    // Get the bend points list
    list<CPoint>& bend_points_list = (*it_con)->GetConnectionBendPointsList();
    local_pts_list = bend_points_list;

    // Augment the bend points list with the Connection's tail_pt and head pt.
    head_pt = (*it_con)->GetConnectionPointHead();
    tail_pt = (*it_con)->GetConnectionPointTail();
    local_pts_list.push_front(tail_pt);
    local_pts_list.push_back(head_pt);

    //sMsg.Format("\n CDiagramEngDoc::OnInsertBendPoint(),
    // local_pts_list.size() = %d\n", local_pts_list.size());
    //AfxMessageBox(sMsg, nType, nIDHelp);

    // Iterate through points making up this connection after the tail pt.
    prev_pt = tail_pt;
    temp_it = local_pts_list.begin();
    temp_it++;

    for(it_pt = temp_it; it_pt != local_pts_list.end(); it_pt++)
    {
        current_pt = *it_pt;

        // Consider a vertical connection line segment
        if(current_pt.x == prev_pt.x)
        {
            // Check to see if mouse point is on the vertical
            // connection line segment in the x domain
```

