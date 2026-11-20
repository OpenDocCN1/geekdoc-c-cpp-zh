

一个元素。你以当前颜色（选定的颜色）重新绘制选定的元素，将其重置为背景颜色，然后调用函数 Move() 按 distance 指定的距离重新定位该元素。你将稍后将此函数添加到元素类中。当元素移动完毕后，你只需再次使用 Draw() 函数，在新位置以高亮显示它。当移动操作结束时，元素的颜色将恢复正常，因为 OnButtonUp() 处理程序将通过调用 UpdateAllViews() 正常重新绘制所有窗口。

## 让元素自行移动

将 Move() 函数添加为基类 CElement 的虚拟成员。将类定义修改为如下内容：

```
class CElement : public CObject
{
protected:
    int m_PenWidth;          // Pen width
    COLORREF m_Color;        // Color of an element
    CRect m_EnclosingRect;   // Rectangle enclosing an element
    BOOL m_Selected;
    virtual ~CElement();

    // Virtual draw operation
    virtual void Draw(CDC* pDC, CElement* pElement=nullptr) {}
    virtual void Move(const CSize& aSize); // Move an element

    CRect GetBoundRect();    // Get the bounding rectangle for an element
protected:
    CElement();              // Here to prevent it being called
};

```

如前面在讨论 Draw() 成员时所述，尽管此处 Move() 函数的实现没有意义，但由于序列化的要求，你不能将其设为纯虚函数。

现在，你可以为从 CElement 派生的每个类添加 Move() 函数的声明，作为公共成员。在每个类中都是相同的：

```
virtual void Move(const CSize& aSize); // Function to move an element
```

接下来，你可以将 Move() 函数的实现添加到 Elements.cpp 中的 CLine 类：

```
void CLine::Move(const CSize& aSize)
{
    m_StartPoint += aSize;     // Move the start point
    m_EndPoint += aSize;       // and the end point
    m_EnclosingRect += aSize;  // Move the enclosing rectangle
}
```

这很容易，因为 CPoint 和 CRect 类中有重载的 += 运算符。它们都与 CSize 对象一起使用，因此你只需将 aSize 指定的相对距离添加到线条的起点和终点，以及封闭矩形中。

移动 CRectangle 对象更简单：

```
void CRectangle::Move(const CSize& aSize)
{
    m_EnclosingRect += aSize;        // Move the rectangle
}
```

因为矩形由 m_EnclosingRect 成员定义，所以只需移动它即可。

CCircle 类的 Move() 成员相同：

```
void CCircle::Move(const CSize& aSize)
{
    m_EnclosingRect += aSize;        // Move rectangle defining the circle
}
```

移动 CCurve 对象稍微复杂一些，因为它由任意数量的点定义。你可以按如下方式实现该函数：

```
void CCurve::Move(const CSize& aSize)
{
    m_EnclosingRect += aSize;        // Move the rectangle
    // Now move all the points
    std::for_each(m_Points.begin(), m_Points.end(),
                  [&aSize] (CPoint& p) { p += aSize; });
}
```

为了不让你忘记它们，我在此处使用了一个算法和一个 Lambda 表达式。你需要向 Elements.cpp 添加一个针对 algorithm 头文件的 #include 指令。

这仍然并不复杂。你首先使用 CRect 对象的重载 += 运算符移动存储在 m_EnclosingRect 中的封闭矩形。然后，你使用 STL for_each 算法将第三个参数的 Lambda 表达式应用到定义曲线的所有点上。Lambda 表达式的捕获子句通过引用访问 aSize 参数。当然，Lambda 参数必须是引用，以便可以更新原始点。

## 放置元素

单击“移动”菜单项后，光标下的元素将随鼠标移动而移动。现在剩下的就是添加在用户完成移动后将元素放置在指定位置的功能，或中止整个移动操作。要将元素放置在新位置，用户单击鼠标左键，因此你可以在 OnLButtonDown() 处理程序中管理此操作。要中止操作，用户单击鼠标右键——因此你可以将代码添加到 OnButtonDown() 处理程序中来处理此情况。

你可以先处理鼠标左键。当移动模式开启时，你需要将其作为特殊操作来处理。以下更改已加以突出显示：

```
void CSketcherView::OnLButtonDown(UINT nFlags, CPoint point)
{
    CClientDC aDC(this);        // Create a device context
    OnPrepareDC(aDC);           // Get origin adjusted
    aDC.DPtoLP(&point);    // convert point to Logical

    if(m_MoveMode)
    {
        // In moving mode, so drop the element
        m_MoveMode = false;    // Kill move mode
        m_pSelected = nullptr;    // De-select the element
        GetDocument()->UpdateAllViews(0);    // Redraw all the views
        return;
    }
    m_FirstPoint = point;    // Record the cursor position
    SetCapture();    // Capture subsequent mouse messages
}
```

代码非常简单。你首先确保自己处于移动模式。如果是这种情况，只需将移动模式标志设回 false，然后取消选择元素。仅需这些操作，因为你一直在用鼠标跟踪该元素，因此它已经在正确位置。最后，为整理文档的所有视图，你调用文档的 UpdateAllViews() 函数，导致所有视图被重新绘制。

使用类的属性窗口为 CSketcherView 添加 WM_RBUTTONDOWN 消息的处理程序。中止移动的实现必须完成两件事。它必须将元素移回原位并关闭移动模式。你可以在右键按下处理程序中移回元素，但必须将关闭移动模式的操作留给右键弹起处理程序，以允许抑制上下文菜单。移回元素的代码如下：

```
void CSketcherView::OnRButtonDown(UINT nFlags, CPoint point)
{
    if(m_MoveMode)
    {
        // In moving mode, so drop element back in original position
        CClientDC aDC(this);
        OnPrepareDC(&aDC);    // Get origin adjusted
        MoveElement(aDC, m_FirstPoint);    // Move element to original position
        m_pSelected = nullptr;    // De-select element
        GetDocument()->UpdateAllViews(nullptr);    // Redraw all the views
    }
}
```

你首先创建一个 CClientDC 对象供 MoveElement() 函数使用。然后调用 MoveElement() 函数，将当前选定的元素从当前光标位置移动到我们在 m_FirstPoint 中保存的原始光标位置。元素重新定位后，你只需取消选择该元素并重新绘制所有视图。

你必须做的最后一件事是在按钮弹起处理程序中关闭移动模式：

```
void CSketcherView::OnRButtonUp(UINT /* nFlags */, CPoint point)
{
    if(m_MoveMode)
    {
        m_MoveMode = false;
        ClientToScreen(point);
        OnContextMenu(this, point);
    }
}
```

现在，仅在未进行移动模式时才会显示上下文菜单。

## 测试应用程序

上下文弹出菜单现在已全部就绪，可以正常工作。如果你生成 Sketcher，可以从一个上下文菜单中选择元素类型和颜色，或者如果你在某个元素上方，可以从另一个上下文菜单中移动或删除该元素。

## 处理被遮挡的元素

仍有一个你可能想要克服的限制。如果你想要移动或删除的元素被另一个在该元素之后绘制的元素的矩形所包围，你将无法将其高亮显示，因为 Sketcher 始终会先找到外部元素。外部元素完全遮挡了它所包围的元素。这是列表中元素顺序造成的。你可以通过向上下文菜单添加“发送到后面”项来修复此问题，该项将把元素移到列表的开头。

如图 17-6 所示，在 IDR_ELEMENT_MENU 资源的元素下拉菜单中添加一个分隔符和一个菜单项。

![](img/285328c3dc38864544b261ce1963585c_1079_0.png)

图 17-6

你可以通过 CSketcherView 类的属性窗口为该项添加处理程序。最好在视图中处理它，因为那是记录选定元素的位置。在类的属性窗口中选择“事件”工具栏按钮，并双击消息 ID ID_ELEMENT_SENDTOBACK。然后你将能够在下方选择 COMMAND，并在右列中选择 <add:OnElementSendtoBack。你可以按如下方式实现处理程序：

```
void CSketcherView::OnElementSendtoBack()
{
    GetDocument()->SendToBack(m_pSelected); // Move element to start of list
}
```

你将通过将当前选定元素指针传递给公共函数 SendToBack() 来让文档完成工作，该函数在 CSketcherDoc 类中实现。将其添加到类定义中，返回类型为 void，参数类型为 CElement*。你可以按如下方式实现此函数：

```
void CSketcherDoc::SendToBack(CElement* pElement)
{
    if(pElement)
{

