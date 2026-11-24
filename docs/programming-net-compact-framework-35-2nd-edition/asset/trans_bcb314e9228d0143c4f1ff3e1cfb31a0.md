

## 3.5.1 在 DLL 中声明 C++ 函数

编写自己的本机 DLL 时面临的一个挑战是，你可以使用两种语言：C 和 C++。每种语言都有其问题，但为了简化问题，我们假设使用 C++。编译器使用文件扩展名来确定所使用的语言：扩展名 .c 表示 C 语言，扩展名 .cpp 表示 C++。在移植较旧的 C 语言源代码时，更改文件扩展名并重新生成，以使代码符合我们在此处描述的声明。

我们还应该提到，我们在此处关注的是声明公共、导出的 DLL 函数。默认情况下，DLL 中的函数是私有的。UNIX 程序员可能会注意到，这与 UNIX 共享库中函数的处理方式不同，在 UNIX 共享库中，所有函数都是公共的。在所有版本的 Windows 中，DLL 中的函数默认是私有的，除非它被导出。只有导出的函数才对外部可见，在当前上下文中，这意味着 .NET Compact Framework 应用程序和 .NET Compact Framework DLL 的托管代码。

理解函数声明细节的最佳方法是研究示例。以下函数 ShowInt32ByVal 取自 ShowParam 示例。它显示了在 DLL 中声明导出 C++ 函数所需的所有元素。

```
extern "C" __declspec(dllexport)
void WINAPI ShowInt32ByVal(LONG val)
{
    WCHAR wch[18];
    wsprintf(wch, L"ShowInt32ByVal = %d", val);
    MessageBox(NULL, wch, plibName, 0);
}
```

第一行的 extern "C" 部分告诉 C++ 编译器关闭名称修饰（有时称为名称装饰），这使得你的 C++ 程序中可以重载函数名。虽然名称修饰在编写由其他 C++ 代码调用的 C++ 代码时很有帮助，但它会妨碍编写可以从托管代码调用的 C++ 代码。例如，ShowInt32ByVal 函数被 extern 声明重命名为 ?ShowInt32ByVal@@YAXH@Z（这凸显了为什么这被称为名称修饰）。

第一行的 __declspec(dllexport) 部分告诉 C++ 编译器导出函数。这是必需的，因为默认情况下所有函数都是私有且隐藏的。导出函数使其可见——因此可以从 DLL 外部调用。

WINAPI 声明也是必需的，但它隐藏了一个重要元素：调用约定。调用约定很重要，因为如果使用错误的调用约定，函数调用注定会失败。花时间试图弄清楚为什么函数失败，却发现使用了错误的调用约定，这是一种令人沮丧的经历。

调用约定描述了编译器如何在函数之间传递参数，以及函数调用后由谁清理堆栈。在较旧的 Windows 代码中，你有时会看到 PASCAL 关键字，作为 16 位 Windows 中使用的调用约定的提醒。（有些人认为这意味着 Microsoft 用 Pascal 实现了 Windows——一个奇怪的想法，因为 Borland，Microsoft 的死对头，拥有更好的 Pascal 编译器。）对 Win32 程序员来说，两个有趣的调用约定由 CDECL 和 STDCALL 声明表示（它们是编译器本机 __cdecl 和 __stdcall 声明的可移植别名）。

桌面和设备在此处分道扬镳。桌面上 Win32 函数调用的标准是 STDCALL 调用约定，而在 Windows CE 上，标准调用约定是 CDECL。为了允许在这两个环境之间创建可移植的 Win32 代码，Microsoft 提供了 WINAPI 调用约定声明。在桌面上，它定义为 STDCALL，而在 Windows CE 下，该声明定义为 CDECL。

## LISTING 3.5: ShowParam.cpp 显示按引用和按值调用的值的代码

```
// ShowParam.cpp - Display various .NET data types both
// by reference and by value.
//
// File Location: \Yaodurant\CPP\PlatformInvoke\ShowParam
//
// Code from .NET Compact Framework Programming with C#_
// Authored by Paul Yao and David Durant.
//

#include "stdafx.h"
#include "showparam.h"

LPWSTR plibName = L"ShowParam - Win32 DLL";

BOOL APIENTRY
DllMain(HANDLE hModule,
DWORD ul_reason_for_call,
LPVOID lpReserved)
{
    return TRUE;
}
```

```
// ShowBooleanByVal - Display Boolean value passed by value.
//
extern "C" __declspec(dllexport)
void WINAPI ShowBooleanByVal(BYTE val)
{
    WCHAR wch[128];
    wsprintf(wch, L"BoolByVal = %d", val);
    MessageBoxW(NULL, wch, plibName, 0);
}
```

```
// ShowBooleanByRef - Display Boolean value passed by reference.
//
extern "C" __declspec(dllexport)
void WINAPI ShowBooleanByRef(BYTE * val)
{
    WCHAR wch[128];
    wsprintf(wch, L"BoolByRef = %d", *val);
    MessageBoxW(NULL, wch, plibName, 0);
}
```

```
// ShowByteByVal - Display Byte value passed by value.
//
extern "C" __declspec(dllexport)
void WINAPI ShowByteByVal(BYTE val)
{
    WCHAR wch[128];
    wsprintf(wch, L"ShowByteByVal = %d", val);
    MessageBoxW(NULL, wch, plibName, 0);
}
```

```
// ShowByteByRef - Display Byte value passed by reference.
//
extern "C" __declspec(dllexport)
void WINAPI ShowByteByRef(BYTE * val)
{
    WCHAR wch[128];
    wsprintf(wch, L"ShowByteByRef = %d", *val);
    MessageBoxW(NULL, wch, plibName, 0);
}
```

```
// ...
// Portion omitted from book text
// ...
```

## 3.6 手动 P/Invoke 参数传递

如我们所示，.NET Compact Framework 对调用本机代码的内置支持是合理的，但它有局限性。当你处理指向结构的指针时——尤其是当结构包含引用类型或数组时——你就会遇到这些限制。当你调用返回链表、任意大小的数组或其他十几种情况的函数时，也会遇到这些限制。

为了处理这些更复杂的参数类型，你需要一种更复杂的方式来传递参数。这些技术需要更多工作，因为你控制数据如何发送到和从跨越托管/本机边界的函数调用中检索的具体细节。这些技术有两个元素：IntPtr 数据类型和 Marshal 类。

以前我们将 IntPtr 用于句柄，这是操作系统用作“魔法”数字以标识系统对象的 Win32 API 的遗留物。IntPtr 提供了另一种形式的魔法：保存本机指针。IntPtr 变量可用于保存指针；运行时不允许对 IntPtr 变量进行指针运算；为此，你必须转换为整数类型。此数据类型很重要，用于弥合托管和本机世界之间的差距。

如前所述，另一个需要的元素是 Marshal 类。该类包含各种静态方法。其中一些方法将数据从托管数据复制到本机内存，而其他方法则从本机内存指针创建新的托管对象。Marshal 类位于 System.Runtime.InteropServices 命名空间中，这也是用于声明 P/Invoke 函数的 DllImport 特性的所在地。

在深入研究封送处理的低级细节时，你必须处理的最后一项是每个参数的方向。如前所述，Win32 API 的在线文档描述了三个方向属性：[in]、[out] 和两者的组合 [in] [out]。作为参数传递的简单数据类型几乎总是 [in] 参数：它们被发送到并由被调用函数使用。传递指针的参数可以支持这三个方向中的任何一个，在手动设置封送处理时，你必须仔细注意。

我们将内置参数封送处理称为自动参数封送处理，因为几乎所有工作都为你完成。我们将更复杂的参数传递方式称为手动参数封送处理。（汽车爱好者可能会注意到自动变速器和手动变速器之间的类比，尽管这种区别可能对从未驾驶过手动变速器汽车的年轻司机，或者那些幸运的从未学过开车的人，比如我们认识的一些纽约市居民来说，可能毫无意义！）

### 3.6.1 Marshal 类

Marshal 类支持将数据从托管内存复制到本机内存，以及从本机内存复制到托管内存。如果你研究在线 MSDN 库，你会发现桌面 .NET Framework 支持该类中分配本机内存的方法以及用于处理 COM 对象的其他方法。.NET Compact Framework 的 Marshal 实现中不存在任何内存管理或 COM 支持方法。表 3.5 总结了 .NET Compact Framework 支持的 Marshal 类的一些成员。

TABLE 3.5: Compact Framework 支持的 Marshal 类成员

| Marshal 成员 | 说明 |
| :--- | :--- |
| 在托管内存和本机内存之间复制 | |
| Copy() | 在托管内存和本机内存之间复制值类型数组。支持 CLI 整数类型，包括 64 位整数。支持单精度和双精度浮点数。十四个重载方法（七个复制到托管内存；七个复制到本机内存）。 |
| 复制到本机内存 | |
| StructureToPtr() | 将托管对象复制到本机内存 |
| WriteByte() | 将单个字节写入本机内存 |
| WriteInt16() | 将两个字节写入本机内存 |
| WriteInt32() | 将四个字节写入本机内存 |

