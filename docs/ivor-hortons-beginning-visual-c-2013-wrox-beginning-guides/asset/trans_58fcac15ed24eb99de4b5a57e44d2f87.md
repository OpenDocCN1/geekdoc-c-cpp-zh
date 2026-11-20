

```cpp
#include "SketchDoc.h"
#include "PenDlg.h"
#include <propkey.h>
#ifdef _DEBUG
#define new DEBUG_NEW
#endif
// CSketchDoc
IMPLEMENT_DYNCREATE(CSketchDoc, CDocument)
// Message map and the rest of the file...
```

此宏将 CSketchDoc 的基类定义为 CDocument。这对于正确动态创建 CSketchDoc 对象（包括继承的成员）是必需的。

## Serialize() 函数

类实现中包含 Serialize() 函数的定义：

```cpp
void CSketchDoc::Serialize(CArchive& ar)
{
   if (ar.IsStoring())
   {
      // TODO: add storing code here
   }
   else
   {
      // TODO: add loading code here
   }
}
```

此函数序列化类的数据成员。传递给该函数的参数 ar 是 CArchive 类对象的引用。如果该类对象的 IsStoring() 成员用于将数据成员存储到文件中，则返回 TRUE；如果用于从先前存储的文档中读取数据成员，则返回 FALSE。

由于应用程序向导不知道文档包含什么数据，因此编写和读取这些信息的过程由你来完成，如注释所示。要了解如何操作，让我们更仔细地看一下 CArchive 类。

## CArchive 类

CArchive 类是驱动序列化机制的引擎。它提供了与 C++ 流操作等效的 MFC 实现，你在控制台程序示例中使用过这些操作来从键盘读取并向屏幕写入。CArchive 对象提供了一种机制，用于将对象流式传输到文件，或将其作为输入流恢复，在此过程中自动重构你的类的对象。

CArchive 对象有一个与之关联的 CFile 对象，后者为二进制文件提供磁盘输入/输出功能，并提供与物理文件的连接。在序列化过程中，CFile 对象负责处理文件输入和输出操作的所有具体细节，而 CArchive 对象则处理要写入的对象数据结构的逻辑，或从读取的信息中重构对象。只有在你自己构建 CArchive 对象时，才需要关心关联的 CFile 对象的细节。对于 Sketcher 中的文档，框架已经处理了它，并将其构建的 CArchive 对象 ar 传递给 CSketchDoc 中的 Serialize() 函数。当你为元素类实现序列化时，可以在添加到这些类的每个 Serialize() 函数中使用同一个对象。

CArchive 类为派生自 CObject 的类的对象以及一系列基本数据类型，分别重载了用于输入和输出操作的提取和插入运算符（>> 和 <<）。这些重载运算符适用于下表所示的对象类型和基本类型。

| 类型 | 定义 |
| :--- | :--- |
| bool | 布尔值，true 或 false |
| float | 标准单精度浮点数 |
| double | 标准双精度浮点数 |
| BYTE | 8 位无符号整数 |
| char | 8 位字符 |
| wchar_t | 16 位字符 |
| short | 16 位有符号整数 |
| int | 32 位有符号整数 |
| LONG 和 long | 32 位有符号整数 |
| LONGLONG | 64 位有符号整数 |
| ULONGLONG | 64 位无符号整数 |
| WORD | 16 位无符号整数 |
| DWORD 和 unsigned int | 32 位无符号整数 |
| CString | 定义字符串的 CString 对象 |
| SIZE 和 CSize | 定义大小的对象，作为 cx, cy 对 |
| POINT 和 CPoint | 定义点的对象，作为 x, y 对 |
| RECT 和 CRect | 通过其左上角和右下角定义矩形的对象 |
| CObject* | 指向 CObject 的指针 |

对于对象中的基本数据类型，你使用插入和提取运算符来序列化数据。要读取或写入你从 `CObject` 派生的可序列化类的对象，可以调用该对象的 `Serialize()` 函数，或使用提取或插入运算符。无论选择哪种方式，都必须在输入和输出中保持一致，因此你不应使用插入运算符输出对象，然后使用 `Serialize()` 函数将其读回，或者反之亦然。

当你在读取对象时不知道其类型时，例如文档元素列表中的指针情况，你必须只使用 `Serialize()` 函数。这会使虚函数机制发挥作用，以便在运行时确定所指向对象类型的适当 `Serialize()` 函数。

`CArchive` 对象要么用于存储对象，要么用于检索对象。`CArchive` 函数 `IsStoring()` 如果对象用于输出则返回 `TRUE`，如果对象用于输入则返回 `FALSE`。你在 `CSketchDoc` 的 `Serialize()` 成员中看到了此用法。

`CArchive` 类有许多其他与序列化过程详细机制相关的成员函数，但通常你不需要知道它们来使用序列化。

## 基于 CObject 的类的功能

当你的类从 MFC 类 `CObject` 派生时，有三个级别的功能可用。你的类获得的级别由你在类定义中使用的三个不同宏中的哪一个决定：

| 宏 | 功能 |
| :--- | :--- |
| DECLARE_DYNAMIC() | 运行时类信息支持 |
| DECLARE_DYNCREATE() | 运行时类信息和动态对象创建支持 |
| DECLARE_SERIAL() | 运行时类信息、动态对象创建和对象序列化支持 |

这些宏中的每一个都要求一个互补的宏，其名称使用前缀 `IMPLEMENT_` 而不是 `DECLARE_`，放置在包含类实现的文件中。如表所示，这些宏提供了逐级更多的功能，因此我将专注于第三个宏 `DECLARE_SERIAL()`，因为它提供了前面宏的所有功能以及更多。这是你应该在自己的类中用于启用序列化的宏。它要求将宏 `IMPLEMENT_SERIAL()` 添加到包含类实现的文件中。

你可能会好奇，为什么文档类使用 `DECLARE_DYNAMIC()` 而不是 `DECLARE_SERIAL()`。`DECLARE_DYNAMIC()` 宏提供了在其中出现的类的对象动态创建的功能。`DECLARE_SERIAL()` 宏提供了类的序列化功能，以及类对象的动态创建，因此它包含了 `DECLARE_DYNAMIC()` 的效果。你的文档类不需要序列化，因为框架只需合成文档对象，然后恢复其数据成员的值；但是，文档的数据成员确实需要可序列化，因为这是用于存储和检索它们的过程。

## 向类添加序列化的宏

在基于 CObject 的类的定义中使用 DECLARE_SERIAL() 宏后，你可以获得 CObject 提供的序列化支持。这包括在调试模式中包含内存泄漏检测的特殊 new 和 delete 运算符。你不需要做任何事情来使用此功能，因为它会自动工作。该宏要求将类名指定为参数，因此对于 CElement 类的序列化，你将在类定义中添加以下行：

```
DECLARE_SERIAL(CElement)
```

> 注意 这里不需要分号，因为这是一个宏，而不是 C++ 语句。

无论你在类定义中的哪个位置放置宏，但如果你始终将其放在第一行，你就始终能够验证它是否存在，即使类定义涉及大量代码行。

你在类实现文件中放置的 IMPLEMENT_SERIAL() 宏需要三个参数。第一个参数是类名，第二个是直接基类的名称，第三个参数是一个无符号 32 位整数，用于标识你的程序的架构号或版本号。此架构号允许序列化过程防范可能出现的问题：如果你用一个版本的程序写入对象，然后用另一个版本的程序读取它们，而其中的类可能不同。

例如，你可以将以下行添加到包含 CElement 类实现的源文件中：

```
IMPLEMENT_SERIAL(CElement, CObject, 1001)
```

如果你随后修改类定义，则会将架构号更改为不同的值，例如 1002。如果程序尝试读取与当前活动程序中的架构号不同的架构号所写入的数据，则会抛出异常。此宏的最佳位置是 .cpp 文件中 #include 指令和任何初始注释之后的第一行。

当 CObject 是间接基类时，例如 CLine 类的情况，层次结构中的每个类都必须添加序列化宏，以便顶层类的序列化能够工作。为了使 CLine 中的序列化工作，还必须将宏添加到 CElement。

## 序列化的工作原理

序列化文档的整体过程以简化形式在图 17-1 中说明。

