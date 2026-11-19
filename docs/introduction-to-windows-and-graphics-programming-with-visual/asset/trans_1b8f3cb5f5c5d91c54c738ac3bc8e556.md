
直线易于绘制。还包含了删除线操作。它遵循第 6.1.4 节的模式，并使用事件处理程序 OnEditUndo，方式与表 6.1 中所示大致相同。在 TutorialLines 项目中，请注意工具栏按钮已通过资源视图放大，以便于触摸屏交互。“剪切”按钮激活删除线。在图 10.11 的右侧框中可能会看到一个小矩形。此标记用于指示下一次手指触摸时要绘制的线条的起点。

我们现在将通过关注其 OnDraw 函数和 OnTouchInput 来查看 TouchLines 的编程。在表 10.21 中，OnDraw 函数的第 08 行正在检查在 OnNewDocument 中初始化的 JustStarting 变量。沿用早先表 10.6 的思路，函数 StartUpDisplay 提供对触摸屏功能的检查以及一些简短提示。此外，它还调用 RegisterTouchWindow 函数以激活 OnTouchInput。OnDraw 中的第 10–12 行在窗口中放置了一组参考像素网格。网格的大小由在 OnSize 函数中设置的 m_SizeX 和 m_SizeY 确定。然后，像素网格用于吸附到网格过程

### 表 10.21 TouchLinesView.cpp 中的 OnDraw 清单

```
/* This is a listing of OnDraw */
void CTouchLinesView::OnDraw(CDC* pDC)
{
    CTouchLinesDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    if (!pDoc) return;
    // TODO: add draw code for native data here
    if (pDoc->JustStarting) StartUpDisplay();
    pDoc->JustStarting = false;
    for (int xp = 0; xp < m_SizeX; xp += 50) {
        for (int yp = 0; yp < m_SizeY; yp += 50) {
            pDC->SetPixel(xp, yp, 0);
        }
    }
    CPoint RectDraw = pDoc->FPtoDoc[pDoc->NumLines];
    pDC->Rectangle(RectDraw.x - 5, RectDraw.y - 5, RectDraw.x + 5,
                   RectDraw.y + 5);
    pDC->SelectObject(&m_BluePen);
    for (int i = 0; i < pDoc->NumLines; i++) {
        pDC->MoveTo(pDoc->FPoint[i]);
        pDC->LineTo(pDoc->LPoint[i]);
    }
}
```

由视图类函数 NearestGridPoint 支持。我们最初在第 5.6 节中这样做过，其中 NearestGridPoint 在表 5.26 中有描述。第 13–15 行绘制小矩形，用于表示下一次手指触摸时要绘制的线条的第一个点。

最后，第 16–19 行使用蓝色笔绘制存储的图像。

表 10.22 给出了 OnTouchInput 函数的清单。请注意，第 07 行立即将触摸输入更改为最近的网格点。第 08–12 行的 if 语句检查自上次触摸以来点是否已更改。如果是，则更新成员变量 m_TouchPoint 并将 Change 设置为“是”。如果这是第二次手指触摸（用于按压和轻触），则 nInputsCount = 2 且第 11 行将 New 设置为“是”以指示新线的开始。如果 Change 为“是”且 New 为“否”，

### 表 10.22 TouchLinesView.cpp 中的 OnTouchInput 清单

```
/* This is a listing of OnTouchInput */
BOOL CTouchLinesView::OnTouchInput(CPoint pt, int nInputNumber,
        int nInputsCount, PTOUCHINPUT pInput)
{
    CString Change, New;
    Change = "no"; New = "no";
    NearestGridPoint(&pt);
    if (pt == m_TouchPoint) {
        m_TouchPoint = pt;
        Change = "yes";
        if ((nInputsCount > 1) New = "yes";
    }
    CTouchLinesDoc* pDoc = GetDocument();
    if ((Change == "yes") && (New == "no")) {
        pDoc->FPoint[pDoc->NumLines] = m_TouchPoint;
        pDoc->LPoint[pDoc->NumLines] = m_TouchPoint;
        pDoc->NumLines++;
        pDoc->SaveNumLines = pDoc->NumLines;
    }
    pDoc->SaveNumLines = pDoc->NumLines;
    if ((Change == "yes") && (New == "yes")) {
        pDoc->NumLines = pDoc->SaveNumLines - 1;
        pDoc->LPoint[pDoc->NumLines] = pDoc->FPoint[pDoc->NumLines];
    }
    RedrawWindow();
    return true;
}
```

第 14 行的 if 语句允许将一行添加到文档中的线数据库，并递增行数。if 语句末尾的第 18 行保存绘图中的当前行数。第 20–23 行通过删除最后绘制的行并为新行更新 FPline 来启动新行（当 New = “是”时）。请注意，这种方法允许一条额外的线在显示上短暂出现，直到接收到第二次手指触摸（即“轻触”）。还应指出，检查是否发生点更改（第 08 行）和引入 SaveNumLines 变量（第 18 行）的步骤是必要的，因为每当手指触摸存在时，OnTouchInput 函数都会快速循环。OnTouchInput 不像事件处理程序那样只循环一次，而是在触摸发生期间一直执行。最后，当然，第 24 行的 RedrawWindow 保持对绘制图像的持续更新。

### 10.6.2 使用 Scribble 绘制连续曲线

Chap10_Scribble 项目说明了使用 OnTouchInput 函数绘制连续线条的过程。构建并执行该项目将允许您简单地在其窗口中绘制或书写。图 10.12 中显示了其在平板格式中的示例。可通过使用 W+ 或 W– 工具栏按钮调整笔宽。“剪切”按钮将逐行执行删除。

与本书中的大多数项目一样，Scribble 是作为单文档 MFC 项目创建的。不过，它经过了修改，通过考虑 MFC 应用程序向导的“用户界面功能”，使其具有更友好的平板外观。在“用户界面功能”页面上，我们删除了“主框架样式”下的大多数复选标记，仅保留“最大化”和“系统菜单”为选中状态。在该页面右侧，我们保留了默认的经典菜单和经典工具栏项目。我们所做的额外调整是增大工具栏按钮的大小。经过这些调整，程序以最大化形式启动。其窗口填满屏幕，更突出的工具栏按钮使其更易于触摸。

![](img/38091df2d0fa8b61e4b8117934be7c84_429_0.png)

图 10.12 在平板环境中运行的 Scribble 项目

探索 Scribble 项目的第一步是考虑表 10.23 中的 OnDraw 函数。第 07 行测试文档类的 JustStarting 变量，并在适当时运行 StartUpDisplay 函数。启动函数测试触摸功能并运行 RegisterTouchWindow 函数以及其他初始化。它还为程序显示一些操作说明。第 08 行更新 JustStarting 变量。第 09–11 行在下一条要绘制的线条的第一个点处绘制一个小的简单矩形，以向用户提供一些指导。最后，第 12–15 行在 OnDraw 函数每次执行时绘制文档中存储的线条图像。应指出，数组 FPoint 和 LPoint 的大小已从早期的绘制示例中大幅增加，以容纳构成单个曲线和草书或印刷字母的短线条。

### 表 10.23 ScribbleView.cpp 中的 OnDraw 清单

```
01 /* This is a listing of OnDraw */
02 void CScribbleView::OnDraw(CDC* pDC) {
03 CScribbleDoc* pDoc = GetDocument();
04 ASSERT_VALID(pDoc);
05 if (!pDoc) return;
06 // TODO: add draw code for native data here
07 if (pDoc->JustStarting) StartUpDisplay();
08 pDoc->JustStarting = false;
09 CPoint RectDraw = pDoc->FPtoDoc[pDoc->NumLines];
10 pDC->Rectangle(RectDraw.x - 5, RectDraw.y - 5, RectDraw.x + 5,
11 RectDraw.y + 5);
12 pDC->SelectObject(&m_BluePen);
13 for (int i = 0; i < pDoc->NumLines; i++) {
14 pDC->MoveTo(pDoc->FPoint[i]); pDC->LineTo(pDoc->LPoint[i]);
15 }
16 }
```

此 Scribble 项目中的关键函数是表 10.24 中所示的 OnTouchInput 函数。该函数有多种用途。它接收单个触摸输入，并确定该触摸是否表示

新行的开始或前一行的延续。如果适当，它还会绘制一条连续线，并继续开始一条新行，在需要时刷新完整的绘制线条图像。在表 10.24 中，在处理触摸输入时，第 05–07 行通过获取文档指针来准备存储数据，并通过获取客户端设备上下文并选择蓝色笔来准备绘制线条。然后，第 08–11 行初始化一些用于决定对触摸输入做出适当响应的变量。如果触摸（或触摸的移动）表示屏幕上的新点，则第 12–20 行生效。第 12 行专门将当前触摸点与上次触摸点进行比较。如果正在处理更改的点，则第 14–18 行会考虑更改是否表示 BigChange。第 19 行随后更新成员变量 m_LastPoint。

OnTouchInput 函数的下一部分通过绘制到新点的线条来处理不是重大更改的情况。如果更改是重大更改，则会重绘当前图像并确定下一行的第一个点。第 22–27 行处理小更改情况。第 23 和 24 行将 LPoint 和下一个 FPoint 的坐标更新为触摸点的值。第 25 行绘制一条线到当前
