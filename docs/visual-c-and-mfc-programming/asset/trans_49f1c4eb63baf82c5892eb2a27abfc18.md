

```
MessageBox("This window has been activated, without the mouse");
break;
case WA_INACTIVE:
    MessageBox("This window has been deactivated and cannot be
changed now!");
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

void CMainFrame::OnSize(UINT nType, int cx, int cy)
{
    /* CMainFrame::OnSize(nType, cx, cy); */

    // TODO: Add your message handler code here
    char *MsgToShow = new char[20];
    char *MsgCoord = new char[20];

    switch(nType)
    {
    case SIZE_MINIMIZED:
        strcpy(MsgToShow, "Minimized ");
        break;

    case SIZE_MAXIMIZED:
        strcpy(MsgToShow, "Maximized ");
        break;

    case SIZE_RESTORED:
        strcpy(MsgToShow, "Restored ");
        break;

    case SIZE_MAXHIDE:
        strcpy(MsgToShow, "Maximized Not Me ");
        break;

    case SIZE_MAXSHOW:
        strcpy(MsgToShow, "Restored Not Me ");
        break;
    }

    sprintf(MsgCoord, "Left = %d | Top = %d", cx, cy);
    strcat(MsgToShow, MsgCoord);

    MessageBox(MsgToShow);
}
/* 
void CMainFrame::OnMove(int x, int y)
{
    CFrameWnd::OnMove(x, y);

    // TODO: Add your message handler code here
    char *MsgCoord = new char[20];
sprintf(MsgCoord, "Left = %d | Top = %d", x, y);
MessageBox(MsgCoord);
}

BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame ;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}
```

- 2. 测试应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_118_0.png)

- 3. 返回到 MSVC

## 4.2.7 窗口销毁

WM_DESTROY：一旦窗口已被使用且用户将其关闭，窗口必须向操作系统发送一条消息来销毁它。发送的消息称为 ON_WM_DESTROY，其语法为：

```
afx_msg void OnDestroy();
```

此消息不带任何参数，但你可以使用其主体按需执行任何最后时刻的赋值。例如，你可以使用它来阻止窗口被关闭，或者询问用户是否真的想关闭窗口。

## 4.3 命令消息

### 4.3.1 定义

图形应用程序的主要功能之一是呈现允许用户与机器交互的 Windows 控件和资源。我们将学习的控件示例包括按钮、列表框、组合框等。我们在上一课中介绍的一种资源是菜单。当用户单击这些控件和资源时，它们可以发起自己的消息。源自 Windows 控件或资源的消息称为命令消息。

### 4.3.2 创建命令消息

你可以先声明一个框架方法。示例如下：

```
afx_msg void OnLettGo();
```

然后你可以按需定义该方法：

```
void CMainFrame::OnLettGo()
{
    // Something to do here
}
```

框架允许你将成员函数与命令消息关联。这是通过 ON_COMMAND 宏完成的。其语法：

```
ON_COMMAND(IDentifier, MethodName)
```

该宏的第一个参数 IDentifier 必须是你要与方法关联的菜单项或 Windows 控件的标识符。
第二个参数 MethodName 必须是实现菜单项或 Windows 控件（例如按钮）操作的成员函数名称。
假设你有一个标识为 ID_ACTION_LETTIGO 的菜单项，要将其与上述 OnLettGo() 方法关联。你可以按如下方式使用 ON_COMMAND 宏：

```
BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_COMMAND(ID_ACTION_LETTIGO, OnLettGo)
END_MESSAGE_MAP()
```

同样，你可以根据需要创建任意数量的命令消息。

## 4.4 键盘消息

### 4.4.1 简介

![](img/8d750926e7c1e0d6ded8725292a4384d_119_0.png)

键盘是连接到计算机的硬件对象。默认情况下，它用于在控件上输入可识别的符号、字母和其他字符。键盘上的每个键都显示一个符号、一个字母或它们的组合，以指示该键的用途。

用户通常按下一个键，该键会向程序发送一个信号。

会分析该信号以找出其含义。如果获得焦点的程序或控件能够处理该信号，它可能会产生预期的结果。如果程序或控件无法确定该做什么，它会忽略该操作。

每个键都有一个操作系统可以识别的代码。该代码称为虚拟键代码，如下所示：

| 虚拟键 | 用途 | 虚拟键 | 用途 |
| :--- | :--- | :--- | :--- |
| VK_F1 | F1 | VK_F2 | F2 |
| VK_F3 | F3 | VK_F4 | F4 |
| VK_F5 | F5 | VK_F6 | F6 |
| VK_F7 | F7 | VK_F8 | F8 |
| VK_F9 | F9 | VK_F10 | F10 |
| VK_F11 | F11 | VK_F12 | F12 |
| VK_SCROLL | 滚动锁 | VK_SNAPSHOT | 打印屏幕（取决于键盘） |
| VK_PAUSE | 暂停/中断 | VK_TAB | 制表符 |
| VK_BACK | 退格键 | VK_CAPITAL | 大写锁定 |
| VK_SHIFT | Shift | VK_CONTROL | Ctrl |
| VK_MENU | Alt | VK_ESCAPE | Esc |
| VK_RETURN | 回车 | VK_SPACE | 空格键 |
| VK_INSERT | 插入 | VK_HOME | 主页 |
| VK_PRIOR | 向上翻页 | VK_DELETE | 删除 |
| VK_END | 结束 | VK_NEXT | 向下翻页 |
| VK_UP | 向上箭头键 | VK_RIGHT | 向右箭头键 |
| VK_DOWN | 向下箭头键 | VK_LEFT | 向左箭头键 |
| VK_LWIN | 左 Windows 键 | VK_RWIN | 右 Windows 键 |
| VK_APPS | 应用程序键 | | |
| 以下键适用于数字小键盘 | | | |
| VK_NUMLOCK | Num Lock | | |
| VK_NUMPAD0 | 0 | VK_NUMPAD1 | 1 |
| VK_NUMPAD2 | 2 | VK_NUMPAD3 | 3 |
| VK_NUMPAD4 | 4 | VK_NUMPAD5 | 5 |
| VK_NUMPAD6 | 6 | VK_NUMPAD7 | 7 |
| VK_NUMPAD8 | 8 | VK_NUMPAD9 | 9 |
| VK_DIVIDE | / | VK_MULTIPLY | * |
| VK_SUBTRACT | - | VK_ADD | + |
| VK_SEPARATOR | | VK_DECIMAL | . |

实际上还有更多的键，但上述是最常用的。

### 实践学习：介绍键盘消息

- 1. 在 C:\Programs\MSVC Exercises 中创建一个新的空 Win32 项目，并将其名称设置为 Messages2
- 2. 指定你要在共享 DLL 中使用 MFC
- 3. 创建一个 C++ 文件并将其命名为 Exercise
- 4. 要为窗口创建框架，请在 Exercise.cpp 文件中键入以下内容：

```
#include <afxwin.h>
class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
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
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;
    return 0;
}

BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame ;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}

CExerciseApp theApp;
```

- 5. 测试应用程序并返回到 MSVC

### 4.4.2 按键按下效果

当我们想到键盘时，首先想到的是按下一个键。当键盘按键被按下时，会发送一条名为 WM_KEYDOWN 的消息。其语法为：

```
afx_msg void OnKeyDown( UINT nChar, UINT nRepCnt, UINT nFlags );
```

第一个参数 nChar 指定被按下的键的虚拟代码。

第二个参数 nRepCnt 指定按住键时重复计数的次数。

nFlags 参数指定扫描代码、扩展键标志、上下文代码、前一个键状态标志和转换状态标志。

### 实践学习：发送按键按下消息

- 1. 要尝试 ON_KEYDOWN 消息，请按如下更改文件：

```
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    afx_msg void OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags);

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
```

