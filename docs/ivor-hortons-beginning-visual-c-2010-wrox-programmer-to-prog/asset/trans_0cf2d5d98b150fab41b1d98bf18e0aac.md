

```
CTaskDialog(
    const CString& content,        // Content of the dialog
    const CString& maininstr,      // Main instruction in the dialog
    const CString& title,          // Title bar text
    int buttons = TDCBF_OK_BUTTON|TDCBF_CANCEL_BUTTON, // Buttons in the dialog
    int nOptions = TDF_ENABLE_HYPERLINKS|TDF_USE_COMMAND_LINKS, // Dialog options
    const CString& footer = _T("")    // Footer string in the dialog
);
```

请注意，此处的默认按钮值与 ShowDialog() 函数不同。这里的默认值是针对“确定”和“取消”按钮，而不是“是”和“否”按钮。使用此构造函数的示例如下：

```
CTaskDialog scaleDlg(
    _T("Choose the View Scale"),
    _T("Click on the view scale you want:"),
    _T("View Scale Selector"));
```

使用此构造函数时，通常在显示对话框之前通过调用成员函数来自定义对象。

更全面的构造函数添加了两个参数，用于指定一组命令控件的 ID：

```
CTaskDialog(
    const CString& content,        // Content of the dialog
    const CString& maininstr,      // Main instruction in the dialog
    const CString& title,          // Title bar text
    int nIDCommandFirst,           // String ID of the first command
    int nIDCommandLast,            // String ID of the last command
    int buttons,                   // Buttons in the dialog
    int nOptions = TDF_ENABLE_HYPERLINKS|TDF_USE_COMMAND_LINKS, // Dialog options
    const CString& footer = _T("")    // Footer string in the dialog
);
```

如您所见，此种情况下没有默认按钮值。此构造函数生成的对象封装了一个与 ShowDialog() 函数生成的对话框类似的对话框。

## 添加单选按钮

您可以使用 AddRadioButton() 函数向 CTaskDialog 对象添加单选按钮。以下是向在上一节中创建的 scaleDlg 对象添加单选按钮的方法：

```
const int SCALE_1(1001), SCALE_2(1002), SCALE_3(1003), SCALE_4(1004);
scaleDlg.AddRadioButton(SCALE_1, _T("View scale 1"));
scaleDlg.AddRadioButton(SCALE_2, _T("View scale 2"));
scaleDlg.AddRadioButton(SCALE_3, _T("View scale 3"));
scaleDlg.AddRadioButton(SCALE_4, _T("View scale 4"));
int result = scaleDlg.DoModal();
```

第一条语句定义了四个整数常量，用于标识单选按钮。AddRadioButton() 函数被调用四次以添加四个单选按钮，每个按钮由第一个参数标识，每个按钮的标注由第二个参数指定。执行此片段（紧接上一节中创建 scaleDlg 的语句之后），将显示图 18-12 所示的对话框。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1129_0.png)

图 18-12

默认情况下选中第一个单选按钮。如果希望默认选中不同的单选按钮，可以在显示对话框之前为该对话框调用 SetDefaultRadioButton() 函数。例如：

```
scaleDlg.SetDefaultRadioButton(SCALE_3);
```

该函数的参数是您要设置为默认选定项的按钮 ID。

您可以通过调用 CTaskDialog 对象的 RemoveAllRadioButtons() 函数来移除其中的所有单选按钮。如果您希望在重新显示对话框之前添加一组不同的单选按钮，则需要执行此操作。

## 获取单选按钮的输出

您可以通过为对话框对象调用 GetSelectedRadioButtonID() 函数，获取对话框关闭时所选单选按钮的 ID。以下是从 scaleDlg 获取输出的方法：

```
if(scaleDlg.DoModal() == IDOK)
{
    switch(scaleDlg.GetSelectedRadioButtonID())
    {
    case SCALE_1:
        m_Scale = 1;
        break;
    case SCALE_2:
        m_Scale = 2;
        break;
    case SCALE_3:
        m_Scale = 3;
        break;
    case SCALE_4:
        m_Scale = 4;
        break;
    }
}
```

通过为 scaleDlg 调用 DoModal() 来显示对话框。您只希望在使用“确定”按钮关闭对话框时才检查对话框中单选按钮的状态，if 语句用于验证 DoModal() 的返回值是否对应“确定”按钮。GetSelectedRadioButtonID() 函数返回所选单选按钮的 ID，因此 switch 语句根据返回的 ID 设置 m_Scale 成员的值。

CTaskDialog 类是 AfxMessageBox() 函数的一个便捷且更灵活的替代方案，尤其是在您希望在传递消息的同时获取用户输入时。CTaskDialog 类还定义了许多其他函数，用于操作和更新我在此处描述的对话框。但是，使用工具箱创建对话框资源可为您提供更广泛的控件范围，并在对话框布局方面给予您完全的灵活性。此外，当您在需要在 Windows XP 或更早操作系统上运行的应用程序中使用 CTaskDialog 类时，必须在尝试使用该类之前调用 IsSupported() 函数来验证该类是否受支持，并且在不受支持时需要为替代对话框创建过程进行编程。出于这些原因，您会发现大多数对话框最好是作为对话框资源或通过 AfxMessageBox() 来创建。

## 使用状态栏

由于每个视图现在都独立缩放，因此有必要显示当前视图的缩放比例。一种便捷的方法是在每个视图窗口的状态栏中显示缩放比例。Sketcher 主应用程序窗口默认创建了一个状态栏。通常，状态栏出现在应用程序窗口底部，位于水平滚动条下方，但也可以将其安排在客户区顶部。状态栏被分为称为“窗格”的段落；Sketcher 主应用程序窗口中的状态栏有四个窗格。左侧窗格包含文本“就绪”，其余三个是右侧的凹陷区域，用作指示灯，以记录大写锁定、数字锁定和滚动锁定是否生效。

您可以向应用程序向导默认提供的状态栏写入内容，但需要访问应用程序 CMainFrame 对象的 m_wndStatusBar 成员，因为它代表该状态栏。由于它是类的受保护成员，您必须在类外部添加一个公共成员函数来修改状态栏，或者添加一个成员以返回对 m_wndStatusBar 的引用。

您可能有多个相同草图的视图，每个视图都有自己的视图比例，因此您确实希望将缩放比例的显示与每个视图关联起来。我们的方法是为每个子窗口提供自己的状态栏。CMainFrame 中的 m_wndStatusBar 对象是 CMFCStatusBar 类的一个实例。您可以使用同一个类在视图窗口中实现自己的状态栏。

### 向框架添加状态栏

CMFCStatusBar 类定义了一个带有多个窗格的控件栏，用于显示信息。我们将以非常简单的方式使用它，但 CMFCStatusBar 类提供了大量高级功能，包括在状态栏窗格中显示图标的能力。有关此内容的更多信息，请查阅 CMFCStatusBar 类的 Visual C++ 2010 文档。

使用 CMFCStatusBar 的第一步是向 CChildFrame（即视图的框架窗口）的定义中添加一个状态栏数据成员。将以下声明添加到类的 public 部分：

```
CMFCStatusBar m_StatusBar; // Status bar object
```

> **注意** 状态栏应是框架的一部分，而不是视图的一部分。您不希望能够滚动状态栏或在其上绘制。它们应保持固定在窗口底部。如果将状态栏添加到视图，它将出现在滚动条内部，并且在滚动视图时会随之滚动。在包含状态栏的视图部分上绘制会导致栏重新绘制，从而引起烦人的闪烁。将状态栏作为框架的一部分可以避免这些问题。

### 创建状态栏窗格

要在状态栏中创建窗格，请为状态栏对象调用 SetIndicators() 函数。该函数需要两个参数：一个类型为 UINT 的指示器 const 数组以及数组中的元素个数。数组中的每个元素都是一个资源符号，它将与状态栏中的一个窗格关联，并且每个资源符号在资源字符串表中必须有一个条目，该条目将作为窗格中的默认文本。存在标准资源符号，例如 ID_INDICATOR_CAPS 和 ID_INDICATOR_NUM，分别用于标识大写锁定和数字锁定键的指示器，如果您查看 CMainFrame 类中 OnCreate() 函数的实现，可以看到它们的使用情况。它们也出现在字符串表资源中。

您可以通过扩展资源视图中的字符串表资源来创建自己的指示器资源符号：单击 ▽ 符号，双击字符串表条目以显示表格，然后按插入键。如果在表格中右键单击新条目并从菜单中选择“属性”，则可以将 ID 更改为 ID_INDICATOR_SCALE，将标题更改为 View Scale : 1。

应在显示可见视图窗口之前初始化 m_StatusBar 数据成员。因此，使用 CChildFrame 类的“属性”窗口，您可以向该类添加一个函数，该函数将在应用程序收到 WM_CREATE 消息（即窗口即将创建时）时调用。将以下代码添加到 OnCreate() 处理程序中：

```
int CChildFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if(CMDIChildWndEx::OnCreate(lpCreateStruct) == -1)
    return -1;

// Create the status bar
static UINT indicators[] = { ID_INDICATOR_SCALE };
m_StatusBar.Create(this);
m_StatusBar.SetIndicators(indicators, sizeof(indicators)/sizeof(UINT));
m_StatusBar.SetPaneStyle(0, SBPS_STRETCH); // Stretch the first pane
}
return 0;
```

生成的代码未加粗。对基类版本的 OnCreate() 函数有一个调用，它负责创建视图窗口的定义。重要的是不要删除此函数调用；否则，窗口将不会被创建。

