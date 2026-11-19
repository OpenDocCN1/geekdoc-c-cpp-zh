

![](img/38091df2d0fa8b61e4b8117934be7c84_276_0.png)

图 7.11 将 m_DialogHGrid 添加到 CGridSizeDialog 类

用于 SnapDraw 1.0 版中我们一直用于吸附到网格操作的网格间距。

在声明并初始化成员变量 m_HGrid 和 m_VGrid 后，我们可以查看表 7.1 列表中所示的 OnGridSize 函数的程序代码。在此代码中，第 05 行将 DialogWindow 声明为我们 CGridSizeDialog 类的一个对象。第 06 行和第 07 行创建 CString 对象“buffer”，并将其加载为与当前网格大小值 m_VGrid 对应的字符串。第 08 行随后将对话框 CString 变量 m_DialogVGrid 的值设置为与当前 m_VGrid 对应的值。同样，第 09 行和第 10 行将对话框中的 CString 对象 m_DialogHGrid 设置为与整数视图类变量 m_HGrid 对应的值。这样一来，Set Grid Size 对话框窗口中的两个组合框在打开对话框窗口时即被初始化。第 11 行的 if 语句为 DialogWindow 调用 DoModal 函数。当单击 OK 按钮时

### 表 7.1 SnapDrawView.cpp (Ver. 2.0) 中 OnGridSize 的列表

| 行号 | 代码 |
|------|------|
| 01 | /* This is the listing of OnGridSize */ |
| 02 | void CSnapDrawView::OnGridSize() |
| 03 | { |
| 04 | // // TODO: Add your command handler code here |
| 05 | CGridSizeDialog DialogWindow; |
| 06 | CString buffer; |
| 07 | buffer.Format(L"%d", m_VGrid); |
| 08 | DialogWindow.m_DialogVGrid = buffer; |
| 09 | buffer.Format(L"%d", m_HGrid); |
| 10 | DialogWindow.m_DialogHGrid = buffer; |
| 11 | if (DialogWindow.DoModal()==IDOK) |
| 12 | { |
| 13 | m_VGrid = _wtoi(DialogWindow.m_DialogVGrid); |
| 14 | m_HGrid = _wtoi(DialogWindow.m_DialogHGrid); |
| 15 | } |
| 16 | CSnapDrawDoc* pDoc = GetDocument(); |
| 17 | pDoc->UpdateAllViews(NULL); |
| 18 | } |

用户输入后，第 13 行和第 14 行将 m_VGrid 和 m_HGrid 重置为组合框中剩余的值。函数 _wtoi() 用于将 CString 对象转换为其整数值（宽字符字符串转整数）。最后，第 16 行和第 17 行更新文档的窗口。为了使 CGridSizeDialog 类可供 OnGridSize 函数使用，请确保已在 SnapDrawView.cpp 文件顶部附近添加了 #include "GridSizeDialog.h"。它应紧跟在其他 include 语句之后。

这是检查编程工作的好地方。你应该能够构建并执行你的修订版。这样做后，Grid Size 菜单栏项应已就位，如果你单击它，Set Grid Size 对话框窗口应出现，组合框条目的初始值为十。如果你输入不同的数字并单击 OK，你的网格大小暂时不会改变（我们尚未添加代码）。但是，如果你再次单击 Grid Size 菜单栏项，Set Grid Size 对话框窗口应重新出现，并包含组合框中更新后的值。

## 7.3.4 使用 m_VGrid 和 m_HGrid

我们现在已具备进行最终编程的所有条件，该编程将显示网格大小变化，并允许在可调网格大小下执行吸附到网格操作。像素网格当然是在 CSnapDrawView 类的 OnDraw 函数中显示的，如表 7.2 所示。此程序代码与之前在表 5.24 中显示的代码非常相似。第 07 行到第 11 行有一组嵌套的 for 循环用于显示像素。所需的唯一修改是通过引入 m_VGrid 和 m_HGrid 变量，将这些循环中的增量从固定值十更改。

除了为可调网格大小正确显示像素外，程序还必须“吸附”到新的像素位置。这需要更改 NearestGridPoint 成员函数，如表 7.3 所示。其形式与之前在表 5.26 中显示的相似。在此情况下，第 08 行到第 23 行又有一组嵌套的 for 循环，必须分别在第 08 行和第 10 行由 m_HGrid 和 m_VGrid 递增。此外，在

### 表 7.2 SnapDrawView.cpp (Ver. 2.0) 中 OnDraw 的列表

| 行号 | 代码 |
|------|------|
| 01 | /* This is the Listing of OnDraw */ |
| 02 | void CSnapDrawView::OnDraw(CDC* pDC) |
| 03 | { |
| 04 | CSnapDrawDoc* pDoc = GetDocument(); |
| 05 | ASSERT_VALID(pDoc); //(pDoc)return; |
| 06 | // TODO: add draw code for native data here |
| 07 | for (int xp=0;xp<1000; xp += m_HGrid) { |
| 08 | for (int yp=0;yp<800;yp += m_VGrid) { |
| 09 | pDC->SetPixel(xp,yp,0); |
| 10 | } |
| 11 | } |
| 12 | pDC->SelectObject(&m_BluePen); |
| 13 | for (int i=0; i < pDoc->NumLines; i++) { |
| 14 | pDC->MoveTo(pDoc->PPoint[i]); |
| 15 | pDC->LineTo(pDoc->LPoint[i]); |
| 16 | } |
| 17 | } |

### 表 7.3 SnapDrawView.cpp (Ver. 2.0) 中 NearestGridPoint 的列表

| 行号 | 代码 |
|------|------|
| 01 | /* This is the listing of NearestGridPoint */ |
| 02 | void CSnapDrawView::NearestGridPoint(CPoint *PtClickedPoint) |
| 03 | { |
| 04 | double SavSqDis = 1.0E06; |
| 05 | int SavX, SavY, dx, dy; |
| 06 | int PointX = PtClickedPoint->x; |
| 07 | int PointY = PtClickedPoint->y; |
| 08 | for (int xp=0;xp<1000;xp=xp+m_HGrid) |
| 09 | { |
| 10 | for(int yp=0;yp<800;yp=yp+m_VGrid) |
| 11 | { |
| 12 | dx = abs(xp - PointX); |
| 13 | dy = abs(yp - PointY); |
| 14 | if(dx < m_HGrid && dy < m_VGrid) { |
| 15 | double SqDis = dx*dx + dy*dy; |
| 16 | if(SqDis < SavSqDis) { |
| 17 | SavSqDis = SqDis; |
| 18 | SavX = xp; |
| 19 | SavY = yp; |
| 20 | } |
| 21 | } |
| 22 | } |
| 23 | } |
| 24 | PtClickedPoint->x = SavX; |
| 25 | PtClickedPoint->y = SavY; |
| 26 | } |

第 14 行的距离测试也需要按所示插入可调网格变量 m_HGrid 和 m_VGrid。对 OnDraw 和 NearestGridPoint 进行编程更改后，SnapDraw 的可调网格部分即可正常工作。但是，在构建和执行之前，你应再次访问资源视图窗口。在编辑窗口中显示菜单栏，并单击并拖动 Grid Size 菜单项，直到它位于 Window 和 Help 项内部。Window 和 Help 出现在菜单栏末尾是相当标准的。有了此更改，你即可构建并执行，以检查像素间距显示的调整，并检查带有可调间距的吸附到网格操作。图 7.12 显示了运行两个不同网格间距窗口的 SnapDraw 修订版。

![](img/38091df2d0fa8b61e4b8117934be7c84_280_0.png)

图 7.12 SnapDraw 中的网格大小调整

## 7.3.5 OnSize 函数

Microsoft Foundation 类库中内置的众多函数和消息为 Windows 环境中的绘图和成像提供了帮助。Windows 消息 WM_SIZE 是一个简单示例，可以很好地用于我们的 SnapDraw 程序。每当显示窗口时，此消息都会在程序中提供窗口尺寸。

在我们的 SnapDraw 程序的 OnDraw 函数（表 7.2）中，你可能已经注意到，像素网格始终在固定范围内绘制（x 最高 1000，y 最高 800）。同样，当 NearestGridPoint 函数（表 7.3）搜索最近网格点时，它也在相同的固定 x 和 y 值范围内运行。这些操作对小窗口和大窗口都一致，并且固定范围需要设置得足够大，以覆盖预期的最大窗口。在这种情况下，当实际显示小窗口时，会发生许多额外操作。可以通过识别窗口大小并仅考虑窗口内的像素范围来避免这些问题。此功能已包含在 SnapDraw 2.0 中。

在此 SnapDraw 修订版中使用可调像素范围的第一步是将 OnSize 函数设为 CSnapDrawView 类的成员。这是通过使用 CSnapDrawView 类的属性窗口和 WM_SIZE 消息来完成的，方式与我们在第 4 章和第 5 章中使用 WM_KEYDOWN、WM_LBUTTONDOWN、WM_MOUSEMOVE 等消息相同。在开发环境中打开当前的 SnapDraw 程序后，显示类视图窗口，右键单击属性。然后在属性窗口中单击消息，并在消息框中向下滚动到 WM_SIZE 以将其选中。单击其右侧，将 OnSize 消息处理程序函数添加到 CSnapDrawView 的成员列表中。

要使用 OnSize 函数，我们需要有表示窗口 x 和 y 尺寸的视图类成员变量。向 CSnapDrawView 类添加整数成员变量 m_XLimit 和 m_YLimit。然后，这些变量可以如表 7.4 所示在 OnSize 函数中使用。每当窗口即将显示时，OnSize 会执行，参数列表第 02 行中的变量 cx 和 cy 将接收以像素为单位的窗口 x 和 y 尺寸。然后，在 OnSize 的第 06 行和第 07 行中，视图类成员变量 m_XLimit 和 m_YLimit 将被设置为 cx 和 cy 的值。为了仅绘制足够填充当前窗口的像素，我们对表 7.2 的 OnDraw 函数进行了一些小更改。在 OnDraw 函数的第 07 行中，我们将 for 循环的 x 限制更改为 m_XLimit（之前为 1000），在第 08 行中，我们将 y 限制更改为 m_YLimit（之前为 800）。这样一来，像素网格的大小会改变以匹配当前窗口。同样，为了使最近网格点搜索保持在窗口范围内，我们更改表 7.3 的 NearestGridPoint 函数，在第 08 行和第 10 行使用 m_XLimit 和 m_YLimit 作为搜索的限制。做出这些更改后，表 7.2 和表 7.3 的列表即处于完成的 Version 2.0 形式。

在使用 SnapDraw 2.0 时，你可能会注意到在大窗口或小窗口中绘制像素网格的差异。由于大窗口中需要放置更多像素，你可能会注意到延迟

