

只要笔成功初始化，函数就返回 TRUE，否则返回 FALSE。第一个参数定义线条样式，必须是以下符号值之一：

| 笔样式 | 说明 |
| :--- | :--- |
| PS_SOLID | 笔绘制实线。 |
| PS_DASH | 笔绘制虚线。仅当笔宽度为 1 时，此线条样式有效。 |
| PS_DOT | 笔绘制点线。仅当笔宽度为 1 时，此线条样式有效。 |
| PS_DASHDOT | 笔绘制交替的短划线和点组成的线条。仅当笔宽度为 1 时，此线条样式有效。 |
| PS_DASHDOTDOT | 笔绘制交替的短划线和双点组成的线条。仅当笔宽度为 1 时，此线条样式有效。 |
| PS_NULL | 笔不绘制任何内容。 |
| PS_INSIDEFRAME | 笔绘制实线，但与 PS_SOLID 不同，指定线条的点位于笔的边缘而非中心，因此绘制的对象永远不会超出椭圆等封闭形状的定义矩形。 |

> 注意 还有另一个 CPen 类构造函数，可让你创建自己的线条样式。你通过一个值数组来指定线条样式，这些值指定线条中短划线和空格的长度。

CreatePen() 的第二个参数定义线条宽度。如果 nWidth 为 0，则线条宽度为一个像素，与当前映射模式无关。对于 1 或更大的值，笔宽度由映射模式决定的单位表示。例如，在 MM_TEXT 模式下，nWidth 为 2 表示两个像素；在 MM_LOENGLISH 模式下，笔宽度为 0.02 英寸。

最后一个参数指定线条颜色，因此你可以使用以下语句初始化笔：

```cpp
aPen.CreatePen(PS_SOLID, 2, RGB(255, 0, 0)); // Create a red solid pen
```

如果映射模式是 MM_TEXT，此笔绘制宽度为两个像素的实线红线。RGB 是你在第 13 章中遇到的宏。它创建一个 24 位颜色值，由三个无符号字节整数值组成，分别表示颜色的红、绿、蓝分量的强度。

你也可以使用构造函数创建带有指定线条类型、宽度和颜色的笔对象：

```cpp
CPen aPen(PS_SOLID, 2, RGB(0, 255, 0)); // Create a green solid pen
```

以这种方式创建自己的笔时，你实际上是在创建一个由 CPen 对象封装的 Windows GDI PEN 对象。当 CPen 对象被销毁时，CPen 析构函数会自动删除 GDI 笔对象。如果你显式创建 GDI PEN 对象，则必须通过调用 DeleteObject() 并将 PEN 对象作为参数来删除该对象。

## 使用笔

要使用笔，必须将其选入设备上下文。为此，你需要调用 CDC 对象的 SelectObject() 函数。要选择笔，请以笔对象的地址作为参数调用此函数。该函数返回指向先前笔对象的指针，以便你保存旧笔并在绘制完成后将其恢复。选择笔的典型语句如下：

```cpp
CPen* pOldPen = pDC->SelectObject(&aPen); // Select aPen as the pen
```

在使用完所选入设备上下文的任何对象后，必须始终将设备上下文恢复到其原始状态。完成后，要恢复旧笔，请再次调用 SelectObject()，并将原始调用返回的指针作为参数传递：

```cpp
pDC->SelectObject(pOldPen); // Restore the old pen
```

如果你将 CSketchView 中 OnDraw() 函数的先前版本修改为以下内容，就可以看到所有这些内容的实际效果：

```cpp
void CSketchView::OnDraw(CDC* pDC)
{
    CSketchDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    if (!pDoc)
        return;

    // Declare a pen object and initialize it as
    // a red solid pen drawing a line 2 pixels wide
    CPen aPen;
    aPen.CreatePen(PS_SOLID, 2, RGB(255, 0, 0));

    CPen* pOldPen = pDC->SelectObject(&aPen); // Select aPen as the pen
    pDC->Ellipse(50,50,150,150); // Draw the 1st (large) circle

    // Define the bounding rectangle for the 2nd (smaller) circle
    CRect rect(250,50,300,100);
    CPoint start(275,100); // Arc start point
    CPoint end(250,75); // Arc end point
    pDC->Arc(rect, start, end); // Draw the second circle
    pDC->SelectObject(pOldPen); // Restore the old pen
}
```

如果使用此版本的 OnDraw() 生成并运行 Sketcher，你将看到与之前相同的曲线，但这次线条会更粗且为红色。你可以通过尝试 CreatePen() 函数的不同参数组合并观察其效果，来有益地试验此示例。请注意，我们忽略了 CreatePen() 函数返回的值，因此存在函数失败且程序未检测到的风险。在这里无关紧要，因为程序很简单，但在开发程序时，检查此类失败非常重要。

## 创建画刷

CBrush 类的对象封装了一个 Windows 画刷。你可以将画刷定义为实线、阴影或图案。画刷是一个 8×8 像素块，会在要填充的区域上重复。

要定义实色画刷，只需在创建对象时指定颜色即可。例如：

```cpp
CBrush aBrush(RGB(255,0,0)); // Define a red brush
```

这定义了一个红色画刷。传递给 CBrush 构造函数的值必须是 COLORREF 类型，这是 RGB() 宏生成的类型，因此这是指定颜色的好方法。

另一个构造函数定义阴影画刷。它需要两个参数：第一个定义阴影类型，第二个指定颜色。阴影参数可以是以下任意值：

| 阴影样式 | 说明 |
|---|---|
| HS_HORIZONTAL | 水平阴影 |
| HS_VERTICAL | 垂直阴影 |
| HS_BDIAGONAL | 从左到右以 45 度向下的阴影 |
| HS_FDIAGONAL | 从左到右以 45 度向上的阴影 |
| HS_CROSS | 水平和垂直交叉阴影 |
| HS_DIAGCROSS | 45 度交叉阴影 |

要获取红色、45 度交叉阴影画刷，可以使用以下语句定义 CBrush 对象：

```cpp
CBrush aBrush(HS_DIAGCROSS, RGB(255,0,0));
```

你可以像初始化 CPen 对象一样初始化 CBrush 对象，即调用 CBrush 对象的 CreateSolidBrush() 成员将其初始化为实线画刷，调用 CreateHatchBrush() 成员将其初始化为阴影画刷。它们需要与等效构造函数相同的参数。例如，你可以使用以下语句创建与之前相同的阴影画刷：

```cpp
CBrush aBrush;
aBrush.CreateHatchBrush(HS_DIAGCROSS, RGB(255, 0, 0)); // Define a brush object
```

## 使用画刷

要使用画刷，你需要通过调用 CDC 对象的 `SelectObject()` 成员将画刷选入设备上下文，这与处理笔的方式类似。此成员函数被重载以支持将画刷对象选入设备上下文。这将选择之前定义的画刷：

```cpp
CBrush* pOldBrush = pDC->SelectObject(&aBrush); // Select the brush into the DC
```

`SelectObject()` 返回指向旧画刷的指针，如果操作失败则返回 `nullptr`。完成后，你可以使用返回的指针在设备上下文中恢复旧画刷。

有七种可用的标准画刷，由预定义常量标识。它们是：

| GRAY_BRUSH | LTGRAY_BRUSH | DKGRAY_BRUSH |
| :--- | :--- | :--- |
| BLACK_BRUSH | WHITE_BRUSH | |
| HOLLOW_BRUSH | NULL_BRUSH | |

这些名称都非常自解释。要使用其中一种，请调用 CDC 对象的 `SelectStockObject()` 成员，并将要使用的画刷的符号名称作为参数。要选择不填充封闭形状内部的空画刷，你可以这样写：

```cpp
CBrush* pOldBrush = dynamic_cast<CBrush*>(pDC->SelectStockObject(NULL_BRUSH));
```

pDC 是指向 CDC 对象的指针，与之前一样。你也可以使用 `SelectStockObject()` 函数选择一系列标准笔中的一种。标准笔的符号为 `BLACK_PEN`、`NULL_PEN`（不绘制任何内容）和 `WHITE_PEN`。`SelectStockObject()` 适用于多种对象类型。你在本章中已经见过笔和画刷，但它也适用于字体。`SelectStockObject()` 的返回类型为 `CGdiObject*`。`CGdiObject` 是所有 GDI 对象类的基类，因此指向此类类型的指针可以存储任何 GDI 对象的地址。你可以将 `SelectObject()` 或 `SelectStockObject()` 返回的指针存储为 `CGdiObject*` 类型，并在要恢复时将其传递给 `SelectObject()`。但是，最好将指针值 `dynamic_cast` 为适当的类型，以便你可以跟踪正在恢复的对象类型。

使用存储画刷并在完成后恢复旧画刷的典型编码模式如下：

```cpp
CBrush* pOldBrush = dynamic_cast<CBrush*>(pDC->SelectStockObject(NULL_BRUSH));
```

```cpp
// draw something...
```

```cpp
pDC->SelectObject(pOldBrush); // Restore the old brush
```

