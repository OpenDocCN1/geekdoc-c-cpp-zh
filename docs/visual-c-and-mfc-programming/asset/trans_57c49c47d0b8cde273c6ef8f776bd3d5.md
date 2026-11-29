

```cpp
WndCls.hbrBackground, WndCls.hIcon);
Create(StrClass, StrWndName, WS_OVERLAPPEDWINDOW, rectDefault);
}
```

随时可以通过调用 CWnd::GetWindowRect() 方法来获取矩形的位置和大小。其语法为：

```cpp
void GetWindowRect(LPRECT lpRect) const;
```

要使用此方法，请将 RECT 或 CRect 变量作为 lpRect 传递给它。该方法返回窗口的矩形属性。示例如下：

```cpp
void CMainFrame::OnViewLocationandsize()
{
    // TODO: Add your command handler code here
    CRect Recto;
    GetWindowRect(&Recto);
    char Str[80];
    sprintf(Str, "The window rectangle is:\nLeft: %d\nTop: %d\n%d\nWidth: %d\nHeight: %d", Recto.left, Recto.top, Recto.Width(), Recto.Height());
    MessageBox(Str);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_299_0.png)

如果使用 AppWizard 创建了应用程序，它会为框架设置一个默认矩形（实际上，left 和 top 值是随机选择的）。无论是使用 CFrameWnd::Create() 方法还是 AppWizard 创建了框架，都可以从 PreCreateWindow() 事件重新定义其位置和大小。由于此事件在 CFrameWnd::Create 之后但在窗口显示之前被调用，因此其值会应用到窗口。CWnd::PreCreateWindow() 事件的语法为（此事件从 CWnd 继承，但 CFrameWnd 与任何其他需要它的类一样，会对其进行重写并提供与窗口框架相关的自身功能）：

```cpp
virtual BOOL PreCreateWindow(CREATESTRUCT& cs);
```

此事件以 CREATESTRUCT 对象作为参数。该结构定义如下：

```cpp
typedef struct tagCREATESTRUCT {
    LPVOID lpCreateParams;
    HANDLE hInstance;
    HMENU hMenu;
    HWND hwndParent;
    int      cy;
    int      cx;
    int      y;
    int      x;
    long     style;
    LPCSTR   lpszName;
    LPCSTR   lpszClass;
    DWORD    dwExStyle;
} CREATESTRUCT;
```

可以看到，该结构的成员变量与 Win32 的 CreateWindow() 和 CreateWindowEx() 函数的参数非常相似。其成员变量对应关系如下：

| CREATESTRUCT | CreateWindow 和 CreateWindowEx | 含义 |
|---|---|---|
| x | x | 从显示器左边框到窗口框架左边框的距离 |
| y | y | 从显示器顶边框到窗口框架顶边框的距离 |
| cx | nWidth | 从显示器左边框到窗口框架右边框的距离 |
| cy | nHeight | 从显示器顶边框到窗口框架底边框的距离 |

因此，在 **CFrameWnd::PreCreateWindow()** 事件中，为窗口的位置和大小分配所需值。在以下示例中，窗口的原始尺寸设置为 450x325（宽 x 高）：

```cpp
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
    if( !CFrameWnd::PreCreateWindow(cs) )
        return FALSE;

    // TODO: Modify the Window class or styles here by modifying
    //  the CREATESTRUCT cs
    cs.cx = 450;
    cs.cy = 325;

    return TRUE;
}
```

当然，也可以使用 **PreCreateWindow()** 事件来自定义窗口框架的外观。

创建普通窗口（即重叠窗口）后，它会显示标题栏、系统按钮和边框。如前所述，如果使用 AppWizard 创建了应用程序，窗口可能出现在随机位置，但你可以控制该位置。如果希望窗口位于屏幕中央，请调用 **CWnd::CenterWindow()** 方法。其语法为：

```cpp
void CenterWindow(CWnd* pAlternateOwner = NULL);
```

默认情况下，此方法会将调用者（调用它的窗口）定位在主窗口（也称为所有者）的中间。对于窗口的主框架，所有者将是显示器屏幕。只要窗口由另一个窗口拥有，编译器就可以找到它并相应地定位。因此，可以省略 pAlternateOwner 参数。

应该在创建窗口的事件中调用 CenterWindow() 方法。对于框架，这将是 OnCreate 事件。示例如下：

```cpp
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;
    // ...
    CenterWindow();
    return 0;
}
```

如果希望调用者相对于另一个窗口居中定位，请获取该窗口的句柄，并将其作为 pAlternateOwner 参数传递。

当窗口在屏幕上显示时，用户可以通过拖动其标题栏来更改其位置。这将更改其 **CREATESTRUCT::x** 或 rect::left 参数。如果不希望用户更改窗口的位置，可以采取的一种措施是阻止鼠标捕获（即获取所有权）标题栏。可以通过调用 Win32 **ReleaseCapture()** 函数来实现。其语法为：

```cpp
BOOL ReleaseCapture(VOID);
```

调用此函数时，访问它的事件将阻止鼠标捕获鼠标所定位的对象。尽管如此，如果函数成功，则返回 TRUE。如果因某种原因失败，则返回 FALSE。因为移动窗口时会发送 **WM_MOVE** 消息，因此可以使用它来调用此函数。示例如下：

```cpp
void CMainFrame::OnMove(int x, int y)
{
    CFrameWnd::OnMove(x, y);
    ReleaseCapture();
    // TODO: Add your message handler code here
}
```

要更改窗口的尺寸，用户可以单击并拖动其边框之一。假设你不希望用户更改窗口大小。如果删除系统按钮和/或系统菜单，用户仍然可以调整其大小。可采用的一种解决方案是在 **WM_SIZE** 事件上调用 **ReleaseCapture()** 函数。这样，每当用户抓住边框并开始拖动时，鼠标就会失去对边框的控制：

```cpp
void CMainFrame::OnSize(UINT nType, int cx, int cy)
{
    CFrameWnd::OnSize(nType, cx, cy);

    ReleaseCapture();
    // TODO: Add your message handler code here
}
```

用户更改窗口大小的另一种方式是将其最小化。如你肯定已经知道，要最小化窗口，用户单击系统最小化按钮 [icon]。如果随时想了解窗口是否已最小化，可以调用 **CWnd::IsIconic()** 方法。其语法为：

```cpp
BOOL IsIconic() const;
```

如果窗口已最小化，此方法返回 TRUE。否则返回 FALSE。

如果不希望用户能够最小化窗口，可以在创建窗口时省略 **WS_MINIMIZEBOX** 样式。

如果希望用户能够最大化窗口，请添加 **WS_MAXIMIZEBOX** 样式。具体做法如下：

```cpp
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
    const char *StrWndName = "Windows Fundamentals";

    ...

    const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
    WndCls.hbrBackground, WndCls.hIcon);

    Create(StrClass, StrWndName,
    WS_OVERLAPPED | WS_CAPTION |
    WS_SYSMENU | WS_THICKFRAME |
    WS_MAXIMIZEBOX, rectDefault);
}
```

- 7. 随时可以调用 **CWnd::IsZoomed()** 方法来查找窗口是否已最大化。其语法为：

```cpp
BOOL IsZoomed() const;
```

如果窗口已最大化，此方法返回 TRUE。否则返回 FALSE。

如果使用 AppWizard 创建了应用程序，则所有系统按钮都会添加到框架。如果要删除某个样式，请使用 **CFrameWnd::PreCreateWindow()** 事件。在以下示例中，框架上删除了系统最小化按钮：

```cpp
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
    if (!CFrameWnd::PreCreateWindow(cs))
        return FALSE;
    // TODO: Modify the Window class or styles here by modifying
    // the CREATESTRUCT cs

    cs.style &= ~WS_MINIMIZEBOX;

    return TRUE;
}
```

同样，可以删除系统最大化按钮。

如果允许使用系统按钮，用户可以随意最小化和最大化窗口。为此，除了系统按钮外，用户还可以双击窗口标题栏，或单击其最大化菜单项（可以从窗口的系统图标中单击，也可以在右键单击任务栏上的其按钮后单击）。当窗口最大化时，框架将调整大小以占据整个显示器区域，以左上角为原点。

当用户决定最大化窗口时，框架会发送 **WM_GETMINMAXINFO** 消息，其含义类似于“用户希望我最大化。我该怎么办？”。此消息会产生 **OnGetMinMaxInfo()** 事件。如果应用程序未给出任何特定指令，窗口将被最大化。如果希望在窗口正式最大化之前执行某些操作，可以拦截 **OnGetMinMaxInfo()** 事件。请记住，如果要防止窗口被最小化或最大化，应从其样式中删除最小化（**WS_MINIMIZEBOX**）或最大化（**WS_MAXIMIZEBOX**）按钮。

如果希望控制用户想要最大化时窗口可以具有的最小和/或最大尺寸，请在 **OnGetMinMaxInfo()** 事件中设置所需尺寸。其语法为：

```cpp
afx_msg void OnGetMinMaxInfo(MINMAXINFO FAR* lpMMI);
```

与窗口最大化尺寸相关的信息（包括其可以具有的最大尺寸）存储在名为 MINMAXINFO 的结构中。MINMAXINFO 结构定义如下：

```cpp
typedef struct tagMINMAXINFO {
    POINT ptReserved;
    POINT ptMaxSize;
    POINT ptMaxPosition;
    POINT ptMinTrackSize;
    POINT ptMaxTrackSize;
} MINMAXINFO;
```

**MINMAXINFO** 类型的变量会传递给 **OnGetMinMaxInfo()** 事件。

**ptReserved** 成员变量是保留的，从不使用。

**ptMaxSize** 值是最大宽度和最大高度。要指定此值，可以访问 **ptMaxSize** 点值的 x 成员变量并分配所需值。示例如下：

