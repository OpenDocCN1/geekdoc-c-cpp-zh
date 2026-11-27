

![](img/6111abe16905abce988c6281cdf49178_932_0.png)

图 29.1 通过从“编辑”菜单中选择“全选”，自动选择完整图表，如灰色矩形所示。

操作工具栏，全选操作的状态（如果处于活动状态）需要重置。因此，将显示为粗体的代码添加到 CDiagramEngDoc::OnInitTrackMultipleItems() 函数中，以便在随后通过 CDiagramEngDoc::TrackItem() 执行任何图表实体移动之前关闭全选状态。

```
void CDiagramEngDoc::OnInitTrackMultipleItems()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    int key_flag = 1; // 0 => can't call TrackMultipleItems(),
    // => can call TrackMultipleItems.

    // Reset select-all action
    ResetSelectAll();

    // Set the m_iKeyFlagTrack member variable using SetKeyFlagTrack(1)
    SetKeyFlagTrack(key_flag);
    // DiagramEng (end)
}
```

现在，如果用户运行应用程序并从“编辑”菜单中选择“全选”，则将如图 29.1 所示选择整个图表。如果用户执行左键按下事件或选择“跟踪多个项目”按钮，则全选状态将被停用。

## 29.3 剪切、复制和粘贴

剪切、复制和粘贴操作允许用户通过使用剪贴板对象来编辑系统模型图，该剪贴板对象具有一个块和连接列表，用于存储所选图表实体。为了复制块和连接，需要为以下类（按字母顺序）向项目添加拷贝构造函数和相关访问器方法：CBlock、CBlockShape、CConnection 和 CPort，以及所有基于 CBlock 的派生类。此外，基于 CDiagramEngDoc 的事件处理程序函数 OnEditCut()、OnEditCopy() 和 OnEditPaste() 需要与其相应的对象 ID 关联，以执行编辑操作。向项目添加基于编辑的功能的一般步骤如下所示，具体细节将在后面介绍：

- 1. 添加基于 CDiagramEngDoc 的事件处理程序函数。
- 2. 添加 CClipboard 类声明和定义。
- 3. 添加类拷贝构造函数和相关方法。

### 29.3.1 添加基于 CDiagramEngDoc 的事件处理程序函数

“编辑”菜单中的“剪切”、“复制”和“粘贴”条目当前没有与其对象 ID 关联的事件处理程序函数：表 29.1 显示了为这些操作要添加的相应对象、属性、设置和函数。因此，使用类向导为 CDiagramEngDoc 类添加分别对应 ID_EDIT_CUT、ID_EDIT_COPY 和 ID_EDIT_PASTE 对象 ID 的 OnEditCut()、OnEditCopy() 和 OnEditPaste() 事件处理程序函数，并按所示编辑这些函数。它们的原型如下。

- 1. void CDiagramEngDoc::OnEditCut(void)
- 2. void CDiagramEngDoc::OnEditCopy(void)
- 3. void CDiagramEngDoc::OnEditPaste(void)

```
void CDiagramEngDoc::OnEditCut()
{
  // TODO: Add your command handler code here
  // DiagramEng (start)
  int intersected = 0;
  int intersected_head = 0;
  int intersected_tail = 0;
  double delta_width;
  double delta_height = 0.25*m_deltaLength;
  //CBlock *pBlock = NULL;
  //CConnection *pCon = NULL;
  CPoint head_pos;
  CPoint head_pt;
  CPoint tail_pt;
  CRectTracker temp_tracker;
  list<CBlock*>& blk_list = m_SystemModel.GetBlockList();
  //list<CBlock*>& blk_list_cb = m_Clipboard.GetBlockList();
  list<CBlock*>::iterator it_blk;
  list<CConnection*>& con_list = m_SystemModel.GetConnectionList();
  //list<CConnection*>& con_list_cb = m_Clipboard.GetConnectionList();
  list<CConnection*>::iterator it_con;
  // -- IF A RUBBER BAND HAS BEEN CREATED
  if(m_iRubberBandCreated == 1)
  {
    // Create a temp tracker since m_RectTracker will have its coords updated when the rubber band is moved.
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
        // COPY BLOCK TO CLIPBOARD BLOCK LIST
        //pblock = (*it_blk)->CopyBlockData();
        //blk_list_cb.push_back(pBlock);

        // Delete Output Block View
        DeleteOutputBlockView(*it_blk);

        // Delete block
        delete *it_blk;    // delete block pointed to by it_blk
        it_blk = blk_list.erase(it_blk); // delete element at
            // offset it_blk in list (that held the block)
      }
      else // only increment the iterator if there were no
          intersection
      {
        it_blk++;
      }// end for it_blk
    }

    // -- ITERATE THROUGH ALL CONNECTIONS (of this model)
    it_con = con_list.begin();
    while(it_con != con_list.end())
    {
        // -- CHECK HEAD OR TAIL POINT SELECTED (denoting connection
        // selection)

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

        // -- Check if head or tail points circumscribed
        if(intersected_tail || intersected_head)
        {
            // COPY CONNECTION TO CLIPBOARD CONNECTION LIST
            //pcon = new CConnection(**it_con);
            //con_list_cb.push_back(pCon);

            // Disconnect all tail points from all the bend points on
            // this connection.
            DisconnectTailPointsFromBendPoints(*it_con);
            // Delete connection
            delete *it_con; // delete actual connection pointed to
                by it_con

            it_con = con_list.erase(it_con); // delete element at
                offset it_con in list (that held the connection)
        }
        else
        it_con++;
    }// end for it_con

    // Reset member vars.
    m_iRubberBandCreated = 0; // end the rubber band state
    SetKeyFlagTrack(0); // reset the key-based track flag since
        tracking aborted

    // Set flags
    SetModifiedFlag(TRUE); // set the doc. as having been modified
        to prompt user to save
    UpdateAllViews(NULL); // indicate that sys. should redraw.
  }// end if m_iRubberBandCreated

  // DiagramEng (end)
}
```

CDiagramEngDoc::OnEditCut() 方法的工作方式与同类的 OnEditDeleteGroupedItems() 函数类似：遍历块和连接列表，如果它们位于跟踪矩形内（DetermineCurrentAndIntersectRects()），则可以将其从系统模型中剪切并复制到待添加的剪贴板中。已注释掉的行（显示为粗体）将在向项目添加剪贴板和拷贝构造函数功能后取消注释。

CopyBlockData() 函数在指向 CBlock 的指针 "pBlock" 上调用，并根据指针的派生运行时类型，将调用此方法的正确 CBlock 派生类版本以启动块拷贝构造（稍后添加）。

连接也通过在基于连接的 for 循环中调用 CConnection 拷贝构造函数来进行拷贝构造。基于连接的迭代器 "it_con" 会被解引用两次：第一次以访问指向 CConnection 的指针，第二次以访问 CConnection 对象，然后该对象用于 CConnection 拷贝构造（稍后添加）。

```
void CDiagramEngDoc::OnEditCopy()
{
// TODO: Add your command handler code here
// DiagramEng (start)
int intersected = 0;
int intersected_head = 0;
int intersected_tail = 0;
double blk_width;
double delta = 0.25*m_dDeltaLength;
//CBlock *pBlock = NULL;
//CConnection *pCon = NULL;
CPoint blk_posn;
CPoint head_pt;
CPoint tail_pt;
CRectTracker temp_tracker;
list<CBlock*> &blk_list = m_SystemModel.GetBlockList();
// list<CBlock*> &blk_list_cb = m_Clipboard.GetBlockList();
```

