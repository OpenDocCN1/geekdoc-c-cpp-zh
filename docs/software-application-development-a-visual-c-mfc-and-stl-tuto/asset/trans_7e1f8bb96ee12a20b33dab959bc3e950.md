

| 编号 | 派生块类（基类：CBlock） | 对话框类（基类：CDialog） |
|---|---|---|
| 1 | CConstantBlock | CConstantBlockDialog |
| 2 | CDerivativeBlock | CDerivativeBlockDialog |
| 3 | CDivideBlock | CDivideBlockDialog |
| 4 | CGainBlock | CGainBlockDialog |
| 5 | CIntegratorBlock | CIntegratorBlockDialog |
| 6 | CLinearFnBlock | CLinearFnBlockDialog |
| 7 | COutputBlock | COutputBlockDialog |
| 8 | CSignalGeneratorBlock | CSignalGeneratorBlockDialog |
| 9 | CSubsystemBlock | CSubsystemBlockDialog |
| 10 | CSubsystemInBlock | CSubsystemInBlockDialog |
| 11 | CSubsystemOutBlock | CSubsystemOutBlockDialog |
| 12 | CSumBlock | CSumBlockDialog |
| 13 | CTransferFnBlock | CTransferFnBlockDialog |

基类 CBlock 的所有派生块类及其对应的基类 CDialog 的对话框类均如表 9.1 所示：上述六步流程需对所有 CBlock 派生类执行，详情见后续说明。

## 9.3.1 常量块对话框

以下六个步骤说明了如何为常量块实现基于对话框窗口的功能，涉及两个关键类：CConstantBlock 和 CConstantBlockDialog。

### 9.3.1.1 插入新对话框窗口并添加控件

在 ResourceView 窗格中右键单击 Dialog 并选择 Insert Dialog 来插入新对话框：IDD_DIALOG1 将出现在 Dialog 目录中。通过右键单击对话框窗口本身来激活 Dialog Properties 窗口并重命名它，更改 ID 以反映对话框窗口的性质，例如，针对常量块对话框窗口的 IDD_CONSTANT_BLK_DLG。保留对话框上的 OK 和 Cancel 按钮，并从控件工具栏添加控件，如表 9.2 所示，并将它们放置在对话框窗口上，如图 9.1 所示。

当可执行文件运行时，标题 Dialog 将出现在窗格的实际标题部分。在 Dialog 窗口上右键单击以更改对话框窗口的标题属性，以反映窗口的用途，例如，ConstantBlockDialog。

通过右键单击对话框添加对话框属性，选择样式选项卡，并打开最大化和最小化按钮，为 ConstantBlockDialog 添加最大化和最小化按钮。

指定控件制表符顺序：选择 Layout/Tab Order 并按所需顺序单击数字。通过右键单击对话框窗口并单击检查助记键来检查助记键（如果它们表示相同的对话框控件，则保留重复项）。

### 9.3.1.2 将类附加到对话框窗口

在工作区窗格的 ResourceView 选项卡中选择 IDD_CONSTANT_BLK_DLG 资源，以在编辑器区域显示相应的对话框窗口，并右键单击对话框框以调用

| 对象 | 属性 | 设置 |
|---|---|---|
| 静态文本 | ID | ID_CONSTANT_BLK_DLG_TXT |
| | 标题 | Enter constant\\value/vector/matrix: |
| 编辑框 | ID | ID_CONSTANT_BLK_DLG_VALUE |
| | 多行 | 已选中 |
| | 水平滚动 | 已选中 |
| | 垂直滚动 | 已选中 |
| | 要返回 | 已选中 |
| 按钮 | ID | ID_CONSTANT_BLK_DLG_BTN_OK |
| | 标题 | &OK |
| 按钮 | ID | IDCANCEL |
| | 标题 | &Cancel |

![](img/6111abe16905abce988c6281cdf49178_245_0.png)

图 9.1 显示了按表 9.2 指定的控件的 ConstantBlockDialog 窗口。

![](img/6111abe16905abce988c6281cdf49178_245_1.png)

图 9.2 为 IDD_CONSTANT_BLK_DLG 资源添加类对话框窗口。

ClassWizard。将出现一个消息框（图 9.2），内容为："IDD_CONSTANT_BLK_DLG 是一个新资源。由于它是一个对话框资源，您可能希望为其创建一个新类。您也可以选择一个现有类。" 创建一个名为 CConstantBlockDialog、基类为 CDialog 的新类。

### 9.3.1.3 将变量附加到对话框窗口控件

打开 ClassWizard 并选择成员变量选项卡，将类名选择为 CConstantBlockDialog，因为要添加的变量与对话框窗口控件相关。选择

| 控件 | 变量名 | 类别 | 类型 |
|---|---|---|---|
| ID_CONSTANT_BLK_DLG_VALUE | m_strConstValue | 值 | CString |

应向其添加变量的控件的 ID，单击添加变量，并按表 9.3 所示指定详细信息。

向 CConstantBlock 类添加一个相同 CString 类型和名称的私有成员变量 "m_strConstValue"，因为该变量将使用对话框类的值进行更新。CConstantBlock 类的其他变量 "scalar_const"、"vector_const" 和 "matrix_const" 可以合并为一个 (double) 变量 "m_dConstMatrix"，因为出于一致性原因，未来所有数值数据都将被视为 double 类型矩阵。

### 9.3.1.4 向对话框窗口按钮添加功能

IDD_CONSTANT_BLK_DLG 对话框窗口的两个按钮是 OK 和 Cancel。如表 9.4 所示，为 OK 按钮添加事件处理程序函数，但保留 Cancel 按钮的当前事件处理程序函数为 OnCancel()，因为它已经调用 CDialog::OnCancel() 函数，因此不需要新代码。按如下所示编辑 OnConstantBlkDlgBtnOk() 函数以调用 UpdateData()，其中布尔参数指示对话框框是正在初始化 (FALSE) 还是正在检索数据 (TRUE) [1]；此处 TRUE 意味着对话框窗口控件值已更新到基础对话框类变量值。

```cpp
void CConstantBlockDialog::OnConstantBlkDlgBtnOk()
{
    // TODO: Add your control notification handler code here
    // Diagram Eng (start)
    //AfxMessageBox("\n CConstantBlockDialog::OnConstantBlkDlgBtnOk() \n", MB_OK, 0);
    // Update variable values with the Dlg Wnd control values
    UpdateData(TRUE);
    // Close the dialog wnd with OnOK()
    OnOK();
    // Diagram Eng (end)
}
```

| 对象 | ID | 类 | COMMAND 事件处理程序 |
|---|---|---|---|
| OK 按钮 | ID_CONSTANT_BLK_DLG_BTN_OK | CConstantBlockDialog | OnConstantBlkDlgBtnOk() |
| 取消按钮 | IDCANCEL (默认) | CDialog | OnCancel() |

### 9.3.1.5 向初始化变量添加功能

对话框窗口参数可以通过与特定对话框类的 WM_INITDIALOG 消息关联的 OnInitDialog() 消息处理函数来设置。如果用户希望显示一个每次调用对话框窗口时都必须出现默认值或设置的对话框窗口，这很方便。例如，如果各种复选框应显示为未选中，或者默认消息应放置在编辑框中以提示用户操作，或者控件应可见但禁用，则可以使用 OnInitDialog() 函数来提供这种一致的默认显示。

但是，如果对话框窗口用于获取用户输入并反映其类的变量的当前状态，例如，ConstantBlockDialog 窗口可能需要显示与 CConstantBlock 类关联的 CConstantBlockDialog 类的常量变量值，则可以使用 OnInitDialog() 函数，但有必要获取其应显示成员变量的类的引用。而不是使用 OnInitDialog() 函数，这里采用了一种替代方法，涉及以下步骤：

- 1. 在类构造函数中初始化 CBlock 派生类的成员变量。
- 2. 在 BlockDlgWndParameterInput() 函数中创建对话框对象。
- 3. 将 CBlock 派生类的变量值分配给 CDialog 派生类。

然后，如果对话框窗口变量值发生更改，这些值将在 BlockDlgWndParameterInput() 函数中更新到派生 CBlock 类的变量。如果对话框窗口关闭并稍后重新打开，正确的 CBlock 派生类成员值将在对话框窗口中反映。

CConstantBlock 和 CConstantBlockDialog 类的成员变量是 CString "m_strConstValue"（出于方便起见，名称共享）。按以下代码中粗体所示，在 CConstantBlock 构造函数中初始化此变量。

```
CConstantBlock::CConstantBlock(CSystemModel *pParentSystemModel, CPoint
blk_pos, EBlockShape e_blk_shape) :
CBlock(pParentSystemModel, blk_pos, e_blk_shape)
{
    SetBlockName("constant_block");

    // Set the constant scalar/vector/matrix CString value.
    m_strConstValue = "1";

    // Create an output port
    CPort *p_output_port = new CPort(*this);

    // Set port properties
    p_output_port->SetPortName(""); // "_" indicates no sign operation
    performed on the output signal
    p_output_port->SetPortPositionAngle(0.0); // port posn angle
    0 degrees, i.e. right side.
    p_output_port->CalculatePortPosition();
    p_output_port->SetPortArrowDirection(e_right_arrow);

    // Add the port to the vector of ports
    GetVectorofOutputPorts().push_back(p_output_port);
}
```

### 9.3.1.6 添加重写的 BlockDlgWndParameterInput() 函数

首先向 CBlock 类添加一个虚拟公共成员函数，原型为：virtual void CBlock::BlockDlgWndParameterInput(void)。这将由所有

