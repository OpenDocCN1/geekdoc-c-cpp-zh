
}
BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();
    return TRUE;
}
CExerciseApp theApp;

- 2. Test the application and return to MSVC

## 4.4.3 The Key Up Effect

When we think of the keyboard, the first thing that comes in mind might refer to typing, which consists of pressing a key and releasing it immediately. As this is done, a key is pressed down and brought back up. When the user is releasing a key a WM_KEYUP message is sent. Its syntax is:

```
afx_msg void OnKeyUp(UINT nChar, UINT nRepCnt, UINT nFlags);
```

The first argument, nChar, is the code of the key that was pressed.
The second argument, nRepCnt, specifies the number of times counted repeatedly as the key was held down.
The nFlags argument specifies the scan code, extended-key flag, context code, previous key-state flag, and transition-state flag.

## 4.5 Mouse Messages

### 4.5.1 Introduction

The mouse is another object that is attached to the computer allowing the user to interact with the machine. The mouse and the keyboard can each accomplish some tasks that are not normally available on the other and both can accomplish some tasks the same way.

The mouse is equipped with two, three, or more buttons. When a mouse has two buttons, one is usually located on the left and the other is located on the right. When a mouse has three buttons, one is in the middle of the other two. The mouse is used to select a point or position on the screen. Once the user has located an item, which could also be an empty space, a letter or a word, he or she would position the mouse pointer on it. To actually use the mouse, the user would press either the left, the middle (if any), or the right button. If the user presses the left button once, this action is called Click. If the user presses the right mouse button, the action is referred to as Right-Click. If the user presses the left button twice and very fast, the action is called Double-Click.

### 4.5.2 Mouse-Down Messages

Imagine the user has located a position or an item on a document and presses one of the mouse buttons. While the button is pressed and is down, a button-down message is sent, depending on the button that was pressed.

If the left mouse button was pressed, an **ON_WM_LBUTTONDOWN** message is sent. The syntax of this message is:

```
afx_msg void OnLButtonDown(UINT nFlags, CPoint point);
```

If the right mouse button was pressed, an **ON_WM_RBUTTONDOWN** message is sent. Its syntax is:

```
afx_msg void OnRButtonDown(UINT nFlags, CPoint point);
```

The first argument, nFlags, specifies what button is down or what keyboard key and what mouse button are down. It is a constant integer that can have one of the following values:

| Value | Description |
|---|---|
| MK_CONTROL | A Ctrl key is held down |
| MK_LBUTTON | The left mouse button is down |
| MK_MBUTTON | The middle mouse button is down |
| MK_RBUTTON | The right mouse button is down |
| MK_SHIFT | A Shift key is held down |

The point argument specifies the measure from the left and the top borders of the window to the mouse pointer.

### Practical Learning: Sending a Mouse Down Message

- 1. To experiment with the mouse down effect, change the program as follows:

```
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
public:
	CMainFrame ();

protected:
	afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
	afx_msg void OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags);
	afx_msg void OnLButtonDown(UINT nFlags, CPoint point);

DECLARE_MESSAGE_MAP()
}

CMainFrame::CMainFrame()
{
	// Create the window's frame
	Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
		CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp : public CWinApp
{
public:
	BOOL InitInstance();
};
BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
ON_WM_CREATE()
ON_WM_KEYDOWN()
ON_WM_LBUTTONDOWN()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;

    return 0;
}

void CMainFrame::OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags)
{
    switch(nChar)
    {
    case VK_RETURN:
        MessageBox("You pressed Enter");
        break;
    case VK_F1:
        MessageBox("Help is not available at the moment");
        break;
    case VK_DELETE:
        MessageBox("Can't Delete This");
        break;
    default:
        MessageBox("Whatever");
    }
}

void CMainFrame::OnLButtonDown(UINT nFlags, CPoint point)
{
    char *MsgCoord = new char[20];

    sprintf(MsgCoord, "Left Button at P(%d, %d)", point.x, point.y);
    MessageBox(MsgCoord);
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

- 2. Test the program:

![](img/8d750926e7c1e0d6ded8725292a4384d_126_0.png)

- 3. Return to MSVC

### 4.5.3 The Mouse-Up Messages

After pressing a mouse button, the user usually releases it. While the button is being released, a button-up message is sent and it depends on the button, left or right, that was down.

If the left mouse is being released, the ON_WM_LBUTTONUP message is sent. Its syntax is:

```
afx_msg void OnLButtonUp(UINT nFlags, CPoint point);
```

If the right mouse is being released, the ON_WM_RBUTTONUP message is sent. Its syntax is:

```
afx_msg void OnRButtonUp(UINT nFlags, CPoint point);
```

The first argument, nFlags, specifies what button, right or middle, is down or what keyboard key and what mouse button were down. It is a constant integer that can have one of the following values:

| Value | Description |
|---|---|
| MK_CONTROL | A Ctrl key was held down |
| MK_MBUTTON | The middle mouse button was down |
| MK_RBUTTON | The right mouse button was down |
| MK_SHIFT | A Shift key was held |

The point argument specifies the measure from the (0, 0) origin of the window to the mouse pointer.

### Practical Learning: Sending a Mouse Down Message

- 1. To experiment with a mouse up message, change the program as follows:

```
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    afx_msg void OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags);
    afx_msg void OnButtonDown(UINT nFlags, CPoint point);
    afx_msg void OnButtonUp(UINT nFlags, CPoint point);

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
    ON_WM_KEYDOWN()
    ON_WM_LBUTTONDOWN()
    ON_WM_RBUTTONUP()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;

    return 0;
}

void CMainFrame::OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags)
{
    switch(nChar)
    {
    case VK_RETURN:
        MessageBox("You pressed Enter");
        break;

    case VK_F1:
        MessageBox("Help is not available at the moment");
        break;

    case VK_DELETE:
        MessageBox("Can't Delete This");
        break;

    default:
        MessageBox("Whatever");
    }
}

void CMainFrame::OnLButtonDown(UINT nFlags, CPoint point)
{
    char *MsgCoord = new char[20];
    sprintf(MsgCoord, "Left Button at P(%d, %d)", point.x, point.y);
    MessageBox(MsgCoord);
}

void CMainFrame::OnRButtonUp(UINT nFlags, CPoint point)
{
    MessageBox("Right Mouse Button Up");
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

- 2. Execute the program. To test it, click in the middle of the window and hold the mouse down
- 3. Then release the mouse. Notice that the title bar displays the new message only when the mouse is up.
- 4. Return to MSVC

### 4.5.4 The Double-Click Message

Instead of pressing and simply releasing a mouse button, a classic action the user can perform with the mouse is to double-click an object. When this is done, a double-click message is sent. The message to consider actually depends on the button that was double-pressed.

If the double-click was performed using the left mouse button, the WM_LBUTTONDBLCLK message is sent and its syntax is:

```
afx_msg void OnButtonDblClk(UINT nFlags, CPoint point);
```

If the action was performed using the right mouse button, the WM_RBUTTONDBLCLK message would be sent. Its syntax is:

```
afx_msg void OnButtonDblClk(UINT nFlags, CPoint point);
```

In both cases the nFlags argument specifies the button that was double-clicked. This argument can have one of the following values:

| Value | Description |
|---|---|
| MK_CONTROL | A Ctrl key was held down when the user double-clicked |
| MK_LBUTTON | The left mouse button is down |
