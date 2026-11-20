

void CPenDialog::OnOK()
{
    // Your code for data validation or other actions...

    CDialog::OnOK();    // Close the dialog
}

在复杂的对话框中，您可能希望验证所选选项或已输入的数据是否有效。您可以在此处放置代码来检查对话框的状态并修正数据，甚至在出现问题时保持对话框打开。

调用基类中定义的 OnOK() 函数会关闭对话框，并导致 DoModal() 函数返回 IDOK。因此，您可以使用 DoModal() 返回的值来检测对话框是否通过 OK 按钮关闭。

如我所说，如果您需要在对话框关闭前执行额外的清理操作，也可以以类似方式重写 OnCancel() 函数。请务必在函数实现的末尾调用基类方法。

使用无模式对话框时，必须实现 OnOK() 和 OnCancel() 函数重写，使其调用继承的 DestroyWindow() 来终止对话框。在这种情况下，您不得调用基类的 OnOK() 或 OnCancel() 函数，因为它们不会销毁对话框窗口，而只是使其不可见。

## 支持对话框控件

对于笔对话框，您将把所选笔宽存储在 CPenDialog 类的数据成员 m_PenWidth 中。您可以通过右键单击 CPenDialog 类名称并从上下文菜单中选择来添加该数据成员，也可以按如下方式直接将其添加到类定义中：

```
class CPenDialog : public CDialog
{
// Construction
public:
    CPenDialog(CWnd* pParent = NULL);   // standard constructor

// Dialog Data
enum { IDD = IDD_PENWIDTH_DLG };

int m_PenWidth;    // Record the current pen width

// Plus the rest of the class definition....
};
```

> 注意 如果您确实使用类的上下文菜单来添加 m_PenWidth，请务必在成员变量定义中添加注释。即使成员名称看起来不言自明，养成这个好习惯也是好的。

您将使用 m_PenWidth 数据成员来设置文档中与当前笔宽对应的单选按钮为选中状态。您还将安排对话框中选定的笔宽存储在此成员中，以便在对话框关闭时可以检索它。此时，您可以在 CPenDialog 类构造函数中安排将 m_PenWidth 初始化为 0。

## 初始化控件

您可以通过重写基类 CDialog 中定义的 OnInitDialog() 函数来初始化单选按钮。此函数是响应 WM_INITDIALOG 消息而调用的，该消息在 DoModal() 执行期间、对话框显示之前发送。您可以通过在 CPenDialog 类的属性窗口重写列表中选择 OnInitDialog 来将该函数添加到 CPenDialog 类。OnInitDialog() 新版本的实现如下：

```
BOOL CPenDialog::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Check the radio button corresponding to the pen width
    switch(m_PenWidth)
    {
    case 1:
        CheckDlgButton(IDC_PENWIDTH1,1);
        break;
    case 2:
        CheckDlgButton(IDC_PENWIDTH2,1);
        break;
    case 3:
        CheckDlgButton(IDC_PENWIDTH3,1);
        break;
    case 4:
        CheckDlgButton(IDC_PENWIDTH4,1);
        break;
    case 5:
        CheckDlgButton(IDC_PENWIDTH5,1);
        break;
    default:
        CheckDlgButton(IDC_PENWIDTH0,1);
    }
    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

您应该保留对基类函数的调用，因为它为对话框执行一些必要的设置。switch 语句会根据 m_PenWidth 数据成员中设置的值检查其中一个单选按钮。这意味着您必须在执行 DoModal() 之前安排将 m_PenWidth 设置为合适的值，因为 DoModal() 函数会导致发送 WM_INITDIALOG 消息，从而调用您的 OnInitDialog() 版本。

CheckDlgButton() 函数通过 CDialog 间接从 CWnd 继承。第一个参数标识按钮，第二个参数（类型为 UINT）设置其检查状态。如果第二个参数为 1，则检查第一个参数中指定的 ID 对应的按钮。如果第二个参数为 0，则按钮未被选中。此函数适用于复选框和单选按钮。

### 处理单选按钮消息

显示对话框后，每次单击其中一个单选按钮时，都会生成一条消息并将其发送到应用程序。为了处理这些消息，您可以向 CPenDialog 类添加处理程序。返回到您创建的对话框资源，依次右键单击每个单选按钮，并从弹出菜单中选择“添加事件处理程序”以创建 BN_CLICKED 消息的处理程序。图 18-5 显示了 ID 为 IDC_PENWIDTH0 的按钮的事件处理程序对话框窗口。请注意，我已编辑了处理程序的名称，因为默认名称有点繁琐。

所有这些单选按钮的 BN_CLICKED 事件处理程序实现都类似，因为每个处理程序只是在对话框对象中设置笔宽。例如，IDC_PENWIDTH0 的处理程序如下：

```
void CPenDialog::OnPenWidth0()
{
    m_PenWidth = 0;
}
```

您需要将所有六个处理程序的代码添加到 CPenDialog 类实现中，在 OnPenWidth1() 中将 m_PenWidth 设置为 1，在 OnPenWidth2() 中设置为 2，依此类推。

![](img/285328c3dc38864544b261ce1963585c_1110_0.png)

图 18-5

### 完成对话框操作

现在必须修改 CSketcherDoc 中的 OnPenWidth() 处理程序，以使对话框生效。将以下代码添加到该函数：

```
// Handler for the pen width menu item
void CSketcherDoc::OnPenWidth()
{
    CPenDialog adlg; // Create a local dialog object

    // Set the pen width in the dialog to that stored in the document
    adlg.m_PenWidth = m_PenWidth;

    // Display the dialog as modal
    // When closed with OK, get the pen width
    if (adlg.DoModal() == IDOK)
        m_PenWidth = adlg.m_PenWidth;
}
```

aDlg 对象的 m_PenWidth 成员接收存储在文档 m_PenWidth 成员中的笔宽；您仍需将此成员添加到 CSketcherDoc。DoModal() 函数的调用现在出现在 if 语句的条件中，如果 DoModal() 函数返回 IDOK，则条件为真。在这种情况下，您将检索存储在 aDlg 对象中的笔宽，并将其存储在文档的 m_PenWidth 成员中。如果通过取消按钮、键盘上的 Esc 键或关闭图标关闭对话框，DoModal() 不会返回 IDOK，文档中 m_PenWidth 的值将不会更改。

请注意，即使在 DoModal() 返回值时关闭了对话框，aDlg 对象仍然存在，因此您可以毫无问题地调用其成员函数。aDlg 对象在从 OnPenWidth() 返回时会自动销毁。

要在应用程序中支持可变笔宽，剩下要做的就是更新受影响的类：CSketcherDoc、CElement 和从 CElement 派生的四个形状类。

## 将笔宽添加到文档

您需要将 m_PenWidth 成员添加到文档类，并添加 GetPenWidth() 函数以允许外部访问存储的值。您应该将以下加粗的语句添加到 CSketcherDoc 类定义中：

```
class CSketcherDoc : public CDocument
{
// the rest as before...

protected:
// the rest as before...
int m_PenWidth; // Current pen width

// Operations
public:
// the rest as before...
int GetPenWidth() const // Get the current pen width
{ return m_PenWidth; }

// the rest as before...
};
```

由于它很简单，您可以在类定义中定义 GetPenWidth() 函数，并从中获益于其隐式内联。您仍需要将 m_PenWidth 的初始化添加到 CSketcherDoc 的构造函数中，因此请修改 SketcherDoc.cpp 中的构造函数以将 m_PenWidth 初始化为 0。

## 将笔宽添加到元素

您需要对 CElement 类及其派生的形状类做一些额外工作。CElement 中已经有一个 m_PenWidth 成员，用于存储绘制元素时要使用的宽度，您必须扩展每个元素的构造函数以接受笔宽作为参数，并相应地设置类中的成员。GetBoundRect() 函数

