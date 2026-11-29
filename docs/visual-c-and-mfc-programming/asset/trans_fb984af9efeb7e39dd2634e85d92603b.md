


![](img/8d750926e7c1e0d6ded8725292a4384d_166_0.png)

这意味着，如果您开始绘制某物（例如一条线），它将从原点开始，并一直延伸到您希望它停止的位置。

## 实践学习：开始绘图

启动 Microsoft Visual C++，创建一个名为 GDII 的基于 CView 类的单文档应用程序

## 6.3 GDI 线条和图形

### 6.3.1 线条

线条是两个点的连接。这意味着一条线有起点和终点：

![](img/8d750926e7c1e0d6ded8725292a4384d_167_0.png)

起点和终点是两个不同的点，可以是 POINT、CPoint，或者是 POINT 和 CPoint 值的混合。在现实生活中，绘图前，您应该确定从哪里开始。为帮助您实现这一点，CDC 类提供了 MoveTo() 方法。它有两个版本，如下所示：

```
CPoint MoveTo(int x, int y);
CPoint MoveTo(POINT point);
```

绘图的原点指定为 CPoint 值。您可以将其水平和垂直度量分别作为 x 和 y 提供，也可以将其作为 POINT 或 CPoint 值传递。

要结束线条，请使用 CDC::LineTo() 方法。它有两个版本，声明如下：

```
BOOL LineTo(int x, int y);
BOOL LineTo(POINT point);
```

线条的终点可以通过其水平度量（x）和垂直度量（y）来定义。它也可以作为 POINT 或 CPoint 值提供。线条的最后一个点不属于线条本身。线条在到达该点之前就结束了。

下面是一个示例，绘制一条从坐标 (10, 22) 开始、到 (155, 64) 结束的线条：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->MoveTo(10, 22);
    pDC->LineTo(155, 64);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_168_0.png)

我们已经提到，CDC::MoveTo() 方法用于设置线条的起始位置。使用 LineTo() 时，线条将从 MoveTo() 点开始，一直到 LineTo() 终点。只要您不调用 MoveTo()，任何后续对 LineTo() 的调用都会从上一个 LineTo() 点绘制到新的 LineTo() 点。您可以利用 LineTo() 方法的这一特性来绘制各种线条。下面是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->MoveTo(60, 20);
    pDC->LineTo(60, 122);
    pDC->LineTo(264, 122);
    pDC->LineTo(60, 20);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_168_1.png)

## 实践学习：绘制线条

访问您视图类的 OnPaint 事件，并按如下方式实现：

```
void CView1View::OnPaint()
{
    CPaintDC dc(this); // device context for painting

    // TODO: Add your message handler code here
    CPoint PtLine[] = { CPoint( 50, 50), CPoint(670, 50),
                    CPoint(670, 310), CPoint(490, 310),
                    CPoint(490, 390), CPoint(220, 390),
                    CPoint(220, 310), CPoint( 50, 310),
                    CPoint( 50, 50 ) };

    dc.MoveTo(PtLine[0]);
    dc.LineTo(PtLine[1]);
    dc.LineTo(PtLine[2]);
    dc.LineTo(PtLine[3]);
    dc.LineTo(PtLine[4]);
    dc.LineTo(PtLine[5]);
    dc.LineTo(PtLine[6]);
    dc.LineTo(PtLine[7]);
    dc.LineTo(PtLine[8]);
    // Do not call CView::OnPaint() for painting messages
}
```

测试应用程序

### 6.3.2 多段线

多段线是一系列连接的线条。这些线条存储在 POINT 或 CPoint 值的数组中。要绘制多段线，请使用 CDC::Polyline() 方法。其语法如下：

```
BOOL Polyline(LPPOINT lpPoints, int nCount);
```

lpPoints 参数是一个点数组，可以是 POINT 或 CPoint 类型。nCount 参数指定数组的成员数量。执行时，编译器将起始点移动到 lpPoints[0]。第一条线从 lpPoints[0] 绘制到 lpPoints[1]，如下所示：

```
void CExoView::OnDraw(CDC* pDC)
{
   CPoint Pt[] = { CPoint(60, 20), CPoint(60, 122) };
   pDC->MoveTo(Pt[0]);
   pDC->LineTo(Pt[1]);
}
```

要绘制多段线，必须至少有两个点。如果定义了超过两个点，则第一条线之后的每条线都将从前一个点绘制到下一个点，直到包含所有点。下面是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
   CPoint Pt[7];
   Pt[0] = CPoint(20, 50);
   Pt[1] = CPoint(180, 50);
   Pt[2] = CPoint(180, 20);
   Pt[3] = CPoint(230, 70);
   Pt[4] = CPoint(180, 120);
   Pt[5] = CPoint(180, 90);
   Pt[6] = CPoint(20, 90);
   pDC->Polyline(Pt, 7);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_170_0.png)

除了 Polyline() 方法外，CDC 类还提供了 PolylineTo() 成员函数。其语法如下：

```
BOOL PolylineTo(const POINT* lpPoints, int nCount);
```

lpPoints 参数是 POINT 或 CPoint 对象数组的名称。nCount 参数指定图形中将包含的点数。下面是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    CPoint Pt[7];

    Pt[0] = CPoint(20, 50);
    Pt[1] = CPoint(180, 50);
    Pt[2] = CPoint(180, 20);
    Pt[3] = CPoint(230, 70);
    Pt[4] = CPoint(180, 120);
    Pt[5] = CPoint(180, 90);
    Pt[6] = CPoint(20, 90);

    pDC->PolylineTo(Pt, 7);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_171_0.png)

尽管 Polyline() 方法从 lpPoints[0] 开始绘制第一条线，但 PolylineTo() 成员函数不控制第一条线的起点。与 LineTo() 方法一样，它只是开始绘制，这意味着它从原点 (0, 0) 开始。出于此原因，如果您想控制 PolylineTo() 绘图的起点，可以使用 MoveTo() 方法：

```
void CExoView::OnDraw(CDC* pDC)
{
    CPoint Pt[7];
    Pt[0] = CPoint(20, 50);
    Pt[1] = CPoint(180, 50);
    Pt[2] = CPoint(180, 20);
    Pt[3] = CPoint(230, 70);
    Pt[4] = CPoint(180, 120);
    Pt[5] = CPoint(180, 90);
    Pt[6] = CPoint(20, 90);
    pDC->MoveTo(20, 30);
    pDC->PolylineTo(Pt, 7);
    pDC->LineTo(20, 110);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_171_1.png)

## 实践学习：绘制多段线

要绘制多段线，请按如下方式更改事件：

```
void CView1View::OnPaint()
{
    CPaintDC dc(this); // device context for painting

    // TODO: Add your message handler code here
    CPoint PtLine[] = { CPoint( 50, 50), CPoint(670, 50),
        CPoint(670, 310), CPoint(490, 310),
        CPoint(490, 390), CPoint(220, 390),
        CPoint(220, 310), CPoint( 50, 310),
        CPoint( 50, 50) };

    CPoint PtLine[] = { CPoint( 55, 55), CPoint(665, 55),
        CPoint(665, 305), CPoint(485, 305),
        CPoint(485, 385), CPoint(225, 385),
        CPoint(225, 305), CPoint( 55, 305),
        CPoint(55, 55) };

    dc.MoveTo(PtLine[0]);
    dc.LineTo(PtLine[1]);
    dc.LineTo(PtLine[2]);
    dc.LineTo(PtLine[3]);
    dc.LineTo(PtLine[4]);
    dc.LineTo(PtLine[5]);
    dc.LineTo(PtLine[6]);
    dc.LineTo(PtLine[7]);
    dc.LineTo(PtLine[8]);

    dc.Polyline(PtLine, 9); // Do not call CView::OnPaint() for painting messages
}
```

测试应用程序

### 6.3.3 多段线组

上面的多段线各自被用作单个实体。也就是说，多段线是线条的组合。如果您想在一步中绘制多个多段线，可以使用 CDC::PolyPolyline() 方法。按定义，PolyPolyline() 成员函数用于绘制一系列多段线。其语法如下：

```
BOOL PolyPolyline(const POINT* lpPoints, const DWORD* lpPolyPoints, int nCount);
```

与上面的 PolyLine() 方法类似，lpPoints 参数是 POINT 或 CPoint 值的数组。PolyPolyline() 方法需要知道您要绘制多少条多段线。每条多段线都将使用 lpPoints 值中的点，但在创建点数组时，值必须是递增的。这意味着 PolyPolyline() 不会随机访问它们的值。它将依次检索第一个点、第二个点、第三个点，等等。因此，您的首要职责是决定一条多段线从哪里开始、在哪里结束。好消息（当然这取决于您如何看待）是，多段线不会从上一条线结束的地方开始。每条多段线都有自己的起点和终点。

与 Polyline() 不同，在这里，nCount 参数实际上是您要绘制的形状数量，而不是点数（请记住，每条多段线“知道”或控制其起点和终点）。

lpPolyPoints 参数是一个正整数（unsigned long）数组。该数组的每个成员指定其对应多段线将拥有的顶点（线条）数量。例如，假设您想绘制 M，接着是 L，接着是 Z。字母 M 有 4 条线，但您需要 5 个点来绘制它。字母 L 有 2 条线，您需要 3 个点来绘制它。字母 Z 有 3 条线，因此需要 4 个点来绘制它。您可以将这组线条存储在定义为 { 5, 3, 4 } 的数组中。

下面是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    CPoint Pt[15];
    DWORD lpPts[] = { 4, 4, 7 };

    // Left Triangle
    Pt[0] = Pt[3] = CPoint(50, 20);
    Pt[1] = CPoint(20, 60);
    Pt[2] = CPoint(80, 60);

    // Second Triangle
    Pt[4] = Pt[7] = CPoint(70, 20);
    Pt[5] = CPoint(100, 60);
    Pt[6] = CPoint(130, 20);

    // Hexagon
    Pt[8] = Pt[14] = CPoint(145, 20);
    Pt[9] = CPoint(130, 40);
    Pt[10] = CPoint(145, 60);
    Pt[11] = CPoint(165, 60);
    Pt[12] = CPoint(180, 40);
    Pt[13] = CPoint(165, 20);

    pDC->PolyPolyline(Pt, lpPts, 3);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_173_0.png)


