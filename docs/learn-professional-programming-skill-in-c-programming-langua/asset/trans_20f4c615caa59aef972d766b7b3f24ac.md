

| 类型 | 描述 | 类型定义 |
|---|---|---|
| LRESULT | 它是一个有符号长整型。整个消息处理函数返回有符号长整型结果。 | typedef LONG_PTR LRESULT; |
| 指针类型定义 | | |
| PVOID | 它是指向任意类型的指针。 | typedef void *PVOID; |
| PWCHAR | 它是指向 WCHAR (wchar_t) 的指针。 | typedef WCHAR *PWCHAR; |
| PWORD | 它是指向 WORD 的指针。WORD 是一个 16 位无符号短整型数据类型。 | typedef WORD *PWORD; |
| PWSTR | 它是指向以 null 结尾的 16 位 Unicode 字符串的指针。 | typedef WCHAR *PWSTR; |
| PUINT | 它是指向无符号 int 数据类型的指针。 | typedef UINT *PUINT; |
| PBOOL | 它是指向 bool (int) 的指针。 | typedef BOOL *PBOOL; |
| PBYTE | 它是指向 8 位字符的指针。 | typedef BYTE *PBYTE; |
| PCHAR | 它是指向字符的指针。 | typedef CHAR *PCHAR; |
| PCSTR | 它是指向以 null 结尾的 8 位字符常量字符串的指针。 | typedef CONST CHAR *PCSTR; |
| LPVOID | 它是指向任意类型的长指针。它等同于 PVOID。 | typedef void *LPVOID; |
| LPCVOID | 它是指向任意类型常量的长指针。 | typedef CONST void *LPCVOID; |
| LPDWORD | 它是指向 DWORD 数据类型的长指针。DWORD 是一个 32 位无符号长整型数据类型。 | typedef DWORD *LPDWORD; |
| LPINT | 它是指向 int 数据类型的长指针。 | typedef int *LPINT; |
| LPSTR | 它是指向以 null 结尾的 8 位字符字符串的指针。 | typedef char *LPSTR; |
| LPCSTR | 它是指向以 null 结尾的 8 位字符常量字符串的长指针。 | typedef const char *LPCSTR; |
| LPCWSTR | 它是指向以 null 结尾的 16 位 Unicode 字符常量字符串的长指针。 | typedef const WCHAR *LPCWSTR; |
| LPWSTR | 它是指向以 null 结尾的 16 位 Unicode 字符串的长指针。它等同于 PWSTR。 | typedef WCHAR *LPWSTR; |
| LPWORD | 它是指向 WORD 数据类型的长指针，该类型等同于 PWORD 数据类型。WORD 是一个 16 位无符号短整型数据类型。 | typedef WORD *LPWORD; |
| HANDLE | 它是指向 void 类型的指针，表示对象的句柄。 | typedef PVOID HANDLE; |
| HWND | 它是指向 void 类型的指针，表示窗口的句柄。 | typedef HANDLE HWND; |
| HINSTANCE | 它是指向 void 类型的指针，表示程序实例的句柄。 | typedef HANDLE HINSTANCE; |
| HMODULE | 它是模块的句柄。 | typedef HINSTANCE HMODULE; |
| HDC | 它是设备上下文的句柄。 | typedef HANDLE HDC; |
| HMENU | 它是菜单的句柄。 | typedef HANDLE HMENU; |
| HPEN | 它是笔的句柄。 | typedef HANDLE HPEN; |
| HBITMAP | 它是位图的句柄。 | typedef HANDLE HBITMAP; |
| HBRUSH | 它是画刷的句柄。 | typedef HANDLE HBRUSH; |
| HCURSOR | 它是光标的句柄。 | typedef HANDLE HCURSOR; |
| HICON | 它是图标的句柄。 | typedef HANDLE HICON; |
| HDESK | 它是桌面的句柄。 | typedef HANDLE HDESK; |
| HFONT | 它是字体的句柄。 | typedef HANDLE HFONT; |
| HKEY | 它是注册表项的句柄。 | typedef HANDLE HKEY; |

## 匈牙利命名法

匈牙利命名法是一种标识符命名约定，用于指示变量或函数的类型。这些命名法由著名的微软程序员 Charles Simonyi 发明。根据匈牙利命名法，变量或函数名称始终以一个或一组小写字母开头。这些小写字母必须表示变量的数据类型。这些命名法用作变量、函数或实例的前缀。为不同类型的变量、函数和实例定义了各种类型的命名法。下表详细列出了匈牙利命名法：

| 前缀字母 | 描述 |
|---|---|
| sz | 此命名法表示“以零结尾的字符串”。例如，szCmdLine 表示以零结尾的命令行字符串。 |
| h | 此命名法表示句柄，并与实例一起使用。例如，hinstance 表示实例的句柄。 |
| n | 此命名法表示 int，并与整型变量一起使用。例如 nCmdShow。 |
| i | 此命名法表示 int，并与整型变量一起使用。 |
| p | 此命名法表示指针。 |
| s | 此命名法表示字符串。 |
| b | 此命名法表示 BOOL 类型的逻辑变量。 |
| by | 此命名法表示 byte 类型的变量。 |
| c | 此命名法表示 char 类型的字符变量。 |
| fn | 此命名法表示函数。 |
| lp | 此命名法表示指向原子或以 null 结尾字符串的长指针。 |
| lpfn | 此命名法表示“指向函数的长指针”。 |
| lpsz | 此命名法表示“指向以零结尾字符串的长指针”。例如，lpszCmdLine 表示指向以零结尾的命令行字符串的长指针。 |
| w | 此命名法表示 WORD，即 16 位整数。 |
| dw | 此命名法表示 DWORD，即无符号长整型。 |
| l | 此命名法表示 32 位整数（long）。 |

## 使用 Visual C++.NET 2010 Professional 开发 Win32 应用程序

Microsoft Visual C++.NET 2010 Professional 是由微软公司开发的集成开发环境（IDE），用于使用 C 和 C++ 编程语言的代码开发各种类型的软件应用程序，例如 Windows 窗体应用程序、控制台应用程序、Win32 应用程序、类库应用程序和 MFC 应用程序等。Microsoft Visual C++ .NET 还支持各种 Windows API 和图形库，用于开发高级图形，例如二维和三维对象以及游戏编程。C++ 编程中最常用的图形库包括 OpenGL（Open Graphics Library）、Microsoft DirectX、SDL（Simple DirectMedia Layer）和 Allegro 库等。Microsoft Visual C++ 是 Microsoft Visual Studio.NET 的一个组成部分或组件。Microsoft Visual Studio.NET 提供不同类型的编程语言，用于在同一可视化环境中工作和运行，并访问 .NET Framework 的相同资源。这些编程语言包括 Visual C#.NET、Visual Basic.NET、Visual C++.NET、ASP.NET 和 Visual J#.NET。Visual Studio.NET 的编程语言使用相同的通用 .NET Framework 类库，并使用相同的通用集成开发环境（IDE）设计不同的应用程序。要使用 Microsoft Visual C++.NET 2010 Professional 开发 Win32 应用程序，我们使用以下步骤：

- 1. 从“开始” > “程序”打开 Microsoft Visual Studio.NET 2010 Professional，然后选择 Microsoft Visual Studio 2010。

- 2. 在“文件”菜单上单击“新建”，然后单击“项目”以打开“新建项目”对话框窗口。“新建项目”对话框窗口包含三个窗格，例如左窗格、中间窗格和右窗格。左侧窗格包含 Microsoft Visual Studio 编程语言列表，例如 Visual Basic、Visual C#、Visual C++ 等，中间窗格包含项目或应用程序类型，右侧窗格在我们从“新建项目”对话框窗口的中间窗格中选择时显示有关项目或应用程序类型的简要信息。从“新建项目”对话框窗口中，在“新建项目”对话框窗口的左侧窗格中选择 Visual C++，然后在“新建项目”对话框窗口的中间窗格中选择 Win32 项目。现在，在名称文本框字段中，我们为 Win32 应用程序指定任何名称，并使用“浏览”按钮选择要保存项目的位置，也可以使用默认位置，然后单击“确定”按钮。以下是“新建项目”对话框窗口的快照：

![](img/0e3637a7676877edf76226450b62eb23_711_0.png)

- 3. 当我们按下“新建项目”对话框窗口的确定按钮时，将显示另一个名为 Win32 应用程序向导对话框的小对话框。在 Win32 应用程序向导对话框的欢迎页上，单击“下一步”按钮。

- 4. 当我们单击 Win32 应用程序向导对话框的“下一步”按钮时，将显示 Win32 应用程序向导的第二页，称为应用程序设置页。在应用程序设置页的“应用程序类型”下，选择 Windows 应用程序，在“其他选项”下，选择空项目，然后单击“完成”按钮以创建项目。以下是 Win32 应用程序向导对话框的快照：

