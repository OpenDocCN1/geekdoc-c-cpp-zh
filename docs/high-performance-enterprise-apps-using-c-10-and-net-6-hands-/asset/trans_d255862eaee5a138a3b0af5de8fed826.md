

- C++ InterOp（即可用 [IJW]）

## 平台调用 (PInvoke)

平台调用使托管代码能够调用非托管代码；换句话说，平台调用使 .NET 代码能够与非托管代码协同工作，例如 COM、C++ 组件、ActiveX 组件和 Microsoft Windows API。其工作原理是定位导出的函数，并封送函数的参数。这些组件和 Windows API 函数通常位于计算机的动态链接库 (DLL) 文件中。

动态链接库（也称为共享库）如前所述，存在于与程序可执行文件分离的文件中。这允许程序在编译时只制作动态库文件的一份副本。有关动态链接库的更多信息，请参阅本章末尾的参考文献部分。

正如存在动态链接库一样，也存在以与动态库相反的方式工作的静态链接库。静态库可以被多个程序使用，但它们在编译时被锁定到程序中。有关静态库的更多信息，请参阅本章末尾的参考文献部分。

封送将对象的内存表示形式转换为适合存储或传输的数据格式。有关封送的更多信息，请参阅本章末尾的参考文献部分。

以下是 PInvoke 的示例：

```csharp
using System;
using System.Runtime.InteropServices;
class PInvoke_Example
{
    // Import the Win32 MessageBox with DllImport.
    [DllImport("user32.dll", CharSet = CharSet.Unicode)]
    public static extern int MessageBox(IntPtr hWnd, String text, String caption, uint type);
    static void Main()
    {
        // Call system MessageBox function using platform invoke.
        MessageBox(new IntPtr(0), "Hello BpB!", "Example title",
        0);
    }
}
```

`PInvoke` 的神奇之处在于通过 `DllImport` 函数实现。在前面常用的示例中，我们从 .NET 应用程序调用系统 `MessageBox`。

有关 `PInvoke` 的更多示例，请参阅本章末尾的 `References` 部分。

## C++ InterOp（即可用 [IJW]）

使用 C++ InterOp，我们可以封装本机 C++ 类，以便 .NET 代码可以使用它们。包装器类封装资源或其他类，以简化或限制接口（例如 COM 对象），并提供 .NET 访问方法和属性，并在内部将其转换为对实际 COM 接口的函数调用。

以下是 Visual C++ 中 `PInvoke` 的示例以及使用 IJW 的 Visual C++ 示例。以下两个示例等效，但使用不同的方法来使用托管代码：

### 示例 1

```cpp
// PInvoke_Ex.cpp
using namespace System;
using namespace System::Runtime::InteropServices;
[DllImport("msvcrt", CharSet=CharSet::Ansi)]
extern "C" int puts(String ^);
int main() {
    String ^ pStr = "Hello BpB!";
    puts(pStr);
}
```

### 示例 2

```cpp
// IJW_Ex.cpp
using namespace System;
using namespace System::Runtime::InteropServices;
#include <stdio.h>
int main() {
    String ^ pStr = "Hello BpB!";
    char* pChars =
    (char*)Marshal::StringToHGlobalAnsi(pStr).ToPointer();
    puts(pChars);
    Marshal::FreeHGlobal((IntPtr)pChars);
}
```

使用 IJW 互操作性，我们不仅可以使用自己的非托管库，还可以使用所有已存在的非托管库，包括 Microsoft Foundation Classes (MFC)、Active Template Library (ATL) 和 Standard Template Library (STL)。有关 MFC、ATL 和 STL 的更多信息，请参阅本章末尾的参考文献部分。

在与 COM 对象交互时，C++ 不受 .NET Framework Tlbimp.exe（类型库导入程序）限制的约束，包括对数据类型的有限支持以及强制公开每个 COM 接口的每个成员。C++ 可以随意访问 COM 对象（通过 CoCreateInstance 和 QueryInterface），并且不需要任何单独的 interOp 程序集。

使用 C++ InterOp，COM 组件可以正常使用，也可以包装在 C++ 类中，称为自定义运行时可调用包装器 (CRCW)。然后可以使用这些包装类代替本机类型，并且数据封送会透明地执行。CRCW 还会导致生成的类可供其他语言访问。

## 原生大小整数

原生大小整数（有符号和无符号）取决于操作系统，在 32 位操作系统上可以是 32 位，在 64 位操作系统上可以是 64 位。下表演示了 .NET 中有符号和无符号整数类型之间的所有差异：

| 关键字 | 大小 | 范围 |
|---|---|---|
| sbyte / System.SByte | -128 到 127 | 有符号 8 位整数 |
| byte / System.Byte | 0 到 255 | 无符号 8 位整数 |
| short / System.Int16 | -32,768 到 32,767 | 有符号 16 位整数 |
| ushort / System.UInt16 | 0 到 65,535 | 无符号 16 位整数 |
| int / System.Int32 | -2,147,483,648 到 2,147,483,647 | 有符号 32 位整数 |
| uint / System.UInt32 | 0 到 4,294,967,295 | 无符号 32 位整数 |
| long / System.Int64 | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 | 有符号 64 位整数 |
| ulong / System.UInt64 | 0 到 18,446,744,073,709,551,615 | 无符号 64 位整数 |
| nint / System.IntPtr | 取决于平台 | |
| nuint / System.UIntPtr | 取决于平台 | |

表 12.1：整数差异。

让我们看看表格显示的内容。这里显示，无符号整数没有负值，因此增加了其正范围。有符号整数既有负值也有正值。

底部两个的工作方式略有不同，因为它们是原生大小整数。如前所述，原生大小整数在 32 位操作系统上可以是 32 位，在 64 位操作系统上可以是 64 位。以下是一个小示例：

```csharp
int a = 4;
nint b = 4;
nint c = b + 1;
c--;
var obj_1 = typeof(nint); //Returns System.IntPtr
var obj_2 = typeof(nuint); //Returns System.UIntPtr
var obj_3 = (a + 1).GetType(); //Returns System.Int32
var obj_4 = (b + 1).GetType(); //Returns System.IntPtr
var obj_5 = (a + d).GetType(); //Returns System.IntPtr
long d = 12;
var obj_6 = (a + d).GetType(); //Returns System.Int64
var res_1 = nint.Equals(a, b); //False
var res_2 = nint.Equals((nint)a, b); //True
var res_3 = b + 1 > a; //True;
var res_4 = b - 1 == a; //False
```

当 int 与 nint 相加时，结果为 nint。如果 long 与 nint 相加，结果为 long，因为 nint 可能是 32 位或 64 位，具体取决于操作系统。

数组也支持将 nint 用作索引，如下所示。

```csharp
string[] months = { "January", "February", "March", "April",
"May", "June", "July", "August", "September", "October",
"November", "December" };
for (nint i = 0; i < 12; i++)
{
    Console.WriteLine(months[i]);
}
```

常量表达式也可以是 `nint` 或 `nuint` 类型。所有一元运算符 { +, -, ~ } 和二元运算符 { +, -, *, /, %, ==, !=, <, <=, >, >=, &, |, ^, <<, >> } 都支持常量折叠。这些操作使用 Int32 和 UInt32 操作数而不是本机 `int` 进行求值。这在所有编译器平台上提供一致的行为。

常量折叠是现代编译器使用的一种编译器优化。它是在编译时而不是在运行时识别和求值常量表达式的过程。常量可以保存硬编码值或计算值，即在编译时已知其值的变量的总和或组合。

以下是常量折叠的一个小示例：

```csharp
int f (void)
{
    return 7 + 4;
}
```

在前面的示例中，表达式 (7 + 4) 在编译时求值并替换为常量 11。常量折叠的此示例显示如下：

```csharp
int f (void)
{
    return 11;
}
```

## 函数指针

C# 允许我们编写非安全代码，这意味着我们可以在非安全上下文中编写不可验证的代码。在处理非安全上下文中的代码时，我们可以编写使用指针的代码。我们可以分配和释放内存块，并通过使用函数指针调用方法。

