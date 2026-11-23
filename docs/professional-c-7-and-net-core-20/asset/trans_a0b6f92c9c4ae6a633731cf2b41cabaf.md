

## 理解 Main 方法

如本章开头所述，C# 程序从名为 Main 的方法开始执行。根据执行环境的不同，要求也不同。

- 应用 static 修饰符
- 位于任意名称的类中
- 返回类型为 int 或 void

虽然通常会显式指定 public 修饰符——因为按定义该方法必须从程序外部调用——但你为入口点方法指定的可访问性级别实际上并不重要；即使将方法标记为 private，它也会运行。

目前为止的示例仅展示了没有任何参数的 Main 方法。但是，在调用程序时，你可以通过包含一个参数来让 CLR 将任何命令行参数传递给程序。该参数是一个字符串数组，传统上称为 args（尽管 C# 接受任何名称）。程序可以使用此数组来访问启动程序时通过命令行传递的任何选项。

以下示例遍历传递给 Main 方法的字符串数组，并将每个选项的值写入控制台窗口（代码文件 ArgumentsSample/Program.cs）：

```
using System;
namespace Wrox
{
    class Program
    {
        static void Main(string[] args)
        {
            for (int i = 0; i < args.Length; i++)
            {
                Console.WriteLine(args[i]);
            }
        }
    }
}
```

在从 Visual Studio 2017 运行应用程序时传递参数给程序，可以在项目属性的 Debug 部分中定义参数，如图 2-1 所示。运行应用程序会将所有参数值显示到控制台。

使用 .NET Core CLI 工具从命令行运行应用程序时，只需在 dotnet run 命令后提供参数：

```
dotnet run arg1 arg2 arg3
```

如果要提供与 dotnet run 命令的参数冲突的参数，可以在提供程序参数之前添加两个短划线 (--)：

```
dotnet run -- arg1 arg2 arg3
```

![](img/f39ef1cbdb002552be11a83e02969baf_133_0.png)

图 2-1

## 使用注释

下一个主题——向代码添加注释——表面上看起来非常简单，但可能很复杂。注释对可能查看你代码的其他开发人员有益。此外，如你将看到的，你可以使用注释为其他开发人员生成代码文档。

### 源文件内的内部注释

如前所述，C# 使用传统的 C 类型单行注释（// ...）和多行注释（/* ... */）：

```
// This is a single-line comment
/* This comment
spans multiple lines. */
```

编译器会忽略单行注释中从 // 到行尾的所有内容，以及多行注释组合中从 /* 开始到下一个 */ 的所有内容。显然，你不能在多行注释中包含 /* 组合，因为这会被视为注释的结束。

可以在代码行中嵌入多行注释：

```
Console.WriteLine(/* Here's a comment! */ "This will compile.");
```

使用行内注释时需谨慎，因为它们可能使代码难以阅读。但是，在调试时它们很有用，例如，如果你想暂时尝试用不同的值运行代码：

```
//DoSomething(Width, /*Height*/ 100);
```

当然，字符串字面量中包含的注释字符会被视为普通字符：

```
string s = /* "This is just a normal string */ ";
```

## XML 文档

除了前一节中介绍的 C 类型注释外，C# 还有一个非常实用的功能：能够从特殊注释中自动生成 XML 格式的文档。这些注释是单行注释，但以三个斜杠（///）而不是通常的两个开头。在这些注释中，你可以放置包含代码中类型和类型成员文档的 XML 标记。

编译器识别以下表格中的标记。

| 标签 | 描述 |
| --- | --- |
| <c> | 将行内文本标记为代码，例如 <c>int i = 10;</c>。 |
| <code> | 将多行标记为代码。 |
| <example> | 标记代码示例。 |
| <exception> | 记录异常类。（语法由编译器验证。） |
| <include> | 包含来自另一文档文件的注释。（语法由编译器验证。） |
| <list> | 向文档中插入列表。 |
| <para> | 为文本提供结构。 |
| <param> | 标记方法参数。（语法由编译器验证。） |
| <paramref> | 指示一个词是方法参数。（语法由编译器验证。） |
| <permission> | 记录对成员的访问。（语法由编译器验证。） |
| <remarks> | 为成员添加描述。 |
| <returns> | 记录方法的返回值。 |
| <see> | 向另一个参数提供交叉引用。（语法由编译器验证。） |
| <seealso> | 在描述中提供“另请参阅”部分。（语法由编译器验证。） |
| <summary> | 提供类型或成员的简短摘要。 |
| <typeparam> | 描述泛型类型注释中的类型参数。 |
| <typeparamref> | 提供类型参数的名称。 |
| <value> | 描述属性。 |

向上一节中的 Calculator.cs 文件添加一些 XML 注释。为类及其 Add 方法添加 <summary> 元素，并为 Add 方法添加 <returns> 元素和两个 <param> 元素：

```
// MathLib.cs
namespace Wrox.MathLib
{
    /// <summary>
    /// Wrox.MathLib.Calculator class.
    /// Provides a method to add two doubles.
    /// </summary>
    public class Calculator
    {
        /// <summary>
        /// The Add method allows us to add two doubles.
        /// </summary>
        /// <param name="x">First number to add.</param>
        /// <param name="y">Second number to add.</param>
        /// <returns>Result of the addition (double).</returns>
        public static double Add(double x, double y) => x + y;
    }
}
```

## 理解 C# 预处理器指令

除了你现在已经遇到的大多数常用关键字外，C# 还包括一些称为预处理器指令的命令。这些命令永远不会实际翻译为可执行代码中的任何命令，但它们会影响编译过程的某些方面。例如，你可以使用预处理器指令阻止编译器编译代码的某些部分。如果你计划发布两个版本（一个基本版本和一个功能更多的企业版本），可能会这样做。在编译软件的基本版本时，可以使用预处理器指令阻止编译器编译与附加功能相关的代码。在另一种场景中，你可能编写了旨在提供调试信息的代码片段。在实际交付软件时，你可能不希望编译这些代码部分。

预处理器指令均以 # 符号开头。

> 注意 C++ 开发人员会认识到预处理器指令是 C 和 C++ 中的重要部分。但是，C# 中的预处理器指令较少，且使用频率不高。C# 提供了其他机制，例如自定义特性，可以实现与 C++ 指令相同的一些效果。还要注意，C# 并不像 C++ 那样拥有独立的预处器。所谓的预处理器指令实际上由编译器处理。尽管如此，C# 仍保留预处理器指令这一名称，因为这些命令给人一种预处理器的印象。

以下部分简要介绍了预处理器指令的用途。

### #define 和 #undef

#define 的用法如下：

```
#define DEBUG
```

