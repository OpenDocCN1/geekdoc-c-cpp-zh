

这里，你可以看到三个单选按钮，分别对应我之前讨论过的三种基于 MFC 的 DLL 类型。你应该选择第三个选项，如图所示。

第一组三个单选按钮下方的两个复选框允许你在 DLL 中包含支持自动化（Automation）和 Windows 套接字（Windows sockets）的代码。这两者都是 Windows 程序中的高级功能，因此在这里你都不需要它们。自动化提供了将一个应用程序中创建和管理的对象托管到另一个应用程序中的潜在可能性。Windows 套接字提供类和功能，使你的程序能够通过网络进行通信，但你不会涉及此内容，因为这超出了本书的范围。你可以单击“完成”按钮，完成项目的创建。

既然 MFC DLL 向导已经完成了它的工作，你现在可以查看它为你生成的代码。如果你查看“解决方案资源管理器”窗格中的项目内容，你会发现 MFC DLL 向导生成了多个文件，包括一个包含其他文件描述的 .txt 文件。你可以在 .txt 文件中阅读它们各自的用途，但下表中显示的两个文件是当前最感兴趣的。

| 文件名 | 内容 |
| :--- | :--- |
| dllmain.cpp | 此文件包含函数 DllMain()，是 DLL 的主源文件。 |
| ExtDllExample.def | 此文件中的信息在编译期间使用。它包含 DLL 的名称，你还可以向其中添加 DLL 中那些将由使用 DLL 的程序访问的项目的定义。在示例中，你将使用一种替代且稍微简单的方法来识别此类项目。 |

当你的 DLL 被加载时，首先发生的事情是执行 DllMain()，因此你也许应该先看看它。

## 了解 DllMain()

如果你查看 dllmain.cpp 的内容，你会发现 MFC DLL 向导为你生成了一个 DllMain() 版本，如下所示：

```
extern "C" int APIENTRY
DllMain(HINSTANCE hInstance, DWORD dwReason, LPVOID lpReserved)
{
    // Remove this if you use lpReserved
    UNREFERENCED_PARAMETER(lpReserved);

    if (dwReason == DLL_PROCESS_ATTACH)
    {
        TRACE0("EXTDLLExample.DLL Initializing!\n");

        // Extension DLL one-time initialization
        if (!AfxInitExtensionModule(ExtDllExampleDLL, hInstance))
            return 0;

// Insert this DLL into the resource chain
// NOTE: If this Extension DLL is being implicitly linked to by
// an MFC Regular DLL (such as an ActiveX Control)
// instead of an MFC application, then you will want to
// remove this line from DllMain() and put it in a Separate DLL
// function exported from this Extension DLL. The Regular DLL
// can then explicitly call that function to initialize this
// Extension DLL.
// Otherwise,
// the CDynLinkLibrary object will not be attached to the
// Regular DLL's resource chain, and serious problems will
// result.
}
new CDynLinkLibrary(ExtDllExampleDLL);
else if (dwReason == DLL_PROCESS_DETACH)
{
    TRACE0("EXTDLLExample.DLL Terminating!\n");
    // Terminate the library before destructors are called
    AfxTermExtensionModule(ExtDllExampleDLL);
}
return 1; // ok
```

调用 DllMain() 时会传递三个参数。第一个参数 hInstance 是由 Windows 创建的句柄，用于标识 DLL。Windows 下的每个任务都有一个用于唯一标识它的实例句柄。第二个参数 dwReason 指示调用 DllMain() 的原因。你可以在 DllMain() 的 if 语句中看到对该参数的测试。第一个 if 测试值 DLL_PROCESS_ATTACH，该值指示程序即将使用 DLL，第二个 if 测试值 DLL_PROCESS_DETACH，该值指示程序已使用完 DLL。第三个参数是一个保留供 Windows 使用的指针，因此你可以忽略它。

当程序首次使用 DLL 时，它会被加载到内存中，并且 DllMain() 函数会以 dwReason 参数设置为 DLL_PROCESS_ATTACH 的方式执行。这会导致调用 Windows API 函数 AfxInitExtensionModule() 来初始化 DLL，并在堆上创建类 CDynLinkLibrary 的一个对象。Windows 使用此类的对象来管理扩展 DLL。如果你需要添加自己的初始化，可以将其添加到此块的末尾。你为 DLL 所需的任何清理操作都可以添加到第二个 if 语句的块中。

## 将类添加到扩展 DLL

你将使用 DLL 来包含 Sketcher 形状类的实现。将文件 Elements.h 和 Elements.cpp 从包含 Sketcher 源代码的文件夹移动到包含 DLL 的文件夹。确保你是移动文件而不是复制文件。因为 DLL 将为 Sketcher 提供形状类，所以你不希望将它们留在 Sketcher 的源代码中。

将 Elements.cpp 复制到 DLL 项目后，你还需要将其从 Sketcher 项目中删除。为此，打开 Sketcher 项目，在“解决方案资源管理器”窗格中单击文件 Elements.cpp 将其选中，然后按 Delete 键。如果不这样做，当你尝试编译项目时，编译器会抱怨找不到该文件。按照相同的过程，从“解决方案资源管理器”窗格的“头文件”文件夹中删除 Elements.h。

现在你需要将 Elements.h 和 Elements.cpp 添加到扩展 DLL 项目中，因此打开 ExtDLLExample 项目，选择菜单选项“项目”➤“添加现有项目”，并在对话框的列表框中选择文件 Elements.cpp 和 Elements.h，如图 20-5 所示。

你可以在“添加现有项目”对话框中按住控制键的同时从文件列表中选择，以在一步内添加多个文件。最终，你应该在“解决方案资源管理器”窗格中看到已添加的文件，并在项目的“类视图”窗格中看到所有形状类。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1226_0.png)

图 20-5

形状类使用你在文件 SketcherConstants.h 中定义的常量 VERSION_NUMBER 和 SELECT_COLOR，因此请将这些定义从 Sketcher 项目文件夹中的 SketcherConstants.h 文件复制到包含 DLL 的文件夹中的 Elements.cpp 文件；你可以将它们放在 #include 指令之后。请注意，VERSION_NUMBER 和 SELECT_COLOR 变量仅由形状类使用，因此你可以从 Sketcher 程序使用的 SketcherConstants.h 文件中删除它们，或者将它们注释掉。

## 从扩展 DLL 导出类

DLL 中可由使用它的程序访问的实体集合称为 DLL 的接口。将对象作为 DLL 接口的一部分的过程称为导出对象，而访问从 DLL 导出的对象的过程称为导入对象。

DLL 中定义的、将在使用它的程序中可访问的类名称必须以某种方式进行标识，以便在程序和 DLL 之间建立适当的链接。如前所述，实现此目的的一种方法是向 DLL 的 .def 文件添加信息。这涉及向 DLL 添加所谓的修饰名称，并将每个修饰名称与一个称为序数的唯一标识数值相关联。对象的修饰名称是由编译器生成的名称，它在你为对象指定的名称中添加一个额外字符串。这个额外字符串提供关于对象类型的信息，或者（例如在函数的情况下）提供关于函数参数类型的信息。其中，它确保所有内容都有唯一标识符，并使链接器能够区分重载函数。

获取修饰名称并为从 DLL 导出的项目分配序数需要大量工作，既不是最佳方法也不是最简单的方法。一种更简单的方法来识别你想要
