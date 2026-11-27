

## 24.3 创建工具栏编辑框

需要向 CMainFrame 类添加一个编辑框控件变量，以便可以将编辑框控件添加到“常用操作”工具栏。

- 1. 向 CMainFrame 类添加一个受保护的成员变量，名为“m_pEditEditBox”，类型为指向 CEdit 的指针（CEdit*）。
- 2. 按粗体所示编辑 CMainFrame::OnCreate() 函数，以构建编辑框并将其放置在“常用操作”工具栏上（函数的其余部分与第 12 章保持不变）。

```
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    ...
    // DiagramEng (start)
    ...
    // -- CREATE THE CommonOps TOOLBAR
    // NOTE: 'this' is the ptr to the parent frame wnd to which the
    // toolbar will be attached.
    // CreateEx creates the toolbar.
    // LoadToolBar loads the toolbar specified by the ID
    if (!m_wndToolBar.CreateEx(this, TBSTYLE_FLAT, WS_CHILD |
        WS_VISIBLE | CBRS_TOP | CBRS_GRIPPER | CBRS_TOOLTIPS | CBRS_FLYBY |
        CBRS_SIZE_DYNAMIC) ||
        !m_wndToolBar.LoadToolBar(IDR_TB_COMMON_OPS))
    {
        // Failed to create msg.
        TRACE0("Failed to create toolbar\n");
        return -1;
    }
    ...
    // -- PLACING AN EDIT BOX ON THE CommonOps TOOLBAR
    // Properties of Edit box Control to be placed on CommonOps Toolbar
    int nEditBoxWidth = 200; // width of the Edit box control
    int nIndex = 10; // index of button or separator whose info
    // is to be set: btns (0-8), separator (9), separator placeholder (10)
    ...
    // Set Properties of Placeholder Separator for Edit box Control
    m_wndTBCommonOps.SetButtonInfo(nIndex, IDC_EB_COTB_TIME,
        TBBS_SEPARATOR, nEditBoxWidth);
    // Get the rectangle coords of the placeholder where the Edit box
    // will be created.
    CRect rect;
    m_wndTBCommonOps.GetItemRect(nIndex, &rect); // nIndex is index of
    // button or separator whose rectangle coords are rqd.
    ...
    // Construct the CEdit object.
    m_pEditEditBox = new CEdit;
    ...
    m_pEditEditBox->Create(ES_LEFT|ES_READONLY|WS_BORDER|WS_
        CHILD|WS_VISIBLE, rect, &m_wndTBCommonOps, IDC_EB_COTB_TIME);
    // -- END OF PLACING AN EDIT BOX ON THE CommonOps TOOLBAR
    // -- END CREATION OF CommonOps TOOLBAR
```

## 表 24.1 “常用操作”工具栏按钮的属性

| 实体索引 | 实体（按钮/分隔符） | 实体 ID | ID 值 |
|---|---|---|---|
| 0 | 全选 | ID_EDIT_SELECTALL | 32773 |
| 1 | 添加多个块 | ID_EDIT_ADD_MULTIPLE_BLOCKS | 32839 |
| 2 | 自动适配图表 | ID_VIEW_AUTO_FIT_DIAGRAM | 32852 |
| 3 | 生成模型 | ID_MODEL_BUILD | 32783 |
| 4 | 开始仿真 | ID_SIM_START | 32784 |
| 5 | 单步仿真 | ID_SIM_STOP | 32785 |
| 6 | 数值求解器 | ID_SIM_NUM_SOLVER | 32848 |
| 7 | 显示注释 | ID_FORMAT_SHOW_ANNOTATIONS | 32849 |
| 8 | 跟踪多个项目 | ID_INIT_TRACK_MULTIPLE_ITEMS | 532837 |
| 9 | 分隔符 | — | — |
| 10 | 分隔符（占位符） | 将为: IDC_EB_COTB_TIME | — |

```
// -- CREATE THE CommonBlocks TOOLBAR
//
// -- END CREATION OF CommonBlocks TOOLBAR
//
return 0;
```

最初，需要将“常用操作”工具栏上占位符分隔符的属性设置为即将创建的编辑框的属性。因此，宽度设置为编辑框宽度“nEditBoxWidth”，而索引“nIndex”是要设置其信息的按钮或分隔符（此处为分隔符）的索引。表 24.1 列出了“常用操作”工具栏上所有实体的索引、名称和 ID。占位符分隔符用于定位编辑框，其索引如图所示为“10”。

然后调用 SetButtonInfo() 函数，传入索引“indexID”、编辑框控件的 ID“IDC_EB_COTB_TIME”（待添加）、控件类型（分隔符）以及分隔符的宽度，即出现在此位置的编辑框的宽度。

- 3. 编辑框控件将使用唯一 ID：在工作区窗格的资源视图中右键单击 DiagramEng 资源文件夹，选择资源符号，并为将显示模型仿真和执行时间的“常用操作”工具栏上的编辑框控件添加新控件 ID“IDC_EB_COTB_TIME”，如图 24.1 所示。例如，选择 ID 32700，因为目前该 ID 未被使用，但请检查“resource.h”头文件以避免重复。

然后通过调用 GetItemRect() 确定索引为“nIndex”的占位符（即将在其中创建编辑框的位置）的矩形坐标。随后调用 CEdit 构造函数来构造一个 CEdit 对象，并将 new 返回的地址赋给指向 CEdit 的指针“m_pEditBoxTime”。最后，在“m_pEditBoxTime”成员变量上调用 Create() 函数以创建编辑框。第一个（复合）参数涉及编辑和窗口样式；第二个参数是控件的大小和位置（rect）；第三个参数是控件父窗口的地址，即“常用操作”工具栏；最后一个参数是编辑框控件的 ID。

![](img/6111abe16905abce988c6281cdf49178_775_0.png)

图 24.1 显示编辑框控件 ID“IDC_EB_COTB_TIME”的资源符号。

## 24.4 更新工具栏编辑框

编辑框控件的目的是简单地向用户更新仿真和执行时间，但由于编辑框被指定为只读控件（ES_READONLY），因此不需要处理用户输入，因为不允许用户输入。以下步骤说明了如何更新编辑框。

- 1. 将从文档类调用主框架类 CMainFrame 中的一个函数来更新编辑框。因此，向 CMainFrame 类添加一个公共成员函数，原型为 void CMainFrame::UpdateEditBoxTimeOnCommonOpsToolbar(CString string)，并按所示编辑该函数。传入的参数是转换为 CString 变量的仿真时间（t）或执行时间（t_exec），最初由信号传播函数 SignalPropagationDirect() 或 SignalPropagationSystemOfEquations() 生成。

```
void CMainFrame::UpdateEditBoxTimeOnCommonOpsToolbar(CString string)
{
    CString str_empty = "";
    // Update the Edit box on the CommonOps Toolbar with the string
    // Note: SetWindowText() replaces all the text in the Edit control:
    // the msg. used is WM_SETTEXT.
    // ReplaceSel() replaces the selected text: the msg. used is
    // EM_REPLACESEL.
    m_pEditBoxSimTime->SetWindowText(str_empty);
    // CWnd::SetWindowText()
    // CWnd::ReplaceSel()
    m_pEditBoxSimTime->ReplaceSel(string, FALSE); // Replace the existing
    text with the new text
}
```

此处，指向 CEdit 的指针“m_pEditBoxSimTime”上同时调用了 SetWindowText() 和 ReplaceSel()：前者函数用空字符串替换编辑框中的所有文本，实际上是清空编辑框，后者用传入的字符串替换当前选中的文本，所使用的消息分别为 WM_SETTEXT 和 EM_REPLACESEL。如果没有当前选中内容（如本例中放置空字符串的情况），则替换文本将插入到当前光标位置 [2]。这种调用组合允许立即刷新编辑框。如果仅使用 SetWindowText() 且参数为传入的字符串，则编辑框刷新速度不足以在仿真过程中动态显示递增的时间值 t(s)。

读者会注意到 SetWindowText() 是 CWnd 方法，但由于编辑框控件的类型为 CEdit，而 CEdit 派生自 CWnd，因此该函数可以在 CEdit 控件变量上调用。有兴趣的读者应查阅 Microsoft Foundation Class 库层次结构图 [2] 以了解类结构。

- 2. 现在需要在文档类中添加一个函数，以调用 CMainFrame 函数来更新编辑框控件。因此，向 CDiagramEngDoc 类添加一个公共成员函数，原型如下：void CDiagramEngDoc::UpdateCommonOpsTool(CString string)，并按所示编辑该函数。

```
void CDiagramEngDoc::UpdateCommonOpsToolbar(CString string)
{
    // Get the position of the first view
    POSITION pos = GetFirstViewPosition();
    if(pos != NULL)
    {
        // Get a ptr to the view in that position
        CView *pView = GetNextView(pos);
        if(pView)
        {
            // Get a ptr to the frame through the view
            CMainFrame *pFrame = (CMainFrame*)pView->GetTopLevelFrame();
            if(pFrame)
            {
                // Update the Edit box control on the CommonOps Toolbar
                // through the frame
                pFrame->UpdateEditBoxTimeOnCommonOpsToolbar(string);
            }
        }
    }
}
```

此函数获取第一个视图位置“pos”；视图指针“pView”；然后获取 CMainFrame 指针“pFrame”，在其上调用先前介绍的函数 UpdateEditBoxTimeOnCommonOpsToolbar()。

- 3. 由于“pFrame”是指向 CMainFrame 的指针类型，因此应在“DiagramEngDoc.cpp”源文件顶部包含“MainFrm.h”头文件，如粗体所示。

```
// DiagramEngDoc.cpp : implementation of the CDiagramEngDoc class
//
#include "stdafx.h"
#include "DiagramEng.h"
#include "DiagramEngDoc.h"
// DiagramEng (start)
#include <math.h>    // rqd. since OnDeleteItem() uses math fns.
#include "afxt.h"    // rqd. since TrackItem() uses a
CRectTracker obj.
#include "BlockLibDlg.h" // rqd. since OnEditAddMultipleBlocks() has
a CBlockLibDlg obj.
```

