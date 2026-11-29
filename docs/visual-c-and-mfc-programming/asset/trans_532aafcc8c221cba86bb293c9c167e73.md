

## 实用学习：操作属性表按钮

以编程方式，一旦控件变为脏状态，请调用 CPropertyPage::SetModified()。其语法为：

void SetModified(BOOL bChanged = TRUE);

当用户修改后，要验证其值的控件会调用此方法。

当用户单击确定按钮时，将触发 CPropertyPage::OnOK() 事件。按设计，控件上的更改将被确认。控件将接收“干净”状态。属性表将关闭。

当用户单击取消按钮时，将触发 CPropertyPage::OnCancel() 事件。按设计，控件上的更改将被忽略。控件值将保持为属性表显示时的样子，前提是用户在属性表打开后之前未单击应用。属性表将关闭。

当用户单击应用按钮时，将触发 CPropertyPage::OnApply() 事件。控件上所做的更改将被确认。属性表将保持打开。

再次强调，这些行为是标准建议的默认行为，但你可以随意更改，不过应保留这些建议，因为你的用户可能更熟悉它们。

- 1. 打开 Geometry 应用程序。如果你没有它，请找到随本书附带的练习并打开 Geometry4 应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_474_0.png)

- 2. 运行应用程序以查看其界面：

- 3. 关闭它并返回到 MSVC

- 4. 要删除“应用”和“帮助”按钮，请调用它们的 DestroyWindow() 方法。然后将“确定”和“取消”按钮移至右侧其他按钮原先所在的位置。为此，请按如下方式实现 OnInitDialog 事件：

```cpp
BOOL CGeomeSheet::OnInitDialog()
{
 BOOL bResult = CPropertySheet::OnInitDialog();

 // TODO: Add your specialized code here
 // A pointer to each button we will need
 CButton *btnOK, *btnCancel, *btnApply, *btnHelp;
 // We will need to location and dimensions of Apply and Help
 CRect RectApply, RectHelp;

 // Get handles to the OK and Cancel buttons
 btnOK = reinterpret_cast<CButton *>(GetDlgItem(IDOK));
 btnCancel = reinterpret_cast<CButton *>(GetDlgItem(IDCANCEL));

 // Get a handle to the Apply button
 btnApply = reinterpret_cast<CButton *>(GetDlgItem(ID_APPLY_NOW));
 // Get the location and the dimensions of the Apply button
 btnApply->GetWindowRect(&RectApply);

 // Get a handle to the Help button
 btnHelp = reinterpret_cast<CButton *>(GetDlgItem(IDHELP));
 // Get the location and the dimensions of the Help button
 btnHelp->GetWindowRect(&RectHelp);

 // Dismiss the Apply and the Help buttons
 btnApply->DestroyWindow();
 btnHelp->DestroyWindow();

 // Convert the location and dimensions to screen coordinates
 ScreenToClient(&RectApply);
 ScreenToClient(&RectHelp);

 // Put the OK button where the Apply button was
 btnOK->SetWindowPos(NULL, RectApply.left, RectApply.top, 0, 0,
 SWP_NOSIZE | SWP_NOZORDER | SWP_SHOWWINDOW);

 // Put the Cancel button where the Help button was
 btnCancel->SetWindowPos(NULL, RectHelp.left, RectHelp.top, 0, 0,
 SWP_NOSIZE | SWP_NOZORDER | SWP_SHOWWINDOW);

 return bResult;
}
```

- 5. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_476_0.png)

- 6. 关闭应用程序并返回到 MSVC

- 7. 为了启用“应用”按钮，我们需要拥有它。

要重新显示“应用”按钮，请按如下方式更改 CGeomeSheet::OnInitDialog() 事件：

```cpp
BOOL CGeomeSheet::OnInitDialog()
{
    BOOL bResult = CPropertySheet::OnInitDialog();

    // TODO: Add your specialized code here
    // A pointer to each button we will need
    CButton *btnOK, *btnCancel, *btnApply, *btnHelp;

    // We will need to location and dimensions of Apply and Help
    CRect RectCancel, RectApply, RectHelp;

    // Get handles to all buttons
    btnOK = reinterpret_cast<CButton *>(GetDlgItem(IDOK));
    btnCancel = reinterpret_cast<CButton *>(GetDlgItem(IDCANCEL));
    btnApply = reinterpret_cast<CButton *>(GetDlgItem(ID_APPLY_NOW));
    btnHelp = reinterpret_cast<CButton *>(GetDlgItem(IDHELP));

    // Get the location and the dimensions of the buttons
    btnCancel->GetWindowRect(&RectCancel);
    btnApply->GetWindowRect(&RectApply);
    btnHelp->GetWindowRect(&RectHelp);

    // Destroy the Help button
    btnHelp->DestroyWindow();

    // Convert the location and dimensions to screen coordinates
    ScreenToClient(&RectCancel);
    ScreenToClient(&RectApply);
    ScreenToClient(&RectHelp);

    // Put the Apply button where the Help button was
    btnApply->SetWindowPos(NULL, RectHelp.left, RectHelp.top, 0, 0,
        SWP_NOSIZE | SWP_NOZORDER | SWP_SHOWWINDOW);

    // Put the Cancel button where the Apply button was
    btnCancel->SetWindowPos(NULL, RectApply.left, RectApply.top, 0, 0,
    SWP_NOSIZE | SWP_NOZORDER | SWP_SHOWWINDOW);
    // Put the OK button where the Cancel button was
    btnOK->SetWindowPos(NULL, RectCancel.left, RectCancel.top, 0, 0,
    SWP_NOSIZE | SWP_NOZORDER | SWP_SHOWWINDOW);

    return bResult;
}
```

- 8. 当属性页上任何控件的值发生更改时，我们将启用“应用”按钮。
显示 IDD_QUADRILATERAL 对话框并双击“边”编辑控件。如果你使用的是 MSVC 6，请接受建议的成员函数名称并单击“确定”。按如下方式实现该事件：

```cpp
void CQuadrilateral::OnEnChangeEditSide()
{
// TODO: Add your control notification handler code here
SetModified();
}
```

- 9. 显示 IDD_G3D 对话框并双击“边”编辑框。如果你使用的是 MSVC 6，请接受建议的成员函数名称并单击“确定”

```cpp
void CGeome3D::OnEnChangeEditUside()
{
// TODO: Add your control notification handler code here
SetModified();
}
```

- 10. 测试应用程序并返回到 MSVC

- 11. 使用 MFC AppWizard (exe)(MSVC 6) 或 MFC Application (MSVC 7) 之一，创建一个名为 **合伙行** 的新应用程序

- 12. 将其创建为 **单文档**，不带打印和打印预览

- 13. 按如下方式更改 IDR_MAINFRAME 的设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_477_0.png)

- 14. 访问 CMainFrame::PreCreateWindow() 事件，并要从标题栏中删除“未命名”一词，请键入以下内容：

```cpp
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
if( !CFrameWnd::PreCreateWindow(cs) )
return FALSE;
// TODO: Modify the Window class or styles here by modifying
// the CREATESTRUCT cs
cs.style &= ~FWS_ADDTITLE;
return TRUE;
}
```

- 15. 测试应用程序。然后关闭它并返回到 MSVC

- 16. 打开 IDR_MAINFRAME 菜单，并将“文件”下“新建”菜单项的标题更改为 &New...\tCtrl+N

- 17. 显示“添加资源”对话框并展开“对话框”节点。双击 IDD_PROPPAGE_MEDIUM

- 18. 删除其 TODO 行。将其标题更改为“公司窗体”，ID 更改为 IDD_COMPANY_FORMS

- 19. 为新对话框添加一个新类。将其命名为 CCompanyForms 并将其基于 CPropertyPage

- 20. 添加另一个 IDD_PROPPAGE_MEDIUM 对话框。删除其 TODO 行。将其标题更改为“项目”，ID 更改为 IDD_COMPANY_PROJECTS

- 21. 为新对话框添加一个新类。将其命名为 CCompanyProjects 并将其基于 CPropertyPage

- 22. 添加一个名为 CCompanySheet 且基于 CPropertySheet 的新 MFC 类

![](img/8d750926e7c1e0d6ded8725292a4384d_478_0.png)

- 23. 在属性表类的头文件中，删除接受以空字符结尾的字符串的构造函数，并在以下头文件中添加先前创建的属性页类：

```cpp
#pragma once
#include "CompanyForms.h"
#include "CompanyProjects.h"
// CCompanySheet
class CCompanySheet : public CPropertySheet
{
 DECLARE_DYNAMIC(CCompanySheet)
public:
 CCompanySheet(UINT nIDCaption, CWnd* pParentWnd = NULL, UINT
iSelectPage = 0);

//CCompanySheet(LPCTSTR pszCaption, CWnd* pParentWnd = NULL, UINT
 iSelectPage = 0);
 virtual ~CCompanySheet();

 protected:
 DECLARE_MESSAGE_MAP()

 public:
 CCompanyForms Forms;
 CCompanyProjects Projects;
 };
```

- 24. 使用构造函数添加每个页面并删除“应用”按钮：

```cpp
CCompanySheet::CCompanySheet(UINT nIDCaption, CWnd* pParentWnd, UINT
 iSelectPage)
 {
 CPropertySheet(nIDCaption, pParentWnd, iSelectPage)
 {
 m_psh.dwFlags |= PSH_NOAPPLYNOW;
 AddPage(&Forms);
 AddPage(&Projects);
 }
 };
```

- 25. 访问字符串表，并将 AFX_IDS_APP_TITLE 的标题更改为“合伙行 - 就业中介”

- 26. 为与 CMainFrame 类关联的 ID_FILE_NEW 菜单标识符添加一个命令 (MSVC 6) 或事件处理程序 (MSVC 7) 事件，并按如下方式实现：

```cpp
// MainFrm.cpp : implementation of the CMainFrame class
 //

 #include "stdafx.h"
 #include "Associates.h"

 #include "MainFrm.h"
 #include "CompanySheet.h"

 #ifdef _DEBUG
 #define new DEBUG_NEW
 #endif

 ...

 // CMainFrame message handlers

 void CMainFrame::OnFileNew()
 {
 // TODO: Add your command handler code here
 CCompanySheet CompSheet(AFX_IDS_APP_TITLE);

 CompSheet.DoModal();
 }
```

- 27. 测试应用程序

