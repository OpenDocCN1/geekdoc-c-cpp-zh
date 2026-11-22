# C++ 面向对象编程简化指南







![](img/c847567204fa5bd1eb37c1263c328704_0_0.png)










![](img/c847567204fa5bd1eb37c1263c328704_5_0.png)





## 前言

这本书《面向对象编程 C++ 简化教程》是一本全面的、实践指南性质的 C++ 编程指南，但并不假设你之前编程过。（当然，熟悉早期编程或其他结构化编程语言的人会更容易一些，可以快速浏览早期章节。）

很快，你将编写出充分利用 C++ 令人兴奋且强大的面向对象特性的复杂程序。你将从初学者开始，读完本书后，你将在 C++ 精通之路上迈出巨大的一步。我努力涵盖每一项 C++ 专业人士需要掌握的技术的基础知识。

我也着重强调了掌握 C++ 编程所需的新思维方式，因此即使是更传统编程语言的专家也能从本书中受益。我采用这种方法是因为试图将 C++ 强行套入旧编程语言的框架最终是自毁前程，如果你继续在旧范式中思考，就无法充分发挥其威力。

为了使本书更加实用，书中对大多数其他入门书籍所遗漏的重要主题进行了广泛讨论。有关对象的完整章节，包括使用 C++ 构建自己的对象的非平凡示例。在教授继承过程时，我向你介绍了根据继承图开发 C++ 代码。有一章关于输入-输出操纵符，向你展示了 C++ 中用于输入/输出控制的许多函数。在同一章中，我教你关于操纵符以及开发自己的操纵符的方法。有一章专门介绍 C++ 的各种新特性。还有一章关于异常处理。本书还通过“文件处理”章节介绍了如何保存文件信息。它还包含关于标准模板库和 String 类的章节，以及一章揭示 C++ 隐藏秘密的章节。本书还包含大量带有逐步解释的示例，对排序和搜索技术进行了广泛讨论，并提供了大量技巧和窍门。总之，与许多其他入门书籍不同，我不仅想向你介绍一个主题，而且会深入探讨，使你能够实际运用这些技术编写实用程序。

现在做个坦白：我最初的目标是将本书打造为“一站式资源”，但现实是，C++ 已经变得庞大且强大，任何一本书都无法做到这一点。尽管如此，如果你读完了本书，我真心相信你将有能力开始编写商业级质量的 C++ 程序！真正的精通需要更长时间。我努力提供可以带你进入下一个层次的建议。

## 本书的组织方式

本书内容分为 15 个章节（包括第 0 章）。每个章节都使用极度简化的程序编写和开发（第 1 章除外，它是各种编程方法的基础章节），以阐明 C++ 语言的核心概念。本书《面向对象编程 C++ 简化教程》专为编程领域的新手编写。在书中，你会发现大量程序，而不仅仅是代码片段，用以说明即使是基本概念。本书不假设你之前接触过 C++ 编程语言。它还包含一些可能对有经验的程序员有用的良好编程示例。书中给出的所有编程示例均在 Windows 和 DOS 下的 VC++ 编译器、Turbo C++ 3.0 和 Turbo C++ 4.5 编译器上进行了测试。

每个章节包含若干示例，用于解释理论概念和实际概念。每个章节后都有问题，用于测试学生的表现和记忆保留能力。

以下是各章节的简要描述：

### 第 0 章：涵盖编程方法论基础介绍和面向对象编程（OOP）介绍等主题，如结构化编程，通过它可以理解任何编程语言的基本元素（顺序结构、循环或迭代和决策结构）。本章还解释了基本方法（自底向上和自顶向下）以及面向对象编程的基本概念。它让程序员了解如何将任何编程语言分类为面向对象语言或基于对象的语言。

### 第 1 章：本章详细介绍了“面向对象设计与分析”的基本方面，涵盖了“Grady Booch 方法”及 OOAD 中使用的原则。它阐明了 OOAD 在软件开发生命周期中的位置。

### 第 2 章：本章解释了 C++ 语言的历史发展。本章还介绍了标记、变量、数据类型和 C++ 程序基本结构的初步概念。在同一章中，我解释了在 Turbo C++ 3.0、Turbo C++ 4.5 和 VC++ 上编译和执行 C++ 程序的方法。

### 第 3 章：本章向程序员介绍了 C++ 中使用的运算符的行为。在这里，我解释了 C 和 C++ 中都适用的大部分常见特性，因为正如我们所说，C++ 是 C 的超集，因此 C 中使用的运算符和表达式也必须在 C++ 中实现。

### 第 4 章：涵盖仅用于 C++ 而不用于 C 的运算符。在这里，我介绍了作用域解析运算符、引用变量、bool 数据类型等运算符。本章介绍了动态内存分配以及用于 C++ 中动态内存分配的 new 和 delete 运算符。

### 第 5 章：介绍了函数声明（原型）、main() 函数、递归入门。它还介绍了按引用调用和按地址调用的含义以及两者的区别。在这里，我还解释了内联函数和函数重载的功能。

### 第 6 章：介绍了 C++ 中使用的类和对象。在这里，我对结构体和类进行了比较，介绍了访问私有数据的方式，并对……给出了一个概念。




传递和返回对象。在本章中，我介绍了C++的一些非常关键的元素，如对象数组、友元函数、静态类成员和常量成员函数。所有这些概念在软件开发中都起着非常重要的作用。

### 第 7 章：本章介绍构造函数的行为。这里我展示了不同类型构造函数的作用，如默认构造函数、带参数的构造函数、拷贝构造函数。本章还介绍了动态构造函数和析构函数的概念。

### 第 8 章：本章为程序员提供重载C++中不同类型运算符的思路，如二元运算符、赋值运算符、一元运算符。还包括借助友元函数进行重载、重载任何运算符的规则以及类型转换的方法。

### 第 9 章：本章将讨论继承的概念，不同类型的继承，即单层继承、多层继承、多重继承、层次继承和混合继承。这里我还定义了与继承相关的不同可见性修饰符。继承中构造函数和析构函数的应用以及包含关系的概念也在同一章中定义。

### 第 10 章：本章介绍了实现对象指针、this指针、绑定方式等概念的方法，什么是虚函数以及如何使用虚函数，虚函数的规则。本章还对比了虚函数和纯虚函数。此外还包括对象切片和虚析构函数的基本概念。

### 第 11 章：这里我解释了C++流类的概念，以及C++中应用的格式化和非格式化输入输出操作，还有操纵符的概念。

### 第 12 章：本章介绍了如何在C++编程语言中处理文件，并向程序员介绍文件流的基本概念、打开和关闭文件的方式、在C++中打开文本文件的不同模式。本章还介绍了检查文件结束的方法。文件中的随机访问。在同一章中，我还介绍了命令行参数的初步概念，以及使用二进制模式和文件处理错误处理机制的方法。

### 第 13 章：涵盖模板编程的初步概念，即函数模板和类模板。

### 第 14 章：本章讨论异常处理机制的基本概念，如何借助类处理异常，如何重新抛出异常，如何捕获所有异常。

### 第 15 章：涵盖大纲中给出的所有实验。

### 附录1：介绍一些语言技术元素。

### 附录2：讨论技术面试中通常会问到的技术问题。

## 实现说明

本书使用的语言是C++标准中定义的“纯C++”。因此，示例应该可以在每个C++实现上运行。本书中的主要程序片段已使用多个C++实现进行了测试。使用仅最近被采纳到C++中的特性的示例并非在每个实现上都能编译。然而，我认为没有必要提及哪些实现无法编译哪些示例。此类信息很快就会过时，因为实现者正在努力确保他们的实现能正确接受每个C++特性。

## 给C程序员的建议

一个人对C了解得越多，就越难避免用C风格编写C++，从而失去C++的一些潜在优势。请参阅附录B，其中描述了C和C++之间的区别。以下是C++比C有更好做法的几个方面的指引：

- 1. 在C++中，宏几乎从不需要。使用const或enum定义常量，使用inline避免函数调用开销，使用模板指定函数和类型族，使用命名空间避免名称冲突。
- 2. 在需要变量之前不要声明它，以便能立即初始化。声明可以出现在语句可以出现的任何地方，包括for语句初始化器和条件中。
- 3. 不要使用malloc()。new运算符能更好地完成同样的工作，而不要使用realloc()，尝试使用vector。
- 4. 尽量避免使用void *、指针运算、联合体和强制类型转换，除非在某个函数或类的实现深处。在大多数情况下，强制类型转换表明存在设计错误。如果必须使用显式类型转换，尝试使用“新式强制转换”来更精确地说明你想要做什么。
- 5. 尽量减少数组和C风格字符串的使用。C++标准库的string和vector类通常可以用来简化编程，相比于传统的C风格。一般来说，尽量不要自己构建标准库已经提供的东西。

为了遵循C链接约定，C++函数必须声明为具有C链接。最重要的是，试着将程序视为一组以类和对象表示的交互概念，而不是一堆由函数操作其位的数据结构。

## 给C++程序员的建议

如今，许多人已经使用C++十年了。更多人在单一环境中使用C++，并学会了忍受早期编译器和第一代库所施加的限制。通常，有经验的C++程序员多年来未能注意到的，不是新特性的引入本身，而是特性之间关系的变化，这些变化使得根本性的新编程技术成为可能。换句话说，你最初学习C++时没想到的，或者曾觉得不切实际的东西，今天可能是一种更好的方法。只有通过重新审视基础才能发现这一点。

按顺序阅读各章。如果你已经知道某一章的内容，可以花几分钟读完。如果你不知道，你会学到一些意想不到的东西。编写这本书时我学到了不少东西，我怀疑几乎没有哪个C++程序员知道这里介绍的每个特性和技术。此外，要想很好地使用这门语言，你需要一种能对特性和技术集合带来秩序的视角。通过本书的组织和示例，本书提供了这样的视角。

## 练习

练习位于各章末尾。练习主要是编写程序类型。始终编写足够的代码，使解决方案能够编译并运行至少几个测试用例。练习的难度差异很大，因此它们标记了难度估计。该标度是指数级的，因此如果一个练习让你花十分钟，它可能需要一小时，也可能需要一天。编写和测试程序所需的时间更多取决于你的经验，而不是练习本身。如果你首先需要熟悉新的计算机系统才能运行，一个练习可能需要一天。另一方面，一个练习可能由碰巧手头有合适程序集合的人在一小时内完成。

任何关于C语言编程的书都可以作为一些入门章节额外练习的来源。任何关于数据结构和算法的书都可以作为一些中间章节练习的来源，用于形成算法。

## 致谢

首先，我要感谢“BABA VISNATH”在编写本书过程中的持续祝福。像这样的研究理解从来不是单个人努力的结果，而是许多直接或间接帮助我完成本书的人留下的印记。如果我不向所有为使本书具有教育性、有效性和趣味性而提供真诚建议的人表示感谢，我就失职了。我要感谢我的父亲Dr. V. N. Pandey，我的母亲Smt. Madhuri Pandey，我的姐妹Ms. Anjana Pandey、Ms. Ranjana Pandey，以及我的兄弟Mr. Man Mohan Pandey。

我非常荣幸地向Prof. RR Sedamkar（MPSTME副院长）表达我衷心的感谢，感谢他在本书编写期间提供的帮助和指导。

我也要感谢我的众多学生，他们的概念性问题始终帮助我深入探讨学科内容。

我感谢MPSTME、NMIMS大学的所有员工，特别是Mr. Bharat Thodji和Mr. Mahendra Joshi，他们在本书编写期间支持了我所有类型的实验室活动。

我怎么能忘记我的好朋友讲师Shreedhar Desmukh，他在编写本书的大部分时间里都支持了我？我也感谢Shirpur的MPSTME图书管理员Mr. Anand Gawdekar，他及时提供了每一本好书。
—作者




## 《本书的主要特点》

- (a) 对OOP概念的清晰解释。
- (b) 简要介绍C语言特性。
- (c) 侧重于C++的新特性。
- (d) 重载了几乎所有类型的运算符。
- (e) 12个关于类型转换的完整解释程序。
- (f) 深入探讨虚函数。
- (g) 涵盖高级特性。
- (h) 详细介绍异常处理和模板。
- (i) 超过600个详细解释的程序。
- (j) 大量可供尝试的练习。
- (k) 文件处理的详细描述，包含40多个详细解释的程序。

## 实验列表

### 面向对象编程实验

- 1. 演示函数重载特性的程序。
- 2. 演示各种运算符重载的程序：
  - 例如：二元运算符、一元运算符、new和delete运算符等。
- 3. 演示以下函数用法的程序：
  - (a) 友元函数 (b) 内联函数
  - (c) 静态成员函数 (d) 带默认参数的函数。
- 4. 创建单链表和双链表并执行插入和删除操作的程序。使用自引用类、new和delete运算符。
- 5. 演示析构函数和各种构造函数用法的程序（无参数、默认构造函数、带参数的构造函数、拷贝构造函数等）。
- 6. 演示各种继承形式的程序：
  - 例如：单继承、多重继承、多层继承、层次继承等。
- 7. 编写一个以student为抽象类的程序，并从student类派生出Engg、Science、Medical等多个派生类。创建它们的对象并进行处理。
- 8. 编写一个演示虚函数用法的程序。
- 9. 编写一个演示虚基类用法的程序。
- 10. 编写一个使用以下排序方法对元素进行升序排序的程序。
  - 注意：使用函数模板
  - (a) 冒泡排序 (b) 选择排序 (c) 快速排序。
- 11. 编写一个演示类模板用法的程序：
  - 例如：(a) 栈类 (b) 队列类。
- 12. 编写演示文件处理操作的程序：
  - 例如：(a) 复制文本文件 (b) 显示文件内容等。
- 13. 编写演示控制台I/O操作的程序。
- 14. 编写演示异常处理方式的程序（例如：除以零、栈上溢和下溢等）。

## OOP简介

### 结构化程序设计

结构化程序设计（有时也称为模块化程序设计）是过程化程序设计的一个子集，它在所编写的程序中强制执行逻辑结构，以使程序更高效、更易于理解和修改。结构化程序设计经常采用自顶向下的设计模式，开发人员将整体程序结构映射为独立的子部分。定义的函数或一组相似函数在单独的模块中编写，并可在其他程序中重用。模块单独测试后，再与其他模块集成到整体程序结构中。程序流遵循简单的层次模型，使用“for”、“repeat”和“while”等循环结构。不鼓励使用“Go To”语句。

结构化程序设计最初由Corrado Bohm和Giuseppe Jacopini提出。这两位数学家证明，任何计算机程序都可以仅用三种结构来编写：判断、顺序和循环。

程序员应将较大的代码块分解为足够短的子程序（函数、过程、方法、块或其他），以便易于理解。一般来说，程序应使用局部变量，并按值或引用传递参数。这些技术有助于使孤立的小代码片段更容易一次性理解整个程序。PASCAL、Ada、C是结构化程序设计语言的一些示例。

### 顺序结构

顺序结构由单个入口和单个出口语句组成，即形成顺序流。

图1. 顺序结构的实现。

### 循环或迭代结构

循环由多个顺序语句组成，这些语句根据条件执行。

图2. 循环或迭代结构的实现。

### 判断结构

它由一个条件组成，该条件可能为真或假。根据条件为真或假，会采取并执行不同的分支。

图3. 判断结构的实现。

## 过程化程序设计

过程化程序设计是一种基于过程调用概念的编程范式。过程也称为例程、子程序、方法或函数；它们仅包含一系列要执行的计算步骤。任何给定的过程都可以在程序执行过程中的任何点被调用，包括由其他过程或自身调用。特别是在大型复杂程序中，模块化通常是可取的。可以使用具有严格定义的输入和输出通道的过程来实现，并且通常还有关于允许或预期的输入和输出类型的清晰规则。输入通常以参数的形式在语法上指定，输出作为返回值传递。

要被视为过程化语言，编程语言应通过具有过程的显式概念和定义过程的语法来支持过程化程序设计。理想情况下，它应支持指定参数类型、局部变量、递归过程调用以及在单独构建的程序构造中使用过程。它还可以支持区分输入参数和输出参数。

C、ALGOL是过程化程序设计语言的经典示例。

## 面向过程程序设计的特点

- (a) 采用自顶向下的方法。
- (b) 数据的重要性低于函数。
- (c) 由于函数共享全局数据，数据存在脆弱性。
- (d) 函数操作全局数据而不让其他函数知道。
- (e) 大型程序被分解为小模块。
- (f) 算法首先被设计，而不考虑细微细节。

## 编程方法论

![](img/c847567204fa5bd1eb37c1263c328704_22_0.png)

图4. 编程的不同方法。

## 1. 自底向上和自顶向下方法

任何问题都可以用两种方式处理，即自顶向下或自底向上。这里给出一个简单示例来说明概念。对数字数组进行排序涉及以下内容：

- (a) 比较
- (b) 交换。

在顶层，必须制定一个算法来使用上述操作执行排序。一旦算法确定，就会制定比较和交换的算法，然后再实现整个算法。因此，在这种方法中，人们从顶层开始，最初不考虑实现的细微细节。

自底向上方法正好相反。首先执行较低级别的任务，然后将它们集成以提供解决方案。在这种方法中，先执行较低级别的结构。在这里，会先制定交换和比较的算法，然后再制定整个问题的算法。

无论如何，将问题分解为小任务然后解决每个任务即可提供解决方案。因此，必须采用自顶向下或自底向上方法论将问题分解为更小的模块然后解决。在自顶向下方法论中，在深入细节之前定义整体结构，但在自底向上方法中，先详细处理细节，然后再定义整体结构。

## 关于自底向上方法的要点

- 1. 在自底向上设计中，系统的各个部分被详细指定。然后将这些部分链接在一起形成更大的组件，这些组件又被链接，直到形成完整的系统。
- 2. 自底向上设计产生的程序更小、更灵活。较短的程序不必分解为许多组件，组件越少，程序就越容易读取或修改。
- 3. 自底向上设计促进代码重用。当你编写两个或多个程序时，为第一个程序编写的许多实用程序在后续程序中也会有用。这就是为什么代码重用是自底向上方法的主要优点之一。
- 4. 自底向上设计使程序更易于阅读。
- 5. 自底向上工作有助于澄清你对程序设计的想法。
- 6. 自底向上编程可能允许你进行单元测试，但在系统大部分集成之前，无法将系统作为一个整体进行测试，这通常会导致项目后期出现编译问题。
- 7. 使用这种方法的编程示例是C++和Java。

## 关于自顶向下方法的要点

- 1. 在自顶向下模型中，制定系统的概览，而不深入其任何部分的细节。然后通过更详细地设计每个部分来对其进行细化。
- 2. 每个新部分随后可以再次细化，以更多细节定义它，直到整个规范足够详细以验证模型。





- 3. 自顶向下方法强调规划和对系统的全面理解。其固有之处在于，在至少系统某部分的设计中达到足够详细程度之前，无法开始编码。
- 4. 自顶向下编程是一种编程风格，是传统过程式语言的主流，其中设计从指定复杂部分开始，然后将其分割为逐渐更小的部分。
- 5. 使用自顶向下方法编写程序的技术是编写一个已编码的主过程；程序即可完成。
- 6. 自顶向下编程可能会使测试复杂化，因为在项目接近结束之前，甚至不会存在任何可执行内容。
- 7. 使用这种方法的编程示例是 C 和 Pascal。

## 面向对象编程

在计算机科学中，面向对象编程（OOP，简称）是一种计算机编程范式。

面向对象编程背后的理念是，计算机程序可以被视为由相互作用的单个单元或对象的集合组成，这与传统观点不同，传统观点认为程序可以被视为函数的集合，或者仅仅是给计算机的一系列指令。每个对象都能够接收消息、处理数据并向其他对象发送消息。每个对象可以被视为具有明确角色或责任的独立小机器或参与者。为了使一种语言充当面向对象编程语言，它必须支持三种面向对象特性：

- 1. 多态性。
- 2. 继承。
- 3. 封装。

它们合称为 PIE 原则。

![](img/c847567204fa5bd1eb37c1263c328704_24_0.png)

图 5 展示了 PIE 原则。

## OOP 的基本概念

以下基本概念应用于面向对象编程语言中：

- 1. 类和对象
- 2. 封装
- 3. 抽象
- 4. 数据隐藏
- 5. 多态性
- 6. 继承
- 7. 动态绑定
- 8. 消息传递。

### 1. 类和对象

类被称为封装的基本单元。它是构成面向对象编程基础的函数代码和数据的集合。类是一种抽象数据类型（ADT），即，类定义仅提供逻辑抽象。类中定义的数据和函数只有在创建类类型的变量时才会“活”过来。类类型的变量称为对象，它具有物理存在，也称为类的实例。从一个类可以创建多个对象。每个对象都有类中定义的类似数据集，并可以使用类中定义的函数来操作数据。

例如：我们可以创建一个名为 car 的类，它具有公司、型号、制造年份、燃料类型等属性，并可能具有 acceleration()、brake() 等操作。

对象是 C++ 程序中的基本运行时实体。所有对象都是类的实例。根据类的类型，对象可以表示人、手机、椅子、学生、员工、书籍、讲师、演讲者、汽车、车辆或我们日常生活中看到的任何事物。对象的状态由其在特定实例中拥有的数据值决定。对象占用内存空间，所有对象共享在创建类时定义的同一组数据项。两个对象可以通过传递消息的函数相互通信。

- 通俗地说：
  - 动物可以被视为一个类，而狮子、老虎、大象、狼、牛等是它的对象。
  - 鸟类可以被视为一个类，而麻雀、鹰、隼、鸽子等是它的对象。
  - 音乐家可以被视为一个类，而 Himesh Reshammiya、Anu Malik、Jatin-Lalit 是它的对象。

### 2. 封装

封装是将函数和数据绑定在一起的机制，这种紧凑形式称为类。数据和函数可以是私有或公有。私有数据/函数只能在类内部访问。公有数据/代码可以在类外部访问。使用封装可以在实现层面隐藏复杂性。将函数代码和数据链接在一起会产生对象，对象是类类型的变量。

### 3. 抽象

抽象是一种机制，用于仅表示重要的基本特征并隐藏不重要的细节。要做出良好的抽象，我们需要对将使用 OOP 原则实现的问题领域有扎实的了解。作为抽象的示例，考虑一个 Vehicle 类。当我们创建 Vehicle 类时，可以决定将哪些函数代码和数据放入类中，例如车辆名称、车轮数量、燃料类型、车辆类型等，以及换挡、车辆加速/减速等函数。此时，我们不关心车辆如何工作，例如加速、换挡如何进行。我们也不关心将车辆的更多部分作为类的一部分，例如型号、车辆颜色等。

### 4. 数据隐藏

数据隐藏将数据对用户的外部访问隐藏起来。在 OOP 语言中，我们有 private、protected 等特殊关键字来隐藏数据。

### 5. 多态性

如果我们拆分 Polymorphism 这个词，会得到“Poly”表示多，“Morphism”表示形式。

![](img/c847567204fa5bd1eb37c1263c328704_26_0.png)

图 6。

因此，多态性意味着不止一种形式。因此，多态性为实体以多种形式表现提供了一种方式。不止一种形式。通俗地说，多态性的一个绝佳例子是印度神话中的克里希纳神。从程序员的角度来看，多态性意味着“一个接口，多种方法”。

这是一种属性，允许一个接口控制对一般动作类的访问。例如，我们想要找出三个数字中的最大值；无论我们传递什么类型的输入，即整数、浮点数等。由于多态性，我们可以定义名为 max3 的同一函数的三个版本。这个函数的每个版本都采用相同类型的 3 个参数，即一个版本的 max3 采用 3 个整数类型的参数，另一个采用 3 个 double 类型的参数，依此类推。编译器会根据传递给函数 max3 的数据类型自动选择正确的函数版本。这也被称为函数多态性或函数重载。

多态性的类型：多态性分为两种类型，如下所示：

- 1. 编译时多态性。
- 2. 运行时多态性。

### 6. 继承

继承是从早先存在的类派生新类的机制。继承提供了面向对象编程中可重用性的基本思想。新类继承旧类的特性。旧类和新类被称为（成对给出）基类-派生类、父类-子类、超类-子类。

![](img/c847567204fa5bd1eb37c1263c328704_26_1.png)

图 7. 继承演示。

继承支持分类的概念。在分类中，我们可以形成不同类的层次结构，每个类除了某些共同属性外，还具有一些特殊特征。通过分类，一个类只需要定义使其在其类中独特的那些特性。

### 示例

- 1. 作为层次结构中最顶层的示例，我们可以有一个 **车辆类**。车辆的所有共同特征都可以放在这个类中。从中，我们可以派生一个新类，例如 **two_wheeler**，它仅包含两轮车特有的特征。

![](img/c847567204fa5bd1eb37c1263c328704_27_0.png)

- 2. 作为另一个示例，我们可以将 **工程学院** 作为顶层类及其子类：其各个系，如 **计算机系**、**电子系**、**电气系** 等。同样，工程学院可以将其父类设为其所属的 **大学**。

### 7. 动态绑定

绑定意味着链接。它是函数定义与函数调用的链接。

- 1. 如果将函数调用链接到函数定义（即控制需要转移的位置）在编译时完成，则称为静态绑定。
- 2. 当链接被推迟到运行时或在程序执行期间完成时，这种链接称为动态绑定。响应函数调用将调用哪个函数是在程序执行时确定的。

### 8. 消息传递

在 C++ 中，对象通过相互传递消息进行通信。消息包含成员函数的名称和要传递的参数。在消息传递中，如下所示：object.method(parameters)。

这里的消息传递是指对象调用方法并传递参数。消息传递无非就是调用类的方法并发送参数。该方法随后会响应消息而执行。

## OOP 的特点

- 1. 程序被分为类和函数。
- 2. 数据被隐藏，不能被外部函数访问。
- 3. 使用继承提供了代码的可重用性。





- 4. 新函数和数据项可以轻松添加。
- 5. 数据比函数更受重视。
- 6. 遵循自底向上的方法。
- 7. 数据和函数被绑定在一个称为类的单元中。
- 8. 对象通过以函数形式发送消息相互通信。

## 面向对象编程的优势

- 1. 就继承而言，代码可重用。
- 2. 面向对象系统可以轻松地从一个平台升级到另一个平台。
- 3. 复杂项目可以轻松地分解为小的代码函数。
- 4. 抽象和封装原则使程序员能够构建安全的程序。
- 5. 软件复杂度降低。
- 6. 数据隐藏原则帮助程序员设计和开发安全的程序。
- 7. 软件的快速开发可以在短时间内完成。
- 8. 同一个类的多个实例可以共存而互不干扰。

## 面向对象语言

一些最流行的面向对象编程语言是：

- 1. C++
- 2. Java。
- 3. Smalltalk
- 4. Eiffel。
- 5. Ruby
- 6. Delphi
- 7. Charm++
- 8. Simula。

## 基于对象的语言

只涉及类和对象且不具有继承、多态、封装等特性（不满足 PIE 原则）的语言称为基于对象的语言。在这类语言中，我们可以创建类和对象并与之协作。它们通常拥有大量各种类型的内置对象。一些基于对象的语言包括 JavaScript、Visual Basic 等。

## 面向对象设计简介

### 1.1 简介

目的是介绍实际的想法，而不是给出严格和精确的定义。面向对象是一种系统建模技术。它提供了一些非常适合此目的的概念。这里的“系统”一词用于广义，可以是专用软件系统，也可以是更广泛语境下的系统（例如，集成软件和硬件系统或一个组织）。

以面向对象为基础，我们将系统建模为相互交互的一系列对象。因此，无论建模的是哪种类型的系统，我们都将其内容视为一系列以某种方式与我们周围环境相关的对象。例如，它由人、树、汽车、城镇和房屋等对象组成，这些对象以某种方式相互关联。因此，对象所建模的内容取决于我们希望用对象模型表示什么。我们周围环境的另一个模型可能由税收、政府和政治等对象组成。因此，我们在模型中包含的对象取决于对象模型要表示的内容。

人们以对象的方式看待自己的环境。因此，在设计模型时，以同样的方式思考很简单。使用面向对象技术设计的模型通常易于理解，因为它可以直接与现实相关联。因此，使用这种设计方法，现实与模型之间只会存在很小的语义差距。

使用面向对象方法设计的系统最突出的特点如下：

- 1. 由于系统与现实之间的语义差距很小，因此更容易理解系统。
- 2. 对模型的修改往往是局部的，因为它们通常源于由单个对象表示的单个项目。

本简介仅是一个概述，与所使用的编程语言和开发方法无关。我们不会给出任何精确和正式的概念定义，但希望为您提供对这些概念的良好理解。我们将使用面向对象环境中最常用的概念和含义。

### 1.2 对象

我们将描述的现实涉及执行某些活动的许多人。我们的任务是尝试建模这个系统。我们将看到，构建一个模拟这种现实的模型是非常自然的。（在此描述中，我们使用“人”和“对象”表示同一事物；我们实际上是指代表人的对象。与往常一样，应小心区分现实与模型。）

“对象”一词被滥用，几乎在所有语境中都被使用。我们所说的对象是指能够保存状态（信息）并提供多种操作（行为）来检查或影响该状态的实体。

对象由多种操作和一个状态来描述，状态会记住这些操作的效果。

面向对象模型由多个对象组成；这些是被建模系统的明确划分的部分。对象通常对应于现实世界中的实体对象，例如发票、汽车或手机。每个对象包含单独的信息（例如，汽车有其注册号）。

### 1.3 类与实例

在我们构建的系统中，将有许多相互通信的对象。其中一些对象将具有共同特征，我们可以根据这些特征对对象进行分组。当我们查看示例中的对象时，会发现所有三个人都有相似的行为和信息结构。这些对象具有相同的模具或模板。这样的组代表一个类。因此，为了描述所有具有相似行为和信息结构的对象，我们可以识别并描述一个类来表示这些对象。

类是一种定义、模板或模具，用于创建新对象，因此是对多个对象共同特征的描述。构成某个类的对象共享此模板。例如，我们可以看看这本书。你手中拿着的书是这本书的一个实例。出版社中的书籍描述代表了类，实例可以从此类中创建。

- 类表示多个对象的模板，并
- 描述这些对象的内部结构。
- 同一类的对象具有相同的定义，包括
- 它们的操作和信息结构。

类有时被称为对象的类型。但是，类型和类并不是同一回事。如上所述，抽象数据类型是一组操作的定义。类型定义是你可以对类型进行的操作。类不仅仅如此。你还可以查看类内部，例如，查看其信息结构。因此，我们更愿意将类视为类型的一种（可能有多种）具体实现。

使用类概念，我们可以将某些特征与一整组对象关联起来，我们可以将类视为一种抽象，描述构成类的对象的所有共同特征。

在面向对象系统中，每个对象都属于一个类。属于某个类的对象称为该类的实例。因此，我们经常将对象和实例作为同义词使用。

实例是从类创建的对象。类描述了实例的（行为和信息）结构，而实例的当前状态由对实例执行的操作定义。

### 1.4 多态性

从类创建的实例将共同为我们提供希望建模的动态行为。正是当这些实例开始相互通信时，系统的行为才会执行。一个实例可能知道可以向其发送刺激的其他实例。如果一个实例向另一个实例发送刺激，但不需要知道接收实例属于哪个类，我们就说我们拥有多态性。多态性意味着，至少在面向对象的语境中，发送实例不需要知道接收实例的类，并且该类可以是任何类。多态性意味着刺激的发送者：

- 不需要知道接收实例的类。
- 接收实例可以属于任意类。

### 1.5 继承

如果类 B 继承类 A，那么类 A 中描述的操作和信息结构都将成为类 B 的一部分。

通过继承，我们可以展示类之间的相似性，并将这些相似性描述在其他类可以继承的类中。因此，我们可以重用通用描述。继承因此常被提倡为软件行业中重用的核心思想。但是，尽管继承在正确使用时是许多语境（包括重用）中非常有用的机制，但它并不是重用的先决条件。

### 1.6 面向对象分析

面向对象分析的目的，与所有其他分析一样，是获得对应用程序的理解：一种仅取决于系统功能需求的理解。

面向对象分析包含以下活动（顺序不一定）：

- 寻找对象。
- 组织对象。
- 描述对象如何交互。
- 定义对象的操作。
- 内部定义对象。





### 1.7 寻找对象

对象可以作为应用领域中自然出现的条目来找到。目标是找到基本对象，这些对象在系统整个生命周期中都应保持基本。稳定性也取决于这样一个事实：修改通常从其中一些项目开始，因此是局部的。例如，在控制水箱的应用中，典型的对象将包括所含水、调节器、阀门和水箱。

### 1.8 概念建模

自20世纪70年代出现以来，它已在多种不同的上下文中使用；例如，信息管理系统分析和组织理论。目标是创建要分析的系统或组织的模型。概念建模的概念常被用作数据建模的同义词，并常与结构化和数据库的使用一起讨论。

### 1.9 需求模型

首先进行的转换是从需求规格说明到需求模型。需求模型包括：
- (a) 用例模型。
- (b) 接口描述。
- (c) 问题域模型。

用例模型使用参与者和用例。这些概念只是辅助手段，用于定义系统外部存在的内容（参与者）以及系统应执行的内容（用例）。

### 1.10 分析模型

我们已经看到，需求模型旨在定义系统的局限性并指定其行为。当需求模型已开发并得到系统用户或所有者批准后，我们可以开始开发实际系统。

这始于分析模型的开发。该模型旨在独立于实际实现环境来构建系统。这意味着我们关注系统的逻辑结构。正是在这里，我们定义了稳定、健壮、可维护且可扩展的结构。

### 1.11 设计模型

在构建过程中，我们同时使用分析模型和需求模型来构建系统。首先，我们创建一个设计模型，它是对分析模型的细化和形式化。

设计强调满足需求的概念解决方案，而不是其实现。例如，数据库架构和软件对象的描述。最终，设计可以实现。与分析一样，该术语最好加以限定，例如对象设计或数据库设计。分析和设计已被概括为“做正确的事（分析）”和“把事情做对（设计）”。

### 1.12 实现模型

实现模型由带注释的源代码组成。信息空间是编程语言使用的空间。请注意，我们不要求使用面向对象编程语言；该技术可以与任何编程语言一起使用，以获得系统的面向对象结构。但是，面向对象编程语言是可取的，因为所有基本概念都可以轻松映射到语言构造中。

### 1.13 测试模型

测试模型是系统开发中开发的最后一个模型。简单来说，它描述了测试的结果。测试中的基本概念主要是测试规格说明和测试结果。

#### 1.13.1 分析

分析强调对问题和需求的调查，而不是解决方案。例如，如果需要一个新的计算机化图书馆信息系统，它将如何使用？
“分析”是一个广义术语，最好加以限定，例如需求分析（对需求的调查）或对象分析（对领域对象的调查）。

#### 1.13.2 分析中做什么？

分析中开发了两个不同的模型，即需求模型和分析模型。真正的基础是需求规格说明和与潜在用户的讨论。例如，系统控制一种用于可回收瓶子、罐头和箱子（在欧洲用于装几个瓶子）的回收机。

#### 1.13.3 为什么要有构建过程？

我们在构建阶段基于分析期间创建的分析模型和需求模型来构建系统。构建过程持续到编码完成并且代码单元经过测试。构建包括设计和实现。

### 1.14 面向对象分析与设计

面向对象技术建立在坚实的工程基础之上，其元素我们统称为对象模型。对象模型涵盖抽象、封装、模块化、层次、类型、并发和持久性的原则。关于对象模型重要的是，这些元素以协同的方式结合在一起。

毫无疑问，面向对象分析与设计与传统的结构化设计方法有根本的不同。它要求以不同的方式思考分解，并产生在很大程度上超出结构化设计文化范围的软件架构。这些差异源于这样一个事实：结构化设计方法建立在结构化编程之上，而面向对象设计建立在面向对象编程之上。面向对象编程对不同的人意味着不同的事情。

### 1.15 对象模型的演变

当我们回顾软件工程相对简短却多彩的历史时，编程语言的代际更替跃然眼前。我们不禁注意到两种广泛的趋势。关注点从“小型编程”转向“大型编程”。高阶编程语言的演变。

#### 1.15.1 对象模型的基础

结构化设计方法演变出来，以指导那些试图使用算法作为基本构建块来构建复杂系统的开发人员。同样，面向对象设计方法也已演变，以帮助开发人员利用面向对象和面向对象编程语言的表达能力，使用类和对象作为基本构建块。

因此，面向对象分析与设计代表了一种演进式发展，而非革命式发展；它并不与过去的进步决裂，而是建立在经过验证的进步之上。不幸的是，当今大多数程序员在正式和非正式培训中只学习了结构化设计的原则。

### 1.16 面向对象编程

面向对象编程是一种实现方法，其中程序被组织为协作的对象集合，每个对象代表某个类的实例，而这些类都是通过继承关系联合在一起的类层次结构的成员。

面向对象编程使用对象，而不是算法，作为其基本的逻辑构建块。每个对象都是某个类的实例。类通过继承关系相互关联。一个程序可能看起来是面向对象的，但如果缺少其中任何元素，它就不是面向对象程序。

它支持作为数据抽象的对象，具有命名操作的接口和隐藏的局部状态。
- (a) 对象具有关联的类型（类）。
- (b) 类型（类）可以从超类型（超类）继承属性。

### 1.17 面向对象设计

面向对象设计是一种设计方法，涵盖面向对象分解的过程，以及用于描述正在设计的系统的逻辑和物理以及静态和动态模型的表示法。

该定义有两个重要部分：
- 1. 面向对象设计导致面向对象分解。
- 2. 它使用不同的表示法来表达系统逻辑和物理设计的不同模型，此外还包括系统的静态和动态方面。

### 1.18 面向对象分析

面向对象分析是一种分析方法，它从问题域词汇中发现的类和对象的角度来审查需求。

OOA、OOD和OOP之间有什么关系？基本上，面向对象分析的产品作为我们可以开始面向对象设计的模型；然后，面向对象设计的产品可以用作蓝图，使用面向对象编程方法完全实现一个系统。

### 1.19 对象模型的元素

- 过程导向的算法。
- 面向对象的类和对象。
- 逻辑导向的目标，通常以谓词演算表示。
- 规则导向的如果-那么规则。
- 约束导向的不变关系。

每种编程风格都基于其自身的概念框架。每种都需要不同的思维模式，不同的思考问题的方式。对于所有面向对象的事物，概念框架都是对象模型。

其模型有四个主要元素：
- (a) 抽象
- (b) 封装
- (c) 模块化
- (d) 层次。

对象模型有三个次要元素：
- (i) 类型
- (ii) 并发
- (iii) 持久性。

面向对象分析与设计可能是我们今天唯一可用于应对非常大型系统固有复杂性的方法。然而，公平地说，面向对象开发在某些领域可能不宜采用，这并非出于任何技术原因，而是出于非技术原因，例如缺乏经过适当培训的员工或良好的开发环境。





### 1.20 THE ROLE OF OOAD IN THE SOFTWARE LIFE CYCLE

### 1.20 OOAD在软件生命周期中的作用

To understand what's right and wrong with OOAD, you need to know where OO methodologies fit into the software life cycle. These methodologies do not replace traditional approaches (such as data flow, process flow, and state transition diagrams); they are important new additions to the toolkit.

要理解OOAD的优劣，你需要知道OO方法论在软件生命周期中的位置。这些方法论并不取代传统方法（如数据流、过程流和状态转换图）；它们是工具箱中重要的新增内容。

According to Donald Firesmith in his book Dictionary of Object Technology (SIGS Books, 1995), analysis is "the development activity consisting of the discovery, modeling, specification and evaluation of requirements," while OO analysis is "the discovery, analysis and specification of requirements in terms of objects with identity that encapsulate properties and operations, message passing, classes, inheritance, polymorphism and dynamic binding." Firesmith also states that OO design is "the design of an application in terms of objects, classes, clusters, frameworks and their interactions."

根据唐纳德·费尔斯密斯在其著作《对象技术词典》（SIGS Books, 1995）中所述，分析是“包含需求发现、建模、规格说明和评估的开发活动”，而OO分析是“以封装属性和操作、消息传递、类、继承、多态和动态绑定的对象为术语来发现、分析和规格说明需求”。费尔斯密斯还指出，OO设计是“以对象、类、簇、框架及其交互为术语来设计应用程序”。

In comparing the definition of traditional analysis with that of OOAD, the only aspect that is really new is thinking of the world or the problem in terms of objects and object classes. A class is any uniquely identified abstraction (that is, model) of a set of logically related instances that share the same or similar characteristics. An object is any abstraction that models a single thing, and the term "object" is synonymous with instance. Classes have attributes and methods. For an object class named Customer, attributes might be Name and Address, and methods might be Add, Update, Delete, and Validate. The class definition defines the Customer class attributes and methods, and a real customer such as "XYZ Corp." is an instance of the class. If you have different kinds of customers, such as residential customers and commercial customers, you can create two new classes of customers that are descendants of the Customer class. These descendants use inheritance to gain access to all of the Customer class attributes and methods, but can override any of the ancestor attributes and methods, as well as contain any required new attributes and methods.

在将传统分析的定义与OOAD的定义进行比较时，真正新的方面仅仅是用对象和对象类来思考世界或问题。类是逻辑相关且共享相同或相似特征的一组实例的任何唯一标识的抽象（即模型）。对象是模拟单个事物的任何抽象，术语“对象”与实例同义。类具有属性和方法。对于名为Customer的对象类，属性可能是Name和Address，方法可能是Add、Update、Delete和Validate。类定义定义了Customer类的属性和方法，而真实客户（如“XYZ Corp.”）是类的一个实例。如果你有不同种类的客户，例如住宅客户和商业客户，可以创建两个作为Customer类后代的新客户类。这些后代使用继承来访问Customer类的所有属性和方法，但可以覆盖任何祖先属性和方法，并包含任何所需的新属性和方法。

There are three types of relationships between classes: inheritance, aggregation, and association. Inheritance (also referred to as generalization/specialization) is usually identified by the phrase "is a kind of." For example, Student and Faculty are both a kind of Person and are therefore inherited from the Person class. Aggregation is identified by the phrase "is a part of," as with a product that contains parts. If neither of the first two relationships applies, but the objects are clearly related (for example, an employee is associated with a company), then the relationship is association.

类之间有三种关系：继承、聚合和关联。继承（也称为泛化/特化）通常由“是一种”这一短语来识别。例如，Student和Faculty都是Person的一种，因此从Person类继承。聚合由“是一部分”这一短语来识别，例如包含零件的产品。如果前两种关系都不适用，但对象明显相关（例如，员工与公司相关联），则该关系为关联。

An abstract class is a class that has no instances, and is used only for inheritance. A concrete class is a class that can be instantiated, that is, that can have direct instances.

抽象类是没有实例且仅用于继承的类。具体类是可以实例化的类，即可以有直接实例的类。

All of the major OOAD methodologies have a similar basic view of objects, classes, inheritance, and relationships. The drawing notation is slightly different in each; the real differences in the methodologies are more subtle.

所有主要的OOAD方法论对对象、类、继承和关系都有相似的基本看法。每种方法论的绘制符号略有不同；方法论之间的真正差异更为微妙。

When you're choosing a methodology, it is important to consider not only the methodology's features, but also the cost of using it, the types of problems to which it is best suited, its limitations, and the training available. When used in typical initial attempts to develop client/server applications using OOAD methodologies, all of the methodologies suffer from the same basic flaws:

在选择方法论时，不仅要考虑方法论的特性，还要考虑使用成本、最适合解决的问题类型、其局限性以及可用的培训。在使用OOAD方法论进行典型的客户端/服务器应用程序初次开发尝试时，所有方法论都存在相同的基本缺陷：

- 1. An overemphasis on the OO approaches in general, even though another approach might be better for some parts of the problem.
- 1. 过分强调一般的OO方法，即使另一种方法可能对问题的某些部分更好。
- 2. An overemphasis on the problem domain object model during the analysis phase.
- 2. 在分析阶段过分强调问题领域对象模型。
- 3. Analysis diagrams and output formats that end users may find difficult to understand.
- 3. 最终用户可能难以理解的分析图和输出格式。
- 4. Difficulty in the methodology's ability to describe complex analysis problems.
- 4. 方法论描述复杂分析问题的能力存在困难。
- 5. A lack of emphasis on the underlying system architecture.
- 5. 缺乏对底层系统架构的强调。
- 6. An inability to understand the limitations of either 4GL OO languages or of beginning OO developers.
- 6. 无法理解4GL OO语言或初级OO开发人员的局限性。

Every object methodology tells you to start with the object model, not the data model; there are at least four problems with this approach:

每种对象方法论都告诉你要从对象模型开始，而不是数据模型；这种方法至少有四个问题：

- 1. The data model often exists before the object model.
- 1. 数据模型通常在对象模型之前存在。
- 2. The analyst may rightly be more comfortable building the data model before the object model.
- 2. 分析师可能更习惯先构建数据模型，再构建对象模型，这也是合理的。
- 3. A good object model should be able to map to any data model. For me, it is usually a requirement in complex systems that an object's attributes can map to one or more tables in one or more databases.
- 3. 一个好的对象模型应该能够映射到任何数据模型。对我来说，在复杂系统中，对象的属性能够映射到一个或多个数据库中的一个或多个表，通常是一个要求。
- 4. A good abstract object model of the problem domain may not be easy to implement in the chosen language or development tool.
- 4. 问题领域的一个好的抽象对象模型在所选语言或开发工具中可能不容易实现。

### 1.21 OOAD METHODOLOGIES

### 1.21 OOAD方法论

OOAD methodologies fall into two basic types. The ternary (or three-pronged) type is the natural evolution of existing structured methods and has three separate notations for data, dynamics, and process. The unary type asserts that because objects combine processes (methods) and data, only one notation is needed. The unary type is considered to be more object-like and easier to learn from scratch, but has the disadvantage of producing output from analysis that may be impossible to review with users.

OOAD方法论分为两种基本类型。三元（或三叉戟）类型是现有结构化方法的自然演进，为数据、动态和过程提供三种独立的符号。一元类型断言，因为对象结合了过程（方法）和数据，只需要一种符号。一元类型被认为更具对象特性，从零开始学习更容易，但其缺点是产生的分析输出可能无法与用户一起审查。

Dynamic modeling is concerned with events and states, and generally uses state transition diagrams. Process modeling or functional modeling is concerned with processes that transform data values, and traditionally uses techniques such as data flow diagrams.

动态建模关注事件和状态，通常使用状态转换图。过程建模或功能建模关注转换数据值的过程，传统上使用数据流图等技术。

### 1.22 GRADY BOOCH APPROACH

### 1.22 GRADY BOOCH方法

Grady Booch's approach to OOAD is one of the most popular, and is supported by a variety of reasonably priced tools ranging from Visio to Rational Rose. Booch is the chief scientist at Rational Software, which produces Rational Rose. (Now that James Rumbaugh and Ivar Jacobson have joined the company, Rational Software is one of the major forces in the OOAD world).

格雷迪·布奇的OOAD方法是最流行的方法之一，并得到从Visio到Rational Rose等多种价格合理的工具的支持。布奇是Rational Software的首席科学家，该公司生产Rational Rose。（现在詹姆斯·朗博和伊瓦·雅各布森已加入该公司，Rational Software是OOAD领域的主要力量之一）。

Booch's design method and notation consist of four major activities and six notations. While the Booch methodology covers requirements analysis and domain analysis; its major strength has been in design. However, with Rumbaugh and Jacobson entering the fold, the (relative) weaknesses in analysis are disappearing rapidly. I believe that Booch represents one of the better developed OOAD methodologies, and now that Rational Rose is moving away from its previous tight link with C++ to a more open approach that supports 4GLs such as PowerBuilder, the methodology's popularity should increase rapidly.

布奇的设计方法和符号由四项主要活动和六种符号组成。虽然布奇方法论涵盖需求分析和领域分析；但其主要优势在于设计。然而，随着朗博和雅各布森的加入，分析方面的（相对）弱点正在迅速消失。我认为布奇代表了较为成熟的OOAD方法论之一，而现在Rational Rose正在从之前与C++的紧密联系转向支持PowerBuilder等4GL的更开放的方法，该方法论的受欢迎程度应该会迅速提高。

For systems with complex rules, state diagrams are fine for those with a small number of states, but are not usable for systems with a large number of states. Once a single-state transition diagram has more than 8 to 10 states, it becomes difficult to manage. For more than 20 states, state transition diagrams become excessively unwieldy.

对于规则复杂的系统，状态图对于状态数量较少的系统很好，但对于状态数量较多的系统则不可用。一旦单个状态转换图超过8到10个状态，就难以管理。超过20个状态时，状态转换图变得过于笨拙。

### Principles of Modeling

### 建模原则

The use of modeling has a rich history in all the engineering disciplines. That experience suggests four basic principles of modeling.

建模在所有工程学科中都有着丰富的历史。该经验表明了四条基本的建模原则。

- 1. The choice of what models to create has profound influence on how a problem is attacked and how a solution is shaped.
- 1. 选择创建什么模型对如何解决问题以及如何塑造解决方案有着深远的影响。
- 2. Every model may be expressed at different levels of precision.
- 2. 每个模型都可以在不同的精度级别上表达。
- 3. The best models are connected to reality.
- 3. 最好的模型与现实相连。
- 4. No single model is sufficient. Every nontrivial system is best approached through a small set of nearly independent models.
- 4. 没有单一模型是足够的。每个非平凡系统最好通过一小组近乎独立的模型来处理。

## STARTING WITH C++

## 从C++开始

### 2.1 C++ OVERVIEW

### 2.1 C++概述

C++ is an object-oriented programming language. It was developed by Bjarne Stroustrup at AT&T's Bell Laboratories in the Murray Hill, New Jersey, USA in the early 80's. It's an extension to C with number of new features added. The named C++ came from the increment operator ++ of C as it is considered a super set of C, one version ahead of C, so it was named C++.

C++是一种面向对象的编程语言。它由比亚内·斯特劳斯特鲁普在20世纪80年代初于美国新泽西州默里希尔的AT&T贝尔实验室开发。它是C的扩展，添加了许多新特性。C++这个名字来自C的递增运算符++，因为它被视为C的超集，比C领先一个版本，因此命名为C++。

The first use of class construct in a programming language occurred in 1967 in the language Simula which was derived from Algol. Bjarne Stroustrup the inventor of C++, used the language Simula in his doctoral research for coding simulation programs he wrote to model computer systems. He found that the Simula language was very expressive and permit him to work at a high level of abstraction but when it came time to run the program to get the numerical results he needed for his thesis he found that performance was far too slow and he would never be able to complete his work in time. So, he recoded his programs in C. But he did something very intelligent. In place of hand coding, he wrote a translator program that would take a C-like program with extension for classes and translate to pure C. The result was a language initially called "C with classes", later to become C++. The translator program became the AT&T's "cfront" compiler, which would translate C++ to C. "cfront" was the first application written in C++.

编程语言中类构造的首次使用发生在1967年的Simula语言中，该语言源自Algol。C++的发明者比亚内·斯特劳斯特鲁普在博士研究中使用Simula语言来编写他为模拟计算机系统而编写的模拟程序。他发现Simula语言非常富有表现力，允许他在高抽象级别工作，但当需要运行程序以获取论文所需的数值结果时，他发现性能远远太慢，他永远无法按时完成工作。因此，他用C重新编写了他的程序。但他做了一件非常聪明的事。他没有手动编码，而是编写了一个翻译程序，该程序接受带有类扩展的类C程序并将其翻译为纯C。结果是一种最初称为“带类的C”的语言，后来成为C++。该翻译程序成为AT&T的“cfront”编译器，用于将C++翻译为C。“cfront”是第一个用C++编写的应用程序。

### 2.2 C++ CHARACTER SET

### 2.2 C++字符集

A C++ program is a collection of number of instructions written in a meaningful order. Further instructions are made up of keywords, variables, functions, objects etc., which uses the C++ character set defined by C++. It's a collection of various characters, digits and symbols which can be used in a C++ program. It comprises followings:

C++程序是按有意义顺序编写的大量指令的集合。进一步的指令由关键字、变量、函数、对象等组成，这些使用C++定义的C++字符集。它是C++程序中可使用的各种字符、数字和符号的集合。它包括以下内容：



### Table 2.1

| 序号 | C++字符集元素 |
|---|---|
| 1. | 大写字母：A 到 Z |
| 2. | 小写字母：a 到 z |
| 3. | 数字：0 到 9 |
| 4. | 符号（参见下表） |

### Table 2.2 : C++ 字符集

| 符号 | 名称 | 符号 | 名称 |
|---|---|---|---|
| ~ | 波浪号 | > | 大于 |
| < | 小于 | & | 和符号 |
| \| | 或/管道 | # | 井号 |
| >= | 大于等于 | <= | 小于等于 |
| == | 等于 | = | 赋值 |
| != | 不等于 | ^ | 插入符 |
| { | 左花括号 | } | 右花括号 |
| ( | 左圆括号 | ) | 右圆括号 |
| [ | 左方括号 | ] | 右方括号 |
| / | 正斜杠 | `\\` | 反斜杠 |
| : | 冒号 | ; | 分号 |
| + | 加号 | - | 减号 |
| * | 乘号 | / | 除号 |
| % | 取模 | , | 逗号 |
| ' | 单引号 | " | 双引号 |
| >> | 右移 | << | 左移 |
| . | 句点 | _ | 下划线 |

### 2.3 C++ 标记

C++ 程序中最小的独立单元称为 C++ 标记。C++ 定义了六种类型的标记。

#### 1. 关键字

关键字是那些编译器已知含义的单词。也就是说，每个关键字的含义是固定的。你可以直接使用关键字的预定义含义。你不能更改关键字的含义。此外，你不能将关键字用作变量、函数、数组等的名称。所有关键字均使用小写字母编写。

C++ 中有 63 个关键字。下图列出了 C++ 中所有可用的关键字。

![](img/c847567204fa5bd1eb37c1263c328704_41_0.png)

### Table 2.3 : C++ 关键字

| asm | auto | bool | break | case | catch |
|---|---|---|---|---|---|
| char | class | const | const_cast | continue | default |
| delete | do | double | dynamic_cast | else | enum |
| explicit | export | extern | false | float | for |
| friend | goto | if | inline | int | long |
| mutable | namespace | new | operator | private | protected |
| public | register | reinterpret_cast | return | short | signed |
| sizeof | static | static_cast | struct | switch | template |
| this | throw | true | try | typedef | typeid |
| typename | union | unsigned | using | virtual | void |
| volatile | wchar_t | while | | | |

#### 2. 标识符

标识符是赋予各种程序元素（如变量、数组、函数、结构体等）的名称。

- 编写标识符的规则：

- **规则 1**：首字母必须是字母或下划线。

- 规则 2：从第二个字符起，允许任意组合数字、字母或下划线。

- 规则 3：仅允许数字、字母、下划线。不允许其他符号。

- 规则 4：关键字不能用作标识符。

- 规则 5：对于 ANSI（美国国家标准学会）C++，标识符的最大长度为 32，但许多编译器支持超过 32 的长度。

### 基于上述规则的有效和无效标识符示例

#### 有效标识符

- order_no   name   _err   _123
- xyz        radius a23    int_rate

#### 无效标识符

- order-no   12name   err   int
- x$         s name   hari+45 123

#### 3. 常量

C++ 中的常量是指在程序执行期间不改变的固定值。C++ 中有多种类型的常量。它们按如下分类：

![](img/c847567204fa5bd1eb37c1263c328704_42_0.png)

图 2.2. C++ 常量。

#### (i) 整型常量

它们分为三种类型：

- (a) 十进制常量：它们是 0 到 9 的数字序列，没有小数部分。可以是负数、正数或零。示例：12, 455, -546, 0 等。

- (b) 八进制常量：它们是 0 到 7 的数字序列，且首位必须是 0。示例：034, 0, 0564, 0123 等。

- (c) 十六进制常量：它们是 0 到 9 以及 A 到 F（代表 10 到 15）的数字序列。它们以 0x 或 0X 开头。示例：0x34, 0xab3, 0X3E 等。

#### (ii) 实型常量

它们是带有小数部分的数字。它们也称为浮点常量。

*示例：34.56, 0.67, 1.23 等。*

实型常量也可以用指数或科学计数法表示，由两部分组成。例如，数字 212.345 可以表示为 2.12345e + 2，其中 **e + 2 表示 10 的 2 次方**。这里 **e** 之前的部分（即 2.12345）称为 **尾数**，而 **+2 是指数**。指数始终是整数，可以写成小写或大写。

上述给定的数字可能有更多表示形式。我只是给出了科学计数法中数字的一个示例。

#### (iii) 单字符常量

它们用单引号括起来。它们由单个字符或数字组成。

*示例：'4', 'A', '\n' 等。*

字符常量具有称为 ASCII（美国信息交换标准代码）值的整数值。例如，A 的 ASCII 值为 65。

#### (iv) 字符串常量

它们是用双引号括起来的字符、数字或任何符号的序列。

*示例："hello", "23twenty three","& ^ ABC". "2.456" 等。*

#### (v) 反斜杠常量

C 定义了多个反斜杠常量，用于特殊目的。它们之所以这样命名，是因为每个反斜杠常量都以反斜杠 (\) 开头。它们由 2 个字符表示，其一般形式为 **字符** 但被视为单个字符。它们也称为 **转义序列**。下面是反斜杠字符（转义序列）字符常量列表：

### Table 2.4: 显示反斜杠字符常量的表

| 序号 | BCC | 含义 | ASCII |
|---|---|---|---|
| 1 | `\b` | 退格 | 08 |
| 2 | `\f` | 换页 | 12 |
| 3 | `\n` | 换行 | 10 |
| 4 | `\r` | 回车 | 13 |
| 5 | `\"` | 双引号 | 34 |
| 6 | `\'` | 单引号 | 39 |
| 7 | `\?` | 问号 | 63 |
| 8 | `\a` | 警报 | 07 |
| 9 | `\t` | 水平制表符 | 09 |
| 10 | `\v` | 垂直制表符 | 11 |
| 11 | `\0` | 空字符 | 00 |

#### 4. 字符串

参见字符串常量。

#### 5. 运算符

它们在第 3 章和第 4 章中讨论。

#### 6. 特殊符号

它们也称为分隔符，包括方括号 []、花括号 {}、圆括号 () 等。方括号 [] 用于数组，称为下标运算符，符号 () 称为函数符号。

### 2.4 变量

变量是内存中用于存储可由程序指令修改的值的命名位置。所有变量在使用前必须声明。它们必须在函数或块的开头声明（全局变量除外）。变量声明的一般形式为：

```
data type variable [list];
```

这里 list 表示由逗号分隔的多个变量。

### 示例

```
int a;
float b,c;
char p,q;
```

这里 a 是 int 类型的变量，b 和 c 是 float 类型的变量，p 和 q 是 char 类型的变量，int、float 和 char 是 C 中使用的数据类型。编写变量的规则与编写标识符的规则相同，因为变量只不过是一个标识符。

C++ 允许你在程序的任何位置声明变量。也就是说，与 C 不同，不需要在程序开头声明所有变量。你可以在想要声明的任何地方声明，即在想要使用它的地方声明。这样做的一个优点是，有时在程序开头会预先声明许多变量，而其中许多未被引用。在实际需要变量的地方声明变量很方便。你不需要在使用之前提前声明所有变量。另一方面，查找程序中声明的所有变量很麻烦，因为变量声明会散布在整个程序的各处。

C++ 还允许你在使用的位置动态初始化变量。也就是说，你可以在程序中的任何地方这样写：

```
int x = 23;
float sal = 2345;
char name[] = "Hari";
```

这称为变量的“动态初始化”。

声明和动态初始化的示例在给定的伪程序中给出：

```
void main()
{
 int x;
 ........;
 ........;
 ........;
 float y,z;
 char str []="hello";
 ........;
 ........;
 double d1, d2;
 char s='M';
 ........;
}
```

### 2.5 计数标记

- 1. int a,b,c;
  - (i) int 是关键字 (1)
  - (ii) a, b 和 c 是变量 (3)
  - (iii) 逗号 (,) 是运算符 (2)
  - (iv) ; 是分隔符 (1)
  - 所以，标记总数 (1 + 3 + 2 + 1 = 7)

- 2. c = a + b - 10;
  - (i) a, b 和 c 是变量 (3)
  - (ii) +, -, = 是运算符 (3)
  - (iii) ; 是分隔符 (1)
  - (iv) 10 是整型常量 (1)
  - 所以，标记总数 (3 + 3 + 1 + 1 = 8)

### 2.6 数据类型

C++ 定义了多种数据类型，可用于不同的编程场景，例如 int 数据类型可用于表示整数，如人的年龄、学号等，或者 float 数据类型可用于表示人的薪水、利率等。基本数据类型如下所示：





#### 1. 内置类型

- (a) 整型
  - (i) int
  - (ii) char
- (b) 浮点类型
  - (i) float
  - (ii) double
- (c) void
- (d) bool
- (e) wchar_t

#### 2. 用户定义的数据类型

- (a) class
- (b) struct
- (c) union
- (d) 枚举

#### 3. 派生数据类型

- (a) 数组
- (b) 函数
- (c) 指针
- (d) 引用

wchar_t 是一种支持长字符的新数据类型。wchar_t 关键字用于指定宽字符类型。wchar_t 类型被定义为无符号短整型（16 位）数据对象。
wchar_t 常量可以通过在其前加上 L 来声明，例如 L"abc"、L'a'。要使用此数据类型，必须包含头文件 wchar.h。

### 2.7 限定符

限定符用于限定数据类型的含义。C++ 中可用的 4 个限定符是 unsigned、signed、short 和 long。它们的用法如下：

- signed int x, y, b;
- unsigned int p,q;
- long int num;
- short int n;

long int 是前面提到的一种数据类型，而在大多数 C++ 编译器中，short int 与 signed int 或简单的 int 相同。当需要同时处理正值和负值时，使用 signed 限定符；当只需要处理正值时，使用 unsigned 限定符。它们只能与 char 和整型数据类型一起使用。使用 unsigned 时，可表示的正数范围会增大，例如，signed char（或简单的 char）的范围是 –128 到 127，而 unsigned char 的范围是 0 到 255。int 或 long int 也是如此。除此之外，const 和 volatile 这两个重要关键字也可用作限定符。const 限定符用于将变量声明为常量，例如，const int x=10; 声明一个类型为 int、值为常量的常量 x。有关常量的更多内容，请参见下一章。

### 2.8 数据类型的范围

### 表 2.5：数据类型及其范围

| 序号 | 数据类型 | 大小（字节） | 范围 |
|---|---|---|---|
| 1 | int 或 short | 2 | –32768 到 32767 |
| 2 | 无符号 int | 2 | 0 到 65535 |
| 3 | 长 int | 4 | –2147483648 到 2147483647 |
| 4 | 浮点型 | 4 | 3.4e-38 到 3.4e+38 |
| 5 | 字符型 | 1 | –128 到 127 |
| 6 | 无符号 char | 1 | 0 到 255 |
| 7 | 无符号 long | 4 | 0 到 4294967295 |
| 8 | 双精度型 | 8 | 1.7e-308 到 1.7e+308 |
| 9 | 长双精度型 | 10 | 3.4e-4932 到 3.4e+4932 |

计算数据类型范围有一个固定公式：

- 1. 对于有符号数据类型，如果它在内存中占用 n 位，则该数据类型的特定变量可取的值范围是 -2^(n-1) 到 2^(n-1) – 1

示例：当 n=16（int）时，范围是 -2^15 到 2^15 –1

对于 char 数据类型，n=8，范围是 -2^7 到 2^7–1

- 2. 对于无符号数据类型，如果它在内存中占用 n 位，则该数据类型的特定变量可取的值范围是 0 到 2^n–1

例如，当 n=16（unsigned short int）时，范围是 0 到 2^16–1；对于 unsigned char 数据类型，n=8，范围是 0 到 2^8–1。

### 2.9 你的第一个 C++ 程序

```
/*PROG 2.1 PRINTS HELLO C++ ON THE SCREEN */
#include<iostream.h>
int main()
{
cout << "Hello C++";
return 0;
}
OUTPUT :
Hello C++
```

![](img/c847567204fa5bd1eb37c1263c328704_48_0.png)

图 2.3. 程序 2.1 的输出屏幕。

说明：第一行中的 #include 是预处理指令，iostream.h 是头文件，它用 < 和 > 或 “ ” 包围。iostream 中的 “io” 代表输入输出，h 代表头文件。每个 C++ 程序都必须包含 iostream.h 文件。#include 和 <iostream.h> 之间可以有空格。下一行是函数 main()，由于符号 ()（称为函数符号）而得名。你创建的每个 C++ 文件都必须包含此函数，因为 C++ 程序的执行从 main() 开始。{ 是 main 函数的左花括号，} 是右花括号。所有语句和指令都写在 main 函数内部。main 前面的 int 被视为其返回类型，cout 是在 iostream.h 中定义的类 iostream_withassign 的预定义对象。符号 << 是一个运算符，称为“放入”或插入运算符。cout << 的组合效果是，其后双引号中的任何内容都会打印到屏幕上，从而产生输出。C++ 程序中的每条语句都必须以分号 (;) 结尾。C++ 是区分大小写的编程语言，因此你使用的 C++ 内置内容都必须是小写。return 0; 这一行只是为了避免警告。如果不写 return 0;，你不会得到错误，但会得到警告。上述程序可以修改为（对函数 main 的返回类型做少许更改）。

```
void main()
{
cout << "Hello C++ ";
}
```

#### 2.9.1 编译与执行过程

在 Windows 环境下运行你的第一个程序，请按以下步骤操作。

- 1. 在 Visual Studio 6.0 中打开 Microsoft Visual C++ 6.0。
- 2. 在 IDE 中，从文件菜单选择新建。
- 3. 在“项目”选项卡下选择 Win32 控制台应用程序，并为项目命名，例如“CPP”。选择要保存项目的位置，例如 D:\。项目中的所有文件都将保存在此位置。

![](img/c847567204fa5bd1eb37c1263c328704_49_0.png)

图 2.4

- 4. 单击“完成”。将出现一个新的对话框，直接按确定。至此，你已在 D:\ 下成功创建了新项目 CPP。

![](img/c847567204fa5bd1eb37c1263c328704_49_1.png)

图 2.5

- 5. 现在从文件菜单选择新建。选择“文件”选项卡和 C++ 源文件选项。给文件命名，例如 first。按确定。

![](img/c847567204fa5bd1eb37c1263c328704_50_0.png)

图 2.6

- 6. 将出现一个新窗口。在窗口中输入上述程序。

- 7. 从生成菜单中选择生成 CP.exe 选项。假设程序中没有错误，底部将出现一个新窗口，显示 0 个错误 0 个警告。

![](img/c847567204fa5bd1eb37c1263c328704_50_1.png)

图 2.7

- 8. 现在再次从生成菜单中选择执行 CP.exe 选项。

![](img/c847567204fa5bd1eb37c1263c328704_51_0.png)

图 2.8

- 9. 接下来将出现一个新的控制台窗口，显示输出。

![](img/c847567204fa5bd1eb37c1263c328704_51_1.png)

图 2.9

- 10. 大功告成！你已在 VC++ 环境中成功构建了第一个程序。

在第 7 步构建程序之前，你也可以从生成菜单中选择编译选项来编译程序。生成选项会先编译程序，然后生成可执行文件，从而将两个步骤合并为一个。

注意，你的文件将显示在主代码窗口左侧的工作区/项目窗口中。要创建新文件，只需按照上述相同步骤操作即可。你可以在工作区/项目窗口中拥有多个 .cpp 文件。但是，请确保在使用菜单选项执行或构建时，工作区中只包含一个含有 main 函数的文件。否则，如果 main 函数出现在多个文件中，Visual C++ 编译器将生成链接错误，指明应执行哪个包含 main 的文件。

你可以通过选择文件并按删除键，将其从工作区窗口中移除。文件不会被删除，只是暂时从工作区中移除。当你想将它们重新加入项目时，可以从“项目”菜单中选择“添加到项目”选项。

工作一天结束后，如果要打开同一个项目，只需查找扩展名为 .dsp（代表数据源项目）的文件。之后，你可以继续编写 C++ 程序。

### 2.10 C++ 程序的结构

任何 C++ 程序的一般结构如下。它简单说明了标准 C++ 程序可能根据结构中存在的各个部分而呈现的样子。

| 部分 |
|---|
| 文档 |
| 头文件 |
| 符号常量 |
| 全局变量、函数 |
| 类声明 |
| 成员函数定义 |
| main() |
| { |
| ............; |
| ............; |
| } |
| 全局函数定义 |

图 2.10. C++ 程序的一般结构。

- 第一部分“文档”是可选的，用于为程序添加注释，通常是程序标题，如我们所给出的。
- 第二部分包含 C++ 程序所需的各种头文件。
- 符号常量、全局变量和函数在之后按需定义。
- 类是 C++ 编程的主要构建块，由数据成员和函数的声明组成。成员函数可以在类中声明并定义，也可以在类中声明但在类外定义，这在类声明之外完成。
- main() 函数必须出现在每个 C++ 程序中。它包含所有要执行的语句。在此 main 函数内部，我们创建先前创建的类的对象。所有语句都放在花括号内，并以分号结束。

下面给出了一个完整的 C++ 程序。如果此时你不理解额外的内容，请不要担心。这只是为了让你了解 C++ 程序的结构。

```
/*Documentation*/
/* DEMO PROGRAM FOR C++ STRUCTURE, DOES NOT SERVE ANY PURPOSE EXCEPT DEMONSTRATION */
#include <iostream.h> */header file inclusion */
#include <iomanip.h>
```





```cpp
int x,float y; char z; /* global variables */
void disp(); /* global function */
/*class declaration starts here */
class demo
{
private :
int x, y;
public :
void input(int a, int b);
void show();
};
/*class declaration ends here */
/*class function definition */
void demo :: input(int a, int b)
{
x=a;
y=b;
}
/*class function definition */
void demo :: show()
{
cout << "\nx=" << x << endl;
cout << "\ny=" << y << endl;
}
void main() /*main function definition */
{
demo d1,d2; //creating objects
d1.input(10,20);
..........;
..........;
d1.show();
int num;
//local function call
show();
}
/*global function definitions */
void show()
{
cout << "\n in show" << endl;
}
```

### 2.11 编写 C++ 程序的风格

你的第一个程序可以用另外两种方式编写，这属于编写 C++ 程序的一种较新风格。你之前看到的程序被认为是编写 C++ 程序的旧式风格。新风格是

```cpp
#include <iostream>
using namespace std;
void main()
{
    cout<<"Hello C++"<<endl;
}

or

#include <iostream>
int main()
{
    std::cout<<"Hello C++"<<endl;
    return 0;
}
```

iostream.h 是头文件，iostream 也是头文件。两者的区别仅在于 iostream 提供了全局命名空间（参见第 13 章）std，cout 和 cin（稍后讨论）均在其下声明。若未编写 using namespace std，访问 cout 和 cin 时需要编写 std::cout 和 std::cin。函数的返回类型可以是 void 或 int。这不会导致程序出错。若 main 为 int 类型，则 main 必须返回一个值。我们将沿用编写程序的旧式风格。你可以选择任何想要的风格。请注意，main 函数与旧式风格和新式风格无关。无论你选择旧式风格还是新式风格，使用何种方式定义 main 函数均由你决定。

### 2.12 编程示例

```cpp
/*PROG 2.2 WRITING MULTIPLE STATEMENTS WITH SINGLE COUT */
#include <iostream.h>
int main ()
{
    cout<<"Hello NMIMS University"<<endl
    <<"Hello MPSTME Mumbai Campus"<<endl
    <<"Hello MPSTME Shirpur Campus"<<endl;
    return 0;
}
```

输出：
你好，NMIMS 大学
你好，MPSTME 孟买校区
你好，MPSTME 希尔普尔校区

![](img/c847567204fa5bd1eb37c1263c328704_55_0.png)

图 2.11. 程序 2.2 的输出屏幕。

说明：上述程序说明了可以用单个 cout 和多个 << 运算符编写多条语句。endl 会换行。分号必须放在末尾。不过，如果你不想按上述方式编写，可以像下一个程序所示使用多个 cout 语句。

```cpp
/* PROG 2.3 THREE COUT STATEMENT IN A C++ PROGRAM */
#include <iostream.h>
int main()
{
    cout<<"Hello NMIMS University"<<endl;
    cout<<"Hello MPSTME Mumbai Campus"<<endl;
    cout<<"Hello MPSTME Shirpur Campus"<<endl;
    return 0;
}
```

输出：
你好，NMIMS 大学
你好，MPSTME 孟买校区
你好，MPSTME 希尔普尔校区

![](img/c847567204fa5bd1eb37c1263c328704_55_1.png)

图 2.12. 程序 2.3 的输出屏幕。

说明：该程序不言自明。

```cpp
/* PROG 2.4 DISPLAYING DIFFERENT TYPES OF CONTENTS */
#include <iostream.h>
void main()
{
    cout << 123 << endl;
    cout << 23.567 << endl;
    cout << 12345678 << endl;
    cout << 'P' << endl;
    cout << "Hari" << endl;
}
```

输出：
123
23.567
12345678
P
Hari

![](img/c847567204fa5bd1eb37c1263c328704_56_0.png)

图 2.13. 程序 2.4 的输出屏幕。

说明：该程序仅显示 int、char、double、char* 和 char 类型的各种常量。endl 是内置操纵符，其作用类似于 ‘\n’。有关操纵符的更多信息，请参见第 11 章。

```cpp
/* PROG 2.5 WORKING WITH VARIABLES VER 1 */
#include <iostream.h>
void main()
{
    int x = 10;
    float y = 2.34f;
    char *s = "NMIM'S UNIVERSITY";
    cout << "Value of x : -" << x << endl;
    cout<< "Value of y := "<< y << endl;
    cout<< "Value of s := "<< s << endl;
}
```

输出：
x 的值 := 10
y 的值 := 2.34
s 的值 := NMIM'S 大学

![](img/c847567204fa5bd1eb37c1263c328704_57_0.png)

图 2.14. 程序 2.5 的输出屏幕。

说明：在程序中，我们声明了 3 个变量 x、y 和 s，类型分别为 int、float 和 char*。请注意，y 的值为 2.34f 而非 2.34。浮点数后的后缀 f 或 F 使其成为 float 类型。若未写后缀，则该数被视为 double 类型。如代码所示，显示变量值非常简单，只需编写 cout << 变量名。同样，对于拼接，只需在变量前后使用 <<，例如 cout << "x=" << x << endl；声明但未初始化的变量包含垃圾值。

```cpp
/*PROG 2.6 WORKING WITH VARIABLES VER 2*/
#include <iostream.h>
void main()
{
    int x(10);
    float f(23.34);
    char ch('P');
    cout<< "x="<< x << endl;
    cout<< "f="<< f << endl;
    cout<< "ch="<< ch << endl;
}
```

输出：
x=10
f=23.34
ch=P

![](img/c847567204fa5bd1eb37c1263c328704_58_0.png)

图 2.15. 程序 2.6 的输出屏幕。

说明：在 C++ 中，所有内置数据类型都被视为类，而在 C 中它们被视为结构体。这里你可以假设 int 是一个类，x 是它的对象，我们通过调用构造函数来初始化 x。这与编写 int x = 10 相同，但给定的表示法称为类构造函数表示法。float 和 char 类型同理。

```cpp
/*PROG 2.7 DYNAMIC INITIALIZATION OF VARIABLES */
#include <iostream.h>
void main()
{
    int num=20;
    cout << "int num=" << num << endl;
    double d=23.45;
    cout << "double d=" << d << endl;
    char ch='P';
    cout << "char ch=" << ch << endl;
    char*s="CPP";
    cout << "char*s=" << s << endl;
}
```

输出：
int num=20
double d=23.45
char ch=P
char*s=CPP

![](img/c847567204fa5bd1eb37c1263c328704_58_1.png)

图 2.16. 程序 2.7 的输出屏幕。

说明：该程序演示了变量可以在程序中的任何位置声明和初始化。在程序中的任何位置动态初始化变量称为动态初始化。

```cpp
/* PROG 2.8 WORKING WITH VARIABLES INPUT FROM THE USER */

#include <iostream.h>
void main()
{
int x;
cout << "Enter a number" << endl;
cin >> x;
cout << "You have entered" << endl;
cout << "x :=" << x << endl;
}
```

输出：
请输入一个数字
40
您已输入
x := 40

![](img/c847567204fa5bd1eb37c1263c328704_59_0.png)

图 2.17. 程序 2.8 的输出屏幕。

说明：要从键盘读取用户输入的数据，我们使用对象 cin。它表示标准输入流。其语法是

```
cin >> var1 >> var2 >> var2..... >> var n
```

输入的值从左到右依次赋值，即第一个值赋给 var1，以此类推。这里我们只有一个 int 类型的变量 x。通过编写 cin >> x 将用户输入读取到变量 x 中。然后使用 cout 将同一变量显示出来。cin 是 iostream_with_assign 类的对象，>> 称为提取运算符（或称从中获取运算符）。

```cpp
/*PROG 2.9 INPUT MIX DATA FROM USER */
#include <iostream.h>
void main()
{
    int x;
    float y;
    char ch;
    cout << "Enter an int, char and"
    << " a float value " << endl;
    cin >> x >> ch;
    cin >> y;
    cout << "You entered" << endl;
    cout << "Int value x :=" << x << endl;
    cout << "float value y :=" << y << endl;
    cout << "char value ch :=" << ch << endl;
}
```

输出：
请输入一个 int、一个 char 和一个 float 值
15 h 12.45
您输入了
int 值 x := 15
float 值 y := 12.45
char 值 ch := h

![](img/c847567204fa5bd1eb37c1263c328704_60_0.png)

图 2.18. 程序 2.9 的输出屏幕。

说明：在程序中，我们有 3 个变量：int 类型的 x、float 类型的 y 和 char 类型的 ch。这 3 个变量并非通过单个 cin 语句 cin>>x>>ch>>y 读取。相反，我们通过编写 cin>>x>>ch 读取 int 和 char 类型的数据，再通过编写 cin>>y 读取下一个数据，即 float 类型的变量 y。





```cpp
/* PROG 2.10 TAKING STRING DATA FROM USER */
#include <iostream.h>
void main()
{
 char s[15];
 cout<<"Enter your name"<<endl;
 cin>>s;
 cout<<"Hello "<<s<<endl;
}
OUTPUT :
Enter your name
Hari
Hello Hari
```

![](img/c847567204fa5bd1eb37c1263c328704_61_0.png)

图 2.19. 程序 2.10 的输出屏幕。

说明：要从用户读取字符串，我们创建一个大小为 15 的 char 数组 s。使用 cin>>s 接受字符串 s。注意，cin 会在输入字符串中的第一个空白字符处中断，即遇到空格或制表符时。因此，如果你输入 Hari Pandey，s 中只会接受 Hari。

```cpp
/* PROG 2.11 FINDING LIMITS OF INTEGRAL DATA TYPES */
#include <iostream.h>
#include <limits.h>
void main()
{
 cout << "CHAR_MIN :- " << CHAR_MIN << endl;
 cout << "CHAR_MAX :- " << CHAR_MAX << endl;
 cout << "INT_MIN :- " << INT_MIN << endl;
 cout << "INT_MAX :- " << INT_MAX << endl;
 cout << "SHRT_MIN :- " << SHRT_MIN << endl;
 cout << "SHRT_MAX :- " << SHRT_MAX << endl;
 cout << "LONG_MIN :- " << LONG_MIN << endl;
 cout << "LONG_MAX :- " << LONG_MAX << endl;
 cout << "SCHAR_MIN := " << SCHAR_MIN << endl;
 cout << "SCHAR_MAX := " << SCHAR_MAX << endl;
 cout << "UCHAR_MAX := " << UCHAR_MAX << endl;
 cout << "UINT_MAX := " << UINT_MAX << endl;
 cout << "USHRT_MAX := " << USHRT_MAX << endl;
 cout << "ULONG_MAX := " << ULONG_MAX << endl;
}
OUTPUT :
CHAR_MIN := -128
CHAR_MAX := 127
INT_MIN := -2147483648
INT_MAX := 2147483647
SHRT_MIN := -32768
SHRT_MAX := 32767
LONG_MIN := -2147483648
LONG_MAX := 2147483647
SCHAR_MIN := -128
SCHAR_MAX := 127
UCHAR_MAX := 255
UINT_MAX := 4294967295
USHRT_MAX := 65535
ULONG_MAX := 4294967295
```

![](img/c847567204fa5bd1eb37c1263c328704_62_0.png)

图 2.20. 程序 2.11 的输出屏幕。

说明：为了查找整型数据类型的限制，我们使用存储在头文件 limits.h 中的预定义常量。在程序中，我们使用了这些常量并显示了整型数据类型的范围。SHRT 代表 short，UCHAR 代表 unsigned char，SCHAR 代表 signed char，以此类推。

```cpp
/* PROG 2.12 FINDING RANGES OF FLOATING POINT DATA */
#include <iostream.h>
#include <float.h>

void main()
{
    cout << "FLT_MIN :- " << FLT_MIN << endl;
    cout << "FLT_MAX :- " << FLT_MAX << endl;
    cout << "DBL_MIN :- " << DBL_MIN << endl;
    cout << "DBL_MAX :- " << DBL_MAX << endl;
    cout << "LDBL_MIN :- " << LDBL_MIN << endl;
    cout << "LDBL_MAX :- " << LDBL_MAX << endl;
}
```

输出：
FLT_MIN :- 1.17549e-038
FLT_MAX :- 3.40282e+038
DBL_MIN :- 2.22507e-308
DBL_MAX :- 1.79769e+308
LDBL_MIN :- 2.22507e-308
LDBL_MAX :- 1.79769e+308

![](img/c847567204fa5bd1eb37c1263c328704_63_0.png)

图 2.21. 程序 2.12 的输出屏幕。

说明：为了查找浮点型数据类型的范围，我们使用存储在头文件 float.h 中的预定义常量。在 Windows 中，double 和 long double 被视为相同。

### 2.13 可思考要点

- 1. C++ 由 Bjarne Stroustrup 在美国新泽西州默里希尔 AT&T 贝尔实验室于 20 世纪 80 年代初开发。
- 2. cout 被视为标准输出流，用于向屏幕显示数据。
- 3. cin 被视为标准输出流，用于从键盘获取数据。
- 4. C++ 这一名称源自 C 的递增运算符 ++，因为它被视为 C 的超集，比 C 更进一步，因此命名为 C++。
- 5. C++ 中主要有 63 个关键字。
- 6. C++ 程序中最小的单个单元称为标记。
- 7. cout 是 ostream_withassign 类的对象，cin 是 istream_withassign 类的对象。
- 8. >> 称为提取运算符（或取出运算符），用于 cin。
- 9. << 称为插入运算符（或放入运算符），用于 cout。
- 10. 所有 C++ 程序都必须包含基本头文件 iostream.h。
- 11. 用 C++ 开发的第一个应用程序是 "cfront"。
- 12. 查找整型数据类型范围可使用头文件 limits.h，查找浮点型数据类型范围可使用头文件 float.h。

在 C++ 中，变量可以在程序中的任何位置声明。变量也可以在声明处初始化。这称为变量的动态初始化。

## 练习

### A. 判断正误：

- 1. 提取运算符 >> 可以写入字符。
- 2. cout 是 ostream 类的对象。
- 3. cin 是 istream 类的对象。
- 4. 过程式语言基于对象。
- 5. // 也可用于多行注释。
- 6. volatile 关键字不能用于声明变量。

### B. 填空：

- 1. ............ 声明指定该对象可在独立的翻译单元之间使用。
- 2. ............ 称为提取运算符。
- 3. ............ 称为插入运算符。
- 4. ............ 是 ostream_withassign 类的对象。
- 5. ............ 头文件必须在所有 C++ 程序中使用。

### C. 回答以下问题：

- 1. 什么是 C++？它是如何发展的？
- 2. 什么是标记？C++ 中有哪些不同类型的标记？
- 3. C++ 程序的结构是什么？
- 4. 编写 C++ 程序有哪些不同风格？请用示例说明。
- 5. 什么是限定符？它们有什么特殊之处？
- 6. 讨论 C++ 中所有不同类型的数据类型。
- 7. 什么是动态声明和动态初始化？它们的优点和缺点是什么？
- 8. >> 和 << 是如何工作的？
- 9. 解释第一个 C++ 程序的所有组件。
- 10. 如何确定数据类型的范围？请用程序说明。

### D. 脑力训练：

- 1. 假设 1 立方英尺中有 7.481 加仑，编写一个程序，提示用户输入加仑数，并显示相当的立方英尺数。
- 2. 编写一个程序生成以下输出：
- 10
- 20
- 19
- 对 10 使用整型常量，对 20 使用算术赋值运算符，对 19 使用递减运算符。
- 3. 编写一个程序显示你最喜欢的诗歌。为换行使用适当的转义序列。
- 4. 摄氏温度可通过乘以 9/5 并加上 32 转换为华氏温度。编写一个程序，允许用户输入一个表示摄氏度的浮点数，然后显示相应的华氏度数。
- 5. 库函数 islower 接受一个字符（字母）作为参数，如果该字母是小写则返回非零整数，如果是大写则返回零。该函数需要头文件 CTYPE.H。编写一个程序，允许用户输入一个字母，然后根据输入的是小写还是大写字母显示零或非零。
- 6. 某一天，1 英镑相当于 1.487 美元，1 法郎相当于 0.172 美元，1 德国马克相当于 0.564 美元，1 日元相当于 0.0095 美元。编写一个程序，允许用户输入美元金额，然后显示该金额换算成这四种其他货币单位后的值。

### 3.1 简介

C++ 有很多新特性，但也有一些特性是 C 和 C++ 共有的。因此，即使你没有 C 语言基础，也可以参考本章。运算符、if-else、循环、goto、数组等大多数特性都在本章中讨论。与其单独设立一章并增加书籍篇幅，不如专注于 C++ 的新特性，而不是重复 C 的旧特性。本章即是结果。本章简要概述了所有既在 C++ 中又存在于 C 的特性。

### 3.2 运算符与表达式

执行不同类型的操作需要各种运算符。运算符表示对某些数据执行的操作，该操作会生成一个值。例如，对 2 和 3 使用加法运算符 (+) 生成 5 (2+3=5)。这里 2 和 3 被称为操作数。

| 序号 | 运算符 | 符号表示 |
|---|---|---|
| 1. | 算术运算 | +,-,/,*,% |
| 2. | 逻辑运算 | &&, \|\|, ! |
| 3. | 关系运算 | >, <, >=, <=, ==, != |
| 4. | 赋值运算 | = |
| 5. | 自增运算 | ++ |
| 6. | 自减运算 | -- |
| 7. | 逗号运算 | , |
| 8. | 条件运算 | ? : |
| 9. | 位运算 | &, \|, ^, !, >>, << |
| 10. | 特殊运算符 | sizeof |





#### 二元运算符

所有需要两个操作数才能进行操作的运算符都称为二元运算符。例如，如上表所示，所有算术、关系、逻辑（!（非）运算符除外）、逗号、赋值、按位（~ 运算符除外）等运算符，都是二元运算符。

示例：–2 + 4, 35 > 45, x = 30, 2 & 5.

#### 一元运算符

一元运算符是指只需要一个操作数才能进行操作的运算符。例如，如上表所示，自增/自减、!（非）、~（1 的补码运算符）、sizeof 等，都是一元运算符。C 还提供一元加和一元减，即 +20 和 –35。这里 + 和 – 分别称为一元加运算符和一元减运算符。

示例：+4, -3, ++x, sizeof (int), sizeof(2.0).

注意：?: 运算符称为三元运算符，因为它需要三个操作数才能进行操作。? 之前有一个，? 之后有一个，: 之后有一个。

#### 表达式

运算符与操作数共同构成表达式，或者常量、变量和运算符的有效组合构成表达式，通常由表达式中使用的运算符类型来识别。根据不同情况，你可能会有整数表达式、浮点表达式、关系表达式等。表达式中可能包含不同类型的运算符，这称为混合模式表达式。请参见下表中的几个示例。

表 3.2：表达式类型

| 序号 | 表达式 | 表达式类型 |
|---|---|---|
| 1. | 2+3*4/6-7 | 整数算术 |
| 2. | 2.3*4.7/6.0 | 实数算术 |
| 3. | a>=b!=c | 关系 |
| 4. | X && 10 || y | 逻辑 |
| 5. | 2>3+x && y | 混合 |

#### 1. 算术运算符

各种算术运算符如下表所示

表 3.3：算术运算符

| 序号 | 运算符 | 含义/用途 |
|---|---|---|
| 1. | + | 加法 |
| 2. | - | 减法 |
| 3. | / | 除法 |
| 4. | * | 乘法 |
| 5. | % | 取余 |

前四个运算符不言自明。取余运算符只能与整数一起使用。对于所有其他运算符，如果一个操作数是浮点数，另一个是整数，则结果将是浮点数。

百分号 "%" 用于求数的模。a/b 得到商，a%b 中 % 称为取余运算符，当 a 被 b 除时产生余数。取余运算符背后的数学公式是：

a % b = a - (a / b) * b (where a / b is integer division)

% 运算符仅适用于整数操作数。切勿使用浮点操作数。C++ 不允许与 % 运算符一起使用浮点操作数。

```cpp
/*PROG 3.1 DEMO OF ARITHMETIC OPERATORS */
#include <iostream.h>
void main( )
{
 int a,b,sum,sub,div,mul,rem;
 cout << "Enter two numbers\n";
 cin >> a >> b;
 sum=a+b;
 sub=a-b;
 div = a/b;
 mul=a*b;
 rem=a%b;
 cout << "Sum of " << a << " and " << b << " is " << sum << endl;
 cout << "Sub of " << a << " and " << b << " is " << sub << endl;
 cout << "Div of " << a << " and " << b << " is " << div << endl;
 cout << "Mul of " << a << " and " << b << " is " << mul << endl;
 cout << "Rem of " << a << " and " << b << " is " << rem << endl;
 }
 OUTPUT :
 Enter two numbers
 35 20
 Sum of 35 and 20 is 55
 Sub of 35 and 20 is 15
 Div of 35 and 20 is 1
 Mul of 35 and 20 is 700
 Rem of 35 and 20 is 15
```

![](img/c847567204fa5bd1eb37c1263c328704_69_0.png)

图 3.1. 程序的输出屏幕。

说明：该程序不言自明。

```cpp
/*PROG 3.2 DEMO OF MODULUS(%)OPERATOR*/

#include <iostream.h>

void main( )
{
cout << 17 << "/" << 5 << "=" << 17/5 << " " << 17 << "%" << 5 << "=" << 17%5 << endl;
cout << -17 << "/" << 5 << "=" << -17/5 << " " << -17 << "%" << 5 << "=" << -17%5 << endl;
cout << 17 << "/" << -5 << "=" << 17/-5 << " " << 17 << "%" << -5 << "=" << 17%-5 << endl;
cout << -17 << "/" << -5 << "=" << -17/-5 << " " << -17 << "%" << -5 << "=" << -17%-5 << endl;
}
OUTPUT :
17/5=3 17%5=2
-17/5=-3 -17%5=-2
17/-5=-3 17%-5=2
-17/-5=3 -17%-5=-2
```

![](img/c847567204fa5bd1eb37c1263c328704_69_1.png)

图 3.2. 程序的输出屏幕。

说明：在除法运算中，商的符号取决于两个操作数，即遵循数学规则。在取余运算符 % 中，余数的符号由分子或 % 左侧的第一个操作数的符号决定。如果是正数，答案将是负数。

#### 2. 条件和关系运算符

表 3.4：关系运算符

| 序号 | 运算符 | 含义/用途 |
|---|---|---|
| 1. | > | 大于 |
| 2. | < | 小于 |
| 3. | >= | 大于等于 |
| 4. | <= | 小于等于 |
| 5. | == | 等于 |
| 6. | != | 不等于 |

两个符号 ? : 合在一起称为三元运算符或条件运算符。? 之前的条件由关系运算符指定，可以是表 3.4 中给出的任何一个运算符。如果 ? 之前指定的条件为真，则执行任何表达式（或 ? 之后的语句）。如果条件为假，则计算 :（冒号）之后的语句或表达式。一般语法是：

```
(Condition)? True part: false part;
```

所有关系运算符都产生布尔值，即 true 或 false。真值用 1 表示，假值用 0 表示。在表达式中，任何非零值都被视为真值。

```cpp
/*PROG 3.3 DEMO OF EQUAL(= =) AND TERNARY(? :) OPERATOR*/
#include<iostream.h>
void main()
{
int a=0;
a == 0 ? cout << "a is zero" :
cout << "a is not zero";
}
OUTPUT :
a is zero
```

![](img/c847567204fa5bd1eb37c1263c328704_70_0.png)

图 3.3. 程序的输出屏幕。

说明：? 运算符称为条件运算符（也称为三元运算符），其工作原理如下：要检查的条件（此处为 a == 0）写在 ? 之前。条件成立时，要执行的操作写在 ? 之后。在此例中为语句 cout << "a is zero\n"; 。条件不成立时，要采取的操作写在 : 之后。在此例中为语句 cout << "a is not zero\n"; 。在条件中，检查 a 的值是否等于 0。运算符 == 称为相等运算符。它检查其两侧的操作数是否相等。如果相等，则条件为真，否则为假。尝试更改 a 的值，你将得到不同的输出。

注意：条件运算符始终与关系运算符一起使用。

```cpp
/*PROG 3.4 DEMO OF RELATIONAL OPERATORS*/
#include<iostream.h>
void main( )
{
int a=5,b=6,c,d,e,f,g,h;
c=a>b;
d=a<b;
e=(41>3);
f=(8>1>17);
g=(123<=123);
h=(a-=b);
cout << "value of c = " << c << endl;
cout << "value of d = " << d << endl;
cout << "value of e = " << e << endl;
cout << "value of f = " << f << endl;
cout << "value of g = " << g << endl;
cout << "value of h = " << h << endl;
}
OUTPUT :
value of c= 0
value of d= 1
value of e= 1
value of f= 0
value of g= 1
value of h= 0
```

![](img/c847567204fa5bd1eb37c1263c328704_72_0.png)

图 3.4. 程序的输出屏幕。

说明：如果条件为真，则返回值为 1，否则为 0，因此输出如上。对于真，C++ 假定值为 1；对于假，假定值为 0。

```cpp
/*PROG 3.5 MAXIMUM OF TWO NUMBER VER 1*/
#include<iostream.h>
void main( )
{
int a,b,c;
cout << "Enter the two integer numbers\n";
cin >> a >> b;
c=a>b ? a:b;
cout << " max of " << a << " and " << b << " is " << c << endl;
}
OUTPUT :
Enter the two integer numbers
15 20
max of 15 and 20 is 20
```

![](img/c847567204fa5bd1eb37c1263c328704_72_1.png)

图 3.5. 程序的输出屏幕。

说明：如果 a 大于 b，则将 a 赋给 c，否则将 b 赋给 c。在任何情况下，两者中的最大值都存储在 c 中，并由 cout 打印。程序中未检查两个数相等的条件，如下面的修改后的程序所示。

```cpp
/*PROG 3.6 MAXIMUM OF TWO NUMBERS VER 2*/
#include<iostream.h>
void main( )
{
int a,b;
cout << "Enter two integer numbers\n";
cin >> a >> b;
(a == b) ? cout << a << " is equal to " << b << endl :
           (a > b) ? cout << a << " is max\n" :
                     cout << b << " is max\n";
}
OUTPUT :
(First run)
Enter two integer numbers
50 50
50 is equal to 50
(Second run)
Enter two integer numbers
50 67
67 is max
```

![](img/c847567204fa5bd1eb37c1263c328704_73_0.png)

![](img/c847567204fa5bd1eb37c1263c328704_73_1.png)

图 3.6. 程序第一次和第二次运行的输出屏幕。

说明：仔细观察上面的程序。为了实现目标，对三元运算符进行了嵌套（一个在另一个内部）。如果第一个条件不成立，则在冒号 (:) 部分检查是否 a>b。如果为真，则执行 ? 之后的语句（即 a>b 之后），也就是说，在三元运算符的失败部分中，还有一个三元运算符。这称为三元运算符的嵌套。

#### 3. 逻辑运算符

逻辑运算符用于检查两个表达式之间的逻辑关系。根据表达式的真假，它们被赋值为 1（真）和 0（假）。表达式可以是变量、常量、函数等。请参见下表：



## 表 3.5：逻辑运算符

| 序号 | 符号 | 含义 |
|---|---|---|
| 1. | && | 与 |
| 2. | || | 或 |
| 3. | ! | 非 |

&& 和 || 是二元运算符。对于 && 来说，只有当其两个操作数都产生真值时才返回真值。对于 || 来说，只要有一个操作数产生真值就产生真值。NOT (!) 运算符是一元运算符。它对其操作数取反，即如果操作数为真则将其转换为假，反之亦然。

```cpp
/*PROG 3.7 DEMO OF LOGICAL OPERATOR && (LOGICAL AND) VER 1*/
#include<iostream.h>
void main( )
{
int res,a=10,b=20;
res = (a >= 10 && b <= 20);
cout << "Returned value in res = " << res << endl;
}
OUTPUT:
Returned value in res = 1
```

![](img/c847567204fa5bd1eb37c1263c328704_74_0.png)

图 3.7. 程序输出屏幕。

说明：&& 称为与运算符。该运算符的两侧均指定条件。如果两个条件都为真，则返回的值为真，即 1，否则返回假值，即 0。在上述程序中，表达式中的两个条件都为真，因此 res 包含 1 作为结果。

```cpp
/*PROG 3.8 DEMO OF LOGICAL OPERATOR && (AND)VER 2*/
#include<iostream.h>
void main( )
{
int res, a=0,b=2;
res = (a = 0 && b <= 2);
cout << "Returned value in res = " << res << endl;
}
OUTPUT:
Returned value in res = 0
```

![](img/c847567204fa5bd1eb37c1263c328704_75_0.png)

图 3.8. 程序输出屏幕。

说明：在表达式中，&& 之前的条件为假，&& 之后的条件为真，因此表达式的整体值为假，于是 0 被赋给 res。

## 逻辑或 (||)

该运算符与两个操作数一起工作，操作数可以是任何表达式、变量、常量或函数。它检查其任何一个操作数是否返回真值。如果其中任何一个返回真值，即十进制 1。如果其两个操作数都为假，则返回假值，即十进制 0。

```cpp
/*PROG 3.9 DEMO OF LOGICAL OR OPERATOR (||)*/
#include<iostream.h>
void main ( )
{
int res, a= 100, b=120;
res = (a >= 100) || (b<0);
cout << "Returned value in res = " << res << endl;
}
OUTPUT:
Returned value in res = 1
```

![](img/c847567204fa5bd1eb37c1263c328704_75_1.png)

图 3.9. 程序输出屏幕。

说明：|| 称为或运算符。该运算符两侧均指定条件。如果任何一个条件为真，则返回的值为真，即 1，否则为 0。在上述程序中，表达式中的第一个条件为真，但第二个条件为假，因此 res 包含 1 作为结果。

## 逻辑非 (!)

该运算符将真值转换为假值，反之亦然。同样，操作数可以是任何表达式、常量、变量或函数。

```cpp
/*PROG 3.10 DEMO OF LOGICAL OPERATOR !(NOT) VER 1 */
#include<iostream.h>
void main ( )
{
    int res, a=1;
    res=!a;
    cout << "Returned value in res = " << res << endl;
}
OUTPUT:
Returned value in res = 0
```

![](img/c847567204fa5bd1eb37c1263c328704_76_0.png)

图 3.10. 程序输出屏幕。

说明：! 称为非运算符或取反运算符。它是一元运算符，意味着只需要一个操作数。如果操作数的值非零，则将其转换为假值，即 0，反之亦然。同样，如果指定了一个真条件，它将被转换为假，反之亦然。尝试将 a 的值更改为零，res 中的返回值将为 1。

```cpp
/*PROG 3.11 DEMO OF LOGICAL OPERATOR ( NOT ! OPERATOR) VER 2 */
#include <iostream.h>
void main ( )
{
    int res;
    res = (!10 > 5 && -4 < 1);
    cout << "returned value in res = " << res << endl;
}
OUTPUT:
returned value in res = 0
```

![](img/c847567204fa5bd1eb37c1263c328704_77_0.png)

图 3.11. 程序输出屏幕。

说明：&& 运算符中的两个条件都为真，因此整个内部表达式为真，取反后返回的值将为 0。

## 4. 赋值运算符

= 运算符称为赋值运算符。我们在许多早期程序中多次见过该运算符的实例。该运算符的另一个用途是缩短以下类型的表达式：

- x = x + 1, y = y * (x-5), a = a/10, t = t%10;

在上述所有表达式中，= 运算符两侧的变量相同，因此我们可以将上述表达式改为更短的形式，如下所示

```cpp
x = x + 1 => x += 1
y = y * (x-5) => y *= (x-5)
a = a/10 => a /= 10
t = t%10 => t %= 10
```

这种 op= 形式（其中运算符可以是任何运算符）称为复合运算符或简写赋值运算符。

## 5. 自增运算符 (++ ) 和自减运算符 (-- )

++ 运算符称为自增运算符，-- 运算符称为自减运算符。两者都是一元运算符。++ 将其操作数的值加 1，-- 将其操作数的值减 1。例如，++ x 变为 11（假设在操作 ++x 和 --x 之前 x=10），--x 变为 9。

有关更多说明，请参见以下程序：

```cpp
/*PROG 3.12 DEMO OF ++ OPERATOR VER 1*/
#include<iostream.h>
void main( )
{
int x;
x=20;
cout << "Before increment x = " << x << endl;
x++;
cout << "After increment x = " << x << endl;
}
OUTPUT:
Before increment x= 20
After increment x= 21
```

![](img/c847567204fa5bd1eb37c1263c328704_78_0.png)

图 3.12. 程序输出屏幕。

说明：++ 运算符称为自增运算符。它是一元运算符，即只需要一个操作数来操作，将操作数的值加 1，即 x++ 等价于 x = x+1。如果 ++ 写在操作数之前，即 ++x，则称为前自增；如果 ++ 写在操作数之后，即 x++，则称为后自增。在上述程序中，我们使用了后自增运算符。如果使用了前自增，输出将相同。要区分两者，请查看接下来的两个程序。

```cpp
/*PROG 3.13 DEMO OF ++ OPERATOR VER 2*/
#include<iostream.h>
void main( )
{
int x,y;
x=20;
y=x++;
cout << "x=" << x << "y=" << y << endl;
}
OUTPUT:
x = 21 y = 20
```

![](img/c847567204fa5bd1eb37c1263c328704_78_1.png)

图 3.13. 程序输出屏幕。

说明：在上述程序中，我们对 x 使用了后自增运算符，并将值赋给 y。由于后自增，首先 x 会被赋给 y，然后 x 加 1，即 y=x++ 等价于以下语句：

```cpp
y = x;
x = x++;
```

如果我们写

```cpp
x = 20;
y = ++x;
```

则由于前自增，首先 x 加 1，然后将相同的递增值赋给 y。y=++x 等价于以下两个语句：

![](img/c847567204fa5bd1eb37c1263c328704_79_0.png)

注意：只有 ++ 运算符用于将操作数的值加一。不存在 ++++ 或 ++++++ 这样的运算符来将值加 2 或 3。

与自增运算符类似，我们有自减运算符 (--)，它同样可以分为两种类型：前自减运算符和后自减运算符。

```cpp
/*PROG 3.14 DEMO OF ++ OPERATOR VER 3*/
#include<iostream.h>
void main( )
{
int x,y;
x=10;
y = ++x;
cout << "x=" << x << "y=" << y << endl;
--x;
cout << "x=" << x << endl;
y--;
cout << "y=" << y << endl;
x=y++;
cout << "x=" << x << "y=" << y << endl;
y--;
cout << "x=" << x << "y=" << y << endl;
x=y--;
cout << "x=" << x << "y=" << y << endl;
}
OUTPUT:
x=11 y=11
x=10
y=10
x = 10 y = 11
x = 9 y = 9
x = 9 y = 10
```

![](img/c847567204fa5bd1eb37c1263c328704_80_0.png)

图 3.14. 程序输出屏幕。

说明：为作解释，请观察以下表格：

| 语句 | x 的值 | y 的值 |
|---|---|---|
| y=++x | 11 | 11 |
| --x | 10 | 11 |
| y-- | 10 | 10 |
| x=y++ | 10 | 11 |
| y-- | 9 | 9 |
| x=y++ | 9 | 10 |

```cpp
/*PROG 3.15 DEMO OF ++ OPERATOR VER 4*/
#include<iostream.h>
void main( )
{
int x;
x = 10;
cout << --x << endl << ++x << endl << x << endl << x++ << endl
<< x-- << endl;
}
OUTPUT:
10
11
10
9
10
```

![](img/c847567204fa5bd1eb37c1263c328704_81_0.png)

图 3.15. 程序输出屏幕。

说明：输出将由 cout 语句确定：

| 语句 | x 的值 | 解释 |
|---|---|---|
| x-- | 10 | 先打印 x 的值，然后递减 |
| x++ | 9 | 先打印 x 的值，然后递增 |
| x | 10 | 打印 x 的值 |
| ++x | 11 | 先递增 x 的值，然后打印 |
| --x | 10 | 先递减 x 的值，然后打印 |

因此输出为 10 11 10 9 10

## 6. 位运算符

之所以这样称呼，是因为它们对位进行操作。它们可用于位操作。所有这些运算符在与硬件交互以及设置设备寄存器中的位时都被广泛使用。C 语言总共提供 6 种位运算符。它们如下：

表 3.6：位运算符

| 序号 | 运算符 | 含义/用途 |
|---|---|---|
| 1. | & | 按位与 |
| 2. | \| | 按位或 |
| 3. | ^ | 按位异或 |
| 4. | ~ | 取反 |
| 5. | >> | 右移 |
| 6. | << | 左移 |

对于以下所有程序，我们仅考虑数字的前 4 位以作解释。因此，在有符号数字的情况下，可能数字的范围是 -7 到 8（-2^4 到 -2^4-1），在无符号数字的情况下是 (0 到 -2^4-1)。如果您假设数字为 8 位，即使可以使用 4 位，也请为数字使用完整的 8 位，例如 10 可以用 4 位写成 1010，用 8 位写成 00001010。





## 按位与 (&)

它以两个位作为操作数，如果两者都为 1，则返回值 1。如果其中任何一个为 0，结果为 0。

### 表 3.7：按位与的真值表

| 第一位 | 第二位 | 结果 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

```
/*PROG 3.16 DEMO OF BITWISE OPERATOR &(BITWISE AND)*/

#include<iostream.h>
void main( )
{
int a,b;
a=2;
b=3;
int c=a&b;
cout<<"The value of c :="<<c<<endl;
}
OUTPUT :
The value of c := 2
```

![](img/c847567204fa5bd1eb37c1263c328704_82_0.png)

图 3.16. 程序输出屏幕。

解释：a=2 的二进制值为 0010，b=3 的二进制值为 0011，对这些值执行按位与操作如下：

```
0 0 1 0
0 0 1 1
-------
0 0 1 0   (output in c will be 2 in decimal)
```

如果两个位都为 1，使用 & 运算符时输出位将为 1，否则为 0。

## 按位或 (|)

它以两个位作为操作数，如果至少有一个为 1，则返回值 1。只有当两者都为 0 时，结果才为 0，否则为 1。

### 表 3.8：按位或的真值表

| 第一位 | 第二位 | 结果 |
|-----------|------------|--------|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

```
/*PROG 3.17 DEMO OF BITWISE OPERATOR |(BITWISE OR)*/

#include<iostream.h>
void main ( )
{
int a,b;
a=12;
b=7;
int c = a|b;
cout << "The value of c :=" << c << endl;
}
OUTPUT :
The value of c := 15
```

![](img/c847567204fa5bd1eb37c1263c328704_83_0.png)

图 3.17. 程序输出屏幕。

解释：a=12 的二进制值为 1100，b=7 的二进制值为 0111，对这两个值执行或操作如下：

```
1 1 0 0
0 1 1 1
-------
1 1 1 1
(output in c will be 15 in decimal)
```

如果任何一位为 1，使用或运算符时输出将为 1。

## 按位异或 (^)

该运算符至少取两个位（可能超过两个）。如果 1 的数量为奇数，则结果为 1，否则结果为 0。

### 表 3.9：按位异或的真值表

| 第一位 | 第二位 | 结果 |
| :--- | :--- | :--- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

```
/*PROG 3.18 DEMO OF BITWISE OPERATOR ^(XOR)*/
#include<iostream.h>
void main ( )
{
int a,b;
a=5;b=6;
int c = a^b;
cout << "The value of c :=" << c << endl;
}
OUTPUT :
The value of c := 3
```

![](img/c847567204fa5bd1eb37c1263c328704_84_0.png)

图 3.18. 程序输出屏幕。

解释：a = 5 的二进制值为 0101，b = 6 的二进制值为 0110，对这两个值执行异或操作如下：

```
0 1 0 1
0 1 1 0
-------
0 0 1 1
(output in c will be 3 in decimal)
```

如果 1 的数量为奇数，使用异或运算符时输出将为 1，否则输出将为 0。

## 1 的补码 (~)

符号 (~) 表示 1 的补码。它是一个一元运算符，对操作数的位进行取反，即 1 转换为 0，0 转换为 1。

```
/*PROG 3.19 DEMO OF BITWISE OPERATOR ~(1'S COMPLEMENT)*/
#include<iostream.h>
void main( )
{
int a,b;
a= 5;
b= ~a;
cout<<"The value of b :="<<b<<endl;
}
OUTPUT :
The value of b := –6
But the actual answer will be
The value of b := 10
```

![](img/c847567204fa5bd1eb37c1263c328704_85_0.png)

图 3.19. 程序输出屏幕。

解释：a = 5 的二进制值为 0101。

在 1 的补码中，我们反转位值，即 0 反转为 1，反之亦然。因此输出将为：

b = 10（二进制为 1010）

如果你得到输出 –6，不要困惑。我说的也是对的，但计算机以 2 的补码形式给出了答案？

要反向检查你的答案 10（十进制）或 1010（二进制）是否正确，请仔细阅读以下内容：

- 6 的二进制值 -> 0110
- 6 的 1 的补码 -> 1001
- 6 的 2 的补码 -> 6 的 1 的补码 + 1
- 1001
- 0001(1+1= 0 1 且进位 1) 1010（即我们的答案）

## 左移运算符 (<<)

我们在几乎所有程序中之前都见过这个运算符，它被称为插入或输出运算符。该运算符用于移位其操作数的位。它写作 x<<num；这意味着将 x 的位向左移动 num 次。一个新的零被插入到最低有效位 (LSB) 位置。（参见下面给出的程序。）

```
/*PROG 3.20 DEMO OF BITWISE OPERATOR <<(LEFT SHIFT) VER 1*/
#include<iostream.h>
void main ()
{
int a,b;
a=2;
b=a<<1;
cout<<"The value of b :="<<b<<endl;
}
```

![](img/c847567204fa5bd1eb37c1263c328704_86_0.png)

图 3.20. 程序输出屏幕。

解释：a<<1 表示将 'a' 的内容向左移动 1 位。如果我们将数字 2 以二进制表示为：

| b3 | b2 | b1 | b0 |
|---|---|---|---|
| 0 | 0 | 1 | 0 |
-> 即十进制的 2

其中 b0 是从左边数的第一位，称为最低有效位 (LSB)，b3 称为最高有效位 (MSB)。向左移动 1 位会导致 b3 丢失其值并从 b2 获取，b2 从 b1 获取，b1 从 b0 获取，在 b0 处插入一个新的零。因此结果位模式将为：

| b3 | b2 | b1 | b0 |
|---|---|---|---|
| 0 | 1 | 0 | 0 |
-> 即十进制的 4

如果你写：a<<2 表示将 a 的内容向左移动两次。a 中的原始值 = 0010

移动一次

移动第一步得到的值

注意：向左移动一次位会使数字乘以 2。

## 右移运算符 (>>)

该运算符用于移位其操作数的位。它写作 x>> num；这意味着将 x 的位向右移动 num 次。一个新的零被插入到最高有效位 (MSB) 位置。

请参见下面给出的程序：

```
/*PROG 3.21 DEMO OF BITWISE OPERATOR >> (RIGHT SHIFT) VER 1*/
#include<iostream.h>
void main( )
{
int a=8,b;
b=a>>1;
cout <<"The value of b :="<<b<<endl;
}
OUTPUT :
The value of b := 4
```

![](img/c847567204fa5bd1eb37c1263c328704_87_0.png)

图 3.21. 程序输出屏幕。

解释：a>>1 表示将 'a' 的内容向右移动 1 位。

如果我们将数字 8 以二进制表示为：

| b3 | b2 | b1 | b0 |
|---|---|---|---|
| 1 | 0 | 0 | 0 |

向右移动 1 位会导致 b0 丢失其值并从 b1 获取，b1 从 b2 获取，b2 从 b1 获取，在 b3 处插入一个新的零。因此结果位模式将为：

| b3 | b2 | b1 | b0 |
|---|---|---|---|
| 0 | 1 | 0 | 0 |

如果你写 a>>2，它表示将 'a' 的内容向右移动两次。a 中的原始值 = 1000

| b3 | b2 | b1 | b0 |
|---|---|---|---|
| 1 | 0 | 0 | 0 |

移动一次后

| b3 | b2 | b1 | b0 |
|---|---|---|---|
| 0 | 1 | 0 | 0 |

-> (十进制的 4)

移动第一步得到的值。

| b3 | b2 | b1 | b0 |
|---|---|---|---|
| 0 | 0 | 1 | 0 |

即十进制的 2，是最终输出。

注意：向右移动一次位会使数字除以 2。

## sizeof 运算符

该运算符用于查找特定类型的特定变量或常量在内存中占用的字节大小。这是唯一也可作为函数工作的运算符。

```
/*PROG 3.22 DEMO OF SIZEOF OPERATOR VER 1*/
#include<iostream.h>
void main( )
{
short int a;
int b;
float c;
double e;
cout<< "Size of short int variable a :"<<sizeof(a)<<endl;
cout<< "size of int variable b :"<<sizeof(b)<<endl;
cout<< "Size of float variable c :"<<sizeof(c)<<endl;
cout << "Size of double variable e :=" << sizeof(e) << endl;
cout << endl;
}
OUTPUT :
Size of short int variable a := 2
size of int variable    b := 4
Size of float variable  c := 4
Size of double variable e := 8
```

![](img/c847567204fa5bd1eb37c1263c328704_89_0.png)

解释：该程序给出了不同类型变量占用的内存字节数。在 Turbo C/C++ 中 int 变量的大小为 2 字节，而在 Windows 中为 4 字节。

```
/*PROG 3.23 DEMO OF SIZEOF OPERATOR VER 2*/
#include<iostream.h>
void main( )
{
cout << "Size of char constants  := " << sizeof('A') << endl;
cout << "Size of int variable    := " << sizeof(14) << endl;
cout << "Size of float variable  := " << sizeof(5.6F) << endl;
cout << "Size of double variable := " << sizeof(56.78) << endl;
cout << endl;
}
OUTPUT :
Size of char constants  := 1
Size of int variable    := 4
Size of float variable  := 4
Size of double variable := 8





![](img/c847567204fa5bd1eb37c1263c328704_90_0.png)

图 3.23. 程序输出屏幕。

说明：此处我们使用常量而非变量编写代码。在涉及浮点常量时，结果会有所不同。字符常量被视为整数，而浮点常量被视为双精度数，因此会影响输出。如果希望浮点常量被视为浮点常量而非双精度数，需在浮点常量后加后缀 f 或 F。sizeof 被称为运算符，因为我们可以编写 sizeof x（x 为任意类型的变量），而不能编写 sizeof int 或 sizeof float 等。这会导致编译错误。请自行尝试并查看错误。

## 逗号（,）运算符

这是 C 语言中最重要的运算符之一，却常被大多数程序员忽视。但在 C 语言中，理解该运算符的工作原理是必须的。该运算符从左到右求值，在由逗号分隔的表达式中，最右侧的表达式将成为该运算符的操作数。
请参见以下示例：

```cpp
/*PROG 3.24 DEMO OF COMMA OPERATOR VER 1*/
#include<iostream.h>
void main()
{
int a,b,c,x;
a=5;
b=3;
c=4;
x=2;
x=(a,b,c);
cout<<"The value of x :="<<x<<endl;
}
OUTPUT :
The value of x := 4
```

![](img/c847567204fa5bd1eb37c1263c328704_91_0.png)

图 3.24. 程序输出屏幕。

说明：逗号运算符的结合性（参见下一节）为从左到右，最右侧的值将赋给 x，即上述程序中 c 的值。

```cpp
/*PROG 3.25 DEMO OF COMMA OPERATOR VER 2*/
#include<iostream.h>
void main( )
{
int a=2,b=3,c=4,x=2;
x=(c--,c++,++a);
cout<<"The value of x :="<<x<<"The value of c :="<<c<<endl;
cout<<endl;
}
OUTPUT :
The value of x := 3
The value of c := 4
```

![](img/c847567204fa5bd1eb37c1263c328704_91_1.png)

图 3.25. 程序输出屏幕。

说明：如前所述，逗号运算符从左到右求值。因此，c-- 之后 c 的值变为 3，c++ 之后又变回 4。由于 ++a，'a' 的值变为 3，该值被赋给 x，因此输出如上。

### 3.3 声明常量

常量是指值不可更改的量。例如，π（pi）的值为 22/7 或 3.14，它是一个常量。在 C 语言程序中使用常量，主要有三种声明常量的方法。我们将逐一讨论。

### 1. 使用 #define 指令

#define 预处理指令可用于声明常量。其一般语法如下：

```cpp
#define constant_name value
```

#define 与 constant_name 之间必须至少有一个空格。例如：
#define PI 3.14 这声明了一个名为 PI、值为 3.14 的常量（实际上是宏常量）。PI 与 3.14 之间不应有赋值运算符（=）。每个宏常量必须单独占一行声明。宏常量也称为符号常量，因为我们使用字符串符号来定义常量。

```cpp
/*PROG 3.26 DEMO OF CONSTANT #DEFINE*/
#define PI 3.14
#define H "hello"
#define DMC "Demo of macro constant"
#include<iostream.h>
void main( )
{
cout<<H<<endl;
cout<<DMC<<endl;
cout<<"The value of PI"<<PI<<endl;
}
OUTPUT :
hello
Demo of macro constant
The value of PI 3.14
```

![](img/c847567204fa5bd1eb37c1263c328704_92_0.png)

图 3.26. 程序输出屏幕。

说明：程序中使用了三个名为 PI、H 和 DMC 的符号常量。其中第一个（PI）是浮点常量，另外两个是字符串常量。在编译前，它们由一种称为预处理器的特殊程序处理，该程序会将所有宏常量的出现替换为其值。每个宏常量均采用大写编写，这并非强制性的，但为了将宏名与变量区分开来，我们将宏声明为大写，变量声明为小写。

在上述程序中，如果我们编写 PI = PI + 1 或 PI = 343，即尝试更改 PI 的值，将会报错，指出无法更改常量的值。

### 2. 使用 const 关键字定义常量

声明常量的第二种方法是使用 const 关键字。其语法如下：

```cpp
const data_type var_name=value;
```

示例：

```cpp
const int x = 100;
```

- 1. const ? 关键字
- 2. int ? 数据类型
- 3. x ? 变量
- 4. 100 ? 值

即将 x 作为常量并为其赋值 100。之后在程序中无法更改 x 的值。

```cpp
/*PROG 3.27 DEMO OF CONST KEYWORD*/
#include<iostream.h>
void main()
{
const int x=100;
const float PI=3.14;
const char *s = "constant";
const char c='c';
cout<<"Int constant X :- "<<x<<endl;
cout<<"Float constant PI :- "<<PI<<endl;
cout<<"String constant s :- "<<s<<endl;
cout<<"char constant C :- "<<c<<endl;
}
OUTPUT :
Int constant X :- 100
Float constant PI :- 3.14
String constant s :- constant
char constant C :- c
```

![](img/c847567204fa5bd1eb37c1263c328704_93_0.png)

图 3.27. 程序输出屏幕。

说明：对于字符串常量，我们使用了 char 指针变量。其余部分不言自明。

### 3. 使用 enum 声明常量

我们通过一个示例来理解 enum 的用法：

```cpp
enum my_cons
{
    MIN,
    MID,
    MAX;
};
```

上述声明借助 enum 关键字创建了新数据类型 my_cons。{ } 内的声明语句创建了三个 int 类型常量 MIN、MID 和 MAX，它们称为枚举常量。默认情况下，MIN 的值为 0，MID 为 1，MAX 为 2。由于它们是常量，因此在程序内无法更改。它们只能是 int 和 char 类型，不允许其他类型。再看一个示例。

```cpp
enum colors
{
    RED,
    GREEN= 25,
    BLUE;
};
```

在此示例中，RED 的值为 0，GREEN 的值为 25，BLUE 的值为 26。enum 关键字用于创建枚举常量，也称为符号常量。创建枚举常量后，可以创建枚举类型变量，例如：

```cpp
enum colors col1, col2;
```

这些枚举变量 col1 和 col2 可以赋值为先前创建的枚举常量，例如：

```cpp
col1 = RED; col2 = BLUE;
```

虽然变量 col1 和 col2 可以赋予任何整数值，但通常它们会被赋予枚举常量。也就是说，以下也是有效的：col1=34; col2=45;

我们给出一些编程示例。

```cpp
/*PROG 3.28 DEMO OF ENUMERATION CONSTANTS VER 1*/
#include<iostream.h>
void main( )
{
enum colors
{
red, green,blue
};
enum OS
{
dos=1,linux,windows,unix
};
cout << "red=" << red << "\tgreen=" << green << "\tblue = " << blue << endl;
cout << "dos=" << dos << "\tlinux = " << linux << "\twindows = " << windows << "\tunix=" << unix << endl;
}
OUTPUT :
red=0 green=1 blue=2
dos=1 linux=2 windows=3 unix=4
```

![](img/c847567204fa5bd1eb37c1263c328704_95_0.png)

图 3.28. 程序输出屏幕。

说明：该程序不言自明。枚举常量基本上用于 switch-case 结构中。

- 注意：关于枚举常量的以下几点：
  - 在同一枚举类型中，枚举常量的值不必互不相同。
  - 不同枚举类型中的枚举常量名称必须互不相同。
  - 枚举常量的名称必须与其他普通变量不同。
  - 编译器仅将枚举常量视为整数常量。

### 3.4 类型转换

有时在表达式中，我们需要将变量或常量的数据类型进行转换，例如从 float 转换为 int 或从 int 转换为 float 等。C 语言支持两种类型的转换：

- 1. 隐式类型转换。
- 2. 显式类型转换。

### 1. 隐式类型转换

在这种转换类型中，编译器会根据表达式在内部转换类型，而无需用户知晓。例如，如果你编写

```cpp
int num = 34.56;
```

那么 num 将被赋值为 34 而非 34.56。34.56 被视为 double，内部会先从 double 转换为 float，再从 float 转换为 int，最终 34 被赋给变量 num。

再举一个例子，请考虑以下代码片段。

```cpp
int a = 10;
float b = 2.5, c;
c = a + b;
```

在表达式 c = a + b 中，'a' 和 'b' 的类型不同。根据大小，float 大于 int，因此变量 'a' 会在内部转换为 float，然后执行加法运算，所得结果也将是 float 类型。

转换总是从较低数据类型转换为较高数据类型。例如，char 可以转换为 int、long int、float、double 和 long double。同样，int 可以转换为 float、long int 和 long double，以此类推。

### 2. 显式类型转换

在这种转换类型中（也称为类型强制转换），我们显式地将变量或常量的数据类型从一种转换为另一种。例如，

```cpp
int a = 10;
float x = a/3;
```

在上述表达式 x = a/3 中，x 和 3 都是 int 类型，因此输出将是 3.000000 而不是 3.333333，尽管 x 的类型是 float。为了获得所需结果，我们通过以下方式将 a 强制转换为 float：

```cpp
x = (float) a/3;
```

同样，我们也可以编写 a/3.0 以获得相同的结果。

### 3.5 决策：简介

决策语句用于根据特定情况改变程序中语句的执行顺序。如果没有决策语句，程序将按语句顺序串行执行。我们在前面章节给出的程序中已经见过示例。在本章中，我们将编写基于某些决策来控制执行流程的语句。决策可以基于某些逻辑条件的成功或失败来做出。它们允许我们控制程序的流程。可以使用决策语句将这些条件放入程序中。C 语言支持以下决策控制语句：



- (a) if 语句
- (b) if-else 语句
- (c) if-else-if 链式语句
- (d) switch-case 语句。

所有这些决策语句都会检查给定条件，如果条件为真，则执行其 **子块**。如果条件为假，则跳过该块。（**块**是一组用花括号 { 和 } 包围的语句。）所有控制语句都使用关系运算符和逻辑运算符的组合，根据程序员的要求形成条件。

## 1. if 语句

if 语句的一般语法如下：

```
if (condition)
{
    Statements;
    Statements;
    Statements;
    .........;
}
```

if 语句用于根据条件的真假来执行或跳过一组语句。要检查的条件放在关键字 if 后面的圆括号内。

```
/*PROG 3.29 DEMO OF IF STATEMENT */

#include<iostream.h>
void main( )
{
    int x;
    cout << "Enter the value of x\n";
    cin >> x;
    if(x >= 1000)
    {
        cout << "x is greater than or equal to 1000" << endl;
        cout << "You think high" << endl;
    }
    cout << "x is less than 1000";
}
```

输出：
（第一次运行）
Enter the value of x
275
x is greater than or equal to 1000
You think high
x is less than 1000
（第二次运行）
Enter the value of x
90
x is less than 1000

![](img/c847567204fa5bd1eb37c1263c328704_98_0.png)

图 3.29. 程序第一次运行的输出屏幕。

![](img/c847567204fa5bd1eb37c1263c328704_98_1.png)

图 3.30. 程序第二次运行的输出屏幕。

说明：可以在 if 后面的花括号内放置任意数量的语句，它们都将取决于 if 条件。

- 注意：
  - 1. if (x) 等同于 if(x!=0)
  - 2. if (!x) 等同于 if(x==0)

## 2. if-else 语句

在上面的所有程序中，我们都没有编写 if 条件的另一面，即，当条件失败时我们没有采取行动。if-else 结构允许我们这样做。

其一般语法如下：

```
if(condition)
{
    Statements;
    Statements;
    .........;
}
else
{
    Statements;
    Statements;
    .........;
}
```

如果 if 内的条件为真，则执行 `if` 后面块中的所有语句，否则将跳过它们并执行 `else` 部分。

```
/*PROG 3.30 CHECKING THE NUMBER IS EVEN OR ODD USING IF-ELSE STATEMENT*/
#include<iostream.h>
void main( )
{
    int a;
    cout<<"Enter any integer number \n ";
    cin>>a;
    if(a%2==0)
        cout<<"number is even\n";
    else
        cout<<"number is odd\n";
}
输出：
（第一次运行）
Enter any integer number
40
number is even
（第二次运行）
Enter any integer number
17
number is odd
```

![](img/c847567204fa5bd1eb37c1263c328704_100_0.png)

![](img/c847567204fa5bd1eb37c1263c328704_100_1.png)

图 3.31. 程序第一次和第二次运行的输出屏幕。

说明：% 的优先级高于 ==，因此 a%2 与 0 进行比较。如果为真，则数字是偶数，否则数字不是偶数。else 部分仅在 if 部分为假时执行，反之亦然。在程序中，if 和 else 部分各只包含一条要依赖的语句，因此不需要花括号，但如果加上也没有任何害处。条件也可以以以下方式编写：

```
if(num%2!=0)
    printf("number is odd\n");
else
    printf("number is even\n");
```

/*PROG 3.31 TO CALCULATE GROSS SALARY OF THE PERSON.GIVEN BASIC SALARY(BS) AS INPUT.IF BS IS >5000 DA=55% OF BS AND HRA = 15% BS ELSE DA =45% OF BS AND HRA= 10% OF BS*/
#include<iostream.h>
void main( )
{
    float bs,gs,hra,da;
    cout<< "Enter your basic salary"<< endl;
    cin>> bs;
    if(bs < 5000)
    {
        da=(bs*45/100);
        hra=(bs*10/100);
    }
    else
    {
        da=(bs*55/100);
        hra=(bs*15/100);
    }
    gs=bs+da+hra;
    cout<< "Basic salary is "<< bs<< endl;
    cout<< "HRA is "<< hra<< endl;
    cout << "DA is=" << da << endl;
    cout << "Gross salary is=" << gs << endl;
}
输出：
Enter your basic salary
8825
Basic salary is=8825
HRA is=1323.75
DA is=4853.75
Gross salary is=15002.5

![](img/c847567204fa5bd1eb37c1263c328704_101_0.png)

图 3.32. 程序的输出屏幕。

说明：我们在 bs 中输入基本工资。通过 if 条件将基本工资 bs 与 5000 进行比较。根据 if 条件是真还是假，hra 和 da 按照问题中指定的条件计算。

## 3. if-else 的嵌套

if-else 的嵌套是指将一个 if-else 或简单的 if 作为另一个 if-else 或简单 if 语句的一部分。if-else 的嵌套可能有多种语法，我们介绍其中几种：

### 语法-1

```
if(condition)
{
    if(condition)
    {
        Statements;
        Statements;
        Statements;
        ............. .
    }
}
```

在上述情况中，第一个 if 没有 else 部分。

### 语法-2

```
if(condition)
{
    if(condition)
    {
        Statements;
        Statements;
        Statements;
    }
    else
    {
        Statements;
        Statements;
        Statements;
    }
}
else
{
    Statements;
    Statements;
    Statements;
}
```

### 语法-3

```
if(condition)
{
    if(condition)
    {
        Statements;
        Statements;
        Statements;
    }
    else
    {
        Statements;
        Statements;
        Statements;
    }
}
else
{
    if(condition)
    {
        Statements;
        Statements;
        Statements;
    }
    else
    {
        Statements;
        Statements;
        Statements;
    }
}
```

/* PROG 3.32 TO CHECK WHETHER A YEAR IS LEAP YEAR OR NOT VER 1*/
#include<iostream.h>
void main()
{
    int year;
    cout<<"Enter any year\n";
    cin>>year;
    if(year % 100 == 0)
    {
        if(year%400 == 0)
            cout << "The given year is leap year\n";
        else
            cout << "The given year is not a leap year\n";
    }
    else
    {
        if(year % 4 == 0)
            cout << "The given year is leap year\n";
        else
            cout << "The given year is not a leap year\n";
    }
}

输出：
（第一次运行）
Enter any year
2000
The given year is leap year
（第二次运行）
Enter any year
2007
The given year is not a leap year

![](img/c847567204fa5bd1eb37c1263c328704_104_0.png)

图 3.33. 程序第一次和第二次运行的输出屏幕。

说明：如果一年能被 100 和 400 整除，或者不能被 100 整除但能被 4 整除，则该年为闰年。最初，如果 year %100 为零，内部 if 检查 year %400 是否为零。如果是，则该年为闰年，否则不是闰年。如果外部 if 失败，则执行其相应的 else 部分，在其中检查 year % 4 == 0。如果为真，则该年为闰年，否则不是闰年。

/*PROG 3.33 MAXIMUM OF THREE NUMBERS*/

#include<iostream.h>
void main ()
{
    int x,y,z;
    cout << "Enter the three numbers\n";
    cin >> x >> y >> z;
    if((x==y) &&(y==z))
        cout << "All three are equal\n";
    if(x>y)
    {
        if(x>z)
            cout << "Maximum is=" << x << endl;
        else
            cout << "Maximum is=" << z << endl;
    }
    else
    {
        if(y > z)
            cout << "Maximum is=" << y << endl;
        else
            cout << "Maximum is=" << z << endl;
    }
}

输出：
Enter the three numbers
34 765 234
Maximum is=765

![](img/c847567204fa5bd1eb37c1263c328704_105_0.png)

图 3.34. 程序的输出屏幕。

说明：如果所有数字都不相等，我们检查 a > b，如果为真，则表示 a 大于 b，然后我们检查 a > c，如果是这样，则 a 是最大的，否则 c 是最大的。如果最初 a > b 为假，则表示 b 大于 a，然后我们检查 b > c，如果是这样，则 b 是最大的，否则 c 是最大的。

## 4. else-if 链

else-if 链的一般语法如下：

```
if (condition)
    Statements;
else if(condition)
    Statements;
else if(condition)
    Statements;
......;
......;
```

如果第一个 if 条件满足，则执行其所有相关语句并跳过所有其他 else-if。只有在第一个 if 失败时，控制才会到达第一个 else-if。第二个、第三个及其他 else-if 也是如此，具体取决于您的程序要求。也就是说，在这个 else-if 链中，只有一个 if 条件会被满足。

/*PROG 3.34 TO ARRANGE THREE NUMBERS IN ASCENDING ORDER*/
#include<iostream.h>
void main( )
{
    int a,b,c,min,max,mid;
    cout << "Enter the three numbers" << endl;
    cin>> a>> b>> c;
    if(a>b && a>c)
        max=a;
    else if(a>b && b>c)
        max=b;
    else if(c>a && c>b)
        max=c;
    if(a<b && a<c)
        min=a;
    else if(b<a && b<c)
        min=b;
    else if(c<a && c<b)
        min=c;
    mid=(a+b+c)-(min+max);
    cout << "Number in ascending order " << min << " " << mid << " " << max << endl;
}
输出：
Enter the three number
34 57 90
Number in ascending order 34 57 90





![](img/c847567204fa5bd1eb37c1263c328704_107_0.png)

图 3.35. 程序输出屏幕。

解释：在变量 max 中我们存储了三个数中的最大值，在变量 min 中我们存储了三个数中的最小值。mid 是通过从 a、b、c 的和中减去 (min + max) 计算得出的，即 (a + b + c)。

## 5. switch-case 语句

switch-case 语句可用于替换 else-if 链结构。其一般语法如下：

```
switch(expression)
{
    case choice1 :
        statements;
        break;
    case choice2 :
        statements;
        break;
    case choice3 :
        statements;
        break;
    ....................;
    default :
        ....................;
}
```

表达式可以是任何整型或字符型，其结果只能是字符或整数。选项 1、选项 2 和选项 n 是我们要与表达式进行测试的可能值。如果选项 1 到选项 n 中的任何值都与表达式的值不匹配，则执行 default 情况。

### switch-case 语句的一些要点

- switch 语句是一个多分支语句。
- 如果有多个选项可供选择，这种结构化选择很有用。
- switch 语句求值表达式，然后在 case 常量中查找其值。
- 如果值与 case 常量匹配，则执行该特定 case 语句。否则执行 default。
- switch、case 和 default 是保留关键字。
- switch() 中使用的 break 语句将控制权传递到 switch() 块之外。如果错误地未给出 break 语句，则随后的所有 case 都将被执行。

/*PROG 3.35 DEMO OF SWITCH-CASE VER 1*/
#include<iostream.h>
void main( )
{
int num;
cout<<"Enter 0,1 or 2\n";
cin>>num;
switch(num)
{
case 0 :
cout<<"U entered zero\n";
break;
case 1 :
cout<<"U entered one\n";
break;
case 2 :
cout<<"U entered two\n";
break;
default :
cout<<"other than 0,1 or 2\n";
}
}
输出：
请输入 0、1 或 2
1
您输入了 1

![](img/c847567204fa5bd1eb37c1263c328704_108_0.png)

图 3.36. 程序输出屏幕。

解释：要检查的条件放在括号内的 `switch` 中。使用 `case` 语句列出要检查条件的不同值。在第一个 `case` 中，值与 0 进行比较。这类似于编写 `if(num == 0)`。`case` 后面的冒号 : 会被执行。同样，如果 `num` 的值为零，则第一个 case 匹配，该 `case` 下的所有语句都会被执行。同样，如果 `num` 的值为 1，则第二个 `case` 会被执行，其余 `case` 语句也是如此。需要一个 `break` 语句来忽略其余的 `case` 语句，并在找到匹配项时退出 `switch` 块。如果没有任何 `case` 匹配，则执行 `default`。编写 `default` 是可选的。

/*PROG 3.36 DEMO OF SWITCH-CASE VER 2*/
#include<iostream.h>
void main()
{
 int num;
 cout<<"Enter 0,1 or 2\n";
 cin>>num;
 switch(num)
 {
 case 0 : cout<<"U entered zero\n";
 break;
 case 1 : cout<<"U entered one\n";
 case 2 : cout<<"U entered two\n";
 break;
 default :cout<<"Other than 0,1 or 2\n";
 }
}
输出：
请输入 0、1 或 2
2
您输入了 2

![](img/c847567204fa5bd1eb37c1263c328704_109_0.png)

图 3.37. 程序输出屏幕。

解释：`case` 1 中没有 `break` 语句，`case` 2 被假设为真，因此产生该输出。事实上，由于第二个 `case` 中没有 `break` 语句，其余语句被视为第二个 `case` 的一部分，直到找到 `break` 为止。`case` 2 中的 `break` 导致控制权退出 switch。即使 case 2 中没有 break，default 也会被执行。

/*PROG 3.37 TO CHECK GIVEN CHARACTER IS VOWEL OR NOT USING SWITCH CASE VER 3*/

#include <iostream.h>
#include <ctype.h>

void main( )
{
    char ch;
    cout << "Enter any character \n";
    cin >> ch;
    ch=tolower(ch);
    switch(ch)
    {
    default :
        cout << "Not a vowel\n";
        break;
    case 'a' :
    case 'e' :
    case 'i' :
    case 'o' :
    case 'u' :
        cout << "It's a vowel\n";
    }
}
输出：
请输入任意字符
e
它是元音

![](img/c847567204fa5bd1eb37c1263c328704_110_0.png)

图 3.38. 程序输出屏幕。

解释：我们使用了内置函数 tolower 将字符从大写转换为小写。然后将其存回 ch 中。需要包含头文件 ctype.h。现在，无论您以大写还是小写输入元音，它都以小写形式传递到 switch 块中，用于检查 ch 是否为五个元音中的任何一个。

## 3.6 使用 goto 进行无条件分支

goto 语句用于将程序控制权从一个点转移到另一个点。事实上，它使程序控制权跳转到由标签指定的语句。使用 goto 进行这种无条件控制转移称为分支。标签必须位于使用 goto 的同一函数中。goto 语句的一般语法如下：

```
goto label;
```

我们通过一个程序来理解 goto 的用法。

/*PROG 3.38 DEMO OF GOTO VER 1*/
#include<iostream.h>
#include<math.h>
void main( )
{
int x;
start :
cout << "Enter +ve number\n";
cin >> x;
if(x<0)
goto start;
cout << "sqrt of number is" << sqrt(x) << endl;
}
输出：
请输入正数
-30
请输入正数
40
数字的平方根是 6.32456

![](img/c847567204fa5bd1eb37c1263c328704_111_0.png)

图 3.39. 程序输出屏幕。

解释：start : 被称为标签。start 是标签名称，后面必须跟一个冒号 :。任何有效的标识符名称都可以作为标签名称。当输入负数且 if 条件返回真时，控制权使用 goto start; 语句转移回 start。在程序中，跳转是向后的，控制权被转移到 goto start; 语句之前，因此是向后跳跃。如果它在 goto start; 之后，则是向前跳跃。

/*PROG 3.39 LOOP CREATION USING GOTO STATEMENT*/
#include<iostream.h>
void main( )
{
int n=0;
cout<<"Loop starts\n";
loop :
n++;
cout<<"n="<<n<<endl;
if(n<5)
goto loop;
cout<<"Loop Ends\n";
}
输出：
循环开始
n=1
n=2
n=3
n=4
n=5
循环结束

![](img/c847567204fa5bd1eb37c1263c328704_112_0.png)

图 3.40. 程序输出屏幕。

解释：n 的初始值为 0。在标签 loop 处递增，然后打印。使用 if 将 n 的值与 5 进行比较。如果 n<5，则控制权转移回 loop 标签，即同一组代码重复执行有限次数（此处为 5 次）。这就是我们使用 goto 和 if 实现的循环。

### 3.7 循环简介

循环是一组语句重复执行有限或无限次数的过程。C 通过提供三种不同类型的循环来执行循环。循环也可以称为迭代或重复的同义词。循环是几乎所有编程语言（如 C、C++、java、VB、C#、Delphi 等）中最重要的部分。

在实际生活中，我们可以看到许多示例，其中需要执行一些重复性任务，例如计算班级学生的平均分、查找一组员工的最高工资、计数等。

循环是一组语句，在满足特定条件之前反复执行。C 提供三种循环来执行重复操作。

- 1. while
- 2. for
- 3. do-while

使用任何类型的循环时，需要执行三件事：

- 循环控制变量及其初始化。
- 控制循环的条件。
- 控制变量的递增/递减。

#### 3.7.1 while 循环

while 循环的语法很简单：

```
while (condition)
{
    Statements;
    Statements;
    ............;
}
```

{ } 内的语句称为 while 循环的循环体。如果没有花括号，则 while 后面的第一个语句构成 while 循环的循环体。循环体内的所有语句会重复执行，直到 while 括号中指定的条件满足为止。一旦条件变为假，则跳过循环体，控制权转移到循环外的下一条语句。while 后面不应有分号。我们将看到如果这样做会发生什么。





/*PROG 3.40 DEMO OF WHILE LOOP (PRINTING NUMBER 1 TO 10) VER 1*/
#include<iostream.h>
void main()
{
int t=1;
while(t<=10)
{
cout << "t=" << t << endl;
t++;
}
}
输出：
t = 1
t = 2
t = 3
t = 4
t = 5
t = 6
t = 7
t = 8
t = 9
t = 10

![](img/c847567204fa5bd1eb37c1263c328704_114_0.png)

图 3.41. 程序输出屏幕。

说明：在 while 循环中，我们设定的条件 t<=10 称为循环控制变量。t 的初始值为 1。将 t 的值与 10 进行比较，结果为真，因此控制进入 while 循环，循环内的 printf 语句执行，打印 t 的值。然后 t 加 1，即变为 2。控制回到 while 循环的条件处，结果仍为真。此过程持续进行。当 t 的值变为 11 时，while 循环中的条件变为假，控制跳出循环。由于循环外没有语句，程序终止。

/*PROG 3.41 MAXIMUM OF N ELEMENTS */

#include<iostream.h>

void main()
{
    int n,max,t=1,m;
    cout << "Enter how many numbers\n";
    cin >> n;
    cout << "Enter the number\n";
    cin >> m;
    max = m;
    while(t <= n-1)
    {
        cout << "Enter the number\n";
        cin >> m;
        if(max < m)
        max = m;
        t++;
    }
    cout << "Maximum element is" << max << endl;
}

输出：
ENTER how many numbers
3
Enter the number
10
Enter the number
20
Enter the number
30
Maximum element is 30

![](img/c847567204fa5bd1eb37c1263c328704_116_0.png)

说明：最初输入元素个数为 n。第一个数在循环外输入，并假设为最大值；该数存储在 max 中。然后其余数在循环内输入。每次迭代时，将输入的数与 max 比较，如果 max 小于输入的数，则该数为最大值。通过 if 语句进行检查。最后，当控制从 while 循环出来时，显示 max。

## break 语句

break 语句用于在条件变为假之前提前退出循环。我们在 switch-case 语句中见过 break 的一种用法。当在 while 循环或稍后将看到的任何循环中遇到 break 语句时，控制立即转移到循环外的第一条语句，即循环被提前退出。如果存在循环嵌套，break 只会退出包含它的当前循环。

让我们编写一些使用 break 语句的程序。

/*PROG 3.42 DEMO OF BREAK STATEMENT*/
#include<iostream.h>
void main()
{
    int x = 1;
    while(x <= 5)
    {
    if(x == 3)
    break;
    cout << "Inside the loop x=" << x << endl;
    x++;
    }
    cout << "Outside the loop x=" << x << endl;
}

![](img/c847567204fa5bd1eb37c1263c328704_117_0.png)

输出：
Inside the loop x = 1
Inside the loop x = 2
Inside the loop x = 3

图 3.43. 程序输出屏幕。

说明：当 x 为 3 时，if 条件为真，if 语句的主体是单个 break 语句，因此 break 之后循环中的所有语句都被跳过，控制转移到循环后的第一条语句，即 printf，它打印 outside the loop x = 3。

/*PROG 3.43 TO CHECK WHETHER THE NUMBER IS PRIME OR NOT*/
#include<iostream.h>
void main()
{
int num,flag=0,c=2;
cout<<"Enter the number\n";
cin>>num;
while(c<num/2)
{
if(num%c==0)
{
flag=1;
break;
}
c++;
}
if(flag)
cout<<"Number is prime\n";
else
cout<<"Number is not prime\n";
}

输出：
Enter the number
17
Number is prime

![](img/c847567204fa5bd1eb37c1263c328704_118_0.png)

图 3.44. 程序输出屏幕。

说明：如果一个数能被 1 和它本身整除，则该数为质数，例如 1、3、5、7、11、13、17、19、19、23 等等。要检查一个数是否为质数，我们从计数器 c=2 开始（每个数都能被 1 整除），一直持续到 c<=num/2，因为没有一个数能被大于其自身一半的数完全整除。例如，12 不能被 7、8、9、10、11 整除，这些数都大于 6。因此，我们检查该数是否能被任何 c<=num/2 的数整除，如果能，则它不可能是质数，我们将 flag 设为 1 并跳出循环。flag 在开始时初始化为 0，因此如果 num%c==0 为真，控制将 flag 设为 1，表示该数不是质数；否则 flag 保持为 0，表示控制从未转移到 if 块中，即该数是质数。所以在循环外，我们检查 flag 的值并相应打印。

## continue 语句

continue 语句会跳过 continue 之后的其余语句，并继续循环的下一次迭代。因此，我们可以根据 if 语句给出的某个条件，使用 continue 语句跳过循环中的若干条语句。

continue 语句的语法很简单：

```
continue;
```

让我们编写一个程序来演示 continue 语句。

/*PROG 3.44 DEMO OF CONTINUE STATEMENT*/
#include<iostream.h>
void main()
{
int t=0;
while(t<=10)
{
t++;
if(t%2)
continue;
cout<<"\t"<<t<<"\t"<<endl;
}
}

![](img/c847567204fa5bd1eb37c1263c328704_119_0.png)

输出：
t = 2
t = 4
t = 6
t = 8
t = 10

图 3.45. 程序输出屏幕。

说明：当 t 为奇数时，if 条件体中的 continue 会导致循环继续下一次迭代，跳过 printf 语句。如果数字是偶数，则直接打印该数字，因为 continue 本身被跳过了。

#### 3.7.2 for 循环

这是本节将要考察的第二个循环。for 循环是程序员最常使用的循环，仅仅因为它的简单性。for 循环的语法如下：

```
for (initialization; condition; increment/decrement)
{
    Statements;
    Statements;
    ........;
}
```

for 循环还有其他各种语法，我们将在稍后看到。

/**PROG 3.45 DEMO OF FOR LOOP VER 1*/
#include<iostream.h>
void main()
{
    int t;
    for(t = 1; t <= 5; t++)
    cout<<"t="<<t<<endl;
}

![](img/c847567204fa5bd1eb37c1263c328704_120_0.png)

输出：
t = 1
t = 2
t = 3
t = 4
t = 5
t = 6
t = 7
t = 8
t = 9
t = 10

图 3.46. 程序输出屏幕。

说明：for 循环的第一部分 t = 1 是初始化，即我们为循环计数器 t 提供初始值 1。下一条语句 t<=10 是测试条件，当条件为真时循环运行。最后一部分是循环增量，它先令 t = 1，然后检查条件是否为 t<=10，如果是，则执行 for 之后的下一条语句，即 printf()。请回顾，由于 for 循环后没有花括号，只有第一条语句被视为 for 循环的主体。然后它转到增量 t 的值，检查测试条件并执行 printf()。这将持续到条件 t<=10 为真。一旦条件变为假，在此例中 t = 11，控制跳出循环，程序终止。

编写 for 循环有多种语法，请参见接下来的几个程序。

/*PROG 3.46 FOR LOOP SYNTAX-1 VER 1*/

#include<iostream.h>
void main()
{
int t;
t = 10;
for(; t <= 100; t += 10)
cout << " " << t;
}
输出：
10 20 30 40 50 60 70 80 90 100

![](img/c847567204fa5bd1eb37c1263c328704_121_0.png)

图 3.47. 程序输出屏幕。

说明：在这个程序中，我们省略了初始化部分，并将其放在了 for 循环之前，但分号 (;) 在 for 循环中仍然是必须的。上面程序中此类 for 循环的一般语法如下：

```
for ( ; condition; increment/decrement)
{
    Statements;
}
```

/* PROG 3.47 FOR LOOP SYNTAX2 VER 2*/

#include<iostream.h>
void main()
{
int t;
for(t = 1; t <= 10;)
{
cout << " " << t;
t++;
}
}
输出：
1 2 3 4 5 6 7 8 9 10

![](img/c847567204fa5bd1eb37c1263c328704_122_0.png)

图 3.48. 程序 3.47 的输出屏幕。

说明：在这个程序中，我们在花括号内编写了代码。请注意，花括号是必须的，因为你有两条语句，我们希望将其作为 `for` 循环的主体。一般语法如下：

```
for (initialization; condition;)
{
    Statements;
    Increment/decrement;
}
```

/*PROG 3.48 FOR LOOP SYNTAX3 VER 2*/
#include<iostream.h>
void main()
{
int t;
for(t = 1; t <= 10;)
cout << t;
t ++ ;
}
输出：
1 1 1 1 1 1 1 1 1 1 ............ (INFINITE TIMES)

![](img/c847567204fa5bd1eb37c1263c328704_122_1.png)

图 3.49. 程序输出屏幕。

说明：由于 `for` 循环后没有花括号，只有第一条语句被视为 `for` 循环的主体，而 `t++` 不被视为 `for` 循环的一部分，因此 `t<=10` 始终为真，结果是无限循环。





/*PROG 3.49 FOR LOOP SYNTAX-4 VER*/
#include<iostream.h>
void main()
{
int t;
for(t=1;t<=10;)
cout<<" "<<t++;
}
OUTPUT:
1 2 3 4 5 6 7 8 9 10
```

![](img/c847567204fa5bd1eb37c1263c328704_123_0.png)

图 3.50. 程序输出屏幕。

说明：已修正上述程序中的错误。在打印 t 的值后，它会递增（由于后置递增）。for 循环工作正常，并打印 1 到 10。

/*PROG 3.50 FOR LOOP SYNTAX-3 VER 1*/
#include<iostream.h>
void main()
{
int t;
t = 1;
for(;t<=10;)
cout<<" t = "<<t++ << endl;
}
OUTPUT:
t :- 1 t :- 2 t :- 3 t :- 4 t :- 5 t :- 6 t :- 7 t :- 8 t :- 9 t :- 10
```

![](img/c847567204fa5bd1eb37c1263c328704_123_1.png)

图 3.51. 程序输出屏幕。

说明：在本程序中，我们省略了初始化和递增/递减部分，但两边的分号仍然是必要的。一般语法如下：

```
initialization;
for (;condition;)
{
    Statements;
    Increment/decrement;
}
```

## for 循环的嵌套

在许多编程场景中，`for` 循环的嵌套使用最为频繁，也是显示各种图案的最重要用途之一，我们将在即将介绍的程序中看到。

for 循环嵌套的语法如下：

```
for(initialization; condition; increment/decrement)
{
    for(initialization; condition; increment/decrement)
    {
        Statements;
    }
    Statements;
}
```

对于第一个 `for` 循环（外层 `for` 循环）的每次迭代，内层 for 循环都会照常运行，因为它是外层 `for` 循环体的一部分。内层 `for` 循环有自己的一组语句，这些语句会一直执行，直到内层 `for` 循环的条件为 false。请参见下面给出的若干程序：

/*PROG 3.51 TO PRINT THE FOLLOWING PATTERN, INPUT IS NUMBER OF LINES
1
2 2
3 3 3
4 4 4 4
5 5 5 5 5
*/
#include<iostream.h>
void main( )
{
    int line,row,col;
    cout<<"Enter the number of lines"<<endl;
    cin>>line;
    cout<<"The pattern is"<<endl;
    for(row=1;row<=line;row++)
    {
        for(col=1;col<=row;col++)
        cout<<row;
        cout<<"\n";
    }
}
OUTPUT:
Enter the number of lines
4
The pattern is
1
2 2
3 3 3
4 4 4 4
```

![](img/c847567204fa5bd1eb37c1263c328704_125_0.png)

图 3.52. 程序输出屏幕。

说明：我们在程序中使用了两个 for 循环。一个用于控制行数，第二个用于控制列数。最初假设 line = 4，因此外层 for 循环运行四次。第一次运行时，row = 1，内层循环只运行一次。cout<<"\n" 语句位于第二个 for 循环内，因此在打印 1 后会换行。当控制第二次进入外层 for 循环时，row 的值为 2，内层循环重新开始，将 col 的值设为 1，此时内层循环运行两次，打印 row 的值（即 2）两次。此过程持续到 row <= 4。

/*PROG 3.52 TO PRINT THE FOLLOWING PATTERN, INPUT IS NUMBER OF LINES
1
0 1
1 0 1
0 1 0 1
1 0 1 0 1
*/
#include<iostream.h>
void main( )
{
    int line,row,col;
    cout<<"Enter the number of lines"<< endl;
    cin>> line;
    cout<<"The pattern is"<< endl;
    for(row=1; row <= line;row++ )
    {
        for(col=1;col<=row;col++ )
        {
            if(row%2 == 0)
            cout<<(col%2);
            else
            cout<<(col%2);
            cout<<" \n";
        }
    }
}
OUTPUT:
Enter the number of lines
4
The pattern is
1
01
101
0101
```

![](img/c847567204fa5bd1eb37c1263c328704_126_0.png)

图 3.53. 程序输出屏幕。

说明：仔细观察图案。在偶数行上，我们有一种图案；在奇数行上，我们有另一种图案。对于偶数行，即 row = 2, 4, 6……，如果打印 col % 2 的补码，就能得到所需的图案。对于 row = 1, 3, 5……，我们只需打印 col % 2。

#### 3.7.3 do-while 循环

最后一个循环是 do-while 循环。其语法如下：

```
do
{
Statements;
Statements;
Statements;
.........;
.........;
} while (condition);
```

它与 while 循环类似，区别在于条件在末尾检查，而不是在开头检查。

/**PROG 5.35 DEMO OF DO-WHILE LOOP*/

#include<iostream.h>
void main( )
{
int t=1;
do
{
cout << t << endl;
t ++ ;
}while(t <= 15);
}

OUTPUT:
1
2
3
4
5
6
7
8
9
10
```

![](img/c847567204fa5bd1eb37c1263c328704_128_0.png)

图 3.54. 程序输出屏幕。

说明：do-while 循环与 while 循环类似，区别在于条件在末尾检查。循环以 do 开头，后跟代码块，在代码块末尾编写 while 条件。while 是 do-while 循环的一部分，并且必须以分号结束。最初 t 的值为 1，通过 printf 打印，然后 t 变为 2。在代码块末尾，条件为 true，控制权转回 do 块，过程继续。

## 关于 do-while 循环的若干重要要点

- 它也称为底部测试循环或退出控制循环，因为条件位于循环底部。
- 无论块末尾给出的条件如何，循环至少运行一次。
- do-while 循环主要用于编写菜单驱动程序。

/*PROG 3.54 TO FIND NUMBER OF DIGITS IN A GIVEN NUMBER TILL SINGLE DIGIT*/
#include<iostream.h>
void main( )
{
 int num,r;
 int sum=0,save;
 num=0;
 cout<<"Enter the number\n";
 cin>>num;
 do
 {
 sum=0;
 while(num!=0)
{
    r=num%10;
    sum=sum+r;
    num=num/10;
}
if(sum>9)
    num=sum;
}while(num>9);
cout<<"Sum of digits up to single digit"
    <<"is :-"<<sum<<endl;
}
```

OUTPUT:
Enter the number
4275
Sum of digits up to single digit :- 9

![](img/c847567204fa5bd1eb37c1263c328704_129_0.png)

图 3.55. 程序输出屏幕。

说明：例如，数字为 4275，则各位数字之和为 4+2+7+5=18。由于 18 大于 9，我们重复该过程，得到结果 1+8 = 9。此时答案是一位数，因此停止过程。在求各位数字之和的程序中，我们使用了 while 循环，但对于求各位数字之和直到一位数，我们使用了 do-while 循环。当 sum > 9 时，sum 赋值给 num，对于这个 num，使用 do-while 循环确定各位数字之和。

### 3.8 供思考的要点

- 赋值运算符（=），两侧各有两个操作数。右侧操作数的值被赋给左侧的操作数。
- 算术赋值运算符，+=、-=、*=、/= 和 %=，它们是算术运算符与赋值运算符的组合。
- 一元负运算符（-），返回数值的相反数。
- 递增运算符的两个版本，++。你知道在 ++x 中，++ 运算符称为前递增运算符；而在 x++ 中，++ 是后递增运算符。
- 递减运算符的两个版本，- -。你已经学到，例如，在 --x 中，-- 运算符是前递减运算符，而在 x-- 中，-- 称为后递减运算符。
- C 中的六个关系运算符：==（等于）、!=（不等于）、>（大于）、<（小于）、>=（大于或等于）和 <=（小于或等于）。
- 如何通过在数据前加上强制类型转换运算符来更改数据类型。
- sizeof 运算符返回指定数据类型可以占用的字节数。你可以使用该运算符来测量机器上数据类型的大小。
- 逻辑 AND 运算符（&&）仅在其两个操作数（即表达式）都为 TRUE 时才返回 1。否则，运算符返回 0。
- 逻辑 OR 运算符（||）仅在其两个操作数都为 FALSE 时才返回 0。否则，运算符返回 1。
- 逻辑非运算符（!）反转其操作数的逻辑值。
- 有六个位操作运算符：按位 AND 运算符（&）、按位 OR 运算符（|）、按位 XOR 运算符（^）、按位取反运算符（~）、右移运算符（>>）和左移运算符（<<）。
- 条件运算符（? :）是 C++ 中唯一可以接受三个操作数的运算符。
- 程序的一项重要任务是指示计算机根据指定的分支条件跳转到代码的不同部分。
- if 语句是 C++ 中用于条件分支的非常重要的语句。
- if 语句可以嵌套，以便在程序中做出一系列决策。
- if-else 语句是 if 语句的扩展。
- switch 语句可以帮助你在代码中需要做出不止一两个决策时，使程序更具可读性。
- case 和 default 关键字，后跟冒号（:）和一个整数值，在 switch 语句中用作标签。
- break 语句可用于退出 switch 结构或循环（通常是无限循环）。
- continue 语句用于让你在循环内部停留，同时跳过某些语句。
- goto 语句使计算机能够跳转到计算机中的其他位置。不建议使用此语句，因为它可能导致程序不可靠且难以调试。
- 循环可用于重复执行同一组语句，直到满足指定条件。
- 循环使你的程序更加简洁。
- C++ 中用于循环的三个语句是 for、while 和 do-while。
- for 语句中有三个表达式字段。第二个字段包含用作指定条件的表达式。
- for 语句不以分号结尾。
- 空的 for(;;) 语句可用于形成无限循环。





- 多个表达式，用逗号分隔，可以在 `for` 语句中使用。
- `while` 语句中只有一个表达式字段，该表达式用作指定条件。
- `while` 语句不以分号结尾。
- `while (1)` 语句可以创建一个 `infinite loop`。
- `do-while` 语句将其表达式放在循环的 `bottom` 处。
- `do-while` 语句确实以分号结尾。
- 在嵌套循环中，内层循环必须先完成，外层循环才能恢复其迭代。

## 练习

## A. 判断题

- 1. 表达式 `++ (+4+6)` 是一个有效的表达式。
- 2. `+++p` 将 `p` 的值增加 2。
- 3. `char` 数据类型在内存中始终占用两个字节。
- 4. 赋值操作在程序执行期间进行。
- 5. 表达式 `++(x + y)` 是一个有效的表达式。
- 6. 按位取反运算符 `~` 是一个二元运算符。
- 7. 赋值 `a*=b;` 是一个有效的赋值。
- 8. `sizeof` 是一个关键字，但不是函数。
- 9. 构造 `if (a > b);` 是 `if` 的正确语法。
- 10. C++ 支持 `if-else-then` 构造。
- 11. `if(x)` 意味着 `if(x > 0)`。
- 12. `switch-case` 是选择性控制结构。
- 13. 在 C++ 中，用于决策的是 `if-else-endif`。
- 14. `continue` 可以在 `switch-case` 内部使用。
- 15. `goto` 用于 `switch-case` 内部。
- 16. 在 `do-while` 中，分号放在 `while` 之后，这是强制性的。
- 17. 在 `while` 中，分号放在 `while` 之后，这是强制性的。
- 18. 一种类型的循环可以嵌套在另一种类型的循环中。
- 19. `continue` 和 `break` 不能在循环中一起使用。
- 20. `for` 循环中可放置的初始化最大数量仅为 2 个。
- 21. `continue` 语句会导致循环提前退出。
- 22. C++ 支持 `repeat-until` 循环。
- 23. 循环用于控制程序的执行。

## B. 填空题

- 1. 表达式 (`double (22/7)`) 的结果是 ............ 。
- 2. 取模运算符只能应用于 ................ 类型。
- 3. 对一个数左移相当于 ............ 。
- 4. 运算符 `%` 和 `/` 的第二个操作数必须是 ............ 。
- 5. 赋值运算符使用 ............ 的结合性。
- 6. 表达式 `(float)(27/7)` 的结果是 ............ 。
- 7. 按位与的符号是 ............，逻辑与的符号是 ............ 。
- 8. 在 C++ 中，有 ............ 种声明常量的方法。
- 9. `if(x)` 等同于 ............ 。
- 10. ............ 可以放在 `switch-case` 语句中的任何位置。
- 11. 在 `switch` 中，只能使用 ............ 表达式。
- 12. `if` 在 C++ 中用于 ............ 。
- 13. 在编程中应避免使用 ............ 。
- 14. 在 `else-if` 链中，一次只能使用 ............ 个条件。
- 15. 对于字符操作函数，使用的头文件是 ............ 。

## C. 回答以下问题

- 1. 解释 C++ 中可用的不同类型的运算符。
- 2. 解释 C++ 中的各种一元运算符。
- 3. 描述逻辑运算符及其返回值。
- 4. 关系运算符是什么？
- 5. 解释 C++ 中的三元运算符。
- 6. `=` 和 `==` 之间有什么区别？
- 7. 解释算术运算中运算符的优先级。
- 8. 为什么按位运算符有用？解释它们适用的场景。
- 9. 为什么需要类型转换？
- 10. 你对类型强制转换有什么理解？给出隐式和显式类型转换的示例。
- 11. 逗号 (`,`) 和条件 (`?`) 运算符的用途是什么？
- 12. 除法和取模除法操作有什么区别？
- 13. ASCII 码是什么？列出数字 1 到 9、A 到 Z 和 a 到 z 的代码。
- 14. `switch-case` 语句的局限性是什么？
- 15. 可以在 `if` 语句中使用多个 `else` 吗？
- 16. 可以在 C++ 的 `switch-case` 中使用多个 `default` 语句吗？
- 17. 可以将 `default` 语句放在 `switch-case` 结构的任何位置吗？
- 18. 说明避免使用 `goto` 语句的原因。
- 19. 为什么 `break` 语句在 `switch-case` 结构中是必不可少的？还有哪些其他函数或关键字可以代替 `break` 语句？
- 20. 分别说明 `if...else` 和 `switch-case` 语句中 `else` 和 `default` 语句的用法。
- 21. 借助示例解释 `break` 和 `goto`。
- 22. 为什么在编程中不鼓励使用 `goto` 语句？
- 23. 什么是循环？为什么在程序中它是必要的？
- 24. 如果创建一个永不结束的循环会发生什么？
- 25. `(0)` 和 `(1)` 之间有什么区别？`while` 循环如何使用这些值？

## D. 脑力训练

- 1. 编写一个程序，输入一个数（<100 且 >15）。使用 `%` 和 `/` 运算符按逆序显示该数字。
- 2. 编写一个程序，将输入的温度从摄氏度转换为华氏度。
- 3. 编写一个程序，输入一个四位数，并使用 `%` 和 `/` 运算符求其各位数字之和。
- 4. 编写一个程序，显示所有字母（大写和小写）及其 ASCII 值。
- 5. 编写一个程序，输入两个数并比较它们。如果第一个大于第二个，求两个数的商；否则，求两个数的积。
- 6. 编写一个程序，使用三元运算符打印输入的数字是偶数还是奇数。
- 7. 编写一个程序，计算表达式 2X + 3Y - 10 的值。X 和 Y 的值应从用户处获取。
- 8. 编写一个程序，将两个浮点数相乘，并以指数计数法打印双精度乘积。
- 9. 编写一个程序，对给定数字从 R 到 S 的位进行取反，并以二进制、八进制和十六进制形式打印操作后数字的值。
- 10. 编写一个程序，实现 8 位数字的带进位二进制加法。
- 11. 编写一个程序，将一个数移位 4 位，并将移位的位存储在另一个数中。程序应打印由移位位组成的数的十进制和二进制值。
- 12. 编写一个程序，输入两个数并找出较小的一个。使用条件运算符。
- 13. 编写一个程序，将输入的数右移三位并显示结果。
- 14. 编写一个程序，将输入的数左移三位并显示结果。
- 15. 编写一个程序，检查选民是否有投票资格。如果他的/她的年龄等于或大于 18，显示 "Eligible"；否则，显示 "Not eligible"。
- 16. 编写一个程序，检查三个提供的正整数是否可以构成三角形。
- 17. 编写一个程序，检查三角形是否为直角三角形。
- 18. 编写一个程序，判断一个数是否能被 2、3、4、5 和 6 整除。
- 19. 编写一个 C++ 程序，仅使用 `if` 和 `goto` 找出 10 个数中的最大值。
- 20. 编写一个 C++ 程序，读取 x 的值并计算以下函数。

```
Y = 1 for x > 0
Y = 0 for x = 0
Y = -1 for x < 0
```

- 21. 编写一个程序，计算以下工作的账单金额。
  - (a) 护照照片扫描和打印 ₹ 5。
  - (b) 扫描和打印（超过 10 份）₹ 3。

- 22. 编写一个程序，计算上网账单。条件如下：
  - (a) 1 小时 – ₹ 20
  - (b) ¼ 小时 – ₹ 15
  - (c) 5 小时 – ₹ 90

- 23. 店主应输入客户花费的小时数。

- 24. 编写一个程序，计算对 1 到 9 的数字执行模 2 运算所得余数的总和。

- 25. 假设你为六位客人举办晚宴，但你的桌子只能坐四人。六位客人中有四位可以在桌旁以多少种方式坐下？六位客人中的任何一位都可以坐在第一把椅子上。剩下的五位中的任何一位可以坐在第二把椅子上。剩下的四位中的任何一位可以坐在第三把椅子上，剩下的三位中的任何一位可以坐在第四把椅子上。（最后两位将不得不站着。）因此，六位客人在四把椅子上的可能排列数是 6*5*4*3，即 360。编写一个程序，计算任何数量的客人和任何数量的椅子的可能排列数。（假设客人永远不会少于椅子。）不要把这弄得太复杂。一个简单的 `for` 循环就足够了。




## 第 4 章 C++中的运算符和引用

### 4.1 引言

本章讨论C++引入的所有新运算符。它还讨论了一些C不支持的C++新特性。既在C中又在C++中的运算符已在第3章中讨论。将讨论C++的一个新特性“引用”。C++的新运算符如下表所示：

### 表4.1 C++中的新运算符

| 序号 | 运算符 | 含义 |
|---|---|---|
| 1. | :: | 作用域解析运算符 |
| 2. | >> | 提取运算符 |
| 3. | << | 插入运算符 |
| 4. | ::* | 成员指针声明 |
| 5. | ->* | 成员指针运算符[用于解引用] |
| 6. | .* | 成员指针运算符[用于解引用] |
| 7. | new | 动态内存分配器 |
| 8. | delete | 动态内存释放器。 |

我们在前一章展示的几乎所有程序中都见过>>和<<的用法。因此，我们从作用域解析运算符开始讨论。

### 4.2 作用域解析运算符

运算符::在C++中称为作用域解析运算符。该运算符用于两个目的：

- 用于访问全局变量。
- 识别类成员所属的类。

我们将理解第一个。第二个将在介绍类时讨论。在C++中，可以使用{和}创建块。在该块内声明的任何变量仅限于该块。现在，如果在某个块中声明的变量与同名的全局变量，则优先使用局部变量。如果我们也想在块中使用同名的全局变量怎么办？作用域解析运算符在这些情况下很有帮助。要访问任何全局变量（例如gb），可以写成:: gb。现在，如果我们有一个局部变量gb，则可以直接引用gb来访问该变量。也就是说，作用域解析运算符::允许我们在局部变量和全局变量同名时使用变量的全局版本。

如果一个块包含在另一个块中，且两者都有同名变量，则优先使用内层块。外层块的变量可以在内层块中使用，但反之则不行。

下面展示了作用域解析运算符的多个使用示例。

```
/*PROG 4.1 DEMO OF SCOPE RESOLUTION OPERATOR :: VER 1*/
#include<iostream.h>
#include<conio.h>
int num=100;
void main()
{
int num=30;
clrscr();
cout<<"In main\n";
cout<<"Local num="<<num<<"\n";
cout<<"Global num="<< :: num<<endl;
{
int num=40;
cout<<"In block1\n";
cout<<"Local num="<<num<<"\n";
cout<<"Global num="<< :: num<<endl;
}
{
int num=50;
cout<<"In block2\n";
cout<<"Local num="<<num<<"\n";
cout<<"Global num="<< :: num<<endl;
}
getch();
}
```

输出：
In main
Local num = 30         Global num = 100
In block1
Local num = 40         Global num = 100
In block2
Local num = 50         Global num = 100

解释：如前所述，::称为作用域解析运算符。任何全局变量（例如gb）都可以通过写成::gb在程序的任何位置访问。在程序中，我们在四个位置声明了num：一个是全局，第二个在main函数中，第三个在一个块中，第四个在第二个块中。可以使用{和}创建块。一个块中的变量num只能在该块内使用，但main中的num可以在main函数的任何位置使用。全局num可以通过写成::num来访问。基于此，我认为很容易理解程序的输出。

/*PROG 4.2 DEMO OF SCOPE RESOLUTION OPERATOR :: VER 2*/

#include<iostream.h>
#include<conio.h>
int num = 100;
void main()
{
 int num = 30;
 cout << "In main\n";
 cout << "Local num =" << num << "\t";
 cout << "Global num =" << :: num << endl;
 int copynum = num;
 {
 int num = 40;
 cout << "In block 1\n ";
 cout << "Local num =" << num << "\t";
 cout << "Global num =" << :: num << "\t";
 cout << "num of main =" << copynum << endl;
 }
 {
 int num = 50;
 cout << "In block 2\n";
 cout << "Local num =" << num << "\t";
 cout << "Global num =" << :: num << "\t";
 cout << "Num of main =" << copynum << endl;
 }
 getch();
}
```

输出：
In main
Local num = 30   Global num = 100
In block1
Local num = 40   Global num = 100
In block2
Local num = 50   Global num = 100
In main
Local num = 30   Global num = 100
In Block 1
Local num = 40   Global num = 100   num of main = 30
In block 2
Local num = 50   Global num = 100   Num of main = 30

解释：在之前的程序中，我们无法在任何块中使用main中声明的num，且局部变量num优先于main中的num。但在这里，我们将main中的num保存在一个新变量copynum中。现在，我们可以使用这个copynum变量在任何块中打印main中num的值。

/*PROG 4.3 DEMO OF SCOPE RESOLUTION OPERATOR :: VER 3*/

#include<iostream.h>
#include<conio.h>
int num = 100;
char *str="I am Global";
void main()
{
    int num = 30;
    clrscr();
    char *str="I am in main\n";
    cout << str;
    cout << "\nLocal num = " << num << "\n";
    :: num = :: num + 10;
    cout << "\nGlobal num = " << :: num << endl;
    cout << "\nGlobal str = " << :: str << endl;
    {
        int num = 40;
        char *str="I am in block\n";
        cout<<str;
        cout<<"Local num = "<< num <<endl;
        :: num = :: num*2;
        cout<<"Global num = "<< :: num<<endl;
        cout<<"Global str = "<< :: str<<endl;
    }
    {
    int num=50;
    char *str="I am in block 2\n";
    cout<<str;
    cout<<"Local num = "<< num <<endl;
    :: num = :: num/2;
    cout<<"Global num = "<< :: num<<endl;
    cout<<"Global str = "<< :: str<<endl;
    }
    getch();
}
```

输出：
I am in main
Local num = 30 Global num = 110
Global str = I am Global
I am in block1
Local num = 40 Global num = 220
Global str = I am Global
I am in block 2
Local num = 50 Global num = 110
Global str = I am Global

解释：在程序中，我们定义了一个char*类型的全局变量str，以及一个int类型的num。我们还对全局num进行了算术运算（如粗体所示）。其余部分易于理解

/*PROG 4.4 DEMO OF SCOPE RESOLUTION OPERATOR :: VER 4*/
#include<iostream.h>
#include<conio.h>
int g1;
float g2;
char g3[10];
void main()
{
    int g1;
    float g2;
    char g3[10];
    clrscr();
    cout << "\nEnter an int, float and a string for global data\n";
    cin >> g1 >> g2 >> g3;
    cout << "\nEnter an int,float and a string for local data\n";
    cin >> g1 >> g2 >> g3;
    cout << "\nLocal Data\n";
    cout << g1 << "<" << g2 << "<" << g3 << endl;
    cout << "\nGlobal Data\n";
    cout << :: g1 << "<" << :: g2 << "<" << :: g3 << endl;
    getch();
}
```

输出：
Enter an int, float and a string for global data
234 56.78 Hari
Enter an int, float and a string for local data
456 34.56 Pandey
Local Data
456 34.560000 Pandey
Global Data
234 56.779999 Hari

解释：就像我们为局部变量赋值一样，也可以为全局变量赋值。在程序中，我们有三个全局变量：:: g1和g2，类型分别为int和float，g3为大小为10的char类型数组。在main中，我们有相同类型和相同名称的局部变量。为了区分它们，我们再次使用:: 。

/*PROG 4.5 DEMO OF SCOPE RESOLUTION OPERATOR :: VER 5*/
#include<iostream.h>
#include<conio.h>
int g1;
g1=123;
float g2;
g2=123.45;
char *g3;
g3="Global";
void main()
{
    clrscr();
    cout<<"Global data\n";
    cout<< :: g1<<"<"<< :: g2<<"<"<< :: g3<<endl;
    getch();
}
输出：
Multiple Errors

解释：全局变量必须在声明时初始化。不能将全局变量的声明和初始化分开。你会得到编译错误：缺少存储类或类型说明符。

/*PROG 4.6 DEMO OF SCOPE RESOLUTION OPERATOR :: VER 6*/
#include<iostream.h>
#include<conio.h>
int num=20;
void main()
{
int num=30;
clrscr();
cout<<"Local num\n";
cout<<"Value = "<<num<<" address = "<<&num<<endl;
cout<<"Global num\n";
cout<<"Value = "<< :: num<<" address = "<<& :: num<<endl;
getch();
}
输出：
Local num
Value = 30 address = 0x8fdcff4
Global num
Value = 20 Address = 0x8fdc00aa

解释：该程序简单演示了如何获取全局数据的地址。

### 4.3 引用变量

引用变量是C++中的一个新概念。引用变量是可以获取先前定义的变量或任何常量引用的变量。例如：

```
int x = 10;
int &refx = x;
```





代码行 `int & refx = x;` 创建了一个引用变量 refx，它包含变量 x 的引用。为变量创建引用意味着为该变量创建一个新名称，即在上述情况下，refx 和 x 都指向同一内存位置。对这两个变量 refx 或 x 中的任何一个所做的任何更改都会反映到另一个变量。假设 x 的初始值为 10；当我们写 x++ 并显示 refx 时，我们将得到 11。如果我们现在写 refx++ 并显示 x 的值，我们将得到 12。下面给出的图显示内存位置的地址是 1020，但它有两个名称 x 和 refx。如果我们现在尝试打印 &x 或 &refx，我们将得到 1020。

![](img/c847567204fa5bd1eb37c1263c328704_142_0.png)

定义引用变量的一般语法是：

```
data_type &reference_name = referent;
```

这里 & 不被理解为地址运算符。例如，int & 意味着对 int 的引用。引用变量在声明时必须初始化，即，如果你写 int & x; 然后再写 x = y 将是无效的。

```
/*PROG 4.7 DEMO OF REFERENCE VARIABLE VER 1*/
#include<iostream.h>
#include<conio.h>
void main( )
{
int x=10;
int &refx=x;
clrscr( );
refx++;
cout<<"x="<<x<<endl;
cout<<"refx="<<refx<<endl;
getch( );
}
OUTPUT :
x=11
refx=11
```

说明：语句 int &refx = x; 创建了一个引用变量 refx，它包含变量 x 的引用。如前所述，引用变量必须初始化。你不能写 int &refx。创建引用就像为同一个变量创建一个新名称，因此对 refx 所做的任何更改都会发生在 x 中，反之亦然。所以输出如下。

```
/*PROG 4.8 DEMO OF REFERENCE VARIABLE VER 2*/
#include<iostream.h>
#include<conio.h>
void main()
{
    float f=23.34;
    float &reff=f;
    char *s="hello";
    char * &refs=s;
    reff++;
    cout<<"f="<<f<<"\t"<<"reff="<<reff<<endl;
    f++;
    cout<<"f="<<f<<"\t"<<"reff="<<reff<<endl;
    *s='M';
    cout<<"s="<<s<<"\t"<<"refs="<<refs<<endl;
    *refs='P';
    cout<<"s="<<s<<"\t"<<"refs="<<refs<<endl;
    getch();
}
OUTPUT :
f= 24.34 reff =24.34
f= 25.34 reff =25.34
s=Mello refs =Mello
s=Pello refs =Pello
```

说明：在程序中我们有两个引用变量：一个是 float 变量 f 的 reff，另一个是 char* 变量 s 的 refs。注意如何为字符串创建引用变量。在程序中我们两次更改变量 f 的值。一次是通过其自身，第二次是通过引用变量 reff。由于两个名称都指向同一位置，一个所做的更改会显示给另一个。总体效果是 f 的值递增两次。所以输出如下。由于 refs 包含 s 的引用，写入 *s='M' 会更改字符串 "hello" 的第一个字符。字符串变为 "Mello"。同样，由于 refs 和 s 指向同一内存位置，因此对 s 和 refs 都会输出 "Mello"。下一次更改是通过 refs 在字符串中进行。下次字符串 s 变为 "Pello"。

```
/*PROG 4.9 TAKING REFERENCE OF A REFERENCE VARIABLE VER 1*/
#include<iostream.h>
#include<conio.h>
void main()
{
    char ch = 'p';
    char & rch =ch;
    char & rch1=rch;
    clrscr();
    rch++ ;
    cout<< "ch=" << ch << "rch=" << rch << "rch1=" << rch1 << endl;
    rch1++;
    cout<< "ch=" << ch << "rch=" << rch << "rch1=" << rch1 << endl;
    getch();
}
OUTPUT :
ch=q rch=q rch1=q
ch=r rch=r rch1=r
```

说明：语句 char & rch = ch; 创建了对 ch 的引用 rch。图示如下：

![](img/c847567204fa5bd1eb37c1263c328704_144_0.png)

此图显示具有两个名称 ch 和 rch 的内存单元。在下一条语句 char & rch1=rch; 中，

我们正在为已经是引用变量的 rch1 创建一个引用。因此图现在变为：

![](img/c847567204fa5bd1eb37c1263c328704_144_1.png)

Ch, rch, rch1

即三个不同的名称引用同一内存位置。第一行输出证明了我刚才解释的内容。由于所有三个名称都引用同一位置，通过写入 rch1++ 对 rch1 所做的更改也会影响 ch 和 rch 的值。所以第二行输出。

```
/*PROG 4.10 DEMO OF CONSTANT REFERENCE */
#include<iostream.h>
#include<conio.h>
void main ()
{
int x = 10;
const int & cref=x;
clrscr();
x=20;
cout<< "cref=" << cref << endl;
cref++; // line causes error
cout<< "cref=" << cref << endl;
getch( );
}
OUTPUT :
Error message
Cannot modify a constant object
```

说明：语句 const int &cref= x; 创建了对 x 的常量引用。常量引用无法以任何方式更改。当我们写 x=20; 时，x 会更改；不会生成错误，cref 中的值将是 20。但是当你尝试更改 cref 的值时，你会得到编译错误，因为你无法修改常量引用。

```
/*PROG 4.11 TAKING REFERENCE OF A CONSTANT */
#include<iostream.h>
#include<conio.h>
void main( )
{
 const int x =10;
 int & ref =x;
 clrscr( );
 ref =20;
 cout<< "ref=" << ref << " x=" << x << endl;
 getch( );
}
Output :
ref=20 x=10
```

说明：在程序中，我们将 int 常量的引用取入 ref。通过 ref 我们正在尝试更改 x 的值。Visual Studio C++ 编译器不允许这样做，但在 Turbo C++ 中可以工作。

```
/* PROG 4.12 TAKING REFERENCE OF AN ARRAY*/
#include<iostream.h>
#include<conio.h>
void main( )
{
 int arr[ ]={10,20,30,40,50};
 int (&ptr)[5] =arr;
 int i;
 clrscr( );
 for(i=0; i<5; i++ )
 ptr[i] = i + 1;
 cout << "Array elements \n";
 for(i=0; i<5; i++)
 cout << arr[i] << " " ;
 cout << endl;
 getch( );
}
OUTPUT :
Array elements
1 2 3 4 5
```

说明：我们可以像程序中所示创建引用数组。现在 ptr 可以被视为数组 arr 的新名称。通过这个数组的新名称，我们修改数组，然后使用 arr 显示数组。我们得到修改后的数组元素。

### 4.4 布尔数据类型

bool 数据类型是 C++ 中的一种新数据类型，用于布尔值。我们可以创建 bool 类型的变量，该变量可以存储 true 或 false 值。我们甚至可以将整数值赋给 bool 类型变量。任何非零值都称为 true，任何 0 值都被视为 false。整数值 1 用于表示 true，0 用于表示 false。我们还可以使用关键字 true 和 false 来表示 true 和 false 值。

```
/*PROG 4.13 DEMO OF BOOL DATA TYPE VER 1*/
#include<iostream.h>
#include<conio.h>
void main( )
{
int x=20,y=40;
bool b1,b2,b3,b4,b5;
clrscr( );
b1=x;
b2=y;
b3=x>y;
b4=true;
b5=false;
cout<<"b1 = "<<b1<<endl;
cout<<"b2 = "<<b2<<endl;
cout<<"b3 = "<<b3<<endl;
cout<<"b4 = "<<b4<<endl;
cout<<"b5 = "<<b5<<endl;
getch();
}
OUTPUT :
b1 = 1
b2 = 1
b3 = 0
b4 = 1
b5 = 0
```

说明：对于 bool 数据类型，任何非零值都被视为 true，0 值被视为 false。在程序中，我们创建了 5 个 bool 类型变量。输出不言自明。

```
/*PROG 4.14 DEMO OF BOOL DATA TYPE VER 2 */
#include<iostream.h>
#include<conio.h>
void main( )
{
    int x=20,y=40,z;
    bool b1,b2,b3;
    clrscr( );
    b1 = x + y;
    b2 = true + true;
    z = true + true;
    b3 = b1 + b2 + false;
    int bx = b3 + b2;
    cout << "b1 = " << b1 << endl;
    cout << "b2 = " << b2 << endl;
    cout << "b3 = " << b3 << endl;
    cout << "bx = " << bx << endl;
    cout << "z = " << z << endl;
    getch( );
}
OUTPUT :
b1 = 1
b2 = 1
b3 = 1
bx = 2
z = 2
```

说明：在程序中请注意，true + true 赋给 bool 类型变量时在该变量中存储 1，但赋给 int 类型变量时存储 2。对 bool 类型变量执行的任何算术运算都会产生布尔值，即 true 或 false。

### 4.5 new 和 delete 运算符

当我们声明变量、数组、结构体（在定义中）等时，它们的内存在编译时分配。这种分配是静态分配。当你声明数组（例如 int a[5]）时，我们给出数组的大小，即元素个数。我们无法在程序执行期间从用户处获取 x 的输入并通过写入 int a[x] 来声明数组。上述声明中数组的内存在编译时分配，因此编译器需要数组的大小。大小一旦固定，在程序执行期间无法更改。这有时会导致内存浪费，当开始时指定的大小大于程序中实际使用的大小。

当你编写 C++ 程序时，程序的数据和代码存储在 RAM 中。程序中使用的所有局部变量和全局变量都存储在分配给该程序的固定内存区域中。这些变量在固定区域分配，并在程序执行期间保持不变。局部变量始终存储在栈上，并且一旦控制超出作用域就会自动销毁。全局变量和静态变量称为加载时变量；它们在程序加载时创建。因此，可以说全局变量和局部变量由 C++ 编译器有效处理。但是，程序员必须知道每个程序所需的空间大小。

程序在执行期间（而非编译期间）从 RAM 获取空间的技术称为动态内存分配。在此方法中，变量（数组、字符串、结构体等）的空间从一个称为堆的空闲内存区域分配。该区域性质不固定，随着从此区域分配和释放内存而不断变化。程序的完整运行时内存视图如下所示。

动态内存分配是在运行时分配内存，即当程序执行时，所需内存由用户请求，并借助 new 运算符分配内存。

![](img/c847567204fa5bd1eb37c1263c328704_148_0.png)

图 4.1. C++ 程序的运行时内存区域





在运行时为变量分配内存称为动态内存分配。已分配的内存也可以释放。在运行时动态分配内存，C++ 提供 new 运算符。对于内存释放，C++ 提供 delete 运算符。在 C 语言中，我们使用 malloc 和 free 进行内存的分配和释放。使用 new 分配的内存会一直保留，直到我们显式地使用 delete 销毁它。使用 new 的语法很简单，如下所示：

```
data_type *ptr = new data_type;
```

这里 ptr 是 data_type 类型的变量。编译器会自动计算 data_type 的大小来分配内存，并返回分配的内存地址，该地址存储在 ptr 中。几个示例如下：

```
int *ptr = new int;
char *ch = new char;
float *fp = new float;
```

之后我们可以为创建的变量赋值，如下：

```
*ptr = 34;
*ch = 'p';
*fp = 45.67;
```

我们也可以在使用 new 分配内存时初始化指针变量。请参见下面的示例：

```
int *ptr = new int (10);
cout<<*ptr; // prints 10
float *fp = new float (34.56);
cout<<*fp; // prints 34.56
```

我们也可以为数组、字符串甚至用户定义的数据类型动态创建内存。要动态创建大小为 10 的整型数组，我们这样写：

```
int *ptr = new int [10];
```

上述语句创建一个大小为 40 的内存块（Windows 中 int 占 4 字节），并返回指向第一个字节的指针。现在我们可以将 *ptr 视为一个包含 10 个元素的数组，并可以通过 *ptr[i] 或 *(ptr + i) 引用任何数组元素。我们甚至可以动态创建二维或三维数组。

如果可用内存不足，new 运算符将返回空指针。因此，在使用动态分配的变量之前，我们可以检查 new 返回的指针是否不等于空。如下所示：

```
buff = new char[57000];
if (buff == null)
{
code for handling;
}
```

delete 运算符可用于删除之前由 new 运算符分配的内存。例如，如果 ptr 指向由 new 分配的内存，当该内存不再需要时，我们可以通过编写以下内容将其删除：

```
delete ptr;
```

要删除由 ptr 指向的动态创建的数组，可以编写。

```
delete [ ] ptr;
```

```
/*PROG 4.15 DEMO OF NEW AND DELETE VER 1 */
#include<iostream.h>
#include<conio.h>
void main()
{
 int *p=new int;
 *p=20;
 char *ch=new char('p');
 float *fp=new float(2.34);
 cout <<"int value="<<*p<<" Address = "<<p<<endl;
 cout<<"ch value="<<*ch<<" Address = "<<ch<<endl;
 cout<<"Float value="<<*fp<<" Address = "<<fp<<endl;
 delete p;
 delete ch;
 delete fp;
 getch();
}
```

输出：
Array elements
1 2 3 4 5
int value = 20 Address=0x898128e
char value = p Address value=0x8981296
Float value = 2.34 Address=0x898129e

说明：在程序 4.15 中，我们使用动态内存分配器 new 创建了三个类型为 int、char 和 float 的动态变量。程序中同时使用了两种语法。注意，在显示 char 类型动态变量的地址时，进行了 void* 类型强制转换。如果不这样做，编译器会假设 ch 是字符串的地址，并开始显示 ch 之后内存位置中存储的字符，直到找到空字符为止。因此，输出中可能会出现字符 P 后跟垃圾数据。最后，使用 delete 运算符释放动态分配的内存。

```
/*PROG 4.16 ALLOCATING MEMORY FOR STRING*/
#include<iostream.h>
#include<conio.h>
void main( )
{
int n;
clrscr( );
cout << "Enter the length of your name\n";
cin>>n;
char *str=new char[n+1];
cout << "Enter you name\n";
cin>>str;
cout << "Hello "<<str<<endl;
delete str;
getch( );
}
```

输出：
Enter the length of your name
8
Enter you name
MADHURI
Hello MADHURI

说明：在程序 4.16 中，我们首先在变量 n 中从用户处获取姓名的长度，这样我们就可以确定要动态分配多少内存。语句 char *str= new char[n+1]; 从堆中动态分配大小为 n + 1 字节（1 个字节用于空字符）的内存，并返回分配的内存的第一个字节的地址，该地址赋给 char 类型指针 str。接下来从用户处获取字符串并显示。最后，使用 delete 释放内存。

```
/*PROG 4.17 ALLOCATING & DE-ALLOCATING MEMORY DYNAMICALLY FOR ARRAY USING NEW AND DELETE OPERATOR*/
#include<iostream.h>
#include<conio.h>
#include<stdlib.h> //for exit ( )
void main( )
{
int i,n;
clrscr( );
cout << "How many elements you want in array\n";
cin >> n;
int* arr = new int[n];
for(i=0; i<n; i++)
{
    cout << "\n Enter arr[" << i << "] element :";
    cin >> arr[i];
}
int ele;
cout << "Enter the element you want to search\n";
cin >> ele;
for(i=0; i<n; i++)
{
    if(arr[i] == ele)
    {
        cout << "Element found at" << "index " << i << endl;
        exit(0);
    }
}
delete arr;
cout << "Element does not exist in array\n";
getch();
}
```

输出：
(First run)
How many elements you want in array
10

Enter arr[0] element :10

Enter arr[1] element :20

Enter arr[2] element :30

Enter arr[3] element :40

Enter arr[4] element :40

Enter arr[5] element :50

Enter arr[6] element :60
Enter arr[7] element :70
Enter arr[8] element :80
Enter arr[9] element :90
Enter the element you want to search
30
Element found at index 2
(Second run)
How many elements you want in array
10
Enter arr[0] element :12
Enter arr[1] element :13
Enter arr[2] element :14
Enter arr[3] element :15
Enter arr[4] element :16
Enter arr[5] element :17
Enter arr[6] element :18
Enter arr[7] element :19
Enter arr[8] element :20
Enter arr[9] element :21
Enter the element you want to search
10
Element does not exist in array

说明：一开始获取数组的大小并存储在 n 中。使用语句 int *arr = new int[n] ; 为该大小分配内存。从现在起，arr 被视为大小为 n 的数组。要查找的元素存储在变量 ele 中。使用 for 循环检查数组中的任何元素是否与 ele 匹配。如果是，我们显示元素的位置。如果元素不在数组中，for 循环结束，最后我们显示 Element does not exist in array。

```
/* PROG 4.18 DEMO OF ARRAY OF POINTERS AND NEW OPERATOR*/
#include <iostream.h>
#include <stdlib.h>
void main ()
{
int n,i;
cout << "How many elements you want in array\n";
cin>>n;
int*arr=new int [n];
int **ptr=new int*[n];
for(i=0;i<n;i++)
{
cout << "\n Enter arr["<<i<<"]element : ";
cin>>arr[i];
ptr[i]=&arr[i];
}
cout << "\nElement\tAddress\n";
for(i=0;i<n;i++)
{
cout << *ptr[i] << "\t" << ptr[i] << endl;
}
delete arr;
delete [ ] ptr;
}
```

输出：
How many elements you want in array
5
Enter arr[0]element : 12
Enter arr[1]element : 13
Enter arr[2]element : 14
Enter arr[3]element : 15
Enter arr[4]element : 16

| 元素 | 地址 |
|---------|---------|
| 12 | 0x8fd20f00 |
| 13 | 0x8fd20f02 |
| 14 | 0x8fd20f04 |
| 15 | 0x8fd20f06 |
| 16 | 0x8fd20f08 |

说明：语句 int *arr = new int [n]; 动态创建大小为 n 的数组。通过编写 int **ptr = new int *[n] 来存储数组元素的地址。在 for 循环中，我们将数组 arr 的元素地址赋给指针数组 ptr。现在，ptr [0] 和 &ptr [0] 相同。对于值 arr [0] 和 *ptr [0] 相同。使用 ptr 数组我们显示数组 arr 的地址和元素。

```
/**PROG 4.19 DYNAMIC MEMORY ALLOCATION FOR 2-D ARRAY */
#include <iostream.h>
#include <conio.h>
void main()
{
int **ptr;
int i,j;
int row,col;
clrscr();
cout<<"Enter the number of rows\n";
cin>>row;
cout<<"Enter the number of columns\n";
cin>>col;
ptr=new int *[row];
for(i=0;i<row;i++)
ptr[i]=new int [col];
int *max= new int [row];
for(i=0;i<row;i++)
for(j=0;j<col;j++)
{
cout<<"Enter ptr["<<i<<"]["<<j<<"] element : ";
cin>>*(ptr[i] + j);
}
cout<<"Matrix is\n";
for(i=0;i<row;i++)
{
for(j=0;j<col;j++ )
cout << ptr[i][j] << " " ;
cout << endl;
}
for(i=0;i<row;i++ )
{
max[i]=ptr[i][0];
for(j=1;j<col;j++ )
{
if(max[i] < ptr[i][j])
max[i]=ptr[i][j];
}
}
cout << "\nMax of each row is as follows\n ";
for(i=0;i<row;i++ )
cout << "\nRow" << i+1 << ": " << max[i] << endl;
delete [ ] ptr;
delete max;
getch( );
}
```

输出：
Enter the number of rows
3
Enter the number of columns
3
Enter ptr[0] element : 1
Enter ptr[0] element : 2
Enter ptr[0] element : 3
Enter ptr[1] element : 4
Enter ptr[1] element : 5
Enter ptr[1] element : 6
Enter ptr[2] element : 7




```
Enter ptr[2] element : 8
Enter ptr[2] element : 92

Matrix is
1 2 3
4 5 6
7 8 92
Max of each row is as follows
Row1->3
Row2->6
Row3->92
```

说明：要动态创建二维数组，需要使用双重指针。最初，指针 ptr 指向为 3 行分配的内存。语句 ptr= new int *[row]; 创建一个大小为 row 的指针数组。由于每一行都包含一个由 3 个元素组成的一维数组，因此使用针对行数（此处输出中为 3）的 for 循环，使用
for(i=0; i< row; i++)
ptr[i] = new int [col];
为列（此处输出中为 3）分配内存。

此处有三行，因此 ptr[0] 指向第一个一维数组，ptr[1] 指向第二个一维数组，ptr[2] 指向第三个一维数组。现在，指针 ptr 可以被视为二维数组（三个一维数组的组合）。要访问任何元素，可以写为 ptr[i][j] 或 *(*(ptr+i) +j)。

为了找出每一行的最大值，我们创建了一个大小为 row 的动态数组 max。最初，将每一行的第一个元素视为最大值。然后，对每一行运行 for 循环，找出该行元素的最大值。

要删除二维数组，我们写 delete [] ptr。该语句首先释放每一行的内存，然后删除指针本身。

### 4.6 MALLOC 与 NEW

两者之间存在若干差异：

- 1. malloc 不能被重载，而 new 可以。
- 2. new 运算符可用于创建对象。
- 3. malloc 的默认返回类型为 void *，而 new 返回相应的指针类型，即 int 类型对应 int，float 类型对应 float，当为对象或结构体分配内存时则返回用户定义数据类型的指针。
- 4. new 运算符会根据数据类型自动计算对象大小。无需使用 sizeof 运算符。

### 4.7 指针成员运算符

有三个运算符用于指向成员的指针或指向对象的指针。建议您先弄清类的概念，再参阅本节。这三种运算为：

- 1. :: * 称为指向成员声明符。
- 2. ->* 称为指向成员解引用运算符（通过指针）。
- 3. .* 称为指向成员解引用运算符（通过值）。

要创建指向类成员的指针，使用 :: 运算符。一般语法为：

```
data_type class_name :: *ptr_name = &class_name :: member_name;
```

例如，对于带有名为 data 的 int 数据成员的类 demo，指针可声明为：

```
int demo :: * ptr = &demo :: data;
```

为更清晰地理解，回顾如何创建指向整数的指针并存储 data 的地址。我们将其写为：

```
int * ptr = &data;
```

现在在 = 运算符左侧和 data 中插入 demo ::，并在 = 运算符右侧 & 与 data 之间插入 demo ::。你得到了什么？

```
int demo :: * ptr = &demo :: data;
```

看看定义指向类成员的指针是多么容易。

定义指针 ptr 后，可按如下方式使用：

```
demo d;
d.*ptr = 20; // assign value 20 to num of object d.
cout<<d.num<<endl; //display value 20.
```

一旦按上述方式创建了指针，它将可用于为类创建的所有对象。类似于为类的数据成员创建指针，我们也可以为对象创建指针。对于类 demo：

```
demo d;
demo *ptr = &d;
```

现在可以通过 ptr -> num 或 (*ptr) 访问数据成员或函数。例如 ptr->input(x)，ptr->show() 等。

-> 运算符称为指向成员运算符。其左侧始终是一个指针。

就像创建指向数据成员的指针一样，我们也可以创建指向类成员函数的指针。但在告诉你如何操作之前，我们先看看如何创建指向非类成员函数的普通函数的指针。我们举两个例子：

```
void show ();
int disp(int, float);
```

要创建指向函数的指针，需要注意函数原型。在程序中，函数返回类型为 void 且不接受参数。要创建此类函数的指针，我们这样写：

```
void (*pf) ();
```

这里 pf 是指向不接受参数的函数的指针。(*pf) 周围的括号是必须的，否则它将变成 void *pf(void)；这意味着 pf 是一个不接受参数并返回 void 类型地址的函数。

对于第二个函数，返回类型为 int，函数接受两个类型为 int 和 float 的参数。要创建此类函数的指针，我们这样写：

```
int (*pdisp) (int, float);
```

上述声明告诉编译器，指针 pdisp 是指向函数的指针，可以存储返回类型为 int 且接受两个类型为 int 和 float 参数的函数的地址。

这两个指向函数的指针可按如下方式使用：

```
pf = &show ; // assigning address of function show
(*pf) (); // calls function show using pointer
pdisp =&disp; // assigning address of function disp
int ans=(*pdisp) (20,34.5f);//call function disp using pointer.
```

取地址符（&）不是必需的，因为函数名本身即代表其地址。

现在，假设上述提到的函数 show 和 disp 是类 demo 的公共成员。我们现在来看看如何创建指向 demo 类这些函数的指针。

我们先为函数 show 编写。返回类型为 void，函数不接受任何参数。遵循与之前相同的方式，只需插入 demo :: 即可。

```
void (demo :: *pf) ( ) = &demo :: show;
```

同样地，对于 disp 函数，我们这样写：

```
int (demo :: *pdisp) (int, float) = &demo :: disp;
```

现在，对于 demo 类的对象 d，函数可以按如下方式调用：

```
(d.*pf) ( ); and int ans = (d.*pdisp) (20, 34.5f);
```

### PROG 4.20 字符串动态数组

```
#include <iostream.h>
#include <conio.h>
void main()
{
int n,j;
clrscr();
cout<<"Enter how many strings \n ";
cin>>n;
char **ptr = new char*[n];
int *len=new int [n];
for(i=0;i<n;i++)
{
cout << "\n Enter the length of string no." << i+1 << endl;
cin >> len[i];
cout << "\nEnter string no." << i+1 << endl;
ptr[i] = new char [len[i]+1];
cin >> ptr[i];
}
cout << "\nSTRING \t LENGTH\n";
for(i=0;i<n;i++)
{
cout << ptr[i] << "\t" << strlen(ptr[i]) << endl;
delete [] len;
delete [] ptr;
getch();
}
```

# 输出：

Enter how many strings
3
Enter the length of string no.1
6
Enter string no.1
Hari
Enter the length of string no.2
6
Enter string no.2
Ranjana
Enter the length of string no.3
7
Enter string no.3
Manmohan

| 字符串 | 长度 |
|---|---|
| Hari | 6 |
| Ranjana | 6 |
| Manmohan | 7 |

### 说明：

该语句创建一个大小为 n 的 char 类型指针数组 ptr。ptr[0] 将指向第一个字符串，ptr[1] 指向第二个字符串，依此类推。使用 for 循环，我们首先依次询问每个字符串的长度。然后我们使用语句 ptr[i] = new char [len[i]+1] 为每个字符串动态分配内存。内存分配后，从用户处获取字符串输入并赋给 ptr[i]。最后，我们显示字符串及其长度。

### PROG 4.21 指向类成员的指针演示 1

```
#include <iostream.h>
#include <conio.h>
class demo
{
    public :
    int num;
};
void main( )
{
    int demo :: *ptr=&demo :: num;
    demo d;
    clrscr( );
    d.*ptr = 30;
    cout<<"Number is :- "<<d.num<<endl;
    getch( );
}
```

输出：
Number is :- 30

### 说明：类 demo 只有一个公共成员 num。在 main 中，我们声明 demo 类的指针 ptr 以保存数据成员 num 的地址。请注意，num 为公共成员，可以在类外部访问。如果它是私有成员，则我们将无法在类外部使用它。

### PROG 4.22 指向类成员的指针演示 2

```
#include <iostream.h>
#include <conio.h>
class demo
{
    public :
    int num;
    float f;
    char *str;
};
void main( )
{
    int demo :: *iptr=&demo :: num;
    float demo :: *fptr=&demo :: f;
    char *demo :: *cptr=&demo :: str;
    demo d;
    clrscr();
    d.*iptr=30;
    d.*fptr=24.56;
    d.*cptr="Object oriented Programming C ++";
    cout<<"num :- "<<d.num<<endl;
    cout<<"f :- "<<d.f<<endl;
    cout<<"str :- "<<d.str<<endl;
    getch();
}
```

输出：
num :- 30
f :- 24.559999
str :- Object oriented Programming C ++

### 说明：在程序中，我们声明了类所有数据成员的指针。这里值得注意的是，类数据成员的赋值是通过指向成员的指针完成的，如下：

- d.*iptr = 30
- d.*fptr = 24.56
- d.*cptr="Object Oriented Programming C ++"

稍后我们将使用数据成员 num、f 和 str 显示这些值。

### PROG 4.23 指向类成员的指针演示 3

```
#include <iostream.h>
#include <conio.h>
class demo
{
public :
int num;
};
void main()
{
int demo :: *iptr=&demo :: num;
demo d;
clrscr();
d.*iptr=30;
cout<<"num :- "<<d.num<<endl;




```
demo d1;
d1.*iptr = 50;
cout << "\n num = " << d.*iptr << endl;
cout << "\n num = " << d1.*iptr << endl;
getch();
}
```

OUTPUT :
num = 30
num = 30
num = 50

EXPLANATION : The aim of this program is to simply show that once you have declared a pointer to any member if the demo class that pointer to member will become part of every object created as a separate copy. Here for two different object d and d1 separate copies of iptr is available.

```
/*PROG 4.24 POINTER TO MEMBER AND POINTER TO OBJECT */
#include <iostream.h>
#include <conio.h>
class demo
{
public :
int num;
};
void main ()
{
int demo :: *iptr = &demo :: num;
demo d,*ptr;
clrscr ();
ptr = &d;
d.*iptr = 30;
cout << "\n num = " << d.num << endl;
cout << "\n num = " << d.*iptr << endl;
cout << "\n num = " << (&d)->num << endl;
cout << "\n num = " << (&d)->*iptr << endl;
cout << "\n num = " << ptr->num << endl;
cout << "\n num = " << (*ptr).num << endl;
cout << "\n num = " << (*ptr).*iptr << endl;
cout << "num = " << ptr->*iptr << endl;
getch() ;
}
```

OUTPUT :
num= 30
num= 30
num= 30
num= 30
num= 30
num= 30
num= 30
num= 30
num= 30

EXPLANATION : In the program we have an object d and a pointer of demo class ptr which hold the address of object d. We also have a pointer to member iptr which hold address of data member's num. Now note the following :
(a) As address of num is held by iptr, writing num or *iptr is same.
(b) Address of object d is held by ptr writing d and *ptr is same.
(c) num or .*iptr can be access either by object or pointer ptr as
(d) num or d.*iptr; // using object d.
ptr->num or ptr->*iptr; // using pointer ptr,
As &d is an address we can also write (&d)->num and (&d)->*iptr. Again as *ptr and d is same we can (*ptr).num and (*ptr).*iptr.

```
/*Prog 4.25 POINTER TO FUNCTION*/
#include <iostream.h>
#include <conio.h>
void show();
int sum(int,int);
void main()
{
    void (*pshow)();
    int (*psum)(int,int);
    clrscr();
    pshow = show;
    psum = sum;
    (*pshow) ();
    int x = (*psum)(30,30);
    cout << "x = " << x << endl;
    getch();
}
int sum(int x,int y)
{
return x+y;
}
void show( )
{
cout << "HELLO\n";
}
```

**OUTPUT :**
HELLO
x = 60

**EXPLANATION :** In the program we have two function show and sum. Inside the main two pointers to functions for show and sum are created. The process is explained earlier. Next we call the function using these pointers.

```
/*PROG 4.26 POINTER TO MEMBER FUNCTION OF CLASS VER 1*/
#include <iostream.h>
#include <conio.h>
class demo
{
public :
int num;
void show( );
int max(int);
};
void demo :: show( )
{
cout << "num = " << num << endl;
}
int demo :: max(int x)
{
if(x>num)
return x;
else
return num;
}
void main()
{
void (demo :: *pshow)() = &demo :: show;
int (demo :: *pmax)(int) = &demo :: max;
demo d;
clrscr();
d.num = 30;
int x = 60;
cout << "\n x = " << x << endl;
(d.*pshow)();
int m = (d.*pmax)(x);
cout << "\n max = " << m << endl;
getch();
}

OUTPUT :
x = 60
num = 30
max = 60
```

EXPLANATION : Read the explanation of the beginning program.

### 4.8 值得思考的要点

- 1. 引用变量是变量的一个新名称。
- 2. 可以在程序中使用{和}创建一个块。
- 3. 引用在声明时必须初始化。
- 4. 在块中声明的所有变量都被视为该块的局部变量，不能在块外访问。
- 5. bool数据类型可以存储逻辑值true和false。任何非零值都被视为true，0值被视为false。
- 6. 运算符::称为作用域解析运算符，用于两个目的：
    - 目的1：访问全局变量和函数
    - 目的2：解析函数所属的类。
- 7. 在C++中，可以使用运算符new动态分配内存，并使用delete运算符释放内存。
- 8. 不能创建引用数组，但可以创建指向数组的引用。
- 9. 要删除指向由new分配的内存块的指针ptr，可以编写delete ptr。
- 10. 运算符.*和->*称为指向成员访问运算符。
- 11. 要删除二维数组，必须编写delete [] ptr。
- 12. 运算符::*称为指向成员声明符。
- 13. delete只能用于释放之前由new运算符分配的内存。

## 练习

### A. 判断正误：

- 1. 可以创建引用数组。
- 2. 数组的大小可以动态更改。
- 3. 指向常量的指针可以使用delete运算符删除。
- 4. 我们可以创建指向引用变量的指针。
- 5. new运算符始终返回一个void指针。

### B. 填空：

- 1. ............运算符只应应用于由new运算符显式分配的指针。
- 2. ............变量可以使用::运算符访问。
- 3. 引用类型变量必须被............ 。
- 4. 运行时内存分配称为............ 。
- 5. ............称为作用域解析运算符。
- 6. 编译时内存分配称为............ 。
- 7. 我们不能创建............的引用。

### C. 回答以下问题：

- 1. 作用域解析运算符的用途是什么？请用合适的示例说明。
- 2. 什么是引用？
- 3. 什么是常量引用？
- 4. C++中内存是如何分配和管理的？
- 5. 我们可以创建bool数据类型的数组吗？
- 6. 如何创建指向函数的指针？
- 7. 如何在C++程序中使用bool数据类型？
- 8. 请解释如何声明类的指向成员的指针？
- 9. 运算符new和delete如何工作？
- 10. 为什么new比malloc更好？
- 11. 编写使用new动态分配三维数组的代码。

### D. 脑力训练：

- 1. 编写一个程序，使用new为10个字符串分配内存并显示它们。
- 2. 使用malloc为10个整数的数组分配内存。显示数组后，使用delete释放内存。观察你得到什么结果？
- 3. 编写一个程序来查找给定数据类型的范围。
- 4. 使用new为字符串分配内存。显示字符串后，使用free释放内存。观察你得到什么结果？
- 5. 编写一个包含两个数据成员的类。使用指向成员的指针、指向对象的指针和指向函数的指针来查找这两个数据成员的最大值。
- 6. 编写一个程序，动态为三维数组分配内存。显示数组后，使用delete释放内存。

## C++中的函数

### 5.1 简介

函数是为特定目的编写一次的自包含代码块，可以反复使用。函数是C编程语言的基本实体。即使我们程序的执行也从main函数开始。它们是模块化编程的基本构建块。

根据参数和返回类型（稍后讨论），函数分为四类：

- (1) 无返回类型且无参数/形参。
- (2) 无返回类型但有参数/形参。
- (3) 有返回类型但无参数/形参。
- (4) 有返回类型且有参数/形参。

我们迄今为止使用过许多函数，如strlen()、strcpy()、exit()等。所有这些函数都是库函数或内置函数，即它们已经存在于C++编程语言中，我们可以在程序中使用它们。同样，这些函数中的每一个都属于下面给出的类别之一。这些函数的局限性在于，它们的代码不可知，我们只能使用它们，且无法进行修改。

所有内置函数的原型或声明都存储在各自的头文件中。例如，strlen和strcpy的函数声明存储在头文件string.h中。所有函数的定义（即实际代码，它们的功能）以编译形式存储在.obj文件中，并在编译和链接期间链接到程序。编译代码存储在.obj文件中。因此，我们可以在程序中简单地使用内置函数，但无法修改它们，因为程序员无法获取它们的代码。

我们可以根据要求编写自己的函数，所有这些函数都将被称为用户定义函数，因为它们由用户定义，并可以放在上述任何类别中。

这里需要注意的一个重要点是，main()不是库函数。这只是C++编译器的一个限制，即我们必须为编程使用此函数，因为


执行从该函数开始。因此，这可以放入用户定义的函数中。我们的整个讨论将完全基于用户定义的函数。

### 5.2 函数声明/原型

在 C++ 中，每个使用的函数都必须首先声明。函数的声明也称为原型。函数原型告诉编译器关于函数的三件事：

- 1. 其名称。
- 2. 返回类型。
- 3. 参数个数。

例如：要编写一个求和函数，该函数接受两个 int 类型的参数并返回一个 int，可以写成：

![](img/c847567204fa5bd1eb37c1263c328704_169_0.png)

上述语句告诉编译器 sum 是一个函数，它接受两个 int 类型的参数，且函数的返回类型为 int。下面给出几个函数示例。

```
 /*PROG 5.1 DEMO OF FUNCTION VER 1*/
 #include <iostream.h>
 #include <conio.h>
 void main()
 {
     void show();
     clrscr();
     show();
 }
 void show()
 {
     cout<<"Hello from show function\n";
 }
 OUTPUT :
 Hello from show function
```

说明：`void show ( )` 上面的行称为函数的声明或原型。一般语法如上所示：
`void function_name ( );`

在上述语境中，void 是返回类型，show 是函数名，函数 show 后面的 ( ) 表示该 show 函数不接受任何参数。只要在任何名称后面有 ( )，那就是一个函数。显然，你可以在 ( ) 内有参数。这里 void 表示函数不接受任何参数且不返回任何值。函数声明必须以分号结尾。

函数的实际工作由函数的定义完成，如下：

```
 void show()
 {
 cout << "Hello from show function";
 }
```

函数定义以与声明相同的语法开始，但不以分号结尾，函数执行的实际工作以 C++ 语句的形式写在 {} 内。函数 {} 内的所有语句称为函数体。

当我们写 show () 时，意味着我们正在调用 show ()。每当遇到 show () 语句时，控制权将转移到函数体，函数体中编写的所有语句都将执行。当遇到函数的右大括号时，函数将返回到调用函数之后的下一条语句。在 C++ 中，每个函数都将从其他函数调用。这里我们从 main () 内部调用了 show ()。因此 main () 被称为调用函数，show () 被称为被调用函数/被调用方。

```
 /*PROG 5.2 WORKING WITH TWO FUNCTIONS*/
 #include <iostream.h>
 #include <conio.h>
 void main()
 {
 void show();
 void disp();
 clrscr();
 cout<<"In main\n";
 show();
 disp();
 cout<<"Back in main\n";
 }
 void show()
 {
 cout<<"In show function\n";
 }
 void disp()
 {
 cout<<"In disp function\n";
 }
 ```

```
 OUTPUT :
 In main
 In show function
 In disp function
 Back in main
```

说明：这里我们使用两个函数。同样，原型在开头给出。从输出可以清楚地看出，最初 main() 中的第一个 cout 被执行，然后调用 show() 并执行 show() 内的 cout。当 show() 返回后，调用 disp() 并执行 disp() 内的 cout。当 disp() 返回后，执行 main() 中的第二个 cout，最后程序终止。

```
 /*PROG 5.3 DISPLAY OF INTEGER THROUGH FUNCTION VER 1*/
 #include <iostream.h>
 #include <conio.h>
 void main()
 {
     void show(int);
     int a;
     clrscr();
     cout<<"Enter a number \n";
     cin>>a;
     show(a);
     cout<<"after function a="<<a<<endl;
 }
 void show(int x)
 {
     cout<<"U entered = "<<x<<endl;
 }
 ```

```
 OUTPUT :
 Enter a number
 12
 U entered = 12
 after function a=12
```

说明：声明 void show(int) 表示函数 show 不返回任何值，但接受一个 int 类型的参数/形参，即将向此函数传递一个 int 变量或 int 常量。当我们调用函数时，如语句 show (a) 所示，传递一个 int 值。这里我们调用函数 show 并将 a 作为参数传递。这被称为按值调用，因为我们调用函数并传递变量 a 的值。发送的值必须在函数定义中用某个变量接收。我们将此值收集在变量 x 中。注意，定义函数时参数的类型和个数必须匹配。在函数 main 中，变量 x 被称为函数 show，a 的副本被发送并收集在 x 中。在函数中，我们只是打印 x 的值。函数 show 中 x 的更改不会影响 a 的原始值。

```
 /*PROG 5.4 COMPUTE SQUARE OF FUNCTION AND RETURN USING FUNCTION*/
 #include <iostream.h>
 #include <conio.h>
 void main( )
 {
 int sqr(int);
 int num, s;
 clrscr( );
 cout << "Enter the number \n";
 cin >> num;
 s=sqr(num);
 cout << "\n num = " << num << endl;
 cout << "square of number = " << s << endl;
 }
 int sqr(int x)
 {
 int t;
 t=x*x;
 return t;
 }
 ```

```
 OUTPUT :
 Enter the number
 2
 num = 2
 square of number = 4
```

说明：声明 int sqr(int) 告诉编译器 sqr 是一个接受 int 类型参数的函数，函数名 sqr 前面的 int 表示函数 sqr 的返回类型，即将通过 return 语句从函数 sqr 返回一个 int 值。在函数定义/函数体中，我们将 x*x 计算到 t，并通过语句 return t 返回 t 的值。当这种情况发生时，t 将返回到调用函数 sqr 的位置，因此语句 s = sqr(num) 变为 s=t。如果 x 的值恰好为 5，当 t 返回时 t 将为 25，并且相同的值将被赋给 t。

替代函数定义可以写成：

```
 int sqr(int x)
 {
 return x*x;
 }
```

### 5.3 C++ 中的 main 函数

C++ 中的 main 函数必须返回一个值。在 C++ 中，我们可以以两种方式定义函数：

```
 int main( )
 {
 function body;
 }
 OR
 int main(int argc, char **argv);
```

即使你不定义 main 的返回类型也不会报错，但编译器只会闪烁一个警告。要抑制警告，请定义 main 的返回类型并从中返回值。你也可以在 main 前写 void，但专家社区表示，从 main 返回 void 是良好的编程实践。

### 5.4 递归

递归是一种编程技术，其中函数多次调用自身，直到满足特定条件。这是一种非常重要的技术，理解后，许多冗长的代码可以减少到几行。递归基本上是数学中主要使用的一个词，用于根据前一项陈述新项，例如：

Xn+1 = Xn + 1 for n >= 1 and X1 = 1

然后我们可以根据 X1 计算 X2，根据 X2 计算 X3，依此类推。

通过递归求解问题时，必须满足两个条件。

- 1. 问题必须以递归方式表达。
- 2. 必须有一个停止递归的条件，否则会发生栈溢出。

```
 /*PROG 5.5 DEMO OF RECURSION */

 #include <iostream.h>
 #include <stdlib.h>
 #include <conio.h>
 void main ( )
 {
     static int t;
     clrscr ( );
     if(t == 7)
     {
         cout << "Quit\n";
         exit(0);
     }
     cout << endl << "Hello from main" << ++t;
     main( );
 }
 ```

```
 OUTPUT :
 Hello from main1
 Hello from main2
 Hello from main3
 Hello from main4
 Hello from main5
 Hello from main6
 Hello from main7
```

说明：静态变量在函数执行结束后仍然存在，其默认初始值为 0。当 main ( ) 第一次执行时，t 的值为 0。if 条件不成立，随后执行其后的计数语句。当控制到达 main ( ) 时，递归开始，因为我们从 main 中调用 main。main 以 t = 1 的值再次为此调用启动。注意语句 static int t; 只执行一次。if 之后的 cout 被执行，main ( ) 再次被调用，这次 t 的值为 2。这将持续下去，直到 t 变为 5。当 t 变为 5 时，if 条件满足，递归停止。

如果在上述程序中不将 t 声明为 static，程序将进入无限循环，因为没有停止递归的条件。由于每次调用 main 时，t 都会被初始化为一个新值，因此 cout 语句中递增 t 没有任何效果。




```cpp
/*PROG 5.6 FACTORIAL OF A NUMBER USING RECURSION*/
#include <iostream.h>
void main()
{
int fact(int);
int ans;
int num;
cout<<"Enter an integer number \n";
cin>>num;
ans=fact(num);
cout<<"Factorial is "<<ans;
}
int fact(int n)
{
return (n<1 ? 1:n*fact(n-1));
}
OUTPUT :
Enter an integer number
5
Factorial is 120
```

### EXPLANATION : 假设 n 为 4，此时递归的工作过程如下：

| N | 函数返回 |
|---|---|
| 4 | 4 * fact (3) |
| 3 | 4 * ( 3 * fact (2)) |
| 2 | 4 * ( 3 * ( 2 * fact (1))) |
| 1 | 4 * ( 3 * ( 2 * 1)) |

递归开始时，每次对函数 fact 的调用都会创建一组新变量（此处仅有一个）。每当递归开始时，递归函数调用不会立即执行（实际上是将函数地址入栈）。它们连同变量的值一起保存在栈中（栈是一种数据结构，从 max_limit 向上增长到 1。每个新项被“压入”栈中，占据先前输入项之上的位置。这些项以与输入顺序相反的顺序“弹出”栈。这就是它们被称为 LIFO（后进先出）的原因。

在递归上下文中，此过程称为缠绕（winding）。在上述程序中，当 n 变为 1 且函数返回值 1 时，递归停止，栈中保存的所有函数调用都会以相反的顺序从栈中弹出并执行，即 fact (1) 返回到 fact (2)，fact (2) 返回到 fact (3)，最后 fact (3) 返回到 fact (4)，最终返回到 main。此过程称为展开（unwinding）。

### 5.5 按引用传递

在前一章中，我们学习了如何向函数传递值（称为按值传递机制）以及如何向函数传递变量（称为按地址传递机制）。C++ 也支持按引用传递机制，其中将变量的引用作为参数传递。由于变量是按引用传递的，因此会为所传递的变量生成一个新名称，我们在函数内部所做的任何更改实际上都是对实际参数进行的。

例如：

```cpp
void show (int &);    //declaration of function show takes one
                      //argument of int by reference
int x= 10;
show(x);    // function call
void show(int & y)    // equivalent to int & y=x when
                      // function call is made
{
    y=y+10;
}
```

下面我们举例说明几个利用 C++ 这一新特性的程序：

```cpp
/*PROG 5.7 REFERENCE VARIABLE AS FUNCTION ARGUMENT VER 1*/
#include <iostream.h>
#include <conio.h>
void main( )
{
    void change (int &);
    int x= 20;
    cout << "Before calling change\n";
    cout << "x=" << x << endl;
    change(x);
    cout<<"After calling change \n";
    cout<<"x="<<x<<endl;
}
void change(int &y)
{
y++;
}
```

输出：
调用 change 之前
x=20
调用 change 之后
x=21

### EXPLANATION : 声明 void change (int &); 告诉编译器，change 是一个接受 int 类型按引用传递的参数且不返回任何值的函数。在 main 中，我们以 change (x) 的形式调用该函数，并按引用传递 x。请注意，在函数调用中，我们无法得知传递的是 x 的值还是 x 的引用。这一点仅在遇到函数定义时才会确定。在函数定义中，语句表现为 int &y = x，即将 x 的引用赋给 y。现在，x 和 y 成为指向同一内存位置的同一个名称。因此，对 x 或 y 中任何一个所做的更改都会作用于该位置的数据。在函数 change 中，我们将 y 的值加 1。此更改也会反映到 x 中。因此，在 main 中显示 x 的值时，将显示 21。

```cpp
/*PROG 5.8 REFERENCE VARIABLE AS FUNCTION ARGUMENT SWAPPING TWO VALUES VER 1*/
#include <iostream.h>
#include <conio.h>
void main()
{
void swap(int &, int &);
int x,y;
cout<<"Enter the two numbers\n";
cin>>x>>y;
cout<<"Before calling swap\n";
cout<<"x="<<x<<" y="<<y<<"\n";
swap(x,y);
cout<<"After calling swap\n";
cout << "x=" << x << " y=" << y << endl;
}
void swap(int &rx, int &ry)
{
int t;
t=rx;
rx=ry;
ry=t;
}
```

输出：
输入两个数字
23
45
调用 swap 之前
x=23 y=45
调用 swap 之后
x=45 y=23

### EXPLANATION : 当以 swap (x, y) 的形式调用函数 swap 时，对编译器而言，它表现为：int & rx = x 和 int & ry = y。现在，对 rx 和 ry 所做的任何更改都会反映回 x 和 y。在函数中，我们借助第三个变量 t 交换 x 和 y 的值。在 main 中，函数调用后将显示交换后的 x 和 y 的值。

```cpp
/*PROG 5.9 REFERENCE VARIABLE AS FUNCTION ARGUMENT SWAPPING TWO VALUES VER 2*/
#include <iostream.h>
#include <conio.h>
void main( )
{
void swap(int &, int &);
int x,y;
clrscr( );
cout << "Enter the two numbers \n";
cin>>x>>y;
cout << "Before calling swap\n";
cout << "x=" << x << " y=" << y << endl;
swap(x,y);

cout << "After calling swap\n";
cout << "x=" << x << " y=" << y << endl;
}

void swap(int &rx, int &ry)
{
rx = rx + ry;
ry = rx - ry;
rx = rx - ry;
}
```

### 输出：

输入两个数字

23 45

调用 swap 之前

x= 23 y= 45

调用 swap 之后

x= 45 y= 23

### 说明：

程序保持不变，但交换两个值的逻辑发生了变化。在不使用第三个变量的情况下，我们更改数值。请针对 x 和 y 的任何值验证该逻辑。以 x=10 和 y=5 为例：

```
x = x + y => x = 10 + 5 => x = 15
y = x - y => y = 15 - 5 => y = 10
x = x - y => x = 15 - 10 => x = 5
```

```cpp
/*PROG 5.10 REFERENCE VARIABLE AS FUNCTION ARGUMENT SWAPPING TWO VALUES VER 3*/

#include <iostream.h>
#include <conio.h>

void main()
{
void swap(int &x, int &y);
int x,y;
clrscr();
cout << "Enter the two numbers \n";
cin>>x>>y;
cout << "\nx=" << x << " y=" << y << endl;
getch();
}
void swap(int &rx, int &ry)
{
rx = rx^ry;
ry = rx^ry;
rx = rx^ry;
}
```

输出：
输入两个数字
23
45
x=23 y=45

### 说明：该程序使用借助按位异或运算符 ^ 的第三种交换两个变量的方法。为便于理解，请参考以下示例。

- 设 a = 5（二进制为 0101）
- b = 7（二进制为 0111）
- 1. a = a ^ b（a = 0101 ^ 0111 => a = 0010）
- 2. b = a ^ b（b = 0010 ^ 0111 => b = 0101）
- 3. a = a ^ b（a = 0010 ^ 0101 => a = 0111）

```cpp
/*PROG 5.11 REFERENCE VARIABLE AS FUNCTION ARGUMENT SWAPPING TWO STRING*/
#include <iostream.h>
#include <conio.h>
#include <string.h>

void main()
{
    void swap(char* &, char* &);
    char s1[10],s2[10];

    clrscr();
    cout << "Enter first name \n";
    cin>> s1;
    cout << "Enter second name \n";
    cin>> s2;

    cout << "Before calling swap\n";
    cout << "s1 = " << s1 << " s2 = " << s2 << endl;
    swap(s1,s2);

    cout << "After calling swap\n";
    cout << "s1 = " << s1 << " s2 = " << s2 << endl;

    getch();
}

void swap(char* & rx, char* & ry)
{
    char temp[10];
    strcpy(temp,rx);
    strcpy(rx,ry);
    strcpy(ry,temp);
}
```

输出：
输入第一个名字

HARI

输入第二个名字

MOHAN

调用 swap 之前

s1 = HARI s2 = MOHAN
调用 swap 之后
s1 = MOHAN s2 = HARI

### 说明：与交换两个数字类似，我们也可以交换两个字符串。但字符串必须通过内置的字符串复制函数 strcpy 进行复制。字符串引用之前已有说明。

```cpp
/**PROG 5.12 TAKING REFERENCE OF A VARIABLE VER 2*/
#include <iostream.h>
#include <conio.h>
void main( )
{
void show1(int &);
void show2(int &);
int x = 10;
clrscr( );
show1(x);
cout << "x = " << x << endl;
getch( );
}
void show2(int & z)
{
z ++;
}
void show1(int & y)
{
y ++;
show2(y);
}
```

输出：
x = 12

### 说明：main 中的 x、show1 中的 y 和 show2 中的 z 都引用同一内存位置，x 被递增了两次，一次在 show1 中，一次在 show2 中。因此输出如上。

```cpp
/*PROG 5.13 TAKING REFERENCE OF A REFERENCE VARIABLE VER 3 */
#include <iostream.h>
#include <conio.h>

void main()
{
    void show1(int);
    void show2(int &);

    int x = 10;
    clrscr();

    show1(x);

    cout << "x = " << x << endl;
    getch();
}

void show2(int &x)
{
    x++;
}

void show1(int x)
{
    x++;
    show2(x);
}
```

输出：
x=10

### 说明：在 show1() 函数中，x 是按值传递的，因此 show1 中的 x 是形参，show1 中的 ++x 不会影响 main 中的原始 x。在 show2() 中，参数是按引用传递的，但 show2 是从 show1 调用的，并将 show1 的局部 x 传递给了 show2。在 show2 中，将 x 加 1 会影响 show1 中的 x。





### 5.6 引用调用与地址调用

要比较引用调用和地址调用，我们考虑一个名为 change 的函数：

表：地址调用与引用调用的区别

| 地址调用 | 引用调用 |
|---|---|
| void change(int *, int *);<br>void change(int * x, int *y)<br>{<br>*x = *x + 10;<br>*y = *y + 20;<br>}<br>int a = 10, b = 20;<br>change (&a, &b); | void change (int &, int &);<br>void change(int & x, int & y)<br>{<br>x = x + 10;<br>y = y + 20;<br>}<br>int a = 10, b = 20;<br>change(a, b); |

设 CBA -> 地址调用
    CBR -> 引用调用

现在我们可以看到，在地址调用（CBA）的声明中，我们必须写 int*，而在调用函数时，我们传递变量 a 和 b 的地址，即 change (&a, &b)。在引用调用（CBR）的情况下，在声明中我们写 int &，在调用时我们写 change (a, b)。

在 CBA 中调用函数时，传递 a 和 b 的地址，并为形式参数 x 和 y 创建新位置。在 CBR 的情况下，只创建 a 和 b 的引用，即为位置 a 和 b 创建新名称，但不会为 x 和 y 创建新位置。

从表格中可以看出，与 CBA 方法相比，CBR 方法看起来更整洁、更清晰。

## 指针与引用

- (a) 引用是一个常量指针。指针的情况并非如此。
- (b) 在使用引用进行函数调用时，我们写 show(a)，而使用指针时，我们写 show(&a)。
- (c) 我们不能创建引用数组，但可以创建指针数组。
- (d) 引用在声明时必须初始化。指针的情况并非如此。

### 5.7 引用返回

在普通函数调用中，如果函数返回任何类型的值，函数调用被放在赋值运算符的右侧，存储该值的变量写在左侧。但在 C++ 中，函数可以按引用返回，这意味着函数调用可以放在 = 运算符（赋值运算符）的左侧。对于按引用返回的函数，我们需要在右侧为其提供一些值。按引用返回的函数的一般语法如下所示：

```
return_type & function_name (arguments)
{
    function body;
}
```

在函数内部，函数不得返回任何局部变量的引用，因为局部变量在控制流离开作用域后立即销毁。因此，要么返回任何局部变量的引用，要么按引用将参数传递给函数。我提供几个示例以便更好地理解。

/*PROG 5.14 引用返回演示 版本 1*/

```cpp
#include <iostream.h>
#include <conio.h>

int x;

int & retref(int p)
{
    x = x + p;
    return x;
}

void main( )
{
    clrscr( );

    retref(5) = 45;

    cout << "x=" << x << endl;
    getch( );
}
```

输出：
x=45

说明：如上所述，在按引用返回中，函数调用可以出现在赋值运算符的左侧。该程序简单演示了如何做到这一点。函数 retref 返回 x 的引用，x 是一个全局变量。在函数中，我们传递 5。该值 5 被收集在 p 中，函数返回 x 的引用。由于函数按引用返回且引用必须初始化，因此 x 包含值 45。

注意：永远不要返回局部变量的引用，因为局部变量在函数返回后立即销毁，一个不再存在的变量的值有什么用呢。

/*PROG 5.15 引用返回演示 版本 2*/

```cpp
#include <iostream.h>
#include <conio.h>
int & greater(int &a, int &b)
{
    return a > b ? a : b;
}
void main( )
{
    int x, y;
    clrscr();
    cout << "Enter the value of x and y\n";
    cin >> x >> y;
    greater(x, y) = 501;
    cout << "Greater will have reward of 501\n";
    cout << "x=" << x << " y=" << y << endl;
    getch();
}
```

输出：
输入 x 和 y 的值
23 45
较大值将获得 501 的奖励
x=23 y=501

说明：在该程序中，函数 greater 按引用接受两个 int 类型参数，并按引用返回一个 int。由于函数 greater 按引用返回，我们可以将此函数放在赋值（=）运算符的左侧。当语句 greater(x,y)=501; 执行时，函数 greater 中的引用参数 x 和 y 分别表现为 int & a = x 和 int & b = y。函数找出 a 和 b 的最大值并返回最大值的引用。在此程序中，最大值是 y（45），因此函数 greater 返回 y 的引用。在 main 中，语句变为 y = 501;，y 获得值 501。

/*PROG 5.16 引用返回演示 版本 3*/

```cpp
#include <iostream.h>
#include <conio.h>
#define S 5

int a[S], *p;

void main()
{
    int i;
    int *& fun();
    int b[] = {1, 2, 3, 4, 5};

    clrscr();
    cout << "Before calling function\n";
    for (i = 0; i <= S; i++)
        cout << a[i] << " ";
    cout << endl;
    fun() = b;
    cout << "After calling function";
    cout << endl;
    for (i = 0; i <= S; i++)
        cout << p[i] << " ";
    cout << endl;
    getch();
}
int* & fun()
{
    p = a;
    return p;
}
```

输出：
调用函数前

0 0 0 0 0

调用函数后

12345

说明：函数声明 int* & fun( ); 告诉编译器，函数 fun 返回指向 int 类型指针的引用。在 main 中，我们创建一个包含 5 个值的数组 b。数组 a 是全局的，其所有元素均初始化为零。语句 fun() = b; 首先调用函数 fun()。在函数中，我们最初将数组 a 的基地址赋给 p 并返回 p。在 main 中，fun() = b; 变为 p = b，即 p 指向数组 b。现在 p 可以被视为一个整数数组，用于打印 b 的元素。

### 5.8 内联函数

内联函数是内联展开的函数。要使函数内联，我们只需在函数定义前放置关键字 inline。这些函数与普通函数不同：在普通函数调用中，控制权会转移到实际函数定义所在的位置。例如，考虑程序中的以下伪代码：

```
void main( )
{
    void show( );
    statements;
    statements;
    show( ); //function called here
    statements; // next statement where function returns
    statements;
}
void show( )
{
    statements;
    statements;
    statements;
}
```

在程序执行过程中，当遇到函数调用 show 时，编译器会保存函数调用 show 之前程序中出现的各种寄存器和变量的状态。它还会保存函数调用 show 之后下一条指令的地址，因为当函数 show 返回时需要返回到该语句。所有这些都作为栈帧或激活记录保存在栈上。函数 show 的函数体被执行。当函数即将返回时，在返回之前，它会从栈帧中弹出各种值，最后弹出需要恢复执行的地址。该地址被放入程序计数器，执行从函数调用 show 之后的语句恢复。

所有这些调用函数、在栈帧中保存寄存器、变量和返回地址、函数返回时将其弹回的操作都会造成开销。因为每次函数调用都会执行这些操作。

内联函数不按上述方式工作。它们在调用处展开。也就是说，内联函数的整个函数体被放置在函数被调用的位置。这节省了时间，因为没有控制转移，也没有从栈帧保存和弹回的操作。因此，内联函数的执行速度快于普通函数。但是，在内联函数调用处，代码会被展开。如果你在程序的 100 个地方调用了内联函数，代码将在程序的 100 个地方展开，从而增加程序大小。因此，程序大小与执行效率之间存在权衡。定义内联函数的一般语法如下：

```
inline return type function_name (parameters)
{
    function definition;
}
```

## 关于内联函数的几个重要要点

- 1. 内联函数是对编译器的请求，因此内联函数有时可能不会作为内联函数工作。在这方面，它们与宏不同，宏始终作为宏工作。
- 2. 内联函数的执行速度快于普通函数。
- 3. 对作为参数传递的变量执行严格的类型检查，而宏的情况并非如此。
- 4. 内联函数不会产生副作用，而宏会产生副作用。
- 5. 所有内联函数必须在使用之前定义。
- 6. 当代码包含循环、递归、goto、switch、静态变量等时，内联函数不作为内联函数工作。
- 7. 它们用于函数定义较小的地方，以便尽量减少普通函数的调用成本和开销。

/*PROG 5.17 内联函数演示 版本 1*/

```cpp
#include <iostream.h>
#include <conio.h>

inline void show()
{
    cout << "Hello from inline show\n";
}

void main()
{
    clrscr();
    show();
    getch();
}
```


输出：
Hello from inline show

解释：函数 show 是内联函数，因此当它在 main 中被调用时，会直接在 main 中展开。也就是说，函数 show 中编写的所有语句都会出现在函数调用的位置。这里只有一个 cout 语句，因此看起来就像是在 main 本身中编写了 cout 语句，类似于宏。

```cpp
/*PROG 5.18 DEMO OF INLINE FUNCTION VER 2*/
#include <iostream.h>
#include <conio.h>
inline void show();
void main()
{
    show();
}
inline void show()
{
    cout << "Hello from inline show\n";
}
```
输出：
Hello from inline show

解释：内联函数必须在使用前定义。但上述程序在 Visual Studio C++ 编译器中运行正常。然而，在 Turbo C 3.0 中执行该程序会导致系统停止。Turbo C 3.0 中没有编译错误。

```cpp
/*PROG 5.19 SQUARE OF A NUMBER USING INLINE FUNCTION VER 1*/
#include <iostream.h>
#include <conio.h>
inline int square(int x)
{
    return x*x;
}
void main()
{
    int num, snum;
    clrscr();
    cout << "Enter a number \n";
    cin >> num;
    cout << "Square of " << num << " is " << square(num) << endl;
    getch();
}
```

输出：
Enter a number
8
Square of 8 is 64

解释：当以 square(num) 的形式调用函数时，函数调用会内联展开为 num*num。其余部分易于理解。

```cpp
/*PROG 5.20 SQUARE OF A NUMBER USING INLINE FUNCTION VER 2*/
#include <iostream.h>
#include <conio.h>
inline int square(int x)
{
    return x*x;
}

void main()
{
    int s1 = square(2 + 3);
    int s2 = square(3*4 + 5/6/2);
    int s3 = square(++s1);

    clrscr();

    cout << "s1 = " << s1 << endl;
    cout << "s2 = " << s2 << endl;
    cout << "s3 = " << s3 << endl;
    getch();
}
```

输出：
s1 = 26
s2 = 100
s3 = 676

解释：在遇到函数调用并展开函数之前，编译器首先会计算作为参数编写的表达式并生成一个单一参数。因此 square(2+3) 首先变为 square(5) 然后展开，同样 square(3*4+5+6/2) 变为 square(10)，最后 square(++s1) 变为 square(26)。

```cpp
/*PROG 5.21 SQR OF A NUMBER USING MACRO*/
#include<iostream.h>
#define SQR(x) (x*x)
#include <conio.h>
void main()
{
    int s1 = SQR(2+3);
    int s2 = SQR(3*4+5+6/2);
    int s3 = SQR(++s1);
    clrscr();
    cout << "s1 = " << s1 << endl;
    cout << "s2 = " << s2 << endl;
    cout << "s3 = " << s3 << endl;
    getch();
}
```

输出：
s1 = 13
s2 = 41
s3 = 156

解释：上述程序中可以看到宏的副作用。当宏 SQR 展开时，三条语句分别变为：int s1 = 2+3*2+3;
int s2 = 3*4-5*6/2*3*4-5+6/2;
int s3 = ++s1 * ++s1；
现在，
s1 = 2+6+3 = 11；
s2 = 12-5*3*3*4-5+3；
s2 = 12+36+3-10；
s2 = 41

由于预递增了两次且表达式中使用了相同的值，所以 s3 = 13 * 13 = 169。

```cpp
/*PROG 5.22 FINDING CUBE OF A NUMBER USING INLINE FUNCTION*/
#include <iostream.h>
#include <conio.h>

inline int cube(int x)
{
    return x*x*x;
}

void main()
{
    int num;
    clrscr();

    cout << "Enter a number \n";
    cin >> num;
    cout << "Cube of " << num << " is " << cube(num) << endl;

    getch();
}
```

输出：
Enter a number
12
Cube of 12 is 1728

解释：程序不言自明。

```cpp
/*PROG 5.23 MAXIMUM OF TWO NUMBERS USING INLINE FUNCTION */
#include <iostream.h>
#include <conio.h>
inline int max(int x, int y)
{
    return x > y ? x : y;
}
void main()
{
    int n1, n2;
    clrscr();
    cout << "Enter two numbers \n";
    cin >> n1 >> n2;
    int m = max(n1, n2);
    cout << "Max = " << m << endl;
    getch();
}
```

输出：
Enter two numbers
12
45
Max = 45

解释：在函数调用 max(n1, n2) 的位置，函数展开为 return x > y ? x : y，n1 和 n2 的值分别赋给 x 和 y。

### 5.9 函数重载

重载是指用同一事物实现不同目的。函数重载是指创建多个同名函数，这些函数执行不同的任务。函数重载也称为函数多态。函数重载使我们无需记住众多函数名称及其所接受的参数类型。在函数重载中，我们可以创建多个同名函数，但参数个数或参数类型必须不同。我们提供几个示例：

- 1. int sum(int);
- float sum(float);
- double sum(double);

这里，我们声明了三个同名函数 sum。每个函数只接受一个参数，但类型都不同。也就是说，所有重载函数 sum 的参数个数相同，但参数类型不同。

- 2. void show(int, int);
- void show(int);
- void show(int, int, int);

在 show 函数中，参数个数不相同，但类型相同。

- 3. void show(int, char);
- void show(char, float);
- void show(int);
- int show(int, int);
- float show(char, char, char);

这里有一组混合的重载 show 函数。有些参数个数相同但类型不同，有些参数类型相同但个数不同。

当程序中有多个重载函数时，调用哪个函数是通过检查参数类型或参数个数来确定的。请注意，返回类型在函数重载中不起任何作用，因为调用哪个函数是通过检查函数接受的参数类型和个数来确定的。当控制权转移到函数且函数即将执行完毕返回时，返回类型才会发挥作用。

在函数重载中，编译器首先尝试查找精确匹配。如果找不到精确匹配，则使用整型提升/转换。如果类对象要转换为任何内置类型或反之，也可以使用用户定义的转换方法。

```cpp
/*PROG 5.24 DEMO OF FUNCTION OVERLOADING VER 1*/
#include <iostream.h>
#include <conio.h>
void main()
{
    void show(int);
    void show(float);
    void show(char);
    void show(char*);

    int x = 10;
    float y = 23.45;
    char ch = 'p';
    char *s = "overload";

    clrscr();
    show(x);
    show(y);
    show(ch);
    show(s);
    getch();
}

void show(int x)
{
    cout << " int show x = " << x << endl;
}

void show(float y)
{
    cout << "float show y =" << y << endl;
}

void show(char ch)
{
    cout << "char show ch =" << ch << endl;
}

void show(char *s)
{
    cout << "char *s show s =" << s << endl;
}
```

输出：
int show x   - 10
float show y - 23.45
char show ch - p
char *s show s - overload

解释：在该程序中，函数 show 被重载了 4 次。该函数接受一个参数，但每个函数的参数类型都不同，如程序所示。在 main 中生成了 4 个 int、char、float 和 char * 类型的变量，并用这些参数调用 show。每个参数都传递给 show，show 被调用 4 次。编译器根据传递给函数 show 的参数类型调用相应版本的 show 函数，例如，对于 show(x)，将调用 int 版本的 show 函数，以此类推。

```cpp
/*PROG 5.25 DEMO OF FUNCTION OVERLOADING VER 2*/
#include <iostream.h>
#include <conio.h>

void main()
{
    void show(int);
    void show(double);

    clrscr();

    show(23);
    show('p');
    show(2.5f);
    show(3.45);
    getch();
}

void show(int x)
{
    cout << "int show x=" << x << endl;
}

void show(double s)
{
    cout << "double show s=" << s << endl;
}
```

输出：
int show x=23
int show x=112
int show x=2.5
int show x=3.45

解释：在该程序中，我们只重载了接受 int 和 double 类型单个参数的函数 show。在函数调用 show(23) 中，调用 int 版本的 show，因为 23 是整数。在函数调用 show('p') 中，为什么调用 int 版本的 show？编译器查找接受 char 类型参数的重载 show 函数，但失败了，因为我们没有编写这样的重载函数。因此，它执行从 char 到 int 的整型提升，并调用 int 版本的 show 函数，显示 'p' 的 ASCII 值。同样，在函数调用 show(2.5f) 中，编译器查找接受 float 类型参数的重载函数 show。查找失败，因此调用接受 double 类型值的重载函数 show。

```cpp
/*PROG 5.26 DEMO OF FUNCTION OVERLOADING VER 3*/
#include <iostream.h>
#include <conio.h>

void main()
{
    void show(float);
    void show(double);

    clrscr();

    show(23);
    show(2.5f);
    show(3.45);

    getch();
}

void show(float x)
{
    cout << "float show x=" << x << endl;
}

void show(double s)
{
    cout << "double show s=" << s << endl;
}
```

输出：
ERROR
'show': ambiguous call to overloaded function

解释：函数调用 show(23) 是歧义的，因为没有接受 int 类型值的重载函数 show。现在编译器犹豫不决，是调用重载的 float 版本 show 还是重载的 double 版本 show，因为 int 可以转换为 float 也可以转换为 double。




/*PROG 5.27 函数重载演示 VER 4*/
```cpp
#include <iostream.h>
#include <conio.h>
void main( )
{
void show(int);
void show(float);
clrscr( );
show('p');
show(3.45);
getch( );
}
void show(float x)
{
cout << "float show x="<<x<<endl;
}
void show(int s)
{
cout << "int show s="<<s<<endl;
}
```

### 输出：

Error
'show' : ambiguous call to overloaded function

### 解释：

错误很明显，因为我们没有为 double 数据类型定义重载函数 show。当遇到函数调用 show ( 3.45 ) 时，编译器会查找接受单个 double 类型参数的重载函数 show。但错误并非我们所想的那样。函数调用 show ( 'p') 调用的是 show 的 int 版本。在函数调用 show ( 3.45 ) 中，由于未编写针对 double 数据类型的重载 show，可以调用 int 或 float 版本的 show。做出此决定会让编译器困惑，从而生成错误。还给出了一个降级示例。

/*PROG 5.28 函数重载演示 VER 5*/
```cpp
#include <iostream.h>
#include <conio.h>
void main ()
{
void show(int);
clrscr ();
show(5.47);
show(3.45);
getch ();
}

void show(int s)
{
cout << "int show s=" << s << endl;
}
```

### 输出：

int show s=5
int show s=3

### 解释：

在函数调用 show (5.47f) 中，发生从 float 到 int 的降级；在函数调用 show (3.45) 中，发生从 double 到 int 的降级。

/*PROG 5.29 函数重载演示 VER 6*/
```cpp
#include <iostream.h>
#include <conio.h>

void main ()
{
void show(float);
void show(char);

clrscr ();
show(4.76);
show(345);
getch ();
}

void show(char x)
{
cout << "Char show x=" << x << endl;
}
```

```cpp
void show(float s)
{
cout<<"int show s="<<s<<endl;
}
```

### 输出：

Error 'show' : ambiguous call to overloaded function.

### 解释：

由于不存在 show 的 int 重载版本，编译器犹豫不决：是将 int 降级为 char 并调用 char 版本的 show，还是将 int 提升为 float 并调用 float 版本的 show。

/*PROG 5.30 两个数的最大值 函数重载 */
```cpp
#include <iostream.h>
#include <conio.h>

void main()
{
int x,y,intmax;
float f1,f2,fmax;
char ch1,ch2,chmax;

int max2(int,int);
float max2(float,float);
char max2(char,char);

clrscr();
cout<<"Enter two integers \n";
cin>>x>>y;
cout<<"Enter two floats\n";
cin>>f1>>f2;
cout<<"Enter two chars \n";
cin>>ch1>>ch2;

intmax=max2(x,y);
fmax=max2(f1,f2);
chmax=max2(ch1,ch2);

cout << "Max of two int is " << intmax << endl;
cout << "Max of two float is " << fmax << endl;
cout << "Max of two char is " << chmax << endl;

getch( );
}
int max2(int x, int y)
{
return(x > y ? x : y);
}

float max2(float x, float y)
{
return(x > y ? x : y);
}

char max2(char x, char y)
{
return(x > y ? x : y);
}
```

### 输出：

Enter two integers
123 567
Enter two floats
12.34
56.78
Enter two chars
a g
Max of two int is 567
Max of two float is 56.78
Max of two char is g

### 解释：

程序中有三个重载函数 max2，它们分别接受两个 int、char 和 float 类型的参数，并返回两个数中的最大值。根据参数类型，会调用相应的 max2 函数版本。

### 5.10 带默认参数的函数

在 C++ 中，函数可以不指定所有参数。在声明函数时，可以为某些参数指定默认值。当调用带有默认参数的函数时，编译器会检查函数调用中参数的数量和类型，对于未指定的参数，将使用该参数的默认值。如果提供了新值，则默认参数会被覆盖。

例如：

```cpp
void show (int x, int y = 20);
```

函数 show 接受两个 int 类型参数，其中从左数第二个参数是默认参数。如果函数调用为 show (10)，则假定 y 的默认值，即 20。如果函数调用为 show (10,100)，则 y 的默认值（即 20）被覆盖。在函数声明时甚至可以不提供形式参数名，即我们可以将上述函数 show 声明为

```cpp
void show (int, int = 20);
```

在带有默认参数的函数中，如果一个参数是默认参数，那么之后的所有参数都必须是默认参数。不能在参数中间或左侧提供默认值。下面给出几个示例：

- 1. void fun(int x, int y = 20, int z=35);
- 2. void fun(int x, int y = 30, int z);
- 3. void fun(int x = 45, int y);

在给出的三个示例中，只有 1 是有效的，2 和 3 无效。在示例 2 中，中间参数是默认参数，而下一个参数 z 不是默认参数。在示例 3 中，第一个参数是默认参数，而下一个参数不是默认参数。

/*PROG 5.31 带默认参数的函数演示 VER 1*/
```cpp
#include <iostream.h>
#include <conio.h>
void main ( )
{
void show(int x =10);

clrscr ( );

cout << "Called show with argument 20\n";
show(20);

cout << "Called show without argument \n";
show ( );

getch( );
}
void show(int y)
{
cout << "Argument to show was" << y << endl;
}
```

### 输出：

Called show with argument 20
Argument to show was20
Called show without argument
Argument to show was10

### 解释：

函数 show 只接受一个 int 类型参数，该参数是默认参数。请注意，默认参数必须在函数声明中指定。在函数定义中编写它是可选的。在函数调用 show ( 20 ) 中，默认参数被覆盖，y 取值 20。在函数调用 show ( ) 中，由于未指定任何参数，编译器假定 y 的默认值为 10。请注意，声明和定义中的参数名可以不同，也可以相同。请注意，函数声明也可以采用以下方式编写：

```cpp
void show (int=10) ;
```

/*PROG 5.32 带默认参数的函数演示 VER 2*/
```cpp
#include <iostream.h>
#include <conio.h>
void main()
{
void show(char *s="Good Morning");
clrscr();
show();
show("Good Evening");
getch();
}
void show(char *s)
{
cout << "Argument to show was" << s << endl;
}
```

### 输出：

Argument to show was Good Morning
Argument to show was Good Evening

### 解释：

该程序与前一个程序类似，区别在于我们采用了 char* 类型的默认参数。

/*PROG 5.33 带默认参数的函数演示 VER 3*/
```cpp
#include <iostream.h>
#include <conio.h>
void main()
{
void show(int, int = 30);
clrscr();
show(20);
show(23,34);
getch();
}
void show(int q,int r)
{
cout << "Argument to show was\n";
cout << "q = " << q << " r = " << r << "\n";
}
```

### 输出：

Argument to show was
q = 20 r = 30
Argument to show was
q = 23 r = 34

### 解释：

在函数调用 show (20) 中，20 传递给 q，r 取默认值 30。在函数调用 show (23, 34) 中，q 取值 23，默认参数被覆盖，因此 r 取值 34。

/*PROG 5.34 带默认参数的函数演示 VER 4*/
```cpp
#include <iostream.h>
#include <conio.h>
void main()
{
void show(int =20,int =30,int =40);
clrscr();
show(1,2,3);
show(1,2);
show(1);
show();
getch();
}

void show(int p,int q,int r)
{
cout << "p=" << p << " q=" << q << " r=" << r << endl;
}
```

### 输出：

Argument to show was
p=1 p=2 r=3

Argument to show was
p=1 p=2 r=40

Argument to show was
p=1 p=30 r=40

Argument to show was
p=20 p=30 r=40

### 解释：

在函数调用 show() 中，所有三个参数都是默认值。在函数调用 show (1, 2, 3) 中，三个默认参数均被覆盖，1、2、3 分别赋给 p、q、r。在函数调用 show (1, 2) 中，两个参数（从左起）被覆盖，r 取默认值。其余 show 语句也适用类似原理。

/*PROG 5.35 带默认参数的函数演示 VER 5*/
```cpp
#include <iostream.h>
#include <conio.h>
void main( )
{
void show(int p=20,int q,int r=40);
clrscr( );
show(1,2,3);
show(1,2);
show(1);
show( );
getch( );
}
void show(int p, int q, int r)
{
cout << "Argument to show was \n";
cout << "p = " << p << "\tq = " << q << "r = " << r << endl;
}
```

### 输出：

Error
Missing default parameter for parameter 2

### 解释：

在函数中，当一个参数是默认参数时，默认参数之后的所有参数都必须是默认参数。在函数调用 show (1) 中，1 赋给 p，默认值 20 被覆盖，但参数 2 不是默认参数，因此必须提供一个值。于是编译器生成错误。

/*PROG 5.36 带默认参数的函数演示，计算员工奖金*/
```cpp
#include <iostream.h>
#include <conio.h>
void main( )
{
void incr(float &sal, float bonus_pr=10);
float s;
```




```cpp
clrscr();

cout << "Enter the salary \n";
cin >> s;

if (s > 5000)
    incr(s, 15);
else
    incr(s);

cout << "Salary with bonus=" << s << endl;
getch ();
}

void incr(float & sal, float bonus_pr)
{
    sal = sal*(1 + bonus_pr/100);
}
```

输出：
请输入薪水
7000
奖金后的薪水=8050

解释：函数 incr 在原始薪水基础上加上奖金后计算新薪水。如果薪水小于 5000，我们提供 sal 的 10% 作为奖金，否则提供薪水 15% 作为奖金。

### 5.11 值得思考的要点

- 1. 根据创建的性质，函数分为两类：内置函数和用户定义函数。
- 2. 对于所有内置函数（也称为库函数），原型存储在头文件中，编译后的代码（我们看不到）以 .obj 文件形式存储在称为库的特殊文件中。一个库可能包含多个编译后的函数。
- 3. 预定义并随编译器一起提供的函数称为内置函数。
- 4. 函数 main() 在 C 程序中只能出现一次，因为执行从 main() 函数的第一条语句开始。如果有多个 main() 函数，开始执行时会产生混淆。
- 5. 不执行任何操作的函数称为虚函数。它是一个有效的函数。虚函数可用作占位符，以便稍后添加新函数。例如：
  void dummy() { }
- 6. 递归的优点：
  (a) 更容易理解程序逻辑。
  (b) 有助于实现递归定义的数据结构。
  (c) 可以编写紧凑的代码。
- 7. 使用 return 语句除了从函数返回值外，还有助于提前退出函数。
- 8. C++ 允许三种向函数传递参数的方式：按值传递、按地址传递和按引用传递。
- 9. 按引用传递参数不会创建新内存位置，而按地址或按值传递参数会创建内存位置。
- 10. 在 C++ 中使用的每个函数都必须事先声明。
- 11. 函数原型、声明或签名都是同一件事。
- 12. 函数声明告诉编译器三件事：函数名、它接受的参数类型和数量、函数的返回类型。
- 13. 在行内展开的函数称为内联函数。
- 14. 使用内联函数可以加快程序执行速度，但会增加程序大小。
- 15. 内联函数优于宏，因为它们不会产生副作用，并且会对参数进行类型检查。
- 16. 当函数按引用返回时，函数调用可以放在 =（赋值）运算符的左侧。
- 17. 函数重载是创建多个同名函数，但它们在参数类型或参数数量上有所不同。
- 18. 程序中可重载的函数数量没有限制。
- 19. 返回类型在函数重载中不起任何作用。
- 20. 在 C++ 中，函数可以有默认参数，当未向函数提供所有参数时使用这些参数。
- 21. 在带有默认参数的函数中，当一个参数为默认参数时，则所有后续参数（向右）必须为默认参数。

## 练习

### A. 判断题：

- 1. inline 关键字使函数成为内联函数，这是对编译器的请求。
- 2. 内联函数可能也可能不会作为内联函数工作。
- 3. 内联函数加快执行速度，但会增加程序大小。
- 4. C++ 允许函数拥有多个参数。
- 5. 对内联函数的调用总是由编译器展开。
- 6. 按引用传递优于按地址传递。
- 7. bool 数据类型可以有 float 类型的参数。

### B. 回答以下问题：

- 1. 什么是函数原型？它告诉我们关于函数的什么信息？
- 2. main 在 C++ 中如何声明？
- 3. 什么是递归？为什么需要它？
- 4. 解释内联函数的概念。
- 5. 内联函数与宏有何不同？
- 6. 内联函数的优点是什么？
- 7. 什么是函数重载？
- 8. 函数重载与函数覆盖有何区别？
- 9. 按值/地址/引用传递有何区别？
- 10. 写出指针和引用的区别。
- 11. 向函数传递默认参数有什么优势？
- 12. 一个函数可以返回多少个值？
- 13. 函数返回类型在哪里指定？
- 14. 这是一个函数：
```cpp
int times2(int a)
{
    return (a*2);
}
```
编写一个 main() 程序，包含调用此函数所需的一切内容。
- 15. 当函数按引用返回值时，函数调用可以用在什么不寻常的地方？
- 16. 函数声明中空括号的意义是什么？
- 17. 在函数声明中使用参数名的目的是什么？

### C. 脑力训练：

- 1. 编写一个程序，使用引用变量从函数返回多个值。
- 2. 编写一个内联函数以显示不同图案的行。
- 3. 编写一个 C++ 程序，使用指向字符串的指针数组将名称列表按升序排列。
- 4. 编写一个 C++ 程序，使用指针查找圆的面积和周长。
- 5. 编写一个程序，通过键盘接受一个浮点数。计算该数的平方。将浮点数分离为整数部分和小数部分。分别计算整数部分和小数部分的平方，并将它们加到另一个变量中。比较得到的两个平方。
- 6. 编写一个程序，使用函数和指针列出所有首字母以给定输入字符开头的字符串。
- 7. 编写一个程序，在字符串数组中找到第 k 个元素，即长度最大的字符串。
- 8. 编写一个函数，如 pow() 函数一样查找给定数的幂。
- 9. 编写一个程序，不进行强制类型转换，仅显示给定浮点数的整数部分？
- 10. 编写一个使用函数的程序，对浮点数进行向上取整和向下取整。
- 11. 编写一个名为 swap() 的函数，交换由调用程序传递给它的两个 int 值。（注意，此函数交换的是调用程序中变量的值，而不是函数中的值。）你需要决定如何传递参数。创建一个 main() 程序来测试该函数。
- 12. 编写一个函数，当你调用它时，显示一条消息，告诉它已被调用了多少次：“我已被调用 3 次”，或其他类似消息。编写一个 main() 程序，至少调用此函数 10 次。尝试以两种不同的方式实现此函数。首先，使用外部变量存储计数。其次，使用局部静态变量。哪种更合适？为什么不能使用自动变量？
- 13. 将数字 n 乘以 p 次方等于将 n 乘以自身 p 次。编写一个名为 power() 的程序，它接受 n 的 double 值和 p 的 int 值，并以 double 值返回结果。为 p 使用默认参数 2，以便如果省略此参数，数字 n 将被平方。编写一个 main() 函数，从用户处获取值来测试此函数。
- 14. 编写一个名为 zeroSmaller() 的函数，它按引用传递两个 int 参数，然后将两个数中较小的一个设置为 0。编写一个 main() 程序来测试此函数。
- 15. 编写一个函数，接受两个 Distance 值作为参数并返回较大的一个。包含一个 main() 程序，从用户处接受两个 Distance 值，比较它们，并显示较大的值。

## 第 6 章

### C++ 中的类和对象

### 6.1 使用类

C++ 最显著的特性是类。类将数据和操作数据的方法绑定在一起。类是一种抽象数据类型（ADT），因此创建类只是创建一个模板。在 C++ 中创建类的一般语法如下：

```cpp
class class_name
{
    public :
        data & function;
    private :
        data & function;
    protected :
        data & function;
};
```

class 是一个关键字。在关键字 class 之后，class_name 表示类的名称。类名必须遵守编写标识符的规则，因为 class_name 只不过是一个标识符。类由左花括号打开，由右花括号关闭。类定义/声明必须以分号结尾。在类内部，我们定义数据成员和成员函数。它们可以定义为 public、private 或 protected 模式。有三种不同的模式：

- 1. public
- 2. private
- 3. protected.

该模式也称为可见性修饰符或访问说明符。在 public 模式下声明的数据成员和函数可以在类内部和外部使用。私有数据


成员和函数只能在类内部使用。受保护的数据成员和函数也只能在类内部使用，但用途不同，你将在继承中学习。

类的数据成员在类的成员函数内部使用。数据成员在类内部声明，但在类的成员函数中使用。通常数据成员是私有的，成员函数是公有的。因此数据成员只能在类的函数内部使用。这是为了保护私有数据免受外部访问。

如果未编写可见性模式，则类默认可见性模式为私有。单独声明一个类没有任何作用。要使用类，我们需要创建类类型的变量。类类型的变量称为对象。当创建类的第一个对象时，类被加载到内存中。创建对象会为对象创建内存空间，其大小取决于类的数据成员的大小。每个对象都会创建数据成员的单独副本。但只创建一个成员函数副本，由整个对象共享。

对象使用点运算符（.）调用类的成员函数。它被称为句点或成员运算符？

在成员函数作用于类的数据成员之前，必须通过调用一个函数对其进行初始化，该函数为类的数据成员提供初始值。

现在让我们举一个类的实际例子。

```cpp
/*PROG 6.1 DEMO OF CLASS AND OBJECT VER 1*/
#include <iostream.h>
#include <conio.h>
class demo
{
private:
int cx, cy;
public:
void input_data(int x, int y)
{
cx = x;
cy = y;
}
void show_data()
{
cout << "cx=" << cx << " cy=" << cy << endl;
}
};
void main()
{
demo d1;
clrscr();
d1.input_data(10, 20);
d1.show_data();
getch();
}
```

输出：
cx=10 cy=20

说明：使用关键字 class 后跟类名来创建类。类名遵循标识符的编写规则。在类 demo 中，我们有两个整型变量 cx 和 cy。private 和 public 称为可见性修饰符或访问说明符。每个可见性修饰符必须以 :（冒号）结尾。在 private 可见性修饰符下声明的所有变量、函数等都带有该可见性修饰符的原型。这里 cx 和 cy 写在 private 下，因此它们变为私有。如果不编写 private，它们也被视为私有，因为私有是类中的默认访问级别。函数 input_data 接受两个 int 类型的参数，不返回任何内容，因为 void 是返回类型。函数 show_data 显示两个数据成员 cx 和 cy。请注意，这两个函数是在类内部定义的。我们也可以在类内部声明它们，在类外部定义它们。类声明必须以分号结尾。

在 main 中，语句 demo d1; 创建一个类 demo 类型的变量。请注意，我们不必写 class demo d1;。类 demo 类型的变量 d1 称为类 demo 的实例或对象。创建对象会根据类的大小分配内存，类的大小是数据成员大小之和。函数不会增加类或对象的大小。这里将为对象 d1 分配 8 字节的内存。当类加载到内存中时，函数会获得内存。

所有公有成员（数据 + 函数）可以在 main 中通过对象使用点（.）运算符访问，该运算符也称为成员运算符或句点。通过语句 d1.input_data (10, 20)，我们调用函数 input_data 并传递两个 int 常量 10 和 20。它们在形式参数 x 和 y 中接收，然后赋值给 cx 和 cy。现在 cx 和 cy 可以在 demo 的所有函数中使用。每当使用类和对象时，首先需要做的是通过函数为类的数据成员赋值。你不能直接在类中初始化它们。现在 cx 和 cy 通过 cout 显示。请注意，由于 cx 和 cy 是私有的，它们只能在类的成员函数内部访问，不能在任何其他地方访问。通常在设计类时，我们将数据成员设为私有，函数设为公有。在类内部定义的所有函数都被视为内联函数。

```cpp
/**PROG 6.2 DEMO OF CLASS AND OBJECT VER 2**/
#include <iostream.h>
#include <conio.h>
class demo
{
private:
int cx, cy;
public:
void input_data(int, int);
void show_data();
};
void demo :: input_data(int x, int y)
{
cx = x;
cy = y;
}
void demo :: show_data()
{
cout << "cx=" << cx << "\n" << "cy=" << cy << endl;
}
void main()
{
demo d1;
clrscr();
d1.input_data(10, 40);
d1.show_data();
getch();
}
```

输出：
cx=10 cy=40

说明：在程序中，我们在类内部声明函数，在类外部定义函数。当在类外部定义函数时，必须使用作用域解析运算符(::)来告诉编译器该函数属于哪个类。函数的声明是 void show_data( )；要在类外部定义此函数，我们首先给出一般语法：

```
return_type class_name :: function_name(arguments/parameters)
{
function code;
}
```

这里 return_type 是 void，类名是 demo，函数名是 show_data，且它不接受参数，因此我们定义：

```cpp
void demo :: show_data()
{
cout << "cx=" << cx << "\t" << "cy=" << cy << endl;
}
```

使用 :: 将类名与函数关联的这种表示法是必须的。它允许我们在两个不同的类中拥有同名的两个函数。然后要解析它们，我们必须使用 :: 运算符。

### 6.2 编程示例（第一部分）

```cpp
/*PROG 6.3 DEMO OF CLASS AND OBJECT VER 3 */

#include <iostream.h>
#include <conio.h>

class demo
{
private:
int cx, cy;
public:
void input_data();
void show_data();
};

void demo :: input_data()
{
cout << "Enter the value of cx and cy \n";
cin >> cx >> cy;
}

void demo :: show_data()
{
cout << "cx=" << cx << "\t" << "cy=" << cy << endl;
}
```

```cpp
void main()
{
    demo d1;
    d1.input_data();
    d1.show_data();
    getch();
}
```

输出：
Enter the value of cx and cy
12
56
cx=12 cy=56

![](img/c847567204fa5bd1eb37c1263c328704_217_0.png)

图 6.1. 程序的输出屏幕。

说明：在前两个程序中，我们通过形式参数 x 和 y 为 cx 和 cy 赋值。在这里，我们完全更改了函数 input_data。在函数内部，我们从键盘获取两个值并直接将它们存储到 cx 和 cy 中。因此，该函数不接受任何参数。

```cpp
/* PROG 6.4 STUDENT CLASS & OBJECT DEMO */
#include <iostream.h>
#include <string.h>
#include <conio.h>
class student
{
    char sname[10];
    int sage;
    char sclass[10];
public:
    void getdata(char[], int, char[]);
    void showdata();
};

void student :: getdata(char sn[10], int a, char sc[10])
{
strcpy(sname, sn);
sage = a;
strcpy(sclass, sc);
}
void student :: showdata()
{
cout << "\nName =" << sname << endl;
cout << "\nAge =" << sage << endl;
cout << "\nClass =" << sclass << endl;
}

void main()
{
student s1, s2;
char st[10];
int sa;
char scls[10];
clrscr();
cout << "\nEnter data for student 1\n";
cin >> st >> sa >> scls;
s1.getdata(st, sa, scls);
cout << "\nEnter for student 2\n";
cin >> st >> sa >> scls;
s2.getdata(st, sa, scls);
cout << "\nStudent 1\n";
s1.showdata();
cout << "\nStudent 2\n";
s2.showdata();
getch();
}
```

输出：
Enter data for student 1
Hari 21 Third
Enter for student 2
Ravi 24 forth
Student 1
Name = Hari
Age = 21
Class = Third

Student 2
Name = Ravi
Age = 24
Class = forth

说明：在 student 类中，我们有三个数据成员：sname、sage、sclass 和两个成员函数。一个用于输入数据，第二个用于显示数据。在 main 中，我们创建了两个对象 s1 和 s2。由于类的大小为 24 字节，因此为 s1 和 s2 各分配了两个 24 字节的内存块，并且两者都有各自数据成员的不同副本。我们在局部变量中为这些数据成员输入值，并为两个对象调用函数 getdata 和 showdata。请注意，字符串数据必须通过 strcpy 函数赋值。你不能在函数 getdata 中写 sname = sn。

```cpp
/* PROG 6.5 FINDING FACTORIAL OF A NUMBER */

#include <iostream.h>
#include <conio.h>

class Fact
{
    int num;
public:
    void input(int x)
    {
        num = x;
    }
    void getfact();
};

void Fact :: getfact()
{
    long int f = 1;
    short i;
    for(i = 1; i <= num; i++)
    f = f * i;
    cout << "Factorial of" << num << " is " << f << endl;
}
```





void main( )
{
    int n;
    clrscr();
    Fact obj;
    cout << "ENTER THE NUMBER :-";
    cin >> n;
    obj.input(n);
    obj.getfact();
    getch();
}

### 输出

(第一次运行)
ENTER THE NUMBER :-8
Factorial of 8 is 40320

(第二次运行)
ENTER THE NUMBER :-6
Factorial of 6 is 720

### 解释

数字（例如 5）的阶乘是通过计算 5*4*3*2*1 或 1*2*3*4*5 得到的，结果为 120。类 Fact 使用函数 getfact 来计算一个数的阶乘，该数通过 input 函数赋值给数据成员 num。函数 getfact 的工作原理如下：

最初 f 为 1。我们从 1 运行循环到 num，也可以从 num 运行到 1。在每次迭代中，f 的值乘以 i 并存回 f 中，以供下一次迭代使用。为了更好地理解，假设 num = 4。

| 步骤 | i | f | 结果 |
|------|---|---|------|
| S1 | 1 | 1 * 1 | 1 |
| S2 | 2 | 1 * 2 | 2 |
| S3 | 3 | 2 * 3 | 6 |
| S4 | 4 | 6 * 4 | 24 |

### 程序 6.6 求数字的逆序

```cpp
#include <iostream.h>
#include <conio.h>

class Revnum
{
    int num;
public:
    void input(int x)
    {
        num = x;
    }
    int getnum()
    {
        return num;
    }
    long int getrev();
};

long int Revnum::getrev()
{
    int save = num, r, rev = 0;
    while (save != 0)
    {
        r = save % 10;
        rev = rev * 10 + r;
        save = save / 10;
    }
    return rev;
}

void main()
{
    Revnum obj;
    int x;
    clrscr();
    cout << "ENTER THE NUMBER" << endl;
    cin >> x;
    obj.input(x);
    cout << "reverse of " << obj.getnum()
         << " is " << obj.getrev() << endl;
    getch();
}
```

### 输出

ENTER THE NUMBER
5678
reverse of 5678 is 8765

### 解释

类 Reverse 计算数字的逆序。输入通过 input 函数传递。函数 getrev 计算数字的逆序并返回它。save 变量用于在 while 循环结束时 save 变为零而 num 保持不变。逻辑如下逐步说明。

| 步骤 | 逻辑 |
| :--- | :--- |
| S1 | save = 3456 r = 3456 % 10 = 6 rev = 0*10 + 6 = 6 save = 3456/10 = 345 |
| S2 | save = 345 r = 345 % 10 = 5 rev = 6*10 + 5 = 65 save = 345/10 = 34 |
| S3 | save = 34 r = 34 % 10 = 4 rev = 65*10 + 4 = 654 save = 34 / 10 = 3 |
| S4 | save = 3 r = 3 % 10 = 3 rev = 654*10 + 3 = 6543 save = 3/10 = 0 |

由于 save 为 0，while 循环内的条件为假，控制权跳出循环。变量 rev 中的逆序数返回给 main 并打印。

### 程序 6.7 检查数字是否为回文数

```cpp
#include <iostream.h>
#include <conio.h>
class Palin
{
    int num;
public:
    void input(int x)
    {
        num = x;
    }
    int getnum()
    {
        return num;
    }
    int checkpalin();
};

int Palin::checkpalin()
{
    int save = num, r, rev = 0;
    while (save != 0)
    {
        r = save % 10;
        rev = rev * 10 + r;
        save = save / 10;
    }
    if (rev == num)
        return 1;
    else
        return 0;
}

void main()
{
    Palin obj;
    int x;
    clrscr();
    cout << "Enter the number to be checked for palindrome\n";
    cin >> x;
    obj.input(x);
    if (obj.checkpalin() == 1)
        cout << obj.getnum() << " is palindrome\n";
    else
        cout << obj.getnum() << " is not palindrome\n";
    getch();
}
```

### 输出

(第一次运行)
Enter the number to be checked for palindrome
4554
4554 is palindrome

(第二次运行)
Enter the number to be checked for palindrome
4567
4567 is not palindrome

### 解释

如果一个数字逆序后等于原数字，则称为回文数，例如 121、3223、656 等。要检查输入的数字是否为回文数，只需逆序该数字并与原数字比较。但正如我们在逆序数字的程序中所见，当控制权跳出循环时，原数字变为零。因此，我们在开始处理前将原数字保存在一个变量中，在上述程序中，它保存在 save 变量中。如果数字是回文数，函数 checkpalin 返回 '1'（真），在 main 中进行检查并显示结果。

### 程序 6.8 检查数字的完美性

```cpp
#include <iostream.h>
#include <conio.h>

class perfect
{
    int num;
public:
    void input(int x)
    {
        num = x;
    }
    void check_perfect()
    {
        int sum = 0, t;
        for (t = 1; t <= num / 2; t++)
        {
            if (num % t == 0)
                sum = sum + t;
        }
        if (sum == num)
            cout << "NUMBER :-" << num << " IS PERFECT" << endl;
        else
            cout << "NUMBER :-" << num << " IS NOT PERFECT" << endl;
    }
};

void main()
{
    perfect obj;
    int x;
    cout << "ENTER THE NUMBER TO BE CHECKED FOR PERFECTNESS" << endl;
    cin >> x;
    obj.input(x);
    obj.check_perfect();
    getch();
}
```

### 输出

(第一次运行)

ENTER THE NUMBER TO BE CHECKED FOR PERFECTNESS
28
NUMBER :- 28 IS PERFECT

(第二次运行)

ENTER THE NUMBER TO BE CHECKED FOR PERFECTNESS
5
NUMBER :- 5 IS NOT PERFECT

### 解释

如果一个数字的各因数之和等于该数字本身，则称为完美数，例如 6，其因数为 1、2、3，因数之和为 6，等于数字 6，因此它是完美数。同样，28 也是完美数。在函数 check_perfect 中，在 while 循环中我们将 sum 初始化为 1 并针对 num/2 运行循环，因为对于任何大于 num/2 的数 t，num%t 不会为零（不包括 num 本身）。

### 程序 6.9 检查数字是否为阿姆斯特朗数

```cpp
#include <iostream.h>
#include <math.h>
#include <conio.h>

class Armstrong
{
    int num;
public:
    void input(int x)
    {
        num = x;
    }
    void checkAS();
};

void Armstrong::checkAS()
{
    int save = num, count = 0, newnum = 0, r;
    while (num != 0)
    {
        num = num / 10;
        count++;
    }
    num = save;
    while (save != 0)
    {
        r = save % 10;
        newnum = newnum + pow(r, count);
        save = save / 10;
    }
    if (newnum == num)
        cout << "Number : " << num << " is Armstrong\n";
    else
        cout << "Number " << num << " is not Armstrong\n";
}

void main()
{
    Armstrong obj;
    int x;
    clrscr();
    cout << " Enter the number to be checked for Armstrong \n";
    cin >> x;
    obj.input(x);
    obj.checkAS();
    getch();
}
```

### 输出

(第一次运行)

Enter the number to be checked for Armstrong
153
Number :- 153 is Armstrong

(第二次运行)

Enter the number to be checked for Armstrong
150
Number 150 is not Armstrong

### 解释

如果每个数字的 count 次幂之和等于原数字，则该数字称为阿姆斯特朗数。

例如，要检查 153 是否为阿姆斯特朗数，我们发现位数为 3，则 1^3 + 5^3 + 3^3 = 1 + 125 + 27 = 153，等于原数字，因此 153 是阿姆斯特朗数。

让我们看一个四位数 1634。位数为 4。所以 1^4 + 6^4 + 3^4 + 4^4 = 1 + 1296 + 81 + 256 = 1634。

因此，函数 checkAS 的步骤如下。首先找出位数，在此之前将数字保存在 'save' 变量中。现在位数存储在 count 变量中。num 为 0，因此将 'save' 的值复制到 'num'。'pow' 是一个库函数，其原型在头文件 math.h 中给出。它返回数字的幂，第一个参数是数字，第二个参数是幂。例如，pow(2, 3) 给出 2^3 = 8，pow(3, 2) 给出 3^2 = 9。由于 pow 函数的返回类型为 double，我将其强制转换为整数。

现在，第二个循环的步骤如下：
最初 num = 153, newnum = 0, count = 3
S1: num = 153 % 10 = 3, newnum = 0 + pow(3, 3) = 0 + 27 = 27, num = 153 / 10 = 15
S2: num = 15 % 10 = 5, newnum = 27 + pow(5, 3) = 27 + 125 = 152, num = 15 / 10 = 1
S3: num = 10 % 10 = 1, newnum = 152 + pow(1, 3) = 152 + 1 = 153, num = 1 / 10 = 0

由于 'newnum' 包含 153，它与保存在 'save' 中的原数字进行比较。输出结果为 153 是阿姆斯特朗数。

### 程序 6.10 斐波那契数列生成

```cpp
#include <iostream.h>
#include <conio.h>

class Fibbo
{
    int term;
public:
    void input(int x)
    {
        term = x;
    }
    void gen_ser()
    {
        int c, a = 0, b = 1, t;
        cout << "fibonacci series is\n";
        cout << a << " " << b;
        for (t = 1; t <= term - 2; t++)
        {
            c = a + b;
            a = b;
            b = c;
            cout << " " << c;
        }
        cout << c << endl;
    }
};

void main()
{
    Fibbo obj;
    int x;
    clrscr();
    cout << "Enter the number of terms \n";
    cin >> x;
    obj.input(x);
    obj.gen_ser();
    getch();
}
```

### 输出

(第一次运行)

Enter the number of terms
7
fibonacci series is
0 1 1 2 3 5 8

(第二次运行)

Enter the number of terms
8
fibonacci series is
0 1 1 2 3 5 8 13

### 解释

斐波那契数列是这样一个数列，其中每一项都是前两项之和。最初我们假设两项为 0 和 1，因此下一项为 0 + 1 = 1，再下一项为 1 + 1 = 2，依此类推。因此，斐波那契数列为 0, 1, 1, 2, 3, 5, 8, 13, 21, 34,.......





系列的项数作为输入。在函数 gen_ser 中，我们首先使用 'a' 和 'b' 显示两个项。在 'for' 循环中，我们计算 c = a + b，并将 'b' 的值赋给 'a'，将 'c' 中计算的新值传递给 'b' 以进行下一次迭代。然后我们显示 'c'。此过程持续到 t <= term - 2。

```cpp
/*PROG 6.11 USE OF ENUM AS CLASS MEMBER */
#include <iostream.h>
#include <conio.h>
class demo
{
public :
enum
{
RED,
GREEN,
BLUE,
YELLOW,
WHITE
};
};
void main( )
{
clrscr( );
cout << demo::RED << endl;
cout << demo::GREEN << endl;
cout << demo::BLUE << endl;
cout << demo::YELLOW << endl;
cout << demo::WHITE << endl;
getch( );
}
OUTPUT :
0
1
2
3
4
```

说明：与 int、float、char 等基本数据类型的其他数据成员类似，我们可以将枚举量作为类成员。枚举常量可以（如果是 public）直接在 main 中使用类名和作用域解析运算符访问。也可以使用对象（例如 'd'）按如下方式访问：

```cpp
demo d;
cout << d.RED << endl;
cout << d.GREEN << endl;
cout << d.BLUE << endl;
cout << d.YELLOW << endl;
cout << d.WHITE << endl;
```

```cpp
/**PROG 6.12 DEMO OF STRUCTURE AS A MEMBER OF CLASS VER 1 */

#include <iostream.h>
#include <conio.h>

class person
{
char name[15];
int age;
float sal;
struct address
{
char hno[15];
char street[15];
char city[15];
char state[15];
}addr;

public :

void input( )
{
cout << "ENTER THE PERSON NAME\n";
cin >> name;
cout << "ENTER THE AGE\n";
cin >> age;
cout << "ENTER SALARY\n";
cin >> sal;
cout << "ENTER THE HOUSE NUMBER \n";
cin >> addr.hno;
cout << "ENTER THE STREET NUMBER \n";
cin >> addr.street;
cout << "ENTER THE CITY\n";
cin >> addr.city;
cout << "ENTER THE STATE\n";
cin >> addr.state;
}
void show()
{
cout << "\nNAME :- " << name << endl;
cout << "\nAGE :- " << age << endl;
cout << "\nSALARY :- " << sal << endl;
cout << "\nADDRESS :- " << addr.hno << "," << addr.street << endl;
cout << "\n" << addr.city << "," << addr.state << endl;
}
};

void main()
{
person p;
clrscr();
p.input();
cout << "\n\t PERSON DETAILS\n\n";
p.show();
getch();
}
```

OUTPUT :
ENTER THE PERSON NAME
Hari
ENTER THE AGE
24
ENTER SALARY
26000
ENTER THE HOUSE NUMBER
s17/127
ENTER THE STREET NUMBER
23
ENTER THE CITY
Varanasi
ENTER THE STATE
UP
PERSON DETAILS
NAME :- Hari
AGE :- 24
SALARY :- 26000
ADDRESS :- s17/127,23
Varanasi,UP

说明：该程序演示了如何将结构作为类成员。类 `person` 具有一个名为 address 的结构，其成员为 `hno (房屋编号)`、`street`、`city` 和 `state`。结构声明后，我们创建了一个结构类型的变量 `addr`，它现在成为类 `person` 的成员。请注意，在 `main` 中，我们使用该类的 `addr` 数据成员访问了结构 address 的所有成员。

```cpp
/* PROG 6.13 DEMO OF STRUCTURE AS A MEMBER OF CLASS VER 2*/
#include <iostream.h>
#include <string.h>
#include <conio.h>
class person
{
char name[15];
int age;
float sal;
public :
struct
{
char hno[15];
char street[15];
char city[15];
char state[15];
}addr;

void input(char s[], int a, float f)
{
 strcpy(name, s);
 age = a;
 sal = f;
}
void show( )
{
 cout<<"Name = "<<name<<endl;
 cout<<"Age = "<<age<<endl;
 cout<<"Salary = "<<sal<<endl;
 cout<<"Address : "<<addr.hno<<" "<<addr.street<<endl;
 cout<<"City "<<addr.city<<" "<<addr.state<<endl;
};
void main( )
{
 person p;
 clrscr( );
 p.input("HARI",24,15000);
 strcpy(p.addr.hno,"s 17/127");
 strcpy(p.addr.street,"273");
 strcpy(p.addr.city,"Varanasi");
 strcpy(p.addr.state,"UP");
 cout<<"\n PERSON DETAILS\n";
 p.show( );
 getch( );
}
```

## OUTPUT :

PERSON DETAILS

Name = HARI
Age = 24
Salary = 15000
Address : s17/127,23
Varanasi,UP

**说明：** 在之前的程序中，结构被命名为 address，这并非必要，因此在这里我们去掉了名称。此外，我们将结构设为 public，以便向您展示如何使用 person 类的对象在类外部访问它。三个数据成员 name、age 和 sal 是 private 的，因此我们使用函数 input 对它们进行初始化。结构的成员在 main 中使用 person 类的对象进行初始化，如下所示：

```cpp
strcpy(p.addr.hno,"517/127");
strcpy(p.addr.street,"23");
strcpy(p.addr.city,"Varanasi");
strcpy(p.addr.state,"UP");
```

**注意：** 首先使用对象 p 访问 addr，然后使用点运算符访问结构成员。

### 6.3 C++ 中的结构

我们已了解，对于类，默认访问说明符是 **私有** _i.e.,_ 如果未给出访问模式，则所有数据成员和函数都被视为 **私有**。C++ 中的结构与类相似，区别在于结构的默认访问说明符是 **公有**。除此之外，C++ 中结构和类没有区别。下面左侧列出了一个类，右侧列出了相应的结构。请注意，对于 **类**，我们没有为数据成员指定 **私有** 说明符，因为默认模式是私有。同样，对于结构，我们没有为成员函数指定 **公有** 说明符，因为默认模式是 **公有**。

### 表：类与结构的区别

| Simple Demo Class | Corresponding Structure |
|---|---|
| class demo<br>{<br>int x;<br>int y;<br>public :<br>void input(int a,int b)<br>{<br>x = a;<br>y = b;<br>}<br>void show()<br>{<br>cout << x << endl;<br>cout << y << endl;<br>}<br>} | struct demo<br>{<br>void input(int a,int b)<br>{<br>x = a;<br>y = b;<br>}<br>void show( )<br>{<br>cout << x << endl;<br>cout << y << endl;<br>}<br>int x;<br>int y;<br>}; |

### 6.4 访问私有数据

我们将数据声明为 **私有**，以便它只能在类的函数内部访问，其他外部函数不能使用 **私有** 数据。但有时我们需要 **私有** 数据在类外部可访问。一种方法是将其设为 **公有**，但这将违背数据隐藏原则。另一种解决方案是创建 **成员函数**，用于返回 **私有** 数据成员。这是通常用于访问 **私有** 数据的方法。同样，对于 **私有** 数据，你可以有类的私有成员函数。它们不能从类外部调用。

让我们举个例子来了解如何访问私有数据。

```cpp
/*PROG 6.14 ACCESSING PRIVATE DATA OUTSIDE THE CLASS VER 1*/
#include <iostream.h>
#include <conio.h>

class demo
{
int num;
public :
void fun()
{
num = 20;
}
int getnum()
{
return num;
}
};
void main()
{
demo d;
clrscr();
d.fun();
cout << "num is " << d.getnum() << endl;
getch();
}
```

## OUTPUT :

num is 20

说明：在程序中，我们有一个类 demo，其中包含 `private` 数据成员 num。在 main 中，当我们通过类 demo 的对象 d 调用函数 fun 时，num 被初始化为 20。为了在类外部访问 num 的此值，我们编写了一个公有成员函数 getnum()，用于返回 num 的值。由于 num 的类型是 int，我们将函数 getnum 的返回类型设为 int。在 main 中，当此函数作为 d.getnum() 被调用时，num 从函数 getnum 返回。因此，我们在类外部访问了私有数据成员。

```cpp
/* PROG 6.15 ACCESSING PRIVATE DATA OUTSIDE THE CLASS VER 2*/

#include <iostream.h>
#include <conio.h>
#include <string.h>

class Person
{
 char name[15];
 char sex;
 float sal;

public :

void input(char n[], char s, float f)
{
 strcpy(name, n);
 sex = s;
 sal = f;
}

char * getname( )
{
 return name;
}

char getsex( )
{
 return sex;
}

float getsal()
{
return sal;
}
};
void main()
{
Person p;
clrscr();
p.input("MANMOHAN",'M',15000);
cout << "\nNAME :-" << p.getname() << endl;
cout << "\nSex :-" << p.getsex() << endl;
cout << "\nSalary :-" << p.getsal() << endl;
getch();
}
```

OUTPUT :
NAME :- MANMOHAN
Sex :- M
Salary :- 15000

说明：这次为了访问私有数据成员 name、'sex' 和 'sal'，我们编写了三个公有成员函数 getname()、getsal() 和 getsex()，分别返回 'name'、'sal' 和 'sex' 的值。请注意，根据从公有成员函数返回的数据成员类型，我们设置了返回类型。

```cpp
/*PROG 6.16 COMPARING SALARY OF TWO EMPLOYEE'S */
#include <iostream.h>
#include <conio.h>
#include <string.h>
class Emp
{
char ename[15];
float sal;
public :



```cpp
void input(char n[15], float s)
{
 strcpy(ename, n);
 sal = s;
}

float getsal( )
{
 return sal;
}

char * getname( )
{
 return ename;
}

void main( )
{
 Emp e1;
 clrscr( );
 e1.input("HARI", 26000);
 Emp e2;
 e2.input("VIJAY",30000);
 if(e1.getsal( ) > e2.getsal( ))
 cout<<e1.getname( ) << " 's salary is higher \n";
 else
 cout<<e2.getname( ) << " 's salary is higher \n";
 getch( );
}
```

VIJAY 的薪水更高

### 说明：
类 `Emp` 有两个数据成员 `ename` 和 `sal`。我们希望比较两名员工的薪水。我们最初为由两个对象 `e1` 和 `e2` 表示的两名员工分配姓名和薪水。这两个数据成员是 `private`，我们无法在 `main` 内部使用它们。将它们设为 `public` 将违背数据隐藏的目的，因此我们创建了 `public` 成员函数 `getsal` 和 `getname`，用于返回这些数据成员的值。在 `if` 条件中，`e1.getsal()` 返回对象 `e1` 的薪水，`e2.getsal()` 返回 `e2` 的薪水。比较薪水并显示相应结果。

## 6.5 编程示例（第二部分）

```cpp
/*PROG 6.17 DEMO OF ARRAY WITHIN CLASS, INPUT AND DISPLAY */
#include <iostream.h>
#include <conio.h>
#define S 5 // condition compilation (MACRO)
class demo_Arr
{
 int arr[S];
 public :
 void input ()
 {
 for(int i = 0; i<S; i++ )
 {
 cout << "\n Enter arr[" << i << "]element :=";
 cin >> arr[i];
 }
 }
 void show( )
 {
 cout << "\nARRAY ELEMENTS ARE \n";
 for(int i = 0; i<S; i++ )
 cout << "\n arr[" << i << "] :-" << arr[i] << endl;
 }
};
 void main( )
 {
 demo_Arr obj;
 clrscr ( );
 obj.input ( );
 obj.show ( );
 getch ( );
 }
```

### 输出：
请输入 arr[0] 元素 := 10
请输入 arr[1] 元素 := 11
请输入 arr[2] 元素 := 12
请输入 arr[3] 元素 := 13
请输入 arr[4] 元素 := 14

数组元素为
arr[0] :- 10
arr[1] :- 11
arr[2] :- 12
arr[3] :- 13
arr[4] :- 14

### 说明：
从上面的程序可以看出，在类中使用数组很简单。我们将大小为 S 的数组声明为类 demo_Arr 的私有数据成员。通过 'input' 我们从用户处获取元素并存储到数组 'arr' 中。借助 'show' 函数我们显示数组值。动态数组的初始化和构造将在下一章通过构造函数展示。

```cpp
/*PROG 6.18 SORTING OF ARRAY ELEMENTS */
#include <iostream.h>
#include <conio.h>
#define S 5
class demoArr
{
int arr[S];
public :
void input( )
{
for(int i=0;i<S;i++ )
{
cout << "\nEnter arr[" << i << "]element := ";
cin >> arr[i];
}
}
void show( )
{
cout << "\nARRAY ELEMENTS ARE GIVEN HERE \n";
for(int i=0;i<S;i++ )
{
cout << "arr[" << i << "] = " << arr[i] << endl;
}
void sort()
{
int i,j,t;
for(i=0; i<S; i++ )
for(j=i+1; j<S; j++ )
if(arr[i] > arr[j])
{
t=arr[i];
arr[i]=arr[j];
arr[j]=t;
}
show( )
};
void main( )
{
clrscr( );
demoArr obj;
obj.input( );
obj.show( );
cout << "SORTED ARRAY IS SHOWN HERE\n";
obj.sort( );
getch( );
}
```

### 输出：
请输入 arr[0] 元素 := 45
请输入 arr[1] 元素 := 23
请输入 arr[2] 元素 := 90
请输入 arr[3] 元素 := 15
请输入 arr[4] 元素 := 67

此处给出的数组元素
arr[0] := 45
arr[1] := 23
arr[2] := 90
arr[3] := 15
arr[4] := 67

此处显示排序后的数组
此处给出的数组元素
arr[0] :- 15
arr[1] :- 23
arr[2] :- 45
arr[3] :- 67
arr[4] :- 90

### 说明：
排序是指将数组元素按升序或降序排列。在程序中，我们将数组按升序排序。

为了理解程序背后的逻辑，我们取数组的 5 个元素并跟踪逻辑如下：

初始状态

| arr [0] | arr [1] | arr [2] | arr [3] | arr [4] |
|---|---|---|---|---|
| 4 | 0 | 3 | 1 | 2 |

当 i = 0 时，内部循环 j 从 1 到 4，它将 a[0] 与数组的所有其他元素（即 a[1]、a[2]、a[3] 和 a[4]）进行比较。如果任何元素大于 a[0]，则交换这两个元素。例如，a[0] 是 4，a[1] 是 0，如果条件为真，则交换 a[0] 和 a[1]。现在数组变为：

| arr [0] | arr [1] | arr [2] | arr [3] | arr [4] |
|---|---|---|---|---|
| 4 | 0 | 3 | 1 | 2 |

```
if (arr[0] > arr[1])
t = arr[0] = 4
arr[0] = arr[1] = 0
arr [1] = t = 4
```

| arr [0] | arr [1] | arr [2] | arr [3] | arr [4] |
|---|---|---|---|---|
| 0 | 4 | 3 | 1 | 2 |

```
if (arr [1] > arr [2])
t = arr [1] = 4
arr [1] = arr [2] = 3
arr [2] = t = 4
```

| arr [0] | arr [1] | arr [2] | arr [3] | arr [4] |
|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 |

图 6.2 排序实现逻辑。

因此，内部 for 循环结束后，数组将如上图所示，即第二小的数位于数组的第二个位置。因此，当外部循环结束时，数组将按升序排序。

```cpp
/* PROG 6.19 REVERSING ARRAY ELEMENTS */
#include <iostream.h>
#include <conio.h>
#define S 5

class demoArr
{
 int arr[S];

public :
 void input()
 {
 for(int i=0;i<S;i++ )
 {
 cout<<"\n ENTER ARRAY["<<i<<"] element :=";
 cin>>arr[i];
 }
 }

void show()
{
 cout<<"\nARRAY ELEMENTS ARE \n";
 for(int i = 0; i<S; i++ )
 cout<<"\narr["<<i<<"] :"<<arr[i]<<endl;
}

void reverse( )
{
 int i,j;
 for(i=0;i<S;i++ )
 for(j=i+1;j<S;j++ )
 {
 arr[i]=arr[i]+arr[j];
 arr[j]=arr[i]-arr[j];
 arr[i]=arr[i]-arr[j];
 }
}
void main()
{
clrscr();
demoArr obj;
obj.input();
obj.show();
cout << "REVERSE";
obj.reverse();
getch();
}
```

### 输出：
请输入 ARRAY[0] 元素 :- 12
请输入 ARRAY[1] 元素 :- 13
请输入 ARRAY[2] 元素 :- 14
请输入 ARRAY[3] 元素 :- 15
请输入 ARRAY[4] 元素 :- 16

数组元素为
arr[0] :- 12
arr[1] :- 13
arr[2] :- 14
arr[3] :- 15
arr[4] :- 16

反转后的数组元素为
arr[0] :- 16
arr[1] :- 15
arr[2] :- 14
arr[3] :- 13
arr[4] :- 12

### 说明：
在之前的排序程序中，两个数组元素的交换是基于比较进行的。如果删除这个 if 条件，两个元素将基于条件进行交换，当一个内部循环结束时，顶部元素将存储在数组底部。

```cpp
/*PROG 6.20 DEMO OF 2-D WITHIN CLASS */
#include <iostream.h>
#include <conio.h>
#define R 2
#define C 3
class demo_arr
{
int arr[R][C];
public :
void input ()
{
int i,j;
for(i=0;i<R;i++ )
for(j=0;j<C;j++ )
{
cout<<" \n Enter arr["<<i<<"]["<<j<<"]element :-=";
cin>>arr[i][j];
}
}
void show()
{
int i,j;
cout<<" \n Array elements are \n";
for(i=0;i<R;i++ )
{
cout<<" \n "<<i+1<<" <-->";
for(j=0;j<C;j++ )
cout<<arr[i][j]<<" \t";
cout<<endl;
}
}
};
void main()
{
clrscr();
demo_arr obj;
obj.input();
obj.show();
getch();
}
```

### 说明：
我们只是定义了一个大小为 R×C 的二维数组 arr。通过 input 函数我们向数组中输入元素，通过 show 我们显示元素。

```cpp
/*DEMO 6.21 SORTING OF EACH ROW OF 2-D ARRAY WITHIN CLASS */

#include <iostream.h>
#include <conio.h>
#define R 2
#define C 4
class demo_arr
{
 int arr[R][C];

public :
 void input()
 {
 int i,j;
 for(i=0;i<R;i++)
 for(j=0;j<C;j++)
 {
 cout<<"\nENTER arr["<<i<<"]["<<j<<"] ELEMENT :=";
 cin>>arr[i][j];
 }
 }

void sort()
{
 int i, j, k, t;
 for(i=0;i<R;i++)
 {
 for(j=0;j<C;j++)
 for(k=j+1;k<C;k++)
 if(arr[i][j]>arr[i][k])
 {
 t=arr[i][j];
 arr[i][j]=arr[i][k];
 arr[i][k]=t;
 }
 }
 show();
 }

void show()
{
 int i,j;
 cout<<"\nARRAY ELEMENTS ARE \n";
 for(i=0;i<R;i++)
 {
 cout<<"\nROW "<<i+1<<"\n";
 for(j=0;j<C;j++)
 cout<<arr[i][j]<<"\t";
 cout<<endl;
 }
 }
};

void main()
{
 clrscr();

 demo_arr obj;
 obj.input();
 obj.show();
 cout<<"\nSORTED ARRAY ELEMENTS ARE \n";
 obj.sort();
 getch();
}
```

### 输出：
请输入 arr[0][0] 元素 :- 12

请输入 arr[0][1] 元素 :- 45

请输入 arr[0][2] 元素 :- 89

请输入 arr[0][3] 元素 :- 11

请输入 arr[1][0] 元素 := 17
请输入 arr[1][1] 元素 := 19
请输入 arr[1][2] 元素 := 10
请输入 arr[1][3] 元素 := 26
数组元素为
第 1 行 -> 12 45 89 11
第 2 行 -> 17 19 10 26
排序后的数组元素为
数组元素为
第 1 行 -> 11 12 45 89
第 2 行 -> 10 17 19 26

### 说明：
一维数组排序的逻辑之前已介绍。现在，假设将二维数组的每一行视为一维数组进行排序。第二和第三个循环共同执行排序，外部循环对所有行执行此操作。

```cpp
/* PROG 6.22 SUM OF DIAGONAL ELEMENTS OF A SQUARE MATRIX */
#include <iostream.h>
#include <conio.h>
#define R 3
#define C 3
class sqr_mat
{
int arr[R][C];
public :
void input ( );
int diag_sum( );
void display( );
};
void sqr_mat::input( )
```



{
    int i, j;
    for (i = 0; i < R; i++)
        for (j = 0; j < C; j++)
        {
            cout << "\nEnter arr[" << i << "][" << j << "] elements :=";
            cin >> arr[i][j];
        }
}

int sqr_mat::diag_sum()
{
    int i, j, sum = 0;
    for (i = 0; i < R; i++)
    {
        for (j = 0; j < C; j++)
            if (i == j)
                sum += arr[i][j];
    }
    return sum;
}

void sqr_mat::display()
{
    int i, j;
    cout << "\nMatrix is \n";
    for (i = 0; i < R; i++)
    {
        for (j = 0; j < C; j++)
            cout << arr[i][j] << "\t";
        cout << endl;
    }
}

void main()
{
    clrscr();
    sqr_mat obj;
    obj.input();
    obj.display();
    cout << "\nSum of diagonal elements is" << obj.diag_sum() << endl;
    getch();
}

### 输出

Enter arr[0][0] elements := 1
Enter arr[0][1] elements := 2
Enter arr[0][2] elements := 3
Enter arr[1][0] elements := 4
Enter arr[1][1] elements := 5
Enter arr[1][2] elements := 6
Enter arr[2][0] elements := 7
Enter arr[2][1] elements := 8
Enter arr[2][2] elements := 9
Matrix is
1   2   3
4   5   6
7   8   9
Sum of diagonal elements is 15

### 解释
二维数组中，当行数和列数相同时，称为方阵。对角线元素是指行号和列号相等的数组元素，例如 [0,0]、[1,1] 和 [2,2] 等等。要计算对角线元素之和，我们比较 'i' 和 'j'，当它们相同时，将 arr[i][j] 加到 sum 中。这是在函数 diag_sum() 中完成的。

## 程序 6.23 字符串演示，求字符串长度 版本 1

```cpp
#include <iostream.h>
#include <conio.h>
class demo_str
{
    char str[12];
    int len;

public:
    void input()
    {
        cout << "ENTER A STRING :=";
        cin >> str;
    }

    void find_len()
    {
        int i = 0;
        while (str[i++] != 0);
        len = i;
    }

    void show()
    {
        cout << "String :=" << str << endl;
        cout << "Length :=" << len << endl;
    }
};

void main()
{
    demo_str str;
    clrscr();
    str.input();
    str.find_len();
    str.show();
    getch();
}
```

### 输出

ENTER A STRING :=Hari Mohan
String :=Hari
Length := 5

### 解释
字符串本质上是一个以空字符 '\0' 结尾的字符数组。我们有三个函数：input、find_len 和 show。函数 input 从用户处获取输入并将字符串存储在变量 str 中。函数 find_len 通过控制变量 i 查找字符串的长度，直到 str[i] != 0。while 循环体只是一个空语句。循环结束时，'i' 被赋值给 len。通过 show 我们显示 str 和 len。从输出中可以得出结论：cin 在遇到第一个空白字符时停止，"hari" 及其后的空格（在停止处）被赋值给 str。

![](img/c847567204fa5bd1eb37c1263c328704_252_0.png)

### 图 6.3. cin 语句的逻辑实现。

要扫描整个字符串，请参见下一个程序。

## 程序 6.24 字符串演示，求字符串长度 版本 2

```cpp
#include <iostream.h>
#include <conio.h>

class demostr
{
    char str[12];
    int len;

public:
    void input()
    {
        cout << "Enter a string \n";
        cin.getline(str, 12);
    }

    void find_len()
    {
        int i = 0;
        while (str[i] != 0)
            i++;
        len = i;
    }

    void show()
    {
        cout << "String :=" << str << endl;
        cout << "Length :=" << len << endl;
    }
};

void main()
{
    demostr str;
    clrscr();
    str.input();
    str.find_len();
    str.show();
    getch();
}
```

### 输出

Enter a string
Hari Mohan
String := Hari Mohan
Length := 11

### 解释
函数 getline 会扫描整一行，直到按下回车键或最先扫描了最多 19 个字符。该函数甚至会扫描空白字符，如空格、制表符等。这次扫描了整个字符串，输出结果符合我们的预期。

## 程序 6.25 更改字符串字符的大小写

```cpp
#include <iostream.h>
#include <conio.h>
#include <ctype.h>
class demo_str_case
{
    char str[12];

public:
    void input();
    void change_case();
};

void demo_str_case::input()
{
    int i = 0;
    cout << "ENTER A STRING \n";
    char ch;
    ch = cin.get();
    while (i < 12)
    {
        str[i] = ch;
        if (ch == '\n' || i == 11)
        {
            str[i] = '\0';
            break;
        }
        ch = cin.get();
        i++;
    }
}

void demo_str_case::change_case()
{
    int i = 0;
    char ch;
    while (str[i] != 0)
    {
        if (islower(str[i]))
        {
            ch = str[i] - 32;
            cout.put(ch);
        }
        else if (isupper(str[i]))
        {
            ch = str[i] + 32;
            cout.put(ch);
        }
        else
            cout.put(str[i]);
        i++;
    }
}

void main()
{
    demo_str_case str;
    clrscr();
    str.input();
    cout << " STRING IN CHANGE CASE" << endl;
    str.change_case();
    getch();
}
```

### 输出

ENTER A STRING
Hari Mohan
STRING IN CHANGE CASE
hARI mOHAN

### 解释
在 input 函数中，我们借助 cin.get() 函数逐个字符获取输入，该函数每次从键盘接受一个字符。由于我们的字符数组 str 的最大大小为 12，因此我们使用一个控制变量 'i' 运行 while 循环，当 i 变为 19 时退出循环。但在此之前，我们向 str[i] 赋空字符以表示字符串结束。在 change_case 函数中，我们使用宏 islower 检查字符串 str 中的每个字符是否为小写，使用宏 isupper 检查是否为大写（得益于 ctype.h）。如果字符是小写，则从字符中减去 32；如果字符是大写，则向字符加上 32。如果字符不是字母，则按原样显示。

## 程序 6.26 反转字符串

```cpp
#include <iostream.h>
#include <string.h>
#include <conio.h>

class string
{
    char str[20];
    int len;

public:
    void input()
    {
        cout << "Enter a string \n";
        cin.getline(str, 20);
        len = strlen(str);
    }

    char* reverse()
    {
        int i, j;
        char* rev = new char[len + 1]; // Dynamic memory allocation
        for (i = len - 1, j = 0; i >= 0; --i, ++j)
        {
            rev[j] = str[i];
        }
        rev[j] = '\0';
        return rev;
    }
};

void main()
{
    string obj;
    clrscr();
    obj.input();
    cout << "Reverse string is\n";
    cout << obj.reverse() << endl;
    getch();
}
```

### 输出

Enter a string
NMIMN
Reverse string is
SMIMN

### 解释
反转字符串的逻辑非常简单。我们从末尾取出最后一个字符，将其放置在新反转字符串的起始位置。然后递减原字符串的计数器并递增反转字符串的计数器（即本例中的 j++ 和 i--）。由于我们是逐字符反转字符串，因此在复制完成时需要添加空字符。请注意，反转字符串的空间是根据原字符串的长度动态分配的。

## 程序 6.27 检查字符串是否为回文

```cpp
#include <iostream.h>
#include <string.h>
#include <conio.h>
class string
{
    char str[20];
    int len;

public:
    void input()
    {
        cout << "Enter a string \n";
        cin.getline(str, 20);
        len = strlen(str);
    }

    char* reverse()
    {
        int i, j;
        char* rev = new char[len + 1];
        for (i = len - 1, j = 0; i >= 0; --i, ++j)
            rev[j] = str[i];
        rev[j] = '\0';
        return rev;
    }

    void checkpal()
    {
        if (strcmp(reverse(), str) == 0)
            cout << "String is palindrome\n";
        else
            cout << "String is not palindrome\n";
    }
};

void main()
{
    string obj;
    clrscr();
    obj.input();
    cout << "\nReverse string is \n";
    cout << obj.reverse() << endl;
    obj.checkpal();
    getch();
}
```

### 输出

（第一次运行）

Enter a string
HARI
Reverse string is
IRAH
String is not palindrome

（第二次运行）

Enter a string
MADAM
Reverse string is
MADAM
String is palindrome

### 解释
如果字符串反转后保持不变，则称为*回文*，*即* peep、sos 等等。我们只是反转了字符串，并使用 `strcmp` 函数检查原字符串和反转字符串是否相同。请注意，`reverse` 函数在 `checkpal` 函数中被调用。函数 `strcmp` 比较两个字符串，如果两者相等，则 `返回 0`。

## 程序 6.28 字符串数组演示

```cpp
#include <iostream.h>
#include <string.h>
#include <conio.h>
#define S 5
class string
{
    char str[S][15];

public:
    void input()
    {
        for (int i = 0; i < S; i++)
        {
            cout << "Enter a string \n";
            cin.getline(str[i], 15);
        }
    }

    void show()
    {
        for (int i = 0; i < S; i++)
            cout << str[i] << endl;
    }
};

void main()
{
}
```



```
string obj;
getch();
obj.input();
cout << "String are \n";
obj.show();
getch();
}
OUTPUT :
Enter a string
hari
Enter a string
vijay
Enter a string
mohan
Enter a string
ranjana
Enter a string
anjana
Strings are
hari
vijay
mohan
ranjana
anjana
```

说明：char str[5][15] 表示一个包含 5 个字符串的数组，每个字符串最多可容纳 14 个字符。我们使用 for 循环为每个字符串（str[0]、str[1]、……str[4]）获取输入，并使用函数 show() 显示相同内容。

### 6.6 传递和返回对象

与向基本类型（如 int、char、double、float、char* 等）的函数传递和返回参数类似，我们可以将类的对象传递给函数，甚至从函数返回对象。要传递对象，只需在函数声明中写出将要传递其对象的基本类名即可。同样，要返回对象，需要将类名作为返回类型。例如，对于一个接受 demo 类类型对象并返回 demo 类对象的函数 show，我们声明如下：

```
demo show(demo);
```

### PROG 6.29 向函数传递对象演示 版本 1

```
#include <iostream.h>
#include <conio.h>
class demo
{
int num;
public :
void input(int x)
{
num=x;
}
void copy(demo);
void show( )
{
cout << "num = " << num << endl;
}
};
void demo :: copy (demo d)
{
num=d.num;
}
void main ( )
{
demo d1,d2;
clrscr( );
d1.input(20);
d2.copy(d1);
cout << "Object d1\n" << endl;
d1.show( );
cout << "Object d2\n";
d2.show( );
getch( );
}
```

输出：
Object d1
num = 20
Object d2
num = 20

说明：声明 void copy(demo); 告诉编译器，copy 是一个接受 demo 类类型对象且不返回任何内容的函数。该函数定义在类外部，但也可以定义在类内部。在 main 中，d 调用函数 copy 并将对象 d2 作为参数传递。该对象 d2 通过值传递机制传递，并复制到函数 copy 内部的形参 d 中。将一个对象复制到另一个对象涉及复制所有数据成员。在此，函数 copy 中的 d.num 表示 main 中对象 d1 的 num，而单独的 num 表示调用该函数的对象（此处为 d2）的 num。因此，d1 的 num 被赋值给 d2 的 num。最后，通过调用 show 显示两者的 num。

### PROG 6.30 作为参数传递对象演示 版本 2

```
#include <iostream.h>
#include <conio.h>
#include <string.h>

class employee
{
float sal;
char name[10];

public :

void input(float s, char n[ ])
{
sal=s;
strcpy(name,n);
}

void comp_sal(employee temp);
};

void employee :: comp_sal(employee temp) // object as argument
{
if(temp.sal>sal)
cout<<temp.name<<"'s salary is higher "
<<" than "<<name<<"'s salary"<<endl;
else
cout<<name<<"'s salary is higher "
<<" than "<<temp.name<<"'s salary\n";
}

void main( )
{
employee e1, e2;

e1.input(10000.275,"Hari");
e2.input(11000.0,"Ravi");
e1.comp_sal(e2);

getch( );
}
```

输出：
Ravi's salary is higher than Hari's salary

说明：声明 void comp_sal(employee temp); 告诉编译器，comp_sal 是一个接受 employee 类类型对象且不返回任何内容的函数。该函数比较两名员工的薪水。在 main 中，对象 e1 调用函数 comp_sal 并将对象 e2 作为参数传递。对象 e2 以值传递方式传递，e2 的所有数据成员都复制到对象 temp 中。在函数内部比较薪水并显示结果。

### PROG 6.31 作为参数传递对象演示 版本 3

```
#include <iostream.h>
#include <string.h>
#include <conio.h>
class time
{
int hours;
int minutes;
int secs;
public :
void input_time(int hh, int mm, int ss)
{
hours=hh;
minutes = mm;
secs = ss;
}
void comp_time(time);
};

void time :: comp_time(time temp)
{
    long int t1, t2;
    t1=hours*60+minutes*60+secs;
    /* calling by object of the class */
    t2=temp.hours*60*60+temp.minutes*60+temp.secs;
    if(t1>t2)
    {
        cout << "FIRST TIME DURATION (IN SECOND) " << t1 << "\n IS GREATER THAN SECOND (IN SECONDS) " << t2 << endl;
    }
    else
        cout << "SECOND TIME DURATION (IN SECOND) " << t2 << "\n IS GREATER THAN FIRST (IN SECONDS) " << t1 << endl;
    }

void main( )
{
    clrscr( );
    time time1, time2;
    time1.input_time(5,34,45);
    time2.input_time(4,78,50);
    time1.comp_time(time2); //object of class as
                            // argument here

    getch( );
}
```

输出：
FIRST TIME DURATION (IN SECOND)20085
IS GREATER THAN SECOND (IN SECONDS)19130

说明：类 time 拥有 3 个数据成员：hours、minutes 和 secs，分别存储小时、分钟和秒。在 main 中，我们为类 time 创建两个对象 time1 和 time2，并通过为两个对象调用函数 input_time 为 hours、minutes 和 secs 赋予输入值。函数 comp_time 通过将时间转换为秒并存储在临时变量 t1 和 t2 中来比较两个时间段，然后比较 t1 和 t2 并相应地显示结果。

### PROG 6.32 返回对象 版本 1

```
#include <iostream.h>
#include <conio.h>
class demo
{
 int num;
public :
void input(int x)
{
 num = x;
}
demo copy();
void show()
{
 cout << "num=" << num << endl;
}
};
demo demo :: copy()
{
 demo temp;
 temp.num = num;
 return temp;
}
void main()
{
 clrscr();
 demo d1, d2;
d1.input(20);
d2=d1.copy();
cout << "Object d1\n";
d1.show();
cout << "Object d2\n";
d2.show();
getch();
}
```

输出：
Object d1
num= 20
Object d2
num= 20

说明：声明 demo copy() 告诉编译器，函数 copy 不接受任何参数并返回 demo 类型的对象。请注意函数在类外部的定义方式：

```
demo demo :: copy()
{
    demo temp;
    temp.num = num;
    return temp;
}
```

在语句 demo demo :: copy() 中，第一个 demo 是返回类型，而 demo :: copy 指定 copy 是 demo 类的一个函数。在函数内部，我们创建一个临时对象 temp。在这个对象 temp 的 num 数据成员中，我们赋予调用函数 copy 的对象（在 main 中为 d2=d1.copy()，即 d1）的 num。当函数 copy 返回对象 temp 时，它被赋值给 d2，即 d2=temp，这将 temp 的 num 复制到 d2 的 num 中。

### PROG 6.33 作为参数传递对象并返回对象演示

```
#include <iostream.h>
#include <string.h>
#include <conio.h>
class time
{
    int hours;
    int minutes;
    int secs;

public :

void input_time(int hh,int mm, int ss)
{
    hours=hh;
    minutes=mm;
    secs=ss;
}

time sum_time(time,time);

void show_time(char*s)
{
    cout << s << endl;
    cout << "Hours := " << hours << "\t" << "Minutes := " << minutes
    << "\t" << "Seconds := " << secs << endl;
}
};

time time :: sum_time(time A, time B)
{
    int h,m,s;
    time temp;
    s = A.secs + B.secs;
    m = A.minutes + B.minutes + s/60;
    h = A.hours + B.hours + m/60;
    temp.secs = s%60;
    temp.minutes = m%60;
    temp.hours = h;
    return temp;
}

void main( )
{
    clrscr( );
    time time1, time2, time3;
    time1.input_time(3,35,45);
    time2.input_time(4,56,45);
    time3 = time3.sum_time(time1, time2);

    time1.show_time("\nTime 1\n");
    time2.show_time("\nTime 2\n");

    time3.show_time("\nSUM OF TWO DURATION IS\n");

    getch();
}
```

输出：
Time 1

Hours :- 3   Minutes :- 35   Seconds :- 45

Time 2

Hours :- 4   Minutes :- 56   Seconds :- 45

SUM OF TWO DURATION IS

Hours :- 8   Minutes :- 32   Seconds :- 30

说明：在该程序中，我们计算两个时间段的和。函数声明 time sum_time(time, time); 告诉编译器，sum_time 是一个接受两个 time 类类型参数（对象）的函数。在 main 中，我们通过调用函数 input_time 初始化两个对象 time1 和 time2 的数据成员 hours、minutes 和 secs。在语句

```
time3 = time3.sum_time(time1, time2);
```

中，time3 调用函数 sum_time 并将 time1 和 time2 作为参数传递。在函数 sum_time 内部，我们首先计算秒、分钟和小时的变量 s、m 和 h，并从中将值实际赋给 temp 对象的数据成员。最后，该 temp 对象被返回并在 main 中赋值给 time3。

### 6.7 对象数组

与任何基本数据类型的数组类似，我们可以创建任何类的对象数组。当我们需要处理多名员工的薪水、个人账户、学生记录等情况时，这非常有用。在所有这些情况下，对象数组使我们的工作更加轻松，并加快处理速度。对于一个包含两个 int 类型数据成员 dx 和 dy 的类（例如 demo），对象数组的创建方式如下：



demo arr[5];

这将创建一个大小为 5 的对象数组。第一个对象由 arr[0] 引用，第二个由 arr[1] 引用，依此类推。对象 arr[0] 的数据成员可以通过 arr[0].dx 和 arr[0].dy 访问。由于类中仅有两个 int 类型的数据成员 dx 和 dy，因此该 demo 类中任何对象的大小均为 8 字节。所以，数组的大小为 8*5=40。每个对象在内存中将以 8 字节的间隔放置，如下所示：

| dx | dy | dx | dy | dx | dy | dx | dy | dx | dy |
|---|---|---|---|---|---|---|---|---|---|
| arr[0] | | arr[1] | | arr[2] | | arr[3] | | arr[4] | |

图 6.4. 对象数组的实现。

```
/*PROG 6.34 DEMO OF ARRAY OF OBJECTS */

#include <iostream.h>
#include <conio.h>
#define S 5

class Point
{
 int px;
 int py;
 public :
 void input(int x,int y)
 {
 px=x;
 py=y;
 }
 void show( )
 {
 cout <<"<"<< px <<"," <<py <<">"<<endl;
 }
};

void main( )
{
 Point parr[5];
 int i;
 clrscr( );
 for(i=0;i<=S;i++ )
 parr[i].input(234+i*i,254+i*i*3);
 cout <<" Points are\n";
 for(i=0;i<=S;i++ )
 parr[i].show( );
}
```

getch(); }

### 输出：

Points are
(234,254)
(236,257)
(238,260)
(240,263)
(242,266)

说明：类 Point 存储点的 x 和 y 坐标。在 main 中，我们创建了一个大小为 5 的 Point 类类型的数组 parr。这类似于创建 5 个名称不同的对象。数组 parr 是 Point 类类型的对象数组。parr[0] 表示第一个对象，parr[1] 表示第二个对象，依此类推。在 main 中，我们使用 for 循环为所有对象调用 input 函数，并向函数传递任意点。每个对象将拥有不同的点，因为每个对象的数据成员都是唯一的。随后，我们使用 show 和 for 循环显示每个对象的点。

```
/* PROG 6.35 DISPLAYING EMP NAME AND SALARY USING ARRAY OF OBJECT */

#include <iostream.h>
#include <conio.h>
#define S 4

class Emp
{
    char ename[15];
    float sal;

public :
    void input() ;
    void show() ;
};

void Emp :: input()
{
    cout << "Enter the employee name\n";
    cin.getline(ename,15);
    cout << "Enter salary\n";
    cin >> sal;
    cin.ignore() ;
}

void Emp :: show()
{
cout << ename << "\t" << sal << endl;
}
void main()
{
Emp earr[5];
int i;
clrscr();
for(i=0;i<5;i++)
earr[i].input();
cout << "\nEmployee Details\n";
cout << "\n NAME \t SALARY\n";
for(i=0;i<5;i++)
earr[i].show();
getch();
}
```

### 输出：

Enter the employee name
hari
Enter salary
26000
Enter the employee name
Deshmukh
Enter salary
20000
Enter the employee name
Vivek
Enter salary
21000
Enter the employee name
Malvika
Enter salary
25000
Employee Details

| 姓名 | 薪水 |
| --- | --- |
| 哈里 | 26000 |
| 德什穆赫 | 20000 |
| 维韦克 | 21000 |
| 马利卡 | 25000 |

说明：类 Emp 存储员工信息。它仅有两个数据成员 ename 和 sal。通过 input 函数，我们直接将员工姓名和薪水输入到数据成员 ename 和 sal 中。cin.ignore() 的作用是刷新输入缓冲区。这相当于 C 中的 fflush(stdin)。在 main 中，我们创建一个名为 earr 的 Emp 对象数组，大小为 5。通过 for 循环和 input 函数，我们为数组 earr 的所有 4 个对象元素输入数据，随后使用 for 和 show 显示它们。

```
/* PROG 6.36 STUDENTS MERIT LIST */
#include <iostream.h>
#include <conio.h>
#define S 4
class student
{
char sname[15];
int m1, m2, m3;
float per;
public :
void input( );
void show( );
float getper( );
};
void student :: input( )
{
cout << "ENTER THE NAME OF STUDENT" << endl;
cin.getline(sname,15);
cout << "ENTER THE MARKS IN THREE SUBJECTS" << endl;
cin >> m1 >> m2 >> m3;
per = (m1 + m2 + m3)/3.0;
cin.ignore( );
}
void student :: show( )
{
cout << sname << " " << per << endl;
}
float student :: getper( )
{
return per;
}

void main( )
{
student sarr[S],temp;
int i,j;
clrscr( );
for(i=0;i<S;i++ )
sarr[i].input( );
for(i=0;i<S;i++ )
for(j=i+1;j<S;j++ )
if(sarr[i].getper( ) < sarr[j].getper( ))
{
temp=sarr[i];
sarr[i]=sarr[j];
sarr[j]=temp;
}
cout << "STUDENT MERIT LIST\n";
cout << "\nNAME \t Per(%)\n";
for(i=0;i<S;i++ )
{
sarr[i].show( );
getch( );
}
}
```

### 输出：

ENTER THE NAME OF STUDENT
Kashap
ENTER THE MARKS IN THREE SUBJECTS
70
78
90
ENTER THE NAME OF STUDENT
Maskara
ENTER THE MARKS IN THREE SUBJECTS
80
67
78
ENTER THE NAME OF STUDENT
Vishnukant
ENTER THE MARKS IN THREE SUBJECTS
70
80
76
ENTER THE NAME OF STUDENT
Manish
ENTER THE MARKS IN THREE SUBJECTS
64
79
90
STUDENT MERIT LIST
Kashap       79.333336
Maskara      77.666664
Vishnukant   75.333336
Manish       75

说明：类 student 有 5 个数据成员：sname、m1、m2、m3 和 per。用于存储三门课程成绩的是 m1、m2、m3。用于存储百分比的是 per，用于存储姓名的是 sname。我们假设所有成绩均为 100 分制。（虽然未通过 if 进行任何检查）。在 input 函数中，输入成绩后计算百分比并将其存储在 per 中。在 main 中，我们根据百分比进行排序，因为我们正在生成学生的优等生名单。由于 per 是私有成员，我们创建了一个公有成员函数 getper 来返回 per。在 main 中，排序是基于该函数 getper 进行的。请注意，排序时交换的是整个对象。为此，我们使用了一个临时对象 temp。随后，我们使用 show 和 for 循环显示优等生名单。

### 6.8 友元函数

友元函数是 C++ 中一个全新的概念。顾名思义，它将是某个类的友元。我们可以将一个函数声明为类的友元，并允许该友元函数访问该类的私有和公有数据成员。当两个或多个类希望共享一个公共函数时，友元函数主要用于此。下面我们介绍关于友元函数的若干要点。

- 1. 首先，friend 是关键字。友元函数通过在函数声明中放置关键字 friend 来创建，而不是在函数定义中。例外情况是如果你在同一位置声明并定义。
- 2. 友元函数是声明它的类的友元。
- 3. 友元函数不是类的成员函数，不能使用点运算符从类的任何对象调用。
- 4. 友元函数可以完全访问其为友元的类的公有、私有和受保护数据成员。
- 5. **友元**函数的参数通常是其为**友元**的类的对象。
- 6. 一个**友元**函数不是类的成员函数，因此作为普通函数调用。
- 7. 一个**友元**函数可以是多个类的**友元**。
- 8. 一个类的函数可以是另一个类的**友元**。
- 9. 我们可以将整个类作为另一个类的**友元**。
- 10. 我们通常将**友元**函数与多个类一起使用，但也可以与单个类一起使用。
- 11. 一个**友元**函数可以在**公有**或**私有**可见性模式下声明，而不会影响其含义。
- 12. 一个类可以有任意数量的**友元**函数。

创建**友元**函数作为**友元**类的一般语法是：

```
class demo
{
data members :
public :
members functions;
// friend function declaration
friend data_type function_name (parameters);
};
data_type function_name (parameters)
//definition
{
function definition;
}
```

现在，让我们看一些使用 friend 关键字的程序。

```
/*PROG 6.37 DEMO OF FRIEND FUNCTION WITH SINGLE CLASS VER 1*/
#include <iostream.h>
#include <conio.h>
class demo
{
int fx;
public :
void input(int x)
{
fx=x;
}
friend int findsqr(demo);
};
int findsqr(demo d)
{
return d.fx * d.fx;
}
void main( )
{
demo F;
clrscr ( );
F.input(30);
cout << "Square is=" << findsqr(F);
getch( );
}
```

### 输出：

Square is=900

说明：类内的声明 `friend int findsqr (demo);` 告诉编译器，函数 findsqr 是类 demo 的友元。这是通过 friend 关键字完成的。由于函数 findsqr 是类 demo 的友元，它可以接受类 demo 的对象，并使用点运算符访问类 demo 的公有和私有成员。注意：该函数在类外定义，未使用作用域解析运算符 (::)，因为其定义不属于基类，而是 demo 类的友元。在函数定义中，不存在 friend 关键字。注意在 main 中，值 30 被赋给对象 F 的数据成员 fx。随后，函数 findsqr 被调用，未与对象 F 使用点运算符，而是通过按值传递机制将对象 F 传递给函数 findsqr。对象 F 被复制到 d，函数 findsqr 计算 fx 的平方并返回到 main。

```
/*PROG 6.38 DEMO OF FRIEND FUNCTION WITH SINGLE CLASS VER 2*/
#include <iostream.h>
#include <conio.h>
#include <string.h>
class demo
{
char st[15];
public :
void input(char s[])
{
strcpy(st,s);
}





friend char* toupper(demo d)
{
    static char temp[15];
    strcpy(temp,strupr(d.str));
    return temp;
};

void main()
{
    demo F;
    clrscr();
    F.input("hari mohan");
    cout<<" String in upper case \n";
    cout<<toupper(F);
    getch();
}
输出：
String in upper case
HARI MOHAN

### 解释
这是使用单个类的友元函数的另一个示例。请注意，该函数在类本身中声明和定义。之所以可以这样做，是因为函数 toupper 仅是 demo 类的友元。在友元中，我们使用大小为 15 的静态 char 数组。我们使用内置字符串函数 strupr 将原始字符串（数据成员）str 转换为大写，并将其复制到 temp。由于无法返回局部变量的地址（局部变量在控制流离开块时会销毁），我们将数组 temp 声明为静态。

上述两个程序本可以通过将函数直接编写为类的一部分来使用友元函数来编写。友元的真正用途在我们有多个类并且希望友元函数同时是两个类（在两个类的情况下）的友元时显而易见，这样两个类的数据成员都可以被访问，并且处理可以在友元函数中完成。

/*PROG 6.39 FINDING MAXIMUM OF TWO DATA OF TWO DIFFERENT CLASS WITH FRIEND FUNCTION*/
#include <iostream.h>
#include <conio.h>
class second;
class first
{
    int fx;
public :
void input(int x)
{
fx=x;
}
friend void findmax(first,second);
};
class second
{
int sx;
public :
void inputs(int x)
{
sx = x;
}
friend void findmax(first,second);
};
void findmax(first A, second B)
{
if(A.fx>B.sx)
cout<<A.fx<< "of class first is greater than " <<B.sx<< "of
class second\n";
else
cout<<B.sx<< "of class second is greater than" <<A.fx<< "of
class first\n";
}
void main()
{
first F;
second S;
clrscr();
F.input(40);
S.inputs(70);
findmax(F,S);
getch();
}
### 输出
70of class second is greater than40of class first

### 解释
这是友元真正发挥作用的实际示例。程序开头的语句 class second 是前置声明，因为我们在友元函数声明中使用了类 second，而此时类 second 尚未创建。请注意，友元函数在两个类中都有声明，这告诉编译器它是类 first 和 second 的友元。它接受一个类 first 的对象作为参数，第二个参数是类 second 类型的对象。函数定义在类之外。在 main 中，我们调用函数 findmax 并传递两个对象 A 和 B，分别是 first 和 second。

/* PROG 6.40 SWAPPING OF TWO CLASS DATA USING FRIEND FUNCTION */
#include <iostream.h>
#include <conio.h>

class second; // global declaration of class
class first
{
 int fx;
public :
 void input(int x)
 {
 fx=x;
 }
 void showf( )
 {
 cout<<"fx :"<<fx<<endl;
 }
 friend void swap(first &, second &); //declaration of
 //friend function
};

class second
{
 int sx;
public :
 void input(int x)
 {
 sx=x;
 }
 void shows()
 {
 cout<<"sx :"<<sx<<endl;
 }
 friend void swap(first &, second &); //declaration of
 //friend function
};

void swap(first &A, second &B) //definition of friend of
//friend function
{
int t;
t = A.fx;
A.fx = B.sx;
B.sx = t;
}
void main()
{
first F;
second S;
clrscr();
F.input(20);
S.inputs(40);
cout << "Before swapping \n";
F.showf();
S.shows();
swap(F,S);
cout << "AFTER SWAPPING \n";
F.showf();
S.shows();
getch();
}
### 输出
```
Before swapping
fx := 20
sx = 40
AFTER SWAPPING
fx := 40
sx = 20
```

### 解释
在本程序中，我们使用友元函数交换两个类 first 和 second 的数据成员。该函数是两个类的友元，接受第一个参数为类 first 类型、第二个参数为类 second 类型，且均按引用传递。如果不按引用传递参数，则交换将在类 first 和类 second 的局部变量上进行，因此更改不会反映回 main 中的对象 F 和 S。

/* PROG 6.41 FUNCTION OF ONE CLASS FRIEND OF ANOTHER CLASS */
#include <iostream.h>
#include <conio.h>

class second;
class first
{
    int num;
public :
    void input_first( )
    {
        num = 20;
    }
    void show(second);
};

class second
{
    int num;
public :
    void input_second(int x)
    {
        num = -x;
    }
    friend void first::show(second);
};

void first::show(second s)
{
    cout << "\nNUM OF CLASS FIRST := " << num << endl;
    s.input_second(num*num);
    cout<< "NUM OF CLASS SECOND :="<<s.num<<endl;
}

void main ( )
{
    first f;
    clrscr ( );
    f.input_first ( );
    second s;
    f.show(s);
    getch ( );
}
### 输出
NUM OF CLASS FIRST :- 20
NUM OF CLASS SECOND :- 400

### 解释
在本程序中，我们希望在类 first 中创建一个将成为类 second 友元的函数。由于该函数将是类的友元，我们可以在 first 类的函数中使用类 second 的对象。在类 first 中，我们希望函数 show 成为类 second 的友元。由于函数 show 接受一个类 second 的参数，我们必须在定义类 first 之前对类 second 进行前置声明。
行
class second; 起到同样的作用
请注意在类 second 中声明此函数 show。

```
friend void first::show (second);
```

这告诉编译器，类 first 的一个函数 show（由于 first::show）不返回任何内容（void）并且按值接受一个类 second 类型的参数，是 second 类的友元。
由于函数 show 是类 second 的友元，second 类的私有成员函数只能通过对象使用点运算符在 show 函数中使用。但由于函数 show 属于类 first，类 first 的私有数据成员可以直接使用。在 main 函数中，使用类 first 的对象调用该函数并传递一个类 second 的对象。在函数中，num* num（num 是类 first 的）通过调用函数 input_second 赋值给类 second 对象的 num。

/*PROG 6.42 WHOLE CLASS AS A FRIEND OF ANOTHER CLASS VER 1*/
#include <iostream.h>
#include <conio.h>
class second;
class first
{
public :
void silly()
{
cout<<"IN SILLY OF FIRST CLASS "<<endl;
}
friend class second;
};
class second
{
public :
void show(first s)
{
s.silly();
}
};
void main()
{
clrscr();
second s;
first f;
s.show(f);
getch();
}
### 输出
IN SILLY OF FIRST CLASS

### 解释
行 friend class second; 写在类 first 中，告诉编译器类 second 是类 first 的友元，这意味着类 second 的所有函数都可以传递类 first 类型的对象，并使用点运算符使用类 first 的数据成员和函数。在类 second 的 show 函数中，我们传递一个类 first 的对象并调用 first 类的函数 silly。

/* PROG 6.43 WHOLE CLASS AS A FRIEND OF ANOTHER CLASS VER 2 */
#include <iostream.h>
#include <conio.h>
class second;
class first
{
public :
    void fun()
    {
        cout<<"IN FUN OF FIRST"<<endl;
    }
    friend class second;
};

class second
{
    first fri; // OBJECT OF CLASS FIRST
public :
    void show_of_second()
    {
        fri.fun();
    }
};

void main()
{
    clrscr();
    second s;
    s.show_of_second();
    getch();
}
### 输出
IN FUN OF FIRST

### 解释
在这里，我们将类 first 的对象作为类 second 的成员创建。请注意，在 main 中无需创建类 first 的对象。当 s.show_of_second 执行时，它通过使用其数据成员 fri（即类 first 的对象）在 show_of_second 内部调用 fun() 函数。

注意：上述程序在不将类 first 设为类 second 友元的情况下也能运行。但如果不设为友元，你就无法在类 second 中访问类 first 的任何私有数据。

/* PROG 6.44 WHOLE CLASS AS A FRIEND OF ANOTHER CLASS VER 3 */
#include <iostream.h>
#include <conio.h>
class second;
class first
{
    int num;
public :
    void first_fun()
    {
        cout<<"IN FIRST_FUN OF FIRST \n";
        num = 30;
    }
    friend class second;
};
class second
{
public :
    void show1(first & s)
    {
        s.first_fun();
    }
    void show2(first s)
    {
        cout<<"num :="<<s.num<<endl;
    }
};
void main()
{
    second s;
    first f;
    clrscr();
    s.show1(f);
    s.show2(f);
    getch();
}



输出：
在 FIRST_FUN 中的 FIRST
num := 30

说明：在函数 show1 中，我们按引用传递对象 f。因此 show1 函数中的 s 和 main 函数中的 f 是相同的。在函数中我们调用 first_fun 函数，该函数将 num 的值设置为 30。稍后，当我们按值传递对象 f 调用函数 show2 时，会显示相同的 num 值。

#### 6.8.1 友元函数的缺点

- 1. 友元函数不能直接访问类的成员和函数，它们需要有一个类对象，通过点运算符可以调用类的成员。
- 2. 创建友元类和函数违背了封装的概念，并在数据隐藏的方式中创建例外。
- 3. 使用过多的友元函数有时会让你想要重新设计你的程序。
- 4. 从概念上讲，友元函数很混乱，并可能导致意大利面条式代码的情况，因为大量的友元函数模糊了类之间清晰的边界。

### 6.9 静态类成员

静态变量是那些即使在控制权从函数返回后仍然存在的变量。就作为类成员的静态成员而言，它们是属于整个类而不是属于某个对象的成员。我们知道，仅属于类的函数。静态成员可以是函数或静态数据。它们也被称为类变量，因为它们属于整个类。

#### 6.9.1 静态成员函数

让我们先讨论静态函数。关于静态成员函数请注意以下几点：

- 1. 静态函数是在类内部函数定义前放置关键字 static 而成为静态的函数。
- 2. 类的所有静态函数必须在类内部定义。你不能分离静态成员函数的声明和定义。
- 3. 静态函数是每个类只有一个，你可以通过类名调用它们。
- 4. 在静态函数中，只能使用静态数据成员、其他静态变量或其他静态函数。
- 5. 虽然静态成员函数是使用类名和 :: 运算符调用的，但也可以显式地使用类的对象来调用。

```cpp
/*PROG 6.45 DEMO OF STATIC FUNCTION VER 1*/
#include <iostream.h>
#include <conio.h>

class demo
{
public:
    static void show()
    {
        cout << "Demo of static function\n";
    }
};
void main()
{
    clrscr();
    demo::show();
    getch();
}
```

输出：
Demo of static function

说明：如前所述，静态函数是所有对象共用的一个函数，通过类名和 :: 运算符调用。在程序中，我们定义了一个静态函数 show，在 main 中使用类名 demo::show() 调用它。

```cpp
/*PROG 6.46 DEMO OF STATIC FUNCTION VER 2*/
#include <iostream.h>
#include <conio.h>
class demo
{
public:
    static void show()
    {
        cout << "Demo of static function \n";
    }
};
void main()
{
    clrscr();
    demo d1;
    demo::show();
    d1.show();
    getch();
}
```

输出：
Demo of static function
Demo of static function

说明：前面提到过，静态函数是类的一部分而不是每个对象的一部分。但是，静态函数也可以使用对象来调用。该程序演示了这一事实。

```cpp
/*PROG 6.47 DEMO OF STATIC FUNCTION VER 3*/

#include <iostream.h>
#include <conio.h>

class demo
{
public:
    static void show()
    {
        cout << "Demo of static function \n";
    }
    void disp()
    {
        show();
    }
};

void main()
{
    clrscr();
    demo d1;
    d1.show();
    getch();
}
```

输出：
Demo of static function

说明：程序很简单。我们有一个非静态函数，它调用一个静态函数。

```cpp
/* PROG 6.48 DEMO OF STATIC FUNCTION VER 4 */
#include <iostream.h>
#include <conio.h>

class demo
{
public:
    static void show()
    {
        cout << "DEMO OF STATIC FUNCTION" << endl;
        show1();
    }
    void show1()
    {
        cout << "HELLO FROM SHOW FUNCTION" << endl;
    }
};

void main()
{
    demo::show();
    getch();
}
```

输出：
'demo::show' : illegal call of non-static member function

![](img/c847567204fa5bd1eb37c1263c328704_288_0.png)

图 6.5. 编译程序后的错误消息。

说明：在静态函数中只能使用静态函数。show1 函数是非静态的，不能从 show 函数中调用，因此出现错误。

```cpp
/*PROG 6.49 DEMO OF STATIC FUNCTION VER 5*/
#include <iostream.h>
#include <conio.h>
class demo
{
public:
    static void show();
};
static void demo::show()
{
    cout << "HELLO FROM STATIC SHOW \n";
}
void main()
{
    demo::show();
    getch();
}
```

输出：
ERROR: 'show': 'static' should not be used on member function defined at file scope.

![](img/c847567204fa5bd1eb37c1263c328704_289_0.png)

图 6.6 Turbo C++ IDE 上的错误消息。

说明：静态成员函数必须在类内部声明和定义。它们不能在类外部定义，因此出现错误。

#### 6.9.2 静态数据成员

我们知道，每当创建一个对象时，就会为每个对象创建单独的数据成员副本。但在静态数据成员的情况下，只有一个静态数据成员副本可供所有创建的对象共享。关于静态数据成员请注意以下几点：

- 1. 它们是在变量声明前放置 static 关键字而创建的。
- 2. 所有静态变量都在类内部声明，但在类外部初始化，格式为：data_type class_name :: static_variable = value；
- 3. 如果未给出值，它们将初始化为零。
- 4. 只创建一个静态数据成员副本，供所有对象共享。一个对象对静态数据成员所做的更改会影响所有对象。
- 5. 静态变量的生命周期是整个程序。
- 6. 当你需要让整个类共享一个值时，使用它们。

例如，考虑类声明。

```cpp
class demo
{
    static int s;
    int ns;
};
demo d1, d2, d3;
```

假设 s 的值为 1，d1、d2 和 d3 的 ns 值分别为 20、30、40。

![](img/c847567204fa5bd1eb37c1263c328704_290_0.png)

每个类一个，所有对象共用

从图中可以清楚地看出，ns 对每个数据对象是单独的，而 s 对所有对象是共用的。

```cpp
/*PROG 6.50 DEMO OF STATIC VARIABLE*/
#include <iostream.h>
#include <conio.h>

class stat_demo
{
    static int s;
    static float f;
    static char *str;
    static char ch;

public:
    static void show()
    {
        cout << "s=" << s << endl;
        cout << "f=" << f << endl;
        cout << "str=" << str << endl;
        cout << "ch=" << ch << endl;
    }
};

int stat_demo::s = 20;
float stat_demo::f = 234.567;
char* stat_demo::str = "static";
char stat_demo::ch = 'S';

void main()
{
    clrscr();
    stat_demo::show();
    getch();
}
```

**输出：**
s=20
f= 234.567001
str=static
ch=S

说明：在程序中有 4 个静态变量：int 类型的 s，float 类型的 f，char* 类型的 str 和 char 类型的 ch。如前所述，静态变量在类内部声明，但在类外部定义。例如，在程序中我们将静态 int s 初始化为：
int stat_demo::s = 20
其中 int 是静态变量的类型，stat_demo 是类，s 是静态变量的名称，20 是静态变量 s 的初始值。这些值在静态函数 show 中显示。

```cpp
/*PROG 6.51 STATIC AND NON STATIC VARIABLE VER 1*/
#include <iostream.h>
#include <conio.h>

class demo
{
    static int s;
    int ns;
public:
    void input(int x)
    {
        ns = x;
    }
    void show()
    {
        cout << "\ns = " << ns << endl;
        cout << "\ns = " << s << endl;
    }
};
int demo::s = 20;
void main()
{
    demo d1;
    clrscr();
    d1.input(10);
    d1.show();
    getch();
}
```

输出：
ns = 10
s = 20

说明：在程序中有一个静态变量 s 和一个非静态变量 ns。非静态变量 ns 通过值为 10 的 input 函数初始化，静态变量初始化为值 20。在非静态函数 show 中，我们显示这两个值。

```cpp
/*PROG 6.52 STATIC AND NON STATIC VARIABLE VER 2*/
#include <iostream.h>
#include <conio.h>
```





```cpp
class demo
{
static int s;
int ns;
public:
void input(int x)
{
ns = x;
}
static void show()
{
cout << "\ns = " << ns << endl;
cout << "\ns = " << s << endl;
}
};
int demo::s = 20;
void main()
{
clrscr();
demo d1;
d1.input(10);
d1.show();
getch();
}
OUTPUT:
Error: illegal reference to data member 'demo::ns' in a static member function.
```

说明：静态数据成员可以在静态和非静态函数中使用。但在静态函数中只能使用静态成员或其他静态变量。在静态的 show 函数中，我们使用了非静态数据成员 ns，因此编译器会报错。

#### 6.10 常量成员函数

常量成员函数是类的成员函数，通过在函数声明和定义的末尾都放置关键字 const 来声明为常量。const 成员函数的主要特性是，你不能修改数据成员的值，否则可能会出现编译错误。

常量成员函数的一般语法如下，假设此代码位于类内部。

```cpp
return_type func_name() const
{
Body of the function;
}
```

如果在类中声明并在类外部定义，则形式如下：

```cpp
return_type func_name() const; //declaration
return_type class_name::func_name() const
{
function definition;
}
```

下面列举几个示例，帮助你更好地理解相关概念。

```cpp
/*PROG 6.53 DEMO OF CONSTANT MEMBER FUNCTION VER 1*/
#include <iostream.h>
class demo
{
int num;
public:
void input(int x)
{
num = x;
}
void change() const
{
num = num * 10;
}
};
void main()
{
demo d;
d.input(20);
d.change();
}
OUTPUT:
Error: cannot modify a const object
```

说明：change 是一个常量成员函数。对象 d 调用 input 函数后，num 的值为 20。这个 num 的值 20 不能在常量成员函数 change 内部被修改。在函数中我们写了 num=num*10，这会将 100 存入 num，但由于此表达式出现在常量成员函数 change 中，编译器会报错。

```cpp
/*PROG 6.54 DEMO OF CONSTANT MEMBER FUNCTION VER 2*/
#include <iostream.h>
#include <conio.h>
class demo
{
int num;
public:
void input(int x)
{
num = x;
}
void change(int x) const;
void show()
{
cout << " num = " << num << endl;
}
};
void demo::change(int x) const
{
((demo*)this)->num = x;
}
void main()
{
clrscr();
demo d;
d.input(10);
d.show();
d.change(20);
d.show();
getch();
}
OUTPUT:
num = 10
num = 20
```

说明：表达式 ((demo*)this)->num=x; 是在常量成员函数内部修改任何数据成员值的唯一方法。this 指针是内置指针，存储当前对象（此处为对象 d）的地址。在该表达式中，我们将其强制转换为 demo* 类型。虽然这本不应该必要，但去掉这个 demo* 会导致编译器产生错误。

## 练习

### A. 判断正误：

- 1. 指针也可以指向结构体。
- 2. 类的所有元素默认都是公有的。
- 3. 静态函数必须声明为 public，而不是 private 或 protected。
- 4. 友元函数也可以是其他类的友元。
- 5. C++ 结构体和 C++ 类的默认访问说明符相同。
- 6. 对象的大小是其数据成员和类函数的总和。
- 7. 在 C++ 中，结构体就像类一样可以包含函数和数据。
- 8. 结构体会在内存中创建内存空间。
- 9. 静态成员可以通过类的对象访问。
- 10. 类的私有成员只能被其成员函数和友元函数访问。
- 11. C++ 提供 private、protected 可见性修饰符。
- 12. 程序执行时，对象通过相互发送消息进行交互。
- 13. 不能创建实例的数组。
- 14. 可以创建对象的类称为具体类。
- 15. 函数指针不存储函数的地址。
- 16. 计算对象大小时，会考虑函数的大小。
- 17. 结构体的所有元素默认都是私有的。

### B. 回答以下问题：

- 1. 你对按引用返回有什么理解？
- 2. 结构体和类有什么区别？
- 3. 枚举在类中如何使用？
- 4. 类的意义是什么？
- 5. 什么是静态数据成员和静态函数？
- 6. 什么是类变量？
- 7. 什么是友元函数？如何使用？
- 8. 写出友元函数的特点。
- 9. 如何将一个类的成员函数设为另一个类的友元？
- 10. 如何将整个类设为另一个类的友元？
- 11. 如何初始化类的静态数据成员？
- 12. 使用友元函数的缺点是什么？
- 13. 如何向函数传递对象并从函数返回对象？
- 14. 什么是常量成员函数？
- 15. 如何初始化对象数组？

### C. 脑力激荡：

- 1. 编写一个函数，接受两个 Distance（结构体）值作为参数并返回较大的一个。包含主程序，从用户处接受两个 Distance 值，比较它们并显示较大的值。

- 2. 定义一个类 fract，其对象表示有理数（即分数）。在类内部提供整型数据成员 numr 和 denr，分别用于存储分子和分母。提供一个构造函数以及成员函数 eval_fract() 用于计算有理数的值，invert() 用于求有理数的倒数，print() 用于以 numr/denr 形式打印有理数（例如 22/7）。还要提供访问函数 get_numr 和 get_denr，用于返回私有数据成员的值。包含一个成员函数 reduce_fract()，用于将分数 numr/denr 化为最简形式。例如，分数 54/90 存储为对象 3/5。在 main() 模块中调用这些成员函数，使用合适的数据进行测试。

- 3. 假设一个对象有一个通过指针访问的名称。编写一个程序，使用引用变量交换两个对象的名称。

- 4. 编写一个程序，声明私有数据成员和函数。同时声明公有成员函数。使用私有函数读取和显示数据。

- 5. 编写一个程序，声明一个包含两个整数的类。使用成员函数读取值。将对象传递给另一个成员函数。显示它们之间的差值。

- 6. 创建一个类，模仿基本数据类型 int 的部分功能。将类命名为 Int（拼写不要不同）。该类中唯一的数据是一个 int 变量。包含成员函数，用于将 Int 初始化为 0，将其初始化为一个 int 值，显示它（看起来就像一个 int），以及相加两个 Int 值。编写一个程序来练习这个类：创建两个已初始化和一个未初始化的 Int 值，将这两个已初始化的值相加并将结果放入未初始化的值中，然后显示此结果。

- 7. 创建一个类，包含一个数据成员，用于保存从该类创建的每个对象的“序列号”。也就是说，创建的第一个对象编号为 1，第二个编号为 2，依此类推。为此，你需要另一个数据成员来记录迄今已创建的对象数量。（该成员应适用于整个类，而非单个对象。哪个关键字指定这一点？）然后，在创建每个对象时，其构造函数可以检查这个计数成员变量，以确定新对象的适当序列号。添加一个成员函数，允许对象报告其自身的序列号。然后编写一个 main() 程序，创建三个对象并询问每个对象的序列号。它们应该回答“我是对象编号 2”，依此类推。

- 8. 创建一个类 time，包含分别用于小时、分钟和秒的独立 int 成员数据。一个构造函数应将此数据初始化为 0，另一个应将其初始化为固定值。另一个成员函数应以 11:59:59 格式显示它。最后一个成员函数应相加作为参数传递的两个 time 类型对象。主程序应创建两个已初始化的 time 对象（它们应该是 const 吗？）和一个未初始化的对象。然后将这两个已初始化的值相加，将结果留在第三个 time 变量中。最后，显示第三个变量的值。将适当的成员函数设为 const。





## 使用构造函数和析构函数

### 7.1 简介

构造函数是一种特殊的成员函数，其名称与其声明和定义所在的类名称相同。构造函数的目的是初始化类的对象。之所以称为构造函数，是因为它用于构造类的对象。我们先举一个构造函数的小示例，随后说明其各种特性：

```
/*PROG 7.1 DEMO OF CONSTRUCTOR */

#include <iostream.h>
#include <conio.h>

class demo
{
public :
demo()
{
cout << "Hello from constructor \n";
}
};

void main()
{
clrscr ();
demo d;
getch ();
}
```

输出：

Hello from constructor

说明：类名为 demo，以下声明

```
demo()
{
cout << " Hello from constructor \n";
}
```

demo 是该类的构造函数，因为函数名与类名相同。请注意构造函数的以下特性。

- 1. 构造函数始终在 public 部分声明。如果在 private 部分声明，则对象只能在成员函数内部创建，但无实际用途。
- 2. 创建类对象时会自动调用它们。声明 demo d; 会创建对象 d，该对象会自动调用类的构造函数并打印 Hello from constructor。
- 3. 它们没有任何返回类型，甚至没有 void，因此不能返回任何值。
- 4. 构造函数不能被继承，但可以从派生类的构造函数中调用。
- 5. 构造函数用于构造类的对象。
- 6. 不带参数的构造函数称为类的默认构造函数。类 demo 的默认构造函数为 demo::demo( )
- 7. 如同函数接受参数一样接受参数的构造函数称为参数化构造函数。
- 8. 类中声明的构造函数数量没有限制，但它们都必须符合函数重载规则。
- 9. 构造函数可以有默认参数。
- 10. 不能获取构造函数的地址。
- 11. 构造函数不能是虚函数。
- 12. 当需要进行内存分配和释放时，构造函数会隐式调用运算符 new 和 delete。

编写上述程序的另一种方式如下：

```
#include <iostream.h>
class demo
{
public :
demo(); // declaration
};
```

```
demo::demo() // definition
{
cout << "Hello from constructor \n";
}
void main ( )
{
demo d;
}
```

在我们之前见过的所有其他程序中，对象都是使用构造函数创建的，但我们在程序中并未创建构造函数。请记住，每次对象创建都需要构造函数。那么，在我们使用类和对象的整个程序中，是谁在创建对象呢？答案很简单。当你在类中不创建任何构造函数时，编译器会为该类提供默认构造函数。该构造函数称为默认构造函数或空操作构造函数。这个构造函数的唯一目的是为类构造对象。

### 7.2 带参数的构造函数

构造函数与函数类似，但其名称与类名相同，因此如同函数可以接受参数一样，我们可以拥有可以接受参数的构造函数。接受参数的构造函数称为参数化构造函数。同样，根据参数的类型和数量，它们可以被重载。示例如下：

```
/*PROG 7.2 DEMO OF PARAMETERIZED CONSTRUCTOR WITH INTEGER DATA*/
#include <iostream.h>
#include <conio.h>
class demo
{
int a,b;
public :
demo( )
{
a=b=0;
cout << "Zero argument constructor called\n";
show( );
}
demo(int x, int y)
{
a = x;
b = y;
cout << "Two argument constructor called\n";
show();
}
demo(int x)
{
a=b=x;
cout << "One argument constructor called\n";
show();
}
void show()
{
cout << "a=" << a << "b=" << b << endl;
}
void main()
{
clrscr();
demo d1;
demo d2(10,20);
demo d3(30);
getch();
}
```

输出：
Zero argument constructors called
a=0   b=0
Two argument constructor called
a=10  b=20
One argument constructor called
a=30  b=30

说明：在上面的程序中，类中有 3 个构造函数。该类有两个 int 类型的私有数据成员。当语句 demo d1 执行时，它会调用类 demo 的默认构造函数，并将 0 值赋给 a 和 b。当语句 demo d2 (10, 20) 执行时，它会调用接受两个 int 类型参数的构造函数 demo。第一个参数 10 被赋给形式参数 x，第二个参数 20 被赋给形式参数 y。从 x 和 y 分别赋给 a 和 b。当 demo d3 (30) 执行时，它会调用 int 类型的单参数构造函数，并将 30 赋给 x，进而赋给 a 和 b。请注意，show 在所有构造函数内部被调用。

### 7.3 构造函数的隐式和显式调用

构造函数可以隐式调用，也可以显式调用。例如，对于刚才解释的上述程序，对 3 个不同构造函数的所有调用都是隐式的。

```
demo d1;
demo d2 (10, 20);
demo d3 (30);
```

- 在隐式调用中，我们只需写出类名，然后写对象名（默认构造函数的情况）或传递参数，但绝不以任何方式使用构造函数名。

- 在构造函数的显式调用中，我们通过写出其名称并传递参数（如果有）来显式调用构造函数。对于上述隐式构造函数调用，显式调用如下：

```
demo d1 = demo () ;
demo d2 = demo (10,20);
demo d3 = demo (30);
```

请注意，在赋值运算符左侧创建对象，右侧显式调用构造函数。

即使你为对象隐式调用了构造函数，如果你想为数据成员提供值或修改值，也可以显式调用它，例如：demo d1(10);

a 和 b 都将获得值 10。稍后你可以编写 d1 = demo (100, 200);，这将使 a = 100 且 b = 200。

```
/*PROG 7.3 DEMO OF PARAMETERIZED CONSTRUCTOR WITH STRING DATA */
#include <iostream.h>
#include <string.h>
#include <conio.h>
class string
{
char str[20];
public :
string ( );
string ( char s [ ]);
void show ( );
};
string::string ( )
{
strcpy(str,"Hari");
cout << "Default constructor called\n";
}
string::string(char s [])
{
strcpy(str,s);
cout << "One argument constructor called\n";
}
void string::show( )
{
cout << "string is" << str << endl;
}
void main( )
{
clrscr( );
string s1;
s1.show( );
s1 = string("Vijay");
s1.show( );
string s2 = string("Manmohan");
s2.show( );
string s3("Ranjana");
s3.show( );
getch( );
}
```

输出：

Default constructor called
string is Hari
One argument constructor called
string is Vijay
One argument constructor called
string is Manmohan
One argument constructor called
string is Ranjana

说明：

对于 string 类，我们有两个构造函数；一个是默认构造函数，另一个是单参数构造函数。在执行语句 string s1 时，会调用默认构造函数，从而在屏幕上打印。

Default constructor called.

并将值 "Hari" 赋给对象 s1 的 str。当语句 s1= string ("Vijay"); 执行时，会调用单参数构造函数，从而在屏幕上打印。

One argument constructor called 并将值 "Vijay" 赋给对象 s1 的 str。旧值 "Hari" 被移除。
同样的说明适用于语句 string s2 = string ("Manmohan"); 和 string s3 ("Ranjana")；
请注意，在第一部分中，对象 s1 的 str 值为 "Hari"，但在语句 s1 ("Vijay") 之后。

```
/*PROG 7.4 FACTORIAL OF A NUMBER, FACTORIAL OF 6 IS 6*5*4*3*2*1 = 720*/
#include <iostream.h>
#include <conio.h>
class fact
{
int fa;
int num;
public :
fact()
{
fa = 1;
cout << "Enter the number \n";
cin >> num;
}
int find_fact ()
{
int i;
for(i = 1; i <= num; i++)
fa = fa*i;
return fa;
}
void show()
{
cout << "The factorial of" << num << "is" << find_fact() << endl;
}
};
void main ()
{
clrscr ();
}
```



fact obj;
obj.show();
getch();
}

### 输出
输入数字
6
6 的阶乘是 720

### 解释
该程序用于计算一个数的阶乘。当语句 fact obj 执行时，会调用默认构造函数。这会将 fa 设置为 1，并提示用户输入要求计算阶乘的数字。将数字存入数据成员 num 后，构造函数返回并调用 show 函数。在该函数内部，我们调用了 find_fac 函数，它计算数字的阶乘并返回到 show 函数。

```cpp
/*PROG 7.5 SEPARATION OF REAL AND INTEGER PART*/
#include <iostream.h>
#include <conio.h>

class convert
{
float num;
int intp;
float realp;
public :
convert()
{
}
convert(float n)
{
num = n;
}
void find()
{
intp = int (num);
realp = num-intp;
show();
}
void show()
{
cout<< "\n Number = "<<num<< endl;
cout << "\nInteger Part=" << intp << endl;
cout << "\nReal Part=" << realp << endl;
}
};
void main()
{
clrscr();
convert A(334.89);
convert B;
B = convert(456.87);
cout << "\nFirst object\n";
A.find();
cout << "\nSecond Object \n";
B.find();
getch();
}
```

### 输出
第一个对象
数字 =334.890015
整数部分=
实数部分=0.890015
第二个对象
数字 =456.869995
整数部分=
实数部分=0.869995

### 解释
该程序非常简单。我们首先通过强制类型转换将数字 num 转换为 int 并存储在 intp 中。然后从原始 num 中减去它以求出实数部分。

在程序中，构造函数 convert() {} 充当空/默认/零参数构造函数。这里默认构造函数没有任何特殊用途，因为它的函数体为空。我们已经看到，可以使用此构造函数为类对象的成员提供初始值。由于我们创建了一个单参数构造函数，可以通过编写 convert c1 ("334.89") 来调用构造函数，但如果希望像下面这样：

```
convert c1;
c1 = convert ("334.89");
```

则必须像上一段所述拥有默认构造函数。如果不需要通过编写 convert c1; 来创建对象，则无需创建默认构造函数或空构造函数，但一旦编写了语句 convert c1;，程序中就必须有空构造函数。这是必须的，因为如果类中没有构造函数，C++ 会提供其默认隐式构造函数来构造对象。（记住：没有构造函数就没有对象）。一旦我们在类中创建了任何类型和任何数量的构造函数，并通过编写 convert c1 而不创建默认构造函数来创建对象，编译器就会报错“需要默认构造函数”。这个构造函数是不执行任何操作的构造函数，仅用于满足编译器。尝试通过注释掉程序中的默认构造函数来运行程序。

```cpp
/*PROG 7.6 ADDITION AND SUBTRACTION OF TWO COMPLEX NUMBER*/
#include <iostream.h>
#include <conio.h>
class complex
{
float real;
float imag;
public :
complex( )
{
real = imag = 0;
}
complex(float r, float i)
{
real = r;
imag = i;
}
friend complex sum(complex, complex);
friend complex sub(complex, complex);
friend void show(complex);
};
complex sum(complex A, complex B)
{
complex temp;
temp.real = A.real + B.real;
temp.imag = B.imag + A.imag;
return temp;
}
complex sub(complex A, complex B)
{
complex temp;
temp.real = A.real - B.real;
temp.imag = A.imag - B.imag;
return temp;
}
void show(complex C)
{
cout<<C.real<<'+'<<'j'<<C.imag<<endl;
}
void main( )
{
clrscr( );
complex c1= complex(2.0,3.0);
complex c2= complex(3.0,2.0);
complex c3,c4;
c3=sum(c1,c2);
c4=sub(c1,c2);
cout<<"c1=";
show(c1);
cout<<"c2=";
show(c2);
cout<<"sum=";
show(c3);
cout<<"sub=";
show(c4);
getch( );
}
```

### 输出
c1=2+j3
c2=3+j2
sum=5+j5
sub=-1+j1

### 解释
在程序中，我们有一个默认构造函数和第二个带有 2 个 float 类型参数的构造函数。我们想求两个复数的加法和减法。为此，我们编写了两个友元函数 sum 和 sub，它们接受两个类 complex 类型的参数并返回一个类 complex 类型的值。我们还有另一个函数 show，它接受一个类 complex 类型的对象作为参数。该类有两个私有数据成员 real 和 imag，分别表示复数的实部和虚部。通过以下两条语句：

```
complex C1 = complex (2.0, 3.0);
complex C2 = complex (3.0, 2.0);
```

我们调用 2 参数构造函数，并为对象 C1 和 C2 设置实部和虚部。为了求 C1 和 C2 的和，我们调用函数 sum 并将 C1 和 C2 作为参数传递，如 C3 = sum(C1, C2);。在函数 sum 中，两个实部和两个虚部分别相加，并存储在一个临时数组中，然后返回并赋值给 C3。同样，减法通过调用 sub 函数来执行，C1 和 C2 的差被赋值给 C4。最后，通过调用 show 显示它们。

```cpp
/*PROG 7.7 MULTIPLICATION & DIVISION OF TWO COMPLEX NUMBER*/
#include <iostream.h>
#include <conio.h>
class complex
{
float real;
float imag;
public :
complex( )
{
real=imag=0;
}
complex(float r, float i)
{
real = r;
imag = i;
}
void mul(complex, complex);
void div(complex,complex);
void show(char*);
};
void complex :: mul(complex A, complex B)
{
real = A.real*B.real-A.imag*B.imag;
imag = A.real*B.imag + A.imag * B.real;
}
void complex :: div(complex A, complex B)
{
double d;
d = B.real * B.real+B.imag * B.imag;
real = (A.real*B.real + A.imag*B.imag)/d;
imag = (B.real*A.imag-B.imag*A.real)/d;
}
void complex :: show(char *s)
{
cout << s << endl;
cout << real << ' + j' << imag << endl;
}
void main ( )
{
clrscr ( );
complex c1 = complex(2.0,4.0);
complex c2 = complex(3.0,6.0);
complex c3,c4;
c3.mul(c1,c2);
c4.div(c1,c2);
c1.show("First Number");
c2.show("Second Number");
c3.show("Multiplication");
c4.show("Division");
getch ( );
}
```

### 输出
第一个数字
2 +j4
第二个数字
3 +j6
乘法
-18 +j24
除法
0.6666667+j0

### 解释
假设两个复数为 (x1 + j y1) 和 (x2 + j y2)。这里 j 称为虚数单位，-j 是 sqrt (-1) 的平方根，因此 j*j 将等于 -1。现在乘法如下：

```
(x1 + j y1) * (x2 + j y2) = x1x2 + jx1y2 + j y1x2 - y1y2
= (x1x2 - y1y2) + j (x1y2 + x2 y1)
```

对于除法，我们写出：

| (x1 + j y1) * (x2 - j y2) = (x1 * x2 + y1 * y2) + j ((y1 * x2 - x1 * y2) | (x2 + j y2) * (x2 - j y2) = (x2^2 + y2^2) |
|---|---|

```cpp
/* PROG 7.8 CALCULATING SIMPLE INTEREST DEFAULT USING BY DEFAULT */
#include <iostream.h>
#include <conio.h>

class Sim_Int
{
    float rate;
    float time;
    float principal;

public :
    Sim_Int()
    {
    }
    Sim_Int(float p, float r=8.5, float t = 2.0)
    {
        principal = p;
        rate = r;
        time = t;
    }
    float calc()
    {
        float temp;
        temp = (principal * rate *time)/100;
        return temp;
    }

    void show()
    {
        cout << "Principal := " << principal << endl;
        cout << "Rate := " << rate << endl;
        cout << "Time := " << time << endl;
        cout << "Simple Interest :=" << calc() << endl << endl;
    }
};

void main()
{
    Sim_Int obj1,obj2;

    clrscr ();
    obj1 = Sim_Int(10000, 10.0,3);
    cout << "\n Object 1 \n\n";
    obj1.show();
    obj2 = Sim_Int(9000,12.5);
    cout << "\n Object2 \n\n";
    obj2.show();
    Sim_Int obj3(12000);
    cout << "\n Object 3 \n\n";
    obj3.show();
    getch();
}
```

### 输出
对象 1

本金 := 10000
利率 := 10
时间 := 3
单利 := 3000

对象 2

本金 := 9000
利率 := 12.5
时间 := 2
单利 := 2250

对象 3

本金 := 12000
利率 := 8.5
时间 := 2
单利 := 2040

### 解释
该程序通过获取 3 个输入参数（本金、利率和利息）来计算单利。为此，我们在类 Sim_Int 中创建了两个构造函数：一个是默认构造函数，另一个接受 rate 和 time 的 2 个默认参数。在 main 中，当 obj1 = Sim_Int(10000, 10.0, 3); 执行时，它调用类的 3 参数构造函数，并初始化对象 obj1 的 principal、rate 和 time 数据成员。接下来调用 obj1.show，它在内部调用 calc 函数并显示单利。




当 obj2 = Sim_Int (9000, 12.5) ; 执行时，编译器检查类中没有定义 2 参数构造函数，但它看到有一个 3 参数构造函数且调用时提供了 2 个参数，因此它调用构造函数并将 9000 赋给 principal，rate 被 12.5 覆盖，而 time 取默认值。接下来，简单利息按对象 obj1 所述的方式计算并显示。

当 Sim_Int obj3 (12000) ; 执行时，编译器检查类中没有定义 1 参数构造函数，但它看到有一个 3 参数构造函数且 2 个参数为默认值，因此它调用构造函数并将 12000 赋给 principal，rate 和 time 均取默认值。接下来，简单利息按对象 obj1 所述的方式计算并显示。

## PROG 7.9 使用数组和类的栈模拟

```cpp
#include <iostream.h>
#include <stdlib.h>
#include <conio.h>
#define S 10

class stack
{
 int top;
 int st[S];

public :
 stack( )
 {
 top = -1;
 }

 void push(int item)
 {
 if(top == 9)
 {
 cout << "STACK IS FULL" << endl;
 exit(0);
 }
 st[++top] = item;
 cout << "ITEM PUSHED" << endl;
 }

 int pop( )
 {
 if(top == -1)
 {
 cout << "STACK IS EMPTY" << endl;
 exit(0);
 }
 return st[top--];
 }
};
void main ()
{
    stack s;
    int ch, item;
    clrscr( );
    do
    {
    cout << "STACK DEMO" << endl << endl;
    cout << "1 : PUSH" << endl;
    cout << "2 : POP" << endl;
    cout << "3 : QUIT" << endl;
    cout << "ENTER YOUR CHOICE :=";
    cin >> ch;
    switch(ch)
    {
    case 1 : cout << "ENTER THE ITEM :=";
    cin >> item;
    s.push(item);
    break;
    case 2 : item = s.pop( );
    cout << "ITEM POPPED := " << item << endl;
    break;
    case 3 : cout << "GOOD BYE" << endl;
    exit(0);
    break;
    default : cout << "ERROR" << endl;
    }
    }while(ch >= 1 && ch <= 3);
    getch( );
}
```

### 输出

```
STACK DEMO
1 : PUSH
2 : POP
3 : QUIT
ENTER YOUR CHOICE :- 1
ENTER THE ITEM :- 10
ITEM PUSHED
STACK DEMO
1 : PUSH
2 : POP
3 : QUIT
ENTER YOUR CHOICE :- 1
ENTER THE ITEM :- 20
ITEM PUSHED
STACK DEMO
1 : PUSH
2 : POP
3 : QUIT
ENTER YOUR CHOICE :- 1
ENTER THE ITEM :- 30
ITEM PUSHED
STACK DEMO
1 : PUSH
2 : POP
3 : QUIT
ENTER YOUR CHOICE :- 1
ENTER THE ITEM :- 12
ITEM PUSHED
STACK DEMO
1 : PUSH
2 : POP
3 : QUIT
ENTER YOUR CHOICE := 1
ENTER THE ITEM := 13
ITEM PUSHED
STACK DEMO
1 : PUSH
2 : POP
3 : QUIT
ENTER YOUR CHOICE := 2
ITEM POPPED := 13
STACK DEMO
1 : PUSH
2 : POP
3 : QUIT
ENTER YOUR CHOICE := 3
GOOD BYE
```

### 说明

该程序使用数组模拟栈。栈是一种数据结构，其中最后插入的项目最先弹出。这就是它们被称为 LIFO（后进先出）的原因。向栈中插入一个“项目”称为 push，从栈中取出一个项目称为 pop。

![](img/c847567204fa5bd1eb37c1263c328704_316_0.png)

![](img/c847567204fa5bd1eb37c1263c328704_316_1.png)

![](img/c847567204fa5bd1eb37c1263c328704_317_0.png)

![](img/c847567204fa5bd1eb37c1263c328704_317_1.png)

![](img/c847567204fa5bd1eb37c1263c328704_317_2.png)

一次只能推入一个项目，它被添加到之前推入的项目之上。同样，一次只能弹出最顶部的一个项目。为了跟踪顶部项目，我们有一个名为 top 的数据成员，当创建类 stack 的对象时，它被初始化为 –1。该程序很简单。我们将一个大小为 10 的数组作为类的数据成员，名为 st，这就是我们的栈。当我们想要向栈 st 中推入项目时，我们递增 top 并将项目赋给 st，即 st[top] = item。每推入一个项目后，top 都会递增。在推入项目之前，我们首先要检查栈中是否有新项目的空间。

具体做法如下：

```cpp
void push(int item)
{
	if(top == 9)
	{
		cout << "STACK IS FULL" << endl;
		exit(0);
	}
}
```

如果 top = 9，栈已满，我们终止程序。
当弹出一个项目时，我们获取 st[top] 处的值，并通过 return st[top--] 将 top 减 1。在弹出项目之前，我们检查栈是否为空。具体做法如下：

```cpp
if(top == -1)
{
	cout << "STACK IS EMPTY" << endl;
		exit(0);
}
```

如果 top = -1，栈为空，我们终止程序。

## PROG 7.10 使用数组和类的队列模拟

```cpp
#include <iostream.h>
#include <conio.h>
#include <stdlib.h>
#define S 5
class queue
{
int front;
int rear;
int que[S];
public :
queue( )
{
front = rear = -1;
}
void insert(int item)
{
	if(rear == S-1)
	{
		cout << "QUEUE IS FULL" << endl;
		exit(0);
	}
	if(front == -1)
	{
		front = 0;
		que[++rear] = item;
		cout << "ITEM INSERTED" << endl;
	}
}
int del()
{
	int item;
	if(front == -1)
	{
		cout << "QUEUE IS EMPTY " << endl;
		exit(0);
	}
	item = que[front];
	if(front == rear)
		front = rear = -1;
	else
		front++;
	return item;
};
void main()
{
    queue s;
    int choice, item;
    clrscr();
    do
    {
    cout << "QUEUE DEMO" << endl;
    cout << "1 : INSERT(REAR OPERATION)" << endl;
    cout << "2 : DELETE(FRONT OPERATION)" << endl;
    cout << "3 : QUIT" << endl;
    cin >> choice;
    switch(choice)
    {
    case 1 :cout << "ENTER THE ITEM" << endl;
    cin >> item;
    s.insert(item);
    break;
    case 2 : item = s.del();
    cout << "ITEM DELETED :=" << item << endl;
    break;
    case 3 : cout << "HAVE A NICE DAY,GOOD BYE" << endl;
    exit(0);
    break;
    default : cout << "WRONG CHOICE!ERROR......" << endl;
    }
    } while (choice >= 1 && choice <= 3);
    getch();
}
```

### 输出

```
QUEUE DEMO
1 : INSERT(REAR OPERATION)
2 : DELETE(FRONT OPERATION)
3 : QUIT
1
ENTER THE ITEM
10
ITEM INSERTED
QUEUE DEMO
1 : INSERT(REAR OPERATION)
2 : DELETE(FRONT OPERATION)
3 : QUIT
1
ENTER THE ITEM
20
ITEM INSERTED
QUEUE DEMO
1 : INSERT(REAR OPERATION)
2 : DELETE(FRONT OPERATION)
3 : QUIT
2
ITEM DELETED := 10
QUEUE DEMO
1 : INSERT(REAR OPERATION)
2 : DELETE(FRONT OPERATION)
3 : QUIT
3
HAVE A NICE DAY, GOOD BYE
```

### 说明

该程序使用数组和类模拟队列的工作原理。队列是一种具有 front 和 rear 两个指针的数据结构。每当向队列中添加新项目时，使用 rear 指针。它会递增 1。如果是插入的第一个项目，front 也变为 1。当从队列中删除项目时，使用 front 指针；front 指针减 1。如果是队列中的最后一个项目，front 和 rear 都等于 0。队列也称为 FIFO（先进先出），因为项目始终在队列末尾（rear 端）添加，始终从队列前端（front 端）删除。

![](img/c847567204fa5bd1eb37c1263c328704_321_0.png)

![](img/c847567204fa5bd1eb37c1263c328704_321_1.png)

![](img/c847567204fa5bd1eb37c1263c328704_322_0.png)

### 图 7.8. 队列在开始时的逻辑实现。

![](img/c847567204fa5bd1eb37c1263c328704_322_1.png)

### 图 7.9. 应用入队操作后。

最初，当调用默认构造函数时，front 和 rear 被初始化为 -1。向队列（实现为数组 que）中插入项目时，rear 会递增，但会检查是否有空间插入元素。检查方式如下：

```cpp
if(rear == S-1)
{
    cout<< "QUEUE IS FULL"<< endl;
    exit(0);
}
```

如果插入的是第一个项目，front 之前为 -1，因此将其设为 0。项目插入方式为

```cpp
que[++rear] = item
```

指针 rear 也会递增。

对于从 que 中删除项目，使用 front 指针。que 前端的元素作为 que[front] 返回。同样，在删除之前，会检查 que 是否为空，方式如下：

```cpp
if(front == -1)
{
    cout<< "QUEUE IS EMPTY " << endl;
    exit(0);
}
```

现在，删除后如果 front 等于 rear（即删除了最后一个项目），则两者都赋值为 -1，否则 front 递增。

## PROG 7.11 对象数组初始化 版本 1

```cpp
#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo(int n)
    {
        num = n;
    }
    void show( )
    {
        cout << "\n num = " << num << endl;
    }
};
void main( )
{
    demo d[ ] = {
        demo(15),
        demo(20),
        demo(45),
        demo(30),
    };
    clrscr( );
    const int x = sizeof(d)/sizeof(demo);
    for(int i = 0; i < x; i ++ )
    {
        d[i].show( );
    }
    getch( );
}
```


输出：
num = 15
num = 20
num = 45
num = 30

说明：请注意我们如何初始化对象数组。

```
demo d[] = {
           demo(15),
           demo(20),
           demo(45),
           demo(30),
         };
```

每次调用 demo(x)（x 可以是任意 int 值）都会通过调用默认构造函数在数组中创建一个对象。sizeof(d) 返回数组的总大小，sizeof(demo) 返回一个对象的大小。用前者除以后者即可得到数组中对象的数量。随后我们使用 show( ) 函数显示所有对象的 num 值。

```
/* PROG 7.12 INITIALIZING ARRAY OF OBJECTS VER 2 */
#include <iostream.h>
#include <conio.h>
#include <string.h>

class demo
{
    char name[20];

public :
    demo(char s[20])
    {
        strcpy(name, s);
    }

    void show( )
    {
        cout<<name<<endl;
    }
};
```

```
void main( )
{
    demo d[ ]={
        demo("Prof.RR Sedamkar"),
        demo("Mr.Hari Mohan"),
        demo("Mr.Deshmuhk"),
        demo("Mr.Bharat"),
        demo("Mr.Joshi"),
    };

    clrscr( );
    const int x= sizeof(d)/sizeof(demo);
    for(int i=0;i<x;i++ )
        d[i].show( );
    getch( );
}
```

说明：该程序与前一个程序类似，区别在于我们使用了字符串而非整型数据。

### 7.4 拷贝构造函数

拷贝构造函数用于从另一个对象声明并初始化一个对象。每当出现类似 demo d2 = d1 的语句时（假设 demo 是类名，d1 是 demo 类的已声明对象），就会调用类中定义的拷贝构造函数。当有两个对象（假设为 d1 和 d2），如果我们写 d2 = d1，则会将 d1 的所有成员复制到 d2，但不会调用拷贝构造函数。这只是同一类型对象之间的简单赋值，但当你希望做的不仅仅是将一个对象复制到另一个对象时，可以使用拷贝构造函数。对于类 demo，拷贝构造函数的写法如下：

```
demo (demo &d)
{
    // copy constructor
}
```

为了便于理解，这里提供几个示例程序。

```
/*PROG 7.13 DEMO OF COPY CONSTRUCTOR VER 1*/
#include <iostream.h>
#include <conio.h>
class demo
{
int data;
public :
demo( )
{
data = 200;
cout << "Default constructor is called\n";
}
demo(int x)
{
data = x;
}
demo (demo &d)
{
data = d.data;
cout << "copy constructor is called\n";
}
void show( )
{
cout << "data = " << data << endl;
}
};
void main( )
{
clrscr( );
demo d1(300);
demo d2 = d1;
demo d3;
d3 = d2;
demo d4 = demo (d3);
d1.show( );
d2.show( );
d3.show( );
d4.show( );
getch( );
}
```

输出：
拷贝构造函数被调用
默认构造函数被调用
拷贝构造函数被调用
data=300
data=300
data=300
data=300

说明：声明和定义

```
demo (demo & d)
{
    data = d.data;
    cout << "copy constructor is called \n";
}
```

这是一个拷贝构造函数。当我们在 main 函数中写 demo d2 = d1; 时，会调用拷贝构造函数，如上所述，用于声明对象 d2 并将其初始化为 d1。这里它将对象 d1 的 data 值复制到对象 d2 的 data 值。对象是按引用传递而非按值传递，也就是说，如果你按如下方式编写拷贝构造函数：

```
demo (demo d)
{
    data = - d.data;
    cout << "copy constructor is called \n";
}
```

编译器会显示错误消息“非法拷贝构造函数”。对象始终按引用而非按值作为参数传递给拷贝构造函数的原因如下（假设拷贝构造函数中未写 &）：当我们写 demo d2=d1 时，它会调用拷贝构造函数并将 d1 作为参数传递给它。当拷贝构造函数将 d1 作为参数接收时，它看起来像 demo d=d1，这意味着从 d1 声明并初始化对象 d，这将再次调用拷贝构造函数。因此会发生递归调用，所有系统内存都将在对象创建中被耗尽。编译器不会允许这种情况。当我们像这样按引用接收参数时，不会创建对象的副本，只会传递一个引用，从而避免了对象的创建。

如果写出语句 demo d2 (d1)，也会调用拷贝构造函数并将对象 d2 初始化为 d1。通过拷贝构造函数进行初始化的过程称为拷贝初始化。请注意，在上述程序中，当我们简单地写 d2 = d1 时，它不会调用拷贝构造函数，而是在内部调用重载的赋值（=）运算符来复制 d1 和 d2 的成员（指针成员除外）。

## 将调用拷贝构造函数的情况

调用拷贝构造函数的情况主要有 4 种：

- 1. 当新对象初始化为同一类的对象时。
- 2. 当对象按值传递给函数时。
- 3. 当对象从函数按值返回时。
- 4. 当编译器生成临时对象时。

当对象按值传递给函数或从函数按值返回时，会调用拷贝构造函数。如果类中未显式创建拷贝构造函数，编译器总是会提供一个。为了证明这一点，我们修改上述程序并添加一个友元函数，该函数将一个对象的数据复制到另一个对象并返回该对象。

请参见下面的程序：

```
/*PROG 7.14 DEMO OF COPY CONSTRUCTOR VER 2 */
#include <iostream.h>
#include <conio.h>
class demo
{
int data;
public :
demo( )
{
data = 200;
cout << "Default constructor is called" << endl;
}
demo(int x)
{
data = x;
}
demo(demo & d)
{
data = d.data;
cout << "Copy constructor is called" << endl;
}
friend demo copy(demo d)
{
demo temp;
temp.data = d.data;
return temp;
}
}
```

```
void demo::show()
{
    cout << "data = " << data << endl;
}

void main()
{
    clrscr();
    demo d1(300);
    demo d2=d1;
    demo d3 = copy(d1);
    d1.show();
    d2.show();
    d3.show();
    getch();
}
```

输出：
拷贝构造函数被调用
拷贝构造函数被调用
默认构造函数被调用
拷贝构造函数被调用
data = 300
data = 300
data = 300

说明：在该程序中，我们编写了一个拷贝构造函数和一个名为 copy 的友元函数。函数 copy 以按值传递的对象作为参数，将数据复制到另一个对象并返回该对象。在 main 中，当 demo d1 (300); 执行时，它会调用单参数构造函数并将对象 d1 的 data 设置为 200。当 demo d2 = d1; 执行时，会调用拷贝构造函数，d2 的 data 等于 d1 的 data。现在需要理解的重要一点是。当 demo d3 = copy (d1); 执行时，由于我们写了 demo d3 = ，因此会调用拷贝构造函数。由于我们在函数 copy 中按值传递 d1，因此会调用拷贝构造函数。在函数 copy 内部，创建了临时对象（temp），这会调用默认构造函数，最后我们按值写出对象 temp，因此会再次调用拷贝构造函数。如果我做一个小改动，不写 demo d3 = copy (d1); 而改为写：

```
demo d3;
d3 = copy(d1);
```

构造函数调用顺序如下：

- 1. 对于 demo d3，将调用默认构造函数。
- 2. 我们按值发送 d1，将调用拷贝构造函数。
- 3. 在函数中 demo temp; 会导致调用默认构造函数。
- 4. return temp 会导致调用拷贝构造函数。

### 7.5 对象的动态初始化

对象的动态初始化简单来说，就是在程序运行时通过从用户处获取值，动态地为类的数据成员赋值。我们在一些程序中见过此类示例，但当时不熟悉这个实际术语。

现在，下面给出几个详细说明此概念的程序。

```
/*PROG 7.15 DYNAMIC INITIALIZATION OF OBJECT VER 1*/
#include <iostream.h>
#include <conio.h>
class Ipod
{
 int price;
 int capacity;
 public :
 Ipod( )
 {
 cout<<"Enter the price of Ipod"<<endl;
 cin>>price;
 cout<<"Enter the memory capacity in MB"<<endl;
 cin>>capacity;
 }
 void display( )
 {
 cout<<"Price="<<price<<endl;
 cout<<"Capacity="<<capacity<<"MB"<<endl;
 }
};
void main( )
{
 clrscr( );
 Ipod ip1;
 ip1.display( );




getch();
}

输出：
输入iPod的价格
7500
输入内存容量（MB）
1024
价格=7500
容量=1024MB

说明：当语句 Ipod ip1; 执行时，会调用类 Ipod 的默认构造函数，并提示用户为 Ipod 类型的对象 ip1 输入价格和容量的值。每次程序运行时，都会为对象 ip1 获取新值。从而动态初始化对象。

```cpp
/**PROG 7.16 DYNAMIC INITIALIZATION OF OBJECTS VER 2*/

#include <iostream.h>
#include <conio.h>

class Ipod
{
    int price;
    int capacity;

public :
    Ipod(int p, int c)
    {
        price = p;
        capacity = c;
    }

    void display( )
    {
        cout << "Price = " << price << endl;
        cout << "Capacity = " << capacity << "MB" << endl;
    }
};

void main( )
{
    int pr, cp;

    clrscr();

    cout << "Enter the price of Ipod" << endl;
    cin >> pr;

    cout << "Enter the memory capacity in MB" << endl;
    cin >> cp;

    Ipod ip1 = Ipod(pr,cp);
    ip1.display();

    getch();
}
```

输出：
输入iPod的价格
8000
输入内存容量（MB）
1024
价格=8000
容量=1024MB

说明：该程序与前一个程序类似，区别在于不再从构造函数中获取数据成员的值，而是在 main 函数中使用局部变量获取这些值，并将这些值传递给 Ipod 类的两个参数的构造函数，以初始化对象 ip1。

```cpp
/*PROG 7.17 DYNAMIC INITIALIZATION OF OBJECTS VER 3*/

#include <iostream.h>
#include <string.h>
#include <conio.h>
class mobile
{
char cname[20];
char setid[10];
float price;

public :
    mobile()
    {
    }
    mobile(char s [], float p, char cn []="Nokia")
    {
        strcpy(cname, cn);
        strcpy(setid,s);
        price = p;
    }
    mobile(mobile &m)
    {
        strcpy(cname, m.cname);
        strcpy(setid, m.setid);
        price=m.price;
    }
    void show()
    {
        cout << "Company :-" << cname << endl;
        cout << "Set Id :-" << setid << endl;
        cout << "Price :=" << price << endl;
    }
};
void main()
{
    char c[20];
    char s[10];
    float p;
    clrscr();
    cout << "ENTER THE COMPANY NAME " << endl;
    cin.getline(c,20);
    cout << "ENTER THE SET ID AND PRICE " << endl;
    cin >> s >> p;
    mobile m1, m2;
    m1 = mobile(s,p,c);
    cout << "ENTER THE SET ID AND PRICE" << endl;
    cin >> s >> p;

    m2 = mobile(s,p);
    mobile m3 = m1;

    cout << "\n\n\t MOBILE 1 DETAILS" << endl << endl;
    m1.show();

    cout << "\n\n\tMOBILE 2 DETAILS" << endl << endl;
    m2.show();

    cout << "\n\n\t MOBILE 3 DETAILS" << endl << endl;
    m3.show();

    getch();
}
```

输出：
输入公司名称
Sony Ericsson
输入设备ID和价格
z550i 9000
输入设备ID和价格
3230 9999
移动设备1详情
公司 :- Sony Ericsson
设备ID :- z550i
价格 := 9000
移动设备2详情
公司 :- Nokia
设备ID :- 3230
价格 := 9999
移动设备3详情
公司 :- Sony Ericsson
设备ID :- z550i
价格 := 9000

说明：类 mobile 包含3个数据成员，即 cname、setid 和 price。对象 m1 通过在3个局部变量中获取值并将其传递给 mobile 类的3个参数的构造函数来动态初始化。默认参数值被覆盖。当语句 mobile m3 = m1; 执行时，对象 m3 通过调用拷贝构造函数获取对象 m1 的副本。注意，对于移动设备对象 m2，仅从用户处获取价格和设备ID，而 cname 的默认值即“Nokia”被采用。

### 7.6 动态构造函数

当在构造函数中使用动态内存分配运算符 new 动态创建内存时，该构造函数称为动态构造函数。
请参阅给定的程序以便更好地理解。

```cpp
/* PROG 7.18 DYNAMIC CONSTRUCTOR, CONSTRUCTING 1-D ARRAY DYNAMICALLY */
#include <iostream.h>
#include <conio.h>
class Dyn_arr
{
    int *ptr;
    int size;
public :
    Dyn_arr(int s)
    {
        ptr = new int [size = s];
    }
    void input( );
    void sort( );
    void show( );
};
void Dyn_arr :: input( )
{
    int i;

    for(i=0;i<size;i++ )
    {
        cout << "\nENTER PTR[" << i << "]ELEMENT :=";
        cin >> ptr[i];
    }
}

void Dyn_arr :: sort ()
{
    int i,j,t;
    for(i=0;i<size;i++ )
    for(j=i+1;j<size;j++ )
    if(ptr[i] > ptr[j])
    {
        t=ptr[i];
        ptr[i]=ptr[j];
        ptr[j]=t;
    }
}

void Dyn_arr :: show()
{
    for(int i=0;i<size;i++ )
    cout << ptr[i] << " ";
}

void main()
{
    Dyn_arr obj(5);
    clrscr();
    obj.input();
    cout << "\nORIGINAL ARRAY" << endl;
    obj.show();
    obj.sort();
    cout << "\n SORTED ARRAY" << endl;
    obj.show();
    getch();
}
```

输出：

输入PTR[0]元素 := 12
输入PTR[1]元素 := 56
输入PTR[2]元素 := 3
输入PTR[3]元素 := 90
输入PTR[4]元素 := 10
原始数组
12 56 3 90 10
排序后的数组
3 10 12 56 90

说明：

我们在第4章中已经了解如何动态构造一维数组。在这里，当我们在类的构造函数中动态构造数组时，该构造函数称为动态构造函数。该程序非常简单。我们有一个类型为 int 的指针数据成员 ptr。当语句 Dyn_arr obj(5); 执行时，会调用类 Dyn_arr 的一个参数构造函数，对于对象 obj，语句 ptr = new int[size = s]; 创建一个大小为5的动态数组。现在可以通过名称 ptr 引用该数组，并且可以将数组的任何元素访问为 ptr[i]，其中 i 是索引。

```cpp
/*PROG 7.19 DYNAMIC CONSTRUCTOR, CONSTRUCTING 2-D ARRAY DYNAMICALLY */
#include <iostream.h>
#include <conio.h>
class matrix
{
int **ptr;
int row,col;
public :
matrix(int r, int c);
void input( );
void show();
}

matrix :: matrix(int r, int c)
{
    row = r; col=c;
    ptr=new int [row];
    for(int i=0;i<row;i++)
    ptr[i]=new int[col];
}

void matrix ::input()
{
    int i,j;
    for(i=0;i<row;i++)
    for(j=0;j<col;j++)
    {
    cout<<"\nEnter ptr["<<i<<"]["<<j<<"] element :";
    cin>>ptr[i][j];
    }
}

void matrix ::show()
{
    int i,j;
    cout<<"\n Matrix is \n";
    for(i=0;i<row;i++)
    {
    for(j=0;j<col;j++)
    cout<<ptr[i][j]<<" ";
    cout<<endl;
    }
}

void main()
{
    clrscr();
    matrix m(3,3);
    m.input();
    m.show();
    getch();
}
```

输出：
输入 ptr[0][0] 元素：10
输入 ptr[0][1] 元素：11
输入 ptr[0][2] 元素：12
输入 ptr[1][0] 元素：13
输入 ptr[1][1] 元素：14
输入 ptr[1][2] 元素：15
输入 ptr[2][0] 元素：16
输入 ptr[2][1] 元素：17
输入 ptr[2][2] 元素：18

矩阵如下

10 11 12
13 14 15
16 17 18

说明：动态二维数组的构造在第4章中已有说明。此处使用相同的逻辑，但将其放入了类中。

```cpp
/*PROG 7.20 DYNAMIC CONSTRUCTION OF STRING */

#include <iostream.h>
#include <conio.h>
#include <string.h>

class string
{
    char *sname;
    int len;

public :

string( )
{
    len=0;
    sname= new char [len + 1];
    *sname = '\0';
}

string(char s[ ])
{
    len=strlen(s);
    sname = new char[len + 1];
    strcpy(sname, s);
}

void show( )
{
    cout<< "STRING IS :-" << sname << endl;
    cout<< "LENGTH :-" << len << endl;
    delete sname;
}

};

void main( )
{
    string s1,s2;
    clrscr( );

    s1=string("HARI");
    s1.show( );

    s2=string("HARI LIKE C++");
    s2.show( );

    getch( );
}
```

输出：

字符串是 :- HARI
长度 :- 4
字符串是 :- HARI LIKE C++
长度 :- 13

说明：在默认构造函数中，我们动态创建了一个仅1个字符大小的字符串，长度为0。当 s1 = string("HARI"); 执行时，会调用构造函数 string :: string(char s[])，且 s 包含 "HARI"。在构造函数内部，首先计算 s 的长度并将其赋给 len。然后我们动态分配大小为 len + 1 的内存。分配的内存返回的首地址被赋给指针 sname。在函数 show 中，显示 len 和 sname 之后，通过编写 delete sname 删除 sname，从而释放 sname 指向的内存。

```cpp
/* PROG 7.21 CONCATENATION OF TWO STRINGS */
#include <iostream.h>
#include <string.h>
#include <conio.h>
class string
{
char *sname;
int len;
public :
string()
{
len=0;
sname = new char [len + 1];
*sname = '\0';
}
string(char s [])
{
len = strlen(s);
sname = new char[len+1];
strcpy(sname, s);
}
friend string concat(string, string);
void show()
{
cout << "String :=" << sname << endl;
}
};




```cpp
string concat(string A, string B)
{
    string temp;
    temp.len = A.len + B.len + 1;
    temp.sname = new char[temp.len + 1];
    strcpy(temp.sname, A.sname);
    strcat(temp.sname, " ");
    strcat(temp.sname, B.sname);
    return temp;
}
```

```cpp
void main()
{
    string s1,s2,s3;
    clrscr();
    s1 = string("Hari");
    s1.show();
    s2 = string("Pandey");
    s2.show();
    s3 = concat(s1,s2);
    s3.show();
    getch();
}
```

输出：
字符串 = Hari
字符串 = Pandey
字符串 = Hari Pandey

说明：此处仅解释函数 concat。

```cpp
string concat(string A, string B)
{
    string temp;
    temp.len = A.len + B.len + 1;
    temp.sname = new char[temp.len + 1];
    strcpy(temp.sname, A.sname);
    strcat(temp.sname, " ");
    strcat(temp.sname, B.sname);
    return temp;
}
```

当执行行 s3 = concat(s1, s2) 时，A.sname 等于 "Hari"，A.len = 4，B.sname 等于 "Pandey"，B.len = 6。

![](img/c847567204fa5bd1eb37c1263c328704_343_0.png)

![](img/c847567204fa5bd1eb37c1263c328704_343_1.png)

在函数 concat 中，第一行创建对象 temp。下一行我们将 A.len、B.len 和额外的 1 相加，用于在 "Hari" 和 "Pandey" 之间添加空格。因此 temp 的 len 变为 4 + 6 + 1 = 11。下一行为 temp.sname 分配内存。再下一行，A.sname 即 "Hari" 被使用 strcpy() 函数复制到 temp.sname。接着，一个空格 " " 被使用 strcat 连接到当前包含 "Hari" 的 temp.sname。现在 temp.sname 变为 "Hari"。
下一行，B.sname 被使用 strcat 连接到 temp.sname，结果使 temp.sname 包含 "Hari Pandey"。temp 对象被返回并赋值给 s3。

- A.len = 4
- B.len = 6
- temp.len = 10 + 1 = 11

![](img/c847567204fa5bd1eb37c1263c328704_343_2.png)

![](img/c847567204fa5bd1eb37c1263c328704_343_3.png)

![](img/c847567204fa5bd1eb37c1263c328704_344_0.png)

```cpp
/*PROG 7.22 CONSTRUCTING OBJECTS DYNAMICALLY */

#include <iostream.h>
#include <conio.h>

class demo
{
public :
demo( )
{
cout << "Constructor called" << endl;
}
};

void main( )
{
clrscr( );
demo *ptr=new demo( );
getch( );
}
```

输出：
构造函数已调用

说明：new 运算符可用于动态创建对象。创建指针不会创建对象。对于语句 new demo()，对象通过从堆分配内存并调用类的默认构造函数来构造。

它也可以写作：

```cpp
demo *ptr;
{
  ptr = new demo ();
}
```

即使在 main 中简单地写 new demo() 也可以工作。

```cpp
/* PROG 7.23 CONSTRUCTING OBJECTS DYNAMICALLY VER 2 */
#include <iostream.h>
#include <conio.h>
class demo
{
public :
  demo( )
  {
    cout<<"DEFAULT CONSTRUCTOR"<<endl;
  }
  demo (int x)
  {
    cout<<"ONE INT ARGUMENT CONSTRUCTOR"<<endl;
    cout<<"X = "<<x<<endl;
  }
  demo (float f)
  {
    cout<<"ONE FLOAT ARGUMENT CONSTRUCTOR"<<endl;
    cout<<"f = "<<f<<endl;
  }
  demo (int x, char y)
  {
    cout<<"ONE INT AND ONE CHAR ARGUMENT
CONSTRUCTOR"<<endl;
    cout<<"x :"<<x<<"y :"<<y<<endl;
  }
  demo(char *p)
  {
    cout<<"ONE CHAR* ARGUMENT CONSTRUCTOR"<<endl;
    cout<<"p :"<<p<<endl;
  }
};
```

```cpp
void main( )
{
    clrscr( );
    new demo( );
    new demo(10);
    new demo(10.35f);
    new demo(20,'P');
    new demo("DYNAMIC");
    getch( );
}
```

输出：
默认构造函数
一个 int 参数构造函数
X = 10
一个 float 参数构造函数
f = 10.35
一个 int 和一个 char 参数构造函数
x = 20 y = P
一个 char* 参数构造函数
p = DYNAMIC

说明：在该程序中有 5 个构造函数。一个是默认构造函数，其余是带参数的构造函数。在 main 中，我们通过动态创建对象来调用每个构造函数。请注意，我们没有创建表示对象的指针变量，如 demo *ptr = new demo()；这种语法在我们稍后想要处理对象时是有效的。在该程序中，我们只是向您展示如何动态调用构造函数，因此我们没有将任何 new 调用的返回地址存储到 demo 类的指针中。

```cpp
/* PROG 7.24 CONSTRUCTING OBJECT DYNAMICALLY */
#include <iostream.h>
#include <conio.h>
class demo
{
public :
    demo( )
    {
        cout << "DEFAULT CONSTRUCTOR" << endl;
    }
};
```

```cpp
void main( )
{
    demo *ptr = new demo [5];
    getch( );
}
```

输出：
默认构造函数
默认构造函数
默认构造函数
默认构造函数
默认构造函数

说明：在该程序中，我们动态创建了数组对象。第一个对象是 ptr[0]，第二个是 ptr[1]，依此类推。每个对象创建时都会调用默认构造函数。

### 7.7 析构函数

析构函数是类的成员函数，其名称与类名相同，但前面带有波浪号（~）。析构函数的目的是在对象不再需要或超出作用域时销毁该对象。作为析构函数的一个非常小的示例，请参见下面给出的程序：

```cpp
/*PROG 7.25 DEMO OF DESTRUCTOR VER 1*/
#include <iostream.h>
#include <conio.h>
class demo
{
public :
    demo( )
    {
        cout<<"Constructor called\n";
    }
    ~demo( )
    {
        cout<<"Destructor called"<<endl;
    }
};
```

```cpp
void main()
{
 clrscr();
 demo d;
 getch();
}
```

输出：
构造函数已调用
析构函数已调用

说明：当执行 demo d; 时，它会调用类的默认构造函数，并打印 "Constructor called"。对象 d 的作用域是它可用的区域/位置，在上述程序中，作用域是整个 main 函数。作为 main 函数中唯一的语句 demo d;，一旦编译器找到 main 的结束括号 }，它就会调用类的析构函数来销毁对象 d，并打印 "Destructor called"。代码如下：

```cpp
~ demo ( )
{
 cout << "Destructor called " << endl;
}
```

是类 demo 的析构函数。

### 析构函数的特性

- 1. 名称与类相同，但前面带有 ~ 符号。
- 2. 当对象超出作用域时，析构函数会自动调用。
- 3. 析构函数用于销毁对象。
- 4. 一旦为对象调用了析构函数，该对象将不再可用于未来的引用。
- 5. 析构函数可用于清理工作，例如关闭文件、释放动态分配的内存等。在析构函数中关闭文件是个好主意，因为用户可能会忘记关闭与对象关联的文件。但是，当对象超出作用域时，析构函数会被调用，析构函数中编写的所有代码都会执行，这将始终导致关闭文件，且可能不会发生数据丢失。当在构造函数中使用 new 分配内存时，我们必须始终在析构函数中使用 delete 来释放内存。
- 6. 与构造函数类似，析构函数没有返回类型，因此它们不能返回任何值。
- 7. 析构函数没有显式或隐式类别。它们始终由编译器隐式调用。
- 8. 析构函数永远不能带有任何参数。
- 9. 析构函数可以是虚函数。

在我们之前的所有程序中，都可以编写析构函数。例如，在我们所有的动态构造函数程序中，可以为内存分配编写析构函数，如。

```cpp
~string()
{
    delete sname;
}

And

~matrix()
{
    delete ptr [];
}
```

作为析构函数的另一个示例，该示例使用块作为作用域，请参见下面给出的程序：

```cpp
/*PROG 7.26 DEMO OF DESTRUCTOR VER 2 */
#include <iostream.h>
#include <conio.h>

class demo
{
    static int count;

    public :

    demo( )
    {
        cout << "Object created " << count++ << endl;
    }

    ~demo( )
    {
        cout << "Object Destroyed" << count-- << endl;
    }
};

int demo :: count;
```

```cpp
void main()
{
    clrscr();
    cout << "\n am in main \n";
    demo d1;
    {
        cout << "\n<In block 1\n";
        demo d2;
        {
            cout << "\n<In block 2 inside block 1\n";
            demo d3;
        }
    }
    {
        cout << "\n<In block 3\n";
        demo d4;
    }
    cout << "\n<Exiting main\n";
    getch();
}
```

```
OUTPUT :
 am in main 

Object created 1

<In block 1

Object created 2
<In block 2 inside block 1

Object created 3
Object Destroyed3
Object Destroyed2

<In block 3

Object created 2
Object Destroyed2
<Exiting main
```





解释：为了跟踪创建和销毁的对象数量，我们使用静态数据成员 count。该计数在构造函数中对象创建时递增，在析构函数中对象销毁时递减。最初显示 "In main"。当 demo d1 执行时，它调用类 demo 的默认构造函数，并显示 "Object Created 1"。接下来显示 "In block 1"。对于 demo d2；显示 "Object Created 2"。接下来在块 1 内部显示 "In block 2"。对于 demo d3；调用默认构造函数，显示 "Object Created 3"。块 2 在这里结束，因此对象 d3 的析构函数将被调用，这将导致显示 "Object Destroyed 2"。接下来打印 "In block 3"。语句 demo d4；再次导致默认构造函数被调用，这显示 "Object Destroyed 2"。最后显示 "Exiting main"，并且当 main 即将终止时，先前创建的对象 d1 将被销毁，因此将为 d1 调用析构函数，这将显示 "Object Destroyed 1"。

### 7.8 值得思考的要点

- 1. 构造函数是类的成员函数，其名称与类名相同。
- 2. 构造函数用于构造类的对象。每个对象创建背后都涉及构造函数。
- 3. 声明为 demo ( ) { } 的构造函数称为类的默认构造函数、无操作构造函数或空构造函数。
- 4. 默认情况下，如果为类未创建构造函数，C++ 为类提供两个默认构造函数：一个是默认构造函数，另一个是拷贝构造函数。
- 5. 构造函数可以带参数，并且可以带有默认值。
- 6. 构造函数不返回任何类型。
- 7. const 和 volatile 关键字不能与构造函数一起使用。
- 8. 拷贝构造函数是用于将一个对象复制到另一个对象的构造函数。
- 9. 在拷贝构造函数中，类类型的参数通过引用传递。
- 10. 当在构造函数中使用 new 为类的数据成员分配内存时，该构造函数称为动态构造函数。
- 11. 析构函数是类的成员函数，其名称与类名相同，但前面带有 ~ 符号。
- 12. 析构函数用于销毁对象。
- 13. 当对象超出作用域时，析构函数会自动调用。
- 14. 析构函数可以由对象显式调用。
- 15. 当对象按值传递给函数或从函数按值返回时，会调用拷贝构造函数。

![](img/c847567204fa5bd1eb37c1263c328704_351_0.png)

### A. 判断题：

- 1. 构造函数可以被继承。
- 2. 我们可以将构造函数设为内联。
- 3. 不接受参数的构造函数称为无操作构造函数。
- 4. 类构造函数 demo 不能以 demo 作为参数。
- 5. 构造函数可以被重载。
- 6. 析构函数不能有参数。
- 7. 构造函数可以是私有的。
- 8. 析构函数和构造函数是可对 const 对象调用的唯一成员函数。
- 9. 每个类只能有一个构造函数。
- 10. 在类中声明构造函数和析构函数是强制性的。

### B. 回答以下问题：

- 1. 构造函数重载与函数重载有什么区别？
- 2. 什么是拷贝构造函数？为什么要将对象按引用传递给拷贝构造函数？
- 3. 在什么条件下会调用拷贝构造函数？
- 4. 构造函数中可以有默认参数吗？
- 5. 什么是对象的动态初始化？
- 6. 什么是动态析构函数？你有动态析构函数吗？
- 7. 为什么要将对象按引用传递到拷贝构造函数中？
- 8. C++ 默认为类提供哪两种不同类型的构造函数？
- 9. 什么是默认构造函数或无操作构造函数？
- 10. 你对构造函数的隐式调用和显式调用有什么理解？
- 11. 什么是析构函数？

### C. 脑力训练：

- 1. 定义一个名为 time 的类，它为小时、分钟和秒分别拥有独立的 int 数据成员。一个构造函数应将此数据初始化为 0，另一个构造函数应将它们初始化为固定值。编写一个成员函数以 12:28:34 格式显示时间。另一个成员函数应将作为参数传递的两个 time 类型对象相加。
- 2. 编写一个程序，声明同名的全局对象和局部对象。使用这两个对象访问成员函数。
- 3. 定义一个名为 Queue 的类，用于存储 int 类型数据，并提供在队列一端插入元素、从另一端删除元素的功能，以支持队列数据结构。包含默认构造函数、析构函数以及常规的队列操作：insert()、remove()、isempty() 和 isfull()。使用数组实现。
- 4. 定义一个整数 N×N 方阵类。定义必要的构造函数/析构函数和其他成员。编写一个程序来查找矩阵的迹（对角线元素之和）。

## 使用运算符重载

### 8.1 简介

运算符重载是指将一个运算符重载用于多种不同目的。例如，二元 + 可用于添加两个整数、两个浮点数、两个结构体变量、两个联合体变量或两个类对象。使用运算符重载使我们无法区分内置数据类型和用户定义的数据类型。这是 C++ 的一个强大而迷人的特性，它为内置标准运算符（如 +、-、*、/、>、<、<=、>= 等）赋予了额外含义。让我们先看一个小例子，让你了解运算符重载的概念，更多概念将在后面构建。

```
/*PROG 8.1 DEMO OF OPERATOR OVERLOADING, ADDING INTEGER TO OBJECT*/
#include<iostream.h>

class demo_op1
{
 private :
 int num;
 public :
 void input( )
 {
 cout << "Enter the number" << endl;
 cin >> num;
 }
 void operator +(int x)
{
   num = num + x;
}
void show( )
{
   cout << "The num is " << num << endl;
}
};
void main ()
{
   demo_op1 d1;
   d1.input ();
   d1.show ();
   int x;
   cout << "Enter the value you want to add\n";
   cin >> x;
   d1 + x;
   d1.show ();
}
```

输出：
Enter the number
123
The num is 123
Enter the value you want to add
14
The num is 137

解释：重载运算符并编写新重载运算符函数的语法如下：

```
return_type operator operator (arguments)
{
   Statements;
   Statements;
   Statements;
}
```

第一个单词 operator 是关键字，必须指定。第二个单词 operator 表示我们想要重载的运算符，即赋予其新含义。它可以是 +、-、=、==、>、< 等。稍后我会告诉你哪些运算符不能重载。在程序中，我们重载了如下的 + 运算符：

![](img/c847567204fa5bd1eb37c1263c328704_355_0.png)

它接受一个 int 类型的参数，由于返回类型为 void，因此不返回任何内容。在函数内部，我们将 x 的值加到对象的 num 上。现在看看此函数如何从 main 中调用。

语句 d1+x; 最初被解释为 d1.operator +(x)；每当编译器看到与用户定义数据类型变量（此处为对象）一起使用的 +、-、*、/、++、-- 等运算符时，它会检查该运算符是否在类中被重载。如果没有，则会报错；否则，它会调用相应的重载运算符函数。由于运算符函数是类的成员函数，我们需要一个对象来调用该函数，因此在表达式中使用的重载运算符前面始终有一个对象。要传递的参数被指定为重载运算符的右操作数。在这里，语句 d1+x; 的总体效果是调用运算符函数 operator + 并将 x 作为参数传递给它。编写 d1+x 来将整数 x 添加到对象 d1 中，是不是很方便？

### 8.2 与二元运算符的运算符重载

当使用作为类成员函数的运算符函数重载二元运算符时，左操作数必须是类的对象，右操作数可以是内置类型或用户定义类型。使用友元函数的另一种方法将在后面讨论。我们将展示大量重载二元运算符的程序。

```
/*PROG 8.2 OVERLOADING BINARY + WITH CLASS OBJECTS AS ARGUMENT VER 1*/
#include <iostream.h>
#include <conio.h>
class demo_sum
{
private :
int num;
static int count;
public :
void input( )
{



```cpp
cout << "Enter the number for" << "Object" << ++count << "\n";
cin >> num;
}
void operator +(demo_sum temp)
{
int x;
x = num + temp.num;
cout << "Sum of two is " << x << endl;
}
void show()
{
cout << "The num is " << num << endl;
}
};
int demo_sum::count;
void main()
{
clrscr();
demo_sum d1,d2;
d1.input();
d1.show();
d2.input();
d2.show();
d1 + d2;
getch();
}
```

输出：
Enter the number forObject1
23
The num is23
Enter the number forObject2
45
The num is45
Sum of two is 68

## 解释：该函数

```cpp
void operator + (demo_sum temp)
{
    int x;
    x= num + temp.num;
    cout << "sum of two is " << x << endl;
}
```

重载二元 + 运算符，并接受 demo_sum 类类型的参数。在 main 中，语句 d1+d2; 在内部被解释为 d1.operator + (d2)，即 d1 调用该函数并将 d2 作为参数传递给这个重载的二元 + 运算符函数。在函数内部，num 属于对象 d1（调用函数的对象的成员可以在函数内部直接使用，无需使用对象名加点运算符，涉及 this 指针的其他语法将在后面讨论），而 d2 被复制到 temp 对象，因此 temp.num 是 d2.num 的副本。该函数计算和并显示它。

### 程序 8.3 使用类对象作为参数重载二元 + 运算符 版本 2

```cpp
#include <iostream.h>
#include <conio.h>
class demo_sum
{
    private :
        int num;
        static int count;
    public :
        void input( )
        {
            cout << "Enter the number for object" << ++count << "\n";
            cin >> num;
        }
    int operator + (demo_sum temp)
    {
        return (num + temp.num);
    }
    void show( )
    {
        cout << "The num is " << num << endl;
    }
};
int demo_sum::count;
```

```cpp
void main()
{
 clrscr();
 demo_sum d1,d2;
 d1.input();
 d2.input();
 d1.show();
 d2.show();
 int sum=d1+d2;
 cout<<"The sum of two object's num is "<<sum<<endl;
 getch();
}
```

输出：
Enter the number for object1
23
Enter the number for object2
56
The num is 23
The num is 56
The sum of two object's num is 79

## 解释：该程序与前一个程序类似，但不同之处在于，我们没有在运算符函数内部显示和，而是从函数返回和。该函数

```cpp
int operator + (demo_sum temp)
{
 return (num + temp.num);
}
```

重载二元 + 运算符，并接受 demo_sum 类型的参数。在函数中，它计算两个对象 num 的和并返回它，这就是为什么该函数的返回类型是 int。

### 程序 8.4 使用类对象作为参数并返回对象重载二元 + 运算符

```cpp
#include <iostream.h>
#include <conio.h>
class demo_sum
{
 private :
 int num;
 static int count;
public :
void input()
{
cout<< " Enter the number for object"<< ++count << endl;
cin >> num;
}
demo_sum operator +(demo_sum temp)
{
demo_sum t;
t.num = num + temp.num;
return t;
}
void show()
{
cout << "The num is " << num << endl;
}
};
int demo_sum::count;
void main()
{
clrscr();
demo_sum d1,d2,d3,d4;
d1.input();
d2.input();
d3.input();
d1.show();
d2.show();
d3.show();
d4=d1+d2+d3;
d4.show();
getch();
}
```

输出：
Enter the number for object1
15
Enter the number for object2
16
Enter the number for object3
18
The num is 15
The num is 16
The num is 18
The num is 49

## 解释：该函数

```cpp
demo_sum operator + (demo_sum temp)
{
    demo_sum t;
    t.num = num+temp.num;
    return t;
}
```

重载二元 + 运算符，它接受一个 demo_sum 类型的参数并返回一个 demo_sum 类型的对象。从重载运算符函数返回对象允许我们编写类似 d4 = d1 + d2 + d3 + d4 的表达式。看看这个表达式是如何求值的。在确定先求值哪个子表达式时，遵循通常的优先级和结合性规则。这里只有 + 运算符，因此求值将从左到右进行。

最初 d1+d2 将被求值，在内部被解释为 d1.operator + (d2)。在函数中，创建一个新的临时对象 t，其数据成员 num 包含对象 d1 和 d2 的 num 之和，即 31。对象 t 将被返回，假设它是 obj（假设的名称），当返回时，表达式 d4 = d1 + d2 + d3 变为 d4 = obj + d3，这意味着 obj 调用运算符函数 + 并将 d3 作为参数传递。在函数内部，再次计算对象 obj 和 d3 的 num 之和，结果为 31+18，并存储在临时对象 t 的 num 中。最后，该对象将被返回，我们的表达式 d4 = obj + d3 变为 d4 = t，这将 num 复制到 d4 的 num 中。

### 程序 8.5 在同一程序中重载 + 和 – 运算符

```cpp
#include <iostream.h>
#include <conio.h>
class demo_sum_sub
{
    private :
    int num;
    static int count1,count2;
    public :
    void input()
    {
    cout << "Enter the number for object" << ++count1 << endl;
    cin >> num;
    }
demo_sum_sub operator +(demo_sum_sub temp)
{
    demo_sum_sub t;
    t.num=num+temp.num;
    return t;
}
demo_sum_sub operator -(demo_sum_sub temp)
{
    demo_sum_sub t;
    t.num=num-temp.num;
    return t;
}
void show( )
{
    cout << "The num for object" << ++count2 << "is" << num << endl;
}
};
int demo_sum_sub::count1;
int demo_sum_sub::count2;
void main()
{
    clrscr();
    demo_sum_sub d1,d2,d3,d4;
    d1.input();
    d2.input();
    d3.input();
    d1.show();
    d2.show();
    d3.show();
    d4=d1+d2 - d3;
    d4.show();
    getch();
}
```

**输出：**
Enter the number for object1
30
Enter the number for object2
40
Enter the number for object3
35
The num for object1is30
The num for object2is40
The num for object3is35
The num for object4is35

## 解释：该程序与前一个程序类似，但我们同时重载了二元 – 运算符和二元 + 运算符。由于 + 和 – 的优先级相同，它们从左到右求值。因此首先求值 d1+d2，其中 d1 调用重载的 + 运算符函数并将 d2 作为参数传递。假设返回的对象是 temp，然后求值 temp – d3，其中 temp 调用重载的二元 – 运算符函数并将 d3 作为参数传递。最终返回的对象；再次假设 obj 被赋值给 d4。

### 程序 8.6 在一个程序中重载 +、-、* 和 / 运算符

```cpp
#include <iostream.h>
#include <conio.h>
#include <stdlib.h>
class demo_exp
{
    private :
        float num;
        static int count1, count2;
    public :
        void input( )
        {
            cout << "Enter the number for object" << ++count1 << endl;
            cin >> num;
        }
demo_exp operator *(demo_exp temp)
{
    demo_exp t;
    t.num = num*temp.num;
    return t;
}
demo_exp operator +(demo_exp temp)
{
    demo_exp t;
    t.num = num + temp.num;
    return t;
}
demo_exp operator -(demo_exp temp)
{
    demo_exp t;
    t.num = num - temp.num;
    return t;
}
demo_exp operator /(demo_exp temp)
{
    demo_exp t;
    if(temp.num)
    t.num = num / temp.num;
    else
    {
    cout << "Division by zero is not allowed" << endl;
    exit(0);
    }
    return t;
}
void show()
{
cout << "The sum for object" << ++count2 << "is" << num << endl;
}
};
int demo_exp::count1;
int demo_exp::count2;
void main()
{
clrscr();
demo_exp d1,d2,d3,d4,d5;
d1.input();
d2.input();
d3.input();
d4.input();
d1.show();
d2.show();
d3.show();
d4.show();
d5=d1+d2*d3/d1-d4;
d5.show();
getch();
}
```

输出：
Enter the number for object1
12
Enter the number for object2
13
Enter the number for object3
14
Enter the number for object4
15
The sum for object1is12
The sum for object2is13
The sum for object3is14
The sum for object4is15
The sum for object5is12.166668

## 解释：我们重载了所有 4 个二元运算，即 +、-、* 和 / 。你可以检查，所有重载运算函数的代码都相同，只是运算符符号不同。在除法运算符函数中，我们检查了分母是否非零。请注意，重载运算符不会改变其继承的含义、优先级和结合性。因此，表达式 d5 = d1 + d2 * d3 / d1 - d4 ; 的求值方式为（假设对象的 num 值如程序输出所示）：
由于 * 和 / 的优先级高于 + 和 -，并且在相同优先级下 * 和 / 从左到右求值，因此首先求值 d2 * d3，如前所述，它在内部被解释为 d2.operator * (d3)。假设返回的对象为 temp1，其 num 值为 96（因为 8 * 12 = 96），表达式变为 d5 = d1 + temp1 / d1 - d4。现在将求值 temp1 / d1，其中 temp1 调用函数 operator / 并将 d1 作为参数发送。假设返回的对象为 temp2，其 num 值为 19.2（因为 96 / 5 = 19.2），表达式变为 d5 = d1 + temp2 - d4。由于 + 和 - 的优先级相同，表达式将从左到右求值，因此接下来求值 d1 + temp2，其中 d1 调用运算符函数 + 并将 temp2 作为参数发送。假设返回的对象为 temp3，其 num 值为 24.2（因为 19.2 + 5 = 24.2），表达式变为 d5 = temp3 - d4 。现在 temp3 调用运算符函数 – 并将 d4 作为参数发送。假设返回的对象为 temp4，其 num 值为 15.2（因为 24.2 - 9），表达式变为 d5 = temp4，num 的值将被赋给对象 d5 的 num。

### 程序 8.7 重载 > 运算符

```cpp
#include <iostream.h>
#include <conio.h>
class emp
{
private :
int sal;
```





```cpp
public :
emp(int s)
{
    sal = s;
}
void operator>(emp temp)
{
    if(sal > temp.sal)
        cout << "First employee's salary is higher" << endl;
    else
        cout << "Second employee's salary is higher" << endl;
}
void show( )
{
    cout << "Salary is " << sal << endl;
}
};
void main( )
{
    clrscr( );
    emp e1 = emp(12545);
    emp e2 = emp(13458);
    e1.show( );
    e2.show( );
    e1 > e2;
    getch( );
}
OUTPUT :
Salary is 12545
Salary is 13458
Second employee's salary is higher
```

说明：在本程序中，我们重载了大于运算符 >，用于比较员工的薪水。语句 e1>e2 在内部被解释为 e1.operator > (e2)，即 e1 调用运算符函数 > 并将 e2 作为参数传递。在运算符函数中，比较两个对象 e1 和 e2 的薪水，并相应地显示结果。

### 8.3 重载赋值运算符 (=)

如果我们希望在简单地将一个对象的数据成员复制到另一个对象之外做一些额外工作，可以重载赋值运算符。两个对象的简单复制可以通过 d2=d1 完成。我们也可以为此使用拷贝构造函数，在本节中我们也在重载 = 运算符。那么这三者之间有什么区别呢？理解这个概念很重要，因此我们专门用了本章的一部分来讲解。请参考下面的程序：

```cpp
/*PROG 8.8 OVERLOADING = OPERATOR*/
#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo(int n)
    {
        num = n;
    }
    demo() {}
    void operator -(demo temp)
    {
        num = temp.num;
        cout << "hello from -" << endl;
    }
    void show( )
    {
        cout << "num=" << num << endl;
    }
};
void main( )
{
    clrscr( );
    demo d1(20);
    demo d2 = d1;
    d1.show( );
    d2.show( );
    getch( );
}
OUTPUT :
num = 20
num = 20
```

说明：我们已经学习过，语句 demo d2=d1 会调用拷贝构造函数。但在本程序中没有拷贝构造函数。编译器为上述运算 demo d2=d1 提供了默认的拷贝构造函数。你也可以查看程序的输出，重载的赋值运算符函数并未被调用。

现在在程序中添加一个拷贝构造函数，如下所示：

```cpp
demo (demo d1)
{
    num = d1.num;
    cout << "hello" << endl;
}
```

再次运行程序，这次会调用我们自己的构造函数。输出将如下：

```cpp
hello
num= 20
num= 20
```

现在将 `demo d2=d1;` 改为 `demo d2; d2=d1;`，这次 `d2=d1` 将以 `d1.operator = (d2)` 的形式调用重载的运算符函数。现在如果你移除了重载的 operator = 函数，执行 `d1=d1` 时，编译器会直接将 `d1` 的成员逐个复制到 `d2`，而不会调用拷贝构造函数。

### 8.4 重载一元运算符

与重载二元运算符类似，我们可以重载一元运算符 -、前置和后置 ++、前置和后置 – 以及一元运算符 +。在使用类的成员函数重载二元运算符时，左操作数负责调用运算符函数，右操作数作为参数传递。对于一元运算符，只有一个操作数，该操作数本身调用重载的运算符函数。没有任何内容作为参数传递给函数。其一般语法如下（在类中定义）。

```cpp
return_type operator op ()
{
    // function code;
}
```

例如，重载一元运算符 – 时，我们将编写：

```cpp
demo operator - ()
{
    demo temp;
    temp.num = -num;
    return temp;
}
```

其用法如下：

```cpp
d1 = -d; // equivalent to d1 = d.operator - ( );
```

请参阅以下几个示例程序：

```cpp
/*PROG 8.9 OVERLOADING ++ VER 1*/

#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo() {}
    demo(int x)
    {
        num = x;
    }
    demo operator ++()
    {
        demo temp;
        temp.num = num;
        num++;
        return temp;
    }
    void show(char *s)
    {
        cout << "num of object" << s << "=" << num << endl;
    }
};
void main()
{
    clrscr();
    demo d1(20), d2;
    d2 = d1++;
    d1.show("d1");
    d2.show("d2");
    getch();
}
```

OUTPUT :
num of object d1 = 21
num of object d2 = 20

说明：运算符函数

```cpp
demo operator ++ ()
{
    demo temp;
    temp.num = num;
    num++;
    return temp;
}
```

重载了一元后置 ++ 运算符。在 main 中，表达式 d2 = d1++ 等价于 d2 = d1.operator ++ ( )。在二元运算符中，运算符左侧的操作数负责调用运算符函数，右侧操作数作为参数传递给函数。但在一元运算符中，只有一个操作数，它调用运算符函数且不发送任何参数。在重载的 ++ 函数中，创建了一个临时对象 temp，该 temp 对象的 num 从调用函数的对象（此处为对象 d1）的 num 获取值。在下一条语句中，num 被递增，并返回 temp，该值被赋给 d1。我们只是遵循了后置 ++ 运算符的正常工作方式，即先赋值 d1 的值，然后递增，就像 d1 是一个整数一样。这一切都是通过重载 ++ 实现的。

```cpp
/* PROG 8.10 OVERLOADING ++ VER 2 */
#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo( )
    {
    }
    demo(int x)
    {
        num = x;
    }
    demo operator ++ ( )
    {
        demo temp;
        num++;
        temp.num = num;
        return temp;
    }
    void show(char *s)
    {
        cout << "NUM OF OBJECT" << s << " :-" << num << endl;
    }
};
void main( )
{
    clrscr( );
    demo d1(30), d2;
    d2 = ++ d1;
    d1.show("d1");
    d2.show("d2");
    getch( );
}
OUTPUT :
NUM OF OBJECT d1 := 31
NUM OF OBJECT d2 := 31
```

说明：该程序与前一个程序几乎相同，只有细微差别。在本程序中，我们重载了前置 ++ 运算符。因此，在 operator ++ 函数中，先递增 num，然后将其赋给临时对象的 num。结果，d1 和 d2 的 num 都得到值 31。

请注意，在前一个程序中，如果你写 d2 = ++d1，则会再次调用同一个 operator ++ 函数。那么编译器如何区分重载的前置 ++ 和后置 ++ 运算符呢。

请参阅下一个示例程序：

```cpp
/* PROG 8.11 OVERLOADING PRE ++ AND POST ++ IN THE SAME PROGRAM */
#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
    public :
    demo() {}
    demo (int x)
    {
        num = x;
    }
    demo operator ++ (int)
    {
        demo temp;
        temp.num = num;
        num ++;
        return temp;
    }
    demo operator ++ ()
    {
        demo temp;
        num ++;
        temp.num = num;
        return temp;
    }
    void show(char *s)
    {
        cout << "NUM OF OBJECT" << s << " = " << num << endl;
    }
};
void main ()
{
    clrscr ();
    demo d1(30), d2, d3;
    d2 = d1++;
    d3 = ++d1;
    d1.show("d1");
    d2.show("d2");
    d3.show("d3");
    getch();
}
OUTPUT :
NUM OF OBJECT d1 = 32
NUM OF OBJECT d2 = 30
NUM OF OBJECT d3 = 32
```

说明：为了区分重载的前置和后置 ++，一个 int 类型的参数会被传递给重载的后置 ++ 运算符函数。这个 int 参数除了帮助编译器在隐式调用该运算符函数时区分前置和后置 ++ 运算符函数外，没有其他用途。在 main 中，当执行 d2 = d1++ 时，会调用后置 ++ 运算符函数；而在 d3 = ++d1; 的情况下，会调用前置 ++ 运算符函数。

```cpp
/* PROG 8.12 OVERLOADING UNARY - OPERATOR VER 1 */
#include <iostream.h>
#include <conio.h>

class demo
{
    int num;
public :
    demo(int x)
    {
        num = x;
    }
    void operator -()
    {
        num = -num;
    }
    void show()
    {
        cout << "num = " << num << endl;
    }
};
void main()
{
    clrscr();
    demo d1(10);
    cout << "<Before> " << endl;
    d1.show();
    -d1;
    cout << "<After> " << endl;
    d1.show();
    getch();
}
```

OUTPUT :
Before
num = 10
After
num = -10

说明：在 main 中，语句 -d1 等价于 d1.operator - ( )。对象 d1 的 num 初始值为 10。当执行 -d1 时，会调用重载的 - 运算符函数，该函数会反转 num 的符号。这就是一元减运算符的工作方式。请注意，没有参数传递给函数。该函数仅由对象 d1 调用。

```cpp
/* PROG 8.13 OVERLOADING UNARY - OPERATOR VER 2 */

#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo() { }
    demo(int x)
    {
        num = x;
    }
    demo operator - ()
    {
        demo temp;
        temp.num = -num;
        return temp;
    }
    void show(char *s)
    {
        cout << "\n Num of object" << s << " = " << num << endl;
    }
};
void main()
{
    demo d1(100), d2;
    d2 = -d1;
    d1.show("d1");
    d2.show("d2");
}
```





getch();
}

输出：
Num of object d1 = 100
Num of object d2 = -100

说明：该程序与之前的程序类似，区别在于重载的运算符函数——该函数返回一个 demo 类类型的对象。在 main 中，当执行 d2 = -d1 时，它在内部变为 d2 = d1.operator-() ；在函数中创建一个临时对象，并将 num 的符号反转后赋值给 temp 的 num。这个临时对象被返回给 d2，因为 d1 的 num 是 100，所以 d2 中的 num 为 -100。

```cpp
/* PROG 8.14 OVERLOADING UNARY + OPERATOR VER 1 */
#include <iostream.h>
#include <conio.h>

class demo
{
int num;
public :
demo(int x)
{
num = x;
}
void operator +( )
{
num = num > 0 ? num : -num;
}
void show( )
{
cout << " num = " << num << endl;
}
};

void main( )
{
clrscr( );
demo d1(100);
cout << "Before" << endl;
d1.show( );
+d1;
```

```cpp
cout << "After" << endl;
d1.show();
getch();
}
```

输出：
Before
num = -100
After
num = 100

说明：实际上，一元 + 没有任何实际用途，即编写 +x 不会影响 x 的值。但在本程序中，我们重载了一元运算符来使数字变为正数，即充当一个查找数字绝对值的函数。在 main 中，+d1 等同于 d1.operator + ()，它调用 operator + 函数并检查 num 的值。如果是正数，则不更改；如果是负数，则将其变为正数。

```cpp
/* PROG 8.15 OVERLOADING UNARY + OPERATOR VER 2 */

#include <iostream.h>
#include <conio.h>

class demo
{
int dx, dy;
public :
demo(int x, int y)
{
dx = x;
dy = y;
}
void operator + ()
{
dx = dx > 0 ? dx : -dx;
dy = dy > 0 ? dy : -dy;
}
void show( )
{
cout << "dx=" << dx << endl;
cout << "dy=" << dy << endl;
}
};
```

```cpp
void main( )
{
 clrscr( );
 demo d1(10,20);
 cout << "Before" << endl;
 d1.show( );
 +d1;
 cout << "After" << endl;
 d1.show( );
 getch( );
}
```

输出：
Before
dx=-10
dy=20
After
dx=10
dy=20

说明：该程序与前一个程序相同，但我们使用了两个数据成员而不是一个。

```cpp
/* PROG 8.16 OVERLOADING INDIRECTION OPERATOR '**' */
#include <iostream.h>
#include <conio.h>
class demo
{
 int num;
public :
 demo(int x)
 {
 num = x;
 }
 int operator*()
 {
```

```cpp
return num;
}
};

void main( )
{
clrscr( );

demo d1(100);
cout << "Value of Object d1 = " << *d1 << endl;
getch( );
}
```

输出：
Value of Object d1 = 100

说明：

作为二元运算符的 '*' 被称为乘法运算符，但在指针方面它被称为间接运算符。重载间接运算符可以使对象看起来像指针。在 main 中，d1 是一个对象，但 * d1 使其看起来像指针。实际上，它作为 d.operator *() 调用 operator *，该函数返回 num 的值。

### 8.5 使用友元函数进行重载

在迄今为止看到的程序中，我们通过编写重载函数来重载多个运算符。所有函数都是类的一部分，但我们也可以使用友元函数重载除少数运算符（稍后讨论）之外的所有运算符。例如，要重载二元 +，我们将函数声明为类成员函数，如下所示：

```cpp
demo operator + (demo A)
```

在 main 中，我们编写 d1+d2。由于运算符函数是类的成员函数，左侧操作数必须是类的对象。这是必须的，因为在内部 d1+d2 被视为 d1.operator + (d2)。

要使用友元编写相同的函数

```cpp
friend demo operator + (demo A, demo B);
```

友元函数不是类的成员函数，因此不能使用类的对象来调用它。因此，在使用友元重载二元 + 的情况下，d1+d2 被解释为 operator + (d1, d2)。也就是说，没有对象或操作数调用该函数，两个操作数都作为参数传递。

**注意：** 在使用类重载二元运算符时传递一个参数，而使用友元重载时传递两个参数。

现在考虑使用类重载一元 ++ 运算符的情况。

```cpp
demo operator ++ ();
```

在 main 中，当我们编写 d2=d1++ 时，它在内部等同于 d2=d1.operator ++ () ；

使用友元重载的相同运算符 ++ 可以写成：

```cpp
friend demo operator ++ (demo d);
```

并且 d2 = d1++ 等同于 d2 = operator ++ (d1)。

注意：在使用类重载一元运算符时不传递参数，而使用友元重载时传递一个参数。

既然我们已经了解到友元函数可用于重载运算符，那么问题就出现了：当我们可以使用类成员函数形式的运算符函数来重载运算符时，为什么还需要它们？答案是，对于 d1 + d2、d1 + 20、d1 * 3 等表达式，类运算符函数可以工作，但对于 20 + d1、10 * d1 等表达式，类运算符函数将无法工作，因为左操作数必须是类的对象。在这种情况下，我们可以使用友元函数。

```cpp
/*PROG 8.17 OVERLOADING BINARY + OPERATOR USING FRIEND VER 1*/
#include <iostream.h>
#include <conio.h>
class demo
{
int num;
public :
demo() {}
demo(int x)
{
num = x;
}
friend demo operator +(demo, int);
void show(char *s)
{
cout << "\n num of object " << s << " = " << num << endl;
}
};
demo operator +(demo T, int x)
{
demo temp;
temp.num = T.num + x;
return temp;
}
```

```cpp
void main()
{
    clrscr();
    demo d1(100), d2;
    d2 = d1 + 50;
    d1.show("d1");
    d2.show("d2");
    getch();
}
```

输出：
num of object d1 = 100
num of object d2 = 150

说明：声明 friend demo operator + (demo, int); 告诉编译器，operator + 是类的友元函数，它接受两个参数：一个是 demo 类类型，第二个是 int。在 main 中，当执行 d2 = d1 + 50 时，它被解释为 d2 = operator + (d1, 50)。这会调用 operator + 并按值传递 d1 和 50。在函数内部创建一个临时对象，用于求 T.num 的和。该对象被返回到 main 并赋值给 d2。

重载的 + 函数也可以作为类的成员函数编写。

```cpp
/*PROG 8.18 OVERLOADING BINARY + OPERATOR USING FRIEND VER 2*/
#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo( ){}
    demo(int x)
    {
        num = x;
    }
    friend demo operator *(int,demo);
    void show(char *s)
    {
        cout << "\n num of object " << s << " = " << num << endl;
    }
};
```

```cpp
demo operator *(int x, demo T)
{
    demo temp;
    temp.num = x * T.num;
    return temp;
}
void main( )
{
    clrscr( );
    demo d1(200), d2;
    d2 = 10 * d1;
    d1.show("of object d1");
    d2.show("of object d2");
    getch( );
}
```

输出：
num of object d1 = 200
num of object d2 = 200

说明：在 main 中，当执行 d2=10*d1 时，它被解释为 operator*( 10, d1)，编译器会搜索一个接受两个参数的重载 * 函数：一个是 int，另一个是 demo 类类型的对象。由于我们已重载 * 运算符函数，因此会调用该函数。在函数内部创建一个临时对象，temp.num 包含 10 和 d1.num 的乘积。该对象被返回并赋值给 d2。

```cpp
/* PROG 8.19 OVERLOADING UNARY OPERATOR - USING FRIEND VER 1 */
#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo( ){}
    demo(int x)
    {
        num = x;
    }
    friend demo operator -(demo d)
    {
```

```cpp
demo temp;
temp.num = -d.num;
return temp;
}

void show(char *s)
{
    cout << "num of object " << s << " = " << num << endl;
}

};

void main( )
{
    clrscr( );
    demo d1(100), d2;
    d2 = -d1;
    d1.show("d1");
    d2.show("d2");
    getch( );
}
```

输出：
num of object d1 = 100
num of object d2 = -100

说明：该程序与我们之前创建的程序类似，但在这里我们使用友元函数重载了一元运算符 –。请将此程序与将 – 重载为类成员函数的其他程序进行比较。

```cpp
/*PROG 8.20 OVERLOADING UNARY - USING FRIEND AND BINARY + USING CLASS */
#include <iostream.h>
#include <conio.h>

class demo
{
    int num;
public :
    demo( ){}
    demo(int x)
    {
        num = x;
    }
```





```cpp
friend demo operator -(demo d)
{
    demo temp;
    temp.num = -d.num;
    return temp;
}
demo operator +(demo d)
{
    demo A;
    A.num = num + d.num;
    return A;
}
void show(char *s)
{
    cout << "\nnum of object " << s << " = " << num << endl;
}
};
void main()
{
    clrscr();
    demo d1(100),d2(200), d3;
    d3 = -d1 + d2;
    d1.show("d1");
    d2.show("d2");
    d3.show("d3");
    getch();
}
```

## 输出

num of object d1 = 100
num of object d2 = 200
num of object d3 = 100

## 解释

一元运算符 – 的优先级高于二元运算符 +，因此在表达式 –d1 + d2 中，d1 调用 operator -，该运算符返回一个临时对象 A，其 num 为 -100。接着，这个 A 对象以如下方式调用 demo 类的重载二元 + 运算符函数，并将 d2 作为参数传递：A.operator + (d2)。在 operator + 函数中，计算 temp 和 d2 的 num 之和，并将其赋给临时对象 A 的 num，然后返回该对象。

```cpp
/* PROG 8.21 OVERLOADING >> AND << OPERATOR USING FRIEND VER 1 */
#include <iostream.h>
#include <conio.h>
class demo
{
int dx, dy;
public :
friend void operator <<(ostream &, demo &);
friend void operator >>(istream &, demo &);
};
void operator <<(ostream & mycout, demo & d)
{
mycout << "dx = " << d.dx << " dy = " << d.dy << endl;
}
void operator >>(istream & mycin, demo & d)
{
mycin >> d.dx >> d.dy;
}
void main( )
{
demo d;
clrscr( );
cout << "Enter the two numbers" << endl;
cin >> d;
cout << "You entered" << endl;
cout << d;
getch( );
}
```

## 输出

Enter the two numbers
40, 70
You entered
dx = 40 dy = 70

## 解释

对象 cout 被视为 ostream 类型的对象，cin 是 istream 类型的对象。运算符 >> 和 << 在内部已对所有基本数据类型重载，因此当你编写 cout<<40; 时，内部将其视为 cout.operator <<(40)。同样，当编写 cin>>x 时，将其视为 cin.operator >>(x)。这些运算符的问题在于它们仅针对基本数据类型重载。它们未针对使用 cin 输入类对象或使用 cout 显示类对象进行重载。为此，在程序中我们使用友元重载了 >> 和 << 运算符。

这两个运算符已按如下方式重载：

```cpp
friend void operator << (ostream &, demo &);
friend void operator >> (istream &, demo &);
```

在 main 函数中，我们编写了 cin >> d，其中 d 是 demo 类的对象。当编译器看到上述输入语句时，它会查找一个重载的 >> 运算符函数，该函数接受两个参数：一个是 ostream 类型，另一个是 demo 类类型。找到后，它会调用 operator >> 函数，并按引用传递 cout 和 d。在函数 >> 内部，输入值被读入 dx 和 dy。同样，当执行 cout<<d 时，会调用重载的 operator << 函数，用于显示 dx 和 dy 的值。

你可以注意到，借助重载 >> 和 <<，我们能够将对象视为内置数据类型，并分别使用 cin 和 cout 读取和写入对象。

上述重载的 >> 和 << 函数的问题是，我们无法读取或写入多个对象，例如 cin>>d1>>d2 和 cout<<d1<<d2。这是因为函数的返回类型为 void。要实现上述功能，请参阅下面给出的下一个程序。

```cpp
/* PROG 8.22 OVERLOADING >> AND << OPERATOR USING FRIEND VER 2 */
#include <iostream.h>
#include <conio.h>
class demo
{
 char name[25];
 public :
 friend ostream & operator <<(ostream &, demo &);
 friend istream & operator >>(istream &, demo &);
};
ostream & operator <<(ostream & mycout, demo & d)
{
 mycout<<"name = "<<d.name<<endl;
 return mycout;
}
istream & operator >>(istream & mycin, demo & d)
{
 mycin>>d.name;
 return mycin;
}
void main( )
{
 demo d1,d2;
 clrscr( );
 cout<<"Enter two name"<<endl;
 cin >> d1 >> d2;
 cout << "You have entered" << endl;
 cout << d1 << d2 << endl;
 getch();
}
```

## 输出

Enter two name
Hari
Mohan
You have entered
name = Hari
name = Mohan

## 解释

在此，我们修改了重载的运算符函数 >> 和 <<，使 << 返回 ostream 的引用，>> 返回 istream 的引用。在 main 函数中，当我们编写 cin>>d1>>d2 时，它被调用为 operator>> (cin, d1)。在函数 >> 中，在为对象 d1 获取数据值后，函数返回 cin 的引用，该引用用于调用第二个对象 d2。假设返回的引用是 cin，则函数再次被调用为 operator>> (cin, d2)。同样的假设也适用于 cout<<d1<<d2。

```cpp
/* PROG 8.23 OVERLOADING SUBSCRIPT OPERATOR */
#include <iostream.h>
#include <conio.h>
class demo
{
int *p;
public :
demo()
{
p=new int [5];
for(int i=0; i<5; i++)
p[i]=i+1;
}
int operator [] (int x)
{
return p[x];
}
};

void main()
{
    demo d;
    clrscr();
    for(int i=0; i<5;i++)
    {
        cout<<d[i]<<' ';
    }
    getch();
}
```

## 输出

1 2 3 4 5

## 解释

表达式 d[i] 在内部被解释为 d.operator [](x)。在 for 循环的每次迭代中，我们调用重载的运算符函数 [ ] 并传递 'i' 的值，该函数返回相应的数组元素。尽管 d 不是数组，但通过重载 [ ] 下标运算符，我们使其表现得像数组一样。

```cpp
/*PROG 8.24 OVERLOADING COMMA (,)OPERATOR */

#include <iostream.h>
#include <conio.h>
class demo
{
    int x;
public :
    demo()
    {
    }
    demo(int p)
    {
        x=p;
    }
    demo operator,(demo d)
    {
        demo temp;
        temp.x=x;
        return temp;
    }
    void show()
    {
        cout<<"x="<<x<<endl;
    }
};

void main( )
{
    clrscr( );
    demo d1(30), d2(50), d3(70), d4;
    d4=(d1,d2,d3);
    d1.show( );
    d2.show( );
    d3.show( );
    d4.show( );
    getch( );
}
```

## 输出

x = 30
x = 50
x = 70
x = 30

## 解释

在上述代码中，逗号 ( , ) 运算符已被重载。在逗号运算符的默认工作方式中，处理是从左到右进行的，最右侧的操作数成为逗号运算符的结果。因此，最初 d1 会调用逗号运算符，并将 d2 作为参数发送，如 d1.operator,( d2)。当从运算符函数返回临时对象时，它会再次调用重载函数，这次将 d3 作为参数发送。最终返回的对象将被赋给 d4，该对象将是 d3。

```cpp
/* PROG 8.25 DEMO OF OVERLOADING -> OPERATOR */
#include <iostream.h>
#include <conio.h>
#include <string.h>
class demo
{
public :
demo* operator ->( )
{
return this;
}
char str[20];
};

void main( )
{
    demo d;
    clrscr();
    strcpy(d.str,"MPSTME");
    cout<<d.str<<endl;
    strcpy(d.str,"NMIMS University");
    cout<<d.str<<endl;
    getch( );
}
```

## 输出

MPSTME
NMIMS University

## 解释

运算符 -> 允许我们将对象视为指针。在重载时，它被视为一元运算符。重载的 -> 运算符必须返回当前对象的地址。下一个表达式 d->str 在内部被视为：

```cpp
(d.operator -> () ) str
```

```cpp
/* PROG 8.26 OVERLOADING OF FUNCTION CALL ( ) OPERATOR */

#include <iostream.h>
#include <conio.h>

class demo
{
    int x,y;
public :
    demo( )
    {
    }
    void operator ()(int, int);
    void show(char*s)
    {
        cout<<s<<endl;
        cout<<"x="<<x<<endl;
        cout<<"y="<<y<<endl;
    }
};

void demo::operator ()(int a, int b)
{
    x=a;
    y=b;
}
void main( )
{
demo d1,d2;
clrscr( );
d1(20,40);
d2(35,80);
d1.show("OBJECT-1");
d2.show("OBJECT-2");
getch( );
}
```

## 输出

OBJECT-1
x = 20
y = 40
OBJECT-2
x = 35
y = 80

## 解释

运算符 ( ) 称为函数调用运算符，我们已对其进行重载。重载的运算符函数 ( ) 接受两个 int 参数且不返回任何内容。在 main 函数中，当我们编写 d1 ( 20, 40 ) 和 d2 ( 35, 80 ) 时，它们在内部被解释为：

```cpp
d1.operator ( ) ( 20, 40);
d2.operator ( ) ( 35, 80);
```

### 8.6 运算符重载规则

- 1. 只有 C++ 语言中包含的运算符才能被重载。不能使用运算符重载创建新运算符。
- 2. 你可以更改运算符的含义，例如，可以将 + 运算符重载为执行乘法，或将 > 运算符重载为执行加法操作。但你不能更改运算符的优先级。
- 3. 任何重载的运算符函数必须至少有一个操作数是用户定义类型。所有操作数都不能是基本类型。如果是这种情况，则该函数必须是某个类的友元函数。
- 4. 在重载二元运算符的情况下，当重载的运算符函数是类的成员函数时，左侧操作数必须是类的对象。





- 5. 通过类的成员函数重载的二元运算符接受一个参数，通过友元函数重载的接受两个参数。

- 6. 通过类的成员函数重载的一元运算符不接受任何参数，通过友元函数重载的必须接受一个参数。

- 7. 某些运算符不能被重载。它们是：

| 序号 | 运算符 | 运算符名称 |
|---|---|---|
| 1. | :: | 作用域分辨运算符 |
| 2. | . | 点成员运算符 |
| 3. | .* | 指向成员运算符 |
| 4. | ? : | 条件运算符 |
| 5. | sizeof | 尺寸运算符 |

- 8. 某些运算符不能使用友元函数重载。它们如下：

| 序号 | 运算符 | 运算符名称 |
|---|---|---|
| 1. | = | 赋值运算符 |
| 2. | -> | 指向成员运算符 |
| 3. | [ ] | 下标运算符 |
| 4. | ( ) | 函数调用运算符。 |

### 8.7 类型转换

在编程场景中，我们常常希望将一种数据类型转换为另一种数据类型。将变量的数据类型转换为其他数据类型称为类型转换。我们之前在将 int 转换为 float、char 转换为 int、double 转换为 int 等情况时学习过它。编译器也会进行隐式类型转换。但我们之前学习的都涉及所有内置类型。在本节中，我们将研究与用户定义数据类型（即类）相关的类型转换。我们将类型转换的研究分为三个部分。

- 1. 从内置类型到类类型的转换。
- 2. 从类类型到内置类型的转换。
- 3. 从一种类类型到另一种类类型的转换。

#### 1. 从内置类型到类类型的转换

当我们想要将基本内置类型转换为类类型时，简单的方法是定义一个接受基本类型参数的参数化构造函数，该基本类型是你想要转换为类类型的。例如，当你想要将 int 转换为类类型（假设为 demo）时，在 demo 类中定义一个接受 int 类型参数的单参数构造函数，如下所示：

```
demo (int)
{
constructor body;
}
```

在 main 中，我们可以写 demo d=10。当编译器看到此语句时，它知道 demo 和 int 两种类型不兼容，因此会寻找能够将 int 转换为 demo 类类型的转换例程。当它发现有一个接受 int 作为参数的构造函数时，它会调用该构造函数，传递 int 值 10，构造对象并将其赋给 d。

现在，我通过一些示例更详细地说明这一点：

```
/*PROG 8.27 DEMO OF TYPE CONVERSION INT TO CLASS TYPE */
#include <iostream.h>
#include <conio.h>
class demo
{
int data;
public :
demo(int x)
{
data=x;
show();
}
void show( )
{
cout<<"data="<<data<<endl;
}
};
void main( )
{
int num;
clrscr( );
cout<<"Enter the num"<<endl;
cin>>num;
demo d=num;
getch( );
}
OUTPUT :
Enter the num
```

**说明：** 对于基本数据类型到类的转换，创建一个接受该数据类型参数的构造函数。在这里，我们想要将 int 转换为类 demo 类型。因此，我们在类中编写了一个接受 int 类型的单参数构造函数。当语句 demo d = num 执行时，编译器会自动用值 num 调用这个单参数构造函数。这个值 num 被赋给 data，并调用 show 函数来显示 data。

/* PROG 8.28 DEMO OF TYPE CONVERSION char* TO CLASS TYPE */
#include <iostream.h>
#include <ctype.h>
#include <string.h>
#include <conio.h>

class demo
{
    char str[20];
public :
    demo(char x[])
    {
        strcpy(str,x);
    }
    int countV( )
    {
        int i =0,count =0;
        char ch;
        while(str[i]!= '\0')
        {
            ch = toupper(str[i]);
            switch(ch)
            {
            case 'A' :
            case 'E' :
            case 'I' :
            case 'O' :
            case 'U' : count++;
            }
            i++;
        }
        return count;
    }
};
void main()
{
demo d="NMIMIS University";
int c=d.countV();
clrscr();
cout<<"Number of vowels = "<<c<<endl;
getch();
}
OUTPUT :
Number of vowels = 5

**说明：** 要将 char* 类型的字符串转换为类类型，我们编写了一个接受 char x[] 类型参数的单参数构造函数（注：char* 也可以）。当 demo d = "NMIMIS University"; 执行时，字符串 "NMIMIS University" 被传递给这个单参数构造函数。函数 countV 使用 switch-case 查找字符串中的元音数量。它检查字符串 str 中的每个字符，直到遇到空字符。对于任何元音，计数加 1。最后，当字符串结束时，从函数返回计数。

/*PROG 8.29 DEMO OF TYPE CONVERSION FLOAT TO CLASS TYPE */
#include <iostream.h>
#include <iomanip.h>
#include <conio.h>
class demo
{
float num;
public :
demo(float x)
{
num = x;
}
int int_part()
{
return int (num);
}
float real_part()
{
return (num-int_part ());
}
};
void main ( )
{
    demo d= 45.56;
    clrscr ( );
    cout << "Integer Part = " << d.int_part ( ) << endl;
    cout << "Real Part=" << setprecision(2)
    << d.real_part ( ) << endl;
    getch ( );
}
```

OUTPUT :
Integer Part = 45
Real Part=0.56

![](img/c847567204fa5bd1eb37c1263c328704_394_0.png)

图 8.1. 程序 8.29 的输出屏幕

**说明：** 当 demo d = 45.56 执行时，会调用接受 float 类型值的单参数构造函数，并将 num 赋值为 45.56。函数 int_part() 通过将 num 45.56 强制转换为整数来找到其整数部分，返回 45。这个值在函数 real_part() 中用于找到小数部分 0.56。要得到 0.56，我们从原始 num 中减去 int_part() 函数返回的整数。在 main 中，我们使用了操纵符 setprecision，它设置小数点后的位数。这里我们只想要小数点后 2 位。有关操纵符的更多信息，请参见第 11 章。

/* PROG 8.30 DEMO OF TYPE CONVERSION LONG INT TO CLASS TYPE */
#include <iostream.h>
#include <conio.h>
class CountDigit
{
unsigned long int num;

public :

CountDigit(unsigned long int x)
{
 num = x;
}

void count( )
{
 int temp [10] = {0};
 int i, j, r;
 while(num!=0)
 {
 r=num%10;
 temp[r]++;
 num = num/10;
 }
 cout << "DIGIT \tFREQ\n";
 for(i=0; i<10; i++)
 cout << i << " \t" << temp[i] << endl;
 }
};

void main( )
{
 clrscr( );
 CountDigit cd = 1234567890;
 cd.count( );
 getch( );
}
```

OUTPUT :
DIGIT FREQ
0 1
1 1
2 1
3 1
4 1
5 1
6 1
7 1
8 1
9 1

**说明：** 在程序中，我们正在查找 unsigned long int 数字中每个数字的频率。当语句 CountDigit cd = 1234567890; 执行时，会调用接受 long int 类型参数的单参数构造函数，并将 num 赋值为 1234567890。函数 count() 统计每个数字的频率。为此，它使用一个大小为 10 的数组 temp。该数组中每个元素的初始值为 0。在 while 循环中，我们依次提取最右边的数字，并使用 temp 数组将该数字的频率加 1。为此，我们使用了 % 和 / 运算符。这会持续到数字 num 变为零为止。例如，如果 r 在开始时为 0，则 temp [0] 加 1。下次 temp [9] 加 1，以此类推。unsigned long int 的最大限制为 4294967295。请确保您不提供大于此值的数字。

#### 2. 从类类型到内置类型的转换

在这里，我们研究第一部分所学内容的逆过程。要将类类型转换为内置类型，应采用的方法是简单地定义一个以你希望将类数据类型转换为的数据类型命名的运算符函数。一般语法是：

```
operator data_type()
{
}
```

这里 operator 是我们之前见过的关键字，data_type 是你的类类型将要转换为的类型。一般语法是：

```
operator data_type()
{
}
```

这里 operator 是我们之前见过的关键字，data_type 是你的类类型将要转换为的类型。请注意，该函数没有指定返回类型或参数。由于上述函数将是类的成员函数，因此你可以在该转换函数内使用任何数据成员或函数。你可以根据需要对数据成员进行任何处理，但在函数即将返回时，必须返回 data_type 类型的值。例如，假设转换函数在类 demo 中定义：

```
operator int()
{
int x;
computing steps;
return x;
}
```

在 main 中，它写作 int num = d；其中 d 是 demo 类类型的对象。当编译器看到 int num = d; 时，它知道两种类型不兼容，因此会寻找能够将 demo 类类型的对象转换为 int 的转换例程。它


找到 operator int()。因此它会为对象 d 隐式调用此转换函数，并将返回值赋给 num。

请查看下面给出的解释性示例：

```cpp
/*PROG 8.31 DEMO OF TYPE CONVERSION, CLASS TO INT */
#include <iostream.h>
#include <conio.h>
class demo
{
 int num;
 public :
 demo(int x)
 {
 num=x;
 }
 operator int()
 {
 return num*num;
 }
 };
 void main()
 {
 int k;
 clrscr();
 cout<<"Enter the number for k :-";
 cin>>k;
 demo d(k);
 int s=d;
 cout<<"Square = "<<s<<endl;
 getch();
 }
```

输出：
Enter the number for k :- 15
Square = 225

解释：在本程序中，我们将 demo 类类型的对象转换为整数类型。当语句 int s=d; 执行时，编译器会查找能够将 demo 类类型的对象转换为 int 类型的函数。由于我们编写了函数 operator int()，因此会调用并执行该函数，它将 num 的平方返回给 s。随后显示平方值。在 operator int() 内部，你可以随意处理类的数据成员，但最后必须返回一个 int 类型的值。

```cpp
/* PROG 8.32 DEMO OF TYPE CONVERSION, CLASS TO FLOAT */
#include <iostream.h>
#include <conio.h>
class circle
{
    float rad;
public :
    circle(float x)
    {
        rad = x;
    }
    operator double()
    {
        return 3.14 * rad * rad;
    }
};
void main()
{
    circle d(4.5);
    double area=d;
    clrscr();
    cout << "Area of circle - " << area << endl;
    getch();
}
```

输出：
Area of circle - 63.585

解释：本程序与前一个程序类似。在这里，我们编写了 operator double 函数，当我们尝试将 circle 类的对象赋给 double 类型的变量时，该函数会自动被调用。operator double() 使用 rad 数据成员并返回圆的面积，该面积被赋给 double 类型的变量 area。

```cpp
/* PROG 8.33 DEMO OF TYPE CONVERSION, CLASS TO CHAR */
#include <iostream.h>
#include <conio.h>
class Number
{
    int num;
public :
    Number(int x)
    {
        num = x;
    }
    operator char ()
    {
        if(num<0)
            return 'N';
        else if(num == 0)
            return 'Z';
        else return 'P';
    }
};

void main( )
{
    int n;

    clrscr( );

    cout << "Enter a number" << endl;
    cin >> n;

    Number d(n);

    char ch = d;
    switch(ch)
    {
        case 'P' :
            cout << "POSITIVE" << endl;
            break;

        case 'N' :
            cout << "NEGATIVE" << endl;
            break;

        case 'Z' :
            cout << "ZERO" << endl;
            break;
    }
    getch( );
}
```

### 输出

(First run)
Enter a number
23
POSITIVE
(Second run)
Enter a number
-23
NEGATIVE
(Third run)
Enter a number
0
ZERO

![](img/c847567204fa5bd1eb37c1263c328704_400_0.png)

图 8.2. 程序 8.33 第一次、第二次和第三次运行的输出屏幕

### 解释

在本程序中，我们将 Number 类类型的对象转换为 char。函数 operator char() 检查 num 是正数、负数还是零，并分别返回 'P'、'N' 和 'Z'。返回的字符存储在 main 中的变量 ch 中，并放入 switch 语句。根据 ch 的值显示相应的结果。

```cpp
/* PROG 8.34 DEMO OF TYPE CONVERSION, CLASS TO CHAR */
#include <iostream.h>
#include <conio.h>
#include <string.h>
class Rev
{
char str[25];
public :
Rev()
{
    cout<<"ENTER A STRING "<<endl;
    cin.getline(str,25);
}
operator char*();
};

Rev::operator char*()
{
static char s[25];
strcpy(s,strrev(str));
return s;
}

void main()
{
clrscr();
Rev R;
char *t = R;
cout<<"Reverse String is "<<t<<endl;
getch();
}
```

### 输出

ENTER A STRING
NMIMS UNIVERSITY
Reverse String is YTISREVINU SMIMN

![](img/c847567204fa5bd1eb37c1263c328704_401_0.png)

图 8.3. 程序 8.34 的输出屏幕

### 解释

Rev R 通过调用类的默认构造函数创建对象 R。默认构造函数提示用户输入字符串。假设字符串为 "NMIMS UNIVERSITY"。当 char *t=R 执行时，函数 operator char*() 会自动被调用。在函数内部，我们借助 string.h 提供的 strrev() 函数反转了字符串。请注意，在函数内部我们使用了静态数组，因为返回局部变量的地址会导致垃圾值。返回的反转字符串存储在 t 中并被显示。

#### 3. 从一个类类型转换到另一个类类型

在编程中，当我们想要将一个类的对象转换为另一个类类型时，可以采用第一部分和第二部分中介绍的两种方法之一。

假设我们有类 first 和 second，并希望将 first 类类型的对象转换为 second 类型。在 main 中我们将这样写：

```
first f; second s;
s=f;
```

请注意，这里我们希望将类的对象 f 转换为 second 类型。在第一种方法中，我们可以在源类（假设源类为 first，目标类为 second，因为我们是从 first 转换到 second）中编写一个运算符函数，如下：

```
operator second ()
{
    function body;
}
```

该运算符函数必须返回 second 类类型的对象。在第二种方法中，对于相同的转换 s=f，我们可以在目标类 second 中编写一个带一个参数的构造函数，该参数接受 first 类的对象，如下：

```
second (first fobj)
{
    Constructor body;
}
```

当编译器看到 s = f 时，它会自动查找能够将 first 类型的对象转换为 second 类型的任何转换例程。由于上述构造函数是在类 second 中编写的，因此它会被调用。

```cpp
/*PROG 8.35 DEMO OF TYPE CONVERSION ONE CLASS TYPE TO ANOTHER CLASS TYPE */
#include <iostream.h>
#include <conio.h>
class second
{
    int sx;
    public :
    second (){}
    second(int x)
    {
    sx=x;
    }
    int & getsx ( )
    {
        return sx;
    }
    void shows ( )
    {
        cout << "sx=" << sx << endl;
    }
};
class first
{
    int fx;
public :
    first() {}
    first(int x)
    {
        fx = x;
    }
    operator second( )
    {
        second temp;
        temp.getsx( ) = fx*fx;
        return temp;
    }
    void showf( )
    {
        cout << "fx=" << fx << endl;
    }
};
void main( )
{
    clrscr ( );
    first f(20);
    second s(30);
    cout << "Before conversion" << endl;
    f.showf ( );
    s.shows ( );
    s=f;
    cout << "After conversion" << endl;
    f.showf ( );
    s.shows ( );
    getch( );
}
```

### 输出

```
Before conversion
fx=20
sx=30
After conversion
fx=20
sx=400
```

### 解释

我们希望将 first 类类型的对象转换为 second 类类型的对象。在这里，源类是 first，目标类是 second。因此，在源类 first 中我们需要编写函数 operator second()，它将返回 second 类类型的对象。我们已在类 first 中完成此操作。当语句 s=f 执行时，编译器会查找此转换函数。它找到了一个。在该函数中，我们计算了 fx 的平方并将其赋给 second 类的 sx。请注意，sx 是私有成员，因此不能在位于类 first 中的函数 operator second() 中直接访问。由于该函数在类中，可以毫无问题地访问。为了在 operator second() 函数中获取 sx，我们通过编写公共成员函数 getsx 返回了 sx 的引用，该函数返回 sx 的引用。这个引用获得了 fx*fx 的值。

```cpp
/* PROG 8.36 DEMO OF TYPE CONVERSION ONE CLASS TYPE TO ANOTHER CLASS TYPE VER 2 */
#include <iostream.h>
#include <conio.h>

class first
{
    int fx;
public :
    first() {}
    first (int x)
    {
        fx=x;
    }
    int getfx()
    {
        return fx;
    }
    void showf()
    {
        cout << "fx=" << fx << endl;
    }
};

class second
{
 int sx;
 public :
 second() {}
 second(int x)
 {
 sx = x;
 }
 second(first obj)
 {
 sx=obj.getfx( )*obj.getfx( );
 }
 void shows( )
 {
 cout << "sx=" << sx << endl;
 }
};

void main( )
{
 clrscr( );
 first f(100);
 second s(200);
 cout << "Before Conversion" << endl;
 f.showf( );
 s.shows( );
 s=f;
 cout << "After Conversion" << endl;
 f.showf( );
 s.shows( );
 getch( );
}
```

### 输出

Before Conversion
fx=100
sx = 200
After Conversion
fx=100
sx=10000




说明：该程序演示了将一个类类型的对象转换为另一个类类型对象的第二种方法。同样，源类排在第一位，目标类排在第二位。在这里，构造函数转换方法中，构造函数必须定义在目标类中。当执行 s = f 语句时，会调用 second(first obj) 的构造函数，并通过按值传递机制将 f 赋值给 obj。由于构造函数位于类 second 中，我们无法访问私有成员 fx。为此，我们在类 first 中编写了公共成员函数 getfx，用于返回 fx 的值。fx 的平方通过 getfx 间接赋值给 sx。

```cpp
/* PROG 8.37 DEMO OF TYPE CONVERSION ONE CLASS TYPE TO ANOTHER CLASS TYPE */
#include <iostream.h>
#include <conio.h>
class first
{
int fx;
public :
first() {}
first(int x)
{
fx=x;
}
int getfx( )
{
return fx;
}
void showf( )
{
cout << "fx=" << fx << endl;
}
};
class second
{
int sx;
public :
second() {}
second(int x)
{
sx=x;
}
void operator = (first obj)
{
sx = obj.getfx() * obj.getfx();
}
void shows( )
{
cout << "sx=" << sx << endl;
}
};
void main( )
{
clrscr( );
first f(100);
second s(200);
cout << "Before Conversion" << endl;
f.showf( );
s.shows( );
cout << "After Conversion" << endl;
f.showf( );
s.shows( );
getch( );
}
```

输出：
Before Conversion
fx=100
sx=200
After Conversion
fx=100
sx=200

![](img/c847567204fa5bd1eb37c1263c328704_407_0.png)

图 8.4. 程序 8.37 的输出屏幕

说明：该程序演示了将一个类的对象转换为另一个类类型对象的第三种方法。在目标类 second 中编写了接受一个类型为 first 参数的 operator = 函数。当执行语句 s = f 时，它在内部被解释为 s.operator = (f)。其余部分不言自明。

```cpp
/* PROG 8.38 TYPE CONVERSION CONVERTING HOUR TO MINUTES AND SECOND */
#include <iostream.h>
#include <conio.h>
class Hour
{
unsigned int hr;
public :
Hour(unsigned int x)
{
hr=x;
}
int gethr( )
{
return hr;
}
void showh( )
{
cout<< "Hour=" << hr<< endl;
}
};
class secmin
{
unsigned int sec, min;
public :
secmin( )
{
}
secmin(Hour obj)
{
min=obj.gethr( )*60;
sec=min*60;
}
void showm( )
{
cout<< "Mins=" << min << endl;
cout << "Secs=" << sec << endl;
}
};
void main( )
{
clrscr( );
Hour H(5);
secmin sm;
sm = H;
H.showh( );
sm.showm( );
getch( );
}
```

输出：
Hour= 5
Mins= 300
Secs= 18000

![](img/c847567204fa5bd1eb37c1263c328704_409_0.png)

图 8.5. 程序 8.38 的输出屏幕

说明：类 Hour 包含一个数据成员 hr，用于保存输入的小时数。类 secmin 具有一个构造函数，该构造函数有一个 Hour 类的对象。当执行语句 sm = H 时，会调用 secmin 类的构造函数，并传递对象 H，由变量 obj 接收。在此构造函数内，从 Hour 类对象计算分钟和秒数。同样，由于 hr 是私有的，编写了一个返回 hr 的公共成员函数。

#### 8.8 值得思考的要点

- 1. 运算符重载是重载运算符以处理各种数据类型（包括用户定义类型）的机制。
- 2. 在 C++ 中，重载运算符使用关键字 operator。
- 3. 只能重载 C++ 中已存在的运算符。
- 4. 运算符重载不能更改运算符的优先级。
- 5. 友元关键字可用于重载运算符。当左操作数不是类的对象时，它们是必不可少的。使用友元重载二元运算符时，两个操作数都作为参数传递；而重载一元运算符时，只向函数传递单个参数。
- 6. 无法重载以下运算符：::、?:、.*、. 和 sizeof。
- 7. 友元不能用于重载 =、-> 和 [] 运算符。
- 8. 将基本类型转换为类类型时，在类中创建一个带一个参数的构造函数。
- 9. 将类类型转换为任何基本类型时，在类中创建一个以基本类型命名的运算符函数。
- 10. 将一个类类型的对象转换为另一个类类型时，可以使用构造函数或运算符方法。

## 练习

### A. 判断题：

- 1. C++ 中的运算符可以使用名为 opt_overload 的函数进行重载。
- 2. 在 C++ 中要重载的运算符必须已经存在于语言中。
- 3. 所有运算符都可以使用友元函数进行重载。
- 4. 赋值运算符不能被重载。
- 5. 如果将 * 运算符重载以执行求和操作，编译器不会报任何错误。
- 6. 友元函数不能用于重载下标运算符 []。
- 7. 通过重载运算符可以更改其优先级。

### B. 回答以下问题：

- 1. 什么是运算符重载？
- 2. 为什么需要运算符重载？
- 3. 友元在运算符重载中的作用是什么？
- 4. 后置++和前置++有什么区别？
- 5. 可以使用运算符重载来更改运算符的优先级吗？
- 6. 运算符重载的规则是什么？
- 7. 哪个运算符不能使用友元进行重载？
- 8. 哪些运算符我们不能重载？
- 9. 为什么需要类型转换？
- 10. 解释两个不同类对象之间的两种转换方法。

### C. 脑力训练：

- 1. 考虑一个 string 类，其中每个对象包含一个字符数组和字符串的长度。
  编写成员函数用于
  - (a) 初始化一个字符串对象，可以通过给定的字符串常量（例如 "dsdf"）、通过指示可容纳字符串最大大小的整数，或通过另一个字符串对象来初始化。
  - (b) 重载赋值运算符和比较运算符，以便字符串对象可以与另一个字符串对象进行比较，常量字符串可以与其他字符串对象进行比较。
- 2. 编写 C++ 程序，重载名为 power() 的函数，以允许计算 'int' 和 'float' 值的幂。
- 3. 编写一个程序，将对象的引用传递给运算符函数并更改对象的内容。使用单个对象作为源和目标。
- 4. 编写一个程序，声明两个类 Rupees 和 Dollar。声明两个类的对象，并使用任意转换方法在 Rupees 和 Dollar 之间进行转换。
- 5. 编写一个使用类的程序，将平方转换为平方根，反之亦然。编写两个不同类对象之间的转换方法。
- 6. 编写一个程序，用重载的 += 运算符替代重载的 + 运算符。该运算符应允许类似 s1 += s2; 的语句，其中 s2 被添加（连接）到 s1，结果留在 s1 中。该运算符还应允许操作结果用于其他计算，例如 s3 = s1 += s2;。
- 7. 仅供数学爱好者：创建一个表示平面上极坐标（半径和角度）点的 Polar 类。创建一个重载的 + 运算符用于两个极量的相加。平面上两个点的“相加”可以通过相加它们的 X 坐标，然后相加它们的 Y 坐标来完成。这给出了“答案”的 X 和 Y 坐标。因此，你需要将两组极坐标转换为直角坐标，相加它们，然后将结果直角表示转换回极坐标。
- 8. 编写一个同时包含 bMoney 类和 sterling 类的程序。编写转换运算符以在 bMoney 和 sterling 之间进行转换，假设一英镑（£10.0）等于五十美元（$50.00）。这是19世纪大英帝国鼎盛时期、英镑-先令-便士格式使用时的近似汇率。编写一个 main() 程序，允许用户以任意一种货币输入金额，然后将其转换为另一种货币并显示结果。尽量减少对现有 bMoney 和 sterling 类的修改。

## 在 C++ 中使用继承

### 9.1 简介

继承是从已有类派生新类的机制。继承提供了可重用性的概念，即一次编写的代码可以在许多新类中反复使用。旧类和新类被称为基类-派生类、父类-子类、超类-子类等名称对。新类可以使用已有类的全部或部分特性，也可以定义自己的成员。

### 9.2 继承的类型

一般来说，继承分为五种类型：

- 1. 单层继承
- 2. 多层继承
- 3. 多重继承
- 4. 层次继承
- 5. 混合继承

![](img/c847567204fa5bd1eb37c1263c328704_412_0.png)

图 9.1. 不同类型的继承





同样，根据我们进行上述操作的模式，所有继承可以进一步划分为：

- 1. 公有继承
- 2. 私有继承
- 3. 保护继承

从已有类派生新类的语法如下：

```
class new_class_name : mode old_class_name
{
};
```

其中，class 是用于创建新派生类 new_class_name 的关键字，mode 可以是 private、public 或 protected，甚至可以缺失，即为可选项。如果未指定 mode，则默认模式为 private。Old_class_name 是已有类的名称。它可以是用户定义的类，也可以是内置类。

#### 1. 单层继承

在单层继承中，只有一个基类和一个派生类。其表示形式如下：

![](img/c847567204fa5bd1eb37c1263c328704_413_0.png)

在 C++ 代码中可以这样写：

```
class base
{
    data members and functions;
};
class derived : public base
{
    data members and functions;
};
```

#### 2. 多层继承

在多层继承中，同一层级具有一个基类和一个派生类。在下一层级，该派生类成为下一个类的基类，以此类推。如第 395 页所示。

![](img/c847567204fa5bd1eb37c1263c328704_414_0.png)

类 A 和类 B 共同构成一个层级，类 B 和类 C 共同构成另一个层级，以此类推。对于类 B，类 A 是父类；对于类 C，类 B 是父类。因此，在这种继承层级中，我们可以说 A 是类 C 的祖父类，而类 C 是类 A 的孙子类。

#### 3. 多重继承

在多重继承中，一个子类可以有多个父类，即子类可以从多个类继承属性。如下图所示：

![](img/c847567204fa5bd1eb37c1263c328704_414_1.png)

上图对应的 C++ 代码如下：

```
class A
{
};
class B
{
};
class C : public A, public B
{
};
```

模式不必相同。类 A 可以以公有方式继承，类 B 可以以私有方式继承，或者根据用户意愿采用其他模式。请注意，必须为两个类都指定模式。如果你这样写：

```
class C : public A, B
{
};
```

这并不意味着类 A 和类 B 都以公有方式在类 C 中继承。类 A 以公有方式继承，而类 B 以私有方式继承（即默认模式）。同样，如果你写：

```
class C : A, B
{
};
```

那么类 A 和类 B 都以私有方式继承到 C 中。

#### 4. 层次继承

在这种继承类型中，多个类共享同一个基类。也就是说，多个类继承自同一个公共基类。派生类又可以作为其他类的基类。如下所示：

![](img/c847567204fa5bd1eb37c1263c328704_415_0.png)

例如，一所大学下属有多个学院。每个学院可以使用大学名称、校长姓名、地址、电话号码等。

车辆具有多种属性或特征。所有车辆的共同属性可以放在一个 vehicle 类中，而像两轮车、四轮车和三轮车等不同类可以继承 vehicle 类。

另一个例子，在工程学院中，各个系被称为不同的类，它们可能共有一个父类，即工程学院的名称。同样，对于每个系，可能有 Lab_staff、Faculty 等不同的类。在 C++ 代码中，第一层级可以如下所示：

```
class A
{
};

class B : public A class C : public A class D : public A
{ };      { };      { };
```

#### 5. 混合继承

- 1. 让我们考虑如下图所示：

![](img/c847567204fa5bd1eb37c1263c328704_416_0.png)

图 9.3 混合继承的实现

对于图的前半部分，我们有层次继承，如将图拆分为：

![](img/c847567204fa5bd1eb37c1263c328704_416_1.png)

对于后半部分，我们有多重继承，如图所示：

![](img/c847567204fa5bd1eb37c1263c328704_416_2.png)

- 2. 混合继承的第二个图可以视为：

![](img/c847567204fa5bd1eb37c1263c328704_416_3.png)

C++ 代码可以写成如下形式：

```
class B : public A
{ };
class D : public B, public C
{ };
```

这种继承是混合继承，因为它涉及多层继承和多重继承。

### 9.3 公有、私有和保护继承

#### 1. 公有继承

请参考下面用于继承的示例代码。

```
class B : public A
{
};
```

代码行 class B : public A 告诉编译器，我们正在以公有方式将类 A 继承到类 B 中，具体如下：

- (a) 类 A 的所有公有成员变为类 B 的公有成员。
- (b) 类 A 的所有保护成员变为类 B 的保护成员。
- (c) 私有成员永远不会被继承。

#### 2. 私有继承

请参考下面用于继承的示例代码：

```
class B : private A
{
};
```

代码行 class B : private A 告诉编译器，我们正在以私有模式将类 A 继承到类 B 中。在私有模式继承中，请注意以下几点：

- (a) 类 A 的所有公有成员变为类 B 的私有成员。
- (b) 类 A 的所有保护成员变为类 B 的私有成员。
- (c) 私有成员永远不会被继承。

上面的示例代码也可以这样写。

```
class B : A
{
};
```

因为默认继承模式是私有模式。

#### 3. 保护继承

请参考下面用于继承的示例代码：

```
class B : protected A
{
};
```

代码行 class B : protected A 告诉编译器，我们正在以保护模式将类 A 继承到类 B 中。在保护模式继承中，请注意以下几点：

- (a) 类 A 的所有公有成员变为类 B 的保护成员。
- (b) 类 A 的所有保护成员变为类 B 的保护成员。
- (c) 私有成员永远不会被继承。

注意：如果类 A 以公有方式在类 B 中继承，则类 A 的所有保护成员对类 B 来说变为保护成员。现在，如果将此类 B 继承到某个新类 C，那么从 A 继承的这些保护成员将对类 C 可用，无论你以何种模式将类 B 继承到类 C。

最初，假设你以私有方式将类 A 继承到类 B，那么类 A 的所有保护成员对类 B 来说变为私有成员。它们可以在类 B 内部使用。但是，如果你将类 B 继承到新类 C，那么这些成员在 C 中将不可用，因为私有成员永远不会被继承。

/*PROG 9.1 DEMO OF SINGLE LEVEL INHERITANCE VER 1*/

#include <iostream.h>
#include <conio.h>
class super
{
public :
    void sup_show()
    {
        cout << "Hello from show of super" << endl;
    }
};
class sub : public super
{
};
void main()
{
    clrscr();
    sub o1;
    o1.sup_show();
    getch();
}
OUTPUT :
Hello from show of super

EXPLANATION : 我们有一个类 super，其中定义了一个公有模式下的单个函数 sup_show。代码行 class sub : public super 告诉编译器，sub 是一个新类，并且我们正在以公有模式将类 super 继承到类 sub 中。这使得 super 成为类 sub 的父类。类 sub 也称为派生类，super 称为基类。在公有继承下，基类的所有公有成员都变为派生类的公有成员。在类 sub 中，我们没有定义任何数据或函数，因此它只包含从类 super 继承的成员。在 main 中，我们创建一个类 sub 的对象并调用从类 super 继承的函数 sup_show。

/*PROG 9.2 DEMO OF SINGLE INHERITANCE VER 2*/
#include <iostream.h>
#include <conio.h>
class super
{
public :
int sup_a;
void show( )
{
cout << "sup_a=" << sup_a << endl;
}
};
class sub : public super
{
};
void main( )
{
clrscr( );
sub o1;
o1.sup_a=20;
o1.show( );
getch( );
}
```

OUTPUT :
sup_a=20

EXPLANATION : 在前一个程序中，类 super 只有一个公有成员函数，但在这里我们还声明了一个 int 类型的公有数据成员 sup_a。同样，此类 super 以公有模式被类 sub 继承。因此，成员函数 show 和数据成员 sup_a 通过继承成为类 sub 的一部分。在 main 中，我们创建一个类 sub 的对象，给数据成员 sup_a 赋值 20，并通过调用 show 函数来显示它。





## PROG 9.3 单层继承演示 版本 3

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
 int sup_a;
 public :
 void sup_input(int x)
 {
 sup_a=x;
 }
 void sup_show( )
 {
 cout<<"sup_a="<<sup_a<<endl;
 }
};
class sub :public super
{
};
void main( )
{
 int i ;
 clrscr( );
 sub o1;
 cout<<"Enter a data member for class super :=";
 cin>>i;
 o1.sup_input(i);
 o1.sup_show( );
 getch( );
}
```

### 输出

Enter a data member for class super := 1345
sup_a=1345

### 解释

类 super 包含一个私有数据成员 sup_a 和两个公共成员函数 sup_input 和 sup_show，分别用于输入并赋值给 sup_a 以及显示 sup_a 的值。当类 sub 以公有方式继承时，只有公有数据成员会被复制，并且在派生类中也变为公有，如前所述。但请记住，私有数据成员永远不会被继承，因此 sup_a 不会被复制到类 sub 中。在 main 函数中，我们通过类 sub 的对象调用 sup_input 和 sup_show 两个函数。

## PROG 9.4 单层继承演示 版本 4

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
    int sup_a;
public :
    void sup_input(int x)
    {
        sup_a = x;
    }
    void sup_show()
    {
        cout<<"sup_a="<<sup_a<<endl;
    }
};
class sub :public super
{
    int sub_a;
public :
    void sub_input(int x)
    {
        sub_a=x;
    }
    void sub_show()
    {
        cout<<"sub_a="<<sub_a<<endl;
    }
};
void main()
{
    int i,j;
    clrscr();
    sub o1;
    cout<<"Enter the data member of super class i :=";
    cin>>i;
    cout<<"Enter the data member of sub class j :=";
    cin>>j;
    o1.sup_input(i);
    o1.sub_input(j);
    o1.sup_show();
    o1.sub_show();
    getch();
}
```

### 输出

Enter the data member of super class i := 123
Enter the data member of sub class j := 134
sup_a=123
sub_a=134

### 解释

在之前的所有程序中，类 sub 都是空的。但在这里，我们有一个公有数据成员 sub_a 和两个用于输入和显示的函数。在类 sub 中继承类 super 后，类 sub 总共有 4 个公有成员函数：

- 两个是它自己的。
- 两个继承自类 super。

类 sub 还有一个私有数据成员 sub_a。在 main 函数中，所有 4 个函数都由子类的对象调用。

## PROG 9.5 单层继承演示 版本 5

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
int sup_a;
public :
void sup_input(int x)
{
sup_a=x;
}
void sup_show()
{
cout<<"sup_a="<<sup_a<<endl;
}
};
class sub:public super
{
int sub_a;
public :
void sub_input(int x)
{
 sup_input(x*2);
 sub_a=x;
}
void sub_show()
{
 sup_show();
 cout<<" sub_a="<<sub_a<<endl;
}
void main()
{
 int i;
 clrscr();
 sub o1;
 cout<<"Enter the data member :=";
 cin>>i;
 o1.sub_input(i);
 o1.sub_show();
 getch();
}
```

### 输出

Enter the data member := 145
sup_a=290
sub_a=145

### 解释

在 main 函数中，我们只调用了子类的函数。函数 sup_input 是从 sub_input 中以 x*2 作为参数调用的。同样，sup_show 也是从类 sub 中被调用的。因此，当 sub_input 从 main 中以 int 类型的值 'i' 被调用时，它被收集在变量 x 中，基类函数 sup_input 被以值 2*145（290）调用，并将其赋给超类的 sup_a。当控制权返回 sup_input 函数时，值 x 被赋给 sub_a。当 sup_show 被调用时，它在其函数体中首先调用 sup_show。当函数 sub_show 在显示 sup_a 的值后返回时，函数 sup_show 显示 sub_a 的值。

## PROG 9.6 单层继承演示 版本 6

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
int sup_a;
public :
void sup_input()
{
cout << "ENTER THE VALUE FOR SUP_A" << endl;
cin >> sup_a;
}
void sup_show()
{
cout << "Sup_a=" << sup_a << endl;
}
};
class sub : public super
{
int sub_a;
public :
void sub_input()
{
sup_input();
cout << "Enter the value for sub_a" << endl;
cin >> sub_a;
}
void sub_show()
{
sup_show();
cout << "Sub_a=" << sub_a << endl;
}
};
void main()
{
clrscr();
sub obj;
obj.sub_input();
obj.sub_show();
getch();
}
```

### 输出

ENTER THE VALUE FOR SUP_A
34
Enter the value for sub_a
45
Sup_a=34
Sub_a=45

### 图 9.4. 程序 9.6 的输出屏幕

![](img/c847567204fa5bd1eb37c1263c328704_425_0.png)

### 解释

该程序与前一个程序类似，唯一的改变是，在两个类的输入函数中，我们通过键盘从用户处获取输入，而不是向数据成员赋固定值。

## PROG 9.7 单层继承演示 版本 7

```cpp
#include <iostream.h>
#include <conio.h>

class super
{
 int sup_a;
public :
 void sup_input(int x)
 {
 sup_a=x;
 }
 void sup_show()
 {
 cout<<"sup_a="<<sup_a<<endl;
 }
};
class sub :public super
{
 int sub_a;
public :
 void sub_input(int x, int y)
 {
 sup_input(y);
 sub_a=x;
 }
 void sub_show()
 {
    sup_show();
    cout << " sub_a = " << sub_a << endl;
 }
};
void main()
{
    clrscr();
    sub obj;
    obj.sub_input(20,50);
    obj.sub_show();
    getch();
}
```

### 输出

sup_a=50
sub_a = 20

### 解释

在之前的程序中，我们操作了 x 的值并将其传递给类 super 的输入函数。但在这里，在 sub_input 函数中，我们获取了两个输入：一个用于超类，一个用于自身。任一值都可以以任一方式使用。在这里，当 sub_input 函数以 20 和 50 被调用时，它们分别被收集在 x 和 y 中。在 sub_input 函数中，y 的值被传递给 sup_input 函数，x 的值被赋给 sub_a。随后，我们使用 sub_show 函数显示这些值。

## PROG 9.8 单层继承演示 版本 8

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
    int sup_a;
public:
    void input(int x)
    {
        sup_a=x;
    }
    void show()
    {
        cout<<"sup_a="<<sup_a<<endl;
    }
};
class sub:public super
{
int sub_a;
public :
void input(int x)
{
sub_a=x;
}
void show( )
{
cout<<"sub_a="<<sub_a<<endl;
}
};
void main( )
{
clrscr( );
sub obj;
obj.input(40);
obj.show( );
getch( );
}
```

### 输出

sub_a=40

### 解释

在这里，两个类具有相同的函数签名，因此优先权给予派生类。所以将调用派生类的 input 和 show。

## PROG 9.9 单层继承演示 版本 9

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
protected :
void show( )
{
cout<<"Hello from super"<<endl;
}
};
class sub:public super
{
};
void main( )
{
    clrscr( );
    sub obj;
    obj.show( );
    getch( );
}
```

### 输出

ERROR :'show' cannot access protected member declared in class 'super'

### 图 9.5. 显示错误消息

![](img/c847567204fa5bd1eb37c1263c328704_428_0.png)

### 解释

在公有继承中，基类的受保护成员在派生类中被继承并保持受保护状态。受保护成员不能在类外部使用，类似于私有成员。因此会出现此错误。

## PROG 9.10 单层私有继承演示 版本 1

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
public :
    void sup_show()
    {
        cout<< "Hello from super"<< endl;
    }
};
class sub:private super
{
};
void main()
{
    clrscr();
    sub obj;
    obj.sup_show();
    getch();
}
```

### 输出

ERROR :'sup_show' cannot access public member declared in class 'super'.

### 解释

在私有继承中，所有公有成员（数据和函数）对派生类来说都变为私有。由于类 super 的 sup_show 在子类中变为私有，因此无法在类外部访问。

## PROG 9.11 单层私有继承演示 版本 2

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
public :
    void sup_show()
    {
        cout<< "Hello from super"<< endl;
    }
};
class sub:private super
{
public :
    void sub_show()
    {
        sup_show ();
        cout << "Hello from sub" << endl;
    }
};

void main ()
{
clrscr ();
sub obj;
obj.sub_show ();
getch ();
}
```

### 输出

Hello from super
Hello from sub

### 解释

继承的函数 sup_show 在类 sub 中变为私有。类 sub 定义了其自己的函数 sub_show。由于 sup_show 在类 sub 中是私有的，它可以在类 sub 的任何成员函数内部被调用。在 main 函数中，当我们通过类 sub 的对象调用 sub_show 时，函数定义首先调用超类的 sup_show 函数，然后执行其自身的函数体。

## PROG 9.12 单层私有继承演示 版本 3

```cpp
#include <iostream.h>
#include <conio.h>

class super
{
int num;
};

class sub : super
{
public :
void sub_show ()
{
cout << "num=" << num << endl;
}
};
```



```cpp
void main()
{
    clrscr();
    sub obj;
    obj.sub_show();
    getch();
}
```

输出：
错误：'super::num' 无法访问在类 'super' 中声明的私有成员

![](img/c847567204fa5bd1eb37c1263c328704_431_0.png)

### 图 9.6. 程序执行期间显示编译错误

解释：如果未指定访问说明符，则默认情况下类的所有成员都是 public，因此 num 是私有的。同样，在子类中继承 super 类时给出了继承方式，因此假设默认模式为 private，即以下语句：

```cpp
class sub : super
```

等价于

```cpp
class sub : private super
```

由于私有成员永远不会被继承，因此在以下 sub_show 过程中访问 num 会出错。

### 程序 9.13 单级私有继承演示 4 版

```cpp
/*PROG 9.13 DEMO OF SINGLE LEVEL PRIVATE INHERITANCE VER 4 */
#include <iostream.h>
#include <conio.h>
class super
{
protected :
    int num;
    void input(int x)
    {
        num = x;
    }
};
class sub : super
{
public :
    void sub_show()
    {
        input(100);
        cout << "num=" << num << endl;
    }
};
void main()
{
    clrscr();
    sub obj;
    obj.sub_show();
    getch();
}
```

输出：
num= 100

解释：在 `super` 类中，`num` 和函数 `input` 是 protected。在类 `sub` 中，我们以 private 模式继承类 `super`。在 private 模式下，基类的所有 protected 成员对于派生类都变为私有，并且只能在派生类的成员函数内部使用，不能在外部使用，即在 `main` 中。在 `main` 中，当 `obj.sub_show()` 执行时，它会调用类 `sub` 内部的函数 `sub_show`，其中 input 以值 100 被调用，将值 100 赋给 `num`。随后我们显示 `num` 的这个值。

### 程序 9.14 单级保护继承演示 1 版

```cpp
/* PROG 9.14 DEMO OF SINGLE LEVEL PROTECTED INHERITANCE VER 1 */
#include <iostream.h>
#include <conio.h>

class super
{
public :
    void show( )
    {
        cout << "hello from super" << endl;
    }
};
class sub :protected super
{
};
void main( )
{
    clrscr( );
    sub obj;
    obj.show( );
    getch( );
}
```

输出：

错误：'show' 无法访问在类 'super' 中声明的公共成员

![](img/c847567204fa5bd1eb37c1263c328704_433_0.png)

### 图 9.7. 程序 9.14 执行期间的编译时错误

解释：在类 sub 中，我们以 protected 模式继承类 super。因此，类 super 的所有公共成员对于类 sub 都变为 protected，而 protected 成员只能在类的成员函数内部访问。因此出现错误。

### 程序 9.15 单级保护继承演示 2 版

```cpp
/* PROG 9.15 DEMO OF SINGLE LEVEL PROTECTED INHERITANCE VER 2 */
#include <iostream.h>
#include <conio.h>
class super
{
void show( )
{
cout<<"hello from super"<<endl;
}
};
class sub :protected super
{
};
void main( )
{
clrscr( );
sub obj;
obj.show( );
getch( );
}
```

输出：
错误：'show' 无法访问在类 'super' 中声明的私有成员

解释：私有成员永远不会被继承。因此我们无法在 main 以及派生类的任何成员函数中访问 show。这就是上述错误的原因。

### 程序 9.16 私有继承中访问私有成员演示

```cpp
/*PROG 9.16 DEMO ACCESSING PRIVATE MEMBERS IN PRIVATE INHERITANCE */
#include <iostream.h>
#include <conio.h>
class super
{
int num;
public :
void input(int x)
{
num = x;
}
int getnum( )
{
return num;
}
};
class sub:super
{
public :
void show( )
{
input(50);
cout << "The square of num is"
<< getnum( )*getnum( ) << endl;
}
};
void main( )
{
clrscr( );
sub obj;
obj.show( );
getch( );
}
```

输出：
num 的平方是 2500

解释：变量 num 在类 super 中是私有的。类 sub 以 private 模式继承类 super，因此 num 在类 sub 中不可访问。那么，我们如何在类 sub 中使用 num 呢？解决方案很简单，我们之前见过。我们创建一个 public 模式的函数，返回 num 的值。我们创建了函数 getnum，它返回 num 的值。通过这个 getnum，我们可以轻松计算 num 的平方。

### 程序 9.17 私有继承中访问并修改私有成员

```cpp
/* PROG 9.17 ACCESSING PRIVATE MEMBERS IN PRIVATE INHERITANCE AND MODIFYING THEM */

#include <iostream.h>

#include <conio.h>
class super
{
    int num;
public :
    void input(int x)
    {
        num=x;
    }
    int &getnum()
    {
        return num;
    }
    void super_show()
    {
        cout<<"Num in class super is"<<num<<endl;
    }
};
class sub:super
{
public :
    void show()
    {
        input(50);
        cout<<"Num in class sub is"<<getnum()<<endl;
        getnum()=getnum()*getnum();
        super_show();
    }
};
void main()
{
    clrscr();
    sub obj;
    obj.show();
    getch();
}
```

输出：
类 sub 中的 num 是 50
类 super 中的 num 是 2500

解释：每当我们想要修改基类的 `private` 成员时，必须在基类中有一个 `public` 成员函数，该函数返回 `private` 数据成员的引用。由于 `getnum` 返回引用，我们可以将其放在赋值运算符 (=) 的左侧。在函数 show 内部，我们使用 getnum 在 = 的左侧修改 num 的值，并赋予 getnum( ) * getnum( )，这将 2500 存储到 num 中。由于我们通过 getnum 得到了 num 的引用，因此 num 的值发生了变化。所以，当调用 super_show 时，它将 num 的值显示为 2500。

### 程序 9.18 使用继承查找面积和体积 1 版

```cpp
/*PROG 9.18 FINDING AREA AND VOLUME USING INHERITANCE VER 1 */
#include <iostream.h>
#include <conio.h>
class Area
{
protected :
int length, width;
public :
void inputa( )
{
cout << "Enter the length := ";
cin >> length;
cout << endl << "Enter the width := ";
cin >> width;
}
};
class volume : public Area
{
int height;
public :
void inputv( )
{
inputa( );
cout << "Enter the height := ";
cin >> height;
}
void show( )
{
cout << "Length = " << length << endl;
cout << "Width = " << width << endl;
cout << "Area = " << length*width << endl;
cout << "Height = " << height << endl;
cout << "Volume = " << length*width*height << endl;
}
};
void main()
{
clrscr();
volume v;
v.inputv();
v.show();
getch();
}
```

输出：
Enter the length := 12
Enter the width := 13
Enter the height := 14
Length = 12
Width = 13
Area = 156
Height = 14
Volume = 2184

解释：在类 Area 中，我们有两个 protected 数据成员 length 和 width。函数 inputa() 直接从键盘将输入读取到这些数据项中。类 Volume 以 public 模式继承类 Area。该类 Volume 包含一个数据成员 height。该类使用继承的数据成员 length 和 width 计算面积，并借助 height 与 length 和 width 一起计算体积。请注意，我们只在 main() 中调用了派生类函数 inputv()。该函数反过来调用 area 类的 inputa() 并从键盘获取输入。函数 show 计算面积和体积并显示。

### 程序 9.19 使用继承查找面积和体积 2 版

```cpp
/* PROG 9.19 FINDING AREA AND VOLUME USING INHERITANCE VER 2 */
#include <iostream.h>
#include <conio.h>
class Area
{
int l, w;
public:
void input_a(int x,int y)
{
l = x;
w = y;
}
int get_l()
{
    return l;
}
int get_w()
{
    return w;
}
};

class Volume :public Area
{
    int h;
public :
    void input_V(int x, int y, int z)
    {
        input_a(x,y);
        h = z;
    }
    void show( )
    {
        cout << "Length = " << get_l() << endl;
        cout << "Width = " << get_w() << endl;
        cout << "Area = " << get_l() * get_w() << endl;
        cout << "Height = " << h << endl;
        cout << "Volume = " << get_l() * get_w() * h << endl;
    }
};

void main( )
{
    clrscr( );
    Volume v;
    v.input_V(5,10,15);
    v.show( );
    getch( );
}
```

输出：
Length = 5
Width = 10
Area = 50
Height = 15
Volume = 750

![](img/c847567204fa5bd1eb37c1263c328704_440_0.png)

### 图 9.8. 程序 9.19 的输出屏幕

解释：在之前的程序中，类 Area 中的 length 和 width 是 protected，通过 public 继承我们可以在类 Volume 中使用它们。但在这里，两个数据成员都是 private，因此我们无法在派生类 Volume 中使用这些数据成员，因为私有成员永远不会被继承。为此，我们创建了两个 public 成员函数 get_l 和 get_w，分别返回 length 和 width。在 main 中，我们创建类 Volume 的对象 v，并带有三个参数 5、10 和 15 调用函数 input_V。这三个值分别收集在形式参数 x、y 和 z 中。前两个值 x 和 y 被传递给类 Area 的 input_a 函数，在那里它们被赋给 length 和 width。随后，我们通过使用 get_l 和 get_w 函数来计算面积和体积。

### 程序 9.20 两级继承演示 1 版

```cpp
/* PROG 9.20 DEMO OF TWO LEVEL INHERITANCE VER 1 */
#include <iostream.h>
#include <conio.h>
class first
{
 public :
 void show_f()
 {
 cout<<"Hello from first"<<endl;
 }
};
class second : public first
{
 public :
 void show_s()
 {
 cout<<"Hello from second"<<endl;
 }
};
class third : public second
{
 public :





```cpp
void show_tt()
{
    show_f();
    show_s();
    cout << "Hello from third" << endl;
};

void main()
{
    clrscr();
    third t;
    t.show_tt();
    getch()
}

OUTPUT :
Hello from first
Hello from second
Hello from third
```

![](img/c847567204fa5bd1eb37c1263c328704_441_0.png)

图 9.9. 程序 9.20 的输出屏幕

说明：上述程序演示了 2 级继承。类 first 是类 second（子类）的基类（父类），类 second 是类 third（子类）的基类（父类）。同样，类 first 是类 third（孙子类）的祖父。在类 third 的 show_tt 函数中，show_s 直接从类 second 继承，而 show_f 通过类 second 间接从类 first 继承。

```cpp
/*PROG 9.21 FINDING MAXIMUM OF THREE CLASS'S DATA */

#include <iostream.h>
#include <conio.h>

class first
{
protected :
    int fa;
public :
    void input_f()
    {
        cout << "Enter the value for fa :=";
        cin >> fa;
    }
}
class second : public first
{
protected :
    int sa;
public :
    void input_s()
    {
        input_f() ;
        cout << "Enter the value for sa :=";
        cin >> sa;
    }
}
class third : public second
{
protected :
    int ta;
public :
    void input_t()
    {
        input_s() ;
        cout << "Enter the value for ta :=";
        cin >> ta;
    }
    void show()
    {
        cout << "Data of class first fa : =" << fa << endl;
        cout << "Data of class second sa : =" << sa << endl;
        cout << "Data of class third ta : =" << ta << endl;
    }
    int max()
    {
        int t1, t2;
        t1 = fa > sa ? fa : sa;
        t2 = ta > t1 ? ta : t1;
        return t2;
    }
};
void main()
{
    clrscr();
    third t;
    t.input_t();
    t.show();
    cout << "Max is " << t.max() << endl;
    getch();
}
```

**输出：**
Enter the value for fa := 123
Enter the value for sa := 567
Enter the value for ta := -234
Data of class first fa := 123
Data of class second sa := 567
Data of class third ta := -234
Max is 567

**说明：** 在所有三个类中，数据成员都是 protected。在 main 中，当对象 t 调用类 third 的 `input_t` 时，它首先调用类 second 的函数 `input_s`。函数 `input_s` 反过来调用类 first 的函数 `input_f`。因为 second 是类 `third` 的基类，first 是 second 的基类，数据成员 `fa` 和 `sa` 可以在类 `third` 的成员函数中使用。虽然在类 `third` 中我们显示这些数据成员。类 third 的函数 `max` 使用三元运算符找出这三个数据成员的最大值并返回最大值，该值在 main 中显示。

### 9.4 多重继承

多重继承在本章开头已有说明。回顾在多重继承图中，派生类可能有多个直接基类。

![](img/c847567204fa5bd1eb37c1263c328704_444_0.png)

图中的图显示了一个类，名为 collectible String。它类似于 Collectible（可以包含在集合中的东西）。它也类似于 String。多重继承是解决这类问题（即派生类具有多个类的属性）的好方法，因为可以轻松形成 Collectible Customer、Collectible Windows 等等。如果特定应用不需要某个类的属性，则可以单独使用该类或与其他类组合使用。因此，以图中所示的层次结构为基础，你可以形成非集合字符串和不是字符串的 collectible。使用单继承无法实现这种灵活性。我们举几个例子以便更好地理解这一观点。

```cpp
/*PROG 9.22 FINDING POWER FROM BASE AND EXPONENT*/
#include <iostream.h>
#include <conio.h>
#include <stdlib.h>
class base
{
protected :
    int ba;
public:
    void input_base()
    {
        cout << "Enter the base : =";
        cin >> ba;
    }
    void show_base()
    {
        cout << "base := " << ba << endl;
    }
};
class exponent
{
protected :
    int exp;
public:
    void input_exp()
    {
        cout << "Enter the exponent : =";
        cin >> exp;
    }
    void show_exp()
    {
        cout << "exponent = " << exp << endl;
    }
};
class power : public base, public exponent
{
    int po;
public :
    void input()
    {
        input_base();
        input_exp();
    };
    void show()
    {
        show_base();
        show_exp();
        int i;
        po = 1;
        for(i = 1; i <= exp; i++)
            po = po * ba;
        cout << "power = " << po << endl;
    }
};

void main()
{
    clrscr();
    power o1;
    o1.input();
    o1.show();
    getch();
}
```

输出：
Enter the base := -5
Enter the exponent := -3
base := -5
exponent = -3
power = -125

说明：该程序很简单。在基类中有一个表示 base 的数据成员 ba，在类 exponent 中有一个表示 exponent 的数据成员 exp。这两个类被类 power 继承，类 power 有两个函数 input 和 show。在这个类的 input 中调用了 base 和 exponent。在 show 函数中，我们使用 for 循环计算幂并显示结果。

```cpp
/*PROG 9.23 FINDING TOTAL MARKS FROM INTERNAL AND EXTERNAL MARKS */
#include <iostream.h>
#include <conio.h>
#include <stdlib.h>
class Internal
{
protected :
    int i_marks;
public :
    void input_im()
    {
        cout << "Enter internal marks : -";
        cin >> i_marks;
        if ((i_marks > 0 && i_marks < 60))
        {
            cout << "Invalid Marks";
            exit(0);
        }
    }
    void show_im()
    {
        cout << "Internal marks :- " << i_marks << endl;
    }
};
class External
{
protected :
    int e_marks;
public :
    void input_em()
    {
        cout << "Enter external marks : -";
        cin >> e_marks;
        if ((e_marks > 0 && e_marks < 60))
        {
            cout << "Invalid Marks";
            exit(0);
        }
    }
    void show_em()
    {
        cout << "External marks :- " << e_marks << endl;
    }
};
class Total : public Internal, public External
{
    int total_marks;
public :
    void input()
    {
        input_im();
        input_em();
    }
    void show()
    {
        show_im();
        show_em();
        total_marks = i_marks + e_marks;
        cout << "Total Marks :- " << total_marks << endl;
    }
};

void main()
{
    clrscr();
    Total tm;
    tm.input();
    tm.show();
    getch();
}
```

**输出：**

```
Enter internal marks : - 56
Enter external marks : - 35
Internal marks : - 56
External marks : - 35
Total Marks : - 91
```

说明：对于学生的内部成绩，我们有一个类 Internal；对于学生的外部成绩，我们有一个类 External。内部成绩必须在 0 到 60 之间，外部成绩必须在 0 到 40 之间。这两个类被类 total 继承，类 total 计算总成绩并显示所有三个成绩：

- (a) Internal
- (b) External 和
- (c) Total

请注意，i_marks 和 e_marks 是 protected 的，因此可以在 total 类中使用。它们可以被类 total 修改。因此，理想情况下 i_marks 和 e_marks。尝试利用这一点，自己创建一个新程序。

### 消除歧义

在多重继承中，当两个基类的函数和数据同名时，在派生类中使用它们会产生歧义。例如，考虑两个类 A 和 B，它们都有名为 show 的函数，函数签名相同，如 void show()。这两个类都被第三个类 C 继承。现在，类 C 如何分别使用类 A 的 show 和类 B 的 show。直接在类 C 中访问 show 函数会产生混淆，不知道我们想引用哪个 show；是类 A 的 show 还是类 B 的 show。在这种情况下，我们可以使用带有类名或函数的作用域解析运算符来访问单个类的函数。因此，在类 C 的成员函数内部，我们可以将类 A 的 show 访问为 A :: show()，将类 B 的 show 访问为 B :: show()。如果函数 show 也在类 C 中定义，且所有 show 都是 public，那么它们可以在 main 中使用 C 类的对象访问，如下所示：

- C o1;
- o1.A::show( ) ; //调用类 A 的 show
- o1.B::show( ) ; //调用类 B 的 show
- o1.show( ) ; // 调用类 C 的 show

请参见下面的示例：

```cpp
/*PROG 9.24 RESOLVING AMBIGUITY IN MULTIPLE INHERITANCE */

#include <iostream.h>
#include <conio.h>

class A
{
protected :
    int num;
public :
    void show()
    {
        cout << "show of A\n";
        cout << "num of A=" << num << endl;
    }
};
```



class B
{
protected :
int num;
public :
void show( )
{
cout <<"show of B"<<endl;
cout <<"num of B="<<num<<endl;
}
};
class C : public A, public B
{
int num;
public :
C( )
{
A::num=20;
B::num=30;
num=40;
}
void show( )
{
cout <<"Show of C "<<endl;
cout <<"num of C="<<num<<endl;
}
};
void main( )
{
clrscr( );
C o1;
o1.A::show( );
o1.B::show( );
o1.show( );
getch( );
}
输出：
show of A
num of A=20
show of B
num of B =30
Show of C
num of C =40

解释：在该程序中，我们有三个类：A、B 和 C。在所有类中，都有一个 int 类型的数据成员 num 和同名签名的函数 show。类 C 中以 A::num 和 B::num 的形式访问 A 和 B 的 num，尽管它们不是静态成员。在 main 中，通过类 C 的对象 o1 访问 A 和 B 类的 show，如下所示：

```
o1.A::show( );
o1.B::show( );
```

### 9.5 层次继承

本章前面的章节已介绍过这种继承方式。当多个类直接访问同一个公共类时，这种继承形式便可见。如有需要，主基类可以单独修改，所有派生类都会看到该效果。下面，我们展示两个此类继承的示例。

/*PROG 9.25 DEMO OF HIERARCHICAL INHERITANCE VER 1*/
#include <iostream.h>
#include <conio.h>
#include <string.h>
class University
{
protected :
char uname[40];
public :
University( )
{
strcpy(uname,"NMIMS University Mumbai");
}
};
class college1 : public University
{
char cname[50];
public :
college1( )
{
strcpy(cname, "MPSTME Shirpur Campus");
}
};

void show_college1()
{
    cout << "College Name : - " << cname << endl;
    cout << "Affiliated to : - " << uname << endl;
};

class college2 : public University
{
    char cname [50];
public :
    college2()
    {
        strcpy(cname,"R C Patel");
    }

    void show_college2()
    {
        cout << "College Name : - " << cname << endl;
        cout << "Affiliated to : - " << uname << endl;
    }
};

void main()
{
    clrscr();
    college1 c1;
    c1.show_college1();
    college2 c2;
    c2.show_college2();
    getch();
}

输出：
College Name : - MPSTME Shirpur Campus
Affiliated to : - NMIMS University Mumbai
College Name : - R C Patel
Affiliated to : - NMIMS University Mumbai

解释：该程序非常简单。我们有一个大学类，其中只有一个数据成员，即名为 uname 的 40 个字符的 char 数组。该类被两个类 college1 和 college2 继承。这两个类显示它们的名称以及它们隶属的大学。

/*PROG 9.26 DEMO OF HIERARCHICAL INHERITANCE VER 2*/
#include <iostream.h>
#include <conio.h>

class Father
{
    float amount;
public :
    Father( )
    {
        amount= 50000;
    }
    float getamount( )
    {
        return amount;
    }
};

class Son1 : public Father
{
    float amount_son1;
    float total;
public :
    Son1( )
    {
        amount_son1= 30000;
    }
    void show( )
    {
        cout <<"Got from father :- "
        << getamount( ) << endl;
        cout <<"Own Investment :- "
        << amount_son1 << endl;
        total = getamount( ) + amount_son1;
        cout <<"Total Investment :- "<<total<< endl;
    }
};

class Son2 : public Father
{
    float amount_son2;
    float total;
public :
    Son2()
    {
        amount_son2=40000;
    }
    void show()
    {
        cout << "\tGot from father :- "
        << getamount() << endl;
        cout << "\tOwn Investment :- "
        << amount_son2 << endl;
        total = getamount() + amount_son2;
        cout << "\tTotal Investment :- " << total << endl;
    }
};

void main()
{
    clrscr();
    Son1 S1;
    cout << "\t++++++++ + Son 1 ++++++++" << endl;
    S1.show();
    Son2 S2;
    cout << "\t**********Son 2**********" << endl;
    S2.show();
    getch();
}

## 输出：

```
++++++++++Son 1++++++++++
Got from father :- 50000
Own Investment :- 30000
Total Investment :- 80000
**********Son 2**********
Got from father :- 50000
Own Investment :- 40000
Total Investment :- 90000
```

![](img/c847567204fa5bd1eb37c1263c328704_454_0.png)

图 9.10. 程序的输出屏幕

解释：父亲帮助 Son1 和 Son2 创业。因此，Son1 和 Son2 两个类都继承了 Father 类，其余部分不言自明。

### 9.6 虚基类

请考虑这样一种情况：我们有一个类 A。这个类 A 被另外两个类 B 和 C 继承。这两个类又被继承到一个新类 D 中。如下图所示：

class A
{
};
class B : public A
{
};
class C : public A
{
};
class D : public C, public B
{
};

![](img/c847567204fa5bd1eb37c1263c328704_454_1.png)

从图中可以看出，类 A 的数据成员/函数被两次继承到类 D 中。一次通过类 B，另一次通过类 C。当类 D 的对象访问类 A 的任何数据/函数成员时，会出现歧义：应该调用哪个数据/函数成员？是通过 B 继承的，还是通过 C 继承的？这会让编译器困惑并报错。为了消除这种歧义，当类 A 在类 B 和类 C 中都被继承时，通过放置关键字 virtual 将其声明为虚基类，如下所示：

class B : virtual public A
{
};
class C : virtual public A
{
};

**注意**：virtual 可以写在 public 之前或之后。现在，数据/函数成员只有一份副本会被复制到类 C 和类 B，类 A 成为虚基类。

虚基类提供了一种在使用多重继承的类层次结构中节省空间并避免歧义的方法。当一个基类被指定为虚基类时，它可以多次充当间接基类，而不会复制其数据成员。其成员的单一副本由所有将其用作虚基类的基类共享。

请参见以下示例：

/*PROG 9.27 DEMO OF VIRTUAL BASE CLASS VER 1*/

#include <iostream.h>
#include <conio.h>
class A
{
public :
int a;
A( )
{
a = 100;
}
};
class B : public virtual A
{
};
class C : virtual public A
{
};
class D : public B, public C
{
};
void main( )
{
clrscr( );
cout << "a = " << (new D)->a << endl;
getch( );
}

输出：
a = 100

解释：类 A 只有一个公共数据成员 a。该类在类 B 和类 C 中被虚拟继承。现在类 B 和类 C 成为虚基类，不会复制数据成员 a。在 main 中，我们使用指针显示 a 的值。

/* PROG 9.28 DEMO OF VIRTUAL BASE CLASS VER 2 */

#include <iostream.h>
#include <conio.h>

class A
{
public :
void show( )
{
cout << "hello from show of A" << endl;
}
};
class B : public virtual A
{
};
class C : virtual public A
{
};
class D : public B, public C
{
};
void main( )
{
clrscr( );
D obj;
obj.show( );
getch( );
}

输出：
hello from show of A

![](img/c847567204fa5bd1eb37c1263c328704_457_0.png)

图 9.11. 程序 9.27 的输出屏幕

解释：在前一个程序中，我们只有一个公共数据成员 a，而在这里我们有一个公共成员函数 show。其余部分很容易理解。

/* PROG 9.29 GENERATING STUDENT REPORT, ELEMENTARY PROGRAM DEVELOPED BY STUDENTS */
#include <iostream.h>
#include <conio.h>
#include <stdlib.h>
class student
{
 char sname[20];
 int rollno;
 public :
 void input_st( )
 {
 cout<<"Enter student name"<<endl;
 cin.getline(sname,20);
 cout<<"Enter the roll number"<<endl;
 cin>>rollno;
 }
 void show_st( )
 {
 cout<<"Name := "<<sname<<endl;
 cout<<"Roll number :="<<rollno<<endl;
 }
};
class Subject :public student
{
 char subject[25];
 public :
 void input_sub( )
 {
 input_st( );
 cin.ignore();
 cout << "Enter the subject name" << endl;
 cin.getline(subject,25);
 }

 void show_sub ()
 {
     show_st ();
     cout << " \nSubject=" << subject << endl;
 }
};

class Internal :virtual public Subject
{
    char subject[25];
protected :
    int i_marks;
public :
    void input_im ()
    {
        cout << "Enter internal marks (0 to 20)" << endl;
        cin >> i_marks;
        if((i_marks > 0 && i_marks < 20))
        {
            cout << "Invalid Marks" << endl;
            exit(0);
        }
    }

    void show_im ()
    {
        cout << "Internal marks=" << i_marks << endl;
    }
};

class External :virtual public Subject
{
    protected :
    int e_marks;
public :
    void input_em ()
    {
        cout << "Enter External marks (0 to 80)" << endl;
        cin >> e_marks;
        if(!(e_marks > 0 && e_marks < 80))





```cpp
{
    cout << "Invalid Marks" << endl;
    exit(0);
}
}
void show_em( )
{
    cout << "External Marks=" << e_marks << endl;
}
};
class Total : public Internal, public External
{
    int total_marks;
public:
    void input( )
    {
        input_sub( );
        input_im( );
        input_em( );
    }
    void show( )
    {
        show_sub( );
        show_im( );
        show_em( );
        total_marks = i_marks + e_marks;
        cout << "Total Marks=" << total_marks << endl;
    }
};
void main( )
{
    clrscr( );
    Total tm;
    tm.input( );
    cout << "\n ++++++++++++ Student Report++++++++++++\n" << endl;
    tm.show( );
    getch( );
}
OUTPUT :
Enter student name
Hari Pandey
Enter the roll number
1001
Enter the subject name
OOP In C++
Enter internal marks (0 to 20)
18
Enter External marks (0 to 80)
75
++++++++++++Student Report++++++++++
Name := Hari Pandey
Roll number := 1001
Subject=OOP In C++
Internal marks =18
External marks =75
Total Marks =93
```

![](img/c847567204fa5bd1eb37c1263c328704_460_0.png)

图 9.12. 程序 9.28 的输出屏幕

![](img/c847567204fa5bd1eb37c1263c328704_460_1.png)

说明：首先我们展示程序中类是如何相关联的。

student 类有两个私有数据成员 sname 和 rollno，以及两个公共成员函数：input_st 和 show_st。该 student 类被 subject 类继承，subject 类只有一个数据成员 subject 和两个函数 input_sub 和 show_sub。输入和显示学生姓名及学号的函数在此类的函数中被调用。subject 类被 Internal 类和 External 类继承，这两个类我们之前已经见过。请注意，这两个类都以虚拟公有方式继承 Subject 类，因此 Subject 类的数据成员在 Total 类中只有一份副本，不会产生歧义。请逐步跟踪程序。它非常容易理解。

### 9.7 继承中的构造函数和析构函数

当基类和派生类中都存在构造函数时，它们是如何被调用的？值又是如何从派生类传递给基类的？我们将在本节中探讨这一点。假设一个单层继承的小例子，其中类 A 被类 B 继承。两个类都有它们的默认构造函数。当创建类 B 的对象时，它会调用类 B 的构造函数，但由于类 B 的父类是 A，因此会先调用类 A 的构造函数，然后再调用该类的构造函数，显然它将使用基类的数据成员。如果不先调用基类的构造函数，基类的数据成员可能会导致意外结果。先调用基类的构造函数允许基类正确设置其数据成员，以便派生类可以使用它们。

在继承中析构函数的情况下，先调用派生类的析构函数，然后再调用基类的析构函数。这是因为，如果先调用基类的析构函数，析构函数可能正在处理基类的数据成员。因此，在基类中销毁它们会导致处理不再存在的数据成员。编译器不允许这样做。这就是为什么先调用派生类的析构函数，以便它可以在处理完基类的任何数据成员后完成自己的工作，并进行自身的清理。

```cpp
/*PROG 9.30 CONSTRUCTOR IN SINGLE LEVEL INHERITANCE VER 1 */

#include <iostream.h>
#include <conio.h>
class first
{
public :
first ()
{
cout<<"Hello from con of first"<<endl;
}
};
class second : first
{
public :
second ()
{
cout<< "Hello from con of second"<< endl;
};
void main()
{
clrscr();
second s;
getch();
}
OUTPUT :
Hello from con of first
Hello from con of second
```

说明：当语句 second s 执行时，它会调用 second 类的默认构造函数。但由于类 first 是 second 的基类，因此会先调用基类的构造函数，然后再调用派生类的构造函数。因此输出如所示。请注意，编译器会隐式调用两个类的构造函数。

```cpp
/*PROG 9.31 CONSTRUCTOR IN SINGLE LEVEL INHERITANCE VER 2 */
#include <iostream.h>
#include <conio.h>
class first
{
public :
first()
{
cout<< "Hello from con of first"<< endl;
}
};
class second : public first
{
public :
second() : first()
{
cout<< "Hello from con of second"<< endl;
}
};
void main( )
{
clrscr( );
second s;
getch( );
}

OUTPUT :
Hello from con of first
Hello from con of second
```

说明：这里当调用类 second 的默认构造函数时，类 second 的默认构造函数显式调用了类 first 的构造函数。虽然如前面程序所示这并非必要，但这是调用基类构造函数的另一种方式。

```cpp
/* PROG 9.32 CONSTRUCTOR & DESTRUCTOR IN SINGLE LEVEL INHERITANCE VER 1 */

#include <iostream.h>
#include <conio.h>

class first
{
public :

first( )
{
cout<< "Hello from con" << endl;
}
~first( )
{
cout<< "Bye Bye from des of first " << endl;
}
};

class second : public first
{
public :

second( ) : first( )
{
cout<< "Hello from con of second" << endl;
}
~second()
{
    cout<< "Bye Bye from des of second"<< endl;
}
void main()
{
    clrscr();
    second s;
    getch();
}
```

OUTPUT :
Hello from con
Hello from con of second
Bye Bye from des of second
Bye Bye from des of first

![](img/c847567204fa5bd1eb37c1263c328704_464_0.png)

![](img/c847567204fa5bd1eb37c1263c328704_464_1.png)

图 9.13. 按下 (Ctrl + F9) 和按下 (Alt + F9) 后程序的输出屏幕

说明：析构函数的调用顺序与构造函数相反。因此，会先调用 second 类的析构函数，然后再调用 first 类的析构函数。

```cpp
/*PROG 9.33 CONSTRUCTOR IN TWO LEVEL INHERITANCE VER 1*/
#include <iostream.h>
#include <conio.h>
class first
{
    public :
    first()
    {
    cout<< "Hello from con of first"<< endl;
    }
};
class second : public first
{
public :
    second ( ) : first( )
    {
        cout << "Hello from con of second" << endl;
    }
};
class third : second
{
public :
    third( ) : second ( )
    {
        cout << "Hello from con of third" << endl;
    }
};
void main( )
{
    clrscr( );
    third t;
    getch( );
}
OUTPUT :
Hello from con of first
Hello from con of second
Hello from con of third
```

**说明：** 当语句 `third t;` 执行时，它会调用其自身类的默认构造函数。但在进入默认构造函数的代码之前，必须先调用类 `second` 的构造函数，因为 `second` 是类 `third` 的基类。在类 `second` 的默认构造函数中，会调用类 first 的默认构造函数，因为 first 是类 second 的基类。因此输出如上所示：

```cpp
/* PROG 9.34 CONSTRUCTOR IN MULTIPLE INHERITANCE VER 1 */
#include <iostream.h>
#include <conio.h>
class first
{
public :
first ()
{
    cout<<"Hello from con first"<<endl;
}
};
class second
{
public :
second()
{
    cout<<"Hello from con of second"<<endl;
}
};
class third : second, first
{
public :
third()
{
    cout<<"Hello from con of third"<<endl;
}
};
void main()
{
    clrscr();
    third t;
    getch();
}
OUTPUT :
Hello from con of second
Hello from con first
Hello from con of third
```

说明：在多重继承中，哪个基类的构造函数会被调用取决于哪个类被首先继承。在这里，在类 third 中，类 first 和 second 的继承方式如下：

class third : second, first

因此，会先调用类 second 的构造函数，然后再调用类 first 的构造函数。请注意，如果类 third 的构造函数写作：

```cpp
third ( ) : first( ), second ( )
{
cout<< "Hello from con of third" << endl;
}
```

那么也会先调用类 second 的构造函数，随后调用类 first 的构造函数。

```cpp
/* PROG 9.35 DEMO OF PARAMETERIZED CONSTRUCTOR IN INHERITANCE VER 1 */
#include <iostream.h>
#include <conio.h>
class first
{
int fa;
public :
first (int x)
{
fa = x;
cout << "Con of first called";
}
void fshow( )
{
cout<< "fa = "<<fa<<endl;
}
};
class second : public first
{
int sa;
public :
second(int a, int b) :first(a)
{
sa=b;
cout<<endl<< "Con of second called"<< endl;
}
void sshow( )
{
fshow( );
cout<< "sa = "<<sa<<endl;
}
};
```



```
void main()
{
clrscr();
second s(10,20);
s.sshow();
getch();
}
OUTPUT:
Con of first called
Con of second called
fa=10
sa=20
```

说明：当语句 `second s(10, 20);` 执行时，对象 s 调用类 second 的带参构造函数并传递参数 10 和 20。在构造函数内部，它们被赋值给 a 和 b。在进入构造函数体之前，`first(a)` 调用类 first 的构造函数并将 a 作为参数传递。在类 first 内部，它被赋值给 fa，并显示 "Con of first called"。当控制进入构造函数并将 b 赋值给 sa。当调用类 second 的 sshow 时，它首先调用类 first 的 fshow。

```
#include <iostream.h>
#include <conio.h>
class first
{
int fa;
public :
first ( int x)
{
fa=x;
cout << "Con of first called" << endl;
}
void fshow( )
{
cout << "fa=" << fa << endl;
}
};
class second : public first
{
int sa;
public :
 second (int a) : first (a%10), sa(a/10)
 {
 cout << "Con of second called" << endl;
 }
 void sshow ()
 {
 fshow();
 cout << "sa=" << sa << endl;
 }
};

void main ()
{
 clrscr ();
 second s(234);
 s.sshow ();
 getch ();
}

OUTPUT:
Con of first called
Con of second called
fa=4
sa=23
```

说明：该程序与前一个相同，但这里我们没有为类 `second` 的构造函数采用两个参数。在此程序的早期版本中，通过统计两个类中的参数个数，我们选择在派生类 `second` 的构造函数中保留参数个数。但在这里，我们只在类 `second` 的构造函数中采用一个参数 234，由 `s` 在形式参数 `a` 中收集。从类 `second` 的这个构造函数中，调用类 `first` 的构造函数并传递 `a%10` 作为参数，`a/10` 被赋值给类 `second` 的 `sa`。

```
#include <iostream.h>
#include <conio.h>
#include <string.h>
class first
{
 int fa;
public :
    first(int x)
    {
        fa=x;
        cout<<"Con of first called"<<endl;
    }
    void fshow( )
    {
        cout<<"fa="<<fa<<endl;
    }
};
class second
{
    int sa;
    float sb;
public :
    second(int a, float b):sa(a),sb(b)
    {
        cout<<"Con of second called"<<endl;
    }
    void sshow( )
    {
        cout<<"sa="<<sa<<endl;
        cout<<"sb="<<sb<<endl;
    }
};
class third :public first, public second
{
    char str[10];
public :
    third(char* s, int x, int y, float z):first(x),
    second(y, z)
    {
        strcpy(str,s);
        cout<<"Con of third called"<<endl;
    }
    void tshow( )
    {
        fshow( );
        sshow( );
        cout << "str=" << str << endl;
    }
};
void main()
{
clrscr();
third t("Welcome",10,20,34.5f);
t.tshow();
getch();
}
```

OUTPUT:
Con of first called
Con of second called
Con of third called
fa=10
sa=20
sb=34.5
str=Welcome

![](img/c847567204fa5bd1eb37c1263c328704_471_0.png)

图 9.14. 程序 9.36 的输出屏幕

说明：当语句 `third t("Welcome", 10, 20, 34.5f);` 执行时，调用类 third 的带参构造函数，并传递 ("Welcome", 10, 20, 34.5f)。在类 t 的构造函数内部，它们分别被收集在形式参数 s、x、y 和 z 中。从类 third 的构造函数中，以 x 作为参数调用类 first 的构造函数。在类 first 中，这个 x 被赋值给 fa，cout 显示 "Con of first called"。控制返回到类 third 的构造函数，现在它以参数 y 和 z 调用类 second 的构造函数。在类 second 的构造函数内部，它们被赋值给 sa 和 sb，并显示 "Con of second called"。当控制返回到类 third 的构造函数时，它进入其函数体并将 s 赋值给 str，显示 "Con of third called"。

### 9.8 包含关系（Containership）

我们可以将一个类的对象创建到另一个类中，该对象将成为该类的成员。类之间这种关系被称为 has_a 关系，因为一个类包含另一个类的对象。目前为止我们所见的继承被认为是 kind_of 或 is_a 关系。

```
#include <iostream.h>
#include <conio.h>
class first
{
public :
void showf()
{
cout << "Hello from first" << endl;
}
};
class second
{
first f;
public :
second()
{
f.showf();
}
};
void main()
{
clrscr();
second s;
getch();
}
OUTPUT:
Hello from first
```

说明：在类 second 中，我们有一个类 first 的对象。这是我们所见的另一种继承类型。这种继承被称为 has_a 关系，因为我们说类 second 有一个类 first 的对象作为其成员。从这个对象 f，我们调用类 first 的函数。

```
#include <iostream.h>
#include <conio.h>
class first
{
private :
int num;
public :
void showf()
{
cout << "Hello from first" << endl;
cout << "num=" << num << endl;
}
int &getnum()
{
return num;
}
};
class second
{
first f;
public :
second()
{
f.getnum() = 20;
f.showf();
}
};
void main()
{
clrscr();
second s;
getch();
}
OUTPUT:
Hello from first
num=20
```

说明：借助包含关系，我们只能使用类的 public 数据成员/函数，而不能使用 protected 或 private。在第一个类中，我们借助 getnum 函数返回了引用。在类 second 的默认构造函数中，我们通过调用函数 getnum 将值 20 赋给第一个类的 num。然后我们展示如果调用 showf。

```
#include <iostream.h>
#include <conio.h>

class first
{
private :
 int num;
public :
 void showf( )
 {
 cout<<"Hello from first"<<endl;
 cout<<"num="<< num <<endl;
 }
 int &getnum( )
 {
 return num;
 }
};

class second
{
 first f;
public :
 second( )
 {
 f.getnum( )= 200;
 f.showf( );
 }
};

void main( )
{
 clrscr( );
 second s;
 getch( );
}

OUTPUT:
Hello from first
num=200
```

说明：借助包含关系，我们只能使用类的 public 数据成员/函数，而不能使用 protected 或 private。在第一个类中，我们借助 getnum 函数返回了引用。在类 second 的默认构造函数中，我们通过调用函数 getnum 将值 200 赋给第一个类的 num。然后我们通过调用 showf 进行展示。

### 9.9 值得思考的要点

- 1. 继承是从现有类派生新类的机制。旧类和新类成对被称为：super-sub、base-derived、parent-child。
- 2. 继承提供了可重用性的概念。一次编写的代码可以在多个不同的类中反复使用。
- 3. C++ 提供对以下内容的支持：单层和多层继承、多重继承、层次继承、混合继承。
- 4. 私有成员永远不会被继承。
- 5. 虚基类用于避免目标派生类中数据成员的重复。
- 6. 在继承层次结构中，首先调用基类的构造函数，然后调用派生类的构造函数。
- 7. 在继承层次结构中，首先调用派生类的析构函数，然后调用基类的析构函数。
- 8. 包含关系允许我们将一个类的对象用作另一个类的成员。这种包含关系提供了 has_a 关系或类嵌套的概念。

### A. 判断题：

- 1. 公有变量可以从程序中的任何位置访问。
- 2. 继承有助于代码维护。
- 3. 派生类通常被称为子类，因为它代表其基类的一个子集。
- 4. 指向基类的指针可以指向该基类的派生类对象。
- 5. 如果未为派生类指定构造函数，则派生类对象将使用基类中的构造函数。
- 6. 派生类对象不能使用点运算符访问基类的公有成员。
- 7. 在多重继承中，所有构造函数按派生顺序的逆序调用，析构函数按相同顺序调用。
- 8. 不能将基类指针赋值给派生类对象。
- 9. 子类可以访问基类的受保护成员，但不能访问私有成员。
- 10. 当多重继承中出现名称冲突时，歧义通过使用作用域解析运算符来解决。
- 11. 被声明为基类友元的函数可以被派生类继承。
- 12. 子类可以访问父类的私有成员，但不能访问受保护成员。

![](img/c847567204fa5bd1eb37c1263c328704_475_0.png)





13. 受保护变量在类内部表现得像私有变量，但在公有继承中可以作为受保护成员被继承。

## B. 回答以下问题

- 1. 什么是继承？如何在 C++ 中进行继承？
- 2. 讨论 C++ 支持的所有不同类型的继承。
- 3. 继承的主要优点是什么？
- 4. 什么是虚基类？为什么需要它？
- 5. 基类的构造函数为什么先于派生类的构造函数调用？
- 6. 派生类的析构函数为什么先于基类的析构函数调用？
- 7. 继承中受保护关键字的作用是什么？请解释。
- 8. 给出混合继承的一个示例。
- 9. 解释消除歧义的方法。

## C. 脑力钻研

- 1. 创建类 Country、State、City 和 Village，并以层次方式排列它们。
- 2. 声明一个类 Vehicle。从此类派生 two_wheeler、three_wheeler 和 four_wheeler 类。使用类的成员函数显示每种车辆的属性。
- 3. 编写一个程序来声明类 A、B 和 C。每个类包含一个 char 数组作为数据成员。应用多重继承。连接类 A 和类 B 的字符串，并将其存储在类 C 中。
- 4. 想象一家 **出版** 公司，它同时发行其作品的图书和有声卡带版本。创建一个类 **出版物**，用于存储出版物的标题（字符串）和价格（类型 **浮点数**）。从此类派生两个类：**图书**，它添加一个 **页数**（类型 **整数**）；以及 **磁带**，它添加以分钟为单位的播放时间（类型 **浮点数**）。这三个类都应具有 **获取数据()** 函数，以从键盘获取其数据，以及 **显示数据()** 函数，以显示其数据。编写 **主函数()** 程序，通过创建图书和磁带类的实例，要求用户使用 **获取数据()** 填充数据，然后使用 **显示数据()** 显示数据，来测试图书和磁带类。
- 5. 从练习-4的 **出版物**、**图书** 和 **磁带** 类开始。添加一个基类 **销售**，它保存三个 **浮点数** 的数组，以便记录特定 **出版物** 过去三个月的美元销售额。包含一个 **获取数据()** 函数，以从用户处获取三个销售金额，以及一个 **显示数据()** 函数，以显示销售数据。修改 **图书** 和 **磁带** 类，使它们同时从 **出版物** 和 **销售** 派生。图书或磁带类的对象应与其他数据一起输入和输出销售数据。编写 **主函数()** 函数，创建一个图书对象和一个磁带对象，并测试它们的输入/输出功能。
- 6. 从 **员工** 类派生一个名为 **员工2** 的类。这个新类应添加一个名为 **补偿** 的类型 **双精度浮点数** 数据项，以及一个名为 **周期** 的 **枚举** 类型，以指示员工是按小时、每周还是每月获得报酬。为简单起见，你可以将 **经理**、**科学家** 和 **劳工** 类更改为从 **员工2** 而不是从 **员工** 派生。但是，请注意，在许多情况下，更符合 OOP 精神的做法是创建一个名为 **补偿** 的单独基类，以及三个新类 **经理2**、**科学家2** 和 **劳工2**，并使用多重继承从原始 **经理**、**科学家** 和 **劳工** 类以及 **补偿** 派生这些类。这样，原始类都不需要修改。

## 对象指针和虚函数

### 10.1 对象指针

我们在书的前面章节中使用过指针，当时使用过指向 int、char、float 和 double 等的指针。类似于指向内置数据类型的指针，我们可以创建指向类对象的指针。要创建指向 demo 类对象的指针，我们写：

```
demo *ptr;
```

这将创建一个 demo 类类型的指针。现在，对于声明为 demo d 的 demo 类对象 d，我们可以将该对象的地址存储到指针 ptr 中，如下所示：

```
ptr = &d;
```

现在，可以使用指针访问 demo 类的任何数据成员或函数，如下所示：

```
ptr->func_name(); and ptr->data_member;
```

由于指针 ptr 包含对象 d 的地址，*ptr 表示对象 d，因此我们也可以写 '(*ptr).func_name' 和 '(*ptr).data_member'；

我们还可以动态创建对象，并将地址存储到指针中，如下所示：

```
demo *ptr = new demo;
```

或者

```
demo *ptr;
ptr = new demo;
```

这里，我们没有像前面那样的对象 d。对象将仅通过指针 ptr 引用。

类似于对象指针，我们可以拥有指向对象数组的指针，或者拥有对象指针数组。要创建指向对象数组的指针，我们可以写：

```
demo d[5];
demo *ptr = d;
```

并且，动态创建对象数组可以写 `demo *ptr = new demo [5];`，它创建一个大小为 5 的对象数组并返回该数组的基地址。第一个对象将作为 ptr[0] 引用，第二个作为 ptr[1]，依此类推。下面是我们迄今所学的几个示例。

```cpp
/*PROG 10.1 DEMO OF POINTER TO OBJECT VER 1*/
#include <iostream.h>
#include <conio.h>
class demo
{
public:
    void show()
    {
    cout << "Hello from show" << endl;
    }
    void bye_bye()
    {
    cout << "BYE BYE" << endl;
    }
};
void main()
{
clrscr();
demo d;
demo *ptr;
ptr = &d;
ptr->show();
ptr->bye_bye();
getch();
}
```

输出：
Hello from show
BYE BYE

解释：语句 demo *ptr; 创建一个 demo 类类型的指针 ptr，它可以存储 demo 类对象的地址。我们创建了一个 demo 类的对象 d，并将该对象 d 的地址赋值给指针 ptr，即 ptr = &d。每当我们有指向对象的指针时，就可以使用指向成员运算符 -> 访问数据成员和函数。现在，我们有 4 种不同的方法来使用对象 d 和指针 ptr 调用 demo 类的函数。

- (a) d.show();
- (b) (&d)->show();
- (c) ptr->show();
- (d) (*ptr).show();

从上面可以看出，&d 和 ptr 是相同的，d 和 *ptr 是相同的。行
demo *ptr;
ptr = &d;
可以合并为 demo *ptr = &d;

```cpp
/*PROG 10.2 DEMO OF POINTER TO OBJECTS VER 2*/
#include <iostream.h>
#include <conio.h>

class demo
{
    public:
    void show()
    {
    cout << "Hello from show" << endl;
    }
    void bye_bye()
    {
    cout << "BYE BYE" << endl;
    }
};

void main()
{
clrscr();
demo *ptr = new demo;
ptr->show();
ptr->bye_bye();
getch();
}
```

输出：
Hello from show
BYE BYE

解释：该程序与前一个程序类似，只有两条语句的小区别。我们用单条语句 demo *ptr = new demo; 替换了之前的三条语句，即：
demo d;
demo *ptr;
ptr = &d;

在这里，demo 类的一个对象被动态创建，并将返回的地址存储在指针 ptr 中。其余部分与前面解释的相同，但请注意，这里我们只有指针 ptr 来引用对象，因为对象是动态创建的，我们可以通过将其地址存储在兼容类型的指针中来引用动态创建的对象。我们不能像前面程序中使用 d 那样通过名称引用它。

```cpp
/*PROG 10.3 DEMO OF POINTER TO OBJECT VER 3*/
#include <iostream.h>
#include <conio.h>
class demo
{
int dx, dy;
public:
demo(int x, int y)
{
dx = x;
dy = y;
}
void show()
{
cout << "dx :=" << dx << endl;
cout << "dy :=" << dy << endl;
}
};
void main()
{
clrscr();
demo *ptr = new demo(10, 20);
(*ptr).show();
getch();
}
```

输出：
dx := 10
dy := 20

解释：行 new demo(10, 20); 通过调用 demo 类的构造函数创建一个动态对象，该构造函数接受两个 int 参数，并返回动态创建对象的地址，该地址存储在指针中。接下来，我们使用 *ptr 调用函数 show。

```cpp
/**PROG 10.4 DEMO OF POINTER TO OBJECTS VER 4*/
#include <iostream.h>
#include <conio.h>
#include <string.h>
#define S 6

class demo
{
char name[30];
public:
demo() {}
demo(char *s)
{
strcpy(name, s);
}
void show()
{
cout << "\n Name := " << name << endl;
}
};
void main()
{
clrscr();
demo *ptr = new demo[S];
demo *temp = ptr;
int i;
char s[30];
for(i = 0; i < S; i++)
{
cout << "\nEnter a number" << endl;
cin.getline(s, 30);
ptr[i] = demo(s);
}
cout << "\n The names are" << endl;
for(i = 0; i < S; i++)
{
temp->show();
temp++;
}
delete [] ptr;
getch();
}
```



## OUTPUT

```
Enter a number
Vijay Nath Pandey
Enter a number
Madhuri Pandey
Enter a number
Anjana Pandey
Enter a number
Man Mohan Pandey
Enter a number
Hari Mohan Pandey
Enter a number
Ranjana Pandey
The names are
Name = Vijay Nath Pandey
Name = Madhuri Pandey
Name = Anjana Pandey
Name = Man Mohan Pandey
Name = Hari Mohan Pandey
Name = Ranjana Pandey
```

## EXPLANATION

在程序中，我们创建了一个指向对象数组的指针，该数组在语句 demo * ptr = new demo [S] ; 中动态创建。数组的地址保存在临时变量中，即 demo *temp = ptr ;。在 for 循环中，我们从用户处获取字符串 s 中的姓名，并使用语句 ptr[i] = demo (s); 初始化每个动态创建的对象。

输入的姓名通过 for 循环显示如下：

```
for(i=0;i<=5;i++) temp++ ; show()
```

最初我们将 ptr 赋值给 temp，现在使用它。由于 temp 包含第一个对象的地址，最初会为第一个对象调用 show，然后 temp 递增（temp++），此时 temp 指向第二个对象，并显示第二个对象的 show，以此类推。

我们完全可以直接使用 ptr 来调用 show 函数。那为什么还要另取一个指针 temp 呢？答案很简单。如果我们使用指针 ptr 来显示姓名，那么在调用 show 之后，ptr 最终会指向内存中的其他位置，而不再是数组的基地址。虽然对本程序来说没问题，但如果你之后要在程序的其他地方使用 ptr，那么就无法通过 ptr 获取对象了。

/*PROG 10.5 INITIALIZING ARRAY OF OBJECTS DYNAMICALLY */
#include <iostream.h>
#include <conio.h>
#include <string.h>

class demo
{
 char *name;
 public:
 demo() { }
 demo(char *s)
 {
 name = new char[strlen(s) + 1];
 strcpy(name,s);
 }

 void show( )
 {
 cout << "Name = " << name << endl;
 }

};

void main( )
{
 demo *ptr[] = {
 new demo("Hari Mohan Pandey"),
 new demo("Man Mohan Pandey"),
 new demo("Vijay"),
 new demo("Ranjana"),
 };

 cout << "The names are" << endl;
 const int S = sizeof(ptr)/sizeof(demo);
 for(int i = 0; i < S; i++)
 {
 ptr[i]->show();
 delete ptr[i];
 }
 getch();
}

OUTPUT :
The names are
Name = Hari Mohan Pandey
Name = Man Mohan Pandey
Name = Vijay
Name = Ranjana

## EXPLANATION : The following code

```
demo *ptr[]={
    new demo("Hari Mohan Pandey"),
    new demo("Man Mohan Pandey"),
    new demo("Vijay"),
    new demo("Ranjana"),
};
```

通过使用 new 运算符并动态调用 char * 类型的单参数构造函数，动态创建四个对象。由此创建的每个对象的地址都存储在 ptr 数组中。ptr 是一个对象指针数组；ptr[0] 给出第一个对象，其数据成员 name 的值为 "Hari Mohan Pandey"，ptr[1] 给出第二个对象，其数据成员 name 的值为 "Man Mohan Pandey"，以此类推。在 main 中，ptr 的大小为 16，因为每个指针长 4 字节，我们有 4 个这样的指针。sizeof(demo) 为 4 字节，因为我们只有一个指针变量 name 数据成员。通过调用 show，我们显式地使用 delete ptr[i] 删除动态创建的对象。注意 delete ptr 或 delete [] ptr 不会起作用。

### 10.2 THIS 指针

this 指针是一个特殊的指针，是一个内置指针。它是一个关键字。它存储上下文中当前对象的地址。也就是说，可以在类的任何地方使用 this 指针引用当前对象。this 指针只能在类内部使用，即只能在类的成员函数内部使用，不能在类外部使用。this 指针是一个常量指针。对于类 demo 的对象，this 指针的类型为 demo* const this。对于类 temp 的对象，this 指针的类型为 temp *const this。当为对象调用非静态成员函数时，对象的地址作为隐藏参数传递给函数。例如，以下函数调用

- `myDate.setMonth(3);`
- 可以解释为：
- `SetMonth(&myDate, 3);`

对象的地址可以在成员函数内部作为 this 指针使用。在引用类成员时，使用 this 指针是合法的，虽然不是必须的。表达式 ("this") 通常用于从成员函数返回当前对象。

### 关于 this 指针的重要要点

- (a) 它是系统使用的隐式指针。
- (b) 它存储当前对象的地址。
- (c) 它是指向对象的常量指针。
- (d) 由 'this' 指针指向的对象可以被解引用和修改。
- (e) 它只能在类的非静态函数中使用。
- (f) this 指针不可修改，不允许对其进行赋值。

/*PROG 10.6 DEMO of this POINTER VER 1*/
#include <iostream.h>
#include <conio.h>
#include <string.h>
class Item
{
 char iname[10];
 int icode;
 float iprice;
public:
 Item(char iname[10], int icode, float iprice)
 {
 strcpy(this->iname,iname);
 this->icode = icode;
 (*this).iprice = iprice;
 }
 void show( )
 {
 cout<<"Item Details"<<endl;
 cout<<"Name = "<<this->iname<<endl;
 cout<<"Code = "<<(*this).icode<<endl;
 cout<<"Price = "<<this->iprice<<endl;
 }
};
void main( )
{
 clrscr( );
 Item I1("Mouse",301,280);
 I1.show( );
 getch( );
}

OUTPUT :
Item Details
Name = Mouse
Code = 301
Price = 280

EXPLANATION : 如前所述，this 指针存储上下文中当前对象的地址。在 main 中，当通过构造函数创建对象 d1 时，this 指针存储对象 d1 的地址。在构造函数内部，你可以注意到形式参数名和数据成员名相同，那么如何将形式参数 icode 的值赋给数据成员 icode 呢？我们不能写 icode = icode。这时 this 指针就派上用场了。我们知道 this 指针在函数中代表对象 d1，因此编写 this->icode 表示对象 d1 的类数据成员，而 icode 指的是形式参数。由于 this 是一个指针，我们必须对数据成员使用指针成员运算符 ->，或者可以对 (*this) 使用点运算符。请注意，在上述程序中编写 this 完全是可选的，但为了让你了解 this 指针的用法，我们编写了这个程序。

/*PROG 10.7 DEMO Of this POINTER VER 2*/
#include <iostream.h>
#include <conio.h>
class demo
{
public :
demo()
{
cout<<"Default constructor is called"<<endl;
cout<<"Address of current object="<<this<<endl;
}
};
void main()
{
clrscr();
demo d1;
cout<<"Address of object d1 in main="<<&d1<<endl;
demo d2;
cout<<"Address of object d2 in main="<<&d2<<endl;
getch();
}

OUTPUT :
Default constructor is called
Address of current object =0x8fd5ff4
Address of object d1 in main=0x8fd5ff4
Default constructor is called
Address of current object =0x8fd5ff2
Address of object d2 in main=0x8fd5ff2

EXPLANATION : 最初，this 指针包含对象 d1 的地址。因此，在构造函数中编写 this 和编写 &d1 显示相同的地址。当对象 d2 是当前对象时，this 指针存储当前对象 d2 的地址，因此在构造函数中编写 this 和编写 &d2 显示相同的地址。

/*PROG 10.8 DEMO OF THIS POINTER VER 3*/

#include <iostream.h>
#include <conio.h>
class Emp
{
float sal;
public :
Emp( )
{
}
Emp(float s)
{
sal = s;
}
Emp compare(Emp);
void show(char * s)
{
cout << s << " " << " " << sal << endl;
}
};
Emp Emp::compare(Emp E)
{
if (this->sal > E.sal)
return *this;
else
return E;
}
void main( )
{
clrscr( );
Emp E1(9500), E2(14000), E3;
E3 = E1.compare(E2);
E1.show("Sal is =");
E2.show("Sal is =");
E3.show("Max sal =");
getch( );
}

OUTPUT :
Sal is = 9500
Sal is = 14000
Max sal = 14000

## 解释：

在程序中，对象 E1 的薪水为 9500，E2 为 14000。这是通过调用单参数构造函数初始化的。当语句 E3=E1.compare(E2) 执行时，E1 调用函数 compare 并按值传递 E2 作为参数。由于 E1 调用了该函数，E1 是当前对象，this 指针存储对象 E1 的地址。因此，对象 E1 和 *this 是相同的。在函数 compare 中，由于 this 指向 E1，表达式 this->sal 表示 E1 的 sal。它可以简单地写为 sal。现在，如果 this->sal 大于 E.sal（实际上是 E2 的 sal），则返回当前对象 *this，否则返回对象 E。

compare 函数的替代代码可以写成：

- 1.
  ```
  Emp Emp::compare(Emp E)
  {
  Emp temp;
  if (sal>E.sal)
  temp.sal=sal;
  else
  temp.sal=E.sal;
  return temp;
  }
  ```

- 2.
  ```
  Emp Emp::compare(Emp E)
  {
  if(this->sal > E.sal)
  return Emp(this->sal);
  else
  return Emp(E.sal);
  }
  ```

### 10.3 C++ 中什么是绑定？

绑定是将函数调用与函数定义实际编写的位置关联的过程。这样，当进行函数调用时，可以确定控制权需要转移到哪里。绑定也称为链接。绑定分为两种类型：



![](img/c847567204fa5bd1eb37c1263c328704_489_0.png)

图 10.1. C++ 中的绑定类型

当在编译时已知哪个函数将响应函数调用时，绑定称为静态绑定、编译时绑定或早期绑定。静态绑定之所以这样命名，是因为在程序执行之前就确定了特定函数可以响应函数调用而被调用。每次程序执行时都会调用相同的函数。由于链接在程序执行之前完成，因此会调用相同的函数。由于链接在编译时完成，因此称为编译时绑定。

当不确定哪个函数将响应函数调用时，绑定会被推迟到程序执行时。在运行时，将决定哪个函数响应函数调用。这种绑定称为晚期绑定、运行时绑定或动态绑定。动态绑定纯粹基于查找指针的地址，由于地址在运行时或程序运行或程序执行时生成，因此这种绑定称为运行时或执行时绑定。

我们之前见过的一种多态形式是：编译时多态，它分为两种类型：
- (a) 函数多态/重载。
- (b) 运算符重载。

我们在这里要学习的另一种多态是运行时多态，在运行时通过检查指针和指针的内容来决定调用哪个函数。在派生类和基类中都有同名函数的情况下，这是必要的。在运行时，将使用指针和对象来决定调用哪个类的哪个函数。在 C++ 中，运行时多态是使用虚函数实现的，这是我们下一个讨论的话题。

### 10.4 虚函数

虚函数是一个成员函数，你希望它在派生类中被重新定义。当你使用指向基类的指针或引用来引用派生类对象时，可以为该对象调用虚函数并执行派生类的函数版本。

虚函数是在函数定义/声明前放置关键字 virtual 而声明的函数。虚函数通常在基类中定义，并在派生类中被重写。派生类根据其要求重写虚函数，并提供仅针对该类的虚拟代码。派生类可以自由决定是否要重写基类中定义的虚函数。虚函数的行为与其他成员函数一样，但当通过基类指针访问时，它们才显示出其重要性。它们是实现 C++ 中运行时多态性的基础。

virtual 关键字仅在基类的函数声明中需要，派生类中的后续声明默认也是虚拟的。

派生类的虚函数版本必须具有与基类相同的参数列表和返回类型。如果这些不同，则该函数不被视为虚函数的重新定义。派生虚函数不能仅通过返回类型与原函数不同。

在深入实际学习虚函数之前，让我们先看几个指向派生类对象的指针示例。

```cpp
/*PROG 10.9 DEMO OF POINTER TO DERIVED CLASS OBJECTS VER 1*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
    void show( )
    {
        cout << "Hello from show of first class" << endl;
    }
};
class second :public first
{
public :
    void show( )
    {
        cout << "hello from show of second class " << endl;
    }
};
void main( )
{
    clrscr( );
    first *ptr;
    first f;
    second s;
    ptr = &f;
    ptr->show( );
    ptr = &s;
    ptr->show( );
    getch( );
}
```

### 输出

Hello from show of first class
Hello from show of first class

### 说明

在该程序中，有两个类 first 和 second。first 类是基类，second 类是派生类，其父类是 first 类。两个类中函数 show 的签名相同。在 main 中，我们创建一个类型为 first 的指针 ptr。最初，我们将 first 类对象 f 的地址赋给 ptr 并调用 show 函数。由于指针是 first 类类型，且 ptr 中存储的是 first 类对象的地址，因此调用 first 类的函数。随后，在同一个指针 ptr 中，我们将 second 类对象的地址赋给 ptr 并调用函数。由于 second 类是 first 类的派生类，first 类是 second 类的基类；在基类 first 类型的指针中，可以存储派生类 second 对象的地址。再次调用基类 show，即 first 类的 show。

这里要建立的概念是：在没有 virtual 关键字（稍后讨论）的情况下，如果我们有基类指针，那么无论指针中存储的是哪种类型对象的地址，都会调用基类版本的函数。

```cpp
/*PROG 10.10 DEMO OF POINTER TO DERIVED CLASS OBJECTS VER 2*/

#include <iostream.h>
#include <conio.h>
class first
{
public :
void show()
{
cout << "Hello from show of first class" << endl;
}
};
class second :public first
{
public :
void show()
{
cout << "Hello from show of second class " << endl;
}
};
void main()
{
clrscr() ;
first *ptr;
first f;
second s;
ptr = &f;
ptr->show();
ptr = &s;
((second*)ptr)->show();
getch();
}
```

### 输出

Hello from show of first class
Hello from show of second class

### 说明

在语句 ((second*) ptr) ->show (); 中，我们将指针 ptr 强制转换为暂时表现为 second 类类型的指针。因此，它调用派生类版本的 show，即调用 second 类的 show 函数。

现在你已经了解了基类指针可以存储派生类对象的地址。但是，如果基类中的函数在派生类中被重写，则只能调用基类的函数。请注意，不能将基类对象的地址存储在派生类指针中。

让我们现在看看虚函数的实际示例。

```cpp
/*PROG 10.11 DEMO OF VIRTUAL FUNCTION VER 1*/

#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void show( )
{
cout << "Hello from show of first class" << endl;
}
};
class second :public first
{
public :
void show( )
{
cout << "Hello from show of second class" << endl;
}
};
void main( )
{
clrscr ();
first *ptr;
first f;
second s;
ptr = &f;
ptr ->show ();
ptr = &s;
ptr ->show ();
getch ();
}
```

### 输出

Hello from show of first class
Hello from show of second class

### 说明

在 first 类中，函数 show 是虚函数。当 virtual 关键字位于函数定义之前，并且相同的函数在派生类中被重写时，让我们看看当我们像之前程序中那样调用它们时会发生什么。最初，ptr 包含 first 类对象 f 的地址。当 ptr->show() 执行时，运行时系统不检查指针的类型，而是检查指针包含哪种类型对象的地址。在这里，指针 ptr 存储的是 first 类对象 f 的地址，因此函数调用 ptr->show() 调用 first 类的 show 函数。在第二种情况下，ptr 存储的是 second 类对象的地址。同样，C++ 运行时系统检查 ptr 的内容，此时 ptr 包含 second 类对象的地址，函数调用 ptr->show() 调用 second 类的 show 函数。

这里要建立的概念是：当存在 virtual 关键字时，函数是通过检查基类指针的内容来调用的，而不是通过检查指针的类型。

```cpp
/*PROG 10.12 DEMO OF VIRTUAL FUNCTION VER 2*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void show( )
{
cout << "Hello from show of first class" << endl;
}
void display( )
{
cout << "Hello from display of first class" << endl;
}



};
class second : public first
{
public :
void show()
{
cout << "Hello from show of second class" << endl;
}
void display()
{
cout << "Hello from display of second class" << endl;
}
};
void main()
{
clrscr ();
first *ptr;
first f;
second s;
ptr = &f;
ptr->show ();
ptr->display ();
ptr = &s;
ptr->show ();
ptr->display ();
getch ();
}
```

## 输出：

Hello from show of first class
Hello from display of first class
Hello from show of second class
Hello from display of first class

## 解释：

函数 show 是虚函数，并在派生类 second 中被重写。函数 display 在基类 first 中不是虚函数。因此在 main 中，执行以下语句后：

```
ptr = &f;
ptr->show ();
ptr->display ();
```

将调用类 first 的 show()，同时也会调用类 first 的 display。当执行以下语句时：

```
ptr = &s;
ptr ->show();
ptr -> display();
```

将调用类 second 的 show，因为 show 在类 second 中是虚函数，并且通过检查指针 ptr 的内容来调用函数。由于 display 在基类 first 中不是虚函数，因此将通过检查指针的类型来调用函数，所以将调用类 first 的 display。

### 10.5 虚函数的工作原理

我们已经了解到，在虚函数的情况下，调用的函数取决于存储在基类指针中的对象类型，并在运行时确定。我们所学的一切似乎都很容易理解，但事情在内部是如何发生的还有待了解。在这里，我们将讨论实际函数在运行时是如何被调用的。

每当在类中创建虚函数时，就会为该类及所有继承该类的类创建一个 VTABLE（虚表）。VTABLE 内部存储所有虚函数的地址。如果派生类重写了基类中定义的虚函数，则派生类函数的地址会写入派生类的 VTABLE。如果派生类未重写虚函数，则基类虚函数的地址会放入 VTABLE 中。

一个名为 vptr（虚指针）的特殊指针指向 VTABLE 的第一个条目。当从基类指针调用函数时，编译器会检查指针的内容。内容将是基类或派生类对象的地址。从这个对象地址，可以获得 VPTR 的地址。一旦知道 VPTR 的地址，就可以从该类的 VTABLE 中调用相应的函数。

但上述所有内容均由编译器在内部完全维护。你无需担心内部是如何实现的。但你必须了解 VPTR 和 VTABLE 以及虚函数是如何被调用的。

/*PROG 10.13 DEMO OF VIRTUAL FUNCTION VER 3*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void show()
{
cout <<"Hello from show of first class"<< endl;
}
virtual void display()
{
cout<< "Hello from display of first class" <<endl;
}
void fun( )
{
    cout<< "Hello from fun of first" <<endl;
}
};
class second :public first
{
public :
    void show( )
    {
        cout<< "Hello from show of second class" << endl;
    }
    void fun( )
    {
        cout<< "Hello from fun of second class" << endl;
    }
};
class third :public first
{
public :
    void display( )
    {
        cout<< "Hello from display of third class" << endl;
    }
    void fun( )
    {
        cout<< "Hello from fun of third class" << endl;
    }
};
void main( )
{
    clrscr( );
    first *ptr;
    first f;
    second s;
    third t;
    ptr= &f;
    ptr->show( );
    ptr->display();
    ptr->fun();
    ptr = &s;
    ptr->show();
    ptr->display();
    ptr->fun();
    ptr = &t;
    ptr->show();
    ptr->display();
    ptr->fun();
    getch();
}
```

## 输出：

Hello from show of first class
Hello from display of first class
Hello from fun of first
Hello from show of second class
Hello from display of first class
Hello from fun of first
Hello from show of first class
Hello from display of first class
Hello from show of third class
Hello from fun of first

## 解释：

解释基于 VPTR 和 VTABLE。函数 show 和 display 在类 first 中是虚函数，而 fun 不是虚函数。类 second 只重写了 fun 和 show。类 third 重写了 display 和 fun。所有三个类的 VTABLE 如下所示。请注意 VTABLE 中不同函数的地址。类 first 的 VTABLE 无需解释。类 second 重写了虚函数 show 但未重写 display，因此在第二个类的 VTABLE 中放入了类 second 的 show 地址和类 first 的 display 地址。同样，对于类 third 的 VTABLE，放入了类 first 的 show 地址和类 third 的 display 地址。所有三个 VTABLE 都有各自独立的 VPTR。

在上面显示的代码中，当 ptr 包含对象 f 的地址时，编译器从 ptr 的内容中找出类 first 的 VPTR 地址，并调用类 first 的函数。

![](img/c847567204fa5bd1eb37c1263c328704_497_0.png)

当 ptr 包含对象 s 的地址时，编译器从 ptr 的内容中找出类 second 的 VPTR 地址，并调用第二个类 VTABLE 中的函数。

![](img/c847567204fa5bd1eb37c1263c328704_498_0.png)

当 ptr 包含对象 t 的地址时，编译器从 ptr 的内容中找出类 third 的 VPTR 地址，并调用第三个类 VTABLE 中的函数。

![](img/c847567204fa5bd1eb37c1263c328704_498_1.png)

请注意，fun 在 first 类中不是虚函数，因此无论指针 ptr 包含什么，都将调用 first 的 fun。

/*PROG 10.14 DEMO OF VIRTUAL FUNCTION VER 3 */

#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void show( )
{
cout<<"Hello from show first class"<< endl;
}
void display( )
{
cout<<"Hello from display of first class"<< endl;
}
};
class second : public first
{
};
void main( )
{
clrscr( );
first *ptr;
first t;
second s;
ptr = &t;
ptr->show( );
ptr->display( );
ptr = &s;
ptr->display();
getch();
}
```

## 输出：

Hello from show first class
Hello from display of first class
Hello from show first class
Hello from display of first class

## 解释：

当函数在派生类中不存在时，无论是否有 virtual 关键字，都会调用基类版本的函数。因此输出如上。

/*PROG 10.15 DEMO OF VIRTUAL FUNCTION VER 4*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void show( )
{
cout<<"Hello from show of first class"<<endl;
}
virtual void display( )
{
cout<<"Hello from display of first class"<<endl;
}
void fun( )
{
cout<<"Hello from fun of first"<<endl;
}
};
class second :public first
{
public :
virtual void show( )
{
cout<<"Hello from show of second class"<<endl;
}
virtual void fun( )
{
cout << "Hello from fun of second class" << endl;
}
};
void main()
{
    clrscr();
    first *ptr;
    first f;
    second s;
    ptr = &f;
    ptr->show();
    ptr->display();
    ptr->fun();
    ptr = &s;
    ptr->show();
    ptr->display();
    ptr->fun();
    getch();
}
```

## 输出：

Hello from show of first class
Hello from display of first class
Hello from fun of first
Hello from show of second class
Hello from display of first class
Hello from fun of first

## 解释：

在以下语句中，很明显将调用类 first 的所有函数：

```
ptr=&f;
ptr->show();
ptr->display();
ptr->fun();
```

在派生类 second 中重写时再次将函数声明为 virtual，会使该函数在该类被继承时对下一个类仍为虚函数。show 在 first 类中是虚函数，并在 second 类中被重写，因此将调用 second 类的 show。fun 在 first 类中不是虚函数，因此将调用 first 类的 fun。函数 display 仅存在于 first 类中，因此显然将调用它。所以输出如上。





/*PROG 10.16 DEMO OF VIRTUAL FUNCTION VER 5 */
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void show( )
{
cout<<"Hello from show of first class"<< endl;
}
};
class second : public first
{
public :
void show( )
{
cout<<"Hello from show of second class"<< endl;
}
};
class third : public first
{
public :
void show( )
{
cout<<"Hello from show of second class"<< endl;
}
void fun( )
{
cout<<"Hello from fun of third class"<< endl;
}
};
void main( )
{
clrscr( );
first *ptr;
first f;
second s;
third t;
ptr = &f;
ptr->show();
ptr->fun(); //line 1
ptr = &s;
ptr->show();
ptr->fun(); //line 2
ptr = &t;
ptr->show();
ptr->fun(); //line 3
getch();
}
```

OUTPUT :
ERROR IN THE PROGRAM

EXPLANATION : The function fun is not present in the first class. So the line 1, 2 and 3 causes error in the program.

/**PROG 10.17 DEMO OF VIRTUAL FUNCTION VER 6*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
void show()
{
cout<<"Hello from show of first class"<<endl;
}
};
class second : public first
{
public :
virtual void show()
{
cout<<"Hello from show of second class"<<endl;
}
};
class third :public second
{
public :
void show()
{
    cout << "Hello from show of third class" << endl;
}
};

void main()
{
    clrscr();
    first *fptr;
    first f;
    second s, *sptr;
    third t;
    fptr = &f;
    fptr->show();
    fptr = &s;
    fptr->show();
    sptr = &s;
    sptr->show();
    sptr = &t;
    sptr->show();
    getch();
}
```

OUTPUT :

Hello from show of first class
Hello from show of first class
Hello from show of second class
Hello from show of third class

EXPLANATION :

The function show is not virtual in the class first and first is the base class for class second. So the statement
fptr = &s;
fptr->show ();
Executes show of class first will be called. The class second is the base class for class third. In class second show is virtual and this show in class third is overriden. In the statement
sptr = &s;
sptr->show ();
sptr contains the address of second class object so function show of class second is called. In the following statements as :
sptr = &t;
sptr->show ();
sptr contains the address of object of class third. As show is virtual in the class second so function of class third will be called.

### 10.6 RULES FOR VIRTUAL FUNCTION

There are some rules for using virtual functions. You must keep these rules in your mind when you are dealing with virtual functions failing which compiler may flash errors. The rules are :

- 1. They cannot be declared outside the class *i.e.*, must be member of some class.
- 2. They can be called using object pointers and even using objects but actual works can be seen only with pointers.
- 3. They cannot be declared as static.
- 4. Virtual constructor is not possible but we can have virtual destructor.
- 5. A virtual function can be friend to another class.
- 6. Making a virtual function in base class is simply a choice for the derived class. The derived class may or may not override virtual function of the base class.
- 7. In the absence of virtual keyword, the function to be invoked is determined by the type of pointer. The compiler does not check what type of object is stored in the pointer.
- 8. When virtual keyword is present, functions are called on the basis of which type of object pointer hold in it.
- 9. Never use ++ or -- operator on pointer of base class pointer to get the next object of derived class. It will only forward/backward the pointer relative to its own class type.
- 10. Pointers follow the hierarchy of inheritance and pay regards to the older. That is, we can store in a pointer of base class address of any derived class object, but in a pointer of derived class we cannot store object of first class.

### 10.7 PURE VIRTUAL FUNCTION AND ABSTRACT CLASS

A pure virtual function is a function which has its body set to 0 *i.e.*, the pure virtual function does not have any body. A function declared in a way as shown :

```
virtual void set ( ) =0;
```

It is known as pure virtual function. Here = 0 does not mean that function show is equal to 0. It simply means that the virtual function show has no body. The pure virtual function act as an interface and any class which inherits the class in which pure virtual function is present, has to provide the implementation for the function show.

Any class which contains at least a pure virtual function is termed as an abstract class. An abstract class is a class whose objects cannot be created. As its objects cannot be created, this class has to be inherited by some other class. The derived class must define the implementation of all the pure virtual function presents in the class. If the derived class does not define all the pure virtual function than derived class also becomes abstract class. It is not necessary that all functions in an abstract class must be pure virtual. An abstract class may have other virtual or non-virtual functions, data members which may be used by the objects of derived classes. As said earlier objects of an abstract class cannot be created but pointers and references of an abstract class can be created.

The concept behind abstract class is to force derived classes to redefine pure virtual functions as per their requirements and features they posses.

/*PROG 10.18 DEMO OF PURE VIRTUAL FUNCTION VER 1*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
    void virtual show()=0;
};
class second : public first
{
public :
    void show( )
    {
        cout << "show of second class" << endl;
    }
};
void main( )
{
    first *ptr=new second;
    ptr->show( );
    getch( );
}
OUTPUT :
show of second class
```

EXPLANATION : The declaration `void virtual show()=0;` tells the compiler that **show** is a **pure virtual function** as function show has no body. In other way body is equal to **0**. This makes class first as **abstract class** whose objects cannot be created but pointer & references can be. Any class which inherits an abstract class has to provide the definition of function show. The class **second** inherits class first and provide the definition for show. In the main we create a pointer of first and in it assign the address of dynamically created object of second class. Later we call function show. Show of class **second** will be called.

/*PROG 10.19 DEMO OF PURE VIRTUAL FUNCTION VER 2*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
    void virtual show() =0;
};
class second :public first
{
public :
void show( )
{
cout << "Show of second" << endl;
}
};
class third :public first
{
};
void main( )
{
first *ptr=new second;
ptr->show( );
ptr=new third; // line causes error
ptr->show( );
}
```

OUTPUT :
ERROR MESSAGE
Cannot create instance of abstract class 'third'

EXPLANATION : The class first has one pure virtual function show, so class first becomes abstract class. The class second inherits class first and provides implementation of function show. The class third also inherits function first but does not provide implementation of show, so class third becomes abstract class. In the main we are trying to create object of third class which is an abstract class. This causes error as we cannot create object of an abstract class.

/*PROG 10.20 DEMO OF PURE VIRTUAL FUNCTION VER 3*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
void virtual show() =0;
};
class second :public first
{
public :
void show( )
{
cout << "Show of second" << endl;
}
};
class third :public first
{
public :
void show( )
{
cout << "Show of third" << endl;
}
};
void main( )
{
clrscr( );
second s;
third t;
int i;
first *ptr[]={&s,&t};
for(i=0;i<2;i++ )
ptr[i]->show( );
getch( );
}
```

OUTPUT :
Show of second
Show of third

**EXPLANATION :** Both class second and class third provides the implementation for pure virtual function show. In the main we create an object of class second s and an object of class third t. We create an array of pointers of class first type and in it store the addresses of object s and object t. As class first is the base class for both classes second and class third, we can do the following operation :
first *ptr [] = { &s, &t};
In the for loop when i=0 we have the expression ptr[0]->show as ptr[0] contains the address of second class object so show of second class is called. When i=1 we have the expression ptr[1] ->show as ptr[1] contains the address of third class object so show of third class is called.





## /*PROG 10.21 纯虚函数演示 版本 4*/

```cpp
#include <iostream.h>
#include <conio.h>
class first
{
public :
void virtual show( )=0;
};
class second :public first
{
public :
void show( )
{
cout << "Show of second" << endl;
}
};
class third :public first
{
public :
void show( )
{
cout << "Show of third" << endl;
}
};
void main( )
{
clrscr( );
second s;
third t;
int i;
first & fre1 = s;
first & fre2 = t;
fre1.show( );
fre2.show( );
getch( );
}
```

### 输出:
Show of second
Show of third

### 说明:
该程序与前一个程序类似，不同之处在于，我们没有使用指针，而是创建了两个 first 类类型的引用变量，并在其中分别赋值为 second 类和 third 类的引用对象，如下所示：
first & fre1 = s;
first & fre2 = t;
因此，当执行 fre1.show( ) 时，会调用 second 类的 show 函数；当执行 fre2.show( ) 时，会调用 third 类的 show 函数。

## /*PROG 10.22 纯虚函数演示 版本 5 */

```cpp
#include <iostream.h>
#include <conio.h>
class first
{
public :
void virtual show( )=0;
void disp( )
{
cout << "Display of first" << endl;
}
virtual void silly( )
{
cout << "Silly of first" << endl;
}
};
class second : public first
{
public :
void show( )
{
cout << "Show of second" << endl;
}
void disp( )
{
cout << "Display of second" << endl;
}
};
class third : public first
{
public :
void show( )
{
    cout << "Show of third" << endl;
}
void silly( )
{
    cout << "silly of third" << endl;
}
};
void main( )
{
    clrscr( );
    second s;
    third t;
    int i;
    first *ptr[] = { &s, &t };
    for(i = 0; i < 2; i++ )
    {
        ptr[i]->show( );
        ptr[i]->silly( );
        ptr[i]->disp( );
    }
    getch( );
}
```

### 输出:
Show of second
Silly of first
Display of first
Show of third
silly of third
Display of first

### 说明:
该程序表明，除了创建纯虚函数将类设为抽象类之外，在抽象类中也可以编写普通函数。在 first 类中有三个函数：

- (a) show( ) 是纯虚函数，
- (b) disp( ) 是普通函数
- (c) silly( ) 是虚函数。

second 类提供了 show 函数的实现，并重写了 disp 函数。

third 类也提供了 show 函数的实现，并重写了 first 类中的 silly 函数。

在 main 函数中，我们将 second 类和 third 类对象的地址赋给 first 类指针数组，如下所示：

```cpp
first * ptr [] = { &s, &t};
```

在 for 循环中，当 i=0 时，ptr[0] 指向 second 类类型的对象，此时对以下函数的调用：

```cpp
ptr[0]->show ();
ptr[0]->silly ();
ptr[0]->disp ();
```

将调用 second 类的 show 函数，这从代码中很明显。silly 在 first 类中是虚函数，但在 second 类中未被重写，因此将调用 first 类的 silly 函数。disp 在 second 类中未被重写，且 disp 在 first 类中不是虚函数，因此将调用 first 类的 disp 函数。

现在当 i = 1 时，ptr[1] 指向 third 类类型的对象。对于以下函数调用：

```cpp
ptr[1]->show ();
ptr[1]->silly ();
ptr[1]->disp ();
```

将调用 third 类的 show 函数，这从代码中很明显。silly 在 first 类中是虚函数，并在 third 类中被重写，因此将调用 third 类的 silly 函数。disp 在 third 类中未被重写，且 disp 在 first 类中不是虚函数，因此将调用 first 类的 disp 函数。

## /*PROG 10.23 查找各种昆虫的飞行状态 */

```cpp
#include <iostream.h>
#include <conio.h>

class Insect
{
public :
    virtual void flystatus( )=0;
};
class Cockroach :public Insect
{
public :
    void flystatus( )
    {
        cout << "Cockroach can fly" << endl;
    }
};
class Termite :public Insect
{
public :
void flystatus( )
{
cout << "Termite cannot fly" << endl;
}
};
class Grasshopper :public Insect
{
public :
void flystatus( )
{
cout << "Grasshopper can fly" << endl;
}
};
class Ant : public Insect
{
public :
void flystatus( )
{
cout << "Ant cannot fly" << endl;
}
};
void main( )
{
clrscr( );
Insect *ptr[4];
ptr[0]=new Cockroach;
ptr[1]=new Termite;
ptr[2]=new Grasshopper;
ptr[3]=new Ant;
for(int i = 0; i < 4; i++ )
ptr[i]->flystatus( );
getch( );
}
```

### 输出:
Cockroach can fly
Termite cannot fly
Grasshopper can fly
Ant cannot fly

### 说明:
Insect 类声明了一个纯虚函数 flystatus。任何继承该类的类都必须重新定义此函数，并说明其飞行状态，即能否飞行。Insect 类被 4 个不同的类继承，分别是 Cockroach、Termite、Grasshopper 和 Ant。每个类都应提供 flystatus 函数的实现。在 main 函数中，我们创建一个 Insect 类类型的指针数组 ptr。在数组的每个位置，我们分配各种派生类的动态创建对象，如下所示：
ptr[0] = new Cockroach;
ptr[1] = new Termite;
ptr[2] = new Grasshopper;
ptr[3] = new Ant;
在 for 循环中，当使用指针数组 ptr 调用 flystatus 函数时，将调用各个类相应的 flystatus 函数。

## /*PROG 10.24 查找蔬菜的颜色及其生长位置 */

```cpp
#include <iostream.h>
#include <conio.h>

class Vegetable
{
public :
virtual void color( ) = 0;
virtual void wh_grow( ) = 0;
};
class Spinach : public Vegetable
{
public :
void color( )
{
cout << "Color of spinach is green" << endl;
}
void wh_grow( )
{
cout << "Spinach grows above ground" << endl;
}
};
class Potato : public Vegetable
{
public :
void color( )
{
cout << " Color of Potato is white" << endl;
}
void wh_grow()
{
    cout << "Potato grows underground" << endl;
}
};
class Onion :public Vegetable
{
public :
    void color( )
    {
        cout << "Color of Onion is red " << endl;
    }
    void wh_grow( )
    {
        cout << "Onion grows underground" << endl;
    }
};
class Tomato :public Vegetable
{
public :
    void color( )
    {
        cout << "Color of Tomato is red" << endl;
    }
    void wh_grow( )
    {
        cout << "Tomato grows above ground" << endl;
    }
};
void main( )
{
    clrscr( );
    Vegetable *ptr[4];
    ptr[0]=new Spinach;
    ptr[1]=new Potato;
    ptr[2]=new Onion;
    ptr[3]=new Tomato;
    for(int i = 0; i < 4; i ++ )
    {
        ptr[i]->color( );
        ptr[i]->wh_grow( );
    }
    getch( );
}
```

### 输出:
Color of spinach is green
Spinach grows above ground
Color of Potato is white
Potato grows underground
Color of Onion is red
Onion grows underground
Color of Tomato is red
Tomato grows above ground

### 说明:
Vegetable 类声明了两个纯虚函数。color 函数用于查找蔬菜的颜色，wh_grow 用于查找蔬菜是在地下还是地面上生长。任何继承 Vegetable 类的类都必须重新定义这些函数，并说明蔬菜的颜色及其生长位置。Vegetable 类被 4 个不同的类继承，分别是 Spinach、Potato、Onion 和 Tomato。每个类都提供了这两个函数的实现。在 main 函数中，我们创建一个 Vegetable 类类型的指针数组 ptr。在数组的每个位置，我们分配各种派生类的动态创建对象，如下所示：

```cpp
ptr[0]=new Spinach;
ptr[1]=new Potato;
ptr[2]=new Onion;
ptr[3]=new Tomato;
```

### /*PROG 10.25 检查甜点是否以玛瓦作为主要成分 */

```cpp
#include <iostream.h>
#include <conio.h>

class Sweet
{
public :
virtual void mawastatus( ) =0;
};
class Burfi :public Sweet
{
public :
void mawastatus( )
{
cout << "Burfi has mawa as one of its main ingredient" << endl;
}
};
class Kajukatli : public Sweet
{
public :
void mawastatus( )
{
cout << "Kajukatli does not have mawa as one of its main ingredient" << endl;
}
};
class Jalebee : public Sweet
{
public :
void mawastatus( )
{
cout << "Jalebee does not have mawa as one of its main ingredient" << endl;
}
};
class Rasgulla : public Sweet
{
public :
void mawastatus ( )
{
cout << "Rasgulla does not have mawa as one of its main ingredient " << endl;
}
};
void main( )
{
clrscr( );
Burfi B;
Kajukatli k;
Jalebee J;
Rasgulla R;
Sweet *ptr[4]={&B,&k,&J,&R};
for(int i = 0; i < 4; i++)
{
ptr[i]->mawastatus( );
}
getch( );
}
```





输出：
Burfi has mawa as one of its main ingredient
Kajukatli does not have mawa as one of its main ingredient
Jalebee does not have mawa as one of its main ingredient
Rasgulla does not have mawa as one of its main ingredient

解释：类 Sweet 声明了一个纯虚函数 mawastatus。任何继承此类的类都必须重定义此函数，并说明它们是否将 mawa 作为主要成分之一。此类 Sweet 被 4 个不同的类继承，即 Burfi、Kajukatli、Jalebee 和 Rasgulla。每个类都提供了函数 mawastatus 的实现。在 main 中，我们创建了一个类 Sweet 类型的指针数组 ptr。我们还创建了 4 个派生类的对象。在指针数组 ptr 中，我们分配这些对象的地址。

```cpp
Burfi B;
Kajukatli k;
Jalebee J;
Rasgulla R;
Sweet *ptr[4]={&B,&k,&J,&R};
```

在 for 循环中，当我们使用指针数组 ptr 调用函数 mawastatus 时，将调用每个类各自的 mawastatus 函数。

## 10.8 对象切片

对象切片是指当将派生类对象赋值给基类对象时，移除对象中派生部分的过程。仅将基类数据复制到派生类对象。请考虑以下两个类：

```cpp
class A
{
public :
int Ax, Ay;
};
class B :public A
{
public :
int Bx;
};
```

通过继承，类 A 的公共数据成员 Ax 和 Ay 被复制到类 B。当在 main 中我们这样写时：

```cpp
B b1; A a1;
a1=b1;
```

仅将对象 b1 中从类 A 继承的数据成员赋值给对象 a1。对象 b1 的数据成员 Bx 未被复制。也就是说，我们说对象 b1 被切片了。

```cpp
/*PROG 10.26 DEMO OF OBJECT SLICING VER 1*/
#include <iostream.h>
#include <conio.h>
class demo
{
public :
void show_demo( )
{
cout << "Hello from show of demo" << endl;
}
};
class der_demo :public demo
{
public :
void show_der( )
{
cout << "Hello from show of der_demo" << endl;
}
};
void main( )
{
clrscr( );
demo d1;
der_demo d2;
d1=d2;
d1.show_der( );
getch( );
}
```

输出：
错误消息
'show_der' is not a member of 'demo'

解释：在 main 函数中，当将派生类 der_demo 的对象 d2 赋值给基类 demo 的对象 d1 时，仅将基类的继承部分赋值给 d1。虽然函数通常不是对象的一部分，但一个类的函数可以从该类的对象或派生类的对象中调用。在这里，从 d1 我们无法调用派生类的函数 show_der。

```cpp
/*PROG 10.27 DEMO OF OBJECT SLICING VER 2*/
#include <iostream.h>
#include <conio.h>
class demo
{
public :
    int bx,by;
    demo(int x,int y)
    {
        bx=x;
        by=y;
    }
    demo() {}
};
class der_demo :public demo
{
public :
    int dx;
    der_demo(int x,int y,int z) :demo(x,y),dx(z)
    {
    }
};
void main( )
{
    clrscr( );
    der_demo d2(10,20,30);
    demo d1;
    d1=d2;
    cout << "d1.bx = " << d1.bx << "d1.by = " << d1.dx;
    getch( );
}
```

输出：
错误消息
error: 'dx' is not a member of demo

解释：类 demo 包含两个数据成员 bx 和 by，而 der_demo 只有一个数据成员 dx。当在 main 中我们写 d1=d2 时，仅将继承的数据成员 bx 和 by 赋值给对象 d1。来自 d2 的数据成员 dx 未被赋值给 d1。实际上，对象 d2 被切片了。因此，你无法从 demo 类的对象中调用 dx。

### 10.9 关于虚函数的一些事实

```cpp
/*PROG 10.28 CALLING VIRTUAL FUNCTION EXPLICITLY */
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void show( )
{
cout << "In show of first" << endl;
}
};
class second :public first
{
public :
void show( )
{
cout << "In show of second" << endl;
}
};
void main( )
{
clrscr( );
first f;
f.show( );
second s;
s.show( );
getch( );
}
```

输出：
In show of first
In show of second

解释：该程序的基本目的是简单地展示，可以使用类的对象显式调用虚函数。虚函数机制仅在对象指针的情况下起作用。

```cpp
/*PROG 10.29 PURE VIRTUAL FUNCTION CAN HAVE BODY */
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void show( ) = 0
{
cout<<"In show of first"<<endl;
}
};
class second :public first
{
public :
void show( )
{
cout<<"In show of second"<<endl;
}
};
void main( )
{
clrscr( );
first *ptr = new second;
ptr->show( );
getch( );
}
```

**输出：**
In show of second

**解释：** 该程序的唯一目的是展示，纯虚函数可以有函数体，但无论如何都无法使用这个函数体。

```cpp
/*PROG 10.30 CALLING VIRTUAL FUNCTION FROM CONSTRUCTION VER 1*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void silly( )
{
    cout<<"Hello from silly of first"<<endl;
}
first()
{
    silly();
}
};
class second : public first
{
public :
void silly( )
{
    cout<<"Hello from silly of second"<<endl;
}
};
void main( )
{
    clrscr( );
    (new second);
    getch( );
}
```

输出：
Hello from silly of first

解释：在上述程序中，当创建 second 类的对象时，首先调用 first 类的构造函数，然后调用 second 类的构造函数。在 first 类中，我们正在调用函数 silly()，该函数已在派生类 second 中被重写。由于派生类 second 将在其构造函数被调用时构造，此时编译器对 second 类中存在的 silly 函数一无所知。因此，调用的是基类 first 版本的 silly。

```cpp
/*PROG 10.31 CALLING VIRTUAL FUNCTION FROM CONSTRUCTOR VER 2*/
#include <iostream.h>
#include <conio.h>

class first
{
public :
virtual void silly( )
{
    cout<<"Hello from of first"<< endl;
}
first()
{
    silly();
}
};
class second :public first
{
public :
    second()
    {
        silly();
    }
    void silly( )
    {
        cout<<"Hello from silly of second"<< endl;
    }
};
void main( )
{
    clrscr( );
    second s;
    getch( );
}
```

输出：
Hello from of first
Hello from silly of second

解释：从程序中可以清楚地看出，我们正在从两个类的构造函数中调用 silly 函数。first 类的 silly 从 first 类的构造函数中被调用。由于 silly 在 second 类中定义，并从其构造函数中调用，因此也会调用 second 类的 silly。我们只是遵循了继承中构造函数的正常调用顺序。

### 10.10 虚析构函数

在 C++ 中不存在虚构造函数的概念，但可以有虚析构函数。在构造函数和析构函数的正常调用序列中，它们遵循之前讨论过的基本规则，即，基类的构造函数首先被调用，派生类的析构函数首先被调用，即使基类中的析构函数是虚函数。请参阅下面的程序以便更好地理解。

```cpp
/*PROG 10.32 DEMO OF VIRTUAL DESTRUCTOR VER 1*/

#include <iostream.h>
#include <conio.h>

class first
{
public :
first()
{
cout << "First con called" << endl;
}
virtual ~first()
{
cout << "First des called" << endl;
}
};

class second : public first
{
char *ptr;
public :
second()
{
ptr=new char[10];
cout << "Second con called" << endl;
}
~second()
{
cout << "Second des called" << endl;
delete ptr;
}
};

void main()
{
clrscr();
second s;
getch();
}
```

```text
OUTPUT :
(First run)
First con called
Second con called
Press (Alt+F5) to see the function of virtual destructor which are given below :
First con called
Second con called
Second des called
First des called
```

**解释：** 输出很容易理解。请注意，析构函数是虚函数，但输出符合我们的预期。基类的构造函数首先被调用，派生类的析构函数首先被调用。

我们之前已经看到，虚函数机制仅在指针的情况下起作用。虚析构函数也是如此。但在告诉你虚析构函数的实际用途之前，我们按如下所示修改上面的程序（此处省略了构造函数）。

```cpp
/*PROG 10.33 DEMO OF VIRTUAL DESTRUCTOR VER 2*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
~first( )
{
cout<<"first des called"<< endl;
}
};
class second : public first
{
char *ptr;
public :
~second( )
{
cout<<"Second des called"<< endl;
}
};
void main( )
{



```
clrscr();
first *f = new second;
delete f;
getch();
}
```
输出：
first des called

解释：由于指针 f 是 first 类类型，因此只会调用 first 类的析构函数。但理想情况下，应先调用 second 类的析构函数，然后再调用 first 类的析构函数，以便释放字符串指针 ptr 所占内存。解决方案是将 first 类的析构函数设为虚函数。请参见下一程序。

## /*PROG 10.34 虚析构函数演示 版本 3*/

```cpp
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual ~first()
{
cout<<"First des called"<<endl;
}
};
class second : public first
{
char *ptr;
public :
second()
{
ptr=new char[10];
}
~second()
{
cout<<"Second des called"<<endl;
delete ptr;
}
};
void main()
{
    clrscr();
    first *f = new second;
    delete f;
    getch();
}
```

输出：
Second des called
First des called

解释：在 main 函数中，我们声明了一个 first 类型的指针，并在该指针中存储了 second 类对象的地址。当执行 delete f 时，会先调用 second 类的析构函数，然后再调用 first 类的析构函数。这完全是因为 virtual 关键字的作用。如果 first 类中没有 virtual，那么只会调用 first 类的析构函数，ptr 也不会被释放。因此，当使用基类指针且存储的是派生类对象时，虚析构函数的主要用途就体现出来了。

### 10.11 值得思考的要点

- 1. 基类指针可以存储派生类对象的地址，但反之则不然。
- 2. this 指针是一个常量指针，用于存储当前对象的地址。
- 3. this 指针只能在类的非静态成员函数内部使用。
- 4. 在没有 virtual 关键字的情况下，基类指针只会调用其自身的函数，无论指针内部存储的是什么类型对象的地址。
- 5. 当存在虚函数时，函数调用是通过检查指针的内容（所指对象）而非指针的类型来决定的。
- 6. 对于包含虚函数的每个类以及从该类派生的所有其他类，都会创建 VTABLE。
- 7. VTABLE 包含类中所有存在/继承的虚函数的地址。一个特殊指针 vptr 指向 VTABLE。
- 8. 纯虚函数是没有函数体的函数。
- 9. 要使一个类成为抽象类，它必须至少包含一个纯虚函数。
- 10. 可以创建抽象类的指针和引用。
- 11. 虚函数是 C++ 中提供运行时多态性的唯一机制。
- 12. 绑定是将函数调用与函数定义所在位置关联的过程。
- 13. 当绑定在编译时进行时，称为早期绑定、编译时绑定或静态绑定。
- 14. 当绑定在运行时进行时，称为晚期绑定、运行时绑定或动态绑定。
- 15. 静态绑定提供效率，但灵活性较低。
- 16. 动态绑定提供灵活性，但效率较低。

## 练习

### A. 判断题：

- 1. 抽象类可以被实例化。
- 2. this 指针仅指向当前对象。
- 3. 包含至少一个纯虚函数的类称为抽象类。
- 4. 其对象无法被创建的类称为抽象类。
- 5. 抽象基类中的所有函数都必须声明为抽象类。
- 6. 虚函数不能被重载。
- 7. 多态性只能通过虚函数来实现。

### B. 回答以下问题：

- 1. 如何创建指向类对象的指针？
- 2. 当指针为基类类型且不存在 virtual 关键字时，如何调用派生类的成员函数？
- 3. 什么是虚函数？
- 4. 什么是 VTABLE？
- 5. 虚函数是如何工作的？
- 6. 什么是 this 指针？它的主要特征是什么？
- 7. 如何在 C++ 中实现运行时多态性？
- 8. 什么是绑定？绑定的意义是什么？
- 9. 什么是抽象类？
- 10. 什么是纯虚函数？它与其他函数有何不同？
- 11. 为什么不能创建抽象类的对象？
- 12. 什么是对象切片？
- 13. 虚析构函数的意义是什么？
- 14. 为什么不能有虚析构函数？
- 15. 能否在不使用指针的情况下显式调用虚函数？

### C. 脑力训练：

- 1. 假设存在一个抽象类‘Shape’，它是类‘Polygon’和‘Circle’的基类。‘Polygon’类是派生出类 Rectangular 的基类。纯虚函数 compute Area 和 compute Perimeter 在类 Shape 中声明。这些函数实际上在派生类‘Rectangle’和‘Circle’中定义。定义类‘Shape’、‘Polygon’、‘Rectangle’和‘Circle’。编写一个全局函数“ComputeAllArea”，形式为 double computeAllArea(Shape* s[], int numberOfShapes)。
  上述函数计算由 s[0]、s[1]、...s[numberOfShapes] 所指向的所有形状对象的总面积。
- 2. 假设你需要为 employee 和 manager 对象定义类。employee 具有姓名、员工编号、薪水和年龄。manager 也是 employee。但 manager 对象包含一个额外的列表，其中存储对其监督的 employee 的引用。employee 对象也应包含对其 manager 的引用。一个 manager 最多可以监督 10 个 employee。需要打印 employee 或 manager 的详细信息。打印 employee 对象信息时，输出其姓名、薪水和年龄。打印 manager 对象信息时，输出其姓名、薪水和年龄，并显示其监督的所有 employee 的姓名。定义类时请注意以下几点：
  - (a) 可以从 manager 对象的受监督员工列表中添加或删除对 employee 对象的引用。
  - (b) 可以修改 employee 对象的 manager 对象引用。

## C++ 中的输入输出与操纵符

### 11.1 简介

在之前的所有章节中，我们使用 cin 和 cout 来输入和显示各种不同类型的数据。但我们尚未使用格式化输出，即我们希望以特定方式将数据打印到屏幕上的方式。为了管理输入和输出操作，C++ 提供了流类的概念。我们知道 cin 被视为标准输入流，cout 被视为标准输出流类。我们知道 cin 被视为标准输入流，cout 被视为标准输出流。当数据从输入设备发送到程序时，该流称为输入流；当程序将数据发送到输出设备（例如屏幕）时，该流称为输出流。正如我们在迄今为止的几乎所有 C++ 程序中所见，要从键盘获取数据，我们使用 cin，它接收数据并将其显示在屏幕上。因此，cin 是标准输入流，cout 是标准输出流。

我们还说过，>> 是提取运算符，<< 是插入运算符。之所以如此，是因为 cin >> 从输入流中提取数据，而 cout << 将数据插入到输出流中。C++ 提供了许多流类，用于高效处理输入和输出，这将是我们下一个讨论的话题。

### 11.2 C++ 流类

在 C++ 中，有许多流类用于定义与文件相关的各种流以及执行输入输出操作。所有这些类都定义在 iostream.h 文件中。下图显示了这些类的层次结构：

![](img/c847567204fa5bd1eb37c1263c328704_531_0.png)

图 11.1. ios 类的层次结构

- 1. ios 类是流类层次结构中的最顶层类。它是 istream、ostream 和 streambuf 类的基类。
- 2. istream 和 ostream 是 iostream 类的基类。istream 类用于输入，ostream 类用于输出。
- 3. 类 ios 通过 istream 和 ostream 间接与 iostream 类相关联。为了避免 ios 类的数据和成员函数重复，它在继承到 istream 和 ostream 时被声明为虚基类，如下所示：

```cpp
class istream : virtual public ios
{
};

class ostream : virtual public ios
{
};
```

- 4. _withassign 类提供了用于赋值操作的额外功能，这就是 _withassign 类的由来。

在讨论了各种流类之后，我们现在了解了它们的目的以及这些流类提供了哪些设施。

#### 1. ios 类

ios 类负责为所有其他流类提供输入和输出设施，因为它是流类层次结构中的最顶层类。如本章后面所述，该类提供了许多函数，用于高效处理字符串和数字的格式化输出。

#### 2. istream 类

该类负责处理输入流。除了继承 ios 类的属性外，它还提供了许多用于处理字符、字符串、对象、记录等的函数。istream 类提供了顺序和随机访问输入的基本功能。一个 istream



该对象附带一个streambuf派生对象，两个类协同工作；istream类负责格式化，streambuf类负责低级缓冲输入。该类提供多种输入处理方法，如get、getline、read、peek、gcount、ignore、eatwhite、putback等。该类还包含重载的提取运算符>>，用于处理所有数据类型，如int、signed int、char、long、double、float、long double。提取运算符还重载用于处理streambuf和istream类型的对象。

#### 3. istream_withassign 类

istream_withassign类是一种允许对象赋值的istream变体。预定义对象cin是此类的对象，因此可在运行时重新赋值给不同的istream类。

#### 4. ostream_withassign 类

ostream_withassign类是允许对象赋值的ostream变体。预定义对象cout、cerr和clog是此类的对象，因此可在运行时重新赋值给不同的ostream对象。

### 11.3 非格式化输入/输出

到目前为止，所有程序都借助cin和cout进行输入，未使用任何格式化函数。因此，将数据用作输入和输出的一般语法如下：

```
cin >> data1 >> data2 >> data3 >> ..... >> data n;
cout << data1 << data2 << data3 << ... << data n;
```

其中data1、data2等为int、char、float等类型的变量。

数据在输入时按原样扫描，显示时也按原样显示。这是因为运算符>>和<<已为所有基本类型（如int、char、unsigned、float等）重载。

对于字符串数据，输入在遇到第一个空白字符（如制表符或空格）时中断。同样，读取int、float等时，输入必须与接受它的变量类型匹配。

在讨论如何格式化输入和输出数据之前，我们先了解一些用于输入和输出字符、扫描和打印字符串的函数。

#### 1. get函数

该函数用于从键盘扫描单个字符。使用get函数有两种不同的语法。

- (a) void cin.get(char);
- (b) char cin.get();

在第一种语法中，get函数接受char类型的参数。用法如下：

```
char x;
cin.get(x);
```

从键盘输入的字符存入x。在第二种语法中，输入的字符由get函数返回。用法如下：

```
char x = cin.get();
```

#### 2. put函数

put函数用于将单个字符输出到屏幕。其一般语法如下：

```
void put(char);
```

要显示的字符作为参数传递给put函数。用法如下：

```
char x = 'P';
cout.put(x);
```

我们甚至可以将ASCII值传递给put函数，它在内部转换为对应的字符，即：

```
cout.put(97)
```

将显示a。

#### 3. getline函数

函数语法如下：

```
istream& getline(char *pch, int ncount, char delim = '\n');
```

我们在之前的多个程序中见过此函数的用法。getline函数将字符扫描到数组pch中，直到扫描了nCount-1个字符或遇到delim，默认值为'\n'。示例：

```
char str[20];
cin.getline(str, 20, '$');
```

该函数扫描前19个字符，或在首次出现'$'字符时中断。getline函数扫描所有空白字符（如制表符、空格等）。由于该函数返回istream类型的引用，我们可以这样编写getline函数：

```
char s1[10], s2[10];
cin.getline(s1, 10).getline(s2, 10);
```

#### 4. write函数

```
ostream & write(const char *pch, int nCount);
```

该函数显示数组pch中的nCount个字符。例如：

```
cout.write("hello", 3);
display : hel
```

由于write函数的返回类型为ostream类型，我们可以编写多个write语句合并为一条：

```
cout.write("hello", 5).write("world", 6);
```

等同于

```
cout.write("hello", 5);
cout.write("world", 6);
```

#### 5. gcount函数

原型是

```
int gcount() const;
```

返回上一个非格式化输入函数提取的字符数。格式化提取运算符可能会调用非格式化输入函数，从而重置此数值。

#### 6. putback函数

函数原型如下：

```
istream & putback(char ch);
```

将字符放回输入流。putback函数可能会失败并设置错误状态。如果ch与先前提取的字符不匹配，结果未定义。

#### 7. peek函数

原型如下：

```
int peek();
```

返回流中的下一个字符，但不从流中提取它。如果流已到达文件末尾，则返回EOF。

#### 8. eatwhite函数

原型如下：

```
void eatwhite();
```

通过将获取指针移过空格和制表符，从流中提取空白字符。

#### 9. ignore函数

```
istream & ignore(int nCount = -1, int delim = EOF);
```

提取并丢弃最多nCount个字符。如果提取了分隔符delim或到达文件末尾，则停止提取。如果delim = EOF（默认值），则仅文件末尾条件会导致终止。分隔符字符会被提取。

第5至9个函数的用法将在后续程序中给出。

/*PROG 11.1 DEMO OF INPUTTING A CHARACTER USING get()*/

#include <iostream.h>
#include <conio.h>

void main()
{
    clrscr();

    char ch;

    cout<<"Enter a character :=";
    cin.get(ch);

    cout<<"You have entered :="<<ch<<endl;
    getch();
}

输出：
Enter a character := S
You have entered := S

说明：我们只是从用户处输入一个字符，并使用cin.get()函数接受它。随后使用cout显示该字符。

/*PROG 11.2 DEMO OF INPUTTING A CHARACTER USING get() AND OUTPUT USING put()*/

#include <iostream.h>
#include <conio.h>

void main()
{
    char ch;
    clrscr();

    cout<<"Enter a character :=";
    ch=cin.get();

    cout<<"You entered :=";
    cout.put(ch);
    getch();
}

输出：
Enter a character = a
You entered : = a

说明：在这里，我们使用了cin.get()的第二个版本，它返回用户输入的字符。这存储在ch中。随后使用cout.put(ch)将该字符显示回来。

/*PROG 11.3 DEMO OF put()*/

#include <iostream.h>
#include <conio.h>

void main()
{
char ch = 97;
clrscr();
cout << "Character is :=";
cout.put(ch);

getch();
}

输出：
Character is = a

说明：字符可以存储字符的ASCII值形式的整数。因此97存储在字符ch中。当我们显示它时，得到字符'a'。

/*PROG 11.4 DISPLAYING ASCII AND CHARACTER VALUES */

#include <iostream.h>
#include <conio.h>

void main()
{
char ch;
clrscr();

for(ch=65;ch<91;ch++)
{
    cout << int(ch) << "<--->";
    cout.put(ch) << "\n";
    ch++;
    cout << int(ch) << "<--->";
    cout.put(ch) << endl;
}
getch();
}

输出：
65---> A 66---> B
67---> C 68---> D
69---> E 70---> F
71---> G 72---> H
73---> I 74---> J
75---> K 76---> L
77---> M 78---> N
79---> O 80---> P
81---> Q 82---> R
83---> S 84---> T
85---> U 86---> V
87---> W 88---> X
89---> Y 90---> Z

说明：在程序中，我们显示大写字母及其ASCII值。注意我们将字符强制转换为int，因此语句int(ch)显示ch的ASCII值。但put方法仅显示字符值。

/*PROG 11.5 ENTER A LINE OF TEXT AND DISPLAY IT BACK USING get() AND put() FUNCTION */
#include <iostream.h>
#include <conio.h>
void main()
{
    char ch;
    clrscr();

    cout << "Enter a line of text" << endl;
    cin.get(ch);
    while(ch!='\n')
    {
    cout.put(ch);
    cin.get(ch);
    }
    getch();
}
输出：
Enter a line of text
this is NMIMS university
this is NMIMS university

说明：输入行的第一个字符使用get方法扫描到ch中。检查输入的字符是否为'\n'。如果不是，则使用put将其显示在屏幕上，并再次扫描下一个字符。一旦扫描的下一个字符等于'\n'，while循环终止。注意，按下Enter键时会显示整行。输入的数据在显示回屏幕之前存储在输入中。

/*PROG 11.6 ENTER A LINE OF TEXT AND DISPLAY IT BACK USING getline AND cout */
#include <iostream.h>
#include <conio.h>
void main()
{
char str[50];
clrscr();
cout << "Enter line of text" << endl;
cin.getline(str,50);
cout << "You entered " << endl;
cout << str << endl;
getch();
}
输出：
Enter line of text



天佑之井深邃。我们带去打水的桶却很小
你输入了
天佑之井深邃。我们带去打水的桶却很小

### 说明

在之前的程序中，我们是逐个字符读取输入，但这里使用 getline() 函数/方法一次扫描整行。getline 会扫描一行，直到按下 \n（换行符）或扫描完前 49 个字符（第二个参数）为止。它也会扫描空白字符，如制表符、空格等。

### 程序 11.7 使用 getline 和 write 函数输入一行文本并原样显示

```cpp
#include <iostream.h>
#include <conio.h>
#include <string.h>
void main( )
{
 char str[100];
 clrscr( );
 cout << "---------------------------------------------------------------" << endl;
 cout << "Enter a line of text" << endl;
 cout << "---------------------------------------------------------------" << endl;
 cin.getline(str,100);
 cout << "---------------------------------------------------------------" << endl;
 cout << "You have entered" << endl;
 cout << "---------------------------------------------------------------" << endl;
 cout.write(str,strlen(str));
 cout << "---------------------------------------------------------------" << endl;
 getch( );
}
```

### 输出

请输入一行文本
---------------------------------------------------------------
人生就像一支冰淇淋，在它融化之前赶紧吃掉
---------------------------------------------------------------
你输入了
人生就像一支冰淇淋，在它融化之前赶紧吃掉

### 说明

write 方法将 str 显示在屏幕上。它接受两个参数：
(a) 第一个是字符串。
(b) 第二个是其长度。
根据长度，将显示相应数量的字符。

### 程序 11.8 使用 write 方法显示图案

```cpp
#include <iostream.h>
#include <conio.h>
#include <string.h>
void main( )
{
char str[20];
int i,len;
clrscr( );
cout << "-------------------------------------------" << endl;
cout << "Enter a string" << endl;
cout << "-------------------------------------------" << endl;
cin.getline(str,20);
len=strlen(str);
cout << "-------------------------------------------" << endl;
cout << "Pattern is" << endl;
for(i=1;i<=len;i++ )
{
cout.write(str,i);
cout << endl;
}
for(i=len;i>=1;i--)
{
cout.write(str,i);
cout << endl;
}
cout << endl;
cout << "-------------------------------------------" << endl;
getch( );
}
```

### 输出

----------------------------------------
请输入一个字符串
----------------------------------------
UNIVERSITY
----------------------------------------
图案为
U
UN
UNI
UNIV
UNIVE
UNIVER
UNIVERS
UNIVERSI
UNIVERSIT
UNIVERSITY
UNIVERSIT
UNIVERSI
UNIVERS
UNIVER
UNIVE
UNIV
UNI
UN
U
----------------------------------------

### 说明

第一个 for 循环

```cpp
for(i=1;i<=len;i++)
{
    cout.write(str,i);
    cout<<endl;
}
```

显示图案如下：

```cpp
U
UN
UNI
UNIV
UNIVE
UNIVER
UNIVERS
UNIVERSI
UNIVERSIT
UNIVERSITY
```

当 i 从 1 变化到字符串长度时，此 i 被用作 write 方法的第二个参数。第二个 for 循环

```cpp
for(i=len;i>=1;i--)
{
    cout.write(str,i);
    cout<<endl;
}
```

显示以下图案：

```cpp
UNIVERSITY
UNIVERSIT
UNIVERSI
UNIVERS
UNIVER
UNIVE
UNIV
UNI
UN
U
```

当 i 从 len 递减到 1 时，每次迭代递减。

### 程序 11.9 使用 write 方法显示全名

```cpp
#include <iostream.h>
#include <string.h>
#include <conio.h>
void main( )
{
    char fname[20],lname[20];
    cout << "Enter first name :- ";
    cin >> fname;
    cout << "Enter the last name :=";
    cin >> lname;

    cout << "Your full name :=";
    ostream & recout = cout.write(fname, strlen(fname));

    recout.write(" ", 1);
    recout.write(lname, strlen(lname));
    cout << endl;

    getch( );
}
```

### 输出

请输入名：- HARI
请输入姓：= PANDEY
你的全名：= HARI PANDEY

### 说明

如下语句：

```cpp
ostream & recout = cout.write(fname, strlen(fname));
```

首先在屏幕上显示 fname，然后返回存储在 recout 中的 ostream 类型引用。在下一条语句中，我们使用此 recout 通过 write 方法显示 lname。所有 write 语句可以缩写为：
cout.write(fname, strlen (fname))
cout.write("", 1).write (lname,strlen(lname));

### 11.4 格式化输入/输出操作

在 C++ 中，格式化输入和输出有三种方法：

- 1. 使用 ios 类定义的函数和标志。
- 2. 使用操纵符（内置）
- 3. 用户定义的操纵符。

#### 1. 使用 ios 类定义的函数和标志

#### A. ios 函数和标志

ios 类提供了多个用于输入和输出的格式化函数。最常用的如下所示：

#### (a) width() 函数

该函数用于设置宽度，即显示数值或字符串类型数据的字段大小。其语法如下：

```cpp
int width (int);
```

可与 cout 对象一起使用，如下所示：

```cpp
cout.width (5);
cout << 123;
```

![](img/c847567204fa5bd1eb37c1263c328704_544_0.png)

图 11.2. width 函数的实现

对于要打印的每个数据值，都必须单独使用 width 函数。即对于以下情况。

```cpp
cout.width(5);
cout << 123;
cout << 45;
```

仅对第一个 cout 语句设置了宽度，而未对第二个设置。若要以宽度 5 打印第二个 cout 语句，需要编写：

```cpp
cout.width(5);
cout << 123;
cout.width(5);
cout << 45;
```

#### (b) precision 函数

该函数用于设置浮点数小数点后显示的位数。其语法是：

```cpp
int precision (int);
```

可按以下方式使用：

```cpp
cout.precision (3);
cout << 123.456789;
```

显示的输出如下：

![](img/c847567204fa5bd1eb37c1263c328704_544_1.png)

图 11.3. precision 函数的实现

即，输出变为 123.456

与 width 函数不同，**精度** 的设置会对随后的所有 cout 语句生效。要更改新的 **精度**，需在 precision 函数中提供新值。

#### (c) fill 函数

fill 函数用于填充 width 函数设置的给定字段大小中的空格。其语法如下：

```cpp
char fill (char);
```

可按以下方式使用：

```cpp
cout.width (10);
cout.fill ('#');
cout<<23456;
```

上述代码片段的输出如下：

![](img/c847567204fa5bd1eb37c1263c328704_545_0.png)

图 11.4. fill 函数的实现

#### (d) setf 函数

该函数用于设置各种标志以控制输出，例如左对齐或右对齐显示输出，以十进制、十六进制、八进制、科学计数法等显示数字等。该函数将在后文详细讨论。

#### (e) unsetf 函数

该函数用于清除之前由 setf 函数设置的标志。

#### 程序 11.10 width 函数演示 1 版

```cpp
#include <iostream.h>
#include <conio.h>
void main( )
{
int a = 1234, b = 645, c = 28, d = 8;
clrscr( );
cout << "----------------------------------------" << endl;
cout << "THE DEMO OF width IS GIVEN BELOW" << endl;
cout << "----------------------------------------" << endl;
cout.width(8);

cout << a << endl;
cout << b << endl;
cout << c << endl;
cout << d << endl;

cout << "----------------------------------------" << endl;
getch( );
}
```

### 输出

```
THE DEMO OF width IS GIVEN BELOW
----------------------------------------
1234
645
28
8
----------------------------------------
```

### 说明

上述程序的目的是演示 width 函数的基本功能。当编译器读取语句 `cout.width (8);` 时，它将创建一个 `8 个单元` 的块，并将值 `1234` 设置为右对齐。其他值将按常规设置。

### 程序 11.11 width 函数演示 2 版

```cpp
#include <iostream.h>
#include <conio.h>

void main( )
{
    int a= 12345, b= 1234, c= -123, d= 12, e= 1;
    clrscr( );
    cout << "----------------------------------------" << endl;
    cout << "\nTHE PATTERN IS GIVEN AS" << endl;
    cout << "----------------------------------------" << endl;
    cout.width(8);
```



```cpp
cout << a << endl;
cout.width(8);
cout << b << endl;
cout.width(8);
cout << c << endl;
cout.width(8);
cout << d << endl;
cout.width(8);
cout << e << endl;
cout << "----------------------------------------" << endl;
getch( );
}
```

输出：
----------------------------------------
给定的模式为
----------------------------------------
12345
1234
123
12
1
----------------------------------------

说明：width 函数首先设置 8 个字符的宽度，然后在宽度为 8 的范围内从右对齐、左填充显示随后的数据。对于每个要打印的数据，都必须先单独设置宽度。

![](img/c847567204fa5bd1eb37c1263c328704_547_0.png)

/*PROG 11.12 DEMO OF WIDTH FUNCTION VER 2*/
#include <iostream.h>
#define S 5
#include <conio.h>
void main( )
{
    int arr[S], i;
    clrscr( );
    cout << "Enter the " << S << " numbers" << endl;
    for(i=0;i<S;i++ )
    {
        cin >> arr[i];
    }
    cout.width(10);
    cout << "---------------------------------------" << endl;
    cout << "Number";
    cout << "Square";
    cout << endl;
    for(i=0;i<S;i++ )
    {
        cout.width(10);
        cout << arr[i];
        cout.width(10);
        cout << arr[i]*arr[i];
        cout << endl;
    }
    cout << "---------------------------------------" << endl;
    getch( );
}
```

输出：
Enter the 5numbers
47
78
98
99
156

| 数字 | 平方 |
| :--- | :--- |
| 47 | 2209 |
| 78 | 6084 |
| 98 | 9604 |
| 99 | 9801 |
| 156 | 24336 |

说明：在显示 Number 和 Square 作为标题时，我们设置宽度为 10。在用于显示数字及其平方的 for 循环中，再次设置相同的宽度。

/*PROG 11.13 DEMO OF WIDTH AND FILL FUNCTION TOGETHER */
#include <iostream.h>
#include <conio.h>
void main( )
{
int a = 12345, b = 1234, c = 123, d = 12, e = 1;
clrscr( );
cout << "**************************" << endl;
cout << "DEMO OF FILL AND width FUNCTION" << endl;
cout << "**************************" << endl << endl;
cout.fill('$');
cout.width(8);
cout << a << endl;
cout << a << endl;
cout.width(8);
cout << b << endl;
cout.width(8);
cout << c << endl;
cout.width(8);
cout << d << endl;
cout.width(8);
cout << e << endl;
cout << "**************************" << endl << endl;
getch( );
}
```

输出：
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
DEMO OF FILL AND width FUNCTION
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

$$$12345
$$$$1234
$$$$$123
$$$$$$12
$$$$$$$1
*********************************************************************

说明：如果为要打印的数据分配的整个宽度未被利用，则可以使用 cout.fill() 方法填充剩余的空格。fill 函数接受一个字符作为参数，该字符充当填充字符。一旦设置此选项，额外空格将由 fill 方法指定的参数字符填充。

上述程序的输出可以按如下图示展示：

```
cout. width(8); (creates size for 8 characters)
```

![](img/c847567204fa5bd1eb37c1263c328704_550_0.png)

```
cout . fill ('$'); (Fill a character at the extra spaces)
```

图 11.6. fill 和 width 函数共同使用的演示。

/*PROG 11.14 DEMO OF PRECISION FUNCTION */
#include <iostream.h>
#include <conio.h>
void main( )
{
clrscr( );
cout<<"*********************************************************************"<<endl;
cout<<" DEMO OF PRECISION FUNCTION"<<endl;
cout<<"*********************************************************************"<<endl;
cout.precision(3);
cout<<"\n"<<123.12345<<endl;
cout.precision(4);
cout<<"\n"<<345.656767<<endl;
cout.precision(10);
cout << "\n" << 227.0 << endl;

cout << endl;
cout << "##########################" << endl;
getch();
}
```

输出：
##########################
DEMO OF PRECISION FUNCTION
##########################
123.123
345.6568
3.1428571429
##########################

说明：在程序中，我们在 3 个不同的位置设置了精度，且各不相同。通过查看程序的输出，可以最好地理解该程序。

/*PROG 11.15 DEMO of width AND precision FUNCTION TOGETHER IN A SINGLE PROGRAM
*/

#include <iostream.h>
#include <conio.h>
#include <math.h>

#define S 5
void main( )
{
float arr[S]={34.0, 79.0, 67.0, 33.0, 24.0};
int i;
clrscr( );
cout << "##########################" << endl;
cout << "DEMO OF WIDTH AND PRECISION FUNCTION TOGETHER" << endl;
cout << "##########################" << endl;
cout.precision(4);

cout<< endl << "**************************" << endl;
cout.width(8);
cout << "Number";
cout.width(15);
cout << "Square Root" << endl;
cout << "++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++" << endl;
for(i=0; i<5; i++ )
{
cout.width(5);
cout.width(12);
cout << sqrt(arr[i]);
cout << endl;
}
cout << "++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++" << endl;
getch();
}
```

输出：
########################################
DEMO OF WIDTH AND PRECISION FUNCTION TOGETHER
########################################
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Number       Square Root
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
34           5.831
79           8.8882
67           8.1854
33           5.7446
24           4.899
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

说明：该程序不言自明。

## (f) 使用 setf 函数进行格式化

setf 函数是以多种方式打印输出的非常重要的函数。无论是数值数据还是字符串数据。该函数代表设置标志。setf 有两种不同的变体。

- (i) setf 的第一种语法如下：

```cpp
long setf (long Flags, long Mask);
```

第一个参数 Flags 是类 ios 中定义的标志数量。每个标志如果被设置，则相当于 1。要组合多个标志，可以使用 OR (|)。第二个参数 Mask 指定第一个参数所属的组。Mask 参数也称为位字段。下表显示了所有类型的格式标志及其对应的 Mask。

| 序号 | 标志 | 掩码 | 输出 |
|---|---|---|---|
| 1. | ios::left | ios::adjustfield | 左对齐 |
| 2. | ios::right | ios::adjustfield | 右对齐 |
| 3. | ios::internal | ios::adjustfield | 在任何前导符号或基数指示后添加填充字符 |
| 4. | ios::scientific | ios::floatfield | 科学计数法 |
| 5. | ios::fixed | ios::floatfield | 定点表示法 |
| 6. | ios::dec | ios::basefield | 十进制输出 |
| 7. | ios::hex | ios::basefield | 十六进制输出 |
| 8. | ios::oct | ios::basefield | 八进制输出 |

## (g) setf 的第二种语法是：

```cpp
long setf (long flags);
```

该函数仅打开由 flags 中的 1 指定的那些格式位。它返回一个 long，包含所有标志的先前值。这些是不使用 Mask 参数而独立使用的标志。下表列出了所有标志：

| 序号 | 标志 | 用途 |
|---|---|---|
| 1. | ios::showpoint | 对浮点值显示小数点和尾随零。 |
| 2. | ios::showbase | 以 C++ 编译器可读取的格式显示数值常量。 |
| 3. | ios::showpos | 对正值显示加号 (+)。 |
| 4. | ios::uppercase | 对十六进制值显示大写 A 到 F，对科学计数法值显示 E。 |
| 5. | ios::skipws | 输入时跳过空白字符 |
| 6. | ios::unitbuf | 每次插入后刷新流。 |
| 7. | ios::stdio | 每次插入后刷新 stdout 和 stderr。 |

/*PROG 11.16 DEMO OF FORMATTING FLAGS VER 1*/
#include <iostream.h>
#include <conio.h>
void main( )
{
   char s[ ]="Hello";
}





```cpp
clrscr();
cout << "_____________________" << endl;
cout << "STRING WITHOUT SETTING WIDTH\n";
cout << "_____________________" << endl;
cout << "<5" << endl;
cout << endl << "_____________________" << endl;
cout << "STRING AFTER SETTING WIDTH AND PADDING" << endl;
cout << "_____________________" << endl;
cout << "RIGHT JUSTIFIED" << endl;
cout << "_____________________" << endl;
cout.fill('&');
cout.setf(ios::right, ios::adjustfield);
cout.width(15);
cout << "Hello" << endl;
cout << "_____________________" << endl;
cout << "LEFT JUSTIFIED" << endl;
cout << "_____________________" << endl;
cout.fill('&');
cout.setf(ios::left, ios::adjustfield);
cout.width(15);
cout << "Hello" << endl;
cout << "_____________________" << endl;
getch();
}
```

### 输出

```
____________________________
STRING WITHOUT SETTING WIDTH
____________________________
Hello
STRING AFTER SETTING WIDTH AND PADDING
RIGHT JUSTIFIED
____________________________
&&&&&&&&&&&Hello
LEFT JUSTIFIED
____________________________
Hello&&&&&&&&&&&
____________________________
```

### 说明
对于以下设置：

```cpp
cout.fill('&');
cout.setf(ios::right, ios::adjustfield);
cout.width(15);
```

cout.setf(ios::right, ios::adjustfield);

![](img/c847567204fa5bd1eb37c1263c328704_555_1.png)

cout.fill('&');

![](img/c847567204fa5bd1eb37c1263c328704_555_2.png)

### 图 11.7. ios 标志的实现

现在，将 ios::right 改为 ios::left，输出如下：

![](img/c847567204fa5bd1eb37c1263c328704_555_3.png)

cout.setf(ios::left, ios::adjustfield);

![](img/c847567204fa5bd1eb37c1263c328704_555_4.png)

cout.fill('&');

![](img/c847567204fa5bd1eb37c1263c328704_555_5.png)

### 图 11.8. ios 标志的实现

## 程序 11.17 格式化标志演示 版本 2

```cpp
/**PROG 11.17 DEMO OF FORMATTING FLAGS VER 2*/
#include <iostream.h>
#include <conio.h>
void main()
{
    clrscr();
    cout << "<-------------------------------------------->" << endl;
    cout << "<THE FIRST FORMATTED FLAG>" << endl;
    cout << "<-------------------------------------------->" << endl;
    cout.fill('+');
    cout.width(10);
    cout.setf(ios::internal, ios::adjustfield);
    cout << -7.89 << endl;
    cout << "<-------------------------------------------->" << endl;
    cout << "<SECOND FORMATTED FLAG>" << endl;
    cout << "<-------------------------------------------->" << endl;
    cout.fill('X');
    cout.precision(3);
    cout.width(15);
    cout.setf(ios::internal, ios::adjustfield);
    cout.setf(ios::scientific, ios::floatfield);
    cout << -32.43567 << endl;
    cout << endl << "<-------------------------------------------->" << endl;
    getch();
}
```

### 输出

```
---------------------------------------
THE FIRST FORMATTED FLAG
---------------------------------------
-++++++7.89
---------------------------------------
SECOND FORMATTED FLAG
---------------------------------------
-XXXXXX.244e+01
---------------------------------------
```

### 说明
该程序易于理解。对于参数 ios::scientific，输出通常取决于编译器。对于以下语句：

```cpp
cout.fill('+');
cout.width(10);
cout.setf(ios::internal, ios::adjustfield);
cout << -7.89 << endl;
```

输出显示如下：

![](img/c847567204fa5bd1eb37c1263c328704_557_0.png)

### 图 11.9. C++ 中使用的标志实现

以下语句用于显示第二个格式化标志。

```cpp
cout.fill('X');
cout.precision(3);
cout.width(15);
cout.setf(ios::internal, ios::adjustfield);
cout.setf(ios::scientific, ios::floatfield);
cout << -32.43567 << endl;
```

![](img/c847567204fa5bd1eb37c1263c328704_557_1.png)

## 程序 11.18 使用格式化标志将十进制值转换为八进制和十六进制

```cpp
/* PROG 11.18 CONVERTING DECIMAL VALUE INTO OCTAL AND HEX USING FORMATTING FLAGS */
#include <iostream.h>
#include <conio.h>
void main()
{
int x;
clrscr();
cout << "-----------------------------------" << endl;
cout << "ENTER ANY NUMBER IN DECIMAL \n";
cout << "-----------------------------------" << endl;
cin >> x;
cout << "-----------------------------------" << endl;
cout << "DECIMAL VALUE IS :";
cout << "\n-----------------------------------" << endl;
cout.setf(ios::dec, ios::basefield);
cout << x << endl;
```

```cpp
cout << "\n";
cout << "OCTAL VALUE IS : -";
cout << "\n";
cout.setf(ios::oct, ios::basefield);
cout << "\n";
cout << "HEX VALUE IS : -";
cout << "\n";
cout.setf(ios::hex, ios::basefield);
cout << "\n";
cout << "\n";
getch();
}
```

### 输出

```
ENTER ANY NUMBER IN DECIMAL

23

DECIMAL VALUE IS :

23

OCTAL VALUE IS : -

27

HEX VALUE IS : -

17
```

### 说明
格式化标志

```cpp
cout.setf(ios::dec, ios::basefield);
```

用于将整数数据显示为十进制

```cpp
cout.setf(ios::oct, ios::basefield);
```

将整数数据显示为八进制

```cpp
cout.setf(ios::hex, ios::basefield);
```

将整数数据显示为十六进制

## 程序 11.19 显示正号和显示小数点标志演示

```cpp
/* PROG 11.19 DEMO OF SHOW POS AND SHOWPOINT FLAGS */
#include <iostream.h>
#include <conio.h>
void main( )
{
    clrscr( );
    cout.setf(ios::showpos);
    cout.setf(ios::showpoint);
    cout.width(8);
    cout.precision(4);
    cout << 125 << endl;
    cout.width(8);
    cout << 23.0 << endl;
    cout.width(8);
    cout << 34.5 << endl;
    cout.setf(ios::hex, ios::basefield);
    cout.setf(ios::uppercase);
    cout << 0x34f << endl;
    getch( );
}
```

### 输出：
+ 125
+ 23.0000
+ 34.5000
34F

### 说明：对于前三个 cout，宽度设置为 8。因此输出显示为：

| | | | | + | 1 | 2 | 5 |
|---|---|---|---|---|---|---|---|
| + | 2 | 3 | . | 0 | 0 | 0 | 0 |
| + | 3 | 4 | . | 5 | 0 | 0 | 0 |

在最后一个 cout 中，由于标志 ios::uppercase，输出以十六进制大写形式显示。

## 程序 11.20 宽度和精度函数的返回类型

```cpp
#include <iostream.h>
#include <conio.h>
void main()
{
    clrscr();
    cout.width(10);
    int pw = cout.width(5);
    cout << "< previous width = " << pw << endl;
    cout.precision(3);
    int pp = cout.precision(4);
    cout << "< previous precision = " << pp << endl;
    getch();
}
```

### 输出：
之前的宽度 = 10
之前的精度 = 3

### 说明：width 和 precision 函数分别返回之前设置的宽度和精度，并设置新的宽度和新的精度。在程序中，pw 包含之前设置的宽度，即 10；pp 包含之前设置的精度，即 3。

## 程序 11.21 peek 和 ignore 函数演示

```cpp
#include <iostream.h>
#include <conio.h>
void main()
{
    clrscr();
    cout << "ENTER A STRING" << endl;
    char ch;
    int x;
    ch = cin.get();
    while(ch != '\n')
    {
        cout.put(ch);
        x = cin.peek();
        while(x != '$')
        {
            cin.ignore(1,'$');
            x = cin.peek();
        }
        ch = cin.get();
    }
}
```

```cpp
cout<<endl;
getch( );
}
```

### 输出：
Enter a string with $ character embedded
This $ is $$ de$mo$.
This is demo.

### 说明：peek() 函数返回流中的下一个字符，但不将其从流中提取。在程序中，它检查下一个输入字符是否为 '$'。ignore 函数会忽略并提取与第二个参数字符（此处为 '$'）匹配的字符数（第一个参数给定，此处为 1）。因此，每当流中的下一个输入字符为 '$' 时，它就会被忽略。ignore 函数提取字符并将其丢弃。这里会一次丢弃一个 '$' 字符。

## 程序 11.22 putback 函数演示

```cpp
#include <iostream.h>
#include <conio.h>

void main( )
{
    clrscr( );
    cout << "<ENTER A STRING>" << endl;
    char ch;
    ch = cin.get( );
    while(ch != '0')
    {
        if(ch == '$')
        cin.putback('&');
        cout.put(ch);
        ch = cin.get( );
    }
    cout<< endl;
    getch( );
}
```

### 输出：
ENTER A STRING
This$ is $ de$mo
This$& is $ & de$&mo

### 说明：putback 函数将一个字符放回输入流。要放回的字符必须是之前提取过的字符。在这里，从输入流中提取字符，如果提取的字符等于 '$'，则将 '&' 放回输入流。

![](img/c847567204fa5bd1eb37c1263c328704_562_0.png)

当编译器控制找到以下语句时，在 '$' 符号后放置 '&'。

```cpp
if(ch == '$')
cin.putback('&');
```

![](img/c847567204fa5bd1eb37c1263c328704_562_1.png)

## 程序 11.23 gcount() 函数演示

```cpp
/*PROG 11.23 DEMO OF gcount() FUNCTION */
#include <iostream.h>
#include <conio.h>
#include <ctype.h>
void main()
{
 char str[15];
 clrscr();
 cout<<"__________"<< endl;
 cout<<"ENTER A STRING HERE";
 cout<<""<< endl;
 cin.getline(str,15);
 int len;
 len=cin.gcount();
 cout<<""<< endl;
 cout<<"LENGTH OF STRING IS : - "<< len-1 << endl;
 cout<<""<< endl;
 getch();
}
```

### 输出：

ENTER A STRING HERE
MPSTME NMMS
LENGTH OF STRING IS :- 12





说明：函数 gcount 返回上一个非格式化函数 getline 提取的字符数。cin.gcount() 返回由 getline 函数从键盘提取并赋给 str 的字符数。它还计算空字符，因此此处使用 length-1。

![](img/c847567204fa5bd1eb37c1263c328704_563_0.png)

该函数的原型位于 iostream.h 中（iostream::gcount（成员函数））。

/*PROG 11.24 DEMO OF eatwhite FUNCTION */
#include <iostream.h>
#include <conio.h>
void main( )
{
    ifstream file("num.txt");
    char ch;
    file.get(ch);
    while(file.eof( ) == 0)
    {
        cout.put(ch);
        file.eatwhite( );
        file.get(ch);
    }
    file.close( );
    getch( );
}
OUTPUT :
Thisisdemoofeatwhite

说明：如前所述，函数 eatwhite 会吃掉空格、制表符等空白字符，并推进 get 指针。此处假设文件 num.txt 包含 "This is demo of eat white"。我们使用 get 逐字符顺序读取文件。每当发现任何空白字符时，函数 eatwhite 会吃掉它并推进 get 指针。输出是除空格和制表符外的所有字符。

/*PROG 11.25 GIVING new NAME TO cout AND cin */
#include <iostream.h>
#include <conio.h>
void main()
{
    clrscr( );
    ostream print(1);
    iostream_withassign scan;
    scan = cin;
    print << "...................." << endl;
    print << "ENTER YOUR NAME" << endl;
    print << "...................." << endl;
    char str[15];
    scan.getline(str, 15);
    print << endl << "...................." << endl;
    print << "HELLO " << str << endl;
    print << endl << "...................." << endl;
    getch( );
}

OUTPUT :

ENTER YOUR NAME
----------------------------------------
Hari Pandey
----------------------------------------
HELLO Hari Pandey
----------------------------------------

说明：此处 1 表示标准输出流。我们创建了 ostream 类的一个对象，并将 1 作为参数传递。现在 print 可以视为 cout。cin 是 iostream_withassign 的一个对象，因此我们创建此类型的一个对象 scan 并将 cin 赋给它。现在 scan 可以视为 cin。

## 11.5 操纵符

操纵符是用于操作输入/输出格式的函数。操纵符分为两类：

- (a) 带参数的。
- (b) 不带参数的。

我们见过的一种操纵符是 endl，用于向流中插入新行。所有用于插入新行的内置操纵符都定义在头文件 iomanip.h 中。文件 iostream.h 提供了一些不带参数的操纵符。

大多数内置操纵符与它们的 setf 对应物类似，如 width、precision、fill 等。这里的优势在于，操纵符可以直接放入流中，如下所示：

cout << setw(5) << 123;
cout << x << endl;
cout << hex << x;

所有不带参数的操纵符都具有以下语法：

ostream & mani_name(ostream &)
{
}

例如，最常用的操纵符 endl 的定义如下：

ostream endl(ostream &);

当我们写 cout << endl; 时，

它在内部被解释为 cout.operator<<(endl)；

同样，由于 endl 以 ostream 的引用作为参数，编写 endl(cout) 等同于编写 cout << endl；

### 表 11.3：最常用内置操纵符列表

| 序号 | 操纵符 | 含义 |
|---|---|---|
| 1 | setw(int n) | 设置输出宽度为 n 个字符 |
| 2 | setfill(char x) | 该操纵符设置流的填充字符 |
| 3 | setprecision(int n) | 设置浮点数的精度 |
| 4 | hex | 转换为十六进制 |
| 5 | oct | 转换为八进制 |
| 6 | dec | 转换为十进制 |
| 7 | left | 左对齐，右侧填充 |
| 8 | right | 右对齐，左侧填充 |
| 9 | endl | 插入新行并刷新输出流 |
| 10 | uppercase | 十六进制显示 A-F，科学计数法显示 E |
| 11 | showpos | 在非负生成的数值字段中插入加号 |
| 12 | scientific | 以科学计数格式插入浮点值 |
| 13 | fixed | 以定点格式插入浮点值 |
| 14 | setiosflags(flags f) | 设置由 f 指定的格式标志。该设置保持有效，直到被更改。 |
| 15 | resetiosflags(flags f) | 清除由 f 指定的格式标志。该设置保持有效，直到被更改。 |

/*PROG 11.26 DEMO OF BUILT-IN MANIPULATORS VER 1*/
#include <iostream.h>
#include <iomanip.h>
#include <conio.h>
void main( )
{
    clrscr( );
    cout << setw(5) << 345 << endl;
    cout << setw(5) << 45 << endl;
    cout << 5 << endl;
    cout << setfill('$') << setw(10)
    << "hello" << setw(10) << 345.678 << endl;
    getch( );
}
OUTPUT :
345
45
5
$$$$$hello$$$345.678

说明：以下两条 cout 语句将宽度设置为 5 并显示随后的数据：

cout << setw(5) << 345 << endl;
cout << setw(5) << 45 << endl;

![](img/c847567204fa5bd1eb37c1263c328704_566_0.png)

### 图 11.13. setw 函数的实现

下一条 cout 显示 5，因为它未设置宽度。下一条 cout 语句

cout << setfill('$') << setw(10)
<< "hello" << setw(10) << 345.678 << endl;

首先设置宽度 10 和填充字符 '$' 以显示字符串 "hello"。接下来，设置宽度 10 以显示 345.678。

![](img/c847567204fa5bd1eb37c1263c328704_567_0.png)

### 图 11.14. 内置操纵符的图示实现

/* PROG 11.27 DEMO OF BUILT-IN MANIPULATORS VER 2*/
#include <iostream.h>
#include <iomanip.h>
#include <conio.h>
void main( )
{
    int x = 456;
    float y = 23.45456;
    char *s = "Manipulator";
    clrscr( );
    cout << "*";
    cout << setw(15) << setfill('$') << setiosflags(ios::left)
    << "*" << endl;
    cout << setfill('*') << setw(15) << setiosflags(ios::left)
    << "*" << endl;
    cout << setprecision(3) << y << endl;
    cout << setfill('#') << setw(15) << setiosflags(ios::left)
    << setprecision(3) << y << endl;
    cout << setw(15) << '*' << endl;
    cout << endl << "*";
    cout << setw(15) << setfill('-') << setiosflags(ios::left)
    << "*" << endl;
    cout << "DEMO FINISH" << endl;
    cout << "*";
    cout << setw(15) << setfill('-') << setiosflags(ios::left)
    << "*" << endl;
    getch( );
}

OUTPUT :
----------------------------------------
THE DEMO SHOWN BELOW
----------------------------------------
456$$$$$$$$$$$$$$$
23.455***********
Manipulator&&&&
----------------
DEMO FINISH
----------------

说明：以下 cout 语句

cout << setfill('$') << setw(15) << setiosflags(ios::left)
<< x << endl;

将宽度设置为 15，将填充字符设置为 '$'，并将输出设置为左对齐，从而打印 x 的值。

![](img/c847567204fa5bd1eb37c1263c328704_568_0.png)

下一条 cout 语句如下：

cout << setfill('*') << setw(15) << setiosflags(ios::left)
<< setprecision(3) << y << endl;

![](img/c847567204fa5bd1eb37c1263c328704_568_1.png)

下一条 cout 语句

cout << setfill('&') << setw(15) << setiosflags(ios::left)
<< s << endl;

![](img/c847567204fa5bd1eb37c1263c328704_569_0.png)

### 图 11.17. 字符串操纵符的实现

/*PROG 11.28 DEMO OF BUILT-IN MANIPULATORS VER 3*/
#include <iostream.h>
#include <conio.h>
void main( )
{
    int dec_enter;
    clrscr( );
    cout << "_____________________" << endl;
    cout << "ENTER ANY NUMBER IN DECIMAL :- " << endl;
    cout << "_____________________" << endl;
    cin >> dec_enter;
    cout << "_____________________" << endl;
    cout << "DECIMAL VALUE :- ";
    cout << dec << dec_enter << endl;
    cout << "_____________________" << endl;
    cout << "OCTAL VALUE :- ";
    cout << oct << dec_enter << endl;
    cout << "_____________________" << endl;
    cout << "HEXADECIMAL :- ";
    cout << hex << dec_enter << endl;
    cout << "_____________________" << endl;
    getch( );
}
OUTPUT :
ENTER ANY NUMBER IN DECIMAL : -



35

| 十进制值 | -35 |
| 八进制值 | -43 |
| 十六进制 | -23 |

说明：在上面给出的程序中，语句 `cout<<hex<<dec_enter<<endl;` 以十六进制格式显示 `dec_enter` 的值。同样，`cout<<oct<<dec_enter<<endl;` 用于以八进制格式显示 `dec_enter` 的值。

```cpp
/*PROG 11.29 DEMO OF BUILT-IN MANIPULATORS VER 4*/
#include <iostream.h>
#include <conio.h>
void main()
{
    int x,y;
    clrscr();
    cout<< "<--------------------------->"<<endl;
    cout<< "<ENTER A HEX VALUE>"<<endl;
    cout<< "<--------------------------->"<<endl;
    cin>>hex>>x;
    cout<< "<--------------------------->"<<endl;
    cout<< "<HEX VALUE : -"<<hex<<x<<endl;
    cout<< "<--------------------------->"<<endl;
    cout<< "<DEC VALUE : -"<<dec<<x<<endl;
    cout<< "<--------------------------->"<<endl;
    cout<< "<OCTAL VALUE : -"<<oct<<x<<endl;
    cout<< "<--------------------------->"<<endl;
    getch();
}
```

## 输出

```
----------------------
ENTER A HEX VALUE
----------------------
F
HEX VALUE : -f
DEC VALUE : -15
OCTAL VALUE : -17
```

说明：该程序不言自明。要更好地理解，请参阅前一程序的说明。

```cpp
/*PROG 11.30 DEMO OF BUILT-IN MANIPULATORS VER 5*/

#include <iostream.h>
#include <conio.h>

void main()
{
    int oct_enter;
    clrscr();
    cout<<"<------------------------------->"<<endl;
    cout<<"ENTER AN OCTAL VALUE\n";
    cout<<"<------------------------------->"<<endl;
    cin>>oct>>oct_enter;
    cout<<"<------------------------------->"<<endl;
    cout<<"<HEX VALUE :-"<<hex<<oct_enter<<endl;
    cout<<"<------------------------------->"<<endl;
    cout<<"<DEC VALUE :-"<<dec<<oct_enter<<endl;
    cout<<"<------------------------------->"<<endl;
    cout<<"<OCTAL VALUE :-"<<oct<<oct_enter<<endl;
    cout<<"<------------------------------->"<<endl;
    getch();
}
```

## 输出

```
ENTER AN OCTAL VALUE
17
HEX VALUE : -f
DEC VALUE : -15
----------------------------------
OCTAL VALUE : -17
----------------------------------
```

说明：请参阅程序 11.28 的说明。

```cpp
/*PROG 11.31 DEMO OF BUILT-IN MANIPULATORS VER 5*/
#include <iostream.h>
#include <conio.h>
void main()
{
    clrscr();
    cout << "**********************************";
    endl(cout);
    cout << "FIRST LINE";
    endl(cout);
    cout << "**********************************";
    endl(cout);
    cout << "SECOND LINE";
    endl(cout);
    cout << "**********************************";
    endl(cout);
    cout << "THIRD LINE";
    endl(cout);
    cout << "**********************************";
    endl(cout);
    cout << "FOURTH LINE";
    endl(cout);
    cout << "**********************************";
    getch();
}
```

## 输出

```
**********************************
FIRST LINE
**********************************
SECOND LINE
**********************************
THIRD LINE
**********************************
FOURTH LINE
**********************************
```

说明：所有操纵符都以引用方式接受 `ostream` 类型的参数，因此我们可以将 `cout` 作为参数传递给 `endl`。所以编写 `endl (cout) ;` 与编写 `cout<<endl;` 的作用相同。

#### 11.5.1 创建您自己的操纵符

除了使用 C++ 的内置操纵符外，您还可以为任何目的创建自己的操纵符。要创建不带任何参数的自定义操纵符，语法如之前所示：

```cpp
ostream & manip_name (ostream & mycout)
{
------;
------;
------;
return mycout;
}
```

所有用户定义的操纵符都必须以引用方式接受 `ostream` 类型的参数，并以引用方式返回 `ostream` 类型。当我们使用此操纵符传递 `cout` 的引用时，操纵符所做的实际更改就好像我们正在使用 `cout` 一样。例如，考虑一个模拟双空格 _即_，当我们使用它时，会在流中留下两个空格并继续的操纵符。

```cpp
ostream & DS(ostream & mycout)
{
mycout << " " << " ";
return mycout;
}
```

要使用它，可以编写为 `cout<<DS<<"hello"<<DS;`。

这首先留下两个空格，打印 "hello"，然后再留下两个空格。如前所述，无论是用户定义的还是内置的操纵符，其主要优势在于可以使用 `>>` 和 `<<` 将其轻松放入 `cin` 和 `cout` 流中。操纵符的这一优势使其广受欢迎。

我们提供几个程序以便更好地理解。

```cpp
/*PROG 11.32 CREATING YOUR OWN MANIPULATOR VER 1*/

#include <iostream.h>
#include <conio.h>
```

```cpp
ostream & DS(ostream & mycout)
{
    mycout << " * ";
    return mycout;
}

void main()
{
    clrscr();
    cout << "Before Applying manipulator";
    endl(cout);
    cout << "HELLO";
    endl(cout);
    cout << "After applying own manipulator";
    endl(cout);
    cout << DS << "HELLO" << DS;
    getch();
}
```

## 输出

```
Before Applying manipulator
HELLO
After applying own manipulator
 * HELLO * 
```

说明：在程序中，以下给出的语句仅用于打印“hello”

```cpp
cout << "Before Applying manipulator";
endl(cout);
cout << "HELLO";
```

![](img/c847567204fa5bd1eb37c1263c328704_574_0.png)

```cpp
/*PROG 11.33 CREATING YOUR OWN MANIPULATOR VER 2*/
#include <iostream.h>
#include <conio.h>

/* Manipulator for two spaces */
ostream & DSD(ostream & mycout)
{
    mycout << " ";
    return mycout;
}

/* Manipulator for three spaces */
ostream & DST(ostream & mycout)
{
    mycout << "   ";
    return mycout;
}

void main()
{
    clrscr();
    cout << "Before Applying manipulator";
    endl(cout);
    cout << "HELLO";
    endl(cout);
    cout << "After applying own manipulator DSD";
    endl(cout);
    cout << DSD << "HELLO" << DSD;
    endl(cout);
    cout << "After applying own manipulator DST";
    endl(cout);
    cout << DST << "HELLO" << DST;
    getch();
}
```

## 输出

```
Before Applying manipulator
HELLO
After applying own manipulator DSD
 HELLO 
After applying own manipulator DST
   HELLO   
```

说明：此程序与前一个非常相似，唯一的区别是，在此程序中，我们声明了另一个用户定义的操纵符，用于在所需字符串“HELLO”的开头插入三个空格。下图显示了操纵符的实际实现。

![](img/c847567204fa5bd1eb37c1263c328704_576_0.png)

图 11.19. 实现多个用户定义的操纵符

```cpp
/* PROG 11.34 CREATING YOUR OWN MANIPULATOR VER 3 */
#include <iostream.h>
#include <conio.h>
/* CREATION OF MANIPULATOR */
ostream & Rup(ostream & mycout)
{
    mycout << "Rs ";
    return mycout;
}
void main()
{
    int money = 8000;
    clrscr();
    cout << "---------------------------------";
    endl(cout);
    cout << "AMOUNT IS SHOWN HERE";
    endl(cout);
    cout << "---------------------------------";
    endl(cout);
    cout << Rup << money << "/-" << endl;
    cout << "---------------------------------";
    endl(cout);
    getch();
}
```

## 输出

```
---------------------------------
AMOUNT IS SHOWN HERE
---------------------------------
Rs 8000/-
---------------------------------
```

说明：用户定义的操纵符 Rup 仅在 `cout` 语句中使用的位置显示“Rs”。它也可以以这种方式使用。
Rup (cout);
cout<<money<<'!'<<endl;
由于 Rup 接受 `ostream` 类型的引用，我们将 `cout` 传递给它。

```cpp
/* PROG 11.35 CREATING YOUR OWN MANIPULATOR VER 4 */
#include <iostream.h>
#include <conio.h>
#include <iomanip.h>
ostream & format(ostream & mycout)
{
    mycout << setw(8) << setfill('$');
    return mycout;
}

void main()
{
    int num1 = 1234;
    float num2 = 35.56;
    char *str = "HELLO";
    clrscr();
    cout << format << num1 << endl;
    cout << format << num2 << endl;
    cout << format << str << endl;
    getch();
}
```

## 输出

```
$$$$1234
$$$35.56
$$$HELLO
```

## 说明：

当与 `cout` 一起调用时，操纵符 `format` 会执行两件事：它将宽度设置为 8，并将填充字符设置为 '$'。对于所有三个数据 `num1`、`num2` 和 `str`，单次调用 `format` 即可设置宽度并设置填充字符 '$'。您可以根据需要使用任何格式化操纵符，并将其作为自己的操纵符。

## PROG 11.36 创建您自己的操纵符 VER 5

```cpp
/*PROG 11.36 CREATING YOUR OWN MANIPULATOR VER 5*/
#include <iostream.h>
#include <conio.h>

/*CREATION OF MANIPULATOR STARTS*/

ostream & tab(ostream & mycout)
{
    mycout << "\t";
    return mycout;
}

ostream & new_line(ostream & mycout)
{
    mycout << "\n";
    return mycout;
}

ostream & bell_alert(ostream & mycout)
{
    mycout << "\a";
    return mycout;
}

ostream & ver_tab(ostream & mycout)
{
    mycout << "\v";
    return mycout;
}

ostream & wel_msg(ostream & mycout)
```





```cpp
{
mycout << "WELCOME";
return mycout;
}

/* CREATION OF MANIPULATOR FINISH HERE */

void main( )
{
int a=5,b=6;
char *name = "hari";
clrscr( );
cout << "_____________________" << endl;
cout << "DEMO OF TAB AND NEW LINE" << endl;
cout << " " << endl;
cout << a << "\t" << b << "\n" << new_line;
cout << endl;
cout << "_____________________" << endl;
cout << "DEMO OF VERTICAL TAB AND NEW LINE" << endl;
cout << a << "\v" << tab << b << new_line;
cout << endl;
cout << "_____________________" << endl;
cout << "\w" << msg << name << new_line;
cout << endl;
cout << "_____________________" << endl;
cout << "DEMO OF BELL ALERT" << endl;
cout << "\a" << bell_alert << a << tab << bell_alert << b << new_line;
getch( );
}
```

## OUTPUT :

```
_________________________________________________________
DEMO OF TAB AND NEW LINE
_________________________________________________________
5       6
_________________________________________________________
DEMO OF VERTICAL TAB AND NEW LINE
_________________________________________________________
5
6
----------------------
WELCOME hari
----------------------
DEMO OF BELL ALERT
----------------------
5       6
```

## EXPLANATION :

在程序中，我们创建了一系列操纵符：用于水平制表符（'\t'）的 tab，用于换行（'\n'）的 new_line，用于垂直制表符（'\v'）的 ver_tab，用于打印欢迎信息的 wel_msg，以及用于铃声提醒（'\a'）的 bell_alert。其余语句不言自明。

## 11.6 值得深思的要点

- 1. 流是字节序列。
- 2. ios 是流类层次结构中的最顶层类。
- 3. 输入和输出最常用的流类是 istream 和 ostream。
- 4. cin 被视为标准输入流，因为它从标准输入流设备（即键盘）读取数据并将其放入程序中。
- 5. cout 被视为标准输出流，因为它从程序读取数据并将其输出到标准输出设备（即屏幕）。
- 6. 使用 cout 和 cin 配合 << 和 >> 进行简单的输入输出称为非格式化输入/输出操作。
- 7. 从键盘读取单个字符使用 get 函数，向屏幕写入字符使用 put 函数。
- 8. 读取包含空格的整行文本，可以使用 getline。
- 9. 设置输入输出的各种标志，可以使用 cout.setf。
- 10. 操纵符是一种特殊函数，它接受 ostream 类的引用并返回 ostream 类的引用。
- 11. 它们优于对应的 ios 格式化函数，因为可以直接放入输入输出流中。

## EXERCISE

### A. 回答以下问题：

- 1. 你对流的理解是什么？
- 2. C++ 提供了哪些不同类型的流类？
- 3. 什么是格式化和非格式化输入/输出？
- 4. cin 和 cout 如何与 >> 和 << 运算符一起工作？
- 5. setf 函数的重要性是什么？
- 6. setf 函数可以接受哪些标志？
- 7. 什么是操纵符？
- 8. 操纵符与 ios 函数有何不同？
- 9. 我们如何创建自己的操纵符？

### B. 脑力训练：

- 1. 创建一个名为 skiptoletter 的输入操纵符，它读取并丢弃所有非字母字符。当找到第一个字母时，操纵符将其放回输入流并返回。编写一个合适的 main 函数来说明该操纵符的用法。

## 第 12 章 C++中的文件处理

### 12.1 简介

我们都知道 RAM 是易失性内存，PC 关机后 RAM 中存储的任何数据都会丢失。目前为止我们看到的所有程序都使用了 RAM。程序中定义的任何数据变量在程序执行结束后都会被销毁。此外，程序生成的输出也会丢失。

一种解决方案是打印程序和输出。这在一定程度上可能有帮助，但对于实际用途来说并不合适。因此，在大多数实际应用中，数据存储在文本文件中，这些文件永久存储在硬盘、软盘、光盘或任何其他持久存储介质上。这些文件可以再次读取，也可以修改。

数据文件是存储在持久存储区中的数据项集合。C++ 语言提供了创建这些数据文件、向其中写入数据、读回数据、修改它们以及更多操作的功能。程序数据或输出可以存储在这些文件中，并且在程序执行结束后仍然保留。数据可以在需要时读取，并在修改后放回文件中。只要存储介质不崩溃或损坏，数据就安全。

从持久存储的角度来看，文件是持久存储介质中的一块内存空间区域，可以使用头文件 iostream.h 中提供的内置库函数和类进行访问，也可以使用操作系统的流调用进行访问。高级文件是指使用库函数进行访问和操作的文件。在数据传输过程中，它们使用流。流是指向用于传输数据的内存缓冲区的指针。通常，流可以被视为从源到目标流动的字节序列。I/O 流可以是文本流或二进制流，具体取决于以何种模式打开文件。文本流包含文本行，文本流中的字符可以根据需要进行操作。但二进制流是未经任何修改的未处理数据序列。标准 I/O 流或流指针是 cin（用于读取）、cout（用于写入）和 cerr（用于错误）。默认情况下，cin 代表键盘，stdout 和 stderr 代表显示器 VDU。

低级文件使用程序运行所在操作系统的系统调用。

### 12.2 文件流

在 C++ 中，有三个主要类用于处理磁盘文件的输入和输出。它们是：

- (a) ifstream
- (b) ofstream
- (c) fstream

(a) **ifstream** 类是专门用于磁盘文件输入的 istream 派生类。其构造函数会自动创建并附加一个 **filebuf** 缓冲区对象。可以通过构造函数方法或使用 **ifstream** 类的 open 方法创建文件。关闭文件可以使用 close 方法。**ifstream** 只能用于读取文件。

(b) **ofstream** 类是专门用于磁盘文件输出的 ostream 派生类。其所有构造函数都会自动创建并关联一个 **filebuf** 缓冲区对象。可以通过构造函数方法或使用 **ofstream** 类的 open 方法创建文件。关闭文件可以使用 close 方法。**ofstream** 只能用于向文件写入。

(c) **fstream** 类是专门用于组合磁盘文件输入和输出的 iostream 派生类。其构造函数会自动创建并附加一个 **filebuf** 缓冲区对象。可以通过构造函数方法或使用 **fstream** 类的 open 方法创建文件。关闭文件可以使用 close 方法。**fstream** 类可用于读取、写入、追加或执行任何其他操作，我们稍后将看到。

### 12.3 打开和关闭文件

打开文件时可以使用上述讨论的任何文件流。要仅打开文件进行读取，可以使用 ifstream 类，如下所示：

- (a) ifstream rdfil e("demo.txt")

上述方法创建一个 ifstream 类型的对象并将其附加到文件 "demo.txt"。文件以只读方式打开。该对象通过调用 ifstream 类的构造函数并传递一个 char* 类型的参数（即要打开的文件名）来创建。一旦文件以读取模式打开，文件指针就会放置在文件开头。我们假设打开文件时没有错误。错误处理将在后面讨论。假设文件打开成功。我们可以从文件中读取，如下所示：

```
char str[10];
file >> str;
```

从文件中读取的字符串（假设文件包含字符串 "hello"）将存储在变量 str 中。稍后可以通过调用类的 close 方法关闭文件，如下所示：



```cpp
file.close();
```

调用 close 方法可确保与文件相关的缓冲区中存储的所有数据都将写入磁盘，并且所有链接都将断开。在使用完文件后，请务必养成关闭文件的习惯。

- (b) ifstream rdfile;

```cpp
rdfile.open("demo.txt");
```

这是打开文件的第二种方法。首先创建一个 ifstream 类类型的对象。然后使用 ifstream 类的 open 函数打开文件。

同样，我们可以使用 ofstream 类以仅写入方式打开文件，如下所示：

- (a) ofstream wrfile("demo.txt");

- (b) ofstream wrfile;

```cpp
wrfile.open("demo.txt");
```

上述方法的说明与 ifstream 类的说明类似。可以将数据写入文件，如下所示：

```cpp
wrfile << "hello";
```

可以关闭文件，如下所示：

```cpp
wrfile.close();
```

ifstream 类和 ofstream 类仅适用于我们只想从文件读取或只想写入文件的情况。当我们想要对同一文件执行读取和写入操作时，有两种方法：

- 第一种是创建 ifstream 和 ofstream 类的两个独立对象。写入完成后，关闭文件，并使用 ifstream 类的对象以读取方式打开文件。

- 第二种方法是仅创建一个 fstream 类的对象，并按如下方式使用：

```cpp
fstream file;
file.open("demo.txt", ios::out);
//perform writing operation;
file.close();
file.open("demo.txt", ios::in);
//perform reading operation;
```

在 fstream 类的 open 函数中，第二个参数是文件打开模式。模式 ios::in 用于读取，ios::out 仅用于写入。这些模式定义为类 ios 中的枚举常量，因此使用作用域解析运算符。我们将在本章后面讨论更多模式。

请注意，fstream 对象没有 ios::in 或 ios::out 的默认模式。如果您的 fstream 对象既读取又写入文件，则必须同时指定两种模式。我们还可以使用 fstream 的构造函数方法来创建和打开文件，如下所示：

```cpp
fstream file("num.txt", ios::in);
char str[10];
file >> str;
cout << str << endl;
```

先看一些编程示例，然后我们将了解可以用于处理文件的其他模式。

/*PROG 12.1 DEMO OF FILE HANDLING, WRITING TO FILE VER 1*/
#include <iostream.h>
#include <fstream.h>
#include <conio.h>

void main()
{
  clrscr();
  ofstream fobj("demo.txt");
  fobj << "FILE HANDLING DEMONSTRATION " << endl;
  fobj.close();
  getch();
}

输出：
（空白屏幕）

说明：语句 ofstream fobj("demo.txt"); 创建一个名为 fobj 的 ofstream 类类型对象，并将文件名传递为 "demo.txt"。这种创建文件的方式称为构造函数表示法，因为我们通过调用构造函数来创建 ofstream 类型的对象，该构造函数接受 char * 类型的参数。执行上述语句后，将创建一个名为 fobj 的文件流并将其链接到文件 "demo.txt"。现在，当您想要向文件写入内容时，可以使用 << 运算符如所示进行写入。

```cpp
fobj << "FILE HANDLING DEMONSTRATION" << endl;
```

这将字符串 "FILE HANDLING DEMONSTRATION" 写入文件 "demo.txt"。

请注意，ofstream 类仅用于向磁盘文件写入。您不能使用 ofstream 对象从文件读取。一旦使用 ofstream 类类型的对象打开文件，文件将自动以写入模式打开。这就是为什么在打开文件时未指定模式的原因。如果文件 "demo.txt" 已经存在，其内容将被销毁，文件指针将放置在文件开头。如果文件不存在，则将创建该文件。

/*PROG 12.2 DEMO OF FILE HANDLING, WRITING TO FILE VER 2 */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>

void main()
{
  clrscr();
  ofstream fobj;
  fobj.open("demo.txt");
  fobj << " FILE HANDLING DEMO" << endl;
  fobj.close();
  getch();
}
输出：
（空白屏幕）

说明：该程序展示了以仅写入方式打开文件的另一种方法：它只是创建一个 ofstream 类类型的对象，并使用 open 方法打开文件。其余部分与前一程序中解释的相同。open 方法还有一个参数，用于指定我们想要以何种模式打开文件。这里写入模式为 ios::out，但对于 ofstream 类来说这是可选的，因为默认情况下文件仅以写入方式打开。

/* PROG 12.3 DEMO OF FILE HANDLING, READING FROM FILE VER 1*/
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
clrscr();
ifstream fobj;
fobj.open("demo.txt");
char str[30];
fobj.getline(str,30);
cout << "STRING READ FROM FILE" << endl;
cout << str << endl;
fobj.close();
getch();
}
输出：
从文件读取的字符串
FILE HANDLING DEMO

说明：语句 ifstream fobj; 创建一个名为 fobj 的 ifstream 类型对象。ifstream 类仅用于读取。我们使用 open 方法打开文件。我们想要打开的文件名作为参数传递给 open 方法。open 方法打开文件 demo.txt 并将对象 fobj 链接到该文件。现在，此对象 fobj 充当从文件 "demo.txt" 读取的流。我们从文件读取如下：
fobj.getline(str,30);

上述行从文件 "demo.txt" 读取前 29 个字符，或者读取直到遇到 "\n" 为止的字符数。扫描的字符串存储在 str 中，我们使用标准输出流 cout 将其显示在屏幕上。

请注意以下两行：

```cpp
ifstream fobj;
fobj.open("demo.txt");
```

可以写成：

```cpp
ifstream fobj("demo.txt");
```

与我们对 ofstream 类所做的一样。

open 方法还有一个参数，用于指定我们想要以何种模式打开文件。这里读取模式为 ios::in，但对于 ifstream 类来说这是可选的，因为默认情况下文件仅以读取方式打开。

/* PROG 12.4 WRITING PERSON DATA TO FILE */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>

void main()
{
    clrscr();
    ofstream fobj;
    fobj.open("demo.txt");
    char name[25];
    int age;
    char sex;
    cout << "ENTER NAME HERE := ";
    cin.getline(name,25);
    cout << "\nENTER THE AGE AND SEX := ";
    cin >> age >> sex;
    fobj << name << endl << age << endl << sex << endl;
    fobj.close();
    getch();
}
输出：
在此处输入姓名 := HARI MOHAN PANDEY
输入年龄和性别 := 24 M

说明：在程序中，我们打开了文件 demo.txt。在文件中，我们输入个人的详细信息，即：姓名、年龄和性别。我们从标准输入流（即键盘）获取输入，并将扫描的数据写入文件 demo.txt，该文件链接到 `fobj`（`ofstream` 类类型的对象）。请注意，每个数据项写入文件后，都会插入一个新行。在从文件读取数据时，这非常方便。

/* PROG 12.5 READING PERSON DATA FROM FILE */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
ifstream fobj;
fobj.open("demo.txt");
char name[20];
int age;
char sex;
fobj.getline(name,20);
fobj >> age >> sex;
cout << "Name :" << name << "\nAge :" << age << "\nSex :" << sex
<< endl;
fobj.close();
}
输出：
姓名：Hari
年龄：25
性别：M

说明：在这里，我们打开了在前一个程序中创建的文件。我们创建三个变量：`name`、`age` 和 `sex`。使用名为 fobj 的 ifstream 类型对象以读取模式打开文件。当我们写入 `fobj.getline(name, 20);` 时，它从文件 demo.txt 读取姓名。之后，在下一条语句中从文件读取年龄和性别，即：`fobj >> age >> sex;` 这类似于使用 cin 从键盘读取，但这里不是从键盘，而是从文件读取。

### 12.4 文件打开模式

### 表 12.1：文件打开模式

| 序号 | 模式 | 含义 |
|---|---|---|
| 1. | ios::in | 仅以读取模式打开文件 |
| 2. | ios::out | 仅以写入模式打开文件 |
| 3. | ios::app | 以追加模式打开文件 |
| 4. | ios::trunc | 如果文件已存在，则删除文件内容 |
| 5. | ios::nocreate | 如果文件不存在，open 函数将失败 |
| 6. | ios::noreplace | 如果文件已存在，则打开文件 |
| 7. | ios::binary | 打开二进制文件 |
| 8. | ios::ate | 打开文件时，文件指针移动到文件末尾。 |

所有模式的简要说明如下：

- 1. **ios::trunc**
   如果文件已存在，则其内容将被丢弃。如果指定了 ios::out，且未指定 ios::ate、ios::app 和 ios::in，则隐含此模式。

- 2. **ios::noreplace**
   如果文件已存在，则函数失败。如果文件不存在，此模式会自动以写入方式打开文件。

- 3. **ios::binary**
   以二进制模式打开文件（默认为文本模式）。

- 4. **ios::in**
   文件以输入方式打开。原始文件（如果存在）不会被截断。

- 5. **ios::ate**
   函数会定位到文件末尾。当将第一个新字节写入文件时，它会被追加到末尾，但当写入后续字节时，它们会写入当前位置，即文件中的任何位置。

- 6. **ios::app**
   函数会定位到文件末尾。当将新字节写入文件时，它们始终会被追加到末尾，即使使用 ostream::seekp 函数移动了位置。

- 7. **ios::nocreate**
   如果文件不存在，则函数失败。

- 8. 一个文件可以以多种模式打开。可以使用按位或符号（`|`）组合多个模式，如下所示：
   ```cpp
   file.open("demo.txt", ios::in|ios::out|ios::binary);
   */

/*PROG 12.6 READING AND WRITING THE SAME FILE IN ONE PROGRAM VER 1*/
#include <iostream.h>
#include <fstream.h>

void main()
{
    fstream rw;





```cpp
rw.open("demo1.txt", ios :: out);
char str[50];

cout << "ENTER A STRING" << endl;
cin.getline(str, 50);

rw << str << endl;

rw.close();

rw.open("demo1.txt", ios :: in);
rw.getline(str, 50);
cout << "STRING READ FROM FILE" << endl;
cout << str << endl;
rw.close();
}
```

输出：

ENTER A STRING
Hello pandey
STRING READ FROM FILE
Hello pandey

解释：使用 fstream 类的对象，可以通过 open 函数以读写两种模式打开文件。最初，文件以写入模式打开，如下所示：

```cpp
rw.open("demo1.txt", ios :: out);
```

第二个参数是文件打开标志。ios 是一个类，out 是该类的属性。两者合写为 ios :: out，表示我们已以写入模式打开文件 demo1.txt。同样，如果文件不存在，则会创建它。如果文件已存在，则其中的所有内容将被清除。从标准输入流获取一个字符串，并通过 rw << str << endl; 写入文件，然后通过调用 close 方法关闭文件，如下所示：

```cpp
rw.close();
```

文件关闭会清除与文件 demo1.txt 相关的所有缓冲区，并将文件 demo1.txt 从 fstream 对象 rw 中分离。必须关闭文件，因为随着字符写入文件，指针会在文件中前进；在将字符串 str 写入文件后，指针将前进 sizeof(str) 字节。要将指针移回文件开头并以读取模式重新打开文件，必须关闭文件。

要读取刚才输入的内容，我们需要再次打开文件。但这次使用 ios :: in 标志以读取模式打开。该标志以读取模式打开文件 demo1.txt。我们通过以下方式从文件中读取字符串：

```cpp
rw.getline(str, 50);
```

这将通过 rw 从文件指针读取字符串，并将字符串存储在 str 中。然后使用标准输出流 cout 将读取的字符串显示回屏幕。

```cpp
/*PROG 12.7 READING AND WRITING THE SAME FILE IN ONE PROGRAM VER 2 */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
fstream rw;
rw.open("demo1.txt", ios :: out | ios :: in);
char str[50];
clrscr();
cout << "Enter a string" << endl;
cin.getline(str, 50);
rw << str << endl;
rw.seekg(ios :: beg);
rw.getline(str, 50);
cout << "String read from file" << endl;
cout << str << endl;
rw.close();
}
```

输出：
Enter a string
MPSTME, NMIMS UNIVERSITY MUMBAI
String read from file
MPSTME, NMIMS UNIVERSITY MUMBAI

![](img/c847567204fa5bd1eb37c1263c328704_591_0.png)

图 12.1. 程序 12.7 的输出屏幕

解释：可以通过使用按位或符号（|）对标志进行或运算，以多种模式打开文件。给出的语句如下：

```cpp
rw.open("demo1.txt", ios :: out | ios :: in);
```

该语句以读写方式打开文件“demo1.txt”。最初，文件指针位于文件开头。从键盘读取字符串并写入文件后，指针会前进 len 个位置，其中 len 是写入文件 demo1.txt 的字符串长度。要从文件中读回字符串，指针必须位于文件开头。为此，我们使用了 seekg 函数（稍后详细讨论），该函数将文件指针从开头（第二个参数）移动到第 0 个字节（第一个参数）。现在我们可以从文件中读取。字符串被读取并显示。

```cpp
/*PROG 12.8 READING AND WRITING MOBILE DETAIL */
#include <iostream.h>
#include <fstream.h>
void main()
{
fstream rw;
rw.open("demo2.txt", ios :: out);
char mcomp[20], model[10];
float price;
cout << "Enter the mobile model" << endl;
cin.getline(model, 10);
cout << "Enter the mobile company" << endl;
cin.getline(mcomp, 20);
cout << "Enter the mobile price" << endl;
cin >> price;
rw << model << endl << mcomp << endl << price << endl;
rw.close();
rw.open("demo2.txt", ios :: in);
rw.getline(model, 10);
rw.getline(mcomp, 20);
rw >> price;
cout << "Mobile details read from file" << endl;
cout << "Model : " << model << endl;
cout << "Company : " << mcomp << endl;
cout << "Price : " << price << endl;
rw.close();
}
```

输出：
Enter the mobile model
z550i
Enter the mobile company
Sony
Enter the mobile price
8000
Mobile details read from file
Model :- z550i
Company :- Sony
Price :- 8000

![](img/c847567204fa5bd1eb37c1263c328704_593_0.png)

图 12.2. 程序 12.8 的输出屏幕。

解释：该程序很简单。我们从键盘输入移动设备详细信息，将其写入文件并关闭文件。我们以读取模式打开文件，从文件中读取移动设备详细信息并在屏幕上显示。

### 12.5 检查文件结束

当文件以读取模式打开时，只要文件打开且未遇到文件结束，就可以从文件中读取数据。可以通过两种方式检查文件结束：

- (A) 在第一种方法中，可以将文件流对象写在 while 循环中，如下所示：

```cpp
while (filestr)
{
read from file pointer by filestr;
process data;
}
```

只要我们在读取，filestr 就返回非零值。一旦遇到文件结束，filestr 返回零，while 循环终止。

- (B) 第二种方法也是最常用的方法，即使用 eof() 函数查找文件。只要文件中有数据，即未到达文件结束，eof() 函数就返回零。一旦到达文件结束，eof() 函数就返回非零值。它可以与 while 循环一起使用，如下所示：

```cpp
while (filestr.eof() == 0) or while (filestr.eof())
{
read from file pointer by filestr;
process data;
}
```

```cpp
/*PROG 12.9 DEMO OF EOF FUNCTION AND APPEND MODE */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
fstream rw;
char str[100];
clrscr();
rw.open("demo.txt", ios :: in);
cout << "data read from file" << endl;
while (rw.eof() == 0)
{
rw.getline(str, 100);
cout << str << endl;
}
rw.close();
rw.open("demo.txt", ios :: app);
cin.getline(str, 100);
rw << str << endl;
rw.close();
rw.open("demo.txt", ios :: in);
cout << "File with append data \n";
while (rw.eof() == 0)
{
rw.getline(str, 100);
cout << str << endl;
}
rw.close();
getch();
}
```

输出：
data read from file
This program for checking end of file
Hello C ++
File with append data
This program for checking end of file
Hello C ++

解释：文件 demo.txt 最初以读取模式打开。只要我们在从文件中读取，eof 函数就返回 0。一旦到达文件结束，eof 函数就返回非零值。我们从文件中读取，直到 eof 函数返回 0。在 while 循环的每次迭代中，我们读取最多 99 个字符的字符串 str。一旦遇到文件结束，while 循环终止。我们关闭文件，并使用 ios :: app 标志以追加模式打开文件。当文件以追加模式打开时，文件指针位于文件末尾。用户输入的要追加到文件的字符串会被追加到文件中。再次关闭文件。接下来，文件以读取模式打开并显示，显示追加的字符串连同追加前的原始内容。

```cpp
/* PROG 12.10 TO READING AND WRITING USING GET AND PUT */
#include <iostream.h>
#include <fstream.h>
#include <stdio.h>
void main()
{
fstream rw;
char ch;
rw.open("temp.txt", ios :: in | ios :: out);
cout << "Enter some data " << endl;
cin.get(ch);
while (ch != EOF)
{
rw.put(ch);
cin.get(ch);
}
rw.seekg(0, ios :: beg);
while (rw.eof() == 0)
{
cout.put(ch);
rw.get(ch);
}
rw.close();
}
```

输出：
Enter some data
Hari Mohan Pandey faculty in CSE Dept.(Enter F6 or Ctrl+Z)Z
Hari Mohan Pandey faculty in CSE Dept.(Enter F6 or Ctrl+Z)

解释：put 和 get 两个函数允许我们顺序写入和读取文件。我们以读写模式打开文件 temp.txt。我们提示用户输入一些数据。数据使用 get 逐字符扫描，并使用 put 逐字符写入文件。当用户输入 F6 或 Ctrl+Z 时，第一个 while 循环终止。然后通过编写 rw.seekg(0, ios :: beg) 将指针移动到文件开头。现在，我们逐字符从文件中读取，直到到达文件结束。EOF 是在文件 stdio.h 中定义的宏，其 ASCII 值为 26。

```cpp
/*PROG 12.11 FILE COPYING USING GET AND PUT */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>

void main()
{
    fstream source, dest;
    char sfile[15], dfile[15];
    char ch;
    clrscr();
    cout << "Enter the source file name" << endl;
    cin >> sfile;
    source.open(sfile, ios :: in);
    cout << "Enter the destination file name" << endl;
    cin >> dfile;
    dest.open(dfile, ios :: out);
    while (source.eof() == 0)
    {
        source.get(ch);
        dest.put(ch);
    }
    source.close();
    dest.close();
}
```

输出：
Enter the source file name
Hari.txt
Enter the destination file name
Pandey.txt



![](img/c847567204fa5bd1eb37c1263c328704_597_0.png)

### 图 12.3. 程序 12.11 的输出屏幕。

### 说明

我们从用户处输入源文件名和目标文件名。假设源文件存在，因此程序中未添加任何错误检查代码。然后以读取模式打开源文件，以写入模式打开目标文件。我们一次从源文件中读取一个字符，并将其写入目标文件。此过程持续到源文件读取完毕。最后关闭两个文件。

```cpp
/* PROG 12.12 WORKING WITH TWO FILES AT A TIME */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
fstream f1, f2;
clrscr();
f1.open("names.txt", ios::out);
f1 << "Hari" << endl;
f1 << "Vijay" << endl;
f1 << "Ranjana" << endl;
f1.close();
f2.open("name.txt", ios::out);
f2 << "Pandey" << endl;
f2 << "Nath" << endl;
f2 << "Pandey" << endl;
f2.close();
f1.open("names.txt", ios::in);
f2.open("name.txt", ios::in);
char str[15];
while (f1.eof() == 0)
{
f1.getline(str, 15);
cout << str << " ";
f2.getline(str, 15);
cout << str << endl;
}
f1.close();
f2.close();
}
```

### 输出

- Hari Pandey
- Vijay Nath
- Ranjana Pandey

![](img/c847567204fa5bd1eb37c1263c328704_598_0.png)

### 图 12.4. 程序 12.12 的输出屏幕。

### 说明

在程序中，我们使用了两个文件：names.txt（存储了一些姓名）和 snames.txt（存储了姓氏）。我们同时打开这两个文件并显示全名。如果遇到第一个文件的末尾，则终止程序。

```cpp
/* PROG 12.13 COUNTING NUMBER OF CHARACTERS IN FILE */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
fstream rw;
char str[50];
int count = 0;
char ch;
clrscr();
rw.open("demo1.txt", ios::in);
cout << "Data read from file" << endl;
rw.get(ch);
while (rw.eof() == 0)
{
    cout.put(ch);
    rw.get(ch);
    count++;
}
cout << "\nNumber of character in file :- " << count << endl;
rw.close();
}
```

### 输出

从文件读取的数据
MPSTME, NMIMS UNIVERSITY MUMBAI
C 语言中的文件处理
文件中的字符数 :- 46

![](img/c847567204fa5bd1eb37c1263c328704_599_0.png)

### 图 12.5. 程序 12.13 的输出屏幕。

### 说明

该程序以读取模式打开文件 demo1.txt。它逐字符读取文件，并在每次迭代中递增计数。退出 while 循环后，count 显示文件中的字符数。注意，如果您通过手动查找字符数来交叉检查输出，则需要为换行符额外加 4。

### 12.6 文件随机访问

随机访问是指从文件中的任意位置随机读取数据。为此，我们需要先在文件中设置文件指针的位置，然后读取数据。C++ 文件流类提供了以下函数来操作文件中任意位置的文件指针。借助这些函数，我们可以以随机方式访问数据。

- (a) Seekg()
- (b) seekp()
- (c) tellg()
- (d) tellp()

函数 seekg 和 tellg 用于从文件读取时，即与获取指针（get pointer）一起使用，因此后缀为 g。函数 tellp 和 seekp 用于向文件写入时，即使用放置指针（put pointer）时，因此后缀为 p。seek（p/g）函数将指针移动到指定位置，tell（p/g）给出当前指针的位置。最常用的函数是 seekg，其语法如下：

```cpp
istream & seekg (streamoff off, ios::seek_dir dir);
```

off 是新的偏移量值，streamoff 是等价于 long 的 typedef，偏移量为正表示向前移动，为负表示向后移动，0 表示保持当前位置。文件中的第一个字节位于位置 0。dir 是查找方向。必须是以下枚举值之一：

- ios::beg 从流的开头查找。
- ios::cur 从流的当前位置查找。
- ios::end 从流的末尾查找。

- ifstream file;
- file.seekg(2, ios::beg); // 从开头算起的第三个字节。
- file.seekg(6, ios::cur); // 从当前位置向前移动 6 个字节。
- file.seekg(-5, ios::cur); // 从当前位置向后移动 5 个字节。
- file.seekg(-4, ios::end); // 从末尾向后移动 4 个字节。
- file.seekg(0, ios::cur); // 保持当前位置。

与 seekg 类似，可以使用 seekp 在打开用于写入的文件内移动指针。函数 tellg 和 tellp 可用于通过打开文件并将指针移动到文件末尾来查找文件中的字节数。用法如下：

```cpp
ofstream file("num.txt", ios::ate);
```

```cpp
cout << file.tellp() << endl;
```

打开文件时，指针位于文件末尾，tellp 将返回文件中的字节数。同样，可以使用 tellg，如下所示：

```cpp
ifstream file("num.txt", ios::in);
```

```cpp
file.seekg(0, ios::end);
```

```cpp
cout << file.tellg() << endl;
```

以读取模式打开文件时，文件指针位于文件开头，因此我们使用 seekg 将指针移动到文件末尾。

现在让我们看几个使用这些函数的程序。

```cpp
/* PROG 12.14 REVERSING FILE CONTENTS */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
fstream file;
int count, x = 1;

char ch;
clrscr();
file.open("num.txt", ios::in);
cout << "file contents";
cout << endl;
while (file.eof() == 0)
{
  file.get(ch);
  cout.put(ch);
}
cout << endl;
cout << "Reversing contents";
cout << endl;
file.clear();
file.seekg(0, ios::end);
count = file.tellg();
while (x < count)
{
  file.seekg(-x, ios::end);
  file.get(ch);
  cout.put(ch);
  x++;
}
cout << endl;
file.close();
getch();
}
```

### 输出

file contents
Love is blind
I Love programming
Reversing contents
gnimmargorp evol I
dnilb si evol.

### 说明

最初以读取模式打开文件并显示其内容。随后文件到达末尾并设置错误位。必须清除此文件结束位，否则在将指针设置到文件最后一个字符后将无法从文件中读取。然后按如下方式找出文件中的字符数：

```cpp
file.seekg(0, ios::end);
count = file.tellg();
```

现在，要显示文件的逆序内容，我们从 1 开始，一直持续到 x <= count。当 x = 1 时，我们按如下方式从末尾读取第一个字符：

```cpp
file.seekg(x, ios::end);
file.get(ch);
```

使用 cout.put(ch) 显示该字符。随着 x 递增，我们得到第二个字符，依此类推。

```cpp
/* PROG 12.15 RANDOM ACCESS DEMO, PRINTING NAME "PARI" */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
fstream file;
char ch;
clrscr();
file.open("alpha.txt", ios::out);
file << "ABCDEFGHIJKLMNOPQRSTUV";
file.close();
file.open("alpha.txt", ios::in);
//file character is at 0 pos
//16th byte from beginning
file.seekg(15, ios::beg);
file.get(ch);
cout << ch; //prints P
//first character from the beginning
file.seekg(0, ios::beg);
file.get(ch);
cout << ch; //prints A
//11th character from end Z at -3, 'R'
file.seekg(-5, ios::end);
file.get(ch);
cout << ch; //prints R
//10th character from current position
//including current pos 'I'
file.seekg(-10, ios::cur);
file.get(ch);
cout << ch; //prints I
cout << endl;
file.close();
}
```

### 输出

PARI

![](img/c847567204fa5bd1eb37c1263c328704_603_0.png)

### 图 12.6. 程序 12.15 的输出屏幕。

### 说明

该程序在适当位置插入了注释，因此相当自解释。如果在文件中放置 \n（如程序中所示），则从 -3 位置开始计数 z，否则从 -1 位置开始计数 z（删除 \n）。

```cpp
/*PROG 12.16 COUNTING LINES AND CHARACTERS */

#include <iostream.h>
#include <fstream.h>
#include <stdio.h>

void main()
{
 fstream file;
 int lines=0, count=0;
 char ch;
 file.open("temp.txt", ios::out);
 cout << "Enter some text\n";
 cin.get(ch);
 while (ch != 'EOF')
 {
 file.put(ch);
 cin.get(ch);
 }
 file.close();
 file.open("temp.txt", ios::in);
 while (file.eof() == 0)
 {
 file.get(ch);
```





```cpp
if(ch == '\n')
{
    lines++;
    count++;
}
cout << "Number of characters :=" << count-lines-1 << endl;
cout << "Number of lines := " << lines << endl;
file.close();
}
```

输出：
Enter some text
One
Two
Three
Four
Number of characters = 15
Number of lines = 4

解释：要统计行数，我们检查 `\n`；要统计字符数，我们在 **while** 的每次迭代中递增 **count** 来计算所有字符。最终当 **while** 循环终止时，**count** 会比字符总数多 1。它还包括 `\n` 字符的数量。因此，最终显示的字符数为 **count-lines-1**。

```cpp
/* PROG 12.17 DEMO OF IOS::nocreate FLAG */
#include <iostream.h>
#include <fstream.h>
#include <stdlib.h>
#include <conio.h>

void main()
{
    fstream file;
    clrscr();
    file.open("silly.jos", ios::nocreate);
    if(file.fail())
    {
        cout << "File opening error" << endl;
        exit(0);
    }
}
```

输出：
File opening error

![](img/c847567204fa5bd1eb37c1263c328704_605_0.png)

图 12.7. 程序 12.17 的输出屏幕。

解释：我们假设文件 silly 不存在。如果文件已存在，ios::nocreate 不会打开文件，而是报错。打开时的错误通过 file.fail() 检查，如果打开文件时有错误，它将返回 true。由于文件不存在，if 条件为 true，因此 cout 显示“File opening error”，程序终止。

```cpp
/* PROG 12.18 READING AND WRITING NUMERIC DATA */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
    int i;
    clrscr();
    ofstream file("num.txt");
    for(i = 1; i <= 10; i++)
        cout << i << endl;
    file.close();
    ifstream file1("num.txt");
    while(1)
    {
        file1 >> i;
        if(file1.eof() == 0)
            break;
        cout << i << endl;
    }
    file1.close();
}
```

输出：
1
2

3
4
5
6
7
8
9
10

![](img/c847567204fa5bd1eb37c1263c328704_606_0.png)

图 12.8. 程序 12.18 的输出屏幕。

解释：该程序很简单。我们将 10 个数字输入文件，随后将其显示出来。请注意，C++ 中没有专门用于处理文件中数字的特殊函数。

### 12.7 命令行参数

在迄今为止使用的所有程序中，我们都编写了不带参数的 main()，但实际上 main() 确实接受参数，并且也有返回类型。C++ 中 main() 的原型如下：

```
int main(int argc, char * argv[])

or

int main(int argc, char ** argv)
```

参数数量被收集到参数 argc 中，它代表参数计数。每个参数的值存储在字符串数组 argv 中，它代表参数值。所有参数都是字符串类型，无论它们是 int、float 甚至是字符。默认情况下，如果未指定任何函数的返回类型，则假定为 int，这就是为什么 main() 前面的 int 是可选的。为了更好地理解，请参见以下示例。

```cpp
/*PROG 12.19 DEMO OF COMMAND LINE ARGUMENT */
#include <iostream.h>
#include <conio.h>
void main(int argc, char* argv[])
{
    int i;
    clrscr();
    for(i=1;i<argc;i++)
    cout<<"ARGUMENT="<<i<<" "<<argv[i]<<endl;
    getch();
}
```

输出：
ARGUMENT=1 HELLO
ARGUMENT=2 NMMS
ARGUMENT=3 UNIVERSITY
ARGUMENT=4 MUMBAI

解释：在 Visual C++ 环境中键入上述程序并构建该程序，它将按项目名称生成 exe 文件（假设项目名为 F19）。现在通过移动到项目目录来到 DOS 提示符。在我的笔记本电脑上，项目名为 F19，位于 C:\A:\ 下，因此：
C:\ATC>
C:\ATC>F19
C:\ATC>F19 HELLO NMMS UNIVERSITY MUMBAI
如下图所示：

![](img/c847567204fa5bd1eb37c1263c328704_607_0.png)

按下 Enter 键后，您将看到如下输出：

![](img/c847567204fa5bd1eb37c1263c328704_607_1.png)

这里参数总数为 4，存储在 argc 中，每个命令行参数之间用空格分隔。第一个参数是文件名本身，我们未打印它，F19.exe 存储在 argv[0] 中，第二个参数 HELLO 存储在 argv[1] 中，依此类推。参数名 argc 和 argv 不是固定的。它们可以是其他名称。

```cpp
/* PROG 12.20 SUM OF COMMAND LINE ARGUMENT */
#include <iostream.h>
#include <stdlib.h>
void main(int argc, char **argv)
{
    int i, sum = 0;
    for(i=0;i<argc;i++)
    sum=sum+atoi(argv[i]);
    cout<<"Sum is "<<sum<<endl;
}
```

输出：
C:\TC>F20 1 2 3 4 5 6 7 8 9
Sum is 45
C:\TC>

![](img/c847567204fa5bd1eb37c1263c328704_608_0.png)

图 12.11. 程序 12.20 的输出屏幕。

解释：如前所述，命令行提供的参数默认被视为字符串。我们以如下方式运行程序：F20 1 2 3 4 5 6 7 8 9

从第二个参数（即 1）开始，每个参数都借助内置函数 atoi 转换为整数，该函数的原型在头文件 stdlib.h 中给出，并累加到变量 sum 中。

```cpp
/* PROG 12.21 MAX OF COMMAND LINE ARGUMENTS, FLOAT DATA */
#include <iostream.h>
#include <stdlib.h>
void main(int argc, char **argv)
{
    int i;
    float max, t;
    max = atof(argv[1]);
    for(i=1; i<argc; i++)
    {
        t = atof(argv[i]);
        if(max<t)
            max = t;
    }
    cout<<"max is"<<max<<endl;
}
```

输出：
C:\TC>f21 4 4.5 6.7 2.34 56.8 78.90
max is78.900002
C:\TC>

![](img/c847567204fa5bd1eb37c1263c328704_609_0.png)

图 12.12. 程序 12.21 的输出屏幕。

解释：程序不言自明。请参阅上一程序的解释。

```cpp
/* PROG 12.22 SORTING COMMAND LINE ARGUMENTS */
#include <iostream.h>
#include <string.h>
void main(int argc, char **argv)
{
    char *temp;
    int i,j;
    for(i=1; i<argc; i++)
    {
        for(j=i+1; j<argc; j++)
        {
            if(strcmp(argv[i],argv[j])>0)
            {
                temp=argv[i];
                argv[i]=argv[j];
                argv[j]=temp;
            }
        }
    }
    for(i=1; i<argc; i++)
        cout<<argv[i]<<endl;
}
```

输出：
C:\TC>F22 ONE TWO THREE FOUR
FOUR
ONE
THREE
TWO

![](img/c847567204fa5bd1eb37c1263c328704_610_0.png)

图 12.13. 程序 12.22 的输出屏幕。

解释：程序的运行方式如下：
C:\TC>F22 ONE TWO THREE FOUR
如上图所示。字符串排序的逻辑在前面章节中已介绍。

```cpp
/* PROG 12.23 COPYING OF ONE FILE INTO ANOTHER WITH FILE NAMES SUPPLIED AS COMMAND LINE ARGUMENTS */

#include <iostream.h>
#include <fstream.h>
#include <stdlib.h>
void main(int argc, char **argv)
{
    fstream f1,f2;
    char ch;
    cout << argc << endl;
    if(argc != 3)
    {
        cout << "Usage : <filename> <source file> <dest file>";
        exit(0);
    }
    f1.open(argv[1], ios::in);
    f2.open(argv[2], ios::out);
    if(f1.fail())
    {
        cout << "File opening error";
        exit(0);
    }
    while(f1.eof() == 0)
    {
        f1.get(ch);
        f2.put(ch);
    }
    f1.close();
    f2.close();
}
```

解释：在该程序中，我们将源文件和目标文件作为命令行参数。如果参数数量不足，我们会显示一条错误消息。同样，如果打开源文件时出错，也会显示错误。如果一切正常，我们将逐字符将文件复制到目标文件中。

### 12.8 使用二进制模式

包括整数和浮点数在内的数值数据以及字符数据，都被视为字符数据，即字符串“file”在内存中占用 4 字节，整数 1245 占用 4 字节，1.23 也占用 4 字节。但是，当这些数据存储在磁盘文件中时，它们以二进制形式存储，并按其类型存储，即整数占用 2 字节，float 占用 4 字节，字符占用 1 字节。因此，如果将文件视为文本文件进行读写，且其中包含大量数值数据，将需要大量磁盘空间。为此，C++ 流类提供了 read 和 write 两个函数，用于以二进制形式读写数据。要以二进制模式打开文件，我们有模式 ios::binary。这两个函数的原型如下：

```
ostream &write(const char * pch, int nCount);
istream &read(char * pch, int nCount);
```

write 的第一个参数是字符数组的地址，第二个参数是要写入的字符数。fread 的参数类似，区别在于它执行读取而不是写入。

```cpp
/* PROG 12.24 READING AND WRITING OBJECT VER 1 */
#include <iostream.h>
#include <fstream.h>
#include <string.h>
#include <conio.h>
class person
{
 char name[10];
 int age;
public:
 void input(char n[], int a)
 {
 strcpy(name, n);
 age = a;
 }
 void show()
 {
 cout<<"Name = "<<name<<endl;
 cout<<"AGE = "<<age<<endl;
 }
};
void main()
{
 fstream file;
 clrscr();
 file.open("obj1.txt", ios::in | ios::out);
 person d;
 d.input("HARI",24);
 file.write((char*)&d,sizeof(d));
```



file.read((char*)&d, sizeof(d));
d.show();
file.close();
getch();
}

输出：
Name: HARI
Age: 24

说明：write 和 read 两个函数用于操作二进制文件。最初，我们使用 input 函数为对象 d 的数据成员赋值。然后调用 write 函数，其第一个参数为对象 d 的地址（即写入位置），第二个参数为对象的大小。将对象写入文件后，通过 read 函数进行读取，其语法与 write 类似。对象被读取后，通过调用 show 函数进行显示。

/* PROG 12.25 READING AND WRITING OBJECT VER 2 */

#include <iostream.h>
#include <fstream.h>
#include <string.h>
#include <conio.h>

class person
{
 char name[10];
 int age;
 char sex;

public :
 void input()
 {
 cout << "Enter person name" << endl;
 cin >> name;
 cout << "Enter age and sex" << endl;
 cin >> age >> sex;
 }

 void show()
 {
 cout << "Name :=" << name << endl;
 cout << "Age :=" << age << endl;
 cout << "Sex :=" << sex << endl;
 };
void main()
{
fstream file;
file.open("obj.txt", ios :: in | ios :: out);
person d[3];
int i;
clrscr();
for(i = 0; i < 3; i++ )
{
d[i].input();
file.write((char*)&d[i], sizeof(d[i]));
}
cout << "Data read from file" << endl;
for(i = 0; i < 3; i++ )
{
cout << "\n Person " << i + 1 << endl;
file.read((char*)&d[i], sizeof(d[i]));
d[i].show();
}
file.close();
}

输出：
Enter person name
HARI
Enter age and sex
24 m
Enter person name
MAN
Enter age and sex
26 M
Enter person name
RANJANA
Enter age and sex
23 F

Data read from file
Person 1
Name := HARI
Age := 24
Sex := m
Person 2
Name := MAN
Age := 26
Sex := M
Person 3
Name := RANJANA
Age := 23
Sex := F

说明：在程序中，我们有一个大小为 3 的 person 类型对象数组 d。我们运行 for 循环，使用 input 函数为所有三个对象的数据成员赋值。然后，对象使用 read 函数存储到文件中。在下一个 for 循环中，我们从文件读取对象，并使用 write 函数进行显示。

/* PROG 12.26 READING AND WRITING ARRAY */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>

void main( )
{
fstream file;
int a[10], i;

clrscr( );

file.open("arr.txt", ios :: in | ios :: out);
for(i = 0; i < 9; i++ )
a[i] = i + 1 ;

file.write((char *)&a, sizeof(a));
cout << "Array is" << endl;
for(i = 0; i < 9; i++ )
cout << endl << " " << a[i];
cout << endl;
file.close();
getch();
}

输出：
Array is
1
2
3
4
5
6
7
8
9
10

![](img/c847567204fa5bd1eb37c1263c328704_616_0.png)

图 12.14. 显示程序 12.26 的输出屏幕。

说明：不仅对象可以存入文件，数组也可以。在程序中，我们首先将数字 1 到 10 赋值给数组 a，然后使用单条语句 file.write((char*)a, sizeof(a)) 将整个数组存储到文件 arr.txt 中；a 是数组的基地址，sizeof 返回 40。随后，我们将数组 a 的所有元素置为零，以便从文件读取时能得到原始数组。数组通过 read 函数读取并显示。

/* PROG 12.27 STUDENT DATA BASE MANAGEMENT */
#include <iostream.h>
#include <fstream.h>
#include <stdlib.h>
#include <stdio.h>
#include <conio.h>

class student
{
    char sname[15];
    int c_no;
    char cls[10];

public :
    void input_data( );
    void show_data( );
    int getcn( )
    {
        return c_no;
    }
};

void student ::input_data( )
{
    cout << "Enter the student name" << endl;
    cin >> sname;
    cout << "Enter college roll no and class" << endl;
    cin >> c_no >> cls;
}

void student ::show_data( )
{
    cout << "Name := " << sname << "\n";
    cout << "CRN := " << c_no << "\n";
    cout << "Class := " << cls << endl;
}

void main( )
{
    int ch, cm;
    student st;
    fstream file;
    int found = 0;
    int noc, nor;
    long int move;
    clrscr( );
    file.open("student.txt", ios :: in | ios :: out | ios :: binary | ios :: ate);
    do
    {
    cout << "\n Welcome to student Database\n";
    cout << "\n1. Add a record\n";
    cout << "\n2. View Record \n";
    cout << "\n3. Search Record \n";
    cout << "\n4. Delete a Record \n";
    cout << "\n5. Modify a record \n";
    cout << "\n6. Count Records \n";
    cout << "\n7. Exit\n";
    cout << "\nEnter your choice (1 to 6)\n";
    cin >> ch;
    switch(ch)
    {
    case 1 : st.input_data( );
    file.write((char*)&st, sizeof(st));
    cout << "\n Record is added \n";
    file.clear( );
    break;
    case 2 : file.seekg(0, ios :: beg);
    while(file.read((char*)&st, sizeof(st)))
    st.show_data( );
    file.clear( );
    break;
    case 3 : cout << "\n Enter the college roll number \n";
    cin >> cm;
    file.seekg(0, ios :: beg);
    while(file.read((char*)&st, sizeof(st)))
    {
    if(st.getcn() == cm)
    {
    cout << "\n Record found\n";
    st.show_data( );
    found = 1;
    }
    }
    if(found == 0)
    {
    cout << "Record does not found \n";
    file.clear();
    break;
    }
    case 4: cout << "Enter the college roll number \n";
    cin >> cm;
    file.seekg(0, ios :: beg);
    while(file.read((char*)&st, sizeof(st)))
    {
    if(st.getcn() == cm)
    {
    cout << "Record found \n";
    found = 1;
    st.show_data();
    int ans;
    cout << "Are you sure to delete this record (1/0) ?\n";
    cin >> ans;
    if(ans == 1)
    {
    file.seekg(0, ios :: beg);
    fstream newfw;
    newfw.open("newstu.txt", ios :: out);
    while(file.read((char*)&st, sizeof(st)))
    {
    if(st.getcn() != cm)
    newfw.write((char*)&st, sizeof(st));
    }
    file.close();
    remove("student.txt");
    newfw.close();
    rename("newstu.txt", "student.txt");
    file.open("student.txt", ios :: in | ios :: out | ios :: binary | ios :: ate);
    cout << "Record deleted\n";
    }
    }
    }
    if(found == 0)
    {
    cout << "Record does not found\n";
    file.clear();
    break;
    }
    case 5 : cout << "Enter the second record number to modify \n";
    int recno;
    cin >> recno;
    move = (recno - 1) * sizeof(st);
    file.seekg(move, ios :: beg);
    cout << " Please enter new data \n";
    st.input_data( );
    file.write((char*)&st, sizeof(st));
    file.clear( );
    break;
    case 6 : file.seekg(0, ios :: end);
    noc = file.tellg( );
    nor = noc / sizeof(st);
    cout << "\n Number of record :- " << nor << endl;
    break;
    case 7 : cout << "\n Bye Bye\a.\n";
    exit(0);
    }
    } while(ch > 0 && ch < 7);
    getch( );
}

## 输出：

Welcome to student Database

- 1. Add a record
- 2. View Record
- 3. Search Record
- 4. Delete a Record
- 5. Modify a record
- 6. Count Records
- 7. Exit

Enter your choice (1 to 6)

1

Enter the student name

Hari

Enter college roll no and class

12 BTech

Record is added

Welcome to student Database
1. Add a record
2. View Record
3. Search Record
4. Delete a Record
5. Modify a record
6. Count Records
7. Exit
Enter your choice (1 to 6)
1
Enter the student name
Ravi
Enter college roll no and class
13 MBA
Record is added
Welcome to student Database
1. Add a record
2. View Record
3. Search Record
4. Delete a Record
5. Modify a record
6. Count Records
7. Exit
Enter your choice (1 to 6)
2
Name :- Hari CRN :- 12 Class :- B Tech
Name :- Ravi CRN :- 13 Class :- MBA
Welcome to student Database
1. Add a record
2. View Record
3. Search Record
4. Delete a Record
5. Modify a record
6. Count Records
7. Exit
Enter your choice (1 to 6)
7
Bye Bye

## 说明：要修改一条记录，我们首先需要定位到该记录的位置。位置可按以下公式计算：

Loc = (n-1)*sizeof(st);

其中 st 是 student 类的一个对象，n 是记录编号。

随后，通过 seekg 定位到文件中的 loc 处，即要修改的记录的起始位置。然后，我们输入该记录的新数据，覆盖原有记录。

文件以 ios :: ate 模式打开，该模式将文件指针移至文件末尾。若要在文件中移动到任意位置，必须使用 seekg。一旦文件指针设置到文件末尾，若要再次访问文件，需使用 clear 函数清除文件结束标志。

要搜索记录，我们向用户询问学院编号，并扫描整个文件，查找 c_rno 与用户提供的 crn 匹配的记录。由于 c_rno 是私有成员，因此我们提供一个公有成员函数 getcrn 来获取学院编号。

要删除记录，我们将所有其他记录移至临时文件 temp.txt。然后，使用内置函数 remove 删除原始文件，该函数接受一个 const char * 类型的参数，即要删除的文件名。随后，将临时文件 temp.txt 重命名为原先的 student.txt。

### 12.9 错误处理

在处理文件时可能会出现以下错误：

- 文件不存在
- 从仅以写入方式打开的文件中读取
- 路径无效
- 文件已存在等

为应对上述所有错误，我们检查文件是否成功打开，或生成了何种类型的错误。

部分错误处理函数及其说明如下：

#### 1. good 函数

语法：int good() const;

如果所有错误位均被清除，则返回非零值。请注意，good 成员函数并不只是 bad 函数的简单逆运算。

#### 2. bad 函数

语法：int bad() const;



返回非零值以指示严重的 I/O 错误。这与设置 badbit 错误状态相同。在这种情况下，请不要在流上继续执行 I/O 操作。

#### 3. fail 函数

```
SYNTAX : int fail ( ) const;
```

如果发生任何 I/O 错误（不是文件结束），则返回非零值。此条件对应于 badbit 或 failbit 错误标志被设置。如果 bad 调用返回 0，则可以假设错误条件是非致命的，并且在清除标志后可能可以继续处理。

#### 4. clear 函数

```
SYNTAX : void clear ( int nState = 0);
```

参数 nState，如果为 0，则清除所有错误位；否则，根据以下掩码（ios 枚举器）设置位，这些掩码可以使用按位 OR (|) 运算符组合。nState 参数必须具有以下值之一：

- ios: goodbit — 无错误条件（未设置任何位）。
- ios: eofbit — 已到达文件末尾。
- ios: failbit — 可能可恢复的格式化或转换错误。
- ios: badbit — 严重的 I/O 错误。

该函数设置或清除错误状态标志。可以使用 rdstate 函数读取当前错误状态。

#### 5. eof() 函数

```
SYNTAX : int eof ( ) const;
```

如果已到达文件末尾，则返回非零值。这与设置 eofbit 错误标志相同。

#### 6. rdstate 函数

```
SYNTAX : int rdstate ( ) const;
```

返回当前错误状态，由以下掩码（ios 枚举器）指定。

- ios: goodbit — 无错误条件（未设置任何位）。
- ios: eofbit — 已到达文件末尾。
- ios: failbit — 可能可恢复的格式化或转换错误。
- ios: badbit — 严重的 I/O 错误或未知状态。

如下图所示。最后 4 位未使用。返回值可以与掩码使用 AND (&) 运算符进行测试，但我们不必这样做，因为我们可以使用函数来告诉我们哪个位被设置或重置。

| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
|   |   |   |   | goodbit | badbit | failbit | eofbit |

图 12.15. 由上述掩码指定的错误状态

```
/* PROG 12.28 ERROR HANDLING WITH FILES */
#include <iostream.h>
#include <conio.h>
#include <fstream.h>
void main()
{
    clrscr();
    ofstream file("silly.txt", ios::noreplace);
    if (!file)
    {
        cout << "FILE OPENING ERROR";
        endl(cout);
    }
    cout << "THE VARIOUS FLAGS SET/ RESET ARE";
    endl(cout);
    cout << "rdstate=" << file.rdstate();
    endl(cout);
    cout << "bad=" << file.bad();
    endl(cout);
    cout << "fail=" << file.fail();
    endl(cout);
    cout << "good=" << file.good();
    endl(cout);
    cout << "eof=" << file.eof();
    endl(cout);
    getch();
}
```

## 输出：

```
FILE OPENING ERROR
THE VARIOUS FLAGS SET/ RESET ARE
rdstate=2
bad=0
fail=2
good=0
eof=0
```

## 说明：

文件 silly.txt 之前已存在。如果文件已存在且我们尝试以写入方式打开它，则 ios::noreplace 标志会引发错误。也就是说，使用此标志我们得知文件已存在，不必对其进行修改。发生了文件打开错误，因此 fail 将返回非零值。good 仅在未发生任何类型的错误时才返回 1，即所有位都已清除。bad 返回 0，因为没有 I/O 错误。未到达 EOF，因此 eof 返回 0。现在从图中检查，rdstate 将如下所示：

![](img/c847567204fa5bd1eb37c1263c328704_625_0.png)

0010 是十进制的 2，因此 rdstate 返回 2。

在程序中，如果未打开文件且我们尝试向文件写入，则函数 bad 返回 true 和 badbit，这表示文件输入/输出错误。可以再次按以下方式检查：

```
file << "WRITING TO THE FILE" << endl;
if (file)
{
    cout << "WRITING ERROR";
    endl(cout);
}
//check all flags here;
```

/* PROG 12.29 DEMO OF FAIL AND GOOD */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
    clrscr();
    ifstream file("num.txt", ios::nocreate);
    if (file.good())
    {
        cout << "File is opened successfully" << endl;
        cout << "good flag :-" << file.good() << endl;
    }
    else if (file.fail())
    {
        cout << "Error in opening file \n";
        cout << "Fail flag :-" << file.bad() << endl;
    }
}

## 输出：

文件已成功打开
good 标志 :- 1

![](img/c847567204fa5bd1eb37c1263c328704_626_0.png)

图 12.17. 显示程序 12.29 的输出屏幕。

## 说明：该程序不言自明。

### 12.10 可思考的要点

- 1. 打开文件会将程序与文件关联。该关联是通过文件流类（如 fstream、ifstream、ofstream 等）的对象建立的，这些类定义在头文件 fstream.h 中。
- 2. 使用库函数访问的文件称为高级文件，而使用系统调用访问的文件称为低级文件。系统调用是操作系统 (OS) 的特殊命令，且特定于某个操作系统。
- 3. 高级文件也称为面向流的文件，低级文件也称为面向系统的文件。
- 4. 一般来说，流分为两种类型：
  - (a) 文本流，即字节序列（文本行）。
  - (b) 二进制流，即未经处理的字节序列。
- 5. 通常，所有文件都以文本模式打开和访问。要以二进制模式打开文件，必须指定 ios::binary 模式。
- 6. 打开文件可以使用构造函数方法或 open 函数。
- 7. ios::in、ios::out、ios::ate 等各种模式是 ios 类的枚举常量。
- 8. 各种错误处理函数包括 good、bad、clear 等。

## 练习

### A. 判断正误：

- 1. read() 和 write() 方法用于字符输入和输出。
- 2. fstream 只能用于读取数据。
- 3. read 和 write 函数用于从文件读取对象或向文件写入对象。
- 4. 一个流可以同时连接到多个文件。

### B. 回答以下问题：

- 1. C++ 提供哪些不同类型的文件流？
- 2. 为什么需要 fstream 头文件？
- 3. 文件的优势是什么？
- 4. 文本文件与二进制文件有何不同？
- 5. 讨论用于文件随机访问的函数。
- 6. 打开模式有哪些？解释每种模式的用途。
- 7. 什么是命令行参数？如何在程序中使用它们？
- 8. 如何从文件读取对象或向文件写入对象？
- 9. C++ 提供哪些错误处理函数？
- 10. 什么是 eof？如何检测文件末尾？

### C. 脑力训练：

- 1. 编写一个程序，按行反向显示文本文件的内容。程序应能通过提供文件名作为命令行参数来运行。
- 2. 编写一个 C++ 类，读取现有文件并创建另一个文件，将源文件中的所有单词按逆序存储。假设连续的单词由一个或多个空白字符分隔。
- 3. 编写一个 C++ 程序，比较通过命令行提供名称的两个文件的内容。显示第一个不匹配的行及其行号。
- 4. 编写一个 C++ 程序，将源文件中的隔行内容按逆序复制到目标文件中，文件名在命令提示符处输入。
- 5. 编写一个模拟 DOS COPY 命令的程序。也就是说，它应该将文本文件（如任何 .CPP 文件）的内容复制到另一个文件。使用两个命令行参数（源文件和目标文件）调用该程序，如下所示：
  C>copy srcfile.cpp destfile.cpp
  在程序中，检查用户是否输入了正确数量的命令行参数，以及指定的文件是否可以打开。
- 6. 编写一个程序，返回命令行中输入的程序的字节大小：
  C>filesize program.exe
- 7. 在循环中，提示用户输入由名、中间名首字母、姓和员工号（类型 unsigned long）组成的姓名数据。然后，使用带插入 (<<) 运算符的格式化 I/O，将这四个数据项写入 ofstream 对象。不要忘记字符串必须以空格或其他空白字符终止。当用户表示不再输入姓名数据时，关闭 ofstream 对象，打开 ifstream 对象，读取并显示文件中的所有数据，然后终止程序。
- 8. 创建一个时间类，包含小时、分钟和秒的整数成员值。创建一个成员函数 get_time() 从用户处获取时间值，以及一个函数 put_time() 以 12:59:59 格式显示时间。在 get_time() 函数中添加错误检查以最大限度地减少用户错误。该函数应分别请求小时、分钟和秒，并检查每个值的 ios 错误状态标志和正确范围。小时应在 0 到 23 之间，分钟和秒应在 0 到 59 之间。不要将这些值作为字符串输入然后再转换；直接以整数读取它们。这意味着你无法筛选出带有多余小数点的输入。
  在 main() 中，使用循环反复通过 get_time() 从用户处获取时间值，然后用 put_time() 显示它，如下所示：
  输入小时：11
  输入分钟：59
  输入秒：59
  时间 = 11:59:59
  再来一个 (y/n)？y





## 第 13 章 模板编程

### 13.1 简介

模板是 C++ 最重要、最有用的特性之一，该特性是在几年前才添加的。模板提供了泛型类的概念。使用一个适用于所有数据类型的函数或类即为泛化。借助模板和函数，我们可以创建泛型数据类型，这一思想引出了泛型编程。在泛型编程中，泛型数据类型作为参数传递给函数和类。

- 模板提供了泛型类的概念。
- 使用一个适用于所有数据类型的函数或类即为泛化。
- 借助模板和函数，我们可以创建泛型数据类型，这一思想引出了泛型编程。
- 在泛型编程中，泛型数据类型作为参数传递给函数和类。
- 模板类似于宏，可以适用于不同类型的数据。
- 为函数创建的模板，使得该函数可适用于多种数据类型，称为函数模板。
- 例如，编写了一个名为 max 的函数模板，用于查找两个整数、两个浮点数、两个字符等的最大值。
- 同样，当为类编写模板，使得一个类可适用于多种数据类型时，称为类模板。

### 13.2 函数模板

- 当我们编写一个可适用于不同数据类型的函数定义时，即创建了函数模板。
- 函数模板不占用内存空间。
- 函数模板的实际定义是在使用特定数据类型调用函数时生成的。
- 函数模板并不会节省内存。
- 函数模板只是让我们免于为不同数据类型编写相同数量的代码。
- 创建函数模板的语法：

```
template <class name>
function definition;
```

在函数定义之前，我们编写关键字 template。在尖括号 < 和 > 中，我们编写 class 以及任何用作泛型类型的名称。该名称可以是单个字符或一个单词（类似于标识符）。名称通常大写，但也可以是小写。

下面给出一个函数模板的小示例。

```cpp
/*PROG 13.1 DISPLAYING DIFFERENT TYPES OF VARIABLES WITH THEIR TYPE USING FUNCTION TEMPLATE */
#include <iostream.h>
#include <typeinfo.h>
template <class FUNC>
void show(FUNC par)
{
cout << "Displaying" << typeid(par).name() << "Parameter" << par << endl;
}
void main( )
{
int x = 234;
float y = 34.56f;
double d = 3.444456;
char ch = 'P';
char *s = "Template";
show(x);
show(y);
show(d);
show(ch);
show(s);
}
```

输出：
Displaying int Parameter 234
Displaying float Parameter 34.56
Displaying double Parameter 3.44446
Displaying char Parameter P
Displaying char * Parameter Template

### 说明

函数模板编写如下：

```cpp
void show(FUNC par)
{
    cout << "Displaying" << typeid(par).name() << "<Parameter>" << par
         << endl;
}
```

每当你想要创建函数模板或类模板时，都必须编写一行 template<class FUNC>。名称 FUNC 是泛型数据类型名称。当使用特定数据类型进行函数调用时，它会被实际数据类型替换。语句 typeid(par).name 给出变量的实际数据类型，如前所述。在 main 中，当调用以下函数时，根据传递的参数类型，内存中会生成单独的函数定义。

```cpp
show(x);
show(y);
show(d);
show(ch);
show(s);
```

例如，对于 show(x)，由于 x 的类型为 int，将生成如下函数定义（因为函数模板 void show( )FUNC par）：

```cpp
void show(FUNC par)
{
    cout << "Displaying" << typeid(par).name() << "<Parameter>" << par
         << endl;
}
```

对于其他数据类型，也会生成相应的函数定义。也就是说，对于 5 种不同的数据类型，函数模板 show 在内存中生成了 show 的五个不同版本。因此，函数模板并不节省内存。它只是让我们免于编写适用于不同数据类型的重复代码。

```cpp
/* PROG 13.2 TO FIND MAXIMUM OF TWO NUMBER USING FUNCTION TEMPLATE */
#include <iostream.h>
#include <conio.h>
template < class FUNC >
FUNC max2(FUNC a, FUNC b)
{
 return (a>b? a :b);
}
void main( )
{
 int x=10,y=20;
 float f1=2.4, f2=4.5;
 char ch1='A', ch2='B';
 clrscr( );
 cout << "\n Max of two integers " << x << " & " << y
      << " is" << endl;
 cout << max2(x,y);
 cout << "\n Max of two floats " << f1 << " & " << f2
      << " is" << endl;
 cout << max2(f1,f2);
 cout << "\n Max of two chars " << ch1 << " & " << ch2
      << " is" << endl;
 cout << max2(ch1,ch2);
 getch( );
}
```

输出：
Max of two integers 10 & 20 is 20
Max of two floats 2.4 & 4.5 is 4.5
Max of two chars A & B is B

### 说明

在程序中，我们编写了一个函数模板，用于查找作为参数传递的不同数据类型的最大值，并从函数模板中返回它。函数模板编写如下：

```cpp
template < class FUNC >
FUNC max2(FUNC a, FUNC b)
{
 return (a>b ? a :b);
}
```

这里只使用了一种泛型数据类型，但用了三次：两次作为函数模板 max2 的参数，第三次作为函数模板 max2 的返回类型。

在 main 中，再次遇到函数调用 max2(x,y)、max2(f1,f2) 和 max2(ch1,ch2)。从函数模板定义生成了三个不同的函数，所有泛型类型的实例分别在单独的函数定义中被替换为 int、float 和 char。

如下所示：

```cpp
int max2(int a, int b)
{
    return (a>b ? a :b);
}
float max2(float a, float b)
{
    return (a>b ? a :b);
}
char max2(char a, char b)
{
    return (a>b ? a :b);
}
```

```cpp
/* PROG 13.3 SORTING ARRAY ELEMENTS USING FUNCTION TEMPLATE VER 1*/
#include <iostream.h>
#define S 5
template<class TYPE>
void sort(TYPE arr[])
{
    int i,j;
    for(i=0;i<S;i++ )
    for(j=i+1;j<S;j++ )
    if(arr[i]>arr[j])
    {
        TYPE t = arr[i];
        arr[i] = arr[j];
        arr[j] = t;
    }
    for(i=0;i<S;i++ )
    cout << arr[i] << " ";
    cout << endl;
}
```

```cpp
void main( )
{
    int arr[S]={1, 34, 56,22, 15};
    float far[S]={2.3, 1.5, 4.8, 1.3, 5.8};
    char carr[S]={'a','c','e','b','d'};
    cout << "SORTED INTEGER ARRAY" << endl;
    sort(arr);
    cout << "SORTED FLOAT ARRAY" << endl;
    sort(far);
    cout << "SORTED CHAR ARRAY" << endl;
    sort(carr);
}
```
输出：
SORTED INTEGER ARRAY
1 15 22 34 56
SORTED FLOAT ARRAY
1.3 1.5 2.3 4.8 5.8
SORTED CHAR ARRAY
a b c d e

![](img/c847567204fa5bd1eb37c1263c328704_633_0.png)

图 13.1. 显示程序 13.3 的输出屏幕

### 说明

这次我们编写了一个函数模板 sort，用于对不同数据类型的数组进行排序。排序逻辑之前已在数组中使用过，无需再次讨论。在 main 中，我们初始化了三个类型为 int、float 和 char 的数组。当调用函数 sort(arr)、sort(far) 和 sort(carr) 时，会生成三个不同版本的函数模板，泛型类型 TYPE 分别被替换为 int、float 和 char。其余部分易于理解。

```cpp
/* PROG 13.4 SORTING ARRAY ELEMENTS USING FUNCTION TEMPLATE VER 2*/
#include <iostream.h>
#include <typeinfo.h>
#define S 5
```

```cpp
template<class TYPE>
void sort(TYPE arr[])
{
    int i,j;
    for(i=0;i<S;i++)
    for(j=i+1;j<S;j++)
    if(arr[j]>arr[i])
    {
        TYPE t=arr[i];
        arr[i]=arr[j];
        arr[j]=t;
    }
}

template<class TYPE>
void input(TYPE arr[])
{
    int i;
    cout << "Enter" << S << " " << typeid(arr[0]).name() << " numbers" << endl;
    for(i=0;i<S;i++)
    cin >> arr[i];
}

template<class TYPE>
void show(TYPE arr[])
{
    int i;
    for(i=0;i<S;i++)
    cout << arr[i] << " " << ",";
    cout << endl;
}

void main()
{
    int a[5];
    input(a);
    sort(a);
    cout << "SORTED ARRAY IS" << endl;
    show(a);
    float f[5];
}
```



```
input();
sort();
cout << "SORTED ARRAY IS" << endl;
show();
}
```

## 输出：
Enter 5 int number
10 5 26 17 80
SORTED ARRAY IS
5 10 17 26 80
Enter 5 float number
56.8 4.5 2.3 90.634 0.56
SORTED ARRAY IS
0.56 2.3 4.5 56.8 90.634

![](img/c847567204fa5bd1eb37c1263c328704_635_0.png)

图 13.2. 显示程序 13.4 的输出屏幕

## 说明：在程序中我们有三个函数模板：

- 一个用于输入数组元素。
- 第二个用于显示数组元素。
- 第三个用于对数组元素进行排序。

由于我们有两种不同数据类型的数组，当对每个函数进行特定调用时，总共会生成 2 x 3 = 6 个函数定义，即：针对整型数据类型 int 的 3 个（input、show 和 sort）以及针对 float 数据类型的 3 个。其余部分易于理解。

```
/* PROG 13.5 WORKING WITH TWO GENERIC DATA TYPE AT A TIME */

#include <iostream.h>
#include <typeinfo.h>
template<class T1, class T2>
void show(T1 par1, T2 par2)
{
    cout << typeid(par1).name() << " parameter= " << par1 << endl;
    cout << typeid(par2).name() << " parameter= " << par2 << endl;
}
void main( )
{
    show(14,'B');
    show("NMIMIS",35.67);
}
```

## 输出：
int parameter=14 char parameter=B
char * parameter=NMIMIS double parameter=35.67

![](img/c847567204fa5bd1eb37c1263c328704_636_0.png)

图 13.3. 程序 13.5 的输出屏幕

## 说明：在程序中我们有一个名为 show 的函数模板，它接受两个泛型类型作为参数。请注意，在以下模板关键字中，两个泛型类型均声明为 <class T1, class T2>。可以声明更多泛型类型，用逗号分隔，但每个都必须使用 class 关键字进行声明。在函数模板 show 中，我们只需显示参数的类型和值。由于我们使用不同的参数两次调用 show，因此在内存中创建了两个不同的函数模板定义。

```
/* PROG 13.6 CHECKING EQUALITY OF DATA TYPE OF TWO VARIABLES USING FUNCTION TEMPLATE VER 1*/
#include <iostream.h>
#include <typeinfo.h>
#include <string.h>
template< class T1, class T2 >
void equal(T1 x, T2 y)
{
    const char *p1=typeid(x).name();
    const char *p2=typeid(y).name();
    if(strcmp(p1,p2) == 0)
        cout << "Data type" << p1 << " and " << p2 << " is same " << endl;
    else
        cout << "Data type " << p1 << " and " << p2 << " is not same " << endl;
}
void main( )
{
    int a = 10, b = 20;
    float c = 23.45;
    char ch = 'A';
    char *s1 = "string", *s2 = "string";
    equal(a,c);
    equal(a,ch);
    equal(ch,b);
    equal(a,b);
    equal(s1,s2);
}
```

## 输出：
Data type int and float is not same
Data type char and int is not same
Data type int and int is same
Data type char * and char * is same

![](img/c847567204fa5bd1eb37c1263c328704_637_0.png)

图 13.4. 显示程序 13.6 的输出

## 说明：在函数模板中，我们尝试检查两个泛型数据类型是否相同。当使用实际类型作为参数创建函数模板实例时，将进行此检查。对于第一次调用 equal(a, c)，将实例化函数模板并创建如下所示的函数定义。

```
void equal(T1 x, T2 y)
{
    const char *p1=typeid(x).name();
    const char *p2=typeid(y).name();
    if(strcmp(p1,p2)==0)
        cout << "Data type " << p1 << " and " << p2 << " is same " << endl;
    else
        cout << "Data type " << p1 << " and " << p2 << " is not same " << endl;
}
```

"typeid(x).name()" 将数据类型作为常量字符串返回，因此 p1 存储 "int"，p2 存储 "float"，但它们是字符串。随后，我们通过使用 strcmp() 比较两个字符串来判断它们是否相同。如果 strcmp 返回两个数据类型相同，则相同；否则不同。对 equal 的其他调用也是如此。

```
/* PROG 13.7 CHECKING EQUALITY OF DATA TYPE OF TWO VARIABLES USING FUNCTION TEMPLATE VER 2 */
#include <iostream.h>
#include <typeinfo.h>
#include <string.h>

template <class T1, class T2>
void equal(T1 x, T2 y)
{
    const char *p1=typeid(x).name();
    const char *p2=typeid(y).name();
    if(strcmp(p1,p2)==0)
        cout << "Data type " << p1 << " and " << p2 << " is same " << endl;
    else
        cout << "Data type " << p1 << " and " << p2 << " is not same " << endl;
}
void main()
{
    equal(23.45, 23.45);
    equal('A', 65);
    equal(2.0, 2.0);
    equal("str", (int*)"str");
}
```

## 输出：
Data type double and double is same
Data type char and int is not same
Data type double and float is not same
Data type char * and int * is not same

![](img/c847567204fa5bd1eb37c1263c328704_639_0.png)

图 13.5. 显示程序 13.7 的输出

## 说明：

该程序与前一个程序类似，仅 main 部分有所更改。在前一个程序中，我们声明了不同数据类型的变量，然后将其传递给函数 equal。但在这里，我们将它们作为常量传递，如下所示：

```
equal(23.45, 23.45);
equal('A', 65);
equal(2.0, 2.0);
equal("str",(int*)"str");
```

在上述第一条语句中，两个参数都被视为 double。在第二条中，一个是字符型，另一个是整型。在第三条中，第一个是 double，第二个是 float（由于 f）。在第四次调用 equal 中，第一个参数是 char* 类型，第二个是 int* 类型（显式类型转换）。将生成四个不同的函数定义。

```
/* PROG 13.8 TO CHECK EQUALITY OF THREE DATA TYPES USING FUNCTION
TEMPLATE */
#include <iostream.h>
#include <typeinfo.h>
#include <string.h>

template<class T1, class T2, class T3>
void equal(T1 x, T2 y, T3 z)
{
    const char *p1=typeid(x).name();
    const char *p2=typeid(y).name();
    const char *p3=typeid(z).name();
    bool b1,b2;
    b1 = strcmp(p1,p2);
    b2 = strcmp(p2,p3);
    if(b1&&b2)
        cout << "Data type " << p1 << ", " << p2 << " and " << p3 << " is same" << endl;
    else
        cout << "Data type " << p1 << ", " << p2 << " and " << p3 << " is not same" << endl;
}
void main( )
{
    equal(2,5,6);
    equal(2, 3.5, 'B');
}
```

## 输出：
Data type int, int and int is same
Data type int, double and char is not same

![](img/c847567204fa5bd1eb37c1263c328704_640_0.png)

图 13.6. 显示程序 13.8 的输出屏幕

## 说明：函数模板 equal 用于检查三个数据类型是否相等。在函数模板中，p1、p2 和 p3 以字符串形式包含参数的数据类型。例如，当针对函数调用 equal(2, 5, 6) 实例化函数模板时，p1、p2 和 p3 均包含 "int"。由于 p1 和 p2 相同，b1 包含值 0 或 false。同样，b2 包含值 0 或 false。在 if 语句中，我们使用 &&（逻辑与）检查两者是否都不为零（b1 和 b2 前没有 !）。如果 if 条件为真，则三个数据都相同，否则不同。

```
/* PROG 13.9 MIXING-IN BUILT-IN TYPE WITH GENERIC TYPE VER 1*/
#include <iostream.h>
#include <typeinfo.h>
template <class T>
void show(T par, char*s)
{
    cout << "++++++++++" << s << "++++++++++" << endl;
    cout << typeid(par).name() << " parameter=" << par << endl;
}

void main( )
{
    show(12,"good Morning");
    show(34.45,"Good Morning");
}
```

## 输出：
++++++++++good Morning++++++++++++
int parameter=12
++++++++++Good Morning++++++++++++
double parameter=34.45

![](img/c847567204fa5bd1eb37c1263c328704_641_0.png)

图 13.7. 显示程序 13.9 的输出

## 说明：如上所示，您可以固定函数模板的某些参数。在此函数 show 中，第一个参数可以是任何类型，但第二个参数是固定的，必须是 char* 类型。同样，您可以在函数模板中固定任意数量的参数。但请注意，固定参数不得写在模板声明中。例如，在上述情况下编写 template <class T, char*s> 是错误的。它必须写为函数参数。

```
/* PROG 13.10 MIXING BUILT-IN TYPE WITH GENERIC TYPES VER 2 */
#include <iostream.h>
#include <typeinfo.h>
template <class T>
void show(T par, char*s = "Good Morning")
{
```





```cpp
cout << "**********" << s << "**************" << endl;
cout << typeid(par).name() << " parameter= " << par << endl;
}
void main()
{
show(12);
show(35.46);
}
```

### 输出

**********Good Morning**************
int parameter= 12
**********Good Morning**************
double parameter= 35.46

![](img/c847567204fa5bd1eb37c1263c328704_642_0.png)

### 解释

该程序与前一个程序类似，但这里我们将函数模板 show 的第二个参数作为 char* 类型的默认参数。因此，你可以为函数模板设置默认参数。

```cpp
/* PROG 13.11 OVERLOADING OF FUNCTION TEMPLATE */
#include <iostream.h>
#include <typeinfo.h>
template <class T>
void show(T par)
{
cout << "Function template show \n";
cout << "par ==" << par << endl;
}
```

```cpp
void show(char *s)
{
cout << "Explicit function show\n";
cout << "\n s=" << s << endl;
}
void main()
{
show(12);
show(34.78);
show("Explicit");
}
```

### 输出

Function template show
par == 12
Function template show
par == 34.78
Explicit function show
s=Explicit

![](img/c847567204fa5bd1eb37c1263c328704_643_0.png)

### 图 13.9. 程序 13.11 的输出屏幕

### 解释

当为特定数据类型定义了与函数模板同名的显式函数时，会优先调用显式函数，而非为该特定数据类型实例化函数模板。这里我们调用的模板 show 只有一个泛型数据类型的参数。并且我们有一个接受单个 char* 类型参数的 show 函数。当执行 show("Explicit") 时，不会实例化函数模板，而是调用 show(char*) 函数。对于所有其他类型的参数，都会实例化函数模板。

### 13.3 类模板

与函数模板类似，我们可以创建类模板。区别仅在于此前我们为函数创建了模板，而现在将为类创建模板。类模板基本上用于创建容器类，即可以包含任何类型的各种对象的类。类模板的定义方法保持不变，但实例化方式会发生变化。

举个例子：

```cpp
template<class T>
class demo
{
T x, y;
public :
...........
...........
};
```

当创建类的对象时，可以实例化模板类。即：

```cpp
demo<int> d1;
```

为整型数据类型创建类模板 demo 的一个实例。同样地

```cpp
demo<float> d2;
```

将为浮点型数据类型创建类模板 demo 的一个实例。此时内存中将驻留两个不同的 demo 类，一个使用整型数据成员，另一个使用浮点型数据成员。

```cpp
/* PROG 13.12 SUM OF TWO NUMBER USING CLASS TEMPLATE */
#include <iostream.h>
#include <conio.h>
template <class PAR>
class demo
{
PAR n1,n2;
public :
demo(PAR x, PAR y)
{
n1=x;
n2 = y;
}
PAR sum()
{
    return(n1 + n2);
}
};
void main()
{
    clrscr();
    demo<int> d1(10,20);
    cout << "Sum = " << d1.sum() << endl;
    demo<float> d2(2.4,4.50);
    cout << "Sum = " << d2.sum() << endl;
    getch();
}
```

### 输出

Sum = 30
Sum = 6.9

### 解释

类模板与函数模板类似，区别在于它用于类。这里编写了一个使用泛型数据类型 PAR 的模板类 demo。请注意模板声明与函数模板的写法相同。该类模板有两个数据成员 n1 和 n2，一个构造函数以及一个求两个数据成员之和并返回的 sum 函数。

在 main 中注意如何实例化类模板。语句 demo<int>d1(10,20) 为 int 数据类型实例化了一个新的 demo 类。在类模板中，所有 PAR 的出现都被替换为关键字 int。首先写类名，然后在尖括号 < 和 > 中写数据类型，d1(10,20) 通过调用 demo 类的两参数构造函数创建对象 d1。然后我们通过调用 sum 函数求两个数据成员之和。

内存中的类将如下所示：

```cpp
class demo
{
    int n1, n2;
    public :
        demo (int x, int y)
        {
            n1 = x;
            n2 = y;
        }
        int sum()
        {
            return (n1+n2);
        }
};
```

同样地，语句 demo<float>d2(2, 4.4, 4.5f) 为 float 数据类型实例化类模板，并将为 float 数据类型创建一个新的 demo 类。

```cpp
/* PROG 13.13 DISPLAY OF DIFFERENT TYPES OF DATA USING CLASS TEMPLATE VER 1 */
#include <iostream.h>
#include <typeinfo.h>
template <class PAR>
class demo
{
    PAR n1,n2;
public :
    demo(PAR x, PAR y)
    {
        n1 = x;
        n2 = y;
        show();
    }
    void show()
    {
        cout << typeid(PAR).name() << " <Data\n";
        cout << n1 << " " << n2 << endl;
    }
};
void main()
{
    demo<int> d1(10,20);
    demo<float> d2(2.4,4.5f);
    demo<char> d3('P','T');
    demo<char *> d4("One","Two");
}
```

### 输出

int Data
10   20
floatData
2.4   4.5
charData
P T
char *Data
One   Two

![](img/c847567204fa5bd1eb37c1263c328704_647_0.png)

### 图 13.10. 程序 13.13 的输出屏幕

### 解释

这里，我们有一个类模板，它与前一个程序中创建的类模板 demo 类似，区别在于此类仅接受并显示数据成员。在 main 中，当 demo<int>d1(10,20); 执行时，将为 int 数据类型创建一个新的 demo 类，并且所有 PAR 的出现都将被替换为 int。将调用 demo 类的构造函数，n1 和 n2 将具有值 10，n2 将具有 20。从构造函数中我们调用了显示 n1 和 n2 的数据类型及其值的 show 函数。其他语句也有类似情况：

```cpp
demo<float> d2(2.4,4.50);
demo<char>d3('P','T');
demo<char *>d4("One","Two");
```

```cpp
/*PROG 13.14 DISPLAY OF DIFFERENT TYPES OF DATA USING CLASS TEMPLATE VER 2*/
#include <iostream.h>
#include <typeinfo.h>
template <class T1, class T2 >
class demo
{
T1 n1;
T2 n2;
public :
demo(T1 x, T2 y)
{
n1 = x;
n2 = y;
show();
}
void show()
{
cout << n1 << " is of type " << typeid(T1).name() << endl;
cout << n2 << " is of type " << typeid(T2).name() << endl;
}
void main()
{
demo<int,float> d1(10,20.54f);
demo<float,char> d2(2.4f,'H');
demo<char,char*> d3("M","NMMS");
demo<char*,int> d4("MPSTME",24);
}
```

### 输出

10 is of type int
20.54 is of type float
2.4 is of type float
H is of type char
M is of type char
NMMS is of type char*
MPSTME is of type char*
24 is of type int

### 解释

我们可以在类模板中拥有两个不同的泛型数据类型，类似于写作 template<class T1, class T2> 的函数模板。在 main 中，当所有 4 条语句执行时，将为 4 个不同的参数对创建 4 个不同的类。例如，当 demo<int, float>d1(10,20.54f); 执行时，将按照类模板 demo 的定义创建一个新的 demo 类，所有 T1 的出现将被替换为 int，所有 T2 的出现将被替换为 float。该类将如下所示：

```cpp
class demo
{
int n1;
float n2;
public :
demo(int x,float y)
{
n1 = x;
n2 = y;
show( );
}
void show( )
{
cout << n1 << " is of type "
<< typeid(int).name( ) << endl;
cout << n2 << " is of type "
<< typeid(float).name( ) << endl;
}
};
```

```cpp
/* PROG 13.15 CLASS TEMPLATE FOR FINDING SUM OF ARRAY ELEMENTS */
#include <iostream.h>
#include <typeinfo.h>
#define S 5

template < class TARR >
class demo
{
TARR arr[S];
public :
demo( )
{
int i;
cout << " Enter " << S << " is of type " << typeid(TARR).name( )
<< "numbers\n";
for(i = 0; i < S; i ++ )
cin >> arr[i];
}
TARR sum( )
{
int i;
TARR s = 0;
for(i = 0; i < S; i ++ )
s = s + arr[i];
return s;
}
};
```

```cpp
void main()
{
demo<int> d1;
cout << "Sum = " << d1.sum() << endl;
demo<float> d2;
cout << "Sum = " << d2.sum() << endl;
demo<long> d3;
cout << "Sum = " << d3.sum() << endl;
}
```

### 输出

Enter int numbers
2 45 67 34 23
Sum = 169
Enter float numbers
1.2 3.4 3.3 4.5 5.6
Sum = 18
Enter 5 long numbers
12345
234567
76543
34567
127865
Sum = 485815

### 解释

类模板是为声明和定义不同类型的数组并求其元素之和而创建的。当 demo<float>d2; 执行时，会实例化 demo 类模板的一个新版本，并提示用户为对象 d2 输入 5 个元素。数字存储在数组中，并通过使用对象 d2 调用 sum 函数来显示和。该类将如下所示：

```cpp
class demo
{
float ar[5];
public :
demo()
{
int i;
cout << "Enter " << S << " " << typeid(float).name()
<< "numbers\n";
for(i=0;i<5;i++)
}
}
```





```cpp
cin >> arr[i];
}
float sum( )
{
int i;
float s = 0;
for(i = 0; i < size; i++)
s += arr[i];
return s;
}
};
```

## PROG 13.16 类模板演示，成员函数在类外定义

```cpp
#include <iostream.h>
#include <conio.h>
template < class T >
class demo
{
T num1,num2;
public :
void input(T x, T y);
void show( )
{
cout << "\n num1 = " << num1 << "\n";
cout << "\n num2 = " << num2 << "\n";
}
};
template < class T >
void demo < T > :: input(T x, T y)
{
num1 = x;
num2 = y;
}
void main( )
{
demo < int > d;
clrscr( );
d.input(10,20);
d.show( );
getch( );
}
```

输出：
num1 = 10 num2 = 20

### 解释

本程序旨在展示如何在类外定义类模板的成员函数。对于类模板中声明的每个函数，其定义必须以 template < class T > 作为第一行，后跟使用泛型类型的实际函数定义，如本程序所示。

```cpp
template < class T >
void demo < T > :: input(T x, T y)
{
num1 = x;
num2 = y;
}
```

## PROG 13.17 不带模板的简单链表

```cpp
#include <iostream.h>
#include <typeinfo.h>
class Linklist
{
struct node
{
int data;
struct node *next;
}*start,*save,*temp;
public :
Linklist( )
{
start = NULL;
}
void add(int d)
{
if(start == NULL)
{
start = new node;
start->data = d;
start->next = NULL;
}
else
{
temp = new node;
temp->data = d;
temp->next = NULL;
save = start;
while(save->next != NULL)
{
save = save->next;
}
save->next = temp;
}
}
void show( )
{
while(start != NULL)
{
cout << start->data << " > ";
start = start->next;
}
}
};
void main( )
{
Linklist L;
L.add(10);
L.add(20);
L.add(30);
L.add(40);
}
```

输出：
10 > 20 > 30 > 40

### 解释

我们使用结构体 node 为链表创建节点，该结构体包含一个 int 类型的数据成员和一个名为 next 的指向下一节点的 struct node 类型指针。在结构体 node 声明之后，我们创建了三个指针 start、temp 和 save。start 指针用于跟踪链表的起始节点。temp 和 save 用于临时目的。add 函数向链表添加一个新节点。它检查 start 是否为 NULL；如果是，则为链表创建第一个节点，并让 start 指向它。如果 start 不是 NULL，则我们使用 while 循环和 save 指针移动到最后一个节点，并在该处添加一个新节点。请注意，该节点之前由 temp 指针创建并指向。要显示链表，我们使用 show 函数，它显示每个节点的数据。

## PROG 13.18 基于模板的链表

```cpp
#include <iostream.h>
#include <typeinfo.h>
template < class T >

class Linklist
{
struct node
{
T data;
struct node *next;
}*start,*save,*temp;
public :
Linklist( )
{
start = NULL;
}
void add(T d)
{
if(start == NULL)
{
start = new node;
start->data = d;
start->next = NULL;
}
else
{
temp = new node;
temp->data = d;
temp->next = NULL;
save = start;
while(save->next != NULL)
save = save->next;
save->next = temp;
}
}
void show( )
{
while(start != NULL)
{
cout << start->data << "->";
start = start->next;
}
}
};
void main( )
{
Linklist <int> L1;
L1.add(10);
L1.add(20);
L1.add(30);
cout << "\nLinked List of integer\n";
L1.show( );
Linklist <char> L1;
L1.add('A');
L1.add('B');
L1.add('C');
L1.add('E');
cout << "\n Linked List of characters \n";
L1.show( );
Linklist <char *> L2;
L2.add("Hari");
L2.add("Mohan");
L2.add("Pandey");
L2.add("Lecturer");
cout << "\n Linked List of string \n";
L2.show( );
Linklist <float> L3;
L3.add(123.456);
L3.add(34.56);
L3.add(456.67);
L3.add(4532.895);
cout << "\nLinked list of float \n";
L3.show( );
}
```

输出：
Linked list of integer
10-> 20-> 30->
Linked list of characters
A->B->C->E->
Linked list of string
Hari->Mohan->Pandey->Lecturer
Linked list of float
123.456-> 34.56-> 456.67-> 4532.895->

### 解释

该程序与前一个程序类似，区别在于我们在此创建了一个类模板，该模板将针对不同类型实例化 4 次。也就是说，L 表示整型链表，L1 表示字符型链表，L2 表示字符串链表，L3 表示浮点型链表。

## PROG 13.19 不使用结构体作为节点的基于模板的链表

```cpp
#include <iostream.h>
template <class LIST>
class Linklist
{
LIST data;
Linklist *next;
public :
Linklist(LIST num)
{
data = num;
next = NULL;
}
void add_node(Linklist *node)
{
node->next = this;
this->next = NULL;
}
Linklist *getnext( )
{
return next;
}
LIST getdata( )
{
return data;
}
};
```

```cpp
void main( )
{
Linklist <int> LL(1);
Linklist <int> *temp, *link;
link = &LL;
int j;
for(j = 2; j <= 5; j++)
{
temp = new Linklist <int> (j);
temp->add_node(link);
link = temp;
}
temp = &LL;
cout << "Linked list is \n";
for(j = 1; j <= 5; j++)
{
cout << temp->getdata() << "->";
temp = temp->getnext();
}
}
```

输出：
Linked List is
1-> 2-> 3-> 4-> 5->

### 解释

类 Linklist 包含一个 Linklist 类型的指针数据成员 next。这类类称为自引用类。该类具有一个泛型类型的数据成员 data。类模板 Linklist 的构造函数为该类创建第一个节点，并将 data 赋值为 1，将 next 赋值为 NULL。临时类类型指针 link 保存 main 中由 LL 表示的第一个节点的地址。请注意，此处链表的每个节点都是类 Linklist 的一个对象。在 j=2 的 for 循环中，语句：

```cpp
temp = new Linklist <int> (j);
```

创建一个数据值为 2 且 next=NULL 的新节点。现在需要将此节点添加到链表末尾。为此，我们调用函数 add_node 并将 link 作为参数传递，如下：

```cpp
temp->add_node(link);
```

新节点是 temp，this 指针在函数 add_node 内部表示 temp。link 表示第一个节点。因此，在函数 add_node 中，link 节点的 next 将存储由 this 指针表示的新节点的地址，而此新节点的 next 将为 NULL。函数 add_node 中的操作如下：

```cpp
node->next = this;
this->next = NULL;
```

在 for 循环中的下一条语句中，我们将新节点的地址赋给 link，以便在为 j=3 创建新节点时，它将添加到最后一个节点之后。此过程将继续用于 j=4 和 5。

要显示节点，我们将第一个对象（即 &LL）的地址取入 temp 指针。在类模板中，我们创建了两个函数，分别返回 next 指针和 data。最初显示第一个节点的数据，然后通过获取 next 指针使指针指向链表中的下一个对象。为此，我们调用函数 getnext，如下：

```cpp
temp = temp->getnext();
```

## PROG 13.20 用户定义类型作为模板参数的演示

```cpp
#include <iostream.h>
class A
{
public :
void show( )
{
cout << "Hello from A\n";
}
};
class B
{
public :
void show( )
{
cout << "Hello from B \n";
}
};
template <class T>
class demo
{
T aa;
public :
void showd( )
{
aa.show();
}
};
```

```cpp
void main( )
{
demo < A > d1;
demo < B > d2;
d1.showd( );
d2.showd( );
}
```

输出：
Hello from A
Hello from B

### 解释

在本程序中，用户定义的类型将替代基本类型作为泛型类型。我们有两个不同的类 A 和 B。两个类都有一个名为 show 的函数。类模板 demo 仅有一个 showd 函数。在 main 中，当我们写 demo < A > d1 时，泛型类型 T 被替换为 A，当我们调用 d1.showd() 时，在 showd 函数内部，将调用类 A 的 show，因为 showd 的函数定义是 A.show。当我们写 demo < B > d2 时，泛型类型 T 被替换为 B，当我们调用 d2.showd() 时，在 showd 函数内部，将调用类 B 的 show，因为 show 函数是 B.show。

## PROG 13.21 带固定参数的类模板

```cpp
#include <iostream.h>
#include <typeinfo.h>
template < class TARR, int size >
class demo
{
TARR arr[size];
public :
demo( )
{
int i;
cout << "Enter " << size << " " << typeid(TARR).name( )
<< " numbers \n";
for(i = 0; i < size; i++)
cin >> arr[i];
}
TARR sum( )
{
int i;
TARR s = 0;
for(i = 0; i < size; i++)
```





```
s += arr[i];
return s;
}
};
void main( )
{
demo<int, 3> d1;
cout << "Sum = " << d1.sum( ) << endl;
demo<float, 4> d2;
cout << "Sum = " << d2.sum( ) << endl;
demo<long, 5> d3;
cout << "Sum = " << d3.sum( ) << endl;
}
OUTPUT :
Enter 3 int numbers
2 45 67
Sum = 114
Enter 4 float numbers
1.2 3.4 3.3 4.5
Sum = 12.4
Enter 5 long numbers
12345
234567
76543
34567
127865
Sum = 485815
```

说明：在程序中，类模板包含一个类型为 int 的固定参数大小。在 main 中，当为不同数据类型实例化模板类时，第二个参数保持固定，表示数组的大小。

### 13.4 值得思考的要点

- 1. 模板是允许我们声明泛型类和函数的机制。
- 2. 使用一个适用于所有数据类型的函数或类即为泛化。借助模板和函数，我们可以创建泛型数据类型，这一思想引出了泛型编程。在泛型编程中，泛型数据类型作为参数传递给函数和类。
- 3. 模板是使用关键字 template 后跟使用关键字 class 的泛型数据类型名称来创建的，如：template<class T>。
- 4. 使用模板可以避免为不同数据类型编写重复代码。它不会节省任何内存空间。
- 5. 当用任何数据类型的变量或常量调用特定的模板函数时，函数模板会被实例化。
- 6. 函数模板和类模板都可以有默认参数。

## 练习

- A. 判断正误：
- 1. 模板用于声明泛型类和函数。
- 2. 模板常用于定义容器类。
- 3. 模板与函数重载有关联。
- 4. 模板节省内存。

- B. 回答以下问题：
- 1. 你如何理解模板？
- 2. 函数模板如何工作？
- 3. 类模板如何工作？
- 4. 模板与函数重载有什么区别？
- 5. 模板与宏有什么区别？
- 6. 为什么需要模板？
- 7. 使用模板的缺点是什么？

- C. 脑力训练：
- 1. 编写一个程序，将对象传递给模板函数并显示其成员。
- 2. 编写一个程序，使用模板和构造函数显示不同数据类型的值。
- 3. 编写一个使用函数模板的程序，查找数组中存储的最大值。
- 4. 编写一个程序，定义模板并显示 int、float 和 long 数据类型变量的绝对值。
- 5. 给出模板类 POLY 的定义，该类将通过指针实现为链表，每个节点包含一个系数、一个指数和一个指向下一个元素的指针。初始化一个不含任何节点的空 POLY 对象。同时，编写代码在列表中按待插入节点的指数将节点插入到正确的有序位置。
- 6. 编写一个模板函数，返回数组中所有元素的平均值。函数的参数应为数组名和数组的大小（类型 int）。在 main() 中，使用 int、long、double 和 char 类型的数组来测试该函数。
- 7. 创建一个名为 swap() 的函数，用于交换传递给它的两个参数的值。（你可能希望按引用传递这些参数）将该函数制作成模板，以便它可以用于所有数值数据类型（char、int、float 等）。编写一个 main() 程序，使用多种类型来测试该函数。
- 8. 创建一个名为 amax() 的函数，返回数组中最大元素的值。函数的参数应为数组的地址及其大小。将该函数制作成模板，以便它可以用于任何数值类型的数组。编写一个 main() 程序，将该函数应用于各种类型的数组。

## 第 14 章 C++ 中的异常处理

### 14.1 简介

在 C++ 中，错误可分为两类：

- 1. 编译时错误和
- 2. 运行时错误。

编译时错误是在程序编写过程中发生的语法错误。编译时错误最常见的例子包括缺少分号、缺少逗号、缺少双引号等。这类错误主要源于对语言理解不足或编写程序时未能充分专注。

还有逻辑错误，这类错误主要源于程序员对程序逻辑理解不当。逻辑错误会导致意外或不希望的输出。

异常是程序员通常不希望发生的运行时错误。它们偶然发生，可能导致程序异常终止。C++ 提供了异常处理机制，可用于捕获此类异常，并在捕获异常后使程序平稳运行。

异常的常见示例包括除以零、打开不存在的文件、内存不足、越界访问数组等。

### 14.2 异常处理基础

异常处理是处理程序在运行时生成的异常的过程。异常处理的目的是编写代码，将生成的异常传递给能够处理异常并采取适当措施的例程。任何异常处理机制都必须包含以下步骤：

- 步骤 1：编写异常类（可选）。
- 步骤 2：编写 try 块。
- 步骤 3：抛出异常。
- 步骤 4：捕获并处理抛出的异常。

### 1. try 块

要抛出的异常应在 try 块中编写。每当在 try 块中生成异常时，它就会被抛出。异常是一个对象，因此我们可以说抛出了异常对象。throw 关键字用于抛出异常。使用 throw 语句的常见做法是：

throw exception; 用于抛出异常，而简单地
throw; 用于重新抛出异常。

try 块的语法如下所示：

```
try
{
statements;
statements;
statements;
throw exception;
}
```

### 2. catch 块

由 try 块抛出的异常由 catch 块捕获。try 块至少必须有一个 catch，尽管可以有多个 catch 块来捕获不同类型的异常。catch 块必须在之前编写过一个会抛出异常的 try 块。catch 块的用法如下：

```
try
{
statements;
statements;
statements;
throw exception;
}
catch (object or argument)
{
statements for handling the exception;
}
```

catch 块捕获 try 块抛出的任何异常。如果抛出的异常与块中的参数或对象匹配，则执行 catch 块内的语句，我们说 try 块抛出的异常已被 catch 块成功捕获。在 catch 块语句成功执行后，catch 块之后的任何语句都将被执行。如果参数与抛出的异常不匹配，catch 将无法处理它，这可能导致程序异常终止。

### 14.3 异常处理机制

try、throw 和 catch 共同提供了 C++ 中的异常处理机制。异常由在 try 块中编写的 throw 关键字生成。在该 try 块内生成的任何异常都使用此 throw 关键字抛出。紧随 try 块之后编写 catch 块。一旦发生某些运行时错误，try 块就会使用 throw 抛出异常，以通知 catch 块 try 块中发生了错误。此 try 块也称为异常生成块。catch 块负责捕获 try 块抛出的异常。当 try 抛出异常时，程序控制权转移到 catch 块，如果参数如之前所述匹配，则异常被捕获。如果未抛出任何异常，则忽略 catch 块，控制权转移到 catch 块之后的下一条语句。

```
/*PROG 14.1 DEMO OF EXCEPTION HANDLING */
#include <iostream.h>
void main()
{
try
{
throw "DEMO OF EXCEPTION";
}
catch(char* E)
{
cout << "Exception caught=" << E << endl;
}
cout << "Continue after catch block" << endl;
}
```

输出：

Exception caught=DEMO OF EXCEPTION
Continue after catch block

![](img/c847567204fa5bd1eb37c1263c328704_664_0.png)

图 14.1. 程序 14.1 的输出屏幕




EXPLANATION：这是一个非常基础的程序，其唯一目的是向你演示如何抛出和捕获异常。所有要抛出的异常都必须放在 try 块中。任何抛出的异常都必须在 throw 关键字之前。throw 语句负责抛出异常。在 throw 之后，可以跟任何内置数据类型的变量、常量或任何类（内置或用户定义）或结构体的对象。任何 try 块都必须有对应的 catch 块。try 块抛出的异常由 catch 块捕获。这里，我们抛出一个 char* 类型的异常“DEMO OF EXCEPTION”。因此，在 catch ( ) 中必须有一个 char* 类型的参数，用于捕获抛出的异常对象。这里抛出的异常由 catch 块中的 char* 类型变量 E 捕获。catch 块随后执行并显示输出“Exception caught = DEMO OF EXCEPTION”。在 catch 块内的语句执行后，程序继续执行 catch 块之后的语句。如果抛出的异常未被处理，则程序可能异常终止，导致 try 之后的所有语句都不执行。

### 14.4 编程示例

```
/* PROG 14.2 DEMO OF EXCEPTION HANDLING, CATCHING DIVISION BY ZERO
EXCEPTION */
#include <iostream.h>
void main( )
{
    float x,y;
    cout << "Enter two numbers\n";
    cin >> x >> y;
    try
    {
        if(y!=0)
        cout << "Div= " << x/y << endl;
        else
        throw(y);
    }
    catch(float E)
    {
        cout << "Caught an Exception \n";
        cout << "y=" << y << endl;
    }
    cout << "Out of try catch block \n";
}
OUTPUT :
Enter two numbers
35 78
Div=0.448718
Out of try catch block
```

![](img/c847567204fa5bd1eb37c1263c328704_666_0.png)

图 14.2. 程序 14.2 的输出屏幕

EXPLANATION：这里我们在 try 块中执行两个数的除法。如果分母（即 y）不为 0，我们以正常方式进行除法。但如果 y 为 0，我们抛出一个异常，即 y 的值。该表达式由 catch 块中的参数 E 捕获，它处理异常并显示结果。

```
/*PROG 14.3 DEMO OF EXCEPTION HANDLING THROWING EXCEPTION int a-b WHERE
a>b */
#include <iostream.h>
void main ( )
{
    int x,y;
    bool m;
    cout << "Enter two numbers \n";
    cin >> x >> y;
    m = x > y ? true : false;
    try
    {
        if(m == true)
        cout << "Subtraction =" << x - y << endl;
        else
        throw("subtraction not possible");
    }
    catch(char* E)
    {
        cout << "Caught an Exception\n";
        cout << E << endl;
    }
    cout << "Out of try catch block\n";
}
OUTPUT :
Enter two numbers
70 90
Caught an Exception
subtraction not possible
Out of try catch block
```

![](img/c847567204fa5bd1eb37c1263c328704_667_0.png)

图 14.3. 程序 14.3 的输出屏幕

EXPLANATION：在程序中，我们检查 x>y，如果成立，则执行减法 x-y。如果 y>x，我们不执行减法，而是抛出异常“Subtraction not possible”。该异常由 catch 块中的变量 E 捕获。

```
/*PROG 14.4 MULTIPLE CATCH STATEMENT WITH SINGLE TRY */
#include <iostream.h>
void main( )
{
int num = 10;
for(num = 10;num <= 30;num += 10)
{
try
{
if(num == 20)
throw("GOOD");
else if(num < 20)
throw num;
else if (num > 20)
throw 2.25;
}
catch(int E)
{
cout << "Caught int Exception E=" << E << endl;
}
catch(char* E)
{
cout << "Caught string Exception E=" << E << endl;
}
catch(float E)
{
cout << "Caught float Exception E=" << E << endl;
}
}
cout << "Outside try catch block" << endl;
}
```

OUTPUT :
Caught int Exception E=10
Caught string Exception E=GOOD
Caught float Exception E=2.25
Outside try catch block

![](img/c847567204fa5bd1eb37c1263c328704_668_0.png)

图 14.4. 程序 14.4 的输出屏幕

EXPLANATION：对于单个 try，我们可以放置多个 catch 块，以防 try 块抛出不同类型的异常。为了演示如何在单个 try 中拥有多个 catch 语句，我们运行了一个从 10 到 30、步长为 10 的 for 循环。最初，'num' 的值为 10，第一个 else if 条件为真，num 由 try 块抛出。由于 num 的类型是 int，因此抛出的异常由第一个 catch 块捕获，该块有一个 int 类型的参数。该块处理异常并显示

Caught int Exception E = 10

在 for 循环的第二次迭代中，num 的值为 20，初始 if 条件为真，因此 throw("GOOD") 执行，抛出一个 char* 类型的异常。该异常由第二个 catch 块处理，该块显示

Caught string Exception E = GOOD

在 for 循环的第三次迭代中，num 的值为 30，第二个 else if 条件为真，因此 throw 2.25f 执行，抛出一个 char* 类型的异常。该异常由第三个 catch 块处理，该块显示

Caught float Exception E = 2.25

```
/*PROG 14.5 GENERATING EXCEPTION IN FUNCTION, FUNCTION IS IN TRY BLOCK */

#include <iostream.h>
void main( )
{
int x,y;
void genExp(int, int);
cout << "Enter two numbers ";
cin >> x >> y;
try
{
    genExp(x,y);
}
catch(char* E)
{
    cout << "Caught an Exception" << endl;
    cout << E << endl;
}
cout << "Out of try catch block" << endl;
}
void genExp(int x, int y)
{
    bool m;
    m = x > y ? true : false;
    if(m == true)
        cout << "Subtraction = " << x - y << endl;
    else
        throw("Subtraction not possible");
}
```

OUTPUT :
(FIRST RUN)
Enter two numbers
50 30
Subtraction= 20
Out of try catch block
(SECOND RUN)
Enter two numbers
50 30
Caught an Exception
Subtraction not possible
Out of try catch block
Press any key to continue

![](img/c847567204fa5bd1eb37c1263c328704_669_0.png)

![](img/c847567204fa5bd1eb37c1263c328704_669_1.png)

图 14.5. 程序 14.5 的输出屏幕

EXPLANATION：该程序与我们之前见过的程序类似，区别在于所有逻辑都放在了函数 genExp 中。由于函数 genExp 可能会生成异常，因此它被放在 try 块中。请注意，异常是由放在 try 块中的函数抛出的，并由 try 之后的 catch 块捕获。

```
/*PROG 14.6 CATCHING ARRAY INDEX OUT OF BOUND EXCEPTION */
#include <iostream.h>
#define S 5
void main( )
{
int arr[S]={1,2,3,4,5};
int idx;
void show_ele(int [ ],int);
cout << "Enter the array index";
cin >> idx;
try
{
show_ele(arr,idx);
}
catch(char* E)
{
cout << "Caught an Exception\n";
cout << E << endl;
}
cout << "Out of try catch block \n";
}
void show_ele(int arr[ ],int idx)
{
if(idx >= 0 && idx < S)
cout << "Element at " << idx << " is " << arr[idx] << endl;
else
throw("Array index out of bound");
}
```

OUTPUT :
(First Run)
Enter the array index
3
Element at 3 is 4
Out of try catch block
(Second Run)
Enter the array index
8
Caught an Exception
Array index out of bound
Out of try catch block

![](img/c847567204fa5bd1eb37c1263c328704_671_0.png)

EXPLANATION：函数 show_ele 显示给定索引处的数组元素。它将数组 arr 和 idx 作为参数。如果 idx 在 0 和 S 的范围内，我们显示数组元素 arr[idx]，否则抛出异常“Array index out of bound”。由于函数 show_ele 可能会抛出异常，因此它被放在 try 块中。抛出的异常由 catch 块捕获并处理。

### 14.5 带类的异常处理

到目前为止，我们一直在不使用类的情况下进行异常处理。我们也可以将异常处理与类一起使用。甚至可以将用户定义类类型的对象作为异常抛出。要在 try 块中抛出例如 demo 类类型的异常，我们可以写

```
/* PROG 14.7 EXCEPTION HANDLING WITH SINGLE CLASS */
#include <iostream.h>
class demo
{
};
void main( )
{
try
{
throw demo( );
}
catch(demo d)
{
    cout << "Caught exception of demo class \n";
}
}
OUTPUT :
Caught exception of demo class
```

EXPLANATION：该程序是一个非常简单的示例，展示如何抛出和捕获类对象。在程序中，我们声明了一个空类。在 try 块中，我们抛出一个 demo 类类型的对象。try 块捕获该对象并显示结果。

```
/* PROG 14.8 EXCEPTION HANDLING WITH TWO CLASSES */

#include <iostream.h>
class demo1
{
};
class demo2
{
};
void main( )
{
    for(int i = 1; i <= 2; i++ )
    {
        try
        {
            if(i == 1)
            throw demo1( );
            else if(i == 2)
            throw demo2( );
        }
        catch(demo1 d1)
        {
            cout << "Caught exception of demo1 class \n";
        }
        catch(demo2 d2)
        {
            cout << "Caught exception of demo2 class \n";
        }
    }
}
```

输出：
Caught exception of demo1 class
Caught exception of demo2 class

![](img/c847567204fa5bd1eb37c1263c328704_673_0.png)

图 14.7. 程序 14.8 的输出屏幕

说明：在程序中，我们声明了两个空类 demo1 和 demo2。当 i=1 时抛出 demo1 对象，当 i=2 时抛出 demo2 对象。为了捕获不同类的对象，编写了两个 catch 块。注意，两个 catch 块都必须写在 for 循环内部。

```cpp
/* PROG 14.9 EXCEPTION HANDLING WITH INHERITANCE */

#include <iostream.h>
class demo1
{
};
class demo2 : public demo1
{
};
void main( )
{
for(int i=1;i<=2;i++)
{
try
{
if(i==1)
throw demo1();
else if(i==2)
throw demo2();
}
catch(demo1 d1)
{
cout<<"Caught exception of demo1 class \n";
}
catch(demo2 d2)
{
    cout << "Caught exception of demo2 class \n";
}
}
}
```

输出：
Caught exception of demo1 class
Caught exception of demo1 class

![](img/c847567204fa5bd1eb37c1263c328704_674_0.png)

图 14.8. 程序 14.9 的输出屏幕

说明：该程序与前一个程序类似，但这里我们将 demo2 设为 demo1 的派生类。注意，demo1 的 catch 块写在前面。由于 demo1 是 demo2 的基类，抛出的 demo2 类对象将由第一个 catch 块处理。这就是输出的原因。

```cpp
/* PROG 14.10 EXCEPTION HANDLING IN CONSTRUCTOR VER 1 */
#include <iostream.h>
class demo
{
int num;
public :
demo( )
{
try
{
throw 25;
}
catch(int E)
{
cout << "Exception caught \n";
num = E;
}
}
void show()
{
cout << "num=" << num << endl;
}
};
void main()
{
demo d;
d.show();
}
```

输出：
Exception caught
num=25

![](img/c847567204fa5bd1eb37c1263c328704_675_0.png)

图 14.9. 程序 14.10 的输出屏幕

说明：虽然我们不能从构造函数返回任何值，但借助 try-catch 块可以实现。该程序简单演示了如何做到这一点。在构造函数中，我们抛出一个 int 常量 25，它被 catch 块捕获。抛出的值 25 被赋给数据成员 num。该值由 show 函数显示。

```cpp
/*PROG 14.11 EXCEPTION HANDLING IN CONSTRUCTOR VER 2 */
#include <iostream.h>
class demo
{
public :
demo()
{
try
{
throw "hello from constructor";
}
catch(char* E)
{
cout << "Exception caught" << endl;
cout << E << endl;
}
};
void main()
{
    demo d;
}
```

输出：
Exception caught
hello from constructor

![](img/c847567204fa5bd1eb37c1263c328704_676_0.png)

图 14.10. 程序 14.11 的输出屏幕

说明：这里，我们从构造函数中抛出了一个字符串对象。同一个对象被 catch 块捕获。

```cpp
/*PROG 14.12 EXCEPTION HANDLING IN CONSTRUCTOR VER 3 */
#include <iostream.h>
class demo
{
    int num;
public :
    demo(int x)
    {
        try
        {
            if(x == 0)
            throw("Zero not allowed");
            num = x;
            show ( );
        }
        catch(char* exp)
        {
            cout << "Exception caught" << endl;
            cout << exp << endl;
        }
    }

    void show( )
    {
        cout << "Num = " << num << endl;
    }

};

void main( )
{
    int n;
    cout << "Enter a number" << endl;
    cin >> n;
    demo d(n);
}
```

输出：
（第一次运行）
Enter a number
35
Num = 35
（第二次运行）
Enter a number
0
Exception caught
Zero not allowed

![](img/c847567204fa5bd1eb37c1263c328704_677_0.png)

图 14.11. 程序 14.12 的输出屏幕

说明：在给数据成员 num 赋值之前，会检查值是否等于 0。如果不等于，则将其赋给 num 并通过调用 show 函数显示。如果值为 0，则抛出异常 "Zero not allowed"。

```cpp
/*PROG 14.13 RE-THROWING AN EXCEPTION VER 1 */
#include <iostream.h>
void main( )
{
    try
    {
        try
        {
            throw 20;
        }
        catch(int)
        {
            cout << "Caught an exception inner catch\n";
            throw;
        }
    }
    catch(int x)
    {
        cout << "caught an int exception x=" << x << endl;
    }
}
```

输出：
Caught an exception inner catch
caught an int exception x=20

![](img/c847567204fa5bd1eb37c1263c328704_678_0.png)

图 14.12. 程序 14.13 的输出屏幕

说明：当抛出异常时，它被内层 catch 块捕获。接下来几行中的 throw 语句导致异常被重新抛出，异常被传递给外层 catch 块并执行。

```cpp
/*PROG 14.14 RE-THROWING AN EXCEPTION VER 2 */
#include <iostream.h>
#include <math.h>
void main( )
{
  void check(int x);
  int x;
  cout << "Enter a +ve number \n";
  cin >> x;
  try
  {
    check(x);
  }
  catch(char* s)
  {
    cout << "Exception thrown in main \n";
    cout << s << endl;
  }
  cout << "Terminating main \n";
}
void check(int x)
{
  char* str = "cannot take square root of -ve numbers \n";
  try
  {
    if(x<0)
      throw str;
    else
      cout << "square root is " << sqrt(x) << endl;
  }
  catch(char*)
  {
    cout << "Caught exception in function\n";
    cout << "Rethrowing \n";
    throw;
  }
}
```

输出：
（第一次运行）
Enter a +ve number
25
square root is 5
Terminating main
（第二次运行）
Enter a +ve number
-25
Caught exception in function
Rethrowing
Exception thrown in main
cannot take square root of -ve numbers
Terminating main

![](img/c847567204fa5bd1eb37c1263c328704_680_0.png)

图 14.13. 第一次运行的输出屏幕

![](img/c847567204fa5bd1eb37c1263c328704_680_1.png)

图 14.14. 第二次运行的输出屏幕

说明：在程序中，try 块内调用函数 check。在 check 函数内部，还有一个 try-catch 块。当向 check 函数的 try 块传递负数时，在 catch 块中抛出异常。这个抛出的异常由 check 外部的 catch 块处理。处理异常后，使用 throw 关键字重新抛出。这个重新抛出的异常由 main 中的 catch 块处理。

### 14.6 捕获所有异常

单个 catch 块可用于捕获所有不同类型的异常。在事先不知道 try 块可能抛出哪种特定类型异常的情况下，这是必要的。在这些情况下，我们可以编写如下所示的通用 catch 块：

```cpp
catch(...)
{
    Statements for handling exceptions;
}
```

请注意，catch 块的参数只有三个点。我们展示了这个通用 catch 块的使用示例。

```cpp
/*PROG 14.15 CATCHING ALL TYPES OF EXCEPTION WITH A SINGLE CATCH BLOCK
VER 1 */

#include <iostream.h>
void main( )
{
    int num = 10;
    for(num=10;num<=30;num+=10)
    {
        try
        {
            if(num == 20)
            throw("Good");
            else if(num < 20)
            throw num;
            else if(num > 20)
            throw 2.25f;
        }
        catch(...)
        {
            cout << "Caught an Exception \n";
        }
        cout << "Outside try catch block\n";
    }
}
```

输出：
Caught an Exception
Outside try catch block
Caught an Exception
Outside try catch block
Caught an Exception
Outside try catch block

![](img/c847567204fa5bd1eb37c1263c328704_682_0.png)

图 14.15. 程序 14.15 的输出屏幕

说明：由于我们有 catch (...) 块，抛出的任何类型的异常都将被它捕获。for 循环的每次迭代中，都会抛出不同类型的异常，这些异常都被 catch (...) 块捕获。

```cpp
/*PROG 14.16 CATCHING ALL TYPES OF EXCEPTION WITH A SINGLE CATCH BLOCK
VER 2 */
#include <iostream.h>
class demo1
{
};
class demo2
{
};
class demo3
{
};
void main( )
{
    int num =10;
    for(num =10;num<=30;num+=10)
    {
        try
        {
            if(num == 20)
                throw new demo1();
            else if(num <20)
                throw new demo2();
            else if(num >20)
                throw new demo3();
        }
        catch(...)
        {
            cout << "Caught an Exception" << endl;
        }
        cout << "Outside try catch block" << endl;
    }
}
```

- 输出：
- Caught an Exception
- Outside try catch block
- Caught an Exception
- Outside try catch block
- Caught an Exception
- Outside try catch block

![](img/c847567204fa5bd1eb37c1263c328704_683_0.png)

图 14.16. 程序 14.16 的输出屏幕

说明：catch (...) 块可以捕获用户定义类类型抛出的异常。在循环的 3 次迭代中，抛出了 demo1、demo2 和 demo3 类型的 3 个异常，这些异常都被 catch (...) 块捕获。

### 14.7 为函数指定异常

我们可以将要抛出的异常类型作为列表传递给 throw 来指定函数的异常。这样，我们可以限制函数只抛出列表中指定的异常，而不抛出其他任何类型的异常。编写指定要抛出异常的函数的一般语法如下：

```cpp
return type function-name(function parameters)
throw (data-types)
{
    function definition;
}
```




如果函数不想抛出异常，可以将 throw 留空，如 throw ()。

```cpp
/*PROG 14.17 SPECIFYING AN EXCEPTION */
#include <iostream.h>
void demo() throw(int, char, char*)
{
    for (int i = 0; i < 2; i++)
    {
        try
        {
            switch (i)
            {
                case 0: throw 123;
                break;
                case 1: throw 'p';
                break;
                case 2: throw "NMIMS UNIVERSITY";
                break;
            }
        }
        catch (int x)
        {
            cout << "Caught an int exception : =" << x << endl;
        }
        catch (char x)
        {
            cout << "Caught a char exception : = " << x << endl;
        }
        catch (char* x)
        {
            cout << "Caught a char* exception : =" << x << endl;
        }
    }
}
void main()
{
    demo();
}
```

```text
OUTPUT :
Caught an int exception := 123
Caught a char exception := p
Caught a char* exception := NMIMS UNIVERSITY
```

![](img/c847567204fa5bd1eb37c1263c328704_685_0.png)

图 14.17. 程序 14.17 的输出屏幕

说明：语句 void demo() throw(int, char, char*) 指定函数 demo 可能抛出 int、char 和 char* 类型的异常。使用 for 循环抛出所有指定类型的异常。所有抛出的异常都由各自的 catch 块捕获。

### 14.8 思考要点

- 1. 异常是程序运行时可能发生的错误。
- 2. 如果未处理异常，可能会异常终止程序。
- 3. 为处理异常，使用 try-catch 块。
- 4. 在编程术语中，异常被视为一个被抛出的对象。
- 5. 任何可能产生异常的程序代码或函数都放在 try 块中。异常通过关键字 throw 抛出。
- 6. 一个 try 块可能有多个 catch 块。
- 7. 在 try-catch 块嵌套的情况下，可以重新抛出异常。要重新抛出异常，只需写 throw;。
- 8. 函数可以在函数声明中指定可以抛出哪种类型的异常。
- 9. 用户定义类的对象也可以作为异常抛出。
- 10. 表达式 catch(...) 可用于捕获所有类型的异常。

## 练习

### A. 判断题：

- 1. throw 语句可用于抛出异常。
- 2. "throw" 表达式创建指向异常对象的指针。
- 3. 抛出异常总是导致程序终止。
- 4. 可能产生运行时错误的代码放在 catch 块中。
- 5. 异常在编译期间生成。
- 6. 一组 catch 块可以与单个 try 块关联。

### B. 回答以下问题：

- 1. 什么是异常？
- 2. 如何处理异常？
- 3. 描述 try、catch 和 throw 的含义。
- 4. 如何捕获多个异常？
- 5. 如何捕获所有异常？
- 6. 解释 try-catch 的方法论。
- 7. 如何限制函数仅显示特定类型的异常？
- 8. 如果抛出的异常未被捕获怎么办？

### C. 脑力训练：

- 1. 编写一个程序提示用户输入一个数字。如果数字不是偶数，则抛出异常。
- 2. 编写一个程序接受字符串。如果任何字符串不是以大写字母开头，则抛出异常。
- 3. 编写一个队列类并包含所有必要函数。每当队列为空并执行删除操作时，抛出 queue_empty 类的一个对象。同样，每当队列已满时，抛出 queue_full 类的异常。队列使用数组实现。
- 4. 编写一个程序，其中通过 new 分配内存。如果没有足够内存，则 new 返回 NULL。每当 new 返回 NULL 时，抛出异常。
- 5. 编写一个程序将五个数字输入数组。每当输入大于 100 的数字时，抛出异常。
- 6. 有时使用异常的最简单方法是创建一个新类，其中异常类是其成员。尝试使用一个使用异常处理文件错误的类。创建一个名为 dofile 的类，包含一个异常类以及读取和写入文件的成员函数。该类的构造函数可以将文件名作为参数并打开该名称的文件。你可能还需要一个成员函数将文件指针重置到文件开头。编写一个 main() 程序，提供相同的功能，但通过调用 dofile 类的成员来实现。

## 实验-1：说明函数重载特性的程序。

```cpp
/*Program : Illustrating function overloading */
#include <iostream.h>
#include <conio.h>

void main()
{
    void show(int);
    void show(float);
    void show(char);
    void show(char*);

    int x = 10;
    float y = -23.45;
    char ch = 'p';

    char * s = "overload";

    clrscr();
    show(x);
    show(y);
    show(ch);
    show(s);
    getch();
}

void show(int x)
{
    cout << "int show x=" << x << endl;
}

void show(float y)
{
    cout << "float show y=" << y << endl;
}

void show(char ch)
{
    cout << "char show ch=" << ch << endl;
}

void show(char *s)
{
    cout << "char *s show s=" << s << endl;
}
```

```text
Output :
int show x=10
float show y= 23.45
char show ch= p
char *s show s= overload
```

![](img/c847567204fa5bd1eb37c1263c328704_688_0.png)

图 15.1. 程序的输出屏幕。

说明：在程序中，函数 show 被重载了 4 次。该函数接受一个参数，但每个函数的参数各不相同，如程序所示。在 main 中，生成 4 个 int、char、float 和 char * 类型的变量，并用这些参数调用 show。每个参数都传递给 show，show 被调用 4 次。编译器根据传递给函数 show 的参数类型，调用相应版本的 show 函数，例如，在 show(x) 的情况下，将调用 int 版本的 show 函数，以此类推。

## 实验-2：说明各种运算符重载的程序。示例：二元运算符、一元运算符、new 和 delete 运算符等。

```cpp
/*Program : Function overloading max of two numbers */
#include <iostream.h>
#include <conio.h>
void main()
{
 int x, y, intmax;
 float f1, f2, fmax;
 char ch1, ch2, chmax;
 int max2(int, int);
 float max2(float, float);
 char max2(char, char);
 clrscr();
 cout << "Enter two integers \n";
 cin >> x >> y;
 cout << "Enter two floats\n";
 cin >> f1 >> f2;
 cout << "Enter two chars \n";
 cin >> ch1 >> ch2;
 intmax = max2(x, y);
 fmax = max2(f1, f2);
 chmax = max2(ch1, ch2);
 cout << "Max of two int is " << intmax << endl;
 cout << "Max of two float is " << fmax << endl;
 cout << "Max of two char is" << chmax << endl;
 getch();
}
int max2(int x, int y)
{
 return(x > y ? x : y);
}

float max2(float x, float y)
{
return(x > y ? x : y);
}

char max2(char x, char y)
{
return(x > y ? x : y);
}
```

```text
Output :
Enter two integers
123 567
Enter two floats
12.34
56.78
Enter two chars
a g
Max of two int is 567
Max of two float is 56.78
Max of two char is g
```

![](img/c847567204fa5bd1eb37c1263c328704_690_0.png)

图 15.2. 程序的输出屏幕。

说明：程序中有三个重载的 max2 函数，分别接受 int、char 和 float 类型的两个参数，并返回两个数字中的最大值。根据参数类型，调用相应版本的 max2 函数。

```cpp
/*Program : Overloading binary + with class objects as argument */
#include <iostream.h>
#include <conio.h>
class demo_sum
{
    private :
    int num;
    static int count;
    public :
    void input()
    {
    cout << "Enter the number for " << "Object" << count << "\n";
    cin >> num;
    }
    void operator +(demo_sum temp)
    {
    int x;
    x = num + temp.num;
    cout << "Sum of two is " << x << endl;
    }
    void show()
    {
    cout << "The num is " << num << endl;
    }
};
int demo_sum::count;
void main()
{
clrscr();
demo_sum d1, d2;
d1.input();
d1.show();
d2.input();
d2.show();
d1 + d2;
getch();
}
```


输出：
请输入对象1的数字
23
数字是 23
请输入对象2的数字
45
数字是 45
两数之和是 68

![](img/c847567204fa5bd1eb37c1263c328704_692_0.png)

图 15.3. 程序输出屏幕。

## 解释

函数

```cpp
void operator + (demo_sum temp)
{
    int x;
    x = num + temp.num;
    cout << "sum of two is " << x << endl;
}
```

重载二元 + 运算符，并接受 demo_sum 类类型的参数。在 main 中，语句 d1+d2; 在内部被解释为 d1.operator +(d2)，即 d1 调用该函数并将 d2 作为参数传递给这个重载的二元 + 运算符函数。在函数内部，num 属于对象 d1（调用函数的对象的成员可以在函数内部直接使用，无需通过对象名和点运算符，其他使用 this 指针的语法将在后面讨论），而 d2 被复制到 temp 对象，因此 temp.num 是 d2.num 的副本。该函数计算和并显示它。

/*程序：在同一程序中重载 + 和 - */
#include <iostream.h>
#include <conio.h>
class demo_sum_sub

```cpp
{
  private :
  int num;
  static int count1, count2;
  public :
  void input( )
  {
  cout << "Enter the number for object" << ++count1 << endl;
  cin >> num;
  }
demo_sum_sub operator +(demo_sum_sub temp)
{
  demo_sum_sub t;
  t.num = num + temp.num;
  return t;
}
demo_sum_sub operator -(demo_sum_sub temp)
{
  demo_sum_sub t;
  t.num = num - temp.num;
  return t;
}
void show( )
{
  cout << "The num for object" << ++count2 << " is " << num << endl;
  };
int demo_sum_sub :: count1;
int demo_sum_sub :: count2;
void main( )
{
  clrscr( );
  demo_sum_sub d1, d2, d3, d4;
  d1.input( );
  d2.input( );
  d3.input( );
  d1.show( );
  d2.show( );
  d3.show( );
  d4 = d1 + d2 - d3;
  d4.show();
  getch();
}
```

输出：
请输入对象1的数字
30
请输入对象2的数字
40
请输入对象3的数字
35
对象1的数字是 30
对象2的数字是 40
对象3的数字是 35
对象4的数字是 35

![](img/c847567204fa5bd1eb37c1263c328704_694_0.png)

图 15.4. 程序输出屏幕。

## 解释

该程序与前一个类似，但我们一起重载了二元 - 运算符和二元 + 运算符。由于 + 和 - 的优先级相同，它们从左到右求值。因此首先求值 d1+d2，其中 d1 调用重载的 + 运算符函数并将 d2 作为参数传递。假设返回的对象为 temp，然后求值 temp-d3，其中 temp 调用重载的二元 - 运算符函数并将 d3 作为参数传递。最终返回的对象；再次假设该对象被赋值给 d4。

/*程序：在一个程序中重载 +、-、* 和 / */

#include <iostream.h>
#include <conio.h>
#include <stdlib.h>
class demo_exp

```cpp
{
    private :
    float num;
    static int count1, count2;
    public :
    void input()
    {
    cout << "Enter the number for object" << ++count1 << endl;
    cin >> num;
    }
    demo_exp operator *(demo_exp temp)
    {
    demo_exp t;
    t.num = num * temp.num;
    return t;
    }
    demo_exp operator +(demo_exp temp)
    {
    demo_exp t;
    t.num = num + temp.num;
    return t;
    }
    demo_exp operator -(demo_exp temp)
    {
    demo_exp t;
    t.num = num - temp.num;
    return t;
    }
    demo_exp operator /(demo_exp temp)
    {
    demo_exp t;
    if(temp.num)
    t.num = num / temp.num;
    else
    {
    cout << "Division by zero is not allowed" << endl;
    exit(0);
    }
    return t;
    }
}

void show()
{
    cout << "The sum for object" << ++count2 << " is " << num << endl;
};
int demo_exp :: count1;
int demo_exp :: count2;
void main()
{
    clrscr();
    demo_exp d1, d2, d3, d4, d5;
    d1.input();
    d2.input();
    d3.input();
    d4.input();
    d1.show();
    d2.show();
    d3.show();
    d4.show();
    d5 = d1 + d2 * d3 / d1 - d4;
    d5.show();
    getch();
}
```

输出：
请输入对象1的数字
12
请输入对象2的数字
13
请输入对象3的数字
14
请输入对象4的数字
15
对象1的和是 12
对象2的和是 13
对象3的和是 14
对象4的和是 15
对象5的和是 12.166668

![](img/c847567204fa5bd1eb37c1263c328704_697_0.png)

图 15.5. 程序输出屏幕。

## 解释

我们已重载所有四个二元运算，即 +、-、* 和 /。你可以检查，所有重载运算函数的代码都相同，仅运算符符号不同。在除法运算函数中，我们检查了分母是否非零。请注意，运算符重载不会改变其继承的含义、优先级和结合性。因此，表达式 d5 = d1 + d2 / d3 / d1 - d4; 的求值过程如下（假设对象的 num 值如程序输出所示）：

由于 * 和 / 的优先级高于 + 和 -，且在同一优先级上 * 和 / 从左到右求值，因此首先求值 d2 * d3，这在内部被解释为 d2.operator * (d3)，如前所述。假设返回的对象为 temp1，其 num 值为 96（因为 8 * 12 = 96），则表达式变为 d5 = d1 + temp1 / d1 - d4。现在将求值 temp1 / d1，其中 temp1 调用函数 operator / 并将 d1 作为参数发送。假设返回的对象为 temp2，其 num 值为 19.2（因为 96 / 5 = 19.2），则表达式变为 d5 = d1 + temp2 - d4。由于 + 和 - 的优先级相同，表达式将从左到右求值，因此接下来求值 d1 + temp2，其中 d1 调用运算符函数 + 并将 temp2 作为参数发送。假设返回的对象为 temp3，其 num 值为 24.2（因为 19.2 + 5 = 24.2），则表达式变为 d5 = temp3 - d4。现在 temp3 调用运算符函数 – 并将 d4 作为参数发送。假设返回的对象为 temp4，其 num 值为 15.2（因为 24.2 - 9），则表达式变为 d5 = temp4，且 num 值将被赋给对象 d5 的 num。

/*程序：在同一程序中重载前置 ++ 和后置 ++ */
#include <iostream.h>
#include <conio.h>
class demo
{
int num;
public :
demo() {}
demo(int x)
{
    num = x;
}
demo operator++(int)
{
    demo temp;
    temp.num = num;
    num ++;
    return temp;
}
demo operator++()
{
    demo temp;
    num ++;
    temp.num = num;
    return temp;
}
void show(char *s)
{
    cout << "NUM OF OBJECT" << s << " = " << num << endl;
}
};
void main ()
{
    clrscr ();
    demo d1(30), d2, d3;
    d2 = d1++;
    d3 = ++d1;
    d1.show("d1");
    d2.show("d2");
    d3.show("d3");
    getch();
}
```

输出：
对象 d1 的 NUM = 32
对象 d2 的 NUM = 30
对象 d3 的 NUM = 32

![](img/c847567204fa5bd1eb37c1263c328704_699_0.png)

图 15.6. 程序输出屏幕。

## 解释

为了区分重载的前置 ++ 和后置 ++，一个 int 类型参数被传递给重载的后置 ++ 运算符函数。这个 int 参数除了在该运算符函数被隐式调用时帮助编译器区分前置和后置 ++ 运算符函数外，不服务于任何目的。在 main 中，当 d2 = d1++ 执行时，将调用后置 ++ 运算符函数；而在 d3 = ++d1; 的情况下，将调用前置 ++ 运算符函数。

/*程序：重载一元 - 运算符 */
#include <iostream.h>
#include <conio.h>
class demo
{
 int num;
 public :
 demo(int x)
 {
 num = x;
 }
 void operator -()
 {
 num = -num;
 }
 void show()
 {
 cout << "num = " << num << endl;
 }
};
void main()
{
 clrscr();
 demo d1(10);
 cout << "Before" << endl;
 d1.show();
 -d1;
 cout << "After" << endl;
 d1.show();
 getch();
}
输出：
之前
num = 10
之后
num = 10

![](img/c847567204fa5bd1eb37c1263c328704_700_0.png)

图 15.7. 程序输出屏幕。

## 解释

在 main 中，语句 -d1 等价于 d1.operator - ( )。对象 d1 的 num 初始值为 10。当 -d1 执行时，它会调用重载的 - 运算符函数，该函数会反转 num 的符号。这就是一元减运算符的工作方式。请注意，没有参数传递给该函数。该函数仅由对象 d1 调用。

/*程序：重载一元 + 运算符 */
#include <iostream.h>
#include <conio.h>
class demo
{
int num;
public :
demo(int x)
{
num = x;
}
void operator +()
{
num = num > 0 ? num : -num;
}
void show()



{
 cout << "\n = " << num << endl;
 }
};
void main ( )
{
 clrscr ( );
 demo d1(-100);
 cout << "\nBefore" << endl;
 d1.show ( );
 +d1;
 cout << "\n After" << endl;
 d1.show ( );
 getch ( );
}
输出：
Before
num = -100
After
num = 100

![](img/c847567204fa5bd1eb37c1263c328704_701_0.png)

## 图 15.8. 程序输出屏幕。

解释：实际上，一元 + 没有任何作用，即，编写 +x 不会影响 x 的值。但在程序中，我们重载了一元运算符，使其将数字变为正数，即充当查找数字绝对值的函数。在 main 中，+d1 等效于 d1.operator + ( )，它调用 operator + 函数并检查 num 的值。如果为正，则不更改；如果为负，则将其变为正。

- 实验-3：说明以下函数用途的程序：
- (a) 友元函数
- (b) 内联函数
- (c) 静态成员函数
- (d) 带默认参数的函数。

/*Program : Finding maximum of two data of two different class with friend function*/
#include <iostream.h>
#include <conio.h>
class second;
class first
{
 int fx;
 public :
 void input(int x)
 {
 fx = x;
 }
 friend void findmax(first,second);
};
class second
{
 int sx;
 public :
 void inputs(int x)
 {
 sx = x;
 }
 friend void findmax(first,second);
};
void findmax(first A, second B)
{
 if(A.fx>B.sx)
 cout << A.fx << " of class first is greater than " << B.sx << " of class second\n";
 else
 cout << B.sx << " of class second is greater than " << A.fx << " of class first\n";
}
void main( )
{
 first F;
 second S;
 clrscr( );
 F.input(40);
 S.inputs(70);
 findmax(F,S);
 getch( );
}
输出：
70 of class second is greater than 40 of class first

![](img/c847567204fa5bd1eb37c1263c328704_703_0.png)

## 图 15.9. 程序输出屏幕。

解释：这是友元真正发挥作用的实际示例。程序开头的语句 class second 是前置声明，因为我们在友元函数声明中使用了类 second，而此时类 second 尚未创建。请注意，友元函数在两个类中都有声明，这告诉编译器它是类 first 和类 second 的友元。它接受一个类 first 对象作为参数，第二个参数是类 second 类型的对象。函数定义在类之外给出。在 main 中，我们调用函数 findmax，并传递类 first 和类 second 的两个对象 A 和 B。

/* PROGRAM : SWAPPING OF TWO CLASS DATA USING FRIEND FUNCTION */
#include <iostream.h>
#include <conio.h>

class second; // global declaration of class
class first
{
    int fx;
public :
    void input(int x)
    {
    fx=x;
    }

    void showf( )
    {
    cout << "fx :- "<< fx<< endl;
    }

    friend void swap(first &, second &); //declaration of
    //friend function
};
class second
{
 int sx;
public :
 void inputs(int x)
 {
 sx=x;
 }
 void shows( )
 {
 cout << "sx="<<sx<<endl;
 }
 friend void swap(first &, second &); //declaration of
 //friend function
};
void swap(first &A, second &B) //definition of friend
//friend function
{
 int t;
 t=A.fx;
 A.fx=B.sx;
 B.sx=t;
}
void main( )
{
 first F;
 second S;
 clrscr( );
 F.input(20);
 S.inputs(40);
 cout << "\nBefore swapping\n";
 F.showf( );
 S.shows( );
 swap(F,S);
 cout<<"\nAFTER SWAPPING \n";
 F.showf( );
 S.shows();
 getch();
}
输出：
交换前
fx = 20
sx = 40
交换后
fx = 40
sx = 20

![](img/c847567204fa5bd1eb37c1263c328704_705_0.png)

## 图 15.10. 程序输出屏幕。

解释：在程序中，我们使用友元函数交换两个类 first 和 second 的数据成员。该函数是两个类的友元，接受第一个参数为类 first 类型、第二个参数为类 second 类型，且均按引用传递。如果不按引用传递参数，则交换将在类 first 和类 second 的局部变量上进行，因此更改不会反映回 main 中的对象 F 和 S。

/*Program : Square of a number using inline function */

#include <iostream.h>
#include <conio.h>
inline int square(int x)
{
    return x*x;
}

void main( )
{
    int num,snum;
    clrscr( );
    cout << "Enter a number \n";
    cin >> num;
    cout << "Square of " << num << " is " << square(num) << endl;
    getch();
}
输出：
Enter a number
8
Square of 8 is 64

![](img/c847567204fa5bd1eb37c1263c328704_706_0.png)

## 图 15.11. 程序输出屏幕。

解释：当函数以 square(num) 的形式被调用时，函数调用会内联展开为 num*num。其余部分易于理解。

/*Program : Maximum of two numbers using inline function */
#include <iostream.h>
#include <conio.h>
inline int max(int x,int y)
{
return x>y?x:y;
}
void main()
{
int n1,n2;
clrscr();
cout << "Enter two numbers \n";
cin >> n1 >> n2;
int m=max(n1,n2);
cout << "Max=" << m << endl;
getch();
}
输出：
Enter two numbers
12
45
Max= 45

![](img/c847567204fa5bd1eb37c1263c328704_707_0.png)

## 图 15.12. 程序输出屏幕。

解释：在函数调用 max(n1, n2) 处，函数被展开为 return x>y ? x : y，n1 和 n2 的值分别赋给 x 和 y。

/*Program : Demo of static function */
#include <iostream.h>
#include <conio.h>
class demo
{
public :
static void show()
{
cout << "Demo of static function\n";
}
};
void main()
{
clrscr();
demo :: show();
getch();
}
输出：
Demo of static function

![](img/c847567204fa5bd1eb37c1263c328704_707_1.png)

## 图 15.13. 程序输出屏幕。

解释：如前所述，静态函数是所有对象共用的一个函数，通过类名与 :: 连用来调用。在程序中，我们定义了一个静态函数 show，在 main 中使用类名 demo :: show ( ) 来调用它。

/*PROGRAM : DEMO OF STATIC FUNCTION */
#include <iostream.h>
#include <conio.h>
class demo
{
public :
    static void show( );
};
static void demo ::show( )
{
    cout<<"HELLO FROM STATIC SHOW \n";
}
void main( )
{
    demo ::show( );
    getch( );
}

输出：
错误：show 'static' 不应用于在文件作用域中定义的成员函数。

![](img/c847567204fa5bd1eb37c1263c328704_708_0.png)

## 图 15.14. Turbo C++ IDE 上的错误消息。

解释：静态成员函数必须在类内部声明和定义。它们不能在类外部定义，因此会出现此错误。

## 实验-4：创建单链表和双链表并执行插入和删除操作的程序。使用自引用类、new 和 delete 运算符。

/*PROGRAM : TO CREATE AND DISPLAY A LINKED LIST */
#include <iostream.h>
struct node
{
    int data;
    node*next;
};
class link_list
{
    private :
    node*start;
    public :
    link_list() //constructor
    {
        start=NULL; //initially the list has no node
    }
    void add_data(int i)
    {
        node* new_link=new node; //create a new node;
        new_link->data = i;
        new_link->next=start; //make new node to point to the first node
        start=new_link; //make new node as the first node in the list
    }
    void display(); //function prototype
};
//function definition display()
void link_list :: display()
{
    node*move = start;
    node*temp;
    while(move)
    {
        cout << move->data << " >> "; //display the data
        temp = move;
        move=move->next; //move to next node
    }
    delete temp; //delete the displayed node.
    cout << "\nNULL\n";
}
void main( )
{
link_list link;
cout << "The elements of the linked list :" << endl << endl;
for(int i=5;i<=10;i=i+1)
link.add_data(i);
link.display( );
}
# 输出：
链表的元素：

10->9->8->7->6->5->NULL

![](img/c847567204fa5bd1eb37c1263c328704_710_0.png)

## 图 15.15. 程序输出屏幕。

/*PROGRAM : INSERT A NODE AT THE BEGINNING OR AT THE END OF THE LINED LIST */
#include <iostream.h>
struct node
{
int data;
node*next;
};
class link_list
{
private :
node*start;
public :
link_list( ) //constructor




```cpp
{
    start = NULL;    //initially the list has no node
}
void create (int i)
{
    node* new_node = new node;    //create a new node;
    new_node->data = i;
    new_node->next = start;    //make new node to point to
                               //the first node
    start = new_node;    //make new node as the
                         //first node in the list
}

void display(int);    //function prototype
void beginning(int data)
{
    node* new_node = new node;    //create a new node
    new_node->data = data;
    new_node->next = start;    //make new node to point to
                               //the first node
    start = new_node;
}
void end(int);    //function prototype
};

//Function definition display( )
void link_list :: display(int delete_node)
{
    node* move = start;
    node* temp;
    while (move)
    {
        cout << move->data << ">";    //display the data
        temp = move;
        move = move->next;    //move to next node
        if (delete_node)
            delete (temp);
    }
    cout << "NULL";
}
//function definition end( )
void link_list :: end(int data)
{
    node* temp = start;
    while (temp->next != NULL)
        temp = temp->next;
    node* new_node = new node; //create a new node
    new_node->data = data;
    temp->next = new_node;
    new_node->next = NULL;
}

void main( )
{
    int data, choice;
    link_list link;
    for (int i = 5; i < 10; i++)
        link.create(i);
    cout << "\n\nThe list before any operation is performed \n\n";
    link.display(0);
    cout << "\n\n Enter the data field value of the node to be inserted := ";
    cin >> data;
    cout << "\n\nEnter the option(1,2) := ";
    cout << "\n 1. At the beginning";
    cout << "\n 2. At the end";
    cin >> choice;
    switch (choice)
    {
    case 1 :
        link.beginning(data);
        break;
    case 2 :
        link.end(data);
        break;
    default :
        cout << "\nInvalid choice entered\n";
    }
    cout << "\n\n The list after insertion is \n";
    link.display(1);
}
```

输出：
执行任何操作前的列表：
10->9->8->7->6->5->NULL
输入要插入的节点数据字段值 := 15
输入选项 (1, 2) :=
1. 在开头
2. 在末尾
1
插入后的列表是：
15->10->9->8->7->6->5->NULL

### 图 15.16. 程序输出屏幕。

![](img/c847567204fa5bd1eb37c1263c328704_713_0.png)

```cpp
/*PROGRAM : TO INSERT AT THE DESIRED POSITION IN A LINKED LIST */
#include <iostream.h>
#include <process.h> //for exit( ) function
struct node
{
    int data;
    node* next;
};
class link_list
{
private:
    node* start;
public:
    link_list () //constructor
    {
        start = NULL; //initially the list has no node
    }
    void create (int i)
    {
        node* new_node = new node; //create a new node
        new_node->data = i;
        new_node->next = start; //make new node to point to the first node
        start = new_node; //make new node as the first node in the list
    }
    void display(int); //function prototype
    void insert(int, int); //function prototype
}; //end of the class
//function definition display( )
void link_list :: display(int delete_node)
{
    node* move = start;
    node* temp;
    while (move)
    {
        cout << move->data << "->"; //display the data
        temp = move;
        move = move->next; //move to next node
        if (delete_node)
            delete (temp);
    }
    cout << "NULL";
}
//function definition insert( )
void link_list :: insert(int position, int data)
{
    node* move = start;
    int steps = 1;
    while (steps < position - 1)
    {
        move = move->next;
        steps++;
    }
    node* new_node = new node; //create a new node;
    new_node->data = data;
    if (position == 1) //if node is to be inserted at the first place
    {
        new_node->next = start;
        start = new_node;
    }
    else
    {
        new_node->next = move->next;
        move->next = new_node;
    }
}
void main( )
{
    int value, data, choice, position, total = 0;
    link_list link;
    cout << "Enter the elements of the list terminated by negative number :\n";
    cin >> value;
    do
    {
        link.create(value);
        total++; //increment with every node inserted;
        cin >> value;
    }
    while (value > 0);
    cout << "\nThe list before any operation is performed (LIFO) :\n";
    link.display(0);
    cout << "\nTotal node :=" << total;
    cout << "\nEnter the portion where node is to be inserted :";
    cin >> position;
    if (position < 0 || position > total + 1) //check for valid position
    {
        cout << "\nWrong position inputted\n";
        exit(1);
    }
    cout << "\n\nEnter the value of the node to be inserted := ";
    cin >> data;
    link.insert(position, data);
    cout << "\n\nThe list after insertion is \n";
    link.display(1);
}
```

输出：
输入列表元素，以负数结束：
10 20 30 40 50 60 -2
执行任何操作前的列表 (LIFO)：
60->50->40->30->20->10->NULL
总节点数 := 6
输入要插入节点的位置：3
输入要插入节点的值 := 90
插入后的列表是：
60->50->90->40->30->20->10->NULL

### 图 15.17. 程序输出屏幕。

![](img/c847567204fa5bd1eb37c1263c328704_716_0.png)

```cpp
/*PROGRAM : TO DELETE A NODE FROM A LINKED LIST*/
#include <iostream.h>
#include <process.h> //for exit() function
struct node
{
    int data;            //data field
    node* next;           //pointer to the next node
};
class link_list
{
private:
    node* start;
public:
    link_list ()         //constructor
    {
        start = NULL;      //initially the list has no node
    }
    void create(int i)
    {
        node* new_node = new node;   //create a new node
        new_node->data = i;
        new_node->next = start;     //make new node to point to the first node
        start = new_node;           //make new node as the first node in the list
    }
    void display(int);
    void remove(int);             //function prototype
}; //end of class
//function definition display( )
void link_list :: display(int delete_node)
{
    node* move = start;
    node* temp;
    while (move)
    {
        cout << move->data << "->";   //display the data
        temp = move;
        move = move->next;                 //move to next node
        if (delete_node)
            delete (temp);
    }
    cout << "NULL";
}
//function definition remove()
void link_list :: remove(int position)
{
    node* move = start;
    int steps = 1;
    while (steps < position - 1)
    {
        move = move->next;
        steps++;
    }
    if (position == 1) //if to be inserted at the first place
    {
        node* temp = start;
        start = start->next;
        delete (temp);
    }
    else
    {
        node* temp = move->next;
        move->next = move->next->next;
        delete (temp);
    }
}
void main()
{
    int value, data, choice, number, total = 0;
    link_list link;
    cout << "Enter the element of the list terminated by negative number \n";
    cin >> value;
    do
    {
        link.create(value);
        total++; //increment with every node inserted
        cin >> value;
    }
    while (value > 0);
    cout << "\nThe list before any operation is performed (LIFO) \n";
    link.display(0);
    cout << "\nTotal node :=" << total;
    cout << "\n\nEnter the number of the node to be deleted :=";
    cin >> number;
    if (number < 0 || number > total) //check for valid position
    {
        cout << "\n Wrong number inputted";
        exit(1);
    }
    total--;
    link.remove(number);
    cout << "\n\nThe list after deletion is \n";
    link.display(1);
    cout << "\n\nTotal nodes :=" << total;
}
```

输出：
输入列表元素，以负数结束：
10 20 30 40 50 60 -70
执行任何操作前的列表 (LIFO)：
60->50->40->30->20->10->NULL
总节点数 := 6
输入要删除的节点编号 := 3
删除后的列表是：
60->50->30->20->10->NULL
总节点数 := 5

### 图 15.18. 程序输出屏幕。

![](img/c847567204fa5bd1eb37c1263c328704_719_0.png)

```cpp
/*PROGRAM : TO CREATE AND TRAVERSE A DOUBLY LINKED LIST */
#include <iostream.h>
struct doubly
{
    int data;
    doubly* back;
    doubly* front;
};
class doubly_class
{
private:
    doubly* start;
public:
    doubly_class()
    {
        start = new doubly;
        start->front = NULL;
        start->back = NULL;
        start->data = -1;     //header node -can contain other information also
    }
    void create();      //function prototype
    void display();     //function prototype
};
//function definition create( )
void doubly_class :: create( )
{
    int value;
    doubly* new_node = new doubly;
    new_node->start;
    cout << "Enter the data terminated by negative number :\n";
    cin >> value;
    while (value != 0)
    {
        new_node->front = new doubly;
        new_node->front->back = new_node;
        new_node = new_node->front;
        new_node->data = value;
        new_node->front = NULL;
    }
}
```




```cpp
cin >> value;
}
}
//function definition display()
void doubly_class :: display()
{
    cout << "\n\nTraversing in the forward direction \n\n";
    doubly *move=start;
    do
    {
        move=move->front;
        cout << move->data << "<->";
    }
    while(move->front);
    cout << "\nNULL";
    cout << "\n\nTraversing in the back direction \n\n";
    do
    {
        cout << move->data << "<->";
        move=move->back;
    }
    while(move->back);
    cout << "\nNULL";
}
void main()
{
    doubly_class d_list; //creation of an object for
                         doubly_class
    d_list.create();
    d_list.display();
}
```

```
Enter the data terminated by negative number
20 30 10 40 60 50 -90
Traversing in the forward direction :
20<->30<->10<->40<->60<->50<->NULL
Traversing in the back direction :
50<->60<->40<->10<->30<->20<->NULL
```

```cpp
/*PROGRAM : TO INSERT A NODE AT FIRST PLACE IN A DOUBLY LINKED LIST */
#include <iostream.h>
struct doubly
{
    int data;
    doubly *back;
    doubly *front;
};
class doubly_class
{
    private :
        doubly *start;
    public :
        doubly_class ()
        {
            start=new doubly;
            start->front=NULL;
            start->back=NULL;
            start->data=-1;
        }
        void create ();
        void insert_first(int data)
        {
            doubly *temp = new doubly;
            temp->data=data;
            temp->front=start->front;
            start->front->back=temp;
            temp->back=start;
            start->front=temp;
        }
        void display ();
};
void doubly_class ::create()
{
    int value;
    doubly *new_node=new doubly;
    new_node=start;
    cout<<"Enter the data terminated by negative\n    number \n";
    cin>>value;
    while(value >= 0)
    {
        new_node->front=new doubly;
        new_node->front->back=new_node;
        new_node=new_node->front;
        new_node->data=value;
        new_node->front=NULL;
        cin >> value;
    }
}

void doubly_class ::display()
{
    cout << "\n\nTraversing in the forward direction :\n\n";
    doubly *move=start;
    do
    {
        move=move->front;
        cout << move->data << " <-> ";
    }
    while(move->front);
    cout << "\nNULL";
    cout << "\n\nTraversing in the back direction :\n\n";
    do
    {
        cout << move->data << " <-> ";
        move=move->back;
    }
    while(move->back);
    cout << "\nNULL";
}

void main()
{
    int value;
    doubly_class list;
    list.create();
    cout << "\nBefore any operation :";
    list.display();
    cout << "\n\nEnter the data value of the first node :";
    cin >> value;
    list.insert_first(value);
    cout << "\nAfter inserting operation ";
    list.display ();
}

```
Enter the data terminated by negative number :
10 20 30 40 50 60 70 -3
Before any operation :
Traversing in the forward direction :
10<->20<->30<->40<->50<->60<->70<->NULL
Traversing in the back direction :
70<->60<->50<->40<->30<->20<->10<->NULL
Enter the data value of the first node:99
After inserting operation :
Traversing in the forward direction :
99<->10<->20<->30<->40<->50<->60<->70<->NULL
Traversing in the back direction :
70<->60<->50<->40<->30<->20<->10<->99<->NULL
```

![](img/c847567204fa5bd1eb37c1263c328704_724_0.png)

图 15.19. 程序输出屏幕。

```cpp
/**PROGRAM :TO INSERT A NODE AT THE END OF A DOUBLY LINKED LIST */
#include <iostream.h>
struct doubly
{
    int data;
    doubly* back;
    doubly* front;
};
class doubly_class
{
    private :
    doubly* start;
    public :
    doubly_class ()
    {
        start= new doubly;
        start->front =NULL;
        start->back =NULL;
        start->data =-1;
    }
    void create ( );
    void insert_end(int);
    void display( );
};
void doubly_class ::create( )
{
    int value;
    doubly* new_node= new doubly;
    new_node = start;
    cout << "\nEnter the data terminated by negative\n number \n";
    cin >> value;
    while(value >= 0)
    {
        new_node->front= new doubly;
        new_node->front->back = new_node;
        new_node= new_node->front;
        new_node->data = value;
        new_node->front = NULL;
        cin >> value;
    }
}
void doubly_class ::insert_end(int data)
{
    doubly* temp = new doubly;
    temp->data = data;
    doubly* move = start;
    while(move->front)
        move = move->front;
    temp->front = NULL;
    temp->back = move;
    move->front = temp;
}
void doubly_class ::display()
{
    cout << "\n\nTraversing in the forward direction :\n\n";
    doubly* move = start;
    do
    {
        move = move->front;
        cout << move->data << "<->";
    }
    while(move->front);
    cout << "NULL";
    cout << "\n\nTraversing in the back direction :\n\n";
    do
    {
        cout << move->data << "<->";
        move = move->back;
    }
    while(move->back != NULL);
    cout << "NULL";
}
void main()
{
    int value;
    doubly_class list;
    list.create();
    cout << "\nBefore any operation";
    list.display();
    cout << "\nEnter the data value of the last node : -";
    cin >> value;
    list.insert_end(value);
    cout << "\nAfter insertion operation";
    list.display();
}

```
Enter the data terminated by negative number :
10 20 30 40 50 60 70 80 -3
Before any operation
Traversing in the forward direction :
10<->20<->30<->40<->50<->60<->70<->80<->NULL
Traversing in the back direction :
80<->70<->60<->50<->40<->30<->20<->10<->NULL
Enter the data value of the last node : 145
After insertion operation
Traversing in the forward direction :
10<->20<->30<->40<->50<->60<->70<->80<->145<->NULL
Traversing in the back direction :
145<->80<->70<->60<->50<->40<->30<->20<->10<->NULL
```

![](img/c847567204fa5bd1eb37c1263c328704_727_0.png)

图 15.20. 程序输出屏幕。

```cpp
/*PROGRAM : TO INSERT A NODE AT THE DESIRED POSITION IN A DOUBLY LINKED LIST */
#include <iostream.h>
#include <process.h>
struct doubly
{
 int data;
 doubly * back;
 doubly * front;
};
class doubly_class
{
 private :
 doubly * start;
 int total;
 public :
 doubly_class( )
 {
 start=new doubly;
 start->front =NULL;
 start->back =NULL;
 start->data =-1;
 }
 void create( );
 void insert( );
 void display( );
};
//function definition create( )
void doubly_class :: create( )
{
 int value;
 total =0;
 doubly *new_node=new doubly;
 new_node=start;
 cout << "\nEnter the data terminated by negative number\n";
 cin >> value;
 while(value >= 0)
 {
 new_node->front =new doubly;
 new_node->front->back = new_node;
 new_node = new_node->front;
 new_node->data = value;
 new_node->front = NULL;
 total += 1;
 cin >> value;
 }
}
//function definition insert()
void doubly_class :: insert()
{
int data,position;
cout << "\nEnter the data value of the node to be inserted ";
cin >> data;

cout << "Enter the position where node is to be inserted ";
cin >> position;
if(position < 0 || position > total + 1)
{
cout << "\nInvalid position inputted";
exit(1);
}

doubly *temp = new doubly;
temp->data = data;
if(position == 1)
{
temp->front = start->front;
temp->back = start;
if(temp->front)
start->front->back = temp;
start->front = temp;
}
else
{
int steps = 1;
doubly *move = start->front;
while(steps < position - 1)
{
move = move->front;
steps++;
}
temp->front = move->front;
temp->back = move;
if(temp->front)
move->front->back = temp;
move->front = temp;
}
total++;
}
//function definition display()
void doubly_class :: display()
{
cout << "\nTotal number of nodes : " << total;
cout << "\nTraversing in the forward direction \n\n";
doubly* move = start;
do
{
move = move->front;
cout << move->data << " <-> ";
}
while(move->front);
cout << "\nNULL";
cout << "\n\nTraversing in the back direction \n\n";
do
{
cout << move->data << " <-> ";
move = move->back;
}
while(move->back != NULL);
cout << "\nNULL";
}
void main()
{
int value;
doubly_class list;
list.create ( );
cout << "\nBefore any operation :";
list.display ( );
```





```cpp
list.insert ();
cout << "\nAfter insertion operation :";
list.display ();
}

OUTPUT :
Enter the data terminated by negative number
10 20 30 40 50 60 70 80 -8
Before any operation :
Total number of nodes : 8
Traversing in the forward direction :
10<->20<->30<->40<->50<->60<->70<->80<->NULL
Traversing in the back direction :
80<->70<->60<->50<->40<->30<->20<->10<->NULL
Enter the data value of the node to be inserted : 150
Enter the position where node is to be inserted : 4
After insertion operation :
Total number of nodes : 9
Traversing in the forward direction :
10<->20<->30<->150<->40<->50<->60<->70<->80<->NULL
Traversing in the back direction :
80<->70<->60<->50<->40<->150<->30<->20<->10<->NULL
```

![](img/c847567204fa5bd1eb37c1263c328704_731_0.png)

图 15.21. 程序的输出屏幕。

## 实验-5：说明析构函数和各种构造函数用法的程序：

- 1. 无参数的构造函数
- 2. 带参数的构造函数
- 3. 拷贝构造函数等。

```cpp
/*PROGRAM : DEMO OF CONSTRUCTOR NO ARGUMENT */

#include <iostream.h>
#include <conio.h>

class demo
{
    public :
    demo()
    {
        cout<<"Hello from constructor \n";
    }
};

void main()
{
    clrscr();
    demo d;
    getch();
}

Output :
Hello from constructor
```

![](img/c847567204fa5bd1eb37c1263c328704_732_0.png)

图 15.22. 程序的输出屏幕。

说明：类名为 demo，以下声明

```cpp
demo()
{
    cout<<" Hello from constructor \n";
}
```

Demo 是类的构造函数，因为函数名与类名相同。

```cpp
/*PROGRAM : DEMO OF PARAMETERIZED CONSTRUCTOR WITH STRING DATA */

#include <iostream.h>
#include <string.h>
#include <conio.h>

class string
{
    char str[20];
    public :
        string( );
        string( char s[ ]);
        void show( );
};

string :: string( )
{
    strcpy( str,"Hari");
    cout << "\nDefault constructor called\n";
}

string :: string(char s[ ])
{
    strcpy(str,s);
    cout << "\nOne argument constructor called\n";
}

void string :: show( )
{
    cout << "\nString is" << str << endl;
}

void main( )
{
    clrscr( );
    string s1;
    s1.show( );
    s1 = string("Vijay");
    s1.show( );
    string s2 = string("Manmohan");
    s2.show( );
    string s3("Ranjana");
    s3.show( );
    getch( );
}
```

输出：
默认构造函数已调用
字符串是 Hari
单参数构造函数已调用
字符串是 Vijay
单参数构造函数已调用
字符串是 Manmohan
单参数构造函数已调用
字符串是 Ranjana

![](img/c847567204fa5bd1eb37c1263c328704_734_0.png)

说明：在 string 的情况下，我们有两个构造函数；一个是默认构造函数，第二个是单参数构造函数。在执行语句 string s1 时，会调用默认构造函数，从而在屏幕上打印输出。
默认构造函数已调用。
并将值 "Hari" 赋给对象 s1 的 str。当语句 s1 = string ("Vijay"); 执行时，会调用单参数构造函数，从而在屏幕上打印输出。
单参数构造函数已调用，并将值 "Vijay" 赋给对象 s1 的 str。旧值 "Hari" 被删除。
同样的解释适用于语句 string s2 = string ("Manmohan"); 和 string s3("Ranjana"); 请注意，在第一部分中，对象 s1 的 str 值为 "Hari"，但在语句 s1 = string("Vijay"); 之后，

```cpp
/*PROGRAM : DEMO OF COPY CONSTRUCTOR */
#include <iostream.h>
#include <conio.h>
class demo
{
    int data;
    public :
    demo()
    {
    data = -200;
    cout << "Default constructor is called" << endl;
    }
    demo(int x)
    {
    data = x;
    }
    demo(demo & d)
    {
    data = d.data;
    cout << "Copy constructor is called" << endl;
    }
    friend demo copy(demo d)
    {
    demo temp;
    temp.data = d.data;
    return temp;
    }
    void show( )
    {
    cout << "data = " << data << endl;
    }
    };
    void main( )
    {
    clrscr( );
    demo d1(300);
    demo d2 = d1;
    demo d3 = copy(d1);
    d1.show( );
    d2.show( );
    d3.show( );
    getch( );
    }
```

### 输出：

拷贝构造函数已调用
拷贝构造函数已调用
默认构造函数已调用
拷贝构造函数已调用
data = 300
data = 300
data = 300

![](img/c847567204fa5bd1eb37c1263c328704_736_0.png)

图 15.24. 程序的输出屏幕。

说明：在程序中，我们编写了一个拷贝构造函数和一个友元函数 copy。函数 copy 按值接受一个对象作为参数，从另一个对象复制数据并返回该对象。在 main 中，当 demo d1(300); 执行时，它调用单参数构造函数并为对象 d1 设置 data = 200。当 demo d2 = d1; 执行时，调用拷贝构造函数，d2 的 data 等于 d1 的 data。现在需要理解的重要一点。当 demo d3 = copy (d1); 执行时，由于我们写了 demo d3 =，因此会调用拷贝构造函数。由于我们在函数 copy 中按值传递 d1，拷贝构造函数会被调用。在函数 copy 内部，创建了一个临时对象 (temp)，它调用默认构造函数，最后我们按值写入对象 temp，拷贝构造函数再次被调用。

如果我做一个小改动，不写 demo d3 = copy (d1); 而写成：

```cpp
demo d3;
d3 = copy(d1);
```

构造函数的调用顺序将如下：

- 1. 对于 demo d3，将调用默认构造函数。
- 2. 我们按值发送 d1，将调用拷贝构造函数。
- 3. 在函数 demo temp 中，会导致调用默认构造函数。
- 4. return temp 会导致调用拷贝构造函数。

## 实验-6：说明各种继承形式的程序：

- 1. 单继承。
- 2. 多重继承。
- 3. 多层继承。
- 4. 层次继承，等等。

```cpp
/*PROGRAM : DEMO OF SINGLE LEVEL INHERITANCE */
#include <iostream.h>
#include <conio.h>
class super
{
    int sup_a;
public :
void sup_input(int x)
{
sup_a=x;
}
void sup_show( )
{
cout<<"sup_a="<<sup_a<<endl;
}
};
class sub :public super
{
int sub_a;
public :
void sub_input(int x)
{
sup_input(x*2);
sub_a=x;
}
void sub_show( )
{
sup_show( );
cout<<"sub_a="<<sub_a<<endl;
}
};
void main( )
{
int i;
clrscr( );
sub o1;
cout<<"Enter the data member : -";
cin>>i;
o1.sub_input(i);
o1.sub_show( );
getch( );
}
```

输出：
Enter the data member : - 145
sup_a=290
sub_a=145

![](img/c847567204fa5bd1eb37c1263c328704_738_0.png)

图 15.25. 程序的输出屏幕。

说明：在 main 中，我们只调用了子类的函数。函数 sup_input 从 sub_input 中被调用，参数为 x*2。同样，sup_show 从类 sub 中被调用。因此，当从 main 以 int 类型的值 ‘i’ 调用 sub_input 时，它被收集在变量 x 中，基类函数 sup_input 被以值 2*145 (290) 调用，其中它被赋给超类的 sup_a。当控制从 sup_input 函数返回时，值 x 被赋给 sub_a。当 sup_show 被调用时，它在其函数体中首先调用 sup_show。当 sup_show 函数在显示 sup_a 的值后返回时，函数 sup_show 显示 sub_a 的值。

```cpp
/*PROGRAM : DEMO OF MULTILEVEL INHERITENCE FINDING MAXIMUM OF THREE
CLASS'S DATA */
#include <iostream.h>
#include <conio.h>
class first
{
protected :
int fa;
public :
void input_f( )
{
cout << "Enter the value for fa :=";
cin >> fa;
}
};
class second :public first
{
protected :
int sa;
public :
void input_s( )
{
input_f( );
cout << "Enter the value for sa :=";
cin >> sa;
}
};
class third : public second
{
protected :
int ta;
public :
void input_t ()
{
input_s ();
cout << "Enter the value for ta : -";
cin >> ta;
}
void show() 
{
cout << "Data of class first fa :-" << fa << endl;
cout << "Data of class second sa :-" << sa << endl;
cout << "Data of class third ta :-" << ta << endl;
}
int max() 
{
int t1,t2;
t1 = fa > sa ? fa : sa;
t2 = t1 > ta ? t1 : ta;
return t2;
}
};
void main ()
{
clrscr ();
third t;
t.input_t ();
t.show();
cout << "Max is " << t.max() << endl;
getch ();
}
```



```cpp
OUTPUT :
Enter the value for fa = 123
Enter the value for sa = 567
Enter the value for ta = 234
Data of class first fa : 123
Data of class second sa = 567
Data of class third ta : 234
Max is 567
```

![](img/c847567204fa5bd1eb37c1263c328704_740_0.png)

### 图 15.26. 程序输出屏幕。

### 说明：
在所有三个类中，数据成员均为 protected。在 main 中，当通过对象 t 调用类 third 的 input_t 时，它首先调用类 second 的 input_s 函数。input_s 函数又调用类 first 的 input_f 函数。由于 second 是类 third 的基类，first 是类 second 的基类，数据成员 fa 和 sa 可以在类 third 的成员函数中使用。虽然在类 third 中我们显示这些数据成员。类 third 的 max 函数使用三元运算符找出这三个数据成员中的最大值，并返回最大值，在 main 中显示。

```cpp
/*PROGRAM : DEMO OF MULTIPLE INHERITANCE FINDING TOTAL MARKS FROM
INTERNAL AND EXTERNAL MARKS */

#include <iostream.h>
#include <conio.h>
#include <stdlib.h>
class Internal
{
protected :
    int i_marks;
public :
    void input_im()
    {
        cout << "Enter internal marks : ";
        cin >> i_marks;
        if((i_marks < 0 || i_marks > 60))
        {
            cout << "Invalid Marks";
            exit(0);
        }
    }
    void show_im()
    {
        cout << "Internal marks : " << i_marks << endl;
    }
};
class External
{
protected :
    int e_marks;
public :
    void input_em()
    {
        cout << "Enter external marks : ";
        cin >> e_marks;
        if((e_marks < 0 || e_marks > 40))
        {
            cout << "Invalid Marks";
            exit(0);
        }
    }
    void show_em()
    {
        cout << "External marks : " << e_marks << endl;
    }
};
class Total : public Internal, public External
{
    int total_marks;
public :
    void input()
    {
        input_im();
        input_em();
    }
    void show()
    {
        show_im();
        show_em();
        total_marks = i_marks + e_marks;
        cout << "Total Marks :=" << total_marks << endl;
    }
};
void main()
{
    clrscr();
    Total tm;
    tm.input();
    tm.show();
    getch();
}
```

### OUTPUT :
```
Enter internal marks : 56
Enter external marks : 35
Internal marks : 56
External marks : 35
Total Marks := 91
```

![](img/c847567204fa5bd1eb37c1263c328704_742_0.png)

### 图 15.27. 程序输出屏幕。

### 说明：
对于学生的内部成绩，我们有一个 Internal 类；对于学生的外部成绩，我们有一个 External 类。内部成绩必须在 0 到 60 之间，外部成绩必须在 0 到 40 之间。这两个类被 total 类继承，total 类计算总成绩并显示所有三个成绩：

- (a) 内部
- (b) 外部，以及
- (c) 总成绩

请注意，此处 i_marks 和 e_marks 为 protected，因此可以在 total 类中使用。它们可以被 total 类修改。因此，理想情况下 i_marks 和 e_marks。尝试利用这一点，自己创建一个新程序。

```cpp
/*PROGRAM : DEMO OF HIERARCHICAL INHERITANCE */
#include <iostream.h>
#include <conio.h>
#include <string.h>
class University
{
protected :
    char uname[40];
public :
    University()
    {
        strcpy(uname,"NMIMS University Mumbai");
    }
};
class college1 : public University
{
    char cname[50];
public :
    college1()
    {
        strcpy(cname, "MPSTME Shirpur Campus");
    }
    void show_college1()
    {
        cout <<"College Name := "<<cname<<endl;
        cout <<"Affiliated to :="<<uname<<endl;
    }
};
class college2 : public University
{
    char cname[50];
public :
    college2()
    {
        strcpy(cname,"R C Patel");
    }
    void show_college2()
    {
        cout << "College Name := " << cname << endl;
        cout << "Affiliated to :=" << uname << endl;
    }
};
void main()
{
    clrscr();
    college1 c1;
    c1.show_college1();
    college2 c2;
    c2.show_college2();
    getch();
}
```

### OUTPUT :
```
College Name := MPSTME Shirpur Campus
Affiliated to := NMIMS University Mumbai
College Name := R C Patel
Affiliated to := NMIMS University Mumbai
```

![](img/c847567204fa5bd1eb37c1263c328704_744_0.png)

### 图 15.28. 程序输出屏幕。

### 说明：
该程序非常简单。我们有一个 university 类，它只有一个数据成员，一个名为 uname 的 40 个字符的 char 数组。该类被 college1 和 college2 两个类继承。这两个类显示它们的名称以及它们所属的大学。

### 实验-7：编写一个说明虚函数使用的程序。

```cpp
/*PROGRAM : DEMO OF VIRTUAL FUNCTION */
#include <iostream.h>
#include <conio.h>
class first
{
public :
    virtual void show( )
    {
        cout <<"Hello from show of first class"<< endl;
    }
    virtual void display( )
    {
        cout <<"Hello from display of first class"<< endl;
    }
    void fun( )
    {
        cout <<"Hello from fun of first"<< endl;
    }
};
class second : public first
{
public :
    virtual void show( )
    {
        cout <<"Hello from show of second class"<< endl;
    }
    virtual void fun( )
    {
        cout <<"Hello from fun of second class"<< endl;
    }
};
void main( )
{
    clrscr( );
    first *ptr;
    first f;
    second s;
    ptr = &f;
    ptr->show( );
    ptr->display();
    ptr->fun();
    ptr = &s;
    ptr->show();
    ptr->display();
    ptr->fun();
    getch();
}
```

### OUTPUT :
```
Hello from show of first class
Hello from display of first class
Hello from fun of first
Hello from show of second class
Hello from display of first class
Hello from fun of first
```

![](img/c847567204fa5bd1eb37c1263c328704_746_0.png)

### 图 15.29. 程序输出屏幕。

### 说明：
在以下语句中，很明显将调用类 first 的所有函数：

```
ptr = &f;
ptr->show();
ptr->display();
ptr->fun();
```

在派生类 second 中重写时再次将函数声明为 virtual，使得如果该类被继承，该函数对下一个类也是虚函数。show 在 first 类中是虚函数，并在 second 类中被重写，因此将调用 second 类的 show。fun 在 first 类中不是虚函数，因此将调用 first 类的 fun。display 函数仅存在于 first 类中，因此显然会被调用。所以输出如下。

### 实验-8：编写一个说明虚基类使用的程序。

```cpp
/* PROGRAM : GENERATING STUDENT REPORT, ELEMENTARY PROGRAM DEVELOPED BY STUDENTS */
#include <iostream.h>
#include <conio.h>
#include <stdlib.h>
class student
{
    char sname[20];
    int rollno;
public :
    void input_st()
    {
        cout << "Enter student name" << endl;
        cin.getline(sname,20);
        cout << "Enter the roll number" << endl;
        cin >> rollno;
    }
    void show_st()
    {
        cout << "\tName := " << sname << endl;
        cout << "\tRoll number := " << rollno << endl;
    }
};
class Subject : public student
{
    char subject[25];
public :
    void input_sub()
    {
        input_st();
        cin.ignore();
        cout << "Enter the subject name" << endl;
        cin.getline(subject,25);
    }
    void show_sub()
    {
        show_st();
        cout << "\tSubject = " << subject << endl;
    }
};
class Internal : virtual public Subject
{
    char subject[25];
protected :
    int i_marks;
public :
    void input_im( )
    {
        cout << "Enter internal marks (0 to 20)" << endl;
        cin >> i_marks;
        if((i_marks < 0 || i_marks > 20))
        {
            cout << "Invalid Marks" << endl;
            exit(0);
        }
    }
    void show_im( )
    {
        cout << "Internal marks = " << i_marks << endl;
    }
};
class External : virtual public Subject
{
    protected :
    int e_marks;
    public :
    void input_em( )
    {
        cout << "Enter External marks (0 to 80)" << endl;
        cin >> e_marks;
        if((e_marks < 0 || e_marks > 80))
        {
            cout << "Invalid Marks" << endl;
            exit(0);
        }
    }
    void show_em( )
    {
        cout << "External Marks = " << e_marks << endl;
    }
};
class Total : public Internal, public External
{
    int total_marks;
public :
    void input( )
    {
        input_sub( );
        input_im( );
        input_em( );
    }
    void show( )
    {
        show_sub( );
        show_im( );
        show_em( );
        total_marks = i_marks + e_marks;
        cout << "\nTotal Marks=" << total_marks << endl;
    }
};
void main( )
{
    clrscr( );
    Total tm;
    tm.input( );
    cout << "\n++++++++++++ Student Report++++++++++\n" << endl;
    tm.show( );
    getch( );
}
```

### OUTPUT :
```
Enter student name
Hari Pandey
Enter the roll number
1001
Enter the subject name
OOP In C++
Enter internal marks (0 to 20)
18
Enter External marks (0 to 80)
75
++++++++++++ Student Report++++++++++
```



```
Name := Hari Pandey
Roll number := 1001
Subject= OOP In C++
Internal marks= 18
External Marks= 75
Total Marks= 93
```

```
Enter student name
Hari Pandey
Enter the roll number
1001
Enter the subject name
OOP In C++
Enter Internal marks (0 to 20)
18
Enter External marks (0 to 80)
75

++++++++++Student Report++++++++++
Name = Hari Pandey
Roll number :=1001
Subject=OOP In C++
Internal marks=18
External Marks=75
Total Marks=93
```

图 15.30. 程序的输出屏幕。

### 解释：首先向您展示程序中类之间的关系。

![](img/c847567204fa5bd1eb37c1263c328704_750_0.png)

学生类有两个私有数据成员 sname 和 rollno，以及两个公共成员函数：input_st 和 show_st。该学生类被类 subject 继承，类 subject 只有一个数据成员 subject 和两个函数 input_sub 和 show_sub。用于输入和显示学生姓名和学号的函数在此类的函数中被调用。类 subject 被类 Internal 和 External 继承，我们之前见过这两个类。请注意，两个类都以虚拟公共模式继承类 Subject，因此类 Subject 的数据成员只有一份副本可在类 Total 中使用，不会产生歧义。请逐步跟踪程序。它非常容易理解。

## 实验-9：编写一个程序，使用以下排序方法将元素按升序排序。使用函数模板：

- (a) 冒泡排序
- (b) 选择排序
- (c) 快速排序。

```
#include <iostream.h>
#include <typeinfo.h>
#define S 5

template<class TYPE>
void sort(TYPE arr [])
{
    int i,j;
    for(i=0;i<S;i++)
    for(j=i+1;j<S;j++)
    if(arr[i] > arr[j])
    {
    TYPE t=arr[i];
    arr[i]=arr[j];
    arr[j]=t;
    }
    }

template<class TYPE>
void input(TYPE arr [])
{
    int i;
    cout << "Enter" << S << " "
<< typeid(arr[0]).name() << "number" << endl;
    for(i=0;i<S;i++)
    cin >> arr[i];
}
```

```
template<class TYPE>
void show(TYPE arr [])
{
    int i;
    for(i=0;i<5;i++)
        cout<<arr[i]<<" ";
    cout<<endl;
}
void main()
{
    int a1[5];
    input(a1);
    sort(a1);
    cout<<"SORTED ARRAY IS"<<endl;
    show(a1);
    float f[5];
    input(f);
    sort(f);
    cout<<"SORTED ARRAY IS"<<endl;
    show(f);
}
OUTPUT :
Enter5 intnumber
10 5 26 17 80
SORTED ARRAY IS
5 10 17 26 80
Enter5 floatnumber
56.8 4.5 2.3 90.6 34.56
SORTED ARRAY IS
2.3 4.5 34.56 56.8 90.6
```

![](img/c847567204fa5bd1eb37c1263c328704_752_0.png)

图 15.31. 显示程序的输出屏幕。

### 解释：在程序中我们有三个函数模板：

- 1. 用于输入数组元素。
- 2. 用于显示数组元素。
- 3. 用于排序数组元素。

由于我们有两种不同数据类型的数组，当对每个函数进行特定调用时，总共会生成 2 x 3 = 6 个函数定义，即针对 int 整型数据类型的 3 个（input、show 和 sort）以及针对 float 数据类型的 3 个。其余部分非常容易理解。

```
#include <iostream.h>
#define size 20
class array
{
    private :
        int i;
        float a[size];
    public :
        void enter(int);
        void display(int);
        void selection_sort(int);
};
//definition of the function enter( )
void array :: enter(int n)
{
    for(i=0;i<n;i++ )
        cin >> a[i];
}
//definition of the function display( )
void array :: display(int n)
{
    for(i=0;i<n;i++ )
        cout << a[i] << " ";
}
//definition of the function selection_sort( )
void array :: selection_sort(int n)
{
    float temp;   //temp is used here for swapping
    int min_index; //min_index denotes the position of the
                   //least element during a pass
    //Now Applying Sorting
    for(int pass =0;pass < n-1;pass ++ )
    {
        min_index = pass;
        for(j=pass + 1; j<n; j++ )
        {
            if(a[j] < a[min_index])
            min_index = j;
        }//innermost for loop
        if(pass != min_index)
        {
            temp = a[pass];
            a[pass] = a[min_index];
            a[min_index] = temp;
        }
    }//outermost for loop
}
void main( )
{
    array obj;
    int n;
    cout << "Enter no of elements <= 20" << endl;
    cin >> n;
    cout << "\nEnter " << n << " elements\n";
    obj.enter(n);
    //echo the data
    cout << "\nGiven array is \n";
    obj.display(n);
    obj.selection_sort(n);
    cout << "\nAfter applying selection sort array is \n";
    obj.display(n);
}
```

输出：
Enter no of elements <= 20
6
Enter 6 elements
10 17 23 5 3 89
Given array is
10 17 23 5 3 89
After applying selection sort array is :
3 5 10 17 23 89

![](img/c847567204fa5bd1eb37c1263c328704_755_0.png)

图 15.32. 程序的输出屏幕。

```
#include <iostream.h>
#define size 20
class array
{
private :
    float a[size];
    int i,low,high,pivot_value, temp;
public :
    void enter(float*,int);
    void display(float*,int);
    void quick_sort(float*,int beg,int end);
};
//definition of the function enter( )
void array :: enter(float a[ ], int n)
{
    for(i=0;i<n;i++ )
    cin >> a[i];
}
//definition of the display( )
void array :: display(float a[ ], int n)
{
    for(i=0;i<n;i++ )
    cout << a[i] << " " ;
}
```

```
//definition of the function quick_sort()
void array :: quick_sort(float arr[], int beg, int end)
{
    low=beg;
    high=end;
    pivot_value=arr[(beg+end)/2];
    do
    {
        while(arr[low] < pivot_value)
        low++;
        while(arr[high] > pivot_value)
        high--;
        if(low <= high)
        {
            temp=arr[low];
            arr[low++]=arr[high];
            arr[high--]=temp;
        }
    }while(low <= high);
    if(beg < high)
    quick_sort(arr,beg,high); //recursive call to
    //the function
    if(low < end)
    quick_sort(arr,low,end); //recursive call to
    //the function
}
void main()
{
    array obj;
    float a[size];
    int n;
    cout << "Enter no of elements <= " << size << endl;
    cin >> n;
    cout << "\nEnter " << n << " elements\n";
    obj.enter(a,n);
    //echo the data
    cout << "\nGiven array is \n";
    obj.display(a,n);
    obj.quick_sort(a,0,n-1); //function call
    //quick_sort
    cout << "\nSorted array is \n";
    obj.display(a,n);
}
```

输出：
Enter no of elements<= 20
6
Enter 6 elements
60 10 30 20 45 25
Given array is
60 10 30 20 45 25
Sorted array is :
10 20 25 30 45 60

![](img/c847567204fa5bd1eb37c1263c328704_757_0.png)

图 15.33. 程序的输出屏幕。

## 实验-10：编写程序演示文件处理操作：

- (a) 复制文本文件
- (b) 显示文件内容，等等。

```
#include <iostream.h>
#include <fstream.h>
void main ()
{
fstream rw;
rw.open("demo2.txt",ios :: out);
char mcomp[20],model[10];
float price;
cout << "\nEnter the mobile model" << endl;
cin.getline(model, 10);
cout << "\nEnter the mobile company" << endl;
cin.getline(mcomp, 20);
```

```
cout << "Enter the mobile price" << endl;
cin >> price;
rw << model << endl << mcomp << endl << price << endl;
rw.close ();
rw.open("demo2.txt", ios :: in);
rw.getline(model,10);
rw.getline(mcomp,20);
rw >> price;
cout << "Mobile details read from file" << endl;
cout << "Model :=" << model << endl;
cout << "Company :=" << mcomp << endl;
cout << "Price :=" << price << endl;
rw.close ();
}
```

输出：
Enter the mobile model
z550i
Enter the mobile company
Sony
Enter the mobile price
8000
Mobile details read from file
Model :=z550i
Company :=Sony
Price :=8000

![](img/c847567204fa5bd1eb37c1263c328704_758_0.png)

图 15.34. 程序的输出屏幕。

### 解释：程序很简单。我们从键盘输入手机详细信息，写入文件并关闭文件。我们以读取模式打开文件，从文件中读取手机详细信息并在屏幕上显示。

```
#include <iostream.h>
#include <fstream.h>
#include <conio.h>

void main( )
{
    fstream source, dest;
    char sfile[15], dfile[15];
    char ch;
    clrscr( );
    cout << "Enter the source file name" << endl;
    cin >> sfile;
    source.open(sfile, ios :: in);
    cout << "Enter the destination file name" << endl;
    cin >> dfile;
    dest.open(dfile, ios :: out);
    while(source.eof( ) == 0)
    {
        source.get(ch);
        dest.put(ch);
    }
    source.close( );
    dest.close( );
}
```

输出：

Enter the source file name
Hari.txt
Enter the destination file name
Pandey.txt



![](img/c847567204fa5bd1eb37c1263c328704_760_0.png)

## 图 15.35. 程序输出屏幕。

解释：我们从用户处输入源文件名和目标文件名。假设源文件存在，因此程序中未添加任何错误检查代码。然后以读取模式打开源文件，以写入模式打开目标文件。我们一次从源文件读取一个字符，并将其写入目标文件。此过程持续到源文件结束。最后关闭两个文件。

- 1. & 具有多种不同的含义。当它位于变量名之前且未紧随类型名称之后时，表示“以下变量的地址”。例如，& Str 表示“变量 Str 的地址”。当 & 位于类型名称之后且位于变量名之前时，表示被声明的变量是一个引用——即预先存在变量的另一个名称。在本书中，引用仅用于参数列表，其中它们表示被定义的变量是调用者变量的新名称，而不是新的局部变量。
- 2. % 是“取模”运算符，返回其左操作数除以右操作数后的余数。
- 3. :: 是作用域解析运算符，用于告诉编译器变量的作用域。我们可以将其加在全局变量名前，以防止编译器将其与标准库中同名变量混淆。它还用于在命名空间或类名与变量名或函数名之间时，指定变量或函数的命名空间或类。
- 4. < 是“小于”运算符，如果其左侧表达式的值低于右侧表达式的值，则返回 true；否则返回 false。另请参见索引中的 operator <。
- 5. << 是“流输出”运算符，用于将数据写入 ostream。另请参见索引中的 operator <<。
- 6. <= 是“小于或等于”运算符，如果其左侧表达式的值等于或低于右侧表达式的值，则返回 true；否则返回 false。另请参见索引中的 operator <=。
- 7. = 是赋值运算符，将其右侧的值赋给其左侧的变量。另请参见索引中的 operator =。
- 8. == 是“等于”运算符，如果其左侧表达式的值与右侧表达式的值相同，则返回 true；否则返回 false。另请参见索引中的 operator ==。
- 9. > 是“大于”运算符，如果其左侧表达式的值大于右侧表达式的值，则返回 true；否则返回 false。另请参见索引中的 operator >。
- 10. >= 是“大于或等于”运算符，如果其左侧表达式的值等于或大于右侧表达式的值，则返回 true；否则返回 false。另请参见索引中的 operator >=。
- 11. >> 是“流输入”运算符，用于从 istream 读取数据。另请参见索引中的 operator >>。
- 12. [ 是左方括号；有关用法，请参见方括号。
- 13. ] 是右方括号；有关用法，请参见方括号。
- 14. [ ] 在 delete 运算符之后使用，用于告诉编译器 delete 作用的指针指向一组元素而非单个数据项，例如在删除 char 数组时。这是少数几个需要显式做出此区分而非依赖上下文的情况之一。
- 15. { 是左花括号；有关用法，请参见花括号。
- 16. } 是右花括号；有关用法，请参见花括号。
- 17. != 是“不等于”运算符，如果其左侧表达式的值与右侧表达式的值不同，则返回 true；否则返回 false。另请参见索引中的 operator !=。
- 18. && 是“逻辑与”运算符。当其左右两侧的表达式均为 true 时，结果为 true；如果其中任何一个表达式为 false，则结果为 false。然而，这并非全部。C++ 中有一条特殊规则来管理 && 运算符的执行：如果左侧表达式为 false，则结果必定为 false，且右侧表达式根本不会被执行。这种短路求值规则的原因是，在某些情况下，你可能希望编写一个仅在左侧表达式为 true 时才有效的右侧表达式。
- 19. ++ 是自增运算符，为其附加的变量加 1。+= 是“加到变量”运算符，将其右侧的值加到其左侧的变量上。
- 20. -= 是“从变量减去”运算符，从其左侧的变量中减去其右侧的值。
- 21. // 是注释运算符；有关用法，请参见注释。
- 22. || 是“逻辑或”运算符。当其左右两侧的两个表达式中至少一个为 true 时，结果为 true；如果两个表达式均为 false，则结果为 false。然而，C++ 中有一条特殊规则来管理 || 运算符的执行：如果左侧表达式为 true，则结果必定为 true，且右侧表达式根本不会被执行。这种短路求值规则的原因是，在某些情况下，你可能希望编写一个仅在左侧表达式为 false 时才有效的右侧表达式。
- 23. #define 语句是一个预处理器指令，用于定义预处理器符号。虽然此语句可用于定义常量值以供一般使用，但它大多已被取代，仅作为包含保护机制的一部分保留。
- 24. #endif 语句是一个预处理器指令，用于终止一段条件代码。在本书中，它作为包含保护机制的一部分使用。
- 25. #ifdef 语句是一个预处理器指令，用于开始一段条件代码。它与 #ifndef 指令的效果相反。
- 26. #ifndef 语句是一个预处理器指令，用于指示预处理器检查特定预处理器符号是否已定义。如果未定义，则随后的源代码将按正常方式处理。但是，如果指定的预处理器符号已定义，则其余编译器将跳过随后的源代码，仿佛源文件中不存在这些代码一样。#ifndef 语句在本书中作为包含保护机制的一部分使用。
- 27. #include 语句是一个预处理器指令，其效果等同于将指定文件中的所有代码复制到 #include 语句所在位置的另一个文件中。例如，如果我们想在实现文件 test.cpp 中使用名为 xstream.h 的文件所包含的定义，可以在 test.cpp 中插入包含语句 #include "xstream.h"，而不是将文件 xstream.h 中的行物理复制到 test.cpp 中。
- 28. 访问说明符控制非成员函数对类的成员函数和变量的访问。C++ 的访问说明符为 public、private 和 protected。有关详细信息，请参见 public、private 和 protected。另请参见 friend。
- 29. 访问时间是衡量从存储设备（如硬盘或 RAM）检索数据所需时间的指标。
- 30. 算法是一组精确定义的步骤，保证能得出问题或一组问题的答案。如上所述，一组可能永远不会结束的步骤在最严格的意义上不算作算法。
- 31. 别名是指使用多个“名称”引用同一个对象的做法；在 C++ 中，这些名称实际上是指针或引用。
- 32. 别名问题是指由修改共享对象所引起的困难的统称。
- 33. 应用程序是实际完成某些有用或有趣任务的程序。示例包括库存控制、工资发放和游戏。
- 34. 应用程序员（或类用户）是使用本地变量和类变量编写应用程序的程序员。另请参见库设计师。
- 35. 参数是一个函数（调用函数）为使用另一个函数（被调用函数）的服务而提供的值。参数主要有两种类型：值参数，即调用函数值的副本；引用参数，即不是副本，而是实际引用调用函数中的变量。
- 36. 参数列表是在函数声明中指定的一组参数定义。参数列表描述了函数在被调用函数调用时接收的所有变量的类型和名称。
- 37. 数组是一组相同类型的元素——例如，char 数组。数组名对应于这些元素中第一个元素的地址；其他元素在内存中紧随第一个元素之后。与向量一样，我们可以通过索引引用各个元素。因此，如果我们有一个名为 m_Data 的 char 数组，则 m_Data[i] 引用数组中的第 i 个字符。另请参见指针、向量。





38. 数组初始化列表是用于初始化数组元素的值列表。为数组指定值列表的能力是C++语言内置的，不适用于用户定义的数据类型，如vector。

39. ASCII码是一种用二进制或十六进制值表示字符的标准化表示法。例如，字母"A"表示为十六进制值为41的char，数字0表示为十六进制值为30的char。所有其他可打印字符在ASCII码中也都有表示。

40. 汇编器是将汇编语言指令翻译成机器指令的程序。

41. 汇编语言指令是机器指令的人类可读表示。

42. 赋值是将变量设置为某个值的操作。表示赋值的运算符是等号=。另请参见索引中的operator =。

43. 赋值运算符是将预先存在的变量设置为同一类型值的函数。赋值运算符有三种形式：
- (a) 对于原生类型的变量，编译器提供原生赋值运算符。
- (b) 对于类类型的变量，如果类编写者未编写赋值运算符，编译器会生成其自己的赋值运算符版本（编译器生成的赋值运算符）。
- (c) 类编写者可以编写一个成员函数（用户定义的赋值运算符）来执行赋值；另请参见索引中的operator =。

44. 像x = 5;这样的赋值语句不是代数等式，无论它看起来多么像等式。它是一条命令，告诉编译器将值赋给变量。在示例中，变量是x，值是5。

45. auto存储类是在C++函数内声明的变量的默认存储类。当我们定义auto存储类的变量时，其内存地址在进入定义该变量的函数时自动分配；该内存地址在该函数的整个期间内有效。

46. 自动转换是C++的一项功能，允许在期望另一种类型的地方使用一种类型的表达式。例如，当期望int表达式时，可以提供short变量或表达式，编译器会自动转换表达式的类型。

47. 基类初始化器指定我们想要使用哪个基类构造函数来初始化派生类对象的基类部分。它是成员初始化列表中允许的两种表达式类型之一。另请参见继承、构造函数。

48. 派生类对象的基类部分是派生类对象的一个无名组件，其成员变量和函数可像在派生类中定义一样访问，只要它们是public或protected。

49. 批处理文件是一种文本文件，用于指示按顺序执行多个程序，无需人工干预。大多数操作系统都提供类似的功能。

50. 二进制数制仅使用两个数字，0和1。

51. 位是现代计算机中存储的基本单位；bit一词源自binary digit短语。正如这所暗示的，每个位可以有两种状态之一：0和1。

52. 块是被视为一个逻辑语句的一组语句。它由花括号{和}界定。第一个符号开始一个块，第二个符号结束它。块可以在任何可以使用语句的地方使用，并且被视为恰好是一条语句。例如，如果块是if语句的受控块，则当if中的条件为真时，块中的所有语句都会被执行；当if中的条件为假时，则没有语句被执行。

53. bool（Boolean的缩写）是一种变量类型，其值范围仅限于true或false。这是使用返回值来报告是否存在某个条件的函数（如operator <）最合适的返回类型。在这种情况下，返回值true表示第一个参数小于第二个参数，而false表示第一个参数不小于第二个参数。

54. break语句是一种循环控制装置，当在循环控制语句的受控块中执行时，它会中断循环的处理。当执行break语句时，控制流程传递到受控块结束后的下一条语句。

55. 缓冲区是在处理信息时临时存储信息的地方。

56. 缓冲是使用缓冲区存储或检索信息的过程。

57. 字节是表示数据容量的单位，无论是在RAM还是磁盘上。在大多数现代计算机中，一个字节由八位组成。

58. C函数是从C库继承的函数。因为C没有C++中添加的许多特性，例如函数重载和引用参数，所以C函数通常必须以与调用C++函数时不同的方式来调用。

59. C标准库是C++标准库的一部分。它由最初为C编程语言用户编写的函数集合组成。因为C++是C的后代，这些函数在C++程序中通常仍然有用。

60. C++标准库是由ISO（国际标准化组织）定义的代码集合，必须随每个符合标准的编译器一起提供。不幸的是，截至撰写本文时，还没有完全符合标准的编译器。标准库中定义的类型包括本书中直接或间接使用过的vector和string类，以及数百种其他非常有用的类型和函数。

61. C字符串是由char*指针引用的字符序列。不要将其与C++ string类混淆。

62. C字符串字面量是表示可变数量字符的字面量值。示例是"This is a test."。C字符串字面量由双引号(")包围。此数据类型的名称表明其起源于C，C没有像C++ string这样的真正字符串类型。虽然这两种类型有一些相似之处，但它们的行为截然不同，不应相互混淆。

63. **63.** **缓存**是少量快速内存，用于临时存储频繁使用的数据。

64. **64.** **调用**; 另请参见 **函数调用** 或 **调用指令**。

65. **65.** **调用指令**是用于实现 **函数调用** 的汇编语言指令。它将程序计数器保存在堆栈上，然后将执行从 **调用函数** 转移到 **被调用函数**。

66. **66.** **被调用函数**是作为 **函数调用** 的结果开始执行的函数。通常，它在完成后通过 **返回语句** 返回到 **调用函数**。

67. **67.** **调用函数**是作为 **函数调用** 的结果而暂停执行的函数； **被调用函数** 在函数调用处开始执行。

68. **68.** **回车**字符用于表示文本行的结束。另请参见索引中的 **换行符**。

69. **69.** 如果大写和小写字母被视为不同，则该函数被认为是 **区分大小写** 的。

70. **70.** 如果大写和小写字母被视为等价，则该函数被认为是 **不区分大小写** 的。另请参见索引中的 **less_nocase**。

71. **71.** **捕获异常**是指处理程序正常控制流中的中断，通常是由于错误条件引起的。异常通过 **throw** 语句生成，可以在直接或间接调用抛出异常的函数的函数中捕获。 **catch** 关键字与 **try** 一起使用， **try** 指定一个代码块，特定的catch语句或语句可能适用于该代码块。catch可以指定它将处理的异常类型，或使用“...”来指定它将处理任何和所有异常。

72. **72.** **char** 是一种整数变量类型，可以表示一个文本字符或一个小整数。 **signed** 和 **unsigned** char 均可用作“非常短的” **整数变量**； **signed char** 可以表示-128到+127之间的数字，而unsigned char可以表示0到255之间的数字。（如果你在想，char最常见的发音中“a”如同“married”中的“a”，而“ch”听起来像“K”。其他发音包括“char”在过度烹饪肉类中的标准英语发音，甚至像“automobile”中的“car”。）

73. **73.** **char***（发音为“char star”）是指向 **char** 或一组char中第一个char的指针（即内存地址）。

74. **74.** **cin**（发音为“see in”）是一个预定义的 **istream**；它从键盘获取字符。

75. **75.** **类** 是用户定义的类型；例如，std::string 是一个类。

76. **76.** **类设计师** 是设计类的程序员。另请参见 **应用程序员**。

77. **77.** **类实现** 告诉编译器如何实现 **类接口** 中定义的功能。它通常位于实现文件中，编译器假设该文件的扩展名为.cpp。

78. **78.** **类接口** 通过指定类的公共成员函数来告诉类的用户该类提供哪些功能。 **类接口** 还告诉编译器类对象中包含哪些数据元素，但这在逻辑上不属于接口的一部分。类接口通常位于 **头文件** 中，即扩展名为.h的文件。





- 79. 类成员运算符 :: 指示函数属于哪个类。例如，string 类默认构造函数的全名是 string::string()。

- 80. 类作用域描述成员变量的可见性，即在类内定义的变量。具有此作用域的变量可以被其类的任何成员函数访问；其对其他函数的可访问性由在类接口中定义它时生效的访问说明符控制。

- 81. 注释是给自己或其他程序员的备注；编译器会忽略它。符号 // 标记注释的开始；注释一直持续到包含 // 的那一行结束。对于有 BASIC 经验的人来说，这就像 REM（“备注”关键字）——同一行中它之后的任何内容都会被编译器忽略。

- 82. 编译是将源代码翻译成目标程序的过程，目标程序由机器指令以及这些指令所需的数据组成。几乎所有软件都是通过此过程创建的。

- 83. 编译器是执行编译的程序。

- 84. 编译器生成的函数由编译器提供，因为该函数的存在是具体数据类型概念的基础。如果类的创建者未提供以下任何函数，编译器会自动生成其自身版本：赋值运算符、拷贝构造函数、默认构造函数和析构函数。

- 85. 编译器警告是编译器发出的消息，用于通知程序员潜在的错误结构。虽然警告不会阻止编译器生成可执行程序，但明智的程序员会注意此类警告，因为它们常常揭示危险的编码实践。

- 86. 编译时间是指“编译器正在编译程序源代码的期间”。

- 87. 连接是将一个字符串追加到另一个字符串末尾的操作。另请参见索引中的运算符 +。

- 88. 具体数据类型是一种类，其对象的行为类似于本机数据类型的变量。也就是说，该类为编译器提供了足够的信息，使得该类的对象可以被创建、复制、赋值，并在其有效生命周期结束时自动销毁，就像本机变量一样。

- 89. 控制台模式程序是看起来像 DOS 程序而非 Windows 程序的程序。

- 90. 关键字 const 在本书中有两种不同的含义。第一种是作为函数参数的修饰符。在此语境下，它意味着我们承诺不在函数中修改该参数的值。这种用法的示例可能是函数声明 string& operator = (const string& Str)。本书中 const 的第二种用法是定义一个类似变量的数据项，只不过其值一旦初始化就不能更改。因此，在创建 const 时必须提供初始值。这种用法的示例是 const short x = 5;。

- 91. 构造函数是创建新对象的成员函数，对象属于（特定）类类型。所有构造函数的名称都与其所属类的名称相同；例如，string 类的构造函数名为 string。只接受一个必需参数的构造函数也是转换函数。

- 92. **延续表达式** 是 for 语句中在每次执行受控块之前计算的部分。如果计算结果为 true，则执行 for 控制的块；如果为 false，则不执行。另请参见 **语句** 以获取示例。

- 93. **continue** 关键字导致 for 循环执行继续到下一次迭代，而不执行当前迭代中的任何进一步语句。

- 94. **受控块** 是受循环控制语句或 if 或 else 语句控制的块。循环控制语句的受控块可以执行可变次数，而 if 或 else 语句的受控块要么执行一次，要么根本不执行。

- 95. **受控语句**：另请参见 **受控块**。

- 96. **转换函数** 是 **成员函数**，它将其类的对象转换为其他类型，或反之亦然。另请参见 **隐式转换**。

- 97. **拷贝构造函数** 创建一个新对象，其内容与同一类型的现有对象相同。

- 98. **cout**（发音为“see out”）是一个预定义的 ostream；发送到它的字符将显示在屏幕上。

- 99. **CPU** 是 Central Processing Unit 的缩写。这是计算机的“活动”部分，它执行所有使计算机执行有用工作的 **机器指令**。

- 100. **花括号** {和} 用于括起 **块**。编译器将块中的语句视为一条语句。

- 101. **光标** 是一个抽象对象，表示屏幕上下一次输入或输出将发生的位置。

- 102. **数据** 是指程序操作的信息片段。最初，“data”是“datum”的复数；然而，“data”形式现在通常同时用作单数和复数。

- 103. **天数** 是表示两个日期之间天数的整数值。

- 104. **调试器** 是控制另一个程序执行的程序，以便你可以查看后者程序正在做什么。

- 105. **调试** 是从程序中查找并根除错误（**bug**）的艺术。调试程序的最佳方法之一是尝试非常详细地向他人解释它。如果你没有发现自己的错误，对方几乎肯定会发现！

- 106. **专用寄存器** 是像 **栈指针** 这样的寄存器，其用途是预定义的，而不是由程序员确定，就像 **通用寄存器**（如 eax）的情况一样。

- 107. **默认参数** 是在函数用户未为该参数提供值时，为函数参数指定值的一种方法。默认参数的值在函数声明中指定。

- 108. **默认构造函数** 是 **成员函数**，用于在未为对象指定初始值时创建对象。例如，string::string() 是 string 类的默认构造函数。

- 109. **default** 关键字与 switch 语句一起使用，用于指定当没有任何 case 语句匹配 switch 的选择表达式时要执行的操作。

- 110. **delete 运算符** 用于释放先前用于 *动态存储类* 变量的内存。这允许内存重新用于其他变量。

- 111. **派生类**：另请参见 *继承*。

- 112. **析构函数** 是在对象过期时清理的成员函数；对于 auto 存储类的对象，析构函数在定义该对象的块结束时自动调用。

- 113. **数字** 是任何位值计数系统中用于表示从 0 开始到计数系统基数减一的所有数字的字符之一。在十进制系统中，有十个数字，'0' 到 '9'，在十六进制系统中，有十六个数字，'0' 到 '9' 和 'a' 到 'f'。

- 114. **双精度浮点数** 是 *浮点变量* 的一种类型，可以表示一系列正数和负数，包括分数值。这些数字可以从大约 9.490656e-324 变化到大约 1.79769e+308（和 0），精度约为 16 位数字。

- 115. **动态内存分配** 是程序员在程序执行期间通过显式请求将内存位置分配给变量的做法。

- 116. **动态存储类** 的变量在程序员的显式请求下被分配内存地址。这种存储类通常用于那些在运行时才知道大小的变量。

- 117. **动态类型检查** 是指在程序执行期间（而非编译期间）检查不同类型变量的正确用法。

- 118. **动态类型** 是指将 *变量* 的确切类型的确定推迟到 *运行时*，而不是像 *静态类型* 那样在 *编译时* 固定该类型。请注意，动态类型与 *动态类型检查* 不同；C++ 有前者但没有后者。

- 119. **元素** 是构成 *向量* 或 *数组* 的变量之一。

- 120. 关键字 **else** 会导致其 *受控块* 在运行时其匹配的 *if* 语句的条件为假时执行。

- 121. **空栈** 是当前不包含任何值的栈。

- 122. **封装** 是指将类的细节隐藏在该类的 *实现* 内部，而不是在 *接口* 中暴露它们。这是面向对象编程的主要组织原则之一。

- 123. **最终用户** 是实际使用应用程序来执行某些有用或有趣任务的人。另请参见 *应用程序员*、*库设计师*。

- 124. Enter 键是生成 *换行* 字符的键，该字符告诉 *输入* 例程用户已完成数据输入。

- 125. **信封类**；另请参见 *管理者/工作者惯用法*。

- 126. **枚举** 是定义若干不可更改值的一种方式，这些值与 *常量* 非常相似。*枚举* 中每个连续名称的值会从前一个名称的值自动递增（除非你显式指定另一个值）。术语 *枚举* 是 “enumeration” 的缩写，即命名项目的列表。

- 127. **异常** 是程序中正常控制流的中断。当函数遇到错误条件时，它可以“抛出异常”以通知任何



希望在问题发生时处理该问题的调用函数。如果没有任何调用函数通过 catch 语句处理异常，程序将终止。

- **128. 可执行文件:** 参见可执行程序。

- **129. 可执行程序** 是适合在计算机上运行的程序形式；它由机器指令以及这些指令所需的数据组成。

- **130. explicit 关键字** 告诉编译器不要调用指定的构造函数，除非该构造函数已被显式调用。这可防止此类构造函数被调用以执行隐式转换。

- **131. false 关键字** 是一个预定义值，表示条件未满足的条件表达式的结果。例如，在条件表达式 x < y 中，如果 x 不小于 y，则表达式的结果将为 false。

- **132. 栅栏柱错误** 是一种逻辑错误，会导致循环执行次数比正确次数多一次或少一次。此错误的常见原因是混淆向量或数组中的元素数量与最后一个元素的索引。该术语的由来是类比计算给定栅栏所需的栅栏段和栅栏柱数量的问题。例如，如果你需要搭建一条长 100 英尺的栅栏，每段栅栏长 10 英尺，那么需要多少段栅栏？显然，答案是 10。现在，需要多少根栅栏柱？11 根。当你应该计算栅栏段（反之亦然）时却计算了栅栏柱，这种混淆就是栅栏柱错误的原因。回到编程示例，如果你有一个包含 11 个元素的向量，则最后一个元素的索引是 10，而不是 11。将元素数量与最高索引混淆，其效果与栅栏柱问题非常相似。此类问题也称为（不那么生动）off-by-one 错误。

- **133. 字段:** 参见操纵器。

- **134(a). float** 是一种浮点变量类型，可以表示一系列正数和负数，包括小数值。这些数字的范围大约从 1.401298e-45 到 3.40282e+38（以及 0），精度约为 6 位数字。

- **134(b). 浮点变量** 是 C++ 对数学“实数”的近似。与数学实数不同，C++ 浮点变量的范围和精度有限，具体取决于其类型。有关详细信息，请参见各个类型 float 和 double。

- **135. for 语句** 是一种循环控制语句，只要指定的逻辑表达式（条件表达式）为真，就会导致其受控块被执行。它还提供在首次执行受控块之前执行起始表达式，以及在每次执行受控块之后执行修改表达式。例如，在 for 语句 for (i = 0; i < 10; i++) 中，初始化表达式是 i = 0，条件表达式是 i < 10，修改表达式是 i++。

- **136. 换页符** 字符，当发送到打印机时，会导致纸张前进到新页面。

- **137. 自由存储区** 是动态存储类变量存储其数据的内存区域。

- **138. friend 关键字** 允许指定类或函数访问特定类的私有或受保护成员。

- **139. 函数** 是一段带有名称、可选参数和返回类型的代码。名称使得一个函数可以通过函数调用启动另一个函数的执行。参数为函数提供输入，而返回类型允许函数在返回语句导致调用函数恢复执行时向其调用函数提供输出。

- **140. 函数调用** (或简称 调用) 会暂时将执行从当前函数（调用函数）转移到函数调用中命名的函数（被调用函数）。通常，当被调用函数完成其任务时，它会返回到调用函数，后者在函数调用之后的语句处继续执行。

- **141. 函数声明** 告诉编译器函数的一些重要统计信息：其名称、参数和返回类型。在使用函数之前，编译器必须已经见过其函数声明。安排此事的最常见方法是使用 #include 语句从头文件中插入函数声明到实现文件中。

- **142. 函数头**; 参见 函数声明。

- **143. 函数重载** 是 C++ 提供的一种功能，允许我们创建多个同名函数。只要所有此类函数都具有不同的签名，我们就可以编写任意多个这样的函数，编译器将能够弄清楚我们指的是哪一个。

- **144. 通用寄存器** 是其用途由程序员确定（而非像堆栈指针等专用寄存器那样预定义）的寄存器。在 Intel CPU（如 486 或 Pentium）上，16 位通用寄存器为 ax、bx、cx、dx、si、di 和 bp；32 位通用寄存器为 eax、ebx、ecx、edx、esi、edi 和 ebp。

- **145. 获取指针** 保存 istream 输入区中下一个字节的地址，也就是说，如果我们使用 >> 从流中读取数据，下一个字节将被检索的位置。

- **146. 全局作用域** 描述在任何函数之外定义的变量的可见性；此类变量可以被任何函数中的代码访问。它还描述在任何类之外定义的函数的可见性。

- **147. 全局命名空间** 是指在未指定类名或命名空间名的情况下对所有函数可见的标识符集合。应尽可能避免向全局命名空间添加标识符，因为此类标识符可能与其他程序员定义的其他类似标识符冲突。

- **148. 全局函数** 是具有全局作用域的函数。

- **149. 全局变量** 是具有全局作用域的变量。

- **150. 硬件** 是指计算机的物理组件——即你可以触摸的组件。示例包括键盘、显示器和打印机。

- **151. 头文件** 是包含类接口定义和/或全局函数声明的文件。按照惯例，头文件的扩展名为 .h。

- **152. Hex** 是 hexadecimal 的缩写形式。

- **153. 十六进制数系统** 有十六个数字，'0' 到 '9' 和 'a' 到 'f'。

- **154. 标识符** 是用户定义的名称；函数名和变量名都是标识符。标识符不得与 if 和 for 等关键字冲突；例如，你不能创建名为 **for** 的函数或变量。

- **155. if 语句** 是一种语句，如果 **if 语句** 中指定的逻辑表达式为真，则会执行其 **受控块**。

- **156. ifstream** (读作 “if stream”) 是用于从文件进行输入的 **流**。

- **157. 实现**: 参见 **类实现**。

- **158. 实现文件** 包含 **源代码语句**，这些语句由 **编译器** 转换为 **可执行代码**。在本书中，实现文件的扩展名为 **.cpp**。

- **159. 隐式转换** 是指在没有程序员显式请求的情况下发生的转换。另请参见 **explicit**。

- **160. Include**: 参见 **#include 语句**。

- **161. 包含保护** 是一种机制，用于防止同一类定义在同一源代码文件中被包含多次。

- **162. 递增** 变量意味着将其值加 1。在 C++ 中，可以通过使用递增运算符 **++** 来完成此操作。

- **163. 索引** 是用于从 **向量** 或 **数组** 的多个元素中选择一个元素的表达式。它用方括号 ([ ]) 括起来。例如，在表达式 a[i+1] 中，**索引** 是表达式 i+1。

- **164. 索引变量** 是用于保存 **向量** 或 **数组** 索引的变量。

- **165. 继承** 是将一个类定义为先前定义的另一个类的更具体版本。新定义的类称为 **派生** (或有时称为 **子**) 类，而先前定义的类称为 **基** (或有时称为 **父**) 类。在本书中，我们使用术语 **基** 和 **派生**。派生类从基类继承所有 **成员变量** 和常规 **成员函数**。继承是 **面向对象编程** 的主要组织原则之一。

- **166. 初始化** 是为 **变量** 或 **const** 设置初始值的过程。它与 **赋值** 非常相似但不完全相同。初始化仅在创建变量或 **const** 时进行，而变量可以被赋值任意多次。但是，**const** 根本不能被赋值，因此必须在创建时对其进行初始化。

- **167. 输入** 是将数据从外部世界读入计算机的过程。简单程序中非常常用的输入源是 **键盘**。

- **168. 指令**: 参见 **机器指令**。

- **169. int** (即 **整数** 的缩写) 是一种 **整型变量**。虽然 C++ 语言定义仅要求 int 至少和 short 一样长且不比 long 长，但大多数当前 C++ 编译器中，此类型等同于 short 或 long，具体取决于所使用的编译器。16 位编译器（如 Borland C++ 3.1）具有 16 位（2 字节）int，其大小与 short 相同。

- **170. 整型变量** 是 C++ 对整数的表示。与数学整数不同，C++ 整数的范围有限，具体取决于其类型。有关详细信息，请参见各个类型 **char**、**short**、**int** 和 **long**。类型 **bool** 有时也被视为整型变量类型。

- **171. 整型**: 参见 **整型变量**。




- 172. 接口；参见类接口。

- 173. 接口文件；参见头文件。

- 174. 内部多态；参见多态对象。

- 175. I/O 是 "输入/输出" 的缩写。这指的是将信息输入到计算机中和从计算机中输出的过程。有关更多详细信息，请参见输入和输出。

- 176. iostream 是头文件的名称，它告诉编译器如何编译使用预定义流变量（如 cout 和 cin）以及运算符（如 << 和 >>）的代码。

- 177. 如果派生类对象可以正确替代基类对象，则说派生类的对象与其基类具有 "isA"（是一种）关系。在 C++ 中，公有派生类的对象应该与其基类具有这种关系。

- 178. istream 是用于输入的流。例如，cin 是一个预定义的 istream，用于从键盘读取字符。

- 179. 关键字是 C++ 语言中定义的单词，例如 if 和 for。定义与关键字冲突的标识符（如变量名或函数名）是非法的；例如，你不能创建名为 for 的函数或变量。

- 180. 库（或库模块）包含从多个实现文件生成的目标代码，其形式使链接器在需要查找通用函数时可以进行搜索。

- 181. 库设计师是为应用程序员编写应用程序时使用而创建类的程序员。

- 182. 链接器是一种程序，它将我们程序的所有目标文件中的信息与一些称为库的预先准备好的文件相结合，以生成可执行程序。

- 183. 链接是从目标文件和库创建可执行程序的过程。

- 184. 字面值是没有名称但以字面方式表示自身的值。示例包括 'x'（表示字母 "x" 的 ASCII 值的 char 字面量）和 5（值为 5 的数值字面量）。

- 185. 局部作用域描述了在函数内定义的变量的可见性；此类变量只能由该函数中的代码访问。

- 186. 局部变量是具有局部作用域的变量。

- 187. 逻辑表达式是取 true 或 false 值而不是数值的表达式。此类表达式的示例包括 x > y（如果 x 的值大于 y 则为 true，否则为 false）和 a == b（如果 a 与 b 具有相同的值则为 true，否则为 false）。另请参见 bool。

- 188. long 是一种可以表示整数的整型变量类型。在大多数当前的 C++ 编译器中，long 占用 4 字节存储空间，因此可以表示 -2147483648 到 2147483647（如果是有符号）或 0 到 4294967295（如果是无符号）范围内的数字。

- 189. 循环是根据某个条件执行受控代码块可变次数的一种方式。控制受控代码块的语句称为循环控制语句。本书介绍了 while 和 for 循环控制语句。有关详细信息，请参见 while 和 for。

- 190. 循环控制语句是控制循环中受控代码块的语句。

- 191. **机器码** 是 *机器指令* 及其使用的数据的组合。同义词是 *目标代码*。

- 192. **机器指令** 是 CPU 可以执行的基本操作之一。这些操作的示例包括加法、减法或其他算术运算；其他可能性包括控制下一条将执行哪条指令的操作。所有 C++ 程序都必须转换为机器指令，然后才能由 CPU 执行。

- 193. **机器语言程序** 是由 *机器指令* 组成的程序。

- 194. **魔术数** 是与代码其余部分没有明显关系的数字。一个很好的经验法则是，除了 0、1 或其他显而易见的值之外的数字应定义为 const 或 enum 值，而不是 '7' 这样的字面量值。

- 195. **管理器对象**；参见 *管理器/工作者惯用法*，*多态对象*。

- 196. **管理器/工作者惯用法**（也称为 "信封/信件惯用法"）是一种机制，允许在运行时确定对象的有效类型，而无需对象的用户关心指针。它用于在 C++ 中实现多态对象。

- 197. **操纵符** 是 iostream 类之一的成员函数，它控制输出的格式化方式，而不一定产生自己的输出。操纵符作用于 *字段*；字段可以定义为一个 << 运算符的结果。

- 198. **成员函数** 是在 *类接口* 中定义的函数。它被视为 "属于" 该类，这就是形容词 "成员" 的原因。

- 199. **成员初始化表达式** 是指定 *成员变量* 在 *构造函数* 中如何初始化的首选方法。另请参见 *继承*。

- 200. **成员初始化列表** 指定了 *成员变量* 在 *构造函数* 中如何初始化。它包括两种类型的表达式：*基类初始化器* 和 *成员初始化表达式*。另请参见 *继承*。

- 201. **成员变量** 是在 *类接口* 中定义的变量。它被视为 "属于" 该类，这就是形容词 "成员" 的原因。

- 202. **成员复制** 是指将源对象的每个 *成员变量* 复制到目标对象。如果我们为特定类定义了自己的 *拷贝构造函数* 或 *赋值运算符*，则 *编译器生成的版本* 将使用成员复制。

- 203. **内存地址** 是标识特定 RAM 字节的唯一数字。

- 204. **内存层次结构** 是给定计算机中不同种类存储设备的特定排列。使用具有不同性能特征的存储设备的目的是以最低成本提供最佳整体性能。

- 205. **内存泄漏** 是一种编程错误，程序员忘记删除已动态分配的内容。此类错误非常隐蔽，因为程序在随意测试时似乎能正确运行。当程序中存在此类错误时，通常只有在程序看似正确运行了一段时间（可能很长）后，因可用内存耗尽而失败时才会被发现。

- 206. **修改表达式** 是 for 语句中在每次执行 *受控代码块* 后执行的部分。它通常用于递增 *索引变量* 以引用数组或向量的下一个元素；有关示例，请参见 *for 语句*。

- 207. **取模运算符**；参见 %。

- 208. **月份数** 是表示两个日期之间月份数的整数值。

- 209. **纳秒** 是一秒的十亿分之一。

- 210. **本机数据类型** 是在 C++ 语言中定义的数据类型，与 *用户定义的数据类型*（类）相对。

- 211. **new 运算符** 用于为 *动态存储类* 的变量分配内存；这些通常是直到程序执行时才知道其存储需求的变量。

- 212. **换行符** 是 C++ 中用于指示文本行结束的字符。

- 213. **非显示字符**；参见 *非打印字符*。

- 214. **非成员函数** 是不属于正在讨论的特定类的函数，尽管它可能是另一个类的 *成员函数*。

- 215. **非数值变量** 是不用于加法、乘法或减法等计算的变量。此类变量可能表示姓名、地址、电话号码、社会安全号码、银行账号或驾驶执照号码。请注意，即使是一个被称为数字且完全由 0 到 9 的数字组成的数据项，根据此定义也可能是非数值变量；关键在于该项如何被使用。例如，没有人会对驾驶执照号码进行加法、乘法或减法运算；这些号码仅用作标识符，同样也可能包含字母，事实上有些号码确实包含字母。

- 216. **非打印字符** 用于控制我们显示或打印信息的格式，而不是表示特定的字母、数字或其他特殊字符。*空格* 是更重要的非打印字符之一。

- 217. **非虚函数** 是在相关类或该类的任何基类中均未使用 virtual 关键字声明的函数。这意味着编译器可以在编译时决定通过 *基类指针* 或 *基类引用* 引用时应执行的函数的确切版本。

- 218. **普通构造函数** 是其参数提供足够信息以初始化正在创建的对象中所有成员字段的构造函数。

- 219. **空字节** 是值为 0 的字节，通常用于指示 *C 字符串* 的结束。请注意，这与字符 "0" 不同，后者是具有 ASCII 码 48 的普通可打印字符。

- 220. **空对象** 是某个（指定）类的对象，其目的是指示该类的 "实际" 对象不存在。它类似于 *空指针*。空对象的一个常见用途是作为 *成员函数* 的 *返回值*，该函数本应返回具有某些指定属性的对象但找不到这样的对象。例如，空 StockItem 对象可用于指示商店库存中找不到具有指定 UPC 的商品。




- 221. 空指针是值为0的指针。这个值特别适合用来指示指针当前没有指向任何东西，因为C++语言内置了对零值指针的一些特殊处理。

- 222. 空字符串是值为“”的字符串或C字符串。

- 223. 数字是0到9之间的一个数字。

- 224. 数值变量是表示可以表示为数字的量的变量，无论是整数（整型变量）还是带有小数部分的数字（浮点型变量），并且可以用于加法、减法、乘法或除法等计算。C++中的整型变量类型有char、short、int和long。这些类型都可以进一步细分为有符号版本和无符号版本。有符号版本可以表示负值和正值（以及0），而无符号版本只能表示正值（以及0），但提供的正值范围大于相应的有符号版本。浮点型变量类型是float和double，它们在范围和精度上有所不同。与整型变量类型不同，浮点型不分有符号版本和无符号版本；所有浮点型变量都可以表示正数或负数以及0。有关范围和精度的详细信息，请参见float和double。

- 225. 对象是类类型的变量，与本机类型的变量不同。对象的行为由实现对象所属类的代码定义。例如，类型为string的变量是一个对象，其行为由string类的定义控制。

- 226. 目标代码；参见机器代码。此术语与C++对象无关。

- 227. 目标代码模块是将实现文件编译为目标代码的结果。多个目标代码模块组合形成可执行程序。此术语与C++对象无关。

- 228. 目标文件；参见目标代码模块。此术语与C++对象无关。

- 229. 面向对象编程，广义上讲，是一种通过创建对象来表示程序所处理的实体来解决编程问题的方法，而不是仅仅依赖本机数据类型。这样做的优点是你可以将语言与你试图解决的问题的需求相匹配。例如，如果你在C++中编写护士站程序，你会有表示护士、医生、患者、各种设备等的对象。这些对象中的每一个都会显示其所代表的事物或人员适当的行为。更具体地说，面向对象编程是使用封装、继承和多态性来组织程序。

- 230. 离一错误；参见栅栏柱错误。

- 231. ofstream（读作“o f stream”）是用于向文件输出的流。

- 232. 操作码是机器指令的一部分，它告诉CPU指令的类型，有时还指定要操作的寄存器。

- 233. 操作系统是处理计算机实际硬件的程序。它提供运行程序所需的最低级别软件基础设施。目前，Intel CPU最常见的操作系统是某种形式的Windows，其次是Linux。

- 234. 关键字**operator**用于指示以下符号是我们正在*重载*以处理特定类特殊要求的C++运算符的名称。例如，要定义我们自己的=版本，我们必须将operator =指定为我们正在编写的函数的名称，而不是仅仅使用=，这样编译器在期望标识符时就不会对看到运算符提出异议。

- 235. **ostream**是用于输出的*流*。例如，cout是一个预定义的ostream，用于在屏幕上显示字符。

- 236. **输出**是将数据从计算机发送到外部世界的过程。大多数程序最常用的输出目标是屏幕。

- 237. 如果派生类中的成员函数与基类成员函数具有相同的**签名**（名称和参数类型），则该派生类中的成员函数被认为**重写**了基类成员函数。当通过派生类的对象引用成员函数时，将调用派生类成员函数而不是基类成员函数。派生类中与基类成员函数同名但签名不同的成员函数不会重写基类成员函数。相反，它“隐藏”了该基类成员函数，该函数不再作为派生类中的成员函数可访问。

- 238. **重载**函数是指创建多个同名但参数列表不同的函数。编译器将根据函数调用与可用参数列表之间的匹配情况选择要执行的函数。

- 239. **父类**；参见继承。

- 240. **指针**本质上与*内存地址*相同。主要区别在于内存地址是“无类型”的（*即*，它可以引用任何类型的变量），而指针始终有一个关联的数据类型。例如，char*（读作“char star”）表示“指向char的指针”。说“变量指向内存位置”几乎等同于说“变量的值是内存位置的地址”。在类型为char*的变量的特定情况下，说“char* x指向C字符串”基本等同于说“x包含C字符串第一个字节的地址”。另请参见array。

- 241. **多态对象**是C++ *对象*，它表现出多态性，而不会将对象的用户暴露于指针的风险中。用户不需要知道任何实现细节，只需实例化单个可见类（即*管理器类*）的对象即可。该对象在*工作器类*（派生自管理器类）的对象的帮助下完成用户想要的操作。另请参见manager/worker惯用法。

- 242. **多态性**是C++中的主要组织原则，它允许我们实现具有相同接口的多个类，并将所有这些类的对象视为同一类的对象。多态性是*动态类型*的一种变体，它保持了*静态类型检查*的安全性，因为编译器可以在编译时确定函数调用是否合法，即使它不知道在运行时将接收该函数调用的对象的确切类型。“多态性”一词源自希腊语*poly*，意为“许多”，和*morph*，意为“形式”。换句话说，相同的行为以不同的形式实现。

- 243. 弹出是指从堆栈中移除顶部的值。

- 244. 预处理器是C++编译器的一部分，它在编译器的其他部分看到源代码之前处理程序的源代码。

- 245. 预处理器指令是指示预处理器以特殊方式处理以下源代码的命令。

- 246. 预处理器符号是类似于const的常量值，但它只为预处理器所知，而不为编译器的其他部分所知。预处理器符号的命名规则与其他标识符相同，但习惯上在预处理器符号中使用全大写字母，以便可以轻松将其与其他标识符区分开来。

- 247. 关键字private是访问说明符，它拒绝非成员函数访问其类的成员函数和成员变量。

- 248. 通过私有继承创建类意味着我们不允许外部函数将派生类的对象视为基类的对象。也就是说，以基类对象作为参数的函数不会接受派生类对象作为替代。基类中的公共成员函数和公共数据项（如果有的话）都无法通过私有派生类的对象被外部世界访问。与公有继承形成对比。

- 249. 程序是指定一组问题解决方案的一组指令，以及这些指令使用的数据。

- 250. 程序计数器是一个专用寄存器，保存要执行的下一条指令的地址。在函数调用期间，调用指令将程序计数器的内容压入堆栈。这使得被调用函数在完成后可以返回到调用函数。

- 251. 程序失败可以定义为程序行为不符合预期的情况。其原因多种多样，从输入数据不正确到要解决的问题规范不当不等。

- 252. 程序维护是程序投入使用后进行更新和更正的过程。

- 253. 编程是通过以下过程解决问题的艺术与科学：
  - 1. 找到或发明一组问题的通用解决方案。
  - 2. 将此解决方案表示为算法或一组算法。
  - 3. 将算法翻译成如此简单的术语，以至于像计算机这样的愚蠢机器可以遵循它们来计算集中任何特定问题的特定答案。

  警告：此定义可能有些误导，因为它暗示程序开发是简单直接且线性的，没有修订。这被称为编程的“瀑布模型”，因为流过瀑布的水遵循单一方向的预定路径。然而，现实生活中的编程通常不以这种方式运作；相反，大多数程序是在假设发生变化并发现和纠正错误的增量过程中编写的。

- 254. 关键字protected是访问说明符。当出现在基类定义中时，它允许派生类函数访问派生类对象基类部分中的成员变量和函数，同时防止基类外部的其他函数访问。





255. 关键字 **公有** 是一个 *访问说明符*，它允许 *非成员函数* 访问其类的 *成员函数* 和 *成员变量*。

256. 通过 **公有继承** 创建类意味着我们将允许外部函数将派生类对象视为基类对象。也就是说，任何以基类对象作为参数的函数都会接受派生类对象作为替代。基类中的所有公有 *成员函数* 和公有数据项（如果有的话）也可以通过派生类对象被外部世界访问。与 *私有继承* 相对。

257. **压栈** 是指向栈中添加另一个值。

258. 一个 **放置指针** 保存 *ostream* 输出区域中下一个字节的地址——也就是说，如果我们使用 `<<` 将数据写入流，下一个字节将被存储的位置。

259. **RAM** 是随机存取存储器的缩写。这是计算机的工作存储，在我们使用时，数据和程序都存储在此处。

260. **递归**：参见 *递归*。

261. 一个 **引用** 是一个标识符，它充当现有变量的另一个名称，而不是独立变量。因此，更改引用会影响相应的变量。在本书中，我们仅使用引用将参数传递给函数。

262. 一个 **引用参数** 是 *调用函数* 中变量的另一个名称，而不是 *被调用函数* 中的独立变量。因此，更改引用参数会影响调用函数中相应的变量。与 *值参数* 相比。

263. **引用计数惯用法** 是一种机制，允许一个对象（“引用计数对象”）被多个其他对象（“客户端对象”）共享，而不是为每个客户端对象要求单独的副本。

264. 一个 **寄存器** 是与 *CPU* 本身位于同一芯片上的存储区域。程序使用寄存器来保存当前正在使用的数据项；寄存器中的数据可以在指令执行分配的时间内访问，而不是访问 *RAM* 中数据所需的更长时间。

265. **回归测试** 是指运行修改后的程序，并验证先前正常工作的功能是否仍然正常。

266. 一个 **普通成员函数** 是不属于以下任何类别的任何成员函数：
- 构造函数，
- 析构函数，
- 赋值运算符，operator = 。

267. 一个 *派生类* 从其 *基类* 继承所有普通成员函数。

268. 一个 **检索函数** 是一个函数，用于检索可能之前由 *存储函数* 存储的数据，或可能在需要时由其他方法（例如根据公式计算）生成的数据。

269. 一个 **返回地址** 是 *调用函数* 中下一条 *机器指令* 的 *内存地址*。它在 *被调用函数* 执行 *返回语句* 期间用于将执行转移回调用函数中的正确位置。

270. return 语句由被调用函数用于将执行转移回调用函数。return 语句还可以为被调用函数指定正确的返回类型的值。此值可供调用函数用于进一步计算。return 语句的示例是 return 0;，它将值 0 返回给调用函数。

271. 返回类型告诉编译器，当被调用函数执行完毕时，它向调用函数返回什么类型的数据。来自 main 的返回值是一个特例；它可以用于确定批处理文件接下来应采取什么操作。

272. 返回值是从被调用函数返回到其调用函数的值。ROM 是只读存储器的缩写。这是计算机的永久内部存储，存储着启动计算机所需的程序。如其名称所示，ROM 在断电时不会丢失其内容，这与 RAM 不同。

273. 运行时间是指“（先前编译的）程序正在执行期间”。

274. 变量的运行时类型是程序执行时该变量具有的类型。在存在多态性的情况下，此类型可能与变量在编译时声明的类型不同。

275. 标量变量在任一时刻只有一个值；这与向量或数组形成对比，后者包含多个值，每个值均通过其索引引用。

276. 变量的作用域是可以访问该变量的程序部分。我们关注的作用域有局部、全局和类；有关详细信息，请参见局部作用域、全局作用域和类作用域。

277. 选择表达式是 switch 语句中用于指定选择替代代码部分的表达式的部分。

278. 选择排序是一种排序算法，它从一组元素（“输入列表”）中选择最高（或最低）元素，并将该选定元素移动到另一组元素（“输出列表”）；然后以同样的方式处理下一个最高（或最低）元素。此操作会重复，直到所需数量的元素被移动到输出列表为止。

279. short 是一种整数变量类型，可以表示整数。在大多数当前 C++ 编译器中，short 占用 2 字节存储，因此可以表示 -32768 到 32767（如果是有符号）或 0 到 65535（如果是无符号）范围内的数字。

280. 短路求值规则管辖 || 和 && 运算符的执行。有关详细信息，请参见 || 和 &&。

281. 副作用是调用函数的任何结果，该结果在该函数执行结束后仍然持续，但返回值除外。例如，将数据写入文件是一种副作用。

282. 函数签名由其名称及其参数类型组成。对于成员函数，函数所属的类也是其签名的一部分。每个函数均由其签名唯一标识，这使得可以有多个同名函数。这称为函数重载。

283. signed char 是一种整数变量类型。有关详细信息，请参见 char。

284. signed int 是一种整数变量类型。有关详细信息，请参见 int。

285. signed long 是一种整数变量类型。有关详细信息，请参见 long。

286. signed short 是一种整数变量类型。有关详细信息，请参见 short。

287. 有符号变量可以表示负值或正值。有关详细信息，请参见 char、short、int 或 long。

288. 对象切割是指当派生类对象被赋值给基类变量时发生的部分赋值。使用此术语是因为在这样的赋值中，只分配派生类对象的基类部分，而其他字段被“切除”。

289. 软件是指计算机的非物理组件，即你无法触摸的组件。如果你可以将其安装在硬盘上，那么它就是软件。示例包括电子表格、文字处理程序和数据库程序。

290. 源代码是人类可以读写的程序形式。

291. 源代码文件：参见实现文件。

292. 源代码模块：参见实现文件。

293. 空格字符是控制显示或打印信息格式的非打印字符（或非显示字符）之一。

294. 特殊构造函数：用于多态对象实现的构造函数，用于防止在构造该对象期间发生无限递归。

295. 方括号 [ 和 ] 用于括起数组或向量索引，以选择数组或向量的单个元素。另请参见 [ 和 ]。

296. 栈是一种数据结构，其特性类似于你可能在自助餐厅看到的弹簧加载盘子架。放在盘子堆上的最后一个盘子将是顾客需要新盘子时首先被取走的盘子；同样，最后压入（pushed）栈的值是首先被取出（popped）的值。

297. 栈指针是一个专用寄存器。它用于跟踪栈上最近压入值的地址。

298. 标准库：参见 C++ 标准库、C 标准库。

299. 起始表达式是 for 语句中在受控块首次执行之前只执行一次的部分。它通常用于将索引变量初始化为 0，以便索引变量可用于引用数组或向量的第一个元素。有关示例，请参见 for 语句。

300. 语句是 C++ 编译器理解的完整操作。每条语句以分号 (;) 结尾。

301. 静态成员函数是类的一种成员函数，可以在不引用该类对象的情况下调用。此类函数在入口时不会传递 this 指针，因此不能引用类的普通（非静态）成员变量。

302. 静态成员变量是类的一种成员变量，由该类的所有对象共享。这与类的普通（非静态）成员变量的处理方式不同。类的每个对象都有自己的一组普通成员变量。




- 303. 静态存储类是 C++ 中三种存储类中最简单的一种；该存储类的变量在程序链接时会在可执行程序中被分配内存地址。这里对“static”一词的用法与关键字 static 不同，但有关联。

- 304. 静态类型检查是指在程序编译期间而非执行期间检查不同类型变量使用是否正确的做法。C++ 使用静态类型检查。有关进一步讨论，请参见类型系统。请注意，这与关键字 static 没有特别关系。

- 305. 静态类型是指在程序编译时确定变量的确切类型。它是 C++ 中的默认类型机制。请注意，这与关键字 static 没有特别关系，也不完全等同于静态类型检查。有关进一步讨论，请参见类型系统。

- 306. std:: 是标准 C++ 库命名空间的名称。该命名空间包含标准库中声明的所有函数和变量的名称。

- 307. 逐步求精是通过从“粗糙”解开始并“细化”它，直到步骤在你用来编写程序的编程语言的能力范围内，来开发算法的过程。

- 308. 存储；内存的同义词。

- 309. 存储类是变量的特征，决定如何以及何时为该变量分配内存地址。C++ 有三种存储类：static、auto 和 dynamic。请注意，存储类一词与 C++ 中的 class 术语无关。有关更多详细信息，请参见静态存储类、auto 存储类和动态存储类。

- 310. 存储函数是用于存储数据以供以后由检索函数读取的函数。

- 311. 流是放置字符（在 ostream 的情况下）或获取字符（在 istream 的情况下）的地方。两个预定义流是 cin 和 cout。

- 312. 流缓冲区是存放写入流中的字符的内存区域。

- 313. string 类定义了一种包含一组字符的对象类型；字符串中的字符可以作为一个单元进行赋值、I/O 和比较。

- 314. stringstream 是一种仅存在于内存中而非附加到输入或输出设备的流。它常用于格式化程序内部将要进一步处理的数据。

- 315. switch 语句实际上相当于一连串的 if/else 语句，但更易于阅读和修改。关键字 switch 后跟一个选择表达式（在括号中），该表达式指定用于选择替代代码段的表达式。要考虑的各种替代方案括在选择表达式后面的一组花括号中。每个替代方案由关键字 case 后跟要匹配的（常量）值和冒号来标记。

- 316. 临时；参见临时变量。

- 317. 临时变量由编译器自动创建，用于特定操作期间，例如带有需要转换为不同类型的参数的函数调用。

- 318. 关键字 **this** 表示编译器在每个（非静态）*成员函数*调用中自动提供的隐藏参数。在任何成员函数执行期间，其值为进行成员函数调用的类对象的地址。

- 319. 抛出一个 *异常* 是指导致程序正常流程控制中断，通常是由于错误条件。异常可以通过直接或间接调用抛出该异常的函数的函数中的 *catch* 语句来处理。

- 320. 一个 *标记* 是编译器将其视为独立单元的程序部分。它类似于英语中的单词，而 *语句* 更像是一个句子。例如，string 是一个标记，:, ; 和 ( 也是，而 x = 5; 是一个语句。

- 321. 关键字 **true** 是一个预定义值，表示条件满足的条件表达式的结果。例如，在条件表达式 x < y 中，如果 x 小于 y，则表达式的结果将为 true。

- 322. 关键字 **try** 用于控制可能产生 *异常* 的代码块。如果在该块或该块内的任何函数执行期间发生异常，则将调用随后的 *catch* 语句来处理异常，前提是 catch 语句的规范表明它愿意处理此类异常。

- 323. 对象的 **类型** 是它所属的类。*原生变量* 的类型是 C++ 中预定义的变量类型之一。有关原生类型的详细信息，请参见 *整型变量、浮点型变量*，和 *bool*。

- 324. **类型系统** 是指语言用于决定给定类型的变量如何使用的一组规则。在 C++ 中，这些决定由编译器（*静态类型检查*）作出。这使得防止类型错误比在程序执行期间进行类型检查的语言（*动态类型检查*）更容易。请注意，C++ 同时具有静态类型检查和 *动态类型*。之所以可能，是因为在任何给定情况下可接受的类型集可以在 *编译时* 确定，尽管给定变量的确切类型可能要到 *运行时* 才能得知。

- 325. **未初始化变量** 是指从未被赋予已知值的变量。尝试使用此类变量是一种逻辑错误，可能导致程序表现得非常奇怪。

- 326. **未限定名称** 是对未指定成员变量所属对象的 *成员变量* 的引用。当我们在 *成员函数* 中使用未限定名称时，编译器假设我们所指的对象是调用该成员函数的对象。

- 327. **unsigned char** 是 *整型变量* 的一种。有关详细信息，请参见 *char*。

- 328. **unsigned int** 是 *整型变量* 的一种。有关详细信息，请参见 *int*。

- 329. **unsigned long** 是 *整型变量* 的一种。有关详细信息，请参见 *long*。

- 330. **unsigned short** 是 *整型变量* 的一种。有关详细信息，请参见 *short*。

- 331. **unsigned** 变量是仅表示正值（和 0）的 *整型变量*。有关详细信息，请参见 *char、short、int*，和 *long*。

- 332. 术语 user 在编程中有多种含义。本书中的主要用法是应用程序员；然而，它也可以指库设计师（在短语 user-defined data type 中）甚至最终用户。

- 333. 用户定义的数据类型是由用户定义的类型。在此上下文中，user 是指“使用语言设施来扩展语言中变量类型范围的人”，或库设计师。定义用户定义类型的主要机制是类。

- 334. using 声明告诉编译器将一个或多个名称从特定命名空间导入当前命名空间。这样可以使用这些名称，而无需显式指定它们来源的命名空间。

- 335. 值参数是函数开始执行时创建的具有局部作用域的变量。其初始值设置为调用函数中相应参数的值。更改值参数不会影响调用函数中的任何变量。与引用参数相比。

- 336. 变量是一种编程构造，它使用 RAM 的某一部分来表示我们希望在程序中跟踪的特定数据项。示例包括南瓜的重量或商店库存中的牛奶箱数。

- 337. 向量是一组变量，每个变量都可以通过其在组中的位置来寻址；这些变量中的每个都称为元素。向量有一个名称，就像普通变量一样，但元素没有。相反，每个元素都有一个表示其在向量中位置的索引。

- 338. Vec 与向量完全相同，只不过在允许访问元素之前会检查该元素索引的有效性。

- 339. 将函数声明为虚函数意味着它是具有相同签名并属于通过继承相关联的类的函数集合的成员。作为给定函数调用结果而要执行的实际函数是从此函数集合中根据通过基类指针（或基类引用）引用的对象的实际类型动态（即在运行时）选择的。这是 C++ 动态类型机制，用于实现多态性，这与用于非虚函数的静态类型形成对比，在非虚函数中，要调用的确切函数可以在编译时确定。

- 340. 函数声明中的 void 返回类型说明符表示该函数在执行完毕时不返回任何值。

- 341. 术语 vtable 是 virtual function address table 的缩写。它是存储给定类所有虚函数地址的地方；该类的每个对象都包含该类 vtable 的地址。

- 342. while 语句是一种循环控制语句，只要指定的逻辑表达式为 true，就会导致其受控块被执行。

- 343. 工作类：参见多态对象。

- 344. 年份数是表示两个日期之间年数的整数值。

- 345. 基于零的索引是指从 0 而不是 1 开始对数组或向量的元素进行编号的做法。




- (a) 如同在 C++ 中经常发生的情况一样，此运算符（以及相应的流输入运算符 >>）除了这里定义的含义外，还有其他几乎完全不相关的含义。我只提及此事，以便当你在另一本教科书中遇到这些其他含义时不会太过惊讶。
- (b) 实际上，char 可以大于 8 位。但是，C++ 标准要求其至少为 8 位，并且最常见的编译器和机器确实都有 8 位的 char。
- (c) 事实上，变量可以在任何块中声明，而不仅仅是在函数中。在这种情况下，其作用域从声明点开始，直到其定义所在块的结束。
- (d) 你也可以不带大小说明符地将此类变量声明为 unsigned。
- (e) 请注意，标准并不要求编译器使用 vtable 来实现虚函数。但是，这是实现此类函数的典型方式。

## 技术面试中常见问题

- 在面向对象编程（OOPS）中，解释数据抽象和数据封装的概念。
- 什么是类？它们如何定义？
- 什么是对象？一个类的所有对象之间有什么共同点？
- 列出所有类访问修饰符，并逐一解释。
- C++（面向对象编程）中的向量是什么？如何使用它们？
- C++ 和面向对象编程中的容器是什么？哪些对象可用作容器？
- C++ 和面向对象编程中的迭代器是什么？解释在哪里使用它们。
- 算法命名空间用于什么？
- C++ 和面向对象编程中的枚举是什么？请用示例说明。
- C++ 和 OOPS 中的引用是什么？如何使用它们？
- 请用 C++ 示例解释使用默认参数的规则。
- 你所说的“指向函数的指针”是什么意思？什么是函数指针？
- C++ 中的命名空间是什么？我们如何在 C++ 中使用命名空间？
- C++ 中的异常处理机制是什么？C++ 中的 Try 和 Catch 是什么？
- C++ 中的运算符重载是什么？
- C++ 中的友元函数和友元类是什么？
- C++ 中的构造函数和析构函数是什么？
- 什么是继承？在 C++ 中如何继承一个类？
- 什么是虚函数？为什么需要虚函数？请用示例说明。
- C++ 中的模板是什么？模板如何声明和使用？
- 什么是多态？在 C++ 中如何实现多态？
- C++ 中的标准异常有哪些？
- C++ 中的多重继承是什么？请用示例说明。
- C++ 中 dynamic_cast（动态转换）的意义是什么？
- C++ 中的流是什么？C++ 中的流类型有哪些？
- 可变参数函数是如何实现的？
- C++ 中有哪些格式化输出的方式？
- C++ 中如何进行内存分配和释放？
- C++ 中的拷贝构造函数是什么？请给出示例。
- 在面向对象编程（C++）中，什么是静态绑定和动态绑定？
- C++ 中有哪些不同的函数调用方式？
- 什么是过程式编程？
- 用于控制程序流程的不同结构有哪些？
- 有哪些不同类型的构造函数？
- 为什么析构函数应该是虚函数？拥有虚析构函数的意义是什么？
- C++ 中的函数重载是什么？
- C++（面向对象编程）中的指针是什么？
- 什么是 volatile 变量？请解释 volatile 变量。
- 重载函数和重写函数之间有什么区别？
- 什么是内联函数？何时使用内联函数？
- C++ 中的 mutable 和 const 是什么？
- C++ 中的 'this' 指针（对象）是什么？
- C++ 中的作用域解析运算符是什么？
- C++ 中变量的存储类型有哪些？
- C++ 中的 const 成员函数是什么？
- 请用示例解释 C++ 中的组合。
- 你所说的 C++ 中的“按引用返回”是什么意思？
- C++ 中的静态数据和静态成员函数是什么？
- 什么是纯虚成员函数？
- 什么是预处理器指令？
- 什么是类？
- 什么是对象？
- 对象和类之间有什么区别？
- 类和结构体之间有什么区别？
- 什么是 public、protected 和 private？
- 什么是虚函数？
- 什么是友元函数？
- 什么是作用域解析运算符？
- 你所说的继承是什么意思？
- 什么是抽象？
- 什么是多态？请用示例说明。
- 什么是封装？
- 你所说的数据和函数的绑定是什么意思？
- 什么是函数重载和运算符重载？
- 什么是虚类和友元类？
- 你所说的内联函数是什么意思？
- 你所说的 public、private、protected 和 friendly 是什么意思？
- 对象何时创建，其生命周期是什么？
- 你所说的多重继承和多层继承是什么意思？请区分它们。
- realloc() 和 free 之间有什么区别？
- 什么是模板？
- 面向过程语言和面向对象语言之间的主要区别是什么？
- 什么是 RTTI？
- 什么是泛型函数和泛型类？
- 什么是命名空间？
- 按引用传递和按值传递之间有什么区别？
- 我们为什么使用虚函数？
- 你所说的纯虚函数是什么意思？
- 什么是虚类？
- C++ 是否支持多层继承和多重继承？
- 继承的优点是什么？
- 何时为类分配内存？
- 声明和定义之间有什么区别？
- 什么是虚构造函数/析构函数？
- 在 C++ 中只有虚析构函数，没有虚构造函数。为什么？
- 什么是晚期绑定函数调用和早期绑定函数调用？请区分。
- C++ 中如何进行异常处理？
- 构造函数何时执行？
- 什么是动态多态？
- 编写一个交换整数的宏。

## 参考文献

文本中很少有直接的参考文献，但下面是直接或间接提到的一些书籍和论文的简短列表。

- 1. [Barton, 1994] John J. Barton 和 Lee R. Nackman: *科学与工程 C++*. Addison-Wesley. Reading, Mass. 1994. ISBN 0-201-53393-6.
- 2. [Berg, 1995] William Berg, Marshall Cline, 和 Mike Girou: *从 OS/400 OO 项目中吸取的教训*. CACM. Vol. 38 No. 10. 1995年10月.
- 3. [Booch, 1994] Grady Booch: *面向对象分析与设计*. Benjamin/Cummings. Menlo Park, Calif. 1994. ISBN 0-8053-5340-2.
- 4. [Budge, 1992] Kent Budge, J. S. Perry, 和 A. C. Robinson: *使用 C++ 进行高性能科学计算*. USENIX C++ 会议论文集. Portland, Oregon. 1992年8月.
- 5. [C, 1990] X3 秘书处: *标准 – C 语言*. X3J11/90-013. ISO 标准 ISO/IEC 9899. 计算机和商业设备制造商协会. Washington, DC, USA.
- 6. [C++, 1998] X3 秘书处: *国际标准 – C++ 语言*. X3J16-14882. 信息技术委员会 (NSITC), Washington, DC, USA.
- 7. [Campbell, 1987] Roy Campbell 等: *多处理器操作系统的设计*. USENIX C++ 会议论文集. Santa Fe, New Mexico. 1987年11月.
- 8. [Dahl, 1970] O-J. Dahl, B. Myrhaug, 和 K. Nygaard: *SIMULA 公共基础语言*. 挪威计算中心 S-22. Oslo, Norway. 1970.
- 9. [Dahl, 1972] O-J. Dahl 和 C. A. R. Hoare: *结构化程序设计中的分层程序构造*. Academic Press, New York. 1972.
- 10. [Ellis, 1989] Margaret A. Ellis 和 Bjarne Stroustrup: *带注释的 C++ 参考手册*. Addison-Wesley. Reading, Mass. 1990. ISBN 0-201-51459-1.
- 11. [Gamma, 1995] Erich Gamma 等: *设计模式*. Addison-Wesley. Reading, Mass. 1995. ISBN 0-201-63361-2.
- 12. [Goldberg, 1983] A. Goldberg 和 D. Robson: *SMALLTALK-80 – 语言及其实现*. Addison-Wesley. Reading, Mass. 1983.





- 13. [格里斯沃尔德, 1970] R. E. 格里斯沃尔德 等：《Snobol4 程序设计语言》。普伦蒂斯·霍尔。新泽西州恩格尔伍德克利夫斯。1970年。

- 14. [格里斯沃尔德, 1983] R. E. 格里斯沃尔德和 M. T. 格里斯沃尔德：《ICON 程序设计语言》。普伦蒂斯·霍尔。新泽西州恩格尔伍德克利夫斯。1983年。

- 15. [汉密尔顿, 1993] G. 汉密尔顿和 P. 库吉奥里斯：《Spring 内核：面向对象的微内核》。1993 年夏季 USENIX 会议论文集。USENIX。

- 16. [亨里克松, 1997] Mats 亨里克松和 Erik Nyquist：《工业级 C++：规则与建议》。普伦蒂斯·霍尔。新泽西州恩格尔伍德克利夫斯。1997年。ISBN 0-13-120965-5。

- 17. [伊奇比亚, 1979] Jean D. 伊奇比亚 等：《ADA 程序设计语言设计原理》。SIGPLAN 通告。第 14 卷第 6 期。1979 年 6 月。

- 18. [卡马特, 1993] Yogesh H. 卡马特、Ruth E. 斯米兰和 Jean G. 史密斯：《利用面向对象技术获益》。AT&T 技术期刊。第 72 卷第 5 期。1993 年 9 月/10 月。

- 19. [柯尼汉, 1978] Brian W. 柯尼汉和 Dennis M. 里奇：《C 程序设计语言》。普伦蒂斯·霍尔。新泽西州恩格尔伍德克利夫斯。1978年。

- 20. [柯尼汉, 1988] Brian W. 柯尼汉和 Dennis M. 里奇：《C 程序设计语言（第二版）》。普伦蒂斯·霍尔。新泽西州恩格尔伍德克利夫斯。1988年。ISBN 0-13-110362-8。

- 21. [科尼希, 1989] Andrew 科尼希和 Bjarne 斯特鲁斯特鲁普：《C++：尽可能接近 C，但不过分》。C++ 报告。第 1 卷第 7 期。1989 年 7 月。

- 22. [科尼希, 1997] Andrew 科尼希和 Barbara Moo：《论 C++》。Addison Wesley Longman。马萨诸塞州雷丁。1997年。ISBN 0-201-42339-1。

- 23. [克努斯, 1968] Donald 克努斯：《计算机程序设计艺术》。Addison-Wesley。马萨诸塞州雷丁。

- 24. [利斯科夫, 1979] Barbara 利斯科夫 等：《Clu 参考手册》。MIT/LCS/TR-225。MIT 剑桥，马萨诸塞州。1979年。

- 25. [马丁, 1995] Robert C. 马丁：《使用 Booch 方法设计面向对象 C++ 应用程序》。普伦蒂斯·霍尔。新泽西州恩格尔伍德克利夫斯。1995年。ISBN 0-13-203837-4。

- 26. [奥威尔, 1949] George 奥威尔：《1984》。Secker and Warburg。伦敦。1949年。

- 27. [理查兹, 1980] Martin 理查兹和 Colin Whitby-Stevens：《BCPL——语言及其编译器》。剑桥大学出版社，剑桥，英格兰。1980年。ISBN 0-521-21965-5。

- 28. [罗斯勒, 1984] L. 罗斯勒：《C 的演进——过去与未来》。AT&T 贝尔实验室技术期刊。第 63 卷第 8 期。第 2 部分。1984 年 10 月。

- 29. [罗齐耶, 1988] M. 罗齐耶 等：《CHORUS 分布式操作系统》。计算机系统。第 1 卷第 4 期。1988 年秋季。

- 30. [塞西, 1981] Ravi 塞西：《类型表达式和声明的统一语法》。软件：实践与经验。第 11 卷。1981年。

- 31. [斯坦诺夫, 1994] Alexander 斯坦诺夫和 Meng Lee：《标准模板库》。HP 实验室技术报告 HPL-94-34 (R. 1)。1994 年 8 月。

- 32. [斯特鲁斯特鲁普, 1986] Bjarne 斯特鲁斯特鲁普：《C++ 程序设计语言》。Addison-Wesley。马萨诸塞州雷丁。1986年。ISBN 0-201-12078-X。

- 33. [斯特鲁斯特鲁普, 1987] Bjarne 斯特鲁斯特鲁普和 Jonathan Shapiro：《用于协程风格编程的一组 C 类》。USENIX C++ 会议论文集。新墨西哥州圣达菲。1987 年 11 月。

- 34. [斯特鲁斯特鲁普, 1991] Bjarne 斯特鲁斯特鲁普：《C++ 程序设计语言（第二版）》。Addison-Wesley。马萨诸塞州雷丁。1991年。ISBN 0-201-53992-6。

- 35. [斯特鲁斯特鲁普, 1994] Bjarne 斯特鲁斯特鲁普：《C++ 的设计与演化》。Addison-Wesley。马萨诸塞州雷丁。1994年。ISBN 0-201-54330-3。

- 36. [塔扬, 1983] Robert E. 塔扬：《数据结构与网络算法》。工业与应用数学学会。宾夕法尼亚州费城。1983年。ISBN 0-898-71187-8。

- 37. [Unicode, 1996] Unicode 联盟：《Unicode 标准，版本 2.0》。Addison-Wesley 开发者出版社。马萨诸塞州雷丁。1996年。ISBN 0-201-48345-9。

- 38. [UNIX, 1985] UNIX 分时系统：《程序员手册》。研究版，第十版。AT&T 贝尔实验室，新泽西州默里希尔。1985 年 2 月。

## 索引
- Symbol
- #define, 73

### A
- 抽象类, 17, 491
- 抽象数据类型 (ADT), 6, 193
- 抽象, 6
- 活动记录, 169
- 算法, 3
- 歧义, 429
- 分析, 14
- AND 运算符, 55
- 分析模型, 13
- 参数, 183, 198, 587
- 算术运算, 128
- 数组, 129, 221
- ASCII, 24, 179
- 赋值运算符, 58

### B
- 反斜杠常量, 24
- 后向跳转, 93
- 不良, 603
- 二进制, 343
- 二元运算符, 48
- 绑定, 469
- 位, 62
- 位运算符, 62
- Bool, 127
- 布尔值, 51
- 后测试循环, 109
- 自底向上, 4
- 分支, 92
- Break, 90
- 内置数据类型, 39
- 内置指针, 465
- 内置类型, 371

### C
- 地址调用, 165
- 引用调用, 165
- 值调用, 153
- Case, 89
- 捕获块, 644
- Catch, 644
- 字符常量, 24
- Cin, 511
- 类, 11, 193
- 类模板, 609, 625
- 类类型, 371
- 逗号运算符, 72, 368
- 命令行, 589
- 编译错误, 122
- 编译时绑定, 508
- 编译时错误, 643
- 编译时多态, 7
- 编译时, 129, 470
- 编译器, 158
- 补码形式, 66
- 复合运算符, 58
- 条件运算符, 51, 52
- Const, 74
- 常量成员函数, 274
- 常量指针, 165
- 常量, 23
- 构造函数, 279, 442, 656
- Continue, 99
- 拷贝构造函数, 306, 310
- Cout, 511

### D
- 数据文件, 563
- 数据隐藏, 7
- 数据成员, 194
- 数据源项目, 33
- 数据结构, 297, 302
- 数据类型, 26, 371
- 递减运算符, 58
- 默认参数, 280, 623
- 默认构造函数, 284, 286, 310, 325, 443
- 默认值, 183
- 默认, 89
- 删除运算符, 130, 131
- Delim, 515
- 派生类, 280, 410
- 设计模型, 13
- 析构函数, 328, 442
- 除法运算, 51
- 点运算符, 254
- 双重指针, 138
- Do-while, 94
- 虚拟代码, 399
- 动态绑定, 470
- 动态构造函数, 316
- 动态初始化, 25, 311
- 动态内存分配, 129
- 动态建模, 18
- 动态变量, 131

### E
- 早期绑定, 470, 508
- 跳过空白, 544
- else-if 链, 86
- 封装, 5, 6
- Enum, 75
- 枚举常量, 75
- EOF, 515
- 转义序列, 24
- 异常处理, 643
- 抛出异常, 644
- 异常, 643, 659
- 出口控制循环, 109
- 显式调用, 283
- 显式类型转换, 77
- 表达式, 54, 367
- 提取运算符, 40, 511

### F
- FIFO (先进先出), 302
- 文件, 574
- 浮点常量, 24
- For, 94
- 形参, 198
- 前向跳转, 93
- 友元函数, 254, 310, 358
- 队首, 302
- Fstream, 564
- 函数调用, 8, 370
- 函数多态/重载, 470
- 函数原型, 150
- 函数模板, 609
- 函数, 3, 149
- 功能建模, 18

### G
- 垃圾值, 38
- 泛型数据, 609
- 泛型编程, 609
- 泛型类型, 617
- Getline, 514, 520
- 全局数据, 3
- 全局变量, 117
- 良好, 603
- Goto, 92

### H
- 头文件, 35
- 堆, 325
- Hex, 540
- 层次继承, 393
- 混合继承, 393

### I
- 标识符, 22
- Ifstream, 564
- 实现模型, 14
- 隐式调用, 283
- 隐式类型转换, 77
- 递增运算符, 58
- 继承, 5, 7, 12, 393
- 内联函数, 169
- 内联, 169
- 输入流, 40
- 插入运算符, 511
- 指令, 20
- IOS 类, 512
- IOS, 524
- IOTA, 291
- Istream 类, 512

### K
- 关键字, 22

### L
- 晚期绑定, 470
- 最低有效位 (LSB), 67
- LIFO, 156, 297
- 链表, 634
- 局部变量, 166
- 逻辑错误, 643
- 逻辑运算符, 54
- Long, 27
- 循环, 94
- 循环, 94

### M
- 宏, 170
- Main, 154
- Malloc, 140
- 操纵符, 37, 524
- 掩码参数, 534
- 掩码, 533
- 矩阵, 231
- 成员函数, 215, 358
- 内存, 129
- 消息传递, 8
- 模块化编程, 1, 149
- 最高有效位 (MSB), 67
- 多级继承, 393
- 多重继承, 393, 395, 424
- 多分支, 88

### N
- 命名空间, 35
- 取反运算符, 57
- New, 140, 316
- 节点, 634
- NOT, 57
- 空字符, 232
- Null, 634
- 分子, 51

### O
- 对象, 11
- 对象切割, 498
- 面向对象编程, 5
- Ofstream, 564
- 反码, 66





## O
- OOAD, 17
- 操作数, 48
- 运算符重载, 334, 470
- 普通函数, 491
- 或运算符, 56
- 二元运算符重载, 336
- 重载, 175, 280
- 被重写, 473

## P
- 参数, 158
- 带参数的构造函数, 280, 281, 452
- 成员指针声明符, 140
- 成员指针解引用, 140
- 指针, 338, 437
- 多态, 5, 7, 12, 175, 470
- 弹出, 297
- 已弹出, 156
- 后置递增, 59
- 精度, 526
- 前置递增, 59
- 预处理指令, 29
- 优先级, 343
- 私有继承, 394
- 私有成员, 415
- 私有模式, 398
- 私有, 7, 193, 215, 254
- 过程调用, 3
- 过程式编程, 1, 3
- 过程建模, 18
- 受保护的数据成员, 419
- 受保护继承, 394
- 受保护的, 7, 193, 254
- 原型设计, 150
- 公有继承, 394
- 公有成员, 142
- 公有, 193, 215, 254, 416
- 纯虚函数, 485, 486
- 压入, 297
- 已压入, 156
- Put 方法, 518
- 回退, 515

## Q
- 限定符, 27
- 队列, 302

## R
- RAM, 129, 563
- 随机, 512
- 实常量, 24
- 队尾, 302
- 记录, 512
- 递归, 154
- 引用变量, 122
- 引用, 165
- 寄存器, 62
- 关系运算符, 51
- 取余运算符, 49
- 需求模型, 13
- 返回类型, 149
- 返回, 165
- 可重用性, 393
- 面向规则, 16
- 运行时多态, 7
- 运行时, 129
- 运行时绑定, 470

## S
- 作用域解析运算符, 116
- 作用域, 329
- seekg, 581
- seekp, 581
- 自引用类, 638
- 顺序的, 512
- setf, 526, 533
- short, 27
- signed, 27
- 单字符, 24
- 单层继承, 393, 394
- sizeof, 71, 140
- 排序, 223
- 简写赋值运算符, 58
- 栈溢出, 154
- 栈, 297
- 栈帧, 169
- 状态转换图, 18
- 静态分配, 129
- 静态绑定, 470, 508
- 静态数据成员, 271
- 静态变量, 155, 266
- 静态的, 266, 485
- 存储区域, 563
- strcmp, 619
- 流类, 512
- 流, 511
- streambuf, 513
- 流, 511
- 字符串, 232, 512
- 结构, 129
- 结构化编程, 1
- switch 语句, 88
- switch-case 语句, 88
- 符号常量, 33, 73
- 语法错误, 643
- 语法, 103, 338
- 系统建模, 10

## T
- tellg, 581
- 模板, 193, 609
- 三元, 18, 51
- 三元运算符, 52
- 文本模型, 14
- this 指针, 465
- this, 465
- 三叉的, 18
- 抛出, 661
- 已抛出, 649
- 标记, 21
- 自顶向下方法, 3
- 自顶向下设计模型, 1
- 自顶向下编程, 5
- 自顶向下, 4
- try, 644
- 类型说明符, 122

## U
- 一元运算符, 48, 369
- 一元类型, 18
- unsigned, 27
- 展开, 157
- 用户定义函数, 149

## V
- 变量, 25, 129
- VDU, 563
- 虚基类, 436, 512
- 虚基, 436
- 虚构造函数, 485, 504
- 虚析构函数, 485, 504
- 虚函数, 470, 471
- virtual 关键字, 472
- 虚指针, 476
- 虚的, 280, 330, 470
- 可见性模式, 194
- void, 140, 154
- 易失性内存, 563
- VPTR, 476, 478
- VTABLE (虚表), 476, 478

## W
- while, 94
- 空白字符, 234
- 宽度, 524, 526
- 缠绕, 157

## X
- XOR 运算符, 65
- XOR, 161

## ABOUT THE BOOK

本书《面向对象编程 C++ 简化教程》面向编程领域经验较少的学生编写。这是一本入门级教材，在逐步深入面向对象编程的高级主题之前，先帮助读者理解基本概念。所给程序均附有完整解释，其输出结果有助于读者更好地理解其背后的逻辑。

本书语言通俗易懂，具有以下特点：

- 对 OOP 概念的通俗易懂解释。
- C 基本特性概览。
- 超过 700 个详细解释的程序。
- 大量练习。
- 文件处理描述，包含超过 40 个完整解释的程序。
- 标准模板库的详细覆盖。
- 强调 C++ 的新特性。

## ABOUT THE AUTHOR

Hari Mohan Pandey 从隶属于勒克瑙乌塔尔邦技术大学（UP）的比特学院（B.I.T.）获得计算机科学与工程学士学位。他的研究兴趣包括 C、C++、VC++、JAVA、数据结构与算法、计算理论、编译器构造、计算机体系结构和计算机网络等编程语言。他目前担任诺伊达（UP）阿米蒂大学计算机科学与工程系的教职人员。

大学科学出版社
（拉克希米出版私人有限公司的一个品牌）
ISO 9001:2008 认证公司

![](img/c847567204fa5bd1eb37c1263c328704_801_0.png)

