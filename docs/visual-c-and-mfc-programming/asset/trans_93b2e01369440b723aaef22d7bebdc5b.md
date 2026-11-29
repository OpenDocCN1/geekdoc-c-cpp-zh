

## 6.3.4 多边形

到目前为止我们使用的折线是通过定义第一条线的起点和最后一条线的终点来绘制的，这两个极端点之间没有关系或连接。多边形是一条封闭的折线。换句话说，它是一条定义使得最后一条线的终点连接到第一条线的起点的折线。

要绘制多边形，可以使用 CDC::Polygon() 方法。其语法是：

```
BOOL Polygon(LPPOINT lpPoints, int nCount);
```

此成员函数使用与 Polyline() 方法相同类型的参数。唯一的区别在于线条组合的绘制方式。以下是一个示例：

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
    pDC->Polygon(Pt, 7);
}
```

### 实践学习：绘制多边形

要绘制一些多边形，请按以下方式修改程序：

```
void CView1View::OnPaint()
{
    CPaintDC dc(this); // device context for painting
    // TODO: Add your message handler code here
    CPoint PtLine[] = { CPoint(50, 50), CPoint(670, 50),
    CPoint(670, 310), CPoint(490, 310),
    CPoint(490, 390), CPoint(220, 390),
    CPoint(220, 310), CPoint(50, 310),
    CPoint(50, 50) };
    CPoint Bedroom1[] = { CPoint(55, 55), CPoint(175, 55),
    CPoint(175, 145), CPoint(55, 145) };
    CPoint Closets[] = { CPoint(55, 150), CPoint(145, 150),
    CPoint(145, 205), CPoint(55, 205) };
    CPoint Bedroom2[] = { CPoint(55, 210), CPoint(160, 210),
    CPoint(160, 305), CPoint(55, 305) };
    dc.MoveTo(PtLine[0]);
    dc.LineTo(PtLine[1]);
    dc.LineTo(PtLine[2]);
    dc.LineTo(PtLine[3]);
    dc.LineTo(PtLine[4]);
    dc.LineTo(PtLine[5]);
    dc.LineTo(PtLine[6]);
    dc.LineTo(PtLine[7]);
    dc.LineTo(PtLine[8]);

    dc.Polygon(Bedroom1, 4);
    dc.Polygon(Closets, 4);
    dc.Polygon(Bedroom2, 4);
}
// Do not call CView::OnPaint() for painting messages
```

测试应用程序并返回到 MSVC

## 6.3.5 多个多边形

如果要绘制多个多边形，可以使用 CDC::PolyPolygon() 方法，其语法是：

```
BOOL PolyPolygon(LPPOINT lpPoints, LPINT lpPolyCounts, int nCount);
```

与 Polygon() 方法类似，lpPoints 参数是 POINT 或 CPoint 值的数组。PolyPolygon() 方法需要知道您将绘制多少个多边形。每个多边形都使用 lpPoints 值中的点，但在创建点数组时，值必须是递增的。这意味着 PolyPolygon() 不会随机访问 lpPoints 的值。每个多边形都有自己的点集。

与 Polygon() 不同，PolyPolygon() 的 nCount 参数是您要绘制的多边形数量，而不是点的数量。

lpPolyCounts 参数是一个整数数组。该数组的每个成员指定其多边形将具有的顶点（线条）数量。

以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    CPoint Pt[12];
    int lpPts[] = { 3, 3, 3, 3 };

    // Top Triangle
    Pt[0] = CPoint(125, 10);
    Pt[1] = CPoint(95, 70);
    Pt[2] = CPoint(155, 70);

    // Left Triangle
    Pt[3] = CPoint(80, 80);
    Pt[4] = CPoint(20, 110);
    Pt[5] = CPoint(80, 140);

    // Bottom Triangle
    Pt[6] = CPoint(95, 155);
    Pt[7] = CPoint(125, 215);
    Pt[8] = CPoint(155, 155);

    // Right Triangle
    Pt[9] = CPoint(170, 80);
    Pt[10] = CPoint(170, 140);
    Pt[11] = CPoint(230, 110);

    pDC->PolyPolygon(Pt, lpPts, 4);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_176_0.png)

## 6.3.6 矩形和正方形

矩形是由四条边组成四个直角的几何图形。与线条一样，要绘制矩形，必须定义其起始位置和结束位置。这可以如下说明：

![](img/8d750926e7c1e0d6ded8725292a4384d_176_1.png)

矩形的绘制通常从定义为 (X1, Y1) 的点开始，并在另一个点 (X2, Y2) 结束。

要绘制矩形，可以使用 CDC::Rectangle() 方法。其语法是：

```
BOOL Rectangle(int x1, int y1, int x2, int y2);
```

如图和公式所示，矩形从坐标 (x1, y1) 延伸到 (x2, y2)。以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->Rectangle(20, 20, 226, 144);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_177_0.png)

绘制矩形时，如果 x2 的值小于 x1 的值，则 x2 坐标将标记图形的左侧起始位置。如果 y2 坐标低于 y1，也适用此情况。

要绘制矩形，也可以使用 RECT 或 CRect 对象。使用的语法是：

```
BOOL Rectangle(LPCRECT lprc);
```

在这种情况下，必须先定义一个 RECT 或 CRect 值，并将其作为指针传递给 Rectangle() 方法。以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    CRect Recto(328, 125, 48, 25);
    pDC->Rectangle(&Recto);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_178_0.png)

正方形是四边相等的矩形。因此，要绘制正方形，在指定 Rectangle() 方法的参数时，请确保 |x1 - x2| = |y1 - y2|。

### 实践学习：绘制矩形

## 6.3.7 带边框的矩形

CDC 类提供了另一个可用于绘制矩形的成员函数。这次您可以控制矩形边框的绘制方式。所使用的方法称为 DrawEdge，其语法是：

```
BOOL DrawEdge(LPRECT lpRect, UINT nEdge, UINT nFlags);
```

lpRect 参数作为指向 RECT 或 CRect 的指针传递，即要绘制的矩形。

nEdge 值指定矩形边框内部和外部的绘制方式。它可以是以下常量的组合：

| 值 | 说明 |
| --- | --- |
| BDR_RAISEDINNER | 内部边框将凸起 |
| BDR_SUNKENINNER | 内部边框将凹陷 |
| BDR_RAISEDOUTER | 外部边框将凸起 |
| BDR_SUNKENOUTER | 外部边框将凹陷 |

这些值可以使用按位 OR 运算符组合。另一方面，您可以改用以下常量：

| 值 | 用途 |
| --- | --- |
| EDGE_DUMP | BDR_RAISEDOUTER \| BDR_SUNKENINNER |
| EDGE_ETCHED | BDR_SUNKENOUTER \| BDR_RAISEDINNER |
| EDGE_RAISED | BDR_RAISEDOUTER \| BDR_RAISEDINNER |
| EDGE_SUNKEN | BDR_SUNKENOUTER \| BDR_SUNKENINNER |

nFlags 值指定将绘制哪些边。它可以具有以下值之一：

| 值 | 说明 |
| --- | --- |
| BF_RECT | 将绘制整个矩形 |
| BF_TOP | 仅绘制顶部边 |
| BF_LEFT | 仅绘制左侧边 |
| BF_BOTTOM | 仅绘制底部边 |
| BF_RIGHT | 仅绘制右侧边 |
| BF_TOPLEFT | 将绘制顶部和左侧边 |
| BF_BOTTOMLEFT | 将绘制底部和左侧边 |
| BF_TOPRIGHT | 将绘制顶部和右侧边 |
| BF_BOTTOMRIGHT | 将绘制底部和右侧边 |
| BF_DIAGONAL_ENDBOTTOMLEFT | 将从右上角到左下角绘制一条对角线 |
| BF_DIAGONAL_ENDBOTTOMRIGHT | 将从左上角到右下角绘制一条对角线 |
| BF_DIAGONAL_ENDTOPLEFT | 将从右下角到左上角绘制一条对角线 |
| BF_DIAGONAL_ENDTOPRIGHT | 将从左下角到右上角绘制一条对角线 |

以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    CRect Recto(20, 20, 225, 115);
    pDC->DrawEdge(&Recto, BDR_RAISEDOUTER | BDR_SUNKENINNER, BF_RECT);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_179_0.png)

## 6.3.8 椭圆和圆形

![](img/8d750926e7c1e0d6ded8725292a4384d_180_0.png)

椭圆是一条封闭的连续线，其点的位置使得两个正好相对的点到中心点的距离完全相同。它可以如下说明：

由于椭圆可以放入矩形中，在 GDI 编程中，椭圆是相对于其所适配的矩形来定义的。因此，要绘制椭圆，需指定其矩形角点。使用的语法是：

```
BOOL Ellipse(int x1, int y1, int x2, int y2);
```

此方法的参数与 Rectangle() 方法的参数起相同的作用：

![](img/8d750926e7c1e0d6ded8725292a4384d_180_1.png)

以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->Ellipse(20, 20, 226, 144);
}
```

