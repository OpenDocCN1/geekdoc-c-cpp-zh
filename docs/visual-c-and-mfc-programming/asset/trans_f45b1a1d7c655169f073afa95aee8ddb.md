

```
COLORREF NewColor;
}
```

声明此类变量时或之后，可以使用 32 位十进制值对其进行初始化。
示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    COLORREF NewColor = 16711935;
}
```

虽然上述数字（16711935）是合法的颜色值，但它并没有太多含义。要创建颜色值，Win32 API 提供了 RGB 宏。其语法是：

```
COLORREF RGB(BYTE byRed, BYTE byGreen, BYTE byBlue);
```

RGB 宏的行为类似于函数，允许您传递三个用逗号分隔的数值。每个值必须在 0 到 255 之间。因此，上述初始化可以按以下方式完成：

```
void CExoView::OnDraw(CDC* pDC)
{
    COLORREF NewColor = RGB(255, 0, 255);
}
```

无论颜色是通过 32 位整数初始化还是使用 RGB 宏，如果您想获取颜色的红、绿、蓝值，可以使用 GetRValue()、GetGValue() 或 GetBValue() 宏来提取每个值。这些宏的语法是：

```
BYTE GetRValue(DWORD rgb);
BYTE GetGValue(DWORD rgb);
BYTE GetBValue(DWORD rgb);
```

每个宏都以 32 位值作为参数 arg。GetRValue() 宏返回 rgb 数字的红色值。GetGValue() 宏返回 rgb 数字的绿色值。GetBValue() 宏返回 rgb 数字的蓝色值。

### 7.1.3 调色板

设备独立性是指应用程序能够在无论绘图在哪个设备上执行的情况下，绘制其预期的图形、文本、形状和显示颜色。处理此问题的一种方法是在操作系统级别管理颜色，以便 Microsoft Windows 可以选择正确的颜色来渲染对象或其部分。在某些情况下，设备（如显示器或打印机）可能需要处理其被要求执行的任务的着色细节。

调色板是设备可以显示的颜色列表。例如，某个设备可能只能处理两种颜色；黑白打印机就是这种情况。另一个设备可能能够使用更多颜色。为了控制这种情况，Microsoft Windows 会跟踪计算机上安装的每个设备的调色板。

调色板有两种类型。默认调色板是操作系统在设备上使用的颜色列表，除非收到其他通知。默认情况下通常有 20 种保留颜色。逻辑调色板是应用程序为特定设备上下文创建的调色板。

## 7.2 使用颜色绘图

### 7.2.1 为像素着色

如上所述，像素是保存颜色的实际对象。尽管它非常小，但您可以访问像素并更改其颜色。像素存储在 [x][y] 值的数组中。事实上，当您尝试访问像素时，系统会要求您为其提供颜色。要更改像素的颜色，可以调用 CDC::SetPixel() 方法。其语法是：

```
COLORREF SetPixel(int x, int y, COLORREF crColor);
COLORREF SetPixel(POINT point, COLORREF crColor);
```

您要访问的像素由其 x 和 y 坐标定义，也可以将 POINT 或 CPoint 对象作为 point 参数来指定。您要指定的颜色是 crColor 参数。

### 7.2.2 带 3-D 效果的矩形

使用颜色，您可以绘制带有 3-D 效果的矩形。为此，CDC 类提供了 Draw3dRect() 方法。其语法是：

```
void Draw3dRect(LPCRECT lpRect,
COLORREF crlTopLeft, COLORREF crlBottomRight);
void Draw3dRect(int x, int y, int cx, int cy,
COLORREF crlTopLeft, COLORREF crlBottomRight);
```

要绘制的矩形可以通过 x、y、cx 和 cy 参数提供其位置和大小。您也可以将其作为指向 RECT 或 CRect 的指针传递给 lpRect 参数。为矩形的顶部和左侧指定颜色作为 crlTopLeft 参数。crlBottomRight 参数保存矩形右侧和底部的颜色。

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
 pDC->Draw3dRect(20, 24, 238, 108, RGB(192, 192, 192), RGB(128, 128, 128));
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_201_0.png)

### 7.2.3 绘制文本

默认情况下，CDC 类能够使用预选字体（称为系统字体）绘制文本。要绘制文本，可以使用 CDC::TextOut() 方法。其语法是：

```
virtual BOOL TextOut(int x, int y, LPCTSTR lpszString, int nCount);
```

要使用此方法，必须指定文本的起始位置。该位置从 (0, 0) 原点向右（x）和向下（y）确定。要显示的文本是 lpszString。nCount 值是文本的长度。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->TextOut(50, 42, "Johnny Carson", 13);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_201_1.png)

如果要控制绘制文本所使用的颜色，请使用 CDC::SetTextColor() 方法，其语法是：

```
virtual COLORREF SetTextColor(COLORREF crColor);
```

参数可以作为 COLORREF 变量提供，也可以通过调用 RGB 宏提供。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetTextColor(RGB(255, 25, 2));
    pDC->TextOut(50, 42, "Johnny Carson", 13);
}
```

正如您将在后续关于设备上下文的内容中了解到的，一旦更改了其某个特征，它将保持不变，直到您再次更改它。这类似于拿起勺子开始吃饭。只要您在吃饭，就只能使用那把勺子。如果您想切肉，必须将手中的勺子换成刀。同样，如果您更改了文本颜色并绘制多行文本，所有文本都将使用相同的颜色。如果您想使用不同的颜色，必须再次调用 SetTextColor() 方法来更改颜色。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetTextColor(RGB(255, 25, 2));
    pDC->TextOut(50, 42, "Johnny Carson", 13);

    pDC->SetTextColor(RGB(12, 25, 255));
    pDC->TextOut(50, 80, "The once king of late-night", 27);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_202_0.png)

如果要突出显示文本（即更改其背景），可以调用 CDC::SetBkColor() 方法。其语法是：

```
virtual COLORREF SetBkColor(COLORREF crColor);
```

必须将要使用的颜色作为 crColor 参数提供。如果此方法成功，它会更改接下来要绘制的文本的背景，并返回之前的背景颜色，您可以在以后恢复它。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetTextColor(RGB(255, 25, 2));
    pDC->TextOut(50, 42, "Johnny Carson", 13);

    pDC->SetBkColor(RGB(0, 0, 128));
    pDC->SetTextColor(RGB(128, 255, 255));
    pDC->TextOut(50, 60, "The once king of late-night", 27);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_203_0.png)

如果要了解绘制对象上应用的背景颜色，可以调用 CDC::GetBkColor() 方法。其语法是：

```
COLORREF GetBkColor() const;
```

此成员函数返回用于突出显示文本的颜色（如果文本被突出显示）。文本的突出显示实际上由 CDC::SetBkMode() 方法控制，其语法是：

```
int SetBkMode(int nBkMode);
```

此方法指定是否应用背景颜色。这是由 nBkMode 参数设置的。它可以有两个值之一。如果它是：

- **OPAQUE**: 背景将使用 crColor 值绘制
- **TRANSPARENT**: 不会绘制背景

如果要了解绘制对象应用了什么背景模式，可以调用 CDC::GetBkMode() 方法。其声明如下：

```
int GetBkMode() const;
```

您还可以绘制文本并将其包含在（彩色）矩形中。这可以使用 CDC::ExtTextOut() 方法完成。其语法是：

```
virtual BOOL ExtTextOut(int x, int y, UINT nOptions, LPCRECT lpRect,
LPCTSTR lpszString, UINT nCount, LPINT lpDxWidths);
```

x 和 y 值指定要绘制的文本的第一个字符的位置。
nOptions 参数包含一个常量，用于确定如何绘制矩形。
它可以是：

