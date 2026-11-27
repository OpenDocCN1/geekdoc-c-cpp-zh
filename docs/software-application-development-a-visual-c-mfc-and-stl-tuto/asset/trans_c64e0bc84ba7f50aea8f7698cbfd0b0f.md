

开发者会注意到，缩放因子“scale_factor”首先被设置，然后用于缩放 CDiagramEngDoc 类的“m_dDeltaLength”变量，再将其传递给 CSystemModel 类的 ScaleSystemModel() 函数。因此，向 CDiagramEngDoc 类添加一个公共成员函数，原型如下，void CDiagramEngDoc::SetDeltaLength(double length)，并按所示进行编辑。

```cpp
void CDiagramEngDoc::SetDeltaLength(double length)
{
	m_dDeltaLength = length;
}
```

### 28.8.2 向 CSystemModel 类添加 ScaleSystemModel() 函数

前面所示的 OnViewZoomIn() 和 OnViewZoomOut() 函数中会调用对系统模型进行缩放的操作。因此，向 CSystemModel 类添加一个公共成员函数，原型如下，void CSystemModel::ScaleSystemModel(double scale_factor)，并按如下进行编辑。

```cpp
void CSystemModel::ScaleSystemModel(double scale_factor)
{
	double height;
	double width;
	CPoint ptBend;
	CPoint ptBlk;
	CPoint ptHead;
	CPoint ptTail;
	list<CBlock*>::iterator it_blk;
	list<CConnection*>::iterator it_con;
	list<CPoint*>::iterator it_pt;

	// Note: order of operations is important to ensure that items remain connected.
	// Connection end points if attached should remain attached.
	// Block ports should scale correctly with block scaling.

	// SCALE CONNECTION-RELATED VARS
	for (it_con = m_lstConnection.begin(); it_con != m_lstConnection.end(); it_con++)
	{
		// Bend points
		list<CPoint*>& lstBendPts = (*it_con)->GetConnectionBendPointsList();
		for (it_pt = lstBendPts.begin(); it_pt != lstBendPts.end(); it_pt++)
		{
			ptBend = (*it_pt);
			ptBend.x = scale_factor*ptBend.x;
			ptBend.y = scale_factor*ptBend.y;
			(*it_pt) = ptBend;
			UpdateConnectionTailToBendPoint(&(*it_pt));
			// Update any tail pt connected to bend pt.
		}

		// Head point - scale if head point not connected to an input port
		ptHead = (*it_con)->GetConnectionPointHead();
		if ((*it_con)->GetRefToPort() == NULL)
		{
			ptHead.x = scale_factor*ptHead.x;
			ptHead.y = scale_factor*ptHead.y;
			(*it_con)->SetConnectionPointHead(ptHead);
		}

		// Tail point - scale if tail point not connected to an output
		// port or bend point
		ptTail = (*it_con)->GetConnectionPointTail();
		if (((*it_con)->GetRefFromPort() == NULL) && ((*it_con)->GetRefFromPoint() == NULL))
		{
			ptTail.x = scale_factor*ptTail.x;
			ptTail.y = scale_factor*ptTail.y;
			(*it_con)->SetConnectionPointTail(ptTail);
		}
	}

	// SCALE BLOCK-RELATED VARS
	for (it_blk = m_lstBlock.begin(); it_blk != m_lstBlock.end(); it_blk++)
	{
		// Block width
		width = (*it_blk)->GetBlockShape()->GetBlockWidth();
		width = scale_factor*width;
		(*it_blk)->GetBlockShape()->SetBlockWidth(width);
		// Block height
		height = (*it_blk)->GetBlockShape()->GetBlockHeight();
		height = scale_factor*height;
		(*it_blk)->GetBlockShape()->SetBlockHeight(height);
		// Block posn
		ptBlk = (*it_blk)->GetBlockPosition();
		ptBlk.x = scale_factor*ptBlk.x;
		ptBlk.y = scale_factor*ptBlk.y;
		(*it_blk)->SetBlockPosition(ptBlk);
	}
}
```

ScaleSystemModel() 函数仅遍历连接和块的列表并缩放相关变量。对于连接，会检索折点列表“m_lstBendPts”，并在缩放折点之前更新任何连接的尾点（UpdateConnectionPointTailToBendPoint()），以保持连接。如果头点未连接到块输入端口（GetRefToPort()），则对其进行缩放；如果尾点未连接到块输出端口（GetRefFromPort()）或不源自折点（GetRefFromPoint()），则也对其进行缩放。对于块，首先缩放块宽度和高度，然后是块位置。现在，在视图中放大或缩小时，图表分别增大和减小，如图 28.6 所示。

### 28.8.3 重置默认模型几何

最后，为了将“m_dDeltaLength”的默认大小恢复到 CDiagramEngDoc 构造函数中指定的值，并相应地重新缩放整个模型图表，需要向 CDiagramEngDoc 类添加一个新的公共成员函数，原型如下：void CDiagramEngDoc::ResetDefaultGeometry(void)。按所示编辑该函数，以根据默认值（50.0）和“m_dDeltaLength”的当前值确定缩放因子，并调用 ScaleSystemModel() 来重置所有图表实体组件。

![](img/6111abe16905abce988c6281cdf49178_920_0.png)

![](img/6111abe16905abce988c6281cdf49178_920_1.png)

**图 28.6** 放大和缩小表示常微分方程的图表：(a) 放大会增大图表大小，(b) 缩小会减小图表大小。

```cpp
void CDiagramEngDoc::ResetDefaultGeometry()
{
    double scale_factor;

    // Divide the original Constructor initialized value by the current
    // value of m_dDeltaLength
    if (m_dDeltaLength != 0)
    {
        scale_factor = 50.0/m_dDeltaLength; // 50.0 is the default value
                                            // of m_dDeltaLength
    }
    else
    {
        scale_factor = 1.0;
        AfxMessageBox("\n CDiagramEngDoc::ResetDefaultGeometry() : scaling error.\n", MB_OK, 0);
    }
    // Reset m_dDeltaLength to the constructor initialized value
    m_dDeltaLength = 50.0;
    // Scale the current diagram
    GetSystemModel().ScaleSystemModel(scale_factor);
    // Invalidate the client area to force a redraw on the next WM_PAINT message.
    UpdateAllViews(NULL); // indicate that sys. should redraw.
    SetModifiedFlag(TRUE); // mark the document as having been modified
}
```

该函数可以通过“视图”菜单项显式调用，也可以在序列化之前通过 CDiagramEngDoc::OnFileSave() 和 CDiagramEngDoc::OnFileSaveAs() 函数间接调用。表 28.2 显示了应放置在“视图”菜单“缩小”项下方的附加条目及其属性和设置。

向 CDiagramEngView 类添加一个事件处理函数，用于处理与 ID_VIEW_RESET_DIAGRAM 菜单项关联的 COMMAND 事件消息，并按以下所示进行编辑，以便在 GetDocument() 返回的指向 CDiagramEngDoc 的指针上调用 ResetDefaultGeometry()。

```cpp
void CDiagramEngView::OnViewResetDiagram()
{
    // TODO: Add your command handler code here
    // DiagramEng (start)
    // Reset the default model diagram geometry
    GetDocument()->ResetDefaultGeometry();
    // DiagramEng (end)
}
```

不过，应提醒开发者，由于 CPoint 参数涉及整数坐标值，并且多次放大和缩小操作会使用 double 类型的缩放因子来缩放图表实体，因此必然会导致精度损失，原始图表几何可能无法通过重置操作完美恢复。

此外，在任何序列化之前，图表都可以重新缩放到其基于默认“m_dDeltaLength”的几何。这样做是为了在恢复先前保存的图表并向其中添加新图表实体时，调色板上的所有块和连接都具有默认的统一大小。因此，扩展 CDiagramEngDoc 类的 OnFileSave() 和 OnFileSaveAs()

### 表 28.2 菜单项对象、ID、标题、提示和设置

| 对象 | ID | 属性 | 设置 |
| :--- | :--- | :--- | :--- |
| 视图/重置图表 | ID_VIEW_RESET_DIAGRAM | | |
| | | 标题 | R&重置图表 |
| | | 提示：状态栏和工具提示 | 将图表重置为默认比例\n重置图表 |

以下所示的 CDiagramEngDoc 类函数（以粗体显示），以便在序列化之前调用 ResetDefaultGeometry()。

```cpp
void CDiagramEngDoc::OnFileSave()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)

    // check whether document has been modified: non-zero => modified,
    // zero => not modified
    if (IsModified())
    {
        // Reset default geometry as a result of zooming in/out
        ResetDefaultGeometry();

        // Check whether a file path already exists
        if (m_strFilePath == "")
        {
            OnFileSaveAs();
        }
        else
        {
            WriteDiagramEngDataToFile(m_strFilePath, 0); // 0 implies
            // overwrite warning will not appear
        }
    }
} // DiagramEng (end)
```

```cpp
void CDiagramEngDoc::OnFileSaveAs()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    BOOL dlgType = FALSE; // TRUE => File Open dlg, FALSE => File
    Save dlg

    CString strDefExt = ".txt"; // default file extension
    CString strFileName = "model_data.txt"; // file name
    CString strFilter = "All Files (*.*)|*.*|Plain Text (*.txt)|*.txt|| ";
    // string pairs specifying filters for file list box
    DWORD dwFlags = OFN_ENABLESIZING | OFN_HIDEREADONLY;
    // customization flags

    // Create a CFileDialog wnd
    CFileDialog dlgFile(dlgType, strDefExt, strFileName, dwFlags,
        strFilter, NULL);

    if (dlgFile.DoModal() == IDOK)
    {
        // Reset default geometry as a result of zooming in/out
        ResetDefaultGeometry();
        m_strFilePath = dlgFile.GetPathName(); // get the file path
        // and name
        SetTitle(m_strFilePath); // set the title of the current doc
        WriteDiagramEngDataToFile(m_strFilePath, 1); // 1 implies
        // overwrite warning will appear
    }
} // DiagramEng (end)
```

