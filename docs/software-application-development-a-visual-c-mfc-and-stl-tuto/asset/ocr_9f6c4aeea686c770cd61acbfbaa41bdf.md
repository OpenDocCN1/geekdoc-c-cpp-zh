```
if(abs(point.x - prev_pt.x) <= eps)
{
    // Check to see if mouse point is on the vertical
    // connection line segment in the y domain
    if ((point.y >= min(prev_pt.y, current_pt.y)) &&
        (point.y <= max(prev_pt.y, current_pt.y)))
    {
        // Create a bend pt.
        it_loc = it_pt;
        local_pts_list.insert(it_loc, point);
        // Placed bend pt on line segment so quit
        // searching line segments in bw connection pts
        break;
    }
}
else // Consider a non-vertical connection, line segment equ.
    of line: y - y0 = ((y1-y0)/(x1-x0))*(x - x0);
{
    // Check to see if mouse point is on the connection line
    // segment in the x domain
    if ((point.x >= min(prev_pt.x, current_pt.x)) &&
        (point.x <= max(prev_pt.x, current_pt.x)))
    {
        delta_x = (double)(current_pt.x - prev_pt.x);
        delta_y = (double)(current_pt.y - prev_pt.y);
        gradient = delta_y/delta_x;
        y_val = gradient*(point.x - prev_pt.x) + prev_pt.y;
        // Check to see if mouse point is on the connection
        // line segment in the y domain
        if ((point.y >= min(prev_pt.y, current_pt.y)) &&
            (point.y <= max(prev_pt.y, current_pt.y)))
        {
            // Check to see if mouse point is close enough to
            // the line in the y domain
            if(abs(point.y - y_val) <= eps)
            {
                // Create a bend pt.
                it_loc = it_pt;
                local_pts_list.insert(it_loc, point);
                // Placed bend pt on line segment so quit
                // searching line segments in bw connection pts
                break;
            }
        }
    }
}
// Update the previous pt.
prev_pt = *it_pt;
}// end for it_pt
// Update the bend points list
local_pts_list.pop_front(); // take off the tail_pt
```