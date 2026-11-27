
The CDiagramEngDoc::OnEditDeleteGroupedItems() function allows the user to delete more than one item at a time through the use of a previously activated CRectTracker rectangular rubber band-like object: if the items to be deleted lie in the interior of the rectangular region, then they are deleted. This differs from the Delete Item entry on the Context menu (IDR_CONTEXT_MENU), which first checks that the location of the mouse pointer is on a (single) item to be deleted, prior to its deletion.

Initially the user must activate tracking of multiple items by either pressing the "T" key, or the Track Multiple Items button (ID_INIT_TRACK_MULTI_ITEMS) on the Common Operations toolbar (IDR_TB_COMMON_OPS): this then sets the integer flag-like variable, "m_iKeyFlagTrack", via the OnInitTrackMultipleItems() function, indicating that a tracking rectangle will be drawn. Then, inside the CDiagramEngDoc::TrackMultipleItems() function, a CRectTracker "m_RectTracker" object is used to track a bounding rectangular rubber band, and after the rubber band is created, the integer member variable of the CDiagramEngDoc class, "m_iRubberBandCreated", is set to 1.

Upon selection of the Delete Grouped Items entry on the Context or Edit menus and subsequent entry into the CDiagramEngDoc::OnEditDeleteGroupedItems() function, a check is first made that a rubber band has been created: if so, then a group of items may be deleted simultaneously, if not, then no deletion action is taken. There are three _while_-loop conditional sections concerning blocks, connections, and connection bend points, and in each loop, a check is made to determine whether the item lies within, i.e., intersects, the bounding or grouping rectangular region.

Blocks are deleted by first deleting what is pointed to by the "it_blk" pointer, then erasing the element at offset "it_blk" in the block list. The "it_blk" pointer is then set to the value returned by the erase() function, i.e., the iterator of the next element in the list after the removed element [1]. This advances the "it_blk" iterator. If no block was erased, then the else section would be entered and the iterator would be explicitly incremented ("it_blk++"). A _while_ loop rather than a _for_ loop is required, since the size of the list is dynamic due to the ongoing deletion: a fixed size _for_ loop iteration would go beyond the size of the list, if items were deleted from the list during the loop.

Connection bend points are deleted in a similar manner: a check is first made that the bend point lies within the bounding rectangle; if so, any connection tail points that may be connected to the bend point are disconnected with a call to DisconnectTailPointFromBendPoint(). Then, since an "it_pt" iterator points to a CPoint (bend point) object, it can be erased from the connection's bend points list ("m_iBendBendPoints"). The return value of the erase() call, as described earlier, is an iterator to the next element, here a bend point, in the list after the one just removed.

Finally, a whole connection object may be removed by determining whether the head or the tail point of the connection lies within the bounding rectangle. If so, then any other (secondary) connection tail points that may be connected to the current (primary) connection's bend points, need to be disconnected through the call to DisconnectTailPointFromBendPoints(). Thereafter, the "it_con" pointer is dereferenced to delete the connection object and then the element at offset, "it_con", is erased from the list.

The paired figures (Figure 14.2) indicate various before-after grouped deletion operations: (a) a selection of bend points where a tail point from another connection is attached and (b) deletion of bend points including the attached connection, leaving the main connection, (c) a selection of a block and a connection with other connections attached and (d) deletion of only the block and the main connection with a disconnection of the attached connections, (e) selection of a block and a connection that emanates from a bend point and (f) deletion of the block and connection leaving the main connection including its bend point, and finally (g) selection of a whole group of objects and (h) their complete deletion in one action.

![](img/6111abe16905abce988c6281cdf49178_381_0.png)

![](img/6111abe16905abce988c6281cdf49178_381_1.png)

![](img/6111abe16905abce988c6281cdf49178_381_2.png)

![](img/6111abe16905abce988c6281cdf49178_381_3.png)

![](img/6111abe16905abce988c6281cdf49178_381_4.png)

![](img/6111abe16905abce988c6281cdf49178_381_5.png)

![](img/6111abe16905abce988c6281cdf49178_381_6.png)

![](img/6111abe16905abce988c6281cdf49178_381_7.png)

FIGURE 14.2 Paired before and after figures of selection and deletion operations, respectively: (a/b) deletion of bend points and an attached connection, (c/d) deletion of a block and a connection with a disconnection of tail points, (e/f) deletion of a block and connection emanating from a bend point, and (g/h) deletion of a group of objects.

## 14.4 SETTING OF ITEM PROPERTIES

The Context menu, activated by a right-mouse-button-down event, has a Set Properties entry that should be used to set the properties of the selected object, e.g., a block, by invoking a dialog window for user-defined parameter input. Table 14.6 indicates the current Context menu items and their properties.

Context menu-based functionality is to be added here for the Set Properties menu entry that is to invoke other item property-setting functions. Hence, invoke the ClassWizard and choose CDiagramEngDoc as the class and IDM_SET_ITEM_PROPERTIES as the object ID. Add an event-handler function for the COMMAND message, with name OnSetItemProperties() and edit it as follows.

```cpp
void CDiagramEngDoc::OnSetItemProperties()
{
// TODO: Add your command handler code here

// DiagramEng (start)
int item_clicked = 0;
// Set properties for blocks
item_clicked = DoubleLeftClickBlock(m_ptContextMenu);
// Set properties for connections and connection bend points
if(item_clicked == 0)
{
item_clicked = SetConnectionProperties(m_ptContextMenu);
}
// Set properties for the Numerical Solver
if(item_clicked == 0)
{
OnSimNumericalSolver();
}
} // DiagramEng (end)
```

The OnSetItemProperties() function first calls the DoubleLeftClickBlock() function passing in the point at which the Context menu was invoked, i.e., “m_ptContextMenu”, a CDiagramEngDoc member variable. If the point resides on a block, then the particular block dialog window is presented for parameter input and the “item_clicked” flag is set to 1. If the “item_clicked” flag is zero, then a further test is made to determine whether a connection head point or bend point was clicked via a call to SetConnectionProperties() (see explanation in the following text).

### TABLE 14.6 Context Menu Items, IDs, Captions, and Prompts

| Menu Item | ID | Caption | Prompt |
|---|---|---|---|
| Delete Item | IDM_DELETE_ITEM | &Delete Item | Delete selected item\nDelete selected item |
| Delete Grouped Items | ID_EDIT_DELETE_GROUPED_ITEMS | Delete &Grouped Items | Delete items enclosed by rectangle\nDelete Grouped Items |
| Insert Bend Point | IDM_INSERT_BEND_POINT | &Insert Bend Point | Insert bend point\nInsert bend point |
| Set Properties | IDM_SET_ITEM_PROPERTIES | &Set Properties | Set item properties\nSet item properties |

and if so, a simple message box appears (no dialog window parameter input has been built for connection objects as yet). Finally if no block or connection head or bend point was clicked, then the click point is deemed to have taken place on an empty part of the palette, and hence the numerical solver dialog window is presented via a call to OnSimNumericalSolver(), to allow user-defined parameter input.

Now add a new member function to the CDiagramEngDoc class, to be used to set the properties of Connection objects and their bend points, with the prototype, int CDiagramEngDoc::SetConnectionProperties(CPoint m_ptContextMenu), and edit the function as follows.

```cpp
int CDiagramEngDoc::SetConnectionProperties(CPoint point)
{
    int click_flag = 0; // (0) item not clicked, (1) item clicked
    double disc_r = 0.25*m_DeltaLength; // disc of radius r
    double dist; // dist bw click pt and connection head pt. or bend pt.
    CPoint bend_pt; // connection bend pt.
    CPoint head_pt; // connection head pt.
    list<CCConnection*>::iterator it_con; // connection iterator
    list<CCConnection*> con_list = GetSystemModel().GetConnectionList();
    list<CPoint>::iterator it_pt;
    // ITERATE THROUGH CONNECTION LIST
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
    {
        // CHECK IF CLICK ON CONNECTION HEAD POINT
        // Get head point of connection
        head_pt = (*it_con)->GetConnectionPointHead();
        // Determine Euclidean dist bw mouse point and head pt
        dist = sqrt(pow(head_pt.x - point.x,2) + pow(head_pt.y - point.y,2));
        // If the head pt is clicked
        if(dist < disc_r)
        {
            //AfxMessageBox("In CDiagramEngDoc::SetConnectionProperties() : connection", MB_OK, 0);
            click_flag = 1;
            break;
        }
        // CHECK IF CLICK ON CONNECTION BEND POINT
        // Get connection bend pts.
        list<CPoint>& bend_pts_list = (*it_con)->GetConnectionBendPointsList();
        // Iterate through all bend pts. for this connection
        for(it_pt = bend_pts_list.begin(); it_pt != bend_pts_list.end(); it_pt++)
        {
            bend_pt = *it_pt;
            // Determine Euclidean dist bw mouse point and connection bend pt.
            dist = sqrt(pow(bend_pt.x - point.x,2) + pow(bend_pt.y - point.y,2));
        }
}
```
