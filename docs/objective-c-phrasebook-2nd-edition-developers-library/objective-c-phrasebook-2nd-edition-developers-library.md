# Objective-C 短语手册（第2版）（开发者文库）





![](img/b2aed84253545912fe54d481098d45a0_0_0.png)


本页故意留空

## 关于作者

大卫·奇斯纳尔是一名自由撰稿人和顾问。在攻读博士学位期间，他联合创立了 Étoilé 项目，该项目旨在基于 GNUstep（OpenStep 和 Cocoa API 的开源实现）构建开源桌面环境。他是 GNUstep 的活跃贡献者，也是 GNUstep Objective-C 2 运行时库及 Clang 编译器中相关编译器支持的原始作者和维护者。完成博士学业后，大卫在学术界待了一段时间，研究编程语言的历史。当他意识到校外也有同样美丽的海景，且无需完成大量文书工作时，他终于离开了学术界。他偶尔会回来参与涉及动态语言语义建模的项目。大卫对 Objective-C 非常熟悉，既参与过使用该语言的项目，也参与过该语言本身的实现工作。他还曾在 Objective-C 运行时之上实现过其他语言（包括 Smalltalk 方言和 JavaScript），使得这些语言之间的代码可以混合使用，而无需桥接。在不写作或编程时，大卫喜欢跳阿根廷探戈和古巴萨尔萨舞，打羽毛球和极限飞盘，以及做饭。




## Acknowledgments

When writing a book about Objective-C, the first person I should thank is Nicolas Roard. I got my first Mac at around the same time I started my PhD and planned to use it to write Java code, not wanting to learn a proprietary language. When I started my PhD, I found myself working with Nicolas, who was an active GNUstep contributor. He convinced me that Objective-C and Cocoa were not just for Macs and that they were both worth learning. He was completely right: Objective-C is a wonderfully elegant language, and the accompanying frameworks make development incredibly easy.

The next person to thank is Fred Kiefer. Fred is the maintainer of the GNUstep implementation of the AppKit framework. He did an incredibly thorough (read: pedantic) technical review of this book, finding several places where things were not explained as well as they could have been. If you enjoy reading this book, then Fred deserves a lot of the credit.

Finally, I need to thank everyone else who was involved in bringing this book from my text editor to your hands, especially Mark Taber who originally proposed the idea to me.

## We Want to Hear from You

As the reader of this book, _you_ are our most important critic and commentator. We value your opinion and want to know what we're doing right, what we could do better, what areas you'd like to see us publish in, and any other words of wisdom you're willing to pass our way.

You can email or write me directly to let me know what you did or didn't like about this book—as well as what we can do to make our books stronger.

_Please note that I cannot help you with technical problems related to the topic of this book, and that due to the high volume of mail I receive, I might not be able to reply to every message._

When you write, please be sure to include this book's title and author as well as your name and phone or email address. I will carefully review your comments and share them with the author and editors who worked on the book.

- E-mail: mark.taber@pearson.com
- Mail: Mark Taber
- Associate Publisher
- Addison Wesley Publishing
- 800 East 96th Street
- Indianapolis, IN 46240 USA

## Reader Services

Visit our website and register this book at informit.com/aw for convenient access to any updates, downloads, or errata that might be available for this book.

## Introduction

Blaise Pascal once wrote, “I didn’t have time to write a short letter, so I wrote a long one instead.” This phrasebook, at under 350 (small) pages, is the shortest book I’ve written, and trying to fit everything that I wanted to say into a volume this short was a challenge.

When Mark Taber originally suggested that I write an Objective-C Phrasebook, I was not sure what it would look like. A phrasebook for a natural language is a list of short idioms that can be used by people who find themselves in need of a quick sentence or two. A phrasebook for a programming language should fulfil a similar role.

This book is not a language reference. Apple provides a competent reference for the Objective-C language on the `http://developer.apple.com` site. This is not a detailed tutorial; unlike my other Objective-C book, Cocoa Programming Developer’s Handbook, you won’t find complete programs as code examples. Instead, you’ll find very short examples of Objective-C idioms, which hopefully you can employ in a wide range of places.

One of the most frustrating things in life is finding that code examples in a book don’t actually work. There are two sorts of code listings in this book. Code on a white background is intended to illustrate a simple point. This code may depend on some implied context and should not be taken as working, usable examples.

The majority of the code you will find in this book is on a gray background. At the bottom of each of these examples, you will find the name of the file that the listing was taken from. You can download these from the book's page on InformIT's website: http://www.informit.com/title/0321743628

### A Note About Typesetting

This book was written in Vim, using semantic markup. From here, three different versions are generated. Two are created using pdflatex. If you are reading either the printed or PDF version, then you can see one of these. The only difference between the two is that the print version contains crop marks to allow the printer to trim the pages.

The third version is XHTML, intended for the ePub version. This is created using the EtoileText framework, which first parses the LaTeX-style markup to a tree structure, then performs some transformations for handling cross-references and indexing, and finally generates XHTML. The code for doing this is all written in Objective-C.

If you have access to both, you may notice that the code listings look slightly nicer in the ePub edition. This is because ÉtoileText uses SourceCodeKit, another Étoile framework, for syntax highlighting. This uses part of Clang, a modern Objective-C compiler, to mark up the code listings. This means that ranges of the code are annotated with exactly the same semantic types that the compiler sees. For example, it can distinguish between a function call and a macro instantiation.

You can find all of the code for doing this in the Étoile subversion repository: http://svn.gna.org/viewcvs/etoile/trunk/Etoile/

### The Objective-C Philosophy

To understand Objective-C, you need to understand the philosophy behind its creation. Unlike C++, D, or Java, which were designed to be new, C-like languages, Objective-C is a hybrid language. It is a pure superset of C, meaning that every valid C program is also a valid Objective-C program, but it also allows some Smalltalk-like syntax and semantics.

One of the designers of Objective-C, Tom Love, described the square bracket syntax as a signpost reminding you that you were leaving C and entering “object land.” The original idea behind Objective-C was a way of packaging C libraries that encouraged loose coupling between components.

One of the fundamental design decisions in Objective-C was that there should be no magic. All of the details of the implementation are exposed to the programmer. Unlike C++, where the details of the vtable are private, Objective-C lets you inspect and modify everything about objects and classes.

With older runtime libraries, Objective-C classes were represented by C structures with a public definition. You could modify them directly, or even create new ones and register them with the runtime system. With newer ones, these structures are private and there is a set of public functions for manipulating them as opaque types.

## Understanding the Object Model

Objective-C has a Smalltalk-like object model. If you come from Java, you will find this very easy to understand. If you come from a Simula-family language, such as C++, you may find it a bit more difficult.

Alan Kay described the idea of objects as a simple exercise in reduction. When solving a problem, you want to decompose it into simple parts. The simplest thing that can run a part of a program is the same thing that can run the whole of a program: a computer. Objects, in Alan Kay’s vision, are simple models of computers that communicate by exchanging messages.

This is exactly how objects in Objective-C, and its parent Smalltalk, behave. They are isolated parts of a program that pass messages between each other. Typically, these messages are delivered synchronously, so they behave a bit like a function call, but it's important to realize that they are different.

Messages are a higher level of abstraction than function calls. A function call is very simple. On many architectures it is a single instruction. On more RISC-like architectures, you push the return address onto the stack and then jump. In all cases, the destination address is fixed.

When you send a message, it is entirely up to the receiver how to handle it. The most typical way is to invoke the method with the same name as the message, but there are other alternatives. Proxy objects may forward the message to another object, and they may perform some substitution on the message arguments before they do.

Simula did not use the term “object orientation,” but a lot of Simula-like languages that postdate Smalltalk have adopted the term, leading to some confusion. Languages in this family, such as C++, use virtual function tables (vtables) to implement something that is superficially similar.

A Simula-style object contains a pointer to its vtable, or vtables if it has superclasses. When you call a virtual function, the compiler creates an offset into the vtable and then a call to the function at this offset.

One of the side effects of this difference is



Objective-C 和 C++ 中的指针转换具有非常不同的语义。在 Objective-C 中，当你将一个对象类型的指针转换为另一种类型时，不会生成任何代码。转换只是对编译器类型检查器的一种提示。然而在 C++ 中，指针转换会执行一些指针运算，以便接收转换后指针的代码能在正确的位置找到 vtable。这意味着在 Objective-C 中你可以将任何对象类型转换为任何其他对象类型，而在 C++ 中你需要使用一种特殊的转换。

这一区别非常重要。在 Objective-C 中，影响方法查找的唯一因素是对象的类型。在 C++ 和其他 Simula 家族语言中，查找还受编译器认为对象类型的影响。

## 两种类型系统的故事

让初次接触 Objective-C 的人感到困惑的一点是，它拥有两种类型系统。如果你将最初的实现视为一个预处理器，这就很容易理解了。Objective-C 预处理器会执行类似 StrongTalk 的类型检查，然后 C 编译器会执行 C 类型检查。

1. StrongTalk 是 Smalltalk 的一种方言，添加了可选的静态类型检查。创建该语言的团队后来去从事 Java 工作。值得注意的是，尽管 StrongTalk 是最快的 Smalltalk 实现之一，但编译器并未使用静态类型信息进行优化。

C 具有结构类型系统。原始类型的类型等价性基于两个类型是否具有相同的表示。复杂类型永远不会被视为等价。

Objective-C 添加了一种代数类型系统。对象的类型由其签名定义：即它声明将响应的消息。你可以隐式地将 Objective-C 对象转换为其超类，因为它保证能响应超类理解的所有消息。

你可以显式地将对象转换为其他类型。例如，你可以将字典对象转换为数组对象。只要之后只发送字典和数组都理解的消息，这就会起作用。

## C 即 Objective-C

Objective-C 最重要的特性之一是它是 C 的纯超集。你可以把 C 看作是嵌入 Objective-C 中用于底层任务的领域特定语言，把 Smalltalk 的一个子集看作是嵌入 Objective-C 中用于高层任务的领域特定语言。

使用纯 C 解决问题没有任何问题。很多人在学习 Objective-C 时犯的一个错误是认为他们必须停止使用 C。对于很多事情，C 的解决方案是正确的。

注意：Objective-C 还有一个姐妹语言 Objective-C++，它与 C++ 的关系就像 Objective-C 与 C 的关系一样。Objective-C++ 是 C++ 的纯超集，允许你从 Objective-C 对象调用 C++ 代码，反之亦然。由于它们具有非常不同的对象模型，你不能用 C++ 子类化 Objective-C 类，反之亦然；但是，你可以将 Objective-C 对象的指针用作 C++ 对象中的字段，并将 C++ 对象的指针用作 Objective-C 对象中的实例变量。

你可以在 Cocoa 框架中看到这一点。并非所有东西都是对象。如果你请求字符串中的字符范围，你将使用 NSRange 结构。这是一个 C 结构——不是 Objective-C 对象——包含一个位置和一个长度。点、矩形和其他几个东西以类似的方式表示。如果这些是对象，那么它们将使用更多内存，使操作它们变得更慢，并且不会真正获得任何灵活性。

Ingalls 面向对象测试指出，你应该能够创建一种新的整数类型，并使用它来在屏幕上定位窗口。Objective-C 未通过此测试，但在现实世界中这不是一个非常有用的示例，因为大多数时候设计新的整数类型会破坏许多期望整数具有标准行为的东西。

2. 以 Smalltalk 的设计师之一丹·英格尔斯（Dan Ingalls）命名，他提出了该测试。

在 Objective-C 中，在没有用武之地的情况下，你不必使用诸如晚期绑定和多态之类的动态行为。

## 语言与库

对于非常动态的语言，很难在语言和库之间划清界限。在 Smalltalk 中，语言中没有 if 语句的等价物。标准库定义了 True 和 False 单例类，它们响应以闭包作为参数的 -ifTrue: 消息。所有复杂的流程控制结构，例如循环或枚举，都是以此为基础实现的。

Objective-C 从 C 继承了流程控制，但所有动态行为都由运行时库提供。这与 C 或 C++ 不同。你可以编译不调用 libc 或 libstdc++ 中任何函数的独立 C 或 C++。然而，每个不是纯 C 程序的 Objective-C 程序都必须链接 libobjc 才能工作。

该库传统上提供三个类：一个简单的根类、一个用于常量字符串的类和一个用于协议的类。第一个提供包括对象分配在内的功能，这些功能在 C++、Java 和类似环境中是语言的一部分。另外两个是编译器可能生成的类。

大多数时候，你不会使用这些类中的任何一个。过去十年或二十年编写的几乎所有 Objective-C 代码都使用 OpenStep Foundation 框架的一个实现。OpenStep 是 NeXT 和 Sun 共同制定的规范，旨在为跨平台应用程序开发提供现代面向对象框架。NeXT 在其 OPENSTEP 操作系统和 Windows NT 上实现了它，而 Sun 则为 Solaris 提供了一个实现。稍晚些，GNU 项目提供了第三个实现：GNUstep。

OpenStep 定义了两个框架：Foundation Kit 和 Application Kit，通常简称为 Foundation 和 AppKit。Foundation Kit 提供开发者为所有应用程序所需的核心功能，例如集合类、运行循环、通知传递、OS 抽象等等。Application Kit 在此基础上构建，为构建图形应用程序提供额外支持。

Sun 的实现在初始发布后没有得到多少开发。几年后，Apple 收购了 NeXT 并将 OpenStep 环境重命名为 Yellow Box，将其作为开发环境在 Rhapsody 和 Windows 上发布。随着 OS X 的发布，它再次被重命名，这次为 Cocoa。

GNUstep 项目仍在积极开发中，但现在跟踪 Apple 对 OpenStep 规范的增强，以及核心规范。这意味着 Foundation 框架几乎可以在任何地方使用，尽管 GNUstep 实现中缺少一些最新的类和方法。你可以将 Foundation 框架视为 Objective-C 标准库。它提供了非平凡程序所需的许多功能。Objective-C 2 的几个功能专门设计用于与 Foundation 配合使用。你可以在没有 Foundation 的情况下使用它们，但前提是你实现了等价的东西。

## Objective-C 的历史

“面向对象”一词由艾伦·凯在 1960 年代创造，Smalltalk 是他和其他人创建的用于演示这种编程风格的语言。Smalltalk 在 1970 年代开发，最广泛使用的版本于 1980 年发布。然而，Smalltalk 非常慢。要正常运行它，你需要一台强大的计算机，例如配备 512KB 内存和理想情况下至少 2MHz 处理器的 Xerox Alto。Brad Cox 喜欢 Smalltalk 的想法，但想要一种他可以在人们负担得起的计算机上使用的语言。他的想法是将 Smalltalk（一种鼓励封装、松耦合和代码重用的高级语言）与 C 结合起来。C 处于光谱的另一端，几乎没有封装，没有动态分发，但有一个巨大的优势：它很快。

C 在很大程度上基于 PDP-11 指令集。一个非常 naive 的 C 编译器可以生成相当快的代码。这在今天依然成立。LLVM、XLC 和 ICC 等编译器在优化方面投入了大量精力，但几乎不进行优化的 PCC 仍然生成相当快的代码。

Brad Cox 和 Tom Love 于 1986 年创立了 StepStone，销售基于 Brad 早期面向对象预编译器的产品。该产品 Objective-C 是一个预处理器和一个小型 Objective-C 运行时库。预处理器生成可以使用平台的 C 编译器编译的 C 代码。就在 2010 年，我还遇到一家公司仍在商业产品中使用 StepStone 编译器。

1988 年，NeXT 购买了 StepStone 代码的许可证，并直接购买了 Objective-C 商标。NeXT 随后将预处理器重写为 GNU 编译器套件（GCC）的前端。经过一些法律纠纷后，自由软件基金会迫使他们发布了这段代码，但他们将运行时库保持私有。随后，GNU 项目编写了运行时库的替代品，但做了一些更改。其中一项更改是 GNU 运行时中的选择器具有关联的类型。在 NeXT



（以及 Apple）平台，选择器只是字符串。
这意味着 GNU 运行时可以在运行时捕获由程序员错误导致的某些栈损坏，而这些错误对 NeXT 运行时是不可见的。

另一个变化在于消息发送的工作方式。当你使用 NeXT 运行时发送消息时，编译器会将消息发送转换为对 objc_msgSend() 函数的调用。这会查找方法并调用它。不幸的是，无法在 C 中实现此函数。它必须为每个平台以及该平台上的每个调用约定用汇编语言编写。GNU 的解决方案是用 objc_msg_lookup() 函数替换它，该函数返回指向函数的指针。这稍微慢一些，但意味着相同的代码可以在所有平台上工作。

从这一点开始，Objective-C 变化不大。NeXT 于 1997 年被 Apple 收购，Objective-C 被采用为其新 Rhapsody 操作系统上 Yellow Box 的主要开发语言。这些后来分别被重命名为 Cocoa 和 OS X。2003 年，Apple 向该语言添加了一些类似 Java 的异常处理原语。

下一组升级出现在 2007 年，当时 Apple 推出了 Objective-C 2。这对老派 Objective-C 程序员来说有点令人困惑，因为之前的版本——即 NeXT 发布的那个版本——一直是 Objective-C 4。

幸运的是，2 紧随 4 之后的数字这一信念似乎并未进入 Cocoa 中的任何排序代码。

Objective-C 2 添加了一些语法糖。它提供了一种新的枚举方式、一种合成访问器方法的方式，并引入了垃圾回收。Objective-C 2 更多是一个营销热词，而非真正的语言。你找不到用于选择它的编译器开关。某些功能，例如非脆弱实例变量，仅在某些运行时可用。其他功能，例如垃圾回收，在 iPhone 上不可用。声明属性和快速枚举是唯一在所有地方都可用的 Objective-C 2 功能，包括非 Apple 平台。

## 跨平台支持

迫使 NeXT 将 Objective-C 前端用于 GCC 作为自由软件发布，对自由软件基金会来说算是一次公关胜利。不幸的是，从长期跨平台支持的角度来看，这并不好。NeXT 发布的代码很糟糕，在过去十年中，GCC 团队基本上忽略了它。

GCC 对 NeXT 时代的 Objective-C 提供了中等良好的支持，还支持较新的异常处理关键字。GNUstep 项目提供了 Foundation 和 AppKit 框架的实现，这些框架是 NeXT 和 Mac 开发的核心。

2007 年，Apple 开始开发一种新编译器。Clang 是面向 C 系列语言（C、Objective-C 和 C++）的 Low Level Virtual Machine (LLVM) 前端。它比 GCC 模块化得多，旨在用于代码补全、语法高亮和静态分析，而不仅仅是编译。Clang 在不同层使用的代码之间有清晰的分离，并将特定于运行时的代码隔离到单独的类中。

编译器只是 Objective-C 实现的一半。另一半是运行时库。GNU 运行时是与 GCC 一起开发的，并未实现 Objective-C 2 所需的函数。为弥补这一点，我作为 Étoilé 的一部分编写了一个框架，实现了大部分缺失的功能，并实现了 Apple 在 OS X 10.5 中引入的公共运行时 API。

此框架现在是 GNUstep 的一部分。它的另一个副本已与 GCC 运行时的一个分支合并，该分支也作为 GNUstep 项目的一部分开发。这被称为 GNUstep 运行时或 libobjc2。

使用 Clang 和 GNUstep 项目提供的运行时，你可以获得对大多数 Objective-C 2 功能的完整支持，包括非脆弱实例变量。这意味着你可以在 Windows、Linux、*BSD、Solaris 等平台上使用 Objective-C 2。至少有一个人一直在 QNX 上对其进行测试，它也可能在 Symbian 上工作。

如果你使用 GCC 版本的运行时，以及 GNUstep 中的 Objective-C 2 框架，那么你可以获得一些东西，例如快速枚举和声明属性，但你无法获得新 ABI 的任何好处。

## 编译 Objective-C 程序

```
$ gcc scanner.m
Undefined symbols:
"_OBJC_CLASS_$_NSAutoreleasePool", referenced from:
..._objc_classrefs__DATA__DATA0 in ccoRpaLq.o
"_objc_msgSend", referenced from:
..._main in ccoRpaLq.o
...
### if on OS X
$ gcc -framework Foundation scanner.m
### if on other platforms
$ gcc 'gnustep-config --objc-flags --base-libs' scanner.m
```

Clang 前端旨在作为 GCC 的即插即用替代品，因此在某些说明中看到 gcc 的地方，你都可以将其替换为 clang。在 OS X 上，GCC 安装在 /usr/bin/gcc，因此它在你的路径中。使用稍旧版本的 Xcode 工具时，Clang 安装在 /Developer/usr/bin/clang，因此你可能需要指定完整路径或将此位置添加到你的路径中。在其他平台上，如果已安装，通常会在你的路径中找到两者。

如果你熟悉使用其中任何一个编译器编译 C 或 C++，你会发现编译 Objective-C 非常熟悉。如果你只是在命令行上指定一个源文件，编译器将尝试将其编译并链接为可执行文件。

大多数时候，这行不通。Objective-C 程序需要一些其他库。在 OS X 上，编译器驱动程序支持一个额外选项：-framework，它指定包含头文件和共享库的框架包。这既是链接器选项，也是预处理器选项。

本书中的示例都使用 Foundation 框架。在其他平台上，这通常由 GNUstep Base 库实现。这些平台通常不支持 -framework 选项。gnustep-config 工具提供了一个替代方案。它将打印编译 Objective-C 并与 base (Foundation) 或 gui (AppKit) 库链接所需的编译器选项。

与 C 和 C++ 一样，你可以指定 -c 仅编译文件而不链接，并指定 -o 以指定输出文件的名称。如果你正在编译多个文件，你可能希望使用比从命令行运行编译器更高级的东西。

在 OS X 上，你可能会使用 Xcode IDE。这允许你使用多种不同的模板类型创建项目。如果你需要在其他平台上编译这些项目，可以在 GNUstep 仓库中找到一个名为 pbxbuild 的工具，它将编译它们。

如果你在其他平台上工作，可以使用 GNUstep Make 进行构建。这也适用于 OS X，因此无论你选择哪个选项，都不应该因构建系统而出现可移植性问题。

## Objective-C 入门

Objective-C 是对 C 的一小组添加。第一个版本的 Smalltalk 是作为一个赌注创建的，赌注是可以在一张纸上指定整个通用语言。Objective-C 对 C 的扩展比 Smalltalk 稍微复杂一些，但差别不大。

如果你已经了解 C，那么学习 Objective-C 语言只需一个下午——如果你已经理解 Smalltalk 风格的面向对象，则所需时间更少。当然，这有点误导。如果学习 Objective-C 真的那么简单，你买一本关于它的书会觉得有点上当受骗。与 Smalltalk 一样，Objective-C 语言如此简单的很大一部分原因是它将许多东西委托给了库。

原始 StepStone 版本 Objective-C 的标准库非常小。它旨在与 C 库一起使用，而不是作为独立语言。现在，大多数 Objective-C 代码使用基于 NeXT Foundation 框架的东西——无论是 Apple 的 Foundation、GNUstep Base 库还是 libFoundation——作为标准库。这提供了诸如引用计数内存管理、标准数据结构、转发机制等功能。你会认为是 Objective-C 语言一部分的很多东西，实际上都是由 Foundation 框架提供的。可以在没有 Foundation 的情况下使用 Objective-C，但人们这样做更多是为了证明自己能做到，而不是因为这实际上是个明智的做法。

### 声明 Objective-C 类型

```
NSMutableArray *mutableArray = [NSMutableArray
new];
NSArray *array = mutableArray;
NSObject *object = array;
id obj = mutableArray;
mutableArray = (NSMutableArray*)object;
```

来自：cast.m

Objective-C 正如其名称所暗示的，向 C 添加了对象。具体来说，是遵循 Smalltalk 模型的对象，它们是类的实例。对象始终在堆上分配，因此是


总是通过指针引用。

在最早的 Objective-C 实现中（这些实现将 Objective-C 转换为纯 C），类被转换为描述对象布局的结构体定义。在 GCC 错误消息中，你仍然可以看到这种遗留，它偶尔会将对象称为“结构体”。

在 C 语言中，你需要显式强制转换才能将任意结构体指针转换为其他类型的结构体指针。Objective-C 对此规则稍作放宽。任何对象的布局由根类中的实例变量（ivars）定义，然后是层级中每个后续类的实例变量。子类只能添加新的实例变量，不能删除或重排超类中的实例变量。这意味着，从内存布局角度来看，将一个类实例的指针强制转换为另一个类实例的指针始终是安全的。从面向对象类型系统的角度来看也是安全的；任何子类都始终响应超类响应的所有消息。

Objective-C 中的对象指针由类名后跟一个星号标识，就像 C 语言中的结构体指针一样，只是没有 struct 关键字。你始终可以将一个类实例的指针隐式强制转换为其超类实例的指针。这对于间接超类也适用。例如，NSMutableArray 是 NSArray 的子类，而 NSArray 是 NSObject 的子类。你可以将 NSMutableArray 强制转换为 NSArray 或 NSObject。但是，反向强制转换需要显式强制转换。

Objective-C 还引入了一种新的指针类型：id。就强制转换规则而言，它大致类似于 void*。你可以将任何对象指针强制转换为 id，也可以将 id 隐式强制转换为任何对象指针类型。

如果你习惯使用无类型语言，例如 Smalltalk、Ruby 或 Python，那么可能会倾向于只使用 id 类型。这大多是安全的，尽管有一个例外。Objective-C 使用消息名称进行查找，不包含任何类型信息。这意味着你可以在不同的类上声明两个名称相同但类型不同的方法。当编译器生成消息发送时，它使用接收者的类型来确定栈帧的布局。当任何地方只有一个带有该名称的方法时，不需要类型信息。如果你想从对象外部访问实例变量，也需要静态类型，但这样做通常被认为是不良风格。

尽管指定静态类型信息不是必须的，但通常是个好主意。除了刚才提到的那种情况外，它不会影响代码生成，但会被编译器的语义分析阶段使用。这有助于在编译时捕获一些错误。例如，如果你尝试将对象添加到 `NSArray` 实例中，编译器会警告你该对象不响应相关消息。这样你可以检查自己是否真的想要 `NSMutableArray`，或者是否需要对数组进行可变副本。

注意：在 C++ 中，通常使用 `const` 关键字将对象描述为不可变。在 Objective-C 中，`const` 实际上毫无用处。它指定对象的实例变量不能直接修改，但这种情况很少见。它不会改变可以发送给对象的消息，因此声明为 `const` 的对象仍然是可变的。

大多数需要区分可变和不可变实例的情况下，Objective-C 程序员使用 `mutable subclass` 模式，即不可变类有一个可变子类。你可以将可变版本隐式强制转换为不可变版本，但不能将不可变实例变为可变。

`Class` 类型与 `id` 类似，但它可以指代类。在 Objective-C 中，类是一个对象，因此你始终可以使用 `id` 代替 `Class`，就像你可以使用 `id` 代替特定对象类型一样。

标准 Objective-C 头文件中定义了另外两种类型。¹ `SEL` 类型用于选择器，我们将在本章后面介绍。

1 如果你使用 Clang 编译，这些类型中的大多数

最后一个是 IMP，代表 Instance Method Pointer。此类型指向 Objective-C 方法的指针。大多数时候，你根本不需要使用此类型。它仅用于 Objective-C 的一些非常动态的特性以及优化。我们将在第 19 章中介绍可能用到它的一些地方。

### 发送消息

```
[anObject autorelease];
[anObject addObject: anotherObject];
[anObject setObject: anotherObject forKey: aKey];
for(key in object);
```

来自：exampleMessages.m

Objective-C 对 C 语言最重要的扩展是发送消息。如我在上一章中所说，消息是一种高级流程控制结构。

这是 Objective-C 中倾向于让来自 C++ 和 Java 等语言的人感到畏惧的部分，因为语法直接取自 Smalltalk，对于更熟悉 C 语法的人来说看起来相当陌生。这是有意为之。C 语言中没有任何东西的行为与 Objective-C 消息发送相同，因此拥有新语法凸显了你也拥有新语义的事实。请记住，Tom Love 将其描述为一种混合语言，纯 C 部分和“对象领域”之间有清晰的语法分隔，“对象领域”具有类似 Smalltalk 的语法来配合类似 Smalltalk 的语义。

最简单的消息发送不带参数。例如，发送给数组的 –count 消息。注意消息名称前的减号。这是 Objective-C 文档中用于表示发送给实例的消息的惯例。加号用于表示发送给类的消息，例如 +new 或 +arrayWithObject：

```
size = [anArray count];
```

这段代码获取数组中的元素数量并将其存储在变量 size 中。在 C++ 或 Java 等语言中，等价代码类似于这样：

```
size = anArray.size();
```

在 Objective-C 中，如果 anArray 是 C 结构体且 size 字段是函数指针，则会使用相同的语法。因为这与向对象发送消息的含义截然不同，设计者认为使用相同语法会令人困惑。

接受一个参数的消息看起来非常相似。如果你想将对象添加到 Objective-C 数组中，你会使用类似这样的代码：

```
[anArray addObject: anObject];
```

当消息带有多个参数时，事情开始变得有点不同。与 Smalltalk 一样，每个参数都有单独的名称，因此你会在特定索引处插入对象，如下所示：

```
[anArray insertObject: anObject
atIndex: anIndex];
```

当你理解基本语法时，这使得 Objective-C 代码非常易于阅读，因为每条消息都告诉你每个参数的用途。如果你在文档中遇到这条消息，它会写成这样：-insertObject:atIndex:。你可以从两个冒号看出它接受两个参数，并从冒号前的文本看出这些参数应该是什么。与之前一样，减号表示这是发送给实例的消息。

如果你向没有实现该方法的对象发送消息，则会使用多个备用方法。在默认实现中，最后一个备用方法会抛出异常（你可以在运行时捕获并绕过）。你也可以在发送消息之前询问对象是否知道如何处理它。我们将在第 19 章中介绍如何做到这一点。

在 Objective-C 中，与 Smalltalk 一样，类也是对象。你可以向它们发送消息，就像你

注意：如果你向 nil 发送消息，nil 是定义为 ((id)0 的常量，你不会得到错误。相反，你会得到返回的 0 值。这非常有用，因为你可以将一串消息发送到之前消息发送的结果，如果中间有一个返回 nil，其余的仍然会工作。这消除了 Objective-C 代码中大量 NULL 测试的需要。向返回结构体的消息发送给 nil 的行为是未定义的。如果你在 SPARC 上使用 GCC 编译的代码中这样做，你的程序会因非法指令信号而崩溃。在 OS X 上，结构体将被填充随机值，就像栈上的未初始化结构体一样。你应始终小心检查对象不是 nil，然后再向其发送返回结构体的消息。

向对象发送消息。这样做时，你使用类名作为接收者。向类发送消息最常见的原因是创建该类的实例。在 Objective-C 中，类负责创建自己的实例。没有 C++ 或 Java 中 new 关键字的等价物。最接近的等价物是 +new 消息，你可以这样创建一个新的可变数组：

```
id anArray = [NSMutableArray array new];
```

虽然这看起来非常相似，但语言


对这条消息将做什么不做任何保证。有些类可能会创建子类的实例，有些可能会返回单例实例。仅凭惯例，这才会给你一个接收者的新实例。

### 理解选择器

```objc
SEL   new = @selector(new);
SEL   set = @selector(setObject:forKey:);
```

From: selector.m

在 C 语言中，你通过名称引用函数。函数名称也可以用作指向该函数的指针。当你将 C 代码编译为汇编语言时，函数会变成一个标签，可以通过调用指令或指令序列访问。

Objective-C 中的流程控制更加动态。你可以获取方法的指针，但大多数时候，你希望向对象发送特定消息，而不是调用特定方法。如果你调用特定方法，必须绝对确定接收者真的是你预期的类。

在 C 语言中，你经常会将函数指针作为参数传递给其他函数。被调用的函数随后会调用传递给它的那个函数。常见的例子是 C 标准库中的 qsort() 函数。它对数组进行排序，使用一个函数来定义项目之间的顺序。

在 Objective-C 版本中，你可能希望通过向对象发送 -compare: 消息来比较对象，而不是使用函数指针。理想情况下，你不希望将要发送的消息名称传递给实现排序的方法。

消息的名称被称为选择器。这是消息名称的抽象表示，具有 SEL 类型，这是一个不透明类型。你可以使用 @selector() 指令创建选择器。它接受消息名称的常量字符串表示，并将其转换为该消息名称的选择器。

你可以使用选择器按名称调用方法，如第 19 章所示。Foundation 框架中的许多方法将选择器作为参数。这些方法的用法与将函数指针作为参数的 C 函数非常相似，用于延迟执行、回调、对集合进行排序等等。

### 声明类

```objc
@interface Integer : NSObject
{
    int integer;
}
-(int)intValue;
-(void)addInteger: (Integer*)other;
@end

@implementation Integer
-(int)intValue { return integer; }
-(void)addInteger: (Integer*)other
{
    integer += [other intValue];
}
@end
```

From: integer.m

创建新类时，需要做两件事：描述其公共接口并编写其私有实现。你需要三个 Objective-C 关键字：@interface、@implementation 和 @end。

请注意，所有新的 Objective-C 关键字都以 @ 符号开头。这是因为该符号不允许出现在 C 标识符中。与 C++ 形成对比，C++ 引入了 class 等标识符，这会破坏任何将 class 用作变量名的 C 代码。

Objective-C 继承了 C 语言的编译模型，编译器期望一个单一文件，分离是通过让预处理器合并各种文件来实现的。按照惯例，Objective-C 类的接口放在扩展名为 .h 的头文件中，实现放在 .m 文件中。没人记得为什么选择了 .m。Objective-C 设计者建议它可能代表“module”、“methods”或“messages”。因为头文件在 Objective-C 编译器看到它们之前，由预处理器插入到编译单元中，所以这种分离并未强制执行。C++ 和 C 语言中的不透明数据类型也是如此。

Objective-C 略显惊人的一个方面是，实例变量（Java 和 C++ 称为“字段”）被声明为接口的一部分，而不是实现的一部分。这是早期版本 Objective-C 实现方式的遗留产物。每个对象都被转换为一个 C 结构体，其第一个字段是指向类的指针。为了生成这个结构体，编译器需要能够看到所有超类的所有实例变量。这种方法的一个不幸副作用是，修改类的布局意味着你必须重新编译其所有子类。

现在，借助非脆弱 ABI，你可以对子类隐藏私有实例变量。对它们的每个引用都通过一个间接层进行。偏移量现在是一个变量，而不是编译时常量。

默认情况下，Objective-C 实例变量是受保护的，这意味着它们只能由类或其子类访问。如果你用 @private 前缀修饰它们，它们只对类可用；如果用 @public，它们可以在任何地方访问。这相当少见。对访问的运行时检查很少，而且有几种绕过访问控制的机制，因此通常将所有内容都保持受保护，仅在私有类中将实例变量设为公共。

> 注：Apple 的非脆弱 ABI 限制了 ivar 偏移变量的可见性，如果你尝试从不同的编译单元访问私有实例变量，会产生硬错误。仍然可以通过运行时内省访问私有实例变量，并且这种保护在其他运行时中不可用。

类接口的基本结构包含三部分。首先是新类在层次结构中的位置定义：

```objc
@interface ClassName : Superclass <protocols>
```

类名称紧跟在 @interface 关键字之后。接下来是一个冒号，然后是超类的名称。可以设计新的根类，但要正确地做到这一点相当复杂，因此大多数时候你都会使用 NSObject 或 NSProxy 作为超类。

之后，你可以选择在尖括号中指定一个用逗号分隔的协议列表。Objective-C 中的协议类似于 Java 中的接口。它们定义对象必须实现的方法列表。

接下来是实例变量列表。这遵循与在 C 语言中定义结构体相同的语法。仅包含实例变量而没有方法的简单类定义如下所示：

```objc
@interface NoMethods : NSObject
{
    int integer;
    NSObject *object;
    float floatingPoint;
}
@end
```

在 C 结构体定义中有效的内容在这里也有效。如果你使用 Objective-C++，还可以添加指向 C++ 对象的指针以及具有平凡构造函数的 C++ 对象。

最后，列出类实现的公共方法。与其凭空编造一些，不如看看一些真实的方法声明：

- + (id)new;
- - (void)appendString: (NSString *)aString;

第一个方法声明前面的加号表示这是一个附加到类的方法。你可以向类发送 +new 消息，它会返回一个对象指针。id 类型是 Objective-C 引入的一种新类型，大致类似于 C 语言中的 void* 类型，但仅限于指向 Objective-C 对象。

请注意，返回类型和参数类型使用与类型转换相同的语法。这突出了消息发送与 C 函数调用之间的另一个重要区别。该方法被编译为 C 函数，其指针在调用前会被转换为这些类型。

类定义的实现部分要简单得多。它以 @implementation 指令开头，包含类中所有方法的定义，如下所示：

```objc
@implementation NewClass
+ (int)classVersion
{
    return 2;
}
- (void)log
{
    fprintf(stderr, "Log message received");
}
@end
```

需要注意的一个重要点是，你不必声明类实现的所有方法。在类接口中未声明的方法被视为私有方法。调用它们会产生编译时警告，并且类的未来版本可能会完全停止响应它们。

### 使用协议

与类一样，Objective-C 中的协议也是对象。协议的行为是 Apple 在现代运行时中更改的内容之一。以前，如果协议名称相同，则被视为等效。这意味着如果你在不同库中声明了两个同名协议，你无法判断对象实现了哪一个。更重要的是，你无法查找协议并查看它要求哪些方法。

有了 Objective-C 2，协议现在是唯一的。你现在可以按名称获取协议并对其进行检查。旧模型下有时也能奏效，但这取决于编译器是否已经发出了其完整定义。

你可以使用 @protocol() 关键字获取对协议的引用。这样做的主要原因是测试协议符合性。

```objc
if (![delegate conformsToProtocol: @protocol(
    DelegateProtocol)])
{
    testIndividualMethods = NO;
}
```

你可能会在设置代理的方法中使用类似这样的代码片段。如果代理符合该协议，则保证它实现了该协议中的所有方法，



因此你不需要逐一测试。如果不行，你可能需要在发送每条消息之前对其进行测试。

协议既提供编译时类型检查，也提供运行时类型检查。你可以通过在类型名称后的尖括号中放置协议名称，来要求对象符合某个协议。以下是一些示例：

```
id <NSCopying> a;
id <NSObject,NSCopying> b;
NSObject<NSCopying> *c;
```

在这里，你可以将任何实现了NSCopying协议的对象赋值给a。赋值给b的对象还必须实现NSObject协议，而任何继承自NSObject或NSProxy的对象都会自动符合此条件。最后，c必须是NSObject的子类，并且必须实现NSCopying协议。

如果你将对象赋值给要求其符合某个协议的变量，而该协议不在该对象声明符合的协议列表中，编译器会生成警告——而不是错误。这不是一个硬错误，因为该对象可能仍然实现了协议要求的所有方法，尽管它没有宣告协议符合性。

### 向类添加方法

```
@interface NSObject (Logging)
-(void)log;
@end

@implementation NSObject (Logging)
-(void)log
{
    NSLog(@"%@", self);
}
@end
```

来源：logging.m

Objective-C与C++或Java等语言之间最大的区别之一在于*分类*的概念。分类在Smalltalk中也存在，但当时是作为一种将方法组合在一起以供文档使用的方式。在Objective-C中，它们允许你向类添加方法，即使你无法访问源代码。

分类定义的结构与类定义相似。分类不能更改类的实例变量，也不能更改其超类，因此`@interface`指令的这些部分被省略。分类名称添加在类名称后的方括号中。在前面的代码中，你可以看到一个简单的分类接口和实现，它向`NSObject`添加了`-log`方法。然后你可以向任何对象发送`-log`消息，并将其输出到控制台。

请注意，分类的接口和实现都是可选的。在下一节中，我们将探讨为什么指定没有相应实现的分类接口可能很有用。如果你只想替换对象中的方法，指定没有接口的实现很有用。

分类中声明的方法将替换类中声明的同名方法。这种顺序是有保证的，因此如果存在冲突，分类将始终优先。如果有两个分类定义了相同的方法，则使用哪个是未定义的。

分类的一个较少被记录的特性是，它们允许你向类添加协议符合性。在Foundation框架中，各种集合没有共同的超类，并且不实现共同协议。在EtoileFoundation框架中，我们为它们都添加了分类，使它们采用ETCollection协议。这使我们可以在需要某个集合但不关心具体类型的地方使用此协议。

collection.m示例展示了一个（非常）简化版的此功能。Collection协议被添加到NSSet和NSArray类中。如果你向这两个类的任一实例发送-conformsToProtocol:消息，并以@protocol(Collection)作为参数，它将返回YES。

分类有一种特殊情况，即你声明一个没有名称的分类接口。这

```
@protocol Collection
- (BOOL)isEmpty;
@end

@interface NSArray (Collection) <Collection> @end
@interface NSSet (Collection) <Collection> @end
@implementation NSArray (Collection)
- (BOOL)isEmpty;
{
    return [self count] == 0;
}
@end

@implementation NSSet (Collection)
- (BOOL)isEmpty
{
    return [self count] == 0;
}
@end
```

来源：collection.m

这被称为*类扩展*。与其他分类不同，其他分类应附带一个单独的`@implementation`指令来指定分类名称，类扩展中声明的方法预期会出现在类的主`@implementation`指令中。你可以使用此功能来前向声明私有方法。

使用最新的Objective-C编译器，你还可以在类扩展中声明实例变量。要使此功能生效，编译时需要指定`-fobjc-nonfragile-abi2`标志。

### 使用非正式协议

```
@interface NSObject (InformalProtocol)
- (id)doSomething;
@end

// Objective-C 2 only:
@protocol InformalProtocol
@optional
- (id)doSomething;
@end
```

来源：informalProtocol.m

通常，你希望定义一组你希望类实现但为可选的方法。这对于委托尤其常见，你会在发送消息之前测试委托是否实现了给定方法。

在Objective-C 2中，协议可以包含声明为可选的方法，但在此之前，通常使用分类来实现非正式协议。如果你为NSObject上的分类创建了一个接口但没有为其提供接口定义，那么编译器将假设每个NSObject子类都响应接口中声明的消息，因此当你将其中任何消息发送到对象时，不会生成警告。

当然，并非每个对象都会真正实现这些方法，因此你需要确保在发送消息之前使用`-respondsToSelector:`来测试对象是否真的实现了这些方法。

### 使用声明属性合成方法

```
@interface Integer : NSObject
@property (nonatomic, assign) int integer;
@end

@implementation Integer
@synthesize integer;
@end
```

来源：synth.m

Objective-C 2的一大新增功能是声明属性。它们允许你定义访问器语义的某些方面，然后如果你不需要任何特殊处理，就可以合成相关方法。

属性还引入了一些新语法。它们是通过消息发送实现的。本章开头的示例将创建`-integer`和`-setInteger:`方法。你可以像调用任何其他方法一样调用这些方法，但也可以使用点语法，如下所示：

```
obj.integer = 12;
int i = obj.integer;
obj.integer += 42;
```

最后一种情况最有用。将其展开为传统的Objective-C消息语法，如下所示：

```
[obj setInteger: [obj integer] + 42];
```

值得记住的是，这两种方式都会生成完全相同的代码。第一种看起来更高效，但实际上并非如此。在这两种情况下，你都有两次消息发送和一次加法。这比obj是C结构体时要昂贵得多。

注意：在Smalltalk文档中，“属性”一词用于指代任何可以通过访问器操作的实例变量。在稍早的Objective-C文档中也以同样的方式使用。指定声明属性，而不仅仅是属性，有助于减少这种歧义。

属性声明包含两部分：接口和实现。接口定义了属性的名称和类型，正如你所期望的那样，但它还定义了一些高级语义。

属性默认是原子的。这会带来一些开销，因此你可能希望在创建的大多数属性中指定nonatomic。访问器方法的原子性并不能使对象线程安全，你几乎总是应该使用更高级别的锁来在线程之间共享对象。

考虑nonatomic.m示例。它声明了一个原子属性。然后你在代码中使用单个递增操作。你可能期望这是一个原子递增，但事实并非如此。这个单语句展开为两次消息发送，中间夹杂一次递增。

```
@interface NotReallyAtomic : NSObject
@property int a;
@end

int add(NotReallyAtomic *obj)
{
    obj.a += 1;
}
```

来源：nonatomic.m

在属性的上下文中，原子的全部含义是：在不使用垃圾回收时，set和get方法都会尝试获取同一把锁，因此如果你在一个线程中尝试设置对象并在另一个线程中获取它，对象不会被意外释放。在垃圾回收模式下，以及对于非对象属性，nonatomic没有意义。

属性可以是readwrite或readonly，指示是否支持对其赋值。如果你定义了一个readwrite属性且不使用垃圾回收，你还需要定义setter的语义。

setter行为有三个选项：assign、retain和copy。第一个通常仅用于委托，因为保留它们会创建保留循环。后两个选项仅对Objective-C对象有效。对于所有原始C类型，assign是唯一的



注意：有时，你希望拥有一个读写属性，但在公共接口中只将其设为只读。类扩展提供了一种实现此目的的机制。如果你在主接口中将属性声明为只读，但在类扩展中将其重新声明为读写，那么主 @implementation 中的 @synthesize 指令将创建 setter 和 getter。但是，尝试在类扩展不可见的任何地方使用 setter 都会导致编译器错误。

选项，原因希望显而易见：非对象的事物不响应 -retain 或 -copy 消息。

此规则的一个例外是使用 __attribute__((NSObject)) 声明的 C 指针类型。此属性告诉编译器，该 C 类型实际上是一个 Objective-C 对象。Core Foundation 对象和块（参见“使用闭包”部分）是此类常见示例。它们在可能被 C 程序包含的头文件中公开，因此不会显式暴露 Objective-C 类型，但在 Objective-C 中可以将其用作 Objective-C 对象。

在另外两个选项中选择哪个通常取决于属性类型。如果它不实现 NSCopying 协议，retain 是你唯一的选择。如果它实现了，你应该决定属性的别名是否会破坏你的代码。如果会，使用 copy；否则，使用 retain。对于不可变对象，它们响应 -copyWithZone: 消息时会返回 self，因此这两者是等价的。

一旦你声明了属性接口，就必须提供实现。属性只是定义访问器方法的一种方式。上一个示例中的属性 a 通过 -a 和 -setA: 方法实现。前者返回属性的值，后者将其设置为新值。

> 注意：点语法是 Apple 对 Objective-C 所做的最具争议的更改之一。它违反了 Objective-C 的核心原则之一——新语义应始终使用新语法——因为它重用了结构体字段访问器语法来进行消息发送。点语法也非常适合隐藏糟糕的设计；它鼓励非常间接的引用，这违反了得墨忒耳定律。

你可以自己实现这些方法。你也可能从超类继承它们。如果是这种情况，编译器可能无法看到它们并会生成警告。你可以通过为属性提供 @dynamic 行来抑制此警告。这告诉编译器这些方法确实存在，并将在运行时解析。

或者，你可以使用 @synthesize 告诉编译器为你生成访问器方法。合成的属性方法引用与属性同名的实例变量。这些方法会调用运行时库函数，传入实例变量的偏移量以及一些指示属性类型的标志。

在较旧的 Objective-C ABI 中，所有实例变量都需要在 @interface 描述中声明，以便编译器将其转换为 C 结构体。使用非脆弱 ABI 时，情况并非如此。@synthesize 指令可以创建不属于类公共接口的新实例变量。

### 理解 self、_cmd 和 super

```
id method(id self, SEL _cmd, ...);
```

来自：object.m

每个 Objective-C 方法都会被编译为一个函数。它有两个隐藏参数：self 和 _cmd。第一个参数非常明显：它是消息的接收者。如果是实例消息，self 将是类的一个实例。如果是类消息，它将是类本身。

在 C++ 中，this 关键字几乎等同于 Objective-C 中的 self，但有一个关键区别：self 不是关键字。它是一个参数的名称。在 C++ 中对 this 进行赋值会导致错误。在 Objective-C 中对 self 进行赋值是允许的。

第二个隐藏参数是消息的 *选择器*。这对于诸如消息转发等功能的正确工作是必需的。当你向对象发送该对象不知道如何处理的消息时，它会构建一个封装消息的 NSInvocation 对象，然后将其传递给 `-forwardInvocation:`。

由于这两个隐藏参数都不是关键字，你可以在方法之外将它们都用作标识符，尽管 C 规范保留以下划线开头的标识符供实现使用，因此最好不要使用 `_cmd`。正常的作用域规则适用，因此你也可以在方法内部声明一个名为 `self` 的变量，使其隐藏作为参数传递的版本。如果你这样做，编译器会生成警告，因为这是一件愚蠢的事情，但在语义上是有效的。

**super** 伪变量稍微复杂一些。它仅在用作消息接收者时有效。它会生成一个消息发送，其中 `self` 是接收者，但方法是在超类中查找，而不是在当前类中。这就是你调用已重写方法的方式。

向 **super** 发送消息使用不同的方法查找函数，该函数以指向 `objc_super` 结构体的指针作为参数。该结构体包含目标类和目标对象。

超类在编译时固定。当你编译一个 Objective-C 类时，所有发送到 **super** 的消息都将在类接口中定义为超类的类上进行查找。

对于大多数代码，这无关紧要，但如果你使用运行时库函数向类添加方法，则需要记住这一点。如果你附加到新类的方法向 **super** 发送消息，它会将消息发送到错误的类。

还值得注意的是，在 GNU 运行时中，类别中向超类发送消息的实现方式不同。类实现上下文与类结构体位于同一编译单元中，因为类结构体是由编译器从 **@implementation** 上下文中包含的代码生成的。只需查找此项并获取超类字段即可找到超类指针。

在类别中，类结构体不可用。必须在运行时查找。这使得从类别中定义的方法发送超类消息时速度较慢。Apple 运行时通过使链接器解析外部类引用来绕过此问题。

动态查找的原因是支持类伪装，这是一种在运行时用一个类替换另一个类定义的技术。使用现代 Apple 运行时，不再支持类伪装。每个类都将其结构体导出为公共符号，因此链接器将在加载时解析类指针。

类伪装与类别之间的交互在旧版 Apple 运行时和 GNU 运行时之间有细微差别，但你可以通过简单地避免使用类伪装来避免担心这一点。这本身就是个好主意。有很多边缘情况，伪装的表现可能不尽如人意，而且很容易使用它来编写在你的机器上运行良好但在几乎相同的机器上无法运行的代码。

### 理解 isa 指针

```
typedef struct objc_object *id;
struct objc_object
{
    id isa;
};
```

来自：object.m

在 C++ 中，类是结构体。你可以将 C 结构体作为 C++ 类进行子类化。当你在 C++ 类上调用方法时，你实际上是在调用一个带有修饰名称的 C 函数，并将结构体指针作为第一个（隐藏）参数。

在 Objective-C 中，结构体和类非常不同。在引入非脆弱 ABI 之前，你可以在结构体定义中使用 `@defs` 关键字来创建与类具有相同布局的结构体，但不能互换使用类和结构体。

对象与结构体的区别在于，你可以向类发送消息。之所以有效，是因为结构体中的第一个实例变量是指向类结构体的指针。按照惯例，这个实例变量被称为 isa，意为“这个对象是一个...”。如果你定义一个新的根类，必须记得添加这个实例变量。

与 self 和 _cmd 隐藏参数一样，isa 指针只是另一个实例变量；它不是关键字。这与在 C++ 中调用虚方法形成对比。带有虚方法的 C++ 对象包含一个（隐藏）指向 vtable 的指针。这是一个简单的函数指针数组。当你调用方法时，编译器会解引用 vtable 指针并调用正确偏移量处的函数。

你不能使用 vtable 来了解对象的任何信息，其布局是目标平台 ABI 定义的一部分，而不是语言的一部分。isa 指针则非常不同。它是一个显式实例变量，因此可以像任何其他实例变量一样访问。它指向一个 Class，这是 Objective-C 运行时头文件提供的 typedef²，根据运行时的不同，定义为不透明类型或指向公共 C 结构体的指针。

² 如果未提供定义，Clang 将其视为内置类型。




在类结构的精确布局为私有的运行时中，你仍然会找到用于检查它的函数。这些函数可以告诉你实例变量的偏移量、方法和属性的名称及类型签名、超类等等。

你可以查看其他对象上的 `isa` 指针。`id` 类型被定义为一个 C 结构体（没有访问控制），仅包含指向类的指针，因此你可以像读取结构体中的任何其他字段一样读取它。强烈不建议这样做。

Objective-C 对象可能会转发消息，而你持有的对象指针可能是一个代理。如果你想获取另一个对象的类，应该向它发送 `-class` 消息。这较慢，但在存在代理时不会出错。

你可以通过向对象发送 `-isProxy` 消息来测试它是否是代理，但既然要发送一条消息，不如直接发送一条来获取类。

### 初始化类

```
@implementation Init
+(void)load
{
    NSLog(@"+load called");
}
+(void)initialize
{
    NSLog(@"+initialize called");
}
- (id)init
{
    NSLog(@"-init called");
    return self;
}
@end

int main(void)
{
    [NSAutoreleasePool new];
    NSLog(@"main() entered");
    id init = [[Init alloc] init];
    id init = [[Init alloc] init];
    return 0;
}
```

来自：classinit.m

在 C++ 中，你可以通过将函数的结果赋值给全局或静态变量来执行静态初始化。在 C 中，你可以使用诸如 GCC 的 **attribute((constructor))** 之类的扩展来达到相同的结果。这两者都会在 main() 函数之前调用特定的函数。正确使用这些方法比较困难。它们被调用的顺序是未定义的。Objective-C 有等价机制。类上的 +load 方法在类与运行时注册时被调用，在 `main()` 函数之前。

从这个方法中发送任意消息是不安全的。类本身、其所有超类以及常量字符串类都保证已经加载。其他类可能已经加载，但这不保证，即使对你有效，如果加载顺序略有变化，也可能无效。

更安全的替代方案是 `+initialize` 方法。当向类发送第一条消息时，运行时会自动调用它。通常，第一条消息会类似于 `+alloc`，用于创建类的实例，但也可能是请求类名或单例实例的消息。

`+initialize` 方法允许你对类所需的内容执行延迟初始化。它不会在 `main()` 函数之前被调用，因此一切都已经加载，进程处于明确定义的状态。

如果你同时实现这两个方法，可以看到执行顺序。首先，一旦类被加载，就会调用 `+load` 方法。当运行时加载器完成后，它会调用 `main()` 函数。当你向类发送消息时，会先调用 `+initialize` 方法，然后是你实际调用的方法，接着你可以向返回的实例发送 `-init` 消息。

```
a.out[2690:903] +load called
a.out[2690:903] main() entered
a.out[2690:903] +initialize called
a.out[2690:903] -init called
a.out[2690:903] -init called
```

### 来自：classInit.m 的输出

请注意，+initialize 方法只被调用一次。第二次向类发送消息时，消息会直接被传递。+initialize 方法的调用也是线程安全的。如果你从不同线程同时向同一个类发送两条消息，其中一条会阻塞，直到另一条完成 +initialize 方法的运行，然后两者都会继续。

### 读取类型编码

```
typedef struct _s
{
    int i;
    float f;
    NSArray *a;
    char *str;
    unsigned short shorts[5];
} s;
int main(void)
{
    const char *encoding = @encode(s);
    printf("Encoding: %s\n", encoding);
    return 0;
}
```

*来自：type.m*

Objective-C 在很大程度上依赖运行时内省。Objective-C 对象可以通过发送消息进行内省，但 C 类型不适用。为此，Objective-C 定义了一种将 C 类型编码为字符串的方式。每种原始类型都编码为单个字符。例如，**int** 编码为 "i"，而 **unsigned long long** 编码为 "Q"。大写字母表示无符号版本，小写字母表示有符号版本的约定适用于所有整数。

这些类型编码可以包含任意复杂的 C 类型，正如你从 type.m 示例的输出中所见的那样。

```
Encoding: {_self="@"[55]"}
```

*来自：type.m 的输出*

此示例给出了包含原始 C 类型、Objective-C 对象和 C 数组的结构体的类型编码。类型编码由编译器生成，作为对 @encode() 指令的响应，其用法类似于 sizeof()，接受一个类型作为参数并返回类型编码。

结构体本身由一对花括号表示。花括号内是结构体的名称，后跟等号，然后是每个元素的类型编码。

接下来的四个字符显示前四个字段的类型编码。这里有两点需要注意。首先，Objective-C 对象都编码为 "@"，与它们的静态类型信息无关。其次，char* 编码为 *。所有其他指针都编码为 ^ 后跟被指向类型，但 C 字符串受到特殊处理。

此编码的其余部分是数组。它在方括号中，元素数量后跟单个元素的类型。

Objective-C 类型编码出现在你对 C 类型级别进行任何类型内省的地方。如果你请求一个

注：Apple 和 GNU 实现 Objective-C 之间的一个主要区别是，GNU 实现使用带类型的选择器。选择器是用于在消息发送中查找方法的名称。在 GNU Objective-C 中，它们还包括消息参数类型的编码。这允许函数检查它们是否使用了正确的参数类型，这对于分布式对象和其他一些事情非常有用。

方法或实例变量，你将得到类型编码。这非常有用。在 EtoileSerialization 框架中，我使用这些信息来遍历实例变量的类型编码并自动序列化它们。

### 使用闭包

```
int __getCounter(void)(void)
{
    __block int counter;
    int(^block)(void) = ^{
        ^(void) { return counter++; };
        return _Block_copy(block);
    }
}

int main(void)
{
    int(^block)(void) = getCounter();
    block(); block();
    NSCAssert(block() == 2,
        @"Block counted correctly");
    int(^block2)(void) = getCounter();
    block2(); block2();
    NSCAssert(block2() == 2,
        @"Block didn't start from 0");
    return 0;
}
```

来自：block.m

在 10.6 中，Apple 将块引入了 C 语言。虽然这些是 C 语言扩展，但它们最常与 Objective-C 一起使用。

块是闭包。这个名称来自 Smalltalk，其中 BlockClosure 类封装了闭包。创建块的语法相当丑陋。它基于 C 语言函数指针的语法，但用插入符号替换了星号。

块几乎可以完全像函数指针一样使用。你可以像调用函数一样调用它们，但不能将它们强制转换为函数指针，因为它们具有不同的调用约定。就像方法一样，块有一个隐藏参数。

在示例中，getCounter() 函数返回一个实现计数器的新块。每次调用此块时，它都会返回比上次调用时大一的值。这之所以有效，是因为创建块的作用域中的 counter 变量使用 __block 说明符声明。

块引用的任何栈上的变量都会被复制到堆上并进行引用计数。当你调用 _Block_copy() 时，如果块在栈上，块本身会被复制到堆上；如果不在，则其引用计数会递增。

示例中 getCounter() 函数返回的每个块都有一个 counter 变量的副本，因为它是自动（栈）变量，因此对函数的后续调用会创建一个新版本。

在 Foundation 框架的最新版本中，你会发现许多将块作为参数的方法。例如，你可以使用块作为参数来遍历数组。

块并未为 C 语言增加任何表达能力。一个块只是一个函数指针和一个数据指针，隐藏在单个结构体内，编译器中有一些额外逻辑来插入


作为函数调用时的隐藏参数传递数据指针。

这并不意味着块没有用。毕竟，Objective-C 也是如此；它不会让你做在 C 中无法做到的事情，它只是添加了一些语法糖，使某些事情更容易。

与 Objective-C 对象一样，块具有 isa 指针并可以接收消息。它们是 NSBlock 私有抽象类的实例，该类实现了 NSCopying 协议。

块的大部分对象类似行为都是未记录的。你可以将它们存储在 Objective-C 集合中，但不要依赖它们理解任何特定消息的能力。使用最新版本的 Clang 时，块还支持内省，将其类型作为 Objective-C 类型编码公开。

我们将在第 15 章中更详细地介绍块。

## 内存管理

如果你来自 C 或 C++ 背景，你可能习惯于跟踪对象的所有权并手动分配和销毁它们。如果你来自 Java 等语言，你可能习惯于让垃圾收集器为你处理所有这些。

Objective-C 在语言级别不提供分配或释放对象的任何功能。这留给 C 代码处理。你通常通过向类发送 +alloc 消息来分配对象。然后它会调用类似 malloc() 的函数来为对象分配空间。向实例发送 -dealloc 消息将清理其实例变量并删除它。

Foundation 框架为这种简单的手动内存管理添加了引用计数。一旦你了解其工作原理，生活就会轻松得多。

### 保留和释放

```
NSArray *anArray = [NSArray array];
anArray = [[NSArray alloc] init];
[anArray release];
```

From: retainRelease.m

每个继承自 NSObject 的对象都有一个关联的引用计数。当此引用计数达到 0 时，它会被销毁。使用 +alloc 或任何相关方法（例如 +new 或 +allocWithZone:）创建的对象初始引用计数为一。

要控制对象的引用计数，你需要向其发送 -retain 和 -release 消息。顾名思义，当你想要保留对对象的引用或释放现有引用时，应使用这些消息。-retain 消息会增加对象的引用计数，而 -release 消息会减少它。

你也可以向对象发送 -retainCount 消息来确定其当前引用计数。很想利用它进行优化，并在确定对象只有一个引用时处理一些特殊情况。这是一个非常糟糕的主意。顾名思义，此方法告诉你对象的保留引用数量，而不是引用数量。在栈上为对象创建指针时，通常不需要发送 -retain 消息。这意味着对象可能在两个或多个位置被引用，即使其保留计数仅为一。

### 赋值给实例变量

```
26 - (void)setStringValue: (NSString *)aString
27 {
28 id tmp = [aString retain];
29 [string release];
30 string = tmp;
31 }
```

From: ivar.m

以这种方式使用引用计数时，有几件事需要小心。请考虑以下简单的设置方法：

```
14 - (void)setStringValue: (NSString *)aString
15 {
16 [string release];
17 string = [aString retain];
18 }
```

From: ivar.m

这看起来合理。你释放旧值的引用，然后保留新值并将其赋值。大多数时候，这会起作用，但在少数情况下不会，这可能会使调试变得令人困惑。

如果 aString 和 string 的值相同会怎样？在这种情况下，你向同一个对象发送 `-release` 消息，然后发送 `-retain` 消息。如果其他代码持有对该对象的引用，它仍然可以工作，但如果第一条消息会导致对象被销毁，第二条消息将发送到悬空指针。

此方法的更正确实现应先保留新对象，如本节开头所示。请注意，你应该使用 `-retain` 消息的结果，因为某些对象在保留时会返回另一个对象。这非常罕见，但偶尔会发生。

最后，此方法不是线程安全的。如果你想要一个线程安全的设置方法，你需要保留新值，对结果和实例变量执行原子交换操作，然后释放旧值。但是，一般来说，几乎不可能推理支持这种细粒度并发的代码，它引起的缓存抖动将抵消并行带来的任何性能提升，因此这是一个糟糕的主意。如果你真的需要它，最好使用声明属性来合成访问器，而不是尝试自己编写。

### 避免保留循环

```
- (void)setDelegate: (id)aDelegate
{
    delegate = aDelegate;
}
```

From: ivar.m

纯引用计数的问题是它不检测循环。如果你有两个对象相互保留引用，那么它们都永远不会被释放。

一般来说，这不是一个大问题。Objective-C 数据结构倾向于无环，但有一些常见情况循环是不可避免的。最常见的情况是委托模式。在这种模式中，一个对象通常实现某些机制并将策略委托给另一个对象。AppKit 的大部分工作方式都是如此。

委托需要对对象的引用，而对象需要对其委托的引用。这立即创建了一个循环。解决此问题的常见惯用法是对象不保留其委托。如果你将对象作为参数传递给 `-setDelegate:` 方法，你需要确保其他对象持有对它的引用，否则它会被过早删除。

### 自动释放池

```
id returnObject(void)
{
    return [[NSObject new] autorelease];
}

int main(void)
{
    NSAutoreleasePool *pool = [NSAutoreleasePool new];
    id obj = returnObject();
    [obj retain];
    [pool drain];
    // Object becomes invalid here.
    // object release
    return 0;
}
```

From: autorelease.m

除了循环之外，引用计数最大的问题是存在短暂的时期，没有对象真正拥有特定引用。在 C 中，决定是调用者还是被调用者负责分配内存是一个问题。

在类似 `sprintf()` 的函数中，调用者分配空间。不幸的是，调用者实际上不知道需要多少空间，因此添加了 `snprintf()` 变体来让被调用者知道可用空间有多少。这仍然可能引起问题，因此添加了 `asprintf()` 版本来让被调用者分配空间。

如果被调用者分配空间，谁负责释放它？大概是调用者，但由于调用者没有创建它，任何检查平衡 malloc() 和 free() 调用的东西都无法发现泄漏。

在 Objective-C 中，这个问题更为常见。许多方法可能返回临时对象。如果你返回临时对象，它需要被释放，但如果你返回指向实例变量的指针，则不需要。你可以先保留这样的指针，但然后你需要记住释放从方法返回的每个对象。这很快就会变得令人厌烦。

解决此问题的方法是自动释放池。当你向对象发送 -autorelease 消息时，它会被添加到当前活动的 NSAutoreleasePool 实例中。当此实例被销毁时，添加到其中的每个对象都会收到 -release 消息。

-autorelease 消息是延迟的 -release 消息。当你不再需要对对象的引用但其他东西可能需要时，你向其发送此消息。

如果你使用 NSRunLoop，每个运行循环迭代开始时都会创建一个自动释放池，并在结束时销毁。这意味着在当前迭代结束之前，不会销毁任何临时对象。如果你正在做一些会创建大量临时对象的事情，你可能希望创建一个新的自动释放池，如下所示：



```objc
id pool = [NSAutoreleasePool new];
[anObject doSomethingThatCreatesLotsOfObjects];
[pool drain];
```

注意，销毁自动释放池时，你向其发送的是 `-drain` 消息，而不是 `-release` 消息。这是因为当处于垃圾回收模式时，Objective-C 运行时会忽略 `-release` 消息。在此模式下，`-drain` 消息会向回收器提供一个提示，但不会销毁池。

### 使用自动释放构造函数

```objc
+ (id)object
{
    return [[[self alloc] init] autorelease];
}
```

来源：namedConstructor.m

我在上一节说过，使用 +alloc 创建的对象保留计数为一。事实上，所有对象创建时保留计数都为一，但使用命名构造函数（如 +stringWithFormat: 或 +array）创建的对象会被自动释放。

如果使用这些机制之一创建对象，且想要保留它，则必须向其发送 -retain 消息。否则，当自动释放池销毁时，该对象会被稍后回收。

这是在你自己的类中需要遵循的重要约定。如果有人使用命名构造函数创建你类的一个实例，他会期望不需要手动释放它。典型的命名构造函数会像本节开头所示那样。

注意：因为这是一个类方法，**self** 对象将是类。通过向 **self** 而非类名发送 +alloc 消息，该方法可以自动适用于子类。

### 在访问器中自动释放对象

```objc
- (NSString *)stringValue
{
    return [[string retain] autorelease];
}
```

来源：ivar.m

Foundation 中实现的引用计数的另一个常见问题是，你通常不会保留仅在栈上引用的对象。假设你有如下代码：

```objc
NSString *oldString = [anObject stringValue];
[anObject setStringValue: newString];
```

如果 -setStringValue: 方法按我之前建议的方式实现，这段代码会崩溃，因为当你设置新字符串值时，oldString 引用的对象会被删除。这是一个问题。有两种可能的解决方案，都涉及自动释放池。一种是在设置新值时自动释放旧值。另一种是本节开头所示的 -stringValue 方法的定义。

这可以确保字符串不会因对象的任何操作而意外销毁。另一种常见做法是用 -copy 消息替换 -retain 消息。如果实例变量可能是可变的，这很有用。如果它是不可变的，-copy 等同于 -retain。如果它是可变的，调用者将得到一个对象，该对象不会因向其发送的其他消息而改变。

### 支持自动垃圾回收

```
$ gcc -c -framework Cocoa -fobjc-gc-only collected.m
$ gcc -c -framework Cocoa -fobjc-gc collected.m
```

自 OS X 10.5 起，Apple 将自动垃圾回收引入了 Objective-C。这可以让程序员的生活更轻松，但在大多数情况下会带来性能损失。Apple 的回收器使用大量内存来跟踪活跃引用，因此在 iPhone 上不可用。它也不支持旧版 OS X，且在 GNUstep 中支持有限，因此如果你希望编写可移植代码，应避免使用垃圾回收。

如果在垃圾回收模式下编译代码，所有 -retain、-release 和 -autorelease 消息都将被忽略。编译器会自动为每个针对堆内存的赋值操作插入对运行时函数的调用。

要使用垃圾回收器，代码必须带垃圾回收支持编译。这会在 Mac 运行时中，对任何针对堆内存的赋值操作插入一组函数的调用，这些函数在 objc-auto.h 中声明。

这些函数确保垃圾回收器知道写入操作。之所以需要这些函数，是因为回收器是并发的。它会在后台线程中运行，并在找不到对象的引用时删除这些对象。必须通知回收器指针的更新，否则它可能会意外删除你刚刚创建引用的对象。

针对垃圾回收编译时，你有两个选项。如果使用 -fobjc-gc-only 标志编译，你的代码将仅支持垃圾回收。如果使用 -fobjc-gc 标志编译，代码将同时支持引用计数和自动垃圾回收。在编译框架时这很有用。你仍然需要记住在正确位置添加 -retain 和 -release 调用，但你的框架用户可以选择使用或不使用垃圾回收。

## 与 C 互操作

在垃圾回收模式下，并非所有内存都会被扫描。由 malloc() 分配的任何内容对垃圾回收器都不可见。如果你将对象指针作为 void* 参数传递给 C 函数，而该函数将其存储在 malloc() 分配的内存中，那么它对回收器就不可见，并且即使仍有引用指向它，也可能被释放。

通常，在这样做之前，你会向对象发送 `-retain` 消息，但在垃圾回收模式下这不起作用。相反，你必须使用 `CFRetain()` 函数。无论回收器是否在运行，这都会增加对象的引用计数。只有当对象的引用计数为零，且回收器在被跟踪的内存中找不到任何指向它们的引用时，才会释放这些对象。

当你使用完回收器范围之外的引用时，需要调用 `CFRelease()`。不幸的是，这不是唯一需要使用这些函数的情况。在某些情况下，当你将对象作为回调的参数传递时，也需要使用它们。

### 使用弱引用

```objc
@interface WeakDelegate : NSObject
{
    __weak id delegate;
}

@property __weak id delegate;
@end

@implementation WeakDelegate
@synthesize delegate;
@end
```

来源：gc.m

Apple 垃圾回收实现中最好的特性之一是存在 *零化弱引用*。在垃圾回收器出现之前的 Objective-C 文档中，未被保留的指针通常被称为“弱”指针。这些引用允许在对象生命周期结束后继续存在。不幸的是，没有自动的方法来判断它们是否仍然有效。

注意：在引用计数环境中，弱引用（例如引用委托对象的弱引用）通常用于消除保留循环。在跟踪环境中不需要这些，因此你可以对委托指针以及可能存在保留循环的任何其他位置使用强引用。

如果在垃圾回收模式下将对象指针声明为 `__weak`，你将获得一个零化弱引用。在判断对象是否仍然存活时，垃圾回收器不会计算它。如果对象的所有引用都是弱引用，则该对象可以被销毁。之后，读取弱引用将返回 `nil`。弱引用最常用于通知等场景。只要对象在其他地方被引用，你就会保留对它的弱引用并继续向其发送消息，之后它可以被自动清理。

Cocoa 现在附带了一些允许存储弱引用的集合。旧版 Foundation 框架将 NSMapTable 和 NSHashTable 提供为不透明的 C 类型，并附带一组用于使用它们的 C 函数。这些接口仍然可用，但在 10.5 版中，Apple 将这两个 C 类型变成了类。

NSMapTable 类型是 NSDictionary 的一般形式，可用于将任何指针大小的类型作为值和键存储。在垃圾回收下，你还可以使用此类来存储指向强或弱对象指针的映射。这对于 NSNotificationCenter 等场景很有用，这样对象在仍注册接收通知时可以被回收，并在发生这种情况时自动从通知中心移除。

### 分配可扫描内存

```objc
id buffer =
    NSAllocateCollectable(
        10 * sizeof(id),
        NSScannedOption());
```

来源：gc.m

如果使用 malloc() 分配内存，它对垃圾回收器不可见。例如，如果你想要一个包含对象的 C 数组，这将是一个问题。我们已经看到了解决此问题的一个方法。你可以对即将存储的对象调用 CFRetain()。





并在旧值上调用 CFRelease()，然后交换它们。

这并非理想方案，尽管它可行。另一种选择是从垃圾回收器分配一块内存。NSAllocateCollectable() 函数与 malloc() 类似，但有两个重要区别。

第一点是它返回的内存会被垃圾回收。没有相应的 NSFreeCollectable() 函数。当指向缓冲区的最后一个指针消失时，缓冲区将被回收。

> 注意：Apple 的回收器不支持内部引用，因此你必须确保保留指向该区域开头的指针。指向缓冲区中间位置的指针不会阻止其被释放。

第二个区别是该函数的第二个参数定义了你想要的内存类型。如果你打算将缓冲区用于对 C 类型进行排序，可以直接在这里传入零。如果传入 NSScannedOption，则返回的缓冲区会被扫描为对象指针的可能位置，以及 NSAllocateCollectable() 返回的其他内存区域的指针。

## 常见 Objective-C 模式

每种编程语言都鼓励一组不同的设计模式。理解 Foundation 框架中使用的常见模式，能让你更容易理解整个框架，也能让编写 Objective-C 代码变得更加容易。

本章概述了 Objective-C 中一些最常见的模式。如果你想了解更多，可以在 Erik M. Buck 和 Donald A. Yacktman 合著的《Cocoa 设计模式》（Addison-Wesley，2009）中找到更详细的概述。

### 支持两阶段创建

```
NSMutableString *buffer =
[[NSMutableString alloc] init];
NSMutableArray *array =
[[NSMutableArray alloc]
initWithObject: buffer];
```

来源：allocWithInit.m

你可能已经见过的一种模式是两阶段创建模式。在传统的、pre-NeXT 的 Objective-C 中，你通过向类发送 +new 消息来创建对象。当你实现一个新类时，会重写 +new 以调用超类的实现，然后执行该类的初始化。

NeXT 改变了这一点，将对象创建和对象初始化分成了两个不同的方法。+new 方法仍然有效，但现在它向类发送 +alloc 消息，并向返回的对象发送 -init 消息。

+alloc 方法本身默认会调用 +allocWithZone:。它以 NSZone 作为参数。这是一个封装分配区的不透明类型。在 NeXT 系统上曾被大量使用，以充分利用这些机器自带的极少内存。它在 OS X 上效果不佳，且并非所有类都正确支持，因此在很多现代 Objective-C 代码中，它有点像是一个残留功能。

当你创建一个新类时，会重写 -init 方法，或提供一个新的指定初始化器。

> 注意：在 GCC 中仍能找到旧式创建的一些痕迹。当使用 +new 创建对象时，通常会先创建新实例，然后在类方法中将其赋值给 self。GCC 中有一些代码支持此功能，允许从类方法访问实例变量。此功能早已弃用，因此当你尝试时现在会收到警告。

重写 +alloc 非常罕见。偶尔，人们会这样做以实现每类池或强制单例，但这相当不寻常。如果你正在实现一个单例类，可以重写 +alloc，如果已存在实例则返回该实例。我们将在本章后面介绍这一点。

### 复制对象

```
@interface Pair : NSObject <NSCopying>
@property (nonatomic, retain) id first, second;
@end

@implementation Pair

@synthesize first, second;

- (id)copyWithZone:(NSZone *)aZone
{
    Pair *new = [self->isa allocWithZone: aZone];
    new.first = first;
    new.second = second;
    return new;
}

@end
```

来源：copy.m

Foundation 框架包含一个名为 NSCopyObject() 的函数。你可能会合理地期望它会复制一个对象，而且你几乎是对的。它会创建一个与原对象同类的新对象，然后使用类似 memcpy() 的东西将实例变量复制过去。

这对于只包含原生 C 类型作为实例变量的对象效果很好，但对其他对象则不太理想。复制对象指针时需要向其发送 -retain 消息。C 指针可能需要做一些其他处理，特别是如果它们是从其他库返回的不透明类型。

如果没有关于对象之间确切关系的信息，复制函数就无法自动创建真正的副本。有些对象甚至不应该支持复制。例如，你期望复制一个封装套接字的对象的语义是什么？你会得到两个封装同一套接字的对象吗？

真正知道如何复制对象的只有对象本身。如果对象实现了 NSCopying 协议，你可以向它发送 -copyWithZone: 消息来获取副本。它以 NSZone 作为参数。

如今的大多数代码不再费心处理 NSZone。NSObject 提供了一个 -copy 方法，它只是以默认区作为参数调用 -copyWithZone:。虽然你可以随时调用 -copy，但应该实现 -copyWithZone:。

此方法通常首先向接收者的 isa 指针发送 +allocWithZone: 消息，从而创建一个新实例。然后它可能会调用一个初始化器，或者自己填充实例变量。

注意：如果你从实现了 NSCopying 协议的超类继承，应该在 -copyWithZone: 实现中向 super 发送 -copyWithZone: 消息，然后仅复制子类添加的实例变量。

由 -copy（或 -copyWithZone:）返回的对象应与由 +alloc（或 +allocWithZone:）返回的对象以相同方式处理。其初始保留计数为一，因此你必须记住在某个时刻向其发送 -release 或 -autorelease 消息，以避免内存泄漏。

### 归档对象

```
void roundTripWithArchiver(id object, Class coderClass, Class decoderClass)
{
    NSData *data = [coderClass archivedDataWithRootObject: object];
    id copy = [decoderClass unarchiveObjectWithData: data];
    NSCAssert(data, @"Archiving failed:");
    NSCAssert(copy, @"Unarchiving failed:");
    NSCAssert([object isEqual: copy], @"Integer wasn't copied correctly:");
    NSCAssert([[object string] isEqual: @"string"], @"string wasn't copied correctly:");
}
```

来源：archive.m

通常，你需要程序状态的某些部分能够持续存在，时间长于单次调用。如第 7 章所述，你可以将一些纯数据对象类型存储在属性列表中，但存储任意对象呢？

你可以将数据以某种自定义（或公开）格式写出，然后从中重新创建对象。不过，仅仅因为想让少数几个对象持久化而定义新文件格式，大多数程序员不愿意付出这样的努力。

幸运的是，Foundation 在 NSCoding 协议中提供了答案。该协议定义了两个方法：-initWithCoder: 和 -encodeWithCoder:。许多标准类实现了此协议，自己实现也相对容易。

作为参数传递给这些方法的对象是一个编码器。这是一个封装某种数据表示的类。在旧系统上，这通常是 NSArchiver，但在新系统上通常是 NSKeyedArchiver。旧的 NSArchiver 接口只是让你写入一系列（带类型）值。不过，键值归档支持存储类似字典的东西。它们允许你存储键值对，然后以不同的顺序读取它们。

支持归档有两个部分。你的对象必须能够将自身写入归档，并且能够将自身读回。在 -encodeWithCoder: 方法中，你必须将对象的所有状态写入编码器。

这不一定意味着对象的所有实例变量。有些对象的实例变量仅用于缓存可以从其他地方重建的信息。通常在唤醒后重建这些变量比存储它们更好。

支持键值编码器和非键值编码器是个好主意。通常，非键值归档器



```
- (void)encodeWithCoder: (NSCoder *)aCoder
{
    if ([aCoder allowsKeyedCoding])
    {
        [aCoder encodeInt: integer
        forKey: @"integer"];
        [aCoder encodeObject: string
        forKey: @"string"];
    }
    else
    {
        [aCoder encodeValueOfObjCType: @encode(int)
        at: &integer];
        [aCoder encodeObject: string];
    }
}
```

From: archive.m

用于临时编码（例如，通过网络传输），而键控编码器用于持久数据。

键控归档器为归档原始类型提供了更方便的方法。你可以发送诸如 -encodeInt:forKey: 之类的消息。旧式归档器只有一种方法来存储原始 C 类型，该方法接受 Objective-C 类型编码和变量指针。

加载时的相应方法可能稍微复杂一些。归档器为其存储的每个对象存储类版本。你应该在 +initialize 中通过发送一条

```
- (id)initWithCoder: (NSCoder *)aCoder
{
    if ([aCoder versionForClassName: [self className]] == 0)
    {
        [self release];
        return nil;
    }

    if ([aCoder allowsKeyedCoding])
    {
        integer = [aCoder decodeIntForKey: @"integer"];
        string = [aCoder decodeObjectForKey: @"string"];
    }
    else
    {
        [aCoder decodeValueOfObjCType: @encode(int)
        at: &integer];
        string = [aCoder decodeObject];
    }

    string = [string retain];
    return self;
}
```

From: archive.m

当你更改对象的实例变量布局时，向自身发送 +setVersion: 消息。

-initWithCoder: 方法可能需要加载程序旧版本的归档，因此它应该检查版本，如果对应旧版本，则以不同方式处理归档。

同样重要的是，仅当超类符合 NSCoding 协议时，才调用这两个方法的超类实现。如果不符合，但又有一些你希望持久化的状态，那么你有责任归档这些状态以及子类的实例变量。

### 创建指定初始化器

```
16 - (id)initWithSelectorName: (NSString *)aSel
17 arguments: (NSArray *)args
18 {
19 if (nil == [super init])
20 { return nil; }
21 selector = [aSel copy];
22 arguments = [args mutableCopy];
23 return self;
24 }
25 - (id)initWithSelectorName:(NSString *)aSel
26 {
27 return [self initWithSelectorName: aSel
28 arguments: nil];
29 }
30 - (id)init
31 {
32 return [self initWithSelectorName: nil];
33 }
34 }
```

From: designatedInit.m

迄今为止我们所看到的大多数类都是使用 -init 方法进行初始化的。该方法是 NSObject 中的指定初始化器。如果你子类化 NSObject，通常会重写此方法。当创建新的 NSObject 子类时，
其所有实例变量都设置为零。
你的初始化器随后可以将其中一些设置为其他值，并获取对象所需的任何其他资源。

> 注意：NSObject 中的 -init 方法
> 什么也不做，它只是返回 self。这
> 意味着在 NSObject 的直接子类中避免向
> super 发送 -init 消息很有诱惑力。
> 这通常被视为不良
> 做法，因为 NSObject 上的分类可能会
> 用实际执行某些操作的方法替换此方法。

并非所有类都将 -init 作为其指定初始化器。按照惯例，接受参数最多的初始化器是指定初始化器。所有其他初始化器方法都会调用这个。

这种方法使子类化容易得多。许多类提供了许多用于初始化的便捷方法。如果你必须在每个子类中重写所有这些方法，你最终会写出大量没有任何价值的代码。

如果超类使用指定初始化器模式，你只需要重写一个初始化器。本节中的示例取自 LanguageKit 中的 LXMessageSend 类。这是一个表示消息发送操作的抽象语法树节点。超类的指定初始化器是 -init，因此此类从其自己的指定初始化器中调用它。此类重写 `-init`，但重写版本调用此类的指定初始化器。如果你子类化此类，你只需要重写 `-initWithSelectorName:arguments:` 方法，并且只有在添加需要初始化的实例变量时才需要这样做。向你的类发送 `-init` 消息的人将得到一个已初始化的实例。

### 强制执行单例模式

```
@implementation Singleton
static Singleton *sharedInstance;

+ (void)initialize
{
    if ([Singleton class] == self)
    {
        sharedInstance = [self new];
    }
}

+ (Singleton *)sharedInstance
{
    return sharedInstance;
}

+ (id)allocWithZone:(NSZone *)aZone
{
    if (sharedInstance &&
        [Singleton class] == self)
    {
        [NSException raise:NSGenericException
            format: @"May not create more than one instance of singleton."];
    }

    return [super allocWithZone: aZone];
}

@end
```

From: singleton.m

单例是面向对象版本的全局变量。单例类只有一个实例。Objective-C 中有很多这样的类，但它们都遵循相同的一般模式。

本节开头的示例是一个骨架类，只允许创建其自身的单个实例。这遵循了响应 +sharedInstance 消息时返回单例实例的惯例。许多单例类将类名放在此消息名称中，代替 Instance。

例如，要在 AppKit 应用程序中获取共享应用程序对象，你会向 NSApplication 发送 +sharedApplication 消息。这个类是单例的一个特例，因为它将其共享实例存储在全局 NSApp 变量中。如果应用程序已经启动，你可以直接使用此变量，避免发送消息来获取应用程序对象。

单例中最常见的错误是在创建时引入竞争条件。这个特定的单例将其自身的实例存储在私有变量中。在 +sharedInstance 方法中创建它很有诱惑力。这对单线程应用程序工作正常，但多线程应用程序呢？

如果你从两个线程同时发送 +sharedInstance 消息，会发生什么？两者都可能测试变量，发现它尚未创建，然后创建它。为了绕过这个问题，你可以使用锁。

一个更简单的解决方案是在 +initialize 方法中创建实例。当第一条消息发送到类时，运行时会调用此方法。运行时有责任确保在其他线程向类传递任何消息之前，此方法先完成。¹

¹ GCC 运行时中存在一个长期存在的错误，阻止此功能正确工作，但在 GNUstep 运行时中已修复。

注意：Apple 文档建议在 +sharedInstance 方法中使用 @synchronized(self) 来创建单例。与本节提出的方法相比，该方法不仅明显更慢，而且需要更多代码，因此没什么可推荐的。

在单例中不需要重写 +allocWithZone:，但如果你重写，它会提供一些额外的运行时检查。如果在单例实例创建后尝试为类分配新实例，示例代码将抛出异常。

注意 +allocWithZone: 和 +initialize 方法中的测试。这些对于子类化是必需的。如果有人为你的单例对象创建子类，你不希望抛出异常。子类化单例相当棘手，因此如果你不想支持它，可以跳过这个额外测试。

### 委派

Objective-C 不支持多重继承。这不是一个巨大的限制，因为使用多重继承非常困难



嗯，但对于某些问题来说，它似乎是自然的解决方案。

委托模式背后的理念与继承和原型背后的理念类似：你允许一个对象定义另一个对象的部分行为。

在Foundation框架中你不会经常看到这种模式，但在AppKit或UIKit代码中非常常见。每个用户界面对象都使用委托，允许你定义响应用户界面事件时发生的情况。

多种模式与委托相关，它们都与一条通用规则相关：应优先使用对象组合而非继承。这对于松耦合很重要，因为它使代码重用变得容易得多。

如果你有一个带有三个子类的C++类，这些子类提供了其行为的某些方面，那么修改它比一个Objective-C类要困难得多，后者将其功能的某些方面委托给其他三个类。

### 提供外观

```
@interface Control : View
{
    id cell;
}
@end
@implementation Control
- (id)selectedCell
{
    return cell;
}
- (BOOL)isEnabled
{
    return [[self selectedCell] isEnabled];
}
- (void)setEnabled:(BOOL)flag
{
    [self setEnabled: flag];
    [self setNeedsDisplay:YES];
}
@end
```

来自：facade.m

委托的一个非常常见用途是外观模式。它将一个或多个私有或半私有对象封装在公共接口中。在Objective-C中，这非常常用于提供类似多重继承的功能，其中一个对象结合了几个不同对象的行为，并将其部分功能委托给每个对象。

AppKit中的NSControl层次结构是一个很好的示例。该层次结构中的类从NSView继承行为，并将行为委托给NSCell子类。NSView提供图形上下文、事件处理和与视图层次结构交互等功能。单元格提供绘图等功能。本节顶部的示例是NSControl的（非常）简化版本。

在OS X中单击按钮时，你通常是在单击NSButton的实例，它是使用NSButtonCell进行实现的NSControl子类。作为程序员，你可以几乎互换地使用控件，也可以重用它们包含的单元格。例如，如果你在表格或大纲视图中看到一个按钮，它是用NSButtonCell绘制的，而不是NSButton。

在第19章中，我们将探讨使用Objective-C转发机制来快速轻松地实现这种外观。直接调用包装对象或对象中的方法来实现它们也是可能的，而且很常见。

这种方法比多重继承灵活得多，因为它允许同一个类与许多不同的委托一起使用。在C++中，你会使用模板类来实现相同的效果。它们各有优势。Objective-C版本生成的代码少得多，这意味着更好的指令缓存使用。C++版本使得某些类别的优化（主要是内联）在编译时更容易。

### 创建类簇

```
static Pair *placeHolder;
+ (void)initialize
{
    if ([Pair class] == self)
    {
        placeHolder = [self alloc];
    }
}
+ (id)allocWithZone: (NSZone*)aZone
{
    if ([Pair class] == self)
    {
        if (nil == placeHolder)
        {
            placeHolder =
            [super allocWithZone: aZone];
        }
        return placeHolder;
    }
    return [super allocWithZone: aZone];
}
- (Pair*)initWithFloat: (float)aFloat b
{
    return [FloatPair alloc initWithFloat: a
    float: b];
}
- (Pair*)initWithInt: (int)a int: (int)b
{
    return [IntPair alloc initWithInt: a int: b];
}
```

来自：classCluster.m

类簇在Objective-C中非常常见。许多Foundation类都是类簇，你可能会发现实现更多自己的类簇很有用。

类簇是一个*抽象超类*，它隐藏了具体子类。在Objective-C中比许多其他语言更容易实现，因为没有用于对象创建的关键字。当你向类发送消息请求新实例时，该类可能返回其自身的实例，但也可能返回某个子类的实例。

如果使用`+arrayWithObjects:`创建一个`NSArray`，你可能会得到一个包装简单C数组的子类。如果使用`+arrayWithArray:`创建一个，你可能会得到一个只是引用另一个数组的子类。

另一个很好的例子是`NSNumber`。它包装一个单个C原始值。你可以使用两个实例变量来实现这一点：所有可能值类型的联合体，以及另一个指示它是哪个的变量。这会浪费大量空间并且相当复杂。更简单的解决方案是为你支持的每种类型实现一个不同的子类。

大多数类簇提供命名构造函数，例如`+numberWithFloat:`，用于创建正确子类的新实例。如果使用`+alloc`创建它们，你通常会得到一个占位符类，然后在响应initialize消息时得到真实对象。

示例是一个`Pair`类。它不声明任何实例变量，也从不直接使用。如果向这个类发送`+alloc`消息，你会得到一个*单例*实例。当你向它发送初始化消息时，你会得到两个私有子类之一的实例。

```
@implementation IntPair
- (Pair*)initWithInt: (int)a int: (int)b
{
    first = a;
    second = b;
    return self;
}
- (NSString*)description
{
    return [NSString stringWithFormat: @"(%d, %d)",
            first, second];
}
- (float)firstFloat { return (float)first; }
- (float)secondFloat { return (float)second; }
- (int)firstInt { return first; }
- (int)secondInt { return second; }
@end
```

来自：classCluster.m

这些具体子类中的每一个都很简单。它们都声明两个实例变量：一个是int，另一个是Float。它们各提供一个初始化器，该初始化器仅从超类调用，然后它们重写这些方法。

这个示例在超类中没有提供任何有用的方法。在实际实现中，你可能会看到超类中实现的比较或算术方法，它们是基于此处显示的四个方法。或者，它们可能在单独的类别中提供。

类簇隐藏了实现的所有细节。你可以更改私有子类的任何方面，而无需修改甚至重新编译使用它们的代码。这是Objective-C中代码重用比C++等语言更常见的原因之一。在Objective-C中，生成具有公共接口和私有实现的代码非常容易，而使用它的任何代码都不依赖于实现的任何方面。

子类化类簇通常需要实现少量原始方法。超类中的其他方法都是基于这个核心功能实现的。我们将在第7章的子类化集合部分更详细地探讨这一点。

例如，如果你想创建NSString的新子类，必须实现-length和-characterAtIndex:。该类中的所有其他方法都只是调用这两个方法。更高效的实现还会实现-getCharacters:range:。

## 使用运行循环

```
[[NSRunLoop currentRunLoop] run];
```

来自：timer.m

定义大多数非平凡Objective-C程序结构的设计模式是运行循环。一般来说，运行循环等待来自一个或多个事件源的数据，然后响应它们执行代码，从而提供事件驱动的编程模型。

Foundation框架在NSRunLoop类中提供运行循环实现。如果你正在编写应用程序，通常会自动为你创建一个实例。你也可以在命令行工具中显式创建一个。

应用程序中的主运行循环监听来自窗口服务器的事件，对应于按键、鼠标移动、触摸事件等。各种其他类隐式地将事件源添加到运行循环中。例如，我们将在第8章中介绍的NSTimer类，将定时器事件源添加到运行循环，允许你在特定时间执行某些操作。

第16章中介绍的通知机制允许你通过运行循环传递程序中任意事件的通知，你还可以使用NSFileHandle注册文件描述符活动的通知。

运行循环本身与内存管理相关。每个运行循环迭代都有自己的自动释放池。这意味着在运行循环迭代期间收到-autorelease消息的对象将在迭代结束时被销毁（除非在其他地方被保留）。





正因为如此，而且由于运行循环用于传递来自用户输入的事件，因此最好将单个运行循环迭代中完成的工作量保持在尽可能小的范围内。

在大多数程序中，您不需要直接与运行循环交互。它在后台运行，而其他类提供了更方便的接口。

## 数字

Objective-C 与 Smalltalk 之间的一大区别在于，Objective-C 继承了完整的原始（非对象）C 类型。按大小递增顺序，这些类型为 **char**、**short**、**int**、**long** 和 **long long** 整数，同时具有 **signed** 和 **unsigned** 变体，以及两种浮点类型：**float** 和 **double**。

这些类型的行为与 C 中完全相同，包含类型提升规则。您还会发现 Objective-C 编译器支持 **long double** 类型，该类型取决于架构。

请注意，这与 Java 非常相似，Java 中有一小部分非对象类型，但存在一些非常重要的差异。在 Java 中，*intrinsic types* 被定义为固定大小。在 C 中，它们被定义为具有最小精度。例如，规范规定 **int** 具有“执行环境架构建议的自然大小”，而在 Java 中，它被明确定义为“32 位有符号二进制补码整数”。

除了原始类型，C 还支持通过 typedef 关键字为现有类型定义新名称。这样做最常见的原因是，规范并未要求任何标准类型具有特定大小，只要求每个类型至少与前一个类型一样大。特别是，当前已部署的平台中，int 可以是 16、32 或 64 位，因此您不能依赖这些类型的任何特定大小。

OS X 支持 ILP32 和 LP64 模式。这种简写用于描述哪些 C 类型具有哪些大小。ILP32 表示 int、long 和指针均为 32 位。LP64 表示 long 和指针为 64 位数量，且隐含其他值更小。相比之下，Microsoft Windows 在 64 位架构上是 LLP64 平台；int 和 long 均保持 32 位，只有指针和 long long 为 64 位。如果您假设可以安全地将指针强制转换为 long，这会造成问题——这在几乎所有平台上都有效，包括 Win32，但在 Win64 上无效。

将指针强制转换为整数的问题是一个严重问题。long long 类型至少为 64 位，因此在任何当前平台上，它都足够大以存储任何指针，但在任何 32 位或 16 位平台上，它可能太大。C99 引入了 `intptr_t` typedef，其大小正好与指针相同。Apple 引入了一个等效类型：`NSInteger`。这在 Cocoa 框架中广泛使用，并且始终与指针大小相同。还有一个无符号版本 `NSUInteger`。

在 GUI 代码中，您经常会遇到 `CGFloat` 或 `NSFloat`。它们彼此等效。两者的大小均为指针大小，因此在 32 位平台上它们是 `float`，在 64 位平台上它们是 `double`。

### 在集合中存储数字

```
6 NSMutableArray *array = [NSMutableArray array];
7 [array addObject:[NSNumber numberWithInt: 12]];
```

> 来自：numberInArray.m

所有标准 Objective-C 集合类都允许您存储对象，但通常您也希望在其中存储原始类型。解决方法是 _装箱_——将原始类型包装在对象中。

`NSValue` 类层次结构用于此目的。`NSValue` 是一个旨在包装单个原始值的类。这个类非常通用，是 _类簇_ 的一个示例。当您创建 `NSValue` 的实例时，您会得到某个子类，该子类专门用于存储不同种类的数据。如果您在 `NSValue` 中存储指针，您不希望实例占用与包含 NSRect（一个包含四个 NSFloat 的 C 结构体）一样多的空间。

NSValue 的一个具体子类尤其重要：NSNumber。这个类旨在包装单个数值，并可以从任何 C 标准整数类型初始化。

这两个类的指定构造方法是 -valueWithBytes:objCType。第一个参数是指向某个值的指针，第二个参数是该类型的 Objective-C 类型编码。类型编码是表示特定类型的字符串。它们在 Objective-C 中大量用于内省；您可以找出类中任何方法或实例变量的类型编码字符串，然后解析它以获取相关的编译时类型。

您可以使用 @encode() 指令获取任何类型的类型编码。这类似于 C 中的 sizeof()，但它不以整数返回大小，而是以 C 字符串返回类型编码。在使用类型编码时，一个非常方便的技巧是使用 typeOf() GCC 扩展。它返回表达式的类型。您可以将其与 @encode() 结合使用，如下所示：

```
NSValue *value =
[NSValue valueWithBytes: &aPrimitive
        objCType: @encode(typeOf(aPrimitive))];
```

此代码片段将返回包装 aPrimitive 的 NSValue，并且无论原始类型如何都有效。您可以将其包装在宏中，但如果这样做，请小心不要将其传递给带有副作用的表达式。

请注意，您必须传递指向原始值的指针。此方法将使用类型编码来确定原始类型的大小，然后复制它。

更常见的是，您将使用其他构造方法之一。例如，如果您想从整数创建 NSNumber 实例，可以这样做：

```
NSNumber *twelve = [NSNumber numberWithInt:
12];
```

然后可以将生成的对象添加到集合中。与 NSValue 不同，NSNumber 实例是有序的，因此您可以对包含 NSNumber 实例的集合进行排序。

```
NSArray *a = [NSArray arrayWithObjects:
    [NSNumber numberWithLongLong:
        ULLONG_MAX],
    [NSNumber numberWithInt: -2],
    [NSNumber numberWithFloat: 300.057],
    [NSNumber numberWithInt: 1],
    [NSNumber numberWithDouble: 200.0123],
    [NSNumber numberWithLongLong: LLONG_MIN],
    nil];

NSArray *sorted =
    [a sortedArrayUsingSelector: @selector(compare
        :)];
NSLog(@"%@", sorted);
```

来自：numberArray.m

numberArray.m 示例将一组 NSNumber 实例存储在数组中，然后使用 –compare: 选择器对它们进行排序。如您从输出中所见，排序强制执行，与数字的创建方式无关。

```
2010-03-15 14:50:48.166 a.out[51465:903] (
    "-9223372036854775808",
    "-2",
    "1",
    "200.0123",
    "300.057",
    18446744073709551615
)
```

来自 numberArray.m 的输出

### 执行十进制算术

```
NSDecimalNumber *one =
    [NSDecimalNumber one];
NSDecimalNumber *fortyTwo =
    [NSDecimalNumber decimalNumberWithString: @"42"]
    ;

NSDecimalNumber *sum =
    [one decimalNumberByAdding: fortyTwo];
NSDecimalNumber *accumulator = [sum decimalValue];
NSDecimalNumber *temp = [fortyTwo decimalValue];
NSDecimalNumber *multiplier = &accumulator, &
    temp, NSRoundPlain);
temp = [one decimalValue];
NSDecimalNumber *multiplyBy: &accumulator, &temp,
    NSRoundPlain);
NSDecimalNumber *result =
    [NSDecimalNumber decimalNumberWithDecimal:
    accumulator];
```

来自：decimal.m

C 为您提供两种处理数字的选项：整数和浮点值。浮点值由两个组件组成：尾数和指数。其值为 2 的指数次方乘以尾数。

浮点值的问题是它们是二进制的。这意味着它们的精度以二进制数字定义，这并不总是您想要的。例如，对于财务应用程序，您可能需要将金额精确存储到四位小数。使用浮点值无法实现这一点；例如 0.1 这样的值无法由任何有限



二进制浮点数，正如三进制中的0.1（三分之一）无法用任何有限小数序列表示。

二进制数是一组二的幂的和，正如十进制数是一组十的幂的和。对于小数值，小数点后的数字表示二分之一、四分之一、八分之一，以此类推。如果你尝试通过相加二的幂来创建0.1的值，你永远无法成功，尽管你会越来越接近。当你尝试通过相加十的幂来创建三分之一时（三个十分之一，加上三个百分之一，加上三个千分之一，以此类推），也会发生完全相同的情况。

一种解决方案是使用定点算术。与其存储美元，不如存储分的百分之一。然后你必须记住对值进行归一化，并且受限于整数类型的范围。Objective-C提供了另一种选择：十进制浮点类型。

NSDecimal类型是一个表示十进制值的C结构。有些奇怪的是，没有用于创建这些值的C API。你必须创建一个NSDecimalNumber实例，然后向其发送-decimalValue消息。

然后你有两种算术选择。NSDecimalNumber实例是不可变的。你可以将算术结果作为新实例创建——例如，向其中一个发送decimalNumberByAdding:消息。

或者，你可以使用直接修改结构体值的C API。

如果你只是执行一个算术操作然后将结果存储在对象中，第一种选择更简单。如果你要执行多个步骤，使用C API会更快。因为这些API修改结构体，所以不需要为每个中间步骤创建新对象。

注意：C1X规范包含十进制数字类型，一些编译器将其作为扩展支持。NSDecimal类型与这些不兼容。在大多数平台上这并不重要。如果你针对的是类似IBM的POWER6（具有十进制算术硬件）的东西，那么直接使用十进制类型更好。

这两者都不特别快。十进制数字表示为数字数组，在两个数字归一化后，这些数字成对进行操作。你可以期望得到与软件浮点实现相似的性能——可能略差，因为NSDecimal使用不广泛，因此没有成为大量优化工作的焦点。

NSDecimalNumber是NSNumber的子类，因此下一节中我们将看到的所有将NSNumber转换为字符串的方法都按预期工作。你也可以使用数字对象上的标准方法将它们转换为C原始类型，但这些方法可能会截断或近似十进制值。

### 在字符串和数字之间转换

```
int answer = (int) * intValue();
NSString *answerString =
[NSString stringWithFormat: @"%d", answer];
NSNumber *boxedAnswer =
[NSNumber numberWithInt: answer];
NSString *answerString isEqualToString:
(boxedAnswer stringValue);
@"Both strings should be the same");
```

来自：strtonum.m

在数字和字符串之间转换有几种方法。许多表示简单数据的对象都有类似-intValue的方法，用于返回接收器的整数表示。

NSString在这个家族中有几种方法。如果你有一个包含数值的字符串，可以向其发送-doubleValue、-floatValue、-intValue或-longLongValue消息，将其转换为这些类型之一。在向Foundation进行64位安全转换时，你也可以向其发送-integerValue消息。这将返回一个NSInteger。

将整数转换为字符串的反向操作有几种方法。我们将在第6章中看一种方法：NSString上的+stringWithFormat:方法允许你从任何原始C类型构建字符串，就像你使用sprintf()构建C字符串一样。

如果你已经在NSNumber实例中有一个数字，有两种方法可以获取字符串，其中一种是另一种的包装器。-descriptionWithLocale:方法返回根据指定区域设置格式化数字生成的字符串。

实际上，这本身不执行翻译。它向新的NSString发送-initWithFormat:locale:消息。格式字符串取决于数字的类型：例如，double将使用"@%x0.16g"格式字符串转换。这使用最多16位有效数字，并在需要时使用指数。

小数分隔符取决于区域设置。如果你向NSNumber发送-stringValue消息，这相当于发送-descriptionWithLocale:消息，参数为nil。这使用标准区域设置，即没有任何本地化，因此结果在任何平台上都相同。

### 从字符串读取数字

```
NSScanner *parser =
    [NSScanner scannerWithString: @"1 plus 2"];

int operands[2];
NSString *operation;

[parser setCharactersToBeSkipped:
    [[NSCharacterSet whitespaceCharacterSet]]];

[parser scanInt: operands];
[parser scanCharactersFromSet:
    [NSCharacterSet letterCharacterSet]
    intoString: &operation];

[parser scanInt: &operands[i]];
```

来自：scanner.m

任何C程序员学习使用的第一件事之一是printf()和scanf()函数。它们非常、非常相似——一个几乎是另一个的逆运算——它们允许你构建格式化字符串并从中解析数据。我们已经看到NSString有一个printf()的粗略类似物，因此你可以从格式字符串和变量构建字符串，但Objective-C中scanf()的等价物是什么？给定一个字符串，我们如何从中解析值？答案在于NSScanner类。这个类是一个非常强大的分词器类。你创建一个附加到字符串的NSScanner实例，然后一次一个地从中扫描值。你向扫描器发送的所有消息都具有相同的形式。它们接受一个变量指针并返回一个BOOL，指示是否成功。扫描器在字符串中存储当前扫描索引，并且仅在扫描成功时递增它，因此你可以以不同的方式尝试解析下一个字符。你还可以非常容易地使用NSScanner实现读前和回溯。如果你向它发送-scanLocation消息，它将返回字符串中的当前索引。然后你可以尝试扫描一些内容，遇到错误，并通过发送-setScanLocation:消息来回溯，重置旧索引。

NSScanner中最强大的方法之一是-scanCharactersFromSet:intoString:。它从当前扫描点读取一个字符串，直到遇到不在指定集合中的字符。正如我们在第6章中将看到的，你可以用任意字符集构建NSCharacterSet实例，也可以使用标准集合之一。

本节开头的示例从字符串中读取一个数字，然后是一个单词，然后是另一个数字。数字使用内置的-scanInt:方法读取，但单词稍微复杂一些。它使用一个NSCharacterSet，在这里是所有字母的集合。

这不是示例中使用的唯一NSCharacterSet。这个扫描器还被配置为跳过空白字符。向扫描器发送的setCharactersToBeSkipped:消息告诉它忽略作为参数传递的集合中的任何字符。

传递空白字符集告诉它跳过调用之间出现的任何空白。如果在发送扫描消息时扫描器开始读取的位置上有这个集合中的字符，它将跳过它们。它在解析标记时不会跳过这些字符，因此在字符串中放置'1 2'将被读取为两个单独的数字，而不是12。

## 操作字符串

Objective-C提供两种字符串：C字符串和Objective-C字符串，也称为*字符串对象*。作为编译器扩展，GCC还允许你使用Pascal字符串，但这些字符串很少见，并且仅为了与Pascal库兼容而受到支持。

C字符串是一种非常原始的数据类型。它是一个字符数组，以NULL字节终止。它没有字符编码的概念，可以用于存储任何不包含零字节的字节序列。UTF-8专门设计为可与C字符串一起使用：它是一种可变宽度编码，即使在多字节序列中也不使用零字节。

Objective-C字符串是一种更高级的抽象。它作为UTF-16字符序列访问，但其内部表示是私有的。如果你为GNU编译Objective-C



### 创建常量字符串

```
const char* cstring = "C string";
NSString *objcstring = @"Objective-C string";
CFStringRef cfstring = CFSTR("Core Foundation string");
```

From: constantStrings.m

在 OS X 上，Objective-C 字符串与 Core Foundation (CF) 字符串是免费桥接的。常量 CF 字符串的表示方式与 GNU 运行时 Objective-C 字符串类似，但有一些区别。它们的 `isa` 指针指向 Core Foundation 框架中存在的外部引用，因此不需要链接 Objective-C 运行时或 Foundation 框架即可工作。它们还有一个 flags 字段，允许其内部表示为 UTF-8 或 UTF-16，具体取决于哪种对其内容更高效。

常量 Objective-C 字符串是通过在常量 C 字符串字面量前加上 at 符号来创建的，如 @"string"。你也可以在 C 和 Objective-C 代码中使用 CFSTR() 宏来创建常量 Core Foundation 字符串。该宏调用编译器内置函数，生成一个常量字符串对象。

### 比较字符串

```
NSString *twelve = @"12";
NSString *twelveFromInt =
[NSString stringWithFormat: @"%d", 12];
NSNumber *numberTwelve =
[NSNumber numberWithInt: 12];
if ([twelve isEqualToString: twelveFromInt])
NSLog(@"Both strings are equal");
if (twelve == twelveFromInt)
NSLog(@"Both strings are identical");
if (twelve == @"12")
NSLog(@"Constant strings are identical");
if ([twelve isEqual: numberTwelve])
NSLog(@"String is equal to number");
```

From: CompareStrings.m

比较字符串相等性最简单、最明显的方法是使用 C 比较运算符 ==。不幸的是，这实际上对字符串不起作用，可能导致一些微妙的错误。它测试两个对象是否相同，而不是是否相等。它测试它们是否是同一个对象，而不是它们是否是具有相等值的对象。

比较两个指针比比较两个字符串快得多，甚至比发送消息更快。在某些情况下，先尝试指针比较可能更快。指针比较的结果是知道两个字符串是相同的，或者可能是相同的。它永远不会告诉你它们肯定不同。如果你经常比较相同的字符串，这可以使代码更快，但通常是过早优化的一个例子。

如果要测试两个字符串是否相等，应该使用 -isEqualToString: 方法。请注意，这期望参数是另一个 Objective-C 字符串。你可以通过向任何两个 Objective-C 对象发送 -isEqual: 消息来比较它们，但由接收者决定认为哪些其他对象是相等的。

在本节开头的示例中，编译器通常会合并常量字符串，因此 twelve 和字面量 @"12" 将是同一个对象。这不是保证的，但编译器不这样做也没有充分理由。

字符串与 NSNumber 实例之间的比较更有趣。你可能期望这会将字符串与向数字发送 -stringValue 的结果进行比较，但事实并非如此。

这一点很重要，因为相等性必须具有交换性。如果 [a isEqual: b]，那么大量代码会假设 [b isEqual: a]。这在集合类中尤其正确。例如，如果你将两个对象插入 NSMutableSet，而相等性在一个方向上成立但另一个方向上不成立，那么结果是未定义的。

通常，当你想要比较字符串——或者实际上任何对象——时，你想要知道的不仅仅是它们是否相等，还有它们的顺序。对于字符串，事情开始变得有点复杂。给定两个数字，它们之间有一个单一的规范顺序。对于字符串，有几个定义良好的强顺序。"étoile"、"Étoile" 和 "Étoile" 应该按什么顺序排列？

如果你进行不区分大小写的比较，第一个和最后一个将具有相同的等级。带重音字母是紧跟在其不带重音变体之前还是之后，或者在所有不带重音字母之前还是之后，取决于你的区域设置。当你有一个文件列表时，如果你将 "file10" 排在 "file2" 之前，用户可能会感到恼火，尽管那是两个文件名的字典顺序。

对于仅基于字符值的简单比较，你可以使用 -compare: 方法。这与所有其他比较结果一样，返回一个 NSComparisonResult，这是一个具有三个可能值的枚举类型：NSOrderedAscending、NSOrderedSame 和 NSOrderedDescending。如果你正在向用户展示数据，应该改用 -localizedCompare:。这将根据用户所选语言定义的规则返回两个字符串的顺序。这两者都是围绕这个通用比较方法的包装器：

```
- (NSComparisonResult)
    compare: (NSString*)aString
    options: (NSStringCompareOptions)mask
    range: (NSRange)range
    locale: (id)locale;
```

这允许你指定一组选项，例如 NSNumericSearch 用于将 10 排在 9 之后，以及 NSCaseInsensitiveSearch 用于忽略大小写。将范围作为第三个参数传递允许你将比较限制在接收者中的子字符串，传递区域设置允许你为非 ASCII 字符指定排序规则。值得注意的是，通常将 nil 作为区域设置传递意味着使用当前区域设置或规范区域设置。在这种情况下，传递 nil 意味着使用规范区域设置并对字符值执行数值比较。

### 逐个字符处理字符串

```
for (NSUInteger i=0; i<[aString length]; i++) {
    unichar c =
    [aString characterAtIndex: i];
    // Process character c
}
```

From: stringIterateSlow.m

NSString 类是一个类簇。它是一个抽象类，当你创建一个时，你会得到某个私有子类的实例。任何 NSString 子类都必须实现两个原始方法：-length 和 -characterAtIndex:。前者返回长度，后者返回字符串中特定索引处的字符。

如果你需要对字符串中的每个字符执行某些操作，可以在一个简单的循环中遍历它，反复调用此方法。这相当低效，因为它需要为每个字符发送一条消息。这比访问 C 字符串中的字符要昂贵得多。这个版本还为每个字符发送一条 -length 消息，只有在迭代期间长度可能发生变化时才需要。

一个替代方案是获取一个 C 字符串并对其进行操作。例如，你可以向字符串发送一条 -UTF8String 消息，然后处理返回的 C 字符串。虽然这听起来合理，但请记住，字符串可能非常大，并且可能不是以 UTF-8 存储的，因此对象可能需要将其内部表示转换为 UTF-8，分配内存来存储它，然后由自动释放池（或垃圾收集器）稍后清理该内存。

访问字符串中字符的最有效方法是 -getCharacters:range:。在 Objective-C 中，以 get 开头的方法通常接受一个指向调用者分配的空间的指针，并将数据返回到该空间中。在此例中，第一个参数是指向 unichar 缓冲区的指针，该缓冲区必须足够大以存储请求的字符数。

下一个示例使用此机制来计算源文件中分号的数量。它首先将源代码加载到字符串中，然后一次获取十个字符。请注意双重循环结构。外部循环获取字符块，然后内部循环遍历该块。当你使用快速枚举遍历集合时，编译器会生成相同的结构。

这需要为每十个字符发送一次消息。你可以通过增大缓冲区的大小，用一点更多的空间换取更多的速度。请注意，此缓冲区是在栈上分配的。这很快，但你应该


int semicolons = 0;

NSUInteger length = [str length];
NSRange range = { 0, 10 };

while (range.location < length)
{
    unichar buffer[10];
    if (range.location + range.length > length)
        range.length = length - range.location;

    [str getCharacters: buffer range: range];
    range.location += range.length;
    for (unsigned i = 0; i < range.length; i++)
    {
        unichar c = buffer[i];
        if (c == ';')
            semicolons++;

    }
}

printf("Source file contained %d semicolons\n",
       semicolons);

来自 StringTokenizer.m

小心确保正确设置范围。否则，您可能会向应用程序中引入一些安全漏洞。

请记住，字符串对象会隐藏其编码。无论字符串在内部如何存储，这段代码都能正常工作。如果是 7 位 ASCII 或 UTF-8，将大多数字符转换为 UTF-16 非常快。如果是类似 Mac Roman 的编码，可能会稍慢一点，但仍然很快。

### 转换字符串编码

```
NSString *str =
[NSString stringWithUTF8String:
"some text in a C string"];
const char *utf8 =
[str cStringUsingEncoding:
NSUTF8StringEncoding];
const char *utf32 =
[str cStringUsingEncoding:
NSUTF32StringEncoding];
const char *macRoman =
[str cStringUsingEncoding:
NSMacOSRomanStringEncoding];
```

来自：encodings.m

在 OpenStep 中，NSString 上最常用的两个方法是 `-string` 和 `+stringWithCString:`。这些方法用于在 C 字符串和 Objective-C 字符串之间进行转换。这些方法的问题在于 C 字符串不具备编码感知能力。

C 字符串是一个字节数组。你可以在其中存储任何喜欢的字符数据。对它们的所有操作都在外部定义，因此字符编码的知识是字符串之外的。这与 Objective-C 字符串的工作方式相反。

当在 C 字符串和 Objective-C 字符串之间转换时，必须知道 C 字符串的编码是什么。C 标准库函数会检查环境变量来确定这一点。不幸的是，这会引发各种问题。如果你从套接字或文件读取一些数据，然后使用这些函数从中构建 Objective-C 字符串，你得到的将是用户选择的文本编码，而不是创建文件的人所选择的编码。

这些方法现已全部弃用，取而代之的是接受显式编码参数的方法。需要记住的一件事是，任何多字节编码的默认值都是大端序，这在 Motorola 68000 系列和 Objective-C 流行的 RISC 工作站上是合理的，但在小端序 x86 处理器上则不太合理。

在使用拉丁字母变体的国家/地区中，最常见的文本编码是 UTF-8。它可以让你用一个字节表示任何 ASCII 字符，并用两个字节表示大多数其他常见字符。¹ NSString 提供了获取和设置 UTF-8 编码数据的便捷方法：`-UTF8String` 和 `+stringWithUTF8String:`。在大多数代码中，在与 C 字符串进行转换时，你都可以使用这些方法。

要从其他编码的 C 字符串创建字符串对象，请使用 `+stringWithCString:encoding:` 方法。

¹ 如果你使用表意字符，UTF-8 相当低效。

该方法的第一个参数是 C 字符串，第二个参数是表示编码的枚举类型成员。如果数据来自较旧的 Mac，你可能需要使用 `NSMacOSRomanStringEncoding`，这是 Mac OS 获得 Unicode 支持之前的默认编码。如果需要与其他 Windows 系统互操作，`NSWindowsCP1252StringEncoding` 是世界大部分地区所需的编码。较新的 Windows 系统将使用 UTF-16，但它们更偏好小端序版本，即 `NSUTF16LittleEndianStringEncoding`。

如果你在特定编码中存储字符串数据，通常会使用 `NSData` 实例，而不是指针。这是一个非常简单的类，它封装了一块内存区域：一个指针和一个大小。由于它是一个对象，你可以对其进行内省，使用引用计数来处理销毁，并将其存储在集合中。在许多情况下，这比直接使用指针更方便。

### 修剪字符串

```
6    NSString *str =
7        @"   a String with leading spaces   ";
8    str = [str stringByTrimmingCharactersInSet:
9        [NSCharacterSet whitespaceCharacterSet]];
10   str = [str substringFromIndex:2];
11   NSLog(@"%@", str);
12   NSLog(@"String with leading spaces");
13   NSLog(@"Trimming failed");
14   }
```

来自：trim.m

通常，当你拥有一个字符串时，你会想要修剪两端，要么删除固定数量的字符，要么删除特定字符集中的字符。第二种情况的常见示例是从字符串中删除前导和尾随空格。

Objective-C 字符串对象支持多种方法来执行此操作。如果你只想从字符串中删除尾部或前导字符，NSString 上的 `-substringWithRange:` 方法是最有用的。这将创建一个新字符串对象，包含另一个字符串中的一系列字符。在不可变字符串上，这是一个非常廉价的操作；它只是返回一个引用原始字符串中数据的字符串对象，而不会复制字符串。但是，在可变字符串上调用它时，必须复制字符。

要从特定字符集中删除字符，你需要了解 NSStringCharacterSet 对象。正如其名称所暗示的那样，这个类封装了一组字符。你可以从字符串创建这些对象，但也有许多预定义的对象，表示一组特定的、定义明确的字符。

这个类的使用方式与 C 中的 ctype.h 函数类似。你可以向它发送 `-characterIsMember:` 消息来测试单个字符是否是集合的成员。例如，调用 ispunct() C 库函数，相当于向 NSCharacterSet 发送 `+punctuationCharacterSet` 消息所得到的对象发送 `-characterIsMember:` 消息。

Objective-C 版本更冗长，但更通用。字符集对象可以在代码中轻松传递。NSString 类在多个地方使用它们。例如，你可以查询字符串中给定字符集的字符范围，或使用字符集定义分隔符来拆分字符串。

### 分割字符串

```
6  NSString *str =
7      @"A String with/words and spaces";
8  NSArray *wordsWithTab = [str
9      componentsSeparatedByString: @" "];
10 NSArray *words = [str
11     componentsSeparatedByCharactersInSet:
12     [NSCharacterSet whitespaceCharacterSet]];
```

来自：split.m

在 Objective-C 中，有三种拆分字符串的方法。第一种显而易见：只需遍历字符，直到找到一个方便的拆分位置，然后使用 `-substringWithRange:` 来创建新标记。这在一般情况下可行，但对于本应是简单的事情来说，需要付出相当大的努力。

在 C 中，你可以使用 strsep() 函数，或已弃用的 strtok() 函数，在找到特定字符集中的字符的任何位置拆分字符串。NSString 上的 `-componentsSeparatedByCharactersInSet:` 方法的工作方式几乎完全相同，尽管它接受 NSString 作为参数，而不是字符串。

你可以通过使用 `+characterSetWithCharactersInString:` 构建字符集，使此方法的行为类似于 strtok_r()。NSString 方法返回一个包含子字符串的 NSArray。这与 C 函数的工作方式完全相同；每当有两个相邻的分隔符字符时，你就会得到空字符串。

或者，你可以根据特定子字符串的出现来拆分字符串。当分隔符由多个字符组成时，这非常有用。

### 复制字符串

```
5   NSString *staticString = @"a string";
6   NSString *constString =
7       [staticString copy];
8
9   NSString *stringAlias =
10      [constantString retain];
11
12  NSMutableString *mutableString =
13      [NSMutableString stringWithString:
14      [mutableString retain]];
15  [mutableString release];
```

来自：stringcopy.m

C++ 倾向于比应有速度慢得多的地方之一是字符串处理。在任何采用纯手动内存管理的环境中，都有防御性地复制对象以维护清晰所有权规则的倾向。

在 Objective-C 中，这种情况较少见，更多代码遭受的则是相反的问题：在应该创建副本时，却保留了对可变对象的引用。当你向 NSString 发送 `-copy` 消息时，其效果与发送 `-retain` 消息相同。

你可能会问，为什么会有两个功能相同的方法？答案很简单：NSMutableString 是 NSString 的子类。如果你向 NSMutableString 发送 `-retain` 消息，则会增加引用计数。如果你发送 `-copy` 消息，则会得到一个新对象。情况可能比这更复杂，因为某些 NSMutableString 具体

子类支持写时复制行为，因此你会得到两个引用相同数据的对象，并且只有在修改其中一个时才会真正创建副本。

因为 NSMutableString 是 NSString 的子类，所以你可以在任何期望 NSString 指针的地方传递 NSMutableString 指针。如果你期望一个不可变字符串并且得到了一个，那么无论是复制该对象还是只是创建另一个引用都无关紧要。另一方面，如果你得到的是一个可变字符串，你不想只是保留对它的引用，否则它以后可能会被修改。

重要的是要记住，向任何 NSString 子类发送 -copy 消息将始终返回一个不可变字符串。如果你想要一个可变字符串，则必须改用 -mutableCopy。

注意：如果你来自 Java，请记住 NSString 大致相当于 Java String 类，而 NSMutableString 大致相当于 Java StringBuffer 类。Objective-C 没有 final 关键字的等价物，因此 NSString 可能——并且确实——有子类，你可以在任何本应使用不可变字符串的地方使用可变字符串。

这种模式在 Foundation 框架的多个地方都能找到。大多数具有不可变超类和可变子类的类都会实现 NSMutableCopying 协议。向它们的可变或不可变实例发送 -mutableCopy 消息将给你一个可变子类的实例。

### 从模板创建字符串

```
int a = 12;
float b = 42.0;
const char *cString = "words";
id object = [NSObject new];
NSString *string =
[NSString stringWithFormat:
"%d, %f, %s, %@",
a, b, cString, object];
```

来源：formatstring1.m

如果你有 C 语言背景，你学到的第一个函数很可能就是 printf()。这是一个可变参数函数，其第一个参数是格式字符串。格式字符串的内容随后定义了其他参数的类型。

Objective-C 作为 C 的后代，继承了格式字符串的概念。Objective-C 格式字符串与 C 格式字符串几乎完全相同，但有一个补充。%@ 格式说明符表示匹配的参数是一个对象。

对象被期望知道如何描述自身。每个对象都应该响应 -description 消息，该消息返回描述该对象的 NSString。许多类从 NSObject 继承了此方法，NSObject 仅返回类名和对象在内存中的地址。其他类则提供更方便的描述。例如，集合类会将其内容作为 NeXT 风格的属性列表转储。

注意：GNU 调试器（gdb）对 -description 方法有一些内置支持。当你在对象上使用 print-object 命令（可缩写为 po）时，它会调用该对象的 -description 方法。这样做时要小心，因为它会在被调试的进程中运行一些代码，这些代码也可能包含错误。但是，当它有效时，非常有用。我们将在第 18 章中更深入地探讨调试。

你可以使用表现得像 printf() 那样的可变参数方法，从格式字符串创建 Objective-C 字符串对象。第一个参数是包含一些格式说明符的 Objective-C 字符串，其余参数是将用于替换格式说明符的变量。formatString:m 示例展示了如何将格式字符串与 NSString 一起使用。该示例从传递给可执行文件的参数构建一个字符串，然后将其写入标准错误。请注意，我们需要在此程序开头创建一个 NSAutoreleasePool

```
int main(int argc, char **argv)
{
    [NSAutoreleasePool new];
    NSMutableString *str =
    NSMutableString stringWithFormat:
    @"%d arguments: ", argc];
    for (int i = 0; i < argc ; i++)
    {
        [str appendFormat: @"%s ", argv[i]];
    }
    NSLog(@"%@", str);
    return 0;
}
```

来源：formatstring.m

此程序的开头。使用格式字符串会创建一些临时对象，这些对象会被自动释放。如果没有自动释放池，你会收到这些对象泄漏的警告。在这个简单的程序中，它们无论如何都会泄漏；告诉自动释放池收集它们没有意义，因为操作系统在进程退出时无论如何都会回收内存。

该示例首先创建一个包含传递给程序的参数数量的可变字符串。然后它遍历其余参数，将每个参数（作为 C 字符串）追加到可变字符串中。最后，它将结果传递给 NSLog()。

NSLog() 函数也使用格式字符串。直接将 str 作为第一个参数传递很诱人。这在大多数情况下都能正常工作，直到有人将包含百分号的字符串作为参数传递给此程序。此时，函数会查看第二个参数并尝试解释它。不幸的是，没有第二个参数，因此它会从寄存器中读取一个随机值。如果它将其解释为某种数字，那不是什么大问题。如果它将其解释为指针（指向 C 字符串或 Objective-C 对象），它几乎肯定会崩溃。通过传递 @"%@"，我们告诉 NSLog() 只有一个真实参数，并且它是一个对象。

### 存储富文本

```
NSDictionary *keyword = [[NSDictionary
dictionaryWithObject: @"keyword"
forKey: @"type"] retain];
NSMutableAttributedString *program =
[NSMutableAttributedString new];

NSAttributedString *fragment =
[[NSAttributedString alloc]
initWithString: @"int"
attributes: keyword];
[program appendAttributedString: fragment];
```

来源：richText.m

字符串只是一系列字符。在显示字符串之前，你通常需要一些其他属性。这些属性描述字体、大小、对齐方式和下划线样式等等。

如果你正在编写处理结构化文本的内容——例如 HTML 或另一种语义标记形式，如 DocBook——那么这些属性可能是一级标题或有序列表。

Foundation 提供了一个用于向字符串分配任意属性的类。NSAttributedString 类允许你将字典附加到归因字符串中的范围。这些字典可以包含你想要的任何任意信息，包括语义标记。

AppKit 使用此类，并为字典定义了一些键以提供表示标记。你可以使用它将 NSFont 实例附加到文本范围，并让 AppKit 中的文本系统以指定字体显示该文本范围。

该示例将程序片段构建为归因字符串，定义用于定义关键字的属性。随后你可能会有一个转换，它接受此归因字符串并生成一个使用表示属性以便在文本视图中显示的字符串，或者生成另一个用于从此标记生成 HTML 的字符串。

重要的是要记住，NSAttributedString 是通用的。你可以使用它将任何想要定义的属性附加到字符串中的范围。

## 使用集合

与我们之前研究的其他事物一样，Objective-C 中有两种集合：面向对象的版本和原始 C 类型。如前所述，前者构建在后者之上。

在 C 中，有两种复合数据类型：数组和结构体。数组只是包含相同类型数据的内存块。结构体具有固定布局，其元素可以是不同类型。

C 复合类型是指针运算之上非常薄的一层语法糖。当你访问数组中的元素时，编译器将数组索引乘以一个元素的大小，并将其加到数组起始指针上。当你访问结构体中的元素时，编译器将固定偏移量加到结构体起始指针上。

Objective-C 集合是更高级别的构造。每个 Objective-C 集合（与 Objective-C 添加的大多数其他内容一样）都是一个对象。你通过向它们发送消息来与它们通信。

Foundation 框架包含多个集合类，用于存储有序和无序数据，以及索引的映射或集合。Objective-C 中的大多数集合类存储对象。与 C++ 中 STL 集合（需要为可能包含的类型进行细化）不同，Objective-C 集合是异构的。它们可以存储任何类型的 Objective-C 对象。

大多数 Objective-C 集合（如字符串一样）使用可变子类模式，其中超类实现不可变集合的行为，而子类提供可变版本。

所有遵循此模式的类都实现了 NSMutableCopying 协议，这意味着你可以向集合发送 -mutableCopy 消息并获得一个可变副本，即使原始集合不可变。

大多数集合也是类簇。当你创建一个集合时，你会得到某个私有子类。公共类通常是抽象的。用户友好的方法都是基于少量原始方法实现的。如果你创建自己的子类，则需要自己实现这些方法。




### 使用数组

```
NSArray *array = [NSArray arrayWithObjects:
                     @"array", @"containing", @"string", @"objects",
                     nil];
NSMutableArray *mutable = [array mutableCopy];
[mutable sortUsingSelector: @selector(
                             localizedCaseInsensitiveCompare:)];
[mutable addObject: [NSNumber numberWithInteger:
                     122]];
[mutable removeAllObjects];
```

From: nsarray.m

除了 C 数组，Foundation 还提供了 NSArray 类及其可变子类 NSMutableArray。它们实现了一种抽象数据类型，将从零开始的连续整数范围映射到对象。在内部，它可能由 C 数组、跳表或其他一些数据结构实现，具体取决于其创建方式。

例如，如果你通过追加两个不可变数组来创建数组，可能会得到一个复合数组，它在内部不存储任何内容，只是访问另外两个数组。或者，你可能会得到一个完全新的数组，这取决于实现相关 NSArray 子类的人员认为对于该特定情况哪种更高效。

创建 Objective-C 数组最简单的方法是使用 +arrayWithObjects: 方法，该方法由 NSArray 和 NSMutableArray 都实现。这是另一个可变参数方法的示例，它接受一组对象作为参数，并使用 nil 表示列表的结束。使用变量作为该方法的参数时必须小心，确保没有任何变量为 nil，否则数组会将其视为参数列表的结束并忽略后面的值。

> 注意：大多数 Objective-C 集合不允许将 nil 作为值存储。如果你需要表示一个空值，而不是值的缺失，可以使用 NSNull 类。它提供一个单例对象，可以通过 [NSNull null] 访问。

数组是类簇。NSArray 中的两个原始方法是 -objectAtIndex 和 -count。所有其他方法都是基于这两个方法实现的。当然，一些具体子类会实现更高效的版本，但如果你想创建一个新的 NSArray 子类，并且希望超类中的其他方法正常工作，则必须实现这两个方法。

子类化 NSMutableArray 稍微困难一些；它又增加了六个原始方法。不过，大多数时候，你会使用数组而不是对其进行子类化。你可以使用 -addObject: 将对象插入可变数组（添加到末尾），或使用 -insertObject:atIndex:（在指定索引处插入）。后者方法会将数组中随后的所有对象向后移动一位以腾出空间。要替换对象，请使用 -replaceObjectAtIndex:withObject:。

### 操作索引

```
NSMutableIndexSet *indexSet =
[NSMutableIndexSet indexSetWithIndex: 1];
[indexSet addIndexesInRange:
NSMakeRange(5, 20)];
[array removeObjectsAtIndexes:
indexSet];
```

From: indexset.m

数组由整数索引。通常，你想对数组中的一组值执行某些操作。一种名为 NSIndexSet 的特殊类用于存储一组索引。在内部，它存储一组范围，因此可以相当紧凑。

索引集的一个非常常见用途是在枚举数组时收集一组索引，然后在最后一次性删除它们。在枚举集合时删除对象是个坏主意，在大多数情况下会抛出异常。如果你将要删除的每个索引添加到索引集中，则可以在完成枚举后一次性删除它们。

涉及索引集的操作通常比涉及单个索引的相应操作更高效。即使在相对天真的实现中也是如此，因为你需要更少的消息发送。你还可以避免一些范围检查。对 Objective-C 数组的每个操作都会进行边界检查，以确保它不引用数组末尾之外的索引。使用索引集时，接收者只需将 -lastIndex 的结果与数组中的最后一个索引进行比较，然后就可以对索引集中的每个元素进行操作而无需范围检查。

与其他集合一样，索引集有可变和不可变两种版本。大多数时候你会使用可变版本。你通过添加和删除单个索引（NSUInteger）或范围来操作它。你可以使用索引集来存储任何内容的索引，但它们与 NSArray 配合使用时最有用，NSArray 有几个方法设计为接受索引集作为参数。如果你只想处理数组中任意子集的元素，通常可以使用索引集作为创建子数组的替代方案。

### 存储无序对象组

```
NSArray *array = [NSArray arrayWithObjects:
    @"set", @"objects", @"containing",
    @"seven", @"objects", @"not",
    @"even", @"objects", nil];

NSSet *set = [NSSet setWithArray: array];
NSMutableSet *set = [set mutableCopy];
NSCountedSet *cSet = [NSCountedSet setWithArray: array];
```

From: nsset.m

如果你想存储一组没有定义顺序的对象，可以使用 NSSet 及其可变子类。它模拟数学集合，因此插入同一个对象两次只会存储一份副本。

NSSet 如何确定对象之间的相等性相当复杂。相等性不等同于同一性；它不会存储同一对象的两个副本，但也不会存储两个值相同的对象。它通过向其中一个对象发送 -isEqual: 消息（将另一个对象作为参数）来确定两个对象是否相等。

实现 NSSet 最简单的方法是将每个新对象与每个现有对象进行比较。然而，这会非常缓慢，因此幸运的是 NSSet 不是这样工作的。相反，它使用 -hash 方法。每个对象都应该实现此方法并返回一个整数哈希值。

如果两个对象相等，它们必须具有相同的哈希值。像 NSSet 这样的集合根据哈希值将对象放入桶中。在测试对象是否已经在集合中时，只需测试具有相同哈希值的对象。

因此，良好的哈希对于这些集合类的良好性能很重要。幸运的是，NSString（这种集合中最常用的对象）已经有良好的哈希实现。

这种方法的一个小问题是，对象在集合中时不得更改其哈希值。对于可变对象，在不破坏其他一些规则的情况下，这无法强制执行。因此，在对象存储在集合中时，请勿修改对象。

另一种集合是 NSCountedSet，它是 NSMutableSet 的子类，支持多次添加同一个对象。它为 NSMutableSet 添加了一个方法 countForObject:，返回特定对象被添加到集合中的次数。

注意：在 Java 和一些其他语言中，计数集被称为 bag。

值得注意的是，由于 NSCountedSet 是 NSSet 的子类，其中一些方法设计为允许 NSCountedSet 实例替代 NSSet 实例。如果你向本节开头示例中创建的任何集合发送 -count 消息，将得到相同的值。如果你遍历任何集合，将得到七个对象。只有通过向集合发送 -countForObject: 消息，才能判断对象在计数集中出现超过一次。

### 创建字典

```
NSMutableDictionary *dict = [[NSMutableDictionary alloc]
dictionaryWithObjectsAndKeys: @"one", @"1",
@"two", @"2", nil];
[dict setObject: @"three" forKey: @"3"];
```

> From: dictionary.m

字典，通常称为映射或关联数组，提供一组由其他对象索引的对象。最常见的是，字典由字符串索引。这不是唯一的选择，但可用作字典键的类存在一些限制。

字典与集合类似，相同的约束适用。用作键的对象必须实现 -hash 和 -isEqual: 方法，在比较时返回 YES，如果相等则返回相同的哈希值。只要它们在集合中，哈希值就不得更改。

此外，键必须实现 NSCopying 协议。当你添加键-值



将键值对添加到字典时，值会被保留，但键会被复制。这样做是为了防止其被意外修改。如果你传入一个不可变对象，例如 `NSString`，这与保留它效果相同。如果你传入一个 `NSMutableString`，则字典将使用不可变副本。

最后，值得记住的是，只有使用字符串作为键的字典才能与键值编码配合使用（参见第 11 章）。在同一个字典中使用不同类作为键时，也要非常小心，确保它们的比较方法在传入其他类的实例时返回正确的值。

你在字典上最常用的方法是 `-objectForKey:`，它返回与给定键关联的对象，如果该键没有设置对象，则返回 `nil`。对于可变字典，你通常会使用 `-setObject:forKey:` 方法来设置字典中的键值对。

### 遍历集合

```
NSLog(@"The Objective-C 1 way:");
NSEnumerator *e = [a objectEnumerator];
for (id obj = [e nextObject] ;
    nil != obj;
    obj = [e nextObject])
{
    [obj print];
}
NSLog(@"Fast enumeration:");
for (id obj in a)
{
    [obj print];
}
NSLog(@"Using blocks:");
[a enumerateObjectsUsingBlock:
    ^(id obj, NSUInteger idx, BOOL *stop)
{
    [obj print];
}];
NSLog(@"Avoiding enumeration:");
[a makeObjectsPerformSelector:@selector(print)];
```

来源：enum.m

使用集合时最常见的任务之一是遍历集合中的每个元素并进行一些处理。在 Objective-C 中有很多种方法可以做到这一点。由于这是一项非常常见的任务，新的方法不断被添加。

对于数组，你可以遍历从 0 到 [array count] 的每个索引并发送 -objectAtIndex: 消息。这非常低效。遍历集合的传统方法是使用枚举器，即 NSEnumerator 子类的实例。

注意：如果你来自 Java，在脑海中将 enumerator 替换为 iterator，你会发现大多数熟悉的模式仍然适用。

你可以通过向集合发送 -objectEnumerator 消息来获取其枚举器。这个对象非常简单。它只响应两条消息，而你几乎只会使用其中一条：-nextObject。这会返回集合中的下一个对象，如果已经枚举了集合包含的所有对象，则返回 nil。

在 Objective-C 2 中，Apple 引入了快速枚举。你可以将其用于任何实现 NSFastEnumeration 协议的集合。该协议定义了一种方法，通过单次消息发送获取多个对象。确切数量由调用方和接收方定义。编译器分配一个缓冲区并将其指针传递给接收方。接收方随后可以将一些对象复制到此缓冲区中，或者，如果它在内部将数据存储为 C 数组（或一组数组），则返回其内部存储的指针。

该协议中的方法被一种新的流程控制结构（即 for-in 循环）使用。当你使用它时，编译器会生成两个嵌套循环。在外层循环中，它会调用快速枚举方法，从集合中获取接下来的几个对象。在内层循环中，它会遍历这个 C 数组。

你可以在没有编译器支持的情况下使用快速枚举。GNUstep 中的 GSFastEnumeration.h 头文件提供了 FOR_IN 和 END_FOR_IN 宏，它们会展开为编译器用于 for-in 循环的相同代码。这些宏相当复杂，因此最好不要尝试自己调用快速枚举方法。

在 OS X 10.6 中，Apple 引入了另一种遍历集合的新方式：使用块。块是 C 语言的新扩展，但设计用于与 Objective-C 紧密互操作。与 Objective-C 对象一样，块也有 isa 指针。它指向一个实现 NSObject 协议的私有类，因此你可以将块存储在集合中。它们还支持使用 Objective-C 类型编码进行内省，尽管此支持尚未成为 OS X 上它们公共接口的一部分。

大多数集合类现在都实现了使用块进行枚举的方法。使用这些方法可能很方便，尽管这会限制代码的可移植性。你可以通过将 NSEnumerationConcurrent 作为第一个参数传递给诸如 -enumerateObjectsWithOptions:usingBlock: 之类的方法，使用块执行并发枚举。这通常只有在块对每个元素执行需要较长时间时才可能带来性能提升。

每个集合都有不同的基于块的枚举方法。数组版本将对象的索引作为参数，字典版本同时获取键和值，以此类推。这些方法比其他替代方案慢，因为它们需要为每个对象调用块（这与调用函数具有相同的开销），但它们可能更方便。

在某些情况下，你可以完全避免枚举。例如，NSArray 实现了 -makeObjectsPerformSelector 方法，以及另一个将对象作为第二个参数的方法。如果在枚举时你所做的只是向每个对象发送消息，你可以使用这些方法而不是创建循环。

### 在集合中查找对象

```
NSArray *array = [NSArray arrayWithObjects:
    @"^", @"group", @"of",
    @"string", @"objects", nil];
NSSet *set = [NSSet setWithArray: array];
NSUInteger i =
    [array indexOfObjectIdenticalTo: @"group"];
if (NSNotFound == i)
    i = [array indexOfObject: @"group"];
NSString *original = [set member: @"string"];
```

来源：getObject.m

NSArray 和 NSSet 都实现了 -containsObject: 方法，如果集合包含与参数相等的对象，则返回 YES。这使用了我们在集合类相关内容中已经介绍过的相同相等性概念：如果向一个对象发送带有另一个对象作为参数的 -isEqual: 消息返回 YES，则这两个对象相等。

在数组中，你可能想知道对象的确切位置，而不仅仅是它是否存在。有两个方法可以告诉你这一点：-indexOfObject: 和 -indexOfObjectIdenticalTo:。第二个方法使用指针比较来确定相等性。

这些方法在数组中都很慢。它们都需要线性搜索，并且大多数都需要向每个对象发送消息。通常，你应该只在小型数组或不常调用的代码路径中使用它们。如果你需要频繁执行这种反向映射，最好使用字典或类似的东西来存储反向关系。

对于集合，性能略有不同。因为集合根据哈希值将对象存储在桶中，所以集合可以快速排除大量不同的对象。显然，因为集合是无序的，没有用于查找对象索引的集合方法。但是，有一种方法可以查找与对象相等的存储对象。

NSSet 上的 -member: 方法返回与参数相等的存储对象。这对于确保对象的唯一性非常有用。unique.m 示例展示了一种从 C 字符串构建唯一常量字符串对象的方法。如果你向此方法传递相同的 C 字符串两次，两次都会返回相同的 NSString 实例。

请注意，此函数不是线程安全的。在测试字符串是否在集合中以及如果不存在则添加新字符串之间存在潜在的竞争条件。此函数的线程安全版本要求你在 -member: 调用后获取锁，再次发送此消息，然后在添加新对象后最终释放锁。

如果你正在创建一个新的不可变类，你可能希望在构造函数中实现类似的东西。这会在构建时用一些速度换取内存使用，但将意味着

```
static NSMutableSet *unique_strings;

NSString *uniqueString(const char *str)
{
    NSString *new = [[NSString alloc]
        initWithUTF8String:str];

    NSString *old =
        [unique_strings member:new];

    if (nil != old)
    {
        [new release];
        return old;
    }

    [unique_strings addObject:new];
    return new;
}
```

来源：unique.m

这意味着你始终可以使用指针比较来确定相等性，在某些情况下这可以带来整体性能的大幅提升。





### 子类化集合

```
- (NSUInteger)count
{
    return [realArray count];
}

- (id)objectAtIndex: (NSUInteger)anIndex
{
    return [realArray objectAtIndex: anIndex];
}
```

From: checkedArray.m

所有标准集合都是类簇。这意味着为它们创建新子类并非易事。超类是抽象的，具体子类是私有的（因此你无法对其进行子类化）。

每个集合都记录了在子类中必须实现的方法。做到这一点的最简单方式是通过委托：只需将一个与你正在子类化的集合类型相同的对象作为实例变量。typedArray.m 示例采用了这种方法。

TypedArray 类是 NSMutableArray 的子类。该类中的 realArray 实例变量是一个 NSMutableArray。它在类的指定初始化器中创建，并且，就像任何其他创建 NSMutableArray 的代码一样，实际上会获取该类的一个具体子类的实例。另一个实例变量是一个 Class，用于对插入到数组中的对象进行类型检查。

```
- (id)initWithType: (Class)aClass
{
    if (nil == (self = [super init]))
    {
        return nil;
    }
    type = aClass;
    realArray = [NSMutableArray array];
    return self;
}
- (void)dealloc
{
    [realArray release];
    [super dealloc];
}
```

From: checkedArray.m

与标准数组类不同（标准数组类是异构的），此版本要求你插入的每个对象都必须是传递给初始化器的类的实例（或子类）。如果你尝试插入其他对象，此版本会静默失败，但你可以轻松修改它以抛出异常。

该类中的许多方法都很简单。例如，-removeObjectAtIndex: 方法只是将相同的消息传递给包装数组。其他方法，例如 -insertObject:atIndex:，执行类型检查，然后调用实际数组。

此示例实现了 NSMutableArray 中的全部七个原始方法。这意味着在

```
- (void)insertObject: (id)anObject
atIndex: (NSUInteger)anIndex
{
    if (![anObject isKindOfClass: type])
    {
        return;
    }
    [realArray insertObject: anObject
    atIndex: anIndex];
}
- (void)removeObjectAtIndex: (NSUInteger)idx
{
    [realArray removeObjectAtIndex: idx];
}
```

From: checkedArray.m

NSArray 或 NSMutableArray 上声明的所有其他方法都将正确工作。

> 注意：在 C++ 中，原始方法将是超类中的纯虚方法，编译器将阻止你直接实例化超类，或任何未实现这些方法的子类。Objective-C 中没有相应的设施。

子类化的更常见原因是你想为底层表示实现不同的数据结构。例如，如果你打算在数组的一端插入对象，然后从另一端移除它们，你可能希望使用可调整大小的环形缓冲区作为数组实现。

如果是这种情况，你仍然应该重写相同的方法，但这次用基于你自己的存储机制的实现来替换它们。然后，你仍然可以在任何可以使用超类的地方使用你的子类——包括将其传递给其他库——但将使用你自己的存储。

本页故意留空

## 日期和时间

在 Objective-C 中，两个概念属于时间的一般范畴。一个是绝对时间，另一个是时间间隔。时间间隔很容易处理。它们是简单的标量量，通常以秒为单位。NSTimeInterval 类型用于存储时间间隔。这通常定义为双精度浮点值，为大多数用途提供了足够的精度。

你会在各种框架中发现一些其他表示时间间隔的方法。一个例子是 OS X 上的 QTKit，它将时间间隔存储为有理数。这允许你反复添加它们而不会因浮点舍入错误而出现漂移，在处理媒体时这一点非常重要。在一部电影的长度上，累积的浮点错误会导致视频和音频轨道明显不同步。

时间间隔给出两个绝对时间之间的差值。绝对时间的定义相当困难。时区甚至不同的日历等事物使得定义绝对时间变得相对困难。Foundation 框架中与时间和日期相关的大部分代码旨在解决这个问题。

### 查找当前日期

```
NSDate *now = [NSDate date];
now = [[NSDate dateWithTimeIntervalSince1970: time(NULL)];
```

From: date.m

NSDate 类封装了一个绝对时间值。它存储为两个组件。一个是定义明确的固定点：纪元日期。另一个是自该纪元以来的时间间隔。

NSDate 支持两个标准纪元日期，两者都以公历为定义基准。一个是 UNIX 纪元，即 1970 年 1 月 1 日。这个纪元日期是与第一批 UNIX 系统一起定义的，后来被纳入 ISO C 标准。C time() 函数将返回自该日期以来的秒数。

另一个纪元时间是作为 OpenStep 规范的一部分定义的，被称为参考日期。这个稍微不那么任意；它是当前千年的开始：2001 年的第一天。

NSDate 的部分目的是让你无需知道自己正在使用哪个参考日期。你可以使用 -compare: 或任何相关方法比较两个日期，而不论它们内部使用什么纪元。

如果你使用 +alloc/-init 或 +date 创建一个新日期，它将被设置为当前时间。日期是可变对象，但通常最好将它们视为不可变。修改日期只有一个方法：-addTimeInterval:。这在 OS X 10.6 中已弃用，并在旧代码中可能引起问题，因为很多人往往忘记可以修改日期，只是保留它们，而不是复制它们。

### 将日期转换为显示

```
NSDate *now = [NSDate date];
NSCalendar *cal = [NSCalendar currentCalendar];
unsigned int components = NSYearCalendarUnit;
NSInteger year = [
    [cal components: components
     fromDate: now] year];
NSString *dateString = [NSDateFormatter
    localizedStringFromDate: now
    dateStyle:
    NSDateFormatterLongStyle
    timeStyle:
    NSDateFormatterNoStyle];
```

From: calendar.m

NSDate 存储一个绝对时间，但如果你向用户展示自 1970-01-01 或 2001-01-01 以来的秒数，他们可能会反对。当然，除非你的目标市场是机器人。

在过去几百年中，西方世界的大部分地区在某个时间点标准化了公历。最早的采用者，大概经历了所有 bug，包括 1582 年的西班牙、葡萄牙和意大利。最晚的是中国，在 1929 年。

这给本地化带来了一些重大问题。如果你有一个表示 UNIX 纪元之前 120 年的日期，你该如何显示它？在公历中，这将是 1850 年 1 月 1 日，但如果你的用户区域是一个在该日期之后才采用公历的国家，会发生什么呢？

一个具体的例子是俄罗斯的十月革命，它发生在 1917 年 11 月 7 日。如果你向俄罗斯用户展示这个日期，将是不正确的，因为俄罗斯当时仍在使用儒略历，这就是为什么他们称发生在十一月的事情为十月革命。

其他区域设置可能根本不使用公历。大多数拥有电脑的人可能对公历有一些了解，但强迫用户自己进行转换不是个好主意。

注意：NSCalendarDate 是用于表示显示日期的较旧 OpenStep 方式。此类现已弃用。与存储抽象时间的 NSDate 不同，NSCalendarDate 存储公历中的日期。

在转换日期以供显示时，你可能需要使用两个类中的一个。如果你需要在特定日历中获取日期的各个组件，你需要使用 NSCalendar 类。如果你想生成字符串值，你应该使用 NSDateFormatter


取而代之。

NSCalendar 类封装了一个日历，即将绝对时间与包含编号年份、月份等的分段时间段映射的一种方式。你使用此类从 NSDate 创建 NSDateComponents 对象。NSDateComponents 对象封装了相对于特定日历的日期组件。

日期组件对象不存储其相对的日历，因此没有定义的方法来比较两个日期组件对象。这是故意为之。如果你要比较日期，应该使用 NSDate 对象比较绝对时间，并仅在显示时本地化它们。这与 NSCalendarDate 有显著不同，NSCalendarDate 是 NSDate 的子类，因此定义了比较。

如果你有一个日期组件对象，可以使用 NSString 的 stringWithFormat: 构造用于显示的日期。这是个坏主意。如果你生成类似 1/2/2012 的日期，使用中间序日期格式的美国人会将其解释为 1 月 2 日，而使用小端序日期格式的世界其他地区则会将其读作 2 月 1 日。

NSDateFormatter 类为你解决了这个问题。它有一个方便的类方法 +localizedStringFromDate:dateStyle:timeStyle:，返回包含本地化日期和时间的字符串。第二个和第三个参数分别描述日期和时间组件所需的详细程度。这可以从不显示任何内容，到非常简洁的数字描述，再到完整写出月份和日期名称的长描述。

### 计算经过时间

```
NSDate *start = [NSDate date];
sleep(1);
NSTimeInterval elapsed =
0 - [start timeIntervalSinceNow];
```

From: elapsed.m

你可以通过向其中一个发送 -timeIntervalSinceDate: 消息并将另一个作为参数，来找到两个日期对象之间的差异。或者，要查找一个日期是多久以前的，可以向它发送 -timeIntervalSinceNow 消息。如果日期在过去，这将给出一个负数，因此要找出自使用 +date 或 +now 创建日期以来经过了多少时间，应该从零中减去这个值。

这不是计算经过时间的最快方法。gettimeofday() 系统调用将在一个结构中返回系统时间。这避免了创建对象和发送消息的开销，但工作量稍大，因为你需要自己处理结构。该结构在单独的字段中存储秒数和微秒数，因此减法比仅比较两个标量值要费力一些。

### 从字符串解析日期

```
NSDate *isoDate =
[NSDate dateWithString:
@"1982-06-25 16:10:00 +0000"];

NSLocale *gb = [[NSLocale alloc]
initWithLocaleIdentifier:@"en_GB"];
NSDateFormatter *formatter =
[[NSDateFormatter alloc] init];
[formatter setLocale: gb];
[formatter setDateStyle:
NSDateFormatterShortStyle];
[formatter setTimeStyle:
NSDateFormatterNoStyle];

NSDate *britishDate =
[formatter dateFromString:
@"15/06/1982"];
```

From: stringdate.m

NSDate 类有一个构造函数，允许你从 ISO 8601 格式的字符串构造日期。在解析用于交换的文件中的日期时这很有用，但在处理用户提供的数据时则不那么有用。

如果你想从本地化字符串创建日期，需要返回到 NSDateFormatter 类。该类封装了一些日期格式描述，并可以在日期和字符串对象之间执行双向转换。

创建日期格式化器时，可以将区域设置设置为显式区域，或保持为用户当前区域。然后，可以使用该区域的标准时间和日期格式之一，或使用 –setDateFormat: 方法显式指定一个。这接受一个模板字符串作为参数，但在大多数代码中不鼓励使用，因为它不考虑区域。

读取日期的最后一个选项。如果你想从某些自定义格式读取日期，可以使用 NSScanner 从字符串中读取组件，然后构造一个 NSDateComponents 对象并将其传递给 NSCalendar 来创建日期。NSScanner 在第 5 章中介绍。

### 接收定时器事件

```
- (void)periodic: (NSTimer*)theTimer
{
    NSLog(@"Timer fired");
}

- (void)start
{
    SEL sel = @selector(periodic:);
    [NSTimer scheduledTimerWithTimeInterval: 1
                                     target: sel
                                   selector: sel
                                   userInfo: nil
                                    repeats: YES];
    [[NSRunLoop currentRunLoop] run];
}
```

From: timer.m

NSTimer 类封装了一个在特定时间生成事件的事件源。这在原理上类似于 alarm() 系统调用，尽管你可以一次安排多个定时器。

你几乎总是使用本节开头示例中的方法来构造定时器。该方法会在同一操作中创建并安排一个新定时器。

当时间间隔过去时，定时器将触发。然后它会向一个对象发送消息。定义此消息的最简单方法是在创建定时器时传递一个选择器、一个目标和一个字典。选择器必须是针对接受一个参数（NSTimer 实例）的方法。你可以通过向定时器发送 –userInfo 消息来检索字典。

还有另一个构造函数，接受 NSInvocation 作为参数。这更难使用，但更强大，因为它允许使用任何带有任何参数的消息。

以这种方式创建定时器对象时，它将被自动释放，但会被运行循环对象保留。只有在使用 NSRunLoop 时才能使用定时器。运行循环对象等待来自内核的事件——例如，定时器或文件描述符上数据可用——然后响应这些事件发送消息。

如果你使用 AppKit 或 UIKit，将自动使用运行循环。NSApplication 和 UIApplication 类都在内部创建一个运行循环实例。这些类向运行循环注册以接收来自显示服务器的用户界面事件通知，然后将其传递给窗口等等。

如果你编写命令行应用程序或服务器，仍然可以使用 NSRunLoop。它是 Foundation 框架的一部分，但你必须手动创建它并告诉它运行。这非常简单，并在前面示例的 -start 方法的最后一行中完成。

## 使用属性列表

属性列表是一种存储结构化数据的方式。你可以在属性列表中存储两个标准 Foundation 集合类（数组和字典），以及大多数数据类型，如字符串、数字、日期等。

属性列表旨在抽象。它们不绑定到特定语言或特定表示。目前有三种定义的属性列表序列化。最古老的是 OpenStep 属性列表格式。这是一种非常紧凑、人类可读的格式。

不幸的是，OS X 无法写入旧式属性列表。它可以读取它们，但规范没有定义存储日期或其他一些东西的方法，因此写入它们不起作用。GNUstep 扩展了 OpenStep 属性列表格式，以允许存储较新格式支持的所有内容。
随着 OS X，Apple 引入了 XML 和二进制属性列表格式。XML 格式非常冗长，但优势在于可以被其他 XML 兼容工具解析，并可以嵌入到其他 XML 文档中。

二进制表示解析非常快且非常紧凑，但由于它是二进制的，因此不可读。

其他语言的一些库可以处理属性列表。WindowMaker 中的 WINGS 库可以读写它们，NetBSD 包含的库也可以。Apple 的 Core Foundation 框架及其开源 CFLite 库也可以从 C 代码中使用它们。

### 在属性列表中存储集合

```
6 NSArray *array = [NSArray arrayWithObjects:
7 @"array", @"containing", @"string",
8 @"objects", nil];
9 [array writeToFile: @"example.plist" atomically:
10 NO];
11 NSMutableArray *cycle = [array mutableCopy];
12 [cycle addObject: cycle];
13 [cycle writeToFile: @"failure.plist" atomically:
14 NO];
```

From: writelist.m

数组和字典类实现了 -writeToFile:atomically: 方法。这些让


你可以使用默认的属性列表格式，轻松地将集合的内容转储到文件中。

这些方法并非魔法。只有当集合中不包含任何无法存储在属性列表中的类型时，它们才会起作用。

如果将第二个参数传递为 **YES**，该方法将确保磁盘上的表示始终保持一致。它会将属性列表写入临时文件，并在写入完成后重命名该文件。

运行本节开头的代码将生成一个 **example.plist** 文件，该文件包含一个作为根元素的数组和其中的四个字符串。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<array>
    <string>containing</string>
    <string>string</string>
    <string>objects</string>
</array>
</plist>
```

来源：example.plist

在当前版本的 OS X 中，此方法将使用 XML 属性列表格式。如你所见，这相当冗长。较旧的 OpenStep 属性列表格式对数组使用括号，对字符串使用双引号，因此其大小会小一半多一点。将其转换为二进制格式可将文件大小从 294 字节减少到 82 字节。

对于这么小的属性列表，空间减少无关紧要。两种格式都可能适合磁盘上的单个分配单元，因此它们将占用相同的磁盘空间。两者的解析时间都可以忽略不计。

然而，对于较大的属性列表，情况并非如此。例如，Safari 将你的历史记录存储在二进制属性列表中。目前，我的文件大小为 15MB。如果将其转换为 XML 格式，则会变成 34MB。解析开销也会增加，无论是 CPU 时间还是内存使用量。

不幸的是，集合类除了默认（XML）格式外，不会以任何其他格式写出自身的属性列表版本。相反，你必须使用 `NSPropertyListSerialization` 类，我们将在接下来的几个部分中介绍它。

属性列表格式都是层次结构。它们不支持写入循环数据结构。本示例中的第二个数组包含一个指向自身的指针。将其写入属性列表时的行为是未定义的。在 OS X 中，只有递归指针之前的元素会存储在文件中。出现在它之后的任何对象都会被忽略。

### 从属性列表读取数据

```objc
NSArray *array =
[NSArray arrayWithContentsOfFile:
@"Example.plist"];
NSData *data = [NSData dataWithContentsOfFile:
@"Example.plist"];
NSMutableArray *mutable =
[NSPropertyListSerialization
propertyListFromData:data
mutabilityOption:
NSPropertyListMutableContainersAndLeaves
format:NULL
errorDescription:NULL];
NSCAssert([mutable isKindOfClass:
[NSArray class],
@"Should have read an array"]);
[mutable appendObject: @"suffix"];
```

来源：readlist.m

读取属性列表有两种方法。第一种是使用我们刚刚查看过的写入方法的逆操作。支持属性列表序列化的两个集合类都有一个 -initWithContentsOfFile: 初始化器，以及相应的构造函数。

这听起来很简单，但有一些复杂之处。最重要的是，属性列表不存储任何关于可变性的信息。例如，NSString 和 NSMutableString 的存储方式完全相同。

当你读回属性列表时，应该得到什么？如果通过向 NSArray 类发送 +arrayWithContentsOfFile: 消息来读回数组，你将得到一个不可变数组。如果向 NSMutableArray 发送相同的消息，你将得到一个可变数组。

这对于属性列表中的外部元素没问题，但数组内部的对象呢？在这两种情况下，你都会得到装满不可变对象的数组。这可能不是你想要的。

如果要读回可变对象，你需要使用 NSPropertyListSerialization。这个类处理属性列表的读取和写入，并比各种集合类提供更精细的控制。

> 注意：如果你阅读 Apple 文档的最新版本，你会发现我们在 NSPropertyListSerialization 上使用的方法被标记为未来弃用。这是因为它是在 Apple 开始使用 error: 参数但尚未引入 NSError 类的时期引入的。不幸的是，推荐用来替代它的方法尚未提供等效功能。

使用此类读取属性列表时，可以将可变性选项作为参数传递。这里有三种可能的选项。默认情况下，所有对象都是不可变的。本章开头示例中使用的选项走向另一个极端，使所有内容都可变。向数组中的一个字符串追加后缀演示了这一点。

第三种选项介于两者之间。它使容器对象可变，但其他对象（字符串、数字、日期等）不可变。当你想要修改属性列表的结构但不修改任何叶子元素时，这很有用。

以这种方式读取属性列表时，属性列表序列化类会告诉你属性列表的格式是什么。

### 转换属性列表格式

```objc
NSString *file =
    [NSString stringWithUTF8String: argv[1]];
NSData *data = [NSData dataWithContentsOfFile:
                    file];

id plist = [NSPropertyListSerialization
            propertyListWithData: data
            options: 0
            format: &fmt
            error: NULL];

if (fmt == NSPropertyListBinaryFormat_v1_0)
{
    return 0;
}
else {
    data = [NSPropertyListSerialization
            dataWithPropertyList: plist
            format: NSPropertyListBinaryFormat_v1_0
            options: 0
            error: NULL];
    [data writeToFile: file atomically: NO];
}
```

来源：makebinaryplist.m

在 OS X 中，你无法以 OpenStep 格式写入属性列表，但仍可以使用另外两种形式。通常，你应该使用二进制格式存储私有数据，使用 XML 格式存储用户可能希望使用其他工具编辑的任何内容。

这些不是铁律。属性列表格式的要点是你可以在表示之间无损转换，因此你可能到处都使用二进制格式——因为它更紧凑且解析更快——并期望用户在想要修改属性列表时将其转换。

使用 NSPropertyListSerialization 写入文件时，你可以选择使用的格式。这个类在读取属性列表时也会有帮助地告诉你当前的格式是什么。

注意：本节开头示例中使用的方法是在 OS X 10.6 中引入的。如果你使用的是较旧版本的 OS X，可以替换上一节中查看的读取方法和相应的写入方法。

出于效率考虑，想要以二进制格式存储属性列表是很常见的。你的用户随后会决定想要在文本编辑器中修改这些文件，因此他们会使用 plutil 工具将其转换为 XML 格式。然后，他们当然会忘记将其转换回来，所以你的程序下次读取时会变慢。

如果你的程序每次运行时都不会修改属性列表，那么在加载时检查其格式是否仍为二进制，如果不是，则以此格式重写它是值得的。

### 存储用户默认值

```objc
NSUserDefaults *def =
    [NSUserDefaults standardUserDefaults];
id persistentString =
    [def stringForKey: @"example"];
NSLog(@"Old value: %@", persistentString);
if (argc > 1) {
    id new = [NSString stringWithUTF8String: argv[1]];
    [def setObject: new
        forKey: @"example"];
    [def synchronize];
}
```

来源：defaults.m

用户默认系统是属性列表的最大用户之一。如果你查看 ~/Library/Preferences 目录，你会看到许多属性列表文件。这些文件存储当前用户的偏好设置。/Library/Preferences 中有一个相应的全局目录。

每个应用程序都有自己的默认域，通常是反向 DNS 表示法字符串（例如 com.apple.TextEdit）。NSUserDefaults 类可以访问此域中的数据。

用户默认系统将从各种来源读取数据。最有用的来源之一是命令行。你可以将键值对作为命令行参数指定给任何 OS X 应用程序，这在


调试。

默认值系统作为一个单一的字典公开，带有一些便捷方法。一般来说，你可以假装用户默认值对象确实是一个持久字典。

> 注意：默认值系统可与 Windows 注册表相比较，但存在一些重要差异。两者都支持多级键（用户、系统和网络），但默认值系统对程序员隐藏了所有这些内容。虽然两者看起来都像树形结构，但注册表是一个单一数据库，而默认值系统为每个域存储在单独的文件中。这使得使用第三方工具修改默认值变得容易，并且意味着它扩展性更好，因为你一次不需要将多于一两个文件读入内存。缺点是对默认值的操作不是事务性的。同时从两个程序修改同一域是未定义的。

与字典不同，默认值对象有一些便捷方法，用于访问非对象类型和对对象类型进行类型检查。在当前示例中，我们向它发送 -stringForKey: 消息。这封装了 -objectForKey: 方法，但确保返回值是字符串。

还有其他便捷方法，例如 -floatForKey: 和 -setFloat:ForKey:，它们接受原始 C 类型，并在将其存储到默认值系统之前将其包装在 NSNumber 实例中。

本示例中的代码通过向默认值对象发送 -synchronize 消息来结束。这通常不是必需的。默认值对象会定期与磁盘存储同步。然而，在本示例中，我们没有使用运行循环（因此计时器无法工作），并且在修改默认值后立即退出，因此如果没有此操作，我们的更改永远不会被提交到磁盘。

运行本示例，你可以看到初始值是 nil，因为默认值中没有存储任何内容。作为参数传递给简短程序的值会被存储在默认值中，并在下次运行时自动检索。

这也演示了使用 NSArgumentDomain。默认值有多个来源，按顺序加载并覆盖前一个。最后的，因此也是优先级最高的，默认值是参数。指定 -example 命令行选项会将默认值中的“example”键设置为作为参数传递的任何内容。这不会替换持久值，它只是在程序的特定运行中覆盖它。你可以看到，当我们再次运行程序而没有命令行参数时，会使用两次调用前的旧值。这在第三次运行时被提交到磁盘。

```
$ ./a.out persistent
a.out[72216:903] old value: (nil)
$ ./a.out new
a.out[72216:903] Old value: persistent
$ ./a.out -example arg store
a.out[72362:903] old value: arg
$ ./a.out -example arg value
a.out[72363:903] old value: arg
$ ./a.out new
a.out[72363:903] old value: store
$ plutil -convert xml1
~/Library/Preferences/a.out.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//
//EN" "http://www.apple.com/DTDs/PropertyList
1.0.dtd">
<plist version="1.0">
<dict>
<key>example</key>
<string>new</string>
</dict>
</plist>
```

程序，但在第四次运行中未被使用，因为参数替换了它。在第五次运行中，没有 -example 参数，它再次可见。你可以使用 NSUserDefaults 显式查看各个域，但很少需要这样做。

如果你正在编写命令行工具，这提供了一种非常方便的解析命令行参数的方法。你可以在默认值系统中存储命令行参数的默认值，并让用户自动覆盖它们，而不需要任何解析代码。

### 在用户默认值中存储任意对象

```
NSUserDefaults *def =
    [[NSUserDefaults standardUserDefaults]];
    NSData *serialized = [def objectForKey: @"color"];
id favoriteColor =
    [NSKeyedUnarchiver unarchiveObjectWithData:
    serialized];
if (nil == favoriteColor)
{
    favoriteColor = [NSColor blackColor];
    serialized = [NSKeyedArchiver
    archivedDataWithRootObject: favoriteColor];
    [def setObject: serialized
    forKey: @"color"];
    [def synchronize];
}
```

*来自：colordefault.m*

很多时候，你希望在默认值中存储除基本 Foundation 数据类型之外的内容。常见的示例是颜色。如果你允许用户以任何方式自定义界面，你通常希望他们选择的颜色在程序调用之间持久保存。这很简单；只需将 NSColor 对象存储在默认值中。

嗯，如果属性列表和（由此延伸的）用户默认值支持 NSColor 对象，那将很容易。不幸的是，它们不支持。不过，你可以将 NSData 实例存储在默认值中。如果你有某种将对象转换为数据的机制，你可以将其存储在默认值中。

幸运的是，许多常见对象支持一种通用方式。任何实现 NSCoding 协议的对象都可以使用 NSCoder 子类进行序列化和反序列化。

与属性列表不同，NSCoder 机制支持任意对象和循环。不幸的是，它要求对象实现 NSCoding 协议中的两个方法，因此不适用于所有对象。然而，它适用于许多对象，并且重复用于在默认值中存储对象非常简单。

如果你经常这样做，在 NSUserDefaults 上编写一个添加 -colorForKey: 和 -setColor:forKey: 方法的类别非常简单。这些方法可以接受 NSColor 实例，使用编码器对其进行序列化，然后解析它。

如果你想要一个更通用的解决方案，可以添加一个 -setEncodedObject:forKey: 方法。这将接受 id<NSCoding> 作为参数，并使用本章开头示例中的代码将其存储。

如果你想在默认值中存储不支持 NSCoding 协议的某个对象，你有两种选择。首先，你可以为它添加 NSCoding 支持。这涉及实现 `-encodeWithCoder:` 和 `-initWithCoder:` 方法，你可以在类别中完成。

第二种是进行其他类型的转换。许多对象具有 `-stringValue` 和 `-initWithString:` 方法。你可以通过在存储前将其转换为字符串，并在从默认值中读取时从字符串创建新对象，简单地将这些对象存储在默认值中。

## 与环境交互

Objective-C 通常用于类 UNIX 平台，并从中继承了环境的概念。这包括工作目录、环境变量等概念。

在传统的 Objective-C 环境中，你被期望以与从 C 程序获取这些值完全相同的方式来获取它们。使用 OpenStep 时，Sun 和 NeXT 引入了 NSProcessInfo 类，它提供了更高级别的抽象。

这样做的部分动机是 OpenStep 程序预期在 OPENSTEP、Solaris 和 Windows NT 上运行。所有这些在环境概念上都有细微差别，需要一些抽象来隐藏它们。

### 获取环境变量

```
int main(int argc, char **argv, char **envp)
{
    // The C way
    while (*envp)
    {
        printf("%s\n", *envp);
        envp++;
    }

    printf("Working Directory: %s\n", getenv("PWD"));

    // The Objective-C way
    [NSAutoreleasePool new];
    NSDictionary *env =
        [[NSProcessInfo processInfo] environment];
    for (NSString *key in env)
    {
        NSLog(@"%@ = %@", key, [env objectForKey: key]);
    }

    NSLog(@"Working Directory: %s\n",
        [env objectForKey: @"PWD"]);
    return 0;
}
```

来自：env.m

在 OS X 上，可以通过三种方式访问环境变量。其中两种在任何地方都有效，而第三种仅在某些平台上有效。

OS X 与 Windows 和许多 UNIX 系统一样，将环境作为 main() 函数的第三个参数传递给进程。这是一个以 NULL 结尾的 C 字符串 C 数组。The C


并且 POSIX 标准不要求此第三个参数能正常工作，因此在可移植代码中依赖它不是个好主意。

当程序启动时，运行时加载器会加载所有所需的共享库，然后跳转到 C 标准库中的一个特殊函数，通常称为 _start。然后它会调用 main()，但在调用之前，它会存储一个指向环境变量的指针。

你可以通过调用 getenv() C 标准函数来访问此存储。或者，你可以通过向单例进程信息对象发送 -environment 消息来访问环境变量。这将返回一个包含环境的字典。

注意：无法使用 Objective-C 代码设置环境变量。修改环境通常在 C 代码中完成，作为调用 exec() 函数系列中某个函数的前置步骤。这仅适用于类 UNIX 平台，而不适用于例如 Windows 或 Symbian 系统。因此，不鼓励这样做。你可以通过向 NSTask 发送 -setEnvironment: 消息来设置一个新字典，该字典将用作新子进程的环境。

### 解析命令行参数

```
int main(int argc, char *argv[])
{
    NSAutoreleasePool *now;
    NSUserDefaults *cd =
        [NSUserDefaults standardUserDefaults];
    NSString *file = [cd stringForKey: @"file"];
    if (nil == file)
    {
        fprintf(stderr,
                "USAGE: %s -file (filename)", argv[0]);
        return 1;
    }
    NSLog(@"Using file %@", file);
    return 0;
}
```

*来自：args.m*

标准 C 不提供在 main() 函数之外获取程序参数的方法。GNU C 标准库提供了一些扩展，用于在程序启动后访问它们，并且在大多数类 UNIX 平台上，你可以从 /proc 文件系统中读取它们，但从 C 代码以可移植方式获取它们并没有简单的方法。

使用 Objective-C，你可以始终通过向 NSProcessInfo 发送 -arguments 消息来获取参数。这将返回一个包含所有选项的 Objective-C 字符串的 NSArray。然后你可以以任何喜欢的方式处理参数。

以这种方式访问参数相当不寻常。如上一章所示，解析命令行参数的最简单方法是使用 NSUserDefaults 中的 NSArgumentDomain。当 Objective-C 程序启动时，所有命令行参数都会被读取并插入到一个字典中，该字典由默认系统使用。

这使得提供一组命令行参数以及（可配置的）默认值变得非常容易。使用这种方法时，你永远不会直接与参数交互。相反，你向默认系统请求一个键的值，它会返回可能来自持久存储位置或命令行的内容。

在 Etoile Foundation 框架中，我们提供了一个 ETGetOptionsDictionary() 函数，它封装了标准 getopt() 函数。这提供了一种使用 UNIX 风格命令行参数的 Objective-C 方式。如果你正在使用 Objective-C 编写 UNIX 风格工具，可以使用此函数。否则，最好使用默认系统。

### 访问用户的区域设置

```
NSLocale *l =
[NSLocale autoupdatingCurrentLocale];
NSString *language =
[l objectForKey: NSLocaleIdentifier];
NSString *humanReadableLanguage =
[l displayNameForKey: NSLocaleIdentifier value: language];
```

*来自：locale.m*

如果你的程序以任何方式直接与用户交互，你可能会在某个时候希望对其进行本地化。Objective-C 提供了许多丰富的设施来做到这一点。

NSLocale 对象封装了一个区域设置。获取此类实例有几种方法。如果发送 +systemLocale 消息，你将获得系统区域设置。但是，这通常不是你应该使用的东西。它是当用户的区域设置无法正确工作时的回退区域设置。

获取用户当前区域设置有两种方法。发送 +currentLocale 消息将返回一个封装当前区域设置的区域设置对象。如果用户选择新的区域设置，将发布 NSCurrentLocaleDidChangeNotification，你可以为新区域设置获取一个新的区域设置对象。

或者，你可以向类发送 +autoupdatingCurrentLocale 消息。这将返回一个始终表示当前区域设置的区域设置对象，即使它发生变化。这可能会有点令人困惑，因为对该对象的同一方法带有相同参数的两次后续调用可能会返回不同的值。

如果你希望在程序运行时支持更改区域设置，则避免缓存从区域设置对象返回的数据非常重要。如果你向用户展示会保留在屏幕上的内容，你应该确保监控通知并更新它们，即使你使用的是自动更新的区域设置对象。

### 支持突然终止

```
NSProcessInfo *p =
    [NSProcessInfo processInfo];
[p disableSuddenTermination];
// Do initialization
[p enableSuddenTermination];
// Do other things that can't
// be interrupted here.
modifyFiles();
[p enableSuddenTermination];
```

来自：suddenDeath.m

传统上，进程终止有两种选择。进程可以通过到达安全停止点然后调用 `exit()` 或到达 `main()` 函数中的 `return` 语句来优雅退出。或者，它可以通过接收未处理的信号（例如段错误）来突然退出。

在这两种情况下，内核都会回收其所有共享资源，但在突然终止的情况下，其中一些资源可能处于不一致状态。一个典型的例子是正在修改的文件。

这曾经是复杂应用程序（例如字处理器）的一个大问题。它们会打开文件进行写入，开始修改它，然后崩溃，导致文件处于很难恢复内容的状态。你可以通过使用大多数 Foundation 对象上的原子写入设施来避免这种情况，它们先写入临时文件，然后重命名它，因此写入要么完全成功，要么完全失败——甚至不会只成功一半。

随着 OS X 10.6 的推出，Apple 引入了突然终止机制。其背后的理论是，许多程序在退出时花费大量时间运行对象的析构函数，而这些析构函数除了释放操作系统无论如何都会回收的内存之外，没有其他影响。使用突然终止，进程可以宣称它没有任何未保存的数据。然后操作系统可以自由地突然终止它，而不是请求它优雅退出。

这对于长时间空闲的长期运行后台任务特别有用。它们通常会被内核换出。当你请求它们优雅退出时，需要将大量代码和数据调入内存来处理退出。使用突然终止，交换文件中的页面将被标记为可重复使用。

在你的应用程序中支持突然终止非常简单。你在 NSProcessInfo 上调用两个方法，一个在不可中断操作的每一侧。

注意：如果你将 AppKit 与 NSDocument 基础架构一起使用，则不需要做任何事情。当任何文档有未保存的数据时，你的应用程序将被标记为不支持突然终止。

这些方法称为 -disableSuddenTermination 和 -enableSuddenTermination，但名称略有误导。它们并不实际启用和禁用突然终止，而是修改一个计数器。当计数器达到 0 时，应用程序将被标记为可终止。

这意味着你可以在不同线程中使用它们或将它们嵌套而不会出现任何问题。计数器初始设置为 1，因此你必须显式地向进程信息对象发送 -enableSuddenTermination 消息来启用它。如果你正在创建应用程序，可以通过在应用程序包的属性列表文件中设置一个键来避免这种情况。

与命令行工具不同，Cocoa 应用程序通常作为包分发。





这些是图形文件管理器应将其视为文件的目录。NeXT 曾非常有效地使用它们来在同一应用程序中存储不同操作系统的二进制文件，从而允许文件服务器包含一个适用于 OPENSTEP、Solaris，甚至 Windows 的单一应用程序。此包包含的内容之一是一个属性列表，名为 info.plist，用于描述应用程序的一些属性，例如其主类的名称、启动时要加载的资源等等。初始突然终止状态是其中一个属性。

## 键值编码

典型程序中的大量代码都涉及访问和修改对象状态的各个方面。

键值编码（KVC）机制旨在为对象属性的设置和获取提供抽象接口。它与键值观察（KVO）机制结合使用，后者提供了一种在另一个对象中观察特定属性变化的抽象方式。

KVC 让你能够像操作字典一样与每个对象进行交互。无论属性如何存储，读写属性都使用相同的机制。主要优点是，它消除了为使模型对象适配视图而编写自定义控制器类的大量需求。

视图类通常需要获取和设置模型对象上的属性。使用 KVC，有一种通用的参数化机制可以完成此操作。你只需为视图对象提供一个键或键路径，它就能自动从模型中检索数据，而无需了解模型实现的任何细节，甚至无需了解其接口，只需知道它支持 KVC 即可。

### 通过键访问值

```
[object setValue: @"42"
forKey: @"integer"];

int value =
[[object valueForKey: @"integer"]
intValue];

NSCAssert(value == 42,
    @"value set and retrieved");
```

来源：kvc.m

通过 KVC 操作的对象看起来很像字典。NSDictionary 类本身就是 KVC 兼容的，尽管在使用它时通常不会使用 KVC 方法。

与 KVC 兼容对象交互的两个最常用方法是 -valueForKey: 和 -setValue:forKey:。NSDictionary 上的 -objectForKey: 方法在检索值时的行为几乎相同。NSDictionary 上的两个设置方法的工作方式略有不同。

你首先会注意到，如果在不可变字典上使用 -setObject:forKey:，会得到编译时警告。如果使用 -setValue:forKey:，则不会。该方法由 NSObject 实现。在不可变字典上调用它时会在运行时失败，但编译时不会有任何提示。

另一个重大区别是 nil 的使用。如果将 nil 作为值与 -setValue:forKey: 一起使用，它将删除该键。如果对 -setObject:forKey: 做同样的操作，则会得到一个异常。

### 确保 KVC 兼容性

```
@interface KeyPublic : NSObject @end

@implementation KeyPublic @end

@interface KeyIvar : KeyPublic
{
    int integer;
}
@end

@implementation KeyIvar @end
```

来源：kvc.m

使用 KVC 方法时，几乎总是调用 NSObject 中的实现。这些实现随后会尝试确定属性应如何实际访问。

它们首先会查找访问器方法。按照惯例，Objective-C 类提供 -property 和 -setProperty: 方法用于读取和设置“属性”。如果你的类提供了这些方法，它们将被调用。KVC 还会查找其他一些方法，例如用于布尔属性的 -isProperty。

```
@interface KeyAccessor : KeyIvar @end
@implementation KeyAccessor
- (int)integer
{
    return integer;
}
- (void)setInteger:(int)aValue
{
    integer = aValue;
}
@end
@interface KeyProperty : KeyPublic
@property int integer;
@end
@implementation KeyProperty
@synthesize integer;
@end
```

来源：kvc.m

如果这失败，类将收到 +accessInstanceVariablesDirectly 消息。如果返回 YES，KVC 方法将查找与属性名称匹配的实例变量并使用它。NSObject 中此方法的实现确实返回 YES，因此你只需要在希望阻止 KVC 查看实例变量时才重写它。

最后，如果这失败，KVC 代码将根据你是设置还是获取属性，调用两个回退方法之一。这些方法是 -valueForUndefinedKey: 和 -setValue:forUndefinedKey:。

```objc
@interface KeyFallback : KeyPublic
{
    NSMutableDictionary *dict;
}
@end
@implementation KeyFallback
- (id)valueForUndefinedKey: (NSString *)aKey
{
    return [dict valueForKey: aKey];
}
- (void)setValue: (id)aValue
    forUndefinedKey: (NSString *)aKey
{
    [dict setValue: aValue
    forKey: aKey];
}
@end
```

来源：kvc.m

这些方法是支持 KVC 的最后机会。如果你实现了它们，应该为所有不直接支持的键调用超类实现。如果在根类上调用，这将抛出异常，表明你没有正确处理该键。

如果使用声明属性来合成访问器方法，你将免费获得 KVC 兼容性。.kvc.m 示例展示了实现相同 KVC 属性的所有不同方式。

此示例使用一个公共类和许多私有子类，它们都支持该属性。你可以互换使用所有这些类的实例，至少在存储该键方面是如此。更重要的是，你可以使用类似 KeyIvar 或 KeyFallback 的类进行原型设计，然后稍后切换到其他内容。

回退方法在原型设计时特别有用。开始工作时，创建一个私有字典实例变量，并通过 KVC 访问对象上的所有属性。一旦确定了类真正需要的属性，你就可以用一组访问器替换回退实现，并作为单独的步骤，用直接消息发送替换 KVC 调用。

你可能注意到的关于此示例的一点是，KVC 只处理对象，但实例变量是 int。不知何故，这仍然有效。这是因为 KVC 执行自动装箱。我们通过将 @"12" 作为参数传递给 -setValue:forKey: 来设置此属性。KVC 代码在发现属性是整数后，向字符串对象发送了 -intValue 消息。

在另一个方向，它构建了一个封装原始值的 NSNumber。如果实例变量或访问器方法使用对象类型，则会绕过此代码。请注意，KVC 只访问运行时类型信息，所有对象类型在类型编码中都编码为 "@"。

这意味着你可以使用 KVC 将 `NSString` 实例设置为声明为 `NSArray` 的实例变量的值。当你尝试这样做时，KVC 不会生成任何错误，编译器也不会。但是，接收者下次向字符串发送诸如 `-objectAtIndex:` 之类的消息时，会得到一个异常。

如果你正在为对象类型编写 KVC 访问器，你可能想要添加一个断言语句来检查对象是否具有兼容的类。

### 理解键路径

到目前为止，我们已经查看了为单个键获取和设置值。这非常有用，但并不完全展示了 KVC 的全部灵活性。

我们使用 KVC 做的大部分事情，在没有 KVC 的情况下也可以很容易地完成。如果你希望一个对象访问另一个对象的特定属性，并且不想硬编码，你可以简单地存储一个选择器，并使用正常的 Objective-C 消息发送机制来调用它。

如果属性存储在该对象上，这工作正常，但如果你想要一个间接属性会发生什么？你可以存储一个选择器数组，并使用每个选择器来获取中间对象，但这很笨拙。

使用 KVC，你可以使用 *键路径*。这些是包含键名的简单字符串，由点分隔。如果你想要访问对象的属性，那么可以使用键路径在单个操作中完成。

注意：用于访问声明属性的点表示法与 KVC 表示法非常相似，很容易将两者混淆。这很不幸，因为它们完全无关。点表示法直接生成对访问器方法的消息发送。接受键路径的 KVC 方法是更高级别的抽象。这是点表示法广受不喜欢的原因之一。不幸的是，这种相似性是故意的。在公开发布之前，Apple 员工使用 KVC 术语来引用声明属性，两者可能本意是更紧密地关联。

键路径的巨大优势是，例如，一个通用视图对象只需要存储一个指向模型对象的指针。它不需要指向模型内部各个组件的指针，可以通过键路径访问它们。

例如，如果你有一个用于显示人员信息的视图，你可以使用 "@father" 和 "@mother" 键路径将家谱中的副本连接起来。然后你可以在显示祖父母的东西中使用相同的视图



relations with the @"father.mother" key path,
and so on.

Key paths are used a lot with Cocoa bindings.
These are generic controller classes that connect
models to views.

## 观察键

```
+ (void)observeValueForKeyPath:
    (NSString *)keyPath
    ofObject:(id)object
    change:(NSDictionary *)change
    context:(void *)context
{
    NSLog(@"%@ %@ is now %@", object, keyPath,
        [change objectForKey: NSKeyValueChangeNewKey
        ]);
}
+ (void)watchChange
{
    NSMutableDictionary *dict =
    [NSMutableDictionary new];
    [dict addObserver: self
        forKeyPath: @"@key*"
        options:
        NSKeyValueObservingOptionNew
        context: NULL];
    [dict setObject: @"set as object"
        forKey: @"@keyA"];
    [dict removeObserver: self
        forKeyPath: @"@keyA"];
}
```

From: kvo.m

Having a uniform mechanism for setting and getting keys is useful, but it's not particularly special. The real power of KVC comes from KVO, which lets you monitor keys for changes.

The bindings mechanism uses KVC and KVO to eliminate the need for controllers in a lot of cases. When a view wants to modify a model, it uses KVC. When the model changes, the view gets the notification from KVO and updates itself to reflect the change. The combination of these two — closely related — technologies allows you to have tight connections between objects without tight coupling of their designs.

Registering as a KVO observer is a lot like registering to receive notifications (see Chapter 16), but with a few differences. One of the most important is that KVO notifications are always sent to the same method. The first method in the sample code at the start of this section shows what this should look like.

In this example, it's a class method. Most of the time, you will use instance methods, but it's important to remember that classes are objects in Objective-C, so you can use them in almost any place where you'd normally use an object.

This implementation is quite simple: it just logs the new value for the key. The second method shows how to register for the notification. The change argument in the notification method is a dictionary, which, in this version, contains the new value for the key. It only contains the new value because that's all that we asked for.

The options: parameter in the method for adding the observer is a bitfield. You can request just the new value, just the old value, or both. You can also request notifications both before and after the change.
This lets you easily perform tasks such as recording the changes made to an object, which is helpful for implementing undo support. If your model objects are KVO compliant, you can get notifications of every change, save the old value, and then revert it (using KVC) later. The logic for implementing undo like this can be completely decoupled from the implementation details of your model objects.

### 确保 KVO 合规性

```
[self setValue: @"42"
       forKey: @"aKey"];
self.foo = 12;
[self willChangeValueForKey: @"aKey"];
aKey = 47;
[self didChangeValueForKey: @"aKey"];
```

From: kvo2.m

KVO, like the rest of Objective-C, is not magic. If you set a key using the KVC accessors, it's trivial for notifications to be sent to observers. What happens if you set an instance variable directly? Unfortunately, the answer is quite simple: Nothing. Setting an instance variable directly is just a store into memory. There is no easy way of automatically detecting when a single value in memory has been modified. This means you must bracket direct accesses to instance variables with the two calls shown in the snippet at the start of this section.

These will fire off the KVO notifications, if required. Note that you do not need to send these messages if you are calling an accessor method. This is one of the advantages of the late binding that you find in Objective-C.

The code that implements KVO is quite complex and uses some of the more advanced features of Objective-C. When you register an observer for a key, the set method for that key will be replaced by a special version that will handle the notifications.

KVO is probably the part of the Foundation framework that seems the most like magic. It’s worth remembering that KVO does nothing that your own code can’t. It does not rely on any undocumented interfaces, compiler modifications, or similar tricks. You can implement something equivalent in your own code if you want to. You can look at the GNUstep implementation to see how this might be done.

On both GNUstep and OS X, the KVO mechanism is implemented using isa-swizzling. This is a trick whereby the isa pointer of an object is switched to point to a different class after the object’s creation. Typically, this trick is combined with run-time class creation, so you insert a new class as a leaf node of the class hierarchy, and make the object's `isa` pointer point to it.

Fortunately, the point of systems such as KVO being part of the Foundation framework is to free you from needing to know exactly how they work, unless you are particularly interested.

There is one important side-effect of KVO (and other things) being implemented using isa-swizzling, however. It means you should not depend on an object's `isa` pointer pointing to a specific class or being unmodified.

If you want to test whether an object is an instance of a particular class, use `-isMemberOfClass:` or `-isKindOfClass:`. Send an object a `-class` message to get its class, don't just inspect the `isa` pointer.

This page intentionally left blank

## 处理错误

Most code contains bugs. Good code is aware of this and will handle them gracefully. Really good code uses formal methods to prove that there are no bugs, but most people can't afford really good code.

Most of the sample code in this book pretends that errors never happen. This book has quite small pages, and proper error-handling code for any of the examples would fill them up very quickly with things that are largely irrelevant to the point of the example.

Most errors that can be detected at run time come from one function or method calling another with invalid inputs. The best way of handling this depends a lot on the language. For example, Erlang discourages defensive programming at the module level; if your module is in an undefined state, you should kill it and create a new version. In C, you are encouraged to validate every input and check every return value. In Java, you can defer error handling by using exceptions. Lisp and Smalltalk let you inspect the stack when an error occurs and dynamically fix the code that gave you the wrong input.

Objective-C fits somewhere between C and Java in this respect. Some errors are best handled very close to their cause, whereas others can only be handled by reporting the cause and exiting.

Objective-C has had things called exceptions since the NeXT days, but they've only behaved like exceptions in other languages for the last few years. As a superset of C, however, Objective-C has support for all of the forms of error reporting that you find in C.

### 异常的运行时差异

Exception handling is quite difficult to implement. When you throw an exception, you need to unwind every stack frame between where the exception was thrown and where it is caught. There are a few ways of doing this. In a language with stack introspection like Smalltalk, it's relatively easy. The exception can look at each stack frame and perform the unwinding.

In Java and similar languages, it is commonly implemented by returning two values. In a typical Java VM, one register will be reserved for returning the exception object. After every call, the JVM will check that this register is zero, and branch to the exception-handling code if it isn't.

This is not possible in Objective-C, because you need to be able to interoperate with C. Some of the stack frames between where the exception is thrown and where it is caught might be C, and you can't expect all C code on the system to be modified to return another value if an exception is thrown.

Another option is something like Microsoft's *structured exception handling (SEH)*, where a linked list of cleanup code addresses is pushed and popped as exception-handling blocks are entered and left. When an exception is thrown, this stack is used to find the cleanup code to run and to jump to the correct location in the stack. This would have been an option for Objective-C, but it's quite expensive. It requires you to run some code whenever you enter and exit an exception-handling block, then some more when you throw an exception.

C does include a pair of calls that let you do something like stack unwinding, though. The `setjmp()` call stores the current CPU registers, including the stack and frame pointers. The `longjmp()` call reloads them. This has the effect of resetting the stack to the state when `setjmp()` was called. This is how Objective-C exceptions were traditionally implemented. As you can imagine, this was far from ideal.





在中间栈帧中不支持执行清理操作。如果您的 Objective-C 代码调用了一些 C++ 代码，而这些代码又再次调用了 Objective-C 代码，您可以通过 longjmp() 跳过 C++ 代码，阻止其运行析构函数。

GNU 运行时在 2004 年重新获得了与 C++ 兼容的异常处理。以这种模式编译的每个函数，无论源语言是什么，都会导出一些 DWARF 调试数据，描述栈帧的布局以及如何展开它。这通常被称为零成本异常处理，因为它不会对不使用异常处理的代码施加任何运行时惩罚。如果您以这种模式编译 C 代码，由于额外的展开信息，二进制文件会稍大一些，但除非有异常通过 C 代码抛出，否则这些额外数据甚至不会被交换进内存。

有了此支持，当 Objective-C 异常通过 C++ 栈帧抛出时，可以在 C++ 中运行清理代码，反之亦然。还可以使用 __attribute__((cleanup)) GCC 扩展在 C 中注册清理代码。

Apple 在 64 位运行时中采用了这一更改。这显著改变了异常的性能特征。使用 setjmp()/longjmp() 异常时，进入异常处理区域代价高昂（需要保存所有寄存器），但抛出异常速度相当快。然而，这也是不安全的，因此文档建议捕获异常后通常应中止程序。异常应用于半优雅的非正常终止，除非它们在抛出位置附近被捕获。

使用零成本异常时，进入异常处理块没有任何代价。抛出异常代价非常高，但安全。这意味着您可以在代码中放置 @try 块而不会减慢任何东西，并在发生异常情况时抛出异常。

如果您需要与 Apple 的 32 位运行时兼容，最好还是避免使用异常；如果您频繁使用 @try 块，它们会增加大量开销。

> **注意：** 使用旧式异常时，必须小心为在捕获异常后需要访问的任何局部变量指定 `@volatile`。如果不这样做，它们可能会恢复到 `setjmp()` 被调用时持有的值。

### 抛出和捕获异常

```
NSArray *array = [NSArray array];
@try
{
    [array objectAtIndex: 0];
}
@catch (NSException *e)
{
    NSLog(@"Caught exception %@", e);
}
```

来自：exception.m

旧的 Objective-C 代码可能包含以 NS_DURING 开头的块。这些是定义 setjmp() 风格异常处理的旧宏。在较新版本的 Foundation 框架中，它们在 NSException.h 中定义，以使用新的异常处理关键字。

这些旧宏有一些限制，即使它们被用作新关键字的包装器。首先，它们只允许捕获 NSException 实例。其次，它们没有 finally 的等价物，finally 会运行清理代码然后继续展开，尽管您可以通过捕获异常然后重新抛出它来模拟这一点。

这些宏使用起来相当不方便。您需要使用 NS_VALUE_RETURN 或 NS_VOIDRETURN 从 NS_DURING 块内部返回，以确保从异常处理栈中移除了清理代码。

```
#define NS_DURING @try {
#define NS_HANDLER } @catch (NSException *
localException) {
#define NS_ENDHANDLER }
#define NS_VALUERETURN(v, t) return (v)
#define NS_VOIDRETURN return
```

*来自：NSException.h*

现在，异常处理代码很像 Java 或 C++。有一些限制。抛出 NSException 以外的对象可能有效，但不受支持。在 OS X 上，这是因为使用旧运行时编译时抛出的对象，仍可能被旧的 NS_HANDLER 宏捕获，而该宏期望一个 NSException 实例。使用 GCC 运行时（但不是 GNUstep 运行时），可以抛出一个未正确向运行时注册的类的实例，这会导致展开库崩溃。根本不支持抛出非对象类型。

抛出异常的最佳方式仍然是向 NSException 实例发送 -raise 消息。您也可以使用 @throw 关键字抛出任意对象，但如果它不起作用，也不要太惊讶。如果您使用的是 GNU 运行时或现代 Apple 运行时，它可能会起作用，但您正在做一项未经充分测试的事情。

### 使用异常对象

```
[NSException raise: NSGenericException
 format: @"This is an example"];
```

*来自：throwException.m*

NSException 类曾经实现一个 `longjmp()` 缓冲区栈，并在需要时跳转到栈顶。现在，展开完全由运行时和展开库完成，但 `NSException` 仍然用于封装异常。

异常有三个组件：名称、原因和用户信息字典。名称是此类型异常的唯一标识符。这只是一个字符串，但通常使用符号常量，例如 `NSRangeException`，以便在捕获异常时可以对异常名称进行指针比较。

描述是一个人类可读的描述。这通常仅用于调试，因此本地化不重要。您理解发生了什么比用户理解更重要。最后，用户信息字典是一个包含一些键值对的 `NSDictionary`。完全由抛出异常的代码决定放入其中的内容，尽管大多数抛出异常的方法都会记录它们会在用户信息字典中放入什么。

您可以使用它将任意信息传递到捕获异常的位置。因为它是一个字典，您可以稍后决定添加一些额外的键，而不会破坏与现有代码的二进制兼容性。这是常见的使用不可变字典（即 NSDictionary 而不是 NSMutableDictionary）的情况之一，因为捕获代码不期望能够修改它。如果您要将字典附加到异常，通常会使用 NSDictionary 的 +dictionaryWithValuesAndKeys: 构造函数来创建一次性不可变字典以抛出。

在较新版本的 OS X 上，异常对象还包含一些对调试有用的额外信息。向其发送 -callStackReturnAddresses 消息将为您提供一个 NSArray，其中包含指向栈上所有函数返回地址的 NSNumber。这不是特别有用，但引入于 OS X 10.6 的 -callStackSymbols 方法很有用。它会在创建异常时为您提供栈上所有函数或方法的名称。

后者方法由未处理异常处理程序使用，该处理程序在异常展开未被捕获时被调用，以便在程序中止前打印堆栈跟踪。您可能希望使用 NSSetUncaughtExceptionHandler() 函数将此处理程序替换为您自己的处理程序。如果您有错误报告机制，那么拥有未处理异常的回溯可能非常有用。

### 使用异常管理内存

```
id pool = [NSAutoreleasePool new];
id array = [NSArray new];
@try
{
    throw(array);
}
@catch (id e)
{
    NSLog(@"Caught exception %@", e);
    e = (e retained);
    [pool drain];
    [e autorelease];
    pool = nil;
    throw;
}
@finally
{
    [array release];
    [pool drain];
}
```

来自：releaseexcept.m

异常处理使内存管理变得稍微困难一些。如果您在方法中创建一个新对象，然后在末尾释放它，必须考虑到异常是一种伪装的非本地 goto，并且从方法返回的方式突然变得很多。每个函数调用或消息发送都成为潜在的返回路径。

您可以通过在 @try 块末尾添加 @finally 块来轻松解决此问题。无论您是通过到达末尾还是通过抛出异常退出 @try 块，此块中的代码都将始终执行。

注意：在 Java 中，您也可以将异常用作局部 goto，通过在同一方法中抛出并捕获异常，向 VM 宣传一个代码路径是不寻常的。在 Objective-C 中这也是可能的，但效率极低。@throw() 语句将调用 objc_exception_throw() 函数，该函数将调用一个展开库函数。然后它将读取栈帧的 DWARF 数据并调用 Objective-C 人格函数。该函数将读取更多 DWARF 数据，将异常的类与 catch 块的类进行比较，然后将指令指针设置为 catch 语句的地址。在 Java 中，VM 只需将其转换为跳转到 catch 块的无条件跳转。如果您必须使用此模式，则在 Objective-C 中使用 C goto 语句。然而，最好完全避免它，并找到不忽视结构化编程理念的解决方案。

您可能遇到的另一个问题是



异常在于重新抛出异常对象。
异常对象通常是自动释放的。这意味着，在手动内存管理下，当当前自动释放池被删除时，它们会被删除。

在大多数代码中，这不是问题。你最常用的自动释放池会在运行循环期间持续存在。然而，有时你会创建自己的自动释放池。

如果你在 @finally 块中释放了自动释放池，这看似是显而易见的解决方案，但你会遇到问题。异常对象会在展开你的栈帧时被删除，而上一个栈帧很可能会崩溃，在查找异常类型时解引用一个孤儿指针。

为避免此问题，你需要确保在删除自动释放池之前保留异常对象，然后之后再次自动释放它。这是为什么抛出除 NSException 对象以外的任何东西都是个坏主意的原因之一。任何遵循 Apple 文档中关于此操作的建议的人，最终都会得到只能正确处理 NSException 对象的代码，并会过早销毁任何其他对象类型。

要正确实现此功能，你需要一个捕获所有子句：一个带有 id 类型的 @catch 子句。这将捕获所有 Objective-C 异常。请记住，C++ 异常仍然不会在此块中被捕获，因此如果你正在使用外来异常进行展开，你仍然需要一个 @finally 块来处理清理工作。你可以在 @catch 子句中将自动释放池的指针设置为 nil，以防止其被释放两次。

### 传递错误委托

```
NSFileManager *fm = [NSFileManager defaultManager ];
[fm copyPath: source
toPath: destination
handler: [ErrorHandler new]];
```

来自：errordelgate.m

在 Common Lisp 中，你有可恢复异常的概念。这些与 Objective-C、Java、C++ 等中发现的展开异常形成对比。可恢复异常不会展开栈；它运行异常处理代码，然后继续。

在 Objective-C 中没有直接的对应物，但你可以通过将错误委托作为参数传递给方法来实现此结果。NSFileHandle 中的旧 API 就是这种方式。传递给它们的最后一个参数是一个对象，当操作遇到问题时会向其发送消息。

此方法返回一个 BOOL，指示操作是否应继续。你可以将此与代码中的展开异常相结合：如果错误委托未处理条件，则抛出异常。

我在 LanguageKit 框架中使用了此模式来报告编译器错误和警告。当编译器遇到错误时，它会调用错误委托中的一个方法。此方法的默认实现只是将消息输出到控制台，但其他实现会转换抽象语法树以删除错误。如果返回 YES，编译器会回溯并再次尝试检查。如果返回 NO，编译器会抛出异常，该异常会被调用编译器的代码捕获。

一般来说，你应该在操作过程中可能遇到可修复问题的任何地方使用此模式。例如，你可以在加载引用其他文件的文件时使用它。如果引用的文件之一丢失，默认选项将是中止。但是，错误委托可以提供新路径，可以通过使用某些固定转换或提示用户来实现。

### 返回错误值

```
// (BOOL)trySomething;
// (id)tryToDoSomethingWithObject: (id)anObject
error: (NSError**)
```

*来自：errorReturn.m*

在 C 中，常见的模式是成功时返回零，并返回某个非零值以指示错误条件。在 Objective-C 中这不那么流行，但返回表示操作是否成功的 BOOL 值相对常见。

大多数时候，这是通过以某种方式改变接收者的方法来完成的。当你调用这种方法时，是为了影响对象的某种变化，而不是获取值，因此返回值不用于其他任何用途。

此模式的一个示例是 NSString 上的 -setProperty:forKey: 方法。它尝试设置流的属性，如果成功则返回 YES。请注意，这与 C 模式相反，C 模式在失败时返回 true。

### 使用 NSError

```
NSError *error = nil;
NSStringEncoding enc;
NSString *str = [NSString
stringWithContentsOfFile: @"DoesNotExist"
usedEncoding:&enc
error:&error)];
if (nil != error)
{
    NSLog(@"Error: %@",
    [error localizedDescription]);
}
```

来自：nserror.m

Apple 在 OS X 10.2 中引入的少数方法将 NSString** 作为参数。这用于返回第二个值来报告错误。如果调用后它指向的变量为 nil，则操作成功。否则，它包含描述错误的字符串。

这有一些明显的局限性。字符串用于向用户报告没问题，但对于从错误中恢复来说并不特别有用。如果你想在代码中处理错误，你需要以某种方式解析字符串。

当 Apple 发布随 10.2.7 附带的 Safari 时，他们添加了一个新类：NSError。这几乎总是通过作为方法最后一个参数传递的指针来返回。错误对象看起来与异常对象非常相似。它有一个名称（称为域）和一个关联的字典。

与异常对象不同，字典有几个预定义键。这些包括本地化的错误描述。你可以无需任何额外处理就将其呈现给用户。

错误对象有时还包含恢复策略。恢复尝试器对象可以尝试自动从错误中恢复。对于某些错误，这是不可能的，但通常当你尝试做某事是可能的但不安全时会收到错误。发生这种情况时，你应该向用户呈现错误，然后调用恢复尝试器。

如果你使用过 Common Lisp，此模式会显得很熟悉，作为可重新启动异常的一种临时形式。

此页故意留空

## 访问目录和文件

如果你使用 AppKit，对于大多数文件系统相关任务，你有两个选择。来自 Foundation 框架的 NSFileManager 类提供了大量用于操作文件和目录的低级方法。来自 Application Kit 的 NSWorkspace 类提供了更抽象的形式。

NSWorkspace 的许多功能被委托给工作区进程。在旧的 NeXT 系统中，这是一个单一程序，而在 OS X 中，其功能的各个部分由窗口服务器和 Finder 实现。

因此，当工作区进程不保证存在时，考虑使用更高级别的版本是没有意义的——例如，在可能通过远程连接运行的命令行工具或服务器代码中。

UIKit 框架没有 NSWorkspace 的等效物。如果你面向 Cocoa Touch，则必须使用较低级别的 API。

### 读取文件

```
NSData *copy =
    [NSData dataWithContentsOfFile: file];
NSData *mapped =
    [NSData dataWithContentsOfMappedFile: file];
NSData *read = [ [NSFileHandle
    fileHandleForReadingAtPath: file]
    readDataToEndOfFile];
```

来自：readFile.m

UNIX 系统通常提供两种访问文件的方式：read() 和 mmap() 系统调用。大多数其他系统——至少是那些在带有内存管理单元（MMU）的硬件上运行的系统——都有这些调用的等效物。第一个将文件的字节流复制到缓冲区。第二个将文件的数据映射到内存区域。

Foundation 提供了两个大致对应这些操作的类。NSData 类封装了包含无类型数据的内存区域。你可以使用各种选项从文件创建此类的实例。

对于小文件，你可以直接使用包装 read() 调用并将文件数据副本读入内存的版本。对于较大的文件，你可能希望使用 +dataWithContentsOfMappedFile:。

后一种方法的优点是它与操作系统的虚拟内存子系统交互非常好。如果物理内存不足，你不需要为驱逐包含映射文件数据的页面分配交换空间；你可以简单地丢弃它们，并在下次访问时重新读取。

如果你在内存非常少且没有虚拟内存的平台上，这非常有用。例如，3GS 之前的 iPhone 只有 128MB 的 RAM，且都没有交换空间。如果你将 4MB 文件读入内存，你就用掉了应用程序可用空间的大块部分。

相比之下，如果你创建表示文件的映射数据对象，系统将在需要时以 4KB 块读取数据，并在不再需要时将其驱逐。例如，如果在创建新对象时内存不足，内核会将映射文件从内存中驱逐以腾出空间。如果你已经读取了文件，它就无法这样做，因此它会耗尽内存并终止你的应用程序。

如果你只想一次读取文件的一部分，应该使用 NSFileHandle。此类包装文件描述符并实现 Objective-C



与C标准库支持的相同基本操作的版本。您可以在单个操作中读取文件句柄的所有数据，但更多时候您将读取下一个可用位。

您可以通过向文件句柄发送`-readDataOfLength:`消息来读取固定大小的数据块。此类上的大多数其他方法对于从文件读取数据来说并不特别有趣；它们旨在用于与套接字交互。我们将在第17章中再次查看此类。

### 移动和复制文件

```
NSFileManager *fm = [NSFileManager new];
if (shouldMove)
{
    [fm copyItemAtPath: source
             toPath: destination
             error: nil];
}
else
{
    [fm moveItemAtPath: source
             toPath: destination
             error: nil];
}
```

From: fileCopy.m

NSFileManager类将整个文件系统封装起来，并允许您操作它。此类向Objective-C开发者暴露了与Apple的Finder和Windows Explorer向用户暴露的相同类型的功能。

在OS X 10.5之前，您使用的方法将一个对象作为最后一个参数。在复制或移动操作进行期间，会向此对象发送消息。例如，这些消息会询问是否在出错后继续。

随着10.5版本的发布，Apple决定大幅更改接口。这些方法现在使用我们在第12章中讨论的新错误报告模式，因此最后一个参数是一个指向NSError**的指针，用于返回错误。这些消息现在被发送到对象的代理。

这意味着您现在必须仅从单个线程使用NSFileManager。在10.5之前，此类是单例模式的一个示例。缓存+defaultManager方法的返回值（该方法返回单例实例）非常常见。现在，如果使用缓存版本的代码可能从不同线程调用，那么这样做是不安全的。

如果您正在编写新代码，应该确保每次想要使用它时都创建一个新的NSFileManager实例，并在之后销毁它，否则消息可能会被发送到错误的代理。如果不这样做，两个线程可以同时为单例文件管理器设置代理，并且一个接收所有通知，而不是每个线程接收它感兴趣的通知。

注意：这是设计欠周全的软件示例。更好的解决方案应该是将代理存储在*线程字典*中（参见第14章）。如果您处于需要对单例类进行类似更改的位置，请考虑这种方法，或者简单地保留用于回调的额外参数。不要要求对现有代码进行侵入性更改以支持您的新接口。

如果您在文件管理器上使用旧的、已弃用的方法，它与单例一起是线程安全的。如果您不调用任何发送代理消息的方法，使用单例也是安全的。这很不幸，因为这意味着您在复制文件时可能需要创建一个新的NSFileManager实例，即使您已经拥有指向单例实例的指针。

### 获取文件属性

```
NSFileManager *fm = [NSFileManager defaultManager];
NSDictionary *attrs =
    [fm attributesOfItemAtPath: @"FileAttributes.m"
                     error: NULL];
NSString *fileType = [attrs objectForKey:
                        NSFileType];
NSNumber *creator =
            [attrs objectForKey: NSFileFsCreatorCode];
```

From: fileAttributes.m

NSFileManager类封装了大多数标准POSIX文件系统操作函数。在C中，您通常会使用stat()函数来查找有关文件的信息。此函数将指向结构体的指针作为参数，并用文件信息填充它。

这种方法的局限性显而易见：您不能在不破坏所有使用它的现有代码的情况下向结构体添加新字段。NSFileManager版本要灵活得多。-attributesOfItemAtPath:error:方法返回一个NSDictionary，向字典添加额外条目而不破坏二进制兼容性是微不足道的。

从这个示例中您会注意到的一件事是，我们可以向字典发送-fileType消息来获取值。此方法是NSDictionary的一部分，并返回与NSFileType键对应的字典条目。还有几个其他类似的字典方法。

在OS X上，您比其他POSIX平台拥有更多的文件元数据位。HFS+为每个文件存储一个创建者代码和一个类型代码。这些现在不再那么常用，但在Classic Mac OS上，它们被用来代替文件扩展名以确定打开文件的正确应用程序。

### 操作路径

```
NSString *home = @"~";
NSString *full =
    [home stringByExpandingTildeInPath];
NSString *users =
    [full stringByDeletingLastPathComponent];
NSString *file =
    [users stringByAppendingPathComponent: @"users"];
NSString *fileWithExtension =
    [file stringByAppendingPathExtension: @".db"];
```

From: path.m

大量UNIX代码通过使用scanf()和sprintf()函数来操作路径。然后，当您将代码移植到Windows或Symbian等系统时，这会引起很多问题，因为这些系统的文件系统布局和路径分隔符不同。

OpenStep从一开始就设计为可在不同操作系统系列之间移植。NSString类提供了一些专为操作路径而设计的方法。

虽然这些方法操作字符串，但它们暴露了一个更抽象的接口。您可以添加或删除路径组件，即路径中的单个条目（文件或目录）。您还可以修改文件扩展名。

在OS X上，像任何UNIX系统一样，有一个由单个斜杠表示的根文件夹。子目录由斜杠分隔，文件扩展名由点分隔。在Windows上，有多个根，路径组件由反斜杠分隔，但文件扩展名仍然由点分隔。

如果您在`NSString`上使用路径操作方法，无论文件系统约定如何，您的代码都将正确工作。

不幸的是，`NSMutableString`没有相应的操作集。您可以通过使用`+pathWithComponents:`和`-pathComponents`方法来避免创建大量临时对象的一些开销，这两个方法分别从路径组件数组构建字符串，并创建路径组件数组。

在处理路径的代码中，不必过分担心效率。几乎任何文件系统操作都比创建几个临时对象要昂贵得多。

### 确定文件或目录是否存在

```
NSFileManager *fm =
[NSFileManager defaultManager];
BOOL isDir;
if ([fm fileExistsAtPath: path
    isDirectory: &isDir])
{
    if (isDir)
        print("Folder exists\n");
    else
        print("File exists\n");
}
else
    print("File does not exist\n");
```

From: fileExists.m

确定文件是否存在的最简单方法是尝试访问它，然后检查错误。这并不特别优雅，尽管它通常是安全的工作方式。如果您想在尝试之前向用户提供有关操作是否预期成功的反馈，您需要一个显式测试。

-fileExistsAtPath:isDirectory:方法正好做了这件事。该方法的名称有点误导。它测试指定路径处是否存在文件或目录，并告诉您它是否是一个目录。

第二个参数是指向BOOL的指针。如果您来自C或C++，这会显得相当熟悉，但对于来自Java等语言的人来说，这可能有点不寻常。C（以及由此延伸的Objective-C）只支持返回单个值，但此方法需要返回两件事：某物是否存在以及它是否是一个目录。实现此功能有几种方法。一种是定义一个枚举类型，包含不存在、文件存在和目录存在元素。这将使所有使用此方法的代码都更简单，因此不清楚为什么没有这样做。当您意识到可以将NULL作为第二个参数传递时，答案就显而易见了。如果您这样做，该方法将不再费心测试该路径处的对象是否是目录。这是一个相对较小的节省，因此不清楚这是否是一个明智的设计选择。

注意：不要使用此机制来创建临时文件。如果您这样做，在测试文件是否存在和创建文件之间存在潜在的竞争条件。请改用C库mkstemp()函数。如果您想留在对象世界中，EtoileFoundation框架有一个围绕该函数的包装器可供使用。





### 使用包

```
NSBundle *mainBundle =
    [NSBundle mainBundle];
NSLog(@"%@ %@ links always: %@",
    [mainBundle executablePath],
    [NSBundle allFrameworks]);
```

From: bundles.m

在 Apple System 7 及更早版本中，文件系统支持两个分支：代码分支和数据分支。数据分支用于存储任意资源。随着 Mac OS 8.1 的推出，Apple 引入了 HFS+，它支持任意数量的分支，使得文件在包含任意数量子项的能力方面实际上与目录相同。NTFS 具有相同的功能。

OS X 仍然支持资源分支，并在不支持分支的文件系统（如 UFS 和 FAT）上将数据存储在隐藏文件中，但不建议使用它们。将包含分支的文件复制到其他文件系统是一个问题。如果你使用 OS X 将文件复制到 FAT 磁盘，然后又使用 Windows 从该磁盘复制文件，你将不会复制隐藏文件，因此分支中的数据将丢失。

与此同时，NeXT 走向了不同的方向。如果文件可以像目录一样工作，为什么不直接使用目录呢？NeXTSTEP 通过在标准 UNIX 文件系统之上使用目录来代替文件，提供了类似分支的功能。

那些应该被视为文件的目录被称为 *包*。对于底层文件系统操作以及其他操作系统来说，它们看起来像目录。例如，如果你将 OS X 应用程序包复制到 USB 驱动器，然后在 Windows 上查看它，它看起来就像任何其他目录一样。然而，当你在 Finder 中查看它时，它看起来像一个单一文件。

你在几乎任何 Objective-C 程序中会使用的两种包是框架和应用程序。它们都包含一些可执行代码（程序或共享库）以及一组资源。

确切的布局取决于系统。GNUstep 使用较旧的 NeXT 风格包布局，而 OS X 使用稍微简单的一种。你可以很容易地生成同时具有 GNUstep 和 Cocoa 布局的包，从而允许同一个应用程序包在系统之间可移植，无需重新编译。

你可以通过向 `NSBundle` 发送 `+mainBundle` 消息来获取应用程序的主包。这是一个用于封装包的类。它会跟踪所有动态加载的包。

包天生支持本地化。资源针对每个语言环境存储在不同的子目录中，并可按需加载。`-pathForResource:ofType:` 方法将返回
Note: 命令行工具通常不存储在包中。不过，它们仍然有一个主包对象。该对象的路径是包含主可执行文件的目录。

包中资源目录的指定扩展名的命名资源的本地化版本。

你可以在代码中使用此方法来获取存储在应用程序包或任何已加载包中的资源文件的本地化版本。如果你的代码位于框架中，你可能希望从框架包中获取资源。这比从主包获取代码稍微复杂一些。

`+bundleForClass:` 方法将为你提供包含指定类代码的包。如果你认为未来可能会将类移动到框架中，那么在加载资源时使用此方法是个好主意。

### 在系统位置查找文件

```
NSArray *dirs =
    NSSearchPathForDirectoriesInDomains(
        NSLibraryDirectory,
        NSAllDomainsMask,
        YES);
```

From: frameworkLoader.m

在 OS X 上，文件系统布局定义得相当明确。你可能可以硬编码路径并期望一切正常。如果你将代码移植到其他平台，你会发现事情会严重出错。

这是 OpenStep 程序员经常遇到的问题之一。例如，在 Solaris、OPENSTEP 和 Windows NT 之间移植代码，需要为每个平台更改大量硬编码路径。

在 Apple 收购 NeXT 后，他们发布了带有 Mac OS 兼容层和名为 Rhapsody 的新用户界面的 OPENSTEP 新版本。这使用了与 OPENSTEP 相同的 NeXT 文件系统层次结构，根目录中完整包含了一个 /NeXT 文件夹，其中包含层次结构中非 UNIX 类的部分。

随着 Rhapsody DR2 的推出，Apple 对目录布局做了一些重大更改，并引入了现在 OS X 用户所熟悉的布局。为了方便生活，并支持不久后即被停产的 Yellow Box (Cocoa) for Windows 产品，他们引入了 NSSearchPathForDirectoriesInDomains() 函数。

此函数返回用于特定用途的目录数组。当你调用此函数时，第一个参数描述你想要的目录类型。这可能是应用程序目录、库目录等等。第二个参数是文件系统域。

OS X 像 OPENSTEP 一样，将文件系统层次结构划分为若干域，这些域的内容大致相同，但用途不同。这些域是有序的，因此你应该优先使用高优先级域中的文件。四个域如下：

- **用户** 此域位于用户的主目录中。此处的文件对用户私有，且完全由用户控制。
- **本地** 包含本地机器文件的域。在 OS X 中，这包括诸如 /Library 目录之类的内容，可由本地系统管理员修改。
- **网络** 在此域中看到任何内容都非常罕见。你不会在独立机器上，或在属于异构网络的机器上看到它。它用于由网络管理员控制的目录。
- **系统** 最后一个域包含系统文件。一般来说，你绝不应该向此域中的任何位置写入数据，尽管可以从中读取。你所做的任何修改可能会在用户下次更新系统时被还原。

并非每种类型的目录都存在于每个域中。例如，系统域中没有文档目录，如果有也说不通。

最后一个参数告诉函数是否在路径中展开波浪号。你几乎总是会在此处传递 YES。

frameworkLoader.m 示例展示了本章中我们所看到的几个要点。此示例加载一个命名的框架。因为框架是包，你可以使用 NSBundle 来加载它们。

此示例首先获取系统中所有库目录的列表。然后它按顺序查看这些目录，以测试每个目录中是否存在一个名为框架名并带有 .framework 扩展名的目录。

如果存在名称正确的内容，示例程序会指示 NSBundle 加载它。你可以使用此代码在运行时懒加载框架，而不是显式链接到它们。或者，你可以修改它以在库目录中查找应用程序的插件目录，在这种情况下，你应该查看 NSApplicationSupportDirectory。如果你将插件构建为包，你将以完全相同的方式加载它们。

```
NSArray *dirs =
    NSSearchPathForDirectoriesInDomains(
        NSLibraryDirectory,
        NSAllDomainsMask,
        YES);

for (NSString *dir in dirs)
{
    NSString *f =
        [[[dir stringByAppendingPathComponent: @"Frameworks"]
            stringByAppendingPathComponent: framework]
            stringByAppendingPathExtension: @"framework"];

// Check if the framework exists and is a
// directory.
BOOL isDir = NO;
if ([[fm fileExistsAtPath: f
        isDirectory: &isDir]
    && isDir)
{
    NSBundle *bundle =
        [NSBundle bundleWithPath: f];

    if ([bundle load])
    {
        NSLog(@"Loaded bundle %@", f);
        return YES;
    }
}
}
```

## 线程

最初的 NeXT 操作系统是建立在 Mach 之上的，就像 OS X 一样。Mach 从一开始就支持线程，是最早这样做的 UNIX 类系统之一。更近期，POSIX 线程 API 提供了一种跨平台的方式来创建和操作线程。

在 OS X 上，POSIX 线程是建立在 Mach 线程之上的，Objective-C 线程是建立在 POSIX 线程之上的。

你几乎肯定不想直接使用 Mach 线程——它们不太符合 UNIX 进程模型，而且正确使用比较棘手——但你可能希望直接使用一些 POSIX 线程函数。





### 创建线程

```
- (void)processInNewThread
{
    SEL sel = @selector(process:);
    [NSThread
     detachNewThreadSelector: sel
     toTarget: self
     withObject: nil];
}
```

From: thread.m

Objective-C 中的线程被封装在 NSThread 对象中。这些对象包装了 POSIX 线程并提供了一些便捷方法。

自 10.5 起，有两种创建新线程的方式。传统方式类似于创建 POSIX 线程的标准方法，而第二种方式旨在更符合 Java 程序员的习惯。

当你创建一个新的 POSIX 线程时，你会在新线程中调用一个带有 void* 参数的函数。当你使用 NSThread 创建新线程时，你会做类似的事情，即向对象发送消息，并将另一个对象作为参数。

更像 Java 的创建新线程的方式是子类化 NSThread 并重写 -main 方法。然后你可以创建线程对象的新实例，并向其发送 -start 消息以启动它。

当你创建一个新线程时，它没有就位的自动释放池，因此首先要做的最常见的事情是要么创建一个自动释放池，要么为线程创建一个新的运行循环。

在 Objective-C 中，创建新线程是一项相对昂贵的操作，C 语言中也是如此。进程必须从内核为新线程的栈获取一些新内存，创建用于调度它的所有用户空间和内核数据结构，并为线程本地存储映射一些额外空间。因此，一旦创建了线程，最好保留一段时间。

在线程中创建新的运行循环是一种很好的做法。然后你可以注册定时器触发，监视文件描述符以获取新数据，并在新线程中使用事件驱动的编程风格。

### 控制线程优先级

```
double oldPriority =
[NSThread threadPriority];
[NSThread setThreadPriority: 0];
[[NSThread mainThread]
setThreadPriority: 1];
```

From: threadPriority.m

NSThread 将 threadPriority 和 setThreadPriority 方法实现为类方法和实例方法。当发送给类时，它们控制当前线程的优先级。当发送给实例时，它们控制该对象封装的线程的优先级。

线程的优先级决定了它将获得多少 CPU 时间，以及在获得 CPU 访问权之间需要等待多长时间。使用较低级别的控制线程优先级的 POSIX API，你还可以设置调度策略。执行此操作的函数都是 POSIX 实时扩展的一部分，该扩展还提供信号队列等等。Objective-C API 尚未公开此功能。

此 API 设置的优先级是 0 到 1 之间的双精度浮点值。这些值将被缩放到调度器理解的某个整数范围，因此你应该记住，微小的差异会被舍入。

POSIX 规范为线程定义了两个竞争范围。线程的优先级定义了是否应允许其获得 CPU 时间的基准值，该值基于它已经获得了多少 CPU 时间以及距离上次获得 CPU 时间有多久进行缩放。竞争范围决定哪些线程竞争 CPU 时间。使用系统竞争范围时，线程与系统中所有其他线程竞争。使用进程竞争范围时，它只与同一进程拥有的线程竞争。

OS X 只实现了系统范围，这意味着高优先级线程会从较低优先级的其他进程中的线程那里抢占处理器时间。如果你将线程优先级设置为大于 0.5，请记住这可能会对系统其余部分产生不利影响。这仍然不会导致完全饥饿。在 OS X 10.6 中，最高线程优先级在纯 CPU 密集型任务中分配的 CPU 时间比最低优先级多出一倍多一点。大多数任务都涉及等待磁盘数据的一段时间。处于阻塞状态的线程无论其优先级如何都不会消耗任何 CPU 时间。

OS X 上的调度策略与传统的 UNIX 模型相矛盾，在该模型中，只有超级用户可以提高进程的优先级。有趣的是，OS X 最近版本中的线程优先级实际上对线程获得的 CPU 时间量的影响大于拥有它的进程的优先级。这意味着，虽然你不能提高进程的优先级，但你可以通过提高进程中所有线程的优先级来达到相同的效果。

阻止普通用户提高进程优先级的原始设计是为了防止一个用户获得不公平的 CPU 时间。OS X 系统倾向于单用户机器，因此这不那么成问题，但你仍然可以从同一用户拥有的更重要任务中夺走处理器时间。例如，实时视频捕获对性能敏感，如果你的程序决定将其优先级设置得足够高，导致捕获应用程序丢帧，用户可能会非常恼火。

设置线程优先级时要体谅他人。通常，你应该只使用 0 到 0.5 之间的范围。只有在别无选择的情况下，才将线程设置在默认级别以上。不要仅仅因为你正在做一些 CPU 密集型的事情并且希望它运行得快就这么做。

### 同步线程

```
static NSLock *lock;
static NSMutableArray *messages;

void recordLogMessage(NSString *msg)
{
    [lock lock];
    @try
    {
        [messages addObject: msg];
        NSLog(@"%@", msg);
    }
    @finally
    {
        [lock unlock];
    }
}
```

From: lock.m

你可以用几种方式同步两个线程。执行此类同步的类都符合 NSLocking 协议。该协议定义了两个方法：-lock 和 -unlock。

最简单的锁类是 NSLock，它实现了互斥锁（mutex）。一次只有一个线程可以锁定它，因此向其发送 -lock 消息会导致任何其他向同一对象发送 -lock 消息的线程阻塞，直到你发送相应的 -unlock 消息。

这对于保护短的临界区很有用。对于较长的临界区，NSRecursiveLock 通常更有用。如果你在同一线程中向 NSLock 发送两个 -lock 消息，你就会发生死锁。只要你发送相同数量的 -unlock 消息，你就可以向 NSRecursiveLock 发送任意数量的 -lock 消息。这在可能从已获取锁的代码以及未获取锁的代码调用的方法中很有用。

传统上，这些类的问题是它们与异常处理集成不佳。如果你获取了锁，然后调用了抛出异常的东西，你就会遇到问题。锁永远不会被释放。

当 Apple 引入新的异常处理关键字时，他们还引入了 @synchronized。这将在任意对象上加锁，并确保如果抛出异常，锁会被释放。

一般来说，使用这个关键字是个坏主意。虽然它让生活稍微轻松一些，并且 Java 程序员很熟悉，但其实现非常低效。它需要将锁与对象关联，并且即使在不理想的情况下也始终使用递归锁。你可以通过确保在 `@finally` 块中发送 `-unlock` 消息来达到相同的效果。

如果你确定被调用的方法或函数不会抛出异常，可以避免使用 `@try` 和 `@finally` 块，但使用 GNU 和 Modern Apple 运行时时，它们没有运行时开销。

### 存储线程特定数据

```
NSMutableDictionary *threadDict =
[[NSThread currentThread] threadDictionary];
[threadDict setObject: @"default"
forKey: @"NewKey"];
```

From: threadDict.m

一旦你有了数据线程，你通常希望将一些数据私有地存储到线程中。Cocoa 中的一个示例是当前图形上下文，它必须可供任何正在绘制的代码使用，但不能在线程之间共享。

通常，你使用 `pthread_setspecific()` 函数来实现这一点，该函数存储与当前线程关联的指针。





这通常通过将内存区域的地址存储在寄存器中，并为每个线程特定数据使用从该区域起始位置的固定偏移量来实现。这意味着你需要为每个线程中的每个线程本地指针预留空间，即使你只将其中一个设置为非 NULL 值。

如果 Cocoa 以这种方式存储图形上下文，那么每个线程都需要一个字的空间，尽管大多数程序只在一个或可能两个线程中需要有效的图形上下文。

解决这个问题的方法是 **线程字典**。这是一个与线程关联的可变字典。你只需要每个线程一个字来存储这个指针，但你可以在其中存储任意数量的对象。只有拥有给定键关联值的线程才需要预留空间来存储它。

通过向当前线程发送 -threadDictionary 消息来访问线程字典。然后你可以像操作其他字典一样操作它。当线程退出时，字典会被销毁。因为字典会保留其参数，这意味着任何仅由线程字典引用的对象将在其析构函数运行后被释放。

你可以利用此机制在线程退出时运行代码，但不推荐这样做。线程在退出前会发布 NSThreadWillExitNotification 通知，因此如果你想运行一些清理代码，只需观察此通知即可。

注意：在大多数平台上，你可以使用 __thread 关键字，这是一个 GCC 扩展，用于将变量存储在线程本地存储中。Darwin 加载器不支持线程本地节，因此在 OS X 上不可能实现。这可能很快就会改变，因为类似的功能已在即将发布的 C 和 C++ 标准版本中。

线程字典提供了一种在嵌套栈帧之间传递参数的好方法。有时你想要设置一些半全局状态，这些状态将在方法调用期间持续存在，并可从该作用域内的所有方法访问。

经典的 Cocoa 示例是图形上下文对象，它在视图层次结构的根处设置，然后由所有嵌套调用修改和使用。在 LanguageKit 中，我使用相同的模式来允许 AST 节点访问编译器对象。在这两种情况下，缺乏紧密耦合意味着相同的方法——在同一对象上——可以在两个不同的线程中调用，使用不同的上下文。

### 等待条件

```
19  -(void)addToQueue
20  {
21      [condition lock];
22      queueSize++;
23      [condition signal];
24      [condition unlock];
25  }
26
27  -(void)main
28  {
29      while (1)
30      {
31          id pool = [NSAutoreleasePool new];
32          [condition lock];
33          while (queueSize == 0)
34          {
35              [condition wait];
36          }
37          queueSize--;
38          [condition unlock];
39          NSLog(@"Processed data from queue");
40          [pool release];
41      }
42  }
```

*来自: condition.m*

很多时候，你希望一个线程休眠，并在另一个线程执行某些操作时唤醒。POSIX 线程 API 为此提供了条件变量。

条件变量与互斥锁配对。当你等待条件变量时，首先获取互斥锁，然后原子地释放它并在条件变量上休眠。当条件变量被发出信号时，你会醒来并原子地重新获取互斥锁。你可以将条件变量视为在线程之间传递互斥锁的一种方式。

OpenStep 规范中包含一个封装此低级原语的类：NSConditionLock。与 POSIX 版本不同，POSIX 版本需要在每次调用时关联一个互斥锁，而这个类包含自己的互斥锁并实现 NSLocking 协议。

这意味着你可以将条件锁用作锁，尽管这样做会很浪费。除了锁之外，条件锁还有一个关联的整数变量，表示条件。当你在条件锁上休眠时，可以指定一个值。你的线程将不会被唤醒，直到条件锁使用此值发出信号。

当你等待的条件是整数值时，条件锁非常方便，但在其他情况下则不太方便。通常，你希望当对象进入特定状态时唤醒线程。使用低级 POSIX 函数这很容易，因为它们期望你自己测试条件，但使用 NSConditionLock 则不太容易。

为解决这个问题，Apple 引入了 NSCondition 类。这是 POSIX 互斥锁和条件变量的简单封装。你可以对其加锁，在释放锁的同时在其上休眠，然后从另一个线程发出信号以唤醒它。

在 NSCondition 上休眠后醒来时，条件对象将被锁定。你必须测试你的条件，然后要么解锁条件对象，要么重新进入休眠。

在几乎所有使用条件变量的情况下，你都会使用相同的模式。通常，它们允许你在线程之间建立生产者-消费者关系。消费者线程需要休眠，直到有数据等待它。生产者线程需要在有数据时唤醒消费者线程。

本节开头的示例展示了一个类中的两个方法。addToQueue 方法预期由生产者线程调用，而 main 方法实现了消费者线程。

消费者线程代码展示了线程对象的几个重要特征。它没有使用 NSRunLoop，而是实现了自己的运行循环，一个无限循环，并在每次迭代时显式创建和销毁自动释放池。在每次迭代中，它首先锁定条件，然后，如果没有数据等待，就释放锁并休眠。

然后，生产者线程可以获取锁并发出条件信号。当这种情况发生时，消费者线程将准备好在锁可用时立即唤醒。生产者通过释放锁来允许此操作。

然后，消费者线程获取下一段要处理的数据并释放锁。在此示例中，递增和递减共享变量被用作向共享数据结构添加数据的代理。

注意：从条件变量唤醒线程所需的操作序列代价相当高，因此如果可能，最好避免使用。对于两个线程之间的通信，我通常更喜欢使用无锁环形缓冲区，在空闲一段时间后切换到锁定模式。Apple 的 Grand Central Dispatch 在内部实现了此模型，因此你可以使用它而无需自己编写环形缓冲区代码。

## 块与 Grand Central

Objective-C 最近添加的特性之一是对块（也称为闭包）的支持。块是 Smalltalk 的一部分，但出于多种原因在 Objective-C 中被省略。Smalltalk 使用它们进行流程控制，而 Objective-C 继承了 C 语言的流程控制原语，因此不需要它们。编译器和运行时库的额外复杂性，加上速度损失，意味着它们最初并不是 Objective-C 的高优先级。

闭包是可以在某个其他作用域内创建并可以引用该作用域内变量的函数。通常，函数可以引用三种东西：全局变量、参数和局部变量。它只能存在于全局作用域。相比之下，块可以在函数内部，甚至在另一个块内部声明。它可以引用块声明位置可见的任何变量。

### 将变量绑定到块

```
int (^add)(int, int) =
^(int a, int b)
{
    return a + b;
};
```

*来自: blockScope.m*

你可以将函数视为块的一种特殊情况。从概念上讲，函数是在全局作用域中声明的块。它们的实现方式略有不同，但在这种情况下差异非常小。

因此，块的最简单情况等同于函数。它接受一些参数，产生一些输出，并且不引用其自身作用域之外的任何内容。本节开头的代码片段展示了这种块的示例。此声明位于全局作用域，看起来像是函数声明的这种非常冗长的形式。

下一种块引用了声明它的函数作用域中的内容。你可以在 blockScope.m 的其余部分看到这种块。

此块引用了两个变量。counter 是一个静态变量，这意味着它存储在从程序映像映射的某些内存中，



**注意：** 虽然程序员只能接触到一种类型的块，但在实现中有两种。你可以通过检查 `isa` 指针来确定你拥有哪种块，尽管公共 API 不保证这一点，并且可能会在不通知的情况下更改。如果你创建的块不引用除其参数或全局变量以外的任何内容，那么该块是静态分配的，每次概念上创建它时，你都会得到指向同一对象的指针。如果你创建的块引用了栈上的内容，那么块运行时会在每次创建它时在堆上创建其新副本。

就像全局变量一样。块中对此的引用将像对任何其他静态或全局变量的引用一样工作；该变量只有一个副本。

另一个变量 `c` 是局部变量。它在 `getCounter()` 函数中分配在栈上。当该函数返回时，变量被销毁。块仍然存在，但它引用的是变量的副本。这意味着块内的 `c` 始终包含创建块时 `c` 的值。你可以在输出中看到此工作原理。每个块都会打印其创建时的计数器值和当前值。

```
void /*getCounter(void)*/(void)
{
    static int counter;
    int c = counter;
    void /*(^Block)(void)*/ = ^(void)
    {
        printf("current: %d ", counter);
        printf("old: %d\n", c);
    };
    counter++;
    return Block_copy(block);
}

int main(void)
{
    void (^block)(void) = getCounter();
    block(); block();
    void (^block2)(void) = getCounter();
    block2(); block2();
    block();
    return 0;
}
```

来自：blockScope.m

```
1 current: 1 old: 0
2 current: 1 old: 0
3 current: 2 old: 1
4 current: 2 old: 1
5 current: 2 old: 0
6 current: 2 old: 0
```

来自 blockScope.m 的输出：

传统闭包引用的是封闭作用域中的实际变量，而不是副本。你可以通过使用 __block 限定符声明变量来获得此行为。此实现非常复杂。变量会从栈移动到堆内存中带引用计数的内存块。这意味着对它的每个引用都将指向同一个变量。blockCapture.m 示例演示了这一点。blockCapture.m 函数创建两个关联的计数器。

```
typedef int(^counter_t)(void);

void linkedCounters(counter_t *a, counter_t *b)
{
    __block int c = 0;

    *a = ^(void) { return c++; };
    *b = ^(void) { return ++c; };

    *b = _block_copy(*b);
    *a = _block_copy(*a);

    c++;
}

int main(void)
{
    counter_t pre, post;

    linkedCounters(&post, &pre);

    printf("%d %d, %d, %d\n",
        pre(), post(), pre(), post());

    return 0;
}
```

来自：blockCapture.m

这两个计数器都引用内存中的同一个变量：一个先返回再递增；另一个先递增再返回。当你运行此程序时，你会发现调用一个块会影响下次调用另一个块时的返回值。

```
2, 4, 4
```

来自 blockCapture.m 的输出：

下次调用 linkedCounters() 函数时，你将得到一对新的块，它们引用一个新的计数器变量。请注意 static 和 __block 存储限定符之间的区别。两者效果相似，都会将变量移出栈，并使其生存时间长于函数，但它们的工作方式非常不同。当你将变量声明为 static 时，对它的每个引用都将指向同一块内存。当你将变量声明为 __block 时，来自同一作用域的每个引用都将指向同一块内存，但每次进入声明它的作用域时，你都会得到一个新副本。

### 使用块管理内存

```
__block int counter;
int(^block)(void) =
^{void { return counter++; };
block(); // block return;
_block_release(block);
```

来自：blockMemory.m

Cocoa 中的内存管理传统上使用引用计数。块的工作方式相同。有两个函数控制块的引用计数。_Block_copy() 函数增加其引用计数，而 _Block_release() 函数减少它。

第一个函数不命名为 _Block_retain()，以明确返回的块可能不是作为参数传递的块。在某些情况下，块可能最初分配在栈上，然后在被复制时复制到堆上。

在 Objective-C 中，你也可以向块发送消息，就像向任何其他对象一样。事实上，你可以向块发送任何消息，但它们只响应少数几个。如果你向块发送任何消息，编译器不会发出警告，但你会得到运行时异常。

被块引用的变量的内存管理可能更难以理解。blockRetain.m 示例展示了两个都引用对象的块。第一个获取对象指针的副本，第二个因为 _Block 存储限定符而获取共享引用。

当你保留持有对象指针副本的块时，该对象也会被隐式自动保留。请注意，这只发生一次。当你保留块

```
id a = [@"a" mutableCopy];
__block id b = [@"b" mutableCopy];
unsigned long(__refcountTA) = (^)
{
    return (a retainCount);
};
unsigned long(__refcountB) = (^)
{
    return (b retainCount);
};
printf("%d %d\n", refcountA(), refcountB());
refcountA = Block_copy(refcountA);
refcountB = Block_copy(refcountB);
printf("%d %ld\n", refcountA(), refcountB());
[refcountTA release]; [refcountB release];
printf("%d %ld %ld\n", [a retainCount], [b
retainCount]);
```

来自：blockRetain.m

```
1 1
2 1
3 1 1159221540608649675
```

来自 blockRetain.m 的输出：

第二个块的情况并非如此。此块已被释放，因此向其发送消息具有未定义行为。在此特定运行中，它从随机内存位置返回了一些数据。或者它可能会崩溃。

你有责任确保只要有一个或多个块持续存在，对象就保持有效。这很难做到正确，因为与对象不同，块没有注册清理代码的方法。当块引用其他指针时，这也是一个问题。即使指针没有 __block 存储限定符，它引用的内存也不会被复制。这意味着你必须跟踪它，就像跟踪 C 中的任何其他内存一样，额外的复杂性是，包含对它引用的块可能会持续很长时间。

### 在后台执行操作

```
dispatch_queue_t q =
dispatch_get_global_queue(0,0);
__block int count;
dispatch_async(q, ^{void} { count++; });
sleep(1);
NSCAssert(count == 1,
@"Counter incremented in background");
```

来自：libdispatch.m

如果你在 OS X 10.6 上使用 Cocoa，或在 FreeBSD 上使用 GNUstep，则可以选择使用 libdispatch（Apple 将其品牌化为 Grand Central Dispatch）进行并发处理。此库由 Apple 编写并在 Apache 2 许可证下发布。如果你使用 libdispatch，你不手动管理线程，而是管理队列。

工作队列执行代码和数据的工作单元。有两种队列：并发队列和 FIFO 队列。并发队列会按添加到队列的顺序开始执行工作单元，但可能会同时执行多个。FIFO 队列会在每个单元完成后才开始下一个。

队列与线程不存在 1:1 映射。并发队列可能在多个线程上执行，一个线程可能运行来自多个队列的工作单元。要使用的最佳线程数由内核根据核心数量和系统负载确定。

线程之间的上下文切换代价相对较高。它显然至少需要和 setjmp() 一样多的开销，因为需要保存当前 CPU 状态并稍后恢复，但还有一些不明显的开销。不同线程可能同时访问程序数据的不同部分，因此切换线程还会导致大量缓存和 TLB 未命中。

使用工作队列模型，单个线程可以从一个队列运行一个工作单元，然后从另一个队列运行一个，而无需在两个工作集之间不断切换。如果你有更多核心，可以提高并发度以利用它们，而无需增加上下文切换的数量。当系统繁忙时，你可以减少一个应用程序使用的线程数量，以便它可以使用



一个核心被有效地利用，而另一个应用程序则使用另一个核心。这一切都由 libdispatch 自动完成。

Grand Central 不依赖于块，但配合块使用会更加容易。在最简单的情况下，你只需将块推入工作队列并在后台执行它们。这就是本节开头示例所做的。它获取普通优先级默认队列的句柄，并将一个块推入其中。然后，只要有空闲 CPU 时间，队列就会在后台执行它。

### 创建自定义工作队列

```
dispatch_queue_t q =
_dispatch_queue_create("Example", 0);
block_invoke ^ {
    dispatch_async( ^{(void){ count++; }} );
    dispatch_async( ^{(void){ count++; }} );
    dispatch_async( ^{(void){ count++; }} );
    dispatch_async( ^{(void){ printf("%d\n", count) } );
    dispatch_async( ^{(void){ printf("%d\n", count) } );
});
```

From: libdispatch/FIFO.m

Grand Central 自带三个并发队列，默认已创建。这些队列分别在三个优先级别注册：低、默认和高。在这些队列上可并发运行的事务数量取决于系统负载和可用 CPU 核心数。你可以使用上一节中见过的 dispatch_get_global_queue() 函数获取其中一个队列的句柄。

创建新的并发队列没有意义。推入并发队列的块会按照推入的顺序开始执行，但它们可能以任意顺序完成，并且任意数量的块可能同时运行。

还有一个特殊的队列，旨在主线程上运行。你可以通过 dispatch_get_main_queue() 获取其引用。此队列在 OS X 10.6 上用于实现运行循环。

此队列是一个 FIFO 队列，你可能希望创建类似的队列。FIFO 队列类似于轻量级栅栏。它按顺序执行，一次一个块。线程与队列之间的关系是可变的。你的所有队列最终可能在独立线程上并发运行，或者全部在单个 OS 线程上执行，具体取决于各种因素。

你可以通过调用 dispatch_queue_create() 创建新的 FIFO 队列。当你有一系列需要按定义顺序执行，但与程序其余部分大部分独立的任务时，这很有用。这有助于减少对显式同步的需求。

本章开头的示例将三个递增计数器的块和一个打印其最终值的块推入了一个新队列。这些块都有关联；按错误顺序执行它们是个非常糟糕的主意。使用这种方法，它们相互之间按保证顺序执行，但不相对于程序的其余部分。这意味着你不需要在 **计数器** 变量周围加锁，除非你计划从队列外部访问它。

此页故意留空

## 通知

Objective-C 鼓励松耦合，Foundation 框架中没有什么比 *通知* 机制更能体现这一点了。通知是为任意数量的监听器实现回调的一种简单方式。

你可以监听特定名称的通知、来自特定对象的通知，或两者兼有。通知本身带有发送者、名称和关联的字典，因此对象可以向监听通知的对象传递任意数量的信息。

如果你使用通知，就能非常轻松地复用你的类。与其期望每个想要监听你类事件的类都实现特定接口，不如直接发布通知。任意数量的类可以监听来自同一对象的通知，而你的类不需要实现任何存储对其引用的逻辑。

### 请求通知

```
- (void)notify: (NSNotification*)note
{
    NSLog(@"Received %@", note);
}

- (void)registerListener
{
    NSNotificationCenter *nc =
    [NSNotificationCenter defaultCenter];
    [nc addObserver: self
           selector: @selector(notify:)
           name: @"Example"
           object: nil];
}

- (void)dealloc
{
    NSNotificationCenter *nc =
    [NSNotificationCenter defaultCenter];
    [nc removeObserver: self];
    [super dealloc];
}
```

From: notify.m

要监听通知，你需要为你的线程的 NSNotificationCenter 对象注册感兴趣的通知。这是通知的路由点。当发布通知时，它会被发送到通知中心，然后由通知中心转发给所有感兴趣的一方。

大多数情况下，你将使用默认通知中心。可以为不同用途创建不同的通知中心，但最常见的是使用标准通知中心。这是通过向 NSNotificationCenter 发送 +defaultCenter 消息获得的。

要注册通知，你需要向中心发送 -addObserver:selector:name:object: 消息。注意此消息中的 selector 参数。单个对象可以在不同方法上接收不同的通知。这非常有用，因为这意味着你不需要测试收到的是什么类型的通知，并可以将不同的事件处理程序干净地分离到不同的方法中。

注册观察者时，对象或通知名称可以是 nil。这允许你注册接收特定对象发送的所有消息，或接收特定类型的所有通知，而不考虑其发送者。

这些主要用于调试。例如，你可以编写一个日志切面，监听特定类型的所有通知并记录发送者。

监听通知时需要记住的一件重要事情是，通知中心不会保留你的对象。如果你的对象在销毁时仍然注册了接收通知，那么下次发送这些通知时，你的程序将会崩溃。

为避免这种情况，请确保在 -dealloc 方法中向通知中心发送 -removeObserver: 消息。如果忘记此操作，崩溃将不明显。你会在回溯中看到很多奇怪的事情，包括通知中心。

### 发送通知

```
NSNotificationCenter *nc =
[NSNotificationCenter defaultCenter];
[nc postNotificationName:@"Example"
                  object:@"sender"
                userInfo:nil];
```

From: notify.m

发布通知比注册监听通知更容易。发布通知对象的标准方式是构建一个 NSNotification 对象，然后发送它。

实际上，我认为我从未见过这样做的代码。通知中心有一些便捷方法，可以在单个操作中构建并发布通知。

发送通知最常见的方式是 -postNotificationName:object:userInfo: 方法。还有一个简化版本，它省略了 userInfo: 参数，相当于将 nil 作为最后一个参数传递。

需要注意的是，对象——即通知的发送者——是作为参数指定的。这意味着可以发布声称来自另一个对象的通知。这意味着，例如，外观或 C 代码可以代表其他对象发送通知。

### 入队通知

```
NSNotificationQueue *nq =
[NSNotificationQueue defaultQueue];
NSNotification *note = [NSNotification
notificationWithName:@"Example"
object:@{@"sender":}];
[nq enqueueNotification:note
        postingStyle:NSPostWhenIdle];
[[NSRunLoop currentRunLoop] run];
```

From: notify.m

有时，你的代码可能会生成大量通知，或者生成不需要立即处理的通知。NSNotificationQueue 类解决了这两个问题。

通知队列既可以延迟通知的传递，也可以合并它们。与 NSNotificationCenter 不同，队列没有构建通知的便捷方法，你必须自己完成。然后使用三种发布样式之一发布通知。

在此示例中，通知的传递被延迟，直到运行循环中没有其他事件。定时器和文件描述符上数据就绪优先级更高。或者，你可以在下一次运行循环迭代中发布，或立即发布。

如果你发送大量相同类型的通知，缓存通知对象是个好主意。传递相同的对象



反复向通知队列发送通知的代价很低，它可以自动仅发送一次通知。

如果你使用较长的方法来排队通知，其中一个参数是 coalesceMask:，它决定了通知应如何合并。你可以合并同名通知、同一发送者的通知，或两者兼顾。

合并（Coalescing）与 NSPostWhenIdle 发布方式配合使用效果最佳。当你的代码忙碌时，可以多次发送相同的通知；然后，当没有其他事件需要处理时，通知队列只会发布一份通知副本。这非常适合触发一些低优先级记账工作的代码片段。

### 在应用程序之间发送通知

```
[c addObserver: self
selector: @selector(myProcessStarted:)
name: ProcessDidStart
object: nil
suspensionBehavior: NSNotificationSuspensionBehaviorHold];
```

来自：distributedNotify.m

通知提供的松散耦合非常有用，因此在 Foundation 框架中对其进行了扩展，以提供一种（简单的）应用程序间通信机制。NSDistributedNotificationCenter 类是 NSNotificationCenter 的子类，可将通知广播到其他应用程序。此扩展需要一些更改。普通通知有一个关联的发送者，即指向某个对象的指针。在具有不同地址空间的进程中，指向对象的指针并不特别有用，因此分布式通知使用字符串作为发送者。这可以是你喜欢的任何内容，但通常是应用程序名称。

通知可以关联字典。在应用程序内部，这些字典可以包含任何对象，但对于广播，它们仅限于可以存储在属性列表中的对象（参见第 9 章）。

注意：在 OS X 上，只有一种分布式通知中心，它将通知发送到与发送者使用相同用户 ID 运行的应用程序。GNUstep 提供了另外两种，一种用于与计算机上的所有应用程序通信（无论用户是谁），另一种用于在本地网络上广播通知。

分布式通知的传递语义也有些不同。当你发布一个（普通）通知时，它是同步传递的。发送对象已经控制了 CPU。其方法的栈帧位于栈顶，它可以自由地将程序流程委托给通知中心，然后由通知中心将其委托给通知监听器。

使用分布式通知时，情况并非如此。你不能只是在函数执行中途打断另一个进程正在做的任何事情¹，因此你必须等待一个合适的时点。

¹嗯，你可以；信号确实如此，但从信号处理程序中能做的事情相当有限。

分布式通知通过与运行循环交互来处理此问题。要接收分布式通知，你必须使用 NSRunLoop。distributedNotify.m 示例是一个简单程序，每当启动其新实例时就会写入一条日志消息。

该类的 -init 方法完成所有实际工作。首先，它为分布式通知注册一个观察者。对象为 nil，因此它将从任何发送者接收此通知。然后，它构建通知。用户信息字典包含一个键值对，用于存储进程 ID。

发布通知后，它启动运行循环。程序随后将处于阻塞状态，直到发生某些运行循环事件。该程序中只定义了一个事件的处理程序，因此它所做的就是每当发布 ProcessDidStart 通知时接收 -newCopyStarted: 消息，而这只有在运行此程序的另一个副本时才会发生。

```
- (id)init
{
    NSDistributedNotificationCenter *c =
    [NSDistributedNotificationCenter
     defaultCenter];

    [c addObserver: self
          selector: @selector(newCopyStarted:)
            name: ProcessDidStart
          object: nil
    suspensionBehavior:NSNotificationSuspensionBehaviorHold];

    NSProcessInfo *pInfo =
    [NSProcessInfo processInfo];
    NSString *pid = [NSString stringWithInt:
                     [pInfo processIdentifier]];
    NSDictionary *userInfo =
    [NSDictionary dictionaryWithObject: pid
                                forKey: @"pid"];

    [c postNotificationName: ProcessDidStart
                     object: [NSProcessInfo processName]
                   userInfo: userInfo
                     options: 0];
    [[NSRunLoop currentRunLoop] run];
}
```

来自：distributed/Notify.m

如果你编译并运行此示例，你会看到它接收到自己的通知，因此它会告诉你它已启动。如果你运行另一个副本，你将从每个运行实例收到一条日志消息，告知你有新实例。

这是一个相当简单的示例，但使用分布式通知处理更复杂的事件很容易。例如，我在 XMPPKit 中使用它们，在用户更改在线状态时通知所有运行的应用程序。其他程序会监听此事件，并可以将新状态消息推送到微博网站。

## 网络访问

编写网络感知型应用程序的标准跨平台方式是 Berkeley Sockets API。它是作为开发 TCP/IP 的同一资助项目的一部分编写的，并设计为与协议无关。

大多数语言都有此 API 的实现。在 Objective-C 中，你一如既往地可以自由使用 C 版本，它提供了低级接口的全部功能。

然而，大多数时候，这需要付出大量努力却收益甚微。Foundation 框架提供了几个类，使编写网络应用程序更加容易。使用这些抽象有时会让你失去一些低级 API 的功能，但不多。

### 封装 C 套接字

```
return
[[NSFileHandle alloc]
initWithFileDescriptor: s
closeOnDealloc: YES]
autorelease];
```

来自：NSFileHandle+Socket.m

我们在第 13 章中简要介绍了 NSFileHandle 类，并提到它封装了一个文件描述符。套接字 API 是基于 UNIX“一切皆文件（即使不合理也一样）”模型设计的，因此套接字也是文件描述符。你可以使用与任何其他文件描述符相同的函数调用来读取和写入套接字。

你也可以使用 NSFileHandle 来封装套接字。这样你可以使用低级 API 创建完全符合你规格的套接字，然后使用更抽象的方式与创建的套接字进行交互。如果你需要使用高级 API 未方便暴露的任何低级套接字 API 部分，那么这是你可以使用的唯一解决方案。在其他情况下，它通常仍然是最方便的方法。

将套接字封装在文件描述符对象中的最大优势是，你可以轻松地将其与运行循环集成。这让你可以非常轻松地编写事件驱动的套接字代码。另一个巨大优势是，你可以为套接字使用 Objective-C 引用计数。如果在创建 NSFileHandle 时将 YES 作为 closeOnDealloc: 参数的值传递，那么当对象被释放时，文件描述符将被关闭。

注意：请记住，Objective-C 的目标是让 C 程序员的生活更轻松。不要仅仅为了使用而使用 Objective-C API，只有当它们作为解决你特定问题的方案比 C API 更合理时才使用它们。使用仅仅是 C API 简单包装器的 Objective-C API 会增加开销和复杂性，但不会让你的代码更易于维护。

如果你向对象发送 -waitForDataInBackgroundAndNotify 消息，它将被添加到运行循环轮询的文件描述符列表中。在下一次运行循环迭代时，如果有数据等待，则 NSFileHandle 对象将发布一条通知。如果你已为此通知注册了处理程序，则可以读取新数据。

此方法的文档有些误导。它声称此方法会创建另一个线程。实际上，在 OS X 上，运行循环使用 kqueue() API，调用此

¹GNUstep 可能会改用 poll() 或 select()。





该方法只是向其等待的列表中添加另一个文件描述符。在 OS X 10.6 中，这是使用 Grand Central Dispatch 来发布通知实现的，但核心功能相同。

另一个最终优势是，你无需再考虑缓冲区。当从套接字读取数据时，通常需要分配一个缓冲区，然后将指针传递给 read() 或 recv() 系统调用。使用文件描述符对象，你读取 NSData 实例。

如果你要编写大量字符串，则可以考虑为 NSString 添加一个分类，提供 -writeUTF8String: 和 -readUTF8String 方法，或为你的协议使用的编码提供等效方法，从而允许直接获取和发送字符串。

### 连接到服务器

```
6 NSInputStream *in;
7 NSOutputStream *out;
8 NSHost *host = [NSHost hostWithName:
9 @"example.com"];
10 [NSStream getStreamsToHost: host
11 port: 80
12 inputStream: &in
13 outputStream: &out];
14 [in open];
```

来自：nstream.m

Objective-C 提供了一组类似 Java 的流类用于网络通信，以及底层 UNIX 接口。不幸的是，流版本并不特别有用。它们没有提供一种干净的方法来添加过滤器（如压缩）或在连接中途协商加密，而许多现代协议都需要此功能。

然而，最令人沮丧的限制是，它们不易支持 SRV 记录。这些是 DNS 记录，用于宣传服务到端口的映射，以及主机名到 IP 地址的映射。它们被 DNS-SD 使用，但 IP 地址短缺使得它们在公共互联网的分层 DNS 中越来越常见。

如果在 OS X 上使用 POSIX getaddrinfo() 函数查找服务器地址，则需提供主机名和服务。系统随后将这些映射到任何受支持协议上的网络地址和端口号。

构建 NSStream 时，必须将端口号指定为整数。这意味着它在任何使用 DNS SRV 记录的服务上都会失败。但是，如果使用 getaddrinfo() 然后将生成的套接字封装在 NSFileHandle 中，则可以正常工作。在 ÉtoileFoundation 中，我们为 NSFileHandle 提供了一个分类，允许你直接从主机名和协议名创建文件句柄，封装此调用。

```
16  hints.ai_family = PF_UNSPEC;
17  hints.ai_socktype = SOCK_STREAM;
18  //Ask for a stream address
19  error = getaddrinfo(server, service, &hints, &
20  res0);
21  if (error) { return nil; }
22
23  int s = -1;
24  for (struct addrinfo *res = res0;
25      res != NULL && s < 0 ;
26      res = res->ai_next)
27  {
28      s = socket(res->ai_family, res->ai_socktype,
29          res->ai_protocol);
30      //If the socket failed, try the next address
31      if (s < 0) { continue; }
32
33      //If the connection failed, try the next
34      address
35      if (connect(s, res->ai_addr, res->ai_addrlen) <
36          0)
37      {
38          close(s);
39          s = -1;
40          continue;
41      }
42  }
43  freeaddrinfo(res0);
```

来自：NSFileHandle+Socket.m

此分类在 NSFileHandle+Socket.m 示例中演示。当你调用 getaddrinfo() 时，需以 C 字符串形式提供服务器和服务类型，以及一组指示所需套接字类型的提示。随后你会得到一个 `addrinfo` 结构体数组，包含构建已连接套接字所需的信息。这些结构体按解析器认为最佳的顺序排列，因此你通常逐个尝试，直到找到可用的一个。如果同时具有 IPv6 和 v4 连接，且有指向两者的 DNS 条目，则此代码会同时尝试两者。

### 在网络上共享对象

```
NSMutableDictionary *object =
    [NSMutableDictionary new];
NSInvocation *invocation =
    [NSInvocation new];
[[conn setRootObject:object];
    [conn registerName: @"sharedDict"]]
if {
    [[NSRunLoop currentRunLoop] run];
}
```

来自：doPublish.m

Objective-C 最强大且最不被充分利用的部分之一是 *分布式对象* 系统。如果你向对象发送消息，而该对象不理解如何处理它，则它会接收到一条 **-forwardInvocation:** 消息，其中包含封装消息作为参数的对象。

与 Objective-C 中的其他事物一样，你可以内省此对象。它会告诉你选择器、参数数量以及所有参数的类型和值。

Foundation 框架包含一个名为 NSDistantObject 的类，它利用了这一机制。远程对象是一个代理，用于将消息转发给远端对象。远端对象可以位于不同进程，甚至不同计算机上。

如果将对象作为参数传递给发送到远程对象的消息，则这些对象可能会被复制，或者在远端创建一个远程代理，将消息转发回来。

使用分布式对象非常简单。任何使用它们的程序都有两部分：客户端和服务器。服务器向其他进程提供对象，客户端连接到服务器并访问它们。

默认情况下，对象仅在本地计算机上共享。要跨网络共享它们，注册对象时必须使用 NSSocketPortNameServer。

```
NSMutableDictionary *object = (id)NSConnection
    rootProxyForConnectionWithRegisteredName:
    @"sharedDict";     host: nil];

NSLog(@"object: %@", object);
    [object setObject: @"A Value"
        forKey: @"Key"];
NSLog(@"object: %@", object);
```

来自：doAccess.m

本章开头的示例展示了一个在进程间共享 NSMutableDictionary 实例的简单程序。请注意，必须使用 NSRunLoop 来提供分布式对象服务。分布式对象系统将用于通信的 IPC 通道（Mach 端口或套接字）添加到运行循环中。当另一个进程向该端口发送消息时，数据会通过该通道到达，DO 系统会收到通知。

随后它从接收到的数据构建一个 NSInvocation 并调用它，然后返回结果。

```
1 doAccess[85613:903] Object: {
2 }
3 doAccess[85613:903] Object: {
4 akey = aValue;
5 }
```

输出来自：doAccess.m

### 查找网络对等体

```
NSProcessInfo *pi = [NSProcessInfo processInfo];
NSString *name =
[[NSString stringWithFormat: @"%@/%@",
[pi hostName],
NSFullUserName()];

NSNetService *service =
[[NSNetService alloc]
initWithDomain: @""
type: type
name: name
port: 123];

[service publish];

NSNetServiceBrowser *sb =
[[NSNetServiceBrowser new];
[sb setDelegate: self];
[sb searchForServiceOfType: type
inDomain: @""];
```

来自：netservice.m

多年来，许多协议一直用于在本地网络上查找服务。NetBIOS 和 AppleTalk 在 90 年代中期之前都曾在本地网络上很常见，之后开始被 TCP/IP 取代。

TCP/IP 协议栈未包含任何用于此目的的内容。最接近的是广播地址。如果向广播地址发送数据包，则它会发送到本地段上的每个人。这有很多问题；它仅在本地物理段上有效，在现代交换网络上效率低下，且是一种非常底层的方法。

IETF 的 ZeroConf 工作组提出多播 DNS（mDNS）作为此问题的解决方案。DNS 是发布映射的一种可扩展方式。它最常用于从主机名到 IP 地址的映射，但也可用于电话号码、地理位置信息以及许多其他事物。

使用 mDNS 时，单个计算机可以在本地域中发布 DNS 记录。随后，这被用作 DNS 服务发现（DNS-SD）的基础，后者描述了一种通过 DNS 宣传任意服务的方式。你也可以将此标准与传统的分层 DNS 一起使用，但它与 mDNS 配合使用时最有用。

这两项标准的组合通常称为 Bonjour，并通过 NSNetService 类暴露给 Objective-C。这允许应用程序发布 DNS-SD 记录并查找特定服务的所有记录。

OS X 上有许多应用程序使用此功能。Safari 用它来共享书签；iChat 用它来查找无服务器消息的联系人；iTunes 用它来共享音乐；系统用它来查找共享文件夹和打印机。如果你正在编写任何类型的网络应用程序，使用 NSNetService 向对等体宣传可能会很有帮助。

当你宣传服务时，必须指定一个唯一名称。如果你正在使用分布式


objects，我们将在本章末尾介绍，然后你可以将其用作你正在提供的对象的名称，并忽略 Bonjour 系统的 DNS 相关底层实现。对于大多数事情，你发布的端口通常更有用，而名称将是你向用户展示的内容。

你使用 NSNetServiceBrowser 类来搜索对等体。正确使用它稍微有点棘手。发布服务是同步的；你向 NSNetService 实例发送 -publish 消息，服务就会被发布。搜索是异步的，并且需要一个活动的运行循环。

当你向浏览器发送搜索消息时，它将发送一个 DNS 请求。获取响应可能需要一段时间，而且你在搜索时可能不希望阻止用户做任何事情，因此此方法会立即返回。

当它收到响应时，此类将使用描述其找到的每个服务器的新 NSNetService 实例向其代理发送消息。然后它将继续监听，直到你向它发送 -stop 消息。

在很多情况下，你永远不会发送此消息。你可以让浏览器在进程生命周期内一直在后台运行，并在本地网络上出现新对等体时收到通知。然后你可以在用户界面中触发更新以显示新对等体。iTunes 等应用程序就是这样做的，在共享播放列表出现在网络上时将其添加到库中。

本页故意留空

## 调试 Objective-C

程序员分为两种：那些总能第一次就写出完美代码的人，和那些真实存在的人。如果你属于前者，可以跳过本章。如果你属于后者，那么有时你会尝试运行代码，发现它并不像预期那样完美运行。

这是一种令人恼火的经历，但当你能快速修复问题时，就会少很多恼火。在本章中，我们将探讨一些在 Objective-C 程序中定位 bug 原因的技术。

### 检查对象

```
@interface DebugObject : NSObject @end
@implementation DebugObject
- (NSString*)description
{
    return @"Not a very helpful message";
}
@end

void debug(id anObject) {}
```

来自：description.m

大多数时候，当你调试 Objective-C 程序时，你将使用 GNU 调试器（GDB），它对 Objective-C 有一些内置支持。如果你使用 Xcode，那么你是通过图形化前端使用 GDB。你可以从“运行”菜单访问命令行界面。这通常很有用，因为 Xcode 只为调试器最常用的功能提供 GUI，而不是所有功能。

GDB 中有两个特性使其非常适合 Objective-C。第一是它自带简单的 Objective-C 解析器和解释器，因此你可以在调试器中编写 Objective-C 表达式并以此方式检查变量。第二是 print-object 命令。

这会打印一个对象。它通过向对象发送 -description 消息来实现，该消息返回一个描述对象的 NSString。这意味着它仅适用于有效对象。如果你尝试对提前释放或内存已损坏的对象使用此命令，调试器要么会崩溃，要么会捕获段错误信号。

```
$ gdb ./a.out
(gdb) break debug
Breakpoint 1 at 0x100000e4d: file description.m,
line 10.
(gdb) r
Starting program: a.out
Breakpoint 1, debug (anObject=0x100111bc0) at
description.m:10
10 void debug(id anObject) {
(gdb) print anObject
$1 = (id) 0x100111bc0
(gdb) print-object anObject
<NSObject: 0x100111bc0>
(gdb) print-object [NSObject new]
<NSObject: 0x100111c30>
(gdb) print-object [anObject class]
DebugPrint
(gdb) print-object [anObject className]
(gdb) print-object anObject->isa
(gdb) print-object anObject
DebugObject
```

*输出来自：description.m*

此方法在 NSObject 中的默认实现只是打印类名和地址。各种其他标准对象以不同方式实现它。例如，集合类以属性列表格式打印其内容。此示例返回了一条非常无用的消息，但在你的代码中，你应该尝试提供更有用的内容。

### 识别内存问题

```
id pool = [NSAutoreleasePool new];
NSMutableString *str = [NSMutableString
stringWithString: @"example"];
[pool drain];
pool = [NSAutoreleasePool new];
NSSet *set = [NSSet setWithObject: str];
```

> 来自：prematureDealloc.m

Objective-C 中最常见的问题之一是提前释放。如果你在某处省略了 -retain 消息，那么你就会持有一个指针而不增加其引用计数。如果其他东西对它有引用，或者它被自动释放了，那么这个指针可以在很长一段时间内保持有效，然后突然变得无效。

当指针变得无效时，你通常会在 Mac 运行时的 objc_msgSend() 内部，或 GNU 运行时的 objc_msg_lookup() 内部获得崩溃。这是因为运行时试图查找处理消息的方法，但类指针现在指向某个无效的东西。

你可以在调试器中通过向上移动调用栈直到找到消息接收者，很容易地找到被释放的对象。你也可以使用 NSZombie 类。当设置 NSZombieEnable 环境变量时，对象不会被释放。相反，它们的类会被设置为 NSZombie，它只是在收到消息时记录一条消息。

```
$ gcc -framework Cocoa -g prematureDealloc.m &&
./a.out
Segmentation fault
$ gdb ./a.out
(gdb) r
Starting program: a.out
Program received signal EXC_BAD_ACCESS, Could not
access memory.
Reason: KERN_INVALID_ADDRESS at address: 0x0000000000000000
0x00007fff8296111e in objc_msgSend ()
(gdb) bt
#0  0x00007fff8296111e in objc_msgSend () at
#1  prematureDealloc.m:9
#2  NSSet *set = [NSSet setWithObject: str];
(gdb) print-object str
Program received signal EXC_BAD_ACCESS, Could not
access memory.
(gdb) print str
$2 = {
<NSString *> {
    isa = 0x700000000
    data fields = <No data fields>
}
(gdb) print-object str->isa
Cannot access memory at address 0x7a0000000
(gdb) quit
$ NSZombieEnabled=YES ./a.out
a.out[89571:903] -[CFString hash]: message
sent to deallocated instance 0x100112f00
```

输出来自：prematureDealloc.m

当然，找到对象只是问题的一部分。你还需要弄清楚它为什么被提前释放。通常，你可以通过查看相关源文件并检查所有 -retain 和 -release 消息来快速做到这一点。clang 的静态分析器部分可以（希望）自动完成此操作。如果这不起作用，那么尝试重写类的 -retain 和 -release 方法，在调试器中为它们添加断点，并查看它实际上在哪里被保留和释放。

### 监视异常

```
int throw(void)
{
    [NSException raise: @"ExampleException"
               format: @"Watch this!"];
}
```

来自：throw.m

如果你阅读 NSException 的文档，你会在 –raise 方法中看到这一点：

> > 引发异常的所有其他方法都会调用此方法，因此如果你正在调试异常，请在此处设置断点。

在 OS X 10.5 之前这是正确的，在 GNUstep 上仍然正确。不幸的是，在较新版本的 OS X 上这是不正确的，如果你想编写一个更改异常抛出行为的类别，这也会增加更多工作。

现在，OS X Foundation 中的各种异常抛出部分直接使用 @throw。这是一小点语法糖，它调用 objc_exception_throw() 函数。然后该函数调用展开库代码来运行 @finally 块中的所有代码并找到异常的正确处理程序。

```
(gdb) break [NSException raise]
Breakpoint 1 at 0x51eb85e1b4a14
(gdb) r
Starting program: a.out
2010-03-11 14:52:54.519 a.out[39782:a0f] ***
Terminating app due to uncaught exception 'NSException', reason: 'Watch this'
terminate called after throwing an instance of 'NSException'
Program received signal SIGABRT, Aborted.
0x00007fff81c3a6fe in __kill ()
(gdb) break objc_exception_throw
Breakpoint 2 at 0x7f8f296060da
Starting program: a.out
Breakpoint 2, 0x00007ff8296060da in objc_exception_throw ()
(gdb) bt
#0  0x00007ff8296060da in objc_exception_throw ()
#1  0x00007fff81f04267 in +[NSException raise: format:arguments:] ()
#2  0x00007fff81f0d1f4 in +[NSException raise: format:] ()
#3  0x0000000100000e09 in throwm () at throw.m:5
#4  0x0000000100000e0c in main () at throw.m:12
```

输出来自：throw.m

如果你在 objc_exception_throw() 上设置断点，那么你将


捕获所有异常，无论它们是如何抛出的。这还会捕获诸如 `@throw @"string"` 之类的内容；这些在 OS X 上不受官方支持，但仍然有效。

### 断言期望

```
@interface IgnoreAsserts : NSAssertionHandler
@end
@implementation IgnoreAsserts
- (void)handleFailureInFunction:(NSString*)functionName
    file:(NSString*)fileName
    lineNumber:(NSUInteger)line
    description:(NSString *)format, ...
{
    NSLog(@"Ignoring assert on line %d of %d() in %s",
            line, functionName, fileName);
}
@end

int main(void)
{
    [NSAutoreleasePool new];
    [[NSThread currentThread] threadDictionary]
        setObject: [[IgnoreAsserts new] autorelease]
            forKey: NSAssertionHandlerKey];
    NSCAssert(1 == 2, @"This might not be true");
    return 0;
}
```

来自：assert.m

在 C 代码中，标准库提供了一个 `assert()` 宏，当谓词参数求值为 false 时，它会记录一条消息并调用 `abort()`。Objective-C 版本稍微更有用一些。

Foundation 提供了两个宏，NSAssert() 和 NSCAssert()。如果你使用 C99（你应该使用），那么这些是可变参数宏，否则你需要使用变体，例如 NSAssert1()，它们接受固定数量的参数。NSAssert() 引用 self，因此只能在 Objective-C 方法体中使用；NSCAssert() 可以在 C 函数中使用。

与 C 变体不同，这些宏在断言为 false 时不会中止。相反，它们向每线程断言处理程序对象发送一条消息。该对象默认是 NSAssertionHandler 的实例，当你触发断言时会抛出 NSInternalInconsistencyException。你可以捕获此异常并恢复，但大多数情况下它会到达栈顶并导致程序中止。

如果你想要其他行为，可以创建 NSAssertionHandler 的自定义子类，并重写一个或两个断言处理方法。此示例忽略 C 函数中的断言，仅在遇到它们时记录一条消息。

```
$ ./a.out
a.out[4001:903] Ignoring assert on line 21 of
main in $
```

输出来自：assert.m

想要重写此行为相当罕见，但你可能有充分的理由这样做。最明显的原因之一是错误报告。当遇到断言时，意味着你的程序出了严重问题。你可能希望收集导致此问题的条件的一些信息并将其上传到错误跟踪系统，而不仅仅是崩溃。你可以通过定义 NS_BLOCK_ASSERTS 宏来禁用断言。这通常仅在性能关键代码中才值得这样做。通常，浪费一点 CPU 时间比继续在未定义状态下运行要好。

### 记录调试消息

```
- (void)log
{
    NSLog(@"%s:%d:%s (%d) Log message", __FILE__,
          __LINE__, __PRETTY_FUNCTION__, self);
}
```

我们在大量代码中已经使用了 NSLog() 函数。当你在终端中运行应用程序时，传递给 NSLog() 的消息会发送到标准错误流。在 OS X 上，图形应用程序中的 NSLog() 会将消息发送到系统控制台。在 Microsoft Windows 上，使用 GNUstep 时，它们会发送到系统事件监视器。NSLog() 函数写入一个格式字符串，前面带有日期、时间、进程名和进程 ID。当你在格式字符串中放入 %@ 格式说明符时，它使用与调试器完全相同的方法来获取对象的字符串表示。

注意：GNUstep Additions 框架提供了一组日志宏，即 NSDebugLog() 家族。这些宏包装了 NSLog()，但仅在用户默认值中设置特定值时才会记录日志。这些宏使得按方面或按框架轻松开启和关闭调试日志变得非常容易。

你还可以在构建格式字符串时使用编译器定义的特殊宏。__FILE__ 宏是一个包含当前源文件名的 C 字符串。__LINE__ 宏是一个包含当前行号的整数。最后，__PRETTY_FUNCTION__ 宏展开为一个包含当前输出方法或函数名的 C 字符串。

```
./a.out
2010-03-11 15:57:43.200 a.out[40861:903] nslog.m:9:- [Log log] ( <Log: 0x100112b70> ) Log message:
```

输出来自：nslog.m

本页故意留空

## Objective-C 运行时

正如我在本书开头所说，Objective-C 实现由两部分组成：编译器和运行时库。编译器获取源代码并将动态部分转换为对运行时库的调用。

运行时库是用 C 编写的，这意味着它是用 Objective-C 的一个子集编写的。运行时库的所有接口，包括由编译器生成的代码调用的接口，都对 Objective-C 代码可访问。

Objective-C 中所有动态内容都由运行时库实现。最明显的例子是消息发送。当你发送一条消息时，运行时负责决定由什么来处理它。这不是运行时库的唯一职责。它还处理语言的所有内省功能。它跟踪所有类和协议元数据，并将其暴露给程序员。

当你使用键值编码时，你（间接地）使用 Objective-C 运行时函数来查找接收器上的方法和实例变量。

### 按名称发送消息

```
id obj = [NSObject new];
SEL sel =
NSSelectorFromString(@"release");
IMP release = [obj methodForSelector: sel];
release(obj, sel);
```

来自：methodByName.m

Objective-C 方法是通过间接层调用的 C 函数。具体实现方式在不同运行时之间略有不同。在 NeXT 和 Apple 运行时中，简单的消息发送是使用 objc_msgSend() 函数实现的。

不幸的是，这不是你需要的唯一函数。该函数声明为返回 id，并适用于任何具有相同调用约定的方法。例如，在 Darwin/x86 上，对象指针在 eax 寄存器中返回。如果你返回浮点值，它在浮点寄存器中返回。如果你返回结构体，调用者中会为其分配空间，并将指针作为隐藏参数传递。

你必须记住调用 `objc_msgSend_stret()` 或 `objc_msgSend_fpret()` 之一。这相当混乱，因为这意味着你必须了解目标平台上的调用约定。

在 GNU 运行时中，这要简单得多。没有 `objc_msgSend()` 函数。相反，你可以调用 `objc_msg_lookup()`，然后在将其强制转换为正确类型后调用返回的函数指针。

在运行时之间可移植地做到这一点的最简单方法是使用 `NSObject` 上的 `-methodForSelector:` 方法。它返回一个指向你用于实现该方法的函数的指针，然后你可以调用它。它接受两个隐藏参数：接收器和选择器。

这几乎足以按名称调用方法。缺少的部分是将字符串转换为选择器的机制。`NSSelectorFromString()` 函数正好做到这一点。它接受一个 `NSString` 作为参数并返回一个选择器。然后你可以将其传递给 `-methodForSelector:`，并作为返回函数的第二个参数。

### 按名称查找类

```
Class nsview = NSClassFromString(@"NSView");
if (Nil == nsview)
{
    NSLog(@"Not linked against AppKit");
}
else
{
    id view = [nsview new];
    NSLog(@"View: %@", view);
}
```

来自：weakClass.m

运行时的职责之一是存储所有已加载类的表。你可以枚举此表，逐个查看每个类，或者可以使用它按名称查找类。

后者对于实现弱类引用特别有用。这些由 Modern Apple 运行时直接支持，但支持尚未通过语言暴露，因此不太有用。弱类引用的理念是你可以可选地使用一个类。

例如，你可能会在框架中编写一些使用 Foundation 类的代码，如果链接了 AppKit，则可以使用 AppKit 类。这样，该框架将在任何有 Foundation 实现的地方工作，但如果可用，则会利用 AppKit 功能。你还可以使用此机制来避免依赖


在第三方框架上。

```
$ gcc -framework Foundation -g -std=c99 weakClass.m -o ./a.out
$ ./a.out
$ gcc -framework Foundation -g -std=c99 weakClass.m && \
./a.out
a.out[51804:903] View: <NSView: 0x1001163b0>
```

输出来自：weakClass.m

注意当此示例与 Cocoa（它链接了 AppKit 和 Foundation）链接时，与仅链接 Foundation 时输出的差异。如果存在 NSView 类，则它会创建该类的一个实例。如果不存在，则它只会记录一条消息。

你也可以在必须与旧版本框架保持向后兼容的代码中使用此方法。如果使用此机制查找新类，则当它们不存在时，你会得到一个 nil 值，可以对其进行处理。

### 测试对象是否理解某个方法

```
SEL sel = @selector(delegateMethod:);
if ([delegate respondsToSelector: sel]) {
    [delegate delegateMethod: self];
}
```

来源：respondsToSelector.m

Objective-C 代码倾向于使用非正式协议。这些是委托可以选择实现的消息组。

当你编写使用它们的代码时，需要在发送之前测试类是否实际实现了该方法。

> 注意：这不完全正确。你可以直接在 @try 块中发送消息，并捕获如果它不理解该方法时抛出的异常。但是，考虑到抛出异常的开销，这不是一种推荐的方法。

幸运的是，这非常简单。NSObject 实现了 -respondsToSelector: 方法，用于测试接收者是否可以处理带有给定选择器的消息。

此方法不仅由 NSObject 实现，也是 NSObject 协议的一部分。其他根类也会实现它。这对于消息转发非常重要。

在 NSObject 中，此方法调用运行时函数 class_respondsToSelector()。在其他类中，实现方式不同。如果直接使用运行时函数，则代码会相当脆弱。

大多数时候，你想知道你将要发送消息的对象是否可以处理该消息，而不是它是否有处理该消息的方法。在某些语言（如 C++）中，这两者是相同的，但在 Objective-C 中它们是非常不同的概念。

当你向代理发送 -respondsToSelector: 消息时，它会测试实际对象是否有针对该选择器的方法。代理包装的对象可能是另一个代理，然后它会转发请求。你也可以通过向发送类发送 -conformsToProtocol: 消息来测试协议符合性。请注意，这只测试类是否被声明为采用了该协议。类可以采用协议而不实现其所有方法（虽然不应该这样做），但更常见的是，类可以实现协议中的所有方法而不显式符合该协议。

### 转发消息

```
@interface Facade : NSObject
{
    id delegate;
}
@end

@implementation Facade
- (id)forwardingTargetForSelector: (SEL)aSel
{
    return delegate;
}

- (void)forwardInvocation: (NSInvocation*)anInv
{
    [anInv invokeWithTarget: delegate];
}
@end
```

来源：forward.m

Objective-C 中的消息旨在类似于 Smalltalk 消息，而不是 C 函数。它们是晚期绑定的，并且可以被内省。在最低级别，它们使用 C 函数实现，但这是一个实现细节。你可以假装消息是在对象之间传递、被内省，然后由方法处理的对象。

当你向对象发送一条与该对象上的方法不匹配的消息时，对象仍然有一些方法来处理它。这些方法在 Objective-C 的生命周期中发生了很大变化。

在旧的 Objective-C 代码中，会调用对象的 `-forward::` 方法。这是一个可变参数方法，要求接收者了解堆栈帧的结构。NeXT 用 `-forwardInvocation:` 取代了它。该方法接收一个封装消息发送的对象。

`-forwardInvocation:` 机制非常灵活，但性能并不特别好。创建对象和解构堆栈帧的开销比普通消息发送高出几百倍，这意味着你不应该在任何对性能甚至略有敏感的场景中使用此机制。

如果使用此转发机制，则必须实现 -methodSignatureForSelector: 方法。它返回一个表示与消息关联的调用帧结构的对象。NSInvocation 类在创建封装消息的对象时会使用此对象。

在 10.5 版本中，Apple 引入了一种新的、更快的转发机制。如果你的对象实现了 -forwardingTargetForSelector: 方法，则会使用缺失方法的选择器调用该方法。然后它可以返回一个对象，消息将被传递给该对象，而不是原对象。

> 注意：GNU 运行时使用的两阶段消息发送机制不支持这种新机制，旧版 Apple 运行时也不支持。如果使用它，最好提供使用 -forwardInvocation: 的回退代码。如果你使用的是较新的 Apple 运行时，或带有非脆弱 ABI 的 GNUstep 运行时，则将获得额外速度的好处。否则，你的代码仍然可以工作，只是会很慢。

这使得像外观模式这样的事情变得非常容易。你可以快速将任何你不理解的方法委托给你的委托对象。如果你需要在调用委托方法之前或之后进行一些额外处理，那么只需实现该方法并显式调用委托方法即可。

### 查找类

```objc
int classCount =
    objc_getClassList(NULL, 0);
Class *classList =
    calloc(classCount, sizeof(Class));
objc_getClassList(classList,
    classCount);
for (int i = 0; i < classCount ; i++)
    [classes addObject:
    NSStringFromClass(
    classList[i])];
free(classList);
[classes sortUsingSelector:
    @selector(compare:)];
```

来源：classTree.m

查找 Objective-C 类有两种方法。如果你知道类名，可以直接使用 NSClassFromString() 函数。它以字符串对象作为参数，返回类，如果没有注册该名称的类，则返回 Nil。

如果你不知道类的名称，则需要采取不同的方法。有些情况下你可能想了解某个类，但事先不知道它的名称。例如，如果你有插件架构，可能会允许用户指定要加载的包，然后想要收集特定类的所有子类，或符合给定协议的所有类。

> 注意：在测试类是否符合协议时，最好使用运行时函数，而不是向它们发送 +conformsToProtocol: 消息。许多类使用 +initialize 进行延迟初始化，向它们发送消息会导致这段代码运行，即使你并未实际使用该类。

objc_getClassList() 函数将为你提供一个类数组。它接受两个指针作为参数，一个是用于返回类的数组，另一个是缓冲区的大小。如果以 NULL 作为第一个参数调用它，则它不会返回任何类，但会告诉你有多少个类。

一旦你有了这个数组，就可以遍历它并检查类。在本示例中，我只是将类名存储在数组中，然后对其进行排序。在下一节中，你将看到如何获取类名并打印每个类的实例变量和方法。

如果你正在搜索符合特定协议的类，则应改用 class_conformsToProtocol() 函数。它会告诉你类是否符合指定的协议。如果符合，则可以将其添加到已加载插件列表中。

### 检查类

```
const char *name = [className UTF8String];
printf("%s\n%s ivars:\n", name);
Class cls = NSClassFromString(className);
unsigned int ivarCount;
Ivar *ivars =
    class_copyIvarList(cls, &ivarCount);
for (unsigned int i = 0; i < ivarCount ; i++) {
    printf("\t%s\n", ivar_getName(ivars[i]));
}
free(ivars);
unsigned int methodCount;
Method *methods =
    class_copyMethodList(cls, &methodCount);
printf("%s\n%s Methods:\n", name);
for (unsigned int i = 0; i < methodCount ; i++) {
    printf("\t%s\n", sel_getName(method_getName(methods[i])));
}
}
```

来源：classTree.m

一旦你拥有类的指针，无论是通过枚举所有类、向对象发送 `-class` 消息，还是使用 `NSClassFromString()`，都可以检查它。类结构包含关于 Objective-C 类的大量信息，所有这些信息都可供程序员使用。

在旧版运行时中，`Class` 是 `struct objc_class` 的 `typedef`，在头文件中定义。在更现代的系统中，`Class` 是一个不透明类型，你应通过一组公共函数与其交互。这使得


使得随时间推移更容易演进ABI。类结构的布局可以通过仅修改编译器和运行时来更改，而无需更改任何其他代码。

Class.m示例打印系统中所有实例的实例变量和方法。你可以访问更多元数据。例如，实例变量存储其类型和从对象开始处的偏移量。

此信息用于KVC的实现中。当你为键设置值，且KVC被允许直接访问实例变量时，它会先查找名称匹配的实例变量。然后它会找到类型并确定是否需要拆箱对象。最后，它会将实例变量偏移量添加到对象指针，并在该地址执行赋值。

它对访问器方法也做了类似的事情。方法存储其名称、类型和方法指针。类型信息很重要，因为它允许其他代码构建调用帧。通过检查访问器方法的类型，KVC代码可以将方法指针强制转换为正确的类型，然后调用它，设置或获取特定属性。

使用较新的运行时，声明属性也会存储元数据。你对类设置的几乎所有内容都可以通过调用运行时函数来检查。唯一无法做到的是检索单个方法的源代码。

### 创建新类

```
#include <objc/runtime.h>

id fakeAlloc(id self, SEL _cmd, ...) {
    id objc = ...
    NSLog(@"%s sent a -dealloc message", self);
}

void makeIndestructible(id obj) {
    Class new =
        objc_allocateClassPair(obj->isa, "Fake", 0);
    class_addMethod(new, @selector(dealloc),
        fakeDealloc, "v@:");
    objc_registerClassPair(new);
    obj->isa = new;
}
```

来自：newClass.m

在运行时创建新类虽然不常见，但确实为非常动态的行为或优化提供了许多机会。我们之前已经看过Foundation框架中做此事的一部分。键值观察机制会创建新类来拦截访问器方法调用。

在运行时创建类最重要的一点是，它展示了Objective-C的核心原则之一：编译器所做的一切都不是魔法。你可以在自己的C代码中生成编译器从Objective-C代码生成的一切。当然，编译器可能会对结果做更好的优化，且Objective-C版本会更简单。如果情况并非如此，Objective-C也就没什么意义了。

创建新类涉及三个步骤。首先分配类对，然后添加方法、实例变量和协议，最后将类对注册到运行时。

注：类对这个术语可能令人困惑。你源代码中的每个Objective-C类在运行时都会编译为两个类。对象是类的实例，而类是元类的实例。实例方法附加到类，类方法附加到元类。当你向类发送消息时，会使用元类来查找相应的方法。

分配类对时，必须提供超类、新类的名称以及添加到类结构末尾的空间大小。新类的名称必须是唯一的。如果在本节中两次调用该函数，示例代码将无法工作。绕过此问题的最简单方法是在静态变量中保留一个计数器，每次创建新类时原子性地递增它，并将其追加到类名称字符串。

当将类创建与_isa交换_相结合时，类结构末尾的额外空间非常有用。更改现有类的`isa`指针允许你添加方法，但不能添加实例变量。不过，你可以在类结构末尾创建一些空间并在那里存储额外数据。以类为参数调用`object_getIndexedIvars()`将给出该数据起始地址。

你可以使用此功能来实现其他对象模型。例如，我曾用它为Objective-C添加基于原型的面向对象特性，允许将闭包用作方法并添加到单个对象。

## 索引

### A

- 抽象超类，94
- 关联数组，143
- 自动装箱，200
- 自动释放池，65

### B

- 包，142
- 块，56, 147, 259
- Bonjour，293
- 装箱，101
- 包，239

### C

- C整数，100
- 标准语言环境，109, 118
- 分类，35, 183
- CF，参见Core Foundation
- Clang，13
- 类簇，93, 101, 119, 136, 138, 152
- 类扩展，37
- 类版本，82
- 闭包，56, 259
- Cocoa绑定，203
- 条件变量，255
- 竞争作用域，248
- Core Foundation，114

### D

- 声明属性，39
- 默认域，178
- 委托模式，63, 90
- 指定初始化器，84
- 分布式对象，289
- DNS服务发现，293
- DNS-SD，参见DNS服务发现

### E

- 错误代理，221
- 错误域，224
- 错误恢复尝试，224
- 事件驱动编程，97
- 异常，210

### F

- 快速枚举，120, 146
- 外观模式，91
- 文件系统域，242
- 格式字符串，130
- 转发，316

### G

- 垃圾回收，12
- GCC，参见GNU编译器套件
- GDB，参见GNU调试器
- gdb，参见GNU调试器
- GNU编译器套件，10
- GNU调试器，131, 298
- GNUstep运行时，13, 89, 317
- gnustep-config工具，15
- Grand Central Dispatch，286

### I

- ILP32，100
- IMP类型，22
- 非正式协议，313
- 实例方法指针，22
- 实例变量，19
- 内在类型，99
- isa交换，206, 324
- 迭代器，146
- ivars，参见实例变量

### K

- 键路径，202
- 键值编码，144, 195
- 键值观察，195
- KVC，参见键值编码
- KVO，参见键值观察

### L

- libdispatch，267
- libobjc2，参见GNUstep运行时
- LLVM，参见低级虚拟机
- 低级虚拟机，13
- LP64，100

### M

- 映射，143
- mDNS，参见多播DNS
- 内存管理单元，228
- 消息转发，316
- 元类，323
- MMU，参见内存管理单元
- 多播DNS，293
- 可变子类模式，21, 136
- 互斥量，参见互斥锁
- 互斥锁，251

### N

- 非原子，41
- 通知，273
- NSApplication类，167
- NSArchiver类，81
- NSArray类，20, 137
- NSAssert()宏，305
- NSAssertionHandler类，305
- NSAttributedString类，134
- NSAutoreleasePool类，65, 131
- NSBundle类，239, 243
- NSCalendar类，161, 166
- NSCAssert()宏，305
- NSCCharacterSet类，111, 125
- NSCoder类，183
- NSCoding协议，81, 183
- NSCComparisonResult类型，117
- NSConditionLock类，256
- NSCondition类，91
- NSCopying协议，79, 143
- NSCountedSet类，142
- NSData类，124, 228
- NSDate类，158
- NSDateComponents类，162, 166
- NSDateFormatter类，161, 165
- NSDecimal类型，106
- NSDecimalNumber类，106
- NSDictionary类，196, 217, 233
- NSDistantObject类，290
- NSDistributedNotificationCenter类，279
- NSDocument类，193
- NSEnumerator类，146
- NSError类，174, 224
- NSException类，214, 302
- NSFastEnumeration协议，146
- NSFileHandle类，97, 221, 229, 284
- NSFileManager类，227, 230, 233
- NSFont类，134
- NSIndexSet类，139
- NSInteger类型，100
- NSInvocation类，45, 167, 291, 317
- NSLocale类，190
- NSLog()函数，132, 306
- NSMutableArray类，19, 137
- NSMutableCopying协议，129, 136
- NSMutableString类，128
- NSNetService类，293
- NSNetServiceBrowser类，294
- NSNotification类，276
- NSNotificationQueue类，277
- NSNull类，138
- NSNumber类，94, 102, 200
- NSObject类，20, 30, 34, 60, 84, 131, 197
- NSObject调试支持，299
- NSObject协议，314
- NSProcessInfo类，185
- NSPropertyListSerialization类，172, 174, 177
- NSProxy类，30, 34
- NSRecursiveLock类，251
- NSRunLoop类，65, 97, 167, 257, 280, 291
- NSScanner类，110, 166
- NSSet类，141
- NSStream类，223, 287
- NSString类，119, 142, 234
- NSTask类，187
- NSThread类，246
- NSTimeInterval类型，157
- NSTimer类，97, 166
- NSUserDefaults类，178, 189
- NSValue类，101
- NSView类，91
- NSWorkspace类，227
- NSZombie类，300
- NSZone类型，76

### O

- Objective-C运行时库，10, 309





- Objective-C 类型编码, 102

### P
- plutil 工具, 177
- 过早优化, 116
- 原始方法, 96
- 属性列表, 80, 131, 279
- 纯虚方法, 154

### R
- 参考日期, 158
- 替换方法, 36
- 可恢复异常, 221
- 运行循环, 97, 167, 180, 294

### S
- SEL 类型, 21, 27
- 选择器, 27, 45, 311, 316
- 单例模式, 87, 94, 231
- 字符串对象, 113
- 突然终止, 192

### T
- 线程字典, 232
- 免过桥, 114
- 两阶段创建模式, 76
- 类型化选择器, 55

### U
- UIApplication 类, 167
- unichar 类型, 114

### V
- 可变参数函数, 130
- 可变参数方法, 131, 138
- 虚函数表, 3
- vtables, 参见虚函数表

### W
- 弱类引用, 312
- 工作区进程, 227

### X
- XCode, 16, 298

### Z
- 零成本异常处理, 212
- 零化弱引用, 72

