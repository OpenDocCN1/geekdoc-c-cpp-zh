

如果你看到的制表符顺序不同，则必须更改它。它确实希望编辑控件在制表符序列中位于旋转按钮之前，因此你需要按希望编号的顺序单击控件来选择它们：确定按钮；取消按钮；编辑控件；旋转按钮；最后是静态控件。因此，制表符顺序将如图 16-9 所示。现在编辑控件被选为旋转按钮的伙伴。

## 生成缩放对话框类

保存资源文件后，你可以在资源编辑器窗格中右键单击对话框并选择添加类。然后你将能够定义与你创建的对话框资源关联的新类。你应该将类命名为 CScaleDialog，并将基类保留为默认值 CDialogEx。单击完成按钮将类添加到 Sketcher 项目。

你需要在对话框类中有一个变量来存储从编辑控件返回的值，因此在类视图中右键单击 CScaleDialog 类名并选择 Ctrl+ 添加变量。新的数据成员是一种特殊类型，称为控件变量，因此首先在添加成员变量向导对话框中单击“控件变量”框。控件变量是要与对话框中的控件关联的变量。从控件 ID 下拉列表中选择 IDC_SCALE 作为 ID，从类别列表框中选择 Value。将变量名输入为 m_Scale。你将存储一个整数缩放值，因此选择 int 作为变量类型。添加成员变量向导显示编辑框，你可以在其中输入变量 m_Scale 的最大值和最小值。对于我们的应用程序，最小值为 1，最大值为 8 是不错的值。请注意，此约束仅适用于 ID 为 IDC_SCALE 的编辑框；旋转控件与其独立。

图 16-10 显示了完成后添加成员变量向导窗口的外观。

![](img/a15a882028969bf2beb78a417e3d0eec_804_0.png)

图 16-10

当你单击完成按钮时，向导将处理输入支持新控件变量所需的代码。

你还需要在对话框类中访问旋转控件，也可以使用添加成员变量向导来创建它。再次在类视图中右键单击 CScaleDialog，选择添加变量...，并在对话框中单击控件变量复选框。将类别选择保留为 Control，并将控件 ID 选择为 IDC_SPIN_SCALE；这对应于旋转控件。类型将自动选择为 CSpinButtonCtrl。现在你可以将变量名输入为 m_Spin，将访问值选择为 protected 并添加适当的注释。当你单击完成按钮时，新变量将添加到 CScaleDialog 类中。

向导添加新成员后，你最终得到的类定义如下：

```
class CScaleDialog : public CDialogEx
{
DECLARE_DYNAMIC(CScaleDialog)

public:
CScaleDialog(CWnd* pParent = NULL); // standard constructor
virtual ~CScaleDialog();

// Dialog Data
enum { IDD = IDD_SCALE_DLG };

protected:
virtual void DoDataExchange(CDataExchange* pDX); // DDX/DDV support

DECLARE_MESSAGE_MAP()
public:
int m_Scale; // Stores the current view scale
protected:
CSpinButtonCtrl m_Spin; // Spin control for view scale
};
```

类定义中有趣的部分已加粗。该类通过 enum 语句与对话框资源关联，使用资源的 ID 初始化 IDD。它包含变量 m_Scale，该变量是类的公共成员，因此你可以直接在 CScaleDialog 对象中设置和检索其值。类的实现中还有一些特殊代码来处理新的 m_Scale 成员。m_Spin 变量引用 CSpinButtonCtrl 对象，因此你可以为旋转控件调用函数。

## 对话框数据交换和验证

类向师已在类中包含一个名为 DoDataExchange() 的虚函数。如果你查看 ScaleDialog.cpp 文件，你会发现实现如下：

```
void CScaleDialog::DoDataExchange (CDataExchange* pDX)
{
CDialogEx::DoDataExchange (pDX);
DDX_Text (pDX, IDC_SCALE, m_Scale);
DDX_MinMaxInt (pDX, IDC_SCALE, 1, 8);
DDX_Control (pDX, IDC_SPIN_SCALE, m_Spin);
}
```

框架会调用此函数来执行对话框变量与对话框控件之间的数据交换。这种机制称为 _对话框数据交换_，通常缩写为 _DDX_。这是一种强大的机制，在大多数情况下可以在对话框及其控件之间自动传输信息，从而省去你亲自编程获取数据的麻烦，就像你在笔宽度对话框中使用单选按钮时所做的那样。

DDX 处理编辑控件与 `CScaleDialog` 类中变量 `m_Scale` 之间的数据传输。传递给 `DoDataExchange()` 函数的变量 `pDX` 控制数据传输的方向。在调用基类 `DoDataExchange()` 函数后，会调用 `DDX_Text()` 函数。后者在 `m_Scale` 变量和编辑控件之间移动数据。

对 `DDV_MinMaxInt()` 函数的调用验证传输的值是否在指定范围内。这种机制称为 _对话框数据验证_，或 _DDV_。`DoDataExchange()` 函数在显示对话框之前自动调用，以将存储在 `m_Scale` 中的值传递给编辑控件。当使用确定按钮关闭对话框时，它会自动再次调用，以将控件中的值传回对话框对象中的变量 `m_Scale`。所有这些都已为你处理好。你只需确保在显示对话框之前将正确值存储在 `m_Scale` 中，并在对话框关闭时安排收集结果即可。

### 初始化对话框

你将使用继承的 `OnInitDialog()` 函数的重写来初始化对话框，就像你为笔宽度对话框所做的那样。这次你将使用它来设置旋转控件。你将稍后在 `Scale` 菜单项的消息处理程序中创建对话框时初始化 `m_Scale` 成员，因为它应设置为视图中存储的缩放值。目前，使用类属性窗格（就像你为前一个对话框所做的那样）向 `CScaleDialog` 类添加 `OnInitDialog()` 函数的重写，并添加代码来初始化旋转控件：

```cpp
BOOL CScaleDialog::OnInitDialog()
{
    CDialogEx::OnInitDialog();

    m_Spin.SetRange(1, 8);    // Set the spin control range

    return TRUE;  // return TRUE unless you set the focus to a control
              // EXCEPTION: OCX Property Pages should return FALSE
}
```

只需添加一行代码。这通过调用其 `SetRange()` 成员为旋转按钮对象设置上限和下限。虽然你已为编辑控件设置了范围限制，但这不会直接影响旋转控件。如果你不在此处限制旋转控件中的值，则会允许旋转控件向编辑控件插入超出限制的值，并且编辑控件会显示一条错误消息。你可以通过在此处注释掉调用 `SetRange()` 的语句并在没有它的情况下试用 Sketcher 来演示这一点。

如果你想使用代码而非将旋转按钮属性中的 Auto buddy 值设置为 True 来设置伙伴控件，则 CSpinButtonCtrl 类有一个成员函数可以做到这一点。你将在 OnInitDialog() 调用后添加以下语句：

```
m_Spin.SetBuddy(GetDlgItem(IDC_SCALE));
```

注意 你可以以编程方式访问对话框中的控件。GetDlgItem() 函数通过 CDialog 和 CDialogEx 从 CWnd 继承，你可以使用此成员检索由作为参数传递的 ID 标识的任何控件的地址。因此，使用 IDC_SPIN_SCALE 作为参数调用 GetDlgItem() 将返回旋转控件的地址。如前所述，控件只是一种专用窗口，因此返回的指针类型为 CWnd*。如果你想调用成员函数，则必须将其强制转换为特定控件适当的类型。在此情况下，类型将为 CSpinButtonCtrl*。

## 显示旋转按钮

当选择 Scale 菜单项或其关联的工具栏按钮时，将显示对话框。通过类的属性窗口向 CSketchView 添加与 ID_VIEW_SCALE 事件对应的 COMMAND 事件处理程序。然后你可以按如下方式添加代码：

```
void CSketchView::OnViewScale()
{
    CScaleDialog dlg;        // Create a dialog object
    dlg.m_Scale = m_Scale;    // Pass the view scale to the dialog
    if(dlg.DoModal() == IDOK)
    {
        m_Scale = dlg.m_Scale;    // Get the new scale
        InvalidateRect(NULL);    // Invalidate the whole window
    }
}
```

你将对话框创建为模态对话框，就像你为笔宽度对话框所做的那样。在 DoModal() 函数调用显示对话框之前，你将 CSketchView 的 m_Scale 成员中的缩放值存储在同名的对话框中；这确保在显示对话框时控件显示当前缩放值。如果使用确定按钮关闭对话框，则将对话框对象的 m_Scale 成员中的新缩放值存储在同名的视图成员中。由于你已更改视图缩放，因此需要使用新缩放值重新绘制视图。对 InvalidateRect() 的调用会执行此操作。不要忘记在 SketchView.cpp 中为 ScaleDialog.h 添加 #include 指令。

