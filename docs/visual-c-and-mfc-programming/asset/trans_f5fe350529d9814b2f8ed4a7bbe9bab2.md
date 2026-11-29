

```cpp
CScrollingDlg::CScrollingDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CScrollingDlg::IDD, pParent)
{
	//{{AFX_DATA_INIT(CScrollingDlg)
	// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
	Scroller = new CScrollBar;
}
```

```cpp
CScrollingDlg::~CScrollingDlg()
{
	delete Scroller;
}
```

//////////////////////////////////////////////////////////
// CScrollingDlg message handlers

```cpp
BOOL CScrollingDlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	// TODO: Add extra initialization here
	Scroller->Create(WS_CHILD | WS_VISIBLE,
		CRect(200, 15, 320, 148), this, 0x16);

	return TRUE;  // return TRUE unless you set the focus to a control
	// EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_584_0.png)

## 实践学习：创建滚动条

- 1. 在“控件”工具箱中，单击“垂直滚动条”按钮，然后在图片控件的右侧单击。将其大小调整为与图片控件相同的高度，并将其 ID 更改为 `IDC_SCROLL_RED`
- 2. 为新滚动条控件添加控件变量，并将其命名为 `m_ScrollRed`
- 3. 在新滚动条下方添加一个静态文本。将其 ID 更改为 `IDC_VAL_RED`。为新标签添加一个 CString 值变量，并将其命名为 `m_ValRed`
- 4. 在现有滚动条右侧添加另一个垂直滚动条
  - 将其 ID 更改为 `IDC_SCROLL_GREEN`
  - 为新滚动条添加控件变量，并将其命名为 `m_ScrollGreen`
- 5. 在新滚动条下方添加一个静态文本
  - 将其 ID 更改为 `IDC_VAL_GREEN`
  - 为新标签添加一个 CString 值变量，并将其命名为 `m_ValGreen`
- 6. 在其他滚动条右侧再添加一个滚动条控件
  - 将其 ID 更改为 `IDC_SCROLL_BLUE`
  - 为其添加控件变量，并将其命名为 `m_ScrollBlue`
- 7. 在新滚动条下方添加一个静态文本
  - 将其 ID 更改为 `IDC_VAL_BLUE`
  - 为新标签添加一个 CString 值变量，并将其命名为 `m_ValBlue`
- 8. 保存全部

![](img/8d750926e7c1e0d6ded8725292a4384d_585_0.png)

## 18.4.4 滚动条属性

滚动条有两种形式。水平滚动条允许用户向左和向右滚动。垂直滚动条允许上下滚动。Visual C++ 允许您直观地选择所需的滚动条并将其添加到宿主中。如果您以编程方式创建控件，可以添加 SBS_HORZ 样式以获取水平滚动条。这也是默认值，意味着如果您未指定方向，滚动条将为水平。如果您想要垂直滚动条，请添加 SBS_VERT 样式：

```cpp
BOOL CScrollingDlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	// TODO: Add extra initialization here

	Scroller->Create(WS_CHILD | WS_VISIBLE | SBS_VERT,
		CRect(200, 15, 320, 148), this, 0x16);

	return TRUE; // return TRUE unless you set the focus to a control
		// EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_586_0.png)

如前所述，您可以将滚动条控件大小调整为所需的尺寸。如果您以编程方式创建控件，它将采用设计期间分配的大小，或 Create() 方法 rect 参数的 nWidth 和 nHeight 成员。在内部，操作系统为垂直滚动条设置了默认宽度，为水平滚动条设置了默认高度。如果您希望使用这些默认值，有多种选项可供选择。

如果您以可视方式创建滚动条，请更改 Align 属性的值。假设您将滚动条大小调整如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_586_1.png)

如果您将水平滚动条的 Align 属性设置为 Top/Left，它将保留其顶部边框，并将其边框上移以获取操作系统设置的默认高度：

![](img/8d750926e7c1e0d6ded8725292a4384d_586_2.png)

如果您为垂直滚动条选择相同的值，它将保留其左侧边框，并将控件收窄以采用操作系统的默认宽度：

![](img/8d750926e7c1e0d6ded8725292a4384d_587_0.png)

同样，您可以将 **Align** 属性设置为 **Bottom/Right** 值，以保留水平滚动条的底部边框或垂直滚动条的右侧边框，并分别将其大小调整为默认高度或宽度。

如果您以编程方式创建控件，要将水平滚动条大小调整为操作系统已知的默认高度，请将 `SBS_HORZ` 与 `SBS_TOPALIGN` 以及可能的 `SBS_BOTTOMMARGIN` 值组合到其样式中。另一方面，要获取垂直滚动条的默认宽度，除了 `SBS_VERT` 样式外，还需添加 `SBS_LEFTALIGN` 和 `SBS_RIGHTALIGN` 值：

```cpp
BOOL CScrollingDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here

    Scroller->Create(WS_CHILD | WS_VISIBLE |
                     SBS_VERT | SBS_LEFTALIGN | SBS_RIGHTALIGN,
                     CRect(200, 15, 320, 148), this, 0x16);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_587_1.png)

我们已经提到，操作系统为水平滚动条保留了默认高度，为垂直滚动条保留了默认宽度。要获取这些默认值并将其应用于滚动条控件，请调用 `GetSystemMetrics()` 函数，并向其传递 `SM_CXVSCROLL` 或 `SM_CXHSCROLL` 值。然后将该值添加到 `Create()` 方法 rect 参数的 x 成员中。示例如下：

```cpp
BOOL CScrollingDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    int ButtonWidth = GetSystemMetrics(SM_CXHSCROLL);

    Scroller->Create(WS_CHILD | WS_VISIBLE |
        SBS_VERT,
        CRect(200, 15, 200+ButtonWidth, 148), this, 0x16);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

## 18.4.5 滚动条方法

滚动条基于 **CScrollBar** 类。我们已经知道，要以编程方式创建此控件，可以声明其类的指针并使用其 **Create()** 方法进行初始化。由于滚动条是一个值范围控件，您必须指定其最小值和最大值，滑块可在这两个极值之间导航。要设置滚动条的值范围，可以调用 **CScrollBar::SetScrollRange()** 方法。其语法是：

```
void SetScrollRange(int nMinPos, int nMaxPos, BOOL bRedraw = TRUE);
```

nMinPos 参数指定控件的最小值。nMaxPos 参数是范围的最大值。nMaxPos 与 nMinPos 之间的差值不得大于 32,767。值更改后，您可能希望刷新控件以反映更改。这是默认行为。如果出于某种原因您不希望重绘控件，请将第三个参数传递为 FALSE。

示例如下：

```cpp
BOOL CScrollingDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    m_Scroller.SetScrollRange(8, 120);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

如果滚动条的值范围已经设置，并且您想要获取其最小值和最大可能值，请调用 **CScrollBar::GetScrollRange()** 方法。其语法是：

```
void GetScrollRange(LPINT lpMinPos, LPINT lpMaxPos) const;
```

此方法返回两个值，lpMinPos 和 lpMaxPos。示例如下：

```cpp
void CScrollingDlg::OnBtnInInfo()
{
    // TODO: Add your control notification handler code here
    int Min, Max;
    m_Scroller.GetScrollRange(&Min, &Max);
    m_MinValue.Format("%d", Min);
    m_MaxValue.Format("%d", Max);
    UpdateData(FALSE);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_589_0.png)

创建控件并设置最小值和最大值后，其滑块将出现在最小位置。如果您希望它在范围内采用另一个位置，请调用 CScrollBar::SetScrollPos() 方法。其语法是：

```
int SetScrollPos(int nPos, BOOL bRedraw = TRUE);
```

nPos 参数保存滑块的新位置值。该值必须介于 SetScrollRange() 方法的 nMinPos 和 nMaxPos 值之间。设置此值后，您可能需要重绘控件以反映新更改，这是默认行为。如果您不希望重绘控件，请将 FALSE 值作为第二个参数传递。

示例如下：

```cpp
BOOL CScrollingDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    Scroller->Create(WS_CHILD | WS_VISIBLE |
                     SBS_VERT | SBS_LEFTALIGN | SBS_RIGHTALIGN,
                     CRect(200, 15, 240, 148), this, 0x16);

    Scroller->SetScrollRange(12, 248);
    Scroller->SetScrollPos(165);

    return TRUE; // return TRUE unless you set the focus to a control
                 // EXCEPTION: OCX Property Pages should return FALSE
}
```

