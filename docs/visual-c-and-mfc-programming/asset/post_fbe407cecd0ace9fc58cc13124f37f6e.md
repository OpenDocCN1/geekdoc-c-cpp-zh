
```
WndCls.hInstance = AfxGetInstanceHandle();
}
```

In Lesson 3, we saw that an icon can be used to represent an application in My Computer or Windows Explorer. To assign this small picture to your application, you can either use an existing icon or design your own. To make your programming a little faster, Microsoft Windows installs a few icons. The icon is assigned to the hIcon member variable using the LoadIcon() function. For a Win32 application, the syntax of this function is:

```
HICON LoadIcon(HINSTANCE hInstance, LPCTSTR lpIconName);
```

The hInstance argument is a handle to the file in which the icon was created. This file is usually stored in a library (DLL) of an executable program. If the icon was created as part of your application, you can use the hInstance of your application. If you are using one of the icons below, set this argument to NULL.

The lpIconName is the name of the icon to be loaded. This name is added to the resource file when you create the icon resource. It is added automatically if you add the icon as part of your resources; otherwise you can add it manually when creating your resource script. Normally, if you have created and designed an icon and gave it an identifier, you can pass it using the MAKEINTRESOURCE macro.

To make your programming a little faster, Microsoft Windows installs a few icons you can use for your application. These icons have identification names that you can pass to the LoadIcon() function as the lpIconName argument. The icons are:

| ID | Picture |
|---|---|
| IDI_APPLICATION | [Icon] |
| IDI_INFORMATION | [Icon] |
| IDI_ASTERISK | [Icon] |
| IDI_QUESTION | [Icon] |
| IDI_WARNING | [Icon] |
| IDI_EXCLAMATION | [Icon] |
| IDI_HAND | [Icon] |
| IDI_ERROR | [Icon] |

If you designed your own icon (you should make sure you design a 32x32 and a 16x16 versions, even for convenience, to use it, specify the hInstance argument of the LoadIcon() function to the instance of your application. Then use the MAKEINTRESOURCE macro to convert its identifier to a null-terminated string. This can be done as follows:

```
WndCls.hIcon = LoadIcon(hInstance, MAKEINTRESOURCE(IDI_STAPLE));
```

If you are creating an MFC application, to use a standard icon, you can call the CWinApp::LoadIcon() method. It is provided in two versions as follows:

```
HICON LoadIcon(LPCTSTR lpszResourceName) const;
HICON LoadIcon(UINT nIDResource) const;
```

The icon can be specified by its name, which would be a null-terminated string passed as lpszResourceName. If you had designed your icon and gave it an ID, you can pass this identifier to the LoadIcon() method.

The LoadIcon() member function returns an HICON object that you can assign to the hIcon member variable of your WNDCLASS object. Here is an example:

```
CMainFrame::CMainFrame()
{
    WNDCLASS WndCls;

    WndCls.style         = CS_VREDRAW | CS_HREDRAW;
    WndCls.lpfnWndProc   = AfxWndProc;
    WndCls.cbClsExtra    = 0;
    WndCls.cbWndExtra    = 0;
    WndCls.hInstance     = AfxGetInstanceHandle();
    WndCls.hIcon         = LoadIcon(NULL, IDI_WARNING);
}
```

You can also declare an HICON handle and initialize it with CWinApp::LoadStandardIcon() method as follows:

```
AfxGetApp()->LoadStandardIcon(StdIcon);
```

A cursor is used to locate the position of the mouse pointer on a document or the screen. To use a cursor, call the Win32 LoadCursor() function. Its syntax is:

```
HCURSOR LoadCursor(HINSTANCE hInstance, LPCTSTR lpcCursorName);
```

The hInstance argument is a handle to the file in which the cursor was created. This file is usually stored in a library (DLL) of an executable program. If the cursor was created as part of your application, you can use the hInstance of your application. If you are using one of below cursors, set this argument to NULL.

When Microsoft Windows installs, it also installs various standard cursors you can use in your program. Each one of these cursors is recognized by an ID which is simply a constant integer. The available cursors are:

| ID | Picture | Description |
| :--- | :--- | :--- |
| IDC_APPSTARTING | ![](icon) | Used to show that something undetermined is going on or the application is not stable. |
| IDC_ARROW | ![](icon) | This standard arrow is the most commonly used cursor |
| IDC_CROSS | ![](icon) | The crosshair cursor is used in various circumstances such as drawing |
| IDC_HAND | ![](icon) | The Hand is standard only in Windows 2000. If you are using a previous operating system and need this cursor, you may have to create your own. |
| IDC_HELP | ![](icon) | The combined arrow and question mark cursor is used when providing help on a specific item on a window object |
| IDC_IBEAM | ![](icon) | The I-beam cursor is used on text-based object to show the position of the caret |
| IDC_ICON | | This cursor is not used anymore |
| IDC_NO | ![](icon) | This cursor can be used to indicate an unstable situation |
| IDC_SIZE | | This cursor is not used anymore |
| IDC_SIZEALL | ![](icon) | The four arrow cursor pointing north, south, east, and west is highly used to indicate that an object is selected or that it is ready to be moved |
| IDC_SIZENESW | ![](icon) | The northeast and southwest arrow cursor can be used when resizing an object on both the length and the height |
| IDC_SIZENS | ![](icon) | The north-south arrow pointing cursor can be used when shrinking or heightening an object |
| IDC_SIZENWSE | ↖ | The northwest-southeast arrow pointing cursor can be used when resizing an object on both the length and the height |
| IDC_SIZEWE | ↔ | The west-east arrow pointing cursor can be used when narrowing or enlarging an object |
| IDC_UPARROW | ↑ | The vertical arrow cursor can be used to indicate the presence of the mouse or the caret |
| IDC_WAIT | ⌛ | The Hourglass cursor is usually used to indicate that a window or the application is not ready |

To use one of these cursors, if you are creating an MFC application, you can call the CWinApp::LoadCursor() method to assign one of the above standard cursors to your application. This method comes in two versions as follows:

```
HCURSOR LoadCursor(LPCTSTR lpszResourceName) const;
HCURSOR LoadCursor(UINT nIDResource) const;
```

The cursor can be specified using its name, which would be a null-terminated string passed as lpszResourceName. If you had designed your cursor and gave it an ID, you can pass this identifier to the LoadCursor() method.

The LoadCursor() member function returns an HCURSOR value. You can assign it to the hCursor member variable of your WNDCLASS object. Here is an example:

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.style = CS_VREDRAW | CS_HREDRAW;
    WndCls.lpfnWndProc = AfxWndProc;
    WndCls.cbClsExtra = 0;
    WndCls.cbWndExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
    WndCls.hIcon = LoadCursor(NULL, IDI_WARNING);
    WndCls.hCursor = LoadCursor(NULL, IDC_CROSS);
}
```

You can also call the CWinApp::LoadStandardCursor() method using the AfxGetApp() function. Its syntax is:

```
HCURSOR LoadStandardCursor(LPCTSTR lpszCursorName) const;
```

To paint the work area of the window, you must specify what color will be used to fill it. This color is created as an HBRUSH and assigned to the hbrBackground member variable of your WNDCLASS object. The color you are using must be a valid HBRUSH or you can cast a known color to HBRUSH. The Win32 library defines a series of colors known as stock objects. To use one of these colors, call the GetStockObject() function. For example, to paint the windows background in black, you can pass the BLACK_BRUSH constant to the GetStockObject() function, cast it to HBRUSH and assign the result to hbrBackground.

In addition to the stock objects, the Microsoft Windows operating system provides a series of colors for its own internal use. These are the colors used to paint the borders of frames, buttons, scroll bars, title bars, text, etc. The colors are named (you should be able to predict their appearance or role from their name):
