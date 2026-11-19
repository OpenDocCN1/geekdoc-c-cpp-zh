

### 表 5.16 SimpleAnimateView.cpp 中的 OnMouseMove 清单

```
01 /* This is the listing of OnMouseMove */
02 void CSimpleAnimateView::OnMouseMove(UINT nFlags, CPoint point)
03 {
04     // TODO: Add your message handler code here and/or call default
05     CSimpleAnimateDoc* pDoc = GetDocument();
06     if (m_LeftDown == "Yes") {
07         pDoc->SetNoseTip = point;
08         pDoc->UpdateAllViews(NULL);
09     }
10     CView::OnMouseMove(nFlags, point);
11 }
```

下一个鼠标交互功能通过表 5.16 中列出的 OnMouseMove 函数提供。此函数被引入 SimpleAnimate 项目以处理“鼠标移动”Windows 消息。该函数第 05 行标识当前文档，第 06 行检查左键是否按下。如果是，第 07 行将 NoseTip 坐标设置为当前鼠标位置，由第 02 行参数列表中接收的“point”表示。然后，第 08 行为文档调用 UpdateAllViews 函数。这会导致窗口被清除，OnDraw 函数在新的 NoseTip 位置重绘面部。在按下左键的情况下，鼠标移动会导致我们的简单面部移动，鼻尖跟随光标。您可以执行程序并使用鼠标在屏幕上移动图像。请注意，窗口大小调整、最大化等操作会导致 OnDraw 重绘图像，以便图像保持在窗口中的适当位置。

### 5.4.2 通过键盘输入进行移动

本程序还使用熟悉的 OnKeyDown 函数的功能，将 NoseTip 坐标的调整与键盘输入关联起来。对于 SimpleAnimate 项目，OnKeyDown 清单如表 5.17 所示。如预期，第 05 行的初始语句获取活动文档的指针。第 06 行将 KeyStruck 设置为

### 表 5.17 SimpleAnimateView.cpp 中的 OnKeyDown 清单

```
01 /* This is the listing of OnKeyDown */
02 void CSimpleAnimateView::OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags)
03 {
04 // TODO: Add your message handler code here and/or call default
05 CSimpleAnimateDoc* pDoc = GetDocument();
06 char KeyStruck = nChar;
07 if (KeyStruck == 37) { pDoc->NoseTip.x-=20; }
08 if (KeyStruck == 38) { pDoc->NoseTip.y-=20; }
09 if (KeyStruck == 39) { pDoc->NoseTip.x+=20; }
10 if (KeyStruck == 40) { pDoc->NoseTip.y+=20; }
11 if (KeyStruck == 'T' ) {SetTimer(1, 500, NULL);}
12 if (KeyStruck == 'S' )
13 KillTimer(1);
14 pDoc->NoseTip.x = 100;
15 pDoc->NoseTip.y = 100;
16 pDoc->UpdateAllViews(NULL);
17 CView::OnKeyDown(nChar, nRepCnt, nFlags);
18 }
```

为第 02 行中作为参数接收的键盘输入 nChar。然后，KeyStruck 由第 07–16 行的一系列 if 语句处理。向上、向下、向右和向左箭头键由 ASCII 码 37–40 表示。如果按下箭头键，第 07–10 行会将 NoseTip 坐标在相应方向上更改 20 像素。第 17 行对 UpdateAllViews 的调用会在新位置重绘图像。

OnKeyDown 函数的第 11 行提供了移动图像的另一种选项。如果接收到的击键是“T”，则通过调用 MFC SetTimer 函数来初始化 Windows 计时器。第 11 行中 SetTimer 的参数将计时器编号“1”设置为每 500 毫秒发送一次计时器消息。SetTimer 函数的最后一个 NULL 参数激活标准默认计时器选项。有关更多详细信息，请参阅 Visual C++ Help。对于击键输入“S”，第 12 行的 if 语句调用 MFC 函数 KillTimer（参数为“1”）来关闭计时器编号一。然后，第 14 和 15 行将 NoseTip 重置为其原始 (100,100) 坐标值。按下 S 键后，第 17 行的 UpdateAllViews 将在原始位置重新显示我们的简单面部。

### 表 5.18 SimpleAnimateView.cpp 中的 OnTimer 清单

```
/* This is the listing of OnTimer */
void CSimpleAnimateView::OnTimer(UINT nIDEvent)
{
    // TODO: Add your message handler code here and/or call default
    CSimpleAnimateDoc* pDoc = GetDocument();
    pDoc->NoseTip.x+=20;
    pDoc->NoseTip.y+=10;
    pDoc->UpdateAllViews(NULL);
    CView::OnTimer(nIDEvent);
}
```

表 5.18 中列出的 OnTimer 函数在计时器滴答时更改 NoseTip 坐标值。OnTimer 函数在每个滴答时响应 Windows 计时器消息 (WM_TIMER)。它是通过使用“属性”窗口将消息处理程序函数添加到视图类而创建的。每当接收到计时器消息时，计时器编号会作为第 02 行所示的唯一 OnTimer 参数接收。此处我们只有一个活动计时器，因此无需测试事件（即计时器）编号。对于多个定时操作，检查计时器编号将是必要的。惯例上，第 05 行标识感兴趣的文档，然后第 06 和 07 行通过分别将 NoseTip 的 x 和 y 坐标递增 20 像素和 10 像素来创建动画移动。第 08 行调用 UpdateAllViews 函数，以在每个计时器滴答时重绘新定位的图像。

使用上述键盘控制，按下箭头键可以根据需要将面部在屏幕上前后和上下移动。如果按下 T，计时器激活会导致绘图以半秒间隔的增量在屏幕上横向和纵向移动。按定时间隔移动图像的原理是动画的基础，高质量动画围绕以足够快的速度生成良好图像以显得逼真这一原理展开。正如按下 T 会启动我们的简单动画一样，按下 S 会停止计时器并将绘图返回到其原始位置。顺便说一句，请注意，在启用键盘控制的同时，鼠标移动选项仍然保持活动状态，事实上，您会发现可以独立使用任一控制模式。

## 5.5 包含圆形

到目前为止，本章的示例一直专注于使用 MFC 函数 MoveTo 和 LineTo 绘制简单直线。当然，更通用的绘图操作在计算机图形程序中是常规执行的，本节的目的是提供对更复杂的绘图过程及能够处理不同形状的程序组织的一些了解。

我们的示例项目是 SimpleDrawCirc。要开发它，我们回到了第 5.2 节的原始 SimpleDraw 程序，然后添加了圆形绘制功能。您可以在文件夹 Chap55_SimpleDrawCirc 中找到此示例。它是使用应用程序向导以 MFC 标准样式创建的单文档项目。如果构建并执行该程序，您将能够像在原始 SimpleDraw 程序中一样绘制线条（左键单击绘制一条线，右键单击开始一条新线）。但是，现在按键盘上的 C 键会进入“圆形模式”，系统会提示您使用右键单击定义圆心，并使用左键单击指定半径并执行圆形绘制。一个简单的错误测试会拒绝在右键单击定位圆心之前进行的任何左键单击。您可以通过按键盘上的 L 键返回“线条模式”。线条和圆形都存储在文档类中，以便 OnDraw 根据需要刷新程序窗口。

### 5.5.1 绘制和存储圆形

本程序的基础是一个名为 DrawCirc 的自制圆形绘制函数。它使用中心位置和半径作为输入参数来绘制圆形。DrawCirc 是通过在“类视图”窗口中右键单击 CSimpleDrawCircView，然后使用“添加成员函数”向导，作为视图类的成员函数创建的。

![](img/38091df2d0fa8b61e4b8117934be7c84_191_0.png)

图 5.6 绘制圆形的一段

DrawCirc 可以从视图类中的任何位置直接调用以执行圆形绘制操作。顺便说一句，MFC 绘图函数 Ellipse 和 Arc 在 CDC 类中提供，可随时用于绘制圆形。我们在本示例中使用了自己的 DrawCirc 函数，以展示基于小段单独直线绘制曲线形状的过程细节。圆形绘制操作的几何如图 5.6 所示，该函数的清单如表 5.19 所示。所使用的绘图方法被称为“参数绘制”，因为我们使用圆角 Phi 作为参数来生成圆上点的坐标。对于 Phi 的每个值，我们确定 xp 和 yp 的相应像素坐标值，圆是通过将 Phi 从 0 递增到 2π 弧度（0 到 360 度）的一系列小直线绘制而成的。

在表 5.19 中，第 02 行的参数列表显示圆心位置为 CPoint 对象 Center，以及圆形半径 Radius。第 04 行获取设备上下文 aDC，第 05 行选择蓝色笔。Phi is

