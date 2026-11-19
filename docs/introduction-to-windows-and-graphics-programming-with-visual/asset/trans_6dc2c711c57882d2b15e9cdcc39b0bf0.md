

连续行。最后，第 13 行递增文档中的 NumLines。请记住，如果希望开始新行，右键单击将覆盖 FPoint 坐标。第 14 行由应用程序向导提供。

SimpleDraw 项目的最终结果是一个程序，它将鼠标单击创建的图像存储在文档类成员变量中。这些成员变量可用于在需要刷新窗口时进行重绘操作。CSimpleDrawView 的 OnDraw 函数获取文档变量的访问权限，并在 Windows 操作系统响应用户最大化、还原、调整大小等命令调用它时重绘图像。您可能已经注意到，文档成员变量 NumLines、FPoint 和 LPoint 不符合我们的成员变量命名约定。这些变量专门定义用于在文档类和视图类之间共享信息，并且显然是文档类的成员变量。为简化此情况，我们省略了成员变量名称的标准“m_”前缀。

但是，我们将继续使用前缀来标识仅在同一类的函数之间传递的成员变量——无论是在视图类内部还是在文档类内部。而且，当认为有助于清晰度时，我们肯定会插入“m_”前缀。

## 5.3 带橡皮筋效果的绘制

我们继续讨论基本鼠标绘图操作的编程方法，通过在绘图过程中添加橡皮筋效果来增强我们的简单绘图程序。橡皮筋效果是熟悉的策略：按住鼠标按钮绘制一条线，并观察线条随鼠标光标移动而延伸或收回。我们的橡皮筋项目是 SimpleDrawRBnd。它是一个带有 MFC 标准样式和默认设置的单文档项目。它位于 Chap53_SimpleDrawRBnd 中。如果您构建并执行此程序，您会发现它的行为与 SimpleDraw 非常相似，但带有橡皮筋功能。右键单击将开始一条新行。单击并按住左键将允许您在移动鼠标时看到线条。松开左键会将线条留在屏幕上。

文档成员变量 NumLines、FPoint 和 LPoint 与之前一样再次在此使用，OnDraw 函数的结构将在必要时重绘窗口内容。

在 SimpleDrawRBnd 项目中，文档类与 SimpleDraw 不变。视图类的函数 OnDraw 和 OnRightButtonDown 也与之前的 SimpleDraw 项目完全相同（表 5.6 和 5.7），此处不再赘述。CPen 类的变量 m_BluePen、CPoint 类的 m_OldPoint 以及 CString 变量 m_LeftDown 均已设为视图类 CSimpleDrawRBndView 的成员变量。这些变量在表 5.9 的视图类构造函数中初始化。我们已注释掉第 03 行和第 04 行中的默认初始化，并用第 07–10 行中的我们自己的初始化替换了它们。成员变量 m_OldPoint 用于橡皮筋操作，我们已在第 07 行和第 08 行将其坐标初始设置为 (0,0)。第 09 行将 m_LeftDown 初始化为 "No"。此变量用于跟踪左键状态。当然，第 10 行定义蓝色笔。

表 5.10 的函数 OnLButtonDown 是 Windows 消息 WM_LBUTTONDOWN 的处理程序。与之前一样，它是使用属性窗口添加到视图类中的。表 5.10 所示的代码已输入到 Visual C++ 编辑窗口中。当接收到左键单击时，OnLButtonDown 的第 05 行调用 GetDocument 函数以标识与窗口关联的文档。第 06 行

### 表 5.9 SimpleDrawRBndView.cpp 中的 CSimpleDrawRBndView 清单

| 行 | 代码 |
| :--- | :--- |
| 01 | /* This is the listing of CSimpleDrawRBndView */ |
| 02 | CSimpleDrawRBndView::CSimpleDrawRBndView() |
| 03 | // m_OldPoint(0) |
| 04 | // m_LeftDown(T("")) |
| 05 | { |
| 06 | // TODO: add construction code here |
| 07 | m_OldPoint.x=0; |
| 08 | m_OldPoint.y=0; |
| 09 | m_LeftDown = "No"; |
| 10 | m_BluePen.CreatePen(PS_SOLID,2,RGB(0,0,255)); |
| 11 | } |

### 表 5.10 SimpleDrawRBndView.cpp 中的 OnLButtonDown 清单

```
/* This is the listing of OnLButtonDown */
void CSimpleDrawRBndView::OnLButtonDown(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    CSimpleDrawRBndDoc* pDoc = GetDocument();
    m_LeftDown = "Yes";
    CClientDC aDC(this);
    aDC.SelectObject(&m_BluePen);
    int i = pDoc->NumLines();
    aDC.MoveTo(pDoc->FPoint[i]);
    aDC.LineTo(point);
    m_OldPoint = point;
    CView::OnLButtonDown(nFlags, point);
}
```

通过将成员变量 m_LeftDown 设置为 "Yes" 来记录左键已按下。第 07 行和第 08 行标识表示窗口的对象 aDC，并为在其中绘图选择 m_BluePen。在第 09 行，使用文档指针检索 NumLines 的当前值，第 10 行移动到此行上的第一个点，准备绘图。第 11 行绘制到当前光标位置的初始线。但是请注意，此当前点在第 12 行立即变为 m_OldPoint，以预料可能的橡皮筋操作。

当程序窗口中注意到鼠标移动时，将调用函数 OnMouseMove（通过属性窗口添加到视图类）来处理 Windows 消息 WM_MOUSEMOVE。此函数出现在表 5.11 的清单中。在第 05–07 行，标识文档指针并准备好 m_BluePen 以进行绘图。执行橡皮筋操作的基本策略是绘制一条背景色线以擦除先前鼠标光标位置的线，然后使用正确的颜色在新光标位置绘制一条新线。这可以通过定义两个笔并在操作之间交换它们来完成（在这种情况下，带有 RGB (255,255,255) 的 WhitePen 将有助于擦除）。但是，交换笔的替代方法是利用 CDC 成员函数

### 表 5.11 SimpleDrawRBndView.cpp 中的 OnMouseMove 清单

| 01 | /* This is the listing of OnMouseMove */ |
| 02 | void CSimpleDrawRBndView::OnMouseMove(UINT nFlags, CPoint point) |
| 03 | { |
| 04 | // TODO: Add your message handler code here and/or call default |
| 05 | CSimpleDrawRBndDoc* pDoc = GetDocument(); |
| 06 | CClientDC aDC(this); |
| 07 | aDC.SelectObject(&m_BluePen); |
| 08 | aDC.SetROP2(R2_NOTXORPEN); |
| 09 | if (m_LeftDown == "Yes") { |
| 10 | aDC.MoveTo(pDoc->FindPoint(pDoc->NumLines())); |
| 11 | aDC.LineTo(m_OldPoint); |
| 12 | aDC.MoveTo(pDoc->FindPoint(pDoc->NumLines())); |
| 13 | aDC.LineTo(pDoc->FindPoint(pDoc->NumLines())); |
| 14 | aDC.LineTo(point); |
| 15 | m_OldPoint = point; |
| 16 | } |
| 17 | CView::OnMouseMove(nFlags, point); |

旨在便于此类操作。SetROP2 函数控制“光栅操作”，即绘制到屏幕。您可以在 Visual C++ 帮助中查看其所有详细信息。默认情况下，绘图操作以光栅操作模式 R2_COPYPEN 执行。这意味着，当为绘图选择了笔颜色时，它将直接用于绘图操作。我们使用第 08 行来覆盖默认值以满足我们的橡皮筋需求，并将 R2_NOTXORPEN 指定为操作模式。这意味着每当在像素处进行绘图时，将执行“异或”逻辑操作。对于我们选择的蓝色笔，这意味着如果像素是白色，它将被着色为蓝色。如果像素已经是蓝色，它将被着色为白色以擦除它。以这种方式，现有线条会自动擦除，新线条会自动绘制。

第 10–13 行的绘图操作受第 09 行 if 语句的保护，仅在鼠标移动期间左键按下时才会执行。在第 10 行，笔移动到当前行上的第一个点。第 11 行然后绘制到 m_OldPoint 的线，并且因为

