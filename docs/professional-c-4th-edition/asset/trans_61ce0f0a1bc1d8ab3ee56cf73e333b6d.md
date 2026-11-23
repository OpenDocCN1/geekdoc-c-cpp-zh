

## 与 C 代码链接

上一个示例假设你拥有可用的原始 C 代码。该示例利用了大多数 C 代码可以用 C++ 编译器成功编译的事实。如果你只有编译后的 C 代码，也许以库的形式存在，你仍然可以在 C++ 程序中使用它，但需要采取一些额外步骤。

在 C++ 程序中开始使用编译后的 C 代码之前，你首先需要了解一个称为名称修饰（name mangling）的概念。为了实现函数重载，复杂的 C++ 命名空间会被“扁平化”。例如，如果你有一个 C++ 程序，编写如下代码是合法的：

```
void MyFunc(double);
void MyFunc(int);
void MyFunc(int, int);
```

然而，这意味着链接器会看到几个不同的名称，都叫 MyFunc，而不知道你想调用哪一个。因此，所有 C++ 编译器都会执行一种称为 *名称修饰* 的操作，其逻辑等效于生成如下名称：

- MyFunc_double
- MyFunc_int
- MyFunc_int_int

为了避免与你可能定义的其他名称冲突，生成的名称通常包含一些对链接器合法但在 C++ 源代码中不合法的字符。例如，Microsoft VC++ 生成的名称如下：

```
?MyFunc@@YAXXZ
?MyFunc@@YAXHH@Z
?MyFunc@@YAXHHH@Z
```

这种编码很复杂，而且通常特定于供应商。C++ 标准没有指定在给定平台上应如何实现函数重载，因此名称修饰算法没有标准。

在 C 中，不支持函数重载（编译器会对重复定义报错）。因此，C 编译器生成的名称非常简单，例如 _MyFunc。

现在，如果你用 C++ 编译器编译一个简单的程序，即使 MyFunc 名称只有一个实例，它仍然会生成链接到修饰名称的请求。然而，当你与 C 库链接时，它找不到所需的修饰名称，链接器会报错。因此，有必要告诉 C++ 编译器不要对该名称进行修饰。这可以通过在头文件中（以指示客户端代码创建与指定语言兼容的名称）以及，如果你的库源代码是 C++，在定义位置（以指示库代码生成与指定语言兼容的名称）同时使用 extern “language” 限定符来完成。

extern "language" 的语法如下：

```
extern "language" declaration1();
extern "language" declaration2();
```

或者也可以这样写：

```
extern "language" {
    declaration1();
    declaration2();
}
```

C++ 标准规定可以使用任何语言规范，因此原则上，编译器可能支持以下内容：

```
extern "C" MyFunc(int i);
extern "Fortran" MatrixInvert(Matrix* M);
extern "Pascal" SomeLegacySubroutine(int n);
extern "Ada" AimMissileDefense(double angle);
```

在实践中，许多编译器只支持 "C"。每个编译器供应商会告知你他们支持哪些语言标识符。

例如，在以下代码中，docFunction() 的函数原型被指定为外部 C 函数：

```
extern "C" {
    void docFunction(int i);
}

int main()
{
    docFunction(8); // Call the C function.
    return 0;
}
```

docFunction() 的实际定义在链接阶段附带的已编译二进制文件中提供。extern 关键字告知编译器，链接的代码是用 C 编译的。

使用 extern 的更常见模式是在头文件级别。例如，如果你使用的是用 C 编写的图形库，它可能随附一个 .h 文件供你使用。你可以编写另一个头文件，将原始头文件包装在 extern 块中，以指定整个头文件定义的是用 C 编写的函数。包装 .h 文件通常命名为 .hpp，以将其与 C 版本的头文件区分开：

```
// graphicslib.hpp
extern "C" {
    #include "graphicslib.h"
}
```

另一种常见模式是编写一个单一头文件，该头文件根据是为 C 还是 C++ 编译而进行条件编译。如果你在为 C++ 编译，C++ 编译器会预定义符号 __cplusplus。C 编译不定义该符号。因此，你经常会看到以下形式的头文件：

```
#ifdef __cplusplus
extern "C" {
#endif
declaration1();
declaration2();
#ifdef __cplusplus
} // matches extern "C"
#endif
```

这意味着 declaration1() 和 declaration2() 是由 C 编译器编译的库中的函数。使用此技术，同一个头文件可以同时用于 C 和 C++ 客户端。

无论你是将 C 代码包含在 C++ 程序中，还是链接到已编译的 C 库，都要记住，尽管 C++ 几乎是 C 的超集，但它们是具有不同设计封装的不同语言。将 C 代码调整为在 C++ 中工作非常常见，但在过程式 C 代码周围提供面向对象的 C++ 包装器通常要好得多。

## 从 C# 调用 C++ 代码

尽管这是一本 C++ 书，但我不会假装外面没有更酷的语言。一个例子是 C#。通过使用 C# 的 Interop 服务，从 C# 应用程序中调用 C++ 代码非常容易。一个示例场景可能是，你在 C# 中开发应用程序的部分（例如图形用户界面），但使用 C++ 实现某些性能关键或计算开销大的组件。为了使 Interop 工作，你需要编写一个可以从 C# 调用的 C++ 库。在 Windows 上，该库将位于 .DLL 文件中。以下 C++ 示例定义了一个 FunctionInDLL() 函数，该函数将被编译到库中。该函数接受一个 Unicode 字符串并返回一个整数。实现将接收到的字符串写入控制台，并将值 42 返回给调用者：

```
#include <iostream>
using namespace std;
extern "C"
{
    __declspec(dllexport) int FunctionInDLL(const wchar_t* p)
    {
        wcout << L"The following string was received by C++\n";
        wcout << p << endl;
        return 42; // Return some value...
    }
}
```

请记住，你是在库中实现函数，而不是编写程序，因此不需要 main() 函数。如何编译此代码取决于你的环境。如果你使用 Microsoft Visual C++，则需要转到项目属性并将配置类型选择为“动态库 (dll)”。请注意，示例使用 __declspec(dllexport) 告诉链接器该函数应提供给库的客户端。这是使用 Microsoft Visual C++ 的方法。其他链接器可能使用不同的机制来导出函数。

一旦你有了库，就可以通过 Interop 服务从 C# 调用它。首先，你需要包含 Interop 命名空间：using System.Runtime.InteropServices。

接下来，你定义函数原型，并告诉 C# 在哪里可以找到函数的实现。假设你已将库编译为 HelloCpp.dll，则使用以下行：

```
[DllImport("HelloCpp.dll", CharSet = CharSet.Unicode)]
public static extern int FunctionInDll(String s);
```

这一行的第一部分表示 C# 应该从名为 HelloCpp.dll 的库导入此函数，并且应使用 Unicode 字符串。第二部分指定函数的实际原型，即接受字符串作为参数并返回整数的函数。

以下代码展示了如何从 C# 使用 C++ 库的完整示例：

```
using System;
using System.Runtime.InteropServices;

namespace HelloCppSharp
{
    class Program
    {
        [DllImport("HelloCpp.dll", CharSet = CharSet.Unicode)]
        public static extern int FunctionInDll(String s);

        static void Main(string[] args)
        {
            Console.WriteLine("Written by C#.");
            int result = FunctionInDll("Some string from C#.");
            Console.WriteLine("C++ returned the value " + result);
        }
    }
}
```

输出如下：

> 由 C# 编写。
> 以下字符串由 C++ 接收：
> 'Some string from C#.'
> C++ 返回的值为 42

C# 代码的细节超出了这本 C++ 书的范围，但通过此示例，总体思路应该很清楚。

## 通过 JNI 从 Java 调用 C++ 代码

Java 本机接口（JNI）是 Java 语言的一部分，允许程序员访问非 Java 编写的功能。因为 Java 是跨平台语言，最初的意图是使 Java 程序能够与操作系统交互。JNI 还允许程序员使用用其他语言（例如 C++）编写的库。对于有性能关键或计算开销大的代码片段，或者需要使用旧版代码的 Java 程序员来说，访问 C++ 库可能很有用。

JNI 还可以用于在 C++ 程序中执行 Java 代码，但这种用法远不如前者常见。因为这是一本 C++ 书，我不包含 Java 语言的介绍。如果你已经了解 Java 并希望将 C++ 代码纳入 Java 代码中，则建议阅读本节。

