

![](img/8d750926e7c1e0d6ded8725292a4384d_392_0.png)

- 8. 单击“确定”

- 9. 为防止浮动窗口被关闭，在“类视图”中，单击 CFloaterDlg 将其选中。在“属性”窗口中，单击“消息”按钮。

- 10. 单击 WM_CLOSE 组合框的箭头，并选择列表中的唯一项

- 11. 当用户尝试关闭窗口时，我们将改为隐藏它，因为当父应用程序关闭时窗口将被关闭。因此，按如下方式实现该事件：

```
void CFloaterDlg::OnClose()
{
    // TODO: Add your message handler code here and/or call default
    ShowWindow(FALSE);
    CDialog::OnClose();
}
```

- 12. 显示 MainFrm.h 头文件，并声明名为 Floater 的 CFloaterDlg 变量

```
#pragma once
#include "FloaterDlg.h"

class CMainFrame : public CFrameWnd
{
protected: // create from serialization only
    CMainFrame();
    DECLARE_DYNCREATE(CMainFrame)

// Attributes
public:

// Operations
public:
    CFloaterDlg *Floater;
```

- 13. 显示 MainFrm.cpp 文件，并使用 new 运算符初始化 Floater 变量。然后，使用 OnCreate() 事件创建浮动窗口：

```
CMainFrame::CMainFrame()
{
    // TODO: add member initialization code here
    Floater = new CFloaterDlg;
}
...
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;
    ...
    Floater->Create(IDD_DLG_FLOATER, this);
    return 0;
}
```

- 14. 为了让用户能够显示或隐藏 Floater 窗口，显示 IDR_MAINFRAME 菜单并单击“视图”

- 15. 在“状态栏”菜单项下添加一个分隔符。在新分隔符下方的框中，添加一个标题为 &Floater... 的菜单项，然后按 Enter

- 16. 右键单击 Floater 菜单项，然后单击“添加事件处理程序...”

- 17. 接受消息类型为 COMMAND。接受建议的函数处理程序名称。在“类列表”中，单击 CMainFrame，然后单击“添加”和“编辑”

- 18. 按如下方式更改 MainFrm.cpp 文件：

```
void CMainFrame::OnViewFloater()
{
    // TODO: Add your command handler code here
    // Display the window, even if it is already displaying
    Floater->ShowWindow(SW_SHOW);
}
```

- 19. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_394_0.png)

- 20. 返回到 MSVC

## 13.3.3 无模式属性表

与常规对话框一样，属性表可以创建为浮动窗口。无模式属性表不显示“确定”、“取消”或“应用”按钮。它提供可用于更好地管理可用空间的属性页。

无模式属性表的创建方式与模式属性表相同。您可以先创建用作属性页的对话框。这些对话框必须具有与模式属性表相同的特征，并且应为每个对话框创建一个类；一个基于 CPropertyPage 的类。创建页面及其类后，您将需要一个属性表类。您可以直接使用 CPropertySheet 类，或从中派生您自己的类。要以无模式方式显示属性表，请不要调用 DoModal() 方法，而应使用 CPropertySheet::Create() 成员函数。其语法为：

```
BOOL Create(CWnd* pParentWnd = NULL, DWORD dwStyle = (DWORD)-1, DWORD dwExStyle = 0);
```

pParentWnd 参数是拥有属性表的对象。这通常是调用或显示属性表的类。如果将此参数传递为 NULL 值，则桌面拥有属性表。

dwStyle 参数允许您指定用于显示属性表的样式。您可以使用我们为对话框审查过的相同窗口样式。您不必为该参数提供值。在这种情况下，您可以将其传递为 -1。这将通过组合 WS_CAPTION、WS_SYSMENU、DS_MODALFRAME、WS_POPUP、WS_VISIBLE 和 DS_CONTEXT_HELP 样式，为属性表提供带有系统“关闭”按钮的标题栏、边框和边框。

dwExStyle 参数允许您指定要在属性表上使用的扩展样式。如果不传递此参数或将其传递为 0，则属性表将基于默认 WS_EX_DLGMODALFRAME 样式具有一个边框。

### 实践学习：创建浮动属性表

- 1. 显示“添加资源”对话框。展开“对话框”节点，双击 IDD_PROPPAGE_SMALL。删除其 TODO 行。将其 ID 更改为 IDD_SMALL_PAGE，标题更改为 Small。为对话框添加一个类。将其命名为 CSmallPage，并基于 CPropertyPage

- 2. 以同样的方式，添加另一个 IDD_PROPPAGE_SMALL 对话框。删除其 TODO 行。将其 ID 更改为 IDD_MEDIUM_PAGE，标题更改为 Medium。为对话框添加一个类。将其命名为 CMediumPage，并基于 CPropertyPage

- 3. 添加一个名为 CFloatingSheet 且基于 CPropertySheet 的类

- 17. 按如下方式更改头文件：

```
#pragma once

#include "SmallPage.h"
#include "MediumPage.h"

// CFloatingSheet

class CFloatingSheet : public CPropertySheet
{
    DECLARE_DYNAMIC(CFloatingSheet)

public:
    // CFloatingSheet(UINT nIDCaption, CWnd* pParentWnd = NULL, UINT iSelectPage = 0);
    CFloatingSheet(LPCTSTR pszCaption, CWnd* pParentWnd = NULL, UINT iSelectPage = 0);
    virtual ~CFloatingSheet();

protected:
    DECLARE_MESSAGE_MAP()

public:
    afx_msg void OnClose();
    CSmallPage pgSmall;
    CMediumPage pgMedium;
};
```

- 4. 在其源文件中，按如下方式添加每个页面：

```
// FloatingSheet.cpp : implementation file
//

#include "stdafx.h"
#include "Floating.h"
#include "FloatingSheet.h"

// CFloatingSheet

IMPLEMENT_DYNAMIC(CFloatingSheet, CPropertySheet)

/*
CFloatingSheet::CFloatingSheet(UINT nIDCaption, CWnd* pParentWnd, UINT iSelectPage)
: CPropertySheet(nIDCaption, pParentWnd, iSelectPage)
{
}
*/

CFloatingSheet::CFloatingSheet(LPCTSTR pszCaption, CWnd* pParentWnd, UINT iSelectPage)
:CPropertySheet(pszCaption, pParentWnd, iSelectPage)
{
    AddPage(&pgSmall);
    AddPage(&pgMedium);
}

CFloatingSheet::~CFloatingSheet()
{
}

BEGIN_MESSAGE_MAP(CFloatingSheet, CPropertySheet)
    ON_WM_CLOSE()
END_MESSAGE_MAP()

// CFloatingSheet message handlers

void CFloatingSheet::OnClose()
{
    // TODO: Add your message handler code here and/or call default
    ShowWindow(FALSE);

    // CPropertySheet::OnClose();
}
```

- 5. 显示 IDR_MAINFRAME 菜单，在“视图”菜单的 Floater 菜单项下，添加一个标题为 Fl&oating 的新项，然后按 Enter

- 6. 右键单击 Floating 菜单项，然后单击“添加事件处理程序...”

- 7. 接受消息类型为 COMMAND。接受建议的函数处理程序名称。在“类列表”中，单击 CMainFrame，然后单击“添加”和“编辑”

- 8. 访问 MainFrm.h 头文件。然后，声明一个指向属性表类的指针，并将其命名为 FSheet：

```
// MainFrm.h : interface of the CMainFrame class

#pragma once

#include "FloatingDlg.h"
#include "FloatingSheet.h"

class CMainFrame : public CFrameWnd
{
protected: // create from serialization only
    CMainFrame();
    DECLARE_DYNCREATE(CMainFrame)

// Attributes
public:

// Operations
public:
    CFloatingDlg *Floater;
    CFloatingSheet *FSheet;
```

- 9. 在 CMainFrame 类的构造函数中，使用 new 运算符初始化 CFloatingSheet 指针：

```
CMainFrame::CMainFrame()
{
    // TODO: add member initialization code here
    Floater = new CFloatingDlg;
    FSheet = new CFloatingSheet("Properties");
}
```

- 10. 在 CMainFrame::OnCreate() 事件中，按如下方式创建并显示属性表：

```
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;

    ...

    Floater->Create(IDD_DLG_FLOATER, this);
    FSheet->Create(this,
        WS_CHILD | WS_POPUP | WS_CAPTION |
        WS_SYSMENU | WS_VISIBLE,
        WS_EX_TOOLWINDOW);

    return 0;
}
```

- 11. 按如下方式实现 OnViewFloating() 事件：

```
void CMainFrame::OnViewFloating()
{
    // TODO: Add your command handler code here
    // Display the property sheet, even if it is already displaying
    FSheet->ShowWindow(SW_SHOW);
}
```

- 12. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_397_0.png)

- 13. 返回到 MSVC

