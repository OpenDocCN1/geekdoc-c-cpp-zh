

window you are creating is a known type of window, its class is already registered with the operating system. In this case you can provide it. If you are creating your own fresh class, which means you are in charge of its characteristics (properties), then define a null-terminated string as the class' name.

For a Win32 application, the class name of your main window must be provided to the lpszClassName member variable of your WNDCLASS or WNDCLASSEX variable. You can provide the name to the variable or declare a global null-terminated string. The name must also be passed to the lpszClassName argument of either the CreateWindow() or the CreateWindowEx() functions. Here is an example:

If you are creating an MFC application, the class name is passed as the first argument of the CFrameWnd::Create() method. You can use a null terminated string as done for the CreateWindow() or the CreateWindowEx() function. If you have initialized the window class and registered it using AfxRegisterWndClass(), you may have remembered that this function returns a null-terminated string. Therefore, you can pass its return value to the Create() method. This can be done as follows:

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    . . .

    const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
                                               WndCls.hbrBackground, WndCls.hIcon);

    Create(StrClass, );
}
```

Once an application is created, although you can, you should refrain from ever changing the name of a class. It may take more than simply assigning a new value to the AfxRegisterWndClass() function.

## Practical Learning: Naming a Window Class

- 1. To provide a name for the window being created, declare a null-terminated string variable. Initialize the lpszClassName member variable of your window application and pass it to the CreateWindowEx() function:

```
#include <windows.h>
============================================================
char StrClassName[] = "Win32Exercise";
// ==============================================================
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg,
                         WPARAM wParam, LPARAM
                         lParam);
// ==============================================================
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow )
{
    HWND     hWnd;
    WNDCLASSEX WndClsEx;

    . . .

    WndClsEx.hbrBackground = (HBRUSH)(COLOR_BACKGROUND + 1);
WndClsEx.lpszClassName = StrClassName;
WndClsEx.hIconSm = LoadIcon(NULL, IDI_APPLICATION);
RegisterClassEx(&WndClsEx);
hWnd = CreateWindowEx(0,
				StrClassName, );
return 0;
}
////////////////////////////////////////////////////////////
```

- 2. Save All

## 10.2.3 The Window Name

We saw in Lesson 2 that every window should have a name to easily identify it. For a main window, the name displays on the title bar of the frame.

The name is passed as the lpWindowName argument of either the CreateWindow() or the CreateWindowEx() functions. To do this, you can provide a null-terminated string to the argument or declare a global string. Here is an example:

```
const char *ClsName = "WndFund";
const char *WndName = "Application Name";
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg, WPARAM wParam, LPARAM lParam);
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
	LPSTR lpCmdLine, int nCmdShow)
{
	WNDCLASS	WndCls;
	...
	RegisterClass(&WndCls);
	CreateWindow(ClsName, WndName,
}
```

If you are creating an MFC application, to provide a name for the window, pass a null-terminated string as the second argument of the CFrameWnd::Create() method:

```
CMainFrame::CMainFrame()
{
	WNDCLASS WndCls;
	const char *StrWndName = "Application Name";
	...
	const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
														WndCls.hbrBackground, WndCls.hIcon);
	Create(StrClass, StrWndName);
}
```

## Practical Learning: Setting the Window Name

- 1. To provide a name for the window, declare and initialize a null-terminated string and pass its value as the lpWindowName argument of the CreateWindowEx() function:

```
#include <windows.h>

char StrClassName[] = "Win32Exercise";
char StrWndName[] = "Simple Win32 Application";
// ============================================================
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg,
WPARAM wParam, LPARAM
lParam);
// ============================================================
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
LPSTR lpCmdLine, int nCmdShow )
{
HWND hWnd;
WNDCLASSEX WndClsEx;

...

RegisterClassEx(&WndClsEx);

hWnd = CreateWindowEx(0,
StrClassName,
StrWndName, );

return 0;
}
// ============================================================
```

- 2. Save All

## 10.2.4 Windows Styles

We had a formal introduction to windows styles in Lesson 2 and we reviewed all necessary styles to apply or not to apply to a main window. Once again, a WS_OVERLAPPEDWINDOW has a caption that displays the window name (if any). It is also equipped with the system menu, a thick frame, a system Minimize button, a system Maximize button, and a system Close button.

For a Win32 application, you can apply the WS_OVERLAPPEDWINDOW style as follows:

```
CreateWindow(ClsName, WndName, WS_OVERLAPPEDWINDOW,
```

For an MFC application, this style can be added as follows:

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
    const char *StrWndName = "Windows Fundamentals";
const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
                                                 WndCls.hbrBackground, WndCls.hIcon);

Create(StrClass, StrWndName, WS_OVERLAPPEDWINDOW);
}
```

Remember that, to apply a combination of styles, use the bitwise OR operator.

If you are designing a form or a dialog box, you can use the Properties window to visually select the styles you want to apply to the window:

![](img/8d750926e7c1e0d6ded8725292a4384d_297_0.png)

## Practical Learning: Creating an Overlapped Window

- 1. To create borders and a title bar for the window, apply the WS_OVERLAPPEDWINDOW style as follows:

```
// WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
//                LPSTR lpCmdLine, int nCmdShow )
{
    ...

    hWnd = CreateWindowEx(0,
                          StrClassName,
                          StrWndName,
                          WS_OVERLAPPEDWINDOW, );

    return 0;
}
// ============================================================
```

- 2. Save all

## 10.2.5 Window's Location and Size

As we learned in Lesson 2, the location of a window is defined by the distance from the left border of the monitor to the window's left border and its distance from the top border of the monitor to its own top border. The size of a window is its width and its height. These can be illustrated for a main window frame as follows:

![](img/8d750926e7c1e0d6ded8725292a4384d_298_0.png)

For a Win32 application, the original distance from the left border of the monitor is passed as the x argument to the **CreateWindow()** or the **CreateWindowEx()** function. The distance from top is specified using the y argument. The x and y arguments define the location of the window. The distance from the left border of the monitor to the right border of the window is specified as the nWidth argument. The distance from the top border of the monitor to the lower border of the window is specified with the nHeight value.

If you cannot make up your mind for these four values, you can use the **CW_USEDEFAULT** (when-Creating-the-Window-USE-the-DEFAULT-value) constant for either one or all four arguments. In such a case, the compiler would select a value for the argument.

For an MFC application, when calling the **CFrameWnd::Create()** method, the location and size of the frame window is specified as a RECT or CRect rectangle as we saw in Lesson 2. As done with the **CW_USEDEFAULT** constant, you can let the compiler decide on the rectangle by passing the rect argument as rectDefault. Here is an example:

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
    const char *StrWndName = "Windows Fundamentals";
    ...
    const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
```

