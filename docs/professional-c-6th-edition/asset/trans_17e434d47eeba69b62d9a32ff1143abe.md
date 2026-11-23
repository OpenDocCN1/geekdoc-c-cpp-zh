

```cpp
extern "C"
{
    __declspec(dllexport) int functionInDLL(const wchar_t* p)
    {
        wcout << format(L"The following string was received by C++: '{0}'\n", p)
            << endl;
        return 42; // Return some value...
    }
}
```

请记住，你是在库中实现函数，而不是编写程序，因此不需要 main() 函数。如何编译此代码取决于你的开发环境。如果你使用的是 Microsoft Visual C++，则需要进入项目属性并将配置类型选择为动态库 (.dll)。示例使用 __declspec(dllexport) 告诉链接器该函数应提供给库的客户端使用。这是使用 Microsoft Visual C++ 的方式。其他链接器可能使用不同的机制来导出函数。

有了库后，你可以通过 Interop 服务从 C# 调用它。首先，你需要包含 Interop 命名空间：using System.Runtime.InteropServices;

接下来，你定义函数原型并告诉 C# 在哪里可以找到函数的实现。这是通过以下语句完成的，假设你已将库编译为 HelloCpp.dll：

```
[DllImport("HelloCpp.dll", CharSet = CharSet.Unicode)]
public static extern int functionInDll(String s);
```

第一行表示 C# 应该从名为 HelloCpp.dll 的库导入此函数，并且应使用 Unicode 字符串。第二行指定函数的实际原型，即接受字符串作为参数并返回整数的函数。以下代码展示了如何从 C# 使用 C++ 库的完整示例：

```
using System;
using System.Runtime.InteropServices;
namespace HelloCSharp
{
    class Program
    {
        [DllImport("HelloCpp.dll", CharSet = CharSet.Unicode)]
        public static extern int functionInDLL(String s);
        static void Main(string[] args)
        {
            Console.WriteLine("Written by C#.");
            int result = functionInDll("Some string from C#.");
            Console.WriteLine("C++ returned the value " + result);
        }
    }
}
```

输出如下：

```
Written by C#.
The following string was received by C++: 'Some string from C#.'
C++ returned the value 42
```

C# 代码的细节超出了这本 C++ 书的范围，但通过此示例，总体思路应该很清楚。

本节仅讨论了从 C# 调用 C++ 函数，未涉及从 C# 使用 C++ 类。下一节将介绍 C++/CLI 来弥补这一不足。

## 使用 C++/CLI 在 C++ 中调用 C# 代码并在 C# 中调用 C++ 代码

若要从 C++ 使用 C# 代码，可以使用 C++/CLI。CLI 是 Common Language Infrastructure（公共语言基础结构）的缩写，是 C#、Visual Basic .NET 等所有 .NET 语言的基础。C++/CLI 由 Microsoft 于 2005 年创建，旨在成为支持 CLI 的 C++ 版本。2005 年 12 月，C++/CLI 已标准化为 ECMA-372 标准。你可以使用 C++/CLI 编写 C++ 程序，并访问任何使用支持 CLI 的其他语言（例如 C#）编写的其他功能。不过，请记住，C++/CLI 可能落后于最新的 C++ 标准，这意味着它不一定支持所有最新的 C++ 功能。详细讨论 C++/CLI 语言超出了这本纯 C++ 书的范围。仅给出了几个小示例。

假设你在 C# 库中有以下 C# 类：

```
namespace MyLibrary
{
    public class MyClass
    {
        public double DoubleIt(double value) { return value * 2.0; }
    }
}
```

你可以按以下方式从 C++/CLI 代码中使用此 C# 库。重要部分已加亮。CLI 对象由内存垃圾回收器管理，当不再需要内存时会自动清理内存。因此，你不能仅使用标准 C++ new 运算符来创建托管对象；必须使用 gcnew（“garbage collect new”的缩写）。你不能将生成的指针存储在普通 C++ 指针变量（如 MyClass*）或智能指针（如 std::unique_ptr<MyClass>）中，而必须使用句柄（handle）MyClass^ 进行存储，通常读作“MyClass hat”。

```
#include <iostream>

using namespace System;
using namespace MyLibrary;

int main(array<System::String ^> ^args)
{
    MyClass ^ instance ( gcnew MyClass() );
    auto result = instance->DoubleIt(1.2);
    std::cout << result << std::endl;
}
```

C++/CLI 也可以用于相反的方向；你可以编写托管 C++ ref 类，然后任何其他 CLI 语言都可以访问它们。以下是托管 C++ ref 类的简单示例：

```
#pragma once
using namespace System;

namespace MyCppLibrary
{
    public ref class MyCppRefClass
    {
        public:
            double TripleIt(double value) { return value * 3.0; }
    };
}
```

然后可以按以下方式从 C# 使用此 C++/CLI ref 类：

```
using MyCppLibrary;

namespace MyLibrary
{
    public class MyClass
    {
        public double TripleIt(double value)
        {
            // Ask C++ to triple it.
            MyCppRefClass cppRefClass = new MyCppRefClass();
            return cppRefClass.TripleIt(value);
        }
    }
}
```

如你所见，基础并不复杂，但这些示例都使用了原始数据类型，例如 double。如果你需要处理非原始数据类型（如字符串、向量等），情况就会变得更加复杂，因为此时需要在 C# 和 C++/CLI 之间（以及反之）开始封送对象。不过，这对于 C++/CLI 的简要介绍来说已经超出范围了。

## 通过 JNI 从 Java 调用 C++ 代码

Java 本机接口（JNI）是 Java 语言的一部分，允许程序员访问非用 Java 编写的功能。由于 Java 是跨平台语言，最初的意图是使 Java 程序能够与操作系统交互。JNI 还允许程序员使用用其他语言（例如 C++）编写的库。对于拥有性能关键或计算开销大的代码片段，或需要使用旧版代码的 Java 程序员来说，访问 C++ 库可能很有用。

JNI 也可用于在 C++ 程序中执行 Java 代码，但这种用法远不常见。由于这是一本 C++ 书，我未包含 Java 语言介绍。如果你已经懂 Java 并希望将 C++ 代码融入 Java 代码，则建议阅读本节。

要开始你的 Java 跨语言之旅，请先从 Java 程序入手。对于本示例，最简单的 Java 程序即可：

```
public class HelloCpp
{
    public static void main(String[] args)
    {
        System.out.println("Hello from Java!");
    }
}
```

接下来，你需要声明一个将用其他语言编写的 Java 方法。为此，请使用 native 关键字并省略实现：

```
// This will be implemented in C++.
public static native void callCpp();
```

C++ 代码最终将被编译为共享库，并动态加载到 Java 程序中。你可以将此库加载到 Java 静态块中，以便在 Java 程序开始执行时加载它。库名可以随意指定，例如 Linux 系统上的 hellocpp.so，或 Windows 系统上的 hellocpp.dll。

```
static { System.loadLibrary("hellocpp"); }
```

最后，你需要从 Java 程序内部实际调用 C++ 代码。callCpp() Java 方法作为尚未编写的 C++ 代码的占位符。以下是完整的 Java 程序：

```
public class HelloCpp {
    static { System.loadLibrary("hellocpp"); }

    // This will be implemented in C++.
    public static native void callCpp();

    public static void main(String[] args)
    {
        System.out.println("Hello from Java!");
        callCpp();
    }
}
```

Java 方面就这些。现在，像往常一样编译 Java 程序即可：

```
javac HelloCpp.java
```

然后使用 javah 程序（我喜欢把它读作 jav-AHHI！）为本机函数创建头文件：

```
javah HelloCpp
```

运行 javah 后，你会发现一个名为 HelloCpp.h 的文件，这是一个完全可用（虽然有些丑陋）的 C/C++ 头文件。该头文件中包含一个名为 Java_HelloCpp_callCpp() 的函数的 C 函数定义。你的 C++ 程序需要实现此函数。完整的原型如下：

```
JNIEXPORT void JNICALL Java_HelloCpp_callCpp(JNIEnv*, jclass);
```

你对此函数的 C++ 实现可以充分利用 C++ 语言。本示例仅从 C++ 输出一些文本。首先，你需要包含 jni.h 头文件和由 javah 创建的 HelloCpp.h 文件。你还需要包含打算使用的任何 C++ 头文件。

```
#include <jni.h>
#include "HelloCpp.h"
#include <iostream>
```

