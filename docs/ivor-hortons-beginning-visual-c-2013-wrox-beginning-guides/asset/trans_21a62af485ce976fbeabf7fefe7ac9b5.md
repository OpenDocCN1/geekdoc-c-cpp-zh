

相邻列中的 OnPrepareDC。您现在可以直接在 Editor 窗格中键入代码。OnPrepareDC() 的实现如下：

```
void CSketchView::OnPrepareDC(CDC* pDC, CPrintInfo* pInfo)
{
    CScrollView::OnPrepareDC(pDC, pInfo);
    CSketcherDoc* pDoc = GetDocument();
    pDC->SetMapMode(MM_ANISOTROPIC); // Set the map mode
    CSize DocSize (pDoc->GetDocSize()); // Get the document size
    pDC->SetWindowExt(DocSize); // Now set the window extent

    // Get the number of pixels per inch in x and y
    int xLogPixels (pDC->GetDeviceCaps(LOGPIXELSX));
    int yLogPixels (pDC->GetDeviceCaps(LOGPIXELSY));

    // Calculate the viewport extent in x and y for the current scale
    int xExtent ((DocSize.cx*xScale*xLogPixels)/100);
    int yExtent ((DocSize.cy*yScale*yLogPixels)/100);
    pDC->SetViewportExt(xExtent,yExtent); // Set viewport extent
}
```

这里对 OnPrepareDC() 重写的实现有些不同寻常：你保留了对 CScrollView::OnPrepareDC() 的调用，并在其后添加了修改，而不是按照默认代码中注释所指示的位置。如果该类派生自 CView，你会替换对基类版本的调用，因为它什么也不做，但 CScrollView 的情况并非如此。你需要在设置映射模式之前，先使用基类函数来设置一些属性。不要在你的代码之后调用基类函数——如果这样做，缩放将无法工作。

窗口范围设置为文档大小，单位为逻辑坐标单位。CDC 成员函数 GetDeviceCaps() 提供与设备上下文关联的设备信息。你可以根据传递给函数的参数，获取关于设备的各种信息。这里，参数 LOGPIXELSX 和 LOGPIXELSY 会使函数分别返回 x 方向和 y 方向每个逻辑英寸的像素数。这些值是你逻辑坐标中 100 个单位（1 英寸）内的像素数。

你使用这些值来计算当前缩放比例下视口范围的 x 值和 y 值，并将其存储在局部变量 xExtent 和 yExtent 中。沿某个轴的文档范围（以逻辑单位计）除以 100，即得到以英寸为单位的文档范围。将其乘以设备每英寸的逻辑像素数，即可得到文档范围的像素数。如果将此值用作视口范围，则元素将以 1 比 1 的比例显示。当窗口原点和视口原点均为 (0,0) 时，设备坐标与逻辑坐标之间的转换公式非常简单：

\(X_{Device} = X_{Logical} \times \frac{X_{ViewportExtent}}{X_{WindowExtent}}\)

\(Y_{Device} = Y_{Logical} \times \frac{Y_{ViewportExtent}}{Y_{WindowExtent}}\)

如果将视口范围值乘以视图比例 m_Scale，则元素将按 m_Scale 的因子进行缩放绘制。你的代码中 x 和 y 视口范围的表达式正是这种逻辑的体现。包含比例的简化公式如下：

$x_{Device} = x_{Logical} \times \frac{m\_Scale \times x_{ViewportExtent}}{x_{WindowExtent}}$

$y_{Device} = y_{Logical} \times \frac{m\_Scale \times y_{ViewportExtent}}{y_{WindowExtent}}$

从中你应该能看出，设备坐标中给定点 (x,y) 随比例值成比例变化。比例为三时的坐标是比例为一时坐标的三倍。当然，除了使元素变大之外，增加比例还会使它们远离原点。

不幸的是，目前滚动无法与缩放一起使用，因此你需要想办法解决这个问题。

## 实现带缩放的滚动

CScrollView 根本无法与 MM_ANISOTROPIC 映射模式一起使用，因此你显然必须使用另一种映射模式来设置滚动条。最简单的方法是使用 MM_TEXT，因为在这种情况下，逻辑坐标的单位与客户端坐标相同——也就是说，是像素。那么，你只需计算出当前绘制比例下，逻辑文档范围相当于多少像素即可，这比你想象的要容易。你可以向 CSketchView 添加一个函数来处理滚动条，并实现它以计算出与逻辑文档范围对应的像素数。在类视图中右键单击 CSketchView 类名，添加一个名为 ResetScrollSizes() 的公共函数，返回类型为 void，无参数。将代码添加到实现中，如下所示：

```
void CSketchView::ResetScrollSizes()
{
    CClientDC pDC (this);
    OnPrepareDC(&pDC);        // Set up the device context
    CSize DocSize (GetDocument()->GetDocSize()); // Get the document size
    pDC.LPtoDP(&DocSize);    // Get the size in pixels
    SetScrollSizes(MM_TEXT, DocSize); // Set up the scrollbars
}
```

为视图创建局部 CClientDC 对象后，你调用 OnPrepareDC() 来设置 MM_ANISOTROPIC 映射模式。由于这考虑了缩放，pDC 对象的 LPtoDP() 成员会将局部变量 DocSize 中存储的文档大小转换为当前逻辑文档大小和比例下的正确像素数。以像素计的文档总大小定义了在 MM_TEXT 模式下滚动条必须有多大——请记住，MM_TEXT 逻辑坐标以像素为单位。然后，你可以通过指定 MM_TEXT 作为映射模式，使用 CScrollView 的 SetScrollSizes() 成员来基于此设置滚动条。

以这种方式更改映射模式可能看起来很奇怪，但请记住，映射模式只不过是定义如何将逻辑坐标转换为设备坐标。你设置的坐标转换算法适用于所有后续的设备上下文函数，直到你更改它为止，而且你可以随时更改它。当你设置新模式时，后续的设备上下文函数调用只会使用新模式定义的转换算法。你使用 MM_ANISOTROPIC 来计算文档的像素大小，因为这是将缩放纳入过程的唯一方法；然后你切换到 MM_TEXT 来设置滚动条，因为你需要以像素为单位才能使其正常工作。其实很简单，一旦你知道如何操作。

### 设置滚动条

你必须在 CSketchView 的 OnInitialUpdate() 成员中最初为视图设置滚动条。将该函数的先前实现更改为如下内容：

```cpp
void CSketchView::OnInitialUpdate()
{
    ResetScrollSizes();        // Set up the scrollbars
    CScrollView::OnInitialUpdate();
}
```

你所要做的就是调用刚刚添加到视图的 ResetScrollSizes() 函数。这会处理一切——好吧，几乎是一切。CScrollView 对象需要设置一个初始范围，以便 OnPrepareDC() 正常工作，因此你需要向 CSketchView 构造函数添加一条语句：

```cpp
CSketchView::CSketchView()
{
    SetScrollSizes(MM_TEXT, CSize()); // Set arbitrary scrollbars
}
```

这条额外的语句只是用任意范围调用 SetScrollSizes()，以便在视图绘制之前初始化滚动条。当视图第一次绘制时，OnInitialUpdate() 中的 ResetScrollSizes() 函数调用会正确设置滚动条。视图构造函数不需要做其他事情。所有 CPoint 成员都按默认值初始化，m_MoveMode 和 m_Scale 成员在类中指定了初始值。

当然，每次视图比例更改时，你都需要在视图重绘之前更新滚动条。这是因为更改视图比例会导致设备坐标中的文档范围发生变化。你可以在 CSketchView 类的 OnViewScale() 处理程序中处理此问题：

```cpp
void CSketchView::OnViewScale()
{
    CScaleDialog dlg;            // Create a dialog object
    dlg.m_Scale = m_Scale;       // Pass the view scale to the dialog
    if (dlg.DoModal() == IDOK)
```

