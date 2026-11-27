```
```cpp
// Iterate through all connections
for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
{
    // Get the bend points list
    list<CPoint> &bend_points_list = (*it_con)-
        >GetConnectionBendPointsList();
    local_pts_list = bend_points_list;

    // Augment the bend points list with the Connection's tail_pt
    // and head_pt.
    head_pt = (*it_con)->GetConnectionPointHead();
    tail_pt = (*it_con)->GetConnectionPointTail();
    local_pts_list.push_front(tail_pt);
    local_pts_list.push_back(head_pt);

    //sMsg.Format("\n CDiagramEngDoc::DeleteConnection(),
    // local_pts_list.size() = %d\n", local_pts_list.size());
    //AfxMessageBox(sMsg, nType, nIDHelp);

    // Iterate through points making up this connection after the
    // tail pt.
    prev_pt = tail_pt;
    temp_it = local_pts_list.begin();
    temp_it++;

    // -- Delete connection object based on clicking the midpoint of
    // a line segment
    /*for(it_pt = temp_it; it_pt != local_pts_list.end(); it_pt++)
    {
        current_pt = *it_pt;

        // Calculate the midpoint of the line segment bounded by
        // connection line pts.
        midpoint.x = (current_pt.x + prev_pt.x)/2;
        midpoint.y = (current_pt.y + prev_pt.y)/2;

        // Calculate dist of mouse cursor pt. from midpoint
        dist = sqrt(pow((midpoint.x - point.x),2) +
        pow((midpoint.y - point.y),2));

        // If mouse cursor is in the ngbd of the midpoint
        if(dist << disc_r)
        {
            // Record which connection to erase
            delete_con = 1;
            it_er = it_con;
            break;
        }

        // Update the previous pt.
        prev_pt = *it_pt;
    }} end for it_pt
    */

    // -- Only connection object based on clicking on the head
    // point only.
    // Calculate dist of mouse cursor pt. from head point
    dist = sqrt(pow((head_pt.x - point.x),2) +
    pow((head_pt.y - point.y),2));
```
```