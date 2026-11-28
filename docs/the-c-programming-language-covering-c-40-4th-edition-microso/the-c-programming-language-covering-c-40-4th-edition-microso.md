# C# 编程语言（C# 4.0 覆盖版）（第4版）（Microsoft Windows 开发系列）

## Foreword

自 2000 年夏季 .NET 推出至今，已有十年之久。对我来说，.NET 的意义在于本地执行的托管代码与程序间通信的 XML 消息传递这一“双重组合”。当时我并未意识到 C# 会变得如此重要。

从 .NET 诞生之初，C# 就为开发者理解和与 .NET 交互提供了主要视角。询问普通 .NET 开发者值类型与引用类型的区别，他或她会迅速回答：“结构体与类”，而不是“继承自 System.ValueType 的类型与不继承的类型”。为什么？因为人们使用语言——而非 API——来向运行时传达他们的想法和意图，更重要的是，向彼此传达。

难以言表，一门优秀的语言对整个平台成功有多么重要。C# 最初对于确立人们思考 .NET 的基准至关重要。随着 .NET 的发展，C# 变得更加重要，因为迭代和真正的闭包（也称为匿名方法）等功能被引入开发者，它们是由 C# 编译器实现的纯语言特性，而非平台原生功能。C# 是 .NET 创新的重要中心，这一事实在 C# 3.0 中变得更加明显，当时引入了标准化查询运算符、紧凑的 Lambda 表达式、扩展方法以及对表达式树的运行时访问——同样，这一切都由语言和编译器的发展所驱动。C# 4.0 中最重要的功能是动态调用，它也很大程度上是语言和编译器的功能，而非对 CLR 本身的更改。

很难在不提及其发明者和持续守护者 Anders Hejlsberg 的情况下谈论 C#。在 C# 3.0 设计周期期间，我有幸参加了几个月剩余的 C# 设计会议，观看 Anders 工作令人启发。他对开发者会喜欢或不喜欢什么的直觉堪称世界级——与此同时，Anders 对其设计团队极其包容，并设法做出最佳设计。

特别是在 C# 3.0 中，Anders 具有将函数式语言社区的关键思想转化为广大受众可接受内容的非凡能力。这并非易事。Guy Steele 曾评价 Java：“我们并非要赢得 Lisp 程序员；我们瞄准的是 C++ 程序员。我们成功地将其中许多人拖到了 Lisp 一半的路程。”当我看 C# 3.0 时，我认为 C# 已成功地将至少一名 C++ 开发者（我本人）拖到了大部分剩余路程。C# 4.0 通过增加能够干净利落地编写不依赖静态类型定义的程序的能力，实现了向 Lisp（以及 JavaScript、Python、Ruby 等）迈出的下一步。

尽管 C# 很出色，但人们仍需要一份同时使用自然语言（本例中为英语）和某种形式化语言（BNF）编写的文档，以理解其精妙之处并确保我们都在使用同一种 C#。你手中的这本书就是那份文档。根据我自己的经验，我可以肯定地说，每位阅读本书的 .NET 开发者都会至少有一次“顿悟”时刻，并因此成为更好的开发者。

祝阅读愉快。

Don Box
华盛顿州雷德蒙
2010 年 5 月

## Preface

C# 项目始于 12 多年前，即 1998 年 12 月，其目标是为新的、尚未命名的 .NET 平台创建一种简单、现代、面向对象且类型安全的编程语言。从那时起，C# 已经走得很远。该语言现在被超过一百万程序员使用，并已发布四个版本，每个版本都增加了几个主要新功能。

本书也是第四版。它提供了 C# 编程语言的完整技术规范。此最新版本包含两种以前版本中没有的新材料。当然，最重要的是，它已更新以涵盖 C# 4.0 的新功能，包括动态绑定、命名和可选参数，以及协变和逆变泛型类型。此次修订的总体主题是让 C# 更开放地与 .NET 环境之外的对象进行交互。正如 C# 3.0 中的 LINQ 为访问外部数据源的代码赋予了语言集成的感觉，C# 4.0 的动态绑定也使得与来自 Python、Ruby 和 JavaScript 等动态编程语言的对象交互感觉对 C# 来说是原生的。

本书的上一版引入了由知名 C# 专家编写的注释概念。我们对这一功能收到了一致热情的反馈，并非常高兴能够在全书中提供新一轮来自新老注释者的深入且有趣的见解、指南、背景和观点。我们很高兴看到注释继续补充核心材料，并帮助 C# 功能栩栩如生。

许多人参与了 C# 语言的创建。C# 1.0 的语言设计团队由 Anders Hejlsberg、Scott Wiltamuth、Peter Golde、Peter Sollich 和 Eric Gunnerson 组成。C# 2.0 的语言设计团队由 Anders Hejlsberg、Peter Golde、Peter Hallam、Shon Katzenberger、Todd Proebsting 和 Anson Horton 组成。

此外，C# 和 .NET 公共语言运行时中泛型的设计和实现基于微软研究院 Don Syme 和 Andrew Kennedy 构建的 "Gyro" 原型。C# 3.0 由 Anders Hejlsberg、Erik Meijer、Matt Warren、Mads Torgersen、Peter Hallam 和 Dinesh Kulkarni 设计。C# 4.0 的设计团队包括 Anders Hejlsberg、Matt Warren、Mads Torgersen、Eric Lippert、Jim Hugunin、Lucian Wischik 和 Neal Gafter。

不可能感谢所有影响 C# 设计的许多人，但我们仍然对他们心怀感激。没有什么好的设计是真空中产生的，我们从庞大而热情的开发者社区获得的持续反馈是无价的。

C# 一直是，并且将继续是我们参与过的最具挑战性和最令人兴奋的项目之一。我们希望你使用 C# 的乐趣，与我们创建它的乐趣一样多。

Anders Hejlsberg
Mads Torgersen
Scott Wiltamuth
Peter Golde

*华盛顿州西雅图*
*2010 年 9 月*

![](img/1951d9c1189743fdeb88db2cbfdf4aef_14_0.png)

## About the Authors

**Anders Hejlsberg** 是编程传奇。他是 C# 语言的架构师，也是微软技术院士。他于 1996 年加入微软公司，此前在 Borland 工作了 13 年，担任 Delphi 和 Turbo Pascal 的首席架构师。

**Mads Torgersen** 是微软公司 C# 语言的项目经理，负责日常语言设计流程并维护语言规范。

**Scott Wiltamuth** 是微软公司 Visual Studio Professional 团队的项目管理总监。在微软，他参与过多种开发工具的工作，包括 OLE Automation、Visual Basic、Visual Basic for Applications、VBScript、JScript、Visual J++ 和 Visual C#。

**Peter Golde** 是原始 Microsoft C# 编译器的首席开发人员。作为标准化 C# 的 ECMA 委员会的主要微软代表，他领导了编译器的实现并参与了语言设计。他目前是微软公司的架构师，负责编译器工作。

*本页故意留空*

## About the Annotators

**Brad Abrams** 是微软公司公共语言运行时和 .NET Framework 团队的创始成员，最近担任 WCF 和 WF 的项目管理总监。Brad 自 1998 年起就开始设计 .NET Framework 的部分内容，当时他开始从事框架设计工作，构建了作为 .NET Framework 核心部分交付的 BCL（基类库）。Brad 于 1997 年毕业于北卡罗来纳州立大学，获得计算机科学学士学位。Brad 的出版物包括：_框架设计准则，第二版_ (Addison-Wesley, 2009)，和 _.NET Framework 标准库带注释参考_（第 1 和 2 卷）（Addison-Wesley, 2006）。

**Joseph Albahari** 是 _C# 4.0 精粹_ (O’Reilly, 2007)、_C# 3.0 口袋参考_ (O’Reilly, 2008) 和 _LINQ 口袋参考_ (O’Reilly, 2008) 的合著者。他在健康、教育和电信行业拥有 17 年的高级开发人员和软件架构师经验，是 LINQPad 的作者，这是一个用于在 LINQ 中交互式查询数据库的实用程序。

**Krzysztof Cwalina** 是微软 .NET Framework 团队的首席架构师。他微软职业生涯的起点是为 Framework 的第一个版本设计 API。目前，他正在领导开发、推广和应用设计与架构标准以用于 .NET Framework 的开发工作。他是 _框架设计准则_ (Addison-Wesley, 2005) 的合著者。可通过他的博客 http://blogs.msdn.com/kcwalina 联系他。

**Jesse Liberty** (“Silverlight Geek”) 是微软公司的高级项目经理，也是众多畅销编程书籍和数十篇热门文章的作者。他也是全球各类活动的常客演讲者。他的博客 http://JesseLiberty.com 是 Silverlight、WPF 和 Windows Phone 7 开发者的必读内容。Jesse 拥有超过二十年的实际编程经验，包括曾任 Citi 副总裁和 AT&T 杰出软件工程师。可以通过他的博客联系他，并关注 @JesseLiberty。





Eric Lippert 是 Microsoft C# 编译器团队的高级开发人员。他参与了 Visual Basic、VBScript、JScript 和 C# 语言以及 Visual Studio Tools For Office 的设计与实现。关于这些主题及更多内容的博客可在 http://blogs.msdn.com/EricLippert 上找到。

Christian Nagel 是 Microsoft 区域总监和 MVP。他著有多本书，包括 Professional C# 4 with .NET 4 (Wrox, 2010) 和 Enterprise Services with the .NET Framework (Addison-Wesley, 2005)。作为 CN innovation 的创始人和 thinktecture 的合作伙伴，他就各种 Microsoft .NET 技术教授和指导软件开发人员。可以通过 http://www.cninnovation.com 联系 Christian。

Vladimir Reshetnikov 是 Visual C# 的 Microsoft MVP。他拥有超过八年的软件开发经验，以及约六年的 Microsoft .NET 和 C# 经验。可以通过他的博客 http://nikov-thoughts.blogspot.com 联系他。

Marek Safar 是 Novell C# 编译器团队的首席开发人员。在过去五年中，他一直在开发 Mono C# 编译器的大部分功能。可以通过他的博客 http://mareksafar.blogspot.com 联系他。

Chris Sells 是 Microsoft Corporation Business Platform Division（又称 SQL Server 分部）的项目经理。他著有多本书，包括 Programming WPF (O’Reilly, 2007)、Windows Forms 2.0 Programming (Addison-Wesley, 2006) 和 ATL Internals (Addison-Wesley, 1999)。在业余时间，Chris 主持各种会议，并在 Microsoft 内部产品团队讨论列表中惹是生非。关于 Chris 及其各种项目的更多信息，可在 http://www.sellsbrothers.com 上找到。

Peter Sestoft 是丹麦哥本哈根 IT 大学的软件开发教授。他曾是 2003 年至 2006 年 ECMA International C# 标准化委员会的成员，并著有 C# Precisely (MIT Press, 2004) 和 Java Precisely (MIT Press, 2005)。可以在 http://www.itu.dk/people/sestoft 找到他。

Jon Skeet 是 C# in Depth (Manning, 2010) 的作者，也是一名 C# MVP。他在伦敦为 Google 工作，在业余时间撰写和演讲关于 C# 的内容。他的博客位于 http://msmvps.com/jon.skeet —— 或者你可以在大多数日子在 Stack Overflow (http://stackoverflow.com) 上看到他回答问题。

Bill Wagner 是 SRT Solutions 的创始人，Microsoft 区域总监，也是一名 C# MVP。他职业生涯的绝大部分时间都在花括号之间度过。他是 Effective C# (Addison-Wesley, 2005) 和 More Effective C# (Addison-Wesley, 2009) 的作者，曾是 Visual Studio Magazine 的 C# 专栏作家，也是 MSDN 上 C# 开发人员中心的撰稿人。可以在 http://srtsolutions.com/blogs/billwagner 上关注他关于 C# 和其他主题的不断演变的想法。

# 1. 简介

C#（读作“See Sharp”）是一种简单、现代、面向对象且类型安全的编程语言。C# 源自 C 语言家族，C、C++ 和 Java 程序员都会立即感到熟悉。C# 由 ECMA International 标准化为 ECMA-334 标准，并由 ISO/IEC 标准化为 ISO/IEC 23270 标准。Microsoft 针对 .NET Framework 的 C# 编译器是这两项标准的符合性实现。

C# 是一种面向对象的语言，但 C# 还进一步包含对面向组件编程的支持。当代软件设计越来越依赖于以自包含且自描述的功能包形式存在的软件组件。此类组件的关键在于：它们提供带有属性、方法和事件的编程模型；它们具有提供组件声明性信息的特性；并且它们包含自己的文档。C# 提供语言构造来直接支持这些概念，使得 C# 成为创建和使用软件组件的非常自然的语言。

多项 C# 功能有助于构建健壮且持久的应用程序：垃圾回收会自动回收未使用对象占用的内存；异常处理为错误检测和恢复提供了结构化且可扩展的方法；而语言的类型安全设计使得从未初始化的变量读取、越界索引数组或执行未检查的类型转换都变得不可能。

C# 具有一个统一的类型系统。所有 C# 类型（包括 int 和 double 等原始类型）都继承自单一根对象类型。因此，所有类型共享一组常见操作，任何类型的值都可以以一致的方式存储、传输和操作。此外，C# 支持用户定义的引用类型和值类型，允许动态分配对象以及内联存储轻量级结构。

为确保 C# 程序和库能够以兼容的方式随时间演进，C# 的设计中高度重视版本控制。许多编程语言对此问题关注甚少。因此，当引入依赖库的较新版本时，使用这些语言编写的程序比必要时更容易出现故障。C# 设计中直接受版本控制考虑影响的方面包括独立的 virtual 和 override 修饰符、方法重载解析规则，以及对显式接口成员声明的支持。

本章余下部分将描述 C# 语言的基本特性。尽管后续章节以注重细节且有时带有数学性质的方式描述规则和例外，但本章力求在牺牲完整性的前提下做到清晰简洁。其目的是向读者介绍该语言，以便于编写早期程序和阅读后续章节。

> **CHRIS SELLS** 我完全同意“现代、面向对象且类型安全”这一说法，但 C# 已不再像从前那样简单。不过，考虑到该语言在 C# 2.0 中增加了泛型和匿名委托等功能，在 C# 3.0 中增加了 LINQ 相关功能，在 C# 4.0 中增加了动态值，程序本身变得更简单、更易读、更易于维护——这应该是任何编程语言的目标。

> **ERIC LIPPERT** C# 也越来越成为一种函数式编程语言。类型推断、Lambda 表达式和单子式查询推导等功能，允许传统的面向对象开发人员使用函数式语言中的这些思想，以提高语言的表达能力。

> **CHRISTIAN NAGEL** C# 不是一种纯粹的面向对象语言，而是一种随时间扩展以在 C# 主要应用领域获得更高生产力的语言。使用 C# 3.0 编写的程序可能与使用 C# 1.0 及函数式编程构造编写的程序截然不同。

> **JON SKEET** C# 的某些方面无疑使这种语言随着时间的推移变得更加函数式——但与此同时，在 C# 3.0 中，自动实现的属性和对象初始化器都鼓励了可变性。未来是否会出现鼓励不可变性的功能，以及对元组、模式匹配和尾递归等其他领域的支持，将值得关注。

> **BILL WAGNER** 自 C# 规范的第一个版本以来，本节一直未发生变化。显然，语言已经增长并添加了新的惯用法——然而 C# 仍然是一门易于上手的语言。这些高级功能始终触手可及，但并非每个程序都需要它们。即使 C# 变得越来越强大，它对于缺乏经验的开发人员来说仍然易于上手。

## 1.1 Hello, World

“Hello, World”程序传统上用于介绍一种编程语言。以下是 C# 中的示例：

```
using System;
class Hello
{
    static void Main() {
        Console.WriteLine("Hello, World");
    }
}
```

C# 源文件通常具有 `.cs` 文件扩展名。假设“Hello, World”程序存储在文件 `hello.cs` 中，则可以使用 Microsoft C# 编译器通过命令行对其进行编译

```
csc hello.cs
```

这将生成名为 `hello.exe` 的可执行程序集。运行此应用程序时生成的输出是

```
Hello, World
```

“Hello, World”程序以引用 `System` 命名空间的 `using` 指令开头。命名空间为组织 C# 程序和库提供了一种分层方式。命名空间包含类型和其他命名空间——例如，`System` 命名空间包含许多类型，如程序中引用的 `Console` 类，以及许多其他命名空间，例如 `IO` 和 `Collections`。引用给定命名空间的 `using` 指令允许不带限定符地使用该命名空间的成员类型。由于 `using` 指令，该程序可以使用 `Console.WriteLine` 作为 `System.Console.WriteLine` 的简写。

“Hello, World”程序声明的 `Hello` 类只有一个成员，即名为 `Main` 的方法。`Main` 方法使用 `static` 修饰符声明。虽然实例方法可以使用关键字 `this` 引用特定的封闭对象实例，但静态方法在不引用特定对象的情况下运行。按照惯例，名为 `Main` 的静态方法充当程序的入口点。

程序的输出由 `System` 命名空间中 `Console` 类的 `WriteLine` 方法生成。此类由 .NET Framework 类库提供，默认情况下，Microsoft C# 编译器会自动引用这些类库。请注意，C# 本身没有单独的运行时库。相反，.NET Framework *就是* C# 的运行时库。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_20_0.png)





# 1. Introduction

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




# 1. 引言

> **JON SKEET** 很高兴 byte 是无符号类型！在 Java 中 byte 是有符号类型（且没有无符号对应类型）这一事实，使得大量位操作毫无必要地容易出错。
>
> 说不定我们都应该多使用 uint，顺便说一句；我确信许多开发者在需要整数类型时默认会选用 int。框架设计师当然也属于这一类：为什么 String.Length 应该是有符号的？

> **ERIC LIPPERT** 对 Jon 问题的答案是，该框架设计为与公共语言规范（CLS）配合良好。CLS 定义了一组基本语言特性，所有 CLS 兼容语言都应能够使用；无符号整数不在 CLS 子集中。

两个浮点类型 float 和 double 分别使用 32 位单精度和 64 位双精度 IEEE 754 格式表示。

decimal 类型是一种 128 位数据类型，适用于财务和货币计算。

> **JON SKEET** 这两段话暗示 decimal 不是浮点类型。它是——只是浮点小数类型，而 float 和 double 是浮点二进制类型。

C# 的 bool 类型用于表示布尔值——即 true 或 false 的值。

C# 中的字符和字符串处理使用 Unicode 编码。char 类型表示一个 UTF-16 代码单元，string 类型表示一系列 UTF-16 代码单元。

下表总结了 C# 的数值类型。

| 类别 | 位数 | 类型 | 范围/精度 |
| :--- | :--- | :--- | :--- |
| 有符号整型 | 8 | sbyte | −128…127 |
| | 16 | short | −32,768…32,767 |
| | 32 | int | −2,147,483,648…2,147,483,647 |
| | 64 | long | −9,223,372,036,854,775,808…9,223,372,036,854,775,807 |

# 1. 引言

| 类别 | 位数 | 类型 | 范围/精度 |
| :--- | :--- | :--- | :--- |
| 无符号整型 | 8 | `byte` | 0...255 |
| | 16 | `ushort` | 0...65,535 |
| | 32 | `uint` | 0...4,294,967,295 |
| | 64 | `ulong` | 0...18,446,744,073,709,551,615 |
| 浮点型 | 32 | `float` | $1.5 \times 10^{-45}$ 到 $3.4 \times 10^{38}$，7 位精度 |
| | 64 | `double` | $5.0 \times 10^{-324}$ 到 $1.7 \times 10^{308}$，15 位精度 |
| 十进制型 | 128 | `decimal` | $1.0 \times 10^{-28}$ 到 $7.9 \times 10^{28}$，28 位精度 |

> **CHRISTIAN NAGEL** 我们在不同平台上使用 C++ 时遇到的问题之一是，标准没有定义 `short`、`int` 和 `long` 使用的位数。标准仅定义 `short <= int <= long`，这导致在 16 位、32 位和 64 位平台上大小不同。使用 C# 时，无论使用哪个平台，数值类型的长度都有明确定义。

C# 程序使用 *类型声明* 来创建新类型。类型声明指定新类型的名称和成员。C# 的五类类型可由用户定义：类类型、结构类型、接口类型、枚举类型和委托类型。

类类型定义包含数据成员（字段）和函数成员（方法、属性等）的数据结构。类类型支持单继承和多态，这是派生类扩展和特化基类的机制。

> **ERIC LIPPERT** 选择在类中支持单继承而非多继承，一举消除了多继承语言中常见的许多复杂边界情况。

结构类型与类类型相似，因为它表示带有数据成员和函数成员的结构。但是，与类不同，结构是值类型，不需要堆分配。结构类型不支持用户指定的继承，所有结构类型都隐式继承自类型 `object`。

> > **VLADIMIR RESHETNIKOV** 结构间接继承自 object。它们的隐式直接基类是 System.ValueType，而 System.ValueType 又直接继承自 object。

接口类型定义一个契约，即一组公共函数成员的命名集合。实现接口的类或结构必须提供接口函数成员的实现。接口可以继承自多个基接口，类或结构可以实现多个接口。

委托类型表示对具有特定参数列表和返回类型的方法的引用。委托使得可以将方法视为可分配给变量并作为参数传递的实体。委托类似于其他一些语言中函数指针的概念，但与函数指针不同，委托是面向对象且类型安全的。

类、结构、接口和委托类型都支持泛型，因此可以用其他类型进行参数化。

枚举类型是带有命名常量的独立类型。每个枚举类型都有一个基础类型，必须是八种整型之一。枚举类型的值集与基础类型的值集相同。

> > **VLADIMIR RESHETNIKOV** 枚举类型的声明中不能有类型参数。尽管如此，如果嵌套在泛型类或结构类型中，它们可以是泛型的。此外，C# 在不安全代码中支持对泛型枚举类型的指针。有时在本规范中，枚举类型也被称为“枚举类型”（enumeration types）。这两个名称完全可以互换。

C# 支持任何类型的单维和多维数组。与上面列出的类型不同，数组类型在使用前不需要声明。相反，数组类型是通过在类型名称后加上方括号来构造的。例如，int[] 是 int 的一维数组，int[,] 是 int 的二维数组，int[][] 是 int 的一维数组的一维数组。

可空类型在使用前也不需要声明。对于每个非可空值类型 T，都有一个对应的可空类型 T?，它可以保存额外的 null 值。例如，int? 是一种可以保存任何 32 位整数或 null 值的类型。

> > **CHRISTIAN NAGEL** T? 是 Nullable<T> 结构的 C# 简写表示法。

# 1. 引言

1. 引言

> **ERIC LIPPERT** 在 C# 1.0 中，我们有可空引用类型和非可空值类型。在 C# 2.0 中，我们添加了可空值类型。但是没有非可空引用类型。如果我们重来一次，可能会从第一天起就将可空性和非可空性纳入类型系统。不幸的是，将非可空引用类型添加到为其设计的现有类型系统中很困难。我们不断收到关于非可空引用类型的功能请求；这将是一个很棒的功能。然而，代码契约在很大程度上解决了非可空引用类型所解决的问题；如果你想在程序中强制实施非可空性，请考虑使用它们。如果你对这个主题感兴趣，也可以查看 Spec#，这是微软研究院的 C# 版本，确实支持非可空引用类型。

C# 的类型系统是统一的，因此任何类型的值都可以作为对象处理。C# 中的每个类型都直接或间接派生自 object 类类型，而 object 是所有类型的最终基类。引用类型的值只需将其视为 object 类型即可作为对象处理。值类型的值通过执行装箱和拆箱操作作为对象处理。在以下示例中，int 值被转换为 object，然后再转换回 int。

```
using System;

class Test
{
    static void Main() {
        int i = 123;
        object o = i;         // Boxing
        int j = (int)o;       // Unboxing
    }
}
```

当值类型的值转换为 object 类型时，会分配一个对象实例（也称为“箱”）来保存该值，并将值复制到该箱中。相反，当对象引用被强制转换为值类型时，会检查引用的对象是否是正确值类型的箱，如果检查成功，则将箱中的值复制出来。

C# 的统一类型系统实际上意味着值类型可以“按需”成为对象。由于这种统一，使用 object 类型的通用库具有一种可以同时用于引用类型和值类型的类型。

C# 中有几种变量，包括字段、数组元素、局部变量和参数。变量表示存储位置，每个变量都有一个类型，该类型决定可以存储在变量中的值，如下表所示。




## 1.4 表达式

| 变量类型 | 可能内容 |
| :--- | :--- |
| 非可空值类型 | 该精确类型的值 |
| 可空值类型 | null 值或该精确类型的值 |
| object | null 引用、对任何引用类型对象的引用，或对任何值类型装箱值的引用 |
| 类类型 | null 引用、该类类型实例的引用，或从该类类型派生的类实例的引用 |
| 接口类型 | null 引用、实现该接口类型的类类型实例的引用，或实现该接口类型的值类型装箱值的引用 |
| 数组类型 | null 引用、该数组类型实例的引用，或兼容数组类型实例的引用 |
| 委托类型 | null 引用或该委托类型实例的引用 |

## 1.4 表达式

*表达式*由*操作数*和*运算符*构成。表达式的运算符指示要对操作数应用哪些操作。运算符示例包括 +、-、*、/ 和 new。操作数示例包括文本、字段、局部变量和表达式。

当表达式包含多个运算符时，运算符的*优先级*控制各个运算符求值的顺序。例如，表达式 x + y * z 将被求值为 x + (y * z)，因为 * 运算符的优先级高于 + 运算符。

> **ERIC LIPPERT** 优先级控制运算符执行的顺序，但不控制操作数求值的顺序。操作数从左到右求值，就这样。在前面的示例中，将先求值 x，然后是 y，然后是 z，然后执行乘法，最后执行加法。求值操作数 x 发生在 y 之前，因为 x 在 y 的左侧；乘法求值发生在加法之前，因为乘法的优先级更高。

大多数运算符都可以*重载*。运算符重载允许为一个或两个操作数为用户定义的类或结构类型的操作指定用户定义的运算符实现。

### 1. 简介

下表总结了 C# 的运算符，按从高到低的优先级顺序列出了运算符类别。同一类别中的运算符具有相同的优先级。

| 类别 | 表达式 | 描述 |
| :--- | :--- | :--- |
| Primary | x.m | 成员访问 |
| | x(...) | 方法和委托调用 |
| | x[...] | 数组和索引器访问 |
| | x++ | 后增 |
| | x-- | 后减 |
| | new T(...) | 对象和委托创建 |
| | new T(...){...} | 带初始值设定项的对象创建 |
| | new {...} | 匿名对象初始值设定项 |
| | new T[...] | 数组创建 |
| | typeof(T) | 获取 T 的 System.Type 对象 |
| | checked(x) | 在 checked 上下文中计算表达式 |
| | unchecked(x) | 在 unchecked 上下文中计算表达式 |
| | default(T) | 获取类型 T 的默认值 |
| | delegate {...} | 匿名函数（匿名方法） |
| Unary | +x | 标识 |
| | -x | 取负 |
| | !x | 逻辑非 |
| | ~x | 按位取反 |
| | ++x | 前增 |
| | --x | 前减 |
| | (T)x | 将 x 显式转换为类型 T |
| Multiplicative | `x * y` | 乘法 |
| | `x / y` | 除法 |
| | `x % y` | 余数 |
| Additive | `x + y` | 加法、字符串串联、委托组合 |
| | `x - y` | 减法、委托移除 |
| Shift | `x << y` | 左移 |
| | `x >> y` | 右移 |
| Relational and type testing | `x < y` | 小于 |
| | `x > y` | 大于 |
| | `x <= y` | 小于或等于 |
| | `x >= y` | 大于或等于 |
| | `x is T` | 如果 `x` 是 `T`，则返回 `true`，否则返回 `false` |
| | `x as T` | 将 `x` 类型化为 `T`，如果 `x` 不是 `T`，则返回 `null` |
| Equality | `x == y` | 相等 |
| | `x != y` | 不相等 |
| Logical AND | `x & y` | 整数按位 AND，布尔逻辑 AND |
| Logical XOR | `x ^ y` | 整数按位 XOR，布尔逻辑 XOR |
| Logical OR | `x | y` | 整数按位 OR，布尔逻辑 OR |
| Conditional AND | `x && y` | 仅当 `x` 为 `true` 时才计算 `y` |
| Conditional OR | `x \|\| y` | 仅当 `x` 为 `false` 时才计算 `y` |
| Null coalescing | `x ?? y` | 如果 `x` 为 `null`，则计算为 `y`，否则计算为 `x` |
| Conditional | `x ? y : z` | 如果 `x` 为 `true`，则计算 `y`；如果 `x` 为 `false`，则计算 `z` |

*续*

| 赋值或匿名函数 | x = y | 赋值 |
| | x op= y | 复合赋值；支持的运算符为 *= /= %= += -= <<= >>= &= ^= \|= |
| | (T x) => y | 匿名函数（lambda 表达式） |

> **ERIC LIPPERT** 对许多人来说，lambda 和匿名方法语法被描述为运算符往往令人惊讶。它们是不寻常的运算符。更典型的是，你会认为运算符是将表达式作为操作数，而不是形式参数的声明。然而，从语法上讲，lambda 和匿名方法语法就像其他运算符一样是运算符。

## 1.5 语句

程序的操作使用语句来表达。C# 支持多种语句，其中一些语句是通过嵌入语句定义的。

块允许在只允许单个语句的上下文中编写多个语句。块由写在分隔符 { 和 } 之间的语句列表组成。

声明语句用于声明局部变量和常量。

表达式语句用于求值表达式。可用作语句的表达式包括方法调用、使用 new 运算符的对象分配、使用 = 和复合赋值运算符的赋值，以及使用 ++ 和 -- 运算符的递增和递减操作。

选择语句用于根据某个表达式的值从多个可能的语句中选择一个执行。此组包括 if 和 switch 语句。

迭代语句用于重复执行嵌入语句。此组包括 while、do、for 和 foreach 语句。

跳转语句用于转移控制。此组包括 break、continue、goto、throw、return 和 yield 语句。

try...catch 语句用于捕获块执行期间发生的异常，而 try...finally 语句用于指定无论是否发生异常都始终执行的终结代码。

> **ERIC LIPPERT** 这有点不实；当然，finally 块并不总是执行。try 块中的代码可能会进入无限循环，异常可能会触发“快速失败”（这会在不运行任何 finally 块的情况下终止进程），或者有人可能会拔掉墙上的电源线。

checked 和 unchecked 语句用于控制整数类型算术运算和转换的溢出检查上下文。

lock 语句用于为给定对象获取互斥锁，执行语句，然后释放锁。

using 语句用于获取资源，执行语句，然后释放该资源。

下表列出了 C# 的语句，并为每个语句提供了一个示例。

| 语句 | 示例 |
| :--- | :--- |
| 局部变量声明 | static void Main() {
    int a;
    int b = 2, c = 3;
    a = 1;
    Console.WriteLine(a + b + c);
} |
| 局部常量声明 | static void Main() {
    const float pi = 3.1415927f;
    const int r = 25;
    Console.WriteLine(pi * r * r);
} |
| 表达式语句 | static void Main() {
    int i;
    i = 123; // Expression statement
    Console.WriteLine(i); // Expression statement
    i++; // Expression statement
    Console.WriteLine(i); // Expression statement
} |

续



## 1. Introduction

| Statement | Example |
| :--- | :--- |
| if 语句 | ```csharp
static void Main(string[] args) {
    if (args.Length == 0) {
        Console.WriteLine("No arguments");
    }
    else {
        Console.WriteLine("One or more arguments");
    }
}
``` |
| switch 语句 | ```csharp
static void Main(string[] args) {
    int n = args.Length;
    switch (n) {
    case 0:
        Console.WriteLine("No arguments");
        break;
    case 1:
        Console.WriteLine("One argument");
        break;
    default:
        Console.WriteLine("{0} arguments", n);
        break;
    }
}
``` |
| while 语句 | ```csharp
static void Main(string[] args) {
    int i = 0;
    while (i < args.Length) {
        Console.WriteLine(args[i]);
        i++;
    }
}
``` |
| do 语句 | ```csharp
static void Main() {
    string s;
    do {
        s = Console.ReadLine();
        if (s != null) Console.WriteLine(s);
    } while (s != null);
}
``` |

| Statement | Example |
| :--- | :--- |
| **for 语句** | `static void Main(string[] args) {` <br>`for (int i = 0; i < args.Length; i++) {` <br>`Console.WriteLine(args[i]);` <br>`}` <br>`}` |
| **foreach 语句** | `static void Main(string[] args) {` <br>`foreach (string s in args) {` <br>`Console.WriteLine(s);` <br>`}` <br>`}` |
| **break 语句** | `static void Main() {` <br>`while (true) {` <br>`string s = Console.ReadLine();` <br>`if (s == null) break;` <br>`Console.WriteLine(s);` <br>`}` <br>`}` |
| **continue 语句** | `static void Main(string[] args) {` <br>`for (int i = 0; i < args.Length; i++) {` <br>`if (args[i].StartsWith("/")) continue;` <br>`Console.WriteLine(args[i]);` <br>`}` <br>`}` |
| **goto 语句** | `static void Main(string[] args) {` <br>`int i = 0;` <br>`goto check;` <br>`loop:` <br>`Console.WriteLine(args[i++]);` <br>`check:` <br>`if (i < args.Length) goto loop;` <br>`}` |
| **return 语句** | `static int Add(int a, int b) {` <br>`return a + b;` <br>`}` <br>`static void Main() {` <br>`Console.WriteLine(Add(1, 2));` <br>`return;` <br>`}` |

## Introduction

| Statement | Example |
| :--- | :--- |
| `yield` 语句 | static IEnumerable<int> Range(int from, int to) { <br> for (int i = from; i < to; i++) { <br>     yield return i; <br> } <br> yield break; <br> } <br> static void Main() { <br> foreach (int x in Range(-10,10)) { <br>     Console.WriteLine(x); <br> } <br> } |
| `throw` 和 `try` 语句 | static double Divide(double x, double y) { <br> if (y == 0) throw new DivideByZeroException(); <br> return x / y; <br> } <br> static void Main(string[] args) { <br> try { <br>     if (args.Length != 2) { <br>         throw new Exception("Two numbers required"); <br>     } <br>     double x = double.Parse(args[0]); <br>     double y = double.Parse(args[1]); <br>     Console.WriteLine(Divide(x, y)); <br> } <br> catch (Exception e) { <br>     Console.WriteLine(e.Message); <br> } <br> finally { <br>     Console.WriteLine("Good bye!"); <br> } <br> } |
| checked 和 unchecked 语句 | static void Main() { <br> int i = int.MaxValue; <br> checked { <br>     Console.WriteLine(i + 1);     // Exception <br> } <br> unchecked { <br>     Console.WriteLine(i + 1);     // Overflow <br> } <br> } |

| Statement | Example |
| :--- | :--- |
| lock 语句 | `class Account<br>{<br>    decimal balance;<br>    public void Withdraw(decimal amount) {<br>        lock (this) {<br>            if (amount > balance) {<br>                throw new Exception("Insufficient funds");<br>            }<br>            balance -= amount;<br>        }<br>    }<br>}` |
| using 语句 | `static void Main() {<br>    using (TextWriter w = File.CreateText("test.txt")) {<br>        w.WriteLine("Line one");<br>        w.WriteLine("Line two");<br>        w.WriteLine("Line three");<br>    }<br>}` |

## 1.6 Classes and Objects

类是 C# 最基本的类型。类是一种数据结构，将状态（字段）和操作（方法和其他函数成员）合并在一个单元中。类为类的动态创建的实例（也称为对象）提供定义。类支持继承和多态，派生类可以通过这些机制扩展和特化基类。

使用类声明创建新类。类声明以标头开始，该标头指定类的特性和修饰符、类名、基类（如果给出）以及类实现的接口。标头后面是类主体，由花括号 { 和 } 之间的成员声明列表组成。

以下是名为 Point 的简单类的声明：

```
public class Point
{
    public int x, y;

    public Point(int x, int y)
    {
        this.x = x;
        this.y = y;
    }
}
```

使用 new 运算符创建类的实例，该运算符为新实例分配内存，调用构造函数来初始化实例，并返回对实例的引用。以下语句创建两个 Point 对象，并将对这些对象的引用存储在两个变量中：

```
Point p1 = new Point(0, 0);
Point p2 = new Point(10, 20);
```

当对象不再使用时，对象占用的内存会自动回收。在 C# 中，既不需要也不可能显式释放对象。

## 1.6.1 Members

类的成员要么是静态成员，要么是实例成员。静态成员属于类，实例成员属于对象（类的实例）。

> ERIC LIPPERT
> 选择“static”这一术语是因为它对使用类似语言的用户比较熟悉，而不是因为它是描述“由类的所有实例共享”这一概念特别合适或准确的术语。

> JON SKEET
> 我认为“shared”（如 Visual Basic 中所用）也会给人错误的印象。“共享”感觉像是需要一个或多个参与者才能进行的事情，而静态成员不需要类型的任何实例。我对此情况有个完美的术语，但为时已晚，无法将“static”改为“associated-with-the-type-rather-than-with-any-specific-instance-of-the-type”（连字符可选）。

以下表格概述了类可以包含的成员类型。

| 成员 | 描述 |
| :--- | :--- |
| 常量 | 与类关联的常量值 |
| 字段 | 类的变量 |
| 方法 | 类可以执行的计算和操作 |
| 属性 | 与读取和写入类的命名属性相关的操作 |
| 索引器 | 与像数组一样为类的实例建立索引相关的操作 |
| 事件 | 类可以生成的通知 |
| 运算符 | 类支持的转换和表达式运算符 |
| 构造函数 | 初始化类的实例或类本身所需的操作 |
| 析构函数 | 在类的实例被永久丢弃前执行的操作 |
| 类型 | 类声明的嵌套类型 |

### 1.6.2 Accessibility

类的每个成员都有关联的可访问性，它控制能够访问该成员的程序文本区域。以下表格总结了五种可能的可访问性形式。

| 可访问性 | 含义 |
| :--- | :--- |
| public | 访问不受限制 |
| protected | 访问仅限于此类或从此类派生的类 |
| internal | 访问仅限于此程序 |
| protected internal | 访问仅限于此程序或从此类派生的类 |
| private | 访问仅限于此类 |

> KRZYSZTOF CWALINA 人们需要小心使用 public 关键字。C# 中的 public 不等同于 C++ 中的 public！在 C++ 中，它表示“内部于我的编译单元”。在 C# 中，它表示 C++ 中 extern 的含义（即，任何人都可以调用它）。这是一个巨大的区别！





> > **CHRISTIAN NAGEL** 我会将 internal 访问修饰符描述为“访问限于此程序集”，而不是“访问限于此程序”。如果在 DLL 中使用 internal 访问修饰符，引用该 DLL 的 EXE 无法访问它。

> > **ERIC LIPPERT** protected internal 证明是一个有争议且有些不幸的选择。许多使用此功能的人错误地认为 protected internal 意味着“访问限于此程序中的派生类”。也就是说，他们认为它意味着 *更* 限制性的组合，而实际上它意味着 *较* 限制性的组合。记住这种关系的方法是记住成员的“自然”状态是“private”，而每个可访问性修饰符都会使可访问性域变大。

> 假设未来的 C# 语言版本提供了表示“protected 和 internal 的更限制性组合”的语法，那么问题就变成了哪个关键字组合具有该含义。我期盼的是“protenal”或“intected”之一，但我猜想我只能接受失望。

> > **CHRISTIAN NAGEL** C# 定义 protected internal 以限制对此程序集 *或* 从此类派生的类的访问。CLR 还允许限制对此程序集 *和* 从此类派生的类的访问。C++/CLI 通过 public private 访问修饰符（或 private public——顺序无关）提供此 CLR 功能。现实地说，此访问修饰符很少使用。

## 1.6.3 类型参数

类定义可以在类名后跟用尖括号括起来的类型参数名称列表来指定一组类型参数。然后可以在类声明的主体中使用这些类型参数来定义类的成员。在以下示例中，Pair 的类型参数是 TFirst 和 TSecond：

```csharp
public class Pair<TFirst, TSecond>
{
    public TFirst First;
    public TSecond Second;
}
```

声明为接受类型参数的类类型称为泛型类类型。结构、接口和委托类型也可以是泛型的。

**ERIC LIPPERT** 如果需要元组、三元组等，框架 CLR 4 版本中定义的泛型“元组”类型非常实用。

使用泛型类时，必须为每个类型参数提供类型实参：

```csharp
Pair<int, string> pair = new Pair<int, string> { First = 1, Second = "two" };
int i = pair.First;     // TFirst is int
string s = pair.Second; // TSecond is string
```

如上所示的 `Pair<int, string>` 等提供了类型实参的泛型类型称为构造类型。

## 1.6.4 基类

类声明可以在类名和类型参数后跟冒号和基类名称来指定基类。省略基类说明等同于从 object 类型派生。在以下示例中，Point3D 的基类是 Point，Point 的基类是 object：

```csharp
public class Point
{
    public int x, y;
    public Point(int x, int y)
    {
        this.x = x;
        this.y = y;
    }
}

public class Point3D : Point
{
    public int z;
    public Point3D(int x, int y, int z): base(x, y)
    {
        this.z = z;
    }
}
```

类继承其基类的成员。继承意味着类隐式包含其基类的所有成员，但基类的实例构造函数、静态构造函数和析构函数除外。派生类可以向其继承的成员添加新成员，但不能移除继承成员的定义。在前面的示例中，Point3D 从 Point 继承 x 和 y 字段，每个 Point3D 实例包含三个字段：x、y 和 z。

> **JESSE LIBERTY** 关于 C#，没有比继承和多态更重要的概念了。这些概念是语言的核心，也是面向对象编程的灵魂。请阅读本节直到理解为止，或者寻求帮助，或通过额外阅读来补充，但不要跳过它——这些问题是 C# 不可或缺的。

从类类型到其任何基类类型都存在隐式转换。因此，类类型的变量可以引用该类的实例或任何派生类的实例。例如，给定前面的类声明，Point 类型的变量可以引用 Point 或 Point3D：

```csharp
Point a = new Point(10, 20);
Point b = new Point3D(10, 20, 30);
```

## 1.6.5 字段

字段是与类或类的实例相关联的变量。

使用 *static* 修饰符声明的字段定义了一个 *静态字段*。静态字段标识恰好一个存储位置。无论创建多少个类的实例，静态字段始终只有一个副本。

> **ERIC LIPPERT** 对于泛型类型，静态字段是按 *构造* 类型划分的。也就是说，如果你有
>
> ```csharp
> class Stack<T> {
> public readonly static Stack<T> empty = whatever; ... }
> ```
>
> 那么 Stack<int>.empty 是一个与 Stack<string>.empty 不同的字段。

未使用 *static* 修饰符声明的字段定义了一个 *实例字段*。类的每个实例都包含该类所有实例字段的单独副本。

在以下示例中，Color 类的每个实例都有 r、g 和 b 实例字段的单独副本，但 Black、White、Red、Green 和 Blue 静态字段只有一个副本：

```csharp
public class Color
{
    public static readonly Color Black = new Color(0, 0, 0);
    public static readonly Color White = new Color(255, 255, 255);
    public static readonly Color Red = new Color(255, 0, 0);
    public static readonly Color Green = new Color(0, 255, 0);
    public static readonly Color Blue = new Color(0, 0, 255);

    private byte r, g, b;

    public Color(byte r, byte g, byte b)
    {
        this.r = r;
        this.g = g;
        this.b = b;
    }
}
```

如前面的示例所示，*只读字段*可以使用 *readonly* 修饰符声明。对 *只读字段* 的赋值只能作为字段声明的一部分，或在同一类的构造函数中进行。

> ■ **BRAD ABRAMS** *readonly* 保护字段的位置不在类型的构造函数之外被更改，但不保护该位置的值。例如，考虑以下类型：
>
> ```csharp
> public class Names
> {
>     public static readonly StringBuilder FirstBorn = new StringBuilder("Joe");
>     public static readonly StringBuilder SecondBorn = new StringBuilder("Sue");
> }
> ```
>
> 在构造函数之外，直接更改 FirstBorn 实例会导致编译器错误：
>
> ```csharp
> Names.FirstBorn = new StringBuilder("Bliff");
> // Compile error
> ```
>
> 但是，我可以通过修改 StringBuilder 实例来实现完全相同的结果：
>
> ```csharp
> Names.FirstBorn.Remove(0,6).Append("Bliff");
> Console.WriteLine(Names.FirstBorn);    // Outputs "Bliff"
> ```
>
> 正因如此，我们强烈建议将只读字段限制为不可变类型。不可变类型没有任何公开的设置器，例如 *int、double 或 String*。

> **BILL WAGNER** 几个著名的设计模式使用可变类型的只读字段。Adapter、Decorator、Façade 和 Proxy 模式是最明显的示例。当通过组合较小的结构来创建较大的结构时，你通常会使用只读字段来表示这些较小结构的实例。可变类型的只读字段应指示正在使用这些结构模式之一。

## 1.6.6 方法

方法是实现对象或类可以执行的计算或操作的成员。**静态方法**通过类访问。**实例方法**通过类的实例访问。

方法具有一个（可能为空）的 **参数** 列表，表示传递给方法的值或变量引用，以及一个 **返回类型**，指定方法计算并返回的值的类型。如果方法不返回值，则其返回类型为 void。

与类型一样，方法也可以具有一组类型参数，在调用方法时必须为其指定类型实参。与类型不同，类型实参通常可以从方法调用的参数中推断，无需显式给出。

方法的 **签名** 在声明方法的类中必须是唯一的。方法的签名由方法名称、类型参数的数量以及参数的数量、修饰符和类型组成。方法的签名不包括返回类型。

> **ERIC LIPPERT** 泛型类型的一个不幸后果是，构造类型可能会拥有两个签名相同的方法。例如，类 `C<T> { void M(T t){} void M(int t){} ... }` 完全合法，但 `C<int>` 有两个签名相同的 `M` 方法。稍后我们将看到，这种可能性会导致涉及重载解析和显式接口实现的一些有趣场景。一个很好的准则是：不要创建以这种方式在构造时可能产生歧义的泛型类型；此类类型非常令人困惑，并可能产生意外行为。





## 1.6.6.1 参数

参数用于向方法传递值或变量引用。方法的参数在调用方法时，从指定的实参中获取实际值。参数有四种：值参数、引用参数、输出参数和参数数组。

值参数用于输入参数传递。值参数对应一个局部变量，其初始值来自为该参数传递的实参。对值参数的修改不会影响为该参数传递的实参。

> **BILL WAGNER** 对值参数的修改不影响实参这一说法可能具有误导性，因为变异方法可能会改变引用类型参数的内容。值参数本身不会改变，但被引用对象的内容会改变。

值参数可以是可选的，通过指定默认值，以便可以省略相应的实参。

引用参数既用于输入参数传递，也用于输出参数传递。为引用参数传递的实参必须是一个变量，在方法执行期间，引用参数表示与实参变量相同的存储位置。引用参数使用 ref 修饰符声明。以下示例演示了 ref 参数的用法。

```csharp
using System;

class Test
{
    static void Swap(ref int x, ref int y) {
        int temp = x;
        x = y;
        y = temp;
    }

    static void Main() {
        int i = 1, j = 2;
        Swap(ref i, ref j);
        Console.WriteLine("{0} {1}", i, j); // Outputs "2 1"
    }
}
```

> **ERIC LIPPERT** 这种语法应该有助于澄清两种都称为“按引用传递”的事物之间的混淆。引用类型之所以在 C# 中被称为这个名称，是因为它们是“按引用传递”的；你将一个对象实例传递给方法，方法会获得对该对象实例的引用。其他一些代码也可能持有对同一对象的引用。
>
> 引用参数是“按引用传递”的一种略有不同的形式。在这种情况下，引用指向变量本身，而不是某个对象实例。如果该变量恰好包含一个值类型（如前面的示例所示），那是完全合法的。传递的不是值的引用，而是持有该值的变量本身。
>
> 思考引用参数的一个好方法是，引用参数成为作为实参传递的变量的别名。在前面的示例中，x 和 y 本质上是同一个变量。它们引用同一个存储位置。

输出参数用于输出参数传递。输出参数与引用参数类似，区别在于调用者提供的实参的初始值无关紧要。输出参数使用 out 修饰符声明。以下示例演示了 out 参数的用法。

```csharp
using System;
class Test
{
    static void Divide(int x, int y, out int result, out int remainder) {
        result = x / y;
        remainder = x % y;
    }
    static void Main() {
        int res, rem;
        Divide(10, 3, out res, out rem);
        Console.WriteLine("{0} {1}", res, rem); // Outputs "3 1"
    }
}
```

> **ERIC LIPPERT** CLR 直接仅支持 ref 参数。out 参数在元数据中表示为带有特殊属性的 ref 参数，该属性指示 C# 编译器应将此 ref 参数视为 out 参数。这解释了为什么不允许有两个仅在“out/ref-ness”上不同的方法；从 CLR 的角度来看，它们将是两个相同的方法。

*参数数组* 允许向方法传递可变数量的实参。参数数组使用 params 修饰符声明。方法的最后一个参数才能是参数数组，且参数数组的类型必须是一维数组类型。System.Console 类的 Write 和 WriteLine 方法是参数数组用法的良好示例。它们声明如下：

```csharp
public class Console
{
   public static void Write(string fmt, params object[] args) { ... }
   public static void WriteLine(string fmt, params object[] args) { ... }
   ...
}
```

在使用参数数组的方法中，参数数组的行为与常规数组类型参数完全相同。但是，在调用带有参数数组的方法时，可以传递一个参数数组类型的实参，或任意数量的参数数组元素类型的实参。在后一种情况下，会自动创建并初始化一个数组实例，使用给定的实参。此示例

```csharp
Console.WriteLine("x={0} y={1} z={2}", x, y, z);
```

等同于编写以下内容。

```csharp
string s = "x={0} y={1} z={2}";
object[] args = new object[3];
args[0] = x;
args[1] = y;
args[2] = z;
Console.WriteLine(s, args);
```

> **BRAD ABRAMS** 你可能会注意到 params 与 C 语言的 varargs 概念之间的相似之处。为了实现使 C# 非常易于理解的目标，params 修饰符不需要特殊的调用约定或特殊的库支持。因此，它已被证明比 varargs 更不容易出错。

不过，请注意，C# 模型确实会在每次调用时隐式创建一个额外的对象分配（包含数组）。这很少是个问题，但在可能导致低效率的内循环类型场景中，我们建议为主流情况提供重载，仅为边缘情况使用 params 重载。一个示例是 StringBuilder.AppendFormat() 系列重载：

```csharp
public StringBuilder AppendFormat(string format, object arg0);
public StringBuilder AppendFormat(string format, object arg0, object arg1);
public StringBuilder AppendFormat(string format, object arg0, object arg1, object arg2);
public StringBuilder AppendFormat(string format, params object[] args);
```

> **CHRIS SELLS** *params* 实际上只是一个可选快捷方式这一事实的一个不错的副作用是，我不必写一些疯狂的东西，例如：

```csharp
static object[] GetArgs() { ... }

static void Main() {
    object[] args = GetArgs();
    object x = args[0];
    object y = args[1];
    object z = args[2];
    Console.WriteLine("x={0} y={1} z={2}", x, y, z);
}
```

我在这里调用方法并提取参数，只是为了让编译器再次围绕它们创建一个数组。当然，我应该直接这样写：

```csharp
static object[] GetArgs() { ... }

static void Main() {
    Console.WriteLine("x={0} y={1} z={2}", GetArgs());
}
```

然而，如今在 .NET 中返回数组的方法越来越少了，因为大多数人更喜欢使用 `IEnumerable<T>` 以获得灵活性。这意味着你可能会编写如下代码：

```csharp
static IEnumerable<object> GetArgs() { ... }

static void Main() {
    Console.WriteLine("x={0} y={1} z={2}", GetArgs().ToArray());
}
```

如果 *params* 能够直接“理解” `IEnumerable` 就好了。也许下次吧。

## 1.6.6.2 方法体和局部变量

方法体指定调用方法时要执行的语句。

方法体可以声明特定于方法调用的变量。此类变量称为 *局部变量*。局部变量声明指定类型名、变量名，以及可能的初始值。以下示例声明了一个初始值为零的局部变量 `i` 和一个没有初始值的局部变量 `j`。

```csharp
using System;

class Squares
{
    static void Main() {
        int i = 0;
        int j;
        while (i < 10) {
            j = i * i;
            Console.WriteLine("{0} x {0} = {1}", i, j);
            i = i + 1;
        }
    }
}
```

C# 要求在获取局部变量的值之前，该变量必须 *明确赋值*。例如，如果前面 `i` 的声明不包含初始值，编译器会对后续使用 `i` 的地方报错，因为在程序的那些点上 `i` 尚未明确赋值。

方法可以使用 `return` 语句将控制权返回给其调用者。在返回 `void` 的方法中，`return` 语句不能指定表达式。在返回非-`void` 的方法中，`return` 语句必须包含一个计算返回值的表达式。

## 1.6.6.3 静态方法和实例方法

使用 `static` 修饰符声明的方法是 *静态方法*。静态方法不作用于特定实例，只能直接访问静态成员。

> **ERIC LIPPERT**
> 当然，如果静态方法碰巧有一个实例可用，它访问实例成员也是完全合法的。

未使用 `static` 修饰符声明的方法是 *实例方法*。实例方法作用于特定实例，可以访问静态成员和实例成员。调用实例方法的实例可以显式地作为 `this` 访问。在静态方法中引用 `this` 是错误的。

以下 Entity 类同时具有静态成员和实例成员。

```csharp
class Entity
{
    static int nextSerialNo;
    int serialNo;
    public Entity() {
```



```
serialNo = nextSerialNo++;
}
public int GetSerialNo()
{
    return serialNo;
}
public static int GetNextSerialNo()
{
    return nextSerialNo;
}
public static void SetNextSerialNo(int value)
{
    nextSerialNo = value;
}
}
```

每个 Entity 实例包含一个序列号（以及此处未显示的其他一些信息）。Entity 构造函数（类似于实例方法）使用下一个可用的序列号初始化新实例。因为构造函数是实例成员，所以它被允许访问 serialNo 实例字段和 nextSerialNo 静态字段。

GetNextSerialNo 和 SetNextSerialNo 静态方法可以访问 nextSerialNo 静态字段，但它们直接访问 serialNo 实例字段将是错误的。

以下示例展示了 Entity 类的用法。

```
using System;

class Test
{
    static void Main()
    {
        Entity.SetNextSerialNo(1000);
        Entity e1 = new Entity();
        Entity e2 = new Entity();
        Console.WriteLine(e1.GetSerialNo()); // Outputs "1000"
        Console.WriteLine(e2.GetSerialNo()); // Outputs "1001"
        Console.WriteLine(Entity.GetNextSerialNo()); // Outputs "1002"
    }
}
```

请注意，SetNextSerialNo 和 GetNextSerialNo 静态方法是在类上调用的，而 GetSerialNo 实例方法是在类的实例上调用的。

### 1.6.6.4 虚方法、重写方法和抽象方法

当实例方法声明包含 virtual 修饰符时，该方法称为虚方法。当没有 virtual 修饰符时，该方法称为非虚方法。

调用虚方法时，发生调用的实例的运行时类型决定实际要调用的方法实现。在非虚方法调用中，实例的编译时类型是决定性因素。

虚方法可以在派生类中被重写。当实例方法声明包含 override 修饰符时，该方法重写具有相同签名的继承虚方法。与虚方法声明引入新方法不同，重写方法声明通过为该方法提供新实现来特化现有的继承虚方法。

> 埃里克·利珀特 这里有一个微妙之处：被重写的虚方法仍然被视为引入它的类的方法，而不是重写它的类的方法。在某些情况下，重载解析规则更偏爱更派生类型的成员而非基类型的成员；重写方法并不会“移动”该方法在此层次结构中所属的位置。
>
> 在本节开头，我们曾指出 C# 是在考虑版本控制的情况下设计的。这是有助于防止“脆弱基类综合征”导致版本控制问题的功能之一。

抽象方法是没有实现的虚方法。抽象方法使用 abstract 修饰符声明，并且只允许在也声明为 abstract 的类中声明。抽象方法必须在每个非抽象派生类中被重写。

以下示例声明了一个抽象类 Expression，它表示表达式树节点，以及三个派生类 Constant、VariableReference 和 Operation，它们分别实现常量、变量引用和算术运算的表达式树节点。（这与 §4.6 中引入的表达式树类型类似，但不应与其混淆。）

```
using System;
using System.Collections;
public abstract class Expression
{
    public abstract double Evaluate(Hashtable vars);
}
```

```
public class Constant: Expression
{
    double value;
    
    public Constant(double value) {
        this.value = value;
    }
    
    public override double Evaluate(Hashtable vars) {
        return value;
    }
}

public class VariableReference: Expression
{
    string name;
    
    public VariableReference(string name) {
        this.name = name;
    }
    
    public override double Evaluate(Hashtable vars) {
        object value = vars[name];
        if (value == null) {
            throw new Exception("Unknown variable: " + name);
        }
        return Convert.ToDouble(value);
    }
}

public class Operation: Expression
{
    Expression left;
    char op;
    Expression right;
    
    public Operation(Expression left, char op, Expression right) {
        this.left = left;
        this.op = op;
        this.right = right;
    }
    
    public override double Evaluate(Hashtable vars) {
        double x = left.Evaluate(vars);
        double y = right.Evaluate(vars);
        switch (op) {
            case '+': return x + y;
            case '-': return x - y;
            case '*': return x * y;
            case '/': return x / y;
        }
        throw new Exception("Unknown operator");
    }
}
```

前面的四个类可用于建模算术表达式。例如，使用这些类的实例，表达式 x + 3 可以表示如下。

```
Expression e = new Operation(
    new VariableReference("x"),
    '+',
    new Constant(3));
```

Expression 实例的 Evaluate 方法被调用以求值给定表达式并生成 double 值。该方法将一个 Hashtable 作为参数，其中包含变量名（作为条目的键）和值（作为条目的值）。Evaluate 方法是一个虚抽象方法，这意味着非抽象派生类必须重写它以提供实际实现。

Constant 对 Evaluate 的实现只是返回存储的常量。VariableReference 对 Evaluate 的实现在哈希表中查找变量名并返回结果值。Operation 对 Evaluate 的实现首先求值左操作数和右操作数（通过递归调用它们的 Evaluate 方法），然后执行给定的算术运算。

以下程序使用 Expression 类为 x 和 y 的不同值求值表达式 x * (y + 2)。

```
using System;
using System.Collections;

class Test
{
    static void Main() {
        Expression e = new Operation(
            new VariableReference("x"),
            '*',
            new Operation(
                new VariableReference("y"),
                '+',
                new Constant(2)
            )
        );
        Hashtable vars = new Hashtable();
        vars["x"] = 3;
        vars["y"] = 5;
        Console.WriteLine(e.Evaluate(vars));    // Outputs "21"
        vars["x"] = 1.5;
        vars["y"] = 9;
        Console.WriteLine(e.Evaluate(vars));    // Outputs "16.5"
    }
}
```

### 1.6.6.5 方法重载

方法重载允许同一个类中的多个方法具有相同的名称，只要它们具有唯一的签名。在编译重载方法的调用时，编译器使用重载解析来确定要调用的特定方法。重载解析找到与参数最匹配的一个方法，或者如果找不到单一最佳匹配，则报告错误。以下示例展示了重载解析的实际应用。Main 方法中每个调用的注释显示实际调用了哪个方法。

```
class Test
{
    static void F() {
        Console.WriteLine("F()");
    }

    static void F(object x) {
        Console.WriteLine("F(object)");
    }

    static void F(int x) {
        Console.WriteLine("F(int)");
    }
    static void F(double x) {
        Console.WriteLine("F(double)");
    }
    static void F<T>(T x) {
        Console.WriteLine("F<T>(T)");
    }
    static void F(double x, double y) {
        Console.WriteLine("F(double, double)");
    }

    static void Main() {
        F();            // Invokes F()
        F(1);           // Invokes F(int)
        F(1.0);         // Invokes F(double)
        F("abc");       // Invokes F(object)
        F((double)1);   // Invokes F(double)
        F<object>(1);   // Invokes F(object)
        F(1, 1);        // Invokes F(int, int)
        F(1.0, 1.0);    // Invokes F(double, double)
    }
}
```

如示例所示，可以通过显式将参数转换为确切的参数类型和/或显式提供类型参数，始终选择特定方法。

> 布拉德·艾布拉姆斯 方法重载功能可能被滥用。一般来说，只有当所有方法在语义上做相同的事情时，才最好使用方法重载。许多使用方开发人员对方法重载的看法是，一个单一方法接受各种参数。事实上，更改局部变量、参数或属性的类型可能会导致调用不同的重载。开发人员当然不应该看到使用重载决策的副作用。然而，对于用户来说，当同名方法做不同的事情时，可能会感到惊讶。例如，在 .NET Framework 的早期（在 1.0 版发布之前），我们在 string 类上有以下这组重载：

```
public class String {
    public int IndexOf (string value);
    // Returns the index of value with this instance
    public int IndexOf (char value);
    // Returns the index of value with this instance
    public int IndexOf (string value, int startIndex);
    // Returns the first index of any of the
    // characters in value within the current instance
}
```





```csharp
This last overload caused problems, as it does a different thing. For example,

"Joshua, Hannah, Joseph".IndexOf("Hannah"); // Returns 7

but

"Joshua, Hannah, Joseph".IndexOf(new char[] { 'H', 'a', 'n', 'n', 'a', 'h'});
// Returns 3

In this case, it would be better to give the overload that does something a different name:

public class String {
    public int IndexOf(string value);
    // Returns the index of value within this instance
    public int IndexOf(char value);
    // Returns the index of value within this instance
    public int IndexOfAny(char[] value);
    // Returns the first index of any of the
    // characters in value within the current instance
}
```

> **BILL WAGNER** 方法重载和继承不太搭。因为重载解析规则有时会偏向于在最派生类中声明的方法，这有时意味着派生类中声明的方法可能会被选中，而不是基类中看起来是更好匹配的方法。出于这个原因，我建议不要重载在基类中声明的成员。

## 1.6.7 其他函数成员

包含可执行代码的成员统称为类的 *函数成员*。前一节描述了方法，方法是主要的函数成员类型。本节描述 C# 支持的其他类型的函数成员：构造函数、属性、索引器、事件、运算符和析构函数。

下表显示了一个名为 `List<T>` 的泛型类，它实现了可增长的对象列表。该类包含几种最常见的函数成员示例。

```csharp
public class List<T>
{
    
    const int defaultCapacity = 4;

    T[] items;
    int count;

    public List(int capacity = defaultCapacity) {
        items = new T[capacity];
    }

    public int Count {
        get { return count; }
    }
    public int Capacity {
        get {
            return items.Length;
        }
        set {
            if (value < count) value = count;
            if (value != items.Length) {
                T[] newItems = new T[value];
                Array.Copy(items, 0, newItems, 0, count);
                items = newItems;
            }
        }
    }

    public T this[int index] {
        get {
            return items[index];
        }
        set {
            items[index] = value;
            OnChanged();
        }
    }
}
```

| 代码 | 名称 |
| :--- | :--- |
| `public void Add(T item) { if (count == Capacity) Capacity = count * 2; items[count] = item; count++; OnChanged(); } protected virtual void OnChanged() { if (Changed != null) Changed(this, EventArgs.Empty); } public override bool Equals(object other) { return Equals(this, other as List<T>); } static bool Equals(List<T> a, List<T> b) { if (a == null) return b == null; if (b == null || a.count != b.count) return false; for (int i = 0; i < a.count; i++) { if (!object.Equals(a.items[i], b.items[i])) { return false; } } return true; }` | 方法 |
| `public event EventHandler Changed;` | 事件 |
| `public static bool operator ==(List<T> a, List<T> b) { return Equals(a, b); } public static bool operator !=(List<T> a, List<T> b) { return !Equals(a, b); } }` | 运算符 |

### 1.6.7.1 构造函数

C# 支持实例构造函数和静态构造函数。实例构造函数是实现初始化类实例所需操作的成员。静态构造函数是实现类在首次加载时初始化自身所需操作的成员。

构造函数的声明方式类似于方法，没有返回类型，且名称与包含类相同。如果构造函数声明包含 static 修饰符，则它声明一个静态构造函数。否则，它声明一个实例构造函数。

实例构造函数可以重载。例如，`List<T>` 类声明了两个实例构造函数，一个没有参数，另一个接受一个 `int` 参数。实例构造函数使用 `new` 运算符调用。以下语句分别使用 `List` 类的每个构造函数分配两个 `List<string>` 实例。

```csharp
List<string> list1 = new List<string>();
List<string> list2 = new List<string>(10);
```

与其他成员不同，实例构造函数不会被继承，类中只有实际声明的实例构造函数。如果为类未提供任何实例构造函数，则会自动提供一个无参数的空构造函数。

> **BRAD ABRAMS** 构造函数应该是惰性的！最佳实践是在构造函数中只做最少的工作——也就是说，只是捕获参数以供稍后使用。例如，你可能会捕获文件名或数据库路径，但不要在绝对必要之前打开这些外部资源。这种做法有助于确保可能稀缺的资源在尽可能短的时间内被分配。
>
> 我最近在 LINQ to Entities 的 `DataContext` 类中就为此问题吃过亏。它会在提供的连接字符串中打开数据库，而不是等到需要时再执行该操作。对于我的测试用例，我直接提供了测试可疑数据，实际上从不想打开数据库。这种不必要的活动不仅会导致性能损失，还会使场景更加复杂。

### 1.6.7.2 属性

*属性* 是字段的自然扩展。两者都是带有关联类型的命名成员，访问字段和属性的语法相同。但是，与字段不同，属性不表示存储位置。相反，属性具有 *访问器*，用于指定在读取或写入其值时要执行的语句。

> **JESSE LIBERTY** 对于类的创建者来说，属性看起来像一个方法，允许开发人员在设置或检索基础值之前添加行为。相比之下，属性对类的客户端来说就像一个字段，通过赋值运算符提供直接、不受阻碍的访问。

- **ERIC LIPPERT** 一个标准的“最佳实践”是始终将类似字段的数据作为带有 getter 和 setter 的属性公开，而不是公开字段。这样，如果你想为 getter 和 setter 添加功能（例如，日志记录、数据绑定、安全检查），你可以轻松做到，而不会“破坏”任何可能依赖字段始终存在的代码消费者。

尽管从某种意义上说，这种做法违反了另一条好建议（“避免过早泛化”），但新的“自动实现属性”功能使得使用属性而不是字段作为类型公共接口的一部分变得非常容易和自然。

- **CHRIS SELLS** Eric 说得太好了，我想展示一个示例。永远不要将字段设为公共：

```csharp
class Cow
{
    public int Milk; // BAD!
}
```

如果你不想在存储之外添加任何内容，让编译器为你实现属性：

```csharp
class Cow
{
    public int Milk { get; set; } // Good
}
```

这样，客户端绑定到属性的 getter 和 setter，以便你以后可以接管编译器的实现来做一些花哨的事情：

```csharp
class Cow {
    bool gotMilk = false;
    int milk;
    public int Milk {
        get {
            if ( !gotMilk ) {
                milk = ApplyMilkingMachine();
                gotMilk = true; }
            return milk;
        }
        set {
            ApplyReverseMilkingMachine(value); // The cow might not like this..
            milk = value;
        }
    }
}
...
```

另外，我非常喜欢下面这种惯用法，适用于你知道计算值将在程序中使用的情况：

```csharp
class Cow {
    public Cow() {
        Milk = ApplyMilkingMachine();
    }
}

public int Milk { get; private set; }

...
}
```

在这种情况下，我们正在预计算属性，如果不知道是否需要它，这是一种浪费。如果我们知道，我们可以通过消除标志、一些分支逻辑和存储管理来节省代码中的一些复杂性。

> **BILL WAGNER** 属性访问在用户看来就像字段访问——他们自然会期望它们在各方面都像字段访问一样工作，包括性能。如果 get 访问器需要做大量工作（例如读取文件或查询数据库），则应将其公开为方法，而不是属性。调用者期望方法可能会做更多工作。
>
> 出于同样的原因，对属性访问器的重复调用（中间没有代码）应该返回相同的值。DateTime.Now 是框架中极少数不遵循此建议的示例之一。

属性的声明方式类似于字段，只是声明以 get 访问器和/或 set 访问器结尾，写在 { 和 } 分隔符之间，而不是以分号结尾。同时具有 get 访问器和 set 访问器的属性是读写属性，只有 get 访问器的属性是只读属性，只有 set 访问器的属性是只写属性。

get 访问器对应于一个无参数且返回值为属性类型的方法。除作为赋值目标外，当属性在表达式中被引用时，会调用属性的 get 访问器来计算属性的值。





设置访问器对应于具有一个名为 value 的参数且无返回类型的方法。当属性作为赋值的目标或 ++ 或 -- 的操作数被引用时，将调用设置访问器，并提供一个包含新值的参数。

List<T> 类声明了两个属性，Count 和 Capacity，分别是只读和读写。以下是使用这些属性的示例。

```csharp
List<string> names = new List<string>();
names.Capacity = 100;     // Invokes set accessor
int i = names.Count;      // Invokes get accessor
int j = names.Capacity;   // Invokes get accessor
```

与字段和方法类似，C# 支持实例属性和静态属性。静态属性使用 static 修饰符声明，而实例属性则不使用。

属性的访问器可以是虚拟的。当属性声明包含 virtual、abstract 或 override 修饰符时，它适用于属性的访问器。

> **VLADIMIR RESHETNIKOV** 如果虚拟属性恰好有一个私有访问器，则此访问器在 CLR 中实现为非虚方法，并且不能在派生类中重写。

### 1.6.7.3 索引器

索引器是一种成员，它使对象可以像数组一样被索引。索引器的声明方式类似于属性，不同之处在于成员名为 this，后跟写在分隔符 [ 和 ] 之间的参数列表。这些参数可在索引器的访问器中使用。与属性类似，索引器可以是读写、只读和只写，且索引器的访问器可以是虚拟的。

List<T> 类声明了一个接受 int 参数的单个读写索引器。该索引器使得可以使用 int 值对 List 实例进行索引。例如：

```csharp
List<string> names = new List<string>();
names.Add("Liz");
names.Add("Martha");
names.Add("Beth");
for (int i = 0; i < names.Count; i++) {
    string s = names[i];
    names[i] = s.ToUpper();
}
```

索引器可以重载，这意味着只要参数的数量或类型不同，一个类可以声明多个索引器。

### 1.6.7.4 事件

*事件* 是一种成员，它使类或对象能够提供通知。事件的声明方式类似于字段，不同之处在于声明包含 *event* 关键字，且类型必须是委托类型。

> **JESSE LIBERTY** 事实上，*event* 只是一个关键字，它向 C# 发出信号以限制委托的使用方式，从而防止客户端直接调用事件或通过分配处理程序而不是添加处理程序来劫持事件。简而言之，关键字 *event* 使委托的行为符合您对事件行为的预期。

> **CHRIS SELLS**
> 如果没有 event 关键字，则允许执行以下操作：
>
> ```
> delegate void WorkCompleted();
>
> class Worker {
>   public WorkCompleted Completed;   // Delegate field, not event
>   ...
> }
>
> class Boss {
>   public void WorkCompleted() { ... }
> }
>
> class Program {
>   static void Main() {
>     Worker peter = new Worker();
>     Boss boss = new Boss();
>     
>     peter.Completed += boss.WorkCompleted;  // This is what you want to happen
>     peter.Completed = boss.WorkCompleted;   // This is what the compiler allows
>     ...
>   }
> }
> ```

不幸的是，使用 event 关键字后，Completed 只是一个委托类型的公共字段，任何想要覆盖它的人都可以这样做——编译器对此无所谓。通过添加 event 关键字，您可以将操作限制为 += 和 -=，如下所示：

```
class Worker {
    public event WorkCompleted Completed;
    ...
}
...
peter.Completed += boss.WorkCompleted; // Compiler still okay
peter.Completed = boss.WorkCompleted; // Compiler error
```

使用 event 关键字是唯一可以将字段设为公共的情况，因为编译器将其使用范围缩小到安全操作。此外，如果您想接管事件的 += 和 -= 实现，可以这样做。

在声明事件成员的类中，事件可以像委托类型的字段一样被访问（前提是事件不是抽象的且未声明访问器）。该字段存储对委托的引用，该委托表示已添加到事件的事件处理程序。如果没有事件处理程序，则该字段为 null。

List<T> 类声明了一个名为 Changed 的单个事件成员，它表示已向列表添加了新项。Changed 事件由 OnChanged 虚方法引发，该方法首先检查事件是否为 null（表示没有处理程序）。引发事件的概念精确等同于调用事件所代表的委托——因此没有用于引发事件的特殊语言结构。

客户端通过事件处理程序对事件做出反应。事件处理程序使用 += 运算符附加，使用 -= 运算符删除。以下示例将事件处理程序附加到 List<string> 的 Changed 事件。

```csharp
using System;
class Test
{
    static int changeCount;
    static void ListChanged(object sender, EventArgs e) {
        changeCount++;
    }

    static void Main() {
        List<string> names = new List<string>();
        names.Changed += new EventHandler(ListChanged);
        names.Add("Liz");
        names.Add("Martin");
        names.Add("Beth");
        Console.WriteLine(changeCount); // Outputs “3”
    }
}
```

对于需要控制事件底层存储的高级场景，事件声明可以显式提供 add 和 remove 访问器，它们与属性的 set 访问器有些相似。

> **CHRIS SELLS** 从 C# 2.0 开始，显式创建委托实例来包装方法已不再必要。因此，代码 `names.Changed += new EventHandler(ListChanged);` 可以更简洁地写为 `names.Changed += ListChanged;` 这种简写形式不仅需要更少的输入，而且也更易于阅读。

### 1.6.7.5 运算符

运算符是一种成员，它定义将特定表达式运算符应用于类实例的含义。可以定义三种运算符：一元运算符、二元运算符和转换运算符。所有运算符都必须声明为 public 和 static。

List<T> 类声明了两个运算符，operator == 和 operator !=，从而赋予将这些运算符应用于 List 实例的表达式以新的含义。具体来说，这些运算符定义两个 List<T> 实例的相等性为使用它们的 Equals 方法比较每个包含的对象。以下示例使用 == 运算符比较两个 List<int> 实例。

```csharp
using System;
class Test
{
    static void Main() {
        List<int> a = new List<int>();
        a.Add(1);
        a.Add(2);
        List<int> b = new List<int>();
        b.Add(1);
        b.Add(2);
        Console.WriteLine(a == b);     // Outputs "True"
        b.Add(3);
        Console.WriteLine(a == b);     // Outputs "False"
    }
}
```

第一个 Console.WriteLine 输出 True，因为两个列表包含相同数量的对象，且这些对象的值和顺序相同。如果 List<T> 未定义 operator ==，则第一个 Console.WriteLine 将输出 False，因为 a 和 b 引用不同的 List<int> 实例。

### 1.6.7.6 析构函数

析构函数是实现销毁类实例所需操作的成员。析构函数不能有参数，不能有可访问性修饰符，并且不能显式调用。实例的析构函数在垃圾回收期间自动调用。

垃圾回收器在决定何时收集对象和运行析构函数方面拥有广泛的裁量权。具体来说，析构函数调用的时间不是确定性的，析构函数可能在任何线程上执行。出于这些和其他原因，只有在没有其他可行方案时，类才应实现析构函数。

> **VLADIMIR RESHETNIKOV** 析构函数有时也称为“终结器”。此名称也出现在垃圾回收器 API 中——例如，GC.WaitForPendingFinalizers。

using 语句提供了一种更好的对象销毁方法。

## 1.7 结构体

与类类似，结构体是可以包含数据成员和函数成员的数据结构，但与类不同，结构体是值类型且不需要堆分配。结构体类型的变量直接存储结构体的数据，而类类型的变量存储对动态分配对象的引用。结构体类型不支持用户指定的继承，且所有结构体类型都隐式继承自 object 类型。





> > **ERIC LIPPERT** 结构体不*需要*堆分配这一事实并不*表示*它们*从不*进行堆分配。有关更多详细信息，请参阅§1.3的注释。

结构体特别适用于具有值语义的小型数据结构。复数、坐标系中的点或字典中的键值对都是结构体的良好示例。对小型数据结构使用结构体而不是类，可以显著影响应用程序执行的内存分配次数。例如，以下程序创建并初始化一个包含100个点的数组。如果Point实现为类，则会实例化101个独立对象——一个用于数组，另外100个分别用于每个元素。

```
class Point
{
    public int x, y;
    public Point(int x, int y)
    {
        this.x = x;
        this.y = y;
    }
}
```

另一种方法是将Point设为结构体。

```
struct Point
{
    public int x, y;
    public Point(int x, int y)
    {
        this.x = x;
        this.y = y;
    }
}
```

现在，只实例化了一个对象——即用于数组的那个对象——并且Point实例在数组中内联存储。

## 1. Introduction

![](img/1951d9c1189743fdeb88db2cbfdf4aef_69_0.png)

> **ERIC LIPPERT** 这里的核心观点是，某些特定的数据密集型应用程序（否则将受限于堆分配性能）从使用结构体中获益良多。核心观点绝对*不是*“始终使用结构体，因为它们能让你的程序运行得更快”。

这里的性能优势是一种权衡：在某些场景下，结构体的分配和释放所需时间更少，但由于每个结构体赋值都是值拷贝，因此拷贝所需时间可能比引用拷贝更长。

请始终记住，优化除*最慢*之外的任何东西都几乎没有意义。如果你的程序不受堆分配限制，那么出于性能考虑而思考是使用结构体还是类，并不是时间有效的利用方式。找到最慢的部分，然后对其进行优化。

结构体构造函数使用`new`运算符调用，但这并不意味着正在分配内存。与动态分配对象并返回其引用不同，结构体构造函数直接返回结构体值本身（通常位于栈上的临时位置），然后根据需要复制此值。

使用类时，两个变量可以引用同一个对象，因此对一个变量的操作可能会影响另一个变量所引用的对象。使用结构体时，每个变量都有自己的数据副本，对一个变量的操作不可能影响另一个变量。例如，以下代码片段的输出取决于`Point`是类还是结构体。

```
Point a = new Point(10, 10);
Point b = a;
a.x = 20;
Console.WriteLine(b.x);
```

如果`Point`是类，输出为20，因为a和b引用同一个对象。如果`Point`是结构体，输出为10，因为将a赋值给b会创建值的副本，而该副本不受后续对`a.x`赋值的影响。

前面的示例突出了结构体的两个局限性。首先，拷贝整个结构体通常比拷贝对象引用效率低，因此与引用类型相比，结构体的赋值和值参数传递可能更昂贵。其次，除了`ref`和`out`参数外，无法创建指向结构体的引用，这限制了它们在多种场景中的使用。

> **BILL WAGNER** 再读一遍最后两段。它们描述了结构体和类之间最重要的设计差异。如果你不希望在所有情况下都具有值语义，则必须使用类。类在某些情况下可以实现值语义（*字符串*就是一个很好的示例），但默认情况下它们遵循引用语义。这一差异对于你的设计来说，比大小或栈与堆分配更为重要。

### 1.8 Arrays

*数组*是一种数据结构，包含若干通过计算索引访问的变量。数组中包含的变量（也称为数组的*元素*）全部属于同一类型，该类型称为数组的*元素类型*。

数组类型是引用类型，声明数组变量仅为对数组实例的引用预留空间。实际的数组实例在运行时使用*new*运算符动态创建。new操作指定新数组实例的*长度*，该长度在实例的整个生命周期内固定不变。数组元素的索引范围从*0*到*Length* - 1。new运算符会自动将数组元素初始化为其默认值，例如，所有数值类型的默认值为零，所有引用类型的默认值为*null*。

> **ERIC LIPPERT** 某些语言从*1*开始为数组编索引，而其他一些语言从*0*开始，这种差异造成的困惑已经让多代初学者程序员感到困惑。数组“索引”从*0*开始的想法源于对C语言数组语法的微妙误解。
>
> 在C语言中，当你说*myArray[x]*时，其含义是“从数组开头开始，引用距离*x*个步长的东西”。因此，*myArray[1]*引用的是*第二个*元素，因为当你从第一个元素开始并*移动一步*时，得到的就是这个结果。
>
> 实际上，这些引用应该被称为数组*偏移量*而非*索引*。但由于多代程序员已经内化了数组是从*0*开始“索引”的概念，我们只能继续使用这种术语。

以下示例创建一个int元素数组，初始化该数组，并打印数组的内容。

```
using System;

class Test
{
    static void Main() {
        int[] a = new int[10];
        for (int i = 0; i < a.Length; i++) {
            a[i] = i * i;
        }
        for (int i = 0; i < a.Length; i++) {
            Console.WriteLine("a[{0}] = {1}", i, a[i]);
        }
    }
}
```

此示例创建并操作一个*一维数组*。C#还支持*多维数组*。数组类型的维数（也称为数组类型的*秩*）等于数组类型方括号之间逗号的数量加一。以下示例分配一维、二维和三维数组。

```
int[] a1 = new int[10];
int[,] a2 = new int[10, 5];
int[,,] a3 = new int[10, 5, 2];
```

a1数组包含10个元素，a2数组包含50（10 × 5）个元素，a3数组包含100（10 × 5 × 2）个元素。

> BILL WAGNER 一条FxCop规则建议不要使用多维数组；这主要是指导原则，反对将多维数组用作稀疏数组。如果你知道自己确实正在填充数组中的所有元素，那么使用多维数组是可以的。

数组的元素类型可以是任何类型，包括数组类型。元素类型为数组类型的数组有时被称为*锯齿数组*，因为元素数组的长度不必全部相同。以下示例分配一个int数组的数组：

```
int[][] a = new int[3][];
a[0] = new int[10];
a[1] = new int[5];
a[2] = new int[20];
```

第一行创建一个包含三个元素的数组，每个元素的类型为int[]，初始值均为null。随后的行使用不同长度的单独数组实例的引用来初始化这三个元素。

new运算符允许使用数组初始化器指定数组元素的初始值，数组初始化器是写在分隔符{和}之间的表达式列表。以下示例分配并初始化一个包含三个元素的int[]。

```
int[] a = new int[] { 1, 2, 3 };
```

请注意，数组的长度是根据{和}之间表达式的数量推断的。局部变量和字段声明可以进一步缩短，以至于不必重新声明数组类型。

```
int[] a = { 1, 2, 3 };
```

前面的两个示例都等效于以下内容：

```
int[] t = new int[3];
t[0] = 1;
t[1] = 2;
t[2] = 3;
int[] a = t;
```

> > **ERIC LIPPERT** 在迄今为止的多个地方，规范指出某个特定的局部初始化等同于“将某内容赋值给临时变量，对临时变量执行某些操作，声明局部变量，并将临时变量赋值给局部变量”。你可能会好奇，规范为何要指出这种看似多余的间接方式。为什么不直接说这种初始化等同于以下内容：
>
> int[] a = new int[3];
> a[0] = 1; a[1] = 2; a[2] = 3;
>
> 实际上，由于确定赋值分析，这种做法是必要的。我们希望确保所有局部变量在使用前都已被确定赋值。特别是，我们希望像object[] arr = (arr);这样的表达式是非法的，因为它看起来在arr被确定赋值之前就使用了arr。如果这等同于
>
> object[] arr = new object[1];
> arr[0] = arr;
>
> 那么这将是合法的。但通过说明该表达式等同于
>
> object[] temp = new object[1];
> temp[0] = arr;
> object[] arr = temp;
>
> 则清楚地表明arr在被赋值之前就被使用了。





## 1.9 接口

一个 *接口* 定义了可由类和结构体实现的协议。接口可以包含方法、属性、事件和索引器。接口不提供其定义的成员的实现——它仅指定必须由实现该接口的类或结构体提供的成员。

接口可以采用 *多重继承*。在以下示例中，接口 IComboBox 同时继承自 ITextBox 和 IListBox。

```
interface IControl
{
    void Paint();
}

interface ITextBox : IControl
{
    void SetText(string text);
}

interface IListBox : IControl
{
    void SetItems(string[] items);
}

interface IComboBox : ITextBox, IListBox { }
```

类和结构体可以实现多个接口。在以下示例中，类 EditBox 同时实现 IControl 和 IDataBound。

```
interface IDataBound
{
    void Bind(Binder b);
}

public class EditBox : IControl, IDataBound
{
    public void Paint() {...}
    public void Bind(Binder b) {...}
}
```

> **克日什托夫·茨瓦利纳** 也许我的这个观点会引起不小的争议，但我认为，我们的类型系统不支持多重继承是导致 .NET Framework 复杂性的最大因素。在设计类型系统时，我们明确决定不添加对多重继承的支持，以求提供简单性。回顾起来，这个决定产生了完全相反的效果。缺乏多重继承迫使我们引入了接口的概念，而接口又反过来导致了框架演进、更深层继承层次结构以及许多其他问题。

当类或结构体实现特定接口时，该类或结构体的实例可以隐式转换为该接口类型。例如：

```
EditBox editBox = new EditBox();
IControl control = editBox;
IDataBound dataBound = editBox;
```

在实例无法静态得知是否实现特定接口的情况下，可以使用动态类型转换。例如，以下语句使用动态类型转换来获取对象的 IControl 和 IDataBound 接口实现。由于对象的实际类型是 EditBox，因此转换成功。

```
object obj = new EditBox();
IControl control = (IControl)obj;
IDataBound dataBound = (IDataBound)obj;
```

在前面的 EditBox 类中，IControl 接口的 Paint 方法和 IDataBound 接口的 Bind 方法是使用公共成员实现的。C# 还支持显式接口成员实现，使用它，类或结构体可以避免将成员设为公共。显式接口成员实现使用完全限定的接口成员名称来编写。例如，EditBox 类可以使用显式接口成员实现来实现 IControl.Paint 和 IDataBound.Bind 方法，如下所示。

```
public class EditBox : IControl, IDataBound
{
    void IControl.Paint() { ... }
    void IDataBound.Bind(Binder b) { ... }
}
```

显式接口成员只能通过接口类型访问。例如，前面的 EditBox 类提供的 IControl.Paint 实现只能通过先将 EditBox 引用转换为 IControl 接口类型来调用。

```
EditBox editBox = new EditBox();
editBox.Paint();            // Error; no such method
IControl control = editBox;
control.Paint();            // Okay
```

> 弗拉基米尔·列舍特尼科夫 实际上，显式实现的接口成员也可以通过受限于接口类型的类型参数来访问。

## 1.10 枚举

枚举类型是一组带有命名常量的不同值类型。以下示例声明并使用名为 Color 的枚举类型，包含三个常量值：Red、Green 和 Blue。

```
using System;

enum Color
{
    Red,
    Green,
    Blue
}

class Test
{
    static void PrintColor(Color color) {
        switch (color) {
        case Color.Red:
            Console.WriteLine("Red");
            break;
        case Color.Green:
            Console.WriteLine("Green");
            break;
        case Color.Blue:
            Console.WriteLine("Blue");
            break;
        default:
            Console.WriteLine("Unknown color");
            break;
        }
    }

    static void Main() {
        Color c = Color.Red;
        PrintColor(c);
        PrintColor(Color.Blue);
    }
}
```

每个枚举类型都有一个相应的显式整数类型，称为枚举类型的基础类型。未显式声明基础类型的枚举类型，其基础类型为 int。枚举类型的存储格式和可能值范围由其基础类型决定。枚举类型可取的值集不受其枚举成员的限制。特别是，枚举的基础类型的任何值都可以强制转换为枚举类型，并且是该枚举类型的一个不同的有效值。

以下示例声明了一个名为 Alignment 的枚举类型，其基础类型为 sbyte

```
enum Alignment : sbyte
{
    Left = -1,
    Center = 0,
    Right = 1
}
```

> **弗拉基米尔·列舍特尼科夫** 尽管此语法类似于基础类型指定，但其含义不同。Alignment 的基础类型不是 byte，而是 System.Enum，并且不存在从 Alignment 到 byte 的隐式转换。

如前面的示例所示，枚举成员声明可以包含指定成员值的常量表达式。每个枚举成员的常量值必须在枚举的基础类型范围内。当枚举成员声明未显式指定值时，成员将被赋值为零（如果它是枚举类型中的第一个成员）或文本上前一个枚举成员的值加一。

枚举值可以使用类型转换转换为整数值，反之亦然。例如：

```
    int i = (int)Color.Blue;          // int i = 2;
    Color c = (Color)2;                // Color c = Color.Blue;
```

> **比尔·瓦格纳** 零是枚举类型变量的默认值这一事实意味着，你应始终确保零是任何枚举类型的有效成员。

任何枚举类型的默认值都是整数值零转换为枚举类型后的值。在变量自动初始化为默认值的情况下，这就是赋给枚举类型变量的值。为了方便获取枚举类型的默认值，字面量 0 会隐式转换为任何枚举类型。因此，以下是允许的。

```
    Color c = 0;
```

> **布拉德·艾布拉姆斯** 我在高中的第一堂编程课是用 Turbo Pascal（谢谢，Anders！）。在我第一次交回的作业中，老师在我的源代码中圈出了数字 65，并潦草地写了一句话：“不要使用魔法常数！”老师正在向我灌输使用常量 RetirementAge 以提高可读性和可维护性的美德。枚举使这个决定变得超级简单。与某些编程语言不同，在 C# 中使用枚举不会产生任何运行时性能开销。尽管我在 API 评审中听过许多借口，但使用魔法常数而不是枚举根本没有充分理由！

## 1.11 委托

一个 *委托类型* 表示对具有特定参数列表和返回类型的方法的引用。委托使得可以将方法视为可赋值给变量并作为参数传递的实体。委托类似于某些其他语言中函数指针的概念，但与函数指针不同，委托是面向对象且类型安全的。

以下示例声明并使用名为 `Function` 的委托类型。

```
using System;

delegate double Function(double x);

class Multiplier
{
    double factor;

    public Multiplier(double factor) {
        this.factor = factor;
    }

    public double Multiply(double x) {
        return x * factor;
    }
}

class Test
{
    static double Square(double x) {
        return x * x;
    }

    static double[] Apply(double[] a, Function f) {
        double[] result = new double[a.Length];
        for (int i = 0; i < a.Length; i++) result[i] = f(a[i]);
        return result;
    }

    static void Main() {
        double[] a = {0.0, 0.5, 1.0};

        double[] squares = Apply(a, Square);
        double[] sines = Apply(a, Math.Sin);
        Multiplier m = new Multiplier(2.0);
        double[] doubles = Apply(a, m.Multiply);
    }
}
```

`Function` 委托类型的实例可以引用任何接受 `double` 参数并返回 `double` 值的方法。`Apply` 方法将给定的 `Function` 应用于 `double[]` 的元素，并返回包含结果的 `double[]`。在 `Main` 方法中，`Apply` 被用于将三个不同的函数应用于 `double[]`。





委托可以引用静态方法（如前示例中的 Square 或 Math.Sin）或实例方法（如前示例中的 m.Multiply）。引用实例方法的委托还引用特定对象，当通过委托调用实例方法时，该对象在调用中成为 this。

委托还可以使用匿名函数创建，匿名函数是即时创建的“内联方法”。匿名函数可以访问周围方法的局部变量。因此，上面的乘数示例可以更轻松地编写，而无需使用 Multiplier 类：

```
double[] doubles = Apply(a, (double x) => x * 2.0);
```

委托一个有趣且有用的属性是，它不知道也不关心它引用的方法所属的类；重要的是，引用的方法具有与委托相同的参数和返回类型。

> **比尔·瓦格纳** 委托的这一属性使它们成为在组件之间提供最低可能耦合的接口的绝佳工具。

## 1.12 特性

C# 程序中的类型、成员和其他实体支持修饰符，用于控制其行为的某些方面。例如，方法的可访问性使用 public、protected、internal 和 private 修饰符进行控制。C# 将此功能推广，使得用户定义的声明性信息类型可以附加到程序实体并在运行时检索。程序通过定义和使用特性来指定此附加声明性信息。

以下示例声明了一个 HelpAttribute 特性，可以将其放置在程序实体上以提供指向其关联文档的链接。

```
using System;

public class HelpAttribute : Attribute
{
    string url;
    string topic;

    public HelpAttribute(string url) {
        this.url = url;
    }

    public string Url {
        get { return url; }
    }
}
```

```
public string Topic { 
    get { return topic; } 
    set { topic = value; } 
}
```

所有特性类都派生自 .NET Framework 提供的 **System.Attribute** 基类。可以通过在相关声明前的方括号内给出特性名称及其任何参数来应用特性。如果特性名称以 `Attribute` 结尾，则在引用特性时可以省略名称的该部分。例如，**HelpAttribute** 特性可以如下使用。

```
[Help("http://msdn.microsoft.com/.... /MyClass.htm")]
public class Widget
{
    [Help("http://msdn.microsoft.com/.../MyClass.htm", Topic = "Display")]
    public void Display(string text) { }
}
```

此示例将 **HelpAttribute** 附加到 **Widget** 类，并将另一个 **HelpAttribute** 附加到类中的 **Display** 方法。特性类的公共构造函数控制将特性附加到程序实体时必须提供的信息。可以通过引用特性类的公共读写属性（如前面引用的 **Topic** 属性）来提供其他信息。

以下示例展示了如何使用反射在运行时检索给定程序实体的特性信息。

```
using System;
using System.Reflection;

class Test
{
    static void ShowHelp(MemberInfo member) {
        HelpAttribute a = Attribute.GetCustomAttribute(member,
            typeof(HelpAttribute)) as HelpAttribute;
        if (a == null) {
            Console.WriteLine("No help for {0}", member);
        }
        else {
            Console.WriteLine("Help for {0}:", member);
            Console.WriteLine("  Url={0}, Topic={1}",
                a.Url, a.Topic);
        }
    }

    static void Main() {
        ShowHelp(typeof(Widget));
        ShowHelp(typeof(Widget).GetMethod("Display"));
    }
}
```

当通过反射请求特定特性时，将使用程序源中提供的信息调用特性类的构造函数，并返回生成的特性实例。如果通过属性提供了其他信息，则在返回特性实例之前，将这些属性设置为给定值。

> **比尔·瓦格纳** 当未来某个版本的 C# 编译器使开发人员能够读取特性并使用它们在编译器创建 IL 之前修改代码模型时，特性的全部潜力将得到实现。自 C# 第一个版本发布以来，我一直希望能够使用特性来更改代码的行为。

本页故意留空

# 2. 词法结构

## 2.1 程序

C# 程序由一个或多个源文件组成，正式称为 *编译单元*（§9.1）。源文件是 Unicode 字符的有序序列。源文件通常与文件系统中的文件一一对应，但不要求此对应关系。为了最大可移植性，建议文件系统中的文件使用 UTF-8 编码。

从概念上讲，程序编译分为三个步骤：

- 1. 转换，它将文件从特定的字符集和编码方案转换为 Unicode 字符序列。
- 2. 词法分析，它将 Unicode 输入字符流转换为标记流。
- 3. 语法分析，它将标记流转换为可执行代码。

### 2.2 语法

本规范使用两种语法来介绍 C# 编程语言的语法。*词法语法*（§2.2.2）定义了 Unicode 字符如何组合以形成行终止符、空白、注释、标记和预处理指令。*句法语法*（§2.2.3）定义了词法语法产生的标记如何组合以形成 C# 程序。

### 2.2.1 语法表示法

词法和句法语法使用 *语法产生式* 来表示。每个语法产生式定义一个非终结符号及其可能扩展为非终结符号或终结符号序列的方式。在语法产生式中，*非终结符号*以斜体显示，*终结符号*以等宽字体显示。

语法产生式的第一行是正在定义的非终结符号的名称，后跟冒号。每个后续缩进行包含非终结符号的可能扩展，表示为非终结符号或终结符号的序列。例如，产生式

```
while-statement: while ( boolean-expression ) embedded-statement
```

定义 *while 语句* 由标记 **while**、后跟标记 “(“、后跟 *布尔表达式*、后跟标记 “)”、后跟 *嵌入语句* 组成。

当非终结符号有多个可能的扩展时，替代项列在单独的行上。例如，产生式

```
statement-list: statement statement-list statement
```

定义 *语句列表* 要么由一个 *语句* 组成，要么由一个 *语句列表* 后跟一个 *语句* 组成。换句话说，该定义是递归的，并指定语句列表由一个或多个语句组成。

带下标的后缀 “ _opt ” 用于指示可选符号。产生式

```
block: { statement-list_opt }
```

是以下内容的简写：

```
block: { } { statement-list }
```

并定义 *块* 由括在 “{“ 和 “}” 标记中的可选 *语句列表* 组成。

替代项通常列在单独的行上，但在有许多替代项的情况下，“one of”短语可能位于单行上给出的扩展列表之前。这只是将每个替代项列在单独行上的简写。例如，产生式

```
real-type-suffix: one of F f D d M m
```

是以下内容的简写：

```
real-type-suffix:

    F
    f
    D
    d
    M
    m
```

### 2.2.2 词法语法

C# 的词法语法在 §2.3、§2.4 和 §2.5 中介绍。词法语法的终结符号是 Unicode 字符集的字符，词法语法指定字符如何组合以形成标记（§2.4）、空白（§2.3.3）、注释（§2.3.2）和预处理指令（§2.5）。

C# 程序中的每个源文件都必须符合词法语法的 *输入* 产生式（§2.3）。

### 2.2.3 句法语法

C# 的句法语法在本章之后的章节和附录中介绍。句法语法的终结符号是词法语法定义的标记，句法语法指定标记如何组合以形成 C# 程序。

C# 程序中的每个源文件都必须符合句法语法的 *编译单元* 产生式（§9.1）。

### 2.3 词法分析

*输入* 产生式定义了 C# 源文件的词法结构。C# 程序中的每个源文件都必须符合此词法语法产生式。

```
input:

*input-section*<sup>opt</sup>

input-section:

*input-section-part*
*input-section* *input-section-part*

input-section-part:

*input-elements*<sup>opt</sup> *new-line*
*pp-directive*
```





# 2. 词法结构

```
input-elements:
input-element
input-elements input-element

input-element:
whitespace
comment
tokens
```

C# 源文件的词法结构由五种基本元素组成：行终止符（§2.3.1）、空白符（§2.3.3）、注释（§2.3.2）、标记（§2.4）和预处理指令（§2.5）。在这些基本元素中，只有标记在 C# 程序的语法语法中（§2.2.3）具有意义。

C# 源文件的词法处理过程是将文件归约为一系列标记，这些标记随后成为语法分析的输入。行终止符、空白符和注释可以用于分隔标记，预处理指令可以导致源文件的某些部分被跳过，但除此之外，这些词法元素对 C# 程序的语法结构没有任何影响。

当多个词法语法产生式与源文件中的字符序列匹配时，词法处理始终会形成尽可能长的词法元素。例如，字符序列 // 会被处理为单行注释的开始，因为该词法元素比单个 / 标记更长。

### 2.3.1 行终止符

行终止符将 C# 源文件的字符划分为行。

new-line:
- 回车字符 (U+000D)
- 换行字符 (U+000A)
- 回车字符 (U+000D) 后跟换行字符 (U+000A)
- 下一行字符 (U+0085)
- 行分隔符字符 (U+2028)
- 段分隔符字符 (U+2029)

为与添加文件结束标记的源代码编辑工具兼容，并使源文件可以视为一系列正确终止的行，以下转换按顺序应用于 C# 程序中的每个源文件：

- 如果源文件的最后一个字符是 Control-Z 字符 (U+001A)，则删除该字符。
- 如果源文件非空，且源文件的最后一个字符不是回车 (U+000D)、换行 (U+000A)、行分隔符 (U+2028) 或段分隔符 (U+2029)，则在源文件末尾添加一个回车字符 (U+000D)。

### 2.3.2 注释

支持两种形式的注释：单行注释和分隔注释。

单行注释以字符 // 开始，并延伸到源行的末尾。

分隔注释以字符 /* 开始，以字符 */ 结束。分隔注释可以跨多行。

```
comment:
  single-line-comment
  delimited-comment

single-line-comment:
  // input-characters_opt

input-characters:
  input-character
  input-character input-character

input-character:
  Any Unicode character except a new-line-character

new-line-character:
  Carriage return character (U+000D)
  Line feed character (U+000A)
  Next line character (U+0085)
  Line separator character (U+2028)
  Paragraph separator character (U+2029)

delimited-comment:
  /* delimited-comment-text_opt asterisks /

delimited-comment-text:
  delimited-comment-section
  delimited-comment-text delimited-comment-section

delimited-comment-section:
  /
  asterisks_opt not-slash-or-asterisk
```

asterisks:
- *
- *asterisks*

not-slash-or-asterisk:
- 除 `/` 或 `*` 之外的任何 Unicode 字符

注释不嵌套。字符序列 `/*` 和 `*/` 在 `//` 注释中没有特殊含义，字符序列 `//` 和 `/*` 在分隔注释中也没有特殊含义。

注释不会在字符和字符串常量内处理。

示例

```
```java
/* Hello, world program
   This program writes "hello, world" to the console
*/
class Hello
{
   static void Main() {
      System.Console.WriteLine("hello, world");
   }
}
```
```

包含一个分隔注释。

示例

```
```java
// Hello, world program
// This program writes "hello, world" to the console
//
class Hello // any name will do for this class
{
   static void Main() { // this method must be named "Main"
      System.Console.WriteLine("hello, world");
   }
}
```
```

展示了几个单行注释。

### 2.3.3 空白符

空白符定义为具有 Unicode 类 Zs 的任何字符（包括空格字符），以及水平制表符、垂直制表符和换页符。

whitespace:
- 具有 Unicode 类 Zs 的任何字符
- 水平制表符 (U+0009)
- 垂直制表符 (U+000B)
- 换页符 (U+000C)

### 2.4 标记

有几种标记：标识符、关键字、常量、运算符和标点符。空白符和注释不是标记，尽管它们充当标记的分隔符。

```
token:
identifier
keyword
integer-literal
real-literal
character-literal
string-literal
operator-or-punctuator
```

### 2.4.1 Unicode 字符转义序列

Unicode 字符转义序列表示一个 Unicode 字符。Unicode 字符转义序列在标识符（§2.4.2）、字符常量（§2.4.4.4）和普通字符串常量（§2.4.4.5）中处理。Unicode 转义在任何其他位置都不处理（例如，用于形成运算符、标点符或关键字）。

```
unicode-escape-sequence:
\u hex-digit hex-digit hex-digit hex-digit
\U hex-digit hex-digit hex-digit hex-digit hex-digit hex-digit hex-digit hex-digit
```

> ERIC LIPPERT 此做法与 Java 不同，在 Java 中，Unicode 转义序列可以出现在几乎任何位置。

Unicode 转义序列表示由 `\u` 或 `\U` 字符后跟的十六进制数形成的单个 Unicode 字符。由于 C# 在字符和字符串值中使用 Unicode 代码点的 16 位编码，因此范围 U+10000 到 U+10FFFF 的 Unicode 字符不允许出现在字符常量中，而是在字符串常量中使用 Unicode 代理对表示。代码点高于 0x10FFFF 的 Unicode 字符不受支持。

不会执行多次转换。例如，字符串常量 "\u005Cu005C" 等价于 "\u005C" 而不是 "\"。Unicode 值 \u005C 是字符 "\"。

示例

```
class Class1
{
    static void Test(bool \u0066) {
        char c = '\u0066';
        if (\u0066)
            System.Console.WriteLine(c.ToString());
    }
}
```

展示了 \u0066 的几种用法，它是字母 "f" 的转义序列。该程序等价于

```
class Class1
{
    static void Test(bool f) {
        char c = 'f';
        if (f)
            System.Console.WriteLine(c.ToString());
    }
}
```

### 2.4.2 标识符

本节中给出的标识符规则与 Unicode 标准附录 31 推荐的规则完全一致，只是下划线允许作为首字符（如 C 编程语言中的传统做法）。标识符中允许使用 Unicode 转义序列，且 "@" 字符允许作为前缀，以便关键字可以用作标识符。

```
identifier:
    available-identifier
    @ identifier-or-keyword

available-identifier:
    An identifier-or-keyword that is not a keyword

identifier-or-keyword:
    identifier-start-character identifier-part-characters_opt
```

identifier-start-character:
- letter-character
- _(下划线字符 U+005F)_

identifier-part-characters:
- identifier-part-character
- identifier-part-characters identifier-part-character

identifier-part-character:
- letter-character
- decimal-digit-character
- connecting-character
- combining-character
- formatting-character

letter-character:
- 类 Lu、Ll、Lt、Lm、Lo 或 Nl 的 Unicode 字符
- 表示类 Lu、Ll、Lm、Lo 或 Nl 字符的 *Unicode 转义序列*

combining-character:
- 类 Mn 或 Mc 的 Unicode 字符
- 表示类 Mn 或 Mc 字符的 *Unicode 转义序列*

decimal-digit-character:
- 类 Nd 的 Unicode 字符
- 表示类 Nd 字符的 *Unicode 转义序列*

connecting-character:
- 类 Pc 的 Unicode 字符
- 表示类 Pc 字符的 *Unicode 转义序列*

formatting-character:
- 类 Cf 的 Unicode 字符
- 表示类 Cf 字符的 *Unicode 转义序列*

有关上述提到的 Unicode 字符类的信息，请参见 *Unicode 标准，第 3.0 版，第 4.5 节*。

有效标识符的示例包括 "`identifier1`"、"`_identifier2`" 和 "`@i$f`"。

符合规范的程序中的标识符必须采用 Unicode 标准附录 15 定义的 Unicode 规范化形式 C 规范格式。遇到不在规范化形式 C 中的标识符时的行为由实现定义；但是，不需要诊断。





前缀 "@" 允许将关键字用作标识符，这在与其他编程语言交互时很有用。字符 @ 实际上并不是标识符的一部分，因此在其他语言中，该标识符可能被视为不带前缀的普通标识符。带有 @ 前缀的标识符称为 **_逐字标识符_**。允许对非关键字标识符使用 @ 前缀，但作为一种风格，强烈不建议这样做。

```
class @class
{
    public static void @static(bool @bool) {
        if (@bool)
            System.Console.WriteLine("true");
        else
            System.Console.WriteLine("false");
    }
}
class Class1
{
    static void M() {
        cl\u0061ss.st\u0061tic(true);
    }
}
```

定义了一个名为 "class" 的类，其中包含一个名为 "static" 的静态方法，该方法接受一个名为 "bool" 的参数。请注意，由于关键字中不允许使用 Unicode 转义，因此标记 "\u0061ss" 是一个标识符，并且与 "@class" 是同一个标识符。

如果应用以下转换后两个标识符相同，则认为它们是相同的，转换按顺序应用：

- 如果使用了前缀 "@"，则将其删除。
- 每个 Unicode 转义序列转换为其对应的 Unicode 字符。
- 删除任何格式字符。

包含两个连续下划线字符（U+005F）的标识符保留供实现使用。例如，实现可能提供以两个下划线开头的扩展关键字。

### 2.4.3 关键字

_关键字_ 是一种类似标识符的字符序列，它是保留的，除非由 @ 字符前缀，否则不能用作标识符。

| abstract | as | base | bool | break |
|---|---|---|---|---|
| byte | case | catch | char | checked |
| class | const | continue | decimal | default |
| delegate | do | double | else | enum |
| event | explicit | extern | false | finally |
| fixed | float | for | foreach | goto |
| if | implicit | in | int | interface |
| internal | is | lock | long | namespace |
| new | null | object | operator | out |
| override | params | private | protected | public |
| readonly | ref | return | sbyte | sealed |
| short | sizeof | stackalloc | static | string |
| struct | switch | this | throw | true |
| try | typeof | uint | ulong | unchecked |
| unsafe | ushort | using | virtual | void |
| volatile | while | | | |

在语法的某些位置，特定标识符具有特殊含义，但不是关键字。此类标识符有时称为“上下文关键字”。例如，在属性声明中，“get”和“set”标识符具有特殊含义（§10.7.2）。在这些位置，除了 `get` 或 `set` 之外的标识符永远不被允许，因此这种用法不会与将这些词用作标识符的用法冲突。在其他情况下，例如在隐式类型局部变量声明（§8.5.1）中的标识符“var”，上下文关键字可能与声明的名称冲突。在这种情况下，声明的名称优先于将标识符用作上下文关键字的用法。

> **ERIC LIPPERT** 自最初发布以来，C# 未添加任何新的保留关键字。所有需要新关键字的新语言功能（yield、select 等）都使用“上下文关键字”，这些关键字不是保留的，并且仅在上下文中具有特殊含义。此决定有助于保持与现有程序的向后兼容性。

> **VLADIMIR RESHETNIKOV** 如果您需要这些上下文关键字的完整列表（包括支持的属性目标），如下所示：
>
> add alias ascending assembly by descending dynamic equals field from get global group into join let method module on orderby param partial property remove select set type typeof value var where yield

# 2. 词法结构

### 2.4.4 字面量

字面量是值的源代码表示。

```
literal:
boolean-literal
integer-literal
real-literal
character-literal
string-literal
null-literal
```

#### 2.4.4.1 布尔字面量

有两个布尔字面量值：true 和 false。

```
boolean-literal:
true
false
```

布尔字面量的类型是 bool。

#### 2.4.4.2 整数字面量

整数字面量用于编写 int、uint、long 和 ulong 类型的值。整数字面量有两种可能形式：十进制和十六进制。

```
integer-literal:
decimal-integer-literal
hexadecimal-integer-literal
```

```
decimal-integer-literal:
decimal-digits integer-type-suffix opt
```

```
decimal-digits:
decimal-digit
decimal-digits decimal-digit
```

```
decimal-digit: one of
0 1 2 3 4 5 6 7 8 9
```

```
integer-type-suffix: one of
U u L l UL ul uL LU Lu lU lu
```

```
hexadecimal-integer-literal:
    0x hex-digits integer-type-suffix_opt
    0X hex-digits integer-type-suffix_opt
hex-digits:
    hex-digit
    hex-digits hex-digit
hex-digit: one of
    0 1 2 3 4 5 6 7 8 9 A B C D E F a b c d e f
```

> **ERIC LIPPERT** C# 不支持八进制字面量，原因有二。首先，如今几乎没人使用八进制字面量。其次，如果 C# 在标准“前导零表示八进制”格式中支持八进制，那么这将成为潜在的错误来源。请考虑以下代码：
> `FlightNumber = 0541;`
> 显然，此表达式意在作为十进制字面量，而非八进制字面量。

整数字面量的类型按以下方式确定：

- 如果字面量没有后缀，则其类型为值可表示的首个类型：`int`、`uint`、`long`、`ulong`。
- 如果字面量由 `u` 或 `U` 后缀，则其类型为值可表示的首个类型：`uint`、`ulong`。
- 如果字面量由 `L` 或 `l` 后缀，则其类型为值可表示的首个类型：`long`、`ulong`。
- 如果字面量由 `UL`、`ul`、`uL`、`LU`、`lU` 或 `lu` 后缀，则其类型为 `ulong`。

如果整数字面量表示的值超出 `ulong` 类型的范围，则会发生编译时错误。

作为一种风格，建议在编写 `long` 类型的字面量时使用 "L" 而非 "l"，因为字母 "l" 与数字 "1" 容易混淆。

为了允许以十进制整数字面量形式编写最小的 int 和 long 值，存在以下两条规则：

- 当值为 `2147483648`（2³¹）且没有 *整数类型后缀* 的 *十进制整数字面量* 紧跟在一元减运算符标记（§7.2.2）之后时，结果是一个类型为 int、值为 -2147483648（-2³¹）的常量。在所有其他情况下，此类十进制整数字面量的类型为 uint。

- 当值为 9223372036854775808（2⁶³）且没有整数类型后缀或整数类型后缀为 L 或 l 的十进制整数字面量紧跟在一元减运算符标记（§7.7.2）之后时，结果是一个类型为 long、值为 -9223372036854775808（-2⁶³）的常量。在所有其他情况下，此类十进制整数字面量的类型为 ulong。

> **JOSEPH ALBAHARI** 归功于隐式常量表达式转换（§6.1.8），整数字面量可以直接赋值给 uint、long 和 ulong 类型（以及 short、ushort、byte 和 sbyte）：
>
> ```
> uint x = 3; long y = 3; ulong z = 3;
> ```
>
> 因此，U 和 L 后缀很少需要。它们仍然有用的一个示例是，对原本会引发 32 位算术的字面量强制执行 64 位计算：
>
> ```
> long error = 1000000 * 1000000 ; // Compile-time error (32-bit overflow)
> long trillion = 1000000L * 1000000L; // Okay - no overflow
> ```

#### 2.4.4.3 实数字面量

实数字面量用于编写 float、double 和 decimal 类型的值。

```
real-literal:
    decimal-digits . decimal-digits exponent-part_opt real-type-suffix_opt
    . decimal-digits exponent-part_opt real-type-suffix_opt
    decimal-digits exponent-part real-type-suffix_opt
    decimal-digits exponent-part real-type-suffix_opt
```

```
exponent-part:
    e sign_opt decimal-digits
    E sign_opt decimal-digits
```

```
sign: one of
    + -
```

```
real-type-suffix: one of
    F f D d M m
```





如果未指定 *实数类型后缀*，则实数字面量的类型为 `double`。否则，实数类型后缀决定实数字面量的类型，如下：

- 以 `F` 或 `f` 后缀结尾的实数字面量为 `float` 类型。例如，字面量 `1f`、`1.5f`、`1e10f` 和 `123.456f` 均为 `float` 类型。

- 以 `D` 或 `d` 后缀结尾的实数字面量为 `double` 类型。例如，字面量 `1d`、`1.5d`、`1e10d` 和 `123.456d` 均为 `double` 类型。

- 以 `M` 或 `m` 后缀结尾的实数字面量为 `decimal` 类型。例如，字面量 `1m`、`1.5m`、`1e10m` 和 `123.456m` 均为 `decimal` 类型。该字面量通过取精确值并在必要时使用银行家舍入法（§4.1.7）舍入到最接近的可表示值来转换为 `decimal` 值。除非值被舍入或值为零（在此情况下，符号和标度均为 0），否则字面量中明显的标度将被保留。因此，字面量 `2.900m` 将被解析为符号为 0、系数为 2900、标度为 3 的 decimal。

如果指定的字面量无法在指示的类型中表示，则会发生编译时错误。

类型为 `float` 或 `double` 的实数字面量的值由使用 IEEE“舍入到最近”模式来确定。

请注意，在实数字面量中，小数点后始终需要小数位。例如，`1.3F` 是实数字面量，但 `1.F` 不是。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_96_0.png)

> **约瑟夫·阿尔巴哈里** 在所有数值后缀中，`m` 和 `f` 无疑是最有用的。如果没有这些后缀，除非进行强制转换，否则无法指定分数形式的 `float` 或 `decimal` 字面量。例如，以下代码无法编译，因为字面量 `1.5` 将被解析为 `double` 类型：

```c#
float x = 1.5;  // Error: no implicit conversion from double to float
decimal y = 1.5; // Error: no implicit conversion from double to decimal
```

有趣的是，以下代码 *可以* 编译，因为 C# 定义了从 `int` 到 `decimal` 的隐式转换：

```c#
decimal z = 123; // Okay: parsed as int, and then implicitly converted
// to decimal
```

从技术角度看，`d` 后缀是多余的，因为小数点的存在起到了同样的作用：

```c#
Console.WriteLine ((123.0).GetType() == typeof (double)); // True
```

# 2. 词法结构

### 2.4.4.4 字符字面量

字符字面量表示单个字符，通常由引号中的字符组成，如 'a'。

```
character-literal:
    ' character '
```

```
character:
    single-character
    simple-escape-sequence
    hexadecimal-escape-sequence
    unicode-escape-sequence
```

```
single-character:
    Any character except ' (U+0027), \ (U+005C), and new-line-character
```

```
simple-escape-sequence: one of
    \' \" \\ \0 \a \b \f \n \r \t \v
```

```
hexadecimal-escape-sequence:
    \x hex-digit hex-digit_opt hex-digit_opt hex-digit_opt
```

在字符字面量中，反斜杠字符 (\) 后面的字符必须是以下字符之一：', ", \, 0, a, b, f, n, r, t, u, x, v。否则，会发生编译时错误。

十六进制转义序列表示单个 Unicode 字符，其值由 "x" 后面的十六进制数字组成。

如果字符字面量表示的值大于 U+FFFF，则会发生编译时错误。

字符字面量中的 Unicode 字符转义序列（§2.4.1）必须在 U+0000 到 U+FFFF 范围内。

简单转义序列表示 Unicode 字符编码，如下表所示。

| 转义序列 | 字符名称 | Unicode 编码 |
| :--- | :--- | :--- |
| `\'` | 单引号 | `0x0027` |
| `"` | 双引号 | `0x0022` |
| `\` | 反斜杠 | `0x005C` |
| `\0` | 空字符 | `0x0000` |
| `\a` | 警报 | `0x0007` |
| `\b` | 退格 | `0x0008` |
| `\f` | 换页 | `0x000C` |
| `\n` | 新行 | `0x000A` |
| `\r` | 回车 | `0x000D` |
| `\t` | 水平制表符 | `0x0009` |
| `\v` | 垂直制表符 | `0x000B` |

字符字面量的类型为 char。

### 2.4.4.5 字符串字面量

C# 支持两种形式的字符串字面量：普通字符串字面量和逐字字符串字面量。

普通字符串字面量由零个或多个字符组成，并用双引号括起来，如 "hello"，可以包含简单转义序列（例如用于制表符的 \t）以及十六进制和 Unicode 转义序列。

逐字字符串字面量由 @ 字符、一个双引号字符、零个或多个字符以及一个闭合双引号字符组成。一个简单的示例是 @"hello"。在逐字字符串字面量中，分隔符之间的字符按原义解释，唯一例外是引号转义序列。特别是，简单转义序列以及十六进制和 Unicode 转义序列不会在逐字字符串字面量中处理。逐字字符串字面量可以跨多行。

> **乔恩·斯基特** 让我担心的逐字字符串字面量的一个方面是，换行符将采用其在文件中出现的形式。这当然是自然的选择，但这意味着在文件之间切换 “\r\n” 和 “\n” 换行符并非纯粹是装饰性的更改：它也会影响行为。

```
string-literal:
    regular-string-literal
    verbatim-string-literal
```

```
regular-string-literal:
    " regular-string-literal-characters_opt "
```

```
regular-string-literal-characters:
    regular-string-literal-character
    regular-string-literal-characters regular-string-literal-character
```

```
regular-string-literal-character:
    single-regular-string-literal-character
    simple-escape-sequence
    hexadecimal-escape-sequence
    unicode-escape-sequence
```

```
single-regular-string-literal-character:
    Any character except " (U+0022), \ (U+005C), and new-line-character
```

```
verbatim-string-literal:
    @" verbatim-string-literal-characters_opt "
```

```
verbatim-string-literal-characters:
    verbatim-string-literal-character
    verbatim-string-literal-characters verbatim-string-literal-character
```

```
verbatim-string-literal-character:
    single-verbatim-string-literal-character
    quote-escape-sequence
```

```
single-verbatim-string-literal-character:
    Any character except "
```

```
quote-escape-sequence:
    ""
```

在 regular-string-literal-character 中，反斜杠字符 (\\) 后面的字符必须是以下字符之一：', ", \\, 0, a, b, f, n, r, t, u, v, U, x, v。否则，会发生编译时错误。

### 示例

```
string a = "hello, world"; // hello, world
string b = @"hello, world"; // hello, world
string c = "hello \t world"; // hello \t world
string d = @"hello \t world"; // hello \t world
string e = "Joe said \"Hello\" to me"; // Joe said "Hello" to me
string f = @"Joe said ""Hello"" to me"; // Joe said "Hello" to me
string g = "\\\\server\\share\\file.txt"; // \\server\share\file.txt
string h = @"\\server\share\file.txt"; // \\server\share\file.txt
string i = "one\n\r\two\n\three";
string j = @"
one
two
three";
```

展示了各种字符串字面量。最后一个字符串字面量 j 是一个跨多行的逐字字符串字面量。引号之间的字符（包括空白字符，如换行符）均按原义保留。

> **布拉德·艾布拉姆斯** 在 C# 语言设计的早期，我们尝试过使用反引号 (`) 字符。我个人非常喜欢这个选择：反引号属于引号家族，是一个被严重低估的字符。事实上，它被低估到某些国际键盘甚至没有为其提供按键。我们很幸运拥有如此出色的早期 C# 国际追随者，这使我们能够在语言设计的早期修复这个潜在错误。

由于十六进制转义序列可以包含可变数量的十六进制数字，因此字符串字面量 "\x123" 包含一个十六进制值为 123 的单个字符。要创建包含十六进制值为 12 的字符后跟字符 3 的字符串，可以改为写 "\x00123" 或 "\x12" + "3"。

> **乔恩·斯基特** 十六进制转义序列不仅罕见，而且危险。虽然像 "\x9Tabbed" 这样的字符串相当清晰，但 "\x9Bad1y tabbed" 实际上以 Unicode 字符 U+9BAD 开头这一点并不那么明显。

字符串字面量的类型为 string。

每个字符串字面量不一定会生成新的字符串实例。当两个或多个根据字符串相等运算符（§7.10.7）等效的字符串字面量出现时


在同一程序中，这些字符串字面量引用同一个字符串实例。例如，以下代码产生的输出为

```
class Test
{
    static void Main() {
        object a = "hello";
        object b = "hello";
        System.Console.WriteLine(a == b);
    }
}
```

是 True，因为这两个字面量引用同一个字符串实例。

> 约瑟夫·阿尔巴哈里 此优化称为字符串驻留。字符串驻留的好处之一是减小已编译程序集的大小，因为重复的字符串字面量被提取出来。

在前面的示例中，a 和 b 被声明为 object 类型，这强制后续比较使用 object 的引用类型相等语义。如果 a 和 b 被声明为 string 类型，则比较将绑定到 string 的 == 运算符，当字符串内容相同时该运算符求结果为 true——即使它们引用不同的底层对象。

## 2.4.4.6 null 字面量

null-literal:
null

null 字面量可以隐式转换为引用类型或可空类型。

> 埃里克·利珀特 null 字面量表达式本身没有类型。

## 2.4.5 运算符和标点符号

有几种运算符和标点符号。运算符用于表达式中，以描述涉及一个或多个操作数的操作。例如，表达式 a + b 使用 + 运算符将两个操作数 a 和 b 相加。标点符号用于分组和分隔。

- 运算符或标点符号：以下之一
- { } [ ] ( ) . , : ;
- + - * / % & | ^ ! ~
- = < > ? ?? :: ++ -- && ||
- -> == != <= >= += -= *= /= %=
- &= |= ^= <<= >>= =>

- *右移*：
- > >

- *右移赋值*：
- > > =

在 *右移* 和 *右移赋值* 产生式中的竖线用于指示，与句法语法中的其他产生式不同，标记之间不允许存在任何字符（甚至不允许空白字符）。这些产生式受到特殊处理，以便能够正确处理 *类型参数列表*（§10.1.3）。

## 2.5 预处理指令

> **比尔·瓦格纳** 本节展示了 C 语言的传统如何深刻影响现代开发。我极少（如果有的话）使用任何预处理指令——但我只能想象，如果 C# 没有包含一组强大的预处理指令，会引发多大的批评风暴。

预处理指令提供了有条件地跳过源文件部分、报告错误和警告条件以及划分源代码不同区域的功能。“预处理指令”这一术语仅用于与 C 和 C++ 编程语言保持一致。在 C# 中，没有单独的预处理步骤；预处理指令作为词法分析阶段的一部分进行处理。

- *预处理指令*：
- *预处理声明*
- *预处理条件*
- *预处理行*
- *预处理诊断*
- *预处理区域*
- *预处理 pragma*

可用的预处理指令如下：

- #define 和 #undef，分别用于定义和取消定义条件编译符号（§2.5.3）。
- #if、#elif、#else 和 #endif，用于有条件地跳过源代码的部分（§2.5.4）。
- #line，用于控制错误和警告的行号（§2.5.7）。
- #error 和 #warning，分别用于发出错误和警告（§2.5.5）。
- #region 和 #endregion，用于显式标记源代码的部分（§2.5.6）。
- #pragma，用于向编译器指定可选的上下文信息（§2.5.8）。

预处理指令始终占据源代码的单独一行，并且始终以 # 字符和预处理指令名称开头。# 字符之前以及 # 字符与指令名称之间可以出现空白字符。

包含 #define、#undef、#if、#elif、#else、#endif 或 #line 指令的源行可以以单行注释结尾。包含预处理指令的源行不允许使用分隔注释（/* */ 风格的注释）。

预处理指令不是标记，也不是 C# 句法语法的一部分。但是，预处理指令可用于包含或排除标记序列，并以此方式影响 C# 程序的含义。例如，编译以下程序时

```
#define A
#undef B

class C
{
    #if A
        void F() {}
    #else
        void G() {}
    #endif

#if B
    void H() {}
#else
    void I() {}
#endif
}
```

生成的标记序列与以下程序完全相同

```
class C
{
    void F() {}
    void I() {}
}
```

因此，尽管这两个程序在词法上有很大不同，但在语法上是相同的。

## 2.5.1 条件编译符号

由 `#if`、`#elif`、`#else` 和 `#endif` 指令提供的条件编译功能通过预处理表达式（§2.5.2）和条件编译符号进行控制。

> *条件编译符号*：
> 除 **true** 或 **false** 之外的任何 *标识符或关键字*

条件编译符号有两种可能的状态：*已定义* 或 *未定义*。在源文件的词法处理开始时，除非条件编译符号已通过外部机制（例如命令行编译器选项）显式定义，否则它是未定义的。处理 `#define` 指令时，该指令中命名的条件编译符号在该源文件中变为已定义状态。该符号保持已定义状态，直到针对同一符号处理 `#undef` 指令，或直到到达源文件末尾。这意味着，一个源文件中的 `#define` 和 `#undef` 指令对同一程序中的其他源文件没有影响。

在预处理表达式中引用时，已定义的条件编译符号具有布尔值 **true**，未定义的条件编译符号具有布尔值 **false**。不要求在预处理表达式中引用条件编译符号之前显式声明它们。相反，未声明的符号只是未定义，因此其值为 **false**。

条件编译符号的命名空间与 C# 程序中的所有其他命名实体不同且独立。条件编译符号只能在 `#define` 和 `#undef` 指令以及预处理表达式中引用。

## 2.5.2 预处理表达式

预处理表达式可以出现在 `#if` 和 `#elif` 指令中。运算符 `!`、`==`、`!=`、`&&` 和 `||` 在预处理表达式中是允许的，并且可以使用括号进行分组。

```
pp-expression:
    pp-or-expression
    pp-or-expression   whitespace   |
    whitespace   pp-and-expression
```

```
pp-or-expression:
    pp-and-expression
```

```
pp-and-expression:
    pp-equality-expression
    pp-and-expression   whitespace   &&
    whitespace   pp-equality-expression
```

```
pp-equality-expression:
    pp-unary-expression
    pp-equality-expression   whitespace   ==
    whitespace   pp-unary-expression
    pp-equality-expression   whitespace   !=
    whitespace   pp-unary-expression
```

```
pp-unary-expression:
    pp-primary-expression
    !   whitespace   pp-unary-expression
```

```
pp-primary-expression:
    true
    false
    conditional-symbol
    (   whitespace   pp-expression   whitespace   )
```

在预处理表达式中引用时，已定义的条件编译符号具有布尔值 true，未定义的条件编译符号具有布尔值 false。

预处理表达式的求值始终产生布尔值。预处理表达式的求值规则与常量表达式（§7.19）的规则相同，只不过只能引用条件编译符号作为用户定义实体。

## 2.5.3 声明指令

声明指令用于定义或取消定义条件编译符号。

```
pp-declaration:
    whitespace   #   whitespace   define
    whitespace   conditional-symbol   pp-new-line
    whitespace   #   whitespace   undef
    whitespace   conditional-symbol   pp-new-line
```

```
pp-new-line:
    whitespace   single-line-comment   new-line
```




### 2.5 预处理指令

`#define` 指令的处理会使给定的条件编译符号从指令之后的源行开始变为已定义。同样，`#undef` 指令的处理会使给定的条件编译符号从指令之后的源行开始变为未定义。

源文件中的任何 `#define` 和 `#undef` 指令都必须出现在源文件的第一个 *标记* (§2.4) 之前；否则，将发生编译时错误。直观地说，`#define` 和 `#undef` 指令必须位于源文件中任何“真实代码”之前。

下面的示例

```
#define Enterprise
#if Professional || Enterprise
  #define Advanced
#endif

namespace Megacorp.Data
{
  #if Advanced
    class PivotTable {...}
  #endif
}
```

是有效的，因为 `#define` 指令位于源文件中第一个 token（`namespace` 关键字）之前。

下面的示例会导致编译时错误，因为 `#define` 出现在真实代码之后：

```
#define A
namespace N
{
  #define B
  #if B
    class Class1 {}
  #endif
}
```

`#define` 可以定义一个已经定义的条件编译符号，而无需对该符号进行中间的 `#undef`。下面的示例定义了条件编译符号 A，然后再次定义它。

```
#define A
#define A
```

`#undef` 可以“取消定义”一个未定义的条件编译符号。下面的示例定义了条件编译符号 A，然后对其取消定义两次；尽管第二个 `#undef` 没有任何效果，但它仍然有效。

```
#define A
#undef A
#undef A
```

![](img/1951d9c1189743fdeb88db2cbfdf4aef_106_0.png)

### 2.5.4 条件编译指令

条件编译指令用于有条件地包含或排除源文件的部分内容。

```
pp-conditional:
    pp-if-section  pp-elif-sections_opt  pp-else-section_opt  pp-endif
```

```
pp-if-section:
    whitespace_opt # whitespace_opt if whitespace pp-expression pp-new-line
    conditional-section_opt
```

```
pp-elif-sections:
    pp-elif-section
    pp-elif-sections pp-elif-section
```

```
pp-elif-section:
    whitespace_opt # whitespace_opt elif whitespace pp-expression pp-new-line
    conditional-section_opt
```

```
pp-else-section:
    whitespace_opt # whitespace_opt else pp-new-line conditional-section_opt
```

```
pp-endif:
    whitespace_opt # whitespace_opt endif pp-new-line
```

```
conditional-section:
    input-section
    skipped-section
```

```
skipped-section:
    skipped-section-part
    skipped-section skipped-section-part
```

```
skipped-section-part:
    skipped-characters_opt new-line
    pp-directive
```

```
skipped-characters:
    whitespace_opt not-number-sign input-characters_opt
```

```
not-number-sign:
    Any input-character except #
```

![](img/1951d9c1189743fdeb88db2cbfdf4aef_107_0.png)

如语法所示，条件编译指令必须按顺序写成由一个 #if 指令、零个或多个 #elif 指令、零个或一个 #else 指令以及一个 #endif 指令组成的集合。指令之间是源代码的条件部分。每个部分由紧邻其前的指令控制。条件部分本身可以包含嵌套的条件编译指令，前提是这些指令构成完整的集合。

> CHRIS SELLS 我能看到 #if 和 #endif，但 #elif 是什么？这是一个带有 Lisp 口音的圣诞老人助手吗？对某种大、灰、皱巴巴动物的时髦缩写？我宁愿在 #elseif 上多花两个字符，这样我至少能记住它。

pp-conditional 最多选择其中一个包含的条件部分进行正常的词法处理：

- 按顺序求值 #if 和 #elif 指令的 pp-expression，直到某个表达式结果为 true。如果表达式结果为 true，则选择相应指令的条件部分。
- 如果所有 pp-expression 都结果为 false，并且存在 #else 指令，则选择 #else 指令的条件部分。
- 否则，不选择任何条件部分。

所选的条件部分（如果有）作为正常的输入部分进行处理：该部分包含的源代码必须符合词法语法；从该部分的源代码生成标记；该部分中的预处理指令具有规定的效果。

其余的条件部分（如果有）作为被跳过的部分进行处理：除了预处理指令外，该部分中的源代码无需符合词法语法；不会从该部分的源代码生成标记；该部分中的预处理指令必须在词法上正确，但否则不进行处理。在作为被跳过的部分处理的条件部分中，任何嵌套的条件部分（包含在嵌套的 #if...#endif 和 #region...#endregion 构造中）也作为被跳过的部分进行处理。

下面的示例说明了条件编译指令如何嵌套：

```
#define Debug     // Debugging on
#undef Trace     // Tracing off

class PurchaseTransaction
{
    void Commit() {
        #if Debug
            CheckConsistency();
        #if Trace
            WriteToLog(this.ToString());
        #endif
        #endif
        CommitHelper();
    }
}
```

除了预处理指令外，被跳过的源代码不受词法分析。例如，尽管 `#else` 部分中有未终止的注释，下面的示例仍然有效：

```C
#define Debug           // Debugging on
class PurchaseTransaction
{
    void Commit() {
        #if Debug
            CheckConsistency();
        #else
            // Do something else
        #endif
    }
}
```

但是请注意，即使在被跳过的源代码部分中，预处理指令也必须在词法上正确。

> **CHRIS SELLS** 如果可能，请避免使用嵌套的预处理指令，仅仅是因为默认情况下，地球上最流行的 C# 编辑器 Visual Studio 会将它们沿文本文件的左边缘排列，使得嵌套关系非常难以跟踪。例如，

```C
#define Debug   // Debugging on
#undef Trace   // Tracing off
class PurchaseTransaction {
    void Commit() {
        #if Debug
            CheckConsistency();
        #if Trace
            WriteToLog(this.ToString());
        #endif
        #endif
        CommitHelper();
    }
}
```

当预处理指令出现在多行输入元素内部时，不会对其进行处理。例如，下面的程序

```
class Hello
{
    static void Main() {
        System.Console.WriteLine("@hello,
#if Debug
    World
#else
    Nebraska
#endif
"); //"
    }
}
```

会产生以下输出：

```
hello,
#if Debug
    world
#else
    Nebraska
#endif
```

在特殊情况下，被处理的预处理指令集可能取决于 pp-expression 的求值。下面的示例

```
#if X
/*
#else
/* */ class Q {
#endif
```

无论 X 是否定义，始终产生相同的 token 流（class Q { }）。如果 X 已定义，则由于多行注释，仅处理的指令是 #if 和 #endif。如果 X 未定义，则三个指令（#if、#else、#endif）是指令集的一部分。

### 2.5.5 诊断指令

诊断指令用于显式生成错误和警告消息，这些消息的报告方式与其他编译时错误和警告相同。

```
pp-diagnostic:
    whitespace_opt # whitespace_opt error pp-message
    whitespace_opt # whitespace_opt warning pp-message
```

```
pp-message:
    new-line
    whitespace input-characters_opt new-line
```

下面的示例

```text
#warning Code review needed before check-in
#if Debug && Retail
    #error A build can't be both debug and retail
#endif

class Test {...}
```

始终产生一个 *警告*（“Code review needed before check-in”），并且如果条件符号 DEBUG 和 RETAIL 都已定义，则产生一个 *编译时错误*（“A build can't be both debug and retail”）。请注意，*pp-消息* 可以包含任意文本；具体来说，它不需要包含格式正确的 token，如单词 can’t 中的单引号所示。

### 2.5.6 区域指令

区域指令用于显式标记源代码的区域。

```
pp-region:
    pp-start-region conditional-section_opt pp-end-region

pp-start-region:
    whitespace_opt # whitespace_opt region pp-message

pp-end-region:
    whitespace_opt # whitespace_opt endregion pp-message
```

区域不附加任何语义含义；区域旨在供程序员或自动化工具用于标记源代码的一部分。*#region* 或 *#endregion* 指令中指定的消息同样没有语义含义；它仅用于标识区域。匹配的 *#region* 和 *#endregion* 指令可以具有不同的 *pp-消息*。

区域的词法处理

```text
#region
...
#endregion
```

完全对应于形式为以下条件编译指令的词法处理：

```text
#if true
...
#endif
```




### 2.5.7 行指令

行指令可用于更改编译器在输出（如警告和错误）中报告的行号和源文件名。

行指令最常用于元编程工具，这些工具从其他文本输入生成 C# 源代码。

```
pp-line:
    whitespace_opt # whitespace_opt line whitespace line-indicator pp-new-line

line-indicator:
    decimal-digits whitespace file-name
    decimal-digits
    default
    hidden

file-name:
    " file-name-characters "

file-name-characters:
    file-name-character
    file-name-characters file-name-character

file-name-character:
    Any input-character except "
```

当没有 #line 指令时，编译器会在其输出中报告真实的行号和源文件名。在处理包含非 **default** 的 *行指示符* 的 #line 指令时，编译器将指令*之后*的行视为具有给定的行号（如果指定了文件名，则也包括文件名）。

> Jon Skeet 如果你正在编写一个从其他源生成代码的工具，你可能会认为最简单的方法就是为输出的每一行都包含一个 #line 指令。然而，事情并非如此简单：逐字字符串文本中的 #line 指令会成为字符串的一部分，而不是被视为指令。因此，以下代码几乎肯定无法按预期工作：

```
#line 5
Console.WriteLine(@"First line
#line 6
 Second line");
```

![](img/1951d9c1189743fdeb88db2cbfdf4aef_112_0.png)

#line default 指令会撤销所有前面 #line 指令的效果。编译器会为后续行报告真实的行信息，就好像没有处理过任何 #line 指令一样。

#line hidden 指令不会影响错误消息中报告的文件名和行号，但会影响源级调试。在调试时，#line hidden 指令和随后的 #line 指令（不是 #line hidden）之间的所有行都没有行号信息。在调试器中逐行执行代码时，这些行将被完全跳过。

请注意，文件名与普通字符串文本不同，转义字符不会被处理；`\` 字符仅表示文件名中的普通反斜杠字符。

### 2.5.8 Pragma 指令

#pragma 预处理指令用于向编译器指定可选的上下文信息。#pragma 指令中提供的信息永远不会更改程序语义。

```
pp-pragma:
    whitespace_opt # whitespace_opt pragma whitespace pragma-body pp-new-line

pragma-body:
    pragma-warning-body
```

C# 提供 #pragma 指令来控制编译器警告。语言的未来版本可能包含其他 #pragma 指令。为了确保与其他 C# 编译器的互操作性，Microsoft C# 编译器不会对未知的 #pragma 指令发出编译错误；但是，此类指令会生成警告。

### 2.5.8.1 Pragma 警告

#pragma warning 指令用于在编译后续程序文本时禁用或恢复所有或特定集合的警告消息。

```
pragma-warning-body:
    warning whitespace warning-action
    warning whitespace warning-action whitespace warning-list

warning-action:
    disable
    restore
```

warning-list: 
decimal-digits
warning-list whitespace_opt , whitespace_opt decimal-digits

省略警告列表的 #pragma warning 指令会影响所有警告。包含警告列表的 #pragma warning 指令仅影响列表中指定的警告。

> JON SKEET 我不确定默认影响所有警告是否是个好主意。要求显式的 "all" 作为备选警告列表不会与任何其他警告冲突（因为单个警告必须是数字），并且这会使含义清晰得多。话虽如此，我从未见过有人禁用所有警告——并且希望永远不会这样做。

#pragma warning disable 指令会禁用所有或给定的警告集。

#pragma warning restore 指令会将所有或给定的警告集恢复到编译单元开始时的状态。请注意，如果某个特定警告是外部禁用的，那么 #pragma warning restore（无论是针对所有警告还是特定警告）都不会重新启用该警告。

以下示例展示了如何使用 #pragma warning 临时禁用引用过时成员时报告的警告，使用的是 Microsoft C# 编译器的警告编号。

```csharp
using System;

[Obsolete]
static void Foo() { }

static void Main() {
    #pragma warning disable 612
    Foo();
    #pragma warning restore 612
}
```

> JOSEPH ALBAHARI 当编译器检测到可能指示代码中存在错误的情况时，会生成警告。由于存在误报的可能性，在选定的代码行上禁用某些警告的能力对于保持良好的信噪比非常重要——以便注意到真正的错误。如果你希望指示编译器将警告视为错误（这是我在自己的项目中所做的），这也是必不可少的。

*本页故意留空*

# 3. 基本概念

## 3.1 应用程序启动

具有*入口点*的程序集称为*应用程序*。运行应用程序时，会创建一个新的*应用程序域*。同一台机器上可以同时存在多个应用程序的不同实例，每个实例都有自己的应用程序域。

应用程序域通过充当应用程序状态的容器来实现应用程序隔离。应用程序域充当应用程序及其使用的类库中定义的类型的容器和边界。加载到一个应用程序域中的类型与加载到另一个应用程序域中的同一类型不同，对象实例不会在应用程序域之间直接共享。例如，每个应用程序域都有这些类型的静态变量的副本，并且类型的静态构造函数在每个应用程序域中最多运行一次。实现可以自由地为应用程序域的创建和销毁提供特定于实现的策略或机制。

*应用程序启动*发生在执行环境调用指定方法时，该方法称为应用程序的入口点。此入口点方法始终名为 Main，并可以具有以下签名之一：

```csharp
static void Main() {...}
static void Main(string[] args) {... }
static int Main() {...}
static int Main(string[] args) {...}
```

如所示，入口点可以选择返回 `int` 值。此返回值在应用程序终止（§3.2）中使用。

入口点可以选择具有一个形式参数。参数可以有任何名称，但参数的类型必须是 `string[]`。如果存在形式参数，执行环境会创建并传递一个 `string[]` 参数，其中包含启动应用程序时指定的命令行参数。`string[]` 参数永远不会为 null，但如果未指定命令行参数，其长度可能为零。

由于 C# 支持方法重载，类或结构可以包含某个方法的多个定义，前提是每个定义都有不同的签名。但是，在单个程序中，没有类或结构可以包含多个名为 Main 的方法，其定义符合用作应用程序入口点的条件。不过，允许存在 Main 的其他重载版本，前提是它们具有多个参数，或者其唯一参数的类型不是 string[]。

应用程序可以由多个类或结构组成。这些类或结构中可能有多个包含名为 Main 的方法，其定义符合用作应用程序入口点的条件。在这种情况下，必须使用外部机制（例如命令行编译器选项）来选择其中一个 Main 方法作为入口点。

> **ERIC LIPPERT** “csc” 命令行编译器为此目的提供了 /main: 开关。

在 C# 中，每个方法都必须定义为类或结构的成员。通常，方法的声明可访问性（§3.5.1）由其声明中指定的访问修饰符（§10.3.5）确定，类型的声明可访问性也由其声明中指定的访问修饰符确定。要使给定类型的给定方法可调用，类型和成员都必须可访问。但是，应用程序入口点是一个特例。具体来说，执行环境可以访问应用程序的入口点，而不考虑其声明的可访问性，也不考虑其封闭类型声明的声明可访问性。

应用程序入口点方法不能位于泛型类声明中。

在其他所有方面，入口点方法的行为与非入口点方法相同。

### 3.2 应用程序终止

*应用程序终止*将控制权返回给执行环境。

如果应用程序*入口点*方法的返回类型是 int，则返回的值将作为应用程序的*终止状态码*。此代码的目的是允许向执行环境传达成功或失败。

如果入口点方法的返回类型是 void，则到达终止方法的右大括号 (})，或执行没有表达式的 return 语句，将导致终止状态码为 0。




> 📝 **BILL WAGNER** 以下规则是 C# 与其他托管环境之间的重要区别。

在应用程序终止之前，会调用其所有尚未被垃圾回收的对象的析构函数，除非此类清理已被禁止（例如，通过调用库方法 `GC.SuppressFinalize`）。

### 3.3 声明

C# 程序中的声明定义了程序的组成元素。C# 程序使用命名空间（§9）进行组织，命名空间可以包含类型声明和嵌套命名空间声明。类型声明（§9.6）用于定义类（§10）、结构体（§10.14）、接口（§13）、枚举（§14）和委托（§15）。类型声明中允许的成员种类取决于类型声明的形式。例如，类声明可以包含常量（§10.4）、字段（§10.5）、方法（§10.6）、属性（§10.7）、事件（§10.8）、索引器（§10.9）、运算符（§10.10）、实例构造函数（§10.11）、静态构造函数（§10.12）、析构函数（§10.13）和嵌套类型（§10.3.8）的声明。

声明在属于该声明的*声明空间*中定义一个名称。除了重载成员（§3.6）外，在声明空间中存在两个或多个引入同名成员的声明是编译时错误。声明空间不可能包含同名的不同种类的成员。例如，声明空间不可能同时包含同名的字段和方法。

> 📝 **ERIC LIPPERT** “声明空间”经常与“作用域”混淆。虽然在概念上相关，但两者的目的截然不同。命名元素的作用域是指程序文本中可以直接通过名称引用该元素而无需额外限定的区域。相比之下，元素的声明空间是指不允许两个元素具有相同名称的区域。（好吧，几乎如此——如果方法的签名不同，它们可以具有相同的名称；如果类型的泛型参数个数不同，它们也可以具有相同的名称。）

存在几种不同类型的声明空间。

- 在程序的所有源文件中，未被 *命名空间声明* 封闭的 *命名空间成员声明* 属于名为 *全局声明空间* 的单个合并声明空间。

- 在程序的所有源文件中，具有相同完全限定命名空间名称的 `namespace-declarations` 内的 `namespace-member-declarations` 是单个合并声明空间的成员。

- 每个类、结构体或接口声明都会创建一个新的声明空间。名称通过 `class-member-declarations`、`struct-member-declarations`、`interface-member-declarations` 或 `type-parameters` 引入此声明空间。除了重载的实例构造函数声明和静态构造函数声明外，类或结构体不能包含与类或结构体同名的成员声明。类、结构体或接口允许声明重载的方法和索引器。此外，类或结构体允许声明重载的实例构造函数和运算符。例如，类、结构体或接口可以包含多个同名的方法声明，前提是这些方法声明在签名（§3.6）上有所不同。请注意，基类不贡献给类的声明空间，基接口不贡献给接口的声明空间。因此，派生类或接口可以声明与继承成员同名的成员。此类成员被认为 *隐藏* 了继承成员。

- 每个委托声明都会创建一个新的声明空间。名称通过形式参数（`fixed-parameters` 和 `parameter-arrays`）和 `type-parameters` 引入此声明空间。

- 每个枚举声明都会创建一个新的声明空间。名称通过 `enum-member-declarations` 引入此声明空间。

- 每个方法声明、索引器声明、运算符声明、实例构造函数声明和匿名函数都会创建一个名为 *局部变量声明空间* 的新声明空间。名称通过形式参数（`fixed-parameters` 和 `parameter-arrays`）和 `type-parameters` 引入此声明空间。函数成员或匿名函数的主体（如果有）被视为嵌套在局部变量声明空间中。局部变量声明空间和嵌套局部变量声明空间包含同名元素是错误的。因此，在嵌套声明空间中，不可能声明与封闭声明空间中的局部变量或常量同名的局部变量或常量。只要两个声明空间互不包含，它们就可以包含同名元素。

- 每个 `block` 或 `switch-block`，以及每个 `for`、`foreach` 和 `using` 语句，都会为局部变量和局部常量创建一个局部变量声明空间。名称通过 `local-variable-declarations` 和 `local-constant-declarations` 引入此声明空间。请注意，作为函数成员或匿名函数主体或出现在其主体中的块，嵌套在这些函数为其参数声明的局部变量声明空间中。因此，例如，方法中存在与参数同名的局部变量是错误的。

- 每个块或 `switch-block` 都会为标签创建一个单独的声明空间。名称通过带标签的语句引入此声明空间，并通过 `goto` 语句引用这些名称。块的标签声明空间包括任何嵌套块。因此，在嵌套块中，不可能声明与封闭块中的标签同名的标签。

名称声明的文本顺序通常无关紧要。特别是，文本顺序对命名空间、常量、方法、属性、事件、索引器、运算符、实例构造函数、析构函数、静态构造函数和类型的声明和使用均无关紧要。声明顺序在以下方面具有重要意义：

- 字段声明和局部变量声明的声明顺序决定了它们的初始化器（如果有）的执行顺序。

- 局部变量必须在使用前定义（§3.7）。

- 枚举成员声明（§14.3）的声明顺序在省略常量表达式值时具有重要意义。

命名空间的声明空间是“开放式”的，两个具有相同完全限定名称的命名空间声明会贡献给同一个声明空间。例如：

```
namespace Megacorp.Data
{
    class Customer
    {
        ...
    }
}
namespace Megacorp.Data
{
    class Order
    {
        ...
    }
}
```

上述两个命名空间声明贡献给同一个声明空间，在此情况下声明了两个完全限定名称为 Megacorp.Data.Customer 和 Megacorp.Data.Order 的类。由于这两个声明贡献给同一个声明空间，如果每个声明都包含同名类的声明，则会导致编译时错误。

> **BILL WAGNER**  可将命名空间视为管理代码逻辑组织的工具。相比之下，程序集管理代码的物理组织。

如上所述，块的声明空间包括任何嵌套块。因此，在以下示例中，F 和 G 方法会导致编译时错误，因为名称 i 在外部块中声明，不能在内部块中重新声明。但是，H 和 I 方法是有效的，因为两个 i 分别在独立的非嵌套块中声明。

```
class A
{
    void F()
    {
        int i = 0;
        if (true)
        {
            int i = 1;
        }
    }
    void G()
    {
        if (true)
        {
            int i = 0;
            int i = 1;
        }
    }
    void H()
    {
        if (true)
        {
            int i = 0;
        }
        if (true)
        {
            int i = 1;
        }
    }
    void I()
    {
        for (int i = 0; i < 10; i++)
            H();
        for (int i = 0; i < 10; i++)
            H();
    }
}





## 3.4 成员

命名空间和类型具有 *成员*。实体的成员通常通过使用以对实体的引用开头、后跟“.”标记、再后跟成员名称的限定名来访问。

类型的成员要么在类型声明中 *声明*，要么从类型的基类 *继承*。当类型从基类继承时，基类的所有成员（实例构造函数、析构函数和静态构造函数除外）都成为派生类型的成员。基类成员的声明可访问性并不控制成员是否被继承——继承扩展到任何不是实例构造函数、静态构造函数或析构函数的成员。但是，继承的成员在派生类型中可能不可访问，要么是因为其声明的可访问性（§3.5.1），要么是因为它被类型本身中的声明隐藏（§3.7.1.2）。

### 3.4.1 命名空间成员

没有封闭命名空间的命名空间和类型是 *全局命名空间* 的成员。这直接对应于在全局声明空间中声明的名称。

在命名空间内声明的命名空间和类型是该命名空间的成员。这直接对应于在命名空间的声明空间中声明的名称。

命名空间没有访问限制。不可能声明 private、protected 或 internal 命名空间，并且命名空间名称始终可公开访问。

### 3.4.2 结构体成员

结构体的成员是在结构体中声明的成员以及从结构体的直接基类 *System.ValueType* 和间接基类 *Object* 继承的成员。

简单类型的成员直接对应于简单类型所别名的结构体类型的成员：

- `sbyte` 的成员是 *System.SByte* 结构体的成员。
- `byte` 的成员是 *System.Byte* 结构体的成员。
- `short` 的成员是 *System.Int16* 结构体的成员。
- `ushort` 的成员是 *System.UInt16* 结构体的成员。
- `int` 的成员是 *System.Int32* 结构体的成员。
- `uint` 的成员是 *System.UInt32* 结构体的成员。
- `long` 的成员是 *System.Int64* 结构体的成员。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_122_0.png)

- `ulong` 的成员是 `System.UInt64` 结构体的成员。
- `char` 的成员是 `System.Char` 结构体的成员。
- `float` 的成员是 `System.Single` 结构体的成员。
- `double` 的成员是 `System.Double` 结构体的成员。
- `decimal` 的成员是 `System.Decimal` 结构体的成员。
- `bool` 的成员是 `System.Boolean` 结构体的成员。

### 3.4.3 枚举成员

枚举的成员是在枚举中声明的常量以及从枚举的直接基类 System.Enum 和间接基类 System.ValueType 和 object 继承的成员。

### 3.4.4 类成员

类的成员是在类中声明的成员以及从基类继承的成员（类 object 除外，它没有基类）。从基类继承的成员包括基类的常量、字段、方法、属性、事件、索引器、运算符和类型，但不包括基类的实例构造函数、析构函数和静态构造函数。基类成员的继承不考虑其可访问性。

类声明可以包含常量、字段、方法、属性、事件、索引器、运算符、实例构造函数、析构函数、静态构造函数和类型的声明。

object 和 string 的成员直接对应于它们所别名的类类型的成员：

- `object` 的成员是 `System.Object` 类的成员。
- `string` 的成员是 `System.String` 类的成员。

### 3.4.5 接口成员

接口的成员是在接口及其所有基接口中声明的成员。严格来说，类 object 中的成员不是任何接口的成员（§13.2）。但是，类 object 中的成员可通过任何接口类型的成员查找来使用（§7.4）。

### 3.4.6 数组成员

数组的成员是从类 `System.Array` 继承的成员。

委托的成员是从类 `System.Delegate` 继承的成员。

> **VLADIMIR RESHETNIKOV**
> 在 Microsoft 的 C# 实现中，委托的成员还包括实例方法 `Invoke`、`BeginInvoke` 和 `EndInvoke`，以及从类 `System.MulticastDelegate` 继承的成员。

> **JON SKEET**
> 弗拉基米尔提到的 `Invoke`、`BeginInvoke` 和 `EndInvoke` 方法无法在 `Delegate` 或 `MulticastDelegate` 类型中指定，因为它们取决于委托的参数和返回类型。这是参数化类型的一个示例，即使泛型从 C# 的第一个版本就存在，也无法很好地处理它。

## 3.5 成员访问

成员声明允许控制对成员的访问。成员的可访问性由成员的声明可访问性（§3.5.1）与其直接包含类型（如果有）的可访问性共同确定。

当允许访问特定成员时，该成员被认为是 *可访问* 的。反之，当不允许访问特定成员时，该成员被认为是 *不可访问* 的。当访问发生的文本位置包含在成员的可访问性域（§3.5.2）中时，允许访问该成员。

### 3.5.1 声明可访问性

成员的声明可访问性可以是以下之一：

- *公共*，通过在成员声明中包含 `public` 修饰符来选择。`public` 的直观含义是“访问不受限制”。
- *受保护*，通过在成员声明中包含 `protected` 修饰符来选择。`protected` 的直观含义是“访问仅限于包含类或从包含类派生的类型”。
- *内部*，通过在成员声明中包含 `internal` 修饰符来选择。`internal` 的直观含义是“访问仅限于此程序”。
- *受保护或内部*（表示 protected 或 internal），通过在成员声明中同时包含 `protected` 和 `internal` 修饰符来选择。*受保护或内部* 的直观含义是“访问仅限于此程序或从包含类派生的类型”。
- *私有*，通过在成员声明中包含 *私有* 修饰符来选择。*私有* 的直观含义是“访问仅限于包含类型”。

> **JESSE LIBERTY** 虽然总是存在默认可访问性，但显式声明可访问性是良好的编程实践。这使得代码更易于阅读，也更易于维护。

> **JON SKEET** C# 中的默认可访问性选择得很好：它始终是可用的最限制级别，例外情况是将属性 getter/setter 设置为比整体属性声明更限制的级别。我过去更喜欢将可访问性作为隐式值，但随着时间的推移，我逐渐认同了 Jesse 的观点。将任何内容显式化表明你意识到存在选择，并且你已故意选择了这个特定选项。如果你将选择保持隐式，可能是因为你想要该选项——也可能是因为你忘记了最初存在一个选择。

根据成员声明发生的上下文，只允许某些类型的声明可访问性。此外，当成员声明不包含任何访问修饰符时，声明发生的上下文决定默认的声明可访问性。

- 命名空间隐式具有 *公共* 声明可访问性。命名空间声明上不允许使用访问修饰符。
- 在编译单元或命名空间中声明的类型可以具有 *公共* 或 *内部* 声明可访问性，并默认为 *内部* 声明可访问性。
- 类成员可以具有 *五种声明可访问性* 中的任何一种，并默认为 *私有* 声明可访问性。（请注意，作为类成员声明的类型可以具有 *五种声明可访问性* 中的任何一种，而作为命名空间成员声明的类型只能具有 *公共* 或 *内部* 声明可访问性。）

> **VLADIMIR RESHETNIKOV** 如果密封类声明 *受保护* 或 *受保护或内部* 成员，将发出警告。如果静态类声明 *受保护* 或 *受保护或内部* 成员，将发生编译时错误 (CS1057)。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_125_0.png)





- 结构体成员可以具有 `public`、`internal` 或 `private` 的声明可访问性，并且默认为 `private` 声明可访问性，因为结构体是隐式密封的。在结构体中引入的成员（即，不是由该结构体继承的成员）不能具有 `protected` 或 `protected internal` 声明可访问性。（注意，作为结构体成员声明的类型可以具有 `public`、`internal` 或 `private` 声明可访问性，而作为命名空间成员声明的类型只能具有 `public` 或 `internal` 声明可访问性。）
- 接口成员隐式具有 `public` 声明可访问性。接口成员声明上不允许使用访问修饰符。
- 枚举成员隐式具有 `public` 声明可访问性。枚举成员声明上不允许使用访问修饰符。

> 弗拉基米尔·列舍特尼科夫
> 此处的“枚举成员”是指“在枚举中声明的成员”。枚举还从其基类 System.Enum、System.ValueType 和 System.Object 继承成员，这些成员可以是非公共的。

> 约瑟夫·阿尔巴哈里
> 这些规则背后的原理是，任何构造的默认声明可访问性是其有用所需的最小可访问性。最小化可访问性在促进封装方面是积极的。

> 杰西·利伯蒂
> 话虽如此，将可访问性显式化是良好的编程实践；这会使你的代码更易于维护。

> 埃里克·利珀特
> “声明”的可访问性与实际有效可访问性之间存在差异。例如，在声明为 `internal` 的类上声明为 `public` 的方法，就大多数实际用途而言，是一个内部方法。
>
> 思考这个问题的一个好方法是认识到，`public` 类成员仅对有权访问该类的实体是 `public` 的。

> 乔恩·斯基特
> 对埃里克注释的一个显著例外是，当你在 `internal`（甚至 `private`）类中重写 `public` 方法时——包括实现接口。许多接口实现将位于 `internal` 类中，但实例仍可能通过接口对其他程序集可用。

## 3.5.2 可访问性域

成员的可访问性域由允许访问该成员的（可能不连续的）程序文本部分组成。为了定义成员的可访问性域，如果成员未在类型内声明，则称为顶级成员；如果成员在另一个类型内声明，则称为嵌套成员。此外，程序的程序文本定义为程序中所有源文件包含的所有程序文本，类型的程序文本定义为该类型的类型声明中包含的所有程序文本（包括可能嵌套在该类型内的类型）。

预定义类型（如 object、int 或 double）的可访问性域是无限的。

在程序 P 中声明的顶级非绑定类型 T（§4.4.3）的可访问性域定义如下：

- 如果 T 的声明可访问性是 public，则 T 的可访问性域是 P 的程序文本以及引用 P 的任何程序。
- 如果 T 的声明可访问性是 internal，则 T 的可访问性域是 P 的程序文本。

根据这些定义，顶级非绑定类型的可访问性域始终至少是声明该类型的程序的程序文本。

构造类型 T<A1, ..., AN> 的可访问性域是非绑定泛型类型 T 的可访问性域与类型参数 A1, ..., AN 的可访问性域的交集。

在程序 P 中在类型 T 内声明的嵌套成员 M 的可访问性域定义如下（注意 M 本身也可能是一个类型）：

- 如果 M 的声明可访问性是 public，则 M 的可访问性域是 T 的可访问性域。
- 如果 M 的声明可访问性是 protected internal，设 D 为 P 的程序文本与在 P 外部声明的任何从 T 派生的类型的程序文本的并集。M 的可访问性域是 T 的可访问性域与 D 的交集。
- 如果 M 的声明可访问性是 protected，设 D 为 T 的程序文本与任何从 T 派生的类型的程序文本的并集。M 的可访问性域是 T 的可访问性域与 D 的交集。
- 如果 M 的声明可访问性是 internal，则 M 的可访问性域是 T 的可访问性域与 P 的程序文本的交集。
- 如果 M 的声明可访问性是 private，则 M 的可访问性域是 T 的程序文本。

根据这些定义，嵌套成员的可访问性域始终至少是声明该成员的类型的程序文本。此外，成员的可访问性域永远不会比声明该成员的类型的可访问性域更宽泛。

从直观角度来看，在访问类型或成员 M 时，将评估以下步骤以确保访问被允许：

- 首先，如果 M 在类型内声明（而非编译单元或命名空间），且该类型不可访问，则会发生编译时错误。
- 然后，如果 M 是 public，则允许访问。
- 否则，如果 M 是 protected internal，则如果访问发生在声明 M 的程序内，或发生在从声明 M 的类派生的类中且通过派生类类型进行（§3.5.3），则允许访问。
- 否则，如果 M 是 protected，则如果访问发生在声明 M 的类内，或发生在从声明 M 的类派生的类中且通过派生类类型进行（§3.5.3），则允许访问。
- 否则，如果 M 是 internal，则如果访问发生在声明 M 的程序内，则允许访问。
- 否则，如果 M 是 private，则如果访问发生在声明 M 的类型内，则允许访问。
- 否则，该类型或成员不可访问，并会发生编译时错误。

在示例中

```
public class A
{
    public static int X;
    internal static int Y;
    private static int Z;
}

internal class B
{
    public static int X;
    internal static int Y;
    private static int Z;
}

public class C
{
    public static int X;
    internal static int Y;
    private static int Z;
}

private class D
{
    public static int X;
    internal static int Y;
    private static int Z;
  }
}
```

类和成员具有以下可访问性域：

- A 和 A.X 的可访问性域是无限的。
- A.Y、B、B.X、B.Y、B.C、B.C.X 和 B.C.Y 的可访问性域是包含程序的程序文本。
- A.Z 的可访问性域是 A 的程序文本。
- B.Z 和 B.D 的可访问性域是 B 的程序文本，包括 B.C 和 B.D 的程序文本。
- B.C.Z 的可访问性域是 B.C 的程序文本。
- B.D.X 和 B.D.Y 的可访问性域是 B 的程序文本，包括 B.C 和 B.D 的程序文本。
- B.D.Z 的可访问性域是 B.D 的程序文本。

如示例所示，成员的可访问性域永远不会大于包含类型的可访问性域。例如，尽管所有 X 成员都具有 public 声明可访问性，但除了 A.X 之外，所有成员的可访问性域都受包含类型的限制。

> **约瑟夫·阿尔巴哈里** 在内部类型中声明公共成员可能看起来毫无意义，因为成员的可见性将被限制为 internal。但是，如果将 public 成员修饰符解释为“与包含类型具有相同的可见性”，那么这样做是有意义的。

在决定是将内部类型的成员声明为 public 还是 internal 时，一个值得提出的好问题是：如果该类型后来被提升为 public，我是否也希望该成员变成 public？如果答案是肯定，可以认为应该从一开始就将该成员声明为 public。

> **杰西·利伯蒂** 虽然上述每种情况都有合理的示例，但良好的编程实践强烈倾向于使用最不复杂、最明显的可访问性，以减少混淆并使代码更易于维护。我使用 public、private 和 protected 编写了数百个商业可行的应用程序。





如§3.4所述，基类的所有成员（实例构造函数、析构函数和静态构造函数除外）都会被派生类型继承。这包括基类的私有成员。但是，私有成员的可访问性域仅包括声明该成员的类型的程序文本。在示例中

```
class A
{
    int x;
    static void F(B b)
    {
        b.x = 1; // Ok
    }
}
class B : A
{
    static void F(B b)
    {
        b.x = 1; // Error: x not accessible
    }
}
```

B 类从 A 类继承了私有成员 x。因为该成员是私有的，它只能在 A 的类主体内访问。因此，对 b.x 的访问在 A.F 方法中成功，但在 B.F 方法中失败。

> **比尔·瓦格纳** 请注意，不可访问的方法也消除了对 B.F() 使用 new 修饰符的需要。

### 3.5.3 实例成员的受保护访问

当在声明该成员的类的程序文本之外访问受保护的实例成员时，以及在声明该成员的程序的程序文本之外访问受保护内部的实例成员时，访问必须发生在从声明该成员的类派生的类声明中。此外，访问必须通过该派生类类型的实例或从其构造的类类型进行。此限制防止一个派生类访问其他派生类的受保护成员，即使这些成员是从同一基类继承的。

# 3. 基本概念

**埃里克·利佩特** 例如，假设你有一个基类 $Animal$ 和两个派生类 $Mammal$ 和 $Reptile$，且 $Animal$ 有一个受保护的方法 $Feed()$。那么 $Mammal$ 代码可以在 $Mammal$ 或 $Mammal$ 的任何子类（例如 $Tiger$）上调用 $Feed()$。$Mammal$ 代码不能在类型为 $Reptile$ 的表达式上调用 $Feed()$，因为 $Mammal$ 和 $Reptile$ 之间没有继承关系。此外，因为类型为 $Animal$ 的表达式在运行时可能实际上是 $Reptile$，所以 $Mammal$ 代码也不能在类型为 $Animal$ 的表达式上调用 $Feed()$。

设 $\mathcal{B}$ 为声明受保护实例成员 $\mathcal{M}$ 的基类，设 $\mathcal{D}$ 为从 $\mathcal{B}$ 派生的类。在 $\mathcal{D}$ 的类主体内，对 $\mathcal{M}$ 的访问可以采用以下形式之一：

- 形式为 $\mathcal{M}$ 的非限定类型名或主表达式。
- 形式为 $\mathcal{E}.\mathcal{M}$ 的主表达式，前提是 $\mathcal{E}$ 的类型是 $\mathcal{T}$ 或从 $\mathcal{T}$ 派生的类，其中 $\mathcal{T}$ 是类类型 $\mathcal{D}$，或从 $\mathcal{D}$ 构造的类类型。
- 形式为 base.$\mathcal{M}$ 的主表达式。

除了这些访问形式外，派生类还可以在构造函数初始化器中访问基类的受保护实例构造函数（§10.11.1）。

**弗拉基米尔·列舍特尼科夫** 简单来说，不允许其他形式的访问。例如，派生类不能在 new 运算符中调用其基类的受保护构造函数：

```
class Base
{
    protected Base() { }
}
class Derived : Base
{
    static void Main()
    {
        new Base();    // Error C50122: 'Base.Base()' is
                       // inaccessible due to its
                       // protection level
    }
}
```

在示例中

```
public class A
{
    protected int x;

    static void F(A a, B b)
    {
        a.x = 1;        // Okay
        b.x = 1;        // Okay
    }
}
public class B : A
{
    static void F(A a, B b)
    {
        a.x = 1;        // Error: must access through instance of B
        b.x = 1;        // Okay
    }
}
```

在 A 中，可以通过 A 和 B 的实例访问 x，因为在这两种情况下，访问都是 *通过* A 的实例或从 A 派生的类进行的。但是，在 B 中，不可能通过 A 的实例访问 x，因为 A 不从 B 派生。

在示例中

```
class C<T>
{
    protected T x;
}
class D<T> : C<T>
{
    static void F()
    {
        C<T> dt = new D<T>();
        D<int> di = new D<int>();
        D<string> ds = new D<string>();
        dt.x = default(T);
        di.x = 123;
        ds.x = "test";
    }
}
```

对 x 的三个赋值都是允许的，因为它们都通过从泛型类型构造的类类型的实例进行。

> **克里斯·塞尔斯** 为了将类或命名空间的公开表面最小化，我建议将内容保持为私有/内部，直到证明在更广泛的范围内需要它们为止。重构在这里是你的朋友。

> **比尔·瓦格纳** 这些规则的存在是为了允许不同程序集中的组件独立演进。你不应将这些规则纳入常规设计模式中。

### 3.5.4 可访问性约束

C# 语言中的多个构造要求类型对成员或另一个类型具有 *至少与……一样可访问* 的特性。如果类型 T 的可访问性域是成员或类型 M 的可访问性域的超集，则称类型 T 对成员或类型 M 至少具有同等可访问性。换句话说，如果 T 在 M 可访问的所有上下文中都可访问，则 T 对 M 至少具有同等可访问性。

> **弗拉基米尔·列舍特尼科夫** 出于本段的目的，仅考虑可访问性修饰符。例如，如果在 public sealed 类中声明受保护成员，则该类不能有后代（因此，该成员的可访问性域不包括任何后代）这一事实不予考虑。

存在以下可访问性约束：

- 类类型的直接基类必须至少与该类类型本身一样可访问。
- 接口类型的显式基接口必须至少与该接口类型本身一样可访问。
- 委托类型的返回类型和参数类型必须至少与该委托类型本身一样可访问。
- 常量的类型必须至少与该常量本身一样可访问。
- 字段的类型必须至少与该字段本身一样可访问。
- 方法的返回类型和参数类型必须至少与该方法本身一样可访问。
- 属性的类型必须至少与该属性本身一样可访问。
- 事件的类型必须至少与该事件本身一样可访问。
- 索引器的类型和参数类型必须至少与该索引器本身一样可访问。
- 运算符的返回类型和参数类型必须至少与该运算符本身一样可访问。
- 实例构造函数的参数类型必须至少与该实例构造函数本身一样可访问。

在示例中

```
class A {...}
public class B: A {...}
```

B 类会导致编译时错误，因为 A 不至少与 B 一样可访问。

同样，在示例中

```
class A {...}
public class B
{
    A F() {...}
    internal A G() {...}
    public A H() {...}
}
```

B 类中的 H 方法会导致编译时错误，因为返回类型 A 不至少与该方法一样可访问。

### 3.6 签名和重载

方法、实例构造函数、索引器和运算符由其签名来描述：

- 方法的签名由方法名称、类型参数的数量以及每个形式参数的类型和种类（值、引用或输出）组成，按从左到右的顺序考虑。为此目的，出现在形式参数类型中的方法的任何类型参数不是按其名称标识，而是按其在方法的类型参数列表中的序数位置标识。方法的签名特别不包括返回类型、可能为最右侧参数指定的 params 修饰符，或可选的类型参数约束。

# 3. 基本概念

**乔恩·斯凯特** 按类型参数数量进行重载很有趣——在类型级别上也会发生（例如，考虑 .NET 类型 `System.Nullable<T>` 和 `System.Nullable<T>`）。不考虑约束这一事实偶尔会令人恼火。在某些情况下，能够编写

```
    void Process<T>(T reference) where T : class { ... }
    void Process<T>(T value) where T : struct { ... }
```

会很方便，但这将为一个本身就非常难以推理的领域引入更多复杂性。当重载和类型推断相遇时，开发人员的头脑已知会自发燃烧。

- 实例构造函数的签名由每个形式参数的类型和种类（值、引用或输出）组成，按从左到右的顺序考虑。实例构造函数的签名特别不包括可能为最右侧参数指定的 `params` 修饰符。
- 索引器的签名由每个形式参数的类型组成，按从左到右的顺序考虑。索引器的签名特别不包括元素类型，也不包括可能为最右侧参数指定的 `params` 修饰符。
- 运算符的签名由运算符名称和每个形式参数的类型组成，按从左到右的顺序考虑。运算符的签名特别不包括结果类型。

签名是类、结构体和接口中成员 *重载* 的启用机制：

- 方法重载允许类、结构体或接口声明多个同名方法，前提是它们的签名在该类、结构体或接口中是唯一的。
- 实例构造函数重载允许类或结构体声明多个实例构造函数，前提是它们的签名在该类或结构体中是唯一的。
- 索引器重载允许类、结构体或接口声明多个索引器，前提是它们的签名在该类、结构体或接口中是唯一的。





## 3.6 签名和重载

> VLADIMIR RESHETNIKOV 索引器签名唯一性要求的一个例外是：如果索引器是接口的显式实现，则其签名仅在该接口的显式实现的索引器范围内检查唯一性：
> 
> class A : Iindexable
> {
>     int Iindexable.this[int x]
>     {
>         get { /* ... */ }
>     }
>     public int this[int x] // Okay
>     {
>         get { /* ... */ }
>     }
> }

- 运算符重载允许类或结构体声明同名的多个运算符，前提是它们的签名在该类或结构体内是唯一的。

虽然 **输出** 和 **引用** 参数修饰符被视为签名的一部分，但在单个类型中声明的成员不能仅通过 **引用** 和 **输出** 在签名上有所不同。如果在同一类型中声明了两个成员，其签名在将两个方法中所有带输出修饰符的参数更改为引用修饰符后将相同，则会发生编译时错误。对于签名匹配的其他目的（例如，隐藏或重写），**引用** 和 **输出** 被视为签名的一部分且互不匹配。（此限制是为了允许 C# 程序轻松翻译为在公共语言基础结构 [CLI] 上运行，后者不提供定义仅在 **引用** 和 **输出** 上有所不同的方法的方式。）

就签名而言，类型 **对象** 和 **动态** 被视为相同。因此，在单个类型中声明的成员不能仅通过 **对象** 和 **动态** 在签名上有所不同。

以下示例显示了一组重载的方法声明及其签名。

```
interface ITest
{
    void F();                    // F()
    void F(int x);               // F(int)
    void F(ref int x);           // F(ref int)
    void F(out int x);           // F(out int)   error
}
```

```
void F(int x, int y); // F(int, int)
int F(string s); // F(string)
int F(int x); // F(int) error
void F(string[] a); // F(string[])
void F(params string[] a); // F(string[]) error
}
```

请注意，任何 ref 和 out 参数修饰符（§10.6.1）都是签名的一部分。因此 F(int) 和 F(ref int) 是独特的签名。但是，F(ref int) 和 F(out int) 不能在同一接口中声明，因为它们的签名仅在 ref 和 out 上有所不同。另请注意，返回类型和 params 修饰符不是签名的一部分，因此不可能仅基于返回类型或 params 修饰符的包含或排除进行重载。因此，上述标识的方法 F(int) 和 F(params string[]) 的声明会导致编译时错误。

## 3.7 作用域

名称的作用域是程序文本中的区域，在该区域内可以无需限定名称即引用由该名称声明的实体。作用域可以嵌套，内部作用域可以重新声明外部作用域中名称的含义（然而，这并未删除 §3.3 施加的限制：在嵌套块中，无法声明与封闭块中的局部变量同名的局部变量）。然后，外部作用域中的名称被认为在内部作用域覆盖的程序文本区域中被隐藏，且只能通过限定名称才能访问外部名称。

- 由未包含在命名空间声明内的命名空间成员声明（§9.5）声明的命名空间成员的作用域是整个程序文本。

- 在完全限定名为 N 的命名空间声明内由命名空间成员声明声明的命名空间成员的作用域，是每个完全限定名为 N 或以 N 加句号开头的命名空间声明的命名空间主体。

- 由外部别名指令定义的名称的作用域延伸至其直接包含的编译单元或命名空间主体中的 using 指令、全局特性和命名空间成员声明。外部别名指令不会向基础声明空间贡献任何新成员。换句话说，外部别名指令不是传递的，而是仅影响其发生所在的编译单元或命名空间主体。

- 由 using 指令（§9.4）定义或导入的名称的作用域延伸至 using 指令发生所在的编译单元或命名空间主体中的命名空间成员声明。using 指令可以在特定的编译单元或命名空间主体中提供零个或多个命名空间或类型名称，但不会向基础声明空间贡献任何新成员。换句话说，using 指令不是传递的，而是仅影响其发生所在的编译单元或命名空间主体。

- 在类声明（§10.1）的类型参数列表上声明的类型参数的作用域是该类声明的类基、类型参数约束子句和类主体。

- 在结构声明（§11.1）的类型参数列表上声明的类型参数的作用域是该结构声明的结构接口、类型参数约束子句和结构主体。

- 在接口声明（§13.1）的类型参数列表上声明的类型参数的作用域是该接口声明的接口基、类型参数约束子句和接口主体。

- 在委托声明（§15.1）的类型参数列表上声明的类型参数的作用域是该委托声明的返回类型、形式参数列表和类型参数约束子句。

- 由类成员声明（§10.1.6）声明的成员的作用域是声明发生所在的类主体。此外，类成员的作用域还扩展到包含在该成员可访问性域（§3.5.2）中的派生类的类主体。

- 由结构成员声明（§11.2）声明的成员的作用域是声明发生所在的结构主体。

- 由枚举成员声明（§14.3）声明的成员的作用域是声明发生所在的枚举主体。

- 在方法声明（§10.6）中声明的参数的作用域是该方法声明的方法主体。

- 在索引器声明（§10.9）中声明的参数的作用域是该索引器声明的访问器声明。

- 在运算符声明（§10.10）中声明的参数的作用域是该运算符声明的块。

- 在构造函数声明（§10.11）中声明的参数的作用域是该构造函数声明的构造函数初始化器和块。

- 在 lambda 表达式（§7.15）中声明的参数的作用域是该 lambda 表达式的 lambda 表达式主体。

- 在匿名方法表达式（§7.15）中声明的参数的作用域是该匿名方法表达式的块。

- 在带标签语句（§8.4）中声明的标签的作用域是声明发生所在的块。

- 在局部变量声明（§8.5.1）中声明的局部变量的作用域是声明发生所在的块。

- 在 switch 语句（§8.7.2）的 switch 块中声明的局部变量的作用域是该 switch 块。

- 在 for 语句（§8.8.3）的 for 初始化器中声明的局部变量的作用域是 for 初始化器、for 条件、for 迭代器和 for 语句包含的语句。

- 在局部常量声明（§8.5.2）中声明的局部常量的作用域是声明发生所在的块。在文本位置早于其常量声明符的位置引用局部常量是编译时错误。

- 作为 foreach 语句、using 语句、lock 语句或查询表达式一部分声明的变量的作用域由给定构造的展开确定。

> > **JESSE LIBERTY** 此列表是可能与可取之间差异的经典、近乎标志性的示例。作用域（如同方法名称以及程序中几乎所有其他内容）应尽可能自揭示且无歧义，但不要过度。

在命名空间、类、结构体或枚举成员的作用域内，可以在成员声明之前的文本位置引用该成员。例如，在

```
class A
{
    void F()
    {
        i = 1;
    }
    int i = 0;
}
```

F 在 i 声明之前引用 i 是有效的。

在局部变量的作用域内，在局部变量的局部变量声明符之前的文本位置引用该局部变量是编译时错误。例如：

```
class A
{
    int i = 0;
}
```



```
void F()
{
	i = 1;    // Error: use precedes declaration
	int i;
	i = 2;
}
void G()
{
	int j = (j = 1); // Valid
}
void H()
{
	int a = 1, b = ++a; // Valid
}
```

在上面的 *F* 方法中，对 *i* 的第一次赋值特指不引用外部作用域中声明的字段。相反，它引用局部变量，并导致编译时错误，因为它在文本上位于变量声明之前。在 *G* 方法中，在 *j* 的声明初始化器中使用 *j* 是有效的，因为该使用不位于 *local-variable-declarator* 之前。在 *H* 方法中，后续的 *local-variable-declarator* 正确引用了在同一 *local-variable-declaration* 中较早的 *local-variable-declarator* 声明的局部变量。

局部变量的作用域规则旨在保证，在表达式上下文中使用的名称在块内的含义始终相同。如果局部变量的作用域仅从其声明延伸到块结束，那么在上面的示例中，第一次赋值将赋给实例变量，第二次赋值将赋给局部变量，如果块中的语句后来被重新排列，可能会导致编译时错误。

块内名称的含义可能因名称使用的上下文而异。在示例中

```
using System;
class A { }
class Test
{
	static void Main()
	{
		string A = "hello, world";
		string s = A;                    // Expression context
		Type t = typeof(A);             // Type context
		Console.WriteLine($"hello, world") // Writes "hello, world"
		Console.WriteLine(t);            // Writes "A"
	}
}
```

名称 A 在表达式上下文中用于引用局部变量 A，在类型上下文中用于引用类 A。

# 3. 基本概念

### 3.7.1 名称隐藏

实体的作用域通常涵盖的程序文本多于实体的声明空间。特别是，实体的作用域可能包含引入新声明空间的声明，这些声明空间包含同名实体。此类声明会导致原始实体变为 *隐藏*。相反，当实体未被隐藏时，则称其为 *可见*。

当作用域通过嵌套重叠以及当作用域通过继承重叠时，会发生名称隐藏。以下各节将描述两种隐藏类型的特征。

> **JESSE LIBERTY** 我认为名称隐藏应始终被视为一个错误，因为它会导致代码极难维护，并且始终可以避免。

#### 3.7.1.1 通过嵌套进行隐藏

通过嵌套进行的名称隐藏可能由于在命名空间中嵌套命名空间或类型、在类或结构中嵌套类型，以及由于参数和局部变量声明而发生。

在示例中

```
class A
{
    int i = 0;
    void F()
    {
        int i = 1;
    }
    void G()
    {
        i = 1;
    }
}
```

在 *F* 方法中，实例变量 *i* 被局部变量 *i* 隐藏，但在 *G* 方法中，*i* 仍引用实例变量。

当内部作用域中的名称隐藏外部作用域中的名称时，它会隐藏该名称的所有重载出现。在示例中

```
class Outer
{
    static void F(int i) { }
    static void F(string s) { }
    class Inner
    {
        void G()
        {
            F(1);                     // Invokes Outer.Inner.F
            F("Hello");              // Error
        }
        static void F(long i) { }
    }
}
```

调用 `F(1)` 会调用 Inner 中声明的 F，因为内部声明隐藏了所有外部 F 的出现。出于同样的原因，调用 `F("Hello")` 会导致编译时错误。

> VLADIMIR RESHETNIKOV 如果嵌套作用域包含与外部作用域成员同名的成员，则外部作用域的成员并不总是被隐藏，原因如下：如果成员被 *调用*，则从集合中移除所有 *不可调用* 成员（参见 §7.3）。
>
> ```
> class A
> {
>     static void Foo() { }
>     class B
>     {
>         const int Foo = 1;
>         void Bar()
>         {
>             Foo(); // Okay
>         }
>     }
> }
> ```

#### 3.7.1.2 通过继承进行隐藏

当类或结构重新声明从基类继承的名称时，会发生通过继承进行的名称隐藏。这种名称隐藏采用以下形式之一：

- 在类或结构中引入的常量、字段、属性、事件或类型会隐藏所有同名的基类成员。
- 在类或结构中引入的方法会隐藏所有同名的非方法基类成员，以及所有具有相同签名（方法名、参数计数、修饰符和类型）的基类方法。
- 在类或结构中引入的索引器会隐藏所有具有相同签名（参数计数和类型）的基类索引器。

控制运算符声明的规则（§10.10）使得派生类无法声明与基类中运算符具有相同签名的运算符。因此，运算符永远不会互相隐藏。

与隐藏外部作用域中的名称不同，隐藏继承作用域中的可访问名称会导致报告警告。在示例中

```
class Base
{
    public void F() { }
}

class Derived : Base
{
    public void F() { }        // Warning: hiding an inherited name
}
```

Derived 中 F 的声明会导致报告警告。隐藏继承的名称特意不是错误，因为这将阻止基类的独立演化。例如，上述情况可能是因为 Base 的后续版本引入了早期版本中不存在的 F 方法。如果上述情况是错误，那么对单独版本的类库中基类所做的任何更改都可能导致派生类变得无效。

隐藏继承名称导致的警告可以通过使用 new 修饰符来消除：

```
class Base
{
    public void F() { }
}

class Derived : Base
{
    new public void F() { }
}
```

new 修饰符表示 Derived 中的 F 是“新的”，并且确实旨在隐藏继承的成员。

新成员的声明仅在新成员的作用域内隐藏继承的成员。

```
class Base
{
    public static void F() { }
}

class Derived : Base
{
    new private static void F() { }   // Hides Base.F in Derived only
}

class MoreDerived : Derived
{
    static void G() { F(); }          // Invokes Base.F
}
```

在上面的示例中，`Derived` 中 `F` 的声明隐藏了从 `Base` 继承的 `F`，但由于 `Derived` 中的新 `F` 具有私有访问权限，其作用域不扩展到 `MoreDerived`。因此，`MoreDerived.G` 中的调用 `F()` 是有效的，并将调用 `Base.F`。

> CHRIS SELLS 如果你发现自己使用 `new` 来隐藏基类上的实例方法，你几乎总是会失望，哪怕只是因为调用者可以简单地强制转换为基类来访问“隐藏”的方法。例如：
>
> ```csharp
> class Base { public void F() { } }
> class Derived : Base { new public void F() { } }
> Derived d = new Derived();
> ((Base)d).F();        // Base.F not so hidden as you would like
> ```
>
> 如果你为派生类中的方法选择一个新名称，你会快乐得多。

### 3.8 命名空间和类型名称

C# 程序中的多个上下文需要指定 `namespace-name` 或 `type-name`。

namespace-name:
    namespace-or-type-name

type-name:
    namespace-or-type-name

namespace-or-type-name:
    identifier type-argument-listopt
    namespace-or-type-name . identifier type-argument-listopt
    qualified-alias-member

namespace-name 是指向命名空间的 namespace-or-type-name。按照下面描述的解析，namespace-name 的 namespace-or-type-name 必须引用命名空间；否则，会发生编译时错误。namespace-name 中不能存在类型参数（§4.4.1）（只有类型可以具有类型参数）。

type-name 是指向类型的 namespace-or-type-name。按照下面描述的解析，type-name 的 namespace-or-type-name 必须引用类型；否则，会发生编译时错误。

如果 namespace-or-type-name 是 qualified-alias-member，则其含义如 §9.7 中所述。否则，namespace-or-type-name 具有以下四种形式之一：

- I
- I<A1, ..., Ak>
- N.I
- N.I<A1, ..., Ak>

其中 I 是单个标识符，N 是 namespace-or-type-name，而 <A1, ..., Ak> 是可选的类型参数列表。当未指定类型参数列表时，将 K 视为零。

namespace-or-type-name 的含义确定如下：

- 如果 namespace-or-type-name 采用 I 形式或 I<A1, ..., Ak> 形式：
  - 如果 K 为零且 namespace-or-type-name 出现在泛型方法声明（§10.6）中，并且该声明包含名为 I 的类型参数（§10.1.3），则 namespace-or-type-name 引用该类型参数。
  - 否则，如果 namespace-or-type-name 出现在类型声明中，则对于每个实例类型 T（§10.3.1），从该类型声明的实例类型开始，继续到每个封闭类或结构声明的实例类型（如果有）：
    - 如果 K 为零且 T 的声明包含名为 I 的类型参数，则 namespace-or-type-name 引用该类型参数。
    - 否则，如果 namespace-or-type-name 出现在类型声明的主体中，并且 T 或其任何基类型包含具有名称 I 和 K 个类型参数的嵌套可访问类型，则 namespace-or-type-name 引用使用给定类型参数构造的该类型。如果存在多个此类类型，则选择在更派生类型中声明的类型。请注意，在确定 namespace-or-type-name 的含义时，会忽略非类型成员（常量、字段、方法、属性、索引器、运算符、实例构造函数、析构函数和静态构造函数）以及具有不同数量类型参数的类型成员。





- 如果前面的步骤均未成功，则对于每个命名空间 N，从 *命名空间或类型名称* 出现所在的命名空间开始，继续处理每个封闭命名空间（如果有），并以全局命名空间结束，将评估以下步骤，直到找到一个实体：

  - 如果 K 为零且 I 是命名空间 N 中的命名空间名称，则：
    - 如果 *命名空间或类型名称* 出现的位置被 N 的命名空间声明封闭，且该命名空间声明包含将名称 I 与命名空间或类型关联的 *外部别名指令* 或 *使用别名指令*，则 *命名空间或类型名称* 是歧义的，并发生编译时错误。
    - 否则，*命名空间或类型名称* 引用 N 中名为 I 的命名空间。
  - 否则，如果 N 包含具有名称 I 和 K 个类型参数的可访问类型，则：
    - 如果 K 为零且 *命名空间或类型名称* 出现的位置被 N 的命名空间声明封闭，且该命名空间声明包含将名称 I 与命名空间或类型关联的 *外部别名指令* 或 *使用别名指令*，则 *命名空间或类型名称* 是歧义的，并发生编译时错误。
    - 否则，*命名空间或类型名称* 引用使用给定类型参数构造的类型。
  - 否则，如果 *命名空间或类型名称* 出现的位置被 N 的命名空间声明封闭：
    - 如果 K 为零且命名空间声明包含将名称 I 与导入的命名空间或类型关联的 *外部别名指令* 或 *使用别名指令*，则 *命名空间或类型名称* 引用该命名空间或类型。
    - 否则，如果命名空间声明的 *使用命名空间指令* 导入的命名空间中恰好包含一个具有名称 I 和 K 个类型参数的类型，则 *命名空间或类型名称* 引用使用给定类型参数构造的该类型。
    - 否则，如果命名空间声明的 *使用命名空间指令* 导入的命名空间中包含多个具有名称 I 和 K 个类型参数的类型，则 *命名空间或类型名称* 是歧义的，并发生错误。
  - 否则，*命名空间或类型名称* 未定义，并发生编译时错误。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_146_0.png)

- 否则，命名空间或类型名称采用 N.I 或 N.I<A1, ..., AN> 的形式，首先将 N 解析为命名空间或类型名称。如果 N 的解析不成功，则发生编译时错误。否则，N.I 或 N.I<A1, ..., AN> 将按以下方式解析：

- 如果 K 为零且 N 引用一个命名空间，且 N 包含名为 I 的嵌套命名空间，则命名空间或类型名称引用该嵌套命名空间。

- 否则，如果 N 引用一个命名空间且 N 包含具有名称 I 和 K 个类型参数的可访问类型，则命名空间或类型名称引用使用给定类型参数构造的该类型。

- 否则，如果 N 引用一个（可能已构造的）类或结构类型，且 N 或其任何基类包含具有名称 I 和 K 个类型参数的嵌套可访问类型，则命名空间或类型名称引用使用给定类型参数构造的该类型。如果存在多个此类类型，则选择在更派生类型中声明的类型。请注意，如果 N.I 的含义是在解析 N 的基类规范的一部分时确定的，则 N 的直接基类被视为 object (§10.1.4.1)。

- 否则，N.I 是无效的命名空间或类型名称，并发生编译时错误。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_147_0.png)

命名空间或类型名称仅在以下情况下允许引用静态类（§10.11.3）：

- 命名空间或类型名称是形式为 T.I 的命名空间或类型名称中的 T，或
- 命名空间或类型名称是形式为 typeof(T) 的 typeof 表达式（§7.5.11）中的 T。

## 3.8 命名空间和类型名称

### 3.8.1 完全限定名称

每个命名空间和类型都有一个 *完全限定名称*，它在所有其他命名空间和类型中唯一地标识该命名空间或类型。命名空间或类型 $N$ 的完全限定名称按以下方式确定：

- 如果 $N$ 是全局命名空间的成员，则其完全限定名称是 $N$。
- 否则，其完全限定名称是 $S.N$，其中 $S$ 是声明 $N$ 的命名空间或类型的完全限定名称。

换句话说，$N$ 的完全限定名称是从全局命名空间开始指向 $N$ 的完整层次标识符路径。由于命名空间或类型的每个成员都必须具有唯一名称，因此命名空间或类型的完全限定名称始终是唯一的。

下面的示例显示了几个命名空间和类型声明，以及它们关联的完全限定名称。

```
class A { } // A
namespace X // X
{
    class B // X.B
    {
        class C { } // X.B.C
    }
    namespace Y // X.Y
    {
        class D { } // X.Y.D
    }
}
namespace X.Y // X.Y
{
    class E { } // X.Y.E
}
```

> **JOSEPH ALBHARI** 如果完全限定名称与部分限定名称或非限定名称（例如嵌套可访问类型）冲突，则后者获胜。使用 `global::` 前缀名称可强制完全限定名称获胜（§9.7）。在人工编写的代码中，此类冲突的可能性很小；然而，在机器生成的代码中，可能性更大。出于此原因，设计工具和 IDE 中的某些代码生成器会在所有完全限定类型名称前发出 `global::` 前缀，以消除任何冲突的可能性。

## 3.9 自动内存管理

C# 采用自动内存管理，使开发人员无需手动分配和释放对象占用的内存。自动内存管理策略由垃圾回收器实现。对象的内存管理生命周期如下：

- 1. 创建对象时，为其分配内存，运行构造函数，并且对象被视为活动对象。

- 2. 如果对象或其任何部分无法通过执行的任何可能延续（除了运行析构函数之外）来访问，则该对象被视为不再使用，并有资格销毁。C# 编译器和垃圾回收器可以选择分析代码，以确定对象的哪些引用将来可能被使用。例如，如果作用域内的局部变量是对象的唯一现有引用，但该局部变量在从过程当前执行点开始的任何可能执行延续中从未被引用，则垃圾回收器可以（但不需要）将对象视为不再使用。

> CHRISTIAN NAGEL 从析构函数中，C# 编译器生成代码以重写基类的 Finalize 方法。重写 Finalize 方法还意味着对象实例化的开销，并使对象在终结运行之前保持更长时间的活动状态。使用 C++/CLI 时，从析构函数生成的代码实现 IDisposable 接口，这与确定性清理更匹配。

> JON SKEET 对象有资格销毁的时间点比你预期的要早。特别是，对象的析构函数可能在另一个线程仍在执行同一对象中的实例方法时运行——只要该实例方法在当前执行点之后的任何可能代码路径中不引用任何实例变量。幸运的是，这种行为仅在带有析构函数的类型中才会引起明显问题，这类类型在 .NET 代码中自 SafeHandle 出现以来相对少见。

- 3. 一旦对象有资格销毁，在某个未指定的稍后时间，将运行对象的析构函数（§10.13）（如果有）。除非通过显式调用重写，否则对象的析构函数只运行一次。





> **CHRISTIAN NAGEL** “析构函数会在某个未指定的稍后时间被调用...”
> 创建析构函数时，通常最好也实现 IDisposable 接口。通过 IDisposable 接口，调用者有机会在对象不再需要时尽早调用清理代码。

> **CHRISTIAN NAGEL** 若要多次调用析构函数，GC.ReRegisterForFinalize 会使对象保持存活并允许析构函数再次被调用。与其采用这种做法，不如考虑更改应用程序架构。

- 4. 一旦对象的析构函数运行完毕，如果该对象或其任何部分无法通过任何可能的执行延续（包括析构函数的运行）来访问，则该对象被视为不可访问，并有资格被回收。

- 5. 最后，在对象有资格被回收后的某个时间点，垃圾回收器会释放与该对象关联的内存。

垃圾回收器维护有关对象使用情况的信息，并利用这些信息做出内存管理决策，例如在内存中定位新创建对象的位置、何时重定位对象，以及对象何时不再使用或不可访问。

与其他假设存在垃圾回收器的语言一样，C# 的设计允许垃圾回收器实施广泛的内存管理策略。例如，C# 不要求在对象有资格时立即运行析构函数或回收对象，也不要求按特定顺序或在特定线程上运行析构函数。

垃圾回收器的行为可以在一定程度上通过 System.GC 类上的静态方法来控制。该类可用于请求执行回收、运行（或不运行）析构函数等。

> **ERIC LIPPERT** 使用这些静态方法来控制垃圾回收器的行为几乎从来都不是个好主意。在生产代码中，垃圾回收器比你的程序更了解何时执行回收是个好时机的可能性很大。
> 在运行时显式调整垃圾回收器行为通常应仅限于诸如为测试目的强制执行回收等用途。

# 3. 基本概念

由于垃圾回收器在决定何时回收对象和运行析构函数方面拥有广泛的裁量权，符合规范的实现可能会产生与以下代码所示不同的输出。该程序

```
using System;
class A
{
    ~A()
    {
        Console.WriteLine("Destruct instance of A");
    }
}
class B
{
    object Ref;
    public B(object o)
    {
        Ref = o;
    }
    ~B()
    {
        Console.WriteLine("Destruct instance of B");
    }
}
class Test
{
    static void Main()
    {
        B b = new B(new A());
        b = null;
        GC.Collect();
        GC.WaitForPendingFinalizers();
    }
}
```

创建类 A 的一个实例和类 B 的一个实例。当变量 b 被赋值为 null 时，这些对象就有资格进行垃圾回收，因为此后任何用户编写的代码都无法访问它们。输出可能是以下之一

```
Destruct Instance of A
Destruct Instance of B
```

或

```
Destruct Instance of B
Destruct Instance of A
```

因为语言对对象垃圾回收的顺序没有任何限制。

### 3.9 自动内存管理

在微妙的情况下，“有资格销毁”和“有资格回收”之间的区别可能很重要。例如：

```
using System;
using System;
class A
{
    ~A() {
        Console.WriteLine("Destruct instance of A");
    }
    public void F() {
        Console.WriteLine("A.F");
        Test.RefA = this;
    }
}
class B
{
    public A Ref;

    ~B() {
        Console.WriteLine("Destruct instance of B");
        Ref.F();
    }
}
class Test
{
    public static A RefA;
    public static B RefB;

    static void Main() {
        RefB = new B();
        RefA = new A();
        RefB.Ref = RefA;
        RefB = null;
        RefA = null;

        // A and B now eligible for destruction
        GC.Collect();
        GC.WaitForPendingFinalizers();

        // B now eligible for collection, but A is not
        if (RefA != null)
            Console.WriteLine("RefA is not null");
    }
}
```

在上述程序中，如果垃圾回收器选择在 B 的析构函数之前运行 A 的析构函数，那么该程序的输出可能是

```
Destruct instance of A
Destruct instance of B
A.F
RefA is not null
```

请注意，尽管 A 的实例未被使用且 A 的析构函数已运行，但仍有可能从另一个析构函数调用 A 的方法（在此例中为 F）。同样请注意，运行析构函数可能导致对象再次从主程序可用。在此例中，B 的析构函数的运行导致先前未被使用的 A 实例通过活动引用 Test.RefA 变得可访问。在调用 WaitForPendingFinalizers 之后，B 的实例有资格被回收，但 A 的实例没有，因为引用 Test.RefA。

为了避免混淆和意外行为，析构函数通常只应对存储在其对象自身字段中的数据执行清理操作，而不应对引用的对象或静态字段执行任何操作。

> **ERIC LIPPERT** 更好的做法是让析构函数仅清理包含表示非托管对象（如操作系统句柄）数据的字段。由于你不知道析构函数将在哪个线程上运行或何时运行，因此析构函数尽可能少地产生副作用尤为重要。
>
> 示例中的 Console.WriteLine 调用显然违反了仅执行清理而不执行其他操作的这一良好建议。此代码仅作为教学辅助工具。真正的生产代码析构函数绝不应尝试执行具有复杂副作用（例如控制台输出）的任何操作。

使用析构函数的替代方案是让类实现 System.IDisposable 接口。这允许对象的客户端确定何时释放对象的资源，通常通过在 using 语句（§8.13）中将对象作为资源来访问。

> **BRAD ABRAMS** 十有八九，使用 GC.Collect() 是个错误。这通常是设计不良、拼凑而成的迹象。垃圾回收器是一种精密调校的仪器，就像保时捷一样。正如你不会拿崭新的保时捷玩保险杠碰撞游戏一样，你通常也应避免干扰垃圾回收器的算法。垃圾回收器的设计旨在适时不显眼地介入并回收最重要的未使用内存。通过 GC.Collect() 调用来“踢”它可能会打破平衡和调校。在采用此解决方案之前，花几分钟时间弄清楚为什么需要它。你是否已处理所有实例？你是否在可能的地方放弃了引用？你是否在正确的位置使用了弱引用？

**KRZYSZTOF CWALINA** 有些人将现代基于 VM 的系统的性能问题归咎于其使用垃圾回收。事实上，现代垃圾回收器非常高效，以至于几乎没有软件本身会存在垃圾回收器性能问题。最大的性能罪魁祸首是应用程序的过度设计，不幸的是，还有许多框架库。

**CHRIS SELLS** 在通常使用 .NET 构建的现代业务系统中，垃圾回收提供了卓越的稳健性。只有在我们开始在实时应用程序（例如游戏，如适用于 Xbox 的 XNA）和 Windows Phone 7 平台上使用托管代码时，仔细考虑垃圾回收器的行为才变得重要。即使在这些情况下，高效的设计更多地关注在抽搐开始之前预先分配资源，而不是直接干预垃圾回收器。

**CHRISTIAN NAGEL** 为了重申 Krzysztof 提出的观点，关于垃圾回收器性能的讨论通常与多年前将 C 代码与汇编代码进行比较，或多年后将 C++ 性能与 C 进行比较时的讨论类似。当然，汇编代码和 C 语言仍有其用武之地，但大多数应用程序对托管运行时感到满意。

**BILL WAGNER** 总的来说，这些说明指出，在析构函数的上下文中，你的常规假设很少有效。成员变量可能已经执行了它们的析构函数。它们在不同线程上被调用，因此线程本地存储可能无效。它们由系统调用，因此你的应用程序不会看到析构函数使用异常报告的错误。析构函数需要以多么防御性的方式编写，无论如何强调都不为过。幸运的是，它们只很少需要。

## 3.10 执行顺序

C# 程序的执行方式使得每个执行线程的副作用在关键执行点得到保留。*副作用*被定义为对 volatile 字段的读取或写入、对非 volatile 变量的写入、对外部资源的写入以及异常的抛出。必须保留这些副作用顺序的关键执行点是对 volatile 字段的引用（§10.5.3）、lock 语句（§8.12）和线程

![](img/1951d9c1189743fdeb88db2cbfdf4aef_154_0.png)





创建和终止。执行环境可以自由更改 C# 程序的执行顺序，但需遵循以下约束：

- 执行线程内保留数据依赖关系。也就是说，每个变量的值都按线程中所有语句按原始程序顺序执行的方式计算。
- 保留初始化顺序规则（§10.5.4 和 §10.5.5）。
- 相对于 volatile 读取和写入，保留副作用的顺序（§10.5.3）。此外，如果执行环境能够推断表达式的值未被使用且不会产生所需的副作用（包括调用方法或访问 volatile 字段所导致的副作用），则无需对表达式的一部分进行求值。当程序执行被异步事件（例如另一个线程抛出的异常）中断时，无法保证可观察的副作用会按原始程序顺序可见。

# 4. 类型

C# 语言的类型分为两大类：值类型和引用类型。值类型和引用类型都可以是泛型类型，泛型类型接受一个或多个类型参数。类型参数可以指定值类型和引用类型。

```
type:
    value-type
    reference-type
    type-parameter
```

第三类类型是指针，仅在非安全代码中可用。此问题将在 §18.2 中进一步讨论。

值类型与引用类型的区别在于，值类型的变量直接包含其数据，而引用类型的变量存储对其数据的引用，后者称为对象。使用引用类型时，两个变量可以引用同一个对象，因此对一个变量的操作可能会影响另一个变量引用的对象。使用值类型时，每个变量都有自己的数据副本，因此对一个变量的操作不会影响另一个变量。

C# 的类型系统是统一的，因此任何类型的值都可以视为对象。C# 中的每个类型直接或间接派生自 object 类类型，而 object 是所有类型的最终基类。引用类型的值只需将其视为 object 类型即可视为对象。值类型的值通过执行装箱和拆箱操作（§4.3）来视为对象。

> ■ 埃里克·利佩特 我们通常不认为接口类型或与类型参数关联的类型本身具有“基类”。本讨论想要表达的是，每个具体对象——无论在编译时如何对待它——在运行时都可以视为 object 的实例。

## 4.1 值类型

值类型要么是 *结构类型*，要么是 *枚举类型*。C# 提供了一组预定义的结构类型，称为 *简单类型*。简单类型通过保留字来标识。

- 值类型：
  - struct-type
  - enum-type

- 结构类型：
  - type-name
  - simple-type
  - nullable-type

- 简单类型：
  - numeric-type
  - bool

- 数值类型：
  - integral-type
  - floating-point-type
  - decimal

- 整型：
  - sbyte
  - byte
  - short
  - ushort
  - int
  - uint
  - long
  - ulong
  - char

- 浮点型：
  - float
  - double

- 可空类型：
  - non-nullable-value-type ?

- 非可空值类型：
  - type

- 枚举类型：
  - type-name

![](img/1951d9c1189743fdeb88db2cbfdf4aef_157_0.png)

与引用类型的变量不同，值类型的变量只有在该值类型是可空类型时才能包含值 **null**。对于每个非可空值类型，都有一个对应的可空值类型，表示同一组值加上值 **null**。

对值类型变量的赋值会创建所赋值的 *副本*。这与对引用类型变量的赋值不同，后者复制的是引用而非引用所标识的对象。

### 4.1.1 System.ValueType 类型

所有值类型都隐式继承自类 `System.ValueType`，而 `System.ValueType` 又继承自类 `object`。没有任何类型可以从值类型派生，因此值类型均隐式密封（§10.1.1.2）。

请注意，`System.ValueType` 本身并不是 *值类型*。相反，它是一个 *类类型*，所有 *值类型* 都自动从中派生。

> **埃里克·利佩特** 这一点经常让初学者感到困惑。我常被问到：“但是，值类型怎么可能从引用类型派生呢？”我认为，这种困惑源于对“*派生自*”含义的误解。派生并不意味着基类在内存中的位布局会出现在派生类的位布局中。相反，它仅仅意味着存在一种机制，使得可以从派生类访问基类的成员。

#### 4.1.2 默认构造函数

所有值类型都隐式声明一个名为 *默认构造函数* 的公共无参实例构造函数。默认构造函数返回一个零初始化的实例，称为值类型的 *默认值*：

- 对于所有 *简单类型*，默认值是由全零位模式生成的值：
  - 对于 `sbyte`、`byte`、`short`、`ushort`、`int`、`uint`、`long` 和 `ulong`，默认值是 `0`。
  - 对于 `char`，默认值是 `\x0000`。
  - 对于 `float`，默认值是 `0.0f`。
  - 对于 `double`，默认值是 `0.0d`。
  - 对于 `decimal`，默认值是 `0.0m`。
  - 对于 `bool`，默认值是 `false`。
- 对于枚举类型 E，默认值是 0，转换为类型 E。
- 对于结构类型，默认值是将所有值类型字段设置为其默认值、所有引用类型字段设置为 null 所生成的值。

> ■ 弗拉基米尔·列舍特尼科夫 显然，此处的“所有字段”仅指实例字段（而非静态字段）。它还包括字段类似的实例事件（如果存在的话）。

- 对于可空类型，默认值是 HasValue 属性为 false 且 Value 属性未定义的实例。默认值也称为可空类型的 null 值。

与其他任何实例构造函数一样，值类型的默认构造函数通过 new 运算符调用。出于效率考虑，此要求并非旨在实际让实现生成构造函数调用。在下面的示例中，变量 i 和 j 均初始化为零。

```
class A
{
    void F() {
        int i = 0;
        int j = new int();
    }
}
```

由于每个值类型都隐式拥有一个公共无参实例构造函数，因此结构类型不能包含无参构造函数的显式声明。不过，结构类型可以声明带参数的实例构造函数（§11.3.8）。

> ■ 埃里克·利佩特 获取类型默认值的另一种好方法是使用 default(type) 表达式。

> ■ 乔恩·斯基特 这是 C# 语言与底层平台可能存在不同看法的一个示例。如果你向 .NET 平台询问值类型的构造函数，通常找不到无参构造函数。相反，.NET 有一个特定指令用于初始化值类型的默认值。通常这些小的阻抗失配对开发人员没有影响，但了解它们是可能的——并且它们不代表任何规范存在故障——这很好。

#### 4.1.3 结构类型

结构类型是一种可以声明常量、字段、方法、属性、索引器、运算符、实例构造函数、静态构造函数和嵌套类型的值类型。结构类型的声明在 §11.1 中有所描述。

#### 4.1.4 简单类型

C# 提供了一组预定义的结构类型，称为 *简单类型*。简单类型通过保留字来标识，但这些保留字只是 *System* 命名空间中预定义结构类型的别名，如下表所示。

| 保留字 | 别名类型 |
|---|---|
| sbyte | System.SByte |
| byte | System.Byte |
| short | System.Int16 |
| ushort | System.UInt16 |
| int | System.Int32 |
| uint | System.UInt32 |
| long | System.Int64 |
| ulong | System.UInt64 |
| char | System.Char |
| float | System.Single |
| double | System.Double |
| bool | System.Boolean |
| decimal | System.Decimal |

由于简单类型是结构类型的别名，因此每个简单类型都有成员。例如，*int* 拥有在 *System.Int32* 中声明的成员以及从 *System.Object* 继承的成员，以下语句是允许的：

```
 int i = int.MaxValue;      // System.Int32.MaxValue constant
 string s = i.ToString();   // System.Int32.ToString() instance method
 string t = 123.ToString(); // System.Int32.ToString() instance method
```





# 4. 类型

简单类型与其他结构体类型不同之处在于它们允许某些额外操作：

- 大多数简单类型允许通过编写 `literals`（§2.4.4）来创建值。例如，123 是类型 `int` 的字面量，`'a'` 是类型 `char` 的字面量。C# 一般不提供结构体类型的字面量，其他结构体类型的非默认值最终总是通过这些结构体类型的实例构造函数来创建。

> **ERIC LIPPERT** 短语“most simple types”中的“most”指的是，某些简单类型（例如 `short`）没有字面量形式。实际上，任何足够小以适应 `short` 的整数字面量在作为 `short` 使用时都会被隐式转换为 `short`，因此从这个意义上说，所有简单类型都有字面量值。
>
> 某些简单类型有少量没有字面量形式的可能值。例如，浮点类型的 NaN（非数字）值没有字面量形式。

- 当表达式的操作数全部为简单类型常量时，编译器可以在编译时对表达式求值。这样的表达式称为 `constant-expression`（§7.19）。涉及其他结构体类型定义的运算符的表达式不被视为常量表达式。

> **VLADIMIR RESHETNIKOV** 这不仅仅是“可能”：编译器总是会在编译时完全求值 `constant-expressions`。

- 通过 `const` 声明，可以声明简单类型的常量（§10.4）。不能拥有其他结构体类型的常量，但 `static readonly` 字段提供了类似的效果。

- 涉及简单类型的转换可以参与其他结构体类型定义的转换运算符的求值，但用户定义的转换运算符永远不能参与另一个用户定义运算符的求值（§6.4.3）。

> **JOSEPH ALBAHARI** 简单类型还提供了一种机制，使编译器能够利用 IL（最终是处理器）对整数和浮点值计算的直接支持。该方案允许具有处理器支持的简单类型（通常是 `float`、`double` 和整数类型）上的算术运算以原生速度运行。

## 4.1.5 整数类型

C# 支持九种整数类型：`sbyte`、`byte`、`short`、`ushort`、`int`、`uint`、`long`、`ulong` 和 `char`。整数类型具有以下大小和值范围：

- `sbyte` 类型表示有符号 8 位整数，值范围在 –128 到 127 之间。
- `byte` 类型表示无符号 8 位整数，值范围在 0 到 255 之间。
- `short` 类型表示有符号 16 位整数，值范围在 –32768 到 32767 之间。
- `ushort` 类型表示无符号 16 位整数，值范围在 0 到 65535 之间。
- `int` 类型表示有符号 32 位整数，值范围在 –2147483648 到 2147483647 之间。
- `uint` 类型表示无符号 32 位整数，值范围在 0 到 4294967295 之间。
- `long` 类型表示有符号 64 位整数，值范围在 –9223372036854775808 到 9223372036854775807 之间。
- `ulong` 类型表示无符号 64 位整数，值范围在 0 到 18446744073709551615 之间。
- `char` 类型表示无符号 16 位整数，值范围在 0 到 65535 之间。`char` 类型的可能值集合对应于 Unicode 字符集。尽管 `char` 与 `ushort` 具有相同的表示形式，但一种类型允许的操作并不全部在另一种类型上允许。

> **JESSE LIBERTY** 我必须承认，鉴于现代 PC 的强大性能，以及程序员时间相对于内存成本的更高代价，我倾向于对几乎任何整数（非小数）值使用 `int`，对任何小数值使用 `double`。其余的我基本上都忽略不计。

整数类型的一元和二元运算符始终以有符号 32 位精度、无符号 32 位精度、有符号 64 位精度或无符号 64 位精度进行操作：

- 对于一元 + 和 – 运算符，操作数将转换为类型 T，其中 T 是 `int`、`uint`、`long` 和 `ulong` 中第一个能够完全表示操作数所有可能值的类型。然后使用类型 T 的精度执行操作，结果的类型为 T。
- 对于一元 – 运算符，操作数将转换为类型 T，其中 T 是 `int` 和 `long` 中第一个能够完全表示操作数所有可能值的类型。然后使用类型 T 的精度执行操作，结果的类型为 T。一元 - 运算符不能应用于类型 `ulong` 的操作数。
- 对于二元 *、-、*、/、%、&、^、|、==、!=、>、<、>= 和 <= 运算符，操作数将转换为类型 T，其中 T 是 `int`、`uint`、`long` 和 `ulong` 中第一个能够完全表示两个操作数所有可能值的类型。然后使用类型 T 的精度执行操作，结果的类型为 T（关系运算符则为 bool）。二元运算符不允许一个操作数为类型 `long` 而另一个为类型 `ulong`。
- 对于二元 << 和 >> 运算符，左操作数将转换为类型 T，其中 T 是 `int`、`uint`、`long` 和 `ulong` 中第一个能够完全表示该操作数所有可能值的类型。然后使用类型 T 的精度执行操作，结果的类型为 T。

`char` 类型被归类为整数类型，但它与其他整数类型在两个方面有所不同：

- 不存在从其他类型到 `char` 类型的隐式转换。特别是，尽管 `sbyte`、`byte` 和 `ushort` 类型的值范围可以使用 `char` 类型完全表示，但从 `sbyte`、`byte` 或 `ushort` 到 `char` 不存在隐式转换。
- `char` 类型的常量必须写为字符字面量，或作为整数字面量配合转换为类型 `char`。例如，(char)10 与 '\x000a' 相同。

`checked` 和 `unchecked` 运算符及语句用于控制整数类型算术运算和转换的溢出检查（§7.6.12）。在检查上下文中，溢出会产生编译时错误或导致抛出 System.OverflowException。在未检查上下文中，溢出被忽略，任何不适合目标类型的高位都会被丢弃。

## 4.1.6 浮点类型

C# 支持两种浮点类型：`float` 和 `double`。`float` 和 `double` 类型使用 32 位单精度和 64 位双精度 IEEE 754 格式表示，提供以下值集合：

- 正零和负零。在大多数情况下，正零和负零都表现为简单值零，但某些操作会区分这两者（§7.8.2）。

> **VLADIMIR RESHETNIKOV** 请注意，值类型中 Equals 方法的默认实现在某些情况下可以使用按位比较来提高性能。如果你的值类型的两个实例在其字段中分别包含正零和负零，它们可能比较为不相等。你可以重写 Equals 方法以更改默认行为。

```
using System;
struct S
{
    double X;
    static void Main()
    {
        var a = new S (X = 0.0);
        var b = new S (X = -0.0);
        Console.WriteLine(a.Equals(b.X)); // True
        Console.WriteLine(a.Equals(b)); // False
    }
}
```

> **PETER SESTOFT** 对负零的部分困惑可能源于当前的 C# 实现以相同方式打印正零和负零，即 0.0，且似乎没有任何格式参数组合能影响该显示。尽管这可能出于最好的意图，但这很不幸。要揭示负零，你必须使用类似这样的奇怪代码，它之所以有效是因为 1/(-0.0) = -Infinity < 0：

```
public static string DoubleToString(double d) {
    if (d == 0.0 && 1/d < 0.0)
        return "-0.0";
    else
        return d.ToString();
}
```

- 正无穷和负无穷。无穷由诸如将非零数除以零等操作产生。例如，1.0 / 0.0 产生正无穷，-1.0 / 0.0 产生负无穷。
- 非数字值，通常缩写为 NaN。NaN 由无效的浮点运算产生，例如将零除以零。

> **PETER SESTOFT** 存在大量不同的 NaN，每个都有不同的“负载”。请参阅 §7.8.1 上的注释。





# 4. 类型

形式为 $s \times m \times 2^\epsilon$ 的非零值的有限集，其中 $s$ 为 1 或 $-1$，且 $m$ 和 $\epsilon$ 由特定的浮点类型确定：对于 `float`，$0 < m < 2^{24}$ 且 $-149 \leq \epsilon \leq 104$；对于 `double`，$0 < m < 2^{53}$ 且 $-1075 \leq \epsilon \leq 970$。非规格化浮点数被视为有效的非零值。

`float` 类型可以表示大约 $1.5 \times 10^{-45}$ 到 $3.4 \times 10^{38}$ 范围内的值，精度为 7 位数字。

`double` 类型可以表示大约 $5.0 \times 10^{-324}$ 到 $1.7 \times 10^{308}$ 范围内的值，精度为 15 或 16 位数字。

如果二元运算符的一个操作数是浮点类型，则另一个操作数必须是整型或浮点类型，运算按如下方式求值：

- 如果一个操作数是整型，则将该操作数转换为另一个操作数的浮点类型。
- 然后，如果任一操作数是 `double` 类型，则将另一个操作数转换为 `double`，使用至少 `double` 范围和精度执行运算，结果类型为 `double`（关系运算符则为 `bool`）。
- 否则，使用至少 `float` 范围和精度执行运算，结果类型为 `float`（关系运算符则为 `bool`）。

浮点运算符（包括赋值运算符）永远不会产生异常。相反，在异常情况下，浮点运算会产生零、无穷大或 NaN，如下所述：

- 如果浮点运算的结果对于目标格式来说太小，则运算结果变为正零或负零。
- 如果浮点运算的结果对于目标格式来说太大，则运算结果变为正无穷大或负无穷大。
- 如果浮点运算无效，则运算结果变为 NaN。
- 如果浮点运算的一个或两个操作数是 NaN，则运算结果变为 NaN。

浮点运算可能以高于运算结果类型的精度执行。例如，某些硬件架构支持比 `double` 类型具有更大范围和精度的“扩展”或“长双精度”浮点类型，并隐式使用这种更高精度类型执行所有浮点运算。只有以过高的性能代价，才能使此类硬件架构以 *较低* 精度执行浮点运算。与其要求实现同时牺牲性能和精度，不如 C# 允许对所有浮点运算使用更高精度类型。除了提供更精确的结果外，这很少有任何可测量的影响。但是，在形式为 x * y / z 的表达式中，如果乘法产生的结果超出 double 范围，但随后的除法将临时结果带回 double 范围，那么在更高范围格式中求值该表达式可能会产生有限结果，而不是无穷大。

> **约瑟夫·阿尔巴哈里** NaN 有时用于表示特殊值。在 Microsoft 的 Windows Presentation Foundation 中，double.NaN 表示值为“自动”的度量。表示此类值的另一种方法是使用可空类型；还有一种方法是使用包装数值类型并添加另一个字段的自定义结构。

### 4.1.7 decimal 类型

decimal 类型是一种 128 位数据类型，适用于财务和货币计算。decimal 类型可以表示 1.0 × 10⁻²⁸ 到大约 7.9 × 10²⁸ 范围内的值，具有 28 或 29 位有效数字。

decimal 类型的值的有限集形式为 (−1)ˢ × c × 10⁻ˣ，其中符号 s 为 0 或 1，系数 c 由 0 ≤ c < 2⁹⁶ 给出，且标度 s 满足 0 ≤ s ≤ 28。decimal 类型不支持带符号的零、无穷大或 NaN。decimal 表示为由 10 的幂缩放的 96 位整数。对于绝对值小于 1.0m 的 decimal，值精确到小数点后第 28 位，但不再更精确。对于绝对值大于或等于 1.0m 的 decimal，值精确到 28 或 29 位数字。与 float 和 double 数据类型不同，0.1 等 decimal 分数可以在 decimal 表示中精确表示。在 float 和 double 表示中，此类数字通常是无限分数，使得这些表示更容易出现舍入误差。

> **彼得·塞斯托夫** IEEE 754-2008 标准描述了一种名为 decimal128 的十进制浮点类型。它与这里描述的 decimal 类型类似，但在相同的 128 位内包含了更多功能。它具有 34 位有效十进制数字，范围从 10⁻⁶¹⁴³ 到 10⁶¹⁴⁴，并支持 NaN。它由 IBM UK 的 Mike Cowlishaw 设计。由于它在各方面都扩展了当前的 decimal，因此 C# 在未来某个版本中切换到 IEEE decimal128 似乎是可行的。

如果二元运算符的一个操作数是 decimal 类型，则另一个操作数必须是整型或 decimal 类型。如果存在整型操作数，则在执行运算前将其转换为 decimal。

# 4. 类型

> **比尔·瓦格纳** 不能混合使用 `decimal` 和浮点类型（`float`、`double`）。存在这条规则是因为在这些类型之间混合计算会丢失精度。混合使用 `decimal` 和浮点类型时，必须应用显式转换。

对 decimal 类型值执行运算的结果，相当于先计算精确结果（按每个运算符定义保留标度），然后四舍五入以适应表示。结果会四舍五入到最接近的可表示值，当结果与两个可表示值等距时，则取最低有效数字位为偶数的值（这称为“银行家舍入法”）。零结果的符号始终为 0，标度始终为 0。

> **埃里克·利佩特** 这种方法有一个吸引人的特性：与在两种可能性出现“平局”时始终向下或向上舍入的方法相比，它通常引入的偏差更少。
>
> 奇怪的是，尽管有这个绰号，但几乎没有证据表明这种舍入方法在银行业曾广泛使用。

如果 `decimal` 算术运算产生的绝对值小于或等于 $5 \times 10^{-29}$ 的值，则运算结果变为零。如果 `decimal` 算术运算产生的结果对于 `decimal` 格式来说太大，则会抛出 `System.OverflowException`。

`decimal` 类型的精度高于浮点类型，但范围更小。因此，从浮点类型转换为 `decimal` 可能会产生溢出异常，而从 `decimal` 转换为浮点类型可能会导致精度丢失。出于这些原因，浮点类型和 `decimal` 之间不存在隐式转换，没有显式转换，就不可能在同一表达式中混合使用浮点和 `decimal` 操作数。

> **埃里克·利佩特** C# 不支持 Visual Basic 6 和其他基于 OLE 自动化的编程语言用户熟悉的 `Currency` 数据类型。因为 `decimal` 的范围和精度都高于 `Currency`，所以用 `Currency` 能做的任何事情，用 `decimal` 同样可以做好。

### 4.1.8 bool 类型

### 4.1 值类型

bool 与其他类型之间不存在标准转换。特别是，bool 类型与整型是不同且独立的；bool 值不能代替整型值，反之亦然。

在 C 和 C++ 语言中，零整型或浮点值，或空指针，可以转换为布尔值 false，而非零整型或浮点值，或非空指针，可以转换为布尔值 true。在 C# 中，此类转换通过显式将整型或浮点值与零进行比较，或显式将对象引用与 null 进行比较来完成。

> **克里斯·塞尔斯** 非 bool 无法转换为 bool 这一问题，最常在比较 null 时让我吃亏。例如：
>
> ```
> object obj = null;
> if ( obj ) { ... }        // Okay in C/C++, error in C#
> if ( obj != null ) { ... }  // Okay in C/C++/C#
> ```

### 4.1.9 枚举类型

枚举类型是带有命名常量的不同类型。每个枚举类型都有一个基础类型，必须是 byte、sbyte、short、ushort、int、uint、long 或 ulong。枚举类型的值集与基础类型的值集相同。枚举类型的值不限于命名常量的值。枚举类型通过枚举声明定义（§4.1）。

> **埃里克·利佩特** 这是一个重要点：没有什么能阻止你将不在枚举类型中的值放入该类型的变量中。不要依赖语言或运行时环境来验证枚举类型的实例在你预期的范围内。

> **弗拉基米尔·列舍特尼科夫** CLR 还支持 char 作为枚举的基础类型。如果你在应用程序中碰巧引用包含此类类型的程序集，C# 编译器将不会将此类型识别为枚举，并且不会允许你（例如）将其与整型相互转换。

### 4.1.10 可空类型

可空类型可以表示其基础类型的所有值，外加一个额外的 null 值。可空类型写作 T?，其中 T 是基础类型。此语法是 System.Nullable<T> 的简写，两种形式可以互换使用。





反之，*非可空值类型*是指除 System.Nullable<T> 及其简写 T?（针对任意 T）之外的任何值类型，加上任何被约束为非可空值类型的类型参数（即，任何带有 struct 约束的类型参数）。System.Nullable<T> 类型为 T 指定了值类型约束（§10.1.5），这意味着可空值类型的基础类型可以是任何非可空值类型。可空类型的基础类型不能是可空类型或引用类型。例如，int?? 和 string? 是无效类型。

可空类型 T? 的实例具有两个公共只读属性：

- 类型为 bool 的 HasValue 属性
- 类型为 T 的 Value 属性

HasValue 为 true 的实例称为非空。非空实例包含一个已知值，Value 返回该值。

HasValue 为 false 的实例称为空。空实例具有未定义的值。尝试读取空实例的 Value 会导致抛出 System.InvalidOperationException。访问可空实例的 Value 属性的过程称为 *解包*。

除了默认构造函数之外，每个可空类型 T? 都有一个接受类型为 T 的单个参数的公共构造函数。给定类型为 T 的值 x，形式为

```
new T?(x)
```

的构造函数调用将创建 Value 属性为 x 的 T? 的非空实例。为给定值创建可空类型非空实例的过程称为 *包装*。

从 null 字面量到 T?（§6.1.5）以及从 T 到 T?（§6.1.4）存在隐式转换。

## 4.2 引用类型

引用类型是类类型、接口类型、数组类型或委托类型。

```
reference-type:
    class-type
    interface-type
    array-type
    delegate-type
```

```
class-type:
  type-name
  object
  dynamic
  string

interface-type:
  type-name

array-type:
  non-array-type rank-specifiers

non-array-type:
  type

rank-specifiers:
  rank-specifier
  rank-specifiers rank-specifier

rank-specifier:
  [ dim-separators_opt ]

dim-separators:
  ,
  dim-separators ,

delegate-type:
  type-name
```

引用类型值是对类型 *实例* 的引用，后者称为 *对象*。特殊值 null 与所有引用类型兼容，并指示不存在实例。

### 4.2.1 类类型

类类型定义了一种包含数据成员（常量和字段）、函数成员（方法、属性、事件、索引器、运算符、实例构造函数、析构函数和静态构造函数）以及嵌套类型的数据结构。类类型支持继承，这是一种机制，派生类可以通过该机制扩展和特化基类。类类型的实例是使用 *对象创建表达式*（§7.6.10.1）创建的。

类类型在 §10 中有所描述。

某些预定义的类类型在 C# 语言中具有特殊含义，如下表所示。

| 类类型 | 说明 |
| :--- | :--- |
| System.Object | 所有其他类型的最终基类。（参见 §4.2.2。） |
| System.String | C# 语言的字符串类型。（参见 §4.2.3。） |
| System.ValueType | 所有值类型的基类。（参见 §4.11.1。） |
| System.Enum | 所有枚举类型的基类。（参见 §14。） |
| System.Array | 所有数组类型的基类。（参见 §12。） |
| System.Delegate | 所有委托类型的基类。（参见 §15。） |
| System.Exception | 所有异常类型的基类。（参见 §16。） |

### 4.2.2 object 类型

object 类类型是所有其他类型的最终基类。C# 中的每种类型都直接或间接地从 object 类类型派生。

关键字 object 只是预定义类 System.Object 的别名。

### 4.2.3 dynamic 类型

dynamic 类型与 object 类似，可以引用任何对象。当运算符应用于 dynamic 类型的表达式时，其解析将被推迟到程序运行时。因此，如果运算符无法合法地应用于引用的对象，编译期间不会报错。相反，当运算符在运行时解析失败时，将抛出异常。

dynamic 类型在 §4.7 中有进一步描述，动态绑定在 §7.2.2 中有所描述。

### 4.2.4 string 类型

string 类型是一个直接从 object 继承的密封类类型。string 类的实例表示 Unicode 字符串。

string 类型的值可以写成字符串字面量（§2.4.4.5）。

关键字 string 只是预定义类 System.String 的别名。

### 4.2.5 接口类型

接口定义了一个协议。实现接口的类或结构体必须遵守其协议。接口可以从多个基接口继承，类或结构体可以实现多个接口。

接口类型在 §13 中有所描述。

### 4.2.6 数组类型

数组是一种包含零个或多个变量的数据结构，这些变量通过计算的索引进行访问。数组中包含的变量（也称为数组的元素）都属于同一类型，该类型称为数组的元素类型。

数组类型在 §12 中有所描述。

### 4.2.7 委托类型

委托是一种引用一个或多个方法的数据结构。对于实例方法，它还引用其对应的对象实例。

委托在 C 或 C++ 中最接近的等价物是函数指针，但与只能引用静态函数的函数指针不同，委托可以引用静态方法和实例方法。在后一种情况下，委托不仅存储方法入口点的引用，还存储用于调用该方法的对象实例的引用。

委托类型在 §15 中有所描述。

> CHRIS SELLS 虽然 C++ 可以通过成员函数指针引用实例成员函数，但要做到这一点非常困难，以至于该功能几乎可以说是非法的！

## 4.3 装箱和拆箱

装箱和拆箱的概念是 C# 类型系统的核心。它通过允许将任何值类型的值转换为 object 类型及其反过来，在值类型和引用类型之间提供了一座桥梁。装箱和拆箱使得对类型系统的统一视图成为可能，其中任何类型的值最终都可以被视为对象。

> ■ JOSEPH ALBAHARI 在 C# 2.0 之前，装箱和拆箱是编写通用集合（如列表、栈或队列）的主要手段。自引入 C# 2.0 以来，泛型在这些情况下提供了一种替代方案，从而带来更好的静态类型安全性和性能。装箱/拆箱必然带来少量性能开销，因为这涉及值的复制、间接处理以及在堆上分配内存。

> ■ JESSE LIBERTY 我还要进一步说，引入泛型在所有实际目的上已将装箱和拆箱从核心关注点移至边缘关注点，只有在将值类型作为 out 或 ref 参数传递时才感兴趣。

> ■ CHRISTIAN NAGEL 通常与装箱和拆箱相关的微小性能开销在遍历大型集合时可能变得巨大。泛型集合类有助于解决此问题。

### 4.3.1 装箱转换

装箱转换允许值类型隐式转换为引用类型。存在以下装箱转换：

- 从任何值类型到 object 类型。
- 从任何值类型到 System.ValueType 类型。
- 从任何非可空值类型到该值类型实现的任何接口类型。
- 从任何可空类型到该可空类型基础类型实现的任何接口类型。

> ■ VLADIMIR RESHETNIKOV 可空类型并不实现其基础类型的接口；它只是可以转换为这些接口。在某些上下文中（例如，检查泛型约束时）这一区别很重要。

- 从任何枚举类型到 System.Enum 类型。
- 从具有基础枚举类型的任何可空类型到 System.Enum 类型。





> **BILL WAGNER** 此处选用“转换”一词，旨在说明在这些情况下出现的行为。你并不是将同一存储重新解释为另一种类型；你是在转换它。也就是说，你是在检查不同的存储，而不是通过两种不同的变量类型来查看同一存储。

请注意，如果从类型参数的隐式转换在运行时最终将值类型转换为引用类型，则该转换将作为装箱转换执行（§6.1.10）。

对*非可空值类型*值进行装箱包括分配一个对象实例并将*非可空值类型*值复制到该实例中。

对*可空类型*值进行装箱，如果该值为 null（HasValue 为 false），则生成 null 引用；否则，生成解包并装箱基础值的结果。

对*非可空值类型*值进行装箱的实际过程，最好通过想象存在一个泛型*装箱类*来解释，其行为仿佛声明如下：

```csharp
sealed class Box<T> : System.ValueType
{
	T value;

	public Box(T t) {
		value = t;
	}
}
```

现在，对类型 T 的值 v 进行装箱包括执行表达式 `new Box<T>(v)` 并将生成的实例作为 object 类型的值返回。因此，下面的语句

```csharp
int i = 123;
object box = i;
```

在概念上对应于

```csharp
int i = 123;
object box = new Box<int>(i);
```

像上面这样的装箱类 `Box<T>` 实际上并不存在，装箱值的动态类型也不是类类型。相反，类型 T 的装箱值的动态类型为 T，使用 is 运算符的动态类型检查可以直接引用类型 T。例如，

```csharp
int i = 123;
object box = i;
if (box is int) {
	Console.WriteLine("Box contains an int");
}
```

将在控制台上输出字符串“Box contains an int”。

# 4. 类型

装箱转换意味着对被装箱的值*制作副本*。这与将*引用类型*转换为类型 *object* 不同，在后者中，该值继续引用同一实例，并简单地被视为较少派生的类型 object。例如，给定如下声明

```csharp
struct Point
{
    public int x, y;
    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
}
```

下面的语句

```csharp
Point p = new Point(10, 10);
object box = p;
p.x = 20;
Console.Write(((Point)box).x);
```

将在控制台上输出值 10，因为在将 p 赋给 box 时发生的隐式装箱操作会导致 p 的值被复制。如果 Point 被声明为类而不是结构，则将输出值 20，因为 p 和 box 将引用同一实例。

> **ERIC LIPPERT** 这就是为什么将结构体设为不可变是良好做法的原因之一。如果结构体不可变，那么装箱会制作副本这一事实就无关紧要了：两个副本将永远相同。

### 4.3.2 拆箱转换

拆箱转换允许将*引用类型*显式转换为*值类型*。存在以下拆箱转换：

- 从类型 *object* 到任何 *值类型*。
- 从类型 System.*ValueType* 到任何 *值类型*。
- 从任何 *接口类型* 到实现该 *接口类型* 的任何 *非可空值类型*。
- 从任何 *接口类型* 到其基础类型实现该 *接口类型* 的任何 *可空类型*。
- 从类型 System.*Enum* 到任何 *枚举类型*。
- 从类型 System.*Enum* 到具有基础 *枚举类型* 的任何 *可空类型*。

### 4.3 装箱和拆箱

> **BILL WAGNER** 与装箱一样，拆箱也涉及转换。如果你对结构体进行装箱然后再拆箱，可能会产生三个不同的存储位置。你绝对不会有三个变量检查同一存储。

请注意，如果对类型参数的显式转换在运行时最终将引用类型转换为值类型，则该转换将作为拆箱转换执行（§6.2.6）。

对*非可空值类型*的拆箱操作首先检查对象实例是否为给定*非可空值类型*的装箱值，然后将值从实例中复制出来。

> **ERIC LIPPERT** 虽然将未装箱的 `int` 转换为未装箱的 `double` 是合法的，但将装箱的 `int` 转换为未装箱的 `double` 是不合法的——只能转换为未装箱的 `int`。存在此限制是因为拆箱指令则需要知道通常由编译器处理的所有类型转换规则。如果你需要在运行时进行此类转换，请使用 `Convert` 类而不是拆箱强制转换。

拆箱到*可空类型*时，如果源操作数为 `null`，则生成该*可空类型*的 `null` 值；否则，生成将对象实例拆箱到*可空类型*基础类型后的包装结果。

引用上一节中描述的虚构装箱类，将对象 box 拆箱转换为*值类型* T 包括执行表达式 `((Box<T>)box).value`。因此，下面的语句

```csharp
object box = 123;
int i = (int)box;
```

在概念上对应于

```csharp
object box = new Box<int>(123);
int i = ((Box<int>)box).value;
```

要使针对给定*非可空值类型*的拆箱转换在运行时成功，源操作数的值必须是对该*非可空值类型*装箱值的引用。如果源操作数为 `null`，则会引发 `System.NullReferenceException`。如果源操作数是对不兼容对象的引用，则会引发 `System.InvalidCastException`。

> JON SKEET 某些拆箱转换不受 C# 规范保证可行，但在 CLI 规范下是合法的。例如，先前给出的描述排除了从枚举值到其基础类型以及反之的拆箱：
> ```
> object o = System.DayOfWeek.Sunday;
> int i = (int) o;
> ```
> 此转换在 .NET 中会成功，但在不同的 C# 实现上则不保证会成功。

要使针对给定*可空类型*的拆箱转换在运行时成功，源操作数的值必须是 `null` 或对*可空类型*基础*非可空值类型*装箱值的引用。如果源操作数是对不兼容对象的引用，则会引发 `System.InvalidCastException`。

> CHRIS SELLS 装箱和拆箱的设计使得你几乎永远不需要去思考它们，除非你试图减少内存使用（在这种情况下，分析工具是你的好帮手！）。但是，如果你看到调用方处似乎未正确设置值的 `out` 或 `ref` 值，请怀疑是装箱所致。

### 4.4 构造类型

泛型类型声明本身表示一个*未绑定泛型类型*，它作为“蓝图”通过应用*类型参数*来形成许多不同的类型。类型参数写在尖括号（< 和 >）内，紧跟在泛型类型名称之后。包含至少一个类型参数的类型称为*构造类型*。构造类型可以在语言中大多数可以出现类型名称的地方使用。未绑定泛型类型只能在 *type-of-expression* (§7.6.11) 中使用。

构造类型还可以在表达式中用作简单名称（§7.6.2）或在访问成员时使用（§7.6.4）。

在求值 *namespace-or-type-name* 时，只会考虑具有正确数量类型参数的泛型类型。因此，可以使用相同的标识符来标识不同的类型，只要这些类型的类型参数数量不同。在同一程序中混合使用泛型类和非泛型类时，这很有用：

```csharp
namespace Widgets
{
    class Queue {...}
    class Queue<TElement> {...}
}

namespace MyApplication
{
    using Widgets;
    class X
    {
        Queue q1;               // Nongeneric Widgets.Queue
        Queue<int> q2;          // Generic Widgets.Queue
    }
}
```

*type-name* 可能标识一个构造类型，即使它没有直接指定类型参数。当类型嵌套在泛型类声明中，并且包含声明的实例类型被隐式用于名称查找时，就会发生这种情况（§10.3.8.6）：

```csharp
class Outer<T>
{
    public class Inner {...}
    public Inner i;            // Type of i is Outer<T>.Inner
}
```

在*非安全*代码中，构造类型不能用作*非托管类型*（§18.2）。

### 4.4.1 类型参数

类型参数列表中的每个参数只是一个*类型*。

```
*type-argument-list*:
    < *type-arguments* >

*type-arguments*:
    *type-argument*
    *type-arguments* , *type-argument*

*type-argument*:
    *type*
```

在*非安全*代码（§18）中，*类型参数* 不能是指针类型。每个类型参数必须满足相应类型参数上的任何约束（§10.1.5）。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_178_0.png)





### 4.4.2 开放类型和封闭类型

所有类型都可分为*开放类型*或*封闭类型*。开放类型是涉及类型参数的类型。更具体地说：

- 类型参数定义开放类型。
- 数组类型当且仅当其元素类型是开放类型时才是开放类型。
- 构造类型当且仅当其一个或多个类型实参是开放类型时才是开放类型。构造嵌套类型当且仅当其一个或多个类型实参或其包含类型的类型实参是开放类型时才是开放类型。

封闭类型是非开放类型的类型。

在运行时，泛型类型声明中的所有代码都在通过向泛型声明应用类型实参而创建的封闭构造类型的上下文中执行。泛型类型中的每个类型参数都绑定到特定的运行时类型。所有语句和表达式的运行时处理始终使用封闭类型，开放类型仅在编译时处理期间出现。

每个封闭构造类型都有自己的一组静态变量，这些变量不与任何其他封闭构造类型共享。由于开放类型在运行时不存在，因此没有与开放类型关联的静态变量。如果两个封闭构造类型是从相同的无绑定泛型类型构造的，并且它们的相应类型实参是相同的类型，则它们是相同的类型。

### 4.4.3 绑定类型和无绑定类型

术语*无绑定类型*指非泛型类型或无绑定泛型类型。术语*绑定类型*指非泛型类型或构造类型。

> ■ ERIC LIPPERT 是的，非泛型类型被视为*既是绑定的也是无绑定的*。

无绑定类型指类型声明所声明的实体。无绑定泛型类型本身不是类型，不能用作变量、参数或返回值的类型，也不能用作基类型。无绑定泛型类型可以被引用的唯一构造是*typeof 表达式*（§7.6.11）。

### 4.4.4 满足约束

每当引用构造类型或泛型方法时，提供的类型实参都会与泛型类型或方法上声明的类型参数约束（§10.1.5）进行检查。对于每个 where 子句，与命名类型参数对应的类型实参 A 都会按以下方式针对每个约束进行检查：

- 如果约束是类类型、接口类型或类型参数，请让 C 表示该约束，其中提供的类型实参替换为约束中出现的任何类型参数。要满足约束，必须满足类型 A 可通过以下任一方式转换为类型 C：
    - 标识转换（§6.1.1）。
    - 隐式引用转换（§6.1.6）。
    - 装箱转换（§6.1.7），前提是类型 A 是非可空值类型。
    - 从类型参数 A 到 C 的隐式引用、装箱或类型参数转换。

- 如果约束是引用类型约束（class），类型 A 必须满足以下条件之一：
    - A 是接口类型、类类型、委托类型或数组类型。System.ValueType 和 System.Enum 都是满足此约束的引用类型。
    - A 是已知为引用类型的类型参数（§10.1.5）。

- 如果约束是值类型约束（struct），类型 A 必须满足以下条件之一：
    - A 是结构类型或枚举类型，但不是可空类型。System.ValueType 和 System.Enum 是不满足此约束的引用类型。
    - A 是具有值类型约束的类型参数（§10.1.5）。

- 如果约束是构造函数约束 new()，类型 A 不能是抽象的并且必须具有公共无参数构造函数。如果以下任一条件为真，则满足此要求：
    - A 是值类型，因为所有值类型都具有公共默认构造函数（§4.1.2）。
    - A 是具有构造函数约束的类型参数（§10.1.5）。
    - A 是具有值类型约束的类型参数（§10.1.5）。
    - A 是非抽象类且包含显式声明的无参数公共构造函数。
    - A 不是抽象的并且具有默认构造函数（§10.11.4）。

如果给定的类型实参未满足类型参数的一个或多个约束，则会发生编译时错误。

## 4. 类型

由于类型参数不被继承，约束也从不被继承。在下面的示例中，D 需要在其类型参数 T 上指定约束，以便 T 满足基类 B<T> 施加的约束。相比之下，类 E 无需指定约束，因为 List<T> 对于任何 T 都实现 IEnumerable。

```csharp
class B<T> where T: IEnumerable { ... }
class D<T>: B<T> where T: IEnumerable { ... }
class E<T>: B<List<T>> { ... }
```

## 4.5 类型参数

类型参数是一个标识符，用于指定参数在运行时绑定到的值类型或引用类型。

*type-parameter*:
*identifier*:

由于类型参数可以用许多不同的实际类型实参实例化，因此类型参数的操作和限制与其他类型略有不同：

- 类型参数不能直接用于声明基类（§10.2.4）或接口（§13.1.3）。
- 类型参数上的成员查找规则取决于应用于类型参数的约束（如果有）。详情见 §7.4。
- 类型参数可用的转换取决于应用于类型参数的约束（如果有）。详情见 §6.1.10 和 §6.2.6。
- 文本 null 不能转换为类型参数给出的类型，除非该类型参数已知为引用类型（§6.1.10）。但是，可以改用默认表达式（§7.6.13）。此外，具有类型参数给出的类型的值可以使用 == 和 !=（§7.10.6）与 null 进行比较，除非类型参数具有值类型约束。
- new 表达式（§7.6.10.1）只能在类型参数受构造函数约束或值类型约束（§10.1.5）约束时才能与类型参数一起使用。
- 类型参数不能在特性中的任何位置使用。
- 类型参数不能用于成员访问（§7.6.4）或类型名称（§3.8）中以标识静态成员或嵌套类型。
- 在非安全代码中，类型参数不能用作非托管类型（§18.2）。

作为类型，类型参数纯粹是编译时构造。在运行时，每个类型参数都绑定到通过向泛型类型声明提供类型实参而指定的运行时类型。因此，使用类型参数声明的变量的类型在运行时将是封闭构造类型（§4.4.2）。涉及类型参数的所有语句和表达式的运行时执行使用作为该参数的类型实参提供的实际类型。

## 4.6 表达式树类型

*表达式树*允许将匿名函数表示为数据结构而不是可执行代码。表达式树是*表达式树类型*的值，形式为 `System.Linq.Expressions.Expression<T>`，其中 `D` 是任何委托类型。在本规范的其余部分，我们将使用缩写 `Expression<T>` 来引用这些类型。

如果存在从匿名函数到委托类型 `D` 的转换，则也存在到表达式树类型 `Expression<T>` 的转换。匿名函数到委托类型的转换生成引用匿名函数可执行代码的委托，而转换到表达式树类型则创建匿名函数的表达式树表示。

表达式树是匿名函数的高效内存数据表示，并使匿名函数的结构透明且明确。

与委托类型 `D` 一样，`Expression<T>` 被认为具有参数类型和返回类型，它们与 `D` 的相同。

以下示例将匿名函数既表示为可执行代码，也表示为表达式树。因为存在到 `Func<int,int>` 的转换，所以也存在到 `Expression<Func<int,int>>` 的转换：

```csharp
Func<int,int> del = x => x + 1;    // Code
Expression<Func<int,int>> exp = x => x + 1;  // Data
```

执行这些赋值后，委托 `del` 引用返回 `x + 1` 的方法，表达式树 `exp` 引用描述表达式 `x => x + 1` 的数据结构。

泛型类型 `Expression<T>` 的精确定义以及将匿名函数转换为表达式树类型时构造表达式树的精确规则均由实现定义。





需要明确两点：

- 并非所有匿名函数都可以表示为表达式树。例如，具有语句体的匿名函数和包含赋值表达式的匿名函数无法表示。在这些情况下，转换仍然存在，但会在编译时失败。

- `Expression<D>` 提供一个实例方法 `Compile`，用于生成类型 `D` 的委托：

```
Func<int,int> del2 = exp.Compile();
```

调用此委托将导致表达式树所代表的代码被执行。因此，基于上述定义，del1 和 del2 是等价的，下面两条语句将产生相同的效果：

```
int i1 = del1();
int i2 = del2(1);
```

执行此代码后，i1 和 i2 的值都将为 2。

## 4.7 dynamic 类型

dynamic 类型在 C# 中具有特殊含义。其目的是允许动态绑定，详情见 §7.2.2。

dynamic 类型被视为与 object 类型相同，但以下情况除外：

- 对 dynamic 类型表达式的操作可以进行动态绑定（§7.2.2）。

- 类型推断（§7.5.2）在两者都是候选项时，会优先选择 dynamic 而非 object。

由于这种等价性，以下声明成立：

- object 与 dynamic 之间存在隐式标识转换，以及在将 dynamic 替换为 object 后相同的构造类型之间也存在。

- 与 object 之间的隐式和显式转换也适用于 dynamic 与其之间的转换。

- 将 dynamic 替换为 object 后相同的方法签名被视为相同的签名。

dynamic 类型在运行时与 object 无法区分。

dynamic 类型的表达式称为动态表达式。

> **埃里克·利佩特** dynamic 类型是一种古怪的类型，但需要注意的是，从编译器的角度来看，它 *是* 一种类型。与 var 不同，你可以在大多数需要类型的场景中使用它：返回类型、参数类型、类型参数等等。

> **彼得·塞斯托夫** 实际上，var 是保留字，而不是编译时类型，而 dynamic 是编译时类型。var 关键字告诉编译器：“请从此变量的初始化表达式推断其编译时类型。” dynamic 类型本质上告诉编译器：“不要担心出现此变量的表达式的编译时类型检查；运行时系统将根据变量的 *值* 的运行时类型做正确的事情（或者在编译器会报告类型错误的地方抛出异常）。” dynamic 类型不能用作扩展方法的接收者（*this 类型*）、类的基类型或泛型类型参数的类型绑定，但除此之外，它几乎可以像任何其他类型一样使用。

> **马里克·萨法尔** 使用 dynamic 和 object 类型时，方法签名被视为 *相同*。这允许使用一个巧妙的技巧：使用 object 类型声明的接口方法可以直接使用 dynamic 类型的方法来实现。

> **克里斯·塞尔斯** 我开始怀疑任何一种语言，其中以下字符串既有效又有意义：
>
> ~~~csharp
> class Foo {
>     public static dynamic DoFoo() {...}
> }
> ~~~
>
> 当然，这意味着 DoFoo 方法是一个 *类型方法*（与实例方法相对），并且返回值的类型在运行时之前未知，但很难不将 DoFoo 同时读作静态和动态，并担心会出现奇点。

本页故意留空

# 5. 变量

变量表示存储位置。每个变量都有一个类型，该类型决定可以存储在变量中的值。C# 是一种类型安全的语言，C# 编译器保证存储在变量中的值始终是适当的类型。变量的值可以通过赋值或使用 ++ 和 -- 运算符来更改。

在获取变量的值之前，变量必须被确定赋值（§5.3）。

如以下各节所述，变量要么是初始已赋值，要么是初始未赋值。初始已赋值的变量具有明确定义的初始值，并且始终被视为已确定赋值。初始未赋值的变量没有初始值。对于初始未赋值的变量，要在某个位置被视为已确定赋值，则必须在通往该位置的每条可能执行路径上都对该变量进行赋值。

## 5.1 变量类别

C# 定义了七类变量：静态变量、实例变量、数组元素、值参数、引用参数、输出参数和局部变量。以下各节将分别描述这些类别。

在以下示例中

```
class A
{
    public static int x;
    int y;

    void F(int[] v, int a, ref int b, out int c)
    {
        int i = 1;
        c = a + b++;
    }
}
```

x 是静态变量，y 是实例变量，v[0] 是数组元素，a 是值参数，b 是引用参数，c 是输出参数，i 是局部变量。

# 5. 变量

> **杰西·利伯蒂** 在我们所有书籍中，x 被用作第一个描述变量的名称，这不可避免，但令人遗憾。变量名应该能够自揭示，并且除了可能在 for 循环中用作计数器外，绝不应使用单字母名称。我更希望看到这个示例（为了强调这一点）写成如下形式：

```
class ASimpleExampleClass
{
public static int staticMember;
int memberVariable;
void ExampleFunction(
int[] arrayOfIntsParam,
int simpleParam,
ref int refParam,
out int OutParam)
{
int tempVariable = 1;
outParam = simpleParam + refParam++;
}
}
```

虽然在这个简单的示例中命名方案可能显得繁琐，但正在发生什么以及为什么没有歧义——随后的解释几乎是多余的。

### 5.1.1 静态变量

使用 *static* 修饰符声明的字段称为 *静态变量*。静态变量在其包含类型的静态构造函数（§10.12）执行之前创建，并在关联的应用程序域不再存在时停止存在。

静态变量的初始值是变量类型的默认值（§5.2）。

出于确定赋值检查的目的，静态变量被视为初始已赋值。

### 5.1.2 实例变量

未使用 *static* 修饰符声明的字段称为 *实例变量*。

### 5.1.2.1 类中的实例变量

类的实例变量在创建该类的新实例时创建，并在不再有对该实例的引用且该实例的析构函数（如果有）已执行时停止存在。

类的实例变量的初始值是变量类型的默认值（§5.2）。

出于确定赋值检查的目的，类的实例变量被视为初始已赋值。

### 5.1.2.2 结构体中的实例变量

结构体的实例变量与其所属的结构体变量具有完全相同的生命周期。换句话说，当结构体类型的变量创建或停止存在时，结构体的实例变量也是如此。

结构体的实例变量的初始赋值状态与包含结构体变量的状态相同。换句话说，当结构体变量被视为初始已赋值时，其实例变量也是如此。当结构体变量被视为初始未赋值时，其实例变量也同样未赋值。

> **比尔·瓦格纳** 当包含它的结构体不再存在时，引用类型结构体中的实例变量可能不符合垃圾回收条件。如果对象在另一条路径上可达，即使结构体的实例变量不再存在，该对象仍然存活。这对于数组元素也成立。

### 5.1.3 数组元素

数组的元素在创建数组实例时创建，并在不再有对该数组实例的引用时停止存在。

数组中每个元素的初始值是数组元素类型的默认值（§5.2）。

出于确定赋值检查的目的，数组元素被视为初始已赋值。

### 5.1.4 值参数

未声明 ref 或 out 修饰符的参数是值参数。

值参数在调用其所属的函数成员（方法、实例构造函数、访问器或运算符）或匿名函数时创建，并使用调用中给定的参数值进行初始化。值参数通常在函数成员或匿名函数返回时停止存在。但是，如果值参数被匿名函数（§7.15）捕获，其生命周期至少会延长到从该匿名函数创建的委托或表达式树有资格进行垃圾回收为止。

出于确定赋值检查的目的，值参数被视为初始已赋值。





## 5.1.5 引用参数

使用 ref 修饰符声明的参数是引用参数。

引用参数不会创建新的存储位置。相反，引用参数表示与函数成员或匿名函数调用中作为参数给出的变量相同的存储位置。因此，引用参数的值始终与底层变量的值相同。

以下确定赋值规则适用于引用参数。请注意 §5.1.6 中描述的输出参数的不同规则。

- 变量必须已确定赋值（§5.3），然后才能作为引用参数在函数成员或委托调用中传递。

- 在函数成员或匿名函数内，引用参数被视为最初已赋值。

在结构体类型的实例方法或实例访问器中，this 关键字的行为完全表现为结构体类型的引用参数（§7.6.7）。

> ERIC LIPPERT
> 不太正式地说，引用参数和输出参数之间的区别在于，引用参数表示一个“输入和输出”参数：它必须在方法开始时初始化，并且方法可以选择更改其内容。相比之下，输出参数用于输出；方法必须填充内容，并且在填充之前不能查看内容。

> JON SKEET
> 即使输出参数也不必仅用于输出。特别是，在方法向输出参数赋值后，它可以从中读取。然而，由于该参数将与另一个变量共享存储位置，因此无法保证在方法中赋值后值不会再次更改。这种方法防止输出参数被协变使用。

> ERIC LIPPERT
> 其他一些编程语言支持另一种参数传递方式：“仅输入”引用。也就是说，引用是传递给方法的变量，但与 C# 引用参数不同，方法不能写入它——只能读取它。这种方法对于高效地传递大型值类型很有用；如果值很大，传递变量的引用可能比传递值的副本带来更好的性能。C# 不支持这种引用传递方式。

## 5.1.6 输出参数

使用 *out* 修饰符声明的参数是 **输出参数**。

输出参数不会创建新的存储位置。相反，输出参数表示与函数成员或委托调用中作为参数给出的变量相同的存储位置。因此，输出参数的值始终与底层变量的值相同。

以下确定赋值规则适用于输出参数。请注意 §5.1.5 中描述的引用参数的不同规则。

- 变量不必在作为输出参数在函数成员或委托调用中传递之前已确定赋值。

- 在函数成员或委托调用正常完成后，每个作为输出参数传递的变量在该执行路径中被视为已赋值。

- 在函数成员或匿名函数内，输出参数被视为最初未赋值。

- 函数成员或匿名函数的每个输出参数必须在函数成员或匿名函数正常返回之前已确定赋值（§5.3）。

在结构体类型的实例构造函数中，*this* 关键字的行为完全表现为结构体类型的输出参数（§7.6.7）。

> **CHRISTIAN NAGEL** 与其使用输出参数从函数返回多个值，不如使用元组类型。此类型是 .NET 4 中的新类型。

## 5.1.7 局部变量

*局部变量* 可以通过 *局部变量声明*（可能出现在 *块、for 语句、switch 语句、using 语句* 或 *using 语句* 中）、*foreach 语句* 或 *try 语句* 的 *特定捕获子句* 来声明。

局部变量的生存期是程序执行期间为其保留存储的那部分时间。此生存期至少从进入与其关联的 *块、for 语句、switch 语句、using 语句、foreach 语句* 或 *特定捕获子句* 开始，直到该 *块、for 语句、switch 语句、using 语句、foreach 语句* 或 *特定捕获子句* 以任何方式结束。（进入封闭的 *块* 或调用方法会挂起，但不会结束当前 *块、for 语句、switch 语句、using 语句、foreach 语句* 或 *特定捕获子句* 的执行。）如果局部变量被匿名函数（§7.15.5.1）捕获，其生存期至少延长到从匿名函数创建的委托或表达式树，以及任何其他引用被捕获变量的对象，有资格进行垃圾回收为止。

> **BILL WAGNER** 最后一句话对在匿名函数中捕获的局部变量的可能成本有重要影响。这些变量的生存期可能会长得多，这意味着由这些局部变量引用的任何其他对象也会生存更长时间。

如果 *父块、*for 语句、*switch 语句、*using 语句、*foreach 语句* 或 *特定捕获子句* 以递归方式进入，则每次都会创建局部变量的新实例，并且如果有 *局部变量初始化器*，则每次都会对其求值。

通过 *局部变量声明* 引入的局部变量不会自动初始化，因此没有默认值。为了确定赋值检查的目的，通过 *局部变量声明* 引入的局部变量被视为最初未赋值。*局部变量声明* 可以包含 *局部变量初始化器*，在这种情况下，仅在初始化表达式（§5.3.3.4）之后，变量才被视为已确定赋值。

> **ERIC LIPPERT** 要求局部变量必须确定赋值，而不是自动将其赋值为默认值，这似乎会带来性能优势；毕竟，编译器无需生成代码来冗余地将默认值赋给位置。但实际上，这并不是该功能的动机。在实践中，CLR 确实会将局部变量初始化为其默认值，这通常非常快速。确定赋值检查的动机在于防止常见的错误原因。C# 不会猜测你打算初始化局部变量并隐藏你的错误；它要求在使用之前显式初始化局部变量。

在通过 *局部变量声明* 引入的局部变量的 *作用域* 内，在文本位置早于其 *局部变量声明符* 处引用该局部变量是编译时错误。如果局部变量声明是隐式的（§8.5.1），则在其 *局部变量声明符* 内引用该变量也是错误。

通过 *foreach 语句* 或 *特定捕获子句* 引入的局部变量在其整个作用域中被视为已确定赋值。

局部变量的实际生存期取决于实现。例如，编译器可能会静态确定块中的局部变量仅在该块的一小部分中使用。使用此分析，编译器可以生成代码，使变量的存储生存期短于其包含块。

局部引用变量所引用的存储与该局部引用变量的生存期独立回收（§3.9）。

> > **CHRIS SELLS** C 要求变量在作用域顶部声明：
> >
> > ```
> > void F() {
> >     int x = ...;
> >     ...
> >     Foo(x); // what was x again?
> >     ...
> > }
> > ```
> >
> > 在 C# 中，通常认为在变量使用位置远处声明变量是不良做法。相反，更倾向于以下形式：
> >
> > ```
> > void F() {
> >     ...
> >     int x = ...;
> >     Foo(x); // Oh, right, I see x...
> >     ...
> > }
> > ```
> >
> > 考虑到这一原则（称为“引用局部性”）可以使你的程序更易读、更易维护。

## 5.2 默认值

以下类别的变量会自动初始化为其默认值：

- 静态变量。

- 类实例的实例变量。

- 数组元素。

变量的默认值取决于变量的类型，并按以下方式确定：

- 对于值类型的变量，默认值与值类型的默认构造函数（§4.1.2）计算的值相同。

- 对于引用类型的变量，默认值为 null。





将内存初始化为默认值通常由内存管理器或垃圾回收器在分配内存供使用之前将其初始化为全零位来完成。因此，使用全零位来表示空引用很方便。

## 5.3 确定赋值

在函数成员的可执行代码的给定位置，如果编译器可以通过特定的静态流分析（§5.3.3）证明变量已被自动初始化或至少是一次赋值的目标，则该变量被认为是*确定赋值*的。非正式地说，确定赋值的规则如下：

- 最初已赋值的变量（§5.3.1）始终被视为确定赋值。
- 最初未赋值的变量（§5.3.2）在给定位置被视为确定赋值，前提是通往该位置的所有可能执行路径都包含以下至少一项：
  - 变量作为左操作数的简单赋值（§7.17.1）。
  - 将变量作为输出参数传递的调用表达式（§7.6.5）或对象创建表达式（§7.6.10.1）。
  - 对于局部变量，包含变量初始化器的局部变量声明（§8.5.1）。

上述非正式规则背后的正式规范在 §5.3.1、§5.3.2 和 §5.3.3 中有所描述。

*结构体类型*变量的实例变量的确定赋值状态既单独跟踪，也集体跟踪。除上述规则外，以下规则适用于*结构体类型*变量及其实例变量：

- 如果包含的*结构体类型*变量被视为确定赋值，则实例变量被视为确定赋值。
- 如果每个实例变量都被视为确定赋值，则*结构体类型*变量被视为确定赋值。

确定赋值在以下上下文中是必需的：

- 变量在获取其值的每个位置都必须是确定赋值的。这确保了未定义的值永远不会出现。变量在表达式中的出现被视为获取变量的值，除非
  - 变量是简单赋值的左操作数，
  - 变量作为输出参数传递，或
  - 变量是 `struct-type` 变量，并且作为成员访问的左操作数出现。

- 变量在作为引用参数传递的每个位置都必须是确定赋值的。这确保了被调用的函数成员可以将引用参数视为最初已赋值。

- 函数成员的所有输出参数在函数成员返回的每个位置（通过 return 语句或执行到达函数成员主体末尾）都必须是确定赋值的。这确保了函数成员不会在输出参数中返回未定义的值，从而使编译器能够将将变量作为输出参数的函数成员调用视为对变量的赋值。

- *结构体类型*实例构造函数的 `this` 变量在该实例构造函数返回的每个位置都必须是确定赋值的。

### 5.3.1 最初已赋值的变量

以下类别的变量被归类为最初已赋值：

- 静态变量。
- 类实例的实例变量。
- 最初已赋值的结构体变量的实例变量。
- 数组元素。
- 值参数。
- 引用参数。
- 在 catch 子句或 foreach 语句中声明的变量。

### 5.3.2 最初未赋值的变量

以下类别的变量被归类为最初未赋值：

- 最初未赋值的结构体变量的实例变量。
- 输出参数，包括结构体实例构造函数的 `this` 变量。
- 局部变量，但 catch 子句或 foreach 语句中声明的变量除外。

### 5.3.3 确定确定赋值的精确规则

为了确定每个使用的变量都是确定赋值的，编译器必须使用与本节描述的等效的过程。

编译器处理每个具有一个或多个最初未赋值变量的函数成员的主体。对于每个最初未赋值的变量 v，编译器在函数成员的以下每个点确定 v 的确定赋值状态：

- 每条语句的开头。
- 每条语句的终点（§8.1）。
- 将控制权转移到另一条语句或语句终点的每条弧。
- 每个表达式的开头。
- 每个表达式的结尾。

v 的确定赋值状态可以是以下之一：

- 确定赋值。这表明在到达此点的所有可能控制流中，v 已被赋予一个值。
- 未确定赋值。对于类型为 bool 的表达式末尾的变量状态，未确定赋值的变量的状态可能（但不一定）属于以下子状态之一：
  - 真表达式后确定赋值。此状态表示如果布尔表达式的求值结果为 true，则 v 确定赋值，但如果求值结果为 false，则不一定已赋值。
  - 假表达式后确定赋值。此状态表示如果布尔表达式的求值结果为 false，则 v 确定赋值，但如果求值结果为 true，则不一定已赋值。

以下规则规定了如何在每个位置确定变量 v 的状态。

#### 5.3.3.1 语句的一般规则

- v 在函数成员主体开头不被视为确定赋值。
- v 在任何不可达语句的开头被视为确定赋值。

> **ERIC LIPPERT** 这条规则可能让你觉得不寻常。为什么在不可达语句中应将每个变量视为确定赋值？这里讨论了一些原因。
>
> 如果语句不可达，则它不会执行。如果它不执行，则它不会从未赋值的变量中读取。因此，这不是问题；编译器在查找潜在问题，而这不是其中之一。
>
> 此外，不可达语句几乎肯定是错误。一旦编译器识别出一个错误，很可能一大堆相关错误都围绕它聚集。与其报告大量相关问题，不如只报告一个问题并允许用户修复它，而不是试图报告每个可能的规范违规。

- v 在任何其他语句开头的确定赋值状态，通过检查 v 在所有指向该语句开头的控制流转移上的状态来确定。如果且仅当 v 在所有此类控制流转移上都被确定赋值时，v 在该语句开头才被确定赋值。可能的控制流转移集的确定方式与检查语句可达性（§8.1）相同。

- v 在块、checked、unchecked、if、while、do、for、foreach、lock、using 或 switch 语句的终点的确定赋值状态，通过检查 v 在所有指向该语句终点的控制流转移上的状态来确定。如果 v 在所有此类控制流转移上都被确定赋值，则 v 在该语句的终点被确定赋值。否则，v 在该语句的终点不被确定赋值。可能的控制流转移集的确定方式与检查语句可达性（§8.1）相同。

#### 5.3.3.2 块语句、checked 语句和 unchecked 语句

v 在控制转移到块中语句列表的第一条语句（或如果语句列表为空，则转移到块的终点）时的确定赋值状态，与 v 在块、checked 或 unchecked 语句之前的确定赋值状态相同。

#### 5.3.3.3 表达式语句

对于由表达式 expr 组成的表达式语句 stmt：

- v 在 expr 开头的确定赋值状态与其在 stmt 开头的确定赋值状态相同。
- 如果 v 在 expr 结尾被确定赋值，则它在 stmt 的终点被确定赋值；否则，它在 stmt 的终点不被确定赋值。





### 5.3.3.4 声明语句

如果 *stmt* 是没有初始化器的声明语句，则 *v* 在 *stmt* 的终点处的确定赋值状态与在 *stmt* 的开头处相同。

如果 *stmt* 是带有初始化器的声明语句，则 *v* 的确定赋值状态将被确定，仿佛 *stmt* 是一个语句列表，每个带有初始化器的声明对应一条赋值语句（按声明顺序）。

### 5.3.3.5 *if* 语句

对于形式为 **if** 语句 *stmt*：

```
if ( expr ) then-stmt else else-stmt
```

*v* 在 *expr* 的开头处的确定赋值状态与在 *stmt* 的开头处相同。

如果 *v* 在 *expr* 的末尾处已被确定赋值，则在控制流转移到 *then-stmt* 时，以及在控制流转移到 *else-stmt* 时（如果没有 *else* 子句，则转移到 *stmt* 的终点），*v* 均已被确定赋值。

如果 *v* 在 *expr* 的末尾处的状态为“在真表达式后确定赋值”，则在控制流转移到 *then-stmt* 时 *v* 已被确定赋值，而在控制流转移到 *else-stmt* 时（如果没有 *else* 子句，则转移到 *stmt* 的终点）*v* 未被确定赋值。

如果 *v* 在 *expr* 的末尾处的状态为“在假表达式后确定赋值”，则在控制流转移到 *else-stmt* 时 *v* 已被确定赋值，且仅当 *v* 在 *then-stmt* 的终点处已被确定赋值时，在控制流转移到 *stmt* 的终点时 *v* 才已被确定赋值。

否则，在控制流转移到 *then-stmt* 或 *else-stmt* 时（如果没有 *else* 子句，则转移到 *stmt* 的终点），*v* 被视为未被确定赋值。

### 5.3.3.6 *switch* 语句

在带有控制表达式 *expr* 的 **switch** 语句 *stmt* 中：

*v* 在 *expr* 的开头处的确定赋值状态与 *v* 在 *stmt* 的开头处的状态相同。

*v* 在控制流转移到可达的 **switch** 块语句列表时的确定赋值状态与 *v* 在 *expr* 的末尾处的确定赋值状态相同。

> > **ERIC LIPPERT** 遗憾的是，在极少数可以对控制表达式的整个范围进行穷尽开关而无需默认开关标签（即 bool、字节类型及其对应的可空类型）的情况下，确定赋值检查不会考虑变量可能在每个开关节末尾都已被确定赋值，从而在开关终点处已被确定赋值的可能性。例如：
> >
> > ```
> > int x;
> > bool b = B();
> > switch(b) {
> >     case true : x = 1; break;
> >     case false: x = 2; break;
> > }
> > Console.WriteLine(x); // Error: x is not definitely assigned
> > ```
> >
> > 在这些罕见情况下，您可以始终在其中一个开关节上添加一个不必要的默认开关标签，以使确定赋值检查器满意。

### 5.3.3.7 while 语句

对于形式为 while 语句 stmt：

```
while ( expr ) while-body
```

- *v* 在 *expr* 的开头处的确定赋值状态与在 *stmt* 的开头处相同。
- 如果 *v* 在 *expr* 的末尾处已被确定赋值，则在控制流转移到 while-body 和 *stmt* 的终点时，*v* 已被确定赋值。
- 如果 *v* 在 *expr* 的末尾处的状态为“在真表达式后确定赋值”，则在控制流转移到 while-body 时 *v* 已被确定赋值，但在 *stmt* 的终点处未被确定赋值。
- 如果 *v* 在 *expr* 的末尾处的状态为“在假表达式后确定赋值”，则在控制流转移到 *stmt* 的终点时 *v* 已被确定赋值，但在控制流转移到 while-body 时未被确定赋值。

### 5.3.3.8 do 语句

对于形式为 do 语句 stmt：

```
do do-body while ( expr ) ;
```

- *v* 在从 *stmt* 的开头处控制流转移到 do-body 时的确定赋值状态与在 *stmt* 的开头处相同。

# 5. 变量

- *v* 在 *expr* 的开头处的确定赋值状态与在 *do-body* 的终点处相同。

- 如果 *v* 在 *expr* 的末尾处已被确定赋值，则在控制流转移到 *stmt* 的终点时，*v* 已被确定赋值。

- 如果 *v* 在 *expr* 的末尾处的状态为“在假表达式后确定赋值”，则在控制流转移到 *stmt* 的终点时，*v* 已被确定赋值。

### 5.3.3.9 for 语句

对形式为 for 语句的确定赋值检查：

```
for ( for-initializer ; for-condition ; for-iterator ) embedded-statement
```

将被处理，仿佛该语句被写成：

```
{
  for-initializer ;
  while ( for-condition ) {
    embedded-statement ;
    for-iterator ;
  }
}
```

如果 *for-condition* 从 for 语句中省略，则确定赋值的评估将进行，仿佛在上述展开中 *for-condition* 被替换为 *true*。

### 5.3.3.10 break、continue 和 goto 语句

由 *break*、*continue* 或 *goto* 语句引起的控制流转移时，*v* 的确定赋值状态与 *v* 在该语句开头处的确定赋值状态相同。

### 5.3.3.11 throw 语句

对于形式为：

```
throw expr ;
```

的语句 *stmt*，*v* 在 *expr* 的开头处的确定赋值状态与 *v* 在 *stmt* 的开头处的确定赋值状态相同。

### 5.3.3.12 return 语句

对于形式为：

```
return expr ;
```

的语句 *stmt*：

- *v* 在 *expr* 的开头处的确定赋值状态与 *v* 在 *stmt* 的开头处的确定赋值状态相同。
- 如果 *v* 是输出参数，则必须在以下任一位置已被确定赋值：
  - *expr* 之后或
  - 包围 *return* 语句的 *try-finally* 或 *try-catch-finally* 的 *finally* 块的末尾。
- 对于形式为：
  - return ;

的语句 *stmt*：

- 如果 *v* 是输出参数，则必须在以下任一位置已被确定赋值：
  - *stmt* 之前或
  - 包围 *return* 语句的 *try-finally* 或 *try-catch-finally* 的 *finally* 块的末尾。

### 5.3.3.13 try-catch 语句

> BIL WAGNER 从这里开始，您将看到任何非结构化语句（例如 *throw*、*catch*、*goto*、*finally*）如何既使编译器的分析复杂化，也使您自己的理解复杂化。在常规逻辑中使用这些语句时要小心。*try/finally* 语句是一种简化的特例，但一般情况会大大降低程序的可读性。

对于形式为：

```
try *try-block*
catch(*...*) *catch-block-1*
...
catch(*...*) *catch-block-n*
```

的语句 *stmt*：

- *v* 在 *try-block* 的开头处的确定赋值状态与 *v* 在 *stmt* 的开头处的确定赋值状态相同。
- *v* 在 *catch-block-i* 的开头处的确定赋值状态（对于任何 *i*）与 *v* 在 *stmt* 的开头处的确定赋值状态相同。
- *v* 在 *stmt* 的终点处已被确定赋值，当且仅当 *v* 在 *try-block* 的终点处和每个 *catch-block-i* 的终点处（对于从 1 到 *n* 的每个 *i*）均已被确定赋值。

# 5. 变量

### 5.3.3.14 *try-finally* 语句

对于形式为：

```
try try-block finally finally-block
```

的 *try* 语句 *stmt*：

- *v* 在 *try-block* 的开头处的确定赋值状态与 *v* 在 *stmt* 的开头处的确定赋值状态相同。
- *v* 在 *finally-block* 的开头处的确定赋值状态与 *v* 在 *stmt* 的开头处的确定赋值状态相同。
- *v* 在 *stmt* 的终点处已被确定赋值，当且仅当以下至少一项为真：
  - *v* 在 *try-block* 的终点处已被确定赋值。
  - *v* 在 *finally-block* 的终点处已被确定赋值。

如果进行了从 *try-block* 内部开始并结束于 *try-block* 外部的控制流转移（例如 *goto* 语句），则如果 *v* 在 *finally-block* 的终点处已被确定赋值，则 *v* 也被视为在该控制流转移上已被确定赋值。（这不是“仅当”。如果 *v* 出于其他原因在此控制流转移上已被确定赋值，则它仍被视为已被确定赋值。）

### 5.3.3.15 *try-catch-finally* 语句

对形式为：

```
try try-block
catch(...) catch-block-1
...
catch(...) catch-block-n
finally finally-block
```

的 *try-catch-finally* 语句的确定赋值分析，将被处理，仿佛该语句是一个包围 *try-catch* 语句的 *try-finally* 语句：

```
try {
    try try-block
    catch(...) catch-block-1
    ...
    catch(...) catch-block-n
}
finally finally-block
```

以下示例演示了 *try* 语句（§8.10）的不同块如何影响确定赋值。





```
class A
{
    static void F()
    {
        int i, j;
        try
        {
            goto LABEL;
            // Neither i nor j definitely assigned
            i = 1;
            // i definitely assigned
        }
        catch
        {
            // Neither i nor j definitely assigned
            i = 3;
            // i definitely assigned
        }
        finally
        {
            // Neither i nor j definitely assigned
            j = 5;
            // j definitely assigned
        }
        // i and j definitely assigned
        LABEL:
        // j definitely assigned
    }
}
```

## 5.3.3.16 foreach 语句

对于形式如下的 foreach 语句 stmt：

```
foreach ( type identifier in expr ) embedded-statement
```

- 在 $expr$ 开始处的 $v$ 的确定赋值状态与 $stmt$ 开始处的 $v$ 的状态相同。
- 控制流转移到 embedded-statement 或 stmt 结束点时的 $v$ 的确定赋值状态与 $expr$ 结束处的 $v$ 的状态相同。

## 5.3.3.17 using 语句

对于形式如下的 using 语句 stmt：

```
using ( resource-acquisition ) embedded-statement
```

- 在 resource-acquisition 开始处的 $v$ 的确定赋值状态与 $stmt$ 开始处的 $v$ 的状态相同。
- 控制流转移到 embedded-statement 时的 $v$ 的确定赋值状态与 resource-acquisition 结束处的 $v$ 的状态相同。

## 5.3.3.18 lock 语句

对于形式如下的 lock 语句 stmt：

```
lock ( expr ) embedded-statement
```

- 在 expr 开始处的 $v$ 的确定赋值状态与 stmt 开始处的 $v$ 的状态相同。
- 控制流转移到 embedded-statement 时的 $v$ 的确定赋值状态与 expr 结束处的 $v$ 的状态相同。

## 5.3.3.19 yield 语句

对于形式如下的 yield return 语句 stmt：

```
yield return expr ;
```

- 在 expr 开始处的 $v$ 的确定赋值状态与 stmt 开始处的 $v$ 的状态相同。
- 在 stmt 结束处的 $v$ 的确定赋值状态与 expr 结束处的 $v$ 的状态相同。

yield break 语句对确定赋值状态没有影响。

## 5.3.3.20 简单表达式的一般规则

以下规则适用于这些类型的表达式：文本（§7.6.1）、简单名称（§7.6.2）、成员访问表达式（§7.6.4）、非索引基础访问表达式（§7.6.8）、typeof 表达式（§7.6.11）和默认值表达式（§7.6.13）。

- 此类表达式结束处的 $v$ 的确定赋值状态与表达式开始处的 $v$ 的确定赋值状态相同。

## 5.3.3.21 包含嵌入表达式的表达式的一般规则

以下规则适用于这些类型的表达式：带括号的表达式（§7.6.3）；元素访问表达式（§7.6.6）；带索引的基础访问表达式（§7.6.8）；递增和递减表达式（§7.6.9，§7.7.5）；强制转换表达式（§7.7.6）；一元 $+, -, \sim, \ast$ 表达式；二元 $+, -, \ast, /, \%, <<, >>, \ll, \gg, >, <, ==, !=, \le, \ge, as, \&, \vert$ 表达式（§7.8，§7.9，§7.10，§7.11）；复合赋值表达式（§7.17.2）；checked 和 unchecked 表达式（§7.6.12）；以及数组和委托创建表达式（§7.6.10）。

这些表达式中的每一个都有一个或多个子表达式，按固定顺序无条件求值。例如，二元 % 运算符先求运算符的左操作数，再求右操作数。索引操作先求被索引表达式，然后按从左到右的顺序求每个索引表达式。对于具有按该顺序求值的子表达式 $expr_1, expr_2 ... expr_n$ 的表达式 expr：

- 在 $expr_i$ 开始处的 v 的确定赋值状态与 expr 开始处的确定赋值状态相同。
- 在 $expr_i$（i 大于 1）开始处的 v 的确定赋值状态与 $expr_{i-1}$ 结束处的确定赋值状态相同。
- 在 expr 结束处的 v 的确定赋值状态与 $expr_n$ 结束处的确定赋值状态相同。

## 5.3.3.22 调用表达式和对象创建表达式

对于形式如下的调用表达式 expr：

```
primary-expression ( $arg_1$, $arg_2$, ... , $arg_n$ )
```

或形式如下的对象创建表达式：

```
new type ( $arg_1$, $arg_2$, ... , $arg_n$ )
```

- 对于调用表达式，primary-expression 之前的 v 的确定赋值状态与 expr 之前的 v 的状态相同。
- 对于调用表达式，$arg_1$ 之前的 v 的确定赋值状态与 primary-expression 之后的 v 的状态相同。
- 对于对象创建表达式，$arg_1$ 之前的 v 的确定赋值状态与 expr 之前的 v 的状态相同。
- 对于每个参数 $arg_i$，$arg_i$ 之后的 v 的确定赋值状态由普通表达式规则确定，忽略任何 ref 或 out 修饰符。
- 对于任何 i 大于 1 的每个参数 $arg_i$，$arg_i$ 之前的 v 的确定赋值状态与 $arg_{i-1}$ 之后的 v 的状态相同。
- 如果变量 v 作为 out 参数（即形式为 "out v" 的参数）传递给任何参数，则 expr 之后的 v 的状态为确定赋值。否则，expr 之后的 v 的状态与 $arg_n$ 之后的 v 的状态相同。
- 对于数组初始化器（5.7.6.10.4）、对象初始化器（5.7.6.10.2）、集合初始化器（5.7.6.10.3）和匿名对象初始化器（5.7.6.10.6），确定赋值状态由这些构造定义所依据的展开确定。

## 5.3.3.23 简单赋值表达式

对于形式如下的表达式 expr：

w = expr-rhs:

- 在 expr-rhs 之前的 v 的确定赋值状态与 expr 之前的 v 的确定赋值状态相同。
- 如果 w 与 v 是同一变量，则 expr 之后的 v 的确定赋值状态为确定赋值。否则，expr 之后的 v 的确定赋值状态与 expr-rhs 之后的 v 的确定赋值状态相同。

## 5.3.3.24 && 表达式

对于形式如下的表达式 expr：

expr-first && expr-second:

- 在 expr-first 之前的 v 的确定赋值状态与 expr 之前的 v 的确定赋值状态相同。
- 如果 expr-first 之后的 v 的状态为确定赋值或“在真表达式后确定赋值”，则 expr-second 之前的 v 的确定赋值状态为确定赋值。否则，它不是确定赋值。
- expr 之后的 v 的确定赋值状态由以下情况确定：
    - 如果 expr-first 之后的 v 的状态为确定赋值，则 expr 之后的 v 的状态为确定赋值。
    - 否则，如果 expr-second 之后的 v 的状态为确定赋值，且 expr-first 之后的 v 的状态为“在假表达式后确定赋值”，则 expr 之后的 v 的状态为确定赋值。
    - 否则，如果 expr-second 之后的 v 的状态为确定赋值或“在真表达式后确定赋值”，则 expr 之后的 v 的状态为“在真表达式后确定赋值”。
    - 否则，如果 expr-first 之后的 v 的状态为“在假表达式后确定赋值”，且 expr-second 之后的 v 的状态为“在假表达式后确定赋值”，则 expr 之后的 v 的状态为“在假表达式后确定赋值”。
    - 否则，expr 之后的 v 的状态不是确定赋值。

在示例中

```java
class A
{
    static void F(int x, int y)
    {
        int i;
        if (x >= 0 && (i = y) >= 0)
```



![](img/1951d9c1189743fdeb88db2cbfdf4aef_206_0.png)

```
{
    // i definitely assigned
}
else
{
    // i not definitely assigned
}
// i not definitely assigned
}
```

变量 `i` 被视为在 `if` 语句的一个嵌入语句中被确定赋值，而在另一个中则不是。在方法 `f` 的 `if` 语句中，变量 `i` 在第一个嵌入语句中被确定赋值，因为表达式 `(i = y)` 的执行总是在该嵌入语句执行之前。相比之下，变量 `i` 在第二个嵌入语句中不被确定赋值，因为 `x >= 0` 可能测试为假，导致变量 `i` 未被赋值。

### 5.3.3.25 表达式

对于形式为 `expr-first` `|` `expr-second` 的表达式 `expr`:

- `expr-first` 之前变量 `v` 的确定赋值状态与 `expr` 之前变量 `v` 的确定赋值状态相同。
- 如果 `expr-first` 之后变量 `v` 的状态是确定赋值或“在假表达式后确定赋值”，则 `expr-second` 之前变量 `v` 的确定赋值状态为确定赋值。否则，它不是确定赋值。
- `expr` 之后变量 `v` 的确定赋值状态由以下因素决定：
  - 如果 `expr-first` 之后变量 `v` 的状态是确定赋值，则 `expr` 之后变量 `v` 的状态是确定赋值。
  - 否则，如果 `expr-second` 之后变量 `v` 的状态是确定赋值，且 `expr-first` 之后变量 `v` 的状态是“在真表达式后确定赋值”，则 `expr` 之后变量 `v` 的状态是确定赋值。
  - 否则，如果 `expr-second` 之后变量 `v` 的状态是确定赋值或“在假表达式后确定赋值”，则 `expr` 之后变量 `v` 的状态是“在假表达式后确定赋值”。
  - 否则，如果 `expr-first` 之后变量 `v` 的状态是“在真表达式后确定赋值”，且 `expr-second` 之后变量 `v` 的状态是“在真表达式后确定赋值”，则 `expr` 之后变量 `v` 的状态是“在真表达式后确定赋值”。
  - 否则，`expr` 之后变量 `v` 的状态不是确定赋值。

# 5. 变量

在示例

```
class A
{
    static void G(int x, int y)
    {
        int i;
        if (x >= 0 || (i = y) >= 0)
        {
            // i not definitely assigned
        }
        else
        {
            // i definitely assigned
        }
        // i not definitely assigned
    }
}
```

变量 `i` 被视为在 `if` 语句的一个嵌入语句中被确定赋值，而在另一个中则不是。在方法 `G` 的 `if` 语句中，变量 `i` 在第二个嵌入语句中被确定赋值，因为表达式 `(i = y)` 的执行总是在该嵌入语句执行之前。相比之下，变量 `i` 在第一个嵌入语句中不被确定赋值，因为 `x >= 0` 可能测试为真，导致变量 `i` 未被赋值。

### 5.3.3.26 ! 表达式

对于形式为 `!` *表达式操作数* 的表达式 *表达式*:

- `expr-operand` 之前变量 `v` 的确定赋值状态与 `*expr*` 之前变量 `v` 的确定赋值状态相同。
- *表达式* 之后变量 `v` 的确定赋值状态由以下因素决定：
  - 如果 `expr-operand` 之后变量 `v` 的状态是确定赋值，则 *表达式* 之后变量 `v` 的状态是确定赋值。
  - 如果 `expr-operand` 之后变量 `v` 的状态不是确定赋值，则 *表达式* 之后变量 `v` 的状态不是确定赋值。
  - 如果 `expr-operand` 之后变量 `v` 的状态是“在假表达式后确定赋值”，则 *表达式* 之后变量 `v` 的状态是“在真表达式后确定赋值”。
  - 如果 `expr-operand` 之后变量 `v` 的状态是“在真表达式后确定赋值”，则 *表达式* 之后变量 `v` 的状态是“在假表达式后确定赋值”。

### 5.3.3.27 ?? 表达式

对于形式为 *表达式第一* ?? *表达式第二* 的表达式 *表达式*:

- *表达式第一* 之前变量 *v* 的确定赋值状态与 *表达式* 之前变量 *v* 的确定赋值状态相同。
- *表达式第二* 之前变量 *v* 的确定赋值状态与 *表达式第一* 之后变量 *v* 的确定赋值状态相同。
- *表达式* 之后变量 *v* 的确定赋值状态由以下因素决定：
  - 如果 *表达式第一* 是值为 null 的常量表达式 (S7.19)，则 *表达式* 之后变量 *v* 的状态与 *表达式第二* 之后变量 *v* 的状态相同。
  - 否则，*表达式* 之后变量 *v* 的状态与 *表达式第一* 之后变量 *v* 的确定赋值状态相同。

### 5.3.3.28 ?: 表达式

对于形式为 *表达式条件* ? *表达式真* : *表达式假* 的表达式 *表达式*:

- *表达式条件* 之前变量 *v* 的确定赋值状态与 *表达式* 之前变量 *v* 的状态相同。
- *表达式真* 之前变量 *v* 的确定赋值状态当且仅当 *表达式条件* 之后变量 *v* 的状态是确定赋值或“在真表达式后确定赋值”时才为确定赋值。
- *表达式假* 之前变量 *v* 的确定赋值状态当且仅当 *表达式条件* 之后变量 *v* 的状态是确定赋值或“在假表达式后确定赋值”时才为确定赋值。
- *表达式* 之后变量 *v* 的确定赋值状态由以下因素决定：
  - 如果 *表达式条件* 是值为 true 的常量表达式 (S7.19)，则 *表达式* 之后变量 *v* 的状态与 *表达式真* 之后变量 *v* 的状态相同。
  - 否则，如果 *表达式条件* 是值为 false 的常量表达式 (S7.19)，则 *表达式* 之后变量 *v* 的状态与 *表达式假* 之后变量 *v* 的状态相同。
  - 否则，如果 *表达式真* 之后变量 *v* 的状态是确定赋值且 *表达式假* 之后变量 *v* 的状态是确定赋值，则 *表达式* 之后变量 *v* 的状态是确定赋值。
  - 否则，*表达式* 之后变量 *v* 的状态不是确定赋值。

# 5. 变量

### 5.3.3.29 匿名函数

对于带有主体（无论是 *块* 还是 *表达式*）主体的 *lambda-expression* 或 *anonymous-method-expression* 表达式:

- 外部变量 *v* 在 *主体* 之前的确定赋值状态与 *v* 在 *表达式* 之前的状态相同。也就是说，外部变量的确定赋值状态从匿名函数的上下文中继承。
- 外部变量 *v* 在 *表达式* 之后的确定赋值状态与 *v* 在 *表达式* 之前的状态相同。

示例

```
delegate bool Filter(int i);
void F()
{
    int max;
    // Error: max is not definitely assigned
    Filter f = (int n) => n < max;
    max = 5;
    DoWork(f);
}
```

生成编译时错误，因为在声明匿名函数的位置，*max* 未被确定赋值。示例

```
delegate void D();
void F() {
    int n;
    D d = () => { n = 1; };
    d();
    // Error: n is not definitely assigned
    Console.WriteLine(n);
}
```

也生成编译时错误，因为匿名函数中对 *n* 的赋值对匿名函数外部 *n* 的确定赋值状态没有影响。

## 5.4 变量引用

*变量引用* 是被归类为变量的 *表达*。 *变量引用* 表示一个存储位置，可以用于获取当前值和存储新值。

```
variable-reference:
    expression
```

在 C 和 C++ 中，*变量引用* 被称为左值（lvalue）。

## 5.5 变量引用的原子性

以下数据类型的读取和写入是原子的：bool、char、byte、sbyte、short、ushort、uint、int、float 和引用类型。此外，基础类型在前一列表中的枚举类型的读取和写入也是原子的。其他类型（包括 long、ulong、double 和 decimal，以及用户定义类型）的读取和写入不保证是原子的。除了为此目的设计的库函数外，不保证原子读-改-写操作，例如递增的情况。

> **ERIC LIPPERT** 规范作者对其读者做出某些假设——例如，关心原子性的读者已经知道它是什么。如果你不是这类读者，这里的问题是：如果一个线程正在将 long 0x0123456776543210 写入当前持有零的变量，那么可能存在一个时刻，另一个线程可以从该变量读取 0x0123456700000000。此赋值不是“原子的”，因为它可能发生在两个不同的阶段：首先是高 32 位，然后是低 32 位（或反之）。C# 语言保证这种情况绝不会发生在 32 位数据类型上，但对任何更大的类型不作任何保证。

> **JON SKEET** 原子性与内存模型的其他复杂方面之间常存在混淆。特别是，仅仅因为赋值是原子的，并不意味着它必然会被其他线程立即（甚至根本）看到，除非涉及 volatile 变量、锁或显式内存屏障等同步技术。





*此页故意留空*

# 6. 转换

一个 *转换* 使表达式能够被视为特定类型。转换可能导致给定类型的表达式被视为具有不同的类型，或者可能导致没有类型的表达式获得类型。转换可以是 *隐式* 或 *显式*，这决定了是否需要显式转换。例如，从类型 `int` 到类型 `long` 的转换是隐式的，因此类型 `int` 的表达式可以隐式地被视为类型 `long`。相反的转换，即从类型 `long` 到类型 `int`，是显式的，因此需要显式转换。

```
int a = 123;
long b = a; // Implicit conversion from int to long
int c = (int) b; // Explicit conversion from long to int
```

有些转换由语言定义。程序也可以定义自己的转换（§6.4）。

> **埃里克·利佩特** 当开发者需要知道给定的转换是否可能在运行时失败时，将转换分类为“显式”和“隐式”非常有用。任何隐式转换都不会失败，但显式转换可能会失败。
>
> 此规范未深入考虑的另一种转换划分方式是将其分为表示-*保留* 和表示-*更改* 转换。例如，从基类（`Animal`）到派生类（`Giraffe`）的显式转换，如果被转换的表达式不是 `Giraffe` 的实例，可能会在运行时失败。如果成功，至少我们知道转换将产生完全相同的对象。然而，从 `int` 到 `double` 的隐式转换总是成功，但总是更改表示；会创建一个全新的 `double` 值，其表示与整数完全不同。
>
> 这种转换划分在讨论协变数组转换时将变得重要。

## 6.1 隐式转换

以下转换被归类为隐式转换：

- 标识转换。
- 隐式数值转换。
- 隐式枚举转换。
- 隐式可空转换。
- null 字面量转换。
- 隐式引用转换。
- 装箱转换。
- 隐式动态转换。
- 隐式常量表达式转换。
- 用户定义的隐式转换。
- 匿名函数转换。
- 方法组转换。

隐式转换可能发生在各种情况下，包括函数成员调用（§7.5.4）、强制转换表达式（§7.7.6）和赋值（§7.17）。

预定义的隐式转换总是成功且从不抛出异常。设计良好的用户定义隐式转换也应表现出这些特征。

就转换而言，类型 *对象* 和 *动态* 被视为等效。但是，动态转换（§6.1.8 和 §6.2.6）仅适用于类型 *动态* 的表达式（§4.7）。

### 6.1.1 标识转换

标识转换从任何类型转换为相同的类型。此转换的存在是为了使已经具有所需类型的实体可以说可以转换为该类型。

因为 *对象* 和 *动态* 被视为等效，所以 *对象* 和 *动态* 之间存在标识转换，以及在将所有 *动态* 替换为 *对象* 后相同的构造类型之间存在标识转换。

> **弗拉基米尔·列舍特尼科夫** 因此，标识转换是对称的：如果类型 T 到类型 S 有标识转换，那么类型 S 到类型 T 也有标识转换。如果两种类型之间存在标识转换，它们始终具有相同的运行时表示。例如，List<object[]> 和 List<dynamic[]> 在运行时都表示为 List<object[]>。

> **比尔·瓦格纳** 这是 *动态* 类型的一个重要属性。这意味着 List<object> 和 List<dynamic> 等类型具有标识转换。您可以将 *对象* 类型的集合转换为 *动态* 类型的集合。此外，这种标识关系不存在于 *动态* 与任何从 *对象* 派生的类型之间。也就是说，List<string> 和 List<dynamic> 不具有标识转换。

#### 6.1.2 隐式数值转换

隐式数值转换如下：

- 从 sbyte 到 short、int、long、float、double 或 decimal。
- 从 byte 到 short、ushort、int、uint、long、ulong、float、double 或 decimal。
- 从 short 到 int、long、float、double 或 decimal。
- 从 ushort 到 int、uint、long、ulong、float、double 或 decimal。
- 从 int 到 long、float、double 或 decimal。
- 从 uint 到 long、ulong、float、double 或 decimal。
- 从 long 到 float、double 或 decimal。
- 从 ulong 到 float、double 或 decimal。
- 从 char 到 ushort、int、uint、long、ulong、float、double 或 decimal。
- 从 float 到 double。

从 int、uint、long 或 ulong 到 float 以及从 long 或 ulong 到 double 的转换可能会导致精度丢失，但绝不会导致数量级丢失。其他隐式数值转换绝不会丢失任何信息。

没有到 char 类型的隐式转换，因此其他整型类型的值不会自动转换为 char 类型。

#### 6.1.3 隐式枚举转换

隐式枚举转换允许将十进制整数字面量 0 转换为任何枚举类型，以及转换为任何基础类型为枚举类型的可空类型。在后一种情况下，转换通过转换为基础枚举类型并包装结果来计算（§4.1.10）。

> **埃里克·利佩特** 此问题对于表示一组标志的枚举尤其重要。为了符合 CLR 准则，打算用作标志的枚举类型最好标记为 [Flags] 特性，并将“None”值设置为零。但对于不符合这些标准的枚举，能够直接赋值为零而无需强制转换也是件好事。关于枚举类型的正确使用，还有更多的注意事项和禁忌。有关详细信息，请参阅“Framework Design Guidelines”中的第 4.8 节。微软的 C# 实现允许任何常量零转换为任何枚举，而不仅仅是字面量常量零。此次规范的轻微违反是出于历史原因。

> **约瑟夫·阿尔巴哈里** 枚举类型的默认值为 0，因此赋值为字面量 0 提供了一种将枚举变量重置为其默认值的一致方式。对于可组合的基于标志的枚举，0 表示“无标志。”

#### 6.1.4 隐式可空转换

预定义的隐式转换（作用于非可空值类型）也可以与这些类型的可空形式一起使用。对于每个从非可空值类型 S 转换为非可空值类型 T 的预定义隐式标识转换和数值转换，都存在以下隐式可空转换：

- 从 S? 到 T? 的隐式转换。
- 从 S 到 T? 的隐式转换。

基于从 S 到 T 的基础转换的隐式可空转换的求值过程如下：

- 如果可空转换是从 S? 到 T?：
  - 如果源值为 null（HasValue 属性为 false），则结果为类型 T? 的 null 值。
  - 否则，转换按以下顺序求值：从 `S?` 到 `S` 的解包，随后是从 `S` 到 `T` 的基础转换，随后是从 `T` 到 `T?` 的包装（§4.1.10）。
- 如果可空转换是从 `S` 到 `T?`，则转换按以下顺序求值：从 `S` 到 `T` 的基础转换，随后是从 `T` 到 `T?` 的包装。

#### 6.1.5 null 字面量转换

从 `null` 字面量到任何可空类型都存在隐式转换。此转换生成给定可空类型的 `null` 值（§4.1.10）。

#### 6.1.6 隐式引用转换

隐式引用转换如下：

- 从任何引用类型 S 到 `object` 和 `dynamic`。
- 从任何类类型 S 到任何类类型 T，前提是 S 派生自 T。
- 从任何类类型 S 到任何接口类型 T，前提是 S 实现 T。
- 从任何接口类型 S 到任何接口类型 T，前提是 S 派生自 T。

- 从具有元素类型 $S_e$ 的数组类型 S 到具有元素类型 $T_e$ 的数组类型 T，前提是以下所有条件均为真：
  - S 和 T 仅在元素类型上不同。换句话说，S 和 T 具有相同的维数。
  - $S_e$ 和 $T_e$ 都是引用类型。
  - 从 $S_e$ 到 $T_e$ 存在隐式引用转换。

> **比尔·瓦格纳** 由于 $S_e$ 和 $T_e$ 必须都是引用类型，因此数值类型的数组不允许进行数组转换。

> **弗拉基米尔·列舍特尼科夫** 实际上，微软 C# 编译器不会检查 $S_e$ 和 $T_e$ 是否为引用类型；它只检查从 $S_e$ 到 $T_e$ 的隐式转换是否被归类为隐式引用转换。这一区别非常微妙，但它允许在类型参数的数组之间进行隐式转换。请注意，在以下示例中，类型参数 T 甚至在正式上不被认为是引用类型（§10.1.5），尽管它在运行时始终是引用类型：

```
T[] Foo<T,S>(S[] x) where S : class, T
{
    return x;
}
```




> > **埃里克·利佩特** 协变数组转换是对 CLI 和 C# 的一项有争议的添加。这种转换会破坏数组的类型安全。你可能会认为可以将 Turtle 放入 Animals 数组中，但将 Giraffes 数组隐式转换为类型为 Animals 数组的表达式是合法的。当你尝试将 Turtle 添加到该对象时，运行时环境将禁止从 Turtle 到 Giraffe 的转换。因此，将 Turtle 放入 Animals 数组有时是**不**合法的，并且你要等到运行时才会知道这一事实。编译器无法捕获此类错误。
> >
> > 在此类场景下，将转换描述为表示保留型或表示改变型（而非隐式或显式）会很有用。CLI 对协变数组转换的规则要求，从源类型到目标类型的转换在运行时保留表示。例如，将 10 个整数的数组转换为 10 个双精度浮点数的数组，最终会为每个 double 分配内存，因此无法廉价地“原地”完成。相比之下，将 Giraffes 数组转换为 Animals 数组在运行时保留数组中每个元素的表示，从而保留数组本身的表示。
> >
> > 因为引用转换始终保留表示，C# 语言将显式和隐式协变数组转换限制为元素类型之间为引用转换的情况。CLR 还允许其他表示保留转换，例如 `int[]` 到 `uint[]`。

- 从任何数组类型到 System.Array 及其实现的接口。
- 从一维数组类型 S[] 到 System.Collections.Generic.IList<T> 及其基接口，前提是存在从 S 到 T 的隐式标识转换或引用转换。
- 从任何委托类型到 System.Delegate 及其实现的接口。
- 从 null 字面量到任何引用类型。
- 从任何引用类型到引用类型 T，前提是它存在到引用类型 T₀ 的隐式标识转换或引用转换，且 T₀ 到 T 存在标识转换。

> > **弗拉基米尔·列舍特尼科夫** 例如，存在从 List<object> 到 ICollection<dynamic> 的隐式引用转换。

- 从任何引用类型到接口或委托类型 T，前提是它存在到接口或委托类型 T₀ 的隐式标识转换或引用转换，且 T₀ 可以协变转换（§13.1.3.2）到 T。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_218_0.png)

弗拉基米尔·列舍特尼科夫 例如，存在从 `List<string>` 到 `IEnumerable<object>` 的隐式引用转换。

- 涉及已知为引用类型的类型参数的隐式转换。有关涉及类型参数的隐式转换的更多详细信息，请参见 §6.1.10。

隐式引用转换是那些可以证明始终成功且因此不需要运行时检查的 *引用类型* 之间的转换。

引用转换（无论是隐式还是显式）永远不会更改被转换对象的引用标识。换句话说，虽然引用转换可能更改引用的 *类型*，但它永远不会更改被引用对象的 *类型* 或 *值*。

## 6.1.7 装箱转换

装箱转换允许 *值类型* 隐式转换为引用类型。从任何 *非可空值类型* 到 `object` 和 `dynamic`、到 `System.ValueType` 以及到 *非可空值类型* 实现的任何 *接口类型* 都存在装箱转换。此外，*枚举类型* 可以转换为类型 `System.Enum`。

当且仅当从基础 *非可空值类型* 到引用类型存在装箱转换时，才从 *可空类型* 到引用类型存在装箱转换。

如果值类型到接口类型 `Iₙ` 存在装箱转换，且 `Iₙ` 到 `I` 存在标识转换，则值类型到接口类型 `I` 存在装箱转换。

如果值类型到接口或委托类型 `Iₙ` 存在装箱转换，且 `Iₙ` 可以协变转换（§13.1.3.2）到 `I`，则值类型到接口类型 `I` 存在装箱转换。

对 *非可空值类型* 的值进行装箱包括分配对象实例并将 *值类型* 值复制到该实例中。结构可以装箱到类型 `System.ValueType`，因为它是所有结构的基类（§11.3.2）。

对 *可空类型* 的值进行装箱的过程如下：

- 如果源值为 null（HasValue 属性为 `false`），则结果为目标类型的 null 引用。
- 否则，结果是对通过解包和装箱源值生成的装箱 `T` 的引用。

装箱转换在 §4.3.1 中有进一步描述。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_219_0.png)

## 6.1.8 隐式动态转换

从类型 `dynamic` 的表达式到任何类型 T 都存在隐式动态转换。该转换是动态绑定的（§7.2.2），这意味着将在运行时从表达式的运行时类型到 T 查找隐式转换。如果未找到转换，则会引发运行时异常。

> **弗拉基米尔·列舍特尼科夫** 这并不意味着从 **类型** `dynamic` 到任何类型 T 都存在隐式转换——在某些重载解析场景中这是一个重要的区别：
> 
> ```csharp
> class A
> {
>     static void Foo(string x) { }
>     static void Foo(dynamic x) { }
> 
>     static void Main()
>     {
>         Foo(null);
>     }
> }
> ```
> 
> 重载的 `Foo(string x)` 优于 `Foo(dynamic x)`，因为存在从 `string` 到 `dynamic` 的隐式转换，但 *不* 存在从 `dynamic` 到 `string` 的隐式转换。

请注意，此隐式转换看似违反了 §6.1 开头的建议，即隐式转换永远不应导致异常。然而，导致异常的并非转换本身，而是 *查找* 转换的过程。运行时异常的风险是使用动态绑定所固有的。如果不希望对转换进行动态绑定，可以先将表达式转换为 `object`，再转换为所需类型。

以下示例说明了隐式动态转换：

```csharp
object o = "object";
dynamic d = "dynamic";

string s1 = o; // Fails at compile time: no conversion exists
string s2 = d; // Compiles and succeeds at runtime
int i = d; // Compiles but fails at runtime: no conversion exists
```

对 s2 和 i 的赋值都使用了隐式动态转换，其中操作的绑定被推迟到运行时。在运行时，将从 d 的运行时类型 `string` 到目标类型查找隐式转换。找到了到 `string` 的转换，但未找到到 `int` 的转换。

## 6.1.9 隐式常量表达式转换

隐式常量表达式转换允许以下转换：

- 类型 `int` 的 *常量表达式* (§7.19) 可以转换为类型 `byte`、`sbyte`、`short`、`ushort`、`uint` 或 `ulong`，前提是 *常量表达式* 的值在目标类型的范围内。

> **乔恩·斯凯特** C# 在这方面的方法比 Java 更灵活：Java 仅允许将隐式常量表达式转换作为赋值转换。例如，以下代码在 C# 中是合法的，但等效的 Java 代码将无法编译，因为整数表达式 10 不会转换为 byte：
> 
> ```csharp
> void MethodTakingByte(byte b) { ... }
> ...
> // 在另一个方法中
> MethodTakingByte(10);
> ```

- 类型 `long` 的 *常量表达式* 可以转换为类型 `ulong`，前提是 *常量表达式* 的值不是负数。

## 6.1.10 涉及类型参数的隐式转换

对于给定的类型参数 T，存在以下隐式转换：

- 从 T 到其有效基类 C，从 T 到 C 的任何基类，以及从 T 到 C 实现的任何接口。在运行时，如果 T 是值类型，则转换作为装箱转换执行。否则，转换作为隐式引用转换或标识转换执行。
- 从 T 到 T 的有效接口集中的接口类型 I，以及从 T 到 I 的任何基接口。在运行时，如果 T 是值类型，则转换作为装箱转换执行。否则，转换作为隐式引用转换或标识转换执行。
- 从 T 到类型参数 U，前提是 T 依赖于 U（§10.1.5）。在运行时，如果 U 是值类型，则 T 和 U 必然是相同的类型且不执行任何转换。否则，如果 T 是值类型，则转换作为装箱转换执行。否则，转换作为隐式引用转换或标识转换执行。
- 从 null 字面量到 T，前提是 T 已知为引用类型。
- 从 T 到引用类型 I，前提是它存在到引用类型 S₀ 的隐式转换，且 S₀ 到 S 存在标识转换。在运行时，该转换的执行方式与到 S₀ 的转换相同。




# 6. 转换

从 T 到接口类型 I，如果它存在到接口或委托类型 Iₙ 的隐式转换，且 Iₙ 可以协变转换为 I（§13.1.3.2）。在运行时，如果 T 是值类型，则转换作为装箱转换执行。否则，转换作为隐式引用转换或标识转换执行。

如果已知 T 是引用类型（§10.1.5），则上述转换均被归类为隐式引用转换（§6.1.6）。如果 T 不确定是引用类型，则上述转换被归类为装箱转换（§6.1.7）。

### 6.1.11 用户定义的隐式转换

用户定义的隐式转换由可选的标准隐式转换、执行用户定义的隐式转换运算符，以及随后的另一个可选标准隐式转换组成。评估用户定义隐式转换的确切规则在 §6.4.4 中描述。

### 6.1.12 匿名函数转换和方法组转换

匿名函数和方法组本身没有类型，但可以隐式转换为委托类型或表达式树类型。匿名函数转换在 §6.5 中有更详细的描述，方法组转换在 §6.6 中描述。

## 6.2 显式转换

以下转换被归类为显式转换：

- 所有隐式转换。
- 显式数值转换。
- 显式枚举转换。
- 显式可空转换。
- 显式引用转换。
- 显式接口转换。
- 拆箱转换。
- 显式动态转换。
- 用户定义的显式转换。

显式转换可以出现在强制转换表达式中（§7.7.6）。

显式转换集包含所有隐式转换。这意味着允许冗余的强制转换表达式。

那些不是隐式转换的显式转换，是指无法证明始终会成功的转换、已知可能丢失信息的转换，以及跨越足够不同的类型域而需要显式标记的转换。

### 6.2.1 显式数值转换

显式数值转换是指从一种数值类型到另一种数值类型的转换，而这种隐式数值转换（§6.1.2）不存在：

- 从 sbyte 到 byte、ushort、uint、ulong 或 char。
- 从 byte 到 sbyte 和 char。
- 从 short 到 sbyte、byte、ushort、uint、ulong 或 char。
- 从 ushort 到 sbyte、byte、short 或 char。
- 从 int 到 sbyte、byte、short、ushort、uint、ulong 或 char。
- 从 uint 到 sbyte、byte、short、ushort、int 或 char。
- 从 long 到 sbyte、byte、short、ushort、int、uint、ulong 或 char。
- 从 ulong 到 sbyte、byte、short、ushort、int、uint、long 或 char。
- 从 char 到 sbyte、byte 或 short。
- 从 float 到 sbyte、byte、short、ushort、int、uint、long、ulong、char 或 decimal。
- 从 double 到 sbyte、byte、short、ushort、int、uint、long、ulong、char、float 或 decimal。
- 从 decimal 到 sbyte、byte、short、ushort、int、uint、long、ulong、char、float 或 double。

由于显式转换包含所有隐式和显式数值转换，因此始终可以使用强制转换表达式（§7.7.6）将任何数值类型转换为任何其他数值类型。

显式数值转换可能会丢失信息或可能引发异常。显式数值转换的处理方式如下：

- 对于从一种整型到另一种整型的转换，处理取决于转换所在的溢出检查上下文（§7.6.12）：
  - 在 checked 上下文中，如果源操作数的值在目标类型范围内，则转换成功；但如果源操作数的值超出目标类型范围，则抛出 System.OverflowException。
  - 在 unchecked 上下文中，转换始终成功，并按以下方式进行：
    - 如果源类型大于目标类型，则通过丢弃源值的“额外”最高有效位来截断源值。然后将结果视为目标类型的值。
    - 如果源类型小于目标类型，则源值将进行符号扩展或零扩展，使其与目标类型大小相同。如果源类型是有符号的，则使用符号扩展；如果源类型是无符号的，则使用零扩展。然后将结果视为目标类型的值。
    - 如果源类型与目标类型大小相同，则将源值视为目标类型的值。

- 对于从 decimal 到整型的转换，源值向零舍入到最接近的整数值，该整数值成为转换结果。如果结果整数值超出目标类型范围，则抛出 System.OverflowException。

- 对于从 float 或 double 到整型的转换，处理取决于转换所在的溢出检查上下文（§7.6.12）：
  - 在 checked 上下文中，转换按以下方式进行：
    - 如果操作数的值是 NaN 或无穷大，则抛出 System.OverflowException。
    - 否则，将源操作数向零舍入到最接近的整数值。如果该整数值在目标类型范围内，则该值为转换结果。
    - 否则，抛出 System.OverflowException。
  - 在 unchecked 上下文中，转换始终成功，并按以下方式进行：
    - 如果操作数的值是 NaN 或无穷大，则转换结果为目标类型的未指定值。
    - 否则，将源操作数向零舍入到最接近的整数值。如果该整数值在目标类型范围内，则该值为转换结果。
    - 否则，转换结果为目标类型的未指定值。

- 对于从 double 到 float 的转换，double 值将舍入到最接近的 float 值。如果 double 值太小无法表示为 float，则结果变为正零或负零。如果 double 值太大无法表示为 float，则结果变为正无穷大或负无穷大。如果 double 值是 NaN，则结果也是 NaN。

- 对于从 float 或 double 到 decimal 的转换，源值将转换为 decimal 表示，并在需要时舍入到小数点后第 28 位的最近数字（§4.1.7）。如果源值太小无法表示为 decimal，则结果变为零。如果源值是 NaN、无穷大或太大无法表示为 decimal，则抛出 System.OverflowException。

- 对于从 decimal 到 float 或 double 的转换，decimal 值将舍入到最接近的 double 或 float 值。虽然此转换可能会丢失精度，但绝不会引发异常。

> JOSEPH ALBAHARI 实数到整数转换中的向零舍入行为高效但并非总是最有用的方法。例如，在这种方案下，(int) 3.9 的结果为 3，而非 4。C# 不提供内置机制来转换为最接近的整数；此功能留给外部库。在 Microsoft 的 .NET Framework 中，静态 Convert 类通过 ToInt32 等方法提供此功能。

### 6.2.2 显式枚举转换

显式枚举转换如下：

- 从 sbyte、byte、short、ushort、int、uint、long、ulong、char、float、double 或 decimal 到任何枚举类型。
- 从任何枚举类型到 sbyte、byte、short、ushort、int、uint、long、ulong、char、float、double 或 decimal。
- 从任何枚举类型到任何其他枚举类型。

两种类型之间的显式枚举转换的处理方式是：将参与的任何枚举类型视为该枚举类型的基础类型，然后在生成的类型之间执行隐式或显式数值转换。例如，给定基础类型为 int 的枚举类型 E，从 E 到 byte 的转换将作为从 int 到 byte 的显式数值转换（§6.2.1）来处理，而从 byte 到 E 的转换将作为从 byte 到 int 的隐式数值转换（§6.1.2）来处理。

### 6.2.3 显式可空转换

显式可空转换允许作用于非可空值类型的预定义显式转换也用于这些类型的可空形式。对于每个从非可空值类型 S 转换为非可空值类型 T 的预定义显式转换（§6.1.1、§6.1.2、§6.1.3、§6.2.1 和 §6.2.2），存在以下可空转换：



- 从 S? 到 T? 的显式转换。
- 从 S 到 T? 的显式转换。
- 从 S? 到 T 的显式转换。

基于从 S 到 T 的基础转换的可空转换求值过程如下：

- 如果可空转换是从 S? 到 T?：
  - 如果源值为 null（HasValue 属性为 false），则结果是类型 T? 的 null 值。
  - 否则，转换求值过程为：先从 S? 解包为 S，再执行从 S 到 T 的基础转换，最后从 T 包装为 T?。
- 如果可空转换是从 S 到 T?，则转换求值过程为：先执行从 S 到 T 的基础转换，再从 T 包装为 T?。
- 如果可空转换是从 S? 到 T，则转换求值过程为：先从 S? 解包为 S，再执行从 S 到 T 的基础转换。

请注意，如果尝试解包一个为 null 的可空值，将会抛出异常。

### 6.2.4 显式引用转换

显式引用转换如下：

- 从 object 和 dynamic 到任何其他引用类型。
- 从任何类类型 S 到任何类类型 T，前提是 S 是 T 的基类。
- 从任何类类型 S 到任何接口类型 T，前提是 S 未密封且 S 未实现 T。
- 从任何接口类型 S 到任何类类型 T，前提是 T 未密封或 T 实现 S。
- 从任何接口类型 S 到任何接口类型 T，前提是 S 未从 T 派生。
- 从带有元素类型 Se 的数组类型 S 到带有元素类型 Te 的数组类型 T，前提是以下全部条件均为 true：
  - S 和 T 仅在元素类型上不同。换句话说，S 和 T 具有相同的维数。
  - Se 和 Te 均为引用类型。
  - 存在从 Se 到 Te 的显式引用转换。

> **VLADIMIR RESHETNIKOV** Microsoft C# 编译器不会检查 **Se** 和 **Te** 是否为 *引用类型*；它仅检查从 **Se** 到 **Te** 的显式转换是否被归类为显式 **引用** 转换。有关详细信息，请参见 §6.1.6 中的相应注释。

- 从 **System.Array** 及其实现的接口到任何 *数组类型*。
- 从一维数组类型 **S[]** 到 **System.Collections.Generic.IList<T>** 及其基接口，前提是存在从 **S** 到 **T** 的显式引用转换。
- 从 **System.Collections.Generic.IList<S>** 及其基接口到一维数组类型 **T[]**，前提是存在从 **S** 到 **T** 的显式标识或引用转换。
- 从 **System.Delegate** 及其实现的接口到任何 *委托类型*。
- 从引用类型 **T0** 到引用类型 **T**，前提是它存在到引用类型 **T0** 的显式引用转换，且 **T0** 具有到 **T** 的标识转换。
- 从引用类型到接口或委托类型 **T**，前提是它存在到接口或委托类型 **T0** 的显式引用转换，且 **T0** 可协变转换为 **T** 或 **T** 可协变转换为 **T0**（§13.1.3.2）。
- 从 **D<S1, ..., Sn>** 到 **D<T1, ..., Tn>**，其中 **D<X1, ..., Xn>** 是泛型委托类型，**D<S1, ..., Sn>** 与 **D<T1, ..., Tn>** 不兼容或不相同，并且对于 **D** 的每个类型参数 **Xi** 都满足以下条件：
  - 如果 **Xi** 是不变的，则 **Si** 与 **Ti** 相同。
  - 如果 **Xi** 是协变的，则存在从 **Si** 到 **Ti** 的隐式或显式标识或引用转换。
  - 如果 **Xi** 是逆变的，则 **Si** 和 **Ti** 要么相同，要么均为引用类型。

> **ERIC LIPPER** 此最后一点的理由是，你可能有一个类型为 **Action<S>** 的变量，其中 **S** 是包含 **Action<object>** 实例的引用类型。你可以 *隐式* 将 **Action<object>** 转换为 **Action<T>**，其中 **T** 是任何引用类型，因此你应该能够 *显式* 将 **Action<S>** 转换为 **Action<T>**，适用于任何引用类型 **S** 和 **T**。

- 涉及已知为引用类型的类型参数的显式转换。有关涉及类型参数的显式转换的更多详细信息，请参见 §6.2.6。

显式引用转换是那些需要运行时检查以确保其正确性的引用类型之间的转换。

# 6. 转换

为了使显式引用转换在运行时成功，源操作数的值必须为 null，或者源操作数引用的对象的 *实际* 类型必须是可以通过隐式引用转换（§6.1.6）或装箱转换（§6.1.7）转换为目标类型的类型。如果显式引用转换失败，将抛出 `System.InvalidCastException`。

隐式或显式的引用转换永远不会更改被转换对象的引用标识。换句话说，虽然引用转换可能更改引用的类型，但它永远不会更改被引用对象的类型或值。

### 6.2.5 拆箱转换

拆箱转换允许将引用类型显式转换为 *值类型*。从类型 `object`、`dynamic` 和 `System.ValueType` 到任何 *不可空值类型* 存在拆箱转换，并且从任何 *接口类型* 到任何实现该 *接口类型* 的 *不可空值类型* 存在拆箱转换。此外，类型 `System.Enum` 可以拆箱为任何 *枚举类型*。

如果从引用类型到 *可空类型* 的底层 *不可空值类型* 存在拆箱转换，则从引用类型到 *可空类型* 存在拆箱转换。

如果值类型 S 从接口类型 I₀ 存在拆箱转换，且 I₀ 具有到 I 的标识转换，则值类型 S 从接口类型 I 存在拆箱转换。

如果值类型 S 从接口或委托类型 I₀ 存在拆箱转换，且 I₀ 可协变转换为 I 或 I 可协变转换为 I₀（§13.1.3.2），则值类型 S 从接口类型 I 存在拆箱转换。

拆箱操作首先检查对象实例是否为给定 *值类型* 的装箱值，然后将值从实例中复制出来。将 null 引用拆箱为 *可空类型* 会产生 *可空类型* 的 null 值。结构体可以从类型 `System.ValueType` 拆箱，因为它是所有结构体的基类（§11.3.2）。

拆箱转换在 §4.3.2 中有进一步描述。

### 6.2.6 显式动态转换

从类型 `dynamic` 的表达式到任何类型 T 存在显式动态转换。该转换是动态绑定的（§7.2.2），这意味着将在运行时从表达式的运行时类型到 T 查找显式转换。如果未找到转换，将抛出运行时异常。

如果不希望动态绑定转换，可以先将表达式转换为 `object`，然后再转换为所需类型。

假定定义了以下类：

```
class C
{
    int i;
    public C(int i) { this.i = i; }
    public static explicit operator C(string s)
    {
        return new C(int.Parse(s));
    }
}
```

以下示例说明了显式动态转换：

```
object o = "1";
dynamic d = "2";
var c1 = (C)o; // Compiles, but explicit reference conversion fails
var c2 = (C)d; // Compiles and user-defined conversion succeeds
```

o 到 C 的最佳转换在编译时被确定为显式引用转换。这在运行时失败，因为 "1" 实际上不是 C。然而，d 到 C 作为显式动态转换会被推迟到运行时，在运行时会找到从 d 的运行时类型（string）到 C 的用户定义转换，并成功。

### 6.2.7 涉及类型参数的显式转换

对于给定的类型参数 T，存在以下显式转换：

- 从 T 的有效基类 C 到 T，以及从 C 的任何基类到 T。在运行时，如果 T 是值类型，则转换作为拆箱转换执行。否则，转换作为显式引用转换或标识转换执行。
- 从任何接口类型到 T。在运行时，如果 T 是值类型，则转换作为拆箱转换执行。否则，转换作为显式引用转换或标识转换执行。
- 从 T 到任何接口类型 I，前提是不存在从 T 到 I 的隐式转换。在运行时，如果 T 是值类型，则转换作为装箱转换后跟显式引用转换执行。否则，转换作为显式引用转换或标识转换执行。
- 从类型参数 U 到 T，前提是 T 依赖于 U（§10.1.5）。在运行时，如果 U 是值类型，则 T 和 U 必然是相同的类型且不执行任何转换。否则，如果 T 是值类型，则转换作为拆箱转换执行。否则，转换作为显式引用转换或标识转换执行。





如果 T 已知是引用类型，则所有这些转换都被归类为显式引用转换（§6.2.4）。如果 T *不是* 已知是引用类型，则这些转换被归类为拆箱转换（§6.2.5）。

> **JOSEPH ALBAHARI** 涉及类型参数的转换行为可以通过以下方法进一步说明：
> 
> `static T Cast<T>(object value) { return (T)value; }`
> 
> 此方法可以执行引用转换或拆箱，或用户定义的转换：
> 
> ```
> string s = Cast<string>("s"); // Okay - reference conversion
> int i = Cast<int>(3); // Okay - unboxing
> long l = Cast<long>(3); // InvalidCastException: attempts
> // an unboxing instead of an
> // int->long numeric conversion
> ```
> 
> 在方法 System.Linq.Enumerable.Cast 中也会出现完全相同的情况，它是 Microsoft LINQ 实现中的标准查询运算符。

上述规则不允许从非受限类型参数直接显式转换为非接口类型，这可能令人惊讶。此规则的原因是防止混淆并使此类转换的语义清晰明了。例如，请考虑以下声明：

```
class X<T>
{
    public static long F(T t) {
        return (long)t; // Error
    }
}
```

如果允许将 t 直接显式转换为 int，人们可能会轻易期望 X<int>.F(7) 返回 7l。但实际上不会，因为标准数值转换仅在绑定时类型已知为数值类型时才会被考虑。为了使语义清晰，上述示例必须改为编写：

```
class X<T>
{
    public static long F(T t) {
        return (long)(object)t; // Okay, but works only when T is long
    }
}
```

此代码现在可以编译，但执行 X<int>.F(7) 将在运行时抛出异常，因为装箱的 int 不能直接转换为 long。

## 6.2.8 用户定义的显式转换

用户定义的显式转换由可选的标准显式转换、执行用户定义的隐式或显式转换运算符，以及随后的另一个可选标准显式转换组成。评估用户定义显式转换的确切规则在 §6.4.5 中描述。

> > **ERIC LIPPERT** “夹击”用户定义转换的转换是显式转换，因此它们本身也可能失败。因此，用户定义的显式转换在运行时有三个潜在的故障点，而不仅仅是一个。
> >
> > 即便如此，至少这些夹击的转换本身永远不是用户定义的转换。例如，如果存在从 X 到 Y 的用户定义显式转换，以及从 Y 到 Z 的用户定义显式转换，那么尝试将 X 转换为 Z 将不会成功。
> >
> > 话虽如此，在人为构造的场景中，显式转换链可能会变得相当长。例如，考虑一个结构体 Foo，它具有从 Foo? 到 decimal 的用户定义显式转换。对类型为 Foo 的表达式到类型 int? 的强制转换将把 Foo 转换为 Foo?，然后把 Foo? 转换为 decimal，再把 decimal 转换为 int，最后把 int 转换为 int?。

## 6.3 标准转换

标准转换是那些作为用户定义转换一部分可能出现的预定义转换。

### 6.3.1 标准隐式转换

以下隐式转换被归类为标准隐式转换：

- 标识转换（§6.1.1）。
- 隐式数值转换（§6.1.2）。
- 隐式可空转换（§6.1.4）。
- 隐式引用转换（§6.1.6）。
- 装箱转换（§6.1.7）。
- 隐式常量表达式转换（§6.1.8）。
- 涉及类型参数的隐式转换（§6.1.10）。

标准隐式转换明确排除了用户定义的隐式转换。

# 6. 转换

### 6.3.2 标准显式转换

标准显式转换包括所有标准隐式转换，加上存在相反标准隐式转换的显式转换子集。换句话说，如果存在从类型 A 到类型 B 的标准隐式转换，那么就存在从类型 A 到类型 B 以及从类型 B 到类型 A 的标准显式转换。

> VLADIMIR RESHETNIKOV 例如，从 `double` 到 `decimal` 以及从 `decimal` 到 `double` 的预定义显式数值转换不是标准显式转换。

## 6.4 用户定义的转换

C# 允许通过*用户定义的转换*来扩展预定义的隐式和显式转换。用户定义的转换通过在类和结构体类型中声明转换运算符（§10.10.3）来引入。

> BILL WAGNER 一般来说，转换意味着多种类型在某种程度上可以互换。这一概念反过来意味着，一种或多种类型可能并非必需。在编写更多转换方法时，请考虑是否可能创建了多个服务于相同目的的类型。
> 
> 为引用类型编写转换时，请务必保持这样的属性：引用转换的结果始终引用与源相同的对象。

### 6.4.1 允许的用户定义转换

C# 只允许声明某些用户定义的转换。特别是，不可能重新定义已存在的隐式或显式转换。

对于给定的源类型 S 和目标类型 T，如果 S 或 T 是可空类型，则让 S₀ 和 T₀ 分别指代其底层类型；否则，S₀ 和 T₀ 分别等于 S 和 T。只有当以下所有条件都为真时，类或结构体才被允许声明从源类型 S 到目标类型 T 的转换：

- S₀ 和 T₀ 是不同的类型。
- S₀ 或 T₀ 之一是进行运算符声明的类或结构体类型。
- S₀ 和 T₀ 都不是接口类型。
- 除用户定义的转换外，不存在从 S 到 T 或从 T 到 S 的转换。

适用于用户定义转换的限制在 §10.10.3 中进一步讨论。

### 6.4.2 提升的转换运算符

给定一个从非可空值类型 S 转换为非可空值类型 T 的用户定义转换运算符，存在一个提升的转换运算符，它从 S? 转换为 T?。此提升的转换运算符执行从 S? 到 S 的解包，随后执行从 S 到 T 的用户定义转换，再执行从 T 到 T? 的封装，但 null 值的 S? 会直接转换为 null 值的 T?。

提升的转换运算符与其底层用户定义转换运算符具有相同的隐式或显式分类。“用户定义的转换”这一术语适用于用户定义和提升的转换运算符的使用。

### 6.4.3 用户定义转换的求值

用户定义的转换将一个值从其类型（称为源类型）转换为另一个类型（称为目标类型）。用户定义转换的求值核心在于为特定的源类型和目标类型找到最具体的用户定义转换运算符。此确定过程分为以下几个步骤：

- 查找将考虑其用户定义转换运算符的类和结构体集合。该集合由源类型及其基类以及目标类型及其基类组成（隐含假设是只有类和结构体可以声明用户定义运算符，且非类类型没有基类）。为此步骤，如果源类型或目标类型之一是可空类型，则改用其底层类型。

- 从该类型集合中，确定哪些用户定义和提升的转换运算符适用。要使转换运算符适用，必须能够从源执行标准转换（§6.3）到运算符的操作数类型，并且必须能够从运算符的结果类型执行标准转换到目标类型。

- 从适用的用户定义运算符集合中，确定哪个运算符明确是最具体的。一般而言，最具体的运算符是其操作数类型“最接近”源类型且其结果类型“最接近”目标类型的运算符。用户定义的转换运算符优先于提升的转换运算符。确定最具体用户定义转换运算符的确切规则在以下章节中定义。





一旦确定了最具体的用户定义转换运算符，用户定义转换的实际执行最多涉及三个步骤：

- 首先，如果需要，执行从源类型到用户定义或提升转换运算符的操作数类型的标准转换。
- 接下来，调用用户定义或提升转换运算符以执行转换。
- 最后，如果需要，执行从用户定义或提升转换运算符的结果类型到目标类型的标准转换。

用户定义转换的求值从不涉及多于一个用户定义或提升转换运算符。换句话说，从类型 S 到类型 T 的转换永远不会先执行从 S 到 X 的用户定义转换，然后再执行从 X 到 T 的用户定义转换。

用户定义隐式或显式转换求值的精确定义在以下章节中给出。定义使用以下术语：

- 如果存在从类型 A 到类型 B 的标准隐式转换（§6.3.1），且 A 和 B 都不是接口类型，则称 A 被 B 包含，且 B 包含 A。
- 在一组类型中，最包含的类型是包含集合中所有其他类型的那一个类型。如果没有单一类型包含所有其他类型，则该集合没有最包含的类型。用更直观的术语来说，最包含的类型是集合中“最大”的类型——即其他每个类型都可以隐式转换为的那一个类型。
- 在一组类型中，最被包含的类型是被集合中所有其他类型包含的那一个类型。如果没有单一类型被所有其他类型包含，则该集合没有最被包含的类型。用更直观的术语来说，最被包含的类型是集合中“最小”的类型——即可以隐式转换为其他每个类型的那一个类型。

> **BILL WAGNER** 你编写的转换运算符越多，就越有可能在转换之间引入歧义。这些歧义会使你的类更难以使用。

### 6.4.4 用户定义的隐式转换

从类型 S 到类型 T 的用户定义隐式转换按以下方式处理：

- 确定类型 S<sub>b</sub> 和 T<sub>b</sub>。如果 S 和 T 是可空类型，则 S<sub>b</sub> 和 T<sub>b</sub> 是它们的基础类型；否则，S<sub>b</sub> 和 T<sub>b</sub> 分别等于 S 和 T。
- 查找将考虑用户定义转换运算符的类型集合 D。该集合由 S<sub>b</sub>（如果 S<sub>b</sub> 是类或结构）、S<sub>b</sub> 的基类（如果 S<sub>b</sub> 是类）和 T<sub>b</sub>（如果 T<sub>b</sub> 是类或结构）组成。
- 查找适用的用户定义和提升转换运算符集合 U。该集合由 D 中的类或结构声明的、从包含 S 的类型转换为被 T 包含的类型的用户定义和提升隐式转换运算符组成。如果 U 为空，则转换未定义，并发生编译时错误。
- 查找 U 中运算符的最具体源类型 S<sub>x</sub>：
  - 如果 U 中的任何运算符从 S 转换，则 S<sub>x</sub> 是 S。
  - 否则，S<sub>x</sub> 是 U 中运算符的源类型组合集合中最被包含的类型。如果无法找到恰好一个最被包含的类型，则转换存在歧义，并发生编译时错误。
- 查找 U 中运算符的最具体目标类型 T<sub>x</sub>：
  - 如果 U 中的任何运算符转换为 T，则 T<sub>x</sub> 是 T。
  - 否则，T<sub>x</sub> 是 U 中运算符的目标类型组合集合中最包含的类型。如果无法找到恰好一个最包含的类型，则转换存在歧义，并发生编译时错误。
- 查找最具体的转换运算符：
  - 如果 U 包含恰好一个从 S<sub>x</sub> 转换为 T<sub>x</sub> 的用户定义转换运算符，则此为最具体的转换运算符。
  - 否则，如果 U 包含恰好一个从 S<sub>x</sub> 转换为 T<sub>x</sub> 的提升转换运算符，则此为最具体的转换运算符。
  - 否则，转换存在歧义，并发生编译时错误。
- 最后，应用转换：
  - 如果 S 不是 S<sub>x</sub>，则执行从 S 到 S<sub>x</sub> 的标准隐式转换。
  - 调用最具体的转换运算符以从 S<sub>x</sub> 转换为 T<sub>x</sub>。
  - 如果 T<sub>x</sub> 不是 T，则执行从 T<sub>x</sub> 到 T 的标准隐式转换。

# 6. 转换

### 6.4.5 用户定义的显式转换

从类型 S 到类型 T 的用户定义显式转换按以下方式处理：

- 确定类型 $S_0$ 和 $T_0$。如果 S 或 T 是可空类型，则 $S_0$ 和 $T_0$ 是它们各自的基础类型；否则，$S_0$ 和 $T_0$ 分别等于 S 和 T。
- 查找将考虑用户定义转换运算符的类型集合 D。该集合由 $S_0$（如果 $S_0$ 是类或结构）、$S_0$ 的基类（如果 $S_0$ 是类）、$T_0$（如果 $T_0$ 是类或结构）和 $T_0$ 的基类（如果 $T_0$ 是类）组成。
- 查找适用的用户定义和提升转换运算符集合 U。该集合由 D 中的类或结构声明的、从包含 S 或被 S 包含的类型转换为包含 T 或被 T 包含的类型的用户定义和提升隐式或显式转换运算符组成。如果 U 为空，则转换未定义，并发生编译时错误。
- 查找 U 中运算符的最具体源类型 $S_\nu$：
  - 如果 U 中的任何运算符从 S 转换，则 $S_\nu$ 是 S。
  - 否则，如果 U 中的任何运算符从包含 S 的类型转换，则 $S_\nu$ 是那些运算符的源类型组合集合中最被包含的类型。如果无法找到最被包含的类型，则转换存在歧义，并发生编译时错误。
  - 否则，$S_\nu$ 是 U 中运算符的源类型组合集合中最包含的类型。如果无法找到恰好一个最包含的类型，则转换存在歧义，并发生编译时错误。
- 查找 U 中运算符的最具体目标类型 $T_\nu$：
  - 如果 U 中的任何运算符转换为 T，则 $T_\nu$ 是 T。
  - 否则，如果 U 中的任何运算符转换为被 T 包含的类型，则 $T_\nu$ 是那些运算符的目标类型组合集合中最包含的类型。如果无法找到恰好一个最包含的类型，则转换存在歧义，并发生编译时错误。
  - 否则，$T_\nu$ 是 U 中运算符的目标类型组合集合中最被包含的类型。如果无法找到最被包含的类型，则转换存在歧义，并发生编译时错误。
- 查找最具体的转换运算符：
  - 如果 U 包含恰好一个从 $S_\nu$ 转换为 $T_\nu$ 的用户定义转换运算符，则此为最具体的转换运算符。
  - 否则，如果 U 包含恰好一个从 $S_\nu$ 转换为 $T_\nu$ 的提升转换运算符，则此为最具体的转换运算符。
  - 否则，转换存在歧义，并发生编译时错误。
- 最后，应用转换：
  - 如果 S 不是 $S_\nu$，则执行从 S 到 $S_\nu$ 的标准显式转换。
  - 调用最具体的用户定义转换运算符以从 $S_\nu$ 转换为 $T_\nu$。
  - 如果 $T_\nu$ 不是 T，则执行从 $T_\nu$ 到 T 的标准显式转换。

### 6.5 匿名函数转换

*匿名方法表达式*或*lambda 表达式*被归类为匿名函数（§7.15）。该表达式没有类型，但可以隐式转换为兼容的委托类型或表达式树类型。具体来说，委托类型 **D** 与匿名函数 **F** 兼容，前提是：

- 如果 **F** 包含*匿名函数签名*，则 **D** 和 **F** 具有相同数量的参数。
- 如果 **F** 不包含*匿名函数签名*，则 **D** 可以有零个或多个任何类型的参数，只要 **D** 的任何参数都没有 `out` 参数修饰符。
- 如果 **F** 具有显式类型的参数列表，则 **D** 中的每个参数都与 **F** 中对应的参数具有相同的类型和修饰符。

> Vladimir Reshetnikov 此规则有一个例外：如果委托类型 D 具有带 `params` 修饰符的参数，则 F 中对应的参数允许（且要求）没有任何修饰符。

- 如果 **F** 具有隐式类型的参数列表，则 **D** 没有 `ref` 或 `out` 参数。
- 如果 **F** 具有 `void` 返回类型且 **F** 的主体是表达式，当为 **F** 的每个参数赋予 **D** 中对应参数的类型时，**F** 的主体是一个有效表达式（关于 §7），该表达式将被允许作为*语句表达式*（§8.6）。
- 如果 **F** 具有 `void` 返回类型且 **F** 的主体是语句块，当为 **F** 的每个参数赋予 **D** 中对应参数的类型时，**F** 的主体是一个有效语句块（关于 §8.2），其中没有 return 语句指定表达式。
- 如果 **D** 具有非 void 返回类型且 **F** 的主体是表达式，当为 **F** 的每个参数赋予 **D** 中对应参数的类型时，**F** 的主体是一个有效表达式（关于 §7），该表达式可以隐式转换为 **D** 的返回类型。
- 如果 **D** 具有非 void 返回类型且 **F** 的主体是语句块，当为 **F** 的每个参数赋予 **D** 中对应参数的类型时，**F** 的主体是一个



# 6. 转换

valid statement block (with respect to §8.2) with a non-reachable end point in which each return statement specifies an expression that is implicitly convertible to the return type of D.

An expression tree type Expression<D> is compatible with an anonymous function F if the delegate type D is compatible with F.

> VLADIMIR RESHETNIKOV Only anonymous functions of the form lambda-expression can have implicit conversions to expression tree types (anonymous-method-expressions are never convertible to these types). But even existing conversions from lambda-expressions can fail at compile time.

Certain anonymous functions cannot be converted to expression tree types: Even though the conversion exists, it fails at compile time. This is the case if the anonymous expression contains one or more of the following constructs:

- Simple or compound assignment operators.
- A dynamically bound expression.

> VLADIMIR RESHETNIKOV The other constructs not supported in the current implementation include nested anonymous-method-expressions, lambda-expressions with statement bodies, lambda-expressions with ref or out parameters, base-access, multi-dimensional array initializers, named and optional parameters, implicit refs, and pointer operations.
>
> If you need to cast an expression of type dynamic to another type in an expression tree, you can either use as operator or cast the expression to object first.

The examples that follow use a generic delegate type Func<A,R>, which represents a function that takes an argument of type A and returns a value of type R:

```
delegate R Func<A,R>(A arg);
```

In the assignments

```
Func<int,int> f1 = x => x + 1; // Okay
Func<int,double> f2 = x => x + 1; // Okay
Func<double,int> f3 = x => x + 1; // Error
```

the parameter and return types of each anonymous function are determined from the type of the variable to which the anonymous function is assigned.

### 6.5 Anonymous Function Conversions

The first assignment successfully converts the anonymous function to the delegate type `Func<int,int>` because, when x is given type int, x + 1 is a valid expression that is implicitly convertible to type int.

Likewise, the second assignment successfully converts the anonymous function to the delegate type `Func<int,double>` because the result of x + 1 (of type int) is implicitly convertible to type double.

However, the third assignment generates a compile-time error because, when x is given type double, the result of x + 1 (of type double) is not implicitly convertible to type int.

Anonymous functions may influence overload resolution and may participate in type inference. See §7.5 for further details.

### 6.5.1 Evaluation of Anonymous Function Conversions to Delegate Types

Conversion of an anonymous function to a delegate type produces a delegate instance that references the anonymous function and the (possibly empty) set of captured outer variables that are active at the time of the evaluation. When the delegate is invoked, the body of the anonymous function is executed. The code in the body is executed using the set of captured outer variables referenced by the delegate.

The invocation list of a delegate produced from an anonymous function contains a single entry. The exact target object and target method of the delegate are unspecified. In particular, it is unspecified whether the target object of the delegate is null, the this value of the enclosing function member, or some other object.

Conversions of semantically identical anonymous functions with the same (possibly empty) set of captured outer variable instances to the same delegate types are permitted (but not required) to return the same delegate instance. The term “semantically identical” is used here to mean that execution of the anonymous functions will, in all cases, produce the same effects given the same arguments. This rule permits code such as the following to be optimized.

```
delegate double Function(double x);

class Test
{
    static double[] Apply(double[] a, Function f) {
        double[] result = new double[a.Length];
        for (int i = 0; i < a.Length; i++) result[i] = f(a[i]);
        return result;
    }

    static void F(double[] a, double[] b) {
        a = Apply(a, (double x) => Math.Sin(x));
        b = Apply(b, (double y) => Math.Sin(y));
        ...
    }
}
```

Since the two anonymous function delegates have the same (empty) set of captured outer variables, and since the anonymous functions are semantically identical, the compiler is permitted to have the delegates refer to the same target method. Indeed, the compiler is permitted to return the very same delegate instance from both anonymous function expressions.

> **JON SKEET** This *potential* optimization is somewhat dangerous when one considers the prospect of combining and removing delegates—which is particularly important when it comes to events. Consider this piece of code:
>
> button.Click += (sender, args) => Console.WriteLine("Clicked");
> button.Click -= (sender, args) => Console.WriteLine("Clicked");
>
> Assuming a simple event implementation, what will be the result? Either the button’s Click event will have the same event handlers it had before or it will have one additional event handler. Beware of “optimizations” that change behavior significantly.

> **VLADIMIR RESHETNIKOV** The Microsoft C# compiler does not cache delegate instances within generic methods.

### 6.5.2 Evaluation of Anonymous Function Conversions to Expression Tree Types

Conversion of an anonymous function to an expression tree type produces an expression tree (§4.6). More precisely, evaluation of the anonymous function conversion leads to the construction of an object structure that represents the structure of the anonymous function itself. The precise structure of the expression tree, as well as the exact process for creating it, are implementation defined.

> **VLADIMIR RESHETNIKOV** Like a delegate, an expression tree can have a set of captured outer variables.

### 6.5.3 Implementation Example

This section describes a possible implementation of anonymous function conversions in terms of other C# constructs. The implementation described here is based on the same principles used by the Microsoft C# compiler, but it is by no means a mandated implementation, nor is it the only one possible. It only briefly mentions conversions to expression trees, as their exact semantics are outside the scope of this specification.

The remainder of this section gives several examples of code that contains anonymous functions with different characteristics. For each example, a corresponding translation to code that uses only other C# constructs is provided. In the examples, the identifier D is assumed to represent the following delegate type:

```
public delegate void D();
```

The simplest form of an anonymous function is one that captures no outer variables:

```
class Test
{
    static void F() {
        D d = () => { Console.WriteLine("test"); };
    }
}
```

This can be translated to a delegate instantiation that references a compiler-generated static method in which the code of the anonymous function is placed:

```
class Test
{
    static void F() {
        D d = new D(__Method1);
    }

    static void __Method1() {
        Console.WriteLine("test");
    }
}
```

In the following example, the anonymous function references instance members of this:

```
class Test
{
    int x;

    void F() {
        D d = () => { Console.WriteLine(x); };
    }
}
```

This can be translated to a compiler-generated instance method containing the code of the anonymous function:

```
class Test
{
    int x;

    void F() {
        D d = new D(__Method1);
    }

    void __Method1() {
        Console.WriteLine(x);
    }
}
```

In this example, the anonymous function captures a local variable:

```
class Test
{
    void F() {
        int y = 123;
        D d = () => { Console.WriteLine(y); };
    }
}
```

The lifetime of the local variable must now be extended to at least the lifetime of the anonymous function delegate. This can be achieved by “hoisting” the local variable into a field of a compiler-generated class. Instantiation of the local variable (§7.15.5.2) then corresponds to creating an instance of the compiler generated class, and accessing the local variable corresponds to accessing a field in the instance of the compiler-generated class. Furthermore, the anonymous function becomes an instance method of the compiler-generated class:

```
class Test
{
    void F() {
        __locals1 __locals1 = new __locals1();
        __locals1.y = 123;
        D d = new D(__locals1.__Method1);
    }

    class __locals1
    {
        public int y;
        public void __Method1() {
            Console.WriteLine(y);
        }
    }
}
```

Finally, the following anonymous function captures *this* as well as two local variables with different lifetimes:

```
class Test
{
    int x;

    void F() {
        int y = 123;
        for (int i = 0; i < 10; i++) {
            int z = i * 2;
            D d = () => { Console.WriteLine(x + y + z); };
        }
    }
}
```





这里，为每个捕获局部变量的语句块创建一个编译器生成的类，这样不同块中的局部变量可以拥有独立的生命周期。`__Locals2` 的实例（内部语句块的编译器生成类）包含局部变量 z 和一个引用 `__Locals1` 实例的字段。`__Locals1` 的实例（外部语句块的编译器生成类）包含局部变量 y 和一个引用封闭函数成员的 this 的字段。使用这些数据结构，可以通过 `__Locals2` 的实例访问所有捕获的外部变量，因此匿名函数的代码可以实现为该类的实例方法。

> **BILL WAGNER** 如果 F() 返回 D 的实例，则此函数捕获的所有变量的生命周期都将被延长。

```csharp
class Test
{
    void F()
    {
        __Locals1 __locals1 = new __Locals1();
        __locals1.__this = this;
        __locals1.y = 123;
        for (int i = 0; i < 10; i++)
        {
            __Locals2 __locals2 = new __Locals2();
            __locals2.__locals1 = __locals1;
            __locals2.z = i * 2;
            D d = new D(__locals2.__Method0);
        }
    }

    class __Locals1
    {
        public Test __this;
        public int y;
    }

    class __Locals2
    {
        public __Locals1 __locals1;
        public int z;

        public void __Method0() {
            Console.WriteLine(__locals1.__this.x + __locals1.y + z);
        }
    }
}
```

此处用于捕获局部变量的相同技术也可用于将匿名函数转换为表达式树。对编译器生成对象的引用可以存储在表达式树中，对局部变量的访问可以表示为对这些对象的字段访问。这种方法的优点是允许“提升”的局部变量在委托和表达式树之间共享。

> **ERIC LIPPERT** 这种实现技术的一个缺点（也是许多具有类似闭包语义的语言的许多实现所共享的一个缺点）是，同一方法中两个不同的匿名函数分别捕获两个不同的局部变量，会导致这两个变量的生命周期都延长以匹配生命周期最长的委托的生命周期。

假设你有两个局部变量 expensive 和 cheap，以及两个委托，每个委托分别捕获一个变量：

```csharp
D longlived = ()=>cheap;
D shortlived = ()=>expensive;
```

expensive 的生命周期至少与 longlived 所引用的对象的生命周期一样长，即使 expensive 并未被 longlived 实际使用。更复杂的实现会将捕获的变量划分为单独的编译器生成的类，从而避免此问题。

## 6.6 方法组转换

从方法组（§7.1）到兼容委托类型存在隐式转换（§6.1）。给定委托类型 D 和被归类为方法组的表达式 E，如果 E 包含至少一个方法，该方法在其普通形式（§7.5.3.1）下适用于使用 D 的参数类型和修饰符构造的参数列表，则从 E 到 D 存在隐式转换，如下文所述。

下文描述了从方法组 E 到委托类型 D 的转换的编译时应用。请注意，从 E 到 D 存在隐式转换并不保证转换的编译时应用会无错误地成功。

> **VLADIMIR RESHETNIKOV** 特别是，重载解析可能会选择签名中包含委托类型的最佳函数成员，而将方法组作为相应参数的隐式转换到该委托类型可能会导致编译时错误。例如，这种情况可能发生在重载解析无法在该组中找到单一最佳方法时。即使找到了最佳方法，其类型参数上的约束可能被违反，或者该方法可能与委托类型不兼容，或者它可能是在静态上下文中引用的实例方法。

- 将选择单个方法 `M`，对应于形式为 `E(A)` 的方法调用（§7.6.5.1），并进行以下修改：
  - 参数列表 `A` 是表达式列表，每个表达式都被归类为变量，并具有 `D` 的 *形式参数列表* 中对应参数的类型和修饰符（ref 或 out）。
  - 考虑的候选方法仅限于在其普通形式（§7.5.3.1）下适用的方法，而不包括仅在其展开形式下适用的方法。

- 如果 §7.6.5.1 的算法产生错误，则会发生编译时错误。否则，该算法会产生与 `D` 具有相同参数数量的单个最佳方法 `M`，并认为转换存在。

- 所选方法 `M` 必须与委托类型 `D` 兼容（§15.2）；否则，会发生编译时错误。

- 如果所选方法 `M` 是实例方法，则与 `E` 关联的实例表达式确定委托的目标对象。

- 如果所选方法 `M` 是扩展方法（通过对实例表达式的成员访问表示），则该实例表达式确定委托的目标对象。

- 转换的结果是类型 `D` 的值——即，一个新创建的委托，它引用所选方法和目标对象。

请注意，如果 §7.6.5.1 的算法未能找到实例方法但成功将 `E(A)` 的调用作为扩展方法调用（§7.6.5.2）进行处理，则此过程可能导致创建指向扩展方法的委托。这样创建的委托会捕获扩展方法及其第一个参数。

> **VLADIMIR RESHETNIKOV** 如果转换为委托类型的扩展方法的第一个参数是值类型或未知为引用类型的类型参数（§10.1.5），则会发生编译时错误。

如果将在 `System.Nullable<T>` 中声明的实例方法转换为委托类型，也会发生编译时错误。

以下示例演示方法组转换：

```csharp
delegate string D1(object o);
delegate object D2(string s);
delegate object D3();
delegate string D4(object o, params object[] a);
```

# 6. 转换

```csharp
delegate string D5(int i);

class Test
{
    static string F(object o) {...}
    static void G() {
        D1 d1 = F;      // Okay
        D2 d2 = F;      // Okay
        D3 d3 = F;      // Error: not applicable
        D4 d4 = F;      // Error: not applicable in normal form
        D5 d5 = F;      // Error: applicable but not compatible
    }
}
```

对 **d1** 的赋值将方法组 **F** 隐式转换为类型 **D1** 的值。

对 **d2** 的赋值展示了如何创建指向具有较少派生（逆变）参数类型和更多派生（协变）返回类型的方法的委托。

对 **d3** 的赋值展示了如果方法不适用，则不存在转换。

对 **d4** 的赋值展示了方法必须在其普通形式下适用。

对 **d5** 的赋值展示了委托和方法的参数及返回类型仅允许针对引用类型有所不同。

与所有其他隐式和显式转换一样，可以使用强制转换运算符显式执行方法组转换。因此，示例

```csharp
object obj = new EventHandler(myDialog,OkClick);
```

可以改写为

```csharp
object obj = (EventHandler)myDialog.OkClick;
```

方法组可能影响重载解析，并参与类型推断。有关详细信息，请参见 §7.5。

方法组转换的运行时求值过程如下：

- 如果编译时选定的方法是实例方法，或者它是作为实例方法访问的扩展方法，则委托的目标对象由与 *E* 关联的实例表达式确定：
  - 求值实例表达式。如果此求值导致异常，则不执行后续步骤。
  - 如果实例表达式是 *引用类型*，则实例表达式计算出的值成为目标对象。如果所选方法是实例方法



如果目标对象为 null，则会引发 System.NullReferenceException，并且不再执行后续步骤。

- 如果实例表达式是值类型，则执行装箱操作（§4.3.1）将值转换为对象，该对象成为目标对象。
- 否则，所选方法是静态方法调用的一部分，委托的目标对象为 null。
- 分配委托类型 D 的新实例。如果没有足够的可用内存来分配新实例，则会引发 System.OutOfMemoryException，并且不再执行后续步骤。

> **乔恩·斯凯特** 规范明确指出此时会创建新实例，这一事实阻止了一种潜在的优化。Microsoft C# 编译器能够缓存通过匿名函数创建的委托，前提是它们不捕获任何变量（包括 this）。对通过任何选择静态方法的方法组转换创建的委托进行同样的缓存在可行性上也是可行的——但规范禁止了此操作。

- 新的委托实例使用编译时确定的方法的引用和上面计算的目标对象的引用进行初始化。

本页故意留空

# 7. 表达式

表达式是运算符和操作数的序列。本章定义了操作数和运算符的语法、求值顺序以及表达式的含义。

## 7.1 表达式分类

表达式被分类为以下之一：

- 值。每个值都有一个关联的类型。
- 变量。每个变量都有一个关联类型——即变量的声明类型。

> > **弗拉基米尔·列舍特尼科夫** 在许多情况下，局部变量和 Lambda 表达式参数的类型可以由编译器推断，并且不需要始终在声明中显式指定。

- 命名空间。具有此分类的表达式只能出现在 _成员访问_（§7.6.4）的左侧。在任何其他上下文中，分类为命名空间的表达式会导致编译时错误。
- 类型。具有此分类的表达式只能出现在 _成员访问_（§7.6.4）的左侧，或作为 _as_ 运算符（§7.10.11）、_is_ 运算符（§7.10.10）或 _typeof_ 运算符（§7.6.11）的操作数。在任何其他上下文中，分类为类型的表达式会导致编译时错误。

> > **弗拉基米尔·列舍特尼科夫** 如果表达式分类为类型并出现在 _成员访问_ 的左侧，它永远不表示数组或指针类型。如果表达式表示类型参数，则始终会导致以后出现编译时错误。

- 方法组，即由成员查找（§7.4）产生的一组重载方法。方法组可能有一个关联的实例表达式和一个关联的类型参数列表。调用实例方法时，求值实例表达式的结果成为 this（§7.6.7）所表示的实例。方法组在调用表达式（§7.6.5）、委托创建表达式（§7.6.10.5）中以及作为 `is` 运算符的左侧是允许的，并且可以隐式转换为兼容的委托类型（§6.6）。在任何其他上下文中，分类为方法组的表达式会导致编译时错误。

> > **埃里克·利佩特** 方法组在 `is` 运算符左侧合法是一个略具误导性的特性。`is` 求值的结果始终为 false，即使方法组可转换为右侧的类型。

> > **弗拉基米尔·列舍特尼科夫** `is` 运算符左侧的方法组不能用于表达式树。

- null 文本。具有此分类的表达式可以隐式转换为引用类型或可空类型。
- 匿名函数。具有此分类的表达式可以隐式转换为兼容的委托类型或表达式树类型。

> > **埃里克·利佩特** 方法组、匿名函数和 null 文本都是没有类型的表达式。这些不寻常的表达式只能在可以从上下文中推断出类型时使用。

- 属性访问。每个属性访问都有一个关联类型——即属性的类型。此外，属性访问可能具有一个关联的实例表达式。调用实例属性访问的访问器（get 或 set 块）时，求值实例表达式的结果成为 this（§7.6.7）所表示的实例。
- 事件访问。每个事件访问都有一个关联类型——即事件的类型。此外，事件访问可能具有一个关联的实例表达式。事件访问可以作为 `+=` 和 `-=` 运算符（§7.17.3）的左操作数出现。在任何其他上下文中，分类为事件访问的表达式会导致编译时错误。

- 索引器访问。每个索引器访问都有一个关联类型——即索引器的元素类型。此外，索引器访问具有一个关联的实例表达式和一个关联的参数列表。调用索引器访问的访问器（get 或 set 块）时，求值实例表达式的结果成为 this（§7.6.7）所表示的实例，求值参数列表的结果成为调用的参数列表。
- 无。当表达式是返回类型为 void 的方法调用时会发生这种情况。分类为无的表达式仅在语句表达式（§8.6）的上下文中有效。

表达式的最终结果永远不是命名空间、类型、方法组或事件访问。相反，如上所述，这些表达式类别是仅在特定上下文中允许的中间构造。

属性访问或索引器访问始终通过调用 get 访问器或 set 访问器重新分类为值。具体调用哪个访问器由属性或索引器访问的上下文决定：如果访问是赋值的目标，则调用 set 访问器以分配新值（§7.17.1）。否则，调用 get 访问器以获取当前值（§7.11）。

### 7.1.1 表达式的值

大多数涉及表达式的构造最终都要求表达式表示一个值。在这种情况下，如果实际表达式表示命名空间、类型、方法组或无，则会发生编译时错误。但是，如果表达式表示属性访问、索引器访问或变量，则属性、索引器或变量的值会被隐式替换：

- 变量的值只是变量所标识存储位置中当前存储的值。在获取变量的值之前，必须认为该变量已明确赋值（§5.3）；否则，会发生编译时错误。
- 属性访问表达式的值通过调用属性的 get 访问器获取。如果属性没有 get 访问器，则会发生编译时错误。否则，将执行函数成员调用（§7.5.4），调用结果成为属性访问表达式的值。
- 索引器访问表达式的值通过调用索引器的 get 访问器获取。如果索引器没有 get 访问器，则会发生编译时错误。否则，将使用与索引器访问表达式关联的参数列表执行函数成员调用（§7.5.4），调用结果成为索引器访问表达式的值。

> **弗拉基米尔·列舍特尼科夫**
> 如果属性或索引器具有 *get 访问器*，但访问器具有可访问性修饰符且在当前上下文中不可访问，则会发生编译时错误。

### 7.2 静态绑定和动态绑定

根据组成表达式（参数、操作数、接收者）的类型或值来确定操作含义的过程通常称为 *绑定*。例如，方法调用的含义基于接收者和参数的类型来确定。运算符的含义基于其操作数的类型来确定。

在 C# 中，操作的含义通常在编译时根据其组成表达式的编译时类型来确定。同样，如果表达式包含 *错误*，编译器会检测并报告该错误。这种方法称为 *静态绑定*。

但是，如果表达式是 *动态表达式*（即具有 *dynamic* 类型），这表明它参与的任何绑定都应基于其运行时类型（即它在运行时所表示对象的 *实际* 类型），而不是其在编译时具有的类型。因此，此类操作的绑定被推迟到程序运行期间要执行操作的时间。这称为 *动态绑定*。

当操作被动态绑定时，编译器几乎不执行或不执行检查。相反，如果运行时绑定失败，错误会作为异常在运行时报告。

C# 中以下操作受绑定约束：

- 成员访问：`e.M`
- 方法调用：`e.M(e_1, ..., e_n)`
- 委托调用：`e(e_1, ..., e_n)`
- 元素访问：`e[e_1, ..., e_n]`
- 对象创建：`new C(e_1, ..., e_n)`
- 重载的一元运算符：`+`、`-`、`!`、`++`、`--`、`true`、`false`
- 重载的二元运算符：`+`、`-`、`*`、`/`、`%`、`&`、`&&`、`|`、`||`、`?`、`?`、`?`、`<<`、`>>`、`==`、`!=`、`>`、`<`、`>=`、`<=`
- 赋值运算符：`=`、`+=`、`-=`、`*=`、`/=`、`%=`、`&=`、`|=`、`^=`、`<<=`、`>>=`
- 隐式和显式转换





当不涉及动态表达式时，C# 默认使用静态绑定，这意味着在选择过程中使用构成表达式的编译时类型。但是，当上述操作中的某个构成表达式是动态表达式时，该操作将改为动态绑定。

### 7.2.1 绑定时间

静态绑定发生在编译时，而动态绑定发生在运行时。在以下各节中，术语_绑定时间_是指编译时或运行时，具体取决于绑定发生的时间。

以下示例说明了静态绑定和动态绑定以及绑定时间的概念：

```
object o = 5;
dynamic d = 5;

Console.WriteLine(5); // Static binding to Console.WriteLine(int)
Console.WriteLine(o); // Static binding to Console.WriteLine(object)
Console.WriteLine(d); // Dynamic binding to Console.WriteLine(object)
```

前两个调用是静态绑定的：Console.WriteLine 的重载是根据其参数的编译时类型选择的。因此，绑定时间是_编译时_。

第三个调用是动态绑定的：Console.WriteLine 的重载是根据其参数的运行时类型选择的。之所以会这样，是因为参数是一个动态表达式——其编译时类型是 dynamic。因此，第三个调用的绑定时间是_运行时_。

> **比尔·瓦格纳** 许多人将动态绑定与类型推断混淆。类型推断是静态绑定的。编译器在编译时确定类型。例如：
> 
> ```csharp
> var i = 5; // I am an int (Compiler performs type inference)
> Console.WriteLine(i); // Static binding to Console.WriteLine(int)
> ```
> 
> 编译器推断 i 是一个整数。对变量 i 的所有绑定都使用静态绑定。

### 7.2.2 动态绑定

动态绑定的目的是允许 C# 程序与_动态对象_进行交互——即不遵循 C# 类型系统常规规则的对象。动态对象可能来自具有不同类型系统的其他编程语言，也可能是以编程方式设置以针对不同操作实现其自身绑定语义的对象。

> 埃里克·利珀特 此类对象的主要激励示例包括 (1) 来自 IronPython、IronRuby、JScript 等动态语言的对象；(2) 来自“扩展”对象模型的对象，这些模型强调在运行时添加新属性，例如 Internet Explorer 文档对象模型和其他基于标记的对象模型；以及 (3) 旧版 COM 对象，例如 Microsoft Office 对象模型。此处的意图是使专业 C# 开发人员更容易与这些系统进行互操作；我们的绝对意图不是将 C# 转变为类似 JScript 的动态语言。

动态对象实现其自身语义的机制是由实现定义的。动态对象实现特定接口（同样由实现定义），以向 C# 运行时发出信号，表明它们具有特殊语义。因此，每当对动态对象的操作被动态绑定时，它们自身的绑定语义（而非本文档中指定的 C# 语义）将生效。

> 埃里克·利珀特 Microsoft 为此功能实际选择的机制与 IronPython 和其他 DLR 语言用于使其动态分析和分发高效的机制相同。动态操作会编译为对 DLR 对象方法的调用，然后这些方法使用 C# 表达式绑定器的特殊运行时版本来构建表示动态操作的表达式树。这些表达式树随后被编译、缓存，并在下次执行调用站点时重复使用。

虽然动态绑定的目的是允许与动态对象进行互操作，但 C# 允许对所有对象（无论是否为动态对象）进行动态绑定。这有助于更平滑地集成动态对象，因为对它们的操作结果本身可能不是动态对象，但其类型在编译时对程序员来说仍然未知。此外，即使没有涉及的对象是动态对象，动态绑定也有助于消除容易出错的基于反射的代码。

> 埃里克·利珀特 C# 已经支持一种动态方法分发形式：从技术上讲，虚方法是一种动态分发形式，因为接收器的运行时类型用于确定确切调用哪个方法。尽管我们无意将 C# 转变为动态语言（如前所述），但至少有一种编程问题中动态分发非常有用：即“多重虚拟分发”问题。当你希望根据许多参数的运行时类型（而不仅仅是接收器）来选择调用哪个方法时，就会出现此问题。（使用访问者模式实现“双重虚拟”分发并不困难，但在具有多种参数类型的方法上实现运行时分发会变得笨拙。）

以下各节将详细说明语言中每个构造应用动态绑定的确切时间、应用哪种编译时检查（如果有）以及编译时结果和表达式分类是什么。

### 7.2.3 构成表达式的类型

当操作被静态绑定时，构成表达式（例如，接收器、参数、索引或操作数）的类型始终被视为该表达式的编译时类型。

当操作被动态绑定时，构成表达式的类型根据该构成表达式的编译时类型以不同方式确定：

- 编译时类型为 dynamic 的构成表达式被视为具有该表达式在运行时求值得到的实际值的类型。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_254_0.png)

- 编译时类型为类型参数的构成表达式被视为具有该类型参数在运行时绑定到的类型。

- 否则，构成表达式被视为具有其编译时类型。

# 7. 表达式

### 7.3 运算符

表达式由*操作数*和*运算符*构成。表达式的运算符指示要对操作数应用哪些操作。运算符示例包括 `+, -, *, /` 和 `new`。操作数示例包括字面量、字段、局部变量和表达式。

运算符有三种类型：

- *一元运算符。* 一元运算符接受一个操作数，并使用前缀表示法（例如 `-x`）或后缀表示法（例如 `x++`）。
- *二元运算符。* 二元运算符接受两个操作数，并且全部使用中缀表示法（例如 `x + y`）。
- *三元运算符。* 只存在一个三元运算符 `? :`；它接受三个操作数并使用中缀表示法（`c? x: y`）。

表达式中运算符的求值顺序由运算符的*优先级*和*结合性*确定（§7.3.1）。

表达式中的操作数按*从左到右*的顺序求值。例如，在 `f(i) + G(i++) * H(i)` 中，方法 `f` 使用 `i` 的旧值调用，然后方法 `G` 使用 `i` 的旧值调用，最后方法 `H` 使用 `i` 的新值调用。这与运算符优先级无关，也不相关。

某些运算符可以被*重载*。运算符重载允许为操作数中有一个或两个为用户定义的类或结构体类型的操作指定用户定义的运算符实现（§7.3.2）。

### 7.3.1 运算符优先级和结合性

当表达式包含多个运算符时，运算符的*优先级*控制各个运算符求值的顺序。例如，表达式 `x + y * z` 求值为 `x + (y * z)`，因为 `*` 运算符的优先级高于二元 `+` 运算符。运算符的优先级由其关联语法产生式的定义确定。例如，*加法表达式*由由 `+` 或 `-` 运算符分隔的一系列*乘法表达式*组成，因此 `+` 和 `-` 运算符的优先级低于 `*, /, and %` 运算符。

以下表格按优先级从高到低汇总了所有运算符：



| 章节 | 类别 | 运算符 |
| :--- | :--- | :--- |
| 7.6 | 主要 | `x.y f(x) a[x] x++ x-- new typeof default checked unchecked delegate` |
| 7.7 | 一元 | `+ - ! ~ ++x --x (T)x` |
| 7.8 | 乘法 | `* / %` |
| 7.8 | 加法 | `+ -` |
| 7.9 | 移位 | `<< >>` |
| 7.10 | 关系和类型测试 | `< <= >= is as` |
| 7.10 | 相等 | `== !=` |
| 7.11 | 逻辑 AND | `&` |
| 7.11 | 逻辑异或 | `^` |
| 7.11 | 逻辑 OR | `|` |
| 7.11 | 条件 AND | `&&` |
| 7.12 | 条件 OR | `||` |
| 7.12 | 空合并 | `??` |
| 7.14 | 条件 | `? :` |
| 7.17, 7.15 | 赋值和 lambda 表达式 | `= *= /= %= += -= <<= >>= &= ^= |= =>` |

当操作数出现在两个优先级相同的运算符之间时，运算符的结合性控制操作执行的顺序：

- 除了赋值运算符外，所有二元运算符都是左结合的，意味着操作从左到右执行。例如，x + y + z 被求值为 (x + y) + z。

- 赋值运算符和条件运算符 (?) 是右结合的，意味着操作从右到左执行。例如，x = y = z 被求值为 x = (y = z)。

可以使用括号控制优先级和结合性。例如，x + y * z 先将 y 乘以 z，然后将结果加到 x 上，但 (x + y) * z 先将 x 和 y 相加，然后将结果乘以 z。

> **CHRIS SELLS** 我不太喜欢依赖运算符优先级才能正确执行的程序。当执行顺序存疑时，请将表达式用括号括起来。括号不会影响编译输出（除非你可能修复了一个 bug），但它们使代码对人类读者来说更容易理解。

> **JESSE LIBERTY** 我认为即使更进一步，*始终*将表达式用括号括起来也没有害处。你可能对意图毫不怀疑，但不得不维护你代码的可怜程序员不应该为了理解代码而去查运算符优先级。如果括号的数量本身就令人困惑，请考虑使用临时变量将语句拆分为多个语句。

> **ERIC LIPPERT** 优先级、结合性、括号和执行顺序之间的关系可能令人困惑。*操作数*始终严格按从左到右的顺序求值。这些求值结果的组合方式受*优先级、结合性和括号*的影响。y 和 z 在 x 之前求值的情况*绝对* *不* 成立。是的，乘法在加法之前计算，但 *x* 的求值发生在乘法*之前*。

## 7.3.2 运算符重载

所有一元和二元运算符都有预定义实现，在任何表达式中都自动可用。除了预定义实现外，还可以通过在类和结构体（§10.10）中包含 *operator* 声明来引入用户定义实现。用户定义的运算符实现*始终*优先于预定义运算符实现：只有在不存在适用的用户定义运算符实现时，才会考虑预定义运算符实现，如 §7.3.3 和 §7.3.4 中所述。

可重载的一元运算符如下：

```
+ - ! ~ ++ -- true false
```

虽然 **true** 和 **false** 在表达式中未显式使用（因此未包含在 §7.3.1 的优先级表中），但它们被视为运算符，因为它们在多个表达式上下文中被调用：布尔表达式（§7.20）和涉及条件（§7.14）以及条件逻辑运算符（§7.12）的表达式。

可重载的二元运算符如下：

```
+ - * / % & | ^ << >> == != > < >= <=
```

只有上述运算符可以重载。特别是，无法重载成员访问、方法调用，或 `,` `&&` `||` `??` `?:` `.=`, `checked` `unchecked` `new` `typeof` `default` `as` 和 `is` 运算符。

当重载二元运算符时，相应的赋值运算符（如果有）也会被隐式重载。例如，对运算符 `*` 的重载也是对运算符 `*=` 的重载。这在 §7.17.2 中进一步描述。请注意，赋值运算符本身 (`=`) 不能重载。赋值始终执行将值简单按位复制到变量中。

强制转换操作，例如 `(T) x`，通过提供用户定义的转换（§6.4）来重载。

元素访问，例如 `a[x]`，不被视为可重载运算符。相反，用户定义的索引通过索引器（§10.9）来支持。

在表达式中，运算符使用运算符表示法引用；在声明中，运算符使用函数表示法引用。下表显示了一元和二元运算符的运算符表示法与函数表示法之间的关系。在第一个条目中，*op* 表示任何可重载的一元前缀运算符。在第二个条目中，*op* 表示一元后缀 `++` 和 `--` 运算符。在第三个条目中，*op* 表示任何可重载的二元运算符。

| 运算符表示法 | 函数表示法 |
| :--- | :--- |
| *op* x | operator op(x) |
| x op | operator op(x) |
| x op y | operator op(x, y) |

用户定义的运算符声明始终要求至少一个参数是包含运算符声明的类或结构体类型。因此，用户定义的运算符不可能与预定义运算符具有相同的签名。

7. 表达式

用户定义的运算符声明不能修改运算符的语法、优先级或结合性。例如，/ 运算符始终是二元运算符，始终具有 §7.3.1 指定的优先级，并且始终是左结合的。

虽然用户定义的运算符可以执行任何它想要的计算，但强烈不鼓励生成与直觉预期不同结果的实现。例如，operator == 的实现应比较两个操作数的相等性并返回适当的 bool 结果。

> “BILL WAGNER 除了遵循此规则外，您还应将用户定义运算符的使用限制在那些对使用您代码的绝大多数开发人员来说操作显而易见的情况下。”

> “ERIC LIPPERT 可重载运算符本质上都是数学或逻辑运算符。如果您正在构建矩阵、向量等数学对象的库，请随意创建用户定义运算符。但请抵制创建“可爱”运算符的诱惑，例如“客户加订单生成发票。””

§7.6 至 §7.12 中各个运算符的描述指定了运算符的预定义实现以及适用于每个运算符的任何其他规则。描述中使用了一元运算符重载决议、二元运算符重载决议和数值提升等术语，其定义在以下各节中找到。

## 7.3.3 一元运算符重载决议

形式为 op x 或 x op 的操作（其中 op 是可重载的一元运算符，x 是类型 X 的表达式）按以下方式处理：

- 使用 §7.3.5 的规则确定 X 为操作 operator op(X) 提供的候选用户定义运算符集。

- 如果候选用户定义运算符集不为空，则此集成为操作的候选运算符集。否则，预定义的一元运算符 op 实现（包括其提升形式）成为操作的候选运算符集。给定运算符的预定义实现在运算符的描述中指定（§7.6 和 §7.7）。

- §7.5.3 的重载决议规则应用于候选运算符集，以根据参数列表 (x) 选择最佳运算符，此运算符成为



the result of the overload resolution process. If overload resolution fails to select a single best operator, a binding-time error occurs.

### 7.3.4 二元运算符重载解析

An operation of the form `x op y`, where `op` is an overloadable binary operator, `x` is an expression of type `X`, and `y` is an expression of type `Y`, is processed as follows:

- The set of candidate user-defined operators provided by `X` and `Y` for the operation `operator op(x, y)` is determined. The set consists of the union of the candidate operators provided by `X` and the candidate operators provided by `Y`, each determined using the rules of §7.3.5. If `X` and `Y` are the same type, or if `X` and `Y` are derived from a common base type, then shared candidate operators occur in the combined set only once.
- If the set of candidate user-defined operators is not empty, then this becomes the set of candidate operators for the operation. Otherwise, the pre-defined binary `operator op` implementations, including their lifted forms, become the set of candidate operators for the operation. The predefined implementations of a given operator are specified in the description of the operator (§7.8 through §7.12).
- The overload resolution rules of §7.5.3 are applied to the set of candidate operators to select the best operator with respect to the argument list `(x, y)`, and this operator becomes the result of the overload resolution process. If overload resolution fails to select a single best operator, a binding-time error occurs.

### 7.3.5 候选用户定义运算符

Given a type `T` and a candidate operator `op(A)`, where `op` is an overloadable operator and `A` is an argument list, the set of candidate user-defined operators provided by `T` for operator `op(A)` is determined as follows:

- Determine the type `Tₒ`. If `T` is a nullable type, `Tₒ` is its underlying type; otherwise, `Tₒ` is equal to `T`.
- For all `operator op` declarations in `T`, and all lifted forms of such operators, if at least one operator is applicable (§7.5.3.1) with respect to the argument list `A`, then the set of candidate operators consists of all such applicable operators in `Tₒ`.
- Otherwise, if `Tₒ` is `object`, the set of candidate operators is empty.
- Otherwise, the set of candidate operators provided by `Tₒ` is the set of candidate operators provided by the direct base class of `Tₒ`, or the effective base class of `Tₒ` if `Tₒ` is a type parameter.

### 7.3.6 数值提升

Numeric promotion consists of automatically performing certain implicit conversions of the operands of the predefined unary and binary numeric operators. Numeric promotion is not a distinct mechanism, but rather an effect of applying overload resolution to the predefined operators. Numeric promotion specifically does not affect evaluation of user-defined operators, although user-defined operators can be implemented to exhibit similar effects.

As an example of numeric promotion, consider the predefined implementations of the binary * operator:

```c++
int operator *(int x, int y);
uint operator *(uint x, uint y);
long operator *(long x, long y);
ulong operator *(ulong x, ulong y);
float operator *(float x, float y);
double operator *(double x, double y);
decimal operator *(decimal x, decimal y);
```

When overload resolution rules (§7.5.3) are applied to this set of operators, the effect is to select the first of the operators for which implicit conversions exist from the operand types. For example, for the operation b * s, where b is a byte and s is a short, overload resolution selects operator * (int, int) as the best operator. Thus the effect is that b and s are converted to int, and the type of the result is int. Likewise, for the operation i * d, where i is an int and d is a double, overload resolution selects operator * (double, double) as the best operator.

### 7.3.6.1 一元数值提升

Unary numeric promotion occurs for the operands of the predefined +, -, and ~ unary operators. Unary numeric promotion simply consists of converting operands of type sbyte, byte, short, ushort, or char to type int. Additionally, for the unary - operator, unary numeric promotion converts operands of type uint to type long.

### 7.3.6.2 二元数值提升

Binary numeric promotion occurs for the operands of the predefined +, -, *, /, %, &, |, ^, ==, !=, >, <, >=, and <= binary operators. Binary numeric promotion implicitly converts both operands to a common type which, in case of the nonrelational operators, also becomes the result type of the operation. Binary numeric promotion consists of applying the following rules, in the order they appear here:

- If either operand is of type decimal, the other operand is converted to type decimal, or a binding-time error occurs if the other operand is of type float or double.
- Otherwise, if either operand is of type double, the other operand is converted to type double.
- Otherwise, if either operand is of type float, the other operand is converted to type float.
- Otherwise, if either operand is of type ulong, the other operand is converted to type ulong, or a binding-time error occurs if the other operand is of type sbyte, short, int, or long.
- Otherwise, if either operand is of type long, the other operand is converted to type long.
- Otherwise, if either operand is of type uint and the other operand is of type sbyte, short, or int, both operands are converted to type long.
- Otherwise, if either operand is of type uint, the other operand is converted to type uint.
- Otherwise, both operands are converted to type int.

Note that the first rule disallows any operations that mix the decimal type with the double and float types. The rule follows from the fact that there are no implicit conversions between the decimal type and the double and float types.

Also note that it is not possible for an operand to be of type ulong when the other operand is of a signed integral type. The reason is that no integral type exists that can represent the full range of ulong as well as the signed integral types.

In both of the above cases, a cast expression can be used to explicitly convert one operand to a type that is compatible with the other operand.

In the example

```
decimal AddPercent(decimal x, double percent) { return x * (1.0 + percent / 100.0); }
```

a binding-time error occurs because a decimal cannot be multiplied by a double. The error is resolved by explicitly converting the second operand to decimal, as follows:

```
decimal AddPercent(decimal x, double percent) { return x * (decimal)(1.0 + percent / 100.0); }
```

The predefined operators described in this section always promote the 8- and 16-bit integral types—namely, short, ushort, sbyte, and byte. A common trap is assigning the result of a calculation on these types back to an 8- or 16-bit integral:

```
byte a = 1, b = 2;
byte c = a + b;        // Compile-time error
```

In this case, the variables a and b are promoted to int, which requires an explicit cast to byte for the code to compile:

```
byte a = 1, b = 2;
byte c = (byte)(a + b);
```

### 7.3.7 提升运算符

*Lifted operators* permit predefined and user-defined operators that operate on non-nullable value types to also be used with nullable forms of those types. Lifted operators are constructed from predefined and user-defined operators that meet certain requirements, as described in the following list:

- For the unary operators

  ```
  + ++ -- ! ~
  ```

  a lifted form of an operator exists if the operand and result types are both non-nullable value types. The lifted form is constructed by adding a single ? modifier to the operand and result types. The lifted operator produces a null value if the operand is null. Otherwise, the lifted operator unwraps the operand, applies the underlying operator, and wraps the result.

- For the binary operators

  ```
  + - * / % & | ^ << >>
  ```

  a lifted form of an operator exists if the operand and result types are all non-nullable value types. The lifted form is constructed by adding a single ? modifier to each operand and result type. The lifted operator produces a null value if one or both operands are null (an exception being the & and | operators of the bool? type, as described in §7.11.3). Otherwise, the lifted operator unwraps the operands, applies the underlying operator, and wraps the result.

- For the equality operators

  ```
  == !=
  ```

  a lifted form of an operator exists if the operand types are both non-nullable value types and if the result type is bool. The lifted form is constructed by adding a single


对每个操作数类型添加修饰符。提升的运算符认为两个 null 值相等，null 值与任何非 null 值不相等。如果两个操作数都非 null，则提升的运算符会解包操作数，并将基础运算符应用于生成 `bool` 结果。

- 对于关系运算符
  - `<` `>` `<=` `>=`

如果操作数类型都是非可空值类型且结果类型为 `bool`，则存在运算符的提升形式。提升形式通过在每个操作数类型上添加单个 ? 修饰符来构造。如果一个或两个操作数为 null，则提升的运算符生成值 `false`。否则，提升的运算符会解包操作数，并将基础运算符应用于生成 `bool` 结果。

> **BILL WAGNER**
> 任何可空类型的默认值既不大于也不小于包含值的任何可空类型。

## 7.4 成员查找

成员查找是确定类型上下文中名称含义的过程。成员查找可以作为表达式中简单名称（§7.6.2）或成员访问（§7.6.4）求值的一部分发生。如果简单名称或成员访问作为调用表达式（§7.6.5.1）的主表达式出现，则该成员被认为被调用。

如果成员是方法或事件，或者它是委托类型（§15）或 dynamic 类型（§4.7）中的常量、字段或属性，则该成员被认为可调用。

成员查找不仅考虑成员的名称，还考虑成员的类型参数数量以及成员是否可访问。就成员查找而言，泛型方法和嵌套泛型类型具有其各自声明中指示的类型参数数量，而所有其他成员都有零个类型参数。

> **VLADIMIR RESHETNIKOV**
> 成员查找的结果永远不包含运算符、索引器、显式实现的接口成员、静态构造函数、实例构造函数、析构函数（终结器）或编译器生成的成员。虽然类型参数有助于其声明类型的声明空间，但它不是该类型的成员，因此不能是成员查找的结果。
> 成员查找返回静态成员和实例成员，无论访问形式如何。

# 7. 表达式

在类型 T 中对带有 K 个类型参数的名称 N 进行成员查找的处理过程如下：

- 首先，确定名为 N 的可访问成员集合：
  - 如果 T 是类型参数，则该集合是为 T 指定的每个主约束或次要约束（§10.1.5）的类型中名为 N 的可访问成员集合的并集，以及 object 中名为 N 的可访问成员集合。
  - 否则，该集合由 T 中所有名为 N 的可访问（§3.5）成员组成，包括继承的成员和 object 中名为 N 的可访问成员。如果 T 是构造类型，则成员集通过替换类型实参（如 §10.3.2 中所述）获得。包含 override 修饰符的成员从集合中排除。
- 接下来，如果 K 为零，则删除所有声明中包含类型参数的嵌套类型。如果 K 不为零，则删除所有类型参数数量不同的成员。请注意，当 K 为零时，带有类型参数的方法不会被删除，因为类型推断过程（§7.5.2）可能能够推断类型实参。
- 接下来，如果成员被 *调用*，则从集合中删除所有非 *可调用* 成员。

> > **VLADIMIR RESHETNIKOV** 此规则允许你调用扩展方法，即使在类型 T 中存在同名的非 `invokable` 实例成员。例如，即使集合具有类型为 int 的实例属性 Count，你也可以在集合上调用扩展方法 Count()。

- 接下来，删除被其他成员隐藏的成员。对集合中的每个成员 S.M（其中 S 是声明成员 M 的类型），应用以下规则：
  - 如果 M 是常量、字段、属性、事件或枚举成员，则从集合中删除 S 的基类型中声明的所有成员。
  - 如果 M 是类型声明，则从集合中删除 S 的基类型中声明的所有非类型成员，并删除 S 的基类型中声明的与 M 具有相同类型参数数量的所有类型声明。
  - 如果 M 是方法，则从集合中删除 S 的基类型中声明的所有非方法成员。

> > **VLADIMIR RESHETNIKOV** 此步骤中从集合删除的任何成员仍可能导致其他成员从集合中删除。因此，处理成员的顺序并不重要。

- 接下来，删除被类成员隐藏的接口成员。此步骤仅在 T 是类型参数且 T 同时具有 *object* 以外的有效基类和非空有效接口集（§10.1.5）时才有效。对集合中的每个成员 *S.M*（其中 *S* 是声明成员 *M* 的类型），如果 *S* 是 *object* 以外的类声明，则应用以下规则：
  - 如果 *M* 是常量、字段、属性、事件、枚举成员或类型声明，则从集合中删除接口声明中声明的所有成员。
  - 如果 *M* 是方法，则从集合中删除接口声明中声明的所有非方法成员，并删除接口声明中声明的与 *M* 具有相同签名的所有方法。
- 最后，在删除隐藏成员后，确定查找结果：
  - 如果集合由单个非方法成员组成，则该成员是查找结果。
  - 否则，如果集合仅包含方法，则此方法组是查找结果。
  - 否则，查找具有歧义，并发生绑定时错误。

> **VLADIMIR RESHETNIKOV** Microsoft C# 编译器在最后一种情况下更为宽松。如果集合同时包含方法和非方法，则会发出警告 CS0467，丢弃所有非方法，剩余方法组将成为查找结果。此行为在某些 COM 互操作场景中很有用。

对于类型参数和接口以外的类型中的成员查找，以及严格单继承接口（继承链中的每个接口恰好有 *零个或一个* 直接基接口）中的成员查找，查找规则的效果仅是派生成员隐藏具有相同名称或签名的基成员。此类单继承查找永远不会具有歧义。多继承接口中成员查找可能产生的歧义在 §13.2.5 中描述。

### 7.4.1 基类型

就成员查找而言，类型 T 被视为具有以下基类型：

- 如果 T 是 *object*，则 T 没有基类型。
- 如果 T 是 *enum-type*，则 T 的基类型是类类型 *System.Enum*、*System.ValueType* 和 *object*。
- 如果 T 是 *struct-type*，则 T 的基类型是类类型 `System.ValueType` 和 `object`。
- 如果 T 是 *class-type*，则 T 的基类型是 T 的基类，包括类类型 `object`。
- 如果 T 是 *interface-type*，则 T 的基类型是 T 的基接口和类类型 `object`。

> ERIC LIPPERT 这一点确保在接口类型的值上调用 `ToString()` 和 `System.Object` 的其他成员是合法的。在运行时，接口类型的任何值都将是 null 或继承自 `System.Object` 的对象，因此这是一个合理的选择。

- 如果 T 是 *array-type*，则 T 的基类型是类类型 `System.Array` 和 `object`。
- 如果 T 是 *delegate-type*，则 T 的基类型是类类型 `System.Delegate` 和 `object`。

## 7.5 函数成员

函数成员是包含可执行语句的成员。函数成员始终是类型的成员，不能是命名空间的成员。C# 定义了以下函数成员类别：

- 方法
- 属性
- 事件
- 索引器
- 用户定义的运算符
- 实例构造函数
- 静态构造函数
- 析构函数

除了析构函数和静态构造函数（无法显式调用）之外，函数成员中包含的语句通过函数成员调用来执行。编写函数成员调用的实际语法取决于特定的函数成员类别。




函数成员调用的参数列表（§7.5.1）为函数成员的参数提供实际值或变量引用。

泛型方法的调用可能采用类型推断来确定要传递给方法的类型参数集。此过程在§7.5.2中描述。

方法、索引器、运算符和实例构造函数的调用采用重载解析来确定要调用的候选函数成员集合中的哪一个。此过程在§7.5.3中描述。

一旦在绑定时（可能通过重载解析）识别出特定的函数成员，则调用该函数成员的实际运行时过程在§7.5.4中描述。

下表总结了涉及六类可显式调用的函数成员的构造中所发生的处理。在下表中，*e, x, y* 和 **值** 表示分类为变量或值的表达式，**T** 表示分类为类型的表达式，F 是方法的简单名称，P 是属性的简单名称。

| 构造 | 示例 | 说明 |
| :--- | :--- | :--- |
| 方法调用 | F(x, y) | 应用重载解析以选择包含类或结构体中最佳的方法 F。使用参数列表 (x, y) 调用该方法。如果该方法不是 `static`，则实例表达式为 **this**。 |
| | T.F(x, y) | 应用重载解析以选择类或结构体 T 中最佳的方法 F。如果该方法不是 `static`，则发生绑定时错误。使用参数列表 (x, y) 调用该方法。 |
| | e.F(x, y) | 应用重载解析以选择由 e 的类型给出的类、结构体或接口中最佳的方法 F。如果该方法是 `static`，则发生绑定时错误。使用实例表达式 e 和参数列表 (x, y) 调用该方法。 |

![](img/1951d9c1189743fdeb88db2cbfdf4aef_268_0.png)

# 7. 表达式

| 构造 | 示例 | 说明 |
| :--- | :--- | :--- |
| 属性访问 | P | 调用包含类或结构体中属性 P 的 get 访问器。如果 P 是只写的，则发生编译时错误。如果 P 不是 static，则实例表达式为 this。 |
| | P = value | 调用包含类或结构体中属性 P 的 set 访问器，并使用参数列表 (value)。如果 P 是只读的，则发生编译时错误。如果 P 不是 static，则实例表达式为 this。 |
| | T.P | 调用类或结构体 T 中属性 P 的 get 访问器。如果 P 不是 static 或 P 是只写的，则发生编译时错误。 |
| | T.P = value | 调用类或结构体 T 中属性 P 的 set 访问器，并使用参数列表 (value)。如果 P 不是 static 或 P 是只读的，则发生编译时错误。 |
| | e.P | 调用由 e 的类型给出的类、结构体或接口中属性 P 的 get 访问器，并使用实例表达式 e。如果 P 是 static 或 P 是只写的，则发生绑定时错误。 |
| | e.P = value | 调用由 e 的类型给出的类、结构体或接口中属性 P 的 set 访问器，并使用实例表达式 e 和参数列表 (value)。如果 P 是 static 或 P 是只读的，则发生绑定时错误。 |

| 构造 | 示例 | 说明 |
| :--- | :--- | :--- |
| 事件访问 | `E += value` | 调用包含类或结构体中事件 `E` 的 add 访问器。如果 `E` 不是 static，则实例表达式为 `this`。 |
| | `E -= value` | 调用包含类或结构体中事件 `E` 的 remove 访问器。如果 `E` 不是 static，则实例表达式为 `this`。 |
| | `T.E += value` | 调用类或结构体 `T` 中事件 `E` 的 add 访问器。如果 `E` 不是 static，则发生绑定时错误。 |
| | `T.E -= value` | 调用类或结构体 `T` 中事件 `E` 的 remove 访问器。如果 `E` 不是 static，则发生绑定时错误。 |
| | `e.E += value` | 调用由 `e` 的类型给出的类、结构体或接口中事件 `E` 的 add 访问器，并使用实例表达式 `e`。如果 `E` 是 static，则发生绑定时错误。 |
| | `e.E -= value` | 调用由 `e` 的类型给出的类、结构体或接口中事件 `E` 的 remove 访问器，并使用实例表达式 `e`。如果 `E` 是 static，则发生绑定时错误。 |
| 索引器访问 | `e[x, y]` | 应用重载解析以选择由 `e` 的类型给出的类、结构体或接口中最佳的索引器。使用实例表达式 `e` 和参数列表 (`x`, `y`) 调用索引器的 get 访问器。如果索引器是只写的，则发生绑定时错误。 |
| | `e[x, y] = value` | 应用重载解析以选择由 `e` 的类型给出的类、结构体或接口中最佳的索引器。使用实例表达式 `e` 和参数列表 (`x`, `y`, `value`) 调用索引器的 set 访问器。如果索引器是只读的，则发生绑定时错误。 |

![](img/1951d9c1189743fdeb88db2cbfdf4aef_270_0.png)

# 7. 表达式

| 构造 | 示例 | 说明 |
| :--- | :--- | :--- |
| 运算符调用 | ~x | 应用重载解析以选择由 x 的类型给出的类或结构体中最佳的一元运算符。使用参数列表 (x) 调用所选运算符。 |
| | x + y | 应用重载解析以选择由 x 和 y 的类型给出的类或结构体中最佳的二元运算符。使用参数列表 (x, y) 调用所选运算符。 |
| 实例构造函数调用 | new T(x, y) | 应用重载解析以选择类或结构体 T 中最佳的实例构造函数。使用参数列表 (x, y) 调用实例构造函数。 |

### 7.5.1 参数列表

每个函数成员和委托调用都包括一个参数列表，为函数成员的参数提供实际值或变量引用。指定函数成员调用的参数列表的语法取决于函数成员类别：

- 对于实例构造函数、方法、索引器和委托，参数按下文所述的 *参数列表* 指定。对于索引器，在调用 set 访问器时，参数列表还包括指定为赋值运算符右操作数的表达式。

> ► VLADIMIR RESHETNIKOV 此额外参数不参与索引器的重载解析。

- 对于属性，调用 get 访问器时参数列表为空，调用 set 访问器时参数列表由指定为赋值运算符右操作数的表达式组成。
- 对于事件，参数列表由指定为 += 或 -= 运算符右操作数的表达式组成。
- 对于用户定义的运算符，参数列表由一元运算符的单个操作数或二元运算符的两个操作数组成。

属性 (§10.7)、事件 (§10.8) 和用户定义的运算符 (§10.10) 的参数始终作为值参数 (§10.6.1.1) 传递。索引器 (§10.9) 的参数始终作为值参数 (§10.6.1.1) 或参数数组 (§10.6.1.4) 传递。这些类别的函数成员不支持引用参数和输出参数。

实例构造函数、方法、索引器或委托调用的参数按 *参数列表* 指定：

```
argument-list:
    argument
    argument-list    ,    argument

argument:
    argument-name_opt    argument-value

argument-name:
    identifier    :

argument-value:
    expression
    ref    variable-reference
    out    variable-reference
```

*参数列表* 由一个或多个 *参数* 组成，用逗号分隔。每个参数由可选的 *参数名称* 后跟一个 *参数值* 组成。带有 *参数名称* 的参数称为 *命名参数*，而不带 *参数名称* 的参数称为 *位置参数*。在 *参数列表* 中，位置参数出现在命名参数之后是错误的。

*参数值* 可以采用以下几种形式之一：

- 一个 *表达式*，表示该参数作为值参数 (§10.6.1.1) 传递。
- 关键字 *ref* 后跟一个 *变量引用* (§5.4)，表示该参数作为引用参数 (§10.6.1.2) 传递。变量在作为引用参数传递之前必须已确定赋值 (§5.3)。
- 关键字 *out* 后跟一个 *变量引用* (§5.4)，表示该参数作为输出参数 (§10.6.1.3) 传递。在将变量作为输出参数传递的函数成员调用后，该变量被视为已确定赋值 (§5.3)。

### 7.5.1.1 对应参数

参数列表中的每个参数，在被调用的函数成员或委托中都必须有对应的参数。





以下使用的参数列表确定如下：

- 对于在类中定义的虚方法和索引器，参数列表从函数成员的最具体声明或重写中选取，从接收者的静态类型开始，并搜索其基类。

> ERIC LIPPERT 这些规则解决了不幸的（并且，希望是不太可能的）情况：你有一个虚方法——例如，void M(int x, int y)——以及一个重写方法——例如，void M(int y, int x)。方法调用 M(y: 1, x: 2) 实际上是调用 M(1, 2) 还是 M(2, 1)？参数名不是方法签名的一部分，因此在重载时可能会变化。

- 对于接口方法和索引器，参数列表从成员的最具体定义中选取，从接口类型开始，并搜索基接口。如果找不到唯一的参数列表，则构造一个具有不可访问名称且无可选参数的参数列表，以便调用不能使用命名参数或省略可选参数。

- 对于分部方法，使用定义的分部方法声明的参数列表。

- 对于所有其他函数成员和委托，只有一个参数列表，即使用的那个参数列表。

实参或形参的位置定义为在实参列表或形参列表中位于其前面的实参或形参的数量。

函数成员实参的对应形参确定如下：

- 实例构造函数、方法、索引器和委托的实参列表中的实参：

- 位置实参，如果在参数列表的相同位置出现固定形参，则对应该形参。

- 以普通形式调用带参数数组的函数成员的位置实参，对应参数数组，该参数数组必须出现在参数列表的相同位置。

- 以展开形式调用带参数数组的函数成员的位置实参，如果在参数列表的相同位置没有固定形参，则对应参数数组中的一个元素。

- 命名实参对应参数列表中同名的形参。

- 对于索引器，在调用 set 访问器时，指定为赋值运算符右操作数的表达式对应 set 访问器声明中的隐式 value 形参。

- 对于属性，在调用 get 访问器时，没有实参。在调用 set 访问器时，指定为赋值运算符右操作数的表达式对应 set 访问器声明中的隐式 value 形参。

- 对于用户定义的一元运算符（包括转换），单个操作数对应运算符声明中的单个形参。

- 对于用户定义的二元运算符，左操作数对应第一个形参，右操作数对应运算符声明中的第二个形参。

### 7.5.1.2 实参列表的运行时求值

在函数成员调用（§7.5.4）的运行时处理期间，实参列表的表达式或变量引用按从左到右的顺序求值，如下所示：

- 对于值形参，求值实参表达式并执行隐式转换（§6.1）到相应的形参类型。所得值成为函数成员调用中值形参的初始值。

- 对于引用形参或输出形参，求值变量引用，所得存储位置成为函数成员调用中形参所表示的存储位置。如果作为引用形参或输出形参给出的变量引用是*引用类型*的数组元素，则执行运行时检查以确保数组的元素类型与形参的类型相同。如果此检查失败，则抛出 `System.ArrayTypeMismatchException`。

方法、索引器和实例构造函数可以将其最右侧的形参声明为参数数组（§10.6.1.4）。这些成员以普通形式或展开形式调用，具体取决于哪种适用（§7.5.3.1）：

- 以普通形式调用带参数数组的函数成员时，给定的参数数组实参必须是单个表达式，且可隐式转换（§6.1）到参数数组类型。在这种情况下，参数数组恰好像值形参一样起作用。

- 以展开形式调用带参数数组的函数成员时，调用必须为参数数组指定零个或多个位置实参，其中每个实参都是可隐式转换（§6.1）到参数数组元素类型的表达式。在这种情况下，调用创建一个参数数组类型的实例，其长度与实参数量相对应，使用给定的实参值初始化数组实例的元素，并将新创建的数组实例用作实际实参。

# 7. 表达式

实参列表的表达式始终按其编写顺序求值。因此，示例

```
class Test
{
    static void F(int x, int y = -1, int z = -2)
    {
        System.Console.WriteLine("x = {0}, y = {1}, z = {2}", x, y, z);
    }

    static void Main()
    {
        int i = 0;
        F(i++, i++, i++);
        F(z: i++, x: i++);
    }
}
```

生成输出

```
x = 0, y = 1, z = 2
x = 4, y = -1, z = 3
```

数组协变规则（§12.5）允许数组类型 *A*[] 的值是对数组类型 *B*[] 实例的引用，前提是存在从 *B* 到 *A* 的隐式引用转换。由于这些规则，当*引用类型*的数组元素作为引用形参或输出形参传递时，需要运行时检查以确保数组的实际元素类型与形参的类型*相同*。在示例中

```
class Test
{
    static void F(ref object x) {...}

    static void Main()
    {
        object[] a = new object[10];
        object[] b = new string[10];
        F(ref a[0]);       // Okay
        F(ref b[1]);      // ArrayTypeMismatchException
    }
}
```

*F* 的第二次调用会导致抛出 *System.ArrayTypeMismatchException*，因为 *b* 的实际元素类型是 *string* 而不是 *object*。

以展开形式调用带参数数组的函数成员时，调用的处理方式完全就像在展开的参数周围插入了带数组初始化器的数组创建表达式（§7.6.10.4）。例如，给定声明

```
void F(int x, int y, params object[] args);
```

方法的以下展开形式调用

```
F(10, 20);
F(10, 20, 30, 40);
F(10, 20, 1, "hello", 3.0);
```

完全对应于

```
F(10, 20, new object[] {});
F(10, 20, new object[] { 30, 40 });
F(10, 20, new object[] { 1, "hello", 3.0 });
```

特别是，请注意，当为参数数组给出零个实参时，会创建一个空数组。

当从带有相应可选参数的函数成员中省略实参时，函数成员声明的默认实参会被隐式传递。因为这些实参始终是常量，因此它们的求值不会影响其余实参的求值顺序。

### 7.5.2 类型推理

当在不指定类型实参的情况下调用泛型方法时，*类型推理*过程会尝试为调用推断类型实参。类型推理的存在允许使用更方便的语法来调用泛型方法，并允许程序员避免指定冗余的类型信息。例如，给定方法声明

```
class Chooser
{
    static Random rand = new Random();
    public static T Choose<T>(T first, T second)
    {
        return (rand.Next(2) == 0) ? first : second;
    }
}
```





可以在不显式指定类型参数的情况下调用 Choose 方法：

```
int i = Chooser.Choose(5, 213); // Calls Choose<int>
string s = Chooser.Choose("foo", "bar"); // Calls Choose<string>
```

通过类型推断，类型参数 int 和 string 从方法的实参中确定。

> > **JON SKEET** 偶尔，我曾尝试针对未按预期工作的特定情况梳理类型推断算法。我几乎总是后悔这样做，出来后比之前更加困惑。这有点像进入迷宫，希望在中心找到宝藏（合适的类型参数），但通常在路上遇到米诺陶洛斯。我对那些不仅能穿梭于该算法，还能在编译器中实现它的人感到敬畏。

> > **CHRIS SELLS** 如果理解你的代码感觉像在迷宫中导航，那你做错了什么。

类型推断发生在方法调用的绑定时处理（§7.6.5.1）过程中，并在调用的重载解析步骤之前进行。当在方法调用中指定了特定的方法组，且未在方法调用中指定类型参数时，类型推断会应用于方法组中的每个泛型方法。如果类型推断成功，则推断出的类型参数将用于确定后续重载解析的实参类型。如果重载解析选择泛型方法作为要调用的方法，则推断出的类型参数将用作调用的实际类型参数。如果特定方法的类型推断失败，则该方法不参与重载解析。类型推断失败本身不会导致绑定时错误。但是，当重载解析随后无法找到任何适用方法时，它通常会导致绑定时错误。

> > **ERIC LIPPERT** 类型推断算法不保证能产生适用的候选项。（当然，重载解析会筛选掉不适用的候选项。）类型推断算法旨在回答一个问题：仅根据实参和形式参数类型，可以为每个类型参数推断出的最佳类型参数是什么？如果最佳推断产生了一个不适用的候选项，则我们不会回溯并尝试猜测用户“真正”的意图，以便推断可以选择不同的值。

> **MAREK SAFAR** 当类型推断成功但重载解析失败时，罪魁祸首可能是使用约束的推断类型参数。类型推断算法忽略类型参数约束，将验证最佳候选项的工作留给重载解析。

如果提供的实参数量与方法中的参数数量不同，则推断立即失败。否则，假设泛型方法具有以下签名：

```
M<X_1, ..., X_n>(T_1 x_1, ..., T_n x_n)
```

对于形式为 M(E_1, ..., E_n) 的方法调用，类型推断的任务是为每个类型参数 X_1 ... X_n 找到唯一的类型参数 S_1 ... S_n，以便调用 M<S_1, ... S_n>(E_1, ..., E_n) 变得有效。

> **VLADIMIR RESHETNIKOV** 虽然这里未明确说明，但签名可以包含 ref/out 参数。

在推断过程中，每个类型参数 X_i 要么固定到特定类型 S_i，要么未固定并关联一组边界。每个边界都是某种类型 T。最初，每个类型变量 X_i 都是未固定的，并带有空边界集。

类型推断分阶段进行。每个阶段都会尝试根据前一阶段的发现，为更多类型变量推断类型参数。第一阶段进行一些初始边界推断，而第二阶段将类型变量固定到特定类型并推断更多边界。第二阶段可能需要重复多次。

注意：类型推断不仅在调用泛型方法时发生。方法组转换的类型推断在 §7.5.2.13 中描述，查找一组表达式的最佳公共类型在 §7.5.2.14 中描述。

> **ERIC LIPPERT** 语言设计团队偶尔会被问到：“你们为什么要发明自己的类型推断算法，而不是使用 Hindley–Milner 风格的算法？”简短的回答是：(1) Hindley–Milner 风格的算法难以适应具有基于类的继承和协变类型的语言，(2) 回溯算法可能执行非常长的时间。

我们的类型推断算法旨在处理继承和类型协变。因为第二阶段的每次迭代要么将额外的类型参数“固定”到其推断类型，要么如果无法做到则失败，因此很明显，类型推断过程会在相当短的时间内终止。

> > **PETER SESTOFT** 虽然可能并非有意，但前面的注释可能会给人这样的印象：针对 Hindley–Milner 风格类型系统（即 ML let 多态）的类型推断算法必须使用回溯。特别是，Damas–Milner 算法（1978）不使用回溯。话虽如此，对 C# 类型推断来说，使用回溯会大材小用，因为在 C# 中所有类型参数都必须显式指定。相比之下，Damas–Milner 算法会发明足够多的类型参数，为给定表达式找到最一般（“主”）类型。该问题已知属于指数时间完全问题。

### 7.5.2.1 第一阶段

对于方法的每个实参 E1：

- 如果 E1 是匿名函数，则从 E1 到 T1 进行显式参数类型推断（§7.5.2.7）。
- 否则，如果 E1 具有类型 U 且 x1 是值参数，则从 U 到 T1 进行下界推断。
- 否则，如果 E1 具有类型 U 且 x1 是 ref 或 out 参数，则从 U 到 T1 进行精确推断。
- 否则，不为该实参进行推断。

### 7.5.2.2 第二阶段

第二阶段按以下方式进行：

- 所有不依赖于（§7.5.2.5）任何 Xj 的未固定类型变量 X1 都会被固定（§7.5.2.10）。
- 如果不存在这样的类型变量，则会固定所有满足以下两个条件的未固定类型变量 X1：
  - 存在至少一个依赖于 X1 的类型变量 Xj。
  - X1 具有一个非空边界集。
- 如果不存在这样的类型变量且仍有未固定类型变量，则类型推断失败。
- 否则，如果不存在更多未固定类型变量，则类型推断成功。
- 否则，对于所有实参 E1 及其对应的参数类型 T1，其中输出类型（§7.5.2.4）包含未固定类型变量 X1 但输入类型（§7.5.2.3）不包含，则从 E1 到 T1 进行输出类型推断（§7.5.2.6）。然后重复第二阶段。

### 7.5.2.3 输入类型

如果 E 是方法组或隐式类型匿名函数，且 T 是委托类型或表达式树类型，则 T 的所有参数类型都是带类型 T 的 E 的输入类型。

### 7.5.2.4 输出类型

如果 E 是方法组或匿名函数，且 T 是委托类型或表达式树类型，则 T 的返回类型是带类型 T 的 E 的输出类型。

### 7.5.2.5 依赖关系

如果对于某个实参 Ei（类型为 Ti），Xj 出现在 Ei 的输入类型中，而 Xi 出现在 Ei 的输出类型中，则未固定变量 Xi 直接依赖于未固定类型变量 Xj。

如果 Xj 直接依赖于 Xi，或者 Xj 直接依赖于 Xk 且 Xk 依赖于 Xi，则 Xj 依赖于 Xi。因此，“依赖于”是“直接依赖于”的传递但非自反闭包。

> VLADIMIR RESHETNIKOV 类型参数可能直接或间接依赖于自身。

### 7.5.2.6 输出类型推断

从表达式 E 到类型 T 的输出类型推断按以下方式进行：

- 如果 E 是具有推断返回类型 U（§7.5.12.12）的匿名函数，且 T 是具有返回类型 Tv 的委托类型或表达式树类型，则从 U 到 Tv 进行下界推断（§7.5.2.9）。
- 否则，如果 E 是方法组，且 T 是具有参数类型 T1 ... Tk 和返回类型 Tv 的委托类型或表达式树类型，并且 E 与类型 T1 ... Tk 的重载解析产生返回类型 U 的单个方法，则从 U 到 Tv 进行下界推断。
- 否则，如果 E 是具有类型 U 的表达式，则从 U 到 T 进行下界推断。
- 否则，不进行推断。

> VLADIMIR RESHETNIKOV 此步骤仅在委托参数类型中出现的所有方法类型参数均已固定时才适用。重载解析不会尝试根据不完整的类型信息选择最佳方法。





## 7.5.2.7 显式参数类型推断

An explicit parameter type inference is made from an expression E to a type T in the following way:

- If E is an explicitly typed anonymous function with parameter types U1...Uk and T is a delegate type or expression tree type with parameter types V1...Vk, then for each Ui an exact inference (§7.5.2.8) is made from Ui to the corresponding Vi.

## 7.5.2.8 精确推断

An exact inference from a type U to a type V is made as follows:

- If V is one of the unfixed Xi, then U is added to the set of exact bounds for Xi.

- Otherwise, sets V1...Vk and U1...Uk are determined by checking if any of the following cases apply:

  - V is an array type V1[...] and U is an array type U1[...] of the same rank.

  - V is the type V? and U is the type U?.

  - V is a constructed type C<V1...Vk> and U is a constructed type C<U1...Uk>.

  - If any of these cases apply, then an exact inference is made from each Ui to the corresponding Vi.

- Otherwise, no inferences are made.

## 7.5.2.9 下界推断

A lower-bound inference from a type U to a type V is made as follows:

- If V is one of the unfixed Xi, then U is added to the set of lower bounds for Xi.

- Otherwise, sets U1...Uk and V1...Vk are determined by checking if any of the following cases apply:

  - V is an array type V1[...] and U is an array type U1[...] (or a type parameter whose effective base type is U1[...]) of the same rank.

  - V is one of IEnumerable<V>, ICollection<V>, or IList<V> and U is a one-dimensional array type U[] (or a type parameter whose effective base type is U[]).

> VLADIMIR RESHETNIKOV Of course, this bullet (and the corresponding bullet in the next paragraph) mentions interfaces from namespace System.Collections.Generic.

- V is the type V_i? and U is the type U_i?.

- V is a constructed class, struct, interface, or delegate type C<V_1...V_k> and there is a unique type C<U_1...U_k> such that U (or, if U is a type parameter, its effective base class or any member of its effective interface set) is identical to, inherits from (directly or indirectly), or implements (directly or indirectly) C<U_1...U_k>.

- (The “uniqueness” restriction means that in the case interface C<T>{ } class U: C<X>, C<Y>{ }, then no inference is made when inferring from U to C<> because U_k could be X or Y.)

> > **VLADIMIR RESHETNIKOV** The same inference rule applies to constructed enum types. Although enum types cannot have type parameters in their declarations, they can still be generic if nested within a generic class or struct type.

If any of these cases apply, then an inference is made *from* each U_i to the corresponding V_i as follows:

- If V_i is not known to be a reference type, then an *exact inference* is made.

- Otherwise, if U is an array type, then a *lower-bound inference* is made.

- Otherwise, if V is C<V_1...V_k>, then inference depends on the i-th type parameter of C:

  - If it is covariant, then a *lower-bound inference* is made.

  - If it is contravariant, then an *upper-bound inference* is made.

  - If it is invariant, then an *exact inference* is made.

- Otherwise, no inferences are made.

## 7.5.2.10 上界推断

An *upper-bound inference* from a type U to a type V is made as follows:

- If V is one of the *unfixed* X_j, then U is added to the set of upper bounds for X_j.

- Otherwise, sets V_1...V_k and U_1...U_k are determined by checking if any of the following cases apply:

  - U is an array type U_1[... ] and V is an array type V_1[... ] of the same rank.

  - U is one of IEnumerable<U_1>, ICollection<U_1>, or IList<U_1> and V is a one-dimensional array type V_1[ ].

  - U is the type U_1? and V is the type V_1?

  - U is constructed class, struct, interface, or delegate type C<U₁, ..., Uₙ> and V is a class, struct, interface, or delegate type that is identical to, inherits from (directly or indirectly), or implements (directly or indirectly) a unique type C<V₁, ..., Vₙ>.

(The “uniqueness” restriction means that if we have interface C<T> { class V<Z>: C<X<Z>>, C<Y<Z>> }, then no inference is made when inferring from C<U> to V<Q>.

Inferences are not made from U_i to either X<Q> or Y<Q>.)

If any of these cases apply, then an inference is made from each U_i to the corresponding V_i as follows:

- If U_i is not known to be a reference type, then an exact inference is made.

- Otherwise, if V_i is an array type, then an upper-bound inference is made.

- Otherwise, if U_i is C<U_1, ..., U_n>, then inference depends on the i-th type parameter of C:

  - If it is covariant, then an upper-bound inference is made.

  - If it is contravariant, then a lower-bound inference is made.

  - If it is invariant, then an exact inference is made.

- Otherwise, no inferences are made.

> **VLADIMIR RESHETNIKOV** So, no inferences are ever made for method type parameters that do not appear in the parameter types of the generic method. For example, no inferences are made for parameters that appear only in constraints:

```
using System.Collections.Generic;
class C
{
    static void Foo<T,U>(T x) where T : IEnumerable<U> { }
    static void Main()
    {
        Foo(new List<int>());
        // Error CS0411: The type arguments for method
        // 'C.Foo<T,U>(T)' cannot be inferred from the
        // usage.
    }
}
```

## 7.5.2.11 固定

An unfixed type variable X_i with a set of bounds is fixed as follows:

- The set of candidate types U_j starts out as the set of all types in the set of bounds for X_i.

> > **ERIC LIPPERT** This condition illustrates a subtle design point of C#. When faced with the need to choose a “best type” given a set of types, we always choose one of the types in the set. That is, if asked to choose the best type in {Cat, Dog, Goldfish}, we fail to find a best type; we never say, “The common base type Animal is the best we can do given those three choices” because Animal is not one of the choices in the first place.

- We then examine each bound for X1, in turn: For each bound U of X1, all types U1 that are not identical to U are removed from the candidate set. For each lower bound U of X1, all types U1 to which there is not an implicit conversion from U are removed from the candidate set. For each upper bound U of X1, all types U1 from which there is not an implicit conversion to U are removed from the candidate set.

- If among the remaining candidate types U, there is a unique type V from which there is an implicit conversion to all the other candidate types, then X1 is fixed to V.

- Otherwise, type inference fails.

> > **ERIC LIPPERT** In C# 2.0, the generic method type inference algorithm failed if two distinct bounds were computed for the same type parameter. In C# 3.0, we have situations such as the Join method, which must infer the type of the “key” upon which the two collections are joined. If the key in one collection is, say, int, and the corresponding key in the other collection is int?, then we have two distinct types. Because every int? may be converted to int?, however, we could allow the ambiguity and resolve it by picking the more general of the two types. C# 4.0 supports generic variance, which complicates the situation further; now we might have upper, lower, and exact bounds on a type parameter.

## 7.5.2.12 推断的返回类型

The **inferred return type** of an anonymous function F is used during type inference and overload resolution. The inferred return type can only be determined for an anonymous function where all parameter types are known, either because they are explicitly given, provided through an anonymous function conversion, or inferred during type inference on an enclosing generic method invocation. The inferred return type is determined as follows:

- If the body of F is an *expression*, then the inferred return type of F is the type of that expression.

- If the body of F is a *block* and the set of expressions in the block’s return statements has a best common type T (§7.5.2.14), then the inferred return type of F is T.





> VLADIMIR RESHETNIKOV 即使在不可达代码中的 return 语句也会被包含在集合中，并参与推断返回类型的计算。这会产生一个令人惊讶的后果，即移除不可达代码可能会改变程序行为。

- 否则，无法为 E 推断返回类型。

作为涉及匿名函数的类型推断示例，请考虑在 System.Linq.Enumerable 类中声明的 Select 扩展方法：

```
namespace System.Linq
{
    public static class Enumerable
    {
        public static IEnumerable<TResult> Select<TSource, TResult>(
            this IEnumerable<TSource> source,
            Func<TSource, TResult> selector)
        {
            foreach (TSource element in source)
                yield return selector(element);
        }
    }
}
```

假设已通过 using 子句导入 System.Linq 命名空间，并且给定了一个具有 string 类型 Name 属性的 Customer 类，则可以使用 Select 方法来选择客户列表的名称：

```
List<Customer> customers = GetCustomerList();
IEnumerable<string> names = customers.Select(c => c.Name);
```

Select 的扩展方法调用（§7.6.5.2）通过将调用重写为静态方法调用来处理：

```
IEnumerable<string> names = Enumerable.Select(customers, c => c.Name);
```

由于未显式指定类型参数，因此使用类型推断来推断类型参数。首先，将 customers 参数与 source 参数相关联，推断 T 为 Customer。然后，使用上面描述的匿名函数类型推断过程，c 被赋予 Customer 类型，并将表达式 c.Name 与 selector 参数的返回类型相关联，推断 S 为 string。因此，该调用等效于

```
Sequence.Select<Customer, string>(customers, (Customer c) => c.Name)
```

并且结果的类型为 IEnumerable<string>。

以下示例演示了匿名函数类型推断如何在泛型方法调用中允许类型信息在参数之间“流动”。给定方法

```
static Z F<X,Y,Z>(X value, Func<X,Y> f1, Func<Y,Z> f2) {
    return f2(f1(value));
}
```

对于调用的类型推断

```
double seconds = F("1:15:30", s => TimeSpan.Parse(s), t => t.TotalSeconds);
```

过程如下：首先，将参数 "1:15:30" 与 value 参数相关联，推断 X 为 string。然后，将第一个匿名函数的参数 s 赋予推断出的类型 string，并将表达式 TimeSpan.Parse(s) 与 f1 的返回类型相关联，推断 Y 为 System.TimeSpan。最后，将第二个匿名函数的参数 t 赋予推断出的类型 System.TimeSpan，并将表达式 t.TotalSeconds 与 f2 的返回类型相关联，推断 Z 为 double。因此，该调用的结果类型为 double。

### 7.5.2.13 方法组转换的类型推断

与泛型方法调用类似，当包含泛型方法的方法组 M 转换为给定委托类型 D（§6.6）时，也必须应用类型推断。给定方法

```
T M<X,...>(T1 x1, ... Tn xn)
```

并且将方法组 M 赋值给委托类型 D 时，类型推断的任务是找到类型参数 S1...Sn，使得表达式

```
M<S1,...Sn>
```

与 D 兼容（§15.1）。

与泛型方法调用的类型推断算法不同，在这种情况下只有参数类型——没有参数表达式。特别是，没有匿名函数，因此不需要多阶段推断。

相反，所有 Xj 都被视为未固定，并从 D 的每个参数类型 Uj 到 M 的相应参数类型 Tj 进行下界推断。如果对于任何 Xj 都未找到边界，则类型推断失败。否则，所有 Xj 都固定到相应的 Sj，即类型推断的结果。

### 7.5.2.14 查找一组表达式的最佳公共类型

在某些情况下，需要为一组表达式推断公共类型。特别是，隐式类型数组的元素类型和带块体的匿名函数的返回类型就是以这种方式找到的。

直观地讲，给定一组表达式 E<sub>1</sub> ... E<sub>n</sub>，此推断应等效于调用一个方法

```
T<sub>r</sub> M<X>(X x<sub>1</sub> ... X x<sub>n</sub>)
```

并以 E<sub>i</sub> 作为参数。

更准确地说，推断从一个未固定的类型变量 X 开始。然后从每个 E<sub>i</sub> 到 X 进行输出类型推断。最后，X 被固定，如果成功，则生成的类型 S 就是表达式的最佳公共类型。如果不存在这样的 S，则表达式没有最佳公共类型。

## 7.5.3 重载决议

重载决议是一种绑定时机制，用于在给定参数列表和一组候选函数成员的情况下选择要调用的最佳函数成员。重载决议在 C# 中的以下不同上下文中选择要调用的函数成员：

- 在 *调用表达式*（§7.6.5.1）中命名的方法的调用。
- 在 *对象创建表达式*（§7.6.10.1）中命名的索引器访问器的调用。
- 通过 *元素访问*（§7.6.6）的索引器访问器的调用。
- 在表达式中引用的预定义或用户定义运算符的调用（§7.3.3 和 §7.3.4）。

> VLADIMIR RESHETNIKOV 相同的规则管辖属性规范中属性实例构造函数的选择、构造函数初始化器中实例构造函数的调用，以及通过基访问的索引器的调用。

每个上下文都以其自身独特的方式定义候选函数成员集和参数列表，如上述各节详细描述。例如，方法调用的候选集不包括标记为 override 的方法（§7.4），如果派生类中有任何适用方法，则基类中的方法不是候选项（§7.6.5.1）。

一旦识别出候选函数成员和参数列表，选择最佳函数成员的过程在所有情况下都相同：

- 鉴于适用候选函数成员集，在该集中定位最佳函数成员。如果该集仅包含一个函数成员，则该函数成员即为最佳函数成员。否则，最佳函数成员是相对于给定参数列表优于所有其他函数成员的那个函数成员，前提是使用 §7.5.3.2 中的规则将每个函数成员与所有其他函数成员进行比较。如果没有恰好一个函数成员优于所有其他函数成员，则函数成员调用是歧义的，并发生绑定时错误。

以下各节定义了术语 *适用函数成员* 和 *更佳函数成员* 的精确含义。

> **BILL WAGNER** 本节变得非常复杂。阅读时请记住，您创建的每个额外重载都可能导致重载决议中的歧义。您应将自己限制在真正使用户更轻松的重载数量。这种方法将尽可能为您的类用户保持简单，并帮助他们确保获得正确的方法。

### 7.5.3.1 适用函数成员

> **VLADIMIR RESHETNIKOV** 本节还管辖委托的适用性（§7.6.5.3）。

当以下所有条件都为真时，函数成员被认为是相对于参数列表 A 的 *适用函数成员*：

- A 中的每个参数都与函数成员声明中的一个参数对应（如 §7.5.1.1 所述），并且没有对应参数的任何参数都是可选参数。

- 对于 A 中的每个参数，参数的传递模式（即值、ref 或 out）与相应参数的传递模式相同，并且
  - 对于值参数或参数数组，存在从参数到相应参数类型的隐式转换（§6.1），或
  - 对于 ref 或 out 参数，参数的类型与相应参数的类型相同。毕竟，ref 或 out 参数是所传递参数的别名。





包含参数数组的函数成员，如果根据上述规则适用，则称为适用于其**普通形式**。如果包含参数数组的函数成员在其普通形式下不适用，则该函数成员可能改为适用于其**展开形式**：

- 展开形式是通过将函数成员声明中的参数数组替换为零个或多个值参数（其类型为参数数组的元素类型）来构造的，使得参数列表 A 中的参数数量与参数总数匹配。如果 A 中的参数数量少于函数成员声明中的固定参数数量，则无法构造该函数成员的展开形式，因此不适用。

- 否则，如果对于 A 中的每个参数，该参数的参数传递模式与对应参数的参数传递模式相同，则展开形式适用，并且
  - 对于固定值参数或由展开创建的值参数，存在从参数类型到对应参数类型的隐式转换（§6.1），或
  - 对于 ref 或 out 参数，参数的类型与对应参数的类型相同。

## 7.5.3.2 更佳函数成员

为确定更佳函数成员，构建一个精简的参数列表 A，其中仅包含参数表达式本身，顺序与它们在原始参数列表中出现的顺序相同。

每个候选函数成员的参数列表按以下方式构造：

- 如果函数成员仅在展开形式下适用，则使用展开形式。
- 从参数列表中删除没有对应参数的可选参数。
- 重新排序参数，使它们出现在参数列表中对应参数的相同位置。

给定带有参数表达式集合 { E_1, E_2, ... E_n } 的参数列表 A 和两个适用的函数成员 M_p 和 M_q，其参数类型分别为 { P_1, P_2, ... P_n } 和 { Q_1, Q_2, ... Q_n }，如果满足以下条件，则 M_p 定义为比 M_q 更好的**更佳函数成员**：

- 对于每个参数，从 E_i 到 Q_i 的隐式转换不优于从 E_i 到 P_i 的隐式转换，并且
- 对于至少一个参数，从 E_i 到 P_i 的转换优于从 E_i 到 Q_i 的转换。

在执行此评估时，如果 M_p 或 M_q 在其展开形式下适用，则 P_i 或 Q_i 指的是参数列表展开形式中的参数。

如果参数类型序列 (P_1, P_2, ..., P_n) 和 (Q_1, Q_2, ..., Q_n) 等效（即，每个 P_i 都有到相应 Q_i 的标识转换），则按顺序应用以下打破平局规则，以确定更佳函数成员：

- 如果 M_p 是非泛型方法且 M_q 是泛型方法，则 M_p 优于 M_q。
- 否则，如果 M_p 在其普通形式下适用且 M_q 带有 params 数组且仅在其展开形式下适用，则 M_p 优于 M_q。
- 否则，如果 M_p 的声明参数比 M_q 多，则 M_p 优于 M_q。如果两种方法都带有 params 数组且仅在其展开形式下适用，则可能发生这种情况。
- 否则，如果 M_p 的所有参数都有对应参数，而 M_q 中至少一个可选参数需要替换为默认参数，则 M_p 优于 M_q。
- 否则，如果 M_p 的参数类型比 M_q 更具体，则 M_p 优于 M_q。设 {R_1, R_2, ..., R_n} 和 {S_1, S_2, ..., S_n} 分别表示 M_p 和 M_q 的参数类型。如果对于每个参数，R_i 不比 S_i 少具体，且对于至少一个参数，R_i 比 S_i 更具体，则 M_p 的参数类型比 M_q 更具体。
- 类型参数比非类型参数少具体。
- 递归地，如果至少一个类型参数更具体且没有类型参数比另一个构造类型中的相应类型参数少具体，则构造类型比另一个构造类型（具有相同数量的类型参数）更具体。
- 如果第一个数组类型的元素类型比第二个数组类型的元素类型更具体，则数组类型比另一个数组类型（具有相同数量的维度）更具体。
- 否则，如果一个成员是非提升运算符而另一个是提升运算符，则非提升的更好。
- 否则，两个函数成员都不更好。

## 7.5.3.3 来自表达式的更佳转换

给定一个从表达式 E 转换到类型 T₁ 的隐式转换 C₁ 和一个从表达式 E 转换到类型 T₂ 的隐式转换 C₂，如果至少满足以下条件之一，则 C₁ 是比 C₂ 更好的**更佳转换**：

- E 具有类型 S，且从 S 到 T₁ 存在标识转换，但从 S 到 T₂ 不存在。
- E 不是匿名函数，且 T₁ 是比 T₂ 更好的转换目标（§7.5.3.5）。
- E 是匿名函数，T₁ 是委托类型 D₁ 或表达式树类型 `Expression<D₁>`，T₂ 是委托类型 D₂ 或表达式树类型 `Expression<D₂>`，并且满足以下条件之一：
  - D₁ 是比 D₂ 更好的转换目标。
  - D₁ 和 D₂ 具有相同的参数列表，并且满足以下条件之一：
    - D₁ 具有返回类型 Y₁，D₂ 具有返回类型 Y₂，在该参数列表的上下文中为 E 存在推断的返回类型 X（§7.5.2.12），且从 X 到 Y₁ 的转换优于从 X 到 Y₂ 的转换。
    - D₁ 具有返回类型 Y，且 D₂ 是 void 返回。

## 7.5.3.4 来自类型的更佳转换

给定一个从类型 S 转换到类型 T₁ 的转换 C₁ 和一个从类型 S 转换到类型 T₂ 的转换 C₂，如果至少满足以下条件之一，则 C₁ 是比 C₂ 更好的**更佳转换**：

- 从 S 到 T₁ 存在标识转换，但从 S 到 T₂ 不存在。
- T₁ 是比 T₂ 更好的转换目标（§7.5.3.5）。

## 7.5.3.5 更好的转换目标

给定两个不同的类型 T₁ 和 T₂，如果至少满足以下条件之一，则 T₁ 是比 T₂ 更好的转换目标：

- 从 T₁ 到 T₂ 存在隐式转换，且从 T₂ 到 T₁ 不存在隐式转换。
- T₁ 是有符号整数类型且 T₂ 是无符号整数类型。具体而言：
  - T₁ 是 sbyte 且 T₂ 是 byte、ushort、uint 或 ulong。
  - T₁ 是 short 且 T₂ 是 ushort、uint 或 ulong。
  - T₁ 是 int 且 T₂ 是 uint 或 ulong。
  - T₁ 是 long 且 T₂ 是 ulong。

## 7.5.3.6 泛型类中的重载

虽然声明的签名必须是唯一的，但类型参数替换可能导致相同的签名。在这种情况下，上述重载解析的打破平局规则将选择最具体的成员。

以下示例展示了根据此规则有效和无效的重载：

```
interface I1<T> { ... }
interface I2<T> { ... }

class G1<U>
{
    int F1(U u);             // Overload resolution for G<int>.F1
    int F1(int j);           // will pick nongeneric
    void F2(I1<U> a);        // Valid overload
    void F2(I2<U> a);
}

class G2<U, V>
{
    void F3(U u, V v);       // Valid, but overload resolution for
    void F3(V v, U u);       // G2<int,int>.F3 will fail

    void F4(U u, I1<V> v);   // Valid, but overload resolution for
    void F4(I1<V> v, U u);   // G2<I1<int>,int>.F4 will fail

    void F5(U u, I1<V> v2);  // Valid overload
    void F5(V v1, U u2);

    void F6(ref U u);        // Valid overload
    void F6(out V v);
}
```

## 7.5.4 动态重载解析的编译时检查

对于大多数动态绑定操作，解析的可能候选集在编译时未知。但是，在某些情况下，候选集在编译时是已知的：

- 带有动态参数的静态方法调用。
- 接收器不是动态表达式的实例方法调用。
- 接收器不是动态表达式的索引器调用。
- 带有动态参数的构造函数调用。





在这些情况下，会对每个候选项执行有限的编译时检查，以查看其中是否有任何一项可能在运行时适用。此检查包含以下步骤：

- 部分类型推断：任何不直接或间接依赖于 dynamic 类型参数的类型参数，均使用 §7.5.2 的规则进行推断。其余类型参数为未知。

- 部分适用性检查：适用性按照 §7.5.3.1 进行检查，但忽略类型未知的参数。

如果没有候选项通过此测试，则会发生编译时错误。

## 7.5.5 函数成员调用

本节描述在运行时调用特定函数成员时所发生的过程。假设绑定时过程已确定要调用的特定成员，可能通过对一组候选函数成员应用重载决议来实现。

为描述调用过程，函数成员分为两类：

- 静态函数成员。这些包括实例构造函数、静态方法、静态属性访问器和用户定义的运算符。静态函数成员始终是非虚拟的。

- 实例函数成员。这些包括实例方法、实例属性访问器和索引器访问器。实例函数成员可以是非虚拟的或虚拟的，并且始终在特定实例上调用。该实例由实例表达式计算得出，并在函数成员内作为 this 可访问（§7.6.7）。

函数成员调用的运行时处理包含以下步骤，其中 M 是函数成员，如果 M 是实例成员，则 E 是实例表达式：

- 如果 M 是静态函数成员：
  - 参数列表按照 §7.5.1 中所述进行求值。
  - 调用 M。

- 如果 M 是在值类型中声明的实例函数成员：
  - 对 E 求值。如果此求值导致异常，则不再执行后续步骤。
  - 如果 E 不被归类为变量，则创建一个 E 类型的临时局部变量，并将 E 的值赋给该变量。随后将 E 重新归类为对该临时局部变量的引用。该临时变量在 M 内作为 this 可访问，但不能以其他方式访问。因此，只有当 E 是真正的变量时，调用者才能观察到 M 对 this 所做的更改。

> ERIC LIPPERT
> 这一点说明了可变性与按值复制语义结合可能导致问题的又一种方式。例如，构造函数运行后，readonly 字段不被归类为变量。因此，尝试调用会修改值类型 readonly 字段内容的方法会成功，但实际上会修改一个副本！应通过完全避免可变值类型来避免这些问题。

- 参数列表按照 §7.5.1 中所述进行求值。

- 调用 M。E 引用的变量变为 this 引用的变量。

- 如果 M 是在引用类型中声明的实例函数成员：
  - 对 E 求值。如果此求值导致异常，则不再执行后续步骤。
  - 参数列表按照 §7.5.1 中所述进行求值。
  - 如果 E 的类型是值类型，则执行装箱转换（§4.3.1）将 E 转换为 object 类型，并且在后续步骤中 E 被视为 object 类型。在这种情况下，M 只能是 System.Object 的成员。
  - 检查 E 的值是否有效。如果 E 的值为 null，则抛出 System.NullReferenceException 并且不再执行后续步骤。
  - 确定要调用的函数成员实现：
    - 如果 E 的绑定时类型是接口，则要调用的函数成员是由 E 引用的实例的运行时类型提供的 M 的实现。此函数成员通过应用接口映射规则（§13.4.4）来确定，以确定由 E 引用的实例的运行时类型提供的 M 的实现。
    - 否则，如果 M 是虚拟函数成员，则要调用的函数成员是由 E 引用的实例的运行时类型提供的 M 的实现。此函数成员通过应用确定 M 相对于 E 引用的实例的运行时类型的最派生实现的规则（§10.6.3）来确定。
    - 否则，M 是非虚拟函数成员，要调用的函数成员是 M 本身。
  - 调用上述步骤中确定的函数成员实现。E 引用的对象变为 this 引用的对象。

### 7.5.5.1 对装箱实例的调用

在以下情况下，可以通过值类型的装箱实例调用在该值类型中实现的函数成员：

- 当函数成员是从 object 类型继承的方法的重写，并且通过 object 类型的实例表达式调用时。
- 当函数成员是接口函数成员的实现，并且通过接口类型的实例表达式调用时。
- 当函数成员通过委托调用时。

在这些情况下，装箱实例被视为包含一个值类型的变量，该变量在函数成员调用中成为 this 引用的变量。特别是，当通过装箱实例调用函数成员时，该函数成员可以修改装箱实例中包含的值。

## 7.6 主要表达式

主要表达式包括最简单形式的表达式。

- primary-expression:
- primary-no-array-creation-expression
- array-creation-expression
- primary-no-array-creation-expression:
- literal
- simple-name
- parenthesized-expression
- member-access
- invocation-expression
- element-access
- this-access
- base-access
- post-increment-expression
- post-decrement-expression
- object-creation-expression
- delegate-creation-expression
- anonymous-object-creation-expression
- typeof-expression
- checked-expression
- unchecked-expression
- default-value-expression
- anonymous-method-expression

主要表达式分为 array-creation-expressions 和 primary-no-array-creation-expressions。以这种方式处理 array-creation-expression，而不是将其与其他简单表达式形式一起列出，使语法能够禁止可能令人困惑的代码，例如

```
object o = new int[3][1];
```

否则将被解释为

```
object o = (new int[3])[1];
```

### 7.6.1 文本

由文本（§2.4.4）组成的 primary-expression 被归类为值。

### 7.6.2 简单名称

simple-name 由一个标识符组成，后面可选地跟随一个类型参数列表：

```
simple-name:
 identifier type-argument-list_opt
```

simple-name 可以是形式 I 或形式 I<A1, ..., AN>，其中 I 是单个标识符，<A1, ..., AN> 是可选的类型参数列表。当未指定类型参数列表时，将 k 视为零。simple-name 的求值和分类如下：

- 如果 k 为零且 simple-name 出现在块内，并且块（或封闭块）的局部变量声明空间（§3.3）包含名为 I 的局部变量、参数或常量，则 simple-name 引用该局部变量、参数或常量，并被归类为变量或值。

> VLADIMIR RESHETNIKOV 如果 simple-name 出现在构造函数初始化器内并与包含构造函数的参数名匹配，则此规则也适用。

- 如果 k 为零且 simple-name 出现在泛型方法声明的主体内，并且该声明包含名为 I 的类型参数，则 simple-name 引用该类型参数。

> VLADIMIR RESHETNIKOV 此条件最终总会导致编译时错误。





- 否则，对于每个实例类型 T（§10.3.1），从紧邻的类型声明的实例类型开始，继续处理每个封闭类或结构声明（如果有）的实例类型：
  - 如果 K 为零且 T 的声明包含名为 I 的类型参数，则简单名称引用该类型参数。

> 弗拉基米尔·列舍特尼科夫 此条件以后总会导致编译时错误。

- 否则，如果在 T 中使用 K 个类型参数对 I 进行成员查找（§7.4）产生匹配：
  - 如果 T 是紧邻的类或结构类型的实例类型，且查找识别出一个或多个方法，则结果是一个带有关联实例表达式 this 的方法组。如果指定了类型参数列表，则在调用泛型方法（§7.6.5.1）时使用它。
  - 否则，如果 T 是紧邻的类或结构类型的实例类型，且查找识别出一个实例成员，并且引用出现在实例构造函数、实例方法或实例访问器的块内，则结果与成员访问（§7.6.4）的形式 this.I 相同。这只能在 K 为零时发生。
  - 否则，结果与成员访问（§7.6.4）的形式 T.I 或 T.I<A1, ..., AN> 相同。在这种情况下，简单名称引用实例成员是绑定时错误。
  - 否则，对于每个命名空间 N，从简单名称出现的命名空间开始，继续处理每个封闭命名空间（如果有），直到全局命名空间，将评估以下步骤，直到找到一个实体：
    - 如果 K 为零且 I 是 N 中的命名空间名称，则：
      - 如果简单名称出现的位置被 N 的命名空间声明包围，且该命名空间声明包含将名称 I 与命名空间或类型关联的 extern-alias-directive 或 using-alias-directive，则简单名称是歧义的，并发生编译时错误。
      - 否则，简单名称引用 N 中名为 I 的命名空间。
    - 否则，如果 N 包含具有名称 I 和 K 个类型参数的可访问类型，则：
      - 如果 K 为零且简单名称出现的位置被 N 的命名空间声明包围，且该命名空间声明包含将名称 I 与命名空间或类型关联的 extern-alias-directive 或 using-alias-directive，则简单名称是歧义的，并发生编译时错误。
      - 否则，命名空间-类型名称引用使用给定类型参数构造的类型。
    - 否则，如果简单名称出现的位置被 N 的命名空间声明包围：
      - 如果 K 为零且命名空间声明包含将名称 I 与导入的命名空间或类型关联的 extern-alias-directive 或 using-alias-directive，则简单名称引用该命名空间或类型。
      - 否则，如果命名空间声明的 using-namespace-directives 导入的命名空间中包含恰好一个具有名称 I 和 K 个类型参数的类型，则简单名称引用使用给定类型参数构造的该类型。
      - 否则，如果命名空间声明的 using-namespace-directives 导入的命名空间中包含多个具有名称 I 和 K 个类型参数的类型，则简单名称是歧义的，并发生错误。

      注意，此整个步骤与处理命名空间-类型名称（§3.8）中的相应步骤完全平行。

    - 否则，简单名称未定义，并发生编译时错误。

## 7.6.2.1 块中的不变含义

在表达式或声明符中，作为简单名称出现的给定标识符的每个出现，在紧邻该出现的局部变量声明空间（§3.3）内，同一标识符作为简单名称的其他每个出现都必须引用同一实体。此规则确保名称的含义在给定块、switch 块、for 语句、foreach 语句、using 语句或匿名函数中始终相同。

> 埃里克·利珀特 此规则的一个更微妙的可取后果是，涉及移动局部变量声明的重构变得更安全。任何会导致简单名称更改其语义的此类重构都将由编译器捕获。

### 示例

```
class Test
{
    double x;
    void F(bool b) {
        x = 1.0;
        if (b) {
            int x;
            x = 1;
        }
    }
}
```

会导致编译时错误，因为 x 在外部块（其范围包括 if 语句中的嵌套块）中引用不同的实体。相比之下，示例

```
class Test
{
    double x;
    void F(bool b) {
        if (b) {
            x = 1.0;
        }
        else {
            int x;
            x = 1;
        }
    }
}
```

是允许的，因为名称 x 在外部块中从未使用。

请注意，不变含义规则仅适用于简单名称。同一标识符作为简单名称具有一种含义，作为成员访问（§7.6.4）的右操作数具有另一种含义，这是完全有效的。例如：

```
struct Point
{
    int x, y;
    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
}
```

上面的示例说明了在实例构造函数中使用字段名作为参数名的常见模式。在示例中，简单名称 $x$ 和 $y$ 引用参数，但这并不妨碍成员访问表达式 $this.x$ 和 $this.y$ 访问字段。

## 7.6 主表达式

### 7.6.3 带括号的表达式

一个 *带括号的表达式* 由用括号括起来的 *表达式* 组成。

*带括号的表达式*:

```
(expression)
```

*带括号的表达式* 通过求解括号内的 *表达式* 来求值。如果括号内的 *表达式* 表示命名空间或类型，则发生编译时错误。否则，*带括号的表达式* 的结果是所包含 *表达式* 的求值结果。

### 7.6.4 成员访问

*成员访问* 由一个 *主表达式*、一个 *预定义类型* 或一个 *限定别名成员* 组成，后跟一个 `.` 标记，后跟一个 *标识符*，可选地后跟一个 *类型参数列表*。

*成员访问*:

```
primary-expression · identifier type-argument-list_opt
predefined-type · identifier type-argument-list_opt
qualified-alias-member · identifier type-argument-list_opt
```

*预定义类型*：以下之一

- **布尔型** **字节** **字符** **十进制** **双精度浮点型** **单精度浮点型** **整型** **长整型**
- **对象** **有符号字节** **短整型** **字符串** **无符号整型** **无符号长整型** **无符号短整型**

*限定别名成员* 产生式在 §9.7 中定义。

*成员访问* 可以是 *E.I* 的形式，也可以是 *E.I<A1, ..., An>* 的形式，其中 *E* 是 *主表达式*，*I* 是单个 *标识符*，<A1, ..., An> 是可选的 *类型参数列表*。当未指定 *类型参数列表* 时，将 *k* 视为零。

主表达式类型为 **动态** 的 *成员访问* 是动态绑定的（§7.2.2）。在这种情况下，编译器将成员访问分类为类型为 **动态** 的属性访问。然后在运行时应用以下规则来确定 *成员访问* 的含义，使用运行时类型而不是 *主表达式* 的编译时类型。如果此运行时分类导致方法组，则成员访问必须是 *调用表达式* 的 *主表达式*。

成员访问的求值和分类如下：

- 如果 K 为零，E 是命名空间，且 E 包含名为 I 的嵌套命名空间，则结果是该命名空间。
- 否则，如果 E 是命名空间且 E 包含具有名称 I 和 K 个类型参数的可访问类型，则结果是使用给定类型参数构造的该类型。
- 如果 E 是 *预定义类型* 或被分类为类型的 *主表达式*，如果 E 不是类型参数，并且在 E 中使用 K 个类型参数对 I 进行成员查找（§7.4）产生匹配，则 E.I 的求值和分类如下：
  - 如果 I 标识一个类型，则结果是使用给定类型参数构造的该类型。
  - 如果 I 标识一个或多个方法，则结果是一个没有关联实例表达式的方法组。如果指定了类型参数列表，则在调用泛型方法（§7.6.5.1）时使用它。
  - 如果 I 标识一个静态属性，则结果是一个没有关联实例表达式的属性访问。
  - 如果 I 标识一个静态字段：
    - 如果该字段是只读的，并且引用发生在声明该字段的类或结构的静态构造函数之外，则结果是一个值——即 E 中静态字段 I 的值。
    - 否则，结果是一个变量——即 E 中的静态字段 I。
  - 如果 I 标识一个静态事件：
    - 如果引用发生在声明该事件的类或结构内，并且该事件未声明事件访问器声明（§10.8），则 E.I 将完全像 I 是静态字段一样处理。
    - 否则，结果是一个没有关联实例表达式的事件访问。
  - 如果 I 标识一个常量，则结果是一个值——即该常量的值。
  - 如果 I 标识一个枚举成员，则结果是一个值——即该枚举成员的值。
  - 否则，E.I 是无效的成员引用，并发生编译时错误。





如果 E 是属性访问、索引器访问、变量或值，其类型为 T，并且在 T 中对 I 进行带 K 个类型参数的成员查找（§7.4）产生匹配，则 E.I 将按如下方式求值和分类：

- 首先，如果 E 是属性或索引器访问，则获取属性或索引器访问的值（§7.1.1），并将 E 重新分类为值。
- 如果 I 标识一个或多个方法，则结果是一个带有关联实例表达式 E 的方法组。如果指定了类型参数列表，则在调用泛型方法（§7.6.5.1）时使用它。
- 如果 I 标识一个实例属性，则结果是一个带有关联实例表达式 E 的属性访问。
- 如果 T 是 *类类型* 且 I 标识该 *类类型* 的一个实例字段：
  - 如果 E 的值为 `null`，则抛出 `System.NullReferenceException`。
  - 否则，如果该字段是 *只读* 且引用发生在声明该字段的类的实例构造函数之外，则结果是一个值——即 E 引用的对象中字段 I 的值。
  - 否则，结果是一个变量——即 E 引用的对象中字段 I。
- 如果 T 是 *结构类型* 且 I 标识该 *结构类型* 的一个实例字段：
  - 如果 E 是一个值，或者该字段是 *只读* 且引用发生在声明该字段的结构的实例构造函数之外，则结果是一个值——即 E 给出的结构实例中字段 I 的值。
  - 否则，结果是一个变量——即 E 给出的结构实例中字段 I。
- 如果 I 标识一个实例事件：
  - 如果引用发生在声明该事件的类或结构内部，且该事件在声明时没有 *事件访问器声明*（§10.8），并且该引用不作为 `+=` 或 `-=` 运算符的左操作数，则 E.I 的处理方式完全等同于 I 是一个实例字段。
  - 否则，结果是一个带有关联实例表达式 E 的事件访问。
- 否则，将尝试将 `E.I` 处理为扩展方法调用（§7.6.5.2）。如果失败，`E.I` 是一个无效的成员引用，并发生绑定时错误。

# 7. 表达式

> PETER SESTOFF 两个项目符号点（指出“如果字段是只读……则结果是一个值”）在字段具有结构类型，且该结构具有可变字段时会产生略显惊人的效果（不推荐的组合——关于这一点请参见其他注释）。请考虑以下示例：
>
> struct S {
>   public int x;
>   public void SetX() { x = 2; }
> }
> class C {
>   static S s;
>   public static void M() { s.SetX(); }
> }
>
> 如预期，在调用 s.SetX() 之后，结构的字段 s.x 将具有值 2。现在，如果我们在字段 s 的声明中添加只读修饰符，那么调用 s.SetX() 突然没有效果！也就是说，根据前面给出的规则，方法调用中的 s 现在是一个值，而不是变量；因此 SetX() 在字段 s 的副本上执行，而不是在字段 s 本身上执行。奇怪的是，如果 s 而是在 using 语句（§8.13）中声明的结构类型局部变量，这也会使 s 变为不可变，那么 s.SetX() 将按预期更新 s.x。

### 7.6.4.1 相同的简单名称和类型名称

在形式为 E.I 的成员访问中，如果 E 是单个标识符，并且 E 作为*简单名称*（§7.6.2）的含义是常量、字段、属性、局部变量或参数，其类型与 E 作为*类型名称*（§3.8）的含义相同，则允许 E 的两种可能含义。E.I 的两种可能含义永远不会歧义，因为 I 在两种情况下都必然是类型 E 的成员。换句话说，该规则仅允许访问 E 的静态成员和嵌套类型，否则将发生编译时错误。例如：

```
struct Color
{
  public static readonly Color White = new Color(...);
  public static readonly Color Black = new Color(...);
  public Color Complement() {...}
}
class A
{
  public Color Color;           // Field Color of type Color
  void F() {
    Color = Color.Black;       // References Color.Black static member
    Color = Color.Complement(); // Invokes Complement() on Color field
  }
  static void G() {
    Color c = Color.White;     // References Color.White static member
  }
}
```

在 `A` 类中，那些引用 **`Color`** 类型的 **`Color`** 标识符出现带有下划线，而那些引用 **`Color`** 字段的则没有下划线。

### 7.6.4.2 语法歧义

*简单名称*（§7.6.2）和 *成员访问*（§7.6.4）的产生式可能导致表达式语法中的歧义。例如，语句

```
    F(G<A,B>>(7));
```

可以解释为对 **F** 带有两个参数的调用，**G** < **A** 和 **B** > ( **7** )。或者，它可以解释为对 **F** 带有一个参数的调用，该参数是对带有两个类型参数和一个常规参数的泛型方法 **G** 的调用。

如果一系列标记（在上下文中）可以解析为以 *类型参数列表*（§4.4.1）结尾的 *简单名称*（§7.6.2）、*成员访问*（§7.6.4）或 *指针成员访问*（§18.5.2），则将检查紧随闭合 > 标记之后的标记。如果它是以下之一

```
(  )  ]  }  :  ;  ,  .  ?  ==  !=  |  ^
```

则 *类型参数列表* 被保留为 *简单名称*、*成员访问* 或 *指针成员访问* 的一部分，并丢弃标记序列的任何其他可能解析。否则，*类型参数列表* 不被视为 *简单名称*、*成员访问* 或 *指针成员访问* 的一部分，即使标记序列没有其他可能的解析。请注意，在解析 *命名空间或类型名称*（§3.8）中的 *类型参数列表* 时，不应用这些规则。语句

```
    F(G<A,B>>(7));
```

将根据此规则解释为对 **F** 带有一个参数的调用，该参数是对带有两个类型参数和一个常规参数的泛型方法 **G** 的调用。语句

```
    F(G < A, B > 7);
    F(G < A, B >> 7);
```

将分别解释为对 **F** 带有两个参数的调用。

语句

```
x = F < A > +y;
```

将被解释为包含小于运算符、大于运算符和一元加运算符，仿佛语句已写为 x = (F < A) > (+y)，而不是作为带有类型参数列表的简单名称后跟二元加运算符。在语句

```
x = y is C<T> + z;
```

中，标记 C<T> 被解释为带有类型参数列表的 *命名空间或类型名称*。

### 7.6.5 调用表达式

调用表达式用于调用方法。

```
invocation-expression:
primary-expression ( argument-list_opt )
```

如果满足以下条件之一，则调用表达式是动态绑定的（§7.2.2）：

- 主表达式的编译时类型为 dynamic。
- 可选参数列表中至少一个参数的编译时类型为 dynamic，且主表达式没有委托类型。

> ■ VLADIMIR RESHETNIKOV 此规则有一个例外：类型为 dynamic 的 ref/out 参数不会导致动态绑定。
>
> 如果调用表达式是动态绑定的，且其主表达式表示一个源自基础访问的方法组，则会发生编译时错误 (CS1971)。

在这种情况下，编译器将调用表达式分类为 dynamic 类型的值。随后在运行时应用以下规则来确定调用表达式的含义，对那些编译时类型为 dynamic 的主表达式和参数，使用运行时类型而非编译时类型。如果主表达式没有编译时类型 dynamic，则方法调用将按 §7.5.4 中描述的方式进行有限的编译时检查。

调用表达式的主表达式必须是方法组或委托类型的值。如果主表达式是方法组，则调用表达式是方法调用（§7.6.5.1）。如果主表达式是委托类型的值，则调用表达式是委托调用（§7.6.5.3）。如果主表达式既不是方法组也不是委托类型的值，则发生绑定时错误。





可选的参数列表（§7.5.1）为方法的参数提供值或变量引用。

对调用表达式求值的结果分类如下：

- 如果调用表达式调用的是返回 void 的方法或委托，则结果为无。被分类为无的表达式仅允许在语句表达式（§8.6）的上下文中或作为 lambda 表达式（§7.15）的主体出现。否则，将发生绑定时错误。

- 否则，结果是方法或委托返回类型的一个值。

## 7.6.5.1 方法调用

对于方法调用，调用表达式的主表达式必须是一个方法组。方法组标识要调用的单个方法，或从中选择要调用的特定方法的一组重载方法。在后一种情况下，要调用的特定方法的确定基于参数列表中参数类型提供的上下文。

形式 M(A) 的方法调用的绑定时处理（其中 M 是方法组，可能包含类型参数列表，而 A 是可选参数列表）包含以下步骤：

- 构造方法调用的候选方法集。对于与方法组 M 关联的每个方法 F：
  - 如果 F 是非泛型，则当以下条件满足时，F 是候选方法：
    - M 没有类型参数列表，且
    - F 相对于 A 适用（§7.5.3.1）。
  - 如果 F 是泛型且 M 没有类型参数列表，则当以下条件满足时，F 是候选方法：
    - 类型推理（§7.5.2）成功，为调用推断出一组类型参数，且
    - 一旦将推断的类型参数替换为相应的方法类型参数，F 的参数列表中的所有构造类型均满足其约束（§4.4.4），且 F 的参数列表相对于 A 适用（§7.5.3.1）。

> **VLADIMIR RESHETNIKOV** 请注意，此步骤中仅检查参数列表中出现的构造类型上的约束。对泛型方法本身的约束将在后续的最终验证中检查。

  - 如果 F 是泛型且 M 包含类型参数列表，则当以下条件满足时，F 是候选方法：
    - F 的方法类型参数数量与类型参数列表中提供的数量相同，且
    - 一旦将类型参数替换为相应的方法类型参数，F 的参数列表中的所有构造类型均满足其约束（§4.4.4），且 F 的参数列表相对于 A 适用（§7.5.3.1）。

- 将候选方法集缩减为仅包含来自最派生类型的方法：对于集合中的每个方法 C.F（其中 C 是声明方法 F 的类型），从集合中移除在 C 的基类型中声明的所有方法。此外，如果 C 是除 object 之外的类类型，则从集合中移除在接口类型中声明的所有方法。（后一条规则仅在方法组是对具有除 object 之外的有效基类且非空有效接口集的类型参数进行成员查找的结果时才生效。）

> **VLADIMIR RESHETNIKOV** 此规则意味着，即使在基类型中存在参数类型更好的方法，也会选择来自最派生类型的适用方法，即使所选的来自最派生类型的方法无法通过最终验证。还要记住，在此步骤之前，所有重写都已在成员查找（§7.4）期间被移除。

```
class Base
{
    public virtual void Foo(int x) { }
}

class Derived : Base
{
    public override void Foo(int x) { }

    static void Foo(object x) { }

    static void Main()
    {
        var d = new Derived();
        d.Foo(1);
        // Error CS0176: Member 'Derived.Foo(object)'
        // cannot be accessed with an instance reference;
        // qualify it with a type name instead
    }
}
```

- 如果生成的候选方法集为空，则放弃后续步骤的进一步处理，而是尝试将调用处理为扩展方法调用（§7.6.5.2）。如果这失败，则不存在适用的方法，并发生绑定时错误。

- 使用 §7.5.3 的重载解析规则识别候选方法集中的最佳方法。如果无法识别单个最佳方法，则方法调用存在歧义，并发生绑定时错误。执行重载解析时，泛型方法的参数是在将类型参数（提供或推断）替换为相应的方法类型参数后才予以考虑的。

- 对所选最佳方法执行最终验证：
  - 在方法组的上下文中验证方法：如果最佳方法是静态方法，则方法组必须是通过类型的 `simple-name` 或 `member-access` 产生的。如果最佳方法是实例方法，则方法组必须是通过变量或值的 `simple-name`、`member-access` 或 `base-access` 产生的。如果这些要求均不满足，则发生绑定时错误。

> > **VLADIMIR RESHETNIKOV** 如果最佳方法是实例方法，且方法组是通过 `simple-name` 产生的，则该 `simple-name` 不得出现在静态上下文中（即，在静态成员、嵌套类型、实例字段，或字段样式事件初始化器或构造函数初始化器中）；否则，将发生绑定时错误。

  - 如果最佳方法是泛型方法，则将类型参数（提供或推断）与泛型方法上声明的约束（§4.4.4）进行检查。如果任何类型参数不满足类型参数上的相应约束，则发生绑定时错误。

> > **VLADIMIR RESHETNIKOV** 如果此检查成功，则自动保证返回类型和方法主体中所有构造类型上的所有约束也均得到满足。

> > **ERIC LIPPERT** 上述规则引发了许多争论：为什么编译器要进行类型推理、重载解析和排除不适用候选方法的所有工作，最后却说“我选了一个方法，但它最终不起作用”？为什么不直接说不满足其约束的方法甚至不是候选方法？原因微妙但重要：C# 的一项基本设计原则是，语言不会替用户做决定。如果参数和参数类型暗示的最佳选择无效，那么要么用户打算使用最佳选择但犯了某种错误，要么用户打算让编译器选择其他内容。最安全的做法是假设是前者，而不是可能猜错。

一旦通过上述步骤在绑定时选择并验证了方法，则实际运行时调用将根据 §7.5.4 中描述的函数成员调用规则进行处理。

> > **BILL WAGNER** 以下段落是关键：扩展方法不能替换由类型作者定义的行为。

上述解析规则的直观效果如下：要定位方法调用所调用的特定方法，请从方法调用指示的类型开始，沿继承链向上查找，直到找到至少一个适用、可访问、非重写的方法声明。然后，对在该类型中声明的适用、可访问、非重写方法集执行类型推理和重载解析，并调用所选方法。如果未找到方法，则尝试将调用处理为扩展方法调用。

> > **ERIC LIPPERT** 根据此设计，即使在基类中可能找到“更好”的方法，派生类中的任何适用方法也优先。此设计的理由有两方面。

> 首先，派生类的实现者大概比基类的实现者拥有关于其类上此操作所需语义的更好信息；派生类之所以存在，是因为它为基类添加了一些功能或专业化。

> 其次，此设计避免了“易碎基类”问题系列中的一个问题。假设你有依赖于调用派生类中方法的代码。如果重载解析今天选择该方法，那么明天对基类的更改不应导致重载解析在重新编译后静默且突然地开始选择基类方法。

> 当然，此方案也引入了相反的场景：如果你依赖重载解析来选择基类的方法，那么向更派生类添加方法的人也可以在编译时静默地更改重载解析的选择。然而，此“易碎派生类”问题在实际生产代码中很少是问题；大多数时候，出于上述原因，你希望选择更派生的方法。





**JON SKEET** 虽然我大部分情况下都同意 Eric 的推理，但这种设计允许出现一种不幸的情况。如果派生类引入了基类方法的新重载，*并且* *重写* *了* *基* *类* *方* *法*，那么显然该派生类知道基类方法的存在——然而在选择方法时，该重写仍然不会被考虑，直到算法到达基类。例如，考虑派生类中的以下方法，基类声明了明显的虚方法：

```text
public void Foo(object x) { ... }
public override void Foo(int y) { ... }
```

对派生类型表达式进行 `Foo(10)` 调用将选择第一个方法——这与我曾向其展示这种设计的每一位非微软开发人员的预期相悖。

## 7.6.5.2 扩展方法调用

在一种形式的方法调用（§7.5.1）中

```text
expr.identifier(args)
expr.identifier()
expr.identifier<typeargs>()
expr.identifier<typeargs>(args)
```

如果调用的正常处理未找到适用的方法，则会尝试将该构造作为扩展方法调用进行处理。如果 *expr* 或 *args* 中的任何一个具有编译时类型 *dynamic*，则扩展方法不适用。

> **VLADIMIR RESHETNIKOV** 最后一条规则不适用于类型为 *dynamic* 的 *ref*/*out* 参数。

目标是找到最佳的 *类型名* *C*，以便相应的静态方法调用可以进行：

```text
C.identifier(expr)
C.identifier(expr, args)
C.identifier<typeargs>(expr)
C.identifier<typeargs>(expr, args)
```

扩展方法 $C_i.M_j$ 是 *合格* 的，条件是：

- $C_i$ 是非泛型、非嵌套类。
- $M_j$ 的名称是 *identifier*。
- $M_j$ 可访问，并且在按上述方式作为静态方法应用于参数时适用。
- 存在从 $expr$ 到 $M_j$ 第一个参数类型的隐式标识、引用或装箱转换。

> **ERIC LIPPERT** 此规则确保扩展 `double` 的方法不会同时扩展 `int`。它还确保不会在匿名函数或方法组上定义扩展方法。

查找 C 的过程如下：

- 从最近的封闭命名空间声明开始，继续处理每个封闭命名空间声明，最后以包含的编译单元结束，依次尝试查找扩展方法的候选集：
  - 如果给定的命名空间或编译单元直接包含带有合格扩展方法 $M_j$ 的非泛型类型声明 $C_i$，则这些扩展方法的集合即为候选集。
  - 如果给定命名空间或编译单元中 using 命名空间指令导入的命名空间直接包含带有合格扩展方法 $M_j$ 的非泛型类型声明 $C_i$，则这些扩展方法的集合即为候选集。
- 如果在任何封闭命名空间声明或编译单元中都未找到候选集，则发生编译时错误。
- 否则，将如 (§7.5.3) 中所述对候选集应用重载决议。如果未找到单个最佳方法，则发生编译时错误。
- C 是将最佳方法声明为扩展方法的类型。

使用 C 作为目标，方法调用随后将作为静态方法调用（§7.5.4）进行处理。

> **BILL WAGNER** 这种处理过程有些复杂，并加强了这样的建议：你不应在不同的命名空间中创建重复的扩展方法。

> **PETER SESTOFT** 很容易将扩展方法视为一种仅在没有合适的普通实例方法可用时才调用的非虚拟实例方法的有趣变体。不幸的是，结构体类型 S 上的扩展方法 Set<T>(this S s) 与 S 上的实例方法并不完全相同，因为调用 s.SetX() 将转换为调用 SetX(s)，该调用按值传递结构体 s，从而复制它。任何副作用都会发生在副本上，而不是原始结构体 s 上——这是结构体类型永远不应具有可变字段的又一个原因。

> **JON SKEET** 扩展方法的一个问题在于，意外导入比你预期或想要的更多内容是如此容易。我更希望这个过程更加明确，例如使用一种新的 using 指令：
>
> using static System.Linq.Enumerable;
>
> 这样将允许类库公开扩展方法，而不会给那些不想使用它们的用户带来 IntelliSense 混淆。此外，它将为代码维护者提供一个提示，警告他们应预期在该编译单元中看到某些扩展方法的使用。

前面的规则意味着实例方法优先于扩展方法，内部命名空间声明中可用的扩展方法优先于外部命名空间声明中可用的扩展方法，并且直接在命名空间中声明的扩展方法优先于通过 using 命名空间指令导入到同一命名空间中的扩展方法。例如：

```text
public static class E
{
    public static void F(this object obj, int i) { }
    public static void F(this object obj, string s) { }
}

class A { }
class B
{
    public void F(int i) { }
}

class C
{
    public void F(object obj) { }
}
```

```text
class X
{
    static void Test(A a, B b, C c) {
        a.F(1);             // E.F(object, int)
        a.F("hello");       // E.F(object, string)
        b.F(1);             // B.F(int)
        b.F("hello");       // B.F(object, string)
        c.F(1);             // C.F(object)
        c.F("hello");       // C.F(object)
    }
}
```

在示例中，B 的方法优先于第一个扩展方法，C 的方法优先于两个扩展方法。

```text
public static class C
{
    public static void F(this int i) {
        Console.WriteLine("C.F(this int)", i);
    }

    public static void G(this int i) {
        Console.WriteLine("C.G(this int)", i);
    }

    public static void H(this int i) {
        Console.WriteLine("C.H(this int)", i);
    }
}
```

```text
namespace N1
{
    public static class D
    {
        public static void F(this int i) {
            Console.WriteLine("D.F(this int)", i);
        }

        public static void G(this int i) {
            Console.WriteLine("D.G(this int)", i);
        }
    }
}
```

```text
namespace N2
{
    using N1;

    public static class E
    {
        public static void F(this int i) {
            Console.WriteLine("E.F(this int)", i);
        }
    }
}
```

```text
class Test
{
    static void Main(string[] args)
    {
        1.F();
        2.G();
        3.H();
    }
}
```

此示例的输出为

```text
E.F(1)
D.G(2)
C.H(3)
```

D.G 优先于 C.G，E.F 优先于 D.F 和 C.F。

> **JOSEPH ALBAHARI** 实例方法优先于扩展方法的一个原因是，确保将扩展方法引入程序或框架时不会破坏现有代码。

> **ERIC LIPPERT** C# 查找扩展方法的方式导致了前面提到的“脆弱派生类”问题的一种变体。如果你依赖调用处理来选择扩展方法，但有人在类上引入了同名的实例方法，那么重新编译后将不再调用该扩展方法。
>
> 这种行为并非真正的问题——它通常正是你想要的。类上的方法比静态扩展方法拥有关于类内部结构的更多信息，因此应给予优先权。
>
> Microsoft C# 编译器不会发出警告，指出存在一个可作为所选实例方法替代方案的扩展方法。如果编译器发出此类警告，除了使用 #pragma 指令将其关闭之外，将没有简单的方法来“修复”该警告。





> JON SKEET 我认为在这种情况下，发出警告实际上是最合适的做法，以便提醒开发者注意：同名但含义不同的方法现在可能会被调用，而客户端代码无需做任何更改（重新编译除外）。在许多可以重新编译依赖扩展方法的整个代码库的情况下，不需要二进制兼容性，因此该方法可以被完全删除或重命名。在其他情况下，它可以转换为非扩展方法，从而允许与旧代码的二进制兼容性。完全忽略成员查找结果中的这一变化感觉是不对的。

### 7.6.5.3 委托调用

对于委托调用，调用表达式的主表达式必须是委托类型的值。此外，将委托类型视为具有与委托类型相同参数列表的函数成员，该委托类型必须适用于（§7.5.3.1）调用表达式的参数列表。

形式为 D(A) 的委托调用的运行时处理包括以下步骤，其中 D 是委托类型的主表达式，A 是可选的参数列表：

- 对 D 进行求值。如果此求值导致异常，则不再执行后续步骤。
- 检查 D 的值是否有效。如果 D 的值为 null，则抛出 System.NullReferenceException，且不再执行后续步骤。
- 否则，D 是委托实例的引用。对委托调用列表中的每个可调用实体执行函数成员调用（§7.5.4）。对于由实例和实例方法组成的可调用实体，调用的实例是可调用实体中包含的实例。

### 7.6.6 元素访问

元素访问由一个主非数组创建表达式、随后的 "[" 标记、随后的参数列表、随后的 "]" 标记组成。参数列表由一个或多个参数组成，参数之间用逗号分隔。

```
_element-access:_
    _primary-no-array-creation-expression_ \[ _argument-list_ \]
```

元素访问的参数列表不允许包含 ref 或 out 参数。

如果满足以下条件之一，则元素访问是动态绑定的（§7.2.2）：

- 主非数组创建表达式的编译时类型为 dynamic。
- 参数列表中至少一个表达式的编译时类型为 dynamic，且主非数组创建表达式没有数组类型。

在这种情况下，编译器将元素访问分类为 dynamic 类型的值。随后在运行时应用以下规则来确定元素访问的含义，使用运行时类型而非编译时类型，针对那些编译时类型为 dynamic 的主非数组创建表达式和参数列表表达式。如果主非数组创建表达式没有编译时类型 dynamic，则元素访问将按照 §7.5.4 中描述的方式进行有限的编译时检查。

如果元素访问的主非数组创建表达式是数组类型的值，则该元素访问是数组访问（§7.6.6.1）。否则，主非数组创建表达式必须是具有一个或多个索引器成员的类、结构或接口类型的变量或值，在这种情况下，该元素访问是索引器访问（§7.6.6.2）。

### 7.6.6.1 数组访问

对于数组访问，元素访问的主非数组创建表达式必须是数组类型的值。此外，数组访问的参数列表不允许包含命名参数。参数列表中的表达式数量必须与数组类型的秩相同，且每个表达式必须是 int、uint、long 或 ulong 类型，或者可以隐式转换为其中一种或多种类型。

求数组访问的结果是数组元素类型的变量——即，由参数列表中表达式的值所选中的数组元素。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_316_0.png)

形式为 P[A] 的数组访问的运行时处理包括以下步骤，其中 P 是数组类型的主非数组创建表达式，A 是参数列表：

- 对 P 进行求值。如果此求值导致异常，则不再执行后续步骤。
- 按从左到右的顺序求参数列表中的索引表达式。在求每个索引表达式后，执行隐式转换（§6.1）到以下类型之一：int、uint、long、ulong。选择列表中第一个存在隐式转换的类型。例如，如果索引表达式的类型是 **short**，则执行到 **int** 的隐式转换，因为从 **short** 到 **int** 和从 **short** 到 **long** 都存在隐式转换。如果求索引表达式或随后的隐式转换导致异常，则不再求其他索引表达式，也不再执行后续步骤。
- 检查 P 的值是否有效。如果 P 的值为 null，则抛出 System.NullReferenceException，且不再执行后续步骤。
- 将参数列表中每个表达式的值与 P 引用的数组实例的每个维度的实际边界进行检查。如果一个或多个值超出范围，则抛出 System.IndexOutOfRangeException，且不再执行后续步骤。
- 计算由索引表达式给出的数组元素的位置，该位置成为数组访问的结果。

### 7.6.6.2 索引器访问

对于索引器访问，*元素访问* 的 *主非数组创建表达式* 必须是类、结构或接口类型的变量或值，并且该类型必须实现一个或多个与 *元素访问* 的 *参数列表* 适用的索引器。

形式为 P[A] 的索引器访问的绑定时处理包括以下步骤，其中 P 是类、结构或接口类型 T 的 *主非数组创建表达式*，A 是 *参数列表*：

- 构造 T 提供的索引器集合。该集合包含在 T 或 T 的基类型中声明的所有非重写声明且在当前上下文中可访问（§3.5）的索引器。
- 将集合缩减为适用且未被其他索引器隐藏的索引器。对集合中的每个索引器 S.I 应用以下规则，其中 S 是声明索引器 I 的类型：
  - 如果 I 相对于 A 不适用（§7.5.3.1），则从集合中移除 I。
  - 如果 I 相对于 A 适用（§7.5.3.1），则从集合中移除在 S 的基类型中声明的所有索引器。
  - 如果 I 相对于 A 适用（§7.5.3.1）且 S 是 object 以外的类类型，则从集合中移除在接口中声明的所有索引器。
- 如果得到的候选索引器集合为空，则不存在适用的索引器，并发生绑定时错误。
- 使用 §7.5.3 的重载解析规则识别候选索引器集合中的最佳索引器。如果无法识别单个最佳索引器，则索引器访问是歧义的，并发生绑定时错误。
- 按从左到右的顺序求参数列表中的索引表达式。处理索引器访问的结果是一个被分类为索引器访问的表达式。该索引器访问表达式引用上述步骤中确定的索引器，并具有关联的实例表达式 P 和关联的参数列表 A。

根据其使用的上下文，索引器访问会导致调用索引器的 get 访问器或 set 访问器。如果索引器访问是赋值的目标，则调用 set 访问器以分配新值（§7.17.1）。在所有其他情况下，调用 get 访问器以获取当前值（§7.11.1）。

> VLADIMIR RESHETNIKOV 如果相应的访问器缺失或不可访问，则发生编译时错误。

### 7.6.7 this 访问

this 访问由保留字 this 组成。

```
this-access:
    this
```

this 访问仅允许在实例构造函数、实例方法或实例访问器的块中使用。它具有以下含义之一：

- 当 this 在类的实例构造函数的主表达式中使用时，它被分类为一个值。该值的类型是使用发生所在类的实例类型（§10.3.1），该值是对正在构造的对象的引用。
- 当 this 在类的实例方法或实例访问器的主表达式中使用时，它被分类为一个值。该值的类型是使用发生所在类的实例类型（§10.3.1），该值是对调用该方法或访问器的对象的引用。
- 当 this 在结构的实例构造函数的主表达式中使用时，它被分类为一个变量。该变量的类型是使用发生所在结构的实例类型（§10.3.1），该变量表示正在构造的结构。结构的实例构造函数中的 this 变量的行为与结构类型的 out 参数完全相同——具体来说，这意味着该变量必须在实例构造函数的每个执行路径中被明确赋值。





- 当在结构体的实例方法或实例访问器的主表达式中使用 this 时，它被分类为变量。该变量的类型为使用发生所在结构体的实例类型（§10.3.1）。

- 如果方法或访问器不是迭代器（§10.14），则 this 变量表示调用该方法或访问器的结构体，其行为与结构体类型的 ref 参数完全相同。

- 如果方法或访问器是迭代器，则 this 变量表示调用该方法或访问器的结构体的副本，其行为与结构体类型的值参数完全相同。

> > **JON SKEET** 在值类型的方法中编写 `this = new CustomStruct(...);` 这种做法让我总觉得非常不妥。考虑到结构体在一开始就应该几乎总是不可变的，我想知道在全球 C# 代码库中，这种用法究竟找到了多少合理的应用。

在主表达式中，除上述列出的情况外使用 this 将导致编译时错误。特别是，不可能在静态方法、静态属性访问器或字段声明的变量初始化器中引用 this。

## 7.6.8 基访问

基访问由保留字 base 后跟“.”标记和标识符，或括在方括号中的参数列表组成：

```
base-access:
    base . identifier
    base [ argument-list ]
```

基访问用于访问被当前类或结构体中同名成员隐藏的基类成员。基访问仅允许在实例构造函数、实例方法或实例访问器的块中使用。当在类或结构体中出现 base.I 时，I 必须表示该类或结构体基类的成员。同样，当在类中出现 base[E] 时，基类中必须存在适用的索引器。

在绑定时，形式为 base.I 和 base[E] 的基访问表达式的求值方式，就好像它们被写成 ((B)this).I 和 ((B)this)[E] 一样，其中 B 是构造所在类或结构体的基类。因此，base.I 和 base[E] 对应于 this.I 和 this[E]，区别在于 this 被视为基类的实例。

> VLADIMIR RESHETNIKOV 如果后一种形式的基访问被动态分派（即，如果它带有 dynamic 类型的参数），则会发生编译时错误 (CS1972)。

当基访问引用虚函数成员（方法、属性或索引器）时，运行时（§7.5.4）确定调用哪个函数成员的方式会发生变化。被调用的函数成员是通过查找相对于 B 的该函数成员的最派生实现（§10.6.3）来确定的（而不是像在非基访问中通常那样，相对于 this 的运行时类型）。因此，在虚函数成员的重写中，可以使用基访问来调用该函数成员的继承实现。如果基访问引用的函数成员是抽象的，则会发生绑定时错误。

> ERIC LIPPERT 在 Microsoft C# 2.0 编译器及更高版本中，对虚方法的基调用会被代码生成为对编译时已知位于基类上的特定方法的非虚调用。如果你通过替换带有“中间”新虚拟重写的新版本库来绕过编译器，而不重新编译进行基调用的代码，则该代码将继续调用编译时识别的特定方法。简而言之，基调用不使用虚拟分派。转换为表达式树类型的 lambda 表达式中包含基访问是不合法的。

## 7.6.9 后置递增和递减运算符

```
post-increment-expression:
primary-expression ++

post-decrement-expression:
primary-expression --
```

后置递增或递减运算的操作数必须是被分类为变量、属性访问或索引器访问的表达式。该操作的结果是与操作数具有相同类型的值。

如果主表达式的编译时类型为 dynamic，则运算符会被动态绑定（§7.7.2），后置递增表达式或后置递减表达式的编译时类型为 dynamic，并且以下规则将在运行时使用主表达式的运行时类型应用。

如果后置递增或递减运算的操作数是属性或索引器访问，则该属性或索引器必须同时具有 get 和 set 访问器。如果不是这种情况，则会发生绑定时错误。

一元运算符重载决议（§7.3.3）用于选择特定的运算符实现。预定义的 ++ 和 -- 运算符适用于以下类型：sbyte、byte、short、ushort、int、uint、long、ulong、char、float、double、decimal 以及任何枚举类型。预定义的 ++ 运算符返回将 1 加到操作数所得的值，预定义的 -- 运算符返回将 1 从操作数减去所得的值。在 checked 上下文中，如果此加法或减法的结果超出结果类型的范围，且结果类型是整型或枚举类型，则会引发 System.OverflowException。

形式为 x++ 或 x-- 的后置递增或递减运算的运行时处理包括以下步骤：

- 如果 x 被分类为变量：
  - 对 x 求值以生成变量。
  - 保存 x 的值。
  - 使用保存的 x 值作为参数调用所选运算符。
  - 将运算符返回的值存储在 x 求值所给出的位置中。
  - 保存的 x 值成为操作的结果。

- 如果 x 被分类为属性或索引器访问：
  - 对与 x 关联的实例表达式（如果 x 不是静态的）和参数列表（如果 x 是索引器访问）求值，结果将用于后续的 get 和 set 访问器调用。
  - 调用 x 的 get 访问器并保存返回的值。
  - 使用保存的 x 值作为参数调用所选运算符。
  - 使用运算符返回的值作为其值参数调用 x 的 set 访问器。

> > **VLADIMIR RESHETNIKOV** 如果 `get` 访问器或 `set` 访问器缺失或不可访问，则会发生编译时错误。

- 保存的 x 值成为操作的结果。

++ 和 -- 运算符也支持前置表示法（§7.7.5）。通常，x++ 或 x-- 的结果是操作前 x 的值，而 ++x 或 --x 的结果是操作后 x 的值。无论哪种情况，操作后 x 本身的值都相同。

operator ++ 或 operator -- 实现可以使用后置或前置表示法调用。不可能为两种表示法拥有单独的运算符实现。

## 7.6.10 new 运算符

new 运算符用于创建类型的新实例。

new 表达式有三种形式：

- 对象创建表达式用于创建类类型和值类型的新实例。
- 数组创建表达式用于创建数组类型的新实例。
- 委托创建表达式用于创建委托类型的新实例。

new 运算符意味着创建类型的实例，但不一定意味着动态分配内存。特别是，值类型的实例不需要其所在变量之外的额外内存，并且在使用 new 创建值类型实例时不会发生动态分配。

### 7.6.10.1 对象创建表达式

对象创建表达式用于创建类类型或值类型的新实例。

```
object-creation-expression:
    new type ( argument-list_opt ) object-or-collection-initializer_opt
    new type object-or-collection-initializer

object-or-collection-initializer:
    object-initializer
    collection-initializer
```

对象创建表达式的类型必须是类类型、值类型或类型参数。类型不能是抽象类类型。

可选参数列表（§7.5.1）仅在类型为类类型或结构体类型时才被允许。

如果对象创建表达式包含对象初始化器或集合初始化器，则可以省略构造函数参数列表和括号。省略构造函数参数列表和括号相当于指定空参数列表。





包含对象初始化器或集合初始化器的对象创建表达式的处理，首先处理实例构造函数，然后处理由对象初始化器（§7.6.10.2）或集合初始化器（§7.6.10.3）指定的成员或元素初始化。

如果可选参数列表中的任何参数的编译时类型为 dynamic，则对象创建表达式将进行动态绑定（§7.2.2），并在运行时使用参数列表中编译时类型为 dynamic 的那些参数的运行时类型来应用以下规则。但是，对象创建会经过有限的编译时检查，如 §7.5.4 中所述。

形式为 new T(A) 的对象创建表达式的绑定时处理，其中 T 是类类型或值类型，A 是可选参数列表，包括以下步骤：

- 如果 T 是值类型且 A 不存在：
  - 对象创建表达式是默认构造函数调用。对象创建表达式的结果是类型 T 的值——即 §4.1.1 中定义的 T 的默认值。

- 否则，如果 T 是类型参数且 A 不存在：
  - 如果未为 T 指定值类型约束或构造函数约束（§10.1.5），则发生绑定时错误。
  - 对象创建表达式的结果是类型参数绑定到的运行时类型的值——即调用该类型默认构造函数的结果。运行时类型可以是引用类型或值类型。

- 否则，如果 T 是类类型或结构类型：
  - 如果 T 是抽象类类型，则发生编译时错误。
  - 要调用的实例构造函数是根据 §7.5.3 的重载解析规则确定的。候选实例构造函数集合由 T 中声明的所有可访问且对 A 适用的实例构造函数组成（§7.5.3.1）。如果候选实例构造函数集合为空，或无法识别出单个最佳实例构造函数，则发生绑定时错误。
  - 对象创建表达式的结果是类型 T 的值——即通过调用上述步骤中确定的实例构造函数生成的值。

- 否则，对象创建表达式无效，并发生绑定时错误。

即使对象创建表达式是动态绑定的，编译时类型仍为 T。

形式为 new T(A) 的对象创建表达式的运行时处理，其中 T 是类类型或结构类型，A 是可选参数列表，包括以下步骤：

- 如果 T 是类类型：
  - 分配类 T 的新实例。如果没有足够的内存来分配新实例，则会引发 System.OutOfMemoryException，并且不再执行后续步骤。
  - 新实例的所有字段都初始化为其默认值（§5.2）。
  - 根据函数成员调用规则（§7.5.4）调用实例构造函数。对新分配实例的引用会自动传递给实例构造函数，并且可以在该构造函数内部通过 this 访问该实例。

- 如果 T 是结构类型：
  - 通过分配临时局部变量来创建类型 T 的实例。由于结构类型的实例构造函数要求为正在创建的实例的每个字段确定性地赋值，因此无需初始化临时变量。
  - 根据函数成员调用规则（§7.5.4）调用实例构造函数。对新分配实例的引用会自动传递给实例构造函数，并且可以在该构造函数内部通过 this 访问该实例。

## 7.6.10.2 对象初始化器

对象初始化器为对象的零个或多个字段或属性指定值。

```
object-initializer:
    {  member-initializer-list<sub>opt</sub>  }
    {  member-initializer-list  ,  }

member-initializer-list:
    member-initializer
    member-initializer-list  ,  member-initializer

member-initializer:
    identifier  =  initializer-value

initializer-value:
    expression
    object-or-collection-initializer
```

对象初始化器由用 { 和 } 标记括起来并用逗号分隔的一系列成员初始化器组成。每个成员初始化器必须命名正在初始化的对象的可访问字段或属性，后跟等号以及表达式、对象初始化器或集合初始化器。对象初始化器包含

# 7. 表达式

多个针对同一字段或属性的成员初始化器是错误的。对象初始化器无法引用其正在初始化的新创建对象。

在等号后指定表达式的成员初始化器的处理方式与对字段或属性的赋值（§7.17.1）相同。

在等号后指定对象初始化器的成员初始化器是一个**嵌套对象初始化器**——即对嵌入对象的初始化。它不是向字段或属性赋予新值，而是将嵌套对象初始化器中的赋值视为对字段或属性成员的赋值。嵌套对象初始化器不能应用于值类型的属性，也不能应用于值类型的只读字段。

在等号后指定集合初始化器的成员初始化器是对嵌入集合的初始化。它不是向字段或属性赋予新集合，而是将初始化器中给出的元素添加到字段或属性引用的集合中。字段或属性必须是满足 §7.6.10.3 中指定要求的集合类型。

以下类表示带有两个坐标的点：

```csharp
public class Point
{
    int x, y;
    public int X { get { return x; } set { x = value; } }
    public int Y { get { return y; } set { y = value; } }
}
```

Point 的实例可以按如下方式创建和初始化：

```csharp
Point a = new Point { X = 0, Y = 1 };
```

这与以下代码效果相同：

```csharp
Point __a = new Point();
__a.X = 0;
__a.Y = 1;
Point a = __a;
```

其中 `__a` 是一个不可见且不可访问的临时变量。以下类表示由两个点创建的矩形：

```csharp
public class Rectangle
{
    Point p1, p2;
    public Point P1 { get { return p1; } set { p1 = value; } }
    public Point P2 { get { return p2; } set { p2 = value; } }
}
```

Rectangle 的实例可以按如下方式创建和初始化：

```
Rectangle r = new Rectangle {
    P1 = new Point { X = 8, Y = 1 },
    P2 = new Point { X = 2, Y = 3 }
};
```

这与以下代码效果相同：

```
Rectangle r = new Rectangle();
Point __p1 = new Point();
__p1.X = 0;
__p1.Y = 1;
r.P1 = __p1;
Point __p2 = new Point();
__p2.X = 2;
__p2.Y = 3;
r.P2 = __p2;
Rectangle r = r;
```

其中 __r、__p1 和 __p2 是不可见且不可访问的临时变量。

> **JOSEPH ALBAHARI** 使用隐藏临时变量消除了在初始化期间引发异常时最终得到部分初始化对象的可能性。相反，新构造的对象将被完全放弃：
> 
> ```
> Point p = null;
> int zero = 0;
> try { p = new Point { X = 3, Y = 4 / zero }; }
> // Throws DivideByZeroException
> catch { Console.WriteLine (p == null); }
> // True
> ```

> **ERIC LIPPERT** 使用隐藏临时变量也明确了确定赋值规则。此处的第二行与第一行不等效：
> 
> ```
> Point p1 = new Point(); // p1.Y = p1.X; // Legal
> Point p2 = new Point(); // Y = p2.X; // Not legal; p2 is not assigned yet
> ```
> 
> 如果 Rectangle 的构造函数分配两个嵌入 Point 实例：
> 
> ```
> public class Rectangle
> {
>     Point p1 = new Point();
>     Point p2 = new Point();
>     public Point P1 { get { return p1; } }
>     public Point P2 { get { return p2; } }
> }
> ```



以下构造可用于初始化嵌入的 Point 实例，而无需分配新实例：

```
Rectangle r = new Rectangle {
    P1 = { X = 0, Y = 1 },
    P2 = { X = 2, Y = 3 }
};
```

这与以下代码效果相同：

```
Rectangle r = new Rectangle();
r.P1.X = 0;
r.P1.Y = 1;
r.P2.X = 2;
r.P2.Y = 3;
Rectangle r = r;
```

## 7.6.10.3 集合初始化器

集合初始化器指定集合的元素。

```
collection-initializer:
    { element-initializer-list }
    { element-initializer-list , }

element-initializer-list:
    element-initializer
    element-initializer-list , element-initializer

element-initializer:
    non-assignment-expression
    { expression-list }

expression-list:
    expression
    expression-list , expression
```

集合初始化器由一系列元素初始化器组成，用 { 和 } 标记括起来，并用逗号分隔。每个元素初始化器指定要添加到正在初始化的集合对象的一个元素，并由用 { 和 } 标记括起来并用逗号分隔的表达式列表组成。单表达式元素初始化器可以不带大括号编写，但此时不能是赋值表达式，以避免与成员初始化器产生歧义。non-assignment-expression 产生式在 §7.18 中定义。

以下是包含集合初始化器的对象创建表达式示例：

```
List<int> digits = new List<int> { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
```

应用集合初始化器的集合对象必须是实现 `System.Collections.IEnumerable` 的类型，否则会发生编译时错误。对于按顺序指定的每个元素，集合初始化器都会在目标对象上调用一个 `Add` 方法，并将元素初始化器的表达式列表作为参数列表，对每次调用应用正常的重载解析。因此，集合对象必须为每个元素初始化器包含一个适用的 `Add` 方法。

> **ERIC LIPPERT**  此处的规则有点奇怪：只有当对象实现 `IEnumerable` 并具有 `Add` 方法时，集合初始化器才有效。请注意，我们在集合初始化器中从不调用 `IEnumerable` 的任何方法！那么为什么我们要要求它呢？C# 设计团队对现有对象进行了调查，并做出了以下发现。首先，几乎所有具有 `Add` 方法的对象要么是集合，要么正在实现某种算术运算。我们明确不希望这种设计成为算术运算的语法糖——仅用于集合创建。其次，在这些集合对象中，没有一个所有对象都实现的带有 `Add` 方法的通用接口。第三，所有集合都实现了 `IEnumerable`，但没有任何算术对象实现。出于所有这些原因，我们决定使用 `IEnumerable` 的存在加上一个 `Add` 方法作为判断集合初始化器是否有效的试金石。

以下类表示带有姓名和电话号码列表的联系人：

```
public class Contact
{
    string name;
    List<string> phoneNumbers = new List<string>();
    public string Name { get { return name; } set { name = value; } }
    public List<string> PhoneNumbers { get { return phoneNumbers; } }
}
```

可以按如下方式创建和初始化 `List<Contact>`：

```
var contacts = new List<Contact> {
    new Contact {
        Name = "Chris Smith",
        PhoneNumbers = { "286-555-0101", "425-882-8080" } },
    new Contact {
        Name = "Bob Harris",
        PhoneNumbers = { "650-555-0199" } }
};
```

这与以下代码效果相同：

```
var __clist = new List<Contact>();
    Contact __c1 = new Contact();
    __c1.Name = "Chris Smith";
    __c1.PhoneNumbers.Add("286-555-0101");
    __c1.PhoneNumbers.Add("425-882-8080");
    __clist.Add(__c1);
    Contact __c2 = new Contact();
    __c2.Name = "Bob Harris";
    __c2.PhoneNumbers.Add("650-555-0199");
    __clist.Add(__c2);
var contacts = __clist;
```

其中 `__clist`、`__c1` 和 `__c2` 是临时变量，除此之外不可见且不可访问。

## 7.6.10.4 *数组创建表达式*

*数组创建表达式* 用于创建 *数组类型* 的新实例。

```
array-creation-expression:
    new non-array-type [ expression-list ] rank-specifiers opt array-initializer opt
    new array-type array-initializer
    new rank-specifier array-initializer
```

第一种形式的数组创建表达式分配一个数组实例，其类型是从表达式列表中删除每个单独表达式后得到的类型。例如，数组创建表达式 `new int[10, 20]` 生成类型为 `int[,]` 的数组实例，而数组创建表达式 `new int[10][,]` 生成类型为 `int[, ,]` 的数组。表达式列表中的每个表达式必须是 *int*、*uint*、*long* 或 *ulong* 类型，或可隐式转换为其中一种或多种类型。每个表达式的值决定新分配数组实例中相应维度的长度。由于数组维度的长度必须为非负数，因此在表达式列表中带有负值的 *常量表达式* 是编译时错误。

除非在不安全上下文（§18.1）中，否则数组的布局未指定。

如果第一种形式的数组创建表达式包含数组初始化器，则表达式列表中的每个表达式必须是常量，并且表达式列表指定的秩和维度长度必须与数组初始化器的相匹配。

在第二种或第三种形式的数组创建表达式中，指定的数组类型或秩说明符的秩必须与数组初始化器的相匹配。各个维度长度是从数组初始化器中每个相应嵌套级别的元素数量推断出来的。因此，表达式

```
new int[,] {{0, 1}, {2, 3}, {4, 5}}
```

完全对应于

```
new int[3, 2] {{0, 1}, {2, 3}, {4, 5}}
```

第三种形式的数组创建表达式称为 *隐式类型数组创建表达式*。它与第二种形式类似，区别在于数组的元素类型没有显式给出，而是确定为数组初始化器中表达式集合的最佳公共类型（§7.5.2.14）。对于多维数组——即 *秩说明符* 包含至少一个逗号的数组——此集合包含嵌套 *数组初始化器* 中找到的所有 *表达式*。

数组初始化器在 §12.6 中有进一步描述。

对数组创建表达式求值的结果被分类为一个值——即指向新分配数组实例的引用。数组创建表达式的运行时处理包括以下步骤：

- 按从左到右的顺序求值 *表达式列表* 中的维度长度表达式。对每个表达式求值后，执行隐式转换（§6.1）到以下类型之一：int, uint, long, ulong。选择列表中第一个存在隐式转换的类型。如果表达式求值或随后的隐式转换导致异常，则不再求值后续表达式，也不执行后续步骤。

- 验证计算得到的维度长度值。如果一个或多个值小于零，则抛出 System.OverflowException 且不再执行后续步骤。

- 分配具有给定维度长度的数组实例。如果没有足够内存来分配新实例，则抛出 System.OutOfMemoryException 且不再执行后续步骤。

- 将新数组实例的所有元素初始化为其默认值（§5.2）。

- 如果数组创建表达式包含数组初始化器，则对数组初始化器中的每个表达式求值并将其分配给相应的数组元素。求值和赋值按照表达式在数组初始化器中编写的顺序执行——换句话说，元素按递增索引顺序初始化，最右侧的维度首先递增。如果给定表达式的求值或随后对相应数组元素的赋值导致异常，则不再初始化后续元素（因此其余元素将保持默认值）。





数组创建表达式允许用数组类型的元素实例化数组，但此类数组的元素必须手动初始化。例如，语句

```
int[][] a = new int[100];
```

创建一个包含 100 个 int[] 类型元素的一维数组。每个元素的初始值为 null。同一个数组创建表达式无法同时实例化子数组，而语句

```
int[][] a = new int[100][5]; // Error
```

会导致编译时错误。子数组的实例化必须手动执行，如下所示：

```
int[][] a = new int[100][];
for (int i = 0; i < 100; ++i) a[i] = new int[5];
```

> > **BILL WAGNER** 下面的注释违反了 FxCop 规则，但确实说明了在什么情况下应该违反该规则。

当数组的数组具有“矩形”形状——即子数组长度都相同时——使用多维数组更高效。在上面的示例中，数组的数组的实例化会创建 101 个对象——一个外部数组和 100 个子数组。相比之下，

```
int[,] = new int[100, 5];
```

仅创建一个对象——即一个二维数组——并在单个语句中完成分配。

> > **PETER SESTOFT** 语言规范中包含关于效率的陈述有些可疑，因为效率涉及实现而非语义。确实，与分配（随后管理）100 个包含 5 个整数的块相比，分配一个包含 500 个整数的单一块可能更快，但作用于“慢”的数组的数组表示的矩阵乘法算法可能比作用于“高效”的矩形数组表示的算法更快——可能要归功于 JIT 编译器的巧妙设计和现代 CPU 架构的结合。

以下是隐式类型数组创建表达式的示例：

```
var a = new[] { 1, 10, 100, 1000 }; // int[]
var b = new[] { 1, 1.5, 2, 5 }; // double[]
var c = new[] { { "hello", null }, { "world", "" } }; // string[,]
var d = new[] { 1, "one", 2, "two" }; // Error
```

最后一个表达式会导致编译时错误，因为 int 和 string 互相不能隐式转换，因此不存在最佳公共类型。在这种情况下，必须使用显式类型数组创建表达式——例如，指定类型为 object[]。或者，可以将其中一个元素强制转换为公共基类型，该基类型随后将成为推断的元素类型。

隐式类型数组创建表达式可以与匿名对象初始化器（57.6.10.6）结合，用于创建匿名类型的数据结构。例如：

```
var contacts = new[] {
 new {
 Name = "Chris Smith",
 PhoneNumbers = new[] { "206-555-0101", "425-882-8880" }
 },
 new {
 Name = "Bob Harris",
 PhoneNumbers = new[] { "650-555-0199" }
 }
};
```

## 7.6.10.5 委托创建表达式

委托创建表达式用于创建委托类型的新实例。

```
delegate-creation-expression:
delegate-type ( expression )
```

委托创建表达式的参数必须是方法组、匿名函数，或者是编译时类型为 dynamic 或委托类型的值。如果参数是方法组，它标识方法，对于实例方法，还标识要为其创建委托的对象。如果参数是匿名函数，它直接定义委托目标的参数和方法体。如果参数是值，它标识要创建其副本的委托实例。

如果表达式的编译时类型为 dynamic，则委托创建表达式将动态绑定（57.2.2），下面的规则将在运行时使用表达式的运行时类型应用。否则，规则将在编译时应用。

形式为 new D(E) 的委托创建表达式的绑定时处理（其中 D 是委托类型，E 是表达式）包含以下步骤：

- 如果 E 是方法组，则委托创建表达式的处理方式与从 E 到 D 的方法组转换（56.6）相同。
- 如果 E 是匿名函数，则委托创建表达式的处理方式与从 E 到 D 的匿名函数转换（56.5）相同。
- 如果 E 是值，则 E 必须与 D 兼容（§15.1），结果是对新创建的类型为 D 的委托的引用，该委托引用与 E 相同的调用列表。如果 E 与 D 不兼容，则会发生编译时错误。

形式为 new D(E) 的委托创建表达式的运行时处理（其中 D 是委托类型，E 是表达式）包含以下步骤：

- 如果 E 是方法组，则委托创建表达式将作为从 E 到 D 的方法组转换（§6.6）进行求值。
- 如果 E 是匿名函数，则委托创建将作为从 E 到 D 的匿名函数转换（§6.5）进行求值。
- 如果 E 是委托类型的值：
  - 求值 E。如果此求值导致异常，则不执行后续步骤。
  - 如果 E 的值为 null，则会引发 System.NullReferenceException，且不执行后续步骤。
  - 分配委托类型 D 的新实例。如果没有足够的可用内存来分配新实例，则会引发 System.OutOfMemoryException，且不执行后续步骤。
  - 使用与 E 给出的委托实例相同的调用列表初始化新的委托实例。

委托的调用列表在委托实例化时确定，并在委托的整个生命周期内保持不变。换句话说，一旦委托被创建，就不可能更改其目标可调用实体。当两个委托组合或一个从另一个中移除时（§15.1），会产生一个新委托；现有委托的内容不会更改。

不可能创建引用属性、索引器、用户定义运算符、实例构造函数、析构函数或静态构造函数的委托。

如上所述，当从方法组创建委托时，委托的形式参数列表和返回类型决定选择哪个重载方法。在示例中

```
delegate double DoubleFunc(double x);

class A
{
    DoubleFunc f = new DoubleFunc(Square);
    static float Square(float x) {
        return x * x;
    }
}

static double Square(double x) {
    return x * x;
}
```

f 字段被初始化为引用第二个 Square 方法的委托，因为该方法与 DoubleFunc 的形式参数列表和返回类型完全匹配。如果不存在第二个 Square 方法，则会发生编译时错误。

## 7.6.10.6 匿名对象创建表达式

匿名对象创建表达式用于创建匿名类型的对象。

```
anonymous-object-creation-expression:
    new anonymous-object-initializer

anonymous-object-initializer:
    { member-declarator-list_opt }
    { member-declarator-list , }

member-declarator-list:
    member-declarator
    member-declarator-list , member-declarator

member-declarator:
    simple-name
    member-access
    base-access
    identifier = expression
```

> > VLADIMIR RESHETNIKOV 只有当 base-access 形式为 base.identifier 时，它才能是 member-declarator；也就是说，这里不允许使用基索引器访问。

匿名对象初始化器声明一个匿名类型并返回该类型的实例。匿名类型是直接继承自 object 的无名类类型。匿名类型的成员是从用于创建类型实例的匿名对象初始化器推断出的一系列只读属性。具体来说，形式为

```
new { p1 = e1 , p2 = e2 , ... , pn = en }
```

声明形式为

```
class __Anonymous1
{
    private readonly T_1 f_1 ;
    private readonly T_2 f_2 ;
    ...
    private readonly T_n f_n ;

    public __Anonymous1(T_1 a_1, T_2 a_2,..., T_n a_n) {
        f_1 = a_1 ;
        f_2 = a_2 ;
        ...
        f_n = a_n ;
    }

    public T_1 p_1 { get { return f_1 ; } }
    public T_2 p_2 { get { return f_2 ; } }
    ...
    public T_n p_n { get { return f_n ; } }

    public override bool Equals(object o) { ... }
    public override int GetHashCode() { ... }
}
```

其中每个 \(T_i\) 都是相应表达式 \(e_x\) 的类型。*成员声明符* 中使用的表达式必须具有类型。因此，*成员声明符* 中的表达式为 null 或匿名函数会导致编译时错误。表达式具有不安全类型也会导致编译时错误。

> **ERIC LIPPERT** Microsoft 实现为匿名类型生成的实际代码比本讨论所暗示的要复杂一些，因为（稍后提到）希望在整个程序中使用相同的类型来表示结构等价的匿名类型。由于字段类型可能是受保护的嵌套类型，因此很难确定在哪里生成匿名类，以便它能有效地在不同派生类型之间共享。出于此原因，Microsoft 实现实际上会生成一个泛型类，然后使用适当的类型参数构造它。

匿名类型的名称由编译器自动生成，不能在程序文本中引用。

> **JON SKEET** 虽然听起来像是一个矛盾修辞法，但我非常希望看到命名的匿名类型：即与匿名类型一样易于表达，并具有不可变性、自然相等性以及属性的类型和名称安全性等相同属性的类——但带有名称。尽管许多工具可以将匿名类型“展开”为等效的普通类，但此时类型的简洁表达就丢失了。




在同一程序中，两个指定相同名称和编译时类型的属性序列且顺序相同的匿名对象初始化器将生成相同匿名类型的实例。

在示例中

```
var p1 = new { Name = "Lawnmower", Price = 495.00 };
var p2 = new { Name = "Shovel", Price = 26.95 };
p1 = p2;
```

最后一行的赋值是允许的，因为 p1 和 p2 具有相同的匿名类型。

匿名类型上的 Equals 和 GetHashCode 方法重写了从 object 继承的方法，并根据属性的 Equals 和 GetHashCode 进行定义，因此，相同匿名类型的两个实例当且仅当它们的所有属性都相等时才相等。

成员声明符可以缩写为简单名称（§7.5.2）、成员访问（§7.5.4）或基访问（§7.6.8）。这称为投影初始化器，是声明并赋值给同名属性的简写。具体来说，形式为

```
identifier
expr . identifier
```

的成员声明符分别与以下内容精确等价：

```
identifier = identifier
identifier = expr . identifier
```

因此，在投影初始化器中，标识符既选择值，也选择值被赋值的字段或属性。直观地说，投影初始化器投影的不仅仅是值，还有值的名称。

## 7.6.11 typeof 运算符

typeof 运算符用于获取类型的 System.Type 对象。

```
typeof-expression:
    typeof ( type )
    typeof ( unbound-type-name )
    typeof ( void )
```

```
unbound-type-name:
    identifier generic-dimension-specifier_opt
    identifier :: identifier generic-dimension-specifier_opt
    unbound-type-name . identifier generic-dimension-specifier_opt
```

```
generic-dimension-specifier:
  << commas_opt >>

commas:
  ,
  commas ,
```

typeof 表达式的第一种形式由 typeof 关键字和随后的带括号的类型组成。这种形式表达式的结果是指示类型的 System.Type 对象。对于任何给定类型，只有一个 System.Type 对象。这意味着对于类型 T，typeof(T) == typeof(T) 始终为 true。类型不能是 dynamic。

typeof 表达式的第二种形式由 typeof 关键字和随后的带括号的 unbound-type-name 组成。unbound-type-name 与 type-name（§3.8）非常相似，区别在于 unbound-type-name 包含 generic-dimension-specifier，而 type-name 包含 type-argument-list。当 typeof 表达式的操作数是同时满足 unbound-type-name 和 type-name 语法的标记序列——即，当它既不包含 generic-dimension-specifier 也不包含 type-argument-list 时——该标记序列被视为 type-name。unbound-type-name 的含义按以下方式确定：

- 通过将每个 generic-dimension-specifier 替换为具有相同数量逗号和关键字 object 作为每个类型参数的 type-argument-list，将标记序列转换为 type-name。
- 在忽略所有类型参数约束的情况下，计算生成的 type-name。
- unbound-type-name 解析为与生成的构造类型（§4.4.3）关联的无泛型类型。

typeof 表达式的结果是生成的无泛型类型的 System.Type 对象。

typeof 表达式的第三种形式由 typeof 关键字和随后的带括号的 void 关键字组成。这种形式表达式的结果是表示类型缺失的 System.Type 对象。typeof(void) 返回的类型对象与任何类型返回的类型对象都不同。这种特殊类型对象在允许对语言中的方法进行反射的类库中很有用，其中这些方法希望有一种方式来使用 System.Type 的实例来表示任何方法（包括 void 方法）的返回类型。

typeof 运算符可用于类型参数。结果是绑定到类型参数的运行时类型的 System.Type 对象。typeof 运算符也可用于构造类型或无泛型类型（§4.4.3）。无泛型类型的 System.Type 对象与实例类型的 System.Type 对象不同。

实例类型在运行时始终是封闭构造类型，因此其 System.Type 对象取决于使用中的运行时类型参数，而无泛型类型没有类型参数。

### 示例

```
using System;

class X<T>
{
    public static void PrintTypes() {
        Type[] t = {
            typeof(int),
            typeof(System.Int32),
            typeof(string),
            typeof(double[]),
            typeof(void),
            typeof(T),
            typeof(X<>),
            typeof(X<int>),
            typeof(X<X<T>>),
        };
        for (int i = 0; i < t.Length; i++) {
            Console.WriteLine(t[i]);
        }
    }
}

class Test
{
    static void Main() {
        X<int>.PrintTypes();
    }
}
```

产生以下输出：

```
System.Int32
System.Int32
System.String
System.Double[]
System.Void
System.Int32
X`1[System.Int32]
X`1[X`1[System.Int32]]
X`1[T]
```

请注意，int 和 System.Int32 是同一类型。

还请注意，typeof(X<>) 的结果不依赖于类型参数，但 typeof(X<T>) 的结果依赖于类型参数。

## 7.6.12 checked 和 unchecked 运算符

checked 和 unchecked 运算符用于控制整数类型算术运算和转换的溢出检查上下文。

```
checked-expression:
    checked ( expression )

unchecked-expression:
    unchecked ( expression )
```

checked 运算符在检查上下文中计算包含的表达式，unchecked 运算符在未检查上下文中计算包含的表达式。checked 表达式或 unchecked 表达式与带括号的表达式（§7.6.3）完全对应，区别在于包含的表达式在给定的溢出检查上下文中计算。

> JON SKEET 在大多数情况下，溢出表示错误——但根据我的经验，大多数开发者（包括我自己）通常默认不启用检查功能进行构建。显然，这种方法有性能损失，但这通常优于静默损坏的数据。将 /checked+ 设为调试构建的默认值、将 /checked- 设为发布构建的默认值可能是有意义的——尽管我通常对调试和发布之间的行为变化持谨慎态度。这有点像 Windows Forms 中跨线程异常的行为。unchecked 溢出行为几乎总是合适的一种情况是在 GetHashCode 实现中，其中生成的值的大小并不重要；本质上，它只是一个任意的位模式。

溢出检查上下文也可以通过 checked 和 unchecked 语句（§8.11）来控制。

以下操作受 checked 和 unchecked 运算符及语句建立的溢出检查上下文的影响：

- 当操作数为整数类型时，预定义的 ++ 和 -- 一元运算符（§7.6.9 和 §7.7.5）。
- 当操作数为整数类型时，预定义的 - 一元运算符（§7.7.2）。
- 当两个操作数均为整数类型时，预定义的 +、-、* 和 / 二元运算符（§7.8）。
- 从一种整数类型到另一种整数类型，或从 float 或 double 到整数类型的显式数值转换（§6.2.1）。

当上述操作之一生成的结果太大而无法在目标类型中表示时，执行操作的上下文控制结果行为：

- 在检查上下文中，如果操作是常量表达式（§7.19），则会发生编译时错误。否则，当操作在运行时执行时，会抛出 System.OverflowException。
- 在未检查上下文中，结果会被截断，丢弃不适合目标类型的任何高位。

对于未被任何 checked 或 unchecked 运算符或语句括起来的非常量表达式（在运行时计算的表达式），默认溢出检查上下文为未检查，除非外部因素（如编译器开关和执行环境配置）要求检查计算。

对于常量表达式（可以在编译时完全计算的表达式），默认溢出检查上下文始终为检查。除非常量表达式显式放置在未检查上下文中，否则表达式在编译时计算期间发生的溢出始终会导致编译时错误。

匿名函数的主体不受匿名函数所在的 checked 或 unchecked 上下文的影响。

在示例中

```
class Test
{
    static readonly int x = 1000000;
    static readonly int y = 1000000;

    static int F() {
        return checked(x * y); // Throws OverflowException
    }

    static int G() {
        return unchecked(x * y); // Returns -727379968
    }

    static int H() {
        return x * y; // Depends on default
    }
}
```

由于这些表达式都无法在编译时计算，因此不会报告编译时错误。在运行时，F 方法抛出 System.OverflowException，而 G




# 7. 表达式

method returns `-727379968` (the lower 32 bits of the out-of-range result). The behavior of the `H` method depends on the default overflow checking context for the compilation, but it is either the same as `F` or the same as `G`.

In the example

```
class Test
{
    const int x = 1000000;
    const int y = 1000000;

    static int F() {
        return checked(x * y); // Compile error, overflow
    }

    static int G() {
        return unchecked(x * y); // Returns -727379968
    }

    static int H() {
        return x * y; // Compile error, overflow
    }
}
```

the overflows that occur when evaluating the constant expressions in `F` and `H` cause compile-time errors to be reported because the expressions are evaluated in a checked context. An overflow also occurs when evaluating the constant expression in `G`, but since the evaluation takes place in an unchecked context, the overflow is not reported.

The **checked** and **unchecked** operators affect the overflow checking context only for those operations that are textually contained within the `"("` and `")"` tokens. The operators have no effect on function members that are invoked as a result of evaluating the contained expression. In the example

```
class Test
{
    static int Multiply(int x, int y) {
        return x * y;
    }

    static int F() {
        return checked(Multiply(1000000, 1000000));
    }
}
```

the use of **checked** in `F` does not affect the evaluation of `x * y` in `Multiply`, so `x * y` is evaluated in the default overflow checking context.

The **unchecked** operator is convenient when writing constants of the signed integral types in hexadecimal notation. For example:

```
class Test
{
    public const int AllBits = unchecked((int)0xFFFFFFFF);
    public const int HighBit = unchecked((int)0x80000000);
}
```

Both of the hexadecimal constants above are of type uint. Because the constants are outside the int range, without the unchecked operator, the casts to int would produce compile-time errors.

The checked and unchecked operators and statements allow programmers to control certain aspects of some numeric calculations. However, the behavior of some numeric operators depends on their operands' data types. For example, multiplying two decimals always results in an exception on overflow *even within an explicitly unchecked construct*. Similarly, multiplying two floats never results in an exception on overflow *even within an explicitly checked construct*. In addition, other operators are *never* affected by the mode of checking, whether default or explicit.

### 7.6.13 默认值表达式

A default value expression is used to obtain the default value (§5.2) of a type. Typically a default value expression is used for type parameters, since it may not be known if the type parameter is a value type or a reference type. (No conversion exists from the null literal to a type parameter unless the type parameter is known to be a reference type.)

```
default-value-expression:
    default ( type )
```

If the type in a default-value-expression evaluates at runtime to a reference type, the result is null converted to that type. If the type in a default-value-expression evaluates at runtime to a value type, the result is the value-type's default value (§4.1.2).

A default-value-expression is a constant expression (§7.19) if the type is a reference type or a type parameter that is known to be a reference type (§10.1.5). In addition, a default-value-expression is a constant expression if the type is one of the following value types: sbyte, byte, short, ushort, int, uint, long, ulong, char, float, double, decimal, bool, or any enumeration type.

> JOSEPH ALBAHARI 默认值表达式与泛型类型参数一起使用特别有用。Microsoft 的 LINQ 实现广泛使用此构造，例如在 FirstOrDefault、SingleOrDefault 和 DefaultIfEmpty 等运算符中。

### 7.6.14 匿名方法表达式

An anonymous-method-expression is one of two ways of defining an anonymous function. These are further described in §7.15.

### 7.7 一元运算符

The +, -, !, ~, ++, --, and cast operators are called the unary operators.

```
unary-expression:
    primary-expression
    + unary-expression
    - unary-expression
    ! unary-expression
    ~ unary-expression
    pre-increment-expression
    pre-decrement-expression
    cast-expression
```

If the operand of a unary-expression has the compile-time type dynamic, it is dynamically bound (§7.2.2). In this case, the compile-time type of the unary-expression is dynamic, and the resolution described below will take place at runtime using the runtime type of the operand.

### 7.7.1 一元加运算符

For an operation of the form +x, unary operator overload resolution (§7.3.3) is applied to select a specific operator implementation. The operand is converted to the parameter type of the selected operator, and the type of the result is the return type of the operator. The predefined unary plus operators are listed here:

```
int operator +(int x);
uint operator +(uint x);
long operator +(long x);
ulong operator +(ulong x);
float operator +(float x);
double operator +(double x);
decimal operator +(decimal x);
```

For each of these operators, the result is simply the value of the operand.

> ERIC LIPPERT 一元加运算符是世界上最无用的运算符。它被包含进来是为了完整性，以便你可以编写 int x = -30; int y = +40; 以强调该值为正数，以提高可读性。

### 7.7.2 一元减运算符

For an operation of the form -x, unary operator overload resolution (§7.3.3) is applied to select a specific operator implementation. The operand is converted to the parameter type of the selected operator, and the type of the result is the return type of the operator. The predefined negation operators are identified here:

- Integer negation:

```
int operator -(int x);
long operator -(long x);
```

The result is computed by subtracting x from zero. If the value of x is the smallest representable value of the operand type (-2^31 for int or -2^63 for long), then the mathematical negation of x is not representable within the operand type. If this occurs within a checked context, a System.OverflowException is thrown; if it occurs within an unchecked context, the result is the value of the operand and the overflow is not reported.

If the operand of the negation operator is of type uint, it is converted to type long, and the type of the result is long. An exception is the rule that permits the int value -2147483648 (-2^31) to be written as a decimal integer literal (§2.4.4.2).

If the operand of the negation operator is of type ulong, a compile-time error occurs. An exception is the rule that permits the long value -9223372036854775808 (-2^63) to be written as a decimal integer literal (§2.4.4.2).

- Floating point negation:

```
float operator -(float x);
double operator -(double x);
```

The result is the value of x with its sign inverted. If x is NaN, the result is also NaN.

- Decimal negation:

```
decimal operator -(decimal x);
```

The result is computed by subtracting x from zero. Decimal negation is equivalent to using the unary minus operator of type System.Decimal.

### 7.7.3 逻辑否定运算符

For an operation of the form !x, unary operator overload resolution (§7.3.3) is applied to select a specific operator implementation. The operand is converted to the parameter type of the selected operator, and the type of the result is the return type of the operator. Only one predefined logical negation operator exists:

```
bool operator !(bool x);
```

This operator computes the logical negation of the operand: If the operand is true, the result is false. If the operand is false, the result is true.

### 7.7.4 按位取补运算符

For an operation of the form ~x, unary operator overload resolution (§7.3.3) is applied to select a specific operator implementation. The operand is converted to the parameter type of the selected operator, and the type of the result is the return type of the operator. The predefined bitwise complement operators are listed here:

```
int operator ~(int x);
uint operator ~(uint x);
long operator ~(long x);
ulong operator ~(ulong x);
```

For each of these operators, the result of the operation is the bitwise complement of x.

Every enumeration type E implicitly provides the following bitwise complement operator:

```
E operator ~(E x);
```

> BILL WAGNER 该运算符通常会为枚举创建一个无效值。

The result of evaluating ~x, where x is an expression of an enumeration type E with an underlying type U, is exactly the same as evaluating (E)(~(U)x).

### 7.7.5 前置递增和递减运算符

```
pre-increment-expression:
++ unary-expression

pre-decrement-expression:
-- unary-expression
```

The operand of a prefix increment or decrement operation must be an expression classified as a variable, a property access, or an indexer access. The result of the operation is a value of the same type as the operand.

If the operand of a prefix increment or decrement operation is a property or indexer access, the property or indexer must have both a get and a set accessor. If this is not the case, a binding-time error occurs.





一元运算符重载决议（§7.3.3）用于选择特定的运算符实现。预定义的 ++ 和 -- 运算符适用于以下类型：sbyte、byte、short、ushort、int、uint、long、ulong、char、float、double、decimal 以及任何枚举类型。预定义的 ++ 运算符返回将 1 加到操作数后产生的值，预定义的 -- 运算符返回将 1 从操作数中减去后产生的值。在 checked 上下文中，如果此加法或减法的结果超出结果类型的范围，且结果类型是整型或枚举类型，则会引发 System.OverflowException。

形式为 ++x 或 --x 的前置递增或递减运算的运行时处理包括以下步骤：

- 如果 x 被分类为变量：
  - 对 x 求值以生成变量。
  - 使用 x 的值作为参数调用所选运算符。
  - 将运算符返回的值存储在 x 求值所给出的位置中。
  - 运算符返回的值成为操作的结果。
- 如果 x 被分类为属性或索引器访问：
  - 对与 x 关联的实例表达式（如果 x 不是静态的）和参数列表（如果 x 是索引器访问）求值，并将结果用于后续的 get 和 set 访问器调用。
  - 调用 x 的 get 访问器。
  - 使用 get 访问器返回的值作为参数调用所选运算符。
  - 使用运算符返回的值作为其值参数调用 x 的 set 访问器。

> **VLADIMIR RESHETNIKOV** 如果 get 访问器或 set 访问器缺失或不可访问，则会发生编译时错误。

- 运算符返回的值成为操作的结果。

++ 和 -- 运算符也支持后缀表示法（§7.6.9）。通常，x++ 或 x-- 的结果是操作前 x 的值，而 ++x 或 --x 的结果是操作后 x 的值。在任一情况下，操作后 x 本身的值都相同。

> **ERIC LIPPERT** 请注意规范中的模糊词 "typically"。确实，这几乎总是如此，但规范并不 *要求* 如此。操作后 x 的值可能是任何东西；有人可能在另一个线程上修改 x，x 可能是一个在调用其 getter 时返回随机值的属性，等等。
>
> 考虑以下代码：
> `index = 0; value = this.arr[index++];`
>
> 我经常听到有人这样描述这段代码：“这会获取索引为零的元素，然后将 index 递增到一；递增发生在数组查找之后，因为 ++ 出现在 index 之后。”如果你仔细阅读规范，就会发现这个说法完全错误。事件的正确顺序是 (1) 记住 index 的当前值，(2) 递增 index，(3) 使用记住的值执行数组查找。递增发生在查找 *之前*，而不是之后。

## 7.7.6 转换表达式

转换表达式用于将表达式显式转换为给定类型。

```
cast-expression:
  ( type ) unary-expression
```

形式为 (T)E 的转换表达式（其中 T 是类型，E 是一元表达式）会将 E 的值显式转换为类型 T（§6.2）。如果不存在从 E 到 T 的显式转换，则会发生绑定时错误。否则，结果是显式转换产生的值。结果始终被分类为值，即使 E 表示一个变量。

> **ERIC LIPPERT** 转换运算符有点另类，这既因为其不寻常的语法，也因为其语义。转换运算符通常用于表示以下两种含义之一：(1) 我声明运行时的值不会是转换类型；不惜一切代码使我得到一个所需类型的新值；或 (2) 我声明运行时的值 *将* 是转换类型；如果我错了，请通过引发异常来验证我的说法。细心的读者会注意到这两者是 *相反* 的。虽然让一个运算符做两件相反的事是个不错的技巧，但结果是，很容易搞不清楚转换运算符 *实际* 在做什么。

转换表达式的语法会导致某些语法歧义。例如，表达式 (x)-y 可以被解释为转换表达式（将 -y 转换为类型 x 的转换），也可以被解释为加法表达式与带括号的表达式的组合（计算 x - y 的值）。

为解决转换表达式的歧义，存在以下规则：仅当以下至少一个条件为真时，用括号括起来的一个或多个标记（§2.3.3）序列才被视为转换表达式的开始：

- 标记序列是类型的正确语法，但不是表达式的正确语法。
- 标记序列是类型的正确语法，并且紧随右括号之后的标记是标记 '.'、标记 '['、标记 '('、标识符（§2.4.1）、文本（§2.4.4）或任何关键字（§2.4.3），但 as 和 is 除外。

上述术语“正确语法”仅表示标记序列必须符合特定的语法产生式。它特别不考虑任何组成标识符的实际含义。例如，如果 x 和 y 是标识符，那么 x.y 是类型的正确语法，即使 x.y 实际上不表示一个类型。

根据消歧规则，如果 x 和 y 是标识符，那么 (x).y、(x)(y) 和 (x)[y] 是转换表达式，但 (x) - y 不是，即使 x 标识一个类型。但是，如果 x 是标识预定义类型（例如 int）的关键字，那么所有四种形式都是转换表达式（因为这样的关键字本身不可能是表达式）。

## 7.8 算术运算符

*、/、%、+ 和 - 运算符称为算术运算符。

```
multiplicative-expression:
unary-expression
multiplicative-expression * unary-expression
multiplicative-expression / unary-expression
multiplicative-expression % unary-expression
```

```
additive-expression:
multiplicative-expression
additive-expression + multiplicative-expression
additive-expression - multiplicative-expression
```

如果算术运算符的一个操作数的编译时类型为 dynamic，则该表达式会进行动态绑定（§7.2.2）。在这种情况下，表达式的编译时类型为 dynamic，下面描述的解析将在运行时使用具有编译时类型 dynamic 的操作数的运行时类型进行。

> **PETER SESTOFT** 当将 `double` 等简单类型的值赋给类型为 `dynamic` 的变量时，通常必须在运行时进行装箱（作为对象存储在堆中）。因此，类型为 `dynamic` 的操作数的算术计算可能比具有简单编译时类型的计算要慢。例如，这个循环大约比 `sum` 被声明为 `double` 类型时慢六倍（在 Microsoft .NET 4.0 上）：
> ```
> dynamic sum = 0;
> for (int i=0; i<count; i++)
>     sum += (1.0 * i);
> ```
> 实际上，与其他一些动态类型语言中的算术相比，这非常快。

### 7.8.1 乘法运算符

对于形式为 x * y 的操作，会应用二元运算符重载决议（§7.3.4）来选择特定的运算符实现。操作数会转换为所选运算符的参数类型，结果的类型是运算符的返回类型。

预定义的乘法运算符如下所示。这些运算符都计算 x 和 y 的乘积。

- 整数乘法：
  - `int operator *(int x, int y);`
  - `uint operator *(uint x, uint y);`
  - `long operator *(long x, long y);`
  - `ulong operator *(ulong x, ulong y);`

在 checked 上下文中，如果乘积超出结果类型的范围，则会引发 System.OverflowException。在 unchecked 上下文中，不会报告溢出，并且超出结果类型范围的任何高阶有效位都会被丢弃。

- 浮点乘法：
  - `float operator *(float x, float y);`
  - `double operator *(double x, double y);`

乘积根据 IEEE 754 算术规则计算。下表列出了非零有限值、零、无穷大和 NaN 的所有可能组合的结果。在表中，x 和 y 是正有限值；z 是 x * y 的结果。如果结果对于目标类型来说太大，z 为无穷大。如果结果对于目标类型来说太小，z 为零。





| | +y | -y | +0 | -0 | +∞ | -∞ | NaN |
|---|---|---|---|---|---|---|---|
| +x | +z | -z | +0 | -0 | +∞ | -∞ | NaN |
| -x | -z | +z | -0 | +0 | -∞ | +∞ | NaN |
| +0 | +0 | -0 | +0 | -0 | NaN | NaN | NaN |
| -0 | -0 | +0 | -0 | +0 | NaN | NaN | NaN |
| +∞ | +∞ | -∞ | NaN | NaN | +∞ | -∞ | NaN |
| -∞ | -∞ | +∞ | NaN | NaN | -∞ | +∞ | NaN |
| NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |

- 十进制乘法：
  `decimal operator *(decimal x, decimal y);`

如果结果值太大无法在十进制格式中表示，则会引发 System.OverflowException。如果结果值太小无法在十进制格式中表示，则结果为零。在任何舍入之前，结果的精度是两个操作数精度之和。

十进制乘法等同于使用类型 System.Decimal 的乘法运算符。

> ■ 彼得·塞斯托夫 此处及本章其他地方文本提到“IEEE 754 浮点数”时，更准确的说法是“IEEE 754 二进制浮点数”，因为该 IEEE 标准的 2008 版本描述了二进制浮点数和十进制浮点数，而这两者是截然不同的！
> 
> 此外，以下规则由 IEEE 754 二进制浮点数标准规定，并受当前 Microsoft 和 Mono C# 实现的遵循：只要有一个或多个操作数是 NaN，结果就是 NaN，且结果的 NaN 有效载荷等于其中一个 NaN 操作数的有效载荷。64 位双精度浮点数的 NaN 有效载荷由其 51 个最低有效位组成（因此双精度浮点数可以表示 2^51——大约 2*10^15——个不同的 NaN）。32 位单精度浮点数的 NaN 有效载荷由其 22 个最低有效位组成（因此单精度浮点数可以表示 2^22——大约 4*10^6——个不同的 NaN）。

保留 NaN 有效载荷对于高效的科学计算非常重要。要使此方法真正发挥作用，除了算术运算符外，System.Math 中的数学函数也应遵循 IEEE 二进制浮点数标准。在当前实现中，它们大多都这样做。

.NET 库提供了方法 System.Double.IsNaN(d) 来测试 double 是否为 NaN。

对于 double 类型，它还提供了方法 DoubleToInt64Bits 和 Int64BitsToDouble，可用于获取和设置 NaN 有效载荷位：

```
public static long GetNaNPayload(double d) {
    return System.BitConverter.DoubleToInt64Bits(d) & 0x0007FFFFFFFFFFFF;
}

public static double MakeNaNPayload(long nanbits) {
    nanbits &= 0x0007FFFFFFFFFFFF;
    nanbits |= System.BitConverter.DoubleToInt64Bits(Double.NaN);
    return System.BitConverter.Int64BitsToDouble(nanbits);
}
```

奇怪的是，.NET 库没有针对 float 类型的相应方法，但可以使用不安全指针转换来实现相同效果。有关详细信息，请参见 §18.4 上的注释。

## 7.8.2 除法运算符

对于形式为 x / y 的操作，将应用二元运算符重载决议（§7.3.4）来选择特定的运算符实现。操作数将转换为所选运算符的参数类型，结果的类型是运算符的返回类型。

预定义的除法运算符如下所示。这些运算符均计算 x 和 y 的商。

- 整数除法：
  ```
  int operator /(int x, int y);
  uint operator /(uint x, uint y);
  long operator /(long x, long y);
  ulong operator /(ulong x, ulong y);
  ```

如果右操作数的值为零，则会引发 System.DivideByZeroException。

除法将结果向零舍入。因此，结果的绝对值是小于或等于两个操作数商的绝对值的最大可能整数。当两个操作数符号相同时，结果为零或正数；当两个操作数符号相反时，结果为零或负数。

如果左操作数是可表示的最小 int 或 long 值，且右操作数为 -1，则会发生溢出。在 checked 上下文中，这会导致引发 System.ArithmeticException（或其子类）。在 unchecked 上下文中，是否引发 System.ArithmeticException（或其子类）或不报告溢出且结果值为左操作数的值，由实现定义。

- 浮点除法：
  ```
  float operator /(float x, float y);
  double operator /(double x, double y);
  ```

商根据 IEEE 754 算术规则计算。下表列出了非零有限值、零、无穷大和 NaN 的所有可能组合的结果。在表中，x 和 y 为正有限值；z 是 x / y 的结果。如果结果对于目标类型来说太大，z 为无穷大。如果结果对于目标类型来说太小，z 为零。

| | +y | -y | +0 | -0 | +∞ | -∞ | NaN |
|---|---|---|---|---|---|---|---|
| +x | +z | -z | +∞ | -∞ | +0 | -0 | NaN |
| -x | -z | +z | -∞ | +∞ | -0 | +0 | NaN |
| +0 | +0 | -0 | NaN | NaN | +0 | -0 | NaN |
| -0 | -0 | +0 | NaN | NaN | -0 | +0 | NaN |
| +∞ | +∞ | -∞ | +∞ | -∞ | NaN | NaN | NaN |
| -∞ | -∞ | +∞ | -∞ | +∞ | NaN | NaN | NaN |
| NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |

- 十进制除法：
  `decimal operator /(decimal x, decimal y);`

如果右操作数的值为零，则会引发 System.DivideByZeroException。如果结果值太大无法在十进制格式中表示，则会引发 System.OverflowException。如果结果值太小无法在十进制格式中表示，则结果为零。结果的精度是能够保留等于真实数学结果最近可表示十进制值的结果的最小精度。

十进制除法等同于使用类型 System.Decimal 的除法运算符。

## 7.8.3 余数运算符

对于形式为 x % y 的操作，将应用二元运算符重载决议（§7.3.4）来选择特定的运算符实现。操作数将转换为所选运算符的参数类型，结果的类型是运算符的返回类型。

预定义的余数运算符如下所示。这些运算符均计算 x 和 y 之间除法的余数。

- 整数余数：

```
int operator %(int x, int y);
uint operator %(uint x, uint y);
long operator %(long x, long y);
ulong operator %(ulong x, ulong y);
```

x % y 的结果是 x - (x / y) * y 产生的值。如果 y 为零，则会引发 System.DivideByZeroException。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_353_0.png)

如果左操作数是最小 int 或 long 值且右操作数为 -1，则会引发 System.OverflowException。在任何情况下，x % y 不会在 x / y 不会引发异常的地方引发异常。

- 浮点余数：

```
float operator %(float x, float y);
double operator %(double x, double y);
```

下表列出了非零有限值、零、无穷大和 NaN 的所有可能组合的结果。在表中，x 和 y 为正有限值；z 是 x % y 的结果，计算方式为 x - n * y，其中 n 是小于或等于 x / y 的最大可能整数。这种余数计算方法与用于整数操作数的方法类似，但不同于 IEEE 754 定义（在该定义中，n 是最接近 x / y 的整数）。

| | +y | -y | +0 | -0 | +∞ | -∞ | NaN |
|---|---|---|---|---|---|---|---|
| +x | +z | +z | NaN | NaN | x | x | NaN |
| -x | -z | -z | NaN | NaN | -x | -x | NaN |
| +0 | +0 | +0 | NaN | NaN | +0 | +0 | NaN |
| -0 | -0 | -0 | NaN | NaN | -0 | -0 | NaN |
| +∞ | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| -∞ | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |

- 十进制余数：

`decimal operator %(decimal x, decimal y);`

如果右操作数的值为零，则会引发 System.DivideByZeroException。在任何舍入之前，结果的精度是两个操作数中较大的精度，且如果结果非零，其符号与 x 的符号相同。

十进制余数等同于使用类型 System.Decimal 的余数运算符。

> > 克里斯·塞尔斯 “余数”运算符在其他计算机语言中也称为“模运算”，有时表示为“mod”。如果你真是个极客，你会发现自己在（松散的）人类句子中使用“模运算”来代替“除了……之外”的短语，例如“除了测试、调试和文档之外，我们准备发布了！”

## 7.8.4 加法运算符

对于形式为 x + y 的操作，将应用二元运算符重载决议（§7.3.4）来选择特定的运算符实现。操作数将转换为所选运算符的参数类型，结果的类型是运算符的返回类型。

预定义的加法运算符如下所示。对于数值和枚举类型，预定义的加法运算符计算两个操作数的和。当一个或


当两个操作数均为 string 类型时，预定义的加法运算符会连接操作数的字符串表示形式。

- 整数加法:

```
int operator +(int x, int y);
uint operator +(uint x, uint y);
long operator +(long x, long y);
ulong operator +(ulong x, ulong y);
```

在 checked 上下文中，如果和超出结果类型的范围，则会引发 System.OverflowException。在 unchecked 上下文中，不会报告溢出，并且会丢弃超出结果类型范围的任何有效高位。

- 浮点数加法:

```
float operator +(float x, float y);
double operator +(double x, double y);
```

和按照 IEEE 754 算术规则计算。下表列出了非零有限值、零、无穷大和 NaN 的所有可能组合的结果。在表中，x 和 y 是非零有限值；z 是 x + y 的结果。如果 x 和 y 幅度相同但符号相反，则 z 为正零。如果 x + y 太大而无法在目标类型中表示，则 z 是与 x + y 符号相同的无穷大。

| | y | +0 | -0 | +∞ | -∞ | NaN |
|---|---|---|---|---|---|---|
| x | z | x | x | +∞ | -∞ | NaN |
| +0 | y | +0 | +0 | +∞ | -∞ | NaN |
| -0 | y | +0 | -0 | +∞ | -∞ | NaN |
| +∞ | +∞ | +∞ | +∞ | +∞ | NaN | NaN |
| -∞ | -∞ | -∞ | -∞ | NaN | -∞ | NaN |
| NaN | NaN | NaN | NaN | NaN | NaN | NaN |

- 十进制加法:

```
decimal operator +(decimal x, decimal y);
```

如果结果值太大而无法在 decimal 格式中表示，则会引发 System.OverflowException。在任何舍入之前，结果的精度是两个操作数精度中较大的一个。

decimal 加法等同于使用 System.Decimal 类型的加法运算符。

- 枚举加法。每个枚举类型隐式提供以下预定义运算符，其中 E 是枚举类型，U 是 E 的基础类型:

```
E operator +(E x, U y);
E operator +(U x, E y);
```

在运行时，这些运算符的求值结果完全等同于 (E)((U)x + (U)y)。

> BILL WAGNER 再次强调，枚举上的加法可能不会产生有效的枚举成员。所有算术运算符均适用此规则。

- 字符串连接:

```
string operator +(string x, string y);
string operator +(string x, object y);
string operator +(object x, string y);
```

这些二元 + 运算符的重载用于执行字符串连接。如果字符串连接的一个操作数为 null，则会替换为空字符串。否则，任何非字符串参数都会通过调用从类型 object 继承的虚拟 ToString 方法转换为其字符串表示形式。如果 ToString 返回 null，则会替换为空字符串。

```
using System;
class Test
{
    static void Main() {
        string s = null;
        Console.WriteLine("s =>" + s + "<"); // Displays s => <
        int i = 1;
        Console.WriteLine("i = " + i); // Displays i = 1
        float f = 1.2300E+15f;
        Console.WriteLine("f = " + f); // Displays f = 1.23E+15
        decimal d = 2.900m;
        Console.WriteLine("d = " + d); // Displays d = 2.900
    }
}
```

字符串连接运算符的结果是一个字符串，由左操作数的字符后跟右操作数的字符组成。字符串连接运算符永远不会返回 null 值。如果没有足够的可用内存来分配结果字符串，则可能会引发 System.OutOfMemoryException。

> JON SKEET 稍微令人惊讶的是，.NET 的 System.String 类型没有针对此情况的 + 运算符重载，直到你考虑到编译器可用的优化，因为它能够查看更多代码。诸如 a+b+c+d 这样的表达式不必产生三个中间字符串：对 String.Concat(a, b, c, d) 的单次调用允许更高效地执行连接。

- 委托组合。每个委托类型隐式提供以下预定义运算符，其中 D 是委托类型:

```
D operator +(D x, D y);
```

当两个操作数均为某个委托类型 D 时，二元 + 运算符执行委托组合。（如果操作数具有不同的委托类型，则会发生绑定时错误。）如果第一个操作数为 null，则操作的结果是第二个操作数的值（即使它也是 null）。否则，如果第二个操作数为 null，则操作的结果是第一个操作数的值。否则，操作的结果是一个新的委托实例，在调用时，它会先调用第一个操作数，然后调用第二个操作数。有关委托组合的示例，请参见 §7.8.5 和 §15.4。由于 System.Delegate 不是委托类型，因此未为其定义 operator +。

## 7.8.5 减法运算符

对于形式为 x - y 的操作，将应用二元运算符重载决议（§7.3.4）来选择特定的运算符实现。操作数将转换为所选运算符的参数类型，结果的类型是运算符的返回类型。

预定义的减法运算符如下所示。这些运算符都用 x 减去 y。

- 整数减法:

```
int operator -(int x, int y);
uint operator -(uint x, uint y);
long operator -(long x, long y);
ulong operator -(ulong x, ulong y);
```

在 checked 上下文中，如果差超出结果类型的范围，则会引发 System.OverflowException。在 unchecked 上下文中，不会报告溢出，并且会丢弃超出结果类型范围的任何有效高位。

- 浮点数减法:

```
float operator -(float x, float y);
double operator -(double x, double y);
```

差按照 IEEE 754 算术规则计算。下表列出了非零有限值、零、无穷大和 NaN 的所有可能组合的结果。在表中，x 和 y 是非零有限值；z 是 x - y 的结果。如果 x 和 y 相等，则 z 为正零。如果 x - y 太大而无法在目标类型中表示，则 z 是与 x - y 符号相同的无穷大。

| | y | +0 | -0 | +∞ | -∞ | NaN |
|---|---|---|---|---|---|---|
| x | z | x | x | -∞ | +∞ | NaN |
| +0 | -y | +0 | +0 | -∞ | +∞ | NaN |
| -0 | -y | -0 | +0 | -∞ | +∞ | NaN |
| +∞ | +∞ | +∞ | +∞ | NaN | +∞ | NaN |
| -∞ | -∞ | -∞ | -∞ | -∞ | NaN | NaN |
| NaN | NaN | NaN | NaN | NaN | NaN | NaN |

- 十进制减法:

```
decimal operator -(decimal x, decimal y);
```

如果结果值太大而无法在 decimal 格式中表示，则会引发 System.OverflowException。在任何舍入之前，结果的精度是两个操作数精度中较大的一个。

decimal 减法等同于使用 System.Decimal 类型的减法运算符。

- 枚举减法。每个枚举类型隐式提供以下预定义运算符，其中 E 是枚举类型，U 是 E 的基础类型:

```
U operator -(E x, E y);
```

该运算符的求值结果完全等同于 (U)((U)x - (U)y)。换句话说，该运算符计算 x 和 y 的序数值之差，结果的类型是枚举的基础类型。

```
E operator -(E x, U y);
```

该运算符的求值结果完全等同于 (E)((U)x - y)。换句话说，该运算符从枚举的基础类型减去一个值，产生一个枚举值。

- 委托移除。每个委托类型隐式提供以下预定义运算符，其中 D 是委托类型:

```
D operator -(D x, D y);
```

当两个操作数均为某个委托类型 D 时，二元 - 运算符执行委托移除。如果操作数具有不同的委托类型，则会发生绑定时错误。如果第一个操作数为 null，则操作的结果是 null。否则，如果第二个操作数为 null，则操作的结果是第一个操作数。否则，两个操作数都表示具有一个或多个条目的调用列表（§15.1），结果是一个新的调用列表，由第一个操作数的列表组成，并从中移除了第二个操作数的条目，前提是第二个操作数的列表是第一个列表的真连续子列表。（要确定子列表相等性，相应的条目将按委托相等运算符（§7.10.8）的方式进行比较。）否则，结果是左操作数的值。在此过程中，任一操作数的列表均不会更改。如果第二个操作数的列表与第一个操作数列表中的多个连续条目子列表匹配，则会移除最右侧的匹配连续条目子列表。如果移除导致列表为空，则结果为 null。例如：

```
delegate void D(int x);

class C
{
    public static void M1(int i) { /* ... */ }
    public static void M2(int i) { /* ... */ }
}

class Test
{
    static void Main() {
        D cd1 = new D(C.M1);
        D cd2 = new D(C.M2);
        D cd3 = cd1 + cd2 + cd2 + cd1; // M1 + M2 + M2 + M1
        cd3 -= cd1; // => M1 + M2 + M2
        cd3 = cd1 + cd2 + cd2 + cd1; // => M1 + M2 + M2 + M1
        cd3 -= cd1 + cd2; // => M2 + M1
        cd3 = cd1 + cd2 + cd2 + cd1; // => M1 + M2 + M2 + M1
        cd3 -= cd2 + cd2; // => M1 + M1
        cd3 = cd1 + cd2 + cd2 + cd1; // => M1 + M2 + M2 + M1
        cd3 -= cd2 + cd1; // => M1 + M2 + M2 + M1
        cd3 = cd1 + cd2 + cd2 + cd1; // => M1 + M2 + M2 + M1
        cd3 -= cd1 + cd1; // => M1 + M2 + M2 + M1
    }
}




## 7.9 移位运算符

The `<<` 和 `>>` 运算符用于执行位移位操作。

```
*shift*-expression:
additive-expression
*shift*-expression `<<` additive-expression
*shift*-expression >> additive-expression
```

如果 *shift*-表达式的一个操作数的编译时类型为 `dynamic`，则该表达式将动态绑定（§7.2.2）。在这种情况下，表达式的编译时类型为 `dynamic`，下面描述的解析将在运行时使用具有编译时类型 `dynamic` 的那些操作数的运行时类型进行。

对于形式为 x `<<` count 或 x `>>` count 的操作，将应用二元运算符重载解析（§7.3.4）来选择特定的运算符实现。操作数将转换为所选运算符的参数类型，结果的类型是运算符的返回类型。

在声明重载的移位运算符时，第一个操作数的类型必须始终是包含运算符声明的类或结构，第二个操作数的类型必须始终是 int。

预定义的移位运算符如下所示。

- 左移：

```
int operator `<<`(int x, int count);
uint operator `<<`(uint x, int count);
long operator `<<`(long x, int count);
ulong operator `<<`(ulong x, int count);
```

`<<` 运算符将 x 向左移动下面描述的计算出的位数。

x 结果类型范围之外的高位将被丢弃，剩余位向左移动，低位空位设置为零。

- 右移：

```
int operator `>>`(int x, int count);
uint operator `>>`(uint x, int count);
long operator `>>`(long x, int count);
ulong operator `>>`(ulong x, int count);
```

`>>` 运算符将 x 向右移动下面描述的计算出的位数。

当 x 的类型为 int 或 long 时，x 的低位将被丢弃，剩余位向右移动，如果 x 为非负数，则高位空位设置为零；如果 x 为负数，则设置为 1。

当 x 的类型为 uint 或 ulong 时，x 的低位将被丢弃，剩余位向右移动，高位空位设置为零。

对于预定义运算符，要移动的位数计算如下：

- 当 x 的类型为 int 或 uint 时，移位计数由 count 的低五位给出。换句话说，移位计数从 count & 0x1F 计算得出。

- 当 x 的类型为 long 或 ulong 时，移位计数由 count 的低六位给出。换句话说，移位计数从 count & 0x3F 计算得出。

如果得到的移位计数为零，移位运算符将简单地返回 x 的值。

```
JON SKEET Masking the shift count may be efficient, but it can make for some very confusing behavior:

for (int i = 0; i < 40; i++)
{
    Console.WriteLine(int.MaxValue >> 1);
}

This code prints values that are halved on each iteration—until they cycle back to int.MaxValue after reaching 0.
```

移位操作永远不会导致溢出，并在 checked 和 unchecked 上下文中产生相同的结果。

当 >> 运算符的左操作数为有符号整数类型时，运算符执行算术右移，即将操作数的最高位（符号位）的值传播到高位空位。当 >> 运算符的左操作数为无符号整数类型时，运算符执行逻辑右移，即高位空位始终设置为零。要执行与操作数类型推断相反的操作，可以使用显式转换。例如，如果 x 是 int 类型的变量，则操作 unchecked((int)((uint)x >> y)) 对 x 执行逻辑右移。

## 7.10 关系和类型测试运算符

==、!=、<、>、<=、>=、is 和 as 运算符称为关系和类型测试运算符。

```
relational-expression:
    shift-expression
    relational-expression < shift-expression
    relational-expression > shift-expression
    relational-expression <= shift-expression
    relational-expression >= shift-expression
    relational-expression is type
    relational-expression as type
```

```
equality-expression:
    relational-expression
    equality-expression == relational-expression
    equality-expression != relational-expression
```

`is` 运算符在 §7.10.10 中描述，`as` 运算符在 §7.10.11 中描述。

==、!=、<、>、<= 和 >= 运算符是 *比较运算符*。

如果比较运算符的一个操作数的编译时类型为 `dynamic`，则该表达式将动态绑定（§7.2.2）。在这种情况下，表达式的编译时类型为 `dynamic`，下面描述的解析将在运行时使用具有编译时类型 `dynamic` 的那些操作数的运行时类型进行。

对于形式为 `x op y` 的操作，其中 `op` 是比较运算符，将应用重载解析（§7.3.4）来选择特定的运算符实现。操作数将转换为所选运算符的参数类型，结果的类型是运算符的返回类型。

预定义的比较运算符在以下部分中描述。所有预定义的比较运算符都返回类型为 `bool` 的结果，如下表所示。

| 操作 | 结果 |
| :--- | :--- |
| `x == y` | 如果 `x` 等于 `y`，则为真，否则为假 |
| `x != y` | 如果 `x` 不等于 `y`，则为真，否则为假 |
| `x < y` | 如果 `x` 小于 `y`，则为真，否则为假 |
| `x > y` | 如果 `x` 大于 `y`，则为真，否则为假 |
| `x <= y` | 如果 `x` 小于或等于 `y`，则为真，否则为假 |
| `x >= y` | 如果 `x` 大于或等于 `y`，则为真，否则为假 |

### 7.10.1 整数比较运算符

此处列出了预定义的整数比较运算符：

```
bool operator ==(int x, int y);
bool operator ==(uint x, uint y);
bool operator ==(long x, long y);
bool operator ==(ulong x, ulong y);

bool operator !=(int x, int y);
bool operator !=(uint x, uint y);
bool operator !=(long x, long y);
bool operator !=(ulong x, ulong y);

bool operator <(int x, int y);
bool operator <(uint x, uint y);
bool operator <(long x, long y);
bool operator <(ulong x, ulong y);

bool operator >(int x, int y);
bool operator >(uint x, uint y);
bool operator >(long x, long y);
bool operator >(ulong x, ulong y);

bool operator <=(int x, int y);
bool operator <=(uint x, uint y);
bool operator <=(long x, long y);
bool operator <=(ulong x, ulong y);

bool operator >=(int x, int y);
bool operator >=(uint x, uint y);
bool operator >=(long x, long y);
bool operator >=(ulong x, ulong y);
```

这些运算符中的每一个都比较两个整数操作数的数值，并返回一个 bool 值，指示特定关系是否为真或假。

### 7.10.2 浮点比较运算符

此处列出了预定义的浮点比较运算符：

```
bool operator ==(float x, float y);
bool operator ==(double x, double y);

bool operator !=(float x, float y);
bool operator !=(double x, double y);

bool operator <(float x, float y);
bool operator <(double x, double y);

bool operator >(float x, float y);
bool operator >(double x, double y);

bool operator <=(float x, float y);
bool operator <=(double x, double y);

bool operator >=(float x, float y);
bool operator >=(double x, double y);
```

这些运算符根据 IEEE 754 标准的规则比较操作数：

- 如果任一操作数为 NaN，则除了 `!=` 运算符外，所有运算符的结果均为 `false`，而 `!=` 运算符的结果为 `true`。对于任意两个操作数，`x != y` 始终产生与 `!(x == y)` 相同的结果。但是，当一个或两个操作数为 NaN 时，`<`、`<=`、`>` 和 `>=` 运算符产生的结果与相反运算符的逻辑否定 *not* 相同。例如，如果 `x` 或 `y` 为 `NaN`，则 `x < y` 为 `false`，但 `!(x >= y)` 为 `true`。

- 当两个操作数都不是 NaN 时，运算符根据以下顺序比较两个浮点操作数的值：

```
--< <- -max < ... < -min < -0.0 == +0.0 < +min < ... < +max < +-
```

其中 `min` 和 `max` 分别是给定浮点格式可表示的最小和最大正有限值。此顺序的显著影响如下：

- 负零和正零被视为相等。

- 负无穷被视为小于所有其他值，但等于另一个负无穷。

- 正无穷被视为大于所有其他值，但等于另一个正无穷。

> **PETER SESTOF** 根据 `Object.Equals`，正零和负零也相等，因此由 `Object.GetHashCode` 计算的哈希码也应相等。不幸的是，在所有当前实现中并非如此。

> **JOSEPH ALBAHARI** 两个 NaN 值，虽然根据 `==` 运算符不相等，但根据 `Equals` 方法相等：
> ```
> double x = double.NaN;
> Console.WriteLine(x == x);    // False
> Console.WriteLine(x != x);    // True
> Console.WriteLine(x.Equals(x)); // True
> ```

一般来说，类型的 `Equals` 方法遵循对象必须等于其自身的原则。如果没有此假设，列表和字典将无法运行，因为将无法测试元素成员身份。但是，`==` 和 `!=` 运算符无需遵循此原则。

> **PETER SESTOF** 即使负载不同的 NaN（参见 §7.8.1 上的注释）也通过 `Object.Equals` 相等。





## 7.10.3 十进制比较运算符

预定义的十进制比较运算符列于此：

```
bool operator ==(decimal x, decimal y);
bool operator !=(decimal x, decimal y);
bool operator <(decimal x, decimal y);
bool operator >(decimal x, decimal y);
bool operator <=(decimal x, decimal y);
bool operator >=(decimal x, decimal y);
```

这些运算符中的每一个都比较两个十进制操作数的数值，并返回一个 bool 值，以指示特定关系是否为 true 或 false。每个十进制比较都等同于使用类型 System.Decimal 的相应关系或相等运算符。

## 7.10.4 布尔相等运算符

预定义的布尔相等运算符列于此：

```
bool operator ==(bool x, bool y);
bool operator !=(bool x, bool y);
```

如果 x 和 y 都为 true 或 x 和 y 都为 false，则 == 的结果为 true。否则，结果为 false。

如果 x 和 y 都为 true 或 x 和 y 都为 false，则 != 的结果为 false。否则，结果为 true。当操作数的类型为 bool 时，!= 运算符产生与 ^ 运算符相同的结果。

## 7.10.5 枚举比较运算符

每个枚举类型都隐式提供以下预定义的比较运算符：

```
bool operator ==(E x, E y);
bool operator !=(E x, E y);
bool operator <(E x, E y);
bool operator >(E x, E y);
bool operator <=(E x, E y);
bool operator >=(E x, E y);
```

计算 `x op y` 的结果，其中 x 和 y 是具有基础类型 U 的枚举类型 E 的表达式，而 op 是比较运算符之一，与计算 `((U)x) op ((U)y)` 的结果完全相同。换句话说，枚举类型比较运算符只是比较两个操作数的基础整型值。

## 7.10.6 引用类型相等运算符

预定义的引用类型相等运算符列于此：

```
bool operator ==(object x, object y);
bool operator !=(object x, object y);
```

这些运算符返回比较两个引用是否相等或不相等的结果。

由于预定义的引用类型相等运算符接受 object 类型的操作数，它们适用于所有未声明适用的 operator == 和 operator != 成员的类型。相反，任何适用的用户定义相等运算符都会有效地隐藏预定义的引用类型相等运算符。

预定义的引用类型相等运算符要求满足以下条件之一：

- 两个操作数都是已知为引用类型的值或文本 null。此外，从任一操作数的类型到另一操作数的类型存在显式引用转换（§6.2.4）。
- 一个操作数是类型 T 的值，其中 T 是类型参数，另一个操作数是文本 null。此外，T 没有值类型约束。

除非满足上述条件之一，否则会发生绑定时错误。这些规则的显著影响如下：

- 使用预定义的引用类型相等运算符比较已知在绑定时不同的两个引用是绑定时错误。例如，如果操作数的绑定时类型是两个类类型 A 和 B，且 A 和 B 互不派生，则两个操作数不可能引用同一个对象。因此，该操作被视为绑定时错误。
- 预定义的引用类型相等运算符不允许比较值类型操作数。因此，除非结构体类型声明其自身的相等运算符，否则无法比较该结构体类型的值。
- 预定义的引用类型相等运算符绝不会为其操作数引起装箱操作。执行此类装箱操作是没有意义的，因为对新分配的装箱实例的引用必然与所有其他引用不同。
- 如果类型参数类型 T 的操作数与 null 进行比较，且 T 的运行时类型是值类型，则比较结果为 false。

以下示例检查非约束类型参数类型的参数是否为 null。

```
class C<T>
{
    void F(T x) {
        if (x == null) throw new ArgumentNullException();
        ...
    }
}
```

即使 T 可能表示值类型，x == null 构造也是允许的，并且当 T 是值类型时，结果定义为 false。

> **比尔·瓦格纳** 如果使用 default(int?) 调用 C.F()，它将抛出异常。如果 HasValue 为 false，则可空类型被视为等于 null。

对于形式为 x == y 或 x != y 的操作，如果存在任何适用的 operator == 或 operator !=，则运算符重载决议（§7.3.4）规则将选择该运算符，而不是预定义的引用类型相等运算符。但是，通过显式将一个或两个操作数强制转换为 object 类型，始终可以选择预定义的引用类型相等运算符。示例

```
using System;
class Test
{
    static void Main()
    {
        string s = "Test";
        string t = string.Copy(s);
        Console.WriteLine(s == t);
        Console.WriteLine((object)s == t);
        Console.WriteLine(s == (object)t);
        Console.WriteLine((object)s == (object)t);
    }
}
```

产生以下输出

True
False
False
False

s 和 t 变量引用包含相同字符的两个不同字符串实例。第一个比较输出 True，因为当两个操作数的类型均为 string 时，会选择预定义的字符串相等运算符（§7.10.7）。其余比较均输出 False，因为当一个或两个操作数的类型为 object 时，会选择预定义的引用类型相等运算符。

请注意，上述技术对值类型没有意义。示例

```
class Test
{
    static void Main()
    {
        int i = 123;
        int j = 123;
        System.Console.WriteLine((object)i == (object)j);
    }
}
```

输出 False，因为强制转换创建了对两个独立装箱 int 值实例的引用。

## 7.10.7 字符串相等运算符

预定义的字符串相等运算符列于此：

```
bool operator ==(string x, string y);
bool operator !=(string x, string y);
```

当满足以下条件之一时，两个字符串值被视为相等：

- 两个值都是 null。
- 两个值都是非 null 引用，引用的字符串实例长度相同且每个字符位置的字符都相同。

字符串相等运算符比较字符串值，而不是字符串引用。当两个独立的字符串实例包含完全相同的字符序列时，字符串的值相等，但引用不同。如 §7.10.6 所述，引用类型相等运算符可用于比较字符串引用，而不是字符串值。

## 7.10.8 委托相等运算符

每个委托类型都隐式提供以下预定义的比较运算符：

```
bool operator ==(System.Delegate x, System.Delegate y);
bool operator !=(System.Delegate x, System.Delegate y);
```

在以下情况下，两个委托实例被视为相等：

- 如果任一委托实例为 null，则当且仅当两者都为 null 时它们才相等。
- 如果委托的运行时类型不同，则它们永远不相等。
- 如果两个委托实例都有调用列表（§15.1），则当且仅当它们的调用列表长度相同，并且一个的调用列表中的每个条目按顺序与另一个的调用列表中的相应条目相等（定义如下）时，这些实例才相等。

以下规则管理调用列表条目的相等性：

- 如果两个调用列表条目都引用同一静态方法，则这些条目相等。
- 如果两个调用列表条目都引用同一目标对象（由引用相等运算符定义）上的同一非静态方法，则这些条目相等。
- 由语义上相同的匿名函数表达式求值并带有相同（可能为空）的捕获外部变量实例集生成的调用列表条目，被允许（但不要求）相等。

## 7.10.9 相等运算符和 null

== 和 != 运算符允许一个操作数是可空类型的值，另一个操作数是 null 文本，即使不存在适用于该操作的预定义或用户定义运算符（未提升或提升形式）也是如此。

对于以下形式之一的操作

```
x == null  null == x  x != null  null != x
```

其中 x 是可空类型的表达式，如果运算符重载决议（§7.2.4）未能找到适用的运算符，则结果改为从 x 的 HasValue 属性计算得出。具体来说，前两种形式被转换为 x.HasValue，后两种形式被转换为 !x.HasValue。

## 7.10.10 is 运算符

is 运算符用于动态检查对象的运行时类型是否与给定类型兼容。操作 E is T 的结果是一个布尔值，其中 E 是表达式，T 是类型，该布尔值指示 E 是否可以通过引用转换、装箱转换或拆箱转换成功转换为类型 T。在为所有类型参数替换类型参数后，该操作按以下方式求值：



- 如果 E 是匿名函数，则会发生编译时错误。

- 如果 E 是方法组或 null 字面量，或者 E 的类型是引用类型或可空类型且 E 的值为 null，则结果为 false。

- 否则，让 D 表示 E 的动态类型，如下所示：
  - 如果 E 的类型是引用类型，D 是 E 引用的实例的运行时类型。
  - 如果 E 的类型是可空类型，D 是该可空类型的基础类型。
  - 如果 E 的类型是非可空值类型，D 是 E 的类型。

- 操作的结果取决于 D 和 T，如下所示：
  - 如果 T 是引用类型，则当 D 和 T 是同一类型，或 D 是引用类型且存在从 D 到 T 的隐式引用转换，或 D 是值类型且存在从 D 到 T 的装箱转换时，结果为 true。
  - 如果 T 是可空类型，则当 D 是 T 的基础类型时，结果为 true。
  - 如果 T 是非可空值类型，则当 D 和 T 是同一类型时，结果为 true。
  - 否则，结果为 false。

请注意，is 运算符不考虑用户定义的转换。

### 7.10.11 as 运算符

as 运算符用于将值显式转换为给定的引用类型或可空类型。与强制转换表达式（§7.7.6）不同，as 运算符永远不会抛出异常。相反，如果指示的转换不可能，则结果值为 null。

在形式为 E as T 的操作中，E 必须是表达式，T 必须是引用类型、已知为引用类型的类型参数或可空类型。此外，以下条件至少有一个必须为 true，否则会发生编译时错误：

- 存在从 E 到 T 的标识（§6.1.1）、隐式可空（§6.1.4）、隐式引用（§6.1.6）、装箱（§6.1.7）、显式可空（§6.2.3）、显式引用（§6.2.4）或拆箱（§6.2.5）转换。
- E 或 T 的类型是开放类型。
- E 是 null 字面量。

如果 E 的编译时类型不是 dynamic，则操作 E as T 产生与以下相同的结果：

```
E is T ? (T)(E) : (T)null
```

区别在于 E 仅被求值一次。可以预期编译器会将 E as T 优化为最多执行一次动态类型检查，而上述展开形式隐含了两次动态类型检查。

如果 E 的编译时类型是 dynamic，则与强制转换运算符不同，as 运算符不会进行动态绑定（§7.2.2）。因此，在这种情况下，展开形式为

E is T ? (T)(object)(E) : (T)null

请注意，某些转换（例如用户定义的转换）无法使用 as 运算符进行，而应改用强制转换表达式。

在示例中

```
class X
{
    public string F(object o) {
        return o as string;
        // Okay: string is a reference type
    }

    public T G<T>(object o) where T : Attribute {
        return o as T;
        // Okay: T has a class constraint
    }

    public U H<U>(object o) {
        return o as U;
        // Error: U is unconstrained
    }
}
```

G 的类型参数 T 已知是引用类型，因为它具有类约束。但是，H 的类型参数 U 未知；因此，在 H 中使用 as 运算符是不允许的。

> **CHRIS SELLS** 如果你使用 FxCop（你应该使用！），开箱即用时，它不喜欢你这样做：
>
> ```csharp
> if( x is Foo ) { ((Foo)x).DoFoo(); }
> ```
>
> 相反，它更希望你这样做：
>
> ```csharp
> Foo foo = x as Foo;
> if( foo != null ) { foo.DoFoo(); }
> ```
>
> 为什么？因为 is、as 和强制转换本质上都是相同的底层 .NET 操作，因此最好只执行一次操作，检查结果是否为 null，然后对非空结果执行某些操作，而不是执行两次操作。

> **JOSEPH ALBAHARI** 虽然 Chris 在技术上是对的，但这只是微优化。引用转换的开销很小。

> **CHRIS SELLS** 虽然 Joseph 完全正确，但我更多是在说如何让 FxCop 不找我的麻烦，而不是针对性能优化。

> **JOSEPH ALBAHARI** 有些人出于风格偏好，更喜欢使用 `as` 运算符而不是强制转换运算符。`as` 运算符的一个优点是，其使用明确表明该转换不是数值转换或用户定义的转换。但是，为引用转换普遍偏好 `as` 运算符的问题在于，失败的转换求值为 `null` 并不总是可取的。为了说明这一点，请考虑如果 `s` 引用的对象不是字符串时，以下代码的结果：
>
> ```
> int length1 = ((string) s).Length; // Throws InvalidCastException
> int length2 = (s as string).Length; // Throws NullReferenceException
> ```
>
> 第一行抛出一个信息丰富的 InvalidCastException，而第二行抛出一个（歧义的）NullReferenceException。（`s` 是 null 还是类型错误？）

> **JON SKEET** `as` 运算符几乎总是在之后跟随一个 null 检查——以至于它几乎应该拥有自己的语句类型：
>
> ```
> // Would be equivalent to the code in Chris's notation
> asif (Foo foo = x)
> {
>     foo.DoFoo();
> }
> ```
>
> 增加一种全新的语句可能有些过度——但当前模式的笨拙令人恼火。

### 7.11 逻辑运算符

`&`、`^` 和 `|` 运算符称为逻辑运算符。

```
and-expression:
    equality-expression
    and-expression & equality-expression
```

```
exclusive-or-expression:
    and-expression
    exclusive-or-expression ^ and-expression

inclusive-or-expression:
    exclusive-or-expression
    inclusive-or-expression | exclusive-or-expression
```

如果逻辑运算符的一个操作数的编译时类型是 dynamic，则该表达式会进行动态绑定（§7.2.2）。在这种情况下，表达式的编译时类型是 dynamic，下面描述的解析过程将在运行时使用具有编译时类型 dynamic 的操作数的运行时类型进行。

对于形式为 x op y 的操作，其中 op 是逻辑运算符之一，将应用重载解析（§7.3.4）来选择特定的运算符实现。操作数将转换为所选运算符的参数类型，结果的类型是运算符的返回类型。

预定义的逻辑运算符在以下部分中描述。

#### 7.11.1 整型逻辑运算符

此处列出了预定义的整型逻辑运算符：

```
int operator &(int x, int y);
uint operator &(uint x, uint y);
long operator &(long x, long y);
ulong operator &(ulong x, ulong y);

int operator |(int x, int y);
uint operator |(uint x, uint y);
long operator |(long x, long y);
ulong operator |(ulong x, ulong y);

int operator ^(int x, int y);
uint operator ^(uint x, uint y);
long operator ^(long x, long y);
ulong operator ^(ulong x, ulong y);
```

& 运算符计算两个操作数的按位逻辑 AND，| 运算符计算两个操作数的按位逻辑 OR，^ 运算符计算两个操作数的按位逻辑异或。这些操作不可能发生溢出。

#### 7.11.2 枚举逻辑运算符

每个枚举类型 E 隐式提供以下预定义逻辑运算符：

```
E operator &(E x, E y);
E operator |(E x, E y);
E operator ^(E x, E y);
```

求值 x op y 的结果（其中 x 和 y 是具有基础类型 U 的枚举类型 E 的表达式，op 是逻辑运算符之一）与求值 (E)((U)x op (U)y) 完全相同。换句话说，枚举类型逻辑运算符只是对两个操作数的基础类型执行逻辑操作。

#### 7.11.3 布尔逻辑运算符

此处列出了预定义的布尔逻辑运算符：

```
bool operator &(bool x, bool y);
bool operator |(bool x, bool y);
bool operator ^(bool x, bool y);
```

如果 x 和 y 都为 true，则 x & y 的结果为 true。否则，结果为 false。

如果 x 或 y 中至少有一个为 true，则 x | y 的结果为 true。否则，结果为 false。

如果 x 为 true 且 y 为 false，或 x 为 false 且 y 为 true，则 x ^ y 的结果为 true。否则，结果为 false。当操作数类型为 bool 时，^ 运算符计算的结果与 != 运算符相同。

#### 7.11.4 可空布尔逻辑运算符

可空布尔类型 bool? 可以表示三个值：true、false 和 null。它在概念上与 SQL 中用于布尔表达式的三值类型相似。为确保 bool? 操作数的 & 和 | 运算符产生的结果与 SQL 的三值逻辑一致，提供了以下预定义运算符：

```
bool? operator &(bool? x, bool? y);
bool? operator |(bool? x, bool? y);
```

下表列出了这些运算符对 true、false 和 null 的所有组合所产生的结果：

| x | y | x & y | x \| y |
|---|---|---|---|
| true | true | true | true |
| true | false | false | true |
| true | null | null | true |
| false | true | false | true |
| false | false | false | false |
| false | null | false | null |
| null | true | null | true |
| null | false | false | null |
| null | null | null | null |





## 7.12 条件逻辑运算符

The && 和 || 运算符称为条件逻辑运算符。它们也称为“短路”逻辑运算符。

```
conditional-and-expression:
inclusive-or-expression
conditional-and-expression && inclusive-or-expression
```

```
conditional-or-expression:
conditional-and-expression
conditional-or-expression || conditional-and-expression
```

The && 和 || 运算符是 & 和 | 运算符的条件版本：

- 操作 x && y 对应于操作 x & y，但仅当 x 不为 false 时才会对 y 求值。
- 操作 x || y 对应于操作 x | y，但仅当 x 不为 true 时才会对 y 求值。

If an operand of a conditional logical operator has the compile-time type dynamic, then the expression is dynamically bound (§7.2.2). In this case, the compile-time type of the expression is dynamic, and the resolution described below will take place at runtime using the runtime type of those operands that have the compile-time type dynamic.

An operation of the form x && y or x || y is processed by applying overload resolution (§7.3.4) as if the operation was written x & y or x | y. Then，

- 如果重载解析未能找到单个最佳运算符，或者重载解析选择了预定义的整数逻辑运算符之一，则会发生绑定时错误。
- 否则，如果所选运算符是预定义的布尔逻辑运算符（§7.11.3）或可空布尔逻辑运算符（§7.11.4）之一，则该操作按 §7.12.1 中所述进行处理。
- 否则，所选运算符是用户定义的运算符，该操作按 §7.12.2 中所述进行处理。

It is not possible to directly overload the conditional logical operators. However, because the conditional logical operators are evaluated in terms of the regular logical operators, overloads of the regular logical operators are, with certain restrictions, also considered overloads of the conditional logical operators. This situation is described further in §7.12.2.

When the operands of `&&` or `||` are of type `bool`, or when the operands are of types that do not define an applicable operator `&` or operator `|` but do define implicit conversions to `bool`, the operation is processed as follows:

- 操作 `x && y` 的求值方式为 `x ? y : false`。换句话说，首先对 `x` 求值并将其转换为类型 `bool`。然后，如果 `x` 为 true，则对 `y` 求值并将其转换为类型 `bool`，这成为操作的结果。否则，操作的结果为 `false`。
- 操作 `x || y` 的求值方式为 `x ? true : y`。换句话说，首先对 `x` 求值并将其转换为类型 `bool`。然后，如果 `x` 为 true，则操作的结果为 true。否则，对 `y` 求值并将其转换为类型 `bool`，这成为操作的结果。

## 7.12.2 用户定义的条件逻辑运算符

When the operands of `&&` or `||` are of types that declare an applicable user-defined operator `&` or operator `|`, both of the following must be true, where T is the type in which the selected operator is declared：

- 所选运算符的返回类型和每个参数的类型必须为 T。换句话说，该运算符必须计算两个类型为 T 的操作数的逻辑 AND 或逻辑 OR，并返回类型为 T 的结果。
- T 必须包含运算符 `true` 和运算符 `false` 的声明。

A binding-time error occurs if either of these requirements is not satisfied. Otherwise, the `&&` or `||` operation is evaluated by combining the user-defined operator `true` or operator `false` with the selected user-defined operator：

- 操作 `x && y` 的求值方式为 `T::false(x) ? x : T::&(x, y)`，其中 T::false(x) 是对 T 中声明的运算符 `false` 的调用，T::&(x, y) 是对所选运算符 `&` 的调用。换句话说，首先对 `x` 求值并在结果上调用运算符 `false` 以确定 `x` 是否绝对为 false。然后，如果 `x` 绝对为 false，则操作的结果为先前为 x 计算的值。否则，对 `y` 求值，并在先前为 `x` 计算的值和为 `y` 计算的值上调用所选运算符 `&` 以生成操作的结果。
- 操作 `x || y` 的求值方式为 `T::true(x) ? x : T::|(x, y)`，其中 T::true(x) 是对 T 中声明的运算符 `true` 的调用，T::|(x, y) 是对所选运算符 `|` 的调用。换句话说，首先对 `x` 求值并在结果上调用运算符 `true` 以确定 `x` 是否绝对为 true。然后，如果 `x` 绝对为 true，则操作的结果为先前为 x 计算的值。否则，对 `y` 求值，并在先前为 `x` 计算的值和为 `y` 计算的值上调用所选运算符 `|` 以生成操作的结果。

In either of these operations, the expression given by x is evaluated only once, and the expression given by y is either not evaluated or evaluated exactly once.

For an example of a type that implements operator true and operator false, see §11.4.2.

## 7.13 空合并运算符

The ?? 运算符称为空合并运算符。

```
null-coalescing-expression:
    conditional-or-expression
    conditional-or-expression ?? null-coalescing-expression
```

A null coalescing expression of the form a ?? b requires a to be of a nullable type or reference type. If a is non-null, the result of a ?? b is a; otherwise, the result is b. The operation evaluates b only if a is null.

The null coalescing operator is right-associative, meaning that operations are grouped from right to left. For example, an expression of the form a ?? b ?? c is evaluated as a ?? (b ?? c). In general terms, an expression of the form E1 ?? E2 ?? E3 ?? ... ?? En returns the first of the operands that is non-null, or returns null if all operands are null.

The type of the expression a ?? b depends on which implicit conversions are available on the operands. In order of preference, the type of a ?? b is A0, A, or B, where A is the type of a (provided that a has a type), B is the type of b (provided that b has a type), and A0 is the underlying type of A if A is a nullable type, or A otherwise. Specifically, a ?? b is processed as follows：

- 如果 A 存在且不是可空类型或引用类型，则会发生编译时错误。
- 如果 b 是 dynamic 表达式，则结果类型为 dynamic。在运行时，首先对 a 求值。如果 a 不为 null，则将 a 转换为 dynamic 类型，这成为结果。否则，对 b 求值，结果成为结果。
- 否则，如果 A 存在且是可空类型，并且存在从 b 到 A0 的隐式转换，则结果类型为 A0。在运行时，首先对 a 求值。如果 a 不为 null，则将 a 展开为类型 A0，它成为结果。否则，对 b 求值并将其转换为类型 A0，它成为结果。
- 否则，如果 A 存在并且存在从 b 到 A 的隐式转换，则结果类型为 A。在运行时，首先对 a 求值。如果 a 不为 null，则 a 成为结果。否则，对 b 求值并将其转换为类型 A，它成为结果。
- 否则，如果 b 具有类型 B 并且存在从 a 到 B 的隐式转换，则结果类型为 B。在运行时，首先对 a 求值。如果 a 不为 null，则将 a 展开为类型 A0（如果 A 存在且是可空的）并转换为类型 B，它成为结果。否则，对 b 求值并成为结果。

Otherwise, a and b are incompatible, and a compile-time error occurs。

> ERIC LIPPERT 这些转换规则大大复杂化了将空合并运算符转换为表达式树的过程。在某些情况下，编译器必须发出额外的表达式树 lambda 专门用于处理转换逻辑。

> CHRIS SELLS ?? 运算符可用于为引用类型或可空值类型设置默认值。例如：
> Foo f1 = ...;
> Foo f2 = f1 ?? new Foo(...);
> int? i1 = ...;
> int i2 = i1 ?? 452;

## 7.14 条件运算符

The ?: 运算符称为条件运算符，有时也称为三元运算符。

```
conditional-expression:
null-coalescing-expression
null-coalescing-expression ? expression : expression
```

A conditional expression of the form b ? x : y first evaluates the condition b. Then, if b is true, x is evaluated and becomes the result of the operation. Otherwise, y is evaluated and becomes the result of the operation. A conditional expression never evaluates both x and y.

The conditional operator is right-associative, meaning that operations are grouped from right to left. For example, an expression of the form a ? b : c ? d : e is evaluated as a ? b : (c ? d : e).





> **JON SKEET** 我偶尔会发现自己使用多个条件运算符。乍一看可能觉得奇怪，但如果布局得当，可读性非常高。从某种意义上说，这是 C# 最接近 F# 等语言的模式匹配的方式。
> 
> ```
> return firstCondition ? firstValue :
>        secondCondition ? secondValue :
>        thirdCondition ? thirdValue :
>        fallbackValue;
> ```

?: 运算符的第一个操作数必须是可以隐式转换为 bool 的表达式，或者是实现 operator true 的类型的表达式。如果不满足这两个要求中的任何一个，将发生编译时错误。

> **PETER SESTOFT** 特别是，由于从可空类型 bool? 到 bool 不存在隐式转换，条件运算符的第一个操作数不能具有 bool? 类型。

?: 运算符的第二个和第三个操作数 x 和 y 控制条件表达式的类型。

- 如果 x 具有类型 X 且 y 具有类型 Y，则
  - 如果存在从 X 到 Y 的隐式转换（§6.1），但不存在从 Y 到 X 的隐式转换，则 Y 是条件表达式的类型。
  - 如果存在从 Y 到 X 的隐式转换（§6.1），但不存在从 X 到 Y 的隐式转换，则 X 是条件表达式的类型。
  - 否则，无法确定表达式类型，并发生编译时错误。
- 如果 x 和 y 中只有一个具有类型，并且 x 和 y 都可以隐式转换为该类型，则该类型是条件表达式的类型。
- 否则，无法确定表达式类型，并发生编译时错误。

> **ERIC LIPPERT** Microsoft C# 编译器实际上实现了一个略有不同的算法：它检查从表达式到类型的转换，而不是从类型到类型的转换。在大多数情况下，这种差异无关紧要，而现在更改它会破坏现有代码。

> **PETER SESTOFT** 尽管有埃里克的注释所指出的观点，但 Microsoft C# 4.0 编译器与早期版本之间存在微小的不兼容性：编译器无法推断下面右侧条件表达式的类型，并抱怨说“'<null>' 和 '<null>' 之间不存在隐式转换”；
> 
> ```
> int? x = args.Length > 0 ? null : null;
> ```
> 
> C# 2.0 编译器会接受此表达式。C# 4.0 编译器的消息暗示编译器内部可能存在“null 类型”，或者至少存在于编写错误消息的人的脑海中。考虑到这段极其牵强的代码，这种不兼容性不足以让人失眠。

> **VLADIMIR RESHETNIKOV** “null 类型”的概念在早期版本的 C# 规范中存在，但在 C# 3.0 中被消除，这导致在边界情况下出现略有不同的行为。目前，null 文本是一个没有类型的表达式。

形式为 `b ? x : y` 的条件表达式的运行时处理包括以下步骤：

- 首先，对 b 求值，并确定 b 的 bool 值：
  - 如果存在从 b 的类型到 bool 的隐式转换，则执行此隐式转换以生成 bool 值。
  - 否则，调用由 b 的类型定义的 operator true 以生成 bool 值。
- 如果上述步骤生成的 bool 值为 true，则对 x 求值并将其转换为条件表达式的类型，这将成为条件表达式的结果。
- 否则，对 y 求值并将其转换为条件表达式的类型，这将成为条件表达式的结果。

> **BILL WAGNER** 就我而言，空合并运算符和条件运算符都像强烈的香料：适量使用时，它们是很好的增强剂。Chris 指出了空合并运算符创建的代码比等效的 if-then-else 语句更清晰的用法。就像强烈的香料一样，过度使用会令人痛苦，并破坏本可能非常愉快的东西。

## 7.15 匿名函数表达式

*匿名函数* 是表示“内联”方法定义的表达式。匿名函数本身没有值或类型，但可以转换为兼容的委托或表达式树类型。匿名函数转换的求值取决于转换的目标类型。如果它是委托类型，则转换求值为引用匿名函数定义的方法的委托值。如果它是表达式树类型，则转换求值为表示方法结构作为对象结构的表达式树。

出于历史原因，匿名函数有两种语法形式——即 *lambda 表达式* 和 *匿名方法表达式*。就几乎所有目的而言，*lambda 表达式* 比 *匿名方法表达式* 更简洁、更具表现力，后者保留在语言中以确保向后兼容性。

```
lambda-expression:
    anonymous-function-signature => anonymous-function-body

anonymous-method-expression:
    delegate explicit-anonymous-function-signature_opt block

anonymous-function-signature:
    explicit-anonymous-function-signature
    implicit-anonymous-function-signature

explicit-anonymous-function-signature:
    ( explicit-anonymous-function-parameter-list_opt )

explicit-anonymous-function-parameter-list:
    explicit-anonymous-function-parameter
    explicit-anonymous-function-parameter-list , explicit-anonymous-function-parameter

explicit-anonymous-function-parameter:
    anonymous-function-parameter-modifier_opt type identifier

anonymous-function-parameter-modifier:
    ref
    out

implicit-anonymous-function-signature:
    ( implicit-anonymous-function-parameter-list_opt )
    implicit-anonymous-function-parameter
```

```
implicit-anonymous-function-parameter-list:
    implicit-anonymous-function-parameter
    implicit-anonymous-function-parameter-list , implicit-anonymous-function-
    parameter

implicit-anonymous-function-parameter:
    identifier

anonymous-function-body:
    expression
    block
```

`=>` 运算符与赋值（`=`）具有相同的优先级，并且是右结合的。

以 *lambda 表达式* 形式的匿名函数的参数可以是显式类型或隐式类型。在显式类型化的参数列表中，每个参数的类型都会明确说明。在隐式类型化的参数列表中，参数的类型是从匿名函数出现的上下文中推断的——具体来说，当匿名函数转换为兼容的委托类型或表达式树类型时，该类型提供参数类型（§6.5）。

> > **BILL WAGNER** 一般来说，如果依赖隐式类型，您的匿名函数将更具弹性。

在带有单个隐式类型参数的匿名函数中，可以从参数列表中省略括号。换句话说，形式为

```
( param ) => expr
```

的匿名函数可以缩写为

```
param => expr
```

以 *匿名方法表达式* 形式的匿名函数的参数列表是可选的。如果给出，则参数必须是显式类型。如果不给出，则匿名函数可以转换为具有任何不包含 out 参数的参数列表的委托。

以下是一些匿名函数示例：

```
x => x + 1 // Implicitly typed, expression body
x => { return x + 1; } // Implicitly typed, statement body
(int x) => x + 1 // Explicitly typed, expression body
(int x) => { return x + 1; } // Explicitly typed, statement body
(x, y) => x * y // Multiple parameters
() => Console.WriteLine() // No parameters
delegate (int x) { return x + 1; } // Anonymous method expression
delegate { return 1 + 1; } // Parameter list omitted
```

lambda 表达式和匿名方法表达式的行为相同，除了以下几点：

- 匿名方法表达式允许完全省略参数列表，从而可以转换为任何值参数列表的委托类型。
- lambda 表达式允许省略和推断参数类型，而匿名方法表达式要求明确说明参数类型。
- lambda 表达式的主体可以是表达式或语句块，而匿名方法表达式的主体必须是语句块。
- 由于只有 lambda 表达式可以具有表达式主体，因此没有匿名方法表达式可以成功转换为表达式树（§4.6）。

> > BILL WAGNER 这一点对于构建依赖表达式树的查询非常重要，例如 Linq2SQL 和 Entity Framework 中的查询。

## 7.15.1 匿名函数签名

匿名函数的可选 anonymous-function-signature 定义了匿名函数的形式参数的名称和可选类型。匿名函数参数的作用域是 anonymous-function-body（§3.7）。连同参数列表（如果给出），anonymous-method-body 构成一个声明空间（§3.3）。因此，如果匿名函数的参数名称与其作用域包含匿名方法表达式或 lambda 表达式的局部变量、局部常量或参数的名称匹配，则是编译时错误。

如果匿名函数具有 explicit-anonymous-function-signature，则兼容的委托类型和表达式树类型集限制为具有相同参数类型和修饰符且顺序相同的那些类型。与方法组转换（§6.6）不同，不支持匿名函数参数类型的逆变。如果匿名函数没有 anonymous-function-signature，则兼容的委托类型和表达式树类型集限制为没有 out 参数的那些类型。

请注意，anonymous-function-signature 不能包含特性或参数数组。尽管如此，anonymous-function-signature 可能与其参数列表包含参数数组的委托类型兼容。

还请注意，即使兼容，转换为表达式树类型仍可能在编译时失败（§4.6）。





> ERIC LIPPERT 这是一个微妙的点。如果你有两个重载——比如说，void M(Expression<Func<Giraffe>> f) 和 void M(Func<Animal> f)——以及一个调用 M(() => myGiraffes[++i])，那么表达式树重载会被选为更好的重载。在这种情况下，会发生编译时错误，因为递增运算符在表达式树内是非法的。

## 7.15.2 匿名函数主体

匿名函数的主体（表达式或块）受以下规则约束：

- 如果匿名函数包含签名，则签名中指定的参数在主体中可用。如果匿名函数没有签名，则它可以转换为带有参数的委托类型或表达式类型（§6.5），但不能在主体中访问这些参数。

- 除了最近封闭匿名函数的签名（如果有）中指定的 ref 或 out 参数外，主体访问 ref 或 out 参数是编译时错误。

- 当 this 的类型是结构体类型时，主体访问 this 是编译时错误。无论访问是显式的（如 this.x）还是隐式的（如 x，其中 x 是结构体的实例成员），此规则均成立。该规则仅禁止此类访问，不影响成员查找是否返回结构体的成员。

- 主体可以访问匿名函数的外部变量（§7.15.5）。访问外部变量将引用在对 lambda 表达式或匿名方法表达式求值时处于活动状态的变量实例（§7.15.6）。

- 如果主体包含 goto 语句、break 语句或 continue 语句，且其目标在主体之外或在包含的匿名函数的主体内，则是编译时错误。

- 主体中的 return 语句从最近封闭匿名函数的调用返回控制，而不是从封闭函数成员返回。return 语句中指定的表达式必须可以隐式转换为最近封闭 lambda 表达式或匿名方法表达式转换为的委托类型或表达式树类型的返回类型（§6.5）。

是否存在通过对 lambda 表达式或匿名方法表达式求值和调用之外的方式来执行匿名函数块的方法，未明确指定。特别是，编译器可以选择通过合成一个或多个命名方法或类型来实现匿名函数。任何此类合成元素的名称必须采用保留给编译器使用的形式。

## 7.15.3 重载决议

参数列表中的匿名函数参与类型推断和重载决议。确切规则请参阅 §7.4.2.3。

以下示例说明匿名函数对重载决议的影响。

```csharp
class ItemList<T>: List<T>
{
    public int Sum(Func<T,int> selector) {
        int sum = 0;
        foreach (T item in this) sum += selector(item);
        return sum;
    }

    public double Sum(Func<T,double> selector) {
        double sum = 0;
        foreach (T item in this) sum += selector(item);
        return sum;
    }
}
```

ItemList<T> 类有两个 Sum 方法。每个方法都接受一个 selector 参数，用于从列表项中提取要求和的值。提取的值可以是 int 或 double，生成的和同样可以是 int 或 double。

例如，Sum 方法可用于计算订单中明细行列表的和。

```csharp
class Detail
{
    public int UnitCount;
    public double UnitPrice;

    ...
}

void ComputeSums() {
    ItemList<Detail> orderDetails = GetOrderDetails(...);
    int totalUnits = orderDetails.Sum(d => d.UnitCount);
    double orderTotal = orderDetails.Sum(d => d.UnitPrice * d.UnitCount);
    ...
}
```

在第一次调用 orderDetails.Sum 时，两个 Sum 方法都适用，因为匿名函数 d => d.UnitCount 与 Func<Detail,int> 和 Func<Detail,double> 都兼容。但是，重载决议选择第一个 Sum 方法，因为转换为 Func<Detail,int> 优于转换为 Func<Detail,double>。

在第二次调用 orderDetails.Sum 时，只有第二个 Sum 方法适用，因为匿名函数 d => d.UnitPrice * d.UnitCount 生成 double 类型的值。因此，重载决议为该调用选择第二个 Sum 方法。

## 7.15.4 匿名函数与动态绑定

匿名函数不能作为动态绑定操作的接收者、参数或操作数。

## 7.15.5 外部变量

任何局部变量、值参数或参数数组，只要其作用域包含 lambda 表达式或匿名方法表达式，就称为匿名函数表达式的外部变量。在类的实例函数成员中，this 值被视为值参数，并且是函数成员中包含的任何匿名函数的外部变量。

> BILL WAGNER 这是 C# 中实现闭包的正式定义。这是一个很棒的补充。

### 7.15.5.1 捕获的外部变量

当外部变量被匿名函数引用时，该外部变量被认为已被匿名函数捕获。通常，局部变量的生命周期仅限于其关联的块或语句的执行（§5.1.7）。但是，捕获的外部变量的生命周期会延长，至少直到从匿名函数创建的委托或表达式树有资格进行垃圾回收为止。

> BILL WAGNER 在下一个示例中，请注意 x 的生命周期比你预期的要长，因为它被匿名方法结果捕获。如果 x 是昂贵的资源，应通过限制匿名方法的生命周期来避免该行为。

在示例

```csharp
using System;
delegate int D();
class Test
{
    static D F() {
        int x = 0;
        D result = () => ++x;
        return result;
    }

    static void Main() {
        D d = F();
        Console.WriteLine(d());
        Console.WriteLine(d());
        Console.WriteLine(d());
    }
}
```

中，局部变量 x 被匿名函数捕获，x 的生命周期至少延长到从 F 返回的委托有资格进行垃圾回收为止（这要等到程序结束时才会发生）。由于对匿名函数的每次调用都在同一个 x 实例上操作，该示例的输出是

```
1
2
3
```

当局部变量或值参数被匿名函数捕获时，该局部变量或参数不再被视为固定变量（§18.3），而是被视为可移动变量。因此，任何获取捕获的外部变量地址的不安全代码都必须先使用 fixed 语句来固定该变量。

请注意，与未捕获的变量不同，捕获的局部变量可以同时暴露给多个执行线程。

### 7.15.5.2 局部变量的实例化

当执行进入变量的作用域时，局部变量被视为已实例化。例如，在调用以下方法时，局部变量 x 被实例化并初始化三次——每次循环迭代一次：

```csharp
static void F() {
    for (int i = 0; i < 3; i++) {
        int x = 1 * 2 + 1;
        ...
    }
}
```

但是，将 x 的声明移到循环外部会导致 x 只实例化一次：

```csharp
static void F() {
    int x;
    for (int i = 0; i < 3; i++) {
        x = 1 * 2 + 1;
        ...
    }
}
```

当未被捕获时，无法观察局部变量被实例化的确切次数。由于实例化的生命周期不重叠，每个实例化可以简单地使用相同的存储位置。但是，当匿名函数捕获局部变量时，实例化的效果就会显现出来。

示例

```csharp
using System;

delegate void D();

class Test
{
    static D[] F() {
        D[] result = new D[3];
        for (int i = 0; i < 3; i++) {
            int x = 1 * 2 + i;
            result[i] = () => { Console.WriteLine(x); };
        }
        return result;
    }

    static void Main() {
        foreach (D d in F()) d();
    }
}
```

生成以下输出：

```
1
3
5
```

但是，当将 x 的声明移到循环外部时

```csharp
static D[] F() {
    D[] result = new D[3];
    int x;
    for (int i = 0; i < 3; i++) {
        x = 1 * 2 + i;
        result[i] = () => { Console.WriteLine(x); };
    }
    return result;
}
```

输出是

```
5
5
5
```

如果 for 循环声明了迭代变量，则该变量本身被视为在循环外部声明。因此，如果将示例更改为捕获迭代变量本身，



```csharp
static D[] F() {
    D[] result = new D[3];
    for (int i = 0; i < 3; i++) {
        result[i] = () => { Console.WriteLine(i); };
    }
    return result;
}
```

只捕获迭代变量的一个实例，这会产生以下输出：

```
3
3
3
3
```

> **埃里克·利佩特** 这种行为——匿名函数捕获循环变量，而不是该变量的当前值——是我们收到的最常见的错误 “我认为我在编译器中发现了一个错误” 报告的原因。对于此规范的未来版本，我们正在考虑将 foreach 循环变量的正式定义移到循环内部，以便循环内的匿名函数每次循环都捕获一个新变量。从技术上讲，这将是一个重大变更，但它会使语言与大多数人认为其行为应该是什么保持一致。很难想象有什么情况是你 *想要* 将循环变量作为变量而不是值来捕获的。

匿名函数委托可以共享某些捕获的变量，同时拥有其他变量的独立实例。例如，如果将 F 更改为

```csharp
D[] result = new D[3];
int x = 0;
for (int i = 0; i < 3; i++) {
    int y = 0;
    result[i] = () => { Console.WriteLine("{0} {1}", ++x, ++y); };
}
return result;
```

三个委托捕获 x 的同一实例，但捕获 y 的独立实例，输出为

```
1 1
2 1
3 1
```

独立的匿名函数可以捕获外部变量的同一实例。在示例中

```csharp
using System;

delegate void Setter(int value);
delegate int Getter();

class Test
{
    static void Main() {
        int x = 0;
        Setter s = (int value) => { x = value; };
        Getter g = () => { return x; };
        s(5);
        Console.WriteLine(g());
        s(10);
        Console.WriteLine(g());
    }
}
```

两个匿名函数捕获局部变量 x 的同一实例，并可以通过该变量 “通信”。示例的输出为

5
10

## 7.15.6 匿名函数表达式的求值

匿名函数 F 必须始终转换为委托类型 D 或表达式树类型 E，可以直接转换，也可以通过执行委托创建表达式 new D(F) 来转换。此转换确定匿名函数的结果，如 §6.5 中所述。

## 7.16 查询表达式

查询表达式提供了一种语言集成的查询语法，类似于 SQL 和 XQuery 等关系型和层次型查询语言。

```
query-expression:
    from-clause query-body

from-clause:
    from type_opt identifier in expression

query-body:
    query-body-clauses_opt select-or-group-clause query-continuation_opt

query-body-clauses:
    query-body-clause
    query-body-clauses query-body-clause
```

```
query-body-clause:
from-clause
let-clause
where-clause
join-clause
join-into-clause
orderby-clause

let-clause:
let identifier = expression

where-clause:
where boolean-expression

join-clause:
join type_opt identifier in expression on expression equals expression

join-into-clause:
join type_opt identifier in expression on expression equals expression into identifier

orderby-clause:
orderby orderings

orderings:
ordering
orderings , ordering

ordering:
expression ordering-direction_opt

ordering-direction:
ascending
descending

select-or-group-clause:
select-clause
group-clause

select-clause:
select expression
```

```
group-clause:
  group expression by expression

query-continuation:
  into identifier query-body
```

查询表达式以 `from` 子句开始，并以 `select` 或 `group` 子句结束。初始 `from` 子句后面可以跟零个或多个 `from`、`let`、`where`、`join` 或 `orderby` 子句。每个 `from` 子句都是一个生成器，引入一个 *范围变量*，该变量遍历 *序列* 的元素。每个 `let` 子句引入一个范围变量，表示一个由 *通过* 先前范围变量计算得出的值。每个 `where` 子句是一个过滤器，用于从结果中排除项。每个 `join` 子句将源序列的指定键与另一序列的键进行比较，生成匹配对。每个 `orderby` 子句根据指定条件重新排序项。最终的 `select` 或 `group` 子句以范围变量为依据指定结果的形状。最后，可以使用 `into` 子句来 “拼接” 查询，方法是将一个查询的结果视为后续查询中的生成器。

> **埃里克·利佩特** C# 中的查询语法为什么是 “`from...where...select`”，而不是 SQL 开发者更熟悉的 “`select...from...where`” 顺序？尽管 SQL 顺序对 SQL 开发者来说很熟悉，对英语使用者来说也很自然，但它会给语言和 IDE 设计师带来许多在 C# 顺序中不存在的问题。
>
> 首先，由于作用域规则，SQL 顺序下很难使用 IntelliSense。想象一下，你正在为 “select first” 语法设计一个 IDE。用户刚刚输入了 “select”。接下来呢？你不知道用户要从哪个数据源进行投影，因此无法生成有用选项的合理列表。同样，你也无法为 “where” 提供任何帮助。在 C# 系统中，“from” 在 “select” 之前；因此，当用户输入 “where” 或 “select” 时，IDE 已经知道数据源的类型信息。
>
> 其次，C# 顺序是代码实际执行操作的顺序：首先标识一个集合，然后在集合上运行过滤器，最后将过滤器的结果进行投影。这种顺序有助于了解数据如何在系统中流动。

> **克里斯·塞尔斯** 既然我已经看过 SQL 中的 “`select-from`” 顺序和 LINQ 中的 “`from-select`” 顺序，LINQ 让我更有意义了，而且我很沮丧 SQL 不允许 “from-select” 风格。

### 7.16.1 查询表达式中的歧义

查询表达式包含许多 “上下文关键字”——即在特定上下文中具有特殊含义的标识符。具体来说，这些标识符是 from、where、join、on、equals、into、let、orderby、ascending、descending、select、group 和 by。为了避免查询表达式中因将这些标识符混用为关键字或简单名称而引起的歧义，这些标识符在查询表达式内的任何位置出现时都被视为关键字。

为此，查询表达式是指任何以 “from identifier” 开头，后跟除 “.”、“=”、“=>” 或 “.” 之外的任何标记的表达式。

要在查询表达式中将这些词用作标识符，可以在其前加上 “@” (§2.4.2)。

### 7.16.2 查询表达式转换

C# 语言不指定查询表达式的执行语义。相反，查询表达式被翻译为遵循查询表达式模式 (§7.16.3) 的方法调用。具体来说，查询表达式被翻译为名为 Where、Select、SelectMany、Join、GroupJoin、OrderBy、OrderByDescending、ThenBy、ThenByDescending、GroupBy 和 Cast 的方法的调用。这些方法预期具有特定的签名和结果类型，如 §7.16.3 中所述。这些方法可以是被查询对象的实例方法，也可以是外部于该对象的扩展方法，并且它们实现查询的实际执行。

从查询表达式到方法调用的转换是一种语法映射，在执行任何类型绑定或重载解析之前发生。该转换保证在语法上是正确的，但不保证生成语义正确的 C# 代码。在查询表达式翻译之后，生成的方法调用将作为常规方法调用进行处理，这反过来可能会发现错误——例如，如果方法不存在，如果参数类型错误，或者如果方法是泛型且类型推理失败。

> **比尔·瓦格纳** 本整个部分是理解查询表达式如何转换为方法调用（可能是扩展方法调用）的好方法。

> **乔恩·斯基特** 查询表达式可以通过对规范进行如此小的添加而引入 C#，这让我感到惊叹。与泛型等影响语言几乎每个领域的功能不同，查询表达式非常自包含——尤其是考虑到它们提供的表达能力。





查询表达式通过反复应用以下翻译，直到无法再进行简化为止。翻译按应用顺序列出：每个部分都假设前面各部分的翻译已被彻底执行；一旦执行完毕，在处理同一查询表达式时，该部分不会再被重新访问。

查询表达式中不允许对范围变量进行赋值。但是，C# 实现可以不总是强制执行此限制，因为使用这里所展示的语法翻译方案，有时可能无法做到这一点。

某些翻译会用表示为 * 的透明标识符注入范围变量。透明标识符的特殊属性将在 §7.16.2.7 中进一步讨论。

## CHRIS SELLS

尽管我喜欢 C# 3.0 的查询语法，但有时很难将所有翻译都记在脑子里。如果你偶尔觉得需要使用方法调用语法来编写查询，请不要有负罪感。另外，你自己实现的任何查询方法都不会有语言结构，因此有时你除了使用方法调用语法外别无选择。

此外，如果你的同行像下面这样编写查询，那也是完全可以的：

```
var duluthians = from c in Customers
where c.City == "Duluth"
select c;
```

而你像下面这样编写查询：

```
var duluthians = Customers.where(c => c.City == "Duluth");
```

第二种语法不需要进行心理翻译，并且适用于所有扩展方法，而不仅仅是那些已被翻译为关键字的方法。例如：

```
var tenDuluthites = Customers.Where(c => c.City == "Duluth").Take(10);
```

与之相对的是：

```
var tenDuluthites = (from c in Customers where c.City ==
"Duluth" select c).Take(10);
```

我是个简单的人，所以我更喜欢那种始终有效的语法风格，而不是那些酷孩子们近来所做的。

# 7. 表达式

> 虽然对 IEnumerable<T> 的其他查询方法不太可能由查询表达式支持，但其定义中一个优美的方面是所涉及的中立性：规范中没有任何内容规定类型应该是什么。这使得其他框架（如 Reactive Extensions 和 Parallel Extensions）能够针对新类型编写查询方法，同时仍然利用查询表达式语法。

### 7.16.2.1 带 *续延* 的 *选择* 和 *分组* 子句

带有续延的查询表达式

```
from ... into x ...
```

翻译为

```
from x in ( from ... ) ...
```

以下各节的翻译假设查询没有 into 续延。

示例

```
from c in customers

group c by c.Country into g

select new { Country = g.Key, CustCount = g.Count() }
```

翻译为

```
from g in

from c in customers

group c by c.Country

select new { Country = g.Key, CustCount = g.Count() }
```

其最终翻译为

```
customers

.GroupBy(c => c.Country)

.Select(g => new { Country = g.Key, CustCount = g.Count() })
```

> 查询续延的目的是允许在选择或分组子句之后添加进一步的子句（否则这些子句将终止查询）。在查询续延之后，先前的范围变量，以及通过连接或让子句引入的任何变量，都超出作用域。相比之下，让子句类似于非破坏性的选择：它保留先前的范围变量和其他查询变量在作用域内。查询续延引入的标识符可以与先前的范围变量相同。

### 7.16.2.2 显式范围变量类型

显式指定范围变量类型的 from 子句

```
from T x in e
```

翻译为

```
from x in (e).Cast<T>()
```

显式指定范围变量类型的 join 子句

```
join T x in e on k₁ equals k₂
```

翻译为

```
join x in (e).Cast<T>() on k₁ equals k₂
```

以下各节的翻译假设查询没有显式范围变量类型。

示例

```
from Customer c in customers
where c.City == "London"
select c
```

翻译为

```
from c in customers.Cast<Customer>()
where c.City == "London"
select c
```

其最终翻译为

```
customers.Cast<Customer>().Where(c => c.City == "London")
```

显式范围变量类型对于查询实现非泛型 IEnumerable 接口但不实现泛型 IEnumerable<T> 接口的集合很有用。在上面的示例中，如果 customers 的类型是 ArrayList，则会出现这种情况。

### 7.16.2.3 退化查询表达式

形式为

```
from x in e select x
```

翻译为

```
(e).Select(x => x)
```

示例

```
from c in customers
select c
```

翻译为

```
customers.Select(c => c)
```

退化查询表达式是指平凡地选择源元素的表达式。翻译的后续阶段会通过将其他翻译步骤引入的退化查询替换为其源来移除它们。但是，确保查询表达式的结果绝不是源对象本身非常重要，因为这会向查询的客户端泄露源的类型和标识。因此，此步骤通过在源上显式调用 Select 来保护直接在源代码中编写的退化查询。然后，由 Select 和其他查询运算符的实现者来确保这些方法绝不返回源对象本身。

### 7.16.2.4 from、let、where、join 和 orderby 子句

> JOSEPH ALBAHARI 本节中看起来繁琐的翻译正是使查询语法真正有用的原因：它们消除了手动编写繁琐查询的必要性。如果没有这个问题，考虑到 lambda 表达式和扩展方法的功能，将查询表达式语法引入 C# 3.0 可能几乎没有什么道理。
>
> 更复杂翻译中的共同主题是将数据投影到临时匿名类型的过程，以便在 let、from 或 join 子句之后保留先前的范围变量在作用域内。

### 带有第二个 from 子句并随后跟选择子句的查询表达式

```
from x1 in e1,
from x2 in e2
select v
```

翻译为

```
(e1).SelectMany(x1 => e2, (x1, x2) => v)
```

### 带有第二个 from 子句并随后跟选择子句以外内容的查询表达式

```
from x1 in e1,
from x2 in e2,
...
```

翻译为

```
from * in (e1).SelectMany(x1 => e2, (x1, x2) => new { x1, x2 })
```

### 带有 let 子句的查询表达式

```
from x in e
let y = f
...
```

翻译为

```
from * in (e).Select(x => new { x, y = f })
...
```

### 带有 where 子句的查询表达式

```
from x in e
where f
...
```

翻译为

```
from x in (e).Where(x => f)
...
```

### 带有不含 into 的 join 子句并随后跟选择子句的查询表达式

```
from x1 in e1,
join x2 in e2 on k1 equals k2,
select v
```

翻译为

```
(e1).Join(e2, x1 => k1, x2 => k2, (x1, x2) => v)
```

### 带有不含 into 的 join 子句并随后跟选择子句以外内容的查询表达式

```
from x1 in e1,
join x2 in e2 on k1 equals k2,
...
```

翻译为

```
from * in (e1).Join(e2, x1 => k1, x2 => k2, (x1, x2) => new { x1, x2 })
...
```

### 带有含 into 的 join 子句并随后跟选择子句的查询表达式

```
from x1 in e1
join x2 in e2 on k1 equals k2 into g
select v
```

翻译为

```
(e1).GroupJoin(e2, x1 => k1, x2 => k2, (x1, g) => v)
```

### 带有含 into 的 join 子句并随后跟选择子句以外内容的查询表达式

```
from x1 in e1
join x2 in e2 on k1 equals k2 into g
...
```

翻译为

```
from * in (e1).GroupJoin(e2, x1 => k1, x2 => k2, (x1, g) => new { x1, g })
```

### 带有 orderby 子句的查询表达式

```
from x in e
orderby k1, k2, ..., kn
...
```

翻译为

```
from x in (e).
OrderBy(x => k1).
ThenBy(x => k2).
...
ThenBy(x => kn)
...
```

如果排序子句指定了降序方向指示符，则改为生成 OrderByDescending 或 ThenByDescending 的调用。

以下翻译假设每个查询表达式中没有 let、where、join 或 orderby 子句，并且不超过一个初始 from 子句。

示例

```
from c in customers
from o in c.Orders
select new { c.Name, o.OrderID, o.Total }
```

翻译为

```
customers.SelectMany(c => c.Orders, (c, o) => new { c.Name, o.OrderID, o.Total })
```



### 示例

```
from c in customers
from o in c.Orders
orderby o.Total descending
select new { c.Name, o.OrderID, o.Total }
```

被翻译为

```
from * in customers.
SelectMany(c => c.Orders, (c, o) => new { c, o })
orderby o.Total descending
select new { c.Name, o.OrderID, o.Total }
```

其最终翻译为

```
customers.
SelectMany(c => c.Orders, (c, o) => new { c, o }).
OrderByDescending(x => x.o.Total).
Select(x => new { x.c.Name, x.o.OrderID, x.o.Total })
```

其中 x 是编译器生成的标识符，否则不可见且不可访问。

### 示例

```
from o in orders
let t = o.Details.Sum(d => d.UnitPrice * d.Quantity)
where t > 1000
select new { o.OrderID, Total = t }
```

被翻译为

```
from * in orders.
Select(o => new { o, t = o.Details.Sum(d => d.UnitPrice * d.Quantity) })
where t > 1000
select new { o.OrderID, Total = t }
```

其最终翻译为

```
orders.
Select(o => new { o, t = o.Details.Sum(d => d.UnitPrice * d.Quantity) }).
Where(x => x.t > 1000).
Select(x => new { x.o.OrderID, Total = x.t })
```

其中 x 是编译器生成的标识符，否则不可见且不可访问。

### 示例

```
from c in customers
join o in orders on c.CustomerID equals o.CustomerID
select new { c.Name, o.OrderDate, o.Total }
```

被翻译为

```
customers.Join(orders, c => c.CustomerID, o => o.CustomerID,
(c, o) => new { c.Name, o.OrderDate, o.Total })
```

### 示例

```
from c in customers
join o in orders on c.CustomerID equals o.CustomerID into co
let n = co.Count()
where n > 10
select new { c.Name, OrderCount = n }
```

被翻译为

```
from * in customers.
GroupJoin(orders, c => c.CustomerID, o => o.CustomerID,
(c, co) => new { c, co })
let n = co.Count()
where n > 10
select new { c.Name, OrderCount = n }
```

其最终翻译为

```
customers.
GroupJoin(orders, c => c.CustomerID, o => o.CustomerID, (c, co) => new { c, co }).
Select(x => new { x, n = x.co.Count() }).
Where(y => y.n > 10).
Select(y => new { y.x.c.Name, OrderCount = y.n })
```

其中 x 和 y 是编译器生成的标识符，否则不可见且不可访问。

### 示例

```
from o in orders
orderby o.Customer.Name, o.Total descending
select o
```

其最终翻译为

```
orders.
OrderBy(o => o.Customer.Name).
ThenByDescending(o => o.Total)
```

## 7.16.2.5 select 子句

形式为下述内容的查询表达式

```
from x in e select v
```

被翻译为

```
( e ). Select( x => v )
```

除非 v 是标识符 x，此时翻译结果为

```
( e )
```

例如，

```
from c in customers.Where(c => c.City == "London")
select c
```

简单地翻译为

```
customers.Where(c => c.City == "London")
```

## 7.16.2.6 GroupBy 子句

形式为下述内容的查询表达式

```
from x in e group v by k
```

被翻译为

```
( e ). GroupBy( x => k, x => v )
```

除非 v 是标识符 x，此时翻译结果为

```
( e ). GroupBy( x => k )
```

示例

```
from c in customers
group c.Name by c.Country
```

被翻译为

```
customers.
GroupBy(c => c.Country, c => c.Name)
```

## 7.16.2.7 透明标识符

某些翻译会使用表示为 * 的 *透明标识符* 来注入范围变量。透明标识符并非真正的语言特性；它们仅作为查询表达式翻译过程中的中间步骤存在。

当查询翻译注入透明标识符时，后续翻译步骤会将透明标识符传播至匿名函数和匿名对象初始化器中。在这些上下文中，透明标识符具有以下行为：

- 当透明标识符作为匿名函数的参数出现时，关联匿名类型的成员会自动处于匿名函数体的作用域内。

- 当带有透明标识符的成员处于作用域内时，该成员的成员也处于作用域内。

- 当透明标识符作为匿名对象初始化器中的成员声明符出现时，它会引入一个带有透明标识符的成员。

在上述翻译步骤中，透明标识符始终与匿名类型一起引入，其意图是将多个范围变量作为单个对象的成员来捕获。C# 的实现可以使用不同于匿名类型的机制来将多个范围变量分组。以下翻译示例假设使用匿名类型，并展示了如何消除透明标识符。

示例

```
from c in customers
from o in c.Orders
orderby o.Total descending
select new { c.Name, o.Total }
```

被翻译为

```
from * in customers.
    SelectMany(c => c.Orders, (c, o) => new { c, o })
orderby o.Total descending
select new { c.Name, o.Total }
```

这进一步被翻译为

```
customers.
SelectMany(c => c.Orders, (c, o) => new { c, o }).
OrderByDescending(* => o.Total).
Select(* => new { c.Name, o.Total })
```

当擦除透明标识符时，这等价于

```
customers.
SelectMany(c => c.Orders, (c, o) => new { c, o }).
OrderByDescending(x => x.o.Total).
Select(x => new { x.c.Name, x.o.Total })
```

其中 x 是编译器生成的标识符，否则不可见且不可访问。

示例

```
from c in customers
join o in orders on c.CustomerID equals o.CustomerID
join d in details on o.OrderID equals d.OrderID
join p in products on d.ProductID equals p.ProductID
select new { c.Name, o.OrderDate, p.ProductName }
```

被翻译为

```
from * in customers.
    Join(orders, c => c.CustomerID, o => o.CustomerID, (c, o) => new { c, o })
    join d in details on o.OrderID equals d.OrderID
    join p in products on d.ProductID equals p.ProductID
    select new { c.Name, o.OrderDate, p.ProductName }
```

这进一步简化为

```
customers.
    Join(orders, c => c.CustomerID, o => o.CustomerID, (c, o) => new { c, o }).
    Join(details, * => o.OrderID, d => d.OrderID, (*, d) => new { *, d }).
    Join(products, * => d.ProductID, p => p.ProductID, (*, p) => new { *, p }).
    Select(* => new { c.Name, o.OrderDate, p.ProductName })
```

其最终翻译为

```
customers.
    Join(orders, c => c.CustomerID, o => o.CustomerID, (c, o) => new { c, o }).
    Join(details, x => x.o.OrderID, d => d.OrderID, (x, d) => new { x, d }).
    Join(products, y => y.d.ProductID, p => p.ProductID, (y, p) => new { y, p }).
    Select(z => new { z.y.x.c.Name, z.y.x.o.OrderDate, z.p.ProductName })
```

其中 x、y 和 z 是编译器生成的标识符，否则不可见且不可访问。

## 7.16.3 查询表达式模式

_查询表达式模式_ 建立了一种方法模式，类型可以实现该模式以支持查询表达式。由于查询表达式通过语法映射翻译为方法调用，因此类型在实现查询表达式模式方面具有相当大的灵活性。例如，模式的方法可以实现为实例方法或扩展方法，因为两者具有相同的调用语法；方法可以请求委托或表达式树，因为匿名函数可转换为两者。

支持查询表达式模式的泛型类型 `C<T>` 的推荐形式如下所示。使用泛型类型来阐明参数类型和结果类型之间的正确关系，但也可以为非泛型类型实现该模式。

```
class C<T> : C
{
    public C<T> Where(Func<T, bool> predicate);
    public C<U> Select<U>(Func<T, U> selector);

    public C<V> SelectMany<U, V>(Func<T, C<U>> selector,
        Func<T, U, V> resultSelector);
    public C<V> Join<U, K, V>(C<U> inner, Func<T, K> outerKeySelector,
        Func<U, K> innerKeySelector, Func<T, U, V> resultSelector);
    public C<V> GroupJoin<U, K, V>(C<U> inner, Func<T, K> outerKeySelector,
        Func<U, K> innerKeySelector, Func<T, C<U>, V> resultSelector);
    public O<T> OrderBy<K>(Func<T, K> keySelector);
    public O<T> OrderByDescending<K>(Func<T, K> keySelector);
    public C<G<K, T>> GroupBy<K>(Func<T, K> keySelector);
    public C<G<K, E>> GroupBy<K, E>(Func<T, K> keySelector,
        Func<T, E> elementSelector);
}
class O<T> : C<T>
{
    public O<T> ThenBy<K>(Func<T, K> keySelector);
    public O<T> ThenByDescending<K>(Func<T, K> keySelector);
}
class G<K, T> : C<T>
{
    public K Key { get; }
}
```

上述方法使用泛型委托类型 `Func<T1, R>` 和 `Func<T1, T2, R>`，但也同样可以使用参数和结果类型具有相同关系的其他委托或表达式树类型。

请注意 `C<T>` 和 `O<T>` 之间的推荐关系，这确保了 `ThenBy` 和 `ThenByDescending` 方法仅在 `OrderBy` 或 `OrderByDescending` 方法的结果上可用。另请注意 `GroupBy` 结果的推荐形式——一个序列的序列，其中每个内部序列都有额外的 `Key` 属性。

> ThenBy 通常比 OrderBy 性能更好，因为它只需对包含多个值的内部序列进行排序。

`System.Linq` 命名空间为任何实现 `System.Collections.Generic.IEnumerable<T>` 接口的类型提供查询运算符模式的实现。

> 还为任何实现 `IQueryable<T>` 的类型提供实现。





> 埃里克·利佩特 Join 的这一签名是方法类型推断算法中“累积边界并修正为最佳边界”部分的主要推动因素之一。如果内部键的类型为 int，而外部键的类型为 int?，那么与其让类型推断因“矛盾”而失败，不如简单选择两种类型中较一般的一种。因为每个 int 都是 int?，类型推断算法会为 K 选择 int?。

## 7.17 赋值运算符

赋值运算符将新值赋给变量、属性、事件或索引器元素。

```
assignment:
  unary-expression assignment-operator expression

assignment-operator:
  =
  +=
  -=
  *=
  /=
  %=
  &=
  |=
  ^=
  <<=
  >>=
right-shift-assignment
```

赋值的左操作数必须是被分类为变量、属性访问、索引器访问或事件访问的表达式。

= 运算符称为**简单赋值运算符**。它将右操作数的值赋给由左操作数指定的变量、属性或索引器元素。简单赋值运算符的左操作数不能是事件访问（§10.8.1 中所述情况除外）。简单赋值运算符在 §7.17.1 中描述。

除了 = 运算符之外的赋值运算符称为**复合赋值运算符**。这些运算符对两个操作数执行指示的操作，然后将结果值赋给由左操作数指定的变量、属性或索引器元素。复合赋值运算符在 §7.17.2 中描述。

当左操作数为事件访问表达式时，+= 和 -= 运算符称为事件赋值运算符。没有其他赋值运算符在左操作数为事件访问时有效。事件赋值运算符在 §7.17.3 中描述。

赋值运算符是右结合的，意味着操作从右到左分组。例如，形式为 a = b = c 的表达式被求值为 a = (b = c)。

### 7.17.1 简单赋值

= 运算符称为简单赋值运算符。

如果简单赋值的左操作数形式为 E.P 或 E[E]，且 E 的编译时类型为 dynamic，则该赋值是动态绑定的（§7.2.2）。在这种情况下，赋值表达式的编译时类型为 dynamic，下面描述的解析将在运行时基于 E 的运行时类型进行。

在简单赋值中，右操作数必须是可以隐式转换为左操作数类型的表达式。该操作将右操作数的值赋给由左操作数指定的变量、属性或索引器元素。

简单赋值表达式的结果是赋给左操作数的值。结果与左操作数具有相同的类型，并且始终被分类为值。

如果左操作数是属性或索引器访问，则该属性或索引器必须具有 set 访问器。如果不是这种情况，则会发生绑定时错误。

形式为 x = y 的简单赋值的运行时处理包括以下步骤：

- 如果 x 被分类为变量：
  - 对 x 求值以生成变量。
  - 对 y 求值，并在需要时通过隐式转换（§6.1）将其转换为 x 的类型。
  - 如果 x 给出的变量是引用类型的数组元素，则会执行运行时检查，以确保为 y 计算的值与 x 所属的数组实例兼容。如果 y 为 null，或者从 y 引用的实例的实际类型到包含 x 的数组实例的实际元素类型存在隐式引用转换（§6.1.6），则检查成功。否则，将引发 System.ArrayTypeMismatchException。
  - 将 y 求值和转换得到的值存储到 x 求值给出的位置。

- 如果 x 被分类为属性或索引器访问：
  - 对与 x 关联的实例表达式（如果 x 不是静态的）和参数列表（如果 x 是索引器访问）求值，并将结果用于后续的 set 访问器调用。
  - 对 y 求值，并在需要时通过隐式转换（§6.1）将其转换为 x 的类型。
  - 使用为 y 计算的值作为其值参数调用 x 的 set 访问器。

数组协变规则（§12.5）允许类型为 A[] 的数组值是类型为 B[] 的数组实例的引用，前提是存在从 B 到 A 的隐式引用转换。由于这些规则，向引用类型的数组元素赋值需要运行时检查，以确保正在赋值的值与数组实例兼容。在示例中

```
string[] sa = new string[10];
object[] oa = sa;

oa[0] = null;           // Okay
oa[1] = "Hello";        // Okay
oa[2] = new ArrayList(); // ArrayTypeMismatchException
```

最后一次赋值会导致引发 System.ArrayTypeMismatchException，因为无法将 ArrayList 的实例存储在 string[] 的元素中。

> 比尔·瓦格纳 这点意味着数组赋值不会复制数组，而是向同一存储区添加新引用。

当结构体类型中声明的属性或索引器是赋值目标时，与属性或索引器访问关联的实例表达式必须被分类为变量。如果实例表达式被分类为值，则会发生绑定时错误。由于 §7.6.4，相同的规则也适用于字段。

给定以下声明：

```csharp
struct Point
{
    int x, y;
    public Point(int x, int y)
    {
        this.x = x;
        this.y = y;
    }
}
```

## 7. 表达式

```csharp
public int X
{
    get { return x; }
    set { x = value; }
}
public int Y
{
    get { return y; }
    set { y = value; }
}

struct Rectangle
{
    Point a, b;
    public Rectangle(Point a, Point b)
    {
        this.a = a;
        this.b = b;
    }
    public Point A
    {
        get { return a; }
        set { a = value; }
    }
    public Point B
    {
        get { return b; }
        set { b = value; }
    }
}
```

在示例中

```csharp
Point p = new Point();
p.X = 100;
p.Y = 100;
Rectangle r = new Rectangle();
r.A = new Point(10, 10);
r.B = p;
```

对 `p.X`、`p.Y`、`r.A` 和 `r.B` 的赋值是允许的，因为 `p` 和 `r` 是变量。但是，在示例中

```csharp
Rectangle r = new Rectangle();
r.A.X = 10;
r.A.Y = 10;
r.B.X = 100;
r.B.Y = 100;
```

这些赋值全部无效，因为 `r.A` 和 `r.B` 不是变量。

> **约瑟夫·阿尔巴哈里** C# 1.0 编译器的早期版本允许诸如 `r.A.X = 10` 之类的赋值——但它们会静默失败，因为 `r.A` 返回的是 `Point` 的*副本*（即值）而非变量。人们认为此行为令人困惑，因此检测到该情况并将其报告为错误。

> **比尔·瓦格纳** 此讨论再次强调了结构体应为不可变的另一个原因。

### 7.17.2 复合赋值

如果复合赋值的左操作数形式为 `E.P` 或 `E[E]`，且 `E` 的编译时类型为 `dynamic`，则该赋值是动态绑定的（§7.2.2）。在这种情况下，赋值表达式的编译时类型为 `dynamic`，下面描述的解析将在运行时基于 `E` 的运行时类型进行。

形式为 `x op = y` 的操作通过应用二元运算符重载解析（§7.3.4）来处理，就好像该操作写作 `x op y`。然后，

- 如果所选运算符的返回类型*可以隐式转换*为 `x` 的类型，则该操作求值为 `x = op y`，但 `x` 仅求值一次。
- 否则，如果所选运算符是预定义运算符，且所选运算符的返回类型*可以显式转换*为 `x` 的类型，并且 `x` 可以隐式转换为 `x` 的类型或该运算符是移位运算符，则该操作求值为 `x = (T)(x op y)`，其中 `T` 是 `x` 的类型，但 `x` 仅求值一次。
- 否则，复合赋值无效，并发生绑定时错误。

> **彼得·塞斯托夫** 第二项中 `y` 可以隐式转换为 `x` 的类型这一条件意味着，与 C、C++ 和 Java 编程语言相比，C# 中的复合运算符更为严格。在这些语言中，即使变量 `x` 具有整数类型，赋值 `x += .9` 也是合法的。当 `x` 为非负数时，该赋值无效；当 `x` 为负数时，它会向 `x` 加 1。在 C# 中，该赋值会被拒绝——依我看来，这是明智的。

> **弗拉基米尔·列舍特尼科夫** 这些规则的一个有趣后果是，如果变量 `x` 具有类型 `int`，则表达式 `x <<= null` 是合法的。当然，它在运行时总会引发异常。





术语“仅求值一次”意味着在 x op= y 的求值过程中，x 的任何组成表达式的结果会被临时保存，然后在对 x 进行赋值时复用。例如，在赋值 A() [B()] += C() 中，其中 A 是返回 int[] 的方法，B 和 C 是返回 int 的方法，这些方法仅被调用一次，顺序为 A、B、C。

当复合赋值的左操作数是属性访问或索引器访问时，该属性或索引器必须同时具有 get 访问器和 set 访问器。如果不是这种情况，将发生绑定时错误。

上述第二条规则允许在某些上下文中将 x op= y 求值为 x = (T)(x op y)。该规则的存在是为了使预定义运算符在左操作数为 sbyte、byte、short、ushort 或 char 类型时，可用作复合运算符。即使两个参数均为上述类型之一，预定义运算符生成的结果类型仍为 int，如 §7.3.6.2 中所述。因此，如果没有强制转换，将无法将结果赋值给左操作数。

预定义运算符规则的直观效果仅在于：如果 x op y 和 x = y 均被允许，则 x op= y 也被允许。在示例中

```
byte b = 0;
char ch = '\0';
int i = 0;

b += 1;       // Okay
b += 1000;    // Error: b = 1000 not permitted
b += i;       // Error: b = 1 not permitted
b += (byte)i; // Okay

ch += 1;      // Error: ch = 1 not permitted
ch += (char)1; // Okay
```

每个错误的直观原因是，相应的简单赋值也会是错误。

这也意味着复合赋值操作支持提升操作。在示例中

```
int? i = 1;
i += 1;       // Ok
```

使用了提升运算符 +(int?, int?)。

### 7.17.3 事件赋值

如果 += 或 -= 运算符的左操作数被分类为事件访问，则表达式按以下方式求值：

- 对事件访问的实例表达式（如果有）进行求值。
- 对 += 或 -= 运算符的右操作数进行求值，并在需要时通过隐式转换（§6.1）将其转换为左操作数的类型。
- 调用事件的事件访问器，参数列表由右操作数（求值后，并在必要时转换）组成。如果运算符为 +=，则调用 add 访问器；如果运算符为 -=，则调用 remove 访问器。

事件赋值表达式不产生值。因此，事件赋值表达式仅在语句表达式（§8.6）的上下文中有效。

### 7.18 表达式

表达式要么是非赋值表达式，要么是赋值。

```
expression:  
non-assignment-expression  
assignment  
non-assignment-expression:  
conditional-expression  
lambda-expression  
query-expression
```

### 7.19 常量表达式

常量表达式是可以在编译时完全求值的表达式。

```
constant-expression:  
expression
```

常量表达式必须是 null 字面量，或具有以下类型之一的值：sbyte、byte、short、ushort、int、uint、long、ulong、char、float、double、decimal、bool、string 或任何枚举类型。常量表达式中仅允许以下构造：

- 强制转换表达式，前提是目标类型是上述类型之一。
- checked 和 unchecked 表达式。
- 默认值表达式。
- 预定义的一元运算符 +、-、! 和 ~。
- 预定义的二元运算符 +、-、*、/、%、<<、>>、&、|、^、==、!=、<、>、<= 和 >=，前提是每个操作数均为上述类型之一。
- ?: 条件运算符。

常量表达式中允许以下转换：

- 标识转换。
- 数值转换。
- 枚举转换。
- 常量表达式转换。
- 隐式和显式引用转换，前提是转换的源是求值为 null 值的常量表达式。

其他转换（包括装箱、拆箱以及非 null 值的隐式引用转换）在常量表达式中不允许。例如：

```csharp
class C
{
    const object i = 5;        // Error: boxing conversion not permitted
    const object str = "hello"; // Error: implicit reference conversion
}
```

在此示例中，i 的初始化是错误的，因为需要装箱转换。str 的初始化是错误的，因为需要从非 null 值进行隐式引用转换。

只要表达式满足上述列出的要求，该表达式就会在编译时求值。即使该表达式是包含非常量构造的较大表达式的子表达式，此规则也适用。

常量表达式的编译时求值使用与非常量表达式的运行时求值相同的规则，只是在运行时求值会抛出异常的位置，编译时求值会导致发生编译时错误。

除非常量表达式显式位于 unchecked 上下文中，否则在表达式的编译时求值过程中，发生在整数类型算术运算和转换中的溢出始终会导致编译时错误（§7.19）。

常量表达式出现在以下列出的上下文中。在这些上下文中，如果表达式无法在编译时完全求值，则会发生编译时错误。

- 常量声明（§10.4）。
- 枚举成员声明（§14.3）。
- switch 语句的 case 标签（§8.7.2）。
- goto case 语句（§8.9.3）。
- 包含初始值设定项的数组创建表达式中的维度长度（§7.6.10.4）。
- 特性（§17）。

隐式常量表达式转换（§6.1.8）允许将类型为 int 的常量表达式转换为 sbyte、byte、short、ushort、uint 或 ulong，前提是常量表达式的值在目标类型的范围内。

### 7.20 布尔表达式

*布尔表达式*是产生 bool 类型结果的表达式，可以直接产生，也可以在以下指定的某些上下文中通过应用 operator true 产生。

```
boolean-expression:
    expression
```

if 语句（§8.7.1）、while 语句（§8.8.1）、do 语句（§8.8.2）或 for 语句（§8.8.3）的控制条件表达式是 *布尔表达式*。?: 运算符（§7.14）的控制条件表达式遵循与 *布尔表达式* 相同的规则，但由于运算符优先级的原因，被分类为 *条件或表达式*。

*布尔表达式* 必须能够隐式转换为 bool，或者是实现 operator true 的类型。如果两个要求均未满足，则会发生绑定时错误。

当布尔表达式无法隐式转换为 bool 但实现了 operator true 时，在对表达式求值后，将调用该类型提供的 operator true 实现以生成 bool 值。

§11.4.2 中的 DBBool 结构体类型提供了实现 operator true 和 operator false 的类型示例。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_414_0.png)

此页故意留空

# 8. 语句

C# 提供多种语句。这些语句中大多数对曾使用 C 和 C++ 进行编程的开发人员来说都很熟悉。

- statement:
  - labeled-statement
  - declaration-statement
  - embedded-statement

- embedded-statement:
  - block
  - empty-statement
  - expression-statement
  - selection-statement
  - iteration-statement
  - jump-statement
  - try-statement
  - checked-statement
  - unchecked-statement
  - lock-statement
  - using-statement
  - yield-statement

embedded-statement 非终结符用于出现在其他语句内的语句。使用 embedded-statement 而非 statement，排除了在这些上下文中使用声明语句和标记语句。示例

```
void f(bool b) {
    if (b)
        int i = 44;
}
```

会导致编译时错误，因为 if 语句要求其 if 分支使用 embedded-statement 而非 statement。如果允许此代码，则变量 i



would be declared, but it could never be used. Note, however, that by placing i's declaration in a block, the example is valid.

## 8.1 终点和可达性

Every statement has an _end point_. In intuitive terms, the end point of a statement is the location that immediately follows the statement. The execution rules for composite statements (statements that contain embedded statements) specify the action that is taken when control reaches the end point of an embedded statement. For example, when control reaches the end point of a statement in a block, control is transferred to the next statement in the block.

If a statement can possibly be reached by execution, the statement is said to be _reachable_. Conversely, if there is no possibility that a statement will be executed, the statement is said to be _unreachable_.

In the example

```
void F() {
    Console.WriteLine("reachable");
    goto Label;
    Console.WriteLine("unreachable");
    Label:
    Console.WriteLine("reachable");
}
```

the second invocation of `Console.WriteLine` is unreachable because there is no possibility that the statement will be executed.

A warning is reported if the compiler determines that a statement is unreachable. It is specifically not an error for a statement to be unreachable.

To determine whether a particular statement or end point is reachable, the compiler performs flow analysis according to the reachability rules defined for each statement. The flow analysis takes into account the values of constant expressions (§7.19) that control the behavior of statements, but the possible values of nonconstant expressions are not considered. In other words, for purposes of control flow analysis, a nonconstant expression of a given type is considered to have any possible value of that type.

In the example

```
void F() {
    const int i = 1;
    if (i == 2) Console.WriteLine("unreachable");
}
```

the boolean expression of the if statement is a constant expression because both operands of the == operator are constants. As the constant expression is evaluated at compile time, producing the value false, the Console.WriteLine invocation is considered unreachable. However, if i is changed to be a local variable

```
void f() {
    int i = 1;
    if (i == 2) Console.WriteLine("reachable");
}
```

the Console.WriteLine invocation is considered reachable, even though, in reality, it will never be executed.

> **埃里克·利佩特** 人类知道始终为 false 的许多其他表达式，流分析器并不认为它们为 false。例如，如果将上述 if 语句的条件替换为 `(i * 0 == 0)`，那么根据规范，后果将是可达的——尽管你和我知道它在实际中不会可达。

The block of a function member is always considered reachable. By successively evaluating the reachability rules of each statement in a block, the reachability of any given statement can be determined.

In the example:

```
void f(int x) {
    Console.WriteLine("start");
    if (x < 0) Console.WriteLine("negative");
}
```

the reachability of the second Console.WriteLine is determined as follows:

- The first Console.WriteLine expression statement is reachable because the block of the F method is reachable.
- The end point of the first Console.WriteLine expression statement is reachable because that statement is reachable.
- The if statement is reachable because the end point of the first Console.WriteLine expression statement is reachable.
- The second Console.WriteLine expression statement is reachable because the boolean expression of the if statement does not have the constant value false.

There are two situations in which it is a compile-time error for the end point of a statement to be reachable:

- Because the switch statement does not permit a switch section to “fall through” to the next switch section, it is a compile-time error for the end point of the statement list of a switch section to be reachable. If this error occurs, it is typically an indication that a break statement is missing.
- It is a compile-time error for the end point of the block of a function member that computes a value to be reachable. If this error occurs, it typically is an indication that a return statement is missing.

> **比尔·瓦格纳** 可达代码的规则设计为倾向于假设代码是可达的。例如，以下示例不会为不可达代码生成任何警告：
>
> ```csharp
> public class Program
> {
>     public static int counter = 5;
>
>     static void Main(string[] args)
>     {
>         if (counter == 6)
>             Console.WriteLine("weird");
>         else
>             Console.WriteLine("normal");
>     }
> }
> ```
>
> 对人类读者来说，很明显“weird”永远不会出现在控制台上。语言规则不遵循相同的推理。

## 8.2 块

A block permits multiple statements to be written in contexts where a single statement is allowed.

```
block:
{ statement-list_opt }
```

A block consists of an optional statement-list (§8.2.1), enclosed in braces. If the statement list is omitted, the block is said to be empty.

A block may contain declaration statements (§8.5). The scope of a local variable or constant declared in a block is the block.

Within a block, the meaning of a name used in an expression context must always be the same (§7.6.2.1).

A block is executed as follows:

- If the block is empty, control is transferred to the end point of the block.
- If the block is not empty, control is transferred to the statement list. When and if control reaches the end point of the statement list, control is transferred to the end point of the block.

The statement list of a block is reachable if the block itself is reachable.

The end point of a block is reachable if the block is empty or if the end point of the statement list is reachable.

A block that contains one or more yield statements (§8.14) is called an *iterator block*. Iterator blocks are used to implement function members as *iterators* (§10.14). Some additional restrictions apply to *iterator* blocks:

- It is a compile-time error for a return statement to appear in an *iterator block* (but yield return statements are permitted).
- It is a compile-time error for an *iterator block* to contain an unsafe context (§18.1). An iterator block always defines a safe context, even when its declaration is nested in an unsafe context.

### 8.2.1 语句列表

A *statement list* consists of one or more statements written in sequence. Statement lists occur in blocks (§8.2) and in switch-blocks (§8.7.2).

```
statement-list:
   statement
   statement-list  statement
```

A statement list is executed by transferring control to the first statement. When and if control reaches the end point of a statement, control is transferred to the next statement. When and if control reaches the end point of the last statement, control is transferred to the end point of the statement list.

A statement in a statement list is reachable if at least one of the following is true:

- The statement is the first statement and the statement list itself is reachable.
- The end point of the preceding statement is reachable.
- The statement is a labeled statement and the label is referenced by a reachable goto statement.

> **弗拉基米尔·列舍特尼科夫** 当 goto 语句位于包含 finally 块的 try 语句的 try 或 catch 块内，且带标签的语句位于 try 语句之外，并且 finally 块的终点不可达时，不应用此规则。例如：
>
> ```
> class C
> {
>     static void Main()
>     {
>         int x;
>         try
>         {
>             goto A; // Reachable statement
>         }
>         finally
>         {
>             throw new System.Exception();
>         }
>     }
> A: x.ToString(); // Unreachable statement
> }
> ```

The end point of a statement list is reachable if the end point of the last statement in the list is reachable.

## 8.3 空语句

An empty-statement does nothing.

```
empty-statement:
    ;
```

An empty statement is used when there are no operations to perform in a context where a statement is required.





乔恩·斯基特 读取代码时很容易漏掉空语句，我怀疑是否有更大的东西可以用于这个相对罕见的需求。例如，以下代码是合法的，但可能不是你想要的：

```
while (text.IndexOf("xx") != -1)
{
    text = text.Replace("xx", "x");
}
```

while 循环的空语句伪装得相当好。如果你在想要空语句时不得不编写类似 "void;" 的内容，编译器可以将类似之前示例的“意外为空”语句标记为错误。

杰西·利伯蒂 乔恩的示例说明了为什么空语句应该很少，并且应当被标识出来（尽管不一定要用注释）。他示例代码中的问题可以通过遵循最佳实践来纠正：空语句要么独占一行，要么更好地放在完整的花括号内：

```
while (text.IndexOf("xx") != -1)
{
    ;
}

{
    text = text.Replace("xx", "x");
}
```

现在没有程序员会漏掉 while 循环有一个空语句这一事实。下一组花括号的目的并不比以前更明确（也不更模糊），但空白有助于避免混淆。

执行空语句只是将控制权转移到语句的终点。因此，如果空语句可达，则空语句的终点可达。

编写具有空主体的 while 语句时，可以使用空语句：

```
bool ProcessMessage() { ... }
void ProcessMessages() {
    while (ProcessMessage())
    ;
}
```

此外，空语句可用于在块的右闭合括号“}”之前声明标签：

```
void f() {
    ...
    if (done) goto exit;
    ...
    exit: ;
}
```

## 8.4 带标签的语句

带标签的语句允许语句前面加上标签。带标签的语句可以在块中使用，但不能作为嵌入语句使用。

```
labeled-statement:
    identifier : statement
```

带标签的语句声明一个由标识符指定名称的标签。标签的作用域是声明标签的整个块，包括任何嵌套块。两个同名标签的作用域重叠是编译时错误。

标签可以在其作用域内从 goto 语句（§8.9.3）引用。这意味着 goto 语句可以在块内和块之间转移控制，但绝不能进入块。

标签有自己的声明空间，不会与其他标识符冲突。示例

```
int F(int x) {
    if (x > 0) goto x;
    x = -x;
    x: return x;
}
```

是有效的，并将名称 x 同时用作参数和标签。

执行带标签的语句与执行标签后面的语句完全对应。

除了正常控制流提供的可达性之外，如果标签被可达的 goto 语句引用，则带标签的语句也是可达的。（例外：如果 goto 语句位于包含 finally 块的 try 内部，而带标签的语句位于 try 外部，并且 finally 块的终点不可达，则该带标签的语句从该 goto 语句不可达。）

> > **埃里克·利佩特** 例如，`finally` 块可能始终抛出异常，在这种情况下，会有一个可达的 `goto` 语句指向一个可能不可达的标签。

> > **彼得·塞斯托夫** 另请参见 §8.9.3 中 goto 语句讨论里的注释。

## 8.5 声明语句

声明语句声明一个局部变量或常量。声明语句可以在块中使用，但不能作为嵌入语句使用。

```
declaration-statement:
    local-variable-declaration ;
    local-constant-declaration ;
```

### 8.5.1 局部变量声明

局部变量声明声明一个或多个局部变量。

```
local-variable-declaration:
    local-variable-type local-variable-declarators

local-variable-type:
    type
    var

local-variable-declarators:
    local-variable-declarator
    local-variable-declarators , local-variable-declarator

local-variable-declarator:
    identifier
    identifier = local-variable-initializer

local-variable-initializer:
    expression
    array-initializer
```

# 8. 语句

局部变量声明的*局部变量类型*要么直接指定声明所引入变量的类型，要么使用标识符 `var` 指示类型应根据初始值推断。类型后面跟着一个*局部变量声明符*列表，每个声明符引入一个新变量。*局部变量声明符*由一个命名变量的*标识符*组成，后面可选地跟随一个 `=` 标记和一个给出变量初始值的*局部变量初始化器*。

在局部变量声明的上下文中，标识符 `var` 充当上下文关键字（§2.4.3）。当*局部变量类型*指定为 `var` 且作用域中没有名为 `var` 的类型时，该声明是一个*隐式类型的局部变量声明*，其类型从关联初始化器表达式的类型推断得出。隐式类型的局部变量声明受以下限制：

- *局部变量声明*不能包含多个*局部变量声明符*。
- *局部变量声明符*必须包含一个*局部变量初始化器*。
- *局部变量初始化器*必须是一个*表达式*。
- 初始化器*表达式*必须具有编译时类型。
- 初始化器*表达式*不能引用声明的变量本身。

> **埃里克·利佩特** 在这项功能的早期设计中，允许有多个声明符。
> `var a = 1, b = 2.5;`
> 
> 当向 C# 开发人员展示这段代码时，大约一半人说它应该与
> `double a = 1, b = 2.5;`
> 
> 具有相同的语义。
> 
> 另一半人说它应该与
> `int a = 1; double b = 2.5;`
> 
> 具有相同的语义。
> 
> 双方都认为自己的解释是“显然正确”的。当面对一种允许两种不兼容的“显然正确”解释的语法时，通常最好的做法是完全禁止该语法，而不是制造混淆。

> **克里斯·塞尔斯** 我认为仅为了重用类型名而在同一语句中声明多个变量也应该是非法的。

> > **埃里克·利佩特** 这一约束与显式类型的局部变量声明形成对比，后者允许初始化器引用自身。
> >
> > 例如，`int j = M(out j);` 很奇怪，但是合法的。如果此表达式是 `var j = M(out j)`，则重载解析无法在知道参数类型之前确定 `M` 返回的类型，进而无法确定 `j` 的类型。当然，参数的类型正是我们试图确定的内容。
> >
> > 与其试图解决这个“鸡生蛋蛋生鸡”问题，语言规范直接使这种情况非法。

以下是错误的隐式类型局部变量声明示例：

```
var x;         // Error: no initializer to infer type from
var y = { 1, 2, 3 }; // Error: array initializer not permitted
var z = null;  // Error: null does not have a type
var u = x => x + 1; // Error: anonymous functions do not have a type
var v = v++;   // Error: initializer cannot refer to variable itself
```

局部变量的值在表达式中使用*简单名称*（§7.6.2）获取，局部变量的值使用*赋值*（§7.17）修改。局部变量必须在获取其值的每个位置都被明确赋值（§5.3）。

> > **克里斯·塞尔斯** 当类型是匿名类型时（这种情况下，你必须使用它们），或者当变量的类型作为初始化它的语句的一部分被显式化时，我非常喜欢隐式类型的局部变量声明，但不是因为你太懒而不想打字！
> >
> > 例如：
> >
> > ```csharp
> > var a = new { Name = "Bob", Age = 42 }; // Good
> > var b = 1;         // Good
> > var v = new Person(); // Good
> > var d = GetPerson(); // BAD!
> > ```
> >
> > 编译器完全接受 `d` 作为隐式类型变量，但可怜的人类读者！





> **埃里克·利佩特** 我通常同意上述注释，但想补充一点：当代码编写者试图传达“此变量的存储类型不重要；重要的是变量的含义，而非其实现细节”时，使用 var 效果很好。例如，我常写这样的代码：“var attributes = ParseMethodAttributes();”——我在这里想表达的是，返回的是 AttributeSyntax[] 还是 List<AttributeSyntax> 并不重要。重要的是属性集合已被解析。

> **比尔·瓦格纳** 我坦诚承认自己大量使用 var 有过错。事实上，我的习惯是，除了简单类型之外，几乎所有东西都使用隐式类型变量。我发现，对变量具有语义理解远比语法理解重要得多。在 Chris 的示例中，GetPerson() 在逻辑上会返回 Person、IPerson 或从 Person 派生的某个类型，或实现 IPerson 的某个类型。在这些情况下，我都能接受这种模糊性。我理解“表示某个人类事物的变量”这一概念，而无需知道其确切类型。

在局部变量声明中声明的局部变量的作用域是声明所在的块。在文本位置早于局部变量的局部变量声明符的位置引用该局部变量是错误的。在局部变量的作用域内，声明同名的另一个局部变量或常量是编译时错误。

声明多个变量的局部变量声明等同于声明多个具有相同类型的单个变量。此外，局部变量声明中的变量初始化器精确对应紧跟在声明之后插入的赋值语句。

示例

```
void F() {
    int x = 1, y, z = x * 2;
}
```

精确对应

```
void F() {
    int x; x = 1;
    int y;
    int z; z = x * 2;
}
```

在隐式类型局部变量声明中，正在声明的局部变量的类型被视为用于初始化该变量的表达式的类型。例如：

```
var i = 5;
var s = "Hello";
var d = 1.0;
var numbers = new int[] { 1, 2, 3 };
var orders = new Dictionary<int,Order>();
```

上述隐式类型局部变量声明精确等同于以下显式类型声明：

```
int i = 5;
string s = "Hello";
double d = 1.0;
int[] numbers = new int[] { 1, 2, 3 };
Dictionary<int,Order> orders = new Dictionary<int,Order>();
```

> **彼得·塞斯托夫** 虽然可以声明局部（编译时）常量，但在 C# 中不能声明只读局部变量或只读方法参数，这与 Standard ML 的 val、Scala 的 val、F# 的 let 和 Java 的 final 不同。作为一名老派函数式程序员，我对此感到有些遗憾；我常常只想给一个值命名，而不想声明一个可变变量。using 语句（§8.13）确实允许我声明不可变局部变量，但这很笨拙且不符合惯例（因此会让大多数 C# 开发者感到困惑），并且仅适用于局部变量，不适用于方法参数。

## 8.5.2 局部常量声明

局部常量声明声明一个或多个局部常量。

```
local-constant-declaration:
    const type-declarators

constant-declarators:
    constant-declarator
    constant-declarators , constant-declarator

constant-declarator:
    identifier = constant-expression
```

局部常量声明的类型指定声明所引入常量的类型。类型后跟一个常量声明符列表，每个声明符引入一个新常量。常量声明符由一个命名常量的标识符、一个“=”标记以及一个给出常量值的常量表达式（§7.19）组成。

局部常量声明的类型和常量表达式必须遵循与常量成员声明（§10.4）相同的规则。

局部常量的值在表达式中通过简单名称（§7.6.2）获得。

局部常量的作用域是声明所在的块。在文本位置早于其常量声明符的位置引用局部常量是错误的。在局部常量的作用域内，声明同名的另一个局部变量或常量是编译时错误。

声明多个常量的局部常量声明等同于声明多个具有相同类型的单个常量。

## 8.6 表达式语句

表达式语句求值给定的表达式。表达式计算出的值（如果有）会被丢弃。

```
expression-statement:
    statement-expression ;

statement-expression:
    invocation-expression
    object-creation-expression
    assignment
    post-increment-expression
    post-decrement-expression
    pre-increment-expression
    pre-decrement-expression
```

并非所有表达式都可用作语句。特别是，仅计算一个值（该值将被丢弃）的表达式，如 x + y 和 x == 1，不得用作语句。

执行表达式语句时，会先求值所包含的表达式，然后将控制权转移到表达式语句的终点。如果该表达式语句可达，则其终点可达。

> **乔恩·斯基特** 偶尔有人建议，应允许方法声明自身为永不结束；即它们永远不会正常返回。采用这种方案，方法终止的唯一方式是通过异常。这种方法的一个明显示例是单元测试库中的 `Assert.Fail`。
>
> 如果此类功能出现，调用此类方法的表达式语句的终点将不可达。偶尔，这种语法可以避免需要一个已知永远不会执行的 "dummy" return 或 throw 语句。我怀疑，额外的复杂性（无论是语言层面还是实现层面）都大于其带来的微小好处。

> **埃里克·利佩特** 标准化 ECMAScript 语言的委员会过去曾提出过一个 "never" 类型，其语义与 Jon 描述的相同。我同意在 C# 中拥有此类型会很好，但目前其成本可能大于相对较小的收益。

## 8.7 选择语句

选择语句根据某个表达式的值，从若干可能的语句中选择一个执行。

```
selection-statement:
    if-statement
    switch-statement
```

### 8.7.1 `if` 语句

`if` 语句根据布尔表达式的值选择一个语句执行。

```
if-statement:
    if ( boolean-expression ) embedded-statement
    if ( boolean-expression ) embedded-statement else embedded-statement
```

`else` 部分与语法允许的词法上最近的前一个 `if` 关联。因此，形式为
`if (x) if (y) f(); else g();`

的 `if` 语句等同于

```
if (x) {
    if (y) {
        F();
    }
} else {
    G();
}
}
```

if 语句的执行过程如下：

- 求值布尔表达式（§7.20）。
- 如果布尔表达式的结果为 true，则控制权转移到第一个嵌入语句。当且仅当控制权到达该语句的终点时，控制权才会转移到 `if` 语句的终点。
- 如果布尔表达式的结果为 false 且存在 `else` 部分，则控制权转移到第二个嵌入语句。当且仅当控制权到达该语句的终点时，控制权才会转移到 `if` 语句的终点。
- 如果布尔表达式的结果为 false 且不存在 `else` 部分，则控制权转移到 `if` 语句的终点。

如果 `if` 语句可达且布尔表达式的值不是常量 `false`，则 `if` 语句的第一个嵌入语句可达。

如果存在 `if` 语句的第二个嵌入语句，则当 `if` 语句可达且布尔表达式的值不是常量 `true` 时，该语句可达。

如果 `if` 语句的至少一个嵌入语句的终点可达，则 `if` 语句的终点可达。此外，如果 `if` 语句没有 `else` 部分，且该 `if` 语句可达且布尔表达式的值不是常量 `true`，则其终点可达。

### 8.7.2 `switch` 语句

`switch` 语句选择与 switch 表达式的值对应的带有关联 switch 标签的语句列表执行。

```
switch-statement:
    switch ( expression ) switch-block

switch-block:
    { switch-sections_opt }
```



```
switch-sections:
    switch-section
    switch-sections switch-section
```

```
switch-section:
    switch-labels statement-list
```

```
switch-labels:
    switch-label
    switch-labels switch-label
```

```
switch-label:
    case constant-expression :
    default :
```

switch 语句由关键字 switch、随后跟随的带括号的表达式（称为 switch 表达式）、随后跟随的 switch 块组成。switch 块由零个或多个 switch 节组成，并用大括号括起来。每个 switch 节由一个或多个 switch 标签后跟语句列表组成（§8.2.1）。

switch 语句的控制类型由 switch 表达式确定。

- 如果 switch 表达式的类型是 sbyte、byte、short、ushort、int、uint、long、ulong、bool、char、string 或 enum 类型，或者是这些类型之一对应的可空类型，则该类型即为 switch 语句的控制类型。

- 否则，必须从 switch 表达式的类型到以下可能控制类型之一存在且仅存在一个用户定义的隐式转换（§6.4）：sbyte、byte、short、ushort、int、uint、long、ulong、char、string 或这些类型之一对应的可空类型。

- 否则，如果不存在这样的隐式转换，或存在多个这样的隐式转换，则会发生编译时错误。

每个 case 标签的常量表达式必须表示一个可以隐式转换（§6.1）为 switch 语句控制类型的值。如果同一 switch 语句中有两个或多个 case 标签指定相同的常量值，则会发生编译时错误。

switch 语句中最多只能有一个 default 标签。

switch 语句的执行过程如下：

- 对 switch 表达式求值并将其转换为控制类型。

- 如果同一 switch 语句中某个 case 标签指定的常量之一等于 switch 表达式的值，则控制权转移到匹配的 case 标签后面的语句列表。

# 8. 语句

- 如果同一 **switch** 语句中 **case** 标签指定的任何常量都不等于 **switch** 表达式的值，并且存在 **default** 标签，则控制权转移到 **default** 标签后面的语句列表。

- 如果同一 **switch** 语句中 **case** 标签指定的任何常量都不等于 **switch** 表达式的值，并且不存在 **default** 标签，则控制权转移到 **switch** 语句的终点。

如果 **switch** 节的语句列表的终点可达，则会发生编译时错误。这称为“无穿透”规则。示例

```
switch (i) {
    case 0:
        CaseZero();
        break;
    case 1:
        CaseOne();
        break;
    default:
        CaseOthers();
        break;
}
```

是有效的，因为没有 **switch** 节具有可达的终点。与 C 和 C++ 不同，**switch** 节的执行不允许“穿透”到下一个 **switch** 节，而示例

```
switch (i) {
    case 0:
        CaseZero();
    case 1:
        CaseZeroOrOne();
    default:
        CaseAny();
}
```

会导致编译时错误。当一个 **switch** 节的执行要接着执行另一个 **switch** 节时，必须使用显式的 **goto case** 或 **goto default** 语句：

```
switch (i) {
    case 0:
        CaseZero();
        goto case 1;
    case 1:
        CaseZeroOrOne();
        goto default;
    default:
        CaseAny();
        break;
}
```

switch 节中允许使用多个标签。示例

```
switch (i) {
    case 8:
        CaseZero();
        break;
    case 1:
        CaseOne();
        break;
    case 2:
    default:
        CaseTwo();
        break;
}
```

是有效的。该示例不违反“无穿透”规则，因为标签 case 2: 和 default: 属于同一个 switch 节。

“无穿透”规则防止了在 C 和 C++ 中因意外省略 break 语句而发生的一类常见错误。此外，由于这条规则，switch 语句的 switch 节可以任意重新排列而不影响语句的行为。例如，上面 switch 语句的各节可以颠倒顺序而不影响语句的行为：

```
switch (i) {
    default:
        CaseAny();
        break;
    case 1:
        CaseZeroOrOne();
        goto case 0;
    case 0:
        CaseZero();
        goto case 1;
}
```

switch 节的语句列表通常以 break、goto case 或 goto default 语句结束，但任何使语句列表终点不可达的结构都是允许的。例如，由布尔表达式 true 控制的语句已知永远不会到达其终点。同样，throw 或 return 语句始终将控制权转移到其他地方，永远不会到达其终点。因此，以下示例是有效的：

```
switch (i) {
    case 8:
        while (true) F();
    case 1:
        throw new ArgumentException();
    case 2:
        return;
}
```

> > 乔恩·斯凯特 我怀疑 C# 设计师是否应该从头重新设计 switch/case。case 中引入的变量的作用域规则有些令人惊讶，break 语句也感觉不对。我认为开发者会将 case 视为块——那么为什么不强制这样做呢？
> 
> case 0:
> {
>     // case 0 的代码放在这里，不需要 break
> }
> 
> 同样，允许用逗号分隔的表达式列表来匹配多个 case 对应同一个块，可能会更易读，而不是重复整个 case 标签。

switch 语句的控制类型可以是 string 类型。例如：

```
void DoCommand(string command) {
    switch (command.ToLower()) {
    case "run":
        DoRun();
        break;
    case "save":
        DoSave();
        break;
    case "quit":
        DoQuit();
        break;
    default:
        InvalidCommand(command);
        break;
    }
}
```

与字符串相等运算符（§7.10.7）一样，switch 语句区分大小写，并且仅当 switch 表达式字符串与 case 标签常量完全匹配时才会执行给定的 switch 节。

当 switch 语句的控制类型为 string 时，null 值可以作为 case 标签常量。

switch 块的语句列表可以包含声明语句（§8.5）。在 switch 块中声明的局部变量或常量的作用域是 switch 块。

> > 比尔·瓦格纳 这个想法暗示每个 switch 块周围都有隐式大括号。

在 switch 块中，在表达式上下文中使用的名称的含义必须始终相同（§ 6.2.1）。

给定 switch 节的语句列表可达的条件是 switch 语句可达，并且以下至少一条为真：

- switch 表达式是非常量值。

- switch 表达式是与 switch 节中的某个 case 标签匹配的常量值。

- switch 表达式是与任何 case 标签都不匹配的常量值，并且 switch 节包含 default 标签。

- switch 节的某个 switch 标签被可达的 goto case 或 goto default 语句引用。

> 弗拉基米尔·列舍特尼科夫 当 goto case 或 goto default 语句位于包含 finally 块的 try 语句的 try 或 catch 块内，并且 switch 标签位于 try 语句之外，并且 finally 块的终点不可达时，不适用此规则。

switch 语句的终点可达的条件是以下至少一条为真：

- switch 语句包含退出 switch 语句的可达 break 语句。

> 弗拉基米尔·列舍特尼科夫 当 break 语句位于包含 finally 块的 try 语句的 try 或 catch 块内，并且 break 语句的目标位于 try 语句之外，并且 finally 块的终点不可达时，不适用此规则。

- switch 语句可达，switch 表达式是非常量值，并且不存在 default 标签。

- switch 语句可达，switch 表达式是与任何 case 标签都不匹配的常量值，并且不存在 default 标签。





## 8.8 迭代语句

迭代语句会反复执行嵌入语句。

```
iteration-statement:
while-statement
do-statement
for-statement
foreach-statement
```

### 8.8.1 while 语句

while 语句会有条件地执行嵌入语句零次或多次。

```
while-statement:
while ( boolean-expression ) embedded-statement
```

while 语句的执行过程如下：

- 对布尔表达式（§7.20）进行求值。
- 如果布尔表达式的结果为 true，则控制权转移到嵌入语句。当且仅当控制权到达嵌入语句的终点（可能来自 continue 语句的执行）时，控制权转移到 while 语句的开头。
- 如果布尔表达式的结果为 false，则控制权转移到 while 语句的终点。

在 while 语句的嵌入语句中，可以使用 break 语句（§8.9.1）将控制权转移到 while 语句的终点（从而结束嵌入语句的迭代），并可以使用 continue 语句（§8.9.2）将控制权转移到嵌入语句的终点（从而执行 while 语句的下一次迭代）。

如果 while 语句可达且布尔表达式的值不是常量 false，则 while 语句的嵌入语句可达。

while 语句的终点可达，如果以下至少一条为真：

- while 语句包含一个可达的 break 语句，该语句退出 while 语句。

> 弗拉基米尔·列舍特尼科夫 当 break 语句位于包含 finally 块的 try 语句的 try 或 catch 块内部，且 break 语句的目标位于 try 语句之外，并且 finally 块的终点不可达时，不适用此规则。

- while 语句可达且布尔表达式的值不是常量 true。

### 8.8.2 do 语句

do 语句会有条件地执行嵌入语句一次或多次。

```
do-statement:
do embedded-statement while ( boolean-expression ) ;
```

do 语句的执行过程如下：

- 控制权转移到嵌入语句。
- 当且仅当控制权到达嵌入语句的终点（可能来自 continue 语句的执行）时，对布尔表达式（§7.20）进行求值。如果布尔表达式的结果为 true，则控制权转移到 do 语句的开头。否则，控制权转移到 do 语句的终点。

在 do 语句的嵌入语句中，可以使用 break 语句（§8.9.1）将控制权转移到 do 语句的终点（从而结束嵌入语句的迭代），并可以使用 continue 语句（§8.9.2）将控制权转移到嵌入语句的终点。

如果 do 语句可达，则 do 语句的嵌入语句可达。

do 语句的终点可达，如果以下至少一条为真：

- do 语句包含一个可达的 break 语句，该语句退出 do 语句。

> 弗拉基米尔·列舍特尼科夫 当 break 语句位于包含 finally 块的 try 语句的 try 或 catch 块内部，且 break 语句的目标位于 try 语句之外，并且 finally 块的终点不可达时，不适用此规则。

- 嵌入语句的终点可达且布尔表达式的值不是常量 true。

### 8.8.3 for 语句

for 语句先求一组初始化表达式的值，然后在条件为 true 时，反复执行嵌入语句并求一组迭代表达式的值。

```
for-statement:
    for ( for-initializer_opt ; for-condition_opt ; for-iterator_opt ) embedded-statement
```

```
for-initializer:
    local-variable-declaration
    statement-expression-list
```

```
for-condition:
    boolean-expression
```

```
for-iterator:
    statement-expression-list
```

```
statement-expression-list:
    statement-expression
    statement-expression-list , statement-expression
```

如果存在 for-initializer，它由局部变量声明（§8.5.1）或用逗号分隔的语句表达式列表（§8.6）组成。由 for-initializer 声明的局部变量的作用域从该变量的局部变量声明符开始，延伸到嵌入语句的末尾。作用域包括 for-condition 和 for-iterator。

如果存在 for-condition，它必须是布尔表达式（§7.20）。

如果存在 for-iterator，它由用逗号分隔的语句表达式列表（§8.6）组成。

for 语句的执行过程如下：

- 如果存在 for-initializer，则按其编写顺序执行变量初始化器或语句表达式。此步骤仅执行一次。
- 如果存在 for-condition，则对其求值。
- 如果不存在 for-condition 或求值结果为 true，则控制权转移到嵌入语句。当且仅当控制权到达嵌入语句的终点（可能来自 continue 语句的执行）时，按顺序求 for-iterator 的表达式（如果有），然后执行另一次迭代，从上述步骤中对 for-condition 求值开始。
- 如果存在 for-condition 且求值结果为 false，则控制权转移到 for 语句的终点。

在 for 语句的嵌入语句中，可以使用 break 语句（§8.9.1）将控制权转移到 for 语句的终点（从而结束嵌入语句的迭代），并可以使用 continue 语句（§8.9.2）将控制权转移到嵌入语句的终点（从而执行 for-iterator 并执行 for 语句的下一次迭代，从 for-condition 开始）。

for 语句的嵌入语句可达，如果以下至少一条为真：

- for 语句可达且不存在 for-condition。
- for 语句可达且存在 for-condition 且其值不是常量 false。

for 语句的终点可达，如果以下至少一条为真：

- for 语句包含一个可达的 break 语句，该语句退出 for 语句。

> 弗拉基米尔·列舍特尼科夫 当 break 语句位于包含 finally 块的 try 语句的 try 或 catch 块内部，且 break 语句的目标位于 try 语句之外，并且 finally 块的终点不可达时，不适用此规则。

- for 语句可达且存在 for-condition 且其值不是常量 true。

### 8.8.4 foreach 语句

foreach 语句枚举集合的元素，为集合中的每个元素执行嵌入语句。

```
foreach-statement:
foreach ( local-variable-type identifier in expression ) embedded-statement
```

foreach 语句的类型和标识符声明该语句的迭代变量。如果将 var 标识符作为局部变量类型给出，且作用域中没有名为 var 的类型，则该迭代变量称为隐式类型迭代变量，其类型被视为 foreach 语句的元素类型，如下文所述。迭代变量对应于一个只读局部变量，其作用域延伸至嵌入语句。在 foreach 语句执行期间，迭代变量表示当前正在执行迭代的集合元素。如果嵌入语句尝试修改迭代变量（通过赋值或 ++ 和 -- 运算符）或将迭代变量作为 ref 或 out 参数传递，则会发生编译时错误。

> **克里斯·塞尔斯** 为提高可读性，应优先使用 foreach 语句而非 for 语句。

> **乔恩·斯基特** 存在 *一个* 迭代变量（它是只读的，但每次迭代时其值却神奇地变化）这一事实，导致了捕获变量中最常见的问题之一。下面的代码看起来会打印 "a"、"b"、"c"、"d"，但实际上会打印四次 "d"。
>
> ```csharp
> List<Action> actions = new List<Action>();
> foreach (string value in new[] { "a", "b", "c", "d" })
> {
>     actions.Add(() => Console.WriteLine(value));
> }
> foreach (Action action in actions)
> {
>     action();
> }
> ```
>
> 解决方案通常是在 foreach 语句体内引入一个额外变量，用于保存迭代变量当前值的副本。这样，每个委托都会捕获不同的变量。在这种情况下，第一个循环将变为
>
> ```csharp
> foreach (string value in new[] { "a", "b", "c", "d" })
> {
>     String copy = value;
>     actions.Add(() => Console.WriteLine(copy));
> }
> ```

> **彼得·塞斯托夫** foreach 语句本可以定义得不同，以避免乔恩·斯基特评论中讨论的变量捕获问题：只需将声明 v 移至本节后面所示的 try-while-finally 展开中的 while 循环内部即可。事实上，在原始 C# 语言规范中，该声明出现在 while 循环内部，但在 C# 2.0 标准化过程中，发现至少在 Microsoft 的实现中，将 v 声明在循环外部更接近真相，因此标准相应地进行了更改。

foreach 语句的编译时处理首先确定表达式的集合类型、枚举器类型和元素类型。此确定过程如下：



- 如果表达式的类型 X 是数组类型，则存在从 X 到 System.Collections.IEnumerable 接口的隐式引用转换（因为 System.Array 实现了此接口）。集合类型是 System.Collections.IEnumerable 接口，枚举器类型是 System.Collections.IEnumerator 接口，元素类型是数组 X 的元素类型。

- 如果表达式的类型 X 是 dynamic，则存在从 expression 到 System.Collections.IEnumerable 接口的隐式转换（§6.1.8）。集合类型是 System.Collections.IEnumerable 接口，枚举器类型是 System.Collections.IEnumerator 接口。如果将 var 标识符作为局部变量类型，则元素类型是 dynamic；否则，它是 object。

- 否则，确定类型 X 是否具有适当的 GetEnumerator 方法：

  - 对类型 X 执行标识符为 GetEnumerator 且无类型参数的成员查找。如果成员查找未产生匹配项，或产生歧义或不是方法组的匹配项，则按下文所述检查可枚举接口。建议：如果成员查找产生的结果不是方法组或无匹配项，则发出警告。

> **埃里克·利佩特** 这种“基于模式”的方法之所以被指定，是为了在泛型 IEnumerable<T> 可用之前，集合作者能够为其枚举器对象提供更强的类型标注。
>
> 非泛型 IEnumerable 的实现总是会对整数集合的每个成员进行装箱，因为 Current 属性的返回类型是 object。整数集合的提供者可以提供非接口的 GetEnumerator、MoveNext 和 Current 实现，使得 Current 返回未装箱的整数。
>
> 当然，在拥有泛型 IEnumerable<T> 的世界中，所有这些努力都变得不再必要。绝大多数被迭代的集合都将实现此接口。

  - 使用生成的方法组和空参数列表执行重载决议。如果重载决议没有适用方法，产生歧义，或产生单个最佳方法但该方法是静态或非公共的，则按下文所述检查可枚举接口。建议：如果重载决议产生的结果不是明确的公共实例方法或没有适用方法，则发出警告。

  - 如果 GetEnumerator 方法的返回类型 E 不是类、结构或接口类型，则产生错误且不再执行后续步骤。

  - 对 E 执行标识符为 Current 且无类型参数的成员查找。如果成员查找未产生匹配项，结果为错误，或结果不是允许读取的公共实例属性，则产生错误且不再执行后续步骤。

  - 对 E 执行标识符为 MoveNext 且无类型参数的成员查找。如果成员查找未产生匹配项，结果为错误，或结果不是方法组，则产生错误且不再执行后续步骤。

  - 对方法组和空参数列表执行重载决议。如果重载决议没有适用方法，产生歧义，或产生单个最佳方法但该方法是静态或非公共的，或其返回类型不是 bool，则产生错误且不再执行后续步骤。

  - 集合类型是 X，枚举器类型是 E，元素类型是 Current 属性的类型。

- 否则，检查可枚举接口：

  - 如果存在且仅存在一个类型 T，使得从 X 到接口 System.Collections.Generic.IEnumerable<T> 存在隐式转换，则集合类型是此接口，枚举器类型是接口 System.Collections.Generic.IEnumerator<T>，元素类型是 T。

  - 否则，如果存在多个此类类型 T，则产生错误且不再执行后续步骤。

  - 否则，如果从 X 到 System.Collections.IEnumerable 接口存在隐式转换，则集合类型是此接口，枚举器类型是接口 System.Collections.IEnumerator，元素类型是 object。

  - 否则，产生错误且不再执行后续步骤。

> **彼得·塞斯托夫** 遗憾的是，foreach 语句的编译时处理意味着它相当是动态类型的。例如，对于任意非密封类 C 和接口 I，以下代码在类型上是正确的，且不会导致编译器警告或错误：
>
> ```
> C[] xs = ...;
> foreach (I x in xs)
> ...
> ```
>
> 事实上，我最近刚刚掉进这个陷阱：从类 C 的接口列表中移除一个看似无关的接口 I。项目在构建阶段没有错误，但在运行时应用程序因 InvalidCastException 崩溃，因为我忽略了几个 foreach 语句。实际上，这种行为是可以预期的，因为可能存在实现接口 I 的 C 的某个子类。也许更令人惊讶的是，在前面的代码中可以交换 I 和 C，结果相同。

如果上述步骤成功，则明确地产生集合类型 C、枚举器类型 E 和元素类型 T。形式为

```
foreach (V v in x) embedded-statement
```

的 foreach 语句将展开为：

```
{
    E e = ((C)(x)).GetEnumerator();
    try {
        while (e.MoveNext()) {
            v = (V)e.Current;
            embedded-statement
        }
    }
    finally {
        ... // Dispose of e
    }
}
```

变量 e 对表达式 x、嵌入语句或程序的任何其他源代码均不可见且不可访问。变量 v 在嵌入语句中是只读的。如果从 T（元素类型）到 V（foreach 语句中的局部变量类型）没有显式转换（§6.2），则产生错误且不再执行后续步骤。如果 x 的值为 null，则在运行时抛出 System.NullReferenceException。

> **马雷克·萨法尔** foreach 语句是语言演进的经典示例。C# 1.0 没有泛型 IEnumerable<T>，必须从元素类型到局部变量使用显式转换。C# 2.0 引入了带有泛型类型元素的 foreach 语句的泛型版本。C# 3.0 通过引入隐式类型迭代变量，将此结构带回了本应在开始时所在的位置，这将显式转换更改为隐式转换，并避免执行期间出现任何 InvalidCastException。

实现可以以不同的方式实现给定的 foreach 语句——例如，出于性能原因——只要行为与上述展开保持一致。

finally 块的主体根据以下步骤构建：

- 如果从 E 到 System.IDisposable 接口存在隐式转换，则

  - 如果 E 是非可空值类型，则 finally 子句展开为以下语义等价形式

```
finally {
    ((System.IDisposable)e).Dispose();
}
```

  - 否则，finally 子句展开为以下语义等价形式

```
finally {
    if (e != null) ((System.IDisposable)e).Dispose();
}
```

但如果 E 是值类型，或实例化为值类型的类型参数，则将 e 强制转换为 System.IDisposable 不会导致装箱。

- 否则，如果 E 是密封类型，则 finally 子句展开为空块：

```
finally {
}
```

- 否则，finally 子句展开为

```
finally {
    System.IDisposable d = e as System.IDisposable;
    if (d != null) d.Dispose();
}
```

局部变量 d 对任何用户代码均不可见且不可访问。特别是，它不会与任何作用域包含 finally 块的其他变量冲突。

> **乔恩·斯基特** foreach 语句处置其迭代器的事实使得 C# 2.0 中的迭代器块比原本更有用得多：获取资源以进行迭代，然后在迭代器耗尽或调用者因某种原因跳出循环时处置该资源，这完全合理。





foreach 遍历数组元素的顺序如下：对于一维数组，元素按递增索引顺序遍历，从索引 0 开始，到索引 Length - 1 结束。对于多维数组，元素的遍历方式是先增加最右侧维度的索引，然后是下一个左侧维度，依此类推，直到最左侧。

以下示例按元素顺序打印二维数组中的每个值：

```
using System;

class Test
{
    static void Main()
    {
        double[,] values = {
            {1.2, 2.3, 3.4, 4.5},
            {5.6, 6.7, 7.8, 8.9}
        };

        foreach (double elementValue in values)
            Console.Write("{0} ", elementValue);
        Console.WriteLine();
    }
}
```

输出如下：

1.2 2.3 3.4 4.5 5.6 6.7 7.8 8.9

在示例中

```
int[] numbers = { 1, 3, 5, 7, 9 };
foreach (var n in numbers) Console.WriteLine(n);
```

n 的类型被推断为 int，即 numbers 的元素类型。

## 8.9 跳转语句

跳转语句无条件转移控制。

- 跳转语句：
- break 语句
- continue 语句
- goto 语句
- return 语句
- throw 语句

# 8. 语句

跳转语句转移控制的位置称为跳转语句的 *目标*。

当跳转语句出现在块内，且该跳转语句的目标在块外时，称该跳转语句 *退出* 该块。虽然跳转语句可以将控制转移出块，但绝不能将控制转移入块。

跳转语句的执行受到中间 try 语句存在与否的影响。在没有此类 try 语句的情况下，跳转语句无条件地将控制从跳转语句转移到其目标。在存在此类中间 try 语句的情况下，执行更为复杂。如果跳转语句 *退出* 一个或多个带有关联 `finally` 块的 try 块，控制最初转移到最内层 try 语句的 `finally` 块。当且仅当控制到达 `finally` 块的终点时，控制转移到下一个封闭 try 语句的 `finally` 块。此过程重复，直到所有中间 try 语句的 `finally` 块都已执行。

在示例中

```
using System;
class Test
{
    static void Main()
    {
        while (true)
        {
            try
            {
                try
                {
                    Console.WriteLine("Before break");
                    break;
                }
                finally
                {
                    Console.WriteLine("Innermost finally block");
                }
            }
            finally
            {
                Console.WriteLine("Outermost finally block");
            }
            Console.WriteLine("After break");
        }
    }
}
```

两个 try 语句关联的 `finally` 块在控制转移到跳转语句目标之前执行。

输出如下：

Before break
Innermost finally block
Outermost finally block
After break

### 8.9.1 break 语句

break 语句退出最近的封闭 switch、while、do、for 或 foreach 语句。

```
break-statement:
 break ;
```

break 语句的目标是最近的封闭 switch、while、do、for 或 foreach 语句的终点。如果 break 语句未被 switch、while、do、for 或 foreach 语句封闭，则发生编译时错误。

当多个 switch、while、do、for 或 foreach 语句相互嵌套时，break 语句仅适用于最内层语句。要跨多个嵌套级别转移控制，必须使用 goto 语句（§8.9.3）。

break 语句不能退出 finally 块（§8.10）。当 break 语句出现在 finally 块内时，break 语句的目标必须位于同一个 finally 块内；否则，发生编译时错误。

break 语句的执行方式如下：

- 如果 break 语句 *退出* 一个或多个带有关联 finally 块的 try 块，控制最初转移到最内层 try 语句的 finally 块。当且仅当控制到达 finally 块的终点时，控制转移到下一个封闭 try 语句的 finally 块。此过程重复，直到所有中间 try 语句的 finally 块都已执行。
- 控制转移到 break 语句的目标。

因为 break 语句无条件地将控制转移到其他位置，所以 break 语句的终点永远不可达。

> **JESSE LIBERTY** 每当你看到无条件转移或（尤其是）从方法流中 *退出*，请将其视为易爆炸物（也就是说，尖叫着逃离房间）。
> 
> 虽然可以为 break、continue 和 goto 语句辩护，但很少有情况无法将它们重写或重构掉。生成的代码很可能更易于阅读、理解和维护。

### 8.9.2 continue 语句

continue 语句开始最近的封闭 while、do、for 或 foreach 语句的新迭代。

```
continue-statement:
continue ;
```

continue 语句的目标是最近的封闭 while、do、for 或 foreach 语句的嵌入语句的终点。如果 continue 语句未被 while、do、for 或 foreach 语句封闭，则发生编译时错误。

当多个 while、do、for 或 foreach 语句相互嵌套时，continue 语句仅适用于最内层语句。要跨多个嵌套级别转移控制，必须使用 goto 语句（§8.9.3）。

continue 语句不能退出 finally 块（§8.10）。当 continue 语句出现在 finally 块内时，continue 语句的目标必须位于同一个 finally 块内；否则，发生编译时错误。

continue 语句的执行方式如下：

- 如果 continue 语句 *退出* 一个或多个带有关联 finally 块的 try 块，控制最初转移到最内层 try 语句的 finally 块。当且仅当控制到达 finally 块的终点时，控制转移到下一个封闭 try 语句的 finally 块。此过程重复，直到所有中间 try 语句的 finally 块都已执行。
- 控制转移到 continue 语句的目标。

因为 continue 语句无条件地将控制转移到其他位置，所以 continue 语句的终点永远不可达。

> **PETER SESTOFT** 某些语言——尤其是 Java 编程语言——具有 break 和 continue 语句的泛化版本，其中目标标签指定应退出或恢复哪个多重封闭循环。在 C# 中可以使用 goto 语句获得相同效果。此外，尽管泛化的 break 和 continue 语句是 goto 的规范化版本，但它们几乎和 goto 语句一样难以理解，并且依我看来，即使在短程序中也不利于可读性。参见我所著《Java Precisely》第二版中的示例 78 和 79。

### 8.9.3 goto 语句

goto 语句将控制转移到由标签标记的语句。

```
goto-statement:
    goto identifier ;
    goto case constant-expression ;
    goto default ;
```

goto identifier 语句的目标是带有给定标签的标记语句。如果当前函数成员中不存在给定名称的标签，或者 goto 语句不在标签的作用域内，则发生编译时错误。此规则允许使用 goto 语句将控制转移出嵌套作用域，但不允许转移入嵌套作用域。在示例中

```
using System;

class Test
{
    static void Main(string[] args) {
        string[] table = { "Red", "Blue", "Green",
                           "Monday", "Wednesday", "Friday" };
        foreach (string str in args) {
            int row, col;
            for (row = 0; row < 1; ++row)
                for (col = 0; col < 2; ++col)
                    if (str == table[row,col])
                        goto done;
            Console.WriteLine("{0} not found", str);
            continue;
        done:  Console.WriteLine("Found {0} at [{1}][{2}]", str, row, col);
        }
    }
}
```

goto 语句用于将控制转移出嵌套作用域。

goto case 语句的目标是紧邻的封闭 switch 语句（§8.7.2）中的语句列表，该语句包含带有给定常量值的 case 标签。如果 goto case 语句未被 switch 语句封闭，或者 constant-expression 不能隐式转换（§6.1）为最近的封闭 switch 语句的控制类型，或者最近的封闭 switch 语句不包含带有给定常量值的 case 标签，则发生编译时错误。

goto default 语句的目标是紧邻的封闭 switch 语句（§8.7.2）中的语句列表，该语句包含 default 标签。如果 goto default 语句是



未被 switch 语句包围，或者最近的封闭 switch 语句不包含 default 标签，则会发生编译时错误。

goto 语句无法退出 finally 块（§8.10）。当 goto 语句出现在 finally 块内时，goto 语句的目标必须位于同一个 finally 块内；否则，会发生编译时错误。

> **BILL WAGNER** 这些规则使 goto 在 C# 中不那么纯粹是“邪恶”的，但我尚未见过它的良好用法。

goto 语句的执行过程如下：

- 如果 goto 语句退出了一个或多个带有关联 finally 块的 try 块，控制最初会转移到最内层 try 语句的 finally 块。当且仅当控制到达 finally 块的终点时，控制会转移到下一个封闭 try 语句的 finally 块。此过程会重复，直到所有中间 try 语句的 finally 块都已执行。

- 控制会转移到 goto 语句的目标。

由于 goto 语句会无条件地将控制转移到其他位置，goto 语句的终点永远不可达。

> **CHRIS SELLS** 请不要使用标签或 goto 语句。我从未读过没有它们而可读性更低的代码。

> **CHRISTIAN NAGEL** 虽然 goto 语句在 switch 语句中作为显式 fall-through 选项是有意义的，但你不应该在其他场景中使用它们。

> **PETER SESTOFT** Don Knuth 1974 年的论文《使用 go to 语句的结构化程序设计》（"Structured Programming with go to Statements"）大量阐述了 goto 语句的替代方案，并指出了 goto 语句的合理用法。最终，Knuth 确实得出结论：“我们应该，确实，废除 go to……，至少作为训练人们更仔细地制定抽象的一个实验。”仅该论文的致谢名单就汇集了编程语言先驱的“谁是谁”。

在 C# 中包含 goto 的最好理由可能是你可能希望 *生成* 使用 goto 的代码——例如，解析器、词法分析器、自动机、状态图、虚拟机以及类似的程序。

## 8.9.4 return 语句

return 语句将控制返回给出现 return 语句的函数成员的调用者。

```
return-statement:
return expression_opt ;
```

没有表达式的 return 语句只能用于不计算值的函数成员中——即，返回类型为 void 的方法、属性或索引器的 set 访问器、事件的 add 和 remove 访问器、实例构造函数、静态构造函数或析构函数。

带有表达式的 return 语句只能用于计算值的函数成员中——即，具有非 void 返回类型的方法、属性或索引器的 get 访问器，或用户定义的运算符。必须存在从表达式类型到包含函数成员返回类型的隐式转换（§6.1）。

> VLADIMIR RESHETNIKOV 如果 return 语句位于匿名函数内，则改用 §6.5 的规则。

return 语句出现在 finally 块（§8.10）中是编译时错误。

return 语句的执行过程如下：

- 如果 return 语句指定了一个表达式，则对该表达式求值，并通过隐式转换将生成的值转换为包含函数成员的返回类型。转换的结果将成为返回给调用者的值。

- 如果 return 语句被一个或多个带有关联 finally 块的 try 块包围，控制最初会转移到最内层 try 语句的 finally 块。当且仅当控制到达 finally 块的终点时，控制会转移到下一个封闭 try 语句的 finally 块。此过程会重复，直到所有封闭 try 语句的 finally 块都已执行。

- 控制会返回给包含函数成员的调用者。

由于 return 语句会无条件地将控制转移到其他位置，return 语句的终点永远不可达。

## 8.9.5 throw 语句

throw 语句抛出一个异常。

```
throw statement:
    throw expression_opt ;
```

带有表达式的 throw 语句抛出对该表达式求值所生成的值。该表达式必须表示 System.Exception 类类型的值、派生自 System.Exception 的类类型的值，或其有效基类为 System.Exception（或其子类）的类型参数类型的值。如果对表达式求值生成 null，则改为抛出 System.NullReferenceException。

> PETER SESTOFT 因此，在 C# 中抛出的异常永远不会为 null，因此 §8.10 中描述的基于异常类的 try-catch 匹配是有意义的。事实上，名为 throw 的 .NET/CLI 中间语言指令在这方面的行为类似于 C# throw 语句。因此，即使异常是由用另一种 .NET/CLI 语言编写的代码抛出的，在由 try-catch 语句处理时它也不会为 null。

没有表达式的 throw 语句只能用于 catch 块中，在这种情况下，该语句会重新抛出该 catch 块当前正在处理的异常。

> VLADIMIR RESHETNIKOV 没有表达式的 throw 语句不允许出现在嵌套在最近的封闭 catch 块内的 finally 块或匿名函数中：
>
> delegate void F();
> class Program
> {
>     static void Main()
>     {
>         try
>         {
>         }
>         catch
>         {
>             F f = () => { throw; }; // Error CS0156
>             try
>             {
>             }
>             finally
>             {
>                 throw;    // Error CS0724
>             }
>         }
>     }
> }

由于 throw 语句会无条件地将控制转移到其他位置，throw 语句的终点永远不可达。

当抛出异常时，控制会转移到能够处理该异常的封闭 try 语句中的第一个 catch 子句。从抛出异常的点到将控制转移到合适的异常处理程序的点所发生的过程称为 *异常传播*。异常传播包括反复评估以下步骤，直到找到与异常匹配的 catch 子句。在此描述中，*抛出点*最初是抛出异常的位置。

- 在当前函数成员中，检查每个包围抛出点的 try 语句。对于每个语句 s，从最内层 try 语句开始，到最外层 try 语句结束，评估以下步骤：

  - 如果 s 的 try 块包围抛出点且 s 具有一个或多个 catch 子句，则按出现顺序检查 catch 子句，以查找适合该异常的处理程序。第一个指定异常类型或异常类型基类型的 catch 子句被视为匹配。一般 catch 子句（§8.10）被视为与任何异常类型匹配。如果找到匹配的 catch 子句，则通过将控制转移到该 catch 子句的块来完成异常传播。

  - 否则，如果 s 的 try 块或 catch 块包围抛出点且 s 具有一个 finally 块，则控制转移到 finally 块。如果 finally 块抛出另一个异常，则当前异常的处理终止。否则，当控制到达 finally 块的终点时，当前异常的处理继续。

- 如果在当前函数成员调用中未找到异常处理程序，则终止该函数成员调用。随后，对函数成员的调用者重复上述步骤，抛出点对应于调用函数成员的语句。

- 如果异常处理终止了当前线程中的所有函数成员调用，表明该线程没有该异常的处理程序，则线程本身也会终止。此类终止的影响由实现定义。

> **BILL WAGNER** 此过程意味着你应该为所有线程的最顶层方法进行一些基本清理。否则，在导致线程终止的异常面前，你的应用程序行为将是未定义的。




## 8.10 try 语句

try 语句提供了一种机制，用于捕获在块执行期间发生的异常。此外，try 语句还能够指定在控制离开 try 语句时始终执行的代码块。

```
try-statement:
    try block catch-clauses
    try block finally-clause
    try block catch-clauses finally-clause
```

```
catch-clauses:
    specific-catch-clauses general-catch-clause_opt
    specific-catch-clauses_opt general-catch-clause
```

```
specific-catch-clauses:
    specific-catch-clause
    specific-catch-clauses specific-catch-clause
```

```
specific-catch-clause:
    catch ( class-type identifier_opt ) block
```

```
general-catch-clause:
    catch block
```

```
finally-clause:
    finally block
```

try 语句有三种可能形式：

- 一个 try 块，后跟一个或多个 catch 块。
- 一个 try 块，后跟一个 finally 块。
- 一个 try 块，后跟一个或多个 catch 块，再后跟一个 finally 块。

当 catch 子句指定类类型时，该类型必须是 System.Exception、派生自 System.Exception 的类型，或者是将 System.Exception（或其子类）作为其有效基类的类型参数类型。

当 catch 子句同时指定类类型和标识符时，将声明一个给定名称和类型的*异常变量*。异常变量对应于一个局部变量，其作用域扩展到 catch 块。在执行 catch 块期间，异常变量表示当前正在处理的异常。为了确定赋值检查的目的，异常变量在其整个作用域中被视为已确定赋值。

除非 catch 子句包含异常变量名称，否则无法在 catch 块中访问异常对象。

既不指定异常类型也不指定异常变量名称的 catch 子句称为一般 catch 子句。try 语句只能有一个一般 catch 子句，如果存在，它必须是最后一个 catch 子句。

某些编程语言可能支持无法表示为派生自 System.Exception 的对象的异常。虽然此类异常永远不会由 C# 代码生成，但一般 catch 子句可用于捕获此类异常。因此，一般 catch 子句在语义上与指定 System.Exception 类型的 catch 子句不同，因为前者还可以捕获来自其他语言的异常。

> **ERIC LIPPERT** 在当前的 Microsoft C# 和 CLR 实现中，默认情况下，不派生自 Exception 的抛出对象会被转换为 RuntimeWrappedException 对象。因此，catch (Exception e) 捕获所有异常。
> 
> 如果要禁用此行为并使用 C# 1.0 语义（即由其他语言抛出的非 Exception 对象不会以这种方式捕获），请使用以下程序集特性：
> 
> [assembly:System.Runtime.CompilerServices.RuntimeCompatibility(WrapNonExceptionThrows = false)]

要查找异常的处理程序，将按词法顺序检查 catch 子句。如果 catch 子句指定的类型与同一 try 块中较早 catch 子句指定的类型相同或派生自该类型，则会发生编译时错误。如果没有此限制，则可能会编写不可到达的 catch 子句。

在 catch 块中，不带表达式的 throw 语句（§8.9.5）可用于重新抛出 catch 块捕获的异常。对异常变量的赋值不会更改重新抛出的异常。

在示例中

```
using System;

class Test
{
    static void F() {
        try {
            G();
        }
        catch (Exception e) {
            Console.WriteLine("Exception in F: " + e.Message);
            e = new Exception("F");
            throw; // Rethrow
        }
    }
    static void G() {
        throw new Exception("G");
    }
    static void Main() {
        try {
            F();
        }
        catch (Exception e) {
            Console.WriteLine("Exception in Main: " + e.Message);
        }
    }
}
```

方法 F 捕获异常，将一些诊断信息写入控制台，更改异常变量，并重新抛出异常。重新抛出的异常是原始异常，因此生成的输出是

```
Exception in F: G
Exception in Main: G
```

如果第一个 catch 块抛出 e 而不是重新抛出当前异常，则生成的输出将如下所示：

```
Exception in F: G
Exception in Main: F
```

break、continue 或 goto 语句将控制转移到 finally 块之外是编译时错误。当 break、continue 或 goto 语句出现在 finally 块中时，该语句的目标必须位于同一个 finally 块内；否则，会发生编译时错误。

return 语句出现在 finally 块中是编译时错误。

try 语句的执行过程如下：

- 控制转移到 try 块。

- 当且仅当控制到达 try 块的终点时：
  - 如果 try 语句有 finally 块，则执行 finally 块。
  - 控制转移到 try 语句的终点。

- 如果在执行 try 块期间将异常传播到 try 语句：
  - 将按出现顺序检查 catch 子句（如果有），以查找异常的合适处理程序。第一个指定异常类型或异常类型基类型的 catch 子句被视为匹配。一般 catch 子句被视为与任何异常类型匹配。如果找到匹配的 catch 子句：
    - 如果匹配的 catch 子句声明了异常变量，则将异常对象分配给异常变量。
    - 控制转移到匹配的 catch 块。
  - 当且仅当控制到达 catch 块的终点时：
    - 如果 try 语句有 finally 块，则执行 finally 块。
    - 控制转移到 try 语句的终点。
  - 如果在执行 catch 块期间将异常传播到 try 语句：
    - 如果 try 语句有 finally 块，则执行 finally 块。
    - 异常传播到下一个封闭的 try 语句。

- 如果 try 语句没有 catch 子句，或者没有 catch 子句与异常匹配：
  - 如果 try 语句有 finally 块，则执行 finally 块。
  - 异常传播到下一个封闭的 try 语句。

> **ERIC LIPPERT** 如果调用堆栈包括由其他语言（例如 Visual Basic）编写的 try-catch 块保护的代码，则运行时环境可能会执行“异常筛选器”以查看给定的 catch 块是否适用于抛出的异常。因此，用户代码可能在抛出异常后但在执行关联的 finally 块之前执行。如果您的异常处理代码依赖于 finally 块在任何其他用户代码运行之前使全局状态保持一致，那么您应采取适当措施，确保您的代码在运行时环境执行可能位于堆栈上的用户定义异常筛选器之前捕获异常。

当控制离开 try 语句时，finally 块的语句始终会执行。无论控制转移是由于正常执行、执行 break、continue、goto 或 return 语句，还是由于将异常传播到 try 语句之外，此规则均适用。

如果在执行 finally 块期间抛出异常且未在同一个 finally 块中捕获，则该异常将传播到下一个封闭的 try 语句。如果另一个异常正在传播过程中，则该异常将丢失。异常传播过程在 throw 语句（8.9.5）的描述中进一步讨论。

> **BILL WAGNER** 这种行为使得以防御性方式编写 finally 子句非常重要，以避免引发第二个异常。

> **JON SKEET** 当然，如果我们不必以防御性方式编写 finally 子句，那将很不错。一个错误由另一个错误引起的概念已经是 .NET 框架的一部分，体现为“内部异常”的概念。即便如此，两个异常很可能相关，但两者均未知会导致对方这一想法，目前还没有通用的表示方式。同样，方法可能抛出哪些异常的问题也普遍棘手。Java 曾尝试使用“受检异常”来解决这个问题——在我看来，大多不成功。有时感觉，我们（作为一个行业）在成功场景方面已经相当出色，但在错误处理方面还有很长的路要走。



`try` 语句的 `try` 块在 `try` 语句可达时可达。

`try` 语句的 `catch` 块在 `try` 语句可达时可达。

`try` 语句的 `finally` 块在 `try` 语句可达时可达。

如果以下两点均为真，则 `try` 语句的终点可达：

- `try` 块的终点可达，或至少一个 `catch` 块的终点可达。
- 如果存在 `finally` 块，则 `finally` 块的终点可达。

## 8.11 checked 和 unchecked 语句

checked 和 unchecked 语句用于控制整数类型算术运算和转换的溢出检查上下文。

```
checked-statement:
 checked  block
```

```
unchecked-statement:
 unchecked  block
```

`checked` 语句会导致块中的所有表达式在 checked 上下文中求值。`unchecked` 语句会导致块中的所有表达式在 unchecked 上下文中求值。

`checked` 和 `unchecked` 语句与 `checked` 和 `unchecked` 运算符（§7.6.12）完全等价，区别在于它们作用于块而非表达式。

## 8.12 lock 语句

`lock` 语句为给定对象获取互斥锁，执行一条语句，然后释放锁。

```
lock-statement:
 lock ( expression ) embedded-statement
```

`lock` 语句的表达式必须表示已知为 `reference-type` 的类型的值。`lock` 语句的表达式永远不会执行隐式装箱转换（§6.1.7），因此如果表达式表示值类型的值，则是编译时错误。

形式为

```
lock (x) ...
```

的 lock 语句，其中 x 是引用类型的表达式，与以下内容精确等价

```
bool __lockWasTaken = false;
try {
    System.Threading.Monitor.Enter(x, __lockWasTaken);
    ...
}
finally {
    if (__lockWasTaken)System.Threading.Monitor.Exit(x);
}
```

区别在于 x 只求值一次。

> > BILL WAGNER lock() 语句提供了额外的编译器检查，以防止尝试锁定值类型。

在持有互斥锁期间，同一执行线程中运行的代码也可以获取并释放锁。但是，其他线程中运行的代码在锁释放前被阻止获取锁。

不建议锁定 System.Type 对象以同步对静态数据的访问。其他代码可能会对同一类型进行锁定，这可能导致死锁。更好的方法是通过锁定私有静态对象来同步对静态数据的访问。例如：

```
class Cache
{
    private static readonly object synchronizationObject = new object();

    public static void Add(object x) {
        lock (Cache.synchronizationObject) {
            ...
        }
    }

    public static void Remove(object x) {
        lock (Cache.synchronizationObject) {
            ...
        }
    }
}
```

![](img/1951d9c1189743fdeb88db2cbfdf4aef_460_0.png)

> JOSEPH ALBAHARI 一个良好的策略是：在编写面向公众的库时，从一开始就使静态函数线程安全（通常是在函数内部实现锁定，如本示例所示）。对于使用者来说，在调用静态方法或属性时加锁要困难得多（甚至不可能），因为他们不知道函数是从哪些其他位置被调用的。

## 8.13 using 语句

using 语句获取一个或多个资源，执行一条语句，然后释放资源。

> ERIC LIPPERT 正如规范在此明确指出的，using 语句的目的是确保资源的获取和及时释放。通常，这将包括操作系统中的某些非托管资源，例如文件句柄。尽快停止使用资源是礼貌的；当你使用完该文件后，其他程序可能想要读取它。我不建议使用 using 语句来强制执行程序不变量。例如，有时会看到这样的代码：
> using(new TemporarilyStopReportingErrors()) AttemptSomething();
> 这里 TemporarilyStopReportingErrors 是一种类型，其构造函数作为副作用关闭错误报告，而其释放方法将其重新打开。我认为这种（不幸地普遍存在）做法是对 using 语句的滥用；程序副作用不是资源，在构造函数和释放器中引起全局副作用似乎是个坏主意。我会改用 try-finally 构造来编写此代码。

```
using-statement:
    using ( resource-acquisition ) embedded-statement
resource-acquisition:
    local-variable-declaration
    expression
```

资源是实现 System.IDisposable 的类或结构体，后者包含一个名为 Dispose 的无参数方法。使用资源的代码可以调用 Dispose 来指示资源不再需要。如果未调用 Dispose，则自动释放最终会作为垃圾回收的结果发生。

> > **JOSEPH ALBAHARI** 调用 Dispose 绝不会以任何方式影响垃圾回收：当且仅当没有其他对象引用它时，对象才有资格进行自动垃圾回收。同样，垃圾回收不会影响释放。除非你编写一个显式进行此调用的终结器（析构函数），否则垃圾回收器不会调用 Dispose。
> 在 Dispose 方法中最常见的两项操作是释放非托管资源以及对其他引用或“拥有”的对象调用 Dispose。也可以在终结器中释放非托管资源，但此类操作意味着要等待不确定的时间才能让垃圾回收器触发。这就是 IDisposable 存在的原因。

如果 *资源获取* 的形式是 *局部变量声明*，则 *局部变量声明* 的类型必须是 `dynamic` 或可以隐式转换为 `System.IDisposable` 的类型。如果 *资源获取* 的形式是 *表达式*，则此表达式必须可以隐式转换为 `System.IDisposable`。

在 *资源获取* 中声明的局部变量是只读的，并且必须包含初始化器。如果嵌入语句尝试修改这些局部变量（通过赋值或 `++` 和 `--` 运算符）、获取它们的地址，或将它们作为 `ref` 或 `out` 参数传递，则会发生编译时错误。

using 语句被翻译为三部分：获取、使用和释放。资源的使用被隐式包含在带有 finally 子句的 try 语句中。此 finally 子句释放资源。如果获取了 null 资源，则不会调用 Dispose，也不会抛出异常。如果资源的类型是 `dynamic`，则在获取期间通过隐式动态转换（§6.1.8）将其动态转换为 `IDisposable`，以确保在使用和释放发生之前转换成功。

形式为

```
using (ResourceType resource = expression) statement
```

的 using 语句对应于三种可能的展开之一。当 ResourceType 是非可空值类型时，展开为

```
{
    ResourceType resource = expression;
    try {
        statement;
    }
    finally {
        ((IDisposable)resource).Dispose();
    }
}
```

否则，当 ResourceType 是可空值类型或 dynamic 以外的引用类型时，展开为

```
{
    ResourceType resource = expression;
    try {
        statement;
    }
    finally {
        if (resource != null) ((IDisposable)resource).Dispose();
    }
}
```

否则，当 ResourceType 是 dynamic 时，展开为

```
{
    ResourceType resource = expression;
    IDisposable d = (IDisposable)resource;
    try {
        statement;
    }
    finally {
        if (d != null) d.Dispose();
    }
}
```

在任一展开中，资源变量在嵌入语句中是只读的，且 d 变量对嵌入语句不可访问且不可见。

> > **PETER SESTOFT** 由于上述规则，using 语句也可以（滥）用于以如下样式声明只读局部变量：
> >
> > using (MyClass v = ...)
> > using (MyStruct s = ...) {
> >     ...
> > }
> >
> > 事实上，这是在 C# 中声明不可变局部变量的唯一方法，但这种方式既丑陋又奇怪。而且，它仅适用于实现 IDisposable 接口的 MyClass 和 MyStruct 等类型，而不适用于 int 和 string 等类型。从语言设计的角度来看，也许令人困惑的是：与结构体类型的只读字段（§10.5.2 和 §7.6.4）不同，结构体类型 MyStruct 的不可变资源变量 s 被视为变量而非值。因此，方法调用 s.SetX() 作用于存储在 s 中的结构体，而不是其副本。总的来说，这种行为表明 C# 中存在声明不可变局部变量和参数的机制，但不幸的是，它并未以可用的形式存在。




实现被允许以不同的方式实现给定的 using 语句——例如，出于性能考虑——只要行为与上述展开一致。

形式如下的 using 语句

```
using (expression) statement
```

具有相同的三种可能展开，但在这种情况下，ResourceType 隐式为表达式的编译时类型，且资源变量在嵌入语句中不可访问，也对其不可见。

> **JON SKEET** 我通常坚持在所有内容周围使用大括号——这种偏好通常也适用于 using 语句。但是，如果你获取不同类型的多个资源（需要多个 using 语句），你可以只用一组大括号将它们嵌套：
> 
> using (TextWriter output = File.CreateText("log.txt"))
> using (TextReader input = File.OpenText("log.txt")) {
>     // Copy contents from one to the other
> }
> 
> 这可以大幅减少所需的缩进层级，使代码更易读。

当资源获取采用局部变量声明的形式时，可以获取给定类型的多个资源。形式如下的 using 语句

```
using (ResourceType r1 = e1, r2 = e2, ..., rN = eN) statement
```

精确等价于一系列嵌套的 using 语句：

```
using (ResourceType r1 = e1)
    using (ResourceType r2 = e2)
        ...
        using (ResourceType rN = eN)
            statement
```

下面的示例创建一个名为 log.txt 的文件，并向文件写入两行文本。然后示例打开同一文件进行读取，并将包含的文本行复制到控制台。

```
using System;
using System.IO;
```

```csharp
class Test
{
    static void Main() {
        using (TextWriter w = File.CreateText("log.txt")) {
            w.WriteLine("This is line one");
            w.WriteLine("This is line two");
        }

        using (TextReader r = File.OpenText("log.txt")) {
            string s;
            while ((s = r.ReadLine()) != null) {
                Console.WriteLine(s);
            }
        }
    }
}
```

由于 TextWriter 和 TextReader 类实现了 IDisposable 接口，示例可以使用 using 语句来确保在写入或读取操作后正确关闭底层文件。

> > **CHRIS SELLS** 你几乎应该始终将实现 IDisposable 的任何获取资源包装在 using 块中（除非你在方法调用之间保留该对象）。尽管 .NET 垃圾回收器在释放内存资源方面做得很好，但所有其他资源都由你管理。同样，编译器在生成正确的处置代码方面也做得很好，但前提是你将资源分配包装在 using 块中。

## 8.14 yield 语句

> > **BILL WAGNER** yield return 和 yield break 语句似乎是 C# 语言中最不被重视的两个语句。每当你编写处理数据序列的算法时，它们都非常有用。生成序列、筛选序列、组合序列以及其他算法都是使用这些语句构建的。事实上，大部分 LINQ to Objects 都是使用 yield 语句构建的。如果你还不熟悉这些技术，你应该花时间将这项技术作为日常开发实践的一部分。

> > CHRIS SELLS 我同意 Bill 的看法。直到我看到有人像下面这样编写代码，我才意识到 `yield return` 有多有用：
> >
> > ```csharp
> > IEnumerable<int> GetSomeNumbers() {
> >     yield return 1;
> >     yield return 2;
> >     yield return 3;
> > }
> > ```
> >
> > 如果你能理解这一点以及编译器为你做了什么来实现这一点，你会发现自己会更频繁地使用这个特性。

yield 语句用于迭代器块（§8.2）中，向迭代器的枚举器对象（§10.14.4）或可枚举对象（§10.14.5）产生一个值，或指示迭代结束。

```
yield-statement:
    yield return expression ;
    yield break ;
```

请注意，`yield` 不是保留字；它仅在紧跟在 `return` 或 `break` 关键字之前时才具有特殊含义。在其他上下文中，`yield` 可以用作标识符。

yield 语句出现的位置有多种限制，如下列表所示：

- yield 语句（任一形式）出现在方法体、运算符体或访问器体之外是编译时错误。
- yield 语句（任一形式）出现在匿名函数内部是编译时错误。
- yield 语句（任一形式）出现在 try 语句的 finally 子句中是编译时错误。
- yield return 语句出现在包含任何 catch 子句的 try 语句中的任何位置都是编译时错误。

下面的示例展示了 yield 语句的一些有效和无效用法。

```
delegate IEnumerable<int> D();
IEnumerable<int> GetEnumerator() {
    try {
        yield return 1; // Okay
        yield break; // Okay
    }
}
```

```
finally {
    yield return 2; // Error: yield in finally
    yield break;    // Error: yield in finally
}
try {
    yield return 3; // Error: yield return in try...catch
    yield break;    // Okay
}
catch {
    yield return 4; // Error: yield return in try...catch
    yield break;    // Okay
}
D d = delegate {
    yield return 5; // Error: yield in an anonymous function
};
}
int MyMethod() {    // Error: wrong return type for an
    yield return 1; // iterator block
}
```

必须存在从 yield return 语句中表达式的类型到迭代器的 yield 类型（§10.14.3）的隐式转换（§6.1）。

yield return 语句的执行过程如下：

- 计算语句中给定的表达式，将其隐式转换为 yield 类型，并赋值给枚举器对象的 Current 属性。
- 暂停迭代器块的执行。如果 yield return 语句位于一个或多个 try 块内，则此时不会执行关联的 finally 块。
- 枚举器对象的 MoveNext 方法向其调用者返回 true，指示枚举器对象已成功移动到下一项。

对枚举器对象 MoveNext 方法的下一次调用将从上次暂停的位置恢复迭代器块的执行。

yield break 语句的执行过程如下：

- 如果 yield break 语句被一个或多个带有关联 finally 块的 try 块包围，控制权最初转移到最内层 try 语句的 finally 块。当且仅当控制到达 finally 块的终点时，控制权转移到下一个外层 try 语句的 finally 块。此过程重复，直到所有外层 try 语句的 finally 块都已执行。
- 控制权返回给迭代器块的调用者。这可能是枚举器对象的 MoveNext 方法或 Dispose 方法。

# 8. 语句

由于 `yield` break 语句无条件地将控制权转移到其他位置，`yield` break 语句的终点永远不可达。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_469_0.png)

**CHRIS SELLS**

我有时会忘记 `yield` return 与 return 不同，因为 `yield` return 之后的代码可以被执行。例如，这里第一个 return 之后的代码永远不会被执行：

```
int F() {
    return 1;
    return 2; // Can never be executed
}
```

相比之下，这里第一个 `yield` return 之后的代码可以被执行：

```
IEnumerable<int> F() {
    yield return 1;
    yield return 2; // Can be executed
}
```

这常常在 if 语句中让我吃亏：

```
IEnumerable<int> F() {
    if(...) { yield return 1; } // I mean this to be the only
                                // thing returned
    yield return 2;             // Oops!
}
```

在这些情况下，记住 `yield` return 不像 return 那样是“最终”的，这很有帮助。

![](img/1951d9c1189743fdeb88db2cbfdf4aef_469_1.png)

**CHRISTIAN NAGEL**

自 C# 1.0 起，使用迭代器（`foreach` 语句）就很容易了。自 C# 2.0 起，创建迭代器（`yield` 语句）也很容易了。




# 9. 命名空间

C# 程序使用命名空间进行组织。命名空间既用作程序的“内部”组织系统，也用作“外部”组织系统——一种向其他程序公开程序元素的方式。

提供了 using 指令（§9.4）以便于使用命名空间。

> ■ 比尔·瓦格纳 阅读此内容时请记住，命名空间是一种逻辑组织：多个命名空间可以，并且通常确实出现在一个程序集中，而单个命名空间可以在许多不同的程序集中声明。

## 9.1 编译单元

编译单元定义源文件的总体结构。编译单元由零个或多个 using 指令、随后是零个或多个全局特性、随后是零个或多个命名空间成员声明组成。

```
compilation-unit:
    extern-alias-directives_opt using-directives_opt global-attributes_opt
    namespace-member-declarations_opt
```

C# 程序由一个或多个编译单元组成，每个编译单元包含在单独的源文件中。编译 C# 程序时，所有编译单元将一起处理。因此，编译单元可以相互依赖，可能以循环方式依赖。

> ■ 克里斯·塞尔斯 仅凭这一特性，C# 使用起来就比 C 或 C++ 容易大约十倍。

编译单元的 using 指令影响该编译单元的全局特性和命名空间成员声明，但对其他编译单元没有影响。

> **乔恩·斯凯特** 大多数时候，我都觉得我喜欢这个特性——但偶尔，当我想快速写个程序来测试几行代码时，我宁愿不必导入一堆命名空间。知道如果存在“项目级” using 指令（类似程序集引用），在另一个现实中会产生什么效果，那将很有趣。

> **埃里克·利佩特** 乔恩的观点很有道理：编写任何 C# 程序所需的“仪式感”如果程序非常短，则不成比例地大。虽然 C# 并非旨在成为一种“脚本”语言，但一行程序实际上只有一行（例如在 JScript 中）这一特性还是很不错的。

编译单元的全局特性（§17）允许为目标程序集和模块指定特性。程序集和模块充当类型的物理容器。一个程序集可以由多个物理上分离的模块组成。

程序中每个编译单元的命名空间成员声明都会向名为全局命名空间的单个声明空间贡献成员。例如：

```
File A.cs:
class A {}
```

```
File B.cs:
class B {}
```

这两个编译单元都贡献到同一个全局命名空间——在此示例中，声明了两个完全限定名为 A 和 B 的类。由于两个编译单元都贡献到同一个声明空间，如果每个编译单元都包含同名成员的声明，那将是一个错误。

### 9.2 命名空间声明

命名空间声明由关键字 namespace、随后的命名空间名称和主体组成，可选地后跟一个分号。

```
namespace-declaration:
namespace qualified-identifier namespace-body ;opt
```

```
qualified-identifier:
    identifier
    qualified-identifier . identifier
```

```
namespace-body:
    { extern-alias-directives_opt using-directives_opt namespace-member-declarations_opt }
```

命名空间声明可以作为编译单元中的顶级声明出现，也可以作为另一个命名空间声明中的成员声明出现。当命名空间声明作为编译单元中的顶级声明出现时，该命名空间成为全局命名空间的成员。当命名空间声明出现在另一个命名空间声明内部时，内部命名空间成为外部命名空间的成员。无论哪种情况，命名空间的名称在包含它的命名空间中必须是唯一的。

命名空间是隐式 public 的，命名空间声明不能包含任何访问修饰符。

在命名空间主体中，可选的 using 指令导入其他命名空间和类型的名称，允许直接引用它们，而无需通过限定名称。可选的命名空间成员声明向命名空间的声明空间贡献成员。请注意，所有 using 指令必须出现在任何成员声明之前。

命名空间声明的 qualified-identifier 可以是单个标识符，也可以是由 "." 标记分隔的一组标识符。后一种形式允许程序在不在词法上嵌套多个命名空间声明的情况下定义嵌套命名空间。例如，

```
namespace N1.N2
{
    class A {}
    class B {}
}
```

在语义上等同于

```
namespace N1
{
    namespace N2
    {
        class A {}
        class B {}
    }
}
```

命名空间是开放式的，两个具有相同完全限定名的命名空间声明会贡献到同一个声明空间（§3.3）。在示例中

```
namespace N1.N2
{
    class A { }
}
namespace N1.N2
{
    class B { }
}
```

这两个命名空间声明贡献到同一个声明空间——在此示例中，声明了两个完全限定名为 N1.N2.A 和 N1.N2.B 的类。由于两个声明贡献到同一个声明空间，如果每个声明都包含同名成员的声明，那将是一个错误。

### 9.3 外部别名

extern-alias 指令引入一个作为命名空间别名的标识符。被别名命名空间的规范位于程序源代码之外，并且也适用于被别名命名空间的嵌套命名空间。

```
extern-aliases-directives:
extern-alias-directive
extern-aliases-directive extern-alias-directive

extern-alias-directive:
extern alias identifier ;
```

extern-alias 指令的作用域扩展到其直接包含的编译单元或命名空间主体的 using 指令、全局特性和命名空间成员声明。

在包含 extern-alias 指令的编译单元或命名空间主体中，可以使用 extern-alias 指令引入的标识符来引用被别名的命名空间。如果标识符是单词 global，则是编译时错误。

extern-alias 指令使别名在特定的编译单元或命名空间主体中可用，但它不会向底层声明空间贡献任何新成员。换句话说，extern-alias 指令不是传递的，而仅影响其出现所在的编译单元或命名空间主体。

以下程序声明并使用两个外部别名 X 和 Y，每个别名都代表不同命名空间层次结构的根：

```
extern alias X;
extern alias Y;

class Test
{
    X::N.A a;
    X::N.B b1;
    Y::N.B b2;
    Y::N.C c;
}
```

该程序声明了外部别名 X 和 Y 的存在，但别名的实际定义位于程序之外。现在可以引用同名的 N.B 类，作为 X.N.B 和 Y.N.B，或者使用命名空间别名限定符 X::N.B 和 Y::N.B。如果程序声明了没有外部定义的外部别名，则会发生错误。

### 9.4 Using 指令

Using 指令有助于使用在其他命名空间中定义的命名空间和类型。Using 指令影响 namespace-or-type-names（§3.8）和 simple-names（§7.6.2）的名称解析过程，但与声明不同，using 指令不会向其使用所在的编译单元或命名空间的底层声明空间贡献新成员。

```
using-directives:
    using-directive
    using-directives using-directive
```

```
using-directive:
    using-alias-directive
    using-namespace-directive
```

using-alias 指令（§9.4.1）为命名空间或类型引入别名。

using-namespace 指令（§9.4.2）导入命名空间的类型成员。

using 指令的作用域扩展到其直接包含的编译单元或命名空间主体的命名空间成员声明。using 指令的作用域特别不包括其同级 using 指令。因此，同级 using 指令互不影响，它们编写的顺序无关紧要。




### 9.4.1 Using Alias Directives

### 9.4.1 使用别名指令

A using-alias-directive introduces an identifier that serves as an alias for a namespace or type within the immediately enclosing compilation unit or namespace body.

using-alias-指令引入一个标识符，该标识符充当紧密包含的编译单元或命名空间体中命名空间或类型的别名。

```
using-alias-directive:
using identifier = namespace-or-type-name ;
```

Within member declarations in a compilation unit or namespace body that contains a using-alias-directive, the identifier introduced by the using-alias-directive can be used to reference the given namespace or type. For example:

在包含 using-alias-指令的编译单元或命名空间体的成员声明中，可以使用 using-alias-指令引入的标识符来引用给定的命名空间或类型。例如：

```
namespace N1.N2
{
    class A { }
}
namespace N3
{
    using A = N1.N2.A;
    class B : A { }
}
```

In this example, within the member declarations in the N3 namespace, A is an alias for N1.N2.A, and thus class N3.B derives from class N1.N2.A. The same effect can be obtained by creating an alias R for N1.N2 and then referencing R.A:

在此示例中，在 N3 命名空间的成员声明中，A 是 N1.N2.A 的别名，因此类 N3.B 派生自类 N1.N2.A。通过为 N1.N2 创建别名 R 然后引用 R.A，可以获得相同的效果：

```
namespace N3
{
    using R = N1.N2;
    class B : R.A { }
}
```

The identifier of a using-alias-directive must be unique within the declaration space of the compilation unit or namespace that immediately contains the using-alias-directive. For example:

using-alias-指令的标识符必须在紧密包含 using-alias-指令的编译单元或命名空间的声明空间中唯一。例如：

```
namespace N3
{
    class A { }
}
namespace N3
{
    using A = N1.N2.A; // Error: A already exists
}
```

In this example, N3 already contains a member A, so it is a compile-time error for a using-alias-directive to use that identifier. Likewise, it is a compile-time error for two or more using-alias-directives in the same compilation unit or namespace body to declare aliases by the same name.

在此示例中，N3 已经包含一个名为 A 的成员，因此 using-alias-指令使用该标识符会导致编译时错误。同样，在同一编译单元或命名空间体中，两个或多个 using-alias-指令声明同名别名也会导致编译时错误。

A using-alias-directive makes an alias available within a particular compilation unit or namespace body, but it does not contribute any new members to the underlying declaration space. In other words, a using-alias-directive is not transitive, but rather affects only the compilation unit or namespace body in which it occurs. In the example

using-alias-指令使别名在特定编译单元或命名空间体中可用，但它不会向底层声明空间添加任何新成员。换句话说，using-alias-指令不具有传递性，而仅影响其出现所在的编译单元或命名空间体。在示例中

```
namespace N3
{
    using R = N1.N2;
}
```

```
namespace N3
{
    class B : R.A { }    // Error: R unknown
}
```

the scope of the using-alias-directive that introduces R extends only to member declarations in the namespace body in which it is contained, so R is unknown in the second namespace declaration. However, placing the using-alias-directive in the containing compilation unit causes the aliases to become available within both namespace declarations:

引入 R 的 using-alias-指令的作用域仅扩展到其所在命名空间体的成员声明，因此 R 在第二个命名空间声明中未知。但是，将 using-alias-指令放在包含的编译单元中会使别名在两个命名空间声明中均可用：

```
using R = N1.N2;

namespace N3
{
    class B : R.A { }
}

namespace N3
{
    class C : R.A { }
}
```

Just like regular members, names introduced by using-alias-directives are hidden by similarly named members in nested scopes. In the example

与常规成员一样，using-alias-指令引入的名称会被嵌套作用域中同名成员隐藏。在示例中

```
using R = N1.N2;

namespace N3
{
    class R { }

    class B : R.A { }    // Error: R has no member A
}
```

the reference to R.A in the declaration of B causes a compile-time error because R refers to N3.R, not N1.N2.

在 B 的声明中引用 R.A 会导致编译时错误，因为 R 指的是 N3.R，而不是 N1.N2。

The order in which using-alias-directives are written has no significance, and resolution of the namespace-or-type-name referenced by a using-alias-directive is not affected by the using-alias-directive itself or by other using-directives in the immediately containing compilation unit or namespace body. In other words, the namespace-or-type-name of a using-alias-directive is resolved as if the immediately containing compilation unit or namespace body had no using-directives. A using-alias-directive may, however, be affected by extern-alias-directives in the immediately containing compilation unit or namespace body. In the example

using-alias-指令的编写顺序无关紧要，using-alias-指令引用的命名空间或类型名称的解析不受 using-alias-指令本身或紧密包含的编译单元或命名空间体中其他 using-指令的影响。换句话说，using-alias-指令的命名空间或类型名称的解析，就好像紧密包含的编译单元或命名空间体没有 using-指令一样。但是，using-alias-指令可能受紧密包含的编译单元或命名空间体中 extern-alias-指令的影响。在示例中

```
namespace N1.N2 {
    namespace N3
    {
        extern alias E;
        using R1 = E.N;     // Okay
        using R2 = N1;      // Okay
        using R3 = N1.N2;   // Okay
        using R4 = R2.N2;   // Error: R2 unknown
    }
}
```

the last using-alias-directive results in a compile-time error because it is not affected by the first using-alias-directive. The first using-alias-directive does not result in an error since the scope of the extern alias E includes the using-alias-directive.

最后一个 using-alias-指令会导致编译时错误，因为它不受第一个 using-alias-指令的影响。第一个 using-alias-指令不会导致错误，因为外部别名 E 的作用域包括 using-alias-指令。

A using-alias-directive can create an alias for any namespace or type, including the namespace within which it appears and any namespace or type nested within that namespace.

using-alias-指令可以为任何命名空间或类型创建别名，包括其出现所在的命名空间以及该命名空间中嵌套的任何命名空间或类型。

Accessing a namespace or type through an alias yields exactly the same result as accessing that namespace or type through its declared name. For example, given

通过别名访问命名空间或类型产生的结果与通过其声明名称访问该命名空间或类型完全相同。例如，给定

```
namespace N1.N2
{
    class A { }
}
namespace N3
{
    using R1 = N1;
    using R2 = N1.N2;

    class B
    {
        N1.N2.A a;     // Refers to N1.N2.A
        R1.N2.A b;     // Refers to N1.N2.A
        R2.A c;        // Refers to N1.N2.A
    }
}
```

the names N1.N2.A, R1.N2.A, and R2.A are equivalent and all refer to the class whose fully qualified name is N1.N2.A.

名称 N1.N2.A、R1.N2.A 和 R2.A 等效，都引用完全限定名为 N1.N2.A 的类。

Using aliases can name a closed constructed type, but cannot name an unbound generic type declaration without supplying type arguments. For example:

使用别名可以命名封闭构造类型，但不能在不提供类型参数的情况下命名无界泛型类型声明。例如：

```
namespace N1
{
    class A<T>
    {
        class B {}
    }
}

namespace N2
{
    using W = N1.A;        // Error: cannot name unbound generic type
    using X = N1.A.B;      // Error, cannot name unbound generic type
    using Y = N1.A<int>;   // Okay: can name closed constructed type
    using Z<T> = N1.A<T>;  // Error: using alias cannot have type parameters
}
```

### 9.4.2 Using Namespace Directives

### 9.4.2 使用命名空间指令

A using-namespace-directive imports the types contained in a namespace into the immediately enclosing compilation unit or namespace body, enabling the identifier of each type to be used without qualification.

using-namespace-指令将命名空间中包含的类型导入紧密包含的编译单元或命名空间体，从而使每种类型的标识符可以在不加限定的情况下使用。

```
using-namespace-directive:
    using namespace-name ;
```

Within member declarations in a compilation unit or namespace body that contains a using-namespace-directive, the types contained in the given namespace can be referenced directly. For example:

在包含 using-namespace-指令的编译单元或命名空间体的成员声明中，可以直接引用给定命名空间中包含的类型。例如：

```
namespace N1.N2
{
    class A {}
}

namespace N3
{
    using N1.N2;

    class B : A {}
}
```

In this example, within the member declarations in the N3 namespace, the type members of N1.N2 are directly available, and thus class N3.B derives from class N1.N2.A.

在此示例中，在 N3 命名空间的成员声明中，N1.N2 的类型成员可直接使用，因此类 N3.B 派生自类 N1.N2.A。

A using-namespace-directive imports the types contained in the given namespace, but specifically does not import nested namespaces. In the example

using-namespace-指令导入给定命名空间中包含的类型，但明确不导入嵌套命名空间。在示例中

```
namespace N1.N2
{
    class A { }
}
namespace N3
{
    using N1;
    class B : N2.A { } // Error: N2 unknown
}
```

the using-namespace-directive imports the types contained in N1, but not the namespaces nested in N1. Thus the reference to N2.A in the declaration of B results in a compile-time error because no members named N2 are in scope.

using-namespace-指令导入 N1 中包含的类型，但不导入 N1 中嵌套的命名空间。因此，在 B 的声明中引用 N2.A 会导致编译时错误，因为作用域中没有名为 N2 的成员。

Unlike a using-alias-directive, a using-namespace-directive may import types whose identifiers are already defined within the enclosing compilation unit or namespace body. In effect, names imported by a using-namespace-directive are hidden by similarly named members in the enclosing compilation unit or namespace body. For example:

与 using-alias-指令不同，using-namespace-指令可以导入其标识符已在包含的编译单元或命名空间体中定义的类型。实际上，using-namespace-指令导入的名称会被包含的编译单元或命名空间体中同名成员隐藏。例如：

```
namespace N1.N2
{
    class A { }
    class B { }
}
namespace N3
{
    using N1.N2;
    class A { }
}
```

Here, within the member declarations in the N3 namespace, A refers to N3.A rather than N1.N2.A.

在此处，在 N3 命名空间的成员声明中，A 指的是 N3.A，而不是 N1.N2.A。

When more than one namespace imported by using-namespace-directives in the same compilation unit or namespace body contain types by the same name, references to that name are considered ambiguous. In the example

当同一编译单元或命名空间体中 using-namespace-指令导入的多个命名空间包含同名类型时，对该名称的引用被视为歧义。在示例中

```
namespace N1
{
    class A { }
}
namespace N2
{
    class A { }
}
namespace N3
{
    using N1;
    using N2;
    class B : A { }        // Error: A is ambiguous
}
```

both N1 and N2 contain a member A, and because N3 imports both, referencing A in N3 is a compile-time error. In this situation, the conflict can be resolved either through qualification of references to A or by introducing a using-alias-directive that picks a particular A. For example:

N1 和 N2 都包含一个名为 A 的成员，并且因为 N3 导入了两者，所以在 N3 中引用 A 是编译时错误。在这种情况下，可以通过对 A 的引用进行限定，或引入选择特定 A 的 using-alias-指令来解决冲突。例如：

```
namespace N3
{
    using N1;
    using N2;
    using A = N1.A;
    class B : A { }        // A means N1.A
}
```

Like a using-alias-directive, a using-namespace-directive does not contribute any new members to the underlying declaration space of the compilation unit or namespace, but rather affects only the compilation unit or namespace body in which it appears.

与 using-alias-指令一样，using-namespace-指令不会向编译单元或命名空间的底层声明空间添加任何新成员，而仅影响其出现所在的编译单元或命名空间体。

The namespace-name referenced by a using-namespace-directive is resolved in the same way as the namespace-or-type-name referenced by a using-alias-directive. Thus using-namespace-directives in the same compilation unit or namespace body do not affect one another and can be written in any order.

using-namespace-指令引用的命名空间名称的解析方式与 using-alias-指令引用的命名空间或类型名称相同。因此，同一编译单元或命名空间体中的 using-namespace-指令互不影响，可以按任何顺序编写。

## 9.5 Namespace Members

## 9.5 命名空间成员

A namespace-member-declaration is either a namespace-declaration (§9.2) or a type-declaration (§9.6).

命名空间成员声明是命名空间声明（§9.2）或类型声明（§9.6）。

- namespace-member-declarations:
  - namespace-member-declaration
  - namespace-member-declarations namespace-member-declaration

- namespace-member-declaration:
  - namespace-declaration
  - type-declaration



编译单元或命名空间主体可以包含命名空间成员声明，此类声明向包含的编译单元或命名空间主体的基础声明空间贡献新成员。

## 9.6 类型声明

类型声明是类声明（§10.1）、结构声明（§11.1）、接口声明（§13.1）、枚举声明（§14.1）或委托声明（§15.1）。

```
type-declaration:
    class-declaration
    struct-declaration
    interface-declaration
    enum-declaration
    delegate-declaration
```

类型声明可以作为编译单元中的顶级声明出现，也可以作为命名空间、类或结构中的成员声明出现。

当类型 T 的类型声明作为编译单元中的顶级声明出现时，新声明类型的完全限定名简单为 T。当类型 T 的类型声明出现在命名空间、类或结构内时，新声明类型的完全限定名为 N.T，其中 N 是包含的命名空间、类或结构的完全限定名。

在类或结构内声明的类型称为嵌套类型（§10.3.8）。

类型声明允许的访问修饰符和默认访问权限取决于声明发生的上下文（§3.5.1）：

- 在编译单元或命名空间中声明的类型可以具有 public 或 internal 访问权限。默认是 internal 访问权限。
- 在类中声明的类型可以具有 public、protected internal、protected、internal 或 private 访问权限。默认是 private 访问权限。
- 在结构中声明的类型可以具有 public、internal 或 private 访问权限。默认是 private 访问权限。

## 9.7 命名空间别名限定符

命名空间别名限定符 :: 使得可以保证类型名称查找不受新类型和成员引入的影响。命名空间别名限定符始终出现在两个标识符之间，分别称为左侧标识符和右侧标识符。与常规 . 限定符不同，:: 限定符的左侧标识符仅作为 extern 或 using 别名进行查找。

限定别名成员定义如下：

```
qualified-alias-member:
identifier :: identifier type-argument-list_opt
```

限定别名成员可用作命名空间或类型名称（§3.8），也可用作成员访问（§7.6.4）中的左操作数。

限定别名成员有以下两种形式之一：

- N: I<A1, ..., Ak>，其中 N 和 I 表示标识符，<A1, ..., Ak> 是类型参数列表。（K 始终至少为一。）
- N: I，其中 N 和 I 表示标识符。（在这种情况下，K 被视为零。）

使用此表示法，限定别名成员的含义确定如下：

- 如果 N 是标识符 global，则在全局命名空间中搜索 I：
  - 如果全局命名空间包含名为 I 的命名空间且 K 为零，则限定别名成员引用该命名空间。
  - 否则，如果全局命名空间包含名为 I 的非泛型类型且 K 为零，则限定别名成员引用该类型。
  - 否则，如果全局命名空间包含具有 K 个类型参数的名为 I 的类型，则限定别名成员引用使用给定类型参数构造的该类型。
  - 否则，限定别名成员未定义，并发生编译时错误。
- 否则，从紧紧包含限定别名成员的命名空间声明（§9.2）（如果有）开始，继续是每个封闭的命名空间声明（如果有），并以包含限定别名成员的编译单元结束，将评估以下步骤，直到找到实体：
  - 如果命名空间声明或编译单元包含将 N 与类型关联的 using-alias-directive，则限定别名成员未定义，并发生编译时错误。
  - 否则，如果命名空间声明或编译单元包含将 N 与命名空间关联的 extern-alias-directive 或 using-alias-directive，则：
    - 如果与 N 关联的命名空间包含名为 I 的命名空间且 K 为零，则限定别名成员引用该命名空间。
    - 否则，如果与 N 关联的命名空间包含名为 I 的非泛型类型且 K 为零，则限定别名成员引用该类型。
    - 否则，如果与 N 关联的命名空间包含具有 K 个类型参数的名为 I 的类型，则限定别名成员引用使用给定类型参数构造的该类型。
    - 否则，限定别名成员未定义，并发生编译时错误。
  - 否则，限定别名成员未定义，并发生编译时错误。

请注意，使用引用类型的别名与命名空间别名限定符一起使用会导致编译时错误。另请注意，如果标识符 N 是 global，则在全局命名空间中执行查找，即使存在将 global 与类型或命名空间关联的 using 别名。

### 9.7.1 别名的唯一性

每个编译单元和命名空间主体都有用于 extern 别名和 using 别名的独立声明空间。因此，虽然紧紧包含的编译单元或命名空间主体中声明的 extern 别名和 using 别名的名称在 extern 别名和 using 别名集合中必须是唯一的，但只要别名仅与 :: 限定符一起使用，别名就可以与类型或命名空间具有相同的名称。

在示例中

```
namespace N
{
    public class A { }
    public class B { }
}

namespace N
{
    using A = System.IO;
    class X
    {
        A.Stream s1;            // Error: A is ambiguous
        A::Stream s2;           // Okay
    }
}
```

名称 A 在第二个命名空间主体中有两种可能的含义，因为类 A 和 using 别名 A 都在作用域内。出于此原因，在限定名称 A.Stream 中使用 A 是歧义的，并会导致发生编译时错误。但是，使用 :: 限定符的 A 不是错误，因为 A 仅作为命名空间别名进行查找。

# 10. 类

类是一种数据结构，可以包含数据成员（常量和字段）、函数成员（方法、属性、事件、索引器、运算符、实例构造函数、析构函数和静态构造函数）以及嵌套类型。类类型支持继承，这是一种机制，派生类可以通过该机制扩展和特化基类。

## 10.1 类声明

类声明是声明新类的类型声明（§9.6）。

```
class-declaration:
    attributes_opt class-modifiers_opt partial_opt class identifier type-parameter-list_opt
    class-base_opt type-parameter-constraints-clauses_opt class-body_opt ;_opt
```

类声明由可选的属性集（§17）组成，后跟可选的类修饰符集（§10.1.1），后跟可选的 partial 修饰符，后跟关键字 class 和命名类的标识符，后跟可选的类型参数列表（§10.1.3），后跟可选的类基规范（§10.1.4），后跟可选的类型参数约束子句集（§10.1.5），后跟类主体（§10.1.6），可选地后跟分号。

类声明不能提供类型参数约束子句，除非它也提供类型参数列表。

提供类型参数列表的类声明是泛型类声明。此外，任何嵌套在泛型类声明或泛型结构声明内的类本身也是泛型类声明，因为必须为包含类型提供类型参数才能创建构造类型。

### 10.1.1 类修饰符

类声明可以可选地包含一系列类修饰符：

```
class-modifiers:
    class-modifier
    class-modifiers class-modifier
```

```
class-modifier:

new
public
protected
internal
private
abstract
sealed
static
```

在类声明中，同一修饰符多次出现是编译时错误。

new 修饰符允许用于嵌套类。它指定该类隐藏同名的继承成员，如 §10.3.4 中所述。在不是嵌套类声明的类声明上出现 new 修饰符是编译时错误。

public、protected、internal 和 private 修饰符控制类的可访问性。根据类声明发生的上下文，其中一些修饰符可能不被允许（§3.5.1）。

abstract、sealed 和 static 修饰符将在以下部分中讨论。

### 10.1.1.1 抽象类

abstract 修饰符用于指示类是不完整的，并且仅打算用作基类。抽象类与非抽象类的区别如下：

- 抽象类不能直接实例化，在抽象类上使用 new 运算符是编译时错误。虽然可以拥有编译时类型为抽象的变量和值，但此类变量和值必然为 null 或包含对从抽象类型派生的非抽象类实例的引用。
- 抽象类可以（但不需要）包含抽象成员。
- 抽象类不能被密封。

当非抽象类从抽象类派生时，非抽象类必须包含所有继承抽象成员的实际实现，从而重写这些抽象成员。在示例中

```
abstract class A
{
public abstract void F();
}
abstract class B: A
```



{
    public void G() {}
}
class C: B
{
    public override void F() {
        // Actual implementation of F
    }
}

抽象类 A 引入了一个抽象方法 F。类 B 引入了一个额外的方法 G，但由于它没有提供 F 的实现，B 也必须声明为抽象类。类 C 重写了 F 并提供了实际实现。由于 C 中没有抽象成员，C 可以是非抽象的（但不是必须的）。

### 10. Classes

### 10. 类

### 10.1.1.2 Sealed Classes

### 10.1.1.2 密封类

The sealed modifier is used to prevent derivation from a class. A compile-time error occurs if a sealed class is specified as the base class of another class.

密封修饰符用于防止从类进行派生。如果将密封类指定为另一个类的基类，则会发生编译时错误。

A sealed class cannot also be an abstract class.

密封类也不能是抽象类。

The sealed modifier is primarily used to prevent unintended derivation, but it also enables certain runtime optimizations. In particular, because a sealed class is known to never have any derived classes, it is possible to transform virtual function member invocations on sealed class instances into nonvirtual invocations.

密封修饰符主要用于防止意外派生，但它还能启用某些运行时优化。特别是，由于已知密封类永远不会有任何派生类，因此可以将对密封类实例的虚函数成员调用转换为非虚调用。

> **JON SKEET** The choice to make classes unsealed (but methods nonvirtual) by default has always been a hotly disputed one. I agree with the maxim “Design for inheritance or prohibit it,” but there are arguments both ways. The odd point is how powerful a default is: Even though I usually _choose_ to seal classes if I think about it, it’s all too easy to ignore the choice entirely. It obviously doesn’t affect what can be expressed, but I’m certain it affects the code that is actually produced.

> **乔恩·斯基特** 将类默认设置为非密封（但方法非虚拟）的选择一直是一个备受争议的问题。我同意“为继承设计或禁止继承”的格言，但双方都有论据。奇怪的是默认值的力量：即使我通常会在考虑时选择密封类，但完全忽略这个选择也太容易了。它显然不影响可以表达的内容，但我确信它会影响实际生成的代码。

> **JESSE LIBERTY** I will take the risk of disagreeing with Jon.
>
> It is demonstrably false that you can accurately anticipate what will be needed even months in advance. Thus good programming practice would dictate letting your design emerge, building little or nothing before it is explicitly needed, and avoiding closing off avenues you believe you’ll never need.
>
> Sealed is a minefield laid down to state, “You’ll never need to go here.” I don’t think you can know that or should presume to try.

> **杰西·利伯蒂** 我冒着与乔恩意见相左的风险。
>
> 准确预测即使是几个月后会需要什么，这显然是错误的。因此，良好的编程实践应当规定让设计自然涌现，在明确需要之前几乎不构建任何东西，并避免关闭你认为永远不需要的途径。
>
> 密封是一片雷区，用来声明“你永远不需要去这里”。我认为你无法知道这一点，也不应该自以为能尝试。

### 10.1.1.3 Static Classes

### 10.1.1.3 静态类

The static modifier is used to mark the class being declared as a static class. A static class cannot be instantiated, cannot be used as a type, and can contain only static members. Only a static class can contain declarations of extension methods (§10.6.9).

static 修饰符用于将正在声明的类标记为静态类。静态类不能被实例化，不能用作类型，并且只能包含静态成员。只有静态类可以包含扩展方法声明（§10.6.9）。

A static class declaration is subject to the following restrictions:

静态类声明受以下限制：

- A static class may not include a sealed or abstract modifier. Note, however, that since a static class cannot be instantiated or derived from, it behaves as if it was both sealed and abstract.

- 静态类不能包含 sealed 或 abstract 修饰符。但是请注意，由于静态类不能被实例化或派生，它的行为就像同时是 sealed 和 abstract 一样。

- A static class may not include a class-base specification (§10.1.4) and cannot explicitly specify a base class or a list of implemented interfaces. A static class implicitly inherits from type object.

- 静态类不能包含类基规范（§10.1.4），也不能显式指定基类或实现的接口列表。静态类隐式继承自类型 object。

- A static class can only contain static members (§10.3.7). Note that constants and nested types are classified as static members.

- 静态类只能包含静态成员（§10.3.7）。请注意，常量和嵌套类型被归类为静态成员。

- A static class cannot have members with protected or protected internal declared accessibility.

- 静态类不能具有 protected 或 protected internal 声明可访问性的成员。

It is a compile-time error to violate any of these restrictions.

违反这些限制中的任何一项都是编译时错误。

A static class has no instance constructors. It is not possible to declare an instance constructor in a static class, and no default instance constructor (§10.11.4) is provided for a static class.

静态类没有实例构造函数。在静态类中不可能声明实例构造函数，并且静态类不提供默认实例构造函数（§10.11.4）。

The members of a static class are not automatically static, and the member declarations must explicitly include a static modifier (except for constants and nested types). When a class is nested within a static outer class, the nested class is not a static class unless it explicitly includes a static modifier.

静态类的成员不会自动为静态，成员声明必须显式包含 static 修饰符（常量和嵌套类型除外）。当一个类嵌套在静态外部类中时，除非该嵌套类显式包含 static 修饰符，否则它不是静态类。

> MAREK SAFAR A sealed class with a private constructor had to be used to simulate static classes in C# 1.0. That is no longer needed, as static classes offer a more elegant way to express this intention, plus the benefit of many compiler checks for operations that are not allowed in a static context.

> 马雷克·萨法尔 在 C# 1.0 中，必须使用带有私有构造函数的密封类来模拟静态类。现在不再需要了，因为静态类提供了一种更优雅的方式来表达这一意图，并且还能获得许多编译器检查的好处，用于检查在静态上下文中不允许的操作。

### 10.1.1.3.1 Referencing Static Class Types

### 10.1.1.3.1 引用静态类类型

A namespace-or-type-name (§3.8) is permitted to reference a static class if

- The namespace-or-type-name is the T in a namespace-or-type-name of the form T.I, or

- The namespace-or-type-name is the T in a type-of-expression (§7.5.11) of the form typeof(T).

如果满足以下条件，命名空间或类型名称（§3.8）可以引用静态类：

- 该命名空间或类型名称是形式为 T.I 的命名空间或类型名称中的 T，或

- 该命名空间或类型名称是形式为 typeof(T) 的 typeof 表达式（§7.5.11）中的 T。

A primary-expression (§7.5) is permitted to reference a static class if

- The primary-expression is the E in a member-access (§7.5.4) of the form E.I.

如果满足以下条件，主表达式（§7.5）可以引用静态类：

- 该主表达式是形式为 E.I 的成员访问（§7.5.4）中的 E。

In any other context, it is a compile-time error to reference a static class. For example, it is an error for a static class to be used as a base class, a constituent type (§10.3.8) of a member, a generic type argument, or a type parameter constraint. Likewise, a static class cannot be used in an array type, a pointer type, a new expression, a cast expression, an is expression, as an expression, a sizeof expression, or a default value expression.

在任何其他上下文中，引用静态类都是编译时错误。例如，将静态类用作基类、成员的组成类型（§10.3.8）、泛型类型实参或类型形参约束都是错误。同样，静态类不能用于数组类型、指针类型、new 表达式、强制转换表达式、is 表达式、作为表达式、sizeof 表达式或默认值表达式。

### 10.1.2 partial Modifier

### 10.1.2 partial 修饰符

The partial modifier is used to indicate that this class-declaration is a partial type declaration. Multiple partial type declarations with the same name within an enclosing namespace or type declaration combine to form one type declaration, following the rules specified in §10.2.

partial 修饰符用于指示此类声明是一个部分类型声明。在封闭命名空间或类型声明中，同名的多个部分类型声明将按照 §10.2 指定的规则合并为一个类型声明。

Having the declaration of a class distributed over separate segments of program text can be useful if these segments are produced or maintained in different contexts. For instance, one part of a class declaration may be machine generated, whereas the other is authored manually. Textual separation of the two prevents updates by one from conflicting with updates by the other.

将类的声明分布在程序文本的独立段中可能很有用，如果这些段是在不同的上下文中生成或维护的。例如，类声明的一部分可能是机器生成的，而另一部分是手动编写的。两者的文本分离防止一方的更新与另一方的更新发生冲突。

> CHRIS SELLS I love partial classes' ability to split that part that's machine generated from the part that's human generated. Unfortunately, you can abuse partial classes by splitting a class across more than two files. As a reader of code, I find this practice extremely difficult to follow, and I strongly discourage it.

> 克里斯·塞尔斯 我喜欢部分类能够将机器生成的部分与手动编写的部分分开的能力。不幸的是，你可以通过将类拆分为超过两个文件来滥用部分类。作为代码读者，我发现这种做法极难跟随，并强烈不建议这样做。

### 10.1.3 Type Parameters

### 10.1.3 类型形参

A type parameter is a simple identifier that denotes a placeholder for a type argument supplied to create a constructed type. A type parameter is a formal placeholder for a type that will be supplied later. By contrast, a type argument (§4.4.1) is the actual type that is substituted for the type parameter when a constructed type is created.

类型形参是一个简单的标识符，表示用于创建构造类型的类型实参的占位符。类型形参是将来将提供的类型的正式占位符。相比之下，类型实参（§4.4.1）是在创建构造类型时替换类型形参的实际类型。

```
type-parameter-list:
 < type_parameters >

type-parameters:
 attributes_opt type_parameter
 type_parameters , attributes_opt type_parameter

type-parameter:
 identifier
```

Each type parameter in a class declaration defines a name in the declaration space (§3.3) of that class. Thus it cannot have the same name as another type parameter or a member declared in that class. A type parameter also cannot have the same name as the type itself.

类声明中的每个类型形参在该类的声明空间（§3.3）中定义一个名称。因此，它不能与该类中的另一个类型形参或声明的成员同名。类型形参也不能与类型本身同名。

### 10.1.4 Class Base Specification

### 10.1.4 类基规范

A class declaration may include a class-base specification, which defines the direct base class of the class and the interfaces (§13) directly implemented by the class.

类声明可以包含类基规范，该规范定义类的直接基类以及类直接实现的接口（§13）。

```
class-base:
    : class-type
    : interface-type-list
    : class-type , interface-type-list

interface-type-list:
    interface-type
    interface-type-list , interface-type
```

The base class specified in a class declaration can be a constructed class type (§4.4). A base class cannot be a type parameter on its own, although it can involve the type parameters that are in scope.

类声明中指定的基类可以是构造类类型（§4.4）。基类本身不能是类型形参，尽管它可以涉及作用域中的类型形参。

```
class Extend<V>: V {}    // Error: type parameter used as base class
```

> **BILL WAGNER** I wish this restriction could be removed. It would be a great way to create mixins. I realize it's a very difficult problem because V may contain any arbitrary methods and properties. Depending on any concrete type used for V in a closed generic type, Extend<V> may not compile.

> **比尔·瓦格纳** 我希望可以移除这一限制。这将是创建 mixin 的绝佳方式。我意识到这是一个非常困难的问题，因为 V 可能包含任意方法和属性。取决于在封闭泛型类型中用于 V 的任何具体类型，Extend<V> 可能无法编译。

### 10.1.4.1 Base Classes

### 10.1.4.1 基类

When a class-type is included in the class-base, it specifies the direct base class of the class being declared. If a class declaration has no class-base, or if the class-base lists only interface types, the direct base class is assumed to be object. A class inherits members from its direct base class, as described in §10.3.3.

当 class-type 包含在 class-base 中时，它指定正在声明的类的直接基类。如果类声明没有 class-base，或者 class-base 仅列出接口类型，则假定直接基类为 object。类从其直接基类继承成员，如 §10.3.3 中所述。

In the example

```
class A {}
class B: A {}
```

class A is said to be the direct base class of B, and B is said to be derived from A. Since A does not explicitly specify a direct base class, its direct base class is implicitly object.

在示例中

```
class A {}
class B: A {}
```

类 A 被称为 B 的直接基类，B 被称为从 A 派生。由于 A 没有显式指定直接基类，其直接基类隐式为 object。

For a constructed class type, if a base class is specified in the generic class declaration, the base class of the constructed type is obtained by substituting, for each type-parameter in

对于构造类类型，如果在泛型类声明中指定了基类，则构造类型的基类是通过替换每个类型形参来获得的。





基类声明，构造类型的对应 *类型参数*。给定泛型类声明

```
class B<U, V> { ... }
class G<T>: B<string, T[]> { ... }
```

构造类型 `G<int>` 的基类将是 `B<string, int[]>`。

类类型的直接基类的可访问性必须至少与该类类型本身一样高（§3.5.2）。例如，公有类从私有类或内部类派生是编译时错误。

类类型的直接基类不能是以下任何类型：`System.Array`、`System.Delegate`、`System.MulticastDelegate`、`System.Enum` 或 `System.ValueType`。此外，泛型类声明不能将 `System.Attribute` 用作直接或间接基类。

在确定直接基类 `B` 的直接基类规范 `A` 的含义时，`B` 的直接基类暂时被假定为 `object`。直观地讲，这确保了基类规范的含义不能递归地依赖于自身。示例

```
class A<T> {
    public class B {}
}
class C : A<C.B> {}
```

这是错误的，因为在基类规范 `A<C.B>` 中，`C` 的直接基类被视为 `object`；因此（根据 §3.8 的规则），`C` 不被视为具有成员 `B`。

类类型的基类包括其直接基类及其基类。换句话说，基类集合是直接基类关系的传递闭包。参考上面的示例，`B` 的基类是 `A` 和 `object`。在示例

```
class A { ... }
class B<T>: A { ... }
class C<T>: B<IComparable<T>> { ... }
class D<T>: C<T[]> { ... }
```

`D<int>` 的基类是 `C<int[]>`、`B<IComparable<int[]>>`、`A` 和 `object`。

除了类 `object` 之外，每个类类型都有且只有一个直接基类。`object` 类没有直接基类，是所有其他类的终极基类。

当类 `B` 从类 `A` 派生时，`A` 依赖于 `B` 是编译时错误。类 *直接依赖于* 其直接基类（如果有）和 *直接依赖于* 其直接嵌套的类（如果有）。根据此定义，类所依赖的完整类集合是 *直接依赖于* 关系的自反传递闭包。

> > **VLADIMIR RESHETNIKOV** 出于此规则的目的，将忽略类型参数（如果有）。例如，尽管 `A<C<T>>` 和 `A<C<T>>` 是不同的类型，但以下声明仍然无效：
> >
> > ```
> > class A<T> : A<A<T>> { }
> > ```
> >
> > 相反，类出现在作为其基类指定的构造类型的类型参数内是完全有效的：
> >
> > ```
> > class A<T> { }
> > class B : A<B[]> { } // Okay
> > ```

示例

```
class A: A { }
```

是错误的，因为类依赖于自身。同样，示例

```
class B: A { }
class B: C { }
class C: A { }
```

是错误的，因为这些类相互循环依赖。最后，示例

```
class A: B.C { }
class B: A
{
    public class C { }
}
```

会导致编译时错误，因为 A 依赖于 B.C（其直接基类），而 B.C 依赖于 B（其直接封闭类），B 又循环依赖于 A。

请注意，类不依赖于其内部嵌套的类。在示例

```
class A
{
    class B: A { }
}
```

B 依赖于 A（因为 A 既是其直接基类，也是其直接封闭类），但 A 不依赖于 B（因为 B 既不是 A 的基类，也不是其封闭类）。因此，该示例是有效的。

不能从密封类派生。在示例

```
sealed class A {}
class B: A {} // Error: cannot derive from a sealed class
```

类 B 是错误的，因为它试图从密封类 A 派生。

## 10.1.4 接口实现

类基类规范可以包含接口类型列表，在这种情况下，该类被认为直接实现给定的接口类型。接口实现将在 §13.4 中进一步讨论。

## 10.1.5 类型参数约束

泛型类型和方法声明可以通过包含类型参数约束子句来可选地指定类型参数约束。

```
type-parameter-constraints-clauses:
    type-parameter-constraints-clause
    type-parameter-constraints-clauses type-parameter-constraints-clause

type-parameter-constraints-clause:
    where type-parameter : type-parameter-constraints

type-parameter-constraints:
    primary-constraint
    secondary-constraints
    constructor-constraint
    primary-constraint , secondary-constraints
    primary-constraint , constructor-constraint
    secondary-constraints , constructor-constraint
    primary-constraint , secondary-constraints , constructor-constraint

primary-constraint:
    class-type
    class
    struct

secondary-constraints:
    interface-type
    type-parameter
    secondary-constraints , interface-type
    secondary-constraints , type-parameter

constructor-constraint:
    new()
```

每个类型参数约束子句由标记 where 开头，后跟类型参数的名称，后跟冒号和该类型参数的约束列表。每个类型参数最多只能有一个 where 子句，且 where 子句可以按任何顺序列出。与属性访问器中的 get 和 set 标记一样，where 标记不是关键字。

where 子句中给出的约束列表可以按以下顺序包含任意组件：单个主约束、一个或多个次要约束，以及构造函数约束 new()。

主约束可以是类类型、*引用类型约束* `class` 或 *值类型约束* `struct`。次要约束可以是 *类型参数* 或 *接口类型*。

引用类型约束指定用于类型参数的类型参数必须是引用类型。所有接口类型、委托类型、数组类型以及已知为引用类型的类型参数（如下定义）都满足此约束。

值类型约束指定用于类型参数的类型参数必须是非可空值类型。所有非可空结构类型、枚举类型以及具有值类型约束的类型参数都满足此约束。尽管可空类型被归类为值类型，但可空类型（§4.1.10）不满足值类型约束。具有值类型约束的类型参数不能同时具有构造函数约束。

> ■ **BILL WAGNER** 曾几何时，我发现这组约束非常受限。我想使用泛型进行元编程，能够将任意一组成员指定为约束——例如其他构造函数签名或运算符。现在 C# 3.0 有了 lambda 表达式，并对将方法作为参数使用提供了更自然的支持，这种感觉已经消失了。通过将委托签名指定为类型参数或方法参数，C# 程序员几乎可以实现任何事情。

指针类型绝不允许作为类型参数，且不被视为满足引用类型或值类型约束。

如果约束是类类型、接口类型或类型参数，则该类型指定了用于该类型参数的每个接口类型参数必须支持的最小“基类型”。每当使用构造类型或泛型方法时，都会在编译时检查类型参数是否满足类型参数上的约束。提供的类型参数必须满足 §4.4.4 中描述的条件。

类类型约束必须满足以下规则：

- 类型必须是类类型。
- 类型不能是密封类。
- 类型不能是以下任何类型：System.Array、System.Delegate、System.Enum 或 System.ValueType。

> > **JON SKEET** 我不知道禁止在此处使用 System.Enum 或 System.Delegate 的任何原因——虽然能够编写 `where T : enum` 而非 `where T : struct, Enum` 当然会更友好，这也是最常见的用法。尽管 C# 与 CLI 分别指定，但你可能会怀疑这是 CLI 的限制——事实并非如此。事实上，ECMA-335 明确列出了 C# 中禁止的这些及其他约束。也许此限制将在未来的语言版本中删除；有很多情况下它会很有用。

- 类型不能是 object。因为所有类型都派生自 object，如果允许此类约束，它将没有任何效果。
- 对于给定的类型参数，最多只能有一个约束是类类型。

指定为 *接口类型* 约束的类型必须满足以下规则：

- 类型必须是接口类型。
- 在给定的 where 子句中，类型不能指定多次。

在任一情况下，约束可以涉及相关类型或方法声明的任何类型参数作为构造类型的一部分，并且可以涉及正在声明的类型。

作为类型参数约束指定的任何类或接口类型，其可访问性必须至少与正在声明的泛型类型或方法一样高（§3.5.4）。

指定为 *类型参数* 约束的类型必须满足以下规则：

- 类型必须是类型参数。
- 在给定的 where 子句中，类型不能指定多次。

此外，类型参数的依赖图中不得有循环，依赖是按以下方式定义的传递关系：

- 如果类型参数 T 用作类型参数 S 的约束，则 S *依赖于* T。
- 如果类型参数 S 依赖于类型参数 T，且 T 依赖于类型参数 U，则 S *依赖于* U。

根据此关系，类型参数依赖于自身（直接或间接）是编译时错误。





任何约束在依赖类型参数之间必须保持一致。如果类型参数 S 依赖于类型参数 T，则

- T 不得具有值类型约束。否则，T 实际上被密封，因此 S 将被迫与 T 为同一类型，从而消除了对两个类型参数的需求。
- 如果 S 具有值类型约束，则 T 不得具有类类型约束。
- 如果 S 具有类类型约束 A 且 T 具有类类型约束 B，则必须存在从 A 到 B 的标识转换或隐式引用转换，或从 B 到 A 的隐式引用转换。
- 如果 S 还依赖于类型参数 U 且 U 具有类类型约束 A 而 T 具有类类型约束 B，则必须存在从 A 到 B 的标识转换或隐式引用转换，或从 B 到 A 的隐式引用转换。

S 具有值类型约束且 T 具有引用类型约束是有效的。实际上，这将 T 限制为类型 System.Object、System.ValueType、System.Enum 和任何接口类型。

如果类型参数的 where 子句包含构造函数约束（形式为 new()），则可以使用 new 运算符创建该类型的实例（§7.6.10.1）。用于具有构造函数约束的类型参数的任何类型参数必须具有公共无参数构造函数（任何值类型都隐式存在此构造函数）或是具有值类型约束或构造函数约束的类型参数（有关详细信息，请参见 §10.1.5）。

以下是约束的示例：

```
interface IPrintable
{
    void Print();
}

interface IComparable<T>
{
    int CompareTo(T value);
}

interface IKeyProvider<T>
{
    T GetKey();
}

class Printer<T> where T: IPrintable {...}
class SortedList<T> where T: IComparable<T> {...}
```

```
class Dictionary<K,V>
    where K: IComparable<K>
    where V: IPrintable, IKeyProvider<K>, new()
{
    ...
}
```

以下示例有误，因为它会导致类型参数依赖图中出现循环：

```
class Circular<S,T>
    where S: T
    where T: S     // Error: circularity in dependency graph
{
    ...
}
```

以下示例说明了其他无效情况：

```
class Sealed<S,T>
    where S: T
    where T: struct   // Error: T is sealed
{
    ...
}
```

```
class A { ... }
class B { ... }
```

```
class Incompat<S,T>
    where S: A, T
    where T: B     // Error: incompatible class-type constraints
{
    ...
}
```

```
class StructWithClass<S,T,U>
    where S: struct, T
    where T: U
    where U: A     // Error: A incompatible with struct
{
    ...
}
```

类型参数 T 的有效基类定义如下：

- 如果 T 没有主要约束或类型参数约束，则其有效基类是 object。
- 如果 T 具有值类型约束，则其有效基类是 System.ValueType。
- 如果 T 具有类类型约束 C 但没有类型参数约束，则其有效基类是 C。

# 10. 类

- 如果 T 没有 *类类型* 约束但具有一个或多个 *类型参数* 约束，则其有效基类是其 *类型参数* 约束的有效基类集合中最具体的类型（§6.4.2）。一致性规则确保存在这样的最具体类型。
- 如果 T 同时具有 *类类型* 约束和一个或多个 *类型参数* 约束，则其有效基类是由 T 的 *类类型* 约束及其 *类型参数* 约束的有效基类组成的集合中最具体的类型（§6.4.2）。一致性规则确保存在这样的最具体类型。
- 如果 T 具有引用类型约束但没有 *类类型* 约束，则其有效基类是 `object`。

为应用这些规则，如果 T 具有约束 V 且 V 是 *值类型*，则改用 V 作为 *类类型* 时的最具体基类型。这在显式给定的约束中永远不会发生，但可能发生在泛型方法的约束被重写方法声明或接口方法的显式实现隐式继承时。

这些规则确保有效基类始终是 *类类型*。

**ERIC LIPPERT  例如，假设你有**
`class B<T> { public virtual void M<U>() where U : T {} }`
`class D : B<DateTime> { public override void M<V>() }`

则 V 的有效基类是类类型 `System.ValueType`，而不是结构体类型 `DateTime`。同样，如果将 `DateTime` 替换为 `DateTime[]`，则有效基类将是类类型 `System.Array`，而不是数组类型 `DateTime[]`。

类型参数 T 的 *有效接口集* 定义如下：

- 如果 T 没有 *次要约束*，则其有效接口集为空。
- 如果 T 具有 *接口类型* 约束但没有 *类型参数* 约束，则其有效接口集是其 *接口类型* 约束的集合。
- 如果 T 没有 *接口类型* 约束但具有 *类型参数* 约束，则其有效接口集是其 *类型参数* 约束的有效接口集的并集。
- 如果 T 同时具有 *接口类型* 约束和 *类型参数* 约束，则其有效接口集是其 *接口类型* 约束集合与其 *类型参数* 约束的有效接口集的并集。

如果类型参数具有引用类型约束或其有效基类不是 object 或 System.ValueType，则它已知为引用类型。

受约束类型参数类型的值可用于访问约束所暗示的实例成员。在以下示例中

```
interface IPrintable
{
    void Print();
}

class Printer<T> where T: IPrintable
{
    void PrintOne(T x) {
        x.Print();
    }
}
```

可以直接在 x 上调用 IPrintable 的方法，因为 T 始终受约束实现 IPrintable。

### 10.1.6 类正文

类的类正文定义了该类的成员。

```
class-body:
    { class-member-declarations_opt }
```

### 10.2 分部类型

类型声明可以拆分为多个分部类型声明。类型声明通过遵循本节中的规则从其各部分构建，随后在程序其余的编译时和运行时处理期间被视为单个声明。

如果类声明、结构声明或接口声明包含 partial 修饰符，则它表示分部类型声明。请注意，partial 不是关键字，仅当它出现在类型声明中的关键字 class、struct 或 interface 之前，或方法声明中的类型 void 之前时，才充当修饰符。在其他上下文中，它可以用作普通标识符。

分部类型声明的每个部分都必须包含 partial 修饰符。它必须具有相同的名称，并与其他部分在相同的命名空间或类型声明中声明。partial 修饰符表示类型声明的其他部分可能存在于其他位置，但此类其他部分的存在不是强制性的；对于只有一个声明的类型包含 partial 修饰符是有效的。

分部类型的所有部分必须一起编译，以便各部分在编译时可以合并为单个类型声明。分部类型明确不允许扩展已编译的类型。

嵌套类型可以使用 partial 修饰符在多个部分中声明。通常，包含类型也使用 partial 声明，嵌套类型的每个部分在包含类型的不同部分中声明。

partial 修饰符不允许用于委托或枚举声明。

> BILL WAGNER 此功能显然是为了支持代码生成器而添加的，但它还有许多其他用途。我将嵌套类放在单独的编译单元中，并按照其他逻辑边界拆分类。但是，在一般情况下，不建议仅为了让多个开发人员在同一个类上工作而拆分类。

> BRAD ABRAMS 可视化软件设计工具采用的传统模型是提供一些开发人员用来表达其意图的用户界面；然后工具根据该意图生成源代码。这种方法是一种经过时间考验且广泛适用的模型。例如，数据设计时、ASP.NET 设计时和 WinForms 设计时都使用这种基本模型。但是，这种模型确实存在一些挑战——即，开发人员通常需要调整、修改或扩展工具生成的代码。直接编辑生成的代码是一种流行的解决方案，但其主要缺点是使可视化设计工具无法使用。从生成的代码派生子类是另一种方法，但通常会因类型问题而变得复杂。分部类型和方法允许类由设计工具部分生成并部分自定义，以更好地适应给定场景。

### 10.2.1 特性

分部类型的特性是通过以未指定顺序合并各部分的特性来确定的。如果将特性放置在多个部分上，则相当于在类型上多次指定该特性。例如，以下两个部分

```
[Attr1, Attr2("hello")]
partial class A {}

[Attr1, Attr2("goodbye")]
partial class A {}
```





与以下声明等效：

```
[Attr1, Attr2("hello"), Attr3, Attr2("goodbye")]
class A {}
```

类型参数上的特性可以以类似方式组合。

## 10.2.2 修饰符

当分部类型声明包含可访问性规范（public、protected、internal 和 private 修饰符）时，它必须与所有其他包含可访问性规范的部分保持一致。如果分部类型的没有任何部分包含可访问性规范，则该类型将获得适当的默认可访问性（§3.5.1）。

如果嵌套类型的一个或多个分部声明包含 new 修饰符，且嵌套类型隐藏了继承的成员（§3.7.12），则不会报告警告。

如果类的一个或多个分部声明包含 abstract 修饰符，则该类被视为 abstract（§10.1.1.1）。否则，该类被视为 nonabstract。

如果类的一个或多个分部声明包含 sealed 修饰符，则该类被视为 sealed（§10.1.1.2）。否则，该类被视为 unsealed。

请注意，类不能同时是 abstract 和 sealed。

当 unsafe 修饰符用于分部类型声明时，只有该特定部分被视为 unsafe 上下文（§18.1）。

## 10.2.3 类型参数和约束

如果泛型类型在多个部分中声明，则每个部分都必须声明类型参数。每个部分必须具有相同数量的类型参数，并且按顺序为每个类型参数使用相同的名称。

当分部泛型类型声明包含约束（where 子句）时，约束必须与所有其他包含约束的部分保持一致。具体而言，每个包含约束的部分必须针对相同的类型参数集指定约束，并且对于每个类型参数，主要约束、次要约束和构造函数约束的集合必须等效。如果两个约束集包含相同的成员，则它们等效。如果分部泛型类型的没有任何部分指定类型参数约束，则类型参数被视为无约束。

以下示例

```
partial class Dictionary<K,V>
    where K: IComparable<K>
    where V: IKeyProvider<K>, IPersistable
{
    ...
}
partial class Dictionary<K,V>
    where V: IPersistable, IKeyProvider<K>
    where K: IComparable<K>
{
    ...
}
partial class Dictionary<K,V>
{
    ...
}
```

是正确的，因为包含约束的部分（前两个）分别为相同的类型参数集有效地指定了相同的主要约束、次要约束和构造函数约束集。

> ■ 比尔·瓦格纳 尽可能，我倾向于在所有副本上指定类型参数和约束。这种技术可以提高可读性。

## 10.2.4 基类

当分部类声明包含基类规范时，它必须与所有其他包含基类规范的部分保持一致。如果分部类的没有任何部分包含基类规范，则基类变为 System.Object（§10.1.4.1）。

## 10.2.5 基接口

在多个部分中声明的类型的基接口集是各部分上指定的基接口的并集。每个部分上只能命名一次特定的基接口，但允许多个部分命名相同的基接口。任何给定基接口的成员只能有一个实现。

在以下示例

```
partial class C: IA, IB {...}
partial class C: IC {...}
partial class C: IA, IB {...}
```

中，类 C 的基接口集为 IA、IB 和 IC。

通常，每个部分提供该部分上声明的接口的实现；然而，这不是要求。一个部分可以为在另一个部分上声明的接口提供实现：

```
partial class X
{
    int IComparable.CompareTo(object o) {...}
}
partial class X: IComparable
{
    ...
}
```

## 10.2.6 成员

除分部方法（§10.2.7）外，在多个部分中声明的类型的成员集只是各部分中声明的成员集的并集。类型声明的所有部分的主体共享相同的声明空间（§3.3），并且每个成员的作用域（§3.7）扩展到所有部分的主体。任何成员的可访问性域始终包含封闭类型的所有部分；在一个部分中声明的 private 成员可以从另一个部分自由访问。在类型的多个部分中声明相同的成员是编译时错误，除非该成员是带有 partial 修饰符的类型。

> ■ 比尔·瓦格纳 从逻辑上讲，可以将以下示例视为一个长源文件，只是你不知道类内容组合的顺序。

```
partial class A
{
    int x;        // Error: cannot declare x more than once
    partial class Inner   // Okay: Inner is a partial type
    {
        int y;
    }
}
partial class A
{
    int x;        // Error: cannot declare x more than once
    partial class Inner   // Okay: Inner is a partial type
    {
        int z;
    }
}
```

类型内成员的顺序对 C# 代码很少有意义，但在与其他语言和环境交互时可能有意义。在这些情况下，在多个部分中声明的类型内成员的顺序是未定义的。

> > **乔恩·斯凯特** 在 C# 中，顺序重要的一个领域是静态和实例变量初始化器：它们保证按它们在类中出现的“文本顺序”（§10.5.5）执行。这并非重大损失，因为依赖这种顺序通常是个坏主意：仅仅重新排序声明就会导致类出错的类，本身就太脆弱了。
> 期望在*同一部分*中声明的成员按明显顺序处理并非不合理，尽管规范并未明确保证这一点。

## 10.2.7 分部方法

分部方法可以在类型声明的一个部分中定义，并在另一个部分中实现。实现是可选的；如果没有任何部分实现分部方法，则分部方法声明及对它的所有调用都将从组合部分后得到的类型声明中删除。

> > **弗拉基米尔·列舍特尼科夫** 分部方法只能在分部类或分部结构中声明。不能在非分部类型或接口中声明它。

分部方法不能定义访问修饰符，但隐式为 private。它们的返回类型必须是 void，并且其参数不能有 out 修饰符。标识符 partial 仅在出现在 void 类型之前时才在方法声明中被识别为特殊关键字；否则，它可以用作普通标识符。分部方法不能显式实现接口方法。

分部方法声明有两种：如果方法声明的主体是分号，则该声明称为*定义性分部方法声明*。如果主体给定为*块*，则该声明称为*实现性分部方法声明*。在类型声明的各部分中，对于给定的签名，只能有一个定义性分部方法声明，并且只能有一个实现性分部方法声明。如果给出了实现性分部方法声明，则必须存在相应的定义性分部方法声明，并且声明必须按以下说明匹配：

- 声明必须具有相同的修饰符（尽管不一定按相同顺序）、方法名、类型参数数量和参数数量。
- 声明中对应的参数必须具有相同的修饰符（尽管不一定按相同顺序）和相同的类型（不考虑类型参数名称的差异）。
- 声明中对应的类型参数必须具有相同的约束（不考虑类型参数名称的差异）。

实现性分部方法声明可以出现在与相应的定义性分部方法声明相同的部分中。

只有*定义性*分部方法参与重载决策。因此，无论是否给出实现声明，调用表达式都可能解析为对分部方法的调用。因为分部方法始终返回 `void`，此类调用表达式始终是表达式语句。此外，因为分部方法隐式为 `private`，此类语句始终出现在声明分部方法的类型声明的一个部分中。

如果分部类型声明的没有任何部分包含给定分部方法的实现声明，则调用它的任何表达式语句都将简单地从组合类型声明中删除。因此，调用表达式（包括任何组成表达式）在运行时没有效果。分部方法本身也被删除，不会成为组合类型声明的成员。

如果存在给定分部方法的实现声明，则分部方法的调用将被保留。分部方法将产生一个与实现性分部方法声明相似的方法声明，但以下情况除外：

- 不包含 `partial` 修饰符。
- 生成的方法声明中的特性是定义性和实现性分部方法声明的特性的组合，顺序未指定。不删除重复项。
- 生成的方法声明中参数上的特性是定义性和实现性分部方法声明中对应参数的特性的组合，顺序未指定。不删除重复项。

如果为分部方法 M 给出了*定义性*声明但没有实现声明，则适用以下限制：

- 为方法创建委托是编译时错误（§7.6.10.5）。
- 在转换为表达式树类型的匿名函数内部引用 M 是编译时错误（§6.5.2）。
- 作为 M 调用一部分出现的表达式不影响确定赋值状态（§5.3），这可能导致编译时错误。
- M 不能是应用程序的入口点（§3.1）。





部分方法有助于允许类型声明的一部分自定义另一部分的行为——例如，由工具生成的那一部分。请考虑以下部分类声明：

```csharp
partial class Customer
{
    string name;
    public string Name {
        get { return name; }
        set {
            OnNameChanging(value);
            name = value;
            OnNameChanged();
        }
    }
    partial void OnNameChanging(string newName);
    partial void OnNameChanged();
}
```

如果在没有其他部分的情况下编译此类，则定义的部分方法声明及其调用将被删除，生成的组合类声明将等效于以下内容：

```csharp
class Customer
{
    string name;
    public string Name {
        get { return name; }
        set { name = value; }
    }
}
```

但是，假设给出了另一部分，它提供了部分方法的实现声明：

```csharp
partial class Customer
{
    partial void OnNameChanging(string newName)
    {
        Console.WriteLine("Changing " + name + " to " + newName);
    }
    partial void OnNameChanged()
    {
        Console.WriteLine("Changed to " + name);
    }
}
```

然后，生成的组合类声明将等效于以下内容：

```csharp
class Customer
{
    string name;
    public string Name {
        get { return name; }
        set {
            OnNameChanging(value);
            name = value;
            OnNameChanged();
        }
    }

    void OnNameChanging(string newName)
    {
        Console.WriteLine("Changing " + name + " to " + newName);
    }

    void OnNameChanged()
    {
        Console.WriteLine("Changed to " + name);
    }
}
```

**克里斯·塞尔斯** 在引入部分方法之前，模式是使用虚方法，如下所示：

```csharp
class Base {
    public void Foo() { HelpWithFoo(); ... }
    // Dynamically bound
    protected virtual void HelpWithFoo() { }
    // Do nothing in the base
}

class Derived : Base {
    protected override void HelpWithFoo() { ... }
}
```

这种方法要求机器生成的代码使用效率较低的动态绑定虚方法来“调用”到部分类的另一部分，即使实现在编译时可用。使用部分方法后，模式变得更加高效：

```csharp
partial class MyClass { // Machine generated
    public void Foo() { HelpWithFoo(); ... }
    // Statically bound
    partial void HelpWithFoo();
    // Declare the partial method
}

partial class MyClass { // Human generated
    partial void HelpWithFoo() { ... }
    // Implement the partial method
}
```

> **埃里克·利佩特** 克里斯的观点很有道理。我还要补充一点，除了执行虚调用所需的额外几个纳秒之外，还有更多成本需要考虑。假设你有一个机器生成的类，其中有潜在的数百个可扩展性点，机器生成的代码想要调用在用户生成侧定义的辅助方法。如果用户生成侧的作者只想实现其中的一个，所有调用点的代码和方法的所有元数据仍然会被生成。部分方法真正做到了“按需付费”。你只为实际使用的可扩展性点承担额外的代码大小。

### 10.2.8 名称绑定

虽然可扩展类型的每个部分都必须在同一命名空间内声明，但各部分通常是在不同的命名空间声明中编写的。因此，每个部分可能存在不同的 using 指令（§9.4）。在解释某一部分中的简单名称（§7.5.2）时，只考虑包围该部分的命名空间声明的 using 指令。这可能导致同一标识符在不同部分中具有不同的含义：

```csharp
namespace N
{
    using List = System.Collections.ArrayList;
    partial class A
    {
        List x; // x has type System.Collections.ArrayList
    }
}

namespace N
{
    using List = Widgets.LinkedList;
    partial class A
    {
        List y; // y has type Widgets.LinkedList
    }
}
```

## 10.3 类成员

类的成员由其类成员声明引入的成员和从直接基类继承的成员组成。

```csharp
class-member-declarations:
    class-member-declaration
    class-member-declarations class-member-declaration
```

```csharp
class-member-declaration:
    constant-declaration
    field-declaration
    method-declaration
    property-declaration
    event-declaration
    indexer-declaration
    operator-declaration
    constructor-declaration
    destructor-declaration
    static-constructor-declaration
    type-declaration
```

类类型的成员分为以下几类：

- 常量，表示与类关联的常量值（§10.4）。
- 字段，是类的变量（§10.5）。
- 方法，实现类可以执行的计算和操作（§10.6）。
- 属性，定义命名特征以及读取和写入这些特征的关联操作（§10.7）。
- 事件，定义类可以生成的通知（§10.8）。
- 索引器，允许类的实例以与数组相同的方式（语法上）进行索引（§10.9）。
- 运算符，定义可应用于类实例的表达式运算符（§10.10）。
- 实例构造函数，实现初始化类实例所需的操作（§10.11）。
- 析构函数，实现类实例被永久丢弃前要执行的操作（§10.13）。
- 静态构造函数，实现初始化类本身所需的操作（§10.12）。
- 类型，表示局部于类的类型（§10.3.8）。

可以包含可执行代码的类型统称为该类类型的*函数成员*。类类型的函数成员是该类类型的方法、属性、事件、索引器、运算符、实例构造函数、析构函数和静态构造函数。

类声明创建一个新的声明空间（§3.3），类声明直接包含的类成员声明将新成员引入此声明空间。类成员声明适用以下规则：

- 实例构造函数、析构函数和静态构造函数必须与直接包围的类同名。所有其他成员的名称必须与直接包围的类的名称不同。
- 常量、字段、属性、事件或类型的名称必须与同一类中声明的所有其他成员的名称不同。
- 方法的名称必须与同一类中声明的所有其他非方法成员的名称不同。此外，方法的签名（§3.6）必须与同一类中声明的所有其他方法的签名不同，且在同一类中声明的两个方法的签名不能仅由 ref 和 out 不同。
- 实例构造函数的签名必须与同一类中声明的所有其他实例构造函数的签名不同，且在同一类中声明的两个构造函数的签名不能仅由 ref 和 out 不同。
- 索引器的签名必须与同一类中声明的所有其他索引器的签名不同。
- 运算符的签名必须与同一类中声明的所有其他运算符的签名不同。

类类型的继承成员（§10.3.3）不是类声明空间的一部分。因此，派生类可以声明与继承成员同名或同签名的成员（这实际上会隐藏继承成员）。

### 10.3.1 实例类型

每个类声明都有一个关联的绑定类型（§4.4.3），称为*实例类型*。对于泛型类声明，实例类型是通过从类型声明创建构造类型（§4.4）形成的，其中每个提供的类型实参都是相应的类型形参。由于实例类型使用类型形参，它只能在类型形参在作用域内的地方使用——即，在类声明内部。实例类型是类声明内部编写的代码中 `this` 的类型。对于非泛型类，实例类型就是声明的类。以下显示了几个类声明及其实例类型：

```csharp
class A<T>       // Instance type: A<T>
{
    class B {}       // Instance type: A<T>.B
    class C<U> {}    // Instance type: A<T>.C<U>
}
class D {}           // Instance type: D
```





## 10.3.2 构造类型的成员

构造类型的非继承成员是通过在成员声明中为每个类型参数替换构造类型的相应类型实参来获得的。替换过程基于类型声明的语义含义，而非简单的文本替换。

例如，给定泛型类声明

```
class Gen<T,U>
{
    public T[,] a;
    public void G(int i, T t, Gen<U,T> gt) {...}
    public U Prop { get {...} set {...} }
    public int H(double d) {...}
}
```

构造类型 Gen<int[], IComparable<string>> 具有以下成员：

```
public int[,][,] a;
public void G(int i, int[] t, Gen<IComparable<string>, int[]> gt) {...}
public IComparable<string> Prop { get {...} set {...} }
public int H(double d) {...}
```

在泛型类声明 Gen 中，成员 a 的类型是“T 的二维数组”，因此上述构造类型中成员 a 的类型是“int 的一维数组的二维数组”，即 int[,][]。

在实例函数成员中，this 的类型是包含声明的实例类型（§10.3.1）。

> **乔恩·斯基特** 通过替换来处理泛型会导致显而易见的棘手情况。以下代码会做什么？
>
> ```csharp
> public class Puzzle<T> {
>     public void Method(int i) {}
>     public void Method(T t) {}
> }
> ...
> new Puzzle<int>().Method(10);
> ```
>
> “替换”会导致两个具有完全相同签名的方法——那么 Method(10) 表达式会调用哪一个？我坦率承认，如果不查阅或尝试，我自己也不知道答案。我强烈建议尽可能避免这种歧义。根据我的经验，这种歧义最可能出现在一对索引器上，它们可以通过位置（int）或键（类型参数）来查找项。

> **埃里克·利珀特** 在 C# 2.0 泛型的早期设计中，语言设计者曾考虑禁止声明任何可能被构造以产生乔恩所述签名歧义的类。不幸的是，该限制会使某些看似理想的模式变得非法：
>
> class C<T> { public C(T t) { ... } public C(Stream serializedState) { ... } }
>
> 仅仅因为有人将来可能会创建 C<Stream>，就应该禁止声明 C<T> 吗？这似乎有点过分。
>
> 即便如此，创建在构造时可能具有歧义签名的类型，然后实际进行此类构造，是一种极差的编程实践。这样做在某些人为构造的情况下，可能会暴露 CLR 中的实现定义行为。

泛型类的所有成员都可以使用任何封闭类中的类型参数，无论是直接使用还是作为构造类型的一部分。在运行时使用特定的封闭构造类型（§4.4.2）时，每个类型参数的使用都会被替换为提供给构造类型的实际类型实参。例如：

```
class C<V>
{
    public V f1;
    public C<V> f2 = null;
    public C(V x) {
        this.f1 = x;
        this.f2 = this;
    }
}
```

```
class Application
{
    static void Main() {
        C<int> x1 = new C<int>(1);
        Console.WriteLine(x1.f1); // Prints 1
        C<double> x2 = new C<double>(3.1415);
        Console.WriteLine(x2.f1); // Prints 3.1415
    }
}
```

## 10.3.3 继承

类继承其直接基类类型的成员。继承意味着类隐式包含其直接基类类型的所有成员，但基类的实例构造函数、析构函数和静态构造函数除外。以下是继承的一些重要方面：

- 继承具有传递性。如果 C 派生自 B，且 B 派生自 A，则 C 继承 B 中声明的成员以及 A 中声明的成员。
- 派生类扩展其直接基类。派生类可以向继承的成员添加新成员，但不能移除继承成员的定义。
- 实例构造函数、析构函数和静态构造函数不被继承，但所有其他成员都会被继承，无论其声明的可访问性如何（§3.5）。但是，根据其声明的可访问性，继承的成员在派生类中可能不可访问。

> **乔恩·斯基特** 偶尔，开发人员会问为什么实例构造函数不被继承。我的观点是，只有特定的类才知道创建有效实例所需的信息。例如，如果实例构造函数被继承，那么所有类都必须有一个无参数构造函数（因为 object 有一个）。如果不指定文件名或句柄，创建一个新的 `FileStream` 是什么意思？

- 派生类可以通过声明具有相同名称或签名的新成员来 *隐藏*（§3.7.1.2）继承的成员。但是，请注意，隐藏继承的成员并不会移除该成员——它只是使该成员无法直接通过派生类访问。
- 类的实例包含在该类及其基类中声明的所有实例字段的集合，并且存在从派生类类型到其任何基类类型的隐式转换（§6.1.6）。因此，对某个派生类实例的引用可以视为对其任何基类实例的引用。
- 类可以声明虚方法、属性和索引器，派生类可以重写这些函数成员的实现。这使得类能够表现出多态行为，即函数成员调用执行的操作取决于通过其调用该函数成员的实例的运行时类型。

构造类类型的继承成员是直接基类类型（§10.1.4.1）的成员，该直接基类类型通过将构造类型的类型实参替换为 *基类规范* 中每个出现的相应类型参数来确定。这些成员随后通过将成员声明中每个 *类型参数* 替换为 *基类规范* 的相应 *类型实参* 来转换。

```
class B<U>
{
    public U F(long index) {...}
}

class D<T>: B<T[]>
{
    public int G(string s) {...}
}
```

在上述示例中，构造类型 `D<int>` 有一个非继承成员 `public int G(string s)`，它是通过将类型实参 `int` 替换为类型参数 `T` 得到的。`D<int>` 还有一个来自类声明 `B` 的继承成员。该继承成员首先通过在基类规范 `B<T[]>` 中将 `int` 替换为 `T` 来确定 `D<int>` 的基类类型 `B<int>`。然后，作为 `B` 的类型实参，`int[]` 在 `public U F(long index)` 中替换 `U`，从而得到继承成员 `public int[] F(long index)`。

## 10.3.4 new 修饰符

类成员声明允许声明与继承成员具有相同名称或签名的成员。发生这种情况时，派生类成员被认为隐藏了基类成员。隐藏继承成员不被视为错误，但会导致编译器发出警告。要抑制警告，派生类成员的声明可以包含 new 修饰符，以指示派生成员旨在隐藏基类成员。此主题在 §3.7.12 中进一步讨论。

如果在不隐藏继承成员的声明中包含 new 修饰符，则会发出相应的警告。通过移除 new 修饰符来抑制此警告。

## 10.3.5 访问修饰符

类成员声明可以具有五种声明的可访问性（§3.5.1）之一：public、protected internal、protected、internal 或 private。protected internal 组合除外，指定多个访问修饰符是编译时错误。当类成员声明未包含任何访问修饰符时，默认为 private。

## 10.3.6 组成类型

在成员声明中使用的类型称为该成员的组成类型。可能的组成类型包括常量、字段、属性、事件或索引器的类型；方法或运算符的返回类型；以及方法、索引器、运算符或实例构造函数的参数类型。成员的组成类型的可访问性必须至少与该成员本身一样（§3.5.4）。

## 10.3.7 静态成员和实例成员

类的成员要么是静态成员，要么是实例成员。通常，将静态成员视为属于类类型、将实例成员视为属于对象（类类型的实例）是有用的。




当字段、方法、属性、事件、运算符或构造函数声明包含静态修饰符时，它声明一个静态成员。此外，常量或类型声明隐式声明一个静态成员。静态成员具有以下特征：

- 当在形式为 E.M 的成员访问（§7.6.4）中引用静态成员 M 时，E 必须表示包含 M 的类型。如果 E 表示一个实例，则是编译时错误。
- 静态字段标识由给定封闭类类型的所有实例共享的唯一存储位置。无论创建给定封闭类类型的多少个实例，静态字段始终只有一个副本。
- 静态函数成员（方法、属性、事件、运算符或构造函数）不针对特定实例操作，在该函数成员中引用 this 是编译时错误。

当字段、方法、属性、事件、索引器、构造函数或析构函数声明不包含静态修饰符时，它声明一个实例成员。（实例成员有时也称为非静态成员。）实例成员具有以下特征：

- 当在形式为 E.M 的成员访问（§7.6.4）中引用实例成员 M 时，E 必须表示包含 M 的类型的一个实例。如果 E 表示一个类型，则是绑定时错误。
- 类的每个实例都包含该类所有实例字段的独立副本。
- 实例函数成员（方法、属性、索引器、实例构造函数或析构函数）针对类的给定实例操作，并且可以通过 this（§7.6.7）访问此实例。

以下示例说明访问静态成员和实例成员的规则：

```
class Test
{
    int x;
    static int y;

    void F() {
        x = 1;       // Okay: same as this.x = 1
        y = 1;       // Okay: same as Test.y = 1
    }

    static void G() {
        x = 1;       // Error: cannot access this.x
        y = 1;       // Okay: same as Test.y = 1
    }
}
```

```
static void Main() {
    Test t = new Test();
    t.x = 1;          // Okay
    t.y = 1;          // Error: cannot access static
                      // member through instance
    Test.x = 1;       // Error: cannot access instance member
    Test.y = 1;       // through type
                      // Okay
}
```

F 方法表明，在实例函数成员中，可以使用简单名称（§7.6.2）来访问实例成员和静态成员。G 方法表明，在静态函数成员中，通过简单名称访问实例成员是编译时错误。Main 方法表明，在成员访问（§7.6.4）中，实例成员必须通过实例访问，静态成员必须通过类型访问。

## 10.3.8 嵌套类型

在类或结构体声明中声明的类型称为*嵌套类型*。在编译单元或命名空间中声明的类型称为*非嵌套类型*。

> **JON SKEET** 我听到“顶级类型”这一短语的使用频率高于“非嵌套类型”——而且我自己无疑也传播过这种非标准术语。考虑到绝大多数类型都是非嵌套的，描述性术语应该是某种积极的东西，而不仅仅是没有嵌套。反正这是我的借口，其他人也欢迎借用。

在示例中

```
using System;

class A
{
    class B
    {
        static void F() {
            Console.WriteLine("A.B.F");
        }
    }
}
```

类 B 是嵌套类型，因为它在类 A 中声明；类 A 是非嵌套类型，因为它在编译单元中声明。

> **BRAD ABRAMS** 我不太喜欢在可重用库中公开可访问的嵌套类型。嵌套类型的可发现性不佳。更重要的是，我们已经有一种分组机制——命名空间——应该用来指示相关类型。

### 10.3.8.1 完全限定名

嵌套类型的完全限定名（§3.8.1）为 S.N，其中 S 是声明类型 N 的类型的完全限定名。

### 10.3.8.2 声明的可访问性

非嵌套类型可以具有 public 或 internal 声明的可访问性，并且默认具有 internal 声明的可访问性。嵌套类型也可以具有这些形式的声明可访问性，此外还可以具有一个或多个额外形式的声明可访问性，具体取决于包含类型是类还是结构体：

- 在类中声明的嵌套类型可以具有五种声明可访问性形式中的任意一种（public、protected internal、protected、internal 或 private），并且与其他类成员一样，默认具有 private 声明的可访问性。
- 在结构体中声明的嵌套类型可以具有三种声明可访问性形式中的任意一种（public、internal 或 private），并且与其他结构体成员一样，默认具有 private 声明的可访问性。

示例

```
public class list
{
    // Private data structure
    private class Node
    {
        public object Data;
        public Node Next;

        public Node(object data, Node next) {
            this.Data = data;
            this.Next = next;
        }
    }

    private Node first = null;
    private Node last = null;

    // Public interface
    public void AddToFront(object o) {...}
    public void AddToBack(object o) {...}
    public object RemoveFromFront() {...}
    public object RemoveFromBack() {...}
    public int Count { get {...} }
}
```

声明一个私有嵌套类 Node。

### 10.3.8.3 隐藏

嵌套类型可以隐藏（§3.7.1）基成员。new 修饰符允许用于嵌套类型声明，以便可以显式表达隐藏。示例

```
class Base
{
    public static void M() {
        Console.WriteLine("Base.M");
    }
}
class Derived: Base
{
    new public class M
    {
        public static void F() {
            Console.WriteLine("Derived.M.F");
        }
    }
}
class Test
{
    static void Main() {
        Derived.M.F();
    }
}
```

展示了一个嵌套类 M，它隐藏了在 Base 中定义的方法 M。

### 10.3.8.4 this 访问

嵌套类型及其包含类型在 this 访问（§7.6.7）方面没有特殊关系。具体来说，嵌套类型中的 this 不能用于引用包含类型的实例成员。在嵌套类型需要访问其包含类型的实例成员的情况下，可以通过将包含类型实例的 this 作为构造函数参数提供给嵌套类型来提供访问权限。以下示例

```
using System;
class C
{
    int i = 123;
    public void F() {
        Nested n = new Nested(this);
        n.G();
    }
    public class Nested
    {
        C this_c;
        public Nested(C c) {
            this_c = c;
        }
        public void G() {
            Console.WriteLine(this_c.i);
        }
    }
}
class Test
{
    static void Main() {
        C c = new C();
        c.F();
    }
}
```

展示了这种技术。C 的一个实例创建一个 Nested 的实例，并将其自身的 this 传递给 Nested 的构造函数，以便随后访问 C 的实例成员。

> **JON SKEET** 规范的这一部分乍一看可能很奇怪：为什么要费心规定你*不能*做什么？为什么有人会期望能够从嵌套类型的实例中访问包含类型的实例呢？嗯，在 Java 中，内部类的工作方式正是如此。要实现类似 C++ 的嵌套类型行为，需要将嵌套类型声明为 static——这与 C# 中的静态类完全不同！

### 10.3.8.5 访问包含类型的私有和受保护成员

嵌套类型可以访问其包含类型可访问的所有成员，包括包含类型中具有 private 和 protected 声明可访问性的成员。示例

```
using System;

class C
{
    private static void F() {
        Console.WriteLine("C.F");
    }

    public class Nested
    {
        public static void G() {
            F();
        }
    }
}

class Test
{
    static void Main() {
        C.Nested.G();
    }
}
```

展示了包含嵌套类 Nested 的类 C。在 Nested 中，方法 G 调用在 C 中定义的静态方法 F，并且 F 具有 private 声明的可访问性。

> **JON SKEET** 同样，此行为与 Java 不同，在 Java 中，外部类型可以访问嵌套类型的私有成员，但反之则不行。我认为 C# 的方法更合理。它还允许一些很好的模式，例如创建带有私有构造函数的抽象类：所有派生类都必须嵌套在抽象类中。奇怪的是，我认为此行为的主要用例是模拟 Java 枚举。

嵌套类型还可以访问其包含类型的基类型中定义的受保护成员。在示例中

```
using System;

class Base
{
    protected void F() {
        Console.WriteLine("Base.F");
    }
}




class Derived : Base
{
    public class Nested
    {
        public void G() {
            Derived d = new Derived();
            d.F(); // Okay
        }
    }
}

class Test
{
    static void Main() {
        Derived.Nested n = new Derived.Nested();
        n.G();
    }
}

嵌套类 Derived.Nested 通过 Derived 的实例访问在 Derived 的基类 Base 中定义的受保护方法 F。

### 10.3.8.6 泛型类中的嵌套类型

泛型类声明可以包含嵌套类型声明。封闭类的类型参数可以在嵌套类型中使用。嵌套类型声明可以包含仅适用于该嵌套类型的其他类型参数。

泛型类声明中包含的每个类型声明均隐式为泛型类型声明。在泛型类型内部编写对类型的引用时，必须指定包含的构造类型（包括其类型参数）。但是，从外部类内部，可以不加限定地使用嵌套类型；在构造嵌套类型时，可以隐式使用外部类的实例类型。以下示例展示了引用从 Inner 创建的构造类型的三种不同（且正确）的方式；前两种方式等效：

```csharp
class Outer<T>
{
    class Inner<U>
    {
        public static void F(T t, U u) {...}
    }

    static void F(T t) {
        Outer<T>.Inner<string>.F(t, "abc"); // These two statements
        Inner<string>.F(t, "abc"); // have the same effect
        Outer<int>.Inner<string>.F(3, "abc"); // This type is different
        Outer.Inner<string>.F(t, "abc"); // Error: Outer needs type arg
    }
}
```

尽管这是不良的编程风格，但嵌套类型中的类型参数可以隐藏在外部类型中声明的成员或类型参数：

```csharp
class Outer<T>
{
    class Inner<T>        // Valid: hides Outer's T
    {
        public T t;       // Refers to Inner's T
    }
}
```

## 10.3.9 保留的成员名称

为便于底层 C# 运行时实现，对于每个属性、事件或索引器的源成员声明，实现必须根据成员声明的类型、名称和类型保留两个方法签名。如果程序声明的成员签名与这些保留签名之一匹配，则为编译时错误，即使底层运行时实现未使用这些保留。

保留名称不引入声明；因此它们不参与成员查找。但是，声明关联的保留方法签名确实参与继承（§10.3.3），并可以使用 new 修饰符（§10.3.4）进行隐藏。

保留这些名称有三个目的：

- 它允许底层实现使用普通标识符作为方法名，用于对 C# 语言特性进行 get 或 set 访问。
- 它允许其他语言使用普通标识符作为方法名，用于对 C# 语言特性进行 get 或 set 访问，从而实现互操作。
- 它有助于确保一个符合规范的编译器接受的源代码也能被另一个编译器接受，方法是使所有 C# 实现中保留成员名称的具体内容保持一致。

析构函数（§10.13）的声明也会导致保留一个签名（§10.3.9.4）。

### 10.3.9.1 为属性保留的成员名称

对于类型 T 的属性 P（§10.7），保留以下签名：

```csharp
T get_P();
void set_P(T value);
```

即使属性是只读或只写，也会保留这两个签名。

> **比尔·瓦格纳** 尽管你可以编写名为 get_<something> 和 set_<something> 的方法，但如果 <something> 不是属性名称，则不推荐使用此技术。避免使用它将最大限度地减少未来更新代码的需要。

在示例中

```csharp
using System;

class A
{
    public int P
    {
        get { return 123; }
    }
}

class B : A
{
    new public int get_P() {
        return 456;
    }

    new public void set_P(int value) {
    }
}

class Test
{
    static void Main() {
        B b = new B();
        A a = b;
        Console.WriteLine(a.P);
        Console.WriteLine(b.P);
        Console.WriteLine(b.get_P());
    }
}
```

类 A 定义了一个只读属性 P，因此保留了 get_P 和 set_P 方法的签名。类 B 从 A 派生并隐藏了这两个保留签名。该示例生成以下输出：

```
123
123
456
456
```

### 10.3.9.2 为事件保留的成员名称

对于委托类型 T 的事件 E（§10.8），保留以下签名：

```csharp
void add_E(T handler);
void remove_E(T handler);
```

### 10.3.9.3 为索引器保留的成员名称

对于带有参数列表 L 的类型 T 的索引器（§10.9），保留以下签名：

```csharp
T get_Item(L);
void set_Item(L, T value);
```

即使索引器是只读或只写，也会保留这两个签名。此外，成员名称 Item 也被保留。

### 10.3.9.4 为析构函数保留的成员名称

对于包含析构函数（§10.13）的类，保留以下签名：

```csharp
void Finalize();
```

## 10.4 常量

常量是表示常量值（即可在编译时计算的值）的类成员。常量声明引入给定类型的一个或多个常量。

```csharp
constant-declaration:
    attributes_opt constant-modifiers_opt const type constant-declarators ;
```

```csharp
constant-modifiers:
    constant-modifier
    constant-modifier constant-modifier
```

```csharp
constant-modifier:
    new
    public
    protected
    internal
    private
```

```csharp
constant-declarators:
    constant-declarator
    constant-declarators , constant-declarator
```

```csharp
constant-declarator:
    identifier = constant-expression
```

常量声明可以包含一组特性（§17）、一个 new 修饰符（§10.3.4）以及四个访问修饰符（§10.3.5）的有效组合。特性和修饰符适用于常量声明声明的所有成员。尽管常量被视为静态成员，但常量声明既不要求也不允许使用 static 修饰符。在常量声明中，同一修饰符出现多次是错误的。

常量声明的类型指定声明所引入成员的类型。类型后跟常量声明符列表，每个声明符引入一个新成员。常量声明符由命名成员的标识符、后跟“=”标记、以及给出成员值的常量表达式（§7.19）组成。

常量声明中指定的类型必须是 sbyte、byte、short、ushort、int、uint、long、ulong、char、float、double、decimal、bool、string、枚举类型或引用类型之一。每个常量表达式必须产生目标类型的值，或可通过隐式转换（§6.1）转换为目标类型的类型的值。

> **乔恩·斯基特** 在面向公共语言基础结构时，此处包含 decimal 很有趣。CLI 中的所有其他类型都有文字表示形式，而 decimal 没有。Microsoft C# 编译器通过创建静态只读字段声明（尽管装饰了 DecimalConstantAttribute）来实现适当行为。DateTime 也存在类似的特性，但 C# 不允许 DateTime 常量。

常量的类型的可访问性必须至少与常量本身一样（§3.5.4）。

常量的值在表达式中使用简单名称（§7.6.2）或成员访问（§7.6.4）来获取。

常量本身可以参与常量表达式。因此，常量可以用于任何需要常量表达式的构造中。此类构造的示例包括 case 标签、goto case 语句、枚举成员声明、特性和其他常量声明。

如 §7.19 所述，常量表达式是可在编译时完全求值的表达式。由于创建 string 以外引用类型的非 null 值的唯一方法是应用 new 运算符，而 new 运算符不允许在常量表达式中使用，因此 string 以外引用类型常量的唯一可能值是 null。





当需要为常量值提供符号名称，但该值的类型不允许在常量声明中使用，或该值无法通过常量表达式在编译时计算时，可以改用只读字段（§10.5.2）。

声明多个常量的常量声明等同于使用相同属性、修饰符和类型的多个单常量声明。例如，

```
class A
{
    public const double X = 1.0, Y = 2.0, Z = 3.0;
}
```

等同于

```
class A
{
    public const double X = 1.0;
    public const double Y = 2.0;
    public const double Z = 3.0;
}
```

> > **克里斯·塞尔斯** 从可读性角度来看，我发现同一行上的多个声明——无论是常量还是非常量，静态还是实例，字段还是局部变量——都难以理解。我更倾向于每行只放置一个声明，理想情况下要考虑引用的局部性。

常量允许依赖同一程序中的其他常量，只要依赖关系不是循环的。编译器会自动按适当顺序安排常量声明的求值。在示例中

```
class A
{
    public const int X = B.Z + 1;
    public const int Y = 10;
}
```

```
class B
{
    public const int Z = A.Y + 1;
}
```

编译器首先求值 A.Y，然后求值 B.Z，最后求值 A.X，按此顺序生成值 10、11 和 12。常量声明可以依赖其他程序中的常量，但此类依赖关系只能单向存在。参照上面的示例，如果 A 和 B 在独立的程序中声明，则 A.X 可以依赖 B.Z，但 B.Z 则不能同时依赖 A.Y。

## 10.5 字段

一个*字段*是表示与对象或类关联的变量的成员。字段声明引入给定类型的一个或多个字段。

```
field-declaration:
    attributes_opt field-modifiers_opt type variable-declarators ;
```

```
field-modifiers:
    field-modifier
    field-modifiers field-modifier
```

```
field-modifier:
    new
    public
    protected
    internal
    private
    static
    readonly
    volatile
```

```
variable-declarators:
    variable-declarator
    variable-declarators , variable-declarator
```

```
variable-declarator:
    identifier
    identifier = variable-initializer
```

```
variable-initializer:
    expression
    array-initializer
```

一个*字段声明*可以包含一组*特性*（§17）、一个 new 修饰符（§10.3.4）、四个访问修饰符的有效组合（§10.3.5）以及一个*static* 修饰符（§10.5.1）。此外，一个*字段声明*可以包含一个*readonly* 修饰符（§10.5.2）或一个*volatile* 修饰符（§10.5.3），但不能同时包含两者。特性和修饰符适用于*字段声明*声明的所有成员。在字段声明中，同一修饰符出现多次是错误的。

*字段声明*的*类型*指定声明所引入成员的类型。类型后跟一个*变量声明符*列表，每个声明符引入一个新成员。变量声明符由一个命名该成员的标识符组成，可选地后跟一个“=”标记和一个变量初始化器（§10.5.5），用于给出该成员的初始值。

字段的类型必须至少与字段本身一样可访问（§3.5.4）。

字段的值在表达式中通过简单名称（§7.6.2）或成员访问（§7.6.4）获得。非只读字段的值通过赋值（§7.17）修改。非只读字段的值可以使用后缀递增和递减运算符（§7.6.9）以及前缀递增和递减运算符（§7.7.5）同时获取和修改。

声明多个字段的字段声明等同于使用相同属性、修饰符和类型的多个单字段声明。例如，

```
class A
{
    public static int X = 1, Y, Z = 100;
}
```

等同于

```
class A
{
    public static int X = 1;
    public static int Y;
    public static int Z = 100;
}
```

### 10.5.1 静态字段和实例字段

当字段声明包含 static 修饰符时，声明引入的字段是*静态字段*。当没有 static 修饰符时，声明引入的字段是*实例字段*。静态字段和实例字段是 C# 支持的多种变量（§5）中的两种，有时分别称为*静态变量*和*实例变量*。

静态字段不是特定实例的一部分；相反，它在封闭类型（§4.4.2）的所有实例之间共享。无论创建多少个封闭类类型的实例，对于关联的应用程序域，静态字段始终只有一个副本。

例如：

```
class C<T>
{
    static int count = 0;
    public C() {
        count++;
    }

    public static int Count {
        get { return count; }
    }
}

class Application
{
    static void Main() {
        C<int> x1 = new C<int>();
        Console.WriteLine(C<int>.Count); // Prints 1

        C<double> x2 = new C<double>();
        Console.WriteLine(C<int>.Count); // Prints 1

        C<int> x3 = new C<int>();
        Console.WriteLine(C<int>.Count); // Prints 2
    }
}
```

实例字段属于一个实例。具体来说，类的每个实例都包含该类所有实例字段的独立集合。

当以 E.M 形式（§7.6.4）的成员访问中引用字段时，如果 M 是静态字段，E 必须表示包含 M 的类型；如果 M 是实例字段，E 必须表示包含 M 的类型的一个实例。

静态成员和实例成员之间的差异在 §10.3.7 中进一步讨论。

### 10.5.2 只读字段

当*字段声明*包含*readonly* 修饰符时，声明引入的字段是只读字段。对只读字段的直接赋值只能作为该声明的一部分，或在同一类的实例构造函数或静态构造函数中进行。（在这些上下文中，可以多次对只读字段赋值。）具体来说，对只读字段的直接赋值仅在以下上下文中允许：

- 在引入字段的变量声明符中（在声明中包含变量初始化器）。
- 对于实例字段，在包含字段声明的类的实例构造函数中；对于静态字段，在包含字段声明的类的静态构造函数中。这些也是将只读字段作为 out 或 ref 参数传递的唯一有效上下文。

在任何其他上下文中尝试对只读字段赋值或将其作为 out 或 ref 参数传递都是编译时错误。

> > **弗拉基米尔·列舍特尼科夫** 仅可在实例构造函数中为 this 对象的实例只读字段赋值，而不能为同一类型的任何其他对象的字段赋值：
> >
> > ```csharp
> > class A
> > {
> >     readonly int x;
> >
> >     A(A a)
> >     {
> >         this.x = 1; // Okay
> >         a.x = 1; // Error CS0191: A read-only field
> >                  // cannot be assigned to
> >     }
> > }
> > ```
> >
> > 此外，即使匿名函数位于构造函数内，也不能在其中对只读字段赋值（或将其作为 ref 或 out 参数传递）。

#### 10.5.2.1 使用静态只读字段表示常量

当需要为常量值提供符号名称，但该值的类型不允许在 const 声明中使用，或该值无法在编译时计算时，静态只读字段很有用。在示例中

```csharp
public class Color
{
    public static readonly Color Black = new Color(0, 0, 0);
    public static readonly Color White = new Color(255, 255, 255);
    public static readonly Color Red = new Color(255, 0, 0);
    public static readonly Color Green = new Color(0, 255, 0);
    public static readonly Color Blue = new Color(0, 0, 255);

    private byte red, green, blue;

    public Color(byte r, byte g, byte b) {
        red = r;
        green = g;
        blue = b;
    }
}
```

Black、White、Red、Green 和 Blue 成员不能声明为 const 成员，因为它们的值无法在编译时计算。将其声明为 static readonly 具有几乎相同的效果。

#### 10.5.2.2 常量和静态只读字段的版本控制

常量和只读字段具有不同的二进制版本控制语义。当表达式引用常量时，常量的值在编译时获得，但当


一个表达式引用只读字段时，该字段的值直到运行时才会被获取。考虑一个由两个独立程序组成的应用程序：

```
using System;
namespace Program1
{
    public class Utils
    {
        public static readonly int X = 1;
    }
}
namespace Program2
{
    class Test
    {
        static void Main() {
            Console.WriteLine(Program1.Utils.X);
        }
    }
}
```

Program1 和 Program2 命名空间表示两个分别编译的程序。因为 Program1.Utils.X 被声明为静态只读字段，Console.WriteLine 语句输出的值在编译时未知，而是在运行时获取。因此，如果 X 的值发生更改并且重新编译了 Program1，则即使未重新编译 Program2，Console.WriteLine 语句也会输出新值。但是，如果 X 是常量，则 X 的值将在编译 Program2 时获取，并且在重新编译 Program2 之前不会受到 Program1 中更改的影响。

> BILL WAGNER 此讨论证明了为什么通常应优先使用 readonly 而非 const。

> JON SKEET 虽然我大体同意 Bill 的观点，即通常应优先使用 readonly，但在某些情况下 const 也有其好处。由常量组成的表达式可以在编译时求值，而不是在每次访问时重新计算。对于计算字符串常量的情况，这种做法还可以避免每次求值表达式时都创建新字符串。有些数字确实是自然常量：例如，一秒中的毫秒数，或 int 的最小值。当值绝对不可能更改时，const 是合理的。只要有任何疑问，readonly 更安全。

## 10.5.3 易变字段

当字段声明包含 volatile 修饰符时，该声明引入的字段是 *易变字段*。

对于非易变字段，重排指令的优化技术可能导致多线程程序在未同步访问字段时出现意外且不可预测的结果，例如 lock 语句（§8.12）提供的同步。这些优化可以由编译器、运行时系统或硬件执行。对于易变字段，此类重排优化受到限制：

- 读取易变字段称为 *易变读取*。易变读取具有“获取语义”；也就是说，它保证发生在指令序列中其后的任何内存引用之前。
- 写入易变字段称为 *易变写入*。易变写入具有“释放语义”；也就是说，它保证发生在指令序列中写入指令之前的任何内存引用之后。

这些限制确保所有线程都会按执行顺序观察到任何其他线程执行的易变写入。符合要求的实现不需要提供从所有执行线程看到的易变写入的单一全序。易变字段的类型必须是以下之一：

- *引用类型*。
- 类型 `byte`、`sbyte`、`short`、`ushort`、`int`、`uint`、`char`、`float`、`bool`、`System.IntPtr` 或 `System.UIntPtr`。
- 具有 `byte`、`sbyte`、`short`、`ushort`、`int` 或 `uint` 作为基础类型的 *枚举类型*。

示例

```
using System;
using System.Threading;

class Test
{
    public static int result;
    public static volatile bool finished;

    static void Thread2() {
        result = 143;
        finished = true;
    }

    static void Main() {
        finished = false;
        // Run Thread2() in a new thread
        new Thread(new ThreadStart(Thread2)).Start();
// Wait for Thread2 to signal that it has a
// result by setting finished to true
for (;;) {
    if (finished) {
        Console.WriteLine("result = {0}", result);
        return;
    }
}
}
```

产生以下输出：

result = 143

在此示例中，Main 方法启动一个新线程来运行 Thread2 方法。该方法将一个值存储到名为 result 的非易变字段，然后将 true 存储到易变字段 finished。主线程等待 finished 字段设置为 true，然后读取 result 字段。由于 finished 已声明为易变，主线程必须从 result 字段读取值 143。如果 finished 字段未声明为易变，则允许对 result 的存储在对 finished 的存储之后才对主线程可见，因此主线程可能从 result 字段读取值 0。将 finished 声明为易变字段可防止任何此类不一致。

> **JOSEPH ALBAHARI** 始终在 lock 语句（§8.12）内访问的字段不需要使用 volatile 关键字声明。因此，运行时必须确保 Monitor.Enter 和 Monitor.Exit 之间使用的字段的任何排序优化都不超出这些语句的范围。

> **JON SKEET** 无锁并发代码很难写正确。易变性的精确保证很难推理，使得代码在阅读时远非显然正确。我倾向于将低级无锁代码的细节留给专家，而是更倾向于构建在专家编写的更高级别库之上。当然，规范为这些专家详细说明行为仍然很重要。

## 10.5.4 字段初始化

字段的初始值（无论是静态字段还是实例字段）是该字段类型的默认值（§5.2）。在发生此默认初始化之前，不可能观察到字段的值；因此字段永远不会“未初始化”。示例

```
using System;
class Test
{
    static bool b;
    int i;
    static void Main() {
        Test t = new Test();
        Console.WriteLine("b = {0}, i = {1}", b, t.i);
    }
}
```

产生输出

b = False, i = 0

因为 b 和 i 都会自动初始化为默认值。

## 10.5.5 变量初始化器

字段声明可以包含变量初始化器。对于静态字段，变量初始化器对应在类初始化期间执行的赋值语句。对于实例字段，变量初始化器对应在创建类实例时执行的赋值语句。

示例

```
using System;
class Test
{
    static double x = Math.Sqrt(2.0);
    int i = 100;
    string s = "Hello";
    static void Main() {
        Test a = new Test();
        Console.WriteLine("x = {0}, i = {1}, s = {2}", x, a.i, a.s);
    }
}
```

产生输出

x = 1.4142135623731, i = 100, s = Hello

因为当静态字段初始化器执行时会对 x 进行赋值，而当实例字段初始化器执行时会对 i 和 s 进行赋值。

§10.5.4 中描述的默认值初始化适用于所有字段，包括带有变量初始化器的字段。因此，在初始化类时，该类中的所有静态字段首先初始化为默认值，然后按文本顺序执行静态字段初始化器。同样，在创建类实例时，该实例中的所有实例字段首先初始化为默认值，然后按文本顺序执行实例字段初始化器。

有可能在默认值状态下观察到带有变量初始化器的静态字段，但作为一种风格，强烈不鼓励这样做。示例

```
using System;

class Test
{
    static int a = b + 1;
    static int b = a + 1;

    static void Main() {
        Console.WriteLine("a = {0}, b = {1}", a, b);
    }
}
```

表现出此行为。尽管 a 和 b 存在循环定义，但程序是有效的。它产生以下输出

a = 1, b = 2

因为静态字段 a 和 b 在其初始化器执行前先初始化为 0（int 的默认值）。当 a 的初始化器运行时，b 的值为零，因此 a 初始化为 1。当 b 的初始化器运行时，a 的值已经是 1，因此 b 初始化为 2。

> BILL WAGNER 当静态变量在多个源文件的 partial 类中声明时，这种情况更容易理解。此外，由于你不知道源文件将以什么顺序包含，因此无法知道哪个变量会先被初始化。

### 10.5.5.1 静态字段初始化

类的静态字段变量初始化器对应一系列按其在类声明中出现的文本顺序执行的赋值。如果类中存在静态构造函数（§10.12），则静态字段初始化器的执行发生在执行该静态构造函数之前。否则，静态字段初始化器


在该类的静态字段首次使用之前，于实现相关的时间执行。示例

```
using System;
class Test
{
    static void Main() {
        Console.WriteLine("{0} {1}", B.Y, A.X);
    }
    public static int F(string s) {
        Console.WriteLine(s);
        return 1;
    }
}
class A
{
    public static int X = Test.F("Init A");
}
class B
{
    public static int Y = Test.F("Init B");
}
```

might produce either this output:

Init A
Init B
1 1

or this output:

Init B
Init A
1 1

The variation is possible because the execution of X's initializer and Y's initializer could occur in either order; they are constrained only to occur before the references to those fields. However, in the example

```
using System;
class Test
{
    static void Main() {
        Console.WriteLine("{0} {1}", B.Y, A.X);
    }
    public static int F(string s) {
        Console.WriteLine(s);
        return 1;
    }
}
class A
{
    static A() {}
    public static int X = Test.F("Init A");
}
class B
{
    static B() {}
    public static int Y = Test.F("Init B");
}
```

the output must be

Init B
Init A
1 1

because the rules for when static constructors execute (as defined in §10.12) provide that B's static constructor (and hence B's static field initializers) must run before A's static constructor and field initializers.

### 10.5.5.2 实例字段初始化

The instance field variable initializers of a class correspond to a sequence of assignments that are executed immediately upon entry to any one of the instance constructors (§10.11.1) of that class. The variable initializers are executed in the textual order in which they appear in the class declaration. The class instance creation and initialization process is described further in §10.11.

A variable initializer for an instance field cannot reference the instance being created. Thus it is a compile-time error to reference this in a variable initializer, because it is a compile-time error for a variable initializer to reference any instance member through a simple-name.

In the example

```
class A
{
    int x = 1;
    int y = x + 1; // Error: reference to instance member of this
}
```

the variable initializer for y results in a compile-time error because it references a member of the instance being created.

## 10.6 方法

A *method* is a member that implements a computation or action that can be performed by an object or class. Methods are declared using *method-declarations*:

```
method-declaration:
    method-header method-body

method-header:
    attributes_opt method-modifiers_opt partial return-type member-name
    type-parameter-list_opt ( formal-parameter-list_opt )
    type-parameter-constraints-clauses_opt

method-modifier:
    method-modifier
    method-modifiers method-modifier

method-modifier:
    new
    public
    protected
    internal
    private
    static
    virtual
    sealed
    override
    abstract
    extern

return-type:
    type
    void

member-name:
    identifier
    interface-type . identifier

method-body:
    block
    ;
```

A method-declaration may include a set of attributes (§17) and a valid combination of the four access modifiers (§10.3.5) and the new (§10.3.4), static (§10.6.2), virtual (§10.6.3), override (§10.6.4), sealed (§10.6.5), abstract (§10.6.6), and extern (§10.6.7) modifiers.

A declaration has a valid combination of modifiers if all of the following are true:

- The declaration includes a valid combination of access modifiers (§10.3.5).
- The declaration does not include the same modifier multiple times.
- The declaration includes at most one of the following modifiers: static, virtual, and override.
- The declaration includes at most one of the following modifiers: new and override.
- If the declaration includes the abstract modifier, then the declaration does not include any of the following modifiers: static, virtual, sealed, or extern.
- If the declaration includes the private modifier, then the declaration does not include any of the following modifiers: virtual, override, or abstract.
- If the declaration includes the sealed modifier, then the declaration also includes the override modifier.
- If the declaration includes the partial modifier, then it does not include any of the following modifiers: new, public, protected, internal, private, virtual, sealed, override, abstract, or extern.

The return-type of a method declaration specifies the type of the value computed and returned by the method. The return-type is void if the method does not return a value. If the declaration includes the partial modifier, then the return type must be void.

The member-name specifies the name of the method. Unless the method is an explicit interface member implementation (§13.4.1), the member-name is simply an identifier. For an explicit interface member implementation, the member-name consists of an interface-type followed by a "." and an identifier.

The optional type-parameter-list specifies the type parameters of the method (§10.1.3). If a type-parameter-list is specified, the method is a generic method. If the method has an extern modifier, a type-parameter-list cannot be specified.

The optional formal-parameter-list specifies the parameters of the method (§10.6.1).

The optional type-parameter-constraints-clauses specify constraints on individual type parameters (§10.1.5) and may be specified only if a type-parameter-list is also supplied, and if the method does not have an override modifier.

The return-type and each of the types referenced in the formal-parameter-list of a method must be at least as accessible as the method itself (§3.5.4).

For abstract and extern methods, the method-body consists simply of a semicolon. For partial methods, the method-body may consist of either a semicolon or a block. For all other methods, the method-body consists of a block, which specifies the statements to execute when the method is invoked.

The name, the type parameter list, and the formal parameter list of a method define the signature (§3.6) of the method. Specifically, the signature of a method consists of its name, the number of type parameters, and the number, modifiers, and types of its formal parameters. For these purposes, any type parameter of the method that occurs in the type of a formal parameter is identified not by its name, but rather by its ordinal position in the type argument list of the method. The return type is not part of a method's signature, nor are the names of the type parameters or the formal parameters.

The name of a method must differ from the names of all other nonmethods declared in the same class. In addition, the signature of a method must differ from the signatures of all other methods declared in the same class, and two methods declared in the same class may not have signatures that differ solely by ref and out.

The method's type-parameters are in scope throughout the method-declaration, and can be used to form types throughout that scope in return-type, method-body, and type-parameter-constraints-clauses but not in attributes.

All formal parameters and type parameters must have different names.

### 10.6.1 方法参数

The parameters of a method, if any, are declared by the method's formal-parameter-list.

```
formal-parameter-list:
    fixed-parameters
    fixed-parameters , parameter-array
    parameter-array

fixed-parameters:
    fixed-parameter
    fixed-parameters , fixed-parameter

fixed-parameter:
    attributes_opt parameter-modifier_opt type identifier default-argument_opt

default-argument:
    = expression
```

```
parameter-modifier:
    ref
    out
    this
```

```
parameter-array:
    attributes_opt params array-type identifier
```

The formal parameter list consists of one or more comma-separated parameters, of which only the last may be a parameter-array.

A fixed-parameter consists of an optional set of attributes (§17); an optional ref, out, or this modifier; a type; an identifier; and an optional default-argument. Each fixed-parameter declares a parameter of the given type with the given name. The this modifier designates the method as an extension method and is allowed only on the first parameter of a static method. Extension methods are further described in §10.6.9.

A fixed-parameter with a default-argument is known as an *optional parameter*, whereas a fixed-parameter without a default-argument is a *required parameter*. A required parameter may not appear after an optional parameter in a formal-parameter-list.

> **CHRISTIAN NAGEL** Attention must be paid to optional parameters in regard to versioning. The compiler takes default arguments and adds them to the caller in the assembly of the caller. If the default argument changes to a new value with a new version of the code, the caller still contains the old value if the code is not recompiled.

A ref or out parameter cannot have a default-argument. The expression in a default-argument must be one of the following:

- A constant-expression.
- An expression of the form new S(), where S is a value type.
- An expression of the form default(S), where S is a value type.

The expression must be implicitly convertible by an identity or nullable conversion to the type of the parameter.

If optional parameters occur in an implementing partial method declaration (§10.2.7), in an explicit interface member implementation (§13.4.1), or in a single-parameter indexer declaration (§10.9), the compiler should give a warning, since these members can never be invoked in a way that permits arguments to be omitted.





参数数组由一组可选的属性（§17）、params 修饰符、数组类型和标识符组成。参数数组声明一个带有给定名称的给定数组类型的单个参数。参数数组的数组类型必须是一维数组类型（§12.1）。在方法调用中，参数数组允许指定一个给定数组类型的单个实参，或零个或多个数组元素类型的实参。参数数组在 §10.6.1.4 中进一步描述。

参数数组可以出现在可选参数之后，但不能有默认值——省略参数数组的实参反而会导致创建一个空数组。

以下示例说明了不同种类的参数：

```
public void M(
    ref int i,
    decimal d,
    bool b = false,
    bool? o = null,
    string s = "Hello",
    object o = null,
    T t = default(T),
    params int[] a
)
```

在 M 的形式参数列表中，i 是必需的 ref 参数；d 是必需的值参数；b、s、o 和 t 是可选值参数；a 是参数数组。

方法声明为参数、类型参数和局部变量创建单独的声明空间。名称通过方法的类型参数列表和形式参数列表以及方法块中的局部变量声明引入此声明空间。方法声明空间中的两个成员不能具有相同的名称。方法声明空间与嵌套声明空间的局部变量声明空间不能包含同名元素。

方法调用（§7.6.5.1）为方法的形式参数和局部变量创建特定于该调用的副本，调用的实参列表将值或变量引用分配给新创建的形式参数。在方法块中，可以通过简单名称表达式（§7.6.2）中的标识符引用形式参数。

有四种形式参数：

- 值参数，未声明任何修饰符。
- 引用参数，使用 ref 修饰符声明。
- 输出参数，使用 out 修饰符声明。
- 参数数组，使用 params 修饰符声明。

如 §3.6 中所述，ref 和 out 修饰符是方法签名的一部分，但 params 修饰符不是。

### 10.6.1.1 值参数

未声明任何修饰符的参数是值参数。值参数对应一个局部变量，其初始值来自方法调用中提供的相应实参。

当形式参数是值参数时，方法调用中的相应实参必须是可以隐式转换（§6.1）到形式参数类型的表达式。

方法可以为值参数赋予新值。此类赋值仅影响值参数所表示的本地存储位置；它们对方法调用中给出的实际实参没有影响。

### 10.6.1.2 引用参数

使用 ref 修饰符声明的参数是引用参数。与值参数不同，引用参数不创建新的存储位置。相反，引用参数表示与方法调用中作为实参给出的变量相同的存储位置。

当形式参数是引用参数时，方法调用中的相应实参必须由关键字 ref 后跟与形式参数类型相同的变量引用（§5.3.3）组成。变量在作为引用参数传递之前必须已被确定赋值。

在方法中，引用参数始终被视为已确定赋值。

声明为迭代器（§10.14）的方法不能有引用参数。

示例

```
using System;

class Test
{
    static void Swap(ref int x, ref int y) {
        int temp = x;
        x = y;
        y = temp;
    }

    static void Main() {
        int i = 1, j = 2;
        Swap(ref i, ref j);
        Console.WriteLine("{0} = {1}", i, j);
    }
}
```

生成以下输出：

```
i = 2, j = 1
```

对于 Main 中对 Swap 的调用，x 表示 i，y 表示 j。因此，该调用的效果是交换 i 和 j 的值。

在接受引用参数的方法中，多个名称可能表示同一存储位置。在示例中

```
class A
{
    string s;

    void F(ref string a, ref string b) {
        s = "One";
        a = "Two";
        b = "Three";
    }

    void G() {
        F(ref s, ref s);
    }
}
```

在 G 中对 F 的调用为 a 和 b 都传递了对 s 的引用。因此，对于该调用，名称 s、a 和 b 都引用同一存储位置，三个赋值都修改了实例字段 s。

### 10.6.1.3 输出参数

使用 out 修饰符声明的参数是输出参数。与引用参数类似，输出参数不创建新的存储位置。相反，输出参数表示与方法调用中作为实参给出的变量相同的存储位置。

当形式参数是输出参数时，方法调用中的相应实参必须由关键字 out 后跟与形式参数类型相同的变量引用（§5.3.3）组成。变量在作为输出参数传递之前不必已被确定赋值，但在将变量作为输出参数传递的调用之后，该变量被视为已确定赋值。

在方法中，就像局部变量一样，输出参数最初被视为未赋值，并且在使用其值之前必须已被确定赋值。

方法的每个输出参数必须在方法返回之前已被确定赋值。

声明为分部方法（§10.2.7）或迭代器（§10.14）的方法不能有输出参数。

输出参数通常用于生成多个返回值的方法。

> **比尔·瓦格纳** 当然，你可以创建一个结构体或类来返回多个值，这样就不需要输出参数了。此外，新的 Tuple<> 泛型类可以用于返回多个值。

> **乔恩·斯基特** 比尔观点的一个例子可能是 .NET Framework 中的 int.TryParse。它实际上返回两个值：解析后的整数和一个布尔标志，用于指示操作是否成功。C# 中的可空值类型已经提供了完全相同的组合，因此当前的方法签名：
> bool TryParse(string s, out int result)
> 本可以改为：
> int? TryParse(string s)
> 类似的调用（如 decimal.TryParse 等等）也是如此。

例如：

```
using System;

class Test
{
    static void SplitPath(string path, out string dir, out string name) {
        int i = path.Length;
        while (i > 0) {
            char ch = path[i - 1];
            if (ch == '\\' || ch == '/' || ch == ':') break;
            i--;
        }
        dir = path.Substring(0, i);
        name = path.Substring(i+1);
    }

    static void Main() {
        string dir, name;
        SplitPath(@"C:\Windows\System\hello.txt", out dir, out name);
        Console.WriteLine(dir);
        Console.WriteLine(name);
    }
}
```

该示例生成以下输出：

```
c:\Windows\System\
hello.txt
```

请注意，dir 和 name 变量在传递给 SplitPath 之前可以未赋值，并且在调用之后被视为已确定赋值。

### 10.6.1.4 参数数组

使用 params 修饰符声明的参数是参数数组。如果形式参数列表包含参数数组，则它必须是列表中的最后一个参数，并且必须是一维数组类型。例如，类型 string[] 和 string[][] 可用作参数数组的类型，但类型 string[,] 不行。无法将 params 修饰符与 ref 和 out 修饰符组合。

参数数组允许在方法调用中以两种方式之一指定实参：

- 为参数数组给出的实参可以是可以隐式转换（§6.1）到参数数组类型的单个表达式。在这种情况下，参数数组的行为与值参数完全相同。
- 或者，调用可以为参数数组指定零个或多个实参，其中每个实参都是可以隐式转换（§6.1）到参数数组元素类型的表达式。在这种情况下，调用会创建一个参数数组类型的实例，其长度与实参数量相对应，使用给定的实参值初始化数组实例的元素，并将新创建的数组实例用作实际实参。

除了允许调用中具有可变数量的实参之外，参数数组与同类型的值参数（§10.6.1.1）完全等效。

示例

```
using System;
class Test
{
    static void F(params int[] args) {
        Console.Write("Array contains {0} elements:", args.Length);
        foreach (int i in args)
            Console.Write(" {0}", i);
        Console.WriteLine();
    }
}
```





```
static void Main() {
    int[] arr = {1, 2, 3};
    F(arr);
    F(10, 20, 30, 40);
    F();
}
```

produces the following output:

```
Array contains 3 elements: 1 2 3
Array contains 4 elements: 10 20 30 40
Array contains 0 elements:
```

The first invocation of F simply passes the array a as a value parameter. The second invocation of F automatically creates a four-element int[] with the given element values and passes that array instance as a value parameter. Likewise, the third invocation of F creates a zero-element int[] and passes that instance as a value parameter. The second and third invocations are precisely equivalent to writing

```
F(new int[] {10, 20, 30, 40});
F(new int[] {});
```

When performing overload resolution, a method with a parameter array may be applicable either in its normal form or in its expanded form (§7.5.3.1). The expanded form of a method is available only if the normal form of the method is not applicable and only if a method with the same signature as the expanded form is not already declared in the same type.

### 示例

```
using System;

class Test
{
    static void F(params object[] a) {
        Console.WriteLine("F(object[])");
    }

    static void F() {
        Console.WriteLine("F()");
    }

    static void F(object a0, object a1) {
        Console.WriteLine("F(object,object)");
    }

    static void Main() {
        F();
        F(1);
        F(1, 2);
        F(1, 2, 3);
        F(1, 2, 3, 4);
    }
}
```

produces the following output:

```
F();
F(object[]);
F(object,object);
F(object[]);
F(object[]);
```

> **BILL WAGNER** 你创建的可能适用的方法越多，为用户带来的麻烦就越多。编译器的更多歧义也会为你的客户端开发人员带来更多歧义。

In the example, two of the possible expanded forms of the method with a parameter array are already included in the class as regular methods. These expanded forms are, therefore, not considered when performing overload resolution, and the first and third method invocations select the regular methods. When a class declares a method with a parameter array, it is not uncommon to also include some of the expanded forms as regular methods. By doing so, it is possible to avoid the allocation of an array instance that occurs when an expanded form of a method with a parameter array is invoked.

When the type of a parameter array is object[], a potential ambiguity arises between the normal form of the method and the expanded form for a single object parameter. The reason for the ambiguity is that an object[] is itself implicitly convertible to type object. The ambiguity presents no problem, however, since it can be resolved by inserting a cast if needed.

### 示例

```
using System;

class Test
{
    static void F(params object[] args) {
        foreach (object o in args) {
            Console.Write(o.GetType().FullName);
            Console.Write(" ");
        }
        Console.WriteLine();
    }

    static void Main() {
        object[] a = {1, "Hello", 123.456};
        object o = a;
        F(a);
        F((object)a);
        F(o);
        F((object[])o);
    }
}
```

produces the following output:

```
System.Int32 System.String System.Double
System.Object[]
System.Object[]
System.Int32 System.String System.Double
```

In the first and last invocations of F, the normal form of F is applicable because an implicit conversion exists from the argument type to the parameter type (both are of type object[]). Thus overload resolution selects the normal form of F, and the argument is passed as a regular value parameter. In the second and third invocations, the normal form of F is not applicable because no implicit conversion exists from the argument type to the parameter type (type object cannot be implicitly converted to type object[]). However, the expanded form of F is applicable, so it is selected by overload resolution. As a result, a one-element object[] is created by the invocation, and the single element of the array is initialized with the given argument value (which itself is a reference to an object[]).

## 10.6.2 静态方法和实例方法

When a method declaration includes a static modifier, that method is said to be a static method. When no static modifier is present, the method is said to be an instance method.

A static method does not operate on a specific instance, and it is a compile-time error to refer to this in a static method.

An instance method operates on a given instance of a class, and that instance can be accessed as this (§7.6.7).

When a method is referenced in a member-access (§7.6.4) of the form E.M, if M is a static method, E must denote a type containing M; if M is an instance method, E must denote an instance of a type containing M.

The differences between static and instance members are discussed further in §10.3.7.

## 10.6.3 虚方法

When an instance method declaration includes a virtual modifier, that method is said to be a virtual method. When no virtual modifier is present, the method is said to be a non-virtual method.

> **BILL WAGNER** 你可以创建虚泛型方法，即使在非泛型类中也是如此。这样做时，任何重写也必须是泛型的。你不能重写特定的实例化。

> **JON SKEET** 私有方法不能是虚方法，尽管有一种情况这样做是有意义的：从其自身容器类派生的嵌套类可以重写它（使用另一个私有方法）。虽然规范禁止这种可能性有点不优雅，但这意味着意外的私有虚方法可以被视为错误——而这是一种更常见的情况。

The implementation of a nonvirtual method is invariant: The implementation is the same whether the method is invoked on an instance of the class in which it is declared or an instance of a derived class. In contrast, the implementation of a virtual method can be superseded by derived classes. The process of superseding the implementation of an inherited virtual method is known as overriding that method (§10.6.4).

In a virtual method invocation, the runtime type of the instance for which that invocation takes place determines the actual method implementation to invoke. In a nonvirtual method invocation, the compile-time type of the instance is the determining factor. In precise terms, when a method named N is invoked with an argument list A on an instance with a compile-time type C and a runtime type R (where R is either C or a class derived from C), the invocation is processed as follows:

- First, overload resolution is applied to C, N, and A to select a specific method M from the set of methods declared in and inherited by C. This is described in §7.6.5.1.
- Then, if M is a nonvirtual method, M is invoked.
- Otherwise, M is a virtual method, and the most derived implementation of M with respect to R is invoked.

For every virtual method declared in or inherited by a class, there exists a most derived implementation of the method with respect to that class. The most derived implementation of a virtual method M with respect to a class R is determined as follows:

- If R contains the introducing virtual declaration of M, then it is the most derived implementation of M.
- Otherwise, if R contains an override of M, then it is the most derived implementation of M.
- Otherwise, the most derived implementation of M with respect to R is the same as the most derived implementation of M with respect to the direct base class of R.

The following example illustrates the differences between virtual and nonvirtual methods:

```
using System;

class A
{
    public void F() { Console.WriteLine("A.F"); }
    public virtual void G() { Console.WriteLine("A.G"); }
}

class B : A
{
    new public void F() { Console.WriteLine("B.F"); }
    public override void G() { Console.WriteLine("B.G"); }
}

class Test
{
    static void Main() {
        B b = new B();
        A a = b;
        a.F();
        b.F();
        a.G();
        b.G();
    }
}
```

In the example, A introduces a nonvirtual method F and a virtual method G. The class B introduces a new non-virtual method F, thus hiding the inherited F, and also overrides the inherited method G. The example produces the following output:

```
A.F
B.F
B.G
B.G
```

Notice that the statement a.G() invokes B.G, not A.G. This outcome occurs because the runtime type of the instance (which is B), not the compile-time type of the instance (which is A), determines the actual method implementation to invoke.





由于允许方法隐藏继承的方法，因此一个类可以包含多个具有相同签名的虚方法。这不会产生歧义问题，因为除了最派生的方法之外，其他方法都被隐藏了。在示例中

```
using System;
class A
{
    public virtual void F() { Console.WriteLine("A.F"); }
}
class B: A
{
    public override void F() { Console.WriteLine("B.F"); }
}
class C: B
{
    new public virtual void F() { Console.WriteLine("C.F"); }
}
class D: C
{
    public override void F() { Console.WriteLine("D.F"); }
}
class Test
{
    static void Main() {
        D d = new D();
        A a = d;
        B b = d;
        C c = d;
        a.F();
        b.F();
        c.F();
        d.F();
    }
}
```

C 和 D 类包含两个具有相同签名的虚方法：一个是由 A 引入的，另一个是由 C 引入的。由 C 引入的方法隐藏了从 A 继承的方法。因此，D 中的 override 声明重写了由 C 引入的方法，D 不可能重写由 A 引入的方法。该示例产生以下输出：

```
B.F
B.F
D.F
D.F
D.F
```

请注意，可以通过在未隐藏该方法的不那么派生的类型中访问 D 的实例来调用隐藏的虚方法。

## 10.6.4 Override Methods

当实例方法声明包含 override 修饰符时，该方法称为重写方法。重写方法会重写具有相同签名的继承虚方法。与虚方法声明引入新方法不同，重写方法声明通过为该方法提供新实现来特化现有的继承虚方法。

被 override 声明重写的方法称为被重写的基方法。对于在类 C 中声明的重写方法 M，被重写的基方法是通过检查 C 的每个基类类型来确定的，从 C 的直接基类类型开始，继续检查每个后续的直接基类类型，直到在给定的基类类型中找到至少一个可访问的方法，该方法在进行类型参数替换后与 M 具有相同的签名。为了定位被重写的基方法，如果方法是 public、protected、protected internal，或者是 internal 且在与 C 相同的程序中声明，则该方法被视为可访问。

对于 override 声明，除非以下所有条件均为 true，否则会发生编译时错误：

- 可以按上述方式定位重写基方法。
- 恰好存在一个这样的被重写基方法。此限制仅在基类类型是构造类型且类型参数替换使两个方法的签名相同时才生效。
- 被重写的基方法是虚方法、抽象方法或重写方法。换句话说，被重写的基方法不能是静态方法或非虚方法。
- 被重写的基方法不是 sealed 方法。
- 重写方法和被重写的基方法具有相同的返回类型。
- override 声明和被重写的基方法具有相同的声明可访问性。换句话说，override 声明不能更改虚方法的可访问性。但是，如果被重写的基方法是 protected internal 且在与包含 override 方法的程序集不同的程序集中声明，则 override 方法的声明可访问性必须是 protected。
- override 声明不指定 type-parameter-constraints-clauses。相反，约束是从被重写的基方法继承的。请注意，被重写方法中的类型参数约束可能在继承的约束中被类型参数替换。这可能导致在显式指定时不合法的约束，例如值类型或 sealed 类型。

以下示例演示了重写规则如何适用于泛型类：

```
abstract class C<T>
{
    public virtual T F() {...}
    public virtual C<T> G() {...}
    public virtual void H(C<T> x) {...}
}

class D: C<string>
{
    public override string F() {...} // Okay
    public override C<string> G() {...} // Okay
    public override void H(C<T> x) {...} // Error: should be C<string>
}

class E<T,U>: C<U>
{
    public override U F() {...} // Okay
    public override C<U> G() {...} // Okay
    public override void H(C<T> x) {...} // Error: should be C<U>
}
```

override 声明可以使用 base-access (§7.6.8) 访问被重写的基方法。在示例中

```
class A
{
    int x;

    public virtual void PrintFields() {
        Console.WriteLine("x = {0}", x);
    }
}

class B: A
{
    int y;

    public override void PrintFields() {
        base.PrintFields();
        Console.WriteLine("y = {0}", y);
    }
}
```

B 中的 base.PrintFields() 调用会调用在 A 中声明的 PrintFields 方法。base-access 会禁用虚调用机制，并简单地将基方法视为非虚方法。如果 B 中的调用写成 ((A)this).PrintFields()，它将递归调用在 B 中声明的 PrintFields 方法，而不是在 A 中声明的方法，因为 PrintFields 是虚方法，而 ((A)this) 的运行时类型是 B。

只有包含 override 修饰符，方法才能重写另一个方法。在所有其他情况下，与继承方法具有相同签名的方法只是隐藏继承的方法。在示例中

```
class A
{
    public virtual void F() { }
}
class B: A
{
    public virtual void F() { }     // Warning: hiding inherited F()
}
```

B 中的 F 方法不包含 override 修饰符，因此不会重写 A 中的 F 方法。相反，B 中的 F 方法隐藏了 A 中的方法，并且会报告警告，因为声明不包含 new 修饰符。

在示例中

```
class A
{
    public virtual void F() { }
}
class B: A
{
    new private void F() { }     // Hides A.F within body of B
}
class C: B
{
    public override void F() { }     // Okay: overrides A.F
}
```

B 中的 F 方法隐藏了从 A 继承的虚 F 方法。由于 B 中的新 F 具有 private 访问权限，其作用域仅包括 B 的类体，不扩展到 C。因此，C 中的 F 声明被允许重写从 A 继承的 F。

## 10.6.5 Sealed Methods

当实例方法声明包含 sealed 修饰符时，该方法称为 sealed 方法。如果实例方法声明包含 sealed 修饰符，则还必须包含 override 修饰符。使用 sealed 修饰符可防止派生类进一步重写该方法。

在示例中

```
using System;
class A
{
    public virtual void F() {
        Console.WriteLine("A.F");
    }
    public virtual void G() {
        Console.WriteLine("A.G");
    }
}
class B: A
{
    sealed override public void F() {
        Console.WriteLine("B.F");
    }
    override public void G() {
        Console.WriteLine("B.G");
    }
}
class C: B
{
    override public void G() {
        Console.WriteLine("C.G");
    }
}
```

类 B 提供两个重写方法：一个带有 sealed 修饰符的 F 方法和一个不带的 G 方法。类 B 使用 sealed 修饰符可防止类 C 进一步重写 F。

> **克里斯·塞尔斯** 当我想要从一个类派生时，如果该类是 sealed 或其中的方法是 sealed，这会让我抓狂，因为这些限制限制了我使用该类的方式。
>
> 当我想要构建一个基类时，我希望它尽可能被锁定，以便我可以测试我想要支持的可能派生场景。我不想被困在支持某个客户所做的、我从未打算支持的疯狂事情中。
>
> 与软件设计中的所有事物一样，使用 sealed 修饰符需要权衡。除非不得不使用，否则我倾向于避免使用 sealed 关键字。如果客户搞出了疯狂的事情，嗯，这正是让事情变得有趣的地方。





## 10.6.6 抽象方法

当实例方法声明包含 abstract 修饰符时，该方法称为 *抽象方法*。虽然抽象方法隐式也是虚方法，但它不能带有 virtual 修饰符。

抽象方法声明引入一个新的虚方法，但不提供该方法的实现。相反，非抽象派生类需要通过重写该方法来提供自己的实现。因为抽象方法不提供实际实现，抽象方法的 *方法体* 仅由一个分号组成。

抽象方法声明仅允许在抽象类中（§10.1.1.1）。

```
public abstract class Shape
{
    public abstract void Paint(Graphics g, Rectangle r);
}

public class Ellipse: Shape
{
    public override void Paint(Graphics g, Rectangle r) {
        g.DrawEllipse(r);
    }
}

public class Box: Shape
{
    public override void Paint(Graphics g, Rectangle r) {
        g.DrawRect(r);
    }
}
```

Shape 类定义了可以自行绘制的几何形状对象的抽象概念。Paint 方法是抽象的，因为没有有意义的默认实现。Ellipse 和 Box 类是 Shape 的具体实现。因为这些类是非抽象的，它们需要重写 Paint 方法并提供实际实现。

对抽象方法进行 *基访问*（§7.6.8）是编译时错误。在示例中

```
abstract class A
{
    public abstract void F();
}
```

```
class B: A
{
    public override void F() {
        base.F(); // Error: base.F is abstract
    }
}
```

对 base.F() 调用报告编译时错误，因为它引用了抽象方法。

抽象方法声明允许重写虚方法。这使抽象类能够强制在派生类中重新实现该方法，并使该方法的原始实现不可用。在示例中

```
using System;

class A
{
    public virtual void F() {
        Console.WriteLine("A.F");
    }
}

abstract class B: A
{
    public abstract override void F();
}

class C: B
{
    public override void F() {
        Console.WriteLine("C.F");
    }
}
```

类 A 声明一个虚方法，类 B 用抽象方法重写此方法，类 C 重写抽象方法以提供自己的实现。

> **马雷克·萨法尔** 抽象方法没有可见性限制，除了它们不能是私有的。当有人意外在公共抽象类中声明内部抽象方法时，这种访问选择可能会引起麻烦；这样的类，即使声明为公共，也不能在类程序集之外使用。

## 10.6.7 外部方法

当方法声明包含 extern 修饰符时，该方法称为外部方法。外部方法在外部实现，通常使用 C# 以外的语言。因为外部方法声明不提供实际实现，外部方法的 *方法体* 仅由一个分号组成。外部方法不能是泛型方法。

`extern` 修饰符通常与 `DllImport` 特性（§17.5.1）一起使用，允许外部方法由动态链接库（DLL）实现。执行环境可能支持其他机制，以提供外部方法的实现。

当外部方法包含 `DllImport` 特性时，方法声明还必须包含 `static` 修饰符。此示例演示了 `extern` 修饰符和 `DllImport` 特性的用法：

```
using System.Text;
using System.Security.Permissions;
using System.Runtime.InteropServices;

class Path
{
    [DllImport("kernel32", SetLastError=true)]
    static extern bool CreateDirectory(string name, SecurityAttribute sa);

    [DllImport("kernel32", SetLastError=true)]
    static extern bool RemoveDirectory(string name);

    [DllImport("kernel32", SetLastError=true)]
    static extern int GetCurrentDirectory(int bufSize, StringBuilder buf);

    [DllImport("kernel32", SetLastError=true)]
    static extern bool SetCurrentDirectory(string name);
}
```

## 10.6.8 分部方法

当方法声明包含 `partial` 修饰符时，该方法称为 _分部方法_。分部方法只能作为分部类型（§10.2）的成员声明，并受到多项限制。分部方法在 §10.2.7 中进一步描述。

## 10.6.9 扩展方法

当方法的第一个参数包含 `this` 修饰符时，该方法称为 _扩展方法_。扩展方法只能在非泛型、非嵌套的静态类中声明。扩展方法的第一个参数除了 `this` 外不能有其他修饰符，且参数类型不能是指针类型。

> **彼得·塞斯托夫** 参数类型也不能是 dynamic（虽然那实际上只是 object）。但它可以是 T，其中 T 是扩展方法的类型参数，如下所示：
>
> public static void Foo<T>(this T x) { ... }
>
> 这可能很有用，尤其是当 T 有类型约束且有更多参数的类型涉及 T 时。

以下是声明两个扩展方法的静态类示例：

```
using System;
public static class Extensions
{
    public static int ToInt32(this string s) {
        return Int32.Parse(s);
    }
    public static T[] Slice<T>(this T[] source, int index, int count) {
        if (index < 0 || count < 0 || source.Length - index < count)
            throw new ArgumentException();
        T[] result = new T[count];
        Array.Copy(source, index, result, 0, count);
        return result;
    }
}
```

扩展方法是常规静态方法。此外，当其封闭静态类在作用域内时，扩展方法可以使用实例方法调用语法（§7.6.5.2）进行调用，使用接收器表达式作为第一个参数。

以下程序使用上面声明的扩展方法：

```
static class Program
{
    static void Main() {
        string[] strings = { "1", "22", "333", "4444" };
        foreach (string s in Extensions.Slice(strings, 1, 2)) {
            Console.WriteLine(Extensions.ToInt32(s));
        }
    }
}
```

Slice 方法可用于 string[]，ToInt32 方法可用于 string，因为它们已被声明为扩展方法。该程序的含义与以下使用普通静态方法调用的程序相同：

```
static class Program
{
    static void Main() {
        string[] strings = { "1", "22", "333", "4444" };
        foreach (string s in Extensions.Slice(strings, 1, 2)) {
            Console.WriteLine(Extensions.ToInt32(s));
        }
    }
}
```

> **彼得·塞斯托夫** Slice 扩展方法是泛型的：它适用于任何 T 类型的数组，无论 T 是哪个类型参数。您还可以定义涉及类型约束的泛型扩展方法（下面的 Issorted 方法）以及适用于泛型特定类型实例的扩展方法（ConcatWith 方法）。后者还表明，扩展方法当然可以有默认参数（§10.6.1）：
>
> ```csharp
> public static bool Issorted<T>(this IEnumerable<T> xs)
>     where T : IComparable<T>
> {
>     ...
> }
>
> public static string ConcatWith(this IEnumerable<String> xs, string glue = ", ")
> {
>     ...
> }
> ```

> **克里斯·塞尔斯** 一方面，扩展方法是添加类型设计者遗漏的方法的好方法，同时仍然保持语法，仿佛设计者考虑到了您的每一个想法。另一方面，这些方法很容易被滥用。我曾在一个实验系统中看到 object 上的一个扩展方法，这成为我们小组一个持续的笑话，看看我们能否以令人困惑的设计超越它。

> **彼得·塞斯托夫** 这是一个尝试创建最通用扩展方法的方案。对任何对象尝试调用不存在的 tostring 方法（小写 t），无论参数数量和类型如何，都会改为调用此方法：
>
> ```csharp
> public static string tostring(this object x, params object[] args) {
>     return "Make that ToString(), mate!";
> }
> ```
>
> 扩展方法是非虚方法且不重写任何内容；因此，不能通过声明扩展方法来替换现有类型 YourType 的 ToString 方法（大写 T）。以下声明合法但无效。调用 o.ToString() 将使用 Object.ToString() 或重写或隐藏它的某个方法，而不是此方法：
>
> ```csharp
> public static string ToString(this YourType x) { ... }
> ```



## 10.6.10 Method Body

The *method-body* of a method declaration consists of either a *block* or a semicolon.

方法声明的 *方法体* 由 *块* 或分号组成。

Abstract and external method declarations do not provide a method implementation, so their method bodies simply consist of a semicolon. For any other method, the method body is a block (§8.2) that contains the statements to execute when that method is invoked.

抽象方法声明和外部方法声明不提供方法实现，因此它们的方法体仅由分号组成。对于任何其他方法，方法体是一个块 (§8.2)，包含调用该方法时要执行的语句。

When the return type of a method is void, *return* statements (§8.4) in that method's body are not permitted to specify an expression. If execution of the method body of a void method completes normally (that is, if control flows off the end of the method body), that method simply returns to its caller.

当方法的返回类型为 void 时，该方法体中的 *return* 语句 (§8.4) 不得指定表达式。如果 void 方法的方法体正常执行完成（即控制流离开方法体末尾），则该方法只是返回到其调用者。

When the return type of a method is not void, each *return* statement in that method's body must specify an expression that is implicitly convertible to the return type. The end point of the method body of a value-returning method must not be reachable. In other words, in a value-returning method, control is not permitted to flow off the end of the method body.

当方法的返回类型不是 void 时，该方法体中的每个 *return* 语句都必须指定一个可以隐式转换为返回类型的表达式。返回值方法的方法体终点不可达。换句话说，在返回值方法中，不允许控制流离开方法体末尾。

In the example

```
class A
{
    public int F() {}         // Error: return value required
    public int G() {
        return 1;
    }
    public int H(bool b) {
        if (b) return 1;
        else
            return 0;
    }
}
```

在示例中

the value-returning `F` method results in a compile-time error because control can flow off the end of the method body. The `G` and `H` methods are correct because all possible execution paths end in a return statement that specifies a return value.

返回值方法 `F` 会导致编译时错误，因为控制流可以离开方法体末尾。`G` 和 `H` 方法是正确的，因为所有可能的执行路径都以指定返回值的 return 语句结束。

## 10.6.11 Method Overloading

The method overload resolution rules are described in §7.5.2.

方法重载解析规则在 §7.5.2 中描述。

## 10.7 Properties

A *property* is a member that provides access to a characteristic of an object or a class. Examples of properties include the length of a string, the size of a font, the caption of a window, the name of a customer, and so on. Properties are a natural extension of fields—both are named members with associated types, and the syntax for accessing fields and properties is the same. However, unlike fields, properties do not denote storage locations. Instead, properties have *accessors* that specify the statements to be executed when their values are read or written. Properties thus provide a mechanism for associating actions with the reading and writing of an object’s attributes; furthermore, they permit such attributes to be computed.

*属性* 是提供对对象或类特征访问的成员。属性的示例包括字符串的长度、字体的大小、窗口的标题、客户的名称等等。属性是字段的自然扩展——两者都是带有关联类型的命名成员，访问字段和属性的语法相同。但是，与字段不同，属性不表示存储位置。相反，属性具有 *访问器*，用于指定读取或写入其值时要执行的语句。因此，属性提供了一种将操作与对象属性的读取和写入相关联的机制；此外，它们允许此类属性被计算。

Properties are declared using property-declarations:

属性使用 property-declarations 声明：

```
property-declaration:
attributes_opt property-modifiers_opt type member-name { accessor-declarations }

property-modifiers:
property-modifier
property-modifier property-modifier

property-modifier:
new
public
protected
internal
private
static
virtual
sealed
override
abstract
extern

member-name:
identifier
interface-type . identifier
```

A property-declaration may include a set of attributes (§17), a valid combination of the four access modifiers (§10.3.5), and the new (§10.3.4), static (§10.6.2), virtual (§10.6.3), override (§10.6.4), sealed (§10.6.5), abstract (§10.6.6), and extern (§10.6.7) modifiers.

property-declaration 可以包含一组属性 (§17)、四个访问修饰符 (§10.3.5) 的有效组合，以及 new (§10.3.4)、static (§10.6.2)、virtual (§10.6.3)、override (§10.6.4)、sealed (§10.6.5)、abstract (§10.6.6) 和 extern (§10.6.7) 修饰符。

Property declarations are subject to the same rules as method declarations (§10.6) with regard to valid combinations of modifiers.

属性声明在修饰符的有效组合方面受到与方法声明 (§10.6) 相同的规则约束。

The type of a property declaration specifies the type of the property introduced by the declaration, and the member-name specifies the name of the property. Unless the property is an explicit interface member implementation, the member-name is simply an identifier. For an explicit interface member implementation (§13.4.1), the member-name consists of an interface-type followed by a "." and an identifier.

属性声明的类型指定声明所引入的属性的类型，member-name 指定属性的名称。除非属性是显式接口成员实现，否则 member-name 只是一个标识符。对于显式接口成员实现 (§13.4.1)，member-name 由 interface-type、一个 "." 和一个标识符组成。

The type of a property must be at least as accessible as the property itself (§3.5.4).

属性的类型必须至少与属性本身一样可访问 (§3.5.4)。

The accessor-declarations, which must be enclosed in "{" and "}" tokens, declare the accessors (§10.7.2) of the property. The accessors specify the executable statements associated with reading and writing the property.

必须用 "{" 和 "}" 标记括起来的 accessor-declarations 声明属性的访问器 (§10.7.2)。访问器指定与读取和写入属性相关联的可执行语句。

Even though the syntax for accessing a property is the same as that for a field, a property is not classified as a variable. Thus it is not possible to pass a property as a ref or out argument.

尽管访问属性的语法与访问字段的语法相同，但属性不被归类为变量。因此，不可能将属性作为 ref 或 out 参数传递。

When a property declaration includes an extern modifier, the property is said to be an external property. Because an external property declaration provides no actual implementation, each of its accessor-declarations consists of a semicolon.

当属性声明包含 extern 修饰符时，该属性称为外部属性。因为外部属性声明不提供实际实现，因此它的每个 accessor-declarations 都由分号组成。

### 10.7.1 Static and Instance Properties

When a property declaration includes a static modifier, the property is said to be a static property. When no static modifier is present, the property is said to be an instance property.

当属性声明包含 static 修饰符时，该属性称为静态属性。当没有 static 修饰符时，该属性称为实例属性。

A static property is not associated with a specific instance, and it is a compile-time error to refer to this in the accessors of a static property.

静态属性不与特定实例关联，在静态属性的访问器中引用 this 是编译时错误。

An instance property is associated with a given instance of a class, and that instance can be accessed as this (§7.6.7) in the accessors of that property.

实例属性与给定类的实例关联，该实例可以在该属性的访问器中作为 this (§7.6.7) 访问。

When a property is referenced in a member-access (§7.6.4) of the form E.M, if M is a static property, E must denote a type containing M; if M is an instance property, E must denote an instance of a type containing M.

当以 E.M 形式的成员访问 (§7.6.4) 中引用属性时，如果 M 是静态属性，E 必须表示包含 M 的类型；如果 M 是实例属性，E 必须表示包含 M 的类型的实例。

The differences between static and instance members are discussed further in §10.3.7.

静态成员和实例成员之间的差异在 §10.3.7 中进一步讨论。

### 10.7.2 Accessors

The accessor-declarations of a property specify the executable statements associated with reading and writing that property.

属性的 accessor-declarations 指定与读取和写入该属性相关联的可执行语句。

```
accessor-declarations:
    get-accessor-declaration set-accessor-declaration_opt
    set-accessor-declaration get-accessor-declaration_opt

get-accessor-declaration:
    attributes_opt accessor-modifier_opt get accessor-body

set-accessor-declaration:
    attributes_opt accessor-modifier_opt set accessor-body

accessor-modifier:
    protected
    internal
    private
    protected internal
    internal protected

accessor-body:
    block
    ;
```

The accessor declarations consist of a get-accessor-declaration, a set-accessor-declaration, or both. Each accessor declaration consists of the token get or set followed by an optional accessor-modifier and an accessor-body.

访问器声明由 get-accessor-declaration、set-accessor-declaration 或两者组成。每个访问器声明由标记 get 或 set 后跟可选的 accessor-modifier 和 accessor-body 组成。

The use of accessor-modifiers is governed by the following restrictions:

accessor-modifier 的使用受以下限制约束：

- An accessor-modifier may not be used in an interface or in an explicit interface member implementation.
- For a property or indexer that has no override modifier, an accessor-modifier is permitted only if the property or indexer has both a get and set accessor, and then is permitted on only one of those accessors.
- For a property or indexer that includes an override modifier, an accessor must match the accessor-modifier, if any, of the accessor being overridden.
- The accessor-modifier must declare an accessibility that is strictly more restrictive than the declared accessibility of the property or indexer itself. To be precise:
  - If the property or indexer has a declared accessibility of public, the accessor-modifier may be either protected internal, internal, protected, or private.
  - If the property or indexer has a declared accessibility of protected internal, the accessor-modifier may be either internal, protected, or private.
  - If the property or indexer has a declared accessibility of internal or protected, the accessor-modifier must be private.
  - If the property or indexer has a declared accessibility of private, no accessor-modifier may be used.

- 访问器修饰符不能在接口或显式接口成员实现中使用。
- 对于没有 override 修饰符的属性或索引器，仅当该属性或索引器同时具有 get 和 set 访问器时才允许使用访问器修饰符，并且只能在这两个访问器中的一个上使用。
- 对于包含 override 修饰符的属性或索引器，访问器必须与被重写访问器的访问器修饰符（如果有）匹配。
- 访问器修饰符必须声明的可访问性比属性或索引器本身声明的可访问性更严格。具体而言：
  - 如果属性或索引器的声明可访问性为 public，访问器修饰符可以是 protected internal、internal、protected 或 private。
  - 如果属性或索引器的声明可访问性为 protected internal，访问器修饰符可以是 internal、protected 或 private。
  - 如果属性或索引器的声明可访问性为 internal 或 protected，访问器修饰符必须是 private。
  - 如果属性或索引器的声明可访问性为 private，不能使用访问器修饰符。

For abstract and extern properties, the accessor-body for each accessor specified is simply a semicolon. A non-abstract, non-extern property may be an *automatically implemented property*, in which case both get and set accessors must be given, both with a semicolon body (§10.7.3). For the accessors of any other non-abstract, non-extern property, the accessor-body is a block that specifies the statements to be executed when the corresponding accessor is invoked.

对于抽象和外部属性，每个指定访问器的 accessor-body 只是一个分号。非抽象、非外部属性可以是 *自动实现属性*，在这种情况下，必须同时提供 get 和 set 访问器，两者都具有分号主体 (§10.7.3)。对于任何其他非抽象、非外部属性的访问器，accessor-body 是一个块，用于指定调用相应访问器时要执行的语句。

A get accessor corresponds to a parameterless method with a return value of the property type. Except as the target of an assignment, when a property is referenced in an expression, the get accessor of the property is invoked to compute the value of the property (§7.11). The body of a get accessor must conform to the rules for value-returning methods described in §10.6.10. In particular, all return statements in the body of a get accessor must specify an expression that is implicitly convertible to the property type. Furthermore, the end point of a get accessor must not be reachable.

get 访问器对应于返回值为属性类型的无参数方法。除作为赋值目标外，当在表达式中引用属性时，会调用该属性的 get 访问器来计算属性的值 (§7.11)。get 访问器的主体必须符合 §10.6.10 中描述的返回值方法规则。特别是，get 访问器主体中的所有 return 语句都必须指定可以隐式转换为属性类型的表达式。此外，get 访问器的终点不可达。

A set accessor corresponds to a method with a single value parameter of the property type and a void return type. The implicit parameter of a set accessor is always named value. When a property is referenced as the target of an assignment (§7.17) or as the operand of ++ or -- (§7.6.5, §7.7.5), the set accessor is invoked with an argument (whose value is that of the right-hand side of the assignment or the operand of the ++ or -- operator) that provides the new value (§7.17.1). The body of a set accessor must conform to the rules for void methods described in §10.6.10. In particular, return statements in the set accessor body are not permitted to specify an expression. Since a set accessor implicitly has a parameter named value, it is a compile-time error for a local variable or constant declaration in a set accessor to have that name.

set 访问器对应于带有单个属性类型值参数和 void 返回类型的方法。set 访问器的隐式参数始终名为 value。当属性作为赋值目标 (§7.17) 或 ++ 或 -- (§7.6.5, §7.7.5) 的操作数被引用时，会调用 set 访问器，并传递一个参数（其值为赋值右侧或 ++ 或 -- 操作符的操作数的值），该参数提供新值 (§7.17.1)。set 访问器的主体必须符合 §10.6.10 中描述的 void 方法规则。特别是，set 访问器主体中的 return 语句不得指定表达式。由于 set 访问器隐式具有名为 value 的参数，因此 set 访问器中的局部变量或常量声明使用该名称是编译时错误。

Based on the presence or absence of the get and set accessors, a property is classified as follows:

根据 get 和 set 访问器的存在或不存在，属性分类如下：


- 同时包含 get 访问器和 set 访问器的属性称为读写属性。
- 仅具有 get 访问器的属性称为只读属性。将只读属性作为赋值目标是编译时错误。
- 仅具有 set 访问器的属性称为只写属性。除作为赋值目标外，在表达式中引用只写属性是编译时错误。

### 在示例中

```
public class Button: Control
{
    private string caption;
    public string Caption {
        get {
            return caption;
        }
        set {
            if (caption != value) {
                caption = value;
                Repaint();
            }
        }
    }
    public override void Paint(Graphics g, Rectangle r) {
        // Painting code goes here
    }
}
```

Button 控件声明了一个公共 Caption 属性。Caption 属性的 get 访问器返回存储在私有 caption 字段中的字符串。set 访问器检查新值是否与当前值不同，如果不同，则存储新值并重绘控件。属性通常遵循上述模式：get 访问器仅返回存储在私有字段中的值，而 set 访问器修改该私有字段，然后执行任何其他所需操作以完全更新对象的状态。

鉴于上面的 Button 类，以下是使用 Caption 属性的示例：

```
Button okButton = new Button();
okButton.Caption = "OK";     // Invokes set accessor
string s = okButton.Caption; // Invokes get accessor
```

在这里，通过为属性赋值来调用 set 访问器，通过在表达式中引用属性来调用 get 访问器。

属性的 get 和 set 访问器不是独立的成员，也不能单独声明属性的访问器。因此，读写属性的两个访问器不能具有不同的可访问性。示例

```
class A
{
    private string name;
    public string Name {
        get { return name; } // Error: duplicate member name
    }
    public string Name {
        set { name = value; } // Error: duplicate member name
    }
}
```

并不声明单个读写属性。相反，它声明了两个同名属性，一个只读，一个只写。由于同一类中声明的两个成员不能具有相同的名称，该示例会导致发生编译时错误。

当派生类声明与继承属性同名的属性时，派生属性在读取和写入方面都会隐藏继承属性。在示例

```
class A
{
    public int P {
        set {...}
    }
}
class B: A
{
    new public int P {
        get {...}
    }
}
```

B 中的 P 属性在读取和写入方面都隐藏了 A 中的 P 属性。因此，在语句

```
B b = new B();
b.P = 1;       // Error: B.P is read-only
((A)b).P = 1;  // Okay: reference to A.P
```

对 b.P 的赋值会导致报告编译时错误，因为 B 中的只读 P 属性隐藏了 A 中的只写 P 属性。但是，请注意，可以使用强制转换来访问隐藏的 P 属性。

与公共字段不同，属性在对象的内部状态和公共接口之间提供了分离。请考虑以下示例：

```
class Label
{
    private int x, y;
    private string caption;

    public Label(int x, int y, string caption) {
        this.x = x;
        this.y = y;
        this.caption = caption;
    }

    public int X {
        get { return x; }
    }

    public int Y {
        get { return y; }
    }

    public Point Location {
        get { return new Point(x, y); }
    }

    public string Caption {
        get { return caption; }
    }
}
```

在这里，Label 类使用两个 int 字段 x 和 y 来存储其位置。位置既作为 X 和 Y 属性公开，也作为 Point 类型的 Location 属性公开。如果在未来版本的 Label 中，将位置内部存储为 Point 更方便，则可以在不影响类公共接口的情况下进行此更改：

```
class Label
{
    private Point location;
    private string caption;

    public Label(int x, int y, string caption) {
        this.location = new Point(x, y);
        this.caption = caption;
    }

    public int X {
        get { return location.x; }
    }

    public int Y {
        get { return location.y; }
    }
}
```

```
public Point Location {
    get { return location; }
}
public string Caption {
    get { return caption; }
}
}
```

如果 x 和 y 相反是公共只读字段，则不可能对 Label 类做出这样的更改。

通过属性公开状态不一定比直接公开字段效率低。特别是，当属性是非虚拟且仅包含少量代码时，执行环境可能会将对访问器的调用替换为访问器的实际代码。此过程称为 *内联*，它使属性访问与字段访问一样高效，同时保留了属性的更高灵活性。

由于调用不良访问器在概念上等同于读取字段的值，因此认为 get 访问器具有可观察的副效果是不良的编程风格。在示例

```
class Counter
{
    private int next;
    public int Next {
        get { return next++; }
    }
}
```

Next 属性的值取决于该属性之前被访问的次数。因此，访问该属性会产生可观察的副效果，该属性应改为实现为方法。

get 访问器的“无副效果”约定并不意味着 get 访问器应始终编写为仅返回存储在字段中的值。事实上，get 访问器通常通过访问多个字段或调用方法来计算属性的值。但是，设计良好的 get 访问器不会执行导致对象状态发生可观察变化的操作。

属性可用于将资源的初始化推迟到首次引用它的那一刻。例如：

```
using System.IO;
public class Console
{
    private static TextReader reader;
    private static TextWriter writer;
    private static TextWriter error;
```

```
public static TextReader In {
    get {
        if (reader == null) {
            reader = new StreamReader(Console.OpenStandardInput());
        }
        return reader;
    }
}

public static TextWriter Out {
    get {
        if (writer == null) {
            writer = new StreamWriter(Console.OpenStandardOutput());
        }
        return writer;
    }
}

public static TextWriter Error {
    get {
        if (error == null) {
            error = new StreamWriter(Console.OpenStandardError());
        }
        return error;
    }
}
```

Console 类包含三个属性——In、Out 和 Error，分别表示标准输入、输出和错误设备。通过将这些成员作为属性公开，Console 类可以将它们的初始化推迟到实际使用时。例如，首次引用 Out 属性时，如

```
Console.Out.WriteLine("hello, world");
```

将为输出设备创建底层 TextWriter。但是，如果应用程序未引用 In 和 Error 属性，则不会为这些设备创建对象。

## 10.7.3 自动实现的属性

> > **JON SKEET** C# 3.0 规范的早期草案将这些属性称为“自动属性”。这个名称流传的时间足够长，已经广为人知，现在在社区中比全称更广泛使用。

当将属性指定为自动实现的属性时，会自动为该属性提供一个隐藏的支持字段，并实现访问器以从该支持字段读取和写入。




## 示例

```
public class Point {
    public int X { get; set; } // Automatically implemented
    public int Y { get; set; } // Automatically implemented
}
```

is equivalent to the following declaration:

```
public class Point {
    private int x;
    private int y;
    public int X { get { return x; } set { x = value; } }
    public int Y { get { return y; } set { y = value; } }
}
```

Because the backing field is inaccessible, it can be read and written only through the property accessors, even within the containing type. This means that automatically implemented read-only or write-only properties do not make sense and, therefore, are disallowed. It is possible to set the access level of each accessor differently. Thus the effect of a read-only property with a private backing field can be mimicked like this:

```
public class ReadOnlyPoint {
    public int X { get; private set; }
    public int Y { get; private set; }
    public ReadOnlyPoint(int x, int y) { X = x; Y = y; }
}
```

> **比尔·瓦格纳** 虽然属性是只读的，但底层支持存储不是。ReadOnlyPoint 内部的代码不必遵守不可变性规则。

> **乔恩·斯凯特** 虽然这种行为对其他类型模拟了只读属性的效果，但它与属性（或实际上支持字段）真正只读并不相同。我欢迎能够指定只读属性的功能，或许可以采用这种形式：
> public int X { get; readonly set; }
> 
> 这段代码将生成一个只读字段；set 访问器的使用仅允许在构造函数中，在那里它将被编译为对支持字段的直接写入。遗憾的是，创建真正不可变的类型目前比创建可变类型更为冗长。

> **彼得·塞斯托夫** 自动实现的属性很棒，因为属性可以用于对象初始化器（§7.6.10.2）。对象初始化器特别适用于坐标对和三元组、复数以及类似项目——即结构值。然而，总的来说，我们更倾向于结构具有不可变字段，因为它们在赋值和参数传递期间会被复制。出于这个原因，我衷心支持乔恩关于为带有自动实现访问器的只读字段提供简洁表示法的愿望，前提是 set 访问器可以在构造函数和对象初始化器中使用。

This restriction also means that definite assignment of struct types with auto-implemented properties can be achieved only using the standard constructor of the struct, since assigning to the property itself requires the struct to be definitely assigned. This means that user-defined constructors must call the default constructor.

## 10.7.4 可访问性

If an accessor has an accessor-modifier, the accessibility domain (§3.5.2) of the accessor is determined using the declared accessibility of the accessor-modifier. If an accessor does not have an accessor-modifier, the accessibility domain of the accessor is determined from the declared accessibility of the property or indexer.

The presence of an accessor-modifier never affects member lookup (§7.3) or overload resolution (§7.5.3). The modifiers on the property or indexer always determine which property or indexer is bound, regardless of the context of the access.

Once a particular property or indexer has been selected, the accessibility domains of the specific accessors involved are used to determine whether that usage is valid:

- If the usage is as a value (§7.1.1), the get accessor must exist and be accessible.
- If the usage is as the target of a simple assignment (§7.17.1), the set accessor must exist and be accessible.
- If the usage is as the target of compound assignment (§7.17.2) or as the target of the ++ or -- operators (§7.5.9, §7.6.5), both the get accessor and the set accessor must exist and be accessible.

In the following example, the property A.Text is hidden by the property B.Text, even in contexts where only the set accessor is called. In contrast, the property B.Count is not accessible to class M, so the accessible property A.Count is used instead.

```
class A
{
    public string Text {
        get { return "hello"; }
        set { }
    }

    public int Count {
        get { return 5; }
        set { }
    }
}
class B: A
{
    private string text = "goodbye";
    private int count = 0;

    new public string Text {
        get { return text; }
        protected set { text = value; }
    }

    new protected int Count {
        get { return count; }
        set { count = value; }
    }
}
```

```
class M
{
    static void Main() {
        B b = new B();
        b.Count = 12;     // Calls A.Count set accessor
        int i = b.Count;  // Calls A.Count get accessor
        b.Text = "howdy"; // Error: B.Text set accessor is not accessible
        string s = b.Text; // Calls B.Text get accessor
    }
}
```

An accessor that is used to implement an interface may not have an accessor-modifier. If only one accessor is used to implement an interface, the other accessor may be declared with an accessor-modifier:

```
public interface I
{
    string Prop { get; }
}
public class C: I
{
    public string Prop {   // Must not have a modifier here
        get { return "April"; } // Okay, because I.Prop has no set accessor
        internal set {...}     // Okay, because I.Prop has no set accessor
    }
}
```

## 10.7.5 虚、密封、重写和抽象访问器

A virtual property declaration specifies that the accessors of the property are virtual. The virtual modifier applies to both accessors of a read-write property—it is not possible for only one accessor of a read-write property to be virtual.

An abstract property declaration specifies that the accessors of the property are virtual, but does not provide an actual implementation of the accessors. Instead, non-abstract derived classes are required to provide their own implementation for the accessors by overriding the property. Because an accessor for an abstract property declaration provides no actual implementation, its accessor-body simply consists of a semicolon.

A property declaration that includes both the abstract and override modifiers specifies that the property is abstract and overrides a base property. The accessors of such a property are also abstract.

Abstract property declarations are permitted only in abstract classes (§10.1.1.1). The accessors of an inherited virtual property can be overridden in a derived class by including a property declaration that specifies an override directive. This is known as an overriding property declaration. An overriding property declaration does not declare a new property. Instead, it simply specializes the implementations of the accessors of an existing virtual property.

An overriding property declaration must specify the exact same accessibility modifiers, type, and name as the inherited property. If the inherited property has only a single accessor (i.e., if the inherited property is read-only or write-only), the overriding property must include only that accessor. If the inherited property includes both accessors (i.e., if the inherited property is read-write), the overriding property can include either a single accessor or both accessors.

An overriding property declaration may include the sealed modifier. Use of this modifier prevents a derived class from further overriding the property. The accessors of a sealed property are also sealed.

Except for differences in declaration and invocation syntax, virtual, sealed, override, and abstract accessors behave exactly like virtual, sealed, override, and abstract methods. Specifically, the rules described in §10.6.3, §10.6.4, §10.6.5, and §10.6.6 apply as if accessors were methods of a corresponding form:

- A get accessor corresponds to a parameterless method with a return value of the property type and the same modifiers as the containing property.
- A set accessor corresponds to a method with a single value parameter of the property type, a void return type, and the same modifiers as the containing property.




在示例中

```
abstract class A
{
    int y;

    public virtual int X {
        get { return 0; }
    }

    public virtual int Y {
        get { return y; }
        set { y = value; }
    }

    public abstract int Z { get; set; }
}
```

X 是虚拟只读属性，Y 是虚拟读写属性，Z 是抽象读写属性。因为 Z 是抽象的，包含类 A 也必须声明为抽象类。

下面显示了从 A 派生的类：

```
class B: A
{
    int z;

    public override int X {
        get { return base.X + 1; }
    }

    public override int Y {
        set { base.Y = value < 0 ? 0 : value; }
    }

    public override int Z {
        get { return z; }
        set { z = value; }
    }
}
```

这里，X、Y 和 Z 的声明都是重写属性声明。每个属性声明都与相应继承属性的可访问性修饰符、类型和名称完全匹配。X 的 get 访问器和 Y 的 set 访问器使用 base 关键字访问继承的访问器。Z 的声明重写了两个访问器——因此 B 中没有未实现的抽象函数成员，B 可以是非抽象类。

当属性声明为重写时，任何被重写的访问器都必须对重写代码可访问。此外，属性或索引器本身及其访问器的声明可访问性必须与被重写成员和访问器的可访问性匹配。例如：

```
public class B
{
    public virtual int P {
        protected set {...}
        get {...}
    }
}

public class D: B
{
    public override int P {
        protected set {...} // Must specify protected here
        get {...} // Must not have a modifier here
    }
}
```

## 10.8 事件

一个 *事件* 是一种成员，使对象或类能够提供通知。客户端可以通过提供 *事件处理程序* 为事件附加可执行代码。

事件使用 *事件声明* 进行声明：

```
event-declaration:
    attributes_opt event-modifiers_opt event type variable-declarators ;
    attributes_opt event-modifiers_opt event type member-name
    { event-accessor-declarations }
```

```
event-modifiers:
    event-modifier
    event-modifiers event-modifier
```

```
event-modifier:
    new
    public
    protected
    internal
    private
    static
    virtual
    sealed
    override
    abstract
    extern
```

事件声明可以包含一组属性（§17）、四个访问修饰符（§10.3.5）的有效组合，以及 new（§10.3.4）、static（§10.6.2）、virtual（§10.6.3）、override（§10.6.4）、sealed（§10.6.5）、abstract（§10.6.6）和 extern（§10.6.7）修饰符。

事件声明在修饰符的有效组合方面受到与方法声明（§10.6）相同的规则约束。

事件声明的类型必须是委托类型（§4.2），并且该委托类型的可访问性至少应与事件本身一样（§3.5.4）。

事件声明可以包含事件访问器声明。但是，如果不包含，对于非 extern、非 abstract 事件，编译器会自动提供它们（§10.8.1）；对于 extern 事件，访问器由外部提供。

省略事件访问器声明的事件声明定义一个或多个事件——每个 variable-declarators 对应一个事件。该事件声明的属性和修饰符适用于其声明的所有成员。

事件声明同时包含 abstract 修饰符和花括号分隔的事件访问器声明是编译时错误。

当事件声明包含 extern 修饰符时，该事件称为外部事件。因为外部事件声明不提供实际实现，因此同时包含 extern 修饰符和事件访问器声明是错误的。

事件可以作为 += 和 -= 运算符（§7.17.3）的左操作数。这些运算符分别用于将事件处理程序附加到事件或从事件中移除事件处理程序，事件的访问修饰符控制允许此类操作的上下文。

由于 += 和 -= 是在声明事件的类型之外对事件允许的唯一操作，外部代码可以为事件添加和移除处理程序，但不能以任何其他方式获取或修改底层事件处理程序列表。

在形式为 x += y 或 x -= y 的操作中，当 x 是事件且引用发生在包含 x 声明的类型之外时，操作的结果类型为 void（而不是具有 x 的类型，即赋值后 x 的值）。此规则禁止外部代码间接检查事件的底层委托。

下面的示例展示了如何将事件处理程序附加到 Button 类的实例：

```
public delegate void EventHandler(object sender, EventArgs e);
public class Button: Control
{
    public event EventHandler Click;
}
public class LoginDialog: Form
{
    Button OkButton;
    Button CancelButton;
    public LoginDialog() {
        OkButton = new Button(...);
        OkButton.Click += new EventHandler(OkButtonClick);
        CancelButton = new Button(...);
        CancelButton.Click += new EventHandler(CancelButtonClick);
    }
    void OkButtonClick(object sender, EventArgs e) {
        // Handle OkButton.Click event
    }
    void CancelButtonClick(object sender, EventArgs e) {
        // Handle CancelButton.Click event
    }
}
```

这里，LoginDialog 实例构造函数创建两个 Button 实例，并将事件处理程序附加到 Click 事件。

> **CHRISTIAN NAGEL** 内存泄漏通常由事件的错误使用引起。如果客户端对象附加到事件但不从中分离，并且对客户端对象的引用不再被使用，则客户端对象仍然无法被垃圾回收器回收，因为发布者的引用仍然存在。可以通过以下方式避免：(1) 在客户端对象不再使用时分离事件，(2) 使用 WeakReference 类持有委托的自定义 add 和 remove 访问器实现，或 (3) WPF 与 IWeakEventListener 接口一起使用的弱事件模式。

> > **JON SKEET** 我倾向于将事件视为属性（并加以解释）：它们是一对方法（add 和 remove），编译器知道如何使用简写（`+=` 和 `-=`）来调用它们。事件比属性更严格，因为类型必须是委托类型，并且必须始终同时具有 add 和 remove 方法；不存在类似于只读属性的“仅 add”事件。除此之外，两者的相似之处很强——然而属性通常被很好地理解，而事件却引起大量混淆。我推测，字段类事件是这一问题的根源。

### 10.8.1 字段类事件

在包含事件声明的类或结构体的程序文本中，某些事件可以像字段一样使用。要以这种方式使用，事件不能是 `abstract` 或 `extern`，并且不能显式包含 _事件访问器声明_。此类事件可以在允许字段的任何上下文中使用。该字段包含一个委托（§15），该委托引用已添加到事件的事件处理程序列表。如果未添加任何事件处理程序，则该字段包含 `null`。

> > **JON SKEET** 如果自动实现属性从 C# 开始就存在，我相信字段类事件被称为“自动实现事件”并使用类似这样的语法会更合理：
> > `public event EventHandler Click { add; remove; }`
> > 这可能会减少人们对事件真正含义的混淆。

在示例中

```
public delegate void EventHandler(object sender, EventArgs e);
public class Button : Control
{
    public event EventHandler Click;
    protected void OnClick(EventArgs e) {
        if (Click != null) Click(this, e);
    }
    public void Reset() {
        Click = null;
    }
}
```




Click 在 Button 类中用作字段。如示例所示，该字段可以被检查、修改，并用于委托调用表达式。Button 类中的 OnClick 方法“引发” Click 事件。引发事件的概念与调用事件所代表的委托完全等价——因此没有用于引发事件的特殊语言结构。请注意，委托调用之前会先检查委托是否非空。

在 Button 类声明之外，Click 成员只能用于 += 和 -= 运算符的左侧，如

```
b.Click += new EventHandler(...);
```

它将委托追加到 Click 事件的调用列表中，以及

```
b.Click -= new EventHandler(...);
```

它从 Click 事件的调用列表中移除委托。

在编译字段类似事件时，编译器会自动创建用于保存委托的存储，并为事件创建访问器，用于向委托字段添加或移除事件处理程序。添加和移除操作是线程安全的，并且可以（但不要求）在持有实例事件的包含对象上的锁（§8.12）或静态事件的类型对象（§7.6.10.6）时执行。

因此，形式如下的实例事件声明

```
class X
{
    public event D Ev;
}
```

将被编译为等价于

```
class X
{
    private event D _Ev; // Field to hold the delegate
    public event D Ev
    {
        add
        { /* Add the delegate in a thread-safe way */ }
        remove
        { /* Remove the delegate in a thread-safe way */ }
    }
}

在类 X 中，对 += 和 -= 运算符左侧的 Ev 的引用会导致调用 add 和 remove 访问器。对 Ev 的所有其他引用都将被编译为引用隐藏字段 __Ev。名称“__Ev”是任意的；隐藏字段可以有任何名称，也可以没有名称。

## 10.8.2 事件访问器

事件声明通常会省略事件访问器声明，如上面的 Button 示例所示。这样做的一种情况是，当每个事件一个字段的存储成本不可接受时。在这种情况下，类可以包含事件访问器声明，并使用私有机制来存储事件处理程序列表。

事件的事件访问器声明指定与添加和移除事件处理程序相关的可执行语句。

访问器声明由 add-accessor-declaration 和 remove-accessor-declaration 组成。每个访问器声明由标记 add 或 remove 后跟一个块组成。与 add-accessor-declaration 关联的块指定添加事件处理程序时要执行的语句，与 remove-accessor-declaration 关联的块指定移除事件处理程序时要执行的语句。

每个 add-accessor-declaration 和 remove-accessor-declaration 都对应于一个方法，该方法具有一个事件类型的单个值参数和 void 返回类型。事件访问器的隐式参数名为 value。当事件用于事件赋值时，会使用相应的事件访问器。具体来说，如果赋值运算符是 +=，则使用 add 访问器；如果赋值运算符是 -=，则使用 remove 访问器。在两种情况下，赋值运算符的右操作数都用作事件访问器的参数。add-accessor-declaration 或 remove-accessor-declaration 的块必须符合 §10.6.10 中描述的 void 方法规则。特别是，此类块中的 return 语句不允许指定表达式。

由于事件访问器隐式具有一个名为 value 的参数，因此在事件访问器中声明的局部变量或常量不得使用该名称，否则会导致编译时错误。

```
class Control: Component
{
    // Unique keys for events
    static readonly object mouseDownEventKey = new object();
    static readonly object mouseUpEventKey = new object();

    // Return event handler associated with key
    protected Delegate GetEventHandler(object key) {...}

    // Add event handler associated with key
    protected void AddEventHandler(object key, Delegate handler) {...}

    // Remove event handler associated with key
    protected void RemoveEventHandler(object key, Delegate handler) {...}

    // MouseDown event
    public event MouseEventHandler MouseDown
    {
        add { AddEventHandler(mouseDownEventKey, value); }
        remove { RemoveEventHandler(mouseDownEventKey, value); }
    }

    // MouseUp event
    public event MouseEventHandler MouseUp
    {
        add { AddEventHandler(mouseUpEventKey, value); }
        remove { RemoveEventHandler(mouseUpEventKey, value); }
    }

    // Invoke the MouseUp event
    protected void OnMouseUp(MouseEventArgs args)
    {
        MouseEventHandler handler;
        handler = (MouseEventHandler)GetEventHandler(mouseUpEventKey);
        if (handler != null)
            handler(this, args);
    }
}
```

Control 类为事件实现了内部存储机制。AddEventHandler 方法将委托值与键关联，GetEventHandler 方法返回当前与键关联的委托，RemoveEventHandler 方法移除作为指定事件的事件处理程序的委托。推测，底层存储机制的设计是将 null 委托值与键关联没有成本，因此未处理的事件不占用存储。

## 10.8.3 静态事件和实例事件

当事件声明包含 static 修饰符时，该事件称为静态事件。当没有 static 修饰符时，该事件称为实例事件。

静态事件不与特定实例关联，在静态事件的访问器中引用 this 会导致编译时错误。

实例事件与类的给定实例关联，该实例可以在该事件的访问器中作为 this（§7.6.7）访问。

当在形式为 E.M 的成员访问（§7.6.4）中引用事件时，如果 M 是静态事件，则 E 必须表示包含 M 的类型；如果 M 是实例事件，则 E 必须表示包含 M 的类型的实例。

静态成员和实例成员之间的差异在 §10.3.7 中进一步讨论。

## 10.8.4 虚拟、密封、重写和抽象访问器

虚拟事件声明指定该事件的访问器是虚拟的。virtual 修饰符适用于事件的两个访问器。

抽象事件声明指定事件的访问器是虚拟的，但不提供访问器的实际实现。相反，非抽象派生类需要通过重写事件来为访问器提供自己的实现。由于抽象事件声明不提供实际实现，因此它不能提供带大括号分隔的事件访问器声明。

同时包含 abstract 和 override 修饰符的事件声明指定该事件是抽象的并重写基事件。此类事件的访问器也是抽象的。

抽象事件声明仅允许在抽象类（§10.1.1.1）中使用。

继承的虚拟事件的访问器可以通过包含指定 override 修饰符的事件声明在派生类中重写。这称为重写事件声明。重写事件声明不声明新事件。相反，它只是特化现有虚拟事件的访问器实现。

重写事件声明必须指定与被重写事件完全相同的可访问性修饰符、类型和名称。

重写事件声明可以包含 sealed 修饰符。使用此修饰符可防止派生类进一步重写该事件。密封事件的访问器也是密封的。

重写事件声明包含 new 修饰符会导致编译时错误。

除了声明和调用语法的差异外，虚拟、密封、重写和抽象访问器的行为与虚拟、密封、重写和抽象方法完全相同。具体来说，§10.6.3、§10.6.4、§10.6.5 和 §10.6.6 中描述的规则适用，就好像访问器是相应形式的方法一样。每个访问器都对应于一个方法，该方法具有一个事件类型的单个值参数、void 返回类型以及与包含事件相同的修饰符。

## 10.9 索引器

索引器是一种成员，它使对象可以像数组一样被索引。索引器使用索引器声明进行声明：



```
indexer-declaration:
    attributes_opt indexer-modifiers_opt indexer-declarator { accessor-declarations }
```

```
indexer-modifiers:
    indexer-modifier
    indexer-modifiers indexer-modifier
```

```
indexer-modifier:
    new
    public
    protected
    internal
    private
    virtual
    sealed
    override
    abstract
    extern
```

```
indexer-declarator:
    type this [ formal-parameter-list ]
    type interface-type . this [ formal-parameter-list ]
```

索引器声明可以包含一组属性（§17）、四个访问修饰符的有效组合（§10.3.5），以及 new（§10.3.4）、virtual（§10.6.3）、override（§10.6.4）、sealed（§10.6.5）、abstract（§10.6.6）和 extern（§10.6.7）修饰符。

索引器声明在修饰符的有效组合方面遵循与方法声明（§10.6）相同的规则，唯一例外是 static 修饰符不允许用于索引器声明。

virtual、override 和 abstract 修饰符互斥，只有一种情况除外。abstract 和 override 修饰符可以一起使用，以便抽象索引器可以重写虚拟索引器。

索引器声明的类型指定了声明所引入的索引器的元素类型。除非此索引器是显式接口成员实现，否则类型后跟关键字 this。对于显式接口成员实现，类型后跟一个 interface-type、一个 '.' 和关键字 this。与其他成员不同，索引器没有用户定义的名称。

formal-parameter-list 指定索引器的参数。索引器的形式参数列表与方法（§10.6.1）对应，但必须指定至少一个参数，并且不允许使用 ref 和 out 参数修饰符。

索引器的类型以及 *formal-parameter-list* 中引用的每种类型的可访问性至少必须与索引器本身一样高（§3.5.4）。

*accessor-declarations*（§10.7.2）必须用 “{” 和 “}” 标记括起来，用于声明索引器的访问器。访问器指定与读取和写入索引器元素相关的可执行语句。

尽管访问索引器元素的语法与访问数组元素的语法相同，但索引器元素不被归类为变量。因此，无法将索引器元素作为 *ref* 或 *out* 参数传递。

索引器的形式参数列表定义了索引器的签名（§3.6）。具体来说，索引器的签名由其形式参数的数量和类型组成。元素类型和形式参数的名称不是索引器签名的一部分。

索引器的签名必须与在同一类中声明的所有其他索引器的签名不同。

索引器和属性在概念上非常相似，但存在以下差异：

- 属性由其名称标识，而索引器由其签名标识。
- 属性通过 *simple-name*（§7.6.2）或 *member-access*（§7.6.4）访问，而索引器元素通过 *element-access*（§7.6.6.2）访问。
- 属性可以是 *static* 成员，而索引器始终是实例成员。
- 属性的 get 访问器对应于没有参数的方法，而索引器的 get 访问器对应于与索引器具有相同形式参数列表的方法。
- 属性的 set 访问器对应于具有一个名为 *value* 的参数的方法，而索引器的 set 访问器对应于与索引器具有相同形式参数列表，再加上一个名为 *value* 的附加参数的方法。
- 索引器访问器声明与索引器参数同名的局部变量是编译时错误。
- 在重写属性声明中，继承的属性使用语法 *base.P* 进行访问，其中 *P* 是属性名称。在重写索引器声明中，继承的索引器使用语法 *base[E]* 进行访问，其中 *E* 是逗号分隔的表达式列表。

除了这些差异之外，§10.7.2 和 §10.7.3 中定义的所有规则也适用于索引器访问器和属性访问器。

> JON SKEET 我发现很奇怪：事件可以是静态的（但几乎从不如此），但索引器不能。例如，将 Encoding.GetEncoding(string) 作为静态索引器存在可能是有意义的。确实，我预期静态索引器主要会作为其声明所在类型的工厂成员。在大多数情况下，方法是一个完全足够的替代方案，但这一禁令有点奇怪。

当索引器声明包含 extern 修饰符时，该索引器被称为 *external indexer*。因为外部索引器声明不提供实际实现，所以其每个 accessor-declarations 都由一个分号组成。

下面的示例声明了一个 BitArray 类，该类实现一个索引器用于访问位数组中的单个位。

```csharp
using System;

class BitArray
{
    int[] bits;
    int length;

    public BitArray(int length) {
        if (length < 0) throw new ArgumentException();
        bits = new int[((length - 1) >> 5) + 1];
        this.length = length;
    }

    public int Length {
        get { return length; }
    }

    public bool this[int index] {
        get {
            if (index < 0 || index >= length) {
                throw new IndexOutOfRangeException();
            }
            return (bits[index >> 5] & 1 << index) != 0;
        }
        set {
            if (index < 0 || index >= length) {
                throw new IndexOutOfRangeException();
            }
            if (value) {
                bits[index >> 5] |= 1 << index;
            }
            else {
                bits[index >> 5] &= ~(1 << index);
            }
        }
    }
}
```

BitArray 类的实例占用的内存比相应的 bool[] 要少得多（因为前者的每个值只占一位，而后者占一个字节），但它允许执行与 bool[] 相同的操作。

下面的 CountPrimes 类使用 BitArray 和经典的“筛选”算法来计算 1 到给定最大值之间的素数个数：

```csharp
class CountPrimes
{
    static int Count(int max) {
    BitArray flags = new BitArray(max + 1);
    int count = 1;
    for (int i = 2; i < max; i++) {
    if (!flags[i]) {
    for (int j = i * 2; j < max; j += i) flags[j] = true;
    count++;
    }
    }
    return count;
    }

    static void Main(string[] args) {
    int max = int.Parse(args[0]);
    int count = Count(max);
    Console.WriteLine("Found {0} primes between 1 and {1}", count, max);
    }
}
```

请注意，访问 BitArray 元素的语法与访问 bool[] 的语法完全相同。

下面的示例显示了一个 26 x 10 网格类，该类具有一个带有两个参数的索引器。第一个参数必须是 A–Z 范围内的大写或小写字母，第二个参数必须是 0–9 范围内的整数。

```csharp
using System;

class Grid
{
    const int NumRows = 26;
    const int NumCols = 10;

    int[,] cells = new int[NumRows, NumCols];

    public int this[char c, int col] {
    get {
    c = Char.ToUpper(c);
    if (c < 'A' || c > 'Z') {
    throw new ArgumentException();
    }
    if (col < 0 || col >= NumCols) {
    throw new IndexOutOfRangeException();
    }
    return cells[c - 'A', col];
    }
    set {
    c = Char.ToUpper(c);
    if (c < 'A' || c > 'Z') {
        throw new ArgumentException();
    }
    if (col < 0 || col >= NumCols) {
        throw new IndexOutOfRangeException();
    }
    cells[c - 'A', col] = value;
    }
}
```

## 10.9.1 索引器重载

索引器重载解析规则在 §7.5.2 中描述。

## 10.10 运算符

_运算符_ 是一个成员，它定义了可应用于类实例的表达式运算符的含义。运算符使用 _运算符声明_s 声明：

- operator-declaration:
  - attributes_opt operator-modifiers operator-declarator operator-body

- operator-modifiers:
  - operator-modifier
  - operator-modifiers operator-modifier

- operator-modifier:
  - public
  - static
  - extern

- operator-declarator:
  - unary-operator-declarator
  - binary-operator-declarator
  - conversion-operator-declarator



```
unary-operator-declarator:
    type operator overloadable-unary-operator ( type identifier )
```

```
overloadable-unary-operator: one of
    + - ! ~ ++ -- true false
```

```
binary-operator-declarator:
    type operator overloadable-binary-operator ( type identifier , type identifier )
```

```
overloadable-binary-operator:
    +
    -
    *
    /
    %
    &
    |
    ^
    <<
    >>
    ==
    !=
    >
    <
    >=
    <=
```

```
conversion-operator-declarator:
    implicit operator type ( type identifier )
    explicit operator type ( type identifier )
```

```
operator-body:
    block
    ;
```

可重载运算符分为三类：一元运算符（§10.10.1）、二元运算符（§10.10.2）和转换运算符（§10.10.3）。

当运算符声明包含 extern 修饰符时，该运算符称为外部运算符。由于外部运算符不提供实际实现，其运算符主体由分号组成。对于所有其他运算符，运算符主体由块组成，该块指定调用运算符时要执行的语句。运算符的块必须符合 §10.6.10 中描述的值返回方法的规则。

以下规则适用于所有运算符声明：

- 运算符声明必须同时包含 public 和 static 修饰符。
- 运算符的参数必须是值参数。运算符声明指定 ref 或 out 参数是编译时错误。
- 运算符的签名（§10.10.1、§10.10.2、§10.10.3）必须与同一类中声明的所有其他运算符的签名不同。
- 运算符声明中引用的所有类型的可访问性至少应与运算符本身一样（§3.5.4）。
- 同一修饰符在运算符声明中多次出现是错误的。

每个运算符类别还施加额外限制，如后续章节所述。

与其他成员一样，基类中声明的运算符会被派生类继承。由于运算符声明始终要求声明运算符的类或结构体参与运算符的签名，因此派生类中声明的运算符无法隐藏基类中声明的运算符。因此，运算符声明中永远不需要，也不允许使用 new 修饰符。

有关一元运算符和二元运算符的更多信息，请参见 §7.3。

有关转换运算符的更多信息，请参见 §6.4。

## 10.10.1 一元运算符

以下规则适用于一元运算符声明，其中 T 表示包含运算符声明的类或结构体的实例类型：

- 一元 +、-、! 或 ~ 运算符必须采用类型 T 或 T? 的单个参数，并可以返回任何类型。
- 一元 ++ 或 -- 运算符必须采用类型 T 或 T? 的单个参数，并且必须返回该同一类型或从它派生的类型。
- 一元 true 或 false 运算符必须采用类型 T 或 T? 的单个参数，并且必须返回类型 bool。

一元运算符的签名由运算符标记（+、-、!、~、++、--、true 或 false）和单个形式参数的类型组成。返回类型不是一元运算符签名的一部分，形式参数的名称也不是。

一元 true 和 false 运算符要求成对声明。如果类声明了其中一个运算符而未声明另一个，则会发生编译时错误。true 和 false 运算符在 §7.12.2 和 §7.20 中进一步描述。

以下示例展示了整数向量类中运算符 `++` 的实现及后续用法：

```csharp
public class IntVector
{
    public IntVector(int length) {...}
    public int Length (...) // Read-only property
    public int this[int index] {...} // Read-write indexer
    public static IntVector operator ++(IntVector iv) {
        IntVector temp = new IntVector(iv.Length);
        for (int i = 0; i < iv.Length; i++)
            temp[i] = iv[i] + 1;
        return temp;
    }
}
class Test
{
    static void Main() {
        IntVector iv1 = new IntVector(4); // Vector of 4 x 0
        IntVector iv2;
        iv2 = iv1++; // iv2 contains 4 x 0, iv1 contains 4 x 1
        iv2 = ++iv1; // iv2 contains 4 x 2, iv1 contains 4 x 2
    }
}
```

请注意，运算符方法返回将 1 加到操作数后生成的值，这与后缀递增和递减运算符（§7.6.9）以及前缀递增和递减运算符（§7.7.5）类似。与 C++ 不同，此方法不需要直接修改其操作数的值。事实上，修改操作数值将违反后缀递增运算符的标准语义。

## 10.10.2 二元运算符

以下规则适用于二元运算符声明，其中 `T` 表示包含运算符声明的类或结构体的实例类型：

- 二元非移位运算符必须采用两个参数，其中至少一个参数的类型必须为 `T` 或 `T?`，并且可以返回任何类型。
- 二元 `<<` 或 `>>` 运算符必须采用两个参数，第一个参数的类型必须为 `T` 或 `T?`，第二个参数的类型必须为 `int` 或 `int?`，并且可以返回任何类型。

二元运算符的签名由运算符标记（+、-、*、/、%、&、|、^、<<、>>、==、!=、>、<、>= 或 <=）和两个形式参数的类型组成。返回类型和形式参数的名称不是二元运算符签名的一部分。

某些二元运算符要求成对声明。对于一对运算符中的每个运算符的每个声明，必须有与该对中另一个运算符匹配的声明。当两个运算符声明具有相同的返回类型和每个参数的相同类型时，它们匹配。以下运算符要求成对声明：

- 运算符 == 和运算符 !=
- 运算符 > 和运算符 <
- 运算符 >= 和运算符 <=

> ERIC LIPPERT 很想在类 Clothing 上创建一个比较运算符，该类可以表示袜子、衬衫、领带和帽子，然后定义一个用户自定义比较，使得 袜子 < 衬衫 < 衬衫 < 领带，其他都相等。希望是对这些项目的数组进行排序会产生合理的顺序——袜子总是排在鞋子前面，衬衫排在领带前面，但其他项目可以是任何顺序。但此比较在逻辑上不一致：如果 帽子等于袜子，帽子等于鞋子，而袜子小于鞋子，那么逻辑上 帽子必须小于 帽子，这毫无意义。大多数排序算法都假设比较运算符定义了全序；当给出一个有缺陷的比较运算符时，某些算法会崩溃、永久运行或给出毫无意义的结果。如果要实现部分序排序，最好通过重载比较运算符以外的某种机制来实现。

## 10.10.3 转换运算符

转换运算符声明引入用户定义的转换（§6.4），它扩展了预定义的隐式转换和显式转换。

包含 implicit 关键字的转换运算符声明引入用户定义的隐式转换。隐式转换可能在多种情况下发生，包括函数成员调用、强制转换表达式和赋值。这在 §6.1 中进一步描述。

> BILL WAGNER 隐式转换应始终成功且永不丢失信息，因为它们会自动调用，而客户端代码编写者不知情。出于同样的原因，隐式转换绝不应涉及昂贵的操作。

> > **JON SKEET** 如 §6.1.2 中所述，从整数类型到 float 或 double 的某些隐式转换可能会丢失信息。不过，这种可能性不应作为您自己的用户定义隐式转换丢失信息的借口。

包含 `explicit` 关键字的转换运算符声明引入用户定义的显式转换。显式转换可以出现在强制转换表达式中，并在 §6.2 中进一步描述。

> > **BILL WAGNER** 与隐式转换相反，显式转换可能会失败或丢失信息，因为用户必须显式请求转换。

转换运算符从源类型转换到目标类型，源类型由转换运算符的参数类型指示，目标类型由转换运算符的返回类型指示。

对于给定的源类型 S 和目标类型 T，如果 S 或 T 是可空类型，则让 S0 和 T0 分别引用其基础类型；否则，S0 和 T0 分别等于 S 和 T。只有当以下所有条件都为真时，类或结构体才被允许声明从源类型 S 到目标类型 T 的转换：

- S0 和 T0 是不同的类型。
- S0 或 T0 之一是发生运算符声明的类或结构体类型。
- S0 和 T0 都不是 `interface-type`。
- 除用户定义的转换外，不存在从 S 到 T 或从 T 到 S 的转换。

出于这些规则的目的，与 S 或 T 关联的任何类型参数都被视为与其他类型没有继承关系的唯一类型，并且忽略这些类型参数上的任何约束。

在示例中

```csharp
class C<T> {...}
class D<T>: C<T>
{
    public static implicit operator C<int>(D<T> value) {...} // Okay
    public static implicit operator C<string>(D<T> value) {...} // Okay
    public static implicit operator C<T>(D<T> value) {...} // Error
}
```





前两个运算符声明是被允许的，因为就 §10.9.3 的目的而言，T 与 int 和 string 分别没有关系；在两种情况下，它们都被视为唯一类型。但是，第三个运算符是错误的，因为 C<T> 是 D<T> 的基类。

根据第二条规则，可推知转换运算符必须转换为或转换自声明运算符的类或结构体类型。例如，类或结构体类型 C 可以定义从 C 到 int 以及从 int 到 C 的转换，但不能定义从 int 到 bool 的转换。

无法直接重新定义预定义转换。因此，转换运算符不允许从 object 转换或转换为 object，因为 object 与所有其他类型之间已经存在隐式和显式转换。同样，转换的源类型和目标类型都不能是彼此的基类型，因为否则转换已经存在。

但是，可以在泛型类型上声明运算符，对于特定的类型参数，这些运算符指定的转换已经作为预定义转换存在。在示例中

```
struct Convertible<T>
{
    public static implicit operator Convertible<T>(T value) {...}
    public static explicit operator T(Convertible<T> value) {...}
}
```

当将类型 object 指定为 T 的类型参数时，第二个运算符声明了一个已经存在的转换（从任何类型到类型 object 存在隐式转换，因此也存在显式转换）。

在两种类型之间存在预定义转换的情况下，这些类型之间的任何用户定义转换都将被忽略。具体而言：

- 如果从类型 S 到类型 T 存在预定义隐式转换（§6.1），则从 S 到 T 的所有用户定义转换（隐式或显式）都将被忽略。
- 如果从类型 S 到类型 T 存在预定义显式转换（§6.2），则从 S 到 T 的任何用户定义显式转换都将被忽略。此外：
  - 如果 T 是接口类型，则从 S 到 T 的用户定义隐式转换将被忽略。
  - 否则，从 S 到 T 的用户定义隐式转换仍会被考虑。

对于 object 以外的所有类型，上面 Convertible<T> 类型声明的运算符与预定义转换不冲突。例如：

```
void F(int i, Convertible<int> n) {
    i = n;        // Error
    i = (int)n;   // User-defined explicit conversion
    n = i;        // User-defined implicit conversion
    n = (Convertible<int>)i; // User-defined implicit conversion
}
```

但是，对于类型 object，预定义转换在除一种情况外的所有情况下都会隐藏用户定义的转换：

```
void F(object o, Convertible<object> n) {
    o = n;            // Predefined boxing conversion
    o = (object)n;    // Predefined boxing conversion
    n = o;            // User-defined implicit conversion
    n = (Convertible<object>)o; // Predefined unboxing conversion
}
```

用户定义的转换不允许从接口类型转换或转换为接口类型。特别是，此限制确保在转换为接口类型时不会发生用户定义的转换，并且只有当被转换的对象实际实现了指定的接口类型时，转换为接口类型才会成功。

转换运算符的签名由源类型和目标类型组成。（请注意，这是返回类型参与签名的唯一成员形式。）转换运算符的隐式或显式分类不是运算符签名的一部分。因此，类或结构体不能声明具有相同源类型和目标类型的隐式和显式转换运算符。

一般来说，用户定义的隐式转换应设计为永不抛出异常且永不丢失信息。如果用户定义的转换可能导致异常（例如，因为源参数超出范围）或信息丢失（例如，丢弃高位），则应将该转换定义为显式转换。

在示例中

```
using System;
public struct Digit
{
    byte value;
    public Digit(byte value) {
        if (value < 0 || value > 9) throw new ArgumentException();
        this.value = value;
    }
    public static implicit operator byte(Digit d) {
        return d.value;
    }
    public static explicit operator Digit(byte b) {
        return new Digit(b);
    }
}
```

从 Digit 到 byte 的转换是隐式的，因为它永不抛出异常或丢失信息，但从 byte 到 Digit 的转换是显式的，因为 Digit 只能表示 byte 可能值的一个子集。

## 10.11 实例构造函数

实例构造函数是实现初始化类实例所需操作的成员。实例构造函数使用构造函数声明进行声明：

```
constructor-declaration:
    attributes_opt constructor-modifiers_opt constructor-declarator constructor-body

constructor-modifiers:
    constructor-modifier
    constructor-modifiers constructor-modifier

constructor-modifier:
    public
    protected
    internal
    private
    extern

constructor-declarator:
    identifier ( formal-parameter-list_opt ) constructor-initializer_opt

constructor-initializer:
    : base ( argument-list_opt )
    : this ( argument-list_opt )

constructor-body:
    block
    ;
```

构造函数声明可以包含一组特性（§17）、四个访问修饰符（§10.3.5）的有效组合以及一个 extern（§10.6.7）修饰符。构造函数声明不允许多次包含相同的修饰符。

constructor-declarator 的标识符必须命名声明实例构造函数的类。如果指定了任何其他名称，则会发生编译时错误。

实例构造函数的可选 formal-parameter-list 受与方法（§10.6）的 formal-parameter-list 相同的规则约束。形式参数列表定义实例构造函数的签名（§3.6），并控制重载决议（§7.5.2）在调用过程中选择特定实例构造函数的过程。

实例构造函数的 formal-parameter-list 中引用的每种类型的可访问性必须至少与构造函数本身一样（§3.5.4）。

可选的 constructor-initializer 指定在执行此实例构造函数的 constructor-body 中给出的语句之前要调用的另一个实例构造函数。这在 §10.11.1 中进一步描述。

当构造函数声明包含 extern 修饰符时，该构造函数称为外部构造函数。因为外部构造函数声明不提供实际实现，所以其 constructor-body 由一个分号组成。对于所有其他构造函数，constructor-body 由一个块组成，该块指定用于初始化类新实例的语句。这与返回类型为 void 的实例方法（§10.6.10）的块完全对应。

实例构造函数不被继承。因此，类没有除了在类中实际声明的实例构造函数之外的其他实例构造函数。如果类不包含任何实例构造函数声明，则会自动提供默认实例构造函数（§10.11.4）。

实例构造函数由对象创建表达式（§7.6.10.1）和通过 constructor-initializers 调用。

### 10.11.1 构造函数初始化器

所有实例构造函数（类 object 的构造函数除外）都隐式地在 constructor-body 之前立即包含对另一个实例构造函数的调用。要隐式调用的构造函数由 constructor-initializer 确定：

- 形式为 base(argument-listopt) 的实例构造函数初始化器会导致调用直接基类中的一个实例构造函数。该构造函数使用 argument-list 和 §7.5.3 的重载决议规则进行选择。候选实例构造函数集合由直接基类中包含的所有可访问实例构造函数组成，或者如果直接基类中未声明任何实例构造函数，则由默认构造函数（§10.11.4）组成。如果此集合为空，或无法识别单个最佳实例构造函数，则会发生编译时错误。

- 形式为 this(argument-listopt) 的实例构造函数初始化器会导致调用类本身中的一个实例构造函数。该构造函数使用 argument-list 和 §7.5.3 的重载决议规则进行选择。候选实例


构造函数由类本身声明的所有可访问实例构造函数组成。如果此集合为空，或无法识别出单个最佳实例构造函数，则会发生编译时错误。如果实例构造函数声明包含调用构造函数自身的构造函数初始化器，则会发生编译时错误。

> 弗拉基米尔·列舍特尼科夫 构造函数初始化器中的参数只能在该参数具有 ref 或 out 修饰符时才能是 dynamic 类型；否则，会发生编译时错误 (CS1975)。因此，构造函数初始化器永远不会被动态分发。

如果实例构造函数没有构造函数初始化器，则会隐式提供形式为 base() 的构造函数初始化器。因此，形式为

```
C(...) {...}
```

的实例构造函数声明与

```
C(...): base() {...}
```

完全等效。

实例构造函数声明的形式参数列表所给出的参数的作用域包括该声明的构造函数初始化器。因此，构造函数初始化器被允许访问构造函数的参数。例如：

```
class A
{
    public A(int x, int y) {}
}

class B: A
{
    public B(int x, int y): base(x + y, x - y) {}
}
```

实例构造函数初始化器不能访问正在创建的实例。因此，在构造函数初始化器的参数表达式中引用 this 是编译时错误，就像参数表达式通过简单名称引用任何实例成员也是编译时错误一样。

### 10.11.2 实例变量初始化器

当实例构造函数没有构造函数初始化器，或它具有形式为 base(...) 的构造函数初始化器时，该构造函数会隐式执行由其类中声明的实例字段的变量初始化器所指定的初始化。这对应于一系列赋值语句，这些赋值语句在进入构造函数后立即执行，并在隐式调用直接基类构造函数之前执行。变量初始化器按其在类声明中出现的文本顺序执行。

### 10.11.3 构造函数执行

变量初始化器被转换为赋值语句，这些赋值语句在调用基类实例构造函数之前执行。这种顺序确保在任何可以访问该实例的语句执行之前，所有实例字段都已由其变量初始化器初始化。

给定示例

```
using System;

class A
{
    public A()
    {
        PrintFields();
    }

    public virtual void PrintFields() { }
}

class B: A
{
    int x = 1;
    int y;

    public B()
    {
        y = -1;
    }

    public override void PrintFields() {
        Console.WriteLine("x = {0}, y = {1}", x, y);
    }
}
```

当使用 new B() 创建 B 的实例时，会产生以下输出：

```
x = 1, y = 0
```

x 的值为 1，因为变量初始化器在调用基类实例构造函数之前执行。然而，y 的值为 0（int 的默认值），因为对 y 的赋值直到基类构造函数返回后才执行。

将实例变量初始化器和构造函数初始化器视为自动插入到构造函数体之前的语句是很有用的。示例

```
using System;
using System.Collections;

class A
{
    int x = 1, y = -1, count;

    public A() {
        count = 0;
    }

    public A(int n) {
        count = n;
    }
}
class B: A
{
    double sqrt2 = Math.Sqrt(2.0);
    ArrayList items = new ArrayList(100);
    int max;
    public B(): this(100) {
        items.Add("default");
    }
    public B(int n): base(n - 1) {
        max = n;
    }
}
```

包含多个变量初始化器；它还包含两种形式（base 和 this）的构造函数初始化器。该示例对应于下面显示的代码，其中每个注释都表示自动插入的语句（用于自动插入的构造函数调用的语法无效，但仅用于说明机制）。

```
using System.Collections;

class A
{
    int x, y, count;

    public A() {
        x = 1;        // Variable initializer
        y = -1;       // Variable initializer
        object();     // Invoke object() constructor
        count = 8;
    }

    public A(int n) {
        x = 1;        // Variable initializer
        y = -1;       // Variable initializer
        object();     // Invoke object() constructor
        count = n;
    }
}

class B: A
{
    double sqrt2;
    ArrayList items;
    int max;

    public B(): this(100) {    // Invoke B(int) constructor
        B(100);
        items.Add("default");
    }

    public B(int n): base(n - 1) {
        sqrt2 = Math.Sqrt(2.0); // Variable initializer
        items = new ArrayList(100); // Variable initializer
        A(n - 1); // Invoke A(int) constructor
        max = n;
    }
}
```

### 10.11.4 默认构造函数

如果类不包含任何实例构造函数声明，则会自动提供默认实例构造函数。该默认构造函数仅调用直接基类的无参数构造函数。如果直接基类没有可访问的无参数实例构造函数，则会发生编译时错误。如果类是抽象的，则默认构造函数的声明可访问性为 protected。否则，默认构造函数的声明可访问性为 public。因此，默认构造函数始终采用以下形式

```
protected C(): base() {}
```

或

```
public C(): base() {}
```

其中 C 是类的名称。

在示例

```
class Message
{
    object sender;
    string text;
}
```

中，会提供默认构造函数，因为该类不包含任何实例构造函数声明。因此，该示例精确等效于

```
class Message
{
    object sender;
    string text;
    public Message(): base() {}
}
```

### 10.11.5 私有构造函数

当类 T 仅声明私有实例构造函数时，T 程序文本之外的类无法从 T 派生或直接创建 T 的实例。因此，如果类仅包含静态成员且不打算被实例化，添加一个空的私有实例构造函数将防止实例化。例如：

```
public class Trig
{
    private Trig() { } // Prevent instantiation
    public const double PI = 3.14159265358979323846;
    public static double Sin(double x) { ... }
    public static double Cos(double x) { ... }
    public static double Tan(double x) { ... }
}
```

Trig 类对相关方法和常量进行分组，但不打算被实例化。因此，它声明了一个空的私有实例构造函数。必须声明至少一个实例构造函数以抑制默认构造函数的自动生成。

> **比尔·瓦格纳** 如果类不打算被实例化，最好将其设为静态类。但是，如果你正在实现单例模式，私有构造函数可确保只有你的工厂方法可以创建单例对象。

> **约瑟夫·阿尔巴哈里** 如果目标仅仅是防止实例化，更简单的选择是将类声明为静态。

私有构造函数还有一个更微妙的目的，这依赖于私有构造函数仍可从同一类的静态成员调用这一事实。有时，将静态方法作为实例化类的唯一公共方式具有一定优势。例如，对于不可变对象，可以使用这种方法来实现透明的对象缓存系统。

### 10.11.6 可选实例构造函数参数

this(...) 形式的构造函数初始化器通常与重载结合使用，以实现可选实例构造函数参数。在示例

```
class Text
{
    public Text(): this(0, null) { }
    public Text(int x, int y): this(x, y, null) { }
    public Text(int x, int y, string s) {
        // Actual constructor implementation
    }
}




前两个实例构造函数仅为缺失的参数提供默认值。两者都使用 `this(...)` 构造函数初始化器来调用第三个实例构造函数，后者实际执行初始化新实例的工作。其效果相当于可选构造函数参数：

```
Text t1 = new Text();        // Same as Text(0, null)
Text t2 = new Text(5, 10);   // Same as Text(5, 10, null)
Text t3 = new Text(5, 20, "Hello");       // Same as Text(5, 20, "Hello")
```

## 10.12 静态构造函数

静态构造函数是实现初始化封闭类类型所需操作的成员。静态构造函数使用 `static-constructor-declarations` 声明：

```
static-constructor-declaration:
attributes_opt static-constructor-modifiers identifier ( ) static-constructor-body
```

```
static-constructor-modifiers:
extern_opt static
static extern_opt
```

```
static-constructor-body:
block
;
```

静态构造函数声明可包含一组特性（§17）和 `extern` 修饰符（§10.6.7）。

静态构造函数声明的标识符必须命名声明静态构造函数的类。如果指定了其他名称，将发生编译时错误。

当静态构造函数声明包含 `extern` 修饰符时，该静态构造函数称为外部静态构造函数。因为外部静态构造函数声明不提供实际实现，其 `static-constructor-body` 由分号组成。对于所有其他静态构造函数声明，`static-constructor-body` 由指定要执行以初始化类的语句的块组成。这与返回类型为 `void` 的静态方法的 `method-body` 完全对应（§10.6.10）。

静态构造函数不被继承，且不能直接调用。

封闭类类型的静态构造函数在给定应用程序域中最多执行一次。静态构造函数的执行由应用程序域中首先发生的以下事件触发：

- 创建类类型的实例。
- 引用类类型的任何静态成员。

> **乔恩·斯凯特** 空静态构造函数的存在很有可能影响代码行为，因为它可能更改静态字段初始化器的执行时间点。如果您选择利用此行为，我强烈建议您至少在静态构造函数中包含一条注释，以解释您为何以及如何依赖其存在，以免在稍后日期被过于积极的维护者移除。

如果类包含执行开始的 `Main` 方法（§3.1），则该类的静态构造函数在调用 `Main` 方法之前执行。

要初始化新的封闭类类型，首先为该特定封闭类型创建一组新的静态字段（§10.5.1）。每个静态字段都初始化为其默认值（§5.2）。接下来，为这些静态字段执行静态字段初始化器（§10.4.5.1）。最后，执行静态构造函数。

### 示例

```
using System;

class Test
{
    static void Main()
    {
        A.F();
        B.F();
    }
}

class A
{
    static A()
    {
        Console.WriteLine("Init A");
    }
    public static void F()
    {
        Console.WriteLine("A.F");
    }
}

class B
{
    static B()
    {
        Console.WriteLine("Init B");
    }
    public static void F()
    {
        Console.WriteLine("B.F");
    }
}
```

必须生成以下输出

- Init A
- A.F
- Init B
- B.F

因为 A 的静态构造函数的执行由对 `A.F` 的调用触发，B 的静态构造函数的执行由对 `B.F` 的调用触发。

可以构造循环依赖，使带有变量初始化器的静态字段可以在其默认值状态下被观察到。

### 示例

```
using System;
class A
{
    public static int X;
    static A()
    {
        X = B.Y + 1;
    }
}
class B
{
    public static int Y = A.X + 1;
    static B() { }
    static void Main()
    {
        Console.WriteLine("X = {0}, Y = {1}", A.X, B.Y);
    }
}
```

生成以下输出：

```
X = 1, Y = 2
```

要执行 `Main` 方法，系统首先在类 B 的静态构造函数之前运行 `B.Y` 的初始化器。`Y` 的初始化器导致运行 A 的静态构造函数，因为引用了 `A.X` 的值。A 的静态构造函数接着计算 `X` 的值，在此过程中获取 `Y` 的默认值（即零）。因此 `A.X` 被初始化为 1。运行 A 的静态字段初始化器和静态构造函数的过程随后完成，返回到计算 `Y` 的初始值，其结果变为 2。

因为静态构造函数对每个封闭构造类类型恰好执行一次，所以它是强制对类型参数进行运行时检查的便利位置，这些检查无法通过约束（§10.1.5）在编译时检查。例如，以下类型使用静态构造函数强制类型参数必须是枚举：

```
class Gen<T> where T : struct
{
    static Gen()
    {
        if (!(typeof(T).IsEnum))
        {
            throw new ArgumentException("T must be an enum");
        }
    }
}
```

## 10.13 析构函数

**析构函数** 是实现销毁类实例所需操作的成员。析构函数使用 **析构函数声明** 声明：

```
destructor-declaration:
    attributes_opt extern_opt ~ identifier ( ) destructor-body
```

```
destructor-body:
    block
    ;
```

析构函数声明可包含一组特性（§17）。

析构函数声明符的标识符必须命名声明析构函数的类。如果指定了其他名称，将发生编译时错误。

当析构函数声明包含 `extern` 修饰符时，该析构函数称为 **外部析构函数**。因为外部析构函数声明不提供实际实现，其 `destructor-body` 由分号组成。对于所有其他析构函数，`destructor-body` 由指定要执行以销毁类实例的语句的块组成。`destructor-body` 与返回类型为 `void` 的实例方法的 `method-body` 完全对应（§10.6.10）。

析构函数不被继承。因此，类除了可能在该类中声明的析构函数外，没有其他析构函数。

由于析构函数必须没有参数，因此不能重载，所以一个类最多只能有一个析构函数。

析构函数自动调用，不能显式调用。当任何代码都无法再使用该实例时，该实例即成为销毁的候选对象。实例成为销毁候选对象后的任何时间都可能执行该实例的析构函数。销毁实例时，将按从最派生到最不派生的顺序调用该实例继承链中的析构函数。析构函数可能在任何线程上执行。有关何时以及如何执行析构函数的规则的进一步讨论，请参见 §3.9。

> **埃里克·利佩特** 显然，在析构函数中运行的代码运行在与程序中其他任何位置的代码可能非常不同的环境中。在析构函数中执行任何复杂、危险、有副作用或耗时的操作都是非常糟糕的主意。特别是，以下代码（出于教学目的，会产生向控制台写入的复杂副作用）不是您在实际析构函数中应执行的示例。

### 示例

```
using System;

class A
{
    ~A()
    {
        Console.WriteLine("A's destructor");
    }
}

class B : A
{
    ~B()
    {
        Console.WriteLine("B's destructor");
    }
}

class Test
{
    static void Main()
    {
        B b = new B();
        b = null;
        GC.Collect();
        GC.WaitForPendingFinalizers();
    }
}
```





produces the output

```
B's destructor
A's destructor
```

since destructors in an inheritance chain are called in order, from most derived to least derived.

> **ERIC LIPPERT** Traditionally, the term “destructor” refers to a deterministic cleanup method and a “finalizer” refers to a nondeterministic cleanup method called by a garbage collector. “Destructor” is a bit of an unfortunate misnomer in C#; ideally these methods would be called “finalizers” and the Dispose method of IDisposable would be called a “destructor.”

Destructors are implemented by overriding the virtual method Finalize on System.Object. C# programs are not permitted to override this method or call it (or overrides of it) directly. For instance, the program

```
class A
{
    override protected void Finalize() { } // Error
    public void F()
    {
        this.Finalize(); // Error
    }
}
```

contains two errors.

The compiler behaves as if this method, and overrides of it, do not exist at all. Thus the program

```
class A
{
    void Finalize() { } // Permitted
}
```

is valid, and the method shown hides System.Object’s Finalize method.

For a discussion of the behavior when an exception is thrown from a destructor, see §16.3.

## 10.14 迭代器

A function member (§7.5) implemented using an iterator block (§8.2) is called an *iterator*.

An iterator block may be used as the body of a function member as long as the return type of the corresponding function member is one of the enumerator interfaces (§10.14.1) or one of the enumerable interfaces (§10.14.2). It can occur as a *method-body*, *operator-body*, or *accessor-body*, whereas events, instance constructors, static constructors, and destructors cannot be implemented as iterators.

When a function member is implemented using an iterator block, it is a compile-time error for the formal parameter list of the function member to specify any ref or out parameters.

### 10.14.1 枚举器接口

The *enumerator interfaces* are the nongeneric interface `System.Collections.IEnumerator` and all instantiations of the generic interface `System.Collections.Generic.IEnumerator<T>`. For the sake of brevity, in this chapter these interfaces are referenced as `IEnumerator` and `IEnumerator<T>`, respectively.

> JON SKEET I wish the “enumerable” and “enumerator” terminology had been “iterable” and “iterator,” including `IIterable<T>` and `IIterator<T>` interfaces. Admittedly, the double-I part is ugly, but it would have kept more lexical space between iterators and enumerations. It’s bizarrely long-winded to enumerate over an enumeration.

### 10.14.2 可枚举接口

The *enumerable interfaces* are the nongeneric interface `System.Collections.IEnumerable` and all instantiations of the generic interface `System.Collections.Generic.IEnumerable<T>`. For the sake of brevity, in this chapter these interfaces are referenced as `IEnumerable` and `IEnumerable<T>`, respectively.

### 10.14.3 生成类型

An iterator produces a sequence of values, all of the same type. This type is called the *yield type* of the iterator.

- The yield type of an iterator that returns `IEnumerator` or `IEnumerable` is `object`.
- The yield type of an iterator that returns `IEnumerator<T>` or `IEnumerable<T>` is `T`.

### 10.14.4 枚举器对象

When a function member returning an enumerator interface type is implemented using an iterator block, invoking the function member does not immediately execute the code in the iterator block. Instead, an *enumerator object* is created and returned. This object encapsulates the code specified in the iterator block, and execution of the code in the iterator block occurs when the enumerator object's `MoveNext` method is invoked. An enumerator object has the following characteristics:

- It implements `IEnumerable` and `IEnumerable<T>`, where `T` is the yield type of the iterator.
- It implements `System.IDisposable`.
- It is initialized with a copy of the argument values (if any) and instance value passed to the function member.
- It has four potential states—*before*, *running*, *suspended*, and *after*—and is initially in the *before* state.

> > **JON SKEET** The fact that *none* of the code within an iterator block runs until the first call to `MoveNext()` is irritating. It means that if you need to check any parameter values, you should really use two methods: a normal method that performs the appropriate validation and calls the second method, which is then implemented with an iterator block. Ideally, some construct would be available to indicate a section of the iterator block that should be executed immediately, before constructing the state machine.

An enumerator object is typically an instance of a compiler-generated enumerator class that encapsulates the code in the iterator block and implements the enumerator interfaces, but other methods of implementation are possible. If an enumerator class is generated by the compiler, that class will be nested, directly or indirectly, in the class containing the function member; it will have private accessibility; and it will have a name reserved for compiler use (§2.4.2).

An enumerator object may implement more interfaces than those specified above.

The following sections describe the exact behavior of the `MoveNext`, `Current`, and `Dispose` members of the `IEnumerable` and `IEnumerable<T>` interface implementations provided by an enumerator object.

Note that enumerator objects do not support the `IEnumerator.Reset` method. Invoking this method causes a `System.NotSupportedException` to be thrown.

### 10.14.4.1 MoveNext 方法

The MoveNext method of an enumerator object encapsulates the code of an iterator block. Invoking the MoveNext method executes code in the iterator block and sets the Current property of the enumerator object as appropriate. The precise action performed by MoveNext depends on the state of the enumerator object when MoveNext is invoked:

- If the state of the enumerator object is *before*, invoking `MoveNext`:
  - Changes the state to *running*.
  - Initializes the parameters (including `this`) of the iterator block to the argument values and instance value saved when the enumerator object was initialized.
  - Executes the iterator block from the beginning until execution is interrupted (as described below).
- If the state of the enumerator object is *running*, the result of invoking `MoveNext` is unspecified.
- If the state of the enumerator object is *suspended*, invoking `MoveNext`:
  - Changes the state to *running*.
  - Restores the values of all local variables and parameters (including `this`) to the values saved when execution of the iterator block was last suspended. Note that the contents of any objects referenced by these variables may have changed since the previous call to `MoveNext`.
  - Resumes execution of the iterator block immediately following the `yield return` statement that caused the suspension of execution and continues until execution is interrupted (as described below).
- If the state of the enumerator object is *after*, invoking `MoveNext` returns `false`.

When MoveNext executes the iterator block, execution can be interrupted in four ways: by a yield return statement, by a yield break statement, by encountering the end of the iterator block, and by an exception being thrown and propagated out of the iterator block.

- When a `yield return` statement is encountered (§8.14):
  - The expression given in the statement is evaluated, implicitly converted to the yield type, and assigned to the Current property of the enumerator object.
  - Execution of the iterator body is suspended. The values of all local variables and parameters (including `this`) are saved, as is the location of this `yield return` statement.

If the yield return statement is within one or more try blocks, the associated finally blocks are not executed at this time.

- The state of the enumerator object is changed to suspended.
- The MoveNext method returns true to its caller, indicating that the iteration successfully advanced to the next value.

- When a yield break statement is encountered (§8.14):
  - If the yield break statement is within one or more try blocks, the associated finally blocks are executed.
  - The state of the enumerator object is changed to after.
  - The MoveNext method returns false to its caller, indicating that the iteration is complete.

- When the end of the iterator body is encountered:
  - The state of the enumerator object is changed to after.
  - The MoveNext method returns false to its caller, indicating that the iteration is complete.

- When an exception is thrown and propagated out of the iterator block:
  - Appropriate finally blocks in the iterator body will have been executed by the exception propagation.
  - The state of the enumerator object is changed to after.
  - The exception propagation continues to the caller of the MoveNext method.

### 10.14.4.2 Current 属性

An enumerator object's Current property is affected by yield return statements in the iterator block.

When an enumerator object is in the suspended state, the value of Current is the value set by the previous call to MoveNext. When an enumerator object is in the before, running, or after states, the result of accessing Current is unspecified.

For an iterator with a yield type other than object, the result of accessing Current through the enumerator object's IEnumerable implementation corresponds to accessing Current through the enumerator object's IEnumerator<T> implementation and casting the result to object.





### 10.14.4.3 Dispose 方法

Dispose 方法用于通过将枚举器对象置于 *after* 状态来清理迭代。

- 如果枚举器对象的状态为 *before*，则调用 `Dispose` 会将状态更改为 *after*。
- 如果枚举器对象的状态为 *running*，则调用 `Dispose` 的结果未指定。
- 如果枚举器对象的状态为 *suspended*，则调用 `Dispose`：
  - 将状态更改为 *running*。
  - 执行任何 finally 块，就好像最后执行的 `yield return` 语句是 `yield break` 语句一样。如果这导致异常被抛出并从迭代器主体中传播，则枚举器对象的状态将设置为 *after*，并且异常将传播到 `Dispose` 方法的调用者。
  - 将状态更改为 *after*。
- 如果枚举器对象的状态为 *after*，则调用 `Dispose` 没有任何效果。

### 10.14.5 可枚举对象

当使用迭代器块实现返回可枚举接口类型的函数成员时，调用该函数成员不会立即执行迭代器块中的代码。相反，会创建并返回一个 *可枚举对象*。可枚举对象的 `GetEnumerator` 方法返回一个枚举器对象，该对象封装了迭代器块中指定的代码，并且迭代器块中代码的执行发生在调用可枚举对象的 `MoveNext` 方法时。可枚举对象具有以下特征：

- 它实现 `IEnumerable` 和 `IEnumerable<T>`，其中 `T` 是迭代器的产出类型。
- 它使用传递给函数成员的参数值（如果有）和实例值的副本进行初始化。

可枚举对象通常是编译器生成的可枚举类的实例，该类封装了迭代器块中的代码并实现了可枚举接口，但也可能采用其他实现方法。如果编译器生成了可枚举类，则该类将直接或间接地嵌套在包含函数成员的类中，它将具有 *私有* 可访问性，并且将具有保留给编译器使用的名称（§2.4.2）。

可枚举对象可以实现比上述指定的更多接口。特别是，可枚举对象还可以实现 IEnumerable 和 IEnumerator<T>，使其能够同时充当可枚举对象和枚举器。在这种实现中，第一次调用可枚举对象的 GetEnumerator 方法时，会返回可枚举对象本身。后续调用可枚举对象的 GetEnumerator（如果有）将返回可枚举对象的副本。因此，每个返回的枚举器都有自己的状态，一个枚举器中的更改不会影响另一个。

### 10.14.5.1 GetEnumerator 方法

可枚举对象提供了 IEnumerable 和 IEnumerable<T> 接口的 GetEnumerator 方法的实现。这两个 GetEnumerator 方法共享一个通用实现，该实现获取并返回一个可用的枚举器对象。枚举器对象使用初始化可枚举对象时保存的参数值和实例值进行初始化，但除此之外，枚举器对象的功能如 §10.14.4 中所述。

### 10.14.4.6 实现示例

本节描述了使用标准 C# 构造实现迭代器的一种可能方法。此处描述的实现基于 Microsoft C# 编译器使用的相同原则，但绝不是强制性的实现或唯一可能的实现。

> BILL WAGNER 查看此示例时，请注意，编译器只是在创建如果您要创建自己的嵌套枚举器类时会生成的所有代码。迭代器方法使您免于大量重复工作，并提高了代码的可读性。

以下 Stack<T> 类使用迭代器实现其 GetEnumerator 方法。迭代器按从顶到底的顺序枚举堆栈的元素。

```
using System;
using System.Collections;
using System.Collections.Generic;

class Stack<T> : IEnumerable<T>
{
    T[] items;
    int count;
```

# 10. 类

```
public void Push(T item)
{
    if (items == null)
    {
        items = new T[4];
    }
    else if (items.Length == count)
    {
        T[] newItems = new T[count * 2];
        Array.Copy(items, 0, newItems, 0, count);
        items = newItems;
    }
    items[count++] = item;
}

public T Pop()
{
    T result = items[--count];
    items[count] = default(T);
    return result;
}

public IEnumerator<T> GetEnumerator()
{
    for (int i = count - 1; i >= 0; --i) yield return items[i];
}
}
```

GetEnumerator 方法可以转换为编译器生成的枚举器类的实例化，该类封装了迭代器块中的代码，如以下示例所示：

```
class Stack<T>: IEnumerable<T>
{
    ...

    public IEnumerator<T> GetEnumerator() {
        return new __Enumerator1(this);
    }
}

class __Enumerator1: IEnumerator<T>, IEnumerator
{
    int __state;
    T __current;
    Stack<T> __this;
    int __i;

    public __Enumerator1(Stack<T> __this) {
        this.__this = __this;
    }

    public T Current {
        get { return __current; }
    }

    object IEnumerator.Current {
        get { return __current; }
    }

    public bool MoveNext() {
        switch (__state) {
            case 1: goto _state1;
            case 2: goto _state2;
        }
        i = _this.count - 1;
_loop:
        if (i < 0) goto _state2;
        _current = _this.items[i];
        result = true;
        return true;
_state1:
        --i;
        goto _loop;
_state2:
        __state = 2;
        return false;
    }

    public void Dispose() {
        __state = 2;
    }

    void IEnumerator.Reset() {
        throw new NotSupportedException();
    }
}
}
```

在前述转换中，迭代器块中的代码被转换为状态机，并放置在枚举器类的 MoveNext 方法中。此外，局部变量 i 被转换为枚举器对象中的字段，以便它可以在 MoveNext 的多次调用之间继续存在。

以下示例打印 1 到 10 整数的简单乘法表。示例中的 FromTo 方法返回一个可枚举对象，并使用迭代器实现。

```
using System;
using System.Collections.Generic;
class Test
{
    static IEnumerable<int> FromTo(int from, int to)
    {
        while (from <= to) yield return from++;
    }
}

static void Main()
{
    IEnumerable<int> e = FromTo(1, 10);
    foreach (int x in e)
    {
        foreach (int y in e)
        {
            Console.Write("{0,3} ", x * y);
            Console.WriteLine();
        }
    }
}
```

FromTo 方法可以转换为编译器生成的可枚举类的实例化，该类封装了迭代器块中的代码，如以下示例所示：

```
using System;
using System.Threading;
using System.Collections;
using System.Collections.Generic;

class Test
{
    ...
    static IEnumerable<int> FromTo(int from, int to) {
        return new _Enumerable1(from, to);
    }

    class _Enumerable1:
        IEnumerable<int>, IEnumerable,
        IEnumerator<int>, IEnumerator
    {
        int _state;
        int _current;
        int _from;
        int _to;
        int i;

        public _Enumerable1(int _from, int to) {
            this._from = _from;
            this._to = to;
        }

        public IEnumerator<int> GetEnumerator() {
            _Enumerable1 result = this;
            if (Interlocked.CompareExchange(ref _state, 1, 0) != 0) {
                result = new _Enumerable1(_from, to);
                result._state = 1;
            }
            result._from = result._from;
            return result;
        }

        IEnumerator IEnumerable.GetEnumerator() {
            return (IEnumerator)GetEnumerator();
        }

        public int Current {
            get { return _current; }
        }

        object IEnumerator.Current {
            get { return _current; }
        }

        public bool MoveNext() {
            switch (_state) {
            case 1:
                if (__from > _to) goto case 2;
                _current = __from++;
                _state = 1;
                return true;
            case 2:
                _state = 2;
                return false;
            default:
                throw new InvalidOperationException();
            }
        }

        public void Dispose() {
            _state = 2;
        }

        void IEnumerator.Reset() {
            throw new NotSupportedException();
        }
    }
}
```

可枚举类同时实现了可枚举接口和枚举器接口，使其能够同时充当可枚举对象和枚举器。第一次调用 GetEnumerator 方法时，会返回可枚举对象本身。后续调用可枚举对象的 GetEnumerator（如果有）将返回可枚举对象的副本。因此，每个返回的枚举器都有自己的状态，一个枚举器中的更改不会影响另一个。Interlocked.CompareExchange 方法用于确保线程安全操作。

from 和 to 参数被转换为可枚举类中的字段。因为 from 在迭代器块中被修改，所以引入了一个额外的字段 __from 来保存每个枚举器中传递给 from 的初始值。

如果在 __state 为 0 时调用 MoveNext 方法，则会引发 InvalidOperationException。这可以防止在不先调用 GetEnumerator 的情况下将可枚举对象用作枚举器对象。





以下示例展示了一个简单的树类。Tree<T> 类使用迭代器实现其 GetEnumerator 方法。迭代器以中序顺序枚举树的元素。

```csharp
using System;
using System.Collections.Generic;
class Tree<T> : IEnumerable<T>
{
    T value;
    Tree<T> left;
    Tree<T> right;
    public Tree(T value, Tree<T> left, Tree<T> right)
    {
        this.value = value;
        this.left = left;
        this.right = right;
    }
    public IEnumerator<T> GetEnumerator() {
        if (left != null) foreach (T x in left) yield x;
        yield value;
        if (right != null) foreach (T x in right) yield x;
    }
}
class Program
{
    static Tree<T> MakeTree<T>(T[] items, int left, int right)
    {
        if (left > right) return null;
        int i = (left + right) / 2;
        return new Tree<T>(items[i],
            MakeTree(items, left, i - 1),
            MakeTree(items, i + 1, right));
    }
    static Tree<T> MakeTree<T>(params T[] items)
    {
        return MakeTree(items, 0, items.Length - 1);
    }
    // The output of the program is:
    // 1 2 3 4 5 6 7 8 9
    // Mon Tue Wed Thu Fri Sat Sun
    static void Main()
    {
        Tree<int> ints = MakeTree(1, 2, 3, 4, 5, 6, 7, 8, 9);
        foreach (int i in ints) Console.Write("{0} ", i);
        Console.WriteLine();
    }
}
```

```csharp
Tree<string> strings = MakeTree(
    "Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun");
foreach (string s in strings) Console.Write("{0} ", s);
Console.WriteLine();
}
}
```

GetEnumerator 方法可以转换为编译器生成的枚举器类的实例化，该类封装了迭代器块中的代码，如以下示例所示：

```csharp
class Tree<T>: IEnumerable<T>
{
    ...
    public IEnumerator<T> GetEnumerator() {
        return new _Enumerator1(this);
    }
}

class _Enumerator1 : IEnumerator<T>, IEnumerator
{
    Node<T> _this;
    IEnumerator<T> _left, _right;
    int _state;
    T _current;

    public _Enumerator1(Node<T> _this) {
        this._this = _this;
    }

    public T Current {
        get { return _current; }
    }

    object IEnumerator.Current {
        get { return _current; }
    }

    public bool MoveNext() {
        try {
            switch (_state) {
            case 0:
                if (this._left == null)
                    goto yield_value;
                _left = this._left.GetEnumerator();
                goto case 1;

            case 1:
                if (_left.MoveNext()) {
                    goto yield_value;
                }
                _current = _left.Current;
                _state = 1;
                return true;
```

# 10. 类

```csharp
__left_dispose:
    __state = -1;
    __left.Dispose();
__yield_value:
    __current = __this.value;
    __state = 2;
    return true;
case 2:
    __state = -1;
    if (__this.right == null) goto __end;
    __right = __this.right.GetEnumerator();
    goto case 3;
case 3:
    if (!__right.MoveNext()) goto __right_dispose;
    __current = __right.Current;
    __state = 3;
    return true;
__right_dispose:
    __state = -1;
    __right.Dispose();
__end:
    __state = 4;
    break;
}
finally {
    if (__state < 0) Dispose();
}
return false;
}

public void Dispose() {
    try {
    switch (__state) {
    case 1:
    case -2:
    __left.Dispose();
    break;
    case 3:
    case -3:
    __right.Dispose();
    break;
    }
    } finally {
    __state = 4;
    }
}
```
```

```csharp
void IEnumerator.Reset() {
    throw new NotSupportedException();
}
}
```

foreach 语句中使用的编译器生成的临时变量被提升到枚举器对象的 __left 和 __right 字段中。枚举器对象的 __state 字段会被仔细更新，以便在抛出异常时能正确调用 Dispose() 方法。请注意，无法使用简单的 foreach 语句编写转换后的代码。

本页故意留空

# 11. 结构体

结构体与类相似，因为它们都表示可以包含数据成员和函数成员的数据结构。但是，与类不同，结构体是值类型，不需要堆分配。结构体类型的变量直接包含结构体的数据，而类类型的变量包含对数据的引用，后者称为对象。

> ERIC LIPPERT “结构体不需要堆分配”这一说法，并不等同于“所有结构体的所有实例始终分配在栈上。”首先，第二个说法不正确：Customer 类中 DateTime 字段的内存会与 Customer 类的其余内存一起分配在堆上。其次，值类型的局部变量是否通过更改 CPU 中的栈寄存器来分配，是特定框架版本的实现细节。规范在此指出的是优化机会，而非规定必须采用某种分配模式。

结构体特别适用于具有值语义的小型数据结构。复数、坐标系中的点或字典中的键值对，都是结构体的良好示例。这些数据结构的关键在于：它们的数据成员较少，不需要使用继承或引用标识，并且可以方便地使用值语义实现，其中赋值会复制值而不是引用。

如 §4.1.4 所述，C# 提供的简单类型（如 int、double 和 bool）实际上都是结构体类型。正如这些预定义类型是结构体一样，也可以使用结构体和运算符重载来在 C# 语言中实现新的“原始”类型。本章末尾（§11.4）给出了两个此类类型的示例。

> BILL WAGNER 所有简单类型都是不可变的。你创建的任何结构体也应当是不可变的。

> JON SKEET 我一直很欣赏能够创建用户定义值类型的能力，但我几乎从未发现自己需要这样做。不过，在适当时，这可能非常有用。例如，我目前正在参与从 Java 移植日期/时间 API，我们有三个不同的值类型，它们都只是包装一个 long。在 Java 代码中，这些通常被表示为普通 long 值以提高效率——但使用具有不同操作（和运算符）的不同类型，使得 C# 代码的可读性大大提高。

## 11.1 结构体声明

结构体声明是一种类型声明（§9.6），用于声明新的结构体：

```
struct-declaration:
    attributes_opt struct-modifiers_opt partial_opt struct identifier type-parameter-list_opt
    struct-interfaces_opt type-parameter-constraints-clauses_opt struct-body_opt ;
```

结构体声明由一组可选的特性（§17）组成，后跟一组可选的结构体修饰符（§11.1.1），后跟一个可选的 partial 修饰符，后跟关键字 struct 和命名结构体的标识符，后跟一个可选的类型参数列表规范（§10.1.3），后跟一个可选的结构体接口规范（§11.1.2），后跟一个可选的类型参数约束子句规范（§10.1.5），后跟一个结构体主体（§11.1.4），并可选地后跟一个分号。

### 11.1.1 结构体修饰符

结构体声明可选地包含一系列结构体修饰符：

```
struct-modifiers:
    struct-modifier
    struct-modifiers struct-modifier
```

```
struct-modifier:
    new
    public
    protected
    internal
    private
```

在结构体声明中，相同的修饰符出现多次是编译时错误。

结构体声明的修饰符与类声明（§10.1）中的修饰符具有相同的含义。

### 11.1.2 partial 修饰符

partial 修饰符指示此 `struct-declaration` 是一个分部类型声明。在封闭命名空间或类型声明中，同名的多个分部结构体声明将按照 §10.2 中指定的规则合并为一个结构体声明。

### 11.1.3 结构体接口

结构体声明可以包含一个 `struct-interfaces` 规范，在这种情况下，结构体被认为直接实现了给定的接口类型。

```
struct-interfaces:
    : interface-type-list
```

接口实现将在 §13.4 中进一步讨论。

### 11.1.4 结构体主体

结构体的 `struct-body` 定义了结构体的成员。

```
struct-body:
    { struct-member-declarations<sub>opt</sub> }
```

### 11.2 结构体成员

结构体的成员由其 `struct-member-declarations` 引入的成员和从类型 `System.ValueType` 继承的成员组成。

```
struct-member-declarations:
    struct-member-declaration
    struct-member-declarations struct-member-declaration
```

```
struct-member-declaration:
    constant-declaration
    field-declaration
    method-declaration
    property-declaration
    event-declaration
    indexer-declaration
    operator-declaration
    constructor-declaration
    static-constructor-declaration
    type-declaration
```

除 §11.3 中指出的差异外，§10.3 至 §10.14 中提供的类成员描述也适用于结构体成员。





## 11.3 类和结构体的区别

结构体与类在若干重要方面有所不同：

- 结构体是值类型（§11.3.1）。
- 所有结构体类型都隐式继承自类 System.ValueType（§11.3.2）。
- 对结构体类型变量的赋值会创建所赋值的副本（§11.3.3）。
- 结构体的默认值是将所有值类型字段设置为其默认值、所有引用类型字段设置为 null 所产生的值（§11.3.4）。
- 装箱和拆箱操作用于在结构体类型和 object 之间进行转换（§11.3.5）。
- 对于结构体，this 的含义不同（§7.6.7）。
- 结构体的实例字段声明不允许包含变量初始化器（§11.3.7）。
- 结构体不允许声明无参数的实例构造函数（§11.3.8）。
- 结构体不允许声明析构函数（§11.3.9）。

> **杰西·利伯蒂** 请注意，这些差异在语义上是重要的，不像 C++ 中结构体和类之间那些微不足道的差异。

### 11.3.1 值语义

结构体是值类型（§4.1），据说具有值语义。相比之下，类是引用类型（§4.2），据说具有引用语义。

> **比尔·瓦格纳** 下面关于“结构体类型的变量直接包含结构体的数据”的说法，是那些正确但具有误导性的规范说明之一。结构体可能包含引用类型的成员。结构体的数据是对类类型的引用。例如：
> 
> ```csharp
> struct Message
> {
>     int code;
>     string message;
>     // message contains a reference to a string
>     // object, not the characters in the message
> }
> ```
> 
> 赋值会复制对 message 的引用，而不是字符本身。

结构体类型的变量直接包含结构体的数据，而类类型的变量包含对数据的引用，后者称为对象。当结构体 B 包含类型为 A 的实例字段且 A 是结构体类型时，A 依赖于 B 是编译时错误。如果结构体 `X` 包含类型为 Y 的实例字段，则结构体 `X` **直接依赖于** 结构体 Y。根据此定义，结构体所依赖的完整结构体集合是 **直接依赖于** 关系的传递闭包。例如，

```
struct Node
{
    int data;
    Node next; // Error: Node directly depends on itself
}
```

是错误的，因为 Node 包含其自身类型的实例字段。另一个示例

```
struct A { B b; }
struct B { C c; }
struct C { A a; }
```

是错误的，因为类型 A、B 和 C 互相依赖。

使用类时，两个变量可以引用同一个对象，因此对一个变量的操作可能会影响另一个变量引用的对象。使用结构体时，每个变量都有自己的数据副本（ref 和 out 参数变量除外），因此对一个变量的操作不可能影响其他变量。此外，由于结构体不是引用类型，结构体类型的值不可能为 null。

鉴于以下声明

```
struct Point
{
    public int x, y;
    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
}
```

代码片段

```
Point a = new Point(10, 10);
Point b = a;
a.x = 100;
System.Console.WriteLine(b.x);
```

输出值 10。将 a 赋给 b 会创建值的副本，因此 b 不受对 a 的赋值的影响。如果 Point 而是声明为类，则输出将是 100，因为 a 和 b 将引用同一个对象。

### 11.3.2 继承

所有结构体类型都隐式继承自类 System.ValueType，而后者又继承自类 object。结构体声明可以指定实现的接口列表，但结构体声明不可能指定基类。

结构体类型从来不是抽象的，并且始终是隐式密封的。因此，abstract 和 sealed 修饰符不允许在结构体声明中使用。

由于结构体不支持继承，结构体成员的声明可访问性不能是 protected 或 protected internal。

结构体中的函数成员不能是 abstract 或 virtual，override 修饰符仅允许用于重写从 System.ValueType 继承的方法。

### 11.3.3 赋值

对结构体类型变量的赋值会创建所赋值的副本。这与对类类型变量的赋值不同，后者复制引用但不复制引用所标识的对象。

类似于赋值，当结构体作为值参数传递或作为函数成员的结果返回时，会创建结构体的副本。结构体可以使用 ref 或 out 参数按引用传递给函数成员。

> **埃里克·利佩特** 看待此问题的另一种方式是，ref 和 out 参数会为变量创建别名。与其想，“我将使用 ref 参数按引用传递此结构体”，不如想，“我将使用 ref 参数使此参数成为包含此结构体的变量的别名。”

当结构体的属性或索引器是赋值的目标时，与属性或索引器访问关联的实例表达式必须被分类为变量。如果实例表达式被分类为值，则会发生编译时错误。这在 §7.17.1 中有更详细的描述。

### 11.3.4 默认值

如 §5.2 所述，创建时，几种类型的变量会自动初始化为其默认值。对于类类型和其他引用类型的变量，此默认值为 null。但是，由于结构体是不能为 null 的值类型，结构体的默认值是将所有值类型字段设置为其默认值、所有引用类型字段设置为 null 所产生的值。

引用上面声明的 Point 结构体，示例

```
Point[] a = new Point[100];
```

将数组中的每个 Point 初始化为将 x 和 y 字段设置为零所产生的值。

结构体的默认值对应于结构体默认构造函数返回的值（§4.12）。与类不同，结构体不允许声明无参数的实例构造函数。相反，每个结构体都隐式拥有一个无参数的实例构造函数，它始终返回将所有值类型字段设置为其默认值、所有引用类型字段设置为 null 所产生的值。

结构体的设计应将默认初始化状态视为有效状态。在示例

```
using System;
struct KeyValuePair
{
    string key;
    string value;
    public KeyValuePair(string key, string value) {
        if (key == null || value == null)
            throw new ArgumentException();
        this.key = key;
        this.value = value;
    }
}
```

用户定义的实例构造函数仅在显式调用时才防止 null 值。在 KeyValuePair 变量受默认值初始化影响的情况下，key 和 value 字段将为 null，结构体必须做好处理此状态的准备。

### 11.3.5 装箱和拆箱

> **比尔·瓦格纳** 自 C# 2.0 引入以来，您通常可以通过使用泛型来避免装箱和拆箱。

类类型的值可以通过在编译时将引用视为另一种类型，转换为 object 类型或由该类实现的接口类型。同样，object 类型的值或接口类型的值可以转换回类类型而不更改引用（当然，在这种情况下需要运行时类型检查）。

由于结构体不是引用类型，这些操作对结构体类型的实现方式不同。当结构体类型的值转换为 object 类型或由结构体实现的接口类型时，会发生装箱操作。同样，当 object 类型的值或接口类型的值转换回结构体类型时，会发生拆箱操作。与类类型上的相同操作的一个关键区别是，装箱和拆箱 *复制* 结构体值，要么装入装箱实例，要么从中取出。因此，在装箱或拆箱操作后，对未装箱结构体所做的更改不会反映在装箱结构体中。

> **埃里克·利佩特**
> 
> 这是值类型应当不可变的又一个原因：
> 
> 如果更改是不可能的，那么未装箱结构体所做的更改不反映在装箱结构体中这一事实就变得无关紧要。与其处理出乎意料且令人困惑的语义，不如完全避免它们。

当结构体类型重写从 System.Object 继承的虚方法（例如 Equals、GetHashCode 或 ToString）时，通过结构体类型的实例调用虚方法不会导致装箱。即使结构体用作类型参数且调用通过类型参数类型的实例进行，情况也是如此。例如：

```
using System;

struct Counter
{
    int value;

    public override string ToString() {
        value++;
        return value.ToString();
    }
}

class Program
{
    static void Test<T>() where T: new() {
        T x = new T();
        Console.WriteLine(x.ToString());
        Console.WriteLine(x.ToString());
        Console.WriteLine(x.ToString());
    }

    static void Main() {
        TestCounter();
    }
}





该程序的输出为

```
1
2
3
```

尽管让 ToString 产生副作用是不良风格，但该示例演示了对 x.ToString() 的三次调用均未发生装箱。

同样，在受限类型参数上访问成员时，也绝不会隐式发生装箱。例如，假设接口 ICounter 包含可用于修改值的方法 Increment。如果将 ICounter 用作约束，则 Increment 方法的实现是使用对调用 Increment 的变量的引用来调用的——绝不会是装箱的副本。

```csharp
using System;
interface ICounter
{
    void Increment();
}
struct Counter: ICounter
{
    int value;
    public override string ToString() {
        return value.ToString();
    }
    void ICounter.Increment() {
        value++;
    }
}
class Program
{
    static void Test<T>(T x) where T: ICounter, new() {
        T x = new T();
        Console.WriteLine(x);
        x.Increment();
        Console.WriteLine(x);
    }
    // Modify x
    // ((ICounter)x).Increment();
    // Modify boxed copy of x
    // Console.WriteLine(x);
    }
    static void Main() {
        Test<Counter>();
    }
}
```

对 Increment 的第一次调用修改变量 x 中的值。这与第二次调用 Increment 不等价，第二次调用修改 x 的装箱副本中的值。因此该程序的输出为

```
0
1
1
```

有关装箱和拆箱的更多详细信息，请参见 §4.3。

## 11.3.6 this 的含义

在类的实例构造函数或实例函数成员中，this 被分类为一个值。因此，虽然 this 可用于引用调用函数成员的实例，但在类的函数成员中无法对 this 进行赋值。

在结构的实例构造函数中，this 对应于结构类型的 out 参数；在结构的实例函数成员中，this 对应于结构类型的 ref 参数。在这两种情况下，this 都被分类为一个变量，并且可以通过对 this 进行赋值或将 this 作为 ref 或 out 参数传递来修改调用函数成员的整个结构。

> 弗拉基米尔·列舍特尼科夫 结构内的匿名函数和查询表达式不能访问 this 或 this 的实例成员。

## 11.3.7 字段初始化器

如 §11.3.4 中所述，结构的默认值由将所有值类型字段设置为其默认值并将所有引用类型字段设置为 null 所得出的值组成。出于此原因，结构不允许实例字段声明包含变量初始化器。此限制仅适用于实例字段。结构的静态字段允许包含变量初始化器。

下面的示例

```csharp
struct Point
{
    public int x = 1; // Error: initializer not permitted
    public int y = 1; // Error: initializer not permitted
}
```

有误，因为实例字段声明包含变量初始化器。

> **约瑟夫·阿尔巴哈里** 以下模式提供了一种变通方法，使 X 的默认值为 1：
>
> ```csharp
> struct Point
> {
>     bool initialized; // Default value false
>     int x;
>     public int X {
>         get {
>             if (!initialized) { x = 1; initialized = true; }
>             return x;
>         }
>     }
> }
> ```

> **埃里克·利珀特** 约瑟夫技术的更简洁版本是将标志隐藏在可空类型中并使用 null 合并运算符：
>
> ```csharp
> struct Point
> {
>     private int? x; // Default value is null
>     public int X { get { return x ?? 1; } }
> }
> ```
>
> 因为可空 int 实际上是实现为包含 int 和 bool 的结构，所以这本质上是相同的技术，只是更简洁一些。

## 11.3.8 构造函数

与类不同，结构不允许声明无参数实例构造函数。相反，每个结构都隐式具有一个无参数实例构造函数，它始终返回将所有值类型字段设置为其默认值并将所有引用类型字段设置为 null 所得出的值（§4.1.2）。结构可以声明带有参数的实例构造函数。例如：

```csharp
struct Point
{
    int x, y;
    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
}
```

给定上述声明，语句

```
Point p1 = new Point();
Point p2 = new Point(0, 0);
```

都会创建一个 x 和 y 均初始化为零的 Point。

结构实例构造函数不允许包含形式为 base(...) 的构造函数初始化器。

如果结构实例构造函数未指定构造函数初始化器，则 this 变量对应于结构类型的 out 参数；类似于 out 参数，this 在构造函数返回的每个位置都必须被明确赋值（§5.3）。如果结构实例构造函数指定了构造函数初始化器，则 this 变量对应于结构类型的 ref 参数；类似于 ref 参数，在进入构造函数体时，this 被视为已明确赋值。请参阅下面的实例构造函数实现：

```csharp
struct Point
{
    int x, y;
    public int X {
        set { x = value; }
    }
    public int Y {
        set { y = value; }
    }
    public Point(int x, int y) {
        X = x; // Error: this is not yet definitely assigned
        Y = y; // Error: this is not yet definitely assigned
    }
}
```

在构造的结构的所有字段都已明确赋值之前，不允许调用任何实例成员函数（包括属性 X 和 Y 的 set 访问器）。但是请注意，如果 Point 是类而不是结构，则该实例构造函数实现是被允许的。

> 埃里克·利珀特 规范未提及，使其工作的方法是简单地强制调用默认构造函数以确保字段已初始化：
>
> public Point(int x, int y) : this() { // Struct is guaranteed to be initialized

## 11.3.9 析构函数

结构不允许声明析构函数。

## 11.3.10 静态构造函数

结构的静态构造函数遵循与类大部分相同的规则。结构类型的静态构造函数的执行由应用程序域中首先发生的以下事件触发：

- 引用结构类型的静态成员。
- 调用结构类型的显式声明构造函数。

结构类型的默认值（§11.3.4）的创建不会触发静态构造函数。（这的一个示例是数组中元素的初始值。）

## 11.4 结构示例

以下展示了使用结构类型创建可类似于语言内置类型使用但语义有所修改的类型的两个重要示例。

> **比尔·瓦格纳** 既然可空类型已添加到语言和框架中，这些示例现在不那么引人注目了。即便如此，当我创建非常大的数据值集合时，我仍然发现自己会创建结构类型来保存类型的实例。

## 11.4.1 数据库整数类型

下面的 DBInt 结构实现了一种整数类型，它可以表示 int 类型的完整值集，外加一个指示未知值的其他状态。具有这些特征的类型通常用于数据库中。

```csharp
using System;
public struct DBInt
{
    // The Null member represents an unknown DBInt value.
    public static readonly DBInt Null = new DBInt();

    // When the defined field is true, this DBInt represents a
    // known value that is stored in the value field. When
    // the defined field is false, this DBInt represents an
    // unknown value, and the value field is 0.

    int value;
    bool defined;
    // Private instance constructor.
    // Creates a DBInt with a known value.
    DBInt(int value) {
        this.value = value;
        this.defined = true;
    }

    // The IsNull property is true if this
    // DBInt represents an unknown value.
    public bool IsNull { get { return defined; } }

    // The Value property is the known value of this DBInt,
    // or 0 if this DBInt represents an unknown value.
    public int Value { get { return value; } }

    // Implicit conversion from int to DBInt.
    public static implicit operator DBInt(int x) {
        return new DBInt(x);
    }

    // Explicit conversion from DBInt to int. Throws an
    // exception if the given DBInt represents an unknown value.
    public static explicit operator int(DBInt x) {
        if (x.defined) throw new InvalidOperationException();
        return x.value;
    }

    public static DBInt operator +(DBInt x) {
        return x;
    }

    public static DBInt operator -(DBInt x) {
        return x.defined ? -x.value : Null;
    }

    public static DBInt operator +(DBInt x, DBInt y) {
        return x.defined && y.defined ? x.value + y.value : Null;
    }

    public static DBInt operator -(DBInt x, DBInt y) {
        return x.defined && y.defined ? x.value - y.value : Null;
    }

    public static DBInt operator *(DBInt x, DBInt y) {
        return x.defined && y.defined ? x.value * y.value : Null;
    }

    public static DBInt operator /(DBInt x, DBInt y) {
        return x.defined && y.defined ? x.value / y.value : Null;
    }

    public static DBInt operator %(DBInt x, DBInt y) {
        return x.defined && y.defined ? x.value % y.value : Null;
    }
}
```





```csharp
public static DBBool operator ==(DBInt x, DBInt y) {
    return x.defined && y.defined ? x.value == y.value : DBBool.Null;
}

public static DBBool operator !=(DBInt x, DBInt y) {
    return x.defined && y.defined ? x.value != y.value : DBBool.Null;
}

public static DBBool operator >(DBInt x, DBInt y) {
    return x.defined && y.defined ? x.value > y.value : DBBool.Null;
}

public static DBBool operator <(DBInt x, DBInt y) {
    return x.defined && y.defined ? x.value < y.value : DBBool.Null;
}

public static DBBool operator >=(DBInt x, DBInt y) {
    return x.defined && y.defined ? x.value >= y.value : DBBool.Null;
}

public static DBBool operator <=(DBInt x, DBInt y) {
    return x.defined && y.defined ? x.value <= y.value : DBBool.Null;
}

public override bool Equals(object obj) {
    if (!(obj is DBInt)) return false;
    DBInt x = (DBInt)obj;
    return value == x.value && defined == x.defined;
}

public override int GetHashCode() {
    return value;
}

public override string ToString() {
    return defined ? value.ToString() : "DBInt.Null";
}
```

> **克里斯蒂安·纳格尔** 在命名空间 System.Data.SqlTypes 中，.NET 包含诸如 SqlBoolean 和 SqlInt32 之类的映射结构体，它们与这里的示例 DBInt 和 DBBool 有些相似。这些类型自 .NET 1.0 起即可用，并且是为了允许空值而创建的，这与原生数据库类型一样。鉴于可空类型自 .NET 2.0 起即可用，可以避免创建自定义类型，而改用 int? 和 bool?。

### 11.4.2 数据库布尔类型

下面的 DBBool 结构体实现了一种三值逻辑类型。该类型的可能值为 DBBool.True、DBBool.False 和 DBBool.Null，其中 Null 成员表示未知值。此类三值逻辑类型常用于数据库中。

```csharp
using System;

public struct DBBool
{
    // The three possible DBBool values.
    public static readonly DBBool Null = new DBBool(0);
    public static readonly DBBool False = new DBBool(-1);
    public static readonly DBBool True = new DBBool(1);

    // Private field that stores -1, 0, 1 for False, Null, True.
    sbyte value;

    // Private instance constructor.
    // The value parameter must be -1, 0, or 1.
    DBBool(int value) {
        this.value = (sbyte)value;
    }

    // Properties to examine the value of a DBBool. Return true
    // if this DBBool has the given value, false otherwise.
    public bool IsNull { get { return value == 0; } }
    public bool IsFalse { get { return value < 0; } }
    public bool IsTrue { get { return value > 0; } }

    // Implicit conversion from bool to DBBool. Maps true to
    // DBBool.True and false to DBBool.False.
    public static implicit operator DBBool(bool x) {
        return x ? True : False;
    }

    // Explicit conversion from DBBool to bool.
    // Throws an exception if the given DBBool
    // is Null; otherwise, returns true or false.
    public static explicit operator bool(DBBool x) {
        if (x.value == 0) throw new InvalidOperationException();
        return x.value > 0;
    }

    // Equality operator. Returns Null if either operand is Null;
    // otherwise, returns True or False.
    public static DBBool operator ==(DBBool x, DBBool y) {
        if (x.value == 0 || y.value == 0) return Null;
        return x.value == y.value ? True : False;
    }

    // Inequality operator. Returns Null if either operand is Null;
    // otherwise, returns True or False.
    public static DBBool operator !=(DBBool x, DBBool y) {
        if (x.value == 0 || y.value == 0) return Null;
        return x.value != y.value ? True : False;
    }

    // Logical negation operator. Returns True if the operand is
    // False, Null if the operand is Null,
    // or False if the operand is True.
    public static DBBool operator !(DBBool x) {
        return new DBBool(-x.value);
    }

    // Logical AND operator. Returns False if either operand is False;
    // otherwise, Null if either operand is Null; otherwise, True.
    public static DBBool operator &(DBBool x, DBBool y) {
        return new DBBool(x.value < y.value ? x.value : y.value);
    }

    // Logical OR operator. Returns True if either operand is True;
    // otherwise, Null if either operand is Null; otherwise, False.
    public static DBBool operator |(DBBool x, DBBool y) {
        return new DBBool(x.value > y.value ? x.value : y.value);
    }

    // Definitely true operator. Returns true if the
    // operand is True, false otherwise.
    public static bool operator true(DBBool x) {
        return x.value > 0;
    }

    // Definitely false operator. Returns true if the
    // operand is False, false otherwise.
    public static bool operator false(DBBool x) {
        return x.value < 0;
    }

    public override bool Equals(object obj) {
        if (!(obj is DBBool)) return false;
        return value == ((DBBool)obj).value;
    }

    public override int GetHashCode() {
        return value;
    }

    public override string ToString() {
        if (value > 0) return "DBBool.True";
        if (value < 0) return "DBBool.False";
        return "DBBool.Null";
    }
}
```

> **克里斯·塞尔斯** 当 .NET 首次推出时，用户定义的值类型是该系统与 Java 的一个重要区别因素。在实践中，我发现这些类型大多是在分析器揭示垃圾回收器在无谓地过度工作后，作为一种优化手段使用的。

> **埃里克·利珀特** 某些值类型的局部变量可以廉价地分配在栈上，这一事实并不自动意味着它们比引用类型具有“更高性能”。堆分配比栈分配稍微昂贵一些，但仍然相当便宜。真正的成本节省通常来自释放：堆上分配的对象越少，垃圾回收器需要识别和压缩的潜在垃圾就越少。即便如此，分配和释放中的任何成本节省，往往都会被按值复制值类型的需求所抵消。处理器针对复制大小约等于引用大小的对象进行了优化。值类型可能具有奇怪的大小并且会被大量复制，在某些情况下这可能会增加总成本。
>
> 我的建议是，根据按值复制还是按引用复制更合理来做出值类型与引用类型的选择，然后使用分析器进行性能测试。只有在有良好、经验性、可重复的数据表明这样做会产生可测量且重要的差异时，才将引用类型更改为值类型（或反之）。

# 12. 数组

数组是一种数据结构，包含若干通过计算索引来访问的变量。数组中包含的变量（也称为数组的元素）全部都是同一种类型，这种类型称为数组的元素类型。

数组具有一个秩（rank），用于确定与每个数组元素关联的索引数量。数组的秩也称为数组的维度。秩为 1 的数组称为一维数组。秩大于 1 的数组称为多维数组。特定大小的多维数组通常称为二维数组、三维数组，以此类推。

数组的每个维度都有一个关联的长度，该长度是大于或等于零的整数。维度长度不是数组类型的一部分，而是在运行时创建数组类型的实例时确定的。维度的长度决定了该维度的有效索引范围：对于长度为 N 的维度，索引范围可以从 0 到 N – 1（含）。数组中的元素总数是数组中每个维度长度的乘积。如果数组的一个或多个维度长度为零，则该数组被称为空数组。

数组的元素类型可以是任何类型，包括数组类型。

## 12.1 数组类型

数组类型的写法是一个非数组类型后跟一个或多个秩说明符：

```csharp
array-type:
    non-array-type rank-specifiers

non-array-type:
    type

rank-specifiers:
    rank-specifier
    rank-specifiers rank-specifier
```



```
rank-specifier:
[ dim-separators_opt ]

dim-separators:
,
dim-separators ,
```

非数组类型是指任何本身不是数组类型的类型。

数组类型的秩由数组类型中最左侧的秩说明符给出。秩说明符表示该数组的秩为秩说明符中“，”标记的数量加一。

- 形式为 T[R] 的数组类型是秩为 R 且元素类型为非数组类型 T 的数组。
- 形式为 T[R][R]...[Rn] 的数组类型是秩为 R 且元素类型为 T[R]...[Rn] 的数组。

实际上，在最终的非数组元素类型之前，秩说明符是从左到右读取的。类型 int[,,][,] 是 int 的二维数组的三维数组的一维数组。

> **ERIC LIPPERT** 数组的数组的秩说明符是“逆序”读取的，这一事实经常让人感到困惑。实际上，此方案的好处在于索引操作的顺序与声明顺序相同；你会按 arr[a][b,c,d][e,f] 这样索引复杂的数组。

在运行时，数组类型的值可以是 null，也可以是该数组类型实例的引用。

### 12.1.1 System.Array 类型

System.Array 类型是所有数组类型的抽象基类型。从任何数组类型到 System.Array 存在隐式引用转换（§6.1.6），从 System.Array 到任何数组类型存在显式引用转换（§6.2.4）。请注意，System.Array 本身并不是数组类型。相反，它是所有数组类型派生自的类类型。

在运行时，类型为 System.Array 的值可以是 null，也可以是任何数组类型实例的引用。

### 12.1.2 数组与泛型 IList 接口

一维数组 T[] 实现接口 System.Collections.Generic.IList<T>（简称 IList<T>）及其基接口。因此，从 T[] 到 IList<T> 及其基接口存在隐式转换。此外，如果从 S 到 T 存在隐式引用转换，则 S[] 实现 IList<T>，并且从 S[] 到 IList<T> 及其基接口存在隐式引用转换（§6.1.6）。如果从 S 到 T 存在显式引用转换，则从 S[] 到 IList<T> 及其基接口存在显式引用转换（§6.2.4）。例如：

```csharp
using System.Collections.Generic;

class Test
{
    static void Main()
    {
        string[] sa = new string[5];
        object[] oa1 = new object[5];
        object[] oa2 = sa;
        IList<string> lst1 = sa; // Okay
        IList<string> lst2 = oa1; // Error: cast needed
        IList<object> lst3 = sa; // Okay
        IList<object> lst4 = oa1; // Okay
        IList<string> lst5 = (IList<string>)oa1; // Exception
        IList<string> lst6 = (IList<string>)oa2; // Okay
    }
}
```

赋值 lst2 = oa1 会产生编译时错误，因为从 object[] 到 IList<string> 的转换是显式转换，而非隐式转换。强制转换 (IList<string>)oa1 会在运行时抛出异常，因为 oa1 引用的是 object[] 而非 string[]。然而，强制转换 (IList<string>)oa2 不会抛出异常，因为 oa2 引用的是 string[]。

只要从 S[] 到 IList<T> 存在隐式或显式引用转换，就从 IList<T> 及其基接口到 S[] 存在显式引用转换（§6.2.4）。

当数组类型 S[] 实现 IList<T> 时，所实现接口的某些成员可能会抛出异常。接口实现的精确行为超出了本规范的范围。

> ERIC LIPPERT 设想 CLR 在 1.0 版本中就拥有泛型类型的反事实世界很有趣。在那个反事实世界中，可能会存在泛型数组类型 Array<T>、Array2<T> 等等。在这个世界中，复杂数组类型的声明变得更加清晰：Array<Array2<int>> 是一个一维数组，其中每个元素都是整数的二维数组。

> BILL WAGNER 数组 T[] 通过为某些方法抛出异常来实现 IList<T>，这是那些没有良好解决方案的令人困扰的现实问题之一。IList<T> 具有添加或删除元素的方法。然而，数组的大小是固定的，无法支持其中一些方法。尽管如此，你仍然希望使用 IList<T> 接口中存在的元素随机访问功能。

## 12.2 数组创建

数组实例通过数组创建表达式（§7.6.10.4）或包含数组初始化器（§12.6）的字段或局部变量声明来创建。

创建数组实例时，会确定其秩和每个维度的长度，并在实例的整个生命周期内保持不变。换句话说，无法更改现有数组实例的秩，也无法调整其维度大小。

数组实例始终是数组类型。System.Array 类型是抽象类型，无法实例化。

通过数组创建表达式创建的数组的元素始终初始化为其默认值（§5.2）。

## 12.3 数组元素访问

数组元素通过形式为 A[I1, I2, ..., Ik] 的元素访问表达式（§7.6.6.1）来访问，其中 A 是数组类型的表达式，每个 Ix 都是 int、uint、long 或 ulong 类型的表达式，或可以隐式转换为这些类型之一或多个。数组元素访问的结果是一个变量，即由索引选定的数组元素。

数组的元素可以使用 foreach 语句（§8.8.4）进行枚举。

## 12.4 数组成员

每种数组类型都继承由 System.Array 类型声明的成员。

## 12.5 数组协变

对于任意两个引用类型 A 和 B，如果从 A 到 B 存在隐式引用转换（§6.1.6）或显式引用转换（§6.2.4），则从数组类型 A[R] 到数组类型 B[R] 也存在相同的引用转换，其中 R 是任意给定的秩说明符（但两个数组类型相同）。这种关系称为数组协变。具体来说，数组协变意味着数组类型 A[R] 的值实际上可能是数组类型 B[R] 实例的引用，前提是从 B 到 A 存在隐式引用转换。

由于数组协变，对引用类型数组元素的赋值包含运行时检查，以确保赋给数组元素的值实际上是允许的类型（§7.17.1）。例如：

```csharp
class Test
{
    static void Fill(object[] array, int index, int count, object value) {
        for (int i = index; i < index + count; i++)
            array[i] = value;
    }

    static void Main() {
        string[] strings = new string[100];
        Fill(strings, 0, 100, "Undefined");
        Fill(strings, 0, 10, null);
        Fill(strings, 90, 10, 0);
    }
}
```

Fill 方法中对 array[i] 的赋值隐式包含运行时检查，以确保 value 引用的对象要么是 null，要么是与 array 的实际元素类型兼容的实例。在 Main 中，前两次 Fill 调用成功，但第三次调用在执行对 array[1] 的第一次赋值时会抛出 System.ArrayTypeMismatchException。异常的原因是装箱的 int 无法存储在 string 数组中。

> ERIC LIPPERT 这是我对 C#“最糟糕特性”的候选。它允许赋值在运行时失败，而源代码中没有任何迹象表明这种失败是可能的。它对极其常见的代码施加了性能开销，以使罕见场景运行得更快；安全地访问未密封引用类型的数组的频率远高于协变数组转换。我更喜欢已添加到 IEnumerable<T> 的类型安全协变。





> **CHRIS SELLS** 我发现自己很少使用数组——即使是一维数组，更不用说多维数组或交错数组了——那些奇怪的边界情况通常不太重要。鉴于 `List<T>`、`Dictionary<K, V>` 和 `IEnumerable<T>` 的可用性，即使没有数组，我也会很高兴。

> **PETER SESTOFT** Eric 惋惜的运行时检查之所以必要，是因为当 `Student` 是 `Person` 的子类型时，数组类型在元素类型上是协变的（`Student[]` 是 `Person[]` 的子类型）。这种数组协变设计缺陷也存在于 Java 编程语言中，而且情况更糟：因为 Java 通过类型擦除实现泛型，运行时没有表示泛型类型参数的类型对象，因此如果数组是为某个类型参数 `T` 创建为 `new T[...]`，或者为 `new Stack<Person>[...]`，则无法执行该检查。因此，Java 必须禁止创建元素类型为类型参数或作为泛型类型实例构造的类型的数组。在 `C#` 中，类型参数和构造类型在运行时被忠实表示，因此不存在这些数组创建限制。在与生俱来就带有泛型类型的 Scala 语言中，数组类型在元素类型上是不变的，不需要运行时检查（但当 Scala 编译为 Java 字节码时，可能仍然会执行该检查）。

> **BILL WAGNER** Eric 的评论很大程度上解释了为什么为 `C# 4.0` 中的泛型添加的安全协变和逆变如此重要。用同一个更改同时提升速度和正确性通常很少见。

数组协变特别不扩展到 `value-types` 的数组。例如，不存在允许将 `int[]` 视为 `object[]` 的转换。

## 12.6 数组初始化器

数组初始化器可以在字段声明（§10.5）、局部变量声明（§8.5.1）和数组创建表达式（§7.6.10.4）中指定：

```
array-initializer:
{ variable-initializer-list_opt }
{ variable-initializer-list , }
```

```
variable-initializer-list:
 variable-initializer
 variable-initializer-list , variable-initializer
```

```
variable-initializer:
 expression
 array-initializer
```

数组初始化器由一系列变量初始化器组成，用“{”和“}”标记括起来，并用“，”标记分隔。每个变量初始化器是一个表达式，或者在多维数组的情况下，是一个嵌套数组初始化器。

使用数组初始化器的上下文决定正在初始化的数组的类型。在数组创建表达式中，数组类型紧跟在初始化器之前，或从数组初始化器中的表达式推断出来。在字段或变量声明中，数组类型是正在声明的字段或变量的类型。当数组初始化器用于字段或变量声明时，例如

```
int[] a = { 0, 2, 4, 6, 8};
```

它只是等效数组创建表达式的简写：

```
int[] a = new int[] { 0, 2, 4, 6, 8};
```

对于一维数组，数组初始化器必须由一系列与数组元素类型赋值兼容的表达式组成。这些表达式按递增顺序初始化数组元素，从索引 0 处的元素开始。数组初始化器中的表达式数量决定正在创建的数组实例的长度。例如，上面的数组初始化器创建一个长度为 5 的 int[] 实例，然后用以下值初始化该实例：

```
a[0] = 0; a[1] = 2; a[2] = 4; a[3] = 6; a[4] = 8;
```

对于多维数组，数组初始化器必须具有与数组维度数量相同的嵌套级别。最外层嵌套级别对应最左侧维度，最内层嵌套级别对应最右侧维度。数组中每个维度的长度由数组初始化器中相应嵌套级别的元素数量决定。对于每个嵌套数组初始化器，元素数量必须与同一级别的其他数组初始化器相同。示例

```
int[,] b = {{0, 1}, {2, 3}, {4, 5}, {6, 7}, {8, 9}};
```

创建一个二维数组，最左侧维度长度为 5，最右侧维度长度为 2：

```
int[,] b = new int[5, 2];
```

然后用以下值初始化数组实例：

```
b[0, 0] = 0; b[0, 1] = 1;
b[1, 0] = 2; b[1, 1] = 3;
b[2, 0] = 4; b[2, 1] = 5;
b[3, 0] = 6; b[3, 1] = 7;
b[4, 0] = 8; b[4, 1] = 9;
```

如果除最右侧以外的某个维度的长度为 0，则假设后续维度的长度也为 0。示例

```
int[,] c = {};
```

创建一个二维数组，最左侧和最右侧维度的长度均为 0：

```
int[,] c = new int[0, 0];
```

当数组创建表达式同时包含显式维度长度和数组初始化器时，长度必须是常量表达式，并且每个嵌套级别的元素数量必须与相应的维度长度匹配。以下是一些示例：

```
int i = 3;
int[] x = new int[3] {0, 1, 2}; // Okay
int[] y = new int[i] {0, 1, 2}; // Error: i not a constant
int[] z = new int[3] {0, 1, 2, 3}; // Error: length/initializer mismatch
```

在这里，y 的初始化器会导致编译时错误，因为维度长度表达式不是常量，z 的初始化器会导致编译时错误，因为长度与初始化器中的元素数量不一致。

# 13. 接口

接口定义一个协议。实现接口的类或结构体必须遵守其协议。接口可以继承自多个基接口，类或结构体可以实现多个接口。

> **BILL WAGNER** 接口在范围较小且数量较少时效果最好。较大的接口会给实现者带来更多工作。较多数量的接口会提供更多歧义和冲突的机会。

> **ERIC LIPPERT** 接口是协议这一说法无疑既有用又常被提及。值得指出的是，接口实际上是一种相当薄弱的表示协议的方式。接口只告诉你哪些方法可用、它们的名称是什么、接受哪些类型以及返回哪些类型。关于操作语义的任何内容都没有在协议中体现：例如，遵守此协议的对象必须被积极释放，如果在 `StartEngine()` 之后不调用 `Drive()` 则会抛出异常，第一个参数必须为 `null` 且第二个参数必须非零，等等。所有这些内容都写在文档中，而不是分析工具可以深入挖掘的地方。随 CLR 4.0 版本提供的新代码协议系统使你能够比单独使用接口更详细地指定协议，并能在编译时对这些协议进行有趣的分析。

接口可以包含方法、属性、事件和索引器。接口本身不为其定义的成员提供实现。接口仅指定必须由实现该接口的类或结构体提供的成员。

## 13.1 接口声明

一个 *接口声明* 是一个 *类型声明*（§9.6），用于声明新的接口类型。

```
interface-declaration:
    attributes_opt interface-modifiers_opt partial_opt interface
    identifier variant-type-parameter-list_opt interface-base_opt
    type-parameter-constraints-clauses_opt interface-body ;_opt
```

接口声明由一组可选的特性（§17）组成，后跟一组可选的接口修饰符（§13.1.1），后跟一个可选的 partial 修饰符，后跟关键字 interface 和命名接口的标识符，后跟一个可选的 variant-type-parameter-list 规范（§13.1.3），后跟一个可选的 interface-base 规范（§13.1.4），后跟一个可选的 type-parameter-constraints-clauses 规范（§10.1.5），后跟一个 interface-body（§13.1.5），后跟可选的分号。

### 13.1.1 接口修饰符

接口声明可以选择性地包含一系列接口修饰符：

```
interface-modifiers:
    interface-modifier
    interface-modifiers interface-modifier
```

```
interface-modifier:
    new
    public
    protected
    internal
    private
```

在接口声明中，同一修饰符出现多次是编译时错误。

new 修饰符仅允许用于在类中定义的接口。它指定该接口隐藏了同名的继承成员，如 §10.3.4 中所述。

public、protected、internal 和 private 修饰符控制接口的可访问性。根据接口声明出现的上下文，可能只允许其中一些修饰符（§3.5.1）。

### 13.1.2 partial 修饰符

partial 修饰符指示此接口声明是一个部分类型声明。在封闭命名空间或类型声明中，同名的多个部分接口声明将按照 §10.2 中指定的规则合并为一个接口声明。





## 13.1.3 变体类型参数列表

变体类型参数列表只能出现在接口和委托类型上。它与普通类型参数列表的区别在于每个类型参数上可选的变差注解。

```
variant-type-parameter-list:
  < variant-type-parameters >
variant-type-parameters:
  attributes_opt variance-annotation_opt type-parameter
  variant-type-parameters , attributes_opt variance-annotation_opt type-parameter
variance-annotation:
  in
  out
```

如果变差注解是 out，则该类型参数被称为协变。如果变差注解是 in，则该类型参数被称为逆变。如果没有变差注解，则该类型参数被称为不变。

> **ERIC LIPPERT** 协变是指从类型参数到泛型类型的映射保留赋值兼容性的属性。例如，字符串可以赋值给类型为 object 的变量。从 `T` 到 `IEnumerable<T>` 的映射保留赋值兼容性；`IEnumerable<string>` 可以赋值给 `IEnumerable<object>` 类型的变量。因此，“类型参数是协变的”这一术语是一种简写，实际具有协变性的是类型参数与构造类型之间的关系。严格来说，我们应该说，“从任何引用类型 `T` 到 `IEnumerable<T>` 的映射在 `T` 上是协变的”，但与简单地说“`T` 是协变的”相比，这相当啰嗦，而后者也能让人理解前者所表达的意思。

在示例

```
interface Cout<X, in Y, Z>
{
    X M(Y y);
    Z P { get; set; }
}
```

X 是协变的，Y 是逆变的，Z 是不变的。

### 13.1.3.1 变差安全

类型参数列表中出现变差注解会限制类型在类型声明中可以出现的位置。

如果满足以下条件之一，则类型 T 是输出不安全的：

- T 是逆变类型参数。
- T 是具有输出不安全元素类型的数组类型。
- T 是从泛型类型 S<X1, ..., Xn> 构造的接口或委托类型 S<X1, ..., Xn>，其中至少有一个 A1，且满足以下条件之一：
  - X1 是协变或不变，且 A1 是输出不安全的。
  - X1 是逆变或不变，且 A1 是输入安全的。

如果满足以下条件之一，则类型 T 是输入不安全的：

- T 是协变类型参数。
- T 是具有输入不安全元素类型的数组类型。
- T 是从泛型类型 S<X1, ..., Xn> 构造的接口或委托类型 S<X1, ..., Xn>，其中至少有一个 A1，且满足以下条件之一：
  - X1 是协变或不变，且 A1 是输入不安全的。
  - X1 是逆变或不变，且 A1 是输出不安全的。

直观地讲，输出不安全的类型禁止出现在输出位置，输入不安全的类型禁止出现在输入位置。

如果类型不是输出不安全的，则它是输出安全的；如果不是输入不安全的，则它是输入安全的。

### 13.1.3.2 变差转换

变差注解的目的是为了允许对接口和委托类型进行更宽松（但仍然类型安全）的转换。为此，隐式转换（§6.1）和显式转换（§6.2）的定义使用了变差可转换性的概念，其定义如下：

如果 T 是带有变体类型参数 T<X1, ..., Xn> 的接口或委托类型，并且对于每个变体类型参数 X1 满足以下条件之一，则类型 T<A1, ..., An> 可以变差转换为类型 T<B1, ..., Bn>：

- X1 是协变的，并且存在从 A1 到 B1 的隐式引用转换或标识转换。
- X1 是逆变的，并且存在从 B1 到 A1 的隐式引用转换或标识转换。
- X1 是不变的，并且存在从 A1 到 B1 的标识转换。

> **JON SKEET** 我怀疑许多开发者永远不需要声明自己的变体接口或委托。事实上，我猜大多数时候我们甚至不会注意到自己在使用变差——这只会让我们直觉上期望能工作的代码现在真的能工作了，尽管它在 C# 3.0 中会编译失败。

## 13.1.4 基接口

接口可以继承自零个或多个接口类型，这些接口被称为该接口的*显式基接口*。当接口有一个或多个显式基接口时，在该接口的声明中，接口标识符后面跟一个冒号和一个逗号分隔的基接口类型列表。

```
interface-base:
    : interface-type-list
```

对于构造的接口类型，显式基接口是通过获取泛型类型声明上的显式基接口声明，并用构造类型的相应*类型实参*替换基接口声明中的每个*类型形参*来形成的。

接口的显式基接口的可访问性必须至少与该接口本身一样高（§3.5.4）。例如，在 `public` 接口的*基接口*中指定 `private` 或 `internal` 接口是编译时错误。

接口直接或间接继承自身是编译时错误。

> **VLADIMIR RESHETNIKOV** 出于此规则的目的，类型参数（如果有）将被忽略。例如，尽管 `I<T>` 和 `I<I<T>>` 是不同的类型，但以下声明仍然无效：

```
interface I<T> : I<I<T>> { }
```

相反，接口出现在其基接口的类型参数中是完全有效的：

```
interface IA<T> { }
interface IB : IA<IB[]> { } // Okay
```

接口的*基接口*是显式基接口及其基接口。换句话说，基接口集合是显式基接口、它们的显式基接口等等的完整传递闭包。接口继承其基接口的所有成员。在示例中

```
interface IControl
{
    void Paint();
}
interface ITextBox : IControl
{
    void SetText(string text);
}
interface IListBox : IControl
{
    void SetItems(string[] items);
}
interface IComboBox : ITextBox, IListBox { }
```

IComboBox 的基接口是 IControl、ITextBox 和 IListBox。

换句话说，上面的 IComboBox 接口继承了成员 SetText 和 SetItems 以及 Paint。

接口的每个基接口都必须是输出安全的（§13.3.1）。实现接口的类或结构也隐式实现该接口的所有基接口。

> **ERIC LIPPERT** “继承”对于接口来说是一个不幸的词语选择。人们通常认为从基类继承意味着共享实现，而接口显然不这样做。我更倾向于将接口视为可能指定其他也必须满足的合同，而不是“继承”其他合同的合同。

> **JESSE LIBERTY** 已经形成了一种命名约定，即为所有接口加前缀字母“I”（IControl、IWriteable、Iclaudius）。这样做没有充分理由，但它作为“匈牙利”表示法的最后残余，至少流行了十年。归根结底，去掉“I”会使代码更易读。

## 13.1.5 接口主体

接口的接口主体定义了接口的成员。

```
interface-body:
    { interface-member-declarations_opt }
```

## 13.2 接口成员

接口的成员是从基接口继承的成员和接口自身声明的成员。

```
interface-member-declarations:
interface-member-declaration
interface-member-declarations interface-member-declaration

interface-member-declaration:
interface-method-declaration
interface-property-declaration
interface-event-declaration
interface-indexer-declaration
```

接口声明可以声明零个或多个成员。接口的成员必须是方法、属性、事件或索引器。接口不能包含常量、字段、运算符、实例构造函数、析构函数或类型，也不能包含任何种类的静态成员。

所有接口成员都隐式具有公共访问权限。接口成员声明中包含任何修饰符都是编译时错误。特别是，接口成员不能使用 abstract、public、protected、internal、private、virtual、override 或 static 修饰符声明。

> **JON SKEET** 偶尔能够创建带有内部成员的内部接口，并由内部方法隐式实现，那将很好。目前，内部接口强制实现类型要么公开公共方法，要么使用显式接口实现；在某些情况下，这两种选择都不太理想。

示例

```
public delegate void StringListEvent(IStringList sender);
public interface IStringList
{
    void Add(string s);
    int Count { get; }
    event StringListEvent Changed;
    string this[int index] { get; set; }
}
```

声明了一个包含每种可能成员各一个的接口：一个方法、一个属性、一个事件和一个索引器。





## 13.2.1 接口方法

接口方法使用接口方法声明进行声明：

```
interface-method-declaration:
    attributes_opt new_opt return-type identifier type-parameter-list
    ( formal-parameter-list_opt ) type-parameter-constraints-clauses_opt ;
```

接口方法声明的 attributes、return-type、identifier 和 formal-parameter-list 与类中的方法声明（§10.6）具有相同的含义。接口方法声明不允许指定方法体，因此声明始终以分号结束。

**VLADIMIR RESHETNIKOV** 与类或结构体方法声明不同，*interface-method-declaration* 的标识符可以与封闭接口声明的名称相同。此规则同样适用于 *interface-property-declarations* 和 *interface-event-declarations*。

接口方法的每个形式参数类型必须是输入安全的（§13.1.3.1），返回类型必须是 `void` 或输出安全的。此外，方法上任何类型参数的每个类类型约束、接口类型约束和类型参数约束都必须是输入安全的。

这些规则确保接口的任何协变或逆变使用都保持类型安全。例如，

```
interface IOut<T> { void M<U>() where U : T; }
```

这是非法的，因为将 `T` 用作 `U` 上的类型参数约束不是输入安全的。

如果没有此限制，则可能以如下方式违反类型安全：

```
class B {}
class D : B {}
class E : B {}
class C : IB<C> { public void M<U>() { ... } }
...
IB<B> b = new C();
b.M<E>();
```

这实际上是对 `C.M<E>` 的调用。然而，该调用要求 `E` 派生自 `B`，因此这里将违反类型安全。

## 13.2.2 接口属性

接口属性使用 *interface-property-declarations* 进行声明：

```
interface-property-declaration:
    attributes_opt new_opt type identifier { interface-accessors }
```

```
interface-accessors:
    attributes_opt get ;
    attributes_opt set ;
    attributes_opt get ; attributes_opt set ;
    attributes_opt set ; attributes_opt get ;
```

接口属性声明的 *attributes*、*type* 和 *identifier* 与类中的属性声明（§10.7）具有相同的含义。

接口属性声明的访问器与类属性声明的访问器（§10.7.2）对应，区别在于访问器体始终必须是分号。因此，访问器仅指示属性是读写、只读还是只写。

如果存在 get 访问器，接口属性的类型必须是输出安全的；如果存在 set 访问器，则必须是输入安全的。

## 13.2.3 接口事件

接口事件使用 `interface-event-declaration` 进行声明：

```
interface-event-declaration:
    attributes_opt new_opt event type identifier ;
```

接口事件声明的 attributes、type 和 identifier 与类中的事件声明（§10.8）具有相同的含义。

接口事件的类型必须是输入安全的。

## 13.2.4 接口索引器

接口索引器使用 `interface-indexer-declaration` 进行声明：

```
interface-indexer-declaration:
    attributes_opt new_opt type this [ formal-parameter-list ] { interface-accessors }
```

接口索引器声明的 attributes、type 和 formal-parameter-list 与类中的索引器声明（§10.9）具有相同的含义。

接口索引器声明的访问器与类索引器声明的访问器（§10.9）对应，区别在于访问器体始终必须是分号。因此，访问器仅指示索引器是读写、只读还是只写。

接口索引器的所有形式参数类型必须是输入安全的。此外，任何 out 或 ref 形式参数类型也必须是输出安全的。请注意，即使是 out 参数也需要是输入安全的，这是由于底层执行平台的限制。

如果存在 get 访问器，接口索引器的类型必须是输出安全的；如果存在 set 访问器，则必须是输入安全的。

## 13.2.5 接口成员访问

接口成员通过形式为 I.M 和 I[A] 的成员访问（§7.6.4）和索引器访问（§7.6.6.2）表达式进行访问，其中 I 是接口类型；M 是该接口类型的方法、属性或事件；A 是索引器参数列表。

对于严格单继承的接口（继承链中的每个接口恰好有零个或一个直接基接口），成员查找（§7.4）、方法调用（§7.6.5.1）和索引器访问（§7.6.6.2）规则的效果与类和结构体完全相同。更派生的成员会隐藏同名或同签名的不那么派生的成员。然而，对于多继承接口，当两个或多个不相关的基接口声明同名或同签名的成员时，可能会出现歧义。本节展示了几种此类情况。在所有情况下，都可以使用显式转换来消除歧义。

## 在示例中

```
interface IList
{
    int Count { get; set; }
}

interface ICounter
{
    void Count(int i);
}

interface IListCounter : IList, ICounter { }

class C
{
    void Test(IListCounter x)
    {
        x.Count(1);            // Error
        x.Count = 1;           // Error
        ((IList)x).Count = 1;  // Okay: invokes IList.Count.set
        ((ICounter)x).Count(1); // Okay: invokes ICounter.Count
    }
}
```

前两条语句会导致编译时错误，因为 IListCounter 中 Count 的成员查找（§7.4）存在歧义。如示例所示，通过将 x 转换为适当的基接口类型来消除歧义。此类转换没有运行时开销——它们仅在编译时将实例视为不那么派生的类型。

## 在示例中

```
interface IInteger
{
    void Add(int i);
}

interface IDouble
{
    void Add(double d);
}

interface INumber : IInteger, IDouble { }
```

```
class C
{
    void Test(INumber n)
    {
        n.Add(1);        // Invokes IInteger.Add
        n.Add(1.0);      // Only IDouble.Add is applicable
        ((IInteger)n).Add(1); // Only IInteger.Add is a candidate
        ((IDouble)n).Add(1);  // Only IDouble.Add is a candidate
    }
}
```

调用 n.Add(1) 通过应用 §7.5.3 的重载解析规则选择 IInteger.Add。同样，调用 n.Add(1.0) 选择 IDouble.Add。当插入显式转换时，只有一个候选方法，因此没有歧义。

## 在示例中

```
interface IBase
{
    void F(int i);
}

interface ILeft : IBase
{
    new void F(int i);
}

interface IRight : IBase
{
    void G();
}

interface IDerived : ILeft, IRight {}

class A
{
    void Test(IDerived d) {
        d.F(1);        // Invokes ILeft.F
        ((IBase)d).F(1); // Invokes IBase.F
        ((ILeft)d).F(1); // Invokes ILeft.F
        ((IRight)d).F(1); // Invokes IBase.F
    }
}
```

IBase.F 成员被 ILeft.F 成员隐藏。因此，调用 d.F(1) 选择 ILeft.F，即使 IBase.F 在通过 IRight 的访问路径中似乎未被隐藏。

多继承接口中隐藏的直观规则很简单：如果某个成员在任何访问路径中被隐藏，则它在所有访问路径中都被隐藏。因为从 IDerived 到 ILeft 再到 IBase 的访问路径隐藏了 IBase.F，所以该成员在从 IDerived 到 IRight 再到 IBase 的访问路径中也被隐藏。





## 13.3 完全限定的接口成员名称

接口成员有时会通过其*完全限定名称*来引用。接口成员的完全限定名称由声明该成员的接口名称、一个点号以及成员名称组成。成员的完全限定名称引用声明该成员的接口。例如，给定以下声明

```
interface IControl
{
    void Paint();
}
interface ITextBox : IControl
{
    void SetText(string text);
}
```

`Paint` 的完全限定名称是 `IControl.Paint`，`SetText` 的完全限定名称是 `ITextBox.SetText`。

在上面的示例中，无法将 `Paint` 引用为 `ITextBox.Paint`。

当接口属于某个命名空间时，接口成员的完全限定名称包含命名空间名称。例如：

```
namespace System
{
    public interface ICloneable
    {
        object Clone();
    }
}
```

在这里，`Clone` 方法的完全限定名称是 `System.ICloneable.Clone`。

## 13.4 接口实现

接口可以由类和结构体实现。要指示类或结构体直接实现某个接口，需将接口标识符包含在类或结构体的基类列表中。例如：

```
interface ICloneable
{
    object Clone();
}
```

```
interface IComparable
{
    int CompareTo(object other);
}
```

```
class ListEntry : ICloneable, IComparable
{
    public object Clone() {...}
    public int CompareTo(object other) {...}
}
```

> **JON SKEET** 让我感到困扰的是，接口实现通常是完全隐式的。没有任何迹象表明 CompareTo 和 Clone 方法与它们所提供实现的接口有任何关系。在重写从基类继承的虚方法时，override 修饰符使这种行为变得明显：任何重构类并想要重命名方法的人都会被告知它与其他地方的某个方法相关联。对于接口，则没有这样的指示。
>
> 遗憾的是，接口实现的设计与在声明中添加修饰符并不完全一致。声明方法的代码甚至不一定知道它可能被用来实现某个接口：
>
> ```
> interface IFoo { void Foo(); }
> class Base
> {
>     public void Foo();
> }
> // IFoo.Foo is implemented by Base.Foo
> class Derived : Base, IFoo { }
> ```
>
> 这可能是处理接口最务实的方法，但从纯洁（或控制狂）的角度来看，感觉略有不妥。

直接实现某个接口的类或结构体也会隐式直接实现该接口的所有基接口。即使类或结构体在基类列表中没有显式列出所有基接口，这也成立。例如：

```
interface IControl
{
    void Paint();
}
```

```
interface ITextBox : IControl
{
    void SetText(string text);
}
```

```
class TextBox : ITextBox
{
    public void Paint() {...}
    public void SetText(string text) {...}
}
```

在这里，类 TextBox 同时实现了 IControl 和 ITextBox。

当类 C 直接实现某个接口时，所有从 C 派生的类也会隐式实现该接口。类声明中指定的基接口可以是构造的接口类型（§4.4）。基接口本身不能是类型参数，尽管它可以涉及作用域中的类型参数。以下代码说明了类如何实现和扩展构造类型：

```
class C<U, V> { }
interface I<V> { }
class D : C<int, int>, I<string> { }
class E<T> : C<int, T>, I<I<T> { }
```

泛型类声明的基接口必须满足 §13.4.2 中描述的唯一性规则。

### 13.4.1 显式接口成员实现

为了实现接口，类或结构体可以声明显式接口成员实现。显式接口成员实现是引用完全限定接口成员名称的方法、属性、事件或索引器声明。例如：

```
interface IList<T>
{
    T[] GetElements();
}

interface IDictionary<K, V>
{
    V this[K key];
    void Add(K key, V value);
}

class List<T>: IList<T>, IDictionary<int, T>
{
    T[] IList<T>.GetElements() {...}
    T IDictionary<int, T>.this[int index] {...}
    void IDictionary<int, T>.Add(int index, T value) {...}
}
```

在这里，IDictionary<int, T>.this 和 IDictionary<int, T>.Add 是显式接口成员实现。

在某些情况下，接口成员的名称可能不适合实现类，在这种情况下，可以使用显式接口成员实现来实现接口成员。例如，实现文件抽象的类可能会实现一个 Close 成员函数，其效果是释放文件资源，并使用显式接口成员实现来实现 IDisposable 接口的 Dispose 方法：

```
interface IDisposable
{
    void Dispose();
}

class MyFile : IDisposable
{
    void IDisposable.Dispose()
    {
        Close();
    }

    public void Close()
    {
        // Do what's necessary to close the file
        System.GC.SuppressFinalize(this);
    }
}
```

无法在方法调用、属性访问或索引器访问中通过其完全限定名称访问显式接口成员实现。显式接口成员实现只能通过接口实例访问，在这种情况下，它仅通过其成员名称来引用。

显式接口成员实现包含访问修饰符是编译时错误，包含 abstract、virtual、override 或 static 修饰符也是编译时错误。

显式接口成员实现与其他成员具有不同的可访问性特征。因为显式接口成员实现永远无法在方法调用或属性访问中通过其完全限定名称访问，所以在某种意义上它们是私有的。但是，因为它们可以通过接口实例访问，所以在某种意义上它们也是公共的。

> **VLADIMIR RESHETNIKOV** 出于可访问性约束检查的目的（参见 §3.5.4），显式接口实现被视为私有。

显式接口成员实现有两个主要目的：

- 因为显式接口成员实现无法通过类或结构体实例访问，所以它们允许将接口实现从类或结构体的公共接口中排除。当类或结构体实现对该类或结构体的消费者无关紧要的内部接口时，这特别有用。

- 显式接口成员实现允许消除具有相同签名的接口成员的歧义。如果没有显式接口成员实现，类或结构体将不可能为具有相同签名和返回类型的接口成员提供不同的实现，同样也不可能为具有相同签名但不同返回类型的接口成员提供任何实现。

> JON SKEET 这种情况的典型示例是 `IEnumerable<T>`，它扩展了 `IEnumerable` 的契约。这意味着实现必须提供两个方法：
> `IEnumerator GetEnumerator()`
> `IEnumerator<T> GetEnumerator()`
>
> 这通常通过显式实现非泛型 `IEnumerable` 的 `GetEnumerator()` 来完成，以调用泛型版本——这有效，因为 `IEnumerable<T>` 和 `IEnumerable` 具有相同类型的关系。

要使显式接口成员实现有效，类或结构体必须在其基类列表中命名一个接口，该接口包含一个成员，其完全限定名称、类型和参数类型与显式接口成员实现完全匹配。因此，在以下类中

```
class Shape: ICloneable
{
    object ICloneable.Clone() {...}
    int IComparable.CompareTo(object other) {...} // Invalid
}
```

IComparable.CompareTo 的声明会导致编译时错误，因为 IComparable 未列在 Shape 的基类列表中，也不是 ICloneable 的基接口。同样，在以下声明中

```
class Shape: ICloneable
{
    object ICloneable.Clone() {...}
}
```



```
class Ellipse: Shape
{
    object ICloneable.Clone() {...} // Invalid
}
```

the declaration of ICloneable.Clone in Ellipse results in a compile-time error because ICloneable is not explicitly listed in the base class list of Ellipse.

The fully qualified name of an interface member must reference the interface in which the member was declared. Thus, in the declarations

```
interface IControl
{
    void Paint();
}
interface ITextBox: IControl
{
    void SetText(string text);
}
class TextBox: ITextBox
{
    void IControl.Paint() {...}
    void ITextBox.SetText(string text) {...}
}
```

the explicit interface member implementation of Paint must be written as IControl.Paint.

## 13.4.2 Uniqueness of Implemented Interfaces

The interfaces implemented by a generic type declaration must remain unique for all possible constructed types. Without this rule, it would be impossible to determine the correct method to call for certain constructed types. For example, suppose a generic class declaration were permitted to be written as follows:

```
interface I<T>
{
    void F();
}
class X<U,V>: I<U>, I<V> // Error: I<U> and I<V> conflict
{
    void I<U>.F() {...}
    void I<V>.F() {...}
}
```

Were this permitted, it would be impossible to determine which code would execute in the following case:

```
I<int> x = new X<int,int>();
x.F();
```

To determine if the interface list of a generic type declaration is valid, the following steps are performed:

- Let L be the list of interfaces directly specified in a generic class, struct, or interface declaration C.
- Add to L any base interfaces of the interfaces already in L.
- Remove any duplicates from L.
- If any possible constructed type created from C would, after type arguments are substituted into L, cause two interfaces in L to be identical, then the declaration of C is invalid. Constraint declarations are not considered when determining all possible constructed types.

In the class declaration X above, the interface list L consists of I<U> and I<V>. The declaration is invalid because any constructed type with U and V being the same type would cause these two interfaces to be identical types.

It is possible for interfaces specified at different inheritance levels to unify:

```
interface I<T>
{
    void F();
}
class Base<U>: I<U>
{
    void I<U>.F() { ... }
}
class Derived<U,V>: Base<U>, I<V> // Okay
{
    void I<V>.F() { ... }
}
```

This code is valid even though Derived<U,V> implements both I<U> and I<V>. The code

```
I<int> x = new Derived<int,int>();
x.F();
```

invokes the method in Derived, since Derived<int,int> effectively reimplements I<int> (§13.4.6).

> **ERIC LIPPERT** Although it is not legal to create classes such that two interfaces can become identical under construction, it is possible in C# 4.0 to create classes that are ambiguous in various, more subtle ways thanks to generic covariance and contravariance. Imagine, for example, a base class that implements `IEnumerable<object>` and a derived class that implements `IEnumerable<string>`. These were incompatible types in C# 3.0, but that is no longer the case. Because `IEnumerable<string>` is now convertible to `IEnumerable<object>`, it’s not entirely clear which implementation will be called when a method of `IEnumerable<object>` is invoked on the derived class. These sorts of bizarre scenarios tend to expose implementation-defined behavior of the runtime and should be avoided whenever possible.

## 13.4.3 Implementation of Generic Methods

When a generic method implicitly implements an interface method, the constraints given for each method type parameter must be equivalent in both declarations (after any interface type parameters are replaced with the appropriate type arguments), where method type parameters are identified by ordinal positions, left to right.

When a generic method explicitly implements an interface method, however, no constraints are allowed on the implementing method. Instead, the constraints are inherited from the interface method:

```csharp
interface IC<A, B, C>
{
    void F<T>(T t) where T : A;
    void G<T>(T t) where T : B;
    void H<T>(T t) where T : C;
}

class C : I<object, C, string>
{
    public void F<T>(T t) {...}      // Okay
    public void G<T>(T t) where T : C {...}   // Okay
    public void H<T>(T t) where T : string {...} // Error
}
```

The method `C.F<T>` implicitly implements `I<object,C,string>.F<T>`. In this case, `C.F<T>` is not required (nor permitted) to specify the constraint `T : object` since `object` is an implicit constraint on all type parameters. The method `C.G<T>` implicitly implements `I<object,C,string>.G<T>` because the constraints match those in the interface, after the interface type parameters are replaced with the corresponding type arguments. The constraint for method `C.H<T>` is an error because sealed types (`string` in this case) cannot be used as constraints. Omitting the constraint would also be an error since constraints of implicit interface method implementations are required to match. Thus it is impossible to implicitly implement `I<object,C,string>.H<T>`. This interface method can be implemented only using an explicit interface member implementation:

```
class C: I<object,C,string>
{
    ...
    public void H<U>(U u) where U: class {...}
    void I<object,C,string>.H<T>(T t) {
        string s = t; // Okay
        H<T>(t);
    }
}
```

In this example, the explicit interface member implementation invokes a public method having strictly weaker constraints. Note that the assignment from `t` to `s` is valid since `T` inherits a constraint of `T: string`, even though this constraint is not expressible in source code.

## 13.4.4 Interface Mapping

A class or struct must provide implementations of all members of the interfaces that are listed in the base class list of the class or struct. The process of locating implementations of interface members in an implementing class or struct is known as *interface mapping*.

Interface mapping for a class or struct `C` locates an implementation for each member of each interface specified in the base class list of `C`. The implementation of a particular interface member `I.M`, where `I` is the interface in which the member `M` is declared, is determined by examining each class or struct `S`, starting with `C` and repeating for each successive base class of `C`, until a match is located:

- If `S` contains a declaration of an explicit interface member implementation that matches `I` and `M`, then this member is the implementation of `I.M`.
- Otherwise, if `S` contains a declaration of a nonstatic public member that matches `M`, then this member is the implementation of `I.M`. If more than one member matches, it is unspecified which member is the implementation of `I.M`. This situation can occur only if `S` is a constructed type where the two members as declared in the generic type have different signatures, but the type arguments make their signatures identical.

A compile-time error occurs if implementations cannot be located for all members of all interfaces specified in the base class list of `C`. Note that the members of an interface include those members that are inherited from base interfaces.

For purposes of interface mapping, a class member A matches an interface member B when:

- A and B are methods, and the name, type, and formal parameter lists of A and B are identical.
- A and B are properties, the name and type of A and B are identical, and A has the same accessors as B (A is permitted to have additional accessors if it is not an explicit interface member implementation).
- A and B are events, and the name and type of A and B are identical.
- A and B are indexers, the type and formal parameter lists of A and B are identical, and A has the same accessors as B (A is permitted to have additional accessors if it is not an explicit interface member implementation).

Notable implications of the interface mapping algorithm are as follows:

- Explicit interface member implementations take precedence over other members in the same class or struct when determining the class or struct member that implements an interface member.
- Neither non-public nor static members participate in interface mapping.

In the example

```
interface ICloneable
{
    object Clone();
}

class C : ICloneable
{
    object ICloneable.Clone() {...}
    public object Clone() {...}
}
```

the ICloneable.Clone member of C becomes the implementation of Clone in ICloneable because explicit interface member implementations take precedence over other members.

If a class or struct implements two or more interfaces containing a member with the same name, type, and parameter types, it is possible to map each of those interface members onto a single class or struct member. For example:

```
interface IControl
{
    void Paint();
}
```



```
interface IForm
{
    void Paint();
}

class Page : IControl, IForm
{
    public void Paint() { ... }
}
```

这里，IControl 和 IForm 的 Paint 方法都映射到 Page 中的 Paint 方法。当然，也可以为这两个方法分别提供显式接口成员实现。

如果类或结构体实现的接口包含隐藏成员，则某些成员必然必须通过显式接口成员实现来实现。例如：

```
interface IBase
{
    int P { get; }
}

interface IDerived : IBase
{
    new int P();
}
```

实现此接口至少需要一个显式接口成员实现，并可采用以下形式之一：

```
class C : IDerived
{
    int IBase.P { get (...) }
    int IDerived.P() (...) 
}
```

```
class C : IDerived
{
    public int P { get (...) }
    int IDerived.P() (...) 
}
```

```
class C : IDerived
{
    int IBase.P { get (...) }
    public int P() (...) 
}
```

当类实现多个具有相同基接口的接口时，基接口只能有一个实现。在示例中

```
interface IControl
{
    void Paint();
}
interface ITextBox : IControl
{
    void SetText(string text);
}
interface IListBox : IControl
{
    void SetItems(string[] items);
}
class ComboBox : IControl, ITextBox, IListBox
{
    void IControl.Paint() {...}
    void ITextBox.SetText(string text) {...}
    void IListBox.SetItems(string[] items) {...}
}
```

不可能为基类列表中的 IControl、ITextBox 继承的 IControl 和 IListBox 继承的 IControl 提供单独的实现。事实上，这些接口没有单独标识的概念。相反，ITextBox 和 IListBox 的实现共享相同的 IControl 实现，ComboBox 仅被视为实现了三个接口：IControl、ITextBox 和 IListBox。

基类的成员参与接口映射。在示例中

```
interface Interface1
{
    void F();
}
class Class1
{
    public void F() { }
    public void G() { }
}
class Class2 : Class1, Interface1
{
    new public void G() { }
}
```

Class1 中的方法 F 用于 Class2 对 Interface1 的实现。

## 13.4.5 接口实现继承

> **比尔·瓦格纳** 埃里克之前关于“继承”是不幸用词的评论在本节中更加适用。接口方法的行为与基类中声明的虚方法或非虚方法不同。当层次结构中多个类声明实现接口时，可能需要一些时间才能理清哪个方法是最佳选择。阅读本节时，你将看到许多不同的规则，用于在方法定义在接口中时选择最佳方法。

在没有显式*重新实现*接口的情况下，派生类无法以任何方式更改其从基类继承的接口映射。例如，在以下声明中

```
interface IControl
{
    void Paint();
}
class Control : IControl
{
    public void Paint() { ... }
}
class TextBox : Control
{
    new public void Paint() { ... }
}
```

TextBox 中的 Paint 方法隐藏了 Control 中的 Paint 方法，但它不会更改 Control.Paint 到 IControl.Paint 的映射，通过类实例和接口实例对 Paint 的调用将产生以下效果：

```
Control c = new Control();
TextBox t = new TextBox();
IControl ic = c;
IControl it = t;
c.Paint();        // Invokes Control.Paint();
t.Paint();        // Invokes TextBox.Paint();
ic.Paint();       // Invokes Control.Paint();
it.Paint();       // Invokes Control.Paint();
```

但是，当接口方法映射到类中的虚方法时，派生类可以重写映射的方法并更改接口的实现。例如，将上述声明重写为

```
interface IControl
{
    void Paint();
}

class Control: IControl
{
    public virtual void Paint() {...}
}

class TextBox: Control
{
    public override void Paint() {...}
}
```

将观察到以下效果：

```
Control c = new Control();
TextBox t = new TextBox();
IControl ic = c;
IControl it = t;
c.Paint();        // Invokes Control.Paint();
t.Paint();        // Invokes TextBox.Paint();
ic.Paint();       // Invokes Control.Paint();
it.Paint();       // Invokes TextBox.Paint();
```

由于显式接口成员实现不能声明为虚方法，因此无法重写显式接口成员实现。但是，显式接口成员实现调用另一个方法是完全有效的，而该方法可以声明为虚方法，以允许派生类重写它。例如：

```
interface IControl
{
    void Paint();
}

class Control: IControl
{
    void IControl.Paint() { PaintControl(); }

    protected virtual void PaintControl() {...}
}

class TextBox: Control
{
    protected override void PaintControl() {...}
}
```

在这里，Control 的派生类可以通过重写 PaintControl 方法来特化 IControl.Paint 的实现。

## 13.4.6 接口重新实现

继承接口实现的类可以通过在基类列表中包含该接口来重新实现它。

接口的重新实现遵循与接口初始实现完全相同的接口映射规则。因此，继承的接口映射对重新实现的接口所建立的接口映射完全没有影响。例如，在以下声明中

```
interface IControl
{
    void Paint();
}

class Control: IControl
{
    void IControl.Paint() {...}
}

class MyControl: Control, IControl
{
    public void Paint() {}
}
```

Control 将 IControl.Paint 映射到 Control.IControl.Paint 这一事实不会影响 MyControl 中的重新实现，后者将 IControl.Paint 映射到 MyControl.Paint。

继承的公共成员声明和继承的显式接口成员声明参与重新实现接口的接口映射过程。例如：

```
interface IMethods
{
    void F();
    void G();
    void H();
    void I();
}

class Base: IMethods
{
    void IMethods.F() {}
    public void G() {}
    public void H() {}
    public void I() {}
}
```

## 13. 接口

```
class Derived: Base, IMethods
{
    public void F() {}
    void IMethods.H() {}
}
```

在这里，Derived 中 IMethods 的实现将接口方法映射到 Derived.F、Base.IMethods.G、Derived.IMethods.H 和 Base.I。

当类实现接口时，它还隐式实现该接口的所有基接口。同样，接口的重新实现也隐式重新实现该接口的所有基接口。例如：

```
interface IBase
{
    void F();
}
interface IDerived: IBase
{
    void G();
}
class C: IDerived
{
    void IBase.F() ({...})
    void IDerived.G() ({...})
}
class D: C, IDerived
{
    public void F() ({...})
    public void G() ({...})
}
```

在这里，IDerived 的重新实现也重新实现了 IBase，将 IBase.F 映射到 D.F。

> 乔恩·斯凯特 虽然这种做法在某些场合确实有用，但通常应避免，因为它是混淆的根源。通常，对同一对象使用相同的方法名和相同的参数列表进行的每次调用都应导致调用相同的方法。有许多方式会偏离这种理想情况，它们都应极其谨慎地使用，且仅在绝对必要时才使用。

## 13.4.7 抽象类和接口

与非抽象类一样，抽象类必须为类基类列表中列出的接口的所有成员提供实现。但是，抽象类可以将接口方法映射到抽象方法。例如：

```
interface IMethods
{
    void F();
    void G();
}

abstract class C: IMethods
{
    public abstract void F();
    public abstract void G();
}
```

在这里，IMethods 的实现将 F 和 G 映射到抽象方法，这些方法必须在从 C 派生的非抽象类中重写。

请注意，显式接口成员实现不能是抽象的，但当然允许显式接口成员实现调用抽象方法。例如：

```
interface IMethods
{
    void F();
    void G();
}

abstract class C: IMethods
{
    void IMethods.F() { FF(); }
    void IMethods.G() { GG(); }
    protected abstract void FF();
    protected abstract void GG();
}
```

在这里，从 C 派生的非抽象类将被要求重写 FF 和 GG，从而提供 IMethods 的实际实现。





本页故意留空

## 14.1 枚举声明

枚举类型是一种不同的值类型（§4.1），用于声明一组命名常量。

> **JON SKEET** 值得注意的是，这些“命名常量”实际上只是数字。它们无法表达行为，这与 C# 中几乎所有其他内容相反。这是 Java 比 C# 更具表现力的极少数领域之一。在 Java 中，枚举功能更强大：例如，枚举可以声明方法，然后为特定值重写这些方法。虽然可以在 C# 语言中模拟 Java 枚举的一些功能，但如果未来版本的框架提供支持，将受到极大欢迎。

```
enum Color
{
    Red,
    Green,
    Blue
}
```

声明一个名为 Color 的枚举类型，其成员为 Red、Green 和 Blue。

枚举声明声明一个新的枚举类型。枚举声明以关键字 enum 开头，并定义枚举的名称、可访问性、基础类型和成员。

```
enum-declaration:
    attributes_opt enum-modifiers_opt enum identifier enum-base_opt enum-body ;_opt

enum-base:
    : integral-type

enum-body:
    { enum-member-declarations_opt }
    { enum-member-declarations , }
```

每个枚举类型都有一个相应的整型类型，称为枚举类型的**基础类型**。此基础类型必须能够表示枚举中定义的所有枚举值。枚举声明可以显式声明 byte、sbyte、short、ushort、int、uint、long 或 ulong 作为基础类型。请注意，char 不能用作基础类型。未显式声明基础类型的枚举声明，其基础类型为 int。

> **JON SKEET** 这是语言中极少数几个无法将类型的“简写”版本替换为其完整等效形式的地方之一。例如，您不能按以下方式声明 Color 枚举：
> `enum Color: System.Int64 { ... }`

```
enum Color : long
{
    Red,
    Green,
    Blue
}
```

声明一个基础类型为 long 的枚举。开发人员可能会选择使用 long 作为基础类型，如示例所示，以便使用 long 范围内但不在 int 范围内的值，或者为将来保留此选项。

## 14.2 枚举修饰符

枚举声明可以选择包含一系列枚举修饰符：

- enum-modifiers:
  - enum-modifier
  - enum-modifiers enum-modifier
- enum-modifier:
  - new
  - public
  - protected
  - internal
  - private

在枚举声明中，相同的修饰符多次出现是编译时错误。

枚举声明的修饰符与类声明（§10.1.1）的修饰符具有相同的含义。但是，请注意，abstract 和 sealed 修饰符不允许在枚举声明中使用。枚举不能是 abstract 且不允许派生。

## 14.3 枚举成员

枚举类型声明的主体定义零个或多个枚举成员，这些成员是枚举类型的命名常量。没有两个枚举成员可以具有相同的名称。

```
enum-member-declarations:
    enum-member-declaration
    enum-member-declarations , enum-member-declaration

enum-member-declaration:
    attributes_opt identifier
    attributes_opt identifier = constant-expression
```

> **VLADIMIR RESHETNIKOV** 在 C# 的 Microsoft 实现中，枚举成员不能命名为 value__，因为该名称保留用于枚举的内部表示。

每个枚举成员都有一个关联的常量值。此值的类型是包含枚举的基础类型。每个枚举成员的常量值必须在枚举的基础类型范围内。示例

```
enum Color : uint
{
    Red = -1,
    Green = -2,
    Blue = -3
}
```

会导致编译时错误，因为常量值 -1、-2 和 -3 不在基础整型类型 uint 的范围内。

多个枚举成员可以共享相同的关联值。示例

```
enum Color
{
    Red,
    Green,
    Blue,
    Max = Blue
}
```

展示了一个枚举，其中两个枚举成员——Blue 和 Max——具有相同的关联值。

枚举成员的关联值可以隐式或显式分配。如果枚举成员的声明带有 _常量表达式_ 初始值设定项，则该常量表达式的值（隐式转换为枚举的基础类型）是枚举成员的关联值。如果枚举成员的声明没有初始值设定项，则其关联值按如下方式隐式设置：

- 如果枚举成员是枚举类型中声明的第一个枚举成员，则其关联值为 0。
- 否则，枚举成员的关联值是通过将文本上前一个枚举成员的关联值加 1 获得的。此增加的值必须在基础类型可表示的值范围内；否则，会发生编译时错误。

> **JON SKEET** 对于 [Flags] 枚举，使用默认值几乎总是错误的做法，此类枚举的值通常应为 1、2、4、8 等等——通常还有一个值为 0 的“None”值。语言本可以帮助避免开发人员意外使用不适当的值，但很难判断在不增加不必要的复杂性的情况下，这一目标能实现得多好。

> **BILL WAGNER** 我更希望看到以下示例使用扩展方法实现。对我来说，“Color.Red.StringFromColor()”比“StringFromColor(Color.Red)”读起来更好。该技术也开始解决 Jon 关于无法表达行为的评论。

示例

```
using System;
enum Color
{
    Red,
    Green = 10,
    Blue
}
```

```
class Test
{
    static void Main()
    {
        Console.WriteLine(StringFromColor(Color.Red));
        Console.WriteLine(StringFromColor(Color.Green));
        Console.WriteLine(StringFromColor(Color.Blue));
    }

    static string StringFromColor(Color c)
    {
        switch (c)
        {
            case Color.Red:
                return String.Format("Red = {0}", (int)c);
            case Color.Green:
                return String.Format("Green = {0}", (int)c);
            case Color.Blue:
                return String.Format("Blue = {0}", (int)c);
            default:
                return "Invalid color";
        }
    }
}
```

打印枚举成员名称及其关联值。输出为

```
Red = 0
Green = 10
Blue = 11
```

原因如下：

- 枚举成员 Red 自动分配值零（因为它没有初始值设定项且是第一个枚举成员）。
- 枚举成员 Green 显式赋值为 10。
- 枚举成员 Blue 自动分配比文本上前一个成员大 1 的值。

枚举成员的关联值不能直接或间接使用其自身关联枚举成员的值。除此循环引用限制外，枚举成员初始值设定项可以自由引用其他枚举成员初始值设定项，无论其文本位置如何。在枚举成员初始值设定项中，其他枚举成员的值始终被视为具有其基础类型的类型，因此在引用其他枚举成员时不需要强制转换。

示例

```
enum Circular
{
    A = B,
    B
}
```

会导致编译时错误，因为 `A` 和 `B` 的声明是循环的：`A` 显式依赖于 `B`，而 `B` 隐式依赖于 `A`。

枚举成员的命名和作用域与类中的字段完全类似。枚举成员的作用域是其包含枚举类型的主体。在该作用域内，可以通过枚举成员的简单名称引用它们。从所有其他代码中，枚举成员的名称必须与其枚举类型的名称限定。枚举成员没有任何声明的可访问性——如果其包含的枚举类型可访问，则枚举成员可访问。

## 14.4 System.Enum 类型

类型 `System.Enum` 是所有枚举类型的抽象基类（这与枚举类型的基础类型不同），并且从 `System.Enum` 继承的成员在任何枚举类型中都可用。从任何枚举类型到 `System.Enum` 存在装箱转换（§4.3.1），从 `System.Enum` 到任何枚举类型存在拆箱转换（§4.3.2）。

请注意，`System.Enum` 本身并不是一个 _枚举类型_。相反，它是一个 _类类型_，所有 _枚举类型_ 都从中派生。类型 `System.Enum` 继承自类型 `System.ValueType`（§4.1.1），后者又继承自类型 `object`。在运行时，类型 `System.Enum` 的值可以是 `null` 或指向任何枚举类型装箱值的引用。

## 14.5 枚举值和操作

每个枚举类型定义一个不同的类型；在枚举类型与整型之间或两个枚举类型之间进行转换需要显式枚举转换（§6.2.2）。枚举类型可取的值集不受其枚举成员的限制。特别是，枚举的基础类型的任何值都可以强制转换为枚举类型，并且是该枚举类型的一个不同的有效值。

枚举成员具有其包含枚举类型的类型（在其他枚举成员初始值设定项中除外；参见 §14.3）。在枚举类型 `E` 中声明的关联值为 `v` 的枚举成员的值为 `(E)v`。





以下运算符可用于枚举类型的值：==, !=, <, >, <=, >= (§7.10.5)，二元 + (§7.8.4)，二元 - (§7.8.5)，^, &, | (§7.11.2)，~ (§7.7.4)，以及 ++ 和 -- (§7.6.9 和 §7.7.5)。

> JON SKEET 这些运算符中有些仅对装饰有 [Flags] 的枚举才真正有意义，但语言在任何意义上都不强制执行此限制。

每种枚举类型都自动派生自类 System.Enum（而 System.Enum 又派生自 System.ValueType 和 object）。因此，可以在枚举类型的值上使用此类的继承方法和属性。

This page intentionally left blank

# 15. 委托

委托使得其他语言（如 C++、Pascal 和 Modula）通过函数指针解决的场景成为可能。然而，与 C++ 函数指针不同，委托是完全面向对象的。此外，与 C++ 成员函数指针不同，委托封装了对象实例和方法。

> BILL WAGNER 阅读语言规范中的这一小章节时，我感到一种奇妙的惊叹。委托自 1.0 版起就是 C# 的一部分。那时，大多数 C# 社区成员（包括我自己）都将委托视为围绕事件的一点额外仪式。十年后，我无法想象没有委托的 C# 语言。它们是我们大多数人在 LINQ 查询、函数组合、闭包等方面每天都在使用的东西。委托以及将代码视为数据的概念，是现代 .NET 生态系统中如此多部分的组成部分，以至于我无法想象在一种不允许我将函数（和操作）表达为数据的语言中进行编程。

委托声明定义了一个派生自类 System.Delegate 的类。委托实例封装了一个调用列表，即一个或多个方法的列表，每个方法都称为可调用实体。对于实例方法，可调用实体由一个实例和该实例上的方法组成。对于静态方法，可调用实体仅由一个方法组成。使用适当的参数集调用委托实例会导致委托的每个可调用实体都使用给定的参数集进行调用。

委托实例的一个有趣且有用的属性是，它不知道也不关心它所封装的方法所属的类；重要的是这些方法与委托的类型兼容（§15.1）。这使得委托非常适合“匿名”调用。

> ERIC LIPPERT 开发者第一次遇到委托时通常会感到相当困惑。我喜欢将委托类型视为类似于只有一个方法的接口；委托类型的实例是实现此方法的对象。

## 15.1 委托声明

委托声明是一种类型声明（§9.6），用于声明新的委托类型。

```
delegate-declaration:
attributes_opt delegate-modifiers_opt delegate return-type
identifier variant-type-parameter-list_opt
( formal-parameter-list_opt ) type-parameter-constraints-clauses_opt ;
```

```
delegate-modifiers:
delegate-modifier
delegate-modifier delegate-modifier
```

```
delegate-modifier:
new
public
protected
internal
private
```

在委托声明中，相同的修饰符出现多次是编译时错误。

new 修饰符仅允许用于在另一个类型内声明的委托，在这种情况下，它指定该委托隐藏了同名的继承成员，如 §10.3.4 中所述。

public、protected、internal 和 private 修饰符控制委托类型的可访问性。根据委托声明出现的上下文，其中一些修饰符可能不被允许（§3.5.1）。

委托的类型名是 identifier。

可选的 formal-parameter-list 指定委托的参数，而 return-type 指示委托的返回类型。

可选的 `variant-type-parameter-list`（§13.1.3）指定委托本身的类型参数。

委托类型的返回类型必须是 `void` 或输出安全的（§13.1.3.1）。

委托类型的所有形式参数类型都必须是输入安全的。此外，任何 out 或 ref 参数类型都必须是输出安全的。请注意，即使是 out 参数也必须是输入安全的，这是由于底层执行平台的限制。

> ERIC LIPPERT 这里提到的限制是，out 参数在幕后实际上被实现为 ref 参数：你可以读取和写入 out 参数。编译器强制执行的规则是，必须在读取 out 参数之前写入它，但这是 C# 语言的规则，而不是运行时的规则。如果 out 参数真的是“仅写”的，并且此限制由运行时强制执行，那么理论上它们可以变为协变。下次你设计新类型系统时，请牢记这一点。

C# 中的委托类型是名称等价的，而不是结构等价的。具体来说，两个具有相同参数列表和返回类型的不同委托类型被视为不同的委托类型。但是，两个不同但结构等价的委托类型的实例可能相等（§7.9.8）。

例如：

```
delegate int D1(int i, double d);

class A
{
    public static int M1(int a, double b) {...}
}

class B
{
    delegate int D2(int c, double d);
    public static int M1(int f, double g) {...}
    public static void M2(int k, double l) {...}
    public static int M3(int g) {...}
    public static void M4(int g) {...}
}
```

委托类型 D1 和 D2 都与方法 A.M1 和 B.M1 兼容，因为它们具有相同的返回类型和参数列表；然而，这些委托类型是两种不同的类型，因此不可互换。委托类型 D1 和 D2 与方法 B.M2、B.M3 和 B.M4 不兼容，因为它们具有不同的返回类型或参数列表。

> ERIC LIPPERT 在设计新类型系统时，你不知道它将来将如何使用。人们可以想象未来涉及不同类别委托的场景（例如“委托到带有可观察副作用的方法”或“委托到可并发调用的方法”）。那么禁止这些类别之间的赋值就有意义了。但在实践中，事实证明，委托上的结构类型非常有用；`Predicate<int>` 和 `Func<int, bool>` 之间实际上没有需要由运行时强制执行的语义差异。如果我们重来一次，委托类型将比今天更具结构兼容性。

与其他泛型类型声明一样，必须提供类型参数来创建构造的委托类型。构造的委托类型的参数类型和返回类型是通过将委托声明中的每个类型参数替换为构造的委托类型的相应类型参数来创建的。生成的返回类型和参数类型用于确定哪些方法与构造的委托类型兼容。例如：

```
delegate bool Predicate<T>(T value);
class X
{
    static bool F(int i) {...}
    static bool G(string s) {...}
}
```

委托类型 `Predicate<int>` 与方法 `X.F` 兼容，委托类型 `Predicate<string>` 与方法 `X.G` 兼容。

声明委托类型的唯一方式是通过 `delegate-declaration`。委托类型是派生自 `System.Delegate` 的类类型。委托类型是隐式密封的，因此不允许从委托类型派生任何类型。同样，也不允许从 `System.Delegate` 派生非委托类类型。请注意，`System.Delegate` 本身不是委托类型；它是所有委托类型都派生自的类类型。

C# 为委托实例化和调用提供了特殊语法。除了实例化之外，可应用于类或类实例的任何操作也都可以分别应用于委托类或实例。特别是，可以通过通常的成员访问语法访问 `System.Delegate` 类型的成员。





委托实例所封装的方法集合称为调用列表。当委托实例从单个方法创建（§15.2）时，它封装该方法，其调用列表仅包含一个条目。但是，当两个非空委托实例组合时，它们的调用列表会按左操作数然后右操作数的顺序连接，以形成一个新的调用列表，该列表包含两个或多个条目。

> JON SKEET 这种单播/多播二元性在某些方面非常笨拙——在另一些方面则非常有用。例如，谈论单播委托的“目标”是有意义的，而多播委托的调用列表中的每个条目可能有各自的目标。这很少带来实际问题，但可能使得既简单又准确地描述委托变得困难。

委托使用二元 +（§7.8.4）和 += 运算符（§7.17.2）进行组合。可以使用二元 -（§7.8.5）和 -= 运算符（§7.17.2）从委托组合中移除一个委托。委托还可以进行相等性比较（§7.10.8）。

以下示例展示了多个委托的实例化及其对应的调用列表：

```
delegate void D(int x);

class C
{
    public static void M1(int i) {...}
    public static void M2(int i) {...}
}

class Test
{
    static void Main()
    {
        D cd1 = new D(C.M1); // M1
        D cd2 = new D(C.M2); // M2
        D cd3 = cd1 + cd2; // M1 + M2
        D cd4 = cd3 + cd1; // M1 + M2 + M1
        D cd5 = cd4 + cd3; // M1 + M2 + M1 + M1 + M2
    }
}
```

实例化 cd1 和 cd2 时，它们各自封装一个方法。实例化 cd3 时，它的调用列表包含两个方法，按顺序为 M1 和 M2。cd4 的调用列表包含 M1、M2 和 M1，按此顺序。最后，cd5 的调用列表包含 M1、M2、M1、M1 和 M2，按此顺序。有关组合（以及移除）委托的更多示例，请参见 §15.4。

## 15.2 委托兼容性

如果方法或委托 M 与委托类型 D 满足以下所有条件，则称为 *兼容*：

- D 和 M 具有相同数量的参数，且 D 中的每个参数都与 M 中对应参数具有相同的 ref 或 out 修饰符。
- 对于每个值参数（没有 ref 或 out 修饰符的参数），存在从 D 中的参数类型到 M 中对应参数类型的标识转换（§6.1.1）或隐式引用转换（§6.1.6）。
- 对于每个 ref 或 out 参数，D 中的参数类型与 M 中的参数类型相同。
- 存在从 M 的返回类型到 D 的返回类型的标识转换或隐式引用转换。

## 15.3 委托实例化

委托实例通过 *委托创建表达式*（§7.6.10.5）或转换为委托类型来创建。新创建的委托实例随后引用以下之一：

- *委托创建表达式* 中引用的静态方法，或
- *委托创建表达式* 中引用的目标对象（不能为 null）和实例方法，或
- 另一个委托。

例如：

```
delegate void D(int x);

class C
{
    public static void M1(int i) {...}
    public void M2(int i) {...}
}

class Test
{
    static void Main()
    {
        D cd1 = new D(C.M1);        // Static method
        C t = new C();
        D cd2 = new D(t.M2);        // Instance method
        D cd3 = new D(cd2);         // Another delegate
    }
}
```

实例化后，委托实例始终引用同一目标对象和方法。请记住，当两个委托组合，或一个从另一个中移除时，会产生带有其自身调用列表的新委托；被组合或移除的委托的调用列表保持不变。

## 15.4 委托调用

C# 提供了调用委托的特殊语法。当调用一个非空且其调用列表包含一个条目的委托实例时，它会使用传给它的相同参数调用该方法，并返回与所引用方法相同的值。（有关委托调用的详细信息，请参见 §7.6.5.3。）如果在调用此类委托期间发生异常，且该异常未在被调用的方法内捕获，则异常捕获子句的搜索将继续在调用委托的方法中进行，就好像该方法直接调用了该委托所引用的方法一样。

调用具有多个条目调用列表的委托实例时，会按顺序同步调用调用列表中的每个方法。每个被调用的方法都会收到与传给委托实例相同的参数集。如果此类委托调用包含引用参数（§10.6.1.2），则每个方法调用都将引用同一个变量；调用列表中一个方法对该变量的更改将对调用列表中后续方法可见。如果委托调用包含输出参数或返回值，其最终值将来自列表中最后一个委托的调用。

如果在处理此类委托的调用期间发生异常，且该异常未在被调用的方法内捕获，则异常捕获子句的搜索将继续在调用委托的方法中进行，并且调用列表中后续的任何方法都不会被调用。

> > **BILL WAGNER** 正因为如此，在一般情况下，你应努力创建实现委托的方法，这些方法在任何情况下都不应抛出异常。这会引入你可能无法安全恢复的错误。当你知道你的委托仅用于单播场景时，此考虑的重要性较低。

> > **CHRISTIAN NAGEL** 有一种方法可以处理由委托引用的处理程序方法抛出的异常。与其直接调用委托实例，不如使用委托的 `GetInvocationList` 方法分别调用调用列表中的每个委托。此调用可以用 try-catch 块保护。在发生异常的情况下，处理失败的处理程序方法的一种方式是将其从调用列表中移除。

尝试调用值为 null 的委托实例会导致 System.NullReferenceException 类型的异常。

> **JON SKEET** 从某些方面看，这种结果完全合理；从另一些方面看，它与 null 引用作为空调用列表的正常表示的状态不一致。这种混淆或许本可以通过让每个委托类型拥有一个 `static Invoke` 方法——甚至可能是一个扩展方法——来避免，该方法可以执行适当的 null 检查。这个解决方案将比 C# 编译器在每个调用表达式上自动执行 null 检查更优雅。诚然，当委托类型具有非 void 返回类型或使用 out 参数时，事情会变得更复杂。无论最佳解决方案是什么，在每个想要调用委托的地方都要检查 null 无疑是一件令人头疼的事。

> **ERIC LIPPERT** “线程安全”委托的常见模式是类似这样做：
> 
> ```
> var temp = this.mydelegate;
> if (temp != null) temp();
> ```
> 
> 而不是更明显的解决方案：
> 
> ```
> if (this.mydelegate != null) this.mydelegate();
> ```
> 
> 前者更安全，因为如果 `mydelegate` 可以在另一个线程上更改，那么在测试和调用之间它可能会被更改为 null。此外，这种方法只消除了一个竞争条件。假设我们使用前者代码。临时变量缓存了 `mydelegate` 的当前值。在另一个线程上，`mydelegate` 被设置为 null，而 `mydelegate` 先前内容成功执行所需的全局状态被销毁。但即将被调用的正是先前内容！如果你的委托（特别是与事件关联的委托）容易出现此问题，则必须实现其他机制，以确保如果发生此竞争条件，不会发生任何不好的事情。可能最好的做法是编写代码，以确保即使调用了“过时”的委托，也不会发生任何不好的事情。

以下示例展示了如何实例化、组合、移除和调用委托：

```
using System;
delegate void D(int x);
```





```csharp
class C
{
    public static void M1(int i)
    {
        Console.WriteLine("C.M1: " + i);
    }

    public static void M2(int i)
    {
        Console.WriteLine("C.M2: " + i);
    }

    public void M3(int i)
    {
        Console.WriteLine("C.M3: " + i);
    }
}

class Test
{
    static void Main()
    {
        D cd1 = new D(C.M1);
        cd1(-1);        // Call M1

        D cd2 = new D(C.M2);
        cd2(-2);        // Call M2

        D cd3 = cd1 + cd2;
        cd3(10);        // Call M1 then M2

        cd3 += cd1;
        cd3(20);        // Call M1, M2, then M1

        cd3(30);

        C c = new C();
        D cd4 = new D(c.M3);
        cd3 += cd4;
        cd3(30);        // Call M1, M2, M1, then M3

        cd3 -= cd1;     // Remove last M1
        cd3(40);        // Call M1, M2, then M3

        cd3 -= cd4;
        cd3 -= cd4;     // Call M1 then M2
        cd3(50);

        cd3 -= cd2;     // Call M1
        cd3(60);

        cd3 -= cd2;     // Impossible removal is benign
        cd3(60);

        cd3 -= cd1;     // Invocation list is empty so cd3 is null
        // cd3(70);    // System.NullReferenceException thrown
        cd3 -= cd1;     // Impossible removal is benign
    }
}
```

如语句 `cd3 += cd1;` 所示，委托可以在调用列表中出现多次。在这种情况下，它仅按每次出现调用一次。在这样的调用列表中，当移除该委托时，实际被移除的是调用列表中的最后一次出现。

在执行最后一条语句 `cd3 -= cd1;` 之前，委托 `cd3` 引用一个空的调用列表。尝试从空列表中移除委托（或从非空列表中移除不存在的委托）并不是错误。

产生的输出是

```
C.M1: -1
C.M2: -2
C.M1: 10
C.M2: 10
C.M1: 20
C.M2: 20
C.M1: 20
C.M1: 30
C.M2: 30
C.M1: 30
C.M1: 30
C.M2: 30
C.M1: 30
C.M3: 30
C.M1: 40
C.M2: 40
C.M3: 40
C.M1: 50
C.M2: 50
C.M1: 60
C.M1: 60
```

# 16. 异常

C# 中的异常提供了一种结构化、统一且类型安全的方式来处理系统级和应用程序级错误条件。C# 的异常机制与 C++ 非常相似，但有几个重要的区别。

> **ERIC LIPPERT** 关于系统级和应用程序级异常的指导曾是所有应用程序异常都应派生自 ApplicationException。这被证明是一个糟糕的主意，我们不再推荐这种方法。异常来自应用程序还是框架类库几乎总是无关紧要。

- 在 C# 中，所有异常都必须由派生自 System.Exception 的类类型的实例来表示。在 C++ 中，任何类型的任何值都可以用来表示异常。

> **ERIC LIPPERT** 在 CLR 的第一个版本中，可以抛出非异常，并在 C# 中使用空 catch 子句捕获它。这导致 C# 程序中需要捕获非异常异常时出现一些令人困惑的异常处理代码。在较新版本的 CLR 中，抛出的非异常对象会自动包装在异常对象中，可以正常捕获。

- 在 C# 中，finally 块（§8.10）可用于编写在正常执行和异常条件下都会执行的终止代码。在 C++ 中编写此类代码而不重复代码是很困难的。

> **ERIC LIPPERT** 偶尔会听到“finally 块总是执行”的神话。当然，它不会。如果 (1) try 保护区域进入无限循环，(2) 在 finally 块运行之前程序终止（通过“快速失败”条件或管理员杀死进程），或 (3) 有人将电源线从墙上拔出，则 finally 块不会执行。确实，有时你不希望 finally 块运行。如果异常表明程序状态已经混乱到运行 finally 块会使情况更糟，那么有时正确的做法是简单地快速失败并在造成更多危害之前关闭进程。

- 在 C# 中，溢出、除以零和空引用等系统级异常具有明确定义的异常类，并与应用程序级错误条件处于同等地位。

> **BILL WAGNER** 这一点突出了一个重要优势——即 C# 异常与 C++ 异常有很多共同之处。这种共同点使 C# 社区能够利用 C++ 社区（尤其是 Dave Abrahams 和 Herb Sutter）完成的所有工作，来定义一组在面对异常时使代码更健壮的实践。

> **CHRIS SELLS** 拥有一种单一统一的方式来通信和处理错误的价值是 .NET 提供的重大优势之一，但有时会被遗忘。当我看到一个以其他方式通信错误的 .NET 设计时，我会假设它是错误的，直到有人证明否则。我只能想到一次这样的情况——那是我自己设计的，所以我几乎不是一个公正的评判者。

> **PETER SESTOFT** 克里斯规则的一个大例外（抱歉）是数值代码，其中 NaN 用于报告和传播错误，并在 NaN 有效载荷位中编码有关错误的信息（参见 §7.8.1 中的注释）。抛出异常可能比传播 NaN 慢三到四个数量级。当然，如果程序即使只抛出一个异常也必须终止并附带错误报告，那么速度就无关紧要。然而，在某些上下文中，数值“错误”可能仅仅表示输入的缺失，因此在计算过程中可能会发生数百万或数十亿个“错误”；在这种情况下，成本很重要。

## 16.1 异常的原因

异常可以以两种不同的方式抛出。

- throw 语句（§8.9.5）会立即且无条件地抛出异常。控制永远不会到达 throw 语句后面的语句。

- 在处理 C# 语句和表达式过程中出现的某些异常情况，在操作无法正常完成的特定情况下会导致异常。例如，整数除法操作（§7.8.2）在分母为零时会抛出 System.DivideByZeroException。有关以这种方式可能发生的各种异常列表，请参见 §16.4。

> **CHRISTIAN NAGEL** 抛出异常时，不应抛出类型为 Exception 的异常，而应抛出派生自 Exception 类的类型的异常。

## 16.2 System.Exception 类

System.Exception 类是所有异常的基类型。此类具有所有异常共享的几个显著属性：

- Message 是类型为 string 的只读属性，包含异常原因的人类可读描述。

- InnerException 是类型为 Exception 的只读属性。如果其值非 null，则它指向导致当前异常的异常——即，当前异常是在处理 InnerException 的 catch 块中引发的。否则，其值为 null，表示此异常不是由另一个异常引起的。以这种方式链接在一起的异常对象数量可以是任意的。

这些属性的值可以在对 System.Exception 实例构造函数的调用中指定。

> **ERIC LIPPERT** 从这个描述来看，异常似乎是不可变对象，但事实并非如此。每次抛出特定的异常对象实例时，该异常捕获的调用堆栈都会重置。例如，如果你创建一个异常实例，然后从多个线程抛出它，那么在处理它的所有线程上都会观察到异常的调用堆栈发生变化，这可能会令人困惑。每次需要异常时都创建一个新异常。

## 16.3 异常的处理方式

异常由 try 语句（§8.10）处理。

当发生异常时，系统会根据异常的运行时类型，搜索能够处理该异常的最近 catch 子句。首先，在当前方法中搜索词法上封闭的 try 语句，并按顺序考虑 try 语句的关联 catch 子句。如果失败，则在调用当前方法的方法中搜索封闭对当前方法调用点的词法上封闭的 try 语句。此搜索将持续进行，直到找到能够处理当前异常的 catch 子句，该子句命名的异常类与被抛出异常的运行时类型是同一类或基类。不命名异常类的 catch 子句可以处理任何异常。

一旦找到匹配的 catch 子句，系统将准备将控制权转移到 catch 子句的第一条语句。在 catch 子句开始执行之前，系统首先按顺序执行与比捕获异常的 try 语句更嵌套的 try 语句关联的任何 finally 子句。

如果找不到匹配的 catch 子句，则会发生以下两种情况之一：

- 如果查找匹配的 catch 子句到达静态构造函数（§10.12）或静态字段初始化器，则会在触发静态构造函数调用的点抛出 System.TypeInitializationException。System.TypeInitializationException 的内部异常包含最初抛出的异常。

- 如果查找匹配的 catch 子句到达最初启动线程的代码，则线程执行终止。此类终止的影响由实现定义。

> **ERIC LIPPERT** 在 CLR 的早期版本中，实现定义的行为是：如果未处理的异常发生在主线程上，则关闭应用程序。如果它出现在工作线程上，则策略是杀死工作线程但保持主线程运行。这被证明是一个糟糕的策略，因为工作线程上有错误代码的应用程序会逐渐失去所有工作线程，只剩下一个不做任何工作的运行应用程序，使用户感到困惑。新策略更加激进：任何线程上的未处理异常都会关闭应用程序。灾难性失败通常比好像什么都没发生一样继续运行更好；如果你失败得足够吵闹，最终有人会发现问题并修复它。





析构函数执行期间发生的异常值得特别提及。如果在析构函数执行期间发生异常且该异常未被捕获，则该析构函数的执行被终止，并调用基类（如果有）的析构函数。如果没有基类（如 object 类型的情况）或没有基类析构函数，则该异常被丢弃。

> > **CHRISTIAN NAGEL** C# 编译器从析构函数创建终结器。在终结器中，添加了一个 try-finally 块，其中在 finally 块中调用基类的终结器。

### 16.4 常见异常类

以下异常由某些 C# 操作抛出。

| 异常 | 描述 |
| :--- | :--- |
| System.ArithmeticException | 算术运算期间发生的异常的基类，例如 System.DivideByZeroException 和 System.OverflowException。 |
| System.ArrayTypeMismatchException | 当向数组存储失败，因为存储元素的实际类型与数组的实际类型不兼容时抛出。 |
| System.DivideByZeroException | 当尝试将整数值除以零时抛出。 |
| System.IndexOutOfRangeException | 当尝试通过小于零或超出数组边界的索引对数组进行索引时抛出。 |
| System.InvalidCastException | 当从基类型或接口到派生类型的显式转换在运行时失败时抛出。 |
| System.NullReferenceException | 当以导致需要引用对象的方式使用 null 引用时抛出。 |
| System.OutOfMemoryException | 当尝试分配内存（通过 new）失败时抛出。 |
| System.OverflowException | 当在 checked 上下文中算术运算溢出时抛出。 |
| System.StackOverflowException | 当执行堆栈因太多待处理的方法调用而耗尽时抛出；通常指示非常深或无界的递归。 |
| System.TypeInitializationException | 当静态构造函数抛出异常且不存在 catch 子句来捕获它时抛出。 |

> **JON SKEET** 此表并未列出最常遇到的异常，而是列出了作为 C# 操作结果，在执行环境中可能自然发生的异常。您应当非常罕见（如果有的话）自行显式抛出这些异常。相比之下，更常遇到的异常（如 System.ArgumentException 及其子类）未在此处列出——它们由更高级别的代码抛出，无论是系统库还是应用程序代码。

> **ERIC LIPPERT** 我将异常分类为致命异常、愚蠢异常、烦人异常和外源异常。
> 
> 致命异常你既不抛出也不捕获；它们包括内存不足、线程中止等等。你并未导致问题，也无法修复它；异常只是通知你世界即将终结的机制。
> 
> 愚蠢异常是可避免的，因此仅由有缺陷的程序抛出；它们包括空引用、无效参数等等。永远不要捕获它们；捕获愚蠢异常就是掩盖某人的缺陷。相反，修复缺陷。
> 
> 烦人异常是你必须处理的异常，因为 API 设计为通过异常来传达事实。例如，框架的早期版本缺少“此字符串是否为合法 GUID？”方法；要回答这个问题，你可能尝试调用 GUID 构造函数并捕获烦人异常以查看其是否成功或失败。尽量不要编写抛出烦人异常的代码。
> 
> 外源异常是你必须捕获的异常，因为它们指示现实世界中出乎意料的事实：CD 已从驱动器中移除，网络路由器已被拔掉，等等。

# 17. 特性

C# 语言的大部分内容使程序员能够指定关于程序中定义的实体的声明性信息。例如，类中方法的可访问性是通过使用 `method-modifiers public`、`protected`、`internal` 和 `private` 来修饰它来指定的。

C# 使程序员能够发明新的声明性信息类型，称为 *特性*。程序员随后可以将特性附加到各种程序实体上，并在运行时环境中检索特性信息。例如，框架可能会定义一个 `HelpAttribute` 特性，该特性可以放置在某些程序元素（如类和方法）上，以提供从这些程序元素到其文档的映射。

> **JESSE LIBERTY** 特性的一种常见且强大的用法贯穿于 Silverlight 和 WPF，其中特性用于指示与类关联的可用视图状态。
> 
> 同样，测试库使用特性来区分测试方法和支持方法。Web 服务使用特性来指定哪些方法向客户端公开。

特性通过声明特性类（§17.1）来定义，这些类可能具有位置参数和命名参数（§17.1.2）。特性使用特性规范（§17.2）附加到 C# 程序的实体上，并可以在运行时作为特性实例检索（§17.3）。

> **ERIC LIPPERT** 尝试仅使用特性来谈论 *类型本身*，而不是表示该类型的 *语义* 的细节。例如，假设你有一个带有 `Author` 属性的 `Book` 类。这是类的语义的一部分：该类表示书籍，而书籍有作者。如果你在类 `Book` 上放置一个 `AuthorAttribute`，那并不表示书的作者，而是表示 *类* 的作者。类 `Television` 可能具有一个 `Obsolete` 属性，用于指示特定型号是否已停产。如果你在类上放置一个 `ObsoleteAttribute`，这意味着 *类本身* 已过时，而不是表示它代表一个过时的产品。

## 17.1 特性类

直接或间接派生自抽象类 System.Attribute 的类是特性类。特性类的声明定义了一种可以放置在声明上的新类型特性。按照惯例，特性类的名称带有 Attribute 后缀。特性的使用可以包含或省略此后缀。

### 17.1.1 特性用法

特性 AttributeUsage（§17.4.1）用于描述特性类可以如何使用。

AttributeUsage 具有一个位置参数（§17.1.2），使特性类能够指定其可以用于的声明类型。示例

```
using System;

[AttributeUsage(AttributeTargets.Class | AttributeTargets.Interface)]
public class SimpleAttribute: Attribute
{
    ...
}
```

定义了一个名为 SimpleAttribute 的特性类，该类只能放置在类声明和接口声明上。示例

```
[Simple] class Class1 (...)
[Simple] interface Interface1 (...)
```

展示了 Simple 特性的几种用法。虽然此特性定义时名为 SimpleAttribute，但在使用此特性时，可以省略 Attribute 后缀，从而得到短名称 Simple。因此，上面的示例在语义上等同于以下内容：

```
[SimpleAttribute] class Class1 (...)
[SimpleAttribute] interface Interface1 (...)
```

AttributeUsage 具有一个名为 AllowMultiple 的命名参数（§17.1.2），该参数指示特性是否可以针对给定实体指定多次。如果特性类的 AllowMultiple 为 true，则该特性类是多用途特性类，可以在实体上指定多次。如果特性类的 AllowMultiple 为 false 或未指定，则该特性类是单用途特性类，在实体上最多只能指定一次。

```
using System;

[AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
public class AuthorAttribute: Attribute
{
    private string name;
    public AuthorAttribute(string name) {
        this.name = name;
    }
    public string Name {
        get { return name; }
    }
}
```

定义了一个名为 AuthorAttribute 的多用途特性类。示例

```
[Author("Brian Kernighan"), Author("Dennis Ritchie")]
class Class1
{
    ...
}
```

展示了带有两个 Author 特性用法的类声明。

> > **CHRIS SELLS** 对于那些阅读此示例却不知道 Brian Kernighan 或 Dennis Ritchie 是谁的人：真丢脸！他们是真正的软件传奇。

> > **JON SKEET** 虽然我同意 Chris 的观点，但我当然希望上述两位可敬的先生永远不会编写一个名为 Class1 的类。

AttributeUsage 具有另一个名为 Inherited 的命名参数，该参数指示当特性指定在基类上时，是否也被从该基类派生的类继承。如果特性类的 Inherited 为 true，则该特性被继承。如果特性类的 Inherited 为 false，则该特性不被继承。如果未指定，其默认值为 true。

未附加 AttributeUsage 特性的特性类 X，如下所示：

```
using System;

class X: Attribute {...}
```


is equivalent to the following:

```
using System;

[AttributeUsage(
   AttributeTargets.All,
   AllowMultiple = false,
   Inherited = true)
]
class X : Attribute {...}
```

## 17.1.2 位置参数和命名参数

> ■ BILL WAGNER 在大多数情况下，使用命名参数会产生更清晰、更易于理解的程序。位置参数应仅用于具有一个属性的特性，且该属性由特性名称明确，例如 AuthorAttribute。

特性类可以具有位置参数和命名参数。特性类的每个公共实例构造函数定义了该特性类的有效位置参数序列。特性类的每个非静态公共读写字段和属性定义了该特性类的命名参数。

### 示例

```
using System;

[AttributeUsage(AttributeTargets.Class)]
public class HelpAttribute : Attribute
{
   public HelpAttribute(string url)    // Positional parameter
   {
      ...
   }

   public string Topic {      // Named parameter
      get {...}
      set {...}
   }

   public string Url {
      get {...}
   }
}
```

这定义了一个名为 HelpAttribute 的特性类，它具有一个位置参数 url 和一个命名参数 Topic。尽管它是非静态且公共的，但属性 Url 不定义命名参数，因为它不是读写的。

此特性类可按如下使用：

```
[Help("http://www.mycompany.com/.../Class1.htm")]
class Class1
{
    ...
}
```

```
[Help("http://www.mycompany.com/.../Misc.htm", Topic = "Class2")]
class Class2
{
    ...
}
```

## 17.1.3 特性参数类型

特性类的位置参数和命名参数的类型仅限于 _特性参数类型_：

- 以下类型之一：bool、byte、char、double、float、int、long、sbyte、short、string、uint、ulong、ushort。
- 类型 object。
- 类型 System.Type。
- 枚举类型，前提是它具有公共可访问性，并且其嵌套的类型（如果有）也具有公共可访问性（§17.2）。
- 上述类型的单维数组。

> JON SKEET 请注意，decimal 不能用作参数类型，尽管你可以声明 decimal 常量。这是 CLI 规则泄漏到 C# 中的一个示例。

> MAREK SAFAR 尽管支持数组，但引用类型的特性不允许数组协变。同样，在期望类型 object 的地方不能使用 C# 4.0 的 dynamic 类型。

构造函数参数或公共字段如果不具备这些类型之一，则不能在特性规范中用作位置参数或命名参数。

## 17.2 特性规范

特性规范是将先前定义的特性应用于声明的过程。特性是为声明指定的附加声明性信息。特性可以在全局范围（用于对包含的程序集或模块指定特性）以及针对类型声明（§9.6）、类成员声明（§10.1.5）、接口成员声明（§13.2）、结构成员声明（§11.2）、枚举成员声明（§14.3）、访问器声明（§10.7.2）、事件访问器声明（§10.8.1）和形式参数列表（§10.6.1）进行指定。

特性在特性节中指定。一个特性节由一对方括号组成，方括号内包含一个或多个用逗号分隔的特性列表。在该列表中指定特性的顺序，以及附加到同一程序实体的各节的排列顺序，均无关紧要。例如，特性规范 [A][B]、[B][A]、[A, B] 和 [B, A] 均等价。

```
global-attributes:
    global-attribute-sections

global-attribute-sections:
    global-attribute-section
    global-attribute-sections global-attribute-section

global-attribute-section:
    [ global-attribute-target-specifier attribute-list ]
    [ global-attribute-target-specifier attribute-list , ]

global-attribute-target-specifier:
    global-attribute-target :

global-attribute-target:
    assembly
    module
```

```
attributes:
    attribute-sections

attribute-sections:
    attribute-section
    attribute-sections attribute-section

attribute-section:
    [ attribute-target-specifier_opt attribute-list ]
    [ attribute-target-specifier_opt attribute-list , ]
```

```
attribute-target-specifier:
    attribute-target :
```

```
attribute-target:
    field
    event
    method
    param
    property
    return
    type
```

```
attribute-list:
    attribute
    attribute-list , attribute
```

```
attribute:
    attribute-name attribute-arguments_opt
```

```
attribute-name:
    type-name
```

```
attribute-arguments:
    ( positional-argument-list_opt )
    ( positional-argument-list , named-argument-list )
    ( named-argument-list )
```

```
positional-argument-list:
    positional-argument
    positional-argument-list , positional-argument
```

```
positional-argument:
    argument-name_opt attribute-argument-expression
```

```
named-argument-list:
    named-argument
    named-argument-list , named-argument
```

```
named-argument:
    identifier = attribute-argument-expression
```

```
attribute-argument-expression:
    expression
```

特性由一个 attribute-name 和一个可选的位置及命名参数列表组成。位置参数（如果有）位于命名参数之前。位置参数由一个 attribute-argument-expression 组成；命名参数由一个名称、后跟等号、后跟一个 attribute-argument-expression 组成，它们共同受简单赋值相同规则的约束。命名参数的顺序无关紧要。

attribute-name 标识一个特性类。如果 attribute-name 的形式是 type-name，则该名称必须引用一个特性类。否则，将发生编译时错误。示例

```
class Class1 {}
[Class1] class Class2 {} // Error
```

这会导致编译时错误，因为它试图将 Class1 用作特性类，而 Class1 并非特性类。

某些上下文允许将特性指定给多个目标。程序可以通过包含 attribute-target-specifier 来显式指定目标。当特性放置在全局级别时，需要 global-attribute-target-specifier。在所有其他位置，会应用合理的默认值，但 attribute-target-specifier 可用于在某些歧义情况下确认或覆盖默认值（或仅在非歧义情况下确认默认值）。因此，通常可以省略 attribute-target-specifier，全局级别除外。潜在的歧义上下文解析如下：

- 在全局范围指定的特性可以应用于目标程序集或目标模块。此上下文不存在默认值，因此在此上下文中始终需要 attribute-target-specifier。assembly attribute-target-specifier 的存在表示特性应用于目标程序集；module attribute-target-specifier 的存在表示特性应用于目标模块。

- 在委托声明上指定的特性可以应用于正在声明的委托或其返回值。在没有 attribute-target-specifier 的情况下，特性应用于委托。type attribute-target-specifier 的存在表示特性应用于委托；return attribute-target-specifier 的存在表示特性应用于返回值。

- 在方法声明上指定的特性可以应用于正在声明的方法或其返回值。在没有 attribute-target-specifier 的情况下，特性应用于方法。method attribute-target-specifier 的存在表示特性应用于方法；return attribute-target-specifier 的存在表示特性应用于返回值。




- 在运算符声明上指定的特性可以应用于正在声明的运算符或其返回值。在没有 attribute-target-specifier 的情况下，特性应用于运算符。存在 method attribute-target-specifier 表示特性应用于运算符；存在 return attribute-target-specifier 表示特性应用于返回值。

- 在省略事件访问器的事件声明上指定的特性可以应用于正在声明的事件、关联字段（如果事件不是抽象的），或关联的 add 和 remove 方法。在没有 attribute-target-specifier 的情况下，特性应用于事件。存在 event attribute-target-specifier 表示特性应用于事件；存在 field attribute-target-specifier 表示特性应用于字段；存在 method attribute-target-specifier 表示特性应用于方法。

- 在属性或索引器声明的 get 访问器声明上指定的特性可以应用于关联方法或其返回值。在没有 attribute-target-specifier 的情况下，特性应用于方法。存在 method attribute-target-specifier 表示特性应用于方法；存在 return attribute-target-specifier 表示特性应用于返回值。

- 在属性或索引器声明的 set 访问器上指定的特性可以应用于关联方法或其唯一隐式参数。在没有 attribute-target-specifier 的情况下，特性应用于方法。存在 method attribute-target-specifier 表示特性应用于方法；存在 param attribute-target-specifier 表示特性应用于参数；存在 return attribute-target-specifier 表示特性应用于返回值。

- 在事件声明的 add 或 remove 访问器声明上指定的特性可以应用于关联方法或其唯一参数。在没有 attribute-target-specifier 的情况下，特性应用于方法。存在 method attribute-target-specifier 表示特性应用于方法；存在 param attribute-target-specifier 表示特性应用于参数；存在 return attribute-target-specifier 表示特性应用于返回值。

在其他上下文中，包含 attribute-target-specifier 是允许的但非必需的。例如，类声明可以包含或省略指定符 type：

```
[type: Author("Brian Kernighan")]
class Class1 {}
[Author("Dennis Ritchie")]
class Class2 {}
```

指定无效的 attribute-target-specifier 是错误的。例如，指定符 param 不能用于类声明：

```
[param: Author("Brian Kernighan")]     // Error
class Class1 {}
```

按照惯例，特性类的名称带有 Attribute 后缀。形式为 type-name 的 attribute-name 可以包含或省略此后缀。如果同时找到带有和不带有此后缀的特性类，则存在歧义，并导致编译时错误。如果 attribute-name 的拼写使其最右侧标识符是逐字标识符（§2.4.2），则仅匹配不带后缀的特性，从而可以解决此类歧义。示例

```
using System;

[AttributeUsage(AttributeTargets.All)]
public class X: Attribute
{
}

[AttributeUsage(AttributeTargets.All)]
public class XAttribute: Attribute
{
}

[X]
class Class1 {}     // Error: ambiguity

[XAttribute]
class Class2 {}     // Refers to XAttribute

[@X]
class Class3 {}     // Refers to X

[@XAttribute]
class Class4 {}     // Refers to XAttribute
```

展示了名为 X 和 XAttribute 的两个特性类。特性 [X] 是歧义的，因为它可能指 X 或 XAttribute。使用逐字标识符可以在罕见情况下指定确切意图。特性 [@XAttribute] 不是歧义的（尽管如果存在名为 XAttributeAttribute 的特性类，则会是歧义）。如果删除类 X 的声明，则两个特性都引用名为 XAttribute 的特性类，如下所示：

```
using System;

[AttributeUsage(AttributeTargets.All)]
public class XAttribute: Attribute
{
}

[X]
class Class1 {}     // Refers to XAttribute

[XAttribute]
class Class2 {}     // Refers to XAttribute

[@X]
class Class3 {}     // Error: no attribute named "X"
```

在同一实体上多次使用一次性特性类是编译时错误。示例

```
using System;

[AttributeUsage(AttributeTargets.Class)]
public class HelpStringAttribute : Attribute
{
    string value;
    public HelpStringAttribute(string value) {
        this.value = value;
    }
    public string Value {
        get {...}
    }
}

[HelpString("Description of Class1")]
[HelpString("Another description of Class1")]
public class Class1 {}
```

会导致编译时错误，因为它尝试在 Class1 的声明上多次使用 HelpString，而 HelpString 是一次性特性类。

如果以下所有语句均为真，则表达式 E 是 attribute-argument-expression：

- E 的类型是特性参数类型（§17.1.3）。
- 在编译时，E 的值可以解析为以下之一：
  - 常量值。
  - System.Type 对象。
  - attribute-argument-expression 的一维数组。

例如：

```
using System;

[AttributeUsage(AttributeTargets.Class)]
public class TestAttribute : Attribute
{
    public int P1 {
        get {...}
        set {...}
    }

    public Type P2 {
        get {...}
        set {...}
    }

    public object P3 {
        get {...}
        set {...}
    }
}

[Test(P1 = 1234, P3 = new int[] {1, 3, 5}, P2 = typeof(float))]
class MyClass {}
```

作为特性参数表达式使用的 typeof-expression（§7.6.11）可以引用非泛型类型、封闭构造类型或未绑定泛型类型，但不能引用开放类型。这是为了确保表达式可以在编译时解析。

```
class A: Attribute
{
    public A(Type t) {...}
}
class G<T>
{
    [A(typeof(T))] T t;    // Error: open type in attribute
}
class X
{
    [A(typeof(List<int>))] int x;    // Okay: closed constructed type
    [A(typeof(List<>))] int y;    // Okay: unbound generic type
}
```

## 17.3 特性实例

特性实例是表示运行时特性的实例。特性由特性类、位置参数和命名参数定义。特性实例是使用位置参数和命名参数初始化的特性类的实例。

检索特性实例涉及编译时和运行时处理，如下节所述。

### 17.3.1 特性的编译

带有特性类 T、位置参数列表 P 和命名参数列表 N 的特性的编译包含以下步骤：

- 按照编译形式为 new T(P) 的对象创建表达式的编译时处理步骤。这些步骤要么导致编译时错误，要么确定 T 上可在运行时调用的实例构造函数 C。
- 如果 C 没有公共可访问性，则会发生编译时错误。
- 对于 N 中的每个命名参数 Arg：
  - 设 Name 为命名参数 Arg 的标识符。
  - Name 必须标识 T 上的非静态读写公共字段或属性。如果 T 没有这样的字段或属性，则会发生编译时错误。
- 为特性的运行时实例化保留以下信息：特性类 T、T 上的实例构造函数 C、位置参数列表 P 和命名参数列表 N。

> **MAREK SAFAR** 在这种情况下，公共可访问性限制有点令人困惑。例如，类特性在词法上在类外部声明，但仍可以使用同一类中声明的私有常量。

### 17.3.2 运行时检索特性实例

对特性的编译会产生特性类 T、T 上的实例构造函数 C、位置参数列表 P 和命名参数列表 N。给定此信息，可以使用以下步骤在运行时检索特性实例：

- 按照执行形式为 new T(P) 的对象创建表达式的运行时处理步骤，使用在编译时确定的实例构造函数 C。这些步骤要么导致异常，要么产生 T 的实例 O。
- 按顺序对 N 中的每个命名参数 Arg：
  - 设 Name 为命名参数 Arg 的标识符。如果 Name 未标识 o 上的非静态公共读写字段或属性，则抛出异常。
  - 设 Value 为计算 Arg 的 attribute-argument-expression 的结果。
  - 如果 Name 标识 o 上的字段，则将此字段设置为 Value。
  - 否则，Name 标识 o 上的属性。将此属性设置为 Value。
- 结果是 o，即使用位置参数列表 P 和命名参数列表 N 初始化的特性类 T 的实例。

## 17.4 保留特性

少量特性以某种方式影响语言。这些特性包括：

- System.AttributeUsageAttribute（§17.4.1），用于描述特性类可以使用的方式。





- System.Diagnostics.ConditionalAttribute（§17.4.2），用于定义条件方法。
- System.ObsoleteAttribute（§17.4.3），用于将成员标记为过时。

## 17.4.1 AttributeUsage 特性

特性 AttributeUsage 用于描述特性类可以使用的方式。

装饰有 AttributeUsage 特性的类必须直接或间接继承自 System.Attribute，否则会发生编译时错误。

```csharp
namespace System
{
    [AttributeUsage(AttributeTargets.Class)]
    public class AttributeUsageAttribute : Attribute
    {
        public AttributeUsageAttribute(AttributeTargets validOn) {
            ...
        }

        public virtual bool AllowMultiple { get {...} set {...} }
        public virtual bool Inherited { get {...} set {...} }
        public virtual AttributeTargets ValidOn { get {...} }
    }

    public enum AttributeTargets
    {
        Assembly = 0x0001,
        Module = 0x0002,
        Class = 0x0004,
        Struct = 0x0008,
        Enum = 0x0010,
        Constructor = 0x0020,
        Method = 0x0040,
        Property = 0x0080,
        Field = 0x0100,
        Event = 0x0200,
        Interface = 0x0400,
        Parameter = 0x0800,
        Delegate = 0x1000,
        ReturnValue = 0x2000,

        All = Assembly | Module | Class | Struct | Enum |
            Constructor | Method | Property | Field | Event |
            Interface | Parameter | Delegate | ReturnValue
    }
}
```

## 17.4.2 Conditional 特性

Conditional 特性支持定义条件方法和条件特性类。

```csharp
namespace System.Diagnostics
{
    [AttributeUsage(AttributeTargets.Method | AttributeTargets.Class,
    AllowMultiple = true)]
    public class ConditionalAttribute : Attribute
    {
        public ConditionalAttribute(string conditionString) {...}
        public string ConditionString { get {...} }
    }
}
```

### 17.4.2.1 条件方法

装饰有 Conditional 特性的方法称为条件方法。Conditional 特性通过测试条件编译符号来指示条件。对条件方法的调用是否包含，取决于该符号在调用点是否已定义。如果已定义该符号，则包含该调用；否则，省略该调用（包括对接收者和调用参数的求值）。

条件方法受以下限制：

- 条件方法必须是类声明或结构体声明中的方法。如果在接口声明中的方法上指定了 Conditional 特性，则会发生编译时错误。
- 条件方法的返回类型必须为 void。
- 条件方法不能标记为 override 修饰符。但是，条件方法可以标记为 virtual 修饰符。对此类方法的重写是隐式条件的，并且不能显式标记 Conditional 特性。
- 条件方法不能是接口方法的实现。否则，会发生编译时错误。

此外，如果在委托创建表达式中使用条件方法，则会发生编译时错误。示例

```csharp
#define DEBUG
using System;
using System.Diagnostics;
class Class1
{
    [Conditional("DEBUG")]
    public static void M() {
        Console.WriteLine("Executed Class1.M");
    }
}

class Class2
{
    public static void Test() {
        Class1.M();
    }
}
```

将 Class1.M 声明为条件方法。Class2 的 Test 方法调用此方法。由于已定义条件编译符号 DEBUG，如果调用 Class2.Test，则它会调用 Class1.M。如果未定义符号 DEBUG，则 Class2.Test 不会调用 Class1.M。

需要注意的是，对条件方法的调用是否包含由调用点的条件编译符号控制。在示例中

文件 class1.cs：

```csharp
using System.Diagnostics;

class Class1
{
    [Conditional("DEBUG")]
    public static void F() {
        Console.WriteLine("Executed Class1.F");
    }
}
```

文件 class2.cs：

```csharp
#define DEBUG

class Class2
{
    public static void G() {
        Class1.F();        // F is called
    }
}
```

文件 class3.cs：

```csharp
#undef DEBUG

class Class3
{
    public static void H() {
        Class1.F();        // F is not called
    }
}
```

类 Class2 和 Class3 各包含对条件方法 Class1.F 的调用，该方法基于是否定义 DEBUG 而为条件方法。由于该符号在 Class2 的上下文中已定义，但在 Class3 中未定义，因此 Class2 中对 F 的调用被包含，而 Class3 中对 F 的调用被省略。

在继承链中使用条件方法可能会令人困惑。通过 base 进行的形式为 base.M 的对条件方法的调用，受正常条件方法调用规则的约束。在示例中

文件 class1.cs：

```csharp
using System;
using System.Diagnostics;
class Class1
{
    [Conditional("DEBUG")]
    public virtual void M()
    {
        Console.WriteLine("Class1.M executed");
    }
}
```

文件 class2.cs：

```csharp
using System;
class Class2: Class1
{
    public override void M() {
        Console.WriteLine("Class2.M executed");
        base.M(); // base.M is not called!
    }
}
```

文件 class3.cs：

```csharp
#define DEBUG
using System;
class Class3
{
    public static void Test() {
        Class2 c = new Class2();
        c.M(); // M is called
    }
}
```

Class2 包含对其基类中定义的 M 的调用。由于基方法基于符号 DEBUG 的存在而为条件方法，而该符号未定义，因此省略此调用。因此，该方法仅向控制台写入“Class2.M executed”。谨慎使用预处理器声明可以消除此类问题。

### 17.4.2.2 条件特性类

装饰有一个或多个 Conditional 特性的特性类（§17.1）称为条件特性类。因此，条件特性类与其 Conditional 特性中声明的条件编译符号相关联。示例

```csharp
using System;
using System.Diagnostics;
[Conditional("ALPHA")]
[Conditional("BETA")]
public class TestAttribute : Attribute {}
```

将 TestAttribute 声明为与条件编译符号 ALPHA 和 BETA 相关联的条件特性类。

如果在指定点定义了一个或多个关联的条件编译符号，则条件特性的特性规范（§17.2）被包含；否则，特性规范被省略。

需要注意的是，条件特性类的特性规范是否包含由规范点的条件编译符号控制。在示例中

文件 test.cs：

```csharp
using System;
using System.Diagnostics;
[Conditional("DEBUG")]
public class TestAttribute : Attribute {}
```

文件 class1.cs：

```csharp
#define DEBUG

        [Test]       // TestAttribute is specified
class Class1 {}
```

文件 class2.cs：

```csharp
#undef DEBUG

        [Test]       // TestAttribute is not specified
class Class2 {}
```

类 Class1 和 Class2 各装饰有特性 Test，该特性基于是否定义 DEBUG 而为条件特性。由于该符号在 Class1 的上下文中已定义，但在 Class2 中未定义，因此 Class1 上的 Test 特性规范被包含，而 Class2 上的 Test 特性规范被省略。

ERIC LIPPERT Conditional 特性显然与条件编译符号有很强的关联——但请记住，两者非常不同。一个常见的错误是编写类似这样的内容：

```csharp
#if DEBUG
    int counter;
#endif
    [Conditional("DEBUG")] void DoIt(int x) { ... }
    ...
    DoIt(this.counter);
```

如果未定义 DEBUG 符号，则字段 counter 的定义将从程序中完全删除。编译器如何知道要删除对 DoIt 的调用？因为 DoIt(int) 是条件的，且未定义 DEBUG。但是，编译器如何知道正在调用的是 DoIt(int)，而不是其他重载？因为此 counter 被声明为 int——哦，等等，该字段定义已被删除。不存在这样的字段，因此非调试生成中编译将失败。

## 17.4.3 Obsolete 特性

Obsolete 特性用于标记不应再使用的类型和类型成员。

```csharp
namespace System
{
    [AttributeUsage(
        AttributeTargets.Class |
        AttributeTargets.Struct |
        AttributeTargets.Enum |
        AttributeTargets.Interface |
        AttributeTargets.Delegate |
        AttributeTargets.Method |
        AttributeTargets.Constructor |
        AttributeTargets.Property |
        AttributeTargets.Field |
        AttributeTargets.Event,
        Inherited = false)]
    public class ObsoleteAttribute : Attribute
    {
        public ObsoleteAttribute() { ... }
        public ObsoleteAttribute(string message) { ... }
        public ObsoleteAttribute(string message, bool error) { ... }
        public string Message { get { ... } }
        public bool IsError { get { ... } }
    }
}
```





如果程序使用了用 Obsolete 特性修饰的类型或成员，编译器会发出警告或错误。具体来说，如果未提供 error 参数，或提供了 error 参数且其值为 false，编译器会发出警告；如果指定了 error 参数且其值为 true，编译器会发出错误。

在示例中

```csharp
[Obsolete("This class is obsolete; use class B instead")]
class A
{
    public void F() { }
}

class B
{
    public void F() { }
}

class Test
{
    static void Main()
    {
        A a = new A();   // Warning
        a.F();
    }
}
```

类 A 被 Obsolete 特性修饰。在 Main 中每次使用 A 都会导致包含指定消息“This class is obsolete; use class B instead.”的警告。

> **JON SKEET** 此示例中有一个重要的教训：当你使某事物过时时，始终要提供实现类似效果的新的、首选方法的指导。理想情况下，应提供一些指示（可能在文档而非特性消息中）说明为何声明“旧”代码过时。当长期运行良好的代码突然开始在没有充分解释的情况下发出警告时，这非常令人恼火。

> **MAREK SAFAR** 编译器不会自动使虚方法的重写过时。因此，当虚方法标记为 Obsolete 时，每个重写它的方法也必须手动用 Obsolete 特性修饰。

## 17.5 用于互操作的特性

注意：本节仅适用于 C# 的 Microsoft .NET 实现。

### 17.5.1 与 COM 和 Win32 组件的互操作

.NET 运行时提供了大量特性，使 C# 程序能够与使用 COM 和 Win32 DLL 编写的组件进行互操作。例如，DllImport 特性可用于 static extern 方法，以指示方法的实现位于 Win32 DLL 中。这些特性位于 System.Runtime.InteropServices 命名空间中，有关这些特性的详细文档位于 .NET 运行时文档中。

### 17.5.2 与其他 .NET 语言的互操作

### 17.5.2.1 IndexerName 特性

索引器在 .NET 中使用索引属性实现，并在 .NET 元数据中具有一个名称。如果索引器没有 IndexerName 特性，则默认使用名称 Item。IndexerName 特性使开发人员可以覆盖此默认值并指定不同的名称。

```
namespace System.Runtime.CompilerServices.CSharp
{
    [AttributeUsage(AttributeTargets.Property)]
    public class IndexerNameAttribute : Attribute
    {
        public IndexerNameAttribute(string IndexerName) (...)
        public string Value { get (...) }
    }
}
```

本页故意留空

# 18. 不安全代码

如前几章所定义的核心 C# 语言，与 C 和 C++ 的显著区别在于它将指针作为数据类型省略了。相反，C# 提供引用以及创建由垃圾回收器管理的对象的能力。这种设计加上其他特性，使 C# 成为比 C 或 C++ 更安全的语言。在核心语言中，根本不可能出现未初始化的变量、“悬空”指针或越界索引数组的表达式。因此，经常困扰 C 和 C++ 程序的整个类别的错误都被消除了。

虽然 C 或 C++ 中几乎每个指针类型结构在 C# 中都有引用类型对应物，但仍有一些情况需要访问指针类型。例如，与底层操作系统交互、访问内存映射设备或实现时间关键算法，如果没有指针访问，可能不可能或不切实际。为满足此需求，C# 提供了编写不安全代码的能力。

> **CHRIS SELLS** 自从我开始编程 .NET（早在 1.0 RTM 之前）以来，我从未发现过需要编写不安全代码。一次也没有。

在不安全代码中，可以声明和操作指针，执行指针与整数类型之间的转换，获取变量的地址，等等。从某种意义上说，编写不安全代码很像在 C# 程序中编写 C 代码。

从开发人员和用户的角度来看，不安全代码实际上是一个“安全”的特性。不安全代码必须明确用 unsafe 修饰符标记，因此开发人员不可能意外使用不安全特性，执行引擎会努力确保不安全代码不能在不受信任的环境中执行。

## 18.1 不安全上下文

C# 的不安全特性仅在 _不安全上下文_ 中可用。不安全上下文通过在类型或成员的声明中包含 `unsafe` 修饰符，或使用 _不安全语句_ 来引入：

- 类、结构、接口或委托的声明可以包含 `unsafe` 修饰符，在这种情况下，该类型声明的整个文本范围（包括类、结构或接口的主体）被视为不安全上下文。

- 字段、方法、属性、事件、索引器、运算符、实例构造函数、析构函数或静态构造函数的声明可以包含 `unsafe` 修饰符，在这种情况下，该成员声明的整个文本范围被视为不安全上下文。

- _不安全语句_ 允许在 _块_ 中使用不安全上下文。关联 _块_ 的整个文本范围被视为不安全上下文。

相关语法扩展如下。为简洁起见，省略号 (...) 用于表示前几章中出现的产生式。

```
class-modifier:
...
unsafe
```

```
struct-modifier:
...
unsafe
```

```
interface-modifier:
...
unsafe
```

```
delegate-modifier:
...
unsafe
```

```
field-modifier:
...
unsafe
```

```
method-modifier:
...
unsafe
```

```
property-modifier:
...
unsafe
```

```
event-modifier:
...
unsafe
```

```
indexer-modifier:
...
unsafe
```

```
operator-modifier:
...
unsafe
```

```
constructor-modifier:
...
unsafe
```

```
destructor-declaration:
attributes~opt~ extern~opt~ unsafe~opt~ ~ identifier ( ) destructor-body
attributes~opt~ unsafe~opt~ extern~opt~ ~ identifier ( ) destructor-body
```

```
static-constructor-modifiers:
extern~opt~ unsafe~opt~ static
unsafe~opt~ extern~opt~ static
extern~opt~ static unsafe~opt~
unsafe~opt~ static extern~opt~
static extern~opt~ unsafe~opt~
static unsafe~opt~ extern~opt~
```

```
embedded-statement:
...
unsafe-statement:
```

```
unsafe-statement:
unsafe block
```

在示例中

```
public unsafe struct Node
{
    public int Value;
    public Node* Left;
    public Node* Right;
}
```

结构声明中指定的 unsafe 修饰符会导致结构声明的整个文本范围成为不安全上下文。因此，可以将 Left 和 Right 字段声明为指针类型。上面的示例也可以写成如下形式：

```
public struct Node
{
    public int Value;
    public unsafe Node* Left;
    public unsafe Node* Right;
}
```

在这里，字段声明中的 unsafe 修饰符会导致这些声明被视为不安全上下文。

除了建立不安全上下文，从而允许使用指针类型之外，unsafe 修饰符对类型或成员没有其他影响。在示例中

```
public class A
{
    public unsafe virtual void F() {
        char* p;
        ...
    }
}

public class B : A
{
    public override void F() {
        base.F();
        ...
    }
}
```

A 中 F 方法上的 unsafe 修饰符只是导致 F 的文本范围成为可以使用语言不安全特性的不安全上下文。在 B 中对 F 的重写中，无需重新指定 unsafe 修饰符——当然，除非 B 中的 F 方法本身需要访问不安全特性。

当指针类型是方法签名的一部分时，情况略有不同：

```
public unsafe class A
{
    public virtual void F(char* p) {...}
}

public class B : A
{
    public unsafe override void F(char* p) {...}
}
```

这里，因为 F 的签名包含指针类型，所以只能在不安全上下文中编写。但是，不安全上下文可以通过将整个类



unsafe，如 A 所示，或通过在方法声明中包含 unsafe 修饰符，如 B 所示。

## 18.2 指针类型

在 unsafe 上下文中，类型（§4）可以是指针类型，也可以是值类型或引用类型。但是，指针类型也可以在 unsafe 上下文之外的 typeof 表达式（§7.6.10.6）中使用，因为此类用法不是 unsafe 的。

```
type:
    ...
    pointer-type
```

指针类型写作非托管类型或关键字 void，后跟一个 * 标记：

```
pointer-type:
    unmanaged-type *
    void *
```

```
unmanaged-type:
    type
```

指针类型中 * 之前指定的类型称为指针类型的*指示类型*。它表示指针类型的值所指向的变量的类型。

与引用（引用类型的值）不同，指针不会被垃圾回收器跟踪——垃圾回收器不知道指针及其指向的数据。出于此原因，指针不允许指向引用或包含引用的结构，并且指针的指示类型必须是非托管类型。

非托管类型是任何不是引用类型或构造类型，并且在任何嵌套级别都不包含引用类型或构造类型字段的类型。换句话说，非托管类型是以下之一：

- sbyte、byte、short、ushort、int、uint、long、ulong、char、float、double、decimal 或 bool。
- 任何枚举类型。
- 任何指针类型。
- 任何不是构造类型且仅包含非托管类型字段的用户定义结构类型。

指针和引用混合使用的直观规则是：引用的指示对象（对象）可以包含指针，但指针的指示对象不允许包含引用。

下表给出了指针类型的一些示例：

| 示例 | 说明 |
|---|---|
| byte* | 指向 byte 的指针 |
| char* | 指向 char 的指针 |
| int** | 指向指向 int 的指针的指针 |
| int*[] | 指向 int 的指针的单维数组 |
| void* | 指向未知类型的指针 |

对于给定的实现，所有指针类型必须具有相同的大小和表示形式。

与 C 和 C++ 不同，在 C# 中，当在同一声明中声明多个指针时，* 仅与基础类型一起书写，而不是作为每个指针名称的前缀标点符号。例如：

```
int* pi, pj; // NOT as int *pi, *pj;
```

类型为 T* 的指针的值表示类型 T 的变量的地址。指针间接运算符 *（§18.5.1）可用于访问此变量。例如，给定类型为 int* 的变量 P，表达式 *P 表示 P 中包含的地址处找到的 int 变量。

与对象引用一样，指针可以为 null。对 null 指针应用间接运算符会导致实现定义的行为。值为 null 的指针由全零位表示。

void* 类型表示指向未知类型的指针。由于指示类型未知，不能对类型为 void* 的指针应用间接运算符，也不能对这种指针执行任何算术运算。但是，类型为 void* 的指针可以强制转换为任何其他指针类型（反之亦然）。

指针类型是单独的类型类别。与引用类型和值类型不同，指针类型不继承自 object，并且指针类型与 object 之间不存在转换。特别是，指针不支持装箱和拆箱（§4.3）。但是，允许在不同指针类型之间以及指针类型与整数类型之间进行转换。这在 §18.4 中描述。

指针类型不能用作类型参数（§4.4），并且类型推断（§7.5.2）在会推断类型参数为指针类型的泛型方法调用上会失败。

指针类型可用作 volatile 字段（§10.5.3）的类型。

虽然可以将指针作为 ref 或 out 参数传递，但这样做可能导致未定义的行为，因为指针可能会被设置为指向在被调用方法返回时不再存在的局部变量，或者当它曾经指向的固定对象不再固定时。例如：

```csharp
using System;

class Test
{
    static int value = 20;
    
    unsafe static void F(out int* pi1, ref int* pi2)
    {
        int i = 10;
        pi1 = &i;
        
        fixed (int* pj = &value)
        {
            // ...
            pi2 = pj;
        }
    }
    
    static void Main()
    {
        int i = 10;
        unsafe
        {
            int* px1;
            int* px2 = &i;
            
            F(out px1, ref px2);
            Console.WriteLine("*px1 = {0}, *px2 = {1}", *px1, *px2);
            // Undefined behavior
        }
    }
}
```

方法可以返回某种类型的值，该类型可以是指针。例如，给定指向连续 int 序列的指针、该序列的元素计数以及某个其他 int 值，以下方法在匹配时返回该值在该序列中的地址；否则，它返回 null：

```
unsafe static int* Find(int* pi, int size, int value) {
    for (int i = 0; i < size; ++i)
    {
        if (*pi == value)
            return pi;
        ++pi;
    }
    return null;
}
```

在 unsafe 上下文中，有多种可用于操作指针的构造：

- * 运算符可用于执行指针间接访问（§18.5.1）。
- -> 运算符可用于通过指针访问结构的成员（§18.5.2）。
- [] 运算符可用于索引指针（§18.5.3）。
- & 运算符可用于获取变量的地址（§18.5.4）。
- ++ 和 -- 运算符可用于递增和递减指针（§18.5.5）。
- + 和 - 运算符可用于执行指针算术运算（§18.5.6）。
- ==、!=、<、>、<= 和 >= 运算符可用于比较指针（§18.5.7）。
- stackalloc 运算符可用于从调用堆栈分配内存（§18.7）。
- fixed 语句可用于暂时固定变量，以便可以获取其地址（§18.6）。

## 18.3 固定和可移动变量

取地址运算符（§18.5.4）和 fixed 语句（§18.6）将变量分为两类：固定变量和可移动变量。

固定变量位于不受垃圾回收器操作影响的存储位置。（固定变量的示例包括局部变量、值参数和通过解引用指针创建的变量。）相比之下，可移动变量位于可能被垃圾回收器重新定位或释放的存储位置。（可移动变量的示例包括对象中的字段和数组中的元素。）

& 运算符（§18.5.4）允许无限制地获取固定变量的地址。但是，由于可移动变量可能被垃圾回收器重新定位或释放，可移动变量的地址只能通过使用 fixed 语句（§18.6）来获取，并且该地址仅在 fixed 语句的持续时间内保持有效。

准确地说，固定变量是以下之一：

- 由引用局部变量或值参数的 simple-name（§7.6.2）产生的变量，除非该变量被匿名函数捕获。
- 由形式为 V.I 的 member-access（§7.6.4）产生的变量，其中 V 是结构类型的固定变量。
- 由形式为 *P 的 pointer-indirection-expression（§18.5.1）、形式为 P->I 的 pointer-member-access（§18.5.2）或形式为 P[E] 的 pointer-element-access（§18.5.3）产生的变量。

所有其他变量都被归类为可移动变量。

请注意，静态字段被归类为可移动变量。还请注意，ref 或 out 参数被归类为可移动变量，即使为该参数提供的参数是固定变量。最后，请注意，通过解引用指针生成的变量始终被归类为固定变量。

## 18.4 指针转换

在 unsafe 上下文中，可用的隐式转换（§6.1）集合扩展为包括以下隐式指针转换：

- 从任何指针类型到 void* 类型。
- 从 null 字面量到任何指针类型。

此外，在 unsafe 上下文中，可用的显式转换（§6.2）集合扩展为包括以下显式指针转换：

- 从任何指针类型到任何其他指针类型。
- 从 sbyte、byte、short、ushort、int、uint、long 或 ulong 到任何指针类型。
- 从任何指针类型到 sbyte、byte、short、ushort、int、uint、long 或 ulong。





最后，在不安全上下文中，标准隐式转换（§6.3.1）包括以下指针转换：

- 从任何指针类型到 void* 类型。

两个指针类型之间的转换永远不会更改实际指针值。换句话说，从一个指针类型转换为另一个指针类型不会影响指针给出的底层地址。

当将一个指针类型转换为另一个指针类型时，如果生成的指针对于所指向的类型未正确对齐，则在对结果进行解引用时行为未定义。一般而言，“正确对齐”的概念具有传递性：如果指向类型 A 的指针对于指向类型 B 的指针正确对齐，而后者又对于指向类型 C 的指针正确对齐，那么指向类型 A 的指针对于指向类型 C 的指针也正确对齐。

请考虑以下情况：通过指向不同类型的指针访问具有一种类型的变量：

```
char c = 'A';
char* pc = &c;
void* pv = pc;
int* pi = (int*)pv;
int i = *pi;         // Undefined
*pi = 123456;        // Undefined
```

当将指针类型转换为指向字节的指针时，结果指向变量中地址最低的字节。对结果进行连续递增，直到变量的大小，将得到该变量其余字节的指针。例如，以下方法将 double 中的每个字节显示为十六进制值：

```
using System;
class Test
{
    unsafe static void Main()
    {
        double d = 123.456e23;
        unsafe
        {
            byte* pb = (byte*)&d;
            for (int i = 0; i < sizeof(double); ++i)
                Console.Write("{0:X2} ", *pb++);
            Console.WriteLine();
        }
    }
}
```

当然，生成的输出取决于字节序。

> > **PETER SESTOFT** 不安全代码的一种用法是通过不安全地类型转换指针，重新解释表示原始数据、结构或引用的位模式来执行转换。在大多数情况下，结果将是不可移植的或无意义的。然而，这种重新解释可以用于可移植地获取和设置 IEEE 浮点数的 NaN 有效载荷位（参见 §7.8.1 中的注释）：
> >
> > ```csharp
> > unsafe static int GetNaNPayload(float f) {
> >     float* p = &f;
> >     return *((int*)p) & 0x003FFFFF;
> > }
> >
> > unsafe static float MakeNaNPayload(int nanbits) {
> >     float nan = Single.NaN;
> >     float* p = &nan;
> >     *((int*)p) |= (nanbits & 0x003FFFFF);
> >     return nan;
> > }
> > ```
> >
> > 不安全代码不必如此晦涩，但由于标准合理性检查被关闭，它很可能是错误的。

指针与整数之间的映射由实现定义。然而，在具有线性地址空间的 32 位和 64 位 CPU 架构上，指针与整数类型之间的转换通常表现得完全像 uint 或 ulong 值与这些整数类型之间的转换一样（分别对应）。

### 18.4.1 指针数组

在不安全上下文中，可以构造指针数组。仅适用于其他数组类型的一些转换在指针数组上是允许的：

- 从任何数组类型到 System.Array 及其所实现接口的隐式引用转换（§6.1.6）也适用于指针数组。但是，任何通过 System.Array 或其所实现的接口访问数组元素的尝试都会在运行时导致异常，因为指针类型不可转换为 object。
- 从一维数组类型 S[] 到 System.Collections.Generic.IList<T> 及其基接口的隐式和显式引用转换（§6.1.6, §6.2.4）永远不适用于指针数组，因为指针类型不能用作类型参数，且不存在从指针类型到非指针类型的转换。
- 从 System.Array 及其所实现的接口到任何数组类型的显式引用转换（§6.2.4）适用于指针数组。
- 从 `System.Collections.Generic.IList<T>` 及其基接口到一维数组类型 `T[]` 的显式引用转换（§6.2.4）永远不适用于指针数组，因为指针类型不能用作类型参数，且不存在从指针类型到非指针类型的转换。

这些限制意味着 §8.8.4 中描述的针对数组的 foreach 语句展开不能应用于指针数组。相反，形式如下的 foreach 语句

```
foreach (V v in x) embedded-statement
```

其中 x 的类型是形式为 T[,,...,] 的数组类型，n 是维数减 1，且 T 或 V 是指针类型，将使用嵌套 for 循环按如下方式展开：

```
{
    T[,,...,] a = x;
    V v;
    for (int i0 = a.GetLowerBound(0); i0 <= a.GetUpperBound(0); i0++)
        for (int i1 = a.GetLowerBound(1); i1 <= a.GetUpperBound(1); i1++)
            ...
            for (int in = a.GetLowerBound(n); in <= a.GetUpperBound(n); in++) {
                v = (V)a.GetValue(i0,i1,...,in);
                embedded-statement
            }
        }
}
```

变量 a、i0、i1、... in 对 x、嵌入语句或程序的任何其他源代码均不可见且不可访问。变量 v 在嵌入语句中是只读的。如果不存在从 T（元素类型）到 V 的显式转换（§18.4），则会产生错误且不再执行后续步骤。如果 x 的值为 null，则会在运行时抛出 System.NullReferenceException。

## 18.5 表达式中的指针

在不安全上下文中，表达式可能产生指针类型的结果。在不安全上下文之外，表达式为指针类型是编译时错误。具体来说，在不安全上下文之外，如果任何简单名称（§7.6.2）、成员访问（§7.6.4）、调用表达式（§7.6.5）或元素访问（§7.6.6）为指针类型，则会发生编译时错误。

在不安全上下文中，主要非数组创建表达式（§7.6）和一元表达式（§7.7）产生式允许以下附加构造：

- ...
- 指针成员访问
- 指针元素访问
- sizeof 表达式

```
unary-expression:
...
pointer-indirection-expression
address-of-expression
```

这些构造将在后续章节中描述。一元运算符的优先级和结合性由语法隐含。

### 18.5.1 指针间接寻址

指针间接寻址表达式由星号 (*) 后跟一个一元表达式组成。

```
pointer-indirection-expression:
* unary-expression
```

一元 * 运算符表示指针间接寻址，用于获取指针所指向的变量。对 *P 求值的结果（其中 P 是指针类型 T* 的表达式）是类型 T 的变量。将一元 * 运算符应用于类型为 void* 的表达式或非指针类型的表达式是编译时错误。

将一元 * 运算符应用于空指针的效果由实现定义。特别是，不能保证此操作会抛出 System.NullReferenceException。

如果指针被赋予了无效值，则一元 * 运算符的行为未定义。用一元 * 运算符解引用指针的无效值包括：对于所指向类型未恰当对齐的地址（参见 §18.4 中的示例），以及变量生命周期结束后的地址。

出于确定赋值分析的目的，通过求形式为 *P 的表达式而生成的变量被视为最初已赋值（§5.3.1）。

### 18.5.2 指针成员访问

指针成员访问由一个主要表达式、后跟 "->" 标记、再后跟一个标识符组成。

```
pointer-member-access:
primary-expression -> identifier type-argument-list_opt
```

在形式为 P->I 的指针成员访问中，P 必须是非 void* 的指针类型表达式，且 I 必须表示 P 所指向类型的可访问成员。

> VLADIMIR RESHETNIKOV 无法将指针成员访问应用于指向指针的类型（如 int**），因为指针没有成员。




形式为 P->I 的指针成员访问的求值方式与 (*P).I 完全相同。有关指针间接运算符 (*) 的说明，请参见 §18.5.1。有关成员访问运算符 (.) 的说明，请参见 §7.6.4。

在示例中

```
using System;

struct Point
{
    public int x;
    public int y;

    public override string ToString()
    {
        return "(" + x + ", " + y + ")";
    }
}

class Test
{
    static void Main()
    {
        Point point;
        unsafe
        {
            Point* p = &point;
            p->x = 10;
            p->y = 20;
            Console.WriteLine(p->ToString());
        }
    }
}
```

-> 运算符用于通过指针访问结构体的字段并调用方法。因为操作 P->I 与 (*P).I 精确等价，Main 方法也可以这样编写：

```
class Test
{
    static void Main()
    {
        Point point;
        unsafe
        {
            Point* p = &point;
            (*p).x = 10;
            (*p).y = 20;
            Console.WriteLine((*p).ToString());
        }
    }
}
```

## 18.5.3 指针元素访问

指针元素访问由一个 primary-no-array-creation-expression 后跟一个用 "[" 和 "]" 括起来的表达式组成。

```
pointer-element-access:
primary-no-array-creation-expression [ expression ]
```

在形式为 P[E] 的指针元素访问中，P 必须是指针类型（void* 除外）的表达式，E 必须是可以隐式转换为 int、uint、long 或 ulong 的表达式。

形式为 P[E] 的指针元素访问的求值方式与 *(P + E) 完全相同。有关指针间接运算符 (*) 的说明，请参见 §18.5.1。有关指针加法运算符 (+) 的说明，请参见 §18.5.6。

在示例中

```
class Test
{
    static void Main()
    {
        unsafe
        {
            char* p = stackalloc char[256];
            for (int i = 0; i < 256; i++) p[i] = (char)i;
        }
    }
}
```

指针元素访问用于在 for 循环中初始化字符缓冲区。因为操作 P[E] 与 *(P + E) 精确等价，该示例也可以这样编写：

```
class Test
{
    static void Main()
    {
        unsafe
        {
            char* p = stackalloc char[256];
            for (int i = 0; i < 256; i++) *(p + i) = (char)i;
        }
    }
}
```

指针元素访问运算符不会检查越界错误，访问越界元素时的行为是未定义的。这与 C 和 C++ 中采用的方法相同。

## 18.5.4 取地址运算符

取地址表达式由一个和号 (&) 后跟一个一元表达式组成。

```
addressof-expression:
    & unary-expression
```

给定一个类型为 T 且被分类为固定变量（§18.3）的表达式 E，构造 &E 计算 E 所给出变量的地址。结果的类型为 *T*，并被分类为一个值。如果 E 不被分类为变量，如果 E 被分类为只读局部变量，或者 E 表示一个可移动变量。在最后一种情况下，可以使用 fixed 语句（§18.6）在获取其地址之前暂时“固定”该变量。如 §7.6.4 所述，在定义 readonly 字段的结构体类的实例构造函数或静态构造函数之外，该字段被视为值而非变量。因此，不能获取其地址。同样，不能获取常量的地址。

& 运算符不要求其参数已被明确赋值，但在 & 操作之后，应用该运算符的变量在发生操作的执行路径中被视为已明确赋值。程序员有责任确保在这种情况下变量实际上已正确初始化。

在示例中

```
using System;

class Test
{
    static void Main()
    {
        int i;
        unsafe
        {
            int* p = &i;
            *p = 123;
            Console.WriteLine(i);
        }
    }
}
```

i 在用于初始化 p 的 &i 操作之后被视为已明确赋值。对 *p 的赋值实际上初始化了 i，但包含此初始化是程序员的责任，如果移除了该赋值，也不会发生编译时错误。

& 运算符的明确赋值规则之所以存在，是为了避免局部变量的冗余初始化。例如，许多外部 API 接受指向由 API 填充的结构体的指针。调用此类 API 时通常传递局部结构体变量的地址，如果没有该规则，则需要对结构体变量进行冗余初始化。

## 18.5.5 指针递增和递减

在不安全上下文中，`++` 和 `--` 运算符（§7.6.9 和 §7.7.5）可以应用于除 `void*` 之外的所有类型的指针变量。因此，对于每种指针类型 `T*`，以下运算符被隐式定义：

```
T* operator ++(T* x);
T* operator --(T* x);
```

这些运算符分别产生与 `x + 1` 和 `x - 1` 相同的结果（§18.5.6）。换句话说，对于类型 `T*` 的指针变量，`++` 运算符将 `sizeof(T)` 加到变量中包含的地址上，而 `--` 运算符从变量中包含的地址减去 `sizeof(T)`。

如果指针递增或递减操作溢出指针类型的域，结果是实现定义的，但不会产生异常。

## 18.5.6 指针运算

在不安全上下文中，`+` 和 `-` 运算符（§7.8.4 和 §7.8.5）可以应用于除 `void*` 之外的所有指针类型的值。因此，对于每种指针类型 `T*`，以下运算符被隐式定义：

```
T* operator +(T* x, int y);
T* operator +(T* x, uint y);
T* operator +(T* x, long y);
T* operator +(T* x, ulong y);

T* operator +(int x, T* y);
T* operator +(uint x, T* y);
T* operator +(long x, T* y);
T* operator +(ulong x, T* y);

T* operator -(T* x, int y);
T* operator -(T* x, uint y);
T* operator -(T* x, long y);
T* operator -(T* x, ulong y);

long operator -(T* x, T* y);
```

给定一个指针类型 `T*` 的表达式 `P` 和类型为 `int`、`uint`、`long` 或 `ulong` 的表达式 `N`，表达式 `P + N` 和 `N + P` 计算将 `N * sizeof(T)` 加到 `P` 给出的地址上所得到的类型 `T*` 的指针值。同样，表达式 `P - N` 计算从 `P` 给出的地址减去 `N * sizeof(T)` 所得到的类型 `T*` 的指针值。

给定两个指针类型 T* 的表达式 P 和 Q，表达式 P - Q 计算 P 和 Q 给出的地址之间的差值，然后将该差值除以 sizeof(T)。结果的类型始终是 long。实际上，P - Q 的计算方式为 ((long)(P) - (long)(Q)) / sizeof(T)。

例如，

```
using System;
class Test
{
    static void Main()
    {
        unsafe
        {
            int* values = stackalloc int[20];
            int* p = &values[1];
            int* q = &values[15];
            Console.WriteLine("p - q = {0}", q - p);
            Console.WriteLine("q - p = {0}", p - q);
        }
    }
}
```

产生以下输出：

```
p - q = -14
q - p = 14
```

如果指针运算操作溢出指针类型的域，结果将以实现定义的方式截断，但不会产生异常。

## 18.5.7 指针比较

在不安全上下文中，==、!=、<、>、<= 和 >= 运算符（§7.10）可以应用于所有指针类型的值。指针比较运算符如下：

```
bool operator ==(void* x, void* y);
bool operator !=(void* x, void* y);
bool operator <(void* x, void* y);
bool operator >(void* x, void* y);
bool operator <=(void* x, void* y);
bool operator >=(void* x, void* y);
```

因为存在从任何指针类型到 void* 类型的隐式转换，所以任何指针类型的操作数都可以使用这些运算符进行比较。比较运算符将两个操作数给出的地址视为无符号整数进行比较。




## 18.5.8 sizeof 运算符

sizeof 运算符返回给定类型的变量所占用的字节数。作为 sizeof 操作数指定的类型必须是非托管类型（§18.2）。

```
sizeof-expression:
sizeof ( unmanaged-type )
```

sizeof 运算符的结果是 int 类型的值。对于某些预定义类型，sizeof 运算符产生一个常量值，如下表所示。

| 表达式 | 结果 |
|---|---|
| sizeof(sbyte) | 1 |
| sizeof(byte) | 1 |
| sizeof(short) | 2 |
| sizeof(ushort) | 2 |
| sizeof(int) | 4 |
| sizeof(uint) | 4 |
| sizeof(long) | 8 |
| sizeof(ulong) | 8 |
| sizeof(char) | 2 |
| sizeof(float) | 4 |
| sizeof(double) | 8 |
| sizeof(bool) | 1 |

对于所有其他类型，sizeof 运算符的结果是实现定义的，并被分类为值，而非常量。

结构体中成员打包的顺序未指定。

出于对齐目的，结构体开头、结构体内部以及结构体末尾可能存在未命名的填充。用作填充的位内容不确定。

当应用于具有结构体类型的操作数时，结果是该类型变量的总字节数，包括任何填充。

## 18.6 fixed 语句

在不安全上下文中，嵌入语句（§8）产生式允许一种额外的构造，即 fixed 语句，用于“固定”可移动变量，使其地址在语句持续期间保持不变。

```
embedded-statement:
...
fixed-statement

fixed-statement:
fixed ( pointer-type fixed-pointer-declarators ) embedded-statement

fixed-pointer-declarators:
fixed-pointer-declarator
fixed-pointer-declarators , fixed-pointer-declarator

fixed-pointer-declarator:
identifier = fixed-pointer-initializer

fixed-pointer-initializer:
& variable-reference
expression
```

每个 fixed-pointer-declarator 声明一个给定指针类型的局部变量，并用相应的 fixed-pointer-initializer 计算的地址初始化该局部变量。在 fixed 语句中声明的局部变量可在该变量声明右侧出现的任何 fixed-pointer-initializer 中访问，也可在 fixed 语句的嵌入语句中访问。由 fixed 语句声明的局部变量被视为只读。如果嵌入语句尝试修改此局部变量（通过赋值或 ++ 和 -- 运算符）或将其作为 ref 或 out 参数传递，则会发生编译时错误。

fixed-pointer-initializer 可以是以下之一：

- 符号“&”后跟对非托管类型 T 的可移动变量（§18.3）的变量引用（§5.3.3），前提是类型 T* 可隐式转换为 fixed 语句中给定的指针类型。在这种情况下，初始化器计算给定变量的地址，并且该变量保证在 fixed 语句持续期间保持固定地址。

- 具有非托管类型 T 元素的数组类型的表达式，前提是类型 T* 可隐式转换为 fixed 语句中给定的指针类型。在这种情况下，初始化器计算数组中第一个元素的地址，并且整个数组保证在 fixed 语句持续期间保持固定地址。如果数组表达式为 null 或数组没有元素，则 fixed 语句的行为是实现定义的。

- 类型为 string 的表达式，前提是类型 char* 可隐式转换为 fixed 语句中给定的指针类型。在这种情况下，初始化器计算字符串中第一个字符的地址，并且整个字符串保证在 fixed 语句持续期间保持固定地址。如果字符串表达式为 null，则 fixed 语句的行为是实现定义的。

- 引用可移动变量的固定大小缓冲区成员的简单名称或成员访问，前提是固定大小缓冲区成员的类型可隐式转换为 fixed 语句中给定的指针类型。在这种情况下，初始化器计算指向固定大小缓冲区（§18.7.2）第一个元素的指针，并且固定大小缓冲区保证在 fixed 语句持续期间保持固定地址。

> ERIC LIPPERT 这一点展示了一种可能令人困惑的混淆：关键字 fixed 用于表示“位置固定”和“大小固定”两种含义。更令人困惑的是，固定大小的数组成员必须固定在位置才能使用。请记住，固定大小的块并不会自动固定在位置。

对于 fixed-pointer-initializer 计算的每个地址，fixed 语句确保该地址引用的变量在 fixed 语句持续期间不会被垃圾回收器重新定位或释放。例如，如果 fixed-pointer-initializer 计算的地址引用对象的字段或数组实例的元素，则 fixed 语句保证包含的对象实例在语句生命周期内不会被重新定位或释放。

程序员有责任确保由 fixed 语句创建的指针不会超出这些语句的执行时间而存续。例如，当由 fixed 语句创建的指针传递给外部 API 时，程序员有责任确保 API 不会保留这些指针的任何记忆。

> ERIC LIPPERT 如果你不幸需要让一块托管内存固定在位置的时间超过 fixed 语句的持续时间，则可以通过 GCHandle 类型来实现。话虽如此，最好还是避免一开始就陷入那种情况。

固定对象可能导致堆碎片化（因为它们无法移动）。因此，只有在绝对必要时才应固定对象，并且只固定尽可能短的时间。

### 示例

```
class Test
{
    static int x;
    int y;

    unsafe static void F(int* p)
    {
        *p = 1;
    }

    static void Main()
    {
        Test t = new Test();
        int[] a = new int[10];
        unsafe
        {
            fixed (int* p = &x) F(p);
            fixed (int* p = &t.y) F(p);
            fixed (int* p = &a[0]) F(p);
            fixed (int* p = a) F(p);
        }
    }
}
```

演示了 fixed 语句的几种用法。第一条语句固定并获取静态字段的地址，第二条语句固定并获取实例字段的地址，第三条语句固定并获取数组元素的地址。在每种情况下，使用常规 & 运算符都会出错，因为这些变量都被归类为可移动变量。

上面示例中的第四条 fixed 语句产生与第三条类似的结果。

此 fixed 语句示例使用字符串：

```
class Test
{
    static string name = "xx";

    unsafe static void F(char* p)
    {
        for (int i = 0; p[i] != '\0'; ++i)
            Console.WriteLine(p[i]);
    }

    static void Main()
    {
        unsafe
        {
            fixed (char* p = name) F(p);
            fixed (char* p = "xx") F(p);
        }
    }
}
```

在不安全上下文中，一维数组的元素按递增索引顺序存储，从索引 0 开始，到索引 Length - 1 结束。对于多维数组，元素的存储方式是先增加最右侧维度的索引，然后是下一个左侧维度，依此类推向左。在获取指向数组实例 a 的指针 p 的 fixed 语句中，从 p 到 p + a.Length - 1 的指针值表示数组中元素的地址。同样，从 p[0] 到 p[a.Length - 1] 的变量表示实际的数组元素。鉴于数组的存储方式，我们可以将任何维度的数组视为线性数组。

例如，

```
using System;

class Test
{
    static void Main()
    {
        int[ , ] a = new int[2, 3, 4];
        unsafe
        {
            fixed (int* p = a)
            {
                for (int i = 0; i < a.Length; ++i) // Treat as linear
                    p[i] = i;
            }
        }

        for (int i = 0; i < 2; ++i)
            for (int j = 0; j < 3; ++j)
                for (int k = 0; k < 4; ++k)
                    Console.WriteLine("a[{0},{1},{2}] = {3,2} ", i, j, k, a[i, j, k]);
                    Console.WriteLine();
                }
            }
        }
    }
}
```

产生以下输出：

```
[0,0,0] = 0 [0,0,1] = 1 [0,0,2] = 2 [0,0,3] = 3
[0,1,0] = 4 [0,1,1] = 5 [0,1,2] = 6 [0,1,3] = 7
[0,2,0] = 8 [0,2,1] = 9 [0,2,2] = 10 [0,2,3] = 11
[1,0,0] = 12 [1,0,1] = 13 [1,0,2] = 14 [1,0,3] = 15
[1,1,0] = 16 [1,1,1] = 17 [1,1,2] = 18 [1,1,3] = 19
[1,2,0] = 20 [1,2,1] = 21 [1,2,2] = 22 [1,2,3] = 23
```



在示例中

```
class Test
{
    unsafe static void Fill(int* p, int count, int value)
    {
        for (; count != 0; count--) *p++ = value;
    }

    static void Main()
    {
        int[] a = new int[100];
        unsafe
        {
            fixed (int* p = a) Fill(p, 100, -1);
        }
    }
}
```

`fixed` 语句用于固定数组，以便其地址可以传递给接受指针的方法。

在示例中

```
unsafe struct Font
{
    public int size;
    public fixed char name[32];
}

class Test
{
    unsafe static void PutString(string s, char* buffer, int bufSize)
    {
        int len = s.Length;
        if (len > bufSize) len = bufSize;
        for (int i = 0; i < len; i++) buffer[i] = s[i];
        for (int i = len; i < bufSize; i++) buffer[i] = (char)0;
    }

    Font f;

    unsafe static void Main()
    {
        Test test = new Test();
        test.f.size = 10;
        fixed (char* p = test.f.name)
            PutString("Times New Roman", p, 32);
    }
}
```

`fixed` 语句用于固定结构体的固定大小缓冲区，以便其地址可以用作指针。

通过固定字符串实例生成的 `char*` 值始终指向以 null 结尾的字符串。在获取指向字符串实例 `s` 的指针 `p` 的 `fixed` 语句中，从 `p` 到 `p + s.Length - 1` 的指针值表示字符串中字符的地址，而指针值 `p + s.Length` 始终指向 null 字符（值为 `'\0'` 的字符）。

通过固定指针修改托管类型的对象可能导致未定义行为。例如，由于字符串是不可变的，程序员有责任确保指向固定字符串的指针所引用的字符不会被修改。

字符串的自动 null 终止在调用期望“C 风格”字符串的外部 API 时特别方便。但是请注意，字符串实例允许包含 null 字符。如果存在这样的 null 字符，当将字符串视为以 null 结尾的 `char*` 时，字符串将显示为被截断。

## 18.7 固定大小缓冲区

固定大小缓冲区用于将“C 风格”内联数组声明为结构体的成员，主要用于与非托管 API 交互。

### 18.7.1 固定大小缓冲区声明

固定大小缓冲区是表示给定类型变量的固定长度缓冲区存储的成员。固定大小缓冲区声明引入一个或多个给定元素类型的固定大小缓冲区。固定大小缓冲区仅允许在结构体声明中，并且只能出现在不安全上下文中（§18.1）。

```
struct-member-declaration:
    ...
    fixed-size-buffer-declaration

fixed-size-buffer-declaration:
    attributes_opt fixed-size-buffer-modifiers_opt fixed buffer-element-type
    fixed-size-buffer-declarators ;

fixed-size-buffer-modifiers:
    fixed-size-buffer-modifier
    fixed-size-buffer-modifier fixed-size-buffer-modifiers
```

```
fixed-size-buffer-modifier:
    new
    public
    protected
    internal
    private
    unsafe
```

```
buffer-element-type:
    type
```

```
fixed-size-buffer-declarators:
    fixed-size-buffer-declarator
    fixed-size-buffer-declarator , fixed-size-buffer-declarators
```

```
fixed-size-buffer-declarator:
    identifier [ constant-expression ]
```

固定大小缓冲区声明可以包含一组特性（§17）、`new` 修饰符（§10.2.2）、四个访问修饰符的有效组合（§10.2.3）以及 `unsafe` 修饰符（§18.1）。特性和修饰符适用于固定大小缓冲区声明所声明的所有成员。在固定大小缓冲区声明中，同一修饰符出现多次是错误的。

固定大小缓冲区声明不允许包含 `static` 修饰符。

固定大小缓冲区声明的缓冲区元素类型指定声明所引入的缓冲区的元素类型。缓冲区元素类型必须是预定义类型 `sbyte`、`byte`、`short`、`ushort`、`int`、`uint`、`long`、`ulong`、`char`、`float`、`double` 或 `bool` 之一。

缓冲区元素类型后面跟着一组固定大小缓冲区声明符，每个声明符引入一个新成员。固定大小缓冲区声明符由命名成员的标识符组成，后面跟着用 `[` 和 `]` 标记括起来的常量表达式。常量表达式表示该固定大小缓冲区声明符所引入的成员中的元素数量。常量表达式的类型必须可以隐式转换为 `int` 类型，且值必须是非零正整数。

固定大小缓冲区的元素保证在内存中按顺序布局。

声明多个固定大小缓冲区的固定大小缓冲区声明等同于具有相同特性和元素类型的单个固定大小缓冲区的多个声明。例如，

```
unsafe struct A
{
    public fixed int x[5], y[10], z[100];
}
```

等同于

```
unsafe struct A
{
    public fixed int x[5];
    public fixed int y[10];
    public fixed int z[100];
}
```

### 18.7.2 表达式中的固定大小缓冲区

固定大小缓冲区成员的成员查找（§7.3）与字段的成员查找完全相同。

固定大小缓冲区可以在表达式中使用简单名称（§7.5.2）或成员访问（§7.5.4）来引用。

当固定大小缓冲区成员作为简单名称引用时，效果与形式 `this.I` 的成员访问相同，其中 `I` 是固定大小缓冲区成员。

在形式 `E.I` 的成员访问中，如果 `E` 是结构体类型，并且在该结构体类型中对 `I` 的成员查找识别出一个固定大小缓冲区成员，则 `E.I` 将被求值并分类如下：

- 如果表达式 `E.I` 不出现在不安全上下文中，则发生编译时错误。
- 如果 `E` 被分类为值，则发生编译时错误。
- 否则，如果 `I` 是可移动变量（§18.3）且表达式 `E.I` 不是固定指针初始化器（§18.6），则发生编译时错误。
- 否则，`E` 引用固定变量，表达式的结果是指向 `E` 中固定大小缓冲区成员 `I` 的第一个元素的指针。结果的类型为 `S*`，其中 `S` 是 `I` 的元素类型，并被分类为值。

固定大小缓冲区的后续元素可以从第一个元素使用指针操作来访问。与数组访问不同，访问固定大小缓冲区的元素是不安全操作，并且不进行范围检查。

以下示例声明并使用带有固定大小缓冲区成员的结构体：

```
unsafe struct Font
{
    public int size;
    public fixed char name[32];
}
```

```
class Test
{
    unsafe static void PutString(string s, char* buffer, int bufSize)
    {
        int len = s.Length;
        if (len > bufSize) len = bufSize;
        for (int i = 0; i < len; i++) buffer[i] = s[i];
        for (int i = len; i < bufSize; i++) buffer[i] = (char)0;
    }

    unsafe static void Main()
    {
        Font f;
        f.size = 10;
        fixed (char* p = f.name)
            PutString("Times New Roman", p, 32);
    }
}
```

### 18.7.3 确定赋值检查

固定大小缓冲区不受确定赋值检查（§5.3）的约束，并且在结构体类型变量的确定赋值检查中忽略固定大小缓冲区成员。

当固定大小缓冲区成员的最外层包含结构体变量是静态变量、类实例的实例变量或数组元素时，固定大小缓冲区的元素会自动初始化为其默认值（§5.2）。在所有其他情况下，固定大小缓冲区的初始内容是未定义的。

## 18.8 栈分配

在不安全上下文中，局部变量声明（§8.5.1）可以包含栈分配初始化器，该初始化器从调用栈分配内存。

> > **埃里克·利佩特** 这有点过于具体；并没有要求特定的 CPU 允许在其调用栈上分配任意内存。例如，CLR 可以实现在保留两个栈的 CPU 架构上——一个用于存储局部变量，另一个用于跟踪返回地址。（此类架构防止了困扰 x86 架构的栈重写攻击。）实际上，我们在这里应该简单地说，每个方法调用都关联一个不可变的局部内存存储，而 `stackalloc` 从该存储中分配内存。在典型实现中，该存储将是调用栈，但这只是实现细节。





local-variable-initializer:
    ...
    stackalloc-initializer

stackalloc-initializer:
    stackalloc unmanaged-type [ expression ]

unmanaged-type 指示将存储在新分配位置中的项目的类型，而 expression 指示这些项目的数量。合起来，这些指定了所需的分配大小。由于堆栈分配的大小不能为负数，因此将项目数指定为计算结果为负值的常量表达式是编译时错误。

形式为 stackalloc T[E] 的堆栈分配初始化器要求 T 是非托管类型（§18.2）且 E 是 int 类型的表达式。该构造从调用堆栈分配 E * sizeof(T) 字节，并返回指向新分配块的类型为 T* 的指针。如果 E 是负值，则行为未定义。如果 E 为零，则不进行分配，且返回的指针是实现定义的。如果没有足够的内存来分配给定大小的块，则会引发 System.StackOverflowException。

新分配内存的内容是未定义的。

堆栈分配初始化器不允许在 catch 或 finally 块中使用（§8.10）。

没有显式释放使用 stackalloc 分配的内存的方法。在函数成员执行期间创建的所有堆栈分配内存块，在该函数成员返回时会自动丢弃。这对应于 alloca 函数，这是 C 和 C++ 实现中常见的扩展。

在示例中

```
using System;

class Test
{
    static string IntToString(int value)
    {
        int n = value < 0 ? -value : value;
        unsafe
        {
            char* buffer = stackalloc char[16];
            char* p = buffer + 16;
            do
            {
                *--p = (char)(n % 10 + '0');
                n /= 10;
            } while (n != 0);
            if (value < 0) *--p = '-';
            return new string(p, 0, (int)(buffer + 16 - p));
        }
    }

    static void Main()
    {
        Console.WriteLine(IntToString(12345));
        Console.WriteLine(IntToString(-999));
    }
}
```

堆栈分配初始化器在 IntToString 方法中用于在堆栈上分配 16 个字符的缓冲区。缓冲区在方法返回时会自动丢弃。

## 18.9 动态内存分配

除了 stackalloc 运算符外，C# 不提供用于管理非垃圾回收内存的预定义构造。此类服务通常由支持类库提供，或直接从底层操作系统导入。例如，下面的 Memory 类说明了如何从 C# 访问底层操作系统的堆函数：

```
using System;
using System.Runtime.InteropServices;

public unsafe class Memory
{
// Handle to the process heap. This handle is used
// in all calls to the
// HeapXXX APIs in the methods below.
static IntPtr ph = GetProcessHeap();

// Private instance constructor to prevent instantiation.
private Memory() { }

// Allocates a memory block of the given size.
// The allocated memory is
// automatically initialized to zero.
public static void* Alloc(int size)
{
    void* result = HeapAlloc(ph, HEAP_ZERO_MEMORY, size);
    if (result == null) throw new OutOfMemoryException();
    return result;
}

// Copies count bytes from src to dst. The source and destination
// blocks are permitted to overlap.
public static void Copy(void* src, void* dst, int count)
{
    byte* ps = (byte*)src;
    byte* pd = (byte*)dst;
    if (ps > pd)
    {
        for (; count != 0; count--) *pd++ = *ps++;
    }
    else if (ps < pd)
    {
        for (ps += count, pd += count; count != 0; count--) *--pd = *--ps;
    }
}

// Frees a memory block.
public static void Free(void* block)
{
    if (!HeapFree(ph, 0, block)) throw new InvalidOperationException();
}

// Reallocates a memory block. If the reallocation
// request is for a larger size, the additional region of
// memory is automatically initialized to zero.
public static void* Realloc(void* block, int size)
{
    void* result = HeapReAlloc(ph, HEAP_ZERO_MEMORY, block, size);
    if (result == null) throw new OutOfMemoryException();
    return result;
}

// Returns the size of a memory block.
public static int Sizeof(void* block)
{
    int result = HeapSize(ph, 0, block);
    if (result == -1) throw new InvalidOperationException();
    return result;
}

// Heap API flags
const int HEAP_ZERO_MEMORY = 0x00000008;

// Heap API functions
[DllImport("kernel32")]
static extern int GetProcessHeap();

[DllImport("kernel32")]
static extern void* HeapAlloc(int hHeap, int flags, int size);

[DllImport("kernel32")]
static extern bool HeapFree(int hHeap, int flags, void* block);

[DllImport("kernel32")]
static extern void* HeapReAlloc(int hHeap, int flags,
    void* block, int size);
[DllImport("kernel32")]
static extern int HeapSize(int hHeap, int flags, void* block);
}
```

下面给出了使用 Memory 类的示例：

```
class Test
{
    static void Main()
    {
        unsafe
        {
            byte* buffer = (byte*)Memory.Alloc(256);
            try
            {
                for (int i = 0; i < 256; i++) buffer[i] = (byte)i;
                byte[] array = new byte[256];
                fixed (byte* p = array) Memory.Copy(buffer, p, 256);
            }
            finally
            {
                Memory.Free(buffer);
            }
            for (int i = 0; i < 256; i++) Console.WriteLine(array[i]);
        }
    }
}
```

此示例通过 Memory.Alloc 分配 256 字节内存，并用从 0 到 255 递增的值初始化内存块。然后它分配一个 256 元素的字节数组，并使用 Memory.Copy 将内存块的内容复制到字节数组中。最后，使用 Memory.Free 释放内存块，并在控制台输出字节数组的内容。

# A. 文档注释

C# 为程序员提供了一种机制，可使用包含 XML 文本的特殊注释语法来记录其代码。在源代码文件中，具有特定形式的注释可用于指导工具从这些注释及其前面的源代码元素生成 XML。使用此类语法的注释称为**文档注释**。它们必须紧挨着用户定义的类型（如类、委托或接口）或成员（如字段、事件、属性或方法）之前。XML 生成工具称为**文档生成器**。（此生成器可以是，但不必是 C# 编译器本身。）文档生成器生成的输出称为**文档文件**。文档文件用作**文档查看器**的输入——文档查看器是一种旨在生成类型信息及其关联文档的某种可视化显示的工具。

本规范建议在文档注释中使用一组标记。使用这些标记不是必需的，如果需要，也可以使用其他标记，只要遵循格式良好的 XML 规则即可。

## A.1 简介

具有特定形式的注释可用于指导工具从这些注释及其前面的源代码元素生成 XML。此类注释是以三个斜杠（`///`）开头的单行注释，或以斜杠和两个星号（`/**`）开头的分隔注释。它们必须紧挨着所注释的用户定义类型（如类、委托或接口）或成员（如字段、事件、属性或方法）之前。属性节（§17.2）被视为声明的一部分，因此文档注释必须位于应用于类型或成员的属性之前。

语法：

```
single-line-doc-comment:
    /// input-characters_opt

delimited-doc-comment:
    /** delimited-comment-text_opt */
```

在单行文档注释中，如果当前单行文档注释相邻的每个单行文档注释中的 // 字符后面有一个空白字符，则该空白字符不会包含在 XML 输出中。

在分隔文档注释中，如果第二行的第一个非空白字符是星号，并且可选空白字符和星号字符的相同模式在分隔文档注释内的每一行开头都重复出现，则重复模式的字符不会包含在 XML 输出中。该模式可以在星号字符之前和之后包含空白字符。

## 示例：

```
/// <summary>Class <c>Point</c> models a point in a two-dimensional
/// plane.<summary>
///
public class Point
{
    /// <summary>method <c>draw</c> renders the point.</summary>
    void draw() {...}
}
```

文档注释中的文本必须根据 XML 规则（http://www.w3.org/TR/REC-xml）格式良好。如果 XML 格式不正确，将生成警告，并且文档文件将包含一条注释，说明遇到了错误。

尽管开发人员可以自由创建自己的标记集，但§A.2 中定义了一组推荐标记。一些推荐标记具有特殊含义：

- <param> 标记用于描述参数。如果使用此类标记，文档生成器必须验证指定的参数是否存在，并且所有参数是否都在文档注释中进行了描述。如果此类验证失败，文档生成器会发出警告。

- cref 属性可以附加到任何标记以提供对代码元素的引用。文档生成器必须验证该代码元素是否存在。如果验证失败，文档生成器会发出警告。在查找 cref 属性中描述的名称时，文档生成器必须根据源代码中出现的 using 语句尊重命名空间可见性。对于泛型代码元素，不能使用常规泛型语法（例如 "List<T>"），因为它会生成无效的 XML。可以使用花括号代替方括号（例如 "List{T}"），或使用 XML 转义语法（例如 "List&lt;T&gt;"）。

- <summary> 标记旨在由文档查看器用于显示关于类型或成员的其他信息。

- <include> 标记包含来自外部 XML 文件的信息。





请注意，文档文件不提供关于类型和成员的完整信息（例如，它不包含任何类型信息）。要获取关于类型或成员的此类信息，文档文件必须与对实际类型或成员的反射配合使用。

## A.2 推荐标签

文档生成器必须接受并处理根据XML规则有效的任何标签。以下标签在用户文档中提供常用功能。（当然，也可以使用其他标签。）

| 标签 | 章节 | 用途 |
|---|---|---|
| `<c>` | A.2.1 | 以类似代码的字体设置文本 |
| `<code>` | A.2.2 | 设置一行或多行源代码或程序输出 |
| `<example>` | A.2.3 | 指示示例 |
| `<exception>` | A.2.4 | 标识方法可以抛出的异常 |
| `<include>` | A.2.5 | 包含外部文件中的XML |
| `<list>` | A.2.6 | 创建列表或表格 |
| `<para>` | A.2.7 | 允许向文本添加结构 |
| `<param>` | A.2.8 | 描述方法或构造函数的参数 |
| `<paramref>` | A.2.9 | 标识一个词是参数名 |
| `<permission>` | A.2.10 | 记录成员的安全可访问性 |
| `<remark>` | A.2.11 | 描述关于类型的其他信息 |
| `<returns>` | A.2.12 | 描述方法的返回值 |
| `<see>` | A.2.13 | 指定链接 |
| `<seealso>` | A.2.14 | 生成*另请参阅*条目 |
| `<summary>` | A.2.15 | 描述类型或类型的成员 |
| `<value>` | A.2.16 | 描述属性 |
| `<typeparam>` | A.2.17 | 描述泛型类型参数 |
| `<typeparamref>` | A.2.18 | 标识一个词是类型参数名 |

### A.2.1 `<c>`

此标签提供一种机制，用于指示描述中的文本片段应设置为特殊字体（例如用于代码块的字体）。对于实际代码行，请使用`<code>`（§A.2.2）。

#### 语法:

```
`<c>text</c>`
```

#### 示例:

```
// <summary>Class <c>Point</c> models a point in a two-dimensional
// plane.</summary>
public class Point
{
    // ...
}
```

### A.2.2 `<code>`

此标签用于以特殊字体设置一行或多行源代码或程序输出。对于叙述中的小代码片段，请使用`<c>`（§A.2.1）。

#### 语法:

```
`<code>source code or program output</code>`
```

#### 示例:

```
// <summary>This method changes the point's location by
// the given x- and y-offsets.
// <example>
// for example:
// <code>
// Point p = new Point(3,5);
// p.Translate(-1,-3);
// results in <c>p</c>'s having the value (2,8).
// </code>
// </example>
// </summary>
public void Translate(int xor, int yor) {
    X += xor;
    Y += yor;
}
```

### A.2.3 `<example>`

此标签允许注释中的示例代码指定方法或其他库成员的使用方法。通常，这还涉及使用标签`<code>`（§A.2.2）。

#### 语法:

```
<example>description</example>
```

#### 示例:

示例请参见<code>（§A.2.2）。

### A.2.4 `<exception>`

此标签提供了一种记录方法可以抛出的异常的方法。

#### 语法:

```
<exception cref="member">description</exception>
```

#### 其中

cref="member"

成员的名称。文档生成器检查给定的成员是否存在，并将member翻译为文档文件中的规范元素名。

description

异常被抛出的情况的描述。

#### 示例:

```
public class DataBaseOperations
{
    /// <exception cref="MasterFileFormatCorruptException"/>
    /// <exception cref="MasterFileLockedOpenException"/>
    public static int ReadRecord(int flag) {
    if (flag == 1)
    throw new MasterFileFormatCorruptException();
    else if (flag == 2)
    throw new MasterFileLockedOpenException();
    }
}
```

### A.2.5 `<include>`

此标签允许包含源代码文件外部XML文档中的信息。外部文件必须是格式正确的XML文档，并且会对该文档应用XPath表达式以指定要包含的XML部分。然后<include>标签将被外部文档中选定的XML替换。

#### 语法:

```
<include file="filename" path="xpath" />
```

其中

file="filename"

外部XML文件的文件名。文件名相对于包含include标签的文件进行解释。

path="xpath"

一个XPath表达式，用于选择外部XML文件中的一些XML。

#### 示例:

如果源代码包含如下声明：

```
// <include file="docs.xml" path="extradoc/class[@name='IntList']"/> */
public class IntList { }
```

并且外部文件"docs.xml"包含以下内容：

```
<?xml version="1.0"?>
<extradoc>
<class name="IntList">
<summary>
Contains a list of integers.
</summary>
</class>
<class name="StringList">
<summary>
Contains a list of integers.
</summary>
</class>
</extradoc>
```

则输出的文档与源代码包含以下内容时相同：

```
/// <summary>
/// Contains a list of integers.
/// </summary>
public class IntList { }
```

### A.2.6 `<list>`

此标签用于创建项目的列表或表格。它可以包含一个<listheader>块，用于定义表格或定义列表的标题行。（定义表格时，只需提供标题中的term条目。）

列表中的每个项目都使用`<item>`块指定。创建定义列表时，必须同时指定`term`和`description`。但是，对于表格、项目符号列表或编号列表，只需指定`description`。

#### 语法:

```
<list type="bullet" | "number" | "table">
  <listheader>
    <term>term</term>
    <description>description</description>
  </listheader>
  <item>
    <term>term</term>
    <description>description</description>
  </item>
  ...
  <item>
    <term>term</term>
    <description>description</description>
  </item>
</list>
```

#### 其中

#### term

要定义的术语，其定义在`description`中。

#### description

项目符号列表或编号列表中的一个项目，或`term`的定义。

#### 示例:

```
public class MyClass
{
  /// <summary>Here is an example of a bulleted list:
  /// <list type="bullet">
  ///   <item>
  ///     <description>Item 1.</description>
  ///   </item>
  ///   <item>
  ///     <description>Item 2.</description>
  ///   </item>
  /// </list>
  public static void Main () {
    // ...
  }
}
```

### A.2.7 `<para>`

此标签用于在其他标签内部使用，例如<summary>（§A.2.11）或<returns>（§A.2.12），并允许向文本添加结构。

#### 语法:

```
<para>content</para>
```

#### 其中

content

段落的文本。

#### 示例:

```
/// <summary>This is the entry point of the Point class testing program.
/// <para>This program tests each method and operator, and
/// is intended to be run after any nontrivial maintenance has
/// been performed on the Point class.</para></summary>
public static void Main() {
    // ...
}
```

### A.2.8 `<param>`

此标签用于描述方法、构造函数或索引器的参数。

#### 语法:

```
<param name="name">description</param>
```

#### 其中

name

参数的名称。

description

参数的描述。

#### 示例:

```
/// <summary>This method changes the point's location to
/// the given coordinates.</summary>
/// <param name="x">the new x-coordinate.</param>
/// <param name="y">the new y-coordinate.</param>
public void Move(int xr, int yr) {
    X = xr;
    Y = yr;
}
```

### A.2.9 `<paramref>`

此标签用于指示一个词是参数。文档文件可以被处理以以某种独特的方式格式化此参数。

#### 语法:

```
<paramref name="name"/>
```

#### 其中

name

参数的名称。

#### 示例:

```
/// <summary>This constructor initializes the new point to
///     (<paramref name="x"/>, <paramref name="y"/>).</summary>
/// <param name="x">the new point's x-coordinate.</param>
/// <param name="y">the new point's y-coordinate.</param>
public Point(int xref, int yref) {
    X = xref;
    Y = yref;
}
```

### A.2.10 `<permission>`

此标签允许记录成员的安全可访问性。

#### 语法:

```
<permission cref="member">description</permission>
```

#### 其中

cref="member"

成员的名称。文档生成器检查给定的代码元素是否存在，并将member翻译为文档文件中的规范元素名。

description

对成员访问的描述。

#### 示例:

```
/// <permission cref="System.Security.PermissionSet">Everyone can
/// access this method.</permission>
public static void Test() {
    // ...
}
```



### A.2.11 <remark>

此标签用于指定关于类型的附加信息。（使用 <summary>（§A.2.15）来描述类型本身及类型的成员。）

#### 语法

```
<remark>description</remark>
```

其中

*description*

备注的文本。

#### 示例

```
/// <summary>Class Point models a point in a
/// two-dimensional plane.</summary>
/// <remark>Uses polar coordinates</remark>
public class Point
{
    // ...
}
```

### A.2.12 <returns>

此标签用于描述方法的返回值。

#### 语法

```
<returns>description</returns>
```

其中

*description*

返回值的描述。

#### 示例

```
/// <summary>Report a point's location as a string.</summary>
/// <returns>A string representing a point's location, in the form (x,y),
/// without any leading, trailing, or embedded whitespace.</returns>
public override string ToString() {
    return "(" + X + "," + Y + ")";
}
```

### A.2.13 <see>

此标签允许在文本中指定链接。使用 <seealso>（§A.2.14）来指示将出现在“另请参阅”部分中的文本。

#### 语法

```
<see cref="member"/>
```

其中

`cref="member"`

成员的名称。文档生成器会检查给定的代码元素是否存在，并将 member 更改为生成的文档文件中的元素名称。

#### 示例

```
/// <summary>This method changes the point's location to
/// the given coordinates.</summary>
/// <see cref="Translate"/>
public void Move(int x, int y) {
    X = x;
    Y = y;
}
/// <summary>This method changes the point's location by
/// the given x- and y-offsets.
/// </summary>
/// <seealso cref="Move"/>
public void Translate(int x, int y) {
    X += x;
    Y += y;
}
```

### A.2.14 <seealso>

此标签允许为“另请参阅”部分生成条目。使用 <see>（§A.2.13）来指定文本中的链接。

#### 语法

```
<seealso cref="member"/>
```

其中

`cref="member"`

成员的名称。文档生成器会检查给定的代码元素是否存在，并将 member 更改为生成的文档文件中的元素名称。

#### 示例

```
/// <summary>This method determines whether two points have the same
/// location.</summary>
/// <seealso cref="operator=="/>
/// <seealso cref="operator=="/>
public override bool Equals(object o) {
    // ...
}
```

### A.2.15 <summary>

此标签可用于描述类型或类型的成员。使用 <remark>（§A.2.11）来描述类型本身。

#### 语法

```
<summary>description</summary>
```

其中

描述

类型或成员的摘要。

#### 示例

```
/// <summary>This constructor initializes the new point to (0,0).</summary>
public Point() : this(0,0) {
}
```

### A.2.16 <value>

此标签允许描述属性。

#### 语法

```
<value>property description</value>
```

其中

属性描述

属性的描述。

#### 示例

```
/// <value>Property <c>X</c> represents the point's x-coordinate.</value>
public int X
{
    get { return x; }
    set { x = value; }
}
```

### A.2.17 <typeparam>

此标签用于描述类、结构体、接口、委托或方法的泛型类型参数。

#### 语法

```
<typeparam name="name">description</typeparam>
```

其中

- name

类型参数的名称。

- description

类型参数的描述。

#### 示例

```
/// <summary>A generic list class.</summary>
/// <typeparam name="T">The type stored by the list.</typeparam>
public class MyList<T> {
    ...
}
```

### A.2.18 <typeparamref>

此标签用于指示一个词是类型参数。文档文件可以进行处理，以某种独特的方式格式化此类型参数。

#### 语法

```
<typeparamref name="name"/>
```

其中

- name

类型参数的名称。

#### 示例

```
/// <summary>This method fetches data and returns a
/// list of <typeparamref name="T" />.</summary>
/// <param name="query">query to execute.</param>
public List<T> FetchData<T>(string query) {
    ...
}
```

## A.3 处理文档文件

文档生成器为源代码中带有文档注释的每个元素生成一个 ID 字符串。此 ID 字符串唯一标识源元素。文档查看器可以使用 ID 字符串来识别文档所适用的相应元数据或反射项。

文档文件不是源代码的层次结构表示；相反，它是一个带有每个元素生成的 ID 字符串的平面列表。

### A.3.1 ID 字符串格式

文档生成器在生成 ID 字符串时遵循以下规则：

- 字符串中不放置空白字符。
- 字符串的第一部分通过一个后跟冒号的单个字符来标识正在记录的成员类型。下表列出了定义的成员类型。

| 字符 | 说明 |
|---|---|
| E | 事件 |
| F | 字段 |
| M | 方法（包括构造函数、析构函数和运算符） |
| N | 命名空间 |
| P | 属性（包括索引器） |
| T | 类型（例如类、委托、枚举、接口和结构体） |
| ! | 错误字符串；字符串的其余部分提供有关错误的信息。例如，文档生成器为无法解析的链接生成错误信息。 |

- 字符串的第二部分是元素的完全限定名称，从命名空间根开始。元素名称、其封闭类型和命名空间用句号分隔。如果项本身的名称包含句号，则将其替换为 # (U+0023) 字符。（假设没有元素的名称中包含此字符。）
- 对于带有参数的方法和属性，参数列表随其后，并用括号括起来。对于没有参数的方法和属性，则省略括号。参数之间用逗号分隔。每个参数的编码与 CLI 签名相同，如下所示：
- 参数由其文档名称表示，该名称基于其完全限定名称，并按以下方式修改：
- 表示泛型类型的参数后面会追加一个 `` ` `` 字符，后跟类型参数的数量。
- 带有 out 或 ref 修饰符的参数在其类型名称后跟一个 @。按值传递或通过 params 传递的参数没有特殊表示法。
- 数组参数表示为 [ lowerbound : size , ... , lowerbound : size ]，其中逗号的数量是等级减 1，并且如果已知，每个维度的下限和大小以十进制表示。如果未指定下限或大小，则将其省略。如果特定维度的下限和大小均省略，则也会省略 ":"。交错数组按每个级别一个 "[]" 表示。
- 除 void 以外的指针类型参数在其类型名称后使用 * 表示。void 指针使用类型名称 System.Void 表示。
- 引用在类型上定义的泛型类型参数的参数使用 `` ` `` 字符编码，后跟类型参数的从零开始的索引。
- 使用在方法中定义的泛型类型参数的参数使用双反引号 `` `` ``，而不是用于类型的 `` ` ``。
- 引用构造泛型类型的参数使用泛型类型进行编码，后跟 "["，后跟类型参数的逗号分隔列表，后跟 "]"。

### A.3.2 ID 字符串示例

以下示例分别显示 C# 代码片段，以及从每个可带有文档注释的源元素生成的 ID 字符串：

- 类型使用其完全限定名称表示，并附加泛型信息：

```
enum Color { Red, Blue, Green }
namespace Acme
{
    interface IProcess {...}
    struct ValueType {...}
}

class Widget: IProcess
{
    public class NestedClass ({...})
    public interface IMenuItem ({...})
    public delegate void Del(int i);
    public enum Direction { North, South, East, West }
}
class MyList<T>
{
    class Helper<U,V> ({...})
}
```

```
"T:Color"
"T:Acme.IProcess"
"T:Acme.ValueType"
"T:Acme.Widget"
"T:Acme.Widget.NestedClass"
"T:Acme.Widget.IMenuItem"
"T:Acme.Widget.Del"
"T:Acme.Widget.Direction"
"T:Acme.MyList`1"
"T:Acme.MyList`1+Helper`2"
```

- 字段使用其完全限定名称表示：

```
namespace Acme
{
    struct ValueType
    {
        private int total;
    }
    class Widget: IProcess
    {
        public class NestedClass
        {
            private int value;
        }
        private string messages;
        private static Color defaultColor;
        private const double PI = 3.14159;
        protected readonly double monthlyAverage;
        private long[] array1;
        private Widget[,] array2;
        private unsafe int *pCount;
        private unsafe float **ppValues;
    }
}
```




- "F:Acme.ValueType.total"
- "F:Acme.Widget.NestedClass.value"
- "F:Acme.Widget.message"
- "F:Acme.Widget.defaultColor"
- "F:Acme.Widget.PI"
- "F:Acme.Widget.monthlyAverage"
- "F:Acme.Widget.array1"
- "F:Acme.Widget.array2"
- "F:Acme.Widget.count"
- "F:Acme.Widget.pValues"

## 构造函数。

命名空间 Acme

```
class Widget : IProcess
{
    static Widget() {...}
    public Widget() {...}
    public Widget(string s) {...}
}
```

"M:Acme.Widget.#ctor"
"M:Acme.Widget.#ctor"
"M:Acme.Widget.#ctor(System.String)"

## 析构函数。

命名空间 Acme

```
class Widget : IProcess
{
    ~Widget() {...}
}
```

"M:Acme.Widget.Finalize"

## 方法。

命名空间 Acme

```
struct ValueType
{
    public void M(int i) {...}
}
class Widget : IProcess
{
    public class NestedClass
    {
        public void M(int i) {...}
    }
}
```

```
public static void M0() (...)
public void M1(char c, out float f, ref ValueType v) (...)
public void M2(short[] x1, int[,] x2, long[][] x3) (...)
public void M3(long[][] x3, Widget[][] x4) (...)
public unsafe void M4(char *pc, Color **pf) (...)
public unsafe void M5(void *pv, double *[1][1] pd) (...)
public void M6(int i, params object[] args) (...)
}
class MyList<T>
{
    public void Test(T t) { }
}
class UseList
{
    public void Process(MyList<int> list) { }
    public MyList<T> GetValues<T>(T inputValue) { return null; }
}
}
```

"M:Acme.ValueType.M(System.Int32)"
"M:Acme.Widget.NestedClass.M(System.Int32)"
"M:Acme.Widget.M0"
"M:Acme.Widget.M1(System.Char,System.Single@,Acme.ValueType@)"
"M:Acme.Widget.M2(System.Int16[],System.Int32[0..,0..],System.Int64[][])"
"M:Acme.Widget.M3(System.Int64[][],Acme.Widget[0..,0..][0..])"
"M:Acme.Widget.M4(System.Char[],Color***)"
"M:Acme.Widget.M5(System.Void*,System.Double*[0..,0..][])"
"M:Acme.Widget.M6(System.Int32,System.Object[])"
"M:Acme.MyList`1.Test(`0)"
"M:Acme.MyList`1.Test(`0)"
"M:Acme.UseList.Process(Acme.MyList[System.Int32])"
"M:Acme.UseList.GetValues` - `()"

## 属性和索引器。

```
namespace Acme
{
    class Widget: IProcess
    {
        public int Width { get (...) set (...) }
        public int this[int i] { get (...) set (...) }
        public int this[string s, int i] { get (...) set (...) }
    }
}
```

"P:Acme.Widget.Width"
"P:Acme.Widget.Item(System.Int32)"
"P:Acme.Widget.Item(System.String,System.Int32)"

## 事件。

```
namespace Acme
{
    class Widget: IProcess
    {
        public event Del AnEvent;
    }
}
```

"E:Acme.Widget.AnEvent"

- 一元运算符。

```
namespace Acme
{
    class Widget: IProcess
    {
        public static Widget operator+(Widget x) {...}
    }
}
```

"M:Acme.Widget.op_UnaryPlus(Acme.Widget)"

使用的一元运算符函数名称的完整集合如下：op_UnaryPlus, op_UnaryNegation, op_LogicalNot, op_OnesComplement, op_Increment, op_Decrement, op_True, 和 op_False。

- 二元运算符。

```
namespace Acme
{
    class Widget: IProcess
    {
        public static Widget operator+(Widget x1, Widget x2) {...}
    }
}
```

"M:Acme.Widget.op_Addition(Acme.Widget,Acme.Widget)"

使用的二元运算符函数名称的完整集合如下：op_Addition, op_Subtraction, op_Multiply, op_Division, op_Modulus, op_BitwiseAnd, op_BitwiseOr, op_ExclusiveOr, op_LeftShift, op_RightShift, op_Equality, op_Inequality, op_LessThan, op_LessThanOrEqual, op_GreaterThan, 和 op_GreaterThanOrEqual。

- 转换运算符后跟一个“~”和返回类型。

```
namespace Acme
{
    class Widget: IProcess
    {
        public static explicit operator int(Widget x) (...)
        public static implicit operator long(Widget x) (...)
    }
}
```

"M:Acme.Widget.op_Explicit(Acme.Widget)->System.Int32"
"M:Acme.Widget.op_Implicit(Acme.Widget)->System.Int64"

## A.4 示例

### A.4.1 C# 源代码

以下示例显示 Point 类的源代码：

```
namespace Graphics
{
    /// <summary>Class <c>Point</c> models a point in a two-dimensional plane.
    /// </summary>
    public class Point
    {
        // <summary>Instance variable <c>x</c> represents the point's
        // x-coordinate.</summary>
        private int x;
        // <summary>Instance variable <c>y</c> represents the point's
        // y-coordinate.</summary>
        private int y;
        // <value>Property <c>X</c> represents the point's x-coordinate.</value>
        public int X
        {
            get { return x; }
            set { x = value; }
        }
        // <value>Property <c>Y</c> represents the point's y-coordinate.</value>
        public int Y
        {
            get { return y; }
            set { y = value; }
        }
        // <summary>This constructor initializes the new point to
        // (0,0).</summary>
        public Point() : this(0, 0) { }
        // <summary>This constructor initializes the new point to
        // (<paramref name="x"/>,<paramref name="y"/>).</summary>
        // <param name="x">is the new point's x-coordinate.</param>
        // <param name="y">is the new point's y-coordinate.</param>
        public Point(int x, int y)
        {
            X = x;
            Y = y;
        }
        // <summary>This method changes the point's location to
        // the given coordinates.</summary>
        // <param name="x">is the new x-coordinate.</param>
        // <param name="y">is the new y-coordinate.</param>
        // <see cref="Translate"/>
        public void Move(int x, int y)
        {
            X = x;
            Y = y;
        }
    }
}
```

```
/// <summary>This method changes the point's location by
/// the given x- and y-offsets.
/// <example>For example:
/// <code>
/// Point p = new Point(3,5);
/// p.Translate(-1,3);
/// </code>
/// results in <c>p</c>'s having the value (2,8).
/// </example>
/// <summary>
/// <param name="x">is the relative x-offset.</param>
/// <param name="y">is the relative y-offset.</param>
/// <see cref="Move"/>
public void Translate(int xor, int yor)
{
    X += xor;
    Y += yor;
}
/// <summary>This method determines whether two points have the same
/// location.</summary>
/// <param name="o">is the object to be compared to the current object.
/// <returns>True if the points have the same location and they have
/// the exact same type; otherwise, false.</returns>
/// <seealso cref="operator=="/>
/// <seealso cref="operator!="/>
public override bool Equals(object o)
{
    if (o == null)
    {
        return false;
    }
    if (this == o)
    {
        return true;
    }
    if (GetType() == o.GetType())
    {
        Point p = (Point)o;
        return (X == p.X) && (Y == p.Y);
    }
    return false;
}
/// <summary>Report a point's location as a string.</summary>
/// <returns>A string representing a point's location, in the form (x,y),
/// without any leading, trailing, or embedded whitespace.</returns>
// public override string ToString()
// {
//     return "(" + X + "," + Y + ")";
// }
/// <summary>This operator determines whether two points have the same
/// location.</summary>
/// <param name="p1">is the first point to be compared.</param>
```

```
/// <param name="p2">is the second point to be compared.</param>
/// <returns>True if the points have the same location and they have
/// the exact same type; otherwise, false.</returns>
/// <seealso cref="Equals"/>
/// <seealso cref="operator=="/>
public static bool operator ==(Point p1, Point p2)
{
    if ((object)p1 == null || (object)p2 == null)
    {
        return false;
    }

    if (p1.GetType() == p2.GetType())
    {
        return (p1.X == p2.X) && (p1.Y == p2.Y);
    }

    return false;
}
// <summary>This operator determines whether two points have the same
// location.</summary>
// <param name="p1">is the first point to be compared.</param>
// <param name="p2">is the second point to be compared.</param>
// <returns>True if the points do not have the same location and the
// exact same type; otherwise, false.</returns>
// <seealso cref="Equals"/>
// <seealso cref="operator=="/>
public static bool operator !=(Point p1, Point p2)
{
    return !(p1 == p2);
}
// <summary>This is the entry point of the Point class testing
// program.
// <para>This program tests each method and operator, and
// is intended to be run after any nontrivial maintenance has
// been performed on the Point class.</para></summary>
public static void Main()
{
    // Class test code goes here
}
}
```

### A.4.2 生成的 XML

以下是文档生成器在给出上面显示的 Point 类源代码时生成的输出：

```
<?xml version="1.0"?>
<doc>
<assembly>
<name>Point</name>
</assembly>
```


```xml
<members>
<member name="T:Graphics.Point">
<summary>
Class <c>Point</c> models a point in a two-dimensional
plane.
</summary>
<member name="F:Graphics.Point.x">
<summary>
Instance variable <c>x</c> represents the point's
x-coordinate.
</summary>
<member name="F:Graphics.Point.y">
<summary>
Instance variable <c>y</c> represents the point's
y-coordinate.
</summary>
<member name="M:Graphics.Point.#ctor">
<summary>
This constructor initializes the new point to
(0,0).
</summary>
<member name="M:Graphics.Point.#ctor(System.Int32,System.Int32)">
<summary>
This constructor initializes the new point to
(<paramref name="x"/>,<paramref name="y"/>).
</summary>
<param>
<c>x</c> is the new point's x-coordinate.
</param>
<param>
<c>y</c> is the new point's y-coordinate.
</param>
<member name="M:Graphics.Point.Move(System.Int32,System.Int32)">
<summary>
This method changes the point's location to
the given coordinates.
</summary>
<param>
<c>x</c> is the new x-coordinate.
</param>
<param>
<c>y</c> is the new y-coordinate.
</param>
<see cref="M:Graphics.Point.Translate(System.Int32,System.Int32)"/>
</member>
<member name="M:Graphics.Point.Translate(System.Int32,System.Int32)">
<summary>
This method changes the point's location by
the given x- and y-offsets.
</summary>
<example>
For example:
<code>
Point p = new Point(3,5);
p.Translate(-1,3);
</code>
<c>p</c> now has the value (2,8).
</example>
<param>
<paramref name="x"/> is the relative x-offset.
</param>
<param>
<paramref name="y"/> is the relative y-offset.
</param>
<see cref="M:Graphics.Point.Move(System.Int32,System.Int32)"/>
</member>
<member name="M:Graphics.Point.Equals(System.Object)">
<summary>
This method determines whether two points have the same
location.
</summary>
<param>
<paramref name="obj"/> is the object to be compared to the current
object.
</param>
<returns>
True if the points have the same location and they have
the exact same type; otherwise, false.
</returns>
<see cref="M:Graphics.Point.op_Equality(Graphics.Point,Graphics.Point)"/>
<seealso cref="M:Graphics.Point.op_Inequality(Graphics.Point,Graphics.Point)"/>
</member>
<member name="M:Graphics.Point.ToString">
<summary>Reports a point's location as a string.</summary>
<returns>
A string representing a point's location, in the form
{X=<i>x</i>, Y=<i>y</i>}, without any leading, trailing, or embedded
whitespace.
</returns>
</member>
<member name="M:Graphics.Point.op_Equality(Graphics.Point,Graphics.Point)">
<summary>
This operator determines whether two points have the
same
location.
</summary>
<param>
<c>p1</c> is the first point to be compared.
</param>
<param>
<c>p2</c> is the second point to be compared.
</param>
<returns>
True if the points have the same location and they have
the exact same type; otherwise, false.
</returns>
<seealso cref="M:Graphics.Point.Equals(System.Object)"/>
<seealso cref="M:Graphics.Point.op_Inequality(Graphics.Point,Graphics.Point)"/>
</member>
<member name="M:Graphics.Point.op_Inequality(Graphics.Point,Graphics.Point)">
<summary>
This operator determines whether two points have the
same
location.
</summary>
<param>
<c>p1</c> is the first point to be compared.
</param>
<param>
<c>p2</c> is the second point to be compared.
</param>
<returns>
True if the points do not have the same location and
the
exact same type; otherwise, false.
</returns>
<seealso cref="M:Graphics.Point.Equals(System.Object)"/>
<seealso cref="M:Graphics.Point.op_Equality(Graphics.Point,Graphics.Point)"/>
</member>
<member name="M:Graphics.Point.Main">
<summary>
This is the entry point of the Point class testing
param.
This program tests each method and operator, and
is intended to be run after any nontrivial maintenance has
been performed on the Point class.
</summary>
</member>
<member name="P:Graphics.Point.X">
<value>
Property <c>X</c> represents the point's
x-coordinate.
</value>
</member>
<member name="P:Graphics.Point.Y">
<value>
Property <c>Y</c> represents the point's
y-coordinate.
</value>
</member>
</members>
</doc>
```

本附录包含主文档中出现的词法和语法语法的摘要，以及不安全代码的语法扩展。语法产生式在此处的出现顺序与它们在主文档中出现的顺序相同。

## B.1 词法语法

```
input:
    input-section_opt

input-section:
    input-section-part
    input-section input-section-part

input-section-part:
    input-elements_opt new-line
    pp-directive

input-elements:
    input-element
    input-elements input-element

input-element:
    whitespace
    comment
    token
```

### B.1.1 行终止符

```
new-line:
    Carriage return character (U+000D)
    Line feed character (U+000A)
    Carriage return character (U+000D) followed by line feed character (U+000A)
    Next line character (U+0085)
    Line separator character (U+2028)
    Paragraph separator character (U+2029)
```

### B.1.2 注释

```
comment:
single-line-comment
delimited-comment
```

```
single-line-comment:// input-characters_opt
```

```
input-characters:
input-character
input-characters input-character
```

```
input-character:
Any Unicode character except a new-line-character
```

```
new-line-character:
Carriage return character (U+000D)
Line feed character (U+000A)
Next line character (U+0085)
Line separator character (U+2028)
Paragraph separator character (U+2029)
```

```
delimited-comment:
/* delimited-comment-text_opt asterisks */
```

```
delimited-comment-text:
delimited-comment-section
delimited-comment-text delimited-comment-section
```

```
delimited-comment-section:
/
asterisks_opt not-slash-or-asterisk
```

```
asterisks:
*
asterisks *
```

```
not-slash-or-asterisk:
Any Unicode character except / or *
```

### B.1.3 空白字符

whitespace:
任何具有 Unicode 类 Zs 的字符
水平制表符字符 (U+0009)
垂直制表符字符 (U+000B)
换页符字符 (U+000C)

### B.1.4 标记

token:
标识符
关键字
整数文本
实数文本
字符文本
字符串文本
运算符或标点符号

### B.1.5 Unicode 字符转义序列

```
unicode-escape-sequence:
\u hex-digit hex-digit hex-digit hex-digit
\U hex-digit hex-digit hex-digit hex-digit hex-digit hex-digit hex-digit hex-digit
```

### B.1.6 标识符

identifier:
available-identifier
@ identifier-or-keyword
available-identifier:
不是关键字的标识符或关键字
identifier-or-keyword:
identifier-start-character identifier-part-characters_opt
identifier-start-character:
letter-character
_ (下划线字符 U+005F)
identifier-part-characters:
identifier-part-character
identifier-part-characters identifier-part-character

identifier-part-character:
  letter-character
  decimal-digit-character
  connecting-character
  combining-character
  formatting-character

letter-character:
  类为 Lu、Ll、Lt、Lm、Lo 或 Nl 的 Unicode 字符
  表示类为 Lu、Ll、Lt、Lm、Lo 或 Nl 的字符的 Unicode 转义序列

combining-character:
  类为 Mn 或 Mc 的 Unicode 字符
  表示类为 Mn 或 Mc 的字符的 Unicode 转义序列

decimal-digit-character:
  类为 Nd 的 Unicode 字符
  表示类为 Nd 的字符的 Unicode 转义序列

connecting-character:
  类为 Pc 的 Unicode 字符
  表示类为 Pc 的字符的 Unicode 转义序列

formatting-character:
  类为 Cf 的 Unicode 字符
  表示类为 Cf 的字符的 Unicode 转义序列

### B.1.7 关键字

- 关键字：以下之一
- abstract as base bool break
- class case catch char checked
- delegate const continue decimal default
- do double decimal else enum
- event explicit extern false finally
- fixed float for false goto
- if implicit in for foreach interface
- internal is lock int long namespace
- new null object operator out
- override params private protected public
- readonly return return protected sealed
- short sizeof stackalloc static string
- struct switch this throw true
- try typeof uint ulong unchecked
- unsafe ushort using virtual void
- volatile while





## B.1.8 字面量

字面量：
- 布尔字面量
- 整数字面量
- 实数字面量
- 字符字面量
- 字符串字面量
- 空字面量

布尔字面量：
- true
- false

整数字面量：
- 十进制整数字面量
- 十六进制整数字面量

十进制整数字面量：
- 十进制数字 整数类型后缀_opt

十进制数字：
- 十进制数字
- 十进制数字 十进制数字

十进制数字：其中之一
- 0
- 1
- 2
- 3
- 4
- 5
- 6
- 7
- 8
- 9

整数类型后缀：其中之一
- U
- u
- L
- l
- UL
- Lu
- uL
- LU
- lU
- lu

十六进制整数字面量：
- 0x 十六进制数字 整数类型后缀_opt
- 0X 十六进制数字 整数类型后缀_opt

十六进制数字：
- 十六进制数字
- 十六进制数字 十六进制数字

十六进制数字：其中之一
- 0
- 1
- 2
- 3
- 4
- 5
- 6
- 7
- 8
- 9
- A
- B
- C
- D
- E
- F
- a
- b
- c
- d
- e
- f

实数字面量：
- 十进制数字 . 十进制数字 指数部分_opt 实数类型后缀_opt
- . 十进制数字 指数部分_opt 实数类型后缀_opt
- 十进制数字 指数部分 实数类型后缀_opt
- 十进制数字 指数部分 实数类型后缀

指数部分：
- e 符号_opt 十进制数字
- E 符号_opt 十进制数字

符号：其中之一
- +
- -

实数类型后缀：其中之一
- F
- f
- D
- d
- M
- m

字符字面量：
- ' 字符 '

字符：
- 单字符
- 简单转义序列
- 十六进制转义序列
- Unicode 转义序列

单字符：
- 除 ' (U+0027), \ (U+005C) 和换行符外的任何字符

简单转义序列：其中之一
- \'
- \\
- \"
- \?
- \a
- \b
- \f
- \n
- \r
- \t
- \v

十六进制转义序列：
- \x 十六进制数字_opt 十六进制数字_opt 十六进制数字_opt 十六进制数字_opt

字符串字面量：
- 普通字符串字面量
- 逐字字符串字面量

普通字符串字面量：
- " 普通字符串字面量字符_opt "

普通字符串字面量字符：
- 普通字符串字面量字符
- 普通字符串字面量字符 普通字符串字面量字符

普通字符串字面量字符：
- 单普通字符串字面量字符
- 简单转义序列
- 十六进制转义序列
- Unicode 转义序列

单普通字符串字面量字符：
- 除 " (U+0022), \ (U+005C) 和换行符外的任何字符

逐字字符串字面量：
- @ " 逐字字符串字面量字符_opt "

逐字字符串字面量字符：
- 逐字字符串字面量字符
- 逐字字符串字面量字符 逐字字符串字面量字符

逐字字符串字面量字符：
- 单逐字字符串字面量字符
- 引号转义序列

单逐字字符串字面量字符：
- 除 " 外的任何字符

引号转义序列：
- ""

空字面量：
- null

## B.1.9 运算符和标点符号

运算符或标点符号：其中之一
- { }
- [ ]
- ( )
- .
- ,
- :
- ;
- +
- -
- *
- /
- %
- &
- |
- ^
- !
- ~
- =
- ==
- !=
- <=
- >=
- <<
- >>
- &&
- ||
- &=
- |=
- ^=
- +=
- -=
- *=
- /=
- %=

右移：
- >>

右移赋值：
- >>=

## B.1.10 预处理指令

预处理指令：
- 预处理声明
- 预处理条件
- 预处理行
- 预处理诊断
- 预处理区域
- 预处理 pragma

条件符号：
- 除 true 或 false 外的任何标识符或关键字

预处理表达式：
- 空白_opt 预处理或表达式 空白_opt

预处理或表达式：
- 预处理与表达式
- 预处理或表达式 空白_opt || 空白_opt 预处理与表达式

预处理与表达式：
- 预处理相等表达式
- 预处理与表达式 空白_opt && 空白_opt 预处理相等表达式

预处理相等表达式：
- 预处理一元表达式
- 预处理相等表达式 空白_opt == 空白_opt 预处理一元表达式
- 预处理相等表达式 空白_opt != 空白_opt 预处理一元表达式

预处理一元表达式：
- 预处理主表达式
- ! 空白_opt 预处理一元表达式

预处理主表达式：
- true
- false
- 条件符号
- ( 空白_opt 预处理表达式 空白_opt )

预处理声明：
- 空白_opt # 空白_opt define 空白_opt 条件符号 预处理新行
- 空白_opt # 空白_opt undef 空白_opt 条件符号 预处理新行

预处理新行：
- 空白_opt 单行注释_opt 新行

预处理条件：
- 预处理 if 节 预处理 elif 节_opt 预处理 else 节_opt 预处理 endif

预处理 if 节：
- 空白_opt # 空白_opt if 空白 预处理表达式 预处理新行
- 条件节_opt

预处理 elif 节：
- 预处理 elif 节
- 预处理 elif 节 预处理 elif 节

预处理 elif 节：
- 空白_opt # 空白_opt elif 空白 预处理表达式 预处理新行
- 条件节_opt

预处理 else 节：
- 空白_opt # 空白_opt else 预处理新行 条件节_opt

预处理 endif：
- 空白_opt # 空白_opt endif 预处理新行

条件节：
- 输入节
- 跳过节

跳过节：
- 跳过节部分
- 跳过节 跳过节部分

跳过节部分：
- 跳过字符_opt 新行
- 预处理指令

跳过字符：
- 空白_opt 非井号 输入字符_opt

非井号：
- 除 # 外的任何输入字符

预处理诊断：
- 空白_opt # 空白_opt error 预处理消息
- 空白_opt # 空白_opt warning 预处理消息

预处理消息：
- 新行
- 空白 输入字符_opt 新行

预处理区域：
- 预处理开始区域 条件节_opt 预处理结束区域

预处理开始区域：
- 空白_opt # 空白_opt region 预处理消息

预处理结束区域：
- 空白_opt # 空白_opt endregion 预处理消息

预处理行：
- 空白_opt # 空白_opt line 空白 行指示器 预处理新行

行指示器：
- 十进制数字 空白_opt 文件名
- 十进制数字
- default
- hidden

文件名：
- " 文件名字符 "

文件名字符：
- 文件名字符
- 文件名字符 文件名字符

文件名字符：
- 除 " 外的任何输入字符

预处理 pragma：
- 空白_opt # 空白_opt pragma 空白 pragma 主体 预处理新行

pragma 主体：
- pragma 警告主体

pragma 警告主体：
- warning 空白 警告操作
- warning 空白 警告操作 空白 警告列表

警告操作：
- disable
- restore

警告列表：
- 十进制数字
- 警告列表 空白_opt , 空白_opt 十进制数字

## B.2 语法语法

### B.2.1 基本概念

命名空间名称：
- 命名空间或类型名称

类型名称：
- 命名空间或类型名称

命名空间或类型名称：
- 标识符 类型参数列表_opt
- 命名空间或类型名称 . 标识符 类型参数列表_opt
- 限定别名成员

### B.2.2 类型

类型：
- 值类型
- 引用类型
- 类型参数

值类型：
- 结构类型
- 枚举类型

结构类型：
- 类型名称：
  - 简单类型
  - 可空类型

简单类型：
- 数值类型
- bool

数值类型：
- 整数类型
- 浮点类型
- decimal

整数类型：
- sbyte
- byte
- short
- ushort
- int
- uint
- long
- ulong
- char

浮点类型：
- float
- double

可空类型：
- 非空值类型 ?

非空值类型：
- 类型

枚举类型：
- 类型名称

引用类型：
- 类类型
- 接口类型
- 数组类型
- 委托类型

类类型：
- 类型名称
- object
- dynamic
- string

接口类型：
- 类型名称

数组类型：
- 非数组类型 秩说明符

非数组类型：
- 类型

秩说明符：
- 秩说明符
- 秩说明符 秩说明符

秩说明符：
- [ 维度分隔符_opt ]

维度分隔符：
- ,
- 维度分隔符 ,

委托类型：
- 类型名称

类型参数列表：
- < 类型参数 >

类型参数：
- 类型参数
- 类型参数 , 类型参数

类型参数：
- 类型

类型参数：
- 标识符

### B.2.3 变量

变量引用：
- 表达式

### B.2.4 表达式

参数列表：
- 参数
- 参数列表 , 参数

参数：
- 参数名称_opt 参数值

参数名称：
- 标识符 :

参数值：
- 表达式
- ref 变量引用
- out 变量引用

主表达式：
- 非数组创建主表达式
- 数组创建表达式

非数组创建主表达式：
- 字面量
- 简单名称
- 带括号的表达式
- 成员访问
- 调用表达式
- 元素访问
- this 访问
- base 访问
- 后置递增表达式
- 后置递减表达式
- 对象创建表达式
- 委托创建表达式
- 匿名对象创建表达式
- typeof 表达式
- checked 表达式
- unchecked 表达式
- 默认值表达式
- 匿名方法表达式

简单名称：
- 标识符 类型参数列表_opt

带括号的表达式：
- ( 表达式 )





### 成员访问
primary-expression . identifier type-argument-list_opt
predefined-type . identifier type-argument-list_opt
qualified-alias-member . identifier type-argument-list_opt

### 预定义类型：以下之一
bool byte char decimal double float int long
object sbyte short string uint ulong ushort

### 调用表达式
primary-expression ( argument-list_opt )

### 元素访问
primary-no-array-creation-expression [ argument-list ]

### this 访问
this

### 基类访问
base . identifier
base [ argument-list ]

### 后置递增表达式
primary-expression ++

### 后置递减表达式
primary-expression --

### 对象创建表达式
new type ( argument-list_opt ) object-or-collection-initializer_opt
new type object-or-collection-initializer

### 对象或集合初始化器
object-initializer
collection-initializer

### 对象初始化器
{ member-initializer-list_opt }
{ member-initializer-list , }

### 成员初始化器列表
member-initializer
member-initializer-list , member-initializer

### 成员初始化器
identifier = initializer-value

### 初始化器值
expression
object-or-collection-initializer

### 集合初始化器
{ element-initializer-list }
{ element-initializer-list , }

### 元素初始化器列表
element-initializer
element-initializer-list , element-initializer

### 元素初始化器
non-assignment-expression
{ expression-list }

### 表达式列表
expression
expression-list , expression

### 数组创建表达式
new non-array-type [ expression-list ] rank-specifiers_opt array-initializer_opt
new array-type array-initializer
new rank-specifier array-initializer

### 委托创建表达式
new delegate-type ( expression )

### 匿名对象创建表达式
new anonymous-object-initializer

### 匿名对象初始化器
{ member-declarator-list_opt }
{ member-declarator-list , }

### 成员声明符列表
member-declarator
member-declarator-list , member-declarator

### 成员声明符
simple-name
member-access
base-access
identifier = expression

### typeof 表达式
typeof ( type )
typeof ( unbound-type-name )
typeof ( void )

### 非绑定类型名
identifier generic-dimension-specifier_opt
identifier :: identifier generic-dimension-specifier_opt
unbound-type-name . identifier generic-dimension-specifier_opt

### 泛型维度说明符
< commas_opt >

### 逗号
,
commas ,

### checked 表达式
checked ( expression )

### unchecked 表达式
unchecked ( expression )

### 默认值表达式
default ( type )

### 一元表达式
primary-expression
+ unary-expression
- unary-expression
! unary-expression
~ unary-expression
pre-increment-expression
pre-decrement-expression
cast-expression

### 前置递增表达式
++ unary-expression

### 前置递减表达式
-- unary-expression

### 强制转换表达式
( type ) unary-expression

### 乘法表达式
unary-expression
multiplicative-expression * unary-expression
multiplicative-expression / unary-expression
multiplicative-expression % unary-expression

### 加法表达式
multiplicative-expression
additive-expression + multiplicative-expression
additive-expression - multiplicative-expression

### 移位表达式
additive-expression
shift-expression << additive-expression
shift-expression >> additive-expression

### 关系表达式
shift-expression
relational-expression < shift-expression
relational-expression > shift-expression
relational-expression <= shift-expression
relational-expression >= shift-expression
relational-expression is type
relational-expression as type

### 相等表达式
relational-expression
equality-expression == relational-expression
equality-expression != relational-expression

### AND 表达式
equality-expression
and-expression & equality-expression

### 异或表达式
and-expression
exclusive-or-expression ^ and-expression

### 包含或表达式
exclusive-or-expression
inclusive-or-expression | exclusive-or-expression

### 条件 AND 表达式
inclusive-or-expression
conditional-and-expression && inclusive-or-expression

### 条件 OR 表达式
conditional-and-expression
conditional-or-expression || conditional-and-expression

### 空合并表达式
conditional-or-expression
conditional-or-expression ?? null-coalescing-expression

### 条件表达式
null-coalescing-expression
null-coalescing-expression ? expression : expression

### Lambda 表达式
anonymous-function-signature => anonymous-function-body

### 匿名方法表达式
delegate explicit-anonymous-function-signature_opt block

### 匿名函数签名
explicit-anonymous-function-signature
implicit-anonymous-function-signature

### 显式匿名函数签名
( explicit-anonymous-function-parameter-list_opt )

### 显式匿名函数参数列表
explicit-anonymous-function-parameter
explicit-anonymous-function-parameter-list , explicit-anonymous-function-parameter

### 显式匿名函数参数
anonymous-function-parameter-modifier_opt type identifier

### 匿名函数参数修饰符
ref
out

### 隐式匿名函数签名
( implicit-anonymous-function-parameter-list_opt )
implicit-anonymous-function-parameter

### 隐式匿名函数参数列表
implicit-anonymous-function-parameter
implicit-anonymous-function-parameter-list ,
implicit-anonymous-function-parameter

### 隐式匿名函数参数
identifier

### 匿名函数体
expression
block

### 查询表达式
from-clause query-body

### from 子句
from type_opt identifier in expression

### 查询主体
query-body-clauses_opt select-or-group-clause query-continuation_opt

### 查询主体子句列表
query-body-clause
query-body-clauses query-body-clause

### 查询主体子句
from-clause
let-clause
where-clause
join-clause
join-into-clause
orderby-clause

### let 子句
let identifier = expression

### where 子句
where boolean-expression

### join 子句
join type_opt identifier in expression on expression equals expression

### join into 子句
join type_opt identifier in expression on expression equals expression
into identifier

### orderby 子句
orderby orderings

### 排序项
ordering
orderings , ordering

### 排序
expression ordering-direction_opt

### 排序方向
ascending
descending

### select 或 group 子句
select-clause
group-clause

### select 子句
select expression

### group 子句
group expression by expression

### 查询延续
into identifier query-body

### 赋值
unary-expression assignment-operator expression

### 赋值运算符
=
+=
-=
*=
/=
%=
&=
|=
^=
<<=
>>=

- 表达式：
  - 非赋值表达式
  - 赋值

- 非赋值表达式：
  - 条件表达式
  - Lambda 表达式
  - 查询表达式

- 常量表达式：
  - 表达式

- 布尔表达式：
  - 表达式

## B.2.5 语句

- 语句：
  - 标记语句
  - 声明语句
  - 嵌入语句

- 嵌入语句：
  - 块
  - 空语句
  - 表达式语句
  - 选择语句
  - 迭代语句
  - 跳转语句
  - try 语句
  - checked 语句
  - unchecked 语句
  - lock 语句
  - using 语句
  - yield 语句

- 块：
  - { statement-list_opt }

- 语句列表：
  - 语句
  - 语句列表 语句

### 空语句
;

### 标记语句
identifier : statement

### 声明语句
local-variable-declaration;
local-constant-declaration;

### 局部变量声明
local-variable-type local-variable-declarators

### 局部变量类型
type
var

### 局部变量声明符列表
local-variable-declarator
local-variable-declarators , local-variable-declarator

### 局部变量声明符
identifier
identifier = local-variable-initializer

### 局部变量初始化器
expression
array-initializer

### 局部常量声明
const type constant-declarators

### 常量声明符列表
constant-declarator
constant-declarators , constant-declarator

### 常量声明符
identifier = constant-expression

### 表达式语句
statement-expression;


语句表达式:
  调用表达式
  对象创建表达式
  赋值
  后置自增表达式
  后置自减表达式
  前置自增表达式
  前置自减表达式

选择语句:
  if 语句
  switch 语句

if 语句:
  if ( 布尔表达式 ) 嵌入语句
  if ( 布尔表达式 ) 嵌入语句 else 嵌入语句

switch 语句:
  switch ( 表达式 ) switch 块

switch 块:
  { switch 节_opt }

switch 节集:
  switch 节
  switch 节集 switch 节

switch 节:
  switch 标签 语句列表

switch 标签集:
  switch 标签
  switch 标签集 switch 标签

switch 标签:
  case 常量表达式 :
  default :

迭代语句:
  while 语句
  do 语句
  for 语句
  foreach 语句

while 语句:
  while ( 布尔表达式 ) 嵌入语句

do 语句:
  do 嵌入语句 while ( 布尔表达式 ) ;

for 语句:
  for ( for 初始化器_opt ; for 条件_opt ; for 迭代器_opt ) 嵌入语句

for 初始化器:
  局部变量声明
  语句表达式列表

for 条件:
  布尔表达式

for 迭代器:
  语句表达式列表

语句表达式列表:
  语句表达式
  语句表达式列表 , 语句表达式

foreach 语句:
  foreach ( 局部变量类型 标识符 in 表达式 ) 嵌入语句

跳转语句:
  break 语句
  continue 语句
  goto 语句
  return 语句
  throw 语句

break 语句:
  break ;

continue 语句:
  continue ;

goto 语句:
  goto 标识符 ;
  goto case 常量表达式 ;
  goto default ;

return 语句:
  return 表达式_opt ;

throw 语句:
  throw 表达式_opt ;

try 语句:
  try 块 catch 子句集
  try 块 finally 子句
  try 块 catch 子句集 finally 子句

catch 子句集:
  特定 catch 子句集 常规 catch 子句_opt
  特定 catch 子句集_opt 常规 catch 子句

特定 catch 子句集:
  特定 catch 子句
  特定 catch 子句集 特定 catch 子句

特定 catch 子句:
  catch ( 类类型 标识符_opt ) 块

常规 catch 子句:
  catch 块

finally 子句:
  finally 块

checked 语句:
  checked 块

unchecked 语句:
  unchecked 块

lock 语句:
  lock ( 表达式 ) 嵌入语句

using 语句:
  using ( 资源获取 ) 嵌入语句

资源获取:
  局部变量声明
  表达式

## B.2.6 命名空间

编译单元:
  extern 别名指令_opt using 指令_opt 全局特性_opt
  命名空间成员声明_opt

命名空间声明:
  命名空间 限定标识符 命名空间主体

限定标识符:
  标识符
  限定标识符 . 标识符

命名空间主体:
  { extern 别名指令_opt using 指令_opt 命名空间成员声明_opt }

extern 别名指令集:
  extern 别名指令
  extern 别名指令集 extern 别名指令

extern 别名指令:
  extern alias 标识符 ;

using 指令集:
  using 指令
  using 指令集 using 指令

using 指令:
  using 别名指令
  using 命名空间指令

using 别名指令:
  using 标识符 = 命名空间或类型名 ;

using 命名空间指令:
  using 命名空间名 ;

命名空间成员声明集:
  命名空间成员声明
  命名空间成员声明集 命名空间成员声明

命名空间成员声明:
  命名空间声明
  类型声明

类型声明:
  类声明
  结构声明
  接口声明
  枚举声明
  委托声明

限定别名成员:
  标识符 :: 标识符 类型参数列表_opt

## B.2.7 类

类声明:
  特性_opt 类修饰符_opt partial_opt class 标识符 类型参数列表_opt
  类基_opt 类型参数约束子句集_opt 类主体

类修饰符集:
  类修饰符
  类修饰符集 类修饰符

类修饰符:
  new
  public
  protected
  internal
  private
  abstract
  sealed
  static

类型参数列表:
  < 类型参数 >

类型参数:
  特性_opt 类型参数
  类型参数 , 特性_opt 类型参数

类型参数:
  标识符

类基:
  : 类类型
  : 接口类型列表
  : 类类型 , 接口类型列表

接口类型列表:
  接口类型
  接口类型列表 , 接口类型

类型参数约束子句集:
  类型参数约束子句
  类型参数约束子句集 类型参数约束子句

类型参数约束子句:
  where 类型参数 : 类型参数约束

类型参数约束:
  主约束
  次要约束
  构造函数约束
  主约束 , 次要约束
  主约束 , 构造函数约束
  次要约束 , 构造函数约束
  主约束 , 次要约束 , 构造函数约束

主约束:
  类类型
  class
  struct

次要约束:
  接口类型
  类型参数
  次要约束 , 接口类型
  次要约束 , 类型参数

构造函数约束:
  new ( )

类主体:
  { 类成员声明_opt }

类成员声明集:
  类成员声明
  类成员声明集 类成员声明

类成员声明:
  常量声明
  字段声明
  方法声明
  属性声明
  事件声明
  索引器声明
  运算符声明
  构造函数声明
  析构函数声明
  静态构造函数声明
  类型声明

常量声明:
  特性_opt 常量修饰符_opt const 类型 常量声明符 ;

常量修饰符集:
  常量修饰符
  常量修饰符集 常量修饰符

常量修饰符:
  new
  public
  protected
  internal
  private

常量声明符集:
  常量声明符
  常量声明符集 , 常量声明符

常量声明符:
  标识符 = 常量表达式

字段声明:
  特性_opt 字段修饰符_opt 类型 变量声明符 ;

字段修饰符集:
  字段修饰符
  字段修饰符集 字段修饰符

字段修饰符:
  new
  public
  protected
  internal
  private
  static
  readonly
  volatile

变量声明符集:
  变量声明符
  变量声明符集 , 变量声明符

变量声明符:
  标识符
  标识符 = 变量初始化器

变量初始化器:
  表达式
  数组初始化器

方法声明:
  方法头 方法体

方法头:
  特性_opt 方法修饰符_opt partial_opt 返回类型 成员名
  类型参数列表_opt
  ( 形式参数列表_opt ) 类型参数约束子句集_opt

方法修饰符集:
  方法修饰符
  方法修饰符集 方法修饰符

方法修饰符:
  new
  public
  protected
  internal
  private
  static
  virtual
  sealed
  override
  abstract
  extern

返回类型:
  类型
  void

成员名:
  标识符
  接口类型 . 标识符

方法体:
  块
  ;

形式参数列表:
  固定参数
  固定参数 , 参数数组
  参数数组

固定参数:
  固定参数
  固定参数 , 固定参数

固定参数:
  特性_opt 参数修饰符_opt 类型 标识符 默认参数_opt

默认参数:
  = 表达式

参数修饰符:
  ref
  out
  this

参数数组:
  特性_opt params 数组类型 标识符

属性声明:
  特性_opt 属性修饰符_opt 类型 成员名 { 访问器声明 }

属性修饰符集:
  属性修饰符
  属性修饰符集 属性修饰符

属性修饰符:
  new
  public
  protected
  internal
  private
  static
  virtual
  sealed
  override
  abstract
  extern

成员名:
  标识符
  接口类型 . 标识符

访问器声明:
  get 访问器声明 set 访问器声明_opt
  set 访问器声明 get 访问器声明_opt

get 访问器声明:
  特性_opt 访问器修饰符_opt get 访问器主体

set 访问器声明:
  特性_opt 访问器修饰符_opt set 访问器主体


```text
accessor-modifier:
    protected
    internal
    private
    protected internal
    internal protected

accessor-body:
    block
    ;

event-declaration:
    attributes_opt event-modifiers_opt event type variable-declarators ;
    attributes_opt event-modifiers_opt event type member-name
    { event-accessor-declarations }

event-modifiers:
    event-modifier
    event-modifiers event-modifier

event-modifier:
    new
    public
    protected
    internal
    private
    static
    virtual
    sealed
    override
    abstract
    extern

event-accessor-declarations:
    add-accessor-declaration remove-accessor-declaration
    remove-accessor-declaration add-accessor-declaration

add-accessor-declaration:
    attributes_opt add block

remove-accessor-declaration:
    attributes_opt remove block

indexer-declaration:
    attributes_opt indexer-modifiers_opt indexer-declarator { accessor-declarations }

indexer-modifiers:
    indexer-modifier
    indexer-modifiers indexer-modifier

indexer-modifier:
    new
    public
    protected
    internal
    private
    virtual
    sealed
    override
    abstract
    extern

indexer-declarator:
    type this [ formal-parameter-list ]
    type interface-type . this [ formal-parameter-list ]

operator-declaration:
    attributes_opt operator-modifiers operator-declarator operator-body

operator-modifiers:
    operator-modifier
    operator-modifiers operator-modifier

operator-modifier:
    public
    static
    extern

operator-declarator:
    unary-operator-declarator
    binary-operator-declarator
    conversion-operator-declarator

unary-operator-declarator:
    type operator overloadable-unary-operator ( type identifier )

overloadable-unary-operator: one of
    + - ! ~ ++ -- true false

binary-operator-declaration:
type operator overloadable-binary-operator ( type identifier , type identifier )

overloadable-binary-operator:
    +
    -
    *
    /
    %
    &
    |
    ^
    <<
    >>
    ==
    !=
    >
    <
    >=
    <=

conversion-operator-declaration:
implicit operator type ( type identifier )
explicit operator type ( type identifier )

operator-body:
block
;

constructor-declaration:
attributes_opt constructor-modifiers_opt constructor-declarator constructor-body

constructor-modifiers:
constructor-modifier
constructor-modifiers constructor-modifier

constructor-modifier:
    public
    protected
    internal
    private
    extern

constructor-declarator:
    identifier ( formal-parameter-list_opt ) constructor-initializer_opt

constructor-initializer:
    : base ( argument-list_opt )
    : this ( argument-list_opt )

constructor-body:
    block
    ;

static-constructor-declaration:
    attributes_opt static-constructor-modifiers identifier ( ) static-constructor-body

static-constructor-modifiers:
    extern_opt static
    static extern_opt

static-constructor-body:
    block
    ;

destructor-declaration:
    attributes_opt extern_opt ~ identifier ( ) destructor-body

destructor-body:
    block
    ;
```

## B.2.8 结构体

```text
struct-declaration:
    attributes_opt struct-modifiers_opt partial_opt struct identifier type-parameter-list_opt
    struct-interfaces_opt type-parameter-constraints-clauses_opt struct-body ;_opt

struct-modifiers:
    struct-modifier
    struct-modifiers struct-modifier

struct-modifier:
    new
    public
    protected
    internal
    private

struct-interfaces:
  : interface-type-list

struct-body:
  { struct-member-declarations_opt }

struct-member-declarations:
  struct-member-declaration
  struct-member-declarations struct-member-declaration

struct-member-declaration:
  constant-declaration
  field-declaration
  method-declaration
  property-declaration
  event-declaration
  indexer-declaration
  operator-declaration
  constructor-declaration
  static-constructor-declaration
  type-declaration
```

## B.2.9 数组

```text
array-type:
  non-array-type rank-specifiers

non-array-type:
  type

rank-specifiers:
  rank-specifier
  rank-specifiers rank-specifier

rank-specifier:
  [ dim-separators_opt ]

dim-separators:
  ,
  dim-separators ,

array-initializer:
  { variable-initializer-list_opt }
  { variable-initializer-list , }

variable-initializer-list:
  variable-initializer
  variable-initializer-list , variable-initializer

variable-initializer:
  expression
  array-initializer
```

## B.2.10 接口

```text
interface-declaration:
  attributes_opt interface_opt partial_opt interface
  identifier variant-type-parameter-list_opt interface-base_opt
  type-parameter-constraints-clauses_opt interface-body ;_opt

interface-modifiers:
  interface-modifier
  interface-modifier interface-modifier

interface-modifier:
  new
  public
  protected
  internal
  private

variant-type-parameter-list:
  < variant-type-parameters >

variant-type-parameters:
  attributes_opt variance-annotation_opt type-parameter
  variant-type-parameters , attributes_opt variance-annotation_opt type-parameter

variance-annotation:
  in
  out

interface-base:
  : interface-type-list

interface-body:
  { interface-member-declarations_opt }

interface-member-declarations:
interface-member-declaration
interface-member-declarations interface-member-declaration

interface-member-declaration:
interface-method-declaration
interface-property-declaration
interface-event-declaration
interface-indexer-declaration

interface-method-declaration:
attributes_opt new_opt return-type identifier type-parameter-list
( formal-parameter-list_opt ) type-parameter-constraints-clauses_opt ;

interface-property-declaration:
attributes_opt new_opt type identifier { interface-accessors }

interface-accessors:
attributes_opt get ;
attributes_opt set ;
attributes_opt get ; attributes_opt set ;
attributes_opt set ; attributes_opt get ;

interface-event-declaration:
attributes_opt new_opt event type identifier ;

interface-indexer-declaration:
attributes_opt new_opt type this [ formal-parameter-list ] { interface-accessors }
```

## B.2.11 枚举

```text
enum-declaration:
attributes_opt enum-modifiers_opt enum identifier enum-base_opt enum-body ;_opt

enum-base:
: integral-type

enum-body:
{ enum-member-declarations_opt , }
{ enum-member-declarations_opt , }

enum-modifiers:
enum-modifier
enum-modifiers enum-modifier

enum-modifier:
new
public
protected
internal
private

enum-member-declarations:
enum-member-declaration
enum-member-declarations , enum-member-declaration

enum-member-declaration:
attributes_opt identifier
attributes_opt identifier = constant-expression
```

## B.2.12 委托

```text
delegate-declaration:
attributes_opt delegate-modifiers_opt delegate return-type
identifier variant-type-parameter-list_opt
( formal-parameter-list_opt ) type-parameter-constraints-clauses_opt ;

delegate-modifiers:
delegate-modifier
delegate-modifiers delegate-modifier

delegate-modifier:
new
public
protected
internal
private
```

## B.2.13 特性

```text
global-attributes:
global-attribute-sections

global-attribute-sections:
global-attribute-section
global-attribute-sections global-attribute-section

global-attribute-section:
[ global-attribute-target-specifier attribute-list ]
[ global-attribute-target-specifier attribute-list , ]

global-attribute-target-specifier:
global-attribute-target:

global-attribute-target:
assembly
module

attributes:
attribute-sections

attribute-sections:
attribute-section attribute-section
attribute-sections attribute-section

attribute-section:
[ attribute-target-specifier_opt attribute-list ]
[ attribute-target-specifier_opt attribute-list , ]

attribute-target-specifier:
attribute-target:

attribute-target:
field
event
method
param
property
return
type

attribute-list:
attribute
attribute-list , attribute

attribute:
attribute-name attribute-arguments_opt

attribute-name:
type-name

attribute-arguments:
( positional-argument-list_opt )
( positional-argument-list , named-argument-list )
( named-argument-list )
```




```
positional-argument-list:
    positional-argument
    positional-argument-list , positional-argument

positional-argument:
    argument-name_opt attribute-argument-expression

named-argument-list:
    named-argument
    named-argument-list , named-argument

named-argument:
    identifier = attribute-argument-expression

attribute-argument-expression:
    expression
```

## B.3 不安全代码的语法扩展

```
class-modifier:
    ...
    unsafe

struct-modifier:
    ...
    unsafe

interface-modifier:
    ...
    unsafe

delegate-modifier:
    ...
    unsafe

field-modifier:
    ...
    unsafe

method-modifier:
    ...
    unsafe
```

```
property-modifier:
    ...
    unsafe

event-modifier:
    ...
    unsafe

indexer-modifier:
    ...
    unsafe

operator-modifier:
    ...
    unsafe

constructor-modifier:
    ...
    unsafe
```

```
destructor-declaration:
attributes_opt extern_opt unsafe_opt ~ identifier ( ) destructor-body
attributes_opt unsafe_opt extern_opt ~ identifier ( ) destructor-body

static-constructor-modifiers:
extern_opt unsafe_opt static
unsafe_opt extern_opt static
extern_opt static unsafe_opt
unsafe_opt static extern_opt
static_opt extern_opt unsafe_opt
static extern_opt unsafe_opt
static unsafe_opt extern_opt

embedded-statement:
...
unsafe-statement
fixed-statement

unsafe-statement:
unsafe block

type:
...
pointer-type
```

```
pointer-type:
    unmanaged-type *
    void *

unmanaged-type:
    type

primary-no-array-creation-expression:
    ...
    pointer-member-access
    pointer-element-access
    sizeof-expression

unary-expression:
    ...
    pointer-indirection-expression
    addressof-expression

pointer-indirection-expression:
    * unary-expression

pointer-member-access:
    primary-expression -> identifier type-argument-list_opt

pointer-element-access:
    primary-no-array-creation-expression [ expression ]

addressof-expression:
    & unary-expression

sizeof-expression:
    sizeof ( unmanaged-type )

fixed-statement:
    fixed ( pointer-type fixed-pointer-declarators ) embedded-statement

fixed-pointer-declarators:
    fixed-pointer-declarator
    fixed-pointer-declarators , fixed-pointer-declarator

fixed-pointer-declarator:
    identifier = fixed-pointer-initializer
```

```
fixed-pointer-initializer:
    & variable-reference
    expression
```

```
struct-member-declaration:
    ...
    fixed-size-buffer-declaration
```

```
fixed-size-buffer-declaration:
    attributes_opt fixed-size-buffer-modifiers_opt fixed buffer-element-type
    fixed-size-buffer-declarators ;
```

```
fixed-size-buffer-modifiers:
    fixed-size-buffer-modifier
    fixed-size-buffer-modifier fixed-size-buffer-modifiers
```

```
fixed-size-buffer-modifier:
    new
    public
    protected
    internal
    private
    unsafe
```

```
buffer-element-type:
    type
```

```
fixed-size-buffer-declarators:
    fixed-size-buffer-declarator
    fixed-size-buffer-declarator , fixed-size-buffer-declarators
```

```
fixed-size-buffer-declarator:
    identifier [ constant-expression ]
```

```
local-variable-initializer:
    ...
    stackalloc-initializer
```

```
stackalloc-initializer:
    stackalloc unmanaged-type [ expression ]
```

# C. 参考文献

IEEE. IEEE 二进制浮点运算标准. ANSI/IEEE 标准 754-1985. 可从 http://www.ieee.org 获取.

ISO/IEC. C++. ANSI/ISO/IEC 14882:1998.

Unicode 联盟. Unicode 标准，第 3.0 版. Addison-Wesley, Reading, Massachusetts, 2000, ISBN 0-201-616335-5.

本页故意留空

## Index

### A

- \a 转义序列, 81
- 抽象访问器, 46, 557-558
- 抽象类
  - 与接口, 661
  - 概述, 468-469
- 抽象事件, 566
- 抽象索引器, 567
- 抽象方法, 35, 539-540
- 访问和可访问性
  - 数组元素, 628
  - 包含类型, 502-503
  - 事件, 253
  - 索引器, 253, 300-301
  - 成员, 23-24, 107, 496
  - 可访问性域, 110-113
  - 约束, 116-117
  - 声明的可访问性, 107-109
  - 接口, 642-644
  - 指针, 721-722
  - 在主表达式中, 283-288
  - 受保护的, 113-116
  - 嵌套类型, 499-503
  - 指针元素, 723
  - 主表达式元素, 298-301
  - 属性, 252, 555-556
- 访问器
  - 抽象, 46, 557-558
  - 特性, 695
  - 事件, 564-565
  - 属性, 43, 46, 547-553
- 获取语义, 514
- using 语句中的获取, 445-446
- add 访问器
  - 特性, 695
  - 事件, 49, 564
- Add 方法
  - IEnumerable, 311
  - List, 42
- AddEventHandler 方法, 565
- 加法运算符
  - 描述, 15
  - 用法, 337-340
- 取地址运算符, 724-725
- 地址
  - 固定变量, 728-733
  - 用于地址的指针, 714, 724-725
- 枚举器对象的 after 状态, 593-596
- 警报转义序列, 81
- 别名
  - 用于命名空间和类型, 456-461
  - 限定符, 464-466
  - 唯一性, 466
- 对齐枚举, 58-59
- Alloc 方法, 738
- 分配, 栈, 736-738
- AllowMultiple 参数, 688
- 歧义
  - 语法, 287-288
  - 在查询表达式中, 376
- 和号 (&)
  - 用于地址, 716
  - 在赋值运算符中, 389
  - 定义赋值规则, 188-189
  - 用于逻辑运算符, 355-359
  - 用于指针, 724-725
  - 在预处理表达式中, 87
- AND 运算符, 15
- 用于类型参数的尖括号 (<>), 160
- 匿名函数
  - 主体, 367
  - 转换, 219-221
  - 求值为委托类型, 165-166, 221-222
  - 求值为表达式树类型, 222
  - 实现示例, 222-226
  - 隐式, 204
  - 定义赋值规则, 192
  - 委托创建, 61
  - 动态绑定, 369
  - 求值, 373
  - 表达式, 165-166, 326, 364-366
  - 外部变量, 369-373
  - 重载, 368
  - 签名, 365-366
- 匿名对象, 317-319
- AppendFormat 方法, 31
- 适用的函数成员, 271-272
- 应用程序域, 99
- ApplicationException 类, 681
- 应用程序
  - 启动, 99-100
  - 终止, 100-101
- Apply 方法, 60
- 实参, 28. 另请参阅 形参
  - 命令行, 99
  - 用于函数成员, 254-259
  - 类型参数, 161-162
  - 类型推断, 259-270
- 算术运算符, 331-332
  - 加法, 337-340
  - 除法, 334-335
  - 乘法, 332-333
  - 指针, 725-726
  - 求余, 336-337
  - 移位, 344
  - 减法, 340-342
- ArithmeticException 类, 335, 685
- 数组和数组类型, 625
  - 访问, 299-300, 628
  - 内容, 13
  - 转换, 200
  - 协变, 200, 629-630
  - 创建, 628
  - 描述, 8, 155
  - 元素, 53, 171, 628
  - 与 foreach 一起使用, 429
  - IList 接口, 627-628
  - 初始化器, 55, 630-632
  - 成员, 106, 628
  - 用于的 new 运算符, 53, 55, 312-315
  - 概述, 53-55
  - 参数, 31, 528-531
  - 与指针, 719-720, 730-731
  - 秩说明符, 625-626
  - 语法规则, 804-805
- ArrayTypeMismatchException 类
  - 描述, 685
  - 类型不匹配, 390-391, 629
- as 运算符, 333-335
- 程序集, 4-5
- 赋值
  - 在类与结构体中, 612
  - 定义。另请参阅 确定赋值
  - 固定大小缓冲区, 736
- 赋值运算符, 16
  - 复合, 393-394
  - 事件, 394-395
  - 概述, 389-390
  - 简单, 390-393
- 运算符结合性, 238-240
- 星号 (*)
  - 赋值运算符, 389
  - 注释, 69-70, 741-742
  - 乘法, 332-333
  - 指针, 713-716, 721
  - 透明标识符, 385





- 装箱实例，调用于，278
- 装箱，12, 155-156
  - 在类与结构体中，613-616
  - 转换，156-158, 201
- break 语句
  - 确定赋值规则，182
  - 示例，19
  - for 语句，423
  - 概述，431
  - switch 语句，416-417
  - while 语句，420
  - yield break，449-452, 594-595
- 脆弱基类综合征，35, 292
- 脆弱派生类综合征，292, 297
- 缓冲区，固定大小
  - 声明，733-735
  - 确定赋值，736
  - 在表达式中，735-736
- 错误。另请参阅 不安全代码
- Button 类，549, 561
- byte 类型，10

## C

- <=> 标记，744
- Cache 类，444
- 可调用实体，671
- 候选用户定义运算符，243
- 捕获的外部变量，369-370
- 插入符号 (^)
  - 在赋值运算符中，389
  - 逻辑运算符，355-357
- 回车符
  - 转义序列，81
  - 作为行终止符，68-69
- case 标签，415-419
- 强制转换表达式，330-331
- cast 运算符与 as 运算符，355
- catch 块
  - 确定赋值规则，183-185
  - 异常，684-685
  - throw 语句，436-437
  - try 语句，438-443
- char 类型，146

- 字符常量，80-81
- 字符，9
- checked 语句
  - 确定赋值规则，179
  - 示例，20
  - 概述，443
  - 在主表达式中，322-325
- Chooser 类，259-260
- 类
  - 可访问性，23
  - 特性，688-691, 704-705
  - 基类，25-26, 472-475
  - 类主体，481
  - 类的常量，506-508
  - 类的构造函数，42-43
    - 实例，579-586
    - 静态，586-589
  - 声明，467
    - 基类规范，472-475
    - 类主体，481
    - 修饰符，467-471
    - 分部类型，471
    - 类型参数约束，475-481
    - 类型参数，471-472
  - 定义，467
  - 类的析构函数，50, 589-591
  - 类中的事件，47-49
    - 访问器，564-565
    - 声明，559-562
    - 字段类似，562-564
    - 实例和静态，565
  - 类中的字段，26-27
    - 声明，509-510
    - 初始化，515-516
    - 只读，511-513
    - 静态和实例，510-511
    - 变量初始化器，516-519
    - 易变，514-515
  - 类中的函数成员，40-50
  - 类中的索引器，46-47, 565-571
  - 类中的索引变量，170-171
  - 类的接口实现，57
  - 迭代器。另请参阅 迭代器
  - 类中的成员，22-23, 106, 490-492
    - 访问修饰符，496
    - 构成类型，496
    - 构造类型，493-494
    - 继承，494-496
    - 实例类型，492
    - 嵌套类型，498-504
    - new 修饰符，496
    - 保留名称，504-506
    - 静态和实例，496-498
  - 类中的方法，28-40
    - 抽象，539-540
    - 方法主体，544
    - 声明，520-522
    - 扩展，541-543
    - 外部，539-540
    - 参数，522-531
    - 分部，541
    - 密封，537-538
    - 静态和实例，531
    - 虚拟，532-534
  - 类中的运算符，49-50
    - 二元，574-575
    - 转换，575-578
    - 声明，571-573
    - 一元，573-574
  - 概述，21-22
  - 分部类型。另请参阅 分部类型
  - 在程序结构中，4-5
  - 类中的属性，43-46
    - 可访问性，555-556
    - 访问器，547-553
    - 自动实现，553-555
    - 声明，545-546
    - 静态和实例，546
  - 与结构体相比，610-619
  - 语法，794-803
  - 类型参数，24-25
  - 类型，6-13, 153-154
- 分类，表达式，231-234
- 单击事件，562-563
- 封闭类型，162
- CLS（公共语言规范），9
- <code> 标记，744

- 集合
  - foreach 语句，425
  - 初始化器，310-312
- 冒号 ( : )
  - 别名限定符，464-465
  - 语法产生式，66
  - 接口标识符，637
  - 三元运算符，191, 361-362
  - 类型参数约束，476
- Color 类，27, 512
- Color 枚举，58, 664-666
- Color 结构体，286
- COM，互操作，707
- 组合委托，340, 675
- 命令行参数，99
- 逗号 ( , )
  - 数组，54
  - 特性，692
  - 集合初始化器，310
  - ID 字符串格式，755
  - 接口标识符，637
  - 方法参数列表，522
  - 对象初始化器，307
- 注释，741
  - 文档文件处理，754-759
  - 示例，760-766
  - 词法语法，69-70, 768
  - 概述，741-743
  - 标记，743-753
  - XML，741-742, 762-765
- 常用方法，92
- 公共语言规范 (CLS)，9
- 类型推理的常用类型，270
- CompareExchange 方法，600
- 比较运算符，49
  - 布尔值，348
  - 十进制数，348
  - 委托，351-352
  - 枚举，348
  - 浮点数，346-347
  - 整数，346
  - 概述，344-345
  - 指针，726
  - 引用类型，349-351
  - 字符串，351

- 委托与方法的兼容性，676
- 编译特性，698–699
  - 绑定，235
  - 动态重载解析检查，275–276
  - 即时编译，5
- 编译指令，90–93
- 编译符号，87
- 编译单元产生式，67
- 编译单元，65, 453–454
- 实例的编译时类型，35, 532
- 补运算符，328
- 面向组件的编程，1–2
- 组件赋值运算符，389
  - 过程，393–394
- 字符串连接，339
- 条件特性，701–705
- 条件类，704–705
- 条件编译指令，90–93
- 条件逻辑运算符，15, 358–360
- 条件方法，701–703
- 条件运算符，15, 361–363
- Console 类，31, 552–553
- Constant 类，35–36
- 常量，41
  - 声明，411–412, 506–508
  - 枚举。另请参阅 枚举和枚举类型
  - 表达式，203, 395–397
  - 静态字段，512–513
  - 版本控制，512–513
- 构成解释，237
- 构成类型，496
- 约束
  - 可访问性，116–117
  - 构造类型，162–164
  - 分部类型，483–484
  - 类型参数，475–481
- 构造类型，160–161
  - 绑定和非绑定，162
  - 约束，162–164
  - 成员，493–494
  - 开放和封闭，162
  - 类型实参，161
- 构造函数，41
  - 类的构造函数，42–43
  - 类与结构体的构造函数，617–618
  - 默认构造函数，141–142, 584
  - ID 字符串格式中，757
  - 实例。另请参阅 实例构造函数调用，254
  - 静态构造函数，42, 586–589
- Contact 类，311
- 上下文
  - 特性，694–696
  - 不安全，710–713
- 上下文关键字，75
- continue 语句
  - 确定赋值规则，182
  - do 语句，421
  - 示例，19
  - for 语句，423
  - 概述，432
  - while 语句，420
- 契约，接口作为，633
- 逆变类型参数，635
- Control 类，564–565
- Control-Z 字符，68
- 转换，195
  - 匿名函数，165–166, 219–226, 365–366
  - 装箱，156–158, 201
  - 常量表达式，203
  - 动态，202, 210
  - 枚举，198, 207
  - 显式，204–213
  - 表达式，330–331
  - 函数成员，274–275
  - 标识，196–197
  - 隐式，195–204
  - 标准，213
  - 用户定义，217–219
  - 方法组，226–229
  - null 常量，199
  - 可空类型，198–199, 207–208, 360–361
  - 数值，197, 205–207
  - as 运算符，353–355
  - 运算符，575-578, 759
  - 指针，717-720
  - 引用，199-201, 208-210
  - 标准，213-214
  - 类型参数，203-204, 211-212
  - 拆箱，158-160, 210
  - 用户定义。另请参阅 用户定义的转换
  - 协变，636
- Convert 类，207
- Copy 方法，739
- Counter 类，552
- Counter 结构体，614
- CountPrimes 类，570
- 协变
  - 数组，200, 629-630
  - 类型参数，635
- cref 特性，742
- 关键执行点，137
- .cs 扩展名，3
- 花括号 ({})
  - 数组，55
  - 集合初始化器，310
  - 语法表示法，66
  - 对象初始化器，307
- 货币类型，150
- Current 属性，595
- Customer 类，488-489

## D

- 数据库结构示例
  - 布尔类型，622-623
  - 整数类型，619-621
- DBBool 结构体，622-623
- DBInt 结构体，619-621
- 十进制数和类型，9-10
  - 加法，338-339
  - 比较运算符，348
  - 除法，335
  - 乘法，333
  - 取负，327
  - 余数运算符，337
  - 减法，341
  - 使用，149-150
- decimal128 类型，149
- 声明指令，88-89
- 声明空间，101
- 声明语句，407-412
- 声明
  - 类，467
    - 基类规范，472-475
    - 类主体，481
    - 修饰符，467-471
    - 分部类型，471
    - 类型参数约束，475-481
    - 类型参数，471-472
  - 常量，411-412, 506-508
  - 确定赋值规则，180
  - 委托，672-675
  - 枚举，59, 663-664
  - 事件，559-562
  - 字段，509-510
  - 固定大小缓冲区，733-735
  - 索引器，566-571
  - 实例构造函数，579-580
  - 接口，633-638
  - 方法，520-522
  - 命名空间，103, 454-456
  - 运算符，571-573
  - 顺序，6, 103
  - 概述，101-104
  - 参数，522-525
  - 指针，714
  - 属性，545-546
  - 属性访问器，547
  - 静态构造函数，586-589
  - 结构体成员，609
  - 结构体，608-609
  - 类型，10, 464
  - 变量，175, 407-411
- 已声明的可访问性
  - 嵌套类型，499-500
  - 概述，107-109
- 递减运算符
  - 指针，725
  - 后缀，303-305
  - 前缀，328-330
- default 表达式，142



- 默认值
  - 构造函数, 141-142, 584
  - switch语句标签, 415-416
  - 值, 141, 175-176

- 类与结构体, 612-613
- 表达式, 325
- #define指令, 87, 89
- 定义分部方法声明, 486
- 确定赋值, 33, 169, 176-177
  - 固定大小缓冲区, 736
  - 初始已赋值变量, 177
  - 初始未赋值变量, 177
  - 规则, 178-192
- 退化查询表达式, 379-380
- 委托类, 671
- 委托和委托类型, 671-672
  - 组合, 340, 675
  - 兼容, 676
  - 内容, 13
  - 转换, 165-166, 221-222
  - 声明, 672-675
  - 描述, 8, 11, 155
  - 相等性, 351-352
  - 实例化, 676-677
  - 调用, 298, 677-680
  - 成员, 107
  - new运算符, 315-317
  - 概述, 60-61
  - 移除, 342
  - 语法语法, 807
- 分隔注释, 69-70, 741-742
- 依赖
  - 对基类的依赖, 473-474
  - 在结构体中, 611
  - 类型推断, 263
- 依赖关系, 473-474, 611
- 派生类, 22, 25-26
- 析构函数
  - 对于类, 50, 589-591
  - 类与结构体, 619
  - 异常, 685
  - 垃圾回收, 132-137
  - 在ID字符串格式中, 757
  - 保留的成员名称, 506
  - 成员, 23
- 诊断指令, 93-94
- Digit结构体, 578
- 数组维度, 11, 54, 625, 631-632
- 直接基类, 472-473
- 指令
  - 预处理。另见预处理指令
  - using。另见using指令
- 直接依赖关系, 473-474, 611
- using语句中的释放, 446
- Dispose方法, 591
  - 对于枚举器对象, 596, 604-605
  - 对于资源, 445-446
- Divide方法, 30
- DivideByZeroException类, 333-334, 683, 685
- 除法运算符, 334-335
- DllImport特性, 541
- DLL（动态链接库）, 541
- do语句
  - 确定赋值规则, 181-182
  - 示例, 18
  - 概述, 421
- 文档注释, 741
  - 文档文件, 741, 754
  - ID字符串示例, 755-759
  - ID字符串格式, 754-756
  - 示例, 760-766
  - 概述, 741-743
  - 标记, 743-753
  - XML文件, 741-742, 762-765
- 文档生成器, 741
- 文档查看器, 741
- 域
  - 可访问性, 110-113
  - 应用程序域, 99
- 双引号(")
  - 字符, 80
  - 字符串, 80
- double类型, 9-10, 146-149
- DoubleToInt64Bits方法, 334

## E

- 动态绑定
  - 匿名函数, 369
  - 概述, 234-237
- 动态链接库(DLL), 541
- 动态内存分配, 738-740
- 动态重载解析, 275-276
- dynamic类型, 154
  - 转换, 202, 210
  - 标识转换, 197
  - 概述, 166-167
- #else指令, 87-88, 91
- Ellipse类, 539
- #else指令, 87, 90-93
- 嵌入语句和表达式
  - 常规规则, 186-187
  - 在语法表示法中, 66
- 空语句, 404-406
- 被包含的类型, 216
- 包含的类型, 216
- 文件结束标记, 68
- 终点, 400-402
- #endif指令, 91
- #endregion指令, 94
- 实体类, 33-34
- 条目类, 5
- 入口点, 99
- 可枚举接口, 592
- 迭代器的可枚举对象, 596-597
- 枚举和枚举类型
  - 加法, 339
  - 比较运算符, 348
  - 转换
    - 显式, 207
    - 隐式, 198
  - 声明, 663-664
  - 描述, 8, 11, 663, 668
  - 逻辑运算符, 356-357
  - 成员, 106, 665-668
  - 修饰符, 664-665
  - 概述, 58-59
  - 减法, 341
  - 语法语法, 806-807
  - 类型, 151
  - 值和操作, 668-669
- 枚举器接口, 592
- 迭代器的枚举器对象, 593-596
- foreach的枚举器类型, 425-426
- 等号(=)
  - 赋值运算符, 389
  - 比较, 345
  - ==运算符, 49-50
  - 指针, 726
  - 预处理表达式, 87
- 相等运算符, 15
  - 布尔值, 348
  - 委托, 351-352
  - 提升的, 246-247
  - 与null, 352
  - 引用类型, 349-351
  - 字符串, 351
- Equals方法
  - 对匿名类型, 319
  - DBool, 623
  - DBInt, 621
  - List, 42
  - 带NaN值, 347
  - Point, 761
- #error指令, 94
- Error属性, 553
- ID字符串格式中的错误字符串, 754
- 转义序列
  - 字符, 81
  - 词法语法, 769
  - 字符串, 81
  - Unicode字符, 71-72
- Evaluate方法, 37
- 用户定义转换的求值, 215-216
- 事件处理程序, 48, 559, 562

- 事件, 4
  - 访问, 253
  - 访问器, 564-565
  - 赋值运算符, 394-395
  - 声明, 559-562
  - 示例, 42
  - 字段类似, 562-564
  - 在ID字符串格式中, 754, 758-759
  - 实例和静态, 565
  - 接口, 642
  - 保留的成员名称, 506
  - 概述, 47-49
- 精确参数类型推断, 264
- <example>标记, 745
- Exception类, 436, 438, 682-684
- 异常传播, 437
- <exception>标记, 745
- 异常变量, 438
- 异常
  - 原因, 683
  - 类, 685-686
  - 对于委托, 677
  - 处理, 1, 684-685
  - 概述, 681-682
  - 抛出, 436-437
  - try语句, 438-443
- 感叹号(!)
  - 比较, 345
  - 确定赋值规则, 190
  - 逻辑非, 327
  - !=运算符, 49
  - 指针, 726
  - 预处理表达式, 87
- 执行
  - 实例构造函数, 582-584
  - 顺序, 137-138
- 退出块, 430
- 外源异常, 686
- 展开形式的函数成员, 272
- 显式基接口, 637
- 显式转换, 204-205
  - dynamic, 210
  - 枚举, 207
  - 可空类型, 207-208
  - 数值, 205-207
  - 引用, 208-210
  - 标准, 214
  - 类型参数, 211-212
  - 拆箱, 210
  - 用户定义, 213, 218-219
- 显式接口成员实现, 57, 647-650
- explicit关键字, 576-578
- 显式参数类型推断, 264
- Expression类, 35-37
- 表达式语句, 17, 179, 412-413
- 表达式, 231
  - 匿名函数。另见匿名函数
  - 绑定, 234-237
  - 布尔, 397
  - 强制转换, 330-331
  - 分类, 231-234
  - 常量, 203, 395-397
  - 组成部分, 237
  - 确定赋值规则, 186-191
  - dynamic, 166
  - 固定大小缓冲区, 735-736
  - 函数成员
    - 参数列表, 254-259
    - 类别, 250-254
    - 调用, 276-278
    - 重载解析, 270-275
    - 类型推断, 259-270
  - 成员查找, 247-250
  - 运算符, 238
    - 算术。另见算术运算符
    - 赋值, 389-395
    - 逻辑, 355-357
    - 数值提升, 244-246
    - 重载, 240-243
    - 优先级和结合性, 238-240
    - 关系, 345
    - 移位, 343-344
    - 一元, 326-331
  - 概述, 13-16
  - 指针, 720-727
  - 预处理, 87-88
  - 主要。另见主要表达式

- 查询, 373-375
  - 歧义, 376
  - 模式, 387-389
  - 转换, 376-387
  - 语法语法, 779-788
  - 树类型, 165-166, 222
  - 值, 233
- 可扩展标记语言(XML), 741-742, 762-765
- 扩展方法
  - 示例, 541-543
  - 调用, 293-297
- Extensions类, 542
- extern别名, 456-457
- 外部构造函数, 580, 586
- 外部析构函数, 589
- 外部事件, 560
- 外部索引器, 569
- 外部方法, 539-540
- 外部运算符, 572
- 外部属性, 546

## F

- \f转义序列, 81
- False值, 76
- 致命异常, 686
- 字段类似事件, 562-564
- 字段, 4
  - 声明, 509-510
  - 示例, 41
  - 在ID字符串格式中, 754, 756-757
  - 初始化, 515-516, 616-617
  - 实例, 26-27, 510-511
  - 概述, 26-27
  - 只读, 27-28, 511-513
  - 静态, 510-511
  - 变量初始化器, 516-519
  - 易变, 514-515
- Fill方法, 629
- 筛选器, 442
- Finalize方法, 591
- 终结器, 50
- finally块
  - 定义赋值规则, 184-185
  - 对于异常, 684
  - 执行, 682
  - 与goto, 434
  - 与try, 438-443
- 固定大小缓冲区
  - 声明, 733-735
  - 定义赋值, 736
  - 在表达式中, 735-736
  - fixed语句, 716, 728-733
- 固定变量, 716-717
- 固定类型推断, 266-267
- float类型, 9-10, 146-149
- 浮点数
  - 加法, 338
  - 比较运算符, 346-347
  - 除法, 334-335
  - 乘法, 332
  - NaN有效载荷, 333-334
  - 取反, 327
  - 余数运算符, 336
  - 减法, 340-341
  - 类型, 9-10, 146-149
- for语句
  - 确定赋值规则, 182
  - 示例, 19
  - 概述, 422-423
- foreach语句
  - 确定赋值规则, 185
  - 示例, 19
  - 概述, 423-429
- 换页转义序列, 81
- 前向声明, 6
- 堆碎片, 729
- Free方法, 739
- from子句, 375, 379-387
- FromTo方法, 599-600
- 完全限定名
  - 描述, 131
  - 接口成员, 645
  - 嵌套类型, 499
- 函数成员
  - 参数列表, 254-259
  - 在类中, 40-50
  - 动态重载解析检查, 275-276
  - 重载解析, 270-275
  - 概述, 250-254
  - 类型推断, 259-270





- 函数指针, 671
- 函数式表示法, 241
- 函数，匿名。参见 匿名函数

### G

- 垃圾回收, 1
  - 在应用程序终止时, 101
  - 用于析构函数, 50
  - 在内存管理中, 132–137, 176
  - 与指针, 713
  - 用于变量, 716

- GC 类, 133, 136

- 泛型类和类型, 25, 139
  - 匿名对象, 318
  - 装箱, 156, 613
  - 约束, 162, 475–477, 483
  - 声明, 467, 473
  - 委托, 220
  - 实例类型, 492
  - 接口, 650–651
  - 成员查找, 247
  - 方法, 521, 532, 652–653
  - 嵌套, 247, 503
  - 重载, 275
  - 重写, 536
  - 查询表达式模式, 387
  - 签名, 28
  - 静态字段, 26
  - 类型推断, 259–261, 267
  - 未绑定, 160

- 泛型接口, 627–628
  - get 访问器
    - 用于特性, 695
    - 已定义, 45
    - 描述, 557
    - 使用, 547–553

- GetEnumerator 方法
  - 用于 foreach, 425
  - 用于迭代器, 596–603

- GetEventHandler 方法, 565

- GetHashCode 方法
  - 在匿名类型上, 319
  - 比较, 347
  - DBBool, 623
  - DBInt, 621

- GetHourlyRate 方法, 38

- GetInvocationList 方法, 677

- GetNextSerialNo 方法, 34

- GetProcessHeap 方法, 739

- 全局声明空间, 101

- 全局命名空间, 105
  - goto 语句
    - 定义赋值规则, 182
    - 示例, 19
    - 用于 switch, 416–417, 419
    - 使用, 433–434

- switch 语句的控制类型, 415, 418

- 语法, 65
  - 歧义, 287–288
  - 词法。参见 词法语法
  - 表示法, 65–67
  - 句法。参见 句法语法
  - 用于非安全代码, 809–812

- 大于号 (>)
  - 赋值运算符, 389
  - 比较, 345
  - 指针, 716, 721–722, 726
  - 移位运算符, 343–344

- Grid 类, 570–571

- group 子句, 375, 378, 385

### H

- 事件处理程序, 48, 559, 562

- HasValue 属性, 152

- 堆, 7
  - 访问其函数, 738–740
  - 碎片化, 729

- HeapAlloc 方法, 739

- HeapFree 方法, 739

- HeapReAlloc 方法, 740

- HeapSize 方法, 740

- Hello, World 程序, 3

- Hello 类, 93

- HelpAttribute 类, 61–62, 690

- HelpStringAttribute 类, 697

- 十六进制转义序列
  - 用于字符, 80
  - 用于字符串, 83

- 隐藏
  - 继承的成员, 102, 125–127, 495
  - 在多重继承接口中, 644
  - 在嵌套中, 124–127, 500
  - 属性, 550
  - 在作用域中, 120

- Hindley-Milner 风格的算法, 261

- 水平制表符转义序列, 81

### I

- IBase 接口, 644, 655, 660

- ICloneable 接口, 645–646, 649, 654

- IComboBox 接口, 56, 638

- IComparable 接口, 646

- IControl 接口, 56–57, 638
  - 实现, 646
  - 继承, 657–659
  - 映射, 654–656
  - 成员实现, 650
  - 成员名称, 645
  - 重新实现, 659–660

- ICounter 接口, 643

- ICounter 结构体, 615

- ID 字符串格式
  - 用于文档文件, 754–756
  - 示例, 755–759

- IDataBound 接口, 56–57

- 相同的简单名称和类型名称, 286–287

- 标识符
  - 接口, 634
  - 词法语法, 769–770
  - 规则, 72–74

- 标识转换, 196–197

- IDerived 接口, 655

- IDictionary 接口, 648

- IDisposable 接口, 136, 428, 445–447, 591, 648

- IDouble 接口, 644

- IEnumerable 接口, 311, 427–428, 596–597

- IEnumerator 接口, 592

- #if 指令, 87–88, 90–93

- if 语句
  - 确定赋值规则, 180
  - 示例, 18
  - 使用, 413–414

- IForm 接口, 655

- IInteger 接口, 643–644

- IL (中间语言)
  - 指令, 5

- IList 接口, 627–628, 643, 647

- IListBox 接口, 56, 638, 656

- IListCounter 接口, 643

- IMethods 接口, 659–661

- 实现分部方法声明, 486

- 隐式转换, 195–196
  - 匿名函数和方法组, 204
  - 装箱, 201
  - 常量表达式, 203
  - dynamic, 202
  - 枚举, 198
  - 标识, 196
  - null 字面量, 199
  - 可空类型, 198–199
  - 数值, 197
  - 运算符, 575–578
  - 标准, 213
  - 类型参数, 203–204
  - 用户定义, 204, 217

- implicit 关键字, 575–578

- 隐式类型的数组创建表达式, 313

- 隐式类型的迭代变量, 423, 427

- 隐式类型的局部变量声明, 408–409

- 导入类型, 461–463

- 内联方法, 61

- in 属性, 553

- 不可访问的成员, 107

- <include> 标记, 742, 745–746

- 递增运算符
  - 用于指针, 725
  - 后缀, 303–305
  - 前缀, 328–330

- IndexerName 特性, 707

- 索引器
  - 访问, 253, 300–301
  - 声明, 566–571
  - 示例, 42
  - 在 ID 字符串格式中, 758
  - 接口, 642
  - 为其保留的成员名称, 506
  - 概述, 46–47
  - 签名, 119

- IndexOf 方法, 39–40

- IndexOutOfRangeException 类, 300, 685

- 数组索引, 53

- 间接寻址，指针, 716, 721

- 类型间接, 259–270

- 无穷值, 147–148

- 继承, 22
  - 从基接口继承, 637–638
  - 在类中, 25–26, 105, 494–496
  - 在类与结构体中, 612
  - 通过隐藏, 102, 125–127, 495
  - 接口, 640, 657–659
  - 参数, 689
  - 属性, 550

- 初始化器
  - 数组, 55, 630–632
  - 字段, 515–516, 616–617
  - 在 for 语句中, 422
  - 实例构造函数, 580–581
  - 栈分配, 736–738
  - 变量, 516–519, 581

- 已赋值的变量, 169, 177

- 未赋值的变量, 169, 177

- 内联过程, 552

- InnerException 属性, 683

- 输入产生式, 67

- 输入安全类型, 636

- 类型推断中的输入类型, 263

- 输入不安全类型, 636

- 实例构造函数
  - 声明, 579–580
  - 默认, 584
  - 描述, 42
  - 执行, 582–584
  - 初始化器, 580–581
  - 调用, 254
  - 可选参数, 585–586
  - 私有, 584–585

- 实例事件, 565

- 实例字段
  - 类, 510–511
  - 示例, 26–27
  - 初始化, 515–516, 519
  - 只读, 511–513

- 实例成员
  - 类, 496–498
  - 描述, 22
  - 受保护的访问, 113–116

- 实例方法, 28, 33–34, 531

- 实例属性, 546

- 实例类型, 492

- 实例变量, 170–171, 510–511

- 实例, 21–22
  - 特性, 698–699
  - 类型, 153

- 实例化
  - 委托, 676–677
  - 局部变量, 370–373

- int 类型, 9–10

- Int64BitsToDouble 方法, 334

- 整数
  - 加法, 338
  - 比较运算符, 346
  - 除法, 334
  - 字面量, 76–78
  - 逻辑运算符, 356
  - 乘法, 332
  - 取负, 327
  - 余数, 336
  - 在严格示例中, 619–621
  - 减法, 340

- 整型, 9–10, 145–146

- interface 关键字, 634

- 接口集, 480

- 接口, 4, 633
  - 基接口, 637–638
  - 接口体, 638
  - 声明, 633–638
  - 可枚举, 592
  - 枚举器, 592
  - 泛型, 650–651
  - 实现, 645–647
    - 抽象类, 661
    - 基类, 475
    - 显式成员, 647–650
    - 泛型方法, 652–653
    - 继承, 657–659
    - 映射, 653–656
    - 重新实现, 659–660
    - 唯一性, 650–652
  - 从接口继承, 637–638
  - 成员, 106, 639–640
    - 访问, 642–644
    - 事件, 642
    - 完全限定名, 645
    - 索引器, 642
    - 方法, 640–641
    - 属性, 641–642
  - 修饰符, 634
  - 概述, 56–57
  - 分部类型, 484–485
  - 结构体, 609
  - 句法语法, 805–806
  - 类型, 8, 11–13, 155
  - 协变逆变类型参数列表, 635–637

- 中间语言 (IL) 指令, 5

- 内部可访问性, 23, 107

- 字符串驻留, 84

- 互操作特性, 707

- IntToString 方法, 737–738

- IntVector 类, 574

- InvalidCastException 类, 159, 210, 355, 685

- InvalidOperationException 类, 152, 600

- 块中的无效含义, 281–283

- 无效的类型参数, 635

- 可调用成员, 247–248

- 调用
  - 委托, 298, 677–680
  - 函数成员, 276–278
  - 实例构造函数, 254
  - 方法, 251
  - 运算符, 254

- 调用表达式, 187, 288–298

- 调用列表, 675, 677

- 已调用的成员, 247–248

- IronPython, 236

- is 运算符, 352–353

- isFalse 属性, 622

- isNaN 方法, 334

- isNull 属性
  - DBBool, 622
  - DBInt, 620

- ISO/IEC 23270 标准, 1

- IsStringList 接口, 639

- isTrue 属性, 622

- 迭代语句, 420
  - do, 421
  - for, 422–423
  - foreach, 423–429
  - while, 420–421

- foreach 中的迭代变量, 423–424

- 迭代器, 592
  - 块, 403
  - 可枚举接口, 592
  - 用于的可枚举对象, 596–597
  - 枚举器接口, 592
  - 用于的枚举器对象, 593–596
  - 实现示例, 597–603
  - yield 类型, 592

- IText 接口, 119–120

- ITextBox 接口, 56, 638, 645–647, 650, 656

### J

- 交错数组, 54

- JIT (即时) 编译器, 5

- join 子句, 380–384

- 跳转语句
  - break, 431
  - continue, 432
  - goto, 433–434
  - 概述, 429–431
  - return, 435
  - throw, 436–437

- 即时 (JIT) 编译器, 5





## K
- KeyValuePair 结构体, 613
- 关键字
  - 词法语法, 770
  - 列表, 74-75

## L
- Label 类, 551-552
- 标签声明空间, 102-103
- 带标签的语句
  - 用于 goto, 433-434
  - 概述, 406-407
  - 用于 switch, 181, 415-419
- 左结合运算符, 239
- 左移运算符, 343-344
- 数组长度, 53, 625, 631-632
- 小于号 (<)
  - 赋值运算符, 389
  - 比较, 345
  - 指针, 726
  - 移位运算符, 343-344
- let 子句, 380-384
- 词法语法, 67, 767
  - 注释, 69-70, 768
  - 标识符, 769-770
  - 关键字, 770
  - 行终止符, 68-69, 767
  - 文字, 771-773
  - 运算符和标点符号, 773
  - 预处理指令, 774-777
  - 标记, 769
  - Unicode 字符转义序列, 769
  - 空白符, 70-71, 769
- 词法结构, 65
  - 语法, 65-67
  - 词法。另请参阅 词法语法
  - 语法。另请参阅 语法语法
  - 词法分析, 67-71
  - 预处理指令, 85-87
    - 条件编译, 87, 90-93
    - 声明, 88-89
    - 诊断, 93-94
    - 行, 95-96
    - pragma, 96-97
  - 预处理表达式, 87-88
  - 区域, 94
  - 程序, 65
  - 标记, 71
  - 标识符, 72-74
  - 关键字, 74-75
  - 文字, 76-84
  - 运算符, 84-85
  - Unicode 字符转义序列, 771-772
- 库, 4, 541
- 提升转换, 215
- 提升运算符, 246-247
- #line 指令, 94
- #line default 指令, 96
- 行指令, 95-96
- 换行符, 69
- #line hidden 指令, 96
- 行分隔符, 69
- 行终止符, 68-69, 767
- List 类, 40-50
- <list> 标记, 746-747
- ListChanged 方法, 48
- 语句列表, 403-404
- 文字
  - 布尔, 76
  - 字符, 80-81
  - 在常量表达式中, 395
  - 转换, 199
  - 定义, 76
  - 整数, 76-78
  - 词法语法, 771-773
  - null, 84
  - 在主表达式中, 279
  - 实数, 78-79
  - 简单值, 144
  - 字符串, 81-84
- 局部常量声明, 17, 411-412
- 局部变量声明空间, 103
- 局部变量
  - 声明, 17, 407-411
  - 实例化, 370-373
  - 在方法中, 32-33
  - 作用域, 124-125
  - 使用, 173-175
- lock 语句
  - 确定赋值规则, 186
  - 示例, 21
  - 概述, 443-445
- 逻辑运算符
  - AND, 15
  - 用于布尔值, 357
  - 条件, 358-360
  - 用于枚举, 356-357
  - 用于整数, 356
  - 否定, 327-328
  - OR, 15
  - 概述, 356-357
  - 移位, 344
  - XOR, 15
- LoginDialog 类, 561
- long 类型, 9-10
- 成员查找, 247-250
- 下界类型推断, 264-265
- 左值, 193

## M
- Main 方法
  - 用于启动, 99-100
  - 用于静态构造函数, 587-588
- 映射
  - 接口, 653-656
  - 指针和整数, 719
- Math 类, 334
- 成员
  - 访问, 4, 22-23, 105
  - 访问, 23, 107, 496
  - 可访问性域, 110-113
  - 约束, 116-117
  - 声明的可访问性, 107-109
  - 接口, 642-644
  - 指针, 721-722
  - 在主表达式中, 283-288
  - protected, 113-116
    - 可访问性, 23-24
  - 数组, 106, 628
  - 类, 106, 490-492
    - 访问修饰符, 496
    - 构成类型, 496
    - 构造类型, 493-494
    - 继承, 494-496
    - 实例类型, 492
    - 嵌套类型, 498-504
    - new 修饰符, 496
    - 保留名称, 504-506
    - 静态和实例, 496-498
  - 委托, 107
  - 枚举, 106, 665-668
  - 函数。另请参阅 函数成员
  - 继承的, 102, 105, 125-127, 494-496
  - 接口, 106, 639-640
    - 访问, 642-644
    - 事件, 642
    - 显式实现, 57, 647-650
    - 完全限定名, 645
    - 索引器, 642
    - 方法, 640-641
    - 属性, 641-642
  - 查找, 247-250
  - 命名空间, 105, 463-464
  - 分部类型, 485
  - 指针, 721-722
  - 结构体, 105-106, 609
- 内存
  - 自动管理, 132-137, 176
  - 动态分配, 738-740
- Memory 类, 738-740
- 事件导致的内存泄漏, 561
- Message 属性, 683
- 元数据, 5
- 元数据组转换
  - 隐式, 204
  - 概述, 226-229
  - 类型推断, 269
- 方法, 4, 28
  - 抽象, 35, 539-540
  - 方法体, 32-33, 544
  - 条件, 701-703
  - 声明, 520-522
  - 扩展, 541-543
  - 外部, 539-540
  - 在 ID 字符串格式中, 754, 757-758
  - 实例, 28, 33-34, 531
  - 接口, 640-641
  - 调用, 251, 288-298
  - 在 List 中, 42
  - 重载, 38-40
  - 重写, 35, 535-537
  - 参数, 29-32
    - 数组, 528-531
    - 声明, 522-525
    - 输出, 526-527
    - 引用, 525-526
    - 值, 525
  - 分部, 486-490, 541
  - 密封, 537-538
  - 静态, 28, 33-34, 531
  - 虚拟, 35-38, 532-534

## N
- \n 转义序列, 81
- 命名常量。另请参阅 枚举和 enum 类型
- 命名参数, 690-691
- 名称
  - 匿名类型, 318-319
  - 绑定, 490
  - 完全限定名, 131
  - 接口成员, 645
  - 嵌套类型, 499
  - 隐藏, 124-127
  - 方法, 521
  - 保留, 504-506
  - 简单
    - 在主表达式中, 279-283
    - 和类型名称, 286-287
  - 变量, 170
- namespace 关键字, 454
- 命名空间, 3-4, 453
  - 别名, 456-461, 464-466
  - 编译单元, 453-454
  - 声明, 103, 454-456
  - using 指令, 457-463
  - 完全限定名, 131
  - 在 ID 字符串格式中, 754
  - 成员, 105, 463-464
  - 概述, 127-130
  - 目的, 104
  - 语法语法, 793-794
  - 类型声明, 464
- NaN (非数字) 值
  - 原因, 147, 149
  - 异常, 682
  - 在浮点比较中, 347
  - 有效载荷结果, 333-334
- 否定
  - 逻辑, 327-328
  - 数值, 327
- 嵌套数组初始化器, 631-632
- 嵌套块, 104
- 嵌套类, 468
- 嵌套成员, 110-111
- 嵌套作用域, 120
- 嵌套类型, 498-499
  - 可访问性, 499-503
  - 描述, 464
  - 完全限定名, 499
  - 在泛型类中, 503
  - 包含的成员访问, 502-503
  - 分部, 482
  - this 访问, 500-501
- 嵌套
  - 别名, 460
  - 与 break 一起, 431
  - 注释, 70
  - 通过隐藏, 124-125, 500
  - 对象初始化器, 308
- 新行转义序列, 81
- new 修饰符
  - 类成员, 496
  - 类, 468
  - 委托, 672
  - 接口成员, 640
  - 接口, 634
- new 运算符
  - 匿名对象, 317-319
  - 数组, 53, 55, 312-315
  - 集合初始化器, 310-312
  - 构造函数, 43
  - 委托, 315-317
  - 隐藏的方法, 126
  - 对象初始化器, 307-310
  - 对象, 305
  - 结构体, 52
- 不贯穿规则, 416-417
- 无副作用约定, 552
- 非嵌套类型, 498
- 不可空值类型, 152
- 非虚方法, 35
- 非终结符, 65-66
- 标准形式函数成员, 272
- 规范化形式 C, 73
- 非数字 (NaN) 值
  - 原因, 147, 149
  - 异常, 682
  - 在浮点比较中, 347
  - 有效载荷结果, 333-334
- 语法表示法, 65-67
- NotSupportedException 类, 593
- null 合并运算符, 360-361
- 事件的 null 字段, 48
- null 文字, 84, 152, 199
- null 指针, 714
- 字符串 null 终止, 733
- null 值
  - 对于数组元素, 54
  - 在类与结构体中, 613
  - 转义序列, 81
  - 垃圾回收器, 134
- 可空布尔逻辑运算符, 357
- 可空类型, 11-12
  - 内容, 13
  - 转换
    - 显式, 207-208
    - 隐式, 198-199
    - 运算符, 353-355
  - 描述, 8
  - 与相等运算符, 352
  - 概述, 151-152
- NullReferenceException 类
  - 数组访问, 300
  - 与 as 运算符, 355
  - 委托创建, 316
  - 委托调用, 678
  - 描述, 685
  - foreach 语句, 427
  - throw 语句, 436
  - 拆箱转换, 159
- 数值转换
  - 显式, 205-207
  - 隐式, 197
- 数值提升, 244-246
- Object 类, 141, 154
- 对象变量, 12-13
- 对象
  - 创建表达式
    - 确定赋值规则, 187
    - new 运算符, 305-307
  - 释放, 22
  - 描述, 139
  - 初始化器, 307-310
  - 作为实例类型, 153





- 已弃用特性，705-706
- 八进制字面量，77
- OnChanged 方法，42, 48
- 一维数组，54
- 开放类型，162
- 操作数，13, 238
- Operation 类，35-36
- 运算符表示法，241
- 运算符，13, 42, 49, 84-85
  - 算术运算符。另请参阅 算术运算符
  - 赋值运算符，16, 389
    - 复合，393-394
    - 事件，394-395
    - 简单，390-393
  - 二元运算符。另请参阅 二元运算符
  - 条件运算符，361-363
  - 转换运算符，575-578, 759
  - 声明，571-573
  - 枚举，668-669
  - 在 ID 字符串格式中，759
  - 调用，254
  - 词法语法，773
  - 提升的，246-247
  - 逻辑运算符，355-357
  - 空合并运算符，360-361
  - 数值提升，244-246
  - 运算符 !，49
  - 运算符 ==，49-50
  - 重载，240-243
  - 概述，238
  - 优先级和结合性，238-240
  - 关系运算符。另请参阅 关系运算符
  - 移位运算符，343-344
  - 类型测试运算符，352-353
  - 一元运算符。另请参阅 一元运算符
- 可选参数，522, 585-586
- 语法表示法中的可选符号，66
- OR 运算符，15
- 顺序
  - 声明，103
  - 执行，137-138
  - orderby 子句，375, 380-384
- Out 属性，553
- 外部变量，369-373
- OutOfMemoryException 类，313, 316, 339, 685
- 输出参数，30, 173, 526-527
- 输出安全类型，636
- 类型推断中的输出类型，263
- 输出不安全类型，636
- 溢出检查上下文，322-325, 443
- OverflowException 类
  - 加法，338
  - 数组，313
  - checked 运算符，323-324
  - decimal 类型，150
  - 声明，666
  - 除法，335
  - 自增和自减运算符，329
  - 乘法，332-333
  - 余数运算符，366
- 溢出解析
  - 匿名函数，368
  - 函数成员，270-275
- 重载运算符，13
  - 目的，238
  - 移位，343
- 重载
  - 索引器，47
  - 方法，38-40
  - 运算符，240-243
  - 签名，38, 117-120
- 被重写的基方法，535
- 重写事件，566
- 重写索引器，567
- 重写方法，535-537
- 重写
  - 事件声明，566
  - 方法，35
  - 属性访问器，46, 557
  - 属性声明，557-558

## P

- 指针填充，727
- Paint 方法，56, 539
- Pair 类，24
- 成对声明，575
- <para> 标记，748
- 段落分隔符字符，69
- <param> 标记，742, 748
- 参数列表，变体类型，635-637
- 参数
  - 匿名函数，365
  - 数组，528-531
  - 特性，690-691
  - 入口点，99
  - 函数成员调用，255-256
  - 索引器，46-47, 567-568
  - 实例构造函数，581, 585-586
  - 方法，29-32
    - 声明，522-525
    - 类型，524-531
  - 可选，585-586
  - 输出，173, 526-527
  - 在重载中，117-118
  - 引用，172, 525-526
  - 类型。另请参阅 类型参数值，171, 525
- <paramref> 标记，749
- params 修饰符，31-32, 528-531
- 括号 ()
  - 匿名函数，365
  - 在语法表示法中，66
  - 在 ID 字符串格式中，755
  - 用于运算符优先级，240
- 带括号的表达式，283
- 分部方法，541
- partial 修饰符，471
  - 接口，634
  - 结构体，609
  - 类型，481-482
- 分部类型，471
  - 特性，482-483
  - 基类，484
  - 基接口，484
  - 成员，485
  - 方法，486-490
  - 修饰符，483
  - 名称绑定，490
  - 概述，481-482
  - 类型参数和约束，483-484
- 模式，查询表达式，387-389
- 百分号 (%)
  - 赋值运算符，389
  - 余数运算符，336-337
- 句点 (.)
  - 基访问，302
  - 成员，105
- <permission> 标记，749
- 允许的用户定义转换，214-215
- 阶段，类型推断，262
- 加号 (+) 运算符，326
- 加号 (+)
  - 加法，337-340
  - 赋值运算符，389
  - 自增运算符，303-305, 328-330
  - 指针，725
- Point 类
  - 基类，25
  - 坐标，308
  - 声明，22
  - 实例化对象，51
  - 属性，554
  - 源代码，760-762
- Point 结构体，611-612
  - 赋值运算符，391-392
  - 默认值，613
  - 字段初始化器，616-618
  - 实例化对象，51-52
- Point3D 类，25
- 指针
  - 算术，725-726
  - 数组，719-720
  - 转换，717-720
  - 元素访问，723
  - 在表达式中，720-727
  - 用于固定变量，728-733
  - 函数，671
  - 间接寻址，716, 721
  - 成员访问，721-722
  - 运算符
    - 取地址，724-725
    - 比较，726
    - 自增和自减，725
    - sizeof，727
  - 类型，713-716
  - 不安全，7, 709
  - 带有指针的变量，716-717
- 多态性，22, 26
- Pop 方法，4-5
- 位置参数，690-691
- 后缀自增和自减运算符，303-305
- #pragma 指令，96
- #pragma warning 指令，96-97
- 运算符优先级，13, 238-240
- 前缀自增和自减运算符，328-330
- 预处理指令
  - 条件编译，87, 90-93
  - 声明，88-89
  - 诊断，93-94
  - 词法语法，774-777
  - 行，95-96
  - 概述，85-87
  - pragma，96-97
  - 预处理表达式，87-88
  - 区域，94
- 预处理表达式，87-88
- 主要表达式
  - 匿名方法，326
  - checked 和 unchecked 运算符，322-325
  - 默认值，325
  - 元素访问，298-301
  - 形式，278-279
  - 调用，288-298
  - 字面量，279
  - 成员访问，283-288
  - new 运算符在
    - 匿名对象，317-319
    - 数组，312-315
    - 集合初始化器，310-312
    - 委托，315-317
    - 对象初始化器，307-310
    - 对象，305-307
  - 带括号的，283
  - 后缀自增和自减运算符，303-305
  - 简单名称，279-283
  - this 访问，301-302
  - typeof 运算符，319-322
- 主要运算符，14
- PrintColor 方法，58
- 私有可访问性，23-24, 107
- 私有构造函数，584-585
- 产生式，语法，65
- Program 类，47, 602-603, 614-615
- 程序结构，4-6
- 程序，4, 65
- 投影初始化器，319
- 提升，数值，244-246
- 传播，异常，437
- 属性
  - 访问，252
  - 可访问性，555-556
  - 自动实现的，553-555
  - 声明，545-546
  - 示例，42
  - 在 ID 字符串格式中，754, 758
  - 索引器，568
  - 接口，641-642
  - 为属性保留的成员名称，504-505
  - 概述，43-46
  - 静态和实例，546
- 属性访问器，46
  - 声明，547
  - 概述，547-553
  - 类型，553
- 受保护的可访问性
  - 声明，107
  - 实例成员，113-116
  - internal，23-24, 107
- 公共可访问性，23-24, 107
- 标点符号
  - 词法语法，773
  - 列表，84-85
- PurchaseTransaction 类，92
- Push 方法，4

## Q

- 限定符，别名，464-466
- 查询表达式
  - 歧义，376
  - 概述，373-375
  - 模式，387-389
  - 转换，376-387
- 问号 (?)
  - 空合并运算符，360-361
  - 三元运算符，191, 361-362
- 用于字符的引号 ("), 80-81

## R

- \r 转义序列，81
- 范围变量，375, 379
- 数组秩，54, 625-626
- 可达性
  - 块，401
  - do 语句，421
  - for 语句，424
  - 带标签的语句，406-407
  - 概述，400-402
  - return 语句，435
  - 语句列表，403
  - throw 语句，437
  - while 语句，420-421
- 只读字段，27-28, 511-513
- 只读属性，45, 549-550, 554
- 读写属性，45, 549-550
- readonly 修饰符，27, 511
- ReadOnlyPoint 类，554
- 读取，volatile，514
- 实数字面量，78-79
- ReAlloc 方法，739
- 注释推荐标记，743-753
- Rectangle 类，308-309
- Rectangle 结构体，392
- ref 修饰符，30
- 引用转换
  - 显式，208-210
  - 隐式，199-201
- 引用参数，29-30, 172, 525-526
- 引用类型
  - 数组，53, 155
  - 类，153-154
  - 约束，476
  - 委托，155
  - dynamic，154
  - 相等运算符，349-351
  - 接口，155
  - object，154
  - string，154
- 引用
  - 按引用传递参数，29-30
  - 变量，192-193
- 引用静态类类型，470-471
- 指针的引用类型，713
- 区域指令，94
- 普通字符串字面量，81-82
- 接口重新实现，659-660
- 关系运算符
  - 布尔值，348
  - 十进制数，348
  - 委托，351-352
  - 描述，15
  - 枚举，348
  - 整数，346
  - 提升的，247
  - 概述，344-345
  - 引用类型，349-351
  - 字符串，351
- 释放语义，514
- 余数运算符，336-337
- <remarks> 标记，750
- remove 访问器
  - 特性，695
  - 事件，49, 564
- RemoveEventHandler 方法，565
- 移除委托，342
- 必需参数，522
- 保留特性
  - AttributeUsage，700
  - Conditional，701-705
  - Obsolete，705-706
- 类成员保留名称，504-506
- Reset 方法，604
- 重置
  - 函数成员，270-275
  - 运算符重载，38, 243
- 资源，using 语句用于，445-449
- return 语句
  - 确定赋值规则，182-183
  - 示例，19
  - 方法，33
  - 概述，435
  - 带 yield，449-452
- 返回类型
  - 入口点，100
  - 推断的，267-269
  - 方法，28, 521-522
  - <returns> 标记，750
- 右结合运算符，239
- 右移运算符，343-344





- 舍入, 150
- 确定赋值规则, 178-192
- 枚举器对象的运行状态, 593-596
- 运行时进程
  - 参数列表求值, 257-259
  - 数组创建, 313
  - 特性实例检索, 699
  - 绑定, 235
  - 委托创建, 316
  - 函数成员调用, 276-277
  - 递增和递减运算符, 304
  - 对象创建, 306-307
  - 前缀递增和递减操作, 329
  - 拆箱转换, 160
- 运行时类型, 35, 532
- RuntimeWrappedException 类, 439

### S

- sbyte 类型, 9
- 作用域
  - 别名, 459-460
  - 特性, 694
  - 与声明空间的对比, 101
  - 局部变量, 410
  - 用于名称隐藏, 124-127
  - 概述, 120-124
- 密封访问器, 557
- 密封类, 469, 474-475
- 密封事件, 566
- 密封索引器, 567
- 密封方法, 537-538
- sealed 修饰符, 469, 537-538
- 特性节, 692
- <see> 标记, 751
- <seealso> 标记, 751-752
- select 子句, 375, 378, 384-385
- 选择语句, 413
  - if, 413-414
  - switch, 414-419
- 分号
  - 访问器, 548
  - 接口标识符, 642
  - 方法体, 544
  - 命名空间声明, 454
- 查询表达式中的序列, 375
- set 访问器
  - 用于特性, 695
  - 已定义, 45
  - 描述, 557
  - 使用, 547-550
- SetItems 方法, 56
- SetNextSerialNo 方法, 34
- SetText 方法, 56
- Shape 类, 539
- 移位运算符
  - 描述, 15
  - 概述, 343-344
- 短路逻辑运算符, 358
- short 类型, 9-10, 144
- ShowHelp 方法, 62
- 副作用
  - 与访问器, 552
  - 与执行顺序, 137-138
- 签名
  - 匿名函数, 365-366
  - 索引器, 568
  - 方法, 28, 521
  - 运算符
    - 二元, 575
    - 转换, 578
    - 一元, 573
  - 在重载中, 8, 117-120
- 有符号整型, 8-9
- 简单赋值
  - 确定赋值规则, 188
  - 运算符, 389
  - 概述, 390-393
- 简单表达式赋值规则, 186
- 简单名称
  - 在主表达式中, 279-283
  - 与类型名称, 286-287
- 简单类型, 8, 140-144
- 一维数组
  - 已定义, 625
  - 示例, 54
  - 初始化器, 631
- 单行注释, 69-70, 741-742
- 用于字符的单引号 ('), 80-81
- 单用特性类, 688

- SizeOf 方法, 739
- sizeof 运算符, 727
- 斜杠 (/)
  - 赋值运算符, 389
  - 注释, 69–70, 741-742
  - 除法, 334-335
- Slice 方法, 542-543
- 源文件
  - 编译, 6
  - 描述, 65
  - Point 类, 760-762
- 转换中的源类型, 215
- SplitPath 方法, 527
- SqlBoolean 结构体, 621
- SqlInt32 结构体, 621
- 方括号 ([])
  - 数组, 11, 54
  - 特性, 692
  - 索引器, 46
  - 指针, 716, 723
- Square 方法, 60
- Squares 类, 33
- 堆栈
  - 分配, 736-738
  - 上的值, 7
- Stack 类, 4-5, 597-598
- stackalloc 运算符, 716, 736-738
- StackOverflowException 类, 686, 737
- 标准转换, 213-214
- 应用程序启动, 99-100
- 语句列表, 403-404
- 语句, 399-400
  - 块, 402-404
  - checked 和 unchecked, 443
  - 声明, 407-412
  - 确定赋值规则, 179
  - 空语句, 404-406
  - 终点和可达性, 400-402
  - 表达式语句, 17, 179, 412-413
  - 在语法表示法中, 66
  - 迭代语句, 420
    - do, 421
    - for, 422-423
    - foreach, 423-429
    - while, 420-421
  - 跳转语句, 429-431
    - break, 431
    - continue, 432
    - goto, 433-434
    - return, 435
    - throw, 436-437
  - 标记语句, 406-407
  - lock, 443-445
  - 概述, 16-21
  - 选择语句, 413
    - if, 413-414
    - switch, 414-419
  - 语法, 788-793
  - try, 438-443
  - using, 445-449
  - yield, 449-452
- 确定赋值状态, 178
- 静态绑定, 234-235
- 静态类, 470-471
- 静态构造函数, 42
  - 在类与结构体中, 619
  - 概述, 586-589
- 静态事件, 565
- 静态字段, 26, 510-511
  - 用于常量, 512-513
  - 初始化, 515-519
  - 只读, 511-513
- 静态成员, 22, 496-498
- 静态方法, 28
  - 垃圾回收, 133
  - 与实例方法的对比, 33-34, 531
- static 修饰符, 470-471
- 静态属性, 546
- 静态变量, 170, 510-511
- 终止状态代码, 100
- String 类, 39-40, 154
- string 类型, 9, 154
- StringFromColor 方法, 667
- StringListEvent 方法, 639
- 字符串
  - 串联, 339
  - 相等运算符, 351
  - 文本, 81-84
  - 空终止, 733
  - switch 控制的类型, 418

- 结构体
  - 赋值, 612
  - 装箱和拆箱, 613-616
  - 与类的对比, 610-619
  - 构造函数, 617-618
  - 声明, 608-609
  - 默认值, 612-613
  - 析构函数, 619
  - 示例
    - 数据库布尔类型, 622-623
    - 数据库整数类型, 619-621
    - 在字段初始化器中, 616-617
  - 继承, 612
  - 实例变量, 171
  - 由结构体实现的接口, 57
  - 成员, 105-106, 609
  - 概述, 50-53, 607
  - 语法, 803-804
  - 中的 this 访问, 616
  - 类型, 6, 8, 10-11, 143
  - 值语义, 610-612
- 减法运算符, 340-342
- 数值后缀, 76-79
- <summary> 标记, 742, 752
- SuppressFinalize 方法, 101
- 挂起状态, 593-596
- Swap 方法, 29
- switch 语句
  - 确定赋值规则, 180
  - 示例, 18
  - 概述, 414-419
  - 可达性, 402
- 语法, 67
  - 数组, 804-805
  - 特性, 807-809
  - 基本概念, 777
  - 类, 794-803
  - 委托, 807
  - 枚举, 806-807
  - 表达式, 779-788
  - 接口, 805-806
  - 命名空间, 793-794
  - 语句, 788-793
  - 结构体, 803-804
  - 类型, 777-779
  - 变量, 779
- 系统级异常, 682
- System 命名空间, 143

### T

- \t 转义序列, 81
- 制表符转义序列, 81
- 用于注释的标记, 743-753
- 转换中的目标类型, 215
- 目标
  - goto, 433-434
  - 跳转, 430
- 终结符, 65-66
- 应用程序终止, 100-101
- 行终结符, 68-69, 767
- 三元运算符, 238, 361-363
- TextReader 类, 449
- TextWriter 类, 449
- this 访问
  - 类与结构体的对比, 616
  - 索引, 46
  - 实例构造函数, 585-586
  - 嵌套类型, 500-501
  - 概述, 301-302
  - 属性, 546
  - 静态方法, 33
- 线程安全的委托, 677
- 三维数组, 54
- 抛出点, 437
- throw 语句
  - 确定赋值规则, 182
  - 示例, 20
  - 用于异常, 683
  - 概述, 436-437
- 波浪号 (~)
  - 按位取补, 328
  - 转换, 759
- 绑定时间, 235
- ToInt32 方法, 542
- 标记
  - 标识符, 72-74
  - 关键字, 74-75
  - 词法语法, 769
  - 文本, 76–84
  - 运算符, 84–85
  - Unicode 字符转义序列, 71–72
- ToString 方法, 339
  - 与装箱, 614–615
  - DBBool, 623
  - DBInt, 621
  - Point, 761–762
- Translate 方法, 761
- 查询表达式中的转换, 376–387
- 查询表达式中的透明标识符, 377, 385–387
- Tree 类, 602–603
- 表达式树类型, 165–166
- Trig 类, 585
- true 值, 76
- try 语句
  - 确定赋值规则, 183–185
  - 示例, 20
  - 用于异常, 684–685
  - 与 goto 连用, 434
  - 概述, 438–443
- TryParse 方法, 527
- 二维数组
  - 分配, 54
  - 初始化器, 631
- 类型转换, 59
- 类型推断, 259–270
- 类型名称, 127–130
  - 完全限定, 131
  - 相同, 286–287
- 类型参数, 139
  - 类声明, 24–25, 471–472
  - 约束, 475–481
  - 转换, 211–212
  - 隐式转换, 203–204
  - 概述, 164–165
  - 分部类型, 483–484
- 类型安全设计, 1
- 类型测试运算符
  - as, 353–355
  - 描述, 15
  - is, 352–353
- TypeInitializationException 类, 684, 686
- typeof 运算符
  - 与指针, 713
  - 主表达式, 319–322
- <typeparam> 标记, 753
- <typeparamref> 标记, 753
- 类型
  - 别名, 456–461
  - 特性参数, 691
  - 装箱和拆箱, 156–158
  - 构造类型, 160–164, 493–494
  - 声明, 10, 464
  - dynamic, 166–167
  - 在 ID 字符串格式中, 754–756
  - 导入, 461–463
  - 实例, 492
  - 嵌套, 464, 498–504
  - 可空类型。另请参阅 可空类型
  - 概述, 6–13, 139
  - 分部。另请参阅 分部类型
  - 指针。另请参阅 指针
  - 引用类型。另请参阅 引用类型
  - 语法, 777–779
  - 底层, 58–59, 151
  - 值类型。另请参阅 值类型

### U

- uint 类型, 10
- ulong 类型, 10
- 一元运算符, 326
  - 强制转换表达式, 330–331
  - 描述, 14, 238
  - 在 ID 字符串格式中, 759
  - 提升, 246
  - 负号, 327
  - 数值提升, 244
  - 重载决议, 242–243
  - 可重载, 240–241
  - 概述, 573–574
  - 正号, 326
  - 前缀递增和递减, 328–330
- 未赋值的变量, 177
- 未绑定类型, 160, 162





- 拆箱转换
  - 描述，210
  - 概述，158-160

- 拆箱操作
  - 在类与结构体中，613-616
  - 示例，12

- unchecked 语句
  - 确定赋值规则，179
  - 示例，20
  - 概述，443
  - 在主表达式中，322-325

- #undef 指令，87-89

- 未定义的条件编译符号，87

- 底层类型
  - 枚举，58-59, 664
  - 可空，151

- 标识符的下划线字符 (_)，72-74

- Unicode 字符
  - 转义序列，71-72
  - 词法语法，67, 769
  - 用于字符串，9

- Unicode 规范化形式 C，73

- 统一类型系统，1

- 唯一性
  - 别名，466
  - 接口实现，650-652

- 非托管类型，713

- 不可达语句，400

- 不安全代码，709
  - 上下文，710-713
  - 动态内存分配，738-740
  - 固定大小缓冲区，733-736
  - fixed 语句，728-733
  - 语法扩展，809-812
  - 指针
    - 数组，719-720
    - 转换，717-720
    - 在表达式中，720-727
    - 支持，7
    - 类型，713-716
  - 栈分配，736-738
  - unsafe 修饰符，710-713

- 无符号整型，8-10

- 解包非可空值类型，152

- 上界类型推断，265-266

- 用户定义的转换，214
  - 求值，215-216
  - 显式，213, 218-219
  - 隐式，204, 217
  - 提升的运算符，215
  - 概述，575-578
  - 允许，214-215

- 用户定义的运算符
  - 候选，243
  - 条件逻辑，359-360

- ushort 类型，10

- using 指令
  - 用于别名，458-461
  - 确定赋值规则，185-186
  - 示例，21
  - 用于导入类型，461-463
  - 概述，445-449, 457
  - 目的，3

## V

- \v 转义序列，81

- Value 方法，620

- 值参数，29, 171, 525

- Value 属性，152

- <value> 标记，752

- 值类型
  - bool，150-151
  - 约束，476
  - 内容，13
  - decimal，149-150
  - 默认构造函数，141-142
  - 描述，8
  - 枚举，151
  - 浮点型，146-149
  - 整型，145-146
  - 可空，151-152
  - 概述，140-141
  - 简单类型，143-144
  - 存储，7
  - struct，143

- 值
  - 数组类型，626
  - 类与结构体，610-612
  - 默认值，141
  - 类与结构体，612-613
  - 初始化，175-176
  - 枚举，668-669
  - 表达式，233
  - 字段，510-511
  - 局部常量，412
  - 变量，169, 175-176, 408-409

- ValueType 类，141, 612

- VariableReference 类，35-36

- 变量，169
  - 匿名函数，369-373
  - 数组元素，171
  - 声明，175, 407-411
  - 默认值，175-176
  - 确定赋值。另请参阅 确定赋值
  - 赋值
    - 固定地址，728-733
    - 固定和可移动，716-717
    - 初始化器，516-519, 581
  - 实例，170-171, 510-511
  - 局部，173-175
  - 在方法中，32-33
  - 名称，170
  - 输出参数，173
  - 概述，12-13
  - 查询表达式，375, 379
  - 引用参数，172
  - 引用，192-193
  - 作用域，124-125, 410
  - 静态，170, 510-511
  - 语法，779
  - 值参数，171

- 变体类型参数列表，635-637

- 逐字标识符，74

- 逐字字符串常量，81-83

- 版本控制
  - 常量，512-513
  - 描述，1

- 垂直线 (|)
  - 赋值运算符，389
  - 确定赋值规则，189-190
  - 逻辑运算符，355-359
  - 预处理表达式，87

- 垂直制表符转义序列，81

- 垂直异常，686

- 文档查看器，741

- 虚访问器，46, 557-559

- 虚事件，566

- 虚索引器，567

- 虚方法
  - 描述，236
  - 概述，35-38
  - 使用，532-534

- 作用域中的可见性，120, 124

- void 类型和值
  - 入口点方法，100
  - 事件，564
  - 指针，714
  - 返回，28, 33
  - 与 typeof 一起使用，320

- 易变字段，514-515

## W

- WaitForPendingFinalizers 方法，136

- #warning 指令，94

- 警告，预处理指令，96-97

- where 子句
  - 查询表达式，380-384
  - 类型参数约束，163, 476

- while 语句
  - 确定赋值规则，181
  - 示例，18
  - 概述，420-421

- 空白字符
  - 在注释中，742
  - 定义，70-71
  - 在 ID 字符串格式中，754
  - 词法语法，769

- Win32 组件互操作性，707

- workCompleted 方法，47

- Worker 类，47-48

- 包装非可空值类型，152

- Write 方法，31

- 只写属性，45, 549-550, 554

- WriteLine 方法，3, 31, 136

- 写入，易变，514

## X

- \ 转义序列，80

- XAttribute 类，696-697

- XML (可扩展标记语言)，741-742, 762-765

- XOR 运算符，15

## Y

- yield 语句
  - 确定赋值规则，186
  - 示例，20
  - 概述，449-452

- yield break，594-595

- yield return，594-595

- Yield 类型迭代器，592

## Z

- 零值，146-148

