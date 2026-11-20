

正在操作。同样，当你想要使用另一个上下文菜单时——例如更改颜色——你需要确保右键单击鼠标时光标下没有元素。要准确显示光标下的哪个元素，你需要在右键单击发生前以某种方式将其高亮。

你可以修改元素的 Draw() 成员函数以适应此需求。你只需要向 Draw() 函数传递一个额外参数，以指示何时应高亮元素。如果你将当前选中元素的地址（保存在视图的 m_pSelected 成员中）传递给 Draw() 函数，你就可以将其与此指针（this）进行比较，以判断它是否是当前元素。

所有高亮的工作方式都相同，因此我们以 CLine 成员为例。你可以将类似代码添加到其他元素类型的每个类中。在开始修改 CLine 之前，你必须先修改基类 CElement 的定义：

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1068_0.png)

```cpp
class CElement : public CObject
{
protected:
    int m_PenWidth;        // Pen width
    COLORREF m_Color;      // Color of an element
    CRect m_EnclosingRect; // Rectangle enclosing an element
public:
    virtual ~CElement();   // Virtual draw operation
    virtual void Draw(CDC* pDC, CElement* pElement=nullptr) {}
    CRect GetBoundRect() const; // Get the bounding rectangle for an element
protected:
    CElement();            // Here to prevent it being called
};
```

代码片段 Elements.h

此更改是向虚函数 Draw() 添加第二个参数。这是一个指向元素的指针。将第二个参数初始化为 nullptr 的原因是允许只使用一个参数调用该函数；第二个参数将默认提供为 nullptr。

你需要以完全相同的方式修改从 CElement 派生的每个类中 Draw() 函数的声明。例如，你应该将 CLine 类定义更改为以下内容：

```cpp
class CLine :
    public CElement
{
public:
    CLine(void);
    // Function to display a line
    virtual void Draw(CDC* pDC, CElement* pElement=nullptr);
    // Constructor for a line object
    CLine(const CPoint& Start, const CPoint& End, COLORREF aColor);
protected:
    CPoint m_StartPoint;    // Start point of line
    CPoint m_EndPoint;      // End point of line
    CLine(void);            // Default constructor - should not be used
};
```

从 CElement 派生的每个类的 Draw() 函数实现都需要以相同的方式扩展。CLine 类的函数如下：

```cpp
void CLine::Draw(CDC* pDC, CElement* pElement)
{
// Create a pen for this object and
// initialize it to the object color and line width m_PenWidth
CPen aPen;
if(!(aPen.CreatePen(PS_SOLID, m_PenWidth, this==pElement ? SELECT_COLOR : m_Color)))
{
    // Pen creation failed. Abort the program
    AfxMessageBox(_T("Pen creation failed drawing a line"), MB_OK);
    AfxAbort();
}

CPen* pOldPen = pDC->SelectObject(aPen);    // Select the pen

// Now draw the line
pDC->MoveTo(m_StartPoint);
pDC->LineTo(m_EndPoint);

pDC->SelectObject(pOldPen);    // Restore the old pen
}
```

代码片段 Elements.cpp

这是一个非常简单的更改。CreatePen() 函数的第三个参数现在是一个条件表达式。你根据 pElement 是否与当前 CLine 元素指针 this 相同来选择画笔的颜色。如果是，你为画笔选择 SELECT_COLOR，而不是线条的原始颜色。

当你更新了 CElement 所有子类的 Draw() 函数后，可以将 SELECT_COLOR 的定义添加到 SketcherConstants.h 文件中：

```cpp
// SketcherConstants.h : definitions of constants
// Definitions of constants

#pragma once

// Element type definitions
enum ElementType { LINE, RECTANGLE, CIRCLE, CURVE };

// Color values for drawing
const COLORREF BLACK = RGB(0,0,0);
const COLORREF RED = RGB(255,0,0);
const COLORREF GREEN = RGB(0,255,0);
const COLORREF BLUE = RGB(0,0,255);

const COLORREF SELECT_COLOR = RGB(255, 0, 180);
//////////////////////////////////////////////
```

你几乎已经实现了高亮功能。CElement 类的派生类现在可以在需要时将自身绘制为选中状态——你只需要一个机制来导致元素被选中。那么应该在哪里创建这个机制呢？你可以在 CSketcherView 类的 OnMouseMove() 处理程序中确定光标下是否有元素，因此这显然是加速高亮的位置。

对 OnMouseMove() 处理程序的修改如下：

```cpp
void CSketcherView::OnMouseMove(UINT nFlags, CPoint point)
{
    // Define a Device Context object for the view
    CClientDC aDC(this);                                    // DC is for this view
    OnPrepareDC(aDC);                                       // Get origin adjusted
    aDC.DPtoLP(&point);                                     // Convert point to logical coordinates
    if ((nFlags & MK_LBUTTON) && (this == GetCapture()))
    {
        // Code as before...
    }
    else
    {   // We are not creating an element to do highlighting
        CSketcherDoc* pDoc=GetDocument();                   // Get a pointer to the document
        CElement* pOldSelected(m_pSelected);
        m_pSelected = pDoc->FindElement(point);             // Set selected element
        if(m_pSelected == pOldSelected)
        {
            if(m_pSelected)
            {
                InvalidateRect(m_pSelected->GetBoundRect(), FALSE);
                if(pOldSelected)
                    InvalidateRect(pOldSelected->GetBoundRect(), FALSE);
                pDoc->UpdateAllViews(nullptr);
            }
        }
    }
}
```

你必须跟踪之前高亮过的任何元素，因为如果有新元素，你必须取消高亮旧元素。为此，在检查选中元素之前，你将 m_pSelected 的值保存在 pOldSelected 中。然后，你将文档对象的 FindElement() 函数返回的地址存储在 m_pSelected 中。

如果 pOldSelected 和 m_pSelected 相等，那么它们要么都包含同一元素的地址，要么都为零。如果它们都包含有效地址，则该元素上次已经高亮过了。如果它们都为零，则没有高亮任何内容，也无需执行任何操作。因此，无论哪种情况，你都不需要做任何事。

因此，你只希望在 m_pSelected 不等于 pOldSelected 时才执行操作。如果 m_pSelected 不是 nullptr，你需要让它重新绘制，因此你调用 InvalidateRect()，第一个参数为元素的边界矩形，第二个参数为 FALSE，以不擦除背景。如果 pOldSelected 也不为 null，你必须以同样的方式使旧元素的边界矩形失效，从而取消高亮旧元素。最后，你为文档对象调用 UpdateAllViews() 以更新视图。

## 绘制高亮元素

你仍需要安排高亮元素实际被绘制为高亮状态。在某个地方，m_pSelected 指针必须传递给每个元素的绘制函数。唯一可以这样做的地方是在视图的 OnDraw() 函数中：

```cpp
void CSketcherView::OnDraw(CDC* pDC)
{
    CSketcherDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    if (!pDC)
        return;

    CElement* pElement(nullptr);
    for(auto iter = pDoc->begin(); iter != pDoc->end(); ++iter)
    {
        pElement = *iter;
        if(pDC->RectVisible(pElement->GetBoundRect())) // If the element is visible
            pElement->Draw(pDC, m_pSelected); // ...draw it
    }
}
```

你只需要更改一行。元素的 Draw() 函数添加了第二个参数，用于传达要高亮元素的地址。

## 测试高亮功能

这就是高亮功能始终正常工作所需的全部内容。这并非易事，但另一方面，也并非极其困难。你可以构建并运行 Sketcher 来试用。每当光标下有元素时，该元素会以洋红色绘制。这使得在右键单击鼠标之前，很明显上下文菜单将作用于哪个元素，并且意味着你预先知道将显示哪个上下文菜单。

## 处理菜单消息

下一步是为你之前添加的 Move 和 Delete 菜单项的处理程序主体提供代码。你可以先添加 Delete 的代码，因为它是两者中较简单的一个。

## 删除元素

在 CSketcherView 类的 OnElementDelete() 处理程序中，删除当前选中元素所需的代码很简单：

```cpp
void CSketcherView::OnElementDelete()
{
    if(m_pSelected)
    {
        CSketcherDoc* pDoc = GetDocument(); // Get the document pointer
        pDoc->DeleteElement(m_pSelected); // Delete the element
        pDoc->UpdateAllViews(nullptr); // Redraw all the views
        m_pSelected = nullptr; // Reset selected element ptr
    }
}

