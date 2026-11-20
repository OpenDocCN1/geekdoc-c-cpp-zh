

CText 对象是使用 `make_shared<T>()` 函数创建的，因为文档中的列表存储指向元素的 `shared_ptr<CElement>` 指针。您可以将类型为 `shared_ptr<CText>` 的指针存储在 `shared_ptr<CElement>` 变量中，因为 CText 派生自 CElement。您通过调用 `CSketcherDoc` 的 `AddElement()` 成员，将新元素添加到文档中，并将新文本元素的指针作为参数。最后，`UpdateAllViews()` 的第一个参数为 `nullptr`，指定要更新所有视图。请记住，您需要在 `SketcherView.cpp` 中为 `TextDialog.h` 和 `Text.h` 添加 `#include` 指令。

## 绘制 CText 对象

在设备上下文中绘制文本与绘制几何图形不同。CText 对象的 `Draw()` 函数实现如下：

```
void CText::Draw(CDC* pDC, std::shared_ptr<CElement> pElement)
{
  // Set the text color and output the text
  pDC->SetTextColor(this == pElement.get() ? SELECT_COLOR : m_Color);
  pDC->SetBkMode(TRANSPARENT); // Transparent background for text
  pDC->ExtTextOut(m_StartPoint.x, m_StartPoint.y, 0,
                  nullptr, m_String, nullptr);
}
```

显示文本不需要画笔。CDC 类中有几个输出文本的函数可供选择，在我们的例子中，最简单易用的是 `ExtTextOut()`。使用此函数，您可以指定要显示文本的矩形，以及影响字符间距和文本在矩形中显示方式的其他选项。以下是该函数两个版本之一按顺序的参数：

| 参数 | 说明 |
| :--- | :--- |
| int x | 字符串中第一个字符的逻辑 x 坐标。 |
| int y | 字符串中第一个字符的逻辑 y 坐标。 |
| UINT options | 以下标志之一、都不选或同时选用：ETO_CLIPPED：字符串裁剪到 pRect。ETO_OPAQUE：当前背景色填充 pRect。 |
| LPCRECT pRect | 确定文本显示矩形尺寸的矩形（其位置由 x 和 y 指定）。可以是 nullptr。 |
| const CString& str | 要显示的字符串。 |
| LPINT widths | 指向整数数组的指针，指定字符串中字符之间的距离。nullptr 将选择默认间距。 |

我们忽略了所有这些选项，只提供了要显示文本的坐标以及包含文本的 CString 对象。

在调用 ExtTextOut() 之前，您使用 CDC 对象的 SetTextColor() 成员函数指定文本颜色。您还调用 SetBkMode() 以确保字符串的背景是透明的。OPAQUE 参数值会使背景不透明。

## 移动 CText 对象

CText 对象的 Move() 函数很简单：

```
void CText::Move(const CSize& size)
{
    m_EnclosingRect += size;    // Move the rectangle
    m_StartPoint += size;       // Move the reference point
}
```

您只需按 size 参数指定的距离更改外接矩形，并以相同的量调整 m_StartPoint 成员即可。

由于 CDC 对象的 ExtTextOut() 函数不使用画笔，因此不受设备上下文绘制模式设置的影响。这意味着，您用于移动几何元素的光栅操作（ROP）方法应用于文本时会留下拖影。您使用 SetROP2() 函数指定画笔与背景的逻辑组合方式。通过将 R2_NOTXORPEN 作为绘制模式调用，您可以通过重绘使先前绘制的元素消失。字体不是使用画笔绘制的，因此该方法对文本元素无法正常工作。

要解决移动文本元素时出现的拖影问题，可以在 CSketcherView 的 MoveElement() 函数中将其视为特殊情况。为文本元素提供替代移动机制要求您能够发现 m_pSelected 指针何时包含 CText 对象的地址。第 2 章中介绍过的 typeid 运算符可以帮助您实现这一点。

通过将表达式 typeid(*m_pSelected.get()) 与 typeid(CText) 进行比较，您可以确定 m_pSelected 是否指向 CText 对象。以下是如何更新 MoveElement() 以消除移动文本时的拖影：

```
void CSketcherView::MoveElement(CClientDC& aDC, const CPoint& point)
{
    CSize distance(point - m_CursorPos);    // Get move distance
    m_CursorPos = point;                    // Set current point as last for next time
    // If there is an element selected, move it
    if(m_pSelected)
    {
        CSketcherDoc* pDoc(GetDocument());  // Get the document pointer
        pDoc->UpdateAllViews(this, 0, m_pSelected.get());
        if (typeid(*m_pSelected.get()) == typeid(CText))
        {
            // The element is text so use this method...
            CRect oldRect(m_pSelected->GetEnclosingRect()); // Get old bound rect
            aDC.LPtoDP(oldRect);       // Convert to client coords
            m_pSelected->Move(distance);  // Move the element
            InvalidateRect(oldRect);

            UpdateWindow();            // Redraw immediately
            m_pSelected->Draw(aDC,m_pSelected);  // Draw highlighted
        }
        else
        {  // ...it is not text so use the ROP method
            aDC.SetROP2(R2_NOTXORPEN);
            m_pSelected->Draw(aDC, m_pSelected);  // Draw the element to erase it
            m_pSelected->Move(distance);          // Now move the element
            m_pSelected->Draw(aDC, m_pSelected);  // Draw the moved element
            pDoc->UpdateAllViews(this, 0 , m_pSelected.get());
        }
    }
}
```

您使用 typeid 运算符检查 m_pSelected 是否指向 CText 元素。如果 m_pSelected 不指向 CText 元素，代码将像以前一样继续执行。当 m_pSelected 指向 CText 元素时，您会获取当前视图中元素移动到新位置之前的位置的边界矩形。您将矩形转换为客户端坐标，因为这是 InvalidateRect() 作为参数所期望的。之后，您调用 InvalidateRect() 和 UpdateWindow() 以从旧位置擦除元素。最后，您为文本元素调用 Draw() 以在新位置绘制元素。其他视图由文档对象的 UpdateAllViews() 调用处理，与以前一样。现在，您应该能够使用多个缩放和滚动视图生成带注释的草图，如图 16-16 所示。

![](img/a15a882028969bf2beb78a417e3d0eec_828_0.png)

图 16-16

您可以看到，文本不会随图形一起缩放。您可以通过根据缩放比例调整设备上下文中的字体大小来缩放文本。这将涉及根据缩放比例创建适当磅值的字体，并在每次绘制或重绘 `CText` 元素时执行此操作。但是，最好还是让文本元素保持其创建时的字体大小。

## 摘要

在本章中，您了解了使用各种控件的多个不同对话框。虽然您尚未创建同时涉及多个不同控件的对话框，但处理它们的机制与您所见的相同，因为每个控件都可以独立于其他控件运行。对话框是管理应用程序中用户输入的基本工具。它们提供了一种管理多个相关数据项输入的方式。您可以轻松确保应用程序仅接收有效数据。明智地选择对话框中的控件可以强制用户从特定选项集中进行选择。您还可以在对话框中输入数据后检查数据，并在数据无效时提示用户。

## 练习

- 1. 在 Sketcher 中使用单选按钮实现缩放对话框。
- 2. 在 Sketcher 中使用列表框实现笔宽对话框。
- 3. 在 Sketcher 中将笔宽对话框实现为组合框，并将 Type 属性设置为下拉列表类型。（下拉列表类型允许用户从下拉列表中选择，但不能在列表中输入备选条目。）

