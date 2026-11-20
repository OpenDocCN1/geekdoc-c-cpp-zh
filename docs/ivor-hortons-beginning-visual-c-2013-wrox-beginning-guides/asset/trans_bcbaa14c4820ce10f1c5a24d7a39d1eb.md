

![](img/a15a882028969bf2beb78a417e3d0eec_760_0.png)

当你单击滚动条上的上箭头或下箭头时，会滚动一行的距离；当你单击滚动条本身时，会发生页面滚动。你在这里有机会更改映射模式。MM_LOENGLISH 对 Sketcher 应用程序来说是个不错的选择，但我们将先使用 MM_TEXT 映射模式让滚动正常工作，因为仍有一些困难有待发现。

要添加调用 SetScrollSizes() 的代码，需要在视图中重写 OnInitialUpdate() 函数的默认版本。访问方式与重写 OnUpdate() 函数相同——通过 CSketcherView 的属性窗口。添加重写后，在注释指示的位置向函数中添加代码：

```
void CSketcherView::OnInitialUpdate()
{
   CScrollView::OnInitialUpdate();

   CSize DocSize (20000,20000);        // The document size
   // Set mapping and document size
   SetScrollSizes (MM_TEXT, DocSize, CSize (500,500), CSize (20,20));
}
```

这保持了 MM_TEXT 映射模式，并定义了可绘制的总范围为每个方向 20,000 像素。它还指定了页面滚动增量为每个方向 500 像素，行滚动增量为 20 像素，因为开发人员太懒了。

这样勉强能让滚动正常工作。使用这些添加内容构建并运行 Sketcher。你将能够绘制几个元素，然后滚动视图。但是，尽管窗口可以正常滚动，如果你尝试在视图滚动后绘制更多元素，事情就不会按预期工作。元素出现在与你绘制的位置不同的地方，并且显示不正确。这是怎么回事？

## 逻辑坐标和客户区坐标

问题在于你使用的坐标系——这里的复数是故意的。到目前为止，你在所有示例中都使用了两个坐标系统，尽管你可能没有注意到，因为它们是重合的。当你为 CDC 对象调用 LineTo() 之类的函数时，它假设你传递给它的参数是逻辑坐标。设备上下文有自己的逻辑坐标系统。映射模式是设备上下文的一个属性，它决定绘制时坐标的度量单位。

你随鼠标消息接收到的坐标数据与设备上下文或 CDC 对象无关——而且在设备上下文之外，逻辑坐标不适用。传递给 OnLButtonDown() 和 OnMouseMove() 处理程序的点的坐标始终以设备单位（即像素）表示，并相对于客户区的左上角进行测量。这些被称为客户区坐标。同样，当你调用 InvalidateRect() 时，矩形被假定为以客户区坐标定义。

在 MM_TEXT 模式下，客户区坐标和设备上下文中的逻辑坐标都以像素为单位，因此它们是相同的——只要你不滚动窗口。在所有先前的示例中，都没有滚动，因此一切都没有问题。使用最新版本的 Sketcher 时，一切正常，直到你滚动视图，此时逻辑坐标原点（0,0 点）会被滚动机制移动，因此它不再与客户区坐标原点位于同一位置。逻辑坐标和客户区坐标的单位相同，但坐标系统的原点不同。这种情况在图 15-2 中有所说明。

![](img/a15a882028969bf2beb78a417e3d0eec_761_0.png)

图 15-2 的左侧显示了你在客户区中绘制的位置，以及定义线条的鼠标光标位置。这些点以客户区坐标记录。右侧显示了线条实际绘制的位置。绘制使用逻辑坐标，但你一直将客户区坐标值作为绘图函数的参数。当视图滚动时，线条会出现偏移，因为逻辑原点已被重新定位。

这意味着你在 Sketcher 中使用了错误的值来定义元素。当你使客户区的某些区域失效以重新绘制它们时，传递给函数的边界矩形也是错误的——因此程序出现了奇怪的行为。使用其他映射模式时，情况会更糟。不仅两个坐标系统中的度量单位不同，而且 y 轴可能方向相反！

## 处理客户区坐标

让我们考虑一下修复问题需要做什么。你需要解决两件事：

- 在使用鼠标消息获取的客户区坐标创建元素之前，必须将其转换为逻辑坐标。
- 如果要在调用 InvalidateRect() 时使用在逻辑坐标中创建的边界矩形，必须将其转换回客户区坐标。

这相当于确保你始终将逻辑坐标与设备上下文函数一起使用，并始终将客户区坐标用于有关窗口的其他通信。在客户区坐标和逻辑坐标之间进行转换的函数是设备上下文对象的成员，因此每当你想要在逻辑坐标和客户区坐标之间进行转换时，都需要获取一个设备上下文。坐标转换函数在 CDC 类中定义，并被 CClientDC 继承，因此你可以使用此类型的对象来完成工作。

包含此更改的 OnLButtonDown() 处理程序的修订版本如下：

```
// Handler for left mouse button down message
void CSketcherView::OnLButtonDown(UINT nFlags, CPoint point)
{

CClientDC aDC (this); // Create a device context
OnPrepareDC(&aDC); // Get origin adjusted
aDC.DPtoLP(&point); // Convert point to logical coordinates
m_FirstPoint = point; // Record the cursor position
SetCapture(); // Capture subsequent mouse messages
}
```

你通过创建 CClientDC 对象并将指针 this 传递给构造函数，为当前视图获取一个设备上下文。由于你使用的是 CScrollView，必须调用继承的 OnPrepareDC() 成员函数，以设置设备上下文中逻辑坐标系统的原点，使其与滚动位置相对应。通过此调用设置原点后，你调用 DPtoLP() 函数，该函数将设备点转换为逻辑点。这将传递给 OnLButtonDown() 且以客户区坐标表示的点值转换为逻辑坐标。然后你将逻辑坐标中的点存储在 m_FirstPoint 中，以便在 onMouseMove() 处理程序中创建元素。

OnMouseMove() 处理程序的新代码如下：

```
void CSketcherView::OnMouseMove(UINT nFlags, CPoint point)
{
    CClientDC dC(this);    // Device context for the current view
    OnPrepareDC(&dC);      // Get origin adjusted
    dC.DPtoLP(&point);     // Convert point to logical coordinates

    // Verify the left button is down and mouse messages captured
    if((nFlags&MK_LBUTTON) && (this==GetCapture()))
    {
        m_SecondPoint = point;    // Save the current cursor position
    }
    // Rest of the function as before...
}
```

转换点的代码与前一个处理程序基本相同，目前你只需要这些。最后一个必须更改的函数容易被忽略：视图类中的 OnUpdate() 函数。需要按如下方式修改：

```
void CSketcherView::OnUpdate(CView* pSender, LPARAM lHint, CObject* pHint)
{
    // Invalidate the area corresponding to the element pointed to
    // if there is one, otherwise invalidate the whole client area
    if(pHint)
    {
        CClientDC dC(this);    // Create a device context
        OnPrepareDC(&dC);      // Get origin adjusted

        // Get the enclosing rectangle and convert to client coordinates
        CRect arect((dynamic_cast<CElement*>(pHint))->GetEnclosingRect());
        dC.LPtoDP(&arect);
        InvalidateRect(&arect);    // Get the area redrawn
    }
    else
    {
        InvalidateRect(NULL);    // Invalidate the client area
    }
}
```

该函数现在创建一个 CClientDC 对象，并使用 LPtoDP() 成员的重载版本将元素的边界矩形转换为客户区坐标。

在 OnLButtonUp() 中使元素的边界矩形失效时，也必须做同样的事情：

```
void CSketcherView::OnLButtonUp(UINT nFlags, CPoint point)
{
    if(this == GetCapture())
        ReleaseCapture();    // Stop capturing mouse messages

    // Make sure there is an element
```

