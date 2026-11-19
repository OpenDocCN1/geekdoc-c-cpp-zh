

## 表 5.27 SimpleDrawSnapDoc.cpp 中 Serialize 的清单

```
01 /* This is the listing of Serialize */
02 void CSimpleDrawSnapDoc::Serialize(CArchive& ar)
03 {
04 if (ar.IsStoring()) {
05 // TODO: add storing code here
06 ar<<NumLines;
07 for (int i = 0; i < NumLines; i++) {
08 ar<<FPoint[i]<<LPoint[i];
09 }
10 }
11 else {
12 // TODO: add loading code here
13 ar>>NumLines;
14 for (int i = 0; i <= NumLines; i++) {
15 ar>>FPoint[i]>>LPoint[i];
16 }
17 }
18 }
```

表 5.27 中第 05 行 TODO 指令下的第 06–09 行是向文件写入的代码。第 06 行将 NumLines 变量发送到存档，以指示文件中将出现多少个条目。然后，第 07–09 行的 for 循环将每行的 FPoint 和 LPoint 数组条目写入存档。请注意，归档过程支持 CPoint 类，因此在每个阶段只需写入点对象，而无需写入单独的坐标值。在第 12 行的 TODO 指令之后，第 13–16 行描述了从文件读取的过程。首先写入文件的项目是 NumLines，因此第 13 行首先将其读回。然后，此 NumLines 值在第 14–16 行的 for 循环中用于读回每行的 FPoint 和 LPoint 坐标。Serialize 函数执行后，文档视图会自动重新绘制。

现在你应该运行此程序，绘制几幅图，将它们保存为文件并放置在不同的目录中。检索文件，在图中添加更多内容并再次保存。在图 5.8 中，你可以看到一个使用 SimpleDrawSnap 制作的“Widgets”示例图。请注意，程序的窗口标题现在会自动包含文件名。

顺便说一句，如果你希望在退出 SimpleDrawSnap 时看到“保存提醒”消息，请输入以下单行代码：

```
pDoc->SetModifiedFlag();
```

将其放在你的 OnLButtonDown 函数中的某个位置。添加此代码后，每当你在程序中单击鼠标左键时，SetModifiedFlag 就会提醒已进行修改，如果你尝试在不保存的情况下退出程序，将出现保存文件的提醒。

## 5.7 打印全尺寸图纸

到目前为止，我们一直不关心打印文档，并且在所有图形操作中都使用“像素”单位。这些是 Windows 编程中的默认图形单位，并指

![](img/38091df2d0fa8b61e4b8117934be7c84_203_0.png)

图 5.8 SimpleDrawSnap 显示的 Widgets 文件

直接指向执行显示操作的绘图或绘图设备的分辨率。这通常是计算机显示器或打印机。如果你尝试打印我们的某个图形程序，或者只是尝试对我们的某个程序执行“文件 > 打印预览”，你会在图形屏幕上看到一个非常小的图像。这是因为打印机的像素间距是高分辨率的，与标准计算机显示器相比，绘制了许多“每英寸像素”。当然，你始终可以使用典型键盘上的 Alt+PrintScreen 将窗口图像复制到剪贴板，然后将图像粘贴到文档中，从而制作标准窗口显示的有用打印输出。这些“打印屏幕”图像非常通用，打印效果相当不错，并提供了一种简单实用的方式来捕获你的图形成果（本书中的大多数图形都是以这种方式插入的）。

然而，直接从图形程序制作准确且全尺寸打印输出的关键是利用 Windows 中可用的替代“映射模式”。我们一直使用的默认映射模式是 MM_TEXT，替代模式包括 MM_LOENGLISH、MM_HIENGLISH、MM_LOMETRIC 和 MM_HIMETRIC。这些映射模式中使用的单位称为“逻辑单位”。在我们一直使用的 MM_TEXT 模式中，逻辑单位的大小为一个像素。同样，例如，MM_LOENGLISH 中的逻辑单位大小为 0.01 英寸，MM_LOMETRIC 中的逻辑单位大小为 0.10 毫米。“设备单位”始终以像素为单位。

本节的示例程序是 SimpleDrawPrint，它位于文件夹 Chap57_SimpleDrawPrint 中。在开始遵循本节的编程策略之前，你可能需要构建并运行 SimpleDrawPrint。请注意，该程序带有滚动条和粗像素网格。如果你使用“文件 > 打印设置”为程序选择“横向”方向，你会注意到滚动布局合理地覆盖了显示的网格范围。使用鼠标右键和左键在该图中绘制的线条将吸附到网格，而“文件 > 打印预览”或“文件 > 打印”将生成全页尺寸的图像。

现在让我们看看如何实现这一点。首先，SimpleDrawPrint 程序几乎是第 5.6 节中描述的 SimpleDrawSnap 程序的副本

### 表 5.28 SimpleDrawPrintView.cpp 中 OnInitialUpdate 的清单

```
/* This is the listing of OnInitialUpdate*/
void CSimpleDrawPrintView::OnInitialUpdate()
{
    CScrollView::OnInitialUpdate();
    // TODO: calculate the total size of this view
    CSize TotalSize;
    TotalSize.cx = 1100;
    TotalSize.cy = 850;
    int XBorder = 0;   int YBorder = 25;
    int Reduction = 100;
    m_UpperLeft.x = XBorder;
    m_UpperLeft.y = YBorder;
    m_LowerRight.x = XBorder + TotalSize.cx - Reduction;
    m_LowerRight.y = YBorder + (TotalSize.cy - Reduction);
    SetScrollSizes(MM_LOENGLISH, TotalSize);
}
```

但它是为了利用滚动和 MM_LOENGLISH 映射模式而创建的。当 SimpleDrawPrint 作为新项目创建时，它被设置为带有 MFC 标准样式和所有默认设置的单文档应用程序，但“生成的类”下有一个调整。在这里，生成的类 CSimpleDrawPrintView 的基类被设置为 CScrollView，而不是默认的 CView。此更改激活了程序窗口中的滚动功能。它还会自动插入一个名为 OnInitialUpdate 的视图类函数。当视图首次激活时，会调用此函数。在我们的情况中，它用于设置视图的滚动参数，我们还将其用作设置吸附到网格显示的像素范围的便捷位置。

SimpleDrawPrint 的 OnInitialUpdate 函数清单如表 5.28 所示。此函数中的关键语句在第 15 行，其中 CScrollView 类的 SetScrollSizes 函数用于设置程序窗口的滚动条件。第 15 行的第一个输入参数设置映射模式，第二个输入 TotalSize 设置滚动视图的大小。TotalSize 在第 06 行声明为 MFC 提供的 CSize 类的对象。CSize 类与 CPoint 类非常相似，但其成员变量 cx 和 cy 用于定义二维大小。TotalSize 的 cx 和 cy 值在第 07 行和第 08 行分别设置为 1100（对应 11 英寸）和 850（对应 8.5 英寸）。这样，当在第 15 行使用时，TotalSize 表示一个（美国）标准尺寸页面，定位为横向方向。两个视图类成员变量 m_UpperLeft 和 m_LowerRight 是 CPoint 对象，定义在第 11–14 行（注意 y 约定现在为正“向上”）。它们定位并调整程序吸附到网格操作的范围，以便它可以适当地覆盖页面。整数变量 XBorder、YBorder 和 Reduction（在第 09 行和第 10 行设置）用于控制范围调整，以便从点 m_UpperLeft 到点 m_LowerRight 的像素网格可以合理地适应页面。

### 5.7.1 执行坐标更改

随着映射模式从 MM_TEXT 更改为 MM_LOENGLISH，坐标约定已更改。MM_TEXT 的原始坐标约定（原点在窗口左上角，x 轴正向向右，y 轴正向向下）移动到

### 表 5.29 SimpleDrawPrintView.cpp 中 OnDraw 的清单

```
01 /* This is the listing of OnDraw */
02 void CSimpleDrawPrintView::OnDraw(CDC* pDC)
03 {
04 CSimpleDrawPrintDoc* pDoc = GetDocument();
05 ASSERT_VALID(pDoc); if (!pDoc) return;
06 // TODO: add draw code for native data here
07 for (int xp = m_UpperLeft.x; xp <= m_LowerRight.x; xp += 50) {
08 for (int yp = m_UpperLeft.y; yp >= m_LowerRight.y; yp -= 50) {
09 pDC->SetPixel(xp, yp, 0);
10 }
11 }
12 pDC->SelectObject(&m_BluePen);
13 for (int i = 0; i < pDoc->NumLines; i++) {
14 pDC->MoveTo(pDoc->FPoint[i]);
15 pDC->LineTo(pDoc->LPoint[i]);
16 }
17 }
```

