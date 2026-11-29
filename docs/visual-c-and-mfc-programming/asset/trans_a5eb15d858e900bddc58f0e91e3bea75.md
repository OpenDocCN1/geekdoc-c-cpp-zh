

## 2.3 消息框

### 2.3.1 定义

A message box is a bordered rectangular window that displays a short message to the user. The message can be made of one sentence, various lines, or a few paragraphs. The user cannot change the text but can only read. A message box is created either to inform the user about something or to request his or her decision about an issue. When a dialog box displays from an application, the user must close it before continuing using the application. This means that, as long as the message box is displaying, the user cannot access any other part of the application until the message box is first dismissed.

消息框是一个带边框的矩形窗口，用于向用户显示简短消息。消息可以由一句话、多行或几个段落组成。用户无法修改文本，只能阅读。创建消息框的目的要么是告知用户某事，要么是请求用户就某个问题做出决定。当应用程序显示一个对话框时，用户必须先关闭它才能继续使用应用程序。这意味着，只要消息框正在显示，用户就无法访问应用程序的任何其他部分，直到消息框首先被关闭。

The simplest message box is used to display a message to the user. This type of message box is equipped with only one button, labelled OK. Here is an example:

最简单的消息框用于向用户显示消息。这种类型的消息框只配备一个按钮，标记为 OK。示例如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_57_0.png)

Figure 34: A Simple Message Box

图 34：简单的消息框

A more elaborate or detailed message box can display an icon and/or can have more than one button.

更详细或更复杂的消息框可以显示图标和/或可以有多个按钮。

![](img/8d750926e7c1e0d6ded8725292a4384d_57_1.png)

Figure 35: An Elaborate Message Box

图 35：复杂的消息框

### 2.3.2 创建消息框

To create a message box, the Win32 library provides a global function called MessageBox. Its syntax is:

要创建消息框，Win32 库提供了一个名为 MessageBox 的全局函数。其语法是：

```
int MessageBox(HWND hWnd, LPCTSTR lpText, LPCTSTR lpCaption, UINT uType);
```

If you want to use this version from Win32, because it is defined outside of MFC, you should start it with the scope access operator "::" as follows:

如果要使用 Win32 的这个版本，因为它定义在 MFC 之外，你应该使用作用域访问运算符 "::" 来调用它，如下所示：

```
::MessageBox(...);
```

As we will see shortly, the Win32's MessageBox() function requires a handle (not necessarily difficult to provide but still...), to make the creation of a message a little easier, the CWnd class provides its own version of the MessageBox() function. Its syntax is:

正如我们稍后将看到的，Win32 的 MessageBox() 函数需要一个句柄（不一定难以提供，但仍然……），为了使消息的创建稍微容易一些，CWnd 类提供了其自身版本的 MessageBox() 函数。其语法是：

```
int MessageBox(LPCTSTR lpszText, LPCTSTR lpszCaption = NULL, UINT nType = MB_OK);
```

To still make it easier, Visual C++ (actually a concept called the Framework) provides a function called AfxMessageBox also used to create a message box. Although this function also is global, its scope is limited to MFC applications (this means that you can use the Win32's global MessageBox() function with any compiler used on the Microsoft Windows operating systems but you cannot use the MFC's global AfxMessageBox() function with any compiler other Visual C++). The syntaxes of the AfxMessageBox() function are:

为了进一步简化，Visual C++（实际上是一个称为框架的概念）提供了一个名为 AfxMessageBox 的函数，也用于创建消息框。虽然这个函数也是全局的，但其范围仅限于 MFC 应用程序（这意味着你可以在 Microsoft Windows 操作系统上使用任何编译器配合 Win32 的全局 MessageBox() 函数，但不能使用除 Visual C++ 以外的任何编译器配合 MFC 的全局 AfxMessageBox() 函数）。AfxMessageBox() 函数的语法如下：

```
int AfxMessageBox(LPCTSTR lpszText, UINT nType = MB_OK, UINT nIDHelp = 0); int AFXAPI AfxMessageBox(UINT nIDPrompt, UINT nType = MB_OK, UINT nIDHelp = (UINT) -1);
```

Based on the above functions, a message box can be illustrated as follows:

基于上述函数，消息框可以如下所示：

![](img/8d750926e7c1e0d6ded8725292a4384d_58_0.png)

Figure 36: Components of a Message Box

图 36：消息框的组件

### 2.3.3 消息框实现

As seen above, you have the choice among three functions to create a message. There is no valid reason that makes one of them better than the other. They do exactly the same thing. The choice will be based on your experience and factors beyond our understanding.

如上所述，你有三个函数可供选择来创建消息。没有有效的理由使其中一个优于另一个。它们做的事情完全相同。选择将基于你的经验和我们无法理解的因素。

If you decide to use the Win32's MessageBox() function, you must specify the handle to the application that created the message box. As we will learn eventually when we study controls, you can get a handle to a (CWnd-derived) control with a call to m_hWnd. For example, if a button on a dialog box initiates the message box, you can start this function as follows:

如果你决定使用 Win32 的 MessageBox() 函数，你必须指定创建消息框的应用程序的句柄。正如我们在学习控件时最终会学到的，你可以通过调用 m_hWnd 来获取（CWnd 派生的）控件的句柄。例如，如果对话框上的按钮启动消息框，你可以如下启动此函数：

```
::MessageBox(m_hWnd ...);
```

We also saw that you can get a pointer to the main window by calling the MFC's global AfxGetMainWnd() function. This function only points you to the application. To get a handle to the application, you can call the same m_hWnd member variable. In this case, the message box can be started with:

我们还看到，你可以通过调用 MFC 的全局 AfxGetMainWnd() 函数来获取主窗口的指针。此函数仅将你指向应用程序。要获取应用程序的句柄，你可以调用相同的 m_hWnd 成员变量。在这种情况下，消息框可以这样启动：

```
::MessageBox(AfxGetMainWnd()->m_hWnd ...);
```

If you are creating a message box but do not want a particular window to own it, pass this hWnd argument as NULL.

如果你正在创建消息框但不希望特定窗口拥有它，请将此 hWnd 参数传递为 NULL。

### 实践学习：使用消息框

- 1. Create a new Win32 Project name it MsgBox
- 1. 创建一个新的 Win32 项目，将其命名为 MsgBox
- 2. Create it as a Windows Application Empty Project
- 2. 将其创建为 Windows 应用程序空项目
- 3. Specify that you want to Use MFC in a Shared DLL
- 3. 指定你希望在共享 DLL 中使用 MFC
- 4. Create a C++ file and name it Exercise
- 4. 创建一个 C++ 文件并将其命名为 Exercise
- 5. In the empty file, initialize the application as follows:
- 5. 在空文件中，按如下方式初始化应用程序：
-     #include <afxwin.h>
-     class CExerciseApp : public CWinApp
-     {
-     public:
-         BOOL InitInstance();
-     };
-     CExerciseApp theApp;
-     BOOL CExerciseApp::InitInstance()
-     {
-         return TRUE;
-     }
- 6. Save All
- 6. 保存全部

### 2.3.4 消息框的消息

For all these functions, the Text argument a null-terminated string. It specifies the text that would be displayed to the user. This argument is required for all these functions. Here is an example that use the CWnd::MessageBox() function:

对于所有这些函数，Text 参数是一个以 null 结尾的字符串。它指定将显示给用户的文本。此参数对所有这些函数都是必需的。以下是使用 CWnd::MessageBox() 函数的示例：

```
void Whatever()
{
    // TODO: Add your control notification handler code here
    MessageBox("The name you entered is not in our records");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_60_0.png)

Figure 37: A Simple Message Box with MessageBox()

图 37：使用 MessageBox() 的简单消息框

If you want to display the message on various lines, you can separate sections with the new line character '\n'. Here is an example:

如果你想在多行上显示消息，可以使用换行符 '\n' 分隔各部分。以下是示例：

```
void Whatever()
{
    // TODO: Add your control notification handler code here
    MessageBox("If you think there is a mistake,\nplease contact HR");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_60_1.png)

Figure 38: A Message's Box on Various Lines

图 38：多行消息框

If the message you are creating is too long to fit on one line, you can separate lines by ending each with a double-quote and starting the next line with a new double-quote. As long as you have not closed the function, the string would be considered as one entity. You can also use string editing and formatting techniques to create a more elaborate message. This means that you can use functions of the C string library to create your message.

如果你创建的消息太长无法在一行中显示，你可以通过以双引号结束每一行并以新双引号开始下一行来分隔行。只要你没有关闭函数，该字符串就会被视为一个整体。你还可以使用字符串编辑和格式化技术来创建更复杂的消息。这意味着你可以使用 C 字符串库的函数来创建消息。

### 实践学习：显示消息

- 1. To prepare a message for the user, in the InitInstance() member function, call the AfxMessageBox() function as follows:
- 1. 要为用户准备消息，请在 InitInstance() 成员函数中按如下方式调用 AfxMessageBox() 函数：

```
#include <afxwin.h>

class CExerciseApp : public CWinApp
{
public:
    BOOL InitInstance();
};

CExerciseApp theApp;

BOOL CExerciseApp::InitInstance()
{
    CWnd *Msg = new CWnd;
    Msg->MessageBox("The name you entered is not in our records.\n"
                    "If you think there is a mistake, please contact HR.\n" "You can also send an email to humanres@functionx.com");
return TRUE;
}
```

- 2. Test the application
- 2. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_61_0.png)

Figure 39: Creating a Multiline Message Box

图 39：创建多行消息框

- 3. Click OK to close the message box and return to MSVC.
- 3. 单击 OK 关闭消息框并返回到 MSVC。

### 2.3.5 消息的标题

The caption of the message box is the text that displays on its title bar. If you create a message box using the **CWnd::MessageBox()** method or the **AfxMessageBox()** function, which allow you to specify only one argument, namely the text to display to the user, which is the value of the _Text_ argument, the title bar of the message box would display the name of the application that "owns" the message box. If you want to display a more meaningful title, specify the second argument.

消息框的标题是显示在其标题栏上的文本。如果使用 **CWnd::MessageBox()** 方法或 **AfxMessageBox()** 函数创建消息框，这些方法/函数允许你仅指定一个参数，即要显示给用户的文本（也就是 _Text_ 参数的值），则消息框的标题栏将显示“拥有”该消息框的应用程序的名称。如果你想显示更有意义的标题，请指定第二个参数。

The _Caption_ argument is a null-terminated string that would display on the title bar of the message box. Here is an example:

_Caption_ 参数是一个以 null 结尾的字符串，将显示在消息框的标题栏上。以下是示例：

```
void CDialog1Dlg::OnBtnClickedBtnMsg1()
{
    // TODO: Add your control notification handler code here
    MessageBox("Due to an unknown internal error, this application will now close.",
               "Regular Warning");
}
```

Although the _Caption_ argument is optional for the **CWnd::MessageBox()** method and the **AfxMessageBox()** function, it is required for the Win32's **MessageBox()** function. Because it is in fact a pointer, you can pass it as **NULL**. In this case, the title bar of the message box would display Error. This caption may not be friendly on most application and could appear frightening to the user. Therefore, unless you are in a hurry, you should strive to provide a friendly and more appropriate title.

虽然 _Caption_ 参数对于 **CWnd::MessageBox()** 方法和 **AfxMessageBox()** 函数是可选的，但对于 Win32 的 **MessageBox()** 函数是必需的。因为它实际上是一个指针，你可以将其传递为 **NULL**。在这种情况下，消息框的标题栏将显示 Error。这个标题在大多数应用程序中可能不够友好，并且可能会让用户感到害怕。因此，除非你很匆忙，否则你应该努力提供一个友好且更合适的标题。

### 实践学习：显示消息的标题

- 1. To display a caption for the message box, change the MessageBox() call as follows:
- 1. 要为消息框显示标题，请按如下方式更改 MessageBox() 调用：

```
BOOL CExerciseApp::InitInstance()
{
    CWnd *Msg = new CWnd;
    Msg->MessageBox("The name you entered is not in our records.\n"
                    "If you think there is a mistake, please contact HR.\n"
                    "You can also send an email to humanres@functionx.com",
)
```

