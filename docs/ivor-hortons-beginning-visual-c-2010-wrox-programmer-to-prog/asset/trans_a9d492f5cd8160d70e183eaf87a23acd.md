

(续)

| ID | 描述 |
|---|---|
| WM_MOUSEMOVE | 鼠标已移动。 |
| WM_CLOSE | 窗口或应用程序应关闭。 |
| WM_DESTROY | 窗口正在被销毁。 |
| WM_QUIT | 程序应终止。 |

GetMessage() 函数始终返回 TRUE，除非消息为 WM_QUIT 以结束程序，此时返回值为 FALSE，或者发生错误，此时返回值为 -1。因此，while 循环将持续运行，直到生成退出消息以关闭应用程序，或出现错误条件。无论哪种情况，您都需要通过在 return 语句中将 wParam 值传回 Windows 来结束程序。

> 除了 WM 之外，还有其他前缀用于发送给非普通窗口类型的消息。

调用 GetMessage() 时的第二个参数是您要获取其消息的窗口句柄。此参数可用于分别获取不同窗口的消息。如果此参数为 0（如本例所示），GetMessage() 将检索应用程序的所有消息。无论应用程序有多少个窗口，这都是检索其所有消息的简便方法。这也是最安全的方法，因为您可以确定获取应用程序的所有消息。例如，当您的 Windows 程序用户关闭应用程序窗口时，窗口会在生成 WM_QUIT 消息之前关闭。因此，如果您仅通过向 GetMessage() 函数指定窗口句柄来检索消息，则无法检索 WM_QUIT 消息，您的程序将无法正常终止。

传递给 GetMessage() 的最后两个参数是整数，用于保存您要从队列中检索的消息 ID 的最小值和最大值。这样可以选择性地检索消息。范围通常由符号常量指定。例如，使用 WM_MOUSEFIRST 和 WM_MOUSELAST 作为这两个参数将仅选择鼠标消息。如果两个参数均为零（如本例所示），则检索所有消息。

## 多任务处理

如果队列中没有消息，GetMessage() 函数不会返回到您的程序。Windows 允许执行权转移到另一个应用程序，只有当队列中出现消息时，您才会从调用 GetMessage() 获得返回值。这种机制在旧版 Windows 中实现多个应用程序运行方面至关重要，被称为协作式多任务处理，因为它取决于并发应用程序不时放弃对处理器的控制。您的程序调用 GetMessage() 后，除非有针对您程序的消息，否则会执行另一个应用程序，且只有在另一个应用程序释放处理器时，您的程序才会再次获得执行机会（例如，当该应用程序调用 GetMessage() 且其队列中没有消息时），但这并非唯一可能性。

在当前版本的 Windows 中，操作系统可以在一段时间后中断应用程序，并将控制权转移到另一个应用程序。这种机制称为抢占式多任务处理，因为应用程序可能随时被中断。然而，在使用抢占式多任务处理时，您仍必须像以前一样在 WinMain() 中使用 GetMessage() 编程消息循环，并在长时间运行的计算中不时将处理器控制权交还给 Windows（这通常通过 PeekMessage() API 函数完成）。如果不这样做，当需要重绘应用程序窗口时，您的应用程序可能无法响应消息。这可能与您的应用程序完全无关——例如，当另一个应用程序的重叠窗口关闭时。

图 12-3 说明了 GetMessage() 函数的概念操作。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_866_0.png)

在 while 循环中，第一个函数调用 TranslateMessage() 请求 Windows 为键盘相关消息执行一些转换工作。然后，调用 DispatchMessage() 函数会导致 Windows 分发消息，换句话说，就是调用您程序中的 WindowProc() 函数来处理消息。DispatchMessage() 的返回要等到 WindowProc() 完成消息处理后才会发生。WM_QUIT 消息表示程序应结束，因此这会导致 FALSE 返回给应用程序，从而停止消息循环。

## 完整的 WinMain() 函数

您已经了解了需要放入 WinMain() 函数的所有部分。现在，您可以将它们组装成一个完整的函数：

![](img/cd2ccde59e96c04ece6f9813fb59cffa_867_0.png)

```
// Listing OFWIN_1
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
    LPSTR lpCmdLine, int nCmdShow)
{
    WNDCLASSEX WindowClass; // Structure to hold our window's attributes
    static LPCSTR szAppName = L"OFWin"; // Define window class name
    HINSTANCE hWnd; // Window handle
    MSG msg; // Windows message structure
    WindowClass.cbSize = sizeof(WNDCLASSEX); // Set structure size
    // Redraw the window if the size changes
    WindowClass.style = CS_HREDRAW | CS_VREDRAW;
    // Define the message handling function
    WindowClass.lpfnWndProc = WindowProc;
    WindowClass.cbClsExtra = 0; // No extra bytes after the window class
    WindowClass.cbWndExtra = 0; // structure or the window instance
    WindowClass.hInstance = hInstance; // Application instance handle
    // Set default application icon
    WindowClass.hIcon = LoadIcon(NULL, IDI_APPLICATION);
    // Set window cursor to be the standard arrow
    WindowClass.hCursor = LoadCursor(NULL, IDC_ARROW);
    // Set gray brush for background color
    WindowClass.hbrBackground = static_cast<HBRUSH>(GetStockObject(GRAY_BRUSH));
    WindowClass.lpszMenuName = 0; // No menu
    WindowClass.lpszClassName = szAppName; // Set class name
    WindowClass.hIconSm = 0; // Default small icon
    // Now register our window class
    RegisterClassEx(&WindowClass);
}

// Now we can create the window

hWnd = CreateWindow(
        szAppName,         // the window class name
        L"A Basic Window the Hard Way", // The window title
        WS_OVERLAPPEDWINDOW, // Window style as overlapped
        CW_USEDEFAULT,     // default screen position of upper left
        CW_USEDEFAULT,     // corner of our window as x,y...
        CW_USEDEFAULT,     // Default window width
        CW_USEDEFAULT,     // .....
        0,                 // No parent window
        0,                 // No menu
        hInstance,         // Program Instance handle
        0                  // No window creation data
        );

ShowWindow(hWnd, nCmdShow);   // Display the window
UpdateWindow(hWnd);           // Cause window client area to be drawn

// The message loop
while(GetMessage(&msg, 0, 0) == TRUE) // Get any messages
{
    TranslateMessage(&msg);   // Translate the message
    DispatchMessage(&msg);    // Dispatch the message
}

return static_cast<int>(msg.wParam); // End, so return to Windows
```

## 工作原理

在函数中声明所需变量后，WindowClass 结构的所有成员都会被初始化，并注册窗口。

下一步是调用 CreateWindow() 函数，根据传递的参数以及先前通过 RegisterClassEx() 函数传递给 Windows 的 WindowClass 结构中建立的数据，创建窗口外观的数据。调用 ShowWindow() 会根据 nCmdShow 指定的模式显示窗口，而 UpdateWindow() 函数则指示应生成绘制窗口客户区的消息。

最后，消息循环将继续为应用程序检索消息，直到获得 WM_QUIT 消息，此时 GetMessage() 函数返回 FALSE 且循环结束。msg 结构的 wParam 成员值会在 return 语句中传回 Windows。

## 消息处理函数

WinMain() 函数中除了应用程序窗口的一般外观外，不包含任何特定于应用程序的内容。所有使应用程序按您想要的方式运行的代码都包含在程序的消息处理部分中。这是该函数

