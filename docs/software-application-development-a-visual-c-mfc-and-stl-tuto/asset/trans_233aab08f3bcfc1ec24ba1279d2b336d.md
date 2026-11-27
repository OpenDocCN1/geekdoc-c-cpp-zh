

CDiagramEngDoc::OnEditDeleteGroupedItems() 函数允许用户通过使用先前激活的 CRectTracker 矩形橡皮筋状对象一次删除多个项目：如果要删除的项目位于矩形区域内部，则将其删除。这与上下文菜单（IDR_CONTEXT_MENU）上的“删除项目”条目不同，后者在删除前首先检查鼠标指针的位置是否位于要删除的（单个）项目上。

最初，用户必须通过按“T”键，或单击“常用操作”工具栏（IDR_TB_COMMON_OPS）上的“跟踪多个项目”按钮（ID_INIT_TRACK_MULTI_ITEMS）来激活多个项目的跟踪：这随后通过 OnInitTrackMultipleItems() 函数将整数标志类变量“m_iKeyFlagTrack”设置为相应值，表明将绘制跟踪矩形。然后，在 CDiagramEngDoc::TrackMultipleItems() 函数内部，使用 CRectTracker “m_RectTracker” 对象来跟踪边界矩形橡皮筋，在创建橡皮筋后，CDiagramEngDoc 类的整数成员变量“m_iRubberBandCreated”被设置为 1。

在上下文菜单或编辑菜单上选择“删除分组项目”条目，随后进入 CDiagramEngDoc::OnEditDeleteGroupedItems() 函数后，首先检查是否已创建橡皮筋：如果是，则可以同时删除一组项目；如果不是，则不执行任何删除操作。有关块、连接和连接折点的三个 _while_-循环条件部分，在每个循环中，都会检查项目是否位于边界或分组矩形区域内，即是否与其相交。

删除块时，首先删除“it_blk”指针所指向的内容，然后擦除块列表中偏移量为“it_blk”的元素。随后，“it_blk”指针被设置为 erase() 函数返回的值，即列表中被删除元素之后的下一个元素的迭代器 [1]。这会推进“it_blk”迭代器。如果未擦除任何块，则将进入 else 分支，并显式递增迭代器（“it_blk++”）。需要使用 _while_ 循环而不是 _for_ 循环，因为由于正在进行的删除，列表的大小是动态的：如果在循环期间从列表中删除了项目，固定大小的 _for_ 循环迭代将超出列表的大小。

连接折点的删除方式类似：首先检查折点是否位于边界矩形内；如果是，则通过调用 DisconnectTailPointFromBendPoint() 断开可能连接到该折点的任何连接尾点。然后，由于“it_pt”迭代器指向一个 CPoint（折点）对象，可以从连接的折点列表（“m_iBendBendPoints”）中擦除它。如前所述，erase() 调用的返回值是刚刚删除的元素之后列表中下一个元素（此处为折点）的迭代器。

最后，可以通过确定连接的头点或尾点是否位于边界矩形内来删除整个连接对象。如果是，则需要通过调用 DisconnectTailPointFromBendPoints() 断开可能连接到当前（主）连接折点的任何其他（次要）连接尾点。此后，“it_con”指针被解引用以删除连接对象，然后从列表中擦除偏移量为“it_con”的元素。

成对的图示（图 14.2）显示了各种前后对照的分组删除操作：(a) 选择连接了来自其他连接的尾点的折点，以及 (b) 删除包括附加连接在内的折点，保留主连接，(c) 选择带有其他连接附加的块和连接，以及 (d) 仅删除块和主连接并断开附加连接，(e) 选择从折点发出的块和连接，以及 (f) 删除块和连接，保留包括其折点在内的主连接，最后 (g) 选择一整组对象，以及 (h) 在一个操作中完全删除它们。

![](img/6111abe16905abce988c6281cdf49178_381_0.png)

![](img/6111abe16905abce988c6281cdf49178_381_1.png)

![](img/6111abe16905abce988c6281cdf49178_381_2.png)

![](img/6111abe16905abce988c6281cdf49178_381_3.png)

![](img/6111abe16905abce988c6281cdf49178_381_4.png)

![](img/6111abe16905abce988c6281cdf49178_381_5.png)

![](img/6111abe16905abce988c6281cdf49178_381_6.png)

![](img/6111abe16905abce988c6281cdf49178_381_7.png)

图 14.2 分别显示了选择和删除操作的前后对照图：(a/b) 删除折点和附加连接，(c/d) 删除块和连接并断开尾点，(e/f) 删除从折点发出的块和连接，以及 (g/h) 删除一组对象。

## 14.4 设置项目属性

上下文菜单由右键按下事件激活，包含一个“设置属性”条目，应使用该条目通过调用用于用户定义参数输入的对话框窗口来设置所选对象（例如块）的属性。表 14.6 指示了当前上下文菜单项及其属性。

此处将为“设置属性”菜单项添加基于上下文菜单的功能，该菜单项将调用其他项目属性设置函数。因此，调用 ClassWizard，选择 CDiagramEngDoc 作为类，IDM_SET_ITEM_PROPERTIES 作为对象 ID。为 COMMAND 消息添加一个名为 OnSetItemProperties() 的事件处理函数，并按如下进行编辑。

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

OnSetItemProperties() 函数首先调用 DoubleLeftClickBlock() 函数，传入调用上下文菜单时的点，即 CDiagramEngDoc 成员变量“m_ptContextMenu”。如果该点位于某个块上，则会显示相应的块对话框窗口用于参数输入，并将“item_clicked”标志设置为 1。如果“item_clicked”标志为零，则会通过调用 SetConnectionProperties() 进行进一步测试，以确定是否单击了连接头点或折点（有关说明见下文）。

### 表 14.6 上下文菜单项、ID、标题和提示

| 菜单项 | ID | 标题 | 提示 |
|---|---|---|---|
| 删除项目 | IDM_DELETE_ITEM | &删除项目 | 删除选定的项目\n删除选定的项目 |
| 删除分组项目 | ID_EDIT_DELETE_GROUPED_ITEMS | 删除 &分组项目 | 删除矩形框内的项目\n删除分组项目 |
| 插入折点 | IDM_INSERT_BEND_POINT | &插入折点 | 插入折点\n插入折点 |
| 设置属性 | IDM_SET_ITEM_PROPERTIES | &设置属性 | 设置项目属性\n设置项目属性 |

如果是，则会出现一个简单的消息框（目前尚未为连接对象构建带参数输入的对话框窗口）。最后，如果未单击任何块、连接头点或折点，则认为单击点位于调色板的空白部分，因此通过调用 OnSimNumericalSolver() 显示数值求解器对话框窗口，以允许用户定义参数输入。

现在向 CDiagramEngDoc 类添加一个新成员函数，用于设置 Connection 对象及其折点的属性，原型为 int CDiagramEngDoc::SetConnectionProperties(CPoint m_ptContextMenu)，并按如下编辑该函数。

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

