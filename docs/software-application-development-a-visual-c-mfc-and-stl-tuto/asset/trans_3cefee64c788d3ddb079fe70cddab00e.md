

### 5.3.4.1 项目删除

调用 ClassWizard，选择 CDiagramEngDoc 作为类，并选择 IDM_DELETE_ITEM 作为对象 ID。向 Command 消息添加一个函数，将其命名为 OnDeleteItem()，并按所示编辑代码。

```cpp
void CDiagramEngDoc::OnDeleteItem()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    int item_deleted = 0;

    // Delete a block
    item_deleted = DeleteBlock();
    if (item_deleted == 1)
    {
        return;
    }

    // DiagramEng (end)
}
```

要删除的基于图表的项目可能数量众多，每种项目类型都有其自己的删除函数：此处调用 DeleteBlock() 来执行块删除，其中整数变量 item_deleted 表示是否删除了实体。因此，向 CDiagramEngDoc 类添加一个公共成员函数，原型为 int CDiagramEngDoc::DeleteBlock(void)，并按所示编辑代码：

```cpp
int CDiagramEngDoc::DeleteBlock()
{
    int count = 0; // counter
    int delete_blk = 0; // blk deletion flag
    double dist; // Euclidean dist bw. block posn and point posn.
    double width; // block width
    CPoint blk_posn; // block posn
    CPoint point; // local point var.
    CString sMsg; // main menu string
    UINT nType = MB_OK; // style of msg. box
    UINT nIDhelp = 0; // help context ID for the msg.
    list<CBlock*>::iterator it_blk; // iterator
    list<CBlock*>::iterator it_er = NULL; // element to erase

    // Get the point at which the context menu was invoked
    point = m_ptContextMenu; // init a local copy.

    // Print msg.
    // sMsg.Format("\n in CDiagramEngDoc::DeleteBlock(), point (x,y) =\n(%d, %d)", point.x, point.y);
    // AfxMessageBox(sMsg, nType, nIDhelp);

    // Get a copy of the blk list in the system model
    list<CBlock*> &blk_list = GetSystemModel().GetBlockList(); // MUST BE
    // A REFERENCE!

    // Iterate through the list to find which item to delete.
    for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
    {
        blk_posn = (*it_blk)->GetBlockPosition();
        width = (*it_blk)->GetBlockShape().GetBlockWidth();
        dist = sqrt(pow((blk_posn.x - point.x),2) + pow((blk_posn.y - point.y),2));
        if(dist < 0.8*width*0.5)
        {
            //sMsg.Format("\n CDiagramEngDoc::DeleteBlock(), blk(x,y) =
            //(%d,%d), point(x,y) = (%d,%d)\n", blk_posn.x, blk_posn.y,
            //point.x, point.y);
            //AfxMessageBox(sMsg, nType, nIDhelp);
            // Record which block to erase
            delete_blk = 1;
            it_er = it_blk;
            break;
        }
    }

    // Delete the item in the list
    if (delete_blk == 1)
    {
        delete *it_er; // delete actual block pointed to by it_er
        blk_list.erase(it_er); // delete element at offset it_er in list
        // that held the block
        count = m_SystemModel.GetBlockList().size();
        //sMsg.Format("\n CDiagramEngDoc::DeleteBlock(), size = %d\n",
        //count);
        //AfxMessageBox(sMsg, nType, nIDhelp);
    }

    // Set as modified and redraw the doc.
    SetModifiedFlag(TRUE); // set the doc. as having been modified to
    // prompt user to save
    UpdateAllViews(NULL); // indicate that sys. should redraw.
    // Return a flag indicating whether an item was deleted
    return delete_blk;
}
```

DeleteBlock() 函数遍历块列表，以确定鼠标光标点 point（或等效地，上下文菜单点 m_ptContextMenu）是否位于某个块上方：使用块删除标志 delete_blk 来确定是否要删除块。随后在以下条件语句中检查此标志：if(delete_blk == 1)。迭代器 it_er 不应在以下 if 语句中使用：if(it_er == NULL)，因为它可能非空，但某个块可能未被标记为删除：在这种情况下，会错误地删除一个块。因此，应使用整数或布尔标志，而不是指针。

GetBlockList() 返回一个引用：因此，在声明 blk_list 时（以及在此情况下的同时赋值时）应在其前加上 "&"。此块列表引用随后指向 CSysModel 类中的 m_lstBlock 成员变量：因此，DeleteBlock() 中对 blk_list 的任何局部更改都将反映到 CSysModel 类级别的 m_lstBlock 中。

在删除列表 blk_list（或实际上 CSysModel 列表 m_lstBlock）中的块时，应对迭代器 it_er 进行解引用（*it_er）并调用 delete 来删除 it_er 所指向的块。随后，调用 erase(it_er) 来删除列表中偏移量为 it_er 且持有该块的元素。这确保了列表内容的正确删除，并使列表大小减一。可以通过对块列表调用 size() 来验证这一点，如所示。

### 5.3.4.2 设置项目属性

现在需要为上下文菜单中的“设置项目属性”条目添加一个函数。因此，调用 ClassWizard，选择 CDiagramEngDoc 作为类，并选择 IDM_SET_ITEM_PROPERTIES 作为对象 ID。向 Command 消息添加一个函数，将其命名为 OnSetItemProperties() 并按所示编辑代码。目前，此函数不执行任何操作，将在稍后完成。

```cpp
void CDiagramEngDoc::OnSetItemProperties()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    // DiagramEng (end)
}
```

### 5.3.5 基于系统模型的对象删除

最后，既然 CSystemModel 类中存在块列表 m_lstBlock 和连接列表 m_lstConnection，则在销毁 CSystemModel 对象时需要删除这些列表。因此，按以下所示编辑 CSystemModel 析构函数，以调用相关的成员删除函数。

```cpp
CSystemModel::~CSystemModel(void)
{
    // Delete block list
    DeleteBlockList();

    // Delete connection list
    DeleteConnectionList();
}
```

现在，向 CSystemModel 类添加一个公共成员函数，原型为 void CSystemModel::DeleteBlockList(void)，并按所示编辑该函数。

```cpp
void CSystemModel::DeleteBlockList()
{
    list<CBlock*>::iterator it_blk;

    // Delete block list
    for(it_blk = m_lstBlock.begin(); it_blk != m_lstBlock.end(); it_blk++)
    {
        delete (*it_blk); // delete what it_blk is pointing to:
        // i.e. deref the it_blk ptr and delete the ptr-to-CBlock.
    }
    m_lstBlock.clear();
}
```

此外，向 CSystemModel 类添加一个公共成员函数，原型为 void CSystemModel::DeleteConnectionList(void)，并按以下所示编辑该函数。

```cpp
void CSystemModel::DeleteConnectionList()
{
    list<CConnection*>::iterator it_con;

    // Delete connection list
    for(it_con = m_lstConnection.begin(); it_con != m_lstConnection.end(); it_con++)
    {
        delete (*it_con); // delete what it_con is pointing to:
        // i.e. deref the it_con ptr and delete the ptr-to-CConnection.
    }
    m_lstConnection.clear();
}
```

有关删除绘图对象（例如块和连接）的进一步功能将在后续部分中添加。此外，使用右键选择的项目属性设置将通过对话框窗口添加。

## 5.4 总结

最初，在附录 B 中进行了探索，以构建和绘制带有箭头的连接对象，这些箭头指示预期信号流的方向。箭头顶点的全局位置向量的数学推导表明，箭头将随着连接对象方向的变化而正确定向。

CConnection 类通过以下方式进行了扩展：(1) 提供一个接受两个 CPoint 参数的新构造函数来定义连接对象，(2) 引入一个向列表 m_lstConnection 添加连接的函数，以及 (3) 添加一个通过引用检索连接列表的方法。向 CView 派生类添加了事件处理函数，用于设置连接的点（OnLButtonDown()）、动态绘制连接（OnMouseMove()）以及将连接添加到列表（OnLButtonUp()）。连接的实际绘制由基于 CView 的 OnDraw() 方法启动，该方法调用 DrawSystemModel() 函数，该函数遍历块和连接列表，在相应指针上调用 DrawBlock() 和 DrawConnection()，其中后者（即 DrawArrowHead()）被调用以绘制基于连接的箭头。

引入了上下文菜单，并将其调用点存储在 CDiagramEngDoc 类中，以便与菜单条目关联的事件处理函数可以使用它来根据所选图表对象上下文确定要采取的适当操作。项目删除（OnDeleteItem()）和 CSystemModel 对象销毁也已添加到项目中。

## 参考文献

- 1. Chapman, D., Teach Yourself Visual C++ 6 in 21 Days, Sams Publishing, Indianapolis, IN, 1998.
- 2. Microsoft Developer Network Library Visual Studio 6.0, Microsoft® Visual Studio™ 6.0 Development System, Microsoft Corporation, 1998.

