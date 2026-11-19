

## 10.3.2 考虑鼠标单击

屏幕触摸已激活左键按下功能，光标位置如下：

point.x point.y
549 146

屏幕触摸已激活左键弹起功能，光标位置如下：

point.x point.y
549 146

图 10.6 由鼠标单击处理程序处理的单指触摸

在触摸屏出现之前，图形交互的公认方法是鼠标和鼠标单击。在我们的 MFC 程序中，我们如此习惯使用的左键单击会激活 OnLButtonDown 消息处理程序函数。它还将单击时的光标坐标传递给消息处理程序，以便程序进行适当管理。在触摸屏环境中，MFC 程序中的简单屏幕点击通常被视为左键鼠标单击。在为手势交互做好准备的程序中，用户的手势可以直接识别，手指点击可以作为默认鼠标单击处理，也可以根据需要重写。

我们的 GestureDetails 演示程序包含了左键按下和左键弹起消息处理程序，以说明鼠标单击情况。运行 GestureDetails 程序时，执行一些左键鼠标单击并进行一些简单的屏幕点击。单指屏幕点击通常会产生如图 10.6 所示的输出。在该图中，显示指示屏幕触摸已同时激活左键按下和左键弹起消息处理程序，并显示光标坐标。在此情况下，按下和弹起的光标坐标相同。当然，如果你执行鼠标左键单击，你将看到类似于图 10.6 的显示，只不过激活将被描述为由鼠标按钮单击引起，而不是屏幕触摸。

表 10.9 显示了 GestureDetails 的左键按下函数。在这里你可以看到（在第 6 行和第 7 行，以及第 09 行和第 10 行）针对屏幕触摸和“真”鼠标单击的两条不同消息。第 08 行的 if 语句根据 m_Info 的值在两种可能性之间做出决定。MFC 函数 GetMessageExtraInfo 在第 05 行用于设置 m_Info 的值。如第 08 行所示，m_Info = 0 的值对应于真正的鼠标单击。否则，m_Info 取非零值。第 12 行和第 13 行准备消息以指示鼠标单击的光标位置，第 14 行重绘窗口。如果你查看 GestureDetails 中的 OnLButtonUp 函数，你将看到与上述相同的代码结构，但在 OnLButtonDown 中获得的 m_Info 值是

```
01 /* This is a listing of OnLButtonDown */
02 void CGestureDetailsView::OnLButtonDown(UINT nFlags,CPoint point)
03 {
04 // TODO: Add your message handler code here and/or call default
05 m_Info = GetMessageExtraInfo();
06 m_Message1.Format(L"A screen TOUCH has activated the left button
07 DOWN function, here is the cursor position:");
08 if (m_Info == 0) {
09 m_Message1.Format(L"A mouse CLICK has activated the left button
10 DOWN function, here is the cursor position:");
11 }
12 m_Message2.Format(L" point.x point.y");
13 m_Message3.Format(L"%%8d %%8d", point.x, point.y);
14 RedrawWindow();
15 CView::OnLButtonDown(nFlags, point);
16 }
```

用于决策过程（m_Info 是视图类的成员变量）。

引入带有事件处理程序 OnGesturePan 的平移手势，当手指触摸产生“鼠标”移动时，可能会与 OnMouseMove 手势产生混淆。执行 GestureDetails 程序时，你可以探索两者之间的区别。在手指在屏幕上移动时，观察显示的消息。通常，大致垂直的手指移动会产生来自 OnGesturePan 的消息，而水平滑动会产生来自 OnMouseMove 的消息。你还应该注意，两指移动相当可靠地被检测为平移手势。当然，简单的手指点击将对应于图 10.6 中显示的直接鼠标单击信息。牢记这些指南有助于避免在为单指触摸编程时产生混淆。在项目文件夹 2_GestureDetails 中，你会发现探索 OnGesturePan 和 OnMouseMove 函数很有用，以查看它们的消息显示是如何编程的。

目前没有与右键鼠标单击直接等效的触摸手势。当然，通过提供 OnRButtonDown 函数，可以识别和处理真正的右键鼠标单击。但是，在触摸屏环境中，当需要右键按下等效项时，应识别特定手势并提供适当的编码，以便执行所需的程序操作。按压并点击手势可以作为右键单击等效项，使用其函数 OnGesturePressAndTap。两指点击也可作为右键单击的替代方案。

至此，我们已相当彻底地讨论了 GestureDetails 程序。每个手势处理程序函数都已包含在项目中，并带有消息显示，以在检测手势时显示手势参数。我们已介绍了 OnGestureRotate 和 OnGestureTwoFingerTap 以及 OnLButtonDown 函数的详细信息。其余函数的审查留给读者作为任务。你会发现消息创建非常相似。但是，我们确实注意到 OnGesturePan 的显示消息中包含了两个额外变量。计算变量“dx”和“dy”表示创建平移手势的手指移动动态。

## 10.4 在 SimpleAnimate 示例中使用手势

我们在第 10.1 节中使用 SimpleAnimate 面孔开始讨论手势。我们现在将继续回顾 SimpleAnimate 项目，开发我们在第 5.4 节中最初介绍的程序的手势版本。

考虑示例项目 Chap10_3_TouchSimpleAnimate。要开始讨论该程序，请单击 .sln 文件并将其加载到 Visual C++ 开发环境中。如果你生成并执行该项目，你应该会在启动显示中看到触摸屏公告，以及类似于图 10.7 的一些手势说明。如提示中所述，简单面孔将响应鼠标输入和触摸手势。当然，鼠标单击也将继续在菜单和工具栏上正常工作。当你开始做手势时，文本将不再显示，但简单图像将保留，你可以使用手势对其进行操作。通过几个手势，你应该能够创建图 10.8 所示的显示。如果需要，触摸（或单击）新建文档工具栏项将清除显示，初始化简单面孔并重复提示。

![](img/38091df2d0fa8b61e4b8117934be7c84_408_0.png)

图 10.7 TouchSimpleAnimate 的开机屏幕

我们现在将查看支持显示并允许各种手势生效的代码。当然，OnNewDocument 函数是程序的起点。此处未显示清单，但你可以在开发环境中通过几次单击找到它。对于 TouchSimpleAnimate，函数 OnNewDocument 与之前为 FirstGesture 项目（基于表 5.13 中的原始 SimpleAnimate）在表 10.1 中展示的形式非常相似。JustStarting 变量再次在 OnNewDocument 中初始化，并用于管理启动显示，如本项目的 OnDraw 函数（如表 10.10 所示）中所见。在 OnDraw 的第 07 行，测试 JustStarting 变量，如果为真，则调用 StartUpDisplay 函数。然后该函数启用

![](img/38091df2d0fa8b61e4b8117934be7c84_409_0.png)

图 10.8 几个手势后的简单面孔

## 表 10.10 TouchSimpleAnimateView.cpp 中的 OnDraw 清单

```
01 /* This is a listing of OnDraw */
02 void CTouchSimpleAnimateView::OnDraw(CDC* pDC)
03 {
04     CTouchSimpleAnimateDoc* pDoc = GetDocument();
05     ASSERT_VALID(pDoc); // if (pDoc) return;
06     // TODO: add draw code for native data here
07     if (pDoc->JustStarting == TRUE) StartUpDisplay();
08     pDoc->JustStarting = FALSE;
09     pDC->SelectObject(&m_BluePen);
10     pDC->TextOut(25, 25, m_Message);
11     m_Message = "";
12     CPoint RFPoint[100]; CPoint RLPoint[100];
13     RotateFunc(pDoc->Point, pDoc->LPoint, RFPoint, RLPoint,
14     pDoc->NumLines, m_RotAngle);
15     for (int i = 0; i < pDoc->NumLines; i++) {
16     int Fx = (int)(m_ZoomMult*RFPoint[i].x + pDoc->NoseTip.x);
17     int Fy = (int)(m_ZoomMult*RFPoint[i].y + pDoc->NoseTip.y);
18     int Lx = (int)(m_ZoomMult*RLPoint[i].x + pDoc->NoseTip.x);
19     int Ly = (int)(m_ZoomMult*RLPoint[i].y + pDoc->NoseTip.y);
20     pDC->MoveTo(Fx, Fy);
21     pDC->LineTo(Lx, Ly);
22 }
23 }
```

OnGestureRotate 函数并按照 GestureDetails 项目中表 10.6 的模式测试触摸屏输入的可用性。它生成初始提示以识别触摸屏可能性。然后，StartUpDisplay 函数中的附加代码将文本输出发送到屏幕，以在图 10.7 所示的 TouchSimpleAnimate 初始窗口中提供手势说明。

在表 10.10 中，执行 StartUpDisplay 后，第 08 行将 JustStarting 设置为 false，然后准备一支蓝色笔用于绘图。第 10 行和第 11 行管理在 OnMouseMove 或 OnGesturePan 中设置的消息变量，这将在第 10.4.3 节中讨论。第 12 行声明一组新的起始点和终止点，当 OnGestureRotate 函数变为活动状态时，这些点用于存储旋转后的图像。数组 RFPoint 将存储定义我们简单图像的线条的旋转后起始点。数组 RLPoint 将存储图像线条的旋转后终止点。然后，旋转函数 RotateFunc（参见表 10.11）被

