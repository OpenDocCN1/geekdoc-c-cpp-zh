
此方法需要两个值。字体名称通过 lpszFaceName 值指定。如果您不想指定字体，可以将参数传递为 NULL。如果您有一个可用于将高度值转换为逻辑单位的 CDC 变量。如果您没有此值，请将其设置为 NULL。示例如下：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CFont font;

    font.CreatePointFont(920, "Garamond");
    CFont* pFont = pDC->SelectObject(&font);
    pDC->TextOut(20, 18, "Christine", 9);
    pDC->SelectObject(pFont);
    font.DeleteObject();
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_209_0.png)

要控制绘制文本时应用的颜色，可以调用 CDC::SetTextColor() 方法。例如，上述名称可以按以下方式绘制为蓝色：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CFont font;

    font.CreatePointFont(920, "Garamond");
    CFont* pFont = pDC->SelectObject(&font);
    pDC->SetTextColor(RGB(0, 125, 250));
    pDC->TextOut(20, 18, "Christine", 9);
    pDC->SelectObject(pFont);
}
```

要产生阴影效果，可以在略有不同的位置添加同一文本的另一副本，并调用 CDC::SetBkMode() 方法。示例如下：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CFont font;

    font.CreatePointFont(920, "Garamond");
    CFont *pFont = pDC->SelectObject(&font);

    pDC->SetBkMode(TRANSPARENT);

    pDC->SetTextColor(RGB(110, 185, 250));
    pDC->TextOut(26, 24, "Christine", 9);

    pDC->SetTextColor(RGB(0, 0, 255));
    pDC->TextOut(20, 18, "Christine", 9);

    pDC->SelectObject(pFont);
    font.DeleteObject();
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_210_0.png)

创建字体最完整的方法之一是使用 CFont::CreateFont() 方法。其语法为：

```cpp
BOOL CreateFont(int nHeight,
                int nWidth,
                int nEscapement,
                int nOrientation,
                int nWeight,
                BYTE bItalic,
                BYTE bUnderline,
                BYTE cStrikeOut,
                BYTE nCharSet,
                BYTE nOutPrecision,
                BYTE nClipPrecision,
                BYTE nQuality,
                BYTE nPitchAndFamily,
                LPCTSTR lpszFaceName);
```

nHeight 参数是应用于文本的高度。

nWidth 值是将应用于文本的所需宽度。

nEscapement 是用于定向文本的角度。角度计算为 0.1 的倍数，并逆时针定向。

nOrientation 是文本相对于水平轴的角度定向。

nWeight 用于尝试控制文本的字体粗细，因为它受设计师设置的字体特性影响。它包含从细到重粗显示文本的值。可能的值为：

| 常量 | 值 | 常量 | 值 |
| :--- | :--- | :--- | :--- |
| FW_DONTCARE | 0 | FW_THIN | 100 |
| FW_EXTRALIGHT | 200 | FW_ULTRALIGHT | 200 |
| FW_LIGHT | 300 | | |
| FW_NORMAL | 400 | FW_REGULAR | 400 |
| FW_MEDIUM | 500 | | |
| FW_SEMIBOLD | 600 | FW_DEMIBOLD | 600 |
| FW_BOLD | 700 | | |
| FW_EXTRABOLD | 800 | FW_ULTRABOLD | 800 |
| FW_BLACK | 900 | FW_HEAVY | 900 |

bItalic 指定字体是否斜体（TRUE）或不斜体（FALSE）。

bUnderline 用于对文本加下划线（TRUE）或不加下划线（FALSE）。

cStrikeOut 指定文本是否应加删除线（TRUE）或不加删除线（FALSE）。

nCharSet 指定使用的字符集。可能的值为：

| 常量 | 值 |
| :--- | :--- |
| ANSI_CHARSET | 0 |
| DEFAULT_CHARSET | 1 |
| SYMBOL_CHARSET | 2 |
| SHIFTJIS_CHARSET | 128 |
| OEM_CHARSET | 255 |

nOutPrecision 控制用于评估此函数中高度、宽度和角度所用数值的精度量。它可以具有以下值之一：OUT_CHARACTER_PRECIS、OUT_STRING_PRECIS、OUT_DEFAULT_PRECIS、OUT_STROKE_PRECIS、OUT_DEVICE_PRECIS、OUT_TT_PRECIS、OUT_RASTER_PRECIS

如果某些字符可能绘制在其预定区域之外，则使用 nClipPrecision 指定如何对其进行裁剪。可能使用的值为 CLIP_CHARACTER_PRECIS、CLIP_MASK、CLIP_DEFAULT_PRECIS、CLIP_STROKE_PRECIS、CLIP_ENCAPSULATE、CLIP_TT_ALWAYS、CLIP_LH_ANGLES。

nQuality 指定函数将尝试匹配字体特性的方式。可能的值为 DEFAULT_QUALITY、PROOF_QUALITY 和 DRAFT_QUALITY。

nPitchAndFamily 指定所用字体的类别。它组合了字体所属的间距和系列。间距可以使用 DEFAULT_PITCH、VARIABLE_PITCH 或 FIXED_PITCH 指定。间距通过按位 OR 运算符与以下值之一组合：

| 值 | 说明 |
| :--- | :--- |
| FF_DECORATIVE | 用于装饰性或花哨字体 |
| FF_DONTCARE | 让编译器指定 |
| FF_MODERN | 具有恒定宽度的现代字体 |
| FF_ROMAN | 具有可变宽度的衬线字体 |
| FF_SCRIPT | 类似手写体的字体 |
| FF_SWISS | 具有可变宽度的无衬线字体 |

lpszFaceName 是所用字体的名称。

创建字体后，可以将其选入设备上下文，并例如用于绘制文本。

使用字体后，应将其删除以回收其变量所占用的内存空间。这是通过调用 CGdiObject::DeleteObject() 方法完成的。

示例如下：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
  CFont font;
  font.CreateFont(46, 28, 215, 0,
                  FW_NORMAL, FALSE, FALSE, FALSE, ANSI_CHARSET,
                  OUT_DEFAULT_PRECIS, CLIP_DEFAULT_PRECIS, DEFAULT_QUALITY,
                  DEFAULT_PITCH | FF_ROMAN, "Times New Roman");
  CFont *pFont = pDC->SelectObject(&font);
  pDC->TextOut(20, 128, "Euzhan Palcy", 12);
  pDC->SelectObject(pFont);
  font.DeleteObject();
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_213_0.png)

请记住，一旦选择了字体等对象，它将保留在设备上下文中，直到另行通知。例如，如果您已创建并选择了字体，则绘制的任何文本都将遵循该字体的特性。如果您想要另一种字体，必须更改先前选择的字体。

计算机使用默认黑色颜色绘制文本。再次说明，如果您想用不同颜色绘制文本，可以先调用 CDC::SetTextColor() 方法并指定所选颜色。

CFont::CreateFont() 方法用于在一步中指定字体的所有特性。或者，如果您想指定每个字体属性，可以声明一个 LOGFONT 变量并对其进行初始化。它定义如下：

```cpp
typedef struct tagLOGFONT {
    LONG lfHeight;
    LONG lfWidth;
    LONG lfEscapement;
    LONG lfOrientation;
    LONG lfWeight;
    BYTE lfItalic;
    BYTE lfUnderline;
    BYTE lfStrikeOut;
    BYTE lfCharSet;
    BYTE lfOutPrecision;
    BYTE lfClipPrecision;
    BYTE lfQuality;
    BYTE lfPitchAndFamily;
    TCHAR lfFaceName[LF_FACESIZE];
} LOGFONT, *PLOGFONT;
```

这次，您不必为结构体的每个成员提供值，即使提供了，也可以按任意顺序提供值。对于未指定值的任何成员，编译器将使用默认值，但您可能不喜欢某些默认值。因此，您应尽可能指定更多值。

初始化 LOGFONT 变量后，调用 CFont::CreateFontIndirect() 方法。其语法为：

```cpp
BOOL CreateFontIndirect(const LOGFONT* lpLogFont);
```

调用此成员函数时，将 LOGFONT 变量作为指针 lpLogFont 传递。

要选择字体，请调用 CDC::SelectObject() 方法。完成后，您可以随意使用新字体。示例如下：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CFont font;
    LOGFONT LogFont;
    LogFont.lfStrikeOut = 0;
    LogFont.lfUnderline = 0;
    LogFont.lfHeight = 42;
    LogFont.lfEscapement = 0;
    LogFont.lfItalic = TRUE;
    font.CreateFontIndirect(&LogFont);
    CFont *pFont = pDC->SelectObject(&font);
    pDC->TextOut(20, 18, "James Kolowski", 14);
    pDC->SelectObject(pFont);
    font.DeleteObject();
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_214_0.png)

## 7.4.4 字体检索

如果正在显示某些文本并且您想获取该文本的字体属性，可以调用 CDC::GetLogFont() 方法。其语法为：

```cpp
int GetLogFont(LOGFONT * lpLogFont);
```

要获取设备上下文上的当前字体特性，请将 LOGFONT 变量作为指针传递给此方法。执行后，它将带有这些特性的 LOGFONT 参数返回。如果此方法成功，则返回 TRUE 或非零值。如果失败，则返回 FALSE 或 0。

示例如下：

```cpp
void CAboutDlg::OnButton1()
{
    CFont *font;
```
