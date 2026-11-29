

![](img/8d750926e7c1e0d6ded8725292a4384d_379_0.png)

- 8. 返回到 MSVC

![](img/8d750926e7c1e0d6ded8725292a4384d_380_0.png)

## 第 13 章：控件设计

- 窗体
- 对话框消息和事件
- 浮动窗口
- 控件设计

### 13.1 窗体

### 13.1.1 简介

与对话框一样，窗体是用于承载 Windows 控件以允许用户与计算机交互的主要对象。与对话框一样，窗体本身除了所承载的控件外不代表任何内容。这意味着窗体本身并不提供任何重要功能，但可以配备使其成为其他视图类型的有价值替代方案的特性。

使用窗体时，用户通常与其承载的控件进行交互。这些控件可以放置在窗体上的任何位置。如果控件太多，或者控件的位置使得占用区域大于窗体一次能显示的区域，则窗体将配备滚动条。

窗体使用 **CFormView** 类创建，该类间接从 **CView** 派生，通过 **CScrollView**。

### 13.1.2 窗体创建

向应用程序提供窗体主要有三种方式。

创建窗体最简单的方法是使用应用程序向导。为此，在创建应用程序时，将基类设置为 **CFormView**。将创建一个基于 **CFormView** 类的文档/视图应用程序。向导将创建一个没有边框和标题栏的子窗口（总的来说，你不应尝试更改此窗口的属性）。另外，如果你创建支持数据库的应用程序，应用程序向导将创建一个可用于该数据库的窗体。

如果你已经创建了一个应用程序，例如基于 **CView**，你可以向应用程序添加窗体视图，将应用程序的基类更改为窗体视图，或用窗体视图替换其视图类。如果你向应用程序添加窗体视图，当应用程序启动时，用户将被提示从两个文档中选择一个。

你还有最后一个选择，即从头开始创建基于窗体视图的应用程序，但你几乎不应该这样做。之所以不应该花时间这样做，是因为所涉及的工作量很大，并且不一定能改进你的应用程序。

### 实践学习：创建基于窗体的应用程序

- 1. 显示“新建”或“新建项目”对话框，并指定要使用 MFC 应用程序向导或 MFC 应用程序
- 2. 将项目名称设置为 FormBased1

![](img/8d750926e7c1e0d6ded8725292a4384d_382_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_382_1.png)

- 3. 单击“确定”
- 4. 指定要创建单文档类型的应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_382_2.png)

- 5. 在最后一步中，在基类组合框中选择 CFormView

![](img/8d750926e7c1e0d6ded8725292a4384d_383_0.png)

- 6. 单击“完成”
- 7. 若要显示窗体，在资源视图中，展开“对话框”文件夹并双击 IDD_FORMBASED1_FORM
- 8. 在“属性”窗口中，注意其样式设置为子窗口，边框设置为无
- 9. 按 Ctrl + F5 测试应用程序
- 10. 查看后，返回到 MSVC
- 11. 窗体和对话框上的控件设计

### 13.2 对话框消息和事件

> 在本节中，除非另有说明，术语“对话框”或“基于对话框的对象”是指常规对话框、属性表、属性页或构成窗体的平面对话框窗口。

### 13.2.1 对话框作为控件初始化器

作为 Windows 控件最常用的宿主，对话框必须能够处理不仅涉及其自身存在，还涉及其所持控件的可用性、可见性和行为的消息。例如，如果你创建一个控件并将其放置在对话框上，有时你需要对其进行初始化并赋予初始值。虽然对话框提供构造函数，并且甚至从其父类 CWnd 继承了 WM_CREATE 消息和 PreCreateWindow() 事件，但如果你需要初始化控件，CDialog 对话框及其同类 PropertySheet、CPropertyPage 和窗体提供了一个可用于此目的的特殊事件。

WM_INITDIALOG：在对话框、属性表、属性页或窗体创建后但在此窗口显示之前，WM_INITDIALOG 消息会触发 OnInitDialog() 事件。它相当于其他框架和基于视图的窗口所使用的 PreCreateWindow() 事件。此事件应该是你初始化由基于对话框的对象承载的控件的首选位置。不要在对话框的构造函数中初始化控件。仅使用构造函数为使用 **new** 运算符的动态控件分配内存空间。

如果你创建基于对话框或基于窗体的应用程序，应用程序向导会自动为你生成 **WM_INITDIALOG** 消息。如果你向现有应用程序添加对话框、窗体、属性表或属性页，则此消息可能不会自动添加。你需要手动触发它。实际上，**WM_INITDIALOG** 消息继承自 CDialog 类。因此，你只需重写它。

### 实践学习：生成对话框消息

- 1. 启动一个新的 MFC 应用程序并将其命名为 DialogMessages
- 2. 将其创建为 **单文档** 并单击“完成”
- 3. 若要添加新对象，显示“添加资源”对话框并双击“对话框”
- 4. 将其 ID 更改为 **IDD_DYNAMIC_DLG**，将其 **标题** 更改为 **动态对象**
- 5. 为其添加一个类。将其命名为 **CDynamicDlg** 并基于 **CDialog** 类。单击“完成”
- 6. 为确保可以显示对话框，显示 IDR_MAINFRAME 菜单。在“视图”下，添加一个分隔符。然后添加一个标题为 **&动态...** 的菜单项并按 Enter
- 7. 右键单击“动态”菜单项并单击 **添加事件处理程序...**
- 8. 接受消息类型为 COMMAND。接受建议的函数处理程序名称。在类列表中，单击 CMainFrame 然后单击“添加”和“编辑”
- 10. 按如下方式实现该事件：

```cpp
// MainFrm.cpp : implementation of the CMainFrame class
//

#include "stdafx.h"
#include "DialogMessages.h"

#include "MainFrm.h"
#include "DynamicDlg.h"
...

void CMainFrame::OnViewDynamic()
{
    // TODO: Add your command handler code here
    CDynamicDlg Dlg;

    Dlg.DoModal();
}
```

- 11. 测试应用程序并返回到 MSVC
- 12. 单击“类视图”选项卡，如果需要，展开 DynamicMessages 节点。右键单击 CDynamicDlg 并单击“添加变量...”
- 13. 在变量类型组合框中键入 CWnd *，在变量名称编辑框中键入 m_Panel

![](img/8d750926e7c1e0d6ded8725292a4384d_385_0.png)

- 14. 单击“完成”
- 15. 在对话框的构造函数中，使用 new 运算符为动态控件分配内存。然后，在析构函数中，使用 delete 运算符销毁控件：

```
CDynamicDlg::CDynamicDlg(CWnd* pParent = NULL)
 : CDialog(CDynamicDlg::IDD, pParent)
 {
//{{AFX_DATA_INIT(CDynamicDlg)
 m_Panel = NULL;
//}}
}

CDynamicDlg::~CDynamicDlg()
{
 delete m_Panel;
}
```

- 7. 若要为对话框触发 OnInitDialog 事件，在“属性”窗口的组合框中应显示 CDynamicDlg。如果不是，在“类视图”中，单击 CDynamicDlg

在“属性”窗口中，单击“重写”按钮

- 8. 在“属性”窗口中向下滚动并单击 OnInitDialog。单击其箭头并单击 <添加> OnInitDialog

![](img/8d750926e7c1e0d6ded8725292a4384d_386_0.png)

- 9. 按如下方式实现该事件：

```
BOOL CDynamicDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CRect Recto(10, 10, 176, 138);

    m_Panel->Create("STATIC", NULL,
        WS_CHILD | WS_VISIBLE | WS_DLGFRAME,
        Recto, this, 0x166, NULL);

    return TRUE;  // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

- 10. 执行应用程序并使用主菜单显示“动态对象”对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_386_1.png)

- 11. 若要关闭对话框，单击其系统关闭按钮 ❌ 或 ❌。另外，关闭应用程序并返回到 MSVC
- 12. 打开 Geometry 应用程序。如果你没有它，请打开随本书附带的练习中的 Geometry1 应用程序
- 13. 如为上述 CDynamicDlg 类所做的那样，为 CGeomeSheet、CCircular 和 CGeome3D 类添加 OnInitDialog() 事件
- 14. 全部保存

