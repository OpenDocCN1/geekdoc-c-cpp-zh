

## 1. Introduction

> **布拉德·艾布拉姆斯** 值得注意的是，Console.WriteLine() 只是 Console.Out.WriteLine 的简写。Console.Out 是一个属性，返回设计用于向控制台输出的 System.IO.TextWriter 基类的实现。前面的示例也可以如下同样正确地编写：

```
using System;
class Hello
{
    static void Main() {
        Console.Out.WriteLine("Hello, World");
    }
}
```

在框架设计早期，我们密切关注 C# 语言规范的这一部分究竟应如何编写，以此作为语言复杂度的风向标。我们选择在 Console 上添加便利重载，以便编写 "Hello, World" 更加容易。据所有报道，这一做法似乎取得了成效。事实上，今天你几乎找不到对 Console.Out.WriteLine() 的调用。

## 1.2 程序结构

C# 中的关键组织概念包括程序、命名空间、类型、成员和程序集。C# 程序由一个或多个源文件组成。程序声明类型，类型包含成员并可组织为命名空间。类和接口是类型的示例。字段、方法、属性和事件是成员的示例。当 C# 程序被编译时，它们会被物理地打包到程序集中。程序集通常具有 .exe 或 .dll 文件扩展名，具体取决于它们是实现应用程序还是库。

示例

```
using System;

namespace Acme.Collections
{
    public class Stack
    {
        Entry top;

        public void Push(object data) {
            top = new Entry(top, data);
        }

        public object Pop() {
            if (top == null) throw new InvalidOperationException();
            object result = top.data;
            top = top.next;
            return result;
        }
    }
    class Entry
    {
        public Entry next;
        public object data;
        public Entry(Entry next, object data) {
            this.next = next;
            this.data = data;
        }
    }
}
```

在名为 Acme.Collections 的命名空间中声明了一个名为 Stack 的类。该类的完全限定名是 Acme.Collections.Stack。该类包含多个成员：一个名为 top 的字段、两个名为 Push 和 Pop 的方法，以及一个名为 Entry 的嵌套类。Entry 类进一步包含三个成员：一个名为 next 的字段、一个名为 data 的字段，以及一个构造函数。假设示例的源代码存储在文件 acme.cs 中，命令行

```
csc /t:library acme.cs
```

将示例编译为库（没有 Main 入口点的代码），并生成名为 acme.dll 的程序集。

程序集包含以中间语言 (IL) 指令形式存在的可执行代码，以及以元数据形式存在的符号信息。在执行之前，程序集中的 IL 代码会由 .NET 公共语言运行时的即时 (JIT) 编译器自动转换为处理器特定的代码。

由于程序集是一个包含代码和元数据的自描述功能单元，因此 C# 中不需要 #include 指令和头文件。特定程序集中包含的公共类型和成员，只需在编译程序时引用该程序集，即可在 C# 程序中使用。例如，此程序使用 acme.dll 程序集中的 Acme.Collections.Stack 类：

```
using System;
using Acme.Collections;
class Test
{
    static void Main() {
        Stack s = new Stack();
        s.Push(1);
        s.Push(10);
        s.Push(100);
        Console.WriteLine(s.Pop());
        Console.WriteLine(s.Pop());
        Console.WriteLine(s.Pop());
    }
}
```

如果程序存储在文件 *test.cs* 中，当 *test.cs* 被编译时，*acme.dll* 程序集可以使用编译器的 */r* 选项引用：

```
csc /r:acme.dll test.cs
```

这将创建一个名为 *test.exe* 的可执行程序集，运行时会产生以下输出：

```
100
10
1
```

C# 允许将程序的源文本存储在多个源文件中。编译多文件 C# 程序时，所有源文件会一起处理，源文件可以相互自由引用——从概念上讲，就好像在处理之前将所有源文件连接成一个大文件一样。C# 中永远不需要前置声明，因为除了极少数例外，声明顺序无关紧要。C# 不限制源文件只声明一个公共类型，也不要求源文件名称与源文件中声明的类型匹配。

> **埃里克·利佩特** 这与 Java 语言不同。另外，C# 中声明顺序无关紧要这一事实与 C++ 语言不同。

> **克里斯·塞尔斯** 请注意前面示例中的 using *Acme.Collections* 语句，它看起来像 C 风格的 #*include* 指令，但并不是。相反，它仅仅是一种命名便利，以便当编译器遇到 *Stack* 时，有一组可用于查找该类的命名空间。如果此示例使用完全限定名，编译器会采取相同的操作：
> *Acme.Collections.Stack* s = new *Acme.Collections.Stack*();

## 1.3 类型和变量

C# 中有两种类型：*值类型* 和 *引用类型*。值类型的变量直接包含其数据，而引用类型的变量存储对其数据的引用，后者称为对象。使用引用类型时，两个变量可能引用同一个对象，因此对一个变量的操作可能影响另一个变量引用的对象。使用值类型时，每个变量都有自己的数据副本，对一个变量的操作不可能影响另一个变量（ref 和 out 参数变量的情况除外）。

> **乔恩·斯凯特** 为引用类型选择“引用”一词或许并不恰当。它在考虑参数传递的按引用传递和按值传递语义差异时，导致了大量混淆（或至少是误传）。
>
> 值类型和引用类型之间的区别可能是教 C# 初学者最重要的一点：在理解这一点之前，几乎其他任何东西都说不通。

> **埃里克·利佩特** 关于值类型最常见的误解是它们“存储在栈上”，而引用类型“存储在堆上”。首先，这是运行时的实现细节，而不是关于语言的事实。其次，这对初学者来说毫无解释意义。第三，这是错误的：是的，引用类型实例关联的数据存储在堆上，但这些数据可以包含值类型的实例，因此值类型有时也存储在堆上。第四，如果值类型和引用类型的区别在于存储细节，那么 CLR 团队会将它们称为“栈类型”和“堆类型”。真正的区别在于，值类型按值复制，而引用类型按引用复制；运行时如何分配存储以实现生命周期规则，在绝大多数主流编程场景中并不重要。

> **比尔·瓦格纳** C# 强迫你为自己的类型做出值语义与引用语义之间的重要决策。使用你类型的开发人员不能在每次使用时做出该决策（如同在 C++ 中那样）。你需要考虑类型的使用模式，并在这两种类型之间做出谨慎的决策。

> **弗拉基米尔·列舍特尼科夫** C# 还支持不安全指针类型，这些类型在本规范末尾描述。它们被称为“不安全”，因为疏忽地使用它们可能会以编译器无法捕获的方式破坏类型安全。

C# 的值类型进一步划分为 *简单类型*、*枚举类型*、*结构类型* 和 *可变类型*。C# 的引用类型进一步划分为 *类类型*、*接口类型*、*数组类型* 和 *委托类型*。

下表概述了 C# 的类型系统。

| 类别 | | 描述 |
| :--- | :--- | :--- |
| 值类型 | 简单类型 | 有符号整型：`sbyte`、`short`、`int`、`long` |
| | | 无符号整型：`byte`、`ushort`、`uint`、`ulong` |
| | | Unicode 字符：`char` |
| | | IEEE 浮点型：`float`、`double` |
| | | 高精度十进制：`decimal` |
| | | 布尔型：`bool` |
| | 枚举类型 | 形式为 `enum E {...}` 的用户定义类型 |
| | 结构类型 | 形式为 `struct S {...}` 的用户定义类型 |
| | 可空类型 | 所有其他值类型带有 `null` 值的扩展 |
| 引用类型 | 类类型 | 所有其他类型的最终基类：`object` |
| | | Unicode 字符串：`string` |
| | | 形式为 `class C {...}` 的用户定义类型 |
| | 接口类型 | 形式为 `interface I {...}` 的用户定义类型 |
| | 数组类型 | 单维和多维；例如，`int[]` 和 `int[, ]` |
| | 委托类型 | 形式如 `delegate int D(...)` 的用户定义类型 |

八种整型支持以有符号或无符号形式表示的 8 位、16 位、32 位和 64 位值。

