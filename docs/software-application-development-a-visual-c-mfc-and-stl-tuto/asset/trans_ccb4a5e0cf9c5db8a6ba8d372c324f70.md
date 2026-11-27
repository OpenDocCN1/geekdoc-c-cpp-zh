
```cpp
#if _MSC_VER > 1000
#pragma once
#endif // _MSC_VER > 1000

#include "Resource.h" // reg. since resources are used to build the dlg. wnd.

// NumericalSolverDialog.h : header file
...

#endif // !defined(AFX_NUMERICALSOLVERDIALOG_H__96D85E00_E756_467A_890C_76B3FF10F3B0__INCLUDED_)
```

## 14.2.7 调用对话框窗口参数输入函数

仿真菜单中的“数值求解器”条目或等效的常用操作工具栏按钮（两者共享相同的 ID，ID_SIM_NUM_SOLVER）可用于调用数值求解器对话框窗口。目前，与共享 ID 关联的事件处理函数 OnSimNumericalSolver() 仅向用户显示一条消息，但不会出现对话框窗口。现在，由于 DlgWndParameterInput() 函数已添加到 CSystemModel 类，因此可以从 CDiagramEngDoc::OnSimNumericalSolver() 函数内部，使用 CDiagramEngDoc 类的 CSystemModel 对象 "m_SystemModel" 来调用它，如以下粗体所示。

```cpp
void CDiagramEngDoc::OnSimNumericalSolver()
{
  // TODO: Add your command handler code here

  // DiagramEng (start)
  //AfxMessageBox("\n CDiagramEngDoc::OnSimNumericalSolver()\n", MB_OK, 0);

  // Transfer values between CNumericalSolverDialog and CSystemModel
  m_SystemModel.DlgWndParameterInput();

  // DiagramEng (end)
}
```

现在，如果开发者构建并运行 DiagramEng 应用程序，用户就可以通过数值求解器对话框，为底层模型更新仿真参数。

## 14.3 删除多个分组项目

上下文菜单中的“删除项目”条目允许用户一次删除一个项目，具体取决于右键单击鼠标以调用菜单时鼠标指针的位置；如果鼠标指针位于块、连接折点或连接头点上，则将分别删除块、折点或连接对象。但是，要删除多个项目，必须先选择项目，然后执行删除对象操作。可以使用 CRectTracker 对象在边界矩形（或橡皮筋）内围住或分组一组项目，然后可以从“编辑”或“上下文”菜单中选择相应条目来删除被围住的项目；此菜单条目可称为“删除分组项目”，表示应先使用边界矩形对项目进行分组，然后再删除。实现多个或分组项目删除的一般步骤如下，具体步骤将在后面给出：

- 1. 更改“编辑”菜单条目的名称。
- 2. 向上下文菜单添加“删除分组项目”条目。
- 3. 添加一个事件处理函数来删除分组项目。

### 14.3.1 更改“编辑”菜单条目的名称

调用 ClassWizard，将类名设置为 CDiagramEngDoc，对象 ID 设置为 ID_EDIT_DELETE。从消息列表中选择 COMMAND，然后选择“删除函数”以删除现有函数与 COMMAND 事件消息的关联。此外，按指示手动删除 CDiagramEngDoc::OnEditDelete() 函数。选择 IDR_CHILDMENU 资源并更改“删除”条目的属性，如表 14.4 所示。

### 14.3.2 向上下文菜单添加“删除分组项目”条目

选择 IDR_CONTEXTMENU 资源，在“删除项目”条目下方添加一个新菜单条目，用于删除一组分组项目，属性如表 14.5 所示。

### 14.3.3 添加一个事件处理函数来删除分组项目

现在需要为上下文菜单上的新“删除分组项目”条目添加一个事件处理函数。调用 ClassWizard，选择 CDiagramEngDoc 作为类，并将 ID_EDIT_DELETE_GROUPED_ITEMS 选择为对象 ID。为 COMMAND 事件消息添加一个名为 OnEditDeleteGroupedItems() 的事件处理函数，并按如下进行编辑。

```cpp
void CDiagramEngDoc::OnEditDeleteGroupedItems()
{
    // TODO: Add your command handler code here
    int intersected = 0;
    int intersected_head = 0;
    int intersected_tail = 0;
    double blk_width;
    double delta = 0.25*m_dDeltaLength;
    CPoint bend_pt;
    CPoint blk_posn;
    CPoint head_pt;
    CPoint tail_pt;
    CRectTracker temp_tracker;
    list<CBlock*> dBlk_list = GetSystemModel().GetBlockList();
    list<CBlock*>::iterator it_blk;
```

表 14.4
基于子框架的菜单项、ID、标题、提示（状态栏和工具提示）及设置

| 菜单项 | 属性 | 设置 |
|---|---|---|
| 编辑/删除分组项目 | ID | ID_EDIT_DELETE_GROUPED_ITEMS |
| | 标题 | 删除 &分组项目 |
| | 提示 | 删除矩形内的项目\n删除分组项目 |

表 14.5
上下文菜单项、ID、标题和提示（状态栏和工具提示）

| 菜单项 | ID | 标题 | 提示 |
|---|---|---|---|
| 删除分组项目 | ID_EDIT_DELETE_GROUPED_ITEMS | 删除 &分组项目 | 删除矩形内的项目\n删除分组项目 |

```cpp
list<CCConnection*>::iterator it_con;
list<CCConnection*> &con_list = GetSystemModel().GetConnectionList();
list<CCPoint>::iterator it_pt;

// -- IF A RUBBER BAND HAS BEEN CREATED
if(m_iRubberBandCreated == 1)
{
    // Create a temp tracker since m_RectTracker will have its coords
    updated when the rubber band is moved.
    temp_tracker = m_RectTracker;

    // -- ITERATE THROUGH BLOCKS
    it_blk = blk_list.begin();
    while(it_blk != blk_list.end())
    {
        // Get block properties
        blk_posn = (*it_blk)->GetBlockPosition();
        blk_width = (*it_blk)->GetBlockShape().GetBlockWidth();

        // Determine if item lies within rubber band
        intersected = DetermineCurrentAndIntersectRects
        (temp_tracker, blk_posn, (blk_width*0.5));
        if(intersected)
        {
            // Delete block
            delete *it_blk; // delete actual block pointed to by it_blk
            it_blk = blk_list.erase(it_blk); // delete element at
            offset it_blk in list (that held the block)
        }
        else // only increment the iterator if there were no
        intersection
        {
            it_blk++;
        }
    }// end for it_blk

    // -- ITERATE THROUGH ALL CONNECTIONS (of this model)
    it_con = con_list.begin();
    while(it_con != con_list.end())
    {
        // -- ITERATE THROUGH ALL BEND POINTS FOR THIS CONNECTION
        list<CCPoint> &bend_pts_list = (*it_con)->GetConnectionBendPointsList();

        it_pt = bend_pts_list.begin();
        while(it_pt != bend_pts_list.end())
        {
            // BEND POINT
            bend_pt = *it_pt;

            // Determine if item lies within rubber band
            intersected = DetermineCurrentAndIntersectRects
            (temp_tracker, bend_pt, delta);
            if(intersected)
            {
                // Unsnap any tail points connected to this bend point prior to delete bend point
                DisconnectTailPointFromBendPoint(&(*it_pt));
                // pass address of the bend_pt
                // Delete element at offset it_pt in list (that held the bend pt)
                it_pt = bend_pts_list.erase(it_pt);
            }
            else
            {
                it_pt++;
            }// end for it_pt
        }
        // -- DELETE WHOLE CONNECTION OBJECT
        // -- Get Tail Point
        tail_pt = (*it_con)->GetConnectionPointTail();
        // Determine if item lies within rubber band
        intersected_tail = DetermineCurrentAndIntersectRects
        (temp_tracker, tail_pt, delta);
        // -- Get Head Point
        head_pt = (*it_con)->GetConnectionPointHead();
        // Determine if item lies within rubber band
        intersected_head = DetermineCurrentAndIntersectRects
        (temp_tracker, head_pt, delta);
        // -- Check if head or tail points circumscribed: if delete whole connection
        if (intersected_tail || intersected_head)
        {
            // Disconnect all tail points from all the bend points on this connection.
            DisconnectTailPointsFromBendPoints(*it_con);
            // Delete connection
            delete *it_con; // delete actual connection pointed to by it_con
            it_con = con_list.erase(it_con); // delete element at offset it_con in list (that held the connection)
        }
        else
        {
            it_con++;
        }// end for it_con
    }
    // Reset member vars.
    m_iRubberBandCreated = 0; // end the rubber band state
    SetKeyFlagTrack(0); // reset the key-based track flag since tracking aborted
    // Set flags
    SetModifiedFlag(TRUE); // set the doc. as having been modified to prompt user to save
    UpdateAllViews(NULL); // indicate that sys. should redraw.
}// end if m_iRubberBandCreated
}
```

