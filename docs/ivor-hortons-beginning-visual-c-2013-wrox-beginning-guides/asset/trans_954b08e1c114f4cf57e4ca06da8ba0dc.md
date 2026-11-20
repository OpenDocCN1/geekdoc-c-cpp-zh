

这些函数调用将所有三个成员设置为标准 Windows 值。图标是 Windows 提供的默认图标，光标是大多数 Windows 应用程序使用的标准箭头光标。画刷是用于填充区域的 Windows 对象，在此情况下是窗口的客户区。函数 GetStockObject() 返回所有存储对象的通用类型，因此您需要将其强制转换为 HBRUSH 类型。在前面的示例中，它返回指向标准灰色画刷的句柄，因此我们窗口的背景色被设置为灰色。此函数也可用于获取窗口的其他标准对象，例如字体。您也可以将 hIcon 和 hCursor 成员设置为 nullptr，在这种情况下 Windows 将提供默认图标和光标。如果将 hbrBackground 设置为 nullptr，则您的程序需要绘制窗口背景，并且在必要时会向您的应用程序发送消息。

The lpszMenuName member is set to the name of a resource defining the window menu, or to nullptr if there is no menu for the window:

```
WindowClass.lpszMenuName = nullptr;
```

lpszMenuName 成员设置为定义窗口菜单的资源名称，如果窗口没有菜单，则设置为 nullptr：

```
WindowClass.lpszMenuName = nullptr;
```

You will look into creating and using menu resources when you use the AppWizard.

当您使用 AppWizard 时，将学习创建和使用菜单资源。

The lpszClassName member of the struct stores the name that you supply to identify this particular class of window. You would usually use the name of the application for this. You need to keep track of this name because you will need it again when a window is created. This member would therefore be typically set with the statements:

```
static LPCTSTR szAppName = TEXT("OFWin"); // Define window class name
WindowClass.lpszClassName = szAppName; // Set class name
```

结构体的 lpszClassName 成员存储您提供的名称，用于标识此特定窗口类。您通常会使用应用程序的名称。您需要记住此名称，因为在创建窗口时会再次用到它。因此，此成员通常通过以下语句设置：

```
static LPCTSTR szAppName = TEXT("OFWin"); // Define window class name
WindowClass.lpszClassName = szAppName; // Set class name
```

I have defined szAppName using the _T() macro that is defined in the tchar.h header. The LPCTSTR type is defined as const wchar_t* if UNICODE is defined for the application, or const char* if it is not. The _T() macro will create a string of the correct type automatically.

我使用 tchar.h 头文件中定义的 _T() 宏定义了 szAppName。如果为应用程序定义了 UNICODE，则 LPCTSTR 类型定义为 const wchar_t*，否则定义为 const char*。_T() 宏会自动创建正确类型的字符串。

The last member is hIconSm, which identifies a small icon associated with the window class. If you specify this as nullptr, Windows searches for a small icon related to the hIcon member and uses that.

最后一个成员是 hIconSm，它标识与窗口类关联的小图标。如果将其指定为 nullptr，Windows 将搜索与 hIcon 成员相关的小图标并使用它。

## Creating a Program Window

## 创建程序窗口

After you have set the members of your WNDCLASSEX structure to the values required, the next step is to tell Windows about it. You do this by calling the Windows API function RegisterClassEx(). Given that your WNDCLASSEX structure object is WindowClass, the statement to do this would be:

```
RegisterClassEx(&WindowClass);
```

在将 WNDCLASSEX 结构体的成员设置为所需值后，下一步是将其告知 Windows。您可以通过调用 Windows API 函数 RegisterClassEx() 来完成此操作。假设您的 WNDCLASSEX 结构体对象是 WindowClass，则执行此操作的语句为：

```
RegisterClassEx(&WindowClass);
```

Easy, isn't it? The address of the struct is passed to the function, and Windows extracts and squirrels away all the values that you have set in the structure members. This process is called registering the window class. Just to remind you, the term class here is used in the sense of classification and is not the same as the idea of a class in C++, so don't confuse the two. Each instance of the application must make sure that it registers the window classes that it needs.

简单，不是吗？结构体的地址被传递给函数，Windows 提取并保存您在结构体成员中设置的所有值。此过程称为注册窗口类。提醒您，此处的 class 表示分类的概念，与 C++ 中的类概念不同，请勿混淆。应用程序的每个实例都必须确保注册其所需的窗口类。

After Windows knows the characteristics of the window that you want, and the function that is going to handle messages for it, you can go ahead and create it. You call the CreateWindow() function for this. The window class that you have created determines the broad characteristics of the application window, and further arguments to CreateWindow() add additional characteristics. Because an application may have several windows in general, CreateWindow() returns a handle to the window it created that you can store to enable you to refer to that particular window later. There are many API calls that require you to specify the window handle as a parameter. Let's look at a typical use of CreateWindow(). This might be:

```
HWND hWnd;
...
hWnd = CreateWindow(
    szAppName,            // Window handle
    TEXT("A Basic Window the Hard Way"), // the window class name
    WS_OVERLAPPEDWINDOW,  // The window title
    CW_USEDEFAULT,        // Window style as overlapped
    CW_USEDEFAULT,        // Default screen position of upper left
    CW_USEDEFAULT,        // corner of our window as x,y.
    CW_USEDEFAULT,        // Default window size, width...
    nullptr,              // ...and height.
    nullptr,              // No parent window
    hInstance,            // No menu
    nullptr               // Program Instance handle
);
```

在 Windows 了解您想要的窗口特征以及将处理其消息的函数后，您可以继续创建它。为此，您调用 CreateWindow() 函数。您创建的窗口类决定了应用程序窗口的广泛特征，而传递给 CreateWindow() 的其他参数则添加更多特征。由于应用程序通常可能有多个窗口，CreateWindow() 返回它创建的窗口句柄，您可以存储该句柄以便以后引用该特定窗口。许多 API 调用都要求您将窗口句柄作为参数指定。让我们看看 CreateWindow() 的典型用法。可能如下所示：

```
HWND hWnd;
...
hWnd = CreateWindow(
    szAppName,            // Window handle
    TEXT("A Basic Window the Hard Way"), // the window class name
    WS_OVERLAPPEDWINDOW,  // The window title
    CW_USEDEFAULT,        // Window style as overlapped
    CW_USEDEFAULT,        // Default screen position of upper left
    CW_USEDEFAULT,        // corner of our window as x,y.
    CW_USEDEFAULT,        // Default window size, width...
    nullptr,              // ...and height.
    nullptr,              // No parent window
    hInstance,            // No menu
    nullptr               // Program Instance handle
);
```

The hWnd variable of type HWND is a 32-bit integer handle to a window, or 64-bit in 64-bit mode. You use this variable to record the window handle that CreateWindow() returns. The first argument that you pass to CreateWindow() is the class name. This is used to identify the WNDCLASSEX object that you passed to the operating system previously in the RegisterClassEx() function call, so that information from this struct can be used in the window creation process.

类型为 HWND 的 hWnd 变量是指向窗口的 32 位整数句柄，在 64 位模式下为 64 位。您使用此变量记录 CreateWindow() 返回的窗口句柄。传递给 CreateWindow() 的第一个参数是类名。这用于标识您在 RegisterClassEx() 函数调用中之前传递给操作系统的 WNDCLASSEX 对象，以便结构体中的信息可用于窗口创建过程。

The second argument to CreateWindow() defines the text that is to appear on the title bar. The third argument specifies the style that the window has after it is created. The option specified here, WS_OVERLAPPEDWINDOW, combines several options. It defines the window as having the WS_OVERLAPPED, WS_CAPTION, WS_SYSMENU, WS_THICKFRAME, WS_MINIMIZEBOX, and WS_MAXIMIZEBOX styles. This results in an overlapped window, which is a window intended to be the main application window, with a title bar and a thick frame, which has a title bar icon, system menu, and maximize and minimize buttons. A window that you specify as having a thick frame has borders that can be resized.

CreateWindow() 的第二个参数定义了要显示在标题栏上的文本。第三个参数指定窗口创建后的样式。此处指定的选项 WS_OVERLAPPEDWINDOW 组合了多个选项。它将窗口定义为具有 WS_OVERLAPPED、WS_CAPTION、WS_SYSMENU、WS_THICKFRAME、WS_MINIMIZEBOX 和 WS_MAXIMIZEBOX 样式。这会生成一个重叠窗口，即旨在作为主应用程序窗口的窗口，带有标题栏和粗边框，具有标题栏图标、系统菜单以及最大化和最小化按钮。您指定为具有粗边框的窗口具有可调整大小的边框。

The next four arguments determine the position and size of the window on the screen. The first two are the screen coordinates of the upper-left corner of the window, and the second two define the width and height. The value CW_USEDEFAULT indicates that you want Windows to assign the default position and size. This tells Windows to arrange successive windows in cascading positions down the screen. CW_USEDEFAULT only applies to windows specified as WS_OVERLAPPED.

接下来的四个参数确定窗口在屏幕上的位置和大小。前两个是窗口左上角的屏幕坐标，后两个定义宽度和高度。值 CW_USEDEFAULT 表示您希望 Windows 分配默认位置和大小。这告诉 Windows 按屏幕上的瀑布位置排列连续的窗口。CW_USEDEFAULT 仅适用于指定为 WS_OVERLAPPED 的窗口。

The next argument value is nullptr, indicating that the window being created is not a child window (i.e., not a window that is dependent on a parent window). If you wanted it to be a child window, you would set this argument to the handle of the parent window. The next argument is also nullptr, indicating that no menu is required. You then specify the handle of the current instance of the program that was passed to the program by Windows. The last argument for window creation data is `NULL` because you just want a simple window in the example. If you wanted to create a multiple-document interface (MDI) client window, the last argument would point to a structure related to this. You'll learn more about MDI windows later in the book.

下一个参数值为 nullptr，表示正在创建的窗口不是子窗口（即不依赖于父窗口的窗口）。如果您希望它是子窗口，则会将此参数设置为父窗口的句柄。下一个参数也是 nullptr，表示不需要菜单。然后您指定 Windows 传递给程序的当前程序实例句柄。窗口创建数据的最后一个参数是 `NULL`，因为在示例中您只需要一个简单的窗口。如果您想要创建多文档界面（MDI）客户端窗口，则最后一个参数将指向与此相关的结构体。您将在本书后面了解更多有关 MDI 窗口的信息。

NOTE The Windows API also includes a `CreateWindowEx()` function that you use to create a window with extended style information.

注意 Windows API 还包括 `CreateWindowEx()` 函数，您使用它来创建带有扩展样式信息的窗口。

After you call `CreateWindow()`, the window exists but is not yet displayed on the screen. You must call another Windows API function to get it displayed:

```
ShowWindow(hWnd, nCmdShow); // Display the window
```

调用 `CreateWindow()` 后，窗口已存在但尚未在屏幕上显示。您必须调用另一个 Windows API 函数来显示它：

```
ShowWindow(hWnd, nCmdShow); // Display the window
```

Only two arguments are required here. The first identifies the window and is the handle returned by `CreateWindow()`. The second is the `nCmdShow` value that was passed to `WinMain()`, which indicates how the window is to appear on-screen.

此处只需要两个参数。第一个标识窗口，即 `CreateWindow()` 返回的句柄。第二个是传递给 `WinMain()` 的 `nCmdShow` 值，指示窗口在屏幕上如何显示。

### Initializing the Program Window

### 初始化程序窗口

After calling `ShowWindow()`, the window appears on-screen but still has no application content, so you need to get your program to draw in the client area of the window. You could just put together some code to do this directly in the `WinMain()` function, but this would be most unsatisfactory: in this case, the contents of the client area would not be permanent — if you want the client area contents to be retained, you can't just output what you want and forget about it. Any action on the part of the user that modifies the window in some way, such as dragging a border or dragging the whole window, typically requires that the window _and_ its client area are redrawn.

调用 `ShowWindow()` 后，窗口出现在屏幕上但仍没有应用程序内容，因此您需要让程序在窗口的客户区中绘图。您可以直接在 `WinMain()` 函数中编写一些代码来完成此操作，但这非常不理想：在这种情况下，客户区的内容不会是永久的——如果您希望保留客户区的内容，就不能只输出想要的内容然后不管不顾。用户以某种方式修改窗口的任何操作，例如拖动边框或拖动整个窗口，通常都需要重绘窗口 _及_ 其客户区。

When the client area needs to be redrawn for any reason, Windows sends a particular message to your program, and your `WindowProc()` function needs to respond by reconstructing the client area of the window. Therefore, the best way to get the client area drawn in the first instance is to put the code to draw the client area in the `WindowProc()` function and get Windows to send the message requesting that the client area be redrawn to your program. Whenever you know in your program that the window should be redrawn (when you change something, for example), you need to tell Windows to send a message back to get the window redrawn.

出于任何原因，当客户区需要重绘时，Windows 会向您的程序发送特定消息，您的 `WindowProc()` 函数需要通过重建窗口的客户区来响应。因此，首次绘制客户区的最佳方法是将绘制客户区的代码放在 `WindowProc()` 函数中，并让 Windows 向您的程序发送请求重绘客户区的消息。每当您在程序中知道窗口应重绘时（例如更改某内容时），都需要告诉 Windows 发送消息以重绘窗口。

You can ask Windows to send your program a message to redraw the client area of the window by calling another Windows API function, `UpdateWindow()`. The statement to accomplish this is:

```
UpdateWindow(hWnd); // Cause window client area to be drawn
```

您可以通过调用另一个 Windows API 函数 `UpdateWindow()` 来请求 Windows 向您的程序发送消息以重绘窗口的客户区。完成此操作的语句为：

```
UpdateWindow(hWnd); // Cause window client area to be drawn
```

This function requires only one argument: the window handle `hWnd`, which identifies your particular program window. The result of the call is that Windows sends a message to your program requesting that the client area be redrawn.

此函数只需要一个参数：窗口句柄 `hWnd`，它标识您的特定程序窗口。调用的结果是 Windows 向您的程序发送消息，请求重绘客户区。

