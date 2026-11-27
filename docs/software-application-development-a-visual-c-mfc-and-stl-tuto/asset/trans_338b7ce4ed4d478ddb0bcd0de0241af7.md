

```cpp
// CHECK FOR SELF-ASSIGNMENT
if(this == &sm) // if the address of the current object,
    //"this", is the address of the incoming obj.
{
    return *this; // deref the "this" pointer to return the obj.
}
```

```cpp
// DELETE SYSTEM MODEL LISTS
DeleteBlockList(); // Delete block list
DeleteConnectionList(); // Delete connection list
DeleteSourceOutputLoopLists(); // Delete source-to-output-block
and source-to-loop-repeated-block lists
```

```cpp
// INTEGER DATA
m_iModelStatusFlag = sm.GetModelStatusFlag();
m_iNOutputBlocks = sm.GetNOutputBlocks();
m_iNInputBlocks = sm.GetNInputBlocks();
m_iNSourceBlocks = sm.GetNSourceBlocks();
m_iNSourceLoopTours = sm.GetNSourceLoopTours();
m_iNSourceOutputTours = sm.GetNSourceOutputTours();
```

```cpp
// DOUBLE DATA
m_dATOL = sm.GetATOL();
m_dRTOL = sm.GetRTOL();
m_dTimeStart = sm.GetTimeStart();
m_dTimeStepSize = sm.GetTimeStepSize();
m_dTimeStop = sm.GetTimeStop();
```

```cpp
// CString DATA
m_strIntegrationMethod = sm.GetIntegrationMethod();
m_strModelName = sm.GetModelName();
m_strTimeStepType = sm.GetTimeStepType();
m_strWarning = sm.GetWarning();
```

```cpp
// LIST DATA
// Copy Block List
const list<CBlock*> *pListBlock = sm.GetBlockListCopy();
for(it_blk = (*pListBlock).begin(); it_blk != (*pListBlock).end();
    it_blk++)
{
    pBlock = (*it_blk)->CopyBlockData(); // calls the appropriate
    copy constructor and returns a ptr-to-CBlock
    m_listBlock.push_back(pBlock);
}
```

```cpp
// Copy Connection List
const list<CConnection*> *pListConnection =
    sm.GetConnectionListCopy();
for(it_con = (*pListConnection).begin(); it_con != (*pListConnection).
    end(); it_con++)
{
    pCon = new CConnection(**it_con); // deref the iterator and
    then the ptr-to-CConnection to pass the CConnection obj.
    m_listConnection.push_back(pCon);
}
```

```cpp
// Copy Source Loop Tour List
const list<int*> *pListSLT = sm.GetSourceLoopTourListCopy();

for(it_tr = (*pListSLT).begin(); it_tr != (*pListSLT).end(); it_tr++)
{
    ncols = sizeof(*it_tr)/sizeof(int); // get size of array
    tour_vec_copy = new int[ncols]; // allocate memory
    for(i=0; i<ncols; i++)
    {
        tour_vec_copy[i] = (*it_tr)[i];
    }
    m_listSourceLoopTour.push_back(tour_vec_copy);
}
```

```cpp
// Copy Source Output Tour List
const list<int*> *pListSOT = sm.GetSourceOutputTourListCopy();

for(it_tr = (*pListSOT).begin(); it_tr != (*pListSOT).end(); it_tr++)
{
    ncols = sizeof(*it_tr)/sizeof(int); // get size of array
    tour_vec_copy = new int[ncols]; // allocate memory
    for(i=0; i<ncols; i++)
    {
        tour_vec_copy[i] = (*it_tr)[i];
    }
    m_listSourceOutputTour.push_back(tour_vec_copy);
}
```

```cpp
// RETURN THE CURRENT OBJECT
return *this; // deref the "this" pointer to return the underlying obj.
}
```

最初，重载的赋值运算符函数通过比较函数作用的对象的地址（存储在 "this" 中）与传入参数 "sm" 的地址来检查自赋值，如果是，则通过解引用 "this" 指针返回函数作用的对象。如果未尝试自赋值，则执行函数体的其余部分：首先删除包含的系统模型列表，包括指向 CBlock 的指针列表、指向 CConnection 的指针列表以及整数数组列表，然后将传入对象的数据成员赋值给函数作用的底层对象。函数的成员赋值部分与前面介绍的拷贝构造函数相同。

## 29.4.5 向 CDiagramEngView 类添加更新用户界面的功能

如前所述，软件用户可以在“编辑”菜单下选择“撤销”或“重做”条目，分别撤销和重做编辑操作。但是，如图 29.4 所示，如果用户执行连续编辑操作到达列表前端（图 29.4c），或重做操作移动到列表末尾（图 29.4d），则“撤销”和“重做”菜单条目应分别呈现为禁用状态，否则应启用。为了使用启用或禁用的“编辑”菜单条目更新用户界面，需要为相应菜单条目 ID 的 UPDATE_COMMAND_UI 事件消息添加两个函数：

- 1. 向 CDiagramEngView 类添加一个事件处理函数，用于与 ID_EDIT_UNDO ID 关联的“撤销”菜单条目的 UPDATE_COMMAND_UI 事件消息，并按所示进行编辑。
- 2. 向 CDiagramEngView 类添加一个事件处理函数，用于与 ID_EDIT_REDO ID 关联的“重做”菜单条目的 UPDATE_COMMAND_UI 事件消息，并按所示进行编辑。

```cpp
void CDiagramEngView::OnUpdateEditUndo(CCmdUI* pCmdUI)
{
    // TODO: Add your command update UI handler code here
    // DiagramEng (start)
    UINT nID = ID_EDIT_UNDO; // menu entry ID
    // Get the correct menu item
    // CMenu *pMenu = AfxGetApp()->GetMainWnd()->GetMenu(); // get the main wnd menu
    // If integer flag indicating whether undo is possible is: (0) disable menu entry, (1) enable menu entry
    if(GetDocument()->GetEditUndoFlag() == 0)
    {
        //pMenu->CheckMenuItem(nID, MF_UNCHECKED | MF_BYCOMMAND);
        //pMenu->EnableMenuItem(nID, MF_GRAYED | MF_BYCOMMAND);
        pCmdUI->Enable(FALSE);
    }
    else
    {
        //pMenu->CheckMenuItem(nID, MF_CHECKED | MF_BYCOMMAND);
        //pMenu->EnableMenuItem(nID, MF_ENABLED | MF_BYCOMMAND);
        pCmdUI->Enable(TRUE);
    }
    // DiagramEng (end)
}
```

OnUpdateEditUndo() 函数通过对文档指针调用 GetEditUndoFlag() 获取 CDiagramEngDoc 成员变量“m_iEditUndoFlag”的状态，然后使用指向类 Command-User-Interface 的指针“pCmdUI”调用 Enable()，并传入适当的布尔参数：FALSE 和 TRUE 分别表示禁用和启用 [2]。或者，可以获取主菜单的指针并调用 EnableMenuItem()，传递菜单条目 ID 和标志组合。*

* 虽然使用“pMenu”调用 CheckMenuItem() 也能正常工作，但 Enable() 是使用（类 Command-User-Interface）指针“pCmdUI”调用的。

```cpp
void CDiagramEngView::OnUpdateEditRedo(CCmdUI* pCmdUI)
{
    // TODO: Add your command update UI handler code here
    // DiagramEng (start)
    UINT nID = ID_EDIT_REDO; // menu entry ID
    // Get the correct menu item
    // CMenu *pMenu = AfxGetApp()->GetMainWnd()->GetMenu(); // get the main wnd menu
    // If integer flag indicating whether redo is possible is: (0)
    // disable menu entry, (1) enable menu entry
    if (GetDocument()->GetEditRedoFlag() == 0)
    {
        // pMenu->CheckMenuItem(nID, MF_UNCHECKED | MF_BYCOMMAND);
        // pMenu->EnableMenuItem(nID, MF_GRAYED | MF_BYCOMMAND);
        pCmdUI->Enable(FALSE);
    }
    else
    {
        // pMenu->CheckMenuItem(nID, MF_CHECKED | MF_BYCOMMAND);
        // pMenu->EnableMenuItem(nID, MF_ENABLED | MF_BYCOMMAND);
        pCmdUI->Enable(TRUE);
    }

    // DiagramEng (end)
}
```

OnUpdateEditRedo() 方法的工作方式与 OnUpdateEditUndo() 函数类似：获取“m_iEditRedoFlag”值，并与在类 Command-User-Interface 指针“pCmdUI”上调用的 Enable() 配合使用，以启用或禁用菜单条目。

## 29.4.6 测试编辑操作

现在已向 CDiagramEngDoc、CDiagramEngView 和 CSystemModel 类添加了功能，用户可以尝试连续编辑系统模型（图 29.6），然后执行撤销和重做操作，接着再进行额外编辑，以确定类似于图 29.4 中描述的行为是否一致。

图 29.7 显示了一个表示常微分方程的模型图：如果用户选择带有跟踪设备的图（图 29.7a）并将其移动到调色板上的另一个位置（图 29.7b），然后连续按 Ctrl+Z 撤销移动操作（图 29.7c 至 (j)），则图将逐个元素地重新定位回其原始位置（图 29.7a 和 j），如所示。

![](img/6111abe16905abce988c6281cdf49178_978_0.png)

![](img/6111abe16905abce988c6281cdf49178_978_1.png)

![](img/6111abe16905abce988c6281cdf49178_978_2.png)

![](img/6111abe16905abce988c6281cdf49178_978_3.png)

图 29.6. 所做的连续编辑操作，形成了不同的系统模型（a–d），这些模型可以撤销和重做，对应于图 29.4a。

