```
// Iterate through vec of output ports
for(it_port = m_vecOutputPorts.begin(); it_port != m_vecOutputPorts.end();
    it_port++)
{
    (*it_port)->CalculatePortPosition();
}
}
```

Initially, the CPoint member variable, "m_ptBlockPosition", is updated with the incoming argument, and then the vectors of input and output ports are iterated over and the port positions recalculated due to the change in the position of the block on which they reside.

# 6.3 MOVING CONNECTION END POINTS

Blocks can be conveniently moved using a CRectTracker object as shown in the TrackBlock() function provided earlier: now connection-based end points, i.e., the head and tail points, are to be moved in a similar manner. In addition, the head and tail points are to be snapped and unsnapped, to and from, block input and output ports, respectively.

# 6.3.1 MOVE A CONNECTION END POINT

Augment the TrackItem() function as shown in bold in the following with a call to TrackConnectionEndPoint() to initiate the tracing of a connection-based end point.

```
int CDiagramEngDoc::TrackItem(CPoint point, CWnd *pWnd)
{
    int tracker_flag = 0;

    tracker_flag = TrackBlock(point, pWnd);
    if(tracker_flag == 0)
    {
        return tracker_flag;
    }

    tracker_flag = TrackConnectionEndPoint(point, pWnd);
    if(tracker_flag == 0)
    {
        return tracker_flag;
    }

    // Return flag indicating if an item was tracked: 0 => not tracked,
    // 1 => tracked.
    return tracker_flag;
}
```

Now add a public member function to the CDiagramEngDoc class, with the prototype, int CDiagramEngDoc::TrackConnectionEndPoint(CPoint point, CWnd *pWnd), and edit the function as shown.

```
int CDiagramEngDoc::TrackConnectionEndPoint(CPoint point, CWnd *pWnd)
{
    int delta = (int)(0.25*m_dDeltaLength); // integer increment
    int tracker_flag = 0;
    double disc_r = 0.1*m_dDeltaLength;
    double dist_to_tail;
```