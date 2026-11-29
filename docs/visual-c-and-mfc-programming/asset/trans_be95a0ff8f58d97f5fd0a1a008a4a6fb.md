

如果滚动条控件上滑块的位置发生了变化（这发生在用户滚动期间），你可以通过调用 CScrollBar::GetScrollPos() 方法来获取滑块的当前位置。其语法是：

```
int GetScrollPos() const;
```

此方法返回滚动条上滑块的位置。

要设置滚动条的最小值和最大值以及滑块的初始位置，可以调用 CScrollBar::SetScrollInfo() 方法。其语法是：

```
BOOL SetScrollInfo(LPSCROLLINFO lpScrollInfo, BOOL bRedraw = TRUE);
```

要传递给此方法的新值存储在 SCROLLINFO 变量中。因此，你应首先构建此变量。SCROLLINFO 结构体定义如下：

```
typedef struct tagSCROLLINFO {
    UINT cbSize;
    UINT fMask;
    int nMin;
    int nMax;
    UINT nPage;
    int nPos;
    int nTrackPos;
} SCROLLINFO, *LPSCROLLINFO;
typedef SCROLLINFO CONST *LPCSCROLLINFO;
```

cbSize 成员变量是结构体的字节大小。fMask 值指定你要设置的值的类型。fMask 的可能值如下：

| 值 | 说明 |
|---|---|
| SIF_RANGE | 仅用于设置最小值和最大值 |
| SIF_POS | 仅用于设置滚动滑块的初始位置 |
| SIF_PAGE | 用于设置使用控件时滚动的页面大小 |
| SIF_DISABLENOSCROLL | 用于禁用滚动条 |
| SIF_ALL | 用于执行所有允许的操作 |

nMin 值用于设置滚动条的最小值，而 nMax 指定其最大值。nPage 值保存页面滚动的值。nPos 用于设置滑块的初始位置。如果你正在为滚动条设置值，则必须忽略 nTrackPos 成员变量。

以下是一个示例：

```
BOOL CScrollingDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    SCROLLINFO ScrInfo;

    ScrInfo.cbSize = sizeof(SCROLLINFO);
    ScrInfo.fMask = SIF_ALL;
    ScrInfo.nMin = 25;
    ScrInfo.nMax = 368;
    ScrInfo.nPage = 2;
    ScrInfo.nPos = 186;

    m_Scroller.SetScrollInfo(&ScrInfo);

    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

如果滚动条已经初始化（即使不是使用 SetScrollInfo() 方法初始化的），要获取其值的信息，可以调用 CScrollBar::GetScrollInfo()。其语法是：

```
BOOL GetScrollInfo(LPSCROLLINFO lpScrollInfo, UINT nMask);
```

此方法返回一个保存滚动条值的 SCROLLINFO 值。SCROLLINFO::fMask 成员变量的可能值如下：

| 值 | 说明 |
|---|---|
| SIF_RANGE | 用于检索最小值和最大值 |
| SIF_POS | 用于检索滚动滑块的当前位置。调用 GetScrollInfo() 方法获取与此掩码关联的值时，滑块不应正在滚动 |
| SIF_PAGE | 用于检索使用控件时滚动的页面大小 |
| SIF_TRACKPOS | 用于在用户滚动时检索滑块的当前位置 |
| SIF_ALL | 用于检索上述所有值 |

## 实践学习：使用滚动条

- 1. 使用 OnInitDialog() 事件，将每个滚动条的范围设置为 (0, 255)，并将其初始值设置为 192

```
BOOL CPviewerDlg::OnInitDialog()
{
CDialog::OnInitDialog();

// Set the icon for this dialog. The framework does this automatically
// when the application's main window is not a dialog
SetIcon(m_hIcon, TRUE); // Set big icon
SetIcon(m_hIcon, FALSE); // Set small icon

// TODO: Add extra initialization here
m_ScrollRed.SetScrollRange(0, 255);
m_ScrollRed.SetScrollPos(63);
m_ScrollGreen.SetScrollRange(0, 255);
m_ScrollGreen.SetScrollPos(63);
m_ScrollBlue.SetScrollRange(0, 255);
m_ScrollBlue.SetScrollPos(63);

return TRUE; // return TRUE unless you set the focus to a control
}
```

- 2. 保存全部

## 18.4.6 滚动条事件

如前所述，要使用滚动条，用户单击其按钮、滑块或滚动区域之一。当用户单击时，滚动条会向其父级或宿主（可以是视图、对话框或窗体）发送一条消息。如果滚动条是水平的，则发送的消息是 WM_HSCROLL，它会触发 OnHScroll() 事件。CWnd 类作为所有 MFC Windows 控件和视图的父类，承载此事件并使其可供可执行滚动的子类（控件）使用。OnHScroll() 事件的语法是：

```
afx_msg void OnHScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar);
```

nSBCode 参数是正在执行的滚动类型。其可能值如下：

| 值 | 说明 | 作用 |
|---|---|---|
| SB_THUMBTRACK | 滑块正在被拖动到特定位置。 | |
| SB_LEFT | 滑块已定位到滚动条的最小值，即最左侧。 | 用于将滑块定位到范围的最低值 |
| SB_LINELEFT | 滑块正在向左滚动，一次一个字符或列。 | 用于减小滑块的位置，通常是将当前值减 1，除非滑块已定位在那里 |
| SB_PAGELEFT | 滑块正在向左滚动，一次一页。 | 引用 SCROLLINFO 值的页面大小，以将当前位置减少一页 |
| SB_PAGERIGHT | 滑块正在向右滚动，一次一页。 | 引用 SCROLLINFO 值的页面大小，以将当前位置增加一页 |
| SB_LINERIGHT | 滑块正在向右滚动，一次一个字符或列。 | 用于增加滑块的位置，通常是加 1，除非滑块已定位在那里 |
| SB_RIGHT | 滑块已定位到滚动条的最大值，即最右侧。 | 用于将滑块定位到范围的最高值，除非滑块已定位在那里 |
| SB_THUMBPOSITION | 绝对位置 | |
| SB_ENDSCROLL | 结束滚动 | 用于确定滚动的结束 |

nPos 参数与 nSBCode 参数的 SB_THUMBTRACK 和 SB_THUMBPOSITION 值配合使用。nPos 的值指定应滚动多少。

pScrollBar 参数可用于标识在此 OnHScroll() 事件中需要处理的特定滚动条控件。

如果你的滚动条控件是垂直的，当用户单击它时，它会发送 WM_VSCROLL 消息，从而触发 OnVScroll() 事件。其语法是：

```
afx_msg void OnVScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar);
```

nSBCode 参数是正在执行的滚动类型。其可能值如下：

| 值 | 说明 | 作用 |
| :--- | :--- | :--- |
| SB_THUMBTRACK | 滑块正在被拖动到特定位置 | |
| SB_UP | 滑块已定位到滚动条的最大值，即最右侧 | 用于将滑块定位到范围的最高值，除非滑块已定位在那里 |
| SB_LINEUP | 滑块正在向上滚动，一次一行 | 用于增加滑块的位置，通常是加 1，除非滑块已定位在那里 |
| SB_PAGEUP | 滑块正在向上滚动，一次一页 | 引用 SCROLLINFO 值的页面大小，以将当前位置增加一页 |
| SB_PAGEDOWN | 滑块正在向下滚动，一次一页 | 引用 SCROLLINFO 值的页面大小，以将当前位置减少一页 |
| SB_LINEDOWN | 滑块正在向下滚动，一次一行 | 用于减小滑块的位置，通常是将当前值减 1，除非滑块已定位在那里 |
| SB_BOTTOM | 滑块已定位到滚动条的最小值，即滚动条的底部 | 用于将滑块定位到范围的最低值 |
| SB_THUMBPOSITION | 绝对位置 | |
| SB_ENDSCROLL | 结束滚动 | 用于确定滚动的结束 |

nPos 参数与 nSBCode 参数的 SB_THUMBTRACK 和 SB_THUMBPOSITION 值配合使用。nPos 的值指定应滚动多少。

pScrollBar 参数可用于标识在此 OnHScroll() 事件中需要处理的特定滚动条控件。

## 实践学习：使用滚动条事件

- 1. 生成对话框的 WM_VSCROLL 消息并按如下实现：

```
void CPreviewerDlg::OnVScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar)
{
    // TODO: Add your message handler code here and/or call default
    int CurPos = pScrollBar->GetScrollPos();

    switch (nSBCode)
    {
    case SB_TOP:
        CurPos = 0;
        break;

    case SB_LINEUP:
        if (CurPos > 0)
```

