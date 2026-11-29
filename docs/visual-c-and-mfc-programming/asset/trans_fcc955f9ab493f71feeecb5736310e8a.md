

屏幕。使用此坐标系，可以通过点到屏幕左上角的水平和垂直距离来定位任何点：

![](img/8d750926e7c1e0d6ded8725292a4384d_51_0.png)

图 30: 窗口原点示例

为管理此类距离，操作系统使用一个由水平和垂直距离表示的点。Win32 库提供一个名为 POINT 的结构，定义如下：

```
typedef struct tagPOINT {
    LONG x;
    LONG y;
} POINT;
```

x 成员变量是从屏幕左边框到该点的距离。y 变量表示从屏幕顶边框到该点的距离。

除了 Win32 的 POINT 结构外，Microsoft Foundation Class (MFC) 库还提供 CPoint 类。它提供与 POINT 结构相同的功能。作为 C++ 类，它添加了定位点所需的更多功能。

CPoint::CPoint() 默认构造函数可用于声明点变量而无需指定其位置。如果你知道点的 x 和 y 坐标，可以使用以下构造函数创建点：

```
CPoint(int X, int Y);
```

### 2.2.6 窗口大小

虽然点用于定位屏幕上的对象，但每个窗口都有大小。大小提供与对象相关的两个度量。对象的大小可以表示如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_52_0.png)

图 31: 窗口位置示例

对象的宽度（表示为 CX）是从其左边框到右边框的距离，以像素提供。

对象的高度（表示为 CY）是从其顶边框到底边框的距离，以像素给出。

为表示这些度量，Win32 库使用定义如下的 SIZE 结构：

```
typedef struct tagSIZE {
    int cx;
    int cy;
} SIZE;
```

除了 Win32 的 SIZE 结构外，MFC 还提供 CSize 类。该类与 SIZE 具有相同的功能，但添加了 C++ 类的特性。例如，它提供五个构造函数，允许你以任意方式创建大小变量。构造函数如下：

```
CSize();
CSize(int initCX, int initCY);
CSize(SIZE initSize);
CSize(POINT initPt);
CSize(DWORD dwSize);
```

默认构造函数允许你声明值尚不可用的 `CSize` 变量。接受两个参数的构造函数允许你提供宽度和高度来创建 `CSize` 变量。如果你想要另一个 `CSize` 或 `SIZE` 变量，可以使用 `CSize(SIZE initSize)` 构造函数将其值赋给你的变量。你可以使用 `POINT` 或 `CPoint` 变量的坐标来创建和初始化 `CSize` 变量。当我们研究鼠标效果时，将了解可以使用鼠标指针位置的坐标。这些坐标可以帮助你定义 `CSize` 变量。

除了构造函数，`CSize` 类还配备了不同的方法，可用于对 `CSize` 和 `SIZE` 对象执行各种操作。例如，你可以将两个大小相加以获得新大小。你还可以比较两个大小以了解它们是否相同。

### 2.2.7 窗口尺寸

当窗口显示时，可以根据其相对于显示器边框的位置在屏幕上识别它。窗口也可以通过其宽度和高度来识别。这些特性由 `Create()` 方法的 _rect_ 参数指定或控制。该参数是一个矩形，可以通过 Win32 `RECT` 结构或 MFC 的 `CRect` 类创建。首先，你必须了解 Microsoft Windows 如何表示矩形。

矩形是一个具有四条边或边框的几何图形：顶、右、底和左。窗口也被视为矩形。因此，它可以表示如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_54_0.png)

图 32: 窗口原点和位置示例

Microsoft Windows 将项目表示为一个坐标系，其原点 (0, 0) 位于屏幕左上角。其他所有内容都从该点定位。因此：

- 屏幕左边框到窗口左边框的距离表示左度量
- 屏幕顶边框到窗口顶边框的距离是顶度量。
- 屏幕左边框到窗口右边框的距离表示右度量
- 屏幕顶边框到窗口底边框的距离是底度量。

为表示这些距离，Win32 API 提供一个名为 RECT 的结构，定义如下：

```
typedef struct _RECT {
    LONG left;
    LONG top;
    LONG right;
    LONG bottom;
} RECT, *PRECT;
```

此结构可用于控制窗口在坐标系上的位置。它也可用于控制或指定窗口的尺寸。要使用它，请为每个成员变量指定一个自然数值，并将其变量作为 Create() 方法的 rect 参数传递。示例如下：

```
RECT Recto;
Recto.left = 100;
Recto.top = 120;
Recto.right = 620;
Recto.bottom = 540;
Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW, Recto);
```

除了 Win32 RECT 结构外，MFC 还提供了一种在窗口上表示矩形的替代方法。具体做法如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_55_0.png)

图 33: 窗口位置、原点和大小示例

除了左、顶、右和底度量外，窗口还以其宽度和高度而闻名。宽度是矩形从左到右边框的距离。高度是矩形从顶到底边框的距离。为识别所有这些度量，Microsoft Foundation Classes 库提供一个名为 CRect 的类。该类提供各种构造函数，用于以几乎任何方式表示矩形。CRect 类提供以下构造函数：

```
CRect();
CRect(int l, int t, int r, int b);
CRect(const RECT& srcRect);
CRect(LPCRECT lpSrcRect);
CRect(POINT point, SIZE size);
CRect(POINT topLeft, POINT bottomRight);
```

默认构造函数用于声明尺寸未知的 **CRect** 变量。另一方面，如果你知道矩形的左、顶、右和底度量（如 **RECT** 结构所示），可以使用它们来声明和初始化矩形。同样，你可以分配一个 **CRect**、一个 **RECT**、一个指向 **CRect** 的指针或一个指向 **RECT** 的变量来初始化 **CRect** 实例。

如果你不知道或不想指定窗口的位置和尺寸，可以将 rect 参数的值指定为 _rectDefault_。在这种情况下，编译器将使用其自身的内部值作为该参数。

### 实践学习：控制窗口大小

- 1. 要指定窗口的位置和大小，请按以下方式更改 MainFrm.cpp 文件：

```
CSimpleFrame::CSimpleFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
           CRect(120, 100, 700, 480));
}
```

- 2. 测试应用程序。查看窗口后，关闭它并返回到编程环境。

### 2.2.8 窗口父级

许多应用程序由不同的窗口组成，正如我们最终将学到的那样。当应用程序使用各种窗口时，这些对象中的大部分都依赖于某个特定窗口。它可能是创建的第一个窗口，也可能是你指定的另一个窗口。这样的窗口称为父窗口。所有其他窗口都直接或间接依赖于它。

如果你创建的窗口依赖于另一个窗口，可以指定它有一个父窗口。这是通过 **CFrameWnd::Create()** 方法的 _pParentWnd_ 参数完成的。如果窗口没有父窗口，请以 **NULL** 值传递该参数。

### 实践学习：指定窗口的父级

- 1. 要指定当前窗口没有父窗口，请按以下方式更改 Create() 方法：

```
CSimpleFrame::CSimpleFrame()
{
    // Create the window's frame
```

