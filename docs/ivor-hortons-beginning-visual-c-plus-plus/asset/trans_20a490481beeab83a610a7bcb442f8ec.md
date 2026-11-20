

将类从DLL导出的方法是修改Elements.h中的类定义，在每个类名前添加MFC宏AFX_EXT_CLASS，如下所示，以CLine类为例：

```
// Class defining a line object
class AFX_EXT_CLASS CLine: public CElement
{
   // Details of the class definition as before...
};
```

AFX_EXT_CLASS宏指示该类将从DLL导出。其效果是使完整的类可供任何使用该DLL的程序访问，并自动允许访问类公共接口中的任何数据和函数。

当AFX_EXT_CLASS出现在扩展DLL中时，它被定义为__declspec(dllexport)；否则，它被定义为__declspec(dllimport)。这意味着你可以使用同一个宏来从DLL导出实体并将实体导入应用程序。但是，__declspec和__dllimport属性提供了一种更通用的机制，用于在DLL中导出和导入实体，无论你的DLL是否为MFC扩展都可以使用，因此我将在示例中使用这些属性，而不是仅适用于MFC的AFX_EXT_CLASS。

以下是如何使用__declspec(dllexport)从DLL导出CLine类的示例：

```
// Macro to make the code more readable
#define SKETCHER_API __declspec(dllexport)

// Class defining a line object
class SKETCHER_API CLine: public CElement
{
   // Details of the class definition as before...
};
```

你需要以与CLine类完全相同的方式，将SKETCHER_API添加到所有其他形状类中，包括基类CElement。为什么有必要从DLL导出CElement类？毕竟，程序只创建从CElement派生的类的对象，而不创建CElement类本身的对象。一个原因是，你已声明了CElement的公共成员，这些成员构成了派生形状类接口的一部分，并且几乎肯定会被使用该DLL的程序所需要。如果不导出CElement类，GetBoundRect()之类的函数将不可用。另一个原因是，你在Sketcher中创建了CElement或CElement*类型的变量，因此需要提供类定义才能编译此类定义。

你已完成将形状类添加到DLL所需的一切工作。剩下的就是编译并链接项目以创建DLL。

## 生成DLL

生成DLL的方式与生成任何其他项目完全相同——使用“生成”➤“生成解决方案”菜单选项或选择相应的工具栏按钮。不过，生成的输出略有不同。对于调试生成，你可以在项目文件夹的debug子文件夹中查看生成的文件；对于发布生成，则在release子文件夹中查看。DLL的可执行代码包含在文件ExtDLLExample.dll中。运行使用该DLL的程序时，此文件必须可用。文件ExtDLLExample.lib是一个导入库文件，包含从DLL导出的项目的定义，链接使用该DLL的程序时，链接器必须能够访问此文件。

> 注意 如果发现DLL生成失败，原因是Elements.cpp包含对Sketcher.h的#include指令，只需将其删除即可。在我的系统中，类向导在创建CElement类的代码时添加了对Sketcher.h的#include指令，但这并非必需。

## 从DLL导入类

现在，Sketcher程序中不再包含形状类的信息，因为你已将包含类定义和实现的文件移动到了DLL项目中。但是，编译器仍需知道形状类的来源，才能编译Sketcher项目的代码。Sketcher应用程序需要包含一个头文件，该头文件定义了要从DLL导入的类。它还必须通过对类定义使用__declspec(dllimport)限定符，将这些类标识为项目外部的类。

实现此目的的一个简单方法是修改DLL项目中的Elements.h文件，使其也可用于Sketcher项目。你需要的是：Elements.h中的类定义在DLL项目中时使用__declspec(dllexport)限定，在Sketcher项目中时使用__declspec(dllimport)限定。你可以通过用以下内容替换Elements.h中SKETCHER_API符号的#define宏来实现这一点：

```
#ifdef ELEMENT_EXPORTS
#define SKETCHER_API __declspec(dllexport)
#else
#define SKETCHER_API __declspec(dllimport)
#endif
```

如果定义了符号ELEMENT_EXPORTS，则SKETCHER_API将被替换为__declspec(dllexport)；否则，它将被替换为__declspec(dllimport)。Sketcher中未定义ELEMENT_EXPORTS，因此在Sketcher中使用该头文件将实现你想要的效果。你只需要在ExtDLLExample项目中定义ELEMENT_EXPORTS。你可以通过在DLL项目的stdafx.h头文件中添加以下内容来实现，该内容应紧跟在#pragma once指令之后：

```
#define ELEMENT_EXPORTS
```

现在你可以重新生成DLL项目了。

## 在Sketcher中使用扩展DLL

现在你已将新版本的Elements.h文件复制到项目中，应该通过右键单击解决方案资源管理器窗格中的“头文件”文件夹，并从上下文菜单中选择“添加”➤“现有项目”，将其重新添加到项目中。

重新生成Sketcher应用程序时，链接器需要将ExtDLLExample.lib文件标识为项目的依赖项，因为该文件包含有关DLL内容的信息。右键单击解决方案资源管理器窗格中的Sketcher，并在弹出菜单中选择“属性”。然后，你可以打开“链接器”文件夹，并在“属性”窗口的左窗格中选择“输入”。然后，将.lib文件的名称作为附加依赖项输入，如图20-6所示。

![](img/285328c3dc38864544b261ce1963585c_1229_0.png)

### 图20-6

图20-6显示了Sketcher调试版本的条目。DLL的.lib文件位于DLL项目文件夹中的Debug文件夹内。如果你创建Sketcher的发布版本，你还需要将发布版本的DLL及其.lib文件提供给链接器，因此你必须输入与Sketcher发布版本对应的DLL发布版本的.lib文件的完全限定名。属性所应用的文件在“属性”窗口的“配置”下拉列表框中选择。你只有一个外部依赖项，但必要时可以通过单击输入文本框右侧的按钮来输入多个。由于此处已输入.lib文件的完整路径，链接器不仅会知道ExtDLLExample.lib是外部依赖项，还会知道它的位置。

为了使Sketcher应用程序能够正确编译和链接，应用程序必须能够访问DLL的.lib文件。运行Sketcher时，需要.dll文件。为了使Windows在程序运行时能够找到并加载DLL，通常将DLL放在Windows System32文件夹中。如果不在此文件夹中，Windows会搜索包含可执行文件的文件夹（在此例中为Sketcher.exe）。如果不在那里，你会收到一条错误消息。为了避免不必要地占用System32文件夹，你可以将ExtDLLExample.dll从DLL项目的Debug文件夹复制到Sketcher的Debug文件夹。如果你再次生成Sketcher应用程序，你会发现存在一个问题。特别是，CSketcherDoc的Serialize()成员会导致LNK2001链接器错误。问题在于CArchive类的operator<<()成员。CArchive类中定义了支持CObject类型的此函数的一个版本，在Sketcher的原始版本中，编译器很乐意使用此函数在将CElement对象存储到列表容器之前对其进行反序列化。由于CElement类现在是从DLL导入的，这不再有效。但是，你可以很容易地绕过此问题。你可以将Serialize()函数中读取形状对象的代码更改为以下内容：

```
size_t elementCount(0); // Count of number of elements
CObject* pElement(nullptr); // Element pointer
ar >> elementCount; // retrieve the element count
// Now retrieve all the elements and store in the list
for(size_t i = 0 ; i < elementCount ; ++i)
{
ar >> pElement;
m_ElementList.push_back(static_cast<CElement*>(pElement));
}
```

现在，你将要反序列化的形状对象的地址存储为CObject*类型。然后在将其存储到列表之前，将其强制转换为CElement*类型。通过这些更改，Serialize()函数将能够编译并像以前一样工作。Sketcher现在应该与以前完全一样运行，只是现在它使用了你创建的DLL中的形状类。

## 使用DLL所需的文件

从你刚才在使用Sketcher程序中创建的DLL的上下文中所看到的情况可以得出结论：在程序中使用DLL需要三个文件可用，如下表所示。

| 扩展名 | 内容 |
|---|---|
| .h | 定义从DLL导出的那些项目，并使编译器能够正确处理使用该DLL的程序源代码中对这些项目的引用。需要将.h文件添加到使用该DLL的程序的源代码中。 |
| .lib | 以一种形式定义DLL导出的项目，使链接器在链接使用DLL的程序时能够处理对导出项目的引用。 |
| .dll | 包含DLL的可执行代码，当运行使用该DLL的程序时，Windows会加载该代码。 |

如果你计划以DLL的形式分发程序代码供其他程序员使用，则需要在包中分发所有三个文件。对于已经使用该DLL的应用程序，只需将.dll文件与使用它的.exe文件一起提供即可。

