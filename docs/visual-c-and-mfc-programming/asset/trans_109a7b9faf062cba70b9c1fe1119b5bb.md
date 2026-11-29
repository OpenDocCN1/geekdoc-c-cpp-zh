

void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, double& value );
void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, COleCurrency& value );
void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, COleDateTime& value );

第一个参数 pDX 是指向 CDataExchange 的指针。第二个参数 nIDC 是你想要引用的控件的标识符。第三个参数 value 是你之前声明的值变量的名称。

如果控件持有有效值，且你需要，可以同时声明控件变量和值变量。示例如下：

```
class CExchangeDlg : public CDialog
{
    ...
public:
    CStatic stcAdvanced;
    CString valAdvanced;
    CString stFullName;
};
```

映射此类变量时，为控件变量调用 DDX_Control()，为值变量单独调用 DDX_X()。由于控件有多种 DDX_ 函数类型，X 代表所引用控件的类型。

与 DDX_Control() 类似，DDX_X() 函数可为每个你打算映射到控件的变量进行调用，此操作在 CWnd::DoDataExchange() 事件中执行。此 CDataExchange 指针作为第一个参数传递给 DDX_X() 函数。该参数允许对话框更新控件所持有的值。

再次强调，避免手动声明和映射值变量。相反，请使用（MSVC 6）类向导或（MSVC 7）添加成员变量向导，添加你想要与基于对话框的对象上的控件关联的变量。

## 实践学习：添加值变量

- 1. 从“资源视图”选项卡打开 IDD_CIRCULAR 对话框，并根据需要调整控件的位置和尺寸

![](img/8d750926e7c1e0d6ded8725292a4384d_418_0.png)

- 2. 若要声明值变量，在对话框上，右键单击顶部 Radius 右侧的编辑框，然后单击“添加变量...”

- 3. 单击“类别”组合框的箭头并选择“值”。在“变量类型”组合框中，如有需要，选择 CString。在“变量名”编辑框中，键入 m_szCircleRadius

![](img/8d750926e7c1e0d6ded8725292a4384d_419_0.png)

- 4. 单击“完成”

- 5. 同样地，为每个编辑框添加一个 CString 值变量。从上到下，依次将它们命名为 m_szCircleCircumference、m_szCircleCircumference、m_szCircleArea、m_szEllipseRadius、m_szEllipseRadius、m_szEllipseCircumference 和 m_szEllipseArea

- 6. 打开 Circular.h 头文件并检查新的值变量

- 7. 同时打开 Circular.cpp 源文件并检查 DoDataExchange() 事件的内容。

### 14.1.5 控件事件处理程序

如我们在介绍消息时所回顾的，事件是由生成的消息导致的操作。由于控件有多种类型，控件上甚至所考虑的窗口类型也有不同类型的消息可用。在将控件添加到应用程序后，无论是通过可视方式添加还是动态创建，你还将决定如何处理用户可在控件上执行的可能操作。

为消息编写事件有多种方式。如果消息是从类发送的，首先在类视图中选择该类。然后，在“属性”窗口中，根据你想要编写的成员函数类型，单击“事件”、“消息”或“重写”按钮。

用户可在控件上执行的最常见操作之一是单击它。接收单击消息的对象范围从静态控件到命令按钮，我们稍后将看到。要为位于基于对话框的对象上的控件生成代码，请显示其父窗口。然后，右键单击控件，在快捷菜单上单击“添加事件处理程序”。这将显示事件处理程序向导，其中包含你配置事件所需设置或选择的所有信息。在为事件指定必要项目后，单击“添加并编辑”。这将带你进入代码编辑器中的新事件，你可以在其中编写事件的其余代码。如果你使用向导生成事件，必要的参数和部分事件代码将提供给你。如果你决定从头编写事件，则需要特别记住事件的参数，否则代码可能根本无法工作。

## 实践学习：生成事件

- 1. 从“资源视图”选项卡显示 IDD_QUADRILATERAL 对话框。在对话框上，右键单击“边”右侧的编辑框，然后单击“添加事件处理程序...”

![](img/8d750926e7c1e0d6ded8725292a4384d_420_0.png)

- 2. 查看编辑框的消息类型。单击“取消”

- 3. 右键单击顶部“计算”控件，然后单击“添加事件处理程序...”

- 4. 阅读并接受向导中设置的所有内容

- 5. 单击“添加并编辑”

- 6. 同样地，为 IDD_QUADRILATERAL、IDD_CIRCULAR 和 IDD_G3D 对话框的所有“计算”控件生成事件

- 7. 保存全部

## 14.2 控件管理

### 14.2.1 控件的标识符

到目前为止，我们已了解为应用程序可视添加或动态创建控件的各种技术。我们还了解到，每个控件都应有标识符。事实上，如果你想避为控件提供标识符，可能需要使用 Win32 API 的 CreateWindow() 或 CreateWindowEx() 函数来创建控件。我们了解到，标识符可以通过“属性”窗口、使用“资源符号”对话框、使用“字符串表”或在动态创建控件时来创建。我们还了解了如何为 MFC 控件声明或添加控件变量。

假设一个带有标识符的控件已添加到对话框，但出于你认为必要的任何原因，你想更改该标识符。为此，你将调用 CWnd::SetDlgCtrlID() 方法。其语法为：

```
int SetDlgCtrlID(int nID);
```

此方法分配或更改调用它的控件的标识符。假设控件的控件变量名为 m_Edition，你可以按如下方式为其分配新标识符：

```
BOOL CDlgControls::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here

    m_Edition.SetDlgCtrlID(0x1882);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

如果已创建控件且你需要其标识符，可以通过调用 CWnd::GetDlgCtrlID() 方法来查找。其语法为：

```
int GetDlgCtrlID() const;
```

此方法仅返回调用它的控件的标识符。该值以整数形式返回。你将大多使用此方法来查找控件的标识符是否与用户刚刚访问的标识符匹配。

## 实践学习：使用控件标识符

- 1. 启动一个名为 Identification 的新 MFC 应用程序，并将其创建为基于对话框且不带关于框
- 2. 删除 TODO 行、确定按钮和取消按钮
- 3. 从控件工具箱添加四个自定义控件，并在对话框上水平绘制它们，如下所示：

![](img/8d750926e7c1e0d6ded8725292a4384d_421_0.png)

- 4. 将顶部三个自定义控件的类名设置为 ScrollBar
- 5. 将底部自定义控件的类名设置为 `Static` 并将其 `Caption` 更改为 `Burkina Faso`
- 6. 向顶部控件添加一个 `CScrollBar 控件变量` 并将其命名为 `m_ScrollRed`（如果你使用的是某些版本的 MSVC 7 且类名未选择为 `CScrollBar`，则可能需要手动输入；如果你使用的是 MSVC 6，则只需将类名选择为 `CScrollBar`）
- 7. 向从上往下数第二个控件添加一个 `CScrollBar 控件变量` 并将其命名为 `m_ScrollGreen`
- 8. 向从上往下数第三个控件添加一个 `CScrollBar 控件变量` 并将其命名为 `m_ScrollBlue`
- 9. 向底部控件添加一个 `CStatic 控件变量`（如果你使用的是某些版本的 MSVC 7 且类名未选择为 `CStatic`，则可以手动输入；如果你使用的是 MSVC 6，则应选择 `CStatic` 类名）并将其命名为 `m_Country`
- 10. 若要更改顶部三个控件的标识符，请访问对话框的 `OnInitDialog()` 事件，并为每个控件调用 `SetDlgCtrlID()` 方法，分别赋予 `1804`、`6255` 和 `42` 的值

```
BOOL CIdentificationDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);         // Set big icon
    SetIcon(m_hIcon, FALSE);        // Set small icon

    // TODO: Add extra initialization here
    m_ScrollRed.SetDlgCtrlID(1804);
    m_ScrollGreen.SetDlgCtrlID(6255);
    m_ScrollBlue.SetDlgCtrlID(42);

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

- 11. 当用户单击其中一个滚动条时，我们需要知道是哪一个被单击了，并相应地显示一条消息
- 使用“消息”按钮 [图标] 为对话框生成 `WM_HSCROLL` 消息以 `<添加>` 一个 `OnHScroll` 事件。
- 12. 按如下方式实现：

```
void CIdentificationDlg::OnHScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar)
{
    // TODO: Add your message handler code here and/or call default
    CFont font;

    // Change the font of the label based on which scroll bar was clicked
    if (pScrollBar->GetDlgCtrlID() == 1804 )
    {
        font.CreatePointFont(260, "Garamond");
        m_Country.SetFont(&font);
    }
    else if (pScrollBar->GetDlgCtrlID() == 6255 )
    {
        font.CreatePointFont(220, "Arial");
        m_Country.SetFont(&font);
    }
```

