

对于你的应用程序，你只需要向派生窗口类添加一个构造函数。这样你就可以为窗口指定一个标题栏，以适应应用程序上下文：

```
class COurWnd: public CFrameWnd
{
public:
    // Constructor
    COurWnd()
    {
        Create(0, L"Our Dumb MFC Application");
    }
};
```

你在构造函数中调用的 Create() 函数是从基类继承的。它创建窗口，并将其附加到正在创建的 COurWnd 对象。请注意，COurWnd 对象与 Windows 显示的窗口并非同一事物——类对象和物理窗口是不同的实体。

Create() 函数的第一个参数值 0，指定你希望为窗口使用基类的默认属性——你可能还记得，在本章前面直接使用 Windows API 的示例中，你需要定义窗口属性。第二个参数指定用于窗口标题栏的窗口名称。你不会惊讶地发现，函数 Create() 还有其他参数，但它们都有相当令人满意的默认值，因此你可以在这里忽略它们。

## 完成程序

已为应用程序定义了窗口类后，你可以在 COurApp 类中编写 InitInstance() 函数：

```
BOOL COurApp::InitInstance(void)
{
    // Construct a window object in the free store
    m_pMainWnd = new COurWnd;
    m_pMainWnd->ShowWindow(m_nCmdShow); // ...and display it
    return TRUE;
}
```

这将重写基类 CWinApp 中定义的虚函数，如前所述，它由 MFC 库自动提供的 WinMain() 函数调用。InitInstance() 函数使用 operator new 在自由存储区为应用程序构造一个主窗口对象。你将返回的地址存储在变量 m_pMainWnd 中，它是你类 COurApp 的继承成员。其效果是窗口对象由应用程序对象拥有。你甚至不需要担心释放所创建对象的内存——提供的 WinMain() 函数会处理任何必要的清理工作。

对于一个完整（尽管相当有限）的程序，你还需要定义一个应用程序对象。我们的应用程序类 COurApp 的实例必须在 WinMain() 执行之前存在，因此你必须使用以下语句在全局作用域中声明它：

```
COurApp AnApplication; // Define an application object
```

该对象需要在全局作用域中存在的原因是，它就是应用程序，而应用程序需要在开始执行之前存在。MFC 提供的 WinMain() 函数调用应用程序对象的 InitInstance() 成员函数来构造窗口对象，因此隐式地假设应用程序对象已经存在。

## 最终产品

既然你已经看完了所有代码，可以将其添加到项目的 Ex12_02.cpp 源文件中。在 Windows 程序中，类通常定义在 .h 文件中，而类定义内未定义的成员函数则定义在 .cpp 文件中。不过，你的应用程序非常简短，因此不妨将所有内容都放在一个 .cpp 文件中。这样做的好处是，你可以一起查看所有内容。程序代码结构如下：

```
// Ex12_02.cpp An elementary MFC program
//#include <afxwin.h> // For the class library

// Application class definition
class COurApp:public CWinApp
{
public:
    virtual BOOL InitInstance();
};

// Window class definition
class COurWnd:public CFrameWnd
{
public:
    // Constructor
    COurWnd()
    {
        Create(0, L"Our Dumb MFC Application");
    }
};

// Function to create an instance of the main application window
BOOL COurApp::InitInstance(void)
{
    // Construct a window object in the free store
    m_pMainWnd = new COurWnd;
    m_pMainWnd->ShowWindow(m_nCmdShow); // ...and display it
    return TRUE;
}

// Application object definition at global scope
COurApp AnApplication; // Define an application object
```

这就是你所需要的全部。看起来有点奇怪，因为没有出现 WinMain() 函数，但如前所述，MFC 库提供了一个 WinMain() 函数。

## 工作原理

现在你可以开始了，构建并运行应用程序。选择“生成”▶“生成 Ex12_02.exe”菜单项，单击相应的工具栏按钮，或直接按 Ctrl+Shift+B 生成解决方案。你应该会得到干净的编译和链接，在这种情况下，可以按 Ctrl+F5 运行它。你的最小 MFC 程序如图 12-6 所示。

![](img/285328c3dc38864544b261ce1963585c_881_0.png)

图 12-6

你可以通过拖动边框来调整窗口大小，移动整个窗口，并以通常的方式最小化或最大化它。程序支持的唯一其他功能是“关闭”，你可以使用系统菜单、窗口右上角的“关闭”按钮，或直接按 Alt+F4 键。它看起来不怎么样，但考虑到代码行数如此之少，这已经相当令人印象深刻了。

## 使用 Windows 窗体

Windows 窗体是一种表示某种窗口的实体。这里所说的窗口，是指最一般意义上的窗口，即屏幕上可以是按钮、对话框、普通窗口或任何其他可见 GUI 组件的区域。Windows 窗体由 System::Windows::Forms::Form 类的子类封装，但你最初不需要太担心这一点，因为创建窗体的所有代码都是自动生成的。为了看看这有多容易，请使用 Windows 窗体创建一个带有标准菜单的基本窗口。

## 尝试一下：Windows 窗体应用程序

在“新建项目”对话框中选择 CLR 项目类型，并将 Windows 窗体应用程序作为项目模板。将项目名称输入为 Ex12_03。单击“确定”按钮后，应用程序向导将生成 Windows 窗体应用程序的代码，并显示包含窗体的设计窗口，窗体显示方式与应用程序中显示的一样。如图 12-7 所示。

现在，你可以在设计窗格中以图形方式对窗体进行更改，更改会自动反映到创建窗体的代码中。首先，你可以用鼠标光标拖动窗体的底部角落以增大窗体窗口的大小。你也可以更改标题栏中的文本——在窗体的客户区右键单击，并从上下文菜单中选择“属性”。这将显示“属性”窗口，允许你更改窗体的属性。从设计窗格右侧的属性列表中选择“文本”，然后在显示属性值的相邻列中输入新的标题栏文本——我输入了 A Simple Form Window。按 Enter 键后，新文本将出现在窗体的标题栏中。

为了看看向窗体窗口添加内容是多么容易，请显示“工具箱”窗格——如果存在，请选择窗口右侧的选项卡，或按 Ctrl+Alt+X，或从“视图”菜单中选择“工具箱”。在“菜单和工具栏”列表中找到 MenuStrip 选项，并将其拖到“设计”选项卡窗格中的窗体窗口上。右键单击出现在窗体窗口下方的 MenuStrip1，并从弹出菜单中选择“插入标准项”。然后，窗体窗口中的菜单将填充标准的“文件”、“编辑”、“工具”和“帮助”菜单，每个菜单都包含其下拉菜单项列表。此操作的结果如图 12-8 所示。

![](img/285328c3dc38864544b261ce1963585c_882_0.png)

## 工作原理

如果按 Ctrl+Shift+B 生成项目，然后按 Ctrl+F5 执行，你将看到显示完整菜单的窗体窗口。当然，菜单项没有任何功能，因为你尚未添加处理单击它们所产生事件的代码，但标题栏右端的图标可以正常工作，因此你可以关闭应用程序。你将在本书后面部分进一步了解如何开发 Windows 窗体应用程序，包括事件处理。

## 摘要

在本章中，你已经了解了使用 Visual C++ 2010 创建基本 Windows 应用程序的三种不同方法。你现在应该对这三种方法之间的基本差异有所了解。在本书后面的章节中，你将深入探讨如何使用 MFC 和 Windows 窗体开发应用程序。

