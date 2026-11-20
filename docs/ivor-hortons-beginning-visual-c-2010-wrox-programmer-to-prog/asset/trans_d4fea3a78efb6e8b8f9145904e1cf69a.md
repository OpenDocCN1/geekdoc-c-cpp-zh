

要将类从 DLL 导出，需要修改 Elements.h 中的类定义，在每个类名前添加 MFC 宏 AFX_EXT_CLASS，如下面针对 CLine 类所示：

```
// Class defining a line object
class AFX_EXT_CLASS CLine: public CElement
{
// Details of the class definition as before...
};
```

AFX_EXT_CLASS 宏指示该类将从 DLL 导出。其效果是使完整的类可供任何使用该 DLL 的程序访问，并自动允许访问类公共接口中的任何数据和函数。

AFX_EXT_CLASS 在扩展 DLL 中出现时定义为 __declspec(dllexport)，否则定义为 __declspec(dllimport)。这意味着你可以使用同一个宏来从 DLL 导出实体并将实体导入应用程序。但是，dllexport 和 dllimport 属性提供了一种更通用的机制，用于在 DLL 中导出和导入实体，无论你的 DLL 是否为 MFC 扩展都可以使用，因此我在示例中将使用这些属性，而不是仅适用于 MFC 的 AFX_EXT_CLASS。

以下是如何使用 __declspec(dllexport) 从 DLL 导出 CLine 类：

```
// Macro to make the code more readable
#define SKETCHER_API __declspec(dllexport)

// Class defining a line object
class SKETCHER_API CLine: public CElement
{
// Details of the class definition as before...
};
```

你需要以与 CLine 类完全相同的方式，将 SKETCHER_API 添加到所有其他形状类中，包括基类 CElement。为什么有必要从 DLL 导出 CElement？毕竟，程序只创建从 CElement 派生的类的对象，而不创建 CElement 类本身的对象。一个原因是，你已声明了 CElement 的公共成员，这些成员构成了派生形状类接口的一部分，并且几乎肯定会被使用该 DLL 的程序所需。如果不导出 CElement 类，GetBoundRect() 等函数将不可用。另一个原因是，你在 Sketcher 中创建了 CElement 或 CElement* 类型的变量，因此需要类定义才能使此类定义编译通过。

你已完成将形状类添加到 DLL 所需的一切工作。剩下的就是编译并链接项目以创建 DLL。

## 生成 DLL

生成 DLL 的方式与生成任何其他项目完全相同——使用“生成”➤“生成解决方案”菜单选项或选择相应的工具栏按钮。不过，生成的输出略有不同。对于调试生成，你可以在项目文件夹的 debug 子文件夹中查看生成的文件；对于发布生成，则在 release 子文件夹中查看。DLL 的可执行代码包含在文件 ExtDLLExample.dll 中。运行使用该 DLL 的程序需要此文件可用。文件 ExtDLLExample.lib 是一个导入库文件，包含从 DLL 导出的项目的定义，链接使用该 DLL 的程序时，链接器必须能够访问此文件。

注意 如果发现 DLL 生成失败，因为 Elements.cpp 包含针对 Sketcher.h 的 #include 指令，只需将其删除即可。在我的系统中，类向导在创建 CElement 类的代码时添加了针对 Sketcher.h 的 #include 指令，但这并非必需。

## 从 DLL 导入类

现在 Sketcher 程序中没有形状类的信息了，因为你已将包含类定义和实现的文件移到了 DLL 项目。但是，编译器仍需要知道形状类来自何处，才能编译 Sketcher 程序的代码。Sketcher 应用程序需要包含一个头文件，该头文件定义了要从 DLL 导入的类。它还必须使用 __declspec(dllimport) 限定符将类标识为项目外部。

实现此目的的一个简单方法是修改 DLL 项目中的 Elements.h 文件，使其也可用于 Sketcher 项目。你需要的是：Elements.h 中的类定义在 DLL 项目中使用 __declspec(dllexport) 限定，在 Sketcher 项目中使用 __declspec(dllimport) 限定。你可以通过将 Elements.h 中 SKETCHER_API 符号的 #define 宏替换为以下内容来实现这一点：

```
#ifdef ELEMENT_EXPORTS
#define SKETCHER_API __declspec(dllexport)
#else
#define SKETCHER_API __declspec(dllimport)
#endif
```

如果定义了符号 ELEMENT_EXPORTS，则 SKETCHER_API 将被替换为 __declspec(dllexport)；否则，将被替换为 __declspec(dllimport)。Sketcher 中未定义 ELEMENT_EXPORTS，因此在 Sketcher 中使用该头文件将达到你想要的效果。你只需在 ExtDLLExample 项目中定义 ELEMENT_EXPORTS。你可以通过在 DLL 项目的 stdafx.h 头文件中添加以下内容来实现，紧跟在 #pragma once 指令之后：
#define ELEMENT_EXPORTS

现在你可以重新生成 DLL 项目了。

## 在 Sketcher 中使用扩展 DLL

现在你已将新版本的 Elements.h 文件复制到项目中，应该通过右键单击解决方案资源管理器窗格中的“头文件”文件夹，并从上下文菜单中选择“添加”➤“现有项目”，将其重新添加到项目中。

重新生成 Sketcher 应用程序时，链接器需要将 ExtDLLExample.lib 文件标识为项目的依赖项，因为该文件包含有关 DLL 内容的信息。右键单击解决方案资源管理器窗格中的 Sketcher，并从弹出菜单中选择“属性”。然后，你可以打开“链接器”文件夹，并在属性窗口左侧窗格中选择“输入”。接着，将 .lib 文件的名称作为附加依赖项输入，如图 20-6 所示。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1229_0.png)

图 20-6

图 20-6 显示了 Sketcher 调试版本的条目。DLL 的 .lib 文件位于 DLL 项目文件夹内的 Debug 文件夹中。如果你创建 Sketcher 的发布版本，还需要链接器能够访问发布版本的 DLL 及其 .lib 文件，因此你必须输入 DLL 发布版本的 .lib 文件的完全限定名称，对应于 Sketcher 的发布版本。属性适用的文件在属性窗口的“配置”下拉列表框中选择。你只有一个外部依赖项，但必要时可以通过单击输入文本框右侧的按钮来输入多个。由于此处已输入 .lib 文件的完整路径，链接器不仅会知道 ExtDLLExample.lib 是外部依赖项，还会知道它在哪里。

为了使 Sketcher 应用程序能够正确编译和链接，DLL 的 .lib 文件必须可供应用程序使用。运行 Sketcher 时，需要 .dll 文件。为了使 Windows 在程序运行时能够找到并加载 DLL，通常将 DLL 放在 Windows System32 文件夹中。如果不在此文件夹中，Windows 会搜索包含可执行文件的文件夹（在此例中为 Sketcher.exe）。如果不在那里，你会收到一条错误消息。为了避免不必要地杂乱 System32 文件夹，你可以将 ExtDLLExample.dll 从 DLL 项目的 Debug 文件夹复制到 Sketcher 的 Debug 文件夹。如果你再次生成 Sketcher 应用程序，会发现存在一个问题。特别是，CSketcherDoc 的 Serialize() 成员会导致 LNK2001 链接器错误。问题出在 CArchive 类的 operator<<() 成员上。CArchive 类中定义了支持 CObject 类型的此函数的一个版本，在 Sketcher 的原始版本中，编译器很乐意使用它在将 CElement 对象存储在列表容器之前对其进行反序列化。现在 CElement 类已从 DLL 导入，这不再有效。但是，你可以很容易地绕过此问题。你可以更改 Serialize() 函数中读取形状对象的代码，如下所示：

```
size_t elementCount(0);        // Count of number of elements
CObject* pElement(nullptr);    // Element pointer
ar >> elementCount;            // retrieve the element count
// Now retrieve all the elements and store in the list
for(size_t i = 0 ; i < elementCount ; ++i)
{
  ar >> pElement;
  m_ElementList.push_back(static_cast<CElement*>(pElement));
}
```

现在，你将要反序列化的形状对象的地址存储为 CObject* 类型。然后在将其存储在列表之前，将其强制转换为 CElement* 类型。有了这些更改，Serialize() 函数将像以前一样编译并正常工作。Sketcher 现在应该完全像以前一样运行，只是现在它使用 DLL 中的形状类。你已创建。

## 使用 DLL 所需的文件

根据你刚才在使用 Sketcher 程序中创建的 DLL 的上下文中所看到的内容，可以得出结论：在程序中使用 DLL 必须提供三个文件，如下表所示。

| 扩展名 | 内容 |
|---|---|
| .h | 定义从 DLL 导出的项目，并使编译器能够正确处理使用 DLL 的程序源代码中对这些项目的引用。使用 DLL 的程序的源代码中需要添加 .h 文件。 |
| .lib | 以一种形式定义 DLL 导出的项目，使链接器在链接使用 DLL 的程序时能够处理对导出项目的引用。 |
| .dll | 包含 DLL 的可执行代码，当运行使用 DLL 的程序时，Windows 会加载该代码。 |

如果你计划以 DLL 形式分发程序代码供其他程序员使用，则需要在包中分发所有三个文件。对于已经使用 DLL 的应用程序，只需将 .dll 文件与使用它的 .exe 文件一起提供即可。

