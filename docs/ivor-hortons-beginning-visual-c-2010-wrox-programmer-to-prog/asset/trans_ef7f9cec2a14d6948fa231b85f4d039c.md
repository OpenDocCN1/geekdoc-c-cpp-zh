

CreateWindow() 的第二个参数定义了要显示在标题栏上的文本。第三个参数指定窗口创建后所具有的样式。此处指定的选项 WS_OVERLAPPEDWINDOW 实际上组合了多个选项。它定义窗口具有 WS_OVERLAPPED、WS_CAPTION、WS_SYSMENU、WS_THICKFRAME、WS_MINIMIZEBOX 和 WS_MAXIMIZEBOX 样式。这会生成一个重叠窗口，即旨在作为主应用程序窗口的窗口，带有标题栏和粗框，并带有标题栏图标、系统菜单以及最小化和最大化按钮。你指定为具有粗框的窗口拥有可调整大小的边框。

接下来的四个参数确定窗口在屏幕上的位置和大小。前两个参数是窗口左上角的屏幕坐标，后两个参数定义窗口的宽度和高度。值 CW_USEDEFAULT 表示你希望 Windows 为窗口分配默认位置和大小。这会指示 Windows 按屏幕上的瀑布式位置排列后续窗口。CW_USEDEFAULT 仅适用于指定为 WS_OVERLAPPED 的窗口。

下一个参数值为零，表示正在创建的窗口不是子窗口（依赖于父窗口的窗口）。如果你希望它是子窗口，则会将此参数设置为父窗口的句柄。下一个参数也是零，表示不需要菜单。然后你指定由 Windows 传递给程序的当前实例句柄。窗口创建数据的最后一个参数为零，因为在示例中你只需要一个简单的窗口。如果你想要创建多文档界面（MDI）客户端窗口，最后一个参数将指向与此相关的结构。你将在本书后面了解更多有关 MDI 窗口的信息。

> Windows API 还包含一个 CreateWindowEx() 函数，你可以使用它来创建带有扩展样式信息的窗口。

调用 CreateWindow() 函数后，窗口现在已存在，但尚未在屏幕上显示。你需要调用另一个 Windows API 函数来将其显示：

```
ShowWindow(hWnd, nCmdShow); // Display the window
```

这里只需要两个参数。第一个参数标识窗口，即函数 CreateWindow() 返回的句柄。第二个参数是传递给 WinMain() 的值 nCmdShow，它指示窗口应如何在屏幕上显示。

## 初始化程序窗口

调用 ShowWindow() 函数后，窗口会出现在屏幕上，但仍没有应用程序内容，因此你需要让程序在窗口的客户区中绘图。你可以直接在 WinMain() 函数中拼凑一些代码来完成此操作，但这非常不理想：在这种情况下，客户区的内容不被视为永久性内容——如果你希望保留客户区的内容，就不能随意输出想要的内容然后置之不理。用户修改窗口的任何操作（例如拖动边框或拖动整个窗口）通常都需要重绘窗口及其客户区。

出于任何原因，当客户区需要重绘时，Windows 会向你的程序发送一条特定消息，你的 `WindowProc()` 函数需要通过重建窗口的客户区来响应。因此，首次绘制客户区的最佳方法是将绘制客户区的代码放在 `WindowProc()` 函数中，并让 Windows 向你的程序发送请求重绘客户区的消息。每当你在程序中知道窗口应该重绘时（例如，当你更改某些内容时），你都需要告诉 Windows 发送一条消息回来以重绘窗口。

你可以通过调用另一个 Windows API 函数 `UpdateWindow()` 来请求 Windows 向你的程序发送一条消息，以重绘窗口的客户区。完成此操作的语句是：

```
UpdateWindow(hWnd); // Cause window client area to be drawn
```

此函数只需要一个参数：窗口句柄 `hWnd`，它标识你的特定程序窗口。（一般来说，一个应用程序中可以有多个窗口。）调用的结果是 Windows 向你的程序发送一条消息，请求重绘客户区。

## 处理 Windows 消息

`WinMain()` 需要处理的最后一项任务是处理 Windows 可能为你的应用程序排队的消息。这可能看起来有点奇怪，因为我之前说过你需要 `WindowProc()` 函数来处理消息，但让我再详细解释一下。

## 排队消息和非排队消息

我在之前介绍这个概念时过度简化了 Windows 消息机制。实际上，有两种 Windows 消息：

有 **排队消息**，Windows 将其放入队列中，`WinMain()` 函数必须从队列中提取这些消息进行处理。`WinMain()` 中执行此操作的代码称为 **消息循环**。排队消息包括来自键盘用户输入、移动鼠标和单击鼠标按钮的消息。来自计时器的消息以及请求重绘窗口的 Windows 消息也属于排队消息。

有 **非排队消息**，这会导致 Windows 直接调用 `WindowProc()` 函数。许多非排队消息是作为处理排队消息的结果产生的。你在 `WinMain()` 的消息循环中所做的是检索 Windows 为你的应用程序排队的消息，然后请求 Windows 调用你的 `WindowProc()` 函数来处理它。为什么 Windows 不可以在需要时直接调用 `WindowProc()` 呢？嗯，它可以，但事情并非如此运作。原因与 Windows 如何管理同时运行的多个应用程序有关。

## 消息循环

正如我所说，从消息队列中检索消息是使用 Windows 编程中的一种标准机制来完成的，称为 **消息泵** 或 **消息循环**。代码如下：

```
MSG msg;
while(GetMessage(&msg, 0, 0) == TRUE) // Get any messages
{
    TranslateMessage(&msg); // Translate the message
    DispatchMessage(&msg); // Dispatch the message
}
```

处理每条消息涉及三个步骤：

- GetMessage()。从队列中检索一条消息
- TranslateMessage()。对检索到的消息执行必要的任何转换
- DispatchMessage()。导致 Windows 调用你的应用程序中的 WindowProc() 函数来处理消息

GetMessage() 的操作很重要，因为它对 Windows 如何处理多个应用程序有重大贡献，因此我们应该更详细地探讨它。

GetMessage() 函数检索为应用程序窗口排队的消息，并将有关消息的信息存储在由第一个参数指向的变量 msg 中。变量 msg 是 MSG 类型的结构体，包含许多不同的成员，但你在此并未访问它们。尽管如此，为了完整起见，结构体的定义如下：

```
struct MSG
{
    HWND hwnd; // Handle for the relevant window
    UINT message; // The message ID
    WPARAM wParam; // Message parameter (32-bits)
    LPARAM lParam; // Message parameter (32-bits)
    DWORD time; // The time when the message was queued
    POINT pt; // The mouse position
};
```

wParam 成员是我提到的一种略具误导性的匈牙利表示法前缀的示例，现在这种前缀是可能的。你可能会认为它的类型是 WORD（一种 16 位无符号整数），这在早期的 Windows 版本中曾是正确的，但现在它的类型是 WPARAM，即 32 位整数值。

wParam 和 lParam 成员的确切内容取决于消息的类型。成员 message 中的消息 ID 是一个整数值，可以是头文件 windows.h 中预定义的一组符号常数值之一。常规窗口的消息 ID 全都以 WM_ 开头；典型示例显示在下表中。常规窗口消息涵盖各种事件，包括与鼠标和菜单事件、键盘输入以及窗口创建和管理相关的消息。

| ID | 描述 |
|---|---|
| WM_PAINT | 窗口应重绘。 |
| WM_SIZE | 窗口大小已更改。 |
| WM_LBUTTONDOWN | 左鼠标按钮已按下。 |
| WM_RBUTTONDOWN | 右鼠标按钮已按下。 |

