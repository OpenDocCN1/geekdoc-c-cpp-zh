

```
CDialog::OnTimer(nIDEvent);
}
```

- 15. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_566_0.png)

- 16. 测试应用程序后，关闭它

## 18.2 进度控件

### 18.2.1 概述

进度控件用于显示活动的进展，尤其是长时间操作。与标签控件类似，进度控件仅用于向用户显示信息，用户无法直接更改它。

### 实践学习：介绍进度条

- 1. 启动一个名为 PClock 的新 MFC 应用程序
- 2. 将其创建为不带关于框的对话框
- 3. 删除 TODO 行，并按如下方式更改 IDR_MAINFRAME 的设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_566_1.png)

- 4. 在对话框左侧添加三个静态文本控件，从上到下的标题分别为 Hours:、Minutes: 和 Seconds:

### 18.2.2 进度条属性

要创建进度控件，在控件工具箱中，可以单击进度按钮 ![]( )，然后在父窗口的所需区域单击。进度控件基于 **CProgressCtrl** 类，可帮助您动态创建控件。

将进度控件添加到宿主后，默认情况下它为水平方向。如果要使进度控件垂直，请检查其 Vertical 属性或将其设置为 True。如果您正在动态创建控件并希望其垂直，请向其添加 PBS_VERTICAL 样式。

进度条在较长或较高的矩形内显示常规小矩形。这个外部矩形充当它们的边框。如果不想要分隔控件的边框，请取消选中默认选中的 Border 属性或将其设置为 False。小矩形彼此分离。如果不想显示小矩形，可以通过检查 Smooth 属性或将其设置为 True 来创建平滑进度条。这相当于添加 PBS_SMOOTH 样式。

### 实践学习：创建进度条

![](img/8d750926e7c1e0d6ded8725292a4384d_567_1.png)

- 1. 从控件工具箱中，单击进度按钮 ![]( )，然后单击 Hours 标签的右侧
- 2. 使用属性窗口，检查其 Smooth 复选框或将其设置为 True
- 3. 将其 ID 更改为 IDC_PRGS_HOURS
- 4. 同样，在 Minutes 标签的右侧添加一个平滑进度条。将其 ID 更改为 IDC_PRGS_MINUTES
- 5. 再次，在 Seconds 静态控件的右侧添加一个平滑进度控件，并将其 ID 更改为 IDC_PRGS_SECONDS
- 6. 在 Hours 进度控件的右侧添加一个静态文本控件，并将其 ID 更改为 IDC_VAL_HOURS
- 7. 在 Minutes 进度条的右侧添加另一个静态文本控件，并将其 ID 更改为 IDC_VAL_MINUTES
- 8. 在 Seconds 进度条的右侧添加另一个静态文本控件，并将其 ID 更改为 IDC_VAL_SECONDS
- 9. 在对话框右上角添加一个静态文本，并将其标题设置为 Time
- 10. 为进度控件添加控件变量，并从上到下分别命名为：m_ProgressHours、m_ProgressMinutes 和 m_ProgressSeconds
- 11. 为 IDC_VAL_HOURS、IDC_VAL_MINUTES 和 IDC_VAL_SECONDS 标识符添加 CString 值变量，并分别命名为 m_ValueHours、m_ValueMinutes 和 m_ValueSeconds
- 12. 测试应用程序并返回 MSVC

### 18.2.3 进度控件方法和事件

如前所述，MFC 进度条基于 **CProgressCtrl** 类。因此，要动态创建进度条，可以使用其构造函数声明指向 **CProgressCtrl** 的变量或指针。要初始化它，请调用其 **Create()** 方法并设置必要的字符。示例如下：

```
BOOL CDlgProgress1Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);       // Set big icon
    SetIcon(m_hIcon, FALSE);      // Set small icon

    // TODO: Add extra initialization here
    CProgressCtrl *Progress = new CProgressCtrl;

    Progress->Create(WS_CHILD | WS_VISIBLE, CRect(10, 10, 288, 35), this,0x16);
    return TRUE;  // return TRUE unless you set the focus to a control
}
```

要表达其进展，进度条使用从最小值到最大值的值。这些限制值使用 **CProgressCtrl::SetRange()** 或 **CProgressCtrl::SetRange32()** 方法设置。它们的语法如下：

```
void SetRange(short nLower, short nUpper);
void SetRange32(int nLower, int nUpper);
```

nLower 参数设置控件的最小值。nUpper 参数是控件的最大值。示例如下：

```
BOOL CDlgProgress1Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);       // Set big icon
    SetIcon(m_hIcon, FALSE);      // Set small icon

    // TODO: Add extra initialization here
    CProgressCtrl *Progress = new CProgressCtrl;

    Progress->Create(WS_CHILD | WS_VISIBLE, CRect(10, 10, 288, 35), this,0x16);
    Progress->SetRange(1, 100);
    return TRUE;  // return TRUE unless you set the focus to a control
}
```

如果值范围已设置并且您想查找它，可以调用 **CProgressCtrl::GetRange()** 方法。其语法如下：

```
void GetRange(int& nLower, int& nUpper);
```

此成员函数返回两个值：nLower 是控件的当前最小值，而 nUpper 返回为其最大值。

创建进度控件并显示后，它默认采用最小值。控件工作时，通过步进到下一个值不断更改其值。默认情况下，其下一个值设置为 10。如果要指定不同的增量值，请调用 **CProgressCtrl::SetStep()** 方法，其语法如下：

```
int SetStep(int nStep);
```

nStep 参数是设置用于递增进度控件位置的值。设置此值后，当控件进展时，它将按该值递增其值以进入下一步。如果要显式要求它步进到下一个增量值，请调用 **CProgressCtrl::StepIt()** 方法。其语法如下：

```
int StepIt();
```

虽然用户无法直接修改它，但可以通过调用 **CProgressCtrl::SetPos()** 方法更改进度条的值，其语法如下：

```
int SetPos(int nPos);
```

此方法可用于设置控件的初始值，也可随时更改它。示例如下：

```
BOOL CDlgProgress1Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);        // Set big icon
    SetIcon(m_hIcon, FALSE);       // Set small icon

    // TODO: Add extra initialization here
    CProgressCtrl *Progress = new CProgressCtrl;

    Progress->Create(WS_CHILD | WS_VISIBLE, CRect(10, 10, 288, 35), this,0x16);
    Progress->SetRange(1, 100);
    Progress->SetPos(38);

    return TRUE;   // return TRUE unless you set the focus to a control
}
```

控件工作时，如果要查找它持有的值，可以调用 **CProgressCtrl::GetPos()** 方法。其语法如下：

```
int GetPos();
```

此方法返回进度控件的当前位置。

### 实践学习：使用进度条

- 1. 要指定进度控件的初始值，请在 OnInitDialog() 事件中适当设置它们的范围。此外，创建一个计时器控件

```
BOOL CPClockDlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	// Set the icon for this dialog. The framework does this automatically
	// when the application's main window is not a dialog
	SetIcon(m_hIcon, TRUE); // Set big icon
	SetIcon(m_hIcon, FALSE); // Set small icon

	// TODO: Add extra initialization here
	m_ProgressHours.SetRange(0, 23);
	m_ProgressHours.SetStep(1);
	m_ProgressMinutes.SetRange(0, 59);
	m_ProgressMinutes.SetStep(1);
	m_ProgressSeconds.SetRange(0, 59);
	m_ProgressSeconds.SetStep(1);

	SetTimer(1, 40, NULL);

	return TRUE; // return TRUE unless you set the focus to a control
}
```

- 2. 为对话框生成 WM_TIMER 消息并按如下方式实现：

```
void CPClockDlg::OnTimer(UINT nIDEvent)
{
	// TODO: Add your message handler code here and/or call default
	// Get the current time of the computer
	CTime CurTime = CTime::GetCurrentTime();

	// Find the hour, the minute, and the second values of the time
	int ValHours = CurTime.GetHour();
	int ValMinutes = CurTime.GetMinute();
	int ValSeconds = CurTime.GetSecond();

	// Change each Progress bar accordingly
	m_ProgressHours.SetPos(ValHours);
	m_ProgressMinutes.SetPos(ValMinutes);
	m_ProgressSeconds.SetPos(ValSeconds);

	// Display the position of the progress in the right label
	m_ValueHours.Format("%d", m_ProgressHours.GetPos());
	m_ValueMinutes.Format("%d", m_ProgressMinutes.GetPos());
	m_ValueSeconds.Format("%d", m_ProgressSeconds.GetPos());
	UpdateData(FALSE);

	CDialog::OnTimer(nIDEvent);
}
```

- 3. 测试应用程序

