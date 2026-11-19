

### 表 11.19（续）

```cpp
17 pDC->TextOut(25, 15, Buffer);
18 }
19 if (pDoc->AllGraphs == "No") {
20 m_FullGraph.ShowGraph(pDC);
21 m_FullGraph.PlotLines(pDC, &(pDoc->Curve1));
22 m_FullGraph.PlotLines(pDC, &(pDoc->Curve2));
23 Buffer.Format(L"Graph Number %d ... swipe for next graph",
24 m_FullGraphNo + 1);
25 pDC->TextOut(m_SizeX / 2 + 100, 50, Buffer);
26 pDC->SelectObject(&m_RedBrush);
27 pDC->Rectangle(m_RedRect);
28 Buffer.Format(L" Return... : ");
29 pDC->SetBkColor(RGB(255, 0, 0));
30 pDC->TextOut(34, 37, Buffer);
31 m_GreenRect.SetRect(m_SizeX - 185, 20, m_SizeX - 25, 70);
32 pDC->SelectObject(&m_GreenBrush);
33 pDC->Rectangle(m_GreenRect);
34 Buffer.Format(L" Next graph... : ");
35 pDC->SetBkColor(RGB(0, 255, 0));
36 pDC->TextOut(m_SizeX - 180, 37, Buffer);
37 }
}
```

### 表 11.20 来自 TouchGrapher+Doc.cpp 的 GraphUpdate 清单

```cpp
01 /* This is a listing of GraphUpdate */
02 void CTouchGrapherDoc::GraphUpdate(int SizeX, int SizeY)
03 {
04 int GWidth = SizeX / 7; int GHeight = SizeY / 4;
05 CSize GSize(GWidth, GHeight);
06 int CenterGraphX = (SizeX - GWidth) / 2;
07 CPoint GPos(GWidth, int(1.5 * GHeight));
08 Graph[0].AdjustGraph(GPos, GSize, -400, -20, 400, 20);
09 GPos.SetPoint(CenterGraphX, int(1.5 * GHeight));
10 Graph[1].AdjustGraph(GPos, GSize, 0, 20, 400, 20);
11 GPos.SetPoint(SizeX - 2 * GWidth, int(1.5 * GHeight));
12 Graph[2].AdjustGraph(GPos, GSize, 50, -6, 200, 6);
13 GPos.SetPoint(GWidth, SizeY - int(.75 * GHeight));
14 Graph[3].AdjustGraph(GPos, GSize, 0, 6, 200, 18);
15 GPos.SetPoint(CenterGraphX, SizeY - int(.75 * GHeight));
16 Graph[4].AdjustGraph(GPos, GSize, -250, -20, -50, 20);
17 GPos.SetPoint(SizeX - 2 * GWidth, SizeY - int(.75 * GHeight));
18 Graph[5].AdjustGraph(GPos, GSize, -200, 5, -100, 15);
19 }
```

在 GraphUpdate 函数中，参数是当前窗口在 x 和 y 坐标上的大小。这些参数如 OnDraw 第 09 行所示，作为视图类的成员变量 m_SizeX 和 m_SizeY 传递。它们在 OnSize 消息处理程序中更新，当窗口建立或窗口大小发生任何变化时。如图 11.6 所示，图表排列为两行，每行三个。基于大小参数，六个图表的宽度和高度由第 04 行和第 05 行设置为窗口大小的七分之一宽和四分之一高。CSize 对象 GSize 携带此信息。第 06 行设置两行中中心图表的 x 坐标。第 07 行然后使用 CPoint 对象 GPos 定义第一个图表（Graph[0]）左下角的 x 和 y 坐标。第 08 行使用 CGraphs 成员函数 AdjustGraph，利用 GPos、GSize 和图表所需的 x 和 y 刻度来定位和调整 Graph[0] 的大小。在此例中，x 范围从 -400 到 +400，而 y 范围从 -20 到 +20。设置 Graph[0] 后，函数在第 10–18 行以类似方式继续设置 Graph[1] 到 Graph[5]。CPoint 成员函数 SetPoint 用于调整每个图表的 GPos，每个图表的 x 和 y 刻度设置为特定的新值。

基于上述 GraphUpdate 的讨论，OnDraw 函数用于显示图表数组（表 11.19 的第 09–18 行）的操作应该是清楚的。我们现在将考虑表 11.19 第 19–37 行所示的单个图表的显示。此序列从第 19 行开始，适用于文档变量 AllGraphs 已设置为“No”的情况。这发生在消息处理程序 OnLButtonDown 检测到对某个图表的屏幕触摸或鼠标单击之后。OnDraw 的第 20 行显示由屏幕触摸选定的图表。特定图表 m_FullGraph 已在 OnLButtonDown 中定义。第 21 行和第 22 行然后在所选图表上绘制 Curve1 和 Curve2，显示曲线所需的视图。OnDraw 函数的其余部分显示各种用户提示。第 23–25 行显示“滑动查看下一个”提示。第 26–30 行显示红色框和“返回”提示。请注意，第 29 行设置文本的背景颜色，使其为红色并与红色矩形的颜色匹配。第 31–36 行显示绿色矩形和“下一个图表”提示。在此例中，请注意，第 35 行为文本设置匹配的背景颜色。

## 11.4.2 TouchGrapher+ 中的触摸屏交互

上述 OnDraw 和 GraphUpdate 的讨论解释了图 11.6（图表数组）和图 11.7（单个图表）中显示的两个显示的基础。在本节中，我们将重点管理用户交互，以便为单个显示选择图表，并通过滑动或触摸红色或绿色矩形来更改图表显示。

控制显示之间移动的代码包含在消息处理程序 OnLButtonDown 中，如表 11.21 所示。第 06 行声明了一个 TestRectangle，用于在此函数中测试触摸（或鼠标单击）位置。请注意，此处未区分触摸和鼠标单击，以便该程序的基本操作在触摸模式或鼠标模式下均可用。表 11.21 的第 07–22 行处理在显示图表数组时接收到的触摸或鼠标单击。第 07 行的 if 语句开始 AllGraphs = "Yes" 的代码序列。第 08–21 行的 for 循环遍历数组中的每个图表，测试触摸是否位于某个图表内。第 09–12 行通过查找窗口内被测试图表的左上角和右下角坐标来识别包含该图表的矩形。然后这些坐标在第 13 行的 SetRectangle 函数中使用，并在第 14 行在图表矩形上测试触摸点。第 15–20 行处理为全屏显示准备所选图表。第 16 行将 AllGraphs 设置为 "No"，并将成员变量 m_FullGraphNo 设置为当前图表编号。第 17 行使用此编号将视图类成员变量 m_FullGraph（一个 CGraphs 对象）设置为数组中的当前图表。第 18 行和第 19 行调整图表的位置和大小，以合理填充当前窗口。

### 表 11.21 来自 TouchGrapher+View.cpp 的 OnLButtonDown 清单

```cpp
/* This is a listing of OnLButtonDown */
void CTouchGrapherView::OnLButtonDown(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    CTouchGrapherDoc* pDoc = GetDocument();
    CRect TestRectangle; BOOL RectTest;
    if (pDoc->AllGraphs == "Yes") {
    for (int i = 0; i < 6; i++) {
    uint ULX = pDoc->Graph[i].m_xBP;
    int ULY = pDoc->Graph[i].m_YP - pDoc->Graph[i].m_yDisplayLength;
    int LRX = ULX + pDoc->Graph[i].m_xDisplayLength;
    int LRY = pDoc->Graph[i].m_YP;
    TestRectangle.SetRect(ULX, ULY, LRX, LRY);
    RectTest = TestRectangle.PtInRect(point);
    if (RectTest) {
    pDoc->AllGraphs = "No"; m_FullGraphNo = i;
    m_FullGraph = pDoc->Graph[m_FullGraphNo];
    m_FullGraph.MoveGraph(100, m_SizeY - 100);
    m_FullGraph.NewUpRightCorner(m_SizeX - 100, 100);
    }
    }
    if ((pDoc->AllGraphs == "No")) {
    RectTest = m_RedRect.PtInRect(point);
    if (RectTest) pDoc->AllGraphs = "Yes";
    RectTest = m_GreenRect.PtInRect(point);
    if (RectTest) {
    m_FullGraphNo++;
    if (m_FullGraphNo == 6) m_FullGraphNo = 0;
    m_FullGraph = pDoc->Graph[m_FullGraphNo];
    m_FullGraph.MoveGraph(100, m_SizeY - 100);
    m_FullGraph.NewUpRightCorner(m_SizeX - 100, 100);
    }
    m_LeftDown = "Yes"; m_LeftPosition = point; m_SweepX = 0;
    pDoc->UpdateAllViews(NULL);
    CView::OnLButtonDown(nFlags, point);
    }
}
```

在显示单个图表并接收到触摸或鼠标单击的情况下，第 23–34 行处理该输入并考虑在红色或绿色矩形中触摸的可能性。在第 24 行和第 25 行中，如果触摸位于红色矩形内部，则将 AllGraphs 设置为 "Yes"，以便完整的图表数组将再次显示。第 26 行和第 27 行提供对绿色矩形内触摸的测试。对于绿色矩形触摸，第 28 行递增图表编号以移动到下一个图表。第 29 行确保 m_FullGraphNo 不会超过我们的数组大小 6，第 31 行和第 32 行更新新图表的大小和位置以填充显示。对于之前未满足任何测试情况的屏幕触摸，第 35 行为滑动操作做准备，该操作将在单个图表显示中移动到下一个图表。这将在 OnMouseMove 函数生效时被检测到。最后，第 36 行导致执行 OnDraw 以更新显示。

在单个图表显示中使用滑动操作更改图表的可能用途由表 11.22 所示的 OnMouseMove 函数管理。我们将以单指屏幕触摸为例讨论其操作。但请注意，在此上下文中，按住左键的鼠标移动也会激活滑动操作。在 OnMouseMove 函数中，第 07 行检查左键是否按下。当单指接触屏幕时，m_LeftDown 变量将由 OnLButtonDown 函数设置。当第 07 行的 if 语句满足时，OnMouseMove 的完整操作将发生。第 08 行检测手指触摸的水平移动增量，第 09 行更新最新触摸位置。在第 10 行中，图表将以增量方式移动，以便在窗口重绘时显示为位移。然后，第 11 行递增 m_SweepX，用于存储自手指触摸开始以来的总 x 移动量。

当 m_SweepX 达到 100 像素（正或负）时，显示将移动到下一个图表。在此之前，图表图像仅看起来在手指下移动。第 12 行检查 m_SweepX 的大小，并在当前限制 100 时允许更改图表。第 13 行通过确定 m_SweepX 的符号为图表更改做准备，以便第 14 行可以对图表编号进行相应更改。第 15 行和第 16 行检查以将图表编号保持在零到五之间。然后，成员变量 m_FullGraph 由第 17 行设置为 0，以表示要全屏显示的下一个图表。第 18 行和第 19 行为窗口适当调整图表大小，第 20 行将 m_LeftDown 设置为“No”，结束此鼠标移动周期。当然，第 22 行重绘窗口。

