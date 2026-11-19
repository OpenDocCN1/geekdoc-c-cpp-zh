

## 表 11.11 Touch2DShapesView.cpp 中 OnGesturePan 的清单

```
01 /* This is a listing of OnGesturePan */
02 BOOL CTouch2DShapesView::OnGesturePan(CPoint ptFrom, CPoint ptTo)
03 {
04     m_DeltaPoint = ptTo - ptFrom;
05     RedrawWindow();
06     return TRUE;
07 }
```

OnDraw 用于适当移动 Shape1。我们将此留作读者的练习，请检查 Touch2DShapes 项目的 OnLButtonDown 函数和 OnMouseMove 函数以查看详细信息。

## 11.2.2 向 MiniRobot 添加触摸屏功能

第 8.5 节的 MiniRobot 项目演示了使用 C2DShapes 类作为创建相当复杂动画的工具。我们创建了各种对象，并开发了将它们链接在一起并提供动画机器人运动的计算。在本节中，我们从原始 MiniRobot 项目开始，添加增强其操作的手势函数。我们建议您在探索下面的触摸屏增强功能之前，先回顾第 8.5 节中的 MiniRobot 开发。

项目文件夹 Chap11\13_TouchMiniRobot 包含修改后的 MiniRobot 项目。如果您单击此文件夹中的 MiniRobot.sln 文件，可以将其导入开发环境，然后生成并执行项目。您会发现原始机器人外观（图 8.9）和原始项目功能保持完好，例如，菜单栏的鼠标单击会激活动画或允许单步执行。此外，现在已添加两项触摸屏功能并可以进行尝试。首先，尝试按压并轻触手势，您会看到起始时机器人基座的中心重新定位到按压点。然后，用两个手指在屏幕上滑动进行平移手势。机器人动画将跟随您向左或向右滑动的平移运动。请注意，此处未包含通过 OnMouseMove 进行的平移（已留作练习）。此时，您会发现两指平移手势最可靠地触发机器人运动。

在开发 MiniRobot 的触摸屏版本时，我们保留了来自 Chap8\5_MiniRobot 的所有原始 MiniRobot 代码。已向 OnDraw 添加了几个启动提示。并且，已将两个手势函数 OnGesturePressAndTap 和 OnGesturePan 添加到项目中。对原始项目的这种直接修改解释了为什么 TouchMiniRobot 文件夹中的文件名继续显示为“MiniRobot”，而不是显示当前文件夹的名称。

OnGesturePressAndTap 和 OnGesturePan 函数均通过“添加函数向导”添加到了 MiniRobot 项目中。它们作为虚函数添加，遵循 CWnd 类中原始函数声明的格式。表 11.12 显示了 OnGesturePressAndTap 函数的清单。该函数仅包含几条语句，第 04 行获取文档指针，然后第 05 行和第 06 行将文档变量 BaseXo 和 BaseYo 设置为按压点的位置。这些变量在动画开始时定位机器人基座的名义起始点。第 07 行重绘窗口。此手势函数仅在发生按压并轻触手势时执行一次，并相应地在程序窗口中重新定位机器人场景，将机器人基座定位到按压点。原始箭头键调整仍然可用于移动场景位置。

## 表 11.12 MiniRobotView.cpp 中 OnGesturePressAndTap 的清单

```
01 /* This is a listing of OnGesturePressAndTap */
02 BOOL CMiniRobotView::OnGesturePressAndTap(CPoint ptPress, long lDelta)
03 {
04    CMiniRobotDoc* pDoc = GetDocument();
05    pDoc->BaseXo = ptPress.x;
06    pDoc->BaseYo = ptPress.y;
07    RedrawWindow();
08    return TRUE;
09 }
```

OnGesturePan 函数如表 11.13 所示。它通过在平移手势进行时递增变量 MotionParam 来控制动画机器人运动。只要检测到手势，平移手势函数就会持续执行。在每个周期中，它都会递增 MotionParam。在表 11.13 中，第 05 行捕获平移函数当前周期手势运动导致的水平运动变化 dx。然后，变量 dx 在函数末尾的第 11 行用于递增 MotionParam。变量 MotionParam 的范围是从零到五。在由菜单栏上的“启动”项激活的正常动画中，MotionParam 由零驱动到五，每个计时器滴答时由消息处理程序 OnTimer 控制时间步长。当 MotionParam 达到五时，它会重置为零。表 11.13 中所示的 OnGesturePan 函数第 06–10 行的代码在平移手势的控制下将 MotionParam 从零变化到五。更改手势方向会通过将 MotionParam 的增量从正变为负来更改机器人运动的方向。第 06–10 行的 if 语句将 MotionParam 保持在零和五的限制之间。在必要时，第 09 行中 m_Sign 的符号变化会执行方向更改。这发生在第 11 行，其中 MotionParam 增量包括 m_Sign 以及一个缩放乘数（显示为 0.01），用于调整动画速度相对于手势运动速度。

## 表 11.13 MiniRobotView.cpp 中 OnGesturePan 的清单

```
01 /* This is a listing of OnGesturePan */
02 BOOL CMiniRobotView::OnGesturePan(CPoint ptFrom, CPoint ptTo)
03 {
04 CMiniRobotDoc* pDoc = GetDocument();
05 int dx = ptTo.x - ptFrom.x;
06 if (pDoc->MotionParam > 5) pDoc->MotionParam = 0;
07 if (pDoc->MotionParam < 0) {
08 pDoc->MotionParam = 0;
09 m_Sign = -1 * m_Sign;
10 }
11 pDoc->MotionParam += .01 * m_Sign * dx;
12 RedrawWindow();
13 return TRUE;
14 }
```

## 11.3 在触摸屏环境中显示图表

在第 11.2 节中，我们演示了我们的 C2DShapes 类与手势函数和触摸屏环境的集成。与我们在第 9 章结束介绍材料时一样，我们扩展了类的使用，以使用类结构来绘制和显示图表，操作表示曲线和图表本身的对象。同样，我们现在通过展示手势和触摸屏理念如何与面向对象的图表工具有效结合，来结束对手势和触摸屏功能的讨论。第 11.4 节中的最终示例将演示适用于 Windows 平板电脑应用程序的图表概念。

### 11.3.1 将 Grapher 项目扩展到触摸屏

本材料使用第 9 章中介绍的类结构。在开始本节之前，您至少会想要简要回顾在那里开发的用于操作和显示图表和曲线的类和函数。我们在第 9 章中讨论的第一个图表项目称为 Grapher。我们已将此项目带入触摸屏环境，使用文件夹 Chap11\4_TouchGrapher 中的演示项目。如果您生成并执行 TouchGrapher，您将看到一个初始图表以及启动信息，确认触摸输入可用，并附带几个可能用户输入的提示。图 11.5 显示了在鼠标单击清除启动信息后的程序窗口及其示例图表。两指轻触和按压并轻触手势将更改图表的显示。缩放手势也处于活动状态，因此捏合或缩放将缩小或扩大图表大小。

由 CGraphics 和 CCurves 类提供的功能已用于图表的交互式和触摸屏显示。

![](img/38091df2d0fa8b61e4b8117934be7c84_456_0.png)

探索项目的第一步是考虑表 11.14 中显示的 OnNewDocument 函数。在此，JustStarting 变量在第 07 行设置为开始添加的第一段代码。第 10–13 行的 for 循环定义了图 11.5 中心处正弦曲线的数据。然后，第 14 行使用该数据来描述 Curve1 对象。类似地，第 16–20 行定义了 Curve 2 对象，它是图 11.5 中的增长正弦曲线。图表本身在 OnNewDocument 的末尾描述，其中第 21 行和第 22 行建立 x 和 y 值的范围，第 23 行在像素坐标中定位和调整图表大小。然后，GraphA 由第 24 行定义为对象。

| 行 | 代码 |
|------|------|
| 01 | /* This is a listing of OnNewDocument */ |
| 02 | BOOL CTouchGrapherDoc::OnNewDocument() |
| 03 | { |
| 04 | if (!CDocument::OnNewDocument()) return FALSE; |
| 05 | // TODO: add reinitialization code here |
| 06 | // (SDI documents will reuse this document) |
| 07 | JustStarting = "Yes"; |
| 08 | double xPlot[500]; double yPlot[500]; |
| 09 | int nPoints = 100; int i; |
| 10 | for (i = 0; i < nPoints; i++) { |
| 11 | xPlot[i] = -250 + 5 * i; |

