# C++ 自学指南：每天一小时（第9版，C++20 覆盖）






## 简介

C++ 的飞速发展推动了机器学习和人工智能时代的到来。您可以使用 C++20 编写比以往任何时候都更简单、更强大的应用程序。本书详细分析了近 300 个可编译的代码示例，介绍了重要的 C++20 语言特性，并描述了它们的内部工作原理。

除了解释 C++ 的基础知识外，本书还教授专业 C++ 编程中必不可少的语言特性。您将学习面向对象编程的基础知识；基本的标准模板库特性和算法；以及 C++20 概念、范围、视图和适配器等内容。无论您是初学者还是专业程序员，都会发现本书具有巨大的价值和支持。

## 谁应该阅读本书？

要从本书中受益——本书从 C++ 的基础知识开始——您只需要有学习 C++ 语言的愿望和探究事物运作方式的好奇心。现有的 C++ 编程知识不是先决条件。如果您已经了解 C++ 并想了解近年来对该语言所做的补充，也可能会发现本书很有帮助。如果您是专业程序员，第三部分“学习标准模板库 (STL)”、第四部分“Lambda 表达式和 STL 算法”以及第五部分“高级 C++ 概念”必将帮助您创建更好、更实用的 C++ 应用程序。

> **注释**
>
> 访问出版社网站并在 informit.com/register 注册本书，以便方便地获取本书可能提供的任何更新、下载内容或勘误表。

## 本书的组织结构

您可以根据自己当前的 C++ 熟练程度，选择从本书的哪个部分开始阅读。本书分为五个部分：

- 第一部分，“基础知识”，将引导您编写简单的 C++ 应用程序。在此过程中，它将向您介绍在 C++ 代码中最常见的关键字。
- 第二部分，“面向对象 C++ 编程基础”，将教授您面向对象编程的原则，例如封装、抽象、继承和多态。第9课，“类和对象”，还将教您编写拷贝构造函数的重要性，以及使用移动构造函数来优化性能。第12课，“运算符类型和运算符重载”，将向您介绍 C++20 三路比较运算符，由于其形状 (<=>)，它被称为太空船运算符。第14课，“宏和模板简介”，将教您如何编写强大的泛型 C++ 代码。
- 第三部分，“学习标准模板库 (STL)”，将帮助您使用 STL 类和容器编写高效且实用的 C++ 代码。例如，在本部分中，您将学习 `std::string` 如何使字符串连接操作变得安全且简单。第17课，“STL 动态数组类”，和第18课，“STL `list` 和 `forward_list`”，将教您如何使用标准化的动态数组和链表，因此您无需自行编程。您将熟悉在第20课，“STL `map` 和 `multimap`”中使用关联容器（如 `std::map` 和 `std::multimap`）存储的键/值对。
- 第四部分，“Lambda 表达式和 STL 算法”，首先解释如何编程函数对象。第22课，“Lambda 表达式”，讨论了无名函数对象的实现。您将学习使用各种算法，这些算法可帮助您对容器执行操作，例如查找元素、删除元素和排序元素，如第23课，“STL 算法”中所述。
- 第五部分，“高级 C++ 概念”，首先解释智能指针和异常处理，这两者对应用程序的稳定性和质量有重大贡献。本部分解释了 C++20 中引入的关键特性。第29课，“C++20 概念、范围、视图和适配器”将教您如何使用概念验证模板参数，并使用适配器构造范围中元素的视图。第31课，“C++20 模块和 C++23”将教您关于将取代传统头文件的模块，并以关于下一版 C++ 标准 C++23 中预期发布的语言改进的说明结束。

## 本书使用的约定

在各课中，您将找到以下提供附加信息的元素：

**注释**
这些框提供与周围材料相关的附加信息。

**注意**
这些框会提醒您在特殊情况下可能出现的问题或副作用。

**提示**
这些框描述了编写 C++ 程序的最佳实践。





| DO | DON'T |
| :--- | :--- |
| DO 使用 "Do/Don't" 框来快速了解课程中的基本原则。 | DON'T 不要忽略这些框中提供的有用信息。 |

本书使用不同的字体来区分代码和普通英文。在整个课程中，代码、命令和与编程相关的术语均采用计算机字体显示。

## 本书示例代码

您可以免费从 https://github.com/learncppnow/9E.git 下载本书的代码示例。

## 关于作者

Siddhartha Rao 是 SAP SE 的产品安全副总裁，SAP SE 是全球最值得信赖的企业软件和云服务供应商。Siddhartha 骨子里是一名软件工程师，他深信 C++ 的飞速发展推动了当今机器学习和人工智能时代的到来。使用 C++20，您可以编写比以往任何时候都更简单、更强大的应用程序。在撰写本书时，Siddhartha 精心确保本书中近 300 个可编译的代码示例均附有关于其工作原理的详细分析。

Siddhartha 期待您的评论、评价和反馈！

## 致谢

我谨向我的妻子 Clara 和家人致以诚挚的感谢，感谢他们给予的大力支持，也感谢 Pearson 的编辑团队为本书的出版付出的热情努力！

## 我们希望听到您的声音！

作为本书的读者，您是我们最重要的批评家和评论员。我们重视您的意见，希望了解我们做得好的地方、可以改进的地方、您希望我们出版哪些领域的内容，以及您愿意分享的任何其他宝贵建议。

我们欢迎您的评论。您可以通过电子邮件或书面形式告知我们您喜欢或不喜欢本书的哪些方面，以及我们可以做些什么来让我们的书更好。

请注意，我们无法协助您解决与本书主题相关的技术问题。

写信时，请务必注明本书的书名和作者，以及您的姓名和电子邮件地址。我们将仔细审阅您的评论，并将其分享给参与本书编写的作者和编辑。

电子邮件：community@informit.com

## 读者服务

在 informit.com 注册您的《Sams Teach Yourself C++ in One Hour a Day》副本，即可在线获取下载、更新和勘误表（一经发布即可访问）。要开始注册流程，请访问 informit.com/register 并登录或创建帐户。* 输入产品 ISBN 9780137334681，然后单击 Submit。注册完成后，您将在“已注册产品”下找到任何可用的附加内容。

*请务必勾选希望收到我们的来信，以便获得本产品未来版本的独家折扣。

# 第一部分：基础知识

## 第1课：入门

欢迎阅读《Sams Teach Yourself C++ in One Hour a Day》！您已准备好开始成为一名熟练的 C++ 程序员。

在本课中，您将了解：

- C++ 为何是软件开发的标准
- 如何输入、编译和链接您的第一个可运行 C++ 程序
- C++20 中的新增内容

### C++ 简史

编程语言的目的是便于轻松使用计算资源。C++ 并非新语言，而是一种广泛使用且不断发展的语言。截至撰写本文时，C++ 的最新版本称为 C++20。它由国际标准化组织（ISO）批准，并于 2020 年 12 月发布。该语言的先前修订版分别称为 C++17（2017 年发布）、C++14（2014 年发布）和 C++11（2011 年发布）。

### 与 C 的关系

C++ 最初由 Bjarne Stroustrup 于 1979 年在贝尔实验室开发，旨在成为 C 的继任者。然而，与 C 不同，C++ 旨在成为一种面向对象的语言，实现继承、抽象、多态和封装等概念。C++ 包含用于封装成员数据和成员方法的类。这些成员方法是可操作成员数据的函数。这种组织方式帮助程序员将数据与要对其执行的操作建模在一起。流行的 C++ 编译器也继续支持 C 语言编程，为两者提供无缝集成，从而实现高度的向后兼容性。

> **注意**
> 
> 了解 C 语言编程不是学习 C++ 的先决条件。如果您的目标是学习像 C++ 这样的面向对象编程语言，则可以直接从本书开始，无需学习像 C 这样的过程式语言。

### C++ 的优势

C++ 被视为一种中级编程语言。它功能多样，可用于无需关心运行硬件具体细节的应用程序的高级编程。C++ 也可用于与硬件紧密协作的库（例如设备驱动程序）的低级编程。因此，C++ 提供了一条最佳的中间路径，帮助程序员开发在性能或资源管理方面无需任何妥协的复杂应用程序。

尽管存在 Java、C# 等其他编程语言，C++ 不仅保持了相关性，而且蓬勃发展并不断演进。这些其他语言由运行时组件解释，该组件为程序员管理资源。运行时使编程相对容易，但它将系统资源抽象化到如此程度，以至于这些语言不适合许多高性能计算需求。因此，C++ 仍然是需要完全控制内存消耗和性能的场景的首选语言。一种分层架构（由用 C++ 编写的 Web 服务器为用 HTML、Java、JavaScript 或 .NET 编写的其他组件提供服务）很常见。C++ 是人工智能和机器学习场景、设备驱动程序、数据库、操作系统、服务，甚至其他编程语言的编译器和解释器的首选语言。

### C++ 标准的演进

由于其受欢迎程度，多年的演进导致 C++ 在许多不同的平台（操作系统）上被接受和采用，大多数平台都使用自己的 C++ 编译器。这种演进导致了编译器特定的偏差，从而引发互操作性问题和移植问题。因此，出现了标准化语言并为编译器制造商提供标准语言规范的需求。

1998 年，C++ 的第一个标准版本由 ISO 委员会在 ISO/IEC 14882:1998 中批准。从那时起，该标准经历了雄心勃勃的变化，改进了语言的可用性并扩展了标准库的支持。如前所述，截至撰写本文时，当前批准的标准版本是 ISO/IEC 14882:2020，通常称为 C++20。

### 注意

当前标准可能并非所有流行编译器都完全支持。因此，本书教授 C++20 中的最新特性，并解释了受良好支持的语言特性，帮助您编写优秀、可运行的 C++ 应用程序。

### 谁在使用 C++ 编写的程序？

用 C++ 编写的应用程序、操作系统、解释器、Web 服务、数据库和企业软件应用程序的清单非常长。无论您是谁或如何使用计算资源，很可能都在使用用 C++ 编写的软件。例如，Google 的 V8 JavaScript 引擎是用 C++ 编写的。它是流行浏览器以及 Node.js 等服务器技术的组成部分。

C++ 是物理学家、数学家和数据科学家研究工作的首选语言。使用机器学习算法的人工智能兴起，得益于 C++ 实现的高性能计算。

### 编程 C++ 应用程序

当您打开喜欢的浏览器或文字处理应用程序时，您正在指示处理器运行该程序的可执行文件。可执行文件是最终产品，应该实现程序员预期的目标。

### 构建可执行文件的步骤

使用 C++ 编程是创建可在操作系统上运行的可执行文件的第一步。在 C++ 中创建应用程序的基本步骤如下：

- 1. 使用文本编辑器输入 C++ 代码。此文本编辑器通常是代码编辑器或集成开发环境 (IDE)
- 2. 使用 C++ 编译器编译代码，该编译器会创建包含在“目标文件”中的机器语言版本。
- 3. 使用链接器链接目标文件以获取可执行文件（例如 Windows 中的 .exe）。

在编译步骤中，通常包含在扩展名为 .cpp 的文本文件中的 C++ 代码会被转换为处理器可执行的字节码。编译器一次转换一个代码文件，生成带有 .o 或 .obj 扩展名的目标文件，并忽略对另一文件中代码的依赖。

### 提示

流行的编译器包括 GNU 项目的 g++、LLVM 的 clang++ 以及 Microsoft Visual C++ (MSVC) 编译器。g++ 和 clang++ 经常用于 Linux 和 macOS 环境，而 MSVC 是 Windows 的首选编译器。

截至撰写本文时，没有编译器承诺完全支持 C++20，但 g++ 和 MSVC 比其他编译器更好。

链接器是一种工具，用于解决 .obj 文件之间的未决依赖项。在链接成功的情况下，它会创建可供程序员执行和分发的可执行文件。成功编译和链接的过程称为构建可执行文件。

### 提示

通过浏览器访问的在线编译器可能是开始编辑、编译和执行简单 C++ 应用程序的最快方式。搜索“在线 C++ 编译器”并尝试找到的选项。使用任何编译器时，在编译本书中介绍的新语言特性时，请注意 C++20 支持。





## 分析错误和调试

应用程序很少能在首次运行时按预期编译和执行。用任何语言（包括C++）编写的庞大或复杂的应用程序，需要作为测试工作的一部分进行多次运行，以识别代码中的错误（称为bug）。修复bug后，可执行文件会被重新构建，测试过程继续。因此，除了编程、编译和链接这三个步骤之外，软件开发还涉及一个称为调试的步骤，程序员在其中分析代码中的错误并修复它们。良好的开发环境提供有助于调试的工具和功能。

## 集成开发环境

程序员通常使用集成开发环境（IDE），它在统一的用户界面中集成了编程、编译、链接和调试。

如果您希望使用IDE来编程C++，可以安装众多免费可用的C++ IDE和编译器之一来开始学习。一些流行的IDE包括适用于Linux的Eclipse和Code::Blocks、适用于macOS的Xcode，以及适用于Windows的Microsoft Visual Studio。

| 做 | 不要 |
| :--- | :--- |
| 将C++文件保存为.cpp扩展名。使用简单文本编辑器、代码编辑器或IDE来编写代码。 | 不要为C++文件使用.c扩展名，因为某些编译器会将此类文件编译为C程序而非C++程序。 |
| | 不要使用文字处理软件编写代码，因为自动更正和文本格式可能导致编译器错误。 |

## 编写您的第一个C++应用程序

既然您了解了涉及的工具和步骤，是时候编写您的第一个C++应用程序了。您将遵循传统，让您的第一个程序在屏幕上显示“Hello World！”。

如果您使用的是Linux或macOS，可以使用您熟悉的文本编辑器（我在Ubuntu上使用了`gedit`）创建一个包含清单1.1所示内容的文件。然后将其保存为以扩展名`.cpp`结尾的名称，例如`hello.cpp`。

如果您使用的是带Xcode的macOS，请按照以下步骤创建新的C++项目：

- 1. 通过菜单选项“文件，新建，项目”调用新建项目向导。
- 2. 选择命令行工具并单击下一步。
- 3. 选择产品名称，例如Hello。选择语言C++并单击下一步。
- 4. 将`main.cpp`中任何自动生成的内容替换为清单1.1所示的代码片段。

如果您使用的是带Microsoft Visual Studio的Windows，请按照以下步骤创建新的C++项目：

- 1. 通过菜单选项“文件，新建，项目”调用新建项目向导。
- 2. 选择C++，选择控制台应用类型，并单击下一步。
- 3. 为您的项目命名，例如Hello，单击创建。
- 4. 将`Hello.cpp`中任何自动生成的内容替换为清单1.1所示的代码片段。

## 清单1.1 Hello.cpp，Hello World程序

```
1: #include <iostream>
2:
3: int main()
4: {
5:    std::cout << "Hello World!" << std::endl;
6:   return 0;
7: }
```

这个简单的应用程序仅使用`std::cout`在屏幕上显示惯例的“Hello World！”问候语。`std::endl`指示`cout`通过插入换行符来结束该行，应用程序通过向操作系统返回0来退出。

## 提示

您可能会在清单1.1中看到第5行的变体，形式如下：

```
5:   std::cout << "Hello World!\n";
```

程序的输出不会改变。“Hello World!\n”以`\n`的形式包含换行符，因此不需要再使用`cout::endl`额外插入。

本书中的一些代码示例使用`\n`来帮助将一行代码适应印刷页面的一行。

## 注释

若要默读程序，了解如何发音特殊字符和关键字可能会有所帮助。

例如，您可以将#include读作“hash-include”。您也可以根据所在地区将其称为“sharp-include”或“pound-include”。

同样，您可以将std::cout读作“standard-c-out”。endl是“end-line”。

## 警告

魔鬼藏在细节中：您需要以与清单中显示完全相同的方式输入代码。编译器非常严格，如果您在需要分号的语句末尾错误地放置了一个分号，您可以预期会伴随错误报告的编译失败。出于同样的原因，您不应该使用文字处理软件来编辑代码。

## 提示

诸如Visual Studio Code之类的代码编辑器可免费用于Linux、macOS和Windows。如果您不使用IDE，那么Visual Studio Code可能是编辑代码的下一个最佳选择。

## 构建和执行您的第一个C++应用程序

如果您使用的是GCC的g++编译器，可以打开终端，导航到包含hello.cpp的目录，并使用命令行调用编译器和链接器：

```
g++ -o hello Hello.cpp -std=c++20
```

或者，如果您在macOS上使用clang++编译器，可以按照上述步骤并执行以下命令行：

```
clang++ -o hello Hello.cpp
```

这些命令指示g++和clang++通过编译C++文件Hello.cpp来创建名为hello的可执行文件。

## 在使用g++或clang++时启用C++20功能

要使用`g++`或`clang++`编译特定于C++20的代码，请将参数`-std=c++20`追加到命令行：

```
g++ -o hello Hello.cpp -std=c++20
```

或

```
clang++ -o hello Hello.cpp -std=c++20
```

在编译使用C++20功能的代码时，您将需要它。

如果您使用的是带Xcode的macOS，可以通过选择“产品，运行”来构建和运行您的应用程序。

您在Xcode中编写的程序应该与图1.1所示类似。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_29_0.png)

**图1.1** 在macOS上使用Xcode 12.5编辑的简单“Hello World”C++程序。

## 提示

要在Xcode中编译C++20代码，您需要通过将C++语言方言设置为c++20来显式启用它。您可以在“构建设置”下找到此选项。

如果您在Windows上使用Microsoft Visual Studio，请按Ctrl+F5直接通过IDE运行程序。这将编译、链接并执行您的应用程序。

您在Microsoft Visual Studio中编写的程序应该与图1.2所示类似。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_30_0.png)

图1.2 在Microsoft Visual Studio 2019中编辑的简单“Hello World”C++程序。

## 提示

要在Microsoft Visual Studio中编译C++20代码，您需要通过将“C++语言标准”选项设置为“ISO C++20标准”来显式启用它。您可以在“项目，属性”下找到它。

当您执行`./hello`或`Hello.exe`时，将获得以下输出：

```
Hello World!
```

恭喜！您已踏上学习有史以来最流行、最强大的编程语言之一的道路！

## C++ ISO标准的重要性

清单1.1表明，遵循C++ ISO标准有助于开发可针对多个操作系统编译和执行的代码。

C++的ISO标准使编译器支持保持一致，并实现代码的跨平台可移植性。因此，作为开发人员，您可以面向更广泛的用户群体，而无需为他们偏好的每个操作系统环境专门编程。

## 理解编译器错误

编译器对要求极其严格，但只有优秀的编译器才会努力向您展示代码中错误的位置。要直观地了解这一点，您可以故意在清单1.1中引入一个错误：删除第6行`return`之前第5行末尾的分号(;)。从编译器的角度来看，您在第6行开始了一个新语句，却没有结束第5行的前一个语句——这违反了规则。如果您现在尝试编译代码，将得到类似这样的错误：

```
1.1 Hello World.cpp(6,2): error C2143: syntax error: missing ';' before '}'
```

来自Visual C++的此错误消息以包含错误的文件名开头，接着是它在前一个语句闭合前遇到新语句的行号（在此例中为6），以及错误描述和错误编号（在此例中为C2143）。您可以通过在第六行开头添加分号来修复问题，程序将可以正常编译！

## 注释

在C++中，使用分号(;)是终止语句的有效方式。换行符不会像在VBScript等语言中那样终止C++语句。

因此，C++允许您将语句跨多行编写。也可以在一行中编写多个语句，每个语句以分号结尾。

## C++20中的新特性

对C++标准的修订使得该语言在编程时更易于使用，同时不会牺牲编写高性能应用程序的能力。

C++20由ISO于2020年12月发布，代表该语言现代化的一次重大飞跃。它引入了三路比较运算符（也称为太空船运算符）、模板参数验证、一个新的ranges库（包含视图和适配器，可便于对集合进行强大操作）、多线程的进一步标准化、通过协程提供的同步支持，以及改进的lambda表达式。C++20还引入了*模块*——一项长期期待的功能，它克服了包含头文件(`.h`)的缺点，并大大加快了大型项目中的编译过程。C++20的修订如此彻底，以至于在撰写本文时，没有编译器承诺完全支持C++20标准，尽管提到的编译器正在朝着这个目标取得良好进展。

C++是一种仍在不断发展的语言。预计将在2023年出现的下一次修订中预期的功能，将在本书末尾的第31课“C++20模块和C++23”中介绍。

## 总结

在本课中，您学习了如何编程、编译、链接和执行您的第一个C++



program。本课还简要概述了 C++ 的演变，并通过展示同一程序可以在不同操作系统上使用不同编译器编译，证明了标准的有效性。

## Q&A

Q. 我可以忽略编译器发出的警告消息吗？
A. 编译器有时会发出警告消息。警告与错误不同：出现警告时，相关行在语法上是正确的且可以编译。但是，可能有更好的写法，而优秀的编译器会发出带有修复建议的警告。

你应该注意这些警告并相应地改进你的程序。除非你确定这些是误报，否则不要忽略警告消息。

Q. 解释型语言与编译型语言有何不同？
A. JavaScript、Ruby 和 Python 等语言是解释型语言。此类语言使用解释器读取（解释）脚本文件中的代码并执行所需操作。像 C++ 这样的编译型语言使用构建步骤生成可执行文件，其中包含在处理器上原生执行的指令。

Q. 什么是运行时错误，它们与编译时错误有何不同？
A. 执行应用程序时发生的错误称为运行时错误。你可能在 Windows 上遇到过臭名昭著的“访问违例”，这是由有缺陷的可执行文件引起的运行时错误。编译时错误会中断构建过程。它们指示代码中的语法问题，程序员必须在编译继续之前修复这些问题。

Q. 使用 g++、clang++ 或 MSVC 时，为什么需要显式启用 C++20 特性？为什么它们不是默认开启的？
A. 对 C++ 的修订包括新特性和对现有特性的改进。编译器需要确保现有代码的向后兼容性和执行稳定性。它们通过引入新特性（其中一些仍处于实验模式）来支持 C++20 标准，并使用新的命令行参数，以免现有构建脚本受到影响。

## 工作坊

工作坊提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你有机会运用所学知识。在查看附录 E 中的答案之前，请先尝试回答测验和练习问题，并确保你理解答案后再继续下一课。

## 测验

- 1. 不考虑语法，像 C++ 这样的编译型语言与像 JavaScript 这样的解释型语言有何不同？

- 2. 链接器的作用是什么？

- 3. 正常程序开发周期的步骤有哪些？

## 练习

- 1. 查看以下程序，尝试在不运行它的情况下猜测它的作用：

```
1: #include <iostream>
2: int main()
3: {
4:   int x = 8;
5:   int y = 6;
6:   std::cout << std::endl;
7:   std::cout << x - y << " " << x * y << " " << x + y;
8:   std::cout << std::endl;
9:   return 0;
10: }
```

- 2. 输入练习 1 中的程序，然后编译和链接它。它的作用是什么？它是否按你猜测的方式运行？

- 3. 你认为以下程序中的错误是什么？

```
1: include <iostream>
2: int main()
3: {
4:   std::cout << "Hello Buggy World " << std::endl;
5:   return 0;
6: }
```

- 4. 修复练习 3 中程序的错误，然后编译、链接并运行该程序。它的作用是什么？

## 第 2 课 C++ 程序的结构

C++ 程序由包含成员函数和成员变量的类组成。本书大部分内容都致力于深入解释这些部分，但要了解程序如何组合在一起，你必须看到一个完整的可运行程序。

在本课中，你将学习

- C++ 程序的各个部分
- 各个部分如何协同工作
- 什么是函数及其作用
- 基本输入和输出操作

## Hello World 程序的各个部分

你在第 1 课“入门”中编写的第一个 C++ 程序只不过是在屏幕上显示一个简单的“Hello World”语句。然而，这个程序包含 C++ 程序中一些最重要、最基本的构建块。你将使用清单 2.1 作为起点，分析所有 C++ 程序都包含的组件。

## 清单 2.1 HelloWorldAnalysis.cpp：分析一个简单的 C++ 程序

```
1: // Preprocessor directive that includes header iostream
2: #include <iostream>
3:
4: // Start of your program: function block main()
5: int main()
6: {
7: /* Write to the console output i.e. screen */
8: std::cout << "Hello World" << std::endl;
9:
10: // Return a value to the OS
11: return 0;
12: }
```

这个 C++ 程序大致可分为两部分：以 # 开头的预处理器指令和以 int main() 开头的程序主体。

### 注释

> 第 1、4、7 和 10 行（以 // 或 /* 开头）称为注释，编译器会忽略它们。注释用于解释代码，供人类阅读。

## 预处理器指令 #include

顾名思义，预处理器是在实际编译开始之前运行的工具。预处理器指令是发送给预处理器的命令，始终以井号 #（也称为哈希符号）开头。在清单 2.1 的第 2 行中，#include <filename> 告诉预处理器获取文件（在此例中为 iostream）的内容，并在指令所在行包含这些内容。iostream 是一个标准头文件，它启用了第 8 行中 std::cout 的使用，以便在屏幕上显示“Hello World”。换句话说，编译器能够编译包含 std::cout 的第 8 行，是因为预处理器在第 2 行中包含了 std::cout 的定义。

### 注释

> 专业编写的 C++ 应用程序包含开发环境提供的标准头文件和程序员创建的头文件。
>
> 大型应用程序通常在多个文件中编写，其中一些文件需要包含其他文件。因此，如果 FileA 中声明的变量或函数需要在 FileB 中使用，你需要将前者包含在后者中。你可以通过在 FileB 中插入以下 include 语句来实现：
>
> ```
> #include "...relative path to FileA\FileA"
> ```
>
> 包含自编程头文件时使用引号 ("")。包含标准头文件时使用尖括号 (<>)，例如 <iostream>、<string> 和 <algorithm>。

## C++20 提示

预处理器指令 #include <file> 会在声明包含的代码位置插入头文件的全部内容，即使被包含文件中没有部分与正在编译的代码相关。包含大量包含指令的大型复杂 C++ 项目会显著降低编译时间。

C++20 通过引入模块解决了这个问题。模块有助于高效的代码复用，同时不会影响编译时间。截至撰写本文时，一些流行的编译器以实验模式支持模块。模块将在第 31 课“C++20 模块和 C++23”中介绍。

## 程序主体：main()

在预处理器指令之后是程序主体，其特征是函数 main()。C++ 程序的执行始终从这里开始。函数 main() 前面加上 int 是一种标准化的约定。int 是函数 main() 的返回值类型，代表整数。

### 注释

> 在许多 C++ 应用程序中，你会发现 main() 函数的一个变体，如下所示：
> 
> int main (int argc, char * argv[])
> 
> 这也是标准合规且可接受的，因为 main() 返回 int。括号中的内容是传递给程序的“参数”。这种变体允许用户使用命令行参数启动程序，例如
> 
> ```
> program -DoSomethingSpecific
> ```
> 
> -DoSomethingSpecific 是操作系统 (OS) 作为参数传递给该程序的参数，将在 main (int argc, char * argv[]) 中处理。

让我们讨论第 8 行，它实现了本程序的实际目的：

```
std::cout << “Hello World” << std::endl;
```

cout（代表“console-out”，发音为“see-out”）是将“Hello World”写入显示控制台的语句。cout 是标准 std 命名空间中定义的流（因此为 std::cout），你在这一行所做的是使用流插入运算符 << 将文本“Hello World”放入此流中。std::endl 用于结束一行，将其插入流中类似于插入回车符。请注意，每当需要将新实体插入流中时，都会使用流插入运算符 <<。

C++ 中流的好处在于，不同的流类型支持相似的流语义，以便对相同类型执行不同的操作。例如，将文本“Hello World”插入文件而不是控制台，将在 std::fstream 而不是 std::cout 上使用相同的插入运算符 <<。因此，使用流变得直观，当你熟悉一种流（例如 cout，它将文本写入控制台）时，你会发现使用其他流（例如 fstream，它有助于将文件保存到磁盘）也很容易。流将在第 27 课“使用流进行输入和输出”中更详细地讨论。

### 注释

> 实际文本“Hello World”（包括引号）称为字符串字面量。





## 返回值

C++ 中的函数需要返回一个值，除非另有明确说明。main() 是一个函数，并且始终返回一个整数。这个整数值会返回给操作系统，并且根据你的应用程序的性质，这可能非常有用，因为大多数操作系统都提供了查询正常终止的应用程序返回值的功能。在许多情况下，一个应用程序由另一个应用程序启动，启动应用程序（父应用程序）想要知道被启动的应用程序（子应用程序）是否已成功完成其任务。程序员可以使用 main() 的返回值向父应用程序传达成功或错误状态。

### 注意

程序员通常在成功时返回 0，在出错时返回 -1。但是，返回值是一个整数，程序员可以利用可用的整数返回值范围，灵活地传达许多不同的成功或失败状态。

### 警告

C++ 区分大小写。因此，如果你写 Int 而不是 int，或者 std::Cout 而不是 std::cout，请预期编译会失败。这就是为什么不使用文字处理器来编辑代码！

## 命名空间的概念

你在程序中使用 std::cout 而不是仅使用 cout 的原因是，你想要调用的对象（cout）位于标准（std）命名空间中。

那么，命名空间到底是什么？

假设你在调用 cout 时没有使用标准命名空间限定符 std，并且假设 cout 在编译器已知的两个位置都存在。编译器应该调用哪一个？这种冲突会导致编译失败。命名空间通过为代码段命名来解决这个问题。在调用 std::cout 时，你指示编译器使用 std 命名空间中可用的 cout。

### 注意

你使用 std（发音为“standard”）命名空间来调用 ISO 标准委员会批准的函数、流和实用程序。

许多程序员在使用 cout 和其他标准命名空间中包含的此类功能时，发现反复在代码中添加 std 命名空间限定符很麻烦。如清单 2.2 所示，using namespace 声明可以帮助你避免这种重复。

### 清单 2.2 using namespace 声明

```
1: // Preprocessor directive
2: #include <iostream>
3:
4: // Start of your program
5: int main()
6: {
7:   // Tell the compiler what namespace to search in
8:   using namespace std;
9:
10: // Write to the screen using std::cout
11: cout << "Hello World" << endl;
12:
13: // Return a value to the OS
14: return 0;
15: }
```

### 分析

请注意第 8 行。通过告诉编译器你正在使用 std 命名空间，你在使用 std::cout 或 std::endl 时不需要在第 11 行显式提及命名空间。

清单 2.3 显示了清单 2.2 的一个更严格的变体，其中你不会完整地包含一个命名空间。你显式包含希望使用的对象。

### 清单 2.3 using 关键字的另一个演示

```
1: // Preprocessor directive
2: #include <iostream>
3:
4: // Start of your program
5: int main()
6: {
7:   using std::cout;
8:   using std::endl;
9:
10:/* Write to the screen using std::cout */
11: cout << "Hello World" << endl;
12:
13: // Return a value to the OS
14: return 0;
15: }
```

### 分析

清单 2.2 中的第 8 行现在已被清单 2.3 中的第 7 行和第 8 行取代。using namespace std 与 using std::cout 之间的区别在于，前者允许在不显式包含命名空间限定符 std:: 的情况下使用 std 命名空间中的所有对象（cout、cin 等）。使用后者，无需显式消除命名空间歧义的便利性仅限于 std::cout。

## C++ 代码中的注释

清单 2.3 中的第 1、4、10 和 13 行包含口语文本（本例中为英语），但不会干扰程序的编译能力。它们也不会更改程序的输出。这样的行称为注释。编译器会忽略注释，程序员使用注释来解释他们的代码——因此，它们是用人类可读的语言编写的。

C++ 支持两种注释样式：

- // 表示注释的开始，直到该行结束均有效。例如：

```
// This is a comment and it ends at this line
```

- /* 后跟 */ 表示包含的文本是注释，即使它跨越多行：

```
/* This is also a comment
and it spans two lines */
```

### 注意

> 程序员需要解释代码可能看起来很奇怪，但程序越大或在特定模块上工作的程序员越多，编写易于理解的代码就越重要。注释帮助程序员记录正在做什么以及为何以特定方式这样做。

| DO | DON'T |
| :--- | :--- |
| DO 添加注释来解释复杂算法和程序中复杂部分的工作原理。 | DON'T 使用注释来解释或重复显而易见的内容。 |
| DO 使用其他程序员能理解的语言编写注释。 | DON'T 编写晦涩的代码并使用注释来解释它，因为注释无法充分弥补糟糕的编码实践。 |
| DO 在更新代码后审查注释，以确保它们仍然相关。 | |

## C++ 中的函数

函数有助于将应用程序的内容划分为可按你选择的顺序调用的功能单元。函数在被调用时，通常会向调用函数返回一个值。当然，最著名的函数是 int main()。编译器将其视为 C++ 应用程序的起点，并且它必须返回一个 int（即整数）。

作为程序员，你可以选择，并且通常需要通过编写函数将代码划分为逻辑单元。清单 2.4 是一个简单的应用程序，它使用函数通过 std::cout 和各种参数在屏幕上显示语句。

### 输入

### 清单 2.4 声明、定义和调用演示 std::cout 功能的函数

```
1: #include <iostream>
2: using namespace std;
3:
4: // Declare a function
5: int DemoConsoleOutput();
6:
7: int main()
8: {
9:   // Call i.e. invoke the function
10:   DemoConsoleOutput();
11:
12:   return 0;
13: }
14:
15: // Define i.e. implement the previously declared function
16: int DemoConsoleOutput()
17: {
18:   cout << "This is a simple string literal" << endl;
19:   cout << "Writing number five: " << 5 << endl;
20:   cout << "Performing division 10 / 5 = " << 10 / 5 << endl;
21:   cout << "Pi is 22 / 7 = " << 22.0 / 7 << endl;
22:
23:   return 0;
24: }
```

### 输出

这是一个简单的字符串字面量
写入数字五：5
执行除法 10 / 5 = 2
圆周率是 22 / 7 = 3.14286

### 分析

此清单中，第 5 行、第 10 行以及第 16 至 24 行是有趣的行。第 5 行称为函数声明，它基本上告诉编译器你想要创建一个名为 DemoConsoleOutput() 且返回 int（整数）的函数。此声明使编译器能够编译第 10 行，其中在 main() 内部调用了 DemoConsoleOutput()。编译器假设定义（即函数的实现）将会出现，而它确实在后面的第 16 至 24 行中出现了。

函数 DemoConsoleOutput() 演示了 cout 的功能。请注意，它不仅以与之前示例中显示 "Hello World" 相同的方式打印文本，还显示简单算术计算的结果。

如第 5 行所声明，函数 DemoConsoleOutput() 必须返回一个整数，因此在第 12 行返回整数值 0。同样，main() 也返回 0。鉴于 main() 已将其所有活动委托给函数 DemoConsoleOutput()，你可以在从 main() 返回时也使用该函数的返回值，如清单 2.5 所示。

### 清单 2.5 使用函数的返回值





```cpp
#include <iostream>
using namespace std;

// Function declaration and definition
int DemoConsoleOutput()
{
    cout << "This is a simple string literal" << endl;
    cout << "Writing a number: " << 5 << endl;
    cout << "Performing division 10 / 5 = " << 10 / 5 << endl;
   cout << "Pi is 22 / 7 = " << 22.0 / 7 << endl:

   return 0;
}

int main()
{
    // Function call with return used to exit
    return DemoConsoleOutput();
}
```

## 分析

此应用程序的输出与前一个清单的输出相同。然而，编程方式存在细微差别。例如，由于你在第 5–13 行中在 main() 之前定义（即实现）了函数，因此不需要对其进行额外声明。编译器将其视为函数声明和定义合二为一。main() 也更短一些。第 18 行调用函数 DemoConsoleOutput()，并使用该函数的返回值从 main() 返回。

## 注意

在清单 2.5 中，函数 DemoConsoleOutput() 不需要进行决策。因此，你可以将函数声明为返回类型 void：

```
void DemoConsoleOutput()
```

此变体不能返回值。

函数可以接受参数、可以是递归的、可以包含多个 return 语句、可以被重载、可以由编译器内联展开，等等。这些概念在第 7 课“使用函数组织代码”中有更详细的介绍。

## 使用 std::cin 进行基本输入和使用 std::cout 进行输出

你的计算机使你能够以多种形式与其上运行的应用程序进行交互，并允许这些应用程序以多种形式与你交互。你通过使用输入设备与应用程序交互。键盘和鼠标是常见的示例。你可以在屏幕上以文本形式显示信息，以图形形式显示，使用打印机打印在纸上，或者简单地保存到文件系统中以供以后使用。本节讨论 C++ 中最简单的输入和输出形式：使用控制台写入和读取信息。

你使用 std::cout（发音为“standard see-out”）将简单文本数据写入控制台，并使用 std::cin（“standard see-in”）从控制台读取文本和数字（使用键盘输入）。事实上，在屏幕上显示“Hello World”时，你已经遇到了 cout，如清单 2.1 所示。

```
8: std::cout << "Hello World" << std::endl;
```

此语句显示 cout，后跟插入运算符 <<（有助于将数据插入输出流），后跟要插入的字符串字面量“Hello World”，后跟以 std::endl（发音为“standard end-line”）形式的换行。除了插入换行外，std::endl 还会刷新输出缓冲区，使 std::cout 立即显示所有内容。

std::cin 的使用也很简单。cin 用于输入，因此伴随着你希望存储输入数据的变量：

```
std::cin >> variable;
```

因此，cin 后跟提取运算符 >>（从输入流中提取数据），后跟需要存储数据的变量。如果用户输入需要存储在两个变量中，每个变量包含由空格分隔的数据，那么你可以使用一条语句来存储它：

```
std::cin >> variable1 >> variable2;
```

请注意，cin 既可用于文本输入，也可用于来自用户的数字输入，如清单 2.6 所示。

## 输入

## 清单 2.6 使用 cin 和 cout 显示用户输入的数字和文本

```
1: #include <iostream>
2: #include <string>
3: using namespace std;
4:
5: int main()
6: {
7: // Declare a variable to store an integer
8: int inputNumber;
9:
10: cout << "Enter an integer: ";
11:
12: // store integer given user input
13: cin >> inputNumber;
14:
15: // The same with text i.e. string data
16: cout << "Enter your name: ";
17: string inputName;
18: cin >> inputName;
19:
20: cout << inputName << " entered " << inputNumber << endl;
21:
22: return 0;
23: }
```

## 输出

请输入一个整数：42
请输入你的名字：Siddhartha
Siddhartha 输入了 42

## 分析

第 8 行展示了如何声明名为 inputNumber 的变量来存储 int 类型的数据。第 10 行使用 cout 提示用户输入一个数字。然后，输入的数字通过 cin 在第 13 行存储在整数变量 inputNumber 中。同样的练习重复以将用户的名字存储在变量 inputName 中，它当然不是整数，而是一种称为 string 的类型，如第 17 行和第 18 行所示。你在第 2 行包含头文件 <string> 的原因是为了在 main() 内部以后使用类型 std::string。最后，在第 20 行，一个 cout 语句用于显示输入的名字、数字和中间文本，以生成输出 Siddhartha entered 42。

这个简单示例演示了 C++ 中的基本输入和输出。如果变量的概念对你来说还不清楚，也不用担心，因为它在第 3 课“使用变量、声明常量”中有详细说明。

## 注意

如果我在执行清单 2.6 时输入了几个词作为我的名字（例如，Siddhartha Rao），cin 仍然只会将第一个词 Siddhartha 存储在字符串中。要能够存储整行，你使用函数 getline()，如在第 4 课“管理数组和字符串”的清单 4.7 中所示。

## 总结

本课介绍了简单 C++ 程序的基本部分。你了解了 main() 是什么，了解了命名空间，并学习了控制台输入和输出的基础知识。你将能够在编写的每个程序中使用许多这些组件。

## 问答

**Q. #include 的作用是什么？**
**A.** 这是一个在调用编译器时运行的预处理器指令。此特定指令会将 #include 后 <...> 中命名的文件的内容插入到该行，就好像在源代码的该位置键入了一样。

**Q. #include 的问题是什么？**
**A.** 包含许多文件会导致编译时间变慢，尤其是在大型项目中。此问题已通过 C++20 中引入的模块得到缓解。

**Q. // 注释和 /* */ 注释有什么区别？**
**A.** 双斜杠注释（//）在行末过期。斜杠星号注释（/* */）在出现结束注释标记（*/）之前始终有效。双斜杠注释也称为单行注释，斜杠星号注释通常称为多行注释。请记住，即使是函数的结束也不会终止斜杠星号注释。如果你忘记结束注释标记（*/），你将无意中注释掉了随后的代码。

**Q. 何时需要编程命令行参数？**
**A.** 你使用命令行参数来支持可能更改程序执行的选项。例如，Windows 中的命令格式有助于格式化驱动器，典型用法是 format c:。这里 c: 是发送到可执行文件 format.exe 的命令行参数。

## 研习

研习提供测验问题，帮助你巩固所学内容，并提供练习，让你有机会使用所学内容。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保在继续下一课之前理解答案。

## 测验

- 1. 声明 int main() 有什么问题？
- 2. 注释可以超过一行吗？

## 练习

- 1. 错误猎手：输入此程序并编译它。为什么它会失败？你如何修复它？

```
1: #include <iostream>
2: void main()
3: {
4:  std::cout << "Is there a bug here?";
5: }
```

- 2. 修复练习 1 中的错误并重新编译、链接并运行它。

- 3. 修改清单 2.4 以演示减法（使用 -）和乘法（使用 *）。

## 第 3 课。使用变量，声明常量

变量帮助程序员暂时存储数据一段时间。常量帮助程序员定义不允许更改或进行更改的实体。

在本课中，你将了解

- 如何声明和定义变量和常量
- 如何为变量赋值并操作这些值
- 如何将变量的值写入屏幕
- 如何使用关键字 auto 和 constexpr

### 什么是变量？

在实际探索编程语言中变量的需求和用途之前，请先退后一步，先思考计算机包含什么以及它如何工作。

#### 内存和寻址简述

计算机、智能手机或其他可编程设备包含微处理器和一定数量的用于临时存储的内存，称为随机存取存储器（RAM）。此外，许多设备还允许将数据持久化到硬盘等存储设备上。微处理器执行构成你应用程序的指令。在这样做时，它使用 RAM 来获取要执行的应用程序二进制代码以及与之关联的数据。

RAM 本身可以被视为类似于宿舍里一排储物柜的存储区域，每个储物柜都有一个编号——即地址。要访问内存中的位置——例如位置 578——处理器需要使用指令来编程，以从该位置获取值或向该位置写入值。

#### 声明变量以访问和使用内存

以下示例将帮助你理解什么是变量。假设你正在编写一个程序来相乘用户提供的两个数字。用户被要求将被乘数和乘数输入到你的程序中，一个接一个，你需要存储每个数字，以便以后可以使用它们来相乘。根据你想对乘法结果做什么，你可能还想存储该结果以供程序稍后使用。与其费力地指定内存地址（例如 578）来存储数字，不如使用变量来实现此目的。定义变量很简单，遵循以下模式：

```
VariableType VariableName;
```

或



```
VariableType VariableName = InitialValue;
```

VariableType 属性告诉编译器变量可以存储的数据性质，编译器会为其保留必要的空间。程序员选择的名称是内存中存储变量值的地址的友好替代。

> **提示**
> 
> 变量初始化是可选的，但这是良好的编程实践。

## 输入

## 清单 3.1 使用变量存储数字及其乘法结果

```
1: #include <iostream>
2: using namespace std;
3:
4: int main ()
5: {
6:   cout << "This program multiplies two numbers" << endl;
7:
8:   cout << "Enter the first number: ";
9:   int firstNumber = 0;
10:  cin >> firstNumber;
11:
12:  cout << "Enter the second number: ";
13:  int secondNumber = 0;
14:  cin >> secondNumber;
15:
16:  // Multiply two numbers, store result in a variable
17:  int multiplicationResult = firstNumber * secondNumber;
18:
19:  // Display result
20:  cout << firstNumber << " * " << secondNumber;
21:  cout << " = " << multiplicationResult << endl;
22:
23:  return 0;
24: }
```

## 输出

本程序将两个数字相乘

```
Enter the first number: 51
Enter the second number: 24
51 x 24 = 1224
```

## 分析

此应用程序要求用户输入两个数字。程序将这两个数字相乘并显示结果。要使用用户输入的数字，需要将其存储在内存中。在第 9 行和第 13 行声明的变量 firstNumber 和 secondNumber 负责暂时存储用户输入的值。你在第 10 行和第 14 行使用 std::cin 接受用户输入，并将其存储在两个整型变量中。第 17 行执行乘法运算并将结果存储在变量 multiplicationResult 中。第 21 行的 cout 语句用于在控制台上显示结果。

让我们进一步分析变量声明：

```
9: int firstNumber = 0;
```

此行声明一个名为 firstNumber 的 int 类型变量，int 表示整数。零作为初始值赋给该变量。

编译器负责将变量 firstNumber 映射到内存中的某个位置，并为你声明的所有变量处理相关的内存地址管理工作。因此，程序员使用人类友好的名称，而编译器管理内存寻址，并为微处理器执行与 RAM 交互时所需的指令创建指令。

## 提示

为变量起适当的名称对于编写良好、易懂且可维护的代码非常重要。

C++ 中的变量名可以是字母数字组合，但不能以数字开头。它们不能包含空格，且内部不能包含算术运算符（例如 +、- 等）。变量名也不能是保留关键字。例如，名为 return 的变量会导致编译失败。

变量名可以包含下划线字符 (_)，并且在描述性变量命名中很常用。

## 声明和初始化同一类型的多个变量

在清单 3.1 中，firstNumber、secondNumber 和 multiplicationResult 都是同一类型——整数——并且分三行单独声明。如果你愿意，可以将这三个变量的声明浓缩为一行代码，如下所示：

```
int firstNumber = 0, secondNumber = 0, multiplicationResult = 0;
```

## 注释

如你所见，C++ 使得一次性声明多个同类型变量以及在函数开头声明变量成为可能。但是，在首次需要变量时再声明通常更好，因为这能提高代码的可读性：当声明靠近变量首次使用的位置时，人们倾向于注意变量的类型。

## 注意

变量中存储的数据是存储在 RAM 中的数据。除非程序员显式将数据持久化到硬盘等存储介质，否则应用程序终止时这些数据将丢失。

将数据存储到磁盘上的文件中将在第 27 课“使用流进行输入和输出”中讨论。

## 理解变量的作用域

变量的作用域是可以使用该变量的代码区域。像我们迄今声明的普通变量，在其有效且可使用的明确定义的作用域内。当在其作用域之外使用时，编译器不会识别变量名，你的程序也无法编译。超出其作用域，变量是编译器一无所知的未识别实体。

为了更好地理解变量的作用域，清单 3.2 将清单 3.1 中的程序重新组织为一个名为 MultiplyNumbers() 的函数，该函数用于乘以两个数字并返回结果。

## 输入

## 清单 3.2 演示变量的作用域

```
1: #include <iostream>
2: using namespace std;
3:
4: void MultiplyNumbers ()
5: {
6:     cout << "Enter the first number: ";
7:     int firstNumber = 0;
8:     cin >> firstNumber;
9:
10:    cout << "Enter the second number: ";
11: int secondNumber = 0;
12: cin >> secondNumber;
13:
14:// Multiply two numbers, store result in a variable
15: int multiplicationResult = firstNumber * secondNumber;
16:
17:// Display result
18: cout << firstNumber << " x " << secondNumber;
19: cout << " = " << multiplicationResult << endl;
20: }
21: int main ()
22: {
23:cout << "This program multiplies two numbers" << endl;
24:
25:// Call the function that does all the work
26:MultiplyNumbers();
27:
28:// cout << firstNumber << " x " << secondNumber;
29:// cout << " = " << multiplicationResult << endl;
30:
31:return 0;
32: }
```

## 输出

```
This program multiplies two numbers
Enter the first number: 51
Enter the second number: 24
51 x 24 = 1224
```

## 分析

清单 3.2 执行的活动与清单 3.1 完全相同，并产生相同的输出。唯一的区别是，大部分工作被委托给一个名为 MultiplyNumbers() 的函数，该函数由 main() 调用。请注意，变量 firstNumber 和 secondNumber 不能在 MultiplyNumbers() 之外使用。如果你在 main() 中取消注释第 28 行或第 29 行，将遇到未声明标识符类型的编译失败。这是因为 firstNumber 和 secondNumber 等变量的作用域限于其声明所在的函数——在此例中为 MultiplyNumbers()。因此，此类变量称为局部变量，只能在该函数内使用。

指示函数结束的花括号 (}) 也限制了在左花括号之后声明的变量的作用域。当函数结束时，所有局部变量都会被销毁，它们占用的内存会被释放。

因此，在清单 3.2 中，MultiplyNumbers() 内声明的变量在函数结束时会消失。如果在 main() 中使用它们，编译将失败，因为这些变量在 main() 中未声明。

## 注意

如果你在 main() 中声明另一组同名变量，不能期望它们携带可能在 MultiplyNumbers() 中赋予的值。

即使 main() 中的变量与另一个函数中声明的变量共享名称，编译器也会将 main() 中的变量视为独立实体，因为相关的两个变量受其作用域限制。

## 全局变量

如果清单 3.2 中 MultiplyNumbers() 函数使用的变量是在 MultiplyNumbers() 函数作用域之外而非内部声明的，那么它们将可以在 main() 和 MultiplyNumbers() 中使用。清单 3.3 演示了全局变量，即程序中作用域最广的变量。

## 输入

## 清单 3.3 使用全局变量

```
1: #include <iostream>
2: using namespace std;
3:
4: // Declare three global integers
5: int firstNumber = 0;
6: int secondNumber = 0;
7: int multiplicationResult = 0;
8:
9: void MultiplyNumbers ()
10: {
11:     cout << "Enter the first number: ";
12:     cin >> firstNumber;
13:
14:     cout << "Enter the second number: ";
15:     cin >> secondNumber;
16:
17:     // Multiply two numbers, store result in a variable
18:     multiplicationResult = firstNumber * secondNumber;
19:
20:     // Display multiplicationResult
21:     cout << "Displaying from MultiplyNumbers(): ";
22:     cout << firstNumber << " x " << secondNumber;
23:     cout << " = " << multiplicationResult << endl;
24: }
```





```
25: int main ()
26: {
27:     cout << "This program multiplies two numbers" << endl;
28:
29:     // Call the function that does all the work
30:     MultiplyNumbers();
31:
32:     cout << "Displaying from main(): ";
33:
34:     // This line will now compile and work!
35:     cout << firstNumber << " x " << secondNumber;
36:     cout << " = " << multiplicationResult << endl;
37:
38:     return 0;
39: }
```

### 输出

This program multiplies two numbers
Enter the first number: 65
Enter the second number: -3
Displaying from MultiplyNumbers(): 65 x -3 = -195
Displaying from main(): 65 x -3 = -195

### 分析

清单 3.3 在两个函数中显示乘法结果，这两个函数都未声明变量 firstNumber、secondNumber 和 multiplicationResult。这些变量是全局变量，因为它们在第 5–7 行（在任何函数作用域之外）声明。请注意第 22–23 行和第 35–36 行，它们使用这些变量并显示其值。请特别注意 multiplicationResult 最初在 MultiplyNumbers() 中被赋值，但在 main() 中被有效重复使用。

### 注意

> 不加选择地使用全局变量被视为不良编程实践。这是因为全局变量可以在任何/每个函数中被赋值，并且可能包含不可预测的状态，尤其是当修改它们的函数在不同线程中运行或由团队中的不同程序员编程时。

> 清单 3.3 的优雅版本不会使用全局变量，而是会让函数 MultiplyNumbers() 将乘法的整数结果返回给 main()。

## 命名约定

如果您还没有注意到，我们将函数命名为 MultiplyNumbers()，其中函数名的每个单词都以大写字母开头（称为 PascalCase），而变量 firstNumber、secondNumber 和 multiplicationResult 则被赋予首字母小写的名称（称为 camelCase）。本书遵循一种约定，即变量名遵循驼峰命名法，而其他工件（如函数名）遵循 Pascal 命名法。

您可能会遇到这样的 C++ 代码：变量名前缀带有传达变量类型的字符。这种约定称为匈牙利命名法。因此，在匈牙利命名法中，firstNumber 将是 iFirstNumber，其中前缀 i 代表整数。全局整数将被称为 g_iFirstNumber。近年来，匈牙利命名法的流行度有所下降，部分原因是集成开发环境（IDE）的改进，这些环境可以显示变量的类型（例如，鼠标悬停时）。

常见的不良变量名示例如下：

```
int i = 0;
bool b = false;
```

这些变量被命名不佳，因为它们的名称未能传达其用途。更好的命名如下：

```
int totalCash = 0;
bool isLampOn = false;
```

### 注意

> 命名约定用于使代码对程序员可读，而非对编译器可读。因此，请选择一种约定并始终如一地使用。

> 作为团队的一部分工作时，在开始新项目之前就将要使用的约定达成一致是个好主意。在现有项目上工作时，应采用既定约定，以便您的新代码对其他人保持可读性。

## 编译器支持的常见 C++ 变量类型

在迄今为止的大多数示例中，您已定义 int 类型的变量，即整数。但是，C++ 程序员可以从编译器直接支持的多种基本变量类型中进行选择。选择正确的类型很重要。整数不能用于存储包含小数的值，否则会丢失小数数据。例如，如果您的程序需要存储圆周率 pi 的值，可以使用 float 或 double 类型。表 3.1 列出了各种变量类型及其可包含的数据值。

### 表 3.1 变量类型

| 类型 | 值 |
|---|---|
| bool | true 或 false |
| char | 256 个字符值 |
| unsigned short int | 0 到 65,535 |
| short int | -32,768 到 32,767 |
| unsigned long int | 0 到 4,294,967,295 |
| long int | -2,147,483,648 到 2,147,483,647 |
| unsigned long long | 0 到 18,446,744,073,709,551,615 |
| long long | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| int (16 bit) | -32,768 到 32,767 |
| int (32 bit) | -2,147,483,648 到 2,147,483,647 |
| unsigned int (16 bit) | 0 到 65,535 |
| unsigned int (32 bit) | 0 到 4,294,967,295 |
| float | 1.2e-38 到 3.4e38 |
| double | 2.2e-308 到 1.8e308 |
| long double | 2.2e-308 到 1.8e308（在 Microsoft Visual C++ [MSVC] 中，这与 double 变量类型相同，但在其他平台上受到不同的支持。） |

以下各部分将更详细地解释重要的变量类型。

## 使用 bool 类型存储布尔值

C++ 提供了一种专门用于包含布尔值 true 或 false 的 bool 类型，这两个值都是保留字。

> **注意**
>
> 诸如 bool 之类的词被称为保留字，因为您不能在命名变量和函数时使用它们。

bool 类型特别适用于存储可以是开启或关闭、存在或不存在、可用或不可用等设置和标志。

已初始化布尔变量的示例声明如下：

```
bool alwaysOn = true;
```

求值为布尔类型的表达式如下：

```
bool deleteFile = (userSelection == "yes");
// 如果 userSelection 包含 "yes"，则求值为 true，否则为 false
```

条件表达式在第 5 课“使用表达式、语句和运算符”中解释。

## 使用 char 类型存储字符值

您使用 char 类型来存储单个字符。示例声明如下：

```
char userInput = 'Y'; // 将 char 初始化为 'Y'
```

内存由位和字节组成。位的状态为 0 或 1。字节是内存的最小单位，由位组成：1 字节包含 8 位。因此，字节以二进制格式包含数值数据。当程序使用如上示例中的字符数据时，编译器将字符转换为可放入内存的数值表示。拉丁字符 A–Z、a–z、数字 0–9、某些特殊按键（例如 DEL）和特殊字符（例如退格）的数值表示已由美国信息交换标准代码（ASCII）标准化。

您可以查阅附录 D“ASCII 代码”中的表格，以查看分配给变量 userInput 的字符 Y 的 ASCII 值为十进制的 89 或二进制的 01011001。因此，编译器将 01011001 存储在为 userInput 分配的内存空间中。

> **提示**
>
> 访问附录 A“使用数字：二进制和十六进制”，以

## 有符号和无符号整数的概念

符号表示正或负。您使用计算机处理的所有数字都以位和字节的形式存储在内存中。大小为 1 字节的内存位置包含 8 位。每位可以是 0 或 1（即，最多携带这两个值之一）。因此，大小为 1 字节的内存位置最多可包含 2 的 8 次方个值，即 256 个唯一值。同样，大小为 16 位的内存位置可包含 2 的 16 次方个值，即 65,536 个唯一值。

如果这些值被假设为无符号——即仅为正数——那么 1 字节可以包含 0 到 255 的整数值，2 字节可以包含 0 到 65,535 的值。参阅表 3.1，您会发现 unsigned short 是支持此范围且包含 16 位的类型。因此，在位和字节中建模正值非常容易（参见图 3.1）。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_57_0.png)

图 3.1 16 位无符号 short 整数中位的组织方式。

如何在此空间中建模负数？一种方法是“牺牲”一位作为符号位，指示其他位中包含的值是正还是负（参见图 3.2）。符号位需要是最高有效位（MSB），因为最低有效位用于存储奇数。因此，当 MSB 包含符号信息时，假设 0 为正，1 表示负，而其他字节包含绝对值。





![](img/bfe1e10d2bf69f8a8d1489d0304183e2_58_0.png)

图 3.2 16位有符号短整数中位的组织。

因此，存储16位的有符号数可包含从–32,768到32,767的值，而存储8位的数可包含从–128到127的值。如果你再次查看表3.1，请注意，(signed) short是支持16位空间中正负整数值的类型。

## 有符号整数类型 short、int、long 和 long long

整数类型 short、int、long 和 long long 在大小和可容纳的值范围上有所不同。int 可能是最常用的类型，在大多数编译器中宽度为 32 位。根据特定变量预期持有的最大值，使用正确的类型非常重要。

声明有符号类型的变量很简单：

```
short int gradesInMath = -5; // not your best score
int moneyInBank = -70000; // overdraft
long populationChange = -85000; // reducing population
long long countryGDP_YoY = -70000000000; // GDP lower by 70 billion
```

### 无符号整数类型 unsigned short、unsigned int、unsigned long 和 unsigned long long

与它们的有符号对应类型不同，无符号整数变量类型没有牺牲一位来存储符号信息，因此支持两倍的正值。

声明无符号类型的变量同样简单：

```
unsigned short int numColorsInRainbow = 7;
unsigned int numEggsInBasket = 24; // will always be positive
unsigned long numCarsInNewYork = 7000000;
unsigned long long countryMedicareExpense = 70000000000;
```

> **注意**
> 当你预期只有正值时，使用无符号变量类型。因此，如果你在统计收获的苹果数量，请不要使用 int；请使用 unsigned int。后者在正范围内可容纳的值是前者的两倍。

> **注意**
> 无符号类型可能并非在所有情况下都适用。例如，银行应用程序需要存储负账户余额以支持透支功能。在这种情况下，你不会使用无符号类型。

### 通过选择正确的数据类型避免溢出错误

short、int、long、unsigned short、unsigned int、unsigned long 等数据类型对数字的容纳能力是有限的。当你在算术运算中超过所选类型施加的限制时，就会发生溢出。

以 unsigned short 为例。short 数据类型占用 16 位，因此可容纳 0 到 65,535 的值。当你在 unsigned short 中给 65,535 加 1 时，值会溢出到 0。这就像汽车的里程表，当它只能支持五位数且汽车行驶了 99,999 公里（或英里）时，会发生机械溢出。

在这种情况下，unsigned short 从来都不是这种计数器的正确类型。程序员本应使用 unsigned int 来支持高于 65,535 的数字。

对于范围为 –32,768 到 32,767 的有符号 short 整数，给 32,767 加 1 可能会导致有符号整数取得最高负值。此行为取决于编译器。

清单 3.4 演示了你可能通过算术运算无意中引入的溢出错误。

### 输入

### 清单 3.4 有符号和无符号整数溢出错误的不良影响示例

```
1: #include <iostream>
2: using namespace std;
3:
4: int main()
5: {
6:     unsigned short uShortValue = 65535;
7:     cout << "unsigned short 65535 + 1 = ";
8:     cout << ++uShortValue << endl;
9:
10:     short signedShort = 32767;
11:     cout << "signed short 32767 + 1 = ";
12:     cout << ++signedShort << endl;
13:
14:     return 0;
15: }
```

### 输出

unsigned short 65535 + 1 = 0
signed short 32767 + 1 = -32768

### 分析

输出表明，非意外溢出情况会导致应用程序出现不可预测且不符合直觉的行为。第 8 行和第 12 行分别对先前初始化为其最大支持值（即 65,535 和 32,767）的 unsigned short 和 signed short 进行递增。输出展示了递增操作后整数持有的值——即 unsigned short 中 65,535 溢出为 0，signed short 中 32,767 溢出为 –32,768。你不会期望递增操作的结果会减少所涉及的值，但当整数类型溢出时，情况正是如此。如果你使用所涉及的值来分配内存，那么使用 unsigned short 时，你可能会遇到这种情况：实际需要 65,536 字节，却只请求了 0 字节。

### 注意

> 清单 3.4 中第 8 行和第 12 行看到的递增操作 ++uShortValue 和 ++signedShort 使用前置递增运算符。运算符将在第 5 课中详细说明。

## 浮点类型 float 和 double

浮点类型用于存储实数——即可以是正数或负数且可以包含小数值的数字。因此，如果你想在 C++ 变量中存储圆周率 pi（22 / 7，或 3.14）的值，请使用浮点类型。

声明这些类型的变量遵循与清单 3.1 中 int 完全相同的模式。因此，允许你存储小数值的 float 将声明为

```
float pi = 3.14;
```

而双精度浮点数（简称为 double）定义为

```
double morePrecisePi = 22.0 / 7;
```

> **提示**
> 
> 你可以使用单引号形式的分组分隔符。这可以提高可读性，如以下初始化所示：

```
int moneyInBank = -70'000; // -70000
long populationChange = -85'000; // -85000
// -70 billion:
long countryGDPChange = -70'000'000'000'000;
double pi = 3.141'592'653'59; // 3.14159265359
```

> **注意**
> 
> 迄今提到的数据类型通常被称为 POD（普通旧数据）。

## 使用 **sizeof()** 确定变量的大小

大小是编译器在程序员声明变量以保存分配给它的数据时所保留的内存量。变量的大小取决于其类型，C++ 有一个非常方便的运算符，称为 **sizeof()**，它告诉你变量或类型的大小（以字节为单位）。

> **提示**
> 
> 你不可避免地会遇到 **size_t**，它表示一个无符号整数。它也是 **sizeof()** 的返回类型，用于以字节为单位给出变量的大小。

使用 sizeof() 很简单。要确定整数的大小，请使用参数 int（类型）调用 sizeof()，如下所示，并在清单 3.5 中进一步演示：

```
cout << "Size of an int: " << sizeof(int);
```

### 输入

### 清单 3.5 查找标准 C++ 变量类型的大小

```
1: #include <iostream>
2:
3: int main()
4: {
5:     using namespace std;
6:     cout << "Computing the size of inbuilt variable types" << endl;
7:
8:     cout << "sizeof bool: " << sizeof(bool) << endl;
9:     cout << "sizeof char: " << sizeof(char) << endl;
10:    cout << "sizeof unsigned short int: " << sizeof(unsigned short) << endl;
11:    cout << "sizeof short int: " << sizeof(short) << endl;
12:    cout << "sizeof unsigned long int: " << sizeof(unsigned long) << endl;
13:    cout << "sizeof long: " << sizeof(long) << endl;
14:    cout << "sizeof int: " << sizeof(int) << endl;
15:    cout << "sizeof uns. long long: " << sizeof(unsigned long long) << endl;
16:    cout << "sizeof long long: " << sizeof(long long) << endl;
17:    cout << "sizeof unsigned int: " << sizeof(unsigned int) << endl;
18:    cout << "sizeof float: " << sizeof(float) << endl;
19:    cout << "sizeof double: " << sizeof(double) << endl;
20:
21:    cout << "The output changes with compiler, hardware and OS" << endl;
22:
23:    return 0;
24: }
```

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_62_0.png)

### 输出

```
Computing the size of inbuilt variable types
sizeof bool: 1
sizeof char: 1
sizeof unsigned short int: 2
sizeof short int: 2
sizeof unsigned long int: 4
sizeof long: 4
sizeof int: 4
sizeof uns. long long: 8
```





```
sizeof long long: 8
sizeof unsigned int: 4
sizeof float: 4
sizeof double: 8
The output changes with compiler, hardware and OS
```

### 分析

清单 3.5 的输出揭示了各种类型的大小（以字节为单位），且特定于我的平台：编译器、操作系统和硬件。此输出特指在 64 位操作系统上以 32 位模式（由 32 位编译器编译）运行程序的结果。请注意，64 位编译器可能会产生不同的结果，我之所以选择 32 位编译器，是为了能够在 32 位和 64 位系统上运行该应用程序。输出表明，变量的大小在无符号类型和有符号类型之间不会改变；两者之间唯一的区别是最高有效位（MSB），它在有符号类型中承载符号信息。

> **提示**
>
> 如果需要使用固定宽度整数类型，请包含头文件 <cstdint>。它提供了大小明确且有保障的类型。分别是：8 位的 int8_t 或 uint8_t，16 位的 int16_t 和 uint16_t，32 位的 int32_t 和 uint32_t，以及 64 位有符号和无符号整数类型的 int64_t 和 uint64_t。

## 使用列表初始化避免缩小转换错误

当您使用较大类型（例如 int）的另一个变量来初始化较小整数类型（例如 short）的变量时，就会面临缩小转换错误的风险，因为编译器必须将存储在可能容纳更大数字的类型中的数据放入容量不同（即较窄）的类型中。以下是一个示例：

```
int largeNum = 500000;
short smallNum = largeNum; // compiles OK, yet narrowing error
```

缩小不仅限于整数类型之间的转换。如果您使用 double 初始化 float，使用 int（或 double）初始化 float，或使用 float 初始化 int，也可能会遇到缩小错误。某些编译器可能会发出警告，但此警告不会导致停止编译的错误。在这种情况下，您可能会遇到在运行时偶尔发生的 bug。

为防止因缩小而导致的错误，请使用列表初始化技术，并将初始化值/变量放在花括号 (...) 中。列表初始化的工作原理如下：

```
int largeNum = 500000;
short anotherNum{ largeNum }; // error! Amend types
int anotherNum{ largeNum }; // OK!
float someFloat{ largeNum }; // error! Type int being narrowed
```

```
float someFloat { 500000 }; // OK! 500000 can be accommodated
```

这可能并不立即显而易见，但此功能有潜力防止在运行时发生缩小转换时导致的 bug。这些 bug 在初始化过程中隐式发生，且难以排查。

## 使用 auto 进行自动类型推断

在某些情况下，根据赋给变量的初始化值，变量的类型是显而易见的。例如，如果变量使用值 true 进行初始化，则该变量的类型最好估计为 bool。编译器允许您在使用关键字 auto 时无需显式指定变量类型。在此示例中，我们将为变量 coinFlippedHeads 定义确切类型的任务留给了编译器：

```
auto coinFlippedHeads = true;
```

编译器会检查变量被初始化的值，然后为该变量决定最佳可能类型。在此特定情况下，很明显初始化值 true 最适合类型为 bool 的变量。因此，编译器推断 bool 为最适合变量 coinFlippedHeads 的类型，并在内部将 coinFlippedHeads 视为 bool，如清单 3.6 所示。

### 输入

### 清单 3.6 使用 auto 关键字并依赖编译器的类型推断能力

```
1: #include <iostream>
2: using namespace std;
3:
4: int main()
5: {
6:     auto coinFlippedHeads = true;
7:     auto largeNumber = 25000000000000;
8:
9:     cout << "coinFlippedHeads = " << coinFlippedHeads << ", ";
10:    cout << "sizeof(coinFlippedHeads) = " << sizeof(coinFlippedHeads);
11:    cout << endl << "largeNumber = " << largeNumber << ", ";
12:    cout << "sizeof(largeNumber) = " << sizeof(largeNumber) << endl;
13:
14:    return 0;
15: }
```

### 输出

```
coinFlippedHeads = 1, sizeof(coinFlippedHeads) = 1
largeNumber = 25000000000000, sizeof(largeNumber) = 8
```

### 分析

请注意第 6 行和第 7 行中 `auto` 关键字的用法，这两个变量已在此处声明。通过使用 `auto`，您将变量类型的决定权委托给编译器，编译器使用初始化值作为参考。第 10 行和第 12 行使用 `sizeof()` 来检查编译器是否创建了预期的类型，输出证实它确实如此。

> **注意**
>
> `auto` 要求您初始化变量，因为编译器使用此初始值来决定类型。
>
> 当您不初始化类型为 `auto` 的变量时，会得到编译错误。

即使 `auto` 乍看之下似乎是一个微不足道的功能，但在变量是复杂类型的情况下，它也能让编程变得容易得多。`auto` 在编写更简单且类型安全的代码中的作用将在第 15 课“标准模板库简介”及后续章节中再次探讨。

## 使用 `typedef` 替换变量类型

C++ 允许您使用您可能觉得方便的内容来替换变量类型。为此，您使用关键字 `typedef`。以下是一个示例，其中程序员希望将 `unsigned int` 称为描述性的 `STRICTLY_POSITIVE_INTEGER`：

```
typedef unsigned int STRICTLY_POSITIVE_INTEGER;
STRICTLY_POSITIVE_INTEGER numEggsInBasket = 45;
```

编译此代码时，第一行告诉编译器 `STRICTLY_POSITIVE_INTEGER` 只不过是一个 `unsigned int`。在后续阶段，当编译器遇到已定义的类型 `STRICTLY_POSITIVE_INTEGER` 时，它会将其替换为 `unsigned int` 并继续编译。

> **注意**
>
> 使用 `typedef` 或类型替换在处理具有繁琐语法的复杂类型（例如使用模板的类型）时特别方便。模板将在第 14 课“宏和模板简介”中讨论。

## 什么是常量？

假设您正在编写一个程序来计算圆的面积和周长。

### 公式如下

```
area = pi * radius * radius;
circumference = 2 * pi * radius
```

在这些公式中，pi 是值为 22 / 7 的常量。您不希望 pi 的值在程序的任何地方发生变化。您还希望避免向 pi 分配可能不正确的值的意外赋值。C++ 允许您将 pi 定义为在声明后无法更改的常量。换句话说，定义后，常量的值不能被更改。在 C++ 中对常量进行赋值会导致编译错误。

因此，常量类似于 C++ 中的变量，只是它们不能被更改。与变量一样，常量也占用内存空间，并有一个名称来标识保留空间的地址。但是，该空间的内容不能被覆盖。C++ 中的常量可以是

- 字面常量
- 使用 `const` 关键字声明的常量
- 使用 `constexpr` 关键字的常量表达式
- 使用 `enum` 关键字的枚举常量
- 定义的常量（不推荐使用，且已弃用）

### 字面常量

字面常量可以有多种类型：整数、字符串等。在清单 1.1 中的第一个 C++ 程序里，您使用以下语句显示了"你好世界"：

```
std::cout << "Hello World" << std::endl;
```

在此代码中，"你好世界" 是一个字符串字面常量。从那时起，您实际上一直在使用字面常量！当您像这样声明一个整数 `someNumber` 时：

```
int someNumber = 10;
```

整数变量 `someNumber` 被赋予初始值 10。这里的十进制 10 是代码的一部分，被编译到应用程序中，不可更改，也是一个字面常量。您可以使用八进制表示法的字面量来初始化整数，如下所示：

```
int someNumber = 012 // octal 12 evaluates to decimal 10
```

您也可以使用二进制字面量，如下所示：

```
int someNumber = 0b1010; // binary 1010 evaluates to decimal 10
```

### 提示

C++ 还允许您定义自己的字面量。例如，您可以将温度定义为 `32.0_F`（华氏度）或 `0.0_C`（摄氏度），将距离定义为



16_m（英里）或 10_km（千米），等等。

后缀 _F、_C、_m 和 _km 称为用户自定义字面量，在解释先决概念后，将在第 12 课“运算符类型和运算符重载”中进行说明。

## 使用 const 将变量声明为常量

C++ 中最重要的常量类型是在变量类型之前使用关键字 const 来声明的。通用声明的语法如下：

```cpp
const type-name constant-name = value;
```

清单 3.7 展示了一个简单的应用程序，用于显示名为 pi 的常量的值。

### 输入

### 清单 3.7 声明名为 pi 的常量

```cpp
#include <iostream>

int main()
{
    using namespace std;

    const double pi = 22.0 / 7;

    cout << "The value of constant pi is: " << pi << endl;

    // Uncomment next line to fail compilation
    // pi = 345; // error, assignment to a constant

    return 0;
}
```

### 输出

常量 pi 的值为：3.14286

### 分析

请注意第 7 行中常量 pi 的声明。您使用 const 关键字告诉编译器，pi 是 double 类型的常量。如果取消第 11 行的注释（该行向常量赋值），将会出现编译失败，提示类似“无法向 const 变量赋值”的信息。因此，使用常量是确保某些数据不可修改的强大方式。

### 注意

将不应更改其值的变量定义为 const 是良好的编程实践。使用 const 关键字表明程序员已考虑在需要时确保数据的常量性，并保护应用程序免受对该常量的意外更改。

在多程序员环境中，这尤其有用。

在声明静态数组的长度时（该长度在编译时固定），常量非常有用。第 4 课“管理数组和字符串”中的清单 4.2 包含一个示例，演示了如何使用 const int 定义数组的长度。

## 使用 constexpr 的常量表达式

关键字 constexpr 指示编译器（如果可能）计算表达式。例如，一个除以两个数字的简单函数可以声明为 constexpr：

```cpp
constexpr double Div_Expr(double a, double b)
{
    return a / b;
}
```

该函数可以由另一个声明为 constexpr 的变量使用：

```cpp
constexpr double pi = Div_Expr(22, 7);
// Div_Expr() is executed by compiler, pi assigned at compile time
```

因此，constexpr 允许进行优化，编译器可能会执行一些简单的计算。在上面的示例中，Div_Expr() 使用整数常量 22 和 7 作为参数调用。因此，编译器能够计算 pi。如果参数不是常量而是普通整数，则您仍然可以使用 Div_Expr()，但除法将在运行时执行，并且您无法将其赋值给 constexpr：

```cpp
int a = 22, b = 7;
const double pi = Div_Expr(a, b);
// Div_Expr() executed at runtime because arguments are not constants
```

## 使用 consteval 的 C++20 即时函数

在上一节中，您了解到当 Div_Expr() 使用常量调用时，编译器将其视为常量表达式，并且您了解到编译器如何计算此常量表达式的结果。但是，当 Div_Expr() 使用普通整数变量调用时，编译器将其视为在运行时执行的普通函数。C++20 引入了即时函数，这些函数必须由编译器执行。您使用关键字 consteval 声明即时函数：

```cpp
consteval double Div_Eval(double a, double b)
{
    return a / b;
}
```

Div_Eval() 只能使用本身是常量的参数进行调用。编译器执行除法，并将返回值赋给代码中调用函数的位置：

```cpp
const double pi = Div_Eval(22, 7); // compiler assigns the value of pi
```

与 Div_Expr() 不同，如果使用普通整数调用 Div_Eval()，编译将失败：

```cpp
int a = 22, b = 7;
double pi = Div_Eval(a, b); // fail: consteval func called with non-const
```

清单 3.8 演示了 constexpr 和 consteval 的用法。

### 输入

### 清单 3.8 使用 consteval 和 constexpr 计算 pi 及其倍数

```cpp
#include <iostream>
consteval double GetPi() { return 22.0 / 7; }
constexpr double XPi(int x) { return x * GetPi(); }

int main()
{
    using namespace std;
    constexpr double pi = GetPi();
    cout << "constexpr pi evaluated by compiler to " << pi << endl;
    cout << "constexpr XPi(2) evaluated by compiler to " << XPi(2) << endl;

    int multiple = 5;
    cout << "(non-const) integer multiple = " << multiple << endl;
    cout << "constexpr is ignored when XPi(multiple) is invoked, ";
    cout << "returns " << XPi(multiple) << endl;

    return 0;
}
```

### 输出

```cpp
constexpr pi evaluated by compiler to 3.14286
constexpr XPi(2) evaluated by compiler to 6.28571
(non-const) integer multiple = 5
constexpr is ignored when XPi(multiple) is invoked, returns 15.7143
```

### 分析

在第 1 行和第 2 行中，程序分别演示了 `consteval` 和 `constexpr` 的用法。在第 7 行中，`consteval` 指示编译器计算除法得到的 pi 值，并用该值（3.14286）初始化常量 `pi`。GetPi() 永远不会进入编译后的可执行文件。第 2 行包含 `XPi(int)` 中的 `constexpr`。在第 10 行中，由于 `XPi()` 使用常量（整数值 2）调用，编译器将 `XPi(2)` 替换为 6.28571。当同一函数 `XPi()` 在第 15 行使用变量 `multiple` 调用时，编译器会忽略 `constexpr`，并将 `XPi(multiple)` 作为普通函数调用集成到代码中。

如果将第 2 行中 `XPi()` 的声明从 `constexpr` 更改为 `consteval`，则会要求编译器在代码中每次使用 `XPi()` 时都必然计算其返回值，并用计算值替换它。对于第 15 行中与非 `const` 整数一起使用的 `XPi`，这是不可能的，编译将失败。因此，这个小示例也展示了 `consteval` 和 `constexpr` 之间的微妙差异。

### 提示

> 之前的代码示例定义了一个常量 `pi` 以展示声明常量和 `constexpr` 时涉及的语法。但是，大多数流行的 C++ 编译器在常量 `M_PI` 中提供了一个相当精确的 `pi` 值。在包含头文件 `<cmath>` 后，您可以在程序中使用此常量。

## 枚举

在某些情况下，特定变量只应接受某组特定的值。例如，您可能不希望彩虹的颜色中包含青绿色，也不希望指南针的方向中包含“左”。在这两种情况下，您都需要一种变量类型，其值限于您定义的某个特定集合。枚举（由关键字 `enum` 标识）正是您在这种情况下需要的工具。枚举包含一组称为 `enumerators` 的常量。

在以下示例中，枚举 `RainbowColors` 包含 `Violet` 等单独颜色作为枚举项：

```cpp
enum RainbowColors
{
    Violet = 0,
    Indigo,
    Blue,
    Green,
    Yellow,
    Orange,
    Red
};
```

以下是另一个用于基数方向的枚举：

```cpp
enum CardinalDirections
{
    North,
    South,
    East,
    West
};
```

枚举用作用户定义类型。此类型的变量可以赋值为限于枚举中包含的枚举项的一组值。因此，如果定义一个包含彩虹颜色的变量，您可以这样声明该变量：

```cpp
RainbowColors myFavoriteColor = Blue; // Initial value
```

在这行代码中，您将 myFavoriteColor 声明为 RainbowColors 类型。该变量仅限于存储指定的 VIBGYOR 颜色之一，不能存储其他值。

> **注意**
>
> 编译器将 `Violet` 等枚举项转换为整数。每个指定的枚举值都比前一个值大 1。您可以选择指定一个起始值，如果未指定，编译器将其计算为 0。因此，`North` 被计算为值 0。
>
> 如果需要，您还可以通过初始化来为每个枚举常量指定显式值。

清单 3.9 演示了如何使用枚举常量来保存四个基数方向，并为第一个方向提供初始化值。

### 输入

### 清单 3.9 使用枚举值指示基数风向

```cpp
#include <iostream>
using namespace std;
```





```cpp
3;
4: enum CardinalDirections
5: {
6:     North = 25,
7:     South,
8:     East,
9:     West
10: };
11:
12: int main()
13: {
14:     cout << "Displaying directions and their symbolic values" << endl;
15:     cout << "North: " << North << endl;
16:     cout << "South: " << South << endl;
17:     cout << "East: " << East << endl;
18:     cout << "West: " << West << endl;
19:
20:     CardinalDirections windDirection = South;
21:     cout << "Variable windDirection = " << windDirection << endl;
22:
23:     return 0;
24: }
```

## 输出

显示方向及其符号值
North: 25
South: 26
East: 27
West: 28
Variable windDirection = 26

## 分析

请注意，此清单枚举了四个基数方向，但将第一个方向 North 的初始值设为 25（参见第 6 行）。这会自动确保编译器为以下常量分配值 26、27 和 28，如输出所示。在第 20 行，你创建一个 CardinalDirections 类型的变量并将其初始值设为 South。在第 21 行显示在屏幕上时，编译器使用与 South 关联的整数值，即 26。

## 提示

你可能想查看第 6 课“控制程序流程”中的清单 6.4 和 6.5。它们使用 enum 来枚举包含在枚举 DaysOfWeek 中的星期几。

## 作用域枚举

枚举类型 CardinalDirections 被定义为非作用域枚举。编译器允许你将此类型的变量转换为整数，因此以下语句是有效的：

```
int someNumber = South;
```

然而，这种灵活性违背了使用枚举的初衷。因此，建议你改用作用域枚举。作用域枚举作为 C++11 的一部分在 2011 年引入，使用 class 或 struct 关键字在 enum 之后声明：

```
enum class CardinalDirections
{
    North, South, East, West
};
```

在声明 CardinalDirections 类型的变量时，你使用作用域解析运算符 ::，如下所示：

```
CardinalDirections dir = CardinalDirections::South;
```

作用域枚举更安全，因为编译器确保严格的类型安全，这使得以下赋值无效：

```
int someNumber = CardinalDirections::South; // error
int someNumber = dir; // error
```

作为作用域枚举，CardinalDirections 确保其类型的变量只能直接赋值给同类型的其他变量：

```
CardinalDirections dir2 = dir; // OK
```

> Tip
> 
> 你可能想简要访问第 9 课“类和对象”中的清单 9.16。它除了使用 enum class 构造外，还使用了 switch-case 构造、struct 和 union 等概念，这些是你稍后将学习的内容。

## 使用 #define 定义常量

首先，最重要的是，如果你是从头开始编写程序，请不要使用 #define。本书解释使用 #define 定义常量的唯一原因，是为了帮助你理解使用这种格式定义常量的旧版代码：

```
#define pi 3.14286
```

#define 是一个预处理器宏。在上面的示例中，它会导致所有随后出现的 pi 被替换为 3.14286，以便编译器处理。请注意，这是预处理器进行的文本替换（即：非智能替换）。编译器既不关心也不在意相关常量的实际类型。

## 注意

通过预处理器使用 #define 定义常量已被弃用，不应使用。

## 不能用作变量或常量名的关键字

某些字被 C++ 保留，你不能将它们用作变量名。关键字对 C++ 编译器具有特殊含义。关键字包括 if、while、for 和 main。C++ 定义的关键字列表在表 3.2 中给出，同时也在附录 B“C++ 关键字”中列出。你的编译器可能有其他保留字，通常在其手册中有文档。

Table 3.2 主要 C++ 关键字和保留字

| 关键字 | | | |
|---|---|---|---|
| asm | else | new | this |
| auto | enum | operator | throw |
| bool | explicit | private | true |
| break | export | protected | try |
| case | extern | public | typedef |
| catch | false | register | typeid |
| char | float | reinterpret_cast | typename |
| class | for | return | union |
| const | friend | short | unsigned |
| constexpr | goto | signed | using |
| continue | if | sizeof | virtual |
| default | inline | static | void |
| delete | int | static_cast | volatile |
| do | long | struct | wchar_t |
| double | mutable | switch | while |
| dynamic_cast | namespace | template | |

| 保留字 | | | |
|---|---|---|---|
| and | bitor | not_eq | xor |
| and_eq | compl | or | xor_eq |
| bitand | not | or_eq | |

| DO | DON'T |
|---|---|
| **DO** 给变量起描述性名称，即使这样会让名称变长。<br>**DO** 检查你的团队是否遵循某些命名约定并遵循它们。<br>**DO** 初始化变量：使用列表初始化以避免缩小转换错误。 | **DON'T** 给变量起过短或仅包含一个字符的名称。<br>**DON'T** 给变量起仅你本人知道的晦涩缩写名称。<br>**DON'T** 给变量起保留的 C++ 关键字名称，因为它们无法编译。 |

## 总结

在本课中，你学习了如何使用内存在变量和常量中临时存储值。你了解到变量的大小由其类型决定，并且可以使用运算符 `sizeof()` 来确定变量的大小。你了解了不同类型的变量，例如 `bool`、`int` 等，以及它们用于包含不同类型的数据。正确选择变量类型对于高效编程很重要，而选择过小的变量可能导致回绕错误或溢出情况。你了解了关键字 auto，你可以使用它让编译器根据变量的初始化值为你决定数据类型。

你还了解了不同类型的常量以及其中最重要的几种的用法，使用关键字 const、constexpr 和 enum。

## 问答

Q. 如果可以使用常规变量，为什么还要定义常量？

A. 常量（尤其是使用关键字 const 声明的常量）为你提供了一种方式，告诉编译器特定变量的值应固定且不得更改。因此，编译器始终确保常量变量永远不会被赋予另一个值——即使另一位程序员接手你的工作并无意中尝试覆盖该值。因此，在你知道变量值不应更改的地方声明常量是一种良好的编程实践，并能提高应用程序的质量。

Q. 为什么我应该初始化变量的值？

A. 如果你不初始化，你就不知道变量的初始值是什么。初始值只是为变量保留的内存位置的内容。例如，像这样的初始化：

```
int myFavoriteNumber = 10;
```

会在变量 myFavoriteNumber 被创建时，将你选择的初始值（在此例中为 10）写入为其保留的内存位置。

Q. 为什么 C++ 让我可以使用 short int、int 和 long int？为什么不总是使用可以存储最大数字的整数？

A. C++ 是一种用于编程各种应用的编程语言，许多应用运行在计算能力或内存资源有限的设备上。程序员通常可以通过在不需要高值时选择合适的变量类型来节省内存或速度或两者兼得。如果你在普通台式机或高端智能手机上编程，选择一种整数类型而非另一种所带来的性能提升或节省的内存可能微不足道；在某些情况下可能没有区别。

Q. 为什么我应该避免频繁使用全局变量？难道它们不是可以在整个应用程序中使用，并且我可以节省在函数之间传递值所浪费的时间吗？

A. 全局变量可以在全局范围内读取和赋值。后者才是问题所在，因为它们可以在全局范围内被更改。假设你正在与其他几个程序员一起在团队中开发项目。你已将整数和其他变量声明为全局变量。如果团队中的任何程序员在代码中无意中更改了你的整数值——即使该代码可能是一个与你使用的不同的 .CPP 文件——你的代码的可靠性就会受到影响。因此，建议你尽可能少地使用全局变量。

Q. 我正在使用无符号整数，它们应该只包含正整数值


和零。如果我对无符号整型中包含的零值执行减一操作，会发生什么？

A. 你会看到回绕效应。将包含 0 的无符号整数减 1 会导致变量回绕到其能容纳的最高值。查看表 3.1，你可以看到无符号短整型可以容纳 0 到 65,535 的值。当你声明一个初始化为 0 的无符号短整型并对其减一时，预期它将包含 65,535！

```
unsigned short myShortInt = 0; // Initial Value
myShortInt = myShortInt - 1; // Decrement by 1
std::cout << myShortInt << std::endl; // Output: 65535!
```

请注意，这不是 short 的问题；这只是 unsigned short 的问题。当规范中包含负值时，不应使用无符号整型。

## 工作坊

工作坊提供测验题，帮助你巩固对所学内容的理解，并提供练习，让你有机会运用所学知识。在查看附录 E 中的答案之前，请先尝试回答测验和练习题，并确保你理解答案后再继续下一课。

## 测验

- 1. 有符号整数和无符号整数有什么区别？
- 2. 为什么不应使用 #define 来声明常量？
- 3. 为什么要初始化变量？
- 4. 考虑下面的枚举。Queen 的值是多少？
   enum YourCards {Ace, Jack, Queen, King};
- 5. 这个变量名有什么问题？
   int Integer = 0;

## 练习

- 1. 修改测验第 4 题中的 enum YourCards，以证明 Queen 的值可以是 45。
- 2. 编写一个程序，证明无符号整数和普通整数的大小相同，且两者都小于长整数的大小。
- 3. 编写一个程序，计算圆的面积和周长，其中半径由用户提供。
- 4. 在练习 3 中，如果面积和周长存储在整数中，输出会有什么不同？
- 5. BUG BUSTERS：以下初始化有什么问题？

```
auto age;
```

## 第 4 课。管理数组和字符串

在之前的课程中，你声明过用于容纳单个 `int`、`char` 或 `string` 的变量，仅举几例。然而，你可能希望声明一组对象，例如 20 个 `int` 或用于存储姓名的字符串。

在本课中，你将学习

- 数组是什么以及如何声明和使用它们
- 字符串是什么以及如何使用字符数组来构建它们
- `std::string` 的简要介绍

### 什么是数组？

字典中对 *数组* 的定义非常接近你在 C++ 语境下需要理解的内容。根据 Merriam-Webster，*数组* 是“形成一个完整单元的一组元素，例如一组太阳能电池板。”

数组的特征如下：

- 数组是一组元素的集合。
- 数组中包含的所有元素都是同一种类。
- 这个集合构成一个完整的集。

在 C++ 中，数组使你能够以顺序且有序的方式在内存中存储某种类型的数据元素。

### 为何需要数组

假设你正在编写一个程序，要求用户输入五个整数，然后将这些整数显示回给用户。实现此功能的一种方法是让程序声明五个不同且唯一的整数变量，并使用它们来存储和显示值。声明如下所示：

```
int firstNumber = 0;
int secondNumber = 0;
int thirdNumber = 0;
int fourthNumber = 0;
int fifthNumber = 0;
```

如果用户需要此程序在后续阶段存储和显示 500 个整数，你需要使用这种系统声明 500 个这样的整数。只要有足够的耐心和时间，这是可行的。然而，假设用户要求你支持 500,000 个整数而不是 5 个。你会怎么做？

你会从一开始就正确且聪明地做，声明一个包含五个整数的数组，如下所示：

```
int myNumbers[5];
```

然后，如果你需要支持 500,000 个整数，你的数组代码会非常快速地扩展，如下所示：

```
int manyNumbers[500'000];
```

一个包含五个字符的数组将定义为

```
char myCharacters[5];
```

这样的数组称为静态数组，因为它包含的元素数量和数组占用的内存是在编译时固定的。

### 声明和初始化静态数组

在前面的代码行中，你声明了一个名为 myNumbers 的数组，它包含五个 int 类型（即整数）的元素。C++ 中的数组声明遵循以下简单语法：

```
ElementType arrayName[constant_number of elements] = {optional initial va
```

你甚至可以声明一个数组并按元素初始化其内容，如下面的整数数组所示，其中每个整数都初始化为不同的整数值：

```
int myNumbers[5] = {34, 56, -21, 5002, 365};
```

你可以使用空初始化列表 [] 将数值类型数组中的所有元素初始化为零，如下所示：

```
int myNumbers[5] = {}; // initializes all integers to 0
```

你也可以部分初始化数组中的元素，如下所示：

```
int myNumbers[5] = {34, 56};
// initialize first two elements to 34 and 56 and the rest to 0
```

你可以将数组的长度（即数组中的元素数量）定义为常量，并在数组定义中使用该常量：

```
const int ARRAY_LENGTH = 5;
int myNumbers[ARRAY_LENGTH] = {34, 56, -21, 5002, 365};
```

当你需要在代码的多个位置访问和使用数组长度时，这特别有用。然后，你不必在每个位置都修正长度，只需更改 const int 声明中的初始化值即可。

如果你知道数组中元素的初始值，可以选择省略数组中的元素数量：

```
int myNumbers[] = {2016, 2052, -525}; // array of 3 elements
```

这段代码创建了一个包含三个整数的数组，初始值为 2016、2052 和 -525。

### 注意

本课中迄今声明的数组称为静态数组，因为每个数组的长度都是常量，并由程序员在编译时固定。静态数组不能容纳超过程序员指定的数据量。如果只使用了一半或未使用，它也不会占用更少的内存。长度在运行时确定的数组称为动态数组。动态数组将在本课后面简要介绍，并在第 17 课“STL 动态数组类”中详细讨论。

### 数组中数据的存储方式

想象书架上一本本摆放的书，挨得很近。这是一个一维数组的示例，因为它只在一个维度上扩展（即书的数量）。每本书都是数组中的一个元素，书架类似于为存储这组书而预留的内存，如图 4.1 所示。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_82_0.png)

图 4.1 书架上的书：一维数组。

### 注意事项

我们从 0 开始给书编号并不是错误。正如你稍后将看到的，C++ 中的索引从 0 开始，而不是从 1 开始。

类似于书架上的五本书，包含五个整数的数组 `myNumbers` 类似于图 4.2。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_83_0.png)

**图 4.2 内存中包含五个整数的数组 `myNumbers` 的组织方式。**

请注意，数组占用的内存空间由五个大小相等的块组成，其大小由数组中要保存的数据类型定义——在此例中为整数。回顾一下，你在第 3 课“使用变量、声明常量”中学习过整数的大小。因此，编译器为数组 `myNumbers` 预留的内存量为 `sizeof(int) * 5`。一般来说，编译器为数组预留的内存量（以字节为单位）为

```
Bytes consumed by an array = sizeof(element-type) * Number of elements
```

### 访问数组中存储的数据

数组中的元素可以使用其基于零的索引来访问。这些索引被称为基于零，因为数组中的第一个元素位于索引 0。因此，数组 `myNumbers` 中存储的第一个整数值是 `myNumbers[0]`，第二个是 `myNumbers[1]`，以此类推。第五个是 `myNumbers[4]`。换句话说，数组中最后一个元素的索引始终是（数组长度 – 1）。

当要求访问索引 `i` 处的元素时，编译器使用第一个元素的内存地址

以索引 0 处的元素作为起点，然后通过添加计算出的偏移量 *N*sizeof(element) 跳过 N 个元素，以到达包含第 (N + 1) 个元素的地址。C++ 编译器不会检查索引是否在数组的定义边界内。你可以尝试获取仅包含 10 个元素的数组中索引 1001 处的元素，但这样做会使你的程序的安全性和稳定性面临风险。确保数组不会越界访问的责任完全在于程序员。

### 警告

> 访问数组越界会导致不可预测的行为。在许多情况下，这会导致程序崩溃。应不惜一切代价避免数组越界访问。

### 输入

### 清单 4.1 声明整型数组并访问其元素

```
0: #include <iostream>
1:
2: using namespace std;
3:
4: int main ()
5: {
6:   int myNumbers[5] = {34, 56, -21, 5002, 365};
7:
8:   cout << "First element at index 0: " << myNumbers [0] << endl;
9:   cout << "Second element at index 1: " << myNumbers [1] << endl;
10: cout << "Third element at index 2: " << myNumbers [2] << endl;
11: cout << "Fourth element at index 3: " << myNumbers [3] << endl;
12: cout << "Fifth element at index 4: " << myNumbers [4] << endl;
13:
14:   return 0;
15: }
```

### 输出

索引 0 处的第一个元素：34
索引 1 处的第二个元素：56
索引 2 处的第三个元素：-21
索引 3 处的第四个元素：5002
索引 4 处的第五个元素：365

### 分析

第 6 行声明了一个包含五个整数的数组，并为每个元素指定了初始值。随后的行只是使用 cout 和带有适当索引的数组变量 myNumbers 来显示这些整数。

### 注意

> 为了让你熟悉用于访问数组中元素的基于零的索引概念，我们从清单 4.1 及以后的代码行开始编号，第一行编号为 Line 0。

## 修改数组中存储的数据

在清单 4.1 中，你没有将用户定义的数据输入到数组中。将整数赋值给该数组中元素的语法，与将整数值赋值给整型变量的语法非常相似。

例如，你可以这样将值 2016 赋给一个整数：

```
int thisYear;
thisYear = 2016;
```

将值 2016 赋给数组中的第四个元素，如下所示：

```
myNumbers[3] = 2016; // Assign 2016 to the fourth element
```

### 输入

### 清单 4.2 为数组中的元素赋值

```
0: #include <iostream>
1: using namespace std;
2: constexpr int Square(int number) { return number*number; }
3:
4: int main()
5: {
6:     const int ARRAY_LENGTH = 5;
7:
8:     // Array of 5 integers, initialized to 5 values
9:     int myNumbers[ARRAY_LENGTH] = {5, 10, 0, -101, 20};
10:
11:     // Using a constexpr for array of 5*5=25 integers
12:     int moreNumbers[Square(ARRAY_LENGTH)];
13: cout << "Enter index of the element to be changed: ";
14: int elementIndex = 0;
15: cin >> elementIndex;
16:
17: cout << "Enter new value: ";
18: int newValue = 0;
19: cin >> newValue;
20:
21: myNumbers[elementIndex] = newValue;
22: moreNumbers[elementIndex] = newValue;
23:
24: cout << "Element " << elementIndex << " in array myNumbers is: ";
25: cout << myNumbers[elementIndex] << endl;
26:
27: cout << "Element " << elementIndex << " in array moreNumbers is: ";
28: cout << moreNumbers[elementIndex] << endl;
29:
30: return 0;
31:
32: }
```

### 输出

要更改的元素索引：3
新值：101
数组 myNumbers 中索引 3 处的元素是：101
数组 moreNumbers 中索引 3 处的元素是：101

### 分析

数组的长度需要是一个常量整数。因此，可以在第 9 行使用的常量 `ARRAY_LENGTH` 或第 12 行使用的常量表达式 `Square()` 中指定它。因此，数组 `myNumbers` 被声明为长度为 5 的元素，数组 `moreNumbers` 被声明为长度为 25 的元素。第 14-20 行要求用户输入要修改的数组元素的索引以及要存储在该索引处的新值。第 22 和 23 行演示了在给定索引的情况下如何修改数组中的特定元素。第 26-29 行演示了在给定索引的情况下如何访问数组中的元素。请注意，修改索引 3 处的元素实际上修改了数组中的第四个元素，因为索引是基于零的实体。你需要习惯这一点。

### 注意

许多初学者 C++ 程序员会将五个整数的数组中的第五个值赋给索引 5。这超出了数组的边界，因为编译后的代码尝试访问数组中的第六个元素，而该元素超出了数组的定义边界。

这种错误称为栅栏柱错误。之所以这样命名，是因为建造栅栏所需的柱子数量始终比栅栏的段数多一个。

### 警告

清单 4.2 中缺少一些根本性的东西：它没有检查用户输入的索引是否在数组的边界内。程序实际上应该验证 elementIndex 是否在 myNumbers 数组的 0 到 4 之间，以及在 moreNumbers 数组的 0 到 24 之间，并拒绝所有其他输入。缺少此检查会允许用户潜在地访问数组边界之外的值。此类输入可能会导致应用程序——在最坏的情况下，甚至系统——崩溃。

第 6 课“控制程序流程”中将解释如何执行此类检查。

## 使用循环访问数组元素

按串行顺序使用数组及其元素时，应使用循环来访问它们（换句话说，进行迭代）。请参阅第 6 课，特别是清单 6.10，以快速了解如何使用 for 循环高效地插入或访问数组中的元素。

| 应做 | 避免 |
| :--- | :--- |
| 请记住，数组中的第一个元素在索引 0 处访问。 | 切勿在包含 N 个元素的数组中使用索引 N 访问第 N 个元素。请使用索引 (N - 1)。 |
| 始终确保在数组的定义边界内使用数组。 | |

## 多维数组

迄今为止我们看到的数组就像书架上的书一样。较长的书架可以放更多书，较短的书架放的书较少。书架的长度是定义书架容量的唯一维度，因此它是一维的。那么，如果我们使用数组来建模一组太阳能电池板，如图 4.3 所示，会怎样呢？与书架不同，太阳能电池板在两个维度上扩展：长度和宽度。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_88_0.png)

图 4.3 屋顶上的一组太阳能电池板。

如图 4.3 所示，六块太阳能电池板按两行三列的二维排列放置。从一个角度来看，你可以将此排列视为一个包含三个元素的数组，每个元素本身又是一个包含三块面板的数组——换句话说，是一个数组的数组。你可以使用 C++ 来建模二维数组，但不局限于仅两个维度。根据你的需求和应用程序的性质，你还可以在内存中建模多维数组。

### 声明和初始化多维数组

C++ 允许你通过指定要在每个维度中保留的元素数量来声明多维数组。因此，表示图 4.3 中太阳能电池板的二维整型数组为

```
int solarPanels[2][3];
```

请注意，在图 4.3 中，太阳能阵列中的六块面板每块都分配了从 0 到 5 的 ID。如果按相同顺序初始化整型数组，它将如下所示：

```
int solarPanels[2][3] = {{0, 1, 2}, {3, 4, 5}};
```

如你所见，使用的初始化语法实际上类似于初始化两个一维数组的语法。包含三行三列的数组将如下所示：

```
int threeRowsThreeColumns[3][3] = {{-501, 206, 2016}, {989, 101, 206}, {3


### 注记

尽管 C++ 使你能够建模多维数组，但包含数组的内存是一维的。因此，编译器将多维数组映射到内存空间中，该空间仅向一个方向扩展。

如果需要，你也可以按如下方式初始化名为 `solarPanels` 的数组，它仍将在相应元素中包含相同的值：

```
int solarPanels[2][3] = {0, 1, 2, 3, 4, 5};
```

不过，前一种方法是更好的示例，因为将多维数组想象和理解为数组的数组更加容易。

## 访问多维数组中的元素

将多维数组视为由数组元素组成的数组。因此，在处理包含三行三列、每个元素均为整数的二维数组时，可将其视为处理包含三个元素的数组，其中每个元素都是包含三个整数的数组。

当你需要访问此多维数组中的元素时，需要使用第一个下标 [] 来定位包含该整数的数组，并使用第二个下标 [] 来定位该数组中的整数。请考虑此数组：

```
int threeRowsThreeColumns[3][3] = {(-501, 205, 2016), (989, 101, 206), (3
```

此数组已按如下方式初始化，使你可以将其视为三个数组，每个数组包含三个整数。在此，值为 205 的整数元素位于位置 [0][1]。值为 456 的元素位于位置 [2][1]。清单 4.3 说明了如何访问此数组中的整数元素。

### 输入

### 清单 4.3 访问多维数组中的元素

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   int threeRowsThreeColumns[3][3] = \
6:   {(-501, 205, 2016), (989, 101, 206), (303, 456, 596)};
7:
8:   cout << "Row 0: " << threeRowsThreeColumns[0][0] << " " \
9: << threeRowsThreeColumns[0][1] << " " \
10:<< threeRowsThreeColumns[0][2] << endl;
11:
12:
13:cout << "Row 1: " << threeRowsThreeColumns[1][0] << " " \
14:<< threeRowsThreeColumns[1][1] << " " \
15:<< threeRowsThreeColumns[1][2] << endl;
16:
17:cout << "Row 2: " << threeRowsThreeColumns[2][0] << " " \
18:<< threeRowsThreeColumns[2][1] << " " \
19:<< threeRowsThreeColumns[2][2] << endl;
20:
21:return 0;
22: }
```

### 输出

第 0 行：-501 205 2016
第 1 行：989 101 206
第 2 行：303 456 596

### 分析

请注意，你是如何按行访问数组中的元素的，从第 0 行（第一行，索引为 0）开始，到第 2 行（第三行，索引为 2）结束。由于每一行都是一个数组，因此访问第一行中第三个元素（行索引 0，元素索引 2）的代码在第 10 行。

### 注记

> 在清单 4.3 中，代码长度会随数组元素数量或维度的增加而急剧增加。这种代码在专业开发环境中实际上是不可持续的。
>
> 你可以在第 6 课的清单 6.14 中看到一种更高效的编程方式来访问多维数组中的元素，其中使用嵌套 for 循环来访问此类数组中的所有元素。

## 动态数组

考虑一个为医院存储医疗记录的应用程序。程序员无法得知该应用程序可能需要处理的记录数量的上限。她可以做出一个远高于小医院合理限度的假设，以保险起见。在这种情况下，程序员将无故预留大量内存并降低系统性能。

关键在于不使用我们迄今所见的静态数组，而是选择动态数组，以根据运行时的资源和内存需求优化内存消耗并进行扩展。C++ 以 `std::vector` 的形式为你提供了方便易用的动态数组，如清单 4.4 所示。

### 输入

### 清单 4.4 创建整数动态数组并动态插入值

```
0: #include <iostream>
1: #include <vector>
2:
3: using namespace std;
4:
5: int main()
6: {
7:   vector<int> dynArray(3); // dynamic array of int
8:
9:   dynArray[0] = 365;
10: dynArray[1] = -421;
11: dynArray[2] = 789;
12:
13: cout << "Number of integers in array: " << dynArray.size() << endl;
14:
15: cout << "Enter another element to insert" << endl;
16: int newValue = 0;
17: cin >> newValue;
18: dynArray.push_back(newValue);
19:
20: cout << "Number of integers in array: " << dynArray.size() << endl;
21: cout << "Last element in array: ";
22: cout << dynArray[dynArray.size() - 1] << endl;
23: return 0;
24: }
```

### 输出

数组中的整数个数：3
输入另一个要插入的元素
2017
数组中的整数个数：4
数组中的最后一个元素：2017

### 分析

无需担心清单 4.4 中的语法，因为 `vector` 和模板尚未讲解。只需观察输出，并尝试将其与代码对应起来。根据输出，数组的初始大小为 3，这与数组的声明（第 7 行中的 `std::vector`）一致。知晓这一点后，你仍在第 15 行要求用户输入第四个数字，有趣的是，你可以在第 18 行使用 `push_back()` 将该数字插入到数组末尾。`vector` 会动态调整自身大小以容纳更多数据。这可以从数组大小中看出，其增加到 4。请注意使用熟悉的静态数组语法来访问 vector 中的数据。第 22 行使用基于零的索引访问最后一个元素（无论其位于何处，给定在运行时计算的位置），其中最后一个元素位于索引 `size() - 1` 处，而 `size()` 是返回 `vector` 中包含的元素（整数）总数的函数。

### 注记

> 要使用动态数组类 `std::vector`，需要包含头文件 `<vector>`，如清单 4.4 第 1 行所示。
> 向量在第 17 课中有更详细的说明。

## C 风格字符串

C 风格字符串是字符数组的一种特殊情况。你已经在代码中编写过一些字符串字面量形式的 C 风格字符串示例：

```
std::cout << "Hello World";
```

这等同于使用数组声明

```
char sayHello[] = {'H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd', '!', '\0'};
std::cout << sayHello << std::endl;
```

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_92_0.png)

请注意，数组中的最后一个字符是空字符 `\0`。这被称为终止字符，因为它告诉编译器字符串已结束。此类 C 风格字符串是字符数组的一种特殊情况，其中最后一个字符始终位于空终止符 `\0` 之前。当你在代码中嵌入字符串字面量时，编译器会负责在其后添加 `\0`。

如果你在数组中间的任何位置插入 `\0`，则不会改变数组的大小；它只意味着使用该数组作为输入的字符串处理将在该点停止。清单 4.5 演示了这一点。

### 注记

`'\0'` 看起来可能像单引号内包含的两个字符，确实是使用键盘输入的两个字符。但是，反斜杠是编译器理解的特殊转义代码，而 `\0` 表示空——也就是说，它要求编译器插入一个空或零。

你不能直接写 `'\0'`，因为它会被接受为字符零，其 ASCII 码为非零值 48。

请查看附录 D“ASCII 码”中的表格，以查看此值和其他 ASCII 值。

### 输入

### 清单 4.5 分析 C 风格字符串中的空终止符

```
#include <iostream>
using namespace std;

int main()
{
   char sayHello[] = {'H','e','l','l','o',' ','W','o','r','l','d','\0'};
   cout << sayHello << endl;
   cout << "Size of array: " << sizeof(sayHello) << endl;
   cout << "Replacing space with null" << endl;
   sayHello[5] = '\0';
   cout << sayHello << endl;
   cout << "Size of array: " << sizeof(sayHello) << endl;
   return 0;
}
```

### 输出

Hello World
数组大小：12
将空格替换为空字符
Hello
数组大小：12

### 分析

第 10 行是将“Hello World”中的空格替换为空终止符的位置。请注意，数组现在有两个空终止符，但正是第一个空终止符导致第 11 行中字符数组的显示被截断为仅“Hello”。运算符



第 7 行和第 12 行中的 `sizeof(...)` 表明，即使显示的数据发生了很大变化，数组的大小也未改变。

### 注意

> 如果在清单 4.5 中声明并初始化字符数组时忘记在第 5 行添加 `\0`，那么打印 "Hello World" 后，输出中可能会包含乱码字符。这是因为 `std::cout` 在打印数组时不会停止，直到遇到空字符为止，即使这意味着超出数组的边界。
>
> 此错误可能导致程序崩溃，在某些情况下，还可能危及系统的稳定性。

C 风格字符串充满危险。清单 4.6 演示了使用此类字符串所涉及的风险。

## 输入

## 清单 4.6 使用 C 风格字符串和用户输入的风险应用程序

```
#include<iostream>
#include<string.h>
using namespace std;
int main()
{
    cout << "Enter a word NOT longer than 20 characters:" << endl;

    char userInput [21];
    cin >> userInput;

   cout << "Length of your input was: " << strlen (userInput) << endl;

    return 0;
}
```

## 输出

Enter a word NOT longer than 20 characters:
Don'tUseThisProgram
Length of your input was: 19

## 分析

危险在输出中可见。程序恳请用户不要输入超过 20 个字符的数据。之所以这样做，是因为在第 7 行声明的用于存储用户输入的字符缓冲区具有固定的—静态的—21 个字符的长度。因为字符串中的最后一个字符需要是空终止符（`'\0'`），缓冲区存储的文本最大长度为 20 个字符。但是，`cin` 不会验证正在使用的字符数组 `userInput` 的长度，因此如果用户输入的单词长度为 21 个字符或更长，它将超出其边界。

### 提示

数组边界被越界的错误称为 *缓冲区溢出*。除了危及应用程序的稳定性之外，缓冲区溢出还被视为一种漏洞，会使您的 C++ 应用程序变得不安全。

请注意在第 10 行使用 `strlen()` 来计算字符串的长度。`strlen()` 遍历字符数组并计算跨过的字符数，直到到达指示字符串结束的空终止符。此空终止符已由 `cin` 插入到用户输入的末尾。`strlen()` 的这种行为使其变得危险，因为如果用户提供的文本超过了上述限制，它很容易越过字符数组的边界。解决此问题的一种方法是实现一个检查，确保不会越过字符缓冲区的限制。第 6 课中的清单 6.2 实现了这样的检查。

### 注意

用 C 语言（或由具有强大 C 语言背景的程序员使用 C++ 语言）编写的应用程序通常会使用字符串复制函数（如 `strcpy()`）、连接函数（如 `strcat()`）和 `strlen()` 来确定字符串的长度，以及其他此类函数。

这些函数以 C 风格字符串作为输入，并且很危险，因为它们会查找空终止符，并且如果程序员没有确保存在终止空字符，则可能会超出其正在使用的字符数组的边界。

但是，首选方法是避免对字符串操作使用字符数组。请改用 C++ 标准库类 `std::string`。

## C++ 字符串：使用 `std::string`

C++ 标准字符串是处理文本输入以及执行连接等字符串操作的一种高效且更安全的方法。`std::string` 的大小不像 C 风格字符串的 `char` 数组实现那样是静态的，在需要存储更多数据时可以动态扩展。清单 4.7 展示了使用 `std::string` 来操作字符串数据。

## 输入

## 清单 4.7 使用 std::string 初始化、存储用户输入、复制、连接并确定字符串长度

```
#include <iostream>
#include <string>
using namespace std;

int main()
{
  string greetString ("Hello std::string!");
  cout << greetString << endl;
  cout << "Enter a line of text: " << endl;
  string firstline;
  getline(cin, firstline);
  cout << "Enter another: " << endl;
  string secondLine;
  getline(cin, secondLine);
  cout << "Result of concatenation: " << endl;
  string concatString = firstline + " " + secondLine;
  cout << concatString << endl;
  cout << "Copy of concatenated string: " << endl;
  string aCopy;
  aCopy = concatString;
  cout << aCopy << endl;
  cout << "Length of concat string: " << concatString.length() << endl;
  return 0;
}
```

## 输出

Hello std::string!
Enter a line of text:
I love
Enter another:
C++ strings
Result of concatenation:

I love C++ strings
Copy of concatenated string:
I love C++ strings
Length of concat string: 18

## 分析

尝试理解输出，并将其与代码中的各个元素相关联。此时，不要让新的语法特征困扰您。程序首先显示在第 7 行初始化为“Hello std::string”的字符串。然后，它要求用户输入两行文本，这些文本分别存储在第 12 行和第 16 行的变量 `firstline` 和 `secondline` 中。实际的连接很简单，看起来像第 19 行中的算术加法，甚至在第一行中添加了一个空格。复制操作是在第 24 行进行的简单赋值。通过在第 27 行对字符串调用 `length()` 来确定字符串的长度。

### 注意

要使用 C++ 字符串，需要包含头文件 `string`：

`#include <string>`

这在清单 4.7 的第 1 行中也可见。

要详细了解 `std::string` 的各种函数，请快速查看第 16 课，“STL `string` 类”。由于您尚未学习类和模板，请忽略该课中看起来不熟悉的部分，专注于理解示例的要点。

## 总结

本课教您了解数组的基础知识：它们是什么以及可以在哪里使用。您学习了如何声明数组、初始化数组、访问数组中的元素以及向数组中的元素写入值。您了解了避免超过数组的限制（也称为 `bounds`）的重要性，以避免 `buffer overflows`。您还了解了在使用输入来索引元素之前确保检查输入的重要性，以确保不会越过数组的限制。

动态数组是程序员不需要在编译时担心修正数组最大长度的数组。如果使用量低于预期最大值，这些数组允许更好的内存管理。

您还了解到，C 风格字符串是 `char` 数组的一种特殊情况，字符串的末尾由空终止字符 ‘\0’ 标记。更重要的是，您了解到 C++ 提供了一个更好的选择 `std::string`，它提供了方便的实用函数，使您能够确定长度、连接并执行类似操作。

## 问答

### Q. 如果有选择，您会使用需要空终止符的 C 风格字符串吗？
A. 会，但前提是有人把枪抵在您的头上。C++ `std::string` 要安全得多，并提供了应该让任何优秀程序员远离使用 C 风格字符串的功能。

### Q. 字符串的长度是否包括末尾的空终止符？
A. 不包括。字符串 "Hello World" 的长度是 11，包括空格，但不包括标记末尾的（不可见的）空字符。

### Q. 好吧，我仍然想在定义的 `char` 数组中使用 C 风格字符串。我使用的数组大小应该是多少？
A. 使用 C 风格字符串的复杂之处之一在于此。数组的大小应比它将包含的最大字符串的大小大 1。这是必不可少的，以便它能容纳最长字符串末尾的空字符。如果 "Hello World" 是您的 `char` 数组将持有的最大字符串，那么数组的长度需要为 11 + 1 = 12 个字符。显然，这个数组不太适合包含用户输入，因为用户很容易超过其边界并导致缓冲区溢出。

## 工作坊

工作坊提供测验问题，以帮助您巩固对所学内容的理解，并提供练习，让您有机会使用所学内容。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保您理解答案后再继续下一课。

## 测验

- 1. 检查清单 4.1 中的数组 `myNumbers`。该数组中第一个和最后一个元素的索引是什么？
- 2. 如果需要允许用户输入字符串，您会使用 C 风格字符串吗？
- 3. 编译器在 `"\0"` 中看到多少个字符？
- 4. 您忘记在 C 风格字符串末尾添加空终止符。使用它时会发生什么？
- 5. 查看清单 4.4 中 `vector` 的声明，并尝试编写一个包含 `char` 类型元素的动态数组。

## 练习

- 1. 声明一个表示棋盘方格的数组；该数组应为一个 `enum`，用于定义可能占据方格的棋子。

提示：`enum` 将包含枚举项（`Pawn`、`Rook`、`Bishop` 等等），从而限制数组元素可以持有的可能值范围。不要忘记，单元格也可以是空的！





## 2. BUG BUSTERS: 这段代码片段有什么问题？

```
int myNumbers[5];
myNumbers[5] = 450; // Setting the 5th element to value 450
```

## 第 5 课。使用表达式、语句和运算符

从本质上讲，程序是按顺序执行的一组命令。这些命令被编程为表达式和语句，并使用运算符来执行特定的计算或操作。

在本课中，你将学习

- 什么是语句
- 什么是块或复合语句
- 什么是运算符
- 如何执行简单的算术和逻辑操作

### 语句

无论是口语还是编程语言，都由一个接一个执行的语句组成。让我们分析一下你学到的第一个重要语句：

```
cout << "Hello World" << endl;
```

使用 `cout` 的语句通过控制台在屏幕上显示文本。C++ 中的每个语句都以分号（`;`）结尾，分号定义了语句的边界。这类似于你在英语句子末尾添加的句号（.）。下一个语句可以紧跟在分号后面开始。因此，在 C++ 中，这一行包含两个语句：

```
cout << "Hello World" << endl; cout << "Another hello" << endl;
```

但是，为了方便和可读性，程序员通常每行编写一个语句。

> **注意**
> 空白字符（包括空格、制表符、换行符、回车符等）通常对编译器不可见。但是，字符串字面量中的空白字符会影响输出。

以下代码无效：

```
cout << "Hello
World" << endl; // new line in string literal not allowed
```

此类代码通常会导致错误，指出编译器在第一行缺少右引号（"）和语句终止分号（;）。如果出于某种原因需要将语句分成两行，可以在第一行末尾插入反斜杠（`\`）来实现：

```
cout << "Hello \
World" << endl; // split to two lines is OK
```

将前面的语句写成两行的另一种方法是写两个字符串字面量，而不是只写一个：

```
cout << "Hello " 
"World" << endl; // two string literals is also OK
```

在前面的示例中，编译器会注意到两个相邻的字符串字面量，并为你将它们连接起来。

> 当你有长文本元素或由许多变量组成的复杂表达式，导致语句长度远超大多数显示器允许范围时，将语句拆分为多行会很有用。

### 复合语句，或块

当你将语句组合在大括号 {...} 中时，你就创建了一个复合语句，或称为块：

```
{
  int daysInYear = 365;
  cout << "Block contains an int and a cout statement" << endl;
}
```

块通常将许多语句组合在一起，以表明它们属于同一组。在编程条件 if 语句或循环时，块特别有用，这些内容将在第 6 课“控制程序流程”中解释。

### 使用运算符

运算符是 C++ 提供的工具，使你能够处理数据、转换数据、处理数据，并可能基于数据做出决策。

### 赋值运算符（=）

赋值运算符是你在本书中已经直觉地使用过的一个运算符：

```
int daysInYear = 365;
```

此语句使用赋值运算符将整数初始化为 365。赋值运算符用右侧的值（称为 r-value）替换左侧操作数（不着边际地称为 l-value）所包含的值。

### 理解 l-值和 r-值

l-值通常指内存中的位置。前面示例中的变量 daysInYear 实际上是内存位置的句柄，是一个 l-值。另一方面，r-值可以是内存位置的实际内容。

因此，所有 l-值都可以是 r-值，但并非所有 r-值都可以是 l-值。为了更好地理解，请看下面的示例，该示例毫无意义，因此无法编译：

```
365 = daysInYear;
```

### 用于加（+）、减（-）、乘（*）、除（/）和取模（%）的运算符

你可以使用 + 进行加法、- 进行减法、* 进行乘法、/ 进行除法、% 进行取模运算，在两个操作数之间执行算术运算：

```
int num1 = 22;
int num2 = 5;
int addNums = num1 + num2; // 27
int subtractNums = num1 - num2; // 17
int multiplyNums = num1 * num2; // 110
int divideNums = num1 / num2; // 4
int moduloNums = num1 % num2; // 2
```

请注意，除法运算符（/）返回两个操作数之间除法的结果。但是，对于整数，结果不包含小数，因为整数定义上无法保存小数数据。取模运算符（%）返回除法运算符的余数，且仅适用于整数值。清单 5.1 是一个简单的程序，对用户输入的两个数字执行算术函数。

### 输入

### 清单 5.1 演示对用户输入的整数使用算术运算符

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:    cout << "Enter two integers:" << endl;
6:    int num1 = 0, num2 = 0;
7: cin >> num1;
8: cin >> num2;
9:
10: cout << num1 << " + " << num2 << " = " << num1 + num2 << endl;
11: cout << num1 << " - " << num2 << " = " << num1 - num2 << endl;
12: cout << num1 << " * " << num2 << " = " << num1 * num2 << endl;
13: cout << num1 << " / " << num2 << " = " << num1 / num2 << endl;
14: cout << num1 << " % " << num2 << " = " << num1 % num2 << endl;
15:
16: return 0;
17: }
```

### 输出

输入两个整数：
365
25
365 + 25 = 390
365 - 25 = 340
365 * 25 = 9125
365 / 25 = 14
365 % 25 = 15

### 分析

程序的大部分内容不言自明。最引人关注的行可能是第 14 行，它使用了 % 取模运算符。这将返回 num1（365）除以 num2（25）的结果所得的余数。

### 用于递增（++）和递减（--）的运算符

有时你需要按 1 递增计数。这有助于控制循环，在每次循环执行后都需要递增或递减变量的值。

C++ 包含 ++（递增）和 --（递减）运算符，以帮助你完成此任务。

你使用这些运算符的方式如下：

```
int num1 = 101;
int num2 = num1++; // Postfix increment operator
int num2 = ++num1; // Prefix increment operator
int num2 = num1--; // Postfix decrement operator
int num2 = --num1; // Prefix decrement operator
```

正如此示例所示，使用递增和递减运算符有两种不同的方式：在操作数之前和之后。放置在操作数之前的运算符称为前置递增或前置递减运算符，放置在操作数之后的运算符称为后置递增或后置递减运算符。

### 是后置还是前置？

理解前置和后置之间的区别并根据具体情况使用其中一种非常重要。后置运算符执行的结果是：r-值（右侧的变量）首先被赋给 l-值，在该赋值之后，r-值被递增（或递减）。这意味着，在使用了后置运算符的情况下，`num2` 的值是 `num1` 的旧值（递增或递减操作之前的值）。

前置运算符的行为正好相反。r-值首先被递增，然后赋给 l-值。在使用了前置运算符的情况下，`num2` 和 `num1` 具有相同的值。清单 5.2 演示了前置和后置递增及递减运算符对示例整数的影响。

### 输入

### 清单 5.2 演示后置和前置运算符之间的区别

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   int startValue = 101;
6:   cout << "Start value of integer being operated: " << startValue <<
7:   endl;
8:   int postfixIncrement = startValue++;
9:   cout << "Result of Postfix Increment = " << postfixIncrement << endl;
10:  cout << "After Postfix Increment, startValue = " << startValue << endl;
11:
12:  startValue = 101; // Reset
13:  int prefixIncrement = ++startValue;
14:  cout << "Result of Prefix Increment = " << prefixIncrement << endl;
15:  cout << "After Prefix Increment, startValue = " << startValue << endl;
16:
17:  startValue = 101; // Reset
18:  int postfixDecrement = startValue--;
19:  cout << "Result of Postfix Decrement = " << postfixDecrement << endl;
20:  cout << "After Postfix Decrement, startValue = " << startValue << endl;
21:
22:  startValue = 101; // Reset
23:  int prefixDecrement = --startValue;
24:  cout << "Result of Prefix Decrement = " << prefixDecrement << endl;
25:  cout << "After Prefix Decrement, startValue = " << startValue << endl;
26:
27:  return 0;
28: }




## 输出

```
Start value of integer being operated: 101
Result of Postfix Increment = 101
After Postfix Increment, startValue = 102
Result of Prefix Increment = 102
After Prefix Increment, startValue = 102
Result of Postfix Decrement = 101
After Postfix Decrement, startValue = 100
Result of Prefix Decrement = 100
After Prefix Decrement, startValue = 100
```

## 分析

结果表明，后缀运算符与前缀运算符不同之处在于，第 8 行和第 18 行中被赋值的左值包含递增或递减操作前整数的原始值。另一方面，第 13 行和第 23 行的前缀操作会导致左值被赋为递增或递减后的值。在选择运算符类型时，这是需要牢记的最重要区别。

请注意，在以下语句中，前缀或后缀运算符对程序输出没有区别：

```
startValue++; // Is the same as...
++startValue;
```

这是因为没有对初始值进行赋值，两种情况下的最终结果只是整数 startValue 被递增。

## 注意

你经常会听到这样的情况：出于性能更好的考虑，前缀递增或前缀递减运算符优于其后缀变体。也就是说，++startValue 优于 startValue++。

至少从理论上讲，这是正确的，因为使用后缀运算符时，编译器需要临时存储初始值，以防需要将其赋值。在这些情况下，对整数的性能影响可以忽略不计，但在某些类的情况下，这个论点可能有道理。然而，智能编译器可能会优化并减少上述差异。

## 相等运算符 (== 和 !=)

在采取行动之前，你通常需要检查某个条件是否满足或不满足。相等运算符 ==（操作数相等）和 !=（操作数不相等）正好可以帮助你完成此操作。

相等检查的结果是一个 bool 值——即 true 或 false：

```
int personAge = 20;
bool checkEquality = (personAge == 20); // true
bool checkInequality = (personAge != 100); // true

bool checkEqualityAgain = (personAge == 200); // false
bool checkInequalityAgain = (personAge != 20); // false
```

## 关系运算符

除了相等检查之外，你可能还想检查某个变量与某个值的不等关系。为此，C++ 包含关系运算符（参见表 5.1）。

### 表 5.1 关系运算符

| 运算符名称 | 描述 |
|---|---|
| 小于 (<) | 如果一个操作数小于另一个操作数 (`op1 < op2`)，则求值为 `true`；否则，求值为 `false` |
| 大于 (>) | 如果一个操作数大于另一个操作数 (`op1 > op2`)，则求值为 `true`；否则，求值为 `false` |
| 小于或等于 (<=) | 如果一个操作数小于或等于另一个操作数，则求值为 `true`；否则，求值为 `false` |
| 大于或等于 (>=) | 如果一个操作数大于或等于另一个操作数，则求值为 `true`；否则，求值为 `false` |

如表 5.1 所示，比较操作的结果始终是 `true` 或 `false`——换句话说，是一个 `bool`。以下示例代码说明了如何使用表 5.1 中介绍的关系运算符：

```
int personAge = 20;
bool checkLessThan = (personAge < 100); // true
bool checkGreaterThan = (personAge > 100); // false
bool checkLessThanEqualTo = (personAge <= 20); // true
bool checkGreaterThanEqualTo = (personAge >= 20); // true
bool checkGreaterThanEqualToAgain = (personAge >= 100); // false
```

### 输入

### 清单 5.3 演示相等和关系运算符

```
0: #include <iostream>
1: using namespace std;
2:
3:int main()
4: {
5:    cout << "Enter two integers:" << endl;
6:   int num1 = 0, num2 = 0;
7:   cin >> num1;
8:   cin >> num2;
9:
10:   bool isEqual = (num1 == num2);
11:   cout << "\nEquality test: " << isEqual << endl;
12:
13:   bool isInequal = (num1 != num2);
14:   cout << "\nInequality test: " << isInequal << endl;
15:
16:   bool isGT = (num1 > num2); // greater than
17:   cout << "\n" << num1 << " > " << num2 << " \n test: " << isGT << endl;
18:
19:   bool isLT = (num1 < num2); // lesser than
20:   cout << "\n" << num1 << " < " << num2 << " \n test: " << isLT << endl;
21:
22:   bool isGTE = (num1 >= num2); // greater than or equal to
23:   cout << "\n" << num1 << " >= " << num2 << " \n test: " << isGTE << endl;
24:
25:   bool isLTE = (num1 <= num2); // lesser than or equal to
26:   cout << "\n" << num1 << " <= " << num2 << " \n test: " << isLTE << endl;
27:
28:   return 0;
29: }
```

### 输出

```
First run:

Enter two integers:
365
-24
Equality test: 0
Inequality test: 1
365 > -24 test: 1
365 < -24 test: 0
365 >= -24 test: 1
365 <= -24 test: 0
```

```
Next run:
Enter two integers:
101
101
Equality test: 1
Inequality test: 0
101 > 101 test: 0
101 < 101 test: 0
101 >= 101 test: 1
101 <= 101 test: 1
```

### 分析

该程序显示各种操作的二进制结果，其中测试结果 0 表示 `false`，1 表示 `true`。请注意当提供的两个整数相同时的输出。运算符 `==`、`>=` 和 `<=` 产生相同的结果。

相等和关系运算符的输出是二进制的，这一特点使这些运算符非常适合用于辅助决策的语句中，以及用作循环条件表达式，以确保循环仅在条件求值为 `true` 时执行。你可以在第 6 课中了解更多关于条件执行和循环的内容。

> **注意**
> 清单 5.3 的输出将包含 `false` 的布尔值显示为 0。包含 `true` 的显示为 1。从编译器的角度来看，当表达式求值为 0 时，该表达式求值为 `false`。针对 `false` 的检查就是针对零的检查。求值为非零值的表达式被视为 `true`。

## C++20 三向比较运算符 (<=>)

三向比较运算符是 C++ 的一个现代新增特性。该运算符于 2020 年正式引入，运算符 `<=>` 比较两个操作数，并揭示一个是否小于另一个、一个是否大于另一个，或者两者是否相等，如下所示：

```
Type var1 = value1, var2 = value2;
auto resultOfComparison = var1 <=> var2;
```

在此示例中，

- 如果 resultOfComparison 小于零，则 var1 小于 var2。
- 如果 resultOfComparison 大于零，则 var1 大于 var2。
- 如果 resultOfComparison 为零，则 var1 等于 var2。

由于该运算符可用于模拟大于和小于比较，因此它被认为相当基础，并且其优先级高于各种关系运算符。

### 输入

### 清单 5.4 演示在比较数字时使用三向比较运算符 (<=>)

```
0: #include <iostream>
1: #include <compare>
2: using namespace std;
3:
4: int main()
5: {
6:   int num1, num2;
7:   cout << "Enter two integers" << endl;
8:   cin >> num1;
9:   cin >> num2;
10:
11:   auto resultofComparison = (num1 <=> num2); // introduced in C++20!
12:
13:   if (resultofComparison < 0)
14:     cout << "num1 is less than num2" << endl;
15:   else if (resultofComparison > 0)
16:     cout << "num1 is greater than num2" << endl;
17:   else // comparison evaluates to zero
18:     cout << "They're equal" << endl;
19:
20:   return 0;
21: }
```

### 输出

```
First run:
Enter two integers
101
-5
num1 is greater than num2
```

### 另一次运行：

```
Enter two integers
-5
10
num1 is less than num2
```

### 最后一次运行：

```
Enter two integers
2020
2020
They're equal
```

### 分析

请关注第 11 行，它使用了三向比较运算符 <=>。比较结果被赋给变量 resultOfComparison。你使用 auto 让编译器根据操作数的性质自动推断结果的类型。对于整数操作数（如本示例所示），编译器将操作结果存储在类型为 std::strong_ordering 的变量中。该示例演示了运算符 <=> 的一种用法如何产生结果，而否则在清单 5.3 中需要三个操作（<、> 和 ==）。

### 注意

某些编译器（截至撰写本文时，尤其是 clang++）在使用三向比较运算符 <=> 时要求你包含 <compare>，如清单 5.4 第 1 行所示。该头文件定义了返回类型 std::strong_ordering 或 std::partial_ordering。

### 提示

由于其外观，<=> 运算符非正式地被称为“太空船运算符”！

## 逻辑运算 NOT、AND、OR 和 XOR

逻辑 NOT 操作由运算符 ! 支持，并作用于单个操作数。表 5.2 是逻辑 NOT 操作的真值表，如预期，它只是反转提供的布尔标志。

### 表 5.2 逻辑 NOT 操作的真值表





| 操作数 | NOT（操作数）的结果 |
|---|---|
| false | true |
| true | false |

其他运算符，例如 AND、OR 和 XOR，需要两个操作数。仅当每个操作数都求值为 true 时，逻辑 AND 运算才求值为 true。表 5.3 演示了逻辑 AND 运算的工作方式。

### 表 5.3 逻辑 AND 运算的真值表

| 操作数 1 | 操作数 2 | 操作数 1 AND 操作数 2 的结果 |
|---|---|---|
| false | false | false |
| true | false | false |
| false | true | false |
| true | true | true |

逻辑 AND 运算由运算符 && 支持。

当至少一个操作数求值为 true 时，逻辑 OR 运算求值为 true，如表 5.4 所示。

### 表 5.4 逻辑 OR 运算的真值表

| 操作数 1 | 操作数 2 | 操作数 1 OR 操作数 2 的结果 |
|---|---|---|
| false | false | false |
| true | false | true |
| false | true | true |
| true | true | true |

逻辑 OR 运算由运算符 || 支持。

异或（缩写为 XOR）运算与逻辑 OR 略有不同，因为它仅在任一操作数（但不是两者）为 true 时才求值为 true，如表 5.5 所示。

### 表 5.5 逻辑 XOR 运算的真值表

| 操作数 1 | 操作数 2 | 操作数 1 XOR 操作数 2 的结果 |
|---|---|---|
| false | false | false |
| true | false | true |
| false | true | true |
| true | true | false |

C++ 以运算符 ^ 的形式提供按位异或。该运算符有助于对操作数的位执行异或运算生成的结果进行求值。

## 使用 C++ 逻辑运算符 NOT (!)、AND (&&) 和 OR (||)

考虑以下语句：

- "如果下雨 且 没有公交车，我无法去上班。"
- "如果有大幅折扣 或者 我获得了创纪录的奖金，我可以买那辆车。"

在编程中，你需要这样的逻辑结构，其中两个操作的结果在逻辑上下文中用于决定程序的未来流程。C++ 提供了逻辑 AND 和 OR 运算符，你可以在条件语句中使用它们来有条件地更改程序的流程。

清单 5.5 演示了逻辑 AND 和逻辑 OR 运算符的工作原理。

### 输入

### 清单 5.5 分析逻辑 AND (&&) 和逻辑 OR (||)

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     cout << "Enter true(1) or false(0) for two operands:" << endl;
6:     bool op1 = false, op2 = false;
7:     cin >> op1;
8:     cin >> op2;
9:
10:    cout << op1 << " AND " << op2 << " = " << (op1 && op2) << endl;
11:    cout << op1 << " OR " << op2 << " = " << (op1 || op2) << endl;
12:
13:    return 0;
14: }
```

### 输出

### 第一次运行：

```
Enter true(1) or false(0) for two operands:
1
0
1 AND 0 = 0
1 OR 0 = 1
```

### 下一次运行：

```
Enter true(1) or false(0) for two operands:
1
1
1 AND 1 = 1
1 OR 1 = 1
```

### 分析

该程序在第 10 行和第 11 行演示了逻辑运算符 AND 和 OR 的用法和功能。该程序未展示的是如何在决策中使用它们。
清单 5.6 显示了一个程序，该程序根据变量中包含的值执行不同的代码行。它使用条件语句处理和逻辑运算符来确定要执行哪些语句。

### 输入

### 清单 5.6 用于决策的 if 语句中的逻辑 NOT (!) 和逻辑 AND (&&) 运算符

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:    cout << "Use boolean values(0 / 1) to answer" << endl;
6:    cout << "Is it raining? ";
7:    bool isRaining = false;
8:    cin >> isRaining;
9:
10:   cout << "Do you have buses on the streets? ";
11:   bool busesFly = false;
12:   cin >> busesFly;
13:
14:   // Conditional statement uses logical AND and NOT
15:   if (isRaining && !busesFly)
16:     cout << "You cannot go to work" << endl;
17:   else
18:     cout << "You can go to work" << endl;
19:
20:   if (isRaining && busesFly)
21:     cout << "Take an umbrella" << endl;
22:
23:   if ((!isRaining) && busesFly)
24:     cout << "Enjoy the sun and have a nice day" << endl;
25:
26:   return 0;
27: }
```

### 输出

### 第一次运行：

```
Use boolean values(0 / 1) to answer
Is it raining? 1
Do you have buses on the streets? 1
You can go to work
Take an umbrella

Next run:
Use boolean values(0 / 1) to answer
Is it raining? 1
Do you have buses on the streets? 0
You can go to work

Last run:
Use boolean values(0 / 1) to answer
Is it raining? 0
Do you have buses on the streets? 1
You can go to work
Enjoy the sun and have a nice day
```

### 分析

清单 5.6 中的程序显示了使用 `if` 构造的条件语句，该构造尚未向你介绍。目前，你可以尝试通过与输出对照来理解此构造的行为。第 15 行包含逻辑表达式 `isRaining && !busesFly`，可读作“下雨 且 无公交车”。这使用逻辑 AND 运算符来连接公交车的缺失（通过对公交车存在状态进行逻辑 NOT 指示）与雨的存在。

> **注意**
> 
> 如果你想了解有关帮助条件执行的 `if` 构造的更多信息，可以快速访问第 6 课。

清单 5.7 使用逻辑 NOT (!) 和 OR (||) 运算符来演示条件处理。

### 输入

### 清单 5.7 使用逻辑 NOT 和逻辑 OR 运算符来帮助决定是否可以购买梦想中的汽车

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   cout << "Answer questions with 0 or 1" << endl;
6:   cout << "Is there a discount on your favorite car? ";
7:   bool onDiscount = false;
8:   cin >> onDiscount;
9:
10:   cout << "Did you get a fantastic bonus? ";
11:   bool fantasticBonus = false;
12:   cin >> fantasticBonus;
13:
14:   if (onDiscount || fantasticBonus)
15:     cout << "Congratulations, you can buy that car!" << endl;
16:   else
17:     cout << "Sorry, waiting a while is a good idea" << endl;
18:
19:   if (!onDiscount)
20:     cout << "Car not on discount" << endl;
21:
22:   return 0;
23: }
```

### 输出

### 第一次运行：
用 0 或 1 回答问题
你喜欢的汽车有折扣吗？ 0
你得到了惊人的奖金吗？ 1
恭喜，你可以买那辆车了！
汽车未打折

### 下一次运行：
用 0 或 1 回答问题
你喜欢的汽车有折扣吗？ 0
你得到了惊人的奖金吗？ 0
抱歉，等待一段时间是个好主意
汽车未打折

### 最后一次运行：
用 0 或 1 回答问题
你喜欢的汽车有折扣吗？ 1
你得到了惊人的奖金吗？ 1
恭喜，你可以买那辆车了！

### 分析

该程序建议在你获得折扣或获得了惊人的奖金（或两者皆有）时购买汽车。否则，它建议等待。第 14 行使用 `if` 构造，后跟第 16 行的相应 `else`。当条件 `(onDiscount || fantasticBonus)` 求值为 `true` 时，`if` 构造执行第 15 行的以下语句。该表达式包含逻辑 OR 运算符，如果你喜欢的汽车有折扣或你收到了惊人的奖金，则求值为 `true`。当表达式求值为 `false` 时，将执行第 17 行 `else` 后的语句。该清单在第 19 行使用逻辑 NOT 操作来提醒你汽车未打折。

## 按位 NOT (~)、AND (&)、OR (|) 和 XOR (^) 运算符

逻辑运算符与按位运算符之间的区别在于，按位运算符不像逻辑运算符那样返回布尔结果 `true` 或 `false`。相反，它们在位级别工作，返回修改操作数中各个位的结果。C++ 允许你以按位模式执行 NOT、OR、AND 和异或（即 XOR）等操作，在此模式下，你可以通过使用 `~` 对各个位取反、使用 `|` 对各个位进行 OR 操作、使用 `&` 对各个位进行 AND 操作、使用 `^` 对各个位进行 XOR 操作来操纵各个位。后三种操作是针对你选择的一个数字（通常是位掩码）执行的。

### 输入

### 清单 5.8 使用按位运算符对整数中的各个位执行 NOT、AND、OR 和 XOR

```
0: #include <iostream>
1: #include <bitset>
2: using namespace std;
3:
4: int main()
5: {
6:     cout << "Enter a number (0 - 255) : ";
7:     unsigned short inputNum = 0;
8:     cin >> inputNum;
9:
10:    bitset<8> inputBits (inputNum);
11:    cout << inputNum << " in binary is " << inputBits << endl;
12:
13:    bitset<8> bitwiseNOT = (~inputNum);
14:    cout << "~Bitwise NOT ~" << endl;
15:    cout << " inputBits " << " = " << bitwiseNOT << endl;
16:
17:    cout << "Bitwise AND, & with 0001111" << endl;
18:    bitset<8> bitwiseAND = (0x0F & inputNum); // 0x0F is hex for 0001111
19:    cout << "0001111 & " << inputBits << " = " << bitwiseAND << endl;
```





```cpp
20:     cout << "Bitwise OR, | with 00001111" << endl;
21:     bitset<8> bitwiseOR = (0x0F | inputNum);
22:
23:     cout << "00001111 | " << inputBits << " = " << bitwiseOR << endl;
24:
25:     cout << "Bitwise XOR, ^ with 00001111" << endl;
26:     bitset<8> bitwiseXOR = (0x0F ^ inputNum);
27:     cout << "00001111 ^ " << inputBits << " = " << bitwiseXOR << endl;
28:
29:     return 0;
30: }
```

### 输出

输入一个数字 (0 - 255): 181
181 的二进制是 10110101
按位取反 ~
~10110101 = 01001010
按位与，& 与 00001111
00001111 & 10110101 = 00000101
按位或，| 与 00001111
00001111 | 10110101 = 10111111
按位异或，^ 与 00001111
00001111 ^ 10110101 = 10111010

### 分析

本程序使用 `bitset` —— 这是一种你尚未见过的类型——来简化二进制数据的显示。这里 `std::bitset` 的作用纯粹是帮助显示，除此之外别无他用。在第 10、13、18 和 22 行中，你实际上是将一个整数赋值给 `bitset` 对象，用于以二进制模式显示相同的整数数据。运算是在整数上进行的。目前，请关注输出，它显示用户输入的原始整数 181 的二进制形式，然后演示按位运算符 `~`、`&`、`|` 和 `^` 对整数的影响。你会看到，第 13 行中使用的按位非会切换各个位。该程序还演示了运算符 `&`、`|` 和 `^` 的工作原理，即使用两个操作数中的每一位执行运算以生成结果。将此结果与前面介绍的真值表相关联，其工作原理应该会对你更加清晰。

### 注意

> 如果你想了解更多关于在 C++ 中操作位标志的内容，请参阅第 25 课，“使用 STL 操作位标志”。它更详细地介绍了 `std::bitset`。

## 按位右移 (>>) 和左移 (<<) 运算符

移位运算符将整个位序列向右或向左移动，因此可以帮助按 2 的倍数进行乘法或除法运算，此外在应用程序中还有其他用途。

**提示**
将位左移一位即可实现乘以 2。
例如，011 是三的二进制形式。将位左移一位得到 110，即六的二进制形式！相反，将位右移一位相当于除以 2。

以下是使用移位运算符乘以 2 的示例：

```
int doubledValue = num << 1; // shift bits one position left to double val
```

以下是使用移位运算符除以 2 的示例：

```
int halvedValue = num >> 1; // shift bits one position right to halve val
```

### 清单 5.9 使用按位右移运算符 (>>) 对输入整数进行四分之一和一半，以及使用左移运算符 (<<) 进行加倍和四倍

### 输入

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   cout << "Enter a number: ";
6:   int inputNum = 0;
7:   cin >> inputNum;
8:
9:   int halfNum = inputNum >> 1;
10: int quarterNum = inputNum >> 2;
11: int doubleNum = inputNum << 1;
12: int quadrupleNum = inputNum << 2;
13:
14: cout << "Quarter: " << quarterNum << endl;
15: cout << "Half: " << halfNum << endl;
16: cout << "Double: " << doubleNum << endl;
17: cout << "Quadruple: " << quadrupleNum << endl;
18:
19: return 0;
20: }
```

### 输出

输入一个数字：16
四分之一：4
一半：8
双倍：32
四倍：64

### 分析

输入的数字是 16，其二进制形式为 10000。在第 9 行，你将其向右移动 1 位，将其变为 01000，即 8，从而有效地将其减半。在第 10 行，你将其向右移动 2 位，将 10000 变为 00100，即 4。第 11 行和第 12 行中的左移运算符产生的效果正好相反。你将左移运算符向左移动 1 位得到 100000，即 32，向左移动 2 位得到 1000000，即 64，从而有效地将数字加倍和四倍！

> **注意**
> 
> 按位移位运算符不会旋转值。也就是说，最有效位中包含的值在左移时不会旋转回最低有效位，右移时亦然。

## 复合赋值运算符

复合赋值运算符是赋值运算符，其中左侧操作数被赋予运算结果的值。

请考虑以下代码：

```
int num1 = 22;
int num2 = 5;
num1 += num2; // num1 contains 27 after the operation
```

这与以下代码行表达的内容相似：

```
num1 = (num1 + num2);
```

因此，+= 运算符的效果是计算两个操作数的和，然后将其赋给左侧的操作数（即 num1）。表 5.6 提供了许多复合赋值运算符的快速参考，并解释了它们的工作原理。

## 表 5.6 复合赋值运算符

| 运算符 | 用法 | 等价 |
|---|---|---|
| 加法赋值 | `num1 += num2;` | `num1 = num1 + num2;` |
| 减法赋值 | `num1 -= num2;` | `num1 = num1 - num2;` |
| 乘法赋值 | `num1 *= num2;` | `num1 = num1 * num2;` |
| 除法赋值 | `num1 /= num2;` | `num1 = num1 / num2;` |
| 取模赋值 | `num1 %= num2;` | `num1 = num1 % num2;` |
| 按位左移赋值 | `num1 <<= num2;` | `num1 = num1 << num2;` |
| 按位右移赋值 | `num1 >>= num2;` | `num1 = num1 >> num2;` |
| 按位与赋值 | `num1 &= num2;` | `num1 = num1 & num2;` |
| 按位或赋值 | `num1 |= num2;` | `num1 = num1 | num2;` |
| 按位异或赋值 | `num1 ^= num2;` | `num1 = num1 ^ num2;` |

清单 5.10 演示了使用这些运算符的效果。

### 输入

### 清单 5.10 使用复合赋值运算符进行加法、减法、除法、取模、移位以及按位或、与和异或运算

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     cout << "Enter a number: ";
6:     int value = 0;
7:     cin >> value;
8:
9:     value += 8;
10:    cout << "After += 8, value = " << value << endl;
11:    value -= 2;
12:    cout << "After -= 2, value = " << value << endl;
13:    value /= 4;
14:    cout << "After /= 4, value = " << value << endl;
15:    value *= 4;
16:    cout << "After *= 4, value = " << value << endl;
17:    value %= 1000;
18:    cout << "After %= 1000, value = " << value << endl;
19:    // Note: henceforth assignment happens within cout
20:
21:    cout << "After <<= 1, value = " << (value <<= 1) << endl;
22:    cout << "After >>= 2, value = " << (value >>= 2) << endl;
23:
24:    cout << "After |= 0x55, value = " << (value |= 0x55) << endl;
25:    cout << "After ^= 0x55, value = " << (value ^= 0x55) << endl;
26:    cout << "After &= 0x0F, value = " << (value &= 0x0F) << endl;
27:
28:    return 0;
29: }
```

### 输出

输入一个数字：440
在 += 8 之后，value = 448
在 -= 2 之后，value = 446
在 /= 4 之后，value = 111
在 *= 4 之后，value = 444
在 %= 1000 之后，value = 444
在 <<= 1 之后，value = 888
在 >>= 2 之后，value = 222
在 |= 0x55 之后，value = 223
在 ^= 0x55 之后，value = 138
在 &= 0x0F 之后，value = 10

### 分析

请注意，value 在整个程序中通过各种赋值运算符不断被修改。每个操作都使用 value 进行，操作结果会重新赋给它。因此，在第 9 行，用户输入的 440 加上 8，结果为 448，并重新赋给 value。在随后的第 11 行输出中，从 448 减去 2，结果为 446，并重新赋给 value，以此类推。

## 使用 sizeof() 运算符确定变量占用的内存

sizeof() 运算符确定特定类型或变量消耗的内存量（以字节为单位）。使用 sizeof() 的方式如下：

```
sizeof(variable);
```

或如下：

```
sizeof(type);
```

### 注意

> sizeof(...) 看起来像是一个函数，但它不是函数。sizeof() 是一个运算符。有趣的是，程序员无法定义此运算符，因此也无法对其进行重载。

> 你将在第 12 课“运算符类型和运算符重载”中了解更多关于定义自己的运算符的内容。

清单 5.11 演示了使用 sizeof() 来确定数组占用的内存空间。此外，你可能希望重新查看清单 3.5，以分析 sizeof() 在确定最常见变量类型所占用内存方面的用法。

### 输入

### 清单 5.11 使用 sizeof() 确定 100 个整数的数组及其每个元素占用的字节数

```cpp
0: #include <iostream>
1: using namespace std;
```





```
2:
3: int main()
4: {
5: cout << "Use sizeof to determine memory used by arrays" << endl;
6: int myNumbers [100];
7:
8: cout << "Bytes used by an int: " << sizeof(int) << endl;
9: cout << "Bytes used by myNumbers: " << sizeof(myNumbers) << endl;
10: cout << "Bytes used by an element: " << sizeof(myNumbers[0]) << endl;
11:
12: return 0;
13: }
```

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_126_0.png)

## 输出

Use sizeof to determine memory used by arrays
Bytes used by an int: 4
Bytes used by myNumbers: 400
Bytes used by an element: 4

## 分析

该程序演示了 sizeof() 如何能够返回由 100 个整数组成的数组的大小（以字节为单位），即 400 字节。该程序还演示了每个元素的大小为 4 字节。

sizeof() 在您需要为 N 个对象动态分配内存时非常有用，尤其是对于由您自己创建的类型。您将使用 sizeof() 操作的结果来确定每个对象占用的内存量，然后使用 new 运算符动态分配内存。

动态内存分配在第 8 课“指针和引用详解”中有详细说明。

## 运算符优先级和结合性

您可能在学校学过算术运算的顺序。您可能学过 BODMAS 这个缩写词，它代表括号（Brackets）、幂（Orders）、除法（Division）、乘法（Multiplication）、加法（Addition）和减法（Subtraction），并指示复杂算术表达式应计算的顺序。

在 C++ 中，您会使用诸如以下的运算符和表达式：

```
int myNumber = 10 * 30 + 20 - 5 * 5 << 2;
```

表达式应以什么顺序求值？也就是说，哪些运算应在其他运算之前解决？这种顺序绝非留给猜测。各种运算符被调用的顺序由 C++ 标准非常严格地规定。这种顺序称为运算符 *优先级*。

另一个问题：优先级相似的运算符应从右到左还是从左到右求值？这种求值顺序在 C++ 中也有定义，称为运算符 *结合性*。参见表 5.7。

## 表 5.7 运算符优先级

| 排名 | 名称 | 运算符 |
| :--- | :--- | :--- |
| 1 | 作用域分辨率（结合性：从左到右） | :: |
| 2 | 成员选择、下标、递增和递减（结合性：从左到右） | . -><br>()<br>++ -- |
| 3 | sizeof、前置递增和递减、按位取反、逻辑非、一元负号和正号、取地址和解引用、new、new[]、delete、delete[]、强制转换（结合性：从右到左） | ++ --<br>^ !<br>- +<br>& *<br>() |
| 4 | 指针的成员选择（结合性：从左到右） | .* ->* |
| 5 | 乘法、除法、取模（结合性：从左到右） | * / % |
| 6 | 加法、减法（结合性：从左到右） | + - |
| 7 | 按位左移、按位右移（结合性：从左到右） | << >> |
| 8 | C++20 三路比较 | <=> |
| 9 | 不等关系运算（结合性：从左到右） | < <= > >= |
| 10 | 相等（结合性：从左到右） | == != |
| 11 | 按位与（结合性：从左到右） | & |
| 12 | 按位异或（结合性：从左到右） | ^ |
| 13 | 按位或（结合性：从左到右） | \| |
| 14 | 逻辑与（结合性：从左到右） | && |
| 15 | 逻辑或（结合性：从左到右） | \|\| |
| 16 | 条件运算（结合性：从右到左） | ? : |
| 17 | 赋值（结合性：从右到左） | = *= /= %= += -= <<= >>= &= |= ^= |
| 18 | 逗号（结合性：从左到右） | , |

再看一下前面用作示例的复杂表达式：

```
int myNumber = 10 * 30 + 20 - 5 * 5 << 2;
```

在求值此表达式的结果时，您需要使用与运算符优先级相关的规则，如表 5.7 所示，以了解编译器分配的值。因为乘法优先于加法和减法，而加法和减法又优先于移位，您可以将前面的示例简化为以下内容：

```
int myNumber = 300 + 20 - 25 << 2;
```

由于加法和减法优先于移位，您可以进一步简化为：

```
int myNumber = 295 << 2;
```

最后，您执行移位操作。知道向左移 1 位会使数值翻倍，因此向左移 2 位会使数值变为 4 倍，您可以说该表达式的值为 295 * 4，即 1180。

## 注意

使用括号使代码易于阅读。

前面使用的表达式是为了解释运算符优先级而故意编写得很差。编译器很容易理解，但您也应该编写人类可读的代码。

前面的表达式最好这样写：

```
int myNumber = ((10 * 30) - (5 * 5) + 20) << 2; // 1180
```

| 做 | 不要做 |
| :--- | :--- |
| 使用括号使您的代码和表达式易于阅读。 | 不要编写依赖于运算符优先级表的复杂表达式；您的代码也需要人类可读。 |
| 使用正确的变量类型，并确保您的代码永远不会出现溢出情况。 | |
| 理解所有左值（例如，变量）都可以是右值，但并非所有右值（例如，"Hello World"）都可以是左值。 | 不要混淆 ++variable 和 variable++，或认为它们相同。在用于赋值时，它们不同。 |

## 总结

在本课中，您学习了什么是 C++ 语句、表达式和运算符。您学习了如何在 C++ 中执行加法、减法、乘法和除法等基本算术运算。您还了解了 NOT、AND、OR 和 XOR 等逻辑运算的概览。您学习了 C++ 逻辑运算符 !、&& 和 ||，它们可帮助您编写条件语句，以及按位运算符，如 ~、&、| 和 ^，它们可帮助您一次操作 1 位数据。

您学习了运算符优先级以及使用括号编写人类也能理解的代码有多么重要。您查看了整数溢出以及为什么必须避免它。

## 问答

问：为什么有些程序使用 unsigned int，而 unsigned short 占用内存更少且也能编译？
答：unsigned short 通常限制为 65,535，如果递增，它会溢出到 0。为了避免这种行为，编写良好的应用程序在不确定值是否会远低于此限制时会选择 unsigned int。

问：我需要计算一个数除以三后的两倍。您看到使用以下代码这样做有什么问题吗？

```
int result = Number / 3 << 1;
```

答：是的！您为什么不直接使用括号来使这一行对其他程序员来说更易于阅读呢？

问：我的应用程序将两个整数值 5 和 2 相除：

```
int num1 = 5, num2 = 2;

int result = num1 / num2;
```

执行时，结果包含值 2。这难道不对吗？

答：完全不是。整数不打算包含小数数据。因此，此操作的结果是 2 而不是 2.5。如果您期望的结果是 2.5，请将所有数据类型更改为 *float* 或 *double*，它们用于处理浮点（小数）运算。

## 研习

研习提供测验问题，帮助您巩固对所学内容的理解，并提供练习，让您有机会使用所学内容。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保您理解答案后再继续下一课。

## 测验

- 1. 如果您正在编写一个用于除数的应用程序，哪种数据类型最好：<u>int</u> 还是 <u>float</u>？
- 2. 32 / 7 的值是多少？
- 3. 32.0 / 7 的值是多少？
- 4. `sizeof(...)` 是一个函数吗？
- 5. 您需要计算一个数的两倍，向其加 5，然后再将其翻倍。以下代码行能做到这一点吗？
  
  `int result = number << 1 + 5 << 1;`
  
- 6. 当 XOR 操作数都求值为 true 时，XOR 操作的结果是什么？

## 练习

- 1. 改进测验问题 5 中的代码，使用括号提供清晰度。
- 2. 以下表达式存储的 `result` 值是多少？
  
  `int result = number << 1 + 5 << 1;`
  
- 3. 编写一个程序，提示用户输入两个布尔值并演示


results of various bitwise operators on them.

## 第 6 课. 控制程序流程

大多数应用程序在不同情况下和不同用户输入下表现不同。要编程使应用程序做出不同响应，你需要编写条件语句，在不同情况下执行不同的代码段。

在本课中，你将了解

- 如何在特定条件下使程序表现不同
- 如何在循环中重复执行一段代码
- 如何更好地控制循环中的执行流程

### 使用 if...else 进行条件执行

迄今为止你所见和编写的程序都具有串行执行顺序：从上到下。每一行都会被执行，没有一行会被忽略。然而，在应用程序中，所有代码行按从上到下的方式串行执行的情况很少见。

假设你想要一个程序，如果用户按下 'm' 则相乘两个数字，如果用户按下其他任何键则相加这两个数字。

如图 6.1 所示，并非所有代码路径在每次运行中都会执行。如果用户按下 'm'，则执行相乘两个数字的代码。如果用户输入的不是 'm'，则执行执行加法的代码。绝不会出现两种操作都执行的情况。

开始
Num1 = 25
Num2 = 56
询问用户选择
用户输入 'm' 吗？
Result = Num1 + Num2
Result = Num1 * Num2
显示结果
结束

### 图 6.1 基于用户输入的条件处理示例。

### 使用 if...else 进行条件编程

C++ 中使用 if...else 结构实现代码的条件执行，其形式如下：

```
if (conditional expression)
    Do something when expression evaluates true;
else    // optional
    Do something else when condition evaluates false;
```

因此，如果用户输入 m 则使程序相乘，否则相加的 if...else 结构如下所示：

```
if (userSelection == 'm')
    result = num1 * num2; // multiply
else
    result = num1 + num2; // add
```

### 注意

> 请注意，在 C++ 中，表达式求值为 true 基本上意味着该表达式不求值为 false（其中 false 为零）。因此，任何求值为非零数（无论是负数还是正数）的表达式，在用于条件语句时基本上都被视为求值为 true。

让我们在清单 6.1 中分析这个结构，它允许用户决定是相乘还是相除两个数字，并使用条件处理生成所需的输出。

### 输入

### 清单 6.1 基于用户输入相乘或相加两个整数

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     cout << "Enter two integers: " << endl;
6:     int num1 = 0, num2 = 0;
7:     cin >> num1;
8:     cin >> num2;
9:
10: cout << "Enter 'm' to multiply, anything else to add: ";
11: char userSelection = '\0';
12: cin >> userSelection;
13:
14: int result = 0;
15: if (userSelection == 'm')
16: result = num1 * num2;
17: else
18: result = num1 + num2;
19:
20: cout << "result is: " << result << endl;
21:
22: return 0;
23: }
```

### 输出

第一次运行：
输入两个整数：
25
56
输入 'm' 进行相乘，输入其他任何内容进行相加：m
结果是：1400

下一次运行：
输入两个整数：
25
56
输入 'm' 进行相乘，输入其他任何内容进行相加：a
结果是：81

### 分析

注意第 15 行中 `if` 的使用和第 17 行中 `else` 的使用。你正在指示编译器，当 `if` 后面的表达式 `userSelection == 'm'` 求值为 `true` 时执行第 16 行中的乘法，或者如果该表达式求值为 `false`，则执行第 18 行中的加法。`userSelection == 'm'` 是一个表达式，当用户输入了字符 `m`（区分大小写）时求值为 `true`；否则，它求值为 `false`。因此，这个简单的程序模拟了图 6.1 中的流程图，并演示了应用程序如何在不同情况下表现不同。

### 注意

> `if...else` 结构的 `else` 部分是可选的，在没有任何内容需要在...时执行的情况下不需要使用。

### 警告

第 15 行中一个不经意的分号：

```
15: if (userSelection == 'm');
```

会使 `if` 结构变得毫无意义，因为它会被一个空语句（分号）终止。要小心避免这种情况，因为这基本上使条件处理的尝试无效。

一些优秀的编译器在这种情况下可能会警告你“空控制语句”。

### 在块中条件执行语句

如果你想根据条件是否成立来执行多个语句，需要将它们括在语句块中。这些本质上是用大括号 `{...}` 括起来的多个语句，作为一个块来执行。例如：

```
if (condition)
{
    // condition success block
    Statement 1;
    Statement 2;
}
else
{
    // condition failure block
    Statement 3;
    Statement 4;
}
```

这样的块也称为*复合语句*。清单 6.2 是第 4 课“管理数组和字符串”中清单 4.6 的更安全版本。它使用一个复合语句，如果用户输入的长度在数组范围内，则将用户输入复制到静态字符数组中。

### 输入

### 清单 6.2 在复合语句中将字符串复制到 `char` 数组之前检查边界

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: int main()
5: {
6:     cout << "Enter a line of text: " << endl;
7:     string userInput;
8:     getline (cin, userInput);
9:
10:     char copyInput[20] = {};
11:     if (userInput.length() < 20) // check bounds
12:     {
13:         cout << "Input within bounds, creating copy" << endl;
14:         userInput.copy (copyInput, userInput.length());
15:         cout << "copyInput contains: " << copyInput << endl;
16:     }
17:     else
18:         cout << "Bounds exceeded: cannot copy!" << endl;
19:
20:     return 0;
21: }
```

### 输出

第一次运行：

输入一行文本：
输入在范围内
输入在范围内，正在创建副本
copyInput 包含：输入在范围内

下一次运行：

输入一行文本：
输入对于缓冲区来说太长了
超出边界：无法复制！

### 分析

请注意，在第 11 行，在将字符串复制到缓冲区之前，首先检查其长度与缓冲区长度（20）是否匹配。此检查的另一个特点是，在第 12 至 16 行中存在一个语句块（也称为复合语句），当检查求值为 true 时该块会运行。

### 提示

C++17 引入了在 `if` 语句中包含初始化。将其应用于清单 6.2 的第 10 和 11 行，你将得到

```
if (char copyInput[20] = {}; userInput.length() < 20)
{
    // statements
}
```

变量 `copyInput` 的作用域现在仅限于使用它的 `if` 语句。本课后面将介绍的 switch 结构也支持此功能。

### 嵌套 `if` 语句

你经常会遇到需要针对大量不同条件进行验证的情况，其中许多条件依赖于先前条件的求值结果。C++ 允许你嵌套 `if` 语句来处理此类要求。

嵌套 `if` 语句如下所示：

```
if (expression1)
{
    DoSomething1;
    if (expression2)
        DoSomething2;
    else
        DoSomethingElse2;
}
else
    DoSomethingElse1;
```

考虑一个类似于清单 6.1 的应用程序，用户可以通过按下 `d` 或 `m` 指示应用程序进行除法或乘法。现在，只有在除数非零时才允许进行除法。因此，除了检查用户输入的预期命令外，当用户指示程序进行除法时，检查除数是否非零也很重要。清单 6.3 使用嵌套 `if` 结构。

### 输入

### 清单 6.3 在乘法或除法中使用嵌套 `if` 语句

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
```




## 输出

第一次运行：

Enter two numbers:
45
9
Enter 'd' to divide, anything else to multiply: m
You wish to multiply!
45 x 9 = 405

下一次运行：

Enter two numbers:
22
7
Enter 'd' to divide, anything else to multiply: d
You wish to divide!
22 / 7 = 3.14286

最后一次运行：

Enter two numbers:
365
0
Enter 'd' to divide, anything else to multiply: d
You wish to divide!
Division by zero is not allowed

## 分析

输出是使用三组不同输入运行程序三次的结果。如你所见，程序在这三次运行中执行了不同的代码路径。与清单 6.1 相比，该程序有一些更改。

- 数字被接受为浮点型变量，以便更好地处理小数，在除数运算中小数很重要。
- if 条件与清单 6.1 中的不同。你不再检查用户是否按下了 'm'；相反，第 14 行包含一个表达式 (userSelection == 'd')，当用户按下 d 时该表达式求值为 true。如果是，则继续执行除法。
- 鉴于该程序用于除以两个数字，且除数由用户输入，检查除数是否非零很重要。这是通过第 17 行中的嵌套 if 完成的。

因此，该程序演示了嵌套 if 构造如何根据多个参数的求值来执行不同任务，非常有用。

## 提示

代码中的嵌套制表符（空格）是可选的，但它们对嵌套 if 构造的可读性有重大贡献。IDE 和代码编辑器会自动帮助缩进代码。

请注意，if...else 构造也可以组合在一起。清单 6.4 是一个程序，它要求用户输入星期几，然后使用分组的 if...else 构造告诉用户那一天是以什么命名的。

## 输入

## 清单 6.4 使用分组的 if...else 构造

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     enum DaysOfWeek
6:     {
7:         Sunday = 0,
8:         Monday,
9:         Tuesday,
10:        Wednesday,
11:        Thursday,
12:        Friday,
13:        Saturday
14:     };
15:
16:     cout << "Find what days of the week are named after!" << endl;
17:     cout << "Enter a number for a day (Sunday = 0): ";
18:
19:     int dayInput = Sunday; // Initialize to Sunday
20:     cin >> dayInput;
21:
22:     if (dayInput == Sunday)
23:         cout << "Sunday was named after the Sun" << endl;
24:     else if (dayInput == Monday)
25:         cout << "Monday was named after the Moon" << endl;
26:     else if (dayInput == Tuesday)
27:         cout << "Tuesday was named after Mars" << endl;
28:     else if (dayInput == Wednesday)
29:         cout << "Wednesday was named after Mercury" << endl;
30:     else if (dayInput == Thursday)
31:         cout << "Thursday was named after Jupiter" << endl;
32:     else if (dayInput == Friday)
33:         cout << "Friday was named after Venus" << endl;
34:     else if (dayInput == Saturday)
35:         cout << "Saturday was named after Saturn" << endl;
36:     else
37:         cout << "Wrong input, execute again" << endl;
38:     return 0;
39: }
```

## 输出

第一次运行：

Find what days of the week are named after!

Enter a number for a day (Sunday = 0): 5

Friday was named after Venus

下一次运行：

Find what days of the week are named after!
Enter a number for a day (Sunday = 0): 9
Wrong input, execute again

## 分析

请注意第 22 至 37 行中使用的 if-else-if 构造，用于检查用户输入并生成相应的输出。第二次运行的输出表明，当用户输入超出预期范围 0-6 的数字且不属于任何星期几时，程序能够告知用户。这种构造的优点是它非常适合验证互斥条件（例如，星期一永远不可能是星期二，无效输入不可能是星期几）。在这个程序中还有另一个值得注意的地方，即在第 5 行声明并在整个 if 语句中使用的枚举 DaysOfWeek。你可以简单地将用户输入与整数值（例如星期天的 0）进行比较。但是，使用枚举值 Sunday 使代码更具可读性。

## 使用 switch-case 进行条件处理

switch-case 构造允许你将特定表达式与一系列可能的常量进行比较，并可能针对这些不同的值执行不同操作。你在这样的构造中会遇到的新 C++ 关键字是 switch、case、default 和 break。

以下是 switch-case 构造的语法：

```
switch(expression)
{
case LabelA:
DoSomething;
break;
case LabelB:
DoSomethingElse;
break;
// And so on...
default:
DoStuffWhenExpressionIsNotHandledAbove;
break;
}
```

代码求值表达式，并检查其后的每个 case 标签是否相等。每个 case 标签都必须是常量。然后程序执行该标签后的代码。当表达式不等于 LabelA 时，程序会检查 LabelB。如果检查结果为 true，程序执行 DoSomethingElse。此检查会持续进行，直到程序遇到 break。这是我们第一次使用关键字 break。break 会导致执行退出代码块。break 不是强制性的；但是，如果没有 `break`，执行将继续检查下一个标签，依此类推，在这种情况下你希望避免这种情况。`default` 也是可选的，当表达式不等于 `switch-case` 构造中的任何标签时，它会被执行。

## 提示

switch-case 构造非常适合与枚举值一起使用。关键字 enum 在第 3 课“使用变量、声明常量”中介绍过。

清单 6.5 是清单 6.4 中程序的 switch-case 等价版本，该程序告诉用户星期几是以什么命名的，并且也使用枚举常量。

## 输入

## 清单 6.5 使用 `switch-case`、`break` 和 `default` 告诉用户星期几是以什么命名的

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     enum DaysOfWeek
6:     {
7:         Sunday = 0,
8:         Monday,
9:         Tuesday,
10:        Wednesday,
11:        Thursday,
12:        Friday,
13:        Saturday
14:     };
15:
16:     cout << "Find what days of the week are named after!" << endl;
17:     cout << "Enter a number for a day (Sunday = 0) : ";
18:
19:     int dayInput = Sunday; // Initialize to Sunday
20:     cin >> dayInput;
21:
22:     switch(dayInput)
23:     {
24:         case Sunday:
25:             cout << "Sunday was named after the Sun" << endl;
26:         break;
27:
28:         case Monday:
29:             cout << "Monday was named after the Moon" << endl;
30:             break;
31:
32:         case Tuesday:
33:             cout << "Tuesday was named after Mars" << endl;
34:             break;
35:
36:         case Wednesday:
37:             cout << "Wednesday was named after Mercury" << endl;
38:             break;
39:
40:         case Thursday:
41:             cout << "Thursday was named after Jupiter" << endl;
42:             break;
43:
44:         case Friday:
45:             cout << "Friday was named after Venus" << endl;
46:             break;
47:
48:         case Saturday:
49:             cout << "Saturday was named after Saturn" << endl;
50:             break;
51:
52:         default:
53:             cout << "Wrong input, execute again" << endl;
54:             break;
55:     }
56:
57:     return 0;
58: }
```

## 输出

第一次运行：
Find what days of the week are named after!
Enter a number for a day (Sunday = 0): 5
Friday was named after Venus

下一次运行：
Find what days of the week are named after!
Enter a number for a day (Sunday = 0): 9



错误的输入，请重新执行

## 分析

第 22 到 55 行包含 `switch-case` 结构，它根据用户输入的 `dayInput` 中的整数生成不同的输出。当用户输入数字 5 时，应用程序会将计算结果为 5 的 `switch` 表达式 `dayInput` 与前四个标签（即枚举值 `Sunday`（值为 0）到 `Thursday`（值为 4））进行比较，由于它们都不等于 5，因此跳过它们下方的代码。它到达标签 `Friday`，其中计算结果为 5 的表达式等于枚举常量 `Friday`。因此，它执行 `Friday` 下方的代码，直到在第 46 行遇到 `break` 并退出 `switch` 结构。在第二次运行中，当输入无效值时，执行到达 `default` 并运行其下方的代码，显示要求用户重新执行的消息。

该程序使用 `switch-case`，产生的输出与使用 `if-else-if` 结构的清单 6.4 完全相同。然而，`switch-case` 版本看起来更有条理，可能更适合你想要做的不仅仅是向屏幕写一行的情况。

## 提示

使用带有大括号 { .... } 的语句块来包含在 case 下需要执行的多个语句。

## 使用 ?: 运算符进行条件执行

C++ 有一个名为条件运算符的有趣且强大的运算符，它类似于紧凑的 `if-else` 结构。

条件运算符也称为三元运算符，因为它接受三个操作数：

```
(conditional expression evaluated to bool) ? expression1 if true : expression2 if false
```

可以使用此类运算符紧凑地计算两个给定数值中的较大值，如下所示：

```
int max = (num1 > num2) ? num1 : num2; // max contains greater of num1 and
```

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_147_1.png)

清单 6.6 演示了使用 ?: 运算符进行条件处理。

### 输入

## 清单 6.6 使用条件运算符 (?:) 查找两个数中的最大值

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5: cout << "Enter two numbers" << endl;
6: int num1 = 0, num2 = 0;
7: cin >> num1;
8: cin >> num2;
9:
10: // using the ternary operator ?:
11:
12: int max = (num1 > num2)? num1 : num2;
13:
14: cout << "The greater of " << num1 << " and " \
15:<< num2 << " is: " << max << endl;
16:
17: return 0;
}
```

### 输出

请输入两个数字
365
-1
365 和 -1 中的较大值是: 365

### 分析

第 11 行包含感兴趣的语句。它是一条紧凑的语句，用于判断输入的两个数中哪个较大。此行也可以使用 if-else 编写，如下所示：

```
int max;
if (num1 > num2)
    max = num1;
else
    max = num2;
```

可以看出，在此示例中使用条件运算符可以节省几行代码。然而，节省代码行不应是首要任务。有些程序员偏爱条件运算符，有些则不喜欢。以易于理解的方式编写条件运算符非常重要。

| 做 | 不要 |
|---|---|
| 在 switch 表达式中使用枚举值以使代码可读。<br>记住处理 default，除非这样做被认为完全不必要。<br>检查是否不小心忘记在每个 case 语句中插入 break。 | 不要添加两个相同标签的 case，因为这没有意义且无法编译。<br>不要通过包含不带 break 的 case 并依赖顺序来使 case 语句复杂化。如果以后在未充分关注顺序的情况下移动 case 语句，这样做会破坏功能。<br>使用条件运算符 (?:) 时，不要使用复杂的条件或表达式。 |

## 提示

C++17 引入了使用 `if constexpr` 的条件编译特性。
这是一个高级特性，它让编译器验证条件表达式。在条件 `if constexpr...else` 语句中不予执行的代码部分随后会被编译器忽略，不会进入可执行文件。在使用模板类时，此优化很有帮助。模板将在第 14 课“宏和模板简介”中详细介绍。

## 在循环中执行代码

到目前为止，你已经了解了如何让程序在某些变量包含不同值时表现不同；例如，在清单 6.1 中，当用户按下 p 时你进行乘法运算，否则进行加法运算。但是，如果用户不希望程序就这样结束呢？如果用户想要执行另一次加法或乘法运算——或者再执行五次呢？在这种情况下，你需要重复执行现有代码。

这时你就需要编写循环了。

## 使用 goto 的简单循环

顾名思义，goto 指示执行从代码中特定的标记点继续。你可以使用它向后跳转并重新执行某些语句。

goto 语句的语法是

```cpp
SomeFunction()
{
    Start: // Called a label
    CodeThatRepeats;
    goto Start;
}
```

你声明一个名为 Start 的标签，并使用 goto 从此点重复执行，如清单 6.7 所示。除非在某些条件下可以求值为 false 的条件下调用 goto，或者重复的代码包含在某些条件下执行的 return 语句，否则 goto 命令和标签之间的代码片段将无限重复，阻止程序结束。

### 输入

## 清单 6.7 使用 goto 询问用户是否重复计算

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   Start:
6:     int num1 = 0, num2 = 0;
7:
8:     cout << "Enter two integers: " << endl;
9:     cin >> num1;
10:    cin >> num2;
11:
12:    cout << num1 << " x " << num2 << " = " << num1 * num2 << endl;
13:    cout << num1 << " + " << num2 << " = " << num1 + num2 << endl;
14:
15:     cout << "Do you wish to perform another operation (y/n)?" << endl;
16:     char repeat = 'y';
17:     cin >> repeat;
18:
19:     if (repeat == 'y')
20:         goto Start;
21:
22:     cout << "Goodbye!" << endl;
23:
24:     return 0;
25: }
```

### 输出

请输入两个整数：
56
25
56 x 25 = 1400
56 + 25 = 81
你希望执行另一次操作吗 (y/n)？
Y
请输入两个整数：
95
-47
95 x -47 = -4465
95 + -47 = 48
你希望执行另一次操作吗 (y/n)？
n
再见！

### 分析

请注意，清单 6.7 和清单 6.1 的主要区别在于，清单 6.1 需要运行两次（即两次独立执行）才能让用户输入一组新数字并查看加法和乘法的结果。清单 6.7 在一个执行周期内通过询问用户是否希望执行另一次操作来实现这一点。实际实现此重复的代码在第 20 行，如果用户输入字符 `y` 表示是，则会调用 `goto`。第 20 行执行 `goto` 会导致程序跳转到第 5 行声明的标签 `Start`，这实际上会重新运行程序代码。

### 注意

> 使用 `goto` 不是编程循环的推荐方式，因为滥用 `goto` 可能导致不可预测的代码流程，执行可能会从一行跳到另一行，没有特定的顺序或序列——在某些情况下，变量也会处于不可预测的状态。

使用 `goto` 编程的糟糕情况会导致所谓的 *意大利面条代码*。你可以通过使用 `while`、`do...while` 和 `for` 循环来避免 `goto`，这些循环将在后面的页面中解释。

教授你 `goto` 的唯一原因是让你理解使用它的代码。

## while 循环

C++ 关键字 `while` 可以帮助你完成清单 6.7 中 `goto` 所做的事情，但方式更规范。其用法语法是

```cpp
while(condition)
{
 // Expression evaluates to true
 StatementBlock;
}
```

只要 `expression` 的求值结果为 `true`，语句块就会重复执行。因此，以这样的方式编码很重要，即存在表达式求值结果为 `false` 的情况；否则，`while` 循环将永远不会结束。

清单 6.8 与清单 6.7 等效，但在重复计算周期时使用 `while` 而不是 `goto`。

### 输入

## 清单 6.8 使用 while 循环帮助用户重新运行计算

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   char userSelection = 'm'; // initial value
6:
7:   while (userSelection != 'x')
8:   {
9:     cout << "Enter the two integers: " << endl;
10:    int num1 = 0, num2 = 0;
11:    cin >> num1;
12:    cin >> num2;
13:
14:    cout << num1 << " x " << num2 << " = " << num1 * num2 << endl;
15:    cout << num1 << " + " << num2 << " = " << num1 + num2 << endl;
16:
17:    cout << "Press x to exit(x) or any other key to recalculate" <<
```





```cpp
18:             cin >> userSelection;
19:         }
20:
21:         cout << "Goodbye!" << endl;
22:
23:         return 0;
24:     }
```

### 输出

Enter the two integers:
56
25
56 x 25 = 1400
56 + 25 = 81
Press x to exit(x) or any other key to recalculate
r
Enter the two integers:
365
-5
365 x -5 = -1825
365 + -5 = 360
Press x to exit(x) or any other key to recalculate
x
Goodbye!

### 分析

第 7 到 19 行的 while 循环包含了本程序中大部分的逻辑。请注意 while 如何检查表达式 (userSelection != 'x')，并且仅在该表达式求值为 true 时才继续执行。为了实现首次运行，你在第 5 行将 char 变量 userSelection 初始化为 'm'。这个值可以是除 'x' 以外的任意值（否则，条件在第一次循环时就会失败，应用程序将在用户做任何有意义的操作之前退出）。首次运行非常简单，但程序在第 17 行会询问用户是否希望执行另一组计算。第 18 行包含用户的输入，也是修改 while 求值的表达式的地方，这使得程序有机会继续或终止。当第一次循环完成后，执行返回到第 7 行 while 语句中的表达式求值，如果用户没有按 x，则重复执行。当用户在循环结束时按下 x，第 7 行对表达式的下一次求值将结果为 false，执行退出 while 循环，最终在显示一条告别语句后结束应用程序。

### 注释

> 循环也称为迭代。涉及 while 的语句，

## do...while 循环

存在某些情况（如清单 6.8 中所示），你需要确保某段代码在循环中重复执行，并且至少执行一次。这时 do...while 循环就很有用了。

do...while 循环的语法是

```
do
{
    StatementBlock; // executed at least once
} while(condition); // ends loop when condition evaluates to false
```

请注意，包含 while(condition) 的行以分号结尾。这与之前的 while 循环不同，在之前的循环中，while 后面的分号会有效地在同一行终止循环，从而导致一个空语句。

清单 6.9 演示了 do...while 循环如何帮助至少执行一次语句。

### 输入

### 清单 6.9 使用 do...while 重复执行代码块

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     char userSelection = 'x'; // initial value
6:     do
7:     {
8:         cout << "Enter the two integers: " << endl;
9:         int num1 = 0, num2 = 0;
10:        cin >> num1;
11:        cin >> num2;
12:
13:        cout << num1 << " x " << num2 << " = " << num1 * num2 << endl;
14:        cout << num1 << " + " << num2 << " = " << num1 + num2 << endl;
15:
16:        cout << "Press x to exit(x) or any other key to recalculate" << endl;
17:        cin >> userSelection;
18:    } while (userSelection != 'x');
19:
20:    cout << "Goodbye!" << endl;
21:
22: return 0;
23: }
```

### 输出

Enter the two integers:
654
-25
654 x -25 = -16350
654 + -25 = 629
Press x to exit(x) or any other key to recalculate
m
Enter the two integers:
909
101
909 x 101 = 91809
909 + 101 = 1010
Press x to exit(x) or any other key to recalculate
x
Goodbye!

### 分析

本程序的行为和输出与清单 6.8 相似。实际上，唯一的区别是第 6 行的 do 关键字和第 18 行的 while 用法。代码按顺序逐行执行，直到到达第 18 行的 while。此时 while 会对表达式 (userSelection != "x") 求值。当表达式求值为 true 时（即用户没有按字符 x 退出），循环执行重复。当表达式求值为 false 时（即用户按下 x），执行退出循环，继续显示告别语句并结束应用程序。

## for 循环

for 语句是一个相对复杂的循环，因为它允许执行一次的初始化语句（通常用于初始化计数器）。它会检查退出条件（通常使用此计数器），并在每次循环结束时执行一个操作（通常是递增或修改此计数器）。

for 循环的语法是

```
for (initial expression executed only once;
 exit condition executed at the beginning of every loop;
 loop expression executed at the end of every loop)
{
 DoSomething;
}
```

`for` 循环是一项功能，它使程序员能够定义一个带有初始值的计数器变量，在每次循环开始时将该值与退出条件进行比较，并在每次循环结束时更改变量的值。

清单 6.10 演示了使用 `for` 循环访问数组元素的有效方法。

### 输入

### 清单 6.10 使用 `for` 循环在静态数组中输入元素并显示数组内容

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:    const int ARRAY_LENGTH = 5;
6:    int myNums[ARRAY_LENGTH] = {0};
7:
8:    cout << "Populate array of " << ARRAY_LENGTH << " integers" << endl;
9:    for (int counter = 0; counter < ARRAY_LENGTH; ++counter)
10:   {
11:      cout << "Enter an integer for element " << counter << ": ";
12:      cin >> myNums[counter];
13:   }
14:
15:   cout << "Displaying contents of the array: " << endl;
16:
17:   for (int counter = 0; counter < ARRAY_LENGTH; ++counter)
18:      cout << "Element " << counter << " = " << myNums[counter] << endl;
19:   return 0;
20: }
```

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_156_0.png)

### 输出

Populate array of 5 integers
Enter an integer for element 0: 365
Enter an integer for element 1: 31
Enter an integer for element 2: 24
Enter an integer for element 3: -59
Enter an integer for element 4: 65536
Displaying contents of the array:
Element 0 = 365
Element 1 = 31
Element 2 = 24
Element 3 = -59
Element 4 = 65536

### 分析

清单 6.10 中有两个 `for` 循环——分别在第 10 行和第 18 行。第一个用于向整数数组中输入元素，另一个用于处理显示。这两个 `for` 循环的语法相同。两者都声明了一个索引变量 `counter` 来访问数组中的元素。该变量在每次循环结束时递增；因此，它有助于在下一次循环运行中访问下一个元素。`for` 循环中的中间表达式是退出条件。它检查 `counter`（在每次循环结束时递增）是否通过与 `ARRAY_LENGTH` 比较仍在数组的边界内。这样，还可以确保 `for` 循环永远不会超过数组的长度。

### 注释

> 诸如清单 6.10 中的 `counter` 这样的变量，用于帮助访问数组等集合中的元素，也称为 **迭代器**。

> 在 `for` 构造中声明的迭代器的作用域仅限于 `for` 循环。因此，在清单 6.10 的第二个 `for` 循环中，从编译器的角度来看，这个重新声明的变量实际上是一个新变量。

使用初始化、条件表达式以及每次循环结束时要计算的表达式是可选的。可以有一个 `for` 循环，其中缺少一些或全部这些部分，如清单 6.11 所示。

### 输入

### 清单 6.11 使用不带循环表达式的 `for` 循环根据用户请求重复计算

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     // without loop expression (third expression missing)
6:     for(char userSelection = 'm'; (userSelection != 'x');)
7:     {
8:         cout << "Enter the two integers: " << endl;
9:         int num1 = 0, num2 = 0;
10:        cin >> num1;
11:        cin >> num2;
12:
13:             cout << num1 << " x " << num2 << " = " << num1 * num2 << endl;
14:             cout << num1 << " + " << num2 << " = " << num1 + num2 << endl;
15:
16:             cout << "Press x to exit or any other key to recalculate" << endl;
17:             cin >> userSelection;
18:         }
19:
20:         cout << "Goodbye!" << endl;
21:
22:         return 0;
23:     }
```

### 输出

Enter the two integers:
56
25
56 x 25 = 1400
56 + 25 = 81
Press x to exit or any other key to recalculate
m
Enter the two integers:
789
-36
789 x -36 = -28404
789 + -36 = 753
Press x to exit or any other key to recalculate
x
Goodbye!

### 分析

本程序与使用 while 循环的清单 6.8 相同，只是在第 6 行使用了 for 构造。这个 for 循环有趣的地方在于，它只包含初始化表达式和条件表达式；它忽略了在每次循环结束时更改变量的选项。

### 注释

你可以在 for 循环中，在仅执行一次的第一个初始化表达式内初始化多个变量。清单 6.11 中带有多个初始化的 for 循环如下所示：

```
for (int counter1 = 0, counter2 = 5; // initialize
```




counter1 < ARRAY_LENGTH; // check
++counter1, --counter2) // increment, decrement

注意新增的 counter2，它初始化为 5。有趣的是，在循环表达式中也可以对其进行递减——每次循环一次。

## 基于范围的 for 循环

C++11 引入了一种新的 for 循环变体，使得对值范围（例如数组中包含的值）进行操作在编码和阅读上都更简单。

基于范围的 for 循环的语法也使用相同的关键字 for：

```
for (VarType varName : sequence)
{
    // Use varName that contains an element from sequence
}
```

例如，给定一个整数数组 someNums，你可以使用基于范围的 for 来读取数组中包含的元素，如下所示：

```
int someNums[] = { 1, 101, -1, 40, 2040 };
for (int aNum : someNums) // range based for
    cout << "The array elements are " << aNum << endl;
```

### 提示

你可以通过使用关键字 auto 的自动变量类型推导特性，进一步简化此 for 语句，以编写一个适用于任何类型元素数组的通用 for 循环：

```
for (auto anElement : elements) // range based for
    cout << "Array elements are " << anElement << endl;
```

清单 6.12 演示了在不同类型的范围上使用基于范围的 for。

### 输入

## 清单 6.12 在数组和 std::string 上使用基于范围的 for 循环

```
0: #include<iostream>
1: #include <string>
2: using namespace std;
3:
int main()
{
   int someNums[] = { 1, 101, -1, 40, 2040 };
   for (const int aNum : someNums)
      cout << aNum << ' ';
   cout << endl;
   for (auto anElement : { 5, 222, 110, -45, 2017 })
      cout << anElement << ' ';
   cout << endl;
   char charArray[] = { 'h', 'e', 'l', 'l', 'o' };
   for (auto aChar : charArray)
      cout << aChar << ' ';
   cout << endl;
   double moreNums[] = { 3.14, -1.3, 22, 10101 };
   for (auto anElement : moreNums)
      cout << anElement << ' ';
   cout << endl;
   string sayHello( "Hello World!" );
   for (auto anElement : sayHello)
      cout << anElement << ' ';
   cout << endl;
   return 0;
}
```

### 输出

1 101 -1 40 2040
5 222 110 -45 2017
hello
3.14 -1.3 22 10101
Hello World!

### 分析

此清单在第 8、12、17、22 和 27 行包含多个基于范围的 for 的实现。每个实例都使用循环在屏幕上显示范围的内容，一次显示一个元素。有趣的是，虽然范围的性质从第 8 行的整数数组 someNums 变为第 12 行的未指定范围，再到第 17 行的字符数组 (charArray)，甚至是第 27 行的 std::string，但基于范围的 for 循环的语法保持一致。

这种实现的简单性使得基于范围的 `for` 成为 C++ 在过去十年中引入的更受欢迎的特性之一。

## 使用 `continue` 和 `break` 修改循环行为

在少数情况下——尤其是在处理许多参数和多种条件的复杂循环中——你无法高效地编程循环条件，并且需要在循环内部修改程序行为。在这种情况下，`continue` 和 `break` 可以帮助你。

`continue` 允许你从循环顶部恢复执行。块中 `continue` 之后的代码将被跳过。因此，`continue` 在 `while`、`do...while` 或 `for` 循环中的效果是，它会导致重新求值循环条件，如果条件求值为 `true`，则重新进入循环块。

> **注意**
>
> 在 `for` 循环中使用 `continue` 时，循环表达式（`for` 语句中通常用于递增计数器的第三个表达式）会在条件重新求值之前求值。

另一方面，`break` 退出循环块，从而在调用时结束循环。

> **警告**
>
> 通常程序员期望循环条件满足时循环中的所有代码都会执行。`continue` 和 `break` 会修改此行为，并可能导致非直观的代码。因此，应谨慎使用 `continue` 和 `break`。

## 永不结束的循环：无限循环

请记住，`while`、`do...while` 和 `for` 循环都有一个条件表达式，当条件求值为 `false` 时会导致循环终止。如果你编程一个始终求值为 `true` 的条件，循环将永不结束。

无限 `while` 循环如下所示：

```
while(true) // while expression fixed to true
{
    DoSomethingRepeatedly;
}
```

无限 `do...while` 循环如下：

```
do
{
    DoSomethingRepeatedly;
} while(true); // do...while expression never evaluates to false
```

无限 `for` 循环可以按以下方式编程：

```
for (;;) // no condition supplied = unending for
{
    DoSomethingRepeatedly;
}
```

虽然这可能看起来很奇怪，但此类循环确实有其用途。想象一个操作系统，它需要不断检查你是否已将 USB 闪存盘等设备连接到 USB 端口。只要操作系统在运行，此活动就不应停止。此类情况证明使用永不结束的循环是合理的。此类循环也称为无限循环，因为它们会永远执行，直到永恒。

## 控制无限循环

如果要结束一个 `infinite loop`（例如前面示例中的操作系统需要关闭），可以通过插入一个 `break`（通常用于 `if(condition)` 块中）来实现。

以下是使用 `break` 退出无限 `while` 的示例：

```
while(true) // while condition fixed to true
{
    DoSomethingRepeatedly;
    if(condition)
        break; // exit loop when expression evaluates to true
}
```

### 在无限 `do...while` 内部使用 break：

```
do
{
    DoSomethingRepeatedly;
    if(condition)
        break; // exit loop when expression evaluates to true
} while(true);
```

### 在无限 `for` 循环内部使用 break：

```
for (;;) // no condition supplied i.e. unending for loop
{
    DoSomethingRepeatedly;
    if(condition)
        break; // exit loop when expression evaluates to true
}
```

清单 6.13 展示了如何使用 continue 和 break 编程无限循环以控制退出条件。

### 输入

## 清单 6.13 使用 continue 重新启动和使用 break 退出无限 for 循环

```
0: #include <iostream>
1: using namespace std;
2: 
3: int main()
4: {
5:     for(;;) // an infinite loop
6:     {
7:         cout << "Enter two integers: " << endl;
8:         int num1 = 0, num2 = 0;
9:         cin >> num1;
10:        cin >> num2;
11: 
12:        cout << "Do you wish to correct the numbers? (y/n): ";
13:        char changeNumbers = '\0';
14:        cin >> changeNumbers;
15: 
16:        if (changeNumbers == 'y')
17:            continue; // restart the loop!
18: 
19:        cout << num1 << " x " << num2 << " = " << num1 * num2 << endl;
20:        cout << num1 << " + " << num2 << " = " << num1 + num2 << endl;
21: 
22:        cout << "Press x to exit or any other key to recalculate" << endl;
23:        char userSelection = '\0';
24:        cin >> userSelection;
25: 
26:        if (userSelection == 'x')
27:            break; // exit the infinite loop
28:     }
29: 
30:     cout << "Goodbye!" << endl;
31: 
32:     return 0;
33: }
```

### 输出

Enter two integers:
560
25
Do you wish to correct the numbers? (y/n): y
Enter two integers:
56
25
Do you wish to correct the numbers? (y/n): n
56 x 25 = 1400
56 + 25 = 81
Press x to exit or any other key to recalculate
r
Enter two integers:
95
-1
Do you wish to correct the numbers? (y/n): n
95 x -1 = -95
95 + -1 = 94
Press x to exit or any other key to recalculate
x
Goodbye!

### 分析

第 5 行的 for 循环与清单 6.11 中的循环不同，因为这是一个无限 for 循环，不包含在每次循环迭代时求值的条件表达式。换句话说，如果不执行 break 语句，此循环（因此此应用程序）永远不会退出。请注意输出，它与迄今为止看到的其他输出不同，因为它允许用户在程序继续计算和乘法之前更正输入。此逻辑使用 continue 实现，前提是在第 16 和 17 行求值某个条件。当用户在被问及是否要更正数字时按下字符 y，第 16 行的条件求值为 true，从而执行以下 continue。遇到 continue 时，执行跳转到循环顶部，程序会再次询问用户是否要输入两个整数。同样，在循环结束时，当用户被问及是否要退出时，其输入在第 26 行与 'x' 进行检查，如果用户按下了 x，则执行以下 break，结束无限循环。

> **注意**
>
> 清单 6.13 使用空的 `for(;;)` 语句来创建无限循环。
> 你可以将其替换为 `while(true)` 或 `do...while(true);`，以使用不同的循环类型生成相同的输出。




| DO | DON'T |
| :--- | :--- |
| DO 当循环中的逻辑需要至少执行一次时使用 `do...while`。 | DON'T 使用 `goto`。 |
| DO 使用带有明确定义的条件表达式的 `while`、`do...while` 或 `for` 循环。 | DON'T 滥用 `continue` 和 `break`。 |
| DO 缩进循环内语句块中的代码以提高可读性。 | DON'T 除非绝对必要，否则不要编写使用 `break` 终止的无限循环。 |

## 编程嵌套循环

正如你在本课开头看到嵌套 `if` 语句一样，你通常需要将一个循环嵌套在另一个循环下。想象两个整数数组。如果你想查找 `array1` 中每个数与 `array2` 中每个数的倍数，你可以使用嵌套循环来简化编程。第一个循环遍历 `array1`，第二个循环在第一个循环下遍历 `array2`。清单 6.14 演示了嵌套循环的使用。

### 输入

### 清单 6.14 使用嵌套循环将一个数组中的每个元素与另一个数组中的每个元素相乘

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   const int ARRAY1_LEN = 3;
6:   const int ARRAY2_LEN = 2;
7:
8:   int myNums1[ARRAY1_LEN] = {35, -3, 0};
9:   int myNums2[ARRAY2_LEN] = {20, -1};
10:
11:   cout << "Multiplying each int in myNums1 by each in myNums2: " << endl;
12:
13:   for(int index1 = 0; index1 < ARRAY1_LEN; ++index1)
14:     for(int index2 = 0; index2 < ARRAY2_LEN; ++index2)
15:       cout << myNums1[index1] << " x " << myNums2[index2] <<
16:           << " = " << myNums1[index1] * myNums2[index2] << endl;
17:
18:   return 0;
19: }
```

### 输出

将 myNums1 中的每个 int 与 myNums2 中的每个 int 相乘：
35 x 20 = 700
35 x -1 = -35
-3 x 20 = -60
-3 x -1 = 3
0 x 20 = 0
0 x -1 = 0

### 分析

所涉及的嵌套 for 循环位于第 13 行和第 14 行。第一个 for 循环遍历数组 myNums1，而第二个 for 循环遍历另一个数组 myNums2。第一个 for 循环在每次迭代中执行第二个 for 循环。第二个 for 循环遍历 myNums2 中的所有元素，并在每次迭代中将该元素与上面第一个循环中通过 index1 索引的元素相乘。因此，对于 myNums1 中的每个元素，第二个循环遍历 myNums2 中的所有元素，导致 myNums1 中偏移量为 0 的第一个元素与 myNums2 中的所有元素相乘。然后，myNums1 中的第二个元素与 myNums2 中的所有元素相乘。最后，myNums1 中的第三个元素与 myNums2 中的所有元素相乘。

## 使用嵌套循环遍历多维数组

在第 4 课中，你学习了多维数组。在清单 4.3 中，你访问了三行三列二维数组中的元素。你在那里所做的是单独访问数组中的每个元素，每行一个元素。没有自动化，如果你想让数组更大，你需要编写更多代码——并且还要更改数组的维度来访问其元素。但是，使用循环可以改变这一切，如清单 6.15 所示。

### 输入

### 清单 6.15 使用嵌套循环遍历整数二维数组中的元素

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:    const int NUM_ROWS = 3;
6:    const int NUM_COLUMNS = 4;
7:
8:    // 2D array of integers
9:    int MyInts[NUM_ROWS][NUM_COLUMNS] = { {34, -1, 879, 22},
10:                  {24, 365, -101, -1},
11:                  {-20, 40, 90, 97} };
12:
13:    // iterate rows, each array of int
14:    for (int row = 0; row < NUM_ROWS; ++row)
15:    {
16:       // iterate integers in each row (columns)
17:       for (int column = 0; column < NUM_COLUMNS; ++column)
18:       {
19:          cout << "Integer[" << row << "][" << column <<
20:                      << "] = " << MyInts[row][column] << endl;
21:       }
22:    }
23:
24:    return 0;
25: }
```

### 输出

Integer[0][0] = 34
Integer[0][1] = -1
Integer[0][2] = 879
Integer[0][3] = 22
Integer[1][0] = 24
Integer[1][1] = 365
Integer[1][2] = -101
Integer[1][3] = -1
Integer[2][0] = -20
Integer[2][1] = 40
Integer[2][2] = 90
Integer[2][3] = 97

### 分析

第 14 行到第 22 行包含两个 `for` 循环，你使用它们来访问和遍历整数二维数组。二维数组实际上是一个整数数组的数组。请注意，第一个 `for` 循环访问行（每行都是一个整数数组），而第二个循环访问该数组中的每个元素——即访问其中的列。

### 注意

> 清单 6.15 使用大括号来括起嵌套 `for` 仅为了提高可读性。这个嵌套循环即使没有大括号也能正常工作，因为循环语句只是一条要执行的单语句（而不是需要使用括号的复合语句）。

## 使用嵌套循环计算斐波那契数

著名的斐波那契数列是一组以 0 和 1 开头的数字，其中数列中的每个后续数字都是前两个数字之和。因此，斐波那契数列以类似这样的序列开头：

0, 1, 1, 2, 3, 5, 8，等等

清单 6.16 演示了如何创建一个包含你想要的任意数量数字的斐波那契序列（但受限于保存最终数字的整数的数据承载能力）。

### 输入

### 清单 6.16 使用嵌套循环计算斐波那契序列

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   const int numsToCalculate = 5;
6:   cout << "This program will calculate " << numsToCalculate \
7:     << " Fibonacci Numbers at a time" << endl;
8:
9:   int num1 = 0, num2 = 1;
10: char wantMore = '\0';
11: cout << num1 << " " << num2 << " ";
12:
13: do
14: {
15:   for (int counter = 0; counter < numsToCalculate; ++counter)
16:   {
17:     cout << num1 + num2 << " ";
18:             int num2Temp = num2;
19:             num2 = num1 + num2;
20:             num1 = num2Temp;
21:         }
22:
23:         cout << endl << "Do you want more numbers (y/n)? ";
24:         cin >> wantMore;
25:     }while (wantMore == 'y');
26:
27:     cout << "Goodbye!" << endl;
28:
29:     return 0;
30:
31: }
```

### 输出

本程序每次计算 5 个斐波那契数

```
0 1 1 2 3 5 8
Do you want more numbers (y/n)? y
13 21 34 55 89
Do you want more numbers (y/n)? y
144 233 377 610 987
Do you want more numbers (y/n)? y
1597 2584 4181 6765 10946
Do you want more numbers (y/n)? n
Goodbye!
```

### 分析

第 13 行的外层 do...while 基本上是查询循环，如果用户想查看更多数字，它就会重复。第 15 行的内层 for 循环负责计算下一个斐波那契数，并一次显示五个数字。在第 19 行，你将 num2 中的值保存在临时变量 num2Temp 中，以便在第 21 行重复使用。请注意，如果你不存储这个临时变量，你就会在第 20 行将修改后的值直接赋给 num1，这不是你想要的。当用户按 y 以获取更多数字时，do...while 循环再次执行，从而执行生成五个更多斐波那契数的嵌套 for 循环。

## 总结

本课教你如何编写创建替代执行路径并使代码块在循环中重复的条件语句。你学习了 if...else 结构以及如何使用 switch-case 语句来处理变量包含不同值时的不同情况。

在学习循环时，你了解了如何使用 `while`、`do...while` 和 `for` 结构。你学习了如何使循环无限迭代以创建无限循环，以及如何使用 `continue` 和 `break` 来更好地控制它们。最后但同样重要的是，你了解了 `goto`——但由于其能够创建无法理解的代码，你被警告不要使用它。

## 问答

Q. 如果我在 `switch-case` 语句中省略 `break` 会发生什么？

A. `break` 语句使程序执行退出 `switch` 结构。如果没有它，执行将继续评估以下 `case` 语句。

Q. 如何退出无限循环？

A. 使用 `break` 退出循环。或者，使用 `return` 退出函数模块。

Q. 我的 `while` 循环如下：`while(Integer)`。当 `Integer` 的值为 -1 时，`while` 循环会执行吗？

A. 理想情况下，`while` 表达式应计算为布尔值 `true` 或 `false`，其中 `false` 为 `0`。不计算为 `0` 的条件被视为计算为 `true`。因为 `-1` 不是 `0`，所以 `while` 条件计算为 `true`，循环会执行。如果你希望循环仅对正数执行，可以使用表达式 `while(Integer>0)`。此规则适用于所有条件语句和循环。

Q. 是否存在等效于 `for(;;)` 的空 `while` 循环？

A. 没有，`while` 始终需要一个伴随的条件表达式。

Q. 我通过复制粘贴将 `do...while(exp);` 更改为 `while(exp);`。我应该预料到任何问题吗？

A. 是的，大问题！`while(exp);` 已经是一个有效但空的 `while` 循环，因为 `while` 后面跟着空语句（分号），即使其后跟着一个语句块。相关语句块只执行一次——但在循环之外。复制粘贴代码时请务必小心。

## 研讨会

研讨会提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你有机会使用所学知识。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保你理解答案后再继续下一课。

## 测验

1. 为什么要费心在语句块、嵌套 `if` 和嵌套循环中缩进代码，即使不缩进也能编译？
2. 你可以使用 `goto` 实现快速修复。为什么要避免使用它？
3. 可以编写一个计数器递减的 `for` 循环吗？它长什么样？





4. 以下循环有什么问题？

```
for (int counter=0; counter==10; ++counter)
cout << counter << " ";
```

## 练习

- 1. 编写一个 for 循环，以逆序访问数组中的元素。

- 2. 编写一个嵌套循环，与清单 6.14 等效，用于将两个数组中的元素相加，但顺序相反。

- 3. 编写一个与清单 6.16 类似的程序，显示斐波那契数，但询问用户想要计算多少个数。

- 4. 编写一个 switch-case 结构，用于判断颜色是否在彩虹中。使用枚举常量。

- 5. Bug 猎手：这段代码有什么问题？

```
for (int counter=0; counter==10; ++counter)
cout << counter << " ";
```

- 6. Bug 猎手：这段代码有什么问题？

```
int loopCounter = 0;
while(loopCounter <= 5);
{
    cout << loopCounter << " ";
    loopCounter++;
}
```

- 7. Bug 猎手：这段代码有什么问题？

```
cout << "Enter a number between 0 and 4" << endl;
int input = 0;
cin >> input;
switch(input)
{
case 0:
case 1:
case 2:
case 3:
case 4:
cout << "Valid input" << endl;
default:
cout << "Invalid input" << endl;
}
```

## 第 7 课。使用函数组织代码

迄今为止，在本书中，你已经看到过一些简单的程序，其中所有编程工作都包含在 `main()` 中。这对于非常小的程序和应用程序效果很好。程序越大、越复杂，`main()` 的内容就越长——除非你选择使用函数来构建程序。

函数为你提供了一种将程序执行逻辑分块并组织起来的方法。它们使你能够将应用程序的内容拆分为按顺序调用的逻辑块。

函数是一个可选地接受参数并返回值的子程序，需要被调用才能执行其任务。

在本课中，你将学习

- 编程函数的必要性
- 函数原型和函数定义
- 向函数传递参数并从函数返回值
- 函数重载
- 递归函数
- Lambda 函数

### 函数的必要性

设想一个应用程序，它要求用户输入圆的半径，然后计算圆的周长和面积。一种方法是将所有代码都放在 `main()` 中。另一种方法是将此应用程序拆分为逻辑块，如清单 7.1 所示：一个计算面积，另一个根据半径计算周长。

输入

### 清单 7.1 根据半径计算圆面积和周长的两个函数

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: const double Pi = 3.14159265;
4:
5: // Function Declarations (Prototypes)
6: double Area(double radius);
7: double Circumference(double radius);
8:
9: int main()
10: {
11:   cout << "Enter radius: ";
12:   double radius = 0;
13:   cin >> radius;
14:
15:   // Call function "Area"
16:   cout << "Area is: " << Area(radius) << endl;
17:
18:   // Call function "Circumference"
19:   cout << "Circumference is: " << Circumference(radius) << endl;
20:
21:   return 0;
22: }
23:
24: // Function definitions (implementations)
25: double Area(double radius)
26: {
27:   return PI * radius * radius;
28: }
29:
30: double Circumference(double radius)
31: {
32:   return 2 * PI * radius;
33: }
```

### 输出

输入半径：6.5
面积为：132.732
周长为：40.8407

### 分析

main() 是一个函数，它简洁且将活动委派给 Area() 和 Circumference() 等函数，这些函数分别在第 16 行和第 19 行被调用。

该程序演示了使用函数进行编程时涉及的以下工件：

- 函数原型在第 6 行和第 7 行声明，因此编译器知道在 main() 中使用时 Area 和 Circumference 是什么意思。
- 函数 Area() 和 Circumference() 在 main() 的第 16 行和第 19 行被调用。
- 函数 Area() 定义在第 25 行至第 28 行，Circumference() 定义在第 30 行至第 33 行。

将面积和周长的计算封装到不同的函数中，可能会实现重用，因为这些函数可以根据需要反复调用。

### 什么是函数原型？

让我们再看一下清单 7.1，特别是第 6 行和第 7 行：

```
double Area(double radius);
double Circumference(double radius);
```

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_174_0.png)

图 7.1 函数原型的各个部分。

函数原型基本上告诉你函数的名称（Area）、函数接受的参数列表（一个名为 radius 的 double 类型参数）以及函数的返回类型（double）。

如果没有函数原型，当 main() 执行到第 16 行和第 19 行时，编译器将不知道 Area 和 Circumference 是什么。函数原型告诉编译器，Area 和 Circumference 是函数；它们各接受一个 double 类型的参数，并返回一个 double 类型的值。编译器随后将这些语句识别为有效。

> 注意
>
> 函数可以有多个用逗号分隔的参数，但只能有一个返回类型。
> 当编写不需要返回任何值的函数时，将返回类型指定为 void。

### 什么是函数定义？

函数的实际核心——函数的实现——称为定义。分析函数 Area() 的定义：

```
double Area(double radius)
{
    return PI * radius * radius;
}
```

函数定义始终由一个语句块组成。除非函数的返回类型声明为 void，否则需要 return 语句。在此示例中，Area() 需要返回一个值，因为该函数已声明为返回 double。语句块包含在花括号 ({...}) 内的语句，这些语句在调用函数时执行。Area() 使用输入参数 radius，该参数包含调用者作为参数发送的半径，用于计算圆的面积。

### 什么是函数调用，什么是参数？

调用函数与调用函数相同。当函数声明包含参数时，函数调用需要发送参数。参数是函数在其参数列表中请求的值。让我们分析清单 7.1 中对 Area() 的调用：

```
cout << "Area is: " << Area(radius) << endl;
```

在这里，Area(radius) 是函数调用，radius 是发送给函数 Area() 的参数。调用时，执行跳转到函数 Area()，它使用发送的半径来计算圆的面积。

### 编写带有多个参数的函数

假设你正在编写一个计算圆柱体表面积的程序，如图 7.2 所示。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_175_0.png)

图 7.2 一个圆柱体。

你需要使用以下公式：

```
Area of Cylinder = Area of top circle + Area of bottom circle + Area of Side
= Pi * radius^2 + Pi * radius ^2 + 2 * Pi * radius * height
= 2 * Pi * radius^2 + 2 * Pi * radius + height
```

因此，你需要处理两个变量——半径和高度——来计算圆柱体的面积。在编写计算圆柱体表面积的函数时，你需要在函数声明的参数列表中指定至少两个参数。你可以通过用逗号分隔一对单独的参数来实现这一点，如清单 7.2 所示。

### 输入

### 清单 7.2 接受两个参数以计算圆柱体表面积的函数

```
0: #include <iostream>
1: using namespace std;
2:
3: const double Pi = 3.14159265;
4:
5: // Declaration contains two parameters
6: double SurfaceArea(double radius, double height);
7:
8: int main()
9: {
10: cout << "Enter the radius of the cylinder: ";
11: double radius = 0;
12: cin >> radius;
13: cout << "Enter the height of the cylinder: ";
14: double height = 0;
15: cin >> height;
16:
17: cout << "Surface area: " << SurfaceArea(radius, height) << endl;
18:
19: return 0;
20: }
21:
22: double SurfaceArea(double radius, double height)
23: {
24: double area = 2 * Pi * radius * radius + 2 * Pi * radius * height;
25: return area;
26: }
```

### 输出

输入圆柱体的半径：3
输入圆柱体的高度：6.5
表面积：179.071

### 分析

第 6 行包含带有两个参数的函数 SurfaceArea() 的声明，即 radius 和 height，两者均为 double 类型，并用逗号分隔。第 22 行至第 26 行显示了


定义——即 `SurfaceArea()` 的实现。如你所见，输入参数 `radius` 和 `height` 用于计算存储在局部变量 `area` 中的值，然后将其返回给调用者。

> **注意**
> 函数参数类似于局部变量：它们仅在函数作用域内有效。因此，在清单 7.2 中，函数 `SurfaceArea()` 内的参数 `radius` 和 `height` 是 `main()` 中同名变量的副本。

## 编写无参数或无返回值的函数

如果你将输出“Hello World”的任务委派给一个仅执行此操作且不做其他事情的函数，可以使用一个不需要任何参数的函数来完成（因为它除了输出“Hello World”之外不需要做任何其他事情），甚至可以使用一个不返回任何值的函数（因为你不期望从这样一个函数中获得任何在其他地方有用的东西）。清单 7.3 演示了这样一个函数。

### 输入

### 清单 7.3 无参数且无返回值的函数

```
0: #include <iostream>
1: using namespace std;
2:
3: void SayHello();
4:
5: int main()
6: {
7:   SayHello();
8:   return 0;
9: }
10:
11: void SayHello()
12: {
13:   cout << "Hello World" << endl;
14: }
```

### 输出

Hello World

### 分析

请注意，第 3 行的函数原型将函数 `SayHello()` 声明为返回值类型为 void 的函数；也就是说，SayHello() 不返回值。因此，在第 11 至 14 行的函数定义中，没有 return 语句。一些程序员喜欢在末尾插入一个语法上的空 return 语句：

```
void SayHello()
{
    cout << "Hello World" << endl;
    return; // an empty return
}
```

## 带默认值的函数参数

在迄今所示的示例中，你一直假设 pi 的值，将其固定为常量，从未给用户更改它的机会。然而，用户可能希望获得精度较低或较高的读数。你如何编写一个函数，使其在未提供其他值时使用你选择的 pi 默认值？

解决此问题的一种方法是在函数 Area() 中为 pi 提供一个额外参数，并提供你选择的默认值。对清单 7.1 中函数 Area() 的此类调整如下所示：

```
double Area(double radius, double pi = 3.14);
```

请注意，第二个参数 pi 被赋予默认值 3.14。因此，这个第二个参数对调用者来说是可选参数。函数 Area() 可以像第二个参数不存在一样进行调用：

```
Area(radius);
```

在这种情况下，第二个参数默认为 3.14。但是，在需要时，同一个函数可以使用两个参数进行调用：

```
Area(radius, 3.14159); // more precise pi
```

清单 7.4 演示了如何编写包含参数默认值的函数，这些默认值可以在可用且需要时被用户提供的值覆盖。

### 输入

### 清单 7.4 计算圆面积的函数，将 pi 作为第二个参数，默认值为 3.14

```
0: #include <iostream>
1: using namespace std;
2:
3: // Function with default argument
4: double Area(double radius, double pi = 3.14);
5:
6: int main()
7: {
8:     cout << "Enter radius: ";
9:     double radius = 0;
10:    cin >> radius;
11:
12:    cout << "Pi is 3.14, do you wish to change this (y / n)? ";
13:    char changePi = 'n';
14:    cin >> changePi;
15:
16:    double circleArea = 0;
17:    if (changePi == 'y')
18:    {
19:        cout << "Enter new pi: ";
20:        double newPi = 3.14;
21:        cin >> newPi;
22:        circleArea = Area (radius, newPi);
23:    }
24:    else
25:        circleArea = Area(radius); // Ignore 2nd param, use default val
26:
27:    // Call function "Area"
28:    cout << "Area is: " << circleArea << endl;
29:
30:    return 0;
31: }
32:
33: // Function definitions (implementations)
34: double Area(double radius, double pi)
35: {
36:    return pi * radius * radius;
37: }
```

### 输出

First run:

Enter radius: 1
Pi is 3.14, do you wish to change this (y / n)? n
Area is: 3.14

Next run:

Enter radius: 1
Pi is 3.14, do you wish to change this (y / n)? y
Enter new Pi: 3.1416

### 分析

在两次运行中，用户输入的半径相同：1。然而，在第二次运行中，用户选择更改 pi 的精度，因此计算出的面积略有不同。请注意，在两种情况下，如第 22 行和第 25 行所示，你调用的是同一个函数。第 25 行在没有第二个参数 pi 的情况下调用 Area(1)。在这种情况下，Area() 中的参数 pi 包含值 3.14，该值作为第 4 行声明中的默认值提供。

> **注意**
> 
> 你可以有多个带默认值的参数；但是，它们都应该位于参数列表的末尾。

## 递归：自调用的函数

在某些情况下，函数可以实际调用自身。这样的函数称为递归函数。请注意，递归函数应有非常明确定义的退出条件，在该条件下它返回而不再调用自身。

> **警告**
> 
> 在没有退出条件或退出条件出现错误的情况下，你的程序执行将卡在不会停止自调用的递归函数上。这最终会在栈溢出时停止，导致应用程序崩溃。

递归函数在确定斐波那契数列中的一个数字时非常有用，如清单 7.5 所示。该数列以两个数字 0 和 1 开头：

```
F(0) = 0
F(1) = 1
```

数列中后续数字的值是前两个数字之和。因此，第 n 个值（n > 1）由（递归）公式确定：

```
Fibonacci(n) = Fibonacci(n - 1) + Fibonacci(n - 2)
```

因此，斐波那契数列扩展为

```
F(2) = 1
F(3) = 2
F(4) = 3
F(5) = 5
F(6) = 8, and so on.
```

### 输入

### 清单 7.5 使用递归函数计算斐波那契数列中的一个数字

```
0: #include <iostream>
1: using namespace std;
2:
3: int GetFibNumber(int fibIndex)
4: {
5:     if (fibIndex < 2)
6:         return fibIndex;
7:     else // recursion if fibIndex >= 2
8:         return GetFibNumber(fibIndex - 1) + GetFibNumber(fibIndex - 2);
9: }
10:
11: int main()
12: {
13:     cout << "Enter 0-based index of desired Fibonacci Number: ";
14:     int index = 0;
15:     cin >> index;
16:
17:     cout << "Fibonacci number is: " << GetFibNumber(index) << endl;
18:     return 0;
19: }
```

### 输出

Enter 0-based index of desired Fibonacci Number: 6
Fibonacci number is: 8

### 分析

在第 3 至 9 行定义的函数 GetFibNumber() 是递归的，因为它在第 8 行调用自身。第 5 和第 6 行中编程的退出条件确保，如果 fibIndex 小于 2，函数将在不递归的情况下返回。因此，GetFibNumber() 以不断减小的 fibIndex 值递归调用自身。它最终达到退出条件满足的状态，递归结束，确定一个斐波那契值并将其返回给 main()。

## 带有多个返回语句的函数

函数定义中不限于只有一个 return 语句。你可以从函数中的任何点返回——如果需要，可以返回多次，如清单 7.6 所示。视情况和函数目的而定，这可能是不良编程实践，也可能不是。

### 输入

### 清单 7.6 在一个函数中使用多个返回语句

```
0: #include <iostream>
1: using namespace std;
2: const double PI = 3.14159265;
3:
4: void QueryAndCalculate()
5: {
6:     cout << "Enter radius: ";
7:     double radius = 0;
8:     cin >> radius;
9:
10:    cout << "Area: " << PI * radius * radius << endl;
11:
12:    cout << "Do you wish to calculate circumference (y/n)? ";
13:    char calcCircum = 'n';
14:   cin >> calcCircum;
15:
16:   if (calcCircum == 'n')
17:       return;
18:
19:   cout << "Circumference: " << 2 * PI * radius << endl;
20:   return;
21: }
22:
23: int main()
24: {
25:     QueryAndCalculate ();
26:     return 0;
27: }
```

### 输出

First run:

Enter radius: 1
Area: 3.14159
Do you wish to calculate circumference (y/n)? y
Circumference: 6.28319

Next run:

Enter radius: 1
Area: 3.14159




您是否要计算圆周长 (y/n)? n

### 分析

函数 `QueryAndCalculate()` 包含多个 return 语句：一个在第 17 行，一个在第 20 行。如果用户按 y 来计算圆周长，程序将使用 return 语句退出。对于所有其他值，它将继续计算圆周长，然后返回。

### 注意

在函数中使用多个 return 语句时需谨慎。从顶部开始并在底部返回的函数，比在中间多个点返回的函数更容易理解和遵循。

在清单 7.6 中，只需将 if 条件更改为测试 'y'（表示 yes），即可避免使用多个 return：

```
if (calcCircum == 'y')
cout << "Circumference: " << 2*Pi*radius << endl;
```

## 使用函数处理不同形式的数据

函数不限制您一次只传递一个值；您可以将一个值数组传递给函数。您可以创建两个同名、返回值相同但参数不同的函数。您可以编写一个函数，使其参数在函数调用中不被创建和销毁；相反，您使用引用，这些引用在函数退出后仍然有效，以便在函数调用中操作更多数据或参数。在本节中，您将学习将数组传递给函数、函数重载以及通过引用将参数传递给函数。

## 重载函数

同名、返回类型相同但参数或参数集不同的函数称为重载函数。重载函数在需要以不同参数集调用特定名称且产生特定类型输出的函数的应用中非常有用。假设您需要编写一个应用程序来计算圆的面积和圆柱的面积。计算圆面积的函数需要一个参数：半径。计算圆柱面积的另一个函数除了圆柱的半径外，还需要圆柱的高度。两个函数都需要返回相同类型的数据，即面积。C++ 允许您定义两个重载函数，都名为 Area，都返回 double，但一个只接受半径作为输入，另一个接受高度和半径作为输入参数。请参见清单 7.7。

### 输入

### 清单 7.7 使用重载函数计算圆或圆柱的面积

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: const double Pi = 3.14159265;
4: double Area(double radius); // for circle
5: double Area(double radius, double height); // for cylinder
6:
7: int main()
8: {
9:     cout << "Enter z for Cylinder, c for Circle: ";
10:     char userSelection = 'z';
11:     cin >> userSelection;
12:
13:     cout << "Enter radius: ";
14:     double radius = 0;
15:     cin >> radius;
16:
17:     if (userSelection == 'z')
18:     {
19:         cout << "Enter height: ";
20:         double height = 0;
21:         cin >> height;
22:
23:         // Invoke overloaded variant of Area for cylinder
24:         cout << "Area of cylinder is: " << Area (radius, height) << endl;
25:     }
26:     else
27:         cout << "Area of cylinder is: " << Area (radius) << endl;
28:     return 0;
29: }
30: // for circle
31: double Area(double radius)
32: {
33:     return Pi * radius * radius;
34: }
35: // overloaded for cylinder
36: double Area(double radius, double height)
41: {
42:// reuse the area of circle
43: return 2 * Area (radius) + 2 * Pi * radius * height;
44: }
```

### 输出

第一次运行：

Enter z for Cylinder, c for Circle: z
Enter radius: 2
Enter height: 5
Area of cylinder is: 87.9646

下一次运行：

Enter z for Cylinder, c for Circle: c
Enter radius: 1
Area of cylinder is: 3.14159

### 分析

第 5 行和第 6 行声明了 Area() 重载形式的原型：第一个重载变体接受单个参数：圆的半径。下一个接受两个参数：圆柱的半径和高度。该函数被称为重载，因为存在两个同名的原型 Area()，返回类型相同（double），但参数集不同。重载函数的定义在第 34 行至第 44 行，其中两个函数分别根据半径确定圆的面积，以及根据半径和高度确定圆柱的面积。有趣的是，由于圆柱的面积由其包含的两个圆的面积（一个在顶部，另一个在底部）加上侧面积组成，因此圆柱的重载版本可以复用圆的 Area()，如第 43 行所示。

## 将值数组传递给函数

显示整数的函数可以表示如下：

```
void DisplayInteger(int Number);
```

可以显示整数数组的函数使用略有不同的格式：

```
void DisplayIntegers(int[] numbers, int Length);
```

第一个参数告诉函数输入的数据是一个数组，第二个参数提供数组的长度，这样您可以使用数组而不会越过其边界。请参见清单 7.8。

### 输入

### 清单 7.8 将数组作为参数的函数

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: void DisplayArray(int numbers[], int length)
4: {
5:     for (int index = 0; index < length; ++index)
6:         cout << numbers[index] << " ";
7:
8:     cout << endl;
9: }
10:
11: void DisplayArray(char characters[], int length)
12: {
13:     for (int index = 0; index < length; ++index)
14:         cout << characters[index] << " ";
15:
16:     cout << endl;
17: }
18:
19: int main()
20: {
21:     int myNums[4] = {24, 58, -1, 245};
22:     DisplayArray(myNums, 4);
23:
24:     char myStatement[7] = {'H', 'e', 'l', 'l', 'o', '!', '\0'};
25:     DisplayArray(myStatement, 7);
26:
27:     return 0;
28: }
```

### 输出

24 58 -1 245
H e l l o !

### 分析

这里有两个名为 `DisplayArray()` 的重载函数：一个显示整数数组中元素的内容，另一个显示字符数组的内容。在第 22 行和第 25 行，这两个函数分别使用整数数组和字符数组作为输入进行调用。请注意，在第 24 行声明和初始化字符数组时，您有意包含了空字符——作为一种最佳实践和良好习惯——尽管在本应用程序中，该数组未在 cout 语句或类似语句（如 cout << characters）中用作字符串。

## 通过引用传递参数

请再看一下清单 7.1 中根据半径计算圆面积的函数：

```cpp
// Function definitions (implementations)
double Area(double radius)
{
    return Pi * radius * radius;
}
```

在这里，参数 radius 包含一个值，在 main() 中调用函数时该值被复制到其中：

```cpp
// Call function "Area"
cout << "Area is: " << Area(radius) << endl;
```

这意味着 main() 中的变量 radius 不受函数调用的影响，因为 Area() 在 radius 中持有的值的副本上工作。存在某些情况，您可能需要函数对变量进行操作，该变量修改的值在函数外部也可用，例如在调用函数中。在这种情况下，您声明一个按引用获取参数的参数。Area() 的一种形式，它计算并将面积作为按引用的参数返回，如下所示：

```cpp
// output parameter 'result' by reference
void Area(double radius, double& result)
{
    result = Pi * radius * radius;
}
```

请注意，这种形式的 Area() 接受两个参数。不要错过第二个参数 result 旁边的 & 符号。此符号向编译器指示第二个参数不应复制到函数中；相反，它是所传递变量的引用。返回类型已更改为 void，因为该函数不再将计算的面积作为返回值提供；相反，它将面积作为按引用的输出参数提供。通过引用返回值在清单 7.9 中得到演示，该清单计算圆的面积。

### 输入

### 清单 7.9 将圆的面积作为引用参数而非返回值获取

```cpp
0: #include <iostream>
1: using namespace std;
2:



```
3: const double Pi = 3.1416;
4:
5: // output parameter result by reference
6: void Area(double radius, double& result)
7: {
8:     result = Pi * radius * radius;
9: }
10:
11: int main()
12: {
13:     cout << "Enter radius: ";
14:     double radius = 0;
15:     cin >> radius;
16:
17:     double areaFetched = 0;
18:     Area(radius, areaFetched);
19:
20:     cout << "The area is: " << areaFetched << endl;
21:     return 0;
22: }
```

### 输出

Enter radius: 2
The area is: 12.5664

### 分析

注意第 17 行和第 18 行，其中函数 `Area()` 使用两个参数被调用；第二个参数是用于包含结果的。在第 6 行，函数 `Area()` 以引用方式获取第二个参数。因此，`Area` 内第 8 行使用的变量 `result` 指向调用者 `main()` 中第 17 行声明的 `double areaFetched` 相同的内存位置。因此，函数 `Area()` 第 8 行中计算的结果在 `main()` 中可用，并在第 20 行显示在屏幕上。

### 注意

> 函数只能通过使用 `return` 语句返回一个值。通过引用传递参数是让函数修改多个需要在调用者处可用的值/变量的最佳方式。

## 微处理器如何处理函数调用

虽然在微处理器级别了解函数调用的具体实现并不至关重要，但你可能会觉得这很有趣。理解这一点有助于你理解为什么 C++ 为你提供编程内联函数的选项，这将在本节后面解释。

函数调用本质上意味着微处理器跳转到非连续内存位置中属于被调用函数的下一条指令并执行。执行完函数中的指令后，它会返回到中断的位置。为了实现此逻辑，编译器将你的函数调用转换为微处理器的 CALL 指令。该指令附带内存中下一条指令需要获取的地址；该地址属于你的函数例程。当微处理器遇到 CALL 时，它会将函数调用后要执行的指令位置保存在栈上，并跳转到 CALL 指令中包含的内存位置。

### Understanding the Stack

栈是一种后进先出（LIFO）的内存结构，很像一叠盘子，你拿最上面的盘子，也就是最后放入栈中的那个盘子。将数据放入栈中称为 *压栈* 操作。从栈中取出数据称为 *弹栈* 操作。随着栈向上增长，栈指针会随之递增，并始终指向栈顶。参见图 7.3。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_189_0.png)

图 7.3 包含三个整数的栈的可视化表示。

栈的特性使其非常适合处理函数调用。当调用函数时，所有局部变量都在栈上实例化——即压入栈中。当函数结束时，变量会被简单地弹出栈，栈指针返回到原来的位置。

此内存位置包含属于该函数的指令。微处理器执行这些指令，直到遇到 RET 语句（由你编程的微处理器返回代码）。RET 语句导致微处理器从 CALL 指令期间存储的栈中弹出该地址。该地址包含调用函数中执行需要继续的位置。因此，微处理器回到调用者，并从中断的位置继续执行。

## Inline Functions

常规函数调用会被转换为 CALL 指令，从而导致栈操作和微处理器执行转移到函数，等等。这听起来可能像是在底层发生了很多事情，但大多数情况下它发生得非常快。然而，如果函数非常简单，如下所示，该怎么办？

```
double GetPi()
{
    return 3.14159;
}
```

在这种情况下，执行函数调用所涉及的开销可能相对于实际执行 GetPi() 所花费的时间来说相当高。这就是为什么 C++ 编译器允许程序员将此类函数声明为内联。程序员可以使用关键字 inline 请求在调用处内联展开这些函数：

```
inline double GetPi()
{
    return 3.14159;
}
```

执行简单操作（例如将数字加倍）的函数也是内联的良好候选者。清单 7.10 演示了其中一种情况。

### Input

### Listing 7.10 Using an Inline Function That Doubles an Integer

```
0: #include <iostream>
1: using namespace std;
2:
3: // define an inline function that doubles
4: inline long DoubleNum (int inputNum)
5: {
6:     return inputNum * 2;
7: }
8:
9: int main()
10: {
11: cout << "Enter an integer: ";
12: int inputNum = 0;
13: cin >> inputNum;
14:
15: // Call inline function
16: cout << "Double is: " << DoubleNum(inputNum) << endl;
17:
18: return 0;
19: }
```

### Output

Enter an integer: 35
Double is: 70

### Analysis

第 4 行使用了 `inline` 关键字。编译器通常将此关键字视为请求，将函数 `DoubleNum()` 的内容直接放置在函数被调用的位置——在本例中为第 16 行——从而提高代码的执行速度。

将函数分类为内联可能导致代码膨胀，尤其是当被内联的函数包含许多指令时。`inline` 关键字应谨慎使用；它应保留给那些需要快速执行且开销最小的简单任务的函数，如前面所示。

### Note

大多数现代 C++ 编译器提供各种性能优化选项。例如，MSVC 编译器可以针对大小或速度进行优化。针对大小优化有助于为内存可能有限的设备和外围设备开发软件。当你针对大小优化时，编译器可能会拒绝许多内联请求，这可能会导致代码膨胀。

当你针对速度优化时，编译器通常会发现并抓住内联代码的机会（在合理的情况下），并为你执行此操作——有时甚至在你没有明确请求的情况下也是如此。

## Automatic Return Type Deduction

你在 Lesson 3“使用变量、声明常量”中了解过关键字 `auto`。该关键字于 2014 年引入，允许你将变量类型推导交给编译器，编译器根据分配给变量的初始化值来处理。同样的原则也适用于函数中 `auto` 的使用。你不需要指定返回类型，可以使用 `auto`，让编译器根据你在函数体中编程的返回值来推导返回类型。

### Input

### Listing 7.11 Using auto as the Return Type of the Function Area()

```
0: #include <iostream>
1: using namespace std;
2:
3: const double Pi = 3.14159265;
4:
5: auto Area(double radius)
6: {
7:     return Pi * radius * radius;
8: }
9:
10: int main()
11: {
12:     cout << "Enter radius: ";
13:     double radius = 0;
14:     cin >> radius;
15:
16:     // Call function "Area"
17:     cout << "Area is: " << Area(radius) << endl;
18:
19:     return 0;
20: }
```

### Output

Enter radius: 2
Area is: 12.5664

### Analysis

值得关注的行是第 5 行，它使用 `auto` 作为函数 `Area()` 的返回类型。编译器根据使用 `double` 的返回表达式推导返回类型。因此，尽管使用了 `auto`，清单 7.11 中的 `Area()` 编译后的代码与返回类型为 `double` 的清单 7.1 中的 `Area()` 相同。

> **Note**
> 
> 依赖自动返回类型推导的函数需要在被调用之前定义（即实现）。这是因为编译器需要知道函数在使用点的返回类型。如果此类函数有多个返回语句，它们都需要推导为相同的类型。递归调用需要至少遵循一个返回语句。

## Lambda Functions

Lambda 函数也称为 *lambda 表达式*。这是自 C++11 以来的一项重大升级，从根本上现代化了编写良好的 C++ 应用程序。

> **Tip**
> 
> 本节介绍了一个对初学者来说并不完全容易掌握的概念。因此，快速浏览并尝试学习这个概念，但如果你没有完全理解，不要失望。该主题将在 Lesson 22“Lambda 表达式”中深入讨论。

Lambda 函数于 2011 年引入，经常用于标准模板库（STL）提供的算法中。例如，你可能在排序函数中使用 Lambda 函数，该函数要求你提供一个二元谓词。二元谓词是一个比较两个参数的函数，如果一个小于另一个，则返回 `true`；否则返回 `false`，从而帮助决定排序操作中元素的顺序。Lambda 函数有助于紧凑的谓词定义，如清单 7.12 所示。

### Input

### Listing 7.12 Using Lambda Functions to Display Elements in an Array and to Sort Them

```
0: #include <iostream>
1: #include <algorithm>
2: #include <vector>
3: using namespace std;
4:
5: void DisplayNums(vector<int>& dynArray)
6: {
7:   for_each (dynArray.begin(), dynArray.end(), \
8:      [](int Element) { cout << Element << " "; } );
9:
10:   cout << endl;
11: }
```





13: int main()
14: {
15:     vector<int> myNums;
16:     myNums.push_back(501);
17:     myNums.push_back(-1);
18:     myNums.push_back(25);
19:     myNums.push_back(-35);
20:
21:     DisplayNums(myNums);
22:
23:     cout << "Sorting them in descending order" << endl;
24:
25:     sort (myNums.begin(), myNums.end(),
26:         [](int Num1, int Num2) { return Num2 < Num1; });
27:
28:     DisplayNums(myNums);
29:
30:     return 0;
31: }

## 输出

501 -1 25 -35
Sorting them in descending order
501 25 -1 -35

## 分析

该程序在第15至19行中，将整数推入由C++标准库以std::vector形式提供的动态数组中。DisplayNums()函数使用STL算法for each遍历数组中的元素并显示每个元素的值。在此过程中，它在第8行使用了一个lambda函数。第25行的std::sort也使用了一个二元谓语（第26行），形式为lambda函数，当第二个数字小于第一个数字时返回true，从而有效地将集合按升序排列。

lambda函数的语法如下：

```
[optional parameters](parameter list) { statements; }
```

### 注记

> 谓语及其在sort等算法中的应用在第23课“STL算法”中有详细讨论。特别是清单23.6是一个代码示例，在算法中同时使用了lambda函数和非lambda变体，让你能够比较lambda函数带来的编程效率。

## 总结

在本课中，你学习了模块化编程的基础知识。你了解函数如何帮助你更好地组织代码，以及如何帮助你重用编写的算法。你了解函数可以接受参数并返回值，参数可以具有调用者可以覆盖的默认值，并且参数可以包含按引用传递的参数。你了解如何传递数组，还学习了如何编写重载函数，这些函数具有相同的名称和返回类型，但参数列表不同。

最后但同样重要的是，你对lambda函数有了初步了解。lambda函数改变了C++应用程序的编程方式，尤其是在使用STL时。

## 问答

- **Q.** 如果我编写一个永不结束的递归函数会发生什么？
  **A.** 程序执行不会结束。这本身未必是一件坏事，因为`while(true)`和`for(;;)`循环也做同样的事情；但是，递归函数调用会消耗越来越多的栈空间，而栈空间是有限的，最终会耗尽，导致因栈溢出而使应用程序崩溃。

- **Q.** 为什么不将每个函数都内联？这样做会提高执行速度，对吧？
  **A.** 函数内联的好处不能被视为理所当然。内联会导致函数代码被插入到调用点，从而造成代码膨胀。

- **Q.** 我可以为函数中的所有参数提供默认参数值吗？
  **A.** 可以，这绝对是可能的，并且在这样做有意义时是推荐的。

- **Q.** 我有两个函数，都叫`Area`。一个接受半径，另一个接受高度。我希望一个返回`float`，另一个返回`double`。这可行吗？
  **A.** 要使函数重载正常工作，同名的两个函数还必须具有相同的返回类型。在这种情况下，你的编译器会给出一条错误消息，因为名称`Area`被使用了两次，而它期望是两个名称不同的函数。

## 工作坊

工作坊提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你有机会使用所学知识。在查看附录E中的答案之前，请先尝试回答测验和练习问题，并确保你理解答案后再继续下一课。

### 测验

- 1. 在函数原型中声明的变量的作用域是什么？
- 2. 传递给此函数的值的性质是什么？

  `int Func(int &someNumber);`

- 3. 你有一个调用自身的函数。这样的函数称为什么？

- 4. 你声明了两个函数，它们具有相同的名称和返回类型，但参数列表不同。这些函数称为什么？

- 5. 栈指针指向栈的顶部、中间还是底部？

## 练习

- 1. 编写重载函数来计算球体和圆柱体的体积。公式如下：

```
Volume of sphere = (4 * Pi * radius * radius * radius) / 3
Volume of a cylinder = Pi * radius * radius * height
```

- 2. 编写一个接受double数组作为输入的函数。

- 3. BUG BUSTERS：以下代码有什么问题？

```
#include <iostream>
using namespace std;
const double Pi = 3.1416;

void Area(double radius, double result)
{
    result = Pi * radius * radius;
}

int main()
{
    cout << "Enter radius: ";
    double radius = 0;
    cin >> radius;

    double areaFetched = 0;
    Area(radius, areaFetched);

    cout << "The area is: " << areaFetched << endl;
    return 0;
}
```

- 4. BUG BUSTERS：以下函数声明有什么问题？

```
double Area(double Pi = 3.14, double radius);
```

- 5. 编写一个返回类型为void的函数，在提供半径时，它仍然可以帮助调用者计算圆的面积和周长。

## 第8课. 指针和引用详解

C++最大的优势之一在于，它使你能够编写与硬件抽象的高级应用程序，也能编写与硬件紧密协作的应用程序。确实，C++使你能够在字节和位级别调整应用程序的性能。理解指针和引用的工作原理，是编写在系统资源消耗方面高效程序的一个步骤。

在本课中，你将了解

- 什么是指针
- 什么是自由存储区
- 如何使用运算符`new`和`delete`来分配和释放内存
- 如何使用指针和动态分配编写稳定的应用程序
- 什么是引用
- 指针和引用之间的区别
- 何时使用指针、何时使用引用

### 什么是指针？

指针是存储内存地址的变量。就像类型为`int`的变量用于包含整数值一样，指针变量用于包含内存地址，如图8.1所示。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_197_0.png)

图8.1 指针可视化。

因此，指针是一个变量，和所有其他变量一样，指针在内存中占用空间（在图8.1的情况下，位于地址0x101）。指针特别之处在于，指针中包含的值（在此例中为0x558）被解释为内存地址。因此，指针是一种*指向*内存位置的特殊变量。

### 注记

> 内存位置通常使用*十六进制*表示法寻址。这是一种基数为16的数系统——即一个包含从0到9，然后是A到F的16个不同符号的系统。按照惯例，十六进制数前缀为0x。因此，0xA是十进制10的十六进制表示，0xF是十进制15的十六进制表示，0x10是十进制16的十六进制表示。有关更多信息，请参见附录A“使用数字：二进制和十六进制”。

### 声明指针

作为变量，指针需要声明。你通常声明一个指向特定值类型（如`int`）的指针。这意味着指针中包含的地址指向内存中存储整数的位置。你也可以声明一个指向未指定类型内存块的指针（也称为`void`指针）。

和其他所有变量一样，指针需要声明。指针声明使用以下语法：

```
PointerType* PointerVariableName;
```

与大多数其他变量的情况一样，除非你初始化指针，否则它将包含一个随机值。你不希望访问随机内存地址，因此你将指针初始化为`NULL`。`NULL`是一个可以进行检查且不能是内存地址的值：

```
PointerType* PointerVariableName = NULL; // initializing value
```

因此，你可以这样声明一个指向整数的指针：

```
int* pointsToInt = NULL;
```

### 注意

> 指针（与你学过的所有其他数据类型一样）在未初始化的情况下包含一个垃圾值。这种垃圾值在指针的情况下尤其危险，因为指针预期包含一个地址。未初始化的指针可能导致程序访问无效的内存位置，从而导致崩溃。

### 使用引用运算符(&)确定变量的地址

变量是C++为你提供的用于处理内存中数据的工具。此概念在第3课“使用变量、声明常量”中有详细说明。

如果`varName`是一个变量，`&varName`给出存放其值的内存地址。因此，如果你使用你非常熟悉的语法声明了一个整数，例如



int age = 30;
```
&age 将是内存中存放值 (30) 的地址。清单 8.1 演示了用于保存其包含值的整数变量的内存地址概念。

### 输入

### 清单 8.1 确定 int 和 double 的地址

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   int age = 30;
6:   const double Pi = 3.1416;
7:
8:   // Use & to find the address in memory
9:   cout << "Integer age is located at: 0x" << &age << endl;
10: cout << "Double Pi is located at: 0x" << &Pi << endl;
11:
12: return 0;
13: }
```

### 输出

Integer age is at: 0x0045FE00
Double Pi is located at: 0x0045FDF8

### 分析

请注意，在第 9 行和第 10 行中，引用运算符 (&) 的使用方式，以揭示变量 age 和常量 Pi 的地址。文本 0x 已作为显示十六进制数时的惯例附加。

> **注意**
> 你知道，变量占用的内存量取决于其类型。第 3 课中的清单 3.4 使用 sizeof() 来演示整数的大小为 4 字节（在我的系统上，使用我的编译器）。因此，使用前面的输出（指出整数 age 位于地址 0x0045FE00），并利用 sizeof(int) 为 4 的知识，你知道范围 0x0045FE00 到 0x0045FE03 中的 4 个字节属于整数 age。

> **注意**
> 引用运算符 (&) 也称为地址运算符。

## 使用指针存储地址

你已经学习了如何声明指针以及如何确定变量的地址。你也知道指针是用于保存内存地址的变量。是时候将这些知识点串联起来，使用指针来存储通过引用运算符 (&) 获得的地址了。

假设你已经知道的类型的变量声明如下：

```
// Declaring a variable
Type Variable = InitialValue;
```

要将此变量的地址存储在指针中，你需要声明一个指向相同类型的指针，并使用引用运算符 (&) 将指针初始化为变量的地址：

```
// Declaring a pointer to Type and initializing to address
Type* pointer = &Variable;
```

因此，如果你使用你非常熟悉的语法声明了一个整数，例如

```
int age = 30;
```

你将声明一个指向 int 类型的指针来保存 age 实际存储的地址，如下所示：

```
int* pointsToInt = &age; // Pointer to integer age
```

在清单 8.2 中，你将看到如何使用指针来存储使用引用运算符 (&) 获取的地址。

### 输入

### 清单 8.2 演示指针的声明和初始化

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   int age = 30;
6:   int* pointsToInt = &age; // pointer initialized to &age
7:
8:   // Displaying the value of pointer
9: cout << "Integer age is at: 0x" << hex << pointsToInt << endl;
10:
11: return 0;
12: }
```

### 输出

Integer age is at: 0x0045FE00

### 分析

本质上，此代码片段的输出与清单 8.1 中代码的输出相同，因为这两个示例都显示同一内容——存储整数 age 的内存地址。此处的区别在于，地址首先在第 6 行被赋值给指针，然后在第 9 行使用 cout 显示指针的值（即该地址）。

> **注意**
> 你的输出中的地址可能与这些示例中看到的不同。
> 事实上，变量的地址可能在同一台计算机上每次运行应用程序时都会发生变化。

既然你知道如何将地址存储在指针变量中，那么很容易想象，同一个指针变量可以被重新分配一个不同的内存地址，并指向一个不同的值，如清单 8.3 所示。

### 输入

### 清单 8.3 将指针重新分配给另一个变量

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5: int age = 30;
6:
7: int* pointsToInt = &age;
8: cout << "pointsToInt points to age now" << endl;
9:
10: // Displaying the value of pointer
11: cout << "pointsToInt = 0x" << hex << pointsToInt << endl;
12: int dogsAge = 9;
13: pointsToInt = &dogsAge;
15: cout << "pointsToInt points to dogsAge now" << endl;
16:
17: cout << "pointsToInt = 0x" << hex << pointsToInt << endl;
18:
19: return 0;
20: }
```

### 输出

pointsToInt points to age now
pointsToInt = 0x0022FF34
pointsToInt points to dogsAge now
pointsToInt = 0x0022FB1C

### 分析

此程序演示了一个指向整数的指针 pointsToInt 可以指向任何整数。在第 7 行，它已初始化为 age，因此包含变量 age 的地址。在第 14 行，同一个指针被赋值给 dogsAge，指向内存中包含 dogsAge 的另一个位置。相应地，输出表明指针的值（即被指向的地址）会发生变化，因为两个整数 age 和 dogsAge 当然存储在内存的不同位置，分别为 0x0022FF34 和 0x0022FB1C。

## 使用解引用运算符 (*) 访问所指数据

如果你有一个包含有效地址的指针，如何访问该位置——即获取或设置该位置的数据？答案在于使用解引用运算符 (*)。本质上，如果你有一个有效指针 pData，则使用 *pData 来访问指针所包含地址中存储的值。解引用运算符 (*) 的使用由清单 8.4 演示。

### 输入

### 清单 8.4 演示使用解引用运算符 (*) 访问整数值

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   int age = 30;
6:   int dogsAge = 9;
7:
8:   cout << "Integer age = " << age << endl;
9:   cout << "Integer dogsAge = " << dogsAge << endl;
10:
11:    int* pointsToInt = &age;
12:    cout << "pointsToInt points to age" << endl;
13:
14:    // Displaying the value of pointer
15:    cout << "pointsToInt = 0x" << hex << pointsToInt << endl;
16:
17:    // Displaying the value at the pointed location
18:    cout << "*pointsToInt = " << dec << *pointsToInt << endl;
19:
20:    pointsToInt = &dogsAge;
21:    cout << "pointsToInt points to dogsAge now" << endl;
22:
23:    cout << "*pointsToInt = 0x" << hex << pointsToInt << endl;
24:    cout << "*pointsToInt = " << dec << *pointsToInt << endl;
25:
26:    return 0;
27: }
```

### 输出

Integer age = 30
Integer dogsAge = 9
pointsToInt points to age
pointsToInt = 0x0025F788
*pointsToInt = 30
pointsToInt points to dogsAge now
pointsToInt = 0x0025F77C
*pointsToInt = 9

### 分析

除了更改指针中存储的地址之外（如清单 8.3 所示），清单 8.4 中的程序还使用同一指针变量 pointsToInt 配合解引用运算符 (*) 来显示这两个地址处的不同值。请注意第 18 行和第 24 行。在这两行中，都使用解引用运算符 (*) 访问 pointsToInt 所指向的整数。由于 pointsToInt 中包含的地址在第 20 行发生变化，此次赋值后的同一指针访问变量 dogsAge，并显示 9。

当使用解引用运算符 (*) 时，应用程序本质上将指针中存储的地址作为起点，从内存中获取属于整数的 4 个字节（因为这是指向整数的指针，且 sizeof(int) 为 4）。因此，指针中包含地址的有效性至关重要。通过在第 11 行将指针初始化为 age，你已确保指针包含有效地址。当你不初始化指针时，它可能包含任何随机值（即存在于指针变量所在内存位置中的值），而对该指针进行解引用通常会导致访问违规——当你使用应用程序访问一个内存位置时会发生这种情况，该

> **注意**
> 解引用运算符 (*) 也称为间接运算符。

你在清单 8.4 中使用指针从所指内存位置读取（获取）值。清单 8.5 显示了当 *pointsToAnAge 用作 l-value 时会发生什么情况——即当它被赋值而不是仅仅被访问时。

### 输入

### 清单 8.5 使用指针和解引用运算符 (*) 操作数据

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   int dogsAge = 30;
6:   cout << "Initialized dogsAge = " << dogsAge << endl;
7:
8:   int* pointsToAnAge = &dogsAge;
9:   cout << "*pointsToAnAge points to dogsAge" << endl;
10:
11:   cout << "Enter an age for your dog: ";
12:
13:   // store input at the memory pointed to by pointsToAnAge
14:   cin >> *pointsToAnAge;
15:
16:   // Displaying the address where age is stored
17:   cout << "Input stored at 0x" << hex << pointsToAnAge << endl;
18:
19:   cout << "Integer dogsAge = " << dec << dogsAge << endl;
20:
21:   return 0;
22: }
```

### 输出

Initialized dogsAge = 30
pointsToAnAge points to dogsAge
Enter an age for your dog: 10
Input stored at 0x0025FA18
Integer dogsAge = 10





### 分析

此处的关键步骤在第 14 行，用户输入的年龄被保存在指针 `pointsToAge` 所存储的位置。第 19 行显示变量 `dogsAge`，显示的是你通过指针存储的值。这是因为 `pointsToAge` 指向 `dogsAge`，如第 8 行初始化所示。对存储 `dogsAge` 的内存位置（即 `pointsToAge` 指向的位置）所做的任何更改，无论使用哪一个，都会在另一个中体现出来。

## 指针的大小是多少？

你已经了解，指针本质上是一个包含内存地址的变量。因此，无论指向的类型是什么，指针的内容都是一个地址——即一个数字。地址的长度（即存储它所需的字节数）对于给定系统是一个常量。因此，指针的大小取决于程序编译所使用的编译器和操作系统。可以使用运算符 `sizeof()` 来计算此大小。指针的大小 *不* 取决于所指向数据的性质，如清单 8.6 所示。

### Input

### Listing 8.6 Demonstrating That Pointers to Different Types Have the Same Sizes

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     cout << "sizeof fundamental types -" << endl;
6:     cout << "sizeof(char) = " << sizeof(char) << endl;
7:     cout << "sizeof(int) = " << sizeof(int) << endl;
8:     cout << "sizeof(double) = " << sizeof(double) << endl;
9:
10: cout << "sizeof pointers to fundamental types -" << endl;
11: cout << "sizeof(char*) = " << sizeof(char*) << endl;
12: cout << "sizeof(int*) = " << sizeof(int*) << endl;
13: cout << "sizeof(double*) = " << sizeof(double*) << endl;
14:
15: return 0;
16: }
```

### Output

sizeof fundamental types -
sizeof(char) = 1
sizeof(int) = 4
sizeof(double) = 8
sizeof pointers to fundamental types -
sizeof(char*) = 4
sizeof(int*) = 4
sizeof(double*) = 4

### Analysis

输出清楚地表明，尽管 `sizeof(char)` 是 1 字节，`sizeof(double)` 是 8 字节，但 `sizeof(char*)` 和 `sizeof(double*)` 都是 4 字节。这是因为存储地址的指针所消耗的内存量是相同的，无论该地址处的内存包含 1 字节还是 8 字节的数据。

> **注意**
>
> 清单 8.6 中显示指针大小为 4 字节的输出，可能与你在系统上看到的不同。该输出是在使用 32 位编译器编译代码时生成的。如果你使用 64 位编译器并在 64 位系统上运行程序，可能会看到指针变量的大小为 64 位——即 8 字节。

## 动态内存分配

当你编写包含如下数组声明的程序时

```
int myNums[100]; // a static array of 100 integers
```

你的程序会有两个问题：

- 你实际上限制了程序的容量，因为它无法存储超过 100 个数字。
- 在只需要存储 1 个数字但为 100 个数字预留了空间的情况下，你降低了系统的性能。

这些问题之所以存在，是因为如前面声明的数组中的内存分配是静态的，并由编译器固定。

要编写一个能够根据用户需求最优地消耗内存资源的应用程序，你需要使用动态内存分配。这使你在需要更多内存时可以分配更多内存，释放多余的内存。C++ 提供了两个运算符 `new` 和 `delete`，帮助你更好地管理应用程序的内存消耗。指针作为用于包含内存地址的变量，在高效的动态内存分配中起着关键作用。

## 使用运算符 new 和 delete 动态分配和释放内存

你使用 `new` 来分配新的内存块。最常用的 `new` 形式在成功时返回指向请求内存的指针，否则抛出异常。使用 `new` 时，需要指定要为其分配内存的数据类型：

```
Type* pointer = new Type; // request memory for one element
```

你也可以指定要为其分配内存的元素数量（当需要为多个元素分配内存时）：

```
Type* pointer = new Type[numElements]; // request memory for numElements
```

因此，如果需要分配整数，可以使用以下代码：

```
int* pointToAnInt = new int; // get a pointer to an integer
int* pointToNums = new int[10]; // pointer to a block of 10 integers
```

> **注意**
>
> 请注意，`new` 表示内存请求。分配调用不一定总是成功，因为这取决于系统状态和内存资源的可用性。

每次使用 `new` 进行的分配，最终都需要通过 `delete` 进行相应的相反释放：

```
Type* pointer = new Type; // allocate memory
delete pointer; // release memory allocated above
```

当你为多个元素请求内存时，此规则也适用：

```
Type* pointer = new Type[numElements]; // allocate a block
delete[] pointer; // release block allocated above
```

> **注意**
>
> 请注意，使用 `new[]` 分配内存块时使用 `delete[]`，使用 `new` 仅分配单个元素时使用 `delete`。

如果在不再需要已分配的内存后不释放它，那么该内存将保持为你的应用程序保留和分配。这会减少可供应用程序消耗的系统内存量，甚至可能使应用程序的执行变慢。这称为内存泄漏，应不惜一切代价避免。

清单 8.7 演示了动态内存分配和释放。

### Input

### Listing 8.7 Accessing Memory Allocated Using new via the * Operator and Releasing It

### Using delete

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5: // Request for memory space for an int
6: int* pointsToAnAge = new int;
7:
8: // Use the allocated memory to store a number
9: cout << "Enter your dog's age: ";
10: cin >> *pointsToAnAge;
11:
12: // Use indirection operator* to access value
13: cout << "Age " << *pointsToAnAge << " is stored at 0x"
14: << hex << pointsToAnAge << endl;
15:
16: delete pointsToAnAge; // release memory
17:
18: return 0;
19: }
```

### Output

Enter your dog's age: 9
Age 9 is stored at 0x00338120

### Analysis

第 6 行演示了使用运算符 `new` 请求存储整数的空间，你计划在此存储用户输入的狗的年龄。请注意，`new` 返回一个指针，这就是它被赋值给指针的原因。用户输入的年龄在第 10 行使用 `cin` 和解引用运算符（`*`）存储在新分配的内存中。第 13 行再次使用解引用运算符（`*`）显示此存储的值，第 14 行显示存储该值的内存地址。请注意，第 14 行中 `pointsToAnAge` 包含的地址仍然是第 6 行 `new` 返回的地址，未发生变化。

> **警告**
>
> `delete` 运算符不能对指针中包含的每个地址调用。相反，它只能对由 `new` 返回的地址调用。
>
> 因此，清单 8.5 中的指针包含有效地址，但不应使用 `delete` 释放，因为这些地址不是通过调用 `new` 返回的。

请注意，当你使用 `new[]` 为一系列元素分配内存时，需要使用 `delete[]` 释放，如清单 8.8 所示。

### Input

### Listing 8.8 Allocating Memory Using new[] and Releasing It Using delete[]

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: int main()
5: {
6:   cout << "How many integers shall I reserve memory for?" << endl;
7:   int numEntries = 0;
8:   cin >> numEntries;
9:
10:   int* myNumbers = new int[numEntries];
11:
12:   cout << "Memory allocated at: 0x" << myNumbers << hex << endl;
13:   // de-allocate before exiting
14:   delete[] myNumbers;
15:
16:   return 0;
17: }
18: 
```

### Output

How many integers shall I reserve memory for?
5001
Memory allocated at: 0x00C71578

### Analysis

本清单中最重要的行是第 10 行和第 15 行，分别使用 `new[]` 和 `delete[]` 运算符。与清单 8.7 不同的是，此示例动态分配了一块可以容纳用户请求的任意数量整数的内存。输出显示为 5001 个整数请求了空间。在另一次运行中，可能是 20 或 55000。该程序在每次执行时都会根据用户输入分配不同数量的内存。对于元素数组的此类分配，需要配对释放，然后使用 `delete[]` 来释放内存。





## 注记

运算符 `new` 和 `delete` 从自由存储区分配内存。`free store` 是一种内存抽象，形式为内存池，应用程序可以从中分配（即预留）内存，并向其中释放（即释放）内存。

## 指针上递增（++）和递减（--）运算符的影响

指针包含一个内存地址。例如，清单 8.3 中指向整数的指针包含 0x0022FF34——即整数所在的地址。整数本身长 4 字节，因此在内存中占据四个位置，从 0x0022FF34 到 0x0022FF37。使用运算符 ++ 递增此指针，*不会* 导致指针指向 0x0022FF35，因为指向整数中间是没有意义的。

编译器将指针上的递增或递减操作解释为需要指向内存块中的下一个值（假设其为相同类型），*而非* 下一个字节（除非值类型大小为 1 字节，例如 char 类型）。

因此，递增诸如清单 8.3 中的 `pointsToInt` 之类的指针会使其增加 4 字节，即 `int` 的大小。通过对该指针使用 `++`，你告诉编译器你希望它指向下一个连续整数。因此，递增后，指针指向 0x0022FF38。同样，向该指针加 2 会使其向前移动 2 个整数——即 8 字节。指针表现出的这种行为与数组中使用的索引之间的关联将在本章后面介绍。

使用运算符 -- 递减指针表现出相同的效果：指针中包含的地址值会减少其所指向的数据类型的大小。

## 当你递增或递减指针时会发生什么？

当你递增或递减指针时，指针中包含的地址会按所指向类型的 `sizeof()` 大小进行递增或递减（而不一定是一个字节）。这样，编译器确保指针永远不会指向内存中数据的中间或末尾；它只指向开头。

如果指针声明为

```
Type* pType = Address;
```

则 ++pType 意味着 pType 包含（因此指向）Address + sizeof(Type)。

清单 8.9 说明了递增指针或向其添加偏移量的效果。

### 输入

## 清单 8.9 使用偏移量和运算符递增和递减指针

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     cout << "How many integers you wish to enter? ";
6:     int numEntries = 0;
7:     cin >> numEntries;
8:
9:     int* pointsToInts = new int[numEntries];
10:
11:     cout << "Allocated for " << numEntries << " integers" << endl;
12:     for(int counter = 0; counter < numEntries; ++counter)
13:     {
14:         cout << "Enter number " << counter << ": ";
15:         cin >> *(pointsToInts + counter);
16:     }
17:
18:     cout << "Displaying all numbers entered: " << endl;
19:     for(int counter = 0; counter < numEntries; ++counter)
20:         cout << *(pointsToInts+counter) << " ";
21:
22:     cout << endl;
23:     // return pointer to initial position
24:     pointsToInts -= numEntries;
25:
26:     // done with using memory? release
27:     delete[] pointsToInts;
28:
29:     return 0;
30: }
```

### 输出

第一次运行：
How many integers you wish to enter? 2
Allocated for 2 integers
Enter number 0: 8774
Enter number 1: -5
Displaying all numbers entered:
8774 -5

下一次运行：
How many integers you wish to enter? 5

```
Allocated for 5 integers
Enter number 0: 543
Enter number 1: 756
Enter number 2: 2017
Enter number 3: -101
Enter number 4: 101010012
Displaying all numbers entered:
543 756 2017 -101 101010012
```

## 分析

程序在第 9 行分配内存之前，会先询问用户希望向系统输入多少个整数。本示例演示了两种递增指针的方法。一种使用偏移量，如第 15 行所示，你直接使用偏移变量 counter 将用户输入存储到内存位置中。另一种使用运算符 ++，如第 20 行所示，递增指针变量中包含的地址，使其指向分配内存中的下一个有效整数。运算符在第 5 课 "使用表达式、语句和运算符" 中介绍。

第 12 至 16 行是一个 for 循环，用户在其中输入数字，这些数字随后使用第 15 行中的表达式存储在内存的连续位置中。在这里，基于零的偏移值（counter）被添加到指针，导致编译器生成指令，将用户输入的值插入到整数的下一个合适位置，而不会覆盖之前的值。第 19 和 20 行中的 for 循环同样用于显示前一个循环存储的那些值。

分配期间由 new 返回的原始指针地址需要在释放期间的 delete[] 调用中使用。由于 pointsToInts 中包含的值已被第 20 行中的运算符 ++ 修改，因此你在第 28 行对该地址调用 delete[] 之前，使用第 25 行中的运算符 -- 将指针带回原始位置（地址）。

## 在指针上使用 const 关键字

在第 3 课中，你了解到将变量声明为 const 可以有效确保变量的值在其生命周期内固定为初始化值。const 变量的值不能更改，因此不能用作左值。

指针也是变量，因此与变量相关的 const 关键字同样适用于指针。但是，指针是一种特殊的变量，因为它包含一个内存地址并用于修改该地址处的内存。因此，在涉及指针和常量时，你有以下组合：

- 指针中包含的地址是常量且不能更改，但该地址处的数据可以更改：

```
int daysInMonth = 30;
int* const pDaysInMonth = &daysInMonth;
*pDaysInMonth = 31; // OK! Data pointed to can be changed
int daysInLunarMonth = 28;
pDaysInMonth = &daysInLunarMonth; // Not OK! Cannot change address!
```

- 所指向的数据是常量且不能更改，但指针中包含的地址可以更改（即，指针也可以指向其他位置）：

```
int hoursInDay = 24;
const int* pointsToInt = &hoursInDay;
int monthsInYear = 12;
pointsToInt = &monthsInYear; // OK!
*pointsToInt = 13; // Not OK! Cannot change data being pointed to
int* newPointer = pointsToInt; // Not OK! Cannot assign const to non-
```

- 指针中包含的地址和所指向的值都是常量且不能更改（最严格的变体）：

```
int hoursInDay = 24;
const int* const pHoursInDay = &hoursInDay;
*pHoursInDay = 25; // Not OK! Cannot change data being pointed to
int daysInMonth = 30;
pHoursInDay = &daysInMonth; // Not OK! Cannot change address
```

这些不同形式的 const 在将指针传递给函数时特别有用。建议将函数参数声明为支持尽可能高（最严格）的 const 级别。这可以保护你的应用程序免受通过函数参数进行的意外修改。

### 提示

要轻松识别上述三种 const 情况，请从右向左阅读。

第一种情况是指向整数的常量指针：

```
int * const pointerCannotChange = &value;
```

第二种情况是指向常量整数的指针：

```
const int* pointedDataCannotChange = &value;
```

第三种情况是指向常量整数的常量指针：

```
const int* const ptrAndDataCannotChange = &value;
```

## 将指针传递给函数

使用指针是传递包含函数处理所需相关数据的内存空间的有效方法。共享的内存空间也可以返回操作的结果。




使用指针与函数时，重要的是要确保被调用的函数只能修改你希望它修改的参数——而不是其他参数。例如，一个以指针形式传入半径来计算圆面积的函数不应该被允许修改半径。你可以使用关键字 const 来控制函数被允许修改什么、不允许修改什么，如清单 8.10 所示。

### 输入

### 清单 8.10 在计算圆面积中使用 const 关键字

```
0: #include <iostream>
1: using namespace std;
2:
3: void CalcArea(const double* const ptrPi, // const pointer to const data
4:                 const double* const ptrRadius, // i.e. no changes allowed
5:                 double* const ptrArea) // can change data pointed to
6: {
7:     // check pointers for validity before using!
8:     if (ptrPi && ptrRadius && ptrArea)
9:         *ptrArea = (*ptrPi) * (*ptrRadius) * (*ptrRadius);
10: }
11:
12: int main()
13: {
14:     const double Pi = 3.1416;
15:
16:     cout << "Enter radius of circle: ";
17:     double radius = 0;
18:     cin >> radius;
19:
20:     double area = 0;
21:     CalcArea(&Pi, &radius, &area);
22:
23:     cout << "Area is = " << area << endl;
24:
25:     return 0;
26: }
```

### 输出

Enter radius of circle: 10.5
Area is = 346.361

### 分析

第 3 行和第 4 行演示了 `const` 的形式，其中 `ptrRadius` 和 `ptrPi` 均作为“指向常量数据的常量指针”提供，因此指针地址和所指向的数据都不能被修改。在第 5 行声明的 `ptrArea` 显然是用于存储输出的参数，因为指针中包含的值（地址）不能被修改，但所指向的数据可以。第 8 行展示了在使用函数的指针参数之前如何检查其有效性。你不希望函数计算面积，如果调用者不小心将 `NULL` 指针作为三个参数中的任何一个发送，因为这可能导致访问违规，随后引发应用程序崩溃。

## 数组与指针的相似之处

你是否认为清单 8.9 中的代码——指针使用基于零的索引递增以访问内存中的下一个整数——与数组的索引方式有太多相似之处？当你这样声明一个整数数组时：

```
int myNumbers[5];
```

你告诉编译器分配固定数量的内存来容纳五个整数，并给你一个指向该数组第一个元素的指针，该元素由你分配给数组变量的名称标识。换句话说，`myNumbers` 是指向第一个元素 `myNumbers[0]` 的指针。清单 8.11 突出了这种关联。

### 清单 8.11 演示数组变量是指向第一个元素的指针

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   // Static array of 5 integers
6:   int myNumbers[5];
7:
8:   // array assigned to pointer to int
9:   int* pointToNums = myNumbers;
10:
11:   // Display address contained in pointer
12:   cout << "pointToNums = 0x" << hex << pointToNums << endl;
13:
14:   // Address of first element of array
15:   cout << "&myNumbers[0] = 0x" << hex << &myNumbers[0] << endl;
16:
17:   return 0;
18: }
```

pointToNums = 0x004BFE8C
&myNumbers[0] = 0x004BFE8C

### 分析

这个简单的程序演示了数组变量可以赋值给相同类型的指针，如第 9 行所示，基本上证实了数组类似于指针。第 12 行和第 15 行演示了指针中存储的地址与数组中第一个元素（索引为 0）在内存中放置的地址相同。这个程序演示了数组是指向其第一个元素的指针。

如果你需要通过表达式 myNumbers[1] 访问第二个元素，也可以使用指针 pointToNums 并使用语法 *(pointToNums + 1) 来访问它。第三个元素在静态数组中通过使用 myNumbers[2] 访问，第三个元素在动态数组中通过使用语法 *(pointToNums + 2) 访问。

由于数组变量本质上是指针，因此应该可以使用你之前与指针一起使用的解引用运算符 (*) 来处理数组。同样，应该可以使用数组运算符 ([]) 来处理指针，如清单 8.12 所示。

### 输入

### 清单 8.12 使用解引用运算符 (*) 访问数组元素以及将数组运算符 ([]) 用于指针

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   const int ARRAY_LEN = 5;
6:
7:   // Static array of 5 integers, initialized
8:   int myNumbers[ARRAY_LEN] = {24, -1, 365, -999, 2011};
9:
10:// Pointer initialized to first element in array
11: int* pointToNums = myNumbers;
12:
13: cout << "Display array using pointer syntax, operator*" << endl;
14: for (int index = 0; index < ARRAY_LEN; ++index)
15:   cout << "Element " << index << " = " << *(myNumbers + index) << endl;
16: cout << "Display array using ptr with array syntax, operator[]" << endl;
17: for (int index = 0; index < ARRAY_LEN; ++index)
18:   cout << "Element " << index << " = " << pointToNums[index] << endl;
19:
20: return 0;
21: }
```

### 输出

```
Display array using pointer syntax, operator*
Element 0 = 24
Element 1 = -1
Element 2 = 365
Element 3 = -999
Element 4 = 2011
Display array using ptr with array syntax, operator[]
Element 0 = 24
Element 1 = -1
Element 2 = 365
Element 3 = -999
Element 4 = 2011
```

### 分析

该应用程序包含一个在第 8 行初始化为五个初始值的五个整数的静态数组。该应用程序使用两种替代方法显示此数组的内容——一种是在第 15 行使用数组变量 myNumbers 与间接运算符 (*)，另一种是在第 19 行使用指针变量与数组运算符 ([])。

因此，这个程序演示了数组 myNumbers 和指针 pointToNums 都表现出指针行为。换句话说，数组声明类似于在固定内存范围内操作的指针。请注意，你可以像在第 11 行那样将数组赋值给指针，但不能将指针赋值给数组。这是因为，就其本质而言，像 myNumbers 这样的数组是静态的，不能用作左值；myNumbers 不能被修改。

> **注意**
> 重要的是要记住，使用运算符 new 动态分配的指针仍然需要使用运算符 delete 来释放，即使你使用通常与静态数组一起使用的语法访问了数据。
> 如果你忘记这一点，你的应用程序会泄漏内存，这很不好。

## 使用指针时的常见编程错误

C++ 允许你动态分配内存，以便你可以优化和控制应用程序的内存消耗。与使用运行时环境（例如 C# 和 Java）的语言不同，C++ 不具备在不再需要内存资源时自动释放它们的垃圾回收器。使用指针管理内存资源的这种惊人控制力，伴随着大量犯错的机会。

### 内存泄漏

这可能是编程不佳的 C++ 应用程序中最常见的问题之一：运行时间越长，消耗的内存越多，系统变得越慢。内存泄漏通常发生在程序员未确保应用程序在内存块不再需要后，使用与 `new` 匹配的 `delete` 调用来释放动态分配的内存时。

由你——程序员——来确保所有分配的内存也由应用程序释放。绝不应该允许发生这样的事情：

```
int* pointToNums = new int[5]; // initial allocation
// use pointToNums
...
// forget to release using delete[] pointToNums;
...
// make another allocation and overwrite
pointToNums = new int[10]; // leaks the previously allocated memory
```

### 指向无效内存位置的指针

当你使用运算符 * 解引用指针以访问所指向的值时，你需要确保指针包含有效的内存位置，否则你的程序将要么崩溃，要么表现异常。虽然这听起来合乎逻辑，但无效指针是应用程序崩溃的相当常见的原因。指针可能因多种原因而无效，主要归因于糟糕的编程和内存管理。指针可能无效的典型情况在清单 8.13 中所示。

### 输入

### 清单 8.13 在使用指针存储布尔值的程序中存在不良的指针卫生习惯

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     // uninitialized pointer (bad)
6:     bool* isSunny;
7:
8:     cout << "Is it sunny (y/n)? ";
9:     char userInput = 'y';
10:    cin >> userInput;
11:
```




```cpp
12:     if (userInput == 'y')
13:     {
14:         isSunny = new bool;
15:         *isSunny = true;
16:     }
17:
18:     // isSunny contains invalid value if user entered 'n'
19:     cout << "Boolean flag sunny says: " << *isSunny << endl;
20:
21:     // delete being invoked also when new wasn't
22:     delete isSunny;
23:
24:     return 0;
25: }
```

### 输出

**第一次运行：**

天气晴朗吗 (y/n)? y
布尔标志 sunny 显示：1

**第二次运行：**

天气晴朗吗 (y/n)? n
<崩溃！>

### 分析

此示例包含故意编程的问题，用以解释糟糕的指针卫生习惯。如果编译器报错，请不要惊讶。请注意，内存在第 14 行被分配并赋值给指针，当用户按下 `y` 表示 yes 时，该操作有条件地执行。对于用户的所有其他输入，此 `if` 块不会执行，指针 `isSunny` 保持无效。因此，当用户在第二次运行中按下 `n` 时，应用程序会崩溃，因为 `isSunny` 包含一个无效内存地址，而在第 19 行解引用无效指针会导致问题。

同样，如第 22 所示，对尚未使用 `new` 分配的指针调用 `delete` 也是错误的。如果你有一个指针的副本，你只需要对其中一个调用 `delete`；你还需要避免指针副本到处漂浮。

一个更好的（即更安全、更稳定）程序版本是指针被初始化、在值有效时使用，并且仅在有效时只释放一次的版本。

## 悬空指针（也称为野指针或迷途指针）

请注意，任何有效指针在使用 `delete` 释放后都会变得无效。换句话说，即使清单 8.13 中有效的指针 `isSunny`，在第 22 行调用 `delete` 之后也会变得无效，并且在那之后不应再使用。

为了避免这个问题，一些程序员遵循在初始化指针或删除指针后将其赋值为 `NULL` 的惯例。他们还在使用解引用运算符之前，始终检查指针的有效性（通过与 `NULL` 比较）。

在学习了使用指针时出现的一些典型问题后，是时候纠正清单 8.13 中的错误代码了。请参见清单 8.14。

### 输入

### 清单 8.14 更安全的指针编程：清单 8.13 的更正

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   cout << "Is it sunny (y/n)? ";
6:   char userInput = 'y';
7:   cin >> userInput;
8:
9:   // declare pointer and initialize
10: bool * const isSunny = new bool;
11: *isSunny = true;
12:
13: if (userInput == 'n')
14:   *isSunny = false;
15:
16: cout << "Boolean flag sunny says: " << *isSunny << endl;
17:
18: // release valid memory
19: delete isSunny;
20:
21: return 0;
22: }
```

### 输出

**第一次运行：**

天气晴朗吗 (y/n)? y
布尔标志 sunny 显示：1

**下一次运行：**

天气晴朗吗 (y/n)? n
布尔标志 sunny 显示：0

（无论用户输入如何，均不会崩溃结束。）

### 分析

微小的重构使代码对所有用户输入组合都更安全。请注意，指针在第 10 行声明时被初始化为有效内存地址。在这里，你使用 const 来确保虽然被指向的数据可以被修改，但指针值（即包含的地址）保持固定且不可更改。你还在第 11 行将被指向的布尔值初始化为 true。这种数据初始化并不增加程序的稳定性，但增加了输出的可靠性。这些步骤确保指针在程序剩余部分中保持有效，并且对于每种用户输入组合，都在第 19 行被安全地删除。

## 检查使用 new 的分配请求是否成功

到目前为止的代码中，我们假设 new 将返回指向内存块的有效指针。确实，除非应用程序请求异常大量的内存，或者系统处于如此关键的状态以至于没有可用内存，否则 new 通常会成功。有些应用程序需要请求大块内存（例如，数据库应用程序）。因此，C++ 为你提供了两种可能的方法，以确保在使用指针之前它是有效的。默认方法——我们迄今一直使用的方法——是在分配不成功时抛出类型为 std::bad_alloc 的异常。异常会导致应用程序执行中断，除非你编写了异常处理程序，否则应用程序会以相当不优雅的方式结束，并显示错误消息“unhandled exception”。

异常在第 28 课“异常处理”中有详细说明。清单 8.15 让你一睹如何使用异常处理来检查失败的内存分配请求。如果此时异常处理似乎令人难以承受，请不要太担心：这里提及它仅是为了内存分配话题的完整性。你可以在阅读第 28 课后重新查看此示例。

### 输入

### 清单 8.15 处理异常并在 new 失败时优雅退出

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: // remove the try-catch block to see this application crash
4: int main()
5: {
6:   try
7:   {
8:     // Request a LOT of memory!
9:     int* pointsToManyNums = new int [0x1fffffff];
10:    // Use the allocated memory
11:
12:         delete[] pointsToManyNums;
13:     }
14:     catch (bad_alloc)
15:     {
16:         cout << "Memory allocation failed. Ending program" << endl;
17:     }
18:     return 0;
19: }
```

### 输出

内存分配失败。正在结束程序

### 分析

此程序在你的计算机上可能执行结果不同。我的环境无法成功分配 536,870,911 个整数所需的空间！如果没有异常处理程序（第 14 至 17 行的 `catch` 块），程序将不会优雅地结束。你可以通过注释第 6 行和第 14 行，来尝试在没有异常处理程序的情况下观察程序的行为。当使用 Microsoft Visual Studio 构建的调试模式二进制文件时，程序执行会产生如图 8.2 所示的输出。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_222_0.png)

**图 8.2** 清单 8.15 中在没有异常处理的情况下程序崩溃（使用 MSVC 编译器的调试构建）。

因此，异常处理 `try-catch` 构造有助于应用程序在告知用户内存分配问题阻碍正常执行后，进行受控退出。

对于那些不想依赖异常的人，有一种称为 `new(nothrow)` 的 `new` 变体。当分配请求失败时，此变体不会抛出异常；相反，它会导致运算符 `new` 返回 `NULL`。因此，被赋值的指针可以在使用前针对 NULL 检查其有效性。请参见清单 8.16。

### 输入

### 清单 8.16 使用 new (nothrow)，分配失败时返回 NULL

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     // Request LOTS of memory space, use nothrow
6:     int* pointsToManyNums = new(nothrow) int [0x1fffffff];
7:
8:     if (pointsToManyNums) // check pointsToManyNums != NULL
9:     {
10:        // Use the allocated memory
11:        delete[] pointsToManyNums;
12:     }
13:     else
14:        cout << "Memory allocation failed. Ending program" << endl;
15:
16:    return 0;
17: }
```

### 输出

内存分配失败。正在结束程序

### 分析

清单 8.16 与清单 8.15 具有相同的功能，只是在第 6 行使用了 new (nothrow)。由于此 new 变体在内存分配失败时返回 NULL，你在第 8 行使用前检查指针。这两种 new 变体都很好，选择权在你。

## 指针编程最佳实践

在应用程序中使用指针时，你需要牢记一些基本规则。

| 应做 | 不应做 |
|----|-------|
| **应做** 始终初始化指针变量，否则它们将包含垃圾值。这些垃圾值会被解释为你的应用程序无权访问的地址位置。如果在变量声明期间无法将指针初始化为 `new` 返回的有效地址，请初始化为 `NULL`。<br><br>**应做** 确保你的应用程序以这种方式编程：仅在指针有效性得到保证时使用指针，否则你的程序可能会崩溃。<br><br>**应做** 记得使用 `delete` 释放使用 `new` 分配的内存，否则你的应用程序会泄漏内存并降低系统性能。 | **不应做** 在使用 `delete` 释放内存块或指针后访问该内存块或使用该指针。<br><br>**不应做** 对同一内存地址多次调用 `delete`。<br><br>**不应做** 在使用完分配的内存块后忘记调用 `delete` 而导致内存泄漏。 |

## 什么是引用？




引用是变量的别名。当你声明一个引用时，需要将其初始化为一个变量。因此，使用引用变量只是访问被引用变量中存储数据的另一种方式。

你通过使用引用运算符 (&) 来声明引用，如下面的语句所示：
VarType original = Value;
VarType& referenceVariable = original;

要进一步了解如何声明引用并使用它们，请参阅清单 8.17。

## 清单 8.17 演示引用是所赋值的别名

### 输入

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   int original = 30;
6:   cout << "original = " << original << endl;
7:   cout << "original is at address: " << hex << &original << endl;
8:
9:   int& ref1 = original;
10:  cout << "ref1 is at address: " << hex << &ref1 << endl;
11:
12:  int& ref2 = ref1;
13:  cout << "ref2 is at address: " << hex << &ref2 << endl;
14:  cout << "Therefore, ref2 = " << dec << ref2 << endl;
15:
16:  return 0;
17: }
```

### 输出

original = 30
original is at address: 0099F764
ref1 is at address: 0099F764
ref2 is at address: 0099F764
Therefore, ref2 = 30

### 分析

输出表明，引用——无论是像第 9 行那样初始化为原始变量，还是像第 12 行那样初始化为另一个引用——都指向内存中原始变量所在的同一位置。因此，引用是真正的别名；也就是说，引用只是 original 的另一个名称。在第 14 行使用 ref2 显示的值与第 6 行 original 的值相同，因为 ref2 是 original 的别名，并且位于内存中的同一位置。

## 什么使引用有用？

引用使你能够操作它们初始化时所指向的内存位置。这使得引用在编写函数时特别有用。如你在第 7 课“使用函数组织代码”中所学，一个典型的函数声明如下：

```
ReturnType DoSomething(Type parameter);
```

函数 `DoSomething()` 的调用方式如下：

```
ReturnType result = DoSomething(argument); // function call
```

这段代码会导致参数被复制到 `parameter` 中，然后由函数 `DoSomething()` 使用。如果相关参数占用大量内存，此代码步骤可能会产生开销。理想情况下，你可以避免或消除复制步骤，并使函数能够直接在调用者的栈上的数据上操作。引用正好可以做到这一点。

没有复制步骤的函数版本如下：

```
ReturnType DoSomething(Type& parameter) // note the reference&
{
    // ...code
    return value;
}
```

该函数的调用方式如下：

```
ReturnType result = DoSomething(argument);
```

由于参数是按引用传递的，`parameter` 不是 `argument` 的副本，而是其别名，类似于清单 8.17 中的 `ref1`。此外，接受引用参数的函数可以选择使用引用参数返回值。

### 注意

自 C++17 起，复制省略已得到保证。要了解这意味着什么，让我们再次审视这段代码：

```
ReturnType result = DoSomething(argument);
```

在正常情况下，函数 DoSomething() 的返回值会被复制到 result 中。这是一个不必要的步骤，如果 ReturnType 例如是一个数据库表，这一步可能代价高昂。自 C++17 起，此类不必要的复制步骤默认会被省略（即消除）。

请参阅清单 8.18，了解函数如何使用引用而不是返回值。

## 清单 8.18 通过引用参数返回平方值的函数

### 输入

```
0: #include <iostream>
1: using namespace std;
2:
3: void Square(int& number)
4: {
5:     number *= number;
6: }
7:
8: int main()
9: {
10:    cout << "Enter a number you wish to square: ";
11:   int number = 0;
12:   cin >> number;
13:
14:   Square(number);
15:   cout << "Square is: " << number << endl;
16:
17:   return 0;
18: }
```

### 输出

Enter a number you wish to square: 5
Square is: 25

### 分析

执行平方运算的函数位于第 3 至 6 行。请注意，它如何将要平方的数作为引用参数接受并返回结果。如果你忘记将参数 number 标记为引用，结果将无法到达调用函数 main()，因为 Square() 将在 number 的局部副本上执行操作，该副本在函数退出时被销毁。通过使用引用，你确保 Square() 在 main() 中定义 number 的同一地址空间内操作。因此，即使函数 Square() 已退出，操作的结果在 main() 中仍然可用。

在此示例中，Square() 修改调用者发送的 number。如果你需要两个值——原始值和平方值——可以让函数接受两个参数：一个包含输入，另一个提供平方值。

## 在引用上使用关键字 const

你可能需要一些不允许更改被引用原始变量值的引用。在声明此类引用时使用 `const` 就是实现此目的的方法：

```
int original = 30;
const int& constRef = original;
constRef = 40; // Not allowed: can't change value in original
int& ref2 = constRef; // Not allowed: ref2 is not const
const int& constRef2 = constRef; // OK, similar types
```

## 将参数按引用传递给函数

引用的主要优势之一是，它们允许被调用的函数在未从调用函数复制的参数上操作，从而带来显著的性能提升。然而，由于被调用的函数直接在调用函数的栈上使用参数操作，因此通常需要确保被调用的函数不能更改调用者端变量的值。定义为 `const` 的引用可以帮助你做到这一点，如清单 8.19 所示。`const` 引用参数不能用作左值，因此任何尝试对其赋值的行为都会导致编译失败。

## 清单 8.19 使用 `const` 引用确保调用函数无法修改按引用发送的值

### 输入

```
0: #include <iostream>
1: using namespace std;
2:
3: void Square(const int& number, int& result)
4: {
5:     result = number*number;
6: }
7:
8: int main()
9: {
10:    cout << "Enter a number you wish to square: ";
11:   int number = 0;
12:   cin >> number;
13:
14:   int square = 0;
15:   Square(number, square);
16:   cout << "Square of " << number << " = " << square << endl;
17:
18: return 0;
19: }
```

### 输出

Enter a number you wish to square: 27
Square of 27 = 729

### 分析

与清单 8.18 中的程序不同（在该程序中，发送要平方数值的变量也保存了结果），此程序使用两个变量：一个用于发送要平方的数值，另一个用于保存操作结果。为确保发送的数值不能被修改，它已使用 `const` 关键字标记为 `const` 引用，如第 3 行所示。这会自动将参数 `number` 变为输入参数——即其值不可修改的参数。

作为实验，你可以修改第 5 行，使用清单 8.18 中所示的相同逻辑返回平方值：

```
number *= number;
```

现在你肯定会遇到一个编译错误，告诉你无法修改 `const` 值。因此，`const` 引用表示参数是输入参数，并确保其值不可修改。乍看之下这可能微不足道，但在多程序员环境中，编写第一个版本的人可能与增强它的人不同，使用 `const` 引用将提高程序的质量。

## 总结

在本课中，你学习了指针和引用。你学习了如何使用指针访问和操作内存，以及它们如何协助动态内存分配。你学习了运算符 `new` 和 `delete`，它们可用于为元素分配内存。你了解到它们的变体 `new[]` 和 `delete[]` 可帮助你为数据数组分配内存。你了解了指针编程和动态分配中的陷阱，并发现释放动态分配的内存对于避免内存泄漏至关重要。引用是别名，在将参数传递给函数时，它们是使用指针的强大替代方案，因为引用保证是有效的。你学习了在使用指针和引用时的"`const` 正确性"，并希望今后在声明函数时，尽可能在参数中使用最严格的 `const` 级别。

## 问答

Q. 为什么要进行动态分配，而可以使用无需担心释放的静态数组呢？




A. 静态数组具有固定大小，当应用程序需要更多内存时不会自动扩展，当应用程序需要更少内存时也不会自动优化。这就是动态内存分配发挥作用的地方。

Q. 我有两个指针：

```
int* pointToAnInt = new int;
int* pCopy = pointToAnInt;
```

我不是应该同时对两者都调用 delete 来确保所用内存被释放吗？

A. 这样做是错误的。你只允许对 new 返回的地址调用一次 delete。此外，你理应避免让两个指针指向同一地址，因为对其中任何一个执行 delete 会使另一个失效。你的程序也不应以这种方式编写，以至于对所用指针的有效性存在任何不确定性。

Q. 我何时应该使用 new (nothrow) ？

A. 如果你不想处理异常 std::bad_alloc，可以使用 operator new 的 nothrow 版本，当请求的分配失败时它会返回 NULL。如果使用 nothrow 版本，请记得通过与 NULL 比较来检查指针的有效性。

Q. 我可以使用以下两种方法之一来调用计算面积的函数：

```
void CalculateArea (const double* const ptrRadius, double* const ptrA
```

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_230_0.png)

```
void CalculateArea (const double& radius, double& area);
```

我应该偏好哪个变体？

A. 使用后者，即使用引用的那个，因为引用不能是无效的，而指针可以是。此外，它更简单。

Q. 我有一个指针：

```
int number = 30;
const int* pointToAnInt = &number;
```

**我明白由于 const 声明，我不能使用指针 pointToAnInt 来更改 number 的值。我可以将 pointToAnInt 赋值给一个非 const 指针，然后用它来操作整数 number 中包含的值吗？**

A. 不，你不能更改指针的 const-correctness：

```
int* pAnother = pointToAnInt; // error
```

Q. 我为什么要费心将值按引用传递给函数？

A. 只要这不会对你的程序性能产生太大影响，你就不需要这样做。但是，如果你的函数参数接受的对象相当“重”（即占用字节较多），那么按值传递将是一项相当昂贵的操作。使用引用会使你的函数调用在效率上高得多。请记住大量使用 const，除非函数需要将结果存储在变量中。

## Q. 这两个声明有什么区别？

```
int myNumbers[100];
int* myArrays[100];
```

A. myNumbers 是一个整数数组——也就是说，myNumbers 是指向存储 100 个整数的内存位置的指针，并指向索引 0 处的第一个整数。它是以下内容的静态替代方案：

```
int* myNumbers = new int [100]; // dynamically allocated array
// use myNumbers
delete[] myNumbers;
```

另一方面，myArrays 是一个包含 100 个指针的数组，其中每个指针都能指向一个整数或一个整数数组。

## 研习

Workshop 提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你有机会运用所学知识。在查看附录 E 中的答案之前，请先尝试回答测验和练习问题，并确保你理解答案后再继续下一课。

## 测验

- 1. 为什么不能将 const 引用赋值给非 const 引用？
- 2. new 和 delete 是函数吗？
- 3. 指针变量中包含的值的性质是什么？
- 4. 你会使用什么运算符来访问指针所指向的数据？

## 练习

- 1. 执行以下语句时会显示什么：

```
0: int number = 3;
1: int* pNum1 = &number;
2: *pNum1 = 20;
3: int* pNum2 = pNum1;
4: number *= 2;
5: cout << *pNum2;
```

- 2. 以下三个重载函数之间有什么相似之处和区别：

```
int DoSomething(int num1, int num2);
int DoSomething(int& num1, int& num2);
int DoSomething(int* pNum1, int* pNum2);
```

- 3. 你将如何更改练习 1 中第 1 行的 pNum1 声明，以使第 3 行的赋值无效？（提示：这与确保 pNum1 不能更改所指向的数据有关。）

- 4. BUG BUSTERS：这段代码有什么问题？

```
#include <iostream>
using namespace std;
int main()
{
    int* pointToAnInt = new int;
    pointToAnInt = 9;
    cout << "The value at pointToAnInt : " << *pointToAnInt;
    delete pointToAnInt;
    return 0;
}
```

- 5. BUG BUSTERS：这段代码有什么问题？

```
#include <iostream>
using namespace std;
int main()
{
    int* pointToAnInt = new int;
    int* pNumberCopy = pointToAnInt;
    *pNumberCopy = 30;
    cout << *pointToAnInt;
    delete pNumberCopy;
    delete pointToAnInt;
    return 0;
}
```

- 6. 当练习 5 中的程序被修正后，其输出是什么？

# 第二部分：面向对象 C++ 编程基础

## 第 9 课。类和对象

到目前为止，你已经探索了从 `main()` 开始执行、包含局部和全局变量及常量，并将执行逻辑组织为接受参数并返回值的函数模块的简单程序。到目前为止的编程风格是过程式的，你还没有见过面向对象的方法。在本课中，你将开始使用 C++ 学习面向对象编程的基础知识。

在本课中，你将学习

- 什么是类和对象
- 类如何帮助你将数据与操作这些数据的函数整合在一起
- 构造函数、拷贝构造函数和析构函数
- 什么是移动构造函数
- 面向对象的封装和抽象概念
- `this` 指针是什么
- 什么是 `struct` 以及它与类有何不同

### 类和对象的概念

想象你正在编写一个模拟人类（比如你自己）的程序。这个人类需要拥有身份，包括姓名、出生日期、出生地和性别——这些信息使人与众不同。此外，人类还应该能够执行某些功能，例如说话和自我介绍等。因此，人类可以如图 9.1 所示进行建模。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_235_0.png)

### 人类

### 数据

- 性别
- 出生日期
- 出生地
- 姓名

### 方法

- IntroduceSelf()
- ...

图 9.1 人类的广泛表示。

要在程序中模拟人类，你需要一种构造，它能让你将定义人类的属性（数据）和人类可以执行的活动（函数）组合在一起，并使用可用的属性。这种构造称为类。

### 声明类

你通过使用关键字 `class` 后跟类名，然后是一个语句块 `{ ... }` 来声明类，该块用花括号括起一组成员属性和成员函数，并以分号 (;) 结束。

类声明告诉编译器有关类及其属性的信息。仅声明类本身并不会对程序的执行产生影响，因为类需要像函数一样被调用才能使用。

模拟人类的类如下所示（暂时忽略语法上的不足之处）：

```
class Human
{
    // Member attributes:
    string name;
    string dateOfBirth;
    string placeOfBirth;
    string gender;

    // Member functions:
    void Talk(string textToTalk);
    void IntroduceSelf();
    ...
};
```

不用说，IntroduceSelf() 使用 Talk() 以及类 Human 中分组的某些数据属性。因此，在关键字 class 中，C++ 提供了一种强大的方式来创建你自己的数据类型，允许你封装属性和使用这些属性的函数。类的所有属性——在此例中为 name、dateOfBirth、placeOfBirth 和 gender——以及其中声明的所有函数——即 Talk() 和 IntroduceSelf()——都称为类 Human 的成员。

封装，即能够逻辑上对数据及其操作函数进行分组的能力，是面向对象编程的重要属性。

> **注意**
> 
> 你可能经常会遇到“方法”这一术语。方法本质上是类的成员函数。

### 对象作为类的实例

类就像蓝图，仅声明类本身对程序执行没有影响。类在程序执行时的现实体现是对象。要使用类的功能，你通常会创建该类的一个实例，称为对象。你使用该对象来访问其成员方法和属性。

创建类型为 class Human 的对象类似于创建另一种类型（例如 double）的实例：

```
double pi = 3.1415; // a variable of type double
Human firstMan; // firstMan: an object of class Human
```

或者，你可以像对待另一种类型（例如 int）一样，使用 new 动态创建类 Human 的实例：

```
int* pointsToNum = new int; // an integer allocated dynamically
delete pointsToNum; // de-allocating memory when done using
Human* firstWoman = new Human(); // dynamically allocated Human
delete firstWoman; // de-allocating memory





## 使用点运算符 (.) 访问成员

人类的一个例子是亚当——一名男性，1991 年出生于加利福尼亚州。你可以创建一个名为 `firstMan` 的实例，如下所示：

```
Human firstMan; // an instance i.e. object of Human
```

就像类 `Human` 的每个实例一样，`firstMan` 具有诸如 `dateOfBirth` 之类的属性，可以使用点运算符 (.) 访问：

```
firstMan.dateOfBirth = "1991";
```

这是因为属性 `dateOfBirth` 属于类 `Human`；它是其蓝图的一部分，如类声明所示。只有在对象被实例化后，该属性才在现实中存在——也就是说，在运行时。点运算符 (.) 帮助你访问对象的属性。方法（例如 `IntroduceSelf()`）也是如此：

```
firstMan.IntroduceSelf();
```

如果你有一个指向类 `Human` 实例的指针 `firstWoman`，你可以使用指针运算符 (->) 访问成员（如下一节所述），或者使用间接运算符 (*) 在点运算符之后引用对象：

```
Human* firstWoman = new Human();
firstWoman->IntroduceSelf(); // same as (*firstWoman).IntroduceSelf();
```

### 注意

> 命名约定继续适用。类名和成员函数使用 Pascal 命名法声明（例如，`IntroduceSelf()`）。类成员属性使用 camel 命名法（例如，`dateOfBirth`）。

> 当你实例化类的对象时，你会声明一个带有该类类型的变量。因此，你使用 camel 命名法，这与你迄今为止用于变量名的命名法一致（例如，`firstMan`）。

## 使用指针运算符 (->) 访问成员

如果对象已使用 `new` 在自由存储区上实例化，或者你有一个指向对象的指针，则使用指针运算符 (->) 访问成员属性和函数：

```
Human* firstWoman = new Human();
firstWoman->dateOfBirth = "1993";
firstWoman->IntroduceSelf();
delete firstWoman;
```

清单 9.1 展示了类 `Human` 的可编译形式，其中包含新关键字 `public:`。

## 清单 9.1 可编译的类 Human

### 输入

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class Human
5: {
6: public:
7: string name;
8: int age;
9:
10: void IntroduceSelf()
11: {
12: cout << "I am " + name << " and am ";
13: cout << age << " years old" << endl;
14: }
15: };
16:
17: int main()
18: {
19: // An object of class Human with attribute name as "Adam"
20: Human firstMan;
21: firstMan.name = "Adam";
22: firstMan.age = 30;
23:
24: // An object of class Human with attribute name as "Eve"
25: Human firstWoman;
26: firstWoman.name = "Eve";
27: firstWoman.age = 28;
28:
29: firstMan.IntroduceSelf();
30: firstWoman.IntroduceSelf();
31: }
```

### 输出

我是亚当，30 岁
我是夏娃，28 岁

### 分析

第 4 到 15 行演示了基本的 C++ 类 Human。请注意类 Human 的结构以及该类在 main() 中的使用方式。该类包含两个成员变量：第 7 行的类型为 `string` 的 `name` 和第 8 行的类型为 `int` 的 `age`。它还包含第 10 到 14 行的函数（也称为方法）`IntroduceSelf()`。`main()` 中的第 20 行和第 25 行分别实例化了类 `Human` 的两个对象，名为 `firstMan` 和 `firstWoman`。在这些对象实例化之后的行中，通过使用点运算符设置对象 `firstMan` 和 `firstWoman` 的成员变量。请注意，第 29 行和第 30 行在两个对象上调用相同的 `IntroduceSelf()`，以在输出中创建两个不同的行。从某种意义上说，该程序演示了对象 `firstMan` 和 `firstWoman` 如何是由类 `Human` 定义的抽象类型的独特且各自不同的现实世界代表。

你注意到第 6 行的关键字 `public` 了吗？是时候学习那些帮助你保护类中应对使用者隐藏的属性的特性了。

## 关键字 `public` 和 `private`

信息可以分为至少两类：你不介意让 `public` 知道的数据和属于 `private` 的数据。性别是大多数人可能不介意分享的信息的一个例子。然而，收入可能是一件私事。

C++ 允许你将类属性和方法建模为 public 或 private。公有类成员可以由任何持有该类对象的人使用。私有类成员只能在类内部（或其“友元”）中使用。C++ 关键字 `public` 和 `private` 帮助你作为类的设计者决定类的哪些部分可以从外部调用——例如，从 `main()`——哪些部分不能。

将属性或方法标记为 `private` 的能力对你作为程序员有什么优势？请考虑类 `Human` 的声明，特别是成员属性 `age`：

```
class Human
{
private:
    // Private member data:
    int age;
    string name;

public:
    int GetAge()
    {
        return age;
    }

    void SetAge(int humansAge)
    {
        age = humansAge;
    }

    // ...Other members and declarations
};
```

假设有一个名为 `eve` 的 `Human` 实例：

```
Human eve;
```

当此实例的用户尝试访问成员 `age` 时：

```
cout << eve.age; // compile error
```

该用户会得到类似于 "Error: `Human::age`—cannot access private member declared in class `Human`" 的编译错误。了解 `age` 的唯一允许方式是通过类 `Human` 提供的公有方法 `GetAge()` 来请求它，该方法以类程序员认为适合共享 `age` 的方式实现：

```
cout << eve.GetAge(); // OK
```

`GetAge()` 让类 `Human` 的程序员有机会知道何时正在查询 `age`，并以合适的方式共享它。换句话说，C++ 允许类控制它想要暴露哪些属性以及如何暴露它们。如果类 `Human` 没有实现 `GetAge()` 公有成员方法，那么该类将实际上确保用户根本无法查询 `age`。本课后面将解释的情况中，此功能可能很有用。

请注意，`Human::age` 也不能直接赋值：

```
eve.age = 22; // compile error
```

设置年龄的唯一允许方式是通过方法 `SetAge()`：

```
eve.SetAge(22); // OK
```

这有许多优势。`SetAge()` 的当前实现除了直接设置成员变量 `Human::age` 之外什么也不做。但是，你可以使用 `SetAge()` 来验证正在设置的 `age` 既非零也不是负数，从而验证外部输入：

```
class Human
{
private:
    int age;

public:
    void SetAge(int humansAge)
    {
        if (humansAge > 0)
            age = humansAge;
    }
};
```

因此，C++ 使类的设计者能够控制类的数据属性如何被访问和操作。

## 通过关键字 `private` 抽象数据

C++ 使你能够通过关键字 `private` 决定哪些信息对外部世界不可访问（即在类外不可用）。同时，它允许你通过声明为 `public` 的方法来控制对甚至声明为 `private` 的信息的访问。因此，你的类实现可以抽象出类外部的类和函数不需要访问的成员信息。

回到与 `Human::age` 作为私有成员相关的示例，你知道即使在现实中，许多人也不喜欢透露自己的真实年龄。如果要求类 `Human` 报告比当前年龄小两岁的年龄，它可以通过公有函数 `getAge()` 轻松实现，该函数使用 `Human::age` 参数，将其减去两，并提供结果，如清单 9.2 所示。

## 清单 9.2 将真实 `age` 对用户抽象并报告较年轻 `age` 的类 `Human` 模型

### 输入

```
0: #include <iostream>
1: using namespace std;
2:
3: class Human
4: {
5: private:
6: // Private member data:
7: int age;
8:
9: public:
10: void SetAge(int inputAge)
11: {
12: age = inputAge;
13: }
14:
15: // Human lies about his / her age (if over 30)
16: int GetAge()
17: {
18: if (age > 30)
19: return (age - 2);
20: else
21: return age;
22: }
23: };
24:
25: int main()
```





```
26: {
27:     Human firstMan;
28:     firstMan.SetAge(35);
29:
30:     Human firstWoman;
31:     firstWoman.SetAge(22);
32:
33:     cout << "Age of firstMan " << firstMan.GetAge() << endl;
34:     cout << "Age of firstWoman " << firstWoman.GetAge() << endl;
35:
36:     return 0;
37: }
```

## 输出

Age of firstMan 33
Age of firstWoman 22

## 分析

注意第16行中的公共方法 `Human::GetAge()`。由于私有整数 `Human::age` 中包含的实际年龄不可直接访问，外部用户查询类 `Human` 对象的属性 `age` 的唯一途径是通过方法 `GetAge()`。因此，`Human::age` 中保存的实际年龄对外部世界进行了抽象。确实，我们的 `Human` 会撒谎说自己的年龄，`GetAge()` 会为所有年龄超过30岁的人返回一个减小的值，如第18至21行所示。

抽象是面向对象语言中的一个重要概念。它使程序员能够决定类的哪些属性只需为类及其成员所知，而类外部的任何人（除了声明为其"友元"的那些人）都无法访问。

## 构造函数

`构造函数` 是在类实例化期间调用以构建对象的特殊函数（或方法）。与函数一样，构造函数也可以重载。

### 声明和实现构造函数

构造函数是一个特殊函数，它使用类名并不返回值。因此，类 `Human` 将有一个像这样声明的构造函数：

```
class Human
{
public:
    Human(); // declaration of a constructor
};
```

此构造函数可以在类内部内联实现，也可以在类声明外部实现。类内部的实现（也称为定义）如下所示：

```
class Human
{
public:
    Human()
    {
        // constructor code here
    }
};
```

一种允许在类声明之外定义构造函数的变体如下所示：

```
class Human
{
public:
    Human(); // constructor declaration
};

// constructor implementation (definition)
Human::Human()
{
    // constructor code here
}
```

### 注意

> `::` 被称为作用域解析运算符。例如，`Human::dateOfBirth` 指的是在类 `Human` 作用域内声明的变量 `dateOfBirth`。请注意，`::dateOfBirth` 指的是全局作用域中另一个同名变量 `dateOfBirth`。

### 何时以及如何使用构造函数

构造函数在对象创建期间始终被调用，即在构建类的实例时。这使得构造函数成为初始化类成员变量（如整数、指针等）到你选择的值的完美位置。请再次查看清单9.2。请注意，如果你忘记使用 `setAge()`，整数变量 `Human::age` 可能包含未知值，因为该变量未被初始化。（尝试注释掉第28行和第31行。）清单9.3使用构造函数实现了类 `Human` 的一个更好版本，其中变量 `age` 已被初始化。

### 输入

### 清单9.3 使用构造函数初始化类成员变量

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class Human
5: {
6: private:
7: string name;
8: int age;
9:
10: public:
11: Human() // constructor
12: {
13: age = 1; // initialization
14: cout << "Constructed an instance of class Human" << endl;
15: }
16:
17: void SetName (string humansName)
18: {
19: name = humansName;
20: }
21:
22: void SetAge(int humansAge)
23: {
24: age = humansAge;
25: }
26:
27: void IntroduceSelf()
28: {
29: cout << "I am " + name << " and am ";
30: cout << age << " years old" << endl;
31: }
32: };
33:
34: int main()
35: {
36: Human firstWoman;
37: firstWoman.SetName("Eve");
38: firstWoman.SetAge (28);
39:
40: firstWoman.IntroduceSelf();
41: }
```

### 输出

Constructed an instance of class Human
I am Eve and am 28 years old

### 分析

在输出中，你会看到一行指示对象构造的内容。现在，请查看在第34至41行中定义的 `main()`。你会看到，输出的第一行是由第36行中创建（构建）的对象 `firstWoman` 产生的。第11至15行中的构造函数 `Human::Human()` 包含 `cout` 语句，这有助于产生此输出。请注意，构造函数将整数 `age` 初始化为零。如果你在新构建的对象上忘记使用 `SetAge()`，你可以放心，构造函数将确保变量 `age` 中包含的值不是随机整数，而是确定的1。

### 注意

> 不带参数调用的构造函数称为 **默认构造函数**。编程默认构造函数是可选的。
> 
> 如果你不编程任何构造函数，如清单9.1所示，编译器会为你创建一个。（它会构建成员属性，但不会将 `int` 等旧式平凡数据类型初始化为任何特定值。）

## 重载构造函数

构造函数可以像函数一样重载。因此，你可以编写一个要求 `Human` 在实例化时以名称作为参数的构造函数，例如：

```
class Human
{
public:
    Human()
    {
        // default constructor code here
    }

    Human(string humansName)
    {
        // overloaded constructor code here
    }
};
```

清单9.4演示了在创建类 `Human` 对象时应用重载构造函数，并在构造时提供名称。

### 输入

### 清单9.4 具有多个构造函数的 Human 类

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3: 
4: class Human
5: {
6: private:
7: string name;
8: int age;
9: 
10: public:
11: Human() // default constructor
12: {
13: age = 0; // initialized to ensure no junk value
14: cout << "Default constructor: name and age not set" << endl;
15: }
16: 
17: Human(string humansName, int humansAge) // overloaded
18: {
19: name = humansName;
20: age = humansAge;
21: cout << "Overloaded constructor creates ";
22: cout << name << " of " << age << " years" << endl;
23: }
24: };
25: 
26: int main()
27: {
28: Human firstMan; // use default constructor
29: Human firstWoman("Eve", 20); // use overloaded constructor
30: }
```

### 输出

Default constructor: name and age not set
Overloaded constructor creates Eve of 20 years

### 分析

第26至30行中的 `main()` 非常简洁，创建了类 `Human` 的两个实例。`firstMan` 使用默认构造函数，而 `firstWoman` 使用重载构造函数，该构造函数在实例化时提供名称和年龄。输出仅是对象构造的结果！你可能会意识到，如果类 `Human` 选择不支持默认构造函数，`main()` 将别无选择，只能使用重载构造函数来构建 `Human` 的每个对象，该构造函数将名称和年龄作为先决条件——这使得在不提供名称或年龄的情况下创建人类变得不可能。

> **提示**
> 
> 你可以选择不实现默认构造函数，以强制对象实例化使用重载构造函数所需的参数，如下一节所述。

## 没有默认构造函数的类

在清单9.5中，了解没有默认构造函数的类 `Human` 如何强制将名称和年龄作为实例化对象的先决条件。

### 输入

### 清单9.5 具有重载构造函数且无默认构造函数的类

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class Human
5: {
6:   private:
7:     string name;
8:     int age;
9:
10:   public:
11:     Human(string humansName, int humansAge)
12:     {
13:       name = humansName;
14:       age = humansAge;
15:       cout << "Overloaded constructor creates " << name;
16:       cout << " of age " << age << endl;
17:     }
18:
19:     void IntroduceSelf()
20:     {
21:       cout << "I am " << name << " and am ";
22:       cout << age << " years old" << endl;
23:     }
24: };
```





```
25:
26: int main()
27: {
28:   Human firstMan("Adam", 25);
29:   Human firstWoman("Eve", 28);
30:
31:   firstMan.IntroduceSelf();
32:   firstWoman.IntroduceSelf();
33:   return 0;
34: }
```

## Output

Overloaded constructor creates Adam of age 25
Overloaded constructor creates Eve of age 28
I am Adam and am 25 years old
I am Eve and am 28 years old

## Analysis

这个版本的类 Human 只有一个构造函数，它接受一个 string 和一个 int 作为输入参数（参见第 11 行）。没有可用的默认构造函数，而且由于存在重载构造函数，C++ 编译器不会为你生成默认构造函数。因此你不能这样创建类 Human 的对象：

```
Human firstMan; // error - no default constructor available
```

这个示例还演示了在实例化时设置名称和年龄来创建类 Human 对象的能力，并且之后无法更改它们。这是因为 Human 的 name 属性存储为私有变量。Human::name 不能被 main() 或任何不是类 Human 成员的实体访问或修改。换句话说，类 Human 的用户被重载构造函数强制为她创建的每个对象指定一个名称（和年龄），之后不允许更改该名称。这很好地模拟了现实场景，你不觉得吗？你出生时就被命名了；人们可以知道你的名字，但除了你之外，没有人有权更改它。

## 带默认值的构造函数参数

就像函数可以指定默认参数值一样，构造函数也可以。以下代码显示的是清单 9.5 中第 11 行构造函数的略微修改版本，其中 age 参数的默认值为 25：

```
class Human
{
private:
  string name;
  int age;

public:
// overloaded constructor (no default constructor)
Human(string humansName, int humansAge = 25)
{
    name = humansName;
    age = humansAge;
    cout << "Overloaded constructor creates " << name;
    cout << " of age " << age << endl;
}
// ... other members
};
```

这样的类可以这样实例化：

```
Human adam("Adam"); // adam.age is assigned a default value 25
Human eve("Eve", 18); // eve.age is assigned 18 as specified
```

## 注意

请注意，默认构造函数是可以不带参数实例化的构造函数。下面所示的带有两个参数且两个参数都有默认值的构造函数，因此是默认构造函数：

```
class Human
{
    private:
    string name;
    int age;

    public:
    // default values for both parameters
    Human(string humansName = "Adam", int humansAge = 25)
    {
        name = humansName;
        age = humansAge;
        cout << "Overloaded constructor creates ";
        cout << name << " of age " << age;
    }
};
```

类 Human 仍然可以不带参数实例化：

```
Human adam; // Human takes default name "Adam", age 25
```

## 带初始化列表的构造函数

你已经看到构造函数在初始化成员变量方面有多有用。初始化成员的另一种方法是使用初始化列表。清单 9.5 中使用初始化列表的构造函数变体如下所示：

```
class Human
{
private:
    string name;
    int age;
public:
    // two parameters to initialize members age and name
    Human(string humansName, int humansAge)
    {
        :name("Constructed"), age(humansAge)
        cout << "Constructed" << " human called " << name;
        cout << ", " << age << " years old" << endl;
    }
    // ... other class members
};
```

因此，初始化列表的特征是：在括号（(...)）中包含的参数声明后跟一个冒号（:），然后是单个成员变量及其初始化值。这个初始化值可以是 humansName 这样的参数，甚至可以是固定值。初始化列表在用特定参数调用基类构造函数时也很有用。这些将在第 10 课“实现继承”中再次讨论。

你可以在清单 9.6 中看到一个版本的类 Human，它具有带参数、默认值和初始化列表的默认构造函数。

## Input

## 清单 9.6 使用初始化列表设置成员的接受带默认值参数的默认构造函数

```
#include <iostream>
#include <string>
using namespace std;

class Human
{
    private:
        int age;
        string name;

    public:
    Human(string humansName = "Adam", int humansAge = 25)
        :name(humansName), age(humansAge)
    {
        cout << "Constructed a human called " << name;
        cout << ", " << age << " years old" << endl;
    }
};

int main()
{
    Human adam;
    Human eve("Eve", 18);

    return 0;
}
```

## Output

Constructed a human called Adam, 25 years old
Constructed a human called Eve, 18 years old

## Analysis

带初始化列表的构造函数出现在第 11 到 16 行，你还可以看到参数已被赋予默认值：name 为 Adam，age 为 25。因此，当在第 21 行不带参数创建名为 adam 的类 Human 实例时，其成员会自动赋予默认值。eve 在第 22 行提供了参数；这些值在构造过程中被赋给 Human::name 和 Human::age。

## 注意

也可以使用关键字 constexpr 将构造函数定义为常量表达式。在从性能角度来看这种结构有用的特殊情况下，你可以在构造函数声明中使用它：

```
class Sample
{
    const char* someString;
public:
    constexpr Sample(const char* input)
        :someString(input)
    {   // constructor code
    }
};
```

## 提示

包含参数的构造函数也称为转换构造函数。它会将参数列表隐式转换为正在构造的类型。但是，在 C++11 之前，只有接受单个参数的构造函数才被称为转换构造函数。随着 C++11 对初始化列表的支持，这一情况发生了变化。为了避免隐式转换，你在构造函数声明开头使用关键字 explicit。

## 析构函数

析构函数像构造函数一样，是一种特殊函数。构造函数在对象实例化时调用，而析构函数在对象销毁时自动调用。

## 声明和实现析构函数

析构函数看起来像一个以类名命名的函数，并且前面有一个波浪号（~）。因此，类 Human 会有一个这样声明的析构函数：

```
class Human
{
~Human(); // declaration of a destructor
};
```

这个析构函数可以在类内部内联实现，也可以在类声明外部实现。类内部的实现或定义如下所示：

```
class Human
{
public:
~Human()
{
// destructor code here
}
};
```

允许在类声明外部定义析构函数的变体如下所示：

```
class Human
{
public:
~Human(); // destructor declaration
};

// destructor definition (implementation)
Human::~Human()
{
    // destructor code here
}
```

如你所见，析构函数的声明与构造函数的声明略有不同，因为它包含一个波浪号（~）。然而，析构函数的作用与构造函数相反。

## 何时以及如何使用析构函数

当类的对象销毁时（当它超出作用域或通过 `delete` 删除时），析构函数总是会被调用。这一特性使得析构函数成为重置变量和释放动态分配的内存及其他资源的理想位置。构造函数、析构函数和编写良好的运算符广泛用于实用程序类（如 `std::string`，`char*` 的更智能替代品）和容器类（如标准模板库（STL）提供的 `std::vector`）的实现中。

> **注意**
> 运算符在第 12 课“运算符类型和运算符重载”中解释。

让我们分析清单 9.7 中所示的示例类 `MyBuffer`，它在构造函数中使用 `new` 为整数动态数组分配内存，并在析构函数中释放它。

## Input

## 清单 9.7 一个通过析构函数确保释放内存的封装指针的简单类

```
#include <iostream>
using namespace std;

class MyBuffer
{
private:
    int* myNums;

public:
    MyBuffer(unsigned int length)
    {
        cout << "Constructor allocating for " << length << " integers" << endl;
        myNums = new int[length]; // allocate memory
```





## 输出

您想存储多少个整数？200
构造函数分配 200 个整数
析构函数释放已分配的内存

另一次运行：

您想存储多少个整数？200000
构造函数分配 200000 个整数
析构函数释放已分配的内存

## 分析

类 MyBuffer 本质上封装了指针 MyBuffer::myNums，使您无需亲自执行内存分配以及及时释放内存的任务。在此例中，最值得关注的代码行是第 9 至 13 行的构造函数 (...) 以及第 15 至 19 行的析构函数 ~MyBuffer()。重载的构造函数强制要求使用必填输入参数 length 来创建对象，该参数包含要动态分配的元素数量。析构函数代码的作用是确保构造函数中分配的内存会自动返还给系统。它与构造函数中的 new 相辅相成，并执行 delete[]。请注意，main() 中既没有 new 也没有 delete。除了向用户抽象内存管理的实现之外，类 MyBuffer 还确保释放已分配内存在技术上是正确的。当 main 结束时，析构函数 ~MyBuffer() 会自动被调用，这一点在输出中得到了体现，该输出执行了析构函数中的 cout 语句。

第 26 课“理解智能指针”展示了析构函数以更智能的方式使用指针时所起的关键作用。

> 注意
> 析构函数不能被重载。一个类只能有一个析构函数。如果您忘记实现析构函数，编译器会创建并调用一个空析构函数——即一个不执行任何清理操作的析构函数（不会清理动态分配的内存）。

## 拷贝构造函数

在第 7 课“使用函数组织代码”中，您了解到传递给 Area() 等函数（如清单 7.1 所示）的参数会被复制：

```
double Area(double radius);
```

因此，当调用 Area() 时，作为参数 radius 传递的参数会被复制。此规则同样适用于对象（即类的实例）。然而，浅拷贝是一个需要解决的问题。

## 浅拷贝及相关问题

诸如 MyBuffer 之类的类（如清单 9.7 所示）包含指针成员 myNums，该成员指向在构造函数中使用 new 动态分配并在析构函数中使用 delete[] 释放的内存。当复制此类的对象时，会复制指针成员，但不会复制所指向的内存，导致两个对象指向内存中的同一动态分配缓冲区。当对象被销毁时，delete[] 会释放内存，从而使另一个对象持有的指针副本失效。此类拷贝是浅拷贝，对程序的稳定性构成威胁，如清单 9.8 所示。

## 输入

```
Listing 9.8 The Problem in Passing Objects of a Class Such as MyBuffer by Value
0: #include <iostream>
1: using namespace std;
2:
3: class MyBuffer
4: {
5:   private:
6:     int* myNums;
7:
8: public:
9:     MyBuffer(unsigned int length)
10:     {
11:         cout << "Constructor allocates " << length << " integers" << endl;
12:         myNums = new int[length]; // allocate memory
13:     }
14:
15:     ~MyBuffer()
16:     {
17:         cout << "Destructor releasing allocated memory" << endl;
18:         delete[] myNums; // free allocated memory
19:     }
20:
21:     // other set and get functions to work with myNums
22: };
23:
24: void UseMyBuf(MyBuffer copyBuf)
25: {
26:     cout << "Copy of buf will be destructed when function ends" << endl;
27: }
28:
29: int main()
30: {
31:     cout << "How many integers would you like to store? ";
32:     unsigned int numsToStore = 0;
33:     cin >> numsToStore;
34:
35:     MyBuffer buf(numsToStore);
36:     UseMyBuf(buf); // send a copy
37:
38:     return 0; // crash, at destruction of buf
39: }
```

## 输出

您想存储多少个整数？25
构造函数分配 25 个整数
函数结束时，buf 的副本将被销毁
析构函数释放已分配的内存
析构函数释放已分配的内存

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_257_0.png)

图 9.2 执行清单 9.8 导致崩溃的截图（在 Microsoft Visual Studio 调试模式下）。

## 分析

使用 g++ 编译此代码时，错误消息会更清晰一些。它显示：

```
free() : double free detected in tcache 2
Aborted (core dumped)
```

显然，它表明内存被释放了两次。为什么类 MyBuffer 在清单 9.7 中运行良好，但在清单 9.8 中会崩溃？清单 9.7 和 9.8 之间的唯一区别是，buf 的副本被发送到了 UseMyBuf()（在第 36 行调用）。编译器生成一个副本，因为函数 UseMyBuf() 被声明为按值传递参数，而不是按引用传递。在复制 buf 时，编译器对整数、字符和指针等旧式平数据进行二进制复制。因此，buf.myNums 中包含的指针值仅仅被复制了；也就是说，函数 UseMyBuf() 中的 copyBuf.myNums 指向与 buf.myNums 相同的内存位置。图 9.3 对此进行了说明。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_258_0.png)

图 9.3 调用 UseMyBuf() 时，buf 到 copyBuf 的浅拷贝。

二进制复制不会对所指内存位置的数据执行深拷贝，因此您现在有两个 MyBuffer 类对象，它们包含指向内存中同一位置的指针，也就是说，buf.myNums 和 copyBuf.myNums 指向同一块内存。因此，当函数 UseMyBuf() 结束时，作为函数局部变量的 copyBuf 会超出作用域并被销毁。在此过程中，会调用类 MyBuffer 的析构函数，清单 9.8 中第 19 行的析构函数代码会使用 delete[] 释放 copyBuf.myNums 所指向的内存。当 main() 结束时，buf 会超出作用域并被销毁。不过这一次，第 19 行会对一个不再有效的内存地址重复调用 delete[]（该地址已通过之前销毁 copyBuf 而被释放和使无效）。这种重复删除会导致崩溃。

## 使用拷贝构造函数确保深拷贝

拷贝构造函数是您提供的一个重载构造函数。每次复制类的对象时，编译器都会调用它。当正确编程时，它可以解决清单 9.8 中演示的浅拷贝问题。

您为类 MyBuffer 声明拷贝构造函数的方式如下：

```
class MyBuffer
{
MyBuffer(const MyBuffer& copySource); // copy constructor
};
```

```
MyBuffer::MyBuffer(const MyBuffer& copySource)
{
    // Copy constructor implementation code
}
```

因此，拷贝构造函数的特征在于其参数按引用接受同一类类型的对象。该参数是源对象的别名，是您在编写自定义代码时拥有的句柄。您将使用拷贝构造函数来确保对源中所有缓冲区进行深拷贝，如清单 9.9 所示。

## 输入

### 清单 9.9 定义拷贝构造函数以确保对动态分配缓冲区进行深拷贝

```
0: #include <iostream>
1: #include <algorithm>
2: using namespace std;
3:
4: class MyBuffer
5: {
6: private:
7:     int* myNums;
8:     unsigned int buflength;
9:
10: public:
11:     MyBuffer(unsigned int length)
12:     {
13:         buflength = length;
14:         cout << "Constructor allocates " << length << " integers" << endl;
15:         myNums = new int[length]; // allocate memory
16:     }
17:
18:     MyBuffer(const MyBuffer& src) // copy constructor
19:     {
20:         cout << "Copy constructor creating deep copy" << endl;
21:         buflength = src.buflength;
22:         myNums = new int[buflength];
23:         copy(src.myNums, src.myNums + buflength, myNums); // deep copy
24:     }
25:
26:     ~MyBuffer()
27:     {
28:         cout << "Destructor releasing allocated memory" << endl;
29:         delete[] myNums; // free allocated memory
30:     }
```





```cpp
31: void SetValue(unsigned int index, int value)
32: {
33:     if (index < bufLength) // check for bounds
34:         *(myNums + index) = value;
36: }
37:
38: void DisplayBuf()
39: {
40:     for (unsigned int counter = 0; counter < bufLength; ++counter)
41:         cout << *(myNums + counter) << " ";
43:     cout << endl;
44: }
45:
46: void UseMyBuf(MyBuffer copyBuf)
47: {
48:     cout << "Displaying copy of buf: " << endl;
49:     copyBuf.DisplayBuf();
50: }
51:
52: int main()
53: {
54:     cout << "How many integers would you like to store? ";
55:     unsigned int numsToStore = 0;
56:     cin >> numsToStore;
57:
58:     MyBuffer buf(numsToStore);
59:     for (unsigned int counter = 0; counter < numsToStore; ++counter)
60:     {
61:         cout << "Enter value: ";
62:         int valueEntered = 0;
63:         cin >> valueEntered;
64:         buf.SetValue(counter, valueEntered);
65:     }
66:
67:     cout << "Numbers in the buffer buf: ";
68:     buf.DisplayBuf();
69:     UseMyBuf(buf); // function receives a deep copy of buf
70:
71:     return 0; // no crash, at destruction of buf
72: }
```

## Output

你想存储多少个整数？3
构造函数分配 3 个整数
输入值：2020
输入值：-596
输入值：42
缓冲区 buf 中的数字：2020 -596 42
拷贝构造函数正在创建深拷贝
显示 buf 的副本：2020 -596 42
析构函数释放已分配的内存
析构函数释放已分配的内存

## Analysis

清单 9.9 包含类 MyBuffer 的完整功能版本，包括 SetValue() 和 DisplayBuf() 函数。其中最重要的部分是第 18 至 24 行中的拷贝构造函数。当执行第 70 行并将 buf 的副本发送到函数 UseMyBuf() 时，会隐式调用此拷贝构造函数。拷贝构造函数首先使用 new 在目标中分配内存，然后使用 STL 算法 std::copy 执行深拷贝。图 9.4 对此进行了说明。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_261_0.png)

图 9.4 调用函数 UseMyBuf() 时，将参数 buf 深拷贝到 copyBuf 的示意图。

清单 9.9 的输出表明，副本中 buffer 指向的内存地址不同；也就是说，两个对象不指向同一块动态分配的内存地址。因此，当函数 UseMyBuf() 返回且参数 copyBuf 被销毁时，析构函数代码会对拷贝构造函数中分配且属于该对象的内存地址执行 `delete[]`。这样做，它不会触碰由 main() 中的原始 `buf` 指向的内存。因此，两个函数都正常结束，各自的对象都成功销毁，应用程序不会崩溃。

## Note

拷贝构造函数确保在函数调用等情况下进行深拷贝：

```
UseMyBuf(buf);
```

不过，如果你尝试通过赋值来复制呢？

```
MyBuffer anotherCopy(numsToStore);
anotherCopy = buf; // assignment doesn't invoke copy constructor
```

这仍然会导致浅拷贝，因为你尚未提供拷贝赋值运算符。在没有此运算符的情况下，编译器会提供一个执行浅拷贝的默认运算符。

拷贝赋值运算符将在第 12 课中详细讨论。清单 12.9 是一个改进的 MyBuffer，它实现了以下内容：

```
MyBuffer::operator= (const MyBuffer& copySource)
{
 //... copy assignment operator code
}
```

## Caution

在拷贝构造函数声明中使用 const 可确保拷贝构造函数不会修改所引用的源对象。

此外，拷贝构造函数中的参数出于必要性按引用传递。如果这不是引用，拷贝构造函数本身就会调用一次拷贝，从而再次调用自身，如此循环直到系统内存耗尽。

| 应 | 不要 |
| :--- | :--- |
| **应** 当类包含原始指针成员（如 `int*` 等）时，始终编写拷贝构造函数和拷贝赋值运算符。<br><br>**应** 始终使用 `const` 引用源参数编写拷贝构造函数。<br><br>**应** 在声明不应允许隐式转换的构造函数时使用关键字 `explicit`。 | **不要** 除非万不得已，否则不要将原始指针用作类成员。 |

> > **Note**
> > 带有原始指针成员 `int* myNums` 的类 `MyBuffer` 用作示例，以解释拷贝构造函数的必要性。
> > 
> > 如果你要编写一个需要包含字符串数据（用于存储姓名等）的类，可以使用 `std::string` 而不是 `char*`，并且可能根本不需要拷贝构造函数，因为没有原始指针。这是因为编译器插入的默认拷贝构造函数将确保调用成员对象（如 `std::string`）的所有可用拷贝构造函数。

## 使用移动构造函数提升性能

在某些情况下，由于 C++ 语言的特性和需求，对象会自动经历拷贝步骤。请考虑以下示例：

```
class MyBuffer
{
    // pick implementation from Listing 9.9
};
MyBuffer Copy(MyBuffer& source) // function
{
    MyBuffer copyForReturn(source.bufLength); // create copy
    return copyForReturn; // return by value invokes copy constructor
}
int main()
{
    MyBuffer buf1(5);
    MyBuffer buf2(Copy(buf1)); // invokes 2x copy constructor
    return 0;
}
```

正如注释所示，在实例化 `buf2` 时，拷贝构造函数被调用两次，因此由于调用按值返回 `MyBuffer` 的函数 `Copy(buf1)`，深拷贝被执行了两次。然而，返回的值非常临时，在该表达式之外不可用。因此，C++ 编译器出于好意调用的拷贝构造函数成为性能负担。如果类包含大型对象，这种影响会变得显著。

为避免此类性能瓶颈，C++ 在 C++11 中除了拷贝构造函数外，还引入了 *移动构造函数*。移动构造函数的语法如下：

```
// move constructor
MyBuffer(MyBuffer&& moveSource)
{
    if(moveSource.myNums != NULL)
    {
        myNums = moveSource.myNums; // take ownership i.e. ‘move’
        moveSource.myNums = NULL; // set the move source to NULL
    }
}
```

当编程了移动构造函数时，编译器会自动选择“移动”临时资源，从而避免深拷贝步骤。实现移动构造函数后，注释应适当更改为以下内容：

```
MyBuffer buf2(Copy(buf1)); // invokes 1x copy, 1x move constructor
```

移动构造函数通常与移动赋值运算符一起实现，该运算符将在第 12 课中更详细地讨论。清单 12.12 展示了一个更好的类 `MyBuffer` 版本，它实现了移动构造函数和移动赋值运算符。

## 构造函数和析构函数的不同用途

在本课中，你学习了一些重要的基本概念，例如构造函数、析构函数的概念，以及通过 `public` 和 `private` 等关键字对数据和方法进行抽象。这些概念可用于编程类，以控制其实例如何构造、复制或销毁，以及它们如何暴露数据。
让我们来看几个有趣的模式，这些模式可帮助你解决许多重要的设计问题。

## 不允许复制的类

假设你被要求建模你国家的宪法。你的宪法只允许一位总统。你的类 `President` 面临以下风险：

```
President ourPresident;
DoSomething(ourPresident); // duplicate created in passing by value
President clone;
clone = ourPresident; // duplicate via assignment
```

显然，你需要避免这种情况。除了建模某个宪法之外，你可能正在编程操作系统，需要建模一个局域网、一个处理器等等。在这种情况下，你需要确保某些资源不能被复制或重复。如果你不声明拷贝构造函数，C++ 编译器会为你插入一个默认的公共拷贝构造函数。这会破坏你的设计并威胁实现。然而，C++ 语言为这种设计范式提供了解决方案。

你可以通过声明一个 `private` 拷贝构造函数来确保你的类不能被复制。这确保函数调用 `DoSomething(ourPresident)` 会导致编译失败。为了避免赋值，你声明一个 `private` 赋值运算符。

因此，解决方案如下：

```
class President
{
private:
    President(const President&); // private copy constructor
    President& operator= (const President&); // private copy assignment op
    // ... other attributes and methods
};
```

无需实现私有构造函数或赋值运算符。仅将它们声明为私有，就足以满足确保类 `President` 的对象不可复制的目标。

## 允许单个实例的单例类

刚才讨论的 `President` 类很好，但它无法阻止创建多个



presidents via instantiation of multiple objects:

```
President One, Two, Three;
```

Individually, these objects are non-copyable, thanks to the `private` copy constructors, but what you ideally need is a `President` class that has one, and only one, real-world manifestation; that is, you need to have only one object, and creation of additional ones needs to be prohibited. Welcome to the concept of a singleton class that uses private constructors, a private assignment operator, and a static instance member to create this (controversially) powerful pattern.

### Tip

When the keyword `static` is used on a class's data member, it ensures that the member is shared across all instances.

When `static` is used on a method, the method is shared across all instances of the class.

When `static` is used on a local variable declared within the scope of a function, it ensures that the variable retains its value between function calls.

The keyword `static` is an essential ingredient in creating a singleton class, as demonstrated in Listing 9.10.

### Input

### Listing 9.10 A Singleton Class `President` That Prohibits Copying, Assignment, and Multiple Instance Creation

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class President
5: {
6: private:
7:     President() {}; // private default constructor
8:     President(const President&); // private copy constructor
9:     const President& operator=(const President&); // assignment operator;
10:
11:     string name;
12:
13: public:
14:     static President& GetInstance()
15: {
16: // static objects are constructed only once
17: static President onlyInstance;
18: return onlyInstance;
19: }
20:
21: string GetName()
22: {
23: return name;
24: }
25: void SetName(string InputName)
26: {
27: name = InputName;
28: }
29: int main()
30: {
31: President& onlyPresident = President::GetInstance();
32: onlyPresident.SetName("Abraham Lincoln");
33:
34: // uncomment lines to see how compile failures prohibit duplicates
35: // President second; // cannot access constructor
36: // President* third= new President(); // cannot access constructor
37: // President fourth = onlyPresident; // cannot access copy constructor
38: // onlyPresident = President::GetInstance(); // cannot access operator
39: cout << "The name of the President is: ";
40: cout << President::GetInstance().GetName() << endl;
41:
42: return 0;
43: }
```

### Output

The name of the President is: Abraham Lincoln

### Analysis

Take a quick look at main() in Lines 28 through 43. A host of commented lines show all the combinations possible in creating new instances or copies of a President class that won't compile. Let's analyze them one by one. Lines 34 and 35 try object creation on the stack and free store, respectively, using the default constructor, which is unavailable because it's private, as declared in Line 7:

```
34: // President second; // cannot access constructor
35: // President* third= new President(); // cannot access constructor
```

Line 36 is an attempt at creating a copy of an existing object via the copy constructor (as assignment at creation time invokes the copy constructor), which is unavailable in `main()` because it is declared `private` in Line 8:

```
36: // President fourth = onlyPresident; // cannot access copy constructor
```

Line 37 makes an attempt at creating a copy via assignment, which does not work as the assignment operator is declared `private` in Line 9:

```
37: // onlyPresident = President::GetInstance(); // cannot access operator
```

Therefore, `main()` can never create an instance of the class `President`, and the only option left is attempted in Line 30, which uses the static function `GetInstance()` to get an instance of the class `President`. Because `GetInstance()` is a static member, it is like a global function that can be invoked without having an object as a handle. `GetInstance()`, implemented in Lines 14 through 19, uses the static variable `onlyPresident` to ensure that there is one and only one instance of the class `President` created. To understand this better, imagine that Line 17 is executed only once (static initialization), and hence `GetInstance()` returns the only available instance of the class `President`, regardless of how often `President::GetInstance()` is invoked.

### Caution

> Use the singleton pattern only where absolutely necessary, keeping future growth of the application and its features in perspective. Note that its very feature of restricting creation of multiple instances can become an architectural bottleneck when a use case comes up that requires multiple instances of the class.

> For example, if your project were to change from modeling a nation to modeling the United Nations, which currently includes 193 member nations, each with its own president, clearly you would have an architectural problem if you used the singleton class `President`, which permits the existence of only one instance.

## A Class That Prohibits Instantiation on the Stack

As explained in Lesson 7, the stack is a last-in, first-out (LIFO) setup in memory that is used to house variables local to a function. Space on the stack is often limited. If you are writing a database that may contain terabytes of data in its internal structures, you might want to ensure that a client of this class cannot instantiate it on the stack; instead, you would want to force it to create instances only on the free store. The key to ensuring this is declaring the destructor `private`:

```
class MonsterDB
{
private:
    ~MonsterDB(); // private destructor
    //... members that consume a huge amount of data
};
```

Declaring a private destructor ensures that you are not allowed to create an instance like this:

```
int main()
{
    MonsterDB myDatabase; // compile error
    // ... more code
    return 0;
}
```

This instance, if successfully constructed, would be on the stack. All objects on the stack get popped when the stack is unwound, and therefore the compiler would need to compile and invoke the destructor ~MonsterDB(), at the end of main(). However, this destructor is private and therefore inaccessible, resulting in a compile failure.

A private destructor would not stop you from instantiating on the free store using new because such instances are not automatically destructed:

```
int main()
{
    MonsterDB* myDatabase = new MonsterDB(); // no error
    // ... more code
    return 0;
}
```

Do you see the memory leak here? Because the destructor is not accessible from main(), you cannot do a delete, either. The class MonsterDB needs to provide a public static member function that destroys the instance. (A class member would have access to the private destructor.) See Listing 9.11.

### Input

### Listing 9.11 A Database Class MonsterDB That Allows Object Creation Only on the Free Store (Using new)

```
0: #include <iostream>
1: using namespace std;
2:
3: class MonsterDB
4: {
5: private:
6:     ~MonsterDB() {}; // private destructor prevents instances on stack
7:
8: public:
9:     static void DestroyInstance(MonsterDB* pInstance)
10:     {
11:         delete pInstance; // member can invoke private destructor
12:     }
13:
14:     void DoSomething() {} // sample empty member method
15: };
16:
17: int main()
18: {
19:     MonsterDB* myDB = new MonsterDB(); // on free store
20:     myDB->DoSomething();
21:
22:     // uncomment next line to see compile failure
23:     // delete myDB; // private destructor cannot be invoked
24:
25:     // use static member to release memory
26:     MonsterDB::DestroyInstance(myDB);
27:
28:     return 0;
29: }
```

### Output

The code snippet produces no output.

### Analysis

The purpose of the code is just to demonstrate the programming of a class that prohibits instance creation on the stack. A private destructor, as shown in Line 6, is key. The static function DestroyInstance() in Lines 9 through 12 is required for memory deallocation because main() cannot invoke delete on myDB. You can test this by uncommenting Line 23.

## Using Constructors to Convert Types

Earlier in this lesson, you learned that constructors can be overloaded—that is, take one or more parameters. Overloading is often used to convert one type to another. Let's consider the class Human, which features an overloaded constructor that accepts an integer:

```
class Human
{
int age;
public:
Human(int humansAge): age(humansAge) {}
};
```





```
// Function that takes a Human as a parameter
void DoSomething(Human person)
{
    cout << "Human sent did something" << endl;
    return;
}
```

这个构造函数允许转换：

```
Human kid(10); // convert integer into a Human
DoSomething(kid);
DoSomething(5); // implicitly convert the integer to Human!
```

那么，为什么这一行可以工作？编译器知道类 Human 支持一个接受整数的构造函数，并为你执行隐式转换：它使用你提供的整数创建一个 Human 类型的对象，并将其作为参数传递给函数。

要避免隐式转换，在声明构造函数时使用关键字 explicit：

```
class Human
{
    int age;
public:
    explicit Human(int humansAge) : age(humansAge) {}
};
```

使用 explicit 不是必须的，但在许多情况下这是良好的编程实践。清单 9.12 演示了一个不允许隐式转换的类 Human 版本。

### 输入

## 清单 9.12 使用关键字 explicit 阻止无意的隐式转换

```
0: #include<iostream>
1: using namespace std;
2:
3: class Human
4: {
5:     int age;
6: public:
7:     // explicit constructor blocks implicit conversions
8:     explicit Human(int humansAge) : age(humansAge) {}
9:     };
10:
11: void DoSomething(Human person)
12: {
13: cout << "Human did something" << endl;
14: return;
15: }
16:
17: int main()
18: {
19: Human kid(10); // explicit conversion is OK
20: Human anotherKid = Human(11); // explicit, OK
21: DoSomething(kid); // OK
22:
23: // Human anotherKid2 = 11; // error: implicit conversion not OK
24: // DoSomething(10); // implicit conversion, not OK
25:
26: return 0;
27: }
```

### 输出

Human did something

### 分析

对输出没有贡献的代码行与有贡献的代码行同样重要。main() 函数（第 17 至 27 行）展示了类 Human 的多种对象实例化形式，该类在第 8 行声明了带有 explicit 构造函数。能够编译通过的行是显式转换的尝试，其中 int 被用于实例化一个 Human。第 23 行和第 24 行涉及隐式转换的变体。这些行被注释掉了，当你删除第 8 行中的关键字 explicit 时，它们才能编译通过。因此，这个示例演示了关键字 explicit 如何防止隐式转换。

### 提示

隐式转换的问题以及使用关键字 explicit 避免它们的方法也适用于运算符。在 Lesson 12 中编程转换运算符时，请记住 explicit 的用法。

## this 指针

this 是一个保留关键字，适用于类的作用域内，并包含对象的地址。换句话说，this 的值就是对象。这是 C++ 中的一个重要概念。在类成员方法中，当你调用另一个成员方法时，编译器会将 this 指针作为隐式的不可见参数在函数调用中发送：

```
class Human
{
private:
void Talk(string statement)
{
    cout << statement;
}

public:
void IntroduceSelf()
{
    Talk("Bla bla"); // same as Talk(this, "Bla Bla")
}
};
```

这里你看到的是方法 `IntroduceSelf()` 使用私有成员 `Talk()` 在屏幕上打印一条语句。实际上，编译器在调用 `Talk` 时嵌入了 `this` 指针，其调用形式为 `Talk(this, "Bla bla")`。

从编程角度来看，`this` 没有太多应用场景，除非在通常可选的情况下。例如，访问 `SetAge()` 中的 `age` 的代码，如清单 9.2 所示，可以有如下变体：

```
void SetAge(int humansAge)
{
    this->age = humansAge; // same as: age = humansAge
}
```

> **注意**
>
> 请注意，`this` 指针不会发送到声明为 `static` 的类方法，因为静态函数与类的实例不相关联。相反，它们由所有实例共享。
>
> 在静态函数中使用实例变量时，你需要显式声明一个参数，并将 `this` 指针作为参数发送。

## 与类一起使用 `sizeof()`

你已经学习了使用关键字 `class` 定义自定义类型的基础，这使你能够封装数据属性以及操作该数据的方法。运算符 `sizeof()`（在 Lesson 3“使用变量、声明常量”中介绍）用于确定特定类型的内存需求（以字节为单位）。该运算符对类也适用，基本上报告类声明中包含的每个数据属性所占用的字节总和。取决于你使用的编译器，`sizeof()` 可能会或不会对某些属性在字边界上包含填充。请注意，成员函数及其局部变量在定义类的 `sizeof()` 时不起作用。请参见清单 9.13。

## 清单 9.13 对类及其实例使用 sizeof() 的结果

```
0: #include <iostream>
1: using namespace std;
2: class MyBuffer
3: {
4: private:
5: int* myNums;
6: public:
7: MyBuffer(unsigned int length)
8: {
9: myNums = new int[length]; // allocate memory
10: }
11: ~MyBuffer()
12: {
13: delete[] myNums; // free allocated memory
14: }
15: // other set and get functions to work with myNums
16: };
17: class Human
18: {
19: private:
20: int age;
21: string gender;
22: string name;
23: public:
24: Human(const string& inputName, int inputAge, string inputGender)
25: : name(inputName), age(inputAge), gender(inputGender) {}
26: int GetAge ()
27: {
28: return age;
29: }
30: int main()
31: {
32: MyBuffer buf1(5); // buffer initialized to 5 integers
33: MyBuffer buf2(20);// buffer initialized to 20 integers
34:
42: cout << "sizeof(MyBuffer) = " << sizeof(MyBuffer) << endl;
43: cout << "sizeof(buf1) = " << sizeof(buf1) << endl;
44: cout << "sizeof(buf2) = " << sizeof(buf2) << endl;
45:
46: Human firstMan("Adam", 25, "man");
47: Human firstWoman("Eve", 25, "woman");
48:
49: cout << "sizeof(Human) = " << sizeof(Human) << endl;
50: cout << "sizeof(firstMan) = " << sizeof(firstMan) << endl;
51: cout << "sizeof(firstWoman) = " << sizeof(firstWoman) << endl;
52:
53: return 0;
54: }
```

### 输出

### 32 位编译器输出：

```
sizeof(MyBuffer) = 4
sizeof(buf1) = 4
sizeof(buf2) = 4
sizeof(Human) = 60
sizeof(firstMan) = 60
sizeof(firstWoman) = 60
```

### 64 位编译器输出：

```
sizeof(MyBuffer) = 8
sizeof(buf1) = 8
sizeof(buf2) = 8
sizeof(Human) = 88
sizeof(firstMan) = 88
sizeof(firstWoman) = 88
```

### 分析

在这个输出中，你可以看到，对类使用 `sizeof()` 的结果与使用该类的对象相同。因此，`sizeof(MyBuffer)` 与 `sizeof(buf1)` 相同，因为类占用的字节数在编译时基本是固定的。不要惊讶于 `buf1` 和 `buf2` 的字节大小相同，尽管一个包含 5 个整数，另一个包含 20 个整数；`MyBuffer::m_nums` 是一个 `int*`，指针的大小是固定的，与所指向的数据量无关。输出还表明，与 32 位编译器相比，64 位编译器为相同类型保留了更多的内存空间。这有助于涉及更大地址和数字范围的计算。

## 关键字 struct 及其与 class 的区别

struct 是 C 语言时代的关键字，就实际用途而言，C++ 编译器将其处理得与 class 类似。例外情况适用于访问说明符（public 和 private），当程序员未指定任何说明符时。除非另有说明，结构体中的成员默认为 public（类为 private），除非另有说明，结构体从基结构体进行 public 继承（类为 private）。继承将在 Lesson 10 中详细讨论。

清单 9.13 中类 Human 的 struct 形式如下：

```
struct Human
{
private:
    int age;
    string gender;
    string name;

public:
    Human(const string& inputName, int inputAge, string inputGender)
    : name(inputName), age(inputAge), gender(inputGender) {}

    int GetAge()
    {
        return age;
    }
};
```

如你所见，struct Human 与 class Human 相似，结构体类型的对象实例化也与类类型相似：

```
Human firstMan("Adam", 25, "man"); // an instance of struct Human
```

## 声明类的友元

类不允许外部访问其声明为 private 的数据成员和方法。对于使用关键字 friend 披露为友元类或友元函数的类和函数，此规则被豁免，如清单 9.14 所示。

### 输入

## 清单 9.14 使用 friend 关键字允许外部函数 DisplayAge() 访问私有数据成员

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class Human
```





```
5: {
6: private:
7:     friend void DisplayAge(const Human& person);
8:     string name;
9:     int age;
10:
11: public:
12:     Human(string humansName, int humansAge)
13:     {
14:         name = humansName;
15:         age = humansAge;
16:     }
17: };
18:
19: void DisplayAge(const Human& person)
20: {
21:     cout << person.age << endl;
22: }
23:
24: int main()
25: {
26:     Human firstMan("Adam", 25);
27:     cout << "Accessing private member age via friend function: ";
28:     DisplayAge(firstMan);
29:
30:     return 0;
31: }
```

### Output

通过友元函数访问私有成员年龄：25

### Analysis

第 7 行包含一条声明，它向编译器指示全局作用域中的函数 `DisplayAge()` 是一个 `friend`，因此被允许特殊访问类 `Human` 的私有成员。你可以注释掉第 7 行，以查看第 21 行处的编译失败。与函数一样，外部类也可以被指定为受信任的友元，如清单 9.15 所示。

### Input

Listing 9.15 Using the `friend` Keyword to Allow an External Class `utility` Access to Private Data Members

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class Human
5: {
6:   private:
7:     friend class Utility;
8:     string name;
9:     int age;
10:
11:   public:
12:     Human(string humansName, int humansAge)
13:     {
14:       name = humansName;
15:       age = humansAge;
16:     }
17: };
18:
19: class Utility
20: {
21:   public:
22:     static void DisplayAge(const Human& person)
23:     {
24:       cout << person.age << endl;
25:     }
26: };
27:
28: int main()
29: {
30:   Human firstMan("Adam", 25);
31:   cout << "Accessing private member age via friend class: ";
32:   Utility::DisplayAge(firstMan);
33:   return 0;
34: }
```

### Output

通过友元类访问私有成员年龄：25

### Analysis

第 7 行指示类 Utility 是类 Human 的友元。此友元声明允许类 Utility 中的所有方法访问类 Human 中的私有数据成员和方法。

## Union: A Special Data Storage Mechanism

A union is a special class type in which only one of the non-static data members is active at a time. Thus, a union can accommodate multiple data members, just like a class can, with the exception that only one of them can actually be used.

### Declaring a Union

A union is declared using the keyword union, followed by the name of the union and its data members, within braces:

```
union UnionName
{
    Type1 member1;
    Type2 member2;
    ...
    TypeN memberN;
};
```

You could instantiate and use a union like this:

```
UnionName unionObject;
unionObject.member2 = value; // choose member2 as the active member
```

> **注意**
> 与结构体类似，联合体的成员默认为公有。然而，与结构体不同，联合体不能用于继承层次结构。
>
> 此外，联合体的大小始终固定为联合体中最大成员的大小——即使该成员在联合体的实例中处于非活动状态。

### Where Would You Use a Union?

Often a union is used as a member of a struct to model a complex data type. In some implementations, the ability of a union to interpret the fixed memory space as another type is used for type conversions or memory reinterpretation—a practice that is controversial and not necessary, given alternatives.

Listing 9.16 demonstrates the declaration and use of unions.

### Input

### Listing 9.16 Declaration, Instantiation, and Size of Unions

```
0: #include <iostream>
1: using namespace std;
2: union SimpleUnion
3: {
4:     int num;
5:     char alphabet;
6: };
7:
8: struct ComplexType
9: {
10:     enum class DataType
11:     {
12:         Int,
13:         Char
14:     } Type;
15:
16:     union Value
17:     {
18:         int num;
19:         char alphabet;
20:         Value() {}
21:         ~Value() {}
22:     } value;
23:
24:     void DisplayComplexType(const ComplexType& obj)
25:     {
26:         switch (obj.Type)
27:         {
28:             case ComplexType::DataType::Int:
29:                 cout << "Union contains number: " << obj.value.num << endl;
30:                 break;
31:             case ComplexType::DataType::Char:
32:                 cout << "Union contains character: " << obj.value.alphabet << endl;
33:                 break;
34:         }
35:     }
36:
37:     int main()
38:     {
39:         SimpleUnion u1, u2;
40:         u1.num = 2100;
41:
45: u2.alphabet = 'C';
46: cout << "sizeof(u1) containing integer: " << sizeof(u1) << endl;
47: cout << "sizeof(u2) containing character: " << sizeof(u2) << endl;
48:
49: ComplexType myData1, myData2;
50: myData1.Type = ComplexType::DataType::Int;
51: myData1.value.num = 2017;
52:
53: myData2.Type = ComplexType::DataType::Char;
54: myData2.value.alphabet = 'X';
55:
56: DisplayComplexType(myData1);
57: DisplayComplexType(myData2);
58:
59: return 0;
60: }
```

### Output

包含整数的 u1 的大小：4
包含字符的 u2 的大小：4
联合体包含数字：2017
联合体包含字符：X

### Analysis

该示例演示，对联合体对象 `u1` 和 `u2` 使用 `sizeof()` 会返回为两个对象保留的相同内存量，尽管 `u1` 用于保存整数，而 `u2` 用于保存 `char`（`char` 比 `int` 小）。这是因为编译器为联合体保留的内存量等于其包含的最大对象所占用的内存量。在第 9 至 25 行中定义的 `ComplexType` 已经包含枚举数据成员 `DataType`，用于指示存储在联合体中的对象的性质，此外还包含一个名为 `Value` 的联合体数据成员。由用于保存类型信息的枚举和用于保存值信息的联合体组成的 `struct` 这种组合是联合体的常见应用。例如，在 Windows 应用程序编程中广泛使用的结构 `VARIANT` 遵循类似方法。这种组合由在第 27 至 39 行中定义的函数 `DisplayComplexType()` 使用，该函数在提供的 switch-case 结构中使用枚举来执行正确的分支。例如，此联合体包含构造函数和析构函数；在清单 9.16 中这些是可选的，因为联合体包含普通旧数据类型，但如果联合体是另一种用户定义类型（如 `class` 或 `struct`），则可能需要它们。

### Tip

Unions give you the flexibility to store one among many permissible types. However, they do not stop you from accessing the contents of one type as another. That is, unions do not enforce type safety. C++11 introduced the ability to use a type-safe alternative to `union` called `std::variant`.

## Using Aggregate Initialization on Classes and structs

The following initialization syntax is called an *aggregate initialization syntax*:

```
Type objectName = {argument1, ..., argumentN};
```

Alternatively, it can take this form:

```
Type objectName {argument1, ..., argumentN};
```

Aggregate initialization can be applied to an aggregate, and therefore it is important to understand what data types can fall under this category.

You already saw examples of aggregate initialization in the initialization of arrays in Lesson 4, “Managing Arrays and Strings.”

```
int myNums[] = { 9, 5, -1 }; // myNums is int[3]
char hello[6] = { 'h', 'e', 'l', 'l', 'o', '\0' };
```

The term *aggregate*, however, is not limited to arrays of simple types like integers or characters but extends to classes (and therefore *structs* and unions), too. There are restrictions imposed by the standard on the specification of a *struct* or a *class* that can be called an aggregate. These restrictions can be nuanced, depending on the version of the C++ standard that you refer to. However, it can be safely said that classes/structs can be initialized as aggregates when they fulfill the following criteria: they do not contain a user-defined constructor, they comprise public and non-static data members; they do not contain private or protected data members; they do not contain virtual member functions; they do not use inheritance or only public inheritance (that is, no private, protected, or virtual inheritance).

**Tip**

Inheritance is explained in detail in Lesson 10, “Implementing Inheritance,” and Lesson 11, “Polymorphism.”

Thus, the following *struct* fulfills the prerequisites of being an aggregate and, hence, can be initialized as one:

```
struct Aggregate1
{
    int num;
    double pi;
}
```



};

## 初始化

Aggregate1 a1( 2017, 3.14 );

## 另一个示例

```
struct Aggregate2
{
    int num;
    char hello[6];
    int impYears[5];
};
```

## 初始化

```
Aggregate2 a2( 42, ( 'h', 'e', 'l', 'l', 'o' ), (1998, 2003, 2011, 2014, 201
```

列表 9.17 演示了将聚合初始化应用于类和结构体。

## 输入

## 列表 9.17 对类类型进行聚合初始化

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class Aggregate1
5: {
6:     public:
7:         int num;
8:         double pi;
9: };
10:
11: struct Aggregate2
12: {
13:     char hello[6];
14:     int impYears[3];
15:     string world;
16: };
17:
18: int main()
19: {
20:     int myNums[] = { 9, 5, -1 }; // myNums is int[3]
21:     Aggregate1 a1( 2023, 3.14 );
22: cout << "Pi is approximately: " << a1.pi << endl;
23:
24: Aggregate2 a2( {'h', 'e', 'l', 'l', 'o'}, {2017, 2020, 2023}, "world");
25:
26: // Alternatively
27: // Aggregate2 a2_{'h', 'e', 'l', 'l', 'o', '\0', 2017, 2020, 2023};
28:
29: cout << a2.hello << ' ' << a2.world << endl;
30: cout << "C++ standard update scheduled in: " << a2.impYears[2] << endl;
31:
32: return 0;
33: }
```

## 输出

Pi is approximately: 3.14
hello world
C++ standard update scheduled in: 2023

## 分析

本示例演示了如何在实例化类（或结构体）时使用聚合初始化。在第 4 至 9 行定义的 Aggregate1 是一个带有公共数据成员的类，而在第 11 至 16 行定义的 Aggregate2 是一个结构体。第 21、24 和 27 行分别演示了在类和结构体上进行聚合初始化。请注意，某些成员是数组，且 Aggregate2 中包含的 std::string 成员已在第 24 行使用此构造进行了初始化。

## 注意

聚合初始化仅初始化联合体的第一个非静态成员。列表 9.16 中声明的联合体的聚合初始化如下

```
43: SimpleUnion u1{ 2100 }, u2{ 'C' };
// In u2, member num (type int) is initialized to 'C' (ASCII
// Although, you intended to initialize member alphabet (type
```

您在第 3 课中了解了 `constexpr`，其中学到 `constexpr` 提供了一种强大的方式来提升 C++ 应用程序的性能。通过将对常量或 `const` 表达式进行操作的函数标记为 `constexpr`，您指示编译器对这些函数进行求值并插入其结果，而不是插入在应用程序执行时计算结果的指令。此关键字也可用于求值为常量的类和对象，如列表 9.18 所示。请注意，当函数或类与非常量实体一起使用时，编译器会忽略 `constexpr`。

## 输入

## 列表 9.18 将 `constexpr` 与 `Human` 类一起使用

```
0: #include <iostream>
1: using namespace std;
2:
3: class Human
4: {
5:   int age;
6: public:
7:   constexpr Human(int humansAge):age(humansAge) {}
8:   constexpr int GetAge() const { return age; }
9: };
10:
11: int main()
12: {
13:   constexpr Human somePerson(15);
14:   const int hisAge = somePerson.GetAge();
15:
16:   Human anotherPerson(45); // not constant expression
17:
18:   return 0;
19: }
```

## 输出

该代码片段不产生任何输出。

## 分析

请注意第 3 至 9 行中类 `Human` 的微小修改。它现在在构造函数和成员函数 `GetAge()` 的声明中使用了 `constexpr`。这一小小的添加告诉编译器，在可能的情况下，将类 `Human` 实例的创建和用法作为常量表达式进行求值。第 13 行的 `somePerson` 被声明为常量实例，并在第 14 行作为常量实例使用。因此，该实例可能会被编译器求值，代码在执行时将针对性能进行优化。第 16 行的实例 `anotherPerson` 未被声明为常量，因此其实例化或用法可能不会被编译器视为常量表达式。

## 总结

本课向您介绍了 C++ 中最基本的概念之一：类。您了解了类如何封装成员数据和成员函数。您了解了 `public` 和 `private` 等访问说明符如何帮助您抽象类外部实体无需查看的数据和功能。您学习了拷贝构造函数的概念以及使用它们确保动态分配的成员数据进行深拷贝的重要性。您了解了移动构造函数如何帮助减少不必要的拷贝步骤。您了解了一些特殊情况，其中所有这些元素结合在一起，帮助您实现单例等设计模式。

## 问答

**问：** 类的实例与该类的对象有什么区别？

**答。** 基本上没有区别。当您实例化一个类时，您得到的实例也可以称为对象。

**问：** 访问成员的更好方式是什么：使用点运算符 (.) 还是使用指针运算符 (->)？

**答。** 如果您有一个指向对象的指针，则指针运算符是最佳选择。如果您已将对象实例化为栈上的局部变量，则点运算符是最佳选择。

**问：** 我是否应该始终编写拷贝构造函数？

**答。** 如果您的类的数据成员是编写良好的智能指针、字符串类或 STL 容器（如 `std::vector`），那么编译器插入的默认拷贝构造函数可确保调用它们各自的拷贝构造函数。但是，如果您的类具有原始指针成员（例如用于动态数组的 `int*`，而不是 `std::vector<int>`），则需要提供编写正确的拷贝构造函数，以确保在按值传递类对象的函数调用期间对数组进行深拷贝。

**问：** 我的类只有一个构造函数，该构造函数定义了带有默认值的参数。这仍然是默认构造函数吗？

**答。** 是的。如果可以在不带参数的情况下创建类的实例，则该类被认为具有默认构造函数。一个类只能有一个默认构造函数。

**问：** 为什么本课中的一些代码示例使用 SetAge() 之类的函数来设置整数 Human::age？为什么不将 age 设为公开并按需赋值？

**答。** 从技术角度来看，将 `Human::age` 设为公共成员也可以正常工作。但是，从设计角度来看，将成员数据保持为私有是个好主意。使用 `SetAge()` 和 `GetAge()` 之类的访问器函数是访问此私有数据的一种优雅且可扩展的方式，允许您在设置或重置 `Human::age` 的值之前执行错误检查。

**问：** 为什么拷贝构造函数的参数是通过引用获取拷贝源的？

**答。** 首先，编译器期望拷贝构造函数是这样的。这是因为如果拷贝构造函数按值接受拷贝源，它会调用自身，从而导致无尽的拷贝循环。

问：类和结构体相似吗？
答。原则上，是的，它们相似——只是有细微差别。当您未指定成员的访问限定符（private 或 public）时，class 默认将其视为 private，而 struct 默认将其视为 public。公有和私有继承也是如此。

## 研习

研习部分提供测验问题，帮助您巩固对所学内容的理解，并提供练习，让您有机会使用所学知识。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保您理解答案后再继续下一课。

## 测验

- 1. 当您使用 new 创建类的实例时，类在哪里创建？
- 2. 一个类有一个原始指针 int*，其中包含动态分配的整数数组。sizeof() 是否会根据动态数组中的整数数量报告不同的大小？
- 3. 您的所有类成员都是私有的，且您的类不包含任何声明的友元类或函数。谁可以访问这些成员？
- 4. 一个类成员方法可以调用另一个吗？
- 5. 构造函数有什么用？
- 6. 析构函数有什么用？

## 练习

- 1. BUG BUSTERS：以下类声明中有什么问题？
   ```
   Class Human
   {
    int age;
    string name;
    public:
    Human() {}
   }
   ```
- 2. 练习 1 中的类的用户如何访问成员 Human::age？
- 3. 编写练习 1 中类的更好版本，在构造函数中使用初始化列表初始化所有参数。
- 4. 编写一个 Circle 类，给定半径，计算面积和周长，该半径是



在实例化时作为参数提供给类。Pi 应该包含在一个常量私有成员中，该成员不能从圆外部访问。

## 第 10 课。实现继承

## 第 10 课。实现继承

Object-oriented programming is based on four important concepts: encapsulation, abstraction, inheritance, and polymorphism. Inheritance is a powerful way to reuse attributes and is a stepping stone toward polymorphism.

面向对象编程基于四个重要概念：封装、抽象、继承和多态。继承是重用属性的一种强大方式，也是通向多态的垫脚石。

In this lesson, you find out about

本课你将了解

- Inheritance in the context of programming
- The C++ syntax of inheritance
- Public, private, and protected inheritance
- Multiple inheritance
- Problems caused by hiding base class methods and slicing

- 编程语境下的继承
- C++ 继承语法
- 公有、私有和保护继承
- 多重继承
- 隐藏基类方法和对象切片导致的问题

### 继承基础

### 继承基础

What Tom Smith inherits from his forefathers is first and foremost his family name that makes him a Smith. In addition, he inherits certain values that his parents have taught him and a skill at sculpting wood that has been the Smith family occupation for many generations. These attributes collectively identify Tom as a member of the Smith family tree.

汤姆·史密斯从祖先那里继承的，首先是他的姓氏，这使他成为一名史密斯。此外，他还继承了父母教给他的某些价值观，以及雕刻木材的技能——这已是史密斯家族许多代人的职业。这些属性共同将汤姆确认为史密斯家族树的一员。

In programming parlance, you are often faced with situations where components being managed have similar attributes, differing minutely in details or in behavior. One way to programmatically model this situation is by making every component a class, where each class implements all attributes and re-implements the common ones. Another solution is using inheritance to allow classes that are similar to derive from a base class that contains common attributes and implements common functionality. The derived classes overriding this base functionality implement behavior that makes each class unique; this is often the preferred way. Figure 10.1 illustrates inheritance in the world of object-oriented programming.

用编程术语来说，你经常会遇到这种情况：被管理的组件具有相似的属性，仅在细节或行为上略有不同。以编程方式建模这种情况的一种方法是将每个组件设为一个类，每个类实现所有属性并重新实现公共属性。另一种解决方案是使用继承，允许相似的类从包含公共属性并实现公共功能的基类派生。派生类重写此基础功能，实现使每个类独一无二的行为；这通常是首选方式。图 10.1 说明了面向对象编程世界中的继承。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_290_0.png)

Figure 10.1 Inheritance between classes.

图 10.1 类之间的继承。

### 继承与派生

### 继承与派生

Figure 10.1 shows a diagrammatic relationship between a base class and its derived classes. It might not be easy right now to visualize what a base class or a derived class could be. Try to understand that a derived class inherits from the base class and in that sense is a base class (just as Tom is a Smith).

图 10.1 展示了基类与其派生类之间的图示关系。目前可能不容易直观地理解基类或派生类是什么。试着理解：派生类从基类继承，在某种意义上它就是一个基类（正如汤姆是一名史密斯）。

### 注意

### 注意

> The “is-a” relationship between a derived class and its base class is applicable only to public inheritance. This lesson starts with public inheritance to help you understand the concept of inheritance using the most frequent form of inheritance before moving on to private or protected inheritance.

> 派生类与其基类之间的“是一种”关系仅适用于公有继承。本课从公有继承开始，帮助你使用最常见的继承形式理解继承概念，然后再转向私有或保护继承。

To make understanding this concept easy, think of a base class Bird. Classes derived from Bird include the classes Crow, Parrot, and Kiwi. A Bird class would define the most basic attributes of a bird, such as “is feathered,” “has wings,” “lays eggs,” “can fly,” and so on. Derived classes such as Crow, Parrot, and Kiwi inherit these attributes to customize them. (For example, a Kiwi class that represents a flightless bird would contain no implementation of fly().) Table 10.1 demonstrates a few more examples of inheritance.

为了方便理解这个概念，请考虑一个基类 Bird。从 Bird 派生的类包括 Crow、Parrot 和 Kiwi。Bird 类将定义鸟类的最基本属性，例如“有羽毛”、“有翅膀”、“下蛋”、“会飞”等等。Crow、Parrot 和 Kiwi 等派生类继承这些属性以对其进行定制。（例如，代表不会飞的鸟类的 Kiwi 类将不包含 fly() 的实现。）表 10.1 展示了更多继承示例。

### 表 10.1 取自日常生活的公有继承示例

### 表 10.1 取自日常生活的公有继承示例

| Base Class | Examples of Derived Classes |
| :--- | :--- |
| Fish | Goldfish, Carp, Tuna (Tuna is a Fish) |
| Mammal | Human, Elephant, Lion, Platypus (Platypus is a Mammal) |
| Bird | Crow, Parrot, Ostrich, Kiwi, Platypus (Platypus is a Bird, too!) |
| Shape | Circle, Polygon (Polygon is a Shape) |
| Polygon | Triangle, Octagon (Octagon is a Polygon, which in turn is a Shape) |

| 基类 | 派生类示例 |
| :--- | :--- |
| 鱼 | 金鱼、鲤鱼、金枪鱼（金枪鱼是一种鱼） |
| 哺乳动物 | 人类、大象、狮子、鸭嘴兽（鸭嘴兽是一种哺乳动物） |
| 鸟 | 乌鸦、鹦鹉、鸵鸟、奇异鸟、鸭嘴兽（鸭嘴兽也是一种鸟！） |
| 形状 | 圆形、多边形（多边形是一种形状） |
| 多边形 | 三角形、八边形（八边形是一种多边形，而多边形又是一种形状） |

These examples show that when you put on your object-oriented programming glasses, you see examples of inheritance in many objects around you. Fish is a base class for a Tuna because a tuna, like a carp, is a fish. The Fish class presents all fish-like characteristics such as being cold-blooded. However, a tuna differs from carp in the way it looks and swims, as well as in the fact that it is a saltwater fish. Thus, Tuna and Carp inherit common characteristics from a common base class Fish, but they specialize the base class attributes to distinguish themselves from each other. This is illustrated in Figure 10.2.

这些示例表明，当你戴上面向对象编程的“眼镜”时，你会在周围许多对象中看到继承的示例。鱼是金枪鱼的基类，因为金枪鱼像鲤鱼一样是一种鱼。鱼类呈现所有类似鱼的特征，例如变温动物。然而，金枪鱼在外观和游泳方式上与鲤鱼不同，而且它是一种海水鱼。因此，金枪鱼和鲤鱼从共同的基类鱼继承共同特征，但它们对基类属性进行专门化处理，以彼此区分。图 10.2 说明了这一点。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_292_0.png)

Figure 10.2 Hierarchical relationship between Tuna, Carp, and Fish.

图 10.2 金枪鱼、鲤鱼和鱼之间的层次关系。

A platypus can swim, but it is a special animal with mammalian characteristics such as feeding its young with milk, avian (bird-like) characteristics such as laying eggs, and reptilian characteristics such as being venomous. Thus, you can imagine a class Platypus inheriting from two base classes, Mammal and Bird, to inherit mammalian and avian features. This form of inheritance is called multiple inheritance, and it is discussed later in this lesson.

鸭嘴兽会游泳，但它是一种特殊的动物，具有哺乳动物特征（如哺乳）、鸟类（鸟类般）特征（如下蛋）和爬行动物特征（如有毒）。因此，你可以想象一个类 Platypus 从两个基类 Mammal 和 Bird 继承，以继承哺乳动物和鸟类特征。这种继承形式称为多重继承，将在本课后面讨论。

### C++ 派生语法

### C++ 派生语法

How would you inherit the class Carp from the class Fish, or, in general, a class Derived from a class Base? C++ syntax for doing this would be the following:

如何从类 Fish 继承类 Carp，或者更一般地，从类 Base 继承类 Derived？为此的 C++ 语法如下：

```
class Base
{
    // ... base class members
};

class Derived: access-specifier Base
{
    // ... derived class members
};
```

access-specifier can be public (most frequently used), where a “derived class is a base class” relationship; private; or protected, for a “derived class has a base class” relationship.

access-specifier 可以是 public（最常用），表示“派生类是一种基类”的关系；private；或者 protected，表示“派生类拥有一个基类”的关系。

An inheritance hierarchical representation for a class Carp that derives from the class Fish would be

类 Carp 从类 Fish 派生的继承层次表示如下：

```
class Fish // base class
{
    // ... Fish's members
};

class Carp:public Fish // derived class
{
    // ... Carp's members
};
```

A compile-worthy declaration of a class Carp and a class Tuna that derive from the class Fish is provided in Listing 10.1.

清单 10.1 提供了从类 Fish 派生的类 Carp 和类 Tuna 的可编译声明。

### 关于术语的说明

### 关于术语的说明

When reading about inheritance, you will come across terms such as inherits from and derives from, which essentially mean the same thing.

阅读有关继承的内容时，你会遇到 inherits from 和 derives from 等术语，它们基本上意思相同。

Similarly, the base class is also called the superclass. A class that derives from the base class, also known as a derived class, can be called a subclass.

同样，基类也称为超类。从基类派生的类（也称为派生类）可以称为子类。

### 输入

### 输入

### 清单 10.1 使用鱼类世界演示的简单继承层次

### 清单 10.1 使用鱼类世界演示的简单继承层次

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5: public:
6: bool isFreshWaterFish;
7:
8: void Swim()
9: {
10: if (isFreshWaterFish)
11: cout << "Swims in lake" << endl;
12: else
13: cout << "Swims in sea" << endl;
14: }
15: };
16:
17: class Tuna: public Fish
18: {
19: public:
20: Tuna()
21: {
22: isFreshWaterFish = false;
23: }
24: };
25:
26: class Carp: public Fish
27: {
28: public:
29: Carp()
30: {
31: isFreshWaterFish = true;
32: }
33: };
34:
35: int main()
36: {
37: Carp myLunch;
38: Tuna myDinner;
39:
40: cout << "About my food:" << endl;
41:
42: cout << "Lunch: ";
43: myLunch.Swim();
44:
45: cout << "Dinner: ";
46: myDinner.Swim();
47:
48: return 0;
49: }
```

### 输出

### 输出

About my food:
Lunch: Swims in lake
Dinner: Swims in sea

关于我的食物：
午餐：在湖中游泳
晚餐：在海中游泳

### 分析

### 分析

Note Lines 37 and 38 in `main()`, which create instances of the classes `Carp` and `Tuna`, respectively, called `myLunch` and `myDinner`. Lines 43 and 46 are where you ask your lunch and dinner to swim by invoking the method `Swim()`. Now, look at the class definitions of `Tuna` in Lines 17 through 24 and `Carp` in Lines 26 through 33. As you can see, these classes are compact, with their constructors setting the Boolean flag in the base class `Fish::isFreshWaterFish` to the appropriate values. This flag is later used in the function `Fish::Swim()`. Neither of the two derived classes seems to define the method `Swim()` that you have managed to successfully invoke in `main()`. This is because `Swim()` is a public member of the base class `Fish` that the other classes inherit from, as defined in Lines 8 through 14. This public inheritance in Lines 17 and 26 automatically exposes the base class's public members, including the method `Swim()`, through instances of the derived classes `Carp` and `Tuna`, which you invoke in `main()`.

请注意 `main()` 中的第 37 行和第 38 行，它们分别创建了类 `Carp` 和类 `Tuna` 的实例，名为 `myLunch` 和 `myDinner`。第 43 行和第 46 行是你通过调用方法 `Swim()` 让你的午餐和晚餐游泳的地方。现在，请查看第 17 至 24 行中类 `Tuna` 的类定义以及第 26 至 33 行中类 `Carp` 的类定义。如你所见，这些类很紧凑，它们的构造函数将基类 `Fish::isFreshWaterFish` 中的布尔标志设置为适当的值。该标志稍后在函数 `Fish::Swim()` 中使用。这两个派生类似乎都没有定义你在 `main()` 中成功调用的方法 `Swim()`。这是因为 `Swim()` 是基类 `Fish` 的公共成员，其他类从中继承，如第 8 至 14 行所定义。第 17 行和第 26 行中的公有继承会自动通过派生类 `Carp` 和 `Tuna` 的实例暴露基类的公共成员（包括方法 `Swim()`），你在 `main()` 中调用它们。

### 访问说明符关键字 `protected`

### 访问说明符关键字 `protected`

In Listing 10.1, the class `Fish` has a public attribute `isFreshWaterFish` that is set by the derived classes `Tuna` and `Carp` to customize (or *specialize*) the behavior of `Fish` and adapt it to saltwater and freshwater, respectively. However, Listing 10.1 exhibits a serious flaw: If you want, even `main()` could tamper with the Boolean flag `Fish::isFreshWaterFish`, which is public and hence open for manipulation from outside the class `Fish`:

在清单 10.1 中，类 `Fish` 有一个公共属性 `isFreshWaterFish`，由派生类 `Tuna` 和 `Carp` 设置，以定制（或*专门化*）`Fish` 的行为，并分别使其适应海水和淡水。然而，清单 10.1 存在一个严重缺陷：如果你愿意，甚至 `main()` 也可以篡改布尔标志 `Fish::isFreshWaterFish`，它是公共的，因此可以从类 `Fish` 外部进行操纵：

```
myDinner.isFreshWaterFish = true; // but Tuna isn't a fresh water fish!
```

Apparently, you need a mechanism that allows derived class members to modify chosen attributes of the base class while denying access to these attributes to everyone else. This means that you want the Boolean flag `isFreshWaterFish` in the class `Fish` to be accessible to the classes `Tuna` and `Carp` but not accessible to `main()`, which instantiates the classes `Tuna` or `Carp`. This is where the keyword `protected` helps you.

显然，你需要一种机制，允许派生类成员修改基类的选定属性，同时拒绝其他人访问这些属性。这意味着你希望类 `Fish` 中的布尔标志 `isFreshWaterFish` 对类 `Tuna` 和 `Carp` 可访问，但对实例化类 `Tuna` 或 `Carp` 的 `main()` 不可访问。关键字 `protected` 正是为此提供帮助。

### 注意

### 注意

> protected, like public and private, is also an access specifier. When you declare a class attribute or function as protected, you are effectively making it accessible to classes that derive from (and friends) from it and simultaneously making it inaccessible to everyone else outside the class, including main().

> protected 与 public 和 private 一样，也是一种访问说明符。当你将类属性或函数声明为 protected 时，你实际上使其对从中派生的类（及其友元）可访问，同时使其对类外部的其他所有人（包括 main()）不可访问。

`protected` is the access specifier you should use if you want a certain attribute in a base class to be accessible to classes that derive from this base class, as demonstrated in Listing 10.2.

如果你希望基类中的某个属性对从该基类派生的类可访问，则应使用 `protected` 作为访问说明符，如清单 10.2 所示。

### 输入

### 输入

### 清单 10.2 更好的 `Fish` 类，使用 `protected` 关键字仅将其成员属性暴露给派生类

### 清单 10.2 更好的 `Fish` 类，使用 `protected` 关键字仅将其成员属性暴露给派生类

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5:   protected:
6:     bool isFreshWaterFish; // accessible only to derived classes
7:
8:   public:
9:     void Swim()
10:    {
11:      if (isFreshWaterFish)
```





```cpp
12:             cout << "Swims in lake" << endl;
13:         else
14:             cout << "Swims in sea" << endl;
15:         }
16:     };
17:
18: class Tuna: public Fish
19: {
20: public:
21:     Tuna()
22:     {
23:         isFreshWaterFish = false; // set protected member in base
24:     }
25: };
26:
27: class Carp: public Fish
28: {
29: public:
30:     Carp()
31:     {
32:         isFreshWaterFish = true;
33:     }
34: };
35:
36: int main()
37: {
38:     Carp myLunch;
39:     Tuna myDinner;
40:
41:     cout << "About my food" << endl;
42:
43:     cout << "Lunch: ";
44:     myLunch.Swim();
45:
46:     cout << "Dinner: ";
47:     myDinner.Swim();
48:
49:     // uncomment line below to see that protected members
50:     // are not accessible from outside the class hierarchy
51:     // myLunch.isFreshWaterFish = false;
52:
53:     return 0;
54: }
```

### 输出

### 分析

尽管清单 10.2 的输出与清单 10.1 的输出相同，但类 Fish（定义在第 3 至 16 行）中有许多根本性的变化。第一个也是最重要的变化是，布尔成员 Fish::isFreshWaterFish 现在是一个受保护属性，因此，它无法通过 main() 访问，如第 51 行所示。（如果取消注释，你会得到编译器错误。）尽管如此，Fish 的这个成员，带有访问说明符 protected，可从派生类 Tuna 和 Carp 访问，如第 23 行和第 32 行所示。这个小程序有效地演示了使用关键字 protected 来确保需要继承的基类属性受到保护，不会被类层次结构之外的代码访问。

这是面向对象编程的一个重要方面。你可以结合数据抽象和继承，确保派生类可以安全地继承基类属性，而这些属性不能被层次结构之外的任何人篡改。

## 基类初始化：向基类传递参数

如果基类包含一个在实例化时需要参数的重载构造函数，会怎样？在构造派生类时，如何实例化这样的基类？答案在于使用初始化列表，并通过派生类的构造函数调用适当的基类构造函数，如下面的代码所示：

```cpp
class Base
{
public:
    Base(int someNumber) // overloaded constructor
    {
        // Use someNumber
    }
};

class Derived: public Base
{
public:
    Derived() : Base(25) // instantiate Base with argument 25
    {
        // derived class constructor code
    }
};
```

这种机制在类 Fish 中非常有用，通过向 Fish 的构造函数提供一个布尔输入参数来初始化 Fish::isFreshWaterFish，这个基类 Fish 可以确保每个派生类都必须说明鱼是淡水鱼还是海水鱼，如清单 10.3 所示。

### 输入

### 清单 10.3 带初始化列表的派生类构造函数

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5:protected:
6:bool isFreshWaterFish; // accessible only to derived classes
7:
8:public:
9:// Fish constructor
10:Fish(bool isFreshWater) : isFreshWaterFish(isFreshWater) {}
11:
12:void Swim()
13:{
14:if (isFreshWaterFish)
15:cout << "Swims in lake" << endl;
16:else
17:cout << "Swims in sea" << endl;
18:}
19:};
20:
21:class Tuna: public Fish
22:{
23:public:
24:Tuna(): Fish(false) {}
25:};
26:
27:class Carp: public Fish
28:{
29:public:
30:Carp(): Fish(true) {}
31:};
32:
33:int main()
34:{
35:Carp myLunch;
36:Tuna myDinner;
37:
38:cout << "About my food" << endl;
39:
40:cout << "Lunch: ";
41:myLunch.Swim();
42:
43:cout << "Dinner: ";
44:myDinner.Swim();
45:
46:return 0;
47:}
```

### 输出

关于我的食物
午餐：在湖中游泳
晚餐：在海中游泳

### 分析

Fish 现在有一个构造函数，它接受一个默认参数来初始化 Fish::isFreshWaterFish。因此，创建 Fish 对象的唯一方法是提供一个初始化受保护成员的参数。这样，类 Fish 确保受保护成员不包含随机值，特别是当派生类忘记设置它时。派生类 Tuna 和 Carp 现在被迫定义一个构造函数，用正确的参数（true 或 false，表示淡水或非淡水）实例化基类 Fish 的实例，如第 24 行和第 30 行所示。

### 注意

在清单 10.3 中，你会看到，布尔成员变量 Fish::isFreshWaterFish 从未被派生类直接访问，尽管它是受保护成员，因为该变量是通过 Fish 的构造函数设置的。

为确保最大安全性，如果派生类不需要访问基类属性，请记住将该属性标记为 private。因此，清单 10.3 的一个更优版本会将 Fish::isFreshWaterFish 设为 private，因为它仅由基类 Fish 使用。请参见清单 10.4。

## 派生类重写基类的方法

如果类 Derived 实现了与其继承的类 Base 中相同的函数，具有相同的返回值和签名，则它实际上重写了类 Base 中的方法，如下面的代码所示：

```cpp
class Base
{
public:
    void DoSomething()
    {
        // implementation code... Does something
    }
};
class Derived: public Base
{
public:
    void DoSomething()
    {
        // implementation code... Does something else
    }
};
```

因此，如果使用 `Derived` 的实例调用方法 `DoSomething()`，它将不会调用类 `Base` 中的功能。

如果类 `Tuna` 和 `Carp` 实现它们自己的 `Swim()` 方法，而该方法也存在于基类中作为 `Fish::Swim()`，那么对 `Swim` 的调用，如下面清单 10.3 摘录中的 `main()` 所示，将导致调用 `Tuna::Swim()` 的本地实现，这实际上会重写基类的 `Fish::Swim()` 方法：

```
36: Tuna myDinner;
// ...other lines
44: myDinner.Swim();
```

这由清单 10.4 演示。

### 输入

### 清单 10.4 派生类 `Tuna` 和 `Carp` 重写基类 `Fish` 中的方法 `Swim()`

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5:   private:
6:     bool isFreshWaterFish;
7:
8:   public:
9:     // Fish constructor
10:    Fish(bool isFreshWater) : isFreshWaterFish(isFreshWater) {}
11:
12:    void Swim()
13: {
14: if (isFreshWaterFish)
15: cout << "Swims in lake" << endl;
16: else
17: cout << "Swims in sea" << endl;
18: }
19: };
20:
21: class Tuna: public Fish
22: {
23: public:
24: Tuna(): Fish(false) {}
25:
26: void Swim()
27: {
28: cout << "Tuna swims real fast" << endl;
29: }
30: };
31:
32: class Carp: public Fish
33: {
34: public:
35: Carp(): Fish(true) {}
36:
37: void Swim()
38: {
39: cout << "Carp swims real slow" << endl;
40: }
41: };
42:
43: int main()
44: {
45: Carp myLunch;
46: Tuna myDinner;
47:
48: cout << "About my food" << endl;
49:
50: cout << "Lunch: ";
51: myLunch.Swim();
52:
53: cout << "Dinner: ";
54: myDinner.Swim();
55:
56: return 0;
57: }
```

### 输出

关于我的食物
午餐：鲤鱼游得很慢
晚餐：金枪鱼游得很快

### 分析

输出表明，第 51 行的 myLunch.Swim() 调用 Carp::Swim()，该函数定义在第 37 至 40 行。同样，第 54 行的 myDinner.Swim() 调用 Tuna::Swim()，该函数定义在第 26 至 29 行。换句话说，基类 Fish 中的 Fish::Swim() 实现（如第 12 至 18 行所示）被派生自 Fish 的类 Tuna 和 Carp 定义的相同函数 Swim() 所重写。调用 Fish::Swim() 的唯一方法是让 main() 使用作用域解析运算符 (::) 显式调用 Fish::Swim()，如本课后面所示。

## 调用基类的重写方法

在清单 10.4 中，你看到派生类 Tuna 通过实现其版本的函数来重写 Fish 中的 Swim() 函数的示例。基本上：

```
Tuna myDinner;
myDinner.Swim(); // will invoke Tuna::Swim()
```

如果你想通过 main() 调用清单 10.4 中的 Fish::Swim()，你需要以以下方式使用作用域解析运算符 (::)：

```
myDinner.Fish::Swim(); // invokes Fish::Swim() using instance of Tuna
```

紧随其后的清单 10.5 演示了使用派生类实例调用基类成员的过程。

## 在派生类中调用基类的方法

通常，Fish::Swim() 将包含适用于所有鱼（包括金枪鱼和鲤鱼）的通用游泳实现。如果你在 Tuna::Swim() 和 Carp::Swim() 中的专用实现需要重用基类的通用实现 Fish::Swim()，你需要使用作用域解析运算符 (::)，如下面的代码所示：

```cpp
class Carp: public Fish
{
public:
Carp(): Fish(true) {}

void Swim()
{
cout << "Carp swims real slow" << endl;
Fish::Swim(); // invoke base class function using operator::
```




}
};

这在清单 10.5 中有所演示。

### 输入

## 清单 10.5 使用作用域解析运算符 (::) 从派生类和 main() 中调用基类函数

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5: private:
6: bool isFreshWaterFish;
7:
8: public:
9: // Fish constructor
10: Fish(bool isFreshWater) : isFreshWaterFish(isFreshWater) {}
11:
12: void Swim()
13: {
14: if (isFreshWaterFish)
15: cout << "Swims in lake" << endl;
16: else
17: cout << "Swims in sea" << endl;
18: }
19: };
20:
21: class Tuna: public Fish
22: {
23: public:
24: Tuna(): Fish(false) {}
25:
26: void Swim()
27: {
28: cout << "Tuna swims real fast" << endl;
29: }
30: };
31:
32: class Carp: public Fish
33: {
34: public:
35: Carp(): Fish(true) {}
36: void Swim()
37: {
38:     cout << "Carp swims real slow" << endl;
39:     Fish::Swim();
40: }
41: };
42: };
43:
44: int main()
45: {
46:     Carp myLunch;
47:     Tuna myDinner;
48:
49:     cout << "Getting my food to swim" << endl;
50:
51:     cout << "Lunch: ";
52:     myLunch.Swim();
53:
54:     cout << "Dinner: ";
55:     myDinner.Fish::Swim();
56:
57:     return 0;
58: }
```

### 输出

Getting my food to swim
Lunch: Carp swims real slow
Swims in lake
Dinner: Swims in sea

### 分析

第 37 至 41 行中的 Carp::Swim() 演示了如何使用作用域解析运算符 (::) 调用基类函数 Fish::Swim()。另一方面，第 55 行展示了如何在 main() 中，给定派生类 Tuna 的一个实例，使用作用域解析运算符 (::) 来调用基类方法 Fish::Swim()。

## 派生类隐藏基类的方法

重写可以采取一种极端形式，其中 Tuna::Swim() 可能会隐藏所有可用的 Fish::Swim() 重载版本，甚至在使用重载版本时导致编译失败；因此，这种形式称为隐藏。请参见清单 10.6。

### 输入

## 清单 10.6 使用 Tuna::Swim() 隐藏重载方法 Fish::Swim(bool)

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5: public:
6: void Swim()
7: {
8: cout << "Fish swims... !" << endl;
9: }
10: void Swim(bool isFreshWaterFish) // overloaded version
11: {
12: if (isFreshWaterFish)
13: cout << "Swims in lake" << endl;
14: else
15: cout << "Swims in sea" << endl;
16: }
17: };
18: class Tuna: public Fish
19: {
20: public:
21: void Swim()
22: {
23: cout << "Tuna swims real fast" << endl;
24: }
25: };
26: int main()
27: {
28: Tuna myDinner;
29: cout << "About my food" << endl;
30: // myDinner.Swim(false); //failure: Tuna::Swim() hides Fish::Swim(bool)
31: myDinner.Swim();
32: return 0;
33: }
```

### 分析

此版本的类 `Fish` 与您迄今所见的版本略有不同。除了是一个用于解释手头问题的最小版本之外，此版本的 `Fish` 包含两个 `Swim()` 的重载方法：一个不带参数，如第 6 至 9 行所示，另一个带 `bool` 参数，如第 11 至 17 行所示。由于 `Tuna` 从 `Fish` 公有继承，如第 20 行所示，您期望通过类 `Tuna` 的实例可以使用 `Fish::Swim()` 的两个版本，这并没错。然而，事实是，`Tuna` 实现其自己的 `Tuna::Swim()`，如第 23 至 26 行所示，导致编译器隐藏了 `Fish::Swim(bool)`。如果您取消注释第 35 行，将会出现编译失败。

所以，如果您想通过 `Tuna` 的实例调用 `Fish::Swim(bool)` 函数，可以使用以下任一解决方案：

- 解决方案 1：在 `main()` 中使用作用域解析运算符：

  ```
  myDinner.Fish::Swim();
  ```

- 解决方案 2：在类 `Tuna` 中使用关键字 `using` 以取消隐藏类 `Fish` 中的 `Swim()`：

  ```
  class Tuna: public Fish
  {
  public:
      using Fish::Swim; // unhide all Swim() methods in class Fish

      void Swim()
      {
          cout << "Tuna swims real fast" << endl;
      }
  };
  ```

- 解决方案 3：在类 `Tuna` 中重写 `Swim()` 的所有重载变体（例如，通过 `Tuna::Fish(...)` 调用 `Fish::Swim(...)` 的方法）：

  ```
  class Tuna: public Fish
  {
  public:
      void Swim(bool isFreshWaterFish)
      {
          Fish::Swim(isFreshWaterFish);
      }

      void Swim()
      {
          cout << "Tuna swims real fast" << endl;
      }
  };
  ```

### 构造顺序

当您创建从类 `Fish` 派生的类 `Tuna` 的对象时，`Tuna` 的构造函数是在类 `Fish` 的构造函数之前还是之后被调用？此外，在类层次结构中对象实例化期间，`Fish::isFreshWaterFish` 等成员属性的顺序是什么？幸运的是，实例化序列是标准化的。基类对象在派生类之前实例化。因此，`Tuna` 的 `Fish` 部分首先被构造，以便当类 `Tuna` 被实例化时，成员属性——特别是类 `Fish` 中包含的受保护和公共属性——已准备好供使用。在类 `Fish` 和 `Tuna` 的实例化过程中，成员属性（例如 `Fish::isFreshWaterFish`）在构造函数 `Fish::Fish()` 被调用之前被实例化，确保在构造函数处理它们之前成员属性已准备就绪。`Tuna::Tuna()` 也是如此。

### 析构顺序

当 `Tuna` 的实例超出作用域时，析构顺序与构造顺序相反。派生类 `Tuna::~Tuna()` 的析构函数首先被调用，随后是基类 `Fish::~Fish()` 的析构函数。清单 10.7 是一个简单示例，演示了构造顺序和析构顺序。

### 输入

## 清单 10.7 基类和派生类及其成员的构造顺序和析构顺序

```
0: #include <iostream>
1: #include <iostream>
2:
3: class FishDummyMember
4: {
5: public:
6: FishDummyMember()
7: {
8: cout << "FishDummyMember constructor" << endl;
9: }
10:
11: ~FishDummyMember()
12: {
13: cout << "FishDummyMember destructor" << endl;
14: }
15: };
16:
17: class Fish
18: {
19:     protected:
20:         FishDummyMember dummy;
21:     public:
22:         // Fish constructor
23:         Fish()
24:         {
25:             cout << "Fish constructor" << endl;
26:         }
27:         ~Fish()
28:         {
29:             cout << "Fish destructor" << endl;
30:         }
31:     };
32: class TunaDummyMember
33: {
34: public:
35:     TunaDummyMember()
36:     {
37:         cout << "TunaDummyMember constructor" << endl;
38:     }
39:     ~TunaDummyMember()
40:     {
41:         cout << "TunaDummyMember destructor" << endl;
42:     }
43: };
44: class Tuna: public Fish
45: {
46: private:
47:     TunaDummyMember dummy;
48: public:
49:     Tuna()
50:     {
51:         cout << "Tuna constructor" << endl;
52:     }
53:     ~Tuna()
54:     {
55:         cout << "Tuna destructor" << endl;
56:     }
57: };
58:
59: int main()
60: {
61:     Tuna myDinner;
62: }
```

### 输出

FishDummyMember constructor
Fish constructor
TunaDummyMember constructor
Tuna constructor
Tuna destructor
TunaDummyMember destructor
Fish destructor
FishDummyMember destructor

### 分析

考虑到 main()（第 66 至 69 行）生成的输出量，它相当简短。仅实例化类 Tuna 就足以生成这些输出行，因为所有相关类的构造函数和析构函数中都插入了 cout 语句。为了理解成员变量如何实例化和销毁，您定义了两个虚拟类 FishDummyMember 和 TunaDummyMember，并在它们的构造函数和析构函数中使用了 cout。类 Fish 和 Tuna 各包含一个这些虚拟类的成员，如第 20 行和第 52 行所示。输出表明，当实例化此类 Tuna 的对象时，实例化实际上是从层次结构的顶部开始的。因此，类 Tuna 的基类 Fish 部分首先被实例化，在此过程中，类 Fish 的成员——即 Fish::dummy——首先被实例化。随后是类 Fish 的构造函数，它在 dummy 等成员属性构建完成后正确执行。基类构建完成后，Tuna 的实例化继续先实例化成员 Tuna::dummy，然后执行 Tuna::Tuna() 中的构造函数代码。输出表明，析构顺序正好是相反的。

## 私有继承

私有继承与公有继承（即您迄今所见的继承）不同，其区别在于在派生类声明从基类继承的那一行中使用关键字 private：

```
class Base
{
    // ... base class members and methods
```




```cpp
};
class Derived: private Base // private inheritance
{
// ... derived class members and methods
};
```

基类的私有继承意味着基类的所有公共成员和属性对于持有派生类实例的任何人来说都是私有的（即不可访问）。换句话说，即使类 `Base` 的公共成员和方法，也只能由类 `Derived` 使用，而不能由任何持有 `Derived` 实例的其他人使用。

这与你自第 10.1 示例以来一直在跟随的 `Tuna` 和基类 `Fish` 的示例形成鲜明对比，第 10.1 示例中的 `main()` 可以在 `Tuna` 的实例上调用函数 `Fish::Swim()`，因为 `Fish::Swim()` 是公共方法，并且类 `Tuna` 使用公共继承从类 `Fish` 派生。

因此，对于继承层次结构外部的世界来说，私有继承本质上不意味着 is-a 关系。由于私有继承允许基类属性和方法仅由从基类派生的子类使用，这种关系也称为 has-a 关系。表 10.2 列出了你在日常生活中见到的一些事物中私有继承的几个示例。

## 表 10.2 日常生活中的私有继承示例

| 基类 | 派生类示例 |
| :--- | :--- |
| Motor | Car（汽车具有一个 Motor） |
| Heart | Mammal（哺乳动物具有一个 Heart） |
| Bulb | Lamp（灯具具有一个 Bulb） |

清单 10.8 演示了汽车与其电机之间的私有继承关系。

## 输入

## 清单 10.8 通过私有继承与 Motor 类相关的 Car 类

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: class Motor
4: {
5:     public:
6:         void SwitchIgnition()
7:         {
8:             cout << "Ignition ON" << endl;
9:         }
10:        void PumpFuel()
11:        {
12:            cout << "Fuel in cylinders" << endl;
13:        }
14:        void FireCylinders()
15:        {
16:            cout << "Vroooom" << endl;
17:        }
18:    };
19:
20: class Car:private Motor // private inheritance
21: {
22:     public:
23:         void Move()
24:         {
25:             SwitchIgnition();
26:             PumpFuel();
27:             FireCylinders();
28:         }
29: };
30: int main()
31: {
32:     Car myDreamCar;
33:     myDreamCar.Move();
34:     return 0;
35: }
```

## 输出

Ignition ON
Fuel in cylinders
Vroooom

## 分析

在第 3 到 18 行中定义的类 `Motor` 很简单；它有三个公共成员函数，分别用于切换点火、泵送燃料和点火气缸。如第 20 行所示，类 `Car` 使用关键字 `private` 从 Motor 继承。因此，公共函数 `Car::Move()` 调用来自基类 `Motor` 的成员。如果你尝试在 `main()` 中插入以下内容：`myDreamCar.PumpFuel(); // cannot access base's public member`，编译将失败，并出现类似 `error C2247: Motor::PumpFuel not accessible because 'Car' uses 'private' to inherit from 'Motor.'` 的错误。

## 说明

如果另一个类 `RaceCar` 必须从 `Car` 继承，那么无论 `RaceCar` 和 `Car` 之间的继承性质如何，`RaceCar` 都无法访问基类 `Motor` 的任何公共成员或函数。这是因为 `Car` 和 `Motor` 之间的关系是私有继承，这意味着除了 `Car` 之外的所有实体在使用 `Car` 的实例时，对 `Base` 的公共和受保护成员都具有私有访问权限（即无访问权限）。

换句话说，在编译器计算一个类是否应该能够访问基类的公共或受保护成员时，最严格的访问说明符占主导地位。

## 受保护继承

受保护继承与公共继承的不同之处在于，在派生类声明其从基类继承的行中使用关键字 `protected`：

```cpp
class Base
{
    // ... base class members and methods
};

class Derived: protected Base    // protected inheritance
{
    // ... derived class members and methods
};
```

受保护继承与私有继承在以下方面相似：

- 它也表示 has-a 关系。
- 它也允许派生类访问 `Base` 的所有公共和受保护成员。
- 继承层次结构外部持有 `Derived` 实例的人无法访问 `Base` 的公共成员。

然而，当涉及到派生类本身被继承时，受保护继承略有不同：

```cpp
class Derived2: protected Derived
{
 // can access public & protected members of Base
};
```

受保护继承层次结构允许子类的子类（即 Derived2）访问 Base 类的公共和受保护成员，如清单 10.9 所示。如果 Derived 和 Base 之间的继承是私有的，则不可能做到这一点。

## 输入

## 清单 10.9 RaceCar 类，它从 car 类派生，而 car 类又从 Motor 类派生，使用受保护继承

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: class Motor
4: {
5: public:
6: void SwitchIgnition()
7: {
8: cout << "Ignition ON" << endl;
9: }
10:
11: void PumpFuel()
12: {
13: cout << "Fuel in cylinders" << endl;
14: }
15: void FireCylinders()
16: {
17: cout << "Vroooom" << endl;
18: }
19: };
20:
21: class Car:protected Motor
22: {
23: public:
24: void Move()
25: {
26: SwitchIgnition();
27: PumpFuel();
28: FireCylinders();
29: }
30: };
31: class RaceCar:protected Car
32: {
33:     public:
34:         void Move()
35:         {
36:             SwitchIgnition(); // RaceCar has access to members of
37:             PumpFuel(); // base Motor due to "protected" inheritance
38:             FireCylinders(); // between RaceCar & Car, Car & Motor
39:             FireCylinders();
40:             FireCylinders();
41:         }
42:     };
43:
44:     int main()
45:     {
46:         RaceCar myDreamCar;
47:         myDreamCar.Move();
48:
49:         return 0;
50:     }
```

## 输出

Ignition ON
Fuel in cylinders
Vroooom
Vroooom
Vroooom

## 分析

如第 20 行所示，类 Car 使用受保护继承从 Motor 继承。如第 31 行所示，类 RaceCar 使用受保护继承从类 Car 继承。如你所见，RaceCar::Move() 的实现使用了在基类 Motor 中定义的公共方法。通过中间基类 Car 访问终极基类 Motor 的权限受 Car 和 Motor 之间关系的约束。如果这是私有而不是受保护的，RaceCar 将无法访问 Motor 的公共成员，因为编译器会选择最严格的相关访问说明符。请注意，类 Car 和 RaceCar 之间关系的性质对访问基类 Motor 没有影响，而 Car 和 Motor 之间的关系则有影响。因此，即使你将第 31 行中的 protected 改为 public 或 private，该程序的编译命运也将保持不变。

## 注意

> 只有在不得不使用时才使用私有或受保护继承。在大多数使用私有继承的情况下，例如 `Car` 和 `Motor`，都有很好的替代方案。在这种情况下，`Motor` 本可以是类 `Car` 的一个成员属性，而不是超类。通过让它从类 `Motor` 继承，你基本上将 `Car` 限制为只能有一个电机——与将类 `Motor` 的实例作为私有成员相比，没有显著收益。

汽车已经发展，例如，混合动力汽车除了传统电机外，还有一个电动机。对于类 `Car` 的继承层次结构，在与这种发展一起使用时将成为瓶颈。

## 说明

将 `Motor` 的实例作为私有成员而不是从它继承，称为组合或聚合。类 `Car` 可能如下所示：

```cpp
class Car
{
private:
    Motor heartOfCar; // private member instead of base class

public:
    void Move()
    {
        heartOfCar.SwitchIgnition();
        heartOfCar.PumpFuel();
        heartOfCar.FireCylinders();
    }
};
```

这可以是良好的设计，因为它使你能够轻松地将更多电机作为成员属性添加到现有的 `Car` 类中，而无需更改其继承层次结构或设计。

## 切片问题

当程序员执行以下操作时会发生什么？

```cpp
Derived objDerived;
Base objectBase = objDerived;
```

或者，如果程序员执行以下操作会怎样？

```cpp
void UseBase(Base input);
```



```
...
Derived objDerived;
UseBase(objDerived); // copy of objDerived will be sliced and sent
```

在这两种情况下，Derived 类型的对象都被复制到了另一个 Base 类型的对象中，要么是通过赋值显式进行，要么是作为参数传递。在这些情况下，编译器只复制 objDerived 的 Base 部分——而不是完整对象。属于 Derived 的数据成员所包含的信息在此过程中丢失。这种情况是未预料到的，而这种不想要的、使 Derived 成为 Base 特化版本的那部分数据的缩减，称为切片。

## Caution

> 为避免切片问题，请不要按值传递参数。应将参数作为指向基类的指针或指向基类的引用（可选地使用 const）来传递。

## Multiple Inheritance

在本课前面，您了解到在某些情况下，多重继承可能很有用，例如鸭嘴兽的情况。鸭嘴兽部分是哺乳动物，部分鸟类，部分爬行动物。对于此类情况，C++ 允许一个类从两个或多个基类派生：

```
class Derived: access-specifier Base1, access-specifier Base2
{
// class members
};
```

如图 10.3 所示，Platypus 类的类图与金鲑和鲤鱼（请参阅图 10.2）的类图不同。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_317_0.png)

图 10.3 类 *Platypus* 与类 *Mammal*、*Reptile* 和 *Bird* 的关系。

因此，类 *Platypus* 的 C++ 表示形式如下：

```
class Platypus: public Mammal, public Reptile, public Bird
{
    // ... platypus members
};
```

清单 10.10 使用 *Platypus* 类来演示多重继承。

## Input

## Listing 10.10 Using Multiple Inheritance to Model a Platypus That Is Part Mammal, Part Bird, and Part Reptile

```
0: #include <iostream>
1: using namespace std;
2:
3: class Mammal
4: {
5: public:
6: void FeedBabyMilk()
7: {
8: cout << "Mammal: Baby says glug!" << endl;
9: }
10: };
11: class Reptile
12: {
13: public:
14: void SpitVenom()
15: {
16: cout << "Reptile: Shoo enemy! Spits venom!" << endl;
17: }
18: };
19: class Bird
20: {
21: public:
22: void LayEggs()
23: {
24: cout << "Bird: Laid my eggs, am lighter now!" << endl;
25: }
26: };
27: class Platypus: public Mammal, public Bird, public Reptile
28: {
29: public:
30: void Swim()
31: {
32: cout << "Platypus: Voila, I can swim!" << endl;
33: }
34: };
35: int main()
36: {
37: Platypus realFreak;
38: realFreak.LayEggs();
39: realFreak.FeedBabyMilk();
40: realFreak.SpitVenom();
41: realFreak.Swim();
42: return 0;
43: }
```

## Output

```
Bird: Laid my eggs, am lighter now!
Mammal: Baby says glug!
Reptile: Shoo enemy! Spits venom!
Platypus: Voila, I can swim!
```

## Analysis

第 30 至 37 行对类 `platypus` 提供了非常紧凑的定义。该类本质上只是从三个类：`Mammal`、`Reptile` 和 `Bird` 继承。第 41 至 44 行的 `main()` 能够使用名为 `realFreak` 的派生类 `Platypus` 对象来调用各个基类的这三个特性。除了调用从类 `Mammal`、`Bird` 和 `Reptile` 继承的函数外，第 45 行的 `main()` 还调用 `Platypus::Swim()`。该程序演示了多重继承的语法，以及派生类如何暴露其多个基类的所有公共属性（在此例中为公共成员函数）。

## Avoiding Inheritance Using final

有时您需要确保绝对没有类可以从某个类继承；也就是说，您要确保特定类不能用作基类。C++11 引入的说明符 `final` 正好可以帮助您实现这一点。声明为 `final` 的类不能用作基类。例如，在清单 10.10 中，类 `Platypus` 代表一个进化良好的物种。因此，您可能希望确保该类是 `final`，从而阻止所有从它继承的可能性。从清单 10.10 中取出并声明为 `final` 的类 `platypus` 版本如下所示：

```
class Platypus final: public Mammal, public Bird, public Reptile
{
public:
    void Swim()
    {
      cout << "Platypus: Voila, I can swim!" << endl;
    }
};
```

除了用于类之外，`final` 还可用于成员函数以控制多态行为。这将在第 11 课“多态性”中讨论。

> **注意**
> 
> 尽管鸭嘴兽会游泳，但在清单 10.10 中，您仍然没有让 `Platypus` 继承自 `Fish`。这是因为鸭嘴兽不是鱼！该清单并未为了重用现有 `Fish::Swim()` 函数的便利性而使用继承，因为那是糟糕的设计。公有继承应表示 is-a 关系。不应为了实现与代码重用相关的目标而滥用它。这些目标仍可通过其他方式实现。

| DO | DON'T |
| :--- | :--- |
| DO 使用公有继承层次结构来建立 is-a 关系。 | DON'T 仅为了重用一个微不足道的函数而创建继承层次结构。 |
| DO 使用私有或受保护的继承层次结构来建立 has-a 关系——但在评估其他设计选项之后再使用。 | DON'T 滥用继承。这样做可能会导致架构瓶颈，限制应用程序的可扩展性。 |
| DO 请记住，基类中的私有成员不能被任何从其派生的类访问，无论继承的性质如何。 | DON'T 编写派生类函数，使其与基类中的函数同名但具有不同的输入参数集，从而隐藏基类中的函数。 |
| DO 请记住，公有继承意味着从派生类派生的类可以访问基类的公共和受保护成员。派生类的对象可用于访问基类的公共成员。 | DON'T 按值将类的对象作为参数传递给函数；而应使用引用以避免切片错误。 |

**DO** 请记住，私有继承意味着即使是从派生类派生的类也无法访问基类的任何成员。

**DO** 请记住，受保护继承意味着从派生类派生的类可以访问基类的公共和受保护方法。但是，派生类的对象不能用于访问基类的公共成员。

## Summary

在本课中，您学习了 C++ 中继承的基础知识。您了解到公有继承是派生类与基类之间的 is-a 关系，而私有和受保护继承则创建 has-a 关系。您了解到访问说明符 protected 的应用，即仅向派生类暴露基类的属性，同时对继承层次结构外的类保持隐藏。您了解到受保护继承与私有继承的区别在于，派生类的派生类可以访问基类的公共和受保护成员，而在私有继承中则不可能。您学习了重写方法和隐藏方法的基础知识，以及如何通过 using 关键字避免不需要的方法隐藏。最后，您熟悉了说明符 final，它确保一个类不能被派生。

您现在已准备好回答一些问题，然后继续学习面向对象编程的下一个主要支柱：多态性。

## Q&A

Q. 有人要求您模拟类 `Mammal` 以及一些哺乳动物类，例如 `Human`、`Lion` 和 `Whale`。您应该使用继承层次结构吗？如果应该，使用哪一种？

A. 因为 `Human`、`Lion` 和 `Whale` 都是哺乳动物，并且本质上满足 is-a（哺乳动物）关系，因此您应该使用公有继承，其中类 `Mammal` 是基类，而 `Human`、`Lion` 和 `Whale` 等类从中继承。

Q. 术语“派生类”和“子类”之间有什么区别？

A. 这里基本上没有区别。这两个术语都用于指代从基类派生（即特化）的类。

Q. 派生类与其基类使用公有继承。它可以访问基类的私有成员吗？

A. 不可以。私有成员属性和函数不能在类外部访问——即使是派生类也不能。编译器始终确保适用的访问说明符中最严格的一个生效。此规则的例外情况适用于声明为 `friends` 的类和函数。

## Workshop

研讨会提供测验问题，帮助您巩固对所学内容的理解，并提供练习，让您有机会运用所学知识。在查看附录 E 中的答案之前，请先尝试回答测验和练习问题，并确保您理解答案后再继续学习下一课。

## Quiz

- 1. 您希望某些基类成员对派生类可访问，但对类层次结构外不可访问。您应使用哪个访问说明符？
- 2. 如果将派生类对象作为参数传递给按值获取基类参数的函数，会发生什么情况？
- 3. 您应该偏好私有继承还是组合？
- 4. `using` 关键字在继承层次结构中如何帮助您？
- 5. 类 `Derived` 私有继承自类 `Base`。另一个类 `SubDerived` 公有继承自类 `derived`。`SubDerived` 可以访问类 `Base` 的公共成员吗？

## Exercises

- 1. 如清单 10.10 所示，类 `Platypus` 的构造函数按什么顺序调用？
- 2. 展示类 `Polygon`、`Triangle` 和 `Shape` 之间的关系。
- 3. 类 `D2` 继承自类 `D1`，而 `D1` 继承自类 `Base`。为了阻止 `D2` 访问 `Base` 中的公共成员，您会使用哪个访问说明符，以及在哪里使用？





## 4. 这段代码中继承的本质是什么？如果 `Derived` 是 `struct` 而不是 `class`，你的答案会不同吗？

```
class Derived: Base
{
    // ... Derived members
};
```

## 5. BUG 追踪者：这段代码有什么问题？

```
class Derived: public Base
{
    // ... Derived members
};
void SomeFunc(Base value)
{
    // ...
}
```

## 第 11 课。多态

在学习了继承的基础、创建继承层次结构，并理解公有继承本质上模拟的是 is-a 关系之后，是时候将这些知识应用到学习面向对象编程的圣杯：多态上了。

在本课中，你将了解

- 多态的实际含义
- 虚函数的作用及使用方法
- 什么是抽象基类以及如何声明它们
- 什么是虚继承以及在哪里需要它

### 多态的基础

“Poly” 是希腊语，意为“许多”，“morph” 意为“形式”。多态是面向对象语言的一项特性，允许将不同类型的对象以相似的方式对待。本课重点介绍可通过继承层次结构在 C++ 中实现的多态行为，也称为子类型多态。

### 对多态行为的需求

在第 10 课“实现继承”中，你了解到 Tuna 和 Carp 如何从 Fish 继承公有方法 Swim()，如清单 10.1 所示。然而，Tuna 和 Carp 可能各自提供 Tuna::Swim() 和 Carp::Swim() 方法，使 Tuna 和 Carp 成为不同的游泳者。但是，由于它们各自也是 Fish，如果用户持有 Tuna 的实例并使用基类类型调用 Fish::Swim()，他最终只会执行 Fish::Swim() 的通用部分，而不会执行 Tuna::Swim()，即使该基类实例 Fish 是 Tuna 实例的一部分。此问题在清单 11.1 中演示。

### 注意

> 本课中的所有代码示例均已精简至解释问题所需的最基本内容，并尽量减少代码行数以提高可读性。

> 编程时，你应正确编写类并创建合理的继承层次结构，同时始终将应用程序的设计和目的放在考虑范围内。

### 输入

### 清单 11.1 使用属于 Tuna 的基类 Fish 实例调用方法

```
#include <iostream>
using namespace std;
class Fish
{
public:
    void Swim()
    {
        cout << "Fish swims! " << endl;
    }
};
class Tuna: public Fish
{
public:
    // override Fish::Swim
    void Swim()
    {
        cout << "Tuna swims!" << endl;
    }
};

void MakeFishSwim(Fish& inputFish)
{
    // calling Fish::Swim
    inputFish.Swim();
}

int main()
{
    Tuna myDinner;

    // calling Tuna::Swim
    myDinner.Swim();

    // sending Tuna as Fish
    MakeFishSwim(myDinner);

    return 0;
}
```

### 输出

Tuna swims!
Fish swims!

### 分析

类 Tuna 通过公有继承特化了类 Fish，如第 12 行所示。它还重写了 Fish::Swim()（main() 在第 33 行直接调用 Tuna::Swim()，并将 myDinner（Tuna 类型）作为参数传递给 MakeFishSwim()，该函数将其解释为 Fish 引用，如第 22 行的声明所示。换句话说，MakeFishSwim(Fish) 不关心传入的对象是 Tuna，将其作为 Fish 处理，并调用 Fish::Swim()。因此，输出的第二行表明同一个对象 Tuna 产生了 Fish 的输出，未体现任何特化（同样可能是 Carp）。

用户理想情况下期望的是，即使调用的方法是 Fish::Swim()，Tuna 类型的对象也应表现得像金枪鱼。换句话说，当在第 25 行调用 inputFish.Swim() 时，用户期望它执行 Tuna::Swim()。这种多态行为——即基类 Fish 的对象可以表现为其实际类型，即派生类 Tuna——可以通过将 Fish::Swim() 声明为虚函数来实现。

### 使用虚函数实现的多态行为

你可以通过指针 Fish* 或引用 Fish& 访问类型为 Fish 的对象。该对象可能仅作为 Fish 实例化，也可能是继承自 Fish 的 Tuna 或 Carp 的一部分。你不知道（也不关心）。你使用此指针或引用调用方法 Swim()，如下所示：

```
pFish->Swim();
myFish.Swim();
```

你期望的是，如果该对象是 Tuna 的一部分，则 Fish 对象像金枪鱼一样游泳；如果是 Carp 的一部分，则像鲤鱼一样游泳；如果未作为 Tuna 或 Carp 等特化类的一部分实例化，则像匿名 Fish 一样游泳。你可以通过在基类 Fish 中将函数 Swim() 声明为虚函数来确保这一点：

```
class Base
{
    virtual ReturnType FunctionName (Parameter List);
};
class Derived: public Base
{
    ReturnType FunctionName (Parameter List);
};
```

使用关键字 virtual 意味着编译器确保调用请求的基类方法的任何重写变体。因此，如果 Swim() 被声明为虚函数，则调用 myFish.Swim()（myFish 为 Fish 类型）将导致执行 Tuna::Swim()，如清单 11.2 所示。

### 输入

### 清单 11.2 将 Fish::Swim() 声明为虚方法的效果

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5: public:
6:     virtual void Swim()
7:     {
8:         cout << "Fish swims!" << endl;
9:     }
10: };
11:
12: class Tuna: public Fish
13: {
14: public:
15:     // override Fish::Swim
16:     void Swim()
17:     {
18:         cout << "Tuna swims!" << endl;
19:     }
20: };
21:
22: class Carp: public Fish
23: {
24: public:
25:     // override Fish::Swim
26:     void Swim()
27:     {
28:         cout << "Carp swims!" << endl;
29:     }
30: };
31:
32: void MakeFishSwim(Fish& inputFish)
33: {
34:     // calling virtual method Swim()
35:     inputFish.Swim();
36: }
37:
38: int main()
39: {
40:     Tuna myDinner;
41:     Carp myLunch;
42:     // sending Tuna as Fish
43:     MakeFishSwim(myDinner);
44:
45:     // sending Carp as Fish
46:     MakeFishSwim(myLunch);
47:
48:     return 0;
49: }
```

### 输出

Tuna swims!
Carp swims!

### 分析

函数 `MakeFishSwim(Fish&)` 的实现自清单 11.1 以来一字未改。然而，它产生的输出截然不同。首先，由于存在重写变体 `Tuna::Swim()` 和 `Carp::Swim()`，它们优先于 `Fish::Swim()`，因此根本没有调用 `Fish::Swim()`，因为后者已被声明为 `virtual` 函数。这是一个非常重要的进展。这意味着，即使不知道正在处理的 `Fish` 的确切类型，仅凭一个基类实例，`MakeFishSwim()` 的实现也可能导致在不同派生类中定义的不同 `Swim()` 实现被调用。

这就是多态：将不同的鱼视为常见类型 `Fish`，但确保由派生类型提供的正确 `Swim()` 实现被执行。

### 对虚析构函数的需求

清单 11.1 演示的功能有一个更阴险的一面：在存在特化时，无意中调用派生类型实例的基类功能。当函数使用类型为 `Base*` 的指针调用运算符 `delete`，而该指针实际指向类型为 `Derived` 的实例时会发生什么？

将调用哪个析构函数？请参见清单 11.3。

### 输入

### 清单 11.3 在 `Base*` 上调用运算符 `delete` 的函数

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5: public:
6: Fish()
7: {
8: cout << "Constructed Fish" << endl;
9: }
10: ~Fish()
11: {
12: cout << "Destroyed Fish" << endl;
13: }
14: };
15:
16: class Tuna: public Fish
17: {
18: public:
19: Tuna()
20: {
21: cout << "Constructed Tuna" << endl;
22: }
23: ~Tuna()
24: {
25: cout << "Destroyed Tuna" << endl;
26: }
27: };
28:
29: void DeleteFish(Fish* pFish)
30: {
31: delete pFish;
32: }
33:
34: int main()
35: {
36: cout << "Allocating a Tuna on the free store:" << endl;
37: Tuna* pTuna = new Tuna;
38: cout << "Deleting the Tuna: " << endl;
39: DeleteFish(pTuna);
40:
41: cout << "Instantiating a Tuna on the stack:" << endl;
42: Tuna myDinner;
43: cout << "Automatic destruction as it goes out of scope: \n";
44:
45: return 0;
46: }
```

### 输出

Allocating a Tuna on the free store:



Constructed Fish
Constructed Tuna
Deleting the Tuna:
Destroyed Fish
Instantiating a Tuna on the stack:
Constructed Fish
Constructed Tuna
Automatic destruction as it goes out of scope:
Destroyed Tuna
Destroyed Fish

## 分析

main() 在自由存储区上使用 `new`（第 37 行）创建一个 `Tuna` 实例，然后通过在第 39 行使用服务函数 `deleteFish()` 释放已分配的内存。为了进行比较，另一个 `Tuna` 实例在第 42 行作为栈上的局部变量 `myDinner` 创建，并在 `main()` 结束时超出作用域。输出由类 `Fish` 和 `Tuna` 的构造函数和析构函数中的 `cout` 语句生成。请注意，虽然 `Tuna` 和因此的 `Fish` 都在第 37 行的 `new` 运算符在自由存储区上构造，但第 39 行 `deleteFish()` 对已分配内存的销毁是部分的。`delete` 期间未调用 `Tuna` 的析构函数；相反，只调用了 `Fish` 的销毁。这与局部成员 `myDinner` 的构造和销毁形成鲜明对比，后者会调用所有构造函数和析构函数。第 10 课在清单 10.7 中演示了继承层次结构中类构造和销毁的正确顺序，表明需要调用所有析构函数，包括 `~Tuna()`。显然，有些地方出了问题。

这种缺陷意味着，如果使用 `Base*` 类型的指针调用 `delete`，那么使用 `new` 在自由存储区上实例化的派生类的析构函数将不会被调用。这可能导致资源未被释放、内存泄漏等问题，是一个不容忽视的问题。

为避免此问题，请使用虚析构函数，如清单 11.4 所示。

## 输入

## 清单 11.4 使用虚析构函数确保在删除 Base* 类型指针时调用派生类的析构函数

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5:   public:
6:     Fish()
7:     {
8:       cout << "Constructed Fish" << endl;
9: }
10: virtual ~Fish() // virtual destructor!
11: {
12: cout << "Destroyed Fish" << endl;
13: }
14: };
15:
16: class Tuna : public Fish
17: {
18: public:
19: Tuna()
20: {
21: cout << "Constructed Tuna" << endl;
22: }
23: ~Tuna()
24: {
25: cout << "Destroyed Tuna" << endl;
26: }
27: };
28:
29: void DeleteFish(Fish* pFish)
30: {
31: delete pFish;
32: }
33:
34: int main()
35: {
36: cout << "Allocating a Tuna on the free store:" << endl;
37: Tuna* pTuna = new Tuna;
38: cout << "Deleting the Tuna: " << endl;
39: DeleteFish(pTuna);
40:
41: cout << "Instantiating a Tuna on the stack:" << endl;
42: Tuna myDinner;
43: cout << "Automatic destruction as it goes out of scope \n";
44: return 0;
45: }
46:
```

## 输出

```
Allocating a Tuna on the free store:
Constructed Fish
Constructed Tuna
Deleting the Tuna:
Destroyed Tuna
Destroyed Fish
Instantiating a Tuna on the stack:
Constructed Fish
Constructed Tuna
Automatic destruction as it goes out of scope:
Destroyed Tuna
Destroyed Fish
```

## 分析

清单 11.4 相对于清单 11.3 的关键改进是在第 10 行添加了关键字 `virtual`，其中声明了基类 `Fish` 的析构函数。请注意，这一小改动导致编译器在对 `Fish` 调用 `delete` 运算符时，基本上除了执行 `Fish::~Fish()` 之外还执行 `Tuna::~Tuna()`，而 `Fish` 实际上指向一个 `Tuna`，如第 31 行所示。此输出还表明，无论 `Tuna` 类型的对象是使用 `new` 在自由存储区上实例化（如第 37 行所示），还是作为栈上的局部变量（如第 42 行所示），构造函数和析构函数的顺序和调用都是相同的。

## 注意

始终将基类析构函数声明为 `virtual`：

```
class Base
{
public:
    virtual ~Base() {}; // virtual destructor
};
```

这确保不能使用 `Base*` 指针以这种方式调用 `delete`，导致派生类的实例未被正确销毁。

## 虚函数如何工作？理解虚函数表

## 注意

本节不是使用多态性的先决条件。您可以随意跳过，或阅读以满足好奇心。

清单 11.2 中的函数 `MakeFishSwim(Fish)` 最终会调用 `Carp::Swim()` 或 `Tuna::Swim()` 方法，尽管程序员在其中调用的是 `Fish::Swim()`。显然，编译器所知道的只是函数 `MakeFishSwim()` 将以类型 `Fish` 的参数被调用，但该函数最终会执行属于不同派生类的不同 `Swim()` 方法。为正确的 `Swim()` 方法做出选择显然是一个在运行时做出的决定，使用的是在编译时由编译器提供的实现多态性的逻辑。

考虑一个声明 `N` 个虚函数的类 `Base`：

```
class Base
{
public:
    virtual void Func1()
    {
        // Func1 implementation
    }
    virtual void Func2()
    {
        // Func2 implementation
    }
    // .. so on and so forth
    virtual void FuncN()
    {
        // FuncN implementation
    }
};
```

从 `Base` 继承的类 `Derived` 重写了 `Base::Func2()`，并直接从类 `Base` 公开其他虚函数：

```
class Derived : public Base
{
public:
    virtual void Func1()
    {
        // Derived::Func1 overrides Base::Func1()
    }
    // no implementation for Func2()
    virtual void FuncN()
    {
        // FuncN implementation
    }
};
```

编译器看到继承层次结构，并理解 `Base` 定义了某些在 `Derived` 中被重写的虚函数。编译器现在为每个实现虚函数的类创建一个名为虚函数表（VFT）的表。类 `base` 和 `derived` 的对象获得指向 `base` 和 `derived` 的 VFT 的指针。VFT 可以被可视化为一个包含函数指针的静态数组，每个指针指向感兴趣的虚函数（或重写），如图 11.1 所示。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_335_0.png)

图 11.1 类 `Derived` 和 `Base` 的虚函数表可视化。

因此，每个表由函数指针组成，每个指针指向虚函数的可用实现。在类 `Derived` 的情况下，其 VFT 中除一个函数指针外，所有指针都指向 `Derived` 中虚方法的本地实现。`Derived` 未重写 `Base::Func2()`，因此该函数指针指向 `Base` 类中的实现。

这意味着，当类 `Derived` 的用户调用

```
Derived objDerived;
objDerived.Func2();
```

时，编译器确保在类 `Derived` 的 VFT 中查找，并确保调用实现 `Base::Func2()`。这也适用于使用被虚拟重写的方法的调用：

```
void DoSomething(Base& objBase)
{
 objBase.Func1(); // invoke Derived::Func1
}
```

```
int main()
{
 Derived objDerived;
 DoSomething(objDerived);
};
```

在这种情况下，尽管 `objDerived` 通过 `objBase` 被解释为类 `Base` 的实例，但该实例中的 VFT 指针仍然指向为类 `Derived` 创建的同一张表。因此，通过此 VFT 执行的 `Func1()` 肯定是 `Derived::Func1()`。

您可以看到 VFT 如何帮助实现 C++ 中的（子类型）多态性。

隐藏 VFT 指针存在的证明在清单 11.5 中得到演示，该清单比较了两个相同类的大小——一个带有虚函数，另一个不带有。

## 输入

## 清单 11.5 演示在比较两个仅在声明虚函数方面不同的类时隐藏 VFT 指针的存在

```
0: #include <iostream>
1: using namespace std;
2:
3: class SimpleClass
4: {
5:   int a, b;
6:
7:   public:
8:   void DoSomething() {}
9: };
10:
11: class Base
12: {
13:   int a, b;




```
14:
15: public:
16:     virtual void DoSomething() {}
17: };
18:
19: int main()
20: {
21:     cout << "sizeof(SimpleClass) = " << sizeof(SimpleClass) << endl;
22:     cout << "sizeof(Base) = " << sizeof(Base) << endl;
23:
24:     return 0;
25: }
```

### 输出

32 位编译器输出：

```
sizeof(SimpleClass) = 8
sizeof(Base) = 12
```

64 位编译器输出：

```
sizeof(SimpleClass) = 8
sizeof(Base) = 16
```

### 分析

本示例已精简至最基本。你可以看到两个类，SimpleClass 和 Base，它们的成员类型和数量完全相同。但是，Base 将函数 DoSomething() 声明为虚函数。添加这个 virtual 关键字的区别在于，编译器为类 Base 生成了虚函数表，并在 Base 中为指向 VFT 的指针预留了一个作为隐藏成员的位置。这个指针在我的 32 位系统中占用了 4 个额外字节。输出证明，编译器为至少包含一个虚函数的类插入的隐藏指针的存在。

### 注意

C++ 还允许你使用强制转换运算符 dynamic_cast 查询指针 base* 是否为 derived* 类型，然后根据查询结果执行条件操作。这个过程称为运行时类型识别（RTTI），理想情况下应避免使用，尽管大多数 C++ 编译器都支持它。需要知道基类指针背后派生类对象的类型通常被视为不良编程实践。

RTTI 和 dynamic_cast 在第 13 课“强制转换运算符”中讨论。

## 抽象基类和纯虚函数

无法实例化的基类称为 _抽象基类_。这样的基类只有一个目的：供从它派生的类在继承层次结构中使用。C++ 允许你使用纯虚函数创建抽象基类。

当虚方法的声明如下时，称为 _纯虚_：

```cpp
class AbstractBase
{
public:
    virtual void DoSomething() = 0; // pure virtual method
};
```

这个声明本质上告诉编译器，`DoSomething()` 需要由从 `AbstractBase` 派生的类来实现：

```cpp
class Derived: public AbstractBase
{
public:
    void DoSomething() // pure virtual fn. must be implemented
    {
        cout << "Implemented virtual function" << endl;
    }
};
```

因此，`AbstractBase` 类确保 `Derived` 类必须为虚方法 `DoSomething()` 提供实现。这种功能——基类可以强制要求从它派生的类支持指定名称和签名的方法——即接口的功能。再想想 `Fish`。想象一下 `Tuna` 无法快速游泳，因为 `Tuna` 没有重写 `Fish::Swim()`。这将是一个失败的实现和一个缺陷。将类 `Fish` 设为抽象基类，并将 `Swim` 作为纯虚函数，可以确保从 `Fish` 派生的 `Tuna` 实现 `Tuna::Swim()`，并且像 `Tuna` 一样游泳，而不是像任何 `Fish` 一样游泳。请参见清单 11.6。

### 输入

### 清单 11.6 将 Fish 类作为 Tuna 和 Carp 的抽象基类

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5:   public:
6:     // define a pure virtual function Swim
7:     virtual void Swim() = 0;
8:   };
9:
10: class Tuna: public Fish
11: {
12: public:
13: void Swim()
14: {
15: cout << "Tuna swims fast in the sea! " << endl;
16: }
17: };
18:
19: class Carp: public Fish
20: {
21: void Swim()
22: {
23: cout << "Carp swims slow in the lake!" << endl;
24: }
25: };
26:
27: void MakeFishSwim(Fish& inputFish)
28: {
29: inputFish.Swim();
30: }
31:
32: int main()
33: {
34: // Fish myFish; // Fails, cannot instantiate an ABC
35: Carp myLunch;
36: Tuna myDinner;
37:
38: MakeFishSwim(myLunch);
39: MakeFishSwim(myDinner);
40:
41: return 0;
42: }
```

### 输出

Carp swims slow in the lake!
Tuna swims fast in the sea!

### 分析

main() 中的第一行，第 34 行（已注释），非常重要。它表明编译器不允许你创建抽象基类 Fish 的实例。它期望具体的东西，例如 Fish 的特化——比如 Tuna——这在现实世界的事物安排中也说得通。得益于第 7 行声明的纯虚函数 Fish::Swim()，Tuna 和 Carp 都被迫实现 Tuna::Swim() 和 Carp::Swim()。第 27 至 30 行实现了 MakeFishSwim(Fish)，表明即使抽象基类无法实例化，你也可以将其用作引用或指针。因此，抽象基类是声明你期望派生类实现和满足的函数的非常好的机制。如果从 Fish 派生的类 trout 忘记实现 Trout::Swim()，编译也会失败。

> **注意**
> 
> 抽象基类通常简称为 ABC。ABC 有助于强制执行程序上的某些设计约束。

## 使用虚继承解决菱形问题

在第 10 课中，你看到了鸭嘴兽的奇特案例，它是哺乳动物、鸟类和爬行动物的混合体。这是一个例子，其中类 Platypus 需要从类 Mammal、Bird 和 Reptile 继承。但是，这些类又各自继承自更通用的类 Animal，如图 11.2 所示。

| 类 | 属性 |
|-------|------------|
| Animal | 可以移动 |
| Mammal | 喂幼崽喝乳汁；覆盖毛发/皮毛；继承属性：可以移动 |
| Bird | 产卵；有喙；继承属性：可以移动 |
| Reptile | 蹼足；有毒；继承属性：可以移动 |
| Platypus | 可以游泳；继承属性：可以移动，喂幼崽喝乳汁，覆盖毛发/皮毛，产卵，有喙，蹼足，有毒 |

图 11.2 鸭嘴兽的类图，演示多重继承。

那么，当你实例化 Platypus 类时会发生什么？对于 Platypus 的一个实例，会实例化多少个 Animal 类的实例？清单 11.7 有助于回答这个问题。

### 输入

### 清单 11.7 检查一个 Platypus 实例对应的基类 Animal 实例数量

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: class Animal
4: {
5: public:
6: Animal()
7: {
8: cout << "Animal constructor" << endl;
9: }
10:
11: int age;
12: };
13:
14: class Mammal: public Animal
15: {
16: };
17: class Bird: public Animal
18: {
19: };
20: class Reptile: public Animal
21: {
22: };
23:
24: class Platypus: public Mammal, public Bird, public Reptile
25: {
26: public:
27: Platypus()
28: {
29: cout << "Platypus constructor" << endl;
30: }
31: };
33: int main()
34: {
35: Platypus duckBilledP;
36: // uncomment next line of code to see compile failure because
37: // age is ambiguous: three instances of base Animal per Platypus
38: // duckBilledP.age = 25;
39:
40: return 0;
41: }
```

### 输出

Animal constructor
Animal constructor
Animal constructor
Platypus constructor

### 分析

如输出所示，由于多重继承，Platypus 的所有三个基类又各自继承自类 Animal，因此每个 Platypus 实例会自动创建三个 Animal 实例，如第 29 行所示。这很荒谬，因为 Platypus 仍然是一只动物，它从 Mammal、Bird 和 Reptile 继承了某些属性。基类 Animal 实例数量的问题不仅限于内存消耗。Animal 有一个整数成员 Animal::age（出于说明目的，已保持为公共）。当你想要通过 Platypus 实例访问 Animal::age 时，如第 33 行所示，你会得到编译错误，仅仅是因为编译器不知道你是想设置 Mammal::Animal::age、Bird::Animal::age 还是 Reptile::Animal::age。如果你愿意，可以全部设置：情况可能变得更加荒谬。

```
duckBilledP.Mammal::Animal::age = 25;
duckBilledP.Bird::Animal::age = 2;
duckBilledP.Reptile::Animal::age = 5;
```

显然，一只鸭嘴兽应该只有一个年龄。但是，你希望类 Platypus 也从 Mammal、Bird 和 Reptile 继承。解决方案在于虚继承。如果你预期派生类将用作基类，那么使用关键字 virtual 定义其与基类的关系可能是个好主意：

```
class Derived1: public virtual Base
{
// ... members and functions
};
class Derived2: public virtual Base
{
// ... members and functions
};
```

清单 11.8 展示了一个更好的鸭嘴兽类（实际上，是更好的 Mammal 类、Bird 类和 Reptile 类）。

### 输入

### 清单 11.8 演示继承层次结构中的 virtual 关键字如何帮助将基类 Animal 的实例数量限制为一个

```cpp
0: #include <iostream>
```



```cpp
using namespace std;

class Animal
{
public:
    Animal()
    {
        cout << "Animal constructor" << endl;
    }

    int age;
};

class Mammal: public virtual Animal {};
class Bird: public virtual Animal {};
class Reptile: public virtual Animal {};

class Platypus final: public Mammal, public Bird, public Reptile
{
public:
    Platypus()
    {
        cout << "Platypus constructor" << endl;
    }
};

int main()
{
    Platypus duckBilledP;

    // no compile error as there is only one Animal::age
    duckBilledP.age = 25;

    return 0;
}
```

## Output

```
Animal constructor
Platypus constructor
```

## Analysis

快速将此输出与清单 11.7 的输出进行比较，你会发现 `Animal` 类构造的实例数量已降至一，这终于反映了只有 `Platypus` 在第 29 行被实例化的事实。这是因为在 Mammal、Bird 和 Reptile 类之间的关系（第 14 至 16 行）中使用了关键字 virtual。它确保当这些类被归并在 Platypus 下时，公共基类 Animal 只存在一个实例。这解决了很多问题；其中之一是第 32 行现在可以编译。另请注意第 18 行中关键字 final 的使用，以确保类 Platypus 不能用作基类。

## Note

在继承层次结构中，包含两个或多个从共同基类继承的基类，导致在没有虚拟继承的情况下需要消除歧义，这种问题称为菱形问题。

菱形问题这个名称可能受类图形状的启发。（请参阅图 11.2，其中包含通过 Mammal、Bird 和 Reptile 将 Platypus 与 Animal 关联的直线和斜线。如你所见，这形成了一个菱形。）

## Note

C++ 中的 virtual 关键字常用于不同的上下文，用于不同的目的。（我猜测可能是有人想节省发明合适关键字的时间。）以下是总结：

- 声明为 virtual 的函数意味着将调用派生类中现有的覆盖函数。
- 类 Derived1 和 Derived2 之间使用 virtual 从类 Base 继承的继承关系意味着，另一个类 Derived3（它从 Derived1 和 Derived2 继承）在实例化 Derived3 类型时，仍然只会创建一个 Base 实例。

因此，相同的关键字 virtual 被用来实现两个不同的概念。

## 使用 override 说明符指示覆盖意图

我们的基类 Fish 版本中都有一个名为 Swim() 的虚函数，如下面的代码所示：

```cpp
class Fish
{
public:
    virtual void Swim()
    {
        cout << "Fish swims!" << endl;
    }
};
```

假设派生类 Tuna 要定义一个名为 Swim() 的函数，但签名略有不同——程序员无意中插入了 const，想要覆盖 Fish::Swim()：

```cpp
class Tuna: public Fish
{
public:
    void Swim() const
    {
        cout << "Tuna swims!" << endl;
    }
};
```

这个函数 Tuna::Swim() 实际上并不覆盖 Fish::Swim()。由于 Tuna::Swim() 中存在 const，签名不同。不过，编译会成功，程序员可能会错误地认为她已成功在类 Tuna 中覆盖了函数 Swim()。从 C++11 开始，你可以在派生类的方法声明中使用说明符 override，从而明确声明你覆盖基类方法的意图：

```cpp
class Tuna: public Fish
{
public:
    void Swim() const override // Error: no virtual function with this signature in Fish
    {
        cout << "Tuna swims!" << endl;
    }
};
```

因此，override 提供了一种强大的方式来明确表达覆盖基类虚函数的显式意图，从而让编译器检查：

- 基类函数是否为 virtual。
- 基类虚函数的签名是否与派生类中声明为覆盖的函数签名完全匹配。

## 使用 final 防止函数覆盖

说明符 final 最初在第 10 课中向你介绍。声明为 final 的类不能用作基类。同样，声明为 final 的虚函数不能在派生类中被覆盖。

因此，不允许对虚函数 Swim() 进行任何进一步特化的 `Tuna` 版本如下所示：

```cpp
class Tuna: public Fish
{
public:
// override Fish::Swim and make this final
    void Swim() override final
    {
        cout << "Tuna swims!" << endl;
    }
};
```

这个版本的 `Tuna` 可以被继承，但 `Swim()` 不能再被进一步覆盖：

```cpp
class BluefinTuna final: public Tuna
{
public:
    void Swim() // Error: Swim() was final in Tuna, cannot override
    {
    }
};
```

说明符 `override` 和 `final` 的演示可在清单 11.9 中找到。

> **Note**
>
> 我们在类 `BluefinTuna` 的声明中也使用了 `final`。这确保类 `BluefinTuna` 不能用作基类。因此，以下代码会导致错误：
>
> `class FailedDerivation: public BluefinTuna {};`

## 虚拟拷贝构造函数？

嗯，节标题末尾的问号是名副其实的。在 C++ 中，从技术上讲不可能拥有虚拟拷贝构造函数。但是，这样的功能可以帮助你创建 `Base*` 类型的集合（例如，静态数组），其中每个元素都是该类型的特化：

```cpp
// Tuna, Carp and Trout are classes that inherit public from base class Fish
Fish* pFishes[3];
pFishes[0] = new Tuna();
pFishes[1] = new Carp();
pFishes[2] = new Trout();
```

然后将其赋值给同类型的另一个数组，其中虚拟拷贝构造函数确保派生类对象也进行深拷贝，即使拷贝构造函数在类型 `Fish*` 上操作，也能确保 `Tuna`、`Carp` 和 `Trout` 被复制为 `Tuna`、`Carp` 和 `Trout`。

嗯，这是个美好的梦想。

虚拟拷贝构造函数不可能实现，因为在基类方法被派生类中可用的实现覆盖的上下文中，`virtual` 关键字涉及在运行时生成的多态行为。然而，构造函数本质上不是多态的，因为它们只能构造固定类型，因此 C++ 不允许使用虚拟拷贝构造函数。

话虽如此，有一个很好的变通方法，即定义你自己的 clone 函数，允许你做到这一点：

```cpp
class Fish
{
public:
    virtual Fish* Clone() const = 0; // pure virtual function
};
```

```cpp
class Tuna: public Fish
{
// ... other members
public:
    Fish* Clone() const // virtual clone function
    {
        return new Tuna(*this); // return new Tuna that is a copy of this
    }
};
```

因此，虚函数 `Clone()` 是一个模拟的虚拟拷贝构造函数，需要显式调用，如清单 11.9 所示。

## 输入

## 清单 11.9 `Tuna` 和 `Carp` 类，支持将 `clone()` 函数作为模拟虚拟拷贝构造函数

```cpp
#include <iostream>
using namespace std;

class Fish
{
public:
    virtual Fish* Clone() = 0;
    virtual void Swim() = 0;
    virtual ~Fish() { }
};

class Tuna: public Fish
{
public:
    Fish* Clone() override
    {
        return new Tuna(*this);
    }

    void Swim() override final
    {
        cout << "Tuna swims fast in the sea" << endl;
    }
};

class BluefinTuna final: public Tuna
{
public:
    Fish* Clone() override
    {
        return new BluefinTuna(*this);
    }

    // Cannot override Tuna::Swim as it is "final" in Tuna
};

class Carp final: public Fish
{
    Fish* Clone() override
    {
        return new Carp(*this);
    }
    void Swim() override final
    {
        cout << "Carp swims slow in the lake" << endl;
    }
};

int main()
{
    const int ARRAY_SIZE = 4;
}
```





```cpp
51:     Fish* myFishes[ARRAY_SIZE];
52:     myFishes[0] = new Tuna();
53:     myFishes[1] = new Carp();
54:     myFishes[2] = new BluefinTuna();
55:     myFishes[3] = new Carp();
56:
57:     Fish* myNewFishes[ARRAY_SIZE];
58:     for (int index = 0; index < ARRAY_SIZE; ++index)
59:         myNewFishes[index] = myFishes[index]->Clone();
60:
61:     // invoke a virtual method to check
62:     for (int index = 0; index < ARRAY_SIZE; ++index)
63:         myNewFishes[index]->Swim();
64:
65:     // memory cleanup
66:     for (int index = 0; index < ARRAY_SIZE; ++index)
67:     {
68:         delete myFishes[index];
69:         delete myNewFishes[index];
70:     }
71:
72:     return 0;
73: }
```

## 输出

金枪鱼在海中游得快
鲤鱼在湖中游得慢
金枪鱼在海中游得快
鲤鱼在湖中游得慢

## 分析

除了通过虚函数 `Fish::Clone()` 演示虚拟复制构造函数之外，清单 11.9 还演示了关键字 `override` 和 `final` 的用法——后者既应用于虚函数，也应用于类。它还为类 `Fish` 在第 8 行提供了一个虚析构函数。main() 中的第 52 至 56 行演示了如何声明指向基类 `Fish*` 的静态指针数组，以及如何将各个元素分配给新创建的 `Tuna`、`Carp`、`Tuna` 和 `Carp` 类型对象。请注意，数组 `myFishes` 能够收集看似不同的类型，它们都通过共同的基类型 `Fish` 相关联。与本书中之前大多为单调类型 `int` 的数组相比，这已经很酷了。如果这还不够酷，请记住，您可以使用循环中的虚函数 `Fish::Clone()` 将对象复制到名为 `myNewFishes` 的新 `Fish*` 类型数组中，如第 60 行所示。请注意，您的数组很小，只有四个元素。它本来可以更长，但其大小对复制逻辑影响不大，复制逻辑只需调整循环结束条件参数。第 64 行在新数组中的每个存储元素上调用虚函数 `Fish::Swim()`，输出表明 `Clone()` 将 `Tuna` 复制为 `Tuna`，而不仅仅是 `Fish()`。还要注意，在 `BluefinTuna` 实例上使用的 `Swim()` 的输出与 `Tuna` 相同，因为 `Tuna::Swim()` 被声明为 `final`。因此，`BluefinTuna` 不允许覆盖 `Swim()`，编译器为其执行了 `Tuna::Swim()`。

| 应做 | 不应做 |
| :--- | :--- |
| 应记住将需要被派生类覆盖的基类函数标记为 `virtual`。 | 不要忘记为基类提供虚析构函数。 |
| 应记住纯虚函数会使您的类成为抽象基类，并且这些函数必须由派生类实现。 | 不要忘记编译器不允许您创建抽象基类的独立实例。 |
| 应使用关键字 `override` 标记派生类中旨在覆盖基类功能的函数。 | 不要忘记虚拟继承是为了确保菱形层次结构中的公共基类只有一个实例。 |
| 应使用虚拟继承来解决菱形问题。 | 不要将关键字 `virtual` 在创建继承层次结构时的用法与在声明基类函数时使用的同一关键字的功能混淆。 |

## 总结

在本课中，您学习了如何通过多态性在 C++ 代码中利用创建继承层次结构的强大功能。您学习了如何声明和编程虚函数——它们如何确保即使使用基类的实例来调用虚方法，派生类的实现也会覆盖基类中的实现。您了解到纯虚函数是一种特殊的虚函数，它确保基类本身无法实例化，从而成为定义派生类必须实现的接口的完美场所。最后，您了解了多重继承创建的菱形问题以及虚拟继承如何帮助您解决它。

## 问答

- **Q.** 为什么在代码无需关键字也能编译的情况下，仍要在基类函数中使用 *虚拟* 关键字？
- **A.** 没有 *虚拟* 关键字，您无法确保调用 `objBase.Function()` 的人会被重定向到 `Derived::Function()`。此外，代码能否编译并非衡量其质量的唯一标准。

- **Q.** 编译器为什么要创建虚函数表？
- **A.** 编译器创建 VFT 来存储函数指针。这样的表确保层次结构中支持的正确虚函数被调用。

- **Q.** 基类是否应始终具有虚析构函数？
- **A.** 理想情况下，是的。只有这样，才能确保当有人执行

```
Base* pBase = new Derived();
delete pBase;
```

时，类型为 `Base*` 的指针上的 *删除* 会导致调用析构函数 `~Derived()`。当析构函数 `~Base()` 被声明为 *虚拟* 时，就会发生这种情况。

- **Q.** 当我甚至无法将抽象基类作为独立类实例化时，它有什么用？
- **A.** ABC 并非旨在作为独立对象实例化；相反，它始终旨在被派生。它包含定义派生类需要实现的函数最小蓝图的纯虚函数，从而承担接口的角色。

- **Q.** 给定一个继承层次结构，我是否需要在虚函数的所有声明中使用关键字 *虚拟*，还是仅在基类中使用？
- **A.** 只需将函数声明为 `virtual` 一次即可，但该声明必须在基类中。

- **Q.** 我可以在 ABC 中定义成员函数并拥有成员属性吗？
- **A.** 当然可以。请记住，您仍然无法实例化 ABC，因为它至少有一个需要由派生类实现的纯虚函数。

## 研习

研习提供测验问题，帮助您巩固对所学内容的理解，并提供练习，让您有机会使用所学知识。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保您理解答案后再继续下一课。

## 测验

- 1. 您正在建模图形——一个圆和一个三角形——并希望每个图形都强制实现函数 `Area()` 和 `Print()`。您将如何实现？
- 2. 每个类都有自己的虚函数表吗？
- 3. 我的类 `Fish` 有两个公共方法、一个纯虚函数和一些成员属性。它仍然是抽象基类吗？

## 练习

- 1. 演示一个实现 `Circle` 和 `Triangle` 类的继承层次结构，以回答测验问题 1。

- 2. 漏洞追踪：以下代码有什么问题？

```cpp
class Vehicle
{
public:
	Vehicle() {}
	~Vehicle() {}
};

class Car: public Vehicle
{
public:
	Car() {}
	~Car() {}
};
```

- 3. 在练习 2 中的（未更正）代码中，如果像这样创建和销毁 `Car` 的实例，构造函数和析构函数的执行顺序是什么：

```cpp
Vehicle* myRacer = new Car;
delete myRacer;
```

## 第 12 课。运算符类型和运算符重载

除了封装数据和方法之外，类还可以封装 _运算符_，以便轻松操作类的实例。您可以使用这些运算符在类对象上执行赋值或加法等操作，类似于您在第 5 课“使用表达式、语句和运算符”中看到的整数操作。就像函数一样，运算符也可以重载。

在本课中，您将学习：

- 使用关键字 `operator`
- 一元运算符和二元运算符
- 转换运算符
- 移动赋值运算符
- 不可重新定义的运算符

### C++ 中的运算符是什么？

在语法层面，运算符与函数几乎没有区别，除了使用关键字 `operator`。运算符声明看起来非常像函数声明：

```
return_type operator operator_symbol (...parameter list...);
```

在此，`operator_symbol` 可以是程序员可定义的多种运算符类型之一：`+`（加法）、`&&`（逻辑与）等等。操作数帮助编译器区分一个运算符与另一个运算符。那么，既然支持函数，C++ 为什么还要提供运算符呢？

考虑一个封装了日期、月份和年份的实用类 `Date`：

```
Date holiday (12, 25, 2021); // initialized to Dec 25, 2021
```

如果您想加一天，使实例包含下一天——2021 年 12 月 26 日——以下两个选项哪个更直观？

- 选项 1：使用递增运算符：
  `++ holiday; // Dec 26, 2021`
- 选项 2：使用成员函数 `Increment()`：
  `holiday.Increment(); // Dec 26, 2021`





显然，选项 1 胜过方法 `increment()`。基于运算符的机制通过提供易用性和直观性来促进使用。在类 `Date` 中实现运算符 `<=` 将帮助你像这样比较两个类 `Date` 的实例：

```cpp
if(date1 < date2)
{
    // Do something
}
else
{
    // Do something else
}
```

运算符不仅可用于日期管理，还可用于更多场景。它们对于提供字符串连接功能的类（如 `std::string`）至关重要。智能指针类利用运算符 `->` 和 `*` 来帮助程序员进行指针和内存管理。

> **注意**
> 实现相关运算符所付出的努力，将因类使用的便捷性而得到回报。

从广义上讲，C++ 中的运算符可分为两类：一元运算符和二元运算符。

## 一元运算符

顾名思义，*一元运算符*是作用于单个操作数的运算符。在全局命名空间中实现或作为类静态成员函数的单元运算符采用以下结构：

```cpp
return_type operator operator_type (parameter_type)
{
    // ... implementation
}
```

作为类（非静态）成员的一元运算符结构类似，但没有参数，因为它操作的单个参数就是类本身的实例（**this**）：

```cpp
return_type operator operator_type()
{
    // ... implementation
}
```

可重载（或重新定义）的一元运算符如表 12.1 所示。

### 表 12.1 可重载的一元运算符

| 运算符符号 | 名称 |
| :--- | :--- |
| ++ | 递增 |
| -- | 递减 |
| * | 指针解引用 |
| -> | 成员选择 |
| ! | 逻辑非 |
| & | 取地址 |
| ~ | 按位取反 |
| + | 一元正号 |
| - | 一元负号 |
| 转换运算符 | 转换为其他类型 |

**提示** sizeof() 是一个不能重载的一元运算符！

## 一元递增 (++) 和递减 (--) 运算符

一元前置递增运算符 (++) 可以在类声明中使用以下语法进行编程：

```cpp
// Unary increment operator (prefix)
Date operator ++ ()
{
    // operator implementation code
    return *this;
}
```

另一方面，后置递增运算符 (++) 具有不同的返回类型和一个输入参数（该参数并不总是被使用）：

```cpp
Date operator ++ (int)
{
    // Store a copy of the current state of the object, before incrementing
    Date copy (*this);

    // increment code operating on 'this'

    // Return state before increment (because, postfix)
    return copy;
}
```

前置和后置递减运算符的语法与递增运算符类似；不过，递减运算符的声明中包含 -- 而不是 ++。清单 12.1 展示了一个简单的 Date 类，允许你使用 ++ 运算符递增天数。

### 清单 12.1 处理日、月、年并允许递增和递减天数的日历类

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: class Date
4: {
5:   private:
6:     int day, month, year;
7:
8:   public:
9:     Date (int inMonth, int inDay, int inYear)
10:       : month (inMonth), day(inDay), year (inYear) {};
12: Date& operator ++ () // prefix increment
13: {
14: ++day;
15: return *this;
16: }
17: 
18: Date& operator -- () // prefix decrement
19: {
20: --day;
21: return *this;
22: }
23: 
24: void DisplayDate()
25: {
26: cout << month << " / " << day << " / " << year << endl;
27: }
28: };
29: 
30: int main ()
31: {
32: Date holiday (12, 25, 2021); // Dec 25, 2021
33: 
34: cout << "The date object is initialized to: ";
35: holiday.DisplayDate ();
36: 
37: ++holiday; // move date ahead by a day
38: cout << "Date after prefix-increment is: ";
39: holiday.DisplayDate ();
40: 
41: --holiday; // move date backwards by a day
42: cout << "Date after a prefix-decrement is: ";
43: holiday.DisplayDate ();
44: 
45: return 0;
46: }
```

### 输出

日期对象初始化为：12 / 25 / 2021
前置递增后的日期为：12 / 26 / 2021
前置递减后的日期为：12 / 25 / 2021

### 分析

关注的运算符定义在第 12 至 22 行，它们有助于一次性地为 Date 类的实例增加或减少一天，如 main() 中第 37 行和第 41 行所示。如前置递增运算符所示，该示例需要在递增操作完成后返回对实例的引用。

### 注意

> 此日期类版本采用了最简实现，以减少代码行数并解释前置运算符 ++ 和 -- 的实现方式。此示例的专业版本将实现月份和年份的进位功能，并考虑闰年。

要支持后置递增或递减，只需将以下代码添加到 Date 类中：

```cpp
// postfix differs from prefix operator in return-type and parameters
Date operator ++ (int) // postfix increment
{
    Date copy(month, day, year);
    ++day;
    return copy; // copy of instance before increment returned
}

Date operator -- (int) // postfix decrement
{
    Date copy(month, day, year);
    --day;
    return copy; // copy of instance before decrement returned
}
```

当你的 Date 类版本同时支持前置和后置递增及递减运算符时，你可以像这样使用 Date 类的对象：

```cpp
Date holiday (12, 25, 2021); // instantiate
++ holiday; // using prefix increment operator++
holiday ++; // using postfix increment operator++
-- holiday; // using prefix decrement operator --
holiday --; // using postfix decrement operator --
```

### 注意

> 后置运算符的实现表明，在递增或递减操作之前，会创建一个包含对象初始状态的副本。此副本会返回给调用者。

> 换句话说，如果你在 ++object; 和 object++; 之间有选择，且本质上只是为了递增，则应选择前者，以

## 转换运算符

假设你正在使用清单 12.1，并在 `main()` 中插入以下行：

```cpp
cout << holiday; // error in absence of conversion operator
```

该代码将导致以下编译失败：`error: binary '<<' : no operator found which takes a right-hand operand of type 'Date' (or there is no acceptable conversion)`。此错误本质上表明 `cout` 不知道如何解释 `Date` 的实例，因为 `Date` 类不支持将其内容转换为 `cout` 可接受的类型的运算符。

`cout` 可以很好地与 `const char*` 配合使用：

```cpp
std::cout << "Hello world"; // const char* works!
```

因此，让 `cout` 与 `Date` 类型的实例配合使用，可能只需添加一个返回 `const char*` 版本的运算符即可：

```cpp
operator const char* ()
{
    // operator implementation that returns a char*
}
```

### 清单 12.2 为 `Date` 类实现转换运算符 `const char*`

```cpp
0: #include <iostream>
1: #include <sstream> // new include for ostringstream
2: #include <string>
3: using namespace std;
4:
5: class Date
6: {
7:   private:
8:     int day, month, year;
9:     string dateInString;
10:
11:   public:
12:     Date(int inMonth, int inDay, int inYear)
13:       : month(inMonth), day(inDay), year(inYear) {}
14:
15:     operator const char*()
16: {
17:     ostringstream formattedDate; // assists string construction
18:     formattedDate << month << " / " << day << " / " << year;
19:
20:     dateInString = formattedDate.str();
21:     return dateInString.c_str();
22: }
23:
24: int main ()
25: {
26:     Date holiday (12, 25, 2021);
27:
28:     cout << "Holiday is on: " << holiday << endl;
29:
30:     // string strHoliday (holiday); // OK!
31:
32:     strHoliday = Date(11, 11, 2021); // also OK!
33:
34:     return 0;
35: }
```

### 输出

假日是：12 / 25 / 2021

### 分析

如第 15 至 23 行所示，实现运算符 `const char*` 的好处在 `main()` 的第 29 行可见。现在，`Date` 类的实例可以直接在 `cout` 语句中使用，因为 `cout` 理解 `const char*`。编译器会自动使用合适的（在此例中也是唯一可用的）运算符的输出，将其馈送给 `cout`，从而在屏幕上显示日期。在你对运算符 `const char*` 的实现中，如第 18 行所示，你使用 `std::ostringstream` 将成员整数转换为 `std::string` 对象。你也可以直接返回 `formattedDate.str()`，但你在第 20 行将副本存储在私有成员 `Date::dateInString` 中，因为 `formattedDate` 作为局部变量，在运算符返回时会被销毁。因此，`formattedDate.c_str()` 返回的指针在函数返回时会失效。第 21 行使用的 `std::string::c_str()` 返回字符串对象内容的 C 风格 `const char*` 等效项。

`const char*` 运算符在使用 `Date` 类方面开辟了新的可能性。它甚至允许你将 `Date` 类的实例直接赋值给字符串：

```cpp
string strHoliday (holiday);
strHoliday = Date(11, 11, 2021);
```





## 注意

请注意，此类赋值会导致隐式转换。也就是说，编译器使用可用的转换运算符（在此示例中为 `const char*`），从而允许可能在不报错的情况下编译的非预期赋值。为避免隐式转换，请在运算符声明开头使用关键字 `explicit`，如下所示：

```
explicit operator const char*()
{
    // conversion code here
}
```

使用 `explicit` 将强制程序员使用显式转换来断言转换意图：

```
string strHoliday(static_cast<const char*>(holiday));
strHoliday = static_cast<const char*>(Date(11, 11, 2021));
```

包括 `static_cast` 在内的强制转换将在第 13 课“强制转换运算符”中详细讨论。

## 注释

根据你认为类可能会与之一起使用的运算符，尽可能多地编写运算符。如果应用程序需要日期的整数表示，你可以按如下方式编程：

```
explicit operator int()
{
    return day + month + year;
}
```

这将允许 `Date` 的实例作为整数使用或进行事务处理：

```
FuncTakesInt(static_cast<int>(Date(12, 25, 2021)));
```

本课稍后的清单 12.9 还演示了与字符串类一起使用的转换运算符。

## 解引用运算符 (*) 和成员选择运算符 (->)

解引用运算符 (*) 和成员选择运算符 (->) 最常用于智能指针类的编程中。智能指针是实用程序类，它们封装常规指针，并通过使用运算符来解决所有权和复制问题，从而简化内存管理。在某些情况下，它们甚至可以帮助提高应用程序的性能。

智能指针将在第 26 课“理解智能指针”中详细讨论。本课将简要介绍重载运算符如何帮助智能指针工作。

分析清单 12.3 中 `std::unique_ptr` 的用法，并观察它如何使用运算符 `*` 和 `->`，以帮助你像使用普通指针一样使用智能指针类。

## 输入

## 清单 12.3 使用智能指针 `unique_ptr` 管理 `Date` 类的动态分配实例

```
0: #include <iostream>
1: #include <memory> // new include to use unique_ptr
2: using namespace std;
3:
4: class Date
5: {
6: private:
7:     int day, month, year;
8:     string dateInString;
9:
10: public:
11:     Date(int inMonth, int inDay, int inYear)
12:     : month(inMonth), day(inDay), year(inYear) {};
13:
14:     void DisplayDate()
15:     {
16:         cout << month << " / " << day << " / " << year << endl;
17:     }
18: };
19:
20: int main()
21: {
22:     unique_ptr<int> smartIntPtr(new int);
23:     *smartIntPtr = 42;
24:
25:     // Use smart pointer type like an int*
26:     cout << "Integer value is: " << *smartIntPtr << endl;
27:
28:     unique_ptr<Date> smartHoliday(new Date(12, 25, 2021));
29:     cout << "The new instance date contains: ";
30:
31:     // use smartHoliday just as you would a Date*
32:     smartHoliday->DisplayDate();
33:
34:     return 0; // smart pointers do the deallocation for you
35: }
```

## 输出

```
Integer value is: 42
The new instance date contains: 12 / 25 / 2021
```

## 分析

第 22 行声明一个指向 int 类型的智能指针。此行显示智能指针类 unique_ptr 的模板初始化语法。同样，第 28 行声明一个指向 date 类实例的智能指针。暂时关注模式，忽略细节。

> **注意**
> 如果此模板语法看起来别扭，请不要担心。模板将在第 14 课“宏和模板简介”中介绍。

此示例演示了智能指针如何允许你使用普通指针语法，如第 23 行和第 32 行所示。在第 26 行，你使用 *smartIntPtr 显示 int 的值，在第 32 行，你使用 smartHoliday->DisplayDate()，就好像这两个变量分别是 int* 和 Date* 一样。秘密在于指针类 std::unique_ptr 中运算符 * 和 -> 的实现，这使得指针变得“智能”。

> **注意**
> 智能指针类不仅可以表现得像普通指针，或者在超出作用域时释放内存，还能做更多事情。有关此主题的更多信息，请参见第 26 课。
> 
> 若要查看已重载这些运算符的基本智能指针类的实现，可以简要访问清单 26.1。

## 二元运算符

对两个操作数进行操作的运算符称为二元运算符。你可以使用以下语法定义作为全局函数或静态成员函数实现的二元运算符：

```
return_type operator_type (parameter1, parameter2);
```

你可以使用以下语法定义作为类成员实现的二元运算符：

```
return_type operator_type (parameter);
```

类成员版本的二元运算符只接受一个参数的原因是，第二个参数通常源自类本身的属性。

表 12.2 列出了 C++ 应用程序中可以重载或重新定义的二元运算符。

## 表 12.2 可重载的二元运算符

| 运算符符号 | 名称 |
| :--- | :--- |
| , | 逗号 |
| != | 不等 |
| % | 取模 |
| %= | 取模/赋值 |
| & | 按位 AND |
| && | 逻辑 AND |
| &= | 按位 AND/赋值 |
| * | 乘法 |
| *= | 乘法/赋值 |
| + | 加法 |
| += | 加法/赋值 |
| - | 减法 |
| -= | 减法/赋值 |
| / | 除法 |
| /= | 除法/赋值 |
| < | 小于 |
| << | 左移 |
| <<= | 左移/赋值 |
| <= | 小于或等于 |
| = | 赋值、复制赋值和移动赋值 |
| == | 相等 |
| > | 大于 |
| >= | 大于或等于 |
| >> | 右移 |
| >>= | 右移/赋值 |
| ^ | 异或 |
| ^= | 异或/赋值 |
| \| | 按位包含 OR |
| |= | 按位包含 OR/赋值 |
| || | 逻辑 OR |
| [] | 下标运算符 |
| ->* | 指向成员的选择 |

## 二元加法 (a+b) 和减法 (a-b) 运算符

与递增/递减运算符类似，二元加法和减法在定义后，允许你将受支持数据类型的值添加到或从实现这些运算符的类的对象中减去。再次查看日历 Date 类。虽然你已经实现了递增 `Date` 以使日历向前移动一天的功能，但你仍然不支持将其向前移动（例如五天）的功能。要实现此功能，你需要实现二元运算符 (+)，如清单 12.4 中的代码所示。

## 输入

## 清单 12.4 具有二元加法运算符的日历 Date 类

```
0: #include <iostream>
1: using namespace std;
2:
3: class Date
4: {
5: private:
6: int day, month, year;
7: string dateInString;
8:
9: public:
10: Date(int inMonth, int inDay, int inYear)
11: : month(inMonth), day(inDay), year(inYear) {};
12:
13: Date operator + (int daysToAdd) // binary addition
14: {
15: Date newDate(month, day + daysToAdd, year);
16: return newDate;
17: }
18:
19: Date operator - (int daysToSub) // binary subtraction
20: {
21: return Date(month, day - daysToSub, year);
22: }
23:
24: void DisplayDate()
25: {
26: cout << month << " / " << day << " / " << year << endl;
27: }
28: };
29:
30: int main()
31: {
32: Date holiday (12, 25, 2021);
33: cout << "Holiday on: ";
34: holiday.DisplayDate();
35:
36: Date previousHoliday (holiday - 19);
37: cout << "Previous holiday on: ";
38: previousHoliday.DisplayDate();
39:
40: Date nextHoliday(holiday + 6);
41: cout << "Next holiday on: ";
42: nextHoliday.DisplayDate();
43:
44: return 0;
45: }
```

## 输出

## 分析

第 13 至 22 行包含二元运算符 `+` 和 `-` 的实现，它们允许使用简单的加法和减法语法，如 `main()` 中的第 36 行和第 40 行所示。

二元加法运算符在管理动态分配内存的类中也很有用。在第 9 课“类和对象”中，你分析了一个名为 `MyBuffer` 的简单整数缓冲区类，它封装了内存管理、复制等功能，如清单 9.9 所示。`MyBuffer` 类不支持使用类似下面的简单语法连接两个缓冲区：

```
MyBuffer buf1(3); // space for 3 integers
MyBuffer buf2(2); // 2 integers
MyBuffer bigBuf (buf1 + buf2); // error: operator+ not defined
```

在这种情况下定义 `+` 运算符使使用 `MyBuffer` 变得非常简单，因此值得付出努力：

```
MyBuffer operator + (const MyBuffer& bufToAppend)
{
    MyBuffer newBuf(this->bufLength + bufToAppend.bufLength);

    for (unsigned int counter = 0; counter < bufLength; ++counter)
        newBuf.SetValue(counter, *(myNums + counter));

    for (unsigned int counter = 0; counter < bufToAppend.bufLength; ++counter)
        newBuf.SetValue(counter + bufLength, *(bufToAppend.myNums + counter));
    return newBuf;
}
```

你可以在本课稍后的清单 12.12 中看到带有 `+` 运算符（以及其他运算符）的 `MyBuffer` 类版本。

## 加法赋值 (+=) 和减法赋值 (-=) 运算符

加法赋值运算符允许诸如 `a += b` 的语法，这允许你将对象 `a` 的值增加量 `b`。然后，加法赋值运算符可以重载以接受不同类型的参数 `b`。清单 12.5 允许你将整数值添加到 `Date` 对象。





## 清单 12.5 定义 += 和 -= 运算符以在日历中添加或减去天数，给定整数输入

### 输入

```
0: #include <iostream>
1: using namespace std;
2:
3: class Date
4: {
5:private:
6:    int day, month, year;
7:
8:public:
9:    Date(int inMonth, int inDay, int inYear)
10:        : month(inMonth), day(inDay), year(inYear) {}
11:
12:    void operator+= (int daysToAdd) // addition assignment
13:    {
14:        day += daysToAdd;
15:    }
16:
17:    void operator-= (int daysToSub) // subtraction assignment
18:    {
19:        day -= daysToSub;
20:    }
21:
22:    void DisplayDate()
23:    {
24:        cout << month << " / " << day << " / " << year << endl;
25:    }
26: };
27:
28: int main()
29: {
30:    Date holiday (12, 25, 2021);
31:    cout << "holiday is on: ";
32:    holiday.DisplayDate ();
33:
34:    cout << "holiday -= 19 gives: ";
35:    holiday -= 19;
36:    holiday.DisplayDate();
37:
38:    cout << "holiday += 25 gives: ";
39:    holiday += 25;
40:    holiday.DisplayDate ();
41:
42:    return 0;
43: }
```

### 输出

```
holiday is on: 12 / 25 / 2021
holiday -= 19 gives: 12 / 6 / 2021
holiday += 25 gives: 12 / 31 / 2021
```

### 分析

感兴趣的加法和减法赋值运算符位于第 12 到 20 行。它们允许你添加和减去表示天数的整数值，例如在 main() 中：

```
35:     holiday -= 19;
39:     holiday += 25;
```

你的 Date 类现在允许用户像处理整数一样添加或删除天数，通过使用接受 int 作为参数的加法或减法赋值运算符。你甚至可以提供加法赋值运算符 (+=) 的重载版本，它们与虚构类 Days 的实例一起工作：

```
// operator that adds a Days to an existing Date
void operator += (const Days& daysToAdd)
{
    day += daysToAdd.GetDays();
}
```

### 注意

乘法赋值 *=、除法赋值 /=、取模赋值 %=、减法赋值 -=、左移赋值 <<=、右移赋值 >>=、异或赋值 ^=、按位包含或赋值 |= 和按位与赋值 &= 运算符的语法与清单 12.5 中所示的加法赋值运算符相似。

尽管重载运算符的最终目标是使类易于使用且直观，但在许多情况下，实现一个运算符可能没有意义。例如，日历类 Date 完全没有按位与赋值运算符 (&=) 的用途。这个类的任何用户都不应该期望（甚至想到）从 greatDay &= 20; 这样的操作中得到有用的结果。

## 相等 (==) 和不等 (!=) 运算符

当一个类 `Date` 的实例与另一个实例进行比较时，你期望什么？

```
if (date1 == date2)
{
    // Do something
}
else
{
    // Do something else
}
```

在没有相等运算符 (==) 的情况下，编译器只是对两个对象执行二进制比较，并在它们完全相同时返回 true。这种二进制比较适用于包含简单数据类型的类的实例（例如当前的 `Date` 类），但如果相关类具有非静态指针成员，则无法工作，例如类 `MyBuffer` 中名为 `m_pNums` 的 `int*`（见清单 9.9）。当比较两个类 `MyBuffer` 的实例时，对成员属性的二进制比较实际上会比较成员指针值（`MyBuffer::m_pNums`）。被比较的两个指针永远不会相等。涉及两个 `MyBuffer` 实例的比较将始终返回 `false`，因为比较的是两个指针成员，而不是它们指向的内容。你可以通过定义比较运算符来解决这个问题。相等运算符的通用表达式如下：

```
bool operator== (const ClassType& compareTo)
{
    // comparison code here, return true if equal else false
}
```

不等运算符可以重用相等运算符：

```
bool operator!= (const ClassType& compareTo)
{
    // comparison code here, return true if unequal else false
}
```

不等运算符可以是相等运算符结果的反向（逻辑非）。清单 12.6 演示了日历类 `Date` 定义的比较运算符。

### 输入

## 清单 12.6 演示 == 和 != 运算符

```
0: #include <iostream>
1: using namespace std;
2:
3: class Date
4: {
5:   private:
6:  int day, month, year;
7:
8:  public:
9:  Date(int inMonth, int inDay, int inYear)
10:     : month(inMonth), day(inDay), year(inYear) {}
11:
12:  bool operator== (const Date& compareTo) const
13:  {
14:      return ((day == compareTo.day)
15:          && (month == compareTo.month)
16:          && (year == compareTo.year));
17:  }
18:
19:  bool operator!= (const Date& compareTo) const
20:  {
21:      return !(this->operator==(compareTo));
22:  }
23:
24:  void DisplayDate()
25:  {
26:      cout << month << " / " << day << " / " << year << endl;
27:  }
28: };
29:
30: int main()
31: {
32:     Date holiday1 (12, 25, 2021);
33:     Date holiday2 (12, 31, 2021);
34:
35:     cout << "holiday 1 is: ";
36:     holiday1.DisplayDate();
37:     cout << "holiday 2 is: ";
38:     holiday2.DisplayDate();
39:
40:     if (holiday1 == holiday2)
41:         cout << "Equality operator: The two are on the same day" << endl;
42:     else
43:         cout << "Equality operator: The two are on different days" << endl;
44:
45:     if (holiday1 != holiday2)
46:         cout << "Inequality operator: The two are on different days" << endl;
47:     else
48:         cout << "Inequality operator: The two are on the same day" << endl;
49:
50:     return 0;
```

### 输出

```
holiday 1 is: 12 / 25 / 2021
holiday 2 is: 12 / 31 / 2021
Equality operator: The two are on different days
Inequality operator: The two are on different days
```

### 分析

相等运算符 (==) 是一个简单的实现，如果日、月和年都相等则返回 `true`，如第 12 到 17 行所示。不等运算符 (`!=`) 重用相等运算符代码，如第 21 行所示，并返回其相反值。有了这些运算符，有助于在 `main()` 的第 40 行和第 45 行比较两个 `Date` 对象 `holiday1` 和 `holiday2`。

## <、>、<= 和 >= 运算符

清单 12.6 中的代码使 `Date` 类足够智能，能够判断两个 `Date` 对象是否相等或不相等。你需要编程小于 (`<`)、大于 (`>`)、小于或等于 (`<=`) 和大于或等于 (`>=`) 运算符，以启动类似于以下内容的条件检查：

```
if (date1 < date2) (// do something)

or

if (date1 <= date2) (// do something)

or

if (date1 > date2) (// do something)

or

if (date1 >= date2) (// do something)
```

这些运算符在清单 12.7 中演示。

### 输入

## 清单 12.7 演示实现 <、>、<= 和 >= 运算符

```
0: #include <iostream>
1: using namespace std;
2:
3: class Date
4: {
5:private:
6:int day, month, year;
7:public:
8:Date(int inMonth, int inDay, int inYear)
9:: month(inMonth), day(inDay), year(inYear) {}
10:bool operator<(const Date& compareTo)
11:{
12:if (year < compareTo.year)
13:return true;
14:else if ((year == compareTo.year) && (month < compareTo.month))
15:return true;
16:else if ((year == compareTo.year) && (month == compareTo.month)
17:&& (day < compareTo.day))
18:return true;
19:else
20:return false;
21:}
22:bool operator<=(const Date& compareTo)
23:{
24:if (this->operator==(compareTo))
25:return true;
26:else
27:return this->operator< (compareTo);
28:}
29:bool operator> (const Date& compareTo)
30:{
31:return !(this->operator<= (compareTo));
32:}
33:bool operator==(const Date& compareTo)
34:{
35:return ((day == compareTo.day)
36:&& (month == compareTo.month)
37:&& (year == compareTo.year));
38:}
39:bool operator>=(const Date& compareTo)
40:{
41:if (this->operator== (compareTo))
42:return true;
```



```
else
    return this->operator> (compareTo);
}

void DisplayDate()
{
    cout << month << " / " << day << " / " << year << endl;
}

int main()
{
    Date holiday1 (12, 25, 2016);
    Date holiday2 (12, 31, 2016);
    cout << "holiday 1 is :";
    holiday1.DisplayDate();
    cout << "holiday 2 is :";
    holiday2.DisplayDate();

    if (holiday1 < holiday2)
    cout << "operator<: holiday1 happens first" << endl;

    if (holiday2 > holiday1)
    cout << "operator>: holiday2 happens later" << endl;

    if (holiday1 <= holiday2)
    cout << "operator<=: holiday1 happens on or before holiday2" << endl;

    if (holiday2 >= holiday1)
    cout << "operator>=: holiday2 happens on or after holiday1" << endl;

    return 0;
}
```

### 输出

holiday 1 is: 12 / 25 / 2021
holiday 2 is: 12 / 31 / 2021
operator<: holiday1 happens first
operator>: holiday2 happens later
operator<=: holiday1 happens on or before holiday2
operator>=: holiday2 happens on or after holiday1

### 分析

感兴趣的运算符在第12行到第51行实现，并部分复用了你在清单12.6中看到的==运算符。

这些运算符在main()函数的第68行到第78行中被使用，因此你可以看到比较两个不同日期现在是多么容易。

## C++20三向比较运算符（<=>）

C++20通过使用三向比较运算符（<=>）来代替<、<=、>、>=运算符，帮助你编写大幅简化的比较操作。

定义此运算符的语法如下：

```
auto operator <=>(const Type& objToCompare)
{
    // comparison code, return type std::strong_ordering
}
```

该运算符最初在一个简单示例中引入（请参阅第5课的清单5.4），清单12.8展示了如何为Date类定义一个<=>运算符——由于其形状，它非正式地被称为“太空船运算符”。

### 输入

## 清单12.8 为Date类编程<=>运算符以比较两个日期

```
0: #include <iostream>
1: #include <compare>
2: using namespace std;
3:
4: class Date
5: {
6: private:
7:     int day, month, year;
8:
9: public:
10:    Date(int inMonth, int inDay, int inYear)
11:       : month(inMonth), day(inDay), year(inYear) {}
12:
13:    auto operator <=>(const Date& rhs) const
14:    {
15:        if (year < rhs.year)
16:            return std::strong_ordering::less;
17:        else if (year > rhs.year)
18:            return std::strong_ordering::greater;
19:        else
20:        {
21:     // years are identical, compare months
22:     if (month < rhs.month)
23:         return std::strong_ordering::less;
24:     else if (month > rhs.month)
25:         return std::strong_ordering::greater;
26:     else
27:     {
28:         // months are identical, compare days
29:         if (day < rhs.day)
30:             return std::strong_ordering::less;
31:         else if (day > rhs.day)
32:             return std::strong_ordering::greater;
33:         else
34:             return std::strong_ordering::equal;
35:     }
36: }
37: };
38:
39: int main()
40: {
41:     cout << "Enter a date: month, day & year" << endl;
42:     int month, day, year;
43:     cin >> month;
44:     cin >> day;
45:     cin >> year;
46:     Date date1(month, day, year);
47:
48:     cout << "Enter another date: month, day & year" << endl;
49:     cin >> month;
50:     cin >> day;
51:     cin >> year;
52:     Date date2(month, day, year);
53:
54:     auto result = date1 <=> date2;
55:
56:     if (result < 0)
57:         cout << "Date 1 occurs before Date 2" << endl;
58:     else if (result > 0)
59:         cout << "Date 1 occurs after Date 2" << endl;
60:     else
61:         cout << "Dates are equal" << endl;
62:
63:     return 0;
64: }
```

### 输出

```
First run:
Enter a date: month, day & year
12
25
2021
Enter another date: month, day & year
1
1
2022
Date 1 occurs before Date 2
```

```
Next run:
Enter a date: month, day & year
6
2
2030
Enter another date: month, day & year
1
1
2001
Date 1 occurs after Date 2
```

```
Final run:
Enter a date: month, day & year
12
25
2021
Enter another date: month, day & year
12
25
2021
Dates are equal
```

### 分析

为简单起见，该类不验证用户输入。第13行到第37行为Date类定义了太空船运算符，该运算符在main()的第55行中使用。请注意，清单12.8中Date类的定义比清单12.7中的定义短了整整20行——而且功能没有任何损失！这就是三向比较运算符的威力。

### 注意

你可以通过使用关键字`default`来调用编译器定义的三向比较运算符，如下所示：

```
auto operator <=> (const T&) const = default;
```

这对某些简单类可能有效，但对`Date`类则不行，因为默认比较在产生结果之前不太可能按年、月、日的顺序智能地进行比较。

## 复制赋值运算符（=）

有时你希望将一个类实例的内容赋值给另一个类，例如：

```
Date holiday(12, 25, 2021);
Date anotherHoliday(1, 1, 2022);
anotherHoliday = holiday; // uses copy assignment operator
```

此赋值会调用编译器在类中内置的默认复制赋值运算符（当你未提供一个时）。根据类的性质，默认复制赋值运算符可能不足，尤其是当类管理的资源不会被复制时。默认复制赋值运算符的这个问题与第9课中讨论的默认复制构造函数的问题类似。为确保深拷贝，如同复制构造函数一样，你需要指定一个伴随的复制赋值运算符：

```
ClassType& operator= (const ClassType& copySource)
{
    if(this != &copySource) // protection against copy into self
    {
    // copy assignment operator implementation
    }
    return *this;
}
```

如果类封装了原始指针（如清单9.9中的`MyBuffer`类），深拷贝非常重要。为确保赋值期间进行深拷贝，你需要定义一个复制赋值运算符，如清单12.9所示。

### 输入

## 清单12.9 带有复制赋值运算符（=）的更好的`MyBuffer`类（源自清单9.9）

```
0: #include <iostream>
1: #include <algorithm>
2: using namespace std;
3: class MyBuffer
4: {
5: private:
6: int* myNums;
7: unsigned int buflength;
8:
9: public:
10: MyBuffer(unsigned int length)
11: {
12: buflength = length;
13: myNums = new int[length]; // allocate memory
14: }
15:
16: MyBuffer& operator= (const MyBuffer& src) // copy assignment
17: {
18: cout << "Copy Assignment creating deep copy" << endl;
19: if (myNums != src.myNums) // avoid copy to self
20: {
21: if (myNums)
22: delete[] myNums;
23:
24: buflength = src.buflength;
25: myNums = new int[buflength];
26: copy(src.myNums, src.myNums + buflength, myNums); // deep copy
27: }
28:
29: return *this;
30: }
31:
32: ~MyBuffer()
33: {
34: delete[] myNums; // free allocated memory
35: }
36:
37: void SetValue(unsigned int index, int value)
38: {
39: if (index < buflength) // check for bounds
40: *(myNums + index) = value;
41: }
42:
43: void DisplayBuf()
44: {
45: for (unsigned int counter = 0; counter < buflength; ++counter)
46: {
47:     cout << *(myNums + counter) << " ";
48: }
49: cout << endl;
50: }
51:
52: int main()
53: {
54:     cout << "How many integers would you like to store? ";
55:     unsigned int numsToStore = 0;
56:     cin >> numsToStore;
57:
58:     MyBuffer buf(numsToStore);
59:     for (unsigned int counter = 0; counter < numsToStore; ++counter)
60:     {
61:         cout << "Enter value: ";
62:         int valueEntered = 0;
63:         cin >> valueEntered;
64:         buf.SetValue(counter, valueEntered);
65:     }
66:
67:     MyBuffer anotherBuf(1); // initialize to contain just 1 int
68:     anotherBuf = buf;
69:     anotherBuf.DisplayBuf();
70:
71:     return 0; // no crash, at destruction of buf
72: }
```

### 输出

How many integers would you like to store? 3
Enter value: 101
Enter value: 202
Enter value: 303
Copy Assignment creating deep copy
101 202 303

### 分析

我在此示例中故意省略了复制构造函数以减少代码行数（但你在编程此类类时应该插入它；请参阅清单9.9作为指南）。复制赋值运算符在第16行到第27行实现，并由main()中的第68行调用。它在功能上与复制构造函数相似，并执行起始检查以确保同一对象既不是复制源也不是复制目标。检查返回true后，MyBuffer的复制赋值运算符首先释放其内部缓冲区myNums，并



然后从复制源重新分配文本空间，然后使用 std::copy() 进行复制，如第 26 行所示。输出中的最后一行包含用户输入的数字，这些数字是使用用于存储它们的初始对象的副本生成的。

### Tip

std::copy() 是标准模板库提供的许多有用算法之一。要使用它，需要包含头文件 <algorithm>。

这些算法在第 23 课“STL 算法”中进行了详细讨论。

### Caution

在实现管理使用 new 分配的数组等动态分配资源的类时，请始终确保除了构造函数和析构函数之外，还已实现（或评估了实现）拷贝构造函数和拷贝赋值运算符。

除非在复制类对象时解决资源所有权问题，否则您的类是不完整的，在使用时会危及应用程序的稳定性。

### Tip

要创建一个不可复制的类，请将拷贝构造函数和拷贝赋值运算符声明为私有。仅声明为私有而不实现，就足以让编译器在所有尝试通过值传递给函数或将一个实例赋值给另一个实例来复制此类时抛出错误。

## 下标运算符 []

允许以数组样式 [] 访问类的运算符称为下标运算符。下标运算符的典型语法是

```
return_type operator [] (subscript_type subscript);
```

因此，在创建诸如 MyBuffer 之类的类（该类将字符的动态数组类封装在 char * 缓冲区中）时，下标运算符使得随机访问缓冲区中的单个字符变得非常容易：

```
class MyBuffer
{
// ... other class members
public:
/*const*/ char& operator [] (int index) /*const*/
{
// return the char at position index in buffer
}
};
```

### 输入

### 清单 12.10 在 MyBuffer 类中实现下标运算符 ([]) 以允许随机访问 MyBuffer::myNums 中包含的字符

```
0: #include <iostream>
1: using namespace std;
2:
3: class MyBuffer
4: {
5: private:
6: int* myNums;
7: unsigned int buflength;
8:
9: public:
10: MyBuffer(unsigned int length)
11: {
12: buflength = length;
13: myNums = new int[length]; // allocate memory
14: }
15:
16: int& operator[] (unsigned int index)
17: {
18: return myNums[index];
19: }
20:
21: // Insert copy constructor & copy assignment operator
22: // from previous listings here
23:
24: ~MyBuffer()
25: {
26: delete[] myNums; // free allocated memory
27: }
```

```
28: };
29:
30: int main()
31: {
32:   cout << "How many integers would you like to store? ";
33:   unsigned int numsToStore = 0;
34:   cin >> numsToStore;
35:
36:   MyBuffer buf(numsToStore);
37:   for (unsigned int counter = 0; counter < numsToStore; ++counter)
38:   {
39:     cout << "Enter value: ";
40:     cin >> buf[counter];
41:   }
42:
43:   for (unsigned int counter = 0; counter < numsToStore; ++counter)
44:     cout << "Value " << counter << " is " << buf[counter] << endl;
45:
46:   return 0;
47: }
```

### 输出

How many integers would you like to store? 3
Enter value: 101
Enter value: 202
Enter value: -101
Value 0 is 101
Value 1 is 202
Value 2 is -101

### 分析

该程序完成的简单任务是接受用户输入的数字，将该信息存储在自定义数组 MyBuffer 中，然后显示该数组中的数字。这里最需要注意的是在第 16 至 19 行引入了下标运算符 ([])，它有助于直观（即类似数组）的访问，如 main() 中第 40 行和第 44 行所示。

### Caution

在编程运算符时，使用关键字 const 也很重要。要确保下标运算符 ([]) 仅用于读取数据而不用于修改数据，最好将运算符定义为

```
const int& operator[] (unsigned int index) const
{
    return myNums[index];
}
```

通过使用 const，您可以保护内部成员 MyBuffer::myNums，防止通过 operator[] 从外部直接修改。除了将返回值归类为 const 之外，还将运算符函数类型限制为 const，以确保它无法修改类的成员属性。

一般来说，请使用尽可能大的 const 限制，以避免意外的数据修改并增加对类成员属性的保护。

您可以通过实现下标运算符的 const 版本来改进清单 12.10 中显示的版本：

```
const int& operator[] (unsigned int index) const
{
    return myNums[index];
}
```

此修改是支持 MyBuffer 类 const 实例所必需的，例如：

```
const MyBuffer constBuf(20);
cout << constBuf[0];
```

还有其他二元运算符（请参阅表 12.2）可以重新定义或重载，但本课不再进一步讨论。然而，它们的实现与已讨论过的运算符的实现类似。

其他运算符，例如逻辑运算符和按位运算符，如果拥有它们能增强类的用途，则需要对其进行编程。显然，诸如 date 之类的日历类不一定需要实现逻辑运算符，而执行数值功能的类可能需要它们。

在重载运算符或编写新运算符时，请牢记类的目标及其用途。

## 函数运算符 ()

运算符 () 使对象表现得像函数，称为函数运算符。此类运算符在标准模板库 (STL) 中使用，尤其是与 STL 算法一起使用。它们可用于做出决策；此类函数对象通常称为一元或二元谓词，具体取决于它们操作的操作数数量。清单 12.11 显示了一个非常简单的函数对象，以帮助您了解赋予这些对象如此有趣名称的原因。

### 输入

### 清单 12.11 使用 () 运算符创建的函数对象

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class Display
5: {
6: public:
7: void operator() (string input) const
8: {
9: cout << input << endl;
10: }
11: };
12:
13: int main()
14: {
15: Display displayFuncObj;
16:
17: // equivalent to displayFuncObj.operator() ("Display this string!"
18: displayFuncObj("Display this string!");
19:
20: return 0;
21: }
```

### 输出

Display this string!

### 分析

第 7 至 10 行实现了 operator()，随后在 main() 函数的第 18 行中使用。请注意，编译器允许在第 18 行将对象 displayFuncObj 用作函数，方法是隐式将看起来像函数调用的内容转换为对 operator() 的调用。因此，此运算符也称为函数运算符 ()，Display 的对象也称为函数对象或仿函数。本主题在第 21 课“理解函数对象”中进行了详尽讨论。

## 用于高性能编程的移动构造函数和移动赋值运算符

移动构造函数和移动赋值运算符是 C++11 标准中引入的性能优化特性。它们确保临时值（即不超出该语句的右值）不会被浪费性地复制。在处理管理动态分配资源的类（例如动态数组类或字符串类）时，这尤其有用。

### 不需要的复制步骤的问题

请查看清单 12.4 中实现的加法运算符 (+)。请注意，它实际上会创建一个副本并返回它。如果如清单 12.9 所示的 MyBuffer 类支持加法运算符，则以下代码行将是简单连接的有效示例：

```
MyBuffer buf1(5);
MyBuffer buf2(15);
MyBuffer buf3(buf1+buf2); // operator+, copy constructor
MyBuffer bufsum (1);
bufSum = buf1 + buf2 + buf3; // operator+, copy constructor, copy assignment
```

因此，有助于连接和赋值的有用运算符会导致性能问题，因为需要多个内部复制步骤。例如，拷贝构造函数会对表达式结束后不再存在的临时值执行深拷贝。通过引入移动构造函数和移动赋值运算符，已解决了此问题，它们有助于避免多个内部资源复制/重新赋值步骤，从而提高复制或赋值步骤的性能。

### 声明移动构造函数和移动赋值运算符

您可以按如下方式编程移动构造函数：

```
class Sample
{
private:
    Type *ptrResource;

public:
    Sample(Sample&& moveSource) // Move constructor, note &&
    {
        ptrResource = moveSource.ptrResource; // take ownership, start move
        moveSource.ptrResource = NULL;
    }

    Sample& operator= (Sample&& moveSource)//move assignment operator, note &&
    {
        if(this != &moveSource)
        {
            delete [] ptrResource; // free own resource
```



```cpp
ptrResource = moveSource.ptrResource; // take ownership, start r
moveSource.ptrResource = NULL; // free move source of ownership
}
}
Sample(); // default constructor
Sample(const Sample& copySource); // copy constructor
Sample& operator= (const Sample& copySource); // copy assignment
};
```

因此，移动构造函数和赋值运算符的声明与常规拷贝构造函数和拷贝赋值运算符的声明不同之处在于，输入参数的类型是 Sample&&。此外，由于输入参数是移动源，它不能是 const 参数，因为它会被修改。返回值保持不变；它们分别是构造函数和赋值运算符的重载版本。

符合标准的编译器确保对于右值临时对象，使用移动构造函数而非拷贝构造函数，并调用移动赋值运算符而非拷贝赋值运算符。在你对这两者的实现中，你要确保不是进行拷贝，而是直接将资源从源移动到目标。清单 12.12 演示了这两项最近新增内容在优化类 MyBuffer 时的有效性。

## 输入

## 清单 12.12 带有移动构造函数和移动赋值运算符的 myBuffer 类（此外还有拷贝构造函数和拷贝赋值运算符）

```
0: #include <iostream>
1: #include <algorithm>
2: using namespace std;
3: class MyBuffer
4: {
5: private:
6: int* myNums;
7: unsigned int bufLength;
8:
9: public:
10: MyBuffer(unsigned int length)
11: {
12: cout << "Constructing new instance with " \
13: << length << " elements" << endl;
14: bufLength = length;
15: myNums = new int[length]; // allocate memory
16: }
17:
18: MyBuffer(const MyBuffer& src) // copy constructor
19: {
20:     cout << "Copy constructor creating deep copy" << endl;
21:     bufLength = src.bufLength;
22:     myNums = new int[bufLength];
23:     copy(src.myNums, src.myNums + bufLength, myNums); // deep copy
24: }
25:
26: MyBuffer(MyBuffer&& src) // move constructor
27: {
28:     cout << "Move constructor transferring ownership" << endl;
29:     if (src.myNums != NULL)
30:     {
31:         bufLength = src.bufLength;
32:         myNums = src.myNums; // take ownership
33:
34:         src.myNums = NULL;
35:         src.bufLength = 0;
36:     }
37: }
38:
39:
40: MyBuffer& operator= (const MyBuffer& src) // copy assignment
41: {
42:     cout << "Copy Assignment creating deep copy" << endl;
43:     if (myNums != src.myNums) // avoid copy to self
44:     {
45:         if (myNums)
46:             delete[] myNums;
47:
48:         bufLength = src.bufLength;
49:         myNums = new int[bufLength];
50:         copy(src.myNums, src.myNums + bufLength, myNums); // deep copy
51:     }
52:
53:     return *this;
54: }
55:
56: MyBuffer& operator= (MyBuffer&& src) // move assignment
57: {
58:     cout << "Move assignment transferring ownership" << endl;
59:     if ((src.myNums != NULL) && (myNums != src.myNums))
60:     {
61:         delete[] myNums;
62:
63:         myNums = src.myNums; // take ownership
64:         bufLength = src.bufLength;
65:
66:         src.bufLength = 0;
67:         src.myNums = NULL;
68:     }
69:
70:     return *this;
71: }
72:
73: MyBuffer operator + (const MyBuffer& bufToAppend)
74: {
75:     cout << "Operator + concatenating" << endl;
76:     MyBuffer newBuf(this->bufLength + bufToAppend.bufLength);
77:
78:     for (unsigned int counter = 0; counter < bufLength; ++counter)
79:     newBuf.SetValue(counter, *(myNums + counter));
80:
81:     for (unsigned int counter = 0; counter < bufToAppend.bufLength; ++counter)
82:     newBuf.SetValue(counter + bufLength, *(bufToAppend.myNums + counter));
83:
84:     return newBuf;
85: }
86:
87: ~MyBuffer()
88: {
89:     delete[] myNums; // free allocated memory
90: }
91:
92: void SetValue(unsigned int index, int value)
93: {
94:     if (index < bufLength) // check for bounds
95:     *(myNums + index) = value;
96: }
97:
98: void DisplayBuf()
99: {
100:     for (unsigned int counter = 0; counter < bufLength; ++counter)
101:     cout << *(myNums + counter) << " ";
102:
103:     cout << endl;
104: }
105:};
106:
107: int main()
108: {
109:   MyBuffer buf1(5);
110:   MyBuffer buf2(15);
111:
112:   cout << "Concatenation at object instantiation: " << endl;
113:   MyBuffer buf3(buf1 + buf2);
114:   MyBuffer bufSum(1);
115:
116:   cout << "Concatenation at assignment: " << endl;
117:   bufSum = buf1 + buf2 + buf3;
118:
119:   return 0;
120: }
```

## 输出

没有移动构造函数和移动赋值运算符的输出：

```
Constructing new instance with 5 elements
Constructing new instance with 15 elements
Concatenation at object instantiation:
Operator + concatenating
Constructing new instance with 20 elements
Copy constructor creating deep copy
Constructing new instance with 1 elements
Concatenation at assignment:
Operator + concatenating
Constructing new instance with 20 elements
Copy constructor creating deep copy
Operator + concatenating
Constructing new instance with 40 elements
Copy constructor creating deep copy
Copy Assignment creating deep copy
```

启用移动构造函数和移动赋值运算符的输出 (MSVC)：

```
Constructing new instance with 5 elements
Constructing new instance with 15 elements
Concatenation at object instantiation:
Operator + concatenating
Constructing new instance with 20 elements
Move constructor transferring ownership
Constructing new instance with 1 elements
Concatenation at assignment:
Operator + concatenating
Constructing new instance with 20 elements
**Move constructor transferring ownership**
Operator + concatenating
Constructing new instance with 40 elements
**Move constructor transferring ownership**
Move assignment transferring ownership
```

启用移动构造函数和移动赋值运算符的输出 (g++)：

```
Constructing new instance with 5 elements
Constructing new instance with 15 elements
Concatenation at object instantiation:
Operator + concatenating
Constructing new instance with 20 elements
Constructing new instance with 1 elements
Concatenation at assignment:
Operator + concatenating
Constructing new instance with 20 elements
Operator + concatenating
Constructing new instance with 40 elements
**Move assignment transferring ownership**
```

## 分析

这是一段较长的代码示例，但其中大部分内容在之前的示例和课程中已经演示过。本清单中最重要的部分是第 26 至 38 行，它们实现了移动构造函数，以及第 56 至 71 行，它们包含了移动赋值运算符。输出中受此添加影响的行已用粗体标记。请注意，与不包含这两个实体的同一类相比，输出发生了巨大变化：不必要的深拷贝步骤已消失。如果你再次查看移动构造函数和移动赋值运算符的实现，你会发现移动语义本质上是通过从移动源 `src` 获取资源所有权来实现的，如移动构造函数中的第 33 行和移动赋值运算符中的第 63 行所示。然后在第 35 行和第 67 行将 `NULL` 赋值给移动源指针。这种对 `NULL` 的赋值确保，作为移动源的实例的析构函数基本上不会通过第 89 行的 `delete` 进行内存释放，因为所有权已移动到目标对象。请注意，在没有移动构造函数的情况下，会调用拷贝构造函数，并且它会对所指向的字符串进行深拷贝。因此，移动构造函数通过减少不必要的内存分配和拷贝步骤，节省了大量处理时间。

请注意，移动构造函数和移动赋值运算符是可选的；它们对于程序的正确运行并非必不可少。然而，它们能带来性能的巨大提升和资源消耗的大幅减少。与拷贝构造函数和拷贝赋值运算符不同，编译器不会为你添加移动构造函数或移动赋值运算符的默认实现。





## Tip

清单 12.12 还演示了 g++（版本 11.11）生成的输出与 MSVC（版本 16.11）不同。g++ 默认会省略某些构造步骤。当你在 Visual Studio 中启用最大优化时，将得到可比较的输出。

## User-Defined Literals

用户定义的字面量

Literal constants were introduced in Lesson 3, “Using Variables, Declaring Constants.” Here are some examples of literal constants:

字面量常量在第 3 课“使用变量、声明常量”中介绍过。以下是一些字面量常量的示例：

```
int bankBalance = 10000;
long long companyNetWorth = 50'000'000'000; // 50 billion
double pi = 3.14;
char firstAlphabet = 'a';
const char* sayHello = "Hello!";
```

In this code, 10000, 50'000'000'000, 3.14, 'a', and "Hello!" are all literal constants. Since C++11, the C++ standard includes features that allow you to define your own literals. For instance, if you are working in a scientific application that deals with thermodynamics, you might want all your temperatures to be stored using the Kelvin scale. You might then declare all your temperatures like this:

在这段代码中，10000、50'000'000'000、3.14、'a' 和 "Hello!" 均为字面量常量。自 C++11 起，C++ 标准中包含允许你定义自有字面量的特性。例如，如果你正在处理热力学相关的科学应用程序，可能希望所有温度都使用开尔文标度存储。那么你可以这样声明所有温度：

```
Temperature k1 = 32.15_F;
Temperature k2 = 0.0_C;
```

By using the literals _F and _C, which you have defined, you make your application a lot simpler to read and, therefore, maintain.

通过使用你定义的字面量 _F 和 _C，可以让应用程序的阅读和维护变得简单得多。

To define your own literal, you define operator "" like this:

要定义自有字面量，请按如下方式定义 operator ""：

```
ReturnType operator "" YourLiteral(ValueType value)
{
    // conversion code here
}
```

## Note

注意

Depending on the nature of the user-defined literal, the ValueType parameter would be restricted to one of the following:

根据用户定义字面量的性质，ValueType 参数将限制为以下之一：

- `unsigned long long int` 用于整型字面量
- `long double` 用于浮点型字面量
- `char`、`wchar_t`、`char16_t` 或 `char32_t` 用于字符型字面量
- `const char*` 用于原始字符串字面量
- `const char*` 与 `size_t` 共同用于字符串字面量
- `const wchar_t*` 与 `size_t` 共同用于字符串字面量
- `const char16_t*` 与 `size_t` 共同用于字符串字面量
- `const char32_t*` 与 `size_t` 共同用于字符串字面量

## Input

输入

## Listing 12.13 Conversion from Fahrenheit and Centigrade to the Kelvin Scale

清单 12.13 从华氏度和摄氏度转换为开尔文标度

```
0: #include <iostream>
1: using namespace std;
2:
3: struct Temperature
4: {
5:     double Kelvin;
6:     Temperature(long double kelvin) : Kelvin(kelvin) {}
7: };
8:
9: Temperature operator"" _C(long double celsius)
10: {
11:     return Temperature(celsius + 273);
12: }
13:
14: Temperature operator"" _F(long double fahrenheit)
15: {
16:     return Temperature((fahrenheit + 459.67) * 5 / 9);
17: }
18:
19: int main()
20: {
21:     Temperature k1 = 31.73_F;
22:     Temperature k2 = 0.0_C;
23:
24:     cout << "k1 is " << k1.Kelvin << " Kelvin" << endl;
25:     cout << "k2 is " << k2.Kelvin << " Kelvin" << endl;
26:
27:     return 0;
28: }
```

## Output

输出

```
k1 is 273 Kelvin
k2 is 273 Kelvin
```

## Analysis

分析

Lines 21 and 22 initialize two instances of `Temperature`: one using a user-defined literal `_F` to declare an initial value in Fahrenheit and the other using a user-defined literal to declare an initial value in Celsius (formerly called Centigrade). The two literals are defined in Lines 9 through 17 and do the work of converting the respective units into Kelvin and returning an instance of `Temperature`. Note that `k2` has intentionally been initialized to `0.0_C` and not to `0_C` because the literal `_C` has been defined (and is required) to take a `long double` as input value, and `0` would be interpreted as an integer.

第 21 行和第 22 行初始化两个 `Temperature` 实例：一个使用用户定义字面量 `_F` 来声明华氏度的初始值，另一个使用用户定义字面量来声明摄氏度（以前称为 Centigrade）的初始值。这两个字面量在第 9 行至第 17 行中定义，负责将相应单位转换为开尔文并返回 `Temperature` 实例。请注意，`k2` 故意初始化为 `0.0_C` 而非 `0_C`，因为字面量 `_C` 已定义（且需要）以 `long double` 作为输入值，而 `0` 会被解释为整数。

## Operators That Cannot Be Overloaded

无法重载的运算符

C++ gives you a lot of flexibility in customizing the behavior of operators and making your classes easy to use. However, it does not allow you to change or alter the behavior of some operators that are expected to perform consistently. The operators that cannot be redefined are shown in Table 12.3.

C++ 在自定义运算符行为和使类易于使用方面为你提供了很大的灵活性。但是，它不允许你更改或修改某些预期应保持一致行为的运算符。无法重新定义的运算符如表 12.3 所示。

## Table 12.3 Operators That Cannot Be Overloaded or Redefined

表 12.3 无法重载或重新定义的运算符

| Operator | Description |
|---|---|
| . | Member selection |
| .* | Pointer-to-member selection |
| :: | Scope resolution |
| ? : | Conditional ternary operator |
| sizeof | Gets the size of an object/class type |

| 运算符 | 描述 |
|---|---|
| . | 成员选择 |
| .* | 指向成员的指针选择 |
| :: | 作用域解析 |
| ? : | 条件三元运算符 |
| sizeof | 获取对象/类类型的大小 |

| DO | DON'T |
| :--- | :--- |
| DO program as many operators as needed to make a class easy to consume—but not more.<br>DO mark conversion operators as explicit to avoid implicit conversions. | DON'T rely on the default copy assignment operator and copy constructor supplied by the compiler as they perform deep copies of pointers that are members of the class. |
| DO always program a copy assignment operator (with a copy constructor and destructor) in a class that contains pointer members.<br>DO program a move assignment operator and move constructor for classes that manage dynamically allocated resources, such as an array of data. | DON'T rely on the compiler to create a move assignment operator or move constructor. The compiler does not automatically create them for you but instead falls back on the regular copy assignment operator and copy constructor. |

| 做 | 不要 |
| :--- | :--- |
| 按需编写尽可能多的运算符来使类易于使用——但不要过多。<br>将转换运算符标记为 explicit，以避免隐式转换。 | 不要依赖编译器提供的默认复制赋值运算符和复制构造函数，因为它们会对类成员指针执行深拷贝。 |
| 始终在包含指针成员的类中编写复制赋值运算符（以及复制构造函数和析构函数）。<br>为管理动态分配资源（例如数据数组）的类编写移动赋值运算符和移动构造函数。 | 不要依赖编译器来创建移动赋值运算符或移动构造函数。编译器不会自动为你创建它们，而是会回退到常规复制赋值运算符和复制构造函数。 |

## Summary

总结

In this lesson, you learned how programming operators can make a significant difference in the ease with which your class can be consumed. When programming a class that manages a resource—for example, a dynamic array or a string—you need to supply at least a copy constructor and copy assignment operator, in addition to a destructor. A utility class that manages a dynamic array can do very well with a move constructor and a move assignment operator which ensures that the contained resource is not deep copied for temporary objects. Last but not least, you learned that operators such as ., .*, ::, and sizeof cannot be redefined.

在本课中，你学习了编程运算符如何在类易于使用方面产生显著差异。在编程管理资源（例如动态数组或字符串）的类时，除了析构函数外，还需要提供至少一个复制构造函数和复制赋值运算符。管理动态数组的实用类可以很好地使用移动构造函数和移动赋值运算符，以确保临时对象不会对包含的资源执行深拷贝。最后，你了解到 .、.*、:: 和 sizeof 等运算符无法重新定义。

## Q&A

问答

Q. My class encapsulates a dynamic array of integers. What functions and operators should I implement at a minimum?

Q. 我的类封装了一个整数动态数组。我至少应该实现哪些函数和运算符？

A. When programming such a class, you need to clearly define the behavior in the scenario where an instance is being copied directly into another via assignment or copied indirectly by being passed to a function by value. You typically implement the copy constructor, copy assignment operator, and destructor. You also implement the move constructor and move assignment operator if you want to tweak the performance of this class in certain cases. To enable array-like access to elements stored inside an instance of the class, you need to overload the subscript operator (`[]`).

A. 编程此类类时，需要明确定义在通过赋值将一个实例直接复制到另一个实例，或通过按值传递给函数而间接复制时的行为。通常需要实现复制构造函数、复制赋值运算符和析构函数。如果希望在某些情况下调整此类的性能，还需要实现移动构造函数和移动赋值运算符。要启用对类实例中存储元素的类似数组的访问，需要重载下标运算符（`[]`）。

Q. I have an instance object of a class. I want to support this syntax: `cout << object`. What operator do I need to implement?

Q. 我有一个类的实例对象。我希望支持此语法：`cout << object`。我需要实现哪个运算符？

A. You need to implement a conversion operator that allows your class to be interpreted as a type that `std::cout` can handle up front. One way is to define the operator `char*()`.

A. 需要实现一个转换运算符，允许将你的类解释为 `std::cout` 可以直接处理的类型。一种方法是定义运算符 `char*()`。

Q. I want to create my own smart pointer class. What functions and operators do I need to implement at a minimum?

Q. 我想创建自己的智能指针类。我至少需要实现哪些函数和运算符？

A. A smart pointer needs to be able to be used as a normal pointer, as in `*pSmartPtr` or `pSmartPtr->Func()`. To enable this, you implement the operators `*` and `->`. In addition, to create a smart pointer, you need to take care of automatic resource release/returns by programming the destructor accordingly, and you need to clearly define how copy or assignment works by implementing the copy constructor and copy assignment operator. As an alternative, you could prohibit copying by declaring these as private.

A. 智能指针需要能够像普通指针一样使用，例如 `*pSmartPtr` 或 `pSmartPtr->Func()`。要实现此功能，需要实现运算符 `*` 和 `->`。此外，要创建智能指针，需要通过相应编程析构函数来处理自动资源释放/归还，并需要通过实现复制构造函数和复制赋值运算符来明确定义复制或赋值的工作方式。作为替代方案，可以通过将这些声明为 private 来禁止复制。

## Workshop

研习班

The Workshop contains quiz questions to help solidify your understanding of the material covered and exercises to provide you with experience in using what you've learned. Try to answer the quiz and exercise questions before checking the answers in Appendix E and be certain you understand the answers before going to the next lesson.

研习班包含测验问题，以帮助巩固你对所学内容的理解，并包含练习，以让你有机会使用所学内容。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保你理解答案后再进入下一课。

## Quiz

测验

- 1. In the following snippet, can the subscript operator (`[]`) return `const` and non-`const` variants of return types?

- 1. 在以下代码片段中，下标运算符（`[]`）可以返回 `const` 和非 `const` 变体的返回类型吗？

  `const Type& operator[](int index);`
  `Type& operator[](int index); // is this OK?`

  `const Type& operator[](int index);`
  `Type& operator[](int index); // 这样可以吗？`

- 2. Would you ever declare the copy constructor or copy assignment operator as private?

- 2. 你是否会将复制构造函数或复制赋值运算符声明为 private？

- 3. Would it make sense to define a move constructor and move assignment operator for the class `Date`?

- 3. 为类 `Date` 定义移动构造函数和移动赋值运算符是否有意义？

## Exercises

练习



- 1. 为类 *Date* 编写一个转换运算符，将其持有的日期转换为整数。
- 2. 为类 *DynamicFloats* 编写移动构造函数和移动赋值运算符，该类将动态分配的数组封装为私有成员 *float*。

## 第 13 课。强制类型转换运算符

强制类型转换是一种机制，程序员可以通过它临时或永久地更改编译器对对象的解释。（程序员并未更改对象本身，只是更改了对对象的解释。）更改对象解释的运算符称为 _强制类型转换运算符_。

在本课中，你将学习

- 强制类型转换运算符的必要性
- 为何 C 风格强制转换不受欢迎
- 四个 C++ 强制类型转换运算符
- 向上转型和向下转型的概念
- 为何不强烈推荐 C++ 强制类型转换运算符

### 强制类型转换的必要性

在编写良好的 C++ 应用程序所构建的完全类型安全且类型严格的世界中，不需要强制类型转换或强制类型转换运算符。然而，我们生活在一个模块可能由不同的人使用不同环境编程的世界中。新编程的代码需要与旧版代码和库协同工作。为了实现这种互操作性，编译器需要被指示以使应用程序能够正确编译和运行的方式来解释数据。这种互操作性是通过强制类型转换运算符实现的。

让我们举一个现实世界的例子。C++ 编译器将 `bool` 作为原生类型支持，并且需要支持链接到多年前用 C 语言编写的库。此类旧版代码和库通常使用整数类型来存储布尔数据，因为当时编译器并未原生支持类型 `bool`。昔日的布尔类型类似于

```
typedef unsigned short BOOL;
```

返回布尔数据的函数将声明为

```
BOOL IsX ();
```

新 C++ 应用程序的程序员在使用旧版库时，需要让其编译器原生支持的 `bool` 数据类型与库返回的 `BOOL` 数据类型协同工作。实现这种互操作性的方法是使用强制转换：

```
bool Result = (bool)IsX(); // C-style cast interprets BOOL as bool
```

C++ 的演变导致了 C++ 强制类型转换运算符的出现，并继续支持旧版 C 风格强制转换运算符。你需要理解这两种强制转换风格，因为当今世界同时使用两者。

### 为何某些 C++ 程序员不喜欢 C 风格强制转换

类型安全是增加 C++ 编程质量的属性之一。大多数 C++ 编译器不会允许你这样做：

```
char* staticStr = "Hello World";
int* intArray = staticStr; // error: cannot convert char* to int*
```

> ——这很正确！

话虽如此，编译器需要向后兼容以支持旧版代码；因此，它们需要允许强制转换。在这样做时，它们允许诸如以下的代码：

```
int* intArray = (int*)staticStr; // cast one problem away, create another
```

这种 C 风格强制转换迫使编译器将目标解释为程序员想要赋值的类型。即使类型完全不兼容，强制转换也会抑制编译错误。在这种情况下，程序员实际上是给编译器戴上了口罩，迫使它服从。在将 `char*` 解释为 `int*` 时，编译器未执行任何转换。换句话说，在这个示例中，C 风格强制转换损害了类型安全并削弱了程序的质量。

### C++ 强制类型转换运算符

尽管强制类型转换有缺点，但强制类型转换的概念不能被舍弃。在许多情况下，强制转换是合法地解决重要兼容性问题所必需的。此外，C++ 提供了一种专门针对基于继承的场景的新强制类型转换运算符，这种运算符在 C 语言编程中不存在。

四个 C++ 强制类型转换运算符是

- static_cast
- dynamic_cast
- reinterpret_cast
- const_cast

强制类型转换运算符的用法语法是一致的：

```
destination_type result = cast_operator<destination_type> (object_to_cast)
```

### 使用 static_cast

`static_cast` 可用于在相关类型之间转换指针，并对标准数据类型执行显式类型转换，这些转换原本会自动或隐式发生。就指针而言，`static_cast` 实现了基本的编译时检查，以确保指针正在被转换为相关类型。这相对于 C 风格强制转换是一种改进，后者允许将一个对象的指针转换为完全不相关的类型而不会发出任何警告。使用 `static_cast`，指针可以向上转型为基类型，也可以向下转型为派生类型，如以下代码示例所示：

```cpp
Base* objBase = new Derived();
Derived* objDer = static_cast<Derived*>(objBase); // ok!
// class Unrelated is not related to Base
Unrelated* notRelated = static_cast<Unrelated*>(objBase); // Error
// The cast is not permitted as types are unrelated
```

### 注意

将 `Derived*` 转换为 `Base*` 称为 *向上转型*，可以不使用任何显式强制类型转换运算符来完成：

```cpp
Derived objDerived;
Base* objBase = &objDerived; // ok!
```

将 `Base*` 转换为 `Derived*` 称为 *向下转型*，如果不使用显式强制类型转换运算符，则无法完成：

```cpp
Derived objDerived;
Base* objBase = &objDerived; // Upcast, ok!
Derived* objDer = objBase; // Error: Downcast, needs explicit
```

但是，请注意，`static_cast` 仅验证指针类型是否相关。它 _不_ 执行任何运行时检查。因此，使用 `static_cast` 时，程序员仍然可能犯下这个错误：

```cpp
Base* objBase = new Base();
Derived* objDer = static_cast<Derived*>(objBase); // Still no errors!
```

在这里，`objDer` 指向 `Base` 类型，而不是 `Derived` 类型。`static_cast` 通过验证相关的类型是否相关（它们确实相关）来执行编译时检查，因此允许进行强制转换。它不执行运行时检查以确保被指向的对象是 `Derived` 类型。使用此指针 `objDer` 调用派生类中的方法 `objDer->DerivedFunction()` 可以编译，但执行时肯定会导致意外行为。

除了帮助进行向上转型和向下转型外，`static_cast` 在许多情况下还可以帮助将隐式强制转换变为显式，并引起程序员或读者的注意：

```cpp
double Pi = 3.14159265;
int num = static_cast<int>(Pi); // Making an otherwise implicit cast, expl
```

在此代码中，num = Pi 也有效并会产生相同的效果。但是，使用 static_cast 会将转换的性质引起读者的注意，并表明（对于了解 static_cast 的人）编译器已根据编译时可用的信息执行了必要的调整，以执行所需的类型转换。当使用已使用关键字 explicit 声明的转换运算符或构造函数时，您也需要使用 static_cast。通过关键字 explicit 避免隐式转换在第 9 课“Classes and Objects”和第 12 课“Operator Types and Operator Overloading”中讨论。

### 使用 dynamic_cast 和运行时类型识别

动态强制转换，顾名思义，是静态强制转换的对立面，实际上在运行时（即应用程序执行时）执行强制转换。可以检查 dynamic_cast 操作的结果，以查看强制转换尝试是否成功。dynamic_cast 运算符的典型用法语法是

```
destination_type* Dest = dynamic_cast<class_type*>(Source);
```

```
if(Dest) // Check for success of the casting operation
Dest->CallFunc();
```

例如：

```
Base* objBase = new Derived();
```

```
// Perform a downcast
```

```
Derived* objDer = dynamic_cast<Derived*>(objBase);
```

```
if(objDer) // Check for success of the cast
objDer->CallDerivedMethod();
```

如本简短示例所示，给定一个指向基类对象的指针，程序员可以使用 dynamic_cast 来验证被指向目标对象的类型，然后再将该指针用作该类型。请注意，在此代码片段中，目标对象显然是派生类型。因此，该示例仅用于演示。然而，情况并非总是如此——例如，当类型为 derived* 的指针被传递给接受 Base* 的函数时。该函数可以使用 dynamic_cast，给定一个基类指针来检测类型，然后执行特定于检测到的类型的操作。因此，dynamic_cast 有助于在运行时确定类型，并在安全时允许使用强制转换的指针。请参见清单 13.1，该清单使用了与基类 Fish 相关的熟悉类层次结构 Tuna 和 Carp，其中函数 detectFishType() 动态检测“鱼”是“金枪鱼”还是“鲤鱼”。

### 注意

在运行时识别对象类型的这种机制称为运行时类型识别（RTTI）。





## 列表 13.1 使用动态转换判断鱼对象是金枪鱼还是鲤鱼

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5: public:
6:     virtual void Swim()
7:     {
8:         cout << "Fish swims in water" << endl;
9:     }
10:
11:     // base class should always have virtual destructor
12:     virtual ~Fish() {}
13: };
14:
15: class Tuna: public Fish
16: {
17: public:
18:     void Swim()
19:     {
20:         cout << "Tuna swims real fast in the sea" << endl;
21:     }
22:
23:     void BecomeDinner()
24:     {
25:         cout << "Tuna became dinner in Sushi" << endl;
26:     }
27: };
28:
29: class Carp: public Fish
30: {
31: public:
32:     void Swim()
33:     {
34:         cout << "Carp swims real slow in the lake" << endl;
35:     }
36:
37:     void Talk()
38:     {
39:         cout << "Carp talked Carp!" << endl;
40:     }
41: };
42:
43: void DetectFishType(Fish* objFish)
44: {
45:     Tuna* objTuna = dynamic_cast<Tuna*>(objFish);
46:     if (objTuna) // check success of cast
47:     {
48:         cout << "Detected Tuna. Making Tuna dinner: " << endl;
49:         objTuna->BecomeDinner();
50:     }
51:
52:     Carp* objCarp = dynamic_cast<Carp*>(objFish);
53:     if (objCarp)
54:     {
55:         cout << "Detected Carp. Making carp talk: " << endl;
56:         objCarp->Talk();
57:     }
58:
59:     cout << "Verifying type using virtual Fish::Swim()" << endl;
60:     objFish->Swim(); // calling virtual function Swim
61: }
62:
63: int main()
64: {
65:     Carp myLunch;
66:     Tuna myDinner;
67:
68:     DetectFishType(&myDinner);
69:     cout << endl;
70:     DetectFishType(&myLunch);
71:
72:     return 0;
73:}
```

## 输出

Detected Tuna. Making Tuna dinner:
Tuna became dinner in Sushi
Verifying type using virtual Fish::Swim()
Tuna swims real fast in the sea

Detected Carp. Making carp talk:
Carp talked Carp!
Verifying type using virtual Fish::Swim()
Carp swims real slow in the lake

## 分析

本示例使用了一个层次结构，其中类 `Tuna` 和 `Carp` 继承自 `Fish`。出于解释目的，不仅两个派生类都实现了虚函数 `Swim()`，而且每个类都包含特定于其类型的函数（即 `Tuna::BecomeDinner()` 和 `Carp::Talk()`）。本示例的特别之处在于，给定基类 `Fish*` 的一个实例，你能够动态检测该指针是指向 `Tuna` 还是 `Carp`。这种动态检测或运行时类型识别发生在函数 `DetectFishType()` 中，该函数定义在第 43 至 61 行。在第 45 行，`dynamic_cast` 用于测试类型为 `Fish*` 的输入基类指针是否为类型 `Tuna*`。如果此 `Fish*` 指向 `Tuna`，则运算符返回一个有效地址；否则，它返回 `NULL`。因此，`dynamic_cast` 的结果始终需要检查其有效性。在第 46 行的检查成功后，你知道指针 `objTuna` 指向一个有效的 `Tuna`，并且可以使用它调用函数 `Tuna::BecomeDinner()`，如第 49 行所示。对于 `Carp`，你使用指针来调用函数 `Carp::Talk()`，如第 56 行所示。在返回之前，`DetectFishType()` 通过调用 `Fish::Swim()` 来验证类型，该函数是虚函数，并将调用重定向到在 `Tuna` 或 `Carp` 中实现的 `Swim()` 方法（视情况而定）。

## 注意

> `dynamic_cast` 操作的返回值应始终检查其有效性。当转换失败时，它是 `nullptr`。

## 使用 `reinterpret_cast`

`reinterpret_cast` 是 C++ 转换运算器中最接近 C 风格转换的一个。它确实允许程序员将一个对象类型转换为另一个类型，无论这些类型是否相关；也就是说，它强制重新解释类型，如下例所示：

```cpp
Base* objBase = new Base();
Unrelated* notRelated = reinterpret_cast<Unrelated*>(objBase);
// The code above compiles, yet bad programming!
```

这种转换实际上强制编译器接受 `static_cast` 通常不允许的情况。它在需要将数据转换为简单类型（以便应用程序编程接口（API）可以接受）的应用程序中找到用途（例如设备驱动程序）。例如，某些操作系统级 API 要求数据作为字节数组发送（即作为 `unsigned char` 指针）：

```cpp
SomeClass* object = new SomeClass();
// Need to send the object as a byte_stream...
unsigned char* bytesToAPI = reinterpret_cast<unsigned char*>(object);
```

此代码中使用的转换没有更改 `object` 的二进制表示。没有其他 C++ 转换运算器会允许这种会损害类型安全的转换。因此，在执行其他不安全的操作时，`reinterpret_cast` 是最后的手段。

> **注意**
>
> 在应用程序中避免使用 `reinterpret_cast`，因为它会抑制类型安全，允许将类型 X 解释为不相关的类型 Y。

## 使用 `const_cast`

`const_cast` 允许你关闭对象的 `const` 访问修饰符。你可能在想 C++ 最初为什么需要这个。在理想情况下，程序员正确编写类，他们会记住频繁且在正确的位置使用 `const` 关键字。不幸的是，现实世界大不相同，如下面的代码很常见：

```cpp
class SomeClass
{
public:
    // ...
    void DisplayMembers(); //problem - display function isn't const
};
```

因此，当你编写如下函数时

```cpp
void DisplayAllData (const SomeClass& object)
{
    object.DisplayMembers (); // Compile failure
    // reason: call to a non-const member using a const reference
}
```

将 `object` 作为 `const` 引用传递是正确的。毕竟，显示函数应该是只读的，不应允许调用非 `const` 成员函数；也就是说，不应允许调用可以更改对象状态的函数。但是，`SomeClass::DisplayMembers()` 应该是 `const` 的，但不幸的是，它不是。现在，只要 `SomeClass` 属于你且源代码在你的控制之下，你就可以对 `DisplayMembers()` 进行正确的更改。但是，在许多情况下，它可能属于第三方库，你无法进行更改。在这种情况下，`const_cast` 是你的救星。

在这种情况下调用 `DisplayMembers()` 的代码是

```cpp
void DisplayAllData (const SomeClass& object)
{
    SomeClass& refData = const_cast<SomeClass&>(object);
    refData.DisplayMembers(); // Allowed!
}
```

## 注意

你应该仅在最后手段时才使用 `const_cast` 来调用非 `const` 函数。

请注意，`const_cast` 也可以与指针一起使用：

```cpp
void DisplayAllData (const SomeClass* data)
{
    // data->DisplayMembers(); // Error: attempt to invoke a non-const function
    SomeClass* pCastedData = const_cast<SomeClass*>(data);
    pCastedData->DisplayMembers(); // Allowed!
}
```

## C++ 转换运算器的问题

并非所有人都对 C++ 转换运算器感到满意——即使是那些拥护 C++ 的人也不例外。他们的理由从语法笨拙且不直观到这些操作是多余的不等。例如：

```cpp
double PI = 3.14159265;

// C++ style cast: static_cast
int num = static_cast<int>(PI); // result: Num is 3

// C-style cast
int num2 = (int)PI; // result: num2 is 3

// leave casting to the compiler
int num3 = PI; // result: num3 is 3. No errors!
```

这三种情况都能达到相同的结果。编译器足够智能，能够正确转换此类类型。这使得转换语法看起来是多余的。

同样，每个有效的 `static_cast` 用法都可以同样好地由 C 风格转换来处理：

```cpp
// using static_cast
Derived* objDer = static_cast <Derived*>(objBase);

// But, this works just as well...
Derived* objDerSimple = (Derived*)objBase;
```

因此，使用 `static_cast` 的优势往往被其笨拙的语法所掩盖。

查看其他运算符，当 `static_cast` 不起作用时，`reinterpret_cast` 用于强行通过。对于修改 `const` 而言，`const_cast` 也是如此。





访问修饰符。如果你的继承层次结构设计良好，并且使用基类实例调用虚函数，则可以避免使用`dynamic_cast`。因此，许多专家认为，编写良好的现代C++应用程序可以不使用转换运算符。然而，在处理与旧版代码的互操作性问题时，这些运算符是必需的。

| 应做 | 不应做 |
| :--- | :--- |
| **应做** 记住，将`Derived*`转换为`Base*`称为向上转型，并且本质上是安全的。 | **不应做** 在使用`dynamic_cast`后，不要忘记检查指针的有效性。 |
| **应做** 记住，将`Base*`直接转换为`Derived*`称为向下转型，除非你使用`dynamic_cast`并检查成功，否则可能不安全。 | **不应做** 不要围绕使用`dynamic_cast`的RTTI设计应用程序；改用实现良好的虚函数。 |
| **应做** 记住，创建继承层次结构的目标通常是拥有虚函数，当调用时，使用基类指针以确保调用可用的派生类版本。 | |

## 摘要

在本课中，你学习了不同的C++转换运算符，以及使用和不使用它们的理由。你还了解到，一般来说，你应该避免使用转换。

## 问答

Q. 使用`const_cast`将指针或引用转换为指向`const`对象的指针或引用，以修改`const`对象的内容，可以吗？

A. 绝对不可以。此类操作的结果未定义，而且绝非所期望。

Q. 我需要一个`Bird*`，但手头有一个`Dog*`。编译器不允许我将`Dog`对象的指针用作`Bird*`。但是，当我使用`reinterpret_cast`将`Dog*`转换为`Bird*`时，编译器没有报错，并且似乎我可以使用此指针调用`Bird`的成员函数`Fly()`。这样可以吗？

A. 再次强调，绝对不可以。`reinterpret_cast`只更改指针的解释；它不会更改被指向的对象（仍然是一个`Dog`）。在`Dog`对象上调用`Fly()`函数不会给你带来期望的结果，并且可能导致应用程序失败。

Q. 我有一个`Derived`对象，由一个`Base*`类型的`objBase`指向。我确定`objBase`指向一个`Derived`对象，所以我真的需要使用`dynamic_cast`吗？

A. 因为你确定被指向的对象是`Derived`类型，所以你可以使用`static_cast`来提高运行时性能。

Q. C++提供了转换运算符，但我被建议尽量避免使用它们。为什么？

A. 转换运算符在集成旧版代码时很有用，但在大多数情况下，编写良好的现代C++应用程序不需要它们。

## 研讨会

研讨会包含测验问题，以帮助巩固你对所学内容的理解，以及练习，以让你有机会使用所学内容。在查看附录E中的答案之前，请尝试回答测验和练习问题，并确保你理解答案后再进入下一课。

## 测验

- 1. 你有一个基类对象指针`objBase`。你会使用哪种转换来确定它是`Derived1`类型还是`Derived2`类型？
- 2. 你有一个对象的`const`引用，并尝试调用你编写的公共成员函数。编译器不允许这样做，因为该函数不是`const`成员。你会修改该函数，还是会使用`const_cast`？
- 3. 判断正误：`reinterpret_cast`只应在`static_cast`不起作用且已知转换是必需且安全时使用。
- 4. 判断正误：许多基于`static_cast`的转换（尤其是简单数据类型之间的转换）会由优秀的C++编译器自动执行。

## 练习

- 1. BUG BUSTERS：以下代码有什么问题？

```
void DoSomething(Base* objBase)
{
    Derived* objDer = dynamic_cast <Derived*> (objBase);
    objDer->DerivedClassMethod();
}
```

- 2. 你有一个指向金枪鱼类对象的指针objFish：

```
Fish* objFish = new Tuna;
Tuna* objTuna = <what cast?>objFish;
```

你会使用哪种转换来获取指向此金枪鱼类型对象的`Tuna*`指针？请使用代码演示。

## 第14课。宏和模板简介

到现在，你应该已经对基本C++语法有了扎实的理解。你即将学习有助于高效编程C++应用程序的语言特性。

在本课中，你将学习

- 预处理器简介
- `#define`关键字和宏
- 模板简介
- 如何编写模板函数和类
- 宏与模板的区别
- 如何使用`static_assert`执行编译时检查

### 预处理器和编译器

第2课“C++程序的结构”介绍了预处理器。顾名思义，预处理器在编译器之前运行。换句话说，你使用预处理器通过预处理指令来影响编译的内容。这些指令以#符号开头。例如：

```
// instruct preprocessor to insert contents of iostream here
#include <iostream>
```

```
// define a macro constant
#define ARRAY_LENGTH 25
int numbers[ARRAY_LENGTH]; // array of 25 integers
```

```
// define a macro function
#define SQUARE(x) ((x) * (x))
const int twentyFive = SQUARE(5);
```

本课重点介绍上述代码片段中展示的两种预处理指令：一种是使用`#define`定义常量，另一种是使用`#define`定义宏函数。这些指令指示预处理器将宏（`ARRAY_LENGTH`或`SQUARE`）的每个实例替换为其定义的值。

### 注意

宏执行文本替换。预处理器不会做任何智能处理。它只是用其他文本替换标识符——而不验证

### 使用宏#define定义常量

使用#define组合常量的语法很简单：

```
#define identifier replacement-text
```

例如，你定义常量ARRAY_LENGTH以被替换为25，如下所示：

```
#define ARRAY_LENGTH 25
```

现在，预处理器在遇到文本ARRAY_LENGTH的任何地方都会将此标识符替换为25：

```
int numbers[ARRAY_LENGTH];
double radiuses[ARRAY_LENGTH];
std::string names[ARRAY_LENGTH];
```

预处理器运行后，上述代码对编译器可见的内容如下：

```
int numbers[25]; // an array of 25 integers
double radiuses[25]; // an array of 25 doubles
std::string names[25]; // an array of 25 std::strings
```

替换适用于你代码的每个部分，包括像这样的for循环：

```
for(int index = 0; index < ARRAY_LENGTH; ++index)
    numbers[index] = index;
```

此for循环对编译器可见的内容为

```
for(int index = 0; index < 25; ++index)
    numbers[index] = index;
```

要准确了解此类宏的工作原理，请查看清单14.1。

### 输入

### 清单14.1 声明和使用定义常量的宏

```
0: #include <iostream>
1: #include<string>
2: using namespace std;
3:
4: #define ARRAY_LENGTH 25
5: #define PI 3.1416
6: #define MY_DOUBLE double
7: #define FAV_WHISKY "Jack Daniels"
8:
9: int main()
10: {
11:     int numbers [ARRAY_LENGTH] = {0};
12:     cout << "Array's length: " << sizeof(numbers) / sizeof(int) << endl
13:
14:     cout << "Enter a radius: ";
15:     MY_DOUBLE radius = 0;
16:     cin >> radius;
17:     cout << "Area is: " << PI * radius * radius << endl;
18:
19:     string favoriteWhisky (FAV_WHISKY);
20:     cout << "My favorite drink is: " << FAV_WHISKY << endl;
21:
22:     return 0;
23: }
```

### 输出

Array's length: 25
Enter a radius: 2.1569
Area is: 14.6154
My favorite drink is: Jack Daniels

### 分析

ARRAY_LENGTH、PI、MY_DOUBLE和FAV_WHISKY分别是第4至7行定义的四个宏常量。如你所见，ARRAY_LENGTH在第11行用于定义数组的长度，这已通过在第12行使用sizeof()运算符间接得到确认。MY_DOUBLE在第15行用于声明double类型的变量radius，PI在第17行用于计算圆的面积。最后，FAV_WHISKY在第19行用于初始化std::string对象，并在第20行的cout语句中直接使用。所有这些实例都表明预处理器只是进行简单的文本替换。

清单14.1中所示的这种简单文本替换存在缺点。

### 提示

在执行文本替换时，预处理器不会检查替换的正确性（但编译器总是会检查）。你可以像这样在清单14.1的第7行定义FAV_WHISKY：



#define FAV_WHISKY 42 // previously "Jack Daniels"

这将导致第 19 行针对 `std::string` 实例化出现编译错误。但是，在没有第 19 行的情况下，编译器会继续打印以下内容：

我最喜欢的饮料是：42

当然，这说不通，而且最重要的是，它会未被发现地通过。此外，你对宏定义的常量 `PI` 控制不多：它是 `double` 还是 `float`？答案是都不是。对于预处理器来说，`PI` 只是一个文本替换元素 3.1416。它不是一个定义的数据类型。

常量最好使用带数据类型的 `const` 关键字来定义。以下是更好的替代方案：

```
const int ARRAY_LENGTH = 25;
const double PI = 3.1416;
const char* FAV_WHISKY = "Jack Daniels";
typedef double MY_DOUBLE; // typedef aliases a type
```

## 使用宏防止多重包含

C++ 程序员通常在 .H 文件（也称为头文件）中声明类和函数。函数在 .CPP 文件中定义，这些文件使用 #include <header> 预处理器指令包含头文件。如果一个头文件（我们称之为 class1.h）声明了一个类，该类包含另一个在 class2.h 中声明的类作为成员，那么 class1.h 需要包含 class2.h。如果设计复杂，且另一个类也需要前者，那么 class2.h 也会包含 class1.h！

然而，对于预处理器来说，两个互相包含的头文件是一个递归性质的问题。为了避免这个问题，你可以将宏与预处理器指令 #ifndef 和 #endif 结合使用。

包含 <header2.h> 的 header1.h 如下所示：

```
#ifndef HEADER1_H_ //multiple inclusion guard
#define HEADER1_H_ // preprocessor will read this and following lines once
#include <header2.h>

class Class1
{
  // class members
};

#endif // end of header1.h
```

header2.h 类似，但使用不同的宏定义，并且包含 <header1.h>：

```
#ifndef HEADER2_H_ //multiple inclusion guard
#define HEADER2_H_
#include <header1.h>
class Class2
{
// class members
};
#endif // end of header2.h
```

## 注意

#ifndef 可以读作“if-not-defined”。它是一个条件处理命令，指示预处理器仅在标识符未定义时才继续。此检查确保预处理器仅对随后的行工作一次。

#endif 标记预处理器的此条件处理指令的结束。

因此，当预处理器在第一次运行中进入 header1.h 并遇到 #ifndef 语句时，它会注意到宏 HEADER1_H_ 未定义并继续。#ifndef 后的第一行定义宏 HEADER1_H_，确保该文件的第二次预处理器运行在第一个包含 #ifndef 的行处终止，因为该条件现在评估为 false。header2.h 也是如此。这种简单机制可以说是 C++ 编程世界中最常用的基于宏的功能之一。

## 提示

C++20 引入了模块。模块提供了一种现代方式来重用以前包含在头文件 (.h) 中的代码。模块不需要多重包含保护，并大幅减少了编译特别大型代码库所需的时间。它们在第 31 课“C++20 模块和 C++23”中介绍。

## 使用 #define 编写宏函数

预处理器可以简单地替换由宏标识的文本元素，因此预处理器常用于编写简单函数，如本示例所示：

```
#define SQUARE(x) ( (x) * (x) )
```

此代码确定一个数的平方。同样，计算圆面积的宏如下所示：

```
#define PI 3.1416
#define AREA_CIRCLE(r) (PI*(r)*(r))
```

宏函数常用于此类非常简单的计算。它们看起来像常规函数调用，但在编译前会内联展开。因此，在某些情况下，它们可以帮助提高代码性能。清单 14.2 演示了这些宏函数的使用。

## 输入

## 清单 14.2 使用计算数字平方、圆面积以及两个数最小值和最大值的宏函数

```
0: #include<iostream>
1: #include<string>
2: using namespace std;
3:
4: #define SQUARE(x) ((x) * (x))
5: #define PI 3.1416
6: #define AREA_CIRCLE(r) (PI*(r)*(r))
7: #define MAX(a, b) (((a) > (b)) ? (a) : (b))
8: #define MIN(a, b) (((a) < (b)) ? (a) : (b))
9:
10: int main()
11: {
12:   cout << "Enter an integer: ";
13:   int num = 0;
14:   cin >> num;
15:
16:   cout << "SQUARE( " << num << " ) = " << SQUARE(num) << endl;
17:   cout << "Area of a circle with radius " << num << " is: ";
18:   cout << AREA_CIRCLE(num) << endl;
19:
20:   cout << "Enter another integer: ";
21:   int num2 = 0;
22:   cin >> num2;
23:
24:   cout << "MIN( " << num << ", " << num2 << " ) = ";
25:   cout << MIN(num, num2) << endl;
26:
27:   cout << "MAX( " << num << ", " << num2 << " ) = ";
28:   cout << MAX(num, num2) << endl;
29:
30:   return 0;
31: }
```

## 输出

```
Enter an integer: 36
SQUARE(36) = 1296
Area of a circle with radius 36 is: 4071.51
Enter another integer: -101
MIN(36, -101) = -101
MAX(36, -101) = 36
```

## 分析

第 4 至 8 行包含一些实用宏函数，用于返回数字的平方、圆的面积以及两个数的最小值和最大值。请注意，第 6 行的 `AREA_CIRCLE` 使用宏上下文 `PI` 计算面积，从而表明一个宏可以复用另一个宏。毕竟，这些只是预处理器的纯文本替换命令。让我们分析第 25 行，它使用宏 `MIN`：

```
cout << MIN (num, num2) << endl;
```

此行本质上以以下格式提供给编译器，其中宏在原位展开：

```
cout << (((num) < (num2)) ? (num) : (num2)) << endl;
```

> **注意**
> 请注意，宏不区分类型，因此宏函数可能会引起问题。例如，`AREA_CIRCLE` 理想情况下应是一个返回 double 的函数，以便你确定计算出的面积的返回值解析。

## 为什么要用这么多括号？

再看一下计算圆面积的宏：

```
#define AREA_CIRCLE(r) (PI*(r)*(r))
```

此计算语法很奇特。看看使用了多少个括号。另外，将此语法与函数 `Area()`（最初在第 7 课“使用函数组织代码”的清单 7.1 中介绍）的以下语法进行比较：

```
double Area(double radius)
{
    return Pi * radius * radius; // look, no parentheses?
}
```

那么，为什么宏要用这么多括号，而函数中的相同公式却不需要？原因在于宏的求值方式：作为预处理器支持的文本替换机制。

考虑去掉大部分括号的宏：

```
#define AREA_CIRCLE(r) (PI*r*r)
```

当使用类似以下的语句调用此宏时会发生什么：

```
cout << AREA_CIRCLE (4+6);
```

编译器会将其展开为

```
cout << (PI*4+6*4+6); // not the same as PI*10*10
```

因此，根据乘法先于加法的运算符优先级规则，编译器实际上将面积评估为：

```
cout << (PI*4+24+6); // 42.5664 (which is incorrect)
```

在没有括号的情况下，纯文本转换会对编程逻辑造成破坏！括号有助于避免此问题：

```
#define AREA_CIRCLE(r) (PI*(r)*(r))
```

```
cout << AREA_CIRCLE (4+6);
```

编译器将替换后的表达式视为以下内容：

```
cout << (PI*(4+6)*(4+6)); // PI*10*10, as expected
```

括号会自动导致计算准确的面积，使你的宏代码独立于运算符优先级及其影响。

## 使用 assert 宏验证表达式

虽然测试代码可能执行的每条路径和每个潜在数据输入是件好事，但对于大型应用程序的程序员来说，如此一丝不苟可能不现实。不过，可以检查有效的表达式或变量值。

assert 宏使你能够做到这一点。你需要先包含 <cassert>，然后如下所示使用 assert：

```
assert(expression that evaluates to true or false);
```

验证指针内容的 assert() 使用示例是

```
#include <cassert>
#include <cstddef>
#include <new>
```



int main()
{
    char* sayHello = new (std::nothrow) char[25];
    assert(sayHello != NULL); // throws a message if pointer is NULL
    // other code
    delete[] sayHello;
    return 0;
}

assert() 可确保在指针无效时通知您。出于演示目的，我将 `sayHello` 初始化为 NULL，在调试模式下执行并使用 g++ 编译时，程序会产生以下输出：

```
int main(): Assertion 'sayHello != NULL' failed.
```

在某些配置（例如调试模式）下，Visual Studio 可能会弹出可视化警报。因此，`assert()` 是一个实用的调试功能；例如，您可以使用 `assert()` 验证函数的输入参数。强烈建议这样做，有助于您从长远角度提高代码质量。

## 使用宏函数的优缺点

宏允许您重用某些实用函数，无论您处理的变量类型是什么。请再次考虑清单 14.2 中的以下行：

```
#define MIN(a, b) (((a) < (b)) ? (a) : (b))
```

您可以在整数上使用此宏函数 `MIN`：

```
cout << MIN(25, 101) << endl;
```

您也可以在 `double` 上重用它：

```
cout << MIN(0.1, 0.2) << endl;
```

请注意，如果 `MIN()` 是普通函数，您需要编写两个变体：`MIN_INT()`（接受 `int` 参数并返回 `int`）和 `MIN_DOUBLE()`（使用 `double` 类型执行相同操作）。将 `MIN()` 定义为宏可以减少代码行数，并诱使一些程序员使用宏来定义简单的实用函数。这些宏函数在编译前会内联展开，因此简单宏的性能优于执行相同任务的普通函数调用。这是因为函数调用需要创建调用栈、传递参数等——这些管理开销通常比 `MIN()` 本身的计算耗费更多 CPU 时间。然而，宏不支持任何形式的类型安全，这会影响程序质量，是一个主要缺点。此外，调试复杂的宏并不容易。如果您需要编写既与类型无关又类型安全的泛型函数，应使用模板函数而非宏函数。这些函数将在下一节中介绍。如果您需要提升性能，可以调用内联函数。（您已经学习过使用关键字 inline 编写内联函数。请参阅第 7 课的清单 7.10。）

| 应做 | 不应做 |
|---|---|
| 应尽可能少地使用宏。 | 不要忘记在宏函数定义中用括号 (...) 包裹变量。 |
| 应尽可能使用 const 变量而非宏。 | 不要忘记在代码中大量使用 assert() 语句；它们不会进入发布版本，且有助于提高代码质量。 |
| 应记住宏不是类型安全的，且预处理器不执行类型检查。 | |

是时候学习使用模板进行泛型编程实践了！

## 模板简介

模板可以说是 C++ 最强大的特性之一。根据《韦氏词典》，模板是“确立或作为模式的东西”。

此定义与 C++ 术语中模板的定义颇为接近。C++ 中的模板使您能够定义可应用于不同类型对象的行为。这听起来与宏允许您做的事危险地接近；请考虑确定两个数中较大值的简单宏 MAX。然而，宏是类型不安全的，而模板是类型安全的。

### 模板声明语法

声明模板时，先使用 template 关键字，后跟类型参数列表。此声明的格式为

```
template <parameter list>
function or class declaration
```

关键字 `template` 标志着模板声明的开始，模板参数列表包含关键字 `typename`，它定义了模板参数 `objtype`，使其成为模板实例化所针对的对象类型的占位符：

```
template <typename T1, typename T2 = T1>
bool TemplateFunction(const T1& param1, const T2& param2);
```

```
// A template class
template <typename T1, typename T2 = T1>
class MyTemplate
{
private:
    T1 member1;
    T2 member2;

public:
    T1 GetMember1() { return member1; }
    // ... other methods
};
```

这里展示了一个模板函数和一个模板类，每个都接受两个模板参数 `T1` 和 `T2`，其中 `T2` 的默认类型为 `T1`。

## 不同类型的模板声明

模板声明可以是

- 函数的声明或定义
- 类的声明或定义
- 类模板的成员函数或成员类的定义
- 类模板的静态数据成员的定义
- 嵌套在类模板内的类的静态数据成员的定义
- 类或类模板的成员模板的定义

## 模板函数

想象一个能够自动适应不同类型参数的函数，而无需为每种类型定义重载版本。使用模板语法可以实现这样的函数！让我们分析一个示例模板声明，它相当于之前讨论过的宏 `MAX`，用于返回两个提供参数中的较大值：

```
template <typename objType>
const objType& GetMax(const objType& value1, const objType& value2)
{
    if (value1 > value2)
        return value1;
else
    return value2;
}
```

### 示例用法：

```
int num1 = 25;
int num2 = 40;
int maxVal = GetMax<int>(num1, num2);
double double1 = 1.1;
double double2 = 1.01;
double maxVal = GetMax<double>(double1, double2);
```

请注意 GetMax 调用中使用的 <int> 细节。它实际上将模板参数 objType 定义为 int。根据前面的代码，编译器会生成模板函数 GetMax 的两个版本，可视化如下：

```
const int& GetMax(const int& value1, const int& value2)
{
    //...
}
const double& GetMax(const double& value1, const double& value2)
{
    // ...
}
```

然而，实际上模板函数不一定需要伴随类型说明符。因此，以下函数调用也能完美工作：

```
int maxVal = GetMax(num1, num2);
```

编译器足够智能，能够理解模板函数是针对整数类型调用的。然而，对于模板类，您需要显式指定类型，如清单 14.3 所示。

### 输入

## 清单 14.3 有助于求两个提供值中较大值的模板函数 GetMax

```
0: #include<iostream>
1: #include<string>
2: using namespace std;
3:
4: template <typename Type>
5: const Type& GetMax(const Type& value1, const Type& value2)
6: {
7:     if (value1 > value2)
8:     return value1;
9: else
10:     return value2;
11: }
12:
13: template <typename Type>
14: void DisplayComparison(const Type& value1, const Type& value2)
15: {
16:     cout << "GetMax(" << value1 << ", " << value2 << ") = ";
17:     cout << GetMax(value1, value2) << endl;
18: }
19:
20: int main()
21: {
22:     int num1 = -101, num2 = 2011;
23:     DisplayComparison(num1, num2);
24:
25:     double d1 = 3.14, d2 = 3.1416;
26:     DisplayComparison(d1, d2);
27:
28:     string name1("Jack"), name2("John");
29:     DisplayComparison(name1, name2);
30:
31:     return 0;
32: }
```

### 输出

GetMax(-101, 2011) = 2011
GetMax(3.14, 3.1416) = 3.1416
GetMax(Jack, John) = John

## 分析

此示例包含两个模板函数：第 4 至 11 行的 `GetMax()`，由第 13 至 18 行的 `DisplayComparison()` 使用。`main()` 在第 23、26 和 29 行演示了如何为截然不同的数据类型（`integer`、`double` 和 `std::string`）重用同一模板函数。这些模板函数不仅像其宏对应物一样可重用，而且更易于编程和维护，并且是类型安全的。

请注意，您也可以显式指定类型来调用 `DisplayComparison`：

```
23: `DisplayComparison<int>(num1, num2);`
```

然而，调用模板函数时无需这样做。您不需要指定模板参数类型，因为编译器能够自动推断。但是，使用模板类时，您确实需要指定类型。





## 模板与类型安全

清单 14.3 中的模板函数 `DisplayComparison()` 和 `GetMax()` 是类型安全的。这意味着它们不会允许像下面这样毫无意义的调用：

```cpp
DisplayComparison(num1, name1);
```

这样的调用会立即导致编译失败。

## 模板类

第 9 课，“类与对象”，教导你类是封装某些属性以及操作这些属性的方法的编程单元。属性通常是私有成员，例如类 `Human` 中的 `int age`。类是设计蓝图，类的现实世界表现是类的对象。因此，`Tom` 可以被视为类 `Human` 的一个对象，其属性 `age` 包含值 15，例如。看起来在这种情况下，年龄是以年为单位提供的。如果出于应用程序特有的某些原因，你需要将年龄存储为自出生以来的秒数，那么 `int` 可能不够用。为保险起见，你可能想改用 `long long`。这时模板类就派上用场了。模板类是 C++ 类的模板化版本；它们是蓝图的蓝图。使用模板类时，你可以指定要为其专门化类的“类型”。这使你可以创建一些人，其模板参数 `Age` 为 `long long`，一些为 `int`，还有一些 `Age` 为 `short` 类型的整数。

使用单个模板参数 `T` 来保存类型 `T` 的成员变量的简单模板类可以定义如下：

```cpp
template <typename T>
class HoldVarType
{
private:
    T value;

public:
    void SetValue (const T& newValue) { value = newValue; }
    T& GetValue() { return value; }
};
```

变量 `value` 的类型是 `T`，而 `T` 在模板使用时（即模板被 *实例化* 时）才被解析。那么，让我们看看这个模板类的示例用法：

```cpp
HoldVarType<int> holdInt; // template instantiation for int
holdInt.SetValue(5);
cout << "The value stored is: " << holdInt.GetValue() << endl;
```

这个示例展示了如何使用这个模板类来保存和检索类型 `int` 的对象；也就是说，`Template` 类是针对类型 `int` 的模板参数实例化的。同样，你可以使用同一个类以类似的方式处理字符串：

```cpp
HoldVarType<string> holdStr;
holdStr.SetValue("Sample string");
cout << "The value stored is: " << holdStr.GetValue() << endl;
```

因此，模板类为类定义了一个模式，并帮助在模板可能实例化的不同数据类型上实现该模式。

> **提示**
>
> 模板类可以使用除 `int` 等简单类型或标准模板库提供的类以外的类型进行实例化。你可以使用自己定义的类来实例化模板。例如，当你将定义模板类 `HoldVarType` 的代码添加到第 9 课清单 9.1 中时，你可以通过将以下代码追加到 `main()` 来为类 `Human` 实例化模板：
>
> ```cpp
> HoldVarType<Human> holdHuman;
> holdHuman.SetValue(firstMan);
> holdHuman.GetValue().IntroduceSelf();
> ```

## 声明带有多个参数的模板

你可以扩展模板参数列表来声明多个参数，用逗号分隔。因此，如果你想声明一个保存一对对象的泛型类，这些对象可以是不同类型，你可以使用下面示例中所示的构造（该示例显示了一个带有两个模板参数的模板类）：

```cpp
template <typename T1, typename T2>
class HoldsPair
{
private:
  T1 value1;
  T2 value2;

public:
  // Constructor that initializes member variables
  HoldsPair(const T1& val1, const T2& val2)
  {
    value1 = val1;
    value2 = val2;
  };

  // ... Other member functions
};
```

在这个示例中，类 HoldsPair 接受名为 T1 和 T2 的两个模板参数。你可以使用这个类来保存两个相同类型或不同类型的对象，如下所示：

```cpp
// A template instantiation that pairs an int with a double
HoldsPair<int, double> pairIntDouble(6, 1.99);
// A template instantiation that pairs an int with an int
HoldsPair<int, int> pairIntDouble(6, 500);
```

## 声明带有默认参数的模板

你可以修改 `HoldsPair <...,>` 的先前版本，将 `int` 声明为默认模板参数类型：

```cpp
template <typename T1=int, typename T2=int>
class HoldsPair
{
// ... method declarations
};
```

这与定义默认输入参数值的函数在构造上相似，区别在于在此情况下，你定义的是默认类型。

因此，`HoldsPair` 的用法可以简化为

```cpp
// Pair an int with an int (default type)
HoldsPair<> pairInts (6, 500);
```

## 示例模板类：HoldsPair

是时候进一步开发迄今为止介绍过的 `HoldsPair` 的模板版本了。请看清单 14.4。

### 输入

### 清单 14.4 带有一对成员属性的模板类

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: // template with default params: int & double
4: template <typename T1=int, typename T2=double>
5: class HoldsPair
6: {
7: private:
8: T1 value1;
9: T2 value2;
10: public:
11: HoldsPair(const T1& val1, const T2& val2) // constructor
: value1(val1), value2(val2) {}
// Accessor functions
const T1& GetFirstValue() const
{
return value1;
}

const T2& GetSecondValue() const
{
return value2;
}
};

int main ()
{
HoldsPair<> pairIntDbl (300, 10.09);
HoldsPair<short, const char*> pairShortStr(25, "Learn templates, love C++");
cout << "The first object contains -" << endl;
cout << "Value 1: " << pairIntDbl.GetFirstValue() << endl;
cout << "Value 2: " << pairIntDbl.GetSecondValue() << endl;

cout << "The second object contains -" << endl;
cout << "Value 1: " << pairShortStr.GetFirstValue() << endl;
cout << "Value 2: " << pairShortStr.GetSecondValue() << endl;

return 0;
}
```

### 输出

第一个对象包含 -
值 1：300
值 2：10.09
第二个对象包含 -
值 1：25
值 2：Learn templates, love C++

### 分析

这个简单的程序说明了如何声明模板类 HoldsPair 来保存一对值，这些值的类型取决于模板的参数列表。第 4 行包含一个模板参数列表，定义了两个模板参数 T1 和 T2，默认类型分别为 int 和 double。访问器函数 GetFirstValue() 和 GetSecondValue() 可用于查询对象所持有的值。请注意，GetFirstValue 和 GetSecondValue 如何根据模板实例化语法进行调整，以返回适当的对象类型。你已经成功在 HoldsPair 中定义了一个模式，可以重复使用该模式为不同变量类型提供相同的逻辑。因此，模板提高了代码的可重用性。

## 模板实例化与特化

模板类是类的蓝图，因此在以某种形式被使用之前，它对编译器来说并不真正存在。也就是说，就编译器而言，你定义但未使用的模板类只是被忽略的代码。但是，你可以通过提供模板参数来实例化模板类，例如 `HoldsPair`：

```cpp
HoldsPair<int, double> pairIntDbl;
```

这里你指示编译器使用模板为你创建一个类，并为指定为模板参数的类型（本例中为 `int` 和 `double`）实例化它。因此，在模板的情况下，*实例化* 是使用一个或多个模板参数创建特定类型的行为或过程。

另一方面，可能存在需要你在使用特定类型实例化模板时显式定义模板（不同）行为的情况。在这种情况下，你会为该类型特化模板（或其行为）。模板类 `HoldsPair` 在使用类型 `int` 的模板参数实例化时的特化如下所示：

```cpp
template<> class HoldsPair<int, int>
{
    // implementation code here
};
```

不用说，特化模板的代码必须遵循模板定义。清单 14.5 是一个模板特化示例，演示了特化版本与其特化的模板可以有多么不同。

### 输入

### 清单 14.5 演示模板特化

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: template <typename T1 = int, typename T2 = double>
4: class HoldsPair
5: {
6:   private:
7:     T1 value1;
8:     T2 value2;
9:   public:
10:    HoldsPair(const T1& val1, const T2& val2) // constructor
```



```
11:     : value1(val1), value2(val2) ()
12:
13:     // Accessor functions
14:     const T1& GetFirstValue() const;
15:     const T2& GetSecondValue() const;
16: };
17:
18:     // specialization of HoldsPair for types int & int here
19:     template<> class HoldsPair<int, int>
20:     {
21:     private:
22:         int value1;
23:         int value2;
24:         string strFun;
25:     public:
26:         HoldsPair(const int& val1, const int& val2) // constructor
27:         : value1(val1), value2(val2) ()
28:
29:         const int & GetFirstValue() const
30:         {
31:             cout << "Returning integer " << value1 << endl;
32:             return value1;
33:         }
34: };
35:
36:     int main()
37:     {
38:         HoldsPair<int, int> pairInt(222, 333);
39:         pairInt.GetFirstValue();
40:
41:         return 0;
42: }
```

## 输出

Returning integer 222

## 分析

当你将清单 14.4 中类 HoldsPair 的行为与本清单中类的行为进行比较时，你会发现模板的行为显著不同。事实上，函数 GetFirstValue() 在 HoldsPair<int, int> 的模板实例化中已被修改，以同时显示该值。仔细查看第 18 至 34 行的特化代码会发现，此版本在第 24 行还声明了一个 string 成员——该成员在第 3 至 16 行的原始模板定义 HoldsPair<> 中缺失。事实上，原始模板定义甚至未提供访问器函数 getFirstValue() 和 getSecondValue() 的实现，程序仍可编译。这是因为编译器只需考虑 <int, int> 的模板实例化——而你为其提供了足够完整的特化实现。因此，此示例不仅演示了模板特化，还展示了编译器如何根据使用情况考虑甚至忽略模板代码。

## 模板类和静态成员

你已了解，模板中的代码仅在被使用时才对编译器存在，否则不存在。那么，静态成员属性在模板类中如何工作呢？你在第 9 课中了解到，将类成员声明为 static 会导致该成员在类的所有实例之间共享。模板类也是类似的情况，只不过静态成员在具有相同模板实例化的模板类的所有对象之间共享。因此，模板类中的静态成员 x 在实例化为 int 的类的所有实例中都是静态的。同样，另一个 x 实例在专门化为 double 的类的所有实例中也是静态的，与 int 的其他模板实例化无关。换句话说，你可以将其可视化为编译器在模板类中创建两个版本的静态成员变量：用于 int 模板实例化的 X int 和用于 double 模板实例化的 X double。清单 14.6 演示了这一点。

## 输入

## 清单 14.6 静态变量对模板类及其实例的影响

```
0: #include <iostream>
1: using namespace std;
2:
3: template <typename T>
4: class TestStatic
5: {
6: public:
7: static T staticVal;
8: };
9:
10: // static member initialization
11: template<typename T> T TestStatic<T>::staticVal;
12:
13: int main()
14: {
15: TestStatic<int> intInstance;
16: cout << "Setting staticVal for intInstance to 2021" << endl;
17: intInstance.staticVal = 2021;
18:
19: TestStatic<double> dbInstance;
20: cout << "Setting staticVal for dbInstance to 1011.022" << endl;
21: dbInstance.staticVal = 1011.022;
22:
23: cout << "intInstance.staticVal = " << intInstance.staticVal << endl;
24: cout << "dbInstance.staticVal = " << dbInstance.staticVal << endl;
25:
26: return 0;
27: }
```

## 输出

Setting staticVal for intInstance to 2021
Setting staticVal for dbInstance to 1011.022
intInstance.staticVal = 2021
dbInstance.staticVal = 1011.022

## 分析

在第 17 行和第 21 行，你分别为模板的 int 类型和 double 类型实例化设置了成员 staticVal。输出表明，编译器已在两个不同的静态成员中存储了两个不同的值，尽管它们都称为 staticVal。因此，编译器确保了特定类型的模板类实例化中静态变量的行为保持不变。

## 注意

> 请注意清单 14.6 第 11 行中模板类的静态成员实例化语法：
> template<typename T> T TestStatic<T>::staticVal;

## 变量模板

假设你想编写一个泛型函数来添加两个值。模板函数 Sum() 正好可以实现这一点：

```
template <typename T1, typename T2, typename T3>
void Sum(T1& result, T2 num1, T3 num2)
{
    result = num1 + num2;
    return;
}
```

这个函数很简单。但是，如果你需要编写一个能够添加任意数量值（每个值作为参数传递）的单个函数，则在定义此类函数时需要使用变量模板（也称为可变参数模板）。C++ 自 C++14 起就支持变量模板。清单 14.7 演示了在定义此类函数时使用变量模板。

## 输入

## 清单 14.7 使用可变参数模板演示可变参数的函数

```
0: #include <iostream>
1: using namespace std;
2:
3: template <typename Res, typename ValType>
4: void Sum(Res& result, ValType& val)
5: {
6:   result = result + val;
7: }
8:
9: template <typename Res, typename First, typename... Rest>
10: void Sum(Res& result, First val1, Rest... valN)
11: {
12:   result = result + val1;
13:   return Sum(result, valN...);
14: }
15:
16: int main()
17: {
18:   double dResult = 0;
19:   Sum (dResult, 3.14, 4.56, 1.1111);
20:   cout << "dResult = " << dResult << endl;
21:
22:   string strResult;
23:   Sum (strResult, "Hello ", "World");
24:   cout << "strResult = " << strResult.c_str() << endl;
25:
26:   return 0;
27: }
```

## 输出

dResult = 8.8111
strResult = Hello World

## 分析

此示例说明，你使用变量模板定义的函数 `Sum()` 不仅处理了完全不同的参数类型（如第 19 行和第 23 行所示），还处理了可变数量的参数。第 19 行调用的 `Sum()` 使用四个参数，而第 23 行调用的 `Sum()` 使用三个参数，其中一个是 `std::string`，其余两个是 `const char*`。在编译期间，编译器实际上会为适合该调用的 `Sum()` 创建相应代码，并且会递归进行，直到处理完所有参数。

## 注意

> 你可能已经注意到清单 14.7 中省略号 (...) 的用法。与模板一起使用的省略号告诉编译器，该模板类或函数可以接受任意数量的任意类型模板参数。

变量模板是 C++ 的一项强大补充，可应用于数学处理，也可用于完成某些简单任务。使用变量模板的程序员可以省去以各种重载版本实现函数的重复工作；因此，他们可以创建更短、更易于维护的代码。

## 注意

> 你可以使用运算符 `sizeof...()` 来确定传递给变量模板调用的模板参数数量。在清单 14.7 中，你可以像下面这样在类似 `sum()` 的函数内部使用此运算符：

```
int arrNums[sizeof...(Rest)];
// length of array evaluated using sizeof...() at compile time
```

> 不要将 `sizeof...()` 与 `sizeof(Type)` 混淆。后者返回类型的大小，而前者返回发送给可变参数模板的模板参数数量。

变量模板的支持还带来了对元组的标准支持。`std::tuple` 是一个实现元组的类模板。它可以使用可变数量的成员元素和类型进行实例化。这些元素可以使用标准库函数 `std::get` 单独访问。清单 14.8 演示了 `std::tuple` 的实例化和用法。

## 输入

## 清单 14.8 实例化和使用 `std::tuple`

```
0: #include <iostream>
1: #include <tuple>
2: #include <string>
3: using namespace std;
4:
5: template <typename tupleType>
6: void DisplayTupleInfo(tupleType& tup)
```





7: {
8:     const int numMembers = tuple_size<tupleType>::value;
9:     cout << "Num elements in tuple: " << numMembers << endl;
10:     cout << "Last element value: " << get<numMembers - 1>(tup) << endl;
11: }
12:
13: int main()
14: {
15:     tuple<int, char, string> tup1(make_tuple(101, 's', "Hello Tuple!"));
16:     DisplayTupleInfo(tup1);
17:
18:     auto tup2(make_tuple(3.14, false));
19:     DisplayTupleInfo(tup2);
20:
21:     auto concatTup(tuple_cat(tup2, tup1)); // contains tup2, tup1 members
22:     DisplayTupleInfo(concatTup);
23:
24:     double pi;
25:     string sentence;
26:     tie(pi, ignore, ignore, ignore, sentence) = concatTup;
27:     cout << "Unpacked! PI: " << pi << " and \"" << sentence << "\"" << endl;
28:     return 0;
29: }
30: 

### 输出

Num elements in tuple: 3
Last element value: Hello Tuple!
Num elements in tuple: 2
Last element value: 0
Num elements in tuple: 5
Last element value: Hello Tuple!
Unpacked! PI: 3.14 and "Hello Tuple!"

### 分析

首先，如果清单14.8中的代码让你感到不知所措，请不要担心！元组用于在需要时保存不同类型的元素集合。本示例使用 `std::tuple` 类来实例化包含不同数量和类型元素的不同元组。第15、18和21行包含三个不同的 `std::tuple` 实例化。`tup1` 包含三个成员：一个 `int`、一个 `char` 和一个 `std::string`。`tup2` 包含一个 `double` 和一个 `bool`，并通过关键字 `auto` 使用编译器的自动类型推导功能。`tup3` 实际上是一个包含五个成员的元组：`double`、`bool`、`int`、`char` 和 `string` — 这是使用模板函数 `std::tuple_cat` 进行连接的结果。

第5至11行中的模板函数 `DisplayTupleInfo()` 演示了 `tuple_size` 的用法，它可在编译期间解析为特定 `std::tuple` 实例化所包含的元素数量。第10行中的 `std::get` 是使用基于零的索引访问元组中存储的单个值的机制。最后，第26行中的 `std::tie` 演示了如何将元组的内容解包或复制到单个对象中。你使用 `std::ignore` 来指示 `tie` 忽略应用程序不感兴趣的元组成员。

## 使用 static_assert 执行编译时检查

`static_assert` 是在 C++11 中引入的，如果提供的条件未满足，则会阻止编译。`static_assert` 是一种编译时断言，可以在开发环境（或控制台）上显示自定义消息：

```
static_assert(expression being validated, "Error message when check fails");
```

此功能与模板类配合使用非常有用。例如，你可能希望确保模板类只能针对整数类型进行实例化。你可以按如下方式使用 `static_assert()`：

```
static_assert(std::is_integral<T>::value, "Only integers please!");
```

由 C++11 引入的、定义在头文件 `<type_traits>` 中的 `is_integral<>` 用于检查提供的模板参数是否为整数类型。

清单14.9 展示了一个使用 `static_assert` 的模板类，该类允许针对整数类型进行编译，并阻止其余类型。

### 输入

### 清单14.9 当针对非整数类型实例化时会使用 `static_assert` 进行阻止的模板类

```
0: #include <type_traits>
1:
2: template <typename T>
3: class OnlyInt
4: {
5: public:
6:   OnlyInt()
7:   {
8:     static_assert(std::is_integral<T>::value, "Only integers please!");
9:   }
10: };
11:
12: int main()
13: {
14: OnlyInt<int> test1; // OK!
15: // OnlyInt<double> test2; // Error!
16:
17: return 0;
18: }
```

### 输出

此代码不产生任何输出。

### 分析

本示例演示了如何在第8行中编程的 `static_assert` 确保模板类 `OnlyInt<T>` 不能针对 `double` 进行实例化，当你取消第15行的注释时。第15行所示的模板实例化违背了该类的预期用途。因此编译失败，并提供原因：

> Only integers please!

### 提示

C++20 引入了概念（concepts），你可以使用它来定义规则，以将模板的实例化限制为某些允许的类型。编译器会验证这些规则的满足情况，并在模板使用不允许的参数类型时提供更简单的错误消息。

概念在课程29“C++20 Concepts, Ranges, Views, and Adaptors”中进行讲解。

## 在实际 C++ 编程中使用模板

模板的一个重要且强大的应用是在 STL 中，STL 是一组包含通用实用程序类和算法的模板类和函数的集合。这些 STL 模板类使你能够实现动态数组、列表和键/值对容器，而像 `std::sort` 这样的算法则作用于这些容器并处理它们包含的数据。

你之前获得的模板语法知识将大大帮助你使用本书后续课程中将更详细介绍的 STL 容器和函数。反过来，更好地理解 STL 容器和算法将帮助你编写使用 STL 经过测试且可靠的实现的高效 C++ 应用程序，并帮助你避免花费时间在样板细节上。

| 应做 | 不应做 |
| :--- | :--- |
| 应使用模板来实现通用概念。<br>应选择模板而非宏。 | 不要忘记在编程模板函数和类时使用 const 正确性原则。<br>不要忘记模板类中包含的静态成员对于类的每个类型特例化都是静态的。 |

## 总结

在本课中，你了解了更多关于使用预处理器的细节。每次运行编译器时，预处理器都会先运行并翻译诸如 `#define` 之类的指令。

预处理器执行文本替换，尽管使用宏时，替换可能会有些复杂。宏函数提供基于在编译时传递给宏的参数的复杂文本替换。在宏中为每个参数加上括号以确保发生正确的替换非常重要。

模板帮助你编写可重用的代码，为开发人员提供一种可用于各种数据类型的模式。它们还作为宏的类型安全替代方案。凭借本课中获得的模板知识，你现在已准备好学习使用 STL。

## 问答

**Q. 为什么我应该在头文件中使用包含保护？**

**A.** 使用 `#ifndef`、`#define` 和 `#endif` 的包含保护可以保护头文件免受多次或递归包含错误，在某些情况下甚至可以加快编译速度。

**Q. 如果所讨论的功能可以同时用宏函数和模板实现，我何时应该优先使用宏函数？**

**A.** 理想情况下，你应该始终优先使用模板，因为它们允许同时也是类型安全的通用实现。宏不允许类型安全的实现，最好避免使用。

**Q. 调用模板函数时，我需要指定模板参数吗？**

**A.** 通常不需要，因为编译器可以根据函数调用中使用的参数为你推断。

**Q. 对于给定的模板类，存在多少个静态变量的实例？**

**A.** 这完全取决于模板类已针对其进行实例化的类型数量。因此，如果你的类已针对 `int`、`string` 和自定义类型 `X` 进行实例化，你可以期望有三个静态变量实例可用——每个模板实例化一个。

## 研习

研习提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你获得使用所学知识的经验。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保你理解答案。

## 测验

- 1. 什么是包含保护？
- 2. 考虑以下宏：
  - `#define SPLIT(x) x / 5`
  - 如果用 `20` 调用它，结果是什么？
- 3. 如果问题 2 中的 `SPLIT` 宏用 `10+10` 调用，结果是什么？
- 4. 你将如何修改问题 2 中的 `SPLIT` 宏以避免错误结果？

## 练习

- 1. 编写一个乘以两个数的宏。
- 2. 编写测验问题 2 中宏的模板版本。
- 3. 实现一个用于 `swap` 的模板函数，用于交换两个变量。
- 4. **BUG BUSTERS：** 你将如何改进以下宏，该宏计算输入值的四分之一？
  - `#define QUARTER(x) (x / 4)`
- 5. 编写一个简单的模板类，用于保存两个数组，其类型通过类的模板参数列表定义。数组的大小应为 10，模板类应具有允许操作数组元素的访问器函数。
- 6. 编写一个模板函数 `Display()`，它可以用不同数量和类型的参数调用，并显示每个参数。





# 第三部分：学习标准模板库 (STL)

## 第 15 课：标准模板库简介

简单来说，标准模板库 (STL) 是一组模板类和函数，为程序员提供

- 用于存储信息的容器
- 用于访问存储信息的迭代器
- 由在容器上使用迭代器的实用函数组成的算法

在本课中，您将了解 STL 的这三大支柱的概览，它们将在即将到来的课程中详细说明。

### STL 容器

容器是用于存储数据的 STL 类。STL 提供两种容器类：

- 顺序容器
- 关联容器

除此之外，STL 还提供称为容器适配器的类，它们是功能缩减的容器变体，用于支持特定目的。

### 顺序容器

顾名思义，顺序容器是以顺序方式保存数据的容器；数组和列表是顺序容器的示例。顺序容器的特点是插入速度快，但在查找操作上相对较慢。

以下是 STL 顺序容器：

- **std::vector**: 类似于动态数组并在末尾增长。可以将 vector 视为一个书架，您可以在一端添加或移除书籍。
- **std::deque**: 类似于 `std::vector`，但允许在开头插入或删除新元素。
- **std::list**: 类似于双向链表。可以将其视为一条链，其中元素是链中的一个环节。您可以在任何位置添加或删除环节（即元素）。
- **std::forward_list**: 类似于 `std::list`，但它是元素的单向链表，只允许向一个方向进行迭代。

STL vector 类类似于数组，允许对元素进行随机访问；也就是说，给定元素的位置（索引），您可以使用下标运算符 ([]) 直接访问或操作 vector 中的元素。此外，vector 是动态数组，因此可以根据应用程序的运行时要求自行调整大小。为了保持在给定位置时能够随机访问数组中元素的属性，大多数 vector 实现都将所有元素保存在连续位置。因此，如果 vector 需要调整自身大小，通常会降低应用程序的性能，具体取决于它包含的对象类型。第 4 课“管理数组和字符串”在清单 4.4 中简要介绍了 vector。本容器在第 17 课“STL 动态数组类”中进行了广泛讨论。

您可以将 STL list 视为 STL 对常规链表的实现。虽然 list 中的元素不能像 vector 中的元素那样随机访问，但 list 可以将元素组织在内存的非连续部分中。因此，std::list 不会受到 vector 在需要重新分配其内部数组时适用的性能问题的影响。STL list 类在第 18 课“STL list 和 forward list”中进行了广泛讨论。

### 关联容器

关联容器是按排序顺序存储元素的容器——很像字典。这导致插入时间较慢，但在搜索方面具有显著优势。

STL 提供的关联容器有

- `std::set`: 在插入时存储唯一值并排序，在具有对数复杂度的容器中。
- `std::unordered_set`: 在插入时存储唯一值并排序，在具有近似常数时间复杂度的容器中。
- `std::map`: 按唯一键排序存储键/值对，在具有对数复杂度的容器中。
- `std::unordered_map`: 按唯一键排序存储键/值对，在具有近似常数时间复杂度的容器中。
- `std::multiset`: 类似于 `set`，还支持存储多个具有相同值的项目；也就是说，值不需要是唯一的。
- `std::unordered_multiset`: 类似于 `unordered_set`，还支持存储多个具有相同值的项目；也就是说，值不需要是唯一的。具有常数时间复杂度。
- `std::multimap`: 类似于 `map`，还支持存储键不需要唯一的键/值对。
- `std::unordered_multimap`: 类似于 `unordered_map`，还支持存储键不需要唯一的键/值对。具有常数时间复杂度。

### 注意

> 在这种情况下，复杂度是指容器相对于其包含的元素数量的性能。因此，当我们谈论常数时间复杂度（如 std::unordered_map）时，我们的意思是容器的性能与其包含的元素数量无关。这样的容器处理一千个元素所需的时间与处理一百万个元素所需的时间相同。

与 `std::map` 的对数复杂度表示，性能与容器中包含的元素数量的对数成正比。这样的容器处理一百万个元素所需的时间是处理一千个元素的两倍。

线性复杂度表示性能与元素数量成正比。这样的容器处理一百万个元素的速度比处理一千个元素慢一千倍。

对于给定容器，不同操作的复杂度可能不同。例如，元素插入复杂度可能是常数，而搜索复杂度是线性。因此，了解容器的性能以及它将用于的功能，是选择合适容器的关键。

STL 容器的排序条件可以通过编程谓词函数进行自定义。

### 提示

某些 STL 实现还提供关联容器，如 `hash_set`、`hash_multiset`、`hash_map` 和 `hash_multimap`。这些类似于 C++ 标准支持的 `unordered_*` 容器。在某些场景中，`hash_*` 和 `unordered_*` 变体在搜索方面可能更出色，因为它们提供常数时间操作（与容器中的元素数量无关）。通常，这些容器还提供与其标准对应物提供的公共方法相同的方法，因此同样易于使用。

使用标准兼容的变体将生成更易于跨平台和编译器移植的代码，因此应优先使用。标准兼容容器的性能对数降低可能不会显著影响应用程序，这也是可能的。

### 容器适配器

容器适配器是功能有限且旨在满足特定目的的顺序容器和关联容器的变体。主要适配器类有

- `std::stack`: 按 LIFO（后进先出）顺序存储元素，允许在顶部插入（压入）和删除（弹出）元素。
- `std::queue`: 按 FIFO（先进先出）顺序存储元素，允许按插入顺序删除元素。
- `std::priority_queue`: 按排序顺序存储元素，使得值最高的元素始终位于队列首位。

这些容器在第 24 课“自适应容器：栈和队列”中进行了详细讨论。

### STL 迭代器

迭代器的最简单示例是指针。给定指向数组中第一个元素的指针，您可以递增它并指向下一个元素，或者在许多情况下，操作该位置的元素。

迭代器也是模板类。可以将它们视为指针的泛化。这些模板类为程序员提供了一个句柄，用于处理 STL 容器中的元素并对其执行操作。STL 提供了一些称为算法的操作，以模板函数的形式存在。因此，迭代器构成了算法与其作用的容器之间的连接桥梁。

STL 提供的迭代器大致可分为以下类别：

- 输入迭代器：这是一个可以解引用以引用对象的迭代器。该对象可以是集合中的元素，例如。最严格类型的输入迭代器保证只读访问。
- 输出迭代器：这是一个允许程序员更改集合内容的迭代器。最严格类型的输出迭代器保证只写访问。

上述基本迭代器类型进一步细化为以下类别：

- 正向迭代器：这个迭代器是输入和输出迭代器的细化，允许输入和输出。正向迭代器可以是常量的，允许对迭代器指向的对象进行只读访问，否则允许读写操作，使其可变。正向迭代器通常用于单向链表。
- 双向迭代器：这个迭代器是正向迭代器的细化，因为它还可以递减以向后移动。双向迭代器通常用于双向链表。
- 随机访问迭代器：一般来说，这个迭代器是双向迭代器的细化，允许添加和减去偏移量，或者允许将一个迭代器减去另一个迭代器，以找到集合中两个对象之间的相对分离或距离。随机迭代器通常用于数组。

### 注意

> 在实现级别，细化可以被视为继承或特化。

### STL 算法





查找、排序、反转等是标准编程需求，不应由每个应用程序自行实现。这正是STL以STL算法形式提供这些函数的原因，这些算法使用迭代器与容器配合良好，帮助程序员处理一些最常见的需求。

一些最常用的STL算法如下：

- **std::find**: 帮助在集合中查找值。
- **std::find_if**: 帮助使用程序员提供的谓词在集合中查找值。
- **std::reverse**: 反转集合。
- **std::remove_if**: 帮助使用程序员提供的谓词从集合中移除项目。
- **std::transform**: 帮助将程序员提供的转换函数应用于容器中的元素。

这些算法是`std`命名空间中的模板函数，需要包含标准头文件`<algorithm>`。

## 使用迭代器在容器和算法之间进行交互

让我们通过一个示例来考察迭代器如何无缝连接容器和STL算法。清单15.1所示的程序使用STL顺序容器`std::vector`（类似于动态数组）来存储一些整数，然后使用算法`std::find`在集合中查找其中一个。请注意，迭代器构成了连接容器和算法的桥梁。不要担心语法或功能的复杂性。诸如`std::vector`之类的容器和诸如`std::find`之类的算法分别在第17课“STL动态数组类”和第23课“STL算法”中详细讨论。如果您觉得这部分复杂，可以暂时跳过本节，在阅读完那些课程后再回来查看。

## 清单15.1 在向量中查找元素及其位置

```
1: #include <iostream>
2: #include <vector>
3: #include <algorithm>
4: using namespace std;
5:
6: int main ()
7: {
8:   // A dynamic array of integers
9:   vector<int> intArray;
10:
// Insert sample integers into the array
intArray.push_back(50);
intArray.push_back(2991);
intArray.push_back(23);
intArray.push_back(9999);

cout << "The contents of the vector are: " << endl;

// Walk the vector and read values using an iterator
vector<int>::iterator arrIterator = intArray.begin();
while (arrIterator != intArray.end())
{
    // Write the value to the screen
    cout << *arrIterator << endl;

    // Increment the iterator to access the next element
    ++arrIterator;
}

// Find an element (say 2991) using the 'find' algorithm
vector<int>::iterator elFound = find(intArray.begin(),
                                     intArray.end(), 2991);

// Check if value was found
if (elFound != intArray.end())
{
    // Determine position of element using std::distance
    int elPos = distance(intArray.begin(), elFound);
    cout << "Value " << *elFound;
    cout << " found in the vector at position: " << elPos << endl;
}

return 0;
}
```

## 输出

向量的内容为：
50
2991
23
9999
值2991在向量中的位置为：1

## 分析

清单15.1说明了在遍历`vector`时使用迭代器，以及将诸如`find()`之类的算法连接到包含算法要操作的数据的容器（如`vector`）的接口。迭代器对象`arrIterator`在第20行声明，并使用成员函数`begin()`的返回值初始化为容器（即`vector`）的开头。第22至29行演示了如何在循环中使用此迭代器来定位和显示`vector`中包含的元素，其方式与显示静态数组的内容非常相似。迭代器的用法在所有STL容器中都是一致的。它们都具有指向第一个元素的函数`begin()`，以及指向容器最后一个元素之后末尾的函数`end()`。这也解释了为什么第22行中的while循环在`end()`之前的元素处停止，而不是在`end()`处停止。第32行演示了如何使用`find`在`vector`中定位值。`find`操作的结果也是一个迭代器，`find`的成功与否通过将迭代器与容器末尾进行比较来测试，如第36行所示。如果找到元素，可以通过解引用该迭代器来显示它（很像解引用指针一样）。算法`distance`用于计算找到的元素的偏移位置。

如果您在清单15.1中盲目地将所有`vector`实例替换为`deque`，您的代码仍然可以编译并完美工作。如您所见，迭代器使得使用算法和容器变得非常容易。

## 使用auto关键字让编译器定义类型

清单15.1显示了许多迭代器声明。它们类似于以下内容：

```
20: vector<int>::iterator arrIterator = intArray.begin();
```

这种迭代器类型定义可能看起来令人生畏，但您可以将此行简化为以下内容：

```
20: auto arrIterator = intArray.begin(); // compiler detects type
```

请注意，定义为`auto`类型的变量需要初始化（以便编译器可以检测类型，具体取决于变量初始化所用值的类型）。

## 选择合适的容器

显然，应用程序可能有可以使用许多STL容器实现的需求。需要做出选择，这个选择很重要，因为糟糕的选择可能导致性能问题和可扩展性瓶颈。因此，在选择容器之前，评估容器的优缺点很重要。有关更多详细信息，请参见表15.1。

表15.1 STL容器类的属性

| 容器 | 优点 | 缺点 |
| :--- | :--- | :--- |
| `std::vector` | 尾部插入速度快（常数时间）。 | 调整大小可能导致性能损失。 |
| | 类似数组的访问。 | 搜索时间与容器中的元素数量成正比。 |
| | | 仅在尾部插入。 |
| `std::deque` | 具有`vector`的所有优点，还提供在容器开头常数时间插入。 | `vector`在性能和搜索方面的缺点也适用于`deque`。 |
| | | 与`vector`不同，`deque`按规范不需要提供`reserve()`函数，该函数允许程序员预留要使用的内存空间——这是一个防止频繁调整大小以提高性能的功能。 |
| `std::list` | 在列表的前部、中部或尾部常数时间插入。 | 无法像数组一样根据索引随机访问元素。 |
| | 从`list`中删除元素是常数时间操作，无论元素位置如何。 | 访问元素可能比`vector`慢，因为元素不存储在相邻的内存位置。 |
| | 插入或删除元素不会使指向`list`中其他元素的迭代器失效。 | 搜索时间与容器中的元素数量成正比。 |
| `std::forward_list` | 单向链表类，仅允许单向迭代。 | 仅允许通过`push_front()`在列表前部插入。 |

## 关联容器

| 容器 | 优点 | 缺点 |
| :--- | :--- | :--- |
| `std::set` | 搜索时间与容器中的元素数量不成正比，而是与其对数成正比，因此通常比顺序容器快得多。 | 元素插入比顺序容器慢，因为元素在插入时会被排序。 |
| `std::unordered_set` | 此类容器中的搜索、插入和删除几乎与容器中的元素数量无关。 | 由于元素是弱序的，您无法依赖它们在容器中的相对位置。 |
| `std::multiset` | 当集合需要包含非唯一值时，应使用此容器。 | 插入可能比顺序容器慢，因为元素（对）在插入时会被排序。 |





| 容器 | 描述 | 备注 |
|---|---|---|
| `std::unordered_multiset` | 当您需要包含非唯一值时，应优先选用此容器而非 `unordered set`。 | 元素是弱序的，因此您不能依赖它们在容器中的相对位置。 |
| | 性能与 `unordered set` 相似，即搜索、插入和删除元素的平均时间为常数时间，与容器大小无关。 | |
| `std::map` | 键/值对容器，其搜索性能与容器中元素数量的对数成正比，因此通常比顺序容器快得多。 | 元素（对）在插入时排序，因此插入速度将慢于存储对的顺序容器。 |
| `std::unordered_map`<br>`red map` | 提供近似常数时间的搜索、插入和元素删除的优势，与容器大小无关。 | 元素是弱序的，因此不适用于顺序重要的情况。 |
| `std::multimap` | 当要求选择一个能够容纳非唯一键的键/值对容器时，应优先选用此容器而非 `std::map`。 | 插入元素的速度将慢于其顺序等价物，因为元素在插入时会被排序。 |
| `std::unordered_multimap`<br>`red multimap` | 当您需要一个键可以非唯一的键/值对容器时，应优先选用此容器而非 `std::multimap`。 | 这是一个弱序容器，因此当您需要依赖元素的相对顺序时，不能使用它。 |
| | 允许以常数平均时间进行元素插入、搜索和删除，与容器大小无关。 | |

## STL 字符串类

STL 提供了一个专门用于字符串操作的模板类。`std::basic_string<T>` 在其两个模板特例化中被广泛使用：

- `std::string`：`std::basic_string` 的基于 char 的特例化，用于操作简单字符串。
- `std::wstring`：`std::basic_string` 的基于 wchar_t 的特例化，用于操作宽字符串，通常用于存储支持不同语言符号的 Unicode 字符。

此实用类在第 16 课“STL 字符串类”中进行了广泛讨论，您将看到它如何使字符串的操作和处理变得非常简单。

### 摘要

在本课中，您了解了 STL 容器、迭代器和算法所基于的概念。您初步了解了 basic string<T>，它将在即将到来的课程中详细讨论。容器、迭代器和算法是 STL 中一些最重要的概念，彻底理解它们将帮助您在应用程序中高效使用 STL。第 17 课至第 25 课将更详细地解释这些概念的实现及其应用。

### 问答

Q. 我需要使用一个数组。我不知道它需要包含多少个元素。我应该使用哪个 STL 容器？
A. `std::vector` 或 `std::deque` 非常适合此要求。两者都管理内存，并可以根据应用程序不断增长的要求动态调整自身规模。

Q. 我的应用程序有一个涉及频繁搜索的要求。我应该选择哪种容器？
A. 如 `std::map` 或 `std::set` 及其无序变体等关联容器最适合涉及频繁搜索的要求。

Q. 我需要存储键/值对以进行快速查找。但是，用例可能会导致多个非唯一键。我应该选择哪个容器？
A. 类型为 `std::multimap` 的关联容器适合此要求。`multimap` 可以容纳非唯一键/值对，并可以提供关联容器特有的快速查找。

Q. 应用程序需要跨平台和编译器进行移植。有一个基于键的快速查找容器的要求。我应该使用 `std::map` 还是 `std::hash_map`？
A. 可移植性是一个重要约束，使用符合标准的容器是必要的。`hash_map` 不是 C++ 标准的一部分，因此可能不支持与您的应用程序相关的所有平台。请改用 `std::unordered_map`。

## 研讨会

研讨会包含测验问题，以帮助巩固您对所涵盖材料的理解。在查看附录 E 中的答案之前，请尝试回答测验问题，并在进入下一课之前确保您理解答案。

### 测验

- 1. 如果您需要一个能够容纳对象数组且允许在顶部和底部进行插入的容器，您会选择哪个？
- 2. 您需要存储元素以进行快速查找。您会选择哪个容器？
- 3. 您需要在 `std::set` 中存储元素，但仍需要根据不一定是元素值的条件来更改存储和查找条件。这是可能的吗？
- 4. STL 中用于将算法连接到容器的特性是什么？
- 5. 在需要移植到不同平台并使用不同 C++ 编译器构建的应用程序中，您会选择使用 `hash_set` 容器吗？

## 第 16 课。STL 字符串类

标准模板库（STL）提供了一个有助于字符串操作和处理的容器类。`std::string` 类不仅可以动态调整自身大小以满足应用程序的要求，还提供有用的函数（即有助于操作字符串并使用字符串的方法）。因此，它帮助程序员在应用程序中使用标准、可移植且经过测试的功能，并专注于开发对其应用程序至关重要的功能。

在本课中，您将学习

- 为什么需要字符串操作类
- 如何使用 STL `string` 类
- STL 如何帮助您轻松地连接、追加、查找并执行其他字符串操作
- 如何使用基于模板的 STL `string` 类实现
- `operator >>`，自 C++14 起 STL `string` 类即支持该运算符

### 字符串操作类的必要性

在 C++ 中，字符串是一个字符数组。在第 4 课“管理数组和字符串”中，一个简单的字符数组定义如下：

```
char sayHello[] = {'H','e','l','l','o',' ','W','o','r','l','d','','\0'};
```

`sayHello` 是固定（即静态）长度的字符数组（也称为字符串）的声明。如您所见，此缓冲区可以容纳长度有限的字符串；如果您尝试在其中存储更多字符，它很快就会溢出。无法调整此静态分配数组的大小。为了克服这一限制，C++ 提供了数据的动态分配。因此，字符串数组的更动态表示是

```
char* dynamicStr = new char[arrayLen];
```

`dynamicStr` 是一个动态分配的字符数组，可以实例化为存储在值 `arrayLen` 中的长度，该长度可以在运行时确定，因此可以分配以容纳可变长度的数据。但是，如果您想在运行时更改数组的长度，首先必须释放已分配的内存，然后重新分配以容纳所需的数据。

如果这些 `char*` 字符串用作类的成员属性，事情就会变得复杂。当此类的一个对象被赋值给另一个对象时，需要有正确编程的赋值运算符和拷贝构造函数。如果没有这些，那么类的两个对象可能包含指针的副本，本质上指向内存中的同一个 `char` 缓冲区。销毁一个对象并释放缓冲区，可能会导致另一个对象包含的指针失效。这将导致应用程序故障。

字符串类为您解决了这些问题。STL 字符串类 `std::string`（建模字符字符串）和 `std::wstring`（建模宽字符字符串）可通过以下方式为您提供帮助：

- 减少字符串创建和操作的工作量
- 通过内部管理内存分配细节来提高正在编程的应用程序的稳定性
- 具有拷贝构造函数和赋值运算符，可自动确保成员字符串被正确复制
- 提供有助于截断、查找和擦除的有用实用函数
- 提供有助于比较的运算符
- 让您专注于应用程序的主要要求，而不是字符串操作细节

> **注意**
>
> `std::string` 和 `std::wstring` 实际上都是同一类的模板特例化——即分别针对类型 `char` 和 `wchar_t` 的 `std::basic_string<>`。当您学会如何使用其中一个时，可以在另一个上使用相同的方法和运算符。

您很快将学习 STL 字符串类提供的一些有用辅助函数，以 `std::string` 为例。

### 使用 STL 字符串类

最常用的字符串函数是

- 复制
- 连接
- 查找字符和子字符串
- 截断
- 字符串反转和大小写转换，这些是使用标准库提供的算法实现的

> **提示**
>
> 要使用类 `std::string`，请包含头文件：
>
> ```cpp
> #include <string>
> ```



## 实例化 STL string 类并制作副本

`string` 类具有许多重载构造函数，因此可以以多种不同的方式实例化和初始化。例如，您可以简单地将常量字符串字面量初始化或赋值给常规 `STL std::string` 对象：

```
const char* constCStyleString = "Hello String";
std::string strFromConst(constCStyleString);
```

或

```
std::string strFromConst = constCStyleString;
```

前面的内容类似于

```
std::string str2("Hello String!");
```

显然，实例化字符串对象并将其初始化为某个值不需要提供字符串长度或内存分配细节；STL string 类的构造函数会自动提供这些信息。

同样，可以使用一个 `string` 对象来初始化另一个：

```
std::string str2Copy(str2);
```

您还可以指示 `string` 的构造函数仅接受提供的输入字符串的前 `n` 个字符：

```
// Initialize a string to the first 5 characters of another
std::string strPartialCopy(constCStyleString, 5);
```

您还可以初始化字符串以包含特定数量的特定字符实例。

```
// Initialize a string object to contain 10 'a's
std::string strRepeatChars(10, 'a');
```

清单 16.1 说明了一些常用的 `std::string` 实例化和字符串复制技术。

### 输入

### 清单 16.1 STL 字符串实例化和复制技术

```
0: #include <string>
1: #include <iostream>
2:
3: int main ()
4: {
5: using namespace std;
6: const char* constCStyleString = "Hello String!";
7: cout << "Constant string is: " << constCStyleString << endl;
8:
9: std::string strFromConst(constCStyleString); // constructor
10: cout << "strFromConst is: " << strFromConst << endl;
11:
12: std::string str2("Hello String!");
13: std::string str2Copy(str2);
14: cout << "str2Copy is: " << str2Copy << endl;
15:
16: // Initialize a string to the first 5 characters of another
17: std::string strPartialCopy(constCStyleString, 5);
18: cout << "strPartialCopy is: " << strPartialCopy << endl;
19:
20: // Initialize a string object to contain 10 'a's
21: std::string strRepeatChars(10, 'a');
22: cout << "strRepeatChars is: " << strRepeatChars << endl;
23:
24: return 0;
25: }
```

### 输出

Constant string is: Hello String!
strFromConst is: Hello String!
str2Copy is: Hello String!
strPartialCopy is: Hello
strRepeatChars is: aaaaaaaaa

### 分析

此代码示例说明了如何实例化 STL `string` 对象并将其初始化为另一个字符串，创建部分副本或将您的 STL `string` 对象初始化为一组重复字符。`constCStyleString` 是一个 C 风格字符串，包含示例值，在第 6 行初始化。第 9 行显示了使用构造函数创建副本有多么容易。第 12 行将另一个常量字符串复制到 `std::string` 对象 `str2` 中，第 13 行演示了 `std::string` 具有另一个重载构造函数，允许您复制 `std::string` 对象以获取 `str2Copy`。第 17 行演示了如何实现部分副本，第 21 行显示了如何实例化和初始化 `std::string` 以包含相同字符的重复出现。此代码示例简要演示了 `std::string` 及其众多复制构造函数如何使程序员轻松创建字符串、复制它们并显示它们。

### 注意

如果要将一个 C 风格字符串复制到另一个，则清单 16.1 中第 9 行的等效代码如下：

```
const char* constCStyleString = "Hello World!";

// To create a copy, first allocate memory for one...
char* copy = new char[strlen(constCStyleString) + 1];
strcpy(copy, constCStyleString); // The copy step

// deallocate memory after using copy
delete[] copy;
```

如您所见，结果是更多的代码行和更高的引入错误的概率；此外，您还需要担心内存管理和释放。STL string 会为您完成所有这些工作——甚至更多！您根本不需要使用 C 风格字符串。

## 访问 std::string 的字符内容

STL string 类的字符内容可以通过迭代器或使用下标运算符 ([]) 的类似数组的语法（其中提供偏移量）来访问。可以通过成员函数 c_str() 获取字符串的 C 风格表示。请参见清单 16.2。

### 输入

### 清单 16.2 访问 STL string 字符元素的两种方式：operator[] 和迭代器

```
0: #include <string>
1: #include <iostream>
2:
3: int main()
4: {
5:     using namespace std;
6:
7:     string stlString("Hello String"); // sample
8:
9:     // Access the contents of the string using array syntax
10:    cout << "Display elements in string using array-syntax: " << endl;
11:    for(size_t charCounter = 0;
12:        charCounter < stlString.length();
13:        ++charCounter)
14:    {
15:        cout << "Character[" << charCounter << "] is: ";
16:        cout << stlString[charCounter] << endl;
17:    }
18:    cout << endl;
19:     // Access the contents of a string using iterators
20:     cout << "Display elements in string using iterators: " << endl;
21:     int charOffset = 0;
22:
23:     for(auto charLocator = stlString.cbegin(); 
24:          charLocator != stlString.cend(); 
25:          ++charLocator)
26:     {
27:         cout << "Character [" << charOffset++ << "] is: ";
28:         cout << *charLocator << endl;
29:     }
30:     cout << endl;
31:
32:     // Access contents as a const char*
33:     cout << "The char* representation of the string is: ";
34:     cout << stlString.c_str() << endl;
35:
36:     return 0;
37: }
```

### 输出

Display elements in string using array-syntax:
Character[0] is: H
Character[1] is: e
Character[2] is: l
Character[3] is: l
Character[4] is: o
Character[5] is: 
Character[6] is: S
Character[7] is: t
Character[8] is: r
Character[9] is: i
Character[10] is: n
Character[11] is: g

Display elements in string using iterators:
Character[0] is: H
Character[1] is: e
Character[2] is: l
Character[3] is: l
Character[4] is: o
Character[5] is: 
Character[6] is: S
Character[7] is: t
Character[8] is: r
Character[9] is: i
Character[10] is: n
Character[11] is: g

The char* representation of the string is: Hello String

### 分析

此代码显示了访问字符串内容的多种方式。迭代器很重要，因为字符串的许多成员函数以迭代器形式返回结果。第 11 行至第 17 行通过下标运算符 ([]) 使用类似数组的语义显示字符串中的字符，该运算符由 std::string 类实现。请注意，使用此运算符时，您需要提供偏移量，如第 16 行所示。因此，重要的是不要越过字符串的边界；也就是说，您不会读取超出字符串长度的偏移量处的字符。第 24 行至第 30 行也逐个字符打印字符串的内容——但使用迭代器。

### 提示

清单 16.2 巧妙地通过使用关键字 auto 避免了第 24 行中繁琐的迭代器声明，从而告诉编译器使用 std::string::cbegin() 的返回值来确定迭代器 charLocator 的类型。如果您要显式编程类型，则同一行将显示为：

```
25: for(string::const_iterator charLocator = stlString.cbegin();
26:      charLocator != stlString.cend();
27:      ++charLocator)
28: {
29:     cout << "Character[" << charOffset++ << "] is: ";
30:     cout << *charLocator << endl;
31: }
```

## 将一个字符串连接到另一个字符串

字符串连接可以通过使用 += 运算符或 append() 成员函数来实现：

```
string sampleStr1("Hello");
string sampleStr2(" String! ");
sampleStr1 += sampleStr2; // use std::string::operator+=
// alternatively use std::string::append()
```




sampleStr1.append(sampleStr2); // (overloaded for char* too)

清单 16.3 演示了这两个变体的用法。

### 输入

### 清单 16.3 使用加法赋值运算符（+=）或 append() 连接字符串

```
#include <string>
#include <iostream>

int main()
{
    using namespace std;

    string sampleStr1("Hello");
    string sampleStr2( " String!");

    // Concatenate
    sampleStr1 += sampleStr2;
    cout << sampleStr1 << endl << endl;

    string sampleStr3(" Fun is not needing to use pointers!");
    sampleStr1.append(sampleStr3);
    cout << sampleStr1 << endl << endl;

    const char* constCStyleString = " You however still can!";
    sampleStr1.append(constCStyleString);
    cout << sampleStr1 << endl;

    return 0;
}
```

### 输出

Hello String!

Hello String! Fun is not needing to use pointers!

Hello String! Fun is not needing to use pointers! You however still can!

### 分析

第 11、15 和 19 行展示了向 STL 字符串连接内容的不同方法。注意第 11 行使用 += 运算符从另一个字符串对象追加内容。第 15 行和第 19 行演示了 `string::append()` 函数的重载变体，其中第 19 行连接了一个 C 风格字符串。

## 在字符串中查找字符或子字符串

STL `string` 类提供了几个重载版本的 `find()` 成员函数，用于在给定的 `string` 对象中查找字符或子字符串：

```
// Find substring "day" in sampleStr, starting at position 0
size_t charPos = sampleStr.find("day", 0);
```

```
// Check if the substring was found, compare against string::npos
```

```
if(charPos != string::npos)
cout << "First instance of \"day\" was found at position " << charPos;
else
cout << "Substring not found." << endl;
```

### 清单 16.4 使用 `string::find()` 定位子字符串或 `char`

```
#include <string>
#include <iostream>

int main()
{
    using namespace std;

    string sampleStr("Good day String! Today is beautiful!");
    cout << "Sample string is: " << endl << sampleStr << endl << endl;

    // Find substring "day" - find() returns position
    size_t charPos = sampleStr.find("day", 0);
    // Check if the substring was found...
    if(charPos != string::npos)
        cout << "First instance \"day\" at pos. " << charPos << endl;
    else
        cout << "Substring not found." << endl;

    cout << "Locating all instances of substring \"day\"" << endl;
    size_t subStrPos = sampleStr.find("day", 0);
    while(subStrPos != string::npos)
    {
        cout << "\"day\" found at position " << subStrPos << endl;

        // Make find() search forward from the next character onwards
        size_t searchOffset = subStrPos + 1;

        subStrPos = sampleStr.find("day", searchOffset);
    }

    return 0;
}
```

### 输出

Sample string is:
Good day String! Today is beautiful!

First instance "day" at pos. 5
Locating all instances of substring "day"
"day" found at position 5
"day" found at position 19

### 分析

第 11 至 17 行展示了 `find()` 函数的最简单用法，用于确定特定子字符串是否存在于字符串中。这是通过将 `find()` 操作的结果与 `std::string::npos`（实际上是 -1）进行比较来完成的，表示未找到所搜索的元素。当 `find()` 函数不返回 `npos` 时，它返回一个偏移量，指示子字符串或字符在字符串中的位置。随后的代码说明了如何在 `while` 循环中使用 `find()` 来定位 STL 字符串中子字符串的所有实例。此处使用的 `find()` 函数的重载版本接受两个参数：要搜索的子字符串或字符，以及指示 `find()` 应从何处开始搜索的搜索偏移量。您可以使用此偏移量来操纵搜索，使 `find()` 搜索子字符串的下一次出现，如第 29 行所示。

**注意**

STL 字符串还提供了 `find_first_of()`、`find_first_not_of()`、`find_last_of()` 和 `find_last_not_of()` 等查找函数，以帮助程序员处理字符串。

## 截断 STL 字符串

STL `string` 类具有一个名为 `erase()` 的函数，可以擦除

- 给定偏移位置和计数时擦除若干个字符：

```
string sampleStr("Hello String! Wake up to a beautiful day!");
sampleStr.erase(13, 28); // Hello String!
```

- 提供指向它的迭代器时擦除一个字符：
  `sampleStr.erase(iCharS);` // 迭代器指向特定字符

- 给定由两个绑定范围的迭代器提供的范围时擦除若干个字符：
  `sampleStr.erase(sampleStr.begin(), sampleStr.end());` // 从 begin() 擦除到 end()

### 清单 16.5 使用 string::erase() 从偏移位置或给定迭代器开始截断字符串

```
#include <string>
#include <algorithm>
#include <iostream>

int main()
{
    using namespace std;

    string sampleStr("Hello String! Wake up to a beautiful day!");
    cout << "The original sample string is: " << endl;
    cout << sampleStr << endl << endl;

    // Delete characters given position and count
    cout << "Truncating the second sentence: " << endl;
    sampleStr.erase(13, 28);
    cout << sampleStr << endl << endl;

    // Find character 'S' using find() algorithm
    string::iterator iCharS = find(sampleStr.begin(),
                                sampleStr.end(), 'S');

    // If character found, 'erase' to deletes a character
    cout << "Erasing character 'S' from the sample string: " << endl;
    if(iCharS != sampleStr.end())
        sampleStr.erase(iCharS);

    cout << sampleStr << endl << endl;

    // Erase a range of characters using an overloaded version of erase():
    cout << "Erasing a range between begin() and end(): " << endl;
    sampleStr.erase(sampleStr.begin(), sampleStr.end());

    // Verify the length after the erase() operation above
    if (sampleStr.length() == 0)
        cout << "The string is empty" << endl;

    return 0;
}
```

### 输出

The original sample string is:
Hello String! Wake up to a beautiful day!

Truncating the second sentence:
Hello String!

Erasing character 'S' from the sample string:
Hello String!

Erasing a range between begin() and end():
The string is empty

### 分析

该清单指示了 `erase()` 函数的三个版本。一个版本在提供起始偏移量和计数时擦除一组字符，如第 14 行所示。另一个版本在给定指向它的迭代器时擦除特定字符，如第 24 行所示。最后一个版本在给定提供范围边界的一对迭代器时擦除一系列字符，如第 30 行所示。由于范围的边界由 `string` 类的 `begin()` 和 `end()` 成员函数提供（实际上包含字符串的所有内容），因此对该范围调用 `erase()` 会清除字符串对象的内容。请注意，`string` 类还提供了一个 `clear()` 函数，它实际上会清除内部缓冲区并重置 `string` 对象。

**提示**

清单 16.5 中使用 `auto` 的迭代器声明有些啰嗦：
string::iterator icharS = find(sampleStr.begin(),
sampleStr.end(), 'S');

您可以将其简化如下：
```
auto iCharS = find(sampleStr.begin(),
           sampleStr.end(), 'S');
```

编译器会根据 `std::find` 的返回值类型信息自动推断变量 `iCharS` 的类型。

## 字符串反转

有时反转字符串的内容很重要。假设您想确定用户输入的字符串是否为回文。一种方法是反转字符串的副本，然后比较两个字符串。您可以使用泛型算法 `std::reverse()` 轻松反转 STL 字符串：

```
string sampleStr("Hello String! We will reverse you!");
reverse(sampleStr.begin(), sampleStr.end());
```

### 清单 16.6 使用 `std::reverse` 反转 STL 字符串

```
#include <string>
#include <iostream>
#include <algorithm>

int main()
{
    using namespace std;

    string sampleStr("Hello String! We will reverse you!");
    cout << "The original sample string is " << endl;
    cout << sampleStr << endl << endl;

    reverse(sampleStr.begin(), sampleStr.end());

    cout << "After applying the std::reverse algorithm: " << endl;
    cout << sampleStr << endl;

    return 0;
}
```


## 输出

原始示例字符串为：

```
Hello String! We will reverse you!
```

应用 std::reverse 算法后：

```
!uoy esrever lliw eW !gnirtS olleH
```

## 分析

第 12 行中使用的 std::reverse() 算法作用于通过两个输入参数提供给它的容器边界。在此示例中，这些边界是字符串对象的起始边界和结束边界，该算法会反转整个字符串的内容。同样也可以通过提供适当的边界作为输入来反转字符串的部分内容。请注意，边界绝不应超过 end()。

## 字符串大小写转换

可以通过使用算法 std::transform() 来实现字符串大小写转换，该算法将用户指定的函数应用于集合中的每个元素。在此示例中，集合即为字符串对象本身。清单 16.7 展示了如何切换字符串中字符的大小写。

## 输入

## 清单 16.7 使用 std::transform() 将 STL 字符串转换为大写

```
#include <string>
#include <iostream>
#include <algorithm>

int main()
{
    using namespace std;

    cout << "Please enter a string for case-conversion:" << endl;
    cout << ">";

    string inStr;
    getline(cin, inStr);
    cout << endl;

    transform(inStr.begin(), inStr.end(), inStr.begin(), ::toupper);
    cout << "The string converted to upper case is: " << endl;
    cout << inStr << endl << endl;

    transform(inStr.begin(), inStr.end(), inStr.begin(), ::tolower);
    cout << "The string converted to lower case is: " << endl;
    cout << inStr << endl << endl;

    return 0;
}
```

## 输出

请输入要进行大小写转换的字符串：
> 转换 tHIS StRIng！

转换为大写后的字符串为：
CONVERT THIS STRING!

转换为小写后的字符串为：
convert this string!

## 分析

第 15 行和第 19 行演示了如何高效地使用 std::transform() 来更改 STL 字符串内容的大小写。

## 基于模板的 STL 字符串实现

正如您所学，std::string 类实际上是 STL 模板类 std::basic_string<T> 的一个特化。容器类 basic string 的模板声明如下：

```
template<class Elem,
class Traits,
class Ax>
class basic_string
```

在此模板定义中，最重要的参数是第一个：Elem。这是 basic string 对象所收集的类型。因此，std::string 是针对 Elem=char 的 basic string 模板特化，而 wstring 是针对 Elem=wchar_t 的 basic string 模板特化。

换句话说，STL 字符串类定义为

```
typedef basic_string<char, char_traits<char>, allocator<char> > string;
```

而 STL wstring 类定义为

```
typedef basic_string<wchar_t, char_traits<wchar_t>, allocator<wchar_t> > string;
```

因此，迄今所学的所有字符串特性和函数实际上都是由 `basic_string` 提供的，因此它们也适用于 STL `wstring` 类。

### 提示

当编写需要更好地支持非拉丁字符（例如日语或汉语中的字符）的应用程序时，您将使用 `std::wstring`。

## std::string 中的 operator ""s

自 C++14 起，STL 已支持 operator ""s，它将引号内包含的字符串完整转换为 `std::basic_string<>`。这使得某些字符串操作变得直观且简单，如清单 16.8 所示。

## 输入

## 清单 16.8 使用 operator ""s

```
#include<string>
#include<iostream>
using namespace std;

int main()
{
  string str1("Conventional string \0 initialization");
  cout << "Str1: " << str1 << " Length: " << str1.length() << endl;

  string str2("Initialization \0 using literals"s);
  cout << "Str2: " << str2 << " Length: " << str2.length() << endl;

  return 0;
}
```

## 输出

Str1: Conventional string Length: 20
Str2: Initialization using literals Length: 31

## 分析

第 6 行从常规字符串字面量初始化 `std::string` 的实例。请注意字符串中间的空字符，这导致 `str1` 完全遗漏了单词“initialization”。第 9 行使用 operator ""s 演示了实例 str2 现在可以用于包含（因此也可以操作）包含空字符的字符缓冲区，例如。

### 注意

不要将与 std::string 一起使用的字面运算符 "s" 与 std::chrono 中的运算符混淆，如下所示：

```
std::chrono::seconds timeInSec(100s); // 100 seconds
std::string timeInText = "100"s; // string "100"
```

前者表示以秒为单位的时间，是整数字面量，而后者给出一个字符串。

## 使用 std::string_view（C++20 中修订）

std::string 类可以用于创建副本，如下所示：

```
string strOriginal("Hello string");
string strCopy(strOriginal);
string strCopy2(strCopy);
string strCopy3;
strCopy3 = strCopy2;
```

但是，如果您打算使用 strOriginal 的副本仅执行读取操作，那么复制步骤本身就是一项可以避免的昂贵操作。string_view 实用工具类允许您查看原始字符串而无需创建其副本：

```
string strOriginal("Hello string view");
string_view strCopy(strOriginal);
string_view strCopy2(strCopy);
string_view strCopy3(strCopy2);
cout << strCopy3; // Hello string view
```

string_view 提供了大量有用的方法，如清单 16.9 所示。

## 清单 16.9 使用 std::string_view 进行基本字符串操作

```
#include<string_view>
#include<iostream>
using namespace std;
int main()
{
  string strOriginal("Use views instead of copies of strings");
  string_view fullView(strOriginal); // a full view

  cout << "The full view shows: " << fullView << endl;

  cout << "The first instance of 'v' is at position: "
       << fullView.find_first_of('v') << endl;

  cout << "Is view starting with \"Use\": " <<
       (fullView.starts_with("Use") ? "true" : "false") << endl; // C++20

  cout << "Is view ending with \"strings\": " <<
       (fullView.ends_with("strings") ? "true" : "false") << endl; // C++20

  string_view partialView(strOriginal.c_str(), 9); // partial view
  cout << "Partial view shows: " << partialView << endl;

  return 0;
}
```

## 输出

完整视图显示：Use views instead of copies of strings
'v' 的第一个实例位于位置：4
视图是否以 "Use" 开头：true
视图是否以 "strings" 结尾：true
部分视图显示：Use views

## 分析

使用 `string_view` 类而不是 `string` 是可选的，只有在希望优化性能时才应这样做。清单 16.9 展示了如何查看字符串数据而无需实际复制它。第 12 行和第 15 行分别演示了方法 `starts_with()` 和 `ends_with()` 的用法，这些方法是在 C++20 中添加到 `string_view` 的。第 20 行和第 21 行演示了如何构建原始字符串的部分视图。

### 提示

在任何需要查看（即读取）字符串但不需要修改它的情况下，都应使用 `string_view` 类而不是 `std::string` 中的副本。

| DO | DON'T |
| :--- | :--- |
| **执行** 在需要字符串操作时优先使用 `std::string` 类。 | **不要** 除非万不得已，否则不要使用 C 风格字符串（`char*`）。 |
| **执行** 使用 `std::string::length()` 计算字符串的长度。 | **不要** 使用 `strlen()` 等不安全函数来计算字符串的长度。 |
| **执行** 熟悉使用 `std::string` 类中的方法和运算符复制和连接字符串的不同方式。 | **不要** 使用 `strcpy()` 或 `strcat()` 等不安全函数分别复制或连接字符串。 |

## 总结

在本课中，您了解到 STL `string` 类是由标准模板库提供的容器，有助于满足许多字符串操作要求。使用此类的优势显而易见：STL 框架提供的此容器类实现了内存管理、字符串比较和字符串操作函数，因此程序员无需自行实现。

## 问答

问：我可以在 `std::string` 对象上使用基于范围的 for 循环吗？
答：可以，您可以使用它逐个字符读取，这将使您的代码更加简洁。





且易读！例如，清单16.2中所示代码，第24至30行的for循环范围版本如下：

```cpp
for(const auto& charLocator : stlString) // range-based for
{
    cout << "Character[" << charOffset ++ << "] is: ";
    cout << charLocator << endl;
}
```

Q. 我需要使用std::reverse()来反转字符串。为了使用此函数，必须包含哪个头文件？
A. <algorithm>是必须包含的头文件，以便std::reverse()可用。

Q. std::transform()在使用tolower()函数将字符串转换为小写时起什么作用？
A. std::transform()会对字符串对象中transform函数所提供范围内的字符调用tolower()。

Q. 为什么std::string和std::wstring具有完全相同的行为和成员函数？
A. 这是因为它们都是模板类std::basic_string<T>的模板特化——分别对应T<char>和T<wchar_t>。

Q. STL字符串类的比较运算符<=是区分大小写的还是不区分大小写？
A. 使用字符串类运算符<=进行比较的结果是区分大小写的。

## Workshop

工作坊提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你有机会运用所学知识。在查看附录E中的答案之前，请尝试回答测验和练习问题，并确保你理解答案后再继续下一课。

### Quiz

- 1. std::string特化了哪个STL模板类？
- 2. 如果要对两个字符串进行不区分大小写的比较，该如何操作？

### Exercises

- 1. 编写一个程序，验证用户输入的单词是否为回文。例如，ATOYOTA是一个回文，因为它正读和反读都一样。
- 2. 编写一个程序，告诉用户句子中元音字母的数量。
- 3. 编写一个程序，将字符串中每隔一个字符转换为大写。
- 4. 编写一个程序，包含四个分别初始化为"I"、"Love,"、"STL"和"String."的字符串对象。在它们之间插入空格并连接，然后显示句子。
- 5. 编写一个程序，显示字符串"Good day String! Today is beautiful"中字符a出现的每个位置。

## Lesson 17. STL Dynamic Array Classes

与静态数组不同，动态数组为程序员提供了灵活性，在编程应用程序时无需知道数据的确切体积即可存储数据。自然，这是一个经常需要的需求，标准模板库（STL）以`std::vector`类的形式提供了一个现成的解决方案。

在本课中，你将学习

- `std::vector`的特性
- 典型的`vector`操作
- 向量大小和容量的概念
- STL `deque`类

### `std::vector`的特性

`vector`是一个模板类，提供动态数组的通用功能，并具有以下特性：

- 你可以在常数时间内向数组末尾添加元素；也就是说，在末尾插入所需的时间不取决于数组的大小。删除末尾元素也是如此。
- 在数组中间插入或删除元素所需的时间与被删除元素后面的元素数量成正比。
- 所持元素的数量是动态的，`vector`类管理内存使用情况。

`vector`是一个动态数组，如图17.1所示。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_476_0.png)

图17.1 向量的内部结构。

### Tip

要使用类`std::vector`，请包含头文件

```cpp
#include <vector>
```

### Typical Vector Operations

`std::vector`类的行为规范和公共成员由C++标准定义。因此，你在本课中将学习的对`vector`的操作，得到各种符合标准的C++编程平台的支持。

#### Instantiating a Vector

`vector`是一个模板类，需要按照第14课“宏和模板简介”中介绍的模板实例化技术进行实例化。`vector`的模板实例化需要指定你打算在动态数组中收集的元素类型：

```cpp
std::vector<int> dynIntArray; // vector containing integers
std::vector<float> dynFloatArray; // vector containing floats
std::vector<Tuna> dynTunaArray; // vector containing Tunas
```

要声明指向向量中元素的迭代器，请使用

```cpp
std::vector<int>::const_iterator elementInVec;
```

如果你需要一个可用于修改值或调用非`const`函数的迭代器，请使用`iterator`而不是`const_iterator`。

`std::vector`提供的重载构造函数允许你指定向量实例化时应具有的元素数量及其初始值。你甚至可以使用一个向量的一部分来实例化另一个向量。

清单17.1演示了几种向量实例化。

#### Input

#### Listing 17.1 Different Ways of Instantiating std::vector: Specifying Size, Specifying the Initial Value, and Copying Values

```cpp
#include <vector>

int main()
{
  // vector of integers
  std::vector<int> integers;

  // vector initialized using list initialization
  std::vector<int> initVector{ 202, 2017, -1 };

// Instantiate a vector with 10 elements(it can still grow)
std::vector<int> tenElements(10);

// Instantiate a vector with 10 elements, each initialized to 90
    std::vector<int> tenElemInit(10, 90);

    // Initialize vector to the contents of another
    std::vector<int> copyVector(tenElemInit);

    // Vector initialized to 5 elements from another using iterators
    std::vector<int> partialCopy(tenElements.cbegin(),
                               tenElements.cbegin() + 5);

    return 0;
}
```

### Analysis

此代码展示了`vector`类针对类型`int`的模板特化；换句话说，它实例化了一个整数向量。名为`integers`的向量在第5行使用默认构造函数，当你不知道容器的最小大小要求时（即你不知道想要在其中保存多少个整数）这很有用。第8行所示的第二种实例化形式，使用C++11引入的列表初始化概念，用包含值202、2017和-1的三个元素来初始化`initVector`。

第11行和第14行的向量实例化是当你知道需要一个至少包含10个元素的向量时的情况。请注意，这些实例化并不限制容器可以增长的大小，而只是在初始化时设置元素数量。

最后，第17行和第20行演示了如何使用一个向量来实例化另一个向量的内容——换句话说，创建一个`vector`对象，它是另一个向量或向量一部分的副本。这也是适用于所有STL容器的结构。最后一种形式是使用迭代器的形式。`partialCopy`包含来自`vecWithTenElements`的前五个元素。

### Note

> 第四种结构只能用于同类型的对象。因此，你可以使用另一个整数向量的向量来实例化`vecArrayCopy`——一个整数对象的向量。如果其中一个是比如说类型`float`的向量，代码将无法编译。

### Inserting Elements at the End of a Vector by Using push_back()

实例化一个整数向量后，显而易见的下一步是向其中插入元素（整数）。向量中的插入发生在数组末尾，元素使用成员函数`push_back()`被“推”到数组末尾：

```cpp
vector<int> integers; // declare a vector of type int
```





```cpp
// Insert sample integers into the vector:
integers.push_back(50);
integers.push_back(1);
```

清单 17.2 演示了如何使用 `push_back()` 动态向 `std::vector` 添加元素。

### 输入

### 清单 17.2 使用 `push_back()` 在向量中插入元素

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    vector<int> integers;

    // Insert sample integers into the vector:
    integers.push_back(50);
    integers.push_back(1);
    integers.push_back(987);
    integers.push_back(1001);

    cout << "The vector contains ";
    cout << integers.size() << " Elements" << endl;

    return 0;
}
```

### 输出

向量包含 4 个元素

### 分析

如第 9 至 12 行所示，`push_back()` 是 `vector` 类的公共成员函数，用于在动态数组末尾插入对象。请注意函数 `size()` 的用法，它返回向量中包含的元素数量。

## 列表初始化

C++ 提供了类 `std::initializer_list<>`，在受支持时，它使您能够像在静态数组中一样实例化和初始化容器中的元素。`std::vector` 与大多数其他容器一样，支持列表初始化，允许您在一行中（而不是像清单 17.2 中那样多行）带有元素地实例化向量：

```cpp
vector<int> integers = {50, 1, 987, 1001};
// alternatively:
vector<int> vecMoreIntegers {50, 1, 987, 1001};
```

## 使用 insert() 在指定位置插入元素

您使用 push_back() 在向量末尾插入元素。如果您需要在向量中间插入元素怎么办？STL 容器（包括 std::vector）都具有 insert() 函数，该函数有许多重载。

在一个重载中，您可以指定元素插入到序列中的位置：

```cpp
// insert an element at the beginning
integers.insert(integers.begin(), 25);
```

在另一个重载中，您可以指定位置以及需要插入的具有特定值的元素数量：

```cpp
// Insert 2 elements of value 45 at the end
integers.insert(integers.end(), 2, 45);
```

您还可以将一个向量的内容插入到另一个向量的选定位置：

```cpp
// Another vector containing 2 elements of value 30
vector<int> another{2, 30};
```

```cpp
// Insert two elements from another container in position [1]
integers.insert(integers.begin() + 1,
another.begin(), another.end());
```

您使用迭代器（通常由 begin() 或 end() 返回）来告诉 insert() 函数希望放置新元素的位置。

> **提示**
>
> 请注意，此迭代器也可以是 STL 算法的返回值；例如，您可以使用 `std::find()` 函数查找元素，然后在该位置插入另一个元素。插入操作会将您找到的元素向右移动。诸如 `find()` 之类的算法将在第 23 课“STL 算法”中详细讨论。

清单 17.3 演示了 `vector::insert()` 的这些形式。

### 输入

### 清单 17.3 使用 `vector::insert()` 函数在设定位置插入元素

```cpp
#include <vector>
#include <iostream>
using namespace std;

void DisplayVector(const vector<int>& inVec)
{
    for(auto element = inVec.cbegin();
        element != inVec.cend();
        ++ element)
        cout << *element << ' ';

    cout << endl;
}

int main()
{
    // Instantiate a vector with 4 elements, each initialized to 90
    vector<int> integers(4, 90);

    cout << "The initial contents of the vector : ";
    DisplayVector(integers);

    // Insert 25 at the beginning
    integers.insert(integers.begin(), 25);

    // Insert 2 numbers of value 45 at the end
    integers.insert(integers.end(), 2, 45);

    cout << "Vector after inserting elements at beginning and end : ";
    DisplayVector(integers);

    // Another vector containing 2 elements of value 30
    vector<int> another(2, 30);

    // Insert two elements from another container in position [1]
    integers.insert(integers.begin() + 1,
        another.begin(), another.end());

    cout << "Vector after inserting contents from another vector : ";
    cout << "in the middle:" << endl;
    DisplayVector(integers);

    return 0;
}
```

### 输出

向量的初始内容：90 90 90 90
在开头和结尾插入元素后的向量：25 90 90 90 90 45 45
从另一个向量插入内容后的向量：在中间：
25 30 30 90 90 90 90 45 45

### 分析

此代码演示了 insert() 函数如何允许您在容器中间插入值。第 17 行中的向量对象被实例化为包含四个元素，全部初始化为 90。以此向量为起点，您使用 vector::insert() 成员函数的各种重载形式。第 23 行展示了如何在开头添加一个元素。第 26 行展示了如何在末尾添加两个值为 45 的元素。第 35 行演示了如何将元素从一个向量插入到另一个向量的中间（在此示例中，偏移量为 1 的第二个位置）。

虽然 vector::insert() 是一个功能多样的函数，但使用 push_back() 应该是您向向量添加元素的首选方式。这是因为 insert() 是向向量添加元素的一种低效方式（当在序列末尾以外的位置添加时），因为在开头或中间添加元素会导致向量类将所有后续元素向后移动（在为末尾的元素腾出空间之后）。因此，取决于序列中包含的对象类型，此移位操作的代价可能很高，具体取决于调用的拷贝构造函数或拷贝赋值运算符。清单 17.3 中的向量用于包含 int 类型的元素，移动起来相对便宜。然而，向量类的许多其他用途可能并非如此。

### 提示

如果容器需要非常频繁地在中间进行插入，理想情况下应使用 std::list，将在第 18 课“STL list 和 forward_list”中介绍。

## 使用数组语义访问向量中的元素

可以使用以下方法访问向量中的元素：通过使用下标运算符 ([]) 的数组语义、使用成员函数 at()，或使用迭代器。清单 17.1 展示了如何创建和初始化包含 10 个元素的向量实例：

```cpp
std::vector<int> tenElements(10);
```

您可以使用这种类似数组的语法来访问和设置单个元素：

```cpp
tenElements[3] = 2011; // assign element at index 3 value 2011
```

清单 17.4 演示了如何使用下标运算符 ([]) 访问向量中的元素。

### 输入

### 清单 17.4 使用数组语义访问向量中的元素

```cpp
#include <iostream>
#include <vector>

int main()
{
using namespace std;
vector<int> integers{ 50, 1, 987, 1001 };

for(size_t index = 0; index < integers.size(); ++index)
{
cout << "Element[" << index << "] = ";
cout << integers[index] << endl;
}

integers[2] = 2011; // change value of 3rd element
cout << "\nAfter replacement: " << endl;
cout << "Element[2] = " << integers[2] << endl;

return 0;
}
```

### 输出

Element[0] = 50
Element[1] = 1
Element[2] = 987
Element[3] = 1001
替换后：
Element[2] = 2011

### 分析

在第 11、14 和 16 行中，`vector` 以与使用静态数组相同的方式使用 `vector` 的下标运算符 ([]) 来访问和赋值元素。下标运算符接受一个基于零的元素索引，与静态数组一样。请注意，第 8 行中的 `for` 循环已编程为通过与 `vector::size()` 进行比较来确保索引不会越过向量的边界。





## 注意

使用下标运算符（`[]`）访问向量中的元素，与访问数组中的元素存在相同的危险；也就是说，你不应越过容器的边界。如果你使用 `[]` 访问向量中超出向量边界位置的元素，该操作的结果将是未定义的（也就是说，可能发生任何事情，甚至可能发生访问违规）。

更安全的替代方案是使用 `at()` 成员函数：

```
// gets element at position 2
cout << integers.at(2);
// the vector::at() version of the code above in Listing 17
cout << integers.at(index);
```

`at()` 会在运行时检查容器的大小，如果你越过边界（无论如何你都不应该越界），它会抛出一个异常。

当你能确保边界完整性时（如之前的示例所示），使用下标运算符（`[]`）是安全的。

## 通过指针语义访问向量中的元素

你可以通过迭代器使用类指针语义来访问向量中的元素，如清单 17.5 所示。

### 输入

### 清单 17.5 通过指针语义访问向量中的元素（迭代器）

```
0: #include <iostream>
1: #include <vector>
2:
3: int main()
4: {
5: using namespace std;
6: vector<int> integers{ 50, 1, 987, 1001 };
7:
8: vector<int>::const_iterator element = integers.cbegin();
9: // auto element = integers.cbegin(); // auto type deduction
10:
11: while(element != integers.end())
12: {
13: size_t index = distance(integers.cbegin(), element);
14:
15: cout << "Element at position ";
16: cout << index << " is: " << *element << endl;
17:
18: // move to the next element
19: ++element;
20: }
21:
22: return 0;
23: }
```

### 输出

```
Element at position 0 is: 50
Element at position 1 is: 1
Element at position 2 is: 987
Element at position 3 is: 1001
```

### 分析

本示例中的迭代器表现得像指针，如第 16 行所示，其中使用解引用运算符（*）访问迭代器存储的值；第 19 行中，迭代器在使用运算符 ++ 递增后指向下一个元素。请注意，第 13 行如何使用 std::distance() 来计算向量中元素的基于零的偏移位置（即相对于开头的位置），前提是给定 cbegin() 和指向该元素的迭代器。第 9 行提供了比第 8 行中迭代器声明更简单的替代方案，使用了第 3 课“使用变量、声明常量”中介绍的编译器自动类型推断功能。

## 从向量中移除元素

与向量通过 push_back() 函数在末尾插入元素的方式完全相同，向量也通过 pop_back() 函数移除末尾的元素。使用 pop_back() 从向量中移除元素的时间复杂度为常数时间；也就是说，所需时间与向量中存储的元素数量无关。清单 17.6 演示了如何使用 pop_back() 函数删除向量末尾的元素。

### 输入

### 清单 17.6 使用 pop_back() 删除向量的最后一个元素

```
0: #include <iostream>
1: #include <vector>
2: using namespace std;
3:
4: template <typename T>
5: void DisplayVector(const vector<T>& inVec)
6: {
7: for(const auto& element : inVec)
8:     cout << element << ' ';
9:
10:     cout << endl;
11: }
12:
13: int main()
14: {
15: 
16:     vector<int> integers;
17:
18:     // Insert sample integers into the vector:
19:     integers.push_back(50);
20:     integers.push_back(1);
21:     integers.push_back(987);
22:     integers.push_back(1001);
23:
24:     cout << "Vector contains " << integers.size() << " elements: ";
25:     DisplayVector(integers);
26:
27:     // Erase one element at the end
28:     integers.pop_back();
29:
30:     cout << "After a call to pop_back()" << endl;
31:     cout << "Vector contains " << integers.size() << " elements: ";
32:     DisplayVector(integers);
33:
34:     return 0;
35: }
```

### 输出

向量包含 4 个元素：50 1 987 1001
调用 pop_back() 后
向量包含 3 个元素：50 1 987

### 分析

输出表明，第 27 行中使用的 pop_back() 函数通过擦除向量中最后插入的元素减少了向量中的元素。第 30 行再次调用 size() 以演示向量中的元素数量已减少一个，如输出所示。

### 注意

第 4 至 11 行中的函数 DisplayVector() 在清单 17.6 中采用了模板形式，而在清单 17.3 中它仅接受整型向量。模板形式可帮助你为任何类型的向量复用此函数，例如 `float`：

`vector <float> vecFloats;`
`// works, as a generic function`

这种通用形式的 `DisplayVector()` 还将支持任何类的向量，只要该类具有返回 `cout` 能够理解的值的运算符即可。此外，请注意第 7 行中的基于范围的 `for` 循环如何简化代码。

## 理解大小和容量的概念

向量的大小是向量中存储的元素数量。向量的容量是在重新分配内存以容纳更多元素之前，向量可能存储的元素总数。因此，向量的大小小于或等于其容量。

你可以通过调用 `size()` 来查询向量中的元素数量：

```
cout << "Size: " << integers.size();
```

你可以通过调用 `capacity()` 来查询向量的容量：

```
cout << "Capacity: " << integers.capacity();
```

需要频繁重新分配内部动态数组内存的向量可能会导致性能问题。可以使用成员函数 `reserve(number)` 来解决此问题。`reserve()` 本质上所做的是增加为向量内部数组分配的内存量，以容纳指定数量的元素而无需重新分配。根据向量中存储的对象类型，减少重新分配次数也会减少对象的复制次数并提高性能。清单 17.7 演示了 `size()` 和 `capacity()` 之间的区别。

### 输入

### 清单 17.7 使用 size() 和 capacity()

```
0: #include <iostream>
1: #include <vector>
2:
3: int main()
4: {
5:     using namespace std;
6:
7:     // instantiate a vector object that holds 5 integers of default val
8:     vector<int> integers(5);
9: cout << "Vector of integers was instantiated with " << endl;
10: cout << "Size: " << integers.size();
11: cout << ", Capacity: " << integers.capacity() << endl;
12:
13: // Inserting a 6th element in to the vector
14: integers.push_back(666);
15:
16: cout << "After inserting an additional element... " << endl;
17: cout << "Size: " << integers.size();
18: cout << ", Capacity: " << integers.capacity() << endl;
19:
20: // Inserting another element
21: integers.push_back(777);
22:
23: cout << "After inserting yet another element... " << endl;
24: cout << "Size: " << integers.size();
25: cout << ", Capacity: " << integers.capacity() << endl;
26:
27: return 0;
28: }
29: 
```

### 输出

整型向量已实例化
大小：5，容量：5
插入另一个元素后...
大小：6，容量：7
再插入另一个元素后...
大小：7，容量：7

### 分析

第 8 行显示了一个包含五个默认值（0）整数的整型向量的实例化。第 11 行和第 12 行分别显示向量的大小和容量，表明两者在实例化时相等。第 15 行向向量中插入第六个元素。鉴于插入前向量的容量为 5，向量的内部缓冲区没有足够的内存来支持这个新的第六个元素。换句话说，为了让向量类自行扩展并存储六个元素，它需要重新分配内部缓冲区。重新分配逻辑的实现非常智能：为了避免在插入另一个元素时再次重新分配，它会预先分配大于当前场景需求的容量。
输出显示，当向容量为五个元素的向量中插入第六个元素时，涉及的重新分配会将容量增加到七个元素。size() 始终反映向量中的元素数量，在此阶段其值为六



示例。在第22行添加第七个元素不会导致容量增加；现有分配的内存足以满足需求。此时大小和容量值相等，表明向量已用满其容量，插入下一个元素将导致向量重新分配其内部缓冲区，在插入新值之前复制现有值。

> **注意**
> 当内部缓冲区重新分配时，向量容量的预先增加不受C++标准中任何条款的管辖。这种性能优化级别可能因所使用的STL提供商而异，因此执行清单17.7时您可能会看到不同的输出。

## STL deque 类

deque（发音为“deck”）是一种STL动态数组类，其属性与向量非常相似，区别在于它允许在数组的前端和后端插入和删除元素。您可以这样实例化一个整数deque：

```
// Define a deque of integers
std::deque<int> intDeque;
```

> **提示**
> 要使用std::deque，请包含头文件<deque>：
> #include<deque>

deque的可视化如图17.2所示。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_489_0.png)

### 图17.2 deque的内部结构。

deque与向量相似，因为它通过push_back()和pop_back()函数支持在后端插入和删除元素。与向量类一样，您可以通过下标运算符[]使用数组语义访问deque类中的元素。然而，deque与向量不同，它还允许使用push_front()在前端插入元素，并使用pop_front()从前端删除元素，如清单17.8所示。

### 输入

### 清单17.8 实例化STL deque类并使用push_front()和pop_front()函数在前端插入和删除元素

```
0: #include <deque>
1: #include <iostream>
2: #include <algorithm>
3:
4: int main()
5: {
6:     using namespace std;
7:
8:     // Define a deque of integers
9:     deque<int> intDeque;
10:
11:     // Insert integers at the bottom of the array
12:     intDeque.push_back(3);
13:     intDeque.push_back(4);
14:     intDeque.push_back(5);
15:
16:     // Insert integers at the top of the array
17:     intDeque.push_front(2);
18:     intDeque.push_front(1);
19:     intDeque.push_front(0);
20:
21:     cout << "The contents of the deque after inserting elements ";
22:     cout << "at the top and bottom are: " << endl;
23:
24:     // Display contents on the screen
25:     for(size_t count = 0;
26:         count < intDeque.size();
27:         ++ count)
28:     {
29:         cout << "Element [" << count << "] = ";
30:         cout << intDeque[count] << endl;
31:     }
32:
33:     cout << endl;
34:
35:     // Erase an element at the top
36:     intDeque.pop_front();
37:
38:     // Erase an element at the bottom
39:     intDeque.pop_back();
40:
41: cout << "The contents of the deque after erasing an element ";
42: cout << "from the top and bottom are:" << endl;
43:
44: // Display contents again: this time using iterators
45: // if on older compilers, remove auto and uncomment next line
46: // deque<int>::iterator element;
47: for(auto element = intDeque.begin();
48: element != intDeque.end();
49: ++ element)
50: {
51: size_t Offset = distance(intDeque.begin(), element);
52: cout << "Element [" << Offset << "] = " << *element << endl;
53: }
54:
55: intDeque.clear();
56: if(intDeque.empty())
57: cout << "The container is now empty" << endl;
58:
59: return 0;
60: }
```

### 输出

The contents of the deque after inserting elements at the top and bottom are:
Element [0] = 0
Element [1] = 1
Element [2] = 2
Element [3] = 3
Element [4] = 4
Element [5] = 5

The contents of the deque after erasing an element from the top and bottom are:
Element [0] = 1
Element [1] = 2
Element [2] = 3
Element [3] = 4

The container is now empty

### 分析

第9行实例化一个整数deque。请注意此语法与实例化整数向量有多么相似。第12至14行展示了deque成员函数push_back()的用法，随后在第17至19行使用push_front()。后者区分了deque和向量。如第36行所示，pop_front()删除deque中的第一个元素。第25至31行显示deque内容的机制使用类似数组的语法通过运算符[]访问元素，而第47至53行则演示了使用运算符[]的迭代器。您也可以与std::deque一起使用基于范围的for循环，如清单17.6所示。算法std::distance()在第51行用于以与您在清单17.5中已看到的与向量一起使用的相同方式评估deque中元素的偏移位置。

### 提示

当您需要清空STL容器（如向量或deque）——即删除其中包含的所有元素时——请使用成员函数clear()。

以下代码删除向量integers中的所有元素（请参阅清单17.7）：

```
integers.clear();
```

要删除deque intDeque中的所有元素，请使用以下代码（请参阅清单17.8，第55行）：

```
intDeque.clear();
```

请注意，向量和deque都具有成员函数empty()，当容器为空时它返回true。它并不像clear()那样实际删除现有元素。

| **做** | **不要** |
|---|---|
| **做** 当您不知道需要存储多少元素时，请使用动态数组`vector`或`deque`。 | **不要** 不要访问超出动态数组边界的位置。 |
| **做** 请记住，向量只能通过函数`push_back()`在一端增长。 | **不要** 如果不确定在边界内，请不要使用下标运算符([])访问向量或deque；请改用成员函数`at()`。 |
| **做** 请记住，deque可以通过函数`push_back()`和`push_front()`在两端增长。 | |

## 总结

在本课中，您学习了使用`vector`和`deque`类处理动态数组的基础知识。讲解了大小和容量的概念，并展示了如何优化`vector`的使用以减少向量内部缓冲区的重新分配次数，因为重新分配会复制所包含的对象并可能降低性能。`vector`是STL中最简单的容器，但它使用频繁，可以说是效率最高的容器类之一。

## 问答

- **问：** 向量中存储的元素顺序会改变吗？
  **答：** 向量是一个顺序容器，这意味着其中的元素是按照插入的顺序存储和访问的。

- **问：** 向量中使用什么函数插入元素，元素插入在哪里？
  **答：** 成员函数`push_back()`在向量末尾插入元素。

- **问：** 什么函数获取向量中存储的元素数量？
  **答：** 成员函数`size()`返回向量中存储的元素数量。

顺便说一句，这对所有STL容器都适用。

- **问：** 如果向量包含更多元素，在向量末尾插入或删除元素是否需要更多时间？
  **答：** 不需要。在向量末尾插入和删除元素是常数时间操作。

- **问：** 使用reserve()成员函数有什么优势？
  **答：** reserve()在向量的内部缓冲区中分配空间，插入元素不需要向量重新分配缓冲区并复制现有内容。根据向量中存储对象的性质，在向量中预留空间可以带来性能改进。

- **问：** 在元素插入方面，deque类的属性与向量类有何不同？
  **答：** 没有不同，在插入方面，deque类的属性与向量类相似，在序列末尾添加元素是常数时间操作，在中间插入元素是线性时间操作。然而，向量类仅允许在末尾插入，而deque允许在集合的开头和末尾插入。

## 研习

研习部分提供测验问题，帮助您巩固对所学内容的理解，并提供练习，让您有机会运用所学知识。在查看附录E中的答案之前，请尝试回答测验和练习问题，并确保您理解答案后再继续下一课。

## 测验

- 1. 能否在常数时间内在向量的中间或开头插入元素？
- 2. 对于某个特定向量，size()返回10，capacity()返回20。在不触发向量类缓冲区重新分配的情况下，还可以向此向量插入多少个元素？
- 3. pop_back()函数有什么作用？
- 4. 如果vector<int>是整数的动态数组，那么vector<Mammal>是什么类型的动态数组？
- 5. 向量中的元素可以随机访问吗？如果可以，如何访问？
- 6. 哪种迭代器类型允许随机访问向量中的元素？

## 练习

- 1. 编写一个交互式程序，接受用户的整数输入并将其保存在向量中。用户应能够随时根据索引查询向量中存储的值。
- 2. 扩展练习1中的程序，使其能够告诉用户她查询的值



for 已经存在于 vector 中。

- 3. Jack 在 eBay 上出售罐子。为了帮助他进行包装和运输，请编写一个程序，让他可以输入每件物品的尺寸，将它们存储在 vector 中，并在屏幕上打印出来。

- 4. 编写一个应用程序，将 deque 初始化为以下三个字符串："Hello"、"Containers are cool" 和 "C++ is evolving"。你必须使用一个泛型函数来显示这些字符串，该函数适用于任何类型的 deque。你的应用程序需要演示 C++11 引入的列表初始化的使用，以及 C++14 引入的运算符 ""`。

## 第 18 课 STL list 和 forward_list

标准模板库（STL）提供了一个双向链表：模板类 `std::list`。链表的主要优点是元素的插入和删除速度快且为常数时间。C++ 还支持一个单向链表，即类 `std::forward_list`，它只能单向遍历。

在本课中，你将学习

- 如何实例化 `list` 和 `forward_list`
- 如何使用 STL 列表类，包括元素的插入和删除
- 如何反转和排序元素

## std::list 的特性

链表是一组节点的集合，每个节点除了包含一个值或感兴趣的对象外，还指向下一个节点；也就是说，每个节点都链接到下一个节点和前一个节点，如图 18.1 所示。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_496_0.png)

### 图 18.1 双向链表的可视化表示。

STL 对 `list` 类的实现允许在列表的开头、结尾或中间进行常数时间插入。

> **提示**
>
> 要使用类 `std::list`，请包含头文件 `<list>`：
>
> ```cpp
> #include <list>
> ```

## 基本列表操作

std 命名空间中的模板类 `list` 是一个泛型实现，在使用其任何有用的成员函数之前，需要先进行模板实例化。

## 实例化 std::list 对象

对 `list` 进行模板实例化需要指定你想在列表中收集的对象类型。因此，列表的初始化如下所示：

```
std::list<int> linkInts; // list containing integers
std::list<float> listFloats; // list containing floats
std::list<Tuna> listTunas; // list containing objects of type Tuna
```

要声明指向列表中元素的迭代器，你将使用

```
std::list<int>::const_iterator elementInList;
```

如果你需要一个可用于修改值或调用非 const 函数的迭代器，请使用 `iterator` 而不是 `const_iterator`。

由于 `std::list` 的实现提供了一组重载构造函数，你甚至可以创建初始化为包含你选择的若干元素的列表，每个元素都初始化为一个值，如清单 18.1 所示。

### 输入

### 清单 18.1 实例化 std::list 的不同形式，指定元素数量和初始值

```
0: #include <list>
1: #include <vector>
2:
3: int main()
4: {
5:     using namespace std;
6:
7:     // instantiate an empty list
8:     list<int> linkInts;
9:
10:     // instantiate a list with 10 integers
11:     list<int> listWith10Integers(10);
12:
13:     // instantiate a list with 4 integers, each value 99
14:     list<int> listWith4IntegerEach99(4, 99);
15:
16:     // create an exact copy of an existing list
17:     list<int> listCopyAnother(listWith4IntegerEach99);
18:
19:     // a vector with 10 integers, each 2017
20:     vector<int> vecIntegers(10, 2017);
21:
22:     // instantiate a list using values from another container
23: list<int> listContainsCopyOfAnother(vecIntegers.cbegin(),
24: vecIntegers.cend());
25:
26: return 0;
27: }
```

### 输出

该代码片段不产生任何输出

### 分析

该程序不产生任何输出，并演示了在创建整数列表时应用各种重载构造函数。第 8 行创建一个空列表，而第 11 行创建一个包含 10 个整数的列表。第 14 行保存一个名为 listWith4IntegerEach99 的列表，该列表包含 4 个整数，每个都初始化为值 99。第 17 行创建一个与另一个列表内容完全相同的列表。第 20 至 24 行令人惊讶且好奇！它们实例化一个包含 10 个整数的 vector，每个整数都包含值 2017，然后实例化一个列表（在第 23 行），该列表包含从 vector 复制的元素，使用由 vector::cbegin() 和 vector::cend() 返回的 const 迭代器。清单 18.1 还演示了 vector 如何帮助解耦一个容器的实现与另一个容器的实现，使你能够使用它们的泛型功能，通过从 vector 获取的值来实例化一个列表，如第 23 行和第 24 行所示。

> **注释**
>
> 将清单 18.1 与第 17 课“STL 动态数组类”中的清单 17.1 进行比较，你会注意到不同类型容器的实例化方式有着显著的相似性。你使用 STL 容器编程越多，就会看到越多可重用的模式，也会越容易。

## 在列表前端或后端插入元素

与 deque 类似，使用列表时，你通过成员方法 push_front() 在前端（或顶部，取决于你的视角）插入元素。你通过成员方法 push_back() 在末尾插入元素。这两个方法各接受一个输入参数，即要插入的值：

```
linkInts.push_back(-1);
linkInts.push_front(2001);
```

清单 18.2 演示了在整数列表上使用这两个方法的效果。

### 输入

### 清单 18.2 使用 push_front() 和 push_back() 在列表中插入元素

```
0: #include <list>
1: #include <iostream>
2: using namespace std;
3:
4: template <typename T>
5: void DisplayContents(const T& container)
6: {
7:     for(auto element = container.cbegin();
8:          element != container.cend();
9:          ++element)
10:         cout << *element << ' ';
11:
12:     cout << endl;
13: }
14:
15: int main()
16: {
17:     std::list<int> linkInts { -101, 42 };
18:
19:     linkInts.push_front(10);
20:     linkInts.push_front(2011);
21:     linkInts.push_back(-1);
22:     linkInts.push_back(9999);
23:
24:     DisplayContents(linkInts);
25:
26:     return 0;
27: }
```

### 输出

2011 10 -101 42 -1 9999

### 分析

第 17 行展示了针对 int 类型的列表模板实例化，并使用列表初始化语法（{ ... }）来确保 linkInts 构造时包含两个整数（-101 和 42）。第 19 至 22 行演示了 push_front() 和 push_back() 的用法。作为 push_front() 参数提供的值将占据列表的第一个位置，而通过 push_back() 发送的值则占据最后一个位置。输出通过泛型模板函数 DisplayContents() 显示列表的内容，展示了插入元素的顺序（并表明它们并非按插入顺序存储）。

### 注释

清单 18.2 中第 4 至 13 行的 DisplayContents() 是清单 17.6 中方法 `DisplayVector()` 的更通用版本（注意参数列表的变化）。虽然 `DisplayVector()` 仅适用于 `vector`，将存储在 vector 中的元素类型泛化，但 `DisplayContents()` 真正具有泛型性，支持多种容器类型。

你可以使用 vector、列表或 deque 作为参数来调用清单 18.2 中的 `DisplayContents()` 版本，它将正常工作。

## 在列表中间插入元素

std::list 可以在常数时间内在集合中间插入元素。这是通过成员函数 insert() 完成的。

list::insert() 成员函数通常以以下三种形式使用：

- 形式 1：
  `iterator insert(const_iterator position, const T& value)`

在这里，insert 函数将插入位置作为第一个参数，将要插入的值作为第二个参数。该函数返回一个指向列表中最近插入元素的迭代器。

- 形式 2：
  `void insert(const_iterator position, size_type n, const T& value)`

该函数将插入位置作为第一个参数，将要插入的值作为最后一个参数，并在变量 n 中指定元素数量。

- 形式 3：
  ```cpp
  template <class InputIterator>
  void insert(const_iterator pos, InputIterator f, InputIterator l)
  ```

这个重载变体是一个模板函数，除了位置外，还接受两个输入迭代器，用于标记要插入到列表中的集合的边界。请注意，输入类型 InputIterator 是一个模板参数化类型，因此可以指向任何集合的边界——无论是数组、vector 还是另一个列表。

清单 18.3 演示了 list::insert() 函数这些重载变体的用法。

### 输入

### 清单 18.3 在列表中插入元素的各种方法

```
0: #include <list>
1: #include <iostream>
2: using namespace std;
```



```
4: template <typename T>
5: void DisplayContents(const T& container)
6: {
7:   for(auto element = container.cbegin();
8:        element != container.cend();
9:        ++ element )
10:     cout << *element << ' ';
11:
12:   cout << endl;
13: }
14:
15: int main()
16: {
17:   list<int> linkInts1;
18:
19:   // Inserting elements at the beginning...
20:   linkInts1.insert(linkInts1.begin(), 2);
21:   linkInts1.insert(linkInts1.begin(), 1);
22:
23:   // Inserting an element at the end...
24:   linkInts1.insert(linkInts1.end(), 3);
25:
26:   cout << "The contents of list 1 after inserting elements:" << endl;
27:   DisplayContents(linkInts1);
28:
29:   list<int> linkInts2;
30:
31:   // Inserting 4 elements of the same value 0...
32:   linkInts2.insert(linkInts2.begin(), 4, 0);
33:
34:   cout << "The contents of list 2 after inserting ";
35:   cout << linkInts2.size() << " elements of a value:" << endl;
36:   DisplayContents(linkInts2);
37:
38:   list<int> linkInts3;
39:
40:   // Inserting elements from another list at the beginning...
41:   linkInts3.insert(linkInts3.begin(),
42:                    linkInts1.begin(), linkInts1.end());
43:
44:   cout << "The contents of list 3 after inserting the contents of ";
45:   cout << "list 1 at the beginning:" << endl;
46:   DisplayContents(linkInts3);
47:
48:   // Inserting elements from another list at the end...
49:  linkInts3.insert(linkInts3.end(),
50:         linkInts2.begin(), linkInts2.end());
51:
52:  cout << "The contents of list 3 after inserting ";
53:  cout << "the contents of list 2 at the end: " << endl;
54:  DisplayContents(linkInts3);
55:
56:  return 0;
57: }
```

### 输出

插入元素后列表 1 的内容：
1 2 3
插入 4 个相同值的元素后列表 2 的内容：
0 0 0 0
在开头插入列表 1 的内容后列表 3 的内容：
1 2 3
在末尾插入列表 2 的内容后列表 3 的内容：
1 2 3 0 0 0 0

## 从列表中擦除元素

列表成员函数 `erase()` 有两个重载形式：一种根据指向元素的迭代器擦除一个元素，另一种接受一个范围，从而擦除列表中的一系列元素。你可以在清单 18.4 中看到 `list::erase()` 函数的实际运用，它演示了如何从列表中擦除一个元素或一系列元素。

### 输入

清单 18.4 从列表中擦除元素

```
0: #include <list>
1: #include <iostream>
2: using namespace std;
3:
4: template <typename T>
5: void DisplayContents(const T& container)
6: {
7:   for(auto element = container.cbegin();
8:       element != container.cend();
9:       ++element )
10:     cout << *element << ' ';
11:
12:   cout << endl;
13: }
14:
15: int main()
16: {
17:   std::list<int> linkInts{ 4, 3, 5, -1, 2017 };
18:
19:   // Store an iterator obtained in using insert()
20:   auto val2 = linkInts.insert(linkInts.begin(), 2);
21:
22:   cout << "Initial contents of the list: " << endl;
23:   DisplayContents(linkInts);
24:
25:   cout << "After erasing element '" << *val2 << "':" << endl;
26:   linkInts.erase(val2);
27:   DisplayContents(linkInts);
28:
29:   linkInts.erase(linkInts.begin(), linkInts.end());
30:   cout << "Number of elements after erasing range: ";
31:   cout << linkInts.size() << endl;
32:
33:   return 0;
34: }
```

### 输出

列表的初始内容：
2 4 3 5 -1 2017
擦除元素 '2' 后：
4 3 5 -1 2017
擦除范围后的元素数量：0

### 分析

当使用 `insert()` 插入一个值时，如第 20 行所示，它会返回指向新插入元素的迭代器。指向值为 `2` 的元素的这个迭代器被存储在变量 `val2` 中，以便在后续第 26 行对 `erase()` 的调用中使用，从列表中删除这个特定元素。第 29 行演示了使用 `erase()` 删除一系列元素。你可以从 `begin()` 到 `end()` 清除一个范围，从而有效地擦除整个列表。

### 提示

清空 STL 容器（例如 `std::list`）最快、最简单的方法是调用成员函数 `clear()`。

因此，清单 18.4 中第 29 行的更简单写法是

```
linkInts.clear();
```

### 注意

清单 18.4 在第 31 行演示，`std::list` 中的元素数量可以通过列表方法 `size()` 来确定，这与 `vector` 类中的相同方法非常相似。`size()` 由所有 STL 容器类支持。

## 反转和排序列表中的元素

`list` 有一个特殊属性：指向列表中元素的迭代器在元素重新排列或插入新元素等情况下仍然保持有效。为了保持这一重要属性，`list` 类将 `sort()` 和 `reverse()` 作为成员方法，尽管 STL 提供了这些算法，它们可以而且确实作用于 `list` 类。这些算法的成员方法版本确保了当元素的相对位置被打乱时，指向列表中元素的迭代器不会失效。

### 使用 `list::reverse()` 反转元素

`list` 类具有成员函数 `reverse()`，它不接受任何参数，并为你反转列表内容的顺序：

```
linkInts.reverse(); // reverse order of elements
```

`reverse()` 的使用在清单 18.5 中演示。

### 输入

清单 18.5 在列表中反转元素

```
0: #include <list>
1: #include <iostream>
2: using namespace std;
3:
4: template <typename T>
5: void DisplayContents(const T& container)
6: {
7:    for(auto element = container.cbegin();
8:         element != container.cend();
9:         ++element )
10:       cout << *element << ' ';
11:
12:    cout << endl;
13: }
14:
15: int main()
16: {
17:    std::list<int> linkInts{ 0, 1, 2, 3, 4, 5 };
18:
19:    cout << "Initial contents of list:" << endl;
20:    DisplayContents(linkInts);
21:
22:    linkInts.reverse();
23:
24:    cout << "Contents of list after using reverse():" << endl;
25:    DisplayContents(linkInts);
26:
27:    return 0;
28: }
```

### 输出

列表的初始内容：
0 1 2 3 4 5
使用 reverse() 后列表的内容：
5 4 3 2 1 0

### 分析

如第 22 行所示，`reverse()` 只是反转列表中元素的顺序。这是一个不带参数的简单调用，它确保即使在反转后，如果你保留了指向列表中元素的迭代器，它们仍然保持有效。

### 排序元素

`list` 类的成员函数 `sort()` 有一个不接受任何参数的版本：

```
linkInts.sort(); // sort in ascending order
```

另一个版本允许你通过将二元谓词函数作为参数来定义自己的排序优先级：

```
bool SortPredicate_Descending(const int& lhs, const int& rhs)
{
    // define criteria for list::sort: return true for desired order
    return(lhs > rhs);
}
```

```
// Use predicate to sort a list:
linkInts.sort(SortPredicate_Descending);
```

这两个变体在清单 18.6 中演示。

### 输入

清单 18.6 使用 list::sort() 按升序和降序对整数列表进行排序

```
0: #include <list>
1: #include <iostream>
2: using namespace std;
3:
4: bool SortPredicate_Descending(const int& lhs, const int& rhs)
5: {
6:     // define criteria for list::sort: return true for desired order
7:     return(lhs > rhs);
8: }
9:
10: template <typename T>
11: void DisplayContents(const T& container)
12: {
13:     for(auto element = container.cbegin();
14:         element != container.cend();
15:         ++element)
16:         cout << *element << ' ';
17:
18:     cout << endl;
19: }
20:
21: int main()
22: {
23:     list<int> linkInts{ 0, -1, 2011, 444, -5 };
24:
25:     cout << "Initial contents of the list are - " << endl;
26:     DisplayContents(linkInts);
```



```
27:
28:  linkInts.sort();
29:
30:  cout << "Order after sort():" << endl;
31:  DisplayContents(linkInts);
32:
33:  linkInts.sort(SortPredicateDescending);
34:  cout << "Order after sort() with a predicate:" << endl;
35:  DisplayContents(linkInts);
36:
37:  return 0;
38: }
```

### 输出

```
Initial contents of the list are -
0 -1 2011 444 -5
Order after sort():
-5 -1 0 444 2011
Order after sort() with a predicate:
2011 444 0 -1 -5
```

### 分析

本示例演示了在整数列表上使用 sort() 成员函数。第 28 行展示了不带参数的 sort() 函数的用法，默认按升序对元素进行排序，并使用运算符 <= 比较整数（对于整数而言，该运算符由编译器实现）。但是，如果你想覆盖这种默认行为，就必须为 sort() 函数提供一个二元谓词，如第 33 行所示。在第 4 到 8 行中定义的函数 SortPredicateDescending() 是一个二元谓词，它帮助列表类的 sort() 函数决定一个元素是否小于另一个元素。使用此谓词，你可以告诉列表应将什么解释为“小于”（在此例中，是第一个参数大于第二个参数），列表类利用此决定来进行排序。

## 对包含类实例的列表进行排序和元素移除

如果你有一个类类型的列表，而不是像 int 这样的简单内置类型，该怎么办？假设你有一个地址簿条目列表，其中每个条目都是一个包含姓名、地址等信息的类。你如何确保此列表按姓名排序？

答案是以下之一：

- 在列表所包含的类类型中实现运算符 <=。
- 提供一个二元谓词——一个接受两个值作为输入并返回布尔值的函数，该布尔值指示第一个值是否小于第二个值。

涉及 STL 容器的大多数实际应用很少收集整数；相反，它们收集用户定义的类型，例如 `class` 或 `struct`。清单 18.7 演示了使用每个元素都是 `class` 类型的列表来创建联系人列表。乍一看它似乎相当长，但大部分是简单代码。

### 输入

### 清单 18.7 类对象列表：创建联系人列表

```
0: #include <list>
1: #include <string>
2: #include <iostream>
3: using namespace std;
4:
5: template <typename T>
6: void displayAsContents(const T& container)
7: {
8:   for(auto element = container.cbegin();
9:       element != container.cend();
10:      ++element )
11:     cout << *element << endl;
12:
13:   cout << endl;
14: }
15:
16: struct ContactItem
17: {
18:   string name;
19:   string phone;
20:   string displayAs;
21:
22:   ContactItem(const string& conName, const string & conNum)
23:   {
24:     name = conName;
25:     phone = conNum;
26:     displayAs = (name + " : " + phone);
27:   }
28:
29:   // used by list::remove() given contact list item
30:   bool operator ==(const ContactItem& itemToCompare) const
31:   {
32:     return(itemToCompare.name == this->name);
33:   }
34:
35:   // used by list::sort() without parameters
36:   bool operator < (const ContactItem& itemToCompare) const
37:   {
38:             return(this->name < itemToCompare.name);
39:         }
40:
41:     // Used by displayAsContents via cout
42:     operator const char*() const
43:     {
44:         return displayAs.c_str();
45:     }
46: };
47:
48: bool SortOnPhoneNumber(const ContactItem& item1,
49:                      const ContactItem& item2)
50:     {
51:         return(item1.phone < item2.phone);
52:     }
53:
54: int main()
55:     {
56:         list <ContactItem> contacts;
57:         contacts.push_back(ContactItem("Oprah Winfrey", "+1 7889 879 879"));
58:         contacts.push_back(ContactItem("Bill Gates", "+1 97 7897 8799 8"));
59:         contacts.push_back(ContactItem("Angi Merkel", "+49 23456 5466"));
60:         contacts.push_back(ContactItem("Vlad Putin", "+7 6645 4564 797"));
61:         contacts.push_back(ContactItem("John Travolta", "91 234 4564 789"));
62:         contacts.push_back(ContactItem("Angelina Jolie", "+1 745 641 314"));
63:
64:         cout << "List in initial order: " << endl;
65:         displayAsContents(contacts);
66:
67:         contacts.sort();
68:         cout << "Sorting in alphabetical order via operator<:" << endl;
69:         displayAsContents(contacts);
70:
71:         contacts.sort(SortOnPhoneNumber);
72:         cout << "Sorting in order of phone numbers via predicate:" << endl;
73:         displayAsContents(contacts);
74:
75:         cout << "After erasing Putin from the list: " << endl;
76:         contacts.remove(ContactItem("Vlad Putin", ""));
77:         displayAsContents(contacts);
78:
79:         return 0;
80:     }
```

### 输出

```
Sorting in alphabetical order via operator<:
Angelina Jolie: +1 745 641 314
Angi Merkel: +49 23456 5466
Bill Gates: +1 97 7897 8799 8
John Travolta: 91 234 4564 789
Oprah Winfrey: +1 7889 879 879
Vlad Putin: +7 6645 4564 797
```

```
Sorting in order of phone numbers via predicate:
Angelina Jolie: +1 745 641 314
Oprah Winfrey: +1 7889 879 879
Bill Gates: +1 97 7897 8799 8
Angi Merkel: +49 23456 5466
Vlad Putin: +7 6645 4564 797
John Travolta: 91 234 4564 789
```

```
After erasing Putin from the list:
Angelina Jolie: +1 745 641 314
Oprah Winfrey: +1 7889 879 879
Bill Gates: +1 97 7897 8799 8
Angi Merkel: +49 23456 5466
John Travolta: 91 234 4564 789
```

### 分析

首先，关注第 54 到 80 行中的 main()。第 56 行实例化一个 ContactItem 类型的地址簿条目列表。第 57 到 62 行用名人姓名和（虚构）电话号码填充此列表；第 56 行显示此初始顺序。第 67 行在没有谓词函数的情况下使用 list::sort()。在没有谓词的情况下，此排序函数会在 ContactItem 中查找运算符 <= 的存在，该运算符在第 36 到 39 行中定义。ContactItem::operators 帮助 list::sort() 按存储姓名的字母顺序对其元素进行排序（而不是基于电话号码或使用随机逻辑）。要基于电话号码对同一列表进行排序，你使用 list::sort() 并将二元谓词函数 SortOnPhoneNumber() 作为参数在第 71 行提供。该函数在第 48 到 52 行中实现，确保类型为 ContactItem 的输入参数基于电话号码而非姓名相互比较。因此，它帮助 list::sort() 基于名人的电话号码对名人列表进行排序，如输出所示。最后，第 76 行使用 list::remove() 从列表中删除一个名人联系人。你提供一个以名人姓名作为参数的对象；list::remove() 使用 ContactItem::operators== 将此对象与列表中的其他元素进行比较，该运算符在第 30 到 33 行中实现。如果姓名匹配，此运算符返回 true，帮助 list::remove() 决定匹配的标准应该是什么。

本示例演示了如何使用 STL 的链表模板版本来创建任何对象类型的列表，同时也展示了运算符和谓词的重要性。

## std::forward_list

与双向链表 std::list 不同，std::forward_list 是单向链表——也就是说，它只允许向一个方向进行迭代，如图 18.2 所示。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_511_0.png)

图 18.2 单向链表的可视化表示。

> **提示**
>
> 要使用 `std::forward_list`，你需要包含头文件 `<forward_list>`：
>
> `#include<forward_list>`

`forward_list` 的用法与 `list` 的用法类似，区别在于你只能向一个方向移动迭代器，并且有一个 `push_front()` 函数用于插入元素，但没有 `push_back()` 函数。当然，你始终可以使用 `insert()` 及其重载函数在给定位置插入元素。

清单 18.8 演示了 `forward_list` 类的一些函数。

### 输入

### 清单 18.8 使用 forward_list 进行基本插入和删除操作

```
0: #include<forward_list>
1: #include<iostream>
2: using namespace std;
3:
4: template <typename T>
5: void DisplayContents(const T& container)
6: {
7:   for(auto element = container.cbegin();
8:      element != container.cend();
9:      ++ element)
10:     cout << *element << ' ';
11:
12:   cout << endl;
13: }
```



int main()
{
    forward_list<int> flistIntegers{ 3, 4, 2, 2, 0 };
    flistIntegers.push_front(1);

    cout << "Contents of forward_list: " << endl;
    DisplayContents(flistIntegers);

    flistIntegers.remove(2);
    flistIntegers.sort();
    cout << "Contents after removing 2 and sorting: " << endl;
    DisplayContents(flistIntegers);

    return 0;
}

## 输出

Contents of forward_list:
1 3 4 2 0
Contents after removing 2 and sorting:
0 1 3 4

## 分析

如示例所示，forward_list 在功能上与 list 相似。由于 forward_list 不支持双向迭代，你可以对迭代器使用 operator++，但不能使用 operator--。本示例演示了在第 23 行使用 remove() 函数来移除所有值为 2 的元素。第 29 行演示了使用默认排序谓词（该谓词使用 std::less<>）的 sort()。

forward_list 的优势在于，由于它是单向链表，其内存消耗略低于 list（因为一个元素只需知道下一个元素，而不需要知道前一个元素）。

| **DO** | **DON'T** |
|---|---|
| **DO** 如果需要频繁插入或删除元素（尤其是在中间），请选择 `std::list` 而非 `std::vector`；因为 vector 需要调整其内部缓冲区大小以支持数组语义并导致昂贵的复制操作，而 list 只需链接或取消链接元素。 | **DON'T** 在两端插入或删除操作不频繁且中间没有插入或删除操作时，不要使用 list；在这些情况下，vector 或 deque 可能快得多。 |
| **DO** 请记住，你可以使用 `push_front()` 成员方法或 `push_back()` 成员方法分别在列表的开头或结尾插入元素。 | **DON'T** 如果你想对列表使用非默认条件的 `sort()` 或 `remove()`，请不要忘记提供谓词函数。 |
| **DO** 请记住，在将被收集到 STL 容器（如 list）中的类里实现 `<` 和 `==` 运算符，以提供默认的排序或移除谓词。 | **DON'T** 不要将 `clear()` 方法与 `empty()` 方法混淆；后者用于检查容器是否为空（如果为空则返回 `true`），且不会做任何更改。 |

DO 请记住，你可以始终通过使用 `list::size()` 方法来确定列表中的元素数量，这与其他任何 STL 容器类一样。

DO 请记住，你可以通过使用 `list::clear()` 方法来清空列表，这与其他任何 STL 容器类一样。

## 总结

本课讲解了 `list` 和 `forward list` 类函数的属性以及不同的列表操作。你了解了一些最有用的列表函数，并可以创建任何对象类型的列表。

## 问答

Q. 为什么 `list` 类提供 `sort()` 和 `remove()` 等成员函数？

A. STL `list` 类必须确保指向列表中元素的迭代器无论元素在列表中的位置如何，都应保持有效。虽然 STL 算法也可作用于 `list`，但 `list` 的成员函数确保了上述列表属性得到保障。

Q. 我正在使用类型为 `CAnimal` 的列表，它是一个类。`CAnimal` 应该定义哪些运算符，以便列表成员函数能够准确地对其进行操作？

A. 你必须为任何可在 STL 容器中使用的类提供默认比较运算符 `==` 和默认 `<` 运算符。

Q. 如何在以下行中将关键字 `auto` 替换为显式类型声明：

```
list<int> linkInts(10); // list of 10 integers
auto firstElement = linkInts.begin();
```

A. 你将用以下显式类型声明替换 `auto`：

```
list<int> linkInts(10); // list of 10 integers
list<int>::iterator firstElement = linkInts.begin();
```

## 工作坊

工作坊提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你有机会运用所学知识。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保你理解答案后再继续下一课。

## 测验

- 1. 与在开头或结尾插入项目相比，在 STL 列表对象中间插入项目是否会有性能损失？
- 2. 两个迭代器分别指向 STL 列表对象中的两个元素，然后在它们之间插入一个元素。这些迭代器是否会因插入操作而失效？
- 3. 如何清除 std::list 的内容？
- 4. 是否可以在列表中插入多个元素？

## 练习

- 1. 编写一个简短程序，接受用户输入的数字并将其插入列表顶部。
- 2. 使用简短程序演示：指向列表中某个元素的迭代器，即使在其前面插入了另一个元素（从而改变了前一元素的相对位置）后，仍然保持有效。
- 3. 编写一个程序，使用列表类的 insert() 函数将 vector 的内容插入 STL 列表中。
- 4. 编写一个程序，对字符串列表进行排序和反转。

## 第 19 课. STL set 和 multiset

标准模板库（STL）提供容器类，有助于频繁且快速的搜索。类 std::set 和 std::multiset 各包含一组已排序的元素，并能以对数复杂度查找元素。它们的无序对照体提供常数时间的插入和搜索功能。

本课包括

- STL set 和 multiset、无序 set 及无序 multiset 容器如何对你有用
- 元素的插入、移除和搜索
- 使用这些容器的优缺点

### STL Set 类简介

set 和 multiset 是有助于在存储键的容器中快速查找键的容器；也就是说，键是存储在一维容器中的值。set 和 multiset 之间的区别在于，后者允许重复项，而前者只能存储唯一值。

图 19.1 仅供演示，表明 set 可用于创建一组唯一名称，而 multiset 可用于允许集合中存在重复项。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_516_0.png)

字符串集合

字符串多重集

图 19.1 使用 set 和 multiset 表示名称集合的可视化表示。

为了便于快速搜索，STL 中 set 和 multiset 的内部实现类似于二叉树。这意味着插入到 set 或 multiset 中的元素在插入时会被排序，以便更快地查找。这也意味着，与 vector 不同（vector 中某个位置的元素可以被另一个元素替换），set 中给定位置的元素不能被一个值不同的新元素替换。这是因为 set 会根据新元素与内部树中元素的值的关系，将其放置在潜在不同的位置。

### 提示

要使用类 `std::set` 或类 `std::multiset`，请包含头文件 `<set>`：

```
#include <set>
```

### 基本 STL set 和 multiset 操作

STL `set` 和 `multiset` 是模板类，在使用其任何成员函数之前需要先实例化。

### 实例化 std::set 对象

实例化某种类型的 set 或 multiset 需要为该类型对模板类 `std::set` 或 `std::multiset` 进行特化：

```
std::set<int> setInts;
std::multiset<int> msetInts;
```

要定义包含类 `Tuna` 对象的 set 或 multiset，你将编写以下代码：

```
std::set<Tuna> tunaSet;
std::multiset<Tuna> tunaMSet;
```

你将像这样声明一个指向 set 或 multiset 中元素的迭代器：

```
std::set<int>::const_iterator element;
std::multiset<int>::const_iterator element;
```

如果你需要一个可用于修改值或调用非 `const` 函数的迭代器，则使用 `iterator` 而非 `const_iterator`。

由于 `set` 和 `multiset` 都是在插入时对元素进行排序的容器，因此在你未提供排序条件时，它们使用默认谓词 `std::less`。这确保了 set 包含按升序排列的元素。

你通过使用 `operator()` 来创建一个二元排序谓词，以定义一个类，该类接受 set 中包含的类型的两个值作为输入，并根据条件返回 `true`。这样一个按降序排序的排序谓词如下：



```
// used as a template parameter in set / multiset instantiation
template <typename T>
struct SortDescending
{
    bool operator()(const T& lhs, const T& rhs) const
    {
        return (lhs > rhs);
    }
};
```

然后在 set 或 multiset 实例化中提供此谓词，如下所示：

```
// set and multiset of integers (using sort predicate)
set<int, SortDescending<int>> setInts;
multiset<int, SortDescending<int>> msetInts;
```

除这些变体之外，您还可以创建一个从另一个 set 或 multiset 复制的 set 或 multiset，或通过提供的范围进行复制，如清单 19.1 所示。

### Input

### 清单 19.1 使用 set 和 multiset 的不同实例化技术

```
0: #include <set>
1:
2: // used as a template parameter in set / multiset instantiation
3: template <typename T>
4: struct SortDescending
5: {
6:     bool operator()(const T& lhs, const T& rhs) const
7:     {
8:         return (lhs > rhs);
9:     }
10: };
11:
12: int main()
13: {
14:     using namespace std;
15:
16:     // a simple set or multiset of integers (using default sort predicate)
17:     set<int> setInts1;
18:     multiset<int> msetInts1;
19:
20:     // set and multiset instantiated given a user-defined sort predicate
21:     set<int, SortDescending<int>> setInts2;
22:     multiset<int, SortDescending<int>> msetInts2;
24: // creating one set from another, or part of another container
25: set<int> setInts3(setInts1);
26: multiset<int> msetInts3(setInts1.cbegin(), setInts1.cend());
27:
28: return 0;
29: }
```

### 输出

此代码片段不产生任何输出

### 分析

此程序不产生任何输出，但演示了针对 `int` 类型特化的 `set` 和 `multiset` 的各种实例化技术。在第 17 行和第 18 行中，您可以看到最简单的形式，其中除了类型之外的模板参数已被忽略，因此采用了默认排序谓词，如在 `struct`（或 `class`）`std::less<>` 中实现。如果您想覆盖默认排序，则需要指定一个谓词，如在第 3 至 10 行中定义并在 `main()` 的第 21 行和第 22 行中使用的那些谓词。此谓词确保排序为降序（默认情况下为升序）。最后，第 25 行和第 26 行展示了实例化技术，其中一个 set 是另一个 set 的副本，而 multiset 则从从某个 set 获取的一系列值中实例化（但也可以是 vector 或 list，或基于任何通过 `cbegin()` 和 `cend()` 通过迭代器描述边界的 STL 容器类）。

## 在 Set 或 Multiset 中插入元素

大多数 `set` 和 `multiset` 函数的工作方式相似。它们接受相似的参数并返回相似的值类型。例如，您可以通过使用成员函数 `insert()` 在两种容器中插入元素，该函数接受要插入的值或从另一个容器获取的范围，如下所示：

```
setInts.insert(-1);
msetInts.insert(setInts.begin(), setInts.end());
```

清单 19.2 演示了在这些容器中插入元素。

### Input

### 清单 19.2 在 STL `set` 和 `multiset` 容器中插入元素

```
0: #include <set>
1: #include <iostream>
2: using namespace std;
3:
4: template <typename T>
5: void DisplayContents(const T& container)
6: {
7: for(auto element = container.cbegin();
8:     element != container.cend();
9:     ++element)
10:     cout << *element << ' ';
11:
12:     cout << endl;
13: }
14:
15: int main()
16: {
17:     set<int> setInts{ 202, 151, -999, -1 };
18:     setInts.insert(-1); // duplicate
19:     cout << "Contents of the set: " << endl;
20:     DisplayContents(setInts);
21:
22:     multiset<int> msetInts;
23:     msetInts.insert(setInts.begin(), setInts.end());
24:     msetInts.insert(-1); // duplicate
25:
26:     cout << "Contents of the multiset: " << endl;
27:     DisplayContents(msetInts);
28:
29:     cout << "Number of instances of '-1' in the multiset are: ";
30:     cout << msetInts.count(-1) << "'" << endl;
31:
32:     return 0;
33: }
```

### 输出

set 的内容：
-999 -1 151 202
multiset 的内容：
-999 -1 -1 151 202
multiset 中 '-1' 的实例数为：'2'

### 分析

第 4 至 13 行包含通用模板函数 DisplayContents()，您在 Lesson 17，“STL 动态数组类”和 Lesson 18，“STL list 和 forward_list”中也见过此函数。此函数将 STL 容器的内容写入控制台或屏幕。如您已知，第 17 行和第 22 行分别实例化一个 set 和一个 multiset，前者使用列表初始化语法。第 18 行和第 24 行尝试在 set 和 multiset 容器中插入重复值。第 23 行演示了如何使用 insert() 将 set 的内容插入 multiset，在此示例中是将 setInts 的内容插入 msetInts。输出表明 multiset 能够保存多个值，而 set 不能。第 30 行演示了 multiset::count() 成员函数，该函数返回 multiset 中持有特定值的元素数量。

> **提示**
> 
> 使用 multiset::count() 查找 multiset 中具有与作为参数提供给此函数的值相同的值的元素数量。

## 在 STL set 或 multiset 容器中查找元素

像 set、multiset 和 multimap 这样的关联容器具有 find()——一种成员函数，它使您可以根据键查找值：

```
auto elementFound = setInts.find(-1);

// Check if found...
if(elementFound != setInts.end())
    cout << "Element " << *elementFound << " found!" << endl;
else
    cout << "Element not found in set!" << endl;
```

find() 的用法在清单 19.3 中演示。对于允许具有相同值的多个元素的 multiset，此函数查找与提供的键匹配的第一个值。

### Input

### 清单 19.3 使用 find 成员函数

```
#include <set>
#include <iostream>

using namespace std;

int main()
{
    set<int> setInts { 43, 78, -1, 124 };

    // Display contents of the set to the screen
    for(auto element = setInts.cbegin();
        element != setInts.cend();
        ++ element)
        cout << *element << endl;

    // Try finding an element
    auto elementFound = setInts.find(-1);
17: // Check if found...
18: if(elementFound != setInts.end())
19: cout << "Element " << *elementFound << " found!" << endl;
20: else
21: cout << "Element not found in set!" << endl;
22:
23: // finding another
24: auto anotherFind = setInts.find(12345);
25:
26: // Check if found...
27: if(anotherFind != setInts.end())
28: cout << "Element " << *anotherFind << " found!" << endl;
29: else
30: cout << "Element 12345 not found in set!" << endl;
31:
32: return 0;
33: }
```

### 输出

-1
43
78
124
找到元素 -1！
在 set 中未找到元素 12345！

### 分析

第 15 至 21 行展示了 find() 成员函数的用法。find() 返回一个迭代器，需要将其与 end() 进行比较，如第 18 行所示，以验证是否找到了元素。如果迭代器有效，您可以使用 *elementFound 访问它指向的值。

> **注意**
> 清单 19.3 中的示例对于 multiset 也同样适用；也就是说，如果第 6 行是 multiset 而不是 set，则不会更改应用程序的工作方式。multiset 可能在相邻位置保存多个相同值的元素，您可以使用 find() 返回的迭代器访问它们，并将其前进 count() - 1 次以访问具有特定值的所有元素。成员方法 count() 在清单 19.2 中已演示。

## 在 STL set 或 multiset 容器中擦除元素

像 `set` 和 `multiset` 或 `map` 和 `multimap` 这样的关联容器具有 `erase()`——一种成员方法，它允许您根据键删除值：

```
setObj.erase(key);
```

`erase()` 函数的另一种形式允许删除给定指向它的迭代器的特定元素：

```
setObj.erase(element);
```

您可以使用提供边界的迭代器从 set 或 multiset 中擦除一系列元素：

```
setObj.erase(iLowerBound, iUpperBound);
```

清单 19.4 演示了使用 `erase()` 从 set 或 multiset 中删除元素。

### Input

### 清单 19.4 在 Multiset 上使用 erase() 成员函数

```
0: #include <set>
1: #include <iostream>
2: using namespace std;
3:
4: template <typename T>
5: void DisplayContents(const T& Input)
6: {
7:   for(auto element = Input.cbegin();
8:     element != Input.cend();
9:     ++ element)
10:    cout << *element << ' ';
11:
12:  cout << endl;
13: }
14:
15: typedef multiset<int> MSETINT;
16:
17: int main()
18: {
19:   MSETINT msetInts{ 43, 78, 78, -1, 124 };
20:
21:   cout << "multiset contains " << msetInts.size() << " elements: ";
22:   DisplayContents(msetInts);
23:
24:   cout << "\nEnter a number to erase from the set: ";
25:   int input = 0;
```





```cpp
26: cin >> input;
27:
28: cout << "Erasing " << msetInts.count(input);
29: cout << " instances of value " << input << endl;
30:
31: msetInts.erase(input);
32:
33: cout << "multiset now contains " << msetInts.size() << " elements:" << endl;
34: DisplayContents(msetInts);
35:
36: return 0;
37: }
```

## Output

multiset 包含 5 个元素：-1 43 78 78 124
输入要从集合中删除的数字：78
正在删除值为 78 的 2 个实例
multiset 现在包含 3 个元素：-1 43 124

## Analysis

注意第 15 行中 `typedef` 的用法。第 28 行演示了使用 `count()` 来确定具有特定值的元素的数量。实际的擦除发生在第 31 行，它删除与用户输入的特定数字匹配的所有元素。

## Tip

> 成员函数 `erase()` 是重载的。如清单 19.4 所示，使用值调用时，它会删除所有等于该值的元素。使用迭代器调用时（例如由 `find()` 操作返回的迭代器），它会删除该单个元素，如下所示：
> 
> ```cpp
> MSETINT::iterator elementFound = msetInts.find(numberToErase);
> if(elementFound != msetInts.end())
>     msetInts.erase(elementFound);
> else
>     cout << "Element not found!" << endl;
> ```
> 
> 你也可以使用 `erase()` 从 multiset 中删除一组值：
> 
> ```cpp
> MSETINT::iterator elementFound = msetInts.find(valueToErase);
> if(elementFound != msetInts.end())
>     msetInts.erase(msetInts.begin(), elementFound);
> ```
> 
> 此代码片段从开头删除到值为 valueToErase 的元素（不包括后者）。`set` 和 `multiset` 都可以通过成员函数 `clear()` 清空其内容。

现在你已经了解了基本 `set` 和 `multiset` 函数的概览，是时候回顾一个使用此容器类的实际应用示例了。清单 19.5 展示了基于菜单的电话簿的最简单实现，使用户能够插入姓名和电话号码、查找它们、删除它们并全部显示。

## 清单 19.5 包含 STL `set`、`find()` 和 `erase()` 的电话簿

```cpp
0: #include <set>
1: #include <iostream>
2: #include <string>
3: using namespace std;
4:
5: template <typename T>
6: void DisplayContents(const T& container)
7: {
8:    for(auto iElement = container.cbegin();
9:         iElement != container.cend();
10:        ++iElement)
11:       cout << *iElement << endl;
12:
13:    cout << endl;
14: }
15:
16: struct ContactItem
17: {
18:    string name;
19:    string phoneNum;
20:    string displayAs;
21:
22:    ContactItem(const string& nameInit, const string & phone)
23:    {
24:       name = nameInit;
25:       phoneNum = phone;
26:       displayAs = (name + ": " + phoneNum);
27:    }
28: }
29: // used by set::find() given contact list item
30: bool operator ==(const ContactItem& itemToCompare) const
31: {
32: return(itemToCompare.name == this->name);
33: }
34:
35: // used to sort
36: bool operator <(const ContactItem& itemToCompare) const
37: {
38: return(this->name < itemToCompare.name);
39: }
40:
41: // Used in DisplayContents via cout
42: operator const char*() const
43: {
44: return displayAs.c_str();
45: }
46: };
47:
48: int main()
49: {
50: set<ContactItem> setContacts;
51: setContacts.insert(ContactItem("Oprah Winfrey", "+1 7889 879 879"));
52: setContacts.insert(ContactItem("Bill Gates", "+1 97 7897 8799 8"));
53: setContacts.insert(ContactItem("Angi Merkel", "+49 2345 5466"));
54: setContacts.insert(ContactItem("Vladimir Putin", "+7 6645 4564 797"));
55: setContacts.insert(ContactItem("John Travolta", "+91 234 4564 789"));
56: setContacts.insert(ContactItem("Angelina Jolie", "+1 745 641 314"));
57: DisplayContents(setContacts);
58:
59: cout << "Enter a name you wish to delete: ";
60: string inputName;
61: getline(cin, inputName);
62:
63: auto contactFound = setContacts.find(ContactItem(inputName, ""));
64: if(contactFound != setContacts.end())
65: {
66: setContacts.erase(contactFound);
67: cout << "Displaying contents after erasing " << inputName << endl;
68: DisplayContents(setContacts);
69: }
70: else
71: cout << "Contact not found" << endl;
72:
73: return 0;
}
```

## Output

```
Angelina Jolie: +1 745 641 314
Angi Merkel: +49 2345 5466
Bill Gates: +1 97 7897 8799 8
John Travolta: +91 234 4564 789
Oprah Winfrey: +1 7889 879 879
Vladimir Putin: +7 6645 4564 797

Enter a name you wish to delete: John Travolta
Displaying contents after erasing John Travolta
Angelina Jolie: +1 745 641 314
Angi Merkel: +49 2345 5466
Bill Gates: +1 97 7897 8799 8
Oprah Winfrey: +1 7889 879 879
Vladimir Putin: +7 6645 4564 797
```

## Analysis

此示例与清单 18.7 类似，后者按字母顺序对 `std::list` 进行了排序；然而，对于 `std::set`，排序发生在插入时。如这里的输出所示，你不需要调用任何函数来确保集合中的元素已排序，因为它们在插入时使用运算符 `<` 进行排序，该运算符在第 36 至 39 行中实现。你给用户提供了删除条目的选择，第 63 行演示了调用 `find()` 来定位该条目，该条目在第 66 行使用 `erase()` 删除。

## Tip

此电话簿实现基于 STL `set` 类，因此不允许包含相同值的多个条目。如果你需要目录实现允许存储两个同名的人，则应改用 STL `multiset` 类。如果 `setContacts` 是 multiset，清单 19.5 中的代码仍然可以正确工作。为了进一步利用 `multiset` 类存储相同值多个条目的功能，你可以使用 `count()` 成员函数来确定持有特定值的项目数量。

## 使用 STL set 和 multiset 的优缺点

STL `set` 和 `multiset` 类在需要频繁查找的应用中提供显著优势，因为它们的内容是排序的，因此查找项目更快。然而，为了提供这一优势，容器需要在插入时对元素进行排序。由于元素已排序，插入元素会产生开销；如果你需要频繁使用 `find()` 等功能和函数，这种开销可能是一种值得的折中。

`find()` 利用内部二叉树结构。这种排序的二叉树结构相对于 vector 等顺序容器，带来了另一个隐式劣势。在 vector 中，迭代器（例如由 `std::find()` 操作返回）指向的元素可以被新值覆盖。然而，在 set 中，元素由 `set` 类根据各自的值进行排序，因此绝不应使用迭代器覆盖元素，即使在编程上可行也不应如此。

## STL 哈希集合实现：std::unordered_set 和 std::unordered_multiset

STL `std::set` 和 `std::multiset` 基于 `std::less<T>` 或提供的谓词对元素（同时也是键）进行排序。在排序容器中搜索比在未排序容器（如 vector）中搜索更快，且 `std::sort()` 提供对数复杂度。这意味着在 set 中查找元素所花费的时间与 set 中元素数量不成正比，而是与元素数量的对数成正比。因此，平均而言，在包含 10,000 个元素的 set 中搜索所需的时间大约是包含 100 个元素的 set 的两倍（因为 100^2 = 10,000，或 log(10000) = 2 × log(100））。

然而，相对于未排序容器（其中搜索时间与元素数量成正比）的这种显著性能提升有时仍然不够。程序员和数学家同样寻求常数时间插入和排序可能性，其中一种方法使用基于哈希的实现，其中哈希函数用于确定排序索引。插入到哈希 set 中的元素首先由哈希函数评估，该函数生成一个唯一索引，即元素所放置的 `bucket` 的索引。

STL 提供的哈希 set 变体是容器类 `std::unordered_set`。

> 提示
> 
> 要使用 STL `std::unordered_set` 或 `std::unordered_multiset` 容器，请包含
> 
> ```cpp
> #include<unordered_set>
> ```

与使用 `std::set` 相比，使用此类并没有太大变化：

```cpp
// instantiation:
unordered_set<int> usetInt;

// insertion of an element
usetInt.insert(1000);

// find():
```





```cpp
auto elementFound = usetInt.find(1000);

if(elementFound != usetInt.end())
    cout << *elementFound << endl;
```

然而，`unordered_set` 一个非常重要的特性是可用的哈希函数，它负责决定排序顺序：

```cpp
unordered_set<int>::hasher HFn = usetInt.hash_function();
```

是否使用 `std::unordered_set` 或 `std::set`，最好是在模拟涉及与现实世界使用高度相似的操作和数据量的场景后，对相应容器的性能进行测量后再做决定。清单 19.6 演示了 `std::unordered_set` 提供的一些常用方法。

### 输入

### 清单 19.6 std::unordered_set 和 insert()、find()、size()、max_bucket_count()、load_factor() 和 max_load_factor() 的使用

```cpp
#include<unordered_set>
#include <iostream>
using namespace std;

template <typename T>
void DisplayContents(const T& cont)
{
   cout << "Unordered set contains: ";
   for(auto element = cont.cbegin();
        element != cont.cend();
       ++ element)
      cout << *element << ' ';

   cout << endl;

   cout << "Number of elements, size() = " << cont.size() << endl;
   cout << "Bucket count = " << cont.bucket_count() << endl;
   cout << "Max load factor = " << cont.max_load_factor() << endl;
   cout << "Load factor: " << cont.load_factor() << endl << endl;
}

int main()
{
  unordered_set<int> usetInt{ 1, -3, 2017, 300, -1, 989, -300, 9 };
  DisplayContents(usetInt);
  usetInt.insert(999);
  DisplayContents(usetInt);

  cout << "Enter int you want to check for existence in set: ";
  int input = 0;
  cin >> input;
  auto elementFound = usetInt.find(input);

  if(elementFound == usetInt.end())
      cout << *elementFound << " not found in set" << endl;
  else
      cout << input << " not available in set" << endl;

  return 0;
}
```

### 输出

Unordered set contains: 9 1 -3 989 -1 2017 300 -300
Number of elements, size() = 8
Bucket count = 8
Max load factor = 1
Load factor: 1

Unordered set contains: 9 1 -3 989 -1 2017 300 -300 999
Number of elements, size() = 9
Bucket count = 64
Max load factor = 1
Load factor: 0.140625

Enter int you want to check for existence in set: -300
-300 found in set

### 分析

不同的编译器或不同版本的 STL 可能会产生略有不同的输出。清单 19.6 中的代码创建一个整数的无序集合；在第 23 行使用列表初始化向其中插入值；然后显示内容，包括由 max_bucket_count()、load_factor() 和 max_load_factor() 方法提供的统计信息，如第 15 至 18 行所示。输出表明桶计数最初为八，容器中有八个元素，导致负载因子为 1，这与最大负载因子相同。当第九个元素插入无序集合时，集合会自行重组，创建 64 个桶，并重新创建哈希表；负载因子降低。main() 中的其余代码演示了在无序集合中查找元素的语法与在集合中类似；find() 返回一个迭代器，需要在使用前检查 find() 是否成功，如第 33 行所示。

### 注意

哈希通常用于哈希表中，根据键查找值。请参见第 20 课“STL map 和 multimap”中关于 `std::unordered_map` 的部分，该部分描述了 `std::unordered_map`——哈希表的 STL 实现。

| DO | DON'T |
| :--- | :--- |
| DO 记住 STL `set` 和 `multiset` 容器针对涉及频繁搜索的情况进行了优化。 | DON'T 忘记为可以收集在 `set` 或 `multiset` 等容器中的类编程 `<` 和 `==` 运算符。前者成为排序谓词，后者用于 `std::find()` 等函数。 |
| DO 记住 `std::multiset` 允许多个相同值的元素（键），而 `std::set` 仅允许唯一值。 | |
| DO 使用 `multiset::count(value)` 查找特定值的元素数量。 | DON'T 在频繁插入且搜索不频繁的场景中使用 `std::set` 或 `std::multiset`。`std::vector` 或 `std::list` 通常更适合此类情况。 |
| DO 记住 `set::size()` 或 `multiset::size()` 查找容器中的元素数量。 | |

## 总结

在本课中，您了解了使用 STL `set` 和 `multiset` 类、它们的重要成员函数及其特性。您还看到了它们在编程简单基于菜单的电话目录中的应用，该目录具有搜索和擦除功能。

## 问答

问：我该如何声明一组整数，使其按降序大小排序和存储？

答：`set<int>` 是一组整数。它采用默认排序谓词 `std::less<>` 以升序大小对项目进行排序，也可以表示为 `set<int, less<int>>`。要按降序大小排序，请将集合定义为 `set<int, greater<int>>`。

问：如果在一组字符串中，我将字符串 "Jack" 插入两次，会发生什么？

答：集合不打算用于包含非唯一值，字符串集合将只包含 "Jack" 的一个实例。

问：在前面的示例中，如果我想要两个 "Jack" 实例，我需要更改什么？

答：按设计，集合仅保留唯一值。您需要将容器选择更改为 multiset。

问：哪个 `multiset` 成员函数返回容器中特定值的项目计数？

答：`count(value)` 是感兴趣的函数。

问：我使用 `find()` 函数在集合中找到了一个元素，并有一个指向它的迭代器。我会使用此迭代器更改所指向的值吗？

答：某些 STL 实现可能允许用户通过例如 `find()` 返回的迭代器更改集合中元素的值。然而，这不是正确的做法。指向集合中元素的迭代器应作为 `const` 迭代器使用——即使 STL 实现未将其强制为如此。

## 工作坊

工作坊提供测验问题，以帮助您巩固对所涵盖材料的理解，并提供练习，让您获得使用所学知识的经验。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保您理解答案后再继续下一课。

## 测验

- 1. 您将一组整数声明为 `set<int>`。哪个函数提供排序条件？

- 2. 您在哪里可以找到 multiset 中的重复元素？

- 3. 哪个 `get` 或 `multiset` 函数提供容器中的元素数量？

## 练习

- 1. 扩展本课中的电话目录示例，根据电话号码查找人的姓名。（提示：调整 `<` 和 `==` 运算符，并确保项目根据电话号码进行排序和比较。）

- 2. 定义一个 multiset 来存储输入的单词及其含义；也就是说，使 multiset 充当词典。（提示：multiset 应该是一个包含两个字符串的结构：单词及其含义。）

- 3. 通过一个简单的程序演示，集合不能接受重复条目，而 multiset 可以。

## 第 20 课. STL map 和 multimap

标准模板库 (STL) 支持容器类，有助于需要频繁和快速搜索的应用程序。

本课涵盖

- STL map 和 multimap、unordered map 和 unordered multimap 容器如何对您有用
- 插入、删除和搜索元素
- 提供自定义排序谓词
- 哈希表工作原理的基础

### STL Map 类简介

map 和 multimap 是键/值对容器，允许基于键进行查找，如图 20.1 所示。





![](img/bfe1e10d2bf69f8a8d1489d0304183e2_535_0.png)

图 20.1 键值对容器的可视化说明，每个容器包含一个键和一个值。

map 和 multimap 的区别在于，后者允许重复项，而前者只能存储具有唯一键的键值对。

为了便于快速搜索，STL 中 map 和 multimap 的内部实现类似于二叉树。这意味着插入到 map 或 multimap 中的元素在插入时会被排序。

这也意味着，与 vector 不同（在 vector 中，某个位置的元素可以被另一个元素替换），map 中给定位置的元素不能被不同值的新元素替换。这是因为 map 理想情况下希望将其放置在可能不同的位置，以符合其值与内部树中元素的相对关系。

> **提示**
> 
> 要使用类 `std::map` 或 `std::multimap`，请包含头文件：
> 
> ```cpp
> #include <map>
> ```

## 基本 std::map 和 std::multimap 操作

STL map 和 multimap 是模板类，在使用其任何成员函数之前需要先实例化。

## 实例化 std::map 或 std::multimap

为整数键和字符串值实例化 map 或 multimap，需要对模板类 std::map 或 std::multimap 进行特化。map 类的模板实例化需要程序员指定键类型、值类型，以及可选的谓词（该谓词帮助 map 类在插入时对元素进行排序）。因此，典型的 map 实例化语法如下：

```
#include <map>
using namespace std;
...
... <keyType, valueType, Predicate=std::less <keyType>> mapObj;
multimap <keyType, valueType, Predicate=std::less <keyType>> mmapObj;
```

因此，第三个模板参数是可选的。当你只提供键类型和值类型而忽略第三个模板参数时，std::map 和 std::multimap 默认使用类 std::less<> 来定义排序标准。因此，将整数映射到字符串的 map 或 multimap 如下所示：

```
std::map<int, string> mapIntToStr;
std::multimap<int, string> mmapIntToStr;
```

清单 20.1 更详细地说明了实例化技术。

## 清单 20.1 实例化将 int 键映射到 string 值的 map 和 multimap 对象

### 输入

```
#include<map>
#include<string>

template<typename KeyType>
struct ReverseSort
{
  bool operator()(const KeyType& key1, const KeyType& key2) const
  {
    return(key1 > key2);
  }
};

int main()
{
  using namespace std;

  // map and multimap key of type int to value of type string
  map<int, string> mapIntToStr1;
  multimap<int, string> mmapIntToStr1;

  // map and multimap constructed as a copy of another
  map<int, string> mapIntToStr2(mapIntToStr1);
  multimap<int, string> mmapIntToStr2(mmapIntToStr1);

  // map and multimap constructed given a part of another map or mult
  map<int, string> mapIntToStr3(mapIntToStr1.cbegin(),
                                mapIntToStr1.cend());

  multimap<int, string> mmapIntToStr3(mmapIntToStr1.cbegin(),
                                      mmapIntToStr1.cend());

  // map and multimap with a predicate that inverses sort order
  map<int, string, ReverseSort<int> > mapIntToStr4
    (mapIntToStr1.cbegin(), mapIntToStr1.cend());

  multimap<int, string, ReverseSort<int> > mmapIntToStr4
    (mapIntToStr1.cbegin(), mapIntToStr1.cend());

  return 0;
}
```

### 输出

此代码片段不产生任何输出。

### 分析

此示例演示了实例化，并且不产生任何输出。请关注第 12 到 39 行的 `main()`。将整数键映射到字符串值的最简单 map 和 multimap 可见于第 17 和 18 行。第 25 到 28 行演示了如何创建以另一个容器中的值范围作为输入初始化的 map 或 multimap。第 31 到 36 行演示了如何使用自定义排序标准实例化 map 或 multimap。请注意，默认排序（在之前的实例化中）使用 `std::less<>`，它按递增顺序对元素进行排序。如果你想更改此行为，请提供一个谓词，该谓词是实现 `operator()` 的 `class` 或 `struct`。这样的谓词 `struct ReverseSort` 在第 3 到 10 行，并已在第 32 行的 map 实例化和第 35 行的 multimap 实例化中使用。

## 在 STL Map 或 Multimap 中插入元素

大多数函数在 multimap 中的工作方式与在 map 中的工作方式非常相似。它们接受类似的参数并返回类似的值类型。你可以使用 `insert` 成员函数在两种容器中插入元素：

```
std::map<int, std::string> mapIntToStr;
// insert pair of key and value using make_pair function
mapIntToStr.insert(make_pair(-1, "Minus One"));
```

由于这两个容器以键值对的形式维护元素，你也可以直接提供一个初始化为要插入的键和值的 `std::pair`：

```
mapIntToStr.insert(pair<int, string>(1000, "One Thousand"));
```

或者，你可以使用类似数组的语法进行插入，这看起来非常用户友好，并通过下标运算符（[]）支持：

```
mapIntToStr[1000000] = "One Million";
```

你还可以将 multimap 实例化为 map 的副本：

```
std::multimap<int, std::string> mmapIntToStr(mapIntToStr.begin(),
mapIntToStr.cend());
```

清单 20.2 演示了使用 insert() 的重载和通过 [] 运算符的数组语义在 map 和 multimap 容器中插入元素的各种方法。

## 清单 20.2 使用 insert() 的重载和通过 [] 运算符的数组语义在 map 和 multimap 容器中插入元素

### 输入

```
#include <map>
#include <iostream>
#include <string>

using namespace std;

// Type-define the map and multimap definition for easy readability
typedef map <int, string> MAP_INT_STRING;
typedef multimap <int, string> MMAP_INT_STRING;

template <typename T>
void DisplayContents(const T& cont)
{
for(auto element = cont.cbegin();
element != cont.cend();
++element)
cout << element->first << " ->" << element->second << endl;

cout << endl;
}

int main()
{
MAP_INT_STRING mapIntToStr;

// Insert key-value pairs into the map using value_type
mapIntToStr.insert(MAP_INT_STRING::value_type(3, "Three"));

// Insert a pair using function make_pair
mapIntToStr.insert(make_pair(-1, "Minus One"));

// Insert a pair object directly
mapIntToStr.insert(pair<int, string>(1000, "One Thousand"));

// Use an array-like syntax for inserting key-value pairs
mapIntToStr[1000000] = "One Million";

cout << "The map contains " << mapIntToStr.size();
cout << " key-value pairs. They are: " << endl;
DisplayContents(mapIntToStr);

// instantiate a multimap that is a copy of a map
MMAP_INT_STRING mmapIntToStr(mapIntToStr.cbegin(),
mapIntToStr.cend());

// The insert function works the same way for multimap too
// A multimap can store duplicates - insert a duplicate
mmapIntToStr.insert(make_pair(1000, "Thousand"));

cout << endl << "The multimap contains " << mmapIntToStr.size();
cout << " key-value pairs. They are: " << endl;
DisplayContents(mmapIntToStr);

// The multimap can return number of pairs with same key
cout << "The number of pairs in the multimap with 1000 as their key";
cout << mmapIntToStr.count(1000) << endl;
return 0;
}
```

### 输出

该映射包含 4 个键值对，如下：
-1 -> Minus One
3 -> Three
1000 -> One Thousand
1000000 -> One Million

该多重映射包含 5 个键值对，如下：
-1 -> Minus One
3 -> Three
1000 -> One Thousand
1000 -> Thousand
1000000 -> One Million

键为 1000 的多重映射中的键值对数量：2

### 分析

请注意如何在第 7 和 8 行将 `typedef` 与 `map` 和 `multimap` 的模板实例化一起使用。你可以这样做来使代码看起来更简单（并减少由模板语法引起的混乱）。第 10 到 19 行是为 `map` 和 `multimap` 调整的 `DisplayContents()` 的一种形式，其中迭代器用于访问 first（表示键）和 second（表示值）。第 26 到 32 行演示了使用方法 `insert()` 的重载变体将键值对插入 `map` 的不同方式。第 35 行演示了如何通过运算符 `[]` 使用数组语义在 map 中插入元素。请注意，这些插入机制对 multimap 同样有效，如在第 47 行所示，你在其中向 multimap 插入了一个重复项。有趣的是，multimap 被初始化为 map 的副本，如在第 42 和 43 行所示。输出演示了两个容器如何自动将输入的键值对按键的升序排序。输出还演示了 multimap 可以存储两个具有相同键的键值对（在此例中为 1000）。第 55 行演示了使用 `multimap::count()` 来确定容器中具有提供键的元素数量。

## 在 STL map 容器中查找元素

关联容器（如 `map` 和 `multimap`）具有成员函数 `find()`，



这使得你可以根据键查找值。`find()` 操作的结果始终是一个迭代器：

```
multimap<int, string>::const_iterator pairFound = mapIntToStr.find(key);
```

你会先检查此迭代器以确认 `find()` 是否成功，然后使用它来访问找到的值：

```
if(pairFound != mapIntToStr.end())
{
    cout << "Key " << pairFound->first << " points to Value: ";
    cout << pairFound->second << endl;
}
else
    cout << "Sorry, pair with key " << key << " not in map" << endl;
```

### 提示

可以使用关键字 `auto` 简化迭代器声明：

```
auto pairFound = mapIntToStr.find(key);
```

编译器会通过推断 `map::find()` 的声明返回值来自动确定迭代器的类型。

清单 20.3 中的示例演示了 `multimap::find()` 的用法。

### 输入

### 清单 20.3 使用 find() 成员函数在 map 容器中定位键/值对

```
#include <map>
#include <iostream>
#include <string>
using namespace std;

template <typename T>
void DisplayContents(const T& cont)
{
  for(auto element = cont.cbegin();
      element != cont.cend();
     ++ element)
    cout << element->first << " --> " << element->second << endl;
  cout << endl;
}

int main()
{
    map<int, string> mapIntToStr;
    mapIntToStr.insert(make_pair(3, "Three"));
    mapIntToStr.insert(make_pair(45, "Forty Five"));
    mapIntToStr.insert(make_pair(-1, "Minus One"));
    mapIntToStr.insert(make_pair(1000, "Thousand"));

    cout << "The multimap contains " << mapIntToStr.size();
    cout << " key-value pairs. They are: " << endl;
    // Print the contents of the map to the screen
    DisplayContents(mapIntToStr);

    cout << "Enter the key you wish to find: ";
    int key = 0;
    cin >> key;
    auto pairFound = mapIntToStr.find(key);
    if(pairFound != mapIntToStr.end())
    {
        cout << "Key " << pairFound->first << " points to Value: ";
        cout << pairFound->second << endl;
    }
    else
        cout << "Sorry, pair with key " << key << " not in map\n";
    return 0;
}
```

### 输出

第一次运行：

multimap 包含 4 个键值对。它们是：
-1 -> Minus One
3 -> Three
45 -> Forty Five
1000 -> Thousand

输入你想查找的键：45
键 45 指向的值为：Forty Five

下一次运行（其中 `find()` 未找到匹配的键）：

```
The multimap contains 4 key-value pairs. They are:
-1 -> Minus One
3 -> Three
45 -> Forty Five
1000 -> Thousand
```

输入你想查找的键：2011

抱歉，键为 2011 的对不在 map 中

### 分析

main() 中的第 20 至 23 行使用示例键值对填充 map，每个键值对将整数键映射到字符串值。当用户提供用于查找 map 的键时，第 35 行使用 `find()` 函数在 map 中查找提供的键。`map::find()` 始终返回一个迭代器，将此迭代器与 `end()` 进行比较以检查 `find()` 操作是否成功总是明智的，如第 36 行所示。如果迭代器确实有效，你可以使用成员 `second` 访问值，如第 39 行所示。在第二次运行中，你输入了一个不在 map 中表示的键 2011，并向用户显示一条错误消息。

### 注意

> 不要在先检查返回的迭代器是否成功之前，使用 `find()` 操作的结果。

## 在 STL multimap 容器中查找元素

如果清单 20.3 显示了一个 multimap 容器，这意味着容器可能包含具有相同键的多个键值对，你需要找到对应于重复键的值。因此，在 multimap 的情况下，你使用 `multimap::count()` 来查找对应于键的值的数量，并递增迭代器以访问这些值：

```
auto pairFound = mmapIntToStr.find(key);
// Check if find() succeeded
if (pairFound != mmapIntToStr.end())
{
    // Find the number of pairs that have the same supplied key
    size_t numPairsInMap = mmapIntToStr.count(1000);
    for(size_t counter = 0;
        counter < numPairsInMap; // stay within bounds
        ++ counter)
    {
        cout << "Key: " << pairFound->first; // key
        cout << ", Value [" << counter << "] = ";
        cout << pairFound->second << endl; // value
        ++ pairFound;
    }
}
else
cout << "Element not found in the multimap";
```

## 从 STL map 或 multimap 容器中擦除元素

map 和 multimap 都有一个名为 erase() 的成员函数，用于从容器中删除元素。erase() 以键作为参数调用，以删除具有特定键的所有键值对：

```
mapObject.erase(key);
```

erase() 函数的另一种形式允许删除特定元素，前提是给出一个指向它的迭代器：

```
mapObject.erase(element);
```

你可以使用提供边界的迭代器从 map 或 multimap 中擦除一系列元素：

```
mapObject.erase(lowerBound, upperBound);
```

清单 20.4 说明了 erase() 函数的用法。

### 输入

### 清单 20.4 从 Multimap 中擦除元素

```
#include<map>
#include<iostream>
#include<string>
using namespace std;

template<typename T>
void DisplayContents(const T& cont)
{
for(auto element = cont.cbegin();
element != cont.cend();
++ element)
cout << element->first<< " -> " << element->second << endl;
cout << endl;
}
}

int main()
{
    multimap<int, string> mmapIntToStr;

    // Insert key-value pairs into the multimap
    mmapIntToStr.insert(make_pair(3, "Three"));
    mmapIntToStr.insert(make_pair(45, "Forty Five"));
    mmapIntToStr.insert(make_pair(-1, "Minus One"));
    mapIntToStr.insert(make_pair(1000, "Thousand"));

    // Insert duplicates into the multimap
    mmapIntToStr.insert(make_pair(-1, "Minus One"));
    mmapIntToStr.insert(make_pair(1000, "Thousand"));

    cout << "The multimap contains " << mmapIntToStr.size();
    cout << " key-value pairs. " << "They are: \n";
    DisplayContents(mmapIntToStr);

    // Erasing an element with key as -1 from the multimap
    auto numPairsErased = mmapIntToStr.erase(-1);
    cout << "Erased " << numPairsErased << " pairs with -1 as key.\n";

    // Erase an element given an iterator from the multimap
    auto pair = mmapIntToStr.find(45);
    if(pair != mmapIntToStr.end())
    {
        mmapIntToStr.erase(pair);
        cout << "Erased a pair with 45 as key using an iterator\n";
    }

    // Erase a range from the multimap...
    cout << "Erasing the range of pairs with 1000 as key." << endl;
    mmapIntToStr.erase(mmapIntToStr.lower_bound(1000),
        mmapIntToStr.upper_bound(1000));

    cout << "The multimap now contains " << mmapIntToStr.size();
    cout << " key-value pairs(s)." << "They are: \n";
    DisplayContents(mmapIntToStr);

    return 0;
}
```

### 输出

```
The multimap contains 6 key-value pairs. They are:
-1 -> Minus One
-1 -> Minus One
3 -> Three
45 -> Forty Five
1000 -> Thousand
1000 -> Thousand
```

```
Erased 2 pairs with -1 as key.
Erased a pair with 45 as key using an iterator
Erasing the range of pairs with 1000 as key.
The multimap now contains 1 key-value pair(s). They are:
3 -> Three
```

### 分析

第 21 至 28 行将示例值插入 multimap，其中一些是重复项（因为 multimap 与 map 不同，确实支持插入具有重复键的键值对）。在将键值对插入 multimap 后，代码使用接受键的 erase() 函数版本擦除项目，并擦除所有具有该键（-1）的项目，如第 35 行所示。map::erase(key) 的返回值是擦除的元素数量，并在屏幕上显示。在第 39 行，find(45) 返回的迭代器从 map 中擦除一个具有键 45 的键值对。第 48 和 49 行演示了如何在给定由 lower_bound() 和 upper_bound() 指定的范围时删除具有键的键值对。

## 提供自定义排序谓词

map 和 multimap 模板定义包含第三个参数，该参数接受排序谓词，以便 map 能够正确运行。当未提供此第三个参数时（如前面的示例所示），它将被替换为 std::less<> 提供的默认排序标准，该标准基本上通过使用 operator < 比较两个对象。

要提供键类型不支持的不同排序标准，你通常以类或结构体的形式使用 operator () 编写一个二元谓词：

```
template<typename keyType>
struct Predicate
{
    bool operator()(const keyType& key1, const keyType& key2) const
    {
        // your sort priority logic here
    }
};
```

一个将 std::string 类型作为键的 map 具有基于 std::string 类定义的 operator < 的默认排序标准，该标准通过默认排序谓词 std::less<T> 触发；因此它区分大小写。对于许多应用程序，例如电话



目录，重要的是要提供一个不区分大小写的插入和搜索操作。解决此要求的一种方法是为映射提供一个排序谓词，该谓词基于不区分大小写的比较返回 true 或 false：

```
map <keyType, valueType, Predicate> mapObject;
```

清单 20.5 说明了这一点。

### 输入

## 清单 20.5 提供自定义排序谓词：电话目录

```
0: #include<map>
1: #include<algorithm>
2: #include<string>
3: #include<iostream>
4: using namespace std;
5:
6: template <typename T>
7: void DisplayContents(const T& cont)
8: {
9:   for(auto element = cont.cbegin();
10:     element != cont.cend();
11:     ++ element)
12:     cout << element->first << " -> " << element->second << endl;
13:
14:   cout << endl;
15: }
16:
17: struct PredIgnoreCase
18: {
19:   bool operator() (const string& str1, const string& str2) const
20:   {
21:     string str1NoCase(str1), str2NoCase(str2);
22:     transform(str1.begin(), str1.end(), str1NoCase.begin(), ::tolower);
23:     transform(str2.begin(), str2.end(), str2NoCase.begin(), ::tolower);
24:
25:     return(str1NoCase < str2NoCase);
26:   };
27: };
28:
29: typedef map<string, string> DIR_WITH_CASE;
30: typedef map<string, string, PredIgnoreCase> DIR_NOCASE;
31:
32: int main()
33: {
34: // Case-sensitive directory: case of string-key plays no role
35: DIR_WITH_CASE dirWithCase;
36: 
37: dirWithCase.insert(make_pair("John", "2345764"));
38: dirWithCase.insert(make_pair("JOHN", "2345764"));
39: dirWithCase.insert(make_pair("Sara", "42367236"));
40: dirWithCase.insert(make_pair("Jack", "32435348"));
41: 
42: cout << "Displaying contents of the case-sensitive map:\n";
43: DisplayContents(dirWithCase);
44: 
45: // Case-insensitive map: case of string-key affects insertion & search
46: DIR_NOCASE dirNoCase(dirWithCase.begin(), dirWithCase.end());
47: 
48: cout << "Displaying contents of the case-insensitive map:\n";
49: DisplayContents(dirNoCase);
50: 
51: // Search for a name in the two maps and display result
52: cout << "Please enter a name to search:\n";
53: string name;
54: cin >> name;
55: 
56: auto pairWithCase = dirWithCase.find(name);
57: if(pairWithCase != dirWithCase.end())
58: cout << "Num in case-sens. dir: " << pairWithCase->second << endl;
59: else
60: cout << "Num not found in case-sensitive dir\n";
61: 
62: auto pairNoCase = dirNoCase.find(name);
63: if(pairNoCase != dirNoCase.end())
64: cout << "Num found in CI dir: " << pairNoCase->second << endl;
65: else
66: cout << "Num not found in the case-insensitive directory\n";
67: 
68: return 0;
69: }
```

## 输出

```
Displaying contents of the case-sensitive map:
JOHN -> 2345764
Jack -> 32435348
John -> 2345764
Sara -> 42367236
```

```
Displaying contents of the case-insensitive map:
Jack -> 32435348
JOHN -> 2345764
Sara -> 42367236
Please enter a name to search:
> jack
Num not found in case-sensitive dir
Num found in CI dir: 32435348
```

## 分析

此代码包含两个内容相同的目录：一个使用默认排序谓词实例化，使用 `std::less<>` 和区分大小写的 `std::string::operator<`；另一个使用在第 17 至 27 行中定义的谓词 `struct PredIgnoreCase` 实例化。该谓词在将两个字符串转换为小写后进行比较，从而确保不区分大小写的比较，并将“John”和“JOHN”视为相等。输出表明，当在两个映射中搜索“jack”时，使用不区分大小写实例化的映射能够在其记录中找到“Jack”，而使用默认实例化的映射则无法找到此条目。还要注意，区分大小写的映射有两个 John 条目，而不区分大小写的映射将“John”和“JOHN”识别为重复元素，因此只存储一个。

> **注意**
> 在清单 20.5 中，`struct PredIgnoreCase` 也可以是一个类，如果你为 `operator()` 添加关键字 `public`。结构体类似于类，其成员默认是公有的，并且默认公有继承。

此示例演示了如何使用谓词来自定义映射的行为。它还暗示键可能是任何类型，程序员可以提供一个定义该类型映射行为的谓词。请注意，谓词是一个实现 `operator()` 的结构体。此类兼作函数的对象称为 `function objects` 或 `functors`。本主题在第 21 课“理解函数对象”中有更详细的阐述。

> **注意**
> `std::map` 非常适合存储键/值对，你可以根据键查找值。在搜索方面，映射可能比 STL 向量或列表提供更好的性能。但是，当元素数量增加时，性能会稍微下降。映射的操作性能被认为是对数性质的——即与映射中元素数量的对数成正比。

简单来说，对数复杂度意味着像 `std::map` 或 `std::set` 这样的容器，在包含 10,000 个元素时查找一个元素所需的时间，是包含 100 个元素时的两倍（100^2 = 10,000）。

未排序的向量在搜索方面呈现线性复杂度，这意味着如果它包含 10,000 个元素而不是 100 个，则会慢 100 倍。

因此，虽然对数复杂度已经看起来不错，但你应该记住，映射（或多重映射、集合或多重集合）中的插入也会变慢，因为这些容器在插入时进行排序。因此，寻找更快容器的探索仍在继续，数学家和程序员都在寻找具有常数时间插入和搜索的容器的圣杯。哈希表是一种容器，它承诺在给定键的情况下，无论容器大小如何，都能实现常数时间插入和近乎常数时间的搜索（在大多数情况下）。

## 基于哈希表的 STL 键/值容器

STL 以类 `std::unordered_map` 的形式支持哈希映射。要使用此模板容器类，请包含

```
#include<unordered_map>
```

`unordered_map` 承诺在容器中实现平均常数时间插入、删除和任意元素查找。

### 哈希表的工作原理

虽然详细讨论哈希表不在本书范围内，但本节描述了哈希表工作原理的基础知识。

哈希表可以被视为键/值对的集合，给定一个键，表可以找到一个值。哈希表与简单映射的区别在于，哈希表将键/值对存储在桶中，每个桶都有一个索引，定义其在表中的相对位置（类似于数组）。此索引由使用键作为输入的哈希函数决定：

```
Index = HashFunction(key, tableSize);
```

在给定键执行 `find()` 时，`HashFunction()` 会再次用于确定元素的位置，表返回该位置的值，就像数组返回其中存储的元素一样。在 `HashFunction()` 编程不理想的情况下，多个元素会具有相同的索引并落入同一个桶中——在内部，这将是一个元素列表。在这种情况下，称为 *冲突*，搜索将变慢，不再是常数时间操作。

### 使用 `unordered_map` 和 `unordered_multimap`

实现哈希表的容器，即 std::unordered_map 和 std::unordered_multimap，与 std::map 和 std::multimap 相比差别不大。实例化、插入和查找遵循类似的模式：

```
// instantiate unordered_map of int to string:
unordered_map<int, string> umapIntToStr;
```

```
// insert():
umapIntToStr.insert(make_pair(1000, "Thousand"));
```

```
// find():
auto pairFound = umapIntToStr.find(1000);
cout << pairFound->first << " - " << pairFound->second << endl;
```

```
// find value using array semantics:
cout << "umapIntToStr[1000] = " << umapIntToStr[1000] << endl;
```

但是，无序映射的一个重要特性是可用的哈希函数，它负责决定排序顺序：

```
unordered_map<int, string>::hasher hFn =
umapIntToStr.hash_function();
```

你可以通过为键调用哈希函数来查看分配给键的优先级：

```
size_t hashingVal = hFn(1000);
```

无序映射将键/值对存储在桶中。当包含的键/值对数量达到或接近可用桶的总数时，它会自动增加此数量以管理负载：

```
cout << "Load factor: " << umapIntToStr.load_factor() << endl;
cout << "Max load factor = " << umapIntToStr.max_load_factor() << endl;
cout << "Max bucket count = " << umapIntToStr.max_bucket_count() << endl;
```

load_factor() 指示无序映射中桶被填充的程度。当由于插入导致 load_factor() 超过 max_load_factor() 时，映射会重新组织自身以增加可用桶的数量并重建哈希表，如清单 20.6 所示。

> **提示**
> 
> std::unordered_multimap 与 unordered_map 类似，但它支持具有相同键的多个对。




## 清单 20.6 实例化 STL 哈希表实现 unordered_map。使用 insert()、find()、size()、最大桶数()、负载因子() 和最大负载因子()

```
0: #include<iostream>
1: #include<string>
2: #include<unordered_map>
3: using namespace std;
4:
5: template <typename T1, typename T2>
6: void DisplayUnorderedMap(unordered_map<T1, T2>& cont)
7: {
8:   cout << "Unordered Map contains: " << endl;
9:   for(auto element = cont.cbegin();
10:      element != cont.cend();
11:      ++ element)
12:     cout << element->first << " -> " << element->second << endl;
13:   cout << "\nNumber of pairs, size(): " << cont.size() << endl;
14:   cout << "Bucket count = " << cont.bucket_count() << endl;
15:   cout << "Current load factor: " << cont.load_factor() << endl;
16:   cout << "Max load factor = " << cont.max_load_factor() << endl;
17: }
18:
19: int main()
20: {
21:   unordered_map<int, string> umapIntToStr;
22:   umapIntToStr.insert(make_pair(1, "One"));
23:   umapIntToStr.insert(make_pair(45, "Forty Five"));
24:   umapIntToStr.insert(make_pair(1001, "Thousand One"));
25:   umapIntToStr.insert(make_pair(-2, "Minus Two"));
26:   umapIntToStr.insert(make_pair(-1000, "Minus One Thousand"));
27:   umapIntToStr.insert(make_pair(100, "One Hundred"));
28:   umapIntToStr.insert(make_pair(12, "Twelve"));
29:   umapIntToStr.insert(make_pair(-100, "Minus One Hundred"));
30:   DisplayUnorderedMap<int, string>(umapIntToStr);
31:   cout << "\nInserting one more element" << endl;
32:   umapIntToStr.insert(make_pair(300, "Three Hundred"));
33:   DisplayUnorderedMap<int, string>(umapIntToStr);
34:   cout << "\nEnter key to find for: ";
35:   int Key = 0;
36:   cin >> Key;
37:
38:
39:
40:
41:
42:   auto element = umapIntToStr.find(Key);
43: if(element != umapIntToStr.end())
44:     cout << "Found! Key pairs with value " << element->second << endl;
45: else
46:     cout << "Key has no corresponding pair value!" << endl;
47:
48:     return 0;
49: }
```

## 输出

Unordered Map contains:
1 -> One
-2 -> Minus Two
45 -> Forty Five
1001 -> Thousand One
-1000 -> Minus One Thousand
12 -> Twelve
100 -> One Hundred
-100 -> Minus One Hundred
Number of pairs, size(): 8
Bucket count = 8
Current load factor: 1
Max load factor = 1
Inserting one more element

Unordered Map contains:
1 -> One
-2 -> Minus Two
45 -> Forty Five
1001 -> Thousand One
-1000 -> Minus One Thousand
12 -> Twelve
100 -> One Hundred
-100 -> Minus One Hundred
300 -> Three Hundred
Number of pairs, size(): 9
Bucket count = 64
Current load factor: 0.140625
Max load factor = 1
Enter key to find for: 300
Found! Key pairs with value Three Hundred

## 分析

不同编译器或 STL 版本可能会产生略有不同的输出。观察输出，并注意 unordered_map 如何在初始桶数为八、填充了八个键值对后，在插入第九个键值对时自行调整大小。随后桶数会增加到 64。请注意第 15 至 17 行中 bucket_count()、load_factor() 和 max_load_factor() 方法的使用。除此之外，请注意此代码的其余部分与 std::map 的代码相似。一个相似之处是第 42 行中 find() 的使用，它返回一个迭代器。需要将此迭代器与 end() 进行比较，以确认操作是否成功。

## 注意

无论键如何，都不要依赖无序映射中元素的顺序（因此得名）。映射中元素的顺序取决于多种因素，包括元素的键、插入顺序和桶的数量。

unordered_map 容器针对搜索性能进行了优化，在遍历元素时不应依赖元素的顺序。

## 注释

std::unordered_map 提供的插入和搜索操作（在没有冲突的情况下）几乎是常数时间，与包含的元素数量无关。然而，这并不一定使 std::unordered_map 优于 std::map，因为后者在所有情况下都提供对数复杂度。该常数可能要大得多，导致在元素数量较少时无序映射速度较慢。

根据模拟实际场景的基准测试结果来决定使用哪种类型的容器非常重要。

| 应该 | 不要 |
| :--- | :--- |
| **应该** 当您需要键唯一的键/值对时使用 `map`。 | |
| **应该** 当您需要键可以重复的键/值对时使用 `multimap`（例如，电话目录）。 | |
| **应该** 请记住，`map` 和 `multimap` 像其他 STL 容器一样，都具有成员方法 `size()`，用于查找容器中包含的键值对数量。 | |
| **应该** 当常数时间插入和搜索绝对必要时（通常在元素数量非常高时），使用 `unordered map` 或 `unordered multimap`。 | **不要** 忘记 `multimap::count(key)` 可以确定使用容器中可用的键索引的键值对数量。 |
| | **不要** 忘记通过将 `find()` 操作的结果与容器末尾进行比较来检查其结果。 |

## 总结

在本课中，您学习了如何使用 STL `map` 和 `multimap` 容器、它们的重要成员函数以及特性。您还了解到这些容器具有对数复杂度，并且 STL 以 unordered_map 和 unordered_multimap 的形式提供哈希表容器。容器的无序变体提供 insert() 和 find() 操作，其常数时间性能与包含的元素数量无关。您还了解到使用谓词自定义排序条件的重要性，如清单 20.5 中的目录应用程序所示。

## 问答

Q. 我该如何声明一个按降序排序或存储的整数映射？

A. map<int,int> 定义了一个整数映射。它采用默认排序谓词 std::less <> 以升序对项目进行排序，也可以表示为 map <int, less <int>> 。要按降序排序，请将映射定义为 map <int, greater <int> >。

Q. 如果在字符串映射中两次插入字符串 "Jack"，会发生什么情况？

A. 映射不打算用于保存非唯一值。因此，映射中仍然只包含一个名为 "Jack" 的键的键值对。

Q. 在前面的示例中，如果我想要两个 "Jack" 实例，我应该更改什么？

A. 从设计上讲，映射仅保存唯一值。您需要将容器选择更改为 multimap。

Q. multimap 的哪个成员函数返回容器中特定值的项目数？

A. count(value) 是执行此操作的函数。

Q. 我已使用 find() 函数在映射中找到一个元素，并有一个指向它的迭代器。我应该使用此迭代器来更改所指向的值吗？

A. 不应该。某些 STL 实现可能允许用户通过 find() 返回的迭代器更改映射中元素的值。然而，这不是正确的做法。指向映射中元素的迭代器应作为 const 迭代器使用——即使您的 STL 实现未将其强制为如此。

Q. 我使用的较旧编译器不支持 auto 关键字。我该如何声明一个保存 map::find() 返回值的变量？

A. 迭代器始终使用以下语法定义：container<Type>::iterator variableName；

因此，整数映射的迭代器声明如下：

```
std::map<int>::iterator pairFound = mapIntegers.find(1000);
if(pairFound != mapIntegers.end())
{ // Do Something }
```

## 工作坊

工作坊提供测验问题，以帮助您巩固对所学内容的理解，并提供练习以让您获得使用所学知识的经验。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保您理解答案后再继续学习下一课。

## 测验

- 1. 您将整数映射声明为 `map<int>`。哪个函数提供排序条件？
- 2. 在 multimap 中，哪里可以找到重复元素？
- 3. 哪个 map 或 multimap 函数提供容器中的元素数量？
- 4. 在 map 中，哪里可以找到重复元素？

## 练习

- 1. 您需要编写一个作为电话目录的应用程序，其中人员姓名不必唯一。您会选择哪个容器？编写容器的定义。
- 2. 以下是字典应用程序中的 `map` 模板定义：
- `map<WordProperty, string, ffPredicate> mapWordDefinition;`
- 其中 `WordProperty` 是一个结构：
- ```
- struct WordProperty
- {
-     string word;
-     bool isLatinBase;
- };
- ```
- 定义二元谓词 `ffPredicate`，它帮助映射根据键包含的字符串属性对 `WordProperty` 类型的键进行排序。
- 3. 通过一个简单的程序演示，map 不接受重复条目，而 multimap 可以。




## Part IV: Lambda 表达式和 STL 算法

## 第 21 课。理解函数对象

函数对象，或称仿函数，听起来可能很神秘或令人生畏，但它们是 C++ 的实体，你很可能已经见过，甚至使用过，却浑然不觉。

在本课中，你将学习

- 函数对象是什么
- 如何将函数对象用作谓词
- 如何使用函数对象实现一元和二元谓词

### 函数对象和谓词

在概念层面，函数对象是充当函数的对象。但在实现层面，函数对象是实现 operator() 的类的对象。虽然函数和函数指针也可以被归类为函数对象，但正是实现 operator() 的类的对象能够携带状态（即类的成员属性中的值）的能力，使其与标准模板库 (STL) 算法一起使用时非常有用。

函数对象可以分为以下几种类型：

- 一元函数：带有一个参数的函数；例如，f(x)。当一元函数返回 bool 时，它被称为谓词。
- 二元函数：带有两个参数的函数；例如，f(x, y)。返回 bool 的二元函数称为二元谓词。

返回布尔类型的函数对象自然适用于有助于决策的算法。find() 和 sort() 是你在之前的课程中学习过的两个此类算法。组合两个函数对象的函数对象称为自适应函数对象。

> **提示**
>
> 函数对象也称为仿函数。

### 函数对象的典型应用

可以用大量篇幅的理论解释来解释函数对象。也可以通过检查微型示例应用程序来了解它们的外观和工作原理。让我们采用实用方法，直接进入使用函数对象的 C++ 编程世界！

### 一元函数

对单个参数进行操作的函数是一元函数。一元函数可以做一些非常简单的事情——例如，在屏幕上显示一个元素。可以按如下方式编程：

```
// A unary function
template <typename elementType>
void FuncDisplayElement(const elementType& element)
{
    cout << element << ' ';
};
```

函数 `FuncDisplayElement` 接受一个模板化类型 `elementType` 的参数，并使用控制台输出语句 `std::cout` 显示它。以下是另一个版本，其中包含在类或结构体的 `operator()` 中实现的函数：

```
// Struct that can behave as a unary function
template <typename elementType>
struct DisplayElement
{
    void operator()(const elementType& element) const
    {
        cout << element << ' ';
    }
};
```

> **提示**
>
> 请注意，`DisplayElement` 是一个结构体。如果它是一个类，`operator()` 需要被赋予 `public` 访问修饰符。结构体类似于类，成员默认为公有。

这些实现中的任何一个都可以与 STL 算法 `for_each()` 一起使用，一次一个元素地将集合的内容打印到屏幕上，如清单 21.1 所示。

### 输入

### 清单 21.1 使用一元函数在屏幕上显示集合的内容

```
0: #include <algorithm>
1: #include <iostream>
2: #include <vector>
3: #include <list>
4: using namespace std;
5:
6: // struct that behaves as a unary function
7: template <typename elementType>
8: struct DisplayElement
9: {
10: void operator()(const elementType& element) const
11: {
12: cout << element << ' ';
13: }
14: };
15:
16: int main()
17: {
18: vector<int> numsInVec{ 0, 1, 2, 3, -1, -9, 0, -999 };
19: cout << "Vector of integers contains: " << endl;
20:
21: for_each(numsInVec.begin(), // Start of range
22: numsInVec.end(), // End of range
23: DisplayElement<int>()); // Unary function object
24:
25: // Display the list of characters
26: list<char> charsInList{ 'a', 'z', 'k', 'd' };
27: cout << endl << "List of characters contains: " << endl;
28:
29: for_each(charsInList.begin(),
30: charsInList.end(),
31: DisplayElement<char>());
32:
33: return 0;
34: }
```

### 输出

整数向量包含：
0 1 2 3 -1 -9 0 -999
字符列表包含：
a z k d

### 分析

第 8 到 14 行包含函数对象 DisplayElement，它实现了 operator()。该函数对象的使用体现在第 21 到 23 行的 STL 算法 std::for_each() 中。for_each() 接受三个参数：第一个是范围的起点，第二个是范围的终点，第三个参数是在指定范围内的每个元素上调用的函数。换句话说，该代码会为向量 numsInVec 中的每个元素调用 DisplayElement::operator()。第 29 到 31 行展示了使用字符列表的相同功能。

### 注意

在清单 21.1 中，你可以选择使用 FuncDisplayElement 而不是结构体 DisplayElement 以达到相同的效果：

```
for_each(charsInList.begin(),
 charsInList.end(),
 FuncDisplayElement<char>());
```

### 提示

C++11 引入了 Lambda 表达式，它们是未命名的函数对象。

来自清单 21.1 的结构体 DisplayElement<T> 的 Lambda 表达式版本将整个代码（包括结构体的定义及其用法）压缩在 main() 中的三行内，用以下内容替换第 21 到 23 行：

```
// Display elements using lambda expression
for_each(numsInVec.begin(), // Start of range
 numsInVec.end(), // End of range
 [](int& Element) { cout << element << ' '; }); // lambda
```

因此，Lambda 表达式是 C++ 的一项极好的改进，你不应错过在第 22 课“Lambda 表达式”中学习它们。清单 22.1 演示了在 for_each() 中使用 Lambda 函数来显示容器的内容，而不是使用函数对象，如清单 21.1 所示。

在结构体中实现的函数对象的真正优势在于，当你能够使用结构体的对象来存储信息时才会显现出来。FuncDisplayElement 无法像结构体那样做到这一点，因为结构体除了 operator() 之外还可以拥有成员属性。一个利用成员属性的略作修改的版本如下：

```
template <typename elementType>
struct DisplayElementKeepCount
{
 int count = 0;
 void operator()(const elementType& element)
 {
     ++ count;
     cout << element << ' ';
 }
}
```

在此片段中，`DisplayElementKeepCount` 是前一版本的轻微修改。`operator()` 不再是 const 成员函数，因为它递增（因此更改）成员 `count` 以记录显示数据时被调用的次数。此计数通过公共成员属性 `count` 提供。使用此类还可以存储状态的函数对象的优势在清单 21.2 中得到说明。

### 输入

### 清单 21.2 使用保持状态的函数对象

```
0: #include<algorithm>
1: #include<iostream>
2: #include<vector>
3: using namespace std;
4:
5: template<typename elementType>
6: struct DisplayElementKeepCount
7: {
8:     int count;
9:
10:    DisplayElementKeepCount() : count(0) { } // constructor
11:
12:    void operator()(const elementType& element)
13:    {
14:        ++ count;
15:        cout << element << ' ';
16:    }
17: };
18:
19: int main()
20: {
21:     vector<int> numsInVec { 22, 2017, -1, 999, 43, 901 };
22:     cout << "Displaying the vector of integers: " << endl;
23:
24:     DisplayElementKeepCount<int> result;
25:     result = for_each(numsInVec.begin(),
26:                         numsInVec.end(),
27:                         DisplayElementKeepCount<int>());
29:  cout << endl << "Functor invoked " << result.count << " times";
30:
31:  return 0;
32: }
```

### 输出

显示整数向量：

```
22 2017 -1 999 43 901
仿函数被调用 6 次
```

### 分析

本示例与清单 21.1 之间最大的区别在于使用 DisplayElementKeepCount() 作为 for_each() 的返回值。在结构体 DisplayElementKeepCount 中实现的 operator() 由算法 for_each() 为容器中的每个元素调用。它显示元素并递增存储在成员属性 count 中的内部计数器。for_each() 完成后，你在第 29 行使用该对象来显示元素被显示的次数。请注意，在此场景中使用普通函数而不是在结构体中实现的函数，将无法以如此直接的方式提供此功能。

### 一元谓词

返回 bool 的一元函数是谓词。此类函数帮助 STL 算法做出决策。清单 21.3 是一个示例谓词，用于确定输入元素是否是初始值的倍数。

### 输入

### 清单 21.3 使用一元谓词确定一个数字是否是另一个数字的倍数

```
0: // A struct as a unary predicate
1: template <typename numberType>
2: struct IsMultiple
3: {
4:
5:   numberType Divisor;
6:
7:   IsMultiple(const numberType& divisor)
8:   {
9:     Divisor = divisor;
10:   }
11:
12:   bool operator()(const numberType& element) const
13:   {
14:     // Check if the divisor is a multiple of the divisor
```



```cpp
14:         return((element % Divisor) == 0);
15:     }
16: };
```

### 输出

这段代码片段不产生任何输出

### 分析

在此示例中，`operator()` 返回 `bool` 并可用作一元谓词。该结构具有构造函数，并在第 8 行用除数进行初始化。存储在对象中的此值随后用于确定发送进行比较的元素是否能被它整除，如 `operator()` 的实现所示，使用数学运算模运算（`%`），该运算在第 14 行返回除法运算的余数。谓词将该余数与零进行比较，以确定该数字是否为倍数。

清单 21.4 使用清单 21.3 中的谓词来确定集合中的数字是否为用户输入的除数的倍数。

### 输入

### 清单 21.4 使用一元谓词 IsMultiple 与 std::find_if() 在向量中查找是用户提供的除数的倍数的元素

```cpp
0: #include <algorithm>
1: #include <vector>
2: #include <iostream>
3: using namespace std;
4: // insert code from Listing 21.3 here
5:
6: int main()
7: {
8:     vector<int> numsInVec{ 25, 26, 27, 28, 29, 30, 31 };
9:     cout << "The vector contains: 25, 26, 27, 28, 29, 30, 31" << endl;
10:
11:     cout << "Enter divisor (> 0): ";
12:     int divisor = 2;
13:     cin >> divisor;
14:
15:     // Find the first element that is a multiple of divisor
16:     auto element = find_if(numsInVec.begin(),
17:                            numsInVec.end(),
18:                            IsMultiple<int>(divisor));
19:
20:     if (element != numsInVec.end())
21:     {
22: cout << "First element in vector divisible by " << divisor;
23: cout << ": " << *element << endl;
24: }
25:
26: return 0;
27: }
```

### 输出

向量包含：25, 26, 27, 28, 29, 30, 31
输入除数 (> 0)：4
向量中能被 4 整除的第一个元素：28

### 分析

此示例从一个示例容器开始，该容器是整数向量。一元谓词在 find_if() 中使用，如第 16 行所示。函数对象 isMultiple() 初始化为用户提供的除数值，并存储在变量 Divisor 中。find_if() 通过在指定范围内的每个元素上调用一元谓词 isMultiple::operator()() 来工作。当 operator() 对某个元素返回 true 时（当该元素被 4 除且不产生余数时发生这种情况），find_if() 返回指向该元素的迭代器。find_if() 操作的结果与方法 end() 返回的容器末尾进行比较，以验证是否找到了元素，如第 20 行所示，然后使用迭代器显示该值，如第 23 行所示。

### 提示

要了解使用 Lambda 表达式如何使清单 21.4 中所示的程序更加紧凑，请查看第 22 课中的清单 22.3。

一元谓词在许多 STL 算法中都有应用，例如 std::partition()，它可以使用谓词对范围进行分区，以及 stable_partition()，它做同样的事情，同时保持分区元素的相对顺序；查找函数，例如 std::find_if()，以及有助于擦除元素的函数，例如 std::remove_if()，它擦除范围中满足谓词的元素。

## 二元函数

类型为 f(x, y) 的函数在根据所提供的输入返回值时特别有用。此类二元函数可用于涉及两个操作符的各种算术活动，例如加法、乘法、减法和其他操作。返回输入参数乘积的示例二元函数可以编写如下：

```cpp
template <typename elementType>
class Multiply
{
public:
    elementType operator()(const elementType& elem1,
                           const elementType& elem2)
    {
        return (elem1 * elem2);
    }
};
```

值得关注的实现再次是 `operator()`，它接受两个参数，将它们相乘，并返回结果。此类二元函数用于 `std::transform()` 等算法，您可以在其中使用 `operator()` 来乘以两个容器的内容。清单 2.15 演示了在 `std::transform()` 中使用二元函数。

### 输入

### 清单 2.15 使用二元函数乘以两个范围

```cpp
0: #include <vector>
1: #include <iostream>
2: #include <algorithm>
3:
4: template <typename elementType>
5: class Multiply
6: {
7:   public:
8:     elementType operator()(const elementType& elem1,
9:                            const elementType& elem2)
10:   {
11:     return (elem1 * elem2);
12:   }
13: };
14:
15: int main()
16: {
17:   using namespace std;
18:
19:   vector<int> multiplicands{ 0, 1, 2, 3, 4 };
20:   vector<int> multipliers{ 100, 101, 102, 103, 104 };
21:
22:   // A third container that holds the result of multiplication
23:   vector<int> vecResult;
24:
25:   // Make space for the result of the multiplication
26:   vecResult.resize(multipliers.size());
27:   transform(multiplicands.begin(), // range of multiplicands
multiplicands.end(), // end of range
multipliers.begin(), // multiplier values
vecResult.begin(), // holds result
Multiply<int>()); // multiplies

cout << "The contents of the first vector are: " << endl;
for(size_t index = 0; index < multiplicands.size(); ++index)
cout << multiplicands[index] << ' ';
cout << endl;

cout << "The contents of the second vector are: " << endl;
for(size_t index = 0; index < multipliers.size(); ++index)
cout << multipliers[index] << ' ';
cout << endl;

cout << "The result of the multiplication is: " << endl;
for(size_t index = 0; index < vecResult.size(); ++index)
cout << vecResult[index] << ' ';

return 0;
}
```

### 输出

第一个向量的内容为：
0 1 2 3 4
第二个向量的内容为：
100 101 102 103 104
乘法结果为：
0 101 204 309 416

### 分析

第 4 至 13 行包含类 Multiply。此示例使用算法 std::transform() 来乘以两个范围的内容，并将结果存储在第三个范围中。在此示例中，相关范围存储在 std::vector 中，分别为 multiplicands、multipliers 和 vecResult。您在第 27 至 31 行使用 std::transform() 将 multiplicands 中的每个元素与 multipliers 中的相应元素相乘，并将乘法结果存储在 vecResult 中。乘法本身由二元函数 Multiply::operator() 完成，该函数为构成源范围和目标范围的向量中的每个元素调用。operator() 的返回值存储在 vecResult 中。

此示例演示了二元函数在对 STL 容器中的元素执行算术操作方面的应用。下一个示例也使用 std::transform()，但它使用此算法使用函数 tolower() 将字符串转换为小写。

## 二元谓词

接受两个参数并返回 `bool` 的函数是二元谓词。此类函数在 `std::sort()` 等 STL 函数中有应用。清单 21.6 演示了使用二元谓词，该谓词在将两个字符串都转换为小写后对它们进行比较。例如，此类谓词可用于对包含 `string` 类型元素的向量执行不区分大小写的排序。

### 输入

### 清单 21.6 使用二元谓词进行不区分大小写的字符串排序

```cpp
0: #include <algorithm>
1: #include <string>
2: using namespace std;
3:
4: class CompareStringNoCase
5: {
6: public:
7:   bool operator()(const string& str1, const string& str2) const
8:   {
9:     string str1LowerCase;
10:
11:     // Assign space
12:     str1LowerCase.resize(str1.size());
13:
14:     // Convert every character to the lower case
15:     transform(str1.begin(), str1.end(), str1LowerCase.begin(),
16:               ::tolower);
17:
18:     string str2LowerCase;
19:     str2LowerCase.resize(str2.size());
20:     transform(str2.begin(), str2.end(), str2LowerCase.begin(),
21:               ::tolower);
22:
23:     return (str1LowerCase < str2LowerCase);
24:   }
25: };
```

### 输出

这段代码片段不产生任何输出

### 分析

在 `operator()` 中实现的二元谓词首先通过使用算法 `std::transform()` 将输入字符串转换为小写，如第 15 行和第 20 行所示，之前



使用字符串的比较运算符 <= 来返回比较结果。
你可以将此二元谓词与算法 std::sort() 配合使用，对 vector 中包含的动态字符串数组进行排序，如清单 21.7 所示。

### 输入

### 清单 21.7 使用函数对象类 CompareStringNoCase 对 vector<string> 执行不区分大小写的排序

```
0: // Insert class CompareStringNoCase from Listing 21.6 here
1: #include <vector>
2: #include <iostream>
3:
4: template <typename T>
5: void DisplayContents(const T& container)
6: {
7:   for(auto element = container.cbegin();
8:       element != container.cend();
9:       ++element)
10:   cout << *element << endl;
11: }
12:
13: int main()
14: {
15:   // Define a vector of string to hold names
16:   vector<string> names;
17:
18:   // Insert some sample names in to the vector
19:   names.push_back("jim");
20:   names.push_back("Jack");
21:   names.push_back("Sam");
22:   names.push_back("Anna");
23:
24:   cout << "The names in vector in order of insertion: " << endl;
25:   DisplayContents(names);
26:
27:   cout << "Names after sorting using default std::less<>: " << endl;
28:   sort(names.begin(), names.end());
29:   DisplayContents(names);
30:
31:   cout << "Sorting using predicate that ignores case:" << endl;
32:   sort(names.begin(), names.end(), CompareStringNoCase());
33:   DisplayContents(names);
34:
35:   return 0;
36: }
```

### 输出

vector 中按插入顺序排列的名称：
jim
Jack
Sam
Anna

使用默认 std::less<> 排序后的名称：
Anna
Jack
Sam
jim

使用忽略大小写的谓词进行排序：
Anna
Jack
jim
Sam

### 分析

输出分三个阶段显示 vector 的内容。第一阶段按插入顺序显示 vector 的内容。第二阶段在使用第 28 行的 `sort()` 之后，使用默认排序谓词 `less<>` 重新排序，输出表明 `jim` 未被放置在 `Jack` 之后，因为这是通过 `string::operator<` 进行的区分大小写的排序。最后阶段在第 32 行使用排序谓词 `class CompareStringNoCase<>`（在清单 21.6 中实现），它确保 `jim` 排在 `Jack` 之后，尽管大小写不同。

二元谓词在多种 STL 算法中都是必需的。例如，一些需要二元谓词的 STL 算法包括 `std::unique()`（用于擦除重复的相邻元素）；`std::sort()`（用于排序）；`std::stable_sort()`（用于在保持相对顺序的同时排序）；以及 `std::transform()`（可用于对两个范围执行操作）。

### 总结

在本课中，你初步了解了仿函数（或函数对象）的世界。你了解到，与简单函数相比，当函数对象在结构体或类中实现时更加有用，因为仿函数还可以用于保存与状态相关的信息。你还了解了谓词，谓词是函数对象的一个特殊类别，并看到了它们实用性的一些实际示例。

### 问答

Q. 谓词是函数对象的一个特殊类别。它有什么特别之处？

A. 谓词返回一个 `bool`，因此适用于需要决策的算法。

Q. 在调用 remove_if 之类的函数时，我应该使用哪种函数对象？
A. 你应该使用一个一元谓词，该谓词通过构造函数将要处理的值作为初始状态。

Q. 对于 map，我应该使用哪种函数对象？
A. 你应该使用一个二元谓词，它帮助 map 使用键对元素进行排序。

### 研习

研习部分提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你有机会运用所学知识。在查看附录 E 中的答案之前，请先尝试回答测验和练习问题，并确保你理解答案后再继续下一课。

### 测验

- 1. 返回 bool 结果的一元函数的术语是什么？
- 2. 既不修改数据也不返回 bool 的函数对象有什么用处？请通过示例说明。
- 3. 解释什么是函数对象。

### 练习

- 1. 编写一个可与 std::for_each() 配合使用的一元函数，用于显示输入参数的两倍。
- 2. 扩展练习 1 中的谓词，以指示它被使用的次数。
- 3. 编写一个有助于按升序排序的二元谓词。

## 第 22 课 Lambda 表达式

Lambda 表达式是在 C++11 中引入并在较新版本的 C++ 中得到改进的特性，它们无需定义带名称的类或结构体即可定义函数对象。C++20 的最新修订添加了对模板参数的支持。

在本课中，你将了解

- 如何编程 lambda 表达式
- 如何将 lambda 表达式用作谓词
- 什么是泛型 lambda 表达式
- 如何编程可以保存和操作状态的 lambda 表达式

### 什么是 Lambda 表达式？

Lambda 表达式可以被视为带有公共 `operator()` 函数的无名称结构体（或类）的紧凑版本。从这个意义上说，Lambda 表达式是一个函数对象。在深入 Lambda 函数编程之前，让我们以第 21 课“理解函数对象”中的清单 21.1 里的一个函数对象为例：

```
// struct that behaves as a unary function
template <typename elementType>
struct DisplayElement
{
    void operator()(const elementType& element) const
    {
        cout << element << ' ';
    }
};
```

此函数对象使用 `cout` 在屏幕上显示元素。它将在诸如 `std::for_each()` 之类的算法中使用，如本示例所示：

```
// Display every integer contained in a vector
for_each(numsInVec.cbegin(), // Start of range
         numsInVec.cend(),   // End of range
         DisplayElement<int>()); // Unary function object
```

`struct DisplayElement` 的 Lambda 等价物只需一行代码：

```
auto lambda = [](const int& element) { cout << element << ' '; };
```

它与 `for_each()` 配合使用时的样子如下：

```
// Display elements in vector using a lambda expression
for_each(numsInVec.cbegin(), // Start of range
         numsInVec.cend(),   // End of range
         lambda); // display elements
```

### 提示

Lambda 表达式也称为 *lambda 函数*。

### 如何定义 Lambda 表达式

Lambda 表达式总是以方括号（[]）开头。C++20 引入了新功能，例如支持 Lambda 表达式的模板参数，使它们更加通用，因而也更加强大。

Lambda 表达式语法可以概括为：

```
[optional captured variables]<optional template arguments>
{
    // lambda expression code
}
```

### 捕获变量

如果要使用在 Lambda 表达式主体外部声明的变量，则需要*捕获*这些变量。捕获列表可以包含用逗号分隔的多个变量：

```
[var1, var2] <class Type> (Type& param) { // lambda code here; }
```

如果需要在 Lambda 表达式内修改这些变量，则添加说明符 *mutable*：

```
[var1, var2] <class Type> (Type& param) mutable
{
    // lambda code here;
}
```

### 注意

可变 Lambda 表达式允许在 Lambda 表达式内修改捕获的变量（[...]），但这些更改不会在表达式外部体现。

如果要求 Lambda 表达式内对捕获变量的修改也要在表达式外部体现，则使用引用：

```
[&var1, &var2] <class Type> (Type& param) { // lambda code here; }
```

### 提示

除了 `mutable`，可选增强 Lambda 表达式的另外两个说明符是 `constexpr` 和 `consteval`。`constexpr` 表示意图在可能的情况下将 Lambda 求值为常量表达式，而 `consteval` 使 Lambda 成为由编译器求值的 _立即函数_。

### 参数

C++20 允许 Lambda 表达式极其通用——类似于使用模板类编程的函数对象。你可以选择性地指定模板参数列表，如下所示：

```
[ var1, var2 ] <typename Type1, typename Type2> (Type1 param1, Type2 param2)
{ // lambda code here; }
```

此外，Lambda 表达式允许有多个输入参数，用逗号分隔：

```
[ var1, var2 ] <class Type> (Type param1, Type param2)
{ // lambda code here; }
```

使用关键字 `auto` 进行自动类型推导时，你可以编程一个看起来如下的 _泛型 Lambda_ 表达式：

```
[ var1, var2 ] (auto param1, auto param2)
{ // lambda code here; }
```

### 返回类型

由单个 `return` 语句组成的 Lambda 表达式不需要显式指定返回值类型，因为类型由编译器自动推导。要显式声明返回类型，请按如下方式使用 `->`：

```
[ var1, var2 ] <class Type> (Type param1, Type param2) -> ReturnType
{ return value or expression ; };
```

最后，复合语句 `{}` 可以包含多个语句，每个语句之间用 `;` 分隔，如下所示：

```
[ stateVar1, stateVar2 ](Type1 var1, Type2 var2) -> ReturnType
{
    Statement 1;
    Statement 2;
    return (value or expression);
}
```



## 一个用于一元函数的 Lambda 表达式

A simple lambda version of the unary function that takes one parameter would be the following:

```
[](Type paramName) { // lambda expression code; }
```

Note that you can pass the parameter by reference if you so wish:

```
[](Type& paramName) { // lambda expression code here; }
```

Use Listing 22.1 to study the usage of a lambda function in displaying the contents of a Standard Template Library (STL) container using the algorithm for_each().

### 输入

### 清单 22.1 使用 Lambda 表达式而非函数对象调用算法 for_each() 通过算法在容器中显示元素

```
0: #include <algorithm>
1: #include <iostream>
2: #include <vector>
3: #include <list>
4: using namespace std;
5:
6: int main()
7: {
8:   vector<int> numsInVec{ 101, -4, 500, 21, 42, -1 };
9:   cout << "Display elements in a vector using a lambda: " << endl;
10:
11:   // Display the array of integers
12:   for_each(numsInVec.cbegin(), // Start of range
13:            numsInVec.cend(),   // End of range
14:            [](const int& element) { cout << element << ' '; }); // lambda
15:
16:   cout << endl;
17:
18:   list<char> charsInList{ 'a', 'h', 'z', 'k', 'l' };
19:   cout << "Display elements in a list using a lambda: " << endl;
20:
21:   // Display the list of characters
22:   for_each(charsInList.cbegin(), // Start of range
23:            charsInList.cend(),   // End of range
24:            [](auto& element) { cout << element << ' '; }); // lambda
25:
26:   return 0;
27: }
```

### 输出

Display elements in a vector using a lambda:

```
101 -4 500 21 42 -1
```

Display elements in a list using a lambda:

```
a h z k l
```

### 分析

There are two lambda expressions of interest, in Lines 14 and 24. They do similar tasks and are the same except for the type of the input parameter. They have been customized to the nature of the elements within the two containers. The first expression takes one parameter that is an `int`, as it is used to print one element at a time from a vector of integers. The second expression accepts a `char` (automatically deduced by the compiler) as it is used to display elements of type `char` stored in a `std::list`.

### 提示

You might have noticed that the second lambda expression in Listing 22.1 is slightly different:

```
for_each(charsInList.cbegin(), // Start of range
 charsInList.cend(), // End of range
 [](auto& element) { cout << element << ' '; } // lambda
```

This lambda expression uses the compiler's automatic type deduction capabilities, which are invoked using the keyword `auto`. The compiler would interpret this lambda expression as

```
for_each(charsInList.cbegin(), // Start of range
 charsInList.cend(), // End of range
 [](const char& element) { cout << element << ' '; } )
```

### 注意

The code in Listing 22.1 is similar to that in Listing 21.1 except that the latter uses function objects. In fact, Listing 22.1 is a lambda version of the function object `DisplayElement<T>`.

If you compare the two listings, you can see that lambda functions make C++ code simple and compact.

## 一个用于一元谓词的 Lambda 表达式

A predicate helps make decisions. A unary predicate is a unary expression that returns a bool, conveying true or false. Lambda expressions can return values, too. For example, the following code is a lambda expression that returns true for numbers that are even:

```
[] (int num) { return ((num % 2) == 0); }
```

The nature of the return value in this case tells the compiler that the lambda expression returns a bool.

You can use a lambda expression that is a unary predicate in algorithms, such as std::find_if(), to find even numbers in a collection. See Listing 22.2 for an example.

### 输入

### 清单 22.2 使用一元谓词的 Lambda 表达式和算法 std::find_if() 在集合中查找偶数

```
0: #include <algorithm>
1: #include <vector>
2: #include <iostream>
3: using namespace std;
4:
5: int main()
6: {
7:   vector<int> numsInVec{ 25, 101, 2017, -50 };
8:
9:   auto evenNum = find_if(numsInVec.cbegin(),
10:                         numsInVec.cend(), // range to find in
11:                         [](const int& num) { return ((num % 2) == 0); });
12:
13:   if (evenNum != numsInVec.cend())
14:     cout << "Even number in collection is: " << *evenNum << endl;
15:
16:   return 0;
17: }
```

### 输出

Even number in collection is: -50

### 分析

The lambda function that works as a unary predicate is shown in Line 11. The algorithm find_if() invokes the unary predicate for every element in the range. When the predicate returns true, find_if() reports a find by returning an iterator evenNum to that element. The predicate in this case is the lambda expression that returns `true` when `find_if()` invokes it with an integer that is even; that is, the result of a modulo operation with 2 is zero.

### 提示

Listings 22.1 and 22.2 demonstrate not only a lambda expression as a unary predicate but also the use of `const` within a lambda expression.

Remember to use `const` for input parameters, especially when they're references, to avoid unintentional changes to the value of elements in a container.

## 通过捕获列表 ([...]) 带有状态的 Lambda 表达式

Listing 22.2 shows a unary predicate that returns `true` if an integer is divisible by 2—that is, if the integer is an even number. What if you need a more generic function that returns `true` when the number is divisible by a divisor of the user's choosing? You need to maintain that “state”—that is, the divisor—in the expression:

```
int divisor = 2; // initial value
...
auto element = find_if(begin of a range,
           end of a range,
           [divisor](int dividend) { return (dividend % divisor) == 0; } );
```

A list of arguments transferred as state variables ([...]) is also called the lambda's capture list.

### 注意

The lambda expression shown above is a one-line equivalent of the 16 lines of code in Listing 21.3 that define the unary predicate `struct IsMultiple<>`.

Listing 22.3 demonstrates the application of a unary predicate, given a state variable, in finding a number in a collection that is a multiple of a divisor supplied by the user.

### 输入

### 清单 22.3 演示使用保持状态的 Lambda 表达式来检查一个数字是否能被另一个数字整除

```
0: #include <algorithm>
1: #include <vector>
2: #include <iostream>
3: using namespace std;
4:
5: int main()
6: {
7:     vector<int> numsInVec{ 25, 26, 27, 28, 29, 30, 31 };
8:     cout << "The vector contains: (25, 26, 27, 28, 29, 30, 31)";
9:
10:    cout << endl << "Enter divisor (> 0): ";
11:   int divisor = 2;
12:   cin >> divisor;
13:
14:   // Find the first element that is a multiple of divisor
15:   vector<int>::iterator element;
16:   element = find_if(numsInVec.begin(),
17:                     numsInVec.end(),
18:                     [divisor](int dividend) { return (dividend % divisor) == 0; });
19:   if (element != numsInVec.end())
20:   {
21:       cout << "First element in vector divisible by " << divisor;
22:       cout << ": " << *element << endl;
23:   }
24:
25:   return 0;
26: }
```

### 输出

The vector contains: (25, 26, 27, 28, 29, 30, 31)
Enter divisor (> 0): 4
First element in vector divisible by 4: 28

### 分析

The lambda expression that contains state and works as a predicate is shown in Line 18. divisor is the state variable, and it is comparable to IsMultiple::Divisor in Listing 21.3. Hence, state variables are akin to member attributes in a function object class. You are now able to pass states on to your lambda function and customize its usage on the basis of the state.

### 注意

Listing 22.3 features the lambda expression equivalent of Listing 21.4, without the function object class IsMultiple. This lambda expression eliminated 16 lines of code!

## 一个用于二元函数的 Lambda 表达式

A binary function takes two parameters and optionally returns a value. A lambda expression equivalent of a binary function would be

```
[...] (Type1& param1Name, Type2& paramName2)
{ // lambda code here; }
```

Listing 22.4 shows a lambda expression that multiplies two equal-sized vectors element by element, using `std::transform()`, and stores the result in a third vector.

### 输入

### 清单 22.4 将 lambda 表达式用作二元函数，从两个容器中相乘元素并将结果存储在第三个容器中

```
0: #include <vector>
1: #include <iostream>
2: #include <algorithm>
3:
4: int main()
5: {
6:     using namespace std;
7:
8:     vector<int> vecMultiplicand{ 0, 1, 2, 3, 4 };
9:     vector<int> vecMultiplier{ 100, 101, 102, 103, 104 };
10:
11:     // Holds the result of multiplication
12:     vector<int> vecResult;
13:
14:     // Make space for the result of the multiplication
15:     vecResult.resize(vecMultiplier.size());
16:
17:     transform(vecMultiplicand.begin(), // range of multiplicands
18:               vecMultiplicand.end(), // end of range
19:               vecMultiplier.begin(), // multiplier values
20:               vecResult.begin(), // range that holds result
21:               [](int a, int b) { return a * b; }); // lambda
22:
23:     cout << "The contents of the first vector are: " << endl;
24:     for(size_t index = 0; index < vecMultiplicand.size(); ++index)
```



```cpp
25: cout << vecMultiplicand[index] << ' ';
26: cout << endl;
27:
28: cout << "The contents of the second vector are: " << endl;
29: for(size_t index = 0; index < vecMultiplier.size(); ++index)
30: cout << vecMultiplier[index] << ' ';
31: cout << endl;
32:
33: cout << "The result of the multiplication is: " << endl;
34: for(size_t index = 0; index < vecResult.size(); ++index)
35: cout << vecResult[index] << ' ';
36:
37: return 0;
38: }
```

## 输出

第一个向量的内容为：
0 1 2 3 4
第二个向量的内容为：
100 101 102 103 104
乘法结果为：
0 101 204 309 416

## 分析

本示例中的 Lambda 表达式显示在第 21 行，作为 `std::transform()` 的参数。该算法以两个范围作为输入，并应用包含在二元函数（感兴趣的 Lambda 表达式）中的转换算法。二元函数的返回值存储在目标容器中。Lambda 表达式接受两个整数作为输入，并通过返回值返回乘法结果。此返回值由 `std::transform()` 存储在 `vecResult` 中。输出演示了两个容器的内容以及按元素相乘的结果。

> **注意**
> 清单 22.4 演示了函数对象类 `Multiply<>` 的 Lambda 等效形式，源自清单 21.5。

## 用作二元谓词的 Lambda 表达式

接受两个参数并返回 `true` 或 `false` 以帮助做出决策的函数称为 *二元谓词*。二元谓词用于排序算法，例如 `std::sort()`，该算法对容器中的任意两个值调用二元谓词，以确定哪个值应放在另一个之后。二元谓词的通用语法是

```
[...](Type1& param1Name, Type2& paramName2) { // return bool expression;
```

## 清单 22.5 在 std::sort() 中将 Lambda 表达式用作二元谓词以实现不区分大小写的排序

### 输入

```
0: #include <algorithm>
1: #include <string>
2: #include <vector>
3: #include <iostream>
4: using namespace std;
5:
6: int main()
7: {
8:   vector <string> namesInVec( "jim", "Jack", "Sam", "Anna" );
9:
10:// template lambda that displays object on screen
11: auto displayElement = []<typename T>(const T& element)
12: { cout << element << ' '; };
13:
14: cout << "The names in vector in order of insertion: " << endl;
15: for_each(namesInVec.cbegin(), namesInVec.cend(), displayElement);
16:
17: cout << "\nIn order after case sensitive sort:\n";
18: sort(namesInVec.begin(), namesInVec.end());
19: for_each(namesInVec.cbegin(), namesInVec.cend(), displayElement);
20:
21: cout << "\nIn order after sort ignoring case:\n";
22: sort(namesInVec.begin(), namesInVec.end(),
23: [](const string& str1, const string& str2) -> bool // lambda
24: {
25: string str1LC, str2LC; // LC = lowercase
26: str1LC.resize(str1.size()); // create space to store result
27: str2LC.resize(str2.size());
28:
29: // Convert strings (each character) to the lower case
30: transform(str1.begin(), str1.end(), str1LC.begin(), ::tolower);
31: transform(str2.begin(), str2.end(), str2LC.begin(), ::tolower);
```

```
33:     return(str1LC < str2LC);
34:   } // end of lambda
35: ); // end of sort
36:
37:   for_each(namesInVec.begin(), namesInVec.end(), displayElement);
38:
39:   return 0;
40: }
```

### 输出

按插入顺序排列的向量中的名称：
jim Jack Sam Anna
区分大小写排序后的顺序：
Anna Jack Sam jim
不区分大小写排序后的顺序：
Anna Jack jim Sam

### 分析

清单 22.5 非常新颖，因为它使用了模板 Lambda 表达式 `displayElement`，该表达式定义在第 11 和 12 行，并被算法 `for_each()` 在第 15、19 和 37 行使用。`displayElement` 是 `struct DisplayContents<>` 的 Lambda 等效形式，您之前多次使用过它（例如，在第 18.2 清单中用于显示 `std::list` 中的元素，在第 19.2 清单中用于显示 `std::set` 中的元素）。这个一行 Lambda 表达式既通用又强大。

一个相当大的 Lambda 表达式也跨越了第 23 至 34 行，作为 `std::sort()` 的第三个参数！跨越多条语句的 Lambda 需要显式声明返回值类型（`bool`），如第 23 行所示。此 Lambda 表达式实现了一个二元谓词，用于协助不区分大小写的排序，方法是首先将要比较的两个字符串转换为相同的大小写（在本示例中，转换为小写，如第 30 和 31 行所示），然后将转换后的字符串相互比较。这种不区分大小写的排序有助于将 "jim" 放在 "Jack" 之后，如输出所示。

### 注意

> 清单 22.5 中这个异常庞大的 Lambda 表达式是类 `CompareStringNoCase` 的 Lambda 版本，源自清单 21.6，并在清单 21.7 中使用。

| 应做 | 不应做 |
| :--- | :--- |
| 应做：除非另有说明，在捕获列表 ([]) 中提供的状态变量在 Lambda 表达式内不可修改，除非使用 mutable 说明符。 | 不应做：不要忘记 Lambda 表达式是带有 operator() 的类或结构体的无名表示。 |
| 应做：定义参数类型时应大量使用 const，以确保更高的完整性。 | 不应做：不要忘记在 Lambda 表达式的语句块 ({}) 中包含多条语句时显式声明返回类型。 |

## 总结

在本课中，您了解了有助于现代 C++ 编程的重要特性：Lambda 表达式。您了解到 Lambda 表达式基本上是无名函数对象，可以接受参数、具有状态、返回值，并且可以是多行的。您了解了如何在 STL 算法（例如 find()、sort() 或 transform()）中使用 Lambda 表达式来替代函数对象。Lambda 表达式使 C++ 编程快速高效，您应在适用的地方尝试使用它们。

## 问答

Q. Lambda 表达式的状态参数是按值传递还是按引用传递？

A. 当使用捕获列表对 Lambda 表达式进行编程时，如下所示：

```
[var1, var2, ... varN](Types param1, ... ) { ...expression ; }
```

状态参数 var1 和 var2 被复制（即，不是作为引用提供）。如果希望将它们作为引用参数，请使用以下语法：

```
[&Var1, &Var2, ... &varN](Types param1, ... ) { ...expression ; }
```

在这种情况下，需要谨慎，因为对捕获列表中提供的状态变量的修改会在 Lambda 表达式之外继续。

Q. 我可以在 Lambda 表达式中使用函数中的局部变量吗？

A. 可以将局部变量传递到捕获列表中：

```
[var1, var2, ... varN] (Type& param1, ... ) { ...expression ; }
```

如果需要捕获所有变量，请使用以下语法：

```
[=] (Type& Param1, ... ) { ...expression ; }
```

## 研习坊

研习坊提供测验问题，帮助您巩固对所学内容的理解，并提供练习，让您获得使用所学知识的经验。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保您理解答案后再继续下一课。

### 测验

- 1. 编译器如何识别 Lambda 表达式的开始？
- 2. 如何将状态变量传递给 Lambda 函数？
- 3. 如果需要在 Lambda 表达式中提供返回值，该如何操作？

### 练习

- 1. 编写一个 Lambda 二元谓词，帮助按降序对容器中的元素进行排序。
- 2. 编写一个 Lambda 函数，当在 `for_each()` 中使用时，向容器（例如 vector）中添加用户指定的值。

## 第 23 课 STL 算法

标准模板库 (STL) 的重要组成部分是由头文件 `<algorithm>` 提供的一组通用函数，这些函数有助于操作或处理容器的内容。

在本课中，您将学习：

- 帮助对容器中的元素进行计数、搜查、查找、复制和删除的算法
- 如何将元素范围中的值设置为生成器函数或预定义常量的返回值
- 如何对范围中的元素进行排序或分区
- 如何在排序范围的正确位置插入元素
- C++20 受约束算法

### 什么是 STL 算法？

查找、搜索、删除和计数是一些在广泛程序中都有应用的通用算法活动。STL 使用在容器上利用迭代器工作的通用模板函数来解决这些以及许多其他要求。要使用 STL 算法，程序员首先必须包含头文件 `<algorithm>`。

> **注意**
> 
> 虽然大多数算法通过迭代器在容器上工作，但并非所有算法都必然在容器上工作，因此并非所有算法都需要迭代器。例如，`swap()` 只是接受一对值并交换它们。同样，`min()` 和 `max()` 也直接对值工作。

### STL 算法分类

STL 算法大致可分为两类：非变异算法和变异算法。

### 非变异算法

既不改变容器的顺序也不改变其内容的算法称为 *非变异算法*。一些突出的非变异算法在表 23.1 中显示。

### 表 23.1 非变异算法快速参考





| 算法 | 描述 |
|---|---|
| 计数算法 | |
| count() | 查找范围中值与提供的值匹配的所有元素 |
| count_if() | 查找范围中值满足提供的条件的所有元素 |
| 搜索算法 | |
| search() | 在目标范围内搜索给定序列的第一次出现，可以基于元素相等性（即使用运算符 ==）或使用指定的二元谓词 |
| search_n() | 在指定的目标范围内搜索给定值或满足给定谓词的 n 个元素的第一次出现 |

| 函数 | 描述 |
|---|---|
| `find()` | 查找范围中与指定值匹配的第一个元素 |
| `find_if()` | 查找范围中满足指定条件的第一个元素 |
| `find_end()` | 在提供的范围中查找特定子范围的最后一次出现 |
| `find_first_of()` | 在一个范围中提供的任何元素在目标范围内的第一次出现；或者，在重载版本中，查找满足提供的查找条件的元素的第一次出现 |
| `adjacent_find()` | 查找集合中相等或满足提供条件的两个元素 |
| **比较算法** | |
| `equal()` | 比较两个元素的相等性或使用指定的二元谓词来确定相等性 |
| `mismatch()` | 使用指定的二元谓词定位两个元素范围中的第一个差异位置 |
| `lexicographical_compare()` | 比较两个序列之间的元素以确定哪个较小 |

## 可变算法

可变算法是会更改其操作序列的内容或顺序的算法。STL 提供的最有用的可变算法中的一些在表 23.2 中有所描述。

## 表 23.2 可变算法快速参考

| 算法 | 描述 |
|---|---|
| 初始化算法 | |
| fill() | 将指定值分配给指定范围中的每个元素。 |
| fill_n() | 将指定值分配给指定范围中的前 n 个元素。 |
| generate() | 将指定函数对象的返回值分配给提供范围中的每个元素。 |
| generate_n() | 将函数生成的值分配给指定范围中指定数量的值。 |
| 修改算法 | |
| for_each() | 对范围中的每个元素执行操作。当指定参数修改范围时，`for_each` 成为可变算法。 |
| transform() | 将指定的一元函数应用于指定范围中的每个元素。 |
| 复制算法 | |
| copy() | 将一个范围复制到另一个范围。 |
| copy_backward() | 将一个范围复制到另一个范围，并将目标范围中的元素按逆序排列。 |
| 删除算法 | |
| remove() | 从指定范围中删除指定值的元素。 |
| remove_if() | 从指定范围中删除满足指定一元谓词的元素。 |
| remove_copy() | 将源范围中的所有元素复制到目标范围，但指定值的元素除外。 |
| remove_copy_if() | 将源范围中的所有元素复制到目标范围，但满足指定一元谓词的元素除外。 |
| unique() | 比较范围中相邻元素并删除后续重复项。重载版本使用二元谓词。 |
| unique_copy() | 将指定源范围中除相邻重复元素外的所有元素复制到指定目标范围。 |
| 替换算法 | |
| replace() | 将指定范围中与指定值匹配的每个元素替换为替换值。 |
| replace_if() | 将指定范围中由谓词确定的与指定值匹配的每个元素替换为替换值。 |
| 排序算法 | |
| sort() | 使用指定的排序标准对范围中的元素进行排序，该标准是提供严格弱序的二元谓词。sort 可能会更改等效元素的相对位置。 |
| stable_sort() | 工作方式与 sort 非常相似，但也保留顺序。 |
| partial_sort() | 对范围中指定数量的元素进行排序。 |
| partial_sort_copy() | 将元素从指定源范围复制到按排序顺序保存它们的目标范围。 |
| 分区算法 | |
| partition() | 给定指定范围，将元素分为范围内的两组：满足一元谓词的元素排在前面，其余的排在后面。可能不维护集合中元素的相对顺序。 |
| stable_partition() | 将输入范围分为两组——如 `partition` 所做的那样——但保留相对顺序。 |
| 作用于有序容器的算法 | |
| binary_search() | 确定元素是否存在于有序集合中。 |
| lower_bound() | 返回指向有序集合中基于元素值或提供的二元谓词可能插入元素的第一个位置的迭代器。 |
| upper_bound() | 返回指向有序集合中基于元素值或提供的二元谓词可能插入元素的最后一个位置的迭代器。 |

## STL 算法的用法

表 23.1 和 23.2 中提到的 STL 算法的用法最好通过动手编码会话来学习。以下代码示例让您有机会练习并开始将 STL 算法应用于您的程序。

## 查找元素，给定值或条件

给定诸如 vector 之类的容器，STL 算法 find() 和 find_if() 分别帮助您查找与值匹配或满足条件的元素。find() 的用法遵循以下模式：

```
auto element = find(numsInVec.cbegin(), // Start of range
                    numsInVec.cend(),   // End of range
                    numToFind);         // Element to find
```

```
// Check if find() succeeded
if(element != numsInVec.cend())
    cout << "Result: Value found!" << endl;
```

find_if() 类似，要求您提供一元谓词（即返回 true 或 false 的一元函数）作为第三个参数：

```
auto evenNum = find_if(numsInVec.cbegin(), // Start of range
                       numsInVec.cend(),   // End of range
                       [](int element) { return (element % 2) == 0; } );
```

```
if(evenNum != numsInVec.cend())
    cout << "Result: Value found!" << endl;
```

因此，两个 find 函数都返回一个迭代器，您需要使用容器中的 end() 或 cend() 将其进行比较，以验证查找操作是否成功。如果此检查成功，您可以进一步使用该迭代器。清单 23.1 演示了使用 find() 在 vector 中定位值以及使用 find_if() 定位第一个偶数值。

### 输入

### 清单 23.1 使用 find() 在 vector 中定位整数值，并使用在 Lambda 表达式中给定的一元谓词通过 find_if() 定位第一个偶数

```
0: #include <iostream>
1: #include <algorithm>
2: #include <vector>
3:
4: int main()
5: {
6:     using namespace std;
7:     vector<int> numsInVec {2017, 0, -1, 42, 10101, 25 };
8:
9:     cout << "Enter number to find in collection: ";
10: int numToFind = 0;
11: cin >> numToFind;
12:
13: auto element = find(numsInVec.cbegin(), // Start of range
14: numsInVec.cend(), // End of range
15: numToFind); // Element to find
16:
17: // Check if find succeeded
18: if(element != numsInVec.cend())
19: cout << "Value " << *element << " found!" << endl;
20: else
21: cout << "No element contains value " << numToFind << endl;
22:
23: cout << "Finding the first even number using find_if: " << endl;
24:
25: auto evenNum = find_if(numsInVec.cbegin(), // Start range
26: numsInVec.cend(), // End range
27: [](int element) { return (element % 2) == 0; });
28:
29: if(evenNum != numsInVec.cend())
30: {
31: cout << "Number " << *evenNum << " found at position [";
32: cout << distance(numsInVec.cbegin(), evenNum) << "]" << endl;
33: }
34:
35: return 0;
36: }
```

### 输出

第一次运行：
Enter number to find in collection: 42
Value 42 found!
Finding the first even number using find_if:
Number '0' found at position [1]

下一次运行：
Enter number to find in collection: 2016
No element contains value 2016
Finding the first even number using find_if:
Number '0' found at position [1]

### 分析

main() 从第 7 行开始，将一组示例值初始化为整数 vector。find() 在第



第 13 至 15 行查找用户输入的整数。使用 find_if() 定位范围内第一个偶数的操作在第 25 至 27 行中所示。第 27 行是作为 lambda 表达式提供给 find_if() 的一元谓词。当元素能被 2 整除时，该 lambda 表达式返回 true，从而向算法指示该元素满足正在检查的条件。请注意在第 32 行中使用算法 std::distance() 来查找找到的元素相对于容器起始位置的相对位置。

## 注意

> 请注意，清单 23.1 始终检查 find() 或 find_if() 返回的迭代器是否与 end() 有效。此检查绝不能跳过，因为它指示 find() 操作是否成功，不应理所当然地认为一定会成功。

## 根据值或条件计数元素

std::count() 和 count_if() 是有助于在范围内计数元素的算法。std::count() 帮助你计数与某个值匹配的元素数量（通过相等运算符 == 进行测试）：

```
size_t numZeroes = count(numsInVec.cbegin(), numsInVec.cend(), 0);
cout << "Number of instances of '0': " << numZeroes << endl;
```

std::count_if() 帮助你计数满足作为参数提供的一元谓词的元素数量（该谓词可以是函数对象或 lambda 表达式）：

```
// Unary predicate:
template <typename elementType>
bool IsEven(const elementType& number)
{
    return ((number % 2) == 0); // true, if even
}
...
```

```
// Use the count_if algorithm with the unary predicate IsEven:
size_t numEvenNums = count_if(numsInVec.cbegin(),
numsInVec.cend(), IsEven<int>);
cout << "Number of even elements: " << numEvenNums << endl;
```

清单 23.2 中的代码演示了这些函数的用法。

## 输入

## 清单 23.2 使用 std::count() 确定具有特定值的元素数量，并使用 count_if() 确定满足条件的元素数量

```
0: #include <algorithm>
1: #include <vector>
2: #include <iostream>
3:
4: // unary predicate for * _if functions
5: auto IsEven = [](const auto& number) { return (number % 2) == 0; };
6:
7: int main()
8: {
9: using namespace std;
10: vector<int> numsInVec{ 2017, 0, -1, 42, 10101, 25 };
11:
12: size_t numZeroes = count(numsInVec.cbegin(), numsInVec.cend(), 0);
13: cout << "Number of instances of '0': " << numZeroes << endl;
14:
15: size_t numEvenNums = count_if(numsInVec.cbegin(),
16: numsInVec.cend(), IsEven);
17:
18: cout << "Number of even elements: " << numEvenNums << endl;
19: cout << "Number of odd elements: ";
20: cout << numsInVec.size() - numEvenNums << endl;
21:
22: return 0;
23: }
```

## 输出

Number of instances of '0': 1
Number of even elements: 2
Number of odd elements: 4

## 分析

第 12 行使用 count() 来确定向量中 0 的实例数量。同样，第 15 行使用 count_if() 来确定向量中偶数元素的数量。它使用在第 5 行实现为 lambda 表达式的谓词 IsEven。请注意第三个参数，它是一元谓词 IsEven()，在第 5 至 9 行中定义。向量中奇数元素的数量是通过从 size() 返回的向量包含的元素总数中减去 count_if() 的返回值来计算的。

## 在集合中搜索元素或范围

清单 23.1 演示了如何在容器中查找元素。有时，你需要查找一系列值或模式。在这种情况下，你应该使用 search() 或 search_n()。search() 可用于检查一个范围是否包含在另一个范围中：

```
auto range = search(numsInVec.cbegin(), // Start range to search in
numsInVec.cend(), // End range to search in
numsInList.cbegin(), // start range to search for
numsInList.cend()); // End range to search for
```

search_n() 用于查找范围中指定值的 n 个连续实例的第一次出现：

```
auto partialRange = search_n(numsInVec.cbegin(), // Start range
    numsInVec.cend(), // End range
    3, // num items to be searched for
    9); // value to search for
```

两个函数都返回指向找到的模式的第一个实例的迭代器，在使用此迭代器之前，需要将其与 end() 进行检查。清单 23.3 演示了 search() 和 search_n() 的用法。

## 输入

## 清单 23.3 使用 search() 和 search_n() 在集合中查找范围

```
0: #include <algorithm>
1: #include <vector>
2: #include <list>
3: #include <iostream>
4: using namespace std;
5:
6: template <typename T>
7: void DisplayContents(const T& container)
8: {
9:     for(auto element = container.cbegin();
10:         element != container.cend();
11:         ++ element)
12:         cout << element << ' ';
13:
14:     cout << endl;
15: }
16:
17: int main()
18: {
19:     vector<int> numsInVec{ 2017, 0, -1, 42, 10101, 25, 9, 9, 9 };
20:     list<int> numsInList{-1, 42, 10101 };
21:
22:     cout << "The contents of the sample vector are:\n";
23:     DisplayContents(numsInVec);
24:
25:     cout << "The contents of the sample list are:\n";
26:     DisplayContents(numsInList);
27:
28: cout << "search() for the contents of list in vector:\n";
29: auto range = search(numsInVec.cbegin(), // Start range to search in
30: numsInVec.cend(), // End range to search in
31: numsInList.cbegin(), // Start range to search for
32: numsInList.cend()); // End range to search for
33:
34: // Check if search a match
35: if(range != numsInVec.end())
36: {
37: cout << "Sequence in list found in position: ";
38: cout << distance(numsInVec.cbegin(), range) << endl;
39: }
40:
41: cout << "Searching {9, 9, 9} in vector using search_n():\n";
42: auto partialRange = search_n(numsInVec.cbegin(), // Start range
43: numsInVec.cend(), // End range
44: 3, // Count of item to be searched for
45: 9); // Item to search for
46:
47: if(partialRange != numsInVec.end())
48: {
49: cout << "Sequence {9, 9, 9} found in vector at position: ";
50: cout << distance(numsInVec.cbegin(), partialRange) << endl;
51: }
52:
53: return 0;
54: }
```

## 输出

The contents of the sample vector are:
2017 0 -1 42 10101 25 9 9 9
The contents of the sample list are:
-1 42 10101
search() for the contents of list in vector:
Sequence in list found in vector at position: 2
Searching {9, 9, 9} in vector using search_n():
Sequence {9, 9, 9} found in vector at position: 6

## 分析

本示例以两个示例容器（一个向量和一个列表）开始，它们最初填充了示例整数值。search() 用于查找向量中列表的内容，如第 29 行所示。因为你想在整个向量中搜索整个列表的内容，所以你提供一个范围，该范围由两个容器类的 cbegin() 和 cend() 成员方法返回的迭代器所对应。这实际上演示了迭代器将算法与容器连接得多么好。提供这些迭代器的容器的物理特性对算法来说无关紧要，算法只使用迭代器，因此可以无缝地在向量中搜索列表的内容。search_n() 在第 42 行用于查找向量中系列 {9, 9, 9} 的第一次出现。

## 将容器中的元素初始化为特定值

fill() 和 fill_n() 是有助于将给定范围的内容设置为指定值的 STL 算法。fill() 用于在给定范围边界和要插入的值的情况下，覆盖范围中的元素：

```
vector<int> numsInVec(3);

// fill all elements in the container with value 9
fill(numsInVec.begin(), numsInVec.end(), 9);
```

顾名思义，fill_n() 重新赋值指定数量的值。它需要一个起始位置、一个计数和要填充的值：

```
fill_n(numsInVec.begin() + 3, /*count*/ 3, /*fill value*/ -9);
```

清单 23.4 演示了这些算法如何使在 vector<int> 中初始化元素变得容易。

## 输入

## 清单 23.4 使用 fill() 和 fill_n() 在容器中设置初始值

```
0: #include <algorithm>
1: #include <vector>
2: #include <iostream>
3:
4: int main()
5: {
6:     using namespace std;
7:
8:     // Initialize a sample vector with 3 elements
9:     vector<int> numsInVec(3);
10:
11:     // fill all elements in the container with value 9
12:     fill(numsInVec.begin(), numsInVec.end(), 9);
13:
14:     // Increase the size of the vector to hold 6 elements
15:     numsInVec.resize(6);
16:
17:     // Fill the three elements starting at offset position 3 with val
```



18:     fill_n(numsInVec.begin() + 3, 3, -9);
19:
20:     cout << "Contents of the vector are: " << endl;
21:     for(size_t index = 0; index < numsInVec.size(); ++ index)
22:     {
23:         cout << "Element [" << index << "] = ";
24:         cout << numsInVec[index] << endl;
25:     }
26:
27:     return 0;
28: }
```

### Output

Contents of the vector are:
Element [0] = 9
Element [1] = 9
Element [2] = 9
Element [3] = -9
Element [4] = -9
Element [5] = -9

### Analysis

清单 23.4 使用 fill() 和 fill_n() 函数将容器内容初始化为两组不同的值，如第 12 行和第 18 行所示。注意第 15 行中 resize() 函数的使用。你使用它来为总共六个元素创建空间。随后，三个新元素使用第 18 行中的 fill_n() 填充为值 -9。fill() 算法作用于完整范围，而 fill_n() 也可作用于部分范围。

### Tip

你可能已经注意到，清单 23.1、23.2 和 23.3 中的代码使用迭代器的常量版本；也就是说，cbegin() 和 cend() 用于定义容器中访问元素的边界。然而，清单 23.4 通过使用 begin() 和 end() 偏离了这一做法。这仅仅是因为算法 fill() 的目的是修改容器中的元素，而使用不允许更改其指向元素的常量迭代器无法实现这一点。

使用常量迭代器是一种良好实践，但当你需要修改其指向的元素时，可以偏离这一做法。

## 使用 std::generate() 将元素初始化为运行时生成的值

正如 fill() 和 fill_n() 函数用特定值填充集合一样，STL 算法（例如 generate() 和 generate_n()）用于使用一元函数返回的值来初始化集合。

你可以使用 generate() 使用生成器函数的返回值来填充一个范围：

```
generate(numsInVec.begin(), numsInVec.end(), // range
    rand); // generator function returns random values
```

generate_n() 与 generate() 类似，区别在于你提供要赋值的元素数量，而不是范围的结束边界：

```
generate_n(numsInList.begin(), 5, rand);
```

因此，你可以使用这两个算法将容器内容初始化为文件内容（例如）或随机值，如清单 23.5 所示。

### Input

### 清单 23.5 使用 generate() 和 generate_n() 将集合初始化为随机值

```
0: #include <algorithm>
1: #include <vector>
2: #include <list>
3: #include <iostream>
4: #include <ctime>
5:
6: int main()
7: {
8:     using namespace std;
9:     srand(static_cast<int>(time(NULL))); // seed random generator
10:
11:     vector<int> numsInVec(5);
12:     generate(numsInVec.begin(), numsInVec.end(), // range
13:         rand); // generator function
14:
15:     cout << "Elements in the vector are: ";
16:     for(size_t index = 0; index < numsInVec.size(); ++ index)
17:         cout << numsInVec[index] << " ";
18:     cout << endl;
19:
20:     list<int> numsInList(5);
21:     generate_n(numsInList.begin(), 3, rand);
22:
23: cout << "Elements in the list are: ";
24: for(auto element = numsInList.begin();
25:     element != numsInList.end();
26:     ++ element)
27:     cout << *element << ' ';
28:
29: return 0;
30: }
```

### Output

Elements in the vector are: 41 18467 6334 26500 19169
Elements in the list are: 15724 11478 29358 0 0

### Analysis

第 9 行中使用以当前时间作为种子的随机数生成器意味着应用程序每次运行的输出可能都不同。清单 23.5 在第 12 行使用 generate() 来填充向量中的所有元素，并在第 21 行使用 generate_n() 来用生成器函数 rand() 提供的随机值填充列表中的前三个元素。请注意，generate() 函数接受一个范围作为输入，然后对范围中的每个元素调用指定的函数对象 rand()。相比之下，generate_n() 仅接受起始位置。然后它调用指定的函数对象 rand()，调用次数由 count 参数指定，以覆盖那么多元素的内容。容器中超出指定偏移量的元素保持不变。

## 使用 for_each() 处理范围中的元素

for_each() 算法将指定的一元函数对象应用于所提供范围中的每个元素。for_each() 的用法是

```
fnObjType retValue = for_each(start_of_range,
end_of_range,
unaryFunctionObject);
```

这个一元函数对象也可以是接受一个参数的 Lambda 表达式。

返回值表示 for_each() 返回用于处理所提供范围中每个元素的函数对象（或仿函数）。此规范的含义是，使用结构体或类作为函数对象有助于存储状态信息，你可以在 for_each() 完成后查询这些信息。清单 23.6 演示了这一点，它使用函数对象来显示范围中的元素，并使用它来计算显示的元素数量。

### Input

### 清单 23.6 使用 for_each() 显示序列内容

```
0: #include <algorithm>
1: #include <iostream>
2: #include <vector>
3: #include <string>
4: using namespace std;
5:
6: template <typename elementType>
7: struct DisplayElementKeepcount
8: {
9:   int count;
10:   DisplayElementKeepcount() : count(0) {}
11:
12:   void operator()(const elementType& element)
13:   {
14:     ++ count;
15:     cout << element << ' ';
16:   }
17: };
18:
19: int main()
20: {
21:   vector<int> numsInVec{ 2017, 0, -1, 42, 10101, 25 };
22:
23:   cout << "Elements in vector are: " << endl;
24:   DisplayElementKeepcount<int> functor =
25:     for_each(numsInVec.cbegin(), // Start of range
26:              numsInVec.cend(),   // End of range
27:              DisplayElementKeepcount<int>()); // functor
28:   cout << endl;
29:
30:   // Use the state stored in the return value of for_each!
31:   cout << "" << functor.count << " elements displayed" << endl;
32:
33:   string str("for_each and strings!");
34:   cout << "Sample string: " << str << endl;
35:
36:   cout << "Characters displayed using lambda: " << endl;
37:   int numElements = 0;
38:   for_each(str.cbegin(),
39:            str.cend(),
40:            [&numElements](auto c) { cout << c << ' '; ++numElements; }
41:   );
42:   cout << endl;
43:   cout << "" << numElements << " characters displayed" << endl;
44:
45: return 0;
46: }
```

### Output

Elements in vector are:
2017 0 -1 42 10101 25
6 elements displayed
Sample string: for_each and strings!
Characters displayed using lambda:
for__each__and__strings!
21 characters displayed

### Analysis

本示例演示了在第 25 行和第 38 行调用 `for_each()` 的实用性，以及由 `for_each()` 返回的函数对象仿函数，它被编程为在成员变量 `count` 中保存其被调用的次数。

代码包含两个示例范围：一个包含在整数向量 `numsInVec` 中，另一个是 `std::string` 对象 `str`。第一次调用 `for_each()` 使用 `DisplayElementKeepCount` 作为一元谓词，第二次使用 Lambda 表达式。`for_each()` 对所提供范围中的每个元素调用 `operator()`，后者在屏幕上打印元素并递增内部计数器。当 `for_each()` 完成时，会返回函数对象，成员 `count` 决定该对象被使用的次数。在算法返回的对象中存储信息（或状态）的功能在实际编程场景中可能很有用。第 38 行中的 `for_each()` 对 `std::string` 做的事情与第 25 行中的前一个对应项完全相同，只是使用 Lambda 表达式而不是函数对象。请注意，第 38 行中用于类型 `char` 的 Lambda 等价物足够通用，你可以按当前形式在第 25 行中用于类型 `int`（对周围代码进行小幅修改）。

## 使用 std::transform() 对范围执行转换

`std::for_each()` 和 `std::transform()` 相似之处在于它们都会为源范围中的每个元素调用一个函数对象。然而，`std::transform()` 有两个版本。第一个版本接受一元函数，常用于使用 `toupper()` 或 `tolower()` 函数将字符串转换为大写或小写：

```
string str("THIS is A TEST string!");
transform(str.begin(), // start source range
str.end(), // end source range
strLowerCaseCopy.begin(), // start destination range
::tolower); // unary function
```

第二个版本接受二元函数，允许 `transform()` 处理从两个不同范围中取出的一对元素：



## 输入

```cpp
// sum elements from two vectors and store result in a deque
transform(numsInVec1.cbegin(), // start of source range 1
          numsInVec1.cend(),   // end of source range 1
          numsInVec2.cbegin(), // start of source range 2
          sumInDeque.begin(),  // store result in a deque
          plus<int>());        // binary function plus
```

`transform()` 的两个版本始终会将指定转换函数的结果分配到提供的目标范围，这与 `for_each()` 不同，后者仅作用于单个范围。`std::transform()` 的用法在清单 23.7 中演示。

## 清单 23.7 将 std::transform() 与一元函数和二元函数一起使用

```cpp
0: #include <algorithm>
1: #include <string>
2: #include <vector>
3: #include <deque>
4: #include <iostream>
5: #include <functional>
6:
7: int main()
8: {
9:     using namespace std;
10:
11:     string str("THIS is a TEst string!");
12:     cout << "The sample string is: " << str << endl;
13:
14:     string strLowerCaseCopy;
15:     strLowerCaseCopy.resize(str.size());
16:
17:     transform(str.cbegin(), // start source range
18:               str.cend(),   // end source range
19:               strLowerCaseCopy.begin(), // start destination range
20:               ::tolower);   // unary function
21:
22:     cout << "\nResult of 'transform' on the string with 'tolower':\n";
23:     cout << "\"" << strLowerCaseCopy << "\"" << endl << endl;
24:
25:     // Two sample vectors of integers...
26:     vector<int> numsInVec1{ 2017, 0, -1, 42, 10101, 25 };
27:     vector<int> numsInVec2(numsInVec1.size(), -1);
28:
29:     // A destination range for holding the result of addition
30:     deque<int> sumInDeque(numsInVec1.size());
31:     transform(numsInVec1.cbegin(), // start of source range 1
32:               numsInVec1.cend(),   // end of source range 1
33:               numsInVec2.cbegin(), // start of source range 2
34:               sumInDeque.begin(),  // start of destination range
35:              plus<int>());         // binary function
36:
37:     cout << "Result of 'transform' using binary function 'plus': \n";
38:     cout << "Index  Vector1 + Vector2 = Result (in Deque)\n";
39:     for (size_t index = 0; index < numsInVec1.size(); ++index)
40:     {
41:         cout << index << "\t" << numsInVec1[index] << "\t + " <<
42:              numsInVec2[index] << "\t = " <<
43:              sumInDeque[index] << endl;
44:     }
45:
46:     return 0;
47: }
```

## 输出

示例字符串是: THIS is a TEst string!

对字符串使用 'tolower' 的 'transform' 结果：

> "this is a test string!"

使用二元函数 'plus' 的 'transform' 结果：

| 索引 | 向量1 | 向量2 | 结果 (在 Deque 中) |
|---|---|---|---|
| 0 | 2017 | + -1 | = 2016 |
| 1 | 0 | + -1 | = -1 |
| 2 | -1 | + -1 | = -2 |
| 3 | 42 | + -1 | = 41 |
| 4 | 10101 | + -1 | = 10100 |
| 5 | 25 | + -1 | = 24 |

## 分析

此示例演示了 `std::transform()` 的两个版本：一个使用一元函数 `tolower()` 作用于单个范围（如第 20 行所示），另一个作用于两个范围并使用二元函数 `plus()`（如第 36 行所示）。第一个版本将字符串的字符逐个转换为小写。如果使用 `toupper()` 代替 `tolower()`，则可实现转换为大写。`std::transform()` 的另一个版本（如第 32 至 36 行所示）作用于从两个输入范围（在此示例中为两个向量）获取的元素，并以 STL 函数 `plus()`（由头文件 `<functional>` 提供）形式的二元谓词将它们相加。`std::transform()` 每次取一对元素，将其提供给二元函数 `plus`，并将结果分配给目标范围中的一个元素——该元素恰好属于 `std::deque` 容器。请注意，用于保存结果的容器的更改纯粹是为了演示目的，以展示迭代器可以多好地将容器及其实现与 STL 算法抽象开来。`transform()` 是一种算法，它处理范围，实际上不需要知道实现这些范围的容器的详细信息。因此，输入范围恰好位于 `vector` 中，输出范围恰好位于 `deque` 中，一切运行良好——只要定义范围的边界（作为 `transform` 的输入参数提供）是有效的。

## 复制和删除操作

STL 提供三个突出的复制函数：`copy()`、`copy_if()` 和 `copy_backward()`。`copy()` 以正向方向将源范围的内容分配给目标范围：

```cpp
auto lastElement = copy(numsInList.cbegin(), // start source range
                        numsInList.cend(),   // end source range
                        numsInVec.begin());  // start dest range
```

`copy_if()` 在你提供的一元谓词返回 `true` 时复制元素：

```cpp
// copy odd numbers from list into vector
copy_if(numsInList.cbegin(), numsInList.cend(),
        lastElement, // copy position in dest range
        [](int element) { return ((element % 2) == 1); });
```

`copy_backward()` 以反向方向将内容分配给目标范围：

```cpp
copy_backward(numsInList.cbegin(),
              numsInList.cend(),
              numsInVec.end());
```

另一方面，`remove()` 删除容器中与指定值匹配的元素：

```cpp
// Remove all instances of '0', resize vector using erase()
auto newEnd = remove(numsInVec.begin(), numsInVec.end(), 0);
numsInVec.erase(newEnd, numsInVec.end());
```

`remove_if()` 使用一元谓词，并删除容器中谓词求值为 `true` 的元素：

```cpp
// Remove all odd numbers from the vector using remove_if
newEnd = remove_if(numsInVec.begin(), numsInVec.end(),
                   [](int num) { return ((num % 2) == 1); }); //predicate
numsInVec.erase(newEnd, numsInVec.end()); // resizing
```

清单 23.8 演示了复制和删除函数的用法。

## 输入

## 清单 23.8 使用 copy()、copy_if()、remove() 和 remove_if() 将列表复制到向量中并删除零和偶数

```cpp
0: #include <algorithm>
1: #include <vector>
2: #include <list>
3: #include <iostream>
4: using namespace std;
5:
6: template <typename T>
7: void DisplayContents(const T& container)
8: {
9:    for_each(container.begin(), container.end(),
10:      [](const auto& element) {cout << element << ' '; });
11:
12:   cout << "\n Number of elements: " << container.size() << endl;
13: }
14:
15: int main()
16: {
17:   list<int> numsInList{ 2017, 0, -1, 42, 10101, 25 };
18:
19:   cout << "Source(list) contains:" << endl;
20:   DisplayContents(numsInList);
21:
22:   // Initialize vector to hold 2x elements as the list
23:   vector<int> numsInVec(numsInList.size() * 2);
24:
25:   auto lastElement = copy(numsInList.cbegin(), // start source range
26:                             numsInList.cend(), // end source range
27:                             numsInVec.begin()); // start dest range
28:
29:   // copy odd numbers from list into vector
30:   copy_if(numsInList.cbegin(), numsInList.cend(),
31:           lastElement,
32:           [](int element){return((element % 2) != 0);});
33:
34:   cout << "Destination(vector) after copy and copy_if:\n";
35:   DisplayContents(numsInVec);
36:
37:   // Remove all instances of '0', resize vector using erase()
38:   auto newEnd = remove(numsInVec.begin(), numsInVec.end(), 0);
39:   numsInVec.erase(newEnd, numsInVec.end());
40:
41:   // Remove all odd numbers from the vector using remove_if
42:   newEnd = remove_if(numsInVec.begin(), numsInVec.end(),
43:     [](int element) {return((element % 2) != 0);});
44:     numsInVec.erase(newEnd, numsInVec.end()); // resizing
45:
46:     cout << "Destination(vector) after remove, remove_if, erase:\n";
47:     DisplayContents(numsInVec);
48:
49:     return 0;
50: }
```

## 输出

源(列表)包含：
2017 0 -1 42 10101 25 | 元素数量：6
复制和 copy_if 后的目标(向量)：
2017 0 -1 42 10101 25 -1 2017 -1 10101 25 0 0 | 元素数量：12
删除、remove_if 和 erase 后的目标(向量)：
42 | 元素数量：1

## 分析

`copy()` 的用法在第 25 行演示，它将列表的内容复制到向量中。`copy_if()` 在第 30 行使用，并将源范围 `numsInList` 中的所有奇数复制到目标范围 `numsInVec` 中，起始位置为 `copy()` 返回的迭代器位置 `lastElement`。第 38 行的 `remove()` 从 `numsInVec` 中删除所有 0 的实例。第 42 行的 `remove_if()` 删除所有奇数。

## 注意

> 清单 23.8 中的 `DisplayContainer<>` 函数版本与清单 23.3 中的版本不同，因为它使用了 `for_each()` 和 lambda 表达式。

## 警告

> 清单 23.8 演示了 `remove()` 和 `remove_if()` 都返回指向容器新末尾的迭代器。但是，容器 `numsInVec` 尚未调整大小。元素已被删除算法删除，其他元素已向前移动，但大小保持不变，这意味着向量末尾存在值。要调整容器大小（这一点很重要；否则，末尾会有不需要的值），您需要在后续调用 `erase()` 时使用 `remove()` 或 `remove_if()` 返回的迭代器，如第 39 行和第 44 行所示。





## 根据条件替换值和替换元素

replace() 和 replace_if() 是 STL 算法，分别用于替换集合中等于提供的值或满足给定条件的元素。

replace() 基于比较运算符 (==) 的返回值来替换元素：

```
cout << "Using 'std::replace' to replace value 5 by 8" << endl;
replace(numsInVec.begin(), numsInVec.end(), 5, 8);
```

replace_if() 期望一个用户指定的一元谓词，对每个需要替换的值返回 true。

```
cout << "Using 'std::replace_if' to replace even values by -1" << endl;
replace_if(numsInVec.begin(), numsInVec.end(),
           [](int element) { return ((element % 2) == 0); }, -1);
```

这些函数的用法在清单 23.9 中演示。

### 输入

### 清单 23.9 使用 replace() 和 replace_if() 替换指定范围内的值

```
0: #include <iostream>
1: #include <algorithm>
2: #include <vector>
3: using namespace std;
4:
5: template <typename T>
6: void DisplayContents(const T& container)
7: {
8:   for_each(container.begin(), container.end(),
9:            [](const auto& element) { cout << element << ' '; });
10:
11:   cout << endl;
12: }
13:
14: int main()
15: {
16:   vector<int> numsInVec{232, 5, -98, -3, 5, 0, 987};
17:
18:   cout << "The initial contents of vector:\n";
19:   DisplayContents(numsInVec);
20:
21:   replace(numsInVec.begin(), numsInVec.end(), 5, 8);
22:
23:   cout << "After replacing value 5 by 8\n";
24:   DisplayContents(numsInVec);
25:   replace_if(numsInVec.begin(), numsInVec.end(),
26:           [](int element) { return ((element % 2) == 0); }, -1);
27:   cout << "After replacing even values by -1:\n";
28:   DisplayContents(numsInVec);
29:
30:   return 0;
31: }
```

### 输出

The initial contents of vector:
232 5 -98 -3 5 0 987
After replacing value 5 by 8
232 8 -98 -3 8 0 987
After replacing even values by -1:
-1 -1 -3 -1 -1 987

### 分析

此示例创建一个带有初始值的 vector<int> 容器。第 21 行演示了使用 replace_if() 将所有 5 替换为 8。第 25 行演示了使用带有识别偶数谓词的 replace_if()。这些偶数中的每一个都被替换为 -1，如输出所示。

## 在有序集合中排序和搜索以及删除重复项

对有序范围进行排序和搜索是实际应用中常见的需求。你经常会有一组需要排序的信息，例如为了展示目的。你可以使用 STL 的 sort() 算法来对容器进行排序：

```
sort(numsInVec.begin(), numsInVec.end()); // ascending order
```

此版本的 sort() 使用 std::less<> 作为默认二元谓词，该谓词使用向量中类型实现的运算符 <=。你可以提供自己的谓词来更改排序顺序，使用重载版本：

```
sort(numsInVec.begin(), numsInVec.end(),
         [](int lhs, int rhs) {return (lhs > rhs); }); // descending order
```

同样，在显示集合之前需要删除重复项。要删除相邻放置的重复值，请使用算法 unique()：

```
auto newEnd = unique(numsInVec.begin(), numsInVec.end());
numsInVec.erase(newEnd, numsInVec.end()); // to resize
```

要在有序容器中搜索，请使用 binary_search()：

```
bool elementFound = binary_search(numsInVec.begin(), numsInVec.end(), 2021);
if(elementFound)
  cout << "Element found in the vector!" << endl;
```

### 输入

### 清单 23.10 使用 sort()、binary_search() 和 unique()

```
0: #include <algorithm>
1: #include <vector>
2: #include <string>
3: #include <iostream>
4: using namespace std;
5:
6: template <typename T>
7: void DisplayContents(const T& container)
8: {
9:   for_each(container.begin(), container.end(),
10:           [](const auto& element) { cout << element << ' '; });
11: }
12:
13: int main()
14: {
15:   vector<string> names{"John", "jack", "sean", "Anna"};
16:
17:   // insert a duplicate
18:   names.push_back("jack");
19:
20:   cout << "The initial contents of the vector are:\n";
21:   DisplayContents(names);
22:
23:   cout << "\nThe sorted vector contains names in the order:\n";
24:   sort(names.begin(), names.end());
25:   DisplayContents(names);
26:
27:   cout << "\nSearching for \"John\" using 'binary_search':\n";
28:   bool found = binary_search(names.begin(), names.end(), "John");
29:
30:   if(found)
31:     cout << "Result: \"John\" was found in the vector!\n";
32:   else
33:     cout << "Element not found " << endl;
34:
35:   // Erase adjacent duplicates
36:   auto newEnd = unique(names.begin(), names.end());
37:   names.erase(newEnd, names.end());
38:
39:   cout << "The contents of the vector after using 'unique':\n";
40:   DisplayContents(names);
41:
42:   return 0;
43: }
```

### 输出

The initial contents of the vector are:
John jack sean Anna jack
The sorted vector contains names in the order:
Anna John jack jack sean
Searching for "John" using the 'binary_search':
Result: "John" was found in the vector!
The contents of the vector after using 'unique':
Anna John jack sean

### 分析

该清单首先在第 24 行对示例向量 names 进行排序，然后在第 28 行使用 binary_search() 在其中查找 "John"。同样，std::unique() 在第 36 行用于删除相邻重复项的第二次出现。请注意，unique() 与 remove() 类似，不会调整容器大小。它会导致值移动，但不会减少元素总数。为确保容器尾部没有不需要或未知的值，请始终在调用 unique() 后跟随 vector::erase()，使用 unique() 返回的迭代器，如第 37 行所示。

### 注意

> Algorithms such as binary_search() are effective only in sorted containers. Use of this algorithm on an unsorted vector can have undesirable consequences.

### 注释

> The usage of stable_sort() is the same as the usage of sort(), which you saw earlier. stable_sort() ensures that the relative order of the sorted elements is maintained. Maintaining relative order comes at the cost of performance—a factor that needs to be kept in mind, especially if the

## 分区范围

std::partition() 将输入范围分为两个部分——一部分满足一元谓词，另一部分不满足：

```
bool IsEven(const int& num) // unary predicate
{
    return ((num % 2) == 0);
}
...
partition(numsInVec.begin(), numsInVec.end(), IsEven);
```

但是，std::partition() 不保证每个分区内元素的相对顺序。当需要保持相对顺序时，应使用 std::stable_partition()：

```
stable_partition(numsInVec.begin(), numsInVec.end(), IsEven);
```

### 输入

### 清单 23.11 使用 partition() 和 stable_partition() 将整数范围分区为偶数和奇数值

```
0: #include <algorithm>
1: #include <vector>
2: #include <iostream>
3: using namespace std;
4:
5: auto IsEven = [](const int& num) { return ((num % 2) == 0); };
6:
7: template <typename T>
8: void DisplayContents(const T& container)
9: {
10:   for_each(container.begin(), container.end(),
11:           [](auto& element) { cout << element << ' '; });
12:
13:   cout << "\n| Number of elements: " << container.size() << endl;
14: }
15:
16: int main()
17: {
18:   vector<int> numsInVec{ 2017, 0, -1, 42, 10101, 25 };
19:
20:   cout << "The initial contents: " << endl;
21:   DisplayContents(numsInVec);
22:
23:   vector<int> vecCopy(numsInVec);
24:
25:   cout << "The effect of using partition(): " << endl;
26:   partition(numsInVec.begin(), numsInVec.end(), IsEven);
27:   DisplayContents(numsInVec);
28:
29:   cout << "The effect of using stable_partition()." << endl;
30:   stable_partition(vecCopy.begin(), vecCopy.end(), IsEven);
31:   DisplayContents(vecCopy);
32:
33:   return 0;
34: }
```

### 输出

The initial contents:
2017 0 -1 42 10101 25 | Number of elements: 6
The effect of using partition():
42 0 -1 10101 25 | Number of elements: 6
The effect of using stable_partition().
0 42 2017 -1 10101 25 | Number of elements: 6

### 分析

该代码将向量 `numsInVec` 中包含的一组整数分区为偶数和奇数值。此分区首先使用 `std::partition()` 完成，如第 26 行所示，然后在副本上重复，使用第 30 行的 `stable_partition()`。为了能够比较，你将示例范围 `numsInVec` 复制到 `vecCopy`；前者使用 `partition()` 进行分区，后者使用 `stable_partition()` 进行分区。使用 `stable_partition()` 而非 `partition()` 的效果在输出中很明显。`stable_partition()` 保持每个分区中元素的相对顺序。请注意，保持此顺序会带来性能损失，这可能很小，如本例所示，也可能很大，具体取决于范围中包含的对象类型。

> stable_partition() is slower than partition(), and therefore you should use it only when the relative order of elements in a container is important.

## 在有序集合中插入元素





在有序集合中以正确的相对位置插入新元素非常重要。STL 提供了诸如 `lower_bound()` 和 `upper_bound()` 之类的函数来协助满足此需求：

```cpp
auto minInsertPos = lower_bound(names.begin(), names.end(),
                                "Brad Pitt");
// alternatively:
auto maxInsertPos = upper_bound(names.begin(), names.end(),
                                "Brad Pitt");
```

因此，`lower_bound()` 和 `upper_bound()` 返回指向有序范围中可插入元素而不破坏排序顺序的最小和最大位置的迭代器。

清单 23.12 演示了如何使用 `lower_bound()` 在有序名称列表的最小位置插入元素。

### 清单 23.12 使用 `lower_bound()` 和 `upper_bound()` 在有序集合中插入

### 输入

```cpp
#include <algorithm>
#include <list>
#include <string>
#include <iostream>
using namespace std;

template <typename T>
void DisplayContents(const T& container)
{
   for_each(container.begin(), container.end(),
            [](const auto& element) {cout << element << ' '; });
}

int main()
{
   list<string> names{ "John", "Brad", "jack", "sean", "Anna" };

  cout << "Sorted contents of the list are: " << endl;
  names.sort();
  DisplayContents(names);

  cout << "\nLowest index where \"Brad\" can be inserted is: ";
  auto minPos = lower_bound(names.begin(), names.end(), "Brad");
  cout << distance(names.begin(), minPos) << endl;

  cout << "The highest index where \"Brad\" can be inserted is: ";
  auto maxPos = upper_bound(names.begin(), names.end(), "Brad");
  cout << distance(names.begin(), maxPos) << endl;

  cout << "List after inserting Brad in sorted order: " << endl;
  names.insert(minPos, "Brad");
  DisplayContents(names);

  return 0;
}
```

### 输出

列表的有序内容为：
Anna Brad John jack sean
可以插入 "Brad" 的最低索引为：1
可以插入 "Brad" 的最高索引为：2
按有序插入 Brad 后的列表：
Anna Brad Brad John jack sean

### 分析

元素可以插入到有序集合中的两个潜在位置：一个由 lower_bound() 返回，是最低位置（最接近集合开头），另一个是 upper_bound() 返回的迭代器，是最高位置（最远离集合开头）。在清单 23.12 的情况下，要插入的字符串 "Brad" 已经存在于有序集合中，因此下界和上界不同（否则它们将是相同的）。这些函数的用法分别在第 22 行和第 26 行中显示。如输出所示，使用 lower_bound() 返回的迭代器将字符串插入列表（如第 30 行所示），可使列表保持其有序状态。因此，这些算法可帮助你在集合中的某个点进行插入，而不会破坏内容的有序性。使用 upper_bound() 返回的迭代器同样可行。

## 在 C++20 中使用 std::accumulate() 执行折叠操作

std::accumulate() 于 2020 年引入，可帮助你对容器中的元素执行累积操作。accumulate 的最简单形式可以对元素求和或求积，如本示例所示：

```cpp
accumulate(container.cbegin(), // start source range
           container.cend(), // end source range
           0, // initial value of the sum
           binaryfunc); // optional, binary function to apply
```

### 提示

要使用算法 `std::accumulate`，请包含此头文件：

```cpp
#include <numeric>
```

### 清单 23.13 使用 std::accumulate 确定容器中所有元素的和与积

### 输入

```cpp
#include <numeric>
#include <vector>
#include <iostream>
using namespace std;

int main()
{
  vector<int> integers{ 1, 2, 3, 4 };
  int sum = std::accumulate(integers.cbegin(), integers.cend(), 0);
  cout << "Sum of elements: " << sum << endl;

  int product = std::accumulate(integers.cbegin(), integers.cend(), 1,
    [](auto mul1, auto mul2) { return mul1 * mul2; });
  cout << "The product is: " << product << endl;

  return 0;
}
```

### 输出

元素之和：10
乘积为：24

### 分析

第 8 行演示了最简单的变体，其中 `std::accumulate` 执行向容器中添加元素的默认功能。初始值已提供为 0，如果你提供另一个值，那也会影响加法结果。在第 11 行和第 12 行中，你会看到一种变体，其中以 lambda 表达式的形式提供了一个二元函数，用于返回所提供的两个参数的乘积。`std::accumulate` 是一种通用实现，可用于所有 STL 容器以及多种类型。

## C++20 受约束算法

你可能已经注意到，迄今介绍的算法都需要显式指定范围。例如，在清单 23.1 中使用 `std::find()` 时：

```cpp
auto element = find(numsInVec.cbegin(),    // Start of range
                    numsInVec.cend(),      // End of range
                    numToFind);            // Element to find

if (element != numsInVec.cend())
    cout << "Value " << element << " found!" << endl;
```

本示例指定要操作的范围从 `numsInVec.cbegin()` 开始，在 `numsInVec.end()` 之前结束。

从 C++20 开始，你可以使用命名空间 `std::ranges` 中算法的受约束版本。你只需提供容器对象，而无需在需要算法对包含的每个元素工作时指定范围的开头和结尾，如下所示：

```cpp
auto element = std::ranges::find(numsInVec, numToFind);
if (element != numsInVec.end())
    cout << "Value " << element << " found!" << endl;
```

好消息是，许多——甚至大多数——算法都有受约束版本，如清单 23.14 所示。

### 清单 23.14 使用 C++20 受约束算法在范围中查找、排序、填充和修改元素

### 输入

```cpp
#include <algorithm>
#include <vector>
#include <string>
#include <iostream>
using namespace std;

template <typename T>
void DisplayContents(const T& container)
{
    for (const auto& element : container)
       cout << element << ' ';

    cout << endl;
}

int main()
{
    vector<int> numsInVec{ 2021, -1, 42, 404949, -981 };
    cout << "Initial contents of vector: ";
    DisplayContents( numsInVec );

    cout << "Enter integer to search for: ";
    int numToFind = 0;
    cin >> numToFind;

    auto element = std::ranges::find( numsInVec, numToFind );
    if ( element != numsInVec.end() )
    {
        cout << "Value " << *element << " found!" << endl;
    }
    else
    {
        cout << "The number isn't in the range\n";
    }

    std::ranges::sort( numsInVec );
    cout << "Sorting the range now\n";
    DisplayContents( numsInVec );

    std::ranges::fill( numsInVec, 0 );
    cout << "Reset vector contains: ";
    DisplayContents( numsInVec );

    string strHello( "Hello C++20 constrained algorithms" );
    cout << "Original string: " << strHello << endl;
    std::ranges::for_each( strHello, []( auto& c ) { c = ::tolower( c ); } );
    cout << "In lower case: " << strHello << endl;
    return 0;
}
```

### 输出

向量的初始内容：2021 -1 42 404949 -981
输入要查找的整数：42
找到值 42！
正在对范围进行排序
-981 -1 42 2021 404949
重置后的向量包含：0 0 0 0 0
原始字符串：Hello C++20 constrained algorithms
小写形式：hello c++20 constrained algorithms





## Analysis

示例在第25行使用`ranges::find()`来查找你在范围中提供的整数，第31行的`ranges::sort()`按升序组织向量的内容。`ranges::fill()`用于重置所有元素，`ranges::for_each()`用于将字符串中的每个字符转换为小写。这些受约束算法的特别之处在于，它们不一定要求你指定范围的起始和结束限制（但如果你需要算法作用于输入集合的一部分，可以这样做）。

| 应做 | 不应做 |
| :--- | :--- |
| 应做：在使用`remove()`、`remove_if()`或`unique()`等算法后，记得使用容器的`erase()`成员方法来调整容器大小。 | 不应做：在调用`unique()`删除重复的相邻值之前，不要忘记使用`sort()`对容器进行排序。`sort()`确保同一值的所有元素相互相邻对齐，从而使`unique()`生效。 |
| 应做：在使用之前，始终检查由`find()`、`find_if()`、`search()`或`search_n()`函数返回的迭代器的有效性，方法是将其与容器的末尾进行比较。 | 不应做：不要在随机选择的位置向已排序的容器中插入元素。相反，应使用`lower_bound()`或`upper_bound()`返回的位置进行插入，以确保元素的排序顺序不受干扰。 |
| 应做：当已排序元素的相对顺序很重要时，应选择`stable_partition()`而非`partition()`，并选择`stable_sort()`而非`sort()`。 | 不应做：不要忘记`binary_search()`仅用于已排序的容器。 |

## Summary

在本课中，你了解了STL最重要、最强大的方面之一：算法。你了解了不同类型的算法，并得益于示例，你现在应该对算法的应用有了更清晰的认识。

## Q&A

**Q. 我会在关联容器（如`std::set`）上使用变异算法（如`std::transform()`）吗？**

**A.** 即使可能，也不应该这样做。关联容器在插入时会对元素进行排序，元素的相对位置在`find()`等函数以及容器效率方面起着重要作用。因此，不应在STL集合上使用变异算法，如`std::transform()`。

**Q. 我需要将顺序容器中每个元素的内容设置为特定值。我应该使用`std::transform()`来做到这一点吗？**

**A.** 虽然可以使用`std::transform()`来做到这一点，但`fill()`和`fill_n()`更适合此任务。

**Q. `copy_backward()`会反转目标容器中元素的内容吗？**

**A.** 不会。STL算法`copy_backward()`反转的是元素复制的顺序，而不是元素存储的顺序；也就是说，它从范围的末尾开始，一直到顶部。要反转集合的内容，你应该使用`std::reverse()`。

**Q. 我应该在列表上使用`std::sort()`吗？**

**A.** `std::sort()`可以像在任何其他顺序容器上一样用于列表。但是，列表需要维护一个特殊属性，即对列表的操作不会使现有迭代器失效——这是`std::sort()`无法保证维持的属性。因此，STL列表以成员函数`list::sort()`的形式提供了`sort()`算法，应该使用它，因为它保证即使列表中元素的相对位置发生了变化，指向列表中元素的迭代器也不会失效。

**Q. 在向已排序范围插入元素时，使用`lower_bound()`或`upper_bound()`等函数为什么很重要？**

**A.** 这些函数分别提供可以将元素插入已排序集合而不扰乱排序顺序的第一个和最后一个位置。

## Workshop

工作坊提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你有机会使用所学知识。在查看附录E中的答案之前，请尝试回答测验和练习问题，并确保你理解答案后再继续下一课。

### Quiz

- 1. 你需要从列表中删除满足特定条件的项目。你会使用`std::remove_if()`还是`list::remove_if()`？

- 2. 你有一个类类型为`ContactItem`的列表。在没有显式指定二元谓词的情况下，`list::sort()`函数如何对这种类型的项目进行排序？

- 3. `generate()` STL算法调用生成器函数的频率是多少？

- 4. `std::transform()`与`std::for_each()`有什么区别？

### Exercises

- 1. 编写一个二元谓词，接受字符串作为输入参数，并基于不区分大小写的比较返回一个值。

- 2. 演示STL算法（如`copy()`）如何使用迭代器执行其功能，而无需了解目标集合的性质，方法是在两个不同容器中保存的两个序列之间进行复制。

- 3. 你正在编写一个应用程序，记录星辰升起在地平线上的特征，按其升起的顺序记录。在天文学中，星辰的大小以及它们相对升起和落下序列的信息很重要。如果你要根据星辰的大小对这个星辰集合进行排序，你会使用`std::sort`还是`std::stable_sort`？

## Lesson 24. Adaptive Containers: Stack and Queue

标准模板库（STL）提供可以适应其他容器以模拟栈和队列行为的容器。在内部使用其他容器并呈现不同行为的容器称为适应性容器。

在本课中，你将学习

- 栈和队列的行为特征
- 使用STL栈
- 使用STL队列
- 使用STL优先队列

### 栈和队列的行为特征

栈和队列类似于数组或列表，但对元素的插入、访问和删除方式有限制。它们的行为特征完全由插入时元素的位置或可以从容器中删除的元素的位置决定。

### 栈

栈是LIFO（后进先出）系统，元素可以在容器顶部插入或删除。栈可以想象成一叠盘子。最后放入栈的盘子将是第一个被拿走的。中间和底部的盘子无法检查。这种涉及在顶部添加和删除元素的组织方式在图24.1中有所说明。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_625_0.png)

### 图24.1 对栈的操作。

盘子栈的这种行为在通用STL容器`std::stack`中得到模拟。

### 提示

要使用`std::stack`，请包含头文件

```
#include <stack>
```

### 队列

队列是FIFO（先进先出）系统，一个元素可以插入到前一个元素之后，最先插入的元素最先被删除。队列可以想象成邮局等待买邮票的人群，那些更早加入队列的人更早离开。这种涉及在后部添加但在前部删除元素的组织方式在图24.2中有所说明。

| 插入（在后部） | 元素 N | ... | 元素 1 | 元素 0 | 删除（在前部） |
|---|---|---|---|---|---|

### 图24.2 对队列的操作。

队列的这种行为在通用STL容器`std::queue`中得到模拟。

### 提示

要使用`std::queue`，请包含头文件

```
#include <queue>
```

### 使用STL stack类

`stack`是一个STL类，需要包含头文件`<stack>`。它是一个泛型类，允许在顶部插入和删除元素，不允许访问或检查中间的元素。从这个意义上说，`std::stack`的行为与一叠盘子非常相似。

### 实例化栈

`std::stack`由某些STL实现定义如下：

```
template <


template <
    class elementType,
    class Container = deque<elementType>
> class Stack;

参数 `elementType` 是栈收集的对象类型。第二个模板参数 `Container` 是栈的默认底层容器实现类。`std::deque` 是栈内部数据存储的默认值，可以被 `std::vector` 或 `std::list` 替换。因此，整数栈的实例化如下：

```
std::stack<int> numsInStack;
```

如果要创建任意类型对象的栈，例如 `Tuna`，请使用以下内容：

```
std::stack<Tuna> tunasInStack;
```

要创建使用不同底层容器的栈，请使用：

```
std::stack<double, vector<double>> doublesStackedInVec;
```

清单 24.1 演示了不同的实例化技术。

### 输入

### 清单 24.1 实例化 STL 栈

```
0: #include <stack>
1: #include <vector>
2:
3: int main()
4: {
5:     using namespace std;
6:
7:     // A stack of integers
8:     stack<int> numsInStack;
9:
10:    // A stack of doubles
11:    stack <double> dblsInStack;
12:
13:    // A stack of doubles contained in a vector
14:    stack<double, vector<double>> doublesStackedInVec;
15:
16:    // initializing one stack to be a copy of another
17:    stack<int> numsInStackCopy(numsInStack);
18:
19:    return 0;
20: }
```

### 输出

此代码片段不产生任何输出

### 分析

本示例不产生任何输出，但演示了 STL 栈容器的模板实例化。第 8 行和第 11 行分别实例化了两个栈对象，用于保存 int 和 double 类型的元素。第 14 行也实例化了一个 double 栈，但指定了第二个模板参数——栈内部应使用的集合类类型，即 vector。如果未提供此第二个模板参数，栈会自动默认使用 std::deque。最后，第 17 行演示了一个栈对象可以作为另一个栈对象的副本构造。

## 栈成员函数

栈会调整另一个容器（如 deque、list 或 vector），通过限制元素的插入或删除方式来实现其功能，以提供严格符合栈式机制预期的行为。表 24.1 描述了栈类的公共成员函数，并演示了它们在整数栈上的用法。

表 24.1 std::stack 的常用成员函数

| 函数 | 描述 | 示例 |
|---|---|---|
| push() | 在栈顶插入一个元素 | numsInStack.push(25); |
| pop() | 移除栈顶的元素 | numsInStack.pop(); |
| empty() | 测试栈是否为空；返回 bool | if (numsInStack.empty()) DoSomething(); |
| size() | 返回栈中元素的数量 | size_t numElements = numsInStack.size(); |
| top() | 获取栈中最顶部元素的引用 | cout << "Element at the top = " << numsInStack.top(); |

如表所示，栈的公共成员函数仅公开允许在符合栈行为的位置进行插入和删除的方法。也就是说，即使底层容器可能是 deque、vector 或 list，该容器的功能也未被暴露，以强制执行栈的行为特征。

### 使用 push() 和 pop() 在栈顶进行插入和删除

元素的插入是通过使用成员方法 stack<T2>::push() 完成的：

```
numsInStack.push(25); // 25 is atop the stack
```

栈按定义允许访问栈顶的元素。你使用成员方法 top()：

```
cout << numsInStack.top() << endl;
```

### 输入

### 清单 24.2 使用整数栈

```
0: #include <stack>
1: #include <iostream>
2: 
3: int main()
4: {
5:     using namespace std;
6:     stack<int> numsInStack;
7:     // push: insert values at top of the stack
8:     cout << "Pushing (25, 10, -1, 5) on stack in that order:\n";
9:     numsInStack.push(25);
10:    numsInStack.push(10);
11:    numsInStack.push(-1);
12:    numsInStack.push(5);
13:    
14:    cout << "Stack contains " << numsInStack.size() << " elements\n";
15:    while(numsInStack.size() != 0)
16:    {
17:        cout << "Popping topmost element: " << numsInStack.top() << endl;
18:        numsInStack.pop(); // pop: removes topmost element
19:    }
20:    
21:    if(numsInStack.empty()) // true: due to previous pop()s
22:        cout << "Popping all elements empties stack!\n";
23:    
24:    return 0;
25: }
```

### 输出

按该顺序将 (25, 10, -1, 5) 压入栈中：
栈中包含 4 个元素
弹出最顶部元素：5
弹出最顶部元素：-1
弹出最顶部元素：10
弹出最顶部元素：25
弹出所有元素后栈为空！

### 分析

本示例首先通过在第 9 行至第 13 行使用 stack::push() 函数将数字插入到整数栈 numsInStack 中。然后它通过使用 stack::pop() 删除元素。由于栈仅允许访问最顶部的元素，栈顶元素可以使用成员方法 stack::top() 访问，如第 18 行所示。可以通过使用 stack::pop() 一次从栈中删除一个元素，如第 19 行所示。围绕它的 while 循环确保 pop() 操作重复执行，直到栈为空。从被弹出元素的顺序可以看出，最后插入的元素最先被弹出，演示了栈典型的 LIFO 行为。

清单 24.2 演示了栈类的五个成员函数。请注意，push_back() 和 insert()（这些函数可用于所有作为栈类底层容器使用的 STL 顺序容器）不可用作栈的公共成员函数。迭代器也是如此，迭代器可帮助你查看容器中不在顶部的元素。栈仅公开栈顶元素，不公开其他内容。

## 使用 STL queue 类

在 STL 中，queue 是一个模板类，需要包含头文件 <queue>。它是一个泛型类，仅允许在末尾插入元素，仅允许在前端移除元素。队列不允许访问或检查中间的元素；但是，可以访问开头和结尾的元素。从某种意义上说，std::queue 的行为与超市收银台排队的人群非常相似。

## 实例化队列

std::queue 定义为

```
template <
    class elementType,
    class Container = deque<elementType>
> class queue;
```

在这里，elementType 是队列对象收集的元素类型。Container 是 std::queue 类用于维护其数据的集合类型。std::list、vector 和 deque 都是此模板参数的可能候选项，deque 是默认值。

整数队列的最简单实例化如下：

```
std::queue<int> numsInQ;
```

如果要创建包含 double 类型元素且内部使用 std::list（而不是默认的 deque）的队列，请使用以下内容：

```
std::queue<double, list<double>> dblsQInList;
```

就像栈一样，队列也可以作为另一个队列的副本实例化：

```
std::queue<int> copyQ(numsQ);
```

### 输入

### 清单 24.3 实例化 STL 队列

```
0: #include <queue>
1: #include <list>
2:
3: int main()
4: {
5: using namespace std;
6:
7: // A queue of integers
8: queue<int> numsQ;
9:
10: // A queue of doubles
11: queue <double> dblsQ;
12:
13: // A queue of doubles stored internally in a list
14: queue <double, list<double>> dblsQInList;
15:
16: // one queue created as a copy of another
17: queue<int> copyQ(numsQ);
18:
19: return 0;
20: }
```

### 输出

此代码片段不产生任何输出

### 分析

本示例演示了如何实例化泛型 STL 类 `queue` 以创建整数队列（如第 8 行所示），或创建 `double` 类型对象的队列（如第 11 行所示）。`dblsQInList`（如第 14 行实例化）是一个队列，它在第二个模板参数中明确指定应调整的底层容器应为 `std::list`。在没有第二个模板参数的情况下（如前两个队列），`std::deque` 被用作队列内容的默认底层容器。




## queue 类的成员函数

std::queue 与 std::stack 类似，其实现基于 STL 容器（如 vector、list 或 deque）。queue 类仅公开实现队列行为特性的成员函数。表 24.2 描述了使用 numsInQ 的常用成员函数，清单 24.3 演示了 numsInQ 是一个整数队列。

### 表 24.2 std::queue 中的常用成员函数

| 函数 | 描述 | 示例 |
| :--- | :--- | :--- |
| push() | 将元素插入队列尾部（即最后一个位置） | `numsInQ.push(10);` |
| pop() | 移除队列头部的元素（即第一个位置） | `numsInQ.pop();` |
| front() | 返回对队列头部元素的引用 | `cout << "Element at front: " << numsInQ.front();` |
| back() | 返回对队列尾部元素的引用（即最后插入的元素） | `cout << "Element at back: " << numsInQ.back();` |
| empty() | 测试队列是否为空；返回布尔值 | `if(numsInQ.empty()) cout << "Queue is empty!";` |
| size() | 返回队列中的元素数量 | `size_t numElements = numsInQ.size();` |

STL `queue` 类不提供 `begin()` 和 `end()` 等函数，这些函数由大多数 STL 容器提供，包括 `queue` 类所使用的底层 `deque`、`vector` 或 `list` 容器。这是有意为之，以便对队列的唯一允许操作是符合队列行为特性的操作。

## 通过 push() 和 pop() 在队列尾部插入和头部移除

队列中元素的插入发生在尾部，使用成员方法 push() 完成：

```
numsInQ.push(5); // elements pushed are inserted at the end
```

另一方面，移除发生在头部，通过 pop() 完成：

```
numsInQ.pop(); // removes element at front
```

与栈不同，队列允许检查容器两端（即头部和尾部）的元素：

```
cout << "Element at front: " << numsInQ.front() << endl;
cout << "Element at back: " << numsInQ.back() << endl;
```

插入、移除和检查在清单 24.4 中演示。

### 输入

### 清单 24.4 在整数队列中插入、移除和检查元素

```
0: #include <queue>
1: #include <iostream>
2:
3: int main()
4: {
5:     using namespace std;
6:     queue<int> numsInQ;
7:
8:     cout << "Inserting {10, 5, -1, 20} into queue\n";
9:     numsInQ.push(10);
10:    numsInQ.push(5); // elements are inserted at the end
11:    numsInQ.push(-1);
12:    numsInQ.push(20);
13:
14:    cout << "Queue contains " << numsInQ.size() << " elements\n";
15:    cout << "Element at front: " << numsInQ.front() << endl;
16:    cout << "Element at back: " << numsInQ.back() << endl;
17:
18:    while(numsInQ.size() != 0)
19:    {
20:        cout << "Deleting element: " << numsInQ.front() << endl;
21:        numsInQ.pop(); // removes element at front
22:    }
23:     if(numsInQ.empty())
24:         cout << "The queue is now empty!" << endl;
25:
26:     return 0;
27: }
```

### 输出

将 (10, 5, -1, 20) 插入队列
队列包含 4 个元素
头部元素：10
尾部元素：20
正在删除元素：10
正在删除元素：5
正在删除元素：-1
正在删除元素：20
队列现在为空！

### 分析

在本示例中，元素使用 push() 添加到 numsInQ，该方法在第 9 至 12 行将元素插入队列的末尾（或尾部）。front() 和 back() 方法用于引用队列开头和结尾位置的元素，如第 15 行和第 16 行所示。第 18 至 22 行的 while 循环在使用 pop() 操作（第 21 行）移除元素之前，显示队列开头的元素。它会继续这样做，直到队列为空。输出表明，元素从队列中删除的顺序与插入顺序相同：元素在队列尾部插入，从头部删除。

## 使用 STL 优先队列

在 STL 中，priority_queue 是一个模板类，同样需要包含头文件 <queue>。priority_queue 与 queue 不同之处在于，值最高（或由二元谓词判定为最高的值）的元素位于队列的前端，且队列操作仅限于前端。

### 实例化 priority_queue 类

std::priority_queue 类定义如下

```
template <
class elementType,
class Container=vector<Type>,
class Compare=less<typename Container::value_type>
>
class priority_queue
```

在此，elementType 是模板参数，用于指定要在优先队列中收集的元素类型。第二个模板参数告诉优先队列内部用于存储数据的集合类，第三个参数允许程序员指定一个二元谓词，以帮助队列确定位于顶部的元素。在未指定二元谓词的情况下，priority_queue 类使用 std::less<> 中的默认值，该值使用 operator < 比较两个对象。

整数优先队列的最简单实例化如下

```
std::priority_queue<int> numsInPrioQ;
```

以下是如何在 std::deque 内创建包含 double 类型元素的优先队列：

```
priority_queue<int, deque<int>, greater<int>> numsInDescendingQ;
```

与栈类似，优先队列可以作为另一个队列的副本进行实例化：

```
std::priority_queue<int> copyQ(numsInPrioQ);
```

priority_queue 对象的实例化在清单 24.5 中演示。

### 输入

### 清单 24.5 实例化 STL priority_queue 对象

```
0: #include <queue>
1: #include <functional>
2:
3: int main()
4: {
5:     using namespace std;
6:
7:     // Priority queue of int sorted using std::less <>(default)
8:     priority_queue<int> numsInPrioQ;
9:
10:    // A priority queue of doubles
11:    priority_queue<double> dblsInPrioQ;
12:
13:    // A priority queue of integers sorted using std::greater <>
14:    priority_queue<int, deque<int>, greater<int>> numsInDescendingQ;
15:
16:   // a priority queue created as a copy of another
17:   priority_queue<int> copyQ(numsInPrioQ);
18:
19:   return 0;
20: }
```

### 输出

此代码片段不产生任何输出

### 分析

第 8 行和第 11 行分别演示了为 `int` 和 `double` 类型对象实例化优先队列。由于没有其他模板参数，因此使用 `std::vector` 作为内部数据容器，默认比较标准由 `std::less<>` 提供。因此，这些队列的优先级使得值最大的整数位于优先队列的前端。然而，`numsInDescending` 为第二个参数提供了 deque 作为内部容器，并将 `std::greater` 作为谓词。该谓词导致最小的数字位于队列前端。使用谓词 `std::greater<T>` 的效果将在本课后面的清单 24.7 中说明。

### 注意

清单 24.5 包含标准头文件 `<functional>` 以使用 `std::greater<>`。

### priority_queue 的成员函数

`queue` 类中可用的成员函数 `front()` 和 `back()` 在 `priority_queue` 类中不可用。表 24.3 介绍了 `priority_queue` 类的成员函数。

### 表 24.3 `std::priority_queue` 中的常用成员函数

| 函数 | 描述 | 示例 |
|---|---|---|
| `push()` | 将元素插入优先队列 | `numsInPrioQ.push(10);` |
| `pop()` | 移除队列顶部的元素（即队列中最大的元素） | `numsInPrioQ.pop();` |
| `top()` | 返回对队列中最大元素的引用（该元素也占据最顶端位置） | `cout << "The largest element in the priority queue is: " << numsInPrioQ.top();` |
| `empty()` | 测试优先队列是否为空；返回布尔值 | `if(numsInPrioQ.empty()) cout << "The queue is empty!";` |
| `size()` | 返回优先队列中的元素数量 | `size_t numElements = numsInPrioQ.size();` |

如表所示，队列成员只能通过 `top()` 访问，该函数返回值最高的元素，并且可以使用用户定义的谓词进行求值，或在没有用户定义谓词时使用 `std::less`。

### 通过 `push()` 和 `pop()` 在优先队列尾部插入和头部移除

优先队列中元素的插入使用成员方法 `push()` 完成：



numsInPrioQ.push(5); // elements are organized in sorted order

另一方面，移除操作通过 pop() 在开头进行：

```
numsInPrioQ.pop(); // removes element at front
```

优先队列成员的用法在清单 24.6 中有所演示。

### 输入

### 清单 24.6 使用 push()、top() 和 pop() 操作优先队列

```cpp
0: #include <queue>
1: #include <iostream>
2:
3: int main()
4: {
5: using namespace std;
6:
7: priority_queue<int> numsInPrioQ;
8: cout << "Inserting {10, 5, -1, 20} into the priority_queue" << endl;
9: numsInPrioQ.push(10);
10: numsInPrioQ.push(5);
11: numsInPrioQ.push(-1);
12: numsInPrioQ.push(20);
13:
14: cout << "Deleting the " << numsInPrioQ.size() << " elements" << endl;
15: while(!numsInPrioQ.empty())
16: {
17: cout << "Deleting topmost element: " << numsInPrioQ.top() << endl;
18: numsInPrioQ.pop();
19: }
20:
21: return 0;
22: }
```

### 输出

正在将 {10, 5, -1, 20} 插入 priority_queue
正在删除 4 个元素
正在删除顶部元素: 20
正在删除顶部元素: 10
正在删除顶部元素: 5
正在删除顶部元素: -1

### 分析

清单 24.6 将示例整数插入优先队列，如第 9 至 12 行所示，然后通过 pop() 删除顶部/前端元素，如第 18 行所示。输出表明，值最大的元素位于队列顶部。因此，使用 priority_queue::pop() 实际上会删除容器中所有元素中值最大的元素，该元素也通过第 17 行的 top() 方法作为顶部值公开。由于您未提供优先级谓词，队列已自动采用降序排序元素（最高值位于顶部）。清单 24.7 演示了以 std::greater<int> 作为谓词实例化优先队列。此谓词导致队列将最小数字评估为值最大的元素，该元素随后位于优先队列的前端。

### 输入

### 清单 24.7 实例化将最小值置于顶部的优先队列

```cpp
0: #include <queue>
1: #include <iostream>
2: #include <functional>
3: int main()
4: {
5:     using namespace std;
6:
7:     // Define a priority_queue object with greater<int> as predicate
8:     priority_queue <int, vector<int>, greater<int>> numsInPrioQ;
9:     cout << "Inserting {10, 5, -1, 20} into the priority queue" << endl;
10:    numsInPrioQ.push(10);
11:    numsInPrioQ.push(5);
12:    numsInPrioQ.push(-1);
13:    numsInPrioQ.push(20);
14:
15:    cout << "Deleting " << numsInPrioQ.size() << " elements" << endl;
16:    while(!numsInPrioQ.empty())
17:    {
18:        cout << "Deleting topmost element " << numsInPrioQ.top() << endl;
19:        numsInPrioQ.pop();
20:    }
21:
22:    return 0;
23: }
24: 
```

### 输出

正在将 {10, 5, -1, 20} 插入优先队列
正在删除 4 个元素
正在删除顶部元素 -1
正在删除顶部元素 5
正在删除顶部元素 10
正在删除顶部元素 20

### 分析

本示例中的大部分代码以及提供给优先队列的所有值均与清单 24.6 中的有意保持一致。然而，输出显示两个队列的行为不同。优先队列中的这些元素使用第 8 行中的谓词 `greater<int>` 进行比较。由于此谓词，数值最小的整数被评估为大于其他元素，因此被放置在顶部位置。因此，第 19 行使用的函数 `top()` 用于显示优先队列中的最小整数，随后由第 20 行的 `pop()` 操作将其删除。因此，在弹出元素时，此优先队列按递增数值顺序弹出整数。

### 总结

本课讲解了三种关键自适应容器——STL `stack`、`queue` 和 `priority_queue` 容器的用法。这些类为其内部存储要求调整了顺序容器，但通过其成员函数，它们呈现出使堆栈和队列如此独特的行为特征。

### 问答

问：可以修改堆栈中间的元素吗？

答：不可以，因为修改将与堆栈的目的相矛盾，堆栈应该是后进先出（LIFO）容器。

问：我可以遍历队列中的所有元素吗？

答：队列不提供迭代器，队列中的元素只能通过成员方法 `front()` 和 `back()` 在两端访问。

问：STL 算法可以与自适应容器一起使用吗？

答：STL 算法使用迭代器。因为 `stack` 类和 `queue` 类都不提供标记范围末尾的迭代器，因此无法在这些容器上使用 STL 算法。

### 研习

研习部分提供测验问题，帮助您巩固对所学内容的理解，并提供练习，让您有机会运用所学知识。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保您理解答案后再继续下一课。

### 测验

- 1. 您可以更改 `priority_queue` 类对某个元素的行为吗，使得值最大的元素最后被弹出？
- 2. 您有一个类 `Coin` 的优先队列。您需要为 `priority_queue` 类定义哪个成员运算符，以便将值更大的硬币显示在顶部位置？
- 3. 您有一个类 `Coin` 的堆栈，并向其中压入了六个对象。您可以访问或删除第一个插入的硬币吗？

### 练习

- 1. 一群人（类 `Person` 中）正在邮局排队。`Person` 包含保存年龄和性别的成员属性，定义如下

```cpp
class Person
{
    public:
        int age;
        bool isFemale;
};
```

修改此类，使得包含其对象的优先队列能按照老年人和女性（按此顺序）提供优先服务。

- 2. 编写一个程序，使用 `stack` 类反转用户的字符串输入。

## 第 25 课。使用 STL 处理位标志

使用位是存储设置和标志的高效方式。标准模板库（STL）提供了帮助组织和操作位信息的类。本课将向您介绍

- bitset 类
- vector<bool> 类

### bitset 类

std::bitset 是专为处理位和位标志信息而设计的 STL 类。std::bitset 不是 STL 容器类，因为它无法调整自身大小。它是一个实用工具类，针对处理在编译时已知长度的位序列进行了优化。

> **提示**
>
> 要使用类 `std::bitset`，请包含头文件 `<bitset>`：
>
> `#include <bitset>`

### 实例化 std::bitset

bitset 模板类要求您提供一个模板参数，其中包含类实例需要管理的位数：

```
bitset<4> fourBits; // 4 bits initialized to 0000
```

您还可以用表示位序列的 char* 字符串字面量来初始化 bitset：

```
bitset<5> fiveBits("10101"); // 5 bits 10101
```

在实例化另一个 bitset 的同时从一个 bitset 复制非常简单：

```
bitset<5> fiveBitsCopy(fiveBits);
```

清单 25.1 演示了 bitset 类的一些实例化技术。

### 输入

### 清单 25.1 实例化 std::bitset

```cpp
0: #include <bitset>
1: #include <iostream>
2: #include <string>
3:
4: int main()
5: {
6:     using namespace std;
7:
8:     bitset<4> fourBits; // 4 bits initialized to 0000
9:     cout << "Initial contents of fourBits: " << fourBits << endl;
10:
11:    bitset<5> fiveBits("10101"); // 5 bits 10101
12:    cout << "Initial contents of fiveBits: " << fiveBits << endl;
13:
14:    bitset<6> sixBits(0b100001); // binary literal introduced in C++14
15:    cout << "Initial contents of sixBits: " << sixBits << endl;
16:
17:    bitset<8> eightBits(255); // 8 bits initialized to long int 255
18:    cout << "Initial contents of eightBits: " << eightBits << endl;
19:
20:    // instantiate one bitset as a copy of another
21:    bitset<8> eightBitsCopy(eightBits);
22:
23:    return 0;
24: }
```

### 输出

fourBits 的初始内容: 0000
fiveBits 的初始内容: 10101
sixBits 的初始内容: 100001
eightBits 的初始内容: 11111111

### 分析

本示例演示了构造 bitset 对象的四种不同方式。默认构造函数在第 8 行将位序列初始化为 0。第 11 行使用包含所需位序列表示形式的字符串。第 14 行和第 17 行演示了使用二进制字面量和整数来初始化 bitset，而第 21 行演示了使用复制构造函数从另一个 bitset 对象进行初始化。请注意，在这些示例中，您都必须以模板参数的形式提供 bitset 应包含的位数。此数字在编译时固定，不是动态的。您不能向 bitset 插入比代码中指定的更多位；这与 vector 不同，vector 中您可以插入比编译时计划的大小更多的元素。





> **提示**
>
> 注意第 14 行中二进制字面量 `0b0100001` 的用法。前缀 `0b` 或 `0B` 告诉编译器，接下来的数字是整数的二进制表示。

## 使用 std::bitset 及其成员

`bitset` 类提供了成员函数，用于向 bitset 插入数据、设置或重置内容、读取位，或将位写入流。它还提供了运算符，用于显示 bitset 的内容并执行按位逻辑运算等操作。

### std::bitset 中的有用运算符

你在第 12 课“运算符类型和运算符重载”中了解了运算符，同时也了解到运算符最重要的作用是提高类的可用性。`std::bitset` 提供了运算符，使使用这个类变得非常容易。这些运算符在表 25.1 中列出，并使用清单 25.1 中的示例 bitset `fourBits` 进行说明。

表 25.1 std::bitset 支持的运算符

| 运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| `<<` | 将位序列的文本表示插入输出流 | `cout << fourBits;` |
| `>>` | 将字符串插入 bitset 对象 | `"0101" >> fourBits;` |
| `&` | 执行按位 AND 操作 | `bitset<4> result(fourBits1 & fourBits2);` |
| `|` | 执行按位 OR 操作 | `bitset<4> result(fourBits1 | fourBits2);` |
| `^` | 执行按位 XOR 操作 | `bitset<4> result(fourBits1 ^ fourBits2);` |
| `~` | 执行按位 NOT 操作 | `bitset<4> result(~fourBits1);` |
| `>>=` | 执行按位右移 | `fourBits >>= (2); // Shift two bits to the right` |
| `<<=` | 执行按位左移 | `fourBits <<= (2); // Shift bits two positions left` |
| `[N]` | 返回序列中第 N 位的引用 | `fourBits[2] = 0; // sets the third bit to 0 bool flag = fourBits[2]; // reads the third bit` |

此外，`std::bitset` 还提供了 `|=`、`&=`、`^=` 和 `-=` 等运算符，用于对 `bitset` 对象执行按位操作。

## std::bitset 成员方法

位可以保存两种状态：置位（1）或复位（0）。为了帮助操作 bitset 的内容，你可以使用表 25.2 中列出的成员函数，这些函数可以帮助你处理单个位或 bitset 中的所有位。

表 25.2 std::bitset 中常用的成员方法

| 函数 | 描述 | 示例 |
| :--- | :--- | :--- |
| set() | 将序列中所有位设置为 1 | `fourBits.set(); // sequence now contains: '1111'` |
| set(N, val=1) | 将第 n 位设置为 val 指定的值（默认值为 1） | `fourBits.set(2, 0); // sets third bit to 0` |
| reset() | 将序列中所有位重置为 0 | `fourBits.reset(); // sequence contains: '0000'` |
| reset(N) | 清除第 n 位 | `fourBits.reset(2); // the third bit is now 0` |
| flip() | 切换序列中所有位 | `fourBits.flip(); // 0101 changes to 1010` |
| size() | 返回序列中的位数 | `size_t numBits = fourBits.size(); // returns 4` |
| count() | 返回为 true 的位数 | `size_t numBitsSet = fourBits.count(); size_t numBitsReset = fourBits.size() - fourBits.count();` |
| to_ulong() | 返回与 `bitset` 内容对应的 `unsigned long` 值 | `unsigned long value = fourBits.to_ulong();` |
| to_ullong() | 返回与 `bitset` 内容对应的 `unsigned long long` 值 | `unsigned long long value = fourBits.to_ullong();` |
| all() | 如果所有位都设置为 `true`，则返回 `true`；否则返回 `false` | `if(fourBits.all()) { /* do something */ }` |
| any() | 如果任何一位设置为 `true`，则返回 `true`；否则返回 `false` | `if(fourBits.any()) { /* do something */ }` |
| none() | 如果没有位设置为 `true`，则返回 `true`；否则返回 `false` | `if(fourBits.none()) { /* do something */ }` |

清单 25.2 演示了这些成员方法和运算符的用法。

### 输入

### 清单 25.2 使用 bitset 执行逻辑操作

```
0: #include <bitset>
1: #include <string>
2: #include <iostream>
3:
4: int main()
5: {
6:     using namespace std;
7:     bitset<8> inputBits;
8:     cout << "Enter a 8-bit sequence: ";
9:
10:    cin >> inputBits; // store user input in bitset
11:
12:    cout << "Num is you supplied: " << inputBits.count() << endl;
13:    cout << "Num 0s you supplied: ";
14:    cout << inputBits.size() - inputBits.count() << endl;
15:
16:    bitset<8> inputFlipped(inputBits); // copy
17:    inputFlipped.flip(); // toggle the bits
18:
19:    cout << "Flipped version is: " << inputFlipped << endl;
20:
21:    cout << "Result of AND, OR and XOR between the two:" << endl;
22:    cout << inputBits << " & " << inputFlipped << " = ";
23:    cout << (inputBits & inputFlipped) << endl; // bitwise AND
24:
25:    cout << inputBits << " | " << inputFlipped << " = ";
26:    cout << (inputBits | inputFlipped) << endl; // bitwise OR
27:    cout << inputBits << " ^ " << inputFlipped << " = ";
28:    cout << (inputBits ^ inputFlipped) << endl; // bitwise XOR
29:
30:    cout << (inputBits ^ inputFlipped) << endl; // bitwise XOR
31:
32: }
```

### 输出

```
Enter a 8-bit sequence: 10110101
Num is you supplied: 5
Num 0s you supplied: 3
Flipped version is: 01001010
Result of AND, OR and XOR between the two:
10110101 & 01001010 = 00000000
10110101 | 01001010 = 11111111
10110101 ^ 01001010 = 11111111
```

### 分析

这个交互式程序演示了使用 std::bitset 在两个位序列之间执行按位操作是多么容易，同时也展示了其流运算符的实用性。std::bitset 实现的移位运算符（>> 和 <<）使得将位序列写入屏幕以及以字符串格式从用户读取位序列变得简单。inputBits 包含用户提供的序列，在第 10 行中被输入其中。在第 12 行中使用的 count() 告诉序列中 1 的数量，而 0 的数量则被计算为 size()（返回 bitset 中的位数）与 count() 之间的差值，如第 14 行所示。inputFlipped 最初是 inputBits 的副本，然后使用 flip() 进行翻转，如第 17 行所示。随后它包含逐位翻转的序列——即切换（0 变为 1，反之亦然）。程序的其余部分演示了两个 bitset 之间按位 AND、OR 和 XOR 操作的结果。

### 注意

bitset<> 不能动态调整自身大小。只有在编译时已知序列中要存储的位数时，才可以使用 bitset。

STL 为程序员提供了 vector<bool> 类（在某些 STL 实现中也称为位向量），用于克服这一缺陷。

## vector<bool> 类

vector<bool> 类是 std::vector 的偏特化，旨在存储布尔数据。该类能够动态调整自身大小。因此，程序员不需要知道在编译时要存储的布尔标志的数量。

### 提示

```
To use the class `std::vector<bool>`, include the header `<vector>`:

#include <vector>
```

### 实例化 vector<bool>

实例化 vector<bool> 与实例化 vector 类似，带有一些方便的重载：

```
vector<bool> boolFlags1;
```

例如，你可以创建一个包含 10 个布尔值的向量作为起始，每个都初始化为 1（即 true）：

```
vector<bool> boolFlags2(10, true);
```

你也可以创建一个作为另一个副本的对象：

```
vector<bool> boolFlags2Copy(boolFlags2);
```

清单 25.3 演示了 `vector<bool>` 的一些实例化技术。

### 输入

### 清单 25.3 实例化 vector<bool>

```
0: #include <vector>
1:
2: int main()
3: {
4:     using namespace std;
5:
6:     // Instantiate an object using the default constructor
7:     vector<bool> boolFlags1;
8:
9:     // Initialize a vector with 10 elements with value true
10:    vector<bool> boolFlags2(10, true);
11:
12:    // Instantiate one object as a copy of another
13:    vector<bool> boolFlags2Copy(boolFlags2);
14:
15:    return 0;
16: }
```

### 输出

这段代码片段不产生任何输出。

### 分析

本示例介绍了构造 `vector<bool>` 对象的一些方式。第 7 行使用默认构造函数。第 10 行演示了创建一个初始化为包含 10 个布尔标志的对象，每个标志都保存值 `true`。第 13 行演示了如何将一个 `vector<bool>` 构造为另一个的副本。

## vector<bool> 函数和运算符

`vector<bool>` 类提供了函数 `flip()`，用于切换序列中布尔值的状态；其功能与 `bitset<>::flip()` 类似。

除此之外，`vector<bool>` 类与 `std::vector` 非常相似，例如，你甚至可以将标志推入序列中。清单 25.4 更详细地演示了 `vector<bool>` 类的用法。

### 输入

### 清单 25.4 使用 `vector<bool>` 类





```
0: #include <vector>
1: #include <iostream>
2: #include <algorithm>
3: using namespace std;
4:
5: int main()
6: {
7:   vector<bool> boolFlags{ true, true, false }; // 3 bool flags
8:   boolFlags [0] = true;
9:   boolFlags [1] = true;
10:  boolFlags [2] = false;
11:
12:  boolFlags.push_back(true); // insert a fourth bool at the end
13:
14:  cout << "The contents of the vector are: " << endl;
15:  for (size_t index = 0; index < boolFlags.size(); ++ index)
16:    cout << boolFlags [index] << ' ';
17:
18:  cout << endl;
19:  boolFlags.flip();
20:
21:  cout << "The contents of the vector are: " << endl;
22:  for_each(boolFlags.cbegin(), boolFlags.cend(),
23:    [](const auto& b) { cout << b << ' '; });
24:
25:  cout << endl;
26:
27:  return 0;
28: }
```

## 输出

向量的内容为：
1 1 0 1
向量的内容为：
0 0 1 0

## 分析

在此示例中，向量中的布尔标志通过运算符 [] 进行访问，如第 7 行至第 9 行所示，访问方式与普通向量相同。第 18 行中的 flip() 函数会切换各个位标志，本质上将所有 0 转换为 1，反之亦然。请注意第 11 行中 push_back() 的用法。尽管你在第 6 行初始化 boolFlags 以包含三个标志，但可以在第 11 行动态添加更多标志。在编译时指定的标志数量之外添加更多标志，这是使用 std::bitset 无法实现的。第 22 行使用 for_each() 算法，而不是第 15 行中的 for 循环，在屏幕上显示各个位，从而利用 `vector<bool>` 提供的迭代器支持。

## 提示

你可以使用列表初始化，为清单 25.4 中的 `boolFlags` 提供初始值：

```
vector <bool> boolFlags{ true, true, false } ;
```

## 总结

在本课中，你学习了处理位序列和位标志的最有效工具：`std::bitset` 类。你还了解了 `vector<bool>` 类，它允许你存储布尔标志，且标志的数量无需在编译时已知。

## 问答

Q. 在已知要存储的位数的情况下，应该使用哪个类 `bitset` 或 `vector<bool>` 来保存二进制标志？

A. 应该使用 `std::bitset`，因为它最适合此要求。

Q. 我有一个名为 `myBitSet` 的 `std::bitset` 对象，其中包含一定数量的存储位。我该如何确定值为 0（或 false）的位数？

A. `bitset::count()` 提供值为 1 的位数。用 `bitset::size()`（表示存储的总位数）减去这个数，即可得到序列中 0 的数量。

Q. 我可以使用迭代器访问 `vector<bool>` 中的各个元素吗？

A. 可以。因为 `vector<bool>` 是 `std::vector` 的偏特化，所以支持迭代器，如清单 25.4 所示。

Q. 我可以在编译时指定 `vector<bool>` 中要保存的元素数量吗？

A. 可以，你可以通过在重载构造函数中指定数量，或在后续实例中使用 `vector<bool>::resize()` 函数，在编译时指定 `vector<bool>` 中要保存的元素数量。

## 研习

研习部分提供测验题，帮助你巩固对所学内容的理解，并提供练习，让你有机会运用所学知识。在查看附录 E 中的答案之前，请先尝试回答测验和练习题，并确保你理解答案后再继续下一课。

## 测验

- 1. bitset 能否扩展其内部缓冲区以容纳可变数量的元素？
- 2. 为什么 `bitset` 不被归类为 STL 容器类？
- 3. 你会使用 `std::vector` 来保存编译时固定且已知的位数吗？

## 练习

- 1. 编写一个包含 4 位的 `bitset` 类。将其初始化为一个数字，显示结果，并将其添加到另一个 bitset 对象中。（难点：bitset 不允许 bitsetA = bitsetX + bitsetY。）
- 2. 演示如何切换（即翻转）bitset 中的位。

# 第 V 部分：高级 C++ 概念

## 第 26 课：理解智能指针

C++ 程序员在管理堆（或自由存储区）上的内存时，不一定需要使用普通指针类型；他们可以使用智能指针。

在本课中，你将学习

- 什么是智能指针以及为什么需要它们
- 智能指针的实现方式
- 不同的智能指针类型
- 为什么不应使用已弃用的 std::auto_ptr
- C++ 标准库智能指针 std::unique_ptr
- 流行的智能指针库

### 什么是智能指针？

简单来说，智能指针是一个使用重载运算符的类，可帮助你像使用普通指针一样使用它。然而，它通过确保动态分配数据的正确和及时销毁，并便于定义明确的对象生命周期，从而增加了价值。

### 使用普通（原始）指针的问题

与其他编程语言不同，C++ 在内存分配、释放和管理方面提供了完全的灵活性。不幸的是，这种灵活性是一把双刃剑。一方面，它使 C++ 成为一门强大的语言；但另一方面，它要求程序员仔细管理内存和资源。如果没有严格的管理，内存泄漏等问题就会出现。这些问题可能难以诊断和修复，因此最好从一开始就避免。

请参考此示例：

```
SomeClass* ptrData = anObject.GetData();
/*
 Questions: Is object pointed by ptrData dynamically allocated using new
 If so, who calls delete? Caller or the called?
 Answer: No idea!
*/
ptrData->DoSomething();
```

在这段代码中，没有明显的方法来判断 ptrData 指向的内存

- 是在堆上分配的，因此最终需要释放
- 应该由调用方释放
- 会由对象的析构函数自动销毁

尽管可以通过插入注释和强制执行良好的编码实践来部分解决此类歧义，但这些机制过于宽松，无法有效防止所有与滥用动态分配数据和指针相关的错误。

### 智能指针如何提供帮助？

如前所述，使用普通指针和内存管理技术存在问题。但是，作为 C++ 程序员，当你需要管理堆/自由存储区上的数据时，并不被迫使用那些指针和技术。你可以选择一种更智能的方式来分配和管理动态数据——即在程序中采用智能指针：

```
smart_pointer<SomeClass> spData = anObject.GetData();

// Use a smart pointer like a conventional pointer!
spData->Display();
(*spData).Display();

// Don't have to worry about de-allocation
// (the smart pointer's destructor does it for you)
```

智能指针的行为类似于普通指针（我们可以称之为原始指针），但智能指针通过其重载运算符和析构函数提供有用的功能，以确保动态分配的数据得到及时销毁。

### 智能指针如何实现？

这个问题暂时可以简化为专门询问前一节中的示例：“智能指针 spData 是如何像普通指针一样工作的？”答案是：智能指针类重载了解引用运算符（->）和成员选择运算符（->），以便你可以将它们用作普通指针。（运算符重载之前在第 12 课“运算符类型和运算符重载”中讨论过。）

此外，智能指针类通常是一个模板类，包含其功能的通用实现。作为模板类，这些类具有通用性，并可以特化为管理任何类型的对象。

清单 26.1 展示了一个简单智能指针类的示例实现。

### 输入

### 清单 26.1 智能指针类的最小基本组件

```
0: template <typename T>
1: class smart_pointer
2: {
```



```
3: private:
4:     T* rawPtr;
5: public:
6:     smart_pointer(T* pData) : rawPtr(pData) { // constructor
7:     ~smart_pointer() {delete rawPtr;} // destructor
8:
9:     // copy constructor
10:     smart_pointer(const smart_pointer & anotherSP);
11:     // copy assignment operator
12:     smart_pointer& operator=(const smart_pointer& anotherSP);
13:
14:     T& operator*() const // dereferencing operator
15:     {
16:         return *(rawPtr);
17:     }
18:
19:     T* operator->() const // member selection operator
20:     {
21:         return rawPtr;
22:     }
23: };
```

## 输出

这段代码片段不产生任何输出

## 分析

本示例说明了 * 和 -> 两个运算符的实现，分别在第 14 至 17 行和第 19 至 22 行声明，它们帮助该类以传统意义充当指针。例如，要在 Tuna 类的对象上使用智能指针，可以这样实例化：

```
smart_pointer<Tuna> smartTuna(new Tuna);
smartTuna->Swim();
// Alternatively:
(*smartTuna).Swim();
```

smart_pointer 类并未显示或实现任何能让该指针类变得非常智能或使其使用比传统指针更有益的功能。如第 6 行所示，构造函数接受一个指针，并将其保存为 smart_pointer 类中的内部指针对象。析构函数释放此指针，从而实现自动内存释放。

## 注意

真正使智能指针“智能”的实现是拷贝构造函数、赋值运算符和析构函数的实现。它们决定了智能指针对象在跨函数传递、赋值或超出作用域（即被销毁）时的行为。因此，在查看完整的智能指针实现之前，你应该了解一些智能指针类型。

## 智能指针类型

内存资源的管理（即所实现的所有权模型）是智能指针类彼此区别的关键。智能指针决定在复制和赋值资源时如何处理该资源。最简单的实现往往会导致性能问题，但最快的实现可能并不适合所有应用。因此，在使用智能指针之前，了解其工作原理非常重要。

智能指针按其内存资源管理策略分类：

- 深拷贝
- 写时复制（COW）
- 引用计数
- 引用链接
- 销毁性拷贝

在学习 C++ 标准库提供的智能指针 `std::unique_ptr` 之前，让我们简要了解一下每种策略。

### 深拷贝

在实现深拷贝的智能指针中，每个智能指针实例都持有所管理对象的完整副本。每当复制智能指针时，所指向的对象也会被复制（因此称为深拷贝）。当智能指针超出作用域时，它会释放所指向的内存（通过析构函数）。

虽然按值传递对象时深拷贝智能指针似乎并不有用，但其优势在处理多态对象时变得明显，因为它可以避免对象切片，如下所示：

```
// Example of Slicing When Passing Polymorphic Objects by Value
// Fish is a base class for Tuna and Carp, Fish::Swim() is virtual
void MakeFishSwim(Fish aFish)     // attention: parameter type
{
    aFish.Swim();     // virtual function
}

// ... Some function
Carp freshWaterFish;
MakeFishSwim(freshWaterFish);     // Carp will be 'sliced' to Fish
```

```
// Slicing: only the Fish part of Carp is copied and passed

Tuna marineFish;
MakeFishSwim(marineFish); // Slicing again
```

您可以通过选择深拷贝智能指针来解决切片问题，如清单 26.2 所示。

## 输入

## 清单 26.2 使用深拷贝智能指针按基类类型传递多态对象

```
0: template <typename T>
1: class deepcopy_smart_ptr
2: {
3: private:
4:     T* object;
5: public:
6:     //... other constructor functions
7:
8:     // copy constructor of the deepcopy pointer
9:     deepcopy_smart_ptr(const deepcopy_smart_ptr& source)
10:     {
11:         // Clone() is virtual: ensures deep copy of Derived class object
12:         object = source->Clone();
13:     }
14:
15:     // copy assignment operator
16:     deepcopy_smart_ptr& operator=(const deepcopy_smart_ptr& source)
17:     {
18:         if(object)
19:             delete object;
20:
21:         object = source->Clone();
22:     }
23: }
```

## 输出

这段代码片段不产生任何输出

## 分析

如您所见，deepcopy_smart_ptr 在第 9 至 13 行实现了拷贝构造函数，允许通过类需要实现的 Clone() 函数对多态对象进行深拷贝。同样，它在第 16 至 22 行实现了拷贝赋值运算符。为简化起见，本示例中假设基类 `Fish` 实现的虚函数名为 `Clone()`。通常，实现深拷贝模型的智能指针会将此函数作为模板参数或函数对象提供。

因此，智能指针作为基类类型 `Fish` 的指针传递：

```
deepcopy_smart_ptr<Carp> freshWaterFish(new Carp);
MakeFishSwim(freshWaterFish); // Carp will not be 'sliced'
```

智能指针构造函数中实现的深拷贝机制会启动，以确保传递的对象不会被切片，尽管语法上目标函数 `MakeFishSwim()` 只需要其基类部分。

深拷贝机制的缺点是性能。对于某些优势来说，这可能不是问题，但对于许多其他情况，它可能会阻止程序员在应用程序中使用智能指针。相反，程序员可能只是将基类型指针（传统指针，`Fish`）传递给 `MakeFishSwim()` 等函数。其他指针类型尝试以各种方式解决这个性能问题。

### 写时复制

写时复制（COW，如其常见称呼）是一种机制，旨在通过在首次尝试写入对象之前共享指针来优化深拷贝智能指针的性能。在首次尝试调用非 `const` 函数时，COW 指针通常会创建调用非 `const` 函数的对象的副本，而指针的其他实例则继续共享源对象。

COW 拥有其众多拥护者。对于坚信 COW 的人来说，在 `const` 和非 `const` 版本中实现 `=` 和 `->` 运算符是 COW 指针功能的关键。后者会创建副本。

> ### 提示
> 
> 当您选择遵循 COW 哲学的指针实现时，请确保在使用该实现之前了解其实现细节。否则，您可能会陷入副本过少或副本过多的境地。

### 引用计数智能指针

引用计数是一种机制，用于跟踪对象的用户数量。当计数减少到零时，对象会被释放。引用计数是一种非常好的机制，可在不复制对象的情况下共享对象。

此类智能指针在被复制时，需要增加相关对象的引用计数。至少有两种流行的方法来维护此计数：

- 在被指向的对象中维护引用计数
- 由指针类在共享对象中维护引用计数

第一种变体（引用计数在对象中维护）称为侵入式引用计数，因为对象需要被修改。在这种情况下，对象会维护、增加并向任何管理它的智能指针类提供引用计数。第二种变体（引用计数在共享对象中维护）是一种机制，智能指针类可以在自由存储区（例如动态分配的整数）上保留引用计数，并在复制时由拷贝构造函数递增此值。

引用计数机制要求您仅使用智能指针，不依赖任何原始指针副本。指向由引用计数智能指针管理的对象的原始指针，在智能指针释放对象时可能会导致问题。原始指针将继续指向不再有效的内存部分。同样，引用计数可能会导致其特有的问题：两个对象互相持有指针，由于循环依赖使其引用计数保持在最小值 1，因此永远不会被释放。

## 提示

`std::shared_ptr` 是一种流行的引用计数智能指针，它保留所指向对象的共享所有权（即该对象被管理）。`std::weak_ptr` 通常与 `shared_ptr` 一起使用——`weak_ptr` 持有对对象的弱引用——也就是说，它可以用于查看对象，但不能用于执行需要所有权的操作。因此，通过 `weak_ptr` 观察的对象可能会被其他人删除。要获得对象的临时所有权，必须先将 `weak_ptr` 转换为 `shared_ptr`。

### 引用链接智能指针

引用链接智能指针是不主动计算使用对象的引用数量的智能指针；相反，它们只需要知道引用数量何时降至零，以便释放对象。

这些智能指针被称为引用链接，因为其实现基于双向链表。当您通过复制现有智能指针创建新智能指针时，副本会被追加到列表中。当智能指针超出作用域或被销毁时，析构函数会将智能指针从此列表中取消索引。引用链接也会受到循环依赖问题的影响，该问题也会影响引用计数指针。

### 销毁性拷贝

销毁性拷贝是一种机制，智能指针在复制时，将所处理对象的完整所有权转移给目标，并将自身重置：

```
destructive_copy_smartptr<SampleClass> smartPtr(new SampleClass());
```





SomeFunc(smartPtr); // 所有权转移给 SomeFunc
// 不要再在调用者中使用 smartPtr！

这种机制显然不易于使用。然而，破坏性拷贝智能指针提供的优势在于，它们确保在任一时刻，只有一个活动指针指向一个对象。因此，破坏性拷贝是从函数返回指针的良好机制，你可以利用智能指针的“破坏性”特性来获益。

破坏性拷贝指针的实现与其他指针的实现有所不同，如清单 26.3 所示。

> **注意**
> std::auto_ptr 是迄今为止最流行（或臭名昭著，取决于你如何看待）的遵循破坏性拷贝原则的指针。这种智能指针在被传递给函数或复制到另一个指针后就无用了。
> 
> std::auto_ptr 在 C++11 中已被弃用。请改用 std::unique_ptr。

## 输入

## 清单 26.3 破坏性拷贝智能指针示例

```
template <typename T>
class destructivecopy_ptr
{
private:
    T* object;
public:
    destructivecopy_ptr(T* input) : object(input) {}
    ~destructivecopy_ptr() { delete object; }

    // copy constructor
    destructivecopy_ptr(destructivecopy_ptr& source)
    {
        // Take ownership on copy
        object = source.object;

        // destroy source
        source.object = 0;
    }

    // copy assignment operator
    destructivecopy_ptr& operator=(destructivecopy_ptr& source)
    {
        if (object != source.object)
        {
            delete object;
            object = source.object;
            source.object = 0;
        }
    }
};

int main()
{
    destructivecopy_ptr<int> num(new int);
    destructivecopy_ptr<int> copy = num;

    // num is now invalid
    return 0;
}
```

## 输出

此代码片段不产生任何输出

## 分析

清单 26.3 演示了破坏性拷贝智能指针的实现。第 10 至 17 行和第 20 至 28 行分别包含拷贝构造函数和拷贝赋值运算符。这些函数在拷贝时会使源失效；也就是说，拷贝构造函数在拷贝后将源中包含的指针设置为 NULL —— 因此得名破坏性拷贝。赋值运算符也做同样的事情。因此，num 在第 34 行被赋值给另一个指针时实际上已失效。这种行为与赋值这一行为相悖。

## 注意

> 清单 26.3 中对破坏性拷贝智能指针实现至关重要的拷贝构造函数和拷贝赋值运算符也招致了大量批评。与大多数 C++ 类不同，此智能指针类不能让拷贝构造函数和赋值运算符接受 const 引用，因为它需要在拷贝后使源失效。这偏离了传统的拷贝构造函数和赋值运算符语义，也使得使用此智能指针类反直觉。很少有程序员期望在拷贝或赋值步骤后，拷贝源或赋值源会被损坏。此类智能指针会销毁源的事实，也使它们不适合用于 std::vector 等 STL 容器，或你可能使用的任何其他动态集合类。这些容器需要在内部复制你的内容，并最终使指针失效。

因此，出于多种原因，建议你在程序中避免使用破坏性拷贝智能指针。

> **提示**
> 
> 请使用 `std::unique_ptr` 代替已弃用的 `std::auto_ptr`。
> 但是请注意，由于其私有拷贝构造函数和拷贝赋值运算符，`std::unique_ptr` 不能按值传递。它只能作为引用参数传递。

## 使用 std::unique_ptr

`std::unique_ptr` 引入于 C++11，与 `auto_ptr` 的不同之处在于它不允许拷贝或赋值。

> **提示**
> 
> 要使用类 `std::unique_ptr`，请包含此头文件：
> 
> `#include <memory>`

`unique_ptr` 是一个简单的智能指针，类似于清单 26.1 中所示的内容，但带有显式删除（即禁用）的拷贝构造函数和赋值运算符。因此，按值作为参数传递给函数或通过赋值时，无法创建副本。清单 26.4 演示了 `unique_ptr` 的用法。

## 输入

## 清单 26.4 使用 std::unique_ptr

```
#include <iostream>
#include <memory> // include this to use std::unique_ptr
using namespace std;

class Fish
{
public:
    Fish() { cout << "Fish: Constructed!" << endl; }
    ~Fish() { cout << "Fish: Destructed!" << endl; }

    void Swim() const { cout << "Fish swims in water" << endl; }
};

void MakeFishSwim(const unique_ptr<Fish>& inFish)
{
    inFish->Swim();
}

int main()
{
    unique_ptr<Fish> smartFish(new Fish);

    smartFish->Swim();
    MakeFishSwim(smartFish); // OK, as MakeFishSwim accepts reference

    unique_ptr<Fish> copySmartFish;
    // copySmartFish = smartFish; // error: operator= is disabled

    return 0;
}
```

## 输出

Fish: Constructed!
Fish swims in water
Fish swims in water
Fish: Destroyed!

## 分析

请遵循输出中可见的构造和销毁序列。请注意，尽管由 `smartFish` 指向的对象在 `main()` 中构造，如预期，它在未调用 `delete` 运算符的情况下也被（自动）销毁了。这就是 `unique_ptr` 的行为。超出作用域的指针通过析构函数释放其拥有的对象。请注意在第 23 行，如何将 `smartFish` 作为参数传递给 `MakeFishSwim()`。这不是拷贝步骤，因为 `MakeFishSwim()` 按引用接受参数，如第 13 行所示。如果你从第 13 行中删除引用符号 `&`，你会立即遇到由私有构造函数导致的编译错误。同样，如第 26 行所示，将一个 `unique_ptr` 对象赋值给另一个 `unique_ptr` 对象是不允许的，原因是私有拷贝赋值运算符。

简而言之，`unique_ptr` 比 `auto_ptr` 更安全，因为它在拷贝或赋值期间不会使源智能指针对象失效。然而，它通过在销毁时释放对象，允许简单的内存管理。

## 提示

清单 26.4 演示了 `unique_ptr` 不支持拷贝：

```
copySmartFish = smartFish; // error: operator= is private
```

然而，它确实支持移动语义。因此，一个可行的选项是

```
unique_ptr<Fish> sameFish(std::move(smartFish));
// smartFish is empty henceforth
```

如果你要编写一个需要捕获 `unique_ptr` 的 lambda 表达式，你会在 lambda 捕获中使用 `std::move()` 函数（引入于 C++14）：

```
std::unique_ptr<char> alphabet(new char);
*alphabet = 's';
auto lambda = [capture = std::move(alphabet)]() { std::cout <<
// alphabet is empty henceforth as contents have been 'moved'
lambda();
```

如果前面的代码看起来太过晦涩，请不要沮丧；它很复杂，并涵盖了大多数专业程序员可能永远不会遇到的用例。

## 提示

编程多线程应用程序时，请将 `std::shared_ptr` 与 `std::atomic<>` 一起用于对共享数据进行线程安全操作。C++20 通过 `std::atomic<std::shared_ptr<T>>` 引入了偏模板特例化，用于使用智能指针进行线程安全的对象共享。

## 流行的智能指针库

很明显，随 C++ 标准库提供的智能指针版本无法满足每位程序员的要求。这正是为什么外面有许多智能指针库的原因。

Boost (www.boost.org) 提供了一些经过良好测试和文档完善的智能指针类，以及许多其他有用的实用程序类。你可以查找有关 Boost 智能指针的信息



| DO | DON'T |
|---|---|
| DO 使用智能指针类来管理内存和资源。 | DON'T 使用已弃用的智能指针，例如 `std::auto_ptr`。请改用 `std::unique_ptr`。 |

## 总结

在本课中，你学习了智能指针的基础知识。你了解了使用合适的智能指针如何帮助减少内存分配和对象所有权相关的问题。你还探索了不同的智能指针类型，并了解在将智能指针类应用于应用程序之前，了解其行为非常重要。你现在知道不应使用 `std::auto_ptr`，因为它在复制或赋值期间会使源对象失效。你还了解了诸如 `std::unique_ptr` 之类的智能指针类。

## 问答

问：我需要一个指针向量。我应该选择 `auto_ptr` 作为向量中保存的对象类型吗？

答：作为一条规则，你绝不应该使用 `std::auto_ptr`。它已被弃用。单个复制或赋值操作就会使源对象无法使用。

问：一个类要被称为智能指针类，始终需要重载哪两个运算符？

答：一个类始终需要重载运算符 `*` 和 `->`。它们有助于使用常规指针语义来使用该类的对象。

问：我有一个应用程序，其中 `Class1` 和 `Class2` 各自持有指向对方类型对象的成员属性。我应该在这种情况下使用引用计数指针吗？

答：你可能不应该这样做，因为循环依赖会导致引用计数无法降至零，从而使两个类的对象永久驻留在堆中。

问：字符串类在自由存储区动态管理字符数组。那么字符串类也是一种智能指针吗？

答：不是。字符串类通常不实现运算符 `*` 和 `->`，因此不能被归类为智能指针。

## 研习

研习部分提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你有机会运用所学知识。在查看附录 E 中的答案之前，请先尝试回答测验和练习问题，并确保你理解答案后再继续学习下一课。

## 测验

- 1. 在为应用程序编写自己的智能指针之前，你会去哪里查找？
- 2. 智能指针会显著减慢应用程序的运行速度吗？
- 3. 引用计数智能指针可以在哪里保存引用计数数据？
- 4. 引用链接指针使用的链表机制应该是单向链表还是双向链表？

## 练习

- 1. 除错高手：以下代码中的错误是什么？

```
std::auto_ptr<SampleClass> object(new SampleClass());
std::auto_ptr<SampleClass> anotherObject(object);
object->DoSomething();
anotherObject->DoSomething();
```

- 2. 使用 `unique_ptr` 类实例化一个继承自 `Fish` 的 `Carp`。将该对象作为 `Fish` 指针传递，并评论是否存在切片问题。

- 3. 除错高手：以下代码中的错误是什么？

```
std::unique_ptr<Tuna> myTuna(new Tuna);
std::unique_ptr<Tuna> copyTuna;
copyTuna = myTuna;
```

## 第 27 课。使用流进行输入和输出

你实际上一直在使用流，贯穿本书始终，从第 1 课“入门”开始，你在其中使用 `std::cout` 在屏幕上显示了“Hello World!”。是时候给 C++ 的这部分应有的关注，并从实用角度审视流了。

在本课中，你将了解

- 什么是流以及如何使用流
- 如何使用流向文件写入数据和从文件读取数据
- 有用的 C++ 流操作

### 流的概念

假设你正在开发一个程序，该程序从磁盘读取数据，将数据写入显示器，从键盘读取用户输入，并将数据保存到磁盘。如果你能使用类似的模式来处理所有读取活动和写入活动，而不关心数据来自哪个设备或位置，或者数据要发送到哪里，那不是很有用吗？这正是 C++ 流为你提供的！

流提供了一种一致的方式来编程读取和写入逻辑（换句话说，就是输入和输出）。你在从磁盘读取数据时使用的流语法，与从键盘接受用户输入时使用的语法相同。同样，你在将数据写入显示器时使用的流语法，与将数据写入磁盘时使用的语法相同。你需要使用正确的流类，类中的实现会处理设备和操作系统特定的细节。

要了解流的工作原理，我们可以参考你第一个 C++ 程序中相关的一行，即第 1 课中的清单 1.1：

```
std::cout << "Hello World!" << std::endl;
```

没错：`std::cout` 是类 `ostream` 的流对象，用于控制台输出。要在清单 1.1 中使用 `std::cout`，你包含了头文件 `<iostream>`，它提供了此功能以及其他功能，例如 `std::cin`，它允许你从流中读取。

那么，当我说流允许一致且特定于设备的访问时，我是什么意思呢？如果你要将“Hello World!”写入文本文件，你会在文件流对象 `fsHello` 上使用此语法：

```
fsHello << "Hello World!" << endl; // "Hello World!" into a file stream
```

如你所见，在 C++ 中选择正确的流类后，将“Hello World!”写入文件与将其写入显示器并没有太大区别。

### 提示

当你向流中写入时使用的运算符 <<，称为流插入运算符。你在向显示器、文件等写入时使用它。

当你将流读入变量时使用的运算符 >>，称为流提取运算符。你在从键盘、文件等读取输入时使用它。

在本课中，你将从实用角度学习流。

### 重要的 C++ 流类和对象

C++ 提供了一组标准类和头文件，帮助你执行一些重要且常用的 I/O 操作。表 27.1 列出了常用的 C++ 流类。

表 27.1 std 命名空间中常用的 C++ 流类

| 类/对象 | 描述 |
| --- | --- |
| cout | 标准输出流，通常重定向到控制台 |
| cin | 标准输入流，通常用于将数据读入变量 |
| cerr | 用于错误的标准输出流 |
| fstream | 用于文件操作的输入和输出流类；继承自 ofstream 和 ifstream |
| ofstream | 用于文件操作的输出流类——即用于创建文件 |
| ifstream | 用于文件操作的输入流类——即用于读取文件 |
| stringstream | 用于字符串操作的输入和输出流类；继承自 istringstream 和 ostringstream；通常用于执行从（或到）字符串和其他类型的转换 |

### 注意

cout、cin 和 cerr 分别是流类 ostream、istream 和 ostream 的全局对象。作为全局对象，它们在 main() 启动之前初始化。

使用流类时，你可以指定操纵器来为你执行特定操作。`std::endl` 是你在本书中一直使用的一个此类操纵器，用于插入换行符：

```
std::cout << "This line ends here" << std::endl;
```

表 27.2 描述了其他一些操纵器。

表 27.2 std 命名空间中用于处理流的常用操纵器

| 操纵器 | 描述 |
| --- | --- |
| 输出操纵器 | |
| endl | 插入换行符并刷新流缓冲区 |
| ends | 插入空字符 |
| 基数操纵器 | |
| dec | 指示流以十进制解释输入或显示输出 |
| hex | 指示流以十六进制解释输入或显示输出 |
| oct | 指示流以八进制解释输入或显示输出 |
| 表示形式操纵器 | |
| fixed | 指示流以定点表示法显示 |
| scientific | 指示流以科学计数法显示 |
| 由头文件 <iomanip> 提供的操纵器 | |
| setprecision | 将小数点精度设置为参数 |
| setw | 将字段宽度设置为参数 |
| setfill | 将填充字符设置为参数 |
| setbase | 设置基数/基，类似于将 dec、hex 或 oct 用作参数 |
| setiosflag | 通过类型为 std::ios_base::fmtflags 的掩码输入参数设置标志 |
| resetiosflag | 恢复由 std::ios_base::fmtflags 中包含的类型指定的特定类型的默认值 |





## 使用 std::cout 将格式化数据写入控制台

std::cout，你用它写入标准输出流，可能是本书迄今为止使用最多的流。是时候重新审视 cout 并使用一些操纵符来更改对齐和显示数据的方式了。

## 使用 std::cout 更改显示数字格式

可以要求 cout 以十六进制或八进制表示法显示整数。清单 27.1 演示了如何使用 cout 以多种格式显示输入的数字。

### 输入

### 清单 27.1 使用 cout 和 <iomanip> 标志以十进制、八进制和十六进制格式显示整数

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
  cout << "Enter an integer: ";
  int input = 0;
  cin >> input;

  cout << "Integer in octal: " << oct << input << endl;
  cout << "Integer in hexadecimal: " << hex << input << endl;

  cout << "Integer in hex using base notation: ";
  cout << setiosflags(ios_base::hex | ios_base::showbase | ios_base::uppercase);
  cout << input << endl;

  cout << "Integer after resetting I/O flags: ";
  cout << resetiosflags(ios_base::hex | ios_base::showbase | ios_base::uppercase);
  cout << input << endl;

  return 0;
}
```

### 输出

输入一个整数：253
八进制整数：375
十六进制整数：fd
使用基数表示法的十六进制整数：0XFD
重置 I/O 标志后的整数：253

### 分析

本示例使用表 27.2 中介绍的操纵符来更改 cout 显示用户提供的同一整数对象 input 的方式。请注意第 10 行和第 11 行中 oct 和 hex 操纵符的用法。在第 14 行，你指示 setiosflags() 以十六进制显示数字，并使用大写字母，因此 cout 将整数输入 253 显示为 0XFD。第 18 行中使用的 resetiosflags() 的效果体现在：cout 再次以十进制表示法显示该整数。

将用于显示整数的进制更改为十进制的另一种方法如下：

```cpp
cout << dec << input << endl; // displays in decimal
```

还可以格式化 cout 显示 pi 等数字的方式：你可以使用定点表示法指定精度，以指示要显示的小数位数，也可以使用科学计数法显示数字。清单 27.2 演示了这些内容及更多内容。

### 输入

### 清单 27.2 使用 cout 以定点和科学计数法显示圆周率和圆的面积

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
  const double Pi = (double)22.0 / 7;
  cout << "Pi = " << Pi << endl;

  cout << endl << "Setting precision to 7: " << endl;
  cout << setprecision(7);
  cout << "Pi = " << Pi << endl;
  cout << fixed << "Fixed Pi = " << Pi << endl;
  cout << scientific << "Scientific Pi = " << Pi << endl;

  cout << endl << "Setting precision to 10: " << endl;
  cout << setprecision(10);
  cout << "Pi = " << Pi << endl;
  cout << fixed << "Fixed Pi = " << Pi << endl;
  cout << scientific << "Scientific Pi = " << Pi << endl;
  cout << endl << "Enter a radius: ";
  double radius = 0.0;
  cin >> radius;
  cout << "Area of circle: " << 2*Pi*radius*radius << endl;

  return 0;
}
```

### 输出

Pi = 3.14286

设置精度为 7：
Pi = 3.142857
定点 Pi = 3.1428571
科学计数法 Pi = 3.1428571e+000

设置精度为 10：
Pi = 3.1428571429e+000
定点 Pi = 3.1428571429
科学计数法 Pi = 3.1428571429e+000

输入半径：9.99
圆的面积：6.2731491429e+002

### 分析

输出演示了如何在第 10 行将精度提高到 7、在第 16 行提高到 10，从而更改 pi 值的显示方式。还请注意，操纵符 `scientific` 导致计算出的圆面积显示为 `6.2731491429e+002`。

## 使用 std::cout 对齐文本并设置字段宽度

你可以使用 `setw()` 等操纵符来设置字段宽度（以字符为单位）。然后，向流中插入的任何内容都将在指定宽度内右对齐。同样，你可以使用 `setfill()` 来确定在这种情况下填充空区域的字符，如清单 27.3 所示。

### 输入

### 清单 27.3 通过 `setw()` 设置字段宽度并使用 `setfill()` 操纵符设置填充字符

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
  cout << "Hey - default!" << endl;

  cout << setw(35); // set field width to 25 columns
  cout << "Hey - right aligned!" << endl;

  cout << setw(35) << setfill('*');
  cout << "Hey - right aligned!" << endl;

  cout << "Hey - back to default!" << endl;

  return 0;
}
```

### 输出

嘿 - 默认！
               嘿 - 右对齐！
***************嘿 - 右对齐！
嘿 - 回到默认！

### 分析

输出演示了在第 8 行向 cout 提供 setw(35) 以及在第 11 行将 setfill('*') 与 setw(35) 一起提供的效果。你会发现，后者导致文本前的空闲空间以 setfill() 指定的星号显示。

## 使用 std::cin 进行输入

std::cin 功能多样，使你能够将输入读入到老式平庸数据类型，例如 int、double 和 char*，你也可以使用 getline() 等方法从屏幕读取行或字符。

## 使用 std::cin 将输入读入老式平庸数据类型

你可以通过 cin 直接从标准输入馈送整数、双精度浮点数和字符。清单 27.4 演示了如何使用 cin 从用户那里读取简单数据类型。

### 输入

### 清单 27.4 使用 cin 将输入读入 int、将使用科学计数法的浮点数读入 double、以及将三个字母读入 char

```cpp
#include<iostream>
using namespace std;

int main()
{
  cout << "Enter an integer: ";
  int inputNum = 0;
  cin >> inputNum;

  cout << "Enter the value of Pi: ";
  double Pi = 0.0;
  cin >> Pi;

  cout << "Enter three characters separated by space: " << endl;
  char char1 = '\0', char2 = '\0', char3 = '\0';
  cin >> char1 >> char2 >> char3;

  cout << "The recorded variable values are: " << endl;
  cout << "inputNum: " << inputNum << endl;
  cout << "Pi: " << Pi << endl;
  cout << "The three characters: " << char1 << char2 << char3 << endl;

  return 0;
}
```

### 输出

输入一个整数：32
输入 Pi 的值：0.314159265e1
输入由空格分隔的三个字符：
c + +
记录的变量值为：
inputNum: 32
Pi: 3.14159
三个字符：c++

### 分析

清单 27.4 最有趣的部分在于，你使用指数表示法输入了 pi 的值，这在输出中有所体现，并且 cin 将该数据填入 double Pi。请注意，你可以在单行内填充三个字符变量，如第 15 行所示。

## 使用 std::cin::get 将输入读入 char* 缓冲区

正如 cin 允许你直接写入 int 一样，你也可以对 C 风格的 char 数组执行相同操作：

```cpp
cout << "Enter a line: " << endl;
char charBuf[10]; // can contain max 10 chars
cin >> charBuf; // Danger: user may enter more than 10 chars
```

向 C 风格字符串缓冲区写入数据时，非常重要的一点是不要超出缓冲区边界，以避免崩溃或安全漏洞。因此，读入 C 风格 char 缓冲区的更好方法如下：

```cpp
cout << "Enter a line: " << endl;
char charBuf[10] = {0};
cin.get(charBuf, 9); // stop inserting at the 9th character
```

清单 27.5 演示了将文本插入 C 风格缓冲区的这种更安全的方法。

### 输入

### 清单 27.5 将文本插入 char 缓冲区而不超出其边界

```cpp
#include<iostream>
#include<string>
using namespace std;

int main()
{
    cout << "Enter a line: " << endl;
    char charBuf[10];
    cin.get(charBuf, 10);
    cout << "charBuf: " << charBuf << endl;

    return 0;
}
```

### 输出

输入一行：
测试我是否可以越过缓冲区的边界
charBuf: Testing I

### 分析

如输出所示，在这种情况下，由于在第 8 行使用了 cin.get，你只将用户输入的前九个字符读入 char 缓冲区。这是处理给定长度缓冲区的最安全方法。





> **提示**
> 如果可能，根本不要使用 `char` 数组！请使用 `std::string` 代替 `char*` 或 `char[]`。

## 使用 std::cin 将输入读入 std::string

`cin` 是一个多功能工具，你甚至可以使用它直接将用户输入的字符串扫描到 `std::string` 中：

```cpp
std::string input;
cin >> input; // stops insertion at the first space
```

清单 27.6 演示了如何使用 `cin` 将输入读入 `std::string`。

### 输入

### 清单 27.6 使用 cin 将文本插入 std::string

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
  cout << "Enter your name: ";
  string name;
  cin >> name;
  cout << "Hi " << name << endl;

  return 0;
}
```

### 输出

```
Enter your name: Siddhartha Rao
Hi Siddhartha
```

### 分析

输出或许会让你惊讶，因为它只显示了我的名，而没有显示完整的输入字符串。那么发生了什么？显然，`cin` 在遇到第一个空白字符时就会停止插入。

要允许用户输入包含空格的完整行，你需要使用 `getline()`：

```cpp
string name;
getline(cin, name);
```

`getline()` 与 `cin` 的这种用法在清单 27.7 中有演示。

### 输入

### 清单 27.7 使用 getline() 和 cin 读取用户输入的完整行

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    cout << "Enter your name: ";
    string name;
    getline(cin, name);
    cout << "Hi " << name << endl;

    return 0;
}
```

### 输出

```
Enter your name: Siddhartha Rao
Hi Siddhartha Rao
```

### 分析

如第 8 行所示，getline() 的作用是确保不跳过空白字符。现在输出包含用户输入的完整行。

## 使用 std::fstream 进行文件处理

std::fstream 是 C++ 提供的一个类，用于（相对）与平台无关的文件访问。std::fstream 继承自 std::ofstream 用于写入文件，以及 std::ifstream 用于读取文件。

换句话说，std::fstream 同时提供读取和写入功能。

### 提示

要使用类 std::fstream 或其基类，请包含此头文件：

```cpp
#include <fstream>
```

## 使用 open() 和 close() 打开和关闭文件

要使用 fstream、ofstream 或 ifstream 类，你需要使用 open() 方法打开文件：

```cpp
fstream myFile;
myFile.open("HelloFile.txt", ios_base::in|ios_base::out|ios_base::trunc);
if (myFile.is_open()) // check if open() succeeded
{
    // do reading or writing here
    myFile.close();
}
```

open() 接受两个参数。第一个是要打开的文件的路径和名称。（如果不提供路径，则假设应用程序的当前目录设置。）第二个参数是打开文件的模式。所选模式允许即使文件已存在也能创建文件（ios_base::trunc），并允许你读取和写入文件（in | out）。

请注意使用 is_open() 来测试 open() 是否成功。

### 注意

> 使用 close() 关闭流对于保存文件至关重要。

打开文件流的另一种方法是通过构造函数：

```cpp
fstream myFile("HelloFile.txt", ios_base::in|ios_base::out|ios_base::trunc);
```

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_685_0.png)

或者，如果你只想以写入方式打开文件，请使用以下内容：

```cpp
ofstream myFile("HelloFile.txt", ios_base::out);
```

如果你想以读取方式打开文件，请使用以下内容：

```cpp
ifstream myFile("HelloFile.txt", ios_base::in);
```

### 提示

> 无论你使用构造函数还是成员方法 open，建议在继续使用相应的文件流对象之前，先使用 open() 检查文件是否成功打开。

文件流可以以多种模式打开：

- `ios_base::app`: 追加到现有文件末尾，而不是截断它们
- `ios_base::ate`: 将你定位在文件末尾，但你可以将数据写入文件中的任何位置
- `ios_base::trunc`: 导致现有文件被截断；这是默认模式
- `ios_base::binary`: 创建二进制文件；默认是文本
- `ios_base::in`: 仅以读取操作方式打开文件
- `ios_base::out`: 仅以写入操作方式打开文件

## 使用 open() 和插入运算符 << 创建和写入文本文件

打开文件流后，你可以使用插入运算符 << 向其中写入内容，如清单 27.8 所示。

### 输入

### 清单 27.8 使用 ofstream 创建新文本文件并向其中写入文本

```cpp
#include <fstream>
#include <iostream>
using namespace std;

int main()
{
    ofstream myFile;
    myFile.open("HelloFile.txt", ios_base::out);

    if(myFile.is_open())
    {
        cout << "File open successful" << endl;

        myFile << "My first text file!" << endl;
        myFile << "Hello file!";

        cout << "Finished writing to file, will close now\n";
        myFile.close();
    }

    return 0;
}
```

### 输出

```
File open successful
Finished writing to file, will close now

Content of file HelloFile.txt:

My first text file!
Hello file!
```

### 分析

第 7 行以 ios_base::out 模式打开文件，即专用于写入。在第 9 行，你测试 open() 是否成功，然后继续使用插入运算符 << 向文件流写入内容，如第 13 行和第 14 行所示。最后，在第 17 行关闭文件并返回。

### 注意

清单 27.8 演示了如何以与使用 cout 向标准输出（控制台）写入相同的方式向文件流写入内容。

这表明 C++ 中的流允许以类似的方式处理不同设备，通过 cout 向显示器写入文本的方式与通过 ofstream 向文件写入文本的方式相同。

## 使用 open() 和提取运算符 >> 读取文本文件

你可以使用 fstream 读取文件，并使用标志 ios_base::in 打开它，或者使用 ifstream。清单 27.9 展示了如何从清单 27.8 创建的文件 HelloFile.txt 中读取文本。

### 输入

### 清单 27.9 从文件 HelloFile.txt 中读取文本（在清单 27.8 中创建）

```cpp
#include <fstream>
#include <iostream>
#include <string>
using namespace std;

int main()
{
    ifstream myFile;
    myFile.open("HelloFile.txt", ios_base::in);

    if(myFile.is_open())
    {
        cout << "File open successful. It contains: \n";
        string fileContents;
        while(myFile.good())
        {
            getline(myFile, fileContents);
            cout << fileContents << endl;
        }
        
        cout << "Finished reading file, will close now\n";
        myFile.close();
    }
    else
        cout << "open() failed: check if file is in right folder\n";
        
    return 0;
}
```

### 输出

```
File open successful. It contains:
My first text file!
Hello file!
Finished reading file, will close now
```

### 注意

> 因为清单 27.9 读取的是使用清单 27.8 创建的文本文件 "HelloFile.txt"，所以你需要将该文件移动到本项目的工作目录中。

### 分析

与往常一样，你使用 is_open() 来验证第 8 行中 open() 调用是否成功。你逐行读取文件，只要第 15 行中的 good() 方法返回 true 即可。请注意在第 18 行中使用提取运算符 (>>) 将文件内容直接读入字符串，然后使用 cout 显示。在本示例中，你使用 getline() 从文件流读取输入，其方式与清单 27.7 中完全相同，在那里你使用它从用户处一次读取一整行输入。

## 写入和读取二进制文件

写入二进制文件的过程与你迄今所学的内容差别不大。打开文件时，使用 ios_base::binary 标志作为掩码非常重要。你通常使用 ofstream::write 或 ifstream::read 来写入或读取二进制文件，如清单 27.10 所示。

### 输入

### 清单 27.10 将结构体写入二进制文件并重建它

```cpp
#include <fstream>
#include <iostream>
#include <string>
#include <sstream>
using namespace std;

struct Human
{
 char name[20] = "John";
 int age = 40;
 char DOB[20] = "1981 Sep 1";
};

int main()
{
 Human aPerson;

 ofstream fsOut ("MyBinary.bin", ios_base::out | ios_base::binary);
 if(fsOut.is_open())
 {
  cout << "Writing one Human to a binary file " << endl;
  fsOut.write(reinterpret_cast<char*>(&aPerson), sizeof(aPerson));
  fsOut.close();
 }

 ifstream fsIn ("MyBinary.bin", ios_base::in | ios_base::binary);
 if(fsIn.is_open())
 {
  Human readHuman;
  fsIn.read(&readHuman, sizeof(readHuman));

  cout << "Reading information from binary file: " << endl;
  cout << "Name = " << readHuman.name << endl;
  cout << "Age = " << readHuman.age << endl;
  cout << "Date of Birth = " << readHuman.DOB << endl;
 }

 return 0;
}





## 输出

将一个 Human 写入二进制文件
从二进制文件读取信息：
姓名 = John
年龄 = 40
出生日期 = 1981 Sep 1

## 分析

在第 15 到 23 行中，你创建一个结构体 Human 的实例，并使用 ofstream 将其持久化到磁盘上的二进制文件 MyBinary.bin 中。然后在第 25 到 35 行中，使用另一个类型为 ifstream 的流对象读取这些信息。诸如名称之外的属性的输出是通过从二进制文件读取的信息来实现的。本示例还演示了使用 ifstream::read 和 ofstream::write 分别读取和写入文件的 ifstream 和 ofstream 的用法。注意第 21 行中 reinterpret_cast 的用法，它指示编译器将 struct* 解释为 char*。在第 29 行中，你使用 C 风格的强制转换而不是 reinterpret_cast。

## 注意

通常，我会使用可扩展格式（如 XML）或更易读的格式（如 JSON）来持久化带有所有属性的结构体 Human。我在此处未这样做，是因为此清单仅用于演示目的。

如果结构体 Human 按清单 27.10 所示的版本交付，并在交付后向其中添加新属性（例如 numChildren），则你需要担心 ifstream::read 功能能否正确读取使用旧版本创建的二进制数据。

## 使用 std::stringstream 进行字符串转换

假设你有一个字符串，其中包含字符串值 45。如何将此字符串值转换为值为 45 的整数？又如何执行相反的操作：将整数转换为字符串？C++ 提供的最有用的实用工具之一是类 stringstream，它使你能够执行各种转换活动。

## 提示

要使用类 std::istringstream，请包含此头文件：

```
#include <sstream>
```

清单 27.11 演示了一些简单的 stringstream 操作。

## 输入

### 清单 27.11 使用 std::stringstream 将整数值转换为字符串表示形式及其反向转换

```
0: #include<fstream>
1: #include<sstream>
2: #include<iostream>
3: using namespace std;
4:
5: int main()
6: {
7:   cout << "Enter an integer: ";
8:   int input = 0;
9:   cin >> input;
10:
11:   stringstream converterStream;
12:   converterStream << input;
13:   string inputAsStr;
14:   converterStream >> inputAsStr;
15:
16:   cout << "Integer Input = " << input << endl;
17:   cout << "String gained from integer = " << inputAsStr << endl;
18:
19:   stringstream anotherStream;
20:   anotherStream << inputAsStr;
21:   int copy = 0;
22:   anotherStream >> copy;
23:
24:   cout << "Integer gained from string, copy = " << copy << endl;
25:
26:   return 0;
27: }
```

## 输出

请输入一个整数：45
整数输入 = 45
从整数获得的字符串 = 45
从字符串获得的整数，副本 = 45

## 分析

在本示例中，你要求用户输入一个整数值。如第 12 行所示，你使用运算符 `<<` 将此整数插入 `stringstream` 对象。然后，你在第 14 行中使用提取运算符 (`>>`) 将整数转换为字符串。之后，你以该字符串为起点，获取字符串 `inputAsStr` 中所持数值的整数表示副本。

| **DO** | **DON'T** |
| :--- | :--- |
| **DO** 当你仅打算从文件读取时，请使用 `ifstream`。<br>**DO** 当你仅打算写入文件时，请使用 `ofstream`。<br>**DO** 请记住，在向流中插入或从流中提取之前，请通过 `is_open()` 检查文件流是否已成功打开。 | **DON'T** 在使用完文件流后，请不要忘记使用方法 `close()` 关闭文件流。<br>**DON'T** 请不要忘记，通过 `cin >> strData;` 从 `cin` 提取到 `string` 通常会导致 `strData` 包含直到第一个空白字符之前的文本，而不包含整行。<br>**DON'T** 请不要忘记，函数 `getline(cin, strData);` 会从输入流中获取整行，包括空白字符。 |

## 总结

本课从实践角度教你了解 C++ 流。你了解到，你自本书一开始就一直在使用诸如 I/O 流 `cout` 和 `cin` 之类的流。你现在知道如何创建简单的文本文件以及如何从中读取或写入。你了解了 `stringstream` 如何帮助你将整数等简单类型转换为字符串，反之亦然。

## 问答

Q. 我看到可以使用 fstream 同时写入和读取文件，那么何时应该使用 ofstream 和 ifstream？

A. 如果你的代码或模块仅需要从文件读取，则应使用 ifstream。同样，如果它仅需要写入文件，则应使用 ofstream。fstream 在两种情况下都可用，但为了确保数据和代码的完整性，最好采用类似于使用 const（这也不是必需的）的限制性策略。

Q. 何时应该使用 cin.get()，何时应该使用 cin.getline()？

A. cin.getline() 可确保你捕获用户输入的整行，包括空白字符。cin.get() 可帮助你一次捕获一个字符的用户输入。

Q. 何时应该使用 stringstream？

A. 使用 stringstream 将整数和其他简单类型转换为字符串，反之亦然，如清单 27.11 所示。

## 研讨会

研讨会提供测验问题，以帮助你巩固对所学内容的理解，并提供练习，让你有机会使用所学知识。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保你理解答案后再继续学习下一课。

## 测验

- 1. 你仅需要写入文件。应该使用哪种流？
- 2. 如何使用 cin 从输入流中获取完整行？
- 3. 你需要将 std::string 对象写入文件。应该选择 ios_base::binary 模式吗？
- 4. 你使用 open() 打开了一个流。为什么要使用 is_open()？

## 练习

### 1. 错误排查：以下代码中有什么错误？

```
fstream myFile;
myFile.open("HelloFile.txt", ios_base::out);
myFile << "Hello file!";
myFile.close();
```

### 2. 错误排查：以下代码中有什么错误？

```
ifstream myFile("SomeFile.txt");
if (myFile.is_open())
{
    myFile << "This is some text" << endl;
    myFile.close();
}
```

## 第 28 课。异常处理

本课教你如何处理会中断程序流程的非同寻常的情况。迄今为止的课程大多采取极其乐观的方法，假设内存分配将成功、文件将被找到等等。现实并不总是如此。

在本课中，你将学习

- 什么是异常
- 如何处理异常
- 异常处理如何帮助你交付稳定的 C++ 应用程序

### 什么是异常？

假设一个程序分配内存、读写数据、保存到文件——样样俱全。它在你出色的开发环境中完美运行，你为自己的应用程序没有泄漏一个字节（尽管它管理着一个千兆字节）而感到自豪！你交付应用程序，客户将其部署在 1000 个工作站的环境中。有些计算机已经使用了 10 年。第一个投诉很快就会传到你这里。一些用户抱怨“访问违规”，另一些用户说他们遇到了“未处理的异常”。

你的应用程序在你的环境中运行良好，那么现在为什么会出现所有这些问题？

事实是，外部世界非常多样化。没有两台计算机是相同的，即使它们具有相同的硬件配置。每台计算机上运行的软件和机器的状态决定了特定时间可用的资源量。在你的环境中完美工作的内存分配可能在另一个环境中失败。此类失败会导致异常。

异常会中断应用程序的正常流程。毕竟，如果没有可用内存，你的应用程序可能无法实现其目标。但是，你的应用程序可以处理异常，向用户显示友好的错误消息，执行所需的任何最小救援操作，并优雅退出。

处理异常可以帮助避免那些“未处理的异常”屏幕和错误消息。让我们看看 C++ 提供了哪些工具来处理异常。

### 什么导致异常？

异常可能由外部因素引起，例如资源不足的系统，也可能由应用程序内部的因素引起，例如使用了包含无效值的指针或除以零错误。某些模块的设计是通过向调用方抛出异常来通信错误。





## 注意

> 为了保护你的代码免受异常影响，你要“处理”异常，从而使你的代码成为“异常安全”。

## 通过 try 和 catch 实现异常安全

try 和 catch 是 C++ 中实现异常安全时最重要的关键字。要使语句具有异常安全性，你将它们包含在 try 块中，并使用 catch 块来处理 try 块中出现的异常：

```
void SomeFunc()
{
    try
    {
        int* numPtr = new int;
        *numPtr = 999;
        delete numPtr;
    }
    catch(...) // ... catches all exceptions
    {
        cout << "Exception in SomeFunc()" << endl;
    }
}
```

### 使用 catch(...) 处理所有异常

在第 8 课“指针与引用详解”中，我提到过，new 的默认形式在成功时返回指向内存位置的有效指针，但在失败时会抛出异常。清单 28.1 演示了如何使用 new 使内存分配具有异常安全性，并处理计算机无法分配你请求的内存的情况。

#### 输入

##### 清单 28.1 使用 try 和 catch 确保内存分配的异常安全性

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     cout << "Enter number of integers you wish to reserve: ";
6:     try
7:     {
8:  int input = 0;
9:  cin >> input;
10:
11:  // Request memory space and then return it
12:  int* numArray = new int[input];
13:  delete[] numArray;
14: }
15:
16: catch (...) {
18:  cout << "Exception occurred. Got to end, sorry!" << endl;
19: }
20: return 0;
21: }
```

#### 输出

Enter number of integers you wish to reserve: -1
Exception occurred. Got to end, sorry!

#### 分析

在此示例中，我使用 -1 作为要保留的整数个数。这个输入很荒谬，但用户总是会做荒谬的事情。如果没有异常处理程序，程序会遇到非常糟糕的结局。但多亏了异常处理程序，你看到输出显示了一条得体的消息：Got to end, sorry！

清单 28.1 演示了 try 和 catch 块的用法。catch(...) 接受参数，就像函数一样，而 ... 表示此 catch 块接受各种异常。但是，在这种情况下，你可能希望专门隔离 std::bad_alloc 类型的异常，因为这些异常是在 new 失败时抛出的。捕获特定类型将帮助你特别处理那种问题；例如，你可以向用户显示一条消息，说明究竟出了什么问题。

### 捕获特定类型的异常

清单 28.1 中的异常是从 C++ 标准库抛出的。此类异常是已知类型，捕获特定类型的异常对你有好处，因为这意味着你可以确定异常的原因，进行更好的清理，或者至少向用户显示精确的消息，就像清单 28.2 所做的那样。

#### 输入

##### 清单 28.2 捕获 std::bad_alloc 类型的异常

```
0: #include <iostream>
1: #include <exception> // to catch exception bad_alloc
2: using namespace std;
3:
4: int main()
5: {
6:     cout << "Enter number of integers you wish to reserve: ";
7:     try
8:     {
9:         int input = 0;
10:         cin >> input;
11:
12:         // Request memory space and then return it
13:         int* numArray = new int[input];
14:         delete[] numArray;
15:     }
16:     catch (std::bad_alloc& exp)
17:     {
18:         cout << "Exception encountered: " << exp.what() << endl;
19:         cout << "Got to end, sorry!" << endl;
20:     }
21:     catch(...)
22:     {
23:         cout << "Exception encountered. Got to end, sorry!" << endl;
24:     }
25:     return 0;
26: }
```

#### 输出

Enter number of integers you wish to reserve: -1
Exception encountered: bad array new length
Got to end, sorry!

#### 分析

将清单 28.2 的输出与清单 28.1 的输出进行比较。清单 28.2 中的代码可以为应用程序突然结束提供更精确的原因：bad array new length。此清单有一个额外的 catch 块（是的，两个 catch 块）。其中一个捕获 catch(bad_alloc) 类型的异常，显示在第 16 至 20 行，该异常由 new 抛出。

## 提示

通常，你可以根据预期的异常和有帮助的代码块，按需插入任意数量的 catch() 块，一个接一个。

在清单 28.2 中，`catch(...)` 捕获其他 `catch` 语句未显式捕获的所有异常类型。

## 使用 throw 抛出特定类型的异常

在清单 28.2 中，当你捕获 `std::bad_alloc` 时，你实际上捕获了由 `new` 抛出的 `std::bad_alloc` 类对象。你可以抛出自己选择的异常。你只需要关键字 `throw`：

```
void DoSomething()
{
    if(something_unwanted)
        throw object;
}
```

让我们在清单 28.3 中学习 `throw` 在自定义异常中的用法，该异常用于除以两个数。

### 输入

#### 清单 28.3 尝试除以零时抛出自定义异常

```
0: #include<iostream>
1: using namespace std;
2:
3: double Divide(double dividend, double divisor)
4: {
5:     if(divisor == 0)
6:         throw "Dividing by 0 is a crime";
7:     return (dividend / divisor);
8: }
9:
10: int main()
11: {
12:     cout << "Enter dividend: ";
13:     double dividend = 0;
14:     cin >> dividend;
15:     cout << "Enter divisor: ";
16:     double divisor = 0;
17:     cin >> divisor;
18:
19:     try
20:     {
22: cout << "Result is: " << Divide(dividend, divisor);
23: }
24: catch(const char* exp)
25: {
26: cout << "Exception: " << exp << endl;
27: cout << "Sorry, can't continue!" << endl;
28: }
29:
30: return 0;
31: }
```

#### 输出

```
Enter dividend: 2021
Enter divisor: 0
Exception: Dividing by 0 is a crime
Sorry, can't continue!
```

#### 分析

此示例不仅演示了你可以捕获 `const char*` 类型的异常（如第 24 行所示），还演示了你捕获了在被调用函数 `Divide()` 中第 6 行抛出的异常。请注意，你并未将 `main()` 的全部内容包含在 `try {}` 中；你只包含了预期会抛出异常的部分。这通常是一种良好的做法，因为异常处理会降低代码的执行性能。

### 异常处理的工作原理

在清单 28.3 中，你在函数 `Divide()` 中抛出了 `char*` 类型的异常，该异常在调用函数 `main()` 的 `catch(char*)` 处理程序中被捕获。

在抛出异常的位置，使用 `throw` 时，编译器会插入动态查找，以查找能够处理该异常的兼容 `catch(Type)`。异常处理逻辑首先检查抛出异常的行是否位于 `try` 块内。如果是，它会寻找能够处理该类型异常的 `catch(Type)`。如果 `throw` 语句不在 `try` 块内，或者没有针对该异常类型的兼容 `catch()`，异常处理逻辑会在调用函数中查找。因此，异常处理逻辑会沿调用栈向上查找，一个接一个地调用函数，寻找合适的 `catch(Type)` 来处理异常。在栈展开过程的每个步骤中，该函数的局部变量都会被销毁，销毁顺序与构造顺序相反。这在清单 28.4 中得到演示。

#### 输入

##### 清单 28.4 异常发生时局部对象的销毁顺序

```
0: #include <iostream>
1: using namespace std;
2:
3: struct StructA
4: {
5:     StructA() { cout << "StructA constructor" << endl; }
6:     ~StructA() { cout << "StructA destructor" << endl; }
7: };
8:
9: struct StructB
10: {
11:     StructB() { cout << "StructB constructor" << endl; }
12:     ~StructB() { cout << "StructB destructor" << endl; }
13: };
14:
15: void FuncB() // throws
16: {
17:     cout << "In Func B" << endl;
18:     StructA objA;
19:     StructB objB;
20:     cout << "About to throw up!" << endl;
21:     throw "Throwing for the heck of it";
22: }
23:
24: void FuncA()
25: {
26:     try
27:     {
28:         cout << "In Func A" << endl;
29:         StructA objA;
30:         StructB objB;
31:         FuncB();
32:         cout << "FuncA: returning to caller" << endl;
33:     }
34:     catch(const char* exp)
35:     {
36:         cout << "FuncA: Caught exception: " << exp << endl;
37:         cout << "Handled it, will not throw to caller" << endl;
38:     } // throw; // uncomment this line to throw to main()
39: }
40:
41:
42: int main()
43: {
44:     cout << "main(): Started execution" << endl;
45:     try
46:     {
```





47:         FuncA();
48:     }
49:     catch(const char* exp)
50:     {
51:         cout << "Exception: " << exp << endl;
52:     }
53:     cout << "main(): exiting gracefully" << endl;
54:     return 0;
55: }
```

main(): Started execution
In Func A
StructA constructor
StructB constructor
In Func B
StructA constructor
StructB constructor
About to throw up!
StructB destructor
StructA destructor
StructB destructor
StructA destructor
FuncA: Caught exception: Throwing for the heck of it
Handled it, will not throw to caller
main(): exiting gracefully

## 分析

在清单 28.4 中，main() 调用 FuncA()，FuncA() 调用 FuncB()，FuncB() 在第 21 行抛出一个异常。调用函数 FuncA() 和 main() 都是异常安全的，因为它们都实现了 catch(const char*) 块。FuncB() 抛出异常，但没有 catch() 块，因此 FuncA() 中第 34 至 39 行的 catch 块是来自 FuncB() 的抛出异常的第一个处理程序，因为 FuncA() 是 FuncB() 的调用方。请注意，FuncA() 认为此异常不严重，因此未将其传播至 main()。因此，main() 仿佛没有发生任何问题一样继续执行。如果取消注释第 38 行，异常将被抛给 FuncB() 的调用方——即 main() 也会接收到它。

输出还指示了对象的创建顺序（与代码中实例化它们的顺序相同）以及抛出异常后销毁对象的顺序（实例化顺序的逆序）。这种情况不仅发生在抛出异常的 FuncB() 中，还发生在调用 FuncB() 并处理抛出异常的 FuncA() 中。

## 注意

清单 28.4 演示了抛出异常时如何调用局部对象的析构函数。

如果由于异常而调用的对象的析构函数也抛出异常，将导致应用程序异常终止。这就是为什么建议不要从析构函数中抛出异常。

## 类 std::exception

在清单 28.2 中捕获 `std::bad_alloc` 时，你实际上捕获了由 `new` 抛出的 `std::bad_alloc` 类对象。`std::bad_alloc` 是一个继承自 C++ 标准类 `std::exception` 的类，在头文件 `<exception>` 中声明。

`std::exception` 是以下重要异常的基类：

- **bad_alloc**: 使用 `new` 请求内存失败时抛出
- **bad_cast**: 当你尝试转换错误类型（即没有继承关系的类型）时由 `dynamic_cast` 抛出
- **ios_base::failure**: 由 `iostream` 库中的函数和方法抛出

作为基类的 `std::exception` 支持非常有用且重要的虚方法 `what()`，它会对导致异常的问题性质提供更具描述性的解释。在清单 28.2 中，第 18 行的 `exp.what()` 提供了信息 `bad array new length`，以告诉你出了什么问题。你可以利用 `std::exception` 是许多异常类型的基类这一特点，创建一个 `catch(const std::exception&)`，它可以捕获所有以 `std::exception` 为基类的异常：

```
void SomeFunc()
{
    try
    {
        // code made exception safe
    }
    catch (const std::exception& exp) // catch bad_alloc, bad_cast, etc
    {
        cout << "Exception encountered: " << exp.what() << endl;
    }
}
```

## 从 std::exception 派生的自定义异常类

你可以抛出任意类型的异常。但是，继承自 `std::exception` 有一个好处：所有现有的带有 `catch(const std::exception&)` 的异常处理程序（用于 bad_alloc、bad_cast 等）都会自动扩展以捕获你的新异常类，因为它与它们共享相同的基类。清单 28.5 演示了这一点。

## 输入

## 清单 28.5 继承自 std::exception 的类 CustomException

```
0: #include <exception>
1: #include <iostream>
2: #include <string>
3: using namespace std;
4:
5: class CustomException: public std::exception
6: {
7:     string reason;
8: public:
9:     // constructor, needs reason
10:     CustomException(const char * why):reason(why) { }
11:
12:     // redefining virtual function to return 'reason'
13:     virtual const char* what() const throw()
14:     {
15:         return reason.c_str();
16:     }
17: };
18:
19: double Divide(double dividend, double divisor)
20: {
21:     if(divisor == 0)
22:         throw CustomException("CustomException: Division by 0");
23:
24:     return (dividend / divisor);
25: }
26:
27: int main()
28: {
29:     cout << "Enter dividend: ";
30:     double dividend = 0;
31:     cin >> dividend;
32:     cout << "Enter Divisor: ";
33:     double divisor = 0;
34:     cin >> divisor;
35:     try
36:     {
37:         cout << "Result is: " << Divide(dividend, divisor);
38: }
39: catch(exception& exp) // catch CustomException, bad_alloc, etc
40: {
41: cout << exp.what() << endl;
42: cout << "Sorry, can't continue!" << endl;
43: }
44:
45: return 0;
46: }
```

## 输出

Enter dividend: 2021
Enter divisor: 0
CustomException: Division by 0
Sorry, can't continue!

## 分析

此示例是对清单 28.3 的改进，后者在除以零时抛出一个简单的 `char*` 异常。在此示例中，我们实例化了在第 5 至 17 行定义的、继承自 `std::exception` 的类 `CustomException` 的对象，并在遇到除以零尝试时在第 22 行抛出它。请注意自定义异常类如何在第 13 至 16 行实现虚函数 `what()`，本质上是返回抛出异常的原因。`main()` 中第 39 至 43 行的 `catch(exception&)` 逻辑不仅处理类 `CustomException`，还处理具有相同基类 `exception` 的其他类型（如 `bad_alloc`）的异常。

## 注意

> 请注意清单 28.5 中第 13 行虚方法 `CustomException::what()` 的声明：
> 
> `virtual const char* what() const throw();`
> 
> 它以 `throw()` 结尾，这意味着该函数本身不应抛出异常——这是用作异常对象的类的一项非常重要且相关的限制。如果你仍在此函数中插入 throw，可以预期会收到编译器警告。
> 
> 如果函数以 `throw(int)` 结尾，则意味着该函数预期会抛出类型为 `int` 的异常。

| 做（DO） | 不要（DON'T） |
|---|---|
| 记住捕获 `std::exception` 类型的异常。 | 不要从析构函数中抛出异常。 |
| 记住将自定义异常类（如有）继承自 `std::exception`。 | 不要理所当然地认为内存分配会成功；使用 `new` 的代码应始终是异常安全的，并置于带有 `catch(std::exception&)` 的 `try` 块中。 |
| 抛出异常，但要谨慎。它们不是返回值的替代品。 | 不要在 `catch()` 块中插入任何重型逻辑或资源分配。你不希望在处理一个异常时引发新的异常。 |

## 总结

在本课中，你学习了实用 C++ 编程的重要部分。使你的应用程序在超出自身开发环境之外的情况下保持稳定，对于客户满意度和直观的用户体验至关重要，而异常处理是确保这种稳定性的必要部分。你发现分配资源或内存的代码可能会失败，因此需要使其异常安全。你了解了 C++ 异常类 `std::exception`，并且如果你需要编程自定义异常类，理想情况下应继承自 `std::exception`。

## 问答

**Q. 我为什么要抛出异常而不是返回错误？**

**A.** 你并不总能有幸能够返回错误。如果对 `new` 的调用失败，你需要处理由 `new` 抛出的异常，以防止应用程序崩溃。此外，如果错误非常严重并使应用程序未来无法正常运行，你应该考虑抛出异常。





### Q. 我的异常类应该继承自 `std::exception` 吗？

A. 继承自 `std::exception` 并非强制性的，但这有助于你重用所有已捕获 `std::exception` 类型异常的 `catch()` 块。你可以编写一个不继承自其他任何类的异常类，但那样你就必须在所有相关位置插入新的 `catch(MyNewExceptionTypes)` 语句。

### Q. 我有一个会抛出异常的函数。是否需要在抛出异常的同一个函数中捕获它？

A. 完全不需要。只需确保抛出的异常类型在调用栈中的某个调用函数中被捕获即可。

### Q. 构造函数可以抛出异常吗？

A. 构造函数实际上别无选择！它们没有返回值，而抛出异常是表达异议的最佳方式。

### Q. 析构函数可以抛出异常吗？

A. 从技术上讲，可以。然而，这是一种不良实践，因为当由于异常导致栈展开时，析构函数也会被调用。因此，一个在异常触发时被调用的析构函数如果自身又抛出异常，显然会导致一个已经不稳定、试图正常退出的应用程序出现相当糟糕的情况。

## 工作坊

工作坊提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你有机会运用所学知识。在查看附录 E 中的答案之前，请先尝试回答测验和练习问题，并确保你理解答案后再继续下一课。

## 测验

- 1. `std::exception` 是什么？
- 2. 使用 `new` 分配失败时会抛出什么类型的异常？
- 3. 例如，在异常处理程序（即 `catch` 块）中分配一百万个整数来备份现有数据，是否可接受？
- 4. 你将如何捕获继承自 `std::exception` 的类 `MyException` 的异常对象？

## 练习

### 1. Bug 终结者：以下代码有什么问题？

```cpp
class SomeIntelligentStuff
{
    bool isStuffGoneBad;
public:
    ~SomeIntelligentStuff()
    {
        if(isStuffGoneBad)
            throw "Big problem in this class, just FYI";
    }
}
```

### 2. Bug 终结者：以下代码有什么问题？

```cpp
int main()
{
    int* millionNums = new int[1000000];
    // do something with the million integers

    delete[] millionNums;
}
```

### 3. Bug 终结者：以下代码有什么问题？

```cpp
int main()
{
    try
    {
        int* millionNums = new int[1000000];
        // do something with the million integers

        delete[] millionNums;
    }
    catch(exception& exp)
    {
        int* anotherMillion = new int[1000000];
        // take back up of millionNums and save it to disk
    }
}
```

## 第 29 课。C++20 概念、范围、视图和适配器

你已经学习了 C++ 编程的基础知识。事实上，你在理解如何使用标准模板库（STL）、模板和标准库来编写高效、紧凑的代码方面，已经超越了理论界限。是时候了解 C++20 中的新增内容了。

在本课中，你将学习

- 概念的基础知识
- 定义自己的概念
- 范围、视图和适配器的基础知识
- 使用适配器在范围上创建视图

### 提示

编写本文时，主流编译器尚未完全支持 C++20。GNU g++ 和 MSVC 目前对本课介绍的功能提供了最多的支持。编译器支持在不断改进，使用你最喜欢的编译器的最新版本非常重要，尤其是在使用新的 C++ 功能时，例如本课中描述的功能。

你还需要显式启用受支持的 C++20 功能。使用 g++ 或 clang++ 时，在命令行中添加 -std=c++20。MSVC 用户可以通过“项目属性”下的“C++ 语言标准”选项启用 /std:c++20。

### 概念

在第 14 课“宏和模板简介”中，你学习了使用模板进行泛型编程的基础知识。你了解到模板类可以支持不同类型的属性，模板函数可以根据实例化使用不同类型的参数，如下所示：

```cpp
template <typename T>
double DivideNums(T dividend, T divisor)
{
    return (dividend / divisor);
}
```

模板实例化的工作原理如下：

```cpp
double pi = DivideNums(22.0, 7.0); // for float, float
```

很明显，DivideNums() 返回两个数相除的结果。假设你尝试为两个 string 类型的元素实例化此模板函数：

```cpp
std::string str1, str2;
double crazyCompileTimeError = DivideNums(str1, str2);
```

你最终会得到一个编译器错误，指出 string 类型不支持运算符 /。然而，你理想情况下需要的是编译器从一开始就拒绝编译，并指示函数 DivideNums() 只能用于数值类型。也就是说，你希望将 DivideNums() 的模板实例化限制为数值类型，最好是浮点类型，并希望编译器为你验证这一点。C++20 引入了概念，可帮助你做到这一点。

你使用概念来定义约束，以管理模板类或函数可以实例化的类型。编译器会为你验证概念并强制执行它们。此外，标准库提供了基本概念，例如 std::floating_point，可帮助你在此特定情况下约束模板实例化：

```cpp
template <std::floating_point T> // concept constraining T
double DivideNums(T dividend, T divisor)
{
    return (dividend / divisor);
}
```

如果你现在对非数值类型（例如 std::string）使用函数 DivideNums()，编译器甚至不会在类 std::string 中开始查找运算符 /。它会提供一个更简单的错误消息，从一开始就告诉你 DivideNums() 定义的概念未满足。尽管此功能起初可能看起来微不足道，但概念代表了巨大的改进，因为它们使模板类的使用变得简单且安全。

### 提示

要使用 C++20 概念，请包含此头文件：

```cpp
#include<concepts>
```

### 使用标准库提供的概念

清单 29.1 展示了一个完整的程序，使用概念 std::floating_point 将 DivideNums 中使用的参数约束为浮点类型（即 float 和 double）。

### 输入

### 清单 29.1 使用简单概念将模板函数的参数类型约束为浮点数

```cpp
0: #include<concepts>
1: #include<iostream>
2: using namespace std;
3:
4: template <std::floating_point T> // enforce floating point
5: double DivideNums(T dividend, T divisor)
6: {
7: return (dividend / divisor);
8: }
9:
10: int main()
11: {
12: cout << "Pi = " << DivideNums(22.0, 7.0); // OK
13: // cout << "Pi = " << DivideNums(22, 7); // err: not floating pt
14:
15: return 0;
16: }
```

### 输出

Pi = 3.14286

### 分析

清单 29.1 显示了在第 4 行中使用的概念 std::floating_point。它将 T 约束为浮点类型。DivideNums() 的模板实例化将由编译器针对浮点类型进行验证。如果取消第 13 行的注释，你将遇到编译失败，正如预期的那样，因为该行使用非浮点数参数调用 DivideNums()。

表 29.1 描述了标准库提供的一些常用概念。

| 概念 | 描述 |
| :--- | :--- |
| integral | 验证整数类型。示例包括 int、long 以及 int 和 long 的无符号和有符号变体。 |
| signed integral | 验证有符号整数类型。示例包括 int、long 和 long long。 |
| unsigned integral | 验证无符号整数类型。示例包括 unsigned int 和 unsigned long。 |
| floating point | 验证浮点类型。示例包括 float 和 double。 |
| same as | 验证一个类型是否与另一个类型相同 |
| derived from | 验证一个类型是否派生自另一个类型 |
| convertible to | 验证一个类型是否可以转换为另一个类型 |

### 使用关键字 requires 定义自定义概念

清单 29.1 中模板函数 divideNums() 的一个缺点是，它期望被除数和除数都是相同的浮点类型 T。也就是说，你无法用它来计算 22.0 除以 7 或 22 除以 7.0，尽管这两种操作肯定都是可行的。你可以通过定义一个结合 floating_point 和 integral 类型的概念来解决这个问题：

```cpp
template <typename T>
concept AnyNumericType = floating_point<T> || integral<T>;
```





此外，为了确保被除数和除数可以是不同的类型，你可以在定义模板函数时使用关键字 requires：

```
template <typename T1, typename T2>
requires AnyNumericType<T1> && AnyNumericType<T2>
double DivideAnyNumericType(T1 dividend, T2 divisor)
{
    return (dividend / divisor);
}
```

清单 29.2 将这些想法整合到一个示例中，展示如何使用概念来约束函数的一个或另一个或两个参数。它还使用可变参数模板函数在屏幕上显示内容。

## 清单 29.2 组合多个概念，为不同参数使用不同约束

### 输入

```
0: #include<concepts>
1: #include<iostream>
2: using namespace std;
3:
4: template <typename T>
5: concept AnyNumericType = floating_point<T> || integral<T>;
6:
7: template <integral T>
8: double DivideOnlyInts(T dividend, T divisor)
9: {
10:   return (dividend / divisor);
11: }
12:
13: template <typename T1, typename T2>
14: requires AnyNumericType<T1> && AnyNumericType<T2>
15: double DivideAnyNumType(T1 dividend, T2 divisor)
16: {
17:   return (dividend / divisor);
18: }
19:
20: template <typename T1, typename T2>
21: requires same_as<T1, T2>
22: double DivideIdenticalTypes(T1 dividend, T2 divisor)
23: {
24:   return (dividend / divisor);
25: }
26:
27: void DisplayNums() { cout << endl; }
28:
29: template <typename T, typename... Types>
30: void DisplayNums(T num1, Types... numN)
31: {
32:     cout << num1 << ' ';
33:     DisplayNums(numN ...);
34: }
35:
36: int main()
37: {
38:     double q1 = DivideOnlyInts(22, 7); // OK
39:     // double q2 = DivideOnlyInts(22.0, 7); // error: 22.0 isn't integer
40:
41:     double q3 = DivideAnyNumType(22.0, 7); // OK
42:     double q4 = DivideAnyNumType(22.0, 7.0); // OK
43:     double q5 = DivideAnyNumType(22.0, '7'); // OK: type char is numeric
44:     // double q6 = DivideAnyNumType("22.0", 7); // error: char* isn't type
45:
46:     double q7 = DivideIdenticalTypes(22.0, 7.0); // OK
47:     double q8 = DivideIdenticalTypes(22.0, 7.0); // OK
48:     // double q9 = DivideIdenticalTypes(22.0, 7); // error: unidentical types
49:
50:     DisplayNums("q1 =", q1, "q3 =", q3, "q4 =", q4);
51:     DisplayNums("q5 =", q5, "q7 =", q7, "q8 =", q8);
52:
53:     return 0;
54: }
```

### 输出

q1 = 3 q3 = 3.14286 q4 = 3.14286
q5 = 0.4 q7 = 3.14286 q8 = 3.14286

### 分析

本示例摒弃了清单 29.1 中的约束，即除两个数的函数的两个参数必须是相同类型。它在第 4 行和第 5 行定义了一个新概念 AnyNumericType，允许满足该概念的参数类型为整型或浮点型。随后，该概念在第 13 行至第 18 行定义的模板函数 DivideAnyNumType() 中使用，该函数接受不同类型的被除数和除数，只要它们是满足概念 AnyNumericType 的数值类型即可。

此外，本示例在第 20 行至第 25 行定义的函数 DivideIdenticalTypes() 中演示了概念 std::same_as。被注释的第 48 行演示了如何使用 std::same_as 强制两个参数使用相同类型，如果其中一个是浮点型而另一个是整型，则会产生编译错误。

### 提示

请注意函数 `DisplayNums()` 中可变参数模板的用法，该函数在第 27 行至第 34 行定义，在第 50 行和第 51 行使用。此函数用于显示字符串字面量和 double 类型。

编译器将省略号 (...) 识别为展开 `DisplayNums()` 并生成编译时递归版本的指令，该版本将所有参数打印到屏幕上。

## 将概念与类和对象一起使用

迄今为止，你在本课中已将概念与模板函数一起使用，以学习概念的基础知识。将概念与类一起使用也大致相同。你将模板与类一起使用，以泛型方式编程类所包含的成员属性的性质以及类中所包含的方法的行为。你可以使用概念来验证和约束这些模板类可实例化的类型，如清单 29.3 所示。

## 清单 29.3 使用概念来约束和验证与类一起使用的模板参数

### 输入

```
0: #include<concepts>
1: using namespace std;
2:
3: template <typename T>
4: concept AnyNumericType = floating_point<T> || integral<T>;
5:
6: template<AnyNumericType T1, AnyNumericType T2>
7: class Person
8: {
9: public:
10:    T1 age;
11:   T2 yearsEmployed;
12:
13:   Person(T1 num1, T2 num2) : age(num1), yearsEmployed(num2) {}
14: };
15:
16: int main()
17: {
18:   Person<int, double> p1(21, 3.4); // OK
19:   Person<double, float> p2(32.6, 3.4f); // OK
20:
21:   // Person<string, double> p3("lara", 3.4); // error: "lara" isn't numeric
22:
23:   return 0;
24: }
```

### 输出

此代码片段不产生任何输出。

### 分析

第 6 行演示了使用如今已熟悉的概念 AnyNumericType<>（最初在清单 29.2 中使用）来约束类 Person<> 可实例化的类型。基本上，你正在确保编译器验证 Person<> 仅针对数值类型实例化，因为你不希望属性 age 或 yearsEmployed 包含其他任何内容。在没有概念 AnyNumericType<> 所施加的约束的情况下，你甚至可以编译第 21 行，该行实例化一个 age 为 "lara" 的实例。这并非你理想中想要的结果。

因此，概念为模板类的设计者提供了一种强大的工具，以确保类按照其预期用途和功能进行实例化。

清单 29.4 演示了如何确保传递给函数的对象是与 Base 相关的类型。请回顾第 10 课“实现继承”中提到，公有派生在派生类和基类之间提供 is-a 关系。derived_from<> 验证的正是这种关系，对于私有继承以及无关类型，其求值结果为 false。

## 清单 29.4 使用概念 derived_from

### 输入

```
0: #include<concepts>
1: #include<iostream>
2: using namespace std;
3:
4: class Base {}
5: class PublicDerived : public Base {};
6: class PrivateDerived : private Base {};
7: class Unrelated {};
8:
9: template<derived_from<Base> T>
10: void ProcessBaseTypesOnly(T& input)
11: {
12:  cout << "Processing an instance of Base" << endl;
13: }
14:
15: int main()
16: {
17:   static_assert(derived_from<PublicDerived, Base> /* == true */);
18:   static_assert(derived_from<PrivateDerived, Base> == false);
19:   static_assert(derived_from<Unrelated, Base> == false);
20:
21:   PublicDerived d1;
22:   PrivateDerived d2;
23:   Unrelated u;
24:   ProcessBaseTypesOnly(d1); // OK, d1 is also type Base
25:   // ProcessBaseTypesOnly(d2); // Error: d2 isn't a Base
26:   // ProcessBaseTypesOnly(u); // Error: u is unrelated to Base
27:
28:   return 0;
29: }
```

### 输出

Processing an instance of Base

### 分析

本示例使用 `static_assert` 来演示编译器同意和不同意的内容（参见第 17 行至第 19 行）。此外，你可以在第 9 行看到概念 `derived_from<T>`，它用于约束函数 `ProcessBaseTypesOnly()` 的参数类型。由于此概念及其所施加的约束，第 24 行将通过编译，但第 25 行和第 26 行不会。

## 范围库、视图和适配器

在学习第 15 课“标准模板库简介”中的容器时，你了解到 STL 容器始终支持以下方法：

- **begin()**: 此方法返回容器的开头（即，它指向第一个元素）。
- **end()**: 此方法返回容器的末尾，即最后一个元素之后的位置。

范围是集合的抽象。任何满足上述属性的集合也是一个范围。C++20 引入了一个新库，即范围库，它使用这种抽象并在此基础上进一步发展，以视图和适配器的形式提供 STL 算法的替代方案。

### 提示




要使用 ranges 库，请包含此头文件：

```
#include<ranges>
```

ranges 库提供了诸如 ranges::range 之类的概念，你可以使用它来验证集合是否为范围。范围基于集合的已知属性进行分类，并提供可验证类型的概念。其中突出的有输入范围、输出范围、前向范围、双向范围和随机访问范围，如清单 29.5 所示。

### 输入

### 清单 29.5 使用 std::ranges 验证常用容器作为范围及范围类型

```
#include<ranges>
#include<vector>
#include<list>
#include<set>
#include<map>
#include<stack>
#include<forward_list>
using namespace std;

int main()
{
    static_assert(ranges::range<int[5]>);
    static_assert(ranges::range<vector<int>>);
    static_assert(ranges::range<list<int>>);
    static_assert(ranges::range<set<int>>);
    static_assert(ranges::range<map<int, int>>);

    static_assert(ranges::forward_range<vector<int>>);
    static_assert(ranges::random_access_range<vector<int>>);
    static_assert(ranges::bidirectional_range<vector<int>>);

    // static_assert(ranges::range<stack<int>>); // error: stack isn't
    // static_assert(ranges::bidirectional_range<forward_list<int>>);
    // static_assert(ranges::random_access_range<set<int>>); // error

    return 0;
}
```

### 输出

此代码片段不产生任何输出。

### 分析

本示例使用 `static_assert` 让编译器验证概念 `std::ranges::range`、`std::ranges::forward_range`、`std::ranges::random_access_range` 和 `std::ranges::bidirectional_range`。第 11 行至第 19 行展示了典型的 STL 容器（如 `vector`、`list`、`set` 和 `map`）满足范围的条件。在第 21 行，你可以看到 `stack` 不满足。这是因为 `stack` 容器修改了底层容器（如 `vector`）的行为，以限制在实现后进先出（LIFO）功能时的某些自由度。它不支持迭代，且不具备 `begin()` 和 `end()` 方法，因此不能成为一个范围。同样，第 22 行展示了 `forward_list` 不被接受为双向范围，第 23 行展示了 `std::set` 不允许对其中的元素进行随机访问。

现在我们已经了解了什么是范围，接下来让我们探讨视图和适配器，并将它们与范围结合使用。

## 视图和适配器

视图是同时保证常数时间拷贝、移动和赋值的范围。因此，视图是一种特殊的范围。每个视图都是范围，但并非每个范围都符合视图的条件。

在第 16 课“STL 字符串类”中，你学习了 `std::string_view` 如何在不创建副本这一昂贵任务的情况下，对字符串、子串或字符进行窥视。

C++20 视图在范围（或集合）上实现了类似的目标。你可以使用视图在范围上运行算法。此类算法称为 *适配器*。适配器返回一个由适配器执行结果所得数据组成的视图。

假设你想构建一个视图，其中包含输入集合的元素，但顺序相反。清单 29.6 演示了如何使用适配器 `std::views::reverse` 以逆序查看集合——即最后一个元素排在第一位。

### 输入

### 清单 29.6 以逆序查看集合

```
#include<ranges>
#include<vector>
#include<iostream>
using namespace std;

int main()
{
  vector<int> nums{ 1, 5, 202, -99, 42, 50 };

  // create a view using adaptor reverse
  auto viewReverse = nums | std::views::reverse;

  cout << "View of collection in reverse: ";
  // range-based for: because, a view is also a range
  for (int num : viewReverse)
      cout << num << ' ';

  cout << endl << "Original collection (unchanged): ";
  for (int num : nums)
      cout << num << ' ';

  return 0;
}
```

### 输出

集合的逆序视图：50 42 -99 202 5 1
原始集合（未更改）：1 5 202 -99 42 50

### 分析

本示例演示了如何使用适配器 `std::views::reverse` 创建名为 `viewReverse` 的视图。你先在屏幕上打印视图，然后打印原始 `vector` 容器的内容，以此证明创建视图绝不会以任何方式更改原始集合。如果你改用算法 `std::reverse()`，则会更改集合。此外，第 14 行在 `viewReverse` 上使用了基于范围的 `for` 循环，因为如前所述，视图是范围的一种特殊情况。请记住，所有视图都是范围，但有些范围不是视图。

## ranges 库提供的适配器

在清单 29.6 中，你了解了如何使用适配器 `std::views::reverse` 生成按元素插入逆序排列的集合视图。表 29.2 列出了 STL 提供的一些常用适配器。

### 表 29.2 常用适配器

| 适配器 | 描述 |
| :--- | :--- |
| `std::views::reverse` | 以逆序查看集合中的元素（即最后一个元素排在第一位） |
| `std::views::all` | 查看集合中的所有元素 |
| `std::views::filter(p)` | 仅查看满足所提供谓词 p 的元素 |
| `std::views::drop(n)` | 查看集合中的元素，忽略前 n 个元素 |
| `std::views::take(n)` | 查看集合中的前 n 个元素 |
| `std::views::transform(f)` | 查看将转换函数 f 分别应用于所提供范围中的元素后的结果 |

清单 29.7 展示了如何使用这些适配器在集合上生成不同的视图。

### 输入

### 清单 29.7 使用范围适配器在给定集合上生成视图

```
#include<ranges>
#include<vector>
#include<iostream>
using namespace std;
template<ranges::view T>
void DisplayView(T& view)
{
    for (auto element : view)
        cout << element << ' ';
    cout << endl;
}

int main()
{
    vector<int> nums{ 1, 5, 202, -99, 42, 50 };

    // Adaptor all creates a view comprising all elements
    auto viewAllElements = nums | std::views::all;
    cout << "View of all elements in the collection: ";
    DisplayView(viewAllElements);

    // Adaptor filter creates a view comprising even numbers
    auto viewOnlyEven = nums |
        std::views::filter([](auto num) {return (num % 2) == 0; });
    cout << "\nView of even numbers in collection: ";
    DisplayView(viewOnlyEven);

    // Adaptor reverse creates a view of elements in reverse order
    auto viewReverse = nums | std::views::reverse;
    cout << "\nView of collection in reverse: ";
    DisplayView(viewReverse);

    // Adaptor drop creates a view of elements without first 3
    auto viewSkip3 = nums | std::views::drop(3);
    cout << "\nView of collection ignoring first 3 elements: ";
    DisplayView(viewSkip3);

    // Adaptor take creates a view comprising first 3 elements
    auto viewFirst3 = nums | std::views::take(3);
    cout << "\nView of first 3 elements: ";
    DisplayView(viewFirst3);

    // Adaptor transform creates a view comprising -1, 0 or 1
    auto viewTransform = nums |
        std::views::transform([](auto num) {return (num % 2); });
    cout << "\nTransformed view: ";
    DisplayView(viewTransform);

    return 0;
}
```

### 输出

```
View of all elements in the collection: 1 5 202 -99 42 50
View of even numbers in collection: 202 42 50
View of collection in reverse: 50 42 -99 202 5 1
View of collection ignoring first 3 elements: -99 42 50
View of first 3 elements: 1 5 202
Transformed view: 1 1 0 -1 0 0
```

### 分析

本示例中的代码相当自解释。它以一个名为 nums 的简单集合开始，形式为 vector<int>，并初始化为包含一些示例数字。然后你通过使用 all、filter、reverse、drop、take 和 transform 适配器，为该集合创建不同的视图。

在本示例中，请注意函数 displayView() 的编程方式。通过使用概念 ranges::view，你告诉编译器此函数只能用于参数为视图的情况。如果你将一个范围（如 vector nums）传递给此函数，编译器会报错。

### 提示

> C++20 视图具有延迟初始化特性。定义视图的性能开销可忽略不计，且不受其预期操作范围大小的影响。延迟初始化意味着执行开销在视图首次使用时才产生。此外，可以通过使用管道符号（|）将多个适配器相互组合（或链接）来创建复合视图。这些特性使得视图和适配器优于 STL 算法。

### 组合多个适配器

假设你需要反转元素并识别其中的偶数。当你组合 reverse 和 filter 适配器时，生成这样的视图是一个一步过程，如下所示：

```
auto lambdaIsEven = [] (auto num) { return ((num % 2) == 0); };
auto viewEvenInRev = nums | views::reverse | views::filter(lambdaIsEven);
```

如果你现在打算将视图进一步限制为仅两个元素，则需要将适配器 take 添加到你的链中：

```
auto viewEvenInReverseTopTwo = nums | views::reverse
| views::filter(lambdaIsEven) | views::take(2);
```

清单 29.8 演示了这些适配器的用法。




## 列表 29.8 使用管道符号 (|) 组合适配器

### 输入

```
0: #include <ranges>
1: #include <vector>
2: #include <iostream>
3: using namespace std;
4:
5: // concept ranges::view limits parameter type to view
6: template<ranges::view T>
7: void DisplayView(T& view)
8: {
9:     for (auto element : view)
10:       cout << element << ' ';
11:
12:     cout << endl;
13: }
14:
15: int main()
16: {
17:     vector<int> nums{ 1, 5, 202, -99, 42, 50 };
18:     auto viewAllElements = nums | std::views::all;
19:     cout << "View of all elements in the collection: ";
20:     DisplayView(viewAllElements);
21:
22:     auto lambdaIsEven = [](auto num) { return (num % 2) == 0; };
23:     auto viewEvenInRev = nums | views::reverse | views::filter(lambdaIsEven);
24:     cout << "View even numbers in reverse: ";
25:     DisplayView(viewEvenInRev);
26:
27:     auto viewEvenInReverseTopTwo = nums | views::reverse
28:         | views::filter(lambdaIsEven) | views::take(2);
29:     cout << "View first two even numbers in reverse: ";
30:     DisplayView(viewEvenInReverseTopTwo);
31:
32:     return 0;
33: }
```

### 输出

View of all elements in the collection: 1 5 202 -99 42 50
View even numbers in reverse: 50 42 202
View first two even numbers in reverse: 50 42

## 分析

第 18、23 和 27 行演示了如何组合适配器以获得所需的视图。使用适配器是 C++ 中一种新的编程方式，起初可能会觉得陌生。然而，你会逐渐体会到，你可以快速使用适配器来实现使用算法时需要多个步骤才能完成的相同逻辑。使用算法需要更多代码行，而且可能也会慢一些。视图和适配器使 C++ 代码更加直观，并且可以节省大量代码行和处理步骤！！

## 总结

本课让你了解 C++20 引入的重大变化，包括概念（concepts）、范围（ranges）、视图（views）和适配器（adapters）。编写优秀的 C++ 程序并不需要这些新特性，但它们代表了语言的重大现代化。在未来几年中，你将看到越来越多的 C++ 代码采用这些变化，而现在你已准备好理解此类代码并进一步提升技能。不要止步于本书中的示例；在线探索范围库以进一步提升技能。

## 问答

Q. 我无法编译本课中的示例。我哪里做错了？

A. 截至撰写本文时，并非每个编译器都能一致且完整地支持 C++20 特性。此代码已使用 g++ 12.0 版和 MSVC 16.10 版成功测试。你必须在编译器中专门启用 C++20 语言特性，如前文本课中所述。

Q. 为什么要使用概念，而可以不使用概念来使用 DisplayView()（如列表 27.8 所示）？

A. 你可以编程让 DisplayView() 接受 auto 参数，而无需使用概念来限制参数类型，如下所示：

```
void DisplayView(auto view)
```

如果使用此参数，列表 29.8 中的代码将能够编译。你甚至可以节省一行代码。使用概念是可选的。然而，当出现问题，并且 DisplayView() 用于不一定是视图的类型时，编译器可能会传递复杂的错误消息。概念帮助模板类或函数的设计者在指定约束内强制使用该类或函数。未能满足这些定义的约束（即概念）将导致更简单的编译器错误消息，从而加快修正过程。

## 工作坊

工作坊提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你有机会使用所学知识。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保你理解答案后再继续下一课。

## 测验

- 1. 要使用概念来帮助验证类型为整型，应包含哪个头文件？
- 2. 所有视图都是范围吗，所有范围也都是视图吗？
- 3. 作用于集合以创建视图的逻辑（算法）称为什么？

## 练习

- 1. BUG BUSTERS：如果将列表 29.8 中的第 20 行替换为以下代码，则无法编译：

  DisplayView(nums);

  为什么会这样？

- 2. 你需要对 `DisplayView()` 的声明做出哪些更改，才能使列表 29.8 中的代码（结合练习 1 所示的更改）能够编译？

- 3. 组合一个视图，该视图由从集合末尾取出的三个元素的平方组成。

## 第 30 课 C++20 线程

编写高性能应用程序的能力是 C++ 常被优于其他编程语言选择的原因之一。是时候学习 C++ 的最新进展如何帮助你为高性能计算编程多线程应用程序了。

在本课中，你将学习

- 线程和多线程的基础知识
- C++20 多线程支持改进

### 多线程

多线程应用程序利用处理器能力并发执行某些任务。线程并行运行，使操作系统能够利用多个核心。虽然详细讨论线程和多线程超出了本书的范围，但我将介绍此主题，并为你向高性能计算迈进提供开端。

### 什么是线程？

应用程序代码始终在线程中运行。线程是一种同步执行实体，其中指令一条接一条地执行。main() 内部的代码被视为执行应用程序的主线程。在此主线程中，你可以创建可以并行运行的新线程。由主线程以外的一个或多个并行运行的线程组成的应用程序称为多线程应用程序。

操作系统规定如何创建线程。你通过调用操作系统提供的应用程序编程接口（API）来创建线程。不同的操作系统支持不同的多线程 API，并且已有许多尝试开发支持可移植线程创建和同步的封装库。C++20 标准化了线程的创建和简单同步。因此，你可以使用与平台无关的 C++ 代码来创建多线程应用程序。

### 为什么要编程多线程应用程序？

多线程在需要并行执行某些活动的场景中很有用。想象一下，你是某一时刻使用热门购物门户的 100,000 用户之一。当然，Web 服务器不能让成千上万的用户等待。Web 服务器创建多个线程来同时为多个用户提供服务。如果 Web 服务器运行在多核处理器或多处理器云上，多线程架构可以充分利用可用基础设施并提供最佳用户体验。

多线程的另一个常见示例是，除了与用户交互（例如通过进度条）之外还要执行一些工作的应用程序。此类应用程序通常分为用户界面线程（显示和更新用户界面并接受用户输入）和工作线程（在后台执行工作）。磁盘碎片整理工具就是此类应用程序之一。按下开始按钮后，将创建一个工作线程，开始扫描和碎片整理活动。同时，用户界面线程显示进度，并为你提供取消碎片整理的选项。请注意，为了让用户界面线程显示进度，执行碎片整理的工作线程需要定期通信正在发生的事情。同样，为了在你取消时让工作线程停止工作，用户界面线程需要传递停止消息。

### 注意

> 多线程应用程序通常需要线程相互“交谈”，以便应用程序能够作为一个整体运行。顺序也很重要。在前面的示例中，你希望用户界面线程在碎片整理工作线程结束后结束——而不是在此之前。在这种情况下，一个线程需要等待另一个线程。
>
> 使线程相互等待的行为称为线程同步。

### 使用 C++20 线程库

C++20 通过辅助类 std::jthread 简化了多线程应用程序的编程。

### 提示

> 要使用多线程功能，请包含此头文件：
>
> ```
> #include <thread>
> ```

列表 30.1 显示了一个由主线程和工作线程组成的简单应用程序。它以一秒间隔在屏幕上显示一行。

### 注意

> 截至撰写本文时，流行编译器并不一致支持本课中解释的 C++20 特性。尝试本课中提供的代码示例时，请务必使用你喜欢的编译器的最新版本。不要让编译器错误让你沮丧。利用本课来理解这些特性，以便在编译器更好地支持它们时立即使用它们。





## 提示

请记得显式启用受支持的 C++20 特性。使用 g++ 或 clang++ 时，在命令行中添加 -std=c++20。MSVC 用户可以通过“项目属性”下的“C++ 语言标准”选项启用 /std:c++20。

## 输入

## 清单 30.1 使用 std::jthread 的简单多线程应用程序

```
#include <thread>
#include <stop_token>
#include <iostream>
using namespace std;

void ThreadFunction(std::stop_token stopSoon)
{
    while (true)
    {
        cout << "Worker thread: Hello!\n";
        std::this_thread::sleep_for(1s);
        if (stopSoon.stop_requested())
        {
            cout << "Worker thread: asked to end, bye\n";
            break;
        }
    }
}

int main()
{
    cout << "Main thread: Starting a worker thread\n";
    // Construct a thread object (it starts execution too)
    jthread thSayHello(ThreadFunction);
    // pause the main thread for 5 seconds
    this_thread::sleep_for(5s);
    cout << "Main thread: Sending a stop request to worker\n";
    // send a stop "request" to child thread (not a kill)
    thSayHello.request_stop();
    if (thSayHello.joinable())
    {
        cout << "Main thread: Waiting on worker to end\n";
        thSayHello.join(); // waiting on thread to end
        cout << "Main thread: wait has ended. Exiting now\n";
    }

    return 0;
}
```

## 输出

Main thread: Starting a worker thread
Worker thread: Hello!
Worker thread: Hello!
Worker thread: Hello!
Worker thread: Hello!
Worker thread: Hello!
Main thread: Sending a stop request to worker
Main thread: Waiting on worker to end
Worker thread: asked to end, bye
Main thread: wait has ended. Exiting now

## 分析

本示例中的程序包含两部分：main() 和 ThreadFunction()。main() 执行应用程序的主线程。它实例化一个工作线程，并行执行 ThreadFunction()。ThreadFunction() 定义在第 5 至 18 行，除了每秒在屏幕上输出 worker thread: Hello! 之外什么也不做。它被编程为一直这样做，直到收到停止信号，形式为 std::stop_token stop_requested()。主线程在第 25 行触发工作线程的执行，其中 ThreadFunction 作为参数传递给线程的构造函数。

在第 32 行，主线程发送请求工作线程结束的信号。如果 ThreadFunction() 选择在第 12 行不处理停止令牌，则该请求被忽略。如果 joinable() 方法是从同一线程对象调用的，则返回 false。它有助于确保线程不会对自身使用 join()。出于演示目的，主线程在第 34 行对工作线程对象查询 joinable() 方法，尽管在本简单程序中 joinable() 肯定会返回 true。让 main() 等待工作线程的实际操作在第 37 行执行，使用 join()。

显然，这是一个非常简单的应用程序，演示了实例化线程并等待它的基础知识。实际应用程序包括在线程之间共享数据，因此伴随着确保数据完整性的额外挑战。

## 线程如何交换数据？

线程可以共享变量。线程可以访问全局放置的数据。可以创建一个带有指向共享对象（`struct` 或 `class`）的指针的线程，该对象中包含数据，如图 30.1 所示。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_731_0.png)

图 30.1 工作线程和用户界面线程共享数据。

不同线程可以通过访问或写入存储在所有线程都可访问的内存位置（因此是共享的）的数据来进行通信。在之前提到的磁盘碎片整理器示例中，工作线程知道进度，而用户界面线程需要被告知进度，工作线程可以不断将进度（以百分比表示）存储为整数，供用户界面线程用于显示进度。

不过，这是一个简单的情况：一个线程创建信息，另一个线程消费它。如果多个线程向同一位置写入和读取，会发生什么？有些线程可能会开始读取数据，而其他线程尚未完成写入。所涉及数据的完整性将受到破坏。这就是为什么我们需要线程同步。

## 使用互斥量和信号量同步线程

线程是操作系统级实体，用于同步它们的对象也由操作系统提供。大多数操作系统都提供信号量和互斥量来执行线程同步活动。

您使用互斥量（即互斥同步对象）来确保一次只有一个线程可以访问一段代码。换句话说，互斥量用于括起一段代码，其中一个线程必须等待当前正在执行该代码的另一个线程完成并释放互斥量。下一个线程获取互斥量，完成其工作，然后释放它。

C++ 在类 `std::mutex` 中为您提供互斥量的实现，该类可通过头文件 `<mutex>` 使用。

通过使用 _信号量_，您可以控制执行一段代码的线程数量。一次只允许一个线程访问的信号量也称为 _二进制信号量_。

## C++20 协程

C++20 引入协程作为一种替代方案，有助于实现高效的线程同步。协程是可以暂停的函数；也就是说，它们的执行可以被挂起并在合适的时候重新启动。使它们区别于常规函数的另一点是，它们不使用堆栈。当被挂起时，协程在堆栈外（例如，堆或自由存储区）存储可靠恢复所需的状态。

## 摘要

多线程并非在每个场景中都是必需的，使用它的决定必须谨慎做出，同时将应用程序的目标放在视角中。编程多线程应用程序需要耐心和彻底性。本课让您熟悉与多线程相关的关键术语，以便您可以在在线资源的帮助下，通过实践继续学习。

## 问答

**Q. 我对我的应用程序的性能非常满意。我还应该实现多线程功能吗？**

**A. 完全不需要。** 多线程并非每个应用程序都需要。只有需要并发执行任务或并行服务许多用户的应用程序才需要多线程。

## 研习

研习包含练习，帮助您巩固对所学内容的理解。在查看附录 E 中的答案之前，请尝试完成练习。

## 练习

- 1. 如果主线程没有使用 `join()`，清单 30.1 中的工作线程会发生什么？

## 第 31 课。C++20 模块和 C++23

您现在已熟悉 C++ 编程。您已学习现代化语言的最近新增内容：lambda 表达式、自动类型推导、范围、视图和适配器，仅举几例。我们现在将讨论模块，该功能已在 C++20 标准中引入，但在撰写本文时，尚未被流行编译器一致支持。在结束本课之前，我们还将简要讨论 C++23 预计带来的修订内容。

在本课中，您将学习

- 即将取代头文件的 C++20 模块
- C++23 中预期的新功能
- 超越本书提升您的 C++ 技能

## 模块

模块是对最原始但又非常成熟的 C++ 功能之一：头文件的改进。到目前为止，您无疑熟悉诸如

```
#include<header>
```

的语法。

例如：

```
#include<iostream>
```

## #include<header> 的问题

#include<header> 是从 C 继承的遗留指令。该指令由预处理器执行，并在声明包含的代码点插入 <header> 的全部内容。当包含多个头文件时，预处理器会按插入顺序逐行插入文本内容。头文件通常包含其他头文件，预处理器只是增加了编译器的负担。这种作为编译前置的简单包含逻辑会带来一系列问题：

- 它不智能，多个头文件中常见的工件会被重复包含。
- 它会导致代码膨胀，因为与正在编译的程序无关的代码也会被包含并由编译器评估。
- 它会显著减慢编译时间，并增加因重复工件定义导致错误的概率。
- 包含顺序很重要，因为其他预处理器指令（如带有 #ifdef 和 #ifndef 的 #define MACRO）会影响要编译的代码。

## C++20 模块





模块是代码的隔离部分，每个模块都有一个唯一的名称。模块可以导出函数、变量和类。需要 _导入_ 它们，以便消费导出的工件。使用模块创建的 "Hello World!" 程序的变体在 清单 31.1 中演示。

### 注意

撰写本文时，主流编译器对 C++20 模块的支持尚不完整，且常存在缺陷。

标准头文件（如 `<iostream>`）的模块化尚未标准化。该标准化工作预计将在 C++23 中完成。

因此，如果 清单 31.1 在您喜欢的环境中无法编译，请不要惊讶。目前，您只需了解相关主题，无需担心实现细节。

### 输入

### 清单 31.1 使用模块的简单 "Hello World!" 程序（编译器兼容性仅限于 MSVC）

```
0: import std.core; // module containing core utilities like cout
1:
2: int main()
3: {
4:     std::cout << "Hello World!" << std::endl;
5:     return 0;
6: }
```

### 输出

Hello World!

### 分析

此程序的特别之处在于它使用了模块，而模块是 C++ 中最新引入的特性之一。请注意，此示例不包含头文件 `<iostream>`。关键字 `import` 指示编译器包含模块 `std.core`。在 MSVC 的当前实现中，模块 `std.core` 提供所有核心函数，包括 `<iostream>` 提供的函数。

## 编程模块

模块包含两个关键部分：

- 模块接口单元：这是模块声明对模块外部可见的工件（即从模块导出的工件）的文件。其特征是声明

```
export module ModuleName;
```

例如，名为 MyFirstModule 的模块在文件 MyFirstModule.ixx 中的声明如下：

```
// file MyFirstModule.ixx (extension ixx for MSVC)
export module MyFirstModule;
```

模块选择向其消费者暴露的函数和变量在模块接口单元中使用关键字 `export` 声明：

```
export int AddIntegers(int a, int b);
void FuncNotVisibleOutsideModule(); // not exported
```

未从模块导出的函数、类和变量在模块内部仍然可见且可用，但在模块外部不可用。

### 提示

头文件不能在模块单元中包含。您可以改为导入它们（不要忘记分号！）：

```
import <header>;
```

- 模块实现单元：它定义（即实现）在模块接口单元中声明的函数和工件：

```
// file MyFirstModule.cpp
module MyFirstModule;
```

```
int AddIntegers(int a, int b)
{
    return (a + b);
}
```

### 提示

头文件可以在全局模块片段中包含。当模块接口单元以

```
export module; // no module name supplied
```

开头时，随后的代码被视为全局模块片段的一部分：

```cpp
// file MyFirstModule.ixx
export module;
#include <header> // in global module fragment
export module MyFirstModule;
export int AddIntegers(int a, int b); // in module MyFirstMod
```

您使用全局模块片段来包含可能需要的头文件。

## 消费模块

创建模块 `MyFirstModule` 后，您希望使用它暴露的函数。您需要在需要使用模块的位置导入该模块：

```cpp
// main.cpp
import MyFirstModule;
int main()
{
    int sum = AddIntegers(500, 50); // exported by MyFirstModule
    // FuncNotVisibleOutsideModule(); // error: not exported, hence unavailable
    return 0;
}
```

### 提示

展示多文件模块并演示模块定义、导出和导入的示例可在 清单 31.1 以及您可下载的代码文件中找到。

## 为什么 `import Module` 优于预处理器 `#include<header>`

导入模块比使用预处理器包含头文件更高效，原因有以下几点：

- 模块是单独编译的，而头文件则由预处理器作为文本插入到包含头文件位置的 .CPP 文件内容中。
- 模块之间没有依赖关系；因此，模块导入的顺序无关紧要。（相比之下，在许多情况下，头文件包含的顺序很重要。）
- 只有模块导出的工件在模块外部才相关，其他工件则不相关。这有助于加快编译速度。

## C++23 预期特性

C++ 的一大优点在于标准委员会活跃且不断改进语言。在 C++20 引入的激进修订基础上，标准的下一波改进预计将在 C++23 中完成对这些特性的支持。

> **注意**
> 
> 本节讨论的特性可能会进入 C++ 标准，但目前尚未成为标准的一部分。C++23 未必一定支持此处介绍的每个特性。

预计将进入 C++ 2023 修订版的关键特性包括：

- **模块化标准库：** 学习模块时，您可能注意到与导入 `<std.core>` 相关的免责声明。虽然已引入标准库的模块化版本，但编译器尚未有关于模块名称及其需要支持或导出内容的明确指导。预计 C++23 将对标准库模块化提供清晰说明，随后的更改将在编译器和平台之间保持一致。

- **协程库支持：** C++20 引入的协程有助于线程同步。然而，缺乏库支持将阻碍其采用。预计这一障碍将在 C++23 中消除。

C++23 预计将完成 C++20 引入的特性，例如完整的范围支持及相关算法（包括来自 `<numeric>` 的算法）。C++23 还预计将添加对网络应用程序的支持。可能会添加对执行器的支持，执行器预计将管理代码（函数、方法等）的执行，包括调度和处理器详细信息。

## 学习 C++ 之旅未完待续！

在本系列课程中，您在学习 C++ 方面取得了巨大进步。继续学习的最佳方式就是编写代码，多写代码！C++ 是一门复杂的语言。您编程越多，就越能了解幕后的工作原理。请访问附录 C，“编写出色的 C++ 代码”，了解有助于您编写优秀、可维护 C++ 代码的最佳实践。请访问在线资源，积极参与开发者社区！

## 在线文档

鼓励您使用在线资源和文档了解更多关于 STL 容器签名、其方法、算法、范围、视图和适配器的信息。一个提供结构化资源的热门网站是 www.cppreference.com。

## 寻求指导与帮助的社区

为了充分利用围绕 C++ 的丰富而充满活力的在线社区，请考虑以下建议：

- 注册 Stack Overflow（www.stackoverflow.com）和 CodeGuru（www.codeguru.com）等网站，当您有技术疑问时，可以从这些社区获得解答。
- 参与开源 C++ 项目并为 GitHub 做出贡献。
- 与其他经验丰富的程序员一起编程。
- 保持好奇心，学习并分享。

## 总结

本节结课邀请您自行继续学习更多 C++ 内容。您现在已熟悉该语言的基础和高级概念。您知道，优秀的代码不仅仅需要采用最新的语言特性。您已了解，通常无需重复造轮子，而是可以使用标准库算法和特性。您已准备好进入 C++ 专业编程的世界，我们祝您一切顺利！

## 问答

问：我无法编译模块。我需要更改什么？

答：撰写本文时，C++20 模块的实现因编译器而异。您需要查阅编译器文档。例如，使用 Visual Studio 时，您需要确保已安装 C++ 模块的可选组件，确保项目配置为 C++20（/std:c++20），并确保已启用实验模式（/experimental:module）。

问：如果编译器支持尚未完整，为什么本书要介绍模块？

答：C++20 引入的模块将长期存在。编译器需要一段时间来采用最新标准并支持新特性。为谨慎起见，确保稳定版本不会中断，新特性是通过开关引入的，例如 g++ 和 clang++ 中的 -std=c++20，或 MSVC 中的 /std:c++20，这些开关必须显式启用。

## 研习

研习包含练习，帮助您巩固对所学内容的理解。在查看附录 E 中的答案之前，请尝试完成这些练习。





## Exercise

### 1. BUG BUSTERS：以下代码中的错误是什么？

```
// module interface file Calculations.ixx
export module Calculations;
import AddNums(int a, int b)
{
    return (a + b);
}
// main.cpp
import Calculations;
int main()
{
    int sum = AddNums(3, 4);
    return 0;
}
```

# Part VI: 附录

## Appendix A. 使用数字：二进制和十六进制

理解二进制和十六进制数系统的工作原理对于在 C++ 中编写更好的应用程序并非至关重要，但它能帮助你更好地了解底层发生了什么。

### 十进制数系统

我们日常使用的数字范围是 0 到 9。这组数字称为 _十进制数系统_。由于该系统由 10 个唯一数字组成，因此它是一个基数为 10 的系统。

因此，由于基数为 10，每个数字的从零开始的位置表示该数字被乘以的 10 的幂。例如，在数字 957 中，7 的从零开始的位置是 0，5 是 1，9 是 2。这些位置索引成为基数 10 的幂，如下例所示：

```
957 = 9 x 10^2 + 5 x 10^1 + 7 x 10^0 = 9 x 100 + 5 x 10 + 7
```

请记住，任何数的 0 次幂都是 1（因此，10^0 与 1000^0 相同，因为两者都等于 1）。

> 在十进制系统中，10 的幂很重要。数字中的各位数分别乘以 10、100、1000 等等，以确定数字的大小。

### 二进制数系统

基数为 2 的系统称为 _二进制系统_。二进制数系统只允许两种状态，由数字 0 和 1 表示。这些数字在 C++ 中通常求值为 `false` 和 `true`（true 为非零）。

就像十进制系统中的数字求值为基数 10 的幂一样，二进制中的数字求值为其基数 2 的幂：

```
101 (binary) = 1 x 2^2 + 0 x 2^1 + 1 x 2^0 = 4 + 0 + 1 = 5 (decimal)
```

因此，二进制 101 的十进制等效值是 5。

### 注

二进制数中的各位数乘以 2 的幂——例如 4、8、16、32 等等——以确定数字的大小。幂由问题中数字的从零开始的位置决定。

为了更好地理解二进制数系统，请查看表 A.1，其中列出了各种 2 的幂。

### 表 A.1 2 的幂

| 幂 | 值 | 二进制表示 |
|---|---|---|
| 0 | 2⁰ = 1 | 1 |
| 1 | 2¹ = 2 | 10 |
| 2 | 2² = 4 | 100 |
| 3 | 2³ = 8 | 1000 |
| 4 | 2⁴ = 16 | 10,000 |
| 5 | 2⁵ = 32 | 100,000 |
| 6 | 2⁶ = 64 | 1,000,000 |
| 7 | 2⁷ = 128 | 10,000,000 |

### 为什么计算机使用二进制？

二进制系统的广泛使用时间相对较短。其使用得益于电子学和计算机的发展。电子学和电子元件的演变产生了一种系统，该系统检测元件的状态为开启（ON，即存在显著电位差或电压）或关闭（OFF，即无或低电位差）。

这些开启和关闭状态被方便地解释为 1 和 0，完全代表了二进制数集，并使其成为执行算术计算的首选方法。逻辑运算，如 NOT、AND、OR 和 XOR（如第 5 课“使用表达式、语句和运算符”中所述，见表 5.2 至 5.5），得到了电子门发展的轻松支持，从而使二进制系统被全心全意地采用，因为条件处理变得容易。

### 什么是位和字节？

位是计算系统中的基本单位，包含一个二进制状态。因此，如果位包含状态 1，则称为“置位”；如果包含状态 0，则称为“复位”。一组位称为字节。字节中的位数在理论上不是固定的，是一个依赖于硬件的数字。但是，大多数计算系统假设一个字节有 8 位——原因很简单方便，即 8 是 2 的幂。假设一个字节有 8 位还允许传输多达 2^8 个不同的值，从而允许 255 个不同的值。这些 255 个不同的值足以显示或处理 ASCII 字符集中的所有字符——甚至更多。

### 多少字节构成一个千字节？

1024 字节（2^10 字节）构成一个千字节。同样，1024 千字节构成一个兆字节。1024 兆字节构成一个吉字节。1024 吉字节构成一个太字节。

### 十六进制数系统

十六进制数系统的基数为 16。十六进制系统中的数字可以是 0 到 9 以及 A 到 F。例如，十进制中的 10 等同于十六进制中的 A，十进制中的 15 等同于十六进制中的 F。表 A.2 显示了十六进制数字如何转换为十进制。

### 表 A.2 十进制和十六进制等效值

| 十进制 | 十六进制 | 十进制（续） | 十六进制（续） |
|---|---|---|---|
| 0 | 0 | 8 | 8 |
| 1 | 1 | 9 | 9 |
| 2 | 2 | 10 | A |
| 3 | 3 | 11 | B |
| 4 | 4 | 12 | C |
| 5 | 5 | 13 | D |
| 6 | 6 | 14 | E |
| 7 | 7 | 15 | F |

就像十进制系统中的数字求值为基数 10 的幂，二进制中的数字求值为其基数 2 的幂一样，十六进制中的数字求值为基数 16 的幂。考虑以下示例：

```
0x31F = 3 x 16^2 + 1 x 16^1 + F x 16^0 = 3 x 256 + 16 + 15 (in decimal) = 799
```

> 注
> 按照惯例，十六进制数带有前缀 0x。

### 为什么需要十六进制？

计算机使用二进制数系统，计算机中每个内存单元的状态是 0 或 1。但是，如果人类使用 0 和 1 与计算机或编程特定信息进行交互，我们将需要大量空间来记录即使是小片段的信息。十六进制表示可以非常高效地用最多两个十六进制数字表示一个字节的状态，从而在一个数字中表示 4 位的状态。例如，与其写二进制的 1111，不如写十六进制的 F，效率高得多。

> 注
> 较少使用的数系是八进制数系统。这是一个基数为 8、包含 0 到 7 数字的系统。

### 转换为不同的基数

在处理数字时，你有时可能需要以不同基数查看一个数字。例如，你可能需要知道二进制数字的十进制值或十进制数字的十六进制值。

在本附录的前面，你已经看到如何将数字从二进制或十六进制转换为十进制。以下部分将介绍将二进制和十六进制数字转换为十进制。

### 通用转换过程

将一个数系中的数字转换为另一个数系时，从要转换的数字开始，依次用基数进行除法。每个余数从最低位开始填充目标数系的各位。下一次除法使用前一次除法操作的商作为除数，基数作为被除数。

此过程持续到余数在目标数系范围内且商为 0。

此过程也称为分解法。

### 将十进制转换为二进制

要将十进制 33 转换为二进制，你需要减去可能的最高 2 的幂（即 32）：

- 位置 1：33 / 2 = 商 16，余数 1
- 位置 2：16 / 2 = 商 8，余数 0
- 位置 3：8 / 2 = 商 4，余数 0
- 位置 4：4 / 2 = 商 2，余数 0
- 位置 5：2 / 2 = 商 1，余数 0
- 位置 6：1 / 2 = 商 0，余数 1

因此，33 的二进制等效值（按位置读取）是 100001。

同样，156 的二进制等效值是

- 位置 1：156 / 2 = 商 78，余数 0
- 位置 2：78 / 2 = 商 39，余数 0
- 位置 3：39 / 2 = 商 19，余数 1
- 位置 4：19 / 2 = 商 9，余数 1
- 位置 5：9 / 2 = 商 4，余数 1
- 位置 6：4 / 2 = 商 2，余数 0
- 位置 7：2 / 2 = 商 1，余数 0
- 位置 8：1 / 2 = 商 0，余数 1

因此，156 的二进制等效值是 10011100。

### 将十进制转换为十六进制

将十进制转换为十六进制的过程与将十进制转换为二进制相同——但你除以基数 16 而不是 2。

因此，要将十进制 5211 转换为十六进制：

- 位置 1：5211 / 16 = 商 325，余数 B（1011 是 B）
- 位置 2：325 / 16 = 商 20，余数 5
- 位置 3：20 / 16 = 商 1，余数 4
- 位置 4：1 / 16 = 商 0，余数 1

因此，5211₁₀ = 145B₁₆。





## 提示

要更好地理解不同进制系统的工作原理，你可以编写一个类似于第 27 课“使用流进行输入和输出”中清单 27.1 的简单 C++ 程序。它使用 `std::cout` 配合操纵符来以十六进制、十进制和八进制表示法显示整数。

要以二进制显示整数，可以使用 `std::bitset`，如第 25 课“使用 STL 处理位标志”中所述，可从清单 25.1 中汲取灵感。

## 附录 B. C++ 关键字

关键字在编译器中为 C++ 语言保留。你不能定义类、变量或函数，其名称使用以下关键字。

- alignas
- alignof
- and
- and_eq
- asm
- auto
- bitand
- bitor
- bool
- break
- case
- catch
- char
- char8_t
- char16_t
- char32_t
- class
- compl
- concept
- const
- consteval
- constexpr
- constinit
- const_cast
- continue
- decltype
- default
- delete
- do
- double
- dynamic_cast
- else
- enum
- explicit
- export
- extern
- false
- float
- for
- friend
- goto
- if
- inline
- int
- long
- mutable
- namespace
- new
- noexcept
- not
- not_eq
- nullptr
- operator
- or
- or_eq
- private
- protected
- public
- register
- reinterpret_cast
- requires
- return
- short
- signed
- sizeof
- static
- static_assert
- static_cast
- struct
- switch
- template
- this
- thread_local
- throw
- true
- try
- typedef
- typeid
- typename
- union
- unsigned
- using
- virtual
- void
- volatile
- wchar_t
- while
- xor
- xor_eq

### 注意

第 10 课“实现继承”和第 11 课“多态”介绍了两个标识符：final 和 override。这些不是保留的 C++ 关键字，你可以将对象和函数命名为它们。但是，当它们伴随某些构造时，会携带特殊含义，如第 10 课和第 11 课中所述。同样，第 31 课“C++20 模块和 C++23”中介绍的 import 和 module 也是标识符。

## 附录 C. 编写优秀的 C++ 代码

自 C++ 首次构思以来，它已发生重大演变。此外，主要编译器制造商所做的标准化工作以及实用程序和函数的可用性，有助于你编写简洁整洁的 C++ 代码。编写可读且可靠的 C++ 应用程序确实很容易。

以下是有助于创建优秀 C++ 应用程序的最佳实践简短列表：

- 为变量命名要有意义（对他人和你自己都有意义）。命名周到的变量能提高代码的可维护性。
- 始终将指针值初始化为有效地址，例如 operator new 返回的地址。
- 不要理所当然地认为 operator new 会成功。执行资源分配的代码应始终做到异常安全（即，用 try 和相应的 catch() 块括起来）。
- 使用数组时，永远不要越过数组缓冲区的边界。这样做称为缓冲区溢出，可能被利用为安全漏洞。
- 不要使用 char* 字符串缓冲区或 strlen() 和 strcpy() 等函数。std::string 更安全，并提供许多有用的实用方法，包括帮助你查找长度、复制和追加的方法。
- 只有在确定数组将包含的元素数量时才使用静态数组。如果不确定数量，请使用动态数组，例如 std::vector。
- 在声明和定义以 non-POD（旧式普通数据）类型作为输入的函数时，考虑将参数声明为引用参数，以避免在调用函数时进行不必要的复制步骤。
- 如果类包含原始指针成员（或多个成员），请考虑在复制或赋值时如何管理内存资源所有权。也就是说，考虑编写拷贝构造函数和拷贝赋值运算符。
- 在编写管理动态分配资源的实用程序类时，请记住编写移动构造函数和移动赋值运算符，以获得更好的性能。
- 请记住使你的代码 const 正确。理想情况下，get() 函数不应能够修改类的成员，因此应声明为 const。同样，函数参数应为 const 引用，除非你想更改它们包含的值。
- 避免使用原始指针。相反，尽可能使用适当的智能指针。
- 在编程实用程序类时，请努力支持那些能使使用该类变得容易的运算符。
- 如果有选择，请选择模板版本而非宏。模板提供类型安全且具有泛型性。
- 在编程将被收集在容器（如 vector 或 list）中的类，或将作为映射中键元素使用的类时，请记住支持 operator <=，这有助于定义默认排序条件。
- 如果 lambda 函数过大，请考虑将其作为函数对象。带有 operator() 作为仿函数的类可重用，并提供单一维护点。
- 永远不要从类的析构函数中抛出异常。
- 充分注释你的代码。
- 使用 C++20 在头文件 `<numbers>` 中提供的常量，例如 std::numbers::pi，而不是定义自己的常量。

这并非详尽无遗的列表，但它涵盖了一些最重要的要点，将帮助你编写优秀且易于维护的 C++ 代码。

## 附录 D. ASCII 代码

计算机使用位和字节工作，它们本质上是数字。为了在这种数字系统中表示字符数据，标准美国信息交换标准代码（ASCII）被广泛使用。ASCII 为拉丁字符 A–Z、a–z、数字 0–9、某些特殊按键（例如 Delete）和特殊字符（例如 backspace）分配 7 位数字代码。

7 位允许 128 种组合，前 32 个（0–31）保留为控制字符，用于与打印机等外围设备接口。

### 可打印字符的 ASCII 表

ASCII 代码 32–127 用于可打印字符，例如 0–9、A–Z 和 a–z，以及少数其他字符，例如空格。表 D.1 显示了为这些符号保留的十进制和十六进制值。

### 表 D.1 可打印字符

| Symbol | Decimal | Hexadecimal | Description |
| :--- | :--- | :--- | :--- |
| | 32 | 20 | 空格 |
| ! | 33 | 21 | 感叹号 |
| " | 34 | 22 | 双引号（或语音标记） |
| # | 35 | 23 | 数字 |
| $ | 36 | 24 | 美元 |
| % | 37 | 25 | 百分号 |
| & | 38 | 26 | 和符号 |
| ' | 39 | 27 | 单引号 |
| ( | 40 | 28 | 左圆括号（或左方括号） |
| ) | 41 | 29 | 右圆括号（或右方括号） |
| * | 42 | 2A | 星号 |
| + | 43 | 2B | 加号 |
| , | 44 | 2C | 逗号 |
| - | 45 | 2D | 连字符 |
| . | 46 | 2E | 句点、点或句号 |
| / | 47 | 2F | 斜杠（或除号） |
| 0 | 48 | 30 | 零 |
| 1 | 49 | 31 | 一 |
| 2 | 50 | 32 | 二 |
| 3 | 51 | 33 | 三 |
| 4 | 52 | 34 | 四 |
| 5 | 53 | 35 | 五 |
| 6 | 54 | 36 | 六 |
| 7 | 55 | 37 | 七 |
| 8 | 56 | 38 | 八 |
| 9 | 57 | 39 | 九 |
| : | 58 | 3A | 冒号 |
| ; | 59 | 3B | 分号 |
| < | 60 | 3C | 小于（或左尖括号） |
| = | 61 | 3D | 等于 |
| > | 62 | 3E | 大于（或右尖括号） |
| ? | 63 | 3F | 问号 |
| @ | 64 | 40 | at 符号 |
| A | 65 | 41 | 大写 A |
| B | 66 | 42 | 大写 B |
| C | 67 | 43 | 大写 C |
| D | 68 | 44 | 大写 D |
| E | 69 | 45 | 大写 E |
| F | 70 | 46 | 大写 F |
| G | 71 | 47 | 大写 G |
| H | 72 | 48 | 大写 H |
| I | 73 | 49 | 大写 I |
| J | 74 | 4A | 大写 J |
| K | 75 | 4B | 大写 K |
| L | 76 | 4C | 大写 L |
| M | 77 | 4D | 大写 M |
| N | 78 | 4E | 大写 N |
| O | 79 | 4F | 大写 O |
| P | 80 | 50 | 大写 P |
| Q | 81 | 51 | 大写 Q |
| R | 82 | 52 | 大写 R |
| S | 83 | 53 | 大写 S |
| T | 84 | 54 | 大写 T |
| U | 85 | 55 | 大写 U |
| V | 86 | 56 | 大写 V |
| W | 87 | 57 | 大写 W |
| X | 88 | 58 | 大写 X |
| Y | 89 | 59 | 大写 Y |
| Z | 90 | 5A | 大写 Z |
| [ | 91 | 5B | 开括号 |
| \ | 92 | 5C | 反斜杠 |
| ] | 93 | 5D | 闭括号 |
| ^ | 94 | 5E | 插入符号（或徵音符号） |
| _ | 95 | 5F | 下划线 |
| ` | 96 | 60 | 重音符号 |
| a | 97 | 61 | 小写 a |
| b | 98 | 62 | 小写 b |
| c | 99 | 63 | 小写 c |
| d | 100 | 64 | 小写 d |
| e | 101 | 65 | 小写 e |





| 字符 | 十进制 | 十六进制 | 描述 |
|---|---|---|---|
| f | 102 | 66 | 小写 f |
| g | 103 | 67 | 小写 g |
| h | 104 | 68 | 小写 h |
| i | 105 | 69 | 小写 i |
| j | 106 | 6A | 小写 j |
| k | 107 | 6B | 小写 k |
| l | 108 | 6C | 小写 l |
| m | 109 | 6D | 小写 m |
| n | 110 | 6E | 小写 n |
| o | 111 | 6F | 小写 o |
| p | 112 | 70 | 小写 p |
| q | 113 | 71 | 小写 q |
| r | 114 | 72 | 小写 r |
| s | 115 | 73 | 小写 s |
| t | 116 | 74 | 小写 t |
| u | 117 | 75 | 小写 u |
| v | 118 | 76 | 小写 v |
| w | 119 | 77 | 小写 w |
| x | 120 | 78 | 小写 x |
| y | 121 | 79 | 小写 y |
| z | 122 | 7A | 小写 z |
| { | 123 | 7B | 左大括号 |
| &#124; | 124 | 7C | 垂直线（或管道符） |
| } | 125 | 7D | 右大括号 |
| ~ | 126 | 7E | 等值符号（或波浪号） |
| | 127 | 7F | 删除 |

## 附录 E. 答案

### 第 1 课答案

### 测验

- 1. 像 C++ 这样的编译型语言有助于创建可执行文件——即在处理器上原生运行的指令。像 JavaScript 这样的解释型语言需要在运行时使用解释器。解释器是一种读取脚本文件内容并执行所需操作的工具。

- 2. 编译器以 C++ 代码文件作为输入，并生成机器语言中的相应目标文件。在此过程中，其他代码文件所用函数和库的依赖关系仍未解决。随后链接器接管并生成可执行文件，它是构建过程的最终输出，其中所有依赖关系均已解决并链接。

- 3. 编写代码。编译以生成目标文件。链接以生成可执行文件。执行以进行测试。调试。修复代码中的错误。部署，尤其是在云环境中。重复。在许多情况下，编译和链接作为一个步骤完成。

### 练习

- 1. 显示用 x 减去 y 的结果、两者相乘的结果以及两者相加的结果。

- 2. 输出应为

```
2 48 14
```

- 3. 如第 1 行所示，包含 `iostream` 的预处理器命令应以 `#` 开头，如本示例所示：

```
#include <iostream>
```

- 4. 它显示以下内容：

```
Hello Buggy World
```

### 第 2 课答案

### 测验

- 1. C++ 中的代码区分大小写。编译器不接受 `Int` 作为整数类型 `int`。

- 2. 是的。

```
/* if you comment using this C-style syntax
then you can span your comment over multiple lines */
```

### 练习

- 1. 它失败的原因是区分大小写的 C++ 编译器不知道 std::Cout 是什么，也不知道其后字符串为何不以左引号 (") 开头。此外，main 的声明应始终返回 int。

- 2. 以下是修正后的版本：

```
#include <iostream>
int main()
{
    std::cout << "Is there a bug here?"; // no bug anymore
    return 0;
}
```

- 3. 该程序源自清单 2.4，演示了减法和乘法：

```
#include <iostream>
using namespace std;

// Function declaration
int DemoConsoleOutput();

int main()
{
    // Call i.e. invoke the function
    DemoConsoleOutput();

    return 0;
}

// Function definition
int DemoConsoleOutput()
{
    cout << "10 - 5 = " << 10 - 5 << endl;
    cout << "10 * 5 = " << 10 * 5 << endl;

    return 0;
}
```

### 输出

10 - 5 = 5
10 * 5 = 50

### 第 3 课答案

### 测验

- 1. 在有符号整数中，最高有效位 (MSB) 用作符号位，指示整数值是正还是负。相比之下，无符号整数仅用于包含正整数值。

- 2. #define 是预处理器指令，可在遇到定义的值时让编译器执行文本替换。但是，它不是类型安全的，使用 #define 定义常量是一种原始方法。因此，应避免使用。

- 3. 为确保其包含确定的非随机值。

- 4. 2。

- 5. 语法上没有问题，但名称不具描述性且不够易读。虽然该语句可以编译，但这样的代码难以维护，应予以避免。整数最好使用能揭示其用途的名称来声明。例如：

```
int age = 0;
```

### 练习

- 1. 实现此目的有多种方法，包括以下方法：

```
enum YourCards (Ace = 43, Jack, Queen, King);
// Ace is 43, Jack is 44, Queen is 45, King is 46
// Alternatively...
enum YourCards (Ace, Jack, Queen = 45, King);
// Ace is 0, Jack is 1, Queen is 45 and King is 46
```

- 2. 请参见清单 3.4 并对其进行调整（精简），以获得本问题的答案。

- 3. 这是一个程序，它要求你输入圆的半径，然后为你计算面积和周长：

```
#include <iostream>
using namespace std;

int main()
{
    const double Pi = 3.1416;

    cout << "Enter circle's radius: ";
    double radius = 0;
    cin >> radius;

    cout << "Area = " << Pi * radius * radius << endl;
    cout << "Circumference = " << 2 * Pi * radius << endl;

    return 0;
}
```

### 输出

```
Enter circle's radius: 4
Area = 50.2656
Circumference = 25.1328
```

- 4. 如果将计算面积和周长的结果存储在整数中，则会收到编译警告（而非错误）。输出如下所示：

```
Enter circle's radius: 4
Area = 50
Circumference = 25
```

- 5. `auto` 是一种构造，编译器通过使用变量初始化所用的值自动推断变量类型。问题中的代码不包含初始化，因此编译失败。以下是改进方案：

```
auto age = 21; // initialized to 21
```

### 第 4 课答案

### 测验

- 1. 0 和 4 是包含五个元素的数组中第一个和最后一个元素的基于零的索引。

- 2. 不是。它们不安全，尤其是在处理用户输入时，会给用户机会输入比数组长度更长的字符串。

- 3. 一个空终止字符。

- 4. 这取决于你如何使用它。例如，如果在 `cout` 语句中使用它，显示逻辑会读取连续字符，查找终止空字符，并越过数组边界，可能导致应用程序崩溃。

- 5. 这只需将向量声明中的 `int` 替换为 `char` 即可：

```
vector<char> dynArrChars(3);
```

### 练习

- 1. 此示例用于初始化车，但足够让你了解大致情况：

```
int main()
{
enum Square
(
    Empty = 0,
    Pawn,
    Rook,
    Knight,
    Bishop,
    King,
    Queen
);

Square chessBoard[8][8]; // 8 rows x 8 columns

// // Initialize the squares containing rooks
chessBoard[0][0] = chessBoard[0][7] = Rook;
chessBoard[7][0] = chessBoard[7][7] = Rook;

return 0;
}
```

- 2. 要设置数组的第五个元素，需要访问索引 4 处的元素（即 myNums[4]），因为数组使用基于零的索引。

### 第 5 课答案

### 测验

- 1. 整数类型无法包含可能与想要将两个数相除的用户相关的小数值。因此，你会使用 float。

- 2. 由于编译器将其解释为整数，因此结果是 4。

- 3. 由于分子是 32.0 而非 32，编译器将其解释为浮点运算，并生成类似于 4.571 的 float 结果。

- 4. 不是。sizeof 是运算符。

- 5. 它无法按预期工作，因为加法运算符优先于移位运算符，导致移位 1 + 5 = 6 位，而非仅 1 位。

- 6. XOR 的结果为 false，如表 5.5 所示。

### 练习

- 1. 以下是正确的解决方案：

```
int result = ((number << 1) + 5) << 1;
```

- 2. 结果包含将数字左移 7 位，因为运算符 `+=` 优先于运算符 `<=`。

- 3. 这是一个程序，它存储用户输入的两个布尔值，并演示对它们使用按位运算符的结果：

```
#include <iostream>
using namespace std;

int main()
{
    cout << "Enter a boolean value true(1) or false(0): ";
    bool value1 = false;
    cin >> value1;

    cout << "Enter another boolean value true(1) or false(0): ";
    bool value2 = false;
    cin >> value2;

    cout << "Result of bitwise operators on these operands: " << endl;
    cout << "Bitwise AND: " << (value1 & value2) << endl;
    cout << "Bitwise OR: " << (value1 | value2) << endl;
    cout << "Bitwise XOR: " << (value1 ^ value2) << endl;

    return 0;
}
```

### 输出

Enter a boolean value true(1) or false(0): 1
Enter another boolean value true(1) or false(0): 0
Result of bitwise operators on these operands:
Bitwise AND: 0
Bitwise OR: 1
Bitwise XOR: 1

### 第 6 课答案

### 测验

- 1. 你缩进并非为了编译器，而是为了其他可能需要阅读或理解你代码的程序员（人类）。

- 2. 你避免这样做是为了防止代码变得不直观且维护成本高昂。

- 3. 请参见练习 1 解答中使用递减运算符的代码。

- 4. 因为 `for` 语句中的条件不满足，循环甚至不会执行


once，并且它包含的 `cout` 语句永远不会被执行。

## 练习

- 1. 你需要注意，数组索引是从零开始的，最后一个元素位于索引 Length - 1 处：

```cpp
#include <iostream>
using namespace std;

int main()
{
    const int ARRAY_LEN = 5;
    int myNums[ARRAY_LEN] = {-55, 45, 9889, 0, 45};

    for(int index = ARRAY_LEN - 1; index >= 0; --index)
        cout << "myNums[" << index << "] = " << myNums[index] << endl;

    return 0;
}
```

### 输出

myNums[4] = 45
myNums[3] = 0
myNums[2] = 9889
myNums[1] = 45
myNums[0] = -55

- 2. 这里提供了一个嵌套循环的等价物（对应清单 6.13），它以逆序将两个数组中的元素相加：

```cpp
#include <iostream>
using namespace std;

int main()
{
    const int ARRAY1_LEN = 3;
    const int ARRAY2_LEN = 2;

    int myNums1[ARRAY1_LEN] = {35, -3, 0};
    int MyInts2[ARRAY2_LEN] = {20, -1};

    cout << "Adding each int in myNums1 by each in MyInts2:" << endl;
    for(int index1 = ARRAY1_LEN - 1; index1 >= 0; --index1)
        for(int index2 = ARRAY2_LEN - 1; index2 >= 0; --index2)
            cout << myNums1[index1] << " + " << MyInts2[index2]
            << " = " << myNums1[index1] + MyInts2[index2] << endl;

    return 0;
}
```

### 输出

Adding each int in myNums1 by each in MyInts2:

```
0 + -1 = -1
0 + 20 = 20
-3 + -1 = -4
-3 + 20 = 17
35 + -1 = 34
35 + 20 = 55
```

- 3. 你需要将固定为 5 的常量整数 numsToCalculate 替换为向用户询问以下内容的代码：

```
cout << "How many Fibonacci numbers you wish to calculate: ";
int numsToCalculate = 0; // no const
cin >> numsToCalculate;
```

- 4. 以下是使用枚举常量的 switch-case 构造，用于判断颜色是否在彩虹中：

```cpp
#include <iostream>
using namespace std;

int main()
{
   enum Colors
   {
       Violet = 0,
       Indigo,
       Blue,
       Green,
       Yellow,
       Orange,
       Red,
       Crimson,
       Beige,
       Brown,
       Peach,
       Pink,
       White,
   };

   cout << "Here are the available colors: " << endl;
   cout << "Violet: " << Violet << endl;
   cout << "Indigo: " << Indigo << endl;
   cout << "Blue: " << Blue << endl;
   cout << "Green: " << Green << endl;
   cout << "Yellow: " << Yellow << endl;
   cout << "Orange: " << Orange << endl;
   cout << "Red: " << Red << endl;
   cout << "Crimson: " << Crimson << endl;
   cout << "Beige: " << Beige << endl;
   cout << "Brown: " << Brown << endl;
   cout << "Peach: " << Peach << endl;
   cout << "Pink: " << Pink << endl;
   cout << "White: " << White << endl;

   cout << "Choose one by entering code: ";
   int YourChoice = Blue; // initial
   cin >> YourChoice;

   switch(YourChoice)
   {
   case Violet:
   case Indigo:
   case Blue:
   case Green:
   case Yellow:
   case Orange:
   case Red:
       cout << "Bingo, your choice is a Rainbow color!" << endl;
       break;

   default:
       cout << "The color you chose is not in the rainbow" << endl;
       break;
   }
   return 0;
}
```

### 输出

Here are the available colors:
Violet: 0
Indigo: 1
Blue: 2
Green: 3
Yellow: 4
Orange: 5
Red: 6
Crimson: 7
Beige: 8
Brown: 9
Peach: 10
Pink: 11
White: 12
Choose one by entering code: 4
Bingo, your choice is a Rainbow color!

- 5. 程序员无意中在 `for` 循环条件语句中对 10 进行了赋值。
- 6. `while` 语句后跟同一行上的空语句 `;`。因此，`while` 后面预期的循环永远不会被执行，并且因为控制 `while` 的 `loopCounter` 永远不会递增，`while` 永远不会结束，其后的语句也永远不会被执行。
- 7. `case 4` 下缺少 `break` 语句（这意味着 `default` 分支始终会执行）。

## 第 7 课答案

## 测验

- 1. 这些变量的作用域是函数的生命周期。
- 2. `someNumber` 是调用函数中变量的引用。它不持有副本。
- 3. 一个递归函数。
- 4. 重载函数。
- 5. 顶部！想象一叠盘子；最上面的盘子可供取用，栈指针指向的也就是它。

## 练习

- 1. 函数原型如下：

```cpp
double Volume(double radius); // sphere
double Volume(double radius, double height); // cylinder
```

函数实现（定义）使用问题中提供的相应公式，并将面积作为返回值返回给调用者。

- 2. 让清单 7.8 启发你。函数原型如下：

```cpp
void ProcessArray(double numbers[], int length);
```

- 3. 参数 result 应为函数 Area() 的引用，才能生效：

```cpp
void Area(double radius, double &result)
```

- 4. 默认参数应列在末尾；否则，你会遇到编译错误。或者，所有参数都应指定默认值。

- 5. 函数需要通过引用将其输出数据返回给调用者：

```cpp
void Calculate(double radius, double &Area, double &Circumference)
{
    Area = 3.14 * radius * radius;
    Circumference = 2 * 3.14 * radius;
}
```

## 第 8 课答案

## 测验

- 1. 如果编译器允许你这样做，那将是一个轻松打破 const 引用本应保护内容的方法：即被引用的、不可更改的数据。
- 2. 它们是运算符。
- 3. 一个内存地址。
- 4. 运算符 -。

## 练习

- 1. 40。
- 2. 在第一个重载变体中，参数会被复制到被调用函数。在第二个变体中，它们不会被复制，因为它们是调用者变量的引用，函数可以修改它们。第三个变体使用指针，指针（与引用不同）可以是 NULL 或无效，因此在这样的系统中需要确保其有效性。
- 3. 使用 const 关键字：

```cpp
const int* pNum1 = &number;
```

- 4. 它是直接将整数赋值给指针（即用整数值覆盖所包含的内存地址）。以下是正确的版本：

```cpp
*pointToAnInt = 9; // previously: pointToAnInt = 9;
```

- 5. 对 `new` 返回给 `pNumber` 并在 `pNumberCopy` 中重复的同一内存地址进行了两次 `delete`。删除一个 `delete`。
- 6. 30。

## 第 9 课答案

## 测验

- 1. 在自由存储区。这与使用 `new` 为 `int` 分配内存时的情况相同。
- 2. `sizeof()` 根据声明的数据成员计算类的大小。由于 `sizeof(pointer)` 是常量且与所指向数据的大小无关，因此包含这样一个指针成员的 `sizeof(Class)` 不受所指向整数数量的影响。
- 3. 除了同一类的成员方法外，没有其他。
- 4. 可以。
- 5. 构造函数通常用于初始化数据成员和资源。
- 6. 析构函数通常用于释放资源和释放内存。

## 练习

- 1. C++ 区分大小写。类声明应以 `class` 开头，而不是 `Class`，并应以分号 (;) 结尾，如下所示：

```cpp
class Human
{
    int Age;
    string Name;

public:
    Human() {}
};
```

- 2. 请记住，与结构体不同，类的成员默认是 `private` 的。由于 `Human::Age` 是私有成员且没有公共访问器函数，因此该类的用户无法访问 `Age`。

- 3. 以下是类 `Human` 的一个版本，其构造函数中使用了初始化列表：

```cpp
class Human
{
    int Age;
    string Name;

public:
    Human(string inputName, int inputAge)
    : Name(inputName), Age(inputAge) {
    } ;
};
```

- 4. 请注意，pi 未按要求暴露在类外部：

```cpp
#include <iostream>
using namespace std;

class Circle
{
    const double PI;
    double radius;

public:
    Circle(double InputRadius) : radius(InputRadius), PI(3.1416) {}

    double GetCircumference()
    {
        return 2*PI*radius;
    }

    double GetArea()
    {
        return PI*radius*radius;
    }
};

int main()
{
    cout << "Enter a radius: ";
    double radius = 0;
    cin >> radius;

    Circle myCircle(radius);

    cout << "Circumference = " << myCircle.GetCircumference() << endl;
    cout << "Area = " << myCircle.GetArea() << endl;

    return 0;
}
```

## 第 10 课答案

## 测验





- 1. 使用访问说明符 `protected` 以确保基类的成员对派生类可见。

- 2. 派生类对象的基类部分会被复制并作为参数传递。由于“切片”导致的行为可能不可预测。通过确保函数按引用而非按值接受参数来避免切片。这避免了复制步骤以及由复制导致的切片。

- 3. 为设计灵活性使用组合。

- 4. 使用它来取消隐藏基类方法。

- 5. 不是。第一个特化 `Base` 的类——即类 `Derived`——与 `Base` 具有私有继承关系。因此，类 `Base` 的公有成员对类 `SubDerived` 而言是私有的，因而不可访问。

## 练习

- 1. 构造按照类声明中提到的顺序进行：`Mammal`、`Bird`、`Reptile` 和 `Platypus`。析构按相反顺序进行。

- 2. 如下所示：

```
class Shape
{
// ... Shape members
};
```

```
class Polygon: public Shape
{
// ... Polygon members
};
```

```
class Triangle: public Polygon
{
// ... Triangle members
};
```

- 3. 类 `D1` 和 `Base` 之间的继承关系应为私有，以限制类 `D2` 访问 `Base` 的公有成员。

- 4. 类默认继承 `private`。如果 `Derived` 是一个 `struct`，则继承将是 `public`。

- 5. `SomeFunc()` 按值接受类型为 `Base` 的参数。使用 `Derived` 的实例调用 `SomeFunc()` 会导致切片，从而引起不稳定和不可预测的输出：

```
Derived objectDerived;
SomeFunc(objectDerived); // slicing problems
```

你可以通过确保 `SomeFunc()` 按引用接受参数来解决此问题：

```
void SomeFunc(Base& value) // avoids copy and slicing
{
 // ...
}
```

## 第 11 课答案

## 测验

- 1. 声明一个抽象基类 `Shape`，将 `Area()` 和 `Print()` 设为纯虚函数，从而强制 `Circle` 和 `Triangle` 实现纯虚函数。`Circle` 和 `Triangle` 随后被迫遵守你要求支持 `Area()` 和 `Print()` 的标准。

- 2. 不是。它仅为包含虚函数的类创建虚函数表。

- 3. 是的。它仍然无法实例化。只要一个类至少有一个纯虚函数，它就仍然是抽象基类（ABC），无论其他完全定义的函数或参数是否存在。

## 练习

- 1. 使用抽象基类 `Shape` 为类 `Circle` 和 `Triangle` 构建的继承层次结构如下所示：

```
#include <iostream>
using namespace std;

class Shape
{
public:
 virtual double Area() = 0;
 virtual void Print() = 0;
 virtual ~Shape() {};
};

class Circle
{
double radius;
public:
 Circle(double inputRadius) : radius(inputRadius) {}

double Area()
{
 return 3.1415 * radius * radius;
}
}
void Print()
{
    cout << "Circle says hello!" << endl;
};
class Triangle
{
    double base, height;
public:
    Triangle(double inputBase, double inputHeight) : base(inputBase), height
double Area()
{
    return 0.5 * base * height;
}
void Print()
{
    cout << "Triangle says hello!" << endl;
}
};
int main()
{
    Circle myRing(5);
    Triangle myWarningTriangle(6.6, 2);
    cout << "Area of circle : " << myRing.Area() << endl;
    cout << "Area of triangle : " << myWarningTriangle.Area() << endl;
    myRing.Print();
    myWarningTriangle.Print();
    return 0;
}
```

缺少虚析构函数！将代码更正为

```
virtual ~Vehicle() {}
```

- 3. 没有虚析构函数，构造函数序列将是 `Vehicle()` 后跟 `Car()`，而非虚析构函数将仅调用 `~Vehicle()`。析构函数 `~Car()` 不会被调用。

## 第 12 课答案

## 测验

- 1. 你可以为运算符 `[]` 编写两个实现：一个定义为 `const` 函数，另一个不是。在这种情况下，C++ 编译器为类的 `const` 实例选择 `const` 版本：

```
const Type& operator[](int index) const;
Type& operator[](int Index);
```

- 2. 是的，但前提是你不希望类允许复制或赋值。在编程单例时，这种限制是必要的——单例是指只允许存在一个实例的类。第 9 课“类和对象”中的清单 9.10 演示了一个单例类。

- 3. 因为类 `Date` 中不包含会在拷贝构造函数或拷贝赋值运算符中导致冗余内存分配和释放周期的动态分配资源，因此该类不是移动构造函数或移动赋值运算符的良好候选者。

## 练习

- 1. 转换运算符 `int()` 可以如下所示：

```
class Date
{
    int day, month, year;
public:
    explicit operator int()
    {
        return ((year * 10000) + (month * 100) + day);
    }
}
// constructor etc
};
```

- 2. 以清单 12.12 中的移动构造函数和移动赋值运算符为灵感。修改定义类 `MyBuffer` 的代码，使其管理指向 `float` 而非 `int` 的指针。

## 第 13 课答案

## 测验

- 1. `dynamic_cast`。

- 2. 当然，更正函数。一般来说，使用 `const_cast` 和强制转换运算符应作为最后手段。

- 3. 正确。

- 4. 是的，正确。

## 练习

- 1. 应始终检查 `dynamic_cast` 操作的结果是否有效：

```
cpp
void DoSomething(base* pBase)
{
    Derived* objDerived = dynamic_cast <Derived*>(pBase);
    if(objDerived) // check for validity
        objDerived->DerivedClassMethod();
}
```

- 2. 使用 `static_cast`，因为你知道所指向的对象是 `Tuna` 类型。以清单 13.1 为基础，`main()` 将如下所示：

```
cpp
int main()
{
    Fish* objFish = new Tuna;
    Tuna* objTuna = static_cast<Tuna*>(objFish);

    // Tuna::BecomeDinner will work only using valid Tuna*
    objTuna->BecomeDinner();

    // virtual destructor in Fish ensures invocation of ~Tuna()
    delete objFish;

    return 0;
}
```

## 第 14 课答案

## 测验

- 1. 一种预处理器构造，用于防止递归包含头文件。

- 2. 4。

- 3. 10 + 10 / 5 = 10 + 2 = 12。

- 4. 使用括号：

```
#define SPLIT(x) ((x) / 5)
```

## 练习

- 1. 如下所示：

```
#define MULTIPLY(a,b) ((a) * (b))
```

- 2. 这是测验问题 4 答案中宏的模板版本：

```
template<typename T> double Split(const T& input)
{
    return (input / 5);
}
```

- 3. `swap` 的模板版本如下：

```
template <typename T>
void Swap(T& x, T& y)
{
    T temp = x;
    x = y;
    y = temp;
}
```

- 4. #define QUARTER(x) ((x) / 4)

- 5. 模板类定义如下所示：

```
template <typename Array1Type, typename Array2Type>
class TwoArrays
{
private:
    Array1Type Array1 [10];
    Array2Type Array2 [10];
public:
    Array1Type& GetArray1Element(unsigned int index){return Array1[index];}
    Array2Type& GetArray2Element(unsigned int index){return Array2[index];}
};
```

- 6. 这是一个包含 `Display()` 函数的完整示例，该函数使用了可变模板：

```
#include <iostream>
using namespace std;
void Display()
{
}
```

```
template <typename First, typename ...Last> void Display(First a, Last... args)
{
    cout << a << endl;
    Display(args...);
}

int main()
{
    Display('a');
    Display(3.14);
    Display('a', 3.14);
    Display('z', 3.14567, "The power of variadic templates!");

    return 0;
}
```

## 输出

```
a
3.14
a
3.14
z
3.14567
The power of variadic templates!
```

## 第 15 课答案

## 测验

- 1. `std::deque`。只有 deque 模拟动态数组，并且允许在容器开头和结尾进行常数时间插入。`std::vector` 不允许在开头插入，因此不适用。

- 2. 你将使用 `std::set`。或者，如果你有键/值对，可以使用 `std::map`。如果键也要求非唯一，则可以选择 `std::multiset` 或 `std::multimap`。

- 3. 是的。实例化 `std::set` 模板时，可以可选地提供第二个模板参数，该参数是一个二元谓词，set 类将其用作排序标准。将此二元谓词编程为与你的要求相关的标准。它需要符合严格弱序。

- 4. 这些称为迭代器。迭代器在算法和容器之间形成桥梁，以便算法（是泛型的）可以在容器上工作，而不需要知道（that


is, be customized for) every container type possible.

- 5. hash_set 不是符合 C++ 标准的容器。因此，你不应在任何将可移植性列为要求之一的应用程序中使用它。请改用 std::unordered_set。

## 第 16 课答案

### 测验

- 1. std::basic_string <T>

- 2. 将两个字符串复制到两个字符串对象中。将每个复制的字符串转换为小写或大写。返回转换后的复制字符串的比较结果。

### 练习

- 1. 程序需要使用 std::reverse():

```
#include <string>
#include <iostream>
#include <algorithm>

int main()
{
    using namespace std;

    cout << "Please enter a word for palindrome-check:" << endl;
    string strInput;
    cin >> strInput;

    string strCopy(strInput);
    reverse(strCopy.begin(), strCopy.end());

    if(strCopy == strInput)
    {
        cout << strInput << " is a palindrome!" << endl;
    }
    else
    {
        cout << strInput << " is not a palindrome." << endl;
    }

    return 0;
}
```

- 2. 使用 std::find():

```
#include <string>
#include <iostream>
using namespace std;

// Find the number of character 'chToFind' in string "strinput"
int GetNumCharacters(string& strInput, char chToFind)
{
    int nNumCharactersFound = 0;

    size_t nCharOffset = strInput.find(chToFind);
    while(nCharOffset != string::npos)
    {
        ++nNumCharactersFound;
        nCharOffset = strInput.find(chToFind, nCharOffset + 1);
    }

    return nNumCharactersFound;
}

int main()
{
    cout << "Please enter a string:" << endl << ">";

    string strInput;
    getline(cin, strInput);

    int nNumVowels = GetNumCharacters(strInput, 'a');
    nNumVowels += GetNumCharacters(strInput, 'e');
    nNumVowels += GetNumCharacters(strInput, 'i');
    nNumVowels += GetNumCharacters(strInput, 'o');
    nNumVowels += GetNumCharacters(strInput, 'u');

    // DIY: handle capitals too...

    cout << "The number of vowels in that sentence is:" << nNumVowels;
    return 0;
}
```

- 3. 使用函数 `toupper()`:

```
#include <string>
#include <iostream>
#include <algorithm>

int main()
{
    using namespace std;

    cout << "Please enter a string for case-conversion:" << endl;
    cout << ">";

    string strInput;
    getline(cin, strInput);
    cout << endl;

    for(size_t nCharIndex = 0
        ; nCharIndex < strInput.length()
        ; nCharIndex += 2)
        strInput[nCharIndex] = toupper(strInput[nCharIndex]);

    cout << "The string converted to upper case is: " << endl;
    cout << strInput << endl << endl;

    return 0;
}
```

- 4. 这可以简单地编程为

```
#include <string>
#include <iostream>

int main()
{
    using namespace std;

    const string str1 = "I";
    const string str2 = "Love";
    const string str3 = "STL";
    const string str4 = "String.";

    string strResult = str1 + " " + str2 + " " + str3 + " " + str4;

    cout << "The sentence reads:" << endl;
    cout << strResult;

    return 0;
}
```

- 5. 使用 std::string::find():

```
#include <iostream>
#include <string>

int main()
{
    using namespace std;
    string sampleStr("Good day String! Today is beautiful!");
    cout << "Sample string is: " << sampleStr << endl;
    cout << "Locating all instances of character 'a'" << endl;
    auto charPos = sampleStr.find('a', 0);
    while(charPos != string::npos)
    {
        cout << "\"" << 'a' << "\" found";
        cout << " at position: " << charPos << endl;
        // Make the 'find' function search forward from the next character
        size_t charSearchPos = charPos + 1;
        charPos = sampleStr.find('a', charSearchPos);
    }
    return 0;
}
```

### 输出

```
Sample string is: Good day String! Today is beautiful!
Locating all instances of character 'a'
'a' found at position: 6
'a' found at position: 20
'a' found at position: 28
```

## 第 17 课答案

### 测验

- 1. 不，它们不能。元素只能在常数时间内添加到 vector 序列的后面（即末尾）。在 vector 的开头或中间插入是线性时间操作。

- 2. 10。在第 11 次插入时，你会触发重新分配。

- 3. 删除最后一个元素；即，删除末尾的元素。

- 4. 类型 Mammal。

- 5. 通过下标运算符 ([]) 或方法 at()。

- 6. 随机访问迭代器。

### 练习

- 1. 一个解决方案是

```
#include <vector>
#include <iostream>

using namespace std;

char DisplayOptions()
{
    cout << "What would you like to do?" << endl;
    cout << "Select 1: To enter an integer" << endl;
    cout << "Select 2: Query a value given an index" << endl;
    cout << "Select 3: To display the vector" << endl;
    cout << "Select 4: To quit!" << endl << " ";

    char ch;
    cin >> ch;

    return ch;
}

int main()
{
    vector<int> vecData;

    char chUserChoice = '\0';
    while((chUserChoice = DisplayOptions()) != '4')
    {
        if(chUserChoice == '1')
        {
            cout << "Please enter an integer to be inserted: ";
            int dataInput = 0;
            cin >> dataInput;

            vecData.push_back(dataInput);
        }
        else if(chUserChoice == '2')
        {
            cout << "Please enter an index between 0 and ";
            cout << (vecData.size() - 1) << " ";
            size_t index = 0;
            cin >> index;

            if(index < (vecData.size()))
            {
                cout << "Element [" << index << "] = " << vecData[index];
                cout << endl;
            }
        }
        else if(chUserChoice == '3')
        {
            cout << "The contents of the vector are: ";
            for(size_t index = 0; index < vecData.size(); ++index)
            {
                cout << vecData[index] << ' ';
            }
            cout << endl;
        }
    }
    return 0;
}
```

- 2. 有多种可能的解决方案。最简单的是使用 std::find() 算法：

```
auto elementFound = std::find(vecData.begin(),
             vecData.end(), value);
if(elementFound != vecData.end())
{
    cout << "Element found!" << endl;
}
```

- 3. 这是一个可能的解决方案：

```
#include <vector>
#include <iostream>
#include <string>
#include <sstream>

using namespace std;

char DisplayOptions()
{
    cout << "What would you like to do?" << endl;
    cout << "Select 1: To enter length & breadth " << endl;
    cout << "Select 2: Query a value given an index" << endl;
    cout << "Select 3: To display dimensions of all packages" << endl;
    cout << "Select 4: To quit!" << endl << "> ";

    char ch;
    cin >> ch;

    return ch;
}

class Dimensions
{
    int length, breadth;
    string strOut;
public:
    Dimensions(int inL, int inB) : length(inL), breadth(inB) {
    operator const char*()
    {
        stringstream os;
        os << "Length: " << length << ", Breadth: " << breadth << endl;
        strOut = os.str();
        return strOut.c_str();
    }
};

int main()
{
    vector<Dimensions> vecData;

    char chUserChoice = '\0';
    while((chUserChoice = DisplayOptions()) != '4')
    {
        if(chUserChoice == '1')
        {
            cout << "Please enter length and breadth: " << endl;
            int length = 0, breadth = 0;
            cin >> length;
            cin >> breadth;

            vecData.push_back(Dimensions(length, breadth));
        }
        else if(chUserChoice == '2')
        {
            cout << "Please enter an index between 0 and ";
            cout << (vecData.size() - 1) << ": ";
            size_t index = 0;
            cin >> index;

            if(index < (vecData.size()))
            {
                cout << "Element [" << index << "] = " << vecData[index];
                cout << endl;
            }
        }
        else if(chUserChoice == '3')
        {
            cout << "The contents of the vector are: ";
            for(size_t index = 0; index < vecData.size(); ++index)
                cout << vecData[index] << ' ';
            cout << endl;
        }
    }
    return 0;
}
```

请注意使用 vector 存储类 Dimensions 的实例。还请注意 Dimensions 如何实现 operator const char*，以便 std::cout 可以直接对其实例进行操作。

- 4. 列表初始化（引入于 2011 年）使代码更加简洁：

```
#include <deque>
#include <string>
#include <iostream>
using namespace std;

template<typename T>
void DisplayDeque(deque<T> inDQ)
{
    for(auto element = inDQ.cbegin();
        element != inDQ.cend();
        ++element)
        cout << *element << endl;
}

int main()
{
    deque<string> strDq{ "Hello", "Containers are cool", "C++ is evolving" };
    DisplayDeque(strDq);

    return 0;
}
```




## Quiz

- 1. 元素可以插入到列表中间，如同可以插入到两端一样。由于位置原因，性能没有增减。

- 2. 列表的特点在于，诸如此类的操作不会使现有迭代器失效。

- 3. `thelist.clear();`
  或
  `thelist.erase(thelist.begin(), thelist.end());`

- 4. 是的，insert()函数的一个重载版本使你能够从源集合插入一个范围。

## Exercises

- 1. 这类似于第17课“STL动态数组类”中vector的练习1的解决方案。唯一的改变是你使用list::insert()函数，如
  `list.insert(list.begin(), dataInput);`

- 2. 存储列表中两个元素的迭代器。使用列表的insert()函数在中间插入一个元素。使用迭代器演示它们仍然能够获取插入前所指向的值。

- 3. 一个可能的解决方案是

```cpp
#include <vector>
#include <list>
#include <iostream>

using namespace std;

int main()
{
    vector<int> vecData(0, 10, 20, 30);

    list<int> linkInts;

    // Insert contents of vector into beginning of list
    linkInts.insert(linkInts.begin(),
        vecData.begin(), vecData.end());

    cout << "The contents of the list are: ";

    list<int>::const_iterator element;
    for(element = linkInts.begin();
        element != linkInts.end();
        ++element)
        cout << *element << " ";

    return 0;
}
```

- 4. 一个可能的解决方案是

```cpp
#include <list>
#include <string>
#include <iostream>

using namespace std;

int main()
{
    list<string> names;
    names.push_back("Jack");
    names.push_back("John");
    names.push_back("Anna");
    names.push_back("Skate");

    cout << "The contents of the list are: ";

    list<string>::const_iterator element;
    for(element = names.begin(); element != names.end(); ++element)
        cout << *element << " ";
    cout << endl;

    cout << "The contents after reversing are: ";
    names.reverse();
    for(element = names.begin(); element != names.end(); ++element)
        cout << *element << " ";
    cout << endl;

    cout << "The contents after sorting are: ";
    names.sort();
    for(element = names.begin(); element != names.end(); ++element)
        cout << *element << " ";
    cout << endl;

    return 0;
}
```

## Quiz

- 1. 默认排序标准由`std::less<>`指定，它实际上使用运算符`<`来比较两个整数，如果第一个小于第二个则返回true。

- 2. 鉴于multiset在插入时对元素进行排序，你会发现两个值相等的元素在一起，一个接一个。

- 3. `size()`，与所有其他STL容器的情况相同。

## Exercises

- 1. 一个解决方案是

```cpp
#include <set>
#include <iostream>
#include <string>
using namespace std;

template <typename T>
void DisplayContents(const T& container)
{
   for(auto iElement = container.cbegin();
         iElement != container.cend();
         ++iElement)
      cout << *iElement << endl;

   cout << endl;
}

struct ContactItem
{
   string name;
   string phoneNum;
   string displayAs;

   ContactItem(const string& nameInit, const string& phone)
   {
      name = nameInit;
      phoneNum = phone;
      displayAs = (name + ": " + phoneNum);
   }

   // used by set::find() given contact list item
   bool operator==(const ContactItem& itemToCompare) const
   {
      return itemToCompare.phoneNum == this->phoneNum;
   }

   // used to sort
   bool operator<(const ContactItem& itemToCompare) const
   {
      return this->phoneNum < itemToCompare.phoneNum;
   }

   // Used in DisplayContents via cout
   operator const char*() const
   {
      return displayAs.c_str();
   }
};

int main()
{
    set<ContactItem> setContacts;
    setContacts.insert(ContactItem("Oprah Winfrey", "+1 7889 879 879"));
    setContacts.insert(ContactItem("Bill Gates", "+1 97 7899 8799 8"));
    setContacts.insert(ContactItem("Angi Merkel", "+49 23456 5466"));
    setContacts.insert(ContactItem("Vlad Putin", "+7 645 4564 797"));
    setContacts.insert(ContactItem("John Travolta", "+91 234 4564 789"));
    setContacts.insert(ContactItem("Angelina Jolie", "+1 745 641 314"));
    DisplayContents(setContacts);

    cout << "Enter a number you wish to search: ";
    string input;
    getline(cin, input);

    auto contactFound = setContacts.find(ContactItem("", input));
    if (contactFound != setContacts.end())
        cout << "The number belongs to " << (*contactFound).name << endl;
    else
        cout << "Contact not found" << endl;

    return 0;
}
```

- 2. 结构和multiset定义如下

```cpp
#include <set>
#include <iostream>
#include <string>

using namespace std;

struct PAIR_WORD_MEANING
{
    string word;
    string meaning;

    PAIR_WORD_MEANING(const string& sWord, const string& sMeaning)
        : word(sWord), meaning(sMeaning) {}

    bool operator<(const PAIR_WORD_MEANING& pairAnotherWord) const
    {
        return word < pairAnotherWord.word;
    }

    bool operator==(const string& key)
    {
        return key == this->word;
    }
};

int main()
{
    multiset<PAIR_WORD_MEANING> msetDictionary;
    PAIR_WORD_MEANING word1("C++", "A programming language");
    PAIR_WORD_MEANING word2("Programmer", "A geek!");

    msetDictionary.insert(word1);
    msetDictionary.insert(word2);

    cout << "Enter a word you wish to find the meaning of" << endl;
    string input;
    getline(cin, input);
    auto element = msetDictionary.find(PAIR_WORD_MEANING(input, ""));
    if (element != msetDictionary.end())
        cout << "Meaning is: " << (*element).meaning << endl;

    return 0;
}
```

- 3. 一个解决方案是

```cpp
#include <set>
#include <iostream>

using namespace std;

template <typename T>
void DisplayContent(const T& cont)
{
    for(auto element = cont.cbegin(); element != cont.end(); ++element)
        cout << *element << " ";
}

int main()
{
    multiset<int> msetIntegers;

    msetIntegers.insert(5);
    msetIntegers.insert(5);
    msetIntegers.insert(5);

    set<int> setIntegers;
    setIntegers.insert(5);
    setIntegers.insert(5);
    setIntegers.insert(5);

    cout << "Displaying the contents of the multiset: ";
    DisplayContent(msetIntegers);
    cout << endl;

    cout << "Displaying the contents of the set: ";
    DisplayContent(setIntegers);
    cout << endl;

    return 0;
}
```

## Answers for Lesson 20

### Quiz

- 1. 默认排序标准由`std::less<>`指定。

- 2. 挨在一起。

- 3. `size()`。事实上，这个成员函数会告诉你STL提供的每个容器中的元素数量。

- 4. 你不会在map中找到重复元素。

### Exercises

- 1. 一个允许重复条目的关联容器。例如，`std::multimap`:

```cpp
std::multimap<string, string> mapNamesToNumbers;
```

- 2. 一个允许重复条目的关联容器。例如:

```cpp
struct FPredicate
{
    bool operator<(const WordProperty& lhs, const WordProperty& rhs) const
    {
        return (lhs.word < rhs.word);
    }
};
```

- 3. 从第19课“STL set和multiset”中类似解决的练习3获得启示。

## Answers for Lesson 21

### Quiz

- 1. 一元谓词。

- 2. 它可以显示数据、计数元素，或返回使用提供的输入计算出的值。参见清单21.7中std::transform()的用法，配合tolower()函数，该函数返回提供的字符的小写等效字符。

- 3. 应用程序运行期间存在的所有实体都是对象。在这种情况下，即使结构和类也可以被设计为像函数一样工作——因此称为函数对象。请注意，函数也可以通过函数指针使用，函数指针也是函数对象。

### Exercises

- 1. 一个解决方案是

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;

template <typename elementType = int>
struct Double
{
    void operator()(const elementType element) const
    {
        cout << element * 2 << ' ';
    }
};
```





```cpp
int main()
{
    vector<int> numsInVec;

    for(int count = 0; count < 10; ++count)
        numsInVec.push_back(count);

    cout << "Displaying the vector of integers: " << endl;

    // Display the array of integers
    for_each(numsInVec.begin(), // Start of range
             numsInVec.end(), // End of range
             Double<>()); // Unary Function object

    return 0;
}
```

- 2. 添加一个每次使用 `operator()` 时递增的成员整数。请注意，这样的仿函数不能是 `const` 函数。

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;

template <typename elementType = int>
struct Double
{
    int count = 0;
    void operator() (const elementType element)
    {
        ++count;
        cout << element * 2 << ' ';
    }
};

int main()
{
    vector<int> numsInVec;

    for(int count = 0; count < 10; ++count)
        numsInVec.push_back(count);

    cout << "Displaying the vector of integers: " << endl;

    Double<int> doubleElement;

    // Display the array of integers
    doubleElement = for_each(numsInVec.begin(), // Start of range
                             numsInVec.end(), // End of range
                             Double<>()); // Unary function object

    cout << "\nFunctor called: " << doubleElement.count << " times\n";

    return 0;
}
```

- 3. 二元谓词如下：

```
template <typename elementType>
class SortAscending
{
public:
    bool operator() (const elementType& num1,
                     const elementType& num2) const
    {
        return (num1 < num2);
    }
};
```

此谓词可用作

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main()
{
    std::vector<int> numsInVec;

    // Insert sample numbers: 100, 90... 20, 10
    for(int sample = 10; sample > 0; --sample)
        numsInVec.push_back(sample * 10);

    std::sort(numsInVec.begin(), numsInVec.end(),
              SortAscending<int>());

    for(size_t index = 0; index < numsInVec.size(); ++index)
        std::cout << numsInVec[index] << ' ';

    return 0;
}
```

## 第 22 课答案

### 测验

- 1. Lambda 以方括号开头：[..]。

- 2. 通过捕获列表：[var1, var2, ...](Type& param) { ... }

- 3. 如下所示：

```
[var1, var2, ...](Type& param) -> ReturnType { ...; }
```

### 练习

- 1. Lambda 的一个解决方案是

```
sort(container.begin(),container.end(),
         [](auto& lhs, auto& rhs) {return(lhs > rhs);} );
```

包含它的可运行示例如下：

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;

int main()
{
    vector<int> vecNumbers = {25, -5, 122, 2021, -10001};

    // template lambda that displays element on screen
    auto displayElement = [](const auto& element)
    {
        cout << element << " ";
    };

    cout << "Elements in vector in initial order:\n";
    for_each(vecNumbers.cbegin(), vecNumbers.cend(), displayElement);

    sort(vecNumbers.begin(), vecNumbers.end());

    cout << "\nElements in vector after sort using default predicate:\n";
    for_each(vecNumbers.cbegin(), vecNumbers.cend(), displayElement);

    sort(vecNumbers.begin(), vecNumbers.end(),
         [](auto& lhs, auto& rhs) {return(lhs > rhs);} ); // change sort order

    cout << "\nElements in vector after sort in descending order:\n";
    for_each(vecNumbers.cbegin(), vecNumbers.cend(), displayElement);

    return 0;
}
```

- 2. Lambda 的形式如下：

```
[=](int& element) { element += num; }
```

包含它的可运行示例如下：

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;

int main()
{
    vector<int> vecNumbers = {25, -5, 122, 2021, -10001};
    // template lambda that displays element on screen
    auto displayElement = [](const auto& element)
    {
        cout << element << " ";
    };

    cout << "Elements in vector in initial order:\n";
    for_each(vecNumbers.cbegin(), vecNumbers.cend(), displayElement);

    cout << "\nEnter number to add to all elements: ";
    int num = 0;
    cin >> num;

    for_each(vecNumbers.begin(), vecNumbers.end(),
    [=](int& element) { element += num; });

    cout << "\nElements after adding the supplied number:\n";
    for_each(vecNumbers.cbegin(), vecNumbers.cend(), displayElement);

    return 0;
}
```

## 第 23 课答案

### 测验

- 1. 使用 `std::list::remove_if()` 函数，因为它确保列表中现有的迭代器（未被移除的元素的迭代器）保持有效。

- 2. 在没有显式提供谓词的情况下，`list::sort()`（甚至 `std::sort()`）会使用 `std::less<>` 进行排序，而 `std::less<>` 反过来使用运算符 `<=` 来对集合中的对象进行排序。

- 3. 对所提供范围中的每个元素执行一次。

- 4. `for_each()` 接受一元谓词并返回可用于保存状态信息的函数对象。`std::transform()` 可以处理一元或二元谓词，并具有重载版本，因此可以处理两个输入范围。

### 练习

- 1. 这是一个解决方案：

```
struct CaseInsensitiveCompare
{
    bool operator() (const string& str1, const string& str2) const
    {
        string str1Copy(str1), str2Copy(str2);

        transform(str1Copy.begin(),
                  str1Copy.end(), str1Copy.begin(), tolower);
        transform(str2Copy.begin(),
                  str2Copy.end(), str2Copy.begin(), tolower);

        return (str1Copy < str2Copy);
    }
};
```

- 2. 这是演示：

```cpp
#include <vector>
#include <algorithm>
#include <list>
#include <string>
#include <iostream>

using namespace std;

int main()
{
    list<string> listNames;
    listNames.push_back("Jack");
    listNames.push_back("John");
    listNames.push_back("Anna");
    listNames.push_back("Skate");

    vector<string> vecNames(4);

    copy(listNames.begin(), listNames.end(), vecNames.begin());

    vector<string>::const_iterator iNames;
    for_each(vecNames.begin(), vecNames.end(),
             [](const auto& name) { cout << name << ' '; });

    return 0;
}
```

请注意 `std::copy()` 如何将内容从 `std::list` 复制到 `std::vector`，而无需真正了解所涉及集合的类型。它只是使用迭代器来工作。

- 3. `std::sort()` 和 `std::stable_sort()` 之间的区别在于，后者保持元素的相对位置。在此示例中，应用程序需要按发生顺序存储数据，因此你会选择 `stable_sort()` 来保持天体事件之间的相对顺序。

## 第 24 课答案

### 测验

- 1. 是的，通过将二元谓词作为模板实例化参数提供。

- 2. 类 `Coin` 需要实现运算符 `<`。

- 3. 不可以，你只能使用栈顶的元素。你无法访问第一个硬币，因为它在栈底。

### 练习

- 1. 二元谓词可以是 `operator<`：

```cpp
class Person
{
public:
    int age = 0;
    bool isFemale = false;

    Person(int ageIn, bool isFemaleIn) : age(ageIn), isFemale(isFemaleIn) {}

    bool operator<(const Person& anotherPerson) const
    {
        if (age > anotherPerson.age)
            return false;
        else if (isFemale && (!anotherPerson.isFemale))
            return false;

        return true;
    }
};
```

- 2. 将单个字符压入栈中。在弹出数据时，你实际上会反转内容，因为栈是一种后进先出（LIFO）容器。

## 第 25 课答案

### 测验

- 1. 不可以。`bitset` 能容纳的位数在编译时固定。

- 2. 因为 `bitset` 无法像 STL 容器那样动态调整自身大小；同时，它也不以 STL 容器的方式支持迭代器。

- 3. 不可以。`std::bitset` 最适合此目的且性能更好。

### 练习

- 1. 此处演示了 `std::bitset` 的实例化、初始化、显示和加法（通过转换为 `unsigned long`）：

```cpp
#include <bitset>
#include <iostream>
using namespace std;

int main()
{
    // Initialize the bitset to 1001
    bitset<4> fourBits("1001");

    cout << "fourBits: " << fourBits << endl;

    // Initialize another bitset to 0010
    bitset<4> fourMoreBits("0010");

    cout << "fourMoreBits: " << fourMoreBits << endl;

    bitset<8> addResult(fourBits.to_ulong() + fourMoreBits.to_ulong());
    cout << "The result of the addition is: " << addResult;

    return 0;
}
```

- 2. 在前面示例中的任何 `bitset` 对象上调用 `flip()` 函数：



```
addResult.flip();
cout << "The result of the flip is: " << addResult << endl;
```

## Answers for Lesson 26

### Quiz

- 1. 我会查看 www.boost.org。希望你也会！

- 2. 不，通常编写良好（且选择正确）的智能指针不会。

- 3. 当为侵入式时，它们拥有的对象需要持有它；否则，它们可以在自由存储区的共享对象中持有此信息。

- 4. 列表需要双向遍历，因此需要是双向链表。

### Exercises

- 1. object->DoSomething(); 会导致问题，因为指针在之前的复制步骤中失去了对对象的所有权。这就是 auto_ptr 被弃用且永远不应使用的原因。

- 2. 代码将如下所示：

```
#include <memory>
#include <iostream>
using namespace std;

class Fish
{
public:
    Fish() { cout << "Fish: Constructed!" << endl; }
    ~Fish() { cout << "Fish: Destructed!" << endl; }

    void Swim() const { cout << "Fish swims in water" << endl; }
};

class Carp : public Fish
{
};

void MakeFishSwim(const unique_ptr<Fish>& inFish)
{
    inFish->Swim();
}

int main()
{
    unique_ptr<Fish> myCarp(new Carp); // note this
    MakeFishSwim(myCarp);

    return 0;
}
```

由于不涉及复制步骤，且 `makeFishSwim()` 以引用方式接受参数，因此不存在对象切割问题。另请注意变量 `myCarp` 的实例化语法。如果 `makeFishSwim()` 按值而非按引用接受参数，编译将失败，因为 `unique_ptr` 不支持拷贝构造函数，并可保护你免受对象切割错误。

- 3. `unique_ptr` 不允许复制或赋值。拷贝构造函数和拷贝赋值运算符被显式标记为已删除。

## Answers for Lesson 27

### Quiz

- 1. 使用 `ofstream` 仅向文件写入。

- 2. 你将使用 `cin.get()`。请参见清单 27.7。

- 3. 你不会，因为 `std::string` 包含文本信息，你可以继续使用默认模式（即文本模式）；无需使用二进制模式。

- 4. 以检查 `open()` 是否成功。如果失败，你可能希望显示错误并暂停文件处理。

### Exercises

- 1. 你打开了文件，但在使用流或关闭它之前，没有使用 `is_open()` 检查 `open()` 是否成功。

- 2. 你不能向 `ifstream` 插入数据，因为它专为输入而非输出设计，因此不支持流插入运算符（`<<`）。

## Answers for Lesson 28

### Quiz

- 1. 一个与其他类别无二的类，但专门作为其他异常类（例如 `bad_alloc`）的基类而创建。

- 2. `std::bad_alloc`。

- 3. 这是个坏主意，因为抛出异常的原因很可能是内存不足。

- 4. 使用相同的 `catch(std::exception& exp)`，它也可用于 `bad_alloc` 类型。

### Exercises

- 1. 永远不要在析构函数中抛出异常。

- 2. 你忘记使代码具有异常安全性；它缺少 try 和 catch 块。

- 3. 不要在 catch 块中分配内存！假设 try 中分配的数据已丢失，并继续进行损害控制。

## Answers for Lesson 29

### Quiz

- 1. 要使用概念，请使用 #include <concepts> 并启用特定于 C++20 的编译器设置。

- 2. 视图是具有常数时间复制、移动和赋值操作的范围的特例。所有视图都是范围，但并非所有范围都符合成为视图的标准。

- 3. 适配器。

### Exercises

- 1. 它无法编译，因为 DisplayView() 已被概念 ranges::view 约束，只能接受视图类型的参数，如下所示：

```cpp
template<ranges::view T>
void DisplayView(T& view)
{
    for (auto element : view)
        cout << element << ' ';
    cout << endl;
}
```

变量 nums 的类型是 vector<int>。它是一个范围，但不是视图。

- 2. 如果你希望 DisplayView() 能够处理 vector<int> 之类的集合/范围，则需要相应地修改控制概念（也许还要更改名称）：

```cpp
template<ranges::range T>
void DisplayRange(T& view)
{
    for (auto element : view)
        cout << element << ' ';
    cout << endl;
}
```

- 3. 该视图将结合 reverse、transform 和 take：

```
auto viewSquare3Rev = nums | views::reverse | views::take(3)
| views::transform([] (auto num) {return num * num; });
```

可运行的示例：

```
#include <ranges>
#include <vector>
#include <iostream>
using namespace std;
// concept ranges::view limits parameter type to view
// template<ranges::view T>
void DisplayView(T& view)
{
    for (auto element : view)
        cout << element << ' ';
    cout << endl;
}
int main()
{
    vector<int> nums {1, 5, 202, -99, 42, 50};
    auto viewAllElements = nums | std::views::all;
    cout << "View of all elements in the collection: ";
    DisplayView(viewAllElements);
    auto viewSquare3Rev = nums | views::reverse | views::take(3)
    | views::transform([] (auto num) {return num * num; });
    cout << "View square of numbers, ignoring first three: ";
    DisplayView(viewSquare3Rev);
    return 0;
}
```

## Answers for Lesson 30

### Exercise

- 1. 如果 `main()` 在清单 30.1 中未调用 `join()`，主线程可能会在工作线程之前终止。

## Answers for Lesson 31

### Exercise

- 1. 错误在于 AddNums() 未从模块导出，因此无法在 main() 中访问。使用关键字 export 修复该问题：

```
// module interface file Calculations.ixx
export module Calculations;
export int AddNums(int a, int b)
{
    return (a + b);
}
```

