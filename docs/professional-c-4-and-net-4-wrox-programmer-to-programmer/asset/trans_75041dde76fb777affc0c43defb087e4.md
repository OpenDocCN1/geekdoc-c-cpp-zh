

| TAG | DESCRIPTION |
| --- | --- |
| `<remarks>` | 为成员添加描述。 |
| `<returns>` | 记录方法的返回值。 |
| `<see>` | 提供对另一个参数的交叉引用。（语法由编译器验证。） |
| `<seealso>` | 在描述中提供“另请参阅”部分。（语法由编译器验证。） |
| `<summary>` | 提供类型或成员的简短摘要。 |
| `<value>` | 描述属性。 |

要了解此过程的工作原理，请向上一节“关于编译 C# 文件的更多内容”中的 MathLibrary.cs 文件添加一些 XML 注释。您将为类及其 Add() 方法添加一个 <summary> 元素，并为 Add() 方法添加一个 <returns> 元素和两个 <param> 元素：

```
// MathLib.cs
namespace Wrox
{
    /// <summary>
    /// Wrox.Math class.
    /// Provides a method to add two integers.
    /// </summary>
    public class MathLib
    {
        /// <summary>
        /// The Add method allows us to add two integers.
        /// </summary>
        /// <param name="x">First number to add.</param>
        /// <param name="y">Second number to add.</param>
        /// <returns>Result of the addition (int)</returns>
        public int Add(int x, int y)
        {
            return x + y;
        }
    }
}
```

C# 编译器可以从特殊注释中提取 XML 元素，并使用它们生成 XML 文件。要让编译器为程序集生成 XML 文档，请在编译时指定 /doc 选项，并指定要创建的文件名：

```
csc /t:library /doc:MathLibrary.xml MathLibrary.cs
```

如果 XML 注释未生成格式正确的 XML 文档，编译器将引发错误。

这将生成一个名为 MathLibrary.xml 的 XML 文件，其内容如下：

```
<?xml version="1.0"?>
<doc>
    <assembly>
        <name>MathLibrary</name>
    </assembly>
    <members>
        <member name="T:Wrox.MathLibrary">
            <summary>
            Wrox.MathLibrary class.
            Provides a method to add two integers.
            </summary>
        </member>
        <member name="M:Wrox.MathLibrary.Add(System.Int32,System.Int32)">
            <summary>
The Add method allows us to add two integers.
</summary>
<returns>Result of the addition (int)</returns>
<param name="x">First number to add</param>
<param name="y">Second number to add</param>
</members>
</doc>
```

代码片段 MathLibrary.xml

请注意，编译器实际上已经为您完成了一些工作；它创建了一个 `<assembly>` 元素，并为文件中的每个类型或类型成员添加了一个 `<member>` 元素。每个 `<member>` 元素都有一个 name 属性，其值为成员的全名，并带有一个前缀字母，用于指示这是类型（`T:`）、字段（`F:`）还是成员（`M:`）。

## C# 预处理器指令

除了常见的关键字（您现在大多已接触过）之外，C# 还包含一些称为 *预处理器指令* 的命令。这些命令永远不会实际转换为可执行代码中的任何命令，而是影响编译过程的某些方面。例如，您可以使用预处理器指令阻止编译器编译代码的某些部分。如果您计划发布两个版本的代码（一个基本版本和一个功能更多的企业版本），可能会这样做。在编译软件的基本版本时，您可以使用预处理器指令阻止编译器编译与附加功能相关的代码。另一种情况是，您可能编写了一些旨在提供调试信息的代码片段。在实际交付软件时，您可能不希望编译这些部分的代码。

所有预处理器指令都以 `#` 符号开头，以此区分。

> C++ 开发者会将预处理器指令视为在 C 和 C++ 中起重要作用的东西。但是，C# 中的预处理器指令数量较少，且使用频率也不高。C# 提供了其他机制，例如自定义特性，可以实现与 C++ 指令相同的一些效果。还要注意，C# 并不像 C++ 那样实际拥有一个独立的预处理器。所谓的预处理器指令实际上是由编译器处理的。尽管如此，C# 仍保留了“预处理器指令”这一名称，因为这些命令给人一种预处理器的印象。

下一节将简要介绍预处理器指令的用途。

### #define 和 #undef

#define 的用法如下：

```
#define DEBUG
```

此操作的作用是告诉编译器，一个给定名称（在此例中为 `DEBUG`）的符号存在。这有点像声明一个变量，只不过该变量并没有实际值——它只是存在。并且这个符号不是您实际代码的一部分；它仅在编译器编译代码时为编译器提供便利，在 C# 代码本身中没有任何含义。

#undef 则正好相反，它会删除符号的定义：

```
#undef DEBUG
```

如果符号本身就不存在，则 #undef 没有任何效果。同样，如果符号已经存在，#define 也没有任何效果。

您需要将任何 #define 和 #undef 指令放在 C# 源文件的开头，位于声明任何要编译的对象的代码之前。

#define 单独使用并没有太大用处，但当与其他预处理器指令（尤其是 #if）结合使用时，它会变得非常强大。

> 顺便说一句，您可能会注意到与常规 C# 语法的一些变化。预处理器指令不以分号结束，并且通常是一行上的唯一命令。这是因为对于预处理器指令，C# 放弃了通常要求命令用分号分隔的做法。如果它看到预处理器指令，就会假设下一条命令在下一行。

### #if、#elif、#else 和 #endif

这些指令会告知编译器是否应编译一段代码。请考虑以下方法：

```
int DoSomeWork(double x)
{
    // do something
    #if DEBUG
        Console.WriteLine("x is " + x);
    #endif
}
```

这段代码将正常编译，但 #if 子句中包含的 Console.WriteLine() 方法调用除外。只有当符号 DEBUG 由之前的 #define 指令定义时，这一行才会被执行。当编译器找到 #if 指令时，它会检查相关符号是否存在，并且仅在符号存在时才编译 #if 子句中的代码。否则，编译器会简单地忽略所有代码，直到遇到匹配的 #endif 指令。典型的做法是在调试时定义符号 DEBUG，并在 #if 子句中包含各种与调试相关的代码片段。然后，在即将交付时，您只需注释掉 #define 指令，所有调试代码都将从源代码文件（因此也从编译后的程序集）中删除。显然，您需要进行更多测试，以确保在未定义 DEBUG 的情况下代码仍然可以正常工作。这种技术在 C 和 C++ 编程中非常常见，称为条件编译。

#elif（else if）和 #else 指令可以在 #if 块中使用，其含义直观明了。也可以嵌套 #if 块：

```
#define ENTERPRISE
#define WKZ

// further on in the file

#if ENTERPRISE
    // do something
    #if WKZ
        // some code that is only relevant to enterprise
        // edition running on WKZ
    #endif
#elif PROFESSIONAL
    // do something else
#else
// code for the leaner version
#endif
```

> 请注意，与 C++ 的情况不同，使用 #if 并不是条件编译代码的唯一方法。C# 通过 Conditional 特性提供了一种替代机制，将在第 14 章“反射”中介绍。

#if 和 #elif 也支持有限范围的逻辑运算符，使用 ==、!=、&& 和 || 运算符。如果符号存在，则被视为 true；如果不存在，则被视为 false。例如：

```
#if W2K && (ENTERPRISE==false) // #if W2K is defined but ENTERPRISE isn't
```

### #warning 和 #error

另外两个非常有用的预处理器指令是 #warning 和 #error。当编译器遇到它们时，它们分别会引发警告或错误。如果编译器看到 #warning 指令，它会将 #warning 后面出现的任何文本显示给用户，然后继续编译。如果它遇到 #error 指令，它会将后续文本显示给用户，就像编译错误消息一样，然后立即放弃编译，因此不会生成 IL 代码。

您可以使用这些指令来检查自己是否在 #define 语句中做了任何愚蠢的事情；您还可以使用 #warning 语句来提醒自己去做某事：

```
#if DEBUG && RELEASE
#error "You've defined DEBUG and RELEASE simultaneously!"
#endif
```

```
#warning "Don't forget to remove this line before the boss tests the code!"
Console.WriteLine("I hate this job.");
```

### #region 和 #endregion

#region 和 #endregion 指令用于指示某段代码应作为一个带有给定名称的单一块来处理，如下所示：

```
#region Member Field Declarations
int x;
double d;
Currency balance;
#endregion
```

单独来看，这似乎没有什么用处，它绝对不会以任何方式影响编译过程。然而，真正的优势在于，某些编辑器（包括 Visual Studio .NET 编辑器）会识别这些指令。这些编辑器可以使用这些指令在屏幕上更好地布局代码。您将在第 16 章中了解其工作原理。

### #line

`#line` 指令可用于更改编译器在警告和错误消息中输出的文件名和行号信息。您可能不希望经常使用此指令。当您与其他包一起编码时，它最有用，这些包会在将代码发送到编译器之前更改您正在输入的代码。在这种情况下，编译器报告的行号或文件名可能与您正在编辑的文件中的行号或文件名不匹配。#line

