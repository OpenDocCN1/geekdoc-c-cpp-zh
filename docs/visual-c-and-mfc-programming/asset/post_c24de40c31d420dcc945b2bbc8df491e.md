
add the Minimize and the Maximize buttons or not, they cannot be displayed. You should use only the following combination: WS_POPUP | WS_CAPTION | WS_SYSMENU. Besides the regular window styles, you should combine them with one or more of the following special styles:

- MFS_MOVEFRAME: With this style, if the user clicks and drags one (any) edge of the frame, the frame would start moving with the same reaction as if the user were dragging the title bar. If you apply this style, the user cannot resize the frame even if another style would allow it
- MFS_4THICKFRAME: This style prevents the user from resizing the mini frame
- MFS_SYNCACTIVE: This style makes sure that the mini frame is activated when its parent window is activated
- MFS_THICKFRAME: This creates a thick frame and allows the user to resize it if necessary, provided the MFS_MOVEFRAME is not used
- MFS_BLOCKSYSMENU: This disables access to the system menu

The rect parameter specifies the location and dimensions of the frame window.

The pParentWnd argument is the CWnd parent of the window. This argument is not required.

The nID argument is the identifier of the mini frame window. It is not required.

Besides the Create() method, the CMiniFrameWnd class also provides the CreateEx() member function to create a miniframe window.

Here is an example:

```
void CMiniFrame2Dlg::OnBnClickedMiniframeBtn()
{
    // TODO: Add your control notification handler code here
    CMiniFrameWnd *MFW = new CMiniFrameWnd;
    CString StrClassName = AfxRegisterWndClass(
        CS_HREDRAW | CS_VREDRAW | CS_DBLCLKS,
        LoadCursor(NULL, IDC_ARROW),
        (HBRUSH)GetStockObject(COLOR_BTNFACE+1),
        LoadIcon(NULL, IDI_APPLICATION));

    MFW->CreateEx(0,
        StrClassName,
        "Small Application",
        WS_POPUP | WS_CAPTION | WS_SYSMENU |
        MFS_BLOCKSYSMENU,
        CRect(100, 100, 350, 420));

    MFW->ShowWindow(SW_SHOW);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_316_0.png)

## Chapter 11: Introduction to Windows Controls

- Controls Fundamentals
- Parent Controls
- Windows Controls
- Controls Styles and Common Properties
- Extended Styles

### 11.1 Controls Fundamentals

#### 11.1.1 Introduction

A Windows control, in this book called a control, is an object that displays or is part of an application and allows the user to interact with the computer. There are various types of controls as we will see in this book:

- A text-based control is an object whose main function is to display to, or request text from, the user
- A list-based control displays a list of items
- A progress-based control is used to show the progress of an action
- a static control can be used to show colors, a picture or something that does not regularly fit in the above categories

To make your application as efficient as possible, you will add controls as you judge them necessary. Some and most controls are already available so you can simply customize their behavior and appearance. Sometimes you will need a control for a specific task or for a better look. If such a control is not available, you may have to create your own.

There are two main ways a control is made part of your application. At design time, which is referred to the time you are visually creating an application, you will select controls and place them on a host. Another technique, referred to as run time, consists of creating control programmatically. In this case you must write all the code that specifies the control's appearance and behavior.

#### Practical Learning: Introducing Controls

1. Start Visual Studio or Visual C++ and create a new Empty Win32 Project named Win32C
2. Create a C++ Source file named Exercise and type the following in it:

```
////////////////////////////////////////////
#include <windows.h>
//--------------------------------------------
char strClassName[] = "WndCtrls";
char strWndName[]   = "Windows Controls";
//--------------------------------------------
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg,
                         WPARAM wParam, LPARAM lParam);
//--------------------------------------------
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow )
{
    MSG     Msg;
    HWND    hWnd;
    WNDCLASSEX WndClsEx;
```

| WndClsEx.cbSize | = sizeof(WNDCLASSEX); |
|-----------------|-----------------------|
| WndClsEx.style | = CS_HREDRAW \| CS_VREDRAW; |

```
WndClsEx.lpfnWndProc = WndProc;
WndClsEx.cbClsExtra = 0;
WndClsEx.cbWndExtra = 0;
WndClsEx.hInstance = hInstance;
WndClsEx.hIcon = LoadIcon(NULL, IDI_APPLICATION);
WndClsEx.hCursor = LoadCursor(NULL, IDC_ARROW);
WndClsEx.hbrBackground = (HBRUSH)(COLOR_BTNFACE + 1);
WndClsEx.lpszMenuName = NULL;
WndClsEx.lpszClassName = StrClassName;
WndClsEx.hIconSm = LoadIcon(NULL, IDI_APPLICATION);
RegisterClassEx(&WndClsEx);

hWnd = CreateWindowEx(0, StrClassName, StrWndName,
                      WS_OVERLAPPEDWINDOW ,
                      340, 200,
                      240, 320,
                      NULL, NULL, hInstance, NULL);

ShowWindow(hWnd, nCmdShow);
UpdateWindow(hWnd);

while (GetMessage(&Msg, NULL, 0, 0) )
{
    TranslateMessage(&Msg);
    DispatchMessage(&Msg);
}

return 0;
}
//________________________________________________________________________
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg, WPARAM wParam, LPARAM
                         lParam)
{
    switch (Msg)
    {
        case WM_DESTROY :
            PostQuitMessage(WM_QUIT);
            break;
        default :
            return DefWindowProc(hWnd, Msg, wParam, lParam);
    }
    return 0;
}
//________________________________________________________________________
```

3. Test the application

![](img/8d750926e7c1e0d6ded8725292a4384d_319_0.png)

4. Close it and return to MSVC

#### 11.1.2 The Parent-Child Window Relationship

There are two types of windows or controls you will deal with in your applications. The type referred to here is defined by the relationship a window has with regards to other windows that are part of a application:

> **Parent**: a window is referred to as a parent when there are, or there can be, other windows that depend on it. For example, if you look at the toolbar of Visual C++, it is equipped with the buttons. The toolbox is a parent of the buttons. When a parent is created, it “gives life” to other windows that can depend on it. The most regular parents you will use are forms and dialog boxes.

> **Child**: A window is referred to as child when its existence and especially its visibility depend on another window called its parent. When a parent is created, made active, or made visible, it gives existence and visibility to its children. When a parent gets hidden, it also hides its children. If a parent moves, it moves with its children. The children keeps their positions and dimensions inside the parent. When a parent is destroyed, it also destroys its children (sometimes it does not happen so smoothly; a parent may make a child unavailable but the memory space the child was occupying after the parent has been destroyed may still be use, sometimes filled with garbage, but such memory may not be available to other applications until you explicitly recover it).

Child controls depend on a parent because the parent “carries”, “holds”, or hosts them. All of the Windows controls you will use in your applications are child controls. A child window can also be a parent of another control. For example, the Standard toolbar of Visual Studio is the parent of the buttons on it. If you close or hide the toolbar, its children disappear. At the same time, the toolbar is a child of the application’s frame. If you close the application, the toolbar disappears, along with its own children. In this example, the toolbar is a child of the frame but is a parent to its buttons.

> It is important to understand that this discussion refers to parents and children as windows, not as classes:
