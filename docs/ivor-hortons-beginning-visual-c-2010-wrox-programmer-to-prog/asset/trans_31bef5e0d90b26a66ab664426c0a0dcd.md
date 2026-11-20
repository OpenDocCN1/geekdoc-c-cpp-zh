

因为你在视图类的成员函数中创建 CElement 类对象，并且在定义指向临时元素的数据成员时引用了 CElement 类，因此你应该在 SketchView.h 中添加 Elements.h 的 #include 指令，紧跟在 #pragma once 指令之后。

## CElement 类

你现在可以开始完善元素类定义了。随着你向 Sketcher 应用程序添加越来越多的功能，你将逐步完成这项工作——但现在你需要什么呢？一些数据项，例如颜色，显然是所有元素类型共有的，因此你可以将它们放在 CElement 类中，以便在每个派生类中继承；然而，定义特定元素属性的类中的其他数据成员差异很大，因此你将在它们所属的特定派生类中声明这些成员。

因此，CElement 类将仅包含在派生类中被重写的虚函数，以及在所有派生类中相同的数据和函数成员。虚函数将是通过指针为特定对象自动选择的函数。你可以使用之前使用过的“添加成员向导”将这些成员添加到 CElement 类，但此次请手动修改类，以作变化。目前，你可以将 CElement 类定义修改为如下内容：

```
class CElement: public CObject
{
protected:
    int m_PenWidth;        // Pen width
    COLORREF m_Color;      // Color of an element
public:
    virtual ~CElement();   //
    virtual void Draw(CDC* pDC); // Virtual draw operation
    CRect GetBoundRect() const; // Get the bounding rectangle for an element
protected:
    CElement();            // Here to prevent it being called
};
```

我已将构造函数的访问权限从 public 改为 protected，以防止其从类外部被调用。目前，将由派生类继承的成员包括：存储颜色的数据成员 m_Color、存储笔宽度的成员，以及计算元素边界矩形的成员函数 GetBoundRect()。该函数返回 CRect 类型的值，即包围图形的矩形。

你还有一个虚函数 Draw()，它在派生类中实现，用于绘制特定对象。Draw() 函数需要传入一个指向 CDC 对象的指针，以便访问之前见过的允许在设备上下文中绘制的绘图函数。

你可能会想将 Draw() 成员声明为 CElement 类中的纯虚函数——毕竟，它在这个类中没有任何有意义的内容。这也会强制在任何派生类中定义它。通常，你会这样做，但 CElement 类从 CObject 继承了一个名为序列化的功能，你将稍后使用它将对象存储到文件中，而这要求 CElement 类的实例可以被创建。带有纯虚函数成员的类是抽象类，抽象类的实例无法创建。如果你想使用 MFC 的序列化功能来存储对象，你的类不能是抽象类。你还必须为类提供一个无参构造函数，以使其可序列化。

> 注意：请注意，序列化是将对象写入文件的通用术语。C++/CLI 应用程序中的序列化与 MFC 中的序列化工作方式不同。

你也可能会想将 GetBoundRect() 函数声明为返回指向 CRect 对象的指针——毕竟，你将把指针传递给视图类中的 InvalidateRect() 成员函数；然而，这可能会导致问题。你将在函数内部作为局部对象创建 CRect 对象，因此指针在从 GetBoundRect() 函数返回时将指向一个不存在的对象。你可以通过在堆上创建 CRect 对象来绕过这个问题，但随后，你需要确保在使用后将其删除；否则，你将用 CRect 对象填满堆——每次调用 GetBoundRect() 都会创建一个新对象。

## CLine 类

你可以将 CLine 类的定义修改为如下内容：

```
class CLine : public CElement
{
public:
    virtual void Draw(CDC* pDC); // Function to display a line
    // Constructor for a line object
    CLine(const CPoint& start, const CPoint& end, COLORREF aColor);

protected:
    CPoint m_StartPoint;        // Start point of line
    CPoint m_EndPoint;          // End point of line
    CLine(void);                // Default constructor should not be used
};
```

定义线条的数据成员是 m_StartPoint 和 m_EndPoint，它们都被声明为 protected。该类有一个公共构造函数，其参数用于定义线条的值，而无参默认构造函数已被移动到类的 protected 部分，以防止其在外部使用。前两个构造函数参数是 const 引用，以避免在创建 CLine 对象时复制 CPoint 对象。

## 实现 CLine 类

你将成员函数的实现添加到 Elements.cpp 文件中，该文件是在创建 CElement 类时由类向导创建的。stdafx.h 文件已包含在此文件中，以使标准系统头文件的定义可用。你现在可以将 CLine 类的构造函数添加到 Elements.cpp 文件中。

## CLine 类构造函数

构造函数的代码如下：

```
// CLine class constructor
CLine::CLine(const CPoint& start, const CPoint& end, COLORREF aColor):
    m_StartPoint(start), m_EndPoint(end)
{
    m_PenWidth = 1;       // Set pen width
    m_Color = aColor;     // Set line color
}
```

你首先使用作为前两个参数传递的对象引用来初始化 m_StartPoint 和 m_EndPoint 成员。笔宽度在继承的 m_PenWidth 成员中设置为 1，颜色存储在从 CElement 类继承的 m_Color 成员中。

## 绘制线条

CLine 类的 Draw() 函数也不太困难，尽管你确实需要考虑绘制线条时要使用的颜色：

```
// Draw a CLine object
void CLine::Draw(CDC* pDC)
{
    // Create a pen for this object and
    // initialize it to the object color and line width m_PenWidth
    CPen aPen;
    if(!aPen.CreatePen(PS_SOLID, m_PenWidth, m_Color))
    {
        // Pen creation failed. Abort the program
        AfxMessageBox(_T("Pen creation failed drawing a line"), MB_OK);
        AfxAbort();
    }

    CPen* pOldPen = pDC->SelectObject(&aPen); // Select the pen

    // Now draw the line
    pDC->MoveTo(m_StartPoint);
    pDC->LineTo(m_EndPoint);

    pDC->SelectObject(pOldPen);       // Restore the old pen
}
```

你创建一个新的笔，使用适当的颜色和由 m_PenWidth 指定的线条粗细，只不过这次，你要确保创建成功。在不太可能发生失败的情况下，最可能的原因是内存不足，这是一个严重问题。这几乎总是由程序中的错误引起，因此你编写了该函数来调用 AfxMessageBox()（这是一个用于显示消息框的 MFC 全局函数），然后调用 AfxAbort() 来终止程序。AfxMessageBox() 的第一个参数指定要显示的消息，第二个参数指定应包含一个确定按钮。你可以通过将光标放在编辑器窗口中的函数名内，然后按 F1 键来获取有关这两个函数的更多信息。

将笔选入设备上下文后，你将当前位置移动到 m_StartPoint 数据成员定义的线条起点，然后从该点绘制到终点。最后，你在设备上下文中恢复旧笔，至此完成。

## 创建边界矩形

乍一看，获取图形的边界矩形似乎微不足道。例如，线条始终是其外接矩形的对角线，而圆由其外接矩形定义，但存在一些小复杂之处。图形必须完全位于矩形内部；否则，图形的一部分可能无法绘制。因此，在创建边界矩形时，你必须考虑用于绘制图形的线条粗细。此外，如何计算定义边界矩形的坐标调整取决于映射模式，因此你也必须考虑这一点。

请参阅图 16-15，它与获取线条和圆的边界矩形的方法有关。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1016_0.png)

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1016_1.png)

图 16-15

我将用于绘制图形的矩形称为外接矩形，而将考虑笔宽度的矩形称为边界矩形，以便加以区分。图 16-15 显示了带有外接矩形的图形，以及偏移了线条粗细的边界矩形。这里显然是夸张的，以便你可以看到发生了什么。

在不同映射模式下计算边界矩形坐标的差异仅涉及 y 坐标；x 坐标的计算对于

