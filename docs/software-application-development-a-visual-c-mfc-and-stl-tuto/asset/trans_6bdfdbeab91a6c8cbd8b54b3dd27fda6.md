

    // Set flags.
    m_iRubberBandCreated = 1;          // rubber band state is active
    m_iSelectAll = 1;          // select all state is active
    }
    // DiagramEng (end)
    }

开发者会注意到，通常要构造类型为 CClientDC() 的设备上下文对象，需要一个指向 CWnd 的指针。但是，由于 OnEditSelectAll() 是 CDiagramEngDoc 的成员方法，"this" 指针（例如）不能像在 CDiagramEngView 成员函数中那样用于设置设备上下文。因此，获得一个指向 CView 的指针，并且因为 CView 派生自 CWnd，因此是一种 CWnd，可以用来构造设备上下文。然后在使用 OnPrepareDC() 准备设备类型时，指向 CView 的指针需要被强制转换为指向 CScrollView 的指针，因为 CDiagramEngView 现在派生自 CScrollView（参见第 28 章）。

## 29.2.3 向 CSYSTEMMODEL 类添加获取图表坐标最小值的函数

开发者会注意到，已经调用了在第 27 章中介绍的 CSystemModel 函数 DetermineDiagramCoordinateExtrema()，用于确定调色板上图表实体的 CPoint 坐标极值。现在将引入一个类似函数来确定 CPoint 坐标最小值。因此，向 CSystemModel 类添加一个带有以下原型的公共成员函数：CPoint CSystemModel::DetermineDiagramCoordinateMinima(void)，并按所示进行编辑。

```
CPoint CSystemModel::DetermineDiagramCoordinateMinima()
{
    int pt_rad = 5;    // radius of a bend point
    (assume fixed and small)
    int int_max = 2147483647;    // INT_MAX = 2147483647.
    double blk_height;    // block width
    double blk_width;    // block height
    CPoint ptBend;    // bend point
    CPoint ptBlkPosn;    // block position
    CPoint ptHead;    // connection head point
    CPoint ptMin;    // pseudo minimum point
    (minimum coords may be from diff. elements)
    CPoint ptTail;    // connection tail point
    CPoint ptTemp;    // temporary point
    list<CBlock*>::iterator it_blk;    // block iterator
    list<CConnection*>::iterator it_conn;    // connection iterator
    list<CPoint*>::iterator it_pt;    // bend points iterator
    // Init minimum point to INT_MAX
    ptMin.x = int_max;
    ptMin.y = int_max;
    // ITERATE THROUGH BLOCK LIST
    for(it_blk = m_lstBlock.begin(); it_blk != m_lstBlock.end(); it_blk++)
    {
    ptBlkPosn = (*it_blk)->GetBlockPosition();
    blk_height = (*it_blk)->GetBlockShape().GetBlockHeight();
    blk_width = (*it_blk)->GetBlockShape().GetBlockWidth();
    ptTemp.x = ptBlkPosn.x - int(0.5*blk_width);
    ptTemp.y = ptBlkPosn.y - int(0.5*blk_height);

    if(ptTemp.x < ptMin.x)
    {
        ptMin.x = ptTemp.x;
    }
    if(ptTemp.y < ptMin.y)
    {
        ptMin.y = ptTemp.y;
    }

    // ITERATE THROUGH ALL CONNECTIONS
    for(it_con = m_lstConnection.begin(); it_con != m_lstConnection.end(); it_con++)
    {
        // Compare head point
        ptHead = (*it_con)->GetConnectionPointHead();

        if(ptHead.x < ptMin.x)
        {
            ptMin.x = ptHead.x;
        }
        if(ptHead.y < ptMin.y)
        {
            ptMin.y = ptHead.y;
        }

        // Compare tail point
        ptTail = (*it_con)->GetConnectionPointTail();

        if(ptTail.x < ptMin.x)
        {
            ptMin.x = ptTail.x;
        }

        if(ptTail.y < ptMin.y)
        {
            ptMin.y = ptTail.y;
        }

        // Compare connection's bend points
        list<CPoint> &lstBendPoints = (*it_con)->GetConnectionBendPointsList();
        for(it_pt = lstBendPoints.begin(); it_pt != lstBendPoints.end(); it_pt++)
        {
            // Ellipse surrounds the bend point with radius r (pt_rad).
            ptTemp.x = (*it_pt).x - pt_rad;
            ptTemp.y = (*it_pt).y - pt_rad;

            if(ptTemp.x < ptMin.x)
            {
                ptMin.x = ptTemp.x;
            }
            if (ptTemp.y < ptMin.y)
            {
                ptMin.y = ptTemp.y;
            }
        }
    }
    return ptMin;
}
```

该函数遍历块、连接和基于连接的折点列表；确定最小坐标；并将坐标最小值作为 CPoint 对象返回：在此方面，实际的 CPoint 对象是一个伪最小点，因为其各个坐标分量可能来自两个不同的图表实体（就像 DetermineDiagramCoordinateExtrema() 函数的情况一样）。

## 29.2.4 添加重置机制以取消全选操作

用户在选择所有基于图表的内容后，需要一种中止或重置该操作的方法：这是通过 ResetSelectAll() 函数完成的，该函数将从 CDiagramEngWnd::OnButtonDown() 或 CDiagramEngDoc::OnInitTrackMultipleItems() 函数中调用。因此，向 CDiagramEngDoc 类添加一个带有以下原型的公共成员函数：int CDiagramEngDoc::ResetSelectAll(void)，并按所示进行编辑。

```
int CDiagramEngDoc::ResetSelectAll()
{
    int buffer = 20;        // 20 point buffer
    CPoint ptExtrema;       // extreme coordinates of diagram entities of system model
    CPoint ptMinima;        // minimum coordinates of diagram entities of system model
    //AfxMessageBox("\n CDiagramEngDoc::ResetSelectAll()\n", MB_OK, 0);
    // Reset flags
    if(m_iSelectAll == 1)
    {
        m_iRubberBandCreated = 0;
        m_iSelectAll = 0;
    }
    // Get the position of the first view in the list of views for the current doc.
    POSITION posn = GetFirstViewPosition();
    // Get a pointer to the view identified by posn.
    CView *pView = GetNextView(posn);        // CView is derived from CWnd, so pView can be used with the rect tracker
    // Create a device context using CView *pView where CView is derived from CWnd
    CClientDC dc(pView);
    // CScrollView-related impl.
    ((CScrollView*)pView)->OnPrepareDC(&dc); // prepare device context, casting pView to ptr-to-CScrollView

    // Determine Diagram Coordinate Minima and Extrema and creating a bounding box
    ptMinima = m_pSystemModel->DetermineDiagramCoordinateMinima();
    // pseudo minima
    ptExtrema = m_pSystemModel->DetermineDiagramCoordinateExtrema();
    // pseudo maxima
    ptMinima.x = - buffer;
    ptMinima.y = - buffer;
    ptExtrema.x += buffer;
    ptExtrema.y += buffer;

    // Manually create a white-line rectangle to overdraw a possibly existing rectangle
    CPen lpen(PS_DOT, 1, RGB(255,255,255)); // create a pen: RGB(0,0,0) black
    CPen *poldPen = dc.SelectObject(&lpen); // create a copy
    dc.SetROP2(R2_NOTXORPEN); // make the rectangle transparent
    dc.Rectangle(ptMinima.x, ptMinima.y, ptExtrema.x, ptExtrema.y);
    // create the rectangle
    dc.SelectObject(poldPen); // reset the old pen

    // Invalidate the client area to force a redraw on the next WM_PAINT message.
    UpdateAllViews(NULL); // indicate that sys. should redraw.
    SetModifiedFlag(TRUE); // mark the document as having been modified
    return 0;
}
```

在前面介绍的 CDiagramEngDoc::OnEditSelectAll() 函数中，成员变量 "m_iSelectAll" 和 "m_iRubberBandCreated" 均被设置为 1。因此，在重置全选状态时，这些变量需要重置为 0。此外，之前绘制的矩形现在需要用白色重绘，然后调用 UpdateAllViews() 以使客户区域失效，从而在下一个 WM_PAINT 消息时强制重绘。

CDiagramEngDoc::ResetSelectAll() 函数现在需要在两种情况下调用以重置全选状态：
- (1) 如果用户左键单击鼠标按钮
- (2) 如果单击常用工具栏上的“跟踪多个项目”按钮。

按所示加粗内容编辑 CDiagramEngView::OnButtonDown() 函数，首先通过调用 GetSelectAllFlag() 获取记录在 "m_iSelectAll()" 中的全选操作状态，如果全选机制处于活动状态，则应将其停用或等效地重置。

```
void CDiagramEngView::OnButtonDown(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default

    // DiagramEng (start)

    int tracker_flag; // 0 => no tracker and hence a connector, 1 => tracker and hence no connector

    //AfxMessageBox("\n CDiagramEngView::OnLButtonDown()\n", MB_OK, 0);
    // Assume an item is being tracked: if so tracker_flag = 1, if not: tracker_flag = 0;
    tracker_flag = GetDocument()->TrackItem(point, this); // this is a ptr-to-CWnd, i.e. CWnd *pWnd.

    // Reset Select-All Action
    if (GetDocument()->GetSelectAllFlag() == 1)
    {
    GetDocument()->ResetSelectAll();
    }

    // If nothing was tracked, i.e. tracker_flag = 0, then record points to draw and construct a connector.
    if(tracker_flag == 0)
    {
    // CScrollView-related change
    CClientDC dc(this); // create a device context using the pointer-to-CWnd "this"
    OnPrepareDC(&dc); // prepare the device context
    dc.DPtoLP(&point); // use the dc to convert the point from device to logical units
    // Capture the mouse so no other apps. can get it.
    SetCapture();
    }

    // Save the pt that the cursor is at, upon left-btn-down, i.e. init member var with incoming CPoint var.
    m_ptPrevPos = point; // Init the prev. pt. to be used in OnMouseMove(), to the current point
    m_ptOrigin = point; // Init the origin of the ensuing line to be drawn in OnMouseMove(), to be the starting pt.
    }

    // DiagramEng (end)
    //CView::OnLButtonDown(nFlags, point);
    CScrollView::OnButtonDown(nFlags, point); // DiagramEng: CView changed to CScrollView
}
```

开发者会注意到，成员变量 "m_iSelectAll" 是通过访问器函数 GetSelectAllFlag() 返回的。因此，向 CDiagramEngDoc 类添加一个带有以下原型的公共常量成员函数：int CDiagramEngDoc::GetSelectAllFlag(void) const，并按所示编辑该函数以返回成员变量：

```
int CDiagramEngDoc::GetSelectAllFlag() const
{
return m_iSelectAll;
}
```

最后，考虑到 CRectTracker 对象 "m_RectTracker" 可能在 CDiagramEngDoc 的 OnEditSelectAll() 和 TrackMultipleItems() 函数中都进行设置，为了避免在其使用上下文中发生冲突，在单击常用工具栏上的“跟踪多个项目”按钮时

