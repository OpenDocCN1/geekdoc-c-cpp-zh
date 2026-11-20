

所有映射模式。要在 MM_TEXT 映射模式下获取边界矩形的角点，从定义矩形左上角的 y 坐标中减去线宽，并将其加到右下角的 y 坐标上。但是，在 MM_LOENGLISH（以及所有其他映射模式）中，y 轴向相反方向增加，因此你需要将线宽加到定义矩形左上角的 y 坐标上，并从右下角的 y 坐标中减去它。对于所有映射模式，你都要从定义矩形左上角的 x 坐标中减去线宽，并将其加到右下角的 x 坐标上。

为了在 Sketcher 中尽可能一致地实现元素类型，你可以在基类的成员中为每个形状存储一个外接矩形。外接矩形需要在构造形状时计算。基类中 GetBoundRect() 函数的工作将是通过按笔宽偏移外接矩形来计算边界矩形。你可以通过添加一个数据成员来存储外接矩形，从而修改 CElement 类定义，如下所示：

```cpp
class CElement : public CObject
{
    protected:
        int m_PenWidth;          // Pen width
        COLORREF m_Color;        // Color of an element
        CRect m_EnclosingRect;   // Rectangle enclosing an element

    public:
        virtual ~CElement();     // Virtual destructor
        virtual void Draw(CDC* pDC);    // Virtual draw operation

        CRect GetBoundRect();    // Get the bounding rectangle for an element

    protected:
        CElement();              // Here to prevent it being called
};
```

你可以通过右键单击类名并在弹出菜单中选择来添加此数据成员，也可以直接在编辑器窗口中连同注释一起添加语句。

现在你可以实现基类的 GetBoundRect() 成员，假设使用 MM_TEXT 映射模式：

```cpp
// Get the bounding rectangle for an element
CRect CElement::GetBoundRect() const
{
    CRect boundingRect(m_EnclosingRect);   // Object to store bounding rectangle

    // Increase the rectangle by the pen width and return it
    boundingRect.InflateRect(m_PenWidth, m_PenWidth);
    return boundingRect;
}
```

这将返回任何派生类对象的边界矩形。你可以使用 CRect 类的 InflateRect() 方法来修改存储在 m_EnclosingRect 成员中的外接矩形的坐标，使矩形四周都按笔宽放大，从而定义边界矩形。

> NOTE 提醒一下，CRect 对象的各个数据成员是 left 和 top（分别存储左上角的 x 和 y 坐标）以及 right 和 bottom（存储右下角的坐标）。这些都是公共成员，因此你可以直接访问它们。一个经常犯的错误，尤其是我自己，就是将坐标对写成 (top, left) 而不是正确的顺序：(left, top)。

## 规范化矩形

InflateRect() 函数的工作原理是从矩形的 top 和 left 成员中减去你给它的值，并将这些值加到 bottom 和 right。这意味着，如果你不确保矩形已规范化，可能会发现矩形实际上在缩小。规范化矩形的 left 值小于或等于 right 值，且 top 值小于或等于 bottom 值。只要你的矩形已规范化，无论映射模式如何，InflateRect() 都能正确工作。你可以通过调用对象的 NormalizeRect() 成员来确保 CRect 对象已规范化。大多数 CRect 成员函数都要求对象已规范化才能按预期工作，因此你需要确保在将外接矩形存储到 m_EnclosingRect 时，它是规范化的。

## 计算线条的外接矩形

你现在只需要在线条的构造函数中添加代码来计算外接矩形：

```cpp
CLine::CLine(const CPoint& start, const CPoint& end, COLORREF aColor)
    : m_StartPoint(start), m_EndPoint(end)
{
    m_Color = aColor;        // Set line color
    m_PenWidth = 1;          // Set pen width

    // Define the enclosing rectangle
    m_EnclosingRect = CRect(start, end);
    m_EnclosingRect.NormalizeRect();
}
```

你在此处使用的 CRect 构造函数的参数是线条的起点和终点。为了确保无论线条起点和终点的相对位置如何，边界矩形的 top 值都小于 bottom 值，你需要调用 m_EnclosingRect 对象的 NormalizeRect() 成员。

## CRectangle 类

虽然你将使用与定义线条相同的数据来定义矩形对象——即矩形对角线上的起点和终点——但你不需要存储定义点。继承自基类的数据成员中的外接矩形已完全定义形状，因此你不需要任何其他数据成员。因此，你可以这样定义类：

```cpp
// Class defining a rectangle object
class CRectangle: public CElement
{
public:
    ~CRectangle(void);
    virtual void Draw(CDC* pDC);    // Function to display a rectangle
    // Constructor for a rectangle object
    CRectangle(const CPoint& start, const CPoint& end, COLORREF aColor);
protected:
    CRectangle(void);    // Default constructor - should not be used
};
```

无参构造函数现在是 protected 的，以防止其在外部使用。矩形的定义变得非常简单——只有一个构造函数、虚函数 Draw()，以及类 protected 部分中的无参构造函数。

### CRectangle 类构造函数

新 CRectangle 构造函数的代码与 CLine 构造函数的代码有些相似：

```cpp
// CRectangle class constructor
CRectangle::CRectangle(const CPoint& start, const CPoint& end, COLORREF aColor)
{
    m_Color = aColor;    // Set rectangle color
    m_PenWidth = 1;    // Set pen width

    // Defines the enclosing rectangle
    m_EnclosingRect = CRect(start, end);
    m_EnclosingRect.NormalizeRect();
}
```

如果你手动修改了 CRectangle 类定义，则构造函数没有骨架定义，因此你只需将定义直接添加到 Elements.cpp 中。构造函数只需存储颜色和笔宽，并从作为参数传递的点计算外接矩形。

### 绘制矩形

CDC 类中有一个名为 Rectangle() 的成员用于绘制矩形。该函数绘制一个闭合图形并用当前画刷填充它。你可能会觉得这并不完全是你想要的，因为你只想绘制矩形轮廓，但通过选择 NULL_BRUSH，你绘制的正好就是轮廓。顺便说一下，还有一个名为 PolyLine() 的函数，它从点数组绘制由多条线段组成的形状，或者你也可以再次使用 LineTo()，但最简单的方法是使用 Rectangle() 函数：

```cpp
// Draw a CRectangle object
void CRectangle::Draw(CDC* pDC)
{
    // Create a pen for this object and
    // initialize it to the object color and line width of m_PenWidth
    CPen aPen;
    if(!aPen.CreatePen(PS_SOLID, m_PenWidth, m_Color))
    {
      // Pen creation failed
      AfxMessageBox(_T("Pen creation failed drawing a rectangle"), MB_OK);
      AfxAbort();
    }

    // Select the pen
    CPen* pOldPen = pDC->SelectObject(&aPen);
    // Select the brush
    CBrush* pOldBrush = (CBrush*)pDC->SelectStockObject(NULL_BRUSH);

    // Now draw the rectangle
    pDC->Rectangle(m_EnclosingRect);

    pDC->SelectObject(pOldBrush);   // Restore the old brush
    pDC->SelectObject(pOldPen);     // Restore the old pen
}
```

设置好笔和画刷后，你只需将整个矩形直接传递给 Rectangle() 函数即可绘制。剩下的工作就是随后清理并恢复设备上下文的旧笔和旧画刷。

## CCircle 类

CCircle 类的接口与 CRectangle 类的接口无异。你可以仅通过其外接矩形来定义圆，因此类定义如下：

```cpp
// Class defining a circle object
class CCircle: public CElement
{
public:
    // Circle(void);
    virtual void Draw(CDC* pDC);   // Function to display a circle

    // Constructor for a circle object
    CCircle(const CPoint& start, const CPoint& end, COLORREF aColor);

protected:
    CCircle(void);                 // Default constructor - should not be used
};
```

你已定义一个公共构造函数，用于从两个点创建圆，并且无参构造函数是 protected 的，以防止其在外部使用。你还在类定义中添加了绘图函数的声明。

### 实现 CCircle 类

如前所述，创建圆时，按下左键的点是圆心，在按住左键移动光标后，释放按钮的点是最终圆周上的一个点。构造函数的工作是将这些点转换为类中用于定义圆的形式。

