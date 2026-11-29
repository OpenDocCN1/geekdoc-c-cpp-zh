

接受建议的函数名称并单击 OK。然后单击 Edit Code...

如果你使用的是 MSVC 7，请单击对话框中最左侧的旋转按钮，在“属性”窗口中单击“控件事件”按钮 ![](image) 单击 UDN_DELTAPOS 组合框的箭头并选择列表中的唯一项

- 2. 按如下方式实现事件：

```cpp
void CColorPreviewDlg::OnDeltaposSpinRed(NMHDR *pNMHDR, LRESULT *pResult)
{
    LPNMUPDOWN pNMUpDown = reinterpret_cast<LPNMUPDOWN>(pNMHDR);
    // TODO: Add your control notification handler code here
    int RColor = m_SpinRed.GetPos();
    int GColor = m_SpinGreen.GetPos();
    int BColor = m_SpinBlue.GetPos();

    PreviewColor = RGB(RColor, GColor, BColor);
    UpdatePreview();

    *pResult = 0;
}
```

- 3. 以同样的方式，为 IDC_SPIN_GREEN 和 IDC_SPIN_BLUE 控件添加 UDN_DELTAPOS 事件，并按如下方式实现：

```cpp
void CColorPreviewDlg::OnDeltaposSpinGreen(NMHDR *pNMHDR, LRESULT *pResult)
{
    LPNMUPDOWN pNMUpDown = reinterpret_cast<LPNMUPDOWN>(pNMHDR);
    // TODO: Add your control notification handler code here
    int RColor = m_SpinRed.GetPos();
    int GColor = m_SpinGreen.GetPos();
    int BColor = m_SpinBlue.GetPos();

    PreviewColor = RGB(RColor, GColor, BColor);
    UpdatePreview();

    *pResult = 0;
}
```

```cpp
void CColorPreviewDlg::OnDeltaposSpinBlue(NMHDR *pNMHDR, LRESULT *pResult)
{
    LPNMUPDOWN pNMUpDown = reinterpret_cast<LPNMUPDOWN>(pNMHDR);
    // TODO: Add your control notification handler code here
    int RColor = m_SpinRed.GetPos();
    int GColor = m_SpinGreen.GetPos();
    int BColor = m_SpinBlue.GetPos();

    PreviewColor = RGB(RColor, GColor, BColor);
    UpdatePreview();

    *pResult = 0;
}
```

- 4. 测试应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_536_0.png)

- 5. 测试旋转按钮后，关闭对话框并返回到 MSVC

- 6. 现在我们将实现一个利用 UDN_DELTAPOS 消息的 pNMHDR 参数的练习。创建一个名为 SpinEvent 的新基于对话框的应用程序，不包含关于框

- 7. 删除 TODO 行

- 8. 将 Cancel 按钮的标题更改为 Close

- 9. 在对话框左上部分添加一个编辑框控件 ![ab|] 并将其 ID 更改为 IDC_EDIT

- 10. 在编辑框右侧添加一个旋转按钮 ![spin icon] 并仅将其 ID 更改为 IDC_SPIN

![](img/8d750926e7c1e0d6ded8725292a4384d_536_1.png)

- 11. 为编辑框添加一个控件变量并将其命名为 m_Edit

- 12. 为旋转按钮添加一个控件变量并将其命名为 m_Spin

- 13. 与前一个练习中所做的一样，为旋转按钮触发 UDN_DELTAPOS 事件。

- 14. 更改对话框的 OnInitDialog 事件，并按如下方式实现 UDN_DELTAPOS 消息的事件：

```cpp
BOOL CSpinEventDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);            // Set big icon
    SetIcon(m_hIcon, FALSE);           // Set small icon

    // TODO: Add extra initialization here
    m_Spin.SetRange(12, 185);
    m_Edit.SetWindowText("26");
    return TRUE; // return TRUE unless you set the focus to a control
}
```

```cpp
void CSpinEventDlg::OnDeltaposSpin(NMHDR *pNMHDR, LRESULT *pResult)
{
    LPNMUPDOWN pNMUpDown = reinterpret_cast<LPNMUPDOWN>(pNMHDR);
    // TODO: Add your control notification handler code here
    // Declare a pointer to a CSpinButtonCtrl;
    CSpinButtonCtrl *pSpinner;
    // Get a pointer to our spin button
    pSpinner = reinterpret_cast<CSpinButtonCtrl *>(GetDlgItem(IDC_SPIN));
    // Found out if it is our spin button that sent the message
    // This conditional statement appears useless but so what?
    if( pNMHDR->hwndFrom == pSpinner->m_hWnd )
    {
        // Get the current value of the spin button
        int CurPos = pNMUpDown->iPos;
        // Convert the value to a string
        char StrPos[20];
        sprintf(StrPos, "%d", CurPos);
        // Display the value into the accompanying edit box
        m_Edit.SetWindowText(StrPos);
    }
    *pResult = 0;
}
```

- 15. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_537_0.png)

- 16. 关闭它并返回到 MSVC

## 17.2 上下旋转控件

### 17.2.1 概述

除了旋转按钮之外，Visual C++ 还附带一个提供相同功能的 ActiveX 控件。要使用此对象，可以从“插入 ActiveX 控件”对话框中添加它，其名为 Microsoft 上下旋转控件。如果提供了两个版本，应选择最新版本，通常版本号较高。

Microsoft 上下旋转控件本质上只是一个旋转按钮，但具有真正的可视访问性和快速应用开发 (RAD) 概念。与旋转按钮一样，它配备了两个按钮。每个按钮都有一个显示箭头的小图片（位图）。

我们即将开发的应用程序是为一家 CD 制作小型企业设计的。该公司为自我推广的音乐家和希望销售自己 CD 的小型企业制作光盘。在接收新 CD 订单时，公司收费：

- 每张 CD 20 美元，如果客户订购少于 20 个单位
- 每张 CD 15 美元，如果客户订购最多 50 个单位
- 每张 CD 12 美元，如果客户订购最多 100 个单位
- 每张 CD 8 美元，如果客户订购最多 500 个单位
- 每张 CD 5 美元，适用于超过 500 个单位的任何订单

### 实践学习：使用上下旋转控件

- 1. 创建一个名为 CDPublisher 的新基于对话框的应用程序，并将其标题设置为 Compact Disc Publisher
- 2. 删除 TODO 行和 OK 按钮
- 3. 将 Cancel 按钮的标题更改为 Close
- 4. 向对话框添加一个图片控件。将其 Color 属性设置为 Etched 并选中 Modal Frame 复选框

![](img/8d750926e7c1e0d6ded8725292a4384d_538_0.png)

从左到右的编辑框名称分别为 IDC_EDIT_QTY、IDC_UNITPRICE 和 IDC_TOTALPRICE

- 6. 为 IDC_EDIT_QTY 控件添加一个 CString 变量并将其命名为 m_EditQuantity
- 7. 为 IDC_UNITPRICE 控件添加一个 CString 变量并将其命名为 m_UnitPrice
- 8. 为 IDC_TOTALPRICE 控件添加一个 CString 变量并将其命名为 m_TotalPrice
- 9. 访问 CCDPublisherDlg 类的源代码，并在其构造函数中将编辑框初始化为 1 或 $20.00

```cpp
CCDPublisherDlg::CCDPublisherDlg(CWnd* pParent /*=NULL*/)
: CDialog(CCDPublisherDlg::IDD, pParent)
{
//(AFX_DATA_INIT(CCDPublisherDlg)
m_EditQuantity = _T("");
m_UnitPrice = _T("$20.00");
m_TotalPrice = _T("$20.00");
//)AFX_DATA_INIT
// Note that LoadIcon does not require a subsequent DestroyIcon in Win32
m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}
```

- 10. 全部保存

### 17.2.2 使用上下旋转控件

要向应用程序提供上下旋转控件，请显示“插入 ActiveX 控件”对话框，选择 Microsoft 上下旋转控件 6.0 并单击 OK。如果你计划在代码中引用该控件，可以为其添加变量。执行此操作时，Visual C++ 将创建甚至实现其类，提供其所有代码（头文件和源文件）。你随后会发现，上下旋转控件基于 CUpDown 类，而 CUpDown 类本身基于 CWnd，因此使用 CWnd 属性和方法非常方便。

与旋转按钮一样，上下旋转控件无法向用户显示其值。如果你希望有一个伴随控件来扮演该角色，应将新的上下旋转控件放置在文本型控件（例如编辑框）旁边。你可以选择将上下旋转控件定位在伙伴控件的左侧或右侧。

将上下旋转控件放置在父窗口上后，默认情况下，其箭头按钮向上和向下指。如果你希望箭头向左和向右指，请更改 Orientation 属性的值。

为了更轻松地配置上下旋转控件，你可以以可视方式设置其范围值。最小值使用 Min 编辑框设置，最大值在 Max 编辑框上设置。要以编程方式更改最小值，请调用 SetMin() 方法。同样，最大值可以通过调用 SetMax() 方法更改。示例如下：

```cpp
void CDlgSpin::OnConfigureUpDown()
{
    // TODO: Add your control notification handler code here
    m_UpDown.SetMin(12);
    m_UpDown.SetMax(250);
}
```

要获取上下旋转控件的最小值，请调用 GetMin() 方法。要获取上下旋转控件的最大值，请调用 GetMax() 方法。

设置最小值和最大值后，你可以指定应用程序启动时上下旋转控件将保持的初始值。此值使用 Value 编辑框设置，且必须在 (Min, Max) 范围内。要通过代码更改值，请调用 SetValue() 方法并传递所需但有效的值。示例如下：

```cpp
void CDlgSpin::OnConfigureUpDown()
{
    // TODO: Add your control notification handler code here
    m_UpDown.SetMin(12);
    m_UpDown.SetMax(250);
```

