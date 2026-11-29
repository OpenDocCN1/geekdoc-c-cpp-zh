
```cpp
void CMainFrame::OnShowWindow(BOOL bShow, UINT nStatus)
{
    CFrameWnd::OnShowWindow(bShow, nStatus);

    // TODO: Add your message handler code here
    //ShowWindow(SW_SHOW);
}
```

```cpp
void CMainFrame::OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized)
{
    CFrameWnd::OnActivate(nState, pWndOther, bMinimized);

    // TODO: Add your message handler code here
    switch (nState)
    {
    case WA_ACTIVE:
        MessageBox("This window has been activated, without the mouse!");
        break;
    case WA_INACTIVE:
        MessageBox("This window has been deactivated and cannot be changed now!");
        break;
    case WA_CLICKACTIVE:
        MessageBox("This window has been activated using the mouse!!!");
        break;
    }
}
```

```cpp
BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}
```

```cpp
CExerciseApp theApp;
```

- 2. Test the application. While it is displaying, open Notepad
- 3. Display each window using the mouse. Then activate your window using Alt+Tab

![](img/8d750926e7c1e0d6ded8725292a4384d_111_0.png)

- 4. Return to MSVC

## 4.2.4 Window Painting

WM_PAINT: Whether you have just created a window or you want to show it, you must ask the operating system to display it, showing its appearance. To display such a window, the operating system would need its location (left and top measures) and its dimension (width and height). This is because the window must be painted. Also, if the window was hidden somewhere such as behind another window or was minimized, when it comes up, the operating system needs to paint it. To do this, the window that needs to be painted must send a message called ON_WM_PAINT. This message does not return anything but in its body, you can define what needs to be painted and how you want the job to be done. The syntax of this message is simply:

```cpp
afx_msg void OnPaint()
```

### Practical Learning: Using the Paint Message

- 1. To use the structure of the `WM_PAINT` message, change the program as follows:

```cpp
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    afx_msg void OnShowWindow(BOOL bShow, UINT nStatus);
    afx_msg void OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized);
    afx_msg void OnPaint();

    DECLARE_MESSAGE_MAP()
};

CMainFrame::CMainFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
           CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp: public CWinApp
{
public:
    BOOL InitInstance();
};

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_WM_CREATE()
    ON_WM_SHOWWINDOW()
    ON_WM_ACTIVATE()
    ON_WM_PAINT()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;
    return 0;
}

void CMainFrame::OnShowWindow(BOOL bShow, UINT nStatus)
{
    CFrameWnd::OnShowWindow(bShow, nStatus);

    // TODO: Add your message handler code here
    //ShowWindow(SW_SHOW);
}

void CMainFrame::OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized)
{
    CFrameWnd::OnActivate(nState, pWndOther, bMinimized);
    // TODO: Add your message handler code here
    switch (nState)
    {
    case WA_ACTIVE:
        MessageBox("This window has been activated, without the mouse!");
        break;
    case WA_INACTIVE:
        MessageBox("This window has been deactivated and cannot be changed now!");
        break;
    case WA_CLICKACTIVE:
        MessageBox("This window has been activated using the mouse!!!");
        break;
    }
}

void CMainFrame::OnPaint()
{
    CFrameWnd::OnPaint();
    MessageBox("The window has been painted<==>");
}

BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();
    return TRUE;
}

CExerciseApp theApp;
```

- 2. Test the application and return to MSVC

## 4.2.5 Window Sizing

WM_SIZE: When using an application, one of the actions a user can perform on a window is to change its size, provided the window allows this. Also, some time to time, if the window allows it, the user can minimize, maximize, or restore a window. Whenever any of these actions occur, the operating system must keep track of the size of a window. When the size of a window has changed, the window sends the ON_WM_SIZE message. Its syntax is:

```cpp
afx_msg void OnSize(UINT nType, int cx, int cy);
```

The nType argument specifies what type of action to take. It can have one of the following values:

| Value | Description |
|---|---|
| SIZE_MINIMIZED | The window has been minimized |
| SIZE_MAXIMIZED | The window has been maximized |
| SIZE_RESTORED | The window has been restored from being maximized or minimized |
| SIZE_MAXHIDE | Another window, other than this one, has been maximized |
| SIZE_MAXSHOW | Another window, other than this one, has been restored from being maximized or minimized |

The cx argument specifies the new width of the client area of the window
The cy argument specifies the new height of the client area of the window.
To use this message, you should first call this implementation in the parent class before
implementing the behavior you want. This can be done as follows:

```cpp
void CAnyWindow::OnSize(UINT nType, int cx, int cy)
{
    CParentClass::OnSize(nType, cx, cy);
    // TODO: Add your message handler code here
}
```

WM_SIZING: While the user is changing the size of a window, a message called
ON_WM_SIZING is being sent. Its syntax is:
afx_msg void OnSizing(UINT nSide, LPRECT lpRect);

When a user is resizing a window, he or she typically drags one of the borders or corners
on a direction of his or her choice. The first argument, nSide, indicates what edge is being
moved when resizing the window. It can have one of the following values:

| Value | Description |
|---|---|
| WMSZ_BOTTOM | Bottom edge |
| WMSZ_BOTTOMLEFT | Bottom-left corner |
| WMSZ_BOTTOMRIGHT | Bottom-right corner |
| WMSZ_LEFT | Left edge |
| WMSZ_RIGHT | Right edge |
| WMSZ_TOP | Top edge |
| WMSZ_TOPLEFT | Top-left corner |
| WMSZ_TOPRIGHT | Top-right corner |

![](img/8d750926e7c1e0d6ded8725292a4384d_115_0.png)

The second argument, lpRect, is the new rectangle that will enclose the window after the window has been moved, resized, or restored.

## 4.2.6 Window Moving

**WM_MOVE**: When a window has been moved, the operating system needs to update its location. Therefore, the window sends a message called ON_WM_MOVE. Its syntax is:

```cpp
afx_msg void OnMove(int x, int y);
```

The first argument of this message specifies the left horizontal location of the left border of the window after the window has been moved. The second argument represents the vertical position of the top border of the window after the window has been moved. If you want to send this message, you should first call its implementation in the parent class

**WM_MOVING**: While the user is moving a window, it (the window sends) an ON_WM_MOVING message. Its syntax is:

```cpp
afx_msg void OnMoving(UINT nSide, LPRECT lpRect);
```

The first argument, nSide, is the edge of the window that is being moved. It is the same as for the ON_WM_MOVE message. The lpRect is the target dimension of the window that is being moved. That is, it contains the new dimensions of the window as it is being moved.

### Practical Learning: Moving a Window

- 1. To see the effect of moving a window, change the file as follows:

```cpp
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
    public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    afx_msg void OnShowWindow(BOOL bShow, UINT nStatus);
    afx_msg void OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized);
    afx_msg void OnPaint();
    afx_msg void OnSize(UINT nType, int cx, int cy);
    afx_msg void OnMove(int x, int y);
    DECLARE_MESSAGE_MAP()
};

CMainFrame::CMainFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
    CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp: public CWinApp
{
    public:
    BOOL InitInstance();
};

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_WM_CREATE()
    ON_WM_SHOWWINDOW()
    ON_WM_ACTIVATE()
    ON_WM_PAINT()
    ON_WM_SIZE()
    ON_WM_MOVE()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
    return -1;
}

void CMainFrame::OnShowWindow(BOOL bShow, UINT nStatus)
{
    CFrameWnd::OnShowWindow(bShow, nStatus);

    // TODO: Add your message handler code here
    // ShowWindow(SW_SHOW);
}

void CMainFrame::OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized)
{
    CFrameWnd::OnActivate(nState, pWndOther, bMinimized);

    // TODO: Add your message handler code here
    switch (nState)
    {
    case WA_ACTIVE:
```
