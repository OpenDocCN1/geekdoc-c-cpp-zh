

```
WNDPROC lpfnWndProc;
int cbClsExtra;
int cbWndExtra;
HINSTANCE hInstance;
HICON hIcon;
HCURSOR hCursor;
HBRUSH hbrBackground;
LPCTSTR lpszMenuName;
LPCTSTR lpszClassName;
WNDCLASS, *PWNDCLASS;
```

如果你正在创建 MFC 应用程序，可以在框架构造函数中声明一个 **WNDCLASS** 变量。示例如下：

```
#include <afxwin.h>

// The application class
class CExerciseApp : public CWinApp
{
    public:
        // Used to instantiate the application
        BOOL InitInstance();
};

// The class that displays the application's window
// and gives it "physical" presence (Real Estate)
class CMainFrame : public CFrameWnd
{
    public:
        // The window class will be created in this constructor
        CMainFrame();
};

CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
}

BOOL CExerciseApp::InitInstance()
{
    // Initialize the main window object
    m_pMainWnd = new CMainFrame();

    // Hoping everything is fine, return TRUE
    return TRUE;
}

// The global application object
CExerciseApp theApp;
```

声明 **WNDCLASS** 变量后，编译器会为其分配一定的内存空间，就像对待其他所有变量一样。如果你认为需要的内存超过已分配的量，请将额外字节数赋给 cbClsExtra 成员变量。否则，编译器会将该变量初始化为 0。如果你不需要为 **WNDCLASS** 变量分配额外内存，请用 0 初始化此成员。如果你正在创建 MFC 应用程序，可以省略对 cbClsExtra 成员变量的初始化。否则，可以按如下方式操作：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.cbClsExtra = 0;
}
```

如前所述，创建应用程序相当于为其创建一个实例。要向 WinMain() 函数表明你想为应用程序创建一个实例（即将其作为资源提供），请将 WinMain() 的 hInstance 参数赋给你的 WNDCLASS 变量。如前所述，要获取应用程序的实例，可以调用 AfxGetInstanceHandle()。你可以使用该函数的返回值来初始化 WNDCLASS 对象的 hInstance 成员变量：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.cbClsExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
}
```

如果你省略此操作，框架将使用应用程序的主实例对其进行初始化。因此，你无需初始化 WNDCLASS::hInstance 变量。

当应用程序已启动并在屏幕上显示时（即已创建应用程序的实例），操作系统会为该应用程序分配一定的内存空间供其使用。如果你认为应用程序的实例需要的内存超过此量，可以请求为其分配额外的内存字节。否则，可以让操作系统处理此实例内存问题，并将 cbWndExtra 成员变量初始化为 0。对于 MFC 应用程序，如果你想指定应用程序实例所需的额外内存量，请以同样的方式赋予所需的数值：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.cbClsExtra = 0;
    WndCls.cbWndExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
}
```

style 成员变量指定应用于窗口类的主要操作。实际可用的样式是常量值。例如，如果用户移动窗口或更改其大小，你需要重绘窗口以恢复其先前的特征。要水平重绘窗口，可以应用 CS_HREDRAW。同样，要垂直重绘窗口，可以应用 CS_VREDRAW。

样式使用按位或运算符（|）组合。CS_HREDRAW 和 CS_VREDRAW 样式可以组合并赋给 style 成员变量，如下所示：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.style = CS_VREDRAW | CS_HREDRAW;
    WndCls.cbClsExtra = 0;
    WndCls.cbWndExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
}
```

在应用程序运行期间，其控件会定期接收来自用户的指令。当用户单击鼠标按钮或按下键盘按键时就会发生这种情况。这些操作会产生消息，必须将这些消息发送到操作系统以执行某些操作。由于随时可能出现各种不同原因的消息，因此消息会在一个名为窗口过程的全局函数指针中进行处理。要定义此行为，可以创建一个函数指针，也称为回调函数。在这种情况下，函数必须返回一个专门用于窗口过程的 32 位值，称为 LRESULT。函数名称不重要，但必须携带一些使消息相关且完整的必需信息。对于 Win32 应用程序，消息必须提供以下四项信息：

- 发送消息的控件：你在程序中需要的每个对象，就像计算机中的一切一样，都必须有一个名称。操作系统需要此名称来识别每个对象，出于任何原因。Microsoft Windows 上的对象被标识为句柄。对于 Win32 控件，句柄称为 HWND
- 消息类型：发送消息的对象必须让操作系统知道它正在发送什么消息。正如我们在“消息”第 4 课中所见，针对不同情况有各种类型的消息。尽管如此，为了稍微简化问题，我们了解到每条消息都是一个带有特定名称的常量正自然数（unsigned int）。消息标识符作为 UINT 传递
- 附加项：由于消息类型众多，你必须提供两项额外信息来帮助处理消息。这两项取决于消息类型，不同消息类型可能不同。第一个附加项是一个 32 位类型（unsigned int），标识为 WPARAM。第二个附加项是一个 32 位值类型（long），标识为 LPARAM。请记住，对于不同的消息，这两项可能是不同的东西。对于 Win32 应用程序，消息可以在如下定义的函数中传递：

```
LRESULT CALLBACK WindowProcedure(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam);
```

对于 Win32 应用程序，hWnd 参数是必需的，因为它指定了哪个 Windows 控件发送了消息。对于 MFC 应用程序，管理控件的类知道是哪个控件发送了消息，这意味着你不需要指定窗口句柄。因此，窗口过程将按如下方式声明，省略 HWND 对象，因为它由发送消息的窗口指定：

```
virtual LRESULT WindowProcedure(UINT message, WPARAM wParam, LPARAM lParam);
```

为了处理消息，并且由于消息可能非常多，窗口过程通常使用 switch 控制语句列出所有必要的消息并逐一处理（其中一些消息是我们在第 4 课中回顾过的）。处理完一条消息后，其 case 必须返回一个值，指示消息是否成功处理以及处理方式。

无论你处理多少条消息，仍会有一些你未处理的消息。这可能是因为它们未被发送，尽管它们是应用程序中使用的 Windows 控件的一部分。如果你没有处理某些消息，你应该/必须让操作系统接管并处理它们。这样做是因为操作系统了解所有消息，并为每条消息都有默认行为或处理方式。因此，你应该/必须返回一个值以使此发生。返回的值通常放在 switch 条件的 default 分支中，并且只需是 DefWindowProc() 函数。对于 Win32 应用程序，其语法如下：

```
LRESULT DefWindowProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam);
```

对于 MFC 应用程序，此函数使用的语法如下：

```
virtual LRESULT DefWindowProc(UINT message, WPARAM wParam, LPARAM lParam);
```

此函数返回给 Windows，表示“有些消息我无法处理。随你如何处理它们”。操作系统将简单地对它们应用默认处理。DefWindowProc() 函数返回的值应与传递给过程的值相同。

你可以处理的最基本消息是确保用户在使用后可以关闭窗口。这可以通过名为 PostQuitMessage() 的函数来完成。其语法如下：

```
VOID PostQuitMessage(int nExitCode);
```

此函数接受一个参数，即 LPARAM 参数的值。要关闭窗口，可以将参数传递为 WM_QUIT。

窗口过程的名称必须赋给 WNDCLASS 变量的 lpfnWndProc 成员变量。

由于我们使用 MFC 以可视化方式构建应用程序，通常不需要定义窗口过程来处理 Windows 消息，除非你使用的控件缺少你认为相关的消息。本书中我们将使用的 Windows 控件具有适用其需要提供的最常规行为的消息和通知。如果你不处理控件的所有消息（这大多数情况下都会发生），则其默认行为是 AfxWndProc 过程的一部分。因此，你可以简单地将其赋给 WNDCLASS 变量的 lpfnWndProc 成员变量：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.style         = CS_VREDRAW | CS_HREDRAW;
    WndCls.lpfnWndProc   = AfxWndProc;
    WndCls.cbClsExtra    = 0;
    WndCls.cbWndExtra    = 0;
}
```

