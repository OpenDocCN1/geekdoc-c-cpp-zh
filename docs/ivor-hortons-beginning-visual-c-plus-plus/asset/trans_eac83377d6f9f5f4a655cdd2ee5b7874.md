

为下拉菜单在显示时做准备，以便你可以按需设置。在 Opening 事件处理程序中，你希望在添加回想要的特定菜单项之前先移除任何现有菜单项。ContextMenuStrip 对象封装了一个上下文菜单，其下拉菜单项存储在类型为 ToolStripItemCollection 的 Items 属性中。要从下拉菜单中移除现有项，只需为 Items 属性调用 Clear()。要向上下文菜单添加菜单项，请为 Items 属性调用 Add() 函数，并将菜单项作为参数传递。

上下文菜单条 Opening 处理程序的实现如下：

```
private: System::Void contextMenuStrip1_Opening(System::Object^ sender,
    System::ComponentModel::CancelEventArgs^ e)
{
    contextMenuStrip1->Items->Clear(); // Remove existing items
    if(highlightedElement)
    {
        contextMenuStrip1->Items->Add(moveContextMenuItem);
        contextMenuStrip1->Items->Add(deleteContextMenuItem);
        contextMenuStrip1->Items->Add(sendToBackContextMenuItem);
    }
    else
    {
        contextMenuStrip1->Items->Add(lineContextMenuItem);
        contextMenuStrip1->Items->Add(rectangleContextMenuItem);
        contextMenuStrip1->Items->Add(circleContextMenuItem);
        contextMenuStrip1->Items->Add(curveContextMenuItem);
        contextMenuStrip1->Items->Add(contextSeparator);
        contextMenuStrip1->Items->Add(blackContextMenuItem);
        contextMenuStrip1->Items->Add(redContextMenuItem);
        contextMenuStrip1->Items->Add(greenContextMenuItem);
        contextMenuStrip1->Items->Add(blueContextMenuItem);
    }
    // Set checks for the menu items
    lineContextMenuItem->Checked = elementType == ElementType::LINE;
    rectangleContextMenuItem->Checked = elementType == ElementType::RECTANGLE;
    circleContextMenuItem->Checked = elementType == ElementType::CIRCLE;
    curveContextMenuItem->Checked = elementType == ElementType::CURVE;
    lineContextMenuItem->Checked = color == Color::Black;
    blackContextMenuItem->Checked = color == Color::Black;
    redContextMenuItem->Checked = color == Color::Red;
    greenContextMenuItem->Checked = color == Color::Green;
    blueContextMenuItem->Checked = color == Color::Blue;
}
```

清除上下文菜单后，你会根据 highlightedElement 是否为 null 向其中添加一组项。你设置元素和颜色菜单项的选中状态，与主菜单的做法相同，即为每个菜单项设置 Checked 属性。

上下文菜单中的所有元素和颜色菜单项现在都应该可以正常工作，请试一下。剩下的就是实现特定于元素的操作了。我们先从最简单的一个开始。

## 实现元素删除操作

Sketch 类中重载的 -= 运算符已经为你提供了一种删除元素的方法。你可以在删除菜单项的 Click 事件处理程序实现中使用 operator-=() 函数：

```
private: System::Void deleteContextMenuItem_Click(System::Object^ sender,
    System::EventArgs^ e)
{
    if(highlightedElement)
    {
        sketch -= highlightedElement;        // Delete the highlighted element
        Invalidate(highlightedElement->bound);
        highlightedElement = nullptr;
        Update();
    }
}
```

除了从草图中删除元素外，该事件处理程序还会使其占据的区域失效，以便从显示中将其移除，并将 highlightedElement 重新设置为 nullptr。

## 实现“发送到后面”操作

“发送到后面”操作的工作方式与 MFC 版本的 Sketcher 中大致相同。你从 Sketch 对象的列表中移除高亮元素，并将其添加到列表末尾。以下是处理程序函数的实现：

```
private: System::Void sendToBackContextMenuItem_Click(System::Object^ sender,
    System::EventArgs^ e)
{
    if(highlightedElement)
    {
        sketch -= highlightedElement;        // Delete the highlighted
        sketch->push_front(highlightedElement); // element
        highlightedElement->highlighted = false; // Then add it back to the
        Invalidate(highlightedElement->bound); // beginning
        highlightedElement = nullptr;
        Update();
    }
}
```

你使用 operator-=() 函数删除高亮元素，然后使用 push_front() 函数将其添加回列表开头（该函数你将稍后在 Sketch 类中定义）。在为窗体调用 Invalidate() 以重绘先前高亮元素所占区域之前，你会将元素的 highlighted 成员重置为 false，并将 highlightedElement 设置为 nullptr。

你可以按照以下方式在 Sketch 类定义中将 push_front() 实现为公共函数：

```
void push_front(Element^ element)
{
    elements->push_front(element);
}
```

## 实现元素移动操作

你将通过按住左键拖动元素来移动它。这意味着移动操作需要由鼠标事件处理程序执行一组不同于正常操作的函数，因此移动操作必须是模态的，如同 MFC 版本的 Sketcher 中一样。你可以使用 enum class 来标识可能的模式，该枚举类可以添加到 Form1.h 中的 ElementType 枚举之后：

```
enum class Mode { Normal, Move };
```

这定义了两种模式，但如果你想实现其他模态操作，可以添加更多。现在你可以向 Form1 类添加一个名为 mode 的 Mode 类型私有成员。在 Form1 构造函数中将新变量初始化为 Mode::Normal。

移动菜单项的 Click 事件处理程序只需将 mode 设置为 Mode::Move：

```
private: System::Void moveContextMenuItem_Click(System::Object^ sender,
    System::EventArgs^ e)
{
    mode = Mode::Move;
}
```

窗体的鼠标事件处理程序必须负责移动元素。修改 MouseDown 处理程序的代码，使其仅在 mode 为 Mode::Normal 时才将 drawing 设置为 true：

```
private: System::Void Form1_MouseDown(System::Object^ sender,
    System::Windows::Forms::MouseEventArgs^ e)
{
    if(e->Button == System::Windows::Forms::MouseButtons::Left)
    {
        if(mode == Mode::Normal)
        {
            drawing = true;
        }
        firstPoint = e->Location;
    }
}
```

这仅在 mode 值为 Mode::Normal 时才将 drawing 设置为 true。如果 mode 具有不同的值，则仅存储该点以供 MouseMove 事件处理程序使用。当 drawing 为 false 时，MouseMove 事件处理程序不会创建元素，因此此功能在除 Mode::Normal 以外的所有模式下都被关闭。当移动操作完成时，MouseUp 事件处理程序会将 mode 恢复为 Mode::Normal。

## 移动元素

由于你现在按给定位置绘制所有元素，因此可以通过更改继承的 position 成员来反映新位置，并以类似方式调整边界矩形的位置来移动元素。你可以向 Element 基类添加一个公共 Move() 函数来处理此事：

```
void Move(int dx, int dy)
{
    position.Offset(dx, dy);
    boundRect.X += dx;
    boundRect.Y += dy;
}
```

为 Point 对象 position 调用 Offset() 函数会将 dx 和 dy 添加到对象中存储的坐标。要调整 boundRect 的位置，只需将 dx 添加到 Rectangle 对象的 X 字段，将 dy 添加到其 Y 字段。

MouseMove 事件处理程序将加快移动过程：

```
private: System::Void Form1_MouseMove(System::Object^ sender,
    System::Windows::Forms::MouseEventArgs^ e)
{
    if(drawing)
    {
        if(tempElement)
            Invalidate(tempElement->bound); // The old element region
        switch(elementType)
        {
        // Code to create a temporary element as before...
        }
        Invalidate(tempElement->bound); // The new element region
        Update();
    }
    else if(mode == Mode::Normal)
    {
        // Code to highlight the element under the cursor as before
    }
    else if(mode == Mode::Move && e->Button == System::Windows::Forms::MouseButtons::Left)
    {
        // Move the highlighted element
        Invalidate(highlightedElement->bound); // Region before move
        highlightedElement->Move(e->X - firstPoint.X, e->Y - firstPoint.Y);
        firstPoint = e->Location;
        Invalidate(highlightedElement->bound); // Region after move
        Update();
    }
}
```

此事件处理程序现在提供三种不同的功能：当 drawing 为 true 时创建元素；当 drawing 为 false 且 mode 为 Mode::Normal 时执行元素高亮；以及移动

