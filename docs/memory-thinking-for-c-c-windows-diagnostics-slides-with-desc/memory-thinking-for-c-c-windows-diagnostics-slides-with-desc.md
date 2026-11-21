# C & C++ Windows 诊断的内存思维：仅描述幻灯片





## 前言

这本全彩参考书是由 Software Diagnostics Services (www.patterndiagnostics.com) 组织的“面向 Windows 诊断的加速 C & C++”培训课程的一部分。文本包含幻灯片、突出特定要点的简要注释，以及易于复制到您喜爱的 IDE 中的源代码片段。本书详细的目录使常规索引变得多余。我们希望这本参考书对以下读者有所帮助：

- 希望深化知识的 C 和 C++ 开发者；
- 在 Windows 平台上开发和维护产品的软件工程师；
- 处理复杂软件问题的技术支持、升级支持、DevSecOps、云和站点可靠性工程师；
- 在 Windows 平台上测试软件的质量保证工程师；
- 安全和漏洞研究人员、逆向工程师、恶意软件和内存取证分析师。

如果您发现任何错误，请使用 Software Diagnostics Services 网站上的联系表单，或者通过 Twitter @DumpAnalysis 联系。

Facebook 群组：

http://www.facebook.com/groups/dumpanalysis

LinkedIn 页面和群组：

https://www.linkedin.com/company/software-diagnostics-institute/

https://www.linkedin.com/groups/8473045/





## About the Author

![](img/59e32c1da541051aee481c0c7a058a67_16_0.png)

Dmitry Vostokov is an internationally recognized expert, speaker, educator, scientist, inventor, and author. He founded the pattern-oriented software diagnostics, forensics, and prognostics discipline (Systematic Software Diagnostics) and Software Diagnostics Institute (DA+TA: DumpAnalysis.org + TraceAnalysis.org). Vostokov has also authored over 50 books on software diagnostics, anomaly detection and analysis, software and memory forensics, root cause analysis and problem solving, memory dump analysis, debugging, software trace and log analysis, reverse engineering, and malware analysis. He has over 25 years of experience in software architecture, design, development, and maintenance in various industries, including leadership, technical, and people management roles. Dmitry also founded Syndromatix, Anolog.io, BriteTrace, DiaThings, Logtellec, OpenTask Iterative and Incremental Publishing (OpenTask.com), Software Diagnostics Technology and Services (former Memory Dump Analysis Services) PatternDiagnostics.com, and Software Prognostics. In his spare time, he presents various topics on Debugging.TV and explores Software Narratology, its further development as Narratology of Things and Diagnostics of Things (DoT), Software Pathology, and Quantum Software Diagnostics. His current interest areas are theoretical software diagnostics and its mathematical and computer science foundations, application of formal logic, artificial intelligence, machine learning and data mining to diagnostics and anomaly detection, software diagnostics engineering and diagnostics-driven development, diagnostics workflow and interaction. Recent interest areas also include cloud native computing, security, automation, functional programming, applications of category theory to software development and big data, and diagnostics of artificial intelligence.

## Introduction

## Original Training Course Name

![](img/59e32c1da541051aee481c0c7a058a67_17_0.png)

### Prerequisites

- Development experience
- Basic memory dump analysis

To get most of this training, you are expected to have basic development experience in a programming language other than C or C++ and optional basic memory dump analysis experience. I also included the necessary x64 review for some topics.

### Training Goals

- Review common fundamentals of C and C++
- Review C++ specifics
- Use WinDbg for learning C and C++ internals
- See how C and C++ knowledge is used during diagnostics and debugging

Our primary goal is to learn C and C++ and its internals in an accelerated fashion. First, we review common C and C++ fundamentals necessary for software diagnostics. Then, we learn various C++ features with a focus on memory and internals. We also see examples of how the knowledge of C and C++ helps in diagnostics and debugging.

### Training Principles

- Talk only about what I can show
- Lots of pictures
- Lots of examples
- Original content and examples

There were many training formats to consider, and I decided that the best way is to concentrate on slides and code examples you can verify.

## Schedule

```cpp
std::vector<Session> sessions;
assert(sessions.size() == 12);
assert(sessions.capacity() > 12);
```

I originally planned the training to have only 5 one-hour sessions, but I gradually extended it to 12 sessions to fit all necessary material in sufficient detail.

## Training Idea

- Reading Windows-based Code training
- Memory dump analysis training
- Reversing training
- Windows API training

For years, people asked me to resume my very old training in reading Windows-based code (see the References part). Finally, I gave in. Attendees of memory dump analysis and reversing training courses asked questions related to C and C++, and I realized that they would have also benefitted if they had this training. This training may also fill some gaps between these courses. Finally, I recently developed the Accelerated Windows API training course (see the References section at the end of the book), where solid knowledge of classic C and C++ is assumed, and the current C and C++ course may provide such knowledge.

### General C & C++ Aspects

| Philosophy of pointers | Memory and pointers |
|---|---|
| Structures, classes, and objects | Basic types |
| Promotions and conversions | Memory and structures |
| Macros, types, and synonyms | Uniform initialization |
| Source code organization, Pimpl | Memory storage |
| Pointer dereference walkthrough | References |
| Functions and function pointers | Values, lvalues, rvalues |
| Inheritance | Constant values and expressions |
| Operators, function objects | Namespaces |
| Destructors, virtual destructors | Copy construction, assignment |
| Local stack variables and values | Virtual functions, pure methods |
| Memory operators and expressions | VTBL and VPTR |
| Alignment | Access levels |
| Slicing | Overloading, overriding |
| Iterators as pointers | Templates |
| Lambdas and their internals | Memory ownership, RAII |
| Threads and synchronization | Smart pointers |

The general C and C++ aspects that we discuss in this course:

- Philosophy of pointers
- Structures, classes, and objects
- Promotions and conversions
- Macros, types, and synonyms
- Source code organization, Pimpl
- Pointer dereference walkthrough
- Functions and function pointers
- Inheritance
- Operators, function objects
- Destructors, virtual destructors
- Local stack variables and values
- Memory operators and expressions
- Alignment
- Slicing
- Iterators as pointers
- Lambdas and their internals
- Threads and synchronization
- Memory and pointers
- Basic types
- Memory and structures
- Uniform initialization
- Memory storage
- References
- Values, lvalues, rvalues
- Constant values and expressions
- Namespaces
- Constructors, copy, assignment
- Virtual functions, pure methods
- VTBL and VPTR
- Access levels
- Overloading, overriding
- Templates
- Memory ownership, RAII
- Smart pointers

### What We Do Not Cover

- Enumerations
- Move constructors and assignment operators
- Deleted and default members
- Universal references
- Concepts
- Coroutines
- Modules
- Tasks
- Ranges
- Container and algorithm semantics and pragmatics
- Container allocators
- Polymorphic allocators

* We promise to include these topics in the second edition

There are some C++ topics that we did not include:

- Enumerations
- Move constructors and assignment operators
- Deleted and default members
- Universal references
- Concepts
- Coroutines
- Modules
- Tasks
- Ranges
- Container and algorithm semantics and pragmatics
- Container allocators
- Polymorphic allocators

We promise to include these topics in the second edition of this course.

### Windows C & C++ Aspects

- Windows-specific type aliases and macros
- Desktop application walkthrough
- Desktop application improvement
- Service walkthrough
- Command-line application walkthrough
- LLP64
- COM
- Necessary x64 disassembly
- Parameter passing
- Implicit parameter

In addition, we also discuss related Windows aspects, including:

- Windows-specific type aliases and macros
- LLP64
- Necessary x64 disassembly
- Parameter passing
- Implicit parameter

## Why C & C++?

- Interfacing
- Malware analysis
- Vulnerability analysis and exploitation
- Reversing
- Diagnostics
- Low-level debugging
- OS Monitoring
- Memory forensics
- Crash and hang analysis
- Secure coding
- Static code analysis
- Trace and log analysis

First, why did we create this course? Even if you don't develop in C and C++, the knowledge of C and C++ and their internals is necessary for many software construction and post-construction activities:

- Interfacing
- Malware analysis
- Vulnerability analysis and exploitation
- Reversing
- Diagnostics
- Low-level debugging
- OS Monitoring
- Memory forensics
- Crash and hang analysis
- Secure coding
- Static code analysis
- Trace and log analysis





在此培训中，我们主要从软件诊断的角度来看待 C 和 C++。该视角包括内存转储分析以及部分跟踪和日志分析。C 和 C++ 的知识在我的其他课程中被默认假设，其中大多数异常软件行为建模练习都是用 C 和 C++ 编写的。当然，我们所学的内容与其他领域存在交集。

## C 和 C++ 是什么？

- C
- C++ 作为更好的 C
- 正宗 C++（遗留和现代）
- Windows 特有内容

哪种 C 和 C++？我们采用统一的展示方法，结合所有 C 和 C++ 变体。由于本课程是关于诊断而非设计和实现代码，因此我们不做区分。在我们有限的时间内，不可能涵盖所有差异。我们还按照 Windows 编程中的实际情况来描述事物，而不是按照最新 C++ 标准中应有的样子。

## 我与 C 和 C++ 的历史

- 1987 年的 C 和 1989 年的 C++（旧简历）
- 1991 年起 C++ 作为更好的 C
- 1994-1995 年的隐式设计模式
- 2000 年起的正宗 C++
- 2000 年的显式设计模式
- 2001 年起的 C++98/03/STL
- 2003 年起的 Windows 内存转储分析
- [...]
- 2016 年起的 C++11/14
- 2017 年起的 C++17
- 2020 年起的函数式编程
- 2023 年起的 C++20

![](img/59e32c1da541051aee481c0c7a058a67_30_0.png)

这张历史幻灯片仅关于 C 和 C++ 语言。尽管过去多年，我开始学习 C 的时间仍然容易回忆。那是在我开始大学教育后不久。虽然我的第一门编程语言是 FORTRAN，但我在图书馆读了经典的 K&R 书籍。C++ 更难回忆，但很可能是在 1989 年，至少根据我的旧简历，它是真理的来源。我肯定大约在 1991 年开始在商业项目中使用 C++，但当时把它当作更好的 C 来使用，并且那时还没有标准模板库（STL）。我记得一些用于 MS-DOS 的迷人 C++ GUI 框架，比如 Zinc。在 1994-1995 年，我为 Windows 3.1 设计了一个文字处理器，在此过程中，我隐式地使用了许多后来在 2000 年发现于 GOF 书籍中的设计模式。作者们也使用文字处理器作为示例。我主要在 2000 年才真正理解 C++ 作为 C++，当时我读了一本关于使用 C++ 的 CORBA 分布式对象技术的书，以及一本关于使用 C++ 的 Windows COM 内部机制的书。这也大大提高了我的 COM 编程和调试技能——在 1998 – 2000 年期间，我曾大量调试 COM 和 ActiveX 组件。我通过阅读当时的许多书籍继续学习 C++，并学习了使用 STL 的优点以及如何有效地使用它。2001 年，我加入了一家开发 C++ 静态分析工具的公司，这大大提高了我当时的 C++ 知识，达到了专家级。C++03 与 C++98 相比没有重大变化，这就是为什么我将其与 C++98 一起列为 2001 年的内容。2003 年，事情出乎意料地发生了转变，我从全职使用 C++ 进行开发转为全职分析 C++ 程序的内存转储。不过，我继续使用 C++03 编写诊断工具。2016 年，我了解到语言随着 C++11/14 发生了彻底变化。2017 年底，我重返全职 C++ 编程，同时也开始使用 C++17 的语言特性。2020 年，我转向 Scala 的函数式编程，这也影响了我新项目的 C++ 编码。现在，我开始使用 C++20——有点晚，因为 C++23 很快就会可用（在撰写本文时），并且我正在从 Scala 转向 Rust。

## Zinc

https://en.wikipedia.org/wiki/Zinc_Application_Framework

## 旧简历

https://opentask.com/Vostokov/CV.htm

![](img/59e32c1da541051aee481c0c7a058a67_32_0.png)

尽管 C++ 具有高级特性，但它与 C 之间仍有大量低级重叠，当我使用 C 和 C++ 编程时，我会在脑海中将代码编译到内存中。当我对某个结构是否安全有疑问时，这很有帮助。我也相信，查看 C 和 C++ 结构在内存中的实现方式，对学习这些语言大有裨益。

## 思考过程

- C 和 C++：内存
- Scala/FP：函数
- Python：数据

关于使用编程语言时思考过程的这张幻灯片或许具有争议性。使用 C 和 C++ 时，我们思考内存；使用 Scala/FP 时，我们思考函数；使用 Python 时，我们思考数据。

![](img/59e32c1da541051aee481c0c7a058a67_34_0.png)

我们从指针开始，这是 C 语言中最重要的概念，在 C++ 中也是如此。我最初在 2015 年创建了这种方法，但现在为本培训对其进行了扩展。

![](img/59e32c1da541051aee481c0c7a058a67_35_0.png)

从概念上讲，指针是指向（或引用）其他某个实体的实体。我们说的是实体，而不是对象，以免与 C++ 中的对象或面向对象编程中的对象混淆。例如，这可以是我的手指，指向一个苹果。

## 指针解引用

![](img/59e32c1da541051aee481c0c7a058a67_36_0.png)

指针解引用是获取其引用的实体以供进一步检查或使用的行为。想象一下，我指向一个苹果，你抓住它来吃。

## 多对一

![](img/59e32c1da541051aee481c0c7a058a67_37_0.png)

多个指针可以引用（或指向）同一个实体。例如，两个人正在指向同一个苹果。因此，从概念上讲，指针与它们所指向的实体是不同的。我们应该把后者称为 pointees 吗？

## 多对一解引用

![](img/59e32c1da541051aee481c0c7a058a67_38_0.png)

当然，如果你解引用同一个对象，你会得到同一个对象。如果其他人抓住我指向的苹果，同时你也抓住它，你们两人都会得到同一个苹果。

## 无效指针

![](img/59e32c1da541051aee481c0c7a058a67_39_0.png)

某些指针可能是无效的；例如，我可能指向一个想象中的苹果。

## 无效指针解引用

![](img/59e32c1da541051aee481c0c7a058a67_40_0.png)

当你解引用无效指针时，会出现问题；例如，你无法获得我指向的那个想象中的苹果。

![](img/59e32c1da541051aee481c0c7a058a67_41_0.png)

某些指针被称为悬垂指针——它们曾经在一段时间前指向有效的实体，但不再指向，因此解引用会失败。你正在伸手去拿我指向的苹果，但有人在一眨眼的功夫把它抢走了。

![](img/59e32c1da541051aee481c0c7a058a67_42_0.png)

由于指针本身也是可以被指向的实体，因此可以存在指针链。你指向我；我指向一个苹果。

## 指针的指针解引用

![](img/59e32c1da541051aee481c0c7a058a67_43_0.png)

当我们解引用第一个指针时，会得到一个实体，即另一个指针，我们也可以对其解引用以获取底层实体。你指向我，但一个外星人抓住了我以及我指向的苹果。在飞船内部，另一个外星人拿走一个苹果进行分析。

## 命名指针和实体

![](img/59e32c1da541051aee481c0c7a058a67_44_0.png)

名称与实体不同。名称可以是编程语言标识符，也可以是唯一的数字或 ID。

## 名称作为指针内容

![](img/59e32c1da541051aee481c0c7a058a67_45_0.png)

作为实体的指针可能包含名称，这些名称也可能是指针的名称。如果指针只包含一个名称，我们说指针值就是该名称。因此，指针值可以是另一个指针值，而后者指针值是某个其他实体的名称。

## 指针作为实体

![](img/59e32c1da541051aee481c0c7a058a67_46_0.png)

指针解引用是一种行为。如果我们把行为放在一边，指针只是带有一些内容的实体，必要时可以将其解释为名称。所有这些解引用都只在运行时发生。指针内容（其值）可能在任何时候都是无效的，但这不会有任何问题，直到我们使用它。

## 内存和指针

![](img/59e32c1da541051aee481c0c7a058a67_47_0.png)

现在，我们来看看指针及其所指向实体的内存表示。





在这里，图中的实体就是所谓的内存单元。内存单元有从0开始的地址，通常按所谓的指针大小递增，32位系统上为4，64位系统上为8。这里，为了直观清晰，我们使用32位系统的内存单元。

![](img/59e32c1da541051aee481c0c7a058a67_48_0.png)

## 调试器内存布局

![](img/59e32c1da541051aee481c0c7a058a67_49_0.png)

当我们使用调试器时，它会按幻灯片上所示的某种布局打印内存单元地址及其内容。某些调试器命令使用2列布局，某些使用n列布局来打印内存。

## 内存解引用布局

![](img/59e32c1da541051aee481c0c7a058a67_50_0.png)

对于2列格式，调试器命令可能将第二列解释为指针。在这种情况下，第三列是指针解引用得到的值。另外，注意指针指向自身的情况。

## 名称即地址

| 2ab1080: | 2ab1088 |
| 2ab1084: | ffffffff |
| 2ab1088: | 2ab1010 |
| 2ab108c: | 2ab109c |
| 2ab1090: | 00000000 |
| 2ab1094: | 00002000 |

再说一遍，对于内存布局，名称被解释为地址，内存单元内容（单元值）也可以被解释为内存地址。

## 地址与实体

![](img/59e32c1da541051aee481c0c7a058a67_52_0.png)

实体可以是单个单元，也可以是多单元。如果需要，多单元的每个部分都可以被解释为内存地址，即使它原本不打算作为内存地址。

## 地址与结构

![](img/59e32c1da541051aee481c0c7a058a67_53_0.png)

内存中的结构是内存单元的顺序集合；其中一些可能是多单元或子结构。结构的每个部分、其成员或结构字段都有自己的地址，此外还有结构的整体地址。

## 结构指针

![](img/59e32c1da541051aee481c0c7a058a67_54_0.png)

结构有自己的地址。指向结构的指针是包含该地址的内存单元。它也有自己的地址。

## 数组

![](img/59e32c1da541051aee481c0c7a058a67_55_0.png)

数组是内存中称为数组元素的n个单元的连续序列。每个数组元素都有自己的地址。由于每个数组元素的大小固定且相同，寻址随机元素很快。

![](img/59e32c1da541051aee481c0c7a058a67_56_0.png)

数组地址是其第一个元素的地址。但指向数组的指针是包含数组地址的另一个内存单元。这与结构和结构指针类似。数组也可以被视为一种结构。

## 字符串与字符串指针

![](img/59e32c1da541051aee481c0c7a058a67_57_0.png)

那字符串呢？ASCII字符串是以零结尾的单字节内存单元数组。字符串的地址是其第一个字节的地址。与数组类似，指向字符串的指针是包含字符串地址（即其第一个元素——其第一个字符的地址）的内存单元。

## 基本类型

![](img/59e32c1da541051aee481c0c7a058a67_58_0.png)

现在，我们来看几种基本的基础类型。

![](img/59e32c1da541051aee481c0c7a058a67_59_0.png)

我们已经使用内存图从概念上研究了ASCII以零结尾的字符串和指针。这里，我们来看一些惯用的C代码。

对应内存图的代码示例：

```c
char c;
char *pstr; // pstr == 2ab1000
&pstr; // 2ab1216
c = *pstr; // c == 'H'
++pstr; // 2ab1001
c = *pstr; // c == 'e'
c = *(pstr+1); // c == 'l'
```

## 字节与指针

![](img/59e32c1da541051aee481c0c7a058a67_60_0.png)

字符是带符号的，取值范围为-128到127的小整数值。但如果我们想处理取值范围为0到255的无符号字节，需要使用无符号字符。稍后，我们将看到可用于处理字节的其他类型。

对应内存图的代码示例：

```c
unsigned char b;
unsigned char *pb; // pb == 2ab1000
&pb; // 2ab1216
b = *pb; // b == 12
++*pb; // 2ab1001
b = *pb; // b == 34
b = *(pb+1); // b == 56
```

![](img/59e32c1da541051aee481c0c7a058a67_61_0.png)

原生Windows字符串是UNICODE，使用每个占用两个字节的宽字符是很自然的。

对应内存图的char示例：

```c
wchar_t wc;
wchar_t *pwstr; // pwstr == 2ab1000
&pwstr; // 2ab1216
wc = *pwstr; // wc == L'H'
++pwstr; // 2ab1002
c = *pwstr; // c == L'e'
c = *(pwstr+1); // c == L'\0'
```

![](img/59e32c1da541051aee481c0c7a058a67_62_0.png)

我们现在要看的第二种类型是整数，占用4个字节。

对应内存图的代码示例：

```cpp
int i;          // 2ab1000
int *pi;        // 2ab1216
&pi;            // i == 0x2ab1008
i = *pi;        // i == 2ab1008
++pi;           // 2ab1004
i = *pi;        // i == 0xffffffff
i = -1;
i = *(pi+1);    // i == 0x2ab1010
```

## 长整数

![](img/59e32c1da541051aee481c0c7a058a67_63_0.png)

长整数也占用4个字节。

对应内存图的代码示例：

```c
long l;
long *pl; // 2ab1000
&pl; // 2ab1216
l = *pl; // l == 0x2ab1008
l = *pl; // 2ab1004
++pl; // l == 0x4fffffffff
l = *pl; // l == -1
l = *(pl+1); // l == 0x2ab1010
```

## 小端系统

![](img/59e32c1da541051aee481c0c7a058a67_64_0.png)

在字节序列和数值之间转换时，我们需要考虑小端系统，其中最低有效位位于最低内存地址。

对应内存图的代码示例：

```c
char ba[4]; // { 1, 2, 3, 4 }
int i; // 0x4030201
```

## 短整数

![](img/59e32c1da541051aee481c0c7a058a67_65_0.png)

短整数占用2个字节。

对应内存图的代码示例：

```c
short s;
short *ps; // 2ab1000
&ps; // 2ab1216
s = *ps; // s == 0x1008
*ps; // s == 0x2002ab
s = *ps; // s == 0x2ab
s = *(ps+1); // s == 0xffff
```

## 长长整数

![](img/59e32c1da541051aee481c0c7a058a67_66_0.png)

如果我们想要8字节64位整数，需要使用long long。

对应内存图的代码示例：

```cpp
long long ll;
long long *ppl; // 2ab1000
&ppl; // 2ab1216
ll = *ppl; // ll == 0xffffffffffffffff02ab1008
++ppl; // 2ab1008
ll = *ppl; // ll == 0x2ab100c02ab1010
ll = *(ppl+1); // ll == 0x2000000000000
```

## 带符号和无符号整数

- (signed) short / unsigned short
- signed / (signed) int / unsigned / unsigned int
- (signed) long (int) / unsigned long (int)
- (signed) long long (int) / unsigned long long (int)

```c
for (unsigned i = 0xfff; i >= 0; --i)
{
    // ... Spiking Thread
}
```

在经典循环中使用无符号索引变量时需要小心。以下代码示例会无限循环，因为循环变量始终为正：

```c
for (unsigned i = 0xfff; i >= 0; --i)
{
    // ... Spiking Thread
}
```

> **Spiking Thread内存分析模式**
> https://www.dunpanalysis.org/blog/index.php/2007/05/11/crash-dump-analysis-patterns-part-14/

![](img/59e32c1da541051aee481c0c7a058a67_68_0.png)

也可以精确地使用可移植的固定大小类型。

代码示例：

```c
uint8_t  b;
uint32_t dw;
uint64_t qw;
uintptr_t p;
```

![](img/59e32c1da541051aee481c0c7a058a67_69_0.png)

C++还包含用于布尔变量的原生类型。如果要在纯C中使用它，需要包含`stdbool.h`头文件。

代码示例：

```c
bool b;
b = true;
b = false;
```

![](img/59e32c1da541051aee481c0c7a058a67_70_0.png)

最新的C++标准还包含用于字节的独立类型。

代码示例：

```c
std::byte b;
```

## 大小

- sizeof运算符
- size_t size = sizeof(int);
- int i; size = sizeof i;
- size = sizeof(1 + 1);

sizeof运算符可以计算类型、变量和表达式目标结果类型的大小（不进行表达式求值）。

代码示例：

```c
size_t size = sizeof(int);
int i;
size = sizeof i;
size = sizeof(1 + 1);
```





## 对齐

- alignof 运算符
- alignas 说明符
- size_t align = alignof(long long);
- long long alignas(4096) ll = 1;

![](img/59e32c1da541051aee481c0c7a058a67_72_0.png)

变量通常在内存中按其类型大小值（字节）的整数倍偏移对齐。可以使用 alignof 运算符获取默认对齐值，并使用 alignas 说明符更改默认对齐。

The code example:

```
size_t align = alignof(long long);
long long alignas(4096) ll = 1;
```

```
LLP64
sizeof(int) == 4
sizeof(int *) == 8
sizeof(long) == 4
sizeof(long long) == 8
```

Windows 使用所谓的 LLP64 数据模型，其中只有 long long 整数和指针是 64 位的。

![](img/59e32c1da541051aee481c0c7a058a67_74_0.png)

两种不同的类型对应于你在其他编程语言中可以找到的“无”和“任意”概念：void 和 void *。后者是指向任意类型的指针。

The code example:

```
void foo(void);
void *p;
```

## 自动类型推断

```cpp
auto a = "Hello";

auto func(decltype("Hello") cstr)
{
    return cstr;
}
```

C++11 添加了自动类型说明，因此类型从初始化表达式中推导出来。

The code example:

```cpp
auto a = "Hello";

auto func(decltype("Hello") cstr)
{
    return cstr;
}
```

![](img/59e32c1da541051aee481c0c7a058a67_76_0.png)

如你所料，相同的内存单元地址及其值是不同实体类型之间转换的基础。那么，让我们看一些示例。

## 指针转换（C 风格）

![](img/59e32c1da541051aee481c0c7a058a67_77_0.png)

指针可以相互自由转换，因为它们的值只是内存地址。但是，当我们解引用它们时，我们会根据底层内存内容获取值，这些内容不会改变，如图所示。还请注意，由于最低有效字节先行（little-endian）约定，我们得到的整数值与内存布局字节顺序不同。

The code example corresponding to the memory diagram:

```
unsigned char b; int i;
unsigned char *pb; // pb == 2ab1000
&pb; // 2ab1216
b = *pb; // b == 12
int *pi = (int *)pb; // pi = 2ab1000
&pi; // != 2ab1216
i = *pi; // i == 0x78563412
// Intel LSB endian
```

## 数值提升/转换

```
char c = 'a'; int n = c;
short s = c;
int n = 0x1234; char c = n;
```

值范围较小的值可以自动提升到值范围更宽的类型。相反的自动转换可能会丢失一些信息位，应仔细审查。

The code example:

```
char c = 'a';
int n = c;
short s = c;
int n = 0x1234;
char c = n;
```

## 数值转换

```
(type)(expr) // C-Style
static_cast<type>(expr)

for (unsigned i = 0xfff; (int)i >= 0; --i)
{
}

for (unsigned i = 0xfff; static_cast<int>(i) >= 0; --i)
{
}
```

在没有针对兼容类型的自动转换的情况下，我们可以使用 C 风格强制转换或显式的特定 C++ 强制转换。

The following code examples solve the problem with the infinite loop:

```
for (unsigned i = 0xfff; (int)i >= 0; --i)
{
}

for (unsigned i = 0xfff; static_cast<int>(i) >= 0; --i)
{
}
```

## 不兼容类型

(type)(expr) // C-Style
reinterpret_cast<type>(expr)

int *p = (int *)1;
p = reinterpret_cast<int *>(1);

当类型不兼容时，例如整数及其指针，我们可以使用 C 风格强制转换或特定的 C++ 类型重解释强制转换。

The code example:

```
int *p = (int *)1;
p = reinterpret_cast<int *>(1);
```

## 强制

```cpp
struct A
{
    unsigned int u1;
    unsigned int u2;
};

struct B
{
    unsigned long long ull;
} b;

A a = reinterpret_cast<A*>(b);
A a = *(A*)&b;
a = *reinterpret_cast<A*>(&b);
```

不同的结构甚至与失败的直接 C++ 重解释强制转换更不兼容。但是，我们可以通过将源结构的指针重解释为目标结构的指针，然后对其解引用，来强制重解释结构。在这种情况下，底层内存单元被重解释为目标结构字段值。你可以在学习完接下来关于结构和内存的两个部分后查看代码示例：

```cpp
struct A
{
    unsigned int u1;
    unsigned int u2;
};

struct B
{
    unsigned long long ull;
} b;

A a = reinterpret_cast<A>(b);
A a = *(A*)&b;
a = *reinterpret_cast<A *>(&b);
```

## 结构、类和对象

![](img/59e32c1da541051aee481c0c7a058a67_83_0.png)

现在，我们介绍结构、类及其对象。

## 结构

```
struct MyStruct
{
    int field;
    // ...
};

struct MyStruct myStruct;
MyStruct myStruct2;

struct MyStruct *pMyStruct;
MyStruct *pMyStruct2;

struct
{
    int field;
    // ...
} myOtherStruct;

struct
{
    int field;
    // ...
} *pMyOtherStruct;
```

我们可以将结构视为内存中布局的字段集合。结构可以有名称，也可以是匿名的，如右侧所示。

The code example:

```
struct MyStruct
{
    int field;
    // ...
};

struct MyStruct myStruct;
MyStruct myStruct2;

struct MyStruct *pMyStruct;
MyStruct *pMyStruct2;

struct
{
    int field;
    // ...
} myOtherStruct;

struct
{
    int field;
    // ...
} *pMyOtherStruct;
```

## 访问级别

```cpp
struct MyStruct
{
    // public:
    int field1;

    private:
    int field2;
} myStruct;

myStruct.field1 = 1;
myStruct.field2 = 2;
```

带有 `private` 访问说明的字段不能从外部引用。

The code example:

```cpp
struct MyStruct
{
    // public:
    int field1;

    private:
    int field2;
} myStruct;

myStruct.field1 = 1;
myStruct.field2 = 2;
```

## 类和对象

```
class MyClass
{
   int field;
   // ...
};
class MyClass myClass;
MyClass myClass2;
class MyClass *pMyClass;
MyClass *pMyClass2;

class
{
   int field;
   // ...
} myOtherClass;

class
{
   int field;
   // ...
} *pMyOtherClass;
```

类具有相同的结构。

The code example:

```
class MyClass
{
   int field; // ...
};
class MyClass myClass;
MyClass myClass2;
class MyClass *pMyClass;
MyClass *pMyClass2;

class
{
   int field;
   // ...
} myOtherClass;

class
{
   int field;
   // ...
} *pMyOtherClass;
```

![](img/59e32c1da541051aee481c0c7a058a67_87_0.png)

在 C++ 中，结构和类完全相同，可以互换使用。这就是为什么你总能在优秀的现代 C++ 书籍中看到 struct。唯一的区别（如果暂时忽略继承）是字段访问，结构中默认为 public，类中默认为 private。

The code example:

```
struct tagStruct
{
// public:
    int field;
    // ...
};

class tagClass
{
public: // (private:)
    int field;
    // ...
};
```

![](img/59e32c1da541051aee481c0c7a058a67_88_0.png)

这里，我们再次梳理指针的概念图，并用 C 和 C++ 代码对其进行注释。

The code example:

```
MyStruct *pMyStruct = &myStruct;
```

## 指向结构的指针解引用

![](img/59e32c1da541051aee481c0c7a058a67_89_0.png)

这里，我们解引用指向某个结构的指针。我们获取结构值并将其复制赋值给 myStruct 变量。

The code example:

```
MyStruct myStruct = *pMyStruct;
```

![](img/59e32c1da541051aee481c0c7a058a67_90_0.png)

这里，我们将一个指针的值赋给另一个指针，两者现在都指向同一个结构。

The code example:

```
MyStruct *pMyStruct = &myStruct;
MyStruct *pMyStruct2 = pMyStruct;
```

## 多对一解引用

![](img/59e32c1da541051aee481c0c7a058a67_91_0.png)

如果我们对两者都进行解引用，我们会得到相同地址的相同值。

The code example:

```
assert(&*myStruct == &*myStruct2);
```

![](img/59e32c1da541051aee481c0c7a058a67_92_0.png)

这里，我们描绘了一个未初始化的指针，根据内存存储类型，它可以是 NULL 指针或某个随机值。

The code example:

```
MyStruct *pMyStruct;
```





![](img/59e32c1da541051aee481c0c7a058a67_93_0.png)

解引用未初始化的指针可能会导致未定义行为，最可能是访问违规从而导致崩溃。

代码示例：

```
MyStruct *pMyStruct;
MyStruct myStruct = *pMyStruct;
```

![](img/59e32c1da541051aee481c0c7a058a67_94_0.png)

结构体的内存可以动态分配，然后释放，但如果指针没有被重置为某个容易检查的值（例如 0），那么我们就会得到一个悬空指针，对其解引用会导致未定义行为，可能进一步导致数据损坏。

代码示例：

```
MyStruct *pMyStruct = new MyStruct;
delete pMyStruct;

MyStruct myStruct = *pMyStruct;
```

## 指向结构体的指针的指针

```
MyStruct *pMyStruct = &myStruct;
MyStruct **ppMyStruct = &myStruct;
```

![](img/59e32c1da541051aee481c0c7a058a67_95_0.png)

我们还可以拥有指向结构体的指针的指针，以此类推，获取值时需要进行双重甚至更多层解引用。我们将在后面讨论向函数传递参数时，了解为什么需要双重指针。

代码示例：

```
MyStruct *pMyStruct = &myStruct;
MyStruct **ppMyStruct = &pMyStruct;
```

![](img/59e32c1da541051aee481c0c7a058a67_96_0.png)

这里展示了双重解引用的示例。请注意匈牙利命名法的一个示例。

代码示例：

```
MyStruct *pMyStruct = *ppMyStruct;
MyStruct myStruct = *pMyStruct;
myStruct = **ppMyStruct;
```

![](img/59e32c1da541051aee481c0c7a058a67_97_0.png)

现在，我们来看看结构体的内存表示。

## 地址与结构体

```
struct OuterStruct
{
    int field1;
    struct InnerStruct1
    {
        int field1;
        int field2;
    } field2;
    struct InnerStruct2
    {
        int field;
    } field3;
} myStruct;
```

![](img/59e32c1da541051aee481c0c7a058a67_98_0.png)

内存中的结构体是内存单元的顺序集合；有些可能是多列的或本身就是子结构体。结构体的每个部分，即其成员或结构体字段，除了结构体的整体地址外，还有自己的地址。

与内存图对应的代码示例：

```
struct OuterStruct
{
    int field1;
    struct InnerStruct1
    {
        int field1;
        int field2;
    } field2;
    struct InnerStruct2
    {
        int field;
    } field3;
} myStruct;
```

## 结构体字段访问

![](img/59e32c1da541051aee481c0c7a058a67_99_0.png)

当我们拥有一个结构体值时，此示例展示了字段地址和访问方式。

与内存图对应的代码示例：

```
&myStruct;         // 2ab1004
&myStruct.field1;  // 2ab1004
myStruct.field1;   // ffffffff
&myStruct.field2;  // 2ab1008
&myStruct.field2.field1; // 2ab1008
myStruct.field2.field1;  // 2ab1010
&myStruct.field2.field2; // 2ab100c
myStruct.field2.field2;  // 2ab100c
&myStruct.field3;        // 2ab1010
&myStruct.field3.field;  // 2ab1010
myStruct.field3.field;   // 0
```

![](img/59e32c1da541051aee481c0c7a058a67_100_0.png)

结构体有自己的地址。指向结构体的指针是包含该地址的内存单元。它也有自己的地址。

与内存图对应的代码示例：

```
OuterStruct *pMyStruct = &myStruct;
myStruct;     // 2ab1004
pMyStruct;    // 2ab1004
&pMyStruct;   // 2ab1216
```

## 指向结构体字段的指针

![](img/59e32c1da541051aee481c0c7a058a67_101_0.png)

当我们拥有指向结构体值的指针时，此示例展示了字段地址和访问方式。

与内存图对应的代码：

```
pMyStruct;        // 2ab1004
&pMyStruct->field1; // 2ab1004
pMyStruct->field1; // ffffffff
&pMyStruct->field2; // 2ab1008
pMyStruct->field2.field1; // 2ab1008
pMyStruct->field2.field1; // 2ab1010
pMyStruct->field2.field2; // 2ab100c
pMyStruct->field2.field2; // 2ab100c
&pMyStruct->field3; // 2ab1010
&pMyStruct->field3.field; // 2ab1010
pMyStruct->field3.field; // 0
```

### 结构体继承

```
struct Base
{
    int field;
};
struct Derived : Base
{
    int field;
    int field2;
} myDerived;
myDerived.field;
myDerived.Base::field;
Base *pMyBase = &myDerived;
pMyBase->field;
```

![](img/59e32c1da541051aee481c0c7a058a67_102_0.png)

结构体可以从其他结构体继承字段。在字段名相同的情况下，派生结构体会隐藏基础结构体的字段，但可以通过显式的基础结构体名称限定来访问：

```
struct Base
{
    int field;
};
struct Derived : Base
{
    int field;
    int field2;
} myDerived;
myDerived.field;
myDerived.Base::field;
Base *pMyBase = &myDerived;
pMyBase->field;
```

### 结构体切片

```cpp
struct Base
{
    int field;
};

struct Derived : Base
{
    int field2;
} myDerived = { 0 };

Base myBase = myDerived;
myDerived = myBase;
myDerived = static_cast<Derived>(myBase);

Base *pMyBase = &myDerived;
Derived *pMyDerived = pMyBase;
Derived *pMyDerived = static_cast<Derived *>(pMyBase);
```

可以将派生结构体复制到基础结构体变量，但在这种情况下，前者的内容会被切片，因为基础结构体占用的内存较少。相反，从基础结构体到派生结构体默认是被禁止的，因为编译器不知道如何填充新的仅派生字段。然而，可以通过静态转换强制执行，此时派生字段会用现有的相邻内存内容填充，这些内容可能是完全随机的。同样的向下转换也可以在指针之间进行，但当我们稍后尝试解引用指向派生结构体的目标指针时，可能会得到随机数据。

代码示例：

```cpp
struct Base
{
    int field;
};
struct Derived : Base
{
    int field2;
} myDerived { 0 };

Base myBase = myDerived;
myDerived = myBase;
myDerived = static_cast<Derived>(myBase);

Base *pMyBase = &myDerived;
Derived *pMyDerived = pMyBase;
Derived *pMyDerived = static_cast<Derived *> (pMyBase);
```

### 继承访问级别

```cpp
struct Base
{
    int field;
};
struct Derived : private Base
{
    int field;
    int field2;
}myDerived;
myDerived.field;
myDerived.Base::field;
Base *pMyBase = &myDerived;
pMyBase->field;
```

可以进行私有继承。在这种情况下，基础结构体的字段从外部不可访问，即使使用显式限定也是如此。

代码示例：

```cpp
struct Base
{
    int field;
};
struct Derived : private Base
{
    int field;
    int field2;
}myDerived;
myDerived.field;
myDerived.Base::field;
Base *pMyBase = &myDerived;
pMyBase->field;
```

![](img/59e32c1da541051aee481c0c7a058a67_106_0.png)

同样，结构体和类几乎是等价的，除了默认的继承访问权限（以及字段访问权限），结构体默认为 public，类默认为 private。类需要显式指定 public 访问权限。本培训不讨论 protected 访问权限，在查看已构建代码时进行内存思考时，它实际上并不相关。

代码示例：

| `struct Base` | `class Base` |
|---|---|
| `{` | `{` |
| ` public:` | ` public:` |
| ` // int field;` | ` int field;` |
| ` };` | ` };` |
| `struct Derived : Base // (public)` | `class Derived : public Base // (private)` |
| `{` | `{` |
| ` // ...` | ` // ...` |
| ` };` | ` }; |

## 内部结构体对齐

```
struct Struct
{
    bool field1;
    short field2;
    long long field3;
} myStruct;

0:000> dt Struct
Struct
   +0x000 field1         : Bool
   +0x002 field2         : Int2B
   +0x008 field3         : Int8B

#pragma pack(1)
struct StructPacked
{
    bool field1;
    short field2;
    long long field4;
} myStructPacked;

0:000> dt StructPacked
StructPacked
   +0x000 field1         : Bool
   +0x001 field2         : Int2B
   +0x003 field4         : Int8B
```

字段可能会根据其默认类型对齐进行对齐，这可能会引入间隙，从而增加整体结构体大小。

与 WinDbg 输出对应的代码示例：

```
struct Struct
{
    bool field1;
    short field2;
    long long field3;
} myStruct;

#pragma pack(1)
struct StructPacked
{
    bool field1;
    short field2;
    long long field4;
} myStructPacked;
```





![](img/59e32c1da541051aee481c0c7a058a67_108_0.png)

相同结构类型的不同对象之间共享静态结构字段值。它们占用与对象内存独占的独立内存单元。

对应于 WinDbg 输出的代码示例：

```cpp
struct MyStruct
{
    int field;
    static unsigned shared_field;
} myStruct1, myStruct2;

unsigned MyStruct::shared_field = 123;

myStruct1.field = 0;
myStruct1.shared_field = 123;
myStruct2.field = 1;
```

![](img/59e32c1da541051aee481c0c7a058a67_109_0.png)

在 C++ 历史上，曾有多种初始化变量的方式。最终，有了一种统一的方式来一致地进行初始化。

## 旧的初始化方式

```cpp
OuterStruct *pMyStruct;
OuterStruct *pMyStruct = NULL;
OuterStruct *pMyStruct(NULL);
OuterStruct *pMyStruct = nullptr;
```

当我们省略初始化值时，如果变量的内存属于某些内存类（例如栈），则该变量被视为未初始化。对于静态内存，它可能会以零内存值进行默认初始化。

代码示例：

```cpp
OuterStruct *pMyStruct;
OuterStruct *pMyStruct = NULL;
OuterStruct *pMyStruct(NULL);
OuterStruct *pMyStruct = nullptr;
```

![](img/59e32c1da541051aee481c0c7a058a67_111_0.png)

在现代 C++ 中使用新的初始化方式时，我们可以使用空 {} 来表示即使是栈内存也进行默认初始化。

代码示例：

```cpp
OuterStruct *pMyStruct{};
OuterStruct *pMyStruct{NULL};
OuterStruct *pMyStruct{nullptr};
OuterStruct *pMyStruct{&myStruct};
```

## 统一结构初始化

```cpp
struct OuterStructA
{
    int field1;
    struct InnerStruct1
    {
        int field1;
        int field2;
    } field2;
    struct InnerStruct2
    {
        int field;
    } field3;
} myStructA {1, {2, 3}, {4}};
```

```cpp
struct OuterStructB
{
    int field1{1};
    struct InnerStruct1
    {
        int field1{2};
        int field2{3};
    } field2;
    struct InnerStruct2
    {
        int field{4};
    } field3;
} myStructB;
```

可以在结构体外部统一初始化结构，或在结构体定义中提供默认字段初始化器。

代码示例：

```cpp
struct OuterStructA
{
    int field1;
    struct InnerStruct1
    {
        int field1;
        int field2;
    } field2;
    struct InnerStruct2
    {
        int field;
    } field3;
} myStructA {1, {2, 3}, {4}};
```

```cpp
struct OuterStructB
{
    int field1{1};
    struct InnerStruct1
    {
        int field1{2};
        int field2{3};
    } field2;
    struct InnerStruct2
    {
        int field{4};
    } field3;
} myStructB;
```

## 静态字段初始化

```cpp
struct MyStruct
{
    int field;
    inline static unsigned shared_field{123};
} myStruct1, myStruct2;

// unsigned MyStruct::shared_field = 123;

myStruct1.field = 0;
myStruct1.shared_field = 123;
myStruct2.field = 1;
```

最新的 C++ 标准允许在结构体定义内部进行静态字段初始化，而不是采用经典的 C++ 外部初始化方式（如注释所示）。

代码示例：

```cpp
struct MyStruct
{
    int field;
    inline static unsigned shared_field{123};
} myStruct1, myStruct2;

// unsigned MyStruct::shared_field = 123;

myStruct1.field = 0;
myStruct1.shared_field = 123;
myStruct2.field = 1;
```

![](img/59e32c1da541051aee481c0c7a058a67_114_0.png)

类型名称可能很长或不方便。有一些方法可以构建更易于使用的类型名称。

![](img/59e32c1da541051aee481c0c7a058a67_115_0.png)

代码示例：

```cpp
#define TRUE 1
#define BYTE unsigned char
#define PBYTE unsigned char *
#define PMyStruct struct MyStruct *
```

## 旧方式

```cpp
typedef unsigned char BYTE;
typedef unsigned char *PBYTE;
typedef unsigned char BYTE, *PBYTE;
typedef struct {} MyStruct, *MyStruct;
```

代码示例：

```cpp
typedef unsigned char BYTE;
typedef unsigned char *PBYTE;
typedef unsigned char BYTE, *PBYTE;
typedef struct {} MyStruct, *MyStruct;
```

## 新方式

- using BYTE = unsigned char;
- using PBYTE = unsigned char *;
- using MyStruct = struct {};

代码示例：

```cpp
using BYTE = unsigned char;
using PBYTE = unsigned char *;
using MyStruct = struct {};
```

![](img/59e32c1da541051aee481c0c7a058a67_118_0.png)

用于存储值的内存存储类型最终会影响程序行为和可能的缺陷。

## 概览

- 全局 (link)
- TU 静态 (文件)
- 函数静态
- 局部 (栈)
- 动态 (堆)
- 局部-动态 (栈 → 堆)
- 原位 (分配器)
- 多态 (分配器)

这里，我们展示了不同存储类型的列表，并将在后文详细讨论它们。我们将在下一版中介绍多态分配器。

![](img/59e32c1da541051aee481c0c7a058a67_120_0.png)

当调用函数时，会在线程栈内存区域分配一个栈帧来保存局部变量的值。

![](img/59e32c1da541051aee481c0c7a058a67_121_0.png)

由于栈帧内存值在函数返回后可能被后续函数调用覆盖，因此局部变量的值仅在初始化它们的函数调用期间具有确定的值。

对应于内存图的代码示例。

在调用 `foo` 函数之前，当前栈帧下方的内存值是未定义的：

```cpp
int *p = foo();
int i = *p;
bar();
int j = *p;
```

当我们进入 `foo` 函数时，会创建相应的栈帧。函数代码还将局部变量 `a` 初始化为 0 值。该函数还返回该局部变量的栈地址：

```c
int *foo()
{
    int a = 0;
    return &a;
}
```

在调用者中，我们将该地址处的值保存在 `i` 变量中。然后我们调用 `bar` 函数：

```cpp
int *p = foo();
int i = *p;
bar();
int j = *p;
```

当我们进入 `bar` 函数时，会创建相应的栈帧。函数代码还将局部变量 `a` 初始化为 1。巧合的是，变量 `a` 占用与之前 `foo` 函数调用中的局部变量 `a` 相同的栈内存位置：

```c
void bar()
{
    int a = 1;
}
```

从 `bar` 函数返回后，我们解引用相同的 `p` 地址但得到不同的值：

```cpp
int *p = foo();
int i = *p;
bar();
int j = *p;
assert(i == j);
```

![](img/59e32c1da541051aee481c0c7a058a67_123_0.png)

请不要忘记，所有函数局部变量的栈帧内存在函数入口处分配，但单个变量可能会在稍后初始化。

对应于内存图的代码示例：

```cpp
foo(1);
```

当我们进入 foo 函数时，分配的栈帧包括局部变量 c，它最初是未初始化的：

```cpp
void foo(int i)
{
    ...
    ...
}
```

如果 i 函数参数的值为正，则会跳过局部变量 c 的初始化，并且断言失败：

```cpp
void foo(int i)
{
    int a = 0;
    {
        int b = 0;
    }
    if (i)
        goto end;
    int c = 0x78563412;
end:
}
assert(c == 0x78563412);
}
```

![](img/59e32c1da541051aee481c0c7a058a67_125_0.png)

可以在线程栈上显式分配内存，例如用于某些变长数组存储。但是，请注意可能的栈溢出。

- Microsoft 特定的 _malloca / _freea
  https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/malloca
- 已弃用 _alloca
  https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/alloca

## 动态分配 (C 风格)

- 跨函数调用持久
- (m|c|re)alloc
- free
- 可替换

与局部栈分配相比，动态内存分配有一些优势。分配的内存及其值在函数调用之间持续存在。由于分配是通过库调用实现的，它们可以被其他库和自定义代码替换，这些代码提供用于跟踪内存分配和释放的调试功能，以及其他检查。





## 动态分配 (C++)

- 跨函数调用持久
- 全局运算符
- 结构特定运算符
- 可替换

C++ 有自己的动态内存实现，通常在内部由底层 C 风格动态调用和 Windows API 实现。然而，这些高级分配设施更加灵活，可根据结构设计者的需求进行定制。它为内存块的全局分配和结构特定分配提供了可替换的运算符。

## 内存运算符

- operator new / operator delete
- operator new[] / operator delete[]
- operator new 抛出 std::bad_alloc 异常（不要检查 nullptr），除非通过 std::nothrow 值指示不抛出

释放全局分配的内存时，始终要注意它是否以数组形式分配，以避免内存泄漏、崩溃和其他未定义行为。此外，切勿像 C 风格分配那样检查分配的内存地址是否为 nullptr：C++ 分配运算符会抛出异常。

### 内存表达式

- 使用内存运算符
- new
- delete / delete[]
- new 抛出 std::bad_alloc 异常（不要检查 nullptr），除非通过 std::nothrow 值指示不抛出

内存分配表达式用于为值、结构及其数组分配内存。在内部，它们可能使用内存运算符。关于非数组/数组释放和检查返回地址的相同建议也适用于此。

![](img/59e32c1da541051aee481c0c7a058a67_130_0.png)

动态分配内存并将内存地址赋给局部变量时，在从函数返回之前切勿忘记释放/删除内存，以避免内存泄漏。

内存图对应的代码示例：

```
foo();
```

进入 `foo` 函数时，分配的栈帧包括局部变量：

```
void foo()
{
    ...
}
}
```

局部变量 p 包含整数值分配内存的地址：

```
void foo()
{
    int *p = new int;
    ...
}
```

但是，在退出函数之前，必须释放内存；否则，会发生内存泄漏。请注意，delete 和 free 都不会改变变量 p 的值。它会变成悬空指针，但这没关系，因为它在此处超出作用域，除非被保存到其他地方，否则不会被重新用于解引用。

```
void foo()
{
    int *p = new int;
    ...
    delete p;
}
```

## 原位分配

- 定位 new
- #include <new>
- operator new (size_t, void*, ...)
- 不得调用 delete

```
char buf[sizeof(int)];
int *pi = new(buf) int;
*pi = 1;
...
char *pbuf = new char[sizeof(int)];
pi = new(pbuf) int;
*pi = 2;
delete[] pbuf;
```

如果我们想重用现有内存缓冲区，可以使用定位 new。

内存图对应的代码示例：

```
char buf[sizeof(int)];
int *pi = new(buf) int;
*pi = 1;

char *pbuf = new char[sizeof(int)];
pi = new(pbuf) int;
*pi = 2;
delete[] pbuf;
```

![](img/59e32c1da541051aee481c0c7a058a67_133_0.png)

现在讨论 C 和 C++ 源代码组织。

![](img/59e32c1da541051aee481c0c7a058a67_134_0.png)

从编译器角度来看，它将翻译单元作为一个整体进行处理，并将翻译单元的源代码转换为目标文件。多个目标文件由链接器合并为可执行文件。

![](img/59e32c1da541051aee481c0c7a058a67_135_0.png)

虽然一个物理源代码文件对应一个翻译单元，但它会经过预处理器处理，预处理器（其中）会查找包含其他文件的特殊指令，而这些文件也可能包含包含其他文件的指令。你还可以看到，如 common.h 文件所示，通过包含的传递性，同一文件可能被包含多次。

![](img/59e32c1da541051aee481c0c7a058a67_136_0.png)

不同翻译单元中同名变量在链接阶段可能会发生冲突。

图表对应的代码示例：

```
// TU A
int g_nCounter;
```

```
// TU B
extern int g_nCounter;
int g_nCounter;
```

![](img/59e32c1da541051aee481c0c7a058a67_137_0.png)

为了避免链接期间的名称冲突，C 和经典 C++ 建议使用 `static` 说明符。

图表对应的代码示例：

```cpp
// TU A
static int g_nCounter;
```

```cpp
// TU B
extern int g_nCounter;
int g_nCounter;
```

## 命名空间 TU 隔离

![](img/59e32c1da541051aee481c0c7a058a67_138_0.png)

现代 C++ 建议改用命名空间。

图表对应的代码示例：

```cpp
// TU A
namespace
{
int g_nCounter;
}
```

```cpp
// TU B
extern int g_nCounter;
int g_nCounter;
```

### 声明与定义

- 声明引入名称及其类型
- 多重声明
- 定义描述类型及其内存布局，或分配内存并创建实体
- 唯一定义规则 (ODR)

在 C 和 C++ 中，推理编译时，区分声明和定义很有用。经验法则是，后者通常描述内存布局。还要注意，定义也是一种声明。

### TU 定义冲突

例如：

```
struct S { }; // via thirdparty.h
//...
struct S { };
//...
S s;
```

允许对同一实体进行多重声明，但只允许一个定义，这是 ODR（唯一定义规则）的核心。

代码示例：

```
struct S { }; // via thirdparty.h
//...
struct S { };
//...
S s;
```

## 细粒度 TU 作用域隔离

- 命名空间
- 示例：

```
struct S { }; // via thirdparty.h
namespace mycode { struct S { }; }
...
mycode::S s;
using namespace mycode;
S s2; // ambiguous
```

命名空间允许细粒度作用域隔离。

代码示例：

```
struct S { }; // via thirdparty.h
namespace mycode { struct S { }; }
...
mycode::S s;
using namespace mycode;
S s2; // ambiguous
```

![](img/59e32c1da541051aee481c0c7a058a67_142_0.png)

在设计层，我们可能希望分离实现细节。

## 不完整类型

```cpp
struct MyStruct; // declaration

struct MyStruct *pMyStruct; // (declaration and) definition

// PImpl (Pointer to Implementation) idiom

struct Instrument // (declaration and) definition
{
    int getMeasurement(); // declaration

private:
    struct InstrumentImpl; // declaration
    struct InstrumentImpl *pImpl; // definition
};
```

这种分离是通过不完整类型和所谓的 PImpl（指向实现的指针）惯用法实现的：

```cpp
struct MyStruct; // declaration

struct MyStruct *pMyStruct; // (declaration and) definition

// PImpl (Pointer to Implementation) idiom

struct Instrument // (declaration and) definition
{
    int getMeasurement(); // declaration

private:
    struct InstrumentImpl; // declaration
    struct InstrumentImpl *pImpl; // definition
};
```

![](img/59e32c1da541051aee481c0c7a058a67_144_0.png)

现在，关于 C++ 引用的一个幻灯片。我们计划在第二版中扩展此部分。

### Type& 与 Type*

- 从内存角度看，两者相同
- 定义：int& ref{val}; int *ptr{&val};
- 解引用：ref; *ptr;
- 字段访问：rStruct.field;
  pStruct->field; (*pStruct).field;

从内存角度看，引用和指针是同一回事。唯一的区别是，你不能有悬空引用；它必须被初始化。

## 值

![](img/59e32c1da541051aee481c0c7a058a67_146_0.png)

现在让我们简要讨论各种值的类别。这些是存储在内存中的内容。指针值也是一种值，被解释为指向其他位置某个值的内存地址。

## 值类别

- 左值与右值分类
- 表达式：左 vs. 右
- 内存：左值由内存单元支持
- 临时量和字面量：右值

```
int lvalue = rvalue(); lvalue = 1;
```

阅读严肃的 C++ 文档时，你经常会看到所谓的左值和右值。粗略地说，你可以将它们视为表达式中的左值和右值，其中右值可以是临时的，而左值必须由某些内存支持。

### 分类

https://learn.microsoft.com/en-us/cpp/cpp/lvalues-and-rvalues-visual-cpp





## 常量值

```
const int cv{1}; int v;
const int *pc;
int * const cp{&v};
const int * const cpc{cp};
const int& rc{v}; int& r{v};
```

值也可以是常量，这有助于函数式编程和代码安全。请注意，可以有指向常量值的指针和引用、指向可变变量的常量指针，以及两者兼而有之。读取此类声明的方式是从右到左。

代码示例：

```
const int cv{1}; int v;
const int *pc;
int * const cp{&v};
const int * const cpc{cp};
const int& rc{v}; int& r{v};
```

## 常量表达式

```
#define myConst 1
const int myConst = 1;
constexpr int myConst = 1;
```

定义常量以供后续符号使用有多种方式。C 和经典 C++ 的方式是使用预处理器（遗留）和 const。现代方式是使用 constexpr，它更加灵活。

代码示例：

```
#define myConst 1
const int myConst = 1;
constexpr int myConst = 1;
```

## 函数

![](img/59e32c1da541051aee481c0c7a058a67_150_0.png)

本节是课程中最大的一节。如果内容继续增长，我们可能会在第二版中将其拆分。

![](img/59e32c1da541051aee481c0c7a058a67_151_0.png)

函数是代码字节，因此占用一些带有起始地址的内存位置。

与内存图对应的代码示例：

```
int foo (int i)
{
  // ...
  return 0;
}
```

可以有指向函数的指针和引用：

```
int (*pf) (int) {foo};
pf = &foo;
int (&rf) (int) {*pf};
```

当拥有指向函数的指针或引用时，可以调用该函数，无论是否使用解引用语法（*）：

```
pf(10);
(*pf)(10);
rf(10)
```

![](img/59e32c1da541051aee481c0c7a058a67_153_0.png)

函数指针类型声明可以使用经典的 typedef 语法，也可以通过更现代的 using 类型别名来完成。

代码示例：

```
typedef int (*PF)(int);
using PF = int (*)(int);
PF func{foo}; func(10);
```

## 读取声明

- 从右 → 左，[]右侧或 ()右侧 → 右侧
- 示例：

```
const int* const * *arr[10];

int (*(*difficult)(int (**)(int, int)))(int);
using DF = PF (*)(PF, int);
DF difficult2 {difficult};
```

了解读取声明的规则是有价值的，因为函数指针类型可能非常复杂。第一个示例读作一个包含 10 个元素的数组，每个元素都是指向指向常量指针的指针的指针，这些常量指针指向常量整数。下一个示例是一个指向函数的指针，该函数接受一个指向函数的指针（该函数接受一个整数并返回一个整数），并接受另一个整数，最后返回一个指向函数的指针（该函数接受一个整数并返回一个整数）。可以通过使用常见子类型 PF 来简化。我们可以通过初始化来验证两种描述的兼容性。GPT-4 非常擅长解读此类类型。

```
const int* const * *arr[10];

int (*(*difficult)(int (**)(int, int)))(int);
using DF = PF (*)(PF, int);
DF difficult2 {difficult};
```

## 结构体函数字段

```
struct
{
    int field;
    PF pFunc;
} myStruct {0, foo};
myStruct.pFunc(0);
```

结构体可能包含指向函数的字段：这是在 C 中实现面向对象编程的明显方式。

代码示例：

```
struct
{
    int field;
    PF pFunc;
} myStruct {0, foo};
myStruct.pFunc(0);
```

![](img/59e32c1da541051aee481c0c7a058a67_156_0.png)

C++ 引入了结构体或类方法。它们可以在结构体定义内部（下一张幻灯片）定义，也可以在外部使用结构体名称限定符定义。

代码示例：

```
struct MyStruct
{
    int field;
    PF pFunc;
    int method(int i);
} myStruct {0, foo};

int MyStruct::method(int i) { return i; }

myStruct.pFunc(0);
myStruct.method(0);
```

```
struct MyStruct
{
    int field;
    PF pFunc;
    int method (int i) { return i; }
} myStruct {0, foo};

myStruct.pFunc(0);
myStruct.method(0);
```

这是定义短函数的一种替代方式，尽管它会向用户暴露实现细节。

代码示例：

```
struct MyStruct
{
    int field;
    PF pFunc;
    int method (int i) { return i; }
} myStruct {0, foo};

myStruct.pFunc(0);
myStruct.method(0);
```

## 结构体方法（继承）

在继承的情况下，与字段一样，派生结构体方法会隐藏基类型中同名的方法，除非使用显式的基类型名称限定符。但是，当我们拥有指向基类型的指针时，即使实际对象属于派生类型，也会调用基类型方法：

```
struct Base
{
    int method (int i) { return i; }
};

struct Derived : Base
{
    int method (int i) { return ++i; }
} myDerived;

myDerived.method(0);
myDerived.Base::method(0);

Base *pMyBase = &myDerived;
pMyBase->method(0);
```

## 结构体虚方法

通过引入与类型无关的虚方法调用，解决了上一张幻灯片的问题。在这种情况下，当我们拥有指向它的基类型指针时，会调用派生类型的方法。override 说明符保证我们覆盖正确的基类方法，而不是意外引入新方法：

```
struct Base
{
    int method (int i) { return i; }
    virtual int vmethod (int i) { return i; }
};

struct Derived : Base
{
    int method (int i) { return ++i; }
    virtual int vmethod (int i) override { return ++i; }
} myDerived;

Base *pMyBase = &myDerived;
pMyBase->method(0);
pMyBase->vmethod(0);
Base::vmethod(0);
```

![](img/59e32c1da541051aee481c0c7a058a67_162_0.png)

如果我们想确保永远不定义基类型的对象，并确保在派生类型中覆盖所有纯虚方法，可以通过使用 = 0 将虚函数设为纯虚函数。

代码示例：

```
struct Base
{
    int method (int i) { return i; }
    virtual int vmethod (int i) = 0;
};

struct Derived : Base
{
    int method (int i) { return ++i; }
    virtual int vmethod (int i) override { return ++i; }
} myDerived;

Base *pMyBase = &myDerived;
pMyBase->vmethod(0);
```

![](img/59e32c1da541051aee481c0c7a058a67_163_0.png)

纯虚函数允许指定派生类型必须实现的抽象接口。

代码示例：

```
struct Interface
{
    virtual int vmethod1 (int i) = 0;
    virtual int vmethod2 (int i) = 0;
};

struct Implementer : Interface
{
    virtual int vmethod1 (int i) override { return ++i; }
    virtual int vmethod2 (int i) override { return ++i; }
} myObject;

Interface *pIface = &myObject;
pIface->vmethod1(0);
```

![](img/59e32c1da541051aee481c0c7a058a67_164_0.png)

函数也可以封装状态。实现此目的的最佳方式是通过实现函数调用运算符的结构体。

代码示例：

```
struct MyFunction
{
    int field[1];
    int operator()() { return field; }
} myFunction;
myFunction();
```

## 结构体构造函数

```
struct MyFunction
{
    MyFunction(): field(1) { }
    MyFunction(int _field): field(_field) { }
    int field;
    int operator()() { return field; }
} myFunction, myFunction2(2);

myFunction();
myFunction2();
```

现在，我们来讨论经典 C++ 中的传统面向对象编程主题。构造函数是带有或不带参数的方法，用于结构体初始化，内部包含自定义初始化逻辑，例如获取所需资源。

代码示例：

```
struct MyFunction
{
    MyFunction(): field(1) { }
    MyFunction(int _field): field(_field) { }
    int field;
    int operator()() { return field; }
} myFunction, myFunction2(2);

myFunction();
myFunction2();
```


## 结构体拷贝构造函数

```cpp
struct MyFunction
{
    MyFunction(): field(1) { }
    MyFunction(int _field): field(_field) { }
    MyFunction(const MyFunction& src):
        field(src.field) { ++field; }
    int field;
    int operator()() { return field; }
} myFunction;

MyFunction myFunction2(myFunction);
MyFunction myFunction3 = myFunction;
```

当我们拷贝对象但需要复杂的拷贝逻辑或非平凡的内存管理时，拷贝构造函数非常有用。如果我们不打算修改源对象，则将源对象引用作为 const 传递。

代码示例：

```cpp
struct MyFunction
{
    MyFunction(): field(1) { }
    MyFunction(int _field): field(_field) { }
    MyFunction(const MyFunction& src):
        field(src.field) { ++field; }
    int field;
    int operator()() { return field; }
} myFunction;

MyFunction myFunction2(myFunction);
MyFunction myFunction3 = myFunction;
```

## 结构体拷贝赋值

```cpp
struct MyFunction
{
    MyFunction(): field() {}
    MyFunction(int _field): field(_field) {}
    MyFunction(const MyFunction& src):
        field(src.field) { ++field; }
    MyFunction& operator=(const MyFunction& src)
    {
        if (this != &src) { field = src.field; }
        return *this;
    }
    int field;
    int operator()() { return field; }
} myFunction;

MyFunction myFunction2;
myFunction2 = myFunction;
```

在处理非平凡赋值时，我们可以实现赋值运算符。不过，我们应当小心不要拷贝自身（this），并且返回非 const 引用（*this）以允许链式拷贝。

```cpp
struct MyFunction
{
    MyFunction(): field() {}
    MyFunction(int _field): field(_field) {}
    MyFunction(const MyFunction& src):
        field(src.field) { ++field; }
    MyFunction& operator=(const MyFunction& src)
    {
        if (this != &src) { field = src.field; }
        return *this;
    }
    int field;
    int operator()() { return field; }
} myFunction;

MyFunction myFunction2;
myFunction2 = myFunction;
```

## 结构体析构函数

```cpp
struct MyFunction
{
    MyFunction(): field(){} 
    ~MyFunction() { /* close resources */ }
    MyFunction(int const _field): field(_field) {}
    MyFunction(const MyFunction& src):
        field(src.field) { ++field; }
    MyFunction& operator=(const MyFunction& src)
    {
        if (this != &src) { field = src.field; }
        return *this;
    }
    int field;
    int operator()() { return field; }
};
{ MyFunction myFunction; }
```

如果我们想要一些复杂的逻辑，例如在局部对象超出作用域或被删除时释放资源，该怎么办？析构函数是在这种情况下会自动调用的方法。

```cpp
struct MyFunction
{
    MyFunction(): field(){} 
    ~MyFunction() { /* close resources */ }
    MyFunction(int const _field): field(_field) {}
    MyFunction(const MyFunction& src):
        field(src.field) { ++field; }
    MyFunction& operator=(const MyFunction& src)
    {
        if (this != &src) { field = src.field; }
        return *this;
    }
    int field;
    int operator()() { return field; }
};
{
    MyFunction myFunction;
}
```

## 结构体析构函数层次结构

```cpp
struct IFunction
{
    ~IFunction() { }
    virtual int operator()() = 0;
};

struct MyFunction : IFunction
{
    ~MyFunction() { /* close resources */ }
    int field;
    int operator()() override { return field; }
};

IFunction *pIFunction = new MyFunction;
pIFunction->operator()();
(*pIFunction)();
delete pIFunction; // ~IFunction()
```

从概念上讲，析构函数就像普通方法一样，因此当我们持有指向派生类对象的基类指针时，可能会调用错误的析构函数。

```cpp
struct IFunction
{
    ~IFunction() { }
    virtual int operator()() = 0;
};

struct MyFunction : IFunction
{
    ~MyFunction() { /* close resources */ }
    int field;
    int operator()() override { return field; }
};

IFunction *pIFunction = new MyFunction;
pIFunction->operator()();
(*pIFunction)();
delete pIFunction; // ~IFunction()
```

## 结构体虚析构函数

```cpp
struct IFunction
{
    virtual ~IFunction() {}
    virtual int operator()() = 0;
};

struct MyFunction : IFunction
{
    ~MyFunction() override { /* close resources */ }
    int field;
    int operator()() override { return field; }
};

IFunction *pIFunction = new MyFunction;
pIFunction->operator()();
(*pIFunction)();
delete pIFunction; // ~MyFunction()
```

为了确保调用正确的析构函数，建议也将它们声明为虚函数：

```cpp
struct IFunction
{
    virtual ~IFunction() {}
    virtual int operator()() = 0;
};

struct MyFunction : IFunction
{
    ~MyFunction() override { /* close resources */ }
    int field;
    int operator()() override { return field; }
};

IFunction *pIFunction = new MyFunction;
pIFunction->operator()();
(*pIFunction)();
delete pIFunction; // ~MyFunction()
```

## 析构函数作为方法

```cpp
struct Resource
{
    Resource() { /* acquire */ }
    ~Resource() { /* release */ }
private:
    int m_hData;
};

char buf[sizeof(Resource)];
Resource *pResource = new(buf) Resource();
// ...
pResource->~Resource();
```

由于析构函数也是一种方法，因此在不应使用标准 delete 方法的情况下，可以直接调用它，例如，当对象使用定位 new 分配时：

```cpp
struct Resource
{
    Resource() { /* acquire */ }
    ~Resource() { /* release */ }
private:
    int m_hData;
};

char buf[sizeof(Resource)];
Resource *pResource = new(buf) Resource();
// ...
pResource->~Resource();
```

## 转换运算符

```cpp
struct A
{
    unsigned int u1;
    unsigned int u2;
};

struct B
{
    unsigned long long ull;
    operator A()
    {
        return A
        { (unsigned int)(ull & 0xFFFFFFFF),
          (unsigned int)(ull >> 32)
        };
    };
} b;
```

拷贝构造函数和拷贝赋值运算符的源对象类型相同。如果我们想要给不同结构体类型赋值，该怎么办？我们可以定义自定义转换运算符（也可以使用“转换”构造函数）：

```cpp
struct A
{
    unsigned int u1;
    unsigned int u2;
};

struct B
{
    unsigned long long ull;
    operator A()
    {
        return A
        { (unsigned int)(ull & 0xFFFFFFFF),
          (unsigned int)(ull >> 32)
        };
    };
} b;

A a = b;
```

## 按值传递参数

- 原始值不改变
- 低效/高效（基本类型）
- 对象切割（将派生类作为基类传递）
- 拷贝构造函数/析构函数

```cpp
void func(MyStruct ms)
{ ms.field = 0; }
func(myStruct);

void func(int i)
{ i = 0; }
func(1);
```

当我们按值传递参数时，函数内部的任何修改在返回后都会丢失。按值传递基本类型是高效的，但传递结构体则不然，除非它们非常简单：可能会调用各种函数，例如拷贝构造函数和析构函数（除非编译器进行了优化）。当使用继承时，还存在对象切割的可能性。

代码示例：

| void func(MyStruct ms) | void func(int i) |
|---|---|
| { ms.field = 0; } | { i = 0; } |
| func(myStruct); | func(1); |

## 指针/引用传递参数

- 原始值可能会改变
- 高效/低效（基本类型）
- 指针/引用按值传递
- 指针的指针（按指针传递）

```cpp
void func(MyStruct *pms)     void func(int& ri)
{ pms->field = 0; }          { ri = 0; }
func(&myStruct);             int i{0};
                             func(i);
```

如果我们希望结构体传递高效，同时又要保留对原始值的修改，则需要按引用传递。同样，这对基本类型来说可能是低效的。

代码示例：

```cpp
void func(MyStruct *pms)     void func(int& ri)
{ pms->field = 0; }          { ri = 0; }
func(&myStruct);             int i{0};
                             func(i);
```

## 指向常量的指针/引用传递参数

- 原始值不改变
- 高效/低效（基本类型）
- 指针/引用按值传递
- 可以传递临时值

```cpp
void func(const MyStruct *pms)
{ pms->field = 0; }
func(&myStruct);

void func(const int &ri)
{ ri = 0; }
func(int(0));
```

如果我们只希望结构体传递高效，则需要按引用传递 const。在这种情况下，我们也无法修改原始值。

代码示例：

```cpp
void func(const MyStruct *pms)
{ pms->field = 0; }
func(&myStruct);

void func(const int &ri)
{ ri = 0; }
func(int(0));
```




## 可能出现的错误

- 原始值未更改 ...
- ... 但你想确保
- 你使用了具有隐式引用的语言
- 应改用 const&

如果你来自使用隐式引用的语言，可能会不小心省略 &：

```cpp
void func(const MyStruct ms)
{ ms.field = 0; }
func(myStruct);
void func(const MyStruct& ms)
{ ms.field = 0; }
func(myStruct);
```

## 函数重载

- 与重写不同
- 符号文件中的名称修饰 (cvdump)
- int funco (int i);
- int funco (int i, int j);
- int funco (long &rl);

函数重载允许为具有不同参数数量和类型的函数重用相同的函数名。

## cvdump

https://github.com/microsoft/microsoft-pdb

代码示例：

```cpp
int funco (int i);
int funco (int i, int j);
int funco (long &rl);
```

## 不可变对象

```cpp
struct MyStruct
{
    MyStruct(int _field) : field{_field} { }
    int get() const { return field; }
    void set(int newval) { field = newval; }
private:
    int field;
} myStruct(1);

const MyStruct& myCStruct{myStruct};
myCStruct.get();
myCStruct.set(2);
```

如果你有 `const` 对象，只能调用定义中带有 `const` 说明符的方法。

代码示例：

```cpp
struct MyStruct
{
    MyStruct(int _field) : field{_field} { }
    int get() const { return field; }
    void set(int newval) { field = newval; }
private:
    int field;
} myStruct(1);

const MyStruct& myCStruct{myStruct};
myCStruct.get();
myCStruct.set(2);
```

## 静态结构函数

```cpp
// multithreading issues are ignored here
struct MyStruct
{
    MyStruct(int _field) : field(_field) { ++count; }
    int get() const { return field; }
    void set(int newval) { field = newval; }
    static auto get_count()
    {
        field++;
        return count;
    }

private:
    int field;
    inline static unsigned count{0};
} myStruct1(1), myStruct2(2);

MyStruct::get_count();
assert(myStruct1.get_count() == myStruct2.get_count());
```

静态结构函数只能访问对象间共享的静态结构字段：

```cpp
// multithreading issues are ignored here
struct MyStruct
{
    MyStruct(int _field) : field(_field) { ++count; }
    int get() const { return field; }
    void set(int newval) { field = newval; }
    static auto get_count()
    {
        field++;
        return count;
    }

private:
    int field;
    inline static unsigned count{0};
} myStruct1(1), myStruct2(2);

MyStruct::get_count();
assert(myStruct1.get_count() == myStruct2.get_count());
```

## Lambda

- 插曲：必要的 x64 反汇编
- 未命名函数对象
- 函数参数
- 可选捕获上下文
- 返回值

在讨论 C++11 引入的 lambda 及其内部机制之前，我们先简要了解一下基本的 x64 反汇编。

## x64 CPU 寄存器

- RAX > EAX > AX ≡ (AH, AL) ... RAX 64 位 ... EAX 32 位
- ALU: RAX, RDX
- 计数器: RCX
- 内存复制: RSI (src), RDI (dst)
- 堆栈: RSP
- 下一条指令: RIP
- 新增: R8-R15, Rx(D|W|B)

存在熟悉的 32 位 CPU 寄存器名称，例如 EAX，它们被扩展为 64 位名称，例如 RAX。其中大多数传统上是专用寄存器，例如 ALU、计数器和内存复制寄存器。不过，现在它们都可以用作通用寄存器。当然，还有栈指针 RSP，它还承担帧指针的角色，也用于寻址局部变量和保存的参数。它可用于栈重建。在 Microsoft 编译器代码生成实现中，RBP 也用作通用寄存器。每次函数调用时，指令指针 RIP 都会保存在栈内存区域中，然后在从被调用函数返回时恢复。此外，x64 平台还提供另外八个通用寄存器，从 R8 到 R15。

## 指令和寄存器

操作码 DST, SRC

示例：

```
mov rax, 10h          ; RAX <- 0x10
mov r13, rdx          ; R13 <- RDX
add r10, 10h          ; R10 <- R10 + 0x10
imul edx, ecx         ; EDX <- EDX * ECX
call rdx              ; RDX already contains
                      ; the address of func (&func)
                      ; PUSH RIP; &func -> RIP
sub rsp, 30h          ; RSP <- RSP-0x30
                      ; make room for local variables
```

此幻灯片展示了涉及寄存器操作的 CPU 指令示例，例如移动值和执行算术运算。操作数的方向与 AT&T x64 反汇编风格相反，如果你习惯于 Linux 上默认的 GDB 反汇编。

![](img/59e32c1da541051aee481c0c7a058a67_184_0.png)

在查看内存操作之前，让我们先看看内存寻址的图形表示，为简单起见，我使用 64 位（或 8 字节）内存单元。线程栈只是其他内存区域，因此可以使用任何其他寄存器而非 RSP。请注意，栈向低地址方向增长，因此要访问之前压入的值，需要使用从 RSP 开始的正偏移量。

## 内存单元大小

![](img/59e32c1da541051aee481c0c7a058a67_185_0.png)

此处，每个内存单元为 8 位（即 1 字节）。当我们有一个指向内存的寄存器，并希望处理该地址处的值时，需要指定要处理的内存单元大小，例如，若要处理字节则使用 BYTE PTR，若要处理 32 位双字则使用 DWORD PTR，若要处理 64 位四字则使用 QWORD PTR。还有用于 16 位值的 WORD PTR。此表示法与 Linux GDB 不同，后者具有字节、半字、字和双字。

## 内存加载指令

- 操作码 DST, PTR [SRC+Offset]
- 操作码 DST
- 示例：

```
mov rax, qword ptr [rsp+10h] ; RAX <-
; 64-bit value at address RSP+0x10
mov ecx, dword ptr [28] ; ECX <-
; 32-bit value at address 0x20
pop rdi ; RDI <-
; RDI <- value at address RSP
lea r8, [rsp+20h] ; RSP <- RSP + 8
; R8 <- address RSP+0x20
```

常量被编码在指令中，但如果我们需要任意值，则必须从内存中获取。方括号表示相对于某个寄存器中存储的地址的内存访问。

## 内存存储指令

- 操作码 PTR [DST+Offset], SRC
- 操作码 DST|SRC

### 示例：

```
mov qword ptr [rbp-20h], rcx ; 64-bit value at address RBP-0x20
    ; * RCX
mov byte ptr [9], 1        ; 8-bit value at address 9 + 1
push rsi                   ; RSP = RSP - 8
    ; value at address RSP = RSI
inc dword ptr [rcx]        ; 32-bit value at address RCX =
    ; 1 + 32-bit value at address RCX
```

存储与加载类似。

![](img/59e32c1da541051aee481c0c7a058a67_188_0.png)

Goto（无条件跳转）通过 JMP 指令实现。函数调用通过 CALL 指令实现。对于条件分支，请参阅官方 Intel 文档。我们在练习中不使用这些指令。

## 函数参数

- foo(...);
- 从右到左 PUSH (x86)
- 从左到右 RCX, RDX, R8, R9, 栈 (x64)

在 x86 32 位平台上，C 和 C++ 函数参数从右到左压入栈中。在 x64 平台上，从左到右的前 4 个参数被移动到 CPU 寄存器中，其余参数通过栈位置传递。

## 结构体函数参数

- ECX (x86) / RCX (x64)
  - 隐式结构对象内存地址 (::myStruct)

- 从右到左 PUSH (x86) / RDX, R8, R9, 栈 (x64)
  - 结构函数参数 (MyStruct::foo(...));

当调用对象结构非静态成员函数时，第一个参数是隐式的。它是一个对象地址，用于帮助方法区分相同结构类型的对象并引用正确字段的内存。其余参数按常规方式传递。





![](img/59e32c1da541051aee481c0c7a058a67_191_0.png)

当前对象的地址包含在 C++ 源代码中的 `this` 指针内。它可以用于引用当前对象的字段和方法，也可以被解引用。

代码示例：

```cpp
struct MyStruct
{
    int a;
    int foo(int i);
    MyStruct* myAddress() { return this; }
} myStruct;

// myStruct.myAddress() == &myStruct

int MyStruct::foo(/* MyStruct* this, */ int i)
{
    return a + i + this->a + (*this).a;
}
```

## 函数对象与 Lambda

```cpp
struct lambda_1
{
    auto operator()(int x) { return -x; }
} negate;

// int negate(int)
auto negate = [](int x) { return -x; };
negate(10);

[](int x) { return -x; }(10);

// mov edx,0Ah
// lea rcx,[rsp+130h] ; &negate
// call <lambda_1>::operator()
```

Lambda 在内部被实现为函数对象。

代码示例：

```cpp
struct lambda_1
{
    auto operator()(int x) { return -x; }
} negate;

// int negate(int)
auto negate = [](int x) { return -x; };
negate(10);

[](int x) { return -x; }(10);

// mov edx,0Ah
// lea rcx,[rsp+130h] ; &negate
// call <lambda_1>::operator()
```

## 捕获与闭包

```
{
    int b{0};
    auto negate1 = [](int x) { return b - x; };
    auto negate2 = [b](int x) { return b - x; };
    auto negate3 = [b](int x) { return b - x; };
    auto negate6 = [=](int x) { return b - x; };
    auto negate5 = [b](int x) { return b - x; };
}
```

在 Lambda 代码内部，可以通过值拷贝或引用的方式使用外部作用域中的局部对象。此机制在内部由 Lambda 函数对象实现。

代码示例：

```
{
    int b{0};
    auto negate1 = [](int x) { return b - x; };
    auto negate2 = [b](int x) { return b - x; };
    auto negate4 = [&b](int x) { return b - x; };
    auto negate5 = [=](int x) { return b - x; };
    auto negate6 = [b](int x) { return b - x; };
}
```

伪代码示例及其对应的汇编语言：

| // [-] | // [] |
| --- | --- |
| struct lambda5 { | struct lambda6 { |
| lambda5(int* rb) : b(rb) {} | lambda6(int rb) : rb(rb) {} |
| auto operator()(int x) { return *b - x; } | auto operator()(int x) { return rb - x; } |
| }; | }; |
| negate5; | negate6; |
| lambda_5 lambda5; | lambda_6 lambda6; |
| mov qword ptr [rsp+10h], rdx | mov qword ptr [rsp+10h], rdx |
| mov qword ptr [rsp+8], rcx | mov qword ptr [rsp+8], rcx |
| mov rax, qword ptr [rsp+8] | mov rax, qword ptr [rsp+8] |
| mov qword ptr [rsp+18h], rax | mov qword ptr [rsp+18h], rax |
| mov ecx, dword ptr [rcx] | mov ecx, dword ptr [rcx] |
| mov rdx, qword ptr [rax+rcx] | mov rdx, qword ptr [rax+rcx] |
| mov rax, qword ptr [rsp+8] | mov rax, qword ptr [rsp+8] |
| ret | ret |

## 作为参数的 Lambda

```cpp
auto negate = [](int x) { return -x; };

int apply(int arg, int (*pf)(int)) {
    return pf(arg);
}

int apply2(int arg, decltype(negate) f) {
    return f(arg);
}

void foo() {
    // apply(100, negate::<lambda>::lambda_invoke_cdecl)
    apply(100, negate);   apply2(102, negate);
}
```

apply:
  push   rbp
  sub    rsp,0x10
  mov    DWORD PTR [rbp-0x4],edi
  mov    QWORD PTR [rbp-0x10],rsi
  mov    eax,DWORD PTR [rbp-0x4]
  mov    esi,eax
  mov    rdx,QWORD PTR [rbp-0x10]
  mov    rax,QWORD PTR [rdx]
  mov    rdx,rax
  mov    edi,esi
  call   rax
  nop
  leave
  ret

apply2:
  push   rbp
  mov    rbp,rsp
  sub    rsp,0x10
  mov    DWORD PTR [rbp-0x4],edi
  mov    QWORD PTR [rbp-0x10],rsi
  mov    rax,QWORD PTR [rbp-0x10]
  mov    rdx,rax
  mov    eax,DWORD PTR [rbp-0x4]
  mov    esi,eax
  mov    rax,rdx
  call   rax
  nop
  leave
  ret

Lambda 可以作为函数参数传递。我们可以使用 `decltype` 来指定其类型。如果期望的是普通函数指针，则会在内部调用一个特殊的调用函数来处理该调用。如果期望的是 Lambda 类型参数，则会调用 Lambda 函数对象的 `operator()`。

### 对应的汇编语言片段：

```
apply:
mov qword ptr [rsp+10h], rdx
mov dword ptr [rsp+8], ecx
mov [rsp], ebx
mov rax, qword ptr [rsp+8]
mov qword ptr [rsp+20h], rax
mov rcx, qword ptr [rsp+20h]
call qword ptr [rsp+20h]
add rsp, 30h
ret
```

```
apply2:
// sizeof(negate) == 1
mov byte ptr [rsp+10h], dl
mov [rsp+8], ecx
sub rsp, 20h
lea rcx, [rsp+20h]
call negate::<lambda<>::operator()>
add rsp, 20h
ret
```

## Lambda 参数优化

```cpp
auto negate = [](int x) { return -x; };

int apply3(int arg, const decltype(negate)& crf)
{
    return crf(arg);
}

void bar()
{
    apply3(103, negate);
}
```

如果按引用传递 Lambda，则不会发生函数对象拷贝。

在反汇编中，我们看到通过 RDX 传递的函数对象地址，它随后成为 `operator()` 的隐式 RCX 参数：

```
apply3:
mov qword ptr [rsp+10h],rdx
mov dword ptr [rsp+8],ecx
sub rsp,28h
mov edx,dword ptr [rsp+30h]
mov rcx,qword ptr [rsp+38h]
call negate::<lambda>::operator()
add rsp,28h
ret
```

## 作为未命名函数的 Lambda

```cpp
int apply(int arg, int (*pf)(int))
{
    return pf(arg);
}

void foo()
{
    int b=0;
    apply(100, [](int x) -> int { return -x-4; });
    apply(100, [=](int x) { return -x-b; });
}
```

然而，Lambda 最常见的用法是在局部上下文中作为未命名函数。在这种情况下，会创建一个临时函数对象。但是，如果在期望函数指针的地方传递 Lambda，则不允许上下文捕获。

```
lea rdx, ["2"::<lambda_1>::<lambda_invoker_cdecl>]
mov ecx, 64h
call apply
...
lambda_invoker_cdecl:
mov dword ptr [rsp+8], ecx
sub rsp, 38h
mov edx, dword ptr [rsp+40h]
lea rcx, [rsp+20h]
call "2"::<lambda_1>::operator()
add rsp, 38h
ret
```

## std::function Lambda 参数

```cpp
int apply4(int arg, std::function<int(int)> f) {
    return f(arg);
}

void foo() {
    int b{0};
    apply4(100, [=](int x) -> int { return -x; });
}
```

调用 apply4

为了允许传递捕获上下文的 Lambda，我们可以使用 `std::function`。

代码示例及其对应的汇编语言：

```cpp
int apply4(int arg, std::function<int(int)> f)
{
    return f(arg);
}

void foo()
{
    int b{0};
    apply4(100, [=](int x) -> int { return -x; });
}
```

在反汇编中，我们看到捕获上下文的函数对象构造函数：

```
mov     dword ptr [rsp+19Ch],0
lea     rax,[rsp+148h]
mov     qword ptr [rsp+8B0h],rax
lea     rdx,[rsp+19Ch]
lea     rcx,[rsp+70h]
call    "2"::<lambda_1>::<lambda_1> (00007ff6`39b41de0)
mov     rdx,rax
mov     rcx,qword ptr [rsp+8B0h]
call    _declspec(dllimport _cexdecl(int)>::<function<int
        __cdecl(int)>::"2":<lambda_1>,0>
mov     qword ptr [rsp+8B0h],rax
mov     rdx,qword ptr [rsp+8B0h]
mov     ecx,64h
call    apply4
```





![](img/59e32c1da541051aee481c0c7a058a67_203_0.png)

为了捕获上下文并允许更多的灵活性和效率，现代的做法是使用 auto。

代码示例及其对应的汇编语言：

```cpp
int apply5(int arg, const auto& f)
{
    return f(arg);
}

void foo()
{
    int b{0};

    apply5(100, [=](int x) -> int { return -x; b; });
}
```

在反汇编中，我们看到所有必要的函数都已自动生成：

```
mov     dword ptr [rsp+154h], 0
lea     rdx, [rsp+154h]
lea     rcx, [rsp+88h]
call    '2'::<lambda_1>::<lambda_1>
mov     rdx, rax
mov     ecx, 64h
call    apply5<2':::<lambda_1> >
...
apply5<2':::<lambda_1> >:
mov     dword ptr [rsp+10h], rdx
mov     dword ptr [rsp+8], ecx
sub     rsp, 28h
mov     edx, dword ptr [rsp+30h]
mov     rcx, qword ptr [rsp+38h]
call    '2'::<lambda_1>::operator()
add     rsp, 28h
ret
```

## 作为返回值的 Lambda

```cpp
auto getFunc(int par) {
    return [par](int x) { return -x - par; };
}

void foo() {
    getFunc(200)();
}
```

mov     eax, DWORD PTR [rip+0x2e8b]
    test    eax, eax
    je      .LBB0_1
### BB###0:
    mov     eax, DWORD PTR [rip+0x2e86]
    call    *%rax
.LBB0_1:
    add     rsp, 8
    ret
getFunc(int):
    push    rax
    mov     DWORD PTR [rsp], edi
    mov     eax, DWORD PTR [rsp]
    mov     DWORD PTR [rsp+4], eax
    mov     DWORD PTR [rsp], 0
    jmp     .LBB1_1
.LBB1_2:
    add     DWORD PTR [rsp], 1
.LBB1_1:
    cmp     DWORD PTR [rsp], 199
    jle     .LBB1_2
    mov     eax, DWORD PTR [rsp]
    pop     rcx
    ret

可以返回 lambda，从而模拟函数式编程中所谓的柯里化特性。

代码示例及其对应的汇编语言：

```cpp
auto getFunc(int par)
{
    return [par](int x) { return -x - par; };
}

void foo()
{
    getFunc(200)(16);
}
```

反汇编显示我们返回底层函数对象：

```
mov edx,0C8h
lea rcx,[rsp+70h]
call getFunc
mov qword ptr [rsp+0B8h],rax
mov edx,10h
mov rcx,qword ptr [rsp+0B8h]
call 'getFunc':'?2'::<lambda_1>::operator()
...
getFunc:
mov dword ptr [rsp+10h],edx
mov qword ptr [rsp+8],rcx
sub rsp,28h
lea rdx,[rsp+38h]
mov rcx,qword ptr [rsp+30h]
call 'getFunc':'?2'::<lambda_1>::<lambda_1>
mov rax,qword ptr [rsp+30h]
add rsp,28h
ret
```

## 虚函数调用

![](img/59e32c1da541051aee481c0c7a058a67_207_0.png)

本节概述了 C++ 中的虚函数调用。

![](img/59e32c1da541051aee481c0c7a058a67_208_0.png)

这些虚函数调用通过为每个结构体提供特定的虚函数表（VTB）来统一实现，其中基础结构体方法的地址（如果有）被替换为派生结构体方法的地址。

与内存图对应的代码示例：

```cpp
struct Base
{
    virtual void vmethod1 () {}
    virtual void vmethod2 () {}
} myBase;

struct Derived : Base
{
    int field;
    void vmethod2 () override {}
} myDerived;
```

![](img/59e32c1da541051aee481c0c7a058a67_209_0.png)

每个具有虚方法的结构体对象都有一个隐式虚函数指针（VPTR）作为其第一个成员，其中包含相应结构体虚函数表的地址。因此，从基础结构体指针发出的每个虚函数调用都是一种与类型无关的调用，目标函数地址可以根据虚函数表地址和虚函数偏移量轻松计算。

与内存图对应的代码示例：

```cpp
Base *pMyBase = &myBase;
pMyBase->vmethod2();
pMyBase = &myDerived;
pMyBase->vmethod2();
```

C++ 模板和模板元编程是一个广阔的宇宙。本介绍中我们只涉及普朗克长度级别的内容。

## 为什么使用模板？

- 编写更少代码，可重用性
- 更好的抽象，类型安全
- 性能，灵活性
- 元函数，元编程

在以下幻灯片中，我们简要介绍各种“为什么”方面。

## 可重用性

![](img/59e32c1da541051aee481c0c7a058a67_212_0.png)

```cpp
template<typename T>
T add (const T& op1, const T& op2)
{
   return op1 * op2;
}
void foo()
{
   add<int>(1, 2);
   add<struct S>(struct S(1), struct S(2));
}
```

```cpp
struct S
{
   S(int val) : val(val) {}
   S operator+(const S & s) const {
      S operatand(val + s.val);
      return operatand;
   }
   int val;
};
// operators: const S &, const S &, S &
// return S(val + s.val);
```

模板允许我们以更高的抽象级别编写更少代码，并将实现细节委托给编译器。编译器会检查模板参数是否兼容，例如，它们是否实现了所需的操作和方法。

代码示例：

```cpp
template<typename T>
T add (const T& op1, const T& op2)
{
   return op1 + op2;
}
void foo()
{
   add<int>(1, 2);
   add<struct S>(struct S(1), struct S(2));
}
```

```cpp
struct S
{
    S(int _val) : val(_val) {}
    S operator+(const S& s) const
    {
        return S(val + s.val);
    }
    int val;
};
// S operator+(const S& s1, const S& s2)
// {
//     return S(s1.val + s2.val);
// }
```

![](img/59e32c1da541051aee481c0c7a058a67_214_0.png)

以下代码为结构体、函数和（最近的）变量模板类别提供了示例：

```cpp
template <typename T> struct TStruct { T data; };
struct TStruct<int> ts;

struct FStruct
{
    template <typename T> T zero() { return T(0); }
} fs;
fs.zero<int>();

template <typename T> T zero{0};
auto z = zero<int>;
```

## 模板参数的类型

- 类型参数

```cpp
template <typename T> ...
```

- 非类型参数

```cpp
template <int > decltype(c) constant() { return c; }
constant<1>();
```

```
call constant<>
...
constant<1>:
257 00007ff6da73fa0 mov eax,1
257 00007ff6da73fa5 ret
```

模板参数有两类：类型和非类型。

代码示例及其对应的汇编语言：

```cpp
template <int > decltype(c) constant() { return c; }
constant<1>();
```

非类型模板参数允许生成具有明确目的的非常紧凑的代码：

```
call constant<>
...
constant<1>:
257 00007ff6da73fa0 mov eax,1
257 00007ff6da73fa5 ret
```

![](img/59e32c1da541051aee481c0c7a058a67_216_0.png)

与指针转换相比，通用模板代码通过检查所需操作和兼容类型来强制执行类型安全。

代码示例：

```cpp
struct S
{
    S(int _val) : val(_val) {}
    S operator+(const S &s) const {
        return S(val + s.val);
    }
    int val;
};

struct M
{
    M(int _val) : val(_val) {}
    int val;
};
```

```cpp
template <typename T>
T add (const T& op1, const T& op2)
{
    return op1 + op2;
}
void foo()
{
    add(struct M(1), struct M(2));
}
```

## 灵活性

```cpp
template<>
M add<M> (const M& op1,
                 const M& op2)
{
    return op1.val + op2.val;
}

void foo()
{
    add<struct M>(struct M(1), struct M(2));
}

template<> decltype(13) constant<13>() { return 14; }
```

也可以出于性能和其他原因，为特定类型特化模板定义。

代码示例：

```cpp
template<>
M add<M> (const M& op1,
                 const M& op2)
{
    return op1.val + op2.val;
}

void foo()
{
    add<struct M>(struct M(1), struct M(2));
}

template<> decltype(13) constant<13>() { return 14; }
```

![](img/59e32c1da541051aee481c0c7a058a67_219_0.png)

元函数转换类型：它们以类型作为参数，并以类型作为输出。

代码示例：

```cpp
// f: Value -> Value
// mf: Type -> Type

template <typename T>
struct Pointer
{
    // typedef T* type;
    using type = T*;
};

Pointer<int>::type pInt; // int *pInt;
Pointer<int*>::type ppInt; // int **ppInt;
Pointer<struct M>::type pM; // struct M *pM;
```





## 迭代器作为指针

![](img/59e32c1da541051aee481c0c7a058a67_220_0.png)

现在，我们从指针的角度鸟瞰标准库容器、迭代器和算法。

### 容器

- std::array
- std::vector
- std::deque
- std::(forward_)list
- std::(unordered_)(multi)set
- std::(unordered_)(multi)map
- std::stack
- std::(priority_)queue

标准C++库中有许多容器类型（以前称为STL，标准模板库）。在本课程版本中，我们不深入探讨它们的具体细节。我们希望这些名称能直观地暗示其语义。

### 迭代器

```cpp
std::vector<int> v{1, 2, 3, 4, 5};
std::vector<int>::iterator it = v.begin();
while (it != v.end())
{
    std::cout << *it;
    ++it;
}
int a[5]{ 1, 2, 3, 4, 5 };
int *pa = &a[0];
while (pa != &a[5])
{
    std::cout << *pa;
    ++pa;
}
```

迭代器是指针的抽象。你可以像指针递增/递减一样移动它（取决于容器语义），并可以像指针一样解引用它以获取值：

```cpp
std::vector<int> v{1, 2, 3, 4, 5};
std::vector<int>::iterator it = v.begin();
while (it != v.end())
{
    std::cout << *it;
    ++it;
}
int a[5]{ 1, 2, 3, 4, 5 };
int *pa = &a[0];
while (pa != &a[5])
{
    std::cout << *pa;
    ++pa;
}
```

### 常量迭代器

```cpp
std::vector<int> v{1, 2, 3, 4, 5};
std::vector<int>::const_iterator cit = v.cbegin();
while (cit != v.cend())
{
    std::cout << *cit;
    ++cit;
}
int a[5]{ 1, 2, 3, 4, 5 };
const int *cpa = &a[0];
while (cpa != &a[5])
{
    std::cout << *cpa;
    ++cpa;
}
```

像指向常量值的指针一样，存在常量迭代器：

```cpp
std::vector<int> v{1, 2, 3, 4, 5};
std::vector<int>::const_iterator cit = v.cbegin();
while (cit != v.cend())
{
    std::cout << *cit;
    ++cit;
}
int a[5]{ 1, 2, 3, 4, 5 };
const int *cpa = &a[0];
while (cpa != &a[5])
{
    std::cout << *cpa;
    ++cpa;
}
```

### 指针作为迭代器

```
int a[5]{ 1, 2, 3, 4, 5 };
int *itar = std::begin(arr);
// auto itarr = std::begin(arr);
while (itar != std::end(arr))
{
    std::cout << *itar;
    ++itar;
}

const int *citar = std::cbegin(arr);
while (citar != std::cend(arr))
{
    std::cout << *citar;
    ++citar;
}
```

指针也可以被视为迭代器：

```
int a[5]{ 1, 2, 3, 4, 5 };
int *itar = std::begin(arr);
// auto itarr = std::begin(arr);
while (itar != std::end(arr))
{
    std::cout << *itar;
    ++itar;
}

const int *citar = std::cbegin(arr);
while (citar != std::cend(arr))
{
    std::cout << *citar;
    ++citar;
}
```

### 算法

```cpp
std::vector<int> v{2, 1, 3, 5, 4};
std::sort(v.begin(), v.end());

int arr[5]{ 2, 1, 3, 5, 4 };
std::sort(std::begin(arr), std::end(arr));
```

迭代器和容器、作为迭代器的指针以及数组都可以与C++标准库算法一起使用。

代码示例：

```cpp
std::vector<int> v{2, 1, 3, 5, 4};
std::sort(v.begin(), v.end());

int arr[5]{ 2, 1, 3, 5, 4 };
std::sort(std::begin(arr), std::end(arr));
```

## 内存所有权

![](img/59e32c1da541051aee481c0c7a058a67_226_0.png)

我们现在来看常见的内存所有权问题，并了解它们在现代C++中是如何解决的。

### 指针作为所有者

- 分配后动态内存的所有权
- 包含分配内存的地址
- 可以尝试读/写/执行/释放

指针可以被视为动态分配内存的所有者，因为它们包含地址，并且可以通过它们访问该内存。

### 指针所有者的问题

- 复制指针内容后的共享所有权
- 泄漏：在未释放的情况下覆盖先前的地址
- 多次释放
- 悬空指针指向已释放的内存
- 泄漏：在超出作用域前未释放

然而，手动指针使用容易出现多种错误：由于可能的共享所有权导致的问题、由于可能的多次释放导致的崩溃，以及由于悬空指针和超出作用域导致的内存泄漏。

## 智能指针

![](img/59e32c1da541051aee481c0c7a058a67_229_0.png)

为了解决内存所有权问题，现代C++在其标准库中包含了几种智能指针。

### 基本设计

- 具有模拟指针行为（如解引用）的运算符的结构
- 封装原始指针
- 限制不良行为
- 包含跟踪副本的引用计数
- 提供析构函数，如果引用计数变为0则释放内存

智能指针应包含与原始指针类似的功能，以便在重构旧代码时无缝使用，并同时消除原始指针使用中的大部分（如果不是全部）问题。

### 独占指针

```cpp
std::unique_ptr<int> foo(std::unique_ptr<int> pPar)
{
    std::unique_ptr<int> pint(pPar.release());
    assert(pPar == nullptr);
    int n = *pint; // *pint.get();
    return pint;
}

void barU()
{
    std::unique_ptr<int> pintPar(new int(0));
    std::unique_ptr<int> pintRes;
    assert(pintRes == nullptr);
    pintRes = foo(std::move(pintPar));
    assert(pintPar == nullptr && pintRes != nullptr);
}
```

对于不具有共享功能的智能指针，应使用`unique_ptr`。复制必须转移所有权，使源指针变为nullptr。

代码示例：

```cpp
std::unique_ptr<int> foo(std::unique_ptr<int> pPar)
{
    std::unique_ptr<int> pint(pPar.release());
    assert(pPar == nullptr);
    int n = *pint; // *pint.get();
    return pint;
}

void barU()
{
    std::unique_ptr<int> pintPar(new int(0));
    std::unique_ptr<int> pintRes;
    assert(pintRes == nullptr);
    pintRes = foo(std::move(pintPar));
    assert(pintPar == nullptr && pintRes != nullptr);
}
```

### 作为独占指针的句柄

```cpp
// HANDLE hXXX = CreateXXX(...);
// CloseHandle(hXXX);

auto hDeleter =
[](auto ph)
{
    if (ph && (*ph != INVALID_HANDLE_VALUE))
        ::CloseHandle(*ph);
};

using Handle = std::unique_ptr<HANDLE, decltype(hDeleter)>;
```

资源句柄是独占指针的良好候选者，但应提供自定义删除机制。

代码示例：

```cpp
// HANDLE hXXX = CreateXXX(...);
// CloseHandle(hXXX);

auto hDeleter =
[](auto ph)
{
    if (ph && (*ph != INVALID_HANDLE_VALUE))
        ::CloseHandle(*ph);
};

using Handle = std::unique_ptr<HANDLE, decltype(hDeleter)>;
```

### 共享指针

```cpp
std::shared_ptr<int> fooS(std::shared_ptr<int> pintPar)
{
    std::shared_ptr<int> pint(pintPar);
    assert(pintPar != nullptr &&
           pint.use_count() == 3 && pintPar.use_count() == 3);
    int n = *pint;
    return pint;
}

void barS()
{
    std::shared_ptr<int> pintPar(new int(0));
    std::shared_ptr<int> pintRes;
    assert(pintRes == nullptr &&
           pintPar.use_count() == 1);
    pintRes = fooS(pintPar);
    assert(pintRes != nullptr && pintRes != nullptr &&
           pintRes.use_count() == 2 && pintPar.use_count() == 2);
}
```

如果我们希望自由复制指针，所有新副本都指向同一内存，那么`shared_ptr`就是我们的选择：

```cpp
std::shared_ptr<int> fooS(std::shared_ptr<int> pintPar)
{
    std::shared_ptr<int> pint(pintPar);
    assert(pintPar != nullptr &&
           pint.use_count() == 3 && pintPar.use_count() == 3);
    int n = *pint;
    return pint;
}

void barS()
{
    std::shared_ptr<int> pintPar(new int(0));
    std::shared_ptr<int> pintRes;
    assert(pintRes == nullptr &&
           pintPar.use_count() == 1);
    pintRes = fooS(pintPar);
    assert(pintRes != nullptr && pintRes != nullptr &&
           pintRes.use_count() == 2 && pintPar.use_count() == 2);
}
```

## RAII

![](img/59e32c1da541051aee481c0c7a058a67_234_0.png)

最后，RAII惯用法专门关于管理资源，包括内存，



## RAII 定义

```cpp
struct Resource
{
    // Resource Acquisition Is Initialization
    Resource()
    {
        // acquire resource, e.g., new
        // initialize resource, e.g., set memory values to 0
    }

    // Includes resource release
    ~Resource()
    {
        // release resource, e.g., delete
    }
};
```

RAII 结构在其构造函数中封装了同时的“原子”资源获取和初始化，并在其析构函数中包含资源释放逻辑。

代码示例：

```cpp
struct Resource
{
    Resource()
    {
        // acquire resource, e.g., new
        // initialize resource, e.g., set memory values to 0
    }

    ~Resource()
    {
        // release resource, e.g., delete
    }
};
```

![](img/59e32c1da541051aee481c0c7a058a67_236_0.png)

使用 RAII 惯用法有几个优势。当离开作用域时，它会由于调用析构函数而自动释放资源：

```cpp
void foo() { Resource r; }
```

在存在异常的情况下，析构函数会自动释放获取的资源。所有这些都有助于可预测的资源生命周期。

```cpp
try
{
    Resource r;
    throw -1;
}
catch (...)
{
}
```

## 句柄 RAII

```cpp
struct RAII_HANDLE : Handle
{
    RAII_HANDLE(HANDLE h) : Handle(gh, hDeleter), h(h) {}
    void operator=(HANDLE h) { Handle::reset(); h = h; }
    operator HANDLE() const { return h; }
private:
    HANDLE h;
};

int foo()
{
    RAII_HANDLE hFile = ::CreateFile(...);
    if (hFile == INVALID_HANDLE_VALUE)
        return -1;
    // ...
    return 0;
}
```

使用 RAII 惯用法封装 Windows 句柄的代码示例。我们重复使用上一张“作为唯一指针的句柄”幻灯片中的 Handle 类型：

```cpp
struct RAII_HANDLE : Handle
{
    RAII_HANDLE(HANDLE h) : Handle(gh, hDeleter), h(h) {};
    void operator=(HANDLE h) { Handle::reset(); h = h; }
    operator HANDLE() const { return h; }
private:
    HANDLE h;
};

int foo()
{
    RAII_HANDLE hFile = ::CreateFile(...);
    if (hFile == INVALID_HANDLE_VALUE)
        return -1;
    // ...
    return 0;
}
```

![](img/59e32c1da541051aee481c0c7a058a67_238_0.png)

本期的最后一部分是关于 C++ 中的线程和同步。

![](img/59e32c1da541051aee481c0c7a058a67_239_0.png)

使用原始 Windows API 进行传统 C/C++ 线程编程是有限的。传递任何参数类型并对其进行强制转换容易出错。

代码示例：

```cpp
// typedef DWORD WINAPI (WINAPI *PTHREAD_START_ROUTINE)(
//     LPVOID lpThreadParameter
// );
// typedef PTHREAD_START_ROUTINE LPTHREAD_START_ROUTINE;

DWORD WINAPI threadProc(void *param)
{
    Sleep((int)param * 1000);
    return 0;
}

void foo()
{
    CreateThread(NULL, 0, threadProc, (void *)5, 0, NULL);
}
```

![](img/59e32c1da541051aee481c0c7a058a67_240_0.png)

合适的 C++ 标准库线程允许利用现代 C++ 抽象的强大功能。请还注意 jthread 的存在，它结合了线程创建和 join：

```cpp
// functions, function objects, lambdas
void threadProcCpp(int param, std::wstring msg)
{
    ::Sleep(param * 1000);
    ::MessageBox(NULL,
        (L"New Thread Created! " + msg).c_str(),
        L"Thread Check", MB_OK | MB_SETFOREGROUND);
}

void foo()
{
    std::thread threadCpp(threadProcCpp, 6, L"Hello");
    // ...
    threadCpp.join();
    // std::jthread threadCpp(threadProcCpp, 6, L"Hello");
}
```

## 同步问题

```cpp
long long counter{0};

void threadProcCpp(std::wstring msg)
{
    while (true)
    {
        std::wcout << msg << L": " << ++counter << std::endl;
    }
}

void foo()
{
    std::jthread thread1(threadProcCpp, L"Hello1");
    std::jthread thread2(threadProcCpp, L"Hello2");
}

// Hello2: 1694
// : 1695
```

在代码示例中，来自不同线程的 << 运算符输出混杂在一起，看起来像乱码：

```cpp
long long counter{0};

void threadProcCpp(std::wstring msg)
{
    while (true)
    {
        std::wcout << msg << L": " << ++counter << std::endl;
    }
}

void foo()
{
    std::jthread thread1(threadProcCpp, L"Hello1");
    std::jthread thread2(threadProcCpp, L"Hello2");
}

// Hello2: 1694
// : 1695
```

## 同步解决方案

```cpp
std::atomic<long> counter{0};
std::mutex m;
void threadProcCpp(std::wstring msg)
{
    while (true)
    {
        std::scoped_lock lock {m};
        std::wcout << msg << L": " << ++counter << std::endl;
    }
}
void foo()
{
    std::jthread thread1(threadProcCpp, L"Hello1");
    std::jthread thread2(threadProcCpp, L"Hello2");
}
```

以下代码示例通过使用互斥锁实现的 scoped_lock 来保护访问，从而解决数据竞争问题：

```cpp
std::atomic<long> counter{0};
std::mutex m;
void threadProcCpp(std::wstring msg)
{
    while (true)
    {
        std::scoped_lock lock {m};
        std::wcout << msg << L": " << ++counter << std::endl;
    }
}
void foo()
{
    std::jthread thread1(threadProcCpp, L"Hello1");
    std::jthread thread2(threadProcCpp, L"Hello2");
}
```

## 资源

![](img/59e32c1da541051aee481c0c7a058a67_243_0.png)

现在，我有几张关于参考资料和进一步阅读资源的幻灯片。

## C 和 C++

- 我通往现代 C++ 之路
- C++ 之旅，第三版
- 安全拥抱现代 C++
- cppreference

我截至 C++17 的阅读列表：

- **我通往现代 C++ 之路**
  https://www.linkedin.com/pulse/my-road-modern-c-dmitry-vostokov/
- **cppreference**
  https://en.cppreference.com/w/

还推荐两本最近的书籍：

- C++ 之旅，第三版
- 安全拥抱现代 C++

## 阅读基于 Windows 的代码

旧版 Windows 代码和 C 语言

- 第 1 部分
- 第 2 部分
- 第 3 部分
- 第 4 部分
- 第 5 部分
- 第 6 部分

2004 年，我开发了关于阅读基于 Windows 的代码的培训课程。它结合了 Windows 特定类型和所需的 C 语言知识，以跟进基本 SDK 示例。

- 第 1 部分
  https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart1.pdf
- 第 2 部分
  https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart2.pdf
- 第 3 部分
  https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart3.pdf
- 第 4 部分
  https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart4.pdf
- 第 5 部分
  https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart5.pdf

## 第 6 部分

https://patterndiagnostics.com/Training/Reading-Windows-based-Code-Part6.pdf

## Windows (C 和 C++)

- Windows 编程，第 5 版
- ATL 内部机制
- Windows 图形编程：Win32 GDI 和 DirectDraw
- DirectX 12 3D 游戏编程入门
- 通过 C/C++ 学习 Windows
- 面向开发者的 Windows 7 介绍
- 精通 Windows 8 C++ 应用开发
- Windows 系统编程，第 4 版
- Windows 10 系统编程
- Windows 内核编程，第 2 版
- Windows 上的并发编程
- 旧事新说
- 游戏音频与视频编程基础
- 软件应用开发：Visual C++、MFC 和 STL 教程
- Dump2Picture

## 旧事新说

https://devblogs.microsoft.com/oldnewthing/

以下项目在 Windows API 的上下文中说明了 RAII 等惯用法：

## Dump2Picture

https://bitbucket.org/softwarediagnostics/dump2picture

推荐以下 Windows C 和 C++ 书籍：

- Windows 编程，第 5 版
- ATL 内部机制
- Windows 图形编程：Win32 GDI 和 DirectDraw
- DirectX 12 3D 游戏编程入门
- 通过 C/C++ 学习 Windows
- 面向开发者的 Windows 7 介绍
- 精通 Windows 8 C++ 应用开发
- Windows 系统编程，第 4 版
- Windows 10 系统编程
- Windows 内核编程，第 2 版
- Windows 上的并发编程
- 游戏音频与视频编程基础
- 软件应用开发：Visual C++、MFC 和 STL 教程





## 培训（Windows C 和 C++）

- Windows 调试、反汇编和逆向实践基础，第二版
- Windows 内存转储分析加速，第六版
- Windows 调试加速，第三版
- 反汇编、重构和逆向加速，第三版
- 软件诊断 Windows API 加速

## 使用 Windows C 和 C++ 的其他培训课程：

- Windows 调试、反汇编和逆向实践基础，第二版
  https://www.patterndiagnostics.com/practical-foundations-windows-debugging-disassembling-reversing
- Windows 内存转储分析加速，第六版
  https://www.patterndiagnostics.com/accelerated-windows-memory-dump-analysis-book
- Windows 调试加速，第三版
  https://www.patterndiagnostics.com/accelerated-windows-debugging-book
- 反汇编、重构和逆向加速，第三版
  https://www.patterndiagnostics.com/accelerated-disassembly-reconstruction-reversing-book
- 软件诊断 Windows API 加速
  https://www.patterndiagnostics.com/accelerated-windows-api-book

