

## 13.2.2 其他基于对话框的 Windows 消息

WM_PAINT: 创建对话框后，如果要对其进行绘制或在其上绘制内容（例如更改其背景颜色），请使用 WM_PAINT 消息。如果创建基于对话框或表单的应用程序，此消息由向导自动生成。如果向应用程序添加基于对话框的对象并需要 OnPaint() 事件，则必须自行添加。

WM_CLOSE: 如前所述，常规对话框（包括属性表或向导）的标题栏上都配有系统关闭按钮 X。这允许用户随时关闭它。作为程序员，你的工作之一是控制应用程序，能够预测用户的“错误操作”。例如，假设你创建了一个没有取消按钮但有确定按钮（如最基本的消息框）的基于对话框的对象。如果用户单击系统关闭按钮 X，你可能不知道用户做了什么。当用户单击系统关闭按钮 X 时，WM_CLOSE 消息会触发 OnClose() 事件。重要的是要理解，WM_CLOSE 是消息而不是方法，这意味着它发送消息，而不执行操作。这意味着 OnClose() 事件在用户尝试关闭对话框但对话框实际关闭之前触发。

可以使用 OnClose() 事件来了解用户尝试关闭对话框之前在对话框上执行了哪些操作。还可以使用它来拒绝关闭对话框、向用户发出警告，或执行你认为必要的任何操作。如果在用户尝试关闭对话框时执行某些处理（例如验证某些值），并且仍想关闭对话框，请使用 CDialog::OnClose() 调用父事件处理程序。事实上，如果使用向导生成事件，此行代码会被添加到事件中。如果要有条件地关闭对话框，可以编写条件语句来检查是否写入了某些内容以关闭它。如果不想关闭对话框，请勿调用父 CDialog::OnClose() 事件。

WM_DESTROY: 一旦对话框（实际上任何 (CWnd) 窗口对象）关闭后，就必须将其销毁，以便回收其占用的内存。如果要在对象销毁前执行某些操作，请使用 WM_DESTROY 触发 OnDestroy() 事件。

## 实践学习：触发 Windows 事件

- 1. 打开上面创建的 DialogMessages 应用程序
- 在“类视图”选项卡中，单击 CDynamicDlg 以在“属性”窗口的组合框中显示它。
- 若要访问 WM_CLOSE 消息，请在“属性”窗口中单击“消息”按钮 [icon]

- 2. 单击 WM_CLOSE 项以显示其组合框。单击组合框的箭头，然后单击 <Add> OnClose

- 3. 要防止用户使用系统关闭按钮关闭对话框，请按如下方式实现事件：

```
void CDynamicDlg::OnClose()
{
    // TODO: Add your message handler code here and/or call default
    MessageBox("In order to dismiss this dialog box, "
    "click either OK or Cancel");

    // CDialog::OnClose();
}
```

- 16. 运行应用程序。显示“动态对象”对话框并单击其系统关闭按钮以关闭

![](img/8d750926e7c1e0d6ded8725292a4384d_388_0.png)

- 4. 使用确定或取消按钮关闭对话框。另外，关闭应用程序并返回到 MSVC
-
- 5. 打开 Geometry 应用程序。如果没有，请打开随本书附带的 Geometry1 应用程序
-
- 6. 如同上面为 CDynamicDlg 类所做的那样，为 CQuadrilateral、CCircular 和 CGnome3D 类添加 WM_PAINT 消息
-
- 7. 保存所有

## 13.2.3 控件相关消息

WM_CTLCOLOR: 创建控件后，即可在屏幕上显示它。在任何时候（无论控件显示前还是显示后），如果需要执行某种绘制（例如更改其颜色），可以使用 WM_CTLCOLOR 消息，该消息会触发 OnCtlColor() 事件。

滚动条消息: 如我们在学习滚动条和基于拇指的控件时将了解到的，基于对话框的对象可以配备滚动条，就像基于视图的应用程序的框架一样。我们还将看到，这些控件不处理自己的滚动消息。它们依赖于其宿主。

如果对话框对象配备了一个或两个滚动条，或者其某个控件基于滚动操作，则当用户单击滚动条时，将分别基于 WM_HSCROLL 或 WM_VSCROLL 消息发送 OnHScroll() 或 OnVScroll() 事件。

## 13.3 浮动窗口

### 13.3.1 简介

浮动窗口是应用程序的一部分，表现为半对话框的对象。此类窗口本身不构成应用程序。它用于完成其所属的应用程序。浮动窗口的行为类似于对话框，主要区别在于用户不必关闭浮动窗口即可访问应用程序的其余部分（而模态对话框则必须关闭）。以下是使用浮动窗口的应用程序示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_389_0.png)

不同应用程序中使用了多种类型的浮动窗口。它们包括无模式对话框、工具栏和对话栏。

## 实践学习：介绍浮动窗口

- 1. 启动名为 Floating 的新项目
- 2. 将其创建为单文档，然后单击“完成”

### 13.3.2 无模式对话框

无模式对话框允许用户在对话框显示时访问主应用程序或应用程序的任何其他可能对象。用户可以在不再需要该对象时决定关闭它，或根据需要保持其显示。以下是示例：

WordPad 的“查找”对话框是无模式对话框的示例。尽管它在此图片中显示，但用户仍可以单击并激活背景中的任何窗口。

![](img/8d750926e7c1e0d6ded8725292a4384d_390_0.png)

由于无模式对话框在用户认为必要时关闭，可能会被遗忘，因此操作系统需要确保当其父应用程序关闭时该对象也会关闭，以便释放其内存资源并供其他应用程序使用。基于此，无模式对话框的创建与模态对话框略有不同。

创建无模式对话框有两种主要技术。首先可以声明一个 **DLGTEMPLATE** 变量并“填充”它。该结构定义如下：

```
typedef struct {
DWORD style;
DWORD dwExtendedStyle;
WORD cdit;
short x;
short y;
short cx;
short cy;
short ctl;
} DLGTEMPLATE, *LPDLGTEMPLATE;
```

从变量构建模板后，可以调用 **CDialog::CreateIndirect()** 方法来创建无模式对象。该方法有两个版本，如下所示：

```
BOOL CreateIndirect(LPCDLGTEMPLATE lpDialogTemplate, CWnd* pParentWnd = NULL);
BOOL CreateIndirect(HGLOBAL hDialogTemplate, CWnd* pParentWnd = NULL);
```

由于使用此类对话框涉及大量工作，我们将忽略它。

另一种可使用的技术是先创建对话框资源并将类与其关联。要正式创建无模式对话框并使其成为应用程序的一部分，可以调用 **CDialog** 类的 **Create()** 方法。它提供了两种语法，如下所示：

```
BOOL Create(UINT nIDTemplate, CWnd* pParentWnd = NULL);
BOOL Create(LPCTSTR lpszTemplateName, CWnd* pParentWnd = NULL);
```

与 **CDialog** 构造函数一样，*nIDTemplate* 参数是你在可视化创建对话框资源时使用的标识符。如果使用模板中的对话框，请将其名称指定为 *lpszTemplateName* 参数。要有效使用无模式对话框，必须从另一个窗口调用它。否则，你可以直接创建常规对话框。用于调用对话框的对象也负责关闭它（或“清理”它）。因此，调用无模式对话框的类“拥有”它。这意味着你可以将其指定为 *pParentWnd* 参数。

创建无模式对话框时，声明指向其类的指针。然后调用 **Create()** 方法，传递正在使用的标识符或模板。你可以在将作为其父级的类的构造函数中执行此操作。以下是示例：

```
CDialog5Dlg::CDialog5Dlg(CWnd* pParent = NULL)
: CDialog(CDialog5Dlg::IDD, pParent)
{
    **CCoolMode* Cool = new CCoolMode();**

    **Cool->Create(IDD_DLG_MDLS,this);**
}
```

要正式显示该对象，有多种选项。在设计时创建它时，可以将其 **可见** 属性设置为 True（实际上是在应用 **WS_VISIBLE** 样式）。如果未使其可见，或者无模式对话框在特定时间处于隐藏状态，可以以编程方式显示它。

## 实践学习：使用对话框方法

- 1. 要添加新对话框，请显示“添加资源”对话框并双击“Dialog”
- 2. 单击“确定”按钮并按两次 Delete 键以关闭“确定”和“取消”按钮
- 3. 使用“属性”窗口，将对话框的 ID 更改为 **IDD_DLG_FLOATER**，标题更改为 **浮动器**
- 4. 选中 **可见** 复选框或将其设置为 True
- 5. 选中 **工具窗口** 复选框或将其设置为 True
- 6. 将 **边框** 属性设置为 **可调整大小**
- 7. 为对话框添加一个类。将其命名为 CFloaterDlg，并基于 CDialog 类

