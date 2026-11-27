

![](img/6111abe16905abce988c6281cdf49178_339_0.png)

## 图 12.4 显示带有初始目录标签值的 Tree View 控件的 Tree Dialog 窗口：(a) 根 DiagramEng Blocks 目录，(b) 块组，以及 (c) 特定可用块。

## 表 12.4 Tree View 控件的四个（合并）位图图像的位图属性和设置

| 对象 | 属性 | 设置 | 图标 |
| :--- | :--- | :--- | :--- |
| 位图 | ID: | IDB_BITMAP_TREE | [图标] |
| | 文件名： | res\\bitmap_tbmp | |
| | 宽度： | 64 | |
| | 高度： | 16 | |
| | 颜色： | 16 | |

- 3. 在编辑器区域并排绘制四个图标：(1) 关闭的文件夹，(2) 带阴影的文件夹，(3) 未选中的复选框，以及 (4) 选中的复选框，如图 12.5 所示。使用 IDR_MAINFRAME 工具栏资源中提供的 16 × 16 像素图标作为绘制指南，注意每个图标均需控制在 16 × 16 像素的限制内。

- 4. 向 CTreeDialog 类添加一个类型为 CImageList、名为 "m_TreeImageList" 的私有成员变量。

![](img/6111abe16905abce988c6281cdf49178_339_1.png)

## 图 12.5 编辑器区域中显示的 Tree View 控件节点叶项的示例图标：每个图标的大小为 16 × 16 像素；因此，位图属性的总宽度为 64 像素（如表 12.4 所示）。

- 5. 通过在 InitTreeControl() 函数中对该对象调用 Create() 来完成 CImageList 对象的创建，即 "m_TreeImageList.Create(IDB_BITMAP_TREE, width, n_images, RGB(255, 255, 255))"；如以下代码所示。

- 6. 使用“normal”标志 TVSIL_NORMAL 设置图像列表，该标志包含 Tree View 控件的选中和未选中图像图标，即 "m_TreeDialog.SetImageList(&m_TreeImageList, TVSIL_NORMAL)"。

- 7. 最后，使用 InsertItem() 函数插入包括其关联图像在内的树节点标识符，如以下代码所示。

```
void CTreeDialog::InitTreeControl()
{
  // DiagramEng (start)
  int icon_flag = 1; // flag indicating whether tree has image icons
        associated with it (0) no, (1) yes.
  int i_selected; // index of the selected image in the image list
  int i_unselected; // index of the unselected image in the image list
  int n_images = 4; // no. of images contained side-by-side in the
        bitmap resource.
  int width = 16; // width (and height) of the square sub-image in
        the bitmap resource
  HTREEITEM hInsertAfter = TVI_LAST; // handle of item after which new
        item should be inserted.
  CString sMsg; // main msg string
  UINT nType = MB_OK; // style of msg. box
  UINT nDHelp = 0; // help context ID for the msg.

  // Print a msg.
  sMsg.Format("\\n CTreeDialog::InitTreeControl()\\n");
  AfxMessageBox(sMsg, nType, nDHelp);

  // Tree label vars - Blocks level
  HTREEITEM hBlocks;
  HTREEITEM hContinuousBlocks;
  HTREEITEM hMathOperationsBlocks;
  HTREEITEM hSinkBlocks;
  HTREEITEM hSourceBlocks;
  HTREEITEM hSubsystemBlocks;

  // Tree label vars - ContinuousBlocks level
  HTREEITEM hDerivativeBlock;
  HTREEITEM hIntegratorBlock;
  HTREEITEM hTransferFnBlock;

  // Tree label vars - MathOperationsBlocks level
  HTREEITEM hDivideBlock;
  HTREEITEM hGainBlock;
  HTREEITEM hSumBlock;

  // Tree label vars - SinkBlocks level
  HTREEITEM hOutputBlock;
  //HTREEITEM hSubsystemOutBlock; // defined under SubsystemBlocks

  // Tree label vars - SourceBlocks level
  HTREEITEM hConstantBlock;
  HTREEITEM hLinearFnBlock;
  HTREEITEM hSignalGeneratorBlock;
  //HTREEITEM hSubsystemInBlock; // defined under SubsystemBlocks

  // Tree label vars - SubsystemBlocks level
  HTREEITEM hSubsystemBlock;
  HTREEITEM hSubsystemInBlock;
  HTREEITEM hSubsystemOutBlock;

  // Display Tree with/without icons.
  if (icon_flag == 0)
  {
      // Specification of vars - Blocks level
      hBlocks = m_TreeCtrl.InsertItem("DiagramEng Blocks", TVI_ROOT);
      hContinuousBlocks = m_TreeCtrl.InsertItem("ContinuousBlocks",
      hBlocks);
      hMathOperationsBlocks = m_TreeCtrl.InsertItem("MathOperationsBlocks", hBlocks);
      hSinkBlocks = m_TreeCtrl.InsertItem("SinkBlocks", hBlocks);
      hSourceBlocks = m_TreeCtrl.InsertItem("SourceBlocks", hBlocks);
      hSubsystemBlocks = m_TreeCtrl.InsertItem("SubsystemBlocks",
      hBlocks);

      // Specification of vars - ContinuousBlocks level
      // hContinuousBlocks = m_TreeCtrl.InsertItem("ContinuousBlocks",
      TVI_ROOT);
      hDerivativeBlock = m_TreeCtrl.InsertItem("DerivativeBlock",
      hContinuousBlocks);
      hIntegratorBlock = m_TreeCtrl.InsertItem("IntegratorBlock",
      hContinuousBlocks);
      hTransferFnBlock = m_TreeCtrl.InsertItem("TransferFnBlock",
      hContinuousBlocks);

      // Specification of vars - MathOperationsBlocks level
      // hMathOperationsBlocks = m_TreeCtrl.InsertItem("MathOperations
      Blocks", TVI_ROOT);
      hDivideBlock = m_TreeCtrl.InsertItem("DivideBlock",
      hMathOperationsBlocks);
      hGainBlock = m_TreeCtrl.InsertItem("GainBlock",
      hMathOperationsBlocks);
      hSumBlock = m_TreeCtrl.InsertItem("SumBlock",
      hMathOperationsBlocks);

      // Specification of vars - SinkBlocks level
      // hSinkBlocks = m_TreeCtrl.InsertItem("SinkBlocks", TVI_ROOT);
      hOutputBlock = m_TreeCtrl.InsertItem("OutputBlock", hSinkBlocks);
      hSubsystemOutBlock = m_TreeCtrl.InsertItem("SubsystemOutBlock",
      hSinkBlocks);

      // Specification of vars - SourceBlocks level
      hSourceBlocks = m_TreeCtrl.InsertItem("SourceBlocks", TVI_ROOT);
      hConstantBlock = m_TreeCtrl.InsertItem("ConstantBlock",
      hSourceBlocks);
      hLinearFnBlock = m_TreeCtrl.InsertItem("LinearFnBlock",
      hSourceBlocks);
      hSignalGeneratorBlock = m_TreeCtrl.InsertItem("SignalGeneratorBlock", hSourceBlocks);
      hSubsystemInBlock = m_TreeCtrl.InsertItem("SubsystemInBlock",
      hSourceBlocks);

      // Specification of vars - SubsystemBlocks level
      // hSubsystemBlocks = m_TreeCtrl.InsertItem("SubsystemBlocks",
      TVI_ROOT);
  }
  hSubsystemBlock = m_TreeCtrl.InsertItem("SubsystemBlock",
  	hSubsystemBlocks);
  hSubsystemInBlock = m_TreeCtrl.InsertItem("SubsystemInBlock",
  	hSubsystemBlocks);
  hSubsystemOutBlock = m_TreeCtrl.InsertItem("SubsystemOutBlock",
  	hSubsystemBlocks);
  }
  else
  {
  // -- Create the Image List
  m_TreeImageList.Create(IDB_BITMAP_TREE, width, n_images,
  	RGB(255,255,255));

  // -- Set the Selection List
  // TVSIL_NORMAL = sets the normal image list for unselected
  // (image 1) and selected (image 2) node items.
  // TVSIL_STATE = sets the state image list for Tree View items in
  // a particular user-defined state
  m_TreeCtrl.SetImageList(&m_TreeImageList, TVSIL_NORMAL);
  //m_TreeCtrl.SetImageList(&m_TreeImageList, TVSIL_STATE);

  // -- Specification of vars - Blocks level
  // Prototype: HTREEITEM InsertItem(UINT nMask, LPCTSTR
  lpszItem, int nImage, int nSelectedImage, UINT nState, UINT
  nStateMask, LPARAM lParam, HTREEITEM hParent, HTREEITEM
  hInsertAfter );

  // Choose which image to display for the parent node, based on
  // whether the parent's child nodes are expanded
  i_unselected = 0;
  i_selected = 1;
  hBlocks = m_TreeCtrl.InsertItem("DiagramEng Blocks", i_unselected,
  	i_selected, TVI_ROOT);
  //hBlocks = m_TreeCtrl.InsertItem(TVIF_STATE | TVIF_TEXT |
  TVIF_IMAGE, "DiagramEng Blocks", i_unselected, i_selected,
  TVIS_EXPANDED, TVIS_STATEIMAGEMASK, 0, TVI_ROOT,
  hInsertAfter);
  //hBlocks = m_TreeCtrl.InsertItem(TVIF_TEXT, "DiagramEng Blocks",
  i_unselected, i_selected, TVIS_EXPANDED, TVIS_STATEIMAGEMASK,
  0, TVI_ROOT, hInsertAfter);
  hContinuousBlocks = m_TreeCtrl.InsertItem("ContinuousBlocks",
  	i_unselected, i_selected, hBlocks, hInsertAfter);
  hMathOperationsBlocks = m_TreeCtrl.InsertItem("MathOperationsBlocks",
  	i_unselected, i_selected, hBlocks, hInsertAfter);
  hSinkBlocks = m_TreeCtrl.InsertItem("SinkBlocks", i_unselected,
  	i_selected, hBlocks, hInsertAfter);
  hSourceBlocks = m_TreeCtrl.InsertItem("SourceBlocks",
  	i_unselected, i_selected, hBlocks, hInsertAfter);
  hSubsystemBlocks = m_TreeCtrl.InsertItem("SubsystemBlocks",
  	i_unselected, i_selected, hBlocks, hInsertAfter);

  // Specification of vars - ContinuousBlocks level
  i_unselected = 2;
  i_selected = 3;
  //hContinuousBlocks = m_TreeCtrl.InsertItem("ContinuousBlocks",
  TVI_ROOT);
  hDerivativeBlock = m_TreeCtrl.InsertItem("DerivativeBlock",
  	i_unselected, i_selected, hContinuousBlocks, hInsertAfter);
}
```

