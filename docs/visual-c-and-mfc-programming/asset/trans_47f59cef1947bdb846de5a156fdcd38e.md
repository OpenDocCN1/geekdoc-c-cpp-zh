
添加最小化和最大化按钮与否，它们都无法显示。你应仅使用以下组合：WS_POPUP | WS_CAPTION | WS_SYSMENU。除了常规窗口样式外，你还应将它们与以下一种或多种特殊样式组合：

- MFS_MOVEFRAME：使用此样式时，如果用户单击并拖动框架的任意一边，框架将开始移动，其反应与用户拖动标题栏相同。如果应用此样式，即使其他样式允许，用户也无法调整框架大小
- MFS_4THICKFRAME：此样式禁止用户调整迷你框架的大小
- MFS_SYNCACTIVE：此样式确保在父窗口激活时激活迷你框架
- MFS_THICKFRAME：这将创建一个粗框架，并在必要时允许用户调整其大小，前提是未使用 MFS_MOVEFRAME
- MFS_BLOCKSYSMENU：这将禁用对系统菜单的访问

rect 参数指定框架窗口的位置和尺寸。

pParentWnd 参数是窗口的 CWnd 父级。此参数不是必需的。

nID 参数是迷你框架窗口的标识符。它不是必需的。

除了 Create() 方法，CMiniFrameWnd 类还提供 CreateEx() 成员函数来创建迷你框架窗口。

以下是示例：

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

## 第 11 章：Windows 控件简介

- 控件基础
- 父控件
- Windows 控件
- 控件样式和常用属性
- 扩展样式

### 11.1 控件基础

#### 11.1.1 简介

在本书中，Windows 控件（简称控件）是显示内容或作为应用程序一部分，并允许用户与计算机交互的对象。本书将介绍各种类型的控件：

- 文本型控件是主要功能是向用户显示文本或从用户请求文本的对象
- 列表型控件显示项目列表
- 进度型控件用于显示操作的进度
- 静态控件可用于显示颜色、图片或不属于上述类别的其他内容

为了使应用程序尽可能高效，你将根据需要添加控件。许多控件已经可用，你可以简单地自定义其行为和外观。有时你需要为特定任务或更好的外观添加控件。如果没有此类控件，你可能需要自行创建。

控件成为应用程序一部分的主要方式有两种。在设计时（即你直观创建应用程序的时期），你将选择控件并将其放置在宿主上。另一种技术称为运行时，即以编程方式创建控件。在这种情况下，你必须编写所有指定控件外观和行为的代码。

#### 实践学习：控件简介

1. 启动 Visual Studio 或 Visual C++，创建名为 Win32C 的新空 Win32 项目
2. 创建名为 Exercise 的 C++ 源文件，并在其中键入以下内容：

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

3. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_319_0.png)

4. 关闭它并返回 MSVC

#### 11.1.2 父子窗口关系

在应用程序中，你将处理两种类型的窗口或控件。此处所述的类型由窗口与应用程序中其他窗口的关系定义：

> **父级**：当存在或可能存在依赖于它的其他窗口时，该窗口称为父级。例如，如果你查看 Visual C++ 的工具栏，它配备了按钮。工具箱是按钮的父级。创建父级时，它会“赋予”其他可依赖于它的窗口“生命”。你将使用的最常见父级是窗体和对话框。

> **子级**：当窗口的存在及其可见性依赖于另一个称为其父级的窗口时，该窗口称为子级。创建、激活或显示父级时，它会赋予其子级存在性和可见性。隐藏父级时，也会隐藏其子级。如果父级移动，子级会随之移动。子级在父级内保持其位置和尺寸。销毁父级时，也会销毁其子级（有时此过程并不那么顺畅；父级可能使子级不可用，但父级销毁后子级曾占用的内存空间可能仍在被使用，有时充满垃圾数据，但此类内存在你显式回收之前可能不可用于其他应用程序）。

子控件依赖于父级，因为父级“承载”、“保持”或托管它们。你在应用程序中使用的所有 Windows 控件都是子控件。子窗口也可以是另一个控件的父级。例如，Visual Studio 的标准工具栏是其上按钮的父级。如果关闭或隐藏工具栏，其子级将消失。同时，工具栏是应用程序框架的子级。如果关闭应用程序，工具栏将随其自身子级一起消失。在此示例中，工具栏是框架的子级，但它是其按钮的父级。

> 重要的是要理解，此处讨论的父级和子级是指窗口，而不是类：
