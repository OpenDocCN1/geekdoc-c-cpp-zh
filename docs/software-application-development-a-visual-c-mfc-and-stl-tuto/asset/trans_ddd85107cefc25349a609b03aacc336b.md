
CPoint blk_posn;
list<CBlock*>::iterator it_blk;
list<CBlock*> blk_list = GetSystemModel().GetBlockList();

// CScrollView-related change
CPoint ptLogical = point; // local point to record the point in logical units
CClientDC dc(pWnd); // create a device context using the pointer-to-CWnd pWnd
(CScrollView*)pWnd)->OnPrepareDC(&dc); // prepare the device context casting pWnd to ptr-to-CScrollView
dc.DPtoLP(&ptLogical); // use the dc to convert ptLogical from device to logical units

// Iterate through block list
for( it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++ )
{
    blk_posn = ( *it_blk )->GetBlockPosition();
    blk_width = ( *it_blk )->GetBlockShape().GetBlockWidth();
    // dist = sqrt( pow(blk_posn.x - point.x,2) + pow(blk_posn.y - point.y,2) );
    dist = sqrt( pow(blk_posn.x - ptLogical.x,2) + pow(blk_posn.y - ptLogical.y,2) );
    // CScrollView-related change using ptLogical

    // If the block is clicked
    if( dist < 0.5*blk_width*0.5 )
    {
        delta = (int)( blk_width*0.5 );
        top_left.x = blk_posn.x - delta;
        top_left.y = blk_posn.y - delta;
        bottom_right.x = blk_posn.x + delta;
        bottom_right.y = blk_posn.y + delta;

    // CScrollView-related change
    dc.LPtoDP( &top_left ); // convert logical pt based on logical position to device pt
    dc.LPtoDP( &bottom_right ); // convert logical pt based on logical position to device pt

    // Set the rect tracker's position
    m_RectTracker.m_rect.SetRect( top_left.x, top_left.y, bottom_right.x, bottom_right.y );

    // Track the mouse's position till left mouse button up
    tracker_flag = m_RectTracker.Track( pWnd, point, TRUE );
    // 0 => item not tracked, 1 => item was tracked

    // Get the new tracker position and update the new block position with the tracker position
    blk_posn = m_RectTracker.m_rect.CenterPoint();

    dc.DPtoLP( &blk_posn ); // CScrollView-related change: convert device units to logical units

    ( *it_blk )->SetBlockPosition( blk_posn );

    // Set flags
    SetModifiedFlag( TRUE ); // set the doc. as having been modified to prompt user to save
    UpdateAllViews(NULL); // indicate that sys. should redraw.
        break;
    }
}
// Return flag indicating if an item was tracked: 0 => not tracked, 1 => tracked.
return tracker_flag;
}

## 28.4.2.2 CDiagramEngDoc::TrackConnectionBendPoint()

对 TrackConnectionBendPoint() 函数所做的更改（在以下内容中以粗体显示）与之前对 TrackBlock() 函数所做的更改非常相似，即：(1) 初始化一个局部 CPoint 对象以记录逻辑点，(2) 构建设备上下文，(3) 设置设备上下文的属性，(4) 将设备单位中的光标点转换为逻辑单位 (DPtoLP())，(5) 确定逻辑点 ("ptLogical") 与连接折点 ("bend_pt") 之间的欧几里得距离，(6) 将使用逻辑折点位置确定的 "m_RectTracker" 边界坐标 ("top_left" 和 "bottom_right") 从逻辑单位转换为设备单位，最后，(7) 在移动折点后，将折点位置 (CenterPoint()) 从设备单位转换回基于文档的逻辑单位。

```
int CDiagramEngDoc::TrackConnectionBendPoint(CPoint point, CWnd *pWnd)
{
    int delta = (int) (0.25*m_dDeltaLength); // integer increment
    int tracker_flag = 0;
    double disc_r = 0.1*m_dDeltaLength;
    double dist;
    CPoint bend_pt;
    CPoint bottom_right;
    CPoint top_left;
    list<CConnection*>::iterator it_con;
    list<CConnection*> con_list = GetSystemModel().GetConnectionList();
    list<CPoint>::iterator it_pt;

    // CScrollView-related change
    CPoint ptLogical = point; // local point to record the point in logical units
    CClientDC dc(pWnd); // create a device context using the pointer-to-CWnd pWnd.
    (CScrollView*)pWnd)->OnPrepareDC(&dc); // prepare the device context casting pWnd to ptr-to-CScrollView
    dc.DPtoLP(&ptLogical); // use the dc to convert ptLogical from device to logical units

    // Iterate through connection list
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
    {
        // Get connection bend pts.
        list<CPoint> &bend_pts_list = (*it_con)->GetConnectionBendPointsList();

        // Iterate through all bend pts. for this connection
        for(it_pt = bend_pts_list.begin(); it_pt != bend_pts_list.end(); it_pt++)
        {
            bend_pt = *it_pt;

// Determine Euclidean dist bw mouse point and connection bend pt.
// dist = sqrt(pow(bend_pt.x - point.x,2) + pow(bend_pt.y - point.y,2));
dist = sqrt(pow(bend_pt.x - ptLogical.x,2) + pow(bend_pt.y - ptLogical.y,2));
// CScrollView-related change using ptLogical
// If the bend pt is clicked
if(dist <= disc_r)
{
    // Assign rectangle setting values
    top_left.x = bend_pt.x - delta;
    top_left.y = bend_pt.y - delta;
    bottom_right.x = bend_pt.x + delta;
    bottom_right.y = bend_pt.y + delta;
    // CScrollView-related change
    dc.LPtoDP(&top_left); // convert logical pt based on logical block position to device pt
    dc.LPtoDP(&bottom_right); // convert logical pt based on logical block position to device pt
    // Set the rect tracker's position
    m_RectTracker.m_rect.SetRect(top_left.x, top_left.y, bottom_right.x, bottom_right.y);
    // Track the mouse's position till left mouse button up
    tracker_flag = m_RectTracker.Track(pWnd, point, TRUE);
    // 0 => item not tracked, 1 => item was tracked
    // Get the new tracker position and update the connection bend pt position with the tracker position
    *it_pt = m_RectTracker.m_rect.CenterPoint();
    dc.DPtoLP(&(*it_pt)); // CScrollView-related change: convert device units to logical units
    // Update any connection's tail point if it was connected to this bend point
    m_SysModel.UpdateConnectionPointTailToBendPoint((*it_pt));
    // Set flags
    SetModifiedFlag(TRUE); // set the doc. as having been modified to prompt user to save
    UpdateAllViews(NULL); // indicate that sys. should redraw.
    break;
} // end if dist
} // end for it_pt
} // end for it_con
return tracker_flag;
}
```

## 28.4.2.3 CDiagramEngDoc::TrackConnectionEndPoint()

对 TrackConnectionEndPoint() 函数所做的更改与对 TrackConnectionBendPoint() 函数所做的更改基本相同，只不过需要同时考虑头部和尾部点；之前所做的七项更改在适当位置实现，如以下内容中以粗体所示。

```
int CDiagramEngDoc::TrackConnectionEndPoint (CPoint point, CWnd *pWnd)
{
 int delta = (int) (0.25*m_dDeltaLength); // integer increment
 int tracker_flag = 0;
 double disc_r = 0.1*m_dDeltaLength;
 double dist_to_tail;
 double dist_to_head;
 CPoint bottom_right;
 CPoint *from_point = NULL;
 CPoint head_pt;
 CPoint tail_pt;
 CPoint top_left;
 CPort *from_port = NULL;
 CPort *to_port = NULL;
 list<CConnection*>::iterator it_con;
 list<CConnection*>* con_list = GetSystemModel()->GetConnectionList();

 // CScrollView-related change
 CPoint ptLogical = point; // local point to record the point in logical units
 CClientDC dc(pWnd); // create a device context using the pointer-to-CWnd pWnd.
 (CScrollView*)pWnd)->OnPrepareDC(&dc); // prepare the device context casting pWnd to ptr-to-CScrollView
 dc.DPtoLP(&ptLogical); // use the dc to convert ptLogical from device to logical units

 // Iterate through connection list
 for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
 {
 // Get tail and head points of connection
 tail_pt = (*it_con)->GetConnectionPointTail();
 head_pt = (*it_con)->GetConnectionPointHead();

 // Determine Euclidean dist bw point and tail and head pts
 // dist_to_tail = sqrt(pow(tail_pt.x - point.x,2) + pow(tail_pt.y - point.y,2));
 // dist_to_head = sqrt(pow(head_pt.x - point.x,2) + pow(head_pt.y - point.y,2));

 // CScrollView-related change
 dist_to_tail = sqrt(pow(tail_pt.x - ptLogical.x,2) + pow(tail_pt.y - ptLogical.y,2));
 dist_to_head = sqrt(pow(head_pt.x - ptLogical.x,2) + pow(head_pt.y - ptLogical.y,2));

 // If the tail pt is clicked
 if(dist_to_tail <= disc_r)
 {
 top_left.x = tail_pt.x - delta;
 top_left.y = tail_pt.y - delta;
 bottom_right.x = tail_pt.x + delta;
 bottom_right.y = tail_pt.y + delta;

