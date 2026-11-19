

第11章。第08–10行收集当前窗口矩形的屏幕位置以及可用触点数量的信息。第12–20行随后以带标签的格式输出这些信息。我们关心窗口位置是因为来自 pInputs 的原始坐标值是屏幕（而非窗口）坐标。第21–36行显示并标记从 OnTouchInputs 函数获得的成员变量数据。第21行和第22行输出当前活动触点数 m_NumTouches。第27–30行的 for 循环直接从 OnTouchInputs 显示触点编号和原始坐标值。这些显示的值明显以百分之一为单位，并参考屏幕。第31–36行通过除以 100 并将参考坐标从屏幕左上角移到当前窗口左上角来处理 m_TouchArray。

表10.18中 OnDraw 第37行的最后一行代码设置了一个定时器。相应的 OnTimer 函数只是将 m_NumTouches 设置为零并重绘窗口。在发生屏幕触摸时，OnDraw 由 OnTouchInputs 的循环反复执行。这会反复更新窗口图像。当屏幕触摸移除时，OnTouchInputs 不会执行，最后的触摸信息将保留在窗口中，除非将其清除。当 SetTimer(1,250, NULL) 在 OnDraw 结束时生效，OnTimer 函数将在最后一次触摸后 250 毫秒执行。这将刷新显示，并将 m_NumTouches 设置为零。当然，当 OnTouchInputs 在存在屏幕触摸的情况下循环时，OnDraw 会被反复调用，第37行只是在每个周期继续重置定时器，直到最后一次触摸被移除。在程序运行期间仔细观察项目窗口（图10.9），将显示在屏幕触摸结束时清除输出的短暂延迟。

## 10.5.2 考虑 OnTouchInput 函数

上一节介绍了使用直接触摸函数进行触摸屏交互的可能性。我们特别详细讨论了 OnTouchInputs 函数。通过调用 RegisterTouchWindow 提供的替代函数是 OnTouchInput。该函数的操作方式与第10.5.1节的 OnTouchInputs 函数非常相似。然而，它一次只关注一个触点，并且管理起来相对容易一些。我们准备了 Chap105_TouchPoint 示例项目来演示其操作。构建并执行此项目并进行几次屏幕触摸后，将得到类似于图10.10的窗口。在此情况下，显示指示正在接收四个手指触摸。还会显示将最近触摸指定为编号“3”，以及其以像素为单位的窗口坐标（当然，编号“0”将是第一个触摸）。在最后接收到的触点处绘制一个带有像素的小方块。

![](img/38091df2d0fa8b61e4b8117934be7c84_422_0.png)

图10.10 带有四个触点的 TouchPoint 显示

我们现在可以从包含虚函数 OnTouchInput 清单的表10.19开始，考虑 TouchPoint 项目的编程。它以与添加 OnGesture 函数（例如第10.2节）相同的方式，使用“添加函数”添加到视图类中。表10.19的函数声明（第2行和第3行）显示 pt 中的当前点坐标、最新点的输入编号 nInputNumber、当前输入数 nInputsCount 以及最新点 pInput 的 PTOUCHPOINT 数据结构。pt 中的坐标是相对于窗口原点的像素。pInput 中的坐标是以像素百分之一为单位，并相对于

表10.19 TouchPointView.cpp 中的 OnTouchInput 清单

```
/* This is a listing of OnTouchInput */
BOOL CTouchPointView::OnTouchInput(CPoint pt, int nInputNumber,
int nNumsCount, PTOUCHINPUT pInput)
{
    m_InNum = nInputNumber;
    m_InCount = nNumsCount;
    m_TouchPoint = pt;
    RedrawWindow();
    return true;
}
```

display screen origin. 我们添加到此函数的代码（第05–07行）只是在接收触摸期间的 OnTouchInput 循环中，使用成员变量 m_InNum、m_InCount 和 m_TouchPoint 来捕获相应的函数参数。当然，第08行会在检测到触摸时持续重绘窗口。

表10.20显示了 OnDraw 函数，它维护触摸屏结果的显示。OnDraw 的第07行激活 RegisterTouchWindow。然后第08–12行获取并显示触摸屏功能。在第13–15行，显示当前输入数，同时提醒 OnTouchInput 中的参数名。只要当前触摸输入正在循环 OnTouchInput 函数，第16行的 if 语句就会执行。这样，第17–24行将显示最后接收到的触点的编号和坐标值。第25–28行在最后触点处显示一个像素，并在其周围显示一个小方块。第29行的 SetTimer 函数允许 OnDraw 函数在手指触摸移除后重置。OnTimer 函数只是将 m_InCount 设置为零并重绘窗口，以便清除触摸屏文本。我们保留了像素和方块，以便可以看到最后释放的手指触摸。

Table 10.20 Listing of OnDraw from TouchPointView.cpp

```
01 void CTouchPointView::OnDraw(CDC* pDC)
02 {
03 CTouchPointDoc* pDoc = GetDocument();
04 ASSERT_VALID(pDoc);
05 if (!pDoc) return;
06 // TODO: add draw code for native data here
07 RegisterTouchWindow();
08 int nInputs;
09 nInputs = GetSystemMetrics(SM_MAXIMUMTOUCHES);
10 CString Buffer;
11 Buffer.Format(L"Touch input available with %d touch points. ", nInputs);
12 pDC->TextOut(10, 25, Buffer);
13 Buffer.Format(L"Receiving %d touch input(s) " nInputsCount),
14 m_InCount);
15 pDC->TextOut(100, 75, Buffer);
16 if (m_InCount > 0) {
17 Buffer.Format(L"Last touch received designated as \' %d\"
18 (nInputNumber", m_InNum);
19 pDC->TextOut(100, 125, Buffer);
20 Buffer.Format(L"Pixel Coordinates of last touch point in window (pt)");
21 pDC->TextOut(100, 150, Buffer);
22 Buffer.Format(L"%d, %d", m_TouchPoint.x, m_TouchPoint.y);
23 pDC->TextOut(100, 175, Buffer);
24 }
25 CPoint RectPoint = m_TouchPoint;
26 pDC->Rectangle(RectPoint.x - 5, RectPoint.y - 5, RectPoint.x + 5,
27 RectPoint.y + 5);
28 pDC->SetPixel(RectPoint, 0);
29 SetTimer(1, 250, NULL);
30 }
```

## 10.6 使用 OnTouchInput 的绘图示例

我们预计本书的大多数读者会发现 OnGesture 函数方法是管理触摸屏输入最便捷的方式。出于这个原因，我们将手势函数作为第11章的重点。然而，RegisterTouchWindow 策略对某些应用可能具有吸引力，因此我们在此包含两个使用 OnTouchInput 函数的绘图程序示例。第一个示例应该让人想起第5章中介绍的绘图项目。相比之下，第二个示例采用旨在方便平板应用的格式。它允许绘制连续曲线以及草书形状。

### 10.6.1 使用触摸屏进行线条绘制

Chap106_TouchLines 中包含的示例项目是一个触摸屏绘图项目（图10.11）。它基于使用 OnTouchInput 函数来检测和响应屏幕触摸。在此情况下，我们未提供鼠标单击交互，并且在显示窗口内，程序只响应屏幕触摸。然而，菜单栏和工具栏仍将对鼠标输入做出反应。图10.11 显示了带有示例绘图的 TouchLines 窗口。程序提供启动信息以指示触摸屏操作的可用性，并提供一些说明——特别是指示手指触摸将绘制一条线，而按压并轻触将开始一条新线。这类似于我们在第5–7章的原始绘图程序中使用的左键单击/右键单击方法。TouchLines 程序还包括以50单位间隔排列的像素数组和一个吸附到网格的操作，以便

![](img/38091df2d0fa8b61e4b8117934be7c84_425_0.png)

图10.11 TouchLines 项目窗口

