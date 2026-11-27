![](bbox=[0.303, 0.086, 0.696, 0.236])

FIGURE 6.1 Adding a Class dialog window as a result of an attempt to attach an event-handler function to a Context menu entry.

```
CPoint tail_pt;
list<CCConnection*>& conn_list = GetSystemModel().GetConnectionList();
list<CCConnection*>::iterator it_con;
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