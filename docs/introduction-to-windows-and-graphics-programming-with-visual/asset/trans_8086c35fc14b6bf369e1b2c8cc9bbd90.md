

![](img/38091df2d0fa8b61e4b8117934be7c84_400_0.png)

图 10.5 GestureDetails 的示例输出

记录为光标位置。GestureDetails 项目会响应鼠标单击和手指触摸，显示鼠标按钮信息和鼠标光标位置。如果你进行几次鼠标单击，结果将在 GestureDetails 显示中表示出来。在此程序中，单指触摸也会产生鼠标响应，但也可能激活平移手势。我们将在下文讨论更多这些细节。但首先，我们将考虑 GestureDetails 项目的结构。

## 10.3.1 GestureDetails 的编程

本项目的重点是显示 Microsoft Foundation Classes 中手势函数所提供的触摸屏输入详细信息。我们通过在每个手势函数中放置“消息”来显示这些详细信息，然后 OnDraw 函数在程序窗口中显示这些消息，以说明当前活动手势关联的参数值。表 10.5 显示了 GestureDetails 项目的 OnDraw 函数。首先添加的代码位于第 07 行，其中测试文档类中的 JustStarting 变量，以便执行 StartUpDisplay 函数（将在下文讨论）。这提供启动信息，类似于之前的 FirstGesture 项目，并执行一些所需的初始化。然后 OnDraw 的第 09–14 行输出消息（以 CString 成员变量的形式），这些消息来自手势处理程序函数以及左键按下和左键弹起的消息处理程序。第 15 和 16 行的最终代码会清除一些仅在需要时才应出现的消息。

### 表 10.5 GestureDetailsView.cpp 中的 OnDraw 清单

| 01 | /* This is a listing of OnDraw */ |
| 02 | void CGestureDetailsView::OnDraw(CDC* pDC) |
| 03 | { |
| 04 | CGestureDetailsDoc* pDoc = GetDocument(); ASSERT_VALID(pDoc); |
| 05 | if (!pDoc) return; |
| 06 | // TODO: add draw code for native data here |
| 07 | if (pDoc->JustStarting == TRUE) StartUpDisplay(); |
| 08 | pDoc->JustStarting = FALSE; |
| 09 | pDC->TextOut(25, 75, m_Message1); |
| 10 | pDC->TextOut(100, 125, m_Message2); |
| 11 | pDC->TextOut(100, 150, m_Message3); |
| 12 | pDC->TextOutW(25, 200, m_MessageUp1); |
| 13 | pDC->TextOut(100, 250, m_MessageUp2); |
| 14 | pDC->TextOut(100, 275, m_MessageUp3); |
| 15 | m_MessageUp1.Format("m_MessageUp1 = %s", m_MessageUp1); |
| 16 | m_MessageUp2 = m_MessageUp1; m_MessageUp3 = m_MessageUp1; |
| 17 | } |

StartUpDisplay 函数如表 10.6 所示。该函数的核心是在第 08 行使用 GetSystemMetrics 函数来测试触摸输入的可用性，第 09–18 行显示触摸输入测试的结果。然而，StartUpDisplay 另一项非常重要的任务是启用旋转手势的操作。旋转手势是唯一需要启用操作的手势。其他手势默认已启用并处于活动状态（只要视图类中已准备好相应的手势处理函数）。

### 表 10.6 GestureDetailsView.cpp 中的 StartUpDisplay 清单

| 01 | /* This is a listing of StartUpDisplay */ |
| 02 | void CGestureDetailsView::StartUpDisplay() |
| 03 | { |
| 04 | CGestureConfig FixRotate; |
| 05 | FixRotate.EnableRotate(); |
| 06 | SetGestureConfig(&FixRotate); |
| 07 | CClientDC aDC(this); CString Buffer; |
| 08 | int nInputs = GetSystemMetrics(SM_MAXIMUMTOUCHES); |
| 09 | if (nInputs == 0) { |
| 10 | Buffer.Format(L"Start up info."); aDC.TextOut(25, 20, Buffer); |
| 11 | Buffer.Format(L"Touch input not available."); aDC.TextOut(25, 40, Buffer); |
| 12 | } |
| 13 | if (nInputs > 0) { |
| 14 | Buffer.Format(L"Start up info."); aDC.TextOut(25, 20, Buffer); |
| 15 | Buffer.Format(L"Touch input available..."); aDC.TextOut(25, 40, Buffer); |
| 16 | Buffer.Format(L"The screen will accept up to %d touch points.", nInputs); |
| 17 | aDC.TextOut(25, 60, Buffer); |
| 18 | } |
| 19 | m_Message1.Format(L""); |
| 20 | m_Message2 = m_Message1; m_Message3 = m_Message1; |
| 21 | } |

表 10.6 中的第 04–06 行激活旋转手势。第 04 行声明一个名为 FixRotate 的 CGestureConfig 类对象。第 05 行随后使用 EnableRotate 函数适当设置 FixRotate，然后在第 06 行调用 SetGestureConfig 函数以实际启用旋转手势。必须完成此启用序列，OnGestureRotate 处理程序函数才能运行。该序列可以放在任何合适的位置，包括 OnDraw，但仅在程序开始运行时执行一次即可。表 10.6 中 StartUpDisplay 的最后几行确保在显示启动触摸屏消息时，不会出现不必要的信息。

或许手势函数中最简单的是双指轻触。它由 OnGestureTwoFingerTap 函数实现，当然是由两根手指轻触屏幕触发的。传递给该函数的参数仅仅是两根手指之间中点的坐标。该函数在接收到轻触时仅执行一次，如预期，轻触的结果由放置在 OnGestureTwoFingerTap 函数中的代码控制。表 10.7 显示了 GestureDetails 示例中该函数的代码。在此示例中，该函数创建三条由 OnDraw 写入的消息。第 04–06 行填充 CString 成员变量。变量 m_Message 指示已接收到轻触。然后 m_Message2 为包含在 m_Message3 中的 ptCenter（像素）轻触坐标提供标签。第 07 行重绘窗口，第 08 行在执行后返回 true。当然，在实际程序中，此函数会执行某些有用的操作，通常是应用 ptCenter 坐标的值。

### 表 10.7 GestureDetailsView.cpp 中的 OnGestureTwoFingerTap 清单

| 01 | /* This is the listing of OnGestureTwoFingerTap */ |
| 02 | BOOL CGestureDetailsView::OnGestureTwoFingerTap(CPoint ptCenter) |
| 03 | { |
| 04 | m_Message1.Format(L"Two Finger Tap, here are the argument values:"); |
| 05 | m_Message2.Format(L"ptCenter.x ptCenter.y:"); |
| 06 | m_Message3.Format(L"%d %d", ptCenter.x, ptCenter.y); |
| 07 | RedrawWindow(); |
| 08 | return TRUE; |
| 09 | } |

OnGestureTwoFingerTap 函数是一个手势函数，仅在轻触事件发生时执行一次。接收到轻触时，它被触发并执行其代码。OnGesturePressAndTap 函数的过程也是如此，该函数在一根手指按住屏幕且第二根手指执行轻触时执行。该函数仅为该事件执行一次，并使按下点的坐标（ptPress）以及从按下点的距离可用。在此示例中，我们只是创建消息来显示该信息，但通常数据将可用于程序功能。

其他手势函数 OnGestureZoom、OnGestureRotate 和 OnGesturePan 都源于不是单一事件但具有一定连续性的触摸行为。这些函数不仅执行一次，而是只要手势行为持续就会继续执行。我们在第 10.1 节的 FirstGesture 示例中演示了 OnGestureZoom 函数的操作。你可以在运行的 GestureDetails 程序中通过执行缩放或捏合行为并观察显示的字母数值来查看其参数的行为。请注意，在手势生效期间，数据会持续变化。

表 10.8 显示了持续变化手势的代码示例。只要已启用旋转手势，每当检测到旋转，OnGestureRotate 函数就会在动作持续期间反复执行。在应用程序中，手势位置和旋转角度可用于旋转图像或场景。在此示例中，我们仅显示手势定义的参数——旋转中心点和弧度制的旋转角度。在表 10.8 中，第 04 行生成“rotate”处于活动状态的消息，第 05 行的消息标记要写入的参数值。第 06 行随后输出中心点的坐标和当前旋转角度。在执行程序并执行旋转时，请注意随手指旋转而显示的旋转角度的行为。手势开始时，旋转角度从零开始。在移动过程中，它会增加或减少，并跟踪相对于最初检测到手势的位置的旋转。

### 表 10.8 GestureDetailsView.cpp 中的 OnGestureRotate 清单

| 01 | /* This is a listing of OnGestureRotate */ |
| 02 | BOOL CGestureDetailsView::OnGestureRotate(CPoint ptCenter, double dblAngle) |
| 03 | { |
| 04 | m_Message1.Format(L"Now in Rotate Mode, here are the argument values:"); |
| 05 | m_Message2.Format(L"ptCenter.x ptCenter.y dblAngle:"); |
| 06 | m_Message3.Format(L"%8d %8d %8.2lf", ptCenter.x, ptCenter.y, dblAngle); |
| 07 | RedrawWindow(); |
| 08 | |
| 09 | return TRUE; |

