

0x58000000
BOOL EnableWindow(BOOL bEnable = TRUE);

### 实用学习：禁用控件

- 1. 要禁用自定义控件，请将其样式更改为 0x58000000
- 2. 测试应用程序，并尝试再次在编辑框中输入
- 3. 关闭它并返回到 MSVC

## 11.4.4 边框

为控件可以添加的视觉特征之一是绘制其边框。大多数 Microsoft Windows 控件默认具有 3D 外观。其他一些控件必须显式指定边框。要为控件添加边框，在设计时，将其 Border 属性设置为 True。如果以编程方式创建控件，请向其添加 WS_BORDER 样式：

```
void CSecondDlg::OnSecondControl()
{
 // TODO: Add your control notification handler code here
 CWnd *Second = new CWnd;
 Second->Create(NULL, NULL, WS_CHILD | WS_VISIBLE | WS_BORDER, );
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_329_0.png)

边框样式定义为：

```
#define WS_BORDER 0x08000000L
```

要提升此类控件的边框，请将 WS_THICKFRAME 添加到其样式中：

```
BOOL CBordersDlg::OnInitDialog()
{
 CDialog::OnInitDialog();
 // TODO: Add extra initialization here
 CtrlBorders->Create(NULL, NULL,
 WS_CHILD | WS_VISIBLE | WS_THICKFRAME );
 return TRUE; // return TRUE unless you set the focus to a control
 // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_330_0.png)

粗框样式定义为

```
#define WS_THICKFRAME 0x00040000L
```

### 实用学习：为控件添加边框

- 1. 将类名更改为 static
- 2. 要为自定义控件添加简单边框，请组合子、可见和粗框样式，使其 Style 字段的值为 0x50040000
- 3. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_330_1.png)

- 4. 关闭它并返回到 MSVC

## 11.4.5 制表符顺序

在使用对话框的控件时，用户可以选择按 Tab 键在一个控件和另一个控件之间导航。此过程遵循一系列可以按递增顺序接收输入的控件。要将控件包含在此序列中，在设计时，将其 Tab Stop 属性设置为 True。

如果以代码方式创建控件，为确保其可以适应制表符顺序，请添加 WS_TABSTOP 样式。示例如下：

```
void CSecondDlg::OnThirdControl()
{
    // TODO: Add your control notification handler code here

    Memo->Create("EDIT", "Voice Recorder",
    WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP, );

    CWnd *CanTab = new CWnd;

    CanTab->Create("BUTTON", "&Apply",
```

制表符停止样式定义为:
#define WS_TABSTOP 0x00010000L

## 11.5 扩展样式

## 11.5.1 简介

除了控件上使用的上述常规样式和属性外，如果要为窗口添加更多功能，可以使用 CWnd::CreateEx() 方法创建它。它有以下两个版本：

```
BOOL CreateEx(DWORD dwExStyle, LPCTSTR lpszClassName, LPCTSTR lpszWindowName,
DWORD dwStyle, int x, int y, int nWidth, int nHeight,
HWND hWndParent, HMENU nIDorHMenu, LPVOID lpParam = NULL );
```

```
BOOL CreateEx(DWORD dwExStyle, LPCTSTR lpszClassName, LPCTSTR lpszWindowName,
DWORD dwStyle, const RECT& rect, CWnd* pParentWnd,
UINT nID, LPVOID lpParam = NULL);
```

在 Visual C++ 6 中，一些扩展样式位于“属性”窗口的“样式”选项卡上，另一些位于“扩展样式”选项卡中：

![](img/8d750926e7c1e0d6ded8725292a4384d_331_0.png)

在 Visual C++ 7 中，所有样式都列在“属性”窗口的垂直列表中：

![](img/8d750926e7c1e0d6ded8725292a4384d_332_0.png)

## 11.5.2 左对齐文本

基于文本的控件（如静态标签、编辑框或富编辑控件）默认将其文本左对齐。这意味着当控件显示时，其文本从其区域的左侧开始（适用于美国英语和其他基于拉丁文的 Microsoft Windows 版本）。要在允许的控件上将文本左对齐，在设计时，在“文本对齐”组合框中选择 **左对齐** 值。

基于文本的控件的默认文本对齐方式为左对齐。这是因为已将 `WS_EX_LEFT` 扩展样式应用于它。如果要强化此设置，可以将该样式作为 **CreateEx()** 方法的 `dwExStyle` 参数添加。操作方法如下：

```
void CSecondDlg::OnThirdControl()
{
    // TODO: Add your control notification handler code here

    Memo->CreateEx(WS_EX_LEFT, "EDIT", "Voice Recorder",
        WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP, );
}
```

扩展左文本对齐定义为：

```
#define WS_EX_LEFT 0x00000000L
```

## 11.5.3 右对齐文本

许多基于文本的控件（包括按钮）允许您将文本设置得靠近其限定矩形的右边框。要在设计时执行此操作，请在“文本对齐”组合框中选择 **右对齐** 值。

如果以编程方式创建控件，要将其文本右对齐，请设置或添加 WS_EX_RIGHT 扩展样式。示例如下：

```
void CSecondDlg::OnThirdControl()
{
    // TODO: Add your control notification handler code here
    CWnd *CanTab = new CWnd;
    CanTab->CreateEx(WS_EX_RIGHT, "BUTTON", "Apply",
    WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP, );
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_333_0.png)

扩展右文本对齐定义为：

```
#define WS_EX_RIGHT    0x00001000L
```

### 实用学习：右对齐文本

- 1. 将自定义控件的 Caption 设置为 Leo，并将其 ExStyle 值更改为 0x00001000
- 2. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_333_1.png)

- 3. 返回到 MSVC

## 11.5.4 扩展边框

除了 Create() 成员函数的 dwStyle 参数的边框功能外，CreateEx() 方法还提供可应用于控件的其他边框绘制。

**静态边框：** 要使控件具有 3D 外观（尤其是不接收用户输入的控件，例如静态控件），可以向其应用静态边缘。要执行此操作，在设计时，将 Static Edge 属性设置为 True。在运行时，可以设置或添加 WS_EX_STATICEDGE 扩展样式。示例如下：

```
BOOL CBordersDlg::OnInitDialog()
{
CDialog::OnInitDialog();
// TODO: Add extra initialization here
CWnd* pPanel = new CStatic;
Panel->CreateEx(WS_EX_STATICEDGE, "STATIC", NULL,
WS_CHILD | WS_VISIBLE, );
return TRUE; // return TRUE unless you set the focus to a control
// EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_334_0.png)

**凹陷边框**：可以进一步下沉控件的边框，使其具有高级 3D 外观。要在设计时应用此效果，请将 Client Edge 属性设置为 True。如果以编程方式创建控件，请添加 `WS_EX_CLIENTEDGE` 扩展样式。示例如下：

```
BOOL CBordersDlg::OnInitDialog()
{
CDialog::OnInitDialog();
// TODO: Add extra initialization here
CWnd* pPanel = new CStatic;
Panel->CreateEx(WS_EX_CLIENTEDGE, "STATIC", NULL,
WS_CHILD | WS_VISIBLE, );
return TRUE; // return TRUE unless you set the focus to a control
// EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_334_1.png)

**凸起边框**：当控件的边框超出客户端区域时，控件呈现凸起效果。这会产生左边框和顶边框较亮、右边框和底边框较暗的效果。要应用此属性，在设计时，将 Modal Frame 属性设置为 True，或在运行时添加 `WS_EX_DLGMODALFRAME` 扩展样式。示例如下：

```
BOOL CBordersDlg::OnInitDialog()
{
CDialog::OnInitDialog();
// TODO: Add extra initialization here
CWnd* Panel = new CStatic;
Panel->CreateEx(WS_EX_DLGMODALFRAME, "STATIC", NULL,
    WS_CHILD | WS_VISIBLE, );
return TRUE; // return TRUE unless you set the focus to a control
// EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_335_0.png)

要仅提升控件的边框而不包括控件主体，可以组合 WS_EX_CLIENTEDGE 和 WS_EX_DLGMODALFRAME 扩展样式。示例如下：

### 实用学习：扩展控件的边框

- 1. 要创建花哨的静态控件，请删除其 Caption 字段并将其 ExStyle 值更改为 0x201
- 2. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_335_1.png)

- 3. 返回到 MSVC

## 11.5.5 控件位置和尺寸

父窗口的主要角色之一是其承载其他控件的能力。此类控件称为其子控件，因为当父窗口移动时，父窗口会随之携带它们。父窗口还控制子控件的可见性和可用性。这些控件也称为其客户端，因为它们向父窗口请求服务。

控件被限制在父窗口提供的主体区域内。在将其可视化添加到宿主后，控件会在其父窗口的矩形主体中确定位置并占据一定尺寸。此矩形区域的原点位于左上角

