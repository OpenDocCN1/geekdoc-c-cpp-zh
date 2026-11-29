

## 10.1.2 框架

与使用“原始”Win32 类和函数创建应用程序不同，文档/视图架构通过提供一种称为框架的机制来简化此过程。框架是一组类、函数和技术，用于用尽可能少的代码行创建尽可能完整的应用程序。为了提供所有这些功能，框架在幕后与 CWinApp 类协作，收集所需的 MFC 类和函数，识别并协调应用程序需要的 Win32 类。这种协调也由一组全局函数实现。这些函数的名称以 Afx... 开头。其中一些函数如下：

- AfxFormatString1
- AfxFormatString2
- AfxMessageBox
- AfxFreeLibrary
- AfxGetApp
- AfxGetAppName
- AfxGetInstanceHandle
- AfxGetMainWnd
- AfxGetResourceHandle
- AfxInitRichEdit
- AfxLoadLib
- AfxMessageBox
- AfxRegisterWndClass
- AfxSocketInit
- AfxSetResourceHandle
- AfxRegisterClass
- AfxBeginThread
- AfxEndThread
- AfxGetThread
- AfxWinInit

到目前为止，我们已经看到，在通过从 CWinApp 派生类创建应用程序后，必须声明应用程序类的全局变量，以便应用程序的其余部分可以使用它。声明该变量的示例是：

```
CExerciseApp theApp;
```

要从应用程序的任何位置获取此变量的指针，请调用 AfxGetApp() 函数。其语法是：

```
CWinApp* AfxGetApp();
```

为了实现 Win32 WinMain() 函数的角色，框架使用其自身的此函数实现，MFC 将其作为 AfxWinInit() 提供。其声明如下：

```
BOOL AFXAPI AfxWinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPTSTR lpcmdLine, int nCmdShow);
```

可以看出，Win32 的 WinMain() 和 MFC 的 AfxWinInit() 函数使用相同的参数。

## 10.1.3 窗口实例

当您启动记事本等应用程序时，据说您已创建该应用程序的一个实例。同样，当您声明一个类的变量时，会创建该类的一个实例并使其可用于项目。WinMain() 函数还允许您创建应用程序的一个实例，称为 WinMain() 函数的 hInstance 参数。该实例作为 HINSTANCE 创建。

CWinApp 类提供一个名为 m_hInstance 的相应实例变量。该变量可让您获取应用程序实例的句柄。或者，要获取应用程序实例的句柄，可以调用 AfxGetInstanceHandle() 全局函数。其语法是：

```
HINSTANCE AfxGetInstanceHandle();
```

此外，要获取应用程序的句柄，可以调用 Win32 API 的 GetWindowLong() 函数。

假设您已打开记事本以查看 HTML 文档的源代码。这据说您有一个记事本实例。想象您想使用记事本打开一个文本文档，而不关闭第一个记事本实例。为此，您必须打开另一份记事本副本。第二份记事本副本是另一个实例。在这种情况下，第一个实例称为先前的实例。对于 Win32 应用程序，先前的实例将是 WinMain() 函数的 hPrevInstance 参数。对于 Win32 应用程序，hPrevInstance 参数始终具有 NULL 值。如果要查找应用程序的先前实例是否已存在，可以调用 CWnd::FindWindow() 方法。其语法是：

```
static CWnd* PASCAL FindWindow(LPCTSTR lpszClassName, LPCTSTR lpszWindowName);
```

如果您创建了窗口，或者它是您确定的窗口（在这种情况下可能是 WNDCLASS 或 WNDCLASSEX 对象），请将其指定为 lpszClassName 参数。如果您不确定其名称，请将此参数设置为 NULL。

lpszWindowName 参数是您要查找的窗口的可能标题。想象您在对话框上放置一个按钮，并希望用户使用该按钮启动记事本，并想象如果记事本已打开，则没有理由创建另一个记事本实例。在以下代码中，当用户单击按钮时，应用程序会检查记事本是否已打开，并相应地显示一条消息：

```
void CFindWindowDlg::OnFindNotepad()
{
    // TODO: Add your control notification handler code here
    CWnd *ExistsAlready = FindWindow(NULL, "Untitled - Notepad");

    if( ExistsAlready )
        AfxMessageBox("An instance of Notepad is already available");
    else
        AfxMessageBox("No instance of Notepad could be found");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_280_0.png)

## 10.1.4 命令行

要执行程序，必须将其路径和可能的其他参数传达给编译器。此信息称为命令行信息，并作为字符串提供。您需要牢记这一点，尽管本书中的所有程序都将在 Visual C++ 中编译。命令行信息作为 WinMain() 函数的 lpCmdLine 参数提供给编译器。在内部，当您执行程序时，Visual C++ 会创建路径并将其传达给编译器。如果要查找用于执行程序的命令行，可以调用 Win32 的 GetCommandLine() 函数。其语法是：

```
LPTSTR GetCommandLine(VOID);
```

此函数不接受参数，但将应用程序的命令行作为以 null 结尾的字符串返回。以下是示例：

```
void CCommandLineDlg::OnBtnCmdLine()
{
    // TODO: Add your control notification handler code here
    char CmdLine[80];
    char CmdResult[80];

    strcpy(CmdLine, GetCommandLine());
    sprintf(CmdResult, "%s", CmdLine);
    m_CommandLine.Format("%s", CmdResult);

    UpdateData(FALSE);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_280_1.png)

## 10.1.5 框架显示选项

WinMain() 函数的 nCmdShow 参数指定当用户尝试打开窗口时是否以及如何显示窗口。这是一个常量值，实际传递给负责显示窗口的函数。

其可能值如下：

| 值 | 说明 |
|---|---|
| SW_SHOW | 显示窗口并使其可见 |
| SW_SHOWNORMAL | 以常规大小显示窗户。在大多数情况下，操作系统会跟踪 Internet Explorer 或我的电脑等窗口上次显示时的最后位置和大小。此值允许操作系统将其还原。 |
| SW_SHOWMINIMIZED | 以最小化状态打开窗口，并将其表示为任务栏上的按钮 |
| SW_SHOWMAXIMIZED | 以最大化状态打开窗口 |
| SW_SHOWMINNOACTIVE | 打开窗口但仅显示其图标。它不会使其处于活动状态 |
| SW_SHOWNA | 与前一个相同 |
| SW_SHOWNOACTIVATE | 检索窗口的先前大小和位置并相应地显示它 |
| SW_HIDE | 用于隐藏窗口 |
| SW_MINIMIZE | 缩小窗口并将其减小为任务栏上的按钮 |
| SW_MAXIMIZE | 最大化窗口以占据整个屏幕区域 |
| SW_RESTORE | 如果窗口已最小化或最大化，则将其还原到先前的位置和大小 |

您可以使用此值的一种方法是将其传递给可用于打开应用程序的 WinExec() Win32 函数。此函数的语法是：

```
UINT WinExec(LPCSTR lpcCmdLine, UINT nCmdShow);
```

lpcCmdLine 参数是一个以 null 结尾的字符串，指定应用程序的名称或其完整路径。

在以下示例中，SW_MAXIMIZE nCmdShow 值被传递给 WinExec() 函数以最大化打开纸牌游戏：

```
void CWindowDlg::OnOpenSolitaire()
{
    WinExec("SOL.EXE", SW_MAXIMIZE);
}
```

## 10.1.6 窗口类初始化

Win32 应用程序是使用 WNDCLASS 或 WNDCLASSEX 类构建的。

WNDCLASS 类定义如下：

```
typedef struct _WNDCLASS {
UINT    style;
```

