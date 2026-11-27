and if so, a simple message box appears (no dialog window parameter input has been built for connection objects as yet). Finally if no block or connection head or bend point was clicked, then the click point is deemed to have taken place on an empty part of the palette, and hence the numerical solver dialog window is presented via a call to OnSinNumericalSolver(), to allow user-defined parameter input.

Now add a new member function to the CDiagramEngDoc class, to be used to set the properties of Connection objects and their bend points, with the prototype, int CDiagramEngDoc::SetConnectionProperties(CPoint m_ptContextMenu), and edit the function as follows.

```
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
        if(dist << disc_r)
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
```
```