
```
MB_ICONQUESTION | MB_YESNO);
//Handle the Message Box IDs
switch (DialogID)
{
case IDYES: //If Yes Button of the Message Box is pressed
MessageBox(NULL, L"You pressed the Yes Button",
L"My Win32 Application", NULL);
break;
case IDNO: //If No Button of the Message Box is pressed
MessageBox(NULL, L"You pressed the No Button",
L"My Win32 Application", NULL);
break;
}
//Handle and translate the Window Messages
while( GetMessage(&Msg, NULL, 0, 0) )
{
TranslateMessage(&Msg);
DispatchMessage(&Msg);
}
}
//The Main body of the Window Procedure
LRESULT CALLBACK WindowProcedure(HWND hWindow,
UINT Msg,
WPARAM wParam,
LPARAM lParam)
{
switch(Msg)
{
case WM_DESTROY:
PostQuitMessage(WM_QUIT);
break;
default:
return DefWindowProc(hWindow, Msg, wParam, lParam);
}
return 0;
}
```

## Explanation of some Important Windows Messages

Following is the details explanation of some important and most useful messages of the Windows applications:

## The WM_PAINT Message

The window procedure receives this message from the system when the application needs to repaint a portion of the client area of an application window. The system usually sends this message to the window procedure for processing when a system or another application makes a request to paint a portion of the client area of an application window. The WM_PAINT message is sent when the UpdateWindow() function is called to update the application window.

## The WM_CREATE Message

The system sends this message to the window procedure when an application requests for the creation of a new window through the functions CreateWindow() or CreateWindowEx(). Following is its general syntax:

```
WM_CREATE
WPARAM wParam;
LPARAM lParam;
```

This message takes two parameters such as wParam and lParam. The first parameter wParam is not used. The second parameter lParam is a pointer to a CREATESTRUCT structure that contains information about the window being created.

## WM_SIZE Message

The window procedure receives this message from the system when size of the window has changed. Following is its general syntax:

```
WM_SIZE
WPARAM wParam
LPARAM lParam;
```

This message takes two parameters such as wParam and lParam. The first parameter wParam specifies the type of the resizing request. It can be one of the following values:

| Constant Value | Description |
|---|---|
| SIZE_MAXHIDE | This constant value is sent to all pop-up windows when some other window is maximized. |
| SIZE_MAXIMIZED | This constant value is sent when the window has been maximized. |
| SIZE_MAXSHOW | This constant value is sent to all pop-up windows when some other window has been restored. |
| SIZE_MINIMIZED | This constant value is sent when the window has been minimized. |
| SIZE_RESTORED | This constant value is sent when the window has been resized. |

The second parameter lParam of the WM_SIZE message specifies the width and height of the client area of a window. The low-order word of this parameter specifies the width or horizontal coordinates of the client area and the high-order word of this parameter specifies the height or the vertical coordinates of the client area of a window. The following code is used to get the width and height of the client area of a window:

```
xWidth = LOWORD(lParam);
yHeight = HIWORD(lParam);
```

The macro LOWORD( ) returns the width or horizontal coordinate while the macro HIWORD( ) returns the height or vertical coordinate of the client area of a window. These macros will be covered in details later in this chapter.

## The WM_COMMAND Message

The window procedure receives this message from the system when a user selects an item from a menu, or when a control sends a notification message to its parent window, or when an accelerator keystroke is translated. Following is its general syntax:

```
WM_COMMAND
WPARAM wParam;
LPARAM lParam;
```

This message takes two parameters such as wParam and lParam. The first parameter wParam specifies the low-order word and the high-order word identifier and notification code respectively of the menu item, control, or accelerator. The low-order word specifies the identifier of the menu item, control, or accelerator while the high-order word specifies the notification code. If the message is from a control then the high-order word specifies the notification code. If the message is from an accelerator then this value is 1 and if the message is from a menu then this value is zero. The second parameter lParam is a handle to the control sending the message if the message is from a control otherwise, this parameter is NULL. When this message is processed by the application then it returns zero.

## The WM_DESTROY Message

The window procedure receives this message from the system when a window is being destroyed and a window is removed from the screen. This message is sent first to the window being destroyed and then sends to the child windows as they are destroyed.

## The WM_QUIT Message

This message is sent to terminate the Message Loop. The GetMessage( ) function in the Message Loop retrieves messages from the message queue and send to the window procedure continuously when the application is running. When the GetMessage() function retrieves the WM_QUIT message then the message loop is terminated. Following is its general syntax:

```
WM_QUIT
WPARAM wParam
LPARAM lParam;
```

This message takes two parameters such as wParam and lParam. The first parameter wParam specifies the exit code given in the PostQuitMessage( ) function. The second parameter lParam is not used.

## The WM_CHAR Message

The window procedure receives this message when any key from the keyboard is pressed. When window procedure receives this message then this message contains the character code of the entered key. Following is its general syntax:

```
WM_CHAR
WPARAM wParam
LPARAM lParam;
```

This message takes two parameters such as wParam and lParam. The first parameter wParam specifies the character code of the entered key. The second parameter lParam specifies the scan code and repeat count of the entered key.

## The WM_KEYDOWN Message

The window procedure receives this message when any non-system key is pressed from the keyboard. A non-system key is a key that is pressed without using the ALT key.

## The WM_KEYUP Message

The window procedure receives this message when any non-system key of the keyboard is released.

## The WM_LBUTTONDOWN Message

The window procedure receives this message when a user presses the left mouse button in the client area of a window. Following is its general syntax:

```
WM_LBUTTONDOWN
WPARAM wParam
LPARAM lParam;
```

This message takes two parameters such as wParam and lParam. Following is the details of these parameters:

### wParam

This parameter specifies whether the virtual keys are down or not. It can be one or more of the following values:

| Constant Value | Description |
|---|---|
| MK_CONTROL | It indicates the CTRL key is down. |
| MK_LBUTTON | It indicates the left mouse button is down. |
| MK_MBUTTON | It indicates the middle mouse button is down. |
| MK_RBUTTON | It indicates the right mouse button is down. |
| MK_SHIFT | It indicates the SHIFT key is down. |

### lParam

When the mouse is on the client area of the window then the low-order word of this parameter specifies the horizontal position (x-coordinate) of the mouse cursor and its high-order word specifies the vertical position (y-coordinate) of the mouse cursor. The two macros GET_X_LPARAM() and GET_Y_LPARAM() are used to get the horizontal position and vertical position of the cursor respectively similarly, the macros LOWORD() and HIWORD() are also can be used to get the cursor horizontal and vertical position respectively. The following code is used to get the horizontal and vertical position of the mouse cursor:

```
xPosition = GET_X_LPARAM(lParam);
yPosition = GET_Y_LPARAM(lParam);
```

or
```
xPosition = LOWORD(lParam);
yPosition = HIWORD(lParam);
```

The macros GET_X_LPARAM(lParam), GET_Y_LPARAM(lParam), LOWORD(lParam), and HIWORD(lParam) will be covered in details later in this chapter.

## The WM_LBUTTONUP Message

The window procedure receives this message when a user releases the left mouse button while the mouse cursor is in the client area of a window. Following is its general syntax:

```
WM_LBUTTONUP
WPARAM wParam
LPARAM lParam;
```

This message takes two parameters such as wParam and lParam. The first parameter wParam specifies whether the virtual keys are down or not. The second parameter lParam specifies the horizontal and vertical positions of the mouse cursor. The low-order word of this parameter specifies the horizontal position (x-coordinate) of the mouse cursor and its high-order word specifies the vertical position (y-coordinate) of the mouse cursor.

## The WM_MBUTTONDBLCLK Message

The window procedure receives this message when a user double clicks the middle mouse button while the mouse cursor is in the client area of a window. Following is its general syntax:

```
WM_MBUTTONDBLCLK
WPARAM wParam
LPARAM lParam;
```

This message takes two parameters such as wParam and lParam. The first parameter wParam specifies whether the virtual keys are down or not. The second parameter lParam specifies the horizontal and vertical positions of the mouse cursor. The
