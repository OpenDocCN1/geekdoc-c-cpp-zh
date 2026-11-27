

开发者应该已经注意到在指向 CDiagramEngDoc 的指针 "pDoc" 上调用了 ConstructBlock()。因此，向 CDiagramEngDoc 类添加一个公共成员函数，原型为 int CDiagramEngDoc::ConstructBlock(EBlockType e_block_type)，并按以下所示对其进行编辑，以使用 switch 语句调用相应的块构造函数。目前，尚未实际构建任何块（调用已被注释掉），但这将在后续章节中完成。

```
int CDiagramEngDoc::ConstructBlock(EBlockType e_block_type)
{
    // General ConstructBlock() fn which calls specific block
    // construction fns.
    CString sMsg; // string to be displayed
    UINT nType = MB_OK; // style of msg. box
    UINT nIDhelp = 0; // help context ID for the msg.

    // -- Display a msg. box
    sMsg.Format("\n CDiagramEngDoc::ConstructBlock() \\n\\n");
    AfxMessageBox(sMsg, nType, nIDhelp);

    // -- Filter out the appro. partic. block construction fn. to be called
    switch(e_block_type)
    {
    case eConstBlock:
        //ConstructConstantBlock();
        break;

    case eDerivativeBlock:
        //ConstructDerivativeBlock();
        break;

    case eDivideBlock:
        //ConstructDivideBlock();
        break;

    case eGainBlock:
        //ConstructGainBlock();
        break;

    case eIntegratorBlock:
        //ConstructIntegratorBlock();
        break;

    case eLinearFnBlock:
        //ConstructLinearFnBlock();
        break;

    case eOutputBlock:
        //ConstructOutputBlock();
        break;

    case eSignalGenBlock:
        //ConstructSignalGeneratorBlock();
        break;

    case eSubsysBlock:
        //ConstructSubsystemBlock();
        break;

    case eSubsysInBlock:
        //ConstructSubsystemInBlock();
        break;

    case eSubsysOutBlock:
        //ConstructSubsystemOutBlock();
        break;

    case eSumBlock:
        //ConstructSumBlock();
        break;

    case eTransferFnBlock:
        //ConstructTransferFnBlock();
        break;

    default:
        // Inform user of switch default
        sMsg.Format("\n CDiagramEngDoc::ConstructBlock(): switch default\n\r");
        AfxMessageBox(sMsg, nType, nIDhelp);
        break;

    return 0; // return int for error checking
    }
}
```

最后，在先前给出的 CBlockLibDlg::OnBlocklibdlgBtnAddallblocks() 函数中，通过指向 CDiagramEngDoc 的指针 "pDoc" 调用 CDiagramEngDoc::ConstructBlock()。现在，View 类函数 CDiagramEngView::GetDocument() 返回一个指向 CDiagramEngDoc 的指针，但不幸的是，这无法从 CBlockLibDlg 函数 OnBlocklibdlgBtnAddallblocks() 内部调用。因此，需要手动插入一个新的全局函数来返回指向 CDiagramEngDoc 的指针，以类似于 View 类版本 CDiagramEngView::GetDocument() 的方式获取活动文档的指针。因此，执行以下操作：

- 1. 在 "DiagramEngDoc.h" 头文件的 CDiagramEngDoc 类定义之后添加一个新的函数原型：CDiagramEngDoc* GetDocumentGlobalFn(void)。
- 2. 将实际函数放在 "DiagramEngDoc.cpp" 源文件中，位于 ConstructBlock() 函数之后，如下所示。

```
CDiagramEngDoc* CDiagramLibGlobalFn::GetDocumentGlobalFn(void)
{
    // Get a pointer to the main frame window
    CMDIFrameWnd *pFrame = (CMDIFrameWnd*)AfxGetApp()->m_pMainWnd;

    // Get the active MDI child window.
    CMDIChildWnd *pChild = (CMDIChildWnd*)pFrame->GetActiveFrame();

    // Get the active document associated with the active child window
    CDiagramEngDoc *pDoc = (CDiagramEngDoc*)pChild->GetActiveDocument();

    // Return the pdoc
    if(pDoc != NULL)
        return pDoc;

    // If pDoc == NULL then it would have already been returned, otherwise return NULL.
    return NULL;
}
```

GetDocumentGlobalFn() 返回活动文档的地址，该文档包含系统模型的完整数据结构，包括其块列表和连接。第一行获取主框架窗口的指针，并将其赋给指向 CMDIFrameWnd 的指针 "pFrame"。然后，使用此指针，通过调用 GetActiveFrame() 获取指向活动 MDI 子窗口的指针 "pChild"。接着，使用 "pChild" 指针并调用 GetActiveDocument() 检索与活动子窗口关联的活动文档，并将其赋给指向 CDiagramEngDoc 的指针 "pDoc"。最后，如果 "pDoc" 不为 NULL，则返回它；否则，显式返回 NULL。

请注意，与先前使用的 AfxGetApp()->m_pMainWnd 不同，也可以使用 theApp.m_pMainWnd 这一替代方案。但是，在这种情况下，应用程序 "theApp" 需要在 "DiagramEngDoc.cpp" 文件内访问，尽管它是在 "DiagramEng.cpp" 文件中声明的。因此，如果偏好此方法（此处未实现），请将语句 "extern CDiagramEngApp theApp;" 放在 "DiagramEngDoc.cpp" 文件的顶部，如下所示，以允许在 GetDocumentGlobalFn() 内使用它。

```
// theApp needs to be accessed from within the DiagramEngDoc.cpp file,
// although it's declared in the DiagramEng.cpp file.
// It is used in the fn GetDocumentGlobalFn() below.
extern CDiagramEngApp theApp;
```

这个全局 GetDocumentGlobalFn() 将在整个项目中广泛使用，因为在许多场合，需要从 CDiagramEngView 函数之外调用 CDiagramEngDoc 函数，而否则可以在其中调用 CDiagramEngView::GetDocument()。

## 2.6.5.3 取消选中所有块

最后，最后一个按钮事件处理函数 OnBlocklibdlgBtnUncheckallblocks() 可以按以下所示进行编辑，以将所有布尔复选框重置为未选中 FALSE 状态，然后调用 UpdateData(FALSE) 将变量值更新到对话框窗口控件。

```
void CBlockLibDlg::OnBlocklibdlgBtnUncheckallblocks()
{
    // TODO: Add your control notification handler code here

    // DiagramEng (start)

    //AfxMessageBox("\n CBlockLibDlg::OnBlocklibdlgBtnUncheckallblocks\n"); MB_OK; 0);

    // Mark all the check boxes as unchecked
    m_bChkBoxConstBlock = FALSE;
    m_bChkBoxDerivativeBlock = FALSE;
    m_bChkBoxDivideBlock = FALSE;
    m_bChkBoxGainInBlock = FALSE;
    m_bChkBoxIntegratorBlock = FALSE;
    m_bChkBoxLinearFnBlock = FALSE;
    m_bChkBoxOutputBlock = FALSE;
    m_bChkBoxSignalgenBlock = FALSE;
    m_bChkBoxSubsysBlock = FALSE;
    m_bChkBoxSubsysInBlock = FALSE;
    m_bChkBoxSubsysIn2Block = FALSE;
    m_bChkBoxSubsysOutBlock = FALSE;
    m_bChkBoxSubsysOut2Block = FALSE;
    m_bChkBoxSumBlock = FALSE;
    m_bChkBoxTransferFnBlock = FALSE;
    UpdateData(FALSE); // FALSE => var vals updated to the dlg. wnd.
} // DiagramEng (end)
```

## 2.7 向常用块工具栏按钮添加功能

现在已经为 OnBlocklibDlgBtnAddallblocks() 方法添加了功能，需要为常用块工具栏按钮关联的函数添加类似的内部操作：即，在按钮被选中时，调用基于按钮的事件处理函数，设置相应的 EBlockType 枚举值并调用 ConstructBlock() 函数来构建块。以下示例针对连续块组中的导数块：其余事件处理函数可以以类似的方式进行编辑。

```
void CDiagramEngDoc::OnBlocksCtsDerivative()
{
// TODO: Add your command handler code here

// DiagramEng (start)
//AfxMessageBox("\n CDiagramEngDoc::OnBlocksCtsDerivative()\n", MB_OK, 0);

// Invoke a general block creation fn passing an enum EBlockType var.
EBlockType e_block_type = eDerivativeBlock; // enum block type
defined in DiagramEngDoc.cpp
ConstructBlock(e_block_type);
} // DiagramEng (end)
```

## 2.8 总结

应用程序向导 [1] 用于设置名为 DiagramEng 的基于 MFC 的 MDI Windows 应用程序。向 GUI 添加了菜单，以允许选择与基础文档相关的操作。在默认工具栏下设置了常用操作工具栏和常用块工具栏，并将事件处理函数与工具栏按钮和相应的菜单项关联起来。构建了块库对话框窗口，以准备向模型添加一系列块，并将变量附加到对话框窗口的控件上。添加了 ConstructBlock() 函数，该函数最终将调用相应派生块类的构造函数来构建模型块：该函数从 OnBlocklibDlgBtnAddallblocks() 和常用块工具栏按钮的事件处理函数中调用。引入了一个名为 GetDocumentGlobalFn() 的重要全局函数，它允许从 View 类范围之外获取指向 CDiagramEngDoc 的指针：View 类有其自己的 GetDocument() 函数来检索指向 CDiagramEngDoc 的指针。

## 参考文献

- 1. Microsoft Visual C++® 6.0，Microsoft® Visual Studio™ 6.0 开发系统，专业版，Microsoft Corporation，1998。
- 2. Chapman, D.，《21 天自学 Visual C++ 6》，Sams Publishing，印第安纳波利斯，IN，1998。
- 3. Microsoft 开发者网络库 Visual Studio 6.0，Microsoft® Visual Studio™ 6.0 开发系统，Microsoft Corporation，1998。

