

BOOL CSpinDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CSpinButtonCtrl *m_spinCtrl = new CSpinButtonCtrl;

    SpinCtrl->Create(WS_CHILD | WS_VISIBLE, CRect(60, 10, 80, 35), this, 0x128);

    return TRUE;  // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}

## 实践学习：创建旋转按钮

下面是我们将要设计的对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_526_0.png)

- 1. 在“控件”工具栏上，单击“编辑框”按钮 [abl]，然后在图片控件下方和对话框左侧单击
- 2. 在“控件”工具栏上，单击“旋转按钮” [spin icon]，然后在对话框上单击 IDC_EDIT1 控件右侧
- 3. 在旋转按钮仍被选中的情况下，按住 Ctrl 键不放。单击先前添加的编辑框，然后释放 Ctrl
- 4. 按 Ctrl + C 复制，按 Ctrl + V 粘贴
- 5. 将新粘贴的两个控件向右移动
- 6. 再次按 Ctrl + V 粘贴，并将新控件移动到其他控件的右侧
- 7. 使用“属性”窗口，将控件的标识符从左到右更改为 IDC_EDIT_RED、IDC_SPIN_RED、IDC_EDIT_GREEN、IDC_SPIN_GREEN、IDC_EDIT_BLUE 和 IDC_SPIN_BLUE

## 17.1.3 旋转按钮属性

默认情况下，旋转按钮显示向上和向下指向的箭头。如果要使箭头水平方向，请将 Orientation 属性的值从 Vertical（默认值）更改为 Horizontal。如果以编程方式创建控件，请向其添加 UDS_HORZ 样式。示例如下：

```
SpinCtrl->Create(WS_CHILD | WS_VISIBLE | UDS_HORZ,
CRect(60, 10, 80, 35), this, 0x128);
```

我们已经提到，当用户单击或按住控件上某个箭头时，旋转按钮的值会发生变化。同样，如果要允许用户使用键盘的上下箭头键递增或递减控件的值，请在设计时将 Arrow Keys 属性设置为 True，或添加 UDS_ARROWKEYS 样式。

如前所述，旋转按钮无法向用户显示其值。如果要在控件值递增或递减时告知用户该值，可以添加另一个通常是文本的控件，例如编辑框。此控件称为旋转按钮的伙伴窗口。该控件应定位在旋转按钮的水平一侧。添加该新控件后，应让旋转按钮知道伴随控件位于哪一侧（左侧或右侧）。为此，请在 Alignment 属性中选择适当的值。

如果以编程方式创建控件，要将旋转按钮定位到伙伴窗口的左侧边缘，请添加 UDS_ALIGNLEFT 样式。另一方面，如果要将旋转按钮放在伙伴窗口的右侧，请改用 UDS_ALIGNRIGHT 样式。就像在设计时不能同时应用两种样式一样，在运行时，不要同时添加 UDS_ALIGNLEFT 和 UDS_ALIGNRIGHT 样式。

如果要让旋转按钮使用已存在且先前添加的控件作为其伙伴窗口，请将 Auto Buddy 属性设置为 True，或应用 UDS_AUTOBUDDY 样式。在这种情况下，在添加旋转按钮之前刚刚添加到主机的控件将被用作其伙伴。

在指定哪个控件将成为旋转按钮的伙伴窗口后，当用户单击按钮的箭头时，伙伴将显示其当前值。如果要确保伙伴窗口仅显示整数值（无论是十进制还是十六进制），请将 Set Buddy Integer 属性设置为 True。如果以编程方式创建控件，可以添加 UDS_SETBUDDYINT 样式：

```
SpinCtrl->Create(WS_CHILD | WS_VISIBLE | UDS_SETBUDDYINT,
CRect(60, 10, 80, 35), this, 0x128);
```

当伙伴窗口显示旋转按钮的值且值超过 999 时，如果要使数字用逗号分隔，请将 No Thousands 属性设置为 True。要通过代码应用此属性，请添加 UDS_NOTHOUSANDS 样式。如果不想让千位部分用逗号分隔，请将 No Thousands 属性设置为 False 或省略 UDS_NOTHOUSANDS 样式。

假设你创建一个旋转按钮，并将其值范围指定为 3 到 22，增量为 5。当控件递增到 20 且用户单击向上箭头按钮或按下向上箭头键时，你可以决定递增应停止在 20，或回绕到 22，尽管 22 并非此场景下的有效增量值。控制此行为的能力通过将 Wrap 属性设置为 True 或添加 UDS_WRAP 样式来设置。此行为也适用于值已完全递减的情况。

## 实践学习：设计 UpDown 控件

- 1. 按如下方式安排制表符顺序：

![](img/8d750926e7c1e0d6ded8725292a4384d_528_0.png)

- 2. 单击其中一个旋转按钮将其选中。然后按住 Ctrl 键。单击其他两个旋转按钮将其选中，然后释放 Ctrl
- 3. 在“属性”窗口中，单击 Alignment 组合框的箭头并选择 Right
- 4. 选中 Auto Buddy 复选框或将其值设置为 True
- 5. 选中 Set Buddy Integer 复选框或将其值设置为 True
- 6. 测试应用程序
- 7. 关闭对话框并返回到 MSVC

## 17.1.4 管理 UpDown 控件的方法

我们已经提到，旋转按钮基于 CSpinButtonCtrl 类。该类配备了一个默认构造函数，用于声明 CSpinButtonCtrl 变量或指针，以及用于初始化控件的 Create() 方法。示例如下：

```
BOOL CSpinDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    // CSpinButtonCtrl *SpinCtrl = new CSpinButtonCtrl;

    SpinCtrl->Create(WS_CHILD | WS_VISIBLE | UDS_SETBUDDYINT,
        CRect(60, 10, 80, 35), this, 0x128);

    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

创建控件后，要指示哪个控件将显示旋转按钮的值，我们看到可以使用 **对齐** 或 **自动伙伴** 属性。如果在设计时未执行此操作，并且要显式指定将充当伙伴窗口的控件名称，可以调用 **CSpinButtonCtrl::SetBuddy()** 方法。其语法为：

```
CWnd* SetBuddy(CWnd* pWndBuddy);
```

*pWndBuddy* 参数是将充当伙伴的新控件。下面的示例将对话框上的现有标签（该标签作为静态文本控件创建并标识为 IDC_SPIN_BUDDY）设置为旋转按钮的伙伴窗口：

```
BOOL CSpinDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CSpinButtonCtrl *pSpinCtrl = new CSpinButtonCtrl;
    CStatic *pSpinBuddy;

    SpinCtrl->Create(WS_CHILD | WS_VISIBLE | UDS_SETBUDDYINT,
                     CRect(60, 10, 80, 35), this, 0x128);

    SpinBuddy = reinterpret_cast<CStatic *>(GetDlgItem(IDC_SPIN_BUDDY));
    SpinCtrl->SetBuddy(SpinBuddy);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

如果伙伴窗口已设置，并且要查找执行该角色的控件，可以调用 **CSpinButtonCtrl::GetBuddy()** 方法。其语法为：

```
CWnd* GetBuddy() const;
```

此方法返回充当调用它的旋转按钮的伙伴窗口的控件的句柄。

创建旋转按钮后，应执行的最重要操作之一是指定其最小值和最大值。默认范围是 100（最小值）到 0（最大值）。这会导致旋转按钮以递减方式计数。如果不想要这种（奇怪）行为，必须显式设置较低和较高的值。

要设置旋转按钮的最小值和最大值，请调用 **CSpinButtonCtrl::SetRange()** 或 **CSpinButtonCtrl::SetRange32()** 方法。它们的语法为：

```
void SetRange(int nLower, int nUpper);
void SetRange32(int nLower, int nUpper);
```

在这两种情况下，*nLower* 参数保存最小值，*nUpper* 参数指定最大值。示例如下：

```
BOOL CSpinDlg::OnInitDialog()
{

