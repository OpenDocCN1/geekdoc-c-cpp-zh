

```
CRect Rect;
m_Panel.GetWindowRect(&Rect);
CClientDC dc(this);
CBrush BlueBrush(RGB(0, 128, 192));
CBrush *pOldBrush = dc.SelectObject(&BlueBrush);
ScreenToClient(Rect);
dc.Rectangle(Rect);
dc.SelectObject(pOldBrush);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_429_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_429_1.png)

这次，即使对话框移动，GetWindowRect() 方法也返回相同的矩形。

如果位置和/或尺寸以客户端坐标给出，要将其转换为屏幕坐标，请调用 ScreenToClient() 方法。它的重载形式如下：

```
void ScreenToClient(LPPOINT lpPoint) const;
void ScreenToClient(LPRECT lprcPoint) const;
```

此方法的逻辑与 ClientToScreen() 方法相反。

## 实践学习：使用客户端和屏幕坐标

- 1. 几何应用程序应仍然保持打开。从资源视图选项卡打开 IDD_CIRCULAR 对话框
- 2. 在控件工具箱中，单击图片控件并在对话框左侧绘制一个矩形形状

![](img/8d750926e7c1e0d6ded8725292a4384d_430_0.png)

- 3. 将新控件的 ID 更改为 **IDC_SHP_CIRCULAR** 并为其添加名为 **m_ShapeCircular** 的控件变量

- 4. 访问 CCircular 类的 OnPaint 事件并按如下实现：

```
void CCircular::OnPaint()
{
    CPaintDC dc(this); // device context for painting
    // TODO: Add your message handler code here
    // Do not call CPropertyPage::OnPaint() for painting messages

    // The location and dimension variable for the control
    CRect ShapeRect;
    // Create a cream color brush
    CBrush BrushCream(RGB(255, 230, 205));
    // Create Brush brown brush
    CBrush BrushOrange(RGB(255, 128, 64));
    // Create a brown pen
    CPen PenBrown(PS_SOLID, 2, RGB(128, 0, 0));

    // Get the location and dimension of the control
    m_ShapeCircular.GetWindowRect(&ShapeRect);

    // Convert the location and dimensions to client coordinates
    ScreenToClient(&ShapeRect);

    // Select the cream brush to use
    CBrush *pOldBrush = dc.SelectObject(&BrushCream);
    // Paint the control's background to light blue
    dc.Rectangle(ShapeRect);

    // Select the brown pen to paint
    CPen *pOldPen = dc.SelectObject(&PenBrown);
    // Select an orange brush
    pOldBrush = dc.SelectObject(&BrushOrange);

    // Draw the circle
    dc.Ellipse(40, 30, 120, 110);
    // Draw the ellipse
    dc.Ellipse(20, 170, 140, 240);

    // Set the back mode to transparent for the text
    dc.SetBkMode(TRANSPARENT);
    // Display indicative labels
    dc.TextOut(60, 115, "Circle");
    dc.TextOut(55, 250, "Ellipse");

    // Dismisses the GDI objects and restore the originals
    dc.SelectObject(pOldBrush);
    dc.SelectObject(pOldPen);
}
```

- 5. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_431_0.png)

- 6. 关闭它并返回到 MSVC

## 14.2.4 窗口：其位置和尺寸

我们已回顾在设计时或运行时指定控件位置和尺寸的各种方法。一旦窗口或控件在屏幕或其受限的客户端区域中定位，它将保留这些属性，除非另有规定。在处理主窗口（如应用程序框架、对话框、属性表或向导）时，用户可以根据需要且如果可能的话在屏幕上移动它。这通常通过拖动标题栏来完成。

当用户抓住窗口的标题栏并开始拖动以移动它时，窗口会发送 WM_MOVING 消息，如第 4 课中所示。WM_MOVING 事件触发 OnMoving() 事件。此事件通常保持原样，因为它允许用户尽可能正常地使用应用程序。OnMoving() 事件的语法如下：

```
afx_msg void OnMoving(UINT nSide, LPRECT lpRect);
```

OnMoving() 事件在窗口移动期间触发。nSide 参数指定正在移动的窗口边。在窗口移动期间，此事件将其位置和尺寸作为 lpRect 成员变量的值返回。

如果你创建某种类型的窗口且不希望用户移动它，可以为 WM_MOVING 消息编写代码。在以下示例中，用户无法移动窗口，因为任何移动尝试都会恢复其位置和尺寸（如果你想在 MSVC 6 中为对话框编写 OnMoving 事件，可能需要手动声明和定义该事件，如下所示）：

```
class CTabDlg : public CDialog
{
// Construction
public:
    CTabDlg(CWnd* pParent = NULL); // standard constructor

...

// Implementation
protected:
    // Generated message map functions
    //{{AFX_MSG(CTabDlg)
    virtual BOOL OnInitDialog();
    afx_msg void OnMoving(UINT nSide, LPRECT lpRect);
    //}}AFX_MSG
    DECLARE_MESSAGE_MAP()
};

...

BEGIN_MESSAGE_MAP(CTabDlg, CDialog)
    //{{AFX_MSG_MAP(CTabDlg)
    ON_WM_MOVING()
    //}}AFX_MSG_MAP
END_MESSAGE_MAP()

...

void CTabDlg::OnMoving(UINT nSide, LPRECT lpRect)
{
    CRect CurRect;

    // Find out the location and the dimensions of the window
    GetWindowRect(&CurRect);

    // You ain't moving nothin'
    lpRect->left = CurRect.left;
    lpRect->top = CurRect.top;
    lpRect->right = CurRect.right;
    lpRect->bottom = CurRect.bottom;
}
```

要以编程方式移动窗口，请调用 CWnd::SetWindowPos() 方法。其语法如下：

```
BOOL SetWindowPos(const CWnd* pWndInsertAfter,
                    int x, int y, int cx, int cy, UINT nFlags);
```

pWndInsertAfter 参数用于指定将在 Z 顺序中位于调用此方法的窗口之上的窗口。如果你有其他窗口的类名或 CWnd 名称，请将其作为 pWndInsertAfter 参数传递。否则，此参数可以具有以下值之一：

| Value | Description |
| :--- | :--- |
| wndBottom | 此窗口将位于所有其他窗口之下，除非它已经位于底部。如果此窗口是最顶层窗口，则不再是。 |
| wndTop | 此窗口将位于所有其他窗口之上，除非它已经位于顶部 |
| wndTopMost | 此窗口将定位于所有其他窗口之上，仿佛它是使用 WS_EX_TOPMOST 扩展样式创建的。换句话说，即使其父窗口被置于其他窗口之下，此特定窗口仍保持在顶部。 |
| wndNoTopMost | 如果此窗口不是最顶层窗口，它将定位于所有其他窗口之上，但最顶层窗口除外。如果此窗口在调用此方法时是最顶层窗口，则不再是最顶层窗口。如果屏幕上有另一个最顶层窗口，则该窗口成为最顶层窗口，而此窗口将定位于其之下。 |

如果你不试图在 Z 顺序中重新定位窗口，请将此参数传递为 NULL 或为 nFlags 参数包含 SWP_NOZORDER 值。

nFlags 参数用于定义如何处理位置参数（x 和 y）和尺寸（cx 和 cy）。这些其他参数的作用如下：

| Argument | Description | 如果 nFlags 具有以下值，则忽略该参数 |
| :--- | :--- | :--- |
| x | 这指定父窗口左边框到此窗口左边框的新距离。这取决于窗口类型和父窗口类型。 | SWP_NOMOVE |
| y | 这指定窗口父窗口顶边框到此窗口顶边框的新距离。这取决于窗口类型和父窗口类型。 | SWP_NOMOVE |
| cx | 这是此窗口的新宽度 | SWP_NOSIZE |
| cy | 该参数是此窗口的新高度 | SWP_NOSIZE |

此外，nFlags 参数可以具有以下值之一，或将上述 nFlags 值之一与以下值组合：

| Value | Description |
| :--- | :--- |
| SWP_DRAWFRAME | 在窗口周围绘制边框 |
| SWP_FRAMECHANGED | 此值向窗口发送 WM_NCCALCSIZE 消息 |
| SWP_HIDEWINDOW | 隐藏此窗口 |
| SWP_NOACTIVATE | 如果 pWndInsertAfter 值指定窗口应重新定位并激活（在窗口要置于另一窗口之上时会这样做），此 |

