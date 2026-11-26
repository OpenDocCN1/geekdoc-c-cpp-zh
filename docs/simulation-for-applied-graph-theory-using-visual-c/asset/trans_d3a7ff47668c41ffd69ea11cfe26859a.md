

{
    case 1:
        color = RGB(10 * (i - 1), 10 * (i - 1), 10 * (i - 1));
        break; // bw monotone
    case 2:
        color = RGB(10 * (i - 1), 0, 0);
        break; // red monotone
    case 3:
        color = RGB(0, 10 * (i - 1), 0);
        break; // green monotone
    case 4:
        color = RGB(0, 0, 10 * (i - 1));
        break; // blue monotone
    case 5:
        color = RGB(10 * (i - 1), 10 * (i - 1), 0);
        break; // yellow monotone
    }
    home = CPoint(650 + (width + 10) * (j - 1), 50 + (height + 5) * (i - 1));
    rt = CRect(CPoint(home), CSize(width, height));
    dc.FillSolidRect(rt, color);
}
}

## 2.5 事件和事件处理程序

在面向对象编程中，*事件*被定义为运行时需要立即关注和响应的中断或发生的情况。对事件的响应是*事件处理程序*，它是一个函数。事件可以被视为一种中断，其中对计算机中特定任务的调用会立即执行。事件的一些明显示例包括鼠标左键单击、键盘按键、菜单中项目的选择以及推按钮单击。表 2.3 列出了 Windows 中一些最常见的事件。特别值得注意的是 ON_WM_PAINT()，它使用名为 OnPaint() 的默认函数触发主窗口中应用程序的初始显示。显示也通过由名为 Invalidate() 或 InvalidateRect() 的函数指定的中断进行更新。我们将在本书中几乎所有应用程序中遇到 ON_WM_PAINT()。

| 事件 | 描述 | 事件处理程序 |
| :--- | :--- | :--- |
| ON_WM_PAINT() | 主窗口显示 | OnPaint() |
| ON_WM_LBUTTONDOWN() | 鼠标左键单击 | OnLButtonDown() |
| ON_WM_LBUTTONDBLCLK() | 鼠标双击左键 | OnLButtonDblClk() |
| ON_WM_LBUTTONUP() | 鼠标左键释放 | OnLButtonUp() |
| ON_WM_RBUTTONDOWN() | 鼠标右键单击 | OnRButtonDown() |
| ON_WM_MOUSEMOVE() | 鼠标移动 | OnMouseMove() |
| ON_WM_KEYDOWN() | 键盘按键按下 | OnKeyDown() |
| ON_BN_CLICKED() | 单击 CButton 对象 | 由用户命名 |
| ON_COMMAND() | 菜单项激活 | 由用户命名 |

事件处理程序是一种特殊函数，相较于其他普通函数具有优势，因为它在其事件被调用时会立即激活。默认情况下，函数名称由 MFC 自动提供且不能更改，例如 ON_WM_PAINT() 对应的 OnPaint()。某些事件，例如 ON_BN_CLICKED()，要求事件处理程序的名称由用户提供。

在 MFC 中，提供了消息映射以检测运行时事件的发生。消息映射按照以下格式写在 cpp 文件中：

```
BEGIN_MESSAGE_MAP(ClassName, CFrameWnd)
<List of events, their ids and event handlers>
END_MESSAGE_MAP()
```

事件在头文件中按以下方式声明：

```
afx_msg void EventHandler;
```

图 2.17 中的示例说明了一个消息映射，该映射在名为 CCode2 的类中显示三个事件：窗口显示更新、按钮单击和鼠标左键单击。每个事件处理程序都必须声明为由 afx_msg 前置的 void 类型函数。上述示例的事件处理程序在头文件中声明如下：

```
afx_msg void OnPaint();
afx_msg void NewGraph();
afx_msg void OnButtonDown(UINT, CPoint);
```

从这个示例中，ON_WM_PAINT 通过调用其事件处理程序（默认函数 OnPaint()）来更新主窗口中的显示。第二个事件是 ON_BN_CLICKED()，当其 CButton 对象被鼠标单击时触发。在这种情况下，事件处理程序是 NewGraph()。第三个事件是 ON_WM_LBUTTONDOWN()，当 Windows 中的某个点被单击时激活。默认函数 OnButtonDown() 会立即被调用以在单击点执行操作。

![](img/a8606142bc4a7ea7790e3e66c279b754_46_0.png)

图 2.17 事件及其处理程序的映射。

![](img/a8606142bc4a7ea7790e3e66c279b754_47_0.png)

图 2.18 编辑框、静态框和按钮对象。

## 2.6 Windows 控件资源

Windows 的主要目标是提供用户友好且易于使用的界面，以实现用户与计算机之间的交互。这些界面表示为控件对象，可分为输入对象、输出对象和进程对象。可以通过各自的类使用现成的 MFC 函数来准备每个类别中的多个对象。出于数学建模和仿真目的，此处无需讨论所有资源。只有少数资源相关，足以制作出良好的仿真模型。

计算机内部发生三件事：数据和信息的输入、数据的处理以及结果的输出。输入包括编辑框、鼠标单击、计算机键盘上的按键以及外部文件。对于输出，一些常见设施包括主窗口上的文本和图形输出、静态框、列表视图窗口以及外部文件。Windows 中的进程通常由按钮单击和菜单触发。

图 2.18 显示了一个涉及简单除法计算器的应用程序的典型输出框。该计算器有两个用于输入的编辑框、一个用于输出的静态框以及一个用于触发过程的按钮。编辑框中的输入会在静态框中产生结果，该过程由推按钮触发。计算器的思路可以扩展到更复杂的应用程序，这些应用程序共享输入、处理和输出的共同机制。

### 2.6.1 编辑框

编辑框是 Windows 应用程序中输入对象最常见的形式。编辑框是一个矩形框，提供来自键盘的直接输入。它作为 CEdit 类的对象声明，并使用 Create() 函数创建。输入可以使用名为 GetWindowText() 的函数读取为 CString 对象。然后可以使用 _ttoi() 和 _tof() 将输入值转换为 int 或 double。编辑框使用 DestroyWindow() 销毁。

编辑框可以作为对象创建，其声明格式如下：

```
CEdit ObjectName;
```

编辑框通过将其对象与 Create() 关联来创建，格式如下：

```
ObjectName.Create(DisplayOptions, RectangularRegion, HostWindow, Id);
```

参照图 2.18，有两个名为 eA 和 eB 的编辑框。每个框的大小为 80×25。eA 的左上角位置在 (250,50)，而 eB 在 (250,250)。两个对象的 Id 都是整数变量 idc，其值通过递增一个单位来更改。

```cpp
CEdit eA, eB;
eA.Create(WS_CHILD | WS_VISIBLE | WS_BORDER,
          CRect(CPoint(250, 50), CSize(80, 25)), this, idc++);
eB.Create(WS_CHILD | WS_VISIBLE | WS_BORDER,
          CRect(CPoint(250, 250), CSize(80, 25)), this, idc++);
```

用户输入按照以下格式通过 GetWindowText() 收集为字符串：

```cpp
ObjectName.GetWindowText(string);
```

例如，eA 读取一个名为 s 的输入字符串。该字符串使用 _ttof() 函数转换为 double 值，并存储为名为 A 的变量。

```cpp
CString s;
eA.GetWindowText(s);
double A = _ttof(s);
```

### 2.6.2 静态框

静态框是显示输出的一种非常常见的方式。它由一个矩形空间组成，仅使用名为 SetWindowText() 的函数存储要显示的字符串。静态框的对象从 CStatic 类声明，并使用 Create() 创建。为了显示数据，int 和 double 类型的值需要使用 Format() 格式化为字符串。与所有其他 Windows 对象一样，静态框使用 DestroyWindow() 销毁。

静态框是从名为 CStatic 的类创建的。与编辑框一样，每个静态框通过控件 ID 进行标识，该 ID 可以在其创建函数中定义。静态框的全局声明在头文件中进行，如下所示：

```cpp
CStatic ObjectName;
```

随后在构造函数中按以下方式进行创建：

```cpp
ObjectName.Create(Title, DisplayOptions, RectangularRegion, HostWindow, Id);
```

默认情况下，静态框显示为带阴影的矩形。静态框的形状和样式可以通过 DisplayOptions 设置和修改。参照图 2.18 中的示例，以下语句创建名为 sC 的 CStatic 对象。

```cpp
sC.Create(L"", WS_CHILD | WS_VISIBLE | SS_SUNKEN | SS_CENTER,
          CRect(CPoint(250, 350), CSize(80, 25)), this, idc++);
```

字符串形式的数据可以使用 SetWindowText() 函数在静态框中显示，格式如下：

```cpp
ObjectName.SetWindowText(string);
```

