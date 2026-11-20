

不要忘记在 Form1.h 头文件开头添加针对 Sketch.h 头文件的 #include 指令。既然你已经定义了 Sketch 类，现在可以修改 Form1 类中的 MouseUp 事件处理程序，以向草图添加元素：

```
private: System::Void Form1_MouseUp(System::Object^ sender,
    System::Windows::Forms::MouseEventArgs^ e)
{
    if(drawing)
    {
        return;
    }
    if(tempElement)
    {
        sketch += tempElement;
        tempElement = nullptr;
        Invalidate();
    }
    drawing = false;
}
```

当 tempElement 不是 nullptr 时，该函数会为草图对象使用 operator+=() 函数。在将 tempElement 重置为 nullptr 后，你会调用 Invalidate() 函数来重绘窗体。创建草图的最后一步是实现 Paint 事件处理程序来绘制草图。

## 在 Paint 事件处理程序中绘制草图

令人惊讶的是，你只需额外添加一行代码就能绘制整个草图：

```
private: System::Void Form1_Paint(System::Object^ sender,
    System::Windows::Forms::PaintEventArgs^ e)
{
    Graphics^ g = e->Graphics;
    sketch->Draw(g);
    if(tempElement != nullptr)
        tempElement->Draw(g);
}
```

你将 Graphics 对象 g 传递给草图对象的 Draw() 函数来绘制草图。这样会导致 g 被传递给草图中每个元素的 Draw() 函数，以便每个元素能够自行绘制。最后，如果 tempElement 不是 nullptr，你也会为其调用 Draw() 函数。Paint() 事件处理程序完成后，你应该就拥有一个可用的 CLR Sketcher 版本了。

本章稍后，你将添加弹出上下文菜单的功能，以便像 MFC 版本的 Sketcher 一样移动元素，但首先，你需要让元素高亮显示机制正常工作。

## 实现元素高亮显示

当鼠标光标位于元素的边界矩形内时，你希望高亮显示该元素，这与 MFC 版本的 Sketcher 类似。你将以略有不同的方式在 CLR Sketcher 中实现此机制。

Form1 中的 MouseMove 事件处理程序是高亮显示元素的关键，因为它跟踪光标的移动，但高亮显示应仅在未进行绘制操作时发生。在修改 MouseMove 处理程序之前，你首先需要做的一件事是实现一种方式，使元素在光标下方时能以高亮颜色自行绘制。将 highlighted 添加为 Element 类的 bool 类型公共属性，用于记录元素是否被高亮显示。

```
public:
    property bool highlighted;
```

你还可以向 Element 类添加一个受保护成员，用于指定元素的高亮颜色：

```
Color highlightColor;
```

向 Element 类添加一个公共构造函数以初始化新成员：

```
Element() : highlightColor(Color::Magenta) { highlighted = false; }
```

你不能在初始化列表中初始化属性，因此必须将其放在构造函数体中。正如你将看到的，你需要外部访问元素的边界矩形，因此可以向 Element 类添加一个公共属性来提供此功能：

```
property System::Drawing::Rectangle bound {
    System::Drawing::Rectangle get() { return boundRect; }
}
```

这使得 boundRect 可访问而不会危及其完整性，因为 bound 属性没有 set() 函数。

现在，你可以修改从 Element 派生的每个类中 Draw() 函数的实现。以下是 Line 类中该函数的形式：

```
virtual void Draw(Graphics^ g) override
{
    pen->Color = highlighted ? highlightColor : color;
    g->TranslateTransform(safe_cast<float>(position.X),
        safe_cast<float>(position.Y));
    g->DrawLine(pen, 0, 0, end.X, end.Y);
    g->ResetTransform();
}
```

这条额外的语句会在 highlighted 为 true 时将 pen 的 Color 属性设置为 highlightColor，否则设置为 color。你可以将相同的语句添加到其他元素类的 Draw() 函数中。

## 查找要高亮显示的元素

要高亮显示元素，你必须发现任何给定时间光标下方是哪个元素（如果有的话）。如果元素能告诉你给定点是否位于边界矩形内，那将很有帮助。此过程对所有类型的元素都相同，因此你可以向 Element 基类添加一个公共函数来实现此功能：

```
bool Hit(Point p)
{
    return boundRect.Contains(p);
}
```

System::Drawing::Rectangle 结构的 Contains() 成员，如果 Point 参数位于矩形内则返回 true，否则返回 false。此函数还有另外两个版本：一个接受两个 int 类型的参数来指定点的 x 和 y 坐标，另一个接受 System::Drawing::Rectangle 类型的参数，如果调用该函数的矩形包含作为参数传递的矩形，则返回 true。

现在你可以向 Sketch 类添加一个公共函数，以确定草图中是否有任何元素位于光标下方：

```
Element^ HitElement(Point p)
{
    for (auto riter = elements->rbegin(); riter != elements->rend(); ++riter)
    {
        if ((*riter)->Hit(p))
            return *riter;
    }
    return nullptr;
}
```

该函数按逆序遍历草图中的元素，从容器中最后添加的元素开始，并返回 Hit() 函数返回 true 的第一个元素的引用。如果 Hit() 函数对草图中的任何元素都不返回 true，则 HitElement() 函数返回 nullptr。这提供了一种简单的方法来检测光标下方是否有元素。

## 高亮显示元素

向 Form1 类添加一个类型为 Element^ 的私有成员 highlightedElement，用于记录当前高亮显示的元素，并在 Form1 构造函数中将其初始化为 nullptr。由于 Form1 类中有大量代码，最好通过右键单击类名，从弹出菜单中选择“添加”+“添加变量...”来完成此操作。现在，你可以向 MouseMove 处理程序添加代码以实现高亮显示功能：

```
private: System::Void Form1_MouseMove(System::Object^ sender,
    System::Windows::Forms::MouseEventArgs^ e)
{
    if(drawing)
    {
        if(tempElement)
            Invalidate(tempElement->bound); // Invalidate old element area
        switch(elementType)
        {
            case ElementType::LINE:
                tempElement = gcnew Line(color, firstPoint, e->Location);
                break;
            case ElementType::RECTANGLE:
                tempElement = gcnew Rectangle(color, firstPoint, e->Location);
                break;
            case ElementType::CIRCLE:
                tempElement = gcnew Circle(color, firstPoint, e->Location);
                break;
            case ElementType::CURVE:
                if(tempElement)
                    safe_cast<Curve^>(tempElement)->Add(e->Location);
                else
                    tempElement = gcnew Curve(color, firstPoint, e->Location);
                break;
        }
        Invalidate(tempElement->bound); // Invalidate new element area
        Update(); // Repaint
    }
    else
    {
        // Find the element under the cursor - if any
        Element^ element(sketch->HitElement(e->Location));
        if(highlightedElement == element) // If the old is same as the new
            return; // there's nothing to do

        // Reset any existing highlighted element
        if(highlightedElement)
        {
            Invalidate(highlightedElement->bound); // Invalidate element area
            highlightedElement->highlighted = false;
            highlightedElement = nullptr;
        }

        // Find and set new highlighted element, if any
        highlightedElement = element;
        if(highlightedElement)
        {
            highlightedElement->highlighted = true;
            Invalidate(highlightedElement->bound); // Invalidate element area
            Update(); // Send a paint message
        }
    }
}
```

当 drawing 为 true 时，对原始代码进行了修改以提高性能。旧代码会重绘整个草图来高亮显示元素，但实际上只需要重绘未高亮元素和新高亮元素所占据的区域。`System::Windows::Forms::Form` 类的 `Invalidate()` 成员有一个重载版本，接受 `System::Drawing::Rectangle` 类型的参数，以将参数指定的矩形添加到窗体当前的无效区域中。因此，你可以反复调用 `Invalidate()` 来累积一组要重绘的矩形组合。

使用矩形参数调用 `Invalidate()` 不会重绘窗体，但你可以通过为窗体调用 `Update()` 函数来重绘无效区域。你必须传递 *包围* 矩形

