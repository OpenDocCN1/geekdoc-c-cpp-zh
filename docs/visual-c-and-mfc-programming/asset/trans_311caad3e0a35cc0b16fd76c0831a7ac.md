
else
    m_BtnAccount.EnableWindow(TRUE);

// The dialog box can take over now
UpdateData(FALSE);
}

void CExerciseView::OnEnUpdateLastName()
{
    // TODO: Add your control notification handler code here
    UpdateData();

    if( ( m_FirstName.GetLength() == 0 ) || ( m_LastName.GetLength() == 0 ) )
        m_BtnAccount.EnableWindow(FALSE);
    else
        m_BtnAccount.EnableWindow(TRUE);

    UpdateData(FALSE);
}

- 11. 测试应用程序
- 12. 返回 MSVC

## 16.3 富编辑控件

### 16.3.1 概述

富编辑控件是一个类似于编辑框的 Windows 对象，但可以处理格式化的文本。这意味着它可以显示带有各种字符格式的文本，并可以显示具有不同对齐方式的段落。富编辑控件还可以允许用户更改字符格式并控制段落的对齐方式。

### 16.3.2 富编辑控件

要创建富编辑控件，可以使用“控件”工具栏上的“富编辑”按钮。你也可以使用 CRichEditCtrl 类以编程方式创建此控件。为此，请使用其（默认）构造函数：

```
CRichEditCtrl RichEditor;
```

声明此变量后，可以使用 CRichEditCtrl::Create() 方法定义控件的特征。其语法如下：

```
BOOL Create(DWORD dwStyle, const RECT& rect, CWnd* pParentWnd, UINT nID);
```

dwStyle 参数指定要应用于控件的窗口样式。由于富编辑控件不是容器，它通常位于另一个控件（如窗体或对话框）上。因此，必须应用的主要样式是 WS_CHILD。要向用户显示控件，还应添加 WS_VISIBLE 样式。此主要样式可定义如下：

```
DWORD RichStyle = WS_CHILD | WS_VISIBLE;
```

虽然富编辑控件可以用作单行文本对象，但为了提高效率，你应该使其支持多行。可以通过将 Multiline 属性设置为 True 或添加 ES_MULTILINE 样式来实现。示例如下：

```
DWORD RichStyle = WS_CHILD | WS_VISIBLE | ES_MULTILINE;
```

一旦富编辑控件可以显示多行文本，如果文本长度超过控件可显示的范围，则应为其配备滚动条。可以通过选中“垂直滚动”复选框或将其设置为 True 来提供垂直滚动条。也可以通过添加 WS_VSCROLL 窗口样式以编程方式实现。示例如下：

```
DWORD RichStyle = WS_CHILD | WS_VISIBLE | WS_VSCROLL | ES_MULTILINE;
```

可以通过将“水平滚动”属性设置为 True 来启用水平滚动条。要以编程方式实现此功能，请添加 WS_HSCROLL 窗口样式。

如果不希望用户更改富编辑控件中的文本，可以将“只读”属性设置为 True。也可以通过添加 ES_READONLY 样式来实现此功能。

rect 参数指定控件的位置和尺寸。

pParentWnd 参数是承载富编辑控件的控件。它通常是窗体或对话框。

nID 是富编辑控件的标识符。

### 实践学习：创建富编辑应用程序

- 1. 创建一个名为 Richer 且基于 CFormView 的基于对话框的应用程序类型项目
- 2. 删除 TODO 行和 OK 按钮
- 3. 将 Cancel 按钮的标题更改为 Close
- 4. 在“控件”工具箱中，单击“富编辑”按钮，并从左边框绘制一个矩形，直到 Cancel 按钮的左侧

![](img/8d750926e7c1e0d6ded8725292a4384d_514_0.png)

- 5. 在“属性”窗口中，将其 ID 更改为 IDC_RICHER
- 6. 将以下属性设置为 True：Multiline、Want Return、Vertical Scroll
- 7. 向富编辑控件添加一个控件变量（类型为 CRichEditCtrl），并将其命名为 m_Richer

### 16.3.3 富编辑属性

乍一看，富编辑控件看起来像普通编辑控件。其格式化文本和段落的功能使其与众不同。要更改字母、单词或段落的外观，可以更改其大小、高度或粗细。可以通过调用 CRichEditCtrl::SetSelectionCharFormat() 方法来实现。其语法如下：

```
BOOL SetSelectionCharFormat(CHARFORMAT& cf);
```

这意味着富编辑控件依赖于 Win32 API 的 CHARFORMAT 结构来格式化文本。该结构定义如下：

```
typedef struct _charformat {
    UINT    cbSize;
    DWORD   dwMask;
    DWORD   dwEffects;
    LONG    yHeight;
    LONG    yOffset;
    COLORREF crTextColor;
    BYTE    bCharSet;
    BYTE    bPitchAndFamily;
    TCHAR   szFaceName[LF_FACESIZE];
} CHARFORMAT;
```

要格式化字符，请声明此结构的变量并获取其大小。然后初始化必要的成员变量，忽略不需要的那些。首先，使用要应用的格式类型或要执行的操作类型初始化 dwMask。可能的值如下：

| 值 | 用途 |
|---|---|
| CFM_BOLD | 将字符设置为粗体 |
| CFM_ITALIC | 将字符设置为斜体 |
| CFM_UNDERLINE | 为字符添加下划线 |
| CFM_STRIKEOUT | 为字符添加删除线 |
| CFM_SIZE | 更改字符大小 |
| CFM_CHARSET | 访问字符集 |
| CFM_COLOR | 更改文本颜色 |
| CFM_FACE | 设置字体名称 |
| CFM_OFFSET | 偏移字符 |
| CFM_PROTECTED | 保护字符 |

可以使用 dwEffects 成员变量应用实际文本格式。其可能值为：CFE_AUTOCOLOR、CFE_BOLD、CFE_ITALIC、CFE_STRIKEOUT、CFE_UNDERLINE 和 CFE_PROTECTED。可以根据需要使用按位 OR 运算符组合这些效果。例如，可以将 CFE_BOLD 和 CFE_ITALIC 组合为 CFE_BOLD | CFE_ITALIC，以使文本同时为粗体和斜体。

yHeight 变量用于设置文本的新高度。

yOffset 变量用于创建上标或下标效果。

crTextColor 变量用于设置文本颜色。

bCharSet 变量用于设置 Win32 LOGFONT 结构中定义的字符集值。

bPitchAndFamily 成员变量与 LOGFONT 结构中设置的相同。

szFaceName 变量用于指定要应用于文本的字体名称。

如果要查找应用于字符或文本的格式，请调用 CRichEditCtrl::GetSelectionCharFormat() 方法。其语法如下：

```
DWORD GetSelectionCharFormat(CHARFORMAT& cf) const;
```

此方法返回应用于字符或文本的 CHARFORMAT 结构的 dwMask 类型。

要控制富编辑控件上段落的对齐方式，可以调用 CRichEditCtrl::SetParaFormat() 方法。其语法如下：

```
BOOL SetParaFormat(PARAFORMAT& pf);
```

实际段落格式是使用 Win32 API 的 PARAFORMAT 结构设置的。它创建如下：

```
typedef struct _paraformat {
    UINT cbSize;
    DWORD dwMask;
    WORD wNumbering;
    WORD wReserved;
    LONG dxStartIndent;
    LONG dxRightIndent;
    LONG dxOffset;
    WORD wAlignment;
    SHORT cTabCount;
    LONG rgxTabs[MAX_TAB_STOPS];
} PARAFORMAT;
```

要为此结构定义必要的值，首先声明其变量并检索其大小。这是通过 cbSize 成员变量完成的。其次，使用 dwMask 成员变量指定要执行的格式。例如，要控制段落对齐方式，请使用 PFM_ALIGNMENT 初始化 dwMask。另一方面，如果要设置或删除段落上的项目符号，请使用 PFM_NUMBERING 初始化 dwMask 变量。

wNumbering 成员变量用于应用或删除段落的项目符号。

你需要使用 wReserved。因此，可以忽略它，或将其值设置为 0。

dxStartIndent、dxRightIndent 和 dxOffset 成员变量用于缩进文本。

如果已使用 PFM_ALIGNMENT 初始化 dwMask，则可以使用 wAlignment 指定段落的对齐方式。可能的值如下：
