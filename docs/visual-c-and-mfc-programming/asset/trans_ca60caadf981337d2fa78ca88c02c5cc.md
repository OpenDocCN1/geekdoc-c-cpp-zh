

+ 5. 按以下方式更改 IDR_MAINFRAME 图标的设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_324_0.png)

+ 6. 显示对话框

## 11.3.3 控件的类名

要创建控件，必须指定其名称。为此，您有多种选择。Win32 库提供了已定义的类名，您可以使用这些类名来创建控件。这些类包括：

| 类名 | 描述 |
| :--- | :--- |
| STATIC | 静态控件可用于显示文本、图画或图片 |
| EDIT | 如其名称所示，编辑控件用于向用户显示文本、向用户请求文本，或两者兼用 |
| RichEdit | 与编辑框类似，富编辑控件显示文本、请求文本，或两者兼用。除了编辑控件的所有功能外，此控件还可以显示使用不同颜色或粗细的字符或单词的格式化文本。段落也可以单独对齐。RichEdit 类名用于使用其类的 Release 1.0 功能创建富编辑控件 |
| RICHEDIT_CLASS | 此控件与 RichEdit 类名使用原因相同，但它基于 Release 2.0 提供了更多文本和段落格式功能 |
| LISTBOX | 列表框是一个显示项目（如文本）的控件，每个项目各自占一行 |
| COMBOBOX | 组合框是编辑控件和列表框的组合。它保存一个项目列表，以便当前选择在控件的编辑框部分显示 |
| SCROLLBAR | 滚动条是一个矩形对象，配备一条两端各带箭头的条。它用于在文档上向左向右或向上向下导航 |
| BUTTON | 按钮是用户单击以启动操作的对象 |
| MDICLIENT | 此类名用于为 MDI 应用程序创建子窗口框架 |

要使用这些类之一，您有多种选择。在设计时，在“控件”工具箱中，单击“自定义控件”按钮，然后单击对话框或窗体。将控件放置在宿主上后，这将显示“属性”窗口，允许您直观地设置控件的特性。

在 Visual C++ .Net 中，“属性”窗口默认显示在 IDE 的右下角。

如果您使用“自定义”按钮创建或设计控件，可以在“属性”窗口的“类名”框中键入上述控件所需的名称。

如果您以编程方式创建控件，请将其名称作为字符串传递给 Create() 或 CreateEx() 方法的 lpszClassName 参数。以下示例将启动一个编辑框：

```
void CSecondDlg::OnThirdControl()
{
    // TODO: Add your control notification handler code here
    CWnd *Memo = new CWnd;

    Memo->Create("BUTTON", );
}
```

您还有另一种选择：声明 WNDCLASS 变量并初始化它，或者调用 AfxRegisterWndClass() 函数并传递所需值。如前一课所示，该函数返回一个字符串。您可以将该字符串作为类名传递给 CWnd::Create() 方法。以下是示例：

```
void Whatever()
{
    // TODO: Add your control notification handler code here
    CWnd *First = new CWnd;
    CString StrClsName = AfxRegisterWndClass(
        CS_VREDRAW | CS_HREDRAW,
        LoadCursor(NULL, IDC_CROSS),
        (HBRUSH)GetStockObject(BLACK_BRUSH),
        LoadIcon(NULL, IDI_WARNING));
    First->Create(StrClsName, );
}
```

您还有另一种选择：将类名指定为 NULL。在这种情况下，编译器将使用默认名称：

```
void Whatever ()
{
    // TODO: Add your control notification handler code here
    CWnd *Second = new CWnd;

    Second->Create(NULL, );
}
```

## 实践学习：创建控件

- 1. 在“控件”工具箱中，单击“自定义控件”按钮，然后单击对话框左上角区域（无需精确，放置在任何位置均可）

- 2. 在对话框上，单击自定义控件将其选中
- 3. 在“属性”窗口中，单击“类”框，键入 **Static** 并按 Enter
- 4. 测试应用程序并返回 MSVC

## 11.3.4 控件的窗口名称

窗口名称是控件出现时在控件上显示的默认字符串。在前面的课程中，我们看到该字符串显示为窗口框架或对话框标题栏上的标题。此属性对不同控件有所不同。

要设置控件的默认文本，可以在创建控件时进行设置，也可以随时更改其文本。同样，这可能取决于控件。要在以编程方式创建控件时设置默认文本，请将字符串值作为 Create() 或 CreateEx() 方法的 lpszWindowName 参数传递。以下是示例：

```
void CSecondDlg::OnThirdControl()
{
    // TODO: Add your control notification handler code here
    CWnd *Memo = new CWnd;
    Memo->Create("EDIT", "Voice Recorder", );
}
```

许多（甚至大多数）控件不使用窗口名称。因此，您可以将其传递为 NULL。

## 实践学习：设置标题

- 1. 在对话框上，单击自定义按钮。然后，在“属性”窗口中，删除“标题”字段的内容。然后，在“类”字段中，键入 **ListBox**
- 2. 测试应用程序并返回 MSVC

## 11.4 控件样式和常用属性

## 11.4.1 子窗口

样式是定义控件外观并可设置其行为的特征。不同控件的样式各不相同，尽管它们共享大多数 Windows 控件共有的一些特征。

您将创建的所有控件都需要由另一个控件承载。在设计过程中，一旦将控件定位在对话框或窗体上，它就会自动获得子控件状态。如果您以编程方式创建控件，要指定它是子控件，请将 WS_CHILD 添加到 dwStyle 参数中。以下是示例：

```
void CSecondDlg::OnFirstControl()
{
    // TODO: Add your control notification handler code here
    CWnd *First = new CWnd;
    CString StrClsName = AfxRegisterWndClass(
        CS_VREDRAW | CS_HREDRAW,
        LoadCursor(NULL, IDC_CROSS),
        (HBRUSH)GetStockObject(BLACK_BRUSH),
        LoadIcon(NULL, IDI_WARNING));

    First->Create(StrClsName, NULL, WS_CHILD );
}

void CSecondDlg::OnSecondControl()
{
    // TODO: Add your control notification handler code here
    CWnd *Second = new CWnd;

    Second->Create(NULL, NULL, WS_CHILD );
}

void CSecondDlg::OnThirdControl()
{
    // TODO: Add your control notification handler code here
    CWnd *Memo = new CWnd;

    Memo->Create("EDIT", "Voice Recorder", WS_CHILD );
}

void CSecondDlg::OnFourthControl()
{
    // TODO: Add your control notification handler code here
    CStatic *Label = new CStatic;

    Label->Create("United Nations", WS_CHILD );
}
```

WS_CHILD 样式在 Win32 库中定义如下：

```
#define WS_CHILD 0x40000000L
```

## 11.4.2 可见性

如果您希望在父窗口出现时向用户显示控件，请在设计时将 Visible 属性设置为 True。如果您以编程方式创建控件，请添加 WS_VISIBLE 样式。以下是示例：

```
void CSecondDlg::OnSecondControl()
{
    // TODO: Add your control notification handler code here
    CWnd *Second = new CWnd;

    Second->Create(NULL, NULL, WS_CHILD | WS_VISIBLE );
}
```

可见性样式定义如下：

```
#define WS_VISIBLE 0x10000000L
```

子样式与可见性样式组合后产生：

4000 0000
| 1000 0000
==========
= 5000 0000

## 实践学习：显示控件

- 1. 确保自定义控件在对话框上被选中后，在“属性”窗口中，将类名设置为 Edit
- 2. 要将子窗口和可见性应用于控件，在“样式”字段中，键入 0x50000000 并按 Enter
- 3. 测试应用程序。在编辑框中，键入一个名称：
- 4. 关闭它并返回 MSVC

![](img/8d750926e7c1e0d6ded8725292a4384d_328_0.png)

## 11.4.3 可用性

默认情况下，控件创建后即可供用户使用。如果它是非静态控件，用户可能可以选择或更改其值。如果您不希望控件立即可用，但又不想隐藏它，可以禁用它。为此，如果您正在设计控件，可以将其 Disable 属性设置为 True 或选中。如果您以编程方式创建控件，请按以下方式添加 WS_DISABLED 样式：

```
void CSecondDlg::OnSecondControl()
{
    // TODO: Add your control notification handler code here
    CWnd *Second = new CWnd;
    Second->Create(NULL, NULL, WS_CHILD | WS_VISIBLE | WS_DISABLED, );
}
```

禁用样式定义如下：

```
#define WS_DISABLED 0x80000000L
```

上述组合将产生：

4000 0000
| 1000 0000
==========
| 0800 0000

