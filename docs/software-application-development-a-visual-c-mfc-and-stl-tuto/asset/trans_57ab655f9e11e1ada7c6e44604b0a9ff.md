

```cpp
m_pRefFromPort = NULL;    // from-port ref.
m_pRefToPort = NULL;      // to-port ref.
m_pSignal = new CSignal;  // contained ptr-to-CSignal
}
```

现在，当代码被编译并运行时，一个连接的尾点可能会吸附到另一个连接的弯点上，当弯点移动时，尾点会随弯点一起移动，如图 8.3 所示。

此外，在 DrawConnection() 函数中，对 DrawArrowHead(pDC, final_pt, m_ptHead) 的调用使用“final_pt”和“m_ptHead”来确定箭头的角度方向。开发者会回想，“final_pt”要么是连接对象上箭头点之前的尾点，要么是最终弯点。然而，当一个尾点连接到另一个连接对象的弯点时，如果其附着的弯点移动，则必须更新尾点位置。因此，应添加代码以显式设置 CConnection 成员变量“m_ptTail”的值。

因此，向 CSystemModel 类添加一个公共成员函数，原型为 void CSystemModel::UpdateConnectionPointTailToBendPoint(CPoint *bend_pt)，并按如下进行编辑：

```cpp
void CSystemModel::UpdateConnectionPointTailToBendPoint(CPoint *bend_pt)
{
    list<CConnection*>::iterator it_con;
    // Iterate through the list of connections
    for(it_con = m_lstConnection.begin(); it_con != m_lstConnection.end(); it_con++)
    {
        // If current connection tail point is associated with another
        // connection’s bend point
        if((*it_con)->GetRefFromPoint() == bend_pt)
        {
            // Update the tail point (member variable) with the new bend
            // point position.
            (*it_con)->SetConnectionPointTail(*bend_pt);
        }
    }
}
```

![](img/6111abe16905abce988c6281cdf49178_223_0.png)

图 8.3 随弯点移动的尾点：(a) 尾点连接到弯点，(b) 尾点随移动的弯点一起移动。

现在，从 TrackConnectionBendPoint() 函数内部进行调用，以更新连接的尾端点，前提是它与另一个连接的弯点相关联，即，在获取新跟踪器位置之后、设置标志之前添加代码，如下面加粗所示：

```cpp
int CDiagramEngDoc::TrackConnectionBendPoint(CPoint point, CWnd *pWnd)
{
    ...
    // If the bend pt is clicked
    // if (dist <= disc_r)
    {
        // Assign rectangle setting values
        top_left.x = bend_pt.x - delta;
        top_left.y = bend_pt.y - delta;
        bottom_right.x = bend_pt.x + delta;
        bottom_right.y = bend_pt.y + delta;

        // Set the rect tracker's position
        m_RectTracker.m_rect.SetRect(top_left.x, top_left.y,
        bottom_right.x, bottom_right.y);

        // Track the mouse's position till left mouse button up
        tracker_flag = m_RectTracker.Track(pWnd, point, TRUE);
        // 0 => item not tracked, 1 => item was tracked

        // Get the new tracker position and update the connection bend point position with the tracker position.
        *it_pt = m_RectTracker.m_rect.CenterPoint();

        // Update any connection's tail point if it was connected to this bend point
        m_SystemModel.UpdateConnectionPointTailToBendPoint(&(*it_pt));

        // Set flags
        SetModifiedFlag(TRUE); // set the document as having been modified to prompt user to save
        UpdateAllViews(NULL); // indicate that system should redraw.
        break;
    } // end if dist
    ...
}
```

因此，DrawConnection() 函数中被修改的代码（如下面加粗所示），用于考虑可能与连接弯点相关联的任何连接尾点，即，

```cpp
void CConnection::DrawConnection(CDC *pDC)
{
    int pen_color = RGB(0,0,0); // White = RGB(255,255,255),
    Black = RGB(0,0,0);
    ...
    // The value returned by SelectObject() is a ptr to the obj. being
    // replaced, i.e. an old-pen-ptr.
    CPen *pOldPen = pDC->SelectObject(&pen);

    if (m_pRefFromPoint != NULL)
    {
        // Move to the bend_point to which the tail point is connected
        // (if it's connected)
        pDC->MoveTo(*m_pRefFromPoint);
    }
    else
    {
        // Move to the tail point.
        pDC->MoveTo(m_ptTail);
    }
    ...
}
```

现在可以用下面这一行单独代码（如下加粗所示）来替代，因为现在 CConnection 成员变量“m_ptTail”已通过调用函数 UpdateConnectionPointTailToBendPoint() 显式更新。冗余代码已被注释掉。

```cpp
void CConnection::DrawConnection(CDC *pDC)
{
    int pen_color = RGB(0,0,0); // White = RGB(255, 255, 255),
    Black = RGB(0,0,0);
    int pen_width = 1; // pen width
    double dDeltaLength; // std default reference delta length
    double length; // length of side of rectangle bounding ellipse
    CPoint bend_pt; // temp point to hold bend point.
    CPoint bottom_right; // bottom right corner coord. of rectangle bounding ellipse
    CPoint final_pt = m_ptTail; // init as tail point in case there are no bend points.
    CPoint top_left; // top left corner coord. of rectangle bounding ellipse
    list<CPoint>::iterator it_pt;
    // Set length
    dDeltaLength = GetDocumentGlobalFn()->GetDeltaLength();
    length = 0.2*dDeltaLength;
    // Create the pen
    CPen iPen(PS_SOLID, pen_width, pen_color);
    // Select the pen as the drawing obj.
    // The value returned by SelectObject() is a ptr to the obj. being
    // replaced, i.e. an old-pen.ptr.
    CPen *pOldPen = pDC->SelectObject(&iPen);
    /*if(m_pRefFromPoint != NULL)
    {
    // Move to the bend point to which the tail point is connected
    // (if it's connected.
    pDC->MoveTo(*m_pRefFromPoint);
    }
    else
    {
    // Move to the tail point.
    pDC->MoveTo(m_ptTail);
    }*/
    // Move to the tail point. (m_ptTail always updated so can use just this line rather than the above).
    pDC->MoveTo(m_ptTail);

    // Iterate through the bend points drawing lines between them.
    for(it_pt = m_lastBendPoints.begin(); it_pt != m_lastBendPoints.end(); it_pt++)
    {
        // Draw a line to the bend point.
        pDC->LineTo(*it_pt);
        // Set the current bend point as the point prior to the head_pt: used for DrawArrowHead().
        final_pt = *it_pt;
    }
    // Line to head point.
    pDC->LineTo(m_ptHead);
    // Iterate through the bend points drawing ellipses at each point.
    for(it_pt = m_lastBendPoints.begin(); it_pt != m_lastBendPoints.end(); it_pt++)
    {
        // Draw an ellipse about the bend point.
        bend_pt = *it_pt;
        top_left.x = (int) (bend_pt.x - length*0.5);
        top_left.y = (int) (bend_pt.y - length*0.5);
        bottom_right.x = (int) (bend_pt.x + length*0.5);
        bottom_right.y = (int) (bend_pt.y + length*0.5);
        pDC->Ellipse(top_left.x, top_left.y, bottom_right.x,
        bottom_right.y);
    }
    // Reset the previous pen
    pDC->SelectObject(pOldPen);
    // Draw arrowhead
    DrawArrowhead(pDC, final_pt, m_ptHead);
}
```

这些更改并不体现完美的设计。这可能是一种次优的权宜之计，但允许代码以一致的方式继续演进，即与之前的设计决策保持一致。

## 8.3 删除连接所附着的弯点

DeleteConnectionBendPoint() 函数的当前状态允许从现有连接线中简单删除一个弯点。然而，现在伴随着次要连接的尾点可能附着到主要连接的弯点这一额外复杂性，需要进行检查以确定次要连接的引用源点 "m_pRefFromPoint" 是否为另一个主要连接对象的弯点。需要进行以下更改：

- 1. 向 CDiagramEngDoc 类添加一个公共成员函数，原型为：void CDiagramEngDoc::DisconnectTailPointFromBendPoint(CPoint* bend_pt)。
- 2. 在 DeleteConnectionBendPoint() 函数内部添加对此函数的调用，如关于弯点删除的 if 语句中加粗所示：

```cpp
int CDiagramEngDoc::DeleteConnectionBendPoint()
{
...
// Delete the item in the list
```

