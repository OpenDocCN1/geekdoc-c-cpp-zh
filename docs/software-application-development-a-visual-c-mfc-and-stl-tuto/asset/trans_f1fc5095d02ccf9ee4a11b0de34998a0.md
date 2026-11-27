

```cpp
if(delete_bp == 1)
{
    // Unsnap any tail points connected to this bend point prior to
    // delete bend point
    DisconnectTailPointFromBendPoint(&(*it_er)); // pass address of
    // the bend_pt
    // Delete element at offset it_er in list (that held the bend pt)
    bend_pt_list.erase(it_er);
    count = (*it_con)->GetConnectionBendPointsList().size();
    //sMsg.Format("\n CDiagramEngDoc::DeleteConnectionBendPoint(),
    //        size = %d\n", count);
    //AfxMessageBox(sMsg, nType, nIDhelp);
}
...
```

- 3. 按如下所示编辑 DisconnectTailPointFromBendPoint() 函数：

```cpp
void CDiagramEngDoc::DisconnectTailPointFromBendPoint(CPoint *bend_pt)
{
    list<CConnection*>::iterator it_con;
    // Get the connection list
    list<CConnection*>& con_list = GetSystemModel().
    GetConnectionList(); // MUST BE A REFERENCE!
    // Iterate through the connections
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
    {
        // If the connection tail pt. was attached to the bend pt.
        if((*it_con)->GetRefFromPoint() == bend_pt)
        {
            // Set the tail pt. to NULL since the bend pt. will be deleted.
            (*it_con)->SetRefFromPoint(NULL);
        }
    }
}
```

代码已编译并运行，但删除折点时程序崩溃。使用调试器在 DeleteConnectionBendPoint() 函数的第一个 "for(it_con)" 循环处设置了断点，如下所示：

```cpp
int CDiagramEngDoc::DeleteConnectionBendPoint()
{
    ...
    // Iterate through the connection list
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
    {
        ...
    }
    ...
}
```

注意到删除折点标志 "delete_bp" 在 "for(it_pt)" 循环之前未被设置为零，因此如果在此循环的一次迭代中删除了折点，导致 "delete_bp" 标志

![](img/6111abe16905abce988c6281cdf49178_228_0.png)

图 8.4 删除连接到主连接折点的尾端点的折点，以及 (b) 折点删除后断开的尾端点。

被设置为 1，那么在后续迭代中，即使折点列表 "m_lstBendPoints" 中不存在，也会标记更多删除点进行删除。因此，"delete_bp = 0" 在 "for(it_pt)" 循环之前被插入，如下面粗体所示：

```cpp
int CDiagramEngDoc::DeleteConnectionBendPoint()
{
    ...
    // Iterate through the connection list
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
    {
        // Get the bend points list
        list<CPoint>& bend_pts_list = (*it_con)->
        >GetConnectionBendPointsList();
        // Iterate through the bend pts list
        delete_bp = 0; // init delete_bp = 0 since, at present no
        bend_pt is to be deleted
        for(it_pt = bend_pts_list.begin(); it_pt != bend_pts_list.end();
        it_pt++)
        {
            it_pt++
            ...
        }
    }
    ...
}
```

现在如果编译并运行代码，可从连接线对象中删除一个折点，与该折点相连的尾点将简单断开，如图 8.4 所示。

## 8.4 删除带有附加连接的折点的连接

上一节仅涉及删除主连接线上附有其他次级连接尾点的折点。删除折点的下一步是删除整个主连接对象，包括可能附有其他次级连接尾点的所有折点。这需要修改 DeleteConnection() 函数，添加对主连接对象进行迭代并检查其折点是否有尾点附加的调用。如果折点上附有次级连接尾点，则在删除 *主* 连接之前需要先将其断开。

向 CDiagramEngDoc 类添加一个公共成员函数，原型为 void CDiagramEngDoc::DisconnectTailPointsFromBendPoints(CConnection *con)，并按如下所示对其进行编辑。请注意，传入的参数是指向 CConnection 的指针：即对 "it_er" 迭代器进行解引用的结果，或等价地，对 "it_con" 迭代器进行解引用的结果（参见下面的 DeleteConnection() 函数）。

```cpp
void CDiagramEngDoc::DisconnectTailPointsFromBendPoints(CConnection *con)
{
    list<CPoint>::iterator it_pt;
    list<CPoint> bend_pts_list = con->GetConnectionBendPointsList();
    for(it_pt = bend_pts_list.begin(); it_pt != bend_pts_list.end(); it_pt++)
    {
        // Unsnap any tail points connected to this bend point prior to
        // delete bend point
        DisconnectTailPointsFromBendPoint(&(*it_pt)); // pass address of
        // the bend_pt
    }
}
```

在下面 DeleteConnection() 函数中关于从连接列表删除连接的 if 语句中，按粗体所示调用新添加的函数 DisconnectTailPointsFromBendPoints()。这里，迭代器 "it_er" 本身被解引用（"*it_er"），将指向 CConnection 的对象传递给断开函数：这是因为 "it_er" 在之前关于连接列表的循环中被赋值为 "it_con"，而对 "it_con" 迭代器进行解引用会得到存储在连接列表中的项，即指向 CConnection 的对象。

```cpp
int CDiagramEngDoc::DeleteConnection()
{
    ...
    // Delete the connection in the list
    if(delete_con == 1)
    {
        // Disconnect all tail points from all the bend points on this
        // connection.
        DisconnectTailPointsFromBendPoints(*it_er);
        delete *it_er; // delete actual connection pointed to by
        it_er
        con_list.erase(it_er); // delete element at offset it_er in list
        // (that held the connection)
        //count = m_SystemModel.GetBlockList().size();
        //sMsg.Format("\n CDiagramEngDoc::DeleteBlock(), size = %d\n",
        //count);
        //AfxMessageBox(sMsg, nType, nIDhelp);
    }
    ...
}
```

现在编译并运行代码后，带有附有 *次级* 连接尾点的折点的 *主* 连接对象可以被删除，从而断开尾点，如图 8.5 所示。

![](img/6111abe16905abce988c6281cdf49178_230_0.png)

图 8.5 删除附有尾点的主连接：(a) 连接到主连接折点的尾点，以及 (b) 断开的尾点，在附有该尾点的整个主连接对象被删除后。

## 8.5 关于插入折点的问题

目前，可在连接线对象上插入折点（图 8.6a），其他连接的尾点可附加到折点上（图 8.6b）。然后可以移动折点，如预期，尾点保持连接并随之移动（图 8.6c）。如果在连接的头点之前插入另一个折点（图 8.6d）并移动其他折点，则连接到这些折点的尾点会相应移动（图 8.6e）。但是，如果在主连接线的尾点之后插入一个折点（图 8.6f），然后移动这个未附加任何连接的新折点，则连接到下一个折点的连接的尾点会突然跳到第一个折点（图 8.6g）。此外，如果随后移动第三个折点（图 8.6h），则看似附加到该折点的连接的尾点不会随之移动，而是实际上被意外断开。

问题在于在列表中比已有折点更早的位置插入折点，例如，在尾点和第一个折点之间，或在现有折点之间。但是，如果将折点放在列表中最后一个折点和随后的头点之间，则没有问题。

在 6.4 节中首次介绍的函数 CDiagramEngDoc::OnInsertBendPoint() 中，外层 for 循环遍历连接列表，内层 for 循环遍历每个连接对象的折点列表。如果鼠标光标位于从前一点到当前点的线段上，则在前一点和当前点之间插入一个折点。但是，犯了两个错误：(1) 一个局部点列表 "local_pts_list" 由当前连接对象的尾点、其折点以及最后的头点组成，然后将新折点放入此局部列表，以及 (2) 此 "local_pts_list" 随后通过调用函数 SetConnectionBendPointsList(local_pts_list) 用于覆盖连接对象的折点列表 "m_lstBendPoints"。这种覆盖会打乱折点的顺序。

解决此问题的方法是重写 OnInsertBendPoint() 函数的部分内容，以 (1) 使用连接的实际折点列表 "m_lstBendPoints"，因为该列表已通过调用 GetConnectionBendPointsList() 按引用获取，以及 (2) 不使用局部点列表覆盖连接的折点列表 "m_lstBendPoints"，因为这会打乱折点的顺序。前一种修复（使用折点列表引用）消除了对后一种修复（即列表覆盖）的需求。

下面提供的新函数实现了该解决方案：(1) 首先，遍历模型中的连接列表，(2) 然后进行检查以确定是否

