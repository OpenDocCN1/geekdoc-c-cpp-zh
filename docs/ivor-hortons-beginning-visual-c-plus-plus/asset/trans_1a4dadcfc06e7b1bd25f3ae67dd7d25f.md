

| DRAWING MODE | EFFECT |
|---|---|
| R2_BLACK | 所有绘图均为黑色。 |
| R2_WHITE | 所有绘图均为白色。 |
| R2_NOP | 绘图操作不执行任何操作。 |
| R2_NOT | 绘图采用屏幕颜色的反色。这样可确保输出始终可见，因为它防止您的绘图与背景颜色相同。 |
| R2_COPYPEN | 绘图采用笔颜色。如果您未设置模式，这是默认绘图模式。 |
| R2_NOTCOPYPEN | 绘图采用笔颜色的反色。 |
| R2_MERGEPENNOT | 绘图采用将笔颜色与背景颜色的反色进行 OR 运算所产生的颜色。 |
| R2_MASKPENNOT | 绘图采用将笔颜色与背景颜色的反色进行 AND 运算所产生的颜色。 |
| R2_MERGENOTPEN | 绘图采用将背景颜色与笔颜色的反色进行 OR 运算所产生的颜色。 |
| R2_MASKNOTPEN | 绘图采用将背景颜色与笔颜色的反色进行 AND 运算所产生的颜色。 |
| R2_MERGEPEN | 绘图采用将背景颜色与笔颜色进行 OR 运算所产生的颜色。 |
| R2_NOTMERGEPEN | 绘图采用 R2_MERGEPEN 颜色的反色。 |
| R2_MASKPEN | 绘图采用将背景颜色与笔颜色进行 AND 运算所产生的颜色。 |
| R2_NOTMASKPEN | 绘图采用 R2_MASKPEN 颜色的反色。 |
| R2_XORPEN | 绘图采用将笔颜色与背景颜色进行异或运算所产生的颜色。 |
| R2_NOTXORPEN | 绘图采用 R2_XORPEN 颜色的反色。 |

这些符号均已预定义，并对应特定的绘图模式。这里有很多选项，但对我们能起到神奇作用的是最后一个，即 R2_NOTXORPEN。

当您将模式设置为 R2_NOTXORPEN 时，第一次在默认白色背景上绘制特定形状时，它将以您指定的笔颜色正常绘制。如果您再次绘制相同的形状并覆盖第一个，则该形状会消失，因为形状绘制的颜色对应于将笔颜色与其自身进行异或运算所产生的颜色。由此产生的绘图颜色是白色。您可以通过示例更清楚地看到这一点。白色由红、绿、蓝“最大”量的等比例组成。为简单起见，我将其表示为 1,1,1 —— 这三个值表示颜色的 RGB 分量。在同一方案中，红色定义为 1,0,0。它们的组合方式如下：

| | R | G | B |
|---|---|---|---|
| 背景 — 白色 | 1 | 1 | 1 |
| 笔 — 红色 | 1 | 0 | 0 |
| XOR 运算后 | 0 | 1 | 1 |
| 非 XOR（产生红色） | 1 | 0 | 0 |

因此，如上一行所示，第一次在白色背景上绘制红色线条时，它会显示为红色。如果您现在再次绘制相同的线条并覆盖现有线条，则您正在覆盖的背景像素为红色。由此产生的绘图颜色计算如下：

| | R | G | B |
|---|---|---|---|
| 背景（红色） | 1 | 0 | 0 |
| 笔（红色） | 1 | 0 | 0 |
| XOR 运算后 | 0 | 0 | 0 |
| 非 XOR（产生白色） | 1 | 1 | 1 |

如上一行所示，线条显示为白色，由于其余背景也是白色，因此线条消失。

在此处，您需要注意使用正确的背景颜色。您应该能看出，在红色背景上使用白色笔绘制效果不会太好，因为第一次绘制时，它是红色的，因此不可见。第二次，它会显示为白色。如果在黑色背景上绘制，事物会像在白色背景上一样出现和消失，但它们不会以您选择的笔颜色绘制。

## 编写 OnMouseMove() 处理程序

您可以先添加在鼠标移动消息后创建元素的代码。因为您将在处理程序函数内绘制元素，所以需要创建一个可供绘制的设备上下文。为此最方便的类是 `CClientDC`，它派生自 `CDC`。如前所述，使用此类而非 `CDC` 的优势在于，它会自动为您创建设备上下文，并在完成时将其销毁。它创建的设备上下文对应于窗口的客户区，这正是您想要的。

绘制元素的逻辑有些复杂。只要形状不是曲线，您就可以使用 R2_NOTXORPEN 模式绘制形状。在创建曲线时，您不希望每次鼠标移动时都绘制一条新曲线。您只希望通过新线段来扩展曲线。这意味着您必须在 OnMouseMove() 处理程序中将绘制曲线的情况视为异常。您还希望在旧元素存在时将其删除，但仅在它不是曲线时才删除。该功能的实现方式如下：

```
void CSketcherView::OnMouseMove(UINT nFlags, CPoint point)
{
    // Define a Device Context object for the view
    CClientDC dc(this); // DC is for this view
    if(nFlags & MK_LBUTTON)
    {
        m_SecondPoint = point; // Save the current cursor position
        if(m_pTempElement)
        {
            if(CURVE == GetDocument()->GetElementType()) // Is it a curve?
            {
                // We are drawing a curve so add a segment to the existing curve
                static_cast<CCurve*>(m_pTempElement)->AddSegment(m_SecondPoint);
                m_pTempElement->Draw(&dc); // Now draw it
                return; // We are done
            }
        }
        // If we get to here it's not a curve so
        // redraw the old element so it disappears from the view
        dc.SetROP2(R2_NOTXORPEN); // Set the drawing mode
        m_pTempElement->Draw(&dc); // Redraw the old element
        delete m_pTempElement; // Delete the old element
        m_pTempElement = nullptr; // Reset the pointer
    }
    // Create a temporary element of the type and color that
    // is recorded in the document object, and draw it
    m_pTempElement = CreateElement(); // Create a new element
    m_pTempElement->Draw(&dc); // Draw the element
}
```

第一行新代码创建一个局部 CClientDC 对象。您传递给构造函数的 this 指针标识当前视图对象，因此 CClientDC 对象拥有与当前视图客户区对应的设备上下文。除了我提到的特性外，此对象还拥有您需要的所有绘图函数，因为它们是从 CDC 类继承的。

如果指针 m_pTempElement 不是 nullptr，则存在先前的临时元素。如果它不是曲线，则需要重新绘制它所指向的元素，以将其从视图的客户区中移除，因此您首先检查用户是否正在绘制曲线。您为文档对象调用 GetElementType() 函数以获取当前元素类型（您稍后会将此函数添加到 CSketcherDoc 类中）。如果当前元素类型是 CURVE，则将 m_pTempElement 强制转换为 CCurve 类型，以便您可以为该对象调用 AddSegment() 函数来向曲线添加下一个线段。然后绘制曲线并返回。

当当前元素不是曲线时，您在调用 DC 对象的 SetROP2() 函数将模式设置为 R2_NOTXORPEN 后重新绘制旧元素。这会擦除旧的临时元素。

然后删除元素对象并将 `m_pTempElement` 重置为 null。随后创建并绘制新元素。这种组合会自动对正在创建的形状进行橡皮筋效果，使其看起来附着在光标位置上，随着光标移动。在创建元素的最终版本后，您绝不能忘记在 `WM_LBUTTONUP` 消息处理程序中将指针 `m_pTempElement` 重置回 `nullptr`。

如果没有临时元素，这是第一次通过 `OnMouseMove()` 处理程序，您需要创建一个临时元素。要创建新元素，您需要调用视图成员函数 `CreateElement()`。（您将在完成此处理程序后立即定义 `CreateElement()` 函数。）该函数将使用当前视图对象中存储的两个点，以及文档对象中存储的颜色和类型规范来创建元素，并返回元素的地址。您将返回的新元素指针存储在 `m_pTempElement` 中。

使用新元素的指针，您调用其 `Draw()` 成员函数使对象自行绘制。`CClientDC` 对象的地址作为参数传递。因为您在 `CElement` 基类中将 `Draw()` 函数定义为虚函数，所以会自动选择 `m_pTempElement` 指向的任何类型元素的函数。新元素以 `R2_NOTXORPEN` 模式正常绘制，因为您是在白色背景上第一次绘制它。

## 创建元素

您应将 `CreateElement()` 函数作为 `protected` 成员添加到 `CSketchView` 类的 Operations 部分：

```
class CSketchView: public CView
{
    // Rest of the class definition as before...

    // Operations
    public:

    protected:
        CElement* CreateElement(void) const; // Create a new element on the heap

    // Rest of the class definition as before...

};
```

为此，您可以直接通过添加加粗的行来修改类定义，也可以在类视图中右键单击类名 `CSketchView`，从上下文菜单中选择 Add ➤ Add Function，并通过显示的对话框添加该函数。该函数是 protected 的，因为它仅从视图类内部调用。

如果您手动将声明添加到类定义中，则需要将该函数的完整定义添加到 .cpp 文件中。定义如下：

```
// Create an element of the current type
CElement* CSketchView::CreateElement(void) const
{
    // Get a pointer to the document for this view
    CSketchDoc* pDoc = GetDocument();
```

