# 编程语言入门指南：C、C++、Scheme、Prolog、C# 和 SOA 编程












![](img/2d62ff58ee858b9744f03ead2bbceaf2_1_0.png)









# 前言

我们都见证了计算机科学及其在众多领域的快速发展，特别是在基于Web的计算（Web 2.0）、云计算、大数据处理和移动计算方面。作为一门科学学科，计算机科学的基础（包括编程语言原理和经典编程语言）是稳定的，不会随技术创新而改变。C、C++、Scheme/LISP和Prolog属于几十年前开发的经典编程语言，至今在理论和实践中仍是最重要的编程语言。然而，围绕这些语言的技术已经发生了变化和改进，为这些语言带来了新的视角和新的应用。例如，C++已扩展以支持泛型类和多线程程序编写。函数式编程原理广泛应用于数据库查询语言以及新的面向对象和面向服务的编程语言，如C#。

本教材面向大二计算机科学和计算机工程专业的学生。假设学生已完成基础计算机科学课程，并学习过C、C++或Java等高级编程语言。

本教材中的大部分内容已用于作者在约翰内斯堡威特沃特斯兰德大学计算机科学学院讲授的“编程语言导论”课程，以及亚利桑那州立大学的计算机科学与工程专业课程。本教材不同于现有的编程语言教材，那些教材要么专注于教授编程范式、原理和语言机制，要么专注于语言结构和编程技能。本教材在两方面都采取了平衡的方法。它教授四种代表四大主要编程范式的编程语言。编程范式、原理和语言机制被用作载体，以连贯的方式促进对四种编程语言的学习。此类编程课程的目标是确保计算机科学学生接触不同的编程范式和语言机制，并在不同的编程语言中获得足够的编程技能和经验，以便他们能够在其他课程中快速使用这些或类似的语言。

尽管存在许多不同的编程范式，但命令式、面向对象、函数式和逻辑编程范式是世界各地计算机科学和计算机工程系广泛教授的四大主要范式。本教材中我们将学习的四种语言是命令式C、面向对象C++、函数式Scheme和逻辑Prolog。课程结束时，学生应当理解：

- 不同层次（词法、语法、上下文和语义）的语言结构，以及命令式、面向对象、函数式和逻辑编程语言的控制结构和执行模型；
- 程序处理（编译与解释）和预处理（宏和内联）；
- 变量的不同方面，包括其类型、作用域、名称、地址、内存位置和值。

编程语言的更具体特征和编程问题将与所选的四种语言结合进行探讨。学生应当理解并能够：

- 编写使用复杂数据类型（包括指针、数组和泛型结构）以及静态和动态内存分配的C程序；
- 应用C++中的面向对象特性，如继承和类层次结构、多态和类型、重载、早期绑定与晚期绑定，以及构造函数、析构函数和静态内存、栈及堆的管理；
- 应用函数式编程的参数传递风格，并编写需要多个函数的Scheme程序；
- 应用逻辑编程的参数传递风格，编写Prolog事实、规则和目标，并使用多个规则解决问题；
- 能够编写需要多个子程序/过程来解决大型编程问题的程序；
- 能够在命令式、面向对象、函数式和逻辑编程语言中编写递归子程序/过程。

本教材在每个新版本中都经过了修订和改进。第二版的主要变化是加入了面向服务架构（SOA）编程。自2003年第一版出版以来，SOA编程已作为一种新的编程范式出现，并展示了其成为主导编程范式的实力。包括HP、IBM、Intel、Microsoft、Oracle、SAP和Sun Microsystems在内的所有主要计算公司都已进入这一新范式，并利用该范式生产软件甚至硬件系统。随着SOA应用部署的增加，对SOA编程技能的需求也在增加。这一新的SOA范式不仅在编程实践中很重要，而且也对编程理论的概念和原理做出了贡献。事实上，SOA编程应用了更高层次的抽象，从而减少了构建大型软件应用所需的技术细节。我们，本书的作者，是SOA编程领域的领先研究者和教育者。新增的C#和SOA编程章节使本教材独具特色，从而可以教授最当代的编程概念和实践。新章节还为教授提供了一个新的可选组成部分，增加了他们为不同课程选择不同内容的灵活性。由于SOA在过去10年中得到了显著发展，本章在第四版中也进行了更新，以包括Silverlight动画、手机应用开发、云计算和大数据处理的介绍。

在第三版中，我们完全重写了第5章。我们还讨论了Prolog在语义网（Web 3.0）中的现代应用，以及其与当前使用的网络语义语言RDF（资源描述框架）和OWL（Web本体语言）的关系。语义网被认为是下一代网络，允许人类和计算机程序浏览和探索网络。在第三版修订版中，本章进一步扩展，包含了云计算和大数据处理的最新计算技术。

自2006年第二版出版以来，第4章（关于Scheme）的编程环境已从DrScheme更改为DrRacket。这一更改不影响教材中的示例。它们都可以在新的DrRacket环境中工作，除了某些记号问题。我们已更新第4章以匹配DrRacket中的更改。

随着并行计算和多线程在软件开发中变得越来越重要，第三版在第3章中新增了关于C++中并行计算和多线程的章节。一个MapReduce示例被用作解释C++中多线程的案例研究。并行计算概念在第4章中也得到强调，其中即时求值和高阶函数Map和Reduce与并行计算相关联。

在第四版中，我们在第1、2、3、4、5和6章中新增了多个章节和许多示例，以解释更难的概念。在第1章中，宏展开和执行得到了更详细的解释，执行顺序在不同编程环境中进行了讨论和展示。在第1.2节中给出了更复杂的语法图示例。在第2章中，第2.5节讨论了结构填充。第2.6节中的文件操作得到了扩展。在第2.7节中给出了更多递归示例。在章末新增了一节，作为一个综合所有内容的案例研究。在第3章中，第3.3节（内存管理）中新增了关于内存泄漏检测的子节。第3.4节（继承）通过新增关于类型转换的子节进行了扩展。新增了关于C++文件操作的章节作为第3.5节。在第4章中，第4.9节中新增了查询语言中过滤的应用。在新版本中，第5章进一步扩展，以包括C#中的Web应用和手机应用开发。它还将讨论扩展到云计算和大数据处理。

在第五版中，全书进行了修改和修订。在第2章中，讨论了更多数据结构，包括双向链表、图和树。第3章（面向对象编程语言C++）得到了显著扩展，以包括继承、类型转换、函数重载和运算符重载，以及C++文件操作。新增了第3.8节案例研究，以汇总本章学习的所有概念和编程机制。在附录B中，新增了关于使用GNU GCC环境和Visual Studio环境编辑和调试程序的教程。

本版教材由六章和三个附录组成。第1章讨论编程范式、原理以及编程语言的共同方面。第2章以C作为命令式编程范式的示例，教授如何编写命令式程序。假设学生对C、C++或Java等高级编程语言有基本了解。第3章将讨论和编程从C扩展到C++。本章侧重于面向对象编程范式的主要特性，包括类组成、动态内存管理和垃圾回收、继承、动态内存分配和释放、晚期绑定、多态和类层次结构。第4章和第5章分别进行重大范式转变，教授函数式编程和逻辑编程。学生不需要具备任何函数式和逻辑编程知识即可从这两章中学习。第6章简要介绍了C#和面向服务的计算范式。关于面向服务的计算范式的完整讨论见作者的另一本书：《面向服务的计算和Web软件集成》。每章末尾都给出了作业、编程练习和项目。带有星号（*）的章节是可选的，如果时间不允许覆盖所有材料，可以跳过。第4章和第5章是自包含的，可以独立教授，或按不同顺序教授。

三个附录为主文本提供补充材料。在附录A中，介绍了基本计算机组成和汇编语言编程。如果学生没有基本的计算机科学背景，应在课堂上讲授该材料。附录B从基本Unix命令开始。如果课堂使用基于Unix的实验室环境，学生可以阅读该附录以开始使用Unix。然后，附录介绍了可用于支持教授四种编程语言的主要编程语言环境，包括用于C和C++的GNU GCC/G++、用于C和C++的Visual Studio、用于Scheme的DrRacket，以及GNU Prolog。附录C给出了文中多处引用的ASCII码表。

本教材由六章组成，可被视为课程的可重新配置组成部分。半学期课程（25–30学时）可以从两到三章中进行教学，而全学期课程可以从本教材中选择四到五章进行教学。第3章（C++）与第2章密切相关。如果将第3章选为课程的组成部分，也应选择第2章或第2章的一部分。其他章节相对独立，可以自由选择以组成课程。

对于半学期课程，合理的课程组合可能包括：（第2、3章）；（第2、3章）；（第1、2、6章）；（第2、3、6章）；（第1、4、5章）；以及（第4、5章）。对于全学期课程，合理的课程组合可能包括：（第1、2、3、4、5章）；（第1、2、3、4、6章）；（第1、2、3、5、6章）；以及（第2、3、4、5、6章）。

我谨感谢所有为本教材的材料和形成做出贡献的人。特别是，我想感谢我的同事威特沃特斯兰德大学的Scott Hazelhurst和Conrad Mueller。




威特沃特斯兰德大学，以及亚利桑那州立大学的理查德·怀特豪斯与我分享了他们的课程材料。这些材料的部分内容用于教授编程语言课程和编写本文。亚利桑那州立大学的托马斯·博伊德、乔·德利伯罗、蕾妮·图班和魏特克·蔡审阅了本文的草稿，并提出了建设性的建议和有用的意见。其他使用本文的教师也给予了我宝贵的反馈和改进建议，包括贾纳卡·巴拉苏里亚、卡尔文·郑、中村睦和王亚林。过去几年，我的助教帮助我准备作业和编程练习，特别感谢鲁本·阿库纳、雷内特·布罗迪、贾斯汀·康弗里、根纳罗·德卢卡、加勒特·古铁雷斯和凯文·廖。

本文在承担完整大学工作量的同时编写和修订。我感谢我的家人。如果没有他们慷慨的支持，允许我利用过去一年的大部分周末来撰写本文，我无法想象自己能够完成这项任务。

虽然我曾在约翰内斯堡威特沃特斯兰德大学和亚利桑那州立大学教授编程语言课程多年，并使用这些材料，但本文是在短时间内编写完成的。其中肯定存在各种错误。如果您能将任何更正、意见或改进建议发送给我，我将不胜感激。我专门用于处理本文反馈的电子邮件地址是 <yinong.chen@asu.edu>。使用本文的教师可以联系作者获取教学支持，包括PowerPoint格式的讲义幻灯片和作业答案。

尹农·陈

2016年12月

# 第1章

# 编程语言的基本原理

虽然存在许多编程语言，但它们之间的差异与自然语言之间的差异相比微不足道。在本章中，我们讨论不同编程语言之间共享的共同方面。这些方面包括：

- 定义计算表达方式的编程范式；
- 编程语言的主要特征及其对用该语言编写的程序性能的影响；
- 编程语言历史和发展的简要回顾；
- 编程语言的词法、语法和语义结构，数据和数据类型，程序处理和预处理，以及程序开发生命周期。

本章结束时，您应该已学会：

- 什么是编程范式；
- 不同编程语言的概览及这些语言的背景知识；
- 编程语言的结构以及编程语言在语法层面如何定义；
- 数据类型，强检查与弱检查；
- 语言特性与性能之间的关系；
- 编程语言的处理和预处理，编译与解释，以及宏、过程和内联过程的不同执行模型；
- 程序开发步骤：需求、规格说明、设计、实现、测试和程序正确性证明。

本章组织如下。第1.1节介绍编程范式、性能、特性和编程语言的发展。第1.2节概述编程语言的结构和设计问题。第1.3节讨论类型系统，包括变量类型、类型等价、类型转换以及编译期间的类型检查。第1.4节介绍编程语言的预处理和处理，包括宏处理、解释和编译。最后，第1.5节讨论程序开发步骤，包括规格说明、测试和正确性证明。

## 1.1 简介

### 1.1.1 编程概念和范式

已发明数百万种编程语言，其中数千种实际在使用。与独立发展和演化的自然语言相比，编程语言之间的相似性远高于自然语言。这是因为

- 不同编程语言共享相同的数学基础（例如，布尔代数、逻辑）；
- 它们提供相似的功能（例如，算术、逻辑运算和文本处理）；
- 它们基于相同类型的硬件和指令集；
- 它们有共同的设计目标：找到对人类使用简单且对硬件执行高效的语言；
- 编程语言设计者共享他们的设计经验。

然而，有些编程语言彼此更相似，而其他编程语言则彼此更不同。根据其相似性或范式，编程语言可以分为不同的类别。在编程语言的定义中，范式是一套表达计算或算法的基本原则、概念和方法。本文将研究的主要范式是命令式、面向对象、函数式和逻辑范式。

命令式（也称为过程式）编程范式通过以分步方式对命名数据进行完全指定和完全控制的操作来表达计算。换句话说，数据或值最初存储在变量（内存位置）中，从内存中取出（读取），在算术逻辑单元（ALU）中进行操作，然后存回相同或不同的变量（内存位置）。最后，变量的值作为输出发送到I/O设备。命令式语言的基础是基于存储程序概念的计算机硬件组织和架构（冯·诺依曼机）。存储程序概念将在下一章中进一步解释。典型的命令式编程语言包括所有汇编语言以及早期的高级语言，如Fortran、Algol、Ada、Pascal和C。

面向对象编程范式基本上与命令式范式相同，只是相关变量和对变量的操作被组织成对象类。可以定义对象中变量和方法（操作）的访问权限，以减少（简化）对象之间的交互。对象被视为程序的主要构建块，支持继承、类层次结构和多态性等语言特性。典型的面向对象编程语言包括Smalltalk、C++、Java和C#。

函数式（也称为应用式）编程范式以数学函数的形式表达计算。由于我们在许多数学课程中以数学函数的形式表达计算，因此函数式编程应该易于理解且简单易用。然而，由于函数式编程与命令式或面向对象编程非常不同，并且大多数程序员最初习惯于在命令式或面向对象范式中编写程序，因此转向函数式编程变得困难。主要区别在于函数式编程语言中没有内存位置的概念。每个函数将多个值作为输入（参数）并产生一个返回值（函数的输出）。返回值不能存储以供以后使用。它必须作为最终输出，或者立即作为另一个函数的参数值来使用。函数式编程是关于定义函数，并将一个或多个函数的返回值组织为另一个函数的参数。函数式编程语言主要基于λ演算，将在第4章中讨论。典型的函数式编程语言包括ML、SML和Lisp/Scheme。

逻辑（也称为声明式）编程范式以逻辑谓词的形式表达计算。逻辑程序是一组事实、规则和问题。逻辑程序的执行过程是将问题与给定事实和规则库中的每个事实和规则进行比较。如果问题找到匹配项，我们会得到问题的肯定回答。否则，我们会得到问题的否定回答。逻辑编程是关于查找事实、基于事实定义规则以及编写问题来表达我们希望解决的问题。Prolog是唯一重要的逻辑编程语言。

值得注意的是，许多语言属于多个范式。例如，我们可以说C++是一种面向对象编程语言。然而，C++包含C的几乎所有特性，因此也是一种命令式编程语言。我们可以使用C++编写C程序。Java更加面向对象，但仍然包含许多命令式特性。例如，Java的原始类型变量不像其他对象那样从语言堆中获取内存。Lisp包含许多非函数式特性。Scheme可以被视为具有较少非函数式特性的Lisp子集。Prolog的算术操作基于命令式范式。

尽管如此，在接下来的四章中研究示例语言时，我们将关注与范式相关的语言特性。我们将在第2章中研究C的命令式特性，在第3章中研究C++的面向对象特性，并在第4章和第5章中分别研究Scheme的函数式特性和Prolog的逻辑特性。

### 1.1.2 程序性能和编程语言特性

编程语言的特性包括正交性或简单性、可用控制结构、数据类型和数据结构、语法设计、对抽象的支持、表达能力、类型等价以及强类型检查与弱类型检查、异常处理和受限别名。这些特性将在本书其余部分进一步解释。程序的性能，包括可靠性、可读性、可写性、可重用性和效率，很大程度上取决于程序员编写算法和选择数据结构的方式，以及其他实现细节。然而，编程语言的特性对于支持和强制程序员在实现算法和数据结构时使用适当的语言机制至关重要。表1.1显示了语言特性对用该语言编写的程序性能的影响。

| 语言特性 \ 性能 | 效率 | 可读性/可重用性 | 可写性 | 可靠性 |
|---|---|---|---|---|
| 简单性/正交性 | ✓ | ✓ | ✓ | ✓ |
| 控制结构 | ✓ | ✓ | ✓ | ✓ |
| 类型和数据结构 | ✓ | ✓ | ✓ | ✓ |
| 语法设计 | | ✓ | ✓ | ✓ |
| 对抽象的支持 | | ✓ | ✓ | ✓ |
| 表达能力 | | | ✓ | ✓ |
| 强检查 | | | | ✓ |
| 受限别名 | | | | ✓ |
| 异常处理 | | | | ✓ |

表1.1. 语言特性对程序性能的影响。




表格表明，简单性、控制结构、数据类型和数据结构对性能的所有方面都有显著影响。语法设计和对抽象的支持对可读性、可重用性、可写性和可靠性很重要。但是，它们对程序的效率没有显著影响。表达性支持可写性，但可能对程序的可靠性产生负面影响。强类型检查和受限别名会减少编写程序的表达性，但通常被认为能产生更可靠的程序。异常处理防止程序因意外情况和程序中的语义错误而崩溃。本书将讨论所有语言特性。

### 1.1.3 编程语言的发展

编程语言的发展受到硬件发展、编译器技术发展以及用户在可靠性、可读性、可写性、可重用性和效率方面编写高性能程序的需求的影响。硬件和编译器的限制迫使早期编程语言接近机器语言。机器语言是计算机的本机语言，也是人类用来与计算机通信的第一代编程语言。

机器语言由纯二进制数字指令组成，人类难以记忆。编程语言发展的下一步是使用助记符，允许使用某些符号来表示常用的比特模式。广泛使用助记符的机器语言称为**汇编语言**。汇编语言通常允许简单变量、跳转到标签地址、不同寻址方式以及表示若干指令的宏。**汇编器**用于将汇编语言程序翻译成机器语言程序。汇编器的典型工作是将助记符号翻译成相应的二进制数字，用寄存器编号或内存位置替换变量，并根据程序中标签的位置计算分支指令的目标地址。

本文将重点介绍命令式、面向对象、函数式和逻辑范式中的高级编程语言。

第一种高级编程语言可以追溯到1946年德国康拉德·楚塞的Plankalkül编程系统。楚塞在20世纪30年代末和40年代初开发了他的Z系列机器Z1、Z2、Z3和Z4，Plankalkül系统是在苏黎世ETH（Eidgenössisch Technische Hochschule）的Z4机器上开发的，楚塞利用它设计了一个下棋程序。

第一种实际用于电子计算设备的高级编程语言开发于1949年。该语言名为Short Code。该语言没有专门设计的编译器，用该语言编写的程序必须手动编译成机器码。

编译器的发明归功于**格蕾丝·霍珀**，她于1951年设计了第一个广为人知的编译器，名为**A0**。

第一个原始编译器名为Autocoder，由Alick E. Glennie于1952年编写。它将以符号语句编写的Autocode程序翻译成Manchester Mark I计算机的机器语言。Autocode可以处理单字母标识符和简单公式。

第一种广泛使用的语言Fortran（FORMula TRANslating）由IBM约翰·巴库斯领导的团队在1954年至1957年间开发。巴库斯还是运行第一个Fortran编译器的IBM 704的系统联合设计师。巴库斯后来参与了Algol语言和Backus-Naur范式（BNF）的开发。BNF是一种用于定义编程语言语法的正式表示法。Fortran II于1958年推出。Fortran III于1958年底推出，但从未公开发布。Fortran的后续版本包括1966年的ASA Fortran 66（Fortran IV）、1978年的ANSI Fortran 77（Fortran V）、1991年的ISO Fortran 90和1997年的ISO Fortran 95。与汇编语言不同，早期的Fortran版本允许不同类型的变量（实型、整型、数组），支持过程调用，并包含简单的控制结构。

在结构化编程概念出现之前，用编程语言编写的程序的特征被称为意大利面条式编程或单体式编程。结构化编程是一种以模块层次结构组织程序的技术。每个模块有一个入口和一个出口点。控制通过结构向下传递，没有无条件分支（例如，goto语句）到结构的更高级别。只使用了三种类型的控制结构：顺序、条件分支和迭代。

基于Fortran I的经验，Algol 58于1958年宣布。两年后，第一个块结构语言Algol 60被引入。该语言在1963年和1968年进行了修订。埃兹赫尔·迪杰斯特拉因设计第一个Algol 60编译器而受到赞誉。他因引入结构化编程并从编程中废除goto语句而闻名。

Pascal语言植根于Algol，由尼克劳斯·维尔特在1968年至1970年间开发。他进一步开发了Modula作为Pascal的继任者，时间为1977年，随后是1980年的Modula-2和1988年的Oberon。Oberon语言具有类似Pascal的语法，但是强类型的。它还提供了支持面向对象编程的类型扩展（继承）。在Oberon-2中，引入了类型绑定过程（类似于面向对象编程语言中的方法）。

C编程语言由丹尼斯·里奇在DEC于1969年至1973年间发明并首次实现，作为新兴Unix操作系统的系统实现语言。它很快成为当时乃至今天的主导语言之一。C的前身是马丁·理查兹于1967年开发的无类型语言BCPL（Basic Combined Programming Language），随后是肯·汤普逊于1969年开发的B语言。C具有弱类型检查结构，以允许更高级别的编程灵活性。

面向对象（OO）编程概念最初在Simula语言中引入和实现，该语言由奥勒-约翰·达尔和克里斯汀·纽高德在1962年至1967年间于挪威计算中心（NCC）设计。原始版本Simula I被设计为离散事件仿真语言。然而，其修订版Simula 67是一门全功能的通用编程语言。尽管Simula从未广泛使用，但该语言对现代编程范式具有高度影响力。它引入了类和对象、继承以及晚期绑定等重要的面向对象概念。

Simula的面向对象继任者之一是Smalltalk，由艾伦·凯领导在Xerox PARC设计。开发的版本包括Smalltalk-72、Smalltalk-74、Smalltalk-76和Smalltalk-80。Smalltalk还从Lisp继承了函数式编程特性。

基于Simula 67和C，比亚尼·斯特劳斯特鲁普于1980年在贝尔实验室开发了一种名为“C with classes”的语言，随后于1983年修订并重命名为C++。C++被认为是更好的C（例如，具有强类型检查），此外还支持从Simula 67继承的数据抽象和面向对象编程。

Java由Sun Microsystems的詹姆斯·高斯林、帕特里克·诺顿、克里斯·沃思、埃德·弗兰克和迈克·谢里丹编写。它最初被称为Oak，随后于1995年公开宣布时重命名为Java。Java的前身是C++和Smalltalk。Java删除了C++中大部分非面向对象的特性，是一种更简单、更好的面向对象编程语言。其两级程序处理概念（即编译为中间字节码，然后使用小型虚拟机解释字节码）使其成为编程Internet应用程序的主导语言。Java仍然



不是纯粹的面向对象编程语言。其原始类型，如整数、浮点数、布尔值等，都不是类，其内存分配来自语言栈而非语言堆。

微软的C#语言最早于2000年6月宣布。该语言源自C++和Java。它被实现为一种没有“原始”类型的完全面向对象语言。C#还强调面向组件编程，这是面向对象编程的一种改进版本。其理念是能够从预制组件中组装软件系统。

函数式编程语言与命令式和面向对象编程语言的发展过程相对独立。第一个也是最重要的函数式编程语言Lisp（LISt Processing的缩写）由约翰·麦卡锡在MIT开发。Lisp最初于1958年发布。随后，Lisp 1于1959年出现，Lisp 1.5于1962年出现，Lisp 2于1966年出现。Lisp专门为人工智能应用而开发，并基于λ演算。它从Fortran继承了代数语法，从信息处理语言（IPL）继承了符号操作。后来设计了几种Lisp方言，例如Scheme、InterLisp、FranzLisp、MacLisp和ZetaLisp。

作为一种Lisp方言，Scheme最初于1975年由G. L. Steele和G. J. Sussman在MIT开发。其后续版本中进行了若干重要改进，包括更好的作用域规则、将过程（函数）作为一等对象、删除循环，以及仅依赖递归过程调用来表达循环。Scheme于1989年由IEEE标准化。

1981年开始着手开发一种通用的Lisp方言，即Common Lisp。Common Lisp旨在与所有现有版本的Lisp方言兼容，并创建一个庞大的商业产品。然而，将Scheme合并到Lisp的尝试失败了，Scheme至今仍是一种独立的Lisp方言。Common Lisp于1992年由IEEE标准化。

除了Lisp，约翰·巴库斯的FP语言也属于最早的函数式编程语言之一。FP并非基于λ演算，而是基于几条组合函数形式的规则。巴库斯认为，λ演算对可计算函数的表达能力远超所需。一套简化的规则集可以做得更好。

与此同时，当FP在美国开发时，ML（元语言）在英国出现。与Lisp一样，ML基于λ演算。然而，Lisp是无类型的（无需声明变量），而ML是强类型的，尽管用户不必声明那些可以由编译器推断确定的变量。

Miranda是一种纯函数式编程语言，由大卫·特纳于1985–1986年在肯特大学开发。Miranda通过禁止修改全局变量来实现引用透明性（无副作用）。它结合了SASL（圣安德鲁斯静态语言）和KRC（肯特递归计算器）的主要特性，并具有与ML类似的强类型。SASL和KRC是特纳分别于1976年在圣安德鲁斯大学和1981年在肯特大学设计的两种早期函数式编程语言。

存在许多基于逻辑的编程语言。例如，ALF（代数逻辑函数语言）是一种集成的函数式和逻辑语言，基于用于逻辑编程的Horn子句，以及用于函数式编程的函数和方程。Gödel是一种强类型逻辑编程语言。其类型系统基于带参数多态的多种逻辑。RELFUN通过使用高阶语法、一等有限域以及非确定性、非基函数的表达式来扩展Horn逻辑，并明确将其与结构区分开来。

逻辑编程语言家族中最重要的成员是基于Horn逻辑的**Prolog**。Prolog于1971年由阿兰·科尔梅劳尔和菲利普·鲁塞尔在艾克斯-马赛大学发明。第一个版本于1972年使用Algol实现。Prolog最初是为自然语言处理而设计的，但已成为人工智能中最广泛使用的语言之一。在最初工作之后，出现了许多实现。早期实现包括**C-Prolog**、**ESLPDPRO**、**Frolic**、LM-Prolog、Open Prolog、SB-Prolog和UPMAIL Tricia Prolog。今天，常用的Prolog包括**AMZI Prolog**、**GNU Prolog**、LPA Prolog、**Quintus Prolog**、SICSTUS Prolog、SNI Prolog和**SWI-Prolog**。

**分布式计算**涉及在多个逻辑或物理处理器或计算机上执行的计算。这些单元相互合作和通信以完成一个完整的应用程序。计算单元可以是组件中的函数（方法）、组件或应用程序。分布式计算范式中需要解决的主要问题是并发性、并发计算、资源共享、同步、消息传递以及分布式单元之间的通信。不同的分布级别会导致不同的变体。**多线程**是一种常见的分布式计算技术，允许同一软件中的不同函数并发执行。如果分布式单元位于对象级别，则这是**分布式OO计算**。一些知名的分布式OO计算框架包括由OMG（对象管理组）开发的CORBA（**公共对象请求代理体系结构**）以及由微软开发的分布式组件对象模型（DCOM）。

**面向服务计算（SOC）**是另一种分布式计算范式。SOC与分布式OO计算在多个方面有所不同：

- SOC强调分布式服务（可能带有服务数据），而非分布式对象；
- SOC明确将开发职责和软件分为服务提供、服务经纪以及通过服务消费构建应用程序；
- SOC支持在（公共或私有）存储库中提供可重用服务，用于匹配、发现和（远程或本地）访问；
- 在SOC中，服务通过与平台无关且与供应商无关的开放标准和协议进行通信。

值得注意的是，许多语言属于多种计算范式；例如，C++是一种OO编程语言。然而，C++还包含C的几乎所有特性。因此，C++也是一种命令式编程语言，我们可以使用C++编写C程序。

Java更多是一种OO语言，也就是说，该语言的设计更加强调面向对象。然而，它仍然包含许多命令式特性；例如，Java的原始类型变量使用值语义，不从语言堆获取内存。

面向服务计算基于面向对象计算。面向服务计算中的主要编程语言（包括Java和C#）可用于面向对象软件开发。

编程语言的最新发展是**可视化/图形化编程**。MIT App Inventor（http://appinventor.mit.edu/）使用拖放式拼图来构建Android平台上的手机应用程序。卡内基梅隆大学的Alice（http://www.alice.org/）是桌面计算机上的3D游戏和电影开发环境。它使用下拉列表让用户逐步选择可用功能。App Inventor和Alice允许初级程序员使用工作流级别的可视化组合来开发复杂应用程序。Intel的物联网服务编排层是一种工作流语言，允许在Intel的物联网平台（如Edison和Galileo）上快速开发物联网（Internet of Things）应用程序（http://01.org.github.io/intel-iot-services-orchestration-layer/）。

微软机器人开发工作室（MRDS）和可视化编程语言（VPL）专门为机器人应用而开发（https://en.wikipedia.org/wiki/Microsoft_Robotics_Developer_Studio）。它们在许多方面都是软件工程、机器人技术和计算机科学教育的里程碑。MRDS VPL是面向服务的；它是可视化且基于工作流的；它是事件驱动的；它支持并行计算；并且它是一个优秀的教育工具，既易于学习又功能强大且表达力丰富。不幸的是，微软在2014年停止了对MRDS VPL的开发和支持，这导致许多学校的课程（包括ASU FSE100课程）在没有进一步支持的情况下继续使用VPL。

为使ASU课程得以继续运行，并帮助其他学校，陈一宁博士、Gennaro De Luca以及ASU物联网与机器人教育实验室的开发团队接受了挑战和责任，于2015年在亚利桑那州立大学开发了一种新的可视化编程环境：ASU VIPLE，即Visual IoT/Robotics Programming Language Environment的缩写。它的设计旨在尽可能支持MRDS VPL支持的所有功能和特性，以便更好地服务于教育和研究领域的MRDS VPL社区。为实现这一目的，VIPLE还保留了类似的用户界面，因此MRDS VPL开发社区可以几乎无需学习成本地使用VIPLE。VIPLE并不取代MRDS VPL。相反，它在多个方面扩展了MRDS VPL的能力。它可以连接到不同的物理机器人，包括LEGO EV3以及基于开放架构处理器的任何机器人。ASU VIPLE软件和文档免费，可从以下网址下载：http://neptune.fulton.asu.edu/WSRepository/VIPLE/

## 1.2 编程语言的结构

本节从四个结构层面（词法、语法、上下文和语义）研究编程语言的结构。

### 1.2.1 词法结构

**词法结构**定义了语言的词汇。词法单元被视为编程语言的构建块。所有编程语言的词法结构都相似，通常包括以下几种单元：

- **标识符**：程序员可以选择的名称，用于表示变量、标签、过程和函数等对象。大多数编程语言要求标识符以字母开头，后面可选地跟随字母、数字和一些特殊字符。
- **关键字**：语言设计者保留的名称，用于形成语言的语法结构。
- **运算符**：用于表示操作的符号。所有通用编程语言都应提供某些最小运算符，例如数学运算符（如+、-、*、/）、关系运算符（如<、<=、==、>、>=）以及逻辑运算符（如AND、OR、NOT等）。
- **分隔符**：用于分隔语言词法或语法单元的符号。空格、逗号、冒号、分号和括号用作分隔符。
- **字面量**：可以赋给不同类型变量的值。例如，整数类型字面量是整数，字符类型字面量是语言字符集中的任何字符，字符串类型字面量是任何字符串。
- **注释**：程序中嵌入的任何解释性文本。注释以特定单词或分隔符开头。当编译器将程序翻译成机器码时，所有注释都将被忽略。





### 1.2.2 句法结构

句法结构定义了使用词法单元构成句子或语句的语法。命令式编程语言通常提供以下几种语句：

- **赋值**：赋值语句将一个字面量值或表达式赋给变量。
- **条件语句**：条件语句测试一个条件，并根据测试结果（真或假）分支到某个语句。典型的条件语句有 if-then、if-then-else 和 switch（case）。
- **循环语句**：循环语句测试一个条件，并根据测试结果（真或假）进入循环体或退出循环。典型的循环语句有 for-loop 和 while-loop。

词法和句法结构的正式定义将在 1.2.5 节中讨论。

### 1.2.3 上下文结构

**上下文结构**（也称为**静态语义**）定义了动态执行前的程序语义。它包括变量声明、初始化和类型检查。

一些命令式语言要求所有变量在上下文层声明时必须初始化，而其他语言则不要求变量在声明时初始化，只要在使用其值之前初始化即可。这意味着初始化可以在上下文层或语义层进行。

上下文结构开始处理程序的含义。在词法上正确的语句在上下文上可能不正确。例如：

```
String str = "Hello";
int i = 0;
int j = i + str;
```

所有声明语句在词法上都是正确的，但最后一条语句在上下文上不正确，因为将整数变量与字符串变量相加没有意义。

关于数据类型、类型检查和类型等价的更多内容将在 1.3 节中讨论。

### 1.2.4 语义结构

**语义结构**描述程序的含义，即程序在执行期间所做的操作。语言的语义通常非常复杂。在大多数命令式语言中，语义结构没有正式定义。通常使用非正式描述来解释每条语句的作用。函数式和逻辑编程语言的语义结构通常基于语言所依赖的数学和逻辑基础来定义。例如，Scheme 过程的含义与 Scheme 所基于的 λ 演算中的 λ 表达式的含义相同，Prolog 子句的含义与 Prolog 所基于的 Horn 逻辑中的子句的含义相同。

### 1.2.5 BNF 表示法

**BNF**（巴科斯-纳尔范式）是一种元语言，可用于定义另一种语言的词法和句法结构。我们不会先学习 BNF 语言，然后再用 BNF 定义一种新语言，而是先用 BNF 定义一种我们熟悉的简化英语语言，然后再从定义本身学习 BNF。

一个简单的英语句子由主语、动词和宾语组成。主语又由可能的一个或多个形容词后跟一个名词组成。宾语具有相同的语法结构。动词和形容词必须来自词汇表。正式地，我们可以这样定义一个简单的英语句子：

```
<sentence> ::= <subject><verb><object>
<subject> ::= <noun> | <article><noun> | <adjective><noun> |
    <article><adjective><noun>
<adjective> ::= <adjective> | <adjective><adjective>
<object> ::= <subject>
<noun> ::= table | horse | computer
<article> ::= the | a
<adjective> ::= big | fast | good | high
<verb> ::= is | makes
```

在定义中，符号 ":=" 表示左侧的名称由右侧的表达式定义。一对尖括号 "<>" 中的名称是**非终结符**，这意味着该名称需要进一步定义。竖线 "|" 表示"或"关系。加粗的名称是**终结符**，这意味着这些名称无需进一步定义。它们构成了语言的词汇表。

我们可以使用句子定义来检查以下句子是否在语法上正确。

- 1. fast high big computer is good table
- 2. the high table is a good table
- 3. a fast table makes the high horse
- 4. the fast big high computer is good
- 5. good table is high
- 6. a table is not a horse
- 7. is fast computer good

第一个句子在语法上是正确的，尽管它不太有意义。句子中的三个形容词是正确的，因为形容词的定义递归地允许在句子的主语和宾语中使用任意数量的形容词。根据定义，第二个和第三个句子也在语法上是正确的。

第四个和第五个句子在语法上不正确，因为句子的宾语中缺少名词。第六个句子不正确，因为"not"不是终结符。最后一个句子不正确，因为定义不允许句子以动词开头。

在对 BNF 有基本了解后，我们可以使用它来定义一种小型编程语言。前五行定义词法结构，其余部分定义语言的句法结构。

```
<letter> ::= a|b|c|d|e|f|g|h|i|j|k|l|m|n|o|p|q|r|s|t|u|v|w|x|y|z
<digit> ::= 0|1|2|3|4|5|6|7|8|9
<symbol> ::= _|.|!|~|?|#|$|%
<char> ::= <letter>|<digit>|<symbol>
<operator> ::= +|-|*|/|%|<|>|==|<=|>=|=>|and|or|not
<identifier> ::= <letter>|<identifier><char>
<number> ::= <digit>|<number><digit>
<item> ::= <identifier>|<number>
<expression> ::= <item> | <expression><operator><expression>
<branch> ::= if <expr> then {<block>} | if <expr> then {<block>} else {<block>}
<switch> ::= switch<expr> {<sbody>}
<sbody> ::= cases | <cases>; default :<block>
<cases> ::= case value :<block> | <cases> ; case<value> :<block>
<loop> ::= while <expr> do {<block>}
<assignment> ::= <identifier> := <expression>;
<statement> ::= <assignment> | <branch> | <loop>
<block> ::= <statement> | <block> ; <statement>
```

现在我们使用定义来检查以下哪些语句在语法上是正确的。

```
sum1 = 0; 1.
while sum1 <= 100 do { 2
sum1 = sum1 + (a1 + a2) * (3b & 4*b); } 3
if sum1 == 120 then 2sum - sum1 else sum2 + sum1; 4
p4#rd_2 = ((1a + a2) * (b3 & b4)) / (c7 - c8); 5
_foo.bar = (a1 + a2 - b3 - b4); 6
(a1 / a2) = (c3 - c4); 7
```

根据该语言的 BNF 定义，语句 1 和 2 是正确的。语句 3 和 4 不正确，因为 3b 和 2sum 既不是可接受的标识符，也不是可接受的表达式。语句 5 不正确。语句 6 不正确，因为标识符必须以字母开头。语句 7 不正确，因为赋值语句的左侧必须是标识符。

### 1.2.6 语法图

BNF 表示法提供了一种定义编程语言词法和句法结构的简洁方式。然而，BNF 表示法，尤其是递归定义，并不总是容易理解。一种图形形式，称为语法图，也称为铁路图，常用于补充 BNF 表示法的可读性。例如，与 BNF 定义对应的标识符和 if-then-else 语句可以使用图 1.1 中的语法图来定义。标识符的语法图要求标识符以字母开头，可以只用一个字母退出，或者遵循循环以包含任意数量的字母、数字或符号。换句话说，要检查标识符的合法性，我们需要沿着箭头遍历语法图，看看是否能找到与给定标识符匹配的路径。例如，我们可以按如下方式验证 len_23 是一个合法的标识符。我们遍历第一个 <letter> 一次，在回溯轨道上遍历第二个 <letter> 两次，遍历 <symbol> 一次，最后遍历 <digit> 两次，然后退出定义。另一方面，如果你尝试验证 23_len 是一个合法的标识符，你将无法找到遍历语法图的路径。

使用图 1.1 中的 if-then-else 语法图，我们可以精确验证给定语句是否是合法的 if-then-else 语句。绕过 else 分支的替代路径表示 else 分支是可选的。请注意，这里的 if-then-else 语句定义与 C 语言中的 if-then-else 语句不同。各种 C 语句的语法图定义可以在第 2 章中找到。





![](img/2d62ff58ee858b9744f03ead2bbceaf2_25_0.png)

图 1.1. 标识符和 if-then-else 语句的定义。

作为另一个示例，图 1.2 显示了一组数据结构的定义，包括值、字符串、数组、布尔值和数字的定义。

在语法图中，我们使用相同的约定：终结符使用粗体文本，非终结符用一对尖括号括起来。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_25_1.png)

图 1.2. 不同数据结构的定义。

## 1.3 数据类型和类型检查

在本节中，我们将探讨数据类型、类型等价性和类型检查，它们是编程语言上下文结构的一部分。

### 1.3.1 数据类型和类型等价性

数据类型由允许的基本值集合以及在这些值上定义的操作来定义。数据类型用于声明变量（例如，整数、实数、整数数组、字符串等）。

类型检查是确保运算符操作数的数据类型合法或等效于合法类型的活动。

现在的问题是，哪些类型是等价的？例如，C 语言中的 int 和 short 类型，以及 int 和 float 类型是否等价？以下操作在 C 中是否合法？

```
int i = 3; short j = 5; float n, k = 3.0;
n = i + j + k;
```

这些问题的答案与编程语言的类型等价策略相关。主要有两种类型等价策略：结构等价性和名称等价性。如果使用结构等价性策略，当两种类型具有相同的值集合（数据范围）和相同的操作时，它们即为等价。该策略遵循存储程序概念，并为程序员操作数据提供最大灵活性。存储程序概念表明，指令和数据以二进制位模式形式存储在计算机内存中，由程序员负责解释位模式的含义。Algol 68、Pascal 和 C 是使用结构等价性策略的语言示例。例如，在以下 C 代码中，定义了类型 salary 和类型 age：

```
typedef integer salary;
typedef integer age;
int i = 0; salary s = 60000; age a = 40;
i = s + a;
```

如果使用结构等价性策略，语句 "i = s + a," 完全合法，因为所有三个变量都属于结构上等价的类型。显然，将年龄值加到工资值上并存入整数类型变量通常没有意义，很可能是编程错误。结构等价性策略假设程序员知道自己在做什么。

另一方面，如果使用名称等价性策略，只有当两种类型具有相同名称时，它们才等价。由于通常没有编程语言允许两个不同的数据类型具有相同的名称，因此该策略不允许一种类型的变量在未进行显式类型转换的情况下用于期望另一种类型变量的位置。如果使用名称等价性策略，则语句 "i = s + a," 是非法的。

Ada、C++ 和 Java 是使用名称等价性策略的语言示例。名称等价性强制执行更严格的约束，通常被认为是确保程序正确性的好方法。

### 1.3.2 类型检查和类型转换

除了类型等价性，类型检查策略是编程语言的另一个重要特征。我们可以模糊地区分强类型语言和弱类型语言。在（真正的）强类型语言中：

- 程序中的每个名称都必须与在编译时已知的单一类型相关联；
- 使用名称等价性；以及
- 每种类型不一致都必须报告。

C++ 和 Java 是强类型语言。函数式编程语言通常是弱类型语言，因为数学函数没有类型。但是，ML 是强类型语言，尽管用户不必声明可以由编译器推断确定的变量。

另一方面，在弱类型语言中：

- 并非每个名称都必须在编译时与单一类型相关联；
- 使用结构等价性；以及
- 子类型的变量是可接受的，并且允许隐式类型转换（称为强制转换）。

如果 T1 的数据集合是 T2 数据集合的子集，且 T1 的操作集合是 T2 操作集合的子集，则类型 T1 被视为 T2 的子类型。例如，整数类型可以被视为浮点类型的子类型。C、Scheme 和 Prolog 是弱类型编程语言。像 BCPL 这样的无类型语言也是弱类型。

如果一种数据类型是另一种类型的子类型，并不意味着这两种类型具有等价或相似的结构。例如，在 32 位计算机中，整数 3 以简单的二进制形式表示，如图 1.3 上半部分所示。另一方面，浮点数通常以三段式格式（IEEE 754 标准）表示，最左边的位表示符号（正或负），接下来的 8 位表示指数，剩余的 23 位表示数字的小数部分，如图 1.3 下半部分所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_27_0.png)

在强类型编程语言中，你仍然可以在单个表达式中使用不同类型的变量。在这种情况下，必须进行显式类型转换。在 C/C++ 中，显式类型转换称为强制类型转换：将目标类型放在括号中，置于具有不兼容类型的变量之前。在以下语句中，使用显式转换将 salary 类型的变量 s 和 age 类型的变量 a 转换为 int 类型：

```
i = (int)s + (int)a;
```

强类型检查用可靠性换取灵活性。它通常被认为是一种好的策略，并被大多数最新的编程语言采用。

### 1.3.3 正交性

正交性一词指的是直线相交成直角或独立随机变量的属性。在编程语言中，正交性是指能够系统地组合各种语言特性的属性。根据特性的组合方式，我们可以区分三种正交性：组合正交性、分类正交性和数量正交性。

组合正交性：如果特性集合 S1 中的一个成员可以与特性集合 S2 中的一个成员组合，那么 S1 中的所有成员都可以与 S2 中的所有成员组合，如图 1.4 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_28_0.png)

图 1.4. 组合正交性。

例如，假设 $S_1$ 是不同种类声明的集合：(1) 普通，(2) 初始化，和 (3) 常量。例如

```
(1) texp i; (2) texp i = 5; (3) const texp i = 5;
```

集合 $S_2$ 是数据类型：boolean、int、float、array。

如果语言是组合正交的，那么我们可以以所有可能的方式自由组合这两组特性：

- 普通 boolean、普通 int、普通 float、普通 array
  (1) boolean b; (2) int i; (3) float f; (4) array a[];
- 初始化 boolean、初始化 int、初始化 float 和初始化 array
  (1) boolean b = true;
  (2) int i = 5;
  (3) float f = 4.5;
  (4) array a[3] = {4, 6, 3};
- 常量 boolean、常量 int、常量 float、常量 array
  (1) const boolean b = true;
  (2) const int i = 5;
  (3) const float f = 7.5;
  (4) const array a[3] = {1, 2, 0};

分类正交性：如果特性集合 $S_1$ 中的一个成员可以与特性集合 $S_2$ 中的一个成员组合，那么 $S_1$ 中的*这个*成员可以与 $S_2$ 中的所有成员组合，如图 1.5 所示。

例如，如果我们知道 int i 是允许的（普通-int 组合），那么根据分类正交性，普通 boolean、普通 int、普通 float 和普通 array 都将被允许，即：

```
(1) boolean b;
(2) int i;
(3) float f;
(4) array a[];
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_28_1.png)

图 1.5. 分类正交性。

但是，由于分类正交性不允许 $S_1$ 的其他成员与 $S_2$ 的成员组合，我们不能得出初始化和常量声明可以应用于 $S_2$ 中数据类型的结论。





排序正交性可以从另一侧来看待。如果集合 S1 的一个成员可以与集合 S2 的一个成员组合，那么 S1 中的所有成员都可以与 S2 的成员组合，如图 1.6 所示。

例如，如果普通声明可以与 int 类型组合，我们得出结论：普通声明、初始化声明和常量声明可以应用于 int 类型。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_29_0.png)

**图 1.6. 排序正交性。**

例如，如果我们知道 const 数组 a 是允许的（常量和数组的组合），根据排序正交性，那么普通数组、初始化数组和常量数组都将被允许：

```
(1) array a[];
(2) array a[3] = {1, 2, 8};
(3) const array a[3] = {1, 2, 8};
```

然而，由于排序正交性不允许 S2 的其他成员与 S1 的成员组合，我们不能得出结论：boolean、int 和 float 类型可以以三种不同的方式声明。

**数量正交性：** 如果特征集 S 的一个成员被允许，那么 S 的零个或多个成员都被允许。例如，如果你可以在特定位置声明变量（在许多语言中，例如 C++ 和 Java，你可以将声明放在程序的任何位置），那么你应该能够在该位置放置零个（无声明）或多个声明。在类定义中，如果你可以定义一个成员，那么你应该被允许定义零个或多个成员。

## 1.4 程序处理与预处理

本节讨论在计算机硬件实际执行用高级编程语言编写的程序之前需要做哪些准备工作。用于执行准备工作的典型技术包括预处理、解释和编译。

### 1.4.1 解释与编译

程序的**解释**是由解释器按顺序一次直接执行一条语句。而**编译**则是在任何语句执行之前，先将程序的所有语句翻译成汇编语言或机器码。编译器不执行程序，我们需要一个单独的加载器将程序加载到执行环境（硬件或模拟硬件的运行时系统）中。编译器允许程序模块分别编译。链接器可用于将分别编译的机器码合并为一个机器码程序，然后再将程序加载到执行环境中。图 1.7 显示了使用编译的程序的典型处理阶段。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_30_0.png)

**图 1.7. 基于编译的程序处理。**

解释的优点是，在程序开发周期中节省了单独的程序处理阶段（编译）。此功能允许在不停止系统的情况下更新程序。解释器可以立即准确地定位任何错误。然而，解释的执行速度比编译后执行机器码要慢。对于用非常高级语言编写的程序，解释也更加困难。

为了兼顾编译和解释的优点，Java 为程序处理提供了一种组合解决方案。如图 1.8 所示，Java 源程序首先由编译器翻译成一种类似汇编语言的中间代码，称为字节码。然后，字节码由名为 Java 虚拟机（JVM）的解释器进行解释。使用中间代码的优点是，编译器将独立于程序执行所在的机器。因此，只需为在任何机器上运行的所有 Java 程序编写一个编译器。另一个优点是，字节码是一种易于解释的低级语言。因此，JVM 足够小，可以集成到 Internet 浏览器中。换句话说，Java 字节码程序可以通过 Internet 传输并在客户端浏览器中执行。这种能力使 Java 成为 Internet 应用程序开发和实现的主导语言。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_30_1.png)

**图 1.8. Java 处理环境。**

Microsoft 的 Visual Studio 将 Java 环境的编译和解释处理扩展为一个两步编译过程。如图 1.9 所示，在第一步编译中，高级语言程序被编译为一种称为中间语言（IL）的低级语言。IL 在外观上类似于汇编语言。IL 程序由公共语言运行时（CLR）管理和执行。类似于 Java 的字节码，IL 的目的是使 CLR 独立于高级编程语言。与 JVM 相比，CLR 具有更丰富的类型系统，这使得它可以支持多种不同的编程语言，而不仅仅是像 JVM 上那样只支持一种语言。在类型系统的基础上，几乎任何编程语言（例如 X）都可以轻松集成到系统中。我们需要做的就是编写一个编译器，将 X 语言的程序翻译成 IL。在 IL 程序可以执行之前，必须将其翻译为程序执行所在处理器的机器码（指令）。翻译工作由嵌入 CLR 的即时（JIT）编译器完成。JIT 编译器采用按需编译策略，并在每个方法首次调用时为内部数据结构动态分配内存块。换句话说，JIT 编译介于完全编译和逐条语句解释之间。

与 Java 环境不同，Visual Studio 是与语言无关的。虽然 C# 被视为其旗舰，但 Visual Studio 并非为特定语言设计。开发人员可以自由使用环境的公共库和功能，同时使用他们选择的语言编写高级应用程序。

### 1.4.2 预处理：宏与内联

许多编程语言允许程序员编写宏或内联过程，这些宏或内联过程在保持程序结构和可读性的同时保留效率。程序预处理的目的是支持宏和内联过程。预处理阶段在代码翻译为汇编语言或机器码之前。预处理器通常是编译器的一部分。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_31_0.png)

**图 1.9. Microsoft Visual Studio .NET 编程环境。**

在不同的编程语言中，宏可以以不同的方式定义。在 Scheme 中，我们可以通过在过程定义的开头添加关键字 macro 来引入宏。在 C/C++ 中，宏是通过一种不同于过程定义的结构引入的：

```
#define name body
```

`#define` 构造将 `body` 部分中的代码与 `name` 部分的标识符关联起来。body 可以是一个简单的表达式，也可以是相当复杂的类过程代码，其中允许参数传递。例如：

```
#define MAXVAL 100
#define QUADFN(a,b) a*a + b*b - 2*a*b
...
x = MAXVAL + QUADFN(5, 16);
y = MAXVAL - QUADFN(1, 3);
```

最后两条语句将由宏预处理器替换为：

```
x = 100 + 5*5 + 16*16 - 2*5*16;
y = 100 - 1*1 + 3*3 - 2*1*3;
```

其中 MAXVAL 被替换为 100，QUADFN (5, 16) 被替换为 a*a + b*b - 2*a*b，并进行参数传递：在两条语句中，a 分别被赋值为 5 和 1，b 分别被赋值为 16 和 3。

宏比过程调用更高效，因为宏的 body 部分会被复制到调用宏的语句中。不需要更改控制流。此过程也称为内联。另一方面，如果宏被实现为过程/函数：

```
#define MAXVAL 100
int QUADFN(a,b) { return a*a + b*b - 2*a*b; }
...
x = MAXVAL + QUADFN(5,16);
y = MAXVAL - QUADFN(1,3);
```

过程会导致控制流更改，通常需要将处理器环境（包括寄存器和程序计数器（返回地址））保存到堆栈上。此过程有时称为外联。显然，内联比外联高效得多。

宏预处理是一种非常简单直接的替换，用宏体替换宏名。程序员有责任确保这种简单的替换能产生正确的代码。稍有疏忽就可能导致编程错误。例如，如果我们想定义一个宏来获取变量的绝对值，我们在 C 中编写以下宏：

```
#define abs(a) ((a<0) ? -a : a)
```

其中 C 语句 ((a<0) ? -a : a) 在 a<0 时返回 -a；否则返回 a。

这个绝对值函数的宏定义看起来是正确的，但实际上不是。例如，如果我们在以下语句中调用该宏：

```
j = abs(2+5); // we expect 7 to be assigned to j.
```

该语句确实会产生正确的结果。但是，如果我们在以下语句中调用该宏：

```
j = abs(2-5); // we expect +3 to be assigned to j.
```

该语句会产生错误的结果。原因是宏处理器会将 "abs (2-5)" 替换为 "((a<0) ? -a : a)"，然后将参数 "a" 替换为 "2-5"，从而得到以下语句：

```
j = ((2-5 < 0) ? -2-5 : 2-5);
```

由于 (2-5 < 0) 为真，该语句将产生 -2-5 = -7 的结果，并将其赋值给变量 j。显然，这个结果是不正确的，因为我们期望 +3 被赋值给 j。

再看一个例子。如果我们编写一条语句：

```
j = abs(-2-5);
```

宏处理器会将 "abs (-2-5)" 替换为 "((a<0) ? -a : a)"，然后将参数 "a" 替换为 "-2-5"，从而得到以下语句：

```
j = ((-2-5 < 0) ? --2-5 : -2-5);
```

预处理后的语句中的 "--2" 可能导致编译器错误。

这个 abs(a) 宏的问题是，我们期望替换 a 的表达式是一个单元。在执行 -a 之前，应先完成单元内的所有操作。编写函数或过程时就是这种情况。然而，宏替换不能保证这种操作顺序，程序员必须理解其中的区别。abs(a) 宏的正确版本是：

```
#define abs(a) ((a<0) ? -(a) : a) // correct version of abs(a) macro
```





将“a”放在一对括号中，可保证在执行 -a 之前完成 a 内部的操作。

由于简单文本替换的特性，宏可能会导致副作用。副作用是对状态的意外或不希望的修改。当我们使用全局变量在调用过程和被调用过程之间传递值时，被调用过程中对全局变量的修改即为副作用。

接下来，检查前面讨论过的正确定义的 abs(a) 宏中的副作用。如果在以下代码中调用该宏：

```
i = 3;
j = abs(++i); // we expect 4 to be assigned to j.
```

根据宏的预处理方式，宏处理器将生成以下代码：

```
i = 3;
j = ((++i < 0) ? -(++i) : ++i);
```

执行第二条语句时，变量 i 将被递增两次。根据表达式 ++i 的定义，每次访问变量 i 之前都会递增 i。C/C++ 中还有另一个类似的表达式：i++，它在每次访问变量 i 之后递增 i。同样，C/C++ 还有 --i 和 i-- 等表达式。

在前面的语句中，变量 i 将被访问两次：第一次是在评估 (++i < 0) 时，第二次是在条件被评估为 false 后访问第二个 ++i。结果，变量 j 将被赋值为 5，而不是 4。

宏可以用于将一段汇编语言代码内联到高级语言程序中。例如：

```
#define PORTIO _asm \
{
   _asm mov al, 2 \
   _asm mov dx, 0xD007 \
   _asm out al, dx \
}
```

反斜杠 \ 表示在执行宏替换时没有换行。当我们在程序中对 PORTIO 进行宏调用时，该宏调用将被替换为：

```
__asm ( _asm mov al, 2 _asm mov dx, 0xD007 _asm out al, dx )
```

其中 __asm 是 C/C++ 中用于汇编指令的关键字。如果编译器正在将程序翻译成汇编代码，则不需要对以 __asm 开头的行做任何处理。如果编译器正在将程序翻译成机器代码，编译器将调用汇编器将该行翻译成机器代码。

对于宏的执行，不同的运行时（执行引擎）可能以不同顺序处理翻译后的代码。例如，我们考虑以下代码，它包含两对函数和宏。

```
/* Side effect, Macro versus Function */
#include <stdio.h>
#pragma warning(disable : 4996) // comment out if not in Visual Studio
#define mac1(a,b) a*a + b*b - 2*a*b
#define mac2(a,b) a*a*a + b*b*b - 2*a*b
int func1(int a, int b) { return (a*a + b*b - 2 * a*b); }
int func2(int a, int b) { return (a*a*a + b*b*b - 2 * a*b); }
main() {
int a, b, i, j, fncout, macout;
printf("Please enter two integers\\n");
scanf("%d%d", &a, &b);
i = a;
j = b;
fncout = func1(++i, ++j);
printf("i = %d\\tj = %d\\n", i, j);
i = a;
j = b;
macout = mac1(++i, ++j);
printf("i = %d\\tj = %d\\n", i, j);
printf("fncout1 = %d\\tmacout1 = %d\\n\\n", fncout, macout);
i = a;
j = b;
fncout = func2(++i, ++j);
printf("i = %d\\tj = %d\\n", i, j);
i = a;
j = b;
macout = mac2(++i, ++j);
printf("i = %d\\tj = %d\\n", i, j);
printf("fncout2 = %d\\tmacout2 = %d\\n", fncout, macout);
}
```

每一对（mac1, func1）和（mac2, func2）都应该实现相同的功能并给出相同的输出。如果在 Visual Studio 2013 上运行该代码，输出如下：

```
Please enter two integers
5
6
i = 6   j = 7
i = 8   j = 9
fncout1 = 1   macout1 = 1

i = 6   j = 7
i = 9   j = 10
fncout2 = 475   macout2 = 1549
```

这些输出是如何生成的？我们将手动跟踪执行过程。宏替换后，两个宏调用将分别被以下语句替换：

- macout = mac1(++i, ++j);-> macout = ++i*++i++ + ++j*++j - 2*++i*++j;
- macout = mac2(++i, ++j);-> macout = ++i*++i*++i + ++j*++j*++j - 2*++i*++j;

在 Visual Studio 中，执行顺序是先对所有一元运算（++）按其出现顺序进行处理，然后再进行任何算术计算。

对于 func1 和 mac1，计算分别如下：

```
func1: 6*6 + 7*7 - 2*6*7 = 36 + 49 - 84 = 1
mac1: 8*8 + 9*9 - 2*8*9 = 64 + 81 - 144 = 1
```

在本示例中，func1 和 mac1 巡合生成了相同的结果。这纯属巧合。对于 func2 和 mac2，计算如下，生成了不同的结果：

```
func2: 6*6*6 + 7*7*7 - 2*6*7 = 216 + 343 - 84 = 475
mac2: 9*9*9 + 10*10*10 - 2*9*10 = 729 + 1000 - 180 = 1549
```

现在，我们在 GNU GCC 上运行相同的代码。生成以下结果：

```
5
6
i = 6   j = 7
i = 8   j = 9
fncout1 = 1   macout1 = -31

i = 6   j = 7
i = 9   j = 10
fncout2 = 475   macout2 = 788
```

可以观察到，函数实现生成的结果与在 Visual Studio 上生成的结果相同。然而，GCC 上宏的输出与 Visual Studio 上完全不同。原因是 GCC 使用不同的求值顺序。现在我们解释 macout1 = -31 和 macout2 = 788 是如何生成的。

GCC 为每个运算符的操作数成对计算一元运算，并使操作中的同一变量具有相同的值。

对于 mac1: macout = ++i*++i + ++j*++j - 2*++i*++j; 宏的求值过程如下：

```
mac1: 7*7 + 8*8 - (2*8)*9 = 49 + 64 - 144 = -31
```

其中第一对变量 ++i 的值为 7，第二对变量 ++i 的值为 8。然后，2 和 ++i 将形成一对，得到 (2*8)，其结果再与最后一个 ++i 形成一对，得到的值为 9。

对于 mac2: macout = ++i*++i*++i + ++j*++j*++j - 2*++i*++j; 宏的求值过程如下：

```
mac2: (7*7)*8 + (8*8)*9 - (2*9)*10 = 392 + 576 - 180 = 788
```

请注意，当存在副作用时（例如，使用 ++i 作为输入），宏会生成不同的值。如果不涉及副作用，宏应生成与其函数实现相同的结果，并且宏在不同执行环境下运行应生成相同的结果。

本次讨论表明，宏与过程和函数相似，但又有所不同，编写宏（确保正确性）和使用宏（理解可能的副作用）都可能很困难且具有挑战性。我们能否以编写和使用过程与函数（获得同样的简洁性）完全相同的方式来编写和使用宏（获得更好的效率）？为此已做出努力，并且我们正在取得良好进展。如前所述，在 Scheme 中，我们可以以编写过程的同样方式编写宏。然而，我们仍然不能以使用过程的完全相同方式来使用宏。此问题将在 Scheme 编程章节（第 4 章）中讨论。在 C++ 中，允许使用“内联”过程/函数。只需在过程/函数定义前添加关键字 -inline（在 C 中）和 inline（在 C++ 中）即可。例如：

```
__inline int sum(int i, int j) {
    return i + j;
}
```

然而，内联过程/函数与宏略有不同。宏调用始终会在预处理阶段被宏定义的主体替换。宏处理器不会检查定义的语法和语义。另一方面，对于内联过程/函数调用，编译器（而不是预处理器）会尝试用其主体替换调用。有两种可能性：如果过程/函数足够简单，编译器可以进行替换并保证替换的正确性；也就是说，内联代码必须以与普通过程/函数调用完全相同的方式工作。如果过程的主体太复杂（例如，使用许多变量和复杂表达式），编译器将不执行内联。在这种情况下，内联过程将像普通过程一样工作。

Java 有一种名为 final 方法的类似机制。如果方法被声明为 final，则不能在子类中重写。这是因为对 final 方法的调用可能已在编译期间被其主体替换，因此后期绑定无法将调用与子类中重新定义的方法关联起来。

## 1.5 程序开发

本节简要介绍了程序开发过程的主要步骤，包括需求、规格、设计、实现、测试、证明及相关技术。理解这些步骤及其涉及的相关技术极其重要。然而，对这些主题的更详细讨论超出了本文的范围。

### 1.5.1 程序开发过程

程序开发通常经历以下过程：

**需求**是从用户角度对待开发程序功能的非正式描述。通常，需求是非正式的。例如，“我希望程序按递增顺序对所有数字进行排序”是一个非正式需求。

**规格**是从开发者角度对需求的正式或半正式描述。规格描述了在功能级别需要完成什么。正式规格由输入上的一组前置条件和输出上的一组后置条件定义。例如，“对数字进行排序”的正式规格可以定义如下：

输入：(x1, x2, ..., xn)

输入上的前置条件：

(∀xi.) (xi ∈ I) ，其中 I 是所有整数的集合。

输出：(x1i, x2i, ..., xmi)

输出上的后置条件：



(∀xij)(∀xik) ((xij ∈ I ∧ xik ∈ I ∧ j < k) → xij ≤ xik).

The **design** step translates what needs to be done (functional specification) into how to do it (procedural steps or algorithm). For example, devising a sorting algorithm to meet the specification belongs to the design step. An algorithm is usually written in a pseudo language that does not have the mechanical details of a programming language. A **pseudo language** focuses on clear and accurate communication with humans, instead of humans and machines.

The **implementation** step actualizes or instantiates the design step using a real programming language. Writing programs in real programming languages is the main topic of this text and will be discussed in much more detail in the following chapters.

The **testing and correctness proof** step tries to show that the implementation does the work defined in the design step or in the specification step. The development process has to return to the implementation or design steps if the implementation does not meet the requirements of the design or the specification.

The **verification and validation** step tries to show that the implementation meets the specification or the user's requirements. The development has to return to design or specification steps if necessary.

In fact, numerous refined phases and iterations within and between these steps can occur during the entire development cycle.

## 1.5.2 程序测试

In this and the next subsections, we present more details of the testing and correctness proof step, and related techniques in the program development process.

A **test case** is a set of inputs to a program and the expected outputs that the program will produce if the program is correct and the set of inputs is applied to the program. We also use the **input case** to refer to the input part of a test case. **Program testing** is the process of executing a program by applying predesigned test cases with the intention of finding programming errors in a given environment. Testing is related to the environment. For example, assume that your program runs correctly on a GNU GCC C/C++ environment. If you move your program to a Visual Studio C/C++ environment, you need to retest your program because the environment has been changed. **Debugging** is the process of finding the locations and the causes of errors and fixing them.

If a program has a limited number of possible inputs, we could choose all possible inputs as the test cases to test the program. This approach is called **exhaustive testing**. If the outputs are correct for all test cases, we have proved the program's correctness.

However, in many cases, a program can take an unlimited number of inputs, or the number of test cases is too big to conduct exhaustive testing. We have two ways to deal with the problem: use incomplete testing or use a formal method to prove the program's correctness.

If incomplete testing is used, the question is how we should choose (generate) the limited subset of test cases. Functional testing and structural testing are two major approaches used to generate incomplete test cases. In **functional testing**, we try to generate a subset of test cases that can cover (test) all functions or subfunctions of the program under test. Functional testing is also called **black-box testing** because we generate test cases without looking into the structure or source code of the program under test. In **structural testing**, we try to generate a subset of test cases that can cover (test) particular structures of the program under test. For example, we can try to cover all:

- statements in the program,
- branches of the control flow, or
- paths from the program's entry point to the program's exit point.

Structural testing is also called glass-box testing or white-box testing because it requires detailed knowledge of the control structure and the source code of the program under test.

Both functional testing and structural testing can be considered so-called partition testing. Partition testing tries to divide the input domain of the program under test into different groups so that the inputs in the same group are equivalent in terms of their testing capacity. For example, if we are conducting functional testing, we can consider all inputs that will cause the same subfunction to be executed as a group. On the other hand, if we are conducting structural testing, we can consider all inputs that will cause the same program path to be executed as a group. Then, we choose:

- one or several test cases from each group of inputs, and
- one or several inputs on the boundaries between the groups

to test the program. For example, if an integer input is partitioned into two groups—negative and nonnegative—then zero is on the boundary and must be chosen as an input case. Obviously, if the partition is done properly, partition testing will have a fair coverage of all parts of the program under test.

Program testing is a topic that can take an entire semester to study. We do not attempt to teach the complete program testing theory and practice in this section. In the rest of the section, we will use a simple example to illustrate some of the important concepts related to the topic.

Example: The gcd function in the following C program is supposed to find the greatest common divisor of two nonnegative integers.

```
#include <stdio.h>
int gcd (int n0, int m0) { // n0 >= 0 and m0 >= 0 and (n0 != 0 or m0 != 0)
int n, m;
n = n0;
m = m0;
while (n != 0 && n != m) { // (n != 0) AND (n != m)
if (n < m)
m = m - n;
else
n = n - m;
}
return m;
}
main() {
int i, j, k;
scanf("%d\n%d", &i, &j); // input integers i and j from the keyboard
k = gcd(i, j); // call function gcd
printf("%d\n", k); // output the greatest common divisor found
}
```

First, we “randomly” pick out the following test cases to test the program.

| Input (i, j) | Expected Output k | Actual Output k |
|---|---|---|
| (6, 9) | 3 | 3 |
| (10, 5) | 5 | 5 |
| (0, 4) | 4 | 4 |
| (5, 7) | 1 | 1 |
| (8, 29) | 1 | 1 |

We find that the actual output equals the expected output in all these test cases. Now the question is, is this program correct?

As we know, testing can never prove the correctness of a program unless all possible test cases have been used to test the program. However, a set of test cases that can cover different parts of the program can certainly increase the confidence of the correctness of the program.

Now we apply structural testing to generate systematically a better set of test cases. We assume that we aim at covering all the branches in the gcd function. To make sure we cover all branches, we first draw the function's flowchart, as shown in Figure 1.10. A flowchart is an abstraction of a program that outlines the control flows of the program in a graphic form. In the flowchart in Figure 1.10, each branch is marked with a circled number.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_39_0.png)

Figure 1.10. Flowchart of gcd function.

To obtain a good coverage of the branches, we need to analyze the features of the input domain of the program. For the given program, the input domain has the following features:

- The program takes two nonnegative integers as input. The boundary value is 0.
- The branches of the program are controlled by the relative values of a pair of integers. We should consider choosing equal and unequal pairs of numbers.
- The greatest common divisors are related to the divisibility of integers, or the prime and nonprime numbers. We should choose some prime numbers and some nonprime numbers.

On the basis of the analysis, we can choose, for example, these values for both i and j: boundary value 0, two prime numbers 2 and 3, and two nonprime numbers 9 and 10.

The combination of the two inputs generates the following input cases:

```
(0, 0) // This case is not allowed according to the precondition.
(0, 2), (0, 3), (0, 9), (0, 10)
(2, 0), (2, 2), (2, 3), (2, 9), (2, 10)
(3, 0), (3, 2), (3, 3), (3, 9), (3, 10)
(9, 0), (9, 2), (9, 3), (9, 9), (9, 10)
(10, 0), (10, 2), (10, 3), (10, 9), (10, 10)
```

We can apply all these test cases to test the program. We can also reduce the number of test cases by partitioning the input cases into groups: two input cases belong to the same group if they cover the same branches in the same order. Table 1.2 lists the groups, a representative from each group, the expected output of the representative input case, and the branches covered by the groups.

| Groups partitioned | Representative | Expected gcd output | Branches covered |
|---|---|---|---|
| (0, 2),(0, 3),(0, 9),(0, 10) | (0, 2) | 2 | ①⑥⑨⑩ |
| (2, 2),(3, 3), (9, 9),(10, 10) | (2, 2) | 2 | ①②⑦⑧⑩ |
| (2, 0),(3, 0), (9, 0),(10, 0) | (2, 0) | 2 | ①②③④⑤⑩ |
| (2, 3),(2, 9), (3, 10), (9, 10) | (2, 3) | 1 | ①②③④⑤⑥⑦⑧⑨⑩ |
| (2, 10), (3, 9) | (2, 10) | 2 | ①②③④⑤⑥⑦⑩ |
| (3, 2),(9, 2), (10, 3),(10, 9) | (3, 2) | 1 | ①②③④⑤⑥⑦④⑤⑩ |
| (9, 3), (10, 2) | (9, 3) | 3 | ①②③④⑦⑧⑨⑩ |

Table 1.2. Input case partitions and branch coverage.

If we choose the representative input from each group and the expected output as the test cases, we obtain a test case set that can cover all the branches in the flowchart. Applying this set of test cases, we will find that the input case (2, 0) will not be able to produce the expected output. In fact, a dead-looping situation will occur. Thus, we successfully find that the program is incorrect.

## 1.5.3 正确性证明

To prove the correctness of a program, we need to prove that, for all predefined inputs (inputs that meet the preconditions), the program produces correct outputs (outputs that meet the postconditions).

Program proof consists of two steps: partial correctness and termination. A program is partially correct if an input that satisfies the preconditions is applied to the program, and if the program terminates, the output satisfies the postconditions. A program terminates if, for all inputs that meet the preconditions, the program stops in finite execution steps. A program is totally correct (total correctness) if the program is partially correct and the program terminates.

The idea of partial correctness proof is to prove that any input that meets the preconditions at the program entry point will be processed, step by step through the statements between the entry point and the exit point, and the postconditions will be satisfied at the exit point. Obviously, if there is no loop in the program, it is not too hard to do the step-by-step proof. However, if there is a loop in the program, the step-by-step approach will not work. In this case, we need to use the loop invariant technique to derive the condition to be proved through the loop. A loop invariant is a condition that is true in each iteration of the loop. To prove a condition is a loop invariant, we can use mathematical induction. We prove that the condition is true when the control enters the loop for the first time (iteration 1). We assume that the condition is true at iteration k, and prove that the condition will be true at the iteration k+1.




找到能导出后条件的循环不变式是正确性证明中最具挑战性的任务。你必须对问题有深入理解，才能定义一个合适的循环不变式。

如果按照这些指南设计循环，证明终止性就很容易。循环变量：

- 是一个可枚举变量（例如，整数）；
- 具有下界（例如，将大于或等于零）；
- 将严格递减。严格递减意味着循环变量的值必须严格小于上一次迭代中变量的值。“<”关系是严格的，而“<=”不是。

如果不遵循这些指南，即使是对一个简单程序证明终止性也可能会遇到困难。在章末给出的一个练习中，给出了一个非常简单的示例，尝试了许多输入，程序总是停止。然而，到目前为止，还没有人能证明该程序对所有输入都终止。

现在我们将研究上一节中使用过的一个类似示例，以说明我们在此讨论的证明概念。该程序以伪代码给出。由于我们不需要实际执行程序，因此不必使用真实的编程语言来给出程序。

```
gcd (n0, m0)
// precondition: (n0≥ 0 ∧ m0≥ 0) ∧ (n0≠ 0 ∨ m0≠ 0) ∧ (n0, m0 are integer)
n = n0;
m = m0;
while n ≠ 0 do
// loop invariant: (n ≥ m ≥ 0) ∧ (n ≠ 0 ∨ m ≠ 0) ∧
// max{u: u|n and u|m} = max{u: u|n0 and u|m0}
    if n ≤ m
    then m = m - n
    else swap(n, m)
output(m)
// postconditions: m = max{u: u|n0 and u|m0}
```

要证明部分正确性，我们需要证明，对于满足前条件的任何整数对 (n0, m0)，循环不变式在循环的每次迭代中都为真。当控制流完成循环的所有迭代并到达程序退出点时，后条件将为真。如所讨论，找到循环不变式是最困难的部分。现在我们已给出应作为循环不变式的条件，只需证明该条件确实是循环不变式即可。给定的条件是：

```
(n ≥ m ≥ 0) ∧ (n ≠ 0 ∨ m ≠ 0) ∧
max{u: u|n and u|m} = max{u: u|n0 and u|m0}
```

我们需要证明它是循环不变式。我们可以使用数学归纳法按以下步骤证明：

- 1. 证明在第 1 次迭代时条件为真：这很明显。
- 2. 假设在第 k 次迭代时条件为真。
- 3. 证明在第 k+1 次迭代时条件为真。

由于每次迭代中进行的转换是：

```
gcd(n, m) => gcd(n, m - n), or
gcd(n, m) => gcd(m, n)
```

根据数学事实：

```
gcd(n, m) = gcd(n, m - n), and
gcd(n, m) = gcd(m, n)
```

因此，从第 k 次迭代到第 k+1 次迭代，该条件将保持为真。因此，我们已证明该条件是循环不变式。

接下来，我们需要证明循环不变式能导出后条件。从程序中可以轻易看出，如果控制流离开循环时循环不变式为真，那么后条件确实将为真。因此，我们已证明程序的部分正确性。

要证明程序终止，我们可以使用以下事实：

- (1) 循环变量是 (n, m)。循环变量是可枚举的。

- (2) 如果我们考虑字典序，即：

```
(n, m) > (n, m - n), if n >= m // e.g. (3, 6) > (3, 3) in dictionary order
(n, m) > (m, n), if n > m. // (6, 3) > (3, 6) in dictionary order
```

我们可以看到，基于字典序，循环变量 (n, m) 存在严格递减序。

- (3) (n, m) 可以取的值存在下界，即 (0, 0)。

由于循环变量 (n, m) 是可枚举的，它严格递减，并且存在下界 (0, 0)；循环必须终止。

在章末给出的一个练习中，建议了 gcd 程序的一个变体。尝试证明其部分正确性和终止性。

## 1.6 总结

在本章中，我们在 1.1 节中介绍了四种主要编程范式的概念：命令式、面向对象、函数式和逻辑式。我们探讨了语言特性对用该语言编写的程序性能的影响。我们简要讨论了语言的发展以及不同语言之间的关系。然后，我们在 1.2 节中讨论了程序在四个层面的结构：词法、语法、上下文和语义。我们通过引入 BNF 表示法和语法图，说明了词法和语法层面的讨论。我们使用 BNF 表示法定义了一种简单编程语言的词法和语法结构。在 1.3 节中，我们研究了编程语言中的重要概念，包括数据类型、类型检查、类型等价和类型转换。正交性被用来考察编程语言的规则性和简单性。最后，在 1.4 节中，我们简要讨论了通过编译、解释以及两种技术的结合进行的程序处理。重点是 C/C++ 中的宏和内联过程/函数。我们研究了如何定义和使用宏，以及与普通过程/函数相比，宏的优缺点是什么。1.5 节概述了程序开发过程，并通过示例讨论了编程测试和证明技术。

## 1.7 作业和编程练习

### 1. 选择题。每题只能选一个答案。如果多个答案都可接受，请选择最佳答案。

- 1.1 存储程序概念（冯·诺依曼机）是计算机科学中最基本的概念之一。哪种编程范式最紧密地遵循这一概念？
☐ 命令式   ☐ 面向对象   ☐ 函数式   ☐ 逻辑式

- 1.2 哪种计算范式可以通过描述需求来解决问题，而无需以逐步方式编写代码来解决问题。
☐ 命令式   ☐ 函数式   ☐ 面向对象   ☐ 逻辑式

- 1.3 哪种计算范式强制执行无状态（不允许变量）编程？
☐ 命令式   ☐ 面向对象   ☐ 函数式   ☐ 服务导向式

- 1.4 面向对象计算的一个特征是什么？
☐ 无状态   ☐ 状态封装   ☐ 平台无关   ☐ 无副作用

- 1.5 与 Web 1.0 相比，Web 2.0 的关键功能是什么？
☐ Web 是计算平台   ☐ Web 支持图形显示
☐ Web 支持语义分析   ☐ Web 通过 HTTP 协议访问

- 1.6 由于硬件限制，早期编程语言强调
☐ 效率   ☐ 正交性   ☐ 可靠性   ☐ 可读性

- 1.7 在现代编程语言设计中，通常认为哪个因素更重要？
☐ 可读性   ☐ 可写性   ☐ 效率   ☐ 无

- 1.8 结构化编程的主要思想是
☐ 减少控制结构的类型。   ☐ 增加控制结构的类型。
☐ 使程序执行更快。   ☐ 使用 BNF 定义语法结构。

- 1.9 隐式类型转换通常被称为：
☐ 类型化   ☐ 强制转换   ☐ 强制类型转换   ☐ 范式

- 1.10 在以下伪代码中，哪种编程语言允许混合使用数据类型？
```
int i = 1; char c = 'a'; // declaration and initialization
c = c + i; // execution of an assignment statement
```
☐ Ada   ☐ C   ☐ Java   ☐ 全部

- 1.11 在编程语言结构的各层中，哪一层执行类型检查？
☐ 词法   ☐ 语法   ☐ 上下文   ☐ 语义

- 1.12 以下 BNF 规则集可以生成多少个不同的标识符？
```
<char> ::= a | b | c | ... | x | y | z
<identifier> ::= <char> | <char> <identifier>
```
☐ 0   ☐ 1   ☐ 26   ☐ 超过 26 个

- 1.13 如果一种语言是强类型的，以下哪些陈述是正确的。可多选。
☐ 程序中的每个变量都与一个单一类型相关联。
☐ 变量类型在编译时可以是未知的。
☐ 类型错误始终会被报告。
☐ 自动允许强制转换。

- 1.14 以下哪个命令（结构）在语法图中表现为循环？
☐ if-else    ☐ switch    ☐ for    ☐ while

- 1.15 编程语言的上下文结构定义
☐ 如何从字符形成词法单元。
☐ 如何将词法单元组合成语句。
☐ 编译器将检查的静态语义。
☐ 程序执行时的动态语义。

- 1.16 如果程序在执行时包含除以零的错误，此错误是
☐ 词法错误    ☐ 语法错误    ☐ 上下文错误    ☐ 语义错误

- 1.17 解释执行效率不高的情况是
☐ 源程序很小。
☐ 源程序是用汇编语言编写的。
☐ 源语言和目标语言之间的差异很小。
☐ 使用了多模块编程。

- 1.18 C++ 中内联函数和宏有什么区别？
☐ 两者没有区别。
☐ 内联函数仅适用于 Java。C++ 中没有内联函数。
☐ 内联是对编译器的建议，而宏定义会被强制执行。
☐ 宏定义是对编译器的建议，而内联会被强制执行。

- 1.19 宏处理发生在哪个阶段？
☐ 编辑    ☐ 预处理    ☐ 编译    ☐ 执行

- 1.20 假设一个函数需要 20 行机器代码，并在主程序中被调用 10 次。你可以选择使用函数定义或宏定义来实现它。与函数定义相比，宏定义会导致编译器为整个程序生成
☐ 更长的机器代码但执行时间更短。
☐ 更短的机器代码但执行时间更长。
☐ 长度相同的机器代码，执行时间更短。
☐ 长度相同的机器代码，执行时间更长。

- 2. 比较和对比四种编程范式：命令式、面向对象、函数式和逻辑式。




### 3. 使用图书馆和互联网资源编制编程语言表。表格必须包含第1.1.3节中关于编程语言发展所提及的所有编程语言。表格应包含以下列：

| 编程语言名称 | 语言首次公布年份 | 语言的作者/发明者 | 前身语言 | 编程范式 |
|---|---|---|---|---|
| | | | | |

表格应按年份排序。

### 4. 什么是强类型检查，其优点是什么？列出几种在程序编译中使用近似强类型检查的语言。

### 5. 什么是弱类型检查，其优点是什么？列出几种在程序编译中使用弱类型检查的语言。

### 6. 什么是正交性？组合正交性、分类正交性和数量正交性之间有什么区别？

### 7. 比较C++中的宏和内联函数的异同。哪一种在执行时间上更高效？哪一种对程序员来说更容易编写？

### 8. 比较C++内联函数和Java final方法的异同。

### 9. 哪种类型等价性会导致强类型检查，结构等价性还是名称等价性？请解释你的答案。

### 10. 使用BNF表示法定义一个小型编程语言，该语言应包括变量、数学运算符、数学表达式、条件运算符、条件表达式、赋值语句、循环语句、switch语句和语句块的定义。变量必须以字母开头和结尾（这是一个不寻常的要求）。单个字母是一个有效变量。表达式的定义必须能够处理嵌套表达式，如2*(x + y)和5*( (u + v)*(x - y) )。该语言必须包含以下语句：

- **赋值**：它将（变量或表达式的）值赋给一个变量。例如，x = 2*(y + z)。
- **条件**：if-then和if-then-else。语句中的条件可以简单定义为表达式。
- **for循环**：例如，`for (i = 0; i <10; i=i+1) {a block of statements}`
- **switch**：它必须具有无限数量的case。
- **语句**：语句可以是赋值、条件、for循环或switch语句。
- **块**：一条语句是一个块。根据数量正交性，花括号中零个或多个语句并用“;”分隔也是一个块。例如，i=i+2;是一个块。(i=i+2; for (k=0; k<1; k=k+1) {i=i+1; s=2+1;})也是一个块。

### 11. 以下语法图定义了一种编程语言的标识符，其中alpha是字符“a”到“z”和“A”到“Z”的集合，digit是字符“0”到“9”的集合，下划线是字符“_”。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_47_0.png)

#### 11.1 以下哪些字符串可以被语法图接受（选择所有正确答案）？

- [ ] _FooBar25
- [ ] 2_5fooBar
- [ ] Foo&Bar
- [ ] 12.5
- [ ] Foo2bar

#### 11.2 给出定义始终以alpha集合中的字母开头的标识符的语法图。

#### 11.3 给出与上述问题中的语法图等价的BNF定义。

### 12. 给定以下C程序，回答下列问题。

```c
#define minl(x,y) ((x < y) ? x : y)
#define min 10
#include <stdio.h>
int min2(int x, int y) {
    if (x < y) return x;
    else return y;
}
main() {
    int a, b;
    scanf("%d %d", &a, &b);
    if (b < min) {
        printf("input out of range\n");
    } else {
        a = minl(a, b++);
        printf("a = %d, b = %d\n", a, b);
        a = min2(a, b++);
        printf("a = %d, b = %d\n", a, b);
    }
}
```

#### 12.1 宏处理后语句“a = minl (a, b++);”的精确C代码。

#### 12.2 宏处理后语句“a = min2 (a, b++);”的精确C代码。

#### 12.3 宏处理后语句“if (b < min)”的精确C代码。

#### 12.4 假设输入为60和-30。程序的精确输出是什么？

### 13. 假设一种编程语言有两组特性。$S_1$是三种不同声明的集合：(1)普通，(2)初始化，(3)常量。即，

(1) typ ex i; (2) typ ex i = 5; (3) const typ ex i = 5。$S_2$是数据类型的集合：(a) bool，(b) int，(c) float，(d) array，(e) char。

#### 13.1 如果语言保证图1.5中的分类正交性，并且已知int i是允许的（普通-int组合），列出由分类正交性所暗示的两组特性的允许组合。

#### 13.2 如果语言保证图1.6中的分类正交性，并且已知const array a是允许的（常量-数组组合），列出由分类正交性所暗示的两组特性的允许组合。

#### 13.3 如果语言保证组合正交性，列出两组特性允许的组合。编写一个简单的C程序来练习本问题中的所有声明。程序中声明的每个变量必须至少使用一次。程序的目的是测试C是否支持组合正交性。因此程序不必在语义上有意义。在Visual Studio或GNU GCC上测试程序，并提交一个无语法错误的程序。注意：一个变量只能声明一次。你必须在声明中使用不同的变量名。

### 14. 编程练习。

给出以下简单的C程序。

```c
/* assign1.c is the file name of the program. */
#include <stdio.h> // use C style I/O library function
main () {
    int i = 0, j = 0; // initialization
    printf("Please enter a 5-digit integer \n");
    scanf("%d", &i); // input an integer
    i = i % 10000; // modulo operation
    printf("Please repeat the number you entered\n");
    scanf("%d", &j); // input an integer
    j = j % 10000; // modulo operation
    if (i == j) // conditional statement
        printf("The number you entered is %d\n", i);
    else // else branch
        printf("The numbers you entered are different\n");
}
```

#### 14.1 在开发环境中（例如Visual C++或GNU GCC）输入该程序。将文件另存为assign1.c。如果您不熟悉任何编程环境，请阅读附录B中的第B.2节。

#### 14.2 编译并执行该程序。

#### 14.3 阅读第2章第2.1节。修改给定的程序。将<stdio.h>更改为<iostream>。将printf更改为cout，将scanf更改为cin，等等。将文件另存为assign1.cpp

#### 14.4 编译并执行该程序。

### 15. 大多数高级编程语言都提供宏。宏的主体仅在编译的预处理阶段用于替换宏调用。宏引入了一个“内联”函数，通常比“外联”函数更高效。然而，宏会带来副作用，即对变量的不需要或意外的修改。应谨慎使用宏。以下程序的主要目的是演示函数和宏之间的区别。其他目的包括学习不同的注释编写方式、格式化输入和输出、变量声明和初始化、一元运算++、宏定义/调用、函数定义/调用、if-then-else和循环结构等。请仔细研究以下程序并回答下列问题。

```c
/* The purpose of this program is to compare and contrast a function
to a macro. It shows the side effects of a macro and an incorrect
definition of a macro. The macros/functions abs1(x), abs2(x), and
abs3(x) are supposed to return the absolute value of x. */
#define abs1(a) ((a<0) ? -(a) : (a)) // macro definition
#define abs2(a) ((a<0) ? -a : a) // macro definition
#include <stdio.h>
int abs3(int a) // function definition
{
return ((a<0) ? -(a) : (a)); // --> if(a < 0) return -a else return
a;
}
main()
{
int i1 = 0, i2 = 0, i3 = 0, j1 = 0, j2 = 0, j3 = 0;
printf("Please enter 3 integers\n");
scanf("%d %d %d", &i1, &i2, &i3);
while ((i1 != 123)) {
// 123 is used as sentinel
j1 = abs1(++i1 - 2); // call a macro
j2 = abs2(++i2 - 2); // call a macro
j3 = abs3(++i3 - 2); // call a function
printf("j1 = %d, j2 = %d, j3 = %d\n", j1, j2, j3);
printf("Please enter 3 integers\n");
scanf("%d %d %d", &i1, &i2, &i3);
}
}
```

#### 15.1 手动跟踪（桌面检查）该程序。当应用以下输入集时，程序的输出将是什么？

| i1, i2, i3 | j1, j2, j3 |
|---|---|
| 9, 9, 9 | |
| -5, -5, -5 | |
| 0, 0, 0 | |

#### 15.2 将程序输入到编程环境中，并使用上一问题给出的输入执行该程序。程序的输出是什么？




15.3 解释程序中出现的副作用。

15.4 哪个宏定义不正确？解释你的答案。

15.5 将程序中的宏改为内联函数。

16. 考虑第 1.5.3 节中的 gcd 程序。如果程序中的 else 分支 swap(n, m) 被改为 n = n - m，会发生什么？

16.1 我们还能证明部分正确性吗？

16.2 我们能证明终止性吗？

16.3 编写一个 C 程序来实现原始算法，并找到一组测试用例来测试你的程序。测试用例集必须覆盖程序的分支。

17. 给定以下伪代码算法：

```
termination(n) // precondition: n is any integer
while n != 1 do
    if even(n)
    then n := n/2
    else n := 3n + 1
output(n) // postcondition: n = 1
```

17.1 证明该程序是部分正确的。

17.2 讨论该程序是否终止。

17.3 编写一个 C 程序来实现该算法，生成一组可以覆盖程序所有分支的测试用例，并使用该组测试用例测试程序。

# 第 2 章：命令式编程语言 C/C++

如我们在第 1 章中讨论的，命令式范式以完全指定、完全受控且逐步的方式操作命名数据。它关注如何完成工作，而不是需要完成什么。命令式程序本质上是算法性的：做这个，做那个，然后重复操作 n 次，等等，类似于我们家用电器的说明书。命令式范式与算法性质之间的巧合，使得命令式范式成为所有可能的不同编程方式中最流行的范式。命令式范式的另一大优势是它与计算机的原生语言（冯·诺依曼机）相似，这使得用命令式范式编写的高级语言程序能够高效地翻译和执行。

在本章中，我们学习命令式编程语言 C/C++。我们将更多地关注 C 语言和 C++ 中非面向对象的部分。我们将在下一章学习 C++ 的面向对象部分。

在本章结束时，你应该

- 扎实理解命令式范式；
- 能够运用 C 语言的流程控制结构编写程序；
- 能够解释计算机上 C 程序的执行过程；
- 能够编写包含复杂控制结构的程序，包括条件结构、循环结构、函数调用、参数传递和递归结构；
- 能够编写包含复杂数据类型的程序，包括数组、指针、结构体和结构体集合。

本章的组织如下。第 2.1 节对 C/C++ 进行了快速教程，以便学生可以开始在 C 上进行实验工作。第 2.2 节介绍 C/C++ 控制结构。第 2.3、2.4 和 2.5 节讨论数据声明、作用域和基本数据类型：常量、数组、指针和字符串，以及类型构造，包括枚举类型、联合类型、结构化类型和文件类型。第 2.5 节还展示了使用数组、指针和结构体的几个大型程序示例。第 2.6 节研究 C 语言中的函数、函数调用和参数传递机制。第 2.7 节教授一种独特的技术，用四个简单步骤理解递归并编写递归程序。最后，第 2.8 节简要讨论如何将 C 程序构建为模块，以及如何使用模块形成更大的程序。

命令式编程在很大程度上基于计算机体系结构和汇编语言程序设计。我们将在附录 A 中简要讨论基本计算机体系结构作为背景材料。

## 2.1 C/C++ 入门

在本节中，我们首先介绍如何编写你的第一个 C/C++ 程序以及如何执行输入和输出。你可以在不同的编程环境中开发程序。附录 B 介绍了两种最常用的编程环境——GNU GCC 和 MS Visual Studio。

### 2.1.1 编写你的第一个 C/C++ 程序

C 程序由一个或多个函数组成。有两种函数：

- 内置函数是预先编写并存在于 **库** 中的，例如，输入和输出函数（C 中的 printf、scanf 和 C++ 中的 cin、cout），数学函数（abs、sin、cos、sqrt）；
- 用户定义函数是由程序员编写的。

main() 是所有 C/C++ 程序都必须具有的函数，它是程序的入口点（即，所有程序的执行都从 main 函数的第一条语句开始）。最短、最简单的 C/C++ 程序是：

```
main() { }
```

显然，这个程序什么也不做。通常，main 会包含一些语句并调用其他用户编写或库函数来完成某项工作。例如：

```
/* My first program, file name hello.c
   This program prints "hello world" on the screen */
#include <stdio.h> // the library functions in stdio will be used
main() {
    printf("hello world\n");
}
```

这个简单的 C 程序将调用库函数 printf 来打印

hello world

程序的前两行是注释。C/C++ 中有两种编写注释的方式。多行注释可以用一对 /* 和 */ 引用，而单行注释可以简单地跟在双斜杠 // 之后。

程序的第三行指定将使用哪个库包。在这个程序中，我们使用定义在 stdio 包中的 printf。在打印语句中，"\n" 是“换行”控制符号，它将此输出单独放在一行上。另一个有用的控制符号是 "\t"，用于制表符。

C/C++ 函数可能返回一个值（类似于 Pascal 函数）或不返回任何值（类似于 Pascal 过程）。函数可以接受零个或多个参数。以下是 main 函数的几种形式：

```
main ( ) { ... } // acceptable for C
void main ( ) { ... } // in C++, void must be used.
int main ( ) {... return 0;}
void main (int argc, char *argv [ ]) {...}
```

第一种和第二种形式不要求函数返回值。第三种形式要求函数返回一个整数值。第四种形式不要求返回值，但要求参数输入。

你可能会问，我们如何或为什么需要在执行任何其他语句或函数之前将值传递给将被调用的函数？答案是，`main()` 函数的参数允许它接受命令行输入，用于指定例如数据文件的名称。

例如，如果我们将第一个程序 `hello.c` 编译为可执行代码 `hello.exe`，我们可以通过简单地输入名称 `hello` 并按 `Enter` 键来执行程序。但是，如果我们有一个程序，比如说 `letterReader.exe`，它读取一个文本文件，比如说 `letter.txt`，那么我们需要通过输入以下内容来执行程序：

```
letterReader letter.txt
```

其中，文件名 "letter.txt" 将作为参数传递给程序 `letterReader` 的 main 函数。

与 Java 不同，C/C++ 函数和变量可以存在于任何类或函数之外。这些函数和变量是 **全局**。函数 `main()` 始终是一个全局函数。

### 2.1.2 基本输入和输出函数

通常，C/C++ 中的输入是从文件读取，输出是写入文件。键盘被视为标准输入文件，显示器屏幕被视为标准输出文件。函数 `getchar()` 和 `putchar(x)` 是 C 中的基本 I/O 库函数。`getchar()` 每次被调用时从键盘获取一个字符，并将该字符作为函数的值返回。在读取到文件的最后一个字符后，它返回 EOF（文件结束），表示文件结束。另一方面，`putchar(x)` 每次被调用时在屏幕上打印一个字符（变量 `x` 中存储的字符）。以下程序从键盘读取一行字符并在屏幕上打印它。由于标准输入和输出实际上都是文件，类似的程序可以用于将一个文件的内容复制到另一个文件。

```
#include <stdio.h>
main( )
{
    char c;        // declare c as a character type variable
    c = getchar( ); // input one character from the keyboard
    while ( c != '\n' ) // while c != the newline control symbol
    {
        putchar(c); // print to screen
        c = getchar( ); // input another character from the keyboard
    }
}
```

要输入一串字符，可以使用 fgets：

```
char *fgets(char *tempstr, int n, FILE *inputfile)
```

其中，`tempstr` 将指向从文件指针 `inputfile` 读取的字符串。使用此读取操作，我们可以从任何文本文件中读取。目前，我们将把输入文件视为键盘，文件名为 `stdin`。整数 `n` 是我们想要读取的最大字符数（字节）。当读取了 `n-1` 个字符或读取到换行符时，操作 `fgets` 将停止。如果没有任何内容读入 `tempstr`，它将返回 `NULL`。否则，它将返回 `tempstr` 的值。

以下代码片段展示了使用 fgets 的示例。

```
char tempstr[256];
char name[32]; char breed[32]; char owner[32];
```




```c
printf("Please enter the dog's info in the following format:\n");
printf("name:breed:owner\n");
fgets(tempstr, sizeof(tempstr), stdin); // read from keyboard
// change '\n' char attached to tempstr into null terminator
tempstr[strlen(tempstr) - 1] = '\0';
char* name = strtok(tempstr, ":"); // parse to ":"
char* breed = strtok(NULL, ":"); // remove separator
char* owner = strtok(NULL, ":"); // remove separator
```

strtok 函数用于解析字符串并提取由分隔符分隔的字符串部分。在本示例中，使用 ":"。您可以使用其他分隔符，例如 " " 或 "\n"。在程序中，函数调用 strtok(tempstr, ":") 将读取 tempstr 直到 ":", 而 strtok(NULL, ":") 将删除 ":" 并返回剩余字符串。

### 2.1.3 格式化输入和输出函数

基本输入/输出函数允许我们一次读取和写入一个字符。它们不能用于读取和写入其他类型的变量，也不能控制输出格式。

格式化输入/输出函数是 printf 和 scanf，它们接受用于格式化信息的参数。以下程序演示了这些函数的简单用法。

```c
/* The program takes a number from the keyboard, processes the number,
and then prints the result. */
#include <stdio.h>
main ()
{
    int i; // i is an integer type variable
    float n = 5.0; // n is floating-point type and is initialized to 5.0
    printf("Please enter an integer\n");
    scanf("%d", &i); // An integer is expected from the keyboard
    if (i > n)
        n = n + i;
    else
        n = n - i;
    printf("i = %d\t n = %f\n", i, n); // %d, \t, %f, and \n control formats
}
```

假设在执行 scanf 时输入数字 12；程序的输出为

i = 12 n = 17.0

通常，scanf 和 printf 的格式为

```c
scanf ("control sequence", &variable1, &variable2, ... &variablek);
printf ("control sequence", expressions);
```

在 scanf 函数中，& 是地址运算符，用于返回变量的地址。在函数参数中使用地址运算符（例如 scanf 中的 &i）强制按引用传递参数。参数传递机制将在 2.6 节中详细说明。

在 `printf` 函数中，“表达式”是要打印其值的表达式列表。每个表达式之间用逗号分隔。

控制序列包括要打印的常量字符串（例如，“i = ”）以及用于将计算机中存储的数值转换为显示字符格式的控制符号。`scanf` 和 `printf` 中的控制符号“%d”表示参数列表中的下一个参数应解释为十进制数，“%f”表示下一个参数应解释为浮点数。其他控制字符包括用于字符的“%c”和用于字符串的“%s”。符号“\n”和“\t”分别表示“换行”（将下一输出放在新行上）和“制表符”（将下一输出放在制表符之后）。如果第一行输出末尾没有“换行”或“\tab”，则后续对 `printf`（或 `putchar`）的调用将简单地将字符串或字符追加到上一行输出中。

在 C++ 中，使用不同的库包和不同的 I/O 函数。当使用 C++ 特有功能时，程序文件名必须带有 .cpp 扩展名。如果使用 .c 扩展名，程序将仅被视为 C 程序，并且针对 C++ 特有功能会出现编译错误。

```cpp
#include <iostream> // iostream is the C++ library I/O package
using namespace std;
void main() {
    int i, j, sum; // declaration
    cout << "Enter an integer" << endl; // prompt for input
    cin >> i; // read an integer and put in variable i
    cout << "Enter an integer" << endl;
    cin >> j; // read an integer and put in variable j
    sum = i + j;
    cout << "Sum is " << sum << endl; // print sum
}
```

程序执行场景如下

```
Enter an integer
5
Enter an integer
7
Sum is 12
```

在程序中，函数 `cin` 和 `cout` 是 C++ 标准输入和输出函数。函数 `endl` 是 C++ 的 `newline` 函数，对应于 C 的 “\n”。

在 C 格式化 I/O 中，程序员必须指定要打印的变量类型。在 C++ 中，类型会自动识别。这一改进在大多数情况下简化了打印语句。不幸的是，我们仍然存在需要告诉程序要打印什么类型数据的情况。例如，在 C/C++ 中，字符类型与整数类型相同。我们如何告诉程序要打印字符还是整数？解决方案是类型转换。以下示例展示了如何将初始化为 68 且对应 ASCII 字符 “D” 的字符类型变量 c，分别使用 `printf` 和 `std::cout` 打印为整数 68 和字符 “D”。ASCII 表见附录 C。

```cpp
#include <iostream>
using namespace std;

void main(void) {
   char c = 68;
   printf("%c = %d", c);
   printf("\tc = %c\n", c);
   cout << "c = " << (int) c;
   cout << "\t" << c << endl;
}
```

程序的输出为

```
c = 68 c = D
c = 68 c = D
```

请注意，C++ I/O 包 <iostream> 包含所有 C 风格的 I/O 函数和控制符号，如 printf、scanf、"\n" 和 "\t"。

## 2.2 C/C++ 中的控制结构

本节将简要回顾 C/C++ 中的基本控制结构，这些结构在所有命令式编程语言中都类似。我们将讨论的主题包括

- 运算符和求值顺序，
- 基本选择结构，
- 多重选择结构，以及
- 迭代结构。

递归结构复杂得多，将在 2.7 节中详细讨论。第 4 章和第 5 章将对此主题进行更多讨论。

### 2.2.1 运算符和求值顺序

C/C++ 提供了一组运算符，允许程序员编写复杂的算术和逻辑表达式。C/C++ 运算符的优先级和结合性会影响表达式中操作数的分组和求值。表 2.1 总结了 C 运算符的优先级和结合性（即求值操作数的顺序），按从高到低的优先级顺序列出。优先级较高的运算符首先求值。如果两个运算符优先级相同（它们在表中出现在同一级别），则根据其结合性进行求值，要么从右到左，要么从左到右，如表右列所示。

附录 B 中的表 B.4 列出了 C/C++ 运算符的完整列表、优先级、描述和结合性。

请注意，C/C++ 使用惰性求值策略；也就是说，只有在需要表达式的值时才会对其求值。例如，如果我们有一个表达式

```
(i == 0) && j++
```

第二个操作数 j++ 仅在 i == 0 为真（非零）时才会求值。因此，如果 i == 0 为假（0），j 不会递增。

| 运算符 | 操作类型 | 结合性 |
|---|---|---|
| [ ] ( ) . -> 后置 ++ 和后置 -- | 表达式 | 从左到右 |
| 前置 ++ 和前置 -- sizeof & * + - ! | 一元 | 从右到左 |
| 类型转换 | 一元 | 从右到左 |
| * / % | 乘法 | 从左到右 |
| + - | 加法 | 从左到右 |
| << >> | 位移 | 从左到右 |
| <= >= > | 关系 | 从左到右 |
| == != | 相等 | 从左到右 |
| & | 按位与 | 从左到右 |
| ^ | 按位异或 | 从左到右 |
| \| | 按位或 | 从左到右 |
| && | 逻辑与 | 从左到右 |
| \|\| | 逻辑或 | 从左到右 |
| ? : | 条件表达式 | 从右到左 |
| = *= /= %= += -= <<= >>= &= ^= |= | 赋值 | 从右到左 |
| , | 顺序求值 | 从左到右 |

表 2.1. C/C++ 运算符及其优先级。

### 2.2.2 基本选择结构（if-then-else 和条件表达式）

C/C++ 中的基本选择结构由 if-then 和 if-then-else 语句实现，可由图 2.1 中的语法图定义。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_58_0.png)

图 2.1. C/C++ 中 if-then-else 的语法图。

在语法图中，<block1> 和 <block2> 包含零个、一个或一个语句块。语句块用花括号括起来，可以包含零个、一个或多个语句。每个块中可以给出局部声明。<condition> 是任何求值为整数值的表达式。如果表达式求值为 0（被视为“假”），则执行 <block2>，否则（任何非零值都被视为“真”），则执行 <block1>。在语法图中，我们省略了关键字 if 之前的箭头。在 C 中，没有布尔类型，而在 C++ 中，预定义了布尔类型。

以下示例说明了条件结构以及逻辑和关系运算符的使用。

```c
if (a == b && c <= d)
    x = 0;
else {
    x = 1;
    y = 2;
}
```





字符序列“&&”是 AND 的逻辑运算符。字符序列“==”和“<=”称为关系运算符。算术运算符和逻辑运算符的完整集合在表 2.1 中给出。

C/C++ 还提供三元条件运算符“?:”来形成条件表达式。条件运算符有三个操作数，并执行与 if-then-else 语句类似的选择功能。条件运算符的一般形式如图 2.2 所示。

```
-> ( -> <condition> -> ? -> <operand1> -> : -><operand2> -> ) -> ; ->
```

图 2.2. C/C++ 中条件运算符的语法图。

在下面的语法图中，<operand1> 和 <operand2> 可以是返回值的任何表达式或简单的赋值语句，在这种情况下，赋值的值将被视为操作数的返回值。执行条件表达式时，首先测试 <condition>。如果它返回非零或真值，则计算 <operand1>；否则，计算 <operand2>。

下面的示例说明了使用条件表达式的不同方式及其效果。条件表达式可以用作赋值语句右侧的表达式，也可以作为独立语句。

```
i = 0; j = 0; // i = 0 and j = 0 represent false value
(i? i=5 : i=9); // 9 will be assigned to i
k = (j? i=5 : j=9); // 9 will be assigned to j and to k
i = 1; j = 2 // i != 0 and j != 0 represent true value
(i? i=5 : i=9); // 5 will be assigned to i
k = (j? j=5 : j=9); // 5 will be assigned to j and to k
```

### 2.2.3 多重选择结构（switch）

基本选择语句从两种情况中选择一种。如果我们有多种选择，需要使用嵌套的 if-then-else 语句。例如：

```
if (ch == '+') x = a + b;
else if (ch == '-') x = a - b;
else if (ch == '*') x = a * b;
else if (ch == '/') x = a / b;
else printf("invalid operation");
```

在这种情况下，使用多重选择语句 switch 通常更方便，如图 2.3 所定义。

case 语句标记我们想要执行的不同操作。定义中的循环表示我们可以有任意数量的 case 语句（数量必须大于或等于一）。break 语句（如果满足某个 case，则退出 switch 结构）是可选的（有一条旁路）。如果没有其他 case 满足，则执行 default case。根据定义，default 是可选的（有一条旁路）。如果不包含 default 且没有 case 匹配，则不会执行任何操作。例如，下面的代码片段从四种操作中选择一种。

```
switch (ch) {
case '+': x = a + b; break;
case '-': x = a - b; break;
case '*': x = a * b; break;
case '/': x = a / b; break;
default: printf("invalid operator");
}
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_60_0.png)

图 2.3. C/C++ 中 switch 的语法图。

在代码中包含 break 语句并非效率问题，正如许多人所认为的那样。如果省略四个 break 语句中的任何一个，会发生什么？请检查下面没有 break 语句的程序。

```
/* This C program demonstrates the switch statement without using breaks.
The program is tested on MS Visual C++ platform */
#include <stdio.h>
void main() {
    char ch = '+';
    int f, a=10, b=20;
    printf("ch = %c\n", ch);
    switch (ch) {
        case '+': f = a + b; printf("f = %d\n", f);
        case '-': f = a - b; printf("f = %d\n", f);
        case '*': f = a * b; printf("f = %d\n", f);
        case '/': f = a / b; printf("f = %d\n", f);
        default: printf("invalid operator\n");
    }
    ch = '-';
    printf("ch = %c\n", ch);
    switch (ch) {
        case '+': f = a + b; printf("f = %d\n", f);
        case '-': f = a - b; printf("f = %d\n", f);
        case '*': f = a * b; printf("f = %d\n", f);
        case '/': f = a / b; printf("f = %d\n", f);
        default: printf("invalid operator\n");
    }
    ch = '*';
    printf("ch = %c\n", ch);
    switch (ch) {
        case '+': f = a + b; printf("f = %d\n", f);
        case '-': f = a - b; printf("f = %d\n", f);
        case '*': f = a * b; printf("f = %d\n", f);
        case '/': f = a / b; printf("f = %d\n", f);
        default: printf("invalid operator\n");
    }
    ch = '/';
    printf("ch = %c\n", ch);
    switch (ch) {
        case '+': f = a + b; printf("f = %d\n", f);
        case '-': f = a - b; printf("f = %d\n", f);
        case '*': f = a * b; printf("f = %d\n", f);
        case '/': f = a / b; printf("f = %d\n", f);
        default: printf("invalid operator\n");
    }
    ch = '&';
    printf("ch = %c\n", ch);
    switch (ch) {
        case '+': f = a + b; printf("f = %d\n", f);
        case '-': f = a - b; printf("f = %d\n", f);
        case '*': f = a * b; printf("f = %d\n", f);
        case '/': f = a / b; printf("f = %d\n", f);
        default: printf("invalid operator\n");
    }
}
```

该程序中的 switch 语句在语法上都是正确的，但它们根本没有实现选择。省略 break 语句会导致所有后续 case 语句的“贯穿”执行。程序的输出是

```
ch = +
f = 30
f = -10
f = 200
f = 0
invalid operator
ch = -
f = -10
f = 200
f = 0
invalid operator
ch = *
f = 200
f = 0
invalid operator
ch = /
f = 0
invalid operator
ch = %
invalid operator
```

这种相当“意外”的输出是由于汇编语言级别上 switch 语句的“跳转表”实现造成的，如图 2.4 所示。

变量 ch 将与跳转表中存储的标签值进行比较。如果找到匹配项，控制将跳转到语句表中的正确地址。显然，如果每个 case 末尾没有 break 语句，机器将继续执行下一条语句。在某些语言（例如 Pascal）中，编译器会自动在每个 case 末尾添加 break 语句。其优点是消除可能的错误源，缺点是程序员失去了一点可写性——在罕见情况下，程序员可能希望在满足条件后执行所有后续 case。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_62_0.png)

图 2.4. switch 语句的汇编语言级别实现。

### 2.2.4 迭代结构（while、do-while 和 for）

C/C++ 中的基本循环结构是 while 循环。while 循环的语法图如图 2.5 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_62_1.png)

图 2.5 C/C++ 中 while 语句的语法图。

在 while 循环中，称为循环体的语句块将重复执行，只要条件语句产生真（非零）值。然而，语法定义中没有循环。这是因为 while 语句只有语义级别的循环，但在语法级别没有循环。for 循环也是如此。另一方面，switch 语句的语法图中有循环结构，但在语义级别该语句没有循环。下面的程序统计大于 90 的输入数量。当输入负数时，程序停止。

```
#include <stdio.h>
main () {
    int i, c = 0;
    scanf("%d", &i);
    while( i >= 0 ) {
        if (i > 90)
            c++;    // counting: same as c = c + 1;
            scanf("%d", &i);
        }
    }
}
```

while 循环的一种变体是 do-while 循环，它在循环体执行一次后测试条件。使用 do-while 循环，上面的示例只需要一个 scanf 语句：

```
#include <stdio.h>
main () {
    int i, c = 0;
    do {
        scanf("%d", &i);
        if (i > 90)
            c++;
    }
    while (i >= 0);
}
```

for 循环可以被视为 while 循环的更紧凑形式。它允许我们将循环的初始化、条件测试和增量部分放在单个语句中。for 循环的语法图如图 2.6 所示。

在语法图中，<initialization> 和 <increment> 可以是单个语句或用逗号分隔的多个语句。for 循环的功能等同于带有 while 循环的以下代码的功能：

```
<initialization>
while(<condition>) {
    <block>
    <Increment>
}
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_63_0.png)

图 2.6. C/C++ 中 for 语句的语法图。

例如，下面的程序与带有 while 循环的程序完成类似的工作，不同之处在于：带有 while 循环的程序在输入负数时终止，而下面的程序在输入恰好 n 个数字时终止。

```
main () {
    int i, k, n = 10, c=0;
    for(k=0; k<n; k++) {
        scanf("%d", &i);
        if (i > 90)
```



c++;
}

for循环括号中的三个组件均为可选。如果三个组件均缺失，则for循环会创建一个无限循环：

```
for(;;) <block>
```

在某些编程语言（例如 Pascal）中，循环迭代变量 k 和循环边界变量 n 不得在循环体内修改，这意味着 for 循环只能迭代固定次数。在 C/C++ 中，这两个变量都可以修改，因此 for 循环可以迭代可变次数。但是，即使允许修改，修改这两个变量中的任何一个也不是良好的编程实践。通常，如果迭代次数未知，我们使用 while 循环或 do-while 循环；如果迭代次数固定，我们使用 for 循环。

## 2.3 C/C++ 中的数据和基本数据类型

编程语言中数据的关键概念包括：

- 类型：该数据类型允许哪些值和操作？
- 位置：数据存储在内存中的哪里？
- 地址/引用（内存中的位置）：我们如何找到存储特定数据的位置？
- 名称：我们如何方便地访问数据的位置？
- 值：内存位置中存储了什么？
- 作用域（可见性和生命周期）：一段数据在何处何时可见或可访问？

在学习 C/C++ 基本数据类型的过程中，我们将探讨这些概念。

### 2.3.1 变量和函数的声明

在机器级别，所有数据和指令都以二进制比特序列（如 001011）的形式存储在内存位置中。由程序员负责管理和解释比特模式。

高级编程语言中的变量声明将一个名称绑定到内存位置，并描述该位置中值的属性，以便程序员可以使用名称方便地访问内存位置和其中存储的值。变量声明描述了值的以下属性：

- 类型
- 作用域
- 限定符（可修改性，例如常量）
- 变量初始化

通常，在声明变量时，编译器会为变量分配内存并将名称绑定到该位置。

C/C++ 中变量声明的一般形式为

```
qualifier typename variable_names separated by a comma.
```

例如：

```
int i = 0, j, k;
const double pi = 3.1415926;
float x = 3.0, y, z = 2.5;
```

C/C++ 中函数声明的一般形式为

```
typename function_name(typename name, ..., typename name) { <body> }
```

function_name 之前的 typename 指定函数的返回值类型。括号中的列表是带有类型的参数列表。如果函数不返回值，可以编写类型名 void，也可以不写任何内容。同样，如果函数没有任何参数，可以在括号中编写 void 或不写任何内容。

例如，以下程序声明了一个 max() 函数，用于返回两个参数值中较大的一个。该函数在 main() 函数中被调用两次。

```
#include <stdio.h>
int max(int first, int second) { // function declaration
    if (first > second)
        return first;
    else return second;
}
void main (void) { // main function
    int i = 7, j = 5, k = 12, f;
    f = max(i, j); // function call
    f = max(k, f); // call the function again with different parameters
}
```

### 2.3.2 作用域规则

C/C++ 声明的作用域规则：变量的作用域从其声明开始，到由一对花括号定义的块结束。作用域规则的理念是先声明后使用：任何变量或函数必须在使用前声明。例如：

```
{
    int height = 6; int width = 6;
    int area = height*width;
    . . .
} // block ends
```

在此示例中，变量 area 被初始化为 height*width，它们在 area 声明之前刚刚声明。根据作用域规则，该声明是正确的。另一方面，如果我们交换前两行的顺序

```
{
    int area = height*width;
    int height = 6; int width = 6;
    . . .
} // block ends
```

将会出现编译错误，抱怨在使用 `height` 和 `width` 的值时它们尚未声明。

命令式语言和函数式语言的作用域规则之间存在微妙的差异。在函数式语言中，作用域规则通常规定“变量的作用域在声明/定义该变量的块内”。如果 C/C++ 的作用域规定为“变量的作用域在声明该变量的块内”，那么如果将变量 `area` 的声明放在 `height` 和 `width` 之前，就不会发生编译错误。

先声明后使用原则对变量来说简单易懂且易于使用，但可能会导致互递归函数声明出现问题。例如，函数 `F` 调用函数 `G`，而函数 `G` 调用函数 `F`。在这种情况下，应该先声明哪个函数？

解决这一两难局面有两种可能的方案：

**多遍编译**：编译器多次扫描程序。例如，在第一遍扫描中，所有名称（变量和函数）都存储在名称表中，在第二遍扫描中，建立名称与内存位置之间的绑定。

**前向声明**：每个函数分两步声明：前向声明和实际声明。前向声明预先使名称知晓（在使用之前），因此只需指定返回类型、函数名、参数类型和参数名（参数名可选）。例如，在以下程序片段中，函数 `bar` 调用函数 `foo`，而函数 `foo` 调用函数 `bar`。在这种情况下，如果不使用前向声明，就无法满足先声明后使用的要求。

```
void bar(float, char); // forward declaration to satisfy scope rule
int foo(void); // forward declare all functions
...
int foo(void) { // genuine declaration
    ...
    bar(2.5, '+'); // call function bar()
    ...
}
void bar(float f, char c) { // genuine declaration
    ...
    k = foo(); // call function foo()
    ...
}
```

当今大多数 C/C++ 编译器都使用多遍扫描技术，因此对于互递归函数，前向声明并非必需。然而，出于两个原因，前向声明仍被频繁使用：

- 使程序独立于编译器
- 可读性更好：前向声明充当所有函数的索引（概览）

### 2.3.3 基本数据类型

C 定义了五种基本数据类型，有时也称为值类型。它们是：

- 字符 (char)
- 整数 (int)
- 浮点数 (float)
- 双精度浮点数 (double)
- 无类型 (void)

C++ 增加了两种基本数据类型：

- 布尔 (bool)
- 宽字符 (wchar_t)

C 中没有布尔类型。逻辑值由整数表示：0 表示 `false`，任何其他值都将被解释为 `true`。C 中的字符类型基于 7 位 ASCII 码，允许 128 个字符。C++ 的宽字符类型基于 16 位 Unicode，允许 2^16 = 65,536 个字符。Java 的字符类型也基于 Unicode。

这些基本类型中的几种可以使用一个或多个以下修饰符进行修改：

```
signed, unsigned, short, long, register
```

类型修饰符 `signed` 和 `unsigned` 分别明确指定整数类型为有符号和无符号，尽管默认情况下没有任何修饰符的整数类型是有符号的。对于有符号整数，最高位为 "1" 表示负数，而对于无符号整数，没有位用于符号，只能表示非负数。因此，最高位为 "1" 表示一个较大的正数。类型修饰符 `short` 和 `long` 指示这些类型整数的数据范围。如果知道整数不会很大，指定短整数更高效。类型修饰符 `register` 建议编译器程序员希望尽快访问该变量。显然，如果将变量放在寄存器中，可以以最快的方式访问它。由于处理器的寄存器数量非常有限，应谨慎使用 `register` 修饰符。`register` 修饰符通常用于需要在短时间内频繁访问的变量，例如循环变量。请注意，`register` 修饰符仅是对编译器的建议。编译器在可能的情况下会予以考虑。但是，不能保证编译器能将变量保留在寄存器中的时间比其他变量更长。

表 2.2 汇总了 C/C++ 中可用的基本数据类型。由于 C/C++ 可以在不同大小的机器上实现（例如，字长 = 8、16、32 和 64），实现特定数据类型所使用的位数可能会有所不同。但是，语言要求每种数据类型必须保证最小位数。较大的机器可以使用更多位来提供额外的数据范围和/或更高的精度。表格的第二列和第三列列出了每种数据类型的保证最小位数和最小数据范围。

要查找特定机器上每种类型的精确大小，可以使用类型名作为参数调用 `sizeof` 函数 `sizeof(type_name)`。例如：

```
printf("size of long type = %d\n", sizeof(long));
```

如果机器使用 4 个字节存储 `long` 整数，则将打印 "size of long type = 4"。如果我们调用

```
printf("bool-size = %d, true = %d, false = %d\n", sizeof(bool), true, false);
```

输出将是

```
bool-size = 1, true = 1, false = 0
```

这意味着 C++ 使用一个字节存储 `bool` 类型变量，`true` 的内部值为 1，`false` 的内部值为 0。





| 类型 | 最小位数 | 最小范围 |
| :--- | :--- | :--- |
| `bool`(仅限 C++) | 1 | true/false |
| `char` | 8 | 从 -127 到 127 |
| signed char | 8 | 从 -127 到 127 |
| unsigned char | 8 | 从 0 到 255 |
| `wchar_t`(仅限 C++) | 16 | 从 0 到 65 535 |
| `int` | 16 | 从 -32 768 到 32 768 |
| signed int | 16 | 同 `int` |
| unsigned int | 16 | 从 0 到 65 535 |
| short int | 16 | 从 -32 768 到 32 768 |
| signed short int | 16 | 同 `short int` |
| unsigned short int | 16 | 同 unsigned int |
| long int | 32 | ±2 147 483 647 |
| signed long int | 32 | 同 `long int` |
| unsigned long int | 32 | 从 0 到 4 294 967 295 |
| float | 32 | 6 位十进制数字精度 |
| double | 64 | 10 位十进制数字精度 |

**表 2.2. C/C++ 中的基本数据类型。**

要了解各类型之间的关系，我们可以将数据类型分为四类：标量类型、函数类型、聚合类型和无值（void）类型，如图 2.7 所示。标量类型可进一步细分为指针类型、算术类型和枚举类型。在图中，加粗的单词是关键字，斜体单词是可选关键字。其他名称是通用术语。本节讨论的基本数据类型属于算术类型。函数被视为一种特殊的数据类型。在接下来的章节中，我们将讨论指针类型、枚举类型和聚合类型。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_68_0.png)

**图 2.7. 数据类型分类。**

## 2.4 复杂类型

在上一节中，我们讨论了基本数据类型。在本节中，我们将讨论更复杂的数据类型，包括数组、作为字符数组的字符串、指针、常量和枚举。

### 2.4.1 数组

数组是存储在连续内存块中的同类型数据元素的集合。在汇编语言级别，我们使用块的初始地址加上元素的偏移量（索引）来访问特定元素。在高级语言级别，我们使用数组变量名和索引来访问数组元素。数组的声明方式为

```
typename variablename[length] = {v0, v1, v2, ..., vlength-1};
```

长度和初始化部分（= {v0, v1, v2, ..., vlength-1}）均为可选项，从而产生四种可能的组合：

- typename variablename[length];
- typename variablename[] = {v0, v1, v2, ..., vlength-1};
- typename variablename[];
- typename variablename[length] = {v0, v1, v2, ..., vlength-1};

前两种数组声明是正确的，也是最常用的。在第一种声明中，声明了数组变量及其长度。但是，数组元素未被初始化。在第二种声明中，数组的长度由初始化列表中的元素数量隐含。

第三种数组声明会立即导致编译错误，因为编译器需要知道数组的大小以便为数组分配适当的内存空间，而声明中缺少数组的大小。

第四种声明在语法上是正确的，但使用此声明时很容易出现上下文错误！当我们同时使用显式和隐式机制来指定数组长度时，有三种可能的情况：

- 如果 length = n（初始化列表中给出的元素数量），则不会出现问题。但是，这种情况与第二种声明方式完全相同。
- 如果 length < n，将发生编译（上下文）错误：没有足够的位置来存放列表中给出的元素。
- 如果 length > n，则不会发生编译错误。初始化列表中的 n 个元素将被放在前 n 个位置 0、1、2、...、n-1 中。这是前两种数组声明方式未涵盖的情况。也许这是我们真正需要使用第四种数组声明方式的唯一情况。

在数组声明中，长度必须是整数值或包含整数运算的简单表达式（如 20+5-1）。它不能包含变量，即使该变量已被初始化。

以下代码片段说明了不同的数组声明方式。

```
void main() {
    int a[3], sa, sb, sc, sd; // a is correctly declared without initialization
    int b[] = {2, 3, 9, 4}; // b is correctly declared and initialized
    int c[2] = {15, 14}; // c is correct, but the length is unnecessary
    int d[5] = {15, 14, 18}; // the first 3 elements of d are initialized
//int d1[2] = {15, 14, 18}; // incorrect: not enough places
//int e[]; // incorrect: no length indication
a[0] = 20; // array index always starts from 0
a[1] = 30;
a[2] = 90;
sa = sizeof(a); // number of bytes used by a is 12
sb = sizeof(b); // number of bytes used by b is 16
sc = sizeof(c); // number of bytes used by c is 8
sd = sizeof(d); // number of bytes used by d is 20
printf("sa = %d\t sb = %d\t sc = %d\t sd = %d\n", sa, sb, sc, sd);
printf("d0 = %d\t d1 = %d\t d2 = %d\t d3 = %d\t d4 = %d\n", d[0], d[1], d[2], d[3], d[4]);
}
```

程序的输出为

```
sa = 12 sb = 16 sc = 8 sd = 20
d0 = 15 d1 = 14 d2 = 18 d3 = 0 d4 = 0
```

前四行注释解释了不同的声明方式。两个错误的声明被注释掉了，以便程序可以被编译和执行。

在程序中，系统函数 sizeof 返回变量的字节数（1 字节 = 8 位）。该程序在 32 位 PC 上编译，整数类型变量占用 32 位（4 字节）。如果在不同的机器（例如 16 位或 64 位机器）上编译同一程序，sizeof 函数将返回不同的整数大小。在表 2.2 中，给出的最小整数大小为 16 位（2 字节）。编写 C/C++ 程序时，需要处理程序运行机器的字长。可以使用 sizeof 函数来查找计算机的字长，并使用 sizeof 函数使程序与字长无关。sizeof 函数的更多用法将在后文中介绍。

在 Java 中，数组声明不同：我们可以声明一个不指定大小的数组，并在执行期间创建数组对象时再指定大小。这种内存分配方式称为动态内存分配。本节讨论的数组声明基于编译器的静态内存分配。但是，C/C++ 将为数组和其他结构化数据类型提供动态内存分配机制。这将与指针类型一起讨论。

我们可以定义 int、char、float 等类型的数组。那么，可以有数组的数组吗？答案是肯定的。C 和 C++ 使用数组的数组来表示多维数组。数组的数组的声明和初始化如下：

```
char mac[5][7];
int mai[2][3] = {{4, 2, 3}, {7, 8, 9}};
```

从概念上讲，数组 mai 存储在一个 2 行 3 列的矩阵中，其元素通过数组名和两个索引 mai[i][j] 来访问。从结构上讲，数组 mai 存储在一个连续内存块中，如下所示：

| 4 | 2 | 3 | 7 | 8 | 9 |
|---|---|---|---|---|---|

以下程序说明了多维数组的用法。请注意，maxrow 和 maxcolumn 被定义为宏。如果它们被定义为使用“const”的常量变量，编译器将不接受 maze[maxrow][maxcolumn+1] 的声明。

```
#define maxrow 50
#define maxcolumn 100
#include <stdio.h>
//const int maxrow = 100, maxcolumn = 100;
char ma[maxrow][maxcolumn+1];
void main(void) {
    int i, j;
    for (i=0; i < maxrow; i++)
    for (j = 0; j < maxcolumn + 1; j++)
    ma[i][j] = 'x';
}
```

### 2.4.2 指针

指针类型是 C/C++ 中最具挑战性的数据类型。对于 Java 程序员来说尤其如此。指针为程序员访问内存位置和修改其值提供了灵活性。另一方面，由于缺乏对计算机组织和不同数据类型之间关系的理解，这种灵活性很容易导致错误的程序。本节将解释指针类型的原理以及使用指针变量的正确方法。

我们首先来探讨变量的不同方面：

- **值**：变量将保存单个值或一组值。例如，整数变量保存单个值，而数组变量保存一组值。值只能出现在赋值语句的右侧，因此称为 r-value（右侧值）。
- **位置**：变量将与一个位置或一组内存位置相关联。变量的值存储在该位置中。
- **地址**：变量的地址是由硬件直接与内存位置关联的自然数。地址为程序员提供了一种直接访问（读取或写入）内存位置或变量的方式。地址指代字面数字，因此也是 r-value。
- **名称**：变量的名称是一个助记符号，为程序员访问内存位置或变量提供了一种便捷的方式。名称由编译器与内存位置相关联（或转换为该位置的地址）。有些语言仅使用名称来访问内存位置（例如 Java）。有些语言允许同时使用名称和地址来访问内存位置（例如 C/C++）。变量名可以出现在赋值语句的左侧和右侧，称为 l-value（左侧值）。变量名有两个方面：如果用于赋值语句的左侧，它指代内存位置。如果用于赋值语句的右侧，它指代存储在内存位置中的值。

我们可以用类比来理解这些方面。考虑参加世界杯的足球队。每个队由若干队员组成，对应变量中存储的一组值。每个队员将住在一个位置（即酒店房间）中。每个位置都有一个唯一的地址（即酒店的街道地址加上房间号）。可以通过地址访问球队和每个队员。在计算机内存中，与变量相关的一组值通常存储在连续的内存位置块中，因此，我们可以使用该块的初始地址来访问从该地址开始的值。酒店和房间也可能有名称。如果上下文（作用域）清晰，我们还可以使用酒店名称和房间名称来访问住在该房间的队员。有关更详细的示例，请参阅附录 A，第 A.2 节。





如果我们已经有内存位置的地址，为什么还需要名称？人类阅读、理解和记住名称比长长的、乏味的数字更擅长。

如果在高级语言编程中已经有名称，为什么还需要地址？原因有二。首先，计算机中的每个内存位置都有地址，但并非每个内存位置都有名称。我们可以使用地址来访问未命名的变量。其次，内存地址是数字，可以进行操作。例如，我们可以轻松递增当前位置的地址以获取下一个位置的地址，或者比较两个地址以确定哪个地址更小。因此，使用地址访问内存位置比使用名称更强大、更灵活。

什么是指针？为了兼顾名称（人类易于记忆）和地址（编程灵活）的优势，我们为地址赋予一个名称。地址的名称就是一个 **指针**。换句话说，指针变量包含另一个变量的地址。与任何变量一样，指针变量是一个左值，而存储在指针变量中的地址是一个右值。

作为一种数据类型，指针在大多数命令式语言中都很常见。编程语言地址空间的数据范围。在 C/C++ 中，数据范围与无符号整数相同。指针的操作包括以下内容：

- **赋值操作：** 可以将地址值赋给指针变量。
- **整数操作：** 指针变量可以像整数变量一样进行操作。
- **引用操作：** 从变量名获取变量 x 的地址：&x。符号 & 被称为取地址运算符，它返回其前面变量的地址。例如，如果整数 x 被分配到内存地址 = 2000，那么 &x 将返回 2000。请注意，&x 返回地址值，而不是包含该地址值的指针变量，因此 &x 是一个右值，永远不能出现在赋值语句的左侧。
- **解引用操作：** 要访问指针变量 y 所指向的变量，可以使用解引用运算符 *y。换句话说，解引用运算符 * 为指针变量 y 所指向的变量创建一个新名称。请注意，*y 是指针变量 y 所指向的变量的新名称。*y 是一个左值，可以出现在赋值语句的两侧。

虽然 C/C++ 有指针类型，但指针没有类型名称。指针是由它所指向的类型来声明的。例如：

```
int i = 137, *j;
j = &i;
```

变量 i 是整数，j 是指向整数变量 i 的指针变量，或者 *j 成为变量的别名（另一个名称）。换句话说，变量 i 有两个名称：i 和 *j。假设编译器已将变量 i 与地址 100 关联，那么语句 "j = &i;" 将把 100 赋给 j。

指针变量也是变量。我们可以定义另一个指针变量来指向指针变量。例如，我们可以将上述示例扩展为

```
int i = 137, *j = 0, **k = 1;    // 1
j = &i;                          // 2
k = &j;                          // 3
*j = 0;                          // 4
**k = 1;                         // 5
```

在示例中，k 是指向指针变量 j 的指针变量。假设编译器已为 i 分配地址 100，为 j 分配地址 160，为 k 分配地址 120。最初，三个变量是独立的，如图 2.8 所示。请注意，第 1 行的初始化 "**j = 0, **k = 1;" 将值 0 放入变量 j，将值 1 放入变量 k。这与第 4 行和第 5 行的赋值语句不同，后者分别将 0 和 1 放入变量 *j 和 **k！在这里，你可以再次看到静态语义（上下文）和动态语义是不同的！

![](img/2d62ff58ee858b9744f03ead2bbceaf2_73_0.png)

图 2.8. 变量 i、j 和 k 在代码第 1 行被声明为独立变量。

执行第 2 行的语句后，变量 i 的地址被放入 j，导致 j 指向 i（保存 i 的地址）；执行第 3 行的语句后，变量 j 的地址被放入 k，导致 k 指向 j（保存 j 的地址）。执行第 2 行和第 3 行的语句后，三个变量 i、j 和 k 之间的新关系如图 2.9 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_73_1.png)

图 2.9. 第 2 行和第 3 行之后变量与其指针之间的关系。

在第 4 行和第 5 行，两个赋值语句都修改变量 i（*j 和 **k 是 i 的别名），导致变量 i 先从 137 变为 0，然后再从 0 变为 1。如果将这两个语句的效果与第 1 行的初始化进行比较，我们可以看到，初始化部分（上下文结构）和执行部分（语义结构）中类似的赋值操作具有不同的效果。

在本节中，我们仅讨论了指针变量的概念、声明和赋值。我们将在后续章节中讨论指针的更多应用。当将指针类型与其他复杂数据类型结合时，这将更加有意义。

### 2.4.3 字符串

C 中没有特定的字符串类型。任何字符数组都可以被视为字符串，因此字符串变量可以声明为字符数组，例如：

```
char str1[] = {'a', 'l', 'p', 'h', 'a'}; // initialized as an array
char str2[] = "alpha"; // initialized as a string
char str3[5]; // without initialization
```

从示例可以看出，在声明中有两种不同的方式来 **初始化** 字符数组。这两种初始化的效果略有不同。

第一种声明和初始化使用与声明和初始化任何数组完全相同的方法，因此 `str1` 100% 是一个字符数组。另一方面，我们也可以将 `str1` 视为字符串并使用它。它具有字符数组应有的所有特性。例如，我们可以修改以下代码中的字符串并打印修改后的字符串

```
char str1[] = {'a', 'l', 'p', 'h', 'a'};
for (i = 0; i < sizeof(str1); i++) {
    str1[i] += 1; // same as str1[i] = str1[i]+1;
    printf("%c", str1[i]);
}
printf("\t sizeof(str1) = %d\n", sizeof(str1));
```

如预期，代码的输出是

```
bmqib sizeof(str1) = 5
```

第二种初始化向编译器指示字符数组被视为字符串。在这种情况下，编译器将在字符串末尾追加一个空终止符（空字符）'\0'。在 ASCII 表中，空字符的代码是 0（七个二进制零）。请注意，数字 '0' 的代码是 48。在字符串末尾追加空字符会使字符串大小增加一，如下面的代码所示。

```
char str2[] = "alpha";
for (i = 0; i < sizeof(str2); i++) {
    str2[i] += 1;
    printf("%c", str2[i]);
}
printf("\t sizeof(str2) = %d\n", sizeof(str2));
```

代码的输出是：

```
bmqib sizeof(str2) = 6 // '\0' is not a printable character
```

为了达到相同的效果，可以使用以下初始化在字符串末尾追加 '\0'：

```
char str4[] = {'a', 'l', 'p', 'h', 'a', '\0'};
```

如我们在数组部分讨论过的，可以在声明中指定大小。如果指定了数组大小且大小小于 'string_length+1'，则 '\0' 字符以及可能的某些字符串字符无法存储在变量中。这称为 **截断初始化**。例如：

```
char str5[5] = "alpha";
char str6[4] = "alpha";
```

在此示例中，空终止符 '\0' 不会存储在 str5 中；此外，最后的 "a" 和空终止符不会存储在 str6 中。图 2.10 显示了 str1 到 str6 的内存映射和初始化。





![](img/2d62ff58ee858b9744f03ead2bbceaf2_75_0.png)

## 图 2.10. 六个字符串的内存分配与初始化。

字符串包 <string.h> 及相关库包中已定义了许多字符串函数。有用的字符串和字符操作函数列表见表 2.3。

介绍完字符串函数后，我们可以使用 strlen(str) 来替换前面示例中的 sizeof(str)。事实上，sizeof(str) 在该示例中有效，因为每个字符恰好占用一个字节，且 sizeof(str) 返回字节数。如果我们改用 wchar_t（每字符两个字节）类型，程序将无法工作。不过，strlen(str) 在两种情况下都有效。另一个区别是，sizeof 会包括存储空终止符 '\0' 的字节，而 strlen 不会。

请注意，某些环境（如 Visual Studio）实现了一组带扩展名的新字符串库函数，例如 strcpy_s(str1, str2) 和 strcp_s(str1, str2)。这些函数增加了安全特性，以防止指令级代码攻击，例如面向返回编程（ROP）攻击。ROP 攻击通过更改函数调用的返回地址，将库函数中的代码序列组合起来创建恶意函数。此类攻击无需将恶意代码注入系统，而是修改系统栈上的返回地址。

到目前为止，我们已将字符串视为字符数组来讨论。字符串也可以通过指向字符的指针（更准确地说，指向字符串第一个字符的指针）来定义。例如，声明

```
char *p = "hello", *q = "world", *s;
```

声明了三个指针变量 p、q 和 s，每个都指向字符类型变量。指针变量 p 和 q 被初始化为指向字符串的值，而 s 未初始化。现在的问题是，基于数组的字符串和基于指针的字符串有什么区别？

| 库 | 函数 | 描述 | 示例 |
| :--- | :--- | :--- | :--- |
| stdlib.h | atoi(str) | 将数字字符串转换为整数 | atoi("356") returns 356 as an integer |
| | itoa(i, str, base) | 使用指定基数将整数 i 转换为字符串，并将结果链接到指针 str | itoa(356, str, 10) results in pointer str pointing to string "356". |
| stdio.h | getc(stdin) | 从键盘读取一个字符 | ch = getc(stdin); |
| | gets(str) | 从键盘读取一个字符串 | gets(s); strcpy(str, s); |
| | putc(ch, stdout) | 在屏幕上打印一个字符 | ch = 'a'; putc(ch, stdout); |
| string.h | strcat(str1, str2) | 将 str2 连接到 str1 末尾 | strcat (str, "hello world"); |
| | strncat(str1, str2, n) | 将 str2 的前 n 个字符（子串）连接到 str1 末尾 | strncat (str, "hello world", 3); |
| | strcmp(str1, str2) | 如果 str1 == str2 则返回 0，如果 str1 < str2 则返回 <0，如果 str1 > str2 则返回 >0 | if (strcmp(s1, s2)) y = x+1; |
| | strncmp(str1, str2, n) | 与 strcmp 相同，但仅比较前 n 个字符 | if (strncmp(s1, s2, 3)) y = x+1; |
| | stricmp(str1, str2) | 与 strcmp 相同，但字母比较不区分大小写 | if (stricmp(s1, s2)) y = x+1; |
| | strcpy(str1, str2) | 将 str2 复制到 str1 | strcpy(str, "hello world"); |
| | strlen(str) | 返回 str 的长度 | L = strlen(str); |
| ctype.h | tolower(ch) | 返回小写等效字符 | tolower('D') returns 'd' |
| | toupper(ch) | 返回大写等效字符 | toupper('b') returns 'B' |

## 表 2.3. 字符串和字符操作的实用库函数。

我们可以通过下面的示例详细了解基于数组的字符串和基于指针的字符串之间的差异和相似之处。

```
#include <stdio.h>
#include <string.h>
void main (void) {
    char p1[] = "hello", q1[] = "this is an array-string", s1[6]; //1
    char *p2 = "Hi", *q2 = "this is a pointer-string", *s2=0; //2
    char *temp; //3
    // s1 = p1; // Array name cannot be a L-value //4
    // s1 = "hi"; // Array name cannot be a L-value //5
    strcpy(s1, p1); // We must use string-copy function //6
    printf("s1 = %s\t len-s1 = %d\n", s1, strlen(s1)); //7
    strcpy(s1, q1); //8
    printf("s1 = %s\t len-s1 = %d\n", s1, strlen(s1)); //9
}
```

```
printf("s1 = %s\t size-s1 = %d\n", s1, sizeof(s1)); //10
for (temp = s1; temp < s1+strlen(s1); temp++) //11
*temp += 1; //12
printf("s1 = %s\n", s1); //13
for (temp = &s1[0]; temp < &s1[0] + strlen(s1); temp++) //14
*temp -= 1; //15
printf("s1 = %s\n", s1); //16
// strcpy(s2, p2); //17
s2 = q2; //18
printf("s2 = %s\t len-s2 = %d\n", s2, strlen(s2)); //19
printf("s2 = %s\t size-s2 = %d\n", s2, sizeof(s2)); //20
for (temp = s2; temp < s2+strlen(s2); temp++) { //21
*temp += 1; //22
strcpy(s1, q2); //23
for (temp = s1; temp < s1+strlen(s1); temp++) //24
*temp += 1; //25
printf("s1 = %s\t len-s1 = %d\n", s1, strlen(s1)); //26
}
```

所有错误语句均已注释掉，以便程序可以编译和执行。程序的输出为

| s1 = hello | len-s1 = 5 |
| --- | --- |
| s1 = this is an array-string | len-s1 = 23 |
| s1 = this is an array-string | size-s1 = 6 |
| s1 = uijt!jt!bo!bssbz.tusjoh | |
| s1 = this is an array-string | |
| s2 = this is a pointer-string | len-s2 = 24 |
| s2 = this is a pointer-string | size-s2 = 4 |
| s1 = uijt!jt!b!qpjojufs.tusjoh | len-s1 = 24 |

现在我们来解释程序中的每条语句。

语句 1 声明了三个基于数组的字符串 p1、q1 和 s1。变量 p1 和 q1 已初始化为字符串，而 s1 未初始化。

语句 2 声明了三个指针变量 p2、q2 和 s2，每个都指向字符类型变量。变量 p2 和 q2 已初始化为指向字符串的值，而 s2 未初始化。

语句 3 声明了一个指针变量“temp”，用作临时指针变量。

语句 4 尝试将字符串变量 p1 赋值给字符串变量 s1。会发生编译错误，因为 s1 实际上是一个数组名。我们不能向数组名赋任何值。只能向数组元素赋值（例如，“s1[0] = ’a’;” 是一个有效的赋值）。

语句 5 尝试将字符串字面量（值）赋值给 s1。出于上述相同原因，该语句会导致编译错误。

将字符串变量或字符串字面量赋值给基于数组的字符串的正确方法是使用库函数 strcpy(s1, p1)。在语句 6 中，字符串 p1 被正确复制到字符串 s1，并在语句 7 中正确打印。

语句 8 将 q1 复制到 s1。字符串 s1 及其长度 strlen(s1) 在语句 9 中被正确打印（参见程序输出）。请注意，s1 的长度声明为 6。程序如何能将 24 个字符放入 6 个位置？这实际上是编译器不检查的语义错误。运行时系统可以通过检查 strcpy 中两个数组的大小和长度来处理该错误，并防止将较长的数组字符串复制到较短的数组中。然而，这类检查会减慢程序的执行速度，C 语言的设计者决定将责任留给程序员！作为程序员，你应该知道两个数组的长度。如果你真的不知道，可以始终使用 strlen 函数来查找长度；例如，你可以使用以下语句替换语句 6：

```
if (sizeof(s1) >= strlen(p1)) strcpy(s1, p1); else printf("error\n");
```

我们仍未回答如何将 24 个字符放入 6 个位置的问题。实际情况是，18 个额外字符被追加到 6 个声明的内存位置中，如图 2.11 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_78_0.png)

## 图 2.11. strcpy 操作可能非法使用超过声明的空间。

在执行 strcpy 之前，s1 包含 5 个字符，s1 的大小为 6，如声明中所指定。执行 strcpy 后，一个 23 个字符的字符串被复制到从地址 s1 开始的内存位置。显然，该字符串超出了 s1 大小的限制。这就是为什么我们仍然可以打印带有所有字符的字符串 s1，因为 printf 函数从 s1 开始，并在检测到字符 '\0' 时停止。

问题在于，超出声明边界的内存使用对编译器和运行时系统都是未知的。请注意，在打印语句 10 的输出中，s1 的大小仍然是 6，即使已将一个 23 个字符长的字符串复制到 s1 中。有三种可能性：

- (1) 这些位置未分配给任何变量，你很幸运；
- (2) 这些位置已分配给其他变量，你已覆盖了这些变量的值；
- (3) 这些位置已分配给其他变量，你的值稍后会被覆盖。

在情况 (2) 和 (3) 中，你的程序可能会崩溃，或者更糟的是，表面上运行正常但产生未被发现的错误结果，并造成更严重的后果。我们在第 1 章中解释过，C/C++ 使用弱类型检查。如你所见，C/C++ 在运行时检查方面也较弱，这将巨大的责任留给了程序员。

现在我们继续讨论示例。在语句 11 中，“temp = s1;” 意味着将 s1 的地址（或第一个元素 s1[0] 的地址）赋值给指针变量 temp。请注意，我们使用 &x 来获取简单变量 x 的地址，而只需使用数组名 s1 即可获取数组 s1 的地址



（或数组第一个元素的地址）。在某些 C 编译器中，你可以使用 `&s1` 或 `s1` 来获取数组 `s1` 的地址。但是，在 C++ 中，你只能使用数组名来获取数组的地址。请还注意，`temp = s1;` 与 `temp = &s1[0];` 相同，因为 `s1[0]` 是字符类型的简单变量，而不是数组（参见语句 14 中的用法）。在 for 循环的下一部分中，我们使用 `temp < s1+strlen(s1);` 来测试 `temp` 的值（地址）是否小于 `s1` 的初始地址加上 `s1` 的长度。然后我们在下一部分中递增 `temp`。

在语句 12 中，我们执行 `'*temp += 1;'`，这意味着我们递增指针变量 `temp` 所指向的值。该语句与 `(*temp)++` 相同，但与 `*(temp++)` 不同，后者递增指针值，而不是所指向的值。请注意，`**temp++` 与 `*(temp++)` 相同，因为一元运算符 `*` 和 `++` 在同一优先级别上操作。但是，它们从右到左结合！因此，在 `**temp++` 中，`temp` 在 `*` 之前与 `++` 结合，因此 `*(temp++)` 被求值为 `**temp++`。

语句 13 将打印字符串，其中每个字符都更改为 ASCII 码中的下一个字符。例如，`s` 更改为 `t`，`h` 更改为 `i`，`i` 更改为 `j`，等等。

语句 14 等同于语句 11，语句 12 在结构上等同于语句 13，并且它反转（解密）了语句 12 中的加密。语句 16 打印解密后的字符串，该字符串与加密前的字符串相同。

迄今为止，我们一直在讨论基于数组的字符串，现在我们转而讨论基于指针的字符串。

在语句 17 中，我们尝试执行语句 6 中所做的操作：将 `p2` 字符串复制到 `s2`。但是，此尝试会导致编译错误。因此，我们注释掉了该语句，以便继续处理其他语句。此编译错误的原因是 `s2` 是指针变量，且未为字符串分配内存。在第 2 行的声明中，`char ... *s2=0;` 表示 `s2` 被声明为指向 char 的指针变量，并且指针初始化为 0。它不表示指针初始化为字符串 "0" 的地址。但是，如果我们使用 `char ... *s2="0";`，则表示指针初始化为字符串 "0" 的地址。

在语句 18 中，我们将 `q2` 赋值给 `s2`。我们将 `q2` 的值（一个指针值）赋给指针 `s2`。两个指针都指向同一个字符串。这里仅涉及指针操作。未执行字符串复制，如图 2.12 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_79_0.png)

图 2.12. 两个指针 q2 和 s2 都指向同一个字符串。

语句 19 打印 `s2` 所指向的字符串及其长度。语句 20 不打印字符串的大小；相反，它打印指针变量的大小，即 4 字节（与整数的大小相同）。

语句 21 与语句 11 和 14 类似。语句 22 尝试修改 `temp` 所指向的字符，就像我们在语句 12 和 15 中所做的那样。但是，我们会遇到运行时错误。在 C/C++ 中，如果将字符串赋给基于指针的字符串变量，则该字符串是字符串字面量，不能修改。如果我们尝试修改它，将会遇到运行时错误。因此，我们注释掉了该语句，以便继续编译其他语句。

虽然我们不能修改初始化为基于指针的字符串的字符串，但如果将其复制到数组中，则可以修改该字符串。语句 23 将基于指针的字符串 q2 复制到 s1，然后我们可以在语句 24 和 25 中修改 s1 中的字符串。语句 26 打印修改后的字符串。

通过此示例，我们解释了 C/C++ 中字符串的以下方面。

- 我们可以使用字符数组来声明字符串变量，并将字符串变量初始化为字符串字面量。我们可以作为数组元素访问（读取和写入）字符串中的字符。我们可以将数组（字符串）的初始地址赋给指针变量，并使用此指针访问（读取和写入）字符串中的字符。
- 我们可以使用指向字符类型的指针来声明字符串变量，并将字符串初始化为字符串字面量。我们可以读取字符串中的字符，但不能修改字符。
- 我们可以将基于指针的字符串复制到数组中，并可以修改数组中的字符。

多维数组在内存中存储为其元素序列或一维数组，可以使用指针轻松处理。我们从字符的 2-D 数组示例开始。

```
#include <stdio.h>
void main(void) {
    char *p = 0, ma[2][4]; // declare a 2x4 array of characters
    ma[0][0] = 'C'; ma[0][1] = 'a'; ma[0][2] = 'r'; ma[0][3] = 'B';
    ma[1][0] = 'i'; ma[1][1] = 'k'; ma[1][2] = 'e'; ma[1][3] = '\0';
    p = &ma[0][0];
    while (*p != 0) {
        printf("%c", *p);
        *p = *p+1;
        p++;
    }
    printf("\n");
    p = &ma[0][0];
    while (*p != 0) printf("%c", *p++);
}
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_80_0.png)

在上面的示例中，声明并初始化了一个 2-D 数组。我们使用指针变量 p 遍历每个元素，给每个元素加 1。打印加法前后的字符，程序输出如截图所示。

我们还可以定义 3-D 数组。下面的代码定义了一个字符串的 2-D 数组。由于字符串是字符数组，因此该数组实际上是字符的 3-D 数组。

由于我们使用字符串值初始化 2-D 数组，因此空终止符会追加到每个字符串的末尾。要打印这些字符串，我们使用字符打印，因此使用 3-D 数组元素 ma[i][j][k] 来打印每个字符。我们使用 ma[i][j][k] != '\0' 作为最内层 for 循环的终止条件。另一种选择是在最内层 for 循环的条件中使用字符串长度操作 strlen()：for (k=0; k < strlen(ma[i][j]); k++)。

```
#include <stdio.h>
void main() {
    char *ma[2][4] = {{"Car", "Bike", "Boat", "Plane"},
                      {"Horse", "Cow", "Dog", "Cat"}};
    int i=0, j=0, k=0;
    for (i=0; i<2; i++) {
        for (j=0; j<4; j++) {
            for (k=0; ma[i][j][k]!='\0'; k++)
                printf("%c", ma[i][j][k]);
            printf("\n");
        }
        printf("\n");
    }
}
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_81_0.png)

我们还可以使用指针操作来访问 3-D 数组，通过操作 char *p = ma[i][j] 获取每个字符串的地址，然后打印每个字符串，如下面的代码所示。

```
#include <stdio.h>
void main() {
    char *ma[2][4] = {{"Car", "Bike", "Boat", "Plane"},
                      {"Horse", "Cow", "Dog", "Cat"}};
    int i = 0, j = 0, k = 0;
    char *p = 0;
    for (i = 0; i<2; i++) {
        for (j = 0; j<4; j++) {
            p = ma[i][j]; // Do not use &ma[i][j]
            printf("%s\n", p); // print string
            while (*p!=0)
                printf("%c", *p++); // print char
            printf("\n");
        }
    }
    printf("\n");
}
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_81_1.png)

每个单词都被打印两次，因为我们使用了两种不同的方式来打印单词。首先，我们将整个单词作为字符串打印，然后在 while 循环中打印字符串的每个字符。请注意，我们使用 p = ma[i][j]; 而不是 p = &ma[i][j];，因为 2-D 数组的元素是字符数组，而数组名是数组的初始地址。

在 C++ 中，你可以使用所有 C 函数进行字符串处理。但是，添加了 C++ 库 <string> 以允许在不显式声明字符数组的情况下进行字符串声明和处理。下面的代码展示了使用 string 库的示例。

```
#include <iostream>
#include <string> // This is the library for C++ string operations
using namespace std;
```





```cpp
void main() {
 string cat1 = "Max", cat2, temp; int length;
 cout << "please enter a name for a cat" << endl;
 cin >> cat2;
 temp = cat1; cat1 = cat2; cat2 = temp; // swap the names of cat1 & cat2
 // One can also treat the string as an array of characters
 length = cat1.size();
 cout << "The length of cat1 is: " << length << endl;
 for (int i = 0; i < length; i++)
 cout << cat1[i];
 cout << endl;
 }
```

请注意，我们不需要使用 strcpy；相反，可以直接使用赋值 cat1 = cat2 将 cat2 的内容复制到 cat1 中。与使用 strlen(cat1) 或 sizeof cat1 不同，我们使用 cat1.size()，其中 cat1 是一个对象，.size() 是该对象的成员函数。我们将在下一章详细讨论类和对象。程序的控制台输出如下：

![](img/2d62ff58ee858b9744f03ead2bbceaf2_82_0.png)

### 2.4.4 常量

大多数编程语言都允许声明常量。然而，其实现取决于语言定义和编译器技术。

C/C++ 提供了三种不同的引入常量的方式：

- **宏**：如第 1.4.2 节所述，我们可以使用宏定义来引入常量。常量会在预处理时替换名称。宏常量的优点是效率高。小常量可能适合立即数类型的机器指令，从而节省一次内存访问。缺点是宏的定义方式与变量的声明和初始化方式不同（非正交）。
- **const 限定符**：常量是程序不可修改的“变量”。优点是常量的声明和初始化方式与变量相同（正交）。然而，访问常量需要内存访问（较慢）。我们将在本节讨论这种常量。
- **枚举常量**：我们可以通过定义枚举类型变量来引入常量。该主题将在下一节讨论。

在 C/C++ 中引入常量的最简单方法是在变量声明前使用限定符 const。

```cpp
const int min = 5, max = 100, pi = 3.14159265358979;
const char x = 'a', y = 's';
```

常量提高了程序的可读性。例如，语句
if (x >= min && x <= max) x = x*x*pi;
比下面的语句更容易理解：

```cpp
if (x >= 5 && x <= 100) x = x*x*3.14159265358979;
```

常量还能防止我们犯语义错误。例如，如果我们尝试在如下语句中修改常量：

```cpp
max = max + 10;
```

编译器会报编译错误，因为 max 是常量。

由限定符 const 定义的常量实际上是一个“常量变量”，因此它具有内存地址。我们可以对常量应用解引用运算符。例如，语句

```cpp
temp = &max;
```

将把常量 max 的内存地址放入指针变量 temp 中。

在下面的示例中，我们演示了如果能绕过编译器的检查，甚至可以修改常量变量。

```cpp
void main() {
    const int max = 100;
    int *temp;
    // temp is a pointer to an integer
    //max = max + 10;    // Compilation error would occur
    temp = &max;         // assign the address of max to temp
    *temp = *temp + 10;  // max is modified through pointer temp
    printf("max = %d\n", max); // The output is: max = 110
}
```

自检问题：如果我们使用 “#define max 100” 来定义常量，会发生什么？语句 “temp = &max;” 会起作用吗？

通过这个示例，我们可以看到，由 const 限定符定义的常量实际上是一个变量。

它具有内存位置和内存地址，我们可以使用 & 运算符来获取其地址。

使用了编译器保护。如果你尝试修改 const 变量，将会发生编译错误。在某些编译器版本中，会给出警告而不是错误。

如果你能绕过编译器，它是可以被修改的；例如，使用别名，你可以修改 const 变量。

### 2.4.5 枚举类型

我们已经讨论了 C/C++ 中预定义的数据类型。大多数现代编程语言也提供机制（类型构造器），允许程序员定义更复杂的数据类型。我们将在本节讨论枚举类型，并在后续章节讨论其他复杂数据类型。

枚举类型通常用于可以取可枚举的有序值集合的变量。这些值中的每一个都被赋予一个名称，我们使用名称来访问对应的值。这些名称与从 0 开始的整数值关联。每个枚举类型都是一个不同的数据类型。

C/C++ 中的枚举类型使用关键字 enum 定义。例如：

```cpp
#include <stdio.h>
typedef enum {
    Sun, Mon, Tue, Wed, Thu, Fri, Sat
} Days;
Days x = Sun, y = Sat;
void main (void) {
while (x <= y) {
printf("%x = %d\t", x);
x++;
}
printf("\n");
}
```

Days 中的名称（常量）未初始化，整数将从 0 开始按给定顺序与每个名称关联。因此，上述类型定义定义了七个等价于以下内容的常量：

```cpp
const int Sun = 0;
const int Mon = 1;
const int Tue = 2;
const int Wed = 3;
const int Thu = 4;
const int Fri = 5;
const int Sat = 6;
```

程序的输出是

```
x = 0 x = 1 x = 2 x = 3 x = 4 x = 5 x = 6
```

我们也可以在定义中初始化名称。例如，如果我们按以下方式定义 Days

```cpp
typedef enum {
Sun = 1, Mon = 2, Tue = 3, Wed = 4, Thu = 5, Fri = 6, Sat = 7
} Days;
```

那么程序的输出将是

```
x = 1 x = 2 x = 3 x = 4 x = 5 x = 6 x = 7
```

我们现在展示一个更长的示例，演示枚举类型的用法。

```cpp
#include <stdio.h>
#include <time.h>
typedef enum {
red, amber, green
} traffic_light;
void sleep(int wait); // forward declaration
main() {
traffic_light x = red;
printf("Red:\tStop!\n");
while (1) {
switch (x) {
case amber:
sleep(1); //sleep 1 second
x = red;
printf("Red:\tStop!\n"); break;
case red:
    sleep(6); //sleep 6 second
    x = green;
    printf("Green:\tGo>>>\n"); break;
case green:
    sleep(12); //sleep 12 second
    x = amber; printf("Amber:\tBrake...\n");
}
}
void sleep(int wait) { // Sleep for a specified number of seconds.
    clock_t goal; // clock_t defined in <time.h>
    goal = wait * CLOCKS_PER_SEC + clock();
    while( goal > clock() )
}
}
```

在这个程序中，我们定义了一个名为 traffic_light 的枚举类型，包含三个可能的值：red、amber 和 green。我们可以改用 int 类型。然而，程序的可读性会降低且容易出错。输出快照如下所示。

```
Red: Stop!
Green: Go>>>
Amber: Brake...
Red: Stop!
Green: Go>>>
Amber: Brake...
...
```

在这个示例中，<time.h> 中的时间函数 clock() 用于获取从给定点开始的时钟周期数。该函数可用于测量任意两点之间的时间。例如，以下代码片段可以测量函数 foo() 所用的时间。

```cpp
c1 = clock(); // time stamp 1
foo();
c2 = clock(); // time stamp 2
interval = (double) (c2 - c1) / CLOCKS_PER_SEC; // time difference
```

此示例中计算的时间差以秒为单位。该方法的精度为 0.001 秒。

还有另一个时间函数 time() 可用于以秒为单位测量时间。以下代码展示了时间函数及其他相关函数的用法：

```cpp
#include <stdio.h>
#include <time.h>
main() {
int n; time_t start, finish; double result, duration;
time( &start ); // get the initial time
for( n = 0; n < 90000000; n++ )
result = 3.1415 * 2.23;
time( &finish ); // get the end time
duration = difftime( finish, start ); // compute difference
printf( "\nThe program takes %2.4f seconds\n", duration );
}
```

## 2.5 复合数据类型

在本节中，我们讨论由多种数据类型组成的复合数据类型，包括结构体、联合体、结构体数组、由指针连接的结构体链表以及文件类型。

### 2.5.1 结构体类型和填充

结构体使用关键字 struct 创建。定义结构体类型的一般方式是

```cpp
struct type_name {
    type field1;
    type field2;
    ...
    type fieldn;
} struct_variable_name;
```

例如：

```cpp
struct stype {
    char ch;
    int x;
} u, v; // We can declare variables of the type here.
void main() {
    struct stype s, t; // We can use the type to declare variables here too.
    ... // The keyword struct must be used before type name.
}
```

现在我们将学习一个带有结构体类型的示例。

```cpp
struct Contact { // define a type that can hold a person's detail
    char name[30];
    long phone;
    char email[30];
};
void main() {
    struct Contact x, y, z;
    strcpy(x.name, "Mike Smith");
    x.phone = 9650022;
    strcpy(x.email, "mike.smith@asu.edu");
    strcpy(y.name, "Jane Miller");
    y.phone = 9650055;
    strcpy(y.email, "jane.miller@asu.edu");
}
```





从示例中可以看出，我们使用 x.name 表示法来访问变量 x 的 name 字段。我们将在后续章节中看到更多结构体的示例，届时我们将结构体类型与数组和指针类型相结合。

处理器以字为单位读取整数和浮点数。如果结构体包含整数、指针或浮点数，则在 32 位计算机上结构体大小必须对齐为 4 的倍数，在 64 位计算机上必须对齐为 8 的倍数。考虑一台 32 位计算机。如果结构体具有一个整数、指针或浮点数类型的成员，且某个成员的总大小不是 4 的倍数，则需要填充来对齐内存中的数据。可能需要填充 1、2 或 3 个字节来填充结构体的一部分。请考虑以下代码片段：

```c
struct personnel {
    char name[16];
    int phone;
    char address[24];
    char gender; // F or M
    // char CSMajor; // Y or N
} person;
printf("struct size = %d", sizeof person);
```

如果你计算字节数，结构体变量 person 需要 45 个字节。但是，printf 将打印 person 的大小 = 48。

原因如下。结构体包含整数变量 phone。整数将在机器语言级别通过“Load Word”指令读取，因此整个结构体将使用 Load Word 指令读取。如下图内存映射所示，编译器将在字符类型变量之前添加三个字节，将字节变为四字节字。因此，person 变量的总大小为 48。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_87_0.png)

在代码中，取消注释这两行代码会向结构体中添加一个额外的字符变量，如下所示：

```c
struct personnel {
    char name[16];
    int phone;
    char address[24];
    char gender; // F or M
    char CSMajor; // Y or N
} person;
printf("struct size = %d", sizeof person);
```

结构体的总大小将保持不变，仍为 48。在这种情况下，三个字节的填充将减少到仅两个字节，如下图所示：

![](img/2d62ff58ee858b9744f03ead2bbceaf2_87_1.png)

编译器在分配内存时会保留结构体中变量的顺序。如果字符类型被字类型变量分隔，则需要多个填充。请考虑以下代码片段，其中变量 gender 被移至变量 phone 之前：

```c
struct personnel {
    char name[16];
    char gender; // F or M
    int phone;
    char address[24];
    char CSmajor; // Y or N
} person;
printf("struct size = %d", sizeof person);
```

内存映射如下：

| 16 字节 | 1 | 1 | 1 | 1 | 4 | 24 | 1 | 1 | 1 | 1 | 大小 = 52 |
|---|---|---|---|---|---|---|---|---|---|---|---|

编译器添加了两个各三个字节的填充，结果是一个 52 字节的结构体。这些示例表明，如果在结构体定义中将字符类型变量保持在一起，将产生更高效的代码。

填充仅针对字类型变量（如 int、float 和 指针）所需。如果结构体仅包含字符类型变量，则无论总大小是否为 4 的倍数，都不会添加填充。编译器将使用“Load Byte”指令读取仅包含字符（字节）类型的结构体。请考虑以下代码，其中删除了 int 变量 phone：

```c
struct personnel {
    char name[16];
    char gender; // F or M
    char address[24];
    char CSmajor; // Y or N
    char KnowJava; // Y or N
} person;
printf("struct size = %d", sizeof person);
```

程序将打印 person 的大小 = 43，这不是 4 的倍数。

请考虑 32 位计算机上的以下代码片段：

```c
struct contact {
    char name[30];
    int phone;
    char email[30];
} x;
```

变量 x 的大小是多少字节？直接相加 30+4+30 是不正确的。因为涉及整数类型，必须在 name 和 email 数组中各添加两个填充字节，因此变量 x 的总字节数为 68，而不是 64。但是，如果我们按顺序将 name 和 email 成员保持在一起，大小将变为 64。

### 2.5.2 联合体

联合体类型变量是一块共享内存区域，随着时间的推移，可以包含不同类型的值。在任何给定时刻，联合体只能包含一个值。程序员必须确保在适当的时间使用适当的类型。定义联合体类型的一般方式是

```c
union union_name {
    typefield1;
    typefield2;
    ...
    typefieldn;
} variable_name;
```

例如：

```c
union utype {
 char ch;
 int x;
} v;
void main(){
 union utype s, t; //We can use the type to declare variables here too.
 ... // The keyword union must be used before type name.
}
```

在此示例中，我们定义了一个名为 utype 的联合体类型，并声明了一个 utype 类型的变量 v。与结构体类型类似，我们可以在类型定义中拥有多个数据字段。在此示例中，有两个数据字段。字段变量 x 属于 int 类型，占用 32 位或 4 字节（在 32 位机器上），ch 占用 8 位或 1 字节。如果将联合体类型定义为结构体类型，变量 v 将分配 4+1 字节的内存。但是，在联合体类型中，所有数据字段共享相同的内存。如果这些数据字段需要不同大小的内存，则将分配数据字段中最大的大小，而较小的字段将占用内存的一部分。在此示例中，将分配 4 字节的内存，较小的字段 ch 将共享 x 的第一个字节。

访问联合体类型变量的方式与访问结构体类型变量类似。例如，

```c
v.x = 124000; // put an integer value into the data field x
v.ch = 'C'; // put a character value into the data field ch.
```

由于两个数据字段共享部分内存，第二次赋值将覆盖 v.x 的第一个字节，从而破坏 v.x 中的整数值。显然，如果我们不小心使用数据字段，很容易在编程中出错。

问题是，我们为什么需要这样一个不安全的数据结构？原因是它在某些情况下可能很有用。以下示例描述了这种情况，其中联合体类型变量使程序更加优雅。

假设我们想定义一个数据类型来存储大学中教职员工和学生的人员信息。教职员工和学生的 ID 号长度不同。大学里的人要么有教职员工 ID，要么有学生 ID。如果我们为教职员工 ID 和学生 ID 使用两个独立的数据字段，那么每条记录中只会使用这两个字段中的一个。如果我们只使用一个数据字段，并在 ID 号没有足够字符填满所有字节时留出额外字节，我们可能会失去对正在处理的是学生记录还是教职员工记录的判断。联合体类型将解决这个问题，如下程序所示：

```c
#include <stdio.h>
#include <string.h>
struct Personnel { // Define a structure type called Personnel
 char name[30];
 long phone;
 union identity { // Define a union type inside the structure type
     char facultyid[8]; // Two alternative data fields are defined here
     char studentid[12];
 } id; // We declare a variable of the union type here.
};
```

```c
main(){
    struct Personnel x, *p; // Declare a Personnel type variable and a
    pointer
    strcpy(x.name, "Mike Lee"); // Copy a name into the name field
    x.phone = 21400000; // Assign a number to phone field
    strcpy(x.id.studentid, "1999eas1234"); // Copy student ID
    printf("%x.id.studentid = %s\n", x.id.studentid);
    strcpy(x.name, "Jane Smi"); // Use the same x for a faculty record
    x.phone = 9659876;
    strcpy(x.id.facultyid, "cse1234");
    printf("%x.id.facultyid = %s\n", x.id.facultyid);
    p = &x;
    printf("%p->id.studentid = %s\n", p->id.studentid);
    printf("%p->id.facultyid = %s\n", p->id.facultyid);
}
```

在此示例中，同一个变量既用于学生记录也用于教职员工记录。不同的 ID 字段名称使我们能够区分正在处理的记录。在下一章中，我们将讨论 C++ 中的泛型类，这是一种将不同类与类引用关联的更通用的方式。

### 2.5.3 使用静态内存分配的结构体数组

如果将结构体类型与数组和指针类型相结合以形成结构体集合，结构体类型将更有意义。在以下示例中，我们定义了一个结构体数组以形成数据库。

在以下程序中，Contact 是一个具有三个数据字段的结构体类型。声明

```c
struct Contact ContactBook[max];
```

声明了一个包含 100 个条目的结构体数组。然后我们使用 tail 变量作为索引来访问数组的下一个未使用元素：ContactBook[tail]。图 2.13 显示了数组的结构。

由于数组元素是具有三个数据字段的 struct contact 类型，我们使用点表示法来访问第 i 个元素的数据字段：

```c
ContactBook[i].name
ContactBook[i].phone
ContactBook[i].email
```





![](img/2d62ff58ee858b9744f03ead2bbceaf2_91_0.png)

## 图 2.13. 结构体数组、其元素及元素的成员。

数组变量 ContactBook[max] 是一个全局变量，即位于所有函数之外的变量。全局变量的内存位置由编译器在编译时静态分配。我们将这种内存分配方式称为静态内存分配。在此示例中，编译器将在程序启动前分配一个包含 100（max）个元素的数组。假设长整型占用 4 字节，name 和 email 各占用 30 字节。那么一个数组元素所需的总字节数为 64 字节。包含 100 个元素的数组将占用 6400 字节。

```c
/* This program demonstrates how to define an array of structures.
 It statically allocates memory for the variables of structure type */
#include <stdio.h>
#include <string.h>
#define max 100
struct Contact { // define a node that can hold a person's detail
    char name[30];
    long phone;
    char email[30];
};
struct Contact ContactBook[max]; // an array of structures, 100 entries
int tail = 0; // tail is defined here as a global variable
void branching(char c); // forward declaration of a function
int insertion(); // forward declaration of a function
int search(); // forward declaration of a function
// void deletion(); // not implemented in this example
// void printall(); // not implemented in this example
void main() { // main() first prints a menu for selection
    char ch = 'a';
    while (ch != 'q') {
        printf("enter your selection\n");
        printf(" i: Insert a new entry\n");
        printf(" s: search an entry\n");
        printf(" d: delete an entry\n"); // not implemented
        printf(" p: print all entries\n"); // not implemented
        printf(" q: quit\n");
        fflush(stdin); // flush input buffer to make
        ch = getc(stdin); // sure getc reads correctly
        branching(ch);
    }
}
void branching(char c) { // branch to different tasks
    switch(c) {
    case 'i': insertion(); break;
    case 's': search(); break;
    case 'q': printf("You exit the program\n"); break;
    default: printf("Invalid input\n");
    }
}
int insertion() { // insert a new entry
    if (tail == max) {
        printf("There is no more place to insert\n");
        return -1;
    }
    else {
        printf("Enter name, phone, email\n");
        scanf("%s", ContactBook[tail].name);
        scanf("%d", &ContactBook[tail].phone);
        scanf("%s", ContactBook[tail].email);
        tail++;
        printf("The number of entries = %d\n", tail);
        return 0;
    }
}
int search() { // search and print phone and email via name
    char sname[30];
    int i;
    printf("please enter the name to be searched\n");
    scanf("%s", sname);
    for (i=0; i<tail; i++)
        if (strcmp(sname, ContactBook[i].name)== 0) {
            printf("phone = %d\n", ContactBook[i].phone);
            printf("email = %s\n", ContactBook[i].email);
            return 0;
        }
    printf("The name does not exist\n");
    return -1;
}
```

在下一章中，我们将详细讨论三种不同的内存区域：静态区、栈和堆，以及从这三个区域分配内存的机制，还有如何释放内存（垃圾回收）。

### 2.5.4 使用动态内存分配的链表

静态内存分配的优点在于，当我们想要在变量中存储数据时，变量的内存已经可用。问题是我们需要预先知道元素的最大数量，在某些情况下可以做到，而在另一些情况下则不行。如果我们高估了数据量，就会浪费内存。如果我们低估了数据量，就不得不停止程序、修改 max 值并重新编译程序。为了解决这个问题，我们可以使用动态内存分配，它通过函数调用在程序执行期间为变量分配内存。

在 C 语言中，用于动态分配内存的函数是

```c
void *malloc(size_t size);
```

该函数接受一个 size_t 类型的参数。size_t 类型通常是无符号整型。该参数指定要分配的字节数。例如，如果你需要为整型变量分配内存位置，则可以调用

```c
p = malloc(4);
```

然而，该语句仅在整型占用 4 字节的机器上才有效。如果你在字长不同的另一台机器上运行程序，该语句会导致问题。为给定类型的变量分配内存的更好方法是调用 malloc(sizeof(type_name))。例如，如果你需要为整型变量分配内存，最好这样做：

```c
p = malloc(sizeof(int));
```

malloc 函数返回指向内存起始地址的指针。如果运行时系统内存耗尽，它将返回 null。

请注意，这里的“void *”表示 malloc 函数返回一个通用指针，该指针可以指向任何数据类型的变量。之所以可能，是因为所有指针类型在结构上都是等价的，而 C 语言在类型检查中主要使用结构类型等价性。当然，你也可以进行显式类型转换，将通用指针类型转换为特定类型，以提高可读性，例如：

```c
p = (int *) malloc(sizeof(int));
```

这将返回值转换为整型指针。

在 C++ 中，引入了一个新的动态内存分配运算符：

```c
class_name *p = new class_name;
```

new 运算符为给定类的变量（对象）分配适当大小的内存，并返回该类的指针。Java 使用类似的运算符来动态分配内存。new 运算符将在下一章中详细介绍。

由于 malloc 函数返回通用指针，我们通常将动态内存分配与指针结合使用，以定义一组结构体。以下示例使用动态内存分配重新实现了结构体数组。

```c
/* This program demonstrates how to define a linked list of structures.
It dynamically allocates memory for the variables of structure type.
Only the parts that are different from the array of structure example
are given here. */
#include <stdio.h>
#include <stdlib.h> // used for malloc
struct Contact { // define a node holding a person's detail
    char name[30];
    long phone;
    char email[30];
    struct Contact *next; // pointer to Contact structure
} *head = NULL; //head is a global pointer to first entry
void branching(char c); // function forward declaration
int insertion();
int search();
// void deletion();
// void printall();

int insertion() { // insert a new entry at the beginning
    struct Contact *p;
    p = (struct Contact *) malloc(sizeof(struct Contact));
    if (p == 0) {
        printf("out of memory\n"); return -1;
    }
    printf("Enter name, phone, email \n");
    scanf("%s", p->name);
    scanf("%d", &p->phone);
    scanf("%s", p->email);
    p->next = head;
    head = p;
    return 0;
}

int search() { // print phone and email via name
    char sname[30];
    struct Contact *p = head;
    printf("Please enter the name to be searched\n");
    scanf("%s", sname);
    while (p != 0)
        if (strcmp(sname, p->name)== 0) {
            printf("phone = %d\n", p->phone);
            printf("email = %s\n", p->email);
            return 0;
        }
        else p = p->next;
    printf("The name does not exist\n");
    return -1;
}
```

在示例中，Contact 类型被重新定义，增加了一个名为 next 的额外字段：

```c
struct Contact *next; // pointer to Contact structure
```

next 字段是指向 Contact 类型变量的指针。我们使用它来形成链表。请注意，每当引用结构体类型时，都需要使用关键字 struct。

在 insertion 函数中，我们使用

```c
p = (struct Contact *) malloc(sizeof(struct Contact));
```

为 Contact 类型的变量分配适当大小的内存，并将这块内存的起始地址链接到指针变量 p。类型转换使得内存是为 Contact 类型变量分配的这一点更加清晰。使用 malloc(sizeof(struct Contact)) 而不是 malloc(68)，可以避免计算错误，特别是避免计算填充字节。

图 2.14 说明了插入过程。假设链表中已有两个节点，正在插入一个新节点。

此 insertion 函数将新节点插入链表的开头。你也可以将新节点插入末尾（或任何所需位置）。在这种情况下，可以使用一个临时指针（例如 temp），在执行插入之前将 temp 移动到最后一个节点，如下面的代码所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_95_0.png)

## 图 2.14. 在链表开头插入新节点。

```c
int insertion_at_end() { // insert a new entry at the end
    struct Contact *p, *temp;
    p = (struct Contact *) malloc(sizeof(struct Contact));
    if (p == 0) {
        printf("out of memory\n"); return -1;
    }
    printf("Enter name, phone, email \n"); scanf("%d", &p->phone); scanf("%s", p->email);
    p->next = 0;
    if (head == 0) head = p;
    else {
        while (temp->next != NULL) // Find the last node
            temp = temp->next;
        // Link the new node
        temp->next = p;
    }
}
```





通常，节点可以插入到链表中的任何位置。图 2.15 说明了插入过程。它包含三个步骤：（1）找到要插入新节点的位置。使用临时指针变量 temp 指向该位置。（2）将新节点的 next 指针设置为 temp 指向的节点的下一个节点。（3）将 temp 指向的节点的 next 指针设置为新节点。

在之前的结构体数组示例中，我们使用点表示法来访问结构体变量的数据字段。当引用由指针变量指向的结构体的数据字段时，情况有所不同。我们改用箭头运算符（有时称为指针成员运算符）；也就是说，我们使用

```
p->name
p->phone
p->email
p->next
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_96_0.png)

图 2.15. 在链表中间插入新节点。

以访问由 p 指向的 Contact 结构体变量的四个字段。这种区分是必要的，因为它们的含义不同。请查看这段代码：

```
struct Contact *p, q;
p = (struct Contact *) malloc(sizeof(struct Contact));
strcpy(p->name, "smith"); // or strcpy(*p.name, "smith");
strcpy(q.name, "miller");
free(p); // return the memory allocated by malloc to the memory heap
p = &q; // p is now pointing to variable q.
```

在示例中，p 是指向 Contact 结构体变量的指针，p 仅分配了 4 字节的内存，而 q 是 Contact 类型的变量名，如图 2.16 所示。编译器已为 q 分配了可容纳所有四个数据字段的完整内存。因此，我们可以直接将名称“miller”复制到 q 的 name 字段中。在向 p 指向的变量复制任何内容之前，必须先使用 malloc 为该变量获取内存。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_97_0.png)

图 2.16. 变量 q 是静态分配的，而 p 指向的变量是动态分配的。

示例中的最后一条语句将 q 的地址赋给 p。现在 p 指向变量 q。换句话说，现在 q 有了另一个名字，即 *p。如果在将 q 的地址赋给 p 之前，我们不释放（删除）p 指向的 Contact 变量，该变量将完全无法访问，并成为一片垃圾。“free”函数实际上正在执行垃圾回收的工作。

函数 free(p) 与 p = malloc(size) 相反，因为它将与 p 关联的内存返回到堆（即空闲内存池）。如果我们不断使用 malloc 从堆中获取内存，但不回收垃圾，堆最终将被耗尽，从而导致内存不足。不回收垃圾也称为内存泄漏。以下示例展示了删除链表时的内存泄漏。

假设你想删除由 head 指向的整个链表。如果你简单地将 head = NULL，链表将变成空列表。但是，链表中所有节点使用的内存将变成无法回收的垃圾。以下操作的结果是什么？

```
free(head);
head = NULL;
```

这段代码仅会释放第一个节点使用的内存。所有其他节点使用的内存将变成无法回收的垃圾。删除整个链表的正确方法是使用循环释放每个节点，如以下代码片段所示。

```
temp = head;
while (temp != NULL) {
    temp = temp->next;
    free(head);
    head = temp;
}
```

垃圾回收和内存泄漏将在下一章的内存管理部分讨论。

### 2.5.5 双向链表

遍历链表时，你可以轻松地将 temp 指针从头指针向前移动到链表末尾。但是，你不能沿链表向后移动指针。如果你需要一个既能向前又能向后移动的数据结构，双向链表是一个不错的解决方案。

双向链表节点有两个指针，分别指向前一个节点和下一个节点。以下代码展示了一个双向链表的简单示例。给出了一个插入函数，它按名称在排序位置插入新节点。Node 结构体的 id 自动生成，名称从键盘输入。该程序可以与单向链表的完整程序结合使用，以实现完整功能。

```c
#include <stdio.h>
#include<string.h>
#pragma warning(disable: 4996) // disable warning in Visual Studio
struct Node {
    int id;             // int size is 4 bytes
    char *name;         // name is a pointer, not an array
    struct Node* previous; // pointer to previous node
    struct Node* next;     // pointer to next node in list
};
struct Node *head = NULL, *tail = NULL;
int insertion(int i, char* n) {
    struct Node *temp = (struct Node*)malloc(sizeof(struct Node));
    if (temp == NULL) {
        printf("out of memory\n"); return -1;
    }
    temp->id = i;
    temp->name = n;
    if (head == NULL) { // Case 0: the linked list is empty
        head = temp;
        head->next = NULL;
        head->previous = NULL;
        tail = temp;
        return 0;
    }
    else { // Case 1: The list is not empty, insert at the beginning
        if (strcmp(temp->name, head->name) < 0) {
            temp->next = head;
            head->previous = temp;
            head = temp;
            head->previous = NULL;
            return 1;
        }
    }
    struct Node *iterator = head;
    struct Node *follower = iterator;
    while (iterator != NULL) { // Case 2
        if (strcmp(temp->name, iterator->name) < 0) {
            temp->next = iterator;
            iterator->previous = temp;
            temp->previous = follower;
            follower->next = temp;
            return 2;
        }
        follower = iterator;
        iterator = iterator->next;
    }
    follower->next = temp; // Case 3
    temp->previous = follower;
    temp->next = NULL;
    tail = temp;
    return 3;
}

int main() {
    int identity = 0;
    char *name1 = malloc(32);
    char *name2 = malloc(32);
    char *name3 = malloc(32);
    struct Node *temp1, *temp2;
    printf("Please enter 3 names:\n");
    scanf("%s", name1); // enter John
    scanf("%s", name2); // enter Mary
    scanf("%s", name3); // enter David
    insertion(identity++, name1);
    insertion(identity++, name2);
    insertion(identity++, name3);
    temp1 = head;
    temp2 = tail;
    printf("ID = %d, name = %s\n", temp1->id, temp1->name);
    printf("ID = %d, name = %s\n", temp1->next->id, temp1->next->name);
    printf("ID = %d, name = %s\n", temp2->id, temp2->name);
    return 0;
}
```

请注意，主程序中 name1、name2 和 name3 使用了动态内存。这是为了保持链表中的内存。如果为名称使用局部变量，当函数退出时，内存将超出作用域。内存管理将在下一章详细介绍。程序的输出如下：

```
Please enter 3 names:
John
Mary
David
ID = 2, name = David
ID = 0, name = John
ID = 1, name = Mary
```

### 2.5.6 栈

栈是一种可以包含一组有序项目的数据结构。这些项目的排列方式使得一个项目可以在同一端插入栈或从栈中移除。这一端称为栈顶。栈是计算机硬件和软件设计中最重要的数据结构之一。本节通过一个示例介绍栈的基本概念。栈的更多应用将在第 3 章学习内存管理时进一步讨论，在附录 A 的 A.2 节介绍基本计算机架构时讨论，以及在 A.3 节讨论汇编语言级别的函数调用实现时讨论。

与任何结构化数据类型或数据结构一样，栈是基于更简单的数据类型及其上的新操作定义的。

通常，栈是基于数组类型定义的。在栈上定义的基本操作是 **入栈**（将元素压入栈顶）和 **出栈**（从栈顶移除元素）。以下代码展示了栈的定义：

```
elementType stack[stackSize];
int top = 0;
void push(elementType Element) {
    if (top < stackSize) {
        stack[top] = Element;
        top++;
    }
    printf("Error: stack full\n");
}
elementType pop() {
    if (top > 0) {
        top--;
        return stack[top];
    }
    printf("Error: stack empty\n");
}
```

现在我们使用栈来实现一个四则运算计算器，支持浮点数的加法、减法、乘法和除法操作。实现的基本部分与上面的代码相同，只是 elementType 现在是 float，并且包含了四个额外的算术函数。执行操作时，数据首先被压入栈中。每次执行操作时，栈顶的两个数据项被弹出进行运算，结果再压回栈中。

```
#define stackSize 8 // a sample value
#include <stdio.h>
float stack[stackSize];
int top = 0;
void push(float Element) {
    if (top < stackSize) {
        stack[top] = Element;
        top++;
    } else
    printf("Error: stack full\n");
}
float pop() {



```c
if (top > 0) {
    top--;
    return stack[top];
} else
    printf("Error: stack empty\n");
}
float add() {
    float y;
    y = pop() + pop(); push(y);
}
float sub() {
    float y;
    y = pop() - pop(); push(y);
}
float mul() {
    float y;
    y = pop() * pop(); push(y);
}
float div() {
    float y;
    y = pop() / pop(); push(y);
}
void main() {
    float x1 = 1.5, x2 = 2.5, x3 = 3.5, x4 = 4.5, x5 = 5.5, x6 = 6.5;
    push(x1); push(x2); push(x3);
    push(x4); push(x5); push(x6);
    add(); sub(); mul(); div(); add();
    printf("final value = %f\n", pop());
}
```

main 中由 add()、sub()、mul()、div() 和 add() 这一序列操作计算出什么？图 2.17 显示了每次 push 操作后和每次算术操作后的栈状态。初始时，栈顶 top = 0。每次 push 操作后它递增。在每次算术操作中，执行两次 pop 操作和一次 push 操作，导致 top 减小 1。最终计算出的值为 12.0。在 printf 语句中执行的 pop 操作后，top 返回到零。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_102_0.png)

图 2.17. 每次操作后的栈状态。

## 2.6 标准输入和输出、文件及文件操作

迄今为止，我们已讨论使用内存（变量）来存储数据。然而，内存只是存储数据的临时场所。当我们退出程序时，分配给程序的所有内存都会被操作系统回收以供重复使用。如果我们的程序有需要存储以供将来使用的数据，我们需要将数据存储到计算机的永久存储——磁盘中。

### 2.6.1 文件及文件操作的基本概念

存储在磁盘上的数据被组织为文件。我们将文件视为一种结构化数据类型，并使用指向 FILE 类型对象的指针来访问文件中的数据，该指针记录了控制数据流所需的所有信息。

众所周知，磁盘操作极其缓慢，比内存操作慢上百万倍，因为这涉及磁盘的机械旋转和读写磁头的滑动。挑战在于加快文件操作速度。解决方案是在内存中使用缓冲区来保存大块数据（例如，1024 字节）。每次磁盘操作都会传输一个数据块，而不是一个字节或一个字的数据。图 2.18 展示了读写操作的实现方式。

对于读取操作，过程如下：

- 声明一个指向 FILE 类型的指针 f；
- 以读取方式打开文件：创建一个可以容纳一块字节（例如，1024 字节）的缓冲区；
- 将文件的第一个块复制到缓冲区中；
- 程序使用指针读取缓冲区中的数据；
- 当指针移动到缓冲区末尾时，将下一个块复制到缓冲区中；
- 使用完毕后关闭文件。

对于写入操作，过程如下：

- 声明一个指向 FILE 类型的指针 f；
- 以写入方式打开文件：创建一个可以容纳一块字节（例如，1024 字节）的缓冲区；
- 程序使用指针将数据写入缓冲区；
- 当缓冲区满时，将该块复制到磁盘；
- 将指针移回开头以进行更多写入操作；
- 使用完毕后关闭文件。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_103_0.png)

图 2.18. 文件读写操作。

### 2.6.2 C 中的文件操作

本节我们将重点介绍 C 语言的文件操作，并在下一章讨论 C++ 的文件操作。我们将使用以下示例来演示基本的文件操作，包括打开、读取、写入和关闭文件。

```c
// demonstrate the use of fopen, fclose, feof, fgetc and fputc operations
#include <stdio.h>
#include <string.h>
// This function reads all characters in a file and puts them in a string
void file_read(char *filename, char *str) {
    FILE *p;
    int index=0;
    p=fopen(filename, "r"); // Open the file for "read".
    // Other options are "w" (write), "a" (append), and "rw" (read & write).
    while(!feof(p)) // while not reaching the end-of-file character
        *(str+index++)=fgetc(p); // read a character from file and put it
                                 // in str. p is incremented automatically.
    str[index]='\0'; // add the null terminator
    puts(str); // print str. You can use printf too.
    fclose(p); // close the file
}
// This function creates a new file (or opens an existing file), and then
// stores (puts) all characters in the string str into the file.
void file_write(char *filename, char *str) {
    int i, l;
    FILE *p;
    p=fopen(filename, "w"); // open/create a file for "write".
    l = strlen(str); // get string-length
    for(i=0;i<l;i++)
        fputc(*(str+i),p);         // write a character to the file pointed
                           // by p. p is incremented automatically.
    fclose(p);                 // Close the file.
}
```

```c
// This function cipher-encrypts the string in variable str.
void encrypt(int offset, char *str) {
    int i,l;
    l=strlen(str);
    printf("original str = \n%s\n", str);
    for(i=0;i<l;i++)
    {
        str[i] = str[i]+offset;
        printf("encrypted str = \n%s \nlength = %d\n", str, l);
    }
}
```

```c
void main() {
    char filename[25];
    char strtext[1024];
    printf("Please enter the name of the file to be read\n");
    // you should enter the name of an existing text file, e.g., letter1.txt
    scanf("%s", filename); //Read a line till the end-of-line "\n"
    file_read(filename, strtext); //read text from file & put it in strtext
    encrypt(5, strtext); //manipulate the string strtext
    printf("Please enter the name of the file to be written\n");
    scanf("%s", filename); //Read a line till the end-of-line "\n"
    file_write(filename, strtext); //write the text into the given file
}
```

该程序首先从键盘获取一个文件名，读取该文件（我们假设文件存在），并将文件的全部内容放入字符串变量 strtext 中。然后我们调用 encrypt 函数对字符串进行加密。最后，我们将加密后的字符串写入另一个文本文件。

在程序中，我们使用以下基本的文件打开操作：

```c
p = fopen(filename, "r");
```

以“读取”模式打开文件。指针 p 指向文本文件（缓冲区）中的第一个字符。其他模式选项包括用于“写入”的“w”以及用于在文件末尾“追加”数据的“a”。除了这些模式外，还可以在 mode 中包含以下字符以指定换行符的转换模式：“t”：以文本（转换）模式打开。在此模式下，输入时 CTRL+Z 被解释为文件结束字符。“b”：以二进制（未转换）模式打开，涉及回车和换行符的转换被禁止。字母“b”必须放在 mode 字符串的末尾。如果要以读写方式打开文件，可以使用“+”。表 2.4 总结了模式定义：

| 模式 | 说明 |
|------|-------------|
| r | 以读取方式打开现有文件。 |
| w | 以写入方式打开文件。如果文件不存在，则创建新文件。如果文件存在，其内容将被清空，文件被写为空。 |
| a | 以追加方式打开文件。如果文件不存在，则创建新文件。 |
| r+ | 以读写方式打开现有文件。 |
| w+ | 与 w 模式相同，但允许同时进行写入和读取。 |
| a+ | 与 a 模式相同，但允许追加和读取。 |
| b | 二进制模式。字母 b 可以出现在末尾或 + 之前，例如，w+b 和 wb+ 都可以接受。 |

表 2.4. 文件操作模式。

打开文件后，我们可以使用函数

```c
ch = fgetc(p);
```

从文件中读取第一个字符。每次调用 `fgetc` 后，指针会自动移动到下一个位置，准备读取下一个字符。另一个函数是

```c
fputc(ch, p);
```

它将参数 `ch` 中的字符放入由 `p` 指向的文件位置。

完成文件操作（读取或写入）后，必须使用文件关闭操作关闭文件

```c
fclose(p);
```

如果文件未关闭，操作系统用于标识文件的文件描述符将不会被释放。操作系统可以分配的文件描述符总数通常非常有限。例如，在 Unix 操作系统中，文件描述符必须在 0 到 20 之间。文件描述符 0、1 和 2 保留给三个系统文件：标准输入、标准输出和标准错误输出，因此仅剩下 18 个文件描述符供所有同时使用操作系统的用户使用。如果没有可用的文件描述符，操作系统将无法为任何用户应用程序打开任何文件。

在上述程序示例的语句 `scanf("%[^\n]s", filename)` 中，控制序列 `[^\n]` 确保 `scanf` 读取直到换行符 `\n`，包括行中的空格。

其他文件操作包括：

- fread(buffer, size, count, fileName); // 非格式化读取
- fwrite(buffer, size, count, filename); // 非格式化写入
- scanf(控制序列, 参数列表); // 来自键盘的格式化输入
- printf(控制序列, 参数列表); // 向屏幕的格式化输出
- fscanf(filename, 控制序列, 参数列表);
- // 该函数与 scanf 相同，只是它从文件输入
- fprintf(filename, 控制序列, 参数列表);
- // 该函数与 printf 相同，只是它向文件输出

函数 `fread` 和 `fwrite` 的定义如下：

```c
size_t fread(void *buffer, size_t size, size_t count, FILE *fileName );
size_t fwrite(const void *buffer, size_t size, size_t count, FILE *fileName );
```





// Using these two functions requires including a <stdio.h> header

这些函数定义在标准库 stdio.h 中。函数 fread 返回实际读取的完整项目数，如果发生错误或在达到 count 之前遇到文件末尾，则该数可能小于 count。你可以使用 feof 或 ferror 函数来区分读取错误和文件末尾条件。如果 size 或 count 为 0，fread 返回 0，且缓冲区内容保持不变。

函数 fwrite 返回实际写入的完整项目数，如果发生错误，则该数可能小于 count。此外，如果发生错误，无法确定文件位置指示器。

函数中的参数指定如下：

- 1. buffer: 指向源变量（用于 fwrite）或目标变量（用于 fread）的指针
- 2. size: 项目大小（字节）
- 3. count: 要读取或写入的最大项目数。通常，使用 1。
- 4. fileName: 指向 FILE 结构的指针

以下代码段展示了 fread 和 fwrite 的应用。它包含两个函数。save_file 函数将节点链表保存到名为 fileName 的文件中，load_file 函数读取名为 fileName 的文件，并根据保存的数据重建链表。该代码段演示了如何将字符串和整数写入文件及从文件读取。

```
// demonstrate the use of fopen, fclose fread and fwrite operations
void save_file() {
FILE *fileName;
person *node;
char ch;
long sid;
fileName = fopen(file_name, "wb"); // w for write, b for binary mode
if(fileName != NULL) {
node = head;
while(node != NULL) {
fwrite(node->getName(), 30, 1, fileName);
fwrite(node->getBirthday(), 11, 1, fileName);
sid = node->getId();
fwrite(&sid, sizeof(long), 1, fileName); // binary write
node = node->getNext();
}
}
else
printf("ERROR - Could not open file for saving data !\n");
}
void load_file() {
FILE *fileName;
person *node, *temp;
char sname[30];
char sbirthday[11];
long sid;
fileName = fopen(file_name, "rb"); // r for read, "b" for binary
if(fileName != NULL) {
    while(fread(sname, 30, 1, fileName) == 1) {
        fread(&sbirthday, 11, 1, fileName);
        fread(&sid, sizeof(long), 1, fileName); // read binary
        node = new person(sname, sbirthday);
        node->setId(sid);
        if(head == NULL)
            temp->setNext(node);
        else
            head = node;
        temp = node;
    }
    fclose(fileName);
}
}
```

我们已使用 scanf 和 printf 从键盘读取并向屏幕打印。事实上，在 C/C++ 中，键盘被视为只读文件（标准输入文件），屏幕被视为只写文件（标准输出文件）。它们的文件名分别为 stdin 和 stdout。

函数 fscanf 和 fprintf 是更通用的文件操作形式，我们可以在其中指定要读取和写入的文件。标准输入和输出函数 scanf 和 printf 是它们的特例，等价于

```
fscanf(stdin, control sequence, parameter list);
fprintf(stdout, control sequence, parameter list);
```

以下示例展示了 fprintf 和 fscanf 的应用。首先，将一个整数和一个浮点数写入名为 PersonData 的文件。然后关闭文件并重新打开以进行读取。将一个整数和一个浮点数分别读入两个变量 len 和 hei：

```
#include <stdio.h>
void main() {
FILE *fileID;
int length = 35429, len;
float height = 5.8, hei;
fileID = fopen("PersonData", "wb"); // open for write
if(fileID != NULL) {
    fprintf(fileID, "%d\n", length); // write an integer into a file
    fprintf(fileID, "%f\n", height); // write a float into a file
}
else
    printf ("ERROR - Could not open file for saving data !\n");
fclose(fileID);
fileID = fopen("PersonData", "rb"); // open for read
if(fileID != NULL) {
    fscanf(fileID, "%d", &len);     // read an integer from a file
    fscanf(fileID, "%f", &hei);     // read a float from a file
    printf("length = %d, height = %f\n", len, hei);
}
fclose(fileID);
}
```

在 C++ 中，定义了类似的输入和输出函数：

```
cin >>
cout <<
cin.ignore();
cin.get(strvar, strlen, achar);
cin.getline(strvar, strlen, achar);
```

C++ 输入、输出和文件操作的更多细节将在第 3 章中讨论。

### 2.6.3 C 中的刷新操作

在前述程序中，我们在使用 getc(stdin) 之前使用 fflush(stdin) 来删除分隔符（空格、换行符等）。原因是，格式化输入函数 scanf 只会读取到分隔符为止，并将分隔符留在输入缓冲区中。如果不调用 fflush(stdin)，剩余的分隔符将被非格式化输入函数（如 getc(stdin) 和 gets(stdin)）读取。因此，我们必须调用函数 fflush(stdin) 来刷新标准输入 stdin 的缓冲区。如果连续调用两个 scanf 函数则没有问题，因为格式化输入函数可以自动删除分隔符。与 fflush 等效的 C++ 函数是 cin.ignore，将在第 3 章中讨论。

C 风格的 fflush(stdin) 函数用于刷新输入缓冲区，以删除 scanf 操作后标准输入 stdin 缓冲区中剩余的分隔符。请考虑以下代码片段：

```
#include <stdio.h>
#pragma warning(disable: 4996) // comment out if not in Visual Studio
int main( ) {     // Test fflush() function
    char strvar[8], ch;
    scanf("%s", strvar);     // Enter: Hi
    printf("%s\n", strvar);
    //fflush(stdin);         // Try the program with and without fflush()
    ch = getc(stdin);        // enter a character 'x'
    printf("%c\n", ch);
    printf("%s\n", strvar);
}
```

带有 fflush()（已注释）和不带 fflush 的程序的输入和输出分别如下所示：

![](img/2d62ff58ee858b9744f03ead2bbceaf2_109_0.png)

![](img/2d62ff58ee858b9744f03ead2bbceaf2_109_1.png)

图 2.19 解释了为什么读取的字符 getc(stdin) 没有将字符读入变量 ch，通过说明上述程序执行过程中输入变量 strvar 和输入缓冲区的状态。请注意，scanf 操作完成后，换行字符 '\n' 仍留在缓冲区中，因此下一个输入字符会被追加到该字符上。getc 函数从输入缓冲区读取一个字符，将读取 '\n'，而没有机会读取键盘。结果，不需要输入，'\n' 被读入输入变量 ch，因此键盘操作被跳过。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_109_2.png)

图 2.19. 键盘与输入变量之间的输入缓冲区。

如果你的环境中不存在库函数 fflush，也可以编写自己的刷新函数来刷新文件缓冲区中的所有字符。以下代码片段展示了一个简单的实现：

```
void myFlush() { // Manually flush all characters in the stdin buffer
    int c;
    do {
        c = getchar();
    } while (c != '\n' && c != EOF); // EOF: End of File flag
}
```

当你从非格式化输入切换回格式化输入时，通常不需要将分隔符放回。但是，将被刷新的字符恢复是个好主意。你可以调用库函数 ungetc('\n', stdin) 将换行字符放回缓冲区。

## 2.7 函数与参数传递

函数（在某些其他编程语言中也称为过程或子程序）是必须显式调用的命名代码块。函数的目的有两个：

- 抽象：函数中的语句构成一个概念单元。
- 复用：函数中的语句可以在程序中多次执行。

作为程序的一部分，函数必须与程序的其余部分进行通信。要将值传入函数（传入），通常有两种方法：全局变量和参数传递。要将值从函数传出（传出），通常有三种方法：全局变量、参数传递和返回值。不同的编程语言具有不同的值传递策略和机制。

- 在 C/C++ 和 Java 等命令式及面向对象编程语言中，允许所有传入和传出方法的组合。
- 在 Scheme 或 Lisp 等函数式编程语言中，参数传递是唯一允许的传入方法，返回值是唯一允许的传出方法。
- 在 Prolog 等逻辑编程语言中，参数传递是唯一允许的传入方法，也是唯一允许的传出方法。

使用全局变量来传入或传出函数中的值会导致不想要的副作用，因此通常不建议使用全局变量来传递值。使用返回值将值从函数传出在概念上很简单。因此，我们将重点介绍用于向函数传入和传出值的参数传递机制。

讨论参数传递时，我们需要区分两种参数：形式参数和实际参数。形式参数是我们在声明（定义）函数时使用的参数。形式参数是函数的局部变量。实际参数是我们在调用函数时用来替换形式参数的值或变量。实际参数是在控制进入函数之前调用者的变量/值。控制进入函数后，它们成为函数的变量/值。

现在的问题是，如果我们在函数中修改形式参数，会发生什么？修改会对实际参数产生影响吗？问题的答案取决于我们使用的参数传递机制类型。最常用的参数传递机制是按值调用、按别名调用和按地址调用。

按值调用：形式参数是函数中的局部变量。它初始化为实际参数的值。它是实际参数的副本。修改形式参数对实际参数没有影响。换句话说，按值调用只能将值传入函数，但不能将值传出函数。使用按值调用的函数必须使用返回值将值传递到外部。按值调用的优点是没有副作用，被认为是可靠的编程实践。缺点是处理结构化数据类型不方便。

以下代码片段演示了通过全局变量和按值调用机制进行值传入：

```
#include <stdio.h>
int i = 1; // i is a global variable outside any function
foo(int m, int n) { // m and n are formal parameters
printf("i = %d m = %d n = %d\n", i, m, n);
i = 5; m = 3; n = 4; // Modify i, m and n.
```






```
printf("i = %d m = %d n = %d\n", i, m, n);
}
main() {
    int j = 2;       // j is a local variable, local to main() function
    foo(i, j);       // i and j are actual parameters of function foo
    printf("i = %d j = %d\n", i, j);
}
```

程序的输出是

```
i = 1 m = 1 n = 2
i = 5 m = 3 n = 4
i = 5 j = 2
```

由此可见，全局变量 i 在函数中被修改，并且离开函数后 i 仍保持修改后的值。另一方面，j 被传递给形式参数 n，并且 n 在函数中被修改。对 n 的修改不影响 j。

### 按别名传递

它也称为按引用传递或按变量传递。形式参数是实际参数的 *别名* 名称。按别名传递可以将值传入和传出函数。然而，它有一个副作用，即函数外部的变量可以被函数内部的操作更改。

对于按别名传递，形式参数和实际参数分别有两个名称，但只有一个变量（内存位置）。更改形式参数会立即更改实际参数。实际参数必须是一个变量。它不能是字面量，因为值不能有别名。此机制由 C++ 支持，但 C 不支持。

在按别名传递中声明形式参数 x 时，在参数前加上商业与符号：&x。以下代码演示了按别名传递机制的参数传递，其中 foo 函数的第二个参数是相应实际参数的别名：

```cpp
#include <iostream>
void foo(int, int &); // forward declaration
int i = 1;
void main() {
    int j = 2;       // j is a local variable, local to main() function
    foo(i, j);       // i and j are actual parameters of function foo
    printf("i = %d j = %d\n", i, j);
    foo(j, i);       // i and j are swapped
    printf("i = %d j = %d\n", i, j);
}
void foo(int m, int &n) { // call-by-alias is applied to parameter n
    printf("i = %d m = %d n = %d\n", i, m, n);
    i = 5; m = 3; n = 4; // Modify i, m and n.
    printf("i = %d m = %d n = %d\n", i, m, n);
}
```

程序的输出是

```
i = 1 m = 1 n = 2
i = 5 m = 3 n = 4
i = 5 j = 4    // notice that j is changed
i = 5 m = 4 n = 5
i = 4 m = 3 n = 4    // notice that i is changed immediately
i = 4 j = 4
```

此程序基本上与按值传递示例相同，只是在第一次调用中，foo 函数中对变量 n 的修改被传递给主程序中的变量 j，并在第二次调用 foo 时立即传递给 i。

### 按地址传递

它也称为按指针传递。实际参数的地址被传递到函数的一个局部变量中。实际参数可以是地址值或指针变量。可以使用地址直接修改地址所指向的实际参数。也可以修改存储在形式参数中的地址值。但是，此修改不会修改实际参数。事实上，对于指针变量本身，应用按值传递。在以下示例中，我们演示按地址传递的参数传递。

```c
#include <stdio.h>
void foo(int *n) {
    printf("n = %d\n", *n);    // print the variable value pointed to by n
    *n = 30;    // modify the variable value pointed to by n
    printf("n = %d\n", *n);    // print the variable value pointed to by n
again:
    n = 0;    // Modify the pointer itself.
}
void main() {
    int i = 15;
    foo(&i);
    printf("i = %d\n", i);
    i = 10;
    foo(&i);
    printf("i = %d\n", i);
}
```

程序的输出是

```
n = 15
n = 30
i = 30
n = 10
n = 30
i = 30
```

在主程序中，我们有一个局部变量 i，初始化为 15。然后我们使用 &i（即变量 i 的地址）调用函数 foo。实际参数是指向 i 的地址值（指针），而不是变量 i 本身。在函数定义体中，形式参数是一个指向整数的指针。我们使用指针修改 n 所指向的变量 *n，实际上就是 i。因此，我们间接修改了 main() 函数中的变量 i。当控制权退出函数时，i 仍保持修改后的值。作为函数中的最后一条语句，我们修改 n 本身。但是，当控制权退出函数时，此修改不会影响传递给 n 的地址值。如您所见，按地址传递和按值传递是相对的。如果我们的意图是将指针（地址值）所指向的变量传递给函数，则使用按地址传递。如果通过地址更改变量，则退出函数后变量仍保持修改后的值。另一方面，如果我们真正想要传递给函数的是地址值，而不是地址所指向的变量，那么我们实际上是在做按值传递。

按地址传递的另一个应用场景是：当我们想要将结构变量（数组、字符串或结构体）传递给函数时。传递结构变量的指针比传递结构本身更方便。

在 Java 中，参数传递受到以下限制：

- 如果参数是原始类型，只允许按值传递；
- 如果参数是基于类的类型，只允许按地址传递。

有些书籍说 Java 只支持按值传递。它们指的是传递给函数的指针变量（引用）本身。但是，由于传递引用变量的意图是访问引用所指向的对象，因此更好的说法是它支持按地址传递，而不是按值传递。请注意，Java 中的指针称为“引用”。但是，根据这里对按引用传递的定义，Java 对对象的参数传递不是按别名传递或按引用传递。

在 C/C++ 中，允许所有组合的参数传递。您可以将指针（按地址传递）或别名（按别名传递）传递给简单变量（例如整数类型），或者使用按值传递、按别名传递或按地址传递来传递复杂类型的变量。

以下程序展示了如何使用按地址传递将字符串传入和传出函数：

```c
// file name: strop.c
#include <stdio.h>
#include <string.h>
char *getString(char *str) { // The function returns a pointer to its parameter.
    return str; // returns a pointer.
}
void setString(char *str1, char *str2) { // Copy str2 into str1
    strcpy(str1, str2);
}
void main() {
    char *p, q[8] = "morning", *s = "hello";
    printf("s = %s\n", s);
    p = getString(s);
    printf("p = %s\n", p);
    setString(q, p); // q is the address of the array-based string
    printf("q = %s\n", q);
}
```

程序的输出是

```
s = hello
p = hello
q = hello
```

## 2.8 递归结构与应用

第 2 节讨论了 C/C++ 中的基本控制结构。本节研究复杂的递归结构。我们首先将递归结构与迭代结构进行比较。然后，我们制定编写递归函数的通用步骤。最后，我们使用一个较长的示例作为案例研究，逐步讲解设计步骤。第 4 章和第 5 章将学习更多递归示例。

### 2.8.1 循环结构与递归结构

如果函数调用自身，则该函数（或过程）被称为递归函数。递归函数可以在函数体中的任何位置（第一条语句除外）调用自身，且可以调用一次或多次。如果递归函数仅在最后一条语句中调用自身一次，则该函数被称为尾递归。尾递归具有最简单的结构。

图 2.20 比较了三种不同的重复结构：(a) while-do 循环、(b) 非尾递归和 (c) 尾递归。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_114_0.png)

图 2.20. 三种不同的重复结构。

虽然确实存在其他循环结构，如 for 循环和 do-while 循环，但 while-do 循环足以实现其他可能的循环结构。非尾递归将其循环体分为两部分，由递归调用分隔。第 1 部分首先重复执行 n 次，然后第 2 部分执行 n 次。重要的是要认识到，第 2 部分执行的次数与第 1 部分相同。部分完成的计算存储在堆栈上。当第 1 部分最终重复足够次数或满足停止条件时，控制权退出第 1 部分并进入第 2 部分。然后第 2 部分将执行相同次数，最后在第 2 部分结束时退出。

在尾递归的情况下，递归调用是最后一条语句，因此没有第 2 部分。如我们所见，一般递归结构与迭代循环结构非常不同。但是，尾递归结构与 while-do 循环具有完全相同的控制结构。换句话说，while-do 循环结构是递归结构的一种特例。我们将在第 4 章中看到，函数式编程语言可以将递归作为其唯一的重复结构，从语言中完全删除循环结构。




这里我们采用玻璃盒方法来理解递归函数；也就是说，我们试图通过理解函数的结构和控制流来研究递归。这是许多程序员采用的最常见方法之一。它对简单的递归函数效果良好。但是，如果递归函数体中有多个递归调用，结构将过于复杂，难以理解。我们将在本书中采用一种创新方法来研究递归函数：黑盒方法，也就是所谓的**抽象方法**。这种方法对简单和复杂的递归函数都效果良好。我们很快就会看到，这种方法更容易理解，也更容易应用于解决所有可能编程语言中的各种递归问题。

### 2.8.2 编写递归函数的精彩四步抽象方法

递归的概念可能不如迭代循环那么直观。但是，只要严格遵循**精彩四步抽象方法**，编写递归函数可以和编写迭代函数一样简单。该方法最初由本书作者之一在第一版中提出，并称为“编写递归过程的简单步骤”。所有学习该方法的学生都将其评为教授和学习递归最高效的方法，学生们称其为“精彩四步”。在第二版中，它被正式命名为精彩四步抽象方法，包含以下步骤：

- 1. **制定规模为 n 的问题：** 只有当你需要解决一个需要重复相同操作多次的问题时，递归才是必要的。我们假设重复次数为 n。在大多数情况下，n 是显而易见的。例如，如果我们想计算阶乘 n!，规模 n 已经给出。制定规模为 n 的问题仅仅是选择一个函数名，使用 n 作为参数，并定义函数的返回类型（而不是返回值）。这类似于在 C 语言中编写函数的前置声明。因此，阶乘问题的规模为 n 的问题是

  `int factorial(int n);`

- 2. **找到停止条件和对应的返回值：** 递归函数体应从检查停止条件开始。如果停止条件为真，函数返回对应的值并退出。否则，它调用自身。在大多数情况下，识别停止条件和对应值是微不足道的或已给出的。例如，`factorial(n)` 的停止条件是 `n == 0`，对应的值是 1。

- 3. **选择 m 并制定规模为 m 的问题：** 在制定好规模为 n 的问题后，规模为 m 的问题就很简单了：我们只需在规模为 n 的问题中将参数 n 替换为 m，其中 m < n。规模 m 由我们在一次迭代中能将问题规模减少多少决定。如果我们只能将问题规模减少 1，则 m 为 n-1，因此本步骤的任务是制定规模为 (n-1) 的问题。例如，规模为 (n-1) 的阶乘问题就是 `factorial(n-1)`。有时，我们可能需要找到一个不是 n-1 的 m。找到合适的 m 是特定于应用程序的。我们将在本节中举几个例子来说明这一点，并在第 4 章中学习更多示例。大多数难以理解递归的学生都误解了这一步：他们试图在此步骤中定义规模为 m 问题的解决方案或返回值！在此步骤中生成返回值既不可能也没有必要。我们在此步骤中关于返回值需要做的，与步骤 1 中所做的完全相同。我们只需假设规模为 m 的问题会返回一个值，并在步骤 4 中使用该值。例如，规模为 (n-1) 的阶乘问题的返回值是 `factorial(n-1)`。

- 4. **构建规模为 n 问题的解决方案：** 在此步骤中，我们将使用规模为 m 或规模为 (n-1) 问题的假设解决方案或返回值来构建规模为 n 问题的解决方案。同样，这是特定于应用程序的。对于阶乘问题，规模为 n 问题的解决方案是 n*factorial(n-1)。

有时，我们可能需要使用多个规模为 m 问题的返回值，其中 0 <= m < n（假设规模为 0 是停止条件），来构建规模为 n 问题的解决方案。

严格遵循这些步骤，我们可以如下定义完整的阶乘函数：

```
int factorial(int n) { // size-n problem
    if (n == 0) // Stopping condition
        return 1; // Return value at the stopping condition
    else
        return n * factorial(n - 1); //use size-(n-1) problem's assumed
    // solution to construct size-n problem's solution
}
```

### 2.8.3 汉诺塔

汉诺塔游戏是用于解释递归的一个很好的示例。如图 2.21 所示，游戏规则如下：

- 有三根柱子，n 个逐渐变小的圆盘最初放在左柱子上。如图 2.21 所示的示例中，n = 4。目标是将所有圆盘移到右柱子上。中心柱子可以用作辅助（备用）柱子。
- 圆盘可以从一根柱子移到另一根柱子。每次只能移动一个圆盘。
- 只能移动三根柱子中任意一根柱子顶部的圆盘。
- 绝不能将较大的圆盘放在较小的圆盘上。

现在我们遵循精彩四步抽象方法来为汉诺塔问题定义解决方案。

#### 1. 制定规模为 n 的问题

我们可以简单地将规模为 n 的问题制定为 void hanoi(int n)。但是，在返回值（解决方案）中，我们需要打印每一步如何将一个圆盘从一根柱子移到另一根柱子，并且需要为这三根柱子命名。我们可以将名称硬编码为 p1、p2 和 p3；或者 left、center 和 right。为了增加代码的灵活性，我们向函数添加三个参数，以便用户可以将不同的名称传入函数。因此，我们将问题制定为

```
void hanoitowers(int n, char *left, char *center, char *right);
```

请注意，该函数不返回值；相反，它打印如何将 n 个圆盘从左柱子移动到右柱子（使用中心柱子作为辅助）的指令（步骤）。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_117_0.png)

图 2.21. 汉诺塔问题的求解。

### 2. 找到停止条件和对应的返回值

停止条件是 n = 1。在这种情况下，规模为 1 的问题是 hanoitowers(1, left, center, right)，解决方案是打印 "move the disk from the left peg to the right peg"。

### 3. 选择 m 并制定规模为 m 的问题

由于每次只能移动一个圆盘，显然我们在一次迭代中只能将规模减少 1。此外，由于函数中有多个参数，我们可能会有多个规模为 (n-1) 的问题。以下是六个可能的规模为 (n-1) 的问题：

- (1) 将 n-1 个圆盘从左移到右，使用中心作为辅助：
  `hanoitowers(n-1, left, center, right)`

- (2) 将 n-1 个圆盘从左移到中心，使用右作为辅助：
  `hanoitowers(n-1, left, right, center)`

- (3) 将 n-1 个圆盘从中心移到左，使用右作为辅助：
  `hanoitowers(n-1, center, right, left)`

- (4) 将 n-1 个圆盘从中心移到右，使用左作为辅助：
  `hanoitowers(n-1, center, left, right)`

- (5) 将 n-1 个圆盘从右移到左，使用中心作为辅助：
  `hanoitowers(n-1, right, center, left)`

- (6) 将 n-1 个圆盘从右移到中心，使用左作为辅助：
  `hanoitowers(n-1, right, left, center)`

### 4. 构建规模为 n 问题的解决方案

使用规模为 (n-1) 问题的解决方案来构建规模为 n 问题的解决方案。

图 2.21 和左侧文本展示了我们如何基于规模为 (n-1) 和规模为 1 问题的解决方案来构建规模为 n 问题的解决方案，即，

```
hanoitowers(n-1, left, right, center) // move n-1 disks left -> center
hanoitowers(1, left, center, right) // move 1 disk left -> right
hanoitowers(n-1, center, left, right) // move n-1 disks left -> center
```

换句话说，规模为 n 问题的解决方案是：(1) 将 n-1 个圆盘从左柱子移到中心柱子。我们只需假设可以做到，因为这是一个规模为 (n-1) 的问题。(2) 将剩余的圆盘从左移到右。(3) 将 n-1 个圆盘从中心移到右。

一旦设计好解决方案，我们就可以轻松获得解决汉诺塔问题的 C 程序，如下所示：

```
#include <stdio.h>
void hanoitowers(int n, char *S, char *M, char *D) {
    if (n == 1) { // stopping condition
        printf("move top from %s to %s\n", S, D);
        // output at stopping condition
    } else { // from size-(n-1) to size-n problem
        hanoitowers(n-1, S, D, M);
        hanoitowers(1, S, M, D);
        hanoitowers(n-1, M, S, D);
    }
}
void hanoi(int n) { // define a simpler human-interface
    hanoitowers(n, "Left", "Center", "Right");
}
void main() {
    hanoitowers(3, "Source", "Spare", "Destination");
    printf("-----------------------------------\n");
    hanoi(4);
}
```

在程序中，我们定义了一个单参数函数 hanoi(n) 作为更简单的用户界面，以防用户想要硬编码的柱子名称。带有更多参数的函数被定义为递归函数。当 main() 函数执行时，将调用函数 hanoitowers(3, "Source", "Spare", "Destination") 和 hanoi(4)，从而产生以下输出，描述如何解决规模为 3 和规模为 4 的汉诺塔问题：

```
move top from Source to Destination
move top from Source to Spare
move top from Destination to Spare
move top from Source to Destination
move top from Spare to Source
move top from Spare to Destination
move top from Source to Destination
-----------------------------------
move top from Left to Center
```





```
move top from Left to Right
move top from Center to Right
move top from Left to Center
move top from Right to Left
move top from Right to Center
move top from Left to Center
move top from Left to Right
move top from Center to Right
move top from Center to Left
move top from Right to Left
move top from Center to Right
move top from Left to Center
move top from Left to Right
move top from Center to Right
```

正如您从示例中所见，递归函数最重要的思想是，我们只需假设已经拥有大小为 (n-1) 问题的解，而无需求解它。为什么它有效？因为递归机制实际上会自动从大小为 1 向上求解问题；也就是说，它会先求解大小为 1 的问题，然后利用大小为 1 的问题的解来构造大小为 2 的问题的解，以此类推。由于我们已经给出了大小为 1 的问题的解，并定义了如何基于大小为 (n-1) 的问题的解来找到大小为 n 的问题的解，因此我们基本上已经给出了所有大小问题的解！

### 2.8.4 插入排序

现在我们将遵循“四精妙步”抽象方法，以简单的方式（插入排序）解决排序问题，以演示递归。假设我们有一个包含 n 个整数的数组：A[n]。任务是将这 n 个数按升序排列。

- 1. 制定大小为 n 的问题。

我们可以简单地将大小为 n 的问题制定为

```
int* sorting(int *A, int n);
```

其中 A 是待排序数组的初始地址，n 是数组的大小。该函数将返回排序后数组的初始地址。

- 2. 找到停止条件和相应的返回值。

停止条件是 n = 1。在这种情况下，大小为 1 的问题是 sorting(int *A, 1)，解或返回值是 A 的地址。A 没有改变，因为 A 只有一个元素，且已经是有序的。

- 3. 选择 m 并制定大小为 m 的问题。

这里我们采用简单方法，将问题大小减 1。因此，m = n - 1，大小为 (n-1) 的问题是

```
sorting(B, n-1);
```

其中 B 是大小为 (n-1) 的数组的地址。我们假设如果调用此函数，B 将被排序。这一点非常重要！

- 4. 构造大小为 n 的问题的解。

由于步骤 3 可以解决大小为 (n-1) 的问题，因此解决大小为 n 的问题很容易：

  - (1) 我们将数组 A 分成两部分：前 n-1 个元素的子数组是 B，剩余元素是 x。
  - (2) 我们调用步骤 3 中的函数来排序大小为 (n-1) 的数组 B。
  - (3) 我们找到将 x 插入 B 的正确位置 p。
  - (4) 我们通过将位置 p 之后的元素向右移动一位来为 x 腾出空间。
  - (5) 我们将 x 插入位置 p。

图 2.22 图形地说明了实现递归排序算法的四个步骤。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_120_0.png)

图 2.22. 用递归方式对数组进行排序的四个精妙步骤。

以下程序实现了抽象方法中的四个步骤。程序中的注释将语句与上述描述的四个步骤关联起来。

```
#include <stdio.h>
int* sorting(int *A, int n) {
    int *B, i, j, p = n-1, x;
    if (n==1) return A; // stopping condition and return value
    else {
        x = A[n-1]; // Store the last element in x
        B = sorting(A, n-1); // size-(n-1) problem
        i = 0;
        while (i < n-1) { // Start to construct size-n solution
            if (x < B[i]) {
                p = i; // locate the position p for x
                i = n; // exit the loop
            }
            else i++;
        }
        for (j = p; j < n-1; j++) // make space
            B[n-1-(j-p)] = B[n-1-(j-p)-1];
        B[p] = x; // put x in the right place
        return B;
    } // end of else branch
}
void main() {
    int *SA, i, k, A[] = {3, 2, 4, 2, 9, 7, 1, 6}; // sample array
    k = (int)sizeof(A)/sizeof(int); // get the length of the array
    SA = sorting(A, k);
    for (i = 0; i < k; i++)
        printf("%d, ", SA[i]);
}
```

图 2.23 说明了执行过程和数组的变化。在递归函数的第 1 部分（递归调用之前），每次调用递归函数时，数组大小都会减 1，直到 n = 0。由于数组索引从 0 开始，当 n = 0 时，数组有一个元素，如图左侧所示。在右侧，对应第 2 部分（递归调用之后），最后一个元素在递归的每一层被插入到正确位置，以形成大小为 n 的问题的解。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_121_0.png)

图 2.23. 三种不同的重复结构。

### 2.8.5 归并排序算法

对于某些问题，可以将大小减少超过 1，从而得到更高效的解。例如，在上面排序示例的步骤 3 中，我们可以选择 m = floor(n/2)（n/2 的向下取整）。换句话说，我们通过将数组 A 分成两个大小各为一半的数组 B1 和 B2，将大小为 n 的问题分成两个大小大致相等的问题。然后我们分别调用

```
sorting(B1, floor(n/2)); // floor of n/2
sorting(B2, floor(n/2)); // ceiling of n/2
```

并使 B1 和 B2 都有序。然后我们通过按顺序比较两个子数组的元素，将 B1 和 B2 合并为数组 B。这种排序算法称为归并排序，它是效率最高的排序算法之一，复杂度为 O(nlogn)。图 2.24 中的伪代码通过一个示例展示了排序过程，说明每个子数组是如何被分割、排序和合并的。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_122_0.png)

图 2.24. 归并排序及其排序过程。

以下伪代码展示了实现归并排序的递归算法。在该算法中，floor(x) 函数将 x 向下取整，返回不大于 x 的最大整数值。

```
mergesort (A, L, R) {
if R > L then
{ M = floor((R+L)/2); // rounds down (R+L)/2 to integer
mergesort (A, L, M);
mergesort (A, M+1, R);
merge (A, L, M, R); }
else
return A;
}
merge (A, L, M, R) {
for i = M down to L do B[i] = A[i];
for j = M+1 to R do B[R+M+1-j] = A[j];
i = L;
j = R;
for k=L to R do
if B[i] < B[j] then
{ A[k]=B[i]; i = i+1; }
else
{ A[k]=B[j]; j = j-1; }
}
```

请研究上面的伪代码，并找出定义以下内容的代码：

- 1. 大小为 n 的问题
- 2. 停止条件和返回值
- 3. 大小为 m 的问题
- 4. 从大小为 m 的解构造大小为 n 的解

### 2.8.6 快速排序算法

归并排序在所有基于比较的排序算法中具有最佳复杂度 O(nlogn)。大 O 表示法是基于最坏情况下的执行时间定义的。然而，归并排序在平均执行时间方面并不是最快的算法，平均执行时间是基于输入数组所有可能输入组合的平均值计算的。另一方面，快速排序的复杂度为 O(n^2)。然而，其平均执行时间优于归并排序。

快速排序的思想是从数组中选取一个值（任意值）作为基准值，将数组分为两个子数组，一个子数组中所有元素都小于基准值，另一个子数组中所有值都大于或等于基准值。以下伪代码展示了实现快速排序的递归算法。在第 5 章中，我们将用 Prolog 给出快速排序的完整实现。

```
void Quicksort(A, L, R) {
if R = L then return; else {
k = split(A, L, R);
Quicksort (A, L, k-1);
Quicksort (A, k+1, R);
}
}
int split(A, L, R) {
int pivot = A[R]; i = L; j = R;
while i < j do {
while (A[i] < pivot) do i = i+1;
while ((j > i) && (A[j] >= pivot)) do j = j - 1;
if (i < j) then
swap(A[i], A[j]); // swap the values
}
swap(A[i], A[R]);
return i;
}
```

### 2.8.7 树操作

图和树是广泛使用的数据结构。图是一种数学模型和数据结构，广泛用于表示相关对象。图由一组节点和节点之间的一组边组成。如果为每条边定义了方向，则图是有向图；如果没有为任何边定义方向，则图是无向图。假设边的方向是街道的行驶方向，有向图允许流量沿着边的方向流动。无向图允许流量沿着边的两个方向流动。从节点 N1 到节点 N2 的路径是连接 N1 到 N2 的一系列边，例如，(N1, X1)、(X1, X2)、(X2, X3)、... (Xk, N2)。

如果有向图不包含环路且任意两个节点之间不超过一条路径，则它是一棵树。如果树有一个唯一的没有入边的节点，则它是一棵有根树。这个节点是树的根。没有出边的节点是叶子。树的高度或深度是从根到最深（最远）叶子的边数。

如果树的任何节点最多可以有两个子（下一）节点，则它是一棵二叉树。在满二叉树中，每个节点要么没有子节点，要么有两个子节点。平衡二叉树是指其高度（深度）为


每个节点的两棵子树高度差永远不超过 1。其高度为 O(log n)。图 2.25 展示了一棵有根树、一棵二叉树、一棵满二叉树和一棵平衡二叉树。

二叉搜索树以这种方式存储数据：它将键（用于索引数据）保持在有序状态，因此数据搜索将快得多。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_124_0.png)

图 2.25. 二叉树。

向二叉搜索树插入数据时，最简单的算法是

- 1) 如果树为空，则将第一个数字作为根节点插入；
- 2) 如果树不为空：
  - a. 如果传入的数字小于当前节点的键，则使用递归将数字插入左子树；
  - b. 如果传入的数字大于或等于当前节点的键，则使用递归将数字插入右子树。

使用这种简单的插入算法，二叉搜索树将不会保持平衡。在最坏情况下，当输入数字已排序时，树将变成链表。图 2.26 展示了一棵不平衡的二叉搜索树和一棵平衡的二叉搜索树。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_124_1.png)

图 2.26. 二叉搜索树和平衡二叉搜索树。

为了在插入时保持二叉搜索树的平衡，必须应用一个更复杂的算法。红黑树是一种尝试在插入过程中保持树平衡的数据结构，是算法课程中的一个主题。

由于数据搜索的频率高于数据插入，因此使搜索速度快于插入速度至关重要。不同数据结构上搜索算法的复杂度列表如下：

- 对存储在数组或链表中的数据进行线性搜索的复杂度为 O(n)。
- 如果二叉树是平衡的，二分搜索的复杂度为 O(log n)。
- 如果二叉树不平衡，二分搜索的复杂度为 O(n)。

以下代码展示了二叉搜索树搜索和插入的简单实现，其中常用函数 main 和 branching 与链表部分讨论的类似。

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h> // used by malloc
#include <time.h>
struct treeNode {
 int data;
 struct treeNode *left, *right; // pointers to left and right
} *root = 0; //root is a global pointer to the root entry
void branching(char); // function forward declaration
void insertion();
struct treeNode* search(struct treeNode *, int);
void traverse(struct treeNode *);
main() { // print a menu for selection
 char ch = 'i';
 srand( (unsigned)time( 0 ) ); // Use current time as seed
 while ( ch != 'q') {
 printf("Enter your selection\n");
 printf(" i: insert a new entry\n");
 printf(" s: search an entry\n");
 printf(" t: traverse the tree and print\n");
 printf(" q: quit \n");
 fflush(stdin); // flush the input buffer
 ch = tolower(getchar());
 branching(ch);
 }
}
void branching(char c) { // branch to different tasks
 int key;
 switch(c) {
 case 'i':
 insertion(); // Not passing root, but use it as global
 break;
 case 's':
 printf("Enter the key to search\n");
 scanf("%d", &key);
 search(root, key); // root call-by-value
 break;
 case 't':
 traverse(root); // print all data
 break;
 default:
 printf("Invalid input\n");
 }
}

struct treeNode * search(struct treeNode *top, int key) {
 struct treeNode *p = top;
 if (key == p->data)
 printf("data = %d\n", p->data);
 if (key <= p->data)
 if (p->left == 0) return p;
 else search(p->left, key);
 else {
 if (p->right == 0) return p;
 else search(p->right, key);
 }
}
```

删除比插入和搜索更复杂。需要考虑三种情况，如图 2.27 所示，其中阴影节点是要删除的节点。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_126_0.png)

图 2.27. 节点删除的三种情况。

情况 1：如果要删除的节点是叶子节点，则可以简单地删除该节点。

情况 2：如果要删除的节点只有一个子节点，我们可以将父节点链接到子节点。

情况 3：如果要删除的节点 X 有两个子节点，我们可以使用搜索函数找到 Y，即 X 的后继节点，也就是比 X 小的最大节点。我们用 Y 替换 X。然后，问题变成了从树中删除 Y。我们重复同样的过程，删除 Y 时有三种可能的情况。在图 2.27 的示例中，Y 属于情况 2，我们可以使用节点 14 替换 13。

### 2.8.8 格雷码生成

格雷码以 Frank Gray 命名，也称为反射二进制码，是一种二进制编码系统，其中两个连续值仅在一位上不同。格雷码最初设计用于防止机电开关产生虚假输出。今天，格雷码广泛用于促进数字通信（如数字地面电视和某些有线电视系统）中的错误纠正。

格雷码的主要特点是，n 位格雷码可以从 (n-1) 位代码构建，过程如图 2.28 所示。

遵循四步抽象方法，我们可以按以下 4 步制定问题及其解决方案：

- 1. 制定大小为 n 的问题。
  char *gcode(int n); // 将返回 n 位格雷码数组

- 2. 找到停止条件和相应的返回值。
  如果 n = 1，返回数组 {'0', '1'}；

- 3. 制定大小为 (n-1) 的问题，假设已找到大小为 (n-1) 问题的 gcode。
  gcode(n-1) 将返回 (n-1) 位格雷码

- 4. 构建大小为 n 的问题的解决方案。
  part1 = gcode(n-1);
  part2 = reverse(part1)
  将 '0' 左侧追加到 part1 中的每个项
  将 '1' 左侧追加到 part2 中的每个项
  返回：part1 和 part2

| n=1 | n=2 | n=3 | n=4 |
|-----|-----|-----|-----|
| 0 | | | 0 000 |
| 1 | | | 0 001 |
| | | | 0 011 |
| | | | 0 010 |
| | 0 0 | | 0 110 |
| | 0 1 | | 0 111 |
| | 1 1 | | 0 101 |
| | 1 0 | | 0 100 |
| | | | 1 100 |
| | | | 1 101 |
| | | 0 00 | 1 111 |
| | | 0 01 | 1 110 |
| | | 0 11 | 1 010 |
| | | 0 10 | 1 011 |
| | | 1 10 | 1 001 |
| | | 1 11 | 1 000 |
| | | 1 01 | |
| | | 1 00 | |

- 构建 n 位格雷码的步骤
- 1. 对于 n = 1，格雷码仅为 {0, 1}；
- 2. 假设我们已获得 (n-1) 位代码；
- 3. 复制 (n-1) 位代码以获得两个副本；
- 4. 将 '0' 追加到第一个 (n-1) 位代码副本的左侧；
- 5. 反转第二个 (n-1) 位代码副本的顺序以获得反射；
- 6. 将 '1' 追加到反转后的 (n-1) 位代码的左侧；
- 7. 将两个 (n-1) 位代码副本追加以形成 n 位格雷码。

图 2.28. 从 (n-1) 位格雷码生成 n 位格雷码。

完整的格雷码生成函数和示例主程序如下：

```c
#include <stdio.h>
#include <stdlib.h> // malloc
#include <math.h> // double pow(double, double)
#define columns 8 // The example limits the size to 7 columns
#define rows 256 // 256 = pow(2, 8)
char **gcode(int n);
void main() {
    char *g; int i, n, p;
    printf("please enter an integer n for n-bit Gray code\n");
    scanf("%d", &n); // Note: 0 < n < columns
    g = gcode(n); // Call recursive gcode function
    p = (int) pow(2, n);
    for (i=0; i<p; i++) {
        printf("%s\n", g[i]); // Print each element in array
    }
}
```

```c
char **gcode(int n) {
    int i, j, p, q;
    char **sizem, **sizen; // pointers to 2-D arrays
    p = (int) pow(2, n); // The length of size-n-code
    q = (int) p/2; // create an array of pointers
    sizem = (char **) malloc(sizeof(char[rows]));
    for (i = 0; i<p; i++) {
        sizen[i] = (char *) malloc(sizeof(char[columns]));
    }
    if (n<=1) { // stopping condition
        sizen[0][0] = '0';
        sizen[0][1] = '1'; // add terminator
        sizen[1][0] = '1';
        sizen[1][1] = '0'; // add terminator
        return sizen;
    }
    else {
        sizem = gcode(n-1);
        for (i = 0; i < q; i++) {
            sizen[i][0] = '0';
            for (j = 1; j<=n; j++) {
                sizen[i][j] = sizem[i][j-1];
            }
        }
        for (i = 0; i < q; i++) {
            sizen[q+i][0] = '1';
            for (j = 1; j<=n; j++) {
                sizen[q+i][j] = sizem[q-i-1][j-1];
            }
        }
    }
    for (i = 0; i < q; i++)
        free(sizem[i]); // free each row
}
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_128_0.png)




free(sizem);
         // free the index
         return sizem;
}
}

## 2.9 模块化设计

函数为我们的程序引入了一层抽象。抽象使我们的程序更易于理解和管理。然而，编程任务仍可能变得太大而难以理解。我们需要引入另一层抽象，即模块化设计。模块化设计的其他优势包括：

- **共享**：我们可以将一些常用的函数和数据分组到一个模块中，以便与其他程序员共享（例如，库函数）。
- **单独编译**：这是一个维护问题。如果我们发现编程错误，或者需要对程序的一部分进行功能修改，我们不必重新编译整个程序。
- **可扩展性**：我们可以轻松地将新模块添加到系统中。

到目前为止，我们一直专注于设计解决相对较小问题的程序。这称为小型编程。在进行大型编程之前，我们需要掌握小型编程的技能，大型编程将编程模块组合成一个大型程序。

要在大型系统中设计一个模块，我们需要将规格说明与实现分开。规格说明部分说明模块的功能并提供模块的外部视图，而实现部分提供实现规格说明的代码。规格说明部分中给出的变量名和函数名对模块内外的用户都可用。

所有编程语言都提供支持模块化设计的机制。在 C 语言中，程序的规格说明存储在 .h 文件中，而实现存储在 .c 文件中。为了使用在另一个名为 modulename.c 的模块中定义的函数，我们需要使用

```
#include "modulename.h" // user-defined header files are quoted by "..."
```

考虑第 2.4 节中的交通灯示例。由于 sleep 函数可能被其他程序使用，我们希望将此函数以及可能的其他常用函数放入一个模块中，例如称为 mylib.c，它包含以下代码：

```
// file name: mylib.c
#include <time.h>
const float pi = 3.14159265;
// Sleep for a specified number of seconds.
void sleep(int wait) {
    clock_t goal;
    goal = wait * CLOCKS_PER_SEC + clock();
    while (goal > clock())
    ;
}
// This function computes the volume of a cylinder:
double cylinder(int h, int r) { // h: height, r: radius
    const double pi = 3.14159265;
    return pi * r * r * h;
}
```

请注意，模块不需要包含 main() 函数。

然后，我们可以将所有函数的声明，以及要在不同模块之间共享的全局变量，放入名为 mylib.h 的头文件中。在此示例中，我们只有两个函数和一个类型定义。因此，头文件应如下所示：

```
typedef enum {red, amber, green} traffic_light;
void sleep(int wait);
double cylinder(int h, int r);
```

在交通灯示例的主程序中，我们不需要 sleep 函数或类型定义。主函数的代码如下：

```
#include <stdio.h> // system library uses angle brackets to include
#include "mylib.h" // user library uses quotes to include
main() {
    traffic_light x = red;
    printf("Red:\tStop!\n");
    while (1) {
        switch (x) {
        case amber:
            sleep(1); // sleep 1 second
            x = red;
            printf("Red:\tStop!\n");
            break;
        case red:
            sleep(6); // sleep 6 second
            x = green;
            printf("Green:\tGo>>>\n");
            break;
        case green:
            sleep(12); // sleep 12 second
            x = amber;
            printf("Amber:\tBrake...\n");
        }
    }
}
```

在 Visual Studio 编程环境中，所有模块（.c 文件）都应放置在“源文件”文件夹中，所有用户定义的头文件都应放置在“头文件”文件夹中，如图 2.29 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_131_0.png)

图 2.29. 组织模块和头文件。

在面向对象计算中，更好的模块化是主要关注点。我们将在第 3 章中更详细地讨论带有多个类和多个模块的程序设计。

## 2.10 案例研究：整合所有内容

在本节中，我们给出了一个应用本章所学许多数据结构和编程技术的示例，包括数组、字符串、枚举类型、指针、指针的指针、链表、全局变量与局部变量、按值传递和按地址传递参数传递机制、内存管理和垃圾回收，以及递归。内存管理和垃圾回收将在 C++ 章节中更详细地讨论，届时将介绍内存泄漏检测和检测工具。

示例的第一部分包括声明、前置声明、主函数和分支函数。

```
#include <stdio.h>
#include <string.h>
#include <ctype.h>
#include <stdlib.h>
#pragma warning(disable: 4996) // comment out if not in Visual Studio
typedef enum { diploma = 0, bachelor, master, doctor } education;
// A struct for nodes of the linked list.
struct container {
    struct person *plink; // points to a struct person.
    struct container *next;
};
// A struct to hold attributes of a person
struct person {
    char name[32];
    char email[32];
    int phone;
    education degree;
};
void branching(char c, struct container** ptrToHead);
char* get_name();
void print_list(struct container* root);
int insertion(struct container** ptrToHead); // note: pointer to pointer
struct container* search(struct container* root, char* sname);
void deleteOne(struct container** ptrToHead);
void deleteAll(struct container** ptrToHead);
void print_all(struct container** root);
/***********************************************************************/
```

```
int main() {
    // Declare head as a local variable of main function
    struct container* head = NULL;
    char ch = 'i';
    do {
        // Print a menu for selection
        printf("Enter your selection\n");
        printf("\ti: insert a new entry\n");
        printf("\td: delete one entry\n");
        printf("\tr: delete all entries\n");
        printf("\ts: search an entry\n");
        printf("\tp: print all entries\n");
        printf("\tq: quit \n");
        fflush(stdin); // Flush the input buffer. Read section 2.6.3
        ch = tolower(getchar()); // Convert uppercase char to lowercase.
        branching(ch, &head);
        printf("\n");
    } while (ch != 113); // 113 is 'q' in ASCII
    return 0;
}
/***********************************************************************/
```

```
// Branch to different tasks: insert a person, search for a person,
// delete a person, and print all added persons.
void branching(char c, struct container** ptrToHead) {
    char *p;
    switch (c) {
    case 'i':
        insertion(ptrToHead);
        break;
    case 's':
        p = get_name();
        search(*ptrToHead, p);
        break;
    case 'd':
        deleteOne(ptrToHead);
        break;
    case 'r':
        deleteAll(ptrToHead);
        break;
    case 'p':
        print_all(*ptrToHead);
        break;
    case 'q':
        deleteAll(ptrToHead); // free all memory when quit
        break;
    default:
        printf("Invalid input\n");
    }
};
```

container 结构体与 person 结构体之间的关系如图 2.30 所示。请注意，head 指针在主函数中声明为局部变量，在其他函数中不可见，因此，我们需要使用参数传递来访问和修改 head 指针。要读取 head 指针，我们可以使用按值传递，这在 search 和 printAll 函数中使用。在 deleteOne 和 deleteAll 函数中，我们需要修改 head 指针，并且需要将 head 指针的地址传递给这些函数，因此这是一个指向指针的指针。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_133_0.png)

图 2.30. 容器链表，带有指向 person 节点和下一个容器的指针。

在以下部分，我们提供前置声明部分中列出的其余函数，并讨论其实现。

```
/******************************************************************/
// Delete the first person node in the linked list.
void deleteOne(struct container** ptrToHead) {
    int i = 0;
    struct container *toDelete = NULL;
    if (*ptrToHead == NULL) {
        printf("\nThe list is empty. Nothing was deleted.\n");
    }
    else if ((*ptrToHead)->next == NULL) {
        free((*ptrToHead)->plink);
```




```c
free(*ptrToHead);
*ptrToHead = NULL;
}
else {
    toDelete = *ptrToHead;
    *ptrToHead = (*ptrToHead)->next;
    free(toDelete->plink);
    free(toDelete);
    toDelete = NULL;
}
printf("\nA container node was deleted.\n");
}

/***********************************************************************/
// Recursively delete the entire list given the head of a linked list.
void deleteAll(struct container** ptrToHead) {
    struct container* pnext;
    if (*ptrToHead == NULL) {
        return;
    }
    else {
        deleteOne(ptrToHead);
        deleteAll(ptrToHead);
    }
};

// Read the input from the user.
char * get_name() {
    char * p = (char *) malloc(32); // Use dynamic memory which does not go out of scope
    printf("Please enter a name for the search: ");
    scanf("%s", p);
    return p;
};

/***********************************************************************/
// Inserts the person to the sorted place. Note: A < a, and A will be ordered first.
int insertion(struct container** ptrToHead) {
    int i = 0;
    struct container* newNode = NULL, *iterator = NULL, *follower = NULL;
    struct person* newPerson = NULL;
    newNode = (struct container*) malloc(sizeof(struct container));
    // Case 1: The program is out of memory.
    if (newNode == NULL) {
        printf("Fatal Error: Out of Memory. Exiting now.");
        return 0;
    }
    // Case 2: The structure still has unfilled slots.
    else {
        newPerson = (struct person*) malloc(sizeof(struct person));
        if (newPerson == NULL) {
            printf("Fatal Error: Out of Memory. Exiting now.");
            return 0;
        }
        else {
            printf("Enter the name:\n");
            scanf("%s", newPerson->name);
            printf("Enter the phone number:\n");
            scanf("%d", &newPerson->phone);
            printf("Enter the e-mail:\n");
            scanf("%s", newPerson->email);
            do {
                printf("Enter the degree: select 0 for diploma, select 1 for bachelor, select 2 for master, or select 3 for doctor:\n");
                scanf("%d", &newPerson->degree);
            } while (newPerson->degree < diploma || newPerson->degree > doctor);
        }
        newNode->plink = newPerson;
        if (*ptrToHead == NULL) {
            *ptrToHead = newNode;
            (*ptrToHead)->next = NULL;
            return 0;
        }
        else if {
            if (strcmp(newPerson->name, (*ptrToHead)->plink->name) < 0) {
                newNode->next = *ptrToHead;
                *ptrToHead = newNode;
                return 0;
            }
            iterator = *ptrToHead;
            follower = iterator;
            while (iterator != NULL) {
                if (strcmp(newPerson->name, iterator->plink->name) < 0) {
                    newNode->next = iterator;
                    follower->next = newNode;
                    return 0;
                }
                follower = iterator;
                iterator = iterator->next;
            }
        }
        follower->next = newNode;
        newNode->next = NULL;
        return 0;
    }
}

/**********************************************************************************/
// Print the name, e-mail, phone, and education level of each person.
// It calls the helper printFirst to recursively print the list
void print_all(struct container* root) {
    struct container* iterator = root;
    //Case 1: The structure is empty
    if (iterator == NULL) {
        printf("\nNo entries found.\n");
        return;
    }
    // Case 2: The structure has at least one item in it
    else{
        printFirst(root);
        return;
    }
};

void printFirst(struct container* root) {
    if (root != NULL){
        printf("\nname = %s\n", root->plink->name);
        printf("email = %s\n", root->plink->email);
        printf("phone = %d\n", root->plink->phone);
        switch (root->plink->degree) {
        case diploma:
            printf("degree = diploma\n");
            break;
        case bachelor:
            printf("degree = bachelor\n");
            break;
        case master:
            printf("degree = master\n");
            break;
        case doctor:
            printf("degree = doctor\n");
            break;
        default:
            printf("System Error: degree information corruption.\n");
            break;
        }
        printFirst(root->next);
    }
}
/**********************************************************************/
//Find a person by comparing names given the head of the linked list.
struct container* search(struct container* root, char* sname) {
    struct container* iterator = root;
    while (iterator != NULL) {
        if (strcmp(sname, iterator->plink->name) == 0) {
            printf("\n\nname = %s\n", iterator->plink->name);
            printf("email = %s\n", iterator->plink->email);
            printf("phone = %d\n", iterator->plink->phone);
            switch (iterator->plink->degree) {
            case diploma:
                printf("degree = diploma\n");
                break;
            case bachelor:
                printf("degree = bachelor\n");
                break;
            case master:
                printf("degree = master\n");
                break;
            case doctor:
                printf("degree = doctor\n");
                break;
            default:
                printf("System Error: degree information corruption.\n");
                break;
            }
            free(sname); // garbage collection
            return iterator;
        }
        iterator = iterator->next;
    }
    printf("The name does not exist.\n");
    free(sname); // garbage collection
    return iterator;
};
```

## 2.11 总结

在本章中，我们从编写命令式 C/C++ 程序的基本问题入手，涵盖了语言中的重要和高级主题。重点是与 Java 有显著不同的主题。我们讨论的主要主题包括：

- 编写简单 C/C++ 程序的入门；
- 使用语法图的 C/C++ 控制结构；
- 内存位置、内存地址、变量名、变量地址以及变量中存储的值之间的关系；
- 指针和指针变量、引用和解引用；
- 基于数组和基于指针的字符串操作；
- 引入常量的三种不同方式：宏、const 和枚举类型；
- 结构类型和复合数据类型；
- 文件类型和文件操作；
- 三种主要参数传递机制：按值调用、按地址调用和按别名调用；
- 递归结构；以及
- 模块化设计的简要介绍。更多模块化设计将在 C++ 章节中讨论。

表 2.5 总结了 C 和 C++ 以及 Java 支持的功能。如表所示，C 和 C++ 允许更大的灵活性，而 Java 则更受限制。

| 特性 | C 和 C++ | Java |
|---|---|---|
| 宏 | 是 | 否 |
| 内联 | 是 | 是 |
| 全局变量 | 是 | 否 |
| 静态变量 | 是 | 是 |
| 指针 | 是 | 否 |
| 所有类型的值语义 | 是 | 基本类型 |
| 所有类型的引用语义 | 是 | 引用类型 |
| 字符串类型 | char 数组 | 是 |
| 联合类型 | 是 | 否 |
| 参数传递：按值调用 | 是 | 基本类型 |
| 参数传递：按别名调用 | 仅限 C++ | 否 |
| 参数传递：按地址调用 | 是 | 引用类型 |
| 递归调用和精妙四步抽象方法的应用 | 是 | 是 |

表 2.5. C/C++ 与 Java 的功能比较。

## 2.12 作业、编程练习和项目

1. 选择题。每题只能选一个答案。如果多个答案均可接受，请选择最佳答案。

- **1.1** 现代编程实践中的前向声明
  - [ ] 提供抽象层。
  - [ ] 从不必要。
  - [ ] 如果包含 <iostream> 则不需要。
  - [ ] 没有用。

- **1.2** C 语言没有布尔类型是因为
  - [ ] C 不是为处理逻辑操作而设计的。
  - [ ] C 使用强类型检查。
  - [ ] 布尔值可以表示为整数。
  - [ ] C++ 已经定义了布尔类型。

- **1.3** 如果两个函数互相递归，则意味着
  - [ ] 一个函数定义在另一个函数内部。
  - [ ] 它们互相调用。
  - [ ] 每个函数调用自身。
  - [ ] 它们互相独立。

- **1.4** 假设字符串声明为 `char str[] = "alpha"`，`sizeof (str)` 的返回值是多少？
  - [ ] 1
  - [ ] 5
  - [ ] 6
  - [ ] 7
  - [ ] 40

- **1.5** 假设两个指针声明为：`char *str1 = "alpha", *str2;`
  下面哪个赋值语句会导致语义错误？
  - [ ] `str1 = str1;`
  - [ ] `str2 = 0;`
  - [ ] `str1 = str1+1;`
  - [ ] `*str2 = "Hi";`

- **1.6** 下面哪个声明会导致编译错误？
  - [ ] `char s[5];`
  - [ ] `char s[3] = "hello";`
  - [ ] `char s[];`
  - [ ] `char s[] = {'s', 't', 'r'};`

- **1.7** 给定声明：`int i = 25, *j = &i, **k = &j;`
  下面哪个操作会改变变量 `i` 的值？
  - [ ] `j++;`
  - [ ] `k++;`
  - [ ] `(*k)++;`
  - [ ] `(**k)++;`

- **1.8** 给定声明：`int i = 25, *j = &i, **k = &j;`
  下面哪个操作会导致编译错误？
  - [ ] `i++;`
  - [ ] `(&i)++;`
  - [ ] `(*j)++;`
  - [ ] `(**k)++;`

- **1.9** 编译器可以添加到结构体中的填充字节的最大数量是多少？
  - [ ] 1
  - [ ] 2
  - [ ] 3
  - [ ] 超过 3

- **1.10** 枚举类型的值在内存中存储为
  - [ ] 布尔型
  - [ ] 双精度浮点型
  - [ ] 整型
  - [ ] 字符串型




### 1.11 如果我们想要将结构体链表存储到磁盘文件中，且每个结构体包含不同类型的数据，应该选择哪种文件类型？

- [ ] 数组文件
- [ ] 二进制文件
- [ ] 文本文件
- [ ] 结构体文件

### 1.12 我们需要调用 fflush() 或 cin.ignore() 的原因是因为之前的

- [ ] 输出在文件缓冲区中留下了一个字符。
- [ ] 输出未能完成其操作。
- [ ] 输入在文件缓冲区中留下了一个字符。
- [ ] 输入未能完成其操作。

### 1.13 假设在 32 位编程环境中定义了以下结构体。

```
struct myNode {
    char   name[30];
    char   location[32];
    struct myNode* next;
} x, *y;
```

#### x 的大小是多少？

- [ ] 4 字节
- [ ] 66 字节
- [ ] 68 字节
- [ ] 72 字节

#### x 的大小是多少？

- [ ] 4 字节
- [ ] 66 字节
- [ ] 68 字节
- [ ] 72 字节

### 1.14 哪种参数传递机制不能改变调用者中的变量值？

- [ ] 按值传递
- [ ] 按别名传递
- [ ] 按地址传递
- [ ] 都不是

### 1.15 哪种参数传递机制要求实际参数必须是变量？

- [ ] 按值传递
- [ ] 按别名传递
- [ ] 按地址传递
- [ ] 都不是

### 1.16 给定前向声明：void foo(char c, int &n)；使用了哪些参数传递机制？可多选。

- [ ] 按值传递
- [ ] 按别名传递
- [ ] 按地址传递
- [ ] 都不是

### 1.17 哪种递归函数在结构上等同于 while 循环？

- [ ] 头递归
- [ ] 中递归
- [ ] 尾递归
- [ ] 互递归

阿克曼函数对两个非负整数 k 和 n 定义如下。基于该函数和精彩四步抽象方法，回答以下三个问题。

```
A(s, t) = \begin{cases} t + 1, & \text{if } s = 0 \\ A(s - 1, 1), & \text{if } s > 0 \text{ and } t = 0 \\ A(s - 1, A(s, t - 1)), & \text{if } s > 0 \text{ and } t > 0 \end{cases}
```

### 1.18 什么是规模为 n 的问题？

- [ ] (s, t)
- [ ] A(s, t)
- [ ] A(n)
- [ ] n

### 1.19 停止条件是什么？在停止条件下的返回值是什么？

- [ ] s = 0 和 t+1
- [ ] s = 0 和 t = 1
- [ ] s > 0 和 t = 0
- [ ] s > 0 和 t > 0

### 1.20 可用于计算规模为 n 的问题的规模为 m 的问题是什么？可多选。

- [ ] A(s, t)
- [ ] A(s-1, 1)
- [ ] A(s, t-1)
- [ ] A(s-1, A(s, t-1))

### 1.21 二叉搜索树中存储的数据是有序的，如果以以下方式遍历树：

- [ ] 前序遍历
- [ ] 后序遍历
- [ ] 中序遍历
- [ ] 任意顺序

### 1.22 考虑数组、链表、双向链表和二叉搜索树。哪种数据结构在平均情况下查找存储在其中的元素所需的比较次数最少？

- [ ] 二叉搜索树
- [ ] 数组
- [ ] 双向链表
- [ ] 链表

### 2. 什么是字节？内存中的字是什么？变量的名称是什么？内存位置的地址是什么？内存位置的内容是什么？

### 3. 内存位置和寄存器有什么区别？我们如何访问内存位置和寄存器？

### 4. 变量有多个方面（名称、地址、值、位置），不同的方面在不同的地方使用。

#### 4.1 如果变量用于赋值语句的左侧，实际使用的是哪个方面？

#### 4.2 如果变量用于赋值语句的右侧，实际使用的是哪个方面？

#### 4.3 如果对变量应用地址运算符“&”（即 &v），返回的是哪个方面？

### 5. 给定一段 C 代码

```
1 #include <stdio.h>
2 void main() {
3    char str[] = "hello", *p;
4    p = str;
5    while (*p != '\0')
6       (*(p++))++;
7       printf("str = %s, p = %s\n", str, p);
8 }
```

#### 5.1 printf 语句的精确输出是什么？

#### 5.2 在第 3 行，如果将 char str[] = "hello" 替换为 char *str = "hello"，将会导致

- [ ] 编译错误。
- [ ] 运行时错误。
- [ ] 完全没有错误。
- [ ] 输出错误。

#### 5.3 在第 3 行，如果将 *p; 替换为 char *p = str;，将会导致

- [ ] 编译错误。
- [ ] 运行时错误。
- [ ] 完全没有错误。
- [ ] 输出错误。

#### 5.4 在第 5 行和第 6 行，字符串是通过指针和指针操作访问的。重写从第 3 行到第 6 行的程序，使得仅使用数组操作来访问字符串。

### 6. 在 C/C++ 中定义常量的三种不同方法是什么？这些方法定义的常量有什么区别？

#### 6.1 由 `const` 定义的常量是否可以被修改？如果可以，如何修改以及为什么？如果不可以，为什么？

#### 6.2 由 `#define` 定义的常量是否可以被修改？如果可以，如何修改以及为什么？如果不可以，为什么？

#### 6.3 定义枚举类型而不是直接使用整数类型有什么优势？

### 7. 结构体类型和联合体类型有什么区别？在什么情况下联合体类型有用？

### 8. 参数传递

#### 8.1 什么是形式参数？什么是实际参数？

#### 8.2 按值传递和按别名传递有什么区别？

#### 8.3 在哪里需要使用按值传递？在哪里需要使用按别名传递？

#### 8.4 如何使用按值传递和按别名传递？

### 9. 结构体类型

#### 9.1 如何定义结构体类型？如何声明结构体类型的变量？如何声明指向结构体类型变量的指针？

#### 9.2 如何为结构体类型变量静态获取内存？如何创建动态内存并将其链接到指针？

#### 9.3 如何使用结构体名称和指向结构体的指针来访问结构体中的字段？

### 10. 编程练习。本题让你练习在 C 和 C++ 中使用声明、前向声明以及函数和变量的作用域，并进行类型检查。

给定以下 C 程序，回答以下问题。

```
// This program shows function and variable declarations and their
scopes.
#include <stdio.h>
int keven = 0, kodd = 0;
long evennumber(short);
long oddnumber(short);
int even(int);
int evennumber(int a) {        // genuine declaration
    if (a == 2) {
        printf("keven = %d, kodd = %d\n", keven, kodd);
        return keven;
    }
    else {
        a = (int)a/2;
        if (even(a)) {   // Is an even?
            keven++;
            return evennumber(a);
        }
    }
}
```

```
else {
    kodd++;
    return oddnumber(a);
}
} // return a;
}
```

```
int oddnumber(int b) { // genuine declaration
    if (b == 1) {
        printf("keven = %d, kodd = %d\n", keven, kodd);
        return kodd;
    }
    else {
        b = 3*b+1;
        if (!even(b)) { // Is b odd?
            kodd++;
            return oddnumber(b);
        }
        else {
            keven++;
            return evennumber(b);
        }
    }
} // return b;
}
```

```
int even(int x) { // % is modulo operator.
    return ( (x%2 == 0) ? 1 : 0);
}
```

```
void main() {
    register short r = 0; // a register type variable is faster,
    int i = r; // it is often used for loop variable
    float f;
    for (r = 0; r < 3; r++) {
        printf("Please enter an integer number that is >= 2\n");
        scanf("%d", &i);
        if (even(i))
            f = evennumber(i);
        else
            f = oddnumber(i);
    }
}
```

#### 10.1 将文件保存为 declaration.c。（将程序视为 C 程序）。在“生成”菜单下选择以下命令：

```
Compile declaration.c
Build declaration.exe
Execute declaration.exe
```

显示了哪些错误或警告消息？

#### 10.2 将文件保存为 declaration.cpp。重复问题 10.1。

#### 10.3 分析给定程序中函数和变量的类型要求。对 declaration.cpp 进行最小更改以消除所有编译错误和警告。

#### 10.4 解释全局变量和局部变量。列出程序中的全局变量和局部变量。函数的参数也是局部变量。

#### 10.5 我们可以交换两个变量声明的顺序吗：“register short r = 0;” 和 “int i = r;”？根据 C/C++ 的作用域规则解释你的答案。

#### 10.6 解释前向声明。如果程序中的前向声明被删除，会发生什么？

#### 10.7 解释类型转换和类型强制转换。列出程序中使用的所有类型转换和类型强制转换。

#### 10.8 根据上述分析和强类型检查的定义，C 和 C++ 是强类型语言吗？哪种语言的类型系统更强，C 还是 C++？

#### 10.9 程序正确性/可靠性问题。一个正确的程序必须对所有有效输入终止。给定的程序已被许多人测试。它对所使用的输入始终终止。然而，迄今为止没有人能证明该程序可以对任何整数输入终止。因此，该程序常被用作循环结构或递归函数设计不当的示例。编写循环或递归函数的良好编程实践是保证循环变量或与大小相关的参数（它们控制迭代次数）定义在可枚举集合上（例如，整数），具有下界（例如，0），并且严格递减（例如，9, 6, 5, 3, 2, 1）。在函数 evennumber 和 oddnumber 中添加一个打印语句来打印与大小相关的参数值，并分别使用输入值 i = 3、4 和 7 来测试程序。给出添加的打印语句打印的三个值序列。

#### 10.10 将问题 10 与第 1 章的作业问题 17 进行比较，并解释为什么很难证明该程序可以对任何整数输入终止。

### 11. 以下程序将打开并读取名为 file1.txt 的现有文本文件，为每个字符添加 1 到 25 之间的一个数字，然后将修改后的文本写入名为 file2.txt 的新文件。仔细阅读此程序并回答程序后面的问题。

```
// Filename: encryption0.c
#include <stdio.h>
#include <string.h>
// Read all characters in the file and put them in a string str
void file_read(char *filename, char *str) {



FILE *p;       // p 被声明为指向 FILE 类型的指针。
int index=0;
p=fopen(filename, "r");   // 以“读”方式打开文件。
                             // 其他选项包括 "w"（写）和 "a"
                             //（追加）
while(!feof(p))    // 当未到达文件末尾时
  *(str+index++)=fgetc(p); //从文件读取一个字符并放
it                 // 入 str。然后 p 会自动增加。
  str[index-1]='\0';   // 添加字符串终止符
  puts(str);         // 打印 str。也可以使用 printf。
  fclose(p);         // 关闭文件
}

void encrypt(int offset, char *str) {
  int i,l;
  l=strlen(str);
  printf("unencrypted str = \n%s\n", str);
  for(i=0;i<l;i++)
    str[i] = str[i]+offset;
  printf("encrypted str = \n%s \nlength = %d\n", str, l);
}

void file_write(char *filename, char *str) {
  int i, l;
  FILE *p;
  p=fopen(filename, "w");   // 以“写”方式打开文件。
  l = strlen(str);          // 字符串长度
  for(i=0;i<l;i++)
    fputc(*(str+i),p);      // 将一个字符写入文件
                          // 由 p 指向。p 会自动增加
  fclose(p);                // 关闭文件
}

void main(void) {
  char filename[25];
  char string[1024];
  strcpy(filename, "file1.txt");
  file_read(filename, string);
  encrypt(7, string);
  strcpy(filename, "file2.txt");
  file_write(filename, string);
}

#### 11.1 在名为 file1.txt 的文本文件中输入以下文本。

政客 A 说“政客 B 是个骗子，因为他在去年的选举中承诺会给每个无家可归的人一套房子”。政客 B 说“政客 A 是个骗子，因为他在去年的选举中承诺会给每个失业人员一份工作”。这些函数是互递归的吗？

在名为 file4.txt 的文本文件中输入以下文本。
政客 B 说“政客 A 是个骗子，因为他在去年的选举中承诺会给每个无家可归的人一套房子”。
政客 A 说“政客 B 是个骗子，因为他在去年的选举中承诺会给每个失业人员一份工作”。这些引文不是互递归的。

将 file1.txt 和 key = 7 作为程序 encryption0.C 的测试用例。将程序加载到 Visual C++ 中并执行。程序应生成一个名为 file2.txt 的文件。

提示：file1.txt 必须与程序位于同一目录中。

#### 11.2 使用指针操作重写给定程序中的 void encrypt(int offset, char *str) 函数，以替换数组操作，例如，用 *(str+i) 替换 str[i]。将 for 循环替换为 while 循环，其中必须使用终止符来检测字符串的末尾。对所做更改的代码进行注释。

#### 11.3 编写一个名为 int difference(char *filename1, char *filename2) 的函数，用于比较两个文件。文件名必须分别传递给参数 filename1 和 filename2。程序应返回不同的字符数（不匹配数）。例如，如果两个文件完全相同，则函数返回 0。如果程序检测到 10 个不匹配，则返回 10。如果一个文件比另一个长，则额外的字符计为差异。此函数必须使用字符串和指针操作，并逐个字符进行比较。您不得使用字符串比较的库函数。在函数开头写至少两行注释，描述此函数的功能及其实现方式。

#### 11.4 编写一个名为 void faultinjection(char *filename1, char *filename2, int n) 的函数，向参数 filename1 指定的文件中注入 n 个字符故障。每个字符故障是通过添加 -10 到 10 之间的随机数来修改一个字符。n 个故障的位置在文件的第一个字符和最后一个字符之间随机选择。修改后的文件存储在参数 filename2 指定的文件中。

注意：要生成随机数，可以调用库函数，例如 rand()。以下简单示例打印 0 到 99 之间的 20 个伪随机数。函数 srand(unsigned) 使用当前时间为随机数生成器播种，因此每次调用 rand() 生成的数字都会不同。

```
#define size 100
#include <stdio.h>
#include <stdlib.h> // function rand() is defined in this library
#include <time.h> // function time(NULL) is defined in this library
#include < >
main
{
    int i, rmd;
    srand((unsigned)time(NULL)); // Use current time as seed
    for (i = 0; i<20; i++) {
        rmd = rand() % size; // modulo operation
        printf("random = %d\n", rmd);
    }
}
```

#### 11.5 重写 `main()` 函数以执行伪代码中描述的以下操作。

```
}
}
```

```
encrypt file1.txt into file2.txt
decrypt file2.txt into file3.txt // use a negative key
Find the differences between file1.txt and file3.txt
Find the differences between file1.txt and file4.txt
Call faultinjection (file4.txt, file5.txt, n); // choose n = 5
Find the differences between file4.txt and file5.txt
```

### 12. 以下程序生成表示迷宫的地图，其中空格（空格）字符表示可通过路径的开放房间，而 "X" 字符表示任何路径都无法使用的封闭房间。起始位置由字符 "S" 标记，目标位置由字符 "G" 标记。对于给定的迷宫，可以编写程序检查是否存在从 "S" 到 "G" 的路径，如果存在则打印路径。在此练习中，我们只生成迷宫，不尝试编写程序来查找路径。给出了以下 C 代码，尝试理解其功能并根据以下问题进行更改。

```
/* This program exercises the operations on multidimensional array
#include <stdio.h>
#pragma warning(disable: 4996) // comment out if not in Visual Studio
#define maxrow 50
#define maxcolumn 50
char maze[maxrow][maxcolumn]; // Define a static array of arrays of characters.
int lastrow = 0;
// Forward Declarations
int triple(int);
void initialization(int, int);
void randommaze(int, int);
void printmaze(int, int);

int triple(int x) { // % is modulo operator.
    return ((x % 3 == 0) ? 1 : 0);
}

void initialization(int r, int c) {
    int i, j;
    for (i = 0; i < r; i++) {
        maze[i][0] = 'X'; // add border
        maze[i][c - 1] = 'X'; // add border
        maze[i][c] = '\0'; // add string terminator
        for (j = 1; j < c - 1; j++) {
            if ((i == 0) || (i == r - 1))
                maze[i][j] = 'X'; // add border
            else
                maze[i][j] = ' '; // initialize with space
        }
    }
}
```

// Add 'X' into the maze at random positions
void randommaze(int r, int c) {
 int i, j, d;
 for (i = 1; i < r - 1; i++) {
 for (j = 1; j < c - 2; j++) {
 d = rand();
 if (triple(d)) {
 maze[i][j] = 'X';
 }
 }
 }
 i = rand() % (r - 2) + 1;
 j = rand() % (c - 3) + 1;
 maze[i][j] = 'S'; // define Starting point
 do {
 i = rand() % (r - 2) + 1;
 j = rand() % (c - 3) + 1;
 } while (maze[i][j] == 'S');
 maze[i][j] = 'G'; // define Goal point
}
```

// Print the maze
void printmaze(int r, int c) {
 int i, j;
 for (i = 0; i < r; i++) {
 for (j = 0; j < c; j++)
 printf("%c", maze[i][j]);
 printf("\n");
 }
}
```

void main() {
 int row, column;
 printf("Please enter two integers, which must be greater than 3 and
 less than maxrow and maxcolumn, respectively\n");
 scanf("%d%d", &row, &column);
 while (((row <= 3) || (column <= 3) || (row >= maxrow) || (column >=
 maxcolumn)) {
 printf("Both integers must be greater than 3. Row must be less
 than %d, and column less than %d. Please reenter\n", maxrow, maxcolumn);
 scanf("%d\n%d", &row, &column);
 }

 initialization(row, column);
 randommaze(row, column);
 printmaze(row, column);
 //encryptmaze(row, column);
 //printmaze(row, column);
 //decryptmaze(row, column);
 //printmaze(row, column);
}
```

上述程序可以使用指针操作编写，而不是使用数组索引。以下代码显示了 initialization 函数的指针版本。

```
void initialization(int r, int c) {
    int i, j;
    char *p = 0;
    for (i = 0; i <= r; i++) {
        p = &maze[i][0];
        // It points to initial address of the ith row of the maze
        *p = 'X'; // add left border
        *(p + c - 1) = 'X'; // add right border
        *(p + c) = '\0'; // add string terminator
        for (j = 1; j < c - 1; j++) {
            if ((i == 0) || (i == r - 1))
                *(p + j) = 'X'; // add top and bottom borders
            else
                *(p + j) = ' '; // initialize inner maze with space
        }
    }
}
```

现在，你可以参考示例完成以下练习问题。

#### 12.1 使用宏定义重写函数 int triple(int)。

#### 12.2 通过用指针操作替换所有数组操作来重写函数 randommaze(row, column)。除获取指针的初始值外，您不得使用类似 maze[i][j] 的索引操作。

#### 12.3 通过用字符串操作替换所有字符操作来重写函数 printmaze(row, column)。

#### 12.4 根据指针操作编写函数 encryptmaze(row, column)。该函数将按照以下秘密规则加密迷宫：
- 将整数 i 添加到每个空格字符中，其中 i 是字符的行号。
- 将整数 j 添加到每个非空格字符（X、S 和 G）中，其中 j 是字符的列号。不要加密终止符字符 '\0'。





#### 12.5 编写函数 decryptmaze(row, column) 以解密迷宫。

#### 12.6 在 main() 函数中通过移除注释标记来调用 encryptmaze(row, column) 和 decryptmaze(row, column) 函数，并在加密后和解密后调用 printmaze(row, column)。

### 13. 给定以下程序。将给定程序另存为 contactbook.c。该程序接受一个命令行参数：用于保存联系人记录的数据库名称，假设数据库名称为 person.dbms。

可在 Visual Studio 环境中按以下方式传递命令行参数：

- (1) 使用 Visual Studio 编译并生成程序 contactbook.c。
- (2) 选择菜单“项目”和“属性...”。
- (3) 在“配置属性”项下，单击“调试”，并在“命令参数”字段右侧输入文件名 person.dbms。
- (4) 单击“确定”返回。
- (5) 现在可以执行程序了。

#### II. 还可以使用以下方法传递命令行参数：

- (1) 编译并生成程序。
- (2) 选择 MS Windows “开始”菜单。
- (3) 选择“运行...”。
- (4) 单击“浏览...”。
- (5) 浏览到存放 contactbook.c 的文件夹。
- (6) 进入“Debug”文件夹。（该文件夹应已由步骤 1 中的编译和生成命令创建。）
- (7) 选择名为 contactbook 的可执行程序，然后单击“打开”。
- (8) 应该能看到路径 "...\Debug\contactbook.exe"，
- (9) 在路径末尾追加文件名 person.dbms，中间用空格分隔。整个命令序列应如下所示： "...\Debug\ contactbook.exe" person.dbms。
- (10) 单击“确定”。程序应开始运行。

本次作业的任务如下。

#### 13.1 仔细阅读程序，确保理解程序及其中的每个函数。然后在每个函数的前向声明下方添加至少两行注释，以说明该函数的功能。

#### 13.2 编写一个名为 sort() 的函数。该函数应按名称字段的字典顺序对现有链表进行排序。使用最简单的排序算法。例如，选择排序：找到字典值最小的名称并将其放在链表的第一个位置，然后找到字典值次小的名称并将其放在第二个位置，依此类推。

#### 13.3 将你的 sort() 函数添加到程序中，并修改程序以在菜单中为用户提供额外的“sort”选项。

#### 13.4 测试程序的每个功能：插入、删除、搜索和排序。你可以退出程序并重新启动程序。存储在链表中的记录应被保存并重新加载到列表中。在 Visual Studio 中复制输出：选中要复制的文本，单击输出窗口左上角的小图标 "c:\"。选择“编辑-复制”。然后可以将输出粘贴到文本文件中。

```c
// Manipulation of files and singly linked list
// Command line parameter inputs
#include <stdio.h>
#include <stdlib.h>   // malloc is defined in this library
#include <string.h>   // string operations are defined in this library
struct contact {
    char name[30];
    char phone[20];
    char email[30];
    struct contact *next;
}*head = NULL;
char *file_name;
// forward declaration
void menu();
void branching(char c);
struct contact* find_node(char *str, int *position);
void display_node(struct contact *node, int index);
int insert();
int deletion();
int modify();
int search();
void display_all();
void load_file();
void save_file();
int main(int argc, char *argv[]) {
    char ch;
    if(argc != 2) {   // Two command line parameters required
        printf("Command Line Parameters Required !\n");
        printf("Try again.....\n");
        getchar();    // enter any character to return
        return -1;
    }
    printf("SINGLY LINKED LIST\n");
    printf("******************\n");
    file_name = argv[1];
    load_file();
    do {
        menu();
        fflush(stdin);   // Flush the standard input buffer
        ch = tolower(getchar()); // read a char, convert to lower case
        branching(ch);
    } while (ch != 'q');
    return 0;
}

void menu() {
    printf("\n\nMENU\n\n");
    printf("-----\n");
    printf("i: Insert a new entry.\n");
    printf("d: Delete an entry.\n");
    printf("m: Modify an entry.\n");
    printf("s: Search for an entry.\n");
    printf("p: Print all entries.\n");
    printf("q: Quit the program.\n");
    printf("Please enter your choice (i, d, m, s, p, or q) --> ");
}

void branching(char c) {
    switch(c) {
    case 'i': if(insert() != 0)
        printf("INSERTION OPERATION FAILED.\n");
        else
        printf("INSERTED NODE IN THE LIST SUCCESSFULLY.\n");
        break;
    case 'd': if(deletion() != 0)
        printf("DELETION OPERATION FAILED.\n");
        else
        printf("DELETED THE ABOVE NODE SUCCESSFULLY.\n");
        break;
    case 'm': if(modify() != 0)
        printf("MODIFY OPERATION FAILED.\n");
        else
        printf("MODIFIED THE ABOVE NODE SUCCESSFULLY.\n");
        break;
    case 's': if(search() != 0)
        printf("SEARCH FAILED.\n");
        else
        printf("SEARCH FOR THE NODE SUCCESSFUL.\n");
        break;
    case 'p': display_all();
        break;
    case 'q': save_file();
        break;
    default: printf("ERROR - Invalid input.\n");
        printf("Try again.....\n");
        break;
    }
}

int insert() {
    struct contact *node;
    char sname[30];
    int index = 1;
    printf("\nInsertion module....................\n");
    printf("Enter the name of the person to be inserted: ");
    scanf("%s", sname);
    node = find_node(sname, &index); // find duplicates
    if(node != NULL) {
        printf("ERROR - Duplicate entry not allowed.\n");
        printf("A entry is found in the list at index %d.\n", index);
        display_node(node, index);
        return -1;
    }
    else {
        node = (struct contact*) malloc(sizeof(struct contact));
        if (node == NULL) {
            printf("ERROR - Could not allocate memory !\n");
            return -1;
        }
        strcpy(node->name, sname);
        printf("Enter his telephone number: ");
        scanf("%s", node->phone);
        printf("Enter his email address: ");
        scanf("%s", node->email);
        node->next = head;
        head = node;
        return 0;
    }
}
int deletion() {
    char sname[30];
    struct contact *temp, *prev;
    int index = 1;
    printf("\nDeletion module....................\n");
    printf("Please enter the name of the person to be deleted: ");
    scanf("%s", sname);
    temp = head;
    while (temp != NULL) // search for the node to be deleted
        if (strcmp(sname, temp->name) != 0) //case insensitive
        {
            prev = temp;
            temp = temp->next;
            index++;
        }
        else {
            printf("Person to be deleted is found at index %d.", index);
            display_node(temp, index);
            if(temp == head) prev->next = temp->next;
            else head = head->next;
            free(temp); // Garbage collection
            return 0;
        }
    printf("The person with name '%s' does not exist.\n", sname);
    return -1;
}

int modify() {
    struct contact *node;
    char sname[30];
    int index = 1;
    printf("\nModification module...........\n");
    printf("Enter the name whose record is to be modified in the\n");
    printf("database: ");
    scanf("%s", sname);
    node = find_node(sname, &index);
    if(node != NULL) {
        printf("Person to be modified is found at index %d.", index);
        display_node(node, index);
        printf("\nEnter the new telephone number of this person: ");
        scanf("%s", node->phone);
        printf("Enter the new email address of this person: ");
        scanf("%s", node->email);
        return 0;
    }
    else {
        printf("The person with name '%s' does not exist \n", sname);
        printf("database.\n");
        return -1;
    }
}

int search() {
    struct contact *node;
    char sname[30];
    int index = 1;
    printf("\nSearch module............\n");
    printf("Please enter the name to be searched in the database: ");
    scanf("%s", sname);
    node = find_node(sname, &index);
    if(node != NULL) {
        printf("Person Searched is found at index %d.", index);
        display_node(node, index);
        return 0;
    }
    else {
        printf("The person '%s' does not exist.\n", sname);
        return -1;
    }
}

void display_all() {
    struct contact *node;
    int counter = 0;
    printf("\nDisplay module....................");
    node = head;
    while(node != NULL) {
        display_node(node, ++counter);
        node = node->next;
    }
    printf("\nNo more records.\n");
}

void load_file() {
    FILE *file_descriptor;
    struct contact *node, *temp;
    char str[30];
    file_descriptor = fopen(file_name, "rb"); // "b" for binary mode
    if(file_descriptor != NULL) {
        while(fread(str, 30, 1, file_descriptor) == 1) {
            node = (struct contact *) malloc(sizeof(struct contact));
            strcpy(node->name, str);
            fread(node->phone, 20, 1, file_descriptor);
            fread(node->email, 30, 1, file_descriptor);
            if(head != NULL) temp->next = node;
            else head = node;
            node->next = NULL;
            temp = node;
        }
        fclose(file_descriptor);
    }
}
```





```cpp
void save_file() {
    FILE *file_descriptor;
    struct contact *node;
    file_descriptor = fopen(file_name, "w");
    if(file_descriptor != NULL) {
        node = head;
        while(node != NULL) {
            fwrite(node->name, 30, 1, file_descriptor);
            fwrite(node->phone, 20, 1, file_descriptor);
            fwrite(node->email, 30, 1, file_descriptor);
            node = node->next;
        }
    }
    else {
        printf("\nERROR - Could not open file for saving data !\n");
        getchar();
        exit(-1);
    }
}
```

```cpp
struct contact* find_node(char *str, int *position) {
    struct contact *temp = head;
    while (temp != NULL) {
        if (strcmp(str, temp->name) == 0) {
            temp = temp->next;
            (*position)++;
        }
        else return temp;
    }
    return NULL;
}
```

```cpp
void display_node(struct contact *node, int index) {
    printf("\nRECORD %d:\n", index);
    printf("\t\tName:\t%s\n", node->name);
    printf("\t\tTelephone:\t%s\n", node->phone);
    printf("\t\tEmail Address:\t%s\n", node->email);
}
```

### 14. 遵循“精彩四步”抽象方法编写一个递归函数，在给定的整数数组中找到最大数。

### 15. 在第2.7节中，数组由一个简单的递归函数排序。在“精彩四步”抽象方法的第3步中，m被选为 n - 1。重写排序程序，但将m选为 n / 2（归并排序）。你可以假设初始大小n是2的幂，以简化问题。

### 16. 斐波那契数由以下公式定义：

fib(n) = \begin{cases} 0 & n = 0 \\ 1 & n = 1 \\ fib(n-1) + fib(n-2) & n \ge 2 \end{cases}

遵循“精彩四步”抽象方法在C语言中实现该函数。

- 16.1 定义规模为n的问题。
- 16.2 定义停止条件和返回值。
- 16.3 定义规模为m的问题。
- 16.4 解释如何从规模为m的解构建规模为n的解。
- 16.5 在C语言中实现该函数，用于计算整数 n \ge 0 的斐波那契数。
- 16.6 编写一个主程序，从键盘输入n；调用递归函数，然后打印结果。

### 17. 阿克曼函数对两个非负整数s和t递归定义如下：

A(s, t) = \begin{cases} t + 1, & \text{if } s = 0 \\ A(s - 1, 1), & \text{if } s > 0 \text{ and } t = 0 \\ A(s - 1, A(s, t - 1)), & \text{if } s > 0 \text{ and } t > 0 \end{cases}

- 17.1 遵循“精彩四步”抽象方法在C语言中实现该函数。函数应接受两个整数m和n，并返回A(s, t)的值，该值为长整数。请注意，阿克曼函数是一个增长非常快的函数。即使m和n的值为4，也会产生一个极大的数字，因此使用长整数作为返回值是必要的。
- 17.2 编写一个主程序，从键盘输入m和n；调用递归函数，然后打印结果。

# 第3章 面向对象编程语言C++

在第2章中，我们将C/C++作为一种命令式编程语言进行了讨论。虽然我们主要讨论了C，但使用了C/C++的概念。原因是C是C++的一部分，或者说C是C++的命令式部分。在本章中，我们将C++作为一种面向对象编程语言进行研究，或者说我们将关注该语言的面向对象特性。

面向对象编程的主要思想是使用抽象和可扩展的数据类型作为程序的构建模块。面向对象范式背后的原理由许多编程概念组成，包括以下内容：

- **抽象数据类型（类）：** 在类中封装相关信息。类（类型）用于声明由数据和操作（函数）组成的对象（变量）。可以通过数据类型中定义的操作准确控制对数据成员的访问。
- **继承：** 基于现有类（基类）派生出新类（派生类）。继承允许我们重用和扩展我们或他人定义的数据结构和函数。
- **类层次结构：** 使用继承将所有相关类链接在一起。
- **晚期绑定和多态性：** 支持使用晚期绑定的虚函数。允许类层次结构中对象的指针向下移动，并允许相同的函数调用绑定到函数的不同实现。

在本章中，我们将描述C++的面向对象特性。在本章结束时，你应该：

- 很好地理解面向对象编程范式；
- 能够在C++中定义带有数据成员（也称为成员变量）和成员函数（也称为方法）的类；
- 理解数据类型和类之间的异同；
- 理解编程语言中的内存分配机制以及三种内存分配机制：静态、栈和动态内存；
- 能够在程序设计中应用主要的面向对象概念，包括继承、类层次结构、多态性、动态内存分配和晚期绑定。

本章的组织如下。在第3.1节中，介绍了一个完整的C++程序示例。该程序将在后续章节中使用和解释。在第3.2节中，讨论了类的组成和定义。在第3.3节中，研究了静态和动态内存分配与释放。第3.4节讨论了面向对象编程范式的主要特性，包括类继承、基于继承的类层次结构、多态指针、虚函数和晚期绑定。在第3.5节中，讨论了C++异常和异常处理。

## 3.1 一个长程序示例：用C++编写的队列和优先队列

在本节中，我们展示了一个完整的C++程序，说明了我们将在后续章节中讨论的各种特性：

- 类定义；
- 使用作用域解析运算符在类内实现成员函数和在类外实现成员函数；
- 构造函数和析构函数；
- 成员函数重载；
- 创建栈对象和堆对象；
- 使用点运算符和指向成员的运算符访问类成员。

本节中的程序仅通过程序中嵌入的注释进行解释。程序的不同部分将在后续章节中进一步解释和研究。

```cpp
#include <iostream>
using namespace std;
class Queue { // Class definition
private: // private members can only be accessed in the class
int queue_size;
protected: // protected members can be accessed in derived classes
int *buffer; // pointer to first element of array
int front; // used for removing an element from the queue
int rear; // used for adding an element into the queue
static int counter; // It must be initialized outside the class
public: // public members can be accessed by all functions
Queue(void) { // constructor with no parameters
front = 0;
rear = 0;
queue_size = 10;
buffer = new int[queue_size]; // create a heap object of array
if (buffer != NULL) counter++; // counting objects
}
Queue(int n) { // overloaded constructor with one parameter
front = 0;
rear = 0;
queue_size = n;
buffer = new int[queue_size]; // create a heap object of array
if (buffer != NULL) counter++; // counting objects
}
virtual ~Queue(void) { // destructor
delete buffer; // You must use "delete [] buffer;" if buffer points
buffer = NULL; // to an array of objects, instead of integers.
counter--; // decrement the # of objects
}
```

```cpp
void enqueue(int v) { // add an element at the end of the queue
if (rear < queue_size)
buffer[rear++] = v;
else
if (compact())
buffer[rear++] = v;
}
```

```cpp
int dequeue(void) { // return and remove the 1st element from the queue
if (front < rear)
return buffer[front++];
else {
    cout << "Error: Queue empty" << endl;
    return -1;
}
}
```

```cpp
private:
bool compact(void); // implementation outside class
};
int Queue::counter = 0;
// static class member of Queue is initialized here outside class
// End of the class definition
```

```cpp
class PriQueue : public Queue { //PriQueue is derived from Queue
public:
int getMax(void); // return and remove the max value from priority queue
PriQueue(int n) : Queue(n) {};
// base class constructor may not be inherited. It has to be explicitly
// called. PriQueue's constructor simply calls Queue's constructor;
~PriQueue() { // base class destructor may not be called or inherited. We must explicitly use delete.
delete buffer;
buffer = NULL;
counter--; // decrement the counter of objects
}
};
```

```cpp
bool Queue::compact(void) { // using scope resolution operator
if (front == 0) {
cout<<"Error: Queue overflow"<<endl;
return false;
}
else {
for (int i=0;i<rear-front;i++)
buffer[i]=buffer[i+front];
rear = rear - front;
}
}
```





```
front = 0;
return true;
}
```

```
int PriQueue::getMax(void) { // get & remove max value from priority queue
int i, max, imax;
if (front < rear) {
    max = buffer[front];
    imax = front; // imax holds the index of current max value
    for (i=front;i<rear;i++) {
        if (max < buffer[i]) {
            max = buffer[i];
            imax = i;
        }
    }
    for (i=imax;i<rear-1;i++)
        buffer[i]=buffer[i+1]; // remove the max value
    rear = rear - 1;
    return max;
}
else {
    cout<< "Error: Queue empty"<<endl;
    return -1;
}
}
```

```
void main() {
    // main function must be outside any class
    Queue Q1(5); // will call constructor Queue(int)
    Q1.enqueue(2); // insert 2 into Q1
    Q1.enqueue(8); // insert 8 into Q1
    int x = Q1.dequeue();
    int y = Q1.dequeue();
    cout << "x = " << x << " y = " << y << endl;
    Queue *Q2 = new Queue(4); // will call constructor Queue(int)
    Q2->enqueue(12); // insert 12 into Q2
    Q2->enqueue(18); // insert 18 into Q2
    x = Q2->dequeue();
    y = Q2->dequeue();
    cout << "x = " << x << " y = " << y << endl;
    PriQueue *Q3 = new PriQueue(4); // will call constructor Queue(int)
    Q3->enqueue(12); // insert 12 into Q3
    Q3->enqueue(18); // insert 18 into Q3
    Q3->enqueue(14); // insert 14 into Q3
    x = Q3->getMax();
    y = Q3->getMax();
    cout << "x = " << x << endl << "y = " << y << endl;
    delete Q2; Q2 = NULL;
    delete Q3; Q3 = NULL;
}
```

## 3.2 类定义与组成

类是 C++ 程序的基本构建块。一个类由若干类成员组成。成员可以是数据成员或函数成员（也称为成员函数或方法）。

### 3.2.1 类定义

类定义的语法如图 3.1 所示。成员的访问权限有三个级别。如果成员前加有 public 访问权限，则该成员可以被类内外的任何函数访问。如果成员前没有加访问权限（默认访问权限）或加有 private 访问权限，则该成员只能被同一类中的成员函数访问。如果成员前加有 protected 访问权限，则该成员只能被同一类及其继承类（派生类）中的成员函数访问。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_164_0.png)

图 3.1. 类定义的语法图。

public 和 protected 访问权限允许满足条件的类组进行访问。C++ 还允许一个类通过定义友元访问来向任何特定的类或函数授予访问权限。例如，当你定义类 A 时，可以将类 B 和函数 C 列为友元。然后，类 B 中的所有函数和函数 C 都将能够访问 A 中的所有 public、protected 和 private 数据及函数。换句话说，友元函数拥有与类内函数相同的访问权限。请注意，友元关系不是双向的。如果类 A 将类 B 列为友元，则类 B 中的所有函数都可以访问类 A 中的所有成员。但是，类 B 中的函数不能访问 protected 和 private 成员。以下代码展示了声明友元类的示例。

```
#include <iostream>
using namespace std;
class Circle {
friend class Cylinder; // Declare class Cylinder as a friend
private:
double radius;
double area(double r) { return 3.1416*r*r; }
};
```

```
class Cylinder {
public:
    double volume(Circle &c, double r, double h) {
        double a = c.area(r); // area function is private in Circle class
        return a*h ;
    };
};

void main() {
    double v, r = 5, h = 10 ;
    Circle c;
    Cylinder y ;
    v = y.volume(c, r, h) ;
    cout << "cylinder volume = " << v << endl ;
    // The program will output: cylinder volume = 785.4
}
```

现在我们将检查第 3.1 节中给出的 Queue 示例中的类定义。在此示例中，我们定义了一个 Queue 类，它包含若干数据成员和函数成员。其中有一个数据成员是 private 的。有三个数据成员是 protected 的。所有函数成员都声明为 public，以便程序中的所有函数都可以访问它们。

在上一章中，我们讨论过 C 结构体由若干数据成员组成。正如你在 C++ 类的定义中所见，当满足以下条件时，C 结构体是类的一种特殊情况：

- 只有数据成员，没有成员函数；
- 所有成员都是 public 成员。

如果你熟悉 Java，可以看到两种语言的类定义相似。但是，C++ 允许你将成员函数的实现部分放在类之外，通过使用作用域解析运算符将规范（函数声明）与实现（函数体）分开。

### 3.2.2 作用域解析运算符

在 Java 中，成员函数（方法）的实现始终位于类定义内部。在 C++ 中，它们可以位于类定义内部（用于短函数）或类定义外部（用于较长函数）。将函数实现放在类中更高效，因为我们节省了跳转到另一个内存区域以访问实现所需的时间。但是，将实现与规范分开在结构上更清晰。

如果函数的实现位于类之外，我们必须指定该实现所属的类。C++ 中的作用域解析运算符用于此目的。它由类名和两个连续的冒号组成。通常，格式为

```
return_type class_name::function_name(parameters) (implementation);
```

对于我们上面讨论的 Queue 示例，我们将较短的函数 enqueue 和 dequeue 放在类中，而将较长函数的实现放在类之外，使用作用域解析运算符，即 "Queue::"，如下面的代码所示。

```
bool Queue::compact(void) { // Queue:: is the scope resolution operator
    if (front == 0) {
```

```
cout<<"Error: Queue overflow"<<endl;
return false;
}
else {
for (int i=0;i<rear-front;i++)
buffer[i]=buffer[i+front];
rear = rear - front;
front = 0;
return true;
}
}
```

对于更长的实现，如果实现非常长（例如，超过一百行），将成员函数的函数体放在类定义之外可以使结构更好。

### 3.2.3 类中的对象

与 C 中的结构体一样，C++ 中的类可以用于声明变量。由类声明的变量称为类的 **对象**。例如：

```
Queue r; // r is a variable (object) of Queue class.
Queue *s; // s is a pointer to a Queue variable.
r.enqueue(25); // push/add a number into the Queue variable
x = r.dequeue(); // pop/remove the front element from the Queue variable
s = new Queue; // create a heap object of the Queue and link it to s
s->enqueue(25); // push a number into the object pointed to by s
y = s->dequeue(); // pop the front element from the Queue object.
```

如本示例所示，我们可以从堆栈或堆中为变量（对象）分配内存。在此示例中，我们将 `r` 声明为 Queue 类的变量。该变量在编译期间从堆栈获取内存（或创建对象）。我们可以通过 `r.enqueue(int)` 操作立即将一个整数推入 `r` 对象。

另一方面，变量 `s` 不是 `Queue` 类的对象。它是指向堆中 `Queue` 对象的指针。该对象由 `new` 操作动态创建：

```
s = new Queue();
```

创建对象后，我们通过 `s->enqueue(int)` 操作将一个整数推入与 `s` 链接的对象。

### 3.2.4 构造函数和析构函数的定义

类中的 **构造函数** 是一种特殊的成员函数，其名称与类名相同。构造函数用于在创建对象时自动初始化对象。我们还可以定义具有不同参数个数或不同参数类型的多个构造函数。定义两个或多个同名函数称为 **重载**。只要这些函数具有不同的参数列表，编译器就会将它们视为不同的函数。

**析构函数** 是一种特殊的成员函数，其名称与类名相同，但前面加有波浪字符 "~"。波浪字符常用于取补运算，暗示析构函数是构造函数的补运算。析构函数用于删除对象（回收



garbage) 在类中创建，通常在构造函数中。析构函数不能有任何参数或返回值，因此不能被重载。构造函数的定义和使用基本与Java中的相同。但是，Java程序中没有析构函数。相反，Java使用内置的垃圾收集器自动收集所有没有引用的对象。

我们在示例程序的Queue类中定义了两个重载构造函数和一个析构函数。第一个构造函数没有参数，它创建一个包含10个元素的数组对象。第二个构造函数接受参数，并创建一个包含给定元素数量的数组对象。两个构造函数都将`front`和`rear`指针初始化为零，表示空队列。

构造函数和析构函数的定义相对简单。但是，理解构造函数如何分配内存以及析构函数如何释放内存并非易事。我们将把下一整节用于讨论C、C++和Java等命令式和面向对象编程语言中的一般内存管理。

## 3.3 内存管理和垃圾收集

当程序启动时，操作系统（OS）会向程序分配一段内存。分配给程序的内存由编程语言环境（运行时系统）管理，并分为三个区域：如图3.2所示的**静态**、**栈**和**堆**区域。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_167_0.png)

图3.2. 分配给程序的内存分区。

程序员可以通过以不同方式声明变量来选择从哪个区域获取内存。在C/C++中：

函数中所有**静态**局部变量都从静态内存获取内存。换句话说，如果我们希望任何变量从静态区域获取内存，可以在变量声明前添加限定符`static`，例如，`"static int s;"`将声明一个静态整数变量。所有全局变量（在任何函数外部声明的变量）都从静态内存获取内存，无论是否使用限定符`static`。

函数中所有非静态局部变量都从栈获取内存。这些函数包括全局函数和对象中的成员函数。这个栈也称为**程序运行时栈**，以便与计算机系统中使用的其他可能的栈区分开来。

所有动态分配的变量都从堆获取内存。在C中，由函数`malloc`分配的内存来自堆区域。在C++中，使用`new`分配的内存来自堆区域。如果一个类包含数据成员和函数成员，当使用new创建对象时，数据成员将从堆获取内存。但是，成员函数中的局部变量在函数执行之前不会获取内存，这些函数中的局部变量将从语言栈获取内存。

现在的问题是，使用这些不同的内存区域对程序员有什么不同？这个问题将在以下小节中回答。

### 3.3.1 静态：全局变量和静态局部变量

静态内存是静态分配的，即在编译阶段（程序执行前）分配。静态内存只有一个副本。对静态变量所做的更改将影响使用该变量的所有其他函数。只有在程序终止时，静态变量才会超出作用域。为什么我们需要静态局部变量？

以下函数展示了一种情况，其中使用静态局部变量优于使用全局变量：

```
void login() {
    static int counter = 0; // will be initialized only once
    readId_pwd();
    if (verified())
        counter++; // count the # of users logged in
}
```

此函数允许用户（调用者）登录到安全资源，并跟踪进入资源的用户数量。如果counter变量未声明为静态，则每次调用函数时都会重新分配和初始化该变量。作为静态变量，counter只会被分配和初始化一次。因此，该变量可以保留登录历史记录。

如果静态局部变量声明为类成员，则在声明时可能不会初始化。它必须使用作用域解析运算符在类外部初始化。在Queue类示例中，类中声明了一个静态局部变量counter。它必须使用作用域解析运算符在类外部初始化：

```
class Queue {
    ...
    static int counter; // declaration is inside the class
    ...
}
int Queue::counter = 0; // initialization is outside the class
```

变量counter在构造函数中递增，在析构函数中递减。该变量可以跟踪存在多少个Queue类的对象。

通常，静态局部变量可以声明为全局变量。但是，使用静态局部变量的优势有两点：

- 它将变量声明放在实际使用变量的位置。这使得程序更易于阅读和理解。
- 它防止其他函数访问该变量。作为全局变量，所有其他函数都可以读取和修改它。

虽然静态局部变量始终存在，但在函数外部不可见。在以下程序示例中，我们在login()函数中定义了一个静态局部变量counter，以及一个也称为counter的全局变量。虽然两个变量都从静态内存区域获取内存，但它们是两个不同的变量，没有名称冲突。

```
#include <iostream>
using namespace std;
int counter = 0;        // Global variable
void login(void) {
    static int counter = 0; // Static local variable
    counter++;
    cout << "login counter = " << counter << endl;
}
void main(void) {
    int i;
    for (i=0;i<5;i++) {
        counter = counter + 2;
        login();
    }
    cout << "global counter = " << counter << endl;
}
```

程序的输出如下。可以看出，在login()函数内，只有静态局部变量counter可见。在函数外，只有全局变量可见。

> login counter = 1
> login counter = 2
> login counter = 3
> login counter = 4
> login counter = 5
> global counter = 10

### 3.3.2 局部变量的运行时栈

局部变量是在函数内声明的变量。当控制进入函数时，栈上会创建一个内存块（称为栈帧）。所有非静态局部变量都从栈帧获取内存。当控制离开函数时，所有这些局部变量都会被释放，这些变量的内容不再有效（不再可访问）。关于用于容纳局部变量并支持可重入和递归函数调用的栈帧的更多详细信息将在附录A中讨论。

图3.3中的示例说明了栈内存分配。如图3.3左侧所示，该进程包含两个函数。main函数有一个局部变量i。bar函数有两个局部变量j和k。请注意，函数的形式参数是函数的局部变量。

状态(0)显示了执行main函数之前栈的初始状态。当控制进入main函数时，局部变量i在栈顶获取内存，如栈状态(1)所示。i的值初始化为0，然后递增到1。然后i作为实际参数传递给bar函数。当控制进入bar函数时，两个局部变量j和k在栈顶获取内存，如状态(2)所示。i的值传递给形式参数j。请注意，j和i有不同的内存位置。j拥有i值的副本。当在bar函数中修改j时，该修改对变量i没有影响。

```
int bar(int j) {
  int k = 2;
  j = j + k;
  return (j);
}
void main(void) {
  int i = 0;
  i++;
  i = bar(i);
}
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_170_0.png)

图3.3. 一个简单的程序及其运行时栈。

当控制退出bar函数时，变量j和k超出作用域。栈指针返回到进入函数之前的原始位置。因此，用于变量j和k的内存被释放，如栈状态(3)所示。因此，我们无法在函数外部访问j和k。最后，当控制退出main函数时，变量i也被释放，栈指针返回到进入main函数之前所处的位置，如图3.3中的栈(4)所示。

由于局部变量在超出作用域时会由运行时栈自动垃圾回收，因此程序员无需显式将内存返回给系统。

在了解用于为局部变量分配内存的栈后，我们可以轻松理解递归函数是如何实现的。事实上，不需要特殊机制。处理所有局部变量的栈也处理递归函数中的变量。

现在我们来看一下递归函数fac(n)。函数中有两个局部变量：形式参数n和一个临时变量fac，用于保存(n-1)!迭代的返回值。图3.4显示了递归函数fac(3)执行前和执行期间的运行时栈。

```
#include <iostream>
using namespace std;
int fac(int n) {
  if (n <= 1) return 1; else return n * fac(n - 1);
}
void main() {
  int i = 3, j;
  j = fac(i);
}
```





```cpp
cout << "j = " << j << endl;
}
```

状态 (0) 是调用函数 fac(3) 之前的状态。当控制首次进入函数 fac(n) 时，两个局部变量 n 和 fac 在栈上获得了内存，如状态 (1) 所示。形式参数 n 被初始化为实际参数 3，但变量 fac 尚未赋值。在第一次迭代中，调用 fac(n-1) 并重新进入函数。同样，两个局部变量从栈上获得内存。现在，n 被初始化为实际参数值 2，而 fac 尚未赋值，如状态 (2) 所示。在图 3.4 中，第二次迭代中的变量 n 和 fac 与第一次迭代中的 n 和 fac 不同，尽管它们碰巧具有相同的名称。由于它们具有不同的作用域，因此被视为不同的变量。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_171_0.png)

图 3.4. 递归程序的运行时栈。

在第二次迭代中，再次调用 fac(n-1)。在此次迭代中，n 被初始化为 1，且条件 (n <= 1) 为真。现在函数 fac(1) 实际上已完成。它之前未完成。现在一个值被返回到本次迭代中的 fac，如状态 (3) 所示。第 3 次迭代的返回完成了第 2 次迭代中的函数调用 fac(1)，返回值 fac = 1 被传入第 2 次迭代。然后操作 n * fac(1) 将产生值 2，如状态 (4) 所示。返回值 2 反过来将被传递到第 1 次迭代并产生值 6，如图 3.4 中状态 (5) 所示。当最终迭代完成时，fac(n) 函数退出，栈指针将返回到其原始状态 (0)。

如果将此处的递归函数调用与前一示例中的普通函数调用进行比较，可以看到栈上变量分配的过程以完全相同的方式处理。

实际上，在汇编语言（或机器码）级别，用于保存返回值的变量 fac 不在栈上。相反，使用了一个寄存器。寄存器可以被视为编译器使用的全局变量，对高级语言程序员不可见。由于寄存器概念不是高级语言编程的一部分，我们在此使用栈变量 fac 以使值传递在栈上可见。

### 3.3.3 堆：动态内存分配

数据段中的第三个区域是堆。堆用于 C 中 malloc(size) 等操作和 C++ 中 new class_name 等操作请求的动态内存分配。例如，在 C 中，

```
struct Contact { // define a structure
   char name[30];
   int phone;
} *p;
p = (struct Contact *) malloc(sizeof(struct Contact));
```

函数 malloc 将从堆中获取一个内存块。内存块的大小应为 Contact 类型变量的大小，我们将内存块的地址强制转换为 Contact 指针类型。在 C++ 中，我们使用 new 运算符为 Contact 类的对象获取内存，如下面的代码所示：

```
class Contact { // define a class
   char name[30];
   int phone;
};
Contact *p = new Contact();
```

从堆中获取内存的数据类型称为引用类型，因为它们的变量将内存地址（引用）作为其值。

### 3.3.4 作用域和垃圾回收

到目前为止，我们已经解释了何时应该使用静态、栈和堆内存。我们还解释了如何从静态、栈和堆区域获取内存。我们需要回答的最后一个问题是，我们是否需要担心垃圾回收？换句话说，我们是否需要释放我们分配的内存？这个问题的答案取决于我们在哪里获取内存。

根据定义，全局变量和静态变量应在程序的整个生命周期内存在（即使它们不可见），因此程序员或运行时系统都不应对其进行垃圾回收。当 main 函数退出时，启动程序的操作系统将回收分配给程序的整个内存段。因此，如果变量或对象是静态或全局的，我们无需担心收集其内存。

如果变量或对象从栈中获取内存，该内存将由系统自动释放。如第 3.3.2 节所述，当控制进入函数时，局部变量或对象从栈中获取内存。当控制退出函数时，栈指针将移回进入函数时所处的原始位置；也就是说，分配给局部变量的内存将返回到栈中。这种内存释放由语言的作用域规则管理：变量的作用域从声明开始，在块结束时结束。当变量超出作用域时，分配给该变量的内存将返回到系统。

但是，如果变量或对象从堆中获取内存，它不会被自动释放和回收。我们必须显式使用 free 和 delete 操作，分别返回 C 中由 malloc 分配和 C++ 中由 new 分配的内存。

现在我们回到本章前面讨论过的 Queue 示例。我们现在关注另一个函数中的构造函数和对象实例化，如下面的代码片段所示：

```
Queue(int n) { // overloaded constructor with one parameter
front = 0;
rear = 0;
queue_size = n;
buffer = new int[queue_size]; // create a heap object of array
}
void foo() {
  Queue Q1(5); // will call constructor Queue(int)
  Q1.enqueue(2); // insert 2 into Q1
  Q1.enqueue(8); // insert 8 into Q1
  int x = Q1.dequeue();
  int y = Q1.dequeue();
  cout << "x = " << x << endl << "y = " << y << endl;

  Queue *Q2 = new Queue(4); // will call constructor Queue(int)
  Q2->enqueue(12); // insert 12 into Q2
  Q2->enqueue(18); // insert 18 into Q2
  x = Q2->dequeue();
  y = Q2->dequeue();
  cout << "x = " << x << endl << "y = " << y << endl;

  delete Q2; Q2 = NULL;
  delete Q3; Q3 = NULL;
}
```

声明“Queue Q1 (5);”将创建图 3.5 图示左侧所示的栈对象 Q1。Queue Q1 有四个数据成员：queue_size、front、rear 和指针变量 *buffer。创建 Q1 时，将调用构造函数 Queue(int n)，并创建一个堆对象 int[5] 并将其链接到指针 *buffer，如图 3.5 图示右侧所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_173_0.png)

图 3.5. 先创建栈对象，再创建堆对象。

另一方面，带 new 运算符的声明“Queue *Q2 = new Queue(5);”将在栈上创建指针变量 Q2，然后从堆中创建具有四个数据成员的 Queue 对象。构造函数 Queue(int n) 将从堆中创建另一个对象 int[5] 并将其链接到指针 *buffer，如图 3.6 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_174_0.png)

图 3.6. 指针变量从栈中创建；队列对象和 int [5] 对象从堆中创建。

由于任何程序都只能分配到有限的内存，垃圾回收至关重要，特别是对于那些不断添加和删除数据的程序。在 Java 中，实现了一种自动且昂贵的垃圾回收机制来收集未使用的内存。它之所以昂贵，是因为系统必须为每个创建的对象维护一个引用计数器。当引用计数器降至零时，对象不再可访问，因此可以被回收。C++ 没有自动垃圾回收机制。垃圾部分由系统回收，部分由程序员负责。表 3.1 总结了静态、栈和堆内存的内存分配和释放机制及其应用。

| 内存 | 分配 | 释放 | 应用 |
| :--- | :--- | :--- | :--- |
| 静态 | 全局变量：在任何类或函数之外声明；带 static 前缀的局部变量 | 当 main 函数退出时由系统释放 | 全局或局部上下文中的唯一副本 |
| 栈 | 在函数中声明的局部变量 | 当函数退出时由系统释放 | 函数中使用的临时变量 |
| 堆 | 在 C 中使用 malloc；或在 C++ 中使用 new | 程序员必须在 C 中显式使用 free；或在 C++ 中使用 delete | 除非显式删除，否则永远不应超出作用域的变量 |

表 3.1. 不同类型内存的分配和释放。

从表中可以看出，堆是程序员需要进行垃圾回收的唯一内存。如果你编写构造函数并在构造函数中创建对象，则必须编写析构函数并在析构函数中调用 delete 操作以删除对象。如果你使用的是他人定义的类，则无需担心回收构造函数中创建的对象。析构函数应自动回收对象。

如果你在程序中创建对象，则必须在适当位置调用 delete 操作以删除对象。例如，假设你正在编写一个维护数据库的程序。你在名为 insertion() 的函数中创建一个对象，该函数向数据库中添加新数据项。然后你应该有一个名为 deletion() 的函数，用于从数据库中删除不需要的数据项。在 deletion 函数中，你不仅应删除指向数据项的链接，还应使用 delete 操作回收保存数据项的内存。如果不这样做，你将产生内存泄漏，最终会导致整个系统失败（内存不足）。现在考虑 Queue 示例中 foo() 函数的内存释放。我们创建了一个栈对象 q1，并在其中创建了一个堆对象



构造函数并与 `Q1` 中的 `buffer` 指针关联，如图 3.5 所示。当 `Q1` 超出作用域时，`Q1` 会被返回到栈中。那么与 `Q1` 关联的堆对象（整数数组）会发生什么呢？如果 `Q1` 仅仅被释放，堆上的对象将会悬空且永远无法被访问或垃圾回收。为了避免这种情况，C++ 运行时系统会在函数退出时调用析构函数，以删除在构造函数中创建且与即将超出作用域的对象关联的任何对象。

在上面示例中的 `foo()` 函数里，我们也创建了一个堆对象并将其与 `Q2` 关联。由于该对象不是在构造函数中创建的，我们必须在析构函数之外调用 `delete` 操作来删除该对象。我们在退出 `foo()` 函数之前调用 delete 操作。当与 `Q2` 关联的对象被释放时，与该对象关联的堆对象（整数数组）会发生什么，如图 3.6 所示？同样，为了垃圾回收在构造函数中创建的堆对象，`delete` 操作会调用析构函数来删除在构造函数中创建且与正在被删除的对象关联的任何对象。

总之，析构函数将在以下情况中被调用：

- 1. 当函数退出且局部对象（来自栈）超出作用域时。析构函数将被调用，以在局部对象的内存超出作用域之前垃圾回收与局部对象关联的任何对象。
- 2. 当程序（`main` 函数）结束且存在全局或静态对象时。由于 `main` 函数被视为与其他函数一样，析构函数将被调用。但是，当 `main` 函数退出时，整个程序退出，操作系统将收回分配给程序的整个内存段。
- 3. 当调用 `delete` 函数时。使用 `new` 运算符（来自堆）在类外部分配的对象必须使用 `delete` 运算符显式释放。析构函数将被调用，以垃圾回收与即将被删除的对象关联的任何对象。
- 4. 当显式调用析构函数时。析构函数只是一个函数。用户可以像调用任何其他函数一样调用析构函数。

此外，为了垃圾回收对象集合中的内存，我们需要通过迭代结构删除每个对象。例如，要删除一个对象链表，不能简单地将头指针设为 null 或仅删除头节点。下面是一个使用 while 循环删除链表的示例，它从头到尾逐个删除对象。

```
temp = head;
while (temp != null) {
    temp = temp->next;
    delete head;
    head = temp;
}
```

也可以使用递归过程从尾到头逐个删除对象，如下面的代码所示：

```
void deleteList(ListNode *p) {
    if (p == null)
        return;
    else {
        deleteList(p->next); // size-(n-1) problem
        delete p;
    }
}
```

我们如何删除对象数组？我们可以使用循环删除每个元素，就像上面示例中所做的那样。

然而，语言提供了一个库函数，可以逐个删除所有元素，而无需用户显式使用循环。该操作是 `delete[] p;`，其中 `p` 指向对象或结构体的数组。下面的代码展示了使用 `delete[] p` 操作的示例：

```
#include <iostream>
using namespace std;
#define size 4
class arrayObject {
public:
    int x; double y;
    arrayObject() { // constructor showing it is called by printing
        cout << "arrayObject's constructor called" << endl;
    }
    ~arrayObject() { // destructor showing it is called by printing
        cout << "arrayObject's destructor called" << endl;
    }
};
void main() {
    arrayObject *p, *q; // declare two pointer variables to the object
    p = new arrayObject[size]; // Create an array of objects
    for (q = p; q < p + size; q++) { // Initialize the objects
        q->x = 10;
        q->y = 1.5;
    }
    for (q = p; q < p + size; q++) {
        cout << "Element address " << q << " Element x value: " << q->x << endl;
        cout << "Element address " << q << " Element y value: " << q->y << endl;
    } delete[] p;
}
```

程序的输出显示析构函数被调用了四次（数组的大小），因为 delete 操作被自动调用了四次来删除数组的每个元素。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_176_0.png)

### 3.3.5 内存泄漏检测

为了确保你的程序没有内存泄漏，你应该创建一个内存分配和释放表，列出所有 malloc（new）调用以及相应的 free（delete）调用，这些调用用于垃圾回收由 malloc（new）调用创建的内存。

已开发出用于检测内存泄漏的工具。Visual Studio 内置了一个用于检测可能泄漏的工具。要使用该工具，你需要定义标志以将 malloc 调用映射到 C 运行时（CRT）调试器，并包含必要的库函数。

我们将使用以下程序来演示在 Visual Studio 中进行内存泄漏检测。该程序是第 2 章第 2.10 节中讨论的案例研究的 C++ 版本。

```
#include <iostream>
#include <string>
#include <stdlib.h> // include memory leak detection library functions
#include <crtdbg.h> // include memory leak detection library functions
#pragma warning(disable: 4996) // comment out if not in Visual Studio
using namespace std;
/********************************************************************* Macros *********************************************************************/
#define _CRTDBG_MAP_ALLOC // Define flag to map malloc calls to debugger
#define ARRAY_SIZE 32
/********************************************************************* Forward Declarations *********************************************************************/
class container;
class person;
void branching(char c, container** pointerToHead); // given
char* get_name();
void printFirst(container* root);
int insertion(container** pointerToHead);
person* search(container* root, char* sname);
void deleteFirst(container** pointerToHead);
void deleteAll(container** pointerToHead);
void printAll(container* root);
/********************************************************************* Class Definitions *********************************************************************/
// A class to hold attributes of a person
class person{
public:
char *name; // a pointer to string. No memory for the string
char *email; // a pointer to string. No memory for the string
int phone;
person() { // Default constructor.
name = NULL;
email = NULL;
phone = 0;
};
// Constructor WITH parameters to initialize the class properties
person(char *cName, char *cEmail, int iPhone) {
name = new char[ARRAY_SIZE]; // acquiring memory for storing
email = new char[ARRAY_SIZE]; // acquiring memory for storing
strcpy(name, cName); // initialize name
strcpy(email, cEmail); // initialize email
phone = iPhone; // initialize phone
};
virtual ~person() { // Destructor: Deallocate all heap memory.
delete name;
delete email;
};
};

class container { // A class for nodes of the linked list.
public:
person *plink; // points to a person object
container *next;
container() { // Default Constructor
plink = NULL;
next = NULL;
};
// Constructor initializing plink and next.
container(person *p, container *n) {
plink = p;
next = n;
};
};

int main() { // Entry point of the program.
container* head = NULL; // Declare head as a local variable of main
// Print a menu for selection
char ch = 'i';
do {
std::cout << "Enter your selection" << endl;
std::cout << "\t:i: insert a new entry" << endl;
std::cout << "\t:d: delete one entry" << endl;
std::cout << "\t:r: delete all entries" << endl;
std::cout << "\t:s: search an entry" << endl;
std::cout << "\t:p: print all entries" << endl;
std::cout << "\t:q: quit" << endl;
std::cin >> ch;
ch = tolower(ch); // Convert any uppercase char to lowercase.
branching(ch, &head); // passing pointer to head pointer
std::cout << endl;
} while (ch != 'q');
```



```
return 0;
};
// Branch to different tasks; search, delete, print
void branching(char c, container** pointerToHead) {
    char *p;
    switch (c) {
    case 'i':
        insertion(pointerToHead); break;
    case 's':
        p = get_name();
        search(*pointerToHead, p); break;
    case 'd':
        deleteFirst(pointerToHead); break;
    case 'r':
        deleteAll(pointerToHead); break;
    case 'p':
        printAll(*pointerToHead); break;
    case 'q':
        deleteAll(pointerToHead); // free all memory
        _CrtDumpMemoryLeaks(); // Call memory leak report function
        break;
    default:
        std::cout << "Invalid input. Please select again" << endl;
    }
}
```

```
// Recursively delete the entire list given the head of a linked list.
void deleteAll(container** pointerToHead) {
    if (*pointerToHead == NULL) {
        std::cout << "\nThe list is empty. Nothing was deleted." << endl;
        return;
    }
    else
    {
        // Delete the next item in the list.
        deleteAll(&(*pointerToHead)->next); // recursive call
        deleteFirst(pointerToHead);
    }
}
```

```
// Delete the first person node in the linked list.
void deleteFirst(container** pointerToHead) {
    int i = 0;
    container *toDelete = NULL;
    if (*pointerToHead == NULL) { // *pointerToHead is the head of the list
        std::cout << "\nThe list is empty. Nothing was deleted." << endl;
    }
// (*pointerToHead)->next is equivalent to saying head->next
else if ((*pointerToHead)->next == NULL) {
    // delete (*pointerToHead)->plink; // delete the person object
    delete *pointerToHead;
    *pointerToHead = NULL;
}
else{
    toDelete = *pointerToHead; // toDelete = head;
    *pointerToHead = (*pointerToHead)->next; //head = head->next;
    // delete toDelete->plink; // delete the person object
    delete toDelete;
    toDelete = NULL;
    std::cout << "\nA container node was deleted." << endl;
}
};
```

```
/* Inserts the person lexicographically given the head of a list.
Note: A < a so all capital letters will be ordered first. */
int insertion(container** pointerToHead) {
    int i = 0;
    container* newNode = NULL, *iterator = NULL, *follower = NULL;
    person* newPerson = NULL;
    char name[ARRAY_SIZE];
    char email[ARRAY_SIZE];
    int phone = 0;
    newNode = new container();
    // Case 1: The program is out of memory.
    if (newNode == NULL) {
        std::cout << "Fatal Error: Out of Memory. Exiting now." << endl;
        return 0;
    }
    // Case 2: The structure still has unfilled slots.
    else{
        cin.ignore();
        std::cout << "Enter the name:" << endl;
        std::cin.getline(name, ARRAY_SIZE, '\n');
        std::cout << "Enter the phone number:" << endl;
        std::cout << "Enter the e-mail:" << endl;
        cin.ignore();
        std::cin.getline(email, ARRAY_SIZE, '\n');
        newPerson = new person(name, email, phone);
        if (newPerson == NULL) {
            std::cout << "Fatal Error: Out of Memory. Exiting now." << endl;
            return 0;
        }
        else{
            newNode->plink = (newPerson);
            if (*pointerToHead == NULL) {
                *pointerToHead = newNode;
                (*pointerToHead)->next = (NULL);
                return 0;
            }
            else{
                if (strcmp(newPerson->name, (*pointerToHead)->plink->name)
                    < 0) {
                    newNode->next = (*pointerToHead);
                    *pointerToHead = newNode;
                    return 0;
                }
                iterator = *pointerToHead;
                follower = iterator;
                while (iterator != NULL) {
                    if (strcmp(newPerson->name, iterator->plink->name) <
                        0) {
                        newNode->next = (iterator);
                        follower->next = (newNode);
                        return 0;
                    }
                    follower = iterator;
                    iterator = iterator->next;
                }
                follower->next = (newNode);
                newNode->next = (NULL);
                return 0;
            }
        }
    }
    return 0;
};
char * get_name() { // Read the input from the user.
// Use dynamic memory which does not go out of scope
char *p = new (char[ARRAY_SIZE]);
std::cout << "Please enter a name for the search: " << endl;
std::cin >> p;
return p;
};
// Print the name, e-mail, phone, and education level of each person.
```

```
// It calls the helper printFirst to recursively print the list
void printAll(container* root) {
  container* iterator = root;
  //Case 1: The list is empty
  if (iterator == NULL) {
    std::cout << "\nNo entries found." << endl;
    return;
  }
  // Case 2: The list has at least one item in it
  else {
    printFirst(root);
    return;
  }
};
```

```
void printFirst(container* root) { // Print the root of the linked list
  if (root == NULL) {
    std::cout << "\n\nname = " << root->plink->name << endl;
    std::cout << " email = " << root->plink->email << endl;
    std::cout << " phone = " << root->plink->phone << endl;
    printFirst(root->next);
  }
};
```

```
// Find a person by comparing names given the head of the linked list.
person* search(container* root, char* sname) {
  container* iterator = root;
  while (iterator != NULL) {
    if (strcmp(sname, iterator->plink->name) == 0) {
      std::cout << "\n\nname = " << iterator->plink->name << endl;
      std::cout << " email = " << iterator->plink->email << endl;
      std::cout << " phone = " << iterator->plink->phone << endl;
      delete sname; // garbage collection
      return iterator->plink;
    }
    iterator = iterator->next;
  }
  std::cout << "The name does not exist." << endl;
  delete sname; // garbage collection
  return NULL;
}
```

在 deleteFirst 函数中，有两个 delete 操作被故意注释掉：

```
// delete (*pointerToHead)->plink; // delete the person object
// delete toDelete->plink; // delete the person object
```

这会导致内存泄漏，因为当容器对象被删除时，与其关联的人员对象不会被删除。如果我们绘制内存分配和释放表，就能检测到这个内存泄漏，如表 3.2 所示，该表列出了所有内存分配及其对应的释放。简单原则是：每个 new（或 malloc）操作都必须有一个对应的 delete（free）操作来释放内存。

| 函数名 | new() 调用 | 函数名 | delete 调用 |
| :--- | :--- | :--- | :--- |
| constructor() | name = new (char[ARRAY_SIZE]) | destructor() | delete name |
| person() | email = new (char[ARRAY_SIZE]) | ~person() | delete email |
| get_name() | char *p = new (char[ARRAY_SIZE]) | search() | delete sname |
| insertion() | newNode = new container() | deleteFirst() | delete *pointerToHead 或 delete toDelete |
| insertion() | newPerson = new person(name, email, phone); | deleteFirst() | 未找到与该 new() 调用匹配的 delete 操作。 |

表 3.2. 内存分配和释放表。

如果我们取消 deleteFirst 函数中以下两行代码的注释，表格将完整，内存泄漏问题将得到解决。

```
// delete (*pointerToHead)->plink; // delete the person object
// delete toDelete->plink; // delete the person object
```

另一种可能的实现是在容器类的析构函数中删除人员对象，而不是在 deleteFirst 函数中：

```
virtual ~container() {
    delete plink;
};
```

使用析构函数的优点是，即使用户的 deleteFirst 函数忽略了调用 delete plink 的需要，也可以确保不会发生内存泄漏。

已开发出各种工具来检测内存泄漏。Visual Studio 内置了一个检测可能泄漏的工具。要使用该工具，需要定义标志以将 malloc 调用映射到 CRT 调试器并包含必要的库函数，如下面的代码片段所示。

```
#define _CRTDBG_MAP_ALLOC // Define flag to map malloc calls to debugger
#include <stdlib.h> // include memory leak detection library functions
#include <crtdbg.h> // include memory leak detection library functions
// your other code here
_CrtDumpMemoryLeaks(); // Call memory leak reporter before returning
return;
```

内存泄漏检测代码已包含在前面的示例中。当我们以调试模式（启动调试）运行代码，并且两个 delete 操作被注释掉时，将生成以下内存泄漏报告：

```
Detected memory leaks!
Dumping objects ->
(188) normal block at 0x0068C440, 32 bytes long.
Data: <john@asu.edu > 6A 6F 68 6E 40 61 73 75 2E 65 64 75 00 CD CD CD
```




(187) 位于 0x0068C3E0 的普通块，长度为 32 字节。
Data: <John > 4A 6F 68 6E 00 CD CD CD CD CD CD CD CD CD CD
(186) 位于 0x0068C390 的普通块，长度为 16 字节。
Data: < h @ h 9 > 94 FD 1E 01 E0 C3 68 00 40 C4 68 00 39 9C DC 02
对象转储完成。
程序 '[9044] MyCppProject.exe' 已退出，退出代码为 0 (0x0)。

取消注释这两个 delete 操作，或者在包含析构函数 ~container() 的 delete plink 操作后，内存泄漏问题将得到修复。

您可以在以下网址找到有关 Visual Studio 内存泄漏检测工具的更多详细信息：

https://msdn.microsoft.com/en-us/library/x98tx3cf.aspx

其他编程环境也有内存泄漏检测工具。例如，Valgrind 是一个 GNU GCC/C++ 内存泄漏检测工具。其详细信息可在以下网址找到：

http://www.valgrind.org/docs/

该工具已安装在 ASU 通用服务器的 GNU GCC/C++ 中。可以使用以下命令来包含内存泄漏检测工具：

```
g++ -o myProg -g myProg.cc // Compile
// The use of -g allows exact line numbers in error messages
valgrind --leak-check=full --tool=memcheck ./myProg
```

## 3.4 继承

### 3.4.1 类封装与继承

C 语言不支持一个结构体向另一个结构体的继承。不过，我们仍然可以共享之前定义的结构体。复用现有结构体的方式是通过类封装机制，即我们可以在一个结构体中声明另一个结构体的变量，从而无需重新定义现有结构体。这种封装机制在 C++ 中也可用。例如，假设我们已按如下方式定义了一个 Employee 类：

```
class Employee {
char name[30];
long id;
char department[50];
int salary(int base, int bonus) { ... };
int tax(int thisMonth, int thisYear) { ... };
}
```

现在我们想要定义一个链表来保存所有员工的信息。我们可以用以下两种不同的方式定义员工节点类：

```
// Definition 1:
class EmployeeNode {
Employee data; // containing the class Employee
EmployeeNode *next;
}
```

```
// Definition 2:
class EmployeeNode2 {
   char   name[30];
   long   id;
   char   department[50];
   int    salary(int base, int bonus) { ... };
   int    tax(int thisMonth, int thisYear) { ... };
   EmployeeNode *next;
}
```

在 EmployeeNode1 的定义中，我们在 EmployeeNode1 类中包含了一个 Employee 类，而在 EmployeeNode2 的定义中，我们将所有数据成员和成员函数复制（重写）到新类中。这两种定义各有什么优缺点？

使用封装机制的优点如下：

- 新类更加简洁；
- EmployeeNode1 具有一个抽象层级。该类仅有两个成员：一个包含员工信息的数据成员，以及一个指向下一个节点的指针。通常，我们不需要数据的详细信息。但是，如果我们确实需要访问数据成员的详细信息，则会稍微不那么方便。例如，如果通过“EmployeeNode x;”声明一个对象，则我们需要使用 x.data.name（三个部分）、x.data.id、x.data.department、x.data.salary() 和 x.data.tax() 来访问成员，并使用 x.next（仅两个部分）来访问 EmployeeNode1 对象中的下一个成员。由于 Employee 类中的成员与 EmployeeNode1 中的下一个成员在语义上不相关，因此将它们分离到两个不同的层级是合理的。

如果这些成员在语义上相关且不应分离，第二个优点可能会变成缺点。现在我们基于员工类定义两个新的管理器类，如下所示：

```
// Definition 1:
class Manager1 {
   Employee empl;   // containing the class Employee
   int    rank;
}
```

```
// Definition 2:
class Manager2 {
   char   name[30];
   long   id;
   char   department[50];
   int    salary(int base, int bonus) { ... };
   int    tax(int thisMonth, int thisYear) { ... };
   int    rank;
}
```

在这里，管理器类中定义的额外成员 rank 与 Employee 类中的成员相关。它应与其他成员置于同一层级，以便成员 name、id、department、salary() 和 tax() 可以像访问成员 rank 那样进行访问。因此，类定义 Manager2 比 Manager1 更合适。

Manager2 类定义有什么问题？在另一个类中重复成员的方法存在几个问题：

- 它浪费时间和空间，尤其是当 `Employee` 类中的成员函数 `salary()` 和 `tax()` 非常长时。
- 更严重的问题是数据完整性：您的程序中存在冗余结构。当您更改 `Employee` 类时，必须更改 `Manager2` 类以保持数据完整性。如果在不同位置有多个冗余数据，则代码非常难以维护。

面向对象编程语言引入了继承机制来解决这个问题。**继承机制**支持基于现有类定义新类。在 C++ 中，现有类称为**基类**，新类称为**派生类**。在 Java 中，它们分别称为父类（超类）和子类（派生类）。继承机制允许派生类

- 继承基类的所有成员（数据成员和成员函数），而无需重复其中任何一个；
- 能够添加新成员；
- 能够重新定义基类的成员。

使用继承机制，我们可以按如下方式定义一个新的管理器类：

```
class Manager3 : public Employee {
    int rank;
}
```

`Manager3` 类的使用方式与 `Manager2` 类完全相同；也就是说，我们可以像使用新成员 `rank` 一样访问从 `Employee` 类继承的成员。唯一的区别是，当 `Employee` 类的成员被修改时，`Manager3` 类的继承成员会自动修改。

从上述讨论可以看出，封装和继承机制有不同的应用场景。现在的问题是，如何为特定情况决定使用哪种机制？如上所述，我们可以根据新成员是否确实与基类中的成员相关来做出决定。帮助您做出决定的另一种方法是将封装关系和继承关系分别表征为 **“has-a”** 关系和 **“is-a”** 关系。例如，员工节点（在链表中）有一个员工作为其数据，一辆汽车 has-a 轮子，一所大学 has-a 学生；而一位经理 is-an 员工，像素 is-a 点，等等。每当 has-a 关系成立时，我们应用封装机制；每当 is-a 关系成立时，我们应用继承机制。例如：

- 与认为员工节点 `is-an` 员工相比，更好的做法是认为员工节点 `has-an`（包含一个）员工，因此我们应该应用封装机制。
- 与认为经理 `has-an`（包含一个）员工相比，更好的做法是认为经理 `is-an` 员工，因此我们应该应用继承机制。

现在我们来看看本章开头的 `Queue` 和 `PriQueue` 示例。显然，与认为 `PriQueue` `has-a` `Queue` 相比，更好的做法是认为优先队列 `PriQueue` `is-a` `Queue`。因此，我们使用继承机制来定义 `PriQueue`。

```cpp
class PriQueue : public Queue {
public:
int getMax(void); // return and remove the max value from the queue
PriQueue(int n) : Queue(n) { };
// base class constructor may not be inherited. It has to be explicitly
// called. PriQueue's constructor simply calls Queue's constructor;
~PriQueue() { // base class destructor may not be called here or
delete buffer; // inherited. We must explicitly use delete.
buffer = 0;
};
};
```

第三行在 PriQueue 类中定义一个新成员，用于返回并删除队列中值最大的元素。第四行定义了 PriQueue 类的构造函数。请注意，基类的构造函数可能不会被继承。它必须显式调用。PriQueue 的构造函数只是调用 Queue 的构造函数。下一个成员函数是 PriQueue 类的析构函数。基类的析构函数可能不会被继承，并且可能不会在派生类的析构函数中被调用。因此，我们必须使用显式 delete 操作来删除在 PriQueue 类构造函数中创建的对象。

继承对于关联许多相关类并将它们组织成类层次结构非常有用。从本节及后续章节开始，我们将使用一个更复杂的示例来说明面向对象编程语言的主要特性，包括继承、类层次结构、虚函数、晚期绑定、多态性和类型检查。

### 3.4.2 继承与虚函数

在使用继承时，如果一个成员仅与其基类共享名称，但具有不同的数据结构或功能，我们可以在派生类中重新定义或重写该成员。要重新定义类的任何成员，必须在名称前放置关键字 virtual。在派生类中，我们可以（但不必）在已声明为 virtual 的成员前使用关键字 virtual。如果一个成员被声明为 virtual，则派生类中所有重新定义的成员都将是 virtual，无论是否使用了关键字 virtual。如果类用作基类且派生类中定义了析构函数，则类的析构函数必须定义为 virtual。

以下程序定义了四个类：Color、Shape、Rectangle 和 Triangle。Shape 是基类，Rectangle 和 Triangle 是其子类。Color 与其他类没有继承关系。它作为 Shape 类的成员使用。该程序演示了继承和虚函数的使用。

```cpp
#include <iostream>
#include <stdlib.h>
#include <stdio.h>
#include <string>
using namespace std;
#pragma warning(disable: 4996) // comment out if not in Visual Studio
class Color {
public:
string name;
```


```
public:
Color(string color) {
    name = color;
}
}
class Shape {
protected:
    int width, height;
    string *shapeName;
    Color *color;
public:
    Shape(int edge = 0, const char *name = "Shape") {
        width = edge;
        shapeName = new string(name);
        color = NULL;
    }
~Shape() {
    delete shapeName;
}
int area() {
    cout << "Called Shape's area." << endl;
    return 0;
}
virtual void print_name() {
    cout << "I am a " << *shapeName << endl;
}
virtual void print_color() = 0;
};
class Rectangle : public Shape {
public:
    Rectangle(int rectWidth = 0, int rectHeight = 0) : Shape(rectWidth,
    "Rectangle") {
        height = rectHeight;
        color = new Color("Red");
    }
~Rectangle() {
    delete color;
}
int area() {
    cout << "Called Rectangle's area." << endl;
    return (width * height);
}
void print_name() {
    cout << "I am a: " << width << " x" << height << " " << *shapeName
<< endl;
}

void print_color() {
    if (color != NULL)
        cout << "I am " << color->name << endl;
}
}

class Triangle : public Shape {
public:
    Triangle(int triBase = 0, int triHeight = 0) : Shape(triBase, "Triangle")
    {
        height = triHeight;
        color = new Color("Blue");
    }

    ~Triangle() {
        delete color;
    }

    int area() {
        cout << "Called Triangle's area." << endl;
        return (width * height / 2);
    }

    void print_name() {
        cout << "I am a: " << *shapeName << " with a right angle" << endl;
    }

    void print_color() {
        if (color != NULL)
            cout << "I am " << color->name << endl;
    }
}

int main(int argc, char *argv[]) {
    Shape *shape;
    Rectangle rect(12, 7);
    Triangle tri(15, 8);
    rect.area();
    tri.area();
    shape = &rect;
    shape->print_name();
    shape->area();
    shape->print_color();
    shape = &tri;
    shape->print_name();
    shape->area();
    shape->print_color();
}
return 0;
}
```

The output of the program is given as follows:

![](img/2d62ff58ee858b9744f03ead2bbceaf2_190_0.png)

In the base class of the program, print_name function is defined as virtual, and the same function is redefined in the Rectangle and Triangle class to print different information.

You can also define an **abstract function**, an interface, or a **pure virtual function**, by assigning the virtual function to 0. In the base class of the program, the print_color function is an abstract function:

```
virtual void print_color() = 0;
```

An abstract function must be overridden in the derived classes. If a class contains an abstract function, the class is an **abstract class** and it cannot be used to instantiate an object. It can only be used to derive new classes. In this example, Shape class is an abstract class.

### 3.4.3 Inheritance and hierarchy

Assume that we are developing a database for a university to hold personnel information of students and employees. We break the information to be stored into multiple classes and organize the classes in a hierarchy using inheritance. As shown in Figure 3.7, the class Personnel is the root of the inheritance tree. Classes Student and Employee inherit Personnel. Classes Faculty, Staff, and Consultant inherit Employee, etc. In each class, a number of members are defined. According to the inheritance principle, a child (derived) class will inherit the members of its parent (base) class and, in turn, its grandchild class, great grandchild class, etc.

In Figure 3.7, the display() function in each node will print each data member in the class. Since each class has different data members, we have to write a different display function in each class. It is thus defined as a virtual function. Of course, we could use different names in different classes. However, we will shortly see that it is a much better way to redefine the display function than to use different names.

C++ also supports **multiple inheritances**, that is, a class can inherit members from more than one class. The need for multiple inheritances arises when a class has an _is-a_ relation with multiple classes. For example, the Consultant class inherits the Employees and ConsultingCo classes, as shown in Figure 3.7. Syntactically, the use of multiple inheritances is simple; we simply list the classes from which the derived class wants to inherit. For example, using the multiple inheritances, we defined the Consultant class as follows:

```
class Consultant: public Employee, public ConsultingCo // inherit two classes
... // new members here
}
```

#### Figure 3.7. Organizing classes in a hierarchy.

However, the semantics of multiple inheritances are complex and error prone. Inheritance must be used with caution. In this example, the Consultant class inherits from two classes that are not in the same inheritance hierarchy. If a class inherits two classes in the same hierarchy, we must use a virtual base class to avoid the duplication of members in the derived class. For example, assume we have a TA (teaching assistant) class that inherits from Employee and Student classes. We must define the Personnel class as a virtual base class. Then, when we derive the Employee and Student classes, the members in Personnel (i.e., name, id, etc.) will not be doubly copied into the TA class through Employee and Student, as shown in the following piece of code:

```
class Personnel {
  // members
};
class Employee : virtual public Personnel {
  // members
};
class Student : virtual public Personnel {
  // members
};
class TA : public Employee, public Student {
  // Member list
};
void main() {
  ...
}
```

Please note that we defined two classes, Contact and PersonnelNode, which do not have the inheritance or is-a relation with other classes. Containment relation is used to relate them to a class in the hierarchy. Class Contact is contained in the class Personnel, and class PersonnelNode contains a Personnel class.

We could put a particular member in different classes. The principle is to put a member in a class where all its derived classes share the member. For example, features like name, id, and birthday that everyone shares should be in the Personnel class that is the root of the hierarchy.

A C++ implementation of a part of the hierarchy in Figure 3.7 is given below. The program includes the classes Contact, Personnel, Employee, Faculty, ConsultingCo, Consultant, PersonnelNode, and a list of global functions. In the global functions, the menu function allows users to select desired operations (e.g., insertion of a new node and printing the node information). Different insertion functions are used to create a new object of different classes and insert it into the linked list. A single remove() function deletes an object of any class from the linked list and garbage-collects the memory allocated to the object using an explicit delete operation. The display_all() function displays the object information stored in the linked list. The display_all() function will call the polymorphic member functions defined in each class to display class-specific information. More details of the program are given as comments in the program.

The purpose of this program is to illustrate:

- **Class definition**: public, protected, and private members, and use public member functions to access private members.
- **Class inheritance and hierarchy**: Employee inherits Personnel and Faculty inherits Employee;
- **Multiple inheritance**: Consultant inherits Employee and ConsultingCo classes.
- **Class containment**: Personnel class contains Contact class, and PersonnelNode class contains Personnel class.
- **Constructor**: The constructor is defined in every class. The constructor of a derived class can call the constructor of the base class.
- **Destructor**: Destructors are defined in Personnel, Employee, and Faculty classes. The destructor of a derived class cannot call the destructor of the base class. It has to repeat the statements if it wants to perform the same operations.
- **Explicit garbage collection**: Objects created in the insertion functions have to be deleted (garbage-collected) explicitly. The program contains a remove() function. Heap objects created in the insertion functions are explicitly deleted using the delete function.
- **Polymorphism**: Polymorphic pointer: Use a pointer to Personnel class object to access objects of derived classes. Polymorphic function: display() function is defined as virtual and a different function is called when the polymorphic pointer points to a different class object.
- **Linked list**: In the PersonnelNode class, a pointer pNext to PersonnelNode (itself) is declared. The pointer forms the links of the linked list.
- **Global functions**: Member functions in each class are associated with the object of the class. Global functions are not associated with any class and can be called anywhere in the program.
- **Global variable**: head is defined as a global variable that holds the starting address of the linked list; sometimes called a head pointer.
- **Static local variable**: In the constructor of the Personnel class, a static local variable idCounter is declared to hold the current ID number that has been issued. The static qualifier


确保变量仅初始化一次，并在每次实例化新对象后递增。

```cpp
#include <iostream>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
using namespace std;

class Contact {
private:
    char cAddress[75];
    char cPhone[25];
    char cEmail[75];
public:
    void setAddress(char *cAddress) { strcpy(this->cAddress, cAddress); }
    void setPhone(char *cPhone) { strcpy(this->cPhone, cPhone); }
    void setEmail(char *cEmail) { strcpy(this->cEmail, cEmail); }
    char* getAddress() { return cAddress; }
    char* getPhone() { return cPhone; }
    char* getEmail() { return cEmail; }
    Contact(char *cAddress, char *cPhone, char *cEmail) { // constructor
        setAddress(cAddress);
        setPhone(cPhone);
        setEmail(cEmail);
    }
};

class Personnel {
private:
    char cName[50];
    int iId;
    char cBirthday[11];
protected:
    Contact *pContact;
public:
    void setName(char *cName) { strcpy(this->cName, cName); }
    void setBirthday(char *cBirthday) { strcpy(this->cBirthday, cBirthday); }
    void setId(int iId) { this->iId = iId; }
    char* getName() { return cName; }
    int getId() { return iId; }
    char* getBirthday() { return cBirthday; }
    Contact *getContact() { return pContact; }
    virtual void display() {
        cout << "PERSONNEL" << endl;
        cout << "Name:\t" << getName() << endl;
        cout << "Id:\t" << getId() << endl;
        cout << "Birthday:\t" << getBirthday() << endl;
        cout << "Address:\t" << pContact->getAddress() << endl;
        cout << "Phone:\t" << pContact->getPhone() << endl;
        cout << "Email:\t" << pContact->getEmail() << endl;
    }

    Personnel(char *cName, char *cBirthday, char *cAddress,
             char *cPhone, char *cEmail) { // constructor
        static int idCounter = 0;
        setName(cName); // set Name
        setId(idCounter); // set Id by a self-incremental counter
        idCounter++; // increment the ID generator;
        setBirthday(cBirthday); // set Birthday
        pContact = new Contact(cAddress, cPhone, cEmail);
    }

    virtual ~Personnel() { // destructor
        delete pContact; // delete the object linked to pContact
        pContact = NULL; // Make sure pContact not point to an object
    }
};

class Employee : public Personnel { // inherit from Personnel
private:
    char cDepartment[75];
    float fSalary;
    char cRank[75];
public:
    void setDepartment(char *cDepartment) { strcpy(this->cDepartment, cDepartment); }
    void setSalary(float fSalary) { this->fSalary = fSalary; }
    virtual void setRank(char *cRank) { strcpy(this->cRank, cRank); }
    char *getDepartment() { return cDepartment; }
    float getSalary() { return fSalary; }
    virtual char *getRank() { return cRank; }
    void display() {
        Personnel::display();
        cout << "EMPLOYEE" << endl;
        cout << "Department:\t" << getDepartment() << endl;
        cout << "Salary:\t\t" << getSalary() << endl;
        cout << "Rank:\t\t" << getRank() << endl;
    }

    Employee(char *cName, char *cBirthday, char *cAddress, char *cPhone,
             char *cEmail, char *cDepartment, float fSalary, char *cRank)
        : Personnel(cName, cBirthday, cAddress, cPhone, cEmail)
    {
        setDepartment(cDepartment);
        setSalary(fSalary);
        setRank(cRank);
    }
    virtual ~Employee() { // destructor
        delete pContact; // delete the object linked to pContact
        pContact = NULL; // Make sure pContact does not point to any object
    }
};

class Faculty : public Employee { // inherit from Employee
private:
    char cResearch[75];
public:
    virtual void setResearch(char *cResearch) {
        strcpy(this->cResearch, cResearch);
    }
    char* getResearch() { return cResearch; }
    virtual void display() {
        Employee::display();
        cout << "FACULTY" << endl;
        cout << "Research\t" << getResearch() << endl;
    }
    Faculty(char *cName, char *cBirthday, char *cAddress, char *cPhone,
            char *cEMail, char *cDepartment, float fSalary, char *cRank, char
            *cResearch)
        : Employee(cName, cBirthday, cAddress, cPhone, cEMail,
                   cDepartment, fSalary, cRank)
    {
        setResearch(cResearch);
    }
    virtual ~Faculty() { // destructor
        delete pContact; // delete the object linked to pContact
        pContact = NULL; // Make sure pContact does not point to any object
    }
};

class ConsultingCo { // not inherit from a class
private:
    char division[30];
    float wage;
public:
    virtual void display() {
        cout << "ConsultingCo" << endl;
        cout << "Division: " << getDivision() << endl;
        cout << "Wage: " << getWage() << endl;
    }
    char* getDivision() {
        return division;
    }
    void setDivision(char *division_) {
        strcpy(this->division, division_);
    }
    float getWage() {
        return wage;
    }
    void setWage(float wage_) {
        this->wage = wage_;
    }
    ConsultingCo(char *division_, float wage_) {
        setDivision(division_);
        setWage(wage_);
    }
};

// multiple inheritance: Consultant class inherit from two classes
class Consultant : public Employee, public ConsultingCo {
private:
    int hours;
public:
    virtual void display() {
        Employee::display();
        ConsultingCo::display();
        cout << "Consultant" << endl;
        cout << "Hours: " << getHours() << endl;
    }
    int getHours() { return hours; }
    void setHours(int hours_) { this->hours = hours_; }
    Consultant(char *cName, char *birthday, char *cAddress, char
               *cPhone, char *cEmail, char *cDepartment, float fSalary, char *
               cRank, char *division_, float wage_, int hours_)
        : Employee(cName, cBirthday, cAddress, cPhone, cEmail,
                   cDepartment, fSalary, cRank), ConsultingCo(division_, wage_) {
        setHours(hours_);
    }
    virtual ~Consultant() { // destructor
        delete pContact; // delete the object linked to pContact
        pContact = NULL; // Make sure pContact does not point to any object
    }
};

class PersonnelNode { // This is a container class
private:
    Personnel *pNode; // It contains a Personnel class
    PersonnelNode *pNext; // pointer used to form a linked list
public:
    void setNode(Personnel *pNode) { this->pNode = pNode; }
    void setNext(PersonnelNode *pNext) { this->pNext = pNext; }
    Personnel *getNode() { return pNode; }
    PersonnelNode* getNext() { return pNext; }

    PersonnelNode() { // constructor
        pNode = NULL;
        pNext = NULL;
    }
};

PersonnelNode *head = NULL; // declare a global pointer variable head

// Forward declaration of global functions outside any class
int main(); // The main function
void menu(); // display main choices
void branching(char); // branch to the chosen function
void sub_menu(); // display different insertion options
void insert(); // call sub_menu() and branch to chosen function
int insert_personnel(); // insert a personnel node
int insert_employee(); // insert an employee node
int insert_faculty(); // insert a faculty node
int insert_consultant();
void remove(); // call remove function
void display_all(); // display members in all nodes in the linked list
void display_node(Personnel*, int); // display the members in one node

int main() { // main function is the entry point of the program
    char ch;
    cout << "CLASSES INHERITANCE, HIERARCHY AND POLYMORPHISM" << endl;
    cout << "*******************************" << endl;
    do {
        menu(); // display choices
        cin >> ch; // enter a choice from the keyboard
        ch = tolower(ch); // convert to lower case
        branching(ch); // branch to the chosen function
    } while (ch != 'q'); // 'q' for quit
    return 0;
}

void menu() {
    cout << endl << endl << "MENU" << endl;
    cout << "-----" << endl;
    cout << "i: Insert a new entry." << endl;
    cout << "d: display all entries." << endl;
    cout << "r: remove an entry." << endl;
    cout << "q: Quit the program." << endl;
    cout << endl << "Please enter your choice (i, d, r, or q) --> ";
}

void branching(char c) { // branch to chosen function
    switch(c) {
    case 'i': insert();
        break;
    case 'd': display_all();
        break;
    case 'r': remove();
        break;
    case 'q': cout << endl << "@Exiting the program....." << endl;
        cin.get(); //type any key.
        break;
    default: cout << endl << "@ERROR - Invalid input." << endl;
        cout << "@Try again....." << endl;
    }
}

void sub_menu() { // display insertion options
    cout << endl << endl << "INSERTION SUB-MENU" << endl;
    cout << "---------------------" << endl;
    cout << "p: insert a personnel entry." << endl;
    cout << "e: insert an employee entry." << endl;
    cout << "f: insert a faculty entry." << endl;
    cout << "c: insert a consultant entry." << endl;
    cout << "q: Quit insertion and back to main menu." << endl;
    cout << endl << "Please enter your choice (p, e, f, c, or q) --> ";
}

// insert() is the umbrella insertion function that calls different
// insertion functions according to the selection in the sub-menu.
void insert() {
    char ch;
    cout << endl << "@Insertion module............";
    do {
        sub_menu();
        cin >> ch;
        ch = tolower(ch);
        switch(ch) {
        case 'p': if(insert_personnel() != 0)
            cout << "@INSERTION FAILED." << endl;
```




```cpp
else
    cout << "#INSERTED SUCCESSFULLY." << endl;
    break;
case 'e': if(insert_employee() != 0)
    cout << "#INSERTION FAILED." << endl;
else
    cout << "#INSERTED SUCCESSFULLY." << endl;
    break;
case 'f': if(insert_faculty() != 0)
    cout << "#INSERTION FAILED." << endl;
else
    cout << "#INSERTED SUCCESSFULLY." << endl;
    break;
case 'c': if(insert_consultant() != 0)
    cout << "#INSERTION FAILED." << endl;
else
    cout << "#INSERTED SUCCESSFULLY." << endl;
    break;
case 'q': cout << endl << "@Exiting the insertion..." << endl;
cin.get();
break;
default: cout << endl << "#ERROR - Invalid input." << endl;
    cout << "@Try again....." << endl;
}
while (ch != 'q'); // do-while statement
}
```

```cpp
int insert_personnel() { // insert a Personnel node
    Personnel *person = NULL;
    PersonnelNode *node = NULL;
    char name[50], birthday[11], address[75], phone[25], email[75];
    cout << endl << "@Inserting personnel node........." << endl;
    cout << "> Enter the name: ";
    cin.ignore(); // fflush(stdin)
    cin.getline(name, 50);
    cout << "< Enter the birthday, e.g., 05/24/1985: ";
    cin.getline(birthday, 11);
    cout << "< Enter the address: ";
    cin.getline(address, 75);
    cout << "< Enter the phone number: ";
    cin.getline(phone, 25);
    cout << "< Enter the email: ";
    cin.getline(email, 75);
    person = new Personnel(name, birthday, address, phone, email);
    node = new PersonnelNode();
    if((person != NULL) && (node != NULL)) {
        node->setNode(person);
        node->setNext(head);
        head = node;
        return 0;
    }
    else {
        cout << endl << "@ERROR - Could not allocate enough memory!" << endl;
        return -1;
    }
}
```

```cpp
int insert_employee() {    // insert an Employee node
    Personnel *person = NULL;
    PersonnelNode *node = NULL;
    char name[50], birthday[11], address[75], phone[25], email[75],
    department[75], rank[75];
    float salary;
    cout << endl << "@Inserting employee node..........." << endl;
    cout << "Enter the name: ";
    cin.ignore();
    cin.getline(name, 50);
    cout << "Enter the birthday, e.g., 05/24/1985: ";
    cin.getline(birthday, 11);
    cout << "Enter the address: ";
    cin.getline(address, 75);
    cout << "Enter the phone number: ";
    cin.getline(phone, 25);
    cout << "Enter the email: ";
    cin.getline(email, 75);
    cout << "Enter the department: ";
    cin.getline(department, 75);
    cout << "Enter the salary. It must be a float number: ";
    cin >> salary;
    cout << "Enter the rank: ";
    cin.ignore();
    cin.getline(rank, 75);
    person = new Employee(name, birthday, address, phone, email, department,
    salary, rank);
    node = new PersonnelNode();
    if((person != NULL) && (node != NULL)) {
        node->setNode(person);
        node->setNext(head);
        head = node;
        return 0;
    }
    else {
        cout << endl << "@ERROR - Could not allocate enough memory!" << endl;
        return -1;
    }
}
```

```cpp
int insert_faculty() { // insert a Faculty node
    Personnel *person = NULL;
    PersonnelNode *node = NULL;
    char name[50], birthday[11], address[75], phone[25], email[75],
    department[75], rank[75], research[75];
    float salary;
    cout << endl << "@Inserting faculty node........." << endl;
    cout << "Enter the name: ";
    cin.ignore();
    cin.getline(name, 50);
    cout << "Enter the birthday, e.g., 05/24/1985: ";
    cin.getline(birthday, 11);
    cout << "Enter the address: ";
    cin.getline(address, 75);
    cout << "Enter the phone number: ";
    cin.getline(phone, 25);
    cout << "Enter the email: ";
    cin.getline(email, 75);
    cout << "Enter the department: ";
    cin.getline(department, 75);
    cout << "Enter the salary. It must be a float number: ";
    cin >> salary;
    cout << "Enter the rank: ";
    cin.ignore(); cin.getline(rank, 75);
    cout << "Enter the research: ";
    cin.getline(research, 75);
    person = new Faculty(name, birthday, address, phone, email, department,
    salary, rank, research);
    node = new PersonnelNode();
    if((person != NULL) && (node != NULL)) {
        node->setNode(person);
        node->setNext(head);
        head = node;
        return 0;
    }
    else {
        cout << endl << "@ERROR - Could not allocate enough memory!" << endl;
        return -1;
    }
}
```

```cpp
int insert_consultant() {       // insert a Faculty node
    Personnel *person = NULL;
    PersonnelNode *node = NULL;
    char name[50], birthday[11], address[75], phone[25], email[75],
        department[75], rank[75], division[30];
    float salary, wage;
    int hours;
    cout << endl << "@Inserting consultant node..........." << endl;
    cout << "Enter the name: ";
    cin.ignore();
    cin.getline(name, 50);
    cout << "Enter the birthday, e.g., 05/24/1985: ";
    cin.getline(birthday, 11);
    cout << "Enter the address: ";
    cin.getline(address, 75);
    cout << "Enter the phone number: ";
    cin.getline(phone, 25);
    cout << "Enter the email: ";
    cin.getline(email, 75);
    cout << "Enter the department: ";
    cin.getline(department, 75);
    cout << "Enter the salary. It must be a float number: ";
    cin >> salary;
    cout << "Enter the rank: ";
    cin.ignore();
    cin.getline(rank, 75);
    cout << "Enter the division: ";
    cin.getline(division, 30);
    cout << "Enter the wage. It must be a float number: ";
    cin >> wage;
    cout << "Enter the hours. It must be an integer: ";
    cin >> hours;
    person = new Consultant(name, birthday, address, phone, email,
        department, salary, rank, division, wage, hours);
    node = new PersonnelNode();
    if((person != NULL) && (node != NULL)) {
        node->setNode(person);
        node->setNext(head);
        head = node;
        return 0;
    }
    else {
        cout << endl << "ERROR - Could not allocate enough memory!" << endl;
        return -1;
    }
}
```

```cpp
/* void remove() function removes a node in the linked list. In the remove
function, an id number will be entered as the key. The node whose id field
stored an id number that is equal to the entered id number will be removed.
*/
void remove() {
    int id;
    PersonnelNode *temp, *prev;
    Personnel *person;
    int index = 1;
    cout << "Remove module....................\n" << endl;
    cout << "Please enter the ID number of the person to be deleted: " << endl;
    cin >> id;
    temp = head;
    while (temp != NULL) {
        person = temp->getNode();
        if (id == person->getID()) {
            prev = temp;
            temp = temp->getNext();
            index++;
        }
        else {
            cout << "Person to delete is found at index" << index << endl;
            display_node(person, index);
            if (temp == head)
                prev->setNext(temp->getNext());
            else
                head = head->getNext();
            delete person; // explicit garbage-collection
            person = NULL; // Make it not to point to any object
            delete temp; // explicit garbage-collection
            temp = NULL; // Make it not to point to any object
            return;
        }
    }
    cout << "The person with ID = " << id << " does not exist." << endl;
}
```

```cpp
void display_all() { // Display contents of all nodes in the linked list
    PersonnelNode *node;
    int node_count = 0;
    cout << endl << "@Display module......";
    node = head;
    while(node != NULL) {
        display(node->getNode(), ++node_count);
        node = node->getNext();
    }
    cout << endl << "@No more records." << endl;
}

void display_node(Personnel *node, int index) { // Display contents of node
    cout << endl << "Record " << index << "." << endl;
    node->display(); // Polymorphic call. Depending on the object pointed to by node, a different display() will be invoked.
}
```

### 3.4.4 继承和多态

多态是指将相同的操作应用于不同对象并接收不同形式响应的能力。在 C++ 中，多态应用于通过继承相关联的不同类。只要定义了至少一个虚拟成员，就允许一个声明为指向类 A 对象的指针指向类 B 的对象，前提是 B 是 A 的派生类。因此，基类指针具有多态性。多态的主要目的是访问虚拟成员。类的成员函数可以定义为虚函数，并在派生类中重新定义。然后，对不同类中相同虚函数的调用将导致调用不同的函数。因此，这些调用具有多态性。

多态在第 3.4.3 节的长示例中已得到说明，其中不同类中的 display() 函数都是虚函数。

现在我们来看看多态如何简化设计。在程序中，我们定义链表节点包含两个指针变量。

```cpp
class PersonnelNode {
    Personnel *pNode;
    PersonnelNode *pNext;
};
```

第一个指针变量指向 Personnel 类的对象，该对象是链表的数据部分。第二个指针变量指向 PersonnelNode 的对象，该对象是链表的链接部分。由于 pNode 被声明为指向根类对象的指针，它可以用于指向所有派生类的对象：Personnel、Employee、Faculty、Staff、Consultant 等。换句话说，我们可以在同一个链表中链接不同的对象，如图 3.8 所示。





![](img/2d62ff58ee858b9744f03ead2bbceaf2_205_0.png)

图 3.8. 不同对象被链接到同一列表中。

将不同节点插入链表后，我们可以使用以下代码，通过指向 Personnel 对象的指针 pI 来打印 Personnel 对象（根节点）中定义的成员：

```
PersonnelNode *pn;
for (pn = head; pn != NULL; pn = pn->next) { // traverse the linked list
    Personnel *pl = pn->pNode; // pl is a Personnel class pointer
    cout << "name = " << pl->pName << endl;
    cout << "id = " << pl->pId << endl;
    cout << "birthday = " << pl->pBirthday << endl;
    cout << "Contact->address = " << pl->pContact->pAddress << endl;
    cout << "Contact->phone = " << pl->pContact->pPhone << endl;
    cout << "Contact->email = " << pl->pContact->pEMail << endl;
}
```

现在的问题是，我们能否添加以下语句来打印 Student 类中定义的成员？

```
cout << "GPA = " << pl->GPA << endl;
cout << "department = " << pl->department << endl;
```

答案是否定的，因为 C++ 中的类型检查机制将阻止我们使用 Personnel 指针 pl 访问基类 Personnel 中不存在的成员（参见下一小节）。为了打印链表中不同类型节点的完整信息，我们在层次结构中的每个类中定义了一个虚函数 display()。当 pl 指向某个特定对象时，将调用该对象类中专门定义的 display() 函数，如下面的代码片段所示：

```
PersonnelNode *pn;
for (pn = head; pn != 0; pn = pn->pNext) {
    Personnel *pl = pn->pNode; // pl can point to any object
    pl->display(); // the function defined in current class is invoked
}
```

由于 Personnel 类也具有 display() 函数，编译器不会报错。但是，由于 display() 在派生类中被重新定义，多态性将导致调用重新定义的 display() 函数，从而允许打印节点特定的信息。例如，Student 类中的 display() 函数可以定义如下，其中可以打印类特定的成员 GPA 和 major。

```
Student::display() {
    cout << "name = " << name << endl;
    cout << "id = " << id << endl;
    cout << "birthday = " << birthday << endl;
    cout << "Contact->address = " << Contact->address << endl;
    cout << "Contact->phone = " << Contact->phone << endl;
    cout << "Contact->email = " << Contact->email << endl;
    cout << "GPA = " << GPA << endl;
}
```

### 3.4.5 多态与类型检查

如前一小节所示，虽然多态性允许我们将指针从基类对象移动到派生类对象，但它只允许我们访问从基类继承的成员。它不允许我们访问在派生类中定义的新成员。请观察以下进一步示例：

```
Personnel *p = new Personnel(); // link a Personnel object to p.
Employee *e = new Employee(); // link an Employee object to e.
Faculty *f = new Faculty(); // link a Faculty object to f.
```

然后，根据多态性，我们可以使用指针 p 访问派生类的对象：

```
p = e; // p is now pointing to the object pointed by e.
p->id = 123; // Now we use p to access members in Employee object.
p = f; // p is now pointing to the object pointed by f.
p->id = 124; // Now we use p to access members in Faculty object.
```

但是，我们不能访问基类中不存在的成员。例如，如果我们在程序中编写以下语句：

```
p = e;
strcpy(p->department, "computer science");
```

将会出现编译错误。原因是：C++ 中的类本质上是用户定义的类型。编译器强制执行静态类型检查。在将 Personnel 类指针移动到 Employee 类的对象并访问 p->id 后，编译器会认为我们仍在访问 Personnel 类的成员，因此不会报错。但是，如果我们尝试访问 p->department，编译器将无法在 Personnel 类中找到成员 department，因此编译器将报告编译错误。

### 3.4.6 多态与后期绑定

当成员函数被声明为虚函数时，将使用后期绑定；也就是说，函数名将绑定到存储函数代码的实际内存位置，绑定发生在程序执行期间，而非编译期间。在执行阶段将名称绑定到其内存位置称为后期绑定或动态绑定。如果应用了后期绑定，函数可以被重新定义。另一方面，在编译阶段将名称绑定到其内存位置称为早期绑定或静态绑定。如果应用了早期绑定，成员不能被重新定义。在 C++ 中，只有成员函数可以动态绑定。数据成员只能静态绑定。早期绑定被视为命令式编程范式的特征，而后期绑定被视为面向对象编程范式的特征。在 Java 中，后期绑定默认应用于类的所有成员函数。如果您特别希望对成员函数应用早期绑定，必须使用关键字“final”来强制执行早期绑定。只有应用了后期绑定，多态函数调用才有可能。

为什么需要早期绑定？例如，如果您在类中编写一个密码验证成员函数，并且不希望任何人在派生类中重新定义/覆盖该函数，可以应用早期绑定以防止覆盖。早期绑定的另一个优势是其效率。执行期间的后期绑定效率低于早期绑定。出于效率考虑，C++ 默认对类的所有成员应用早期绑定。如果您特别希望对成员函数应用后期绑定，必须使用关键字“virtual”来强制执行后期绑定。

### 3.4.7 C++ 中的类型转换

在 C 中，我们可以简单地将目标类型放在变量前面，以在语法 (type) variable 或 type (variable) 中将变量类型更改为目标类型。例如：

```
int x = 7;
double f = (double) x + 5;
```

尽管 C 风格的转换可以在 C++ 中使用，但 C++ 有一套自己的转换函数。最常用于实现上述转换的是：

```
int x = 7;
double f = static_cast<double>(x);
```

C++ 中可用于转换变量或对象的选项包括：

- const_cast：它将变量或对象转换为常量。如果您希望在编程执行的某个点之前允许变量或对象可修改，但在该点将其视为常量，则此转换很有用。

- static_cast：它删除类型限制，以允许对象作为不同的对象使用，只要源类型和目标类型的结构等效。static_cast 是转换的常见用途，在大多数情况下都有效。static_cast 由编译器进行类型检查且是安全的。只有在 static_cast 不起作用时，才应考虑其他选项。

- dynamic_cast：它通常用于在继承层次结构中的类之间转换指针。有两个常见的应用。(1) 多态性允许使用基类指针指向其派生类的对象。为了使用派生类的指针指向其基类的对象，可以使用 dynamic_cast。(2) 它可以用于将基类指针转换为派生类，以完全访问派生类中的所有成员。此外，它还可以用于转换继承层次结构中的指针，不仅可以上下转换，还可以横向转换。但这不是常见用法。dynamic_cast 不由编译器进行类型检查，程序员负责程序的动态行为。图 3.9 显示了应用 dynamic_cast 的示例。

- reinterpret_cast：这是 dynamic_cast 的一个更强大但更危险的版本。它可以应用于转换不仅指针，而且对象。它可以通过截断转换具有不同类型和不同大小的不相关对象。它可以在内存使用方面将较大的对象转换为较小的对象。如果执行了截断，则对象无法转换回原始类型。除非静态转换和动态转换都不起作用，否则请避免使用此转换。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_208_0.png)

图 3.9. 沿继承层次结构的常见 dynamic_cast。

以下代码片段显示了在由三个类 A、B 和 C 组成的继承层次结构中上下移动指针，其中 A 是基类，B 从 A 派生，C 从 B 派生。我们为每个类声明一个指针：ap、bp 和 cp。我们使用 ap 指针访问类 B 和 C 的对象。多态性允许 A 的指针在不使用转换的情况下访问类 B 和 C 的对象。然后我们使用 cp 指针访问 B 和 C 的对象。在这种情况下，需要转换。我们在访问对象之前使用 static_cast 将 A 和 B 的对象转换为类型 C。

```
#include <iostream>
using namespace std;
class A {
public: virtual void display() { // virtual method to be redefined
    char s0 = 'A';
    cout << s0 << " in class A display\n";
};
class B : public A {
    char s1 = 'B';
public: void display() {
        cout << s1 << " in class B display\n";
};
class C : public B {
    char s2 = 'C';
public: void display() {
        cout << s2 << " in class C display\n";
};
int main() {
A *ap, objA;
B* bp = new B();
```



C *cp = new C();
// Move pointer downwards
cout << "Use ap to print \n";
ap = bp;
ap->display(); // Use ap to call the display method in B
ap = cp;
ap->display(); // Use ap to call the display method in C
// Move pointer upwards
// cp = bp; // Without casting, this line will cause an error
cout << "\nUse cp to print \n";
cp = static_cast<C*>(objA); // use static_cast
cp->display(); // Use cp to call the display method in A
cp = static_cast<C*>(bp); // use static_cast
cp->display(); // Use cp to call display method in B
}

代码的输出如下：

![](img/2d62ff58ee858b9744f03ead2bbceaf2_209_0.png)

## 3.5 函数和运算符重载

重载是一项有用的特性，允许程序员为不同类型的数据定义和应用相同的函数名或运算符名。C++ 同时支持函数重载和运算符重载。

### 3.5.1 函数重载

函数重载：这是所有面向对象编程语言的一个特性。它允许程序员定义多个同名函数。然而，这些重载函数必须至少有一个参数类型不同，以便编译器在进行函数调用时能够区分应绑定哪个函数。编译器将它们视为不同的函数。

在本章开头，我们讨论了构造函数重载。重载可以应用于 C++ 中的任何函数。在 Queue 示例中，我们有以下函数：

```
void enqueue(int v) { // add an element at the end of the queue
    if (rear < queue_size)
        buffer[rear++] = v;
    else
        if (compact())
            buffer[rear++] = v;
}
```

我们可以定义一个重载函数：

```
void enqueue(double v) {
    if (rear < queue_size)
        buffer[rear++] = v;
    else
        if (compact())
            buffer[rear++] = v;
}
```

这两个函数具有完全相同的功能，但它们处理不同类型的值。重载广泛用于为不同类型的数据定义相同的函数。

重载函数要求具有不同的参数列表。遗憾的是，不同的返回类型不能用于重载。例如，在 Queue 示例中，我们定义了以下函数：

```
int dequeue(void) { // return and remove the 1st element from the queue
    if (front < rear)
        return buffer[front++];
    else { cout << "Error: Queue empty" << endl; return -1; }
}
```

我们不能定义以下重载函数：

```
double dequeue(void) {
    if (front < rear)
        return buffer[front++];
    else { cout << "Error: Queue empty" << endl; return -1; }
}
```

编译器会抛出错误，因为该函数与 int dequeue(void) 函数具有相同的参数。Java 和 C++ 对重载有相同的定义。

定义重载函数有什么好处？用户调用重载函数更加方便。如果没有函数重载特性，我们将不得不编写两个不同的函数，例如 enqueueInt(int v) 和 enqueueDouble(double v)，并且调用者必须使用带有参数类型的正确函数名。有了重载特性，用户可以使用不同的参数类型调用同一个函数。

重载允许我们拥有多个构造函数。请记住，构造函数必须与类同名。如果没有重载，我们只能有一个构造函数。析构函数不能重载，因为析构函数不能有任何参数或返回值。编译器无法区分两个析构函数。

### 3.5.2 运算符重载

在 C++ 中，运算符是一个内置函数，通常使用符号名和数学样式定义。例如，+、-、*、/、<、++、>> 和 <<。这些运算符为原始数据类型预定义。例如，+、-、* 和 / 为数值类型（如 int 和 double）定义。我们可以将这些运算符重载到用户定义的对象类型，这非常方便。例如：

- 定义字符串赋值运算符，以允许 string1 = string2;，而不是使用 strcpy(string1, string2);
- 定义字符串比较运算符，以允许 string1 >= string2，而不是使用 strcmp(string1, string2);
- 在对象 rectangleArea(length, width) 上定义 + 运算符，以允许两个对象相加：rectangleArea(3, 5) + rectangleArea(2, 6)，并定义比较运算符 < 以允许比较：rectangleArea(3, 5) < rectangleArea(2, 6);
- 定义 + 运算符，以使用天数数量为 Date(year, month, day) 增加一天，并比较两个日期对象：Date(2016, 10, 23) < Date(2016, 8, 31);

根据语言的正交性，如果一个运算符可以重载，那么所有运算符都应该可以重载。大多数 C 和 C++ 运算符可以重载。然而，由于其性质，有些运算符不能重载。表 3.3 列出了其中一些运算符。

| 运算符 | 描述 | 示例 |
|---|---|---|
| :: | 作用域解析运算符（仅限 C++） | Queue::enqueue(int v); |
| . | 通过值语义的对象成员选择器 | Contact.name |
| .* | 由指向成员的名称选择的对象 Contact 的成员 | Contact.*name |
| ?: | 三元条件运算 | ((a==0) ? -a : a) |
| sizeof | 对象的大小 | sizeof(Contact) |
| static_cast | 简单变量的静态转换 | static_cast <double>(i); |
| dynamic_cast | 具有继承关系的指针的静态转换 | dynamic_cast<Contact*>(p) |
| reinterpret_cast | 用于在不同对象之间转换 | reinterpret_cast<type>(a) |

表 3.3. 不能重载的运算符。

在本节中，我们将在两个示例中为对象类型定义一些重载运算符。在第一个示例中，我们在用户定义的圆柱体对象上定义三个运算符：+、- 和 <。在第二个示例中，我们在用户定义的 Days 对象上定义前置 ++d 运算符和后置 d++ 运算符。

在第一个示例中，我们定义加法运算符重载如下：

```
Cylinder operator+(const Cylinder &c)
```

第一部分是运算符的返回类型。它返回一个 Cylinder 对象。第二部分 operator+ 定义运算符名为 +。该运算符定义为类成员，它将类成员与参数相加。因此，参数列表中只定义了一个参数。我们使用 &c 来指定按引用传递的参数传递机制。- 运算符以相同的方式定义。我们定义关系运算符 > 如下：

```
bool operator>(const Cylinder &c)
```

要定义关系运算符，例如大于、大于或等于，我们将返回类型指定为 bool。

```
#define _USE_MATH_DEFINES
#include <iostream>
#include <cmath>
using namespace std;
class Cylinder {
private:
    double radius;       // radius of cylinder
    double height;       // height of cylinder
public:
    double getVolume(void) {
        return M_PI * radius * radius * height; // M_PI defined in <cmath>
    }
    void setRadius(double r) {
        radius = r;
    }
    void setHeight(int h) {
        height = h;
    }
    // Overload + operator to add two Cylinder objects.
    Cylinder operator+(const Cylinder &c) {
        Cylinder cylinder;
        cylinder.radius = this->radius + c.radius;
        cylinder.height = this->height + c.height;
        return cylinder;
    }
    // Overload - operator to subtract two Cylinder objects.
    Cylinder operator-(const Cylinder &c) {
        Cylinder cylinder;
        cylinder.radius = this->radius - c.radius;
        cylinder.height = this->height - c.height;
        return cylinder;
    }
    // Overload - operator > (greater than of two Cylinder objects.
    bool operator>(const Cylinder &c) {
        Cylinder cylinder; double vol0, vol1;
        vol0 = this->getVolume();
        vol1 = cylinder.getVolume();
        if (vol0 > vol1) return true;
        else return false;
    }
};
int main() {
    Cylinder cylinder1, cylinder2, cylinder3;
    double volume = 0.0;
    // cylinder1 and cylinder2 initialization
    cylinder1.setRadius(5.0); cylinder1.setHeight(5.0);
    cylinder2.setRadius(4.0); cylinder2.setHeight(10.0);
    // get and print volumes of cylinder1 and cylinder2
    volume = cylinder1.getVolume();
```



```
cout << "Volume of cylinder1 : " << volume << endl;
volume = cylinder2.getVolume();
cout << "Volume of cylinder2 : " << volume << endl;
// Add two objects using overloaded operator +, and get and print volume
cylinder3 = cylinder1 + cylinder2;
volume = cylinder3.getVolume();
cout << "Volume of cylinder3 : " << volume << endl;
// Subtract two object as follows:
cylinder3 = cylinder1 - cylinder2;
// get and print volume of cylinder 3
volume = cylinder3.getVolume();
cout << "Volume of cylinder3 : " << volume << endl;
if (cylinder1 > cylinder2) // using overloaded operator >
    cout << "cylinder1 volume is greater than cylinder2 volume"<< endl;
else
    cout<<"cylinder1 volume isn't greater than cylinder2 volume"<< endl;
return 0;
}
```

在主程序中，我们在以下语句中使用重载运算符：

```
cylinder3 = cylinder1 + cylinder2;
cylinder3 = cylinder1 - cylinder2;
if (cylinder1 > cylinder2)
```

程序的输出如下：

```
Volume of cylinder1 : 392.699
Volume of cylinder2 : 502.655
Volume of cylinder3 : 3817.04
Volume of cylinder3 : -15.708
cylinder1 volume is greater than cylinder2 volume
```

在第二个示例中，我们定义了一个 Days 类；它包含一个枚举类型变量，可取以下值：Sun、Mon、Tue、Wed、Thu、Fri 和 Sat。我们想要定义一个递增运算 ++，它可以将 Mon 改为 Tue，Tue 改为 Wed，Sat 改为 Sun。

在此示例中，我们分别使用以下两行代码进行前置 ++ 运算符重载和后置 ++ 运算符重载：

```
Days operator++();
Days operator++(int)
```

第一个定义没有参数，表示 ++ 将放置在对象之前；第二个定义有一个 int 类型参数，表示 ++ 将放置在对象之后。

```
#include <iostream>
using namespace std;
typedef enum { Sun = 0, Mon, Tue, Wed, Thu, Fri, Sat } DayType;
class Days {
private:
    DayType day;
public:
    Days() { day = Sun; } // constructor without parameter
    Days(DayType d) { day = d; } // constructor with a parameter
    DayType getDay(void) { return day; }
    void setDay(DayType d) { if (d >= Sun && d <= Sat) this->day = d; }
    void display() {
        switch (day) {
        case Sun: cout << "Sun" << endl; break;
        case Mon: cout << "Mon" << endl; break;
        case Tue: cout << "Tue" << endl; break;
        case Wed: cout << "Wed" << endl; break;
        case Thu: cout << "Thu" << endl; break;
        case Fri: cout << "Fri" << endl; break;
        case Sat: cout << "Sat" << endl; break;
        default: cout << "Incorrect day" << endl;
        }
    }

// Overload prefix ++ operator to add one to Days object: ++days.
Days operator++() {
    Days days(day); // Save the original value
    switch (this->day) {
    case Sun: this->day = Mon; break;
    case Mon: this->day = Tue; break;
    case Tue: this->day = Wed; break;
    case Wed: this->day = Thu; break;
    case Thu: this->day = Fri; break;
    case Fri: this->day = Sat; break;
    case Sat: this->day = Sun; break;
    default: cout << "Incorrect day" << endl;
    }
    days.day = this->day; // What happens if remove this line of code?
    cout << "For debugging: the value that prefix ++ returns is: "
    << days.day << endl;
    return days; // return the value that has been increased
}

// Overload postfix ++ operator to add one to Days object: days++.
Days operator++(int) { // This parameter indicates ++ follows a parameter
    Days days(day); // Save the original value
    switch (this->day) {
    case Sun: this->day = Mon; break;
    case Mon: this->day = Tue; break;
    case Tue: this->day = Wed; break;
    case Wed: this->day = Thu; break;
    case Thu: this->day = Fri; break;
    case Fri: this->day = Sat; break;
    case Sat: this->day = Sun; break;
    default: cout << "Incorrect day" << endl;
    } // The value in the this object has been changed.
    cout << "For debugging: the value that postfix ++ returns is: "
    << days.day << endl;
    return days; // return the value before the changes.
};

int main() {
    Days day1(Mon), day2, day3;
    day2.setDay(Sat);
    day3.setDay(Sun);
    cout << "The days before ++ operations" << endl;
    day1.display();
    day2.display();
    day3.display();
    ++day1; ++day2; ++day3;
    cout << "The days after prefix ++ operations" << endl;
    day1.display();
    day2.display();
    day3.display();
    day1++; day2++; day3++;
    cout << "The days after postfix ++ operations" << endl;
    day1.display();
    day2.display();
    day3.display();
    return 0;
}
```

请注意前置递增和后置递增定义中的区别。区别在于前置递增返回修改后的对象，而后置递增返回更改前的对象。在两种操作中，对象都会被更改。

在主程序中，我们分别在以下语句中使用重载运算符，即前置递增和后置递增：

```
++day1; ++day2; ++day3;
day1++; day2++; day3++;
```

程序的输出如下。请注意，递增后 Sun 变为 Mon，这正是我们想要的。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_216_0.png)

在两个 ++ 运算符定义的 return 语句之前，还会打印调试信息。此调试信息显示，前置递增运算符定义中的返回值与调用 display() 函数后打印的值相同，因为值是预递增的。然而，后置递增运算符定义中的返回值与调用 display() 函数后打印的值不同，因为在运算符定义中返回值尚未递增。输出还显示，如果直接打印枚举值，则会以整数形式打印。要打印单词值，我们需要使用 switch 语句将整数映射到其单词值。

附录 B 中的表 B.4 列出了 C/C++ 运算符的完整列表、优先级、描述和结合性。表格描述部分还标明了无法重载的运算符。

## 3.6 C++ 中的文件操作

在第 2 章中，我们讨论了 C 语言中标准输入/输出、文件和文件操作的基本概念。请复习第 2.5 节中关于基本概念的讨论，这些概念也适用于 C++ 文件操作。在本节中，我们讨论 C++ 特有的文件操作。

### 3.6.1 C++ 中的文件对象和操作

C++ 提供了一组不同的流类来执行输入/输出和文件操作。

- ofstream: 用于写入文件的流类。
- ifstream: 用于从文件读取的流类。
- fstream: 用于同时从文件读取和写入文件的流类。

这些类派生自库类 istream 和 ostream。如同标准输入和输出，我们已使用过它们的对象 cin 和 cout：cin 是 istream 类的对象，cout 是 ostream 类的对象。这些类包含成员函数 open、is_open 和 close。在本节中，我们将使用这些类进行一般文件读写操作。与标准输入和输出的唯一区别在于，我们不再使用默认文件名 stdin 和 stdout，而是为读取或写入指定不同的文件名。与 C 语言文件操作一样，您也可以为不同类型的读写指定选项。表 3.4 显示了可用的操作。

| ios::in | 用于输入操作打开文件。如果使用 ifstream 类，则不需要此选项。 |
| :--- | :--- |
| ios::out | 用于输出操作打开文件。如果使用 ofstream 类，则不需要此选项。 |
| ios::binary | 以二进制模式打开。 |
| ios::ate | 将光标位置设置在文件末尾以进行读取或写入。 |
| ios::app | 写入操作在文件末尾执行，将内容追加到文件当前内容中。 |
| ios::trunc | 如果文件已打开用于输出操作且文件已存在，则其先前的内容将被删除并替换为新内容。 |

表 3.4. C++ 文件操作选项

以下程序展示了一个 C++ 链表程序的一部分，该程序在退出前将链表保存到文件中，从文件加载数据，并在启动时创建链表。

```
#include <iostream>
#include <fstream> // include ifstream and ofstream classes
#include <string>
using namespace std;
class Contact {
public:
    string name;
    int phone;
    Contact *next;
};
Contact *head = NULL;
int save_file(string myFileName); // myFileName is "SavedList"
void load_file(string myFileName); // myFileName is "SavedList"

void load_file(string myFileName) { // myFileName is "contactFile"
    int count = 0;
    Contact * temp = head; // head is global
    ifstream myFileVar; // declare a variable of File type
    myFileVar.open (myFileName); // open the same file name
    if(myFileVar.is_open()) {
        myFileVar >> count; // read count from file
        for (int i = 0; i < count; i++) {
            Contact* temp= new Contact();
            myFileVar >> temp->name;
            myFileVar >> temp->phone;
            temp->next = head;
            head = temp;
        }
        myFileVar.close();
    }
}
```



}
// Note, save_file does not delete the linked list when saving into file
int save_file(string myFileName) { // myFileName is "contactFile"
int count = 0;
Contact *temp = head; // head is global
ofstream myFileVar; // declare a variable of File type
while (temp != NULL) // count number of Contact nodes in linked list {
temp = temp->next; count++;
}
myFileVar.open(myFileName);
if(myFileVar.is_open()) {
myFileVar << count; // save count into file
while (temp != NULL) {
myFileVar << temp->name << endl;
myFileVar << temp->phone << endl;
temp = temp->next;
}
myFileVar.close();
}
return 0;
}

void main() {
string myFile = "SavedList";
load_file(myFile);
// Perform other functions
save_file(myFile);
deleteList(head); // delete all notes in a loop
}

Figure 3.10 说明了链表数据如何保存到文件中。我们不需要保存 next 成员。它将在 load_file 函数中创建。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_218_0.png)

#### 图 3.10. 不同对象被链接到同一个列表中。

与 C 语言的文件 I/O 和文件操作类似，C++ 中也有不同的读写文件方式。以下程序示例展示了一个更复杂的示例，将包含名、姓、电话和电子邮件的数据结构写入 .csv（逗号分隔值）文件，这是 Excel 的一种数据格式。为了说明可用的不同方式，我们将使用不同的方式读写 .csv 文件。表 3.5 显示了使用程序中的 writingFile 函数输入的 .csv 文件。在程序中，phone 被视为整数并作为整数处理。

| 名 | 姓 | 电话 | 电子邮件 |
|---|---|---|---|
| David | Smith | 3456789 | david@gmail.com |
| Mary | Miller | 7654321 | mary@yahoo.com |
| Jane | Jones | 9650000 | jane@live.com |
| John | Lee | 1234567 | john@asu.edu |

#### 表 3.5. 程序生成的 .csv 文件示例。

```
#include <iostream>
#include <string>
#include <fstream> // for file reading and writing functions.
using namespace std;
void readingFile(); // Forward Declarations
void writingFile(); // Forward Declarations
ofstream wFile;
int main() {
 char choice;
 do {
 cout << "\nSelect a function" << endl;
 cout << "(w) For writing file" << endl;
 cout << "(r) For reading file that exist" << endl;
 cout << "(q) For quitting" << endl;
 choice = getc(stdin);
 cout << endl;
 if (choice == 'r')
 readingFile();
 else if (choice == 'w')
 writingFile();
 else {
 cout << "Invalid input\n" << endl;
 cin.ignore();
 }
 } while (choice != 'q');
 return 0;
}
void writingFile() { // This function writes into a file
 // Declare object to read file of Comma Separated Value csv file
 wFile.open("person.csv", ios::out|ios::app);
// Open for writing and appending
// These strings are declared to store the input data.
string firstName, lastName, phone, email;
int iPhone;
cout << "Please enter first name, last name, phone, and email" << endl;
cin >> firstName;
cin >> lastName;
cin >> phone;
cin >> email;
wFile << firstName << ', ' << lastName; // write in the file
if ((phone[0] > 47) && (phone[0] < 58)) {
// check if the first char is a digit between 0 and 9
iPhone = stoi(phone); // convert string to integer
wFile << ", " << iPhone;
}
else
wFile << ", " << phone;
wFile << ", " << email << endl;
wFile.close(); // Always close a file when done.
cin.ignore(); // Remove delimiter at the end
};

void readingFile() { // This function uses getline to read from the file
// Declare object to read file.
ifstream rFile("person.csv"); // Comma Separated Value file
// These strings are declared to store the parsed data.
string firstName, lastName, phone, email;
int iPhone;
if (rFile.is_open()) { // Open the file
// Keep reading until the end of the file.
while (getline(rFile, firstName, ',')) {
getline(rFile, lastName, ',');
getline(rFile, phone, ',');
getline(rFile, email, '\n');
cout << firstName << '\t' << lastName;
if ((phone[0] > 47) && (phone[0] < 58)) {
// If not header, convert string to integer
iPhone = stoi(phone);
cout << "\t" << iPhone;
}
else cout << "\t" << phone;
cout << "\t" << email << endl;
}
rFile.close(); // Always close a file when done.
}
else cout << "Unable to open file" << endl;
cin.ignore(); // Remove delimiter at the end
};
```

### 3.6.2 C++ 中的忽略操作

在第 2 章中，当我们从 scanf 切换到 getc 时，使用了 fflush(stdin) 来删除分隔符（空格、换行符等）。与 fflush 等效的 C++ 函数是 cin.ignore。

cin.ignore() 函数与 C 风格的 fflush(stdin) 函数类似但更强大，该函数会刷新输入缓冲区，以删除标准输入文件 stdin 缓冲区中 scanf 操作后剩余的分隔符。在 C++ 中，如果从格式化输入函数 cin >> 切换到非格式化输入函数（如 cin.get 或 cin.getline 等），则必须使用 cin.ignore()。类似于 scanf，cin >> 只会读取到空格或换行符为止，并将空格或换行符留在缓冲区中。cin.ignore() 函数将删除空格或换行符。cin.ignore() 函数比仅从输入缓冲区删除一个字符更强大。有三个重载函数。(1) cin.ignore()：从输入缓冲区丢弃一个字符；(2) cin.ignore(int n)：从输入缓冲区丢弃 n 个字符；(3) cin.ignore(int n, char term)：丢弃 n 个字符，或在遇到参数 term 中的字符时停止。例如，

```
#include <iostream>
using namespace std;
void main(void) {
    char strvar[12];
    cin >> strvar;        // Enter: Hi
    cout << "Please enter the string: Hello world" << endl;
    // cin.ignore();    // option 1
    // cin.ignore(10);  // option 2
    // cin.ignore(10, 'w' ); // option 3
    cin.getline(strvar, 12, '\n'); // Enter: Hello world
    cout << strvar << endl;
}
```

图 3.11 说明了上述程序执行过程中输入变量 strvar 和输入缓冲区的状态。请注意，cin >> 操作完成后，换行字符 '\n' 仍留在缓冲区中，因此下一个输入字符串 "Hello world" 会被追加到该字符后面。cin.getline 函数会读取输入缓冲区，直到遇到换行字符。由于缓冲区中已经存在换行字符，cin.getline 函数不会等待用户输入换行符。结果是，无需输入，空字符串会被读入输入变量 strvar。然后打印语句 cout << 将不打印任何内容。这会产生一种错觉，即程序中的最后两条语句被跳过了。

要解决这个问题，我们可以使用 cin.ignore() 函数丢弃换行字符（程序中的选项 1）。为了说明三个 cin.ignore 函数的效果，我们逐一应用这三个选项。三次执行中语句 "cout << strvar << endl;" 的输出将分别为：

| 输出 | 注释 |
|---|---|
| Hello world | // 正确打印 |
| ld | // 丢弃了 10 个字符 |

![](img/2d62ff58ee858b9744f03ead2bbceaf2_222_0.png)

#### 图 3.11. 键盘与输入变量之间的输入缓冲区。

选项 1 删除一个字符。选项 2 删除 10 个字符。选项 3 删除 10 个字符，或在遇到字符 'w' 时停止，以先发生者为准，因此删除了 8 个字符。请注意，cin.ignore 会删除输入缓冲区中剩余的字符。如果缓冲区中没有字符，它将删除 cin.ignore 语句之后输入的字符！

cin.get 和 cin.getline 函数的工作方式与 cin >> 类似，但它们会读取包含空格的一行，其中参数 strvar 是一个字符串变量，用于保存输入的字符串；参数 strlen 和 achar 是可选的。参数 strlen 是一个整数，用于限制传递给参数 strvar 的最大字符数。参数 achar 是一个字符，用作终止符或分隔符。当读取终止符字符时，输入函数将停止读取。默认情况下，终止符是换行字符 '\n'。cin.get 和 cin.getline 都会为终止符保留一个字符，也就是说，你只能输入 strlen-1 个字符。cin.get 和 cin.getline 唯一的区别在于，cin.getline 函数会从 strvar 变量中删除终止符，而 cin.get 会将终止符保留在 strvar 变量中。以下代码显示了一个简单示例，其中字符 '@' 用作终止符：

```
#include <iostream>
using namespace std;
void main() {
    char aline[25];
    cout << "Please enter a line terminated by '@'" << endl;
    cin.getline(aline, 25, '@');
    cout << aline << endl;
}
```

## 3.7 异常处理

异常是由已知事件引起的强制偏离，表示程序正常执行序列中的非正常情况。存在内部异常和外部异常。





内部异常是由向 CPU 发送的消息引起的，该消息寻求来自 CPU 内部源的关注，例如，当操作执行除以 0、引起溢出或执行非法（未定义）操作时。内部异常称为与软件相关的异常。

外部异常是由向 CPU 发送的消息引起的，该消息寻求来自 CPU 外部源的关注（例如，内存不足、内存访问违规、总线错误、设备忙等）。外部异常也称为中断。

异常难以处理，通常在计算机系统的所有级别上进行处理。

在硬件级别，当发生异常时，硬件将识别异常源，计算异常处理程序的入口地址，并将该地址加载到 CPU 的程序计数器中。因此，CPU 开始执行异常处理程序的代码。在硬件级别只能处理非常有限数量的异常。例如，Motorola 68000 处理器最多可处理 256 个异常和中断。在操作系统级别，可以处理更多异常。对于每个异常，将提供一个简单的异常处理程序。在程序语言级别，大多数程序语言都提供异常处理机制。例如，C++ 提供了多个异常类，以帮助程序员更有效地处理异常。在用户程序级别，程序员可以编写特定于应用程序的异常处理程序来处理各种与语义相关的异常。只有程序员知道其程序的语义。

在每个级别，异常处理可以利用下级的异常处理程序，并可以添加额外的异常处理程序。

如果异常未被程序员的处理程序捕获，则有两种可能性：（1）异常被较低级别的异常处理程序捕获，通常会显示错误消息。程序员可以终止程序，或进入调试状态以查看是什么指令或操作导致了异常。（2）如果异常未被较低级别的异常处理程序捕获，程序通常会崩溃或冻结。

Visual Studio C++ 提供了异常库 <stdexcept>，其中包含以下异常类：

- exception 类（根类）
- domain_error 类
- invalid_argument 类
- length_error 类
- logic_error 类
- out_of_range 类
- overflow_error 类
- range_error 类
- runtime_error 类
- underflow_error 类

C++ 还为程序员提供了多种结构，用于定义其异常条件和异常处理程序。语法（与 Java 类似）以 BNF 表示法给出如下：

```
<exception-structure> ::= try<code-block><handler-list>
<handler-list> ::= <empty> | <handler> | <handler-list><handler>
<handler> ::= catch (<exception-declaration> <code-block>
<except-declaration> ::= <type-name> | <type-name><identifier> |
<type-name> <identifier>
<throw-statement> ::= throw | throw<expression>
```

`try` 关键字后面的代码块是程序语义所需代码的一部分。但是，此部分代码中可能会发生异常条件。例如，对一个值可能为零的变量执行除法操作，或发出内存请求，该请求可能获得也可能不获得所需内存。

处理程序列表可能包含零个、一个或多个处理程序，每个处理程序处理不同类型的异常变量。每个处理程序以关键字 `catch` 开头，后跟声明异常变量和一段代码。该变量将用于接收 `try` 语句中 `throw` 语句的“返回”值。`catch` 语句中的代码块将以特定方式处理异常（例如，打印异常变量值的错误消息）。

`throw` 语句类似于 `return` 语句。它通常用于 `try` 语句中以退出（从）块，并可能将值传递给异常变量。可以使用多个 `throw` 语句。如果返回值的类型不同，则必须使用不同的异常处理程序（多个 `catch` 语句）。我们还可以将 `catch` 视为一个函数，而 `throw` 语句是对 `catch` 函数的函数调用。由于可以有多个 `catch` 语句，`catch` 是一个具有不同参数类型的重载函数。`throw` 语句中的值将作为参数传递给 `catch` 函数。

以下程序说明了异常语句的应用：

```
#include <iostream>
using namespace std; // It includes <stdexcept> library
int main() {
    int *queue, n;
    cout << "Enter queue-size >= 10: " << '\n';
    cin >> n;
    try {
        if (n < 10)
            throw -1; // return an integer value
        queue = new int[n];
        if(queue == 0 )
            throw "heap allocation failed!";
    }
    catch( char * se ) {
        cout << "Exception: " << se << '\n'; // return a string
    }
    catch( int ie ) {
        cout << "Exception: " << ie << " too small" << '\n';
    }
    // ...
    return 0;
}
```

在此程序中，有两个 `throw` 语句，分别处理两种不同的异常情况。一个返回整数值，另一个返回字符串。因此，需要两个 `catch` 语句（两个异常处理程序）。整数返回值将传递给整数异常变量 `ie`，字符串返回值将传递给字符串异常变量 `se`。

虽然可以使用普通数据类型来声明异常变量，但出于可读性考虑，建议定义异常类（类型）并使用该类来声明异常变量。以下代码片段检查输入的日期是否采用有效格式且在有效范围内。定义了一个名为 DateErr 的类，并用于声明异常变量 derr。该变量在 `try` 语句中被赋值。在 `catch` 语句中，声明了另一个 DateErr 类型的变量 dateerr。当 `throw` 语句调用 `catch` 函数时，变量 derr 中的值将传递给变量 DateErr。

```
class DateErr {
    public:
        char *pdate;
        int idate;
} derr;
char birthday[11], atemp[11], *ptemp;
cout << "Enter birthday, e.g., 05/24/1985";
try { // handling incorrect date input
    cin.getline(birthday, 11);
    strcpy(atemp, birthday); // 05/24/1985
    ptemp = atemp;
    derr.pdate = birthday;
    atemp[2] = '\0'; //extract the month
    // handling incorrect date input
    derr.idate = atoi(ptemp); // extract month
    if ((derr.idate<1)||(derr.idate>12)) {
        throw derr; // out of month range 1..12
    }
    atemp[5] = '\0';
    ptemp = ptemp + 3;
    derr.idate = atoi(ptemp); //extract day
    if ((derr.idate<1)||(derr.idate>31)) {
        throw derr; // out of day range 1..31
    }
    ptemp = ptemp + 3; //extract the year
    derr.idate = atoi(ptemp);
    if ((derr.idate<1800) || (derr.idate>2050))
        throw derr;
}
catch (DateErr dateerr) {
    cout << "Exception: "
    << dateerr.idate << " incorrect in " << dateerr.pdate << '\n';
}
```

## 3.8 案例研究：综合运用

在本节中，我们给出了一个应用本课所学许多数据结构和编程技术的示例，包括

- 类定义：包含私有成员和公有成员。Pet 类中还定义了一个友元函数，允许类外部的 changeBreed 函数访问该类的成员。
- 继承和继承层次：在 Pet、Cat、Dog 和 Fish 类之间。Fish 类有一个 Pet 类中不存在的额外成员。
- 包含：在 Container 和 Pet 类之间。Cat、Dog 和 Fish 类可以通过 Pet 的多态指针添加到 Container 类中。
- 类型转换：显式将 int 类型转换为枚举类型
- 内存管理和垃圾回收：在 remove 函数中删除堆内存。
- 头文件和多个类及程序组织：每个类拆分为头文件和源文件。
- 文件操作：

### 3.8.1 程序组织

该程序包含五个类：Pet、Cat、Dog、Fish 和 Container。Container 类包含一个指向 Pet 对象的指针和一个指向下一个 Container 对象的指针（自包含），形成 Pet、Cat、Dog 和 Fish 对象的链表。各类及其之间的关系如图 3.12 所示。每个类拆分为头文件（.h）和源代码文件（.cpp）。头文件存储在“头文件”文件夹中，源文件存储在“源文件”文件夹中，如图 3.12 右侧的 Visual Studio 解决方案资源管理器所示。头文件用于存储类定义，而源文件用于存储实现。源文件中的所有方法都使用作用域解析运算符将实现与类定义关联起来。请另阅第 2.9 节，了解大型程序的模块设计以及变量和函数的作用域。

每个类中定义了一个虚方法，用于显示每个类中的所有成员，这允许多态调用各个类中不同实现的 display() 函数。所有数据成员均定义为私有成员，并为每个数据成员定义了一个 get 方法。

定义了链表操作函数，包括 add、remove 和 modify。定义了 save 和 load 函数，以便在程序退出前将链表数据保存到文本文件，并在程序启动时将数据加载到链表中。





![](img/2d62ff58ee858b9744f03ead2bbceaf2_227_0.png)

图 3.12. 类及其关系。

### 3.8.2 头文件

本节介绍程序中的所有头文件。定义通过注释进行说明。这些文件应添加到 Visual Studio 项目的“头文件”文件夹中。

#### Pet.h

```cpp
#ifndef _PET_H_
#define _PET_H_
// These two preprocessor directives and the one at the end: #endif,
// prevent the header file from being included (linked in) multiple
// times, when it is used multiple times by the user.
#include <string>
using namespace std;
enum PetType { dog = 0, cat, fish };
class Pet {
private:
    string name, breed; // private local variables
    PetType type;
public:
    Pet(string pet_name, string pet_breed, PetType pet_type); // constructor
    string getName(); // accessor methods
    string getBreed();
    PetType getType();
    friend void changeBreed(Pet* pet, string breed);
// This friend definition allows changeBreed() to access this class
virtual void display() { }
};
#endif // _PET_H_
```

#### Cat.h

```cpp
#ifndef _CAT_H_
#define _CAT_H_
#include "Pet.h"
class Cat : public Pet {
public:
Cat(string pet_name, string pet_breed, PetType type) : Pet(pet_name,
pet_breed, type) {}
void display();
};
#endif // _CAT_H_
```

#### Dog.h

```cpp
#ifndef _DOG_H_
#define _DOG_H_
#include "Pet.h"
class Dog : public Pet {
public:
Dog(string pet_name, string pet_breed, PetType type) : Pet(pet_name,
pet_breed, type) {}
void display();
};
#endif // _DOG_H_
```

#### Fish.h

```cpp
#ifndef _FISH_H_
#define _FISH_H_
#include "Pet.h"
class Fish : public Pet {
private:
int temperature;
public:
Fish(string pet_name, string pet_breed, PetType type, int temp) :
Pet(pet_name, pet_breed, type) {
temperature = temp;
}
int getTemperature();
void display();
};
#endif // _FISH_H_
```

#### Container.h

```cpp
#ifndef _CONTAINER_H_
#define _CONTAINER_H_
#include "Pet.h"
class Container {
public:
    Pet *pet;
    Container *next;
    Container(); // constructor
};
#endif // _CONTAINER_H_
```

### 3.8.3 源文件

本节介绍程序中的所有 C++ 源文件。类和函数通过注释进行说明。这些文件应添加到 Visual Studio 项目的“源文件”文件夹中。

#### Mainclass.cpp

```cpp
// This example put together many concepts discussed in this Chapter
#include "Container.h"
#include "Pet.h"
#include "Dog.h"
#include "Cat.h"
#include "Fish.h"
#include <iostream>
#include <fstream>
#include <string>
using namespace std;
// forward declarations, listing all functions defined in this class
void flush();
void branching(char);
void helper(char);
void add_pet(string, string, PetType);
Pet* search_pet(string, string, PetType);
void remove_pet(string, string, PetType);
void remove_all();
void print_all();
void save(string); // Save linked list into a text file before exiting
void load(string); // Load the save data back in the linked list upon starting
Container* head = NULL; // global list head
int main() { // main class
    _CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF);
    // For checking memory leaks in VS
    load("Pets.txt"); // Load the saved data back into the linked list
    char ch = 'i';
    do { // Print the selection menu
        cout << "Please enter your selection" << endl;
        cout << "\ta: add a new pet to the list" << endl;
        cout << "\tc: change the breed of a pet" << endl;
        cout << "\tr: remove a pet from the list" << endl;
        cout << "\tp: print all pets on the list" << endl;
        cout << "\tq: quit and save list of pets" << endl;
        cin >> ch;
        flush();
        branching(ch); // Jump to the selected function
    } while (ch != 'q');
    save("Pets.txt"); // Save linked list data into a text file
    remove_all(); // garbage collect all the memory
    head = NULL;
    return 0;
}

void flush() { // Flush file buffer
    int c;
    do c = getchar(); while (c != '\n' && c != EOF);
}

void branching(char c) { // Jump to the select function
    switch (c) { // Cases a, c, r, and p are differentiated in helper()
    case 'a': // no break, it falls through
    case 'c':
    case 'r':
    case 'p':
        helper(c);
        break;
    case 'q':
        break;
    default:
        printf("\nInvalid input!\n\n");
    }
}

// The helper function is used to determine what data is needed and which
// function to send that data to.
// It uses pointers and values that are returned from some functions to
// produce the correct output.
// Study this function and know how it works.
// It is always helpful to understand how the code works before
// implementing new features.
void helper(char c) {
    string name, breed;
    PetType type;
    int type_check = -1;
    if (c == 'p')
    {
        print_all(); // Print all members' information
    }
    else {
        cout << endl << "Please enter the pet's name: " << endl;
        cin >> name;
        cout << "Please enter the pet's breed: " << endl;
        cin >> breed;
        while (!(type_check == 0 || type_check == 1 || type_check == 2))
        {
            cout << endl << "Please select one of the following: " << endl;
            cout << "0. Dog " << endl;
            cout << "1. Cat" << endl;
            cout << "2. Fish" << endl;
            cin >> type_check; // Enter 0, 1, or 2
        }
        type = (PetType)type_check; // Cast int to PetType
        Pet* pet_result = search_pet(name, breed, type);
        if (c == 'a') { // Call add_pet function
            if (pet_result == NULL) {
                add_pet(name, breed, type);
                cout << endl << "Pet added." << endl << endl;
            }
            else
                cout << endl << "Pet already on list." << endl << endl;
        }
        else if (c == 'c') // change pet breed
        {
            if (pet_result == NULL) {
                cout << endl << "Pet not found." << endl << endl;
                return;
            }
            cout << endl << "Please enter the new breed for this pet: " << endl;
            endl;
            cin >> breed; flush();
            changeBreed(pet_result, breed);
            cout << endl << "Pet's breed changed." << endl << endl;
        }
        else if (c == 'r') { // call remove_pet function
            if (pet_result == NULL) {
                cout << endl << "Pet not found." << endl << endl;
                return;
            }
            remove_pet(name, breed, type);
            cout << endl << "Pet removed from the list." << endl << endl;
        }
    }
}

void changeBreed(Pet* pet, string breed){
    pet->breed = breed;
}

// This function will be used to add a new pet to the tail of the global
// linked list.
// We use the enum 'type' variable to determine which constructor to use.
// Notice that that search is called before this function to make sure the
// new pet is not on the list.
void add_pet(string name, string breed, PetType type) {
    Container* new_container = new Container();
    if (type == dog)
        new_container->pet = new Dog(name, breed, type);
    else if (type == cat)
        new_container->pet = new Cat(name, breed, type);
    else if (type == fish) {
        int temp; // For Fish object, an additional parameter is needed
        cout << "Please enter an integer for the Preferred Temperature of the fish breed";
        cin >> temp;
        new_container->pet = new Fish(name, breed, type, temp);
    }
    new_container->next = NULL;
    if (head == NULL) { // If the linked list is empty
        head = new_container;
        return;
    }
    Container* container_traverser = head->next;
    Container* container_follower = head;
    // Find the end of the linked list and add the new object at the end
    while (container_traverser != NULL) {
        container_follower = container_traverser;
        container_traverser = container_traverser->next;
    }
    container_follower->next = new_container;
}

// Search linked list and return the pointer to the object
// that meet the criteria.
Pet* search_pet(string name, string breed, PetType type) {
    Container* container_traverser = head;
    while (container_traverser != NULL) {
        if (container_traverser->pet->getName() == name
            && container_traverser->pet->getBreed() == breed
            && container_traverser->pet->getType() == type)
            return container_traverser->pet;
        container_traverser = container_traverser->next;
    }
    return NULL;
}

// Remove one pet
void remove_pet(string name, string breed, PetType type) {
    Container* to_be_removed;
    if (head->pet->getName() == name
        && head->pet->getBreed() == breed
        && head->pet->getType() == type) {
        to_be_removed = head;
        head = head->next;
        delete to_be_removed->pet;
        delete to_be_removed;
        return;
    }
    Container* container_traverser = head->next;
    Container* container_follower = head;
    while (container_traverser != NULL) {
        if (container_traverser->pet->getName() == name
            && container_traverser->pet->getBreed() == breed
            && container_traverser->pet->getType() == type) {
            to_be_removed = container_traverser;
            container_traverser = container_traverser->next;
            container_follower->next = container_traverser;
            delete to_be_removed->pet;
            delete to_be_removed;
            return;
        }
        container_follower = container_traverser;
        container_traverser = container_traverser->next;
    }
}

// Remove all nodes in the linked list
void remove_all() {
    while (head != NULL) {
        Container* temp = head;
        head = head->next;
        delete temp->pet;
        delete temp;
    }
}
```





```cpp
}
// This function uses the virtual display() method of the Dog, Cat and Fish classes to print all Pets in an organized format.
void print_all() {
    Container *container_traverser = head;
    if (head == NULL) {
        cout << endl << "List is empty!" << endl << endl;
    }
    while (container_traverser != NULL) {
        container_traverser->pet->display();
        container_traverser = container_traverser->next;
    }
}
```

```cpp
// Save the linked list of pets to a file using ofstream.
// We first count the number of nodes in the linked list.
// We cast the enum 'type' to an int before writing it to the file.
void save(string fileName) {
    int count = 0;
    Container *container_traverser = head;
    // count number of Containers in linked list
    while (container_traverser != NULL) {
        container_traverser = container_traverser->next;
        count++;
    }
    ofstream myfile;
    myfile.open(fileName);
    if (myfile.is_open()) {
        container_traverser = head;
        myfile << count;
        while (container_traverser != NULL) {
            myfile << container_traverser->pet->getName() << endl;
            myfile << container_traverser->pet->getBreed() << endl;
            myfile << (int)container_traverser->pet->getType() << endl;
            container_traverser = container_traverser->next;
        }
        myfile.close();
    }
}
```

```cpp
// Load the linked list of pets from a file using ifstream.
// We create the linked list in the same order that is was saved to a file.
// We create a new node for the linked list, then add it to the tail of the
// list. We cast the int type back to the enum 'type'.
// We use the 'type' variable read from the file to determine which
// constructor to use.
void load(string fileName) {
    ifstream myfile;
    myfile.open(fileName);
    if (myfile.is_open()) {
        int type_as_int, count = 0;
        string name, breed;
        PetType type;
        Container* container_traverser = head;
        myfile >> count;
        for (int i = 0; i < count; i++) {
            Container* new_node = new Container();
            myfile >> name;
            myfile >> breed;
            myfile >> type_as_int;
            type = (PetType)type_as_int;
            if (type == dog)
                new_node->pet = new Dog(name, breed, type);
            else
                new_node->pet = new Cat(name, breed, type);
            new_node->next = NULL;
            if (head == NULL) {
                new_node->next = head;
                head = new_node;
            }
            else {
                container_traverser = head;
                while (container_traverser->next != NULL)
                    container_traverser = container_traverser->next;
                container_traverser->next = new_node;
            }
        }
        myfile.close();
    }
}
```

#### Pet.cpp

```cpp
#include "Pet.h"
Pet::Pet(string pet_name, string pet_breed, PetType pet_type) {
    name = pet_name;
    breed = pet_breed;
    type = pet_type;
}
string Pet::getName() {
    return name;
}
string Pet::getBreed() {
    return breed;
}
PetType Pet::getType() {
    return type;
}
}
```

#### Cat.cpp

```cpp
#include "Pet.h"
#include "Cat.h"
#include <iostream>
void Cat::display() {
    cout << endl << "Name: " << getName() << endl;
    cout << "Breed: " << getBreed() << endl;
    cout << "PetType: Cat" << endl << endl;
}
```

#### Dog.cpp

```cpp
#include "Pet.h"
#include "Dog.h"
#include <iostream>
void Dog::display() {
    cout << endl << "Name: " << getName() << endl;
    cout << "Breed: " << getBreed() << endl;
    cout << "PetType: Dog" << endl << endl;
}
```

#### Fish.cpp

```cpp
#include "Pet.h"
#include "Fish.h"
#include <iostream>
int Fish::getTemperature() {
    return temperature;
}
void Fish::display() {
    cout << endl << "Name: " << getName() << endl;
    cout << "Breed: " << getBreed() << endl;
    cout << "PetType: Fish" << endl;
    cout << "Preferred Temperature: " << getTemperature() << endl << endl;
}
```

#### Container.cpp

```cpp
#include "Container.h"
// Constructor for Container class
Container::Container() {
    pet = NULL;
    next = NULL;
}
```

## 3.9 并行计算和多线程

当今大多数计算机都拥有多个处理器。使用并行计算和多线程范式编写程序是现代软件开发的必然要求。

### 3.9.1 并行计算和多线程中的基本概念

操作系统中的多任务处理与应用程序中的多线程相似。两者都提供同时执行代码不同部分的能力，同时保持计算结果的正确性。

在操作系统中，并行执行的代码部分称为**进程**或**任务**，它们在语义上通常相互独立（但可能相关）。操作系统执行进程调度和资源（处理器、内存、外围设备等）分配。操作系统系统调用允许用户创建、管理和同步进程。在应用程序中，并行执行的代码部分称为**线程**。通常情况下，它们在语义上相互依赖（但也可以独立）。

在这两种情况下，程序员都必须仔细设计操作系统/应用程序，使得所有进程/线程可以同时运行而互不干扰，并且无论执行顺序如何，都能在有限时间内产生相同的结果。

我们将程序与进程区分开来，将函数（方法）与线程区分开来。程序或函数（方法）是程序员编写的静态代码片段，而进程或线程由正在执行的程序/函数、其当前值、状态信息以及支持其执行所使用的资源组成。换句话说，进程或线程是一个动态实体，仅在程序或方法执行时存在。

要真正并行执行多个进程/线程，必须存在多个处理器。如果系统只有一个处理器，多个进程/线程看似同时执行，但实际上是以时间分片方式顺序执行。

从同一段代码可以创建多个进程/线程。不同进程/线程中包含的代码和数据默认是分离的：每个都有自己的可执行代码副本、用于局部变量的栈以及用于对象和其他数据元素的数据区。

C++ 最初并非为处理并行软件开发而设计。该语言必须在其环境中扩展以处理此类任务。在本节中，我们将讨论 Visual Studio 如何扩展 C++ 以便于多线程编程。

### 3.9.2 C++ 中的泛型特性

**泛型类型**是参数化类型 [来源：http://msdn.microsoft.com/en-us/library/c570k3f3.aspx]。它们使用带有未知类型参数的方式定义，该参数通过 generic 关键字指定：

```
generic <typename T>
```

从泛型类型构造的类型称为**构造类型**，这是一种未完全指定的类型。例如，`List<T>` 是一个开放构造类型。类型 T 将在执行时确定。另一方面，完全指定的类型，如 `List<double>`，是一个**封闭构造类型**或专用类型。

基于泛型类型定义，可以定义**泛型函数**，即包含泛型类型参数的函数。调用时，使用实际类型代替类型参数 [http://msdn.microsoft.com/en-us/library/skf4f8fy.aspx]。

```
generic <typename T1, typename T2 >
T1 foo<T1 x, T2 y> {
	function-body
}
```

在此示例中，泛型类型 T1 和 T2 用作函数 foo 的参数。

此外，我们可以定义**泛型类**。泛型类是一个模板，可以由不同的实际类实例化。

它可以使用泛型类型参数和泛型函数来定义。它还可以扩展接口类 [http://msdn.microsoft.com/en-us/library/skf4f8fy.aspx]。例如，

```
generic <typename T1, typename T2 >
ref class gStack {
	private T1 *buffer;
	void push(T2 item);
	T2 pop();
};
```

泛型类可以具有约束，这些约束限制用于类型参数的类型。例如，

```
interface class IcItem { };
generic <class ItemType> where ItemType : IcItem
ref class gStack {};
```

下面给出了一个完整示例，以说明定义泛型类、函数和类型的概念和语法 [http://msdn.microsoft.com/en-us/library/a174071k.aspx]。

```
using namespace System;
interface class IAge { int Age(); };
ref class Senior : IAge {
	public: virtual int Age() { return 70; }
};
ref class Adult: IAge {
	public: virtual int Age() { return 30; }
};
ref class MyClass {
public:
	generic <class ItemType>
	where ItemType : IAge		// could include a list of constraints
	bool isSenior(ItemType item) // Because of the constraint,
	{
		// the Age method can be called on ItemType.
		if (item->Age() >= 65) return true;
		else return false;
	}
};
```





```cpp
int main() {
    MyClass^ ageGuess = gcnew MyClass(); // g.c. - new
    Adult^ parent = gcnew Adult();
    Senior^ grandfather = gcnew Senior();
    if (ageGuess->isSenior<Adult^>(parent))
        Console::WriteLine("\"parent\" is a senior");
    else
        Console::WriteLine("\"parent\" is not a senior");
    if (ageGuess->isSenior<Senior^>(grandfather))
        Console::WriteLine("\"grandfather\" is a senior");
    else
        Console::WriteLine("\"grandfather\" is not a senior");
}
```

使用泛型类的语法与使用普通类的语法不同。当将泛型类用作类型来定义变量时，需要在类名后追加符号 ^，例如 MyClass^、Adult^ 和 Senior^。访问对象的成员时，将使用箭头符号 ->，例如 ageGuess->isSenior。创建对象时将使用 gcnew，而 new 用于创建类实例，例如 Adult^ parent = gcnew Adult()。

### 3.9.3 案例研究：在 C++ 中实现多线程

在了解泛型类后，我们可以开始在 C++ 中实现多线程程序。我们将使用一个简单的问题作为案例研究，以便专注于多线程程序的创建。我们要解决的问题是对一个大型数字数组求和。假设数组的大小为 1,000,000。如果不应用多线程，我们将使用一个循环一百万次来对数字求和。现在，假设我们有 p 个处理器，可以将数组分成 p 个数组，并让一个处理器加 1/p 的数字。在所有处理器完成加法后，我们将 p 个和相加以获得最终和。图 3.13 说明了该过程，该过程包含三个步骤：

- **映射**: 将输入域分成 p 个部分，在本示例中 p = 4，并并行对所有部分求和。多线程编程可以帮助并行完成任务。
- **自旋同步**: 等待所有部分的计算（加法）完成。
- **归约**: 合并（加法）所有部分的结果以获得最终结果。

此过程称为 MapReduce。该名称来自第 4 章将讨论的高阶函数 Map 和 Reduce。MapReduce 已在许多领域广泛使用。例如，Web 搜索引擎以这种方式使用 MapReduce：要搜索的域被划分为子域。搜索引擎实例并行搜索这些域。所有搜索引擎实例的简短结果列表被合并（归约）为单个结果列表。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_240_0.png)

图 3.13. 使用 MapReduce 对一百万个数字求和。

下面的 C++ 程序包含两个对一百万个数字求和的实现。一个实现使用单线程，第二个实现基于 MapReduce 过程使用多线程。两个实现的执行时间将在最后进行比较。

```cpp
#include "stdafx.h"
#include <iostream>
#include <random>
#include <math.h>
#include <time.h>
#include <System.dll>
using namespace System;
using namespace System::Threading;
using namespace std;
// Create a global variable to store the values
#define ARRAY_SIZE 1000000
double ARRAY[ARRAY_SIZE]; // create a global array
// The ThreadClass class contains the function to be started as a thread.
public ref class ThreadClass // It is a generic class to be instantiated.
private:
// State information used in the task.
char* threadName;
int s_index; // start
int e_index; // end
public:
ThreadClass() { } // Default constructor
// The constructor obtains the state information
ThreadClass(char* name, int start_index, int end_index) {
threadName = name; // Parameter passing by name
s_index = start_index;
	e_index = end_index;
}
// The thread function adds numbers in the given range.
void SumFunc() {
	double sum = 0;
	for (int i = s_index; i < e_index; i++) {
		sum = sum + ARRAY[i] / ARRAY_SIZE; // make small
	}
	printf("%s: - sum = %f\n", threadName, sum*ARRAY_SIZE);
	switch (threadName[7]) { // extract the thread number
		// store sub sums into the array elements 1, 2, 3, and 4
		case '1': ARRAY[1] = sum; break;
		case '2': ARRAY[2] = sum; break;
		case '3': ARRAY[3] = sum; break;
		case '4': ARRAY[4] = sum; break;
	}
}
// Entry point for MultiThreading, in which threads are created and started
public ref class MainClass {
public:
	static void Main() {
		clock_t START_TIME, END_TIME;
		// Generate random numbers and store them into a global array
		for(int index = 0; index < ARRAY_SIZE; index++) {
			ARRAY[index] = rand();
		}
		// without multithreading
		START_TIME = clock();
		double sum = 0;
		for (int i = 0; i < ARRAY_SIZE; i++) {
			sum = sum + ARRAY[i]/ARRAY_SIZE;
		}
		printf("Final Sum without threading = %f\n", sum*ARRAY_SIZE);
		END_TIME = clock();
		printf("Final Sum without threading completed in %0.4f seconds.\n",
		(END_TIME - START_TIME) / (float)CLOCKS_PER_SEC);
		// create four thread objects
		ThreadClass^ OBJECT1 = gcnew ThreadClass("THREAD 1", 0,
			(ARRAY_SIZE/4) * 1);
		ThreadClass^ OBJECT2 = gcnew ThreadClass("THREAD 2", (ARRAY_SIZE/4),
			(ARRAY_SIZE/4) * 2);
		ThreadClass^ OBJECT3 = gcnew ThreadClass("THREAD 3", (ARRAY_SIZE/4) * 2,
			(ARRAY_SIZE/4) * 3);
		ThreadClass^ OBJECT4 = gcnew ThreadClass("THREAD 4", (ARRAY_SIZE/4) * 3,
			(ARRAY_SIZE/4) * 4);
		// Create four threads from the thread objects using library class Thread
		Thread^ THREAD1 = gcnew Thread(gcnew ThreadStart(OBJECT1,
			&ThreadClass::SumFunc));
		Thread^ THREAD2 = gcnew Thread(gcnew ThreadStart(OBJECT2,
			&ThreadClass::SumFunc));
		Thread^ THREAD3 = gcnew Thread(gcnew ThreadStart(OBJECT3,
			&ThreadClass::SumFunc));
		Thread^ THREAD4 = gcnew Thread(gcnew ThreadStart(OBJECT4,
			&ThreadClass::SumFunc));
		START_TIME = clock();
		// Start running the four threads
		THREAD1->Start();
		THREAD2->Start();
		THREAD3->Start();
		THREAD4->Start();
		// Spin Synchronization: Wait for all threads to complete
		// before adding the sub-sums to obtain the final sum
		THREAD1->Join(); // wait until the thread terminates
		THREAD2->Join();
		THREAD3->Join();
		THREAD4->Join();
		sum = ARRAY[1]+ARRAY[2]+ARRAY[3]+ARRAY[4];
		printf("Final sum = %f\n", sum*ARRAY_SIZE);
		END_TIME = clock();
		printf("Entire threads process completed in %0.4f seconds.\n",
		(END_TIME - START_TIME) / (float)CLOCKS_PER_SEC);
	};
	int main() // The main() of C++ must be a global function {
		MainClass::Main(); // call the MainClass's Main() function
	}
}
```

程序的输出如图 3.14 所示。它显示了不使用多线程的简单 for 循环实现的执行时间（0.046 秒）、每个线程的时间（以时钟周期为单位），以及整个多线程实现使用的时间（0.172 秒）。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_243_0.png)

图 3.14. 程序输出，显示执行时间。

为什么多线程解决方案比单线程实现更慢？原因是计算太简单。创建线程和同步线程的开销超过了并行计算的好处。只有当计算任务较重时（例如求解方程组和搜索 Web），多线程才有意义。

## 3.10 总结

在本章中，我们首先简要回顾了面向对象范式的原则。然后讨论了类的组成和定义，包括通过定义类的 public、protected 和 private 成员来实现信息隐藏。使用一个大型程序示例来解释相关概念。理解编程语言中的内存管理是理解全局/静态、栈和堆变量的内存分配和释放的关键。在讨论内存管理之后，我们更有利于理解类的构造函数和析构函数。C++ 中的垃圾回收由栈管理、析构函数和显式 `delete` 操作共同完成。在第 3.4 节中，我们研究了面向对象编程范式的主要特性——包括类继承、基于继承的类层次结构、多态指针、虚函数和晚期绑定——这些特性支持多态函数调用。同样，我们使用了一个大型示例，即 `Personnel` 层次结构，来说明本节所学习的概念和原则。第 3.5 节介绍了 C++ 中的重载特性，包括函数重载和运算符重载。第 3.6 节讨论了 C++ 标准输入和输出以及文件操作。第 3.7 节介绍了计算机系统中的异常以及如何在 C++ 中编写异常处理程序。最后，第 3.8 节将本章学习的所有概念应用于一个案例研究。最后，第 3.9 节简要研究了 C++ 中的泛型类、泛型函数和泛型类型以及并行计算和 C++ 中的多线程。




## 3.11 作业、编程练习和项目

### 1. 选择题。每题只能选一个答案。如果多个答案都可接受，请选择最佳答案。

- 1.1 在 C++ 中，如果类 B 派生自类 A，则在不进行强制转换的情况下，
  □ 指向类 A 对象的指针可以指向类 B 对象。
  □ 指向类 B 对象的指针可以指向类 A 对象。
  □ 指向类 A 对象的指针可以指向类 B 对象，反之亦然。
  □ 指向类 A 对象的指针不能指向类 B 对象，反之亦然。

- 1.2 C++ 中的虚成员函数
  □ 是一个没有实现的抽象接口。
  □ 是一个可扩展的函数，允许程序员向函数添加形式参数。
  □ 意味着函数名与代码之间的早期绑定。
  □ 意味着函数名与代码之间的晚期绑定。

- 1.3 编译期间的类型检查将阻止基类指针访问
  □ 派生类对象的任何成员。
  □ 派生类对象的继承成员。
  □ 派生类对象的附加成员。
  □ 派生类对象中的公共成员。

- 1.4 析构函数应该释放哪部分内存？
  □ 构造函数中创建的堆对象。      □ 构造函数中创建的栈对象。
  □ main() 函数中创建的堆对象。      □ main() 函数中创建的静态对象。

- 1.5 哪部分内存必须通过显式“delete”操作释放？
  □ 构造函数中创建的堆对象      □ 构造函数中创建的栈对象
  □ main() 函数中创建的堆对象   □ main() 函数中创建的静态对象

- 1.6 如果类 B 派生自类 A，且 x 是 A 的受保护成员，x 可以在哪些类中被访问？
  □ 仅在 A 中。      □ 仅在 B 中。      □ 在 A 和 B 中。      □ 都不能。

- 1.7 A、B 和 C 是三个独立的类。A 希望允许 B 访问其所有成员，但不允许 C 访问。类 A 实现此访问控制的最佳方式是什么？
  □ 使用 public。      □ 使用 protected。      □ 使用 private。      □ 使用 friend。

- 1.8 如果类 B 派生自类 A，且由以下语句声明了两个指针 p 和 q：
  A *p; B *q;
  根据多态性，以下哪个操作是有效的？
  □ p = q;      □ q = p;      □ 两者皆可。      □ 都无效。

- 1.9 如果类 A 中的一个成员函数定义为虚函数，则该成员函数
  [ ] 不能在类 A 中定义。
  [ ] 不能在派生类中重新定义。
  [ ] 可以在派生类中重新定义。
  [ ] 以上都不是。

- 1.10 编译期间的类型检查将阻止基类指针访问
  [ ] 派生类对象的任何成员。
  [ ] 派生类对象的继承成员。
  [ ] 派生类对象的新（扩展）成员。
  [ ] 派生类对象中的公共成员。

- 1.11 如果两个类之间的关系最好描述为“是一种”（is-a）关系，我们应该
  [ ] 从另一个类派生一个类（使用继承）。
  [ ] 将一个类包含在另一个类中。
  [ ] 定义它们完全相互独立。
  [ ] 以上都不是。

- 1.12 C++ 程序的类层次结构是根据以下内容形成的
  [ ] 类中的数据字段数量。
  [ ] 类中的成员函数数量。
  [ ] 类中的公共成员数量。
  [ ] 类之间的继承关系。

- 1.13 在 C++ 异常结构中，每个 try 块之后可以定义多少个处理程序？
  [ ] 零个或多个。
  [ ] 仅一个。
  [ ] 一个或多个。
  [ ] 最多两个。

- 1.14 throw 语句的功能是什么？
  [ ] 退出 try 块并将值传递给 catch 块
  [ ] 退出 catch 块并将值传递给 try 块
  [ ] 与 try 相同
  [ ] 以上都不是

鉴于以下 C++ 类定义，回答以下三个问题：
class employee {char *name; long id; char *department;}
class manager1 {employee empl; short rank;}
class manager2: public employee {short rank;}

- 1.15 哪个类是使用包含关系定义的？
  [ ] manager1
  [ ] manager2
  [ ] 两者都是
  [ ] 都不是

- 1.16 manager1 类的对象 m 如何访问成员 id？
  [ ] m.id
  [ ] m.empl.id
  [ ] m.empl->id

- 1.17 manager2 类的对象 n 如何访问成员 id？
  [ ] n.id
  [ ] n.empl.id
  [ ] n.empl->id

- 1.18 如果要将整数值转换为 double 值，应使用哪种类型转换机制？
  [ ] static_cast
  [ ] const_cast
  [ ] dynamic_cast
  [ ] reinterpret_cast

- 1.19 如果要更改指针类型以指向继承层次结构中不同类型的对象，应使用哪种类型转换机制？
  [ ] static_cast   [ ] const_cast   [ ] dynamic_cast   [ ] reinterpret_cast

- 1.20 C++ 支持哪些特性？全选。
  [ ] 虚函数   [ ] 函数重载   [ ] 运算符重载   [ ] 虚运算符

- 1.21 throw 语句可以抛出（返回）哪种类型的值？
  [ ] 原始类型   [ ] 字符串类型   [ ] 对象类型   [ ] 以上全部

- 1.22 什么是泛型？
  [ ] 一种可以同时采用不同类型值的类型。
  [ ] 一种包含所有其他类型的类型。
  [ ] 可以在运行时确定的类型。

- 1.23 多线程程序解决相同问题所需的时间是否可能比单线程程序更长？
  [ ] 是   [ ] 否

- 1.24 为什么需要在 MapReduce 进程结束时进行自旋同步？
  [ ] 为了提高多线程性能。
  [ ] 为了确保所有线程完成任务。
  [ ] 为了将具体类型实例化为泛型类型。

- 1.25 “Map 和 Reduce”是一个用于
  [ ] 定义泛型。   [ ] 定义泛型类。
  [ ] 定义并行计算过程。   [ ] 节省内存用量。

### 2. 鉴于以下 C++ 代码，回答以下问题。

```
class Queue {
private:
    int queue_size;
protected:
    int *buffer; int front; int rear;
public:
    Queue(int n) {
        front = 0; rear = 0; queue_size = n;
        buffer = new int[queue_size];
    }
    virtual ~Queue(void) {delete buffer; buffer = NULL;}
    void enqueue(int v) {
        if (rear < queue_size) buffer[rear++] = v;
    }
    int dequeue(void) { // return and remove the 1st element
        if (front < rear)
            return buffer[front++];
    }
}
Queue InitialQueue(100);
void main() {
    Queue *myQueue = new Queue(50);
    myQueue->enqueue(23);
    InitialQueue->enqueue(25);
    delete myQueue;
}
```

- 2.1 Queue 类的析构函数是什么？
  - enqueue(int v)
  - dequeue(void)
  - Queue(int n)
  - ~Queue(void)

- 2.2 Queue 类的析构函数必须销毁（垃圾回收）哪个变量？
  - front
  - rear
  - queue_size
  - *buffer

- 2.3 变量（对象）InitialQueue 从哪里获取内存？
  - 静态内存
  - 栈
  - 堆
  - 队列

- 2.4 上述程序中在哪里调用析构函数？
  - 在构造函数中
  - 在析构函数中
  - 在 enqueue 函数中
  - 在 dequeue 函数中
  - 在 delete myQueue 中隐式调用

- 2.5 指针变量 myQueue 从哪里获取内存？
  - 静态内存
  - 栈
  - 堆
  - 队列

- 2.6 指针变量 myQueue 所指向的对象从哪里获取内存？
  - 静态内存
  - 栈
  - 堆
  - 队列

- 3. 命令式范式与面向对象范式的主要区别是什么？

- 4. 作用域解析运算符的用途是什么？

- 5. 构造函数的用途是什么？可以有多个构造函数吗？

- 6. 析构函数的用途是什么？可以有多个析构函数吗？什么时候需要析构函数？

- 7. Queue r 和 *s（其中 Queue 是一个类）之间的主要区别是什么？我们如何使用它们？它们从哪里获取内存？以下哪些操作是有效的？
x = s;       s = r;       s = &r;
r = &s;      x = *s;      s = *r;




### 8. 在第3.1节的队列示例中，如果尾指针指向队列末尾，入队操作会导致队列元素移动以腾出空间（紧凑操作）。这会比其他入队操作造成更长的延迟。为了平滑性能，我们可以将队列组织成“循环队列”，如图3.15所示。换句话说，当 rear = n 时，我们将 rear 设置为 0，只要队列中的条目数小于队列大小（或 front > 0）。修改给定程序以实现虚拟环。你可以在类中添加一个变量“条目”来跟踪队列中的条目数。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_248_0.png)

图 3.15. 循环队列、其初始状态以及包含 7 个条目的状态。

### 9. 内存管理。

- 9.1 什么是静态变量？静态局部变量与全局变量有什么区别？我们需要回收分配给静态变量的内存吗？

- 9.2 编程语言的栈是什么？哪些变量从栈中获取内存？使用什么机制来回收从栈中分配的内存？

- 9.3 编程语言的堆是什么？哪些变量从堆中获取内存？使用什么机制来回收从堆中分配的内存？

- 9.4 比较静态内存、栈和堆中的变量。如果将局部变量声明为静态局部变量会发生什么？如果将静态局部变量声明为普通局部变量会发生什么？如果将静态局部变量声明为全局变量会发生什么？

### 10. 什么是继承？什么是“是一种”（is-a）关系？什么是“有一个”（has-a）关系？什么时候使用继承？使用继承有什么优势？

### 11. 考虑第2章作业、编程练习和项目中给出的 contactbook.c 程序。

- 11.1 阅读程序并尝试理解程序的功能。设置命令行参数，并按照问题中给出的说明执行程序。

- 11.2 将 contactbook.c 另存为 contactclass.cpp（cpp 代表 C++）。可执行文件为 contactclass.exe，数据库应命名为 contactclass.dbm。

- 11.3 将结构体定义 struct contact 改为类定义 class contact。所有四个数据成员必须是私有的。

- 11.4 为每个数据成员编写公共的 get- 和 set- 成员函数，以便可以通过成员函数访问数据成员。

- 11.5 编写一个构造函数。构造函数接受三个参数（name、phone、email）。数据成员 name、phone、email 必须由参数值初始化（例如，strcpy(this->name, name);）。指针 next 必须初始化为 NULL。

- 11.6 将 malloc 改为 new，将 free(p) 改为 delete p。对程序其余部分进行最小更改，使程序可执行。

- 11.7 通过插入五条记录、显示所有记录、搜索现有记录、搜索不存在的记录、删除链表中间的记录、删除第一条和最后一条记录，并显示剩余记录来测试程序。

### 12. 内存管理和垃圾回收实验。在将以下 C++ 程序加载到 Visual Studio C++ 之前，请关闭所有其他应用程序。

- 12.1 生成并运行程序。完成需要几分钟时间。

- 12.2 修改程序：在 main() 函数中调用 deletion1()，而不是 deletion2()；

- 12.3 修改程序：在 main() 函数中调用 deletion0()，而不是 deletion2()；

- 12.4 解释 deletion0()、deletion1() 和 deletion2() 之间的区别。

```cpp
/* Warning: This program illustrates memory leak. The program has been tested in Visual C++ 6.0 and Visual Studio .Net on Windows 2000 and XP. Do not run the program on computers with Windows 98 or older. If you don't see the memory leak problem, you can increase the number of iterations for i in the main() function. */
#include <iostream>
#include <string.h>
using namespace std;

// forward declaration
int insert(void);
void deletion0(void);
void deletion1(void);
void deletion2(void);
int IDgenerator = 0; // global variables
class contact
{
private:
    char name[30];
    char phone[20];
    char email[30];
    contact *next;
    int userID;
public:
    contact() {}
    contact(char* name, char* phone, char* email){
        strcpy(this->name, name);
        strcpy(this->phone, phone);
        strcpy(this->email, email);
        userID = IDgenerator++;
        this->next = NULL;
    }

    contact* getNext(){ return next; }
    void setNext(contact* nx){ next = nx; }
} *head = NULL; // declare head pointer as global

int main(){
    int i = 0, j = 0;
    while (i<10000){
        for (j = 0 ; j<1000; j++){
            insert(); // insert 1000 records
        }
    }

    deletion2();

    // What happens if you call deletion0() or deletion1() here?
    i++;

    cout << i << " - " << IDgenerator << endl;

    return 0;
}

int insert(){
    contact *node;
    char sname[30] = "John", sphone[20] = "1234 567", semail[30] = "john@asu.edu";
    node = new contact(sname, sphone, semail);
    if (node == NULL){
        cout << "ERROR - Could not allocate memory !" << endl;
        return -1;
    }

    node->setNext(head);
    head = node;
    return 0;
}

void deletion0(){ head = NULL; }
void deletion1(){ delete head; head = NULL; }
void deletion2(){
    contact *p;
    while (head != NULL){
        p = head;
        head = head->getNext();
        delete p;
    }
}
```

### 13. 通过向程序中添加以下类和函数，完成第3.4节中的 Personnel 层次结构程序。

- 13.1 添加类 Student、Grad、Undergrad 和 Staff。

- 13.2 添加函数 save_file() 和 load_file()，以便在程序退出前可以将链表中存储的记录保存到磁盘，并在程序重新启动时可以预加载磁盘文件中存储的条目。

- 13.3 添加一个菜单项和相关函数，以删除 PersonnelNode 链表中的所有节点。确保所有动态内存都没有内存泄漏。

- 13.4 使用 C++ 异常构造来定义和处理程序中所有可能的异常，例如内存不足或文件操作错误异常。

- 13.5 使用 typeid(*ptr) 来识别指针 ptr 指向的对象的类型。例如，以下代码可用于确定指针 ptr 是否指向 Employee 类的对象。

```cpp
#include<typeinfo>
...
if(typeid(*ptr) == typeid(Employee)) {...}
```

在 Visual Studio 环境中，必须启用运行时类型信息设置才能使用此功能，步骤如下：

```
Menu: Project->YourProjectName Properties... -> Configuration Properties
-> C/C++ -> Language -> Enable Run-Time Type Info: Choose "Yes"
```

修改每个类中的 display() 函数，使用 typeid 函数打印当前对象的类名。

### 14. 定义自己的堆以替换上述问题中使用的系统堆。

- 14.1 声明一个名为 myheap 的大内存块（例如，一个全局数组），并将该内存块用作自己的堆。将内存组织为一个链表，其节点可以有不同的大小。在每个节点中，使用第一个字（例如，四字节整数）来存储节点的大小（字节数）。定义两个函数

```cpp
void insertion(void * p);
void *deletion(int m);
```

它们分别可以向链表中插入新节点和从链表中删除节点。

- 14.2 定义一个函数

```cpp
void *GetMem(int n);
```

该函数从 myheap 中获取 n 字节内存并返回初始地址。该函数必须调用 deletion 函数来获取内存。

- 14.3 定义一个函数

```cpp
void ReleaseMem(void *p);
```

该函数将 p 指向的内存返回到 myheap。该函数必须调用 insertion 函数来返回内存。

- 14.4 制作你编写的程序的副本。修改副本以使用 myheap 来存储 Student 类的对象。

- 14.5 通过添加和删除 Student 节点来测试你的程序。




# Chapter 4

# The Functional Programming Language, Scheme

当我们从命令式编程范式转向面向对象编程范式时，我们并未真正感觉到发生了范式转移。确实，面向对象范式是基于命令式范式的。有些文本将命令式和面向对象范式归类为过程式范式。然而，在本章中，你会发现，当你从命令式和面向对象编程转向函数式编程时，这才是真正的范式转移。

在本章中，我们将以 Scheme 为例，学习函数式编程语言的主要特性和编程技巧。本章结束时，你应该

- 对函数式编程范式及其与命令式和面向对象编程范式的主要区别有良好的理解；
- 对数据类型及其操作有良好的理解；
- 能够定义过程和宏；
- 理解 \(\lambda\)-演算与函数式编程语言之间的关系；
- 能够定义和使用全局变量和局部变量；
- 能够编写包含多个过程的 Scheme 程序；
- 对递归原理有良好的理解；
- 能够将递归过程应用于解决不同类型的问题；
- 理解并使用高阶函数来解决递归问题。

本章组织如下。我们首先讨论命令式编程范式与函数式编程范式之间的主要区别。在第 4.2 节中，我们简要回顾 Scheme 和其他函数式编程语言中使用的前缀表示法。在第 4.3 节中，我们汇总了本章将使用的术语。在第 4.4 节中，我们学习构成 Scheme 环境的数据类型和预定义的 Scheme 函数，我们可以在此基础上定义自己的程序。在第 4.5 节中，我们讨论通用计算系统 \(\lambda\)-演算的基本语法和语义。Scheme 和许多其他编程语言可以被视为 \(\lambda\)-演算的实现。从第 4.6 节开始，我们学习函数式编程语言的重要编程结构：命名过程、未命名过程、定义局部变量的 let-形式，以及未命名过程与 let-形式之间的转换。我们还开始编写包含多个过程的自己的 Scheme 程序。在第 4.7 节中，我们学习函数式编程语言中最重要的编程技巧：递归。我们讨论理解递归过程的结构化（白盒）和函数式（黑盒）方法。我们概述了可以指导我们编写递归过程的简单步骤。在第 4.8 节中，我们继续学习不同数据类型上的递归过程。最后，在第 4.9 节中，我们介绍函数式编程语言的独特特性：高阶函数、它们的使用场景以及实现方式。附录 B 中介绍了支持开发 Scheme 程序的编程环境 DrRacket。

## 4.1 从命令式编程到函数式编程

**函数式编程**的理念是使编程摆脱基于冯·诺依曼风格（或存储程序概念）的命令式编程范式。命令式编程语言实现起来更高效，因为它们与当前使用的基于存储程序概念的计算机架构相匹配。然而，它们迫使程序员关注存储状态和修改状态的细节。命令式编程范式的主要问题包括：

- 语义定义不准确；
- 变量的引用使用及其副作用；
- 需要很好地理解计算机架构和内存组织；
- 编程并行可执行组件的困难。

函数式编程范式试图通过关注想要什么而不是如何实现来解决这些问题。一个类比是将在餐厅点披萨与在家自己做披萨进行比较。当你点披萨时，你关注自己想要什么。当你自己做披萨时，你不仅知道自己想要什么，还了解底层硬件，例如，披萨需要在什么温度下烤多久，以及如何控制温度和设置烤箱定时器。

函数式编程范式的主要优势如下：

- 抽象级别更高，无需过多关注底层计算机架构的细节。
- 语义定义更简单、更准确。它基于坚实的数学，因此更容易推理。
- 无副作用或引用透明性。例如，在命令式程序中，f(x) + f(x) 可能等于也可能不等于 2*f(x)，这取决于函数是否修改了任何全局变量或参数 x。然而，在函数式程序中，可以保证 f(x) + f(x) 始终等于 2*f(x)。
- 更易于并行处理。在函数式程序中，同一层级的操作相互独立，因此可以按任意顺序或并行处理。
- 功能强大的高阶函数。你可以将另一个函数的操作（不仅仅是返回值）作为参数传递给一个函数。

上述差异主要存在于概念层面。那么编程层面有什么差异呢？也就是说，编写函数式程序时我们需要采取哪些不同的方法？理解这些差异是本章的主要主题。以下列表概述了这些差异：

- 函数式编程语言不基于存储程序概念。你不能声明一个变量（内存位置）来存储值，然后修改该值，或在同一内存位置存储另一个值。你能做的是定义一个名称，并将值与该名称关联（命名值）。这个名称代表值，而不是值的容器，因此你永远不能将名称与另一个值关联，也不能修改该值。命令式程序员通常认为这种方法是一种限制，给编程带来最少的便利。然而，这种方法是范式转移的里程碑，它摆脱了逐步存储和操作数据的存储程序概念。

- 在函数式编程语言中，参数传递是将值传递给函数的主要机制。只允许按值调用。不允许按别名调用。实际上，参数传递用于替换命令式程序中的大多数赋值语句。

- 函数式编程语言中的每个函数都将返回一个单一值。由于中间值不能存储在内存中以供以后使用，你必须组织程序以立即使用返回值。换句话说，返回值必须立即传递给另一个函数。如果你想返回两个或多个值，你可以

- 将函数拆分为多个函数，每个函数返回一个值，或

- 将多个值组织成一对（或嵌套对）结构，或

- 将多个值组织成列表结构。

- 函数被视为一等公民。换句话说，函数可以出现在期望值的任何位置。在这种情况下，函数会先被求值，其返回值将被用作期望的值。这种机制有效地支持将返回值立即传递给另一个函数。

现在我们将使用一个示例来说明这些差异。以下命令式程序声明了两个全局变量 a 和 b，以及两个函数 foo 和 main。

```
int a = 5; // declare a global variable and initialize it to 5
float b = 2.4; // declare a global variable and initialize it to 2.4
float foo(int x, float y) { // return value type, function name, parameters
    int f1; // declare a local variable and initialize it to 0
    float f2; // declare a local variable and initialize it to 0
    x = x + 5; // modify variable value
    y = y + 10.5; // modify variable value
    f1 = abs(x); // call a function and assign to return value f1
    f2 = square(y); // call a function and assign to return value f2
    f2 = max(f1, f2); // call a function and assign to return value f2
    return f1 + f2; // return
}
void main() { // main function does not return any value
    float f;
    f = foo(a, b); // function call and parameter passing
    printf("%f\n", f);
}
```

可以看出，该程序的编写方式与典型的命令式程序相同：

- 它将值存储在变量中；
- 它操作（修改）变量值；
- 它返回一个值。

我们如何编写函数式程序来实现相同的功能？以下 Scheme 程序完全完成相同的工作：

```
(define a 5) ; name value 5 as a
(define b 2.4) ; name value 2.4 as b
```




```
(define (foo x y)                 ; function name followed by parameters
  (+ (abs (+ x 5))               ; the first operand of + is abs function
    (max (abs (+ x 5))             ; the second operand of + is max function
      (square (+ y 10.5))            ; the second operand of max is square
    )
  )
)
(print (foo a b))               ; the main function will return a value
```

Scheme 程序的语法很简单。每个操作或表达式都严格由前缀表示法的列表组成：

```
(operator operand ... operand)
```

其中第一个元素始终是运算符（例如，+, abs, square, max），后跟操作数列表。每个操作数可以是值，也可以是返回值的函数。

现在你已经具备了理解 Scheme 程序的条件。对两个程序进行仔细比较，将证实函数式程序中使用的方法：没有可用内存来存储中间值；中间值必须立即传递给另一个函数；每个函数都返回一个值；函数可以放在任何期望值的地方。理解这些差异后，你的命令式编程经验现在可以积极地用于编写函数式程序。

## 4.2 前缀表示法

我们可以用三种不同的表示法来表示数学运算和表达式：中缀、前缀和后缀。表 4.1 显示了这些表示法的示例：

| 中缀 | 前缀 | 带括号的前缀 | 后缀 |
| :--- | :--- | :--- | :--- |
| 3 + 4 | + 3 4 | (+ 3 4) | 3 4 + |
| (3 + 4) * 5 + 6 | + + * 3 4 5 6 | (+ (* (+ 3 4) 5) 6) | 3 4 + 5 * 6 + |
| 45 max 29 | max 45 29 | (max 45 29) | 45 29 max |

表 4.1. 数学表达式的不同表示。

中缀表示法由波兰数学家扬·卢卡谢维奇在 20 世纪 20 年代发明，因此也被称为波兰表示法。后缀表示法也称为逆波兰表示法。虽然中缀表示法对人类来说更易于使用，但 Scheme 语言对所有表达式都使用带括号的前缀表示法。做出此决定的原因是：

- 我们可以始终使用前缀表示法来表示一元、二元和多操作数运算，例如，一元：(- 3)，二元：(+ 3 4)，多操作数：(max 3 4 5 6 7)，而中缀表示法只能表示二元运算。
- 前缀表示法是一种无括号表示法。虽然表达式中的括号有助于理解求值顺序，但前缀表示法定义求值顺序时不需要括号。另一方面，中缀表示法必须依赖括号来定义求值顺序。
- 前缀表示法的表达式在基于栈的计算机架构上更容易执行。

数学表达式也可以表示为根树。**根树**是带有唯一**根节点**的有向树，并且从根到任何其他节点都有一条**路径**}{**有向树**是一种**有向图**，其中任意两个节点之间最多只有一条路径。前缀、中缀和后缀表示法可以通过遍历树获得，遍历树是检查树节点的过程。树遍历有三种常见方式：先序、中序和后序。

**先序遍历**：先访问（子）树的根节点，然后访问其最左子树，最后访问最右子树。先序遍历可以应用于任何根树。

**中序遍历**：先访问左子树，然后访问（子）树的根节点，最后访问右子树。中序遍历仅定义于二叉树。

**二叉树**是每个节点最多有两个子节点的树。

**后序遍历**：从最左子树开始，然后是最右子树，最后是根节点。后序遍历可以应用于任何根树。

图 4.1 显示了一个表示带有二元运算的数学表达式的二叉树。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_258_0.png)

图 4.1. 数学表达式的树表示。

如果按三种顺序（前缀、中缀和后缀）遍历树，并在访问节点时打印节点的值，将打印以下表达式：

### 先序：

```
*x**+abc
```

打印的序列是二叉树所表示表达式的前缀表示法。

### 中序：

```
x*a*b + c {infix notation}
```

打印的序列是该表达式的错误中缀表示法，因为中缀表示法需要括号。我们必须应用更复杂的算法来打印带有正确括号的中缀表示法。树中表示的表达式的正确中缀表示法应该是

```
(x*(a*b + c))
```

### 后序：

```
xab*c++ {postfix notation}
```

打印的序列是二叉树所表示表达式的后缀表示法。

请注意，前缀和后缀表示法的表达式都没有括号：计算顺序仅由符号序列指定。它们可以在基于栈的处理器上轻松计算。例如，计算前缀表达式的一个简单算法如下：

- (1) 从右到左扫描（读取）表达式；
- (2) 如果扫描到括号字符 "(" 或 ")"，则直接忽略它并继续扫描下一个字符；
- (3) 如果扫描到变量或值，则将其压入栈；
- (4) 如果扫描到运算符（表示操作的符号），则从栈中弹出适当数量（在上述示例中，数量为 2）的变量，并对它们应用该操作；
- (5) 操作的结果被压回栈；
- (6) 表达式的扫描继续；
- (7) 表达式完全扫描后，结果是栈中仅剩的项目。

例如，如果在基于栈的处理器上求值表达式 (- 5 (+ a b c))，我们从最右括号开始，在最左括号处停止，如图 4.2 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_259_0.png)

图 4.2. 处理过程中的表达式和栈映射。

第一个栈映射是初始栈状态。按照上述算法，括号被忽略，字符 c、b 和 a 被压入栈（栈映射 2 到 4）。扫描运算符 *，弹出 a 和 b，相乘并压回栈（栈映射 5）。然后扫描运算符 +，弹出 "a*b" 和 c 的值，相加并压回栈（栈映射 6）。接下来，5 被压入栈（栈映射 7），最后，扫描运算符 -，弹出 "a*b+c" 和 5 的值，相减并压回栈（栈映射 8）。

## 4.3 基本 Scheme 术语

本节介绍本章中使用的基本术语。

**原语：** 原语是 Scheme 中预定义的操作。这些操作不能或不需要用任何更简单的东西来定义。当我们使用 Scheme 环境时，我们实际上是使用原语集来构建应用程序。例如，以下操作是原语的示例：

```
(+ 3 6)
(<= 2 5)
(sqrt 32)
(number? 45)
(symbol? "x")
(append "abc" "123")
```

在本章余下部分，我们将看到更多 Scheme 原语。

**形式：** 任何要求 Scheme 求值的内容都是一个形式。形式的答案（返回值）是该形式的**值**。例如：

```
(+ 3 6)
(+ (* 4 6))
(twoscomplement '(1 0 0 1 1 0))
```

**过程：** 过程是使用关键字 `define` 定义的用户自定义新原语操作。过程在求值时始终返回一个值。

**函数：** 在 Scheme 中，没有函数。术语 *函数* 仅用于其一般含义，例如数学函数。Scheme 中的 *过程* 与 C/C++ 中的 *函数* 具有相同的含义。

关键字 **define**：它用于创建命名形式（命名常量或命名 **过程**）。换句话说，它将形式与名称关联。完整的定义由以下部分组成：(1) 关键字 `define`，(2) 要定义的名称，(3) 给出值的任何形式。例如：

```
(define size 100)   ; named constant
(define x (* 5 6))   ; named operation
(define (addl x) (+ x 1))   ; named procedure, where x is the parameter
```

关键字 **define-macro**：其用法与 define 相同，只不过它引入的是宏，而不是过程。例如：

```
(define-macro (addl x) (+ x 1))   ; define a macro, where x is the parameter
```

关键字 **lambda**：它是用于定义 **未命名过程** 的关键字。例如：

```
(define (addl x) (+ x 1))   ; named procedure, where x is the parameter
((lambda (x) (+ x 1)) 7)   ; unnamed procedure performing x+1 = 7+1
((lambda (x y) (+ x y)) 4 5)   ; unnamed procedure performing x+y = 4+5
```

由于未命名过程是一个形式，我们可以将未命名过程与名称关联，从而引入另一种定义命名过程的方法，如下示例所示：

```
(define (addl x) (+ x 1))   ; define named procedure without using lambda
(define (f x y) (+ x y))   ; define named procedure without using lambda
(define addl (lambda (x) (+ x 1)))   ; define named procedure using lambda
(define f (lambda (x y) (+ x y)))   ; define named procedure using lambda
```

从这些示例可以看出，我们可以使用或不使用 lambda 来定义命名过程。这两种定义方式是等价的。





**参数：** 定义过程时使用的变量。在求值时，参数将被实参替换。

**实参：** 过程调用执行求值所需的输入值。例如，当我们调用过程 (add1 x) 和 (f x y) 时，必须用形式或值替换参数。例如：

```
(add1 5) ; 5 is the argument. The procedure call will return 6
(f 6 (* 3 7)) ; 6 and (* 3 7) are arguments. It will return 27.
```

**应用：** 它将一个操作应用于其他形式求值的结果。换句话说，原语将简单操作应用于不需要进一步求值的值，而应用涉及嵌套求值，或过程调用或宏调用等复杂操作。例如：

```
(+ 5 1) ; is a primitive. It applies addition to simple values.
(+ (+ 2 3) 1) ; is an application. It involves nested operation.
(add1 5) ; is an application. It calls a procedure.
```

图 4.3 总结了本节介绍的术语，并显示了 Scheme 程序各组成部分之间的关系。我们要求 Scheme 求值的一切都是形式。过程或宏的定义不是形式，因为它们不会导致实际求值。只有当我们使用实参替换参数并调用过程时，它才成为一个形式；也就是说，过程调用是一个形式，而不是过程本身。形式可以是简单的原语，也可以是复杂的应用。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_261_0.png)

图 4.3. Scheme 程序术语摘要及各组成部分之间的关系。

数学表达式可以按不同顺序求值。例如，要计算 3 + 4 + (15 / 3)，可以有以下顺序：

```
(1) 3 + 4 = 7, 15 / 3 = 5, 7 + 5 = 12, or
(2) 15 / 3 = 5, 4 + 5 = 9, 3 + 9 = 12, or
(3) 15 / 3 = 5, 3 + 4 = 7, 7 + 5 = 12
```

通常，有两种主要方法用于确定求值顺序。假设一个表达式有多个嵌套操作。

**急切求值：** 它尝试先从最内层操作开始。在同一层级，操作可以按任何顺序执行。如果存在带有参数的函数，它总是在尝试求值函数之前先对所有参数求值。与惰性求值相比，急切求值能更好地支持并行计算，因为所有计算都可以在需要之前完成。

**惰性求值：** 它尝试先从最外层操作开始。在同一层级，操作按从左到右的顺序顺序执行。如果存在带有参数的函数，只有在需要其值时才会对参数求值。

例如，如果要求值的 Scheme 形式是

```
(+ (* 3 5) (* (+ 4 6) (- 5 3)))
```

然后，急切求值和惰性求值将分别按以下顺序求值该形式。

```
Eager: (+ 4 6), (- 5 3), (+ 3 5), (* 10 2), (+ 8 20)
Lazy: (+ 3 5), (+ 4 6), (- 5 3), (* 10 2), (+ 8 20)
```

条件形式 (if a b c) 的求值顺序为

```
Eager: a, b, c, if
Lazy: a, if, b or a, if, c // only one of b and c will be evaluated
```

对于命令式语言，求值顺序必须严格预定义，因为不同的顺序可能产生不同的结果。大多数命令式语言，包括 C、C++ 和 Java，都使用惰性求值。

对于函数式编程语言，求值顺序无关紧要，因此语言不必预定义顺序。结果，并行计算成为可能。例如，多处理器计算机可以在两个步骤中求值函数 (if a b c)：(1) 同时求值 a、b 和 c；(2) 根据 a 的结果从 b 或 c 中选择结果。另一方面，多处理器计算机无法加快命令式语言中 (if a b c) 的求值。它必须分三个步骤求值该函数：(1) 求值 a；(2) 根据 a 的结果选择求值 b 或 c；(3) 求值 b 或 c。

例如，假设过程 a、b 和 c 各需要一小时来计算。急切求值可以在一小时内并行计算 a、b 和 c，而惰性求值不能并行求值过程。计算 a 需要一小时。根据 a 的结果（真或假），如果 a 为真，则再花一小时计算 b；如果 a 为假，则再花一小时计算 c。

## 4.4 基本 Scheme 数据类型和函数

本节介绍基本数据类型和原始 Scheme 函数。可用的原始函数取决于编程环境及其版本。我们的讨论主要基于 DrRacket 环境。本节列出的并非所有函数都会在此解释。其中一些函数将在后面的章节中解释，届时我们将使用这些函数来定义更复杂的函数。

数据类型由值的范围和在这些值上定义的操作来定义。基本 Scheme 数据类型包括数字、布尔值、字符、字符串、符号、对和列表。本小节将简要介绍这些数据类型以及在这些数据类型上定义的基本操作。

### 4.4.1 数字类型

不同编程语言中有不同类型的数字，例如 long、short、integer、float 和 double。Scheme 有一种包含所有这些类型的数字类型。例如，您可以在数字类型中使用所有这些数字 2、-5、1.03、2/5、2.5e3。因为数字在内部表示为列表，而不是存储在“内存位置”中，所以理论上数字的大小没有限制。例如，当我们计算 100! 或 (factorial 100) 等非常大的数字时，不会发生溢出。在数字类型中，我们仍然可以区分整数和实数。数字类型上定义的一组不完整的操作列于表 4.2 中。

| 访问器函数 | 含义 | 谓词函数 | 含义 |
|---|---|---|---|
| (+ <num> ... <num>) | 加法 | (number? <num>) | 它是数字吗？ |
| (- <num> ... <num>) | 减法 | (integer? <num>) | 它是整数吗？ |
| (* <num> ... <num>) | 乘法 | (real? <num>) | 它是实数吗？ |
| (/ <num> ... <num>) | 除法 | (negative? <num>) | 它是负数吗？ |
| (- <number>) | 取负 | (positive? <num>) | 它是正数吗？ |
| (add1 <num>) | 加一 | (even? <num>) | 它是偶数吗？ |
| (sub1 <num>) | 减一 | (odd? <num>) | 它是奇数吗？ |
| (quotient <int> <int>) | 商 | (zero? <num>) | 它是零吗？ |
| (remainder <int> <int>) | 余数 | (= <num> ... <num>) | 它们相等吗？ |
| (round <num>) | 四舍五入到最接近 | | |
| (truncate <num>) | 整数部分 | | |
| (abs <num>) | 绝对值 | | |
| (sqrt <num>) | 平方根 | | |
| (expt x y) | 返回 x^y | | |
| (max <num> ... <num>) | 最大值 | | |
| (min <num> ... <num>) | 最小值 | | |
| (random <int>) | 0 与 <int> 之间的随机数 | | |

表 4.2. 数字类型上定义的操作。

### 4.4.2 布尔值

布尔值是一种简单类型，有两个可能的值：#t（真）或 #f（假）。布尔类型上定义的一组不完整的操作列于表 4.3 中。

| 访问器函数 | 含义 | 谓词函数 | 含义 |
|---|---|---|---|
| (and <expr> ... <expr>) | 逻辑与 | (eq? <bool> <bool>) | 它们相等吗？ |
| (or <expr> ... <expr>) | 逻辑或 | 示例： | 示例： |
| (not <expr>) | 逻辑非 | (define x #t) | (define x #t) |
| | | (define y #f) | (define y #f) |
| | | (eq? x y) | (eq? x y) |

表 4.3. 布尔类型上定义的操作。

布尔类型变量可用于条件语句，例如

```
(if c a b)
```

在条件形式中，如果 c 的值为 #t，则该形式返回 a，否则返回 b。例如，

```
(if (= x 0) (+ a1 a2) (- b1 b2))
```

如果 (= x 0) 为真，则条件形式将求值 (+ a1 a2)，否则将求值 (- b1 b2)。

另一种条件形式是多重条件形式 cond：

```
(cond (c1 e1) (c2 e2) ... (cn en) (else ex))
```

在这种形式中，条件 c1、c2、...、cn 将按顺序求值。当 ci（i = 1, 2, ..., n）求值为 #t 时，将求值相应的表达式 ei。如果所有 c1、c2、...、cn 都求值为 #f，则将执行 else 部分中的表达式 ex。如果缺少 else 部分，则不会采取任何操作。

以下示例定义了一个将数字等级转换为符号等级的过程。

```
(define grade (lambda (n)
  (cond ((>= n 90) 'a)
        ((>= n 80) 'b)
        ((>= n 70) 'c)
        ((>= n 60) 'd)
        (else 'f)
  )
))
(grade 89)  ; procedure call, will return b
(grade 55)  ; procedure call, will return f
```

### 4.4.3 字符

字符类型的数据值是 ASCII 字符集。ASCII 字符的完整集合列于附录 C 中。字符类型上定义的一组不完整的操作列于表 4.4 中。两个字符之间的比较基于它们在 ASCII 表中的整数值。

为了将字符与其他类型（例如数字、符号或字符串）的其他类似值区分开来，我们使用 #\f 表示字符 f，#\A 表示大写 A，#\b 表示小写 b，#\space 表示空格字符。

| 访问器函数 | 含义 | 谓词函数 | 含义 |
|---|---|---|---|
| (char->integer <char>) | 转换为 int | (char? <expr>) | 它是字符吗？ |
| (integer->char <int>) | 转换为 char | (char-alphabetic? <expr>) | 它是字母吗？ |
| | | (char=? <char1> <char2>) | 它们相等吗？ |
| | | (char<? <char1> <char2>) | char1 < char2 吗？ |
| | | (char>? <char1> <char2>) | char1 > char2 吗？ |
| | | (char-ci=? <char1> <char2>) | 不区分大小写的比较 |

根据 ASCII 表，我们可以找到字符的整数值，或找到给定整数对应的字符：

```
(char->integer #\A)  ; will return 65
(char->integer #\C)  ; will return 67
(char->integer #\5)  ; will return 53
(integer->char 97)   ; will return #\a
(integer->char 36)   ; will return #\$
(integer->char 57)   ; will return #\9
```

字符之间的比较也基于它们的整数值。例如：

```
(char<? #\A #\a)  ;will return #t because 65 < 97
(char>? #\$ #\9)  ;will return #f because 57 > 36
```





### 4.4.4 字符串

字符串是一对双引号内的字符序列。例如，“hello world”是长度为11的字符串（字符串中有11个字符）。字符串类型上定义的一组不完整的操作如表4.5所示。

字符串可以被索引，字符串的第一个字符（最左侧）的索引为0。因此，以下两种形式

```
(string-ref "hello world" 0)
(string-ref "hello world" 6)
```

将分别返回字符#\h和#\w。

| 访问函数 | 含义 | 谓词函数 | 含义 |
|---|---|---|---|
| `(char->string <char>)` | 将字符转换为字符串 | `(string? <str>)` | 是否为字符串？ |
| `(string->symbol <str>)` | 将字符串转换为符号 | `(string=? <str1> <str2>)` | 它们是否相等？ |
| `(symbol->string <sym>)` | 将符号转换为字符串 | | |
| `(string->number <str>)` | 将字符串转换为数字 | | |
| `(number->string <num>)` | 将数字转换为字符串 | `(string-ci=? <str1> <str2>)` | 它们是否不区分大小写地相等？ |
| `(string-length <str>)` | 获取字符串长度 | | |
| `(string-append <str1> <str2>)` | 连接两个字符串 | | |
| `(string-ref <str> <i>)` | 获取位置i处的字符 | | |
| `(substring <str> <i> <j>)` | 获取i和j之间的子串 | | |

### 4.4.5 符号

符号是以单引号开头的名称（例如，'James和'2t3w是符号）。与字符串不同，符号不能包含空格。空格标志着符号的结束。数字、布尔值、字符和字符串的字面值不能是符号。加在它们前面的引号将被简单地忽略。例如，('+ 2 4)与(+ 2 4)相同，将返回6；(string-length '"hello")与(string-length "hello")相同，将返回5。符号类型上定义的一组不完整的操作如表4.6所示。

| 访问函数 | 含义 | 谓词函数 | 含义 |
|---|---|---|---|
| `(quote x)` | 与'x相同 | `(symbol? <sym>)` | 是否为符号？ |
| `(string->symbol <str>)` | 将字符串转换为符号 | `(eq? <s1> <s2>)` | 两个符号是否相等？ |
| `(symbol->string <sym>)` | 将符号转换为字符串 | | |

请注意，符号不区分大小写；也就是说，'A和'a被视为相同的符号。因此，形式(eq? 'ABC 'abc)将返回true。

### 4.4.6 对子

对子是Scheme中的一种结构化数据类型。对子表示为'(x . y)，其中x和y可以是任何数据类型的任何字面值。

对子类型上定义的一组不完整的操作如表4.7所示。

| 访问函数 | 含义 | 谓词函数 | 含义 |
|---|---|---|---|
| `(cons <expr1> <expr2>)` | 形成一个新对子 | `(pair? <expr>)` | 是否为对子？ |
| `(car <pair>)` | 返回第一个元素 | `(equal? <pair1> <pair2>)` | 它们是否相等？ |
| `(cdr <pair>)` | 返回第二个元素 | | |

表4.7. 对子类型上定义的操作。

缩写car和cdr最初分别表示“寄存器地址部分的内容”和“寄存器递减部分的内容”，它们是IBM 704机器中寄存器的第一部分和第二部分。

以下代码片段说明了基于对子的函数及其返回值：

```
(cons 1 2)        ; will return a pair (1 . 2)
(cons 4 8)        ; will return a pair (4 . 8)
(cons 1 (cons 4 8)) ; will return a pair (1 . (4 . 8))
(car '(4 . 8))    ; will return the first element that is 4
(cdr '(4 . 8))    ; will return the second element that is 8
(car cdr '(1 . (4 . 8))) ; will return 4
(pair? '(4 . 8 . 9)) ; will return #t (true)
```

在代码片段中，我们看到了像'(1 . (4 . 8))和'((4 . 8) . 9)这样的嵌套对子。事实上，我们可以嵌套任意层级的对子来产生非常复杂的结构。例如，以下两种形式：

```
(cons (cons 2 (cons 8 7)) (cons 4 8))
(cons 12 (cons 2 (cons (cons 4 (cons 3 7)))))
```

将产生以下对子：

```
((2 . (8 . 7)) . (4 . 8))
(12 . (2 . (8 . (4 . (3 . 7)))))
```

为了减少嵌套对子复杂的外观，Scheme允许我们应用以下**对子简化规则**来简化对子的表示法：

如果点右侧的项目是一个对子，则可以省略点及其右侧的左括号。在删除左括号后，必须删除相应的右括号。

例如，在以下对子中：

```
((2 . (8 . 7)) . (4 . 8))
(12 . (2 . (8 . (4 . (3 . 7)))))
```

根据规则可以删除的点和括号已加下划线。删除后，对子变为：

```
((2 8 . 7) 4 . 8)
(12 2 8 4 3 . 7)
```

DrRacket对任何对子输出都使用简化的对子表示法。但是，在程序中使用对子时，您可以使用简化的对子表示法或完整的对子表示法。

### 4.4.7 列表

虽然对子能够表示数据集合，但列表（几乎是对子的特例）在许多情况下会更方便。

使用BNF表示法，列表可以递归定义如下：

```
<list> := null | '()
<list> := (cons x <list>), where x can be any Scheme form.
```

递归定义从空列表的定义开始，空列表可以表示为null或'()。递归部分基于现有列表定义一个新列表；(cons x <list>)产生一个新列表，其中运算符cons与用于产生新对子的运算符相同，x可以是任何Scheme形式。由于列表（除了空列表'()）是由对子构造运算符cons构建的，因此所有列表（除了空列表'()）实际上都是对子。

基于列表的定义，我们可以创建以下列表：

```
'()    ; is a list. It is the empty list.
(cons 4 '())    ; returns list (4 . ())
(cons 7 '(4 . ()))    ; returns list (7 . (4 . ())) = (7 4 . ())
(cons 9 '(7 4 . ()))    ; returns list (9 . (7 4 . ())) = (9 7 4 . ())
```

根据对子表示的简化规则，对子(7 . (4 . ()))可以简化为(7 4 . ())，对子(9 . (7 4 . ()))可以简化为(9 7 4 . '())。现在问题是，我们能否将对子(4 . ())简化为对子(4)？根据对子简化规则，答案是“不”，因为空列表根本不是对子。但是，我们可以引入另一个列表简化规则来简化列表表示法：

在列表中，如果点的右侧是一个空列表，则可以省略点以及表示空列表的一对括号。

通过应用此列表简化规则，列表(4 . ())简化为(4)，(7 4 . ())简化为(7 4)，(9 7 4 . ())简化为(9 7 4)。

列表类型上定义的一组不完整的操作如表4.8所示。

| 访问函数 | 含义 | 谓词函数 | 含义 |
|---|---|---|---|
| `(cons <expr> <lst>)` | 形成一个新对子 | `(list? <expr>)` | 是否为列表？ |
| `(car <lst>)` | 返回第一个元素 | `(null? <lst>)` | 列表是否为空？ |
| `(cdr <lst>)` | 返回删除第一个元素后的剩余列表 | `(member x <lst>)` | x是否为列表的成员？ |
| `(list <expr> ... <expr>)` | 返回(<expr> ... <expr>) | | |
| `(append <lst1> <lst2>)` | 将两个列表追加为一个 | `(equal? <lst1> <lst2>)` | 它们是否相等？ |
| `(length <lst>)` | 返回列表的长度 | | |
| `(lst-ref <lst> <p>)` | 返回位置p处的元素 | | |
| `(lst-tail <lst> <k>)` | 返回删除前k个元素后的列表 | | |

表4.8. 列表类型上定义的操作。

成员函数(member x <list>)如果x不是列表的成员，将返回false。如果x是lst的成员，它将返回从lst中找到的第一个x开始的子列表。这类似于C语言，其中0为false，任何非零数字都被视为true。我们可以定义一个只返回true或false的成员函数，如以下代码所示：

```
(define (member? element lst)
  (cond ((null? lst) #f)
        ((equal? element (car lst)) #t)
        (else (member? element (cdr lst)))))
```

### 4.4.8 引号的应用

我们已经看到，我们在符号、对子和列表中使用引号，例如：

```
(symbol->string 'James) ; the symbol must be quoted
(cdr (car '((2 . 4) . 5))) ; the pair must be quoted at the outermost level
(cons '(2 (5 . 6) 9) '(3 7)) ; the list must be quoted at the outermost level
```

很明显，我们需要引用符号。但是，理解为什么以及何时需要引用对子和列表并不那么直接。如上例所示，我们只引用对子或列表的最外层。我们也可以引用对子或列表内部的对子或列表吗？首先考察以下示例：

```
(cdr (car '((2 . 4) . 5))) ; only quote the outermost level
(cdr (car '((2 . 4) . 5))) ; quote the inner pair too
```

这些形式之间有什么区别？要了解区别，我们必须理解Scheme形式的求值方式。Scheme使用前缀表示法。每个要求值的形式都以左括号开头。第一个元素，即紧跟在左括号后面的元素，始终是运算符。运算符将与运算符表中存储的运算符进行比较。当找到匹配项时，Scheme将执行为该运算符定义的操作。

列表和对子也以左括号开头。为了让语言知道列表和对子不是要求值的形式，并且它们的第一个元素不应被视为运算符，我们在左括号之前使用引号。当Scheme看到引号和左括号时，它知道该括号不



启动一个表单，但反而开始了一对或一个列表。Scheme 将查找相应的右括号以识别对或列表的结束。显然，字面量列表或对中不会有任何运算符。因此，无需在列表或对内引用任何列表或对。如果在列表或对内引用列表或对，某些 Scheme 版本会报告错误。DrRacket 会将引号字符 ' 视为一个独立元素，因此

```
(cdr (car '((2 . 4) . 5)))
(car (car '((2 . 4) . 5)))
```

将返回相当意外的结果：

```
(2 . 4)
quote
```

根据正交性规则，如果允许引用对和列表的字面量，则应允许引用其他类型的字面量。Scheme 确实允许引用任何类型的字面量。例如，你可以写 5（引用数字字面量）、#t（引用布尔字面量）、"hello"（引用字符串字面量）。在这些情况下，Scheme 将简单地忽略引号。注意，任何类型的字面量值都不能是符号！

最后，我们考虑另一个示例。

```
(member 'jim '(3 5 5 Hi 'jim (5 9) "Hello"))
```

操作及其参数看起来很好。第一个参数是一个符号。第二个参数是一个包含相同符号的列表，因此我们期望成员操作返回 ("jim (5 9) "Hello") 或 true。对吗？但是，当我们执行该操作时，它返回 false。为什么？原因是我们不应该在列表内引用任何内容。如果这样做，引号符号将被视为符号的一部分，而不是符号的指示符。你可以尝试以下表单并查看将返回什么。

```
(member 'jim '(3 5 5 Hi 'jim (5 9) "Hello"))
-> ("jim '(3 5 5 Hi 'jim (5 9) "Hello") or true
(member 'jim '(3 5 5 Hi jim (5 9) "Hello"))
-> ("jim '(3 5 5 Hi jim (5 9) "Hello") or true
```

注意上面代码的第一行中，''jim 是两个单引号（撇号），而不是双引号。

总结一下，什么可以或必须引用？什么可以或不应该引用？

- 你可以引用一个名称以使其成为符号。
- 必须在最外层引用对和列表字面量，以将其与待求值的表单区分开来。
- 不得引用对、列表或对或列表内的任何内容。
- 不得引用你希望求值的表单。如果引用一个表单，该表单将简单地变成一个列表。第一个位置的运算符将被视为列表的第一个元素。
- 你可以引用数字、字符串和布尔字面量，但这没有区别。因此，不要引用它们。

### 4.4.9 过程定义和过程类型

过程是用户定义的函数，用于扩展语言系统中预定义的原语。过程集合可以被视为形成一种特殊的数据类型：过程类型。过程类型的数据值是所有可能的过程。在过程类型上定义的操作是高阶函数。高阶函数，或高阶过程，是可以将另一个过程的操作作为其参数的过程。请注意，接受另一个过程的返回值的过程不是高阶过程。在函数式编程语言中，函数（过程）是一等公民。过程可以放在期望值的任何位置，并且过程的返回值将被用作期望的值。因此，Scheme 中每个带有参数的过程都可以接受另一个过程的返回值。高阶过程必须将另一个过程的操作作为参数。高阶过程将在本章后面讨论。

过程定义的语法图如图 4.4 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_270_0.png)

图 4.4. 过程定义的语法图。

使用该语法，我们可以按如下方式定义过程：

```
(define maximum (lambda (x y)
(if (> x y)
x
y)
))
```

该定义使用两个关键字：define 和 lambda。有一种简化定义仅使用一个关键字。替代过程定义的语法图如图 4.5 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_270_1.png)

图 4.5. 简化过程定义的语法图。

使用简化定义，maximum 过程可以定义为：

```
(define (maximum x y)
(if (> x y)
x
y)
)
```

在文本中，我们将交替使用这两种定义过程的方式。

### 4.4.10 输入/输出和非函数式特性

Scheme 具有简单的输入和输出机制。(read) 表单将等待键盘输入并返回输入值。输入的值将被解释为符号。你可以根据需要将符号转换为其他类型。

输出可以通过以下任一表单完成：

```scheme
(display 3)
(write 3)
(print 3)
```

这些表单都不会换行打印。你可以使用 (newline) 切换到新行。

以下 Scheme 程序读取一个符号，将其转换为字符串，在末尾追加一个空格，读取另一个符号，将其转换为字符串，并将其追加到第一个字符串。最后，显示带有空格的字符串。

```scheme
(display
  (string-append
    (string-append (symbol->string (read)) " ")
    (symbol->string (read)))
)
```

以下是一个使用输入和输出的更复杂示例。在此示例中，我们实现了在 C/C++ 中实现的菜单函数和分支函数。

菜单函数从键盘获取输入，并将输入的选择与现有选项进行比较。如果找到匹配项，程序将分支到相应的函数。

```scheme
(define menu (lambda () ; no parameter
  (begin
    (newline) (newline) ; print two newlines
    (display "enter your selection") (newline)
    (display "i: insert a new entry") (newline)
    (display "s: search an entry") (newline)
    (display "d: delete an entry") (newline)
    (display "p: print all entries") (newline)
    (display "q: quit") (newline)
    (let ((c (read))) ; read a symbol from keyboard and assign it to c
      (if (eq? c 'q)
        (display "END.")
        (begin
          (branching c) ; call branching below
          (menu) ; recursive call to itself
        )
      )
    )
  )
))
```

```scheme
(define branching (lambda (sel)
  (begin
    (cond
      ((eq? sel 'i) (display "inserted ..."))
      ((eq? sel 's) (display "searched ..."))
      ((eq? sel 'd) (display "deleted ..."))
      ((eq? sel 'p) (display "printed ..."))
      (else (display "invalid input ...")))
    ))
  (menu)
)
```

程序中有几个我们尚未讨论的表单：

```
(let ((name value))
  body
)
```

let 表单将值赋给名称，然后执行代码的主体部分。let 表单将在后面详细讨论。

在 (menu) 过程中，(menu) 本身被调用。调用自身的过程是 **递归过程**。循环是命令式语言的特性。函数式编程语言主要使用递归来实现循环的功能。本章余下部分将讨论更多递归过程。

现在我们将讨论程序中的一些非函数式特性。表单

```
(begin
form1
...
formn
)
```

允许按顺序执行一系列独立的表单。顺序执行确实是命令式编程范式的特性。如你所见，Scheme 确实具有一些使编程更容易的命令式特性。

另一个命令式特性是表单 (display x) 不返回值。例如，如果你执行：

```
(+ (display 5) 7)
```

并期望该表单返回 12，你将收到错误消息：

```
Error: addition expects type <number> as 1st argument
```

原因是 (display 5) 仅在屏幕上打印 5，但不返回任何值。

然而，我们可以定义一个执行输出并返回值的函数，如以下过程定义所示：

```
(define writeln (lambda(x)
  (begin
    (display x)
    (newline)
```



```
x
)
)
```

例如，如果我们调用过程：

```
((+ (writeln 5) 4)
```

它将打印 5，然后将值 5 传递给下一个表单，该表单将其与 4 相加并返回 9。

请注意，在 writeln 过程的实现中，我们使用了由 (begin ...) 表单引用的顺序执行的非函数特性。

## 4.5 Lambda-演算

λ-演算（lambda-calculus）是 Alonzo Church 于 1934 年设计的一种形式数学系统，用于研究通用计算模型、函数、函数应用和递归。它影响了许多计算系统和编程语言，尤其是函数式编程语言。Lisp 是第一种基于 λ-演算的编程语言。Scheme（Lisp 的一种方言）、Haskell、Miranda、SML 和 ML 是基于该数学系统的较新的函数式编程语言。

λ-演算与图灵机类似。然而，λ-演算更易于理解，也更简单易用。图灵机可以被视为基于最简单 1 位计算机架构的最基本汇编语言，而 λ-演算是一种超高级语言，可以方便地学习并应用于解决各种复杂问题。

在本节中，我们将简要讨论 λ-演算的结构（词法、语法和语义），以便更好地理解基于 λ-演算的 Scheme 编程语言。你很快就会看到，Scheme 语言严格基于 λ-演算。如果你了解 λ-演算，你就知道如何编写 Scheme 程序。

### 4.5.1 Lambda-表达式

λ-演算的结构简短而简单。在词法层面，只有三个词法单元：λ、括号 "(" 和 ")"，以及一个无限的变量（名称）列表，例如 a、b、a1、a2、…… 等等。

在语法层面，λ-表达式是词法单元和变量的有限组合。使用 BNF 表示法，简化的 λ-表达式可以定义为

```
λ-expression ::= <constant> | <variable> | <expression>
| λ<variable>( <λ-expression>)
| ( <λ-expression><λ-expression>)
```

在定义中，常量是任何数据类型的值。变量（标识符）和表达式的定义在第 1 章中已讨论。根据定义，以下表达式是 λ-表达式：

```
5 ; a constant is a λ-expression
x ; a variable is a λ-expression
x+y ; an expression is a λ-expression
λx(x+y) ; λ<variable>(< λ-expression>) is a λ-expression
```

```
λx(x+y) 5 ; (<λ-expression><λ-expression>) is a λ-expression
```

### 4.5.2 λ-过程和参数作用域

λ-表达式 <λ-变量><λ-表达式> 之一称为 λ-过程。以 λ 前缀的变量称为过程的参数，紧随参数之后的 λ-表达式称为过程的体。参数的作用域是 λ-过程的体。例如，如果我们有一个 λ-表达式

```
λx(x+y) (x+3)
```

λx 中参数 x 的作用域仅在体 (x+y) 中。它不涵盖 (x+3) 中的 x。

如果 λ-表达式中变量 x 的出现位于 λx 中某个参数的作用域内，则该出现是绑定的。如果 λ-表达式中变量 x 的出现不位于 λx 中某个参数的作用域内，则该出现是自由的。参数 x 的出现将绑定其作用域内所有自由的 x 出现。

给定以下 λ-表达式

```
λx(+ ( / λx(* x 2) 8 λx(- x 1) 5) (* λx(+ x 2) 3 x)) 7
```

λ-表达式中包含多少个 λ-过程？不同参数的作用域是什么？

每个 λx 对应一个 λ-过程，因此，该 λ-表达式包含四个 λ-过程。每个参数的作用域在以下表达式中下划线标出：

```
λx(+ ( / λx(* x 2) 8 λx(- x 1) 5) (* λx(+ x 2) 3 x)) 7
```

在下一小节中，我们将讨论归约规则，这些规则将此类复杂表达式求值为简单值，即表达式的返回值。

### 4.5.3 归约规则

求值 λ-表达式的过程称为归约。我们将简要讨论三种将 λ-表达式转换为更简单 λ-表达式的归约规则。它们是 alpha（α）归约、beta（β）归约和 eta（η）归约。反复应用这些归约规则将 λ-表达式转换为简单值，即表达式的返回值。归约规则定义了 λ-演算的语义。

- (1) Alpha（α）归约

```
λx(E) ↔ λy([y/x]E)
```

α-归约规则指出，对于带有参数 x 的 λ-表达式，我们可以用 y 替换参数 x 及其作用域中所有 x 的出现。

α-归约规则允许我们为方便起见自由选择和更改参数名称。

例如，在以下表达式中，不同参数具有相同的名称。

```
λx(+ ( / λx(* x 2) 8 λx(- x 1) 5) (* λx(+ x 2) 3 x)) 7
```

尽管该表达式对求值计算机来说并不歧义，但如果我们为不同参数选择不同名称，人类理解起来会更容易。因此，我们可以应用 α-归约规则来重命名 λ-表达式中的参数，如下所示：

```
λx1(+ ( / λx2(* x2 2) 8 λx3(- x3 1) 5) (* λx4(+ x4 2) 3 x1)) 7
```

- (2) Beta（β）归约

```
λx(E1) E2 <-> [E2/x]E1
```

β-归约规则指出，如果我们用 λ-表达式 E2 替换 E1 中所有 x 的出现，则可以移除 E1 的参数 x。λ-表达式 E2 称为 λ-过程 λx(E1) 的实参。

β-归约规则定义了如何在 λ-过程中执行参数传递，以减少包含 λ-操作的 λ-表达式的复杂性。

现在我们可以反复将 β-归约规则应用于以下 λ-表达式：

```
λx1(+ (/ λx2(* x2 2) 8 λx3(- x3 1) 5) (* λx4(+ x4 2) 3 x1))
```

假设我们使用惰性求值，即从最外层开始（下划线部分）。因此，第一步是将实参 7 替换为 x1，得到以下简化的 λ-表达式：

```
(+ (/ λx2(* x2 2) 8 λx3(- x3 1) 5) (* λx4(+ x4 2) 3 7))
```

然后，三个 λ-过程位于同一层级，我们分别将它们的实参替换为各自的参数：

```
=> (+ (/ (* 8 2) λx3(- x3 1) 5) (* λx4(+ x4 2) 3 7))
=> (+ (/ (* 8 2) (- 5 1)) (* λx4(+ x4 2) 3 7))
=> (+ (/ (* 8 2) (- 5 1)) (* (+ 3 2) 7))
=> (+ (/ 16 4) (* 5 7))
=> (+ 4 35)
=> 39
```

完成参数传递后，λ-表达式已变成一个简单的数学表达式，可以轻松求值为 39。

- (3) Eta（η）归约

```
λx(E) <-> E, if x does not appear in E.
```

例如，假设我们有一个 λ-表达式：

```
λx1(* λx2(+ x2 2) 3)
```

如果参数 x1 在 x1 的作用域内的 λ-表达式中未出现，则可以根据 η-归约移除 λx1。换句话说，η-归约表示，如果过程中未使用某个参数，则应将其从参数列表中移除。

实际上，在 beta 归约中我们已隐式应用了 η-归约：在将实参替换为参数 x 后，表达式中不再出现 x，因此移除了 λx。

## 4.6 定义你的 Scheme 过程和宏

现在我们回到 Scheme。在本节中，我们将讨论过程的定义、参数的作用域以及全局和局部变量。我们还将讨论与过程相关的宏。

### 4.6.1 未命名过程

学习了 λ-表达式后，编写 Scheme 过程并理解过程如何求值就很容易了。考虑以下 λ-表达式：

```
λx.(+ (/ λx(* x 2) 8 λx(- x 1) 5) (* λx(+ x 2) 3 x)) 7
```

要编写与该表达式等价的 Scheme 过程，我们只需使用 Scheme 关键字 "lambda" 替换 "λ" 并添加必要的括号。因此，我们有

```
lambda x (+(/ lambda x (* x 2) 8 lambda x (- x 1) 5) (* lambda x (+ x 2) 3 x)) 7
```

添加必要的括号后，我们得到一个正确的 Scheme 过程，其求值结果为 39。

```
((lambda (x)
  (+ (/ ((lambda (x)(* x 2)) 8)
      ((lambda (x)(- x 1)) 5))
    (* ((lambda (x)(+ x 2)) 3) x)
   )
  7)
 )
```

上述代码中有四个过程。它们都没有命名。这种过程称为未命名过程。

### 4.6.2 命名过程

未命名过程的问题是我们无法多次调用过程以获得代码复用的优势。将一个过程嵌入另一个过程可能会影响代码的可读性。解决这些问题的方法是为过程命名并使用名称来调用过程。命名过程是通过使用关键字 "define" 将未命名过程与名称关联来定义的。使用命名过程，我们可以将代码重写如下：

```
(define foo1 (lambda (x) (* x 2)))
(define foo2 (lambda (x)(- x 1)))
(define foo3 (lambda (x)(+ x 2)))
(define bar (lambda (x)
  (+ (/ (foo1 8) (foo2 5))
     (* foo3 3) x))
 )
(bar 7)
```

### 4.6.3 变量和过程的作用域

在 Scheme 中，由关键字 "define" 定义的任何名称都是全局的。例如，

```
(define size 100)
(define foo (lambda (x) (* x 2)))
(define bar (lambda (x) ( ... )))
(define writeln (lambda (x) ( ... )))
```





全局名称可以在整个程序中访问。例如，全局变量 `size` 的值可以在任何其他过程中使用。请注意，虽然我们称 `size` 为变量，但它不是可以重新赋值的内存位置。它实际上是一个我们可以使用但不能更改的命名值。

正如我们所见，过程的参数是局部的。其作用域仅限于过程体内。例如，三个过程 `foo`、`bar` 和 `writeln` 使用相同的参数名，但它们具有不同的作用域，因此不会导致名称冲突。现在的问题是，我们能定义局部变量吗？

Scheme 提供了 **let-form** 来满足局部变量的需求。let-form 的语法图如图 4.6 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_277_0.png)

let-form 由一组 `<name><form>` 对和一个体部分组成。在每对中，`name` 与 form 关联。体是任意 form。例如：

```
(let ((a 3) (b 4)) (+ (* a a) (* 2 a b) (* b b)))
```

在这个 let-form 中，`a` 与 3 关联，`b` 与 4 关联。体是以下 form：

```
(+ (* a a) (* 2 a b) (* b b))
```

let-form 定义的名称称为 **局部变量**。let-form 中局部变量的作用域仅限于 form 的体部分。这与命令式语言不同，命令式语言中变量的作用域从声明到块结束。我们可以通过下面的示例看到区别。

```
(let ((x 5)
      (y (* x 4)))
  (+ x y)
)
```

该 form 的返回值是什么？它不是 25，而是以下错误：

```
reference to undefined identifier: x
```

问题出在第二个局部变量上，我们试图将 `y` 与 `(* x 4)` 关联。然而，`x` 的作用域并不从声明（关联）开始。其作用域仅在 let-form 的体部分中。因此，它是未定义的。

为了迎合某些命令式程序员的期望，某些 Scheme 版本添加了 let*-form，以允许局部变量的作用域从其关联开始。因此，

```
(let* ((x 5)
      (y (* x 4)))
  (+ x y)
)
```

将返回 25，正如命令式程序员所期望的那样。

为了构建更大的程序，Scheme 程序可以划分为模块，并进一步限制模块内全局变量和过程的作用域。可以使用 **export** form 使名称在模块外可见。以下示例展示了 Scheme 模块的定义和 export form：

```
(module module-name
  (export name1 name3 name5 ... namen) ; names visible outside the module
  (define name1 value1)              ; define a global variable
  (define name2 (lambda (x) ...))    ; define a global procedure
  (define name3 ...)
  ...
)
```

在模块定义中，名称 name1、name3、name5、... 可在模块外访问，而名称 name2、name4、... 不可在模块外访问。

现在考虑一个由多个模块组成的安全电子邮件系统。在加密模块中，只有过程 string-encryption 被导出并可从外部访问。

```
(module encryption
  (export string-encryption)         ; outside accessible
  (define character-rotation (lambda (ch)
  (define character-encryption (lambda (ch) (...)))
  (define string-encryption (lambda (str) (...)))
  (define encryption-helper (...))
  (... )
)
```

然后，在另一个模块（例如 secure-email）中，可以调用 string-encryption，如下所示：

```
(module secure-email
  (define load_file (lambda (str filename) (...)
  (string-encryption (load_file (str filetext)))
  ...
)
```

### 4.6.4 Let-form 与无名过程

Let-form 和无名过程实际上是等价的：它们可以相互转换。let-form 的一般格式是

```
(let
  ((name1 value1)
   (name2 value2)
   ...
   (namen valuen))
  body
)
```

它可以机械地翻译为无名过程：

```
((lambda (name1 name2 ... namen)
  body)
 value1 value2 ... valuen)
```

例如，let-form

```
(let
  ((a 3)
   (b 4))
  (+ (* a a) (* 2 a b) (* b b)))
```

可以翻译为以下无名过程：

```
((lambda (a b)
  (+ (* a a) (* 2 a b) (* b b)))
3 4
)
```

现在我们来检查作用域不正确的 let-form

```
(let
  ((x 5)
   (y (* x 4)))
  (+ x y)
)
```

如果我们将其翻译为无名过程，则得到

```
((lambda (x y)
  (+ x y)
)
5 (* x 4) ; this x is unbound
)
```

从无名过程中，我们可以更清楚地看到参数 (* x 4) 中的变量 x 未被初始化。

### 4.6.5 宏

Scheme 中的宏是一种基于模式的替换过程。它以一种展开的方式替换任何与模式匹配的代码（实现）。它将代码部分替换为模式中与之匹配的部分。Scheme 中的宏与 C 和 C++ 等其他编程语言中的宏具有类似的含义。宏引入名称替换，而不是控制流更改。

Scheme 宏的定义与过程的定义类似。你只需要将关键字 define 更改为关键字 define-macro。

以下定义定义了一个计算数字立方（三次方）的宏：

```
(define-macro cube (lambda (x) (* x x x)))
```

如果通过 (cube 5) 调用宏，它将返回 125。它看起来宏的工作方式与过程完全相同。

现在考虑以下程序中同一宏的另一种用法：

```
(define i 5)
; to be replaced by (* 'i 'i 'i)
(cube i)
```

如果 `cube` 被定义为过程，代码应该可以正常工作。然而，`cube` 被定义为宏。当我们执行代码时，会出现以下错误消息：

```
expects type <number> as 1st argument, given: i;
```

要理解此错误发生的原因，我们需要回顾宏的概念：名称替换而不是控制流更改。在调用 `(cube i)` 之前，调用已被宏定义的体替换；因此，我们实际执行的是：

```
(* 'i 'i 'i)
```

系统足够智能，会将第一个名称视为运算符，因此不将其视为符号。因此，宏试图做的是相乘三个符号。

为什么调用 `(cube 5)` 可以工作？该调用将被替换为

```
(* '5 '5 '5)
```

由于数字不能是符号，它们将被求值为数字。因此，该 form 与以下内容相同：

```
(* 5 5 5)
```

为了使你的宏也适用于命名值，你可以在定义中使用 list 函数。

```
(define-macro cube (lambda (x) (list * x x x)))
```

使用此定义，`(cube i)` 将被替换为

```
(list '* 'i 'i)
```

它生成一个列表 `(* i i i)`。由于 `i` 已被定义为 5，`(* i i i)` 将求值为 125。

类似于 C++ 泛型类中的模式设计，某些 Scheme 实现（如 DrRacket Scheme）也允许基于设计模式的宏，其中定义了一个通用代码模式，通用模式可以被具体代码替换。例如，以下 Scheme 代码定义了一个模式 `(_ x ...)`，该模式被具体代码 `(+ x ...)` 替换，其中通用运算符被加法运算符 `+` 替换：

```
(define-syntax addition
  (syntax-rules ()
    ((_ x ...)
     (+ x ...))))
(addition 1 2 3 4) ; Call the macro-based procedure definition
> 10
```

通过将通用运算符替换为乘法运算符 `*`，相同的设计模式可用于不同的操作：

```
(define-syntax product
  (syntax-rules ()
    ((_ x ...)
     (* x ...))))
(product 1 2 3 4) ; Call the macro-based procedure definition
> 24
```

### 4.6.6 比较命令式和函数式编程范式

在介绍了基本的函数式编程概念后，我们将再次使用示例来比较和对比命令式和函数式编程范式。

在本示例中，我们设计车辆的防抱死制动系统（ABS）。ABS 示例的要求和规格如下：

- 要求：
  - 获得最大制动效果
- 规格：
  - 定义（或测量）车轮直径；
  - 测量每秒车轮转数 rps；
  - 计算车轮速度 wv；
  - 测量车身速度 bv；
  - 错误检测和操作：
    - 如果 (bv > wv)，减少制动力
    - 否则如果 (bv < wv)，减少加速力
    - 否则 "无操作"

以下代码是使用模块化设计的 C++ 实现，即我们尝试将执行连贯任务的相关代码放入模块或函数中。

```
#include <iostream>
using namespace std;
const float mile_inch = 63360.0; // inches per mile
const float pi = 3.1416;
float wheel_diameter = 15; // inches
float wheel_sensor() {
float rps;
cout << "get rotations per second: " << endl;
cin >> rps;
return rps;
}
float wheel_velocity(float rps) {
float wv;
wv = (pi * wheel_diameter * rps * 3600)/mile_inch;
return wv;
}
float body_velocity() {
float bv;
cout << "get miles per hour: " << endl;
cin >> bv;
return bv;
}
void error_detection(float wv, float bv) {
if (abs(bv - wv) < 0.01) // 0.01 is the tolerance
cout << "no action" << endl;
else
```





```cpp
if (bv > wv)
    cout << "reduce brake force!" << endl;
else
    cout << "reduce acceleration force!" << endl;
}
void start_engine () {
    float rps, wv, bv;
    rps = wheel_sensor();
    wv = wheel_velocity(rps);
    bv = body_velocity();
    error_detection (wv, bv);
}
void main() {
    start_engine();
}
```

使用模块化设计可以构建非常相似的 Scheme 程序。对于每个 C++ 函数，我们定义一个全局过程。

```scheme
(define mile-inch 63360.0)
(define pi 3.1416)
(define wheel-diameter 15) ; inches
(define wheel-sensor (lambda ()
    (begin (display "get rotations per second: ")
        (read))))
(define wheel-velocity (lambda (rps) ; miles per hour
    (/ (* pi wheel-diameter rps 3600) mile-inch))
(define body-velocity (lambda ()
    (begin (display "get miles per hour: ")
        (read)))
(define error-detection (lambda (bv wv)
    (if (< (abs (- bv wv)) 0.01) ; 0.01 is the tolerance
        (write "no action")
        (if (> bv wv)
            (write "reduce brake force!")
            (write "reduce acceleration force!"))))
(define start-engine (lambda ()
    (error-detection (wheel-velocity (wheel-sensor))
        (body-velocity))))
(define main (lambda ()
    (start-engine)))
(main)
```

仔细审视并比较两种实现，我们得出以下观察。两个程序都由函数（过程）组成。程序和函数的组织方式尽可能相同。然而，这两个程序仍然非常不同：

- Scheme 程序不允许使用变量，且无需声明名称。
- 所有 Scheme 过程都必须返回一个值，而 C++ 函数可以返回也可以不返回值。
- C++ 函数的返回值必须存储在临时变量中，而 Scheme 过程可以直接放置在需要返回值的位置。例如，在这两个程序的“启动引擎”函数中可以清楚地看出这一差异。
- Scheme 程序比 C++ 程序紧凑得多。

上面的 Scheme 程序使用了全局过程，尽管这些过程实际上是局部的。在下面的程序中，四个过程 wheel-sensor、wheel-velocity、body-velocity 和 error-detection 被定义为 let 形式中的局部过程。

```scheme
(define start-engine (lambda ()
(let (
(wheel-sensor (lambda ()
(begin (display "get rotations per second: ")
(read) ))
(wheel-velocity (lambda (rps) ; miles per hour
(let ( (pi 3.1416)
(mile-inch 63360)
(wheel-diameter 15))
(/ (* pi wheel-diameter rps 3600) mile-inch))))
(body-velocity (lambda ()
(begin (display "get miles per hour: ")
(read) ))
(error-detection (lambda (bv wv)
(if (< (abs (- bv wv)) 0.01)
(write "no action")
(if (> bv wv)
(write "reduce brake force!")
(write "reduce acceleration force!")))))
)
(error-detection (wheel-velocity (wheel-sensor))
(body-velocity) )))
(define main (lambda ()
(start-engine)))
(main)
```

## 4.7 递归过程

本节延续了第 2 章中关于此主题的讨论，并使用更多示例来说明理解和编写递归过程的“绝妙四步”抽象方法：

- 1. 制定大小为 n 的问题；
- 2. 找到停止条件和相应的返回值；
- 3. 选择 m 并制定大小为 m 的问题；以及
- 4. 从大小为 m 的问题的假设解构造大小为 n 的问题的解。

在继续本节之前，请先阅读第 2.7 节。“绝妙四步”抽象方法是通用的。它可以应用于不同的编程范式。在本节中，我们使用汉诺塔问题来说明函数式编程范式中的“绝妙四步”抽象方法。

### 1. 制定大小为 n 的问题

我们可以简单地将大小为 n 的问题表述为 hanoi(n) 或前缀表示法中的 (hanoi n)。我们也可以将问题表述为 (hanoitowers n left center right)，允许用户为柱子命名。该函数返回值的解是打印指令（步骤），将 n 个盘子从左柱移动到右柱，使用中心柱作为辅助。

### 2. 找到停止条件和相应的返回值

停止条件是 n = 1。在这种情况下，大小为 1 的问题是 (hanoitowers 1 left center right)，解或返回值是“将盘子从左柱移动到右柱”。

### 3. 选择 m 并制定大小为 m 的问题

由于我们一次只能移动一个盘子，显然在一次迭代中只能将大小减少 1。由于问题中有多个参数，我们有多个大小为 (n–1) 的问题。如第 2.7 节所述，我们需要以下两个大小为 (n–1) 的问题：

- (1) 将 n–1 个盘子从左柱移动到中心柱，使用右柱作为辅助：
  - hanoitowers(n–1, left, right, center)
- (2) 将 n–1 个盘子从中心柱移动到右柱，使用左柱作为辅助：
  - hanoitowers(n–1, center, left, right)

### 4. 构造大小为 n 的问题的解

使用大小为 (n–1) 的问题的解来构造大小为 n 的问题的解。

图 4.7 左侧的文本展示了我们如何基于大小为 (n–1) 和大小为 1 的问题的解来构造大小为 n 的问题的解，即，

```
hanoitowers(n–1, left, right, center)   // move n–1 disks left -> center
hanoitowers(1, left, center, right)     // move 1 disk left -> right
hanoitowers(n–1, center, left, right)   // move n–1 disks center -> right
```

换句话说，大小为 n 的问题的解是：(1) 将 n–1 个盘子从左柱移动到中心柱。我们简单地假设可以做到，因为这是一个大小为 (n–1) 的问题。(2) 将剩余的盘子从左柱移动到右柱。(3) 将 n–1 个盘子从中心柱移动到右柱。

基于讨论，我们可以直接得到解决汉诺塔问题的 Scheme 程序，如下所示。在程序中，我们定义了一个单参数过程 (hanoi n) 作为更简单的用户界面。带有更多参数的过程作为辅助过程给出。

```scheme
(define hanoi (lambda (n) ; define a simpler human-interface
  (hanoitowers n "Left" "Center" "Right")
))
```

```scheme
(define hanoitowers (lambda (n source spare destination)
  (if (= n 1)
      ; stopping condition
      (begin
        (display "move top from ") ; output at stopping condition
        (display source)
        (display " to ")
        (display destination)
        (newline))
      (begin
        ; from size-(n-1) to size-n problem
        (hanoitowers (- n 1) source destination spare)
        (hanoitowers 1 source spare destination)
        (hanoitowers (- n 1) spare source destination))))
```

如果我们调用过程 (hanoi 3)，将得到以下输出，描述如何解决大小为 3 的汉诺塔问题。

```
move top from Left to Right
move top from Left to Center
move top from Right to Center
move top from Left to Right
move top from Center to Left
move top from Center to Right
move top from Left to Right
```

从示例中可以看出，递归过程最重要的思想是：我们简单地假设已经拥有大小为 (n-1) 问题的解，而不需要求解它。为什么有效？因为递归机制实际上会从大小为 1 向上求解问题；也就是说，它会先求解大小为 1 的问题，然后利用大小为 1 的问题的解来构造大小为 2 的问题的解，以此类推。既然我们已经给出了大小为 1 的问题的解，并定义了如何从大小为 (n-1) 找到大小为 n 的问题的解，那么我们基本上已经给出了所有大小问题的解！

## 4.8 在数据类型上定义递归过程

在本节中，我们继续研究递归。我们讨论操作数字、字符、字符串、对和列表的递归过程。本节的目的有两个：理解递归并熟悉 Scheme 中的数据类型。在讨论中，我们可能会也可能不会明确提及编写递归过程的四个步骤。然而，如果你仍然不完全理解编写递归过程的思想，应该仔细阅读这些示例，并尝试识别四个步骤以及过程中的特定于应用程序的部分。

### 4.8.1 数字操作

我们将研究几个操作十进制和二进制数字的递归过程。





#### (1) 加法与乘法

我们从几个简单的过程定义开始。我们首先定义一个 add 过程，用于将两个数相加。

```scheme
(define Add (lambda (x y)
        (+ x y)
        )
)
```

然后，我们编写一个递归过程，基于数学公式 n² = 1 + 3 + ... + 2n - 1，通过一系列加法来计算平方。该过程可以接受正数和负数作为输入。

```scheme
(define Square1 (lambda (x) ; Solution 1
  (if (= x 0)
      0
      (Add (Square1 (- (abs x) 1)) (Add (- (abs x) 1) (abs x)))))
(define Square2 (lambda (x) ; Solution 2
  (if (= x 0)
      0
      (if (< x 0)
          (Square2 (- x))
          (Add (Square2 (- x 1)) (Add (- x 1) x)))))
(define square3 (lambda (x) ; Solution 3
  (square-helper x x))
(define square-helper (lambda (x n)
  (if (= n 0)
      0
      (if (< x 0)
          (square-helper (- x) (- n))
          (Add (square-helper x (- n 1)) x))))
```

所有三种解法都使用递归。请识别这三个过程中所使用的精妙方法的四个步骤。

#### (2) 十进制转二进制

如何将十进制数转换为二进制数？常用的一种算法如图 4.7 所示。我们将十进制数除以 2，并不断将商除以 2，直到商变为 0。每一步除法的余数组成了与该十进制数等价的二进制数。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_287_0.png)

#### 图 4.7. 将十进制数转换为二进制数。

遵循相同的算法，我们可以设计一个 Scheme 程序，将列表格式的十进制数（例如，354 的列表格式为 (3 5 4)）转换为等价的列表格式二进制数。

```scheme
(define dtob (lambda (n)
  (if (= n 0)                   ; stopping conditions
      (list 0)                 ; return value at stopping
      (append (dtob (quotient n 2)) ; size-m problem and from
              (list (remainder n 2)) ; size-m to size-n solution
      )
  )
))
```

过程调用 (dtob 19) 的输出为

```
(0 1 0 0 1 1)
```

停止条件是 n = 0，相应的返回值是列表 (0)，因为十进制数 0 对应的二进制数也是 0。大小为 n 的问题是 (dtob n)，大小为 m 的问题是 (dtob (quotient n 2))，其中 m = (quotient n 2)，因为 n/2 的商小于 n，因此问题的规模最终将减少到停止条件。

构建大小为 n 的问题的解，是通过将 n/2 的当前余数追加到大小为 (n-1) 问题的解中来完成的：

```
(append (dtob (quotient n 2))) (list (remainder n 2)))
```

#### (3) 二进制加法

如何算术地加两个二进制数？我们使用的算法如图 4.8 所示。我们从右向左相加。如果某位的加法结果大于或等于 2，则会产生进位。最终结果可能比要相加的两个数多一位。

以下 Scheme 程序模拟了加法过程。该程序由多个过程组成，所有过程都是递归的。

```scheme
(define binaryadd (lambda(L1 L2)
  (let ((len1 (length L1)) (len2 (length L2)))
    (if (> len1 len2)
        (binaryadd L2 L1)
        (if (< len1 len2)
        (binaryadd (append '(0) L1) L2)
        (recursiveAdd (append '(0) L1) (append '(0) L2) 0
        ))))
(define recursiveAdd (lambda (L1 L2 carry)
  (if (null? L1)
  '()
  (let ((t (+ (tail L1) (tail L2) carry)))
  (append (recursiveAdd (rmtail L1)
  (rmtail L2)
  (quotient t 2))
  (list (remainder t 2)))))
  ))))
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_288_0.png)

#### 图 4.8. 加两个二进制数。

在主过程中，即首先被调用的过程中，我们首先定义两个局部变量 len1 和 len2，分别表示列表格式的两个二进制数的长度。该过程正在处理的大小为 n 的问题是 (binaryadd L1 L2)，其中 n 是绝对值 |length(L1) - length(L2))|。当 len1=len2 或 n=0 时，过程退出递归调用（停止条件）。如果 len1>len2，我们递归调用 (binaryadd L1 L2)，这意味着我们交换 L1 和 L2 的位置。换句话说，我们总是将较短的数作为第一个参数。如果 len1<len2，我们递归调用 (binaryadd (append '(0) L1) L2)，这意味着我们在较短数的左侧添加一个 0，试图使两个要相加的数长度相同。我们不断添加 0，直到两个数在列表格式中长度相同。

当 len1=len2 时，我们退出主过程并调用 recursiveAdd 过程。我们在两个数的左侧各添加一个 0，以处理加法结果多出一位的情况。同样，recursiveAdd 过程是递归的。recursiveAdd 正在处理的大小为 n 的问题是 (recursiveAdd L1, L2, carry)，其中 n 是列表 L1 和 L2 的长度。当列表变为空或长度变为 0 时，过程停止。大小为 (n-1) 的问题是 (recursiveAdd (rmtail L1) (rmtail L2) (quotient t 2))，其中 (rmtail L) 返回去掉 L 最后一个元素的列表，或移除 L 的最后一个元素。因此，问题的规模（列表长度）变为 n-1。在程序中，三个二进制位的加法在局部变量 t 的定义中完成：(let ((t (+ (tail L1) (tail L2) carry))) ...)，其中，过程 (tail L) 返回列表 L 的最后一个元素。

(rmtail L) 和 (tail L) 的实现未在此给出。你需要作为练习完成这些递归过程。这些过程将是递归的，你可以遵循四步抽象方法来实现它们。

#### (4) 补码

我们可以通过使用二进制数的反码并在末尾（最低有效位）加一来获得其补码。加法是算术加法，可能会向高位产生进位。我们可以使用刚才定义的 `binaryadd` 过程来实现此目的。反码可以通过反转每个位来获得。同样，我们假设处理的二进制数均为列表格式。

```scheme
(define twoscomplement (lambda (x)
  (binaryadd '(1) (onescomplement x))
  ))
```

```scheme
(define onescomplement (lambda (x)
  (if (null? x)
    '()
    (if (= (car x) 0)
      (cons 1 (onescomplement (cdr x)))
      (cons 0 (onescomplement (cdr x)))))))
```

过程 `onescomplement` 是递归的。停止条件是列表为空。相应的返回值是空列表 '()。大小为 n 的问题是 `(onescomplement x)`，其中 `x` 是一个包含 `n` 个元素的列表。大小为 (n-1) 的问题是 `(onescomplement (cdr x))`，其中 `(cdr x)` 是一个包含 `n-1` 个元素的列表。

### 4.8.2 字符与字符串操作

在第 2 章中，我们编写了一个 C 程序来加密字符串。现在我们使用 Scheme 实现一个类似的字符串加密程序。

假设 `str` 是长度为 `n` 的字符串，我们希望将整数 `k` 加到字符串中每个字符的整数值上。每个字符的整数值在附录 C 的 ASCII 表中给出。

字符串加密的思路如下：

如果 `str` 是空字符串 ""（停止条件），则返回空字符串。没有字符需要加密。

大小为 n 的问题是 `(string-encryption str)`，其中 `str` 有 `n` 个字符。

我们通过从字符串中删除第一个字符，将大小为 n 的问题归约为大小为 (n-1) 的问题。

我们通过加密 `str` 的第一个字符，并将大小为 (n-1) 问题的解追加到加密后的字符上，来构建大小为 n 的问题 `(string-encryption str)` 的解。

在编写主过程 `(string-encryption str)` 之前，我们需要编写几个辅助过程：

- (character-encryption ch) 加密一个字符；
- (string-car s) 返回字符串 `s` 的第一个（最左侧）字符；
- (string-cdr s) 返回移除第一个字符后的 `s` 的子字符串。

包含所有必要过程的 Scheme 程序如下。字符和字符串上的基本操作已在表 4.4 和 4.5 中给出。

```scheme
(define string-encryption (lambda (str key)
  (if (string=? str "") ; stopping condition
```





```
(define string-encryption (lambda (str key)
 (string-append
  (character-encryption (string-car str) key)
  (string-encryption (string-cdr str) key)
 )
))
(define character-encryption (lambda (ch k)
 (string (integer->char (+ (char->integer ch) k))))
))
(define string-car (lambda (s)
 (string-ref s 0) ;return the element at position 0
))
(define string-cdr (lambda (s)
 (substring s 1 (string-length s)) ;return the element at position 0
))
```

要解密字符串，我们可以使用以下解密程序。该程序使用负键值调用加密程序来反转加密。

```
(define string-decryption (lambda (str key)
 (string-encryption str (- key))))
```

我们可以为加密程序添加不同的功能。以下过程生成 3 到 9 之间的随机数，将其用作键来调用 `(string-encryption str key)`，并将键追加到加密字符串的末尾。

```
(define random-encryption (lambda (str)
 (let ((key (+ (random 7) 3)))
  (string-append (string-encryption str key)
   (number->string key))
  )
 ))
```

### 4.8.3 列表操作

列表是函数式编程语言中最重要的数据类型。由于列表由一组元素组成，大多数列表操作都涉及重复或递归。

以下程序计算一组数字列表的总和：

```
(define list-sum (lambda (lst)
 (if (null? lst)
  (display "Error: the list is empty")
  (list-sum-helper lst)
  )
 ))
(define list-sum-helper (lambda (lst)
 (if (null? lst)
 0
 (+ (car lst) (list-sum-helper (cdr lst)))
 )
))
(list-sum '(2 3 4 6)) ; call the procedure. It returns 15.
```

我们将程序分为两个过程。第一个过程检查给定的初始列表是否为空。如果为空，该过程返回错误消息。请注意，如果我们使用空列表调用第二个过程，它将返回 0。此返回值不区分总和是 0 还是列表中没有元素。

第二个过程是递归的。停止条件是“列表为空”。相应的返回值是 0。大小-(n-1) 问题是 (list-sum-helper (cdr lst))，因为 cdr 返回不包含第一个元素的列表。因此，(cdr lst) 的大小比 lst 的大小小 1。大小-n 问题的解构造为 (+ (car lst) (list-sum-helper (cdr lst)))，它将第一个元素与剩余元素的总和相加。

我们讨论的下一个示例是反转列表。大小-n 问题是 (reverse-list lst)。停止条件是空列表，相应的返回值是空列表。为了将大小-n 问题归约为大小-(n-1) 问题，我们使用 (cdr lst) 取出列表的第一个元素。为了从大小-(n-1) 问题构造大小-n 问题的解，我们将 lst 的第一个元素追加到大小-(n-1) 问题解的末尾。因此，我们得到以下程序。

```
(define reverse-list (lambda (lst)
 (if (null? lst)
  '()
  (append (reverse-list (cdr lst)) (list (car lst))))
 ))
```

例如，过程调用 (reverse-list '(1 3 5 7 9)) 将返回：(9 7 5 3 1)。

我们可以定义一些其他列表操作。以下过程返回两个列表的并集：

```
(define tail (lambda (lst)
 (car (reverse-list lst))))
(define rmtail (lambda (lst)
 (reverse-list
  (cdr (reverse-list lst)))))
(define union (lambda (x y)
 (cond ((null? x) y)
  ((member (tail x) y)
   (union (rmtail x) y))
  (else (union (rmtail x) (cons (tail x) y))))))
(union '(1 3 5) '(2 3 4 6))
> (1 5 2 3 4 6)
```

我们使用 tail 和 rmtail 过程来保持合并列表中元素的相同顺序。我们可以在代码中使用 car 和 cdr，而不是 tail 和 rmtail。但是，输出将是 (5 1 2 3 4 6)，而不是 (1 2 3 4 6)。第一个列表的顺序将在结果列表中反转。

以下过程返回两个列表的交集：

```
(define intersection (lambda (x y) ; umbrella to deal with empty list
  (if (null? x) '()
    (intersect-recursive x y))
))
(define intersect-recursive (lambda (x y)
  (if (null? (cdr x)) ; stopping condition
    (if (member (car x) y)
      x ; return value at stopping condition
      '() ; return value at stopping condition
    )
    (if (member (car x) y)
      (cons (car x) (intersect-recursive (cdr x) y))
      (intersect-recursive (cdr x) y)))
))
> (intersection '(1 3 5 6 7) '(2 3 4 6))
> (3 6)
```

该过程遵循精彩四步抽象方法设计。步骤如下：

- 步骤 1：大小-n 问题是 (intersect-recursive (x y))
- 步骤 2：停止条件是 x 只有一个元素，即 (null? (cdr x))。在这种情况下，如果 x 是 y 的成员，则交集为 x，否则为 '()。
- 步骤 3：大小-(n-1) 问题是 (intersect-recursive (cdr x) y)，其中 x 被 (cdr x) 替换，它比 x 少一个元素。
- 步骤 4：从大小-(n-1) 问题的解构造大小-n 问题的解。我们假设大小-(n-1) 问题的解已给出。我们只需要在 (car x) 是 y 的成员时将 (car x) 添加到解中。如果 (car x) 不是 y 的成员，则大小-n 问题的解与大小-(n-1) 问题的解相同。

## 4.9 高阶函数

高阶函数是将另一个函数的操作（而不是返回值）作为参数的函数。所有函数式编程语言都支持高阶函数。有许多不同的高阶函数。我们将讨论定义在列表上的两个最有用的高阶函数：

- 映射：将另一个过程定义的相同操作应用于列表的所有元素；
- 归约：对列表应用操作并生成单个值作为输出。
- 过滤：删除列表中不满足另一个过程定义的谓词的元素。

### 4.9.1 映射

映射的一般形式是

```
(map procedure-name list-parameter)
```

其中 list-parameter 是具有相同类型元素的列表，procedure-name 是任何操作单个参数的过程的名称，该参数的类型与 list-parameter 的元素类型相同。map 过程将在列表的每个元素上调用过程 (procedure-name list-element)，并返回由这些过程调用的返回值组成的列表。例如，如果我们在整数上定义一个 foo 过程并在 map 过程中应用该过程：

```
(define foo (lambda (x) (+ (* x x ) x)))
(map foo '(3 6 9 12 15 18))
```

map 过程将在列表 (3 6 9 12 15 18) 的每个元素上应用 foo，因此，map 过程将返回

```
(*3+3 6*6+6 9*9+9 12*12+12 15*15+15 18*18+18)
= (12 42 90 156 240 342)
```

我们还可以将 foo 的主体嵌入到 map 过程中以实现相同的功能：

```
(map (lambda (x) (+ (* x x ) x))'(3 6 9 12 15 18))
```

现在我们将使用 map 过程重新实现我们之前编写的一些过程，其中相同的操作应用于列表的每个元素。

首先，研究一下反码。相同的操作，即反转操作，应用于列表的每个元素。因此，我们可以先定义一个位反转过程，然后将该过程应用于列表。

```
(define bitinvert (lambda(x) (if (= x 0) 1 0)))
(define onescomplement (lambda (x)
(map bitinvert x)
))
```

接下来，考虑字符串加密，其中将一个整数添加到字符串中的每个字符。由于 map 过程仅适用于列表，我们需要将字符串转换为列表。以下是程序：

```
(define character-encryption (lambda (ch)
 (integer->char (+ (char->integer ch) 5)) ; key = 5
))
(define string-encryption (lambda (func str)
 (list->string (map func (string->list str))))
```

当我们调用第二个函数并将第一个函数 character-encryption 用作参数时：

```
> (string-encryption character-encryption "Hello World")
```

该函数将应用于列表的每个元素。返回值是：“Mjqqt% Btwqi.”

请注意，字符串首先被转换为列表以使用高阶 map 函数。返回的列表被转换回字符串。





从这两个示例可以看出，之前的实现是递归的，涉及操作的重复。使用 map 高阶函数，不需要递归。原因是递归被嵌入到 map 函数中，因此对 map 高阶函数的用户是透明的。如果我们查看 map 的实现，将会看到递归。

```scheme
(define mapl (lambda (procedure-name list-parameter)
  (if (null? list-parameter)
      '()
      (cons (procedure-name (car list-parameter))
            (mapl procedure-name (cdr list-parameter))))
))
```

从这个程序可以看出，procedure-name 是 mapl 过程的一个普通参数。然而，在程序体中，procedure-name 被直接放在左括号之后的第一个位置，这里期望的是一个运算符。因此，参数 procedure-name 被视为一个运算符。这实际上引入了一种新的参数传递类型，称为按名调用（call-by-name）。与按值调用（call-by-value）或按别名调用（call-by-alias）不同，按名调用不传递变量的值或地址。它传递名称本身。

现在，我们将字符串加密过程扩展到更复杂的情况。我们将从键盘读取密钥，并且只加密字母字符和数字。我们不加密所有其他字符，例如空格和特殊字符。我们假设密钥值将在 1 到 4 的范围内。我们首先给出普通递归版本如下。

```scheme
;Encryption procedure using recursion
(define encrypt (lambda (str)
                  (recursive-encrypt str 0 (string-length str) (read)))
(define recursive-encrypt
  (lambda (str pos len key)
    (if (>= pos len)
        ""
        (string-append
         (encrypt-char (string-ref str pos) key)
         (recursive-encrypt str (+ 1 pos) len key))))
(define encrypt-char
  (lambda (c key) (encrypt-rotate c key))
)
(define encrypt-rotate
  (lambda (c key)
    (if (or (char-alphabetic? c)
            (and (> (char->integer c) 47) (< (char->integer c) 58)))
        (string (integer->char (+ (char->integer c) key)))
        (string c))))
```

在该过程中，我们检查 ASCII 码值来确定字符是否为数字。我们也可以为此目的定义一个谓词 (digit? c)。

接下来，我们给出解密过程，用于解密使用上述过程加密的字符串。解密过程将具有不同的解密数据范围，即加密范围加上密钥值，因为加密过程已将密钥添加到加密值中。

```scheme
;Decryption procedure using recursion
(define decrypt (lambda (str)
  (recursive-decrypt str 0 (string-length str) (read)))
(define recursive-decrypt (lambda (str pos len key)
  (if (>= pos len)
      ""
      (string-append
       (decrypt-char (string-ref str pos) key)
       (recursive-decrypt str (+ 1 pos) len key))))
(define decrypt-char (lambda (c key)
  (decrypt-rotate c key))
)
(define decrypt-rotate (lambda (c key)
  (if (or (char-alphabetic? (integer->char (- (char->integer c) key)))
          (and (> (char->integer c) (+ 47 key))
               (< (char->integer c) (+ 58 key))))
      (string->char (- (char->integer c) key))
      (string c))
))
; Testing:
(encrypt "Hello CSE240!") ; Enter key = 4
(decrypt "Lipps GWI684!")
(encrypt "Hello CSE598?")
(decrypt "Lipps GWI9=?<")
```

现在，我们展示相同过程的高阶函数版本，其中递归部分被嵌入到 map 过程中。首先我们给出加密部分。

```scheme
;Encryption procedure using map
(define key (read))
(define encrypt (lambda (str)
  (list->string (map encrypt-char (string->list str))))
)
(define encrypt-char (lambda (c)
  (if (or (char-alphabetic? c)
      (and (> (char->integer c) 47) (< (char->integer c) 58)))
  (encrypt-rotate c)
  c)
))
(define encrypt-rotate (lambda (c)
  (integer->char (+ (char->integer c) key)))
```

解密过程的高阶函数版本如下。

```scheme
; Decryption procedure using map
(define decrypt (lambda (str)
  (list->string (map decrypt-char (string->list str))))
)
(define decrypt-char (lambda (c)
  (if (or (char-alphabetic? c)
      (and (> (char->integer c) 47) (< (char->integer c) 58)))
  (decrypt-rotate c)
  c)
))
(define decrypt-rotate
  (lambda (c)
    (integer->char (- (char->integer c) key)))
)
; Testing
; Enter key = 4
(encrypt "Hello CSE240!")
(decrypt "Lipps GWI684!")
(encrypt "Hello CSE598?")
(decrypt "Lipps GWI9E<?")
```

映射是高阶函数的一个示例。你可以基于将操作应用于列表元素的思想设计不同的高阶函数。例如，你可以设计一个 (deep-map proc a-list)，其中列表包含子列表，例如 '(1 3 (4 (2 2) 5) ((6 7)))。你也可以设计一个 map2 函数，它可以对数字列表求和，例如：
(map2 + '(3 4 5) '(4 5 6) '(5 6 7)) ; 返回值：(12 15 18)

### 4.9.2 归约

映射允许我们同时将相同的操作应用于许多数据点。归约允许将并行映射操作的多个结果合并为单个结果。如果没有归约函数，我们需要编写递归程序来执行此类操作，例如，

```scheme
(sum-list '(12 33 564 122 12 1 4))
(define sum-list (lambda (x)
  (if (null? x)
      0
      (+ (car x) (sum-list (cdr x))))))
```

归约函数提供了一种通用的方法来处理所有这些函数，通过计算一个依赖于列表所有成员的函数。与映射类似，其思想是将运算符（函数）作为参数传递给归约函数。归约函数（reduce）的定义如下：

```scheme
(define reduce
  (lambda (op base x) ;passing by name
    (if (null? x)
        base
        (op (car x) (reduce op base (cdr x))))))
```

在上述定义中，我们使用了参数 base，因为不同的函数需要不同的基数（例如，求和需要 0 作为基数，求积需要 1 作为基数）。定义了高阶归约函数后，我们可以将其应用于不同的运算符。例如，

- 求和：(reduce + 0 '(2 4 6 8 10)) => 30
- 乘积：(reduce * 1 '(2 4 6 8 10)) => 3840
- 平均值：(/ (reduce + 0 '(2 4 6 8 10)) (length '(2 4 6 8 10))) => 5

映射和归约通常一起用于解决大型问题。例如，Google 在其搜索引擎中使用 MapReduce 技术来执行并行搜索。要搜索的 Web 域被划分为许多子域。相同的搜索操作被映射到每个子域。然后将所有子域的搜索结果归约为单个列表作为最终搜索结果。

### 4.9.3 过滤

过滤过程或过滤器是与映射过程类似的高阶函数。它将另一个过程应用于列表的所有成员：

```scheme
(define filter-procedure list-parameter)
```

区别在于，这里作为 filter 参数的过程是一个谓词，它返回 true 或 false。如果谓词 (procedure-name list-element) 返回 true，则该元素将保留在过滤过程要返回的结果列表中。如果谓词 (procedure-name list-element) 返回 false，则该元素将从结果列表中删除。

例如，

```scheme
(filter (lambda (x) (> x 200)) '(50 300 500 65 800))
```

将返回

![](img/2d62ff58ee858b9744f03ead2bbceaf2_297_0.png)

这是过滤过程中的列表的子列表，其中所有小于或等于 200 的元素都被移除了。与 map 过程类似，过滤过程中的谓词过程可以单独定义。

```scheme
(define largerthan200? (lambda (x) (> x 200)))
(filter largerthan200? '(50 300 500 65 800))
```

过滤过程也可以应用于带有列表的子结构。例如，如果我们有如下定义的 (class-name class-size) 对列表：

```scheme
(define class-list
  '(("CSE100" . 100) ("CSE200" . 80) ("CSE240" . 100) ("CSE310" . 70)
    ("CSE330" . 75) ("CSE310" . 65) ("CSE420" . 50)))
(define large-class? (lambda (x) (>= (cdr x) 80)))
(define find-large-class? (lambda (alist)
  (filter large-class? alist)))
```





如果我们调用使用过滤过程的过程，将返回以下子列表：

```
(( "CSE100" . 100) ("CSE200" . 80) ("CSE240" . 100))
```

过滤过程在当前的 DrRacket 版本中未实现。我们可以将其定义为用户过程，如下所示：

```
(define filter (lambda (predicate-name alist)
  (if (null? alist)
      '()
      (if (predicate-name (car alist))
          (cons (car alist) (filter predicate-name (cdr alist)))
          (filter predicate-name (cdr alist))))))
```

可以看出，过滤过程是一个递归过程。停止条件是“如果列表为空”，该条件下的返回值是空列表。规模为 (n-1) 的问题是移除第一个元素时的问题。为了构建规模为 n 的解，我们使用谓词过程来测试列表的当前元素。如果谓词过程的返回值为真，我们通过对元素和规模为 (n-1) 问题的解执行 cons 操作，将元素包含在结果列表中。否则，规模为 n 问题的解就是规模为 (n-1) 问题的解：当前元素只是不包含在规模为 n 问题的构建中。

上面定义的 map 和 filter 过程适用于普通列表。它们不适用于包含子列表的列表。但是，我们可以修改 map 和 filter 的定义，使它们能够深入子列表并将运算符应用于子列表的所有元素。这些高阶函数称为 deep-filter 和 deep-map。

```
(define deep-filter (lambda (pred arg-list)
  (if (null? arg-list)
      '()
      (if (pair? arg-list)
          (if (not (pair? (car arg-list)))
              (if (pred (car arg-list))
                  (cons (car arg-list) (deep-filter pred (cdr arg-list)))
                  (deep-filter pred (cdr arg-list)))
              (cons (deep-filter pred (car arg-list))
                    (deep-filter pred (cdr arg-list))))))))
```

此过程的关键是检查 arg-list 是否为一对。如果是，我们将进一步检查第一个元素是否为一对。如果不是，我们将检查其值是否满足谓词。如果不满足，它将不会被包含在结果列表中。如果元素是一对，那么，我们将递归地将 deep-filter 过程应用于该对的第一个元素和第二个元素。请注意，除了空列表之外，所有列表都是一对。

例如，如果我们测试以下调用：

```
(deep-filter (lambda (x) (> x 100))
  '(200 100 (220 50 120) 200 19 300 100 (90 2 900) (20)))
```

输出将为：
(200 220 120 200 300 (900) ())

其中，结果列表中移除了小于或等于 100 的元素。同样，可以定义 deep-map。

#### 4.9.4 查询语言中过滤的应用

过滤在许多场景中被广泛用于移除不需要的数据。这在数据挖掘、数据库和 Web 应用程序中尤为重要。下面的 C# 代码示例说明了对数据库源的典型查询：

```
class program {
    static void Main() {
        Book[] Books = new Book[] {
            new Book (bookid = 1, title = "Programming",
            isbn = "0-7575-0367", price = 69.99),
            new Book (bookid = 3, title = "OS",
            isbn = "6-5432-123-0", price = 57.77),
            new Book (bookid = 4, title = "Computing",
            isbn = "0-321-52403-9", price = 94.91),
            new Book (bookid = 5, title = "XML",
            isbn = "0-201-77168-3", price = 74.21),
        };
        var myQuery =
            from b in Books
            where b.price < 80
            orderby b.title
            select b;
        foreach (Book item in myQuery)
            Console.WriteLine("Title = {0}, Price = {1}",
            item.title, item.price);
    }
}
```

在此示例中，查询部分“from-where-orderby-select”采用带有过滤的函数式风格。子句“where b.price < 80”定义了过滤谓词，并将该谓词应用于图书的每个元素。还使用了其他函数式编程特性。在以下代码片段中，给出了一个简单的查询，返回所有下过介于 100 和 1000 之间订单的客户。

```
static void CalcNoLet() { // Without using let
    var q =
        from c in AllCustomers
        where SumOrders(c) < 1000 && SumOrders(c) > 100
        select c;
    int count = q.Count();
}
```

在代码中，函数 SumOrders 被调用两次并执行两次。如果我们使用 let-form 将结果与局部名称 expense 关联，则无需执行两次计算。

```
static void CalcWithLet() { // Using let
    var q = from c in AllCustomers
            let expense = SumOrders(c)
            where expense < 1000 && expense > 100
            select c;
    int count = q.Count();
}
```

## 4.10 总结

在本章中，我们学习了函数式编程语言的主要特性以及编写函数式程序的重要技术，包括

- 前缀表示法；
- 数据类型以及针对数据类型的预定义 Scheme 函数；
- λ-演算的语法和语义，以及 λ-演算与 Scheme 编程语言之间的关系；
- 函数式编程语言的重要编程结构：命名过程、未命名过程、let-form 全局和局部变量，以及未命名过程与 let-form 之间的转换；
- 编写带有多个过程的 Scheme 程序；
- 递归原理，以及编写递归过程的技术；
- 可用以更简单方式解决递归问题的高阶函数。

## 4.11 作业、编程练习和项目

1. 选择题。每个问题只能选择一个答案。如果多个答案均可接受，请选择最佳答案。

1.1 在 Scheme 中，原语 `(char? #\A)` 将返回

- [ ] #t
- [ ] #f
- [ ] A
- [ ] 错误消息

1.2 `(member 2 '(3 4 2 1))` 将返回

- [ ] #f
- [ ] (3 5 2 9)
- [ ] (4 2 1)
- [ ] (2 1)

1.3 `(caddr '(2 4 6 8 10))` 将返回

- [ ] (6 8 10)
- [ ] (6)
- [ ] 6
- [ ] 错误消息

1.4 就执行时间而言，检查列表 L 是否为空的最有效方法是

- [ ] (NULL? L)
- [ ] (= (length L) 0)
- [ ] (< (length L) 1)
- [ ] (= L 0)

1.5 以下哪种形式是未命名过程？

- [ ] (+ z 3)
- [ ] ((lambda (z) (+ z 3)) 4)
- [ ] (define foo (lambda (z) (+ z 3)))
- [ ] (define bar 25)
- [ ] 以上都不是

1.6 急切求值会

- [ ] 首先求所有参数。
- [ ] 仅在必要时求一个参数。
- [ ] 不求任何参数。
- [ ] 先求最外层。

1.7 惰性求值会

- [ ] 首先求所有参数。
- [ ] 仅在必要时求一个参数。
- [ ] 不求任何参数。
- [ ] 先求最内层。

1.8 在命令式编程语言中，不同的求值顺序（急切或惰性）

- [ ] 可能产生不同结果。
- [ ] 总是产生不同结果。
- [ ] 从不产生不同结果。
- [ ] 以上都不正确。

1.9 在函数式编程语言中，不同的求值顺序（急切或惰性）

- [ ] 可能产生不同结果。
- [ ] 总是产生不同结果。
- [ ] 从不产生不同结果。
- [ ] 以上都不正确。

1.10 Scheme 中的每个 let-form 都可以转换为

- [ ] 一个未命名过程。
- [ ] 一个命名过程。
- [ ] 一个局部变量列表。
- [ ] 一个全局变量列表。

1.11 假设有 `(define x '(5))` 和 `(define y '(8 9))`。哪个操作会返回列表 `(5 8 9)`？

- [ ] (cons x y)
- [ ] (list x y)
- [ ] (append x y)
- [ ] 以上都不是

1.12 以下哪项不是 Scheme 对（pair）？

- [ ] '()
- [ ] '(x . y)
- [ ] '(x)
- [ ] '(())

1.13 以下形式的返回值是什么？
`(filter (lambda (x) (> x 20)) '(10 30 15 10 80))`

- [ ] (30 80)
- [ ] (10 15 10)
- [ ] (10 15)
- [ ] (10 10 15)

1.14 deep-filter 可用于列表

- [ ] 是普通列表。
- [ ] 包含非数值。
- [ ] 包含子列表。
- [ ] 不是一对。

1.15 以下形式的返回值是什么？
`(map (lambda (x) (+ x 10)) '(10 30 15))`

- [ ] 20
- [ ] 40
- [ ] 25
- [ ] (20 40 25)

1.16 在 Scheme 中，空列表是

- [ ] 一个对。
- [ ] 不是一个对。
- [ ] 一个字符串。
- [ ] 0

1.17 以下哪种机制不能用于将值传递给 Scheme 过程？

- [ ] 按值调用
- [ ] 按别名调用
- [ ] 按名称调用
- [ ] 返回值

1.18 过程名称（运算符）是如何传递给过程的？

- [ ] 按值调用
- [ ] 按别名调用
- [ ] 按名称调用
- [ ] 返回值

1.19 如果要从 Scheme 过程返回多个值，以下哪种方法无效？

- [ ] 使用多个 return 语句。
- [ ] 将过程拆分为多个过程
- [ ] 将值放入一对并返回该对
- [ ] 将值放入列表并返回列表

1.20 通常，编写递归过程可以遵循以下步骤：定义规模为 n 的问题，找到基本情况或停止条件的解，然后，找到

- [ ] 规模为 1、2、...、n 的问题的解。
- [ ] 每次迭代递增的循环变量。
- [ ] 规模为 n、n-1、n-2、...、1 的问题的解。
- [ ] 规模为 n-1 的问题的解，最后找到规模为 n 的问题的解。





- [ ] 基于对 size-(n-1) 问题的假设解，求解 size-n 问题的解。

- 2. 命令式和函数式编程范式的主要区别是什么？命令式程序通常如何将值从一个函数传递到另一个函数？函数式程序如何将值从一个函数传递到另一个函数？

- 3. Scheme 程序如何将参数传递给过程？Scheme 是否支持按值调用？Scheme 是否支持按别名调用？

- 4. Scheme 过程和 Scheme 宏有什么区别？编写一个返回数字绝对值的宏。

- 5. 什么是无名过程？为什么需要无名过程？如何定义和调用无名过程？

- 6. λ-演算中的约束变量和自由变量是什么？

- 7. Scheme 中的全局变量和局部变量是什么？

- 8. 什么是急切求值？什么是惰性求值？在类似 Scheme 的函数式编程语言中，求值顺序（急切或惰性）重要吗？在类似 C/C++ 的命令式编程语言中，求值顺序重要吗？假设我们有一台多处理器计算机，可以同时求值 10 个独立操作，且每个算术操作需要一个时间单位。求值以下形式需要多少个时间单位？

```
(+ (+ (- 6 2) (* 5 7)) (* (+ 4 6) (- 5 3)))
```

  - 8.1 如果在类似 C 的命令式语言中对该形式求值？
  - 8.2 如果在 Scheme 中对该形式求值？

- 9. 根据 λ-表达式的 BNF 定义，如果 E1 和 E2 是 λ-表达式，则 E1 E2 也是 λ-表达式。如果 E1、E2 和 E3 是 λ-表达式，E1 E2 E3 也是 λ-表达式吗？我们何时需要形式为 E1 E2 E3 的 λ-表达式？

- 10. 什么是 λ-过程？哪个归约规则求值 λ-过程？

- 11. λ-表达式和 Scheme 形式之间有什么关系？如何将 λ-表达式转换为 Scheme 形式？

- 12. 如何将 let-形式转换为无名过程？如何将无名过程转换为 let-形式？

- 13. 给定 λ-表达式：λx[+ λx[- x 1] 3 (* λx[+ x 2] 3 x)] 9

  - 13.1 通过下划线标出变量及其关联表达式，以指示每个变量的作用域。

  - 13.2 使用 α-转换规则转换表达式，使不同参数具有不同名称。

  - 13.3 使用 β- 和 η-转换规则（采用惰性求值）转换表达式。展示每一步转换。

  - 13.4 给出与该 λ-表达式对应的 Scheme 无名过程。

- 14. 如何引入全局变量/过程？如何定义局部变量/过程？

- 15. Scheme 支持哪些数据结构？

- 16. Scheme 中的字符类型是什么？字符是否被视为只有一个元素的字符串？

- 17. 什么是对？如何表示对？

- 18. 什么是列表？如何表示列表？对是列表吗？列表是对吗？

- 19. 何时需要引用，何时不需要？

- 20. 将以下表达式转换为前缀表示法，并使用 DrRacket 对其求值。

  - 20.1 ((2 + (4 + (6 + (8 + (10 + 12))))))

  - 20.2 (((((2 + 4) + 6) + 8) + 10) + 12)

  - 20.3 (((2 + 4) + (6 + 8)) + (10 + 12))

  - 20.4 (2 + 4 + 6 + 8 + 10 + 12)

  - 20.5 (2 + 4 * 6 * 8 * 10 + 12)

  - 20.6 125^187

  - 20.7 输入两个整数并将它们相加：`(read) + (read)`

  - 20.8 打印 ((2 + 4) + (6 + 8) + (10 + 12))

- 21. 编写 Scheme 程序/形式以执行以下功能。

  - 21.1 找出列表的第二个元素，例如，'(2 4 6 8 10 12)。你的形式应适用于包含两个或更多元素的任何列表。

  - 21.2 找出列表 '(2 4 6 8 10 12) 的最后一个元素。你的形式只需适用于六个元素的列表。

  - 21.3 形式 `(caddddr '(3 1 8 9 2)) 的返回值是什么？是 2 还是 '(2)？

  - 21.4 将两个列表 '(1 2 3 4) 和 '(5 7 9) 合并为单个列表 '(1 2 3 4 5 7 9)。

  - 21.5 获取列表 '(a b x y 10 12) 的长度。

  - 21.6 检查 '(+ 2 4) 是否为符号。

  - 21.7 检查 '+ 是否为列表 '(+ 3 4 6) 的成员。

  - 21.8 检查 "n"、'(+ 3 5) 和 "(* 4 6)" 是否为字符串。

  - 21.9 检查 '(* 3 5)、'(/ 3 7)、(1 2 3 4)、(+ 2 8) " 和 "( 1 2 3)" 是否为字符串。

- 22. 展示形式 (/ (+ 5 4) (- 8 (* 2 3))) 在基于栈而非寄存器的计算机架构（栈机）上是如何执行的。

- 23. 给定以下 Scheme 程序/过程：

```scheme
(define myabs
 (lambda (x)
  (if (negative? x)
   (- x)
   x)
  )
 )
```

- 23.1 该程序做什么？

- 23.2 在 DrRacket 环境中找出 3 个测试用例来测试该程序。

- 24. 给定以下 Scheme 程序：

```scheme
(define foo
 (lambda (n)
  (if (= n 0)
   1
   (* n (foo (- n 1))))
  )
 )
```

- 24.1 该程序做什么？

- 24.2 使用 n = 0、n = 5、n = 150、n = -5 测试该程序。

- 24.3 该程序对某些输入不终止。找出并修复错误，然后重新执行程序。

- 25. 定义一个带有两个参数的 Scheme 过程。

- 25.1 定义过程 (mymax x y)，返回 x 和 y 之间的较大值。

- 25.2 使用输入 (0 0)、(-2 0)、(-2 -2)、(10 0)、(0 12)、(1000 10)、(20 8000) 测试你的程序。

- 25.3 通过反复调用过程 (mymax x y) 找出 (48, 6, 120, 35, 12) 中的最大值。

- 26. 给定以下 Scheme 过程：

```scheme
(define dtod (lambda (N)
 (if (= N 0)
  (list 0)
  (append (dtod (quotient N 10))
   (list (remainder N 10))))
 )
```

- 26.1 该程序做什么？

- 26.2 修改程序以删除输出列表中的前导零。

- 26.3 在 DrRacket 下找出 3 个测试用例来测试该程序。

- 27. 编写一个 Scheme 程序 (dtoh N)，将十进制数转换为其十六进制数字列表，其中必须使用字母 'a' 表示 10，'b' 表示 11，...，'f' 表示 15，例如，

```
(dtoh 18) => (1 a)
(dtoh 26) => (1 a)
(dtoh 225) => (e 1)
```

- 28. 以下 Scheme 过程做什么？

```scheme
(define dtoh (lambda (N)
 (if (= N 0)
  '(0)
  (dtoh0 N)
 )
))
(define dtoh0 (lambda (N)
 (if (= N 0)
  '()
  (append (dtoh0 (quotient N 16))
   (list (remainder N 16)))
 )
))
```

- 29. 编写一个 Scheme 程序，将十进制数转换为列表格式的十进制数。

- 30. 给定 \(\lambda\)-表达式：

\(\lambda(x, y)(+\lambda x[-x 2] 4 (* \lambda x[+ x 2] 3 x) (/ \lambda x[x 2] 4) y) 8 \lambda x(+ x 2) 4\)

- 30.1 通过下划线标出变量及其关联表达式，以指示每个变量的作用域。

- 30.2 使用 \(\alpha\)-转换规则转换表达式，使不同参数具有不同名称。

- 30.3 使用 \(\beta\)- 和 \(\eta\)-转换规则（采用惰性求值）转换表达式。展示每一步转换。

- 30.4 给出与该 \(\lambda\)-表达式对应的 Scheme 程序。程序应仅由无名过程组成。

- 30.5 使用 let-形式而不是无名 Scheme 过程重写 Scheme 程序。

- 31. 编写递归程序以实现 (tail x)：返回列表 x 的最后一个元素。如果 x 为空，程序应返回 "error"。例如，(tail '()) => "error"，(tail '(a 3 b))=>b 和 (tail '(1 2 w 5 7))=>7。你的程序中不得调用 (reverse x) 过程。使用以下过程调用作为测试用例：

```
(tail '())
(tail '(2 3 4 ab 4 5 cd))
(tail '(2 (3 5)))
(tail '(7))
```

提示：要处理空列表，你可以编写一个单独的过程来检查 x 是否为空。如果是，则返回 "error"；否则，调用处理非空列表的过程。

- 32. 编写递归程序以实现 (rmtail x)：删除列表 x 的最后一个元素并返回结果列表。如果初始 x 为空，程序必须返回 "error"。例如，(rmtail '()) => "error"，(rmtail '(a 3 b)) => (a 3) 和 (tail '(1 2 w 5 7)) => (1 2 w 5)。你必须遵循“精彩四步”抽象方法来编写递归程序完成任务。你的程序中不得调用 (reverse x) 过程。使用以下测试用例测试你的程序：

```
(rmtail '())
(rmtail '(2 3 4 ab 4 5 cd))
(rmtail '((2 3 (5))))
(rmtail '(7))
```

- 33. 重复上述问题，但使用 C 或 C++。

- 34. 给定以下 Scheme 程序：

```scheme
(define mymax (lambda (lst)
(if (null? (cdr lst))
(car lst)
(let ((m (mymax (cdr lst))))
(if (> (car lst) m)
(car lst)
m)))))
```

- 34.1 添加一个过程来处理空列表的情况，即，如果给定列表为空，程序应返回 "error: list empty."。

- 34.2 假设使用“精彩四步”抽象方法来解决问题。描述每一步以及每一步获得的解决方案。

- 34.3 比较和对比本程序中使用的算法与下一问题中使用的分治算法。

- 34.4 使用 C 重新实现该程序。比较和对比 C 程序和 Scheme 程序。

- 35. 使用分治算法实现过程 (maxdac lst)，以查找给定列表 lst 中的最大数。分治算法将一个 size-n 问题分为两个半大小的问题，递归地求解每个问题，并合并两个半大小问题的解。

- 35.1 定义两个过程来查找给定列表的前半部分和后半部分：(firsthalf lst) 和 (secondhalf lst)，它们的长度分别为 ⌈n/2⌉（向上取整）和 ⌊n/2⌋（向下取整）。

- 35.2 编写一个封装过程来处理空列表，即，如果列表最初为空，过程应返回 "error: list empty."。

- 35.3 使用分治算法并遵循四个设计步骤来设计 size-n 问题 (maxdac lst) 的解决方案。在每一步中，列表被分为两个长度为 ⌊n/2⌋ 和



\lfloor n/2 \rfloor，分别。你不能调用任何可以查找最大值的库函数。你只能在程序中使用 <, >, <=, >=, 或 = 运算符执行比较操作。

提示：你可以使用 let-form 将前半部分的最大数赋给 m1，将后半部分的最大数赋给 m2，然后在 m1 和 m2 之间选择较大的一个。

### 35.4 使用以下测试用例测试程序：

```scheme
(define lst '(5))
(firsthalf lst)
(secondhalf lst)
(maxdac lst)
(define lst '(5 2 2))
(firsthalf lst)
(secondhalf lst)
(maxdac lst)
(define lst '(2 8 6 5 28 2 9))
(firsthalf lst)
(secondhalf lst)
(maxdac lst)
```

### 36. 计算机系统由硬件和软件组成。通常，在实际制造一块硬件之前，我们会用程序来模拟该硬件，以便验证其正确性并评估其性能。众所周知，所有复杂的硬件组件都可以由图 4.9 中所示的基本门 AND、OR、NOT 和 XOR 实现。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_309_0.png)

图 4.9. 基本门。

#### 36.1 编写四个 Scheme 过程来模拟这四个门。

#### 36.2 定义一个 Scheme 过程 (fulladder x a b) 来模拟图 4.10 中的逻辑。该过程必须返回一个包含两个元素的列表 '(s c)，其中 s 是 a、b 和 x 的和，c 是进位输出。提示：你可以使用两个过程分别产生两个结果，然后编写一个主过程来调用这两个子过程。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_309_1.png)

图 4.10. 全加器的逻辑。

#### 36.3 通过穷举测试验证你的过程。使用所有有效输入来测试该过程。共有八个有效输入：

```
(Fulladder 0 0 0)
(Fulladder 0 0 1)
(Fulladder 0 1 0)
(Fulladder 0 1 1)
(Fulladder 1 0 0)
(Fulladder 1 0 1)
(Fulladder 1 1 0)
(Fulladder 1 1 1)
```

#### 36.4 图 4.11 展示了使用 n 个一位加法器设计的 n 位加法器（图中 n=32）的设计。位 i 的进位输出是位 i+1 的进位输入，其中位 0 的进位输入为 0。编写一个递归过程来实现 n 位加法器，并设计一个测试计划来测试程序。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_310_0.png)

图 4.11. n 位加法器的设计，其中 n=32。

# 第 5 章

# 逻辑编程语言，Prolog

在转向逻辑编程范式之前，我们可以通过在类比中引入逻辑编程来完成第 4 章中讨论的披萨示例。命令式编程可以比作从头开始制作披萨，使用面粉、水、盐、番茄、奶酪和其他配料。你编写步骤（食谱）并按照步骤制作披萨。步骤结束时，你就得到了披萨。面向对象编程使用更大的组件来简化食谱。用披萨类比来说，它使用预制组件，例如预制披萨底和番茄酱。函数式编程可比作点披萨。你不是按照食谱制作披萨，而是描述你希望披萨包含什么。例如，你喜欢薄底披萨，配上蓝奶酪、意大利辣香肠和培根。逻辑编程对披萨的了解要求更少。它允许你描述一系列要求，然后系统搜索满足你要求的解决方案。在披萨类比中，你甚至不需要知道披萨是什么。你可以描述你喜欢吃什么。例如，你可以说你喜欢意面、番茄和蘑菇。然后，服务员可以搜索菜单并找到所有满足你要求的解决方案。取决于你的要求有多准确和严格，你可能会得到许多解决方案、一个解决方案或没有解决方案。

在本章中，我们将使用 Prolog 作为示例来学习逻辑编程语言的主要特性和编程技巧。本章结束时，你应该

- 对逻辑编程范式及其与命令式和函数式编程范式的主要区别有良好的理解；
- 对 Prolog 中的变量及其与命令式和函数式编程语言中变量的区别有良好的理解；
- 能够定义由多个事实和规则组成的数据库；
- 能够编写复杂的递归规则；
- 能够编写查询数据库的目标（问题）；
- 理解 Prolog 事实、规则和目标的执行模型；
- 能够使用 Prolog 编程环境（例如 GNU 环境）来编辑、调试和执行 Prolog 程序。

## 5.1 Prolog 中逻辑编程的基本概念

逻辑编程通过一组条件和约束来描述问题是什么，并让计算机将问题与现有的事实和规则知识进行匹配，从而找到问题的解决方案。

### 5.1.1 Prolog 基础

Prolog 使用谓词逻辑的简化版本，该版本是为了以书面形式传达基于逻辑的思想而开发的。它类似于自然语言，因此易于理解。要将自然语言句子转换为谓词逻辑语句，你首先要从句子中删除所有不必要的单词，然后通过将关系放在前面并在一对括号中列出对象，将句子转换为前缀表示法。例如，

- 计算机很强大。→ powerful(computer).
- Charlie 拥有一台计算机。→ own(charlie, computer).
- 如果手机可以执行计算，则它必须有一个处理器。→ if computing(cellphone), contains(cellphone, processor).

Prolog 程序由事实、规则和目标的列表组成。事实定义对象之间的已知关系，也称为公理。规则定义基于现有关系生成新关系的函数。所有事实的集合称为事实库。所有规则的集合称为规则库。所有事实和规则的集合称为数据库。目标是通过搜索和匹配数据库来解决的问题的表述。以下示例显示了由三种语句组成的 Prolog 程序：

```
% Facts about objects and their relationships
man(conrad).
man(obed).
woman(elaine).
mother_of(jane, elaine).
mother_of(jane, mike).
father_of(mike, andrew).
father_of(andrew, conrad).
```

```
% Rules that extend facts about objects and their relationships
parent_of(X, Y) :- mother(X, Y); father(X, Y).    % where ";" = "or"
grandmother_of(X, Z) :- mother_of(X, Y), parent_of(Y, Z). % "," = "and"
grandfather_of(X, Z) :- father_of(X, Y), parent_of(Y, Z).
```

编写完事实和规则后，我们可以编写关于对象及其关系的目标（问题）。以下是查询数据库的目标列表：

```
?- grandfather_of(mike, conrad).    % Is mike grandfather of conrad
?- mother_of(X, mike).    % who is mother of mike?
?- father_of(andrew, Y).    % andrew is the father of whom?
```

事实和规则的一部分语法可以用 BNF 表示法定义如下。BNF 表示法在第 1 章中讨论过。

```
<digit> ::= 0|1|2|3|4|5|6|7|8|9
<integer> ::= <digit>|<number><digit>
<float> ::= <integer>.<integer>
<number> ::= <integer>|<float>
<lowercase> ::= a|b|c|d|e|f|g|h|i|j|k|l|m|n|o|p|q|r|s|t|u|v|w|x|y|z
<uppercase> ::= A|B|C|D|E|F|G|H|I|J|K|L|M|N|O|P|Q|R|S|T|U|V|W|X|Y|Z
<underscore> ::= _
<control> ::= !|repeat|fail
<char> ::= <lowercase>|<uppercase>|<digit>
<identifier> := <lowercase><identifier><char>
<literal> ::= <number>|<identifier>
<literals> ::= <literal>|<literal>, <literal>
<object> ::= <literal>|<identifier>|<variable>
<objects> ::= <object>|<object>, <object>
<variable> ::= <uppercase>|<underscore>|<variable><char>
<predicate> ::= <identifier>
<assignment> ::= <variable>is<expression>
<clause> ::= <control>|<assignment>|<predicate>|<objects>
<clauses> ::= <clause>|<clause>, <clause>|<clause>|<clause>; <clause>
<fact> ::= <predicate>(<literals>).
<rule> ::= <clause>, |<clause>:-. | <clause> :- <clauses>.
<statement> ::= <fact>|<rule>
<statements> ::= <statement>|<statement><statement>
<goal> ::= <clauses>.
```

通过上面的示例和简化定义，涉及许多术语和概念。Prolog 数据库由语句列表组成。语句是事实或规则，由子句组成。子句采用前缀表示法，以谓词（也称为关系）开头，后跟一对括号中的对象或文字列表，这些称为子句的参数。具有相同谓词和相同元数（参数数量）的事实或规则集可以用 predicate/arity 表示法表示。例如，man/1、woman/1、mother_of/2、parent_of/2 和 grandfather_of/2。

以大写字母或下划线开头的名称是变量。数字和标识符是文字。请注意，标识符以小写字符开头。它不能以数字或其他字符开头。它不能包含特殊字符。例如，31st_december 和 mac&cheese 不是有效的标识符或文字。事实的参数全是文字，而规则的参数通常是变量，但可以包含一些文字。

与命令式和函数式编程语言中的变量和名称不同，Prolog 变量是一个占位符，而不是内存位置或命名值。以大写字母开头的变量是命名变量，而以下划线字符开头的变量是匿名变量或无名变量。在调用函数（子句）时，输入值和返回值都可以传递给命名变量。匿名变量是纯粹的占位符。既不能传递输入值，也不能传递返回值给匿名变量。如果在规则或目标中不需要或不关心变量的值，我们会使用匿名变量。

规则陈述一般关系，通常使用变量作为参数。规则用于根据给定条件推导特定事实或另一条规则。规则由三部分组成。第一部分称为结论。第二部分是两字符符号 " :- "，意思是 "if"。第三部分称为条件。规则指出，如果条件为真，则结论为真。

目标是查询数据库的问题。目标的语法与在查询模式下执行的子句或子句相同。为了简化查询，带有多个子句的复杂目标可以定义为数据库中的规则。执行查询时，可以将规则的结论部分作为目标输入。

接下来，我们将详细研究 Prolog 事实、规则和目标的结构和编程模型。





### 5.1.2 Prolog事实、规则和目标的结构

迄今讨论的Prolog示例以及BNF表示法，展示了Prolog子句的简单结构。Prolog子句还允许每个对象具有子句的结构。让我们考虑以下图书数据库，其架构为(title, author(first, last), price, date(year, month))。

```
% Facts
book(c, author(ray, miller), 69.99, date(2009, 6)).
book(scheme, author(john, smith), 49.99, date(2003, 5)).
book(prolog, author(mary, lee), 59.99, date(1993, 7)).
book(compiler, author(elaine, sanders), 109.99, date(2012, 5)).
book(os, author(elaine, sanders), 129.99, date(1993, 4)).
```

```
% Rules
authorship(Author, Title) :- book(Title, Author, _, _).
cost(Title, Price) :- book(Title, _, Price, _).
more_expensive(Title1, Title2) :- book(Title1, _, P1, _),
book(Title2, _, P2, _), P1 > P2.
newer(Title1, Title2) :- book(Title1, _, _, date(Y1, M1)),
book(Title2, _, _, date(Y2, M2)), (Y1 < Y2 ; (Y1 = Y2, M1 < M2)).
```

```
/* Goals to ask */
book(c, Who, _, Published_on).
authorship(Who, What).
cost(prolog, Howmuch).
more_expensive(MoreExpensiveTitle, compiler).
newer(prolog, NewerBook).
newer(scheme, NewerBook).
*/
```

在此示例中，对象author本身是一个子句，其谓词为author，包含两个对象first和last。对象date也是一个子句，以year和month作为其对象。

最后两条规则将查询与算术运算相结合，其中比较价格和出版日期。在规则newer/2中，首先比较年份。如果年份相等，则比较月份。

要使用事实查询数据，需要提供四个参数。对于不关心的参数，可以使用匿名变量（下划线）。我们可以将“不关心”的参数合并到少数几条规则中，这样查询只需提供所需的变量。基于这一思路，我们定义了若干带有两个对象的规则。以下是执行上述示例中作为注释列出的目标的查询结果：

```
?- book(c, Who, _, Published_on).
Published_on = date(2009, 6)
Who = author(ray, miller)
```

这个问题询问标题“c”的作者“Who”以及出版日期是什么？我们不关心价格，因此在其位置使用匿名变量（下划线）。

在下一个问题中，authorship规则以两个变量作为参数进行查询。在这种情况下，将打印一个答案。如果输入分号，将打印下一个可能的答案。如果输入回车键，系统将停止搜索。在以下输出中，输入分号直到打印所有答案。

```
?- authorship(Who, What).
-> What = c
Who = author(ray, miller) ? ;
-> What = scheme
Who = author(john, smith) ? ;
-> What = prolog
Who = author(mary, lee) ? ;
-> What = compiler
Who = author(elaine, sanders) ? ;
-> What = os
Who = author(elaine, sanders)
```

在下一个问题中，询问prolog书籍的价格。它只返回价格

```
?- cost(prolog, Howmuch).
-> Howmuch = 59.99
```

在下一个问题中，询问more_expensive规则：哪本书比compiler书籍更贵？该问题生成一个结果：

```
?- more_expensive(MoreExpensiveTitle, compiler).
-> MoreExpensiveTitle = os
```

在最后一个查询中，询问目标newer/2。第一个问题询问哪本prolog书比哪些书更新，第二个问题询问Scheme按出版日期是否比哪些书更新。它们分别生成一个结果和两个结果。

```
?- newer(prolog, NewBook).
-> NewerBook = os
?- newer(scheme, NewBook).
-> NewerBook = prolog ? ;
-> NewerBook = os ? ;
-> no
```

在图书示例的最后一条规则中，使用了算术运算。在下一节中，我们将讨论更多使用算术运算的示例。

## 5.2 Prolog执行模型

本节解释Prolog运行时如何执行目标。它还解释了两个子句之间以及变量与文字值之间的统一。

### 5.2.1 目标的统一

Prolog程序通过提问和从数据库中检索信息来解决问题。一个问题称为目标。如果存在与目标匹配或统一的事实，则目标成功。如果没有事实与目标统一，则搜索检查规则。如果目标统一了:-符号右侧的所有子句，则目标统一一条规则。如果满足以下条件，目标与事实或子句统一（匹配）：

- 它们的谓词相同。
- 它们的参数数量相同。
- 它们的对应参数统一。

如果两个参数是相同的文字值，或者其中一个是变量，或者两者都是变量，则它们统一。当文字值与命名变量统一时，变量被实例化为该文字值。当文字值与匿名变量统一时，统一成功，但不进行实例化。如果两个参数都是变量，它们统一为一个变量。当其中一个被实例化为某个值时，另一个也被实例化为相同的值。

子句可以通过“与”运算符或“或”运算符连接以形成复合子句。子句始终返回真值或假值。它永远不会返回非逻辑值，例如整数或字符串。我们必须使用参数来存储在子句外部使用的此类值。

当为目标找到匹配时，如果问题是是非问题，Prolog运行时打印“yes”；如果查询使用命名变量作为参数，则打印变量名及其值。如果在搜索完整个数据库后未找到更多匹配，则返回no。

假设Prolog数据库由一组事实和规则组成，如图5.1右侧所示。假设正在执行目标“?- qst(a, ..., a)”来查询数据库。执行过程在图5.1左侧的类C伪代码程序中说明。

首先，将目标的谓词与每个事实的谓词进行比较。如果找到匹配，则将目标中的参数列表进一步与同名事实进行比较。如果找到匹配，则为目标找到一个答案（解）。在这种情况下，用户可以决定停止搜索，或通过输入“enter”键或输入分号来继续查找更多解。

按顺序比较完所有事实后，搜索继续进入规则。将目标的名称和参数列表与每个规则的名称和参数列表进行比较。如果找到匹配，并不意味着找到了解，因为规则是条件性的。必须根据条件的组合方式，进一步逐一比较规则的条件。如果它们通过逻辑AND操作组合，只有当所有条件都为真时才找到解。如果它们通过逻辑OR操作组合，一旦某个条件为真，即找到解。

```
Goal:
?- qst(a1, ..., ap).
for (i=1; i<=p; i++) then { // check facts
    if (qst == f1) then {
        if (a1, ..., an) == (Xi,1, ..., Xi,qi)
        then return "yes"
        else if (read keyboard) == "enter" then
            exit
        else if (read keyboard) == "," then
            continue to search next match
    }
for (i=1; i<=k; i++) then { // check rules
    if (qst == ri) then {
        if (a1, ..., an) == (Yi,1, ..., Yi,qi) then
            // check conditions in a rule
            if (composite condition == true)
            then return "yes"
            else if (read keyboard) == "enter"
            then exit
            else if (read keyboard) == "," then
            continue to search next match
    }
return "no"

/* Facts */
f1(Xi,1, ..., Xi,qi) :-
f2(X2,1, ..., X2,q2) :-
f3(X3,1, ..., X3,q3) :-
. . .
fp(Xp,1, ..., Xp,qp) :-

/* Rules */
r1(Yi,1, ..., Yi,s1) :-
C1,1 ... C1,t1
r2(Y2,1, ..., Y2,s2) :-
C2,1 ... C2,t2
. . .
r3(Y3,1, ..., Y3,s3) :-
C3,1 ... C3,t3
. . .
rk(Yk,1, ..., Yk,sk) :-
Ck,1 ... Ck,tk
/* End */
```

#### 图5.1. Prolog执行模型。

### 5.2.2 搜索数据库示例

图5.2展示了一个具体示例，使用第5.1节中的家庭数据库演示整个执行过程。给定由四个事实和一条规则组成的数据库，提出了问题“?- grandmother_of(jane, conrad).”。图中的带编号箭头显示执行步骤。

- 1. 目标"?- grandmother_of(jane, conrad)."将从头开始与数据库中的每个项目匹配。
- 2. 与规则找到匹配。
- 3. 匹配将变量X和Z分别实例化为jane和conrad。
- 4. 由于匹配的是一条规则，为了使规则为真，复合条件必须为真。子目标是检查mother_of(jane, Y)是否为真。Y尚未被实例化。
- 5. 子目标从头开始与数据库匹配。
- 6. 与第一个条件找到匹配。请注意，在向前移动以检查第二个条件时，第二个事实尚未匹配。因此，需要在第一个事实和第二个事实之间设置回溯点。
- 7. 变量Y现在通过匹配被实例化为edith。
- 8. 现在我们需要匹配第二个条件mother_of(Y, Z)，其中Y和Z已分别被实例化为jane和conrad。
- 9. 子目标被带回数据库。在整个数据库中未找到匹配，因此子目标失败。




10. 由于第二和第三个条件由“或”操作连接，只要两个条件中有一个成功，就可以给出解。因此，我们需要检查 father_of(Y, Z)，其中 Y 和 Z 已分别实例化为 jane 和 conrad。无法为该子目标找到匹配，因此第三个条件失败。由于第二和第三个条件都失败了，目标 grandmother_of(jane, conrad) 失败。

11. 但是，整个数据库尚未被完全搜索。控制将返回到步骤 6 设置的回溯点。第一个条件有另一个匹配：mother_of(jane, Y)。

12. 变量 Y 实例化为 mike，子目标变为 mother_of(jane, mike)。

13. 现在我们需要匹配第二个条件 mother_of(Y, Z)，其中 Y 和 Z 已分别实例化为 mike 和 conrad。未找到匹配，因此它失败。

14. 现在我们需要匹配第三个条件 father_of(Y, Z)，其中 Y 和 Z 已分别实例化为 mike 和 conrad。未找到匹配，因此它失败。

经过 14 步的穷举比较，未能为目标 grandmother_of(jane, conrad) 找到匹配，因此该目标失败。

```
?- grandmother_of(jane, conrad).
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_319_0.png)

图 5.2. 演示执行模型。

## 5.3 算术运算与数据库查询

Prolog 不仅是一种数据库查询语言，也是一种通用编程语言，能够执行通用计算，拥有一套全面的运算符和内置函数。

### 5.3.1 算术运算与内置函数

本节介绍 GNU Prolog 支持的常用算术运算和函数，如表 5.1 所示。（来源：http://www.gprolog.org/manual/gprolog.html）。

| 运算符和表达式 | 含义或结果 |
| :--- | :--- |
| pi, e | 常量值 3.1415926... 和 2.718281... |
| inc(E) | E+1 |
| E1+E2, E1-E2, E1*E2, E1/E2, E1//E2 | 加法、减法、乘法、除法、整除 |
| E1 rem E2, E1 div E2 | E1 除以 E2 的余数和商 |
| E1 mod E2 | 模运算 |
| abs(E) | E 的绝对值 |
| min(E1,E2), max(E1,E2) | E1 和 E2 之间的最小值和最大值 |
| sqrt(E) | E 的平方根 |
| sin(E), cos(E), tan(E), atan(E) | E 的正弦、余弦、正切、反正切 |
| E1 ^ E2, E1 ** E2 | E1 的 E2 次幂 |
| exp(E) | e 的 E 次幂 |
| log(E), log10(E) | E 的自然对数和以 10 为底的对数 |
| X is expression | 用 X 实例化表达式的值 |
| Numeric: E1 =:= E2<br>Nonnumeric: ==(X1, X2) | 如果 E1 等于 E2，则 E1 =:= E2 成功。例如，2*2 =:= 2+2 将成功，而 ==(‘Apple’, ‘Orange’) 将失败。 |
| Numeric: E1 =\= E2<br>Nonnumeric: =\= (X1, X2) | 如果 E1 不等于 E2，则 E1 =\= E2 成功。例如，3*3 =\= 3+3 将成功，而 =\= (‘Apple’, ‘Apple’) 将失败。 |
| Numeric: E1 < E2<br>Nonnumeric: @< (X1, X2) | 如果 E1 小于 E2，则 E1 < E2 成功<br>@< (X1, X2) 如果 X1 小于 X2，则成功 |
| Numeric: E1 =< E2<br>Nonnumeric: @=< (X1, X2) | 如果 E1 小于或等于 E2，则 E1 =< E2 成功<br>@=< (X1, X2) 如果 X1 小于或等于 X2，则成功 |
| Numeric: E1 > E2<br>Nonnumeric: @> (X1, X2) | 如果 E1 大于 E2，则 E1 > E2 成功<br>@> (X1, X2) 如果 X1 大于 X2，则成功 |
| Numeric: E1 >= E2<br>Nonnumeric: @>= (X1, X2) | 如果 E1 大于或等于 E2，则 E1 >= E2 成功<br>@>= (X1, X2) 如果 X1 大于或等于 X2，则成功 |
| X is E | 赋值，例如，X is 3*(5+7)。Y is 2**10。 |

表 5.1. GNU Prolog 算术运算符和内置函数。

- 注意：
  - 在 GNU Prolog 中，算术表达式可以用中缀表示法和前缀表示法编写。例如，表达式 2*2 =:= 2+2 和 =:=(2*2, 2+2) 都会成功并返回 true。同样，表达式 ==(apple, orange) 和 apple == orange 在语法上都是有效的。作为子句，算术操作始终返回 true，因此由“和”运算符连接的下一个子句将被执行。
  - Prolog 使用 >= 表示大于或等于；但是，它使用 =< 表示小于或等于，而不是像 C、C++ 和 Java 那样使用 <=。

无需编写自己的程序，即可尝试以下内置算术函数。如果您从未使用过 Prolog 环境，可以参阅附录 B.4 中的教程，开始使用 GNU Prolog 编程环境。

```
?- Y is 5*8.                % 1. return Y = 40, yes
?- Y is 2**10.              % 2. return Y = 1024, yes
?- Y is X*2+5.              % 3. What would be the return value?
?- 2*2 =:= 2+2.             % 4. returns yes.
?- =:=(2+2, 2+2).           % 5. returns yes.
?- ==(apple, orange).       % 6. returns no.
?- apple == apple.          % 7. returns yes.
?- apple @=< orange.        % 8. returns yes.
?- Y is 5*8, 3*3 =:= 3+3.   % 9. no
?- Y is 5*8, 3*3 =:= 3*3+3. % 10. return Y = 40, yes
```

Prolog 运行时对查询打印（输出）什么？

如果目标作为子句返回 false 值，它只会打印“no”。请参见上面代码中的示例 6 和 9。变量及其值不会被打印。可以在目标中使用“write”子句来打印想要打印的名称和值。如果目标作为子句返回 true 值，它将在末尾打印“yes”。如果目标中有变量，它还会打印 变量名 = 其值。

如果发生错误，运行时还会打印错误消息。错误既不是 true 也不是 false。在上面的示例 3 中，目标“- Y is X*2+5”将返回实例化错误，因为 X 没有值，并且不能出现在赋值语句的右侧。

### 5.3.2 将数据库查询与算术运算相结合

以下示例中的代码展示了一个天气数据库，其中主要城市的季节由 weather/3 事实定义。附近的城市由 nearby/2 事实定义。hot/1 和 cold/1 规则用于将附近城市与主要城市关联。该示例还将算术运算引入数据库查询。

```
%Facts
weather(phoenix, spring, hot).
weather(phoenix, summer, hot).
weather(phoenix, fall, hot).
weather(phoenix, winter, warm).
weather(charlotte, spring, warm).
weather(charlotte, summer, hot).
weather(charlotte, fall, warm).
weather(charlotte, winter, cold).
weather(minneapolis, winter, cold).
weather(minneapolis, spring, cold).
weather(minneapolis, summer, warm).
weather(minneapolis, fall, cold).
nearby(tempe, phoenix).
nearby(mesa, phoenix).
nearby(scottsdale, phoenix).
nearby(burnsville, minneapolis).
% Rules
hot(C) :- (weather(C, spring, hot), weather(C, fall, hot));
          (D==C, nearby(C, D), hot(D)).
cold(C) :- (weather(C, spring, cold), weather(C, fall, cold));
           (D==C, nearby(C, D), cold(D)).
```

在 GNU Prolog 中输入 "trace." 目标后，将跟踪以下执行过程，列出每个统一步骤的执行方式。要取消跟踪，请输入目标 "notrace."。例如，跟踪目标 cold(X) 的执行并询问哪个城市是冷的，将生成以下输出。

```
| ?- trace.
The debugger will first creep -- showing everything (trace)
| ?- cold(X).

   1    1 Call: cold(_16) ?
   2    2 Call: weather(_16,spring,cold) ?
   2    2 Exit: weather(minneapolis,spring,cold) ?
   3    2 Call: weather(minneapolis,fall,cold) ?
   3    2 Exit: weather(minneapolis,fall,cold) ?
   1    1 Exit: cold(minneapolis) ?

X = minneapolis ? ;

   1    1 Redo: cold(minneapolis) ?
   2    2 Redo: weather(minneapolis,spring,cold) ?
   2    2 Fail: weather(_16,spring,cold) ?
   2    2 Call: _84==_16 ?
   2    2 Exit: _86==_16 ?
   3    2 Call: nearby(_16,_109) ?
   3    2 Exit: nearby(tempe,phoenix) ?
   4    2 Call: cold(phoenix) ?
   5    3 Call: weather(phoenix,spring,cold) ?
   5    3 Fail: weather(phoenix,spring,cold) ?
   5    3 Call: _157==phoenix ?
   5    3 Exit: _159==phoenix ?
   6    3 Call: nearby(phoenix,_182) ?
   6    3 Fail: nearby(phoenix,_170) ?
   4    2 Fail: cold(phoenix) ?
   3    2 Redo: nearby(tempe,phoenix) ?
   3    2 Exit: nearby(burnsville,minneapolis) ?
   4    2 Call: cold(minneapolis) ?
   5    3 Call: weather(minneapolis,spring,cold) ?
   5    3 Exit: weather(minneapolis,spring,cold) ?
   6    3 Call: weather(minneapolis,fall,cold) ?
   6    3 Exit: weather(minneapolis,fall,cold) ?
   4    2 Exit: cold(minneapolis) ?
   1    1 Exit: cold(burnsville) ?
```


```
X = burnsville ? ;
1 1 Redo: cold(burnsville) ?
4 2 Redo: cold(minneapolis) ?
5 3 Redo: weather(minneapolis,spring,cold) ?
5 3 Fail: weather(minneapolis,spring,cold) ?
5 3 Call: _157==minneapolis ?
5 3 Exit: _159==minneapolis ?
6 3 Call: nearby(minneapolis,_182) ?
6 3 Fail: nearby(minneapolis,_170) ?
4 2 Fail: cold(minneapolis) ?
1 1 Fail: cold(_16) ?
No
```

执行分为三个阶段。在第一阶段，从 weather/3 事实中找到 cold(minneapolis) 的匹配项。输入分号后，搜索继续，并比较 nearby 事实，其中找到 cold(burnsville) 的匹配项。再次输入分号后，搜索继续，但未找到匹配项，并打印“No”输出。

## 5.4 Prolog 函数和递归规则

我们在 C/C++（第 2.7 节）和 Scheme（第 4.7 节）中讨论了编写递归函数的精妙四步抽象方法。同样的方法可以应用于编写 Prolog 递归规则。

### 5.4.1 Prolog 中的参数传递

执行算术功能的 Prolog 子句通常称为 Prolog 函数。与 C/C++ 和 Scheme 函数不同，Prolog 函数不能有返回值，除非是布尔值，因此必须使用参数将返回值传递到函数外部。表 5.2 列出了 C/C++、Java、Scheme 和 Prolog 支持的参数传递机制。对于 Prolog 列，各项说明如下：

- 按值传递和按别名传递：这些是主要的参数传递机制。所有参数（实参）都可用于这两种机制：它们可以将值作为输入，并可以将结果作为函数的输出。

- 返回值：Prolog 函数或子句返回布尔（逻辑）类型值（true 或 false），且永不返回其他类型的值。因此，如果需要非逻辑返回值，必须为此定义一个参数。

- 函数作为一等公民是函数式编程语言的一个特性。Scheme 完全支持此特性。C/C++ 和 Java 部分支持此特性。例如，我们可以将 X+5 这样的表达式放在打印语句中。但是，你不能在 Prolog 中使用 write(X+5)。你必须使用 Y is X+5, write(Y)。因此，Prolog 根本不支持此特性。

我们将在后续讨论中看到更多说明表中特性的示例。

| 参数传递机制 | C/C++ | Java | Scheme | Prolog |
| :--- | :--- | :--- | :--- | :--- |
| 按值传递 | 总是 | 原始类型 | 总是 | 总是 |
| 按别名传递 | 总是 | 对象类型 | 从不 | 总是 |
| 返回值 | 返回值或 void | 返回值或 void | 总是 | 真或假，永不其他类型 |
| 函数作为一等公民 | 不总是 | 不总是 | 总是 | 从不 |

表 5.2. 不同语言的参数传递机制。

### 5.4.2 阶乘示例

如果条件部分中的子句与结论具有相同的谓词和元数，则 Prolog 规则是递归的。我们从计算阶乘 factorial(N) = N*(N-1) * ... * 2*1 的简单示例开始。

要定义阶乘函数，需要两个参数，一个用于传入输入 N，一个用于传递结果 F。以下是实现阶乘函数的递归规则：

```
factorial(0, 1).
factorial(N, F) :- N > 0, N1 is N-1, factorial(N1, F1), F is N * F1.
```

Prolog 递归函数由两条规则组成。第一条规则是停止条件。如果 N 为 0，则 F 将与值 1 统一，因此函数的返回值将是 F = 1。由于此规则没有条件，停止条件是一个事实。

第二条规则是递归函数的主体，实现了精妙四步抽象方法中的其他三个步骤：

- 规模-N 问题：factorial(N, F)。

- 规模-(N-1) 问题：factorial(N1, F1)。请注意，我们不能在 Prolog 中使用 factorial(N-1,F1)，因为 Prolog 不支持函数作为一等公民的特性，因此无法将 N-1 放在期望 N-1 结果的位置。我们必须先计算 N-1 的值，然后将该值放入函数中。

- 从假设的规模-(N-1) 问题的解构建规模-N 问题的解：F is N * F1。

Prolog 规则的顺序很重要。通常，表示停止条件的规则必须放在递归函数的其他规则之前。我们可以使用不同的输入调用该规则：

```
?- factorial(3, 5).    % return: no
?- factorial(3, 6).    % return: yes
?- factorial(4, F).    % return: F = 24
?- factorial(N, 6).    % What does this goal return?
```

在大多数情况下，Prolog 参数既可用于输入也可用于输出。但是，当涉及算术运算和赋值时，例如 N > 0 和 F is N * F1，右侧的所有变量都必须已实例化。在上面的示例 factorial(N, 6) 中，将发生实例化错误，因为 N 没有值且需要执行 N > 0。

### 5.4.3 斐波那契数示例

作为稍微复杂一点的示例，我们实现斐波那契数函数，其定义如下：

```
fib(N) = \begin{cases} 0 & \text{if } N = 0 \\ 1 & \text{if } N = 1 \\ fib(N-1) + fib(N-2) & \text{if } N \ge 2 \end{cases}
```

实现斐波那契数函数的递归规则如下：

```
fib(F, N) :- N =:= 0, F is 0.    % Stopping condition 1 and return value
fib(F, N) :- N =:= 1, F is 1.    % Stopping condition 2 and return value
fib(F, N) :- N > 1,
    M1 is N-1,
    M2 is N-2,
    fib(F1, M1),    % Size N-1 problem
    fib(F2, M2),    % Size N-2 problem
    F is F1 + F2.   % Constructing size-N problem solution
```

该示例通过直接遵循递归函数设计的抽象方法来实现。如斐波那契公式所定义，有两个停止条件和两个规模-M 问题，其中 M1=N-1 和 M2=N-2。我们假设 fib(F1, M1) 和 fib(F2, M2) 将解决这两个规模-M 问题，并将结果放入 F1 和 F2 的计算中。然后，规模-N 问题由 F1+F2 求解。

### 5.4.4 汉诺塔

正如我们在 C/C++（第 2.7 节）和 Scheme（第 4.7 节）中讨论过的，汉诺塔游戏是展示递归函数设计的一个好示例。请阅读第 2.7 节以了解游戏规则。使用 Prolog，该谜题可以通过以下递归规则简单求解：

```
hanoi(N) :- move(N, source, center, destination). %Helper rule
move(1, S, _, D) :- % stopping condition
    write('Move top from '), write(S), write(' to '), write(D), %Output
    nl.    % nl = newline
move(N, S, C, D) :- % Size-N problem
    N>1,
    M is N-1,
    move(M, S, D, C), % Size-(N-1) problem: move N-1 disks from S to C
    move(1, S, _, D), % move remaining 1 from S to D
    move(M, C, S, D). % Size-(N-1) problem: move N-1 disks from C to D
```

第一行代码引入了一个辅助规则以简化对该规则的调用。用户可以使用一个参数而不是四个参数来调用该规则。

递归规则有四个参数，定义大小 N 和可放置磁盘的三个柱子。该规则遵循抽象方法定义。停止条件是游戏中只有一个磁盘的情况。在这种情况下，我们只需将磁盘从 S（源）移动到 D（目标）。在这种情况下，C（中心）柱不是必需的，因此我们在 center 的位置使用了匿名变量。

规模-(N-1) 问题是拥有 N-1 个磁盘的情况。这些 N-1 个磁盘可以在源柱上，也可以在中心柱上。规模-N 问题求解的关键是假设我们可以将这些 N 个磁盘一起移动。请注意，此假设不违反游戏规则。规模-(N-1) 问题通过遵循递归机制的游戏规则逐步求解。




如果我们使用目标 Hanoi(3) 调用该规则，将得到以下输出。检查步骤，我们可以看到，没有任何步骤移动了超过一个磁盘，也没有将较大的磁盘放在较小的磁盘上。

```
Move top from source to destination
Move top from source to center
Move top from destination to center
Move top from source to destination
Move top from center to source
Move top from center to destination
Move top from source to destination
```

### 5.4.5 图模型与处理

在开始在图上定义 Prolog 规则之前，我们先学习图的基础知识。图是一种数学模型和数据结构，广泛用于表示相关对象。图由一组节点和节点之间的一组边组成。如果为每条边定义了方向，则该图是一个 **有向图**；如果没有为任何边定义方向，则该图是一个 **无向图**。假设边的方向是街道的行驶方向，有向图允许沿边方向流动。无向图允许沿边的两个方向流动。从节点 N1 到节点 N2 的 **路径** 是连接 N1 到 N2 的一组边序列，例如，** (N1, X1), (X1, X2), (X2, X3), ..., (Xk, N2) **。我们还说，如果存在从 N1 到 N2 的路径，则节点 N1 与节点 N2 **连接**。

在本节中，我们在事实库中表示有向图，并定义递归规则来搜索图。我们使用一组边来表示图，其中每条边由附加到边上的两个节点组成。示例如下。

```
edge(a,b).
edge(a,c).
edge(b,d).
edge(c,d).
edge(c,f).
edge(d,e).
edge(f,g).
edge(g,h).
edge(i,j).
edge(j,k).
edge(k,i).
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_326_0.png)

现在，我们可以定义规则来搜索事实库，并检查给定的节点是否通过路径连接。请考虑以下连接规则的定义：

```
connected(Node1, Node2) :- edge(Node1, Node2).
connected(Node1, Node2) :- connected(Node1, X), connected(X, Node2).
```

这组规则是递归规则，其中第一条规则是停止条件，而第二条规则从两个较小问题的解构建出大小为 N 的问题的解。换句话说，它表示：如果节点 1 与节点 X 连接，且节点 X 与节点 N2 连接，则节点 1 与节点 N2 连接。但是，第二条规则中使用了两个递归调用，这会使搜索变得不必要地复杂。这两个递归规则不基于停止条件，可能导致无限循环。定义规则的更好方法是使用停止条件且仅使用一个递归调用：

```
connected(Node1, Node2) :- edge(Node1, Node2).
connected(Node1, Node2) :- edge(Node1, X), connected(X, Node2).
```

现在让我们考虑如何将有向图转换为无向图。由于无向图允许流在每条边的两个方向上流动，如果存在 edge(a, b)，我们可以简单地将镜像边 (b, a) 添加到事实库中。这种方法可行，但可能导致数据不一致问题，因为镜像边提供了冗余事实。更好的方法是定义一条规则来描述每条边都是双向的这一事实。考虑将以下镜像规则添加到图事实库中：

```
edge(X, Y) :- edge(Y, X).
```

这个简单的规则能将有向图转换为无向图吗？答案是否定的！仔细检查此规则，我们可以看到它是一个递归规则，因为规则的条件部分调用了其结论部分。一旦我们识别出该规则是递归规则，就知道它是不正确的，因为它不遵循设计递归规则的四步抽象方法。没有停止条件，因此该规则可能进入无限循环。例如，目标

```
?- edge(a, d)
```

会导致无限循环。当然，并非所有目标都会陷入无限循环。

为解决此问题，我们可以定义一个辅助规则：adjacent(X, Y) :- edge(X, Y); edge(Y, X)。然后，我们使用辅助规则来定义连接规则，而不遵循边的方向。

```
adjacent(X, Y) :- edge(X, Y); edge(Y, X).
connected(Node1, Node2) :- adjacent(Node1, X), connected(X, Node2).
```

### 5.4.6 地图表示与着色

地图着色是图论和人工智能的典型应用。为了使地图更易读，相邻区域（例如，州）必须用不同颜色标记。以美国地图为例，我们可以使用一组 Prolog 事实来定义各州及其标记的颜色。图 5.3 展示了美国西部八个州的一部分地图及其图模型。图中的每个节点代表一个州。如果两个州相邻（共享一段边界），则两个节点之间有一条无向边。在图的最右侧部分，图被三种不同颜色着色：橙色、黄色和红色。问题是，颜色是否正确应用，使得相邻州被标记为不同颜色？

![](img/2d62ff58ee858b9744f03ead2bbceaf2_328_0.png)

图 5.3. 地图、其图模型及着色。

如果图中只有七个州，通过桌面检查颜色可能足以回答这个问题。但是，在将所有州添加到图中后，问题就不再是小事了。为了一般性地解决问题，我们可以使用一组 Prolog 事实和规则：

```
edge(az, ca).    color(az, orange).
edge(az, nv).    color(ca, yellow).
edge(az, ut).    color(nv, red).
edge(ca, nv).    color(ut, yellow).
edge(ca, or).    color(or, orange).
edge(nv, ut).    color(id, yellow).
edge(nv, or).    color(wy, red).
edge(nv, id).    color(wa, red).
edge(ut, id).
edge(ut, wy).
edge(id, wy).
edge(id, wa).
edge(or, id).
edge(or, wa).
adjacent(X, Y) :- edge(X, Y); edge(Y, X).
miscolor(S1, S2, Color) :-
    adjacent(S1, S2), color(S1, Color), color(S2, Color).
```

事实 edge/2 和 color/2 非常直接。adjacent 规则与我们在前面的图示例中讨论的规则相同。miscolor/3 规则有三个条件，用于检查两个州是否相邻以及两个州是否具有相同的颜色。

现在，我们可以通过询问带有三个变量的问题来测试程序：miscolor(S1, S2, C)。该问题将生成以下输出：

```
C = yellow
S1 = ut
S2 = id ? ;
C = yellow
S1 = id
S2 = ut ? ;
no
```

从输出中我们可以看到，ut（犹他州）和 id（爱达荷州）相邻，但两者都被标记为黄色。检测到着色错误。要修复错误，我们可以为 ut 或 id 使用另一种颜色，例如绿色。修复错误并再次测试程序后，未检测到错误：

```
| ?- miscolor(S1, S2, C).
no
```

## 5.5 列表与列表操作

与我们在 Scheme 中讨论的类似，Prolog 使用对来定义列表。在 Scheme 中讨论的所有关于对和列表的概念、规则和操作都可以应用于 Prolog，只是语法不同。

### 5.5.1 对和列表的定义

对是 Prolog 中的一种结构化数据类型。对由一对括号中的两个项目组成，两个项目由垂直线分隔：[X | Y]。使用 BNF 表示法，Prolog 对定义为

```
<pair> ::= [<A>|<B>]
```

其中 A 和 B 都可以是变量、值或任何数据类型的项目。使用 Scheme 的术语，A 是 (car pair) 的值，B 是 (cdr pair) 的值。以下是几个对的示例：

```
[1 | 2]
[1 | [2 | 3]]
[1 | [2 | [3 | []]]]
[[2 | [8 | 7]] | [4 | 8]]
[12 | [2 | [8 | [4 | [3 | 7]]]]]
```

与 Scheme 列表类似，Prolog 列表可以通过对递归定义：

```
<list> ::= [] (empty list)
<list> ::= [<H> | <list>]
where
<H> is a variable, a value, or an item of any type;
```

根据定义，所有列表都是列表，只是空列表不是对。但是，有许多对不是列表。

Prolog 的执行（搜索）模型并不真正区分列表和对。定义在列表上的规则可以应用于对，即使对不是列表。但是，当对不是列表时，结果可能会令人惊讶。例如，成员规则可以应用于对：

```
?- member(1, [1 | [2 | 3]]). % It returns "true"
?- member(2, [1 | [2 | 3]]). % It returns "true"
?- member(3, [1 | [2 | 3]]). % It returns "false"
```




对 [1 | [2 | 3]] 并不是一个列表。然而，前两个元素 1 和 2 与列表成员处于相同的位置，因此搜索列表可以将它们作为成员找到，而元素 3 处于成员规则无法找到的位置，因此它返回“false”。我们将在讨论成员规则的定义以及成员规则的执行方式时，稍后详细讨论这一点。

### 5.5.2 对简化规则

为了减少嵌套对的复杂外观，Prolog 允许我们应用以下对简化规则来简化对的表示法：

- 如果竖线右侧的项是一个对，则竖线及其右侧的左括号可以替换为逗号。删除左括号后，必须删除相应的右括号。
- 如果竖线后面跟着一个空列表，则可以删除竖线和空列表。

我们可以通过下划线标出竖线及其相邻的对或空列表，将这些简化规则应用到下面的对中：

```
[1 | 2] -> cannot be simplified
[1 | [2 | 3]] -> [1, 2 | 3]
[1 | [2 | [3 | []]]] -> [1, 2, 3]
[[2 | [8 | 7]] | [4 | 8]] -> [[2, 8 | 7], 4 | 8]]
[9 | [2 | [8 | [4 | [3 | 7]]]]] -> [9, 2, 8, 4, 3 | 7]
```

替换和删除后，简化后的对如上列表所示。Prolog 支持对的完整表示法和简化表示法。

对的表示法和简化规则与 Scheme 的类似。阅读本节时，请与第 4.4.6 节中的 Scheme 对进行比较。表 5.3 列出了 Scheme 和 Prolog 对的几个示例，以及它们的完整表示法和简化表示法。

| Scheme 对：完整和简化表示法 | | Prolog 对：完整和简化表示法 | |
|---|---|---|---|
| (1 . 2) | (1 . 2) | [1 | 2] | [1 | 2] |
| (1 . (2 . 3)) | (1 2 . 3) | [1 | [2 | 3]] | [1, 2 | 3] |
| (1 . (2 . (3 . ()))) | (1 2 3) | [1 | [2 | [3 | []]]] | [1, 2, 3] |
| ((2 . (8 . 7)) . (4 . 8)) | ((2 8 . 7) 4 . 8) | [[2 | [8 | 7]] | [4 | 8]] | [[2, 8 | 7], 4 | 8]] |
| (9 . (2 . (8 . (4 . (3 . 7))))) | (9 2 8 4 3 . 7) | [9 | [2 | [8 | [4 | [3 | 7]]]]] | [9, 2, 8, 4, 3 | 7] |

表 5.3. Scheme 和 Prolog 对的比较。

将非空列表表示为对 [H | T] 在编写递归规则时非常有用，其中 T 在大多数情况下是大小为 (N–1) 问题的参数。在学习 Prolog 时，重新阅读 Scheme 关于解决递归问题的章节也很有帮助。例如，在编写反转列表的递归规则时，我们可以考虑以下情况：

- 定义大小为 n 的问题：reverse(L, RL)，其中 L 是要反转的列表，RL 将保存结果（即反转后的列表）。
- 定义停止条件及其返回值：如果列表为空（停止条件），则反转后的列表是一个空列表（返回值）。
- **识别大小为 (n–1) 的问题并假设问题已解决**：由于列表不为空，它可以表示为对 [H | T]。T 是大小为 n–1 的列表，因此大小为 (n–1) 的问题是 reverse(T, RT)。我们假设已获得 RT，即 T 的反转列表。
- **根据上一步的假设解构造大小为 n 的问题的解**：由于 RT 是从 T 反转而来，且 H 是列表 L 的第一个元素，如果我们将 H 插入到 RT 的末尾，就得到了完整的反转列表。

反转列表的完整递归函数（规则）如下所示：

```
reverse([ ], [ ]). /* Stopping condition */
reverse([X | T], RL) :- /* size-n problem */
    reverse(T, RT), /* size-(n-1) problem */
    append(RT, [H], RL). /* construct size-n problem's solution */
```

我们将在后续章节中讨论更多与列表相关的递归示例。

### 5.5.3 列表成员和操作

Prolog 提供了强大的操作来处理列表和列表成员。许多操作与成员规则相关。成员规则可以定义为

```
member(X, [X | _ ]).
member(X, [ _ | T ]) :- member(X, T).
```

换句话说，这两条规则表示：

- X 是列表的成员，该列表的第一个元素是 X。列表尾部使用了匿名变量，因为如果我们发现元素与列表的第一个元素匹配，就不关心尾部是什么。
- 如果 X 是 T 的成员，则 X 是尾部为 T 的列表的成员。列表头部使用了匿名变量，因为头部在第一条规则中已被检查。

要了解成员规则的工作原理，让我们来看一个查询 ?- member(apple, [orange, pear, apple, banana])。该查询将与第一条规则 member(X, [X | _ ]) 统一，其中第一个 X 与 apple 统一，而第二个 X 与 orange 统一，如下图所示。统一失败。

```
member(apple, [orange, pear, apple, banana]).
```

```
member(X, [X | _ ]).
```

然后，查询尝试第二条规则 member(X, [_ | T]) :- member(X, T)。该规则删除头部元素 orange，得到查询 ?- member(apple, [pear, apple, banana])。会出现类似情况，第一个 X 与 apple 统一，而第二个 X 与 pear 统一。统再次失败。由于规则是递归的，它继续删除头部元素，然后进入查询 ?- member(apple, [apple, banana])。现在，第一个 X 与 apple 统一，第二个 X 也与 apple 统一，如下图所示。目标成功。

```
member(apple, [apple, banana]).

member(X, [X | _ ]).
```

如果我们询问 ?- member(apple, [apple | orange]) 会怎样？该查询将成功与第一条成员规则统一，目标将成功。

如果我们询问 ?- member(orange, [apple | orange]) 会怎样？显然，orange 不与 apple 统一，第一条规则失败。在与第二条规则匹配时，对 [apple | orange] 的尾部将用作第二个参数，得到查询 ?- member(orange, orange)。这个目标会成功吗？不会。成员规则的第二个参数不是列表。元素 orange 可以是列表 [orange] 的成员，但不能是 orange 的成员。

类似于 Scheme 列表函数 car 和 cdr，我们可以定义规则来提取第一个元素和剩余列表：

```
car(X, [X | _]).
cdr(X, [ _ | X]).
```

我们也可以定义规则来提取列表的最后一个元素：

```
last(X, [X]).    % stopping condition
last(X, [ _ | Tail]) :- last(X, Tail).    % recursive
```

第二条规则反复删除头部，直到只剩下一个元素。然后，停止条件将该元素作为输出返回。

另一种常用的列表操作是 append。该规则有三个参数，其中前两个参数是输入列表，第三个参数是结果列表：

```
append([ ], X, X).    % stopping condition
append([X | Y], Z, [X | W]) :-    % size-n problem and construction
    append(Y, Z, W).    % size-(n-1) problem

% goal example
?- append(H, [d, f, g], [X, a, b, c, d, f, g])
H = [X, a, b, c]
```

append/3 规则可用于定义列表反转规则：

```
reverse([], []).    % Stopping condition
reverse([X | L],Rev) :-    % size-n problem
    reverse(L, RL),    % size-(n-1) problem
    append(RL, [X], Rev).    % construction
```

要计算成员数量，我们可以定义 count 规则：

```
count([ ], 0).    % Stopping condition
count([ _ | Tail], S) :-    % Size-N problem
    count(Tail, S1),    % Size-(N-1) problem
    S is S1+1.    % Construct the solution to Size-N problem
```

其思想是假设递归子句已找到尾部的计数为 S1，加上头部后的总计数仅为 S1+1。累积过程是反复删除头部并向总和加 1，直到列表变为空。请注意，GNU Prolog 中有一个内置规则执行相同的功能：length(List, Len)。

如果列表仅由数字组成，我们可以修改 count/2 规则以执行求和。唯一的区别是在递归的每一步中添加元素，而不是加 1：

```
sum_list([ ], 0).    % stopping condition
sum_list([Head|Tail], Sum) :-
    sum_list(Tail, Sum1),
    Sum is Head+Sum1.    % Adding the value of Head
```

作为示例，考虑成员规则的一个工业应用。在计算机装配线上，工人应该将以下组件放入每个纸箱中。纸箱的重量为 3 lb，其他组件的重量为

- 机箱，重 27 lb；
- 显示器，重 7 lb；
- 键盘，重 5 lb；
- 一组扬声器，重 4 lb。

每个完成箱子的正确重量应为 27+7+5+4+3 = 46 lb。但是，可能会出现人为错误。他们可能会漏掉一个组件或在箱子里放入额外的组件。假设箱子可能容纳的最大重量为 50 lb（不包括纸箱的重量）。为了检测错误，装配线的最后一步是称重完成的箱子。如果总重量不等于 46 lb，则必定发生了错误。

根据要求，我们可以编写一个重量检查规则来检测箱中放置了多少个各类型组件。根据箱子可能容纳的总重量，箱子可以容纳的组件数量为

- 0 或 1 个机箱
- 0、1、2、3、4、5、6 或 7 个显示器
- 0、1、2、3、4、5、6、7、8、9 或 10 个键盘
- 0、1、2、3、4、5、6、7、8、9、10、11 或 12 组扬声器

使用成员规则，我们可以在以下 Prolog 程序中实现重量检查。

```
weightcheck(C, M, K, S, W) :-
    member(C, [0, 1]),
    member(M, [0, 1, 2, 3, 4, 5, 6, 7]),
    member(K, [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]),
    member(S, [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]),
    W = 27*C + 7*M + 5*K + 4*S + 3,
    W =:= 46.
```

我们可以提出不同的问题来检查重量是否正确，以及纸箱中放置了多少个组件。例如，

```
?- weightcheck(1, 1, 0, 2, W).
```

将返回结果：W = 49。





### 5.5.4 背包问题

会员规则的示例可以进一步应用于解决优化问题，例如背包问题。背包问题是组合优化中的一个问题。给定一组物品，每个物品都有重量和价值，两者均为整数值，我们需要编写一个程序来找出应包含在集合中的物品数量，使得总重量小于或等于给定限制，且总价值最大（http://en.wikipedia.org/wiki/Knapsack_problem）。背包问题的算法在执行时间上较为复杂，因为算法必须尝试所有组合。

背包问题有许多应用。展示该问题的一个典型示例是小偷的背包问题。一个小偷闯入一家商店，想要在背包承重有限的条件下，尽可能多地装入高价值物品。在这里，我们将展示该问题的一个变体：搜索最小值，而不是最大值。

在自助餐厅，一个人可以吃无限量的食物。为简化起见，我们假设只有以下物品可用：披萨片、沙拉碗、肉丸和薯条袋。这些物品的重量和卡路里如下：

- 披萨片：每片重量为 5 盎司，卡路里为 150；
- 沙拉碗：每碗沙拉重量为 7 盎司，卡路里为 50；
- 肉丸：每个肉丸重量为 3 盎司，卡路里为 100；
- 薯条：每袋薯条重量为 4 盎司，卡路里为 200。

假设一个人需要吃超过给定重量（20 盎司）的一定量食物，才能获得一天所需的足够能量。另一方面，这个人希望摄入最少的卡路里以保持健康。

你想编写一个程序来帮助顾客找到满足重量要求且卡路里最少的食物。我们可以编写一条规则，根据总重量和每种物品的重量，找出在给定总重量下每种物品可以包含的数量。然后，根据物品数量，我们可以计算食物的总卡路里。我们假设这个人不会吃任何单一类型物品的总重量超过所需最小重量（20）的情况。

```
caloriesByWeight(P, S, M, F, Weight, Calories) :-
member(P, [0, 1, 2, 3, 4]),
member(S, [0, 1, 2, 3]),
member(M, [0, 1, 2, 3, 4, 5, 6, 7]),
member(F, [0, 1, 2, 3, 4, 5]),
Weight is 5*P + 7*S + 3*M + 4*F,
Weight >= 20,
Calories is 150*P + 50*S + 100*M + 200*F.
```

要比较特定食物集合的卡路里是否少于另一组重量相同的食物集合，我们可以编写一条规则进行比较：

```
moreCalories(W, MoreCal) :-
caloriesByWeight(_, _, _, _, W, Cal),
MoreCal > Cal.
```

如果 MoreCal 的值大于由规则 caloriesByWeight(_, _, _, _, W, Cal) 计算出的 Cal 值，则该规则将返回 true。

现在，我们可以找出在所有重量相同的其他食物集合中，卡路里最少的特定食物集合。

```
leastCalories(P, S, M, F, Weight, MinCalories) :-
caloriesByWeight(P, S, M, F, Weight, MinCalories),
not(moreCalories(Weight, MinCalories)).
% \+ moreCalories(Weight, MinCalories). This is an alternative to not().
```

在这条规则中，我们使用 caloriesByWeight(P, S, M, F, Weight, MinCalories) 计算给定食物集合的卡路里。然后，使用下一条规则确保计算出的卡路里不多于任何其他集合。我们使用 not(X) 规则来确保检查所有组合。如果你的编程环境中没有预定义 not 规则，可以自行定义。

```
not(X) :- X, !, fail. % Define not rule
not(_.).
```

not 规则的其他用法将在 5.6.2 节中进一步讨论。

在 Prolog 中使用 "not" 规则可能会有问题，因为 Prolog 会尝试证明命题不为真。在 Prolog 中证明某事不为真的唯一方法是穷举所有可能性且找不到答案。这可能需要很长时间。然而，在上面的示例中，搜索所有可能性以找到最小值正是我们想要的。

### 5.5.5 快速排序

存在许多排序算法，例如冒泡排序、选择排序、归并排序和快速排序。快速排序是所有排序算法中速度最快的排序算法。

假设待排序的数字在列表 List1 中，排序后的列表是 List2。快速排序的思路是选取任意元素（例如第一个元素）作为基准值。然后，快速排序将小于基准值的数字放入子列表 L1，将大于或等于基准值的数字放入列表 L2。我们对 L1 和 L2 重复此过程，直到所有数字都排序完成。

图 5.4 说明了按年龄对人进行排序的过程。首先，所有人排成一排。我们选取第一个（最左侧）人作为基准。然后，所有比基准人物年轻的人移动到该人的左侧，所有不比基准人物年轻的人移动到该人的右侧。然后，我们对左侧人群和右侧人群递归重复此过程，直到子列表中不再有人。

实现快速排序过程的 Prolog 规则如下：

```
qsort([], []). % empty list is already sorted
qsort([Pivot|Tail], Sorted) :- % Take first number as pivot
split(Pivot, Tail, L1, L2), % Call split/4 rule.
qsort(L1, Sorted1), % sort first part
qsort(L2, Sorted2), % sort second part
append(Sorted1, [Pivot|Sorted2], Sorted).
split(_, [], [], []). % stopping condition
split(Pivot, [X|T], [X|Le], Gt) :- % take first from Tail
X=<Pivot, split(Pivot, T, Le, Gt). % and put it into Le
split(Pivot, [X|T], Le, [X|Gt]) :- % take first from Tail
X > Pivot, split(Pivot, T, Le, Gt). % and put it into Gt
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_336_0.png)

图 5.4. 按年龄对人进行快速排序的示意图。

排序规则由两个递归函数组成。qsort/2 规则假设 split/4 函数会根据给定的基准值将列表分成两个子列表 L1 和 L2。然后，我们在列表 L1 和 L2 上递归调用 qsort。假设两个大小为 M（M < N）的问题已被解决（排序），递归规则的最后一句将连接两个列表，并在连接前将基准值插入第二个列表。

第二组递归规则 split/4 将每个元素与基准值进行比较，如果元素小于基准值，则将其放入 Le 列表；否则，将其放入 Gt 列表。

将 qsort 作为目标调用时，给定列表将被排序：

```
| ?- qsort([8, 3, 4, 12, 25, 4, 6, 1, 9, 22, 6], Sorted).
Sorted = [1,3,4,4,6,6,8,9,12,22,25] ?
yes
```

## 5.6 流程控制结构

到目前为止，我们一直专注于理解 Prolog 运行时的自动搜索过程，该过程会穷举搜索所有可能的答案。现在，我们将学习通过添加和删除回溯点来更改搜索选项的方法。回溯点是 Prolog 运行时在当前搜索失败，或当前搜索成功但随后输入分号时重新开始搜索的起点。

有几个内置子句可用于更改搜索 Prolog 数据库的顺序。本节将讨论三个重要的流程控制子句：!（切割）用于删除回溯点，repeat 用于添加回溯点，fail 用于从最后一个回溯点继续搜索。

### 5.6.1 切割

切割（!）是 Prolog 中的一种特殊控制设施，使程序员能够限制回溯选项。切割在遇到（执行）时会成功。它会删除所有现有的回溯点，但此后可能会添加新的回溯点。请注意，切割可能会切断有效选项，因此即使输入了分号键，搜索也可能找不到所有答案。因此，只有在确定没有更多答案或不需要所有可能答案时，才应使用切割。例如，在阶乘规则中，当 N = 0 时，我们确定不可能有更多答案，因此可以使用切割：factorial(0, 1) :- ! 。

图 5.5 显示了 Prolog 数据库的搜索结构（实线），其中分支表示在该点有两个可能的搜索分支。虚线显示实际搜索路径，带圈的数字是回溯点。搜索从数据库开头开始。遇到第一个分支时，它继续沿（例如）左分支，并设置回溯点 ① 以标记右分支尚未搜索。遇到左侧的第二个和第三个分支时，分别添加回溯点 ② 和 ③。然后搜索到达最左侧分支的末尾，并返回到最新的回溯点，即 ③。搜索删除 ③，到达末尾，然后返回到最新的回溯点，即 ②。搜索过程持续进行，直到找到匹配项或整个数据库已被搜索完毕。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_337_0.png)

图 5.5. 添加回溯点。

现在来看看如果在数据库规则中使用切割（!）会发生什么。如图 5.6 (a) 所示，在创建回溯点 ① 和 ② 后执行切割，所有现有的回溯点（在此示例中为 ① 和 ②）都将被删除，如图 5.6 (b) 所示。切割在执行时会成功，因此搜索照常继续。遇到下一个分支时，将添加新的回溯点 ③。搜索到达左端后，返回到最新的回溯点（即 ③）并从 ③ 继续。现在，当搜索到达点“.”时，搜索终止，剩余结构不会被搜索，因为没有更多的回溯点指示哪些部分尚未搜索。




概念很简单。然而，要理解什么是回溯点、回溯点在哪里添加以及何时被移除，并非易事。请考虑以下简单的数据库。为了理解cut的效果，我们定义了四种编程语言规则：plg0（无cut）、plg1（cut作为第一个条件）、plg2（cut作为第二个条件）和plg3（cut作为第三个条件）。

```
language(english).
language(scheme).
language(prolog).
computer(scheme).
computer(prolog).
plg0(P) :- language(P), computer(P).    // no cut in the rule
plg1(P) :- !, language(P), computer(P). // a cut as the first condition
plg2(P) :- language(P), !, computer(P). // a cut as the second condition
plg3(P) :- language(P), computer(P), !. // a cut as the third condition
```

图5.7说明了在提出问题 ?- plg0(P) 时的搜索过程。当第一个条件“language(X)”匹配成功时，会创建第一个回溯点，然后搜索继续匹配第二个条件。在第二个条件失败后，搜索将从回溯点1恢复。

因此，对于问题 ?- plg0(X)，由于规则 plg0(X) 中未应用cut，如果在第一个答案后输入分号，该问题将找到两个答案：

- X = scheme
- X = prolog

对于问题 ?- plg1(X)，其中cut被放置为规则 plg1(X) 的第一个条件，cut会在创建任何回溯点之前执行。因此，不会移除任何回溯点，该问题的答案与问题 ?- plg0(X) 的答案相同。

对于问题 ?- plg2(X)，cut会在创建回溯点2之后、找到答案之前执行。cut的执行将移除回溯点2。因此，搜索失败后（见图5.7右下角），没有可返回的回溯点，因此该问题找不到任何答案。

```
?- plg0(X).
language(english). // no match
language(scheme). // no match
language(prolog). // no match
computer(scheme). // no match
computer(prolog). // no match
plg0(P). // match P = X
?- language(X). // Check 1st condition: return to beginning of database
language(english). // match: X = english ?- computer(english). // restart
language(english). // no match
language(scheme). // match
language(prolog). // no match
computer(scheme). // no match
computer(prolog). // no match
failed
```

图5.7. 添加回溯点。

对于问题 ?- plg3(X)，cut会在创建回溯点1之后、找到第一个答案 X = scheme 之后执行。执行将移除回溯点1。因此，即使输入分号，也找不到第二个答案。

Prolog数据库中并非所有搜索返回点都是可以被cut移除的回溯点。还有其他类型的搜索返回点：复合条件返回点和递归退出点。这两种返回点可能不会被cut移除。

例如，在上面的编程语言示例中，规则 plg3(P) 包含两个条件。在搜索第一个条件的匹配项时，必须标记一个搜索返回点，以便在找到第一个条件的匹配项后，搜索可以从此点继续，以查找第二个条件的匹配项。显然，从语义角度来看，这个搜索返回点可能不会被移除。如果可以移除这样的搜索返回点，那么只满足第一个条件的解将被接受为规则的“真”解，这是不正确的。

对于递归规则，存在类似的情况，必须标记一个搜索返回点。如图5.8所示，当进行递归调用时，执行重新进入规则，留下递归调用后面的条件未被搜索，因此每次进行递归调用时都必须添加一个搜索返回点。与复合条件返回点类似，递归退出点可能不会被cut移除。

```
factorial(0, 1) :-
    !.
factorial(N, F) :-
    N > 0,
    N1 is N - 1,
    factorial(N1, F1),
    /* Recursive exit point */
    F is N * F1.
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_340_0.png)

图5.8. 递归规则和递归退出点。

### 5.6.2 Fail

内置函数 fail 仅返回一个假值。在Prolog运行时，如果返回真值，意味着找到了一个解，搜索将暂停，等待手动输入分号以继续搜索，或按回车键停止。如果你希望运行时继续搜索，可以在可以返回真值的子句后添加一个fail子句。我们将使用not规则的定义来说明fail的用法。

```
not(X) :- X, !, fail.  % what happens if ! is not used?
not(_).
```

顾名思义，规则 not(X) 在 X 为真时应返回假，在 X 为假时应返回真。在定义中，如果 X 为真，将执行cut (!) 子句，它也会返回真，然后执行fail子句，这将失败。为什么在fail之前需要cut？有了cut，在失败子句后搜索将继续。cut将移除所有回溯点，因此在失败子句后搜索不会继续。

另一方面，如果 X 为假，cut 和 fail 都不会执行，因此将执行下一个 not(X) 子句。由于它没有条件，它总是成功并返回真。第二个 not 规则中使用了匿名变量，以防止“单例”变量警告。

现在我们用一个示例来说明not规则的用法，其中not规则已高亮显示。

```
% facts
female(elaine).
female(jane).
female(sarah).
male(conrad).
male(joe).
married(luke).
married(mike).
father_of(andrew, conrad).
father_of(luke, mike).
father_of(mike, andrew).
mother_of(elaine, sarah).
mother_of(jane, edith).
mother_of(jane, mike).
% Rules
not(P) :- P, !, fail.
not(_).
is_male(X) :- father_of(X, _); male(X).
is_female(X) :- mother_of(X, _); female(X).
bachelor(X) :- is_male(X), not(married(X)).
grandmother_of(X, Z) :- mother_of(X, Y),
(mother_of(Y, Z); father_of(Y, Z)).
familyquestions :-
grandmother_of(X, andrew),
write('The grandmother of andrew is '),
write(X), nl,
father_of(Y, mike),
write(Y), write(' is the father of mike'), nl,
bachelor(Z), write(Z), write(' is a bachelor'), nl.
```

使用家庭问题作为目标 ?- familyquestions，将生成以下输出：

```
?- familyquestions.
The grandmother of andrew is jane
luke is the father of mike
andrew is a bachelor
true ? ;
conrad is a bachelor
true ? ;
joe is a bachelor
```

### 5.6.3 Repeat

现在我们来看下一个控制结构 repeat，它总是成功，并且每次执行时都会添加一个回溯点。图5.9展示了repeat的一个简单应用，它会创建一个无限循环：当执行repeat时，会创建一个回溯点并且repeat成功。然后，控制进入循环体以“做些什么”。在末尾，执行内置谓词 fail。fail谓词只做一件事：失败（返回假）。由于规则失败，它会自动返回到最新的回溯点。当控制返回到回溯点时，该回溯点会被移除。但是，当执行repeat时，会创建一个新的回溯点。因此，循环将永远重复。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_342_0.png)

图5.9. `repeat` 每次执行时都会添加一个回溯点。

下面的程序给出了此应用的示例。该程序会反复从键盘获取一个可打印字符，并将该字符写入屏幕。

```
get_forever :-
    repeat,
    get(X),        /* add a backtracking point */
    write(X),      /* enter a printable char */
    nl,
    fail.          /* to return to last backtracking point. */
```

如果末尾没有 `fail` 谓词，该规则将成功且不会自动返回到 `repeat`。只有在输入分号后，它才会返回到 `repeat`。

现在来看 `repeat` 的另一个应用，它创建一个循环，并在满足某个条件时退出循环。

```
get_digit(X) :-
    repeat,        /* add a backtracking point */
    write('enter a digit'),
    nl,
    get0(XI),      /* get any character */
    XI > 47,       /* will fail if not digit */
    XI < 58,
    X is XI - 48,
    !.             /* remove backtracking points */
```

当执行规则 `get_digit(X)` 时，第一个条件是 `repeat`，它成功并添加一个回溯点。谓词 `write` 和 `nl` 总是成功。然后从键盘输入一个字符并实例化为 `XI`。如果 `XI` 是一个数字，其ASCII值必须在48到57之间。如果满足这两个边界条件，则将ASCII值转换为它所代表的值。然后执行 `cut`，它移除由 `repeat` 创建的回溯点。因此，循环退出。另一方面，如果其中一个边界条件为假（即输入了非数字字符），复合条件失败，它将返回到回溯点，并开始循环的另一次迭代。




## 5.7 Prolog在语义Web中的应用

Web最初是为人类用户检索信息而构建的。虽然Web的很大一部分是机器可读的，但数据并非机器可理解的。由于当今Web上的信息量巨大，手动管理和检索信息已不再可能。解决方案是使用元数据来描述Web上包含的数据。

正如W3C（W3C联盟）所定义的，语义Web是Web信息未来的一个愿景，即对Web上可用的信息赋予明确含义，以更好地支持Web信息的自动处理和集成。如果我们认为当前Web是一个用于分布式展示的去中心化平台，那么语义Web就是一个用于分布式知识的去中心化平台。本体论是实现语义Web的关键技术。

“本体论”一词源自哲学领域，在那里它指对存在的系统性解释。在计算机科学中，本体论是对某个领域中的术语/对象及其之间关系的形式化规范。从技术角度看，本体论定义了一套元素的通用词汇，其中元素的含义通过其关系、属性和特征（例如，同义词和反义词）来描述，以及使用该词汇的语句的结构。

共享表示对于数据的共同理解和沟通至关重要。本体论定义了知识表示和领域概念化的结构。它以通用方式描述领域知识，并提供对某个领域的共识性理解。

本体论包括特定领域中基本概念的机器可理解定义，其目的是

- 在使用该信息的人员或软件代理之间共享对信息结构的共同理解；
- 使领域假设显式化，并实现领域知识的重用；
- 将领域知识与操作知识分离；
- 实现领域知识的分析和推理。

目前用于实现本体论的语言包括RDF（资源描述框架）、OWL（Web本体语言）和Prolog。RDF和OWL有能力表示知识，但没有处理知识的计算能力。Prolog既有表示知识的能力，也有处理知识的能力。

Prolog是一种成熟的高级逻辑和声明式编程语言。它是为人工智能设计的，是实现本体论（语义Web）的自然选择。Prolog程序具有内置数据库以及数据处理和推理的能力。RDF和OWL中的语句可以轻松翻译为Prolog语句。Prolog已被用于实现RDF和OWL解析器，例如，

- SWI-Prolog RDF 解析器：http://www.swi-prolog.org/
- Thea：Web本体语言 - OWL解析器，适用于[SWI] Prolog http://www.semanticweb.gr/TheaOWLParser/

图5.10展示了在RDF中表示知识的示例。其XML表示如下，这是一个三元组列表。

```
<?xml version="1.0"?>
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
xmlns:cs="http://venus.eas.asu.edu/WSRepository/xml/Courses.rdf">
<rdf:Description rdf:about="professors">
<cs:subsume rdf:resource="faculty"/>
<cs:includes rdf:resource="Mary"/>
</rdf:Description>
<rdf:Description rdf:about="SOC">
<cs:taughtOn>Mon and Wed</cs:taughtOn>
<cs:taughtIn>Room220</cs:taughtIn>
<cs:member rdf:resource="seniorCourses"/>
</rdf:Description>
<rdf:Description rdf:about="seniorCourses">
<cs:subsume rdf:resource="courses"/>
</rdf:Description>
...
</rdf:RDF>
```

如图5.10所示，RDF表示可以轻松地表示为Prolog事实。数据的处理可以用Prolog规则编写。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_344_0.png)

图5.10. RDF语句的图形表示。

## 5.8 总结

本章描述了逻辑编程的基本概念和基本编程技术。它涵盖了：

- Prolog的基本概念和执行模型使用类似C的伪语言描述，这有助于理解Prolog规则和问题求解过程。
- Prolog程序的结构。在词法层面：Prolog变量的组成；在语法层面：构建事实、规则和目标的语法；在上下文结构层面：变量的实例化和作用域；在语义层面，有两种不同的编程模型：基于数据库的统一模型和算术模型。
- **递归规则和递归的应用**：在C和Scheme章节中讨论的“精彩四人组”抽象方法可以应用于Prolog递归编程。
- 列表和列表操作：本节与Scheme章节中的列表操作有许多共同之处。比较了Prolog列表和Scheme列表，并使用Scheme中定义的对类型来解释Prolog中使用的不同列表表示。
- 详细解释了Prolog的流程控制结构，包括cut、fail和repeat的应用。
- 最后，Prolog在语义Web中的应用。

在本体论、语义Web和大数据分析的背景下，逻辑编程语言变得越来越重要。

## 5.9 作业、编程练习和项目

1. 选择题。每个问题只能选择一个答案。如果多个答案都可接受，请选择最佳答案。

1.1 以下哪种编程语言最贴近存储程序概念？

- [ ] C
- [ ] Lisp
- [ ] Scheme
- [ ] Prolog

1.2 Prolog基于

- [ ] Lambda演算
- [ ] 谓词逻辑
- [ ] 图灵机
- [ ] 布尔逻辑

1.3 Prolog程序中有三种子句：事实、规则和目标。

- [ ] 事实可以被视为规则的特例。
- [ ] 事实可以被视为目标的特例。
- [ ] 规则可以被视为事实的特例。
- [ ] 规则可以被视为目标的特例。

1.4 以下哪种机制不能用于在Prolog规则内的子句之间传递值？

- [ ] 按值调用
- [ ] 按别名调用
- [ ] 返回值
- [ ] 以上都不能

1.5 如果要从Prolog规则中传出多个值，以下哪种方法是有效的？

- [ ] 在谓词中使用多个return语句。
- [ ] 使用单个return语句返回一个包含所需多个值的列表。
- [ ] 使用多个命名变量来保存这些值。
- [ ] 使用多个未命名变量来保存这些值。

1.6 当目标子句和事实统一时，如果

- [ ] 它们的谓词相同。
- [ ] 它们的参数个数相同。
- [ ] 它们的对应参数匹配。
- [ ] 以上全部为真。

1.7 谓词的参数个数是

- [ ] 谓词的头。
- [ ] 谓词的颈。
- [ ] 谓词的体。
- [ ] 谓词的参数个数。

1.8 Prolog变量的作用域在

- [ ] 单个规则内。
- [ ] 规则中的单个子句内。
- [ ] 事实/规则库内。
- [ ] 下一条规则的体内。

1.9 Prolog规则的循环定义

- [ ] 是一种应被 discourage 的命令式特性。
- [ ] 会对每个目标造成死循环。
- [ ] 在找不到匹配时会造成死循环。
- [ ] 氡不会造成死循环。

1.10 Prolog中的匿名变量是一个

- [ ] 常量。
- [ ] 占位符。
- [ ] 谓词。
- [ ] 问题。

1.11 执行以下Prolog目标时的输出是什么？
?-member(apple, [orange, apple, pear]).

- [ ] true?
- [ ] X = apple
- [ ] [apple, pear]
- [ ] 以上都不是

1.12 假设Prolog事实库中有以下事实：
child_of(mary, [amy, david, conrad]).
执行以下Prolog目标时的输出是什么？
?- child_of(mary, [amy | T]).

- [ ] T = [amy, david, conrad]
- [ ] T = [david, conrad]
- [ ] T = david, conrad
- [ ] T = conrad

1.13 假设Prolog事实库中有以下事实：
child_of(mary, [amy, david, conrad]).
执行以下目标时的输出是什么？
?- child_of(mary, [amy | [H | [conrad]]]).

- [ ] H = [amy]
- [ ] H = [david]
- [ ] H = david
- [ ] H = [amy, conrad]

1.14 执行以下Prolog目标时的输出是什么？
?- member(X, [81, 25, 9, 29]), Y is X*X, Y<400.

- [ ] X = [81, 25, 9, 29]
- [ ] X = 9 Y = 29
- [ ] X = 9 Y = 81
- [ ] X = 81 Y = 400

1.15 给定以下Prolog递归规则：
foo(X, [X]).
foo(X, [ _ | T]) :- foo(X, T).
这些规则查找

- [ ] 列表的最后一个元素。
- [ ] 列表的长度。
- [ ] 一个元素是否是列表的成员。
- [ ] 列表中所有成员的和。

1.16 当Prolog正在搜索可能的匹配并遇到cut“！”时，

- [ ] 所有现有的回溯点将被删除。
- [ ] 所有现有的递归退出点将被删除。
- [ ] 所有现有的回溯点和递归退出点将被删除。
- [ ] 现有的回溯点和递归退出点都不会被删除。

1.17 内置谓词cut (!)的作用是什么？

- [ ] 立即停止搜索。
- [ ] 删除所有现有的回溯点。




- 在找到第一个匹配项后停止搜索。
- 删除所有回溯和递归退出点。

### 1.18 内置谓词 `fail` 的作用是什么？

- 跳转到之前的 repeat 谓词。
- 返回 false。
- 删除一个回溯点。
- 立即停止搜索。

### 1.19 内置 Prolog 谓词 `repeat` 总是

- 立即失败。
- 成功并添加一个回溯点。
- 在数据库末尾失败。
- 当第二次被访问（执行）时失败。

### 1.20 以下代码的作用是什么？

```
go :- repeat, get(X), write(X), nl, fail.
```

- 它从键盘读取一个字符并打印它。
- 它反复从键盘读取字符并打印。
- 它从键盘读取一个字符并打印它，如果字符是数字则退出。
- 它从键盘读取一个字符并打印它，如果字符不可打印则退出。

### 1.21 语义 Web 和句法 Web 之间的关键区别是什么？

- 语义 Web 对提交到 Web 的页面执行语义检查。
- 语义 Web 启用基于关键字的搜索。
- 语义 Web 更好地支持 Web 信息的自动处理和集成。
- 语义 Web 基于 Prolog。

### 1.22 Prolog 与语义 Web 有何关系？

- Prolog 常被用作标记语言来描述语义 Web。
- Prolog 常被用于编写语义描述语言的解析器。
- Prolog 是一种面向服务的编程语言。
- 所有 Prolog 程序都是语义 Web。

### 2. 在调用函数（caller）和被调用函数（callee）之间存在多种数据传递机制：按值传递、按别名传递、返回值和全局变量（全局名称）。命令式语言 C、函数式语言 Scheme 和逻辑语言 Prolog 分别支持哪些数据传递机制？请画一张表格来总结这三种语言支持的机制。

### 3. Prolog 中的命名变量和未命名（匿名）变量是什么？它们有什么区别？

### 4. Prolog 的作用域规则是什么？

### 5. 命令式、函数式和逻辑编程语言中的变量有什么区别？

### 6. Prolog 程序是如何执行的？匹配的定义是什么？

### 7. 什么是循环定义？循环定义的后果是什么？在家庭数据库中，如果定义以下规则，会出现问题吗？将这些规则放入家庭数据库并进行测试。

sister(X, Y) :- sister(Y, X).
brother(X, Y) :- brother(Y, X).
parent_of(X, Y) :- child_of(Y, X).
child_of(X, Y) :- parent_of(Y, X).

### 8. 循环定义的规则与正确定义的递归规则有什么区别？递归规则会导致死循环吗？如何在递归规则的定义中避免死循环？

### 9. 规则中子句的顺序重要吗？事实/规则库中事实和规则的顺序重要吗？

### 10. 如何设计递归规则？以下设计过程是否正确？
(1) 制定规模-N问题：选择谓词名称和适当的参数，用于保存返回值和规则的输入值。
(2) 设计停止条件（通常为 N = 0 或 N = 1）及其解。
(3) 假设你已经找到了同一问题规模 N1 的解，其中 N1 < N。
(4) 使用规模-N1 问题的解来定义规模-N 问题的解。
(5) 使用第 4 章讨论的“汉诺塔”问题作为示例，验证上述设计过程。

### 11. 使用 BNF 表示法，Prolog 列表可以递归定义如下：
<list> ::= [], 其中 [] 是空列表
<list> ::= [<X> | <Y>], 其中 X 是变量或值，Y 是列表。
在定义中，[<X> | <Y>] 可以被视为第 4 章中 Scheme 定义的对子。

### 11.1 描述可用于简化 Prolog 列表的简化规则。

### 11.2 应用简化规则将 [1 | [2 | [3 | []]]] 简化为 [1 2 3]。

### 11.3 结构 [[1 | 2] | [3 | [4 | 5]]] 是一个有效的 Prolog 列表吗？请解释你的答案。

### 12. 定义一个规则，返回两个列表的公共成员。手动跟踪执行过程并使用 trace 例程进行跟踪。比较两个跟踪。规则的格式为
common(X, List1, List2)

### 13. 定义一个规则，返回给定金额 S 的找零（25 美分、10 美分、5 美分和 1 美分硬币的数量），其中 0 <= S <= 100。规则的格式为
change(S, Q, D, N, P)

### 14. 给定以下 Prolog 事实库。`familyquestions` 规则实际上是一个复合问题。它会导致许多目标（问题）被调用。你可以将问题视为解决你想要解决的问题的“主”程序。但是，由于各个问题通过“和”关系连接，如果对任何一个问题给出“否”回答，复合问题将停止。你可以使用“或”关系连接一些问题。在这种情况下，如果对任何一个问题给出“是”回答，复合问题将停止。
/* 家庭事实。它由事实和规则组成。*/

```
/* Facts */
male(luke).
male(mike).
female(sarah).
mother_of(jane, elaine).
mother_of(jane, mike).
father_of(mike, andrew).
father_of(andrew, conrad).
father_of(luke, mike).
/* Rules */
grandmother_of(X, Z) :-
    mother_of(X, Y),
    (mother_of(Y, Z); father_of(Y, Z)).
familyquestions :-
    grandmother_of(X, andrew),
    write('The grandmother of Andrew is '), write(X), nl,
    father_of(Y, mike),
    write(Y), write(' is the father of mike'), nl, nl.
```

#### 14.1 在 Unix 操作系统下使用文本编辑器输入程序，并将文件保存为 family.pl。你可以在 PC 上输入程序并上传到 Unix 服务器。你也可以在 PC 上输入程序并上传到 Unix 服务器上的 prolog 目录中。

### 14.2 使用 Prolog 命令编译程序：
> gplc family.pl

### 14.3 通过执行 Unix 命令 gprolog 进入 GNU Prolog。

### 14.4 通过键入 GNU Prolog 命令执行程序 family
|?- [family].

### 14.5 询问一些问题，例如，
|?- male(luke).
|?- male(X).
|?- grandmother_of(jane, mike).

```
:- grandmother_of(jane, X).
:- grandmother_of(X, mike).
:- familyquestions. /* This will call all questions in the rule. */
```

### 14.6 在 familyquestions 程序中，将第一个“nl”语句（换行）后的“和”运算符“，”更改为“或”运算符“;”，并观察输出有什么不同。

### 14.7 手动跟踪以下目标的执行过程。列出跟踪中涉及的所有语句及其执行顺序。
|?- grandmother_of(jane, andrew).

### 14.8 添加以下规则集，以扩展成员之间的关系：brother、sister、grandfather、grandparent、greatgrandfather。

### 14.9 向事实库中添加 30 个事实，以显示家庭成员之间的关系。这些事实必须确保在事实上定义的每个规则对于至少一组参数都能返回 yes 值。

### 14.10 编译扩展后的程序，并使用 GNU Prolog 命令至少询问 10 个不同的问题，这些问题中也要使用变量。

### 14.11 在事实库末尾添加一个名为 morequestions 的规则，以包含你测试过的 10 个问题。包含足够的 write 语句，以便打印各个问题的答案。确保复合问题可以终止（不会导致“死循环”）。

### 14.12 重新编译程序并调用以下目标。
|?- morequestions.

### 15. 定义递归规则来计算数学函数。

#### 15.1 计算 addexp(X, Y, N) = (X + Y)^N，其中 X、Y 和 N 是非负整数，且 X、Y 和 N 不能同时为 0，因为 0^0 未定义。你必须添加一个参数来存储返回值。

#### 15.2 使用不同的输入集（测试用例）测试你的程序，并验证（例如，使用计算器）答案的正确性。给出你测试过的五组输入-输出。

#### 15.3 计算 fe(X, Y, N) = ((X + Y)^N)！。该函数必须调用你在问题 15.1 中设计的函数。你必须包含所有使用的函数。

#### 15.4 使用不同的输入集（测试用例）测试问题 15.3 中的程序，并验证（例如，使用计算器）答案的正确性。给出你测试过的两组输入-输出。

### 16. Ackermann 函数对非负整数 m 和 n 递归定义如下：

```
A(s, t) = \left\{\begin{array}{ll} t + 1, & \text{if } s = 0 \\ A(s - 1, 1), & \text{if } s > 0 \text{ and } t = 0 \\ A(s - 1, A(s, t - 1)), & \text{if } s > 0 \text{ and } t > 0 \end{array}\right.
```


注意：阿克曼函数是一个增长极快的函数。即使 m 和 n 取值为 4，也会产生一个极大的数字。因此，在测试程序时，请使用较小的 m 和 n 值，例如 1、2 或 3。

遵循绝妙四步抽象方法，在 Prolog 规则中实现该函数。

- 16.1 定义规模为 n 的问题。
- 16.2 定义停止条件和返回值。
- 16.3 定义规模为 m 的问题。
- 16.4 从规模为 m 的解构建规模为 n 的解。
- 16.5 给出可用于计算任何给定整数 N >= 0 的阿克曼函数的完整规则。

17. 根据图 5.11 给出的树结构创建一棵家谱。在家谱中，水平边表示配偶关系。左侧为女性，右侧为男性。自上而下的边表示亲子关系。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_352_0.png)

### 图 5.11. 家谱的结构。

- 17.1 根据给定的家谱树结构，使用 father_of(a, b) 和 mother_of(a, b) 事实定义事实库。你可以添加更多事实，且树中添加的名称必须互不相同。
- 17.2 定义规则 sibling(X, Y)，如果 X 和 Y 有相同的父母则返回 yes，其中 X 和 Y 可以不同（例如，sibling(mike, mike) 必须返回 no）。
- 17.3 定义递归规则 depth(D, X)，其中 D 是从根到 X 的层数。根的深度为 0。
- 17.4 基于深度关系，定义规则 cousin1(X, Y)，如果 X 和 Y 具有相同深度则返回 "yes"。注意，这种堂亲关系与“堂亲”一词的含义略有不同。在此定义中，兄弟姐妹也是堂亲。
- 17.5 定义递归规则 cousin2(X, Y)，不使用深度关系。提示：使用问题中的 parent 规则。
- 17.6 定义名为 `treequestions` 的规则，它将调用你定义的所有规则一次。确保规则 `treequestions` 中的所有调用都会被执行。

# 第 6 章

# 面向服务计算范式的基础

讨论了四大主要编程范式后，本章介绍了新兴面向服务计算（SOC）范式的基础，包括基于该范式的基本概念、原则、编程以及软件开发流程。作为准备，我们首先简要介绍 C#。由于 C# 与 C++ 和 Java 密切相关，学习这门语言应该很直接。本章的重点不在于语言，而在于提出一种新的软件开发方式的范式。

## 6.1 C# 简介

C# 是一种面向对象的编程语言，是当今用于编写 Web 服务（WS）的主要语言之一。事实上，面向服务应用程序的组成服务（组件）是面向对象的。面向对象的类被包装在开放标准接口中以成为服务。面向服务应用程序由不同服务提供商的服务组成。

### 6.1.1 C# 和 Visual Studio 入门

要开始使用 C# 和 Visual Studio，请输入以下打印字符串“你好，世界！”的程序：

```
using System;
public class MyFirstClass {
    public static void Main() {
        Console.WriteLine("Hello, World!");
    }
}
```

要在 Visual Studio 上执行此 C# 程序，可以按照以下简单步骤操作：

- 1. 从 Windows “开始”菜单启动 Visual Studio。
- 2. 选择 Visual Studio 菜单“文件 - 新建 - 项目...”。将弹出“新建项目”对话框，在其中你可以选择不同的语言，包括 C/C++、J#（Java）和 C#。
- 3. 一旦在左侧框中选择了 C#，你可以进一步选择模板以便于开发想要的应用程序。例如：
  - a. 选择“控制台应用程序”以启动基于文本和命令行的编程模板。
- 4. 在同一对话框底部，你可以为项目选择名称，选择要保存项目的位置（目录），并选择解决方案名称。你可以将多个项目放在同一解决方案中。
- 5. 单击确定。

将创建带有适当库（取决于你选择的模板）的项目模板。如果你选择了 C#，可以在启动新项目时创建的扩展名为 .cs 的文件中键入 C# 程序。

以下程序展示了一个更复杂的示例。该程序管理举重比赛的分数/重量。用户需要输入四名选手的姓名和举起的重量，程序将打印获胜者的姓名和重量。

```
using System;
class Tournament {
 static void FindWinner(string[] N, Int32[] W) {
 if (W[0] > W[1])
 if (W[0] > W[2])
 if (W[0] > W[3])
 Console.WriteLine(N[0]+" wins with weight = "+W[0]);
 else
 Console.WriteLine(N[3]+" wins with weight = "+W[3]);
 else
 if (W[2] > W[3])
 Console.WriteLine(N[2]+" wins with weight = "+W[2]);
 else
 Console.WriteLine(N[3]+" wins with weight = "+W[3]);
 else
 if (W[1] > W[2])
 if (W[1] > W[3])
 Console.WriteLine(N[1]+" wins with weight = "+W[1]);
 else
 Console.WriteLine(N[3]+" wins with weight = "+W[3]);
 else
 if (W[2] > W[3])
 Console.WriteLine(N[2]+" wins with weight = "+W[2]);
 else
 Console.WriteLine(N[3]+" wins with weight = "+W[3]);
 }
 static void Main() {
 // Declare variables (memory spaces)
 Int32 i, N = 4; // N is the number of players
 Int32[] Weights; // Declare a reference to an array of int
 string Num, Weight;
 string[] Names; // Declare a reference to an array of string
 Names = new string[N]; // Create an array object
 Weights = new Int32[N]; // Create an array object

 for (i=0; i<N; i++) {
 Console.WriteLine("Enter the name and weight of Player {0}",
 i);
 Names[i] = Console.ReadLine(); // read the name
 Weight = Console.ReadLine(); // read the weight in a string
 Weights[i] = Convert.ToInt32(Weight); // Convert string to int
 }
 FindWinner(Names, Weights);
 }
 }
```

该程序说明了典型程序的许多重要问题，包括输入、输出、字符串转整数；声明整数、字符串、整数数组引用和字符串数组引用；创建数组对象；循环、定义静态函数；以及参数传递和函数调用。程序中的注释提供了更详细的说明。

C# 继承了 C/C++ 语言家族的大部分语法，并支持 Java 支持的大多数特性。它是强类型的，具有自动垃圾回收和一套丰富的功能，使面向对象和面向服务软件的开发者都能受益。从 C++ 程序员的角度来看，这种功能引入了这门庞大语言的一个小子集。

### 6.1.2 C++ 与 C# 的比较

表 6.1 比较和对比了 C++ 和 C# 的主要特性。可以看出，C# 像 Java 一样朝着自动管理方向发展，同时尽可能保留 C++ 特性。

### 6.1.3 命名空间和 using 指令

命名空间用于对一组类进行分组，“using namespace”也用于引用命名空间中的类，以便在程序中作为库函数使用。以下代码片段展示了 C# 程序的非常基本的代码模板：

```
using <namespace> // using existing namespace as library
namespace myNamespace1 // define my own namespace
class myclass1 {
public static void Main() {
...
}
class myclass2 {
public double PiValue() {
...
}
}
```

C# 中不存在 C/C++ 的头文件。相反，使用命名空间来引用库和类的组。程序员可以定义命名空间以防止类命名冲突，以及引用定义 .Net Framework SDK 的命名空间。例如：

```
namespace VirtualStore {
namespace Customer {
//define customer classes
class ShoppingCartOrder { ... }
}
```



```
}
namespace Admin {
//define administration classes
class ReportGenerator() { ... }
}
```

| 特性 | C++ | C# |
| :--- | :--- | :--- |
| main() | 全局函数 | 类中的公共静态函数 |
| 库函数的使用 | 头文件（#include 指令）和 using 指令可用。 | 不可使用头文件。using 指令用于引用其他命名空间中的类型。 |
| 预处理器指令 | 允许预处理器指令和宏。 | 允许预处理器指令，但不能创建宏。指令可用于条件编译。 |
| 全局函数或变量 | 允许 | 不允许。必须包含在类型声明中（如 class 或 struct）。 |
| 继承 | 允许多重继承。 | 一个类只能从一个基类继承实现。但是，类或接口可以实现多个接口。 |
| 重写 | 声明重写函数不需要 override 关键字。 | 声明重写方法需要 override 关键字。 |
| 垃圾回收和析构函数 | 没有自动垃圾回收器。析构函数自动调用，但程序员可以调用析构函数。 | 有自动垃圾回收器。程序员不能调用析构函数。 |
| long 类型 | 32 位 | 64 位 |
| 数组声明 | 方括号 "[]" 出现在数组变量后，例如，int myArray[] = { 1, 2, 7 }; | 方括号 "[]" 出现在数组类型后，例如，int[] myArray = {1, 2, 7}; |
| 字符串 | 带终止符的字符数组。 | 定义了字符串类型。可以使用 == 和 != 比较两个字符串对象。 |
| 指针 | 允许 | 指针仅在不安全模式下允许。 |
| switch 语句 | 支持从一个 case 标签穿透到另一个。使用 break 退出。 | 不支持从一个 case 标签穿透到另一个。 |
| foreach 语句 | 不允许 | 用于遍历数组和集合。 |

表 6.1. 比较 C++ 和 C# 的特性。

`using` 指令告诉编译器在哪里搜索应用程序中使用的命名空间类的成员方法的定义。例如：

```
using VirtualStore;
using System.Windows.Forms;

An alternative to using directives is to fully qualify each single reference like this:
private System.Windows.Forms.Button Button1;
```

### 6.1.4 C# 中的队列示例

要了解 C++ 和 C# 之间的具体差异并开始编写 C# 程序，我们介绍第 3.1 节中给出的 Queue 示例的 C# 版本。从此示例中，您可以看到在学习 C++ 后，开始使用 C# 很容易。

```
using System;
namespace ConsoleApplication1
{ // class is defined within curly bracket
class Queue {
private int[] buffer;
private int queue_size;
protected int front;
protected int rear;
public Queue() { // constructor
front = 0; rear = 0; queue_size = 10;
buffer = new int[queue_size];
}
public Queue(int n) { // constructor
front = 0; rear = 0; queue_size = n;
buffer = new int[queue_size];
}
public void enqueue(int v) {
if(rear < queue_size) buffer[rear++] = v;
else if(compact()) buffer[rear++] = v;
}
public int dequeue() {
if(front < rear) return buffer[front++];
else {
Console.WriteLine("Error: Queue empty");
return -1;
}
}
private bool compact() {
if(front == 0) {
Console.WriteLine("Error: Queue overflow");
return false;
}
else {
for(int i = 0;i < rear-front; i++)
buffer[i] = buffer[i+front];
rear = rear - front;
front = 0;
}
rear = front = 0;
return true;
}
static void Main( ) {
    Queue Q2 = new Queue(4);
    Q2.enqueue(12); Q2.enqueue(18);
    int x = Q2.dequeue( ); int y = Q2.dequeue( );
    Console.WriteLine("X = {0}, Y = {1} ", x, y);
    Console.ReadLine( );
}
}
```

如果将此程序与第 3.1 节中的 C++ 程序进行比较，您可以看到两个程序非常相似，C# 不难学。

### 6.1.5 C# 中的类和对象

与 Java 类似，所有 C# 应用程序都需要一个唯一的程序入口点，即 Main 方法，作为类中的成员方法实现。这与 C++ 不同，在 C++ 中，Main 是一个必须位于任何类之外的函数。在 C# 程序中，Main 的位置由编译器确定，由哪个类定义 Main 无关紧要。Main 必须定义为 static，可选地接收参数或返回值。可选的 public 访问修饰符通知 C# 编译器任何人都可以调用此方法。必需的 static 关键字意味着 Main 的调用不需要对象实例。

类是一种用户定义的类型，也是该类型变量的功能蓝图。对象是指向该类的带有已分配内存的命名引用。使用 new 函数实例化类会创建一个实例或对象，其中有关成员方法和其他成员的信息分配在堆上。对于 C++ 和 C#，引用类型的变量存储查找这些类成员所需的堆地址。类成员包括类内定义的任何内容，例如变量、常量和函数。

在 C# 中，访问静态对象的成员与 Java 类似，使用类名和“.”点运算符

```
<className>.<memberName>
Console.WriteLine("Hello World!");
```

其中 memberName 分别是方法调用或变量名。

访问引用对象的成员也与 Java 类似，使用“.”点运算符

```
<referenceName>.<memberName>
time.printStandard();
```

其中 memberName 分别是方法调用或变量名。

C++ 提供了定义对象的第二种方式，不是作为堆上的引用类型，而是作为栈上的局部类型。这通过不使用 new 函数直接实例化来完成。在 C# 中，new 关键字是创建对象实例的唯一方式。

类语法可以使用以下语法图描述，其中方括号中的项为可选。

```
[attributes][modifiers] class <className> [: baseClassName]
{
    [class-body]
};[]
```

属性可以被视为程序员可以附加到类、成员、参数或其他代码元素上的内联注释和声明性语句。通过名为反射的库，这些额外信息可以在运行时由其他代码检索和使用。属性提供了一种将信息与声明关联的通用手段，是许多场景中的强大工具。

访问修饰符 public、protected 和 private 在 C# 和 C++ 中具有等效语义。如果没有显式定义访问修饰符，C# 和 C++ 都默认为 private。

其他可能的方法修饰符包括 sealed、override 和 virtual，以及处理类继承功能和作用域的类修饰符 abstract。

在 C++ 中，程序员可以选择在类声明内部或使用作用域解析运算符在类声明外部定义类成员。在 C# 中，程序员必须在该类的花括号内定义所有类成员。将相关对象分组在同一类中的简单理念旨在创建更模块化的代码包。

面向对象编程的一个关键特性是将应用程序分解为多个类。其中一个类将包含 Main() 方法，而其他类将包含可重用的成员和方法。

让我们考虑一个帮助个人准备旅行的程序，包括计算所需的美元和当地货币金额以及将当地温度转换为华氏度。该程序分解为四个类，如图 6.1 所示。

图 6.1. 将问题分解为多个类。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_360_0.png)

实现旅行准备的示例代码如下。类 myCost 中给出了一个带参数的构造函数。由于该参数由类中的多个成员函数使用，因此通过构造函数传递参数更高效。当对象由 new 函数实例化时，参数值将传递给对象。另一方面，我们不需要为其他两个类 CurrencyConversion 和 TemperatureConversion 提供构造函数。在这些类中，参数仅由一个成员函数使用，因此我们可以直接将参数传递给成员函数，而不是创建数据成员来保存参数值。

```
using System;
```



class TravelPreparation { // Main Class
static void Main(string[] args) { // The main method
Console.WriteLine("Please enter the number of days you will travel");
String str = Console.ReadLine(); // read a string of characters
Int32 daysToStay = Convert.ToInt32(str); // Convert string to integer
myCost usdObject = new myCost(daysToStay); // Create an object
int usdCash = usdObject.total(); // Call a method in the object
Console.WriteLine("Please enter the country name you will travel to");
String country = Console.ReadLine();
CurrencyConversion exchange = new CurrencyConversion();
Double AmountLocal = exchange.usdToLocalCurrency(country, usdCash);
Console.WriteLine("The amount of local currency is: " + AmountLocal);
Console.WriteLine("Please enter the temperature in Celsius");
str = Console.ReadLine();
Int32 celsius = Convert.ToInt32(str);
TemperatureConversion c2f = new TemperatureConversion();
Int32 fahrenheit = c2f.getFahrenheit(celsius);
Console.WriteLine("Local temperature in Fahrenheit is: " + fahrenheit);
}
}
class myCost {
private Int32 days; // Data member
public myCost(Int32 daysToStay) { // Parameter passed into the class
days = daysToStay; // through the constructor, which is
} // used to initialize the data member
private Int32 hotel() {
return 100 * days; // Parameter value used in all methods
}
private Int32 rentalCar() {
return 30 * days; // Parameter value used in all methods
}
private Int32 meals() {
return 20 * days; // Parameter value used in all methods
}
public Int32 total() {
return hotel() + rentalCar() + meals();
}
}
class CurrencyConversion {
public Double usdToLocalCurrency(String country, Int32 usdAmount) {
switch (country) {
case "Japan": return usdAmount * 117;
case "EU": return usdAmount * 0.71;
case "Hong Kong": return usdAmount * 7.7;
case "UK": return usdAmount * 0.49;
case "South Africa": return usdAmount * 6.9;
    default: return -1;
    }
}
class TemperatureConversion {
    public Int32 getFahrenheit(Int32 c) {
        Double f = c * 9 / 5 + 32; return Convert.ToInt32(f);
    }
    public Int32 getCelsius(Int32 f) {
        Double c = (f - 32) * 5 / 9; return Convert.ToInt32(c);
    }
}
}

本程序中使用的类是合成的。在后续章节中学习SOC时，我们将展示如何通过互联网访问远程对象，这些对象称为WS，提供实时服务，例如获取给定位置的温度和实际货币汇率。

## 6.1.6 参数：使用ref和out按引用传递

在C#中，按引用传递参数（即允许接收方法永久更改值）是通过ref关键字完成的，如下示例所示：

```
using System;
class Point {
    public Point(int x) {
        this.x = x;
    }
    public void GetPoint(ref int x) {
        x = this.x; // this.x refers to the class member
    }
    int x;
}
class Test {
    public static void Main() {
        Point myPoint = new Point(10);
        int x = 0;
        myPoint.GetPoint(ref x); //x = 10
    }
}
```

C#提供了按引用传递参数的第二种方式，即使用out关键字。out关键字允许按引用传递未初始化的参数。

```
using System;
class Point {
    public Point(int x) {
        this.x = x;
    }
    public void GetPoint(out int x) {
        x = this.x;
    }
    int x;
}
class Test {
    public static void Main() {
        Point myPoint = new Point(10);
        int x;
        myPoint.GetPoint(out x);    //x = 10
    }
}
```

## 6.1.7 基类和构造函数

C#在类头中定义父类时遵循C++模型。一个类最多只能继承自一个基类。定义基类和调用基类构造函数的C#语法可能如下所示：

```
class CalculatorStack: stack {
    public CalculatorStack(int n) :stack(n) {
        ...
    }
}
```

## 6.1.8 构造函数、析构函数和垃圾回收

与C++类似，如果程序员没有定义构造函数，C#会为每个类创建一个默认构造函数。这确保了类的成员变量被设置为适当的值，而不是指向随机垃圾值。一个类可以有多个重载的构造函数。构造函数头语法包括public修饰符和类名，后跟零个或多个参数。构造函数在类对象实例化时自动调用，且不返回值。

一般来说，析构函数释放对象持有的对其他对象的引用。在C++中，程序员负责实现类析构函数，以在对象不再被引用后释放堆内存。如果没有手动清理，内存泄漏最终可能导致系统崩溃。C#通过自动对象清理和.NET垃圾回收器（GC）跟踪所有内存分配来避免这一潜在问题。GC是非确定性的。它不会通过持续运行来占用处理器时间，仅在堆内存不足时运行。在某些情况下，C#程序员希望手动释放资源；例如，在处理非对象资源（如数据库连接或窗口句柄）时。为了确保确定性终结，可以重写Object.Finalize方法。C#没有delete函数。除此之外，重写Object.Finalize方法的语法和效果与使用C++析构函数相同，如下代码所示：

```
public class DestructorExample{
    public DestructorExample() {
        Console.WriteLine("Whooo, object instantiated!");
    }
    ~DestructorExample() {
        Console.WriteLine("Yay, destructor called!");
    }
}
```

## 6.1.9 C#中的指针

C#支持以下指针操作，C++程序员会觉得很熟悉：

- `&` 取地址运算符返回变量的内存地址。
- `*` 主要指针运算符在两种场景下使用：
  1. 声明指针变量；
  2. 解引用或访问指针指向的内存位置中的值。
- 解引用和成员访问运算符首先获取指针指向的对象，然后访问该对象的给定成员。*可以完成相同的操作。这些表达式均等同于访问指针p所指向对象的成员x。

```
(*p).x;
p->x;
```

C#保留了C/C++指针的语义，以及引用和解引用其值的语法。C#的主要区别在于，任何使用指针的代码都需要标记为unsafe。unsafe关键字用作不安全方法声明中的修饰符，并用于标记调用不安全方法的代码块。在unsafe上下文中编写的代码并不显式不安全——它只是允许程序员使用原始内存并绕过编译器类型检查。不应将不安全代码与非托管代码混淆；不安全代码中的对象仍由运行时和GC管理。

C#中的指针可以指向值类型（基本数据类型）或引用类型。但是，只能获取值类型的地址。需要注意的是，如果使用Visual Studio IDE，代码需要使用/unsafe编译器选项进行编译。

此示例说明了C#中的指针：

```
public class MyPointerTest {
    unsafe public static void Swap( int *xVal, int *yVal) {
        int temp = *xVal;
        *xVal = *yVal;
        *yVal = temp;
    }
    public static void Main(string[] args) {
        int x = 5;
        int y = 6;
        Console.WriteLine("Original Value: x = {0}, y = {1}", x, y);
        unsafe {
            Swap(&x, &y);
        }
        Console.WriteLine("New Value: x = {0}, y = {1}", x, y);
    }
}
```

控制台输出如下：

| 原始值：x = 5, y = 6 |
|----------------------|
| 新值：x = 6, y = 5 |

## 6.1.10 C#统一类型系统

C#使用统一类型系统，使每种数据类型的值都成为对象。引用类型（复杂类型）和值类型通过基类System.Object共享相同的根。值类型通过此层次结构继承了一组最小能力。以下都是有效的C#代码示例：

```
5.ToString()    //Retrieves the name of an object
b.Equals( ) == c.Equals( )    //Compares two object references at runtime
w.GetHashCode( )    //Gets the hash code for an object
4.GetType( )    //Gets the type of an object
```

由于所有类型都继承自对象，因此可以在值类型上直接使用点（.）运算符，而无需先将值包装在单独的包装类中。这解决了面向对象程序员在C++（以及Java）中必须编写的一些低效代码，即在将值类型用作引用类型之前先对其进行包装。

在C++中，如果要创建一个接受任何类型参数的方法，必须为要支持的每个值类型编写带有重载构造函数的包装类。例如：

```
class AllTypes {
    public:
    AllTypes(int w);
    AllTypes(double x);
    AllTypes(char y);
    AllTypes(short z);
    //A constructor must be overloaded for each desired type
    //retrieving a value from this class would require overloaded functions
};
class CTypesExample
{
    public Example(AllTypes& myType) {
    }
};
```

在C#中，每当在需要对象类型的地方使用值类型时，编译器会自动将值类型装箱为堆分配的包装器。装箱是编译器将值类型转换为引用类型的过程。拆箱是显式将引用类型转换回值类型。

装箱和拆箱示例1：

```
int v = 55;
Console.WriteLine("Value is: {0}", v);    //Console.WriteLine only accepts
objects
//The compiler wraps value types for you
int v2 = (int) v;    //Unboxing is like Java casting
```

装箱和拆箱示例2：

```
int v = 55;
object x = v;    //box int value type v into reference type x
Console.WriteLine("Value is: {0}", x);    // Console.WriteLine
int v2 = (int) x;    // only accepts objects
```





统一的类型系统使跨语言互操作性成为可能。类型系统的其他优势包括保证的类型安全，这是一种安全增强，其中系统中的每个类型都由运行时跟踪。总体效果是更安全、更强健的代码，主流功能创建了概念上更简单的编程模型。

## 6.1.11 C#的进一步主题

本节的目的是扩展在C++中讨论的面向对象特性。C#是一种强大的编程语言，许多书籍和网站都专门介绍了它。C#中不可或缺的关键主题（此处未详细介绍）包括：泛型、索引器、属性、事件处理、委托、特性，以及.Net框架命名空间中的一长串功能。

附录B中的B.2.3节介绍了如何使用Visual Studio编译和运行C++和C#程序。

## 6.2 面向服务的计算范式

从产品到服务的演进和技术转变意味着，技术的价值正在从产品本身转移到技术如何被其用户接受。

价值（以使用产品的生产率提高、总拥有成本、效率和效果的改善、投资回报公式或基准、项目完成时间以及收入增加等为准）必须明确，并从技术投资中体现出来。

对于软件产品，新兴的SOC（包括面向服务架构SOA和WS技术）反映了从面向产品的范式向面向服务的范式的转变。

这种范式转变正在彻底改变我们开发和使用计算机软件的方式。

在不久的将来，计算机用户可能不再需要购买硬件或软件。

他们所需要做的就是与服务提供商或经纪人签订服务合同。

带有必要软件的硬件可以免费提供。

用户按其使用的服务付费，类似于有线电视或蜂窝电话运营商使用的模式。

服务可以通过Web技术在线提供。

IBM、Microsoft、Micro Sun Systems、Oracle和SAP等计算机公司已经开始实施这种新范式。

例如，WebSphere（IBM）和Visual Studio .Net（Microsoft）是支持WS开发和应用的平台。

软件许可模式也正在从之前的模式中改变，这是朝着这个面向服务方向迈出的一步：用户必须注册软件，否则软件将在一定时间内停止工作。

此外，整个软件不再存储在CD上。

它们部分存储在供应商的Web服务器上，并配有适当的访问控制。

在传统的软件开发过程中，开发人员获取需求，将其转换为规格说明，使用编程语言对规格说明进行编码，然后使用编译器将代码翻译成可执行文件。

SOC范式从面向对象计算（OOC）和基于组件的计算范式演变而来，它将开发人员分为三个独立但协作的各方：应用程序构建者（也称为服务请求者）、服务经纪人（或服务发布者）和服务提供者。

服务提供者的职责是编写程序组件（如类），然后将它们封装为具有开放标准接口的服务。

服务经纪人发布和推广可用的服务。

应用程序构建者通过服务经纪人查找可用服务，并使用这些服务来组合新应用程序。

应用程序开发是通过发现和组合来完成的，而不是传统的设计和编码。

### 6.2.1 基本概念和术语

从技术角度看，服务是生产者和消费者之间的接口。

从生产者的角度来看，服务是一个定义明确、自包含且不依赖于其他函数的上下文或状态的功能模块。

从这个意义上说，服务通常被称为服务代理或简称为代理。

这些服务可以是新开发的模块，也可以只是围绕现有的旧程序进行封装，以赋予它们新的接口。

从应用程序构建者或用户的角度来看，服务是服务提供者为实现所需最终结果而完成的工作单元。

服务通常没有人机界面。

相反，它提供编程接口，以便服务可以被其他服务调用。

为了让人类用户使用服务，需要添加用户界面。

例如，航空公司的服务始终有两组接口。

编程接口由程序用于自动搜索（例如，可以编写一个程序来查找从城市A到城市B、给定停靠站数量的跨航空公司最低票价）。

人机界面允许人类用户手动浏览航空公司的网页以找到他们想要的机票。

**面向服务架构**是由一组松散耦合的服务（组件）组成的软件系统，这些服务通过标准接口和标准消息交换协议相互通信。

这些服务是自主的且与平台无关。

它们可以位于不同的计算机上，并利用彼此的服务来实现各自的目标和最终结果。

可以在运行时基于本地或远程可用的服务组合新服务。

远程服务可以通过发布服务以供公共访问的服务经纪人进行搜索和发现。

**Web服务**实现基于Web的SOA及一组支持技术，包括XML（可扩展标记语言），即数据表示的标准。

简单对象访问协议（SOAP）支持跨网络和平台的远程服务调用。

Web服务描述语言（WSDL）和面向服务的Web本体语言（OWL-S）是用于服务描述的基于XML的语言。

通用描述发现与集成（UDDI）允许WS在其WS注册表中发布和列出，以便搜索和发现。

WS有三个技术方面：

- 服务是功能构建块。多个服务可以形成复合服务，复合服务成为新的构建块。当需要这样的构建块时，服务组合可以在运行时完成。
- 服务是可以通过统一资源定位符（URL）标识的软件模块，其接口和绑定能够作为XML工件进行定义、描述和发现。WS通常由WSDL或OWL-S描述，通过SOAP协议访问，并由UDDI发布。添加人机界面后，单个服务或复合服务可以形成Web应用程序。WS通常由计算机程序访问，而Web应用程序由人类用户访问。
- 服务支持使用基于XML的消息通过基于Internet的协议与其他软件代理进行直接交互；例如，超文本传输协议（HTTP）和文件传输协议（FTP）与平台和编程语言无关。

面向服务企业（SOE）是通过SOA实现和暴露其业务流程的企业，它为跨SOA环境管理业务流程提供框架。

面向服务基础设施（SOI）更好地支持在SOE中开发的软件的运行。

Intel提出了SOI概念。

其理念是将计算组件、内存组件和网络组件开发为虚拟服务，以便它们与软件服务无缝互操作。

SOI的另一层含义是，硬件可以构建为可重组的服务，允许在不停止系统运行的情况下替换或升级硬件组件。

面向服务计算是指以面向服务的概念和原则来表示计算的范式。

SOC也用作SOA、WS、SOE、SOI等的统称。

面向服务系统工程（SOE）是系统工程、软件工程和SOC的结合。

它建议在系统工程原则下开发面向服务的软件和硬件，包括需求、建模、规格说明、验证、设计、实现、测试（验证）、运行和维护。





### 6.2.2 Web 服务开发

在 SOC 范式下，各个服务基于标准接口独立开发。它们被提交给服务经纪人。应用构建者或服务请求者在运行时动态地在其应用程序中搜索、查找、绑定、测试、验证和执行服务。这种 SOA 为应用构建者提供了最大灵活性，以选择最佳的服务经纪人和最佳的服务。图 6.2 展示了典型的 WS 架构、其组件以及注册和请求服务的过程。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_368_0.png)

图 6.2. 典型的 Web 服务架构。

图中所示的组件和步骤说明如下：

- 1. 服务提供者使用 C++、C# 或 Java 等普通编程语言开发软件组件（代理）以提供不同的服务。像 Microsoft Visual Studio 和 IBM WebSphere 这样的 SOC 开发平台支持生成基于 XML 的 WSDL 标准接口，这些接口随后可以注册到服务注册表，例如 UDDI。
- 2. 服务提供者将服务注册（发布）到服务经纪人，服务在注册表中发布。
- 3. 当前的服务经纪人基于 UDDI 或 ebXML，为发布和发现 WS 提供一组标准服务接口。对于 UDDI，发布服务所需的信息包括：(1) 白页信息：服务提供者的名称、标识（例如，公司的 DUNS 编号）和联系信息。(2) 黄页信息（业务类别）：行业类型、产品类型、服务类型和地理位置。(3) 绿页信息：其他 WS 如何访问（调用）服务的技术细节，例如 API（应用程序编程接口）。UDDI 的白页和黄页类似于电话簿的白页和黄页。
- 4. 应用构建者通过互联网查找经纪人的服务注册表，寻找所需的服务以及如何使用服务的说明。本体论和标准分类法将有助于请求服务和已注册服务之间的自动匹配。
- 5. 一旦服务经纪人在其注册表中找到服务，它就会将服务的详细信息（服务提供者的绑定地址和调用服务的参数）返回给应用构建者。
- 6. 应用构建者使用可用服务来组合所需的应用程序。这是使用服务模块构建更大应用程序的高级编程。这样一来，应用构建者不必了解低级编程。在应用开发平台的帮助下，应用程序代码可以根据组合逻辑和组成服务自动生成。
- 7. 通过经纪人找到的某些服务的代码可能位于远程站点（例如，服务提供者的站点）。可以使用 SOAP 调用远程访问这些服务。
- 8. 服务提供者中的服务代理直接与应用程序通信并交付服务结果。

### 6.2.3 面向服务的系统工程

面向服务的计算使用通过互联网发现的服务来组合应用程序。已发现服务的可信度，以及远程服务器的可用性和互联网连接性，比同一机构内开发的服务要大得多。因此，SOSE 技术将在确保已发现服务的可信度方面发挥更大的作用。

由于 SOC 软件由三个独立但协作的各方开发，SOSE 将不同于传统的软件工程。表 6.2 列出了 SOC 软件开发阶段的典型 SOSE 技术。由于开发过程是协作的，许多 SOSE 技术也是协作的。例如，测试用例可以由所有三方以协作方式提供。服务提供者可以为服务经纪人和服务请求者提供示例单元测试用例以供重用。服务经纪人可以通过基于规范的测试用例生成工具提供其自己的测试用例，并且经纪人甚至可以将该工具提供给所有各方。应用构建者可以使用服务经纪人提供的示例测试用例，并贡献其自己的应用程序测试用例。

虽然基本工程原则保持不变，但在 SOC 范式中，它们的应用方式将有所不同。具体来说，大多数工程任务将在运行时以协作方式即时完成。由于系统将在运行时使用现有服务进行组合，许多工程任务需要在没有完整信息的情况下执行，并且在应用前才能及时获得大量信息。这样一来，SOSE 在某些方面可能与传统工程大相径庭，在传统工程中，工程师对系统需求有完整的了解，并且即使在系统设计开始之前也可以进行彻底的分析。

| 开发阶段 | SOSE 技术 |
| :--- | :--- |
| 协作规范与建模 | 服务规范语言、模型驱动架构、本体论工程和策略规范 |
| 协作验证 | 动态完整性和一致性检查、动态模型检查和动态仿真 |
| 协作设计 | 本体论工程、动态重配置、动态组合和重组、动态可依赖性（可靠性、安全性、脆弱性、安全性）设计 |
| 协作实现 | 自动系统组合和代码生成 |
| 协作验证 | 动态基于规范的测试生成、组测试、远程测试、监控和动态策略强制执行 |
| 协作运行时评估 | 动态数据收集和分析、数据挖掘、推理、可依赖性（可靠性、安全性、脆弱性等）评估 |
| 协作运行和维护 | 动态重配置和重组、动态重新验证和重新确认 |

表 6.2. 不同的 SOSE 技术。

### 6.2.4 Web 服务与支持技术

Web 服务和支持技术构成了 SOC 范式的一个完美实例，其中 Web 上的可用资源使完全的 SOC 成为可能且具有吸引力。WS 的一部分是 **语义 Web**，它表示资源，另一部分是服务代理，它们利用 Web 上的可用资源为应用构建者和服务请求者提供所请求的服务。

语义 Web 是 Web 未来的一个愿景，其中信息被赋予明确的含义，使 WS 能够以自动方式更容易地处理和集成 Web 上可用的信息。语义 Web 的一个特定领域称为 **本体论**，它定义了一组术语（单词）的词汇表、它们的含义（语义）、它们的互连（例如，同义词和反义词）以及推理规则。WS 和语义 Web 的支持技术包括以下内容：

可扩展标记语言（**XML**）是一种通用元语言，用于定义其他 WS 标准、协议、接口、文档、数据等。如同巴科斯-诺尔范式（BNF），XML 是一种仅定义语言语法的上下文无关语言。数据和程序的上下文和语义需要基于 XML 语法在详细语言或协议中定义，例如 SOAP、RDF、OWL 或 WSDL，将在本章中讨论。

资源描述框架（**RDF**）可以被视为一种描述单个资源的语言。RDF 文档由一组语句组成。每个语句是一个三元组：(1) 主语；(2) 谓语、属性或关系；以及 (3) 宾语或值。主语和谓语各自是一个资源，宾语可以是资源或值。一个语句断言主语以谓语指定的方式与宾语相关。如果使用节点表示主语或宾语，并使用边表示谓语，则 RDF 文档可以表示为有向带标签图。主语是源，宾语是目标，谓语是边的标签。

**RDF Schema (RDFS)** 通过基于框架的原语扩展 RDF 以指定类层次结构和属性层次结构，并带有属性的域和范围定义，可用于定义类似字典的简单本体论。

Web 本体语言（**OWL**）。在描述本体论或语义的表达能力方面，RDF 和 RDFS 非常有限。OWL 建立在 RDF 和 RDFS 之上，以提供描述逻辑，包括类和属性，以及对属性及其组合使用逻辑运算符的约束。

Web 服务描述语言（**WSDL**）是一种基于 XML 的规范语言，用于描述 WS 接口。它可以用于定义数据类型、输入和输出数据格式、WS 提供的操作（方法）、网络地址和协议绑定。

简单对象访问协议（**SOAP**）支持跨网络和平台的远程服务调用。SOAP 数据包以 XML 格式编写，通常嵌入在 HTTP（超文本传输协议）数据包中，使用 HTTP 协议发送到目标。一旦接收器收到 SOAP 数据包，它就会调用请求的服务并将结果返回给请求者。

通用描述发现与集成（**UDDI**）[http://www.uddi.org] 提供服务目录服务。UDDI 倡议的目标是构建一个标准、开放、全球且与平台无关的框架，以共享全球业务注册表，让商业实体相互发现，并定义它们如何通过互联网访问彼此的服务。UDDI 作为一种 WS 实现，允许服务提供者发布其 WS，并允许服务请求者按名称、按业务类型或按地理区域搜索服务。在向 UDDI 提交服务时，服务提供者必须提供提供者的身份、联系信息、地理位置、服务类型和服务 API，以便应用构建者的程序调用这些服务。UDDI 使用 WSDL 进行服务描述，并使用 SOAP 进行服务调用。





电子商务XML（ebXML）[http://www.ebxml.org]。与UDDI类似，ebXML也提供服务目录，但它比UDDI更复杂。ebXML的目标更具挑战性，因为它旨在构建全球电子商务基础设施，具体目标是让小公司和发展中国家的公司参与（入门成本非常低）。在ebXML中，业务流程起着核心作用。每家公司发布一个或多个协作协议配置文件（Collaboration Protocol Profile，CPP），即描述与之交互的流程和技术服务接口的文档。CPP的作用可比拟于UDDI中的WSDL，但CPP功能更强大，允许用户定义语义。ebXML还提供消息传递服务，在UDDI中扮演SOAP的角色。

图6.3展示了这些技术之间的关系及其在创建SOC系统中的作用，其中XML、XML Schema、DRF、RDF Schema和OWL用于描述资源、数据以及资源和数据的语义，这些构成了全球和本地本体。可以使用Java、C++和C#等编程语言编写服务代理。可以使用Visual Studio和WebSphere等IDE将程序封装为用WSDL编写的标准服务接口，从而形成服务代理，这些服务代理可以利用资源、数据和本体提供所需服务。UDDI和ebXML用于发布服务。SOAP用于服务之间的远程服务调用。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_371_0.png)

图6.3. 本章将讨论的技术概览。

在本章剩余部分中，我们将学习创建WS、注册WS以及使用WS构建应用程序。

## 6.3 服务提供商：使用C#编程Web服务

Web服务与平台无关。但是，实际执行计算任务的类仍将使用特定的编程语言编写。换句话说，WS是一个接口，它将开放标准语言（例如XML/SOAP/WSDL）中的服务调用（远程调用）转换为编程语言（例如C#或Java）中的函数调用，服务代理即使用该语言编写，如图6.4所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_372_0.png)

图6.4. 服务代理和Web服务接口。

在上一节中，我们提到了XML、SOAP和WSDL中的标准接口。我们没有详细研究它们。事实上，我们不需要为服务代理手动编写接口。有一些工具可以自动生成接口文件。这类似于编写网页。你可以直接使用HTML语言编写网页，也可以使用网页制作工具编写网页。

可以使用不同的语言和开发环境来开发WS。在本节中，我们将以C#和Visual Studio为例，展示如何开发和访问WS。我们将讨论：

- 服务提供商如何创建WS项目、编写由一组C#函数组成的WS，并自动生成WSDL接口文件；
- 服务提供商如何将WS及其WSDL接口文件发布到网上，以便服务请求者（客户端）可以远程调用这些服务；
- 服务请求者（客户端）如何通过在Web应用程序或另一个WS中远程调用函数来访问WS。

### 6.3.1 创建Web服务项目

ASP.NET是Visual Studio.NET框架公共语言运行库（CLR）中的内置编程模板，用于在服务提供商的服务器上创建单个WS。它也可以用于在客户端创建Web应用程序以使用WS。程序员的ASP.NET WS教程和可下载版本可在其官方网站[http://www.asp.net/Tutorials/quickstart.aspx]上找到。

与创建C++或C#编程项目类似，你可以按照以下步骤创建C#和ASP.NET Web服务模板：

- 在Visual Studio的“文件”菜单中，选择“新建”和“网站...”；
- 将打开一个对话框窗口。选择模板“ASP.NET Web Service”。为你的WS选择位置和名称，例如，输入项目名称（如c:\inetpub\wwwroot\WebStrar）。然后将创建一个名为WebStrar的WS项目，包含一堆文件夹和文件；
- 在项目结构中，名为“Service.cs”的文件是你应将C#代码合并到的文件。双击Service.cs文件，你将看到服务代理代码的模板。你可以将C#函数简单地添加到模板中。请参见下一小节。

一旦你将代码添加到模板中，就可以使用Visual Studio中的工具来编译C#代码、构建项目、调试代码并执行代码。

### 6.3.2 编写服务类

你仍然需要手动编写服务类的代码来执行所需任务（服务），例如执行加法、排序等。但是，ASP.NET提供了带有定义的命名空间和类的模板，以便于编写WS。以下代码显示了Service.cs文件中的模板。

```
using System;
using System.Web;
using System.Web.Services;
using System.Web.Services.Protocols;

[WebService(Namespace = "http://tempuri.org/")]
[WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
public class Service : System.Web.Services.WebService {
    public Service () {
    //Uncomment the following line if using designed components
    //InitializeComponent();
    }

    [WebMethod] // Make the following function accessible over Web
    public string HelloWorld() {
    return ("Hello World");
    }

    [WebMethod] // Make the following function accessible over Web
    public double PiValue() {
    double pi = System.Math.PI; // call lib function PI
    return (pi);
    }

    [WebMethod] // Make the following function accessible over Web
    public int abs(int x) {
    if (x >= 0) return (x);
    else return (-x);
    }
}
```

程序模板首先列出了WS中可能使用的命名空间。列出的命名空间并非全部都对这个小示例是必需的。由于项目名称为WebStrar，为项目创建的新命名空间也称为WebStrar。然后，定义了一个名为Service的公共类，它继承了命名空间System.Web.Services中的内置类WebService。在类定义中，它从构造函数Service()开始，接着是一系列函数。给定程序中省略了一系列所需的系统函数。类中定义了三个可通过Web访问的函数：

HelloWorld()函数仅返回字符串“Hello World。”

double PiValue(int x)函数返回一个double值（例如3.14159265358979）。

abs()函数以整数值作为输入并返回一个整数值，即x的绝对值：如果x是非负数，则返回x，否则返回-x。

在每个函数之前，使用指令[WebMethod]，它使以下函数可以通过Web访问。

### 6.3.3 启动和访问你的Web服务

一旦你将所有服务函数合并到C#程序模板Service.cs中，就可以构建（编译）并执行程序。

使用选项“调试”–“启动但不调试”执行程序时，它将立即在本地主机上启动你的WS。如果你在Windows XP机器上工作，该服务将作为位于http://localhost:1262/WebStrar/Service.asmx的本地网页启动。

图6.5显示了包含在Service.asmx中定义的三个服务abs、PiValue和HelloWorld的网页。

单击某个服务，该服务背后的函数将被远程调用。例如，如果单击abs，将弹出图6.6所示的网页。由于WS需要参数值，网页提供了一个输入面板来获取参数值。输入一个值（例如-1802）并单击按钮“invoke”后，WS abs将被远程调用。返回值将显示在另一个包含以下信息的网页中：

```
<?xml version="1.0" encoding="utf-8" ?>
<int xmlns="http://tempuri.org/">1802</int>
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_374_0.png)

图6.5. Web服务在服务托管服务器上启动。

返回值1802被封装在XML格式中。





![](img/2d62ff58ee858b9744f03ead2bbceaf2_375_0.png)

图 6.6. 从 Web 浏览器输入参数值。

上述过程实际上处于测试模式。仅当服务在本地主机上启动时才可能。在此模式下，服务无法通过互联网被其他应用程序构建者远程访问。必须将其部署在可通过互联网访问的服务器上，并赋予一个 URL，以便它们能够被互联网上的其他 WS 或应用程序访问。如果要使服务在互联网上可用，有两种不同的方法。

首先，可以按照以下步骤在 Windows XP 计算机上发布服务。在 Visual Studio WS 项目中，可以选择菜单项“生成”–“发布网站”。然后将打开一个对话框窗口。可以在计算机上选择一个位置来托管服务；例如，可以选择位置：C:\Inetpub\wwwroot\WebStrarServices，其中 Inetpub\wwwroot 是由 Internet Information Server (IIS) 管理的 Web 目录，IIS 是 Windows XP 操作系统的一个可选组件。需要安装 IIS 才能在 Windows XP 机器上运行 WS。网站发布后，将打开地址为 http://localhost/WebStrarServices/Service.asmx 的网页，该网页将显示与图 6.5 中相同的服务。将单词“localhost”替换为本地计算机的 IP 地址，即可获得 WS 的 URL（例如，http://149.169.177.107/WebStrarServices/Service.asmx 将是服务的 URL）。

其次，如果可以访问 Web 服务器（例如，运行 Windows Server 和 IIS 的机器），可以发布服务。此处讨论的服务已部署在以下地址的服务器上：

http://venus.eas.asu.edu/WSRepository/Services/BasicThree/Service.asmx

服务部署到服务器后，WS 只能通过其编程接口访问。以下代码展示了编写 SOAP/HTTP 请求以调用 WS abs 的示例，以及 WS 发送回服务请求者的响应。

以下代码展示了 SOAP 请求，其中长度需要替换为实际值。

```
POST /WebStrar/Service1.asmx HTTP/1.1
Host: localhost
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://tempuri.org/abs"
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema"
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
<soap:Body>
<abs xmlns="http://tempuri.org/">
<x:int/>
</abs>
</soap:Body>
</soap:Envelope>
```

SOAP 响应，其中长度需要替换为实际值：

```
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema"
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
<soap:Body>
<absResponse xmlns="http://tempuri.org/">
<absResult>int</absResult>
</absResponse>
</soap:Body>
</soap:Envelope>
```

此外，为了公开 WS，其 URL 和 WSDL 文件必须注册到服务目录，以使服务可以在互联网上搜索。

### 6.3.4 自动生成 WSDL 文件

在 Visual Studio 中执行 Service1.asmx 文件时，其 WSDL 文件由 ASP.Net 环境自动生成，并链接到图 6.5 中的网页。单击链接“服务描述”时，将打开包含服务 WSDL 文件的网页。以下是该服务 WSDL 文件的一部分。

```
<wsdl:definitions xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"
xmlns:tm="http://microsoft.com/wsdl/mime/textMatching/"
xmlns:soapenc="http://schemas.xmlsoap.org/soap/encoding/"
xmlns:mime="http://schemas.xmlsoap.org/wsdl/mime/"
xmlns:tns="http://tempuri.org/" xmlns:s="http://www.w3.org/2001/XMLSchema"
xmlns:soap12="http://schemas.xmlsoap.org/wsdl/soap12/"
xmlns:http="http://schemas.xmlsoap.org/wsdl/http/"
xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
targetNamespace="http://tempuri.org/">
<wsdl:types>
<s:schema elementFormDefault="qualified"
targetNamespace="http://tempuri.org/">
<s:element name="HelloWorld">
<s:complexType/>
</s:element>
<s:element name="HelloWorldResponse">
<s:complexType>
<s:sequence>
<s:element minOccurs="0" maxOccurs="1" name="HelloWorldResult"
type="s:string"/>
</s:sequence>
</s:complexType>
</s:element>
<s:element name="PiValue">
<s:complexType/>
</s:element>
<s:element name="PiValueResponse">
<s:complexType>
<s:sequence>
<s:element minOccurs="1" maxOccurs="1" name="PiValueResult"
type="s:double"/>
</s:sequence>
</s:complexType>
</s:element>
<s:element name="abs">
<s:complexType>
<s:sequence>
<s:element minOccurs="1" maxOccurs="1" name="x" type="s:int"/>
</s:sequence>
</s:complexType>
</s:element>
<s:element name="absResponse">
<s:complexType>
<s:sequence>
<s:element minOccurs="1" maxOccurs="1" name="absResult" type="s:int"/>
</s:sequence>
</s:complexType>
</s:element>
<s:element name="string" nillable="true" type="s:string"/>
<s:element name="double" type="s:double"/>
<s:element name="int" type="s:int"/>
</s:schema>
</wsdl:types>
```

此 WSDL 文件包含 UDDI 服务器用于将客户端的服务请求与 WS 提供的服务进行匹配的信息。

在下一节中，我们将讨论服务目录，并在第 6.5 节中讨论如何使用 .Net 框架基于服务提供商服务器上运行的 WS 构建应用程序。

## 6.4 使用 UDDI 发布和搜索 Web 服务

有三种类型的服务经纪人：目录服务（例如，UDDI）、存储库服务（例如，ebXML）和临时服务列表。

### 6.4.1 UDDI

统一描述、发现和集成 (UDDI) 是一种 OASIS 标准，用于表示、建模和发布 WS（http://www.uddi.org）。UDDI 由 IBM、Ariba 和 Microsoft 发起。目前，超过 300 家公司参与该组织，包括 HP、Intel、Novell 和 SAP。UDDI 基于现有标准，包括 XML、SOAP 和 WSDL。UDDI 的主要功能是服务注册表，其注册表信息大致分为三组：

- 白页包括服务提供商的名称、标识（例如，DUNS 编号）和联系信息。
- 黄页包括行业类型、产品和服务类型以及地理位置。
- 绿页包括与服务关联的绑定信息、对这些服务实现的技术模型的引用，以及指向各种基于文件和 URL 的发现机制的指针。该信息可以被程序搜索和解释。

本节以 Microsoft UDDI 业务注册表为例，详细阐述服务发布和搜索过程。

所有主要计算机公司都有自己的 UDDI 实现，包括 IBM、Microsoft、Oracle 和 SAP。例如，图 6.7 显示了 Microsoft UDDI 界面。功能包括：

- 1. 创建新帐户：这是使用图形用户界面 (GUI) 的手动过程，如图 6.7 所示。
- 2. 发布服务提供商：这是使用 GUI 的手动过程，如图 6.8 所示。
- 3. 发布您的服务：这可以是使用 GUI 的手动过程，也可以是使用 API 的自动过程，如图 6.9 所示。
- 4. 搜索服务：这可以是使用 GUI 的手动过程，也可以是使用 API 的自动过程，如图 6.10 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_378_0.png)

图 6.7. 在 Microsoft UDDI 注册页面上打开帐户。

打开帐户后，用户可以注册为服务提供商，如图 6.8 所示。将向服务提供商返回一个唯一标识号，服务提供商可使用该号发布 WS。





![](img/2d62ff58ee858b9744f03ead2bbceaf2_379_0.png)

### 图 6.8. 注册为服务提供商。

服务提供商发布 WS 后，会收到一个返回的 tModel 密钥，该密钥可唯一标识 WS，如图 6.9 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_379_1.png)

### 图 6.9. 发布 Web 服务。

UDDI 中发布的 WS 按类别树组织，如图 6.10 所示，可以手动或通过编程接口进行搜索。

### 6.4.2 ebXML

基于可扩展标记语言的电子商务（ebXML）是一套模块化的规范/标准，使任何规模、任何地理位置的企业都能通过 Internet 开展业务。使用 ebXML，公司现在有标准方法来交换业务消息、开展贸易关系、以通用术语传达数据，以及定义和注册业务流程（http://ebxml.org/）。

从服务代理的角度来看，ebXML 定义的功能比 UDDI 更多。最显著的区别是，ebXML 除了服务注册表外还提供服务存储库。由于微软、IBM 和 Oracle 等大型计算公司拥有托管自身服务的资源，因此它们更倾向于 UDDI。另一方面，ebXML 更受中小型 IT 公司、核心业务不在 IT 领域的公司以及政府组织的青睐。ebXML 于 1999 年作为 OASIS 和联合国/CE 机构 CEFACT 的倡议启动。原始项目构想并交付了五层实质性数据规范：

- ebXML 业务流程规范架构
- 核心组件
- 协作协议配置文件和协议 (CPPA)
- 消息服务
- 注册表和存储库

通过添加详细信息、标识符和分类，使提供商易于定位。通过添加联系人、发现 URL 和关系，发布支持联系人、指向更多信息的链接或与其他提供商的关系。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_380_0.png)

### 图 6.10. UDDI 目录中 Web 服务的分类。

ebXML 旨在为中小企业（SME）和政府组织提供通往集成电子商务平台的技术迁移路径。电子商务交易的异质性需要一种灵活的基础架构/框架，以支持简单的服务调用和复杂的文档交换。对于电子商务，关键集成模式以务实的方式实现 SOA 的优势。

### 6.4.3 临时注册表列表

较为非正式地，许多组织提供简单的服务列表或手动组织的服务注册表。用户可以立即注册新服务，并通过浏览列表手动搜索服务。一些有用的服务列表包括：

- ASU 服务和应用程序存储库 (http://venus.eas.asu.edu/WSRepository/repository/)
- 远程方法 (http://www.remotemethods.com/)
- Web 服务 X (http://www.webservicesx.net/)
- Xmethods (www.xmethods.net)

## 6.5 使用 ASP.Net 构建应用程序

在第 6.3 节中，我们详细讨论了如何使用 C# 和 ASP.Net 开发单个 WS。本节使用相同的开发工具构建使用可用远程 WS 的应用程序。

### 6.5.1 创建您自己的 Web 浏览器

在使用远程 WS 创建应用程序之前，我们需要学习 Visual Studio 设计和开发工具。我们将通过一个示例来学习它们，在该示例中，您只需几个简单步骤即可创建自己的 Web 浏览器。

- 通过单击“开始” → “所有程序” → “Microsoft Visual Studio” 启动 Visual Studio。
- 通过单击“文件” → “新建” → “项目” 创建新项目。
- 在“新建项目”窗口中，创建一个新的 Visual C# Windows 应用程序，并将应用程序命名为“JohnDoesBrowser”。您可以使用您的姓名。
- 在新创建的项目中，选择“Form1”，并使用以下值修改以下属性：
  - Text → John Doe 的浏览器
  - Size → 720, 640 (宽度, 高度)
- 从“工具箱”中将 GUI 项“WebBrowser”拖放到设计图面上。Web 浏览器控件将完全填充设计图面。如果您不希望浏览器的内容区域填充整个浏览器窗口，可以单击 Web 浏览器控件右上角的智能标记，并选择“在父容器中解锁”。然后，您可以选择 Web 浏览器控件并扩展区域，使其占据几乎整个设计器空间。请确保在底部为 URL 地址和“GO”按钮留出空间
- 从“工具箱”中将一个文本框和一个按钮拖放到设计图面上。文本框将用于输入浏览器的 URL，按钮将用于调用网页。请根据需要将它们放置在顶部或底部。使用以下值更改控件的属性：
  - 文本框: (名称) → txtURL
  - 文本框: 文本: http://
  - 将文本框的大小调整得足够宽，以容纳大多数 URL
  - 按钮: 文本 → Go，以及 (名称) → btnGo
- 现在，您可以通过双击按钮来关联“Go”按钮背后的代码，它将带您进入代码区域。在原型中添加一行代码（突出显示），如下所示。

```
private void btnGo_Click(object sender, EventArgs e) {
webBrowser1.Navigate(txtURL.Text); // Add this line of code
}
```

- 按 Ctrl+F5（或使用菜单命令）编译并执行您的应用程序。您自己的 Web 浏览器已准备好带您前往任何输入的 URL，如图 6.11 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_382_0.png)

### 图 6.11. John Doe 的 Web 浏览器 GUI。

选择“生成” → “批量生成”，并选中“发布”复选框以生成可在不同计算机上运行的 .exe 文件。将您的浏览器发送给朋友进行测试。

您可以向浏览器添加许多其他功能。例如，您可以在浏览器中构建一个简单的计算器，以便在阅读网页时进行计算。您还可以在浏览器中添加加密和解密服务，以便在将数据发送给朋友之前对其进行加密。

### 6.5.2 在 ASP.Net 中创建 Windows 应用程序项目

应用程序有两种类型：运行在 PC 上的应用程序和运行在 Web 浏览器中的应用程序。我们开发的 Web 浏览器应用程序运行在 PC 上。在本节中，我们将开发运行在 PC 上的应用程序，在下一节中，我们将开发运行在 Web 浏览器中的应用程序。

与第 6.2 节中讨论的创建 C# 和 ASP.Net 项目类似，您可以按照以下方式创建 C# 和 ASP.Net Windows 应用程序模板：

- 在 Visual Studio 的“文件”菜单中，选择“新建” → “项目...”
- 选择 C# 作为项目类型，“Windows 窗体应用程序”作为模板。为项目输入名称，例如 WindowsFormsApplication1，以及位置。您可以为项目创建新解决方案，或将项目添加到现有解决方案中。如果您想使用 ASP.Net 开发服务器来测试在第 3.1 节中创建的 WS。如果您正在创建的 Windows 应用程序，则应将此项目添加到为 WS 项目创建的同一解决方案中，名为 WebStar。然后将创建一个包含两个项目的解决方案，即 WebStar 和 WindowsFormsApplication1，以及一堆其他文件夹和文件。
- 项目创建后，将生成名为 Form1.cs 的窗体用于创建 GUI。在设计 GUI 之前，我们首先将远程服务链接到项目中。
- 要将远程 WS 添加到应用程序中（创建服务代理），在“解决方案资源管理器”中，右键单击项目堆栈中的“引用”文件夹，然后选择“添加 Web 引用”，如图 6.12(a) 所示。如果看不到“添加 Web 引用”，请选择“添加服务引用”。然后，在对话框中，单击“高级...”。您将找到“添加 Web 引用”选项。“添加 Web 引用”用于访问 .asmx 格式的服务，而



"添加服务引用"用于访问在 Windows Communication Foundation 中开发的 .svc 服务。

- 5. 将打开“添加 Web 引用”对话框。您可以搜索想要在应用程序中使用的服务。在本示例中，我们将使用在第 6.31 节中开发的基本服务。如果您开发了该服务，请使用本地主机上的 URL (http://localhost:49187/WebStrar/Service.asmx)，或使用已部署的服务：

http://venus.eas.asu.edu/WSRepository/Services/BasicThree/Service.asmx

将 URL 复制并粘贴到窗口的 URL 文本框中，然后单击“Go”。将找到三个服务并将其链接到应用程序，如图 6.13 所示。您可以为创建的代理类选择一个名称。在示例中，我们选择“myFirstServices”。单击按钮“Add Reference”。代理“myFirstServices”中的服务将被添加到应用程序堆栈中。添加服务后，它将显示在解决方案资源管理器中，如图 6.12(b) 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_383_0.png)

#### 图 6.12. 将 Web 服务链接到应用程序之前和之后的解决方案资源管理器。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_383_1.png)

#### 图 6.13. 在 Windows 应用程序中添加 Web 引用。

请注意，在上述步骤 2 中，您也可以选择“新建”和“网站”，并选择 ASP.Net 网站作为模板。在这种情况下，创建的应用程序将在服务器上运行，用户可以通过 Internet 使用该应用程序。

Web 应用程序和 WS 都需要部署在 Web 服务器上。但是，它们是不同的。前者是指需要用户界面的应用程序。用户可以使用浏览器访问应用程序的功能。Web 应用程序示例包括网上银行、网上购物、Web 游戏和在线考试。后者是指通过编程接口访问的一段可执行代码。任何配备人机界面的 WS 都被视为 Web 应用程序。Web 应用程序可以将所有本地函数、所有 WS 或两者作为其组件。

将远程 WS 链接到 Windows 窗体应用程序后，我们现在可以设计 GUI。图 6.14 显示了在 `Form1.cs` 中定义的 GUI。我们可以将系统工具箱（按钮、标签、文本框等）左侧的 GUI 控件（组件）拖放到 `Form1` 的空白区域，并为它们添加字符串。在本示例中，我们添加了四个按钮，并分别命名为：

- 1. **调用字符串服务**：此按钮将链接到 WS 函数 HelloWorld()，返回的字符串将显示在名为“Print String Value Here”的标签区域中。
- 2. **获取 Pi 值**：此按钮将链接到返回 Pi 值的 WS 函数 PiValue()，返回的值将显示在名为“Print Pi Value Here”的标签区域中。
- 3. **获取绝对值**：此按钮将链接到返回绝对值的 WS 函数 abs()，返回的值将显示在名为“Print Return Value Here”的标签区域中。
- 4. **添加 Pi 和 Abs 值**：此按钮将链接到由 PiValue() 加 abs() 组成的 WS 函数。和将显示在名为“Print Result Here”的标签区域中。

上述每个函数都可以被视为一个独立的应用程序。前三个应用程序各使用一个 Web 操作，而第四个应用程序使用两个 Web 操作。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_384_0.png)

#### 图 6.14. 使用工具箱设计 GUI。

在将 GUI 控件（按钮、标签、文本框）添加到窗体时，默认名称为 button1、button2、label1、label2、textbox1、textbox2 等。为了使代码更易读，我们已将按钮重命名为 btnString、btnPi、btnAbs 和 btnPiAbs。我们已将标签重命名为 lblString、lblPi、lblAbs 和 lblPiAbs。我们保留 textbox1 和 textbox2 不变。请注意，重命名是在属性列表中完成的，并且必须在单击按钮并为按钮添加代码之前完成。

设计好图形界面后，绘制按钮、标签和文本框等图形项的代码会从库函数自动生成，这样我们就可以专注于执行所需功能的代码部分。在下面的代码中，我们已将添加到模板中的代码部分以粗体文本突出显示。

要添加代码，请双击窗体中的每个按钮。每次单击后，将创建一个方法模板（一个空方法）。您只需在模板中添加代码以执行按钮应完成的任务即可。下面的 C# 代码显示了所有按钮都编程完成后的完整代码。

请注意，您必须逐个按钮添加代码。您不能一次性复制所有代码。如果一次性复制代码，则按钮与代码之间的链接将不会创建。

```
using System;
using System.Windows.Forms;
using WindowsFormsApplication1.myFirstServices;// add this line
namespace WindowsFormsApplication1{
public partial class Form1 : Form {
public Form1() {
InitializeComponent();
}
private void Form1_Load(object sender, EventArgs e) { }
private void btnString_Click(object sender, EventArgs e) {
Service hw = new Service();
this.lblString.Text = hw.HelloWorld();
}
private void btnPi_Click(object sender, EventArgs e) {
Service pivar = new Service();
this.lblPi.Text = pivar.PiValue().ToString();
}
private void btnAbs_Click(object sender, EventArgs e) {
Service absvar = new Service();
int number = Convert.ToInt32(this.textBox1.Text);
int result = absvar.abs(number);
this.lblAbs.Text = result.ToString();
}
private void btnPiAbs_Click(object sender, EventArgs e) {
int number = Convert.ToInt32(this.textBox2.Text);
Service absvar = new Service();
number = absvar.abs(number);
double result = number + absvar.PiValue();
this.lblPiAbs.Text = result.ToString();
}
}
}
```

双击按钮时会生成部分代码。我们添加的代码已突出显示。首先，我们添加了命名空间，其中在图 6.13 中选择了服务名称 myFirstServices。

```
using WindowsFormsApplication1.myFirstServices;
```

该命名空间指向远程 WS Service()。如果不使用此命名空间，我们必须为每次使用 Service() 添加路径。

在四个按钮后面分别添加了四个函数，每个函数都定义了用户单击按钮时的操作：

- 1. **BtnString_Click()**：该函数首先创建 WS Service() 的一个对象，然后调用方法 HelloWorld()。返回的字符串值将分配给 lblString 区域。
- 2. **BtnPi_Click()**：该函数首先创建 Service() 的一个对象，然后调用方法 PiValue()。返回的 double 值将转换为字符串，然后分配给 lblPi 区域。
- 3. **BtnAbs_Click()**：与前两个函数不同，此函数将从 textbox1 获取输入，将其转换为整数类型，然后调用 Service() 中的 abs 函数。返回的值将显示在 lblAbs 中。
- 4. **BtnPiAbs_Click()**：该函数将调用 Service() 中的两个函数。它首先调用 abs() 函数，获取来自 textbox2 的输入。然后它调用 PiValue()，将两个数字相加，并将结果显示在 lblPiAbs 中。

编译并执行程序时，将生成应用程序 GUI。单击按钮后（如果需要，输入适当的值），结果将显示在标签区域中，如图 6.15 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_386_0.png)

#### 图 6.15. 基于远程 Web 服务的 Web 应用程序的图形界面。

请注意，由于此应用程序是 Web 应用程序，因此需要将其部署到 Web 服务器。另一方面，该应用程序不必是 Web 应用程序。它可以是 Windows 应用程序。例如，如果我们基于 WS 开发游戏，该游戏既可以是 Web 应用程序本身，也可以是 Windows 应用程序。在后一种情况下，应用程序可以下载到 Windows 计算机。但是，玩游戏时计算机必须有 Internet 访问权限，因为游戏将在运行时联系 WS。

在上述代码中，远程服务“Service()”被用作类来实例化对象，对象中的方法用于执行所需功能：

```
Service hw = new Service();
```

但是，引用 hw 链接的对象是一个“虚拟对象”或代理，不包含方法的代码。它为远程服务中的每个方法创建一个通道，如图 6.16 所示。

请注意，由于此应用程序是窗体应用程序，因此不需要将其部署到 Web 服务器。例如，如果我们基于 WS 开发游戏，该游戏可以是 Windows 窗体应用程序。在这种情况下，应用程序可以下载到 Windows 计算机上进行游戏。但是，玩游戏时计算机必须有 Internet 访问权限，因为游戏将在运行时联系 WS。另一方面，网站应用程序必须部署到 Web 服务器。如果我们将游戏开发为网站应用程序，可以在 Web 浏览器中玩游戏而无需下载。在下一个示例中，我们将介绍网站应用程序的开发。





![](img/2d62ff58ee858b9744f03ead2bbceaf2_387_0.png)

图 6.16. 应用程序访问远程服务的代理。

### 6.5.3 开发用于消费 Web 服务的网站应用程序

与前一节讨论的在 Windows 机器上运行的窗体应用程序创建类似，您可以按照以下步骤创建网站应用程序模板。

#### 步骤 1. 启动网站项目

在 Visual Studio 的“文件”菜单中，选择 New -> ASP.Net website...，并将项目命名为 TestClient，如图 6.17 所示。然后，将创建一个包含一个项目的解决方案。在解决方案资源管理器中，将创建一个名为 Default.aspx 的文件，它是绘制 Web GUI 的平台。此窗体相当于 Windows 窗体应用程序模板中的 Form1.cs。

#### 步骤 2. 添加服务引用

现在，我们可以将服务地址添加到测试客户端中。我们可以添加前一示例中讨论过的同一服务：http://venus.eas.asu.edu/WSRepository/Services/BasicThree/Service.asmx。但是，我们将使用一个真实服务。该服务是一个加密/解密服务，可以保护我们的 WS 和 Web 应用程序。该服务位于以下地址：

```
http://venus.eas.asu.edu/WSRepository/Services/EncryptionWcf/Service.svc
```

该服务还具有不同的格式（.svc 文件），并使用 Windows 通信基础开发。要将此服务添加到您的应用程序中，请右键单击“TestClient”解决方案资源管理器中的 References 文件夹，并选择“添加服务引用...”请注意，WCF 服务使用添加服务引用，而 ASP.Net 服务使用添加 Web 引用。

输入服务的 WSDL 地址

```
http://venus.eas.asu.edu/WSRepository/Services/EncryptionWcf/Service.svc?wsdl
```

到添加服务引用对话框窗口中，如图 6.18 所示。我们将服务引用命名为“AspProxyToWcf。”

![](img/2d62ff58ee858b9744f03ead2bbceaf2_388_0.png)

图 6.17. 选择 ASP.Net 网站作为开发模板。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_388_1.png)

图 6.18. 向 ASP.Net 网站添加服务引用

#### 步骤 3. 设计用于访问 WCF 服务的 GUI

打开 Default.aspx 页面。创建 GUI 有两种方法。使用 Default.aspx 页面的设计，您可以使用工具箱中的控件进行绘制（拖放）。GUI 设计如图 6.19 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_389_0.png)

图 6.19. Default.aspx 页面的设计视图。

另一种方法是进入 Default.aspx 页面的源视图并键入源代码以创建 GUI。图 6.19 中 GUI 的源代码如下所示：

```
<%@ Page Title="Home Page" Language="C#" MasterPageFile="~/Site.master"
AutoEventWireup="true"
CodeFile="Default.aspx.cs" Inherits="_Default" %>
<asp:Content ID="HeaderContent" runat="server"
ContentPlaceHolderID="HeadContent">
</asp:Content>
<asp:Content ID="BodyContent" runat="server"
ContentPlaceHolderID="MainContent">
<h2>ASP.Net Test Client</h2>
<p>Please enter a string for encryption:
<asp:TextBox ID="txtInput" runat="server" Width="200px">a secret word?</asp:TextBox>
&nbsp;<asp:Button ID="btnSubmit" runat="server" onclick="btnSubmit_Click"
Text="Submit" /></p>
<p>The encrypted string looks like this:
<asp:Label ID="lblEncrypted" runat="server"></asp:Label></p>
<p>Check if the decrypted string is correct --&gt; &nbsp;
<asp:Label ID="lblDecrypted" runat="server"></asp:Label></p>
</asp:Content>
```

通常，您可以使用设计视图进行初步设计，并使用源代码来完善设计。如果您已有设计，可以复制源代码来制作另一种设计。

#### 步骤 4. 编写客户端代码以消费 WCF 服务

Default.aspx 页面中提交按钮背后的 C# 代码如下所示：

```
using System;
public partial class _Default : System.Web.UI.Page {
protected void btnSubmit_Click(object sender, EventArgs e) {
EncryptService.ServiceClient myClient = new
EncryptService.ServiceClient();
try { lblEncrypted.Text = myClient.Encrypt(txtInput.Text); }
catch (Exception ec) { lblEncrypted.Text = ec.Message.ToString(); }
try { lblDecrypted.Text = myClient.Decrypt(lblEncrypted.Text); }
catch (Exception dc) { lblDecrypted.Text = dc.Message.ToString(); }
}
}
```

#### 步骤 6. 测试 ASP.Net 客户端

要生成页面并启动页面，测试窗口将在 Web 浏览器中打开，如图 6.20 所示。输入一个字符串并单击“提交”按钮。应显示加密后的字符串。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_390_0.png)

图 6.20. 使用 ASP.Net 网站访问 WCF 服务。

现在，您可以扩展应用程序以包含加密文本的解密。要测试解密服务，您可以将加密字符串复制并粘贴到解密文本框中，查看解密后的文本是否与加密前的文本相同。

## 6.6 Silverlight 和手机应用程序开发

前一节讨论的 ASP.Net 应用程序使我们能够开发具有便捷图形用户界面的 Web 应用程序。Silverlight 进一步使我们能够开发带有动画的图形用户界面。Silverlight 可用于开发 Web 应用程序和手机应用程序。

由于智能手机也支持普通 Web 浏览器，任何网站应用程序都可以在智能手机上运行。但是，手机应用程序与 Web 应用程序在多个方面有所不同。手机屏幕较小，旋转手机时屏幕方向可能会改变。手机拥有自己的感官设备，例如振动传感器、GPS 传感器、摄像头和触摸屏。应用程序开发可以利用这些传感器。手机的计算和存储容量有限，但可以由后端服务器提供支持。

### 6.6.1 Silverlight 应用程序

Silverlight 是一个通用的网站应用程序开发平台，是 Windows Presentation Foundation (WPF) 的精简版。Silverlight 扩展了 ASP.Net 的 GUI 能力，用于开发更好的表示层；特别是它添加了动画功能，用于开发更具动态性的应用程序。图 6.21 概述了 Visual Studio 环境中的开发包。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_391_0.png)

图 6.21. Visual Studio 环境中的开发包。

除了 ASP.Net 提供的服务器控件外，Silverlight 还包括一组额外的和增强的控件，以便于图形和动画设计，包括：

- 常用控件：
  - Textbox, Checkbox, RadioButton, ComboBox, ...
  - TabControl, ScrollViewer, ProgressBar, SpeedBar, ...
- 可扩展控件基类
- 布局控件：
  - Grid, StackPanel
- 数据控件：
  - DataGrid, TextBlock, 和其他。

Silverlight 支持多种动画类，使开发人员能够创建不同的游戏和电影。这些类包括：

- 线性插值：对象从点 A 平滑移动到点 B
  - DoubleAnimation
  - PointAnimation
  - ColorAnimation
- 关键帧动画：对象从点 A 跳转到点 B
  - DoubleAnimationKeyFrame
  - PointAnimationKeyFrame
  - ColorAnimationUsingKeyFrame
  - ObjectAnimationUsingKeyFrame

要启动 Silverlight 项目，我们在 Visual Studio 中选择 File -> New -> Project...，然后选择 C# -> Silverlight 应用程序。将创建一个包含 MainPage.xaml 文件的项目，这是我们设计 GUI 的主页面，如图 6.22 所示。我们可以开始绘制 GUI 项目，就像我们在 ASP.Net 中所做的那样，其中 Default.aspx 页面起到相同的作用。Silverlight GUI 页面以 XAML 代码表示，而 ASPX 页面以 XHTML 编写。XAML 不仅具有类似 XHTML 的数据表示能力，还具有编程能力。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_392_0.png)

图 6.22. Silverlight 项目的 MainPage.xaml。

我们可以像在 .aspx 页面设计和编码中所做的那样，将 C# 代码放在 .xaml 页面的后台。以下是一个示例，我们创建了一个带有添加和删除节点空间的动画链表数据结构。

```
namespace LinkedList {
    public partial class MainPage : UserControl {
        public MasterList list;
        private MainPage() {
            InitializeComponent(); list = new MasterList(mainSpace);
        }
        private void addButton_Click(object sender, RoutedEventArgs e) {
            list.addLast(textBox.Text); textBox.Text = "";
        }
        private void removeButton_Click(object sender, RoutedEventArgs e) {
            list.remove(textBox.Text); textBox.Text = "";
        }
    }
}
```

图 6.23 显示了 Silverlight 项目及其文件。有两组文件。LinkedList 文件夹包含所有源文件，包括 XAML 中的 GUI 设计文件和 C# 代码。LinkedList.Web 文件夹包含为 Web 部署生成的所有文件，其中 LinkedList.xaml 文件是一个 zip 文件，包含以 MSIL（MS 中间语言）语言编写的所有可执行代码。xap 文件中的代码将在客户端机器上的沙盒中以非浏览器模式执行。HTML 文件 LinkedListTestPage.html 将是从浏览器执行 Silverlight 应用程序的访问点。请注意，这些文件可以部署在文件服务器上，无需 IIS 托管。如果我们确实有 IIS 服务器，也可以访问 LinkedListTestPage.aspx 文件，该文件也在 LinkedList.Web 文件夹中创建。

Silverlight 用于构建网站和手机应用程序。在本节中，我们简要讨论了使用 Silverlight 构建网站应用程序。我们将在下一节中结合 Windows Phone 应用程序开发展示更多 Silverlight 应用程序。手机应用程序开发中讨论的 Silverlight 组件也可以应用于 Web 应用程序开发。





![](img/2d62ff58ee858b9744f03ead2bbceaf2_393_0.png)

图 6.23. Silverlight 项目部署文件及其脱机执行文件。

### 6.6.2 使用 Silverlight 开发 Windows Phone 应用

主要的手机开发平台有几个，包括 Apple iPhone、Android 手机、Black Berry 手机和 Microsoft Windows 手机。每个手机平台都有许多不同的开发环境可用。在本节中，我们将简要讨论使用 Visual Studio Silverlight 开发 Windows 手机应用，以及使用 App Inventor 开发 Android 手机应用。

Windows Phone 操作系统运行在 Windows 操作系统和 .NET 框架的微型版本上。它将 Silverlight 和 XAML 纳入其 GUI 设计中。任何 .NET 通用语言都可以驱动 GUI 后面的 Windows Phone，包括 C#、F# 和 Visual Basic。本节将使用 C# 来实现我们的面向服务的开发方法。尽管我们使用手机平台来托管 Silverlight 和 XAML，但在此学习的许多机制和技术也可应用于开发网站应用程序。

要开始，我们从官方 Windows 手机开发网站下载 Windows Phone SDK：http://dev.windowsphone.com/en-us/home，我们也可以在那里阅读教程并下载带有源代码的示例应用。安装 SDK 后，我们将在 Visual Studio 模板中看到 Windows Phone 应用程序模板，如图 6.24 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_394_0.png)

图 6.24. 启动 Windows Phone 应用程序项目。

使用 Windows Phone 应用程序模板，将生成一个包含一堆文件的项目。MainPage.xaml 将是主 GUI 页面。我们可以使用工具箱控件来绘制用户界面，如图 6.25 所示，我们使用了 Ellipse、Rectangle 和 Button 来绘制 GUI。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_394_1.png)

图 6.25. 将椭圆和矩形对象添加到 MainPage.xaml 文件中。

绘制 GUI 后，.xaml 文件将被修改以包含这些对象。现在，我们将打开 XAML 源文件来为对象添加动画。以下 XAML 代码是 MainPage.xaml 的一部分。当对象放置在设计图面上时会生成该代码。现在，我们将使用 XAML 的编程能力来编程动画。高亮代码是添加的用于定义对象动画的代码。

```xml
<phone:PhoneApplicationPage
    x:Class="MyPhoneAnimation.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:phone="clr-namespace:Microsoft.Phone.Controls;assembly=Microsoft.Phone"
    xmlns:shell="clr-namespace:Microsoft.Phone.Shell;assembly=Microsoft.Phone"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d" d:DesignWidth="480" d:DesignHeight="768"
    FontFamily="{StaticResource PhoneFontFamilyNormal}"
    FontSize="{StaticResource PhoneFontSizeNormal}"
    Foreground="{StaticResource PhoneForegroundBrush}"
    SupportedOrientations="PortraitOrLandscape" Orientation="Portrait"
    shell:SystemTray.IsVisible="True">
<phone:PhoneApplicationPage.Resources>
<Storyboard x:Name="myStoryboard">
<DoubleAnimation Storyboard.TargetName="headMove"
Storyboard.TargetProperty="X"
From="-10" To="10" Duration="0:0:0.50"
AutoReverse="True"
RepeatBehavior="Forever" />
<DoubleAnimation Storyboard.TargetName="legMove"
Storyboard.TargetProperty="Y"
From="-5" To="5" Duration="0:0:0.50"
AutoReverse="True"
RepeatBehavior="Forever" />
</Storyboard>
</phone:PhoneApplicationPage.Resources>
<!-- LayoutRoot is the root grid where all page content is placed-->
<Grid x:Name="LayoutRoot" Background="Transparent">
<Grid.RowDefinitions>
<RowDefinition Height="Auto"/>
<RowDefinition Height="*"/>
</Grid.RowDefinitions>
<!-- TitlePanel contains the name of the application and page title-->
<StackPanel x:Name="TitlePanel" Grid.Row="0" Margin="12,17,0,28">
<TextBlock x:Name="ApplicationTitle" Text="MY APPLICATION"
Style="{StaticResource PhoneTextNormalStyle}"/>
<TextBlock x:Name="PageTitle" Text="My Animation" Margin="9,-7,0,0"
Style="{StaticResource PhoneTextTitleStyle}"/>
</StackPanel>
<!-- ContentPanel - place additional content here-->
<Grid x:Name="ContentPanel" Grid.Row="1" Margin="12,0,12,0">
<Ellipse Name="ellipse1" Height="82" HorizontalAlignment="Left"
Margin="169,104,0,0" Stroke="Black" StrokeThickness="1"
VerticalAlignment="Top" Width="113" Fill="#FFB17F7F">
<Ellipse.RenderTransform>
<TranslateTransform x:Name="headMove" />
</Ellipse.RenderTransform>
</Ellipse>
<Rectangle Height="134" HorizontalAlignment="Left" Margin="169,192,0,0"
Name="rectangle2" Stroke="Black" StrokeThickness="1"
VerticalAlignment="Top" Width="113" Fill="#FF5C3232" />
<Rectangle Fill="#FF6C4040" Height="108" HorizontalAlignment="Left"
Margin="148,206,0,0" Name="rectangle3"
Stroke="Black" StrokeThickness="1" VerticalAlignment="Top" Width="40">
<Rectangle.RenderTransform>
<RotateTransform x:Name="rotate1" />
</Rectangle.RenderTransform>
</Rectangle>
<Rectangle Fill="#FF6C4040" Height="108" HorizontalAlignment="Left"
Margin="288,192,0,0" Name="rectangle4" Stroke="Black" StrokeThickness="1"
VerticalAlignment="Top" Width="40">
<Rectangle.RenderTransform>
<RotateTransform x:Name="rotate2" />
</Rectangle.RenderTransform>
</Rectangle>
<Rectangle Fill="#FF529F09" Height="108" HorizontalAlignment="Left"
Margin="242,332,0,0" Name="rectangle6" Stroke="Black" StrokeThickness="1"
VerticalAlignment="Top" Width="40">
<Rectangle.RenderTransform>
<TranslateTransform x:Name="legMove" />
</Rectangle.RenderTransform>
</Rectangle>
<Rectangle Fill="#FF529F09" Height="108" HorizontalAlignment="Left"
Margin="242,332,0,0" Name="rectangle6" Stroke="Black" StrokeThickness="1"
VerticalAlignment="Top" Width="40" />
<Button Content="Resume" Height="72" HorizontalAlignment="Left"
Margin="285,508,0,0" Name="button1" VerticalAlignment="Top" Width="134"
Click="button1_Click" FontSize="18" />
<Button Content="Hands" Height="72" HorizontalAlignment="Left"
Margin="48,508,0,0" Name="button2" VerticalAlignment="Top" Width="135"
Click="button2_Click" FontSize="18" />
<Button Content="Head" Height="72" HorizontalAlignment="Right"
Margin="0,508,154,0" Name="button3"
VerticalAlignment="Top" Width="133"
FontSize="18" Click="button3_Click" />
</Grid>
</phone:PhoneApplicationPage>
```

我们使用 Storyboard 来定义动画。Storyboard 是 XAML 文件中的一个元素。它可以包含不同的子元素，将不同类型的时间线和动画与不同的对象关联起来，例如按钮、文本框、您绘制的形状等，以使对象随时间线和动画移动。我们可以在许多不同的情况下应用时间线和动画。例如：

- 我们可以通过定义的时间线使对象自动上下或左右移动。
- 当用户将鼠标移到按钮上时，我们可以更改其颜色。
- 当用户选择按钮时，我们可以使其放大。
- 当我们单击按钮时，我们可以使其缩小然后恢复到原始大小。
- 当按钮被禁用或不可用时，我们可以使其淡出。

在前述代码中，第一段高亮代码使用 Storyboard 定义了两个动画：

- headMove 定义人物的头沿 X 轴向左移动 10 点，向右移动 10 点。
- legMove 定义人物的左腿沿 Y 轴向上移动 5 点，向下移动 5 点。

定义的 Storyboard 仍然需要与对象关联。为此，我们需要找到“Ellipse”对象，并将以下代码修改并添加到 Ellipse 元素的定义中。

```xml
<Ellipse.RenderTransform>
<TranslateTransform x:Name="headMove" />
</Ellipse.RenderTransform>
</Ellipse>
```

注意：当我们添加这行代码时，需要将空节点 <Ellipse/> 更改为非空节点，因此需要删除空节点末尾的斜杠“/”。然后，我们添加 <Ellipse.RenderTransform> 元素，并通过添加 </Ellipse> 关闭 </Ellipse> 节点。

同样，我们需要将 Storyboard 与“Rectangle”对象关联。我们修改并将以下代码添加到 Rectangle 元素的定义中。

```xml
<Rectangle.RenderTransform>
<TranslateTransform x:Name="legMove" />
</Rectangle.RenderTransform>
</Rectangle>
```

在测试动画代码之前，我们还需要修改 MainPage.xaml.cs 后面的代码。在项目的解决方案资源管理器中，双击文件 MainPage.xaml.cs，并在页面中添加以下所示的代码。

```csharp
public MainPage() {
    myStoryboard.Begin(); // add this line of code
}
```

现在，我们可以测试我们的手机应用来查看头部的移动。使用菜单命令：Debug → Start Without Debugging 来测试您的程序。现在，我们应该看到头部正在左右移动，一条腿正在上下移动。

接下来，我们将为两个手臂（矩形）对象定义动画。我们将以下两段代码添加到 MainPage.xaml 页面中：

```xml
<Rectangle.RenderTransform>
<RotateTransform x:Name="rotate1" />
</Rectangle.RenderTransform>
</Rectangle>
```

然后

```xml
<Rectangle.RenderTransform>
<RotateTransform x:Name="rotate2" />
</Rectangle.RenderTransform>
</Rectangle>
```





如果我们现在测试手机应用，将无法看到手臂的任何移动。原因是我们在分镜图中尚未定义手臂移动变量 rotation1 和 rotation2。

在 Silverlight 中编程动画有两种不同的方法。我们在之前的步骤中展示了如何在 XAML 代码中实现。我们也可以使用 C# 编程动画。

我们现在将更多代码添加到 C# 文件 MainPage.xaml.cs 中。首先，我们对右臂进行编程。在项目的解决方案资源管理器中，双击文件 MainPage.xaml.cs。然后，在 MainPage() 构造函数中添加以下代码。不要删除任何代码。只需将代码添加到现有模板中即可。

```
public partial class MainPage : PhoneApplicationPage {
    DateTime startTime;
    int resume = 1;
    // Constructor
    public MainPage() {
        InitializeComponent();
        startTime = DateTime.Now;
        CompositionTarget.Rendering += OnCompositionTargetRendering;
        myStoryboard.Begin();
    }

    void OnCompositionTargetRendering(object sender, EventArgs args) {
        // Angle directly controlled rotation for rotation1
        rotate1.Angle = (rotate1.Angle + resume * 0.5) % 360;
        // Time-controlled rotation for rotation2
        TimeSpan elapsedTime = DateTime.Now - startTime;
        rotate2.Angle = resume * elapsedTime.TotalMinutes * 1000;
    }
}
```

在上述代码中，我们使用了两种不同的方法来控制旋转。rotation1 使用角度值，而 rotation2 使用经过的时间。现在，我们可以测试手机以查看手臂移动。

接下来，我们将进一步编程三个按钮，以停止和恢复头部、腿部和手臂的移动。为了在每个按钮后面添加事件处理程序，我们双击每个按钮以在事件处理程序中创建模板，然后在事件处理程序中添加代码。

首先，双击 Hand 按钮。它将带我们进入 MainPage.xaml.cs 并为按钮创建事件处理程序模板。我们可以添加一行代码：resume = 0；这一行代码将冻结手臂的移动。

```
private void button2_Click(object sender, RoutedEventArgs e)
{
    resume = 0; // Add this line code. It will freeze the arms
}
```

返回到 MainPage.xaml 页面，双击 Head 按钮。它将带我们进入 MainPage.xaml.cs 并为按钮创建代码模板。同样，我们添加一行代码：myStoryboard.Pause()；

```
private void button3_Click(object sender, RoutedEventArgs e)
{
    myStoryboard.Pause(); // This line of code will freeze head.
}
```

这一行代码将暂停分镜图，从而停止头部和腿部的移动。

最后，返回到 MainPage.xaml 页面并双击 Resume 按钮。它将带我们进入 MainPage.xaml.cs 并为按钮创建代码模板。我们添加两行代码：

```
private void button1_Click(object sender, RoutedEventArgs e)
{
    resume = -1; // Make arms rotate in the opposite direction
    myStoryboard.Begin();
}
```

代码的第一行（resume = -1;）将使手臂向相反方向旋转，第二行代码再次启动分镜图，使头部和腿部重新移动。

现在，我们已完成动画的所有部分，可以使用 Visual Studio 菜单命令：调试 -> 开始执行（不调试）来测试程序。图 6.26 显示了动画的几个屏幕截图。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_399_0.png)

图 6.26. 带有多对象动画的手机应用屏幕截图。

Windows Phone 支持 SOAP 和 RESTful 服务，我们可以轻松地在 Windows Phone 模板上重新实现我们的 Web 应用程序。图 6.27 显示了一个安全信使手机应用，它调用在第 6 章第 6.3 节中开发并在 ASU Web 服务和 Web 应用程序存储库中部署的加密和解密服务。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_400_0.png)

图 6.27. 使用加密和解密服务的安全信使应用屏幕截图。

应用程序 MainPage.xaml.cs 后面的 C# 代码（包含加密函数）如下所示：

```
namespace EncryptDecryptApp {
public partial class MainPage : PhoneApplicationPage {
public string msgEncrypted;
public MainPage() // Constructor { InitializeComponent(); }
protected override void OnNavigatedTo(System.Windows.Navigation.NavigationEventArgs e) {
base.OnNavigatedTo(e); // try to receive msg from another page
string msg = "";
// Retrieve the string that is passed in the navigation URI
if (NavigationContext.QueryString.TryGetValue("msg", out msg))
textBlock1.Text = msg; // put the received data in TextBox
}
private void Encrypt_Click(object sender, RoutedEventArgs e) {
string msg1 = textBox1.Text;
encryption.ServiceClient prxyEncryption = new encryption.ServiceClient();
prxyEncryption.EncryptCompleted += new EventHandler<EncryptCompletedEventArgs>(prxyEncryption_EncryptAsync);
prxyEncryption.EncryptAsync(msg1); // call encryption service
}
private void prxyEncryption_EncryptAsync(object sender, EncryptCompletedEventArgs e) {
textBlock1.Text = e.Result;
}
private void send_Click(object sender, RoutedEventArgs e) {
this.NavigationService.Navigate(new Uri("/decrypt.xaml?msg=" + textBlock1.Text, UriKind.Relative));
}
}
}
```

decrypt.xaml.cs 后面的 C# 代码如下所示：

```
namespace EncryptDecryptApp {
    public partial class decrypt : PhoneApplicationPage {
        public decrypt() { InitializeComponent(); }
        protected override void OnNavigatedTo(System.Windows.Navigation.NavigationEventArgs e) {
            base.OnNavigatedTo(e); // try to receive msg from another page
            string msg = "";
            // Retrieve the query string values that were passed in the navigation URI
            if (NavigationContext.QueryString.TryGetValue("msg", out msg))
            textBlock1.Text = msg; // put the received data TextBox
        }
        private void decrypt_Click(object sender, RoutedEventArgs e) {
            string msgEncrypted = textBlock1.Text;
            encryption.ServiceClient prxyEncrypt = new encryption.ServiceClient();
            prxyEncrypt.DecryptCompleted += new EventHandler<DecryptCompletedEventArgs>(prxyEncrypt_DecryptAsync);
            prxyEncrypt.DecryptAsync(msgEncrypted);
        }
        private void prxyEncrypt_DecryptAsync(object sender, DecryptCompletedEventArgs e) {
            textBlock1.Text = e.Result;
        }
        private void Encrypt_Click(object sender, RoutedEventArgs e) {
            string msg = "";
            this.NavigationService.Navigate(new Uri("/MainPage.xaml?msg=" + msg, UriKind.Relative));
        }
    }
}
```

安全信使应用不涉及动画，其开发过程与网站应用程序几乎没有区别。图 6.28 显示了实现模拟迷宫导航应用的手机应用。由于迷宫可以修改且机器人可以在迷宫中移动，因此需要大量的动画编程。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_402_0.png)

图 6.28. 迷宫导航应用屏幕截图。

## 6.7 云计算与大数据处理

云计算和大数据近期备受关注。云计算提供了一种新的计算基础设施，能够以动态、可扩展和虚拟化的方式，将计算资源作为公用事业快速交付。与传统的基于桌面的计算相比，云计算的优势包括敏捷性、较低的入门成本、设备独立性、位置独立性和可扩展性。近期，IT 巨头们开发了各自的云计算环境，包括 Amazon Elastic Compute Cloud、Google App Engine (GAE)、Microsoft Azure、Oracle Exalogic Elastic Cloud 和 Salesforce.com 云。云计算的能力使得处理极大规模的大数据集以挖掘有价值信息成为可能。

### 6.7.1 云计算

云计算向客户提供大规模服务交付，并允许在“按需付费”模式下进行灵活付款，客户无需拥有 IT 基础设施或软件应用程序。在这里，客户可以是软件应用程序或软件应用程序的最终用户，因为 SaaS 既指作为软件组件的服务，也指面向最终用户的应用程序。

云计算通常包含几个关键组件，包括：

- 顶层：该层托管软件即服务（SaaS），供用户在应用程序中使用；
- 第 2 层：该层提供平台即服务（PaaS）；
- 第 3 层：该层提供基础设施即服务（IaaS）的基本支持；以及
- 第 4 层：这是最低层，提供数据中心。

当前大多数云都构建在现代数据中心之上。它们集成了 IaaS、PaaS 和 SaaS，并将这些服务作为公用事业提供，因此客户按使用量付费。

数据中心：这一层为云提供硬件。数据中心通常建在人口稀少、能源费率低且自然灾害概率低的地区。现代数据中心通常由数千台通过高速网络互连的服务器组成，配备大量磁盘存储和缓存。





#### 基础设施即服务
构建在数据中心层之上，IaaS 层虚拟化了数据中心的计算能力、存储和网络连接，并作为预配置服务提供给消费者。用户可以按需弹性伸缩这些计算资源。通常，多个租户共存于同一基础设施资源上。该层的示例包括 Amazon EC2 和 Microsoft Azure 平台。

#### 平台即服务
通常被称为云中间件，PaaS 提供一组服务的开发平台，以协助在云上进行应用程序设计、开发、测试、部署、监控和托管。它通常不需要下载或安装软件，并支持地理分布的团队协作开展项目。Google App Engine、Microsoft Azure 和 Amazon Map Reduce/Simple Storage Service 都是该层的示例。

#### 软件即服务
SaaS 是按需以服务形式呈现给最终用户的应用软件，通常在浏览器中使用。它使用户免受软件部署和维护的麻烦。软件会从云端自动更新，通常无需购买额外许可证。功能可以按需请求，并且更新更频繁。此外，由于 SaaS 应用程序通常是面向服务的程序，因此可以轻松与其他混搭应用程序集成。SaaS 的一个示例是 Google 地图，它可以参与网络上的各种混搭应用程序。其他示例包括 Salesforce.com 和 Zoho 生产力及协作套件。

四个层级之间的界限并不明显。一个层级的组件和功能也可以被视为属于另一个层级。例如，数据存储服务可以被视为 IaaS 或 PaaS。

在云环境中，一切都可以实现并视为一种服务。SaaS 运行在云环境之上，向客户交付基于 Web 的服务，并将应用程序功能、部署和维护的 IT 责任转移给服务提供商。客户不拥有软件，而是为软件提供的 Web 服务付费。用户通常使用 API 来访问 Web 上的服务。尽管它被称为软件即服务，但设备和物联网（例如机器人即服务 (RaaS)）也包含在 SaaS 层级中，以将云计算扩展到物理世界。

PaaS 运行在云环境中间，并利用 IaaS 提供的计算、通信和存储资源，为 SaaS 的执行提供计算环境。这些功能传统上由操作系统提供；然而，PaaS 可能比传统计算系统拥有更多资源，并且需要实时处理数百万用户。PaaS 使用的一种常见技术是虚拟化，它为最终用户或 SaaS 提供许多虚拟系统。

在典型的云环境中，IaaS 可能拥有数千甚至数十万个处理器，并具有大容量存储能力。

请注意，SaaS 应用程序也可以被视为传统服务，因为两者都基于 SOC，并可能使用常见的面向服务的技术，例如发布、搜索、发现、本体、组合和策略强制执行。然而，SaaS 应用程序确实与服务应用程序有以下不同之处：

- 服务应用程序可能驻留在本地计算机上（例如笔记本电脑或台式机），也可以作为由服务器支持的 Web 服务提供。相比之下，SaaS 应用程序必须是 Web 应用程序，并且必须运行在具有大量计算和存储资源的服务器之上。

- 服务应用程序可以由多人共享，但每个用户看到的都是具有相同功能的同一服务；相比之下，SaaS 应用程序可以由多人共享，但每个用户可能以不同的方式看到同一 SaaS 应用程序，拥有不同的用户界面和功能。例如，用户可以自定义用户界面，并请求将特定新项目显示为优先项目。Gmail 是典型的 SaaS 应用程序，用户可以在其中指定用户界面并请求特定功能。此功能在服务应用程序中通常不可用。这是 SaaS 的可配置性。

- SaaS 应用程序通常使用多租户架构，即使用相同的软件为具有不同功能的多个客户提供服务。然而，典型的服务应用程序不具备这种多租户架构。

SOA 与云计算相关。具体来说，SOA 是一种架构模式，指导业务解决方案创建、组织和重用其计算组件；而云计算是一组使能技术，为企业构建 SOA 解决方案提供更大、更灵活的平台。换句话说，SOA 与云计算将共存、互补并相互支持。

请注意，SaaS 参与者至少包括以下人员：

- **最终用户：** 他们消费所提供的服务并为这些服务付费。他们还可以形成兴趣社区 (COI) 来共享自己的服务和经验。

- **业务提供商：** 业务提供商吸引、影响、部署并支持客户使用服务。

- **服务提供商：** 服务提供商为用户创建、迁移和组合服务。请注意，服务提供商不需要提供运行这些服务的平台；服务提供商可以使用公有云、私有云或混合云环境运行其软件。

- **平台运营商：** 他们提供一个平台，用于管理服务从创建到部署、运行和下架的整个生命周期。

云可以是所有人都可以访问的公有云，也可以是仅特定组织内的人员可以访问的**私有云**，还可以是部分资源对公众开放而其他资源仅对特定人员开放的**混合云**。一般来说，云计算具有以下特性：

- **面向服务的计算：** 大多数云环境支持 SOC 和 SaaS。因此，云环境通常支持服务的发布、发现和组合，包括应用服务以及信息服务、存储服务和通信服务等支持服务。

- **基于 Web 的操作：** 人们将使用网络上提供的软件，并且该软件通常作为运行在 PaaS 和 IaaS 上的 SaaS 提供。此功能提供**_设备和位置独立性_**。

- **通过动态预配置实现可扩展计算：** 典型的云环境将自动提供足够的资源来完成请求的任务。这可能涉及自动工作负载检测、自动资源分配、负载均衡、智能调度以及处理器集群上的并行处理。

- 具有自动化配置和定制的多租户架构：与让客户使用个性化软件不同，多个客户可以共享同一软件。这样一来，软件开发成本可以降低，因为只需开发一个软件版本。然而，每个客户可能仍然觉得软件是为他们定制的。

- 可靠性和可用性：云环境通常具有冗余资源，以便当系统的某些部分出现故障时，系统的其余部分可以自动从故障中恢复。此外，这将在用户不知情的情况下完成，因为恢复将由系统自主执行。

- 通过隔离和策略强制执行实现安全性：由于云环境通常对分布式资源提供集中管理，因此数据安全至关重要。此外，在多租户架构中，由于软件和数据库可能在互不相识的不同客户之间共享，用户将要求高安全保障。各种安全策略可能在运行时强制执行，以确保系统安全。

- 自动化系统维护和升级：云环境通常会自动维护其资源，包括软件和机器升级。软件升级可以通过服务更新、软件配置和数据库设计来处理；系统更新将包括系统管理和硬件更换。此外，这些更新可以在用户同时使用各种云服务时执行。

### 6.7.2 大数据

大数据是指一组数据集的术语，这些数据集非常大且复杂，以至于使用现有的数据库管理工具或传统数据处理应用程序进行处理变得困难 [http://en.wikipedia.org/wiki/Big_data]。大数据的来源主要来自通过社交网络的人类以及物联网 (IoT) 中的设备。大数据处理的挑战不仅在于数据量，还在于数据类型和新数据生成的速度。计算机系统中存储的数据有三种类型：

- 结构化数据：传统关系数据库中的数据表。SQL 是典型的查询语言。

- 半结构化数据：存储在 XML 数据库中的 XML 文件，如第 4 章和本章所讨论。

- 非结构化数据：非结构化或半结构化的数据，主要是语音、照片和视频文件等流式数据。

大数据系统通常包含所有类型，大数据处理将同时处理所有类型。因此，大数据系统中的数据类型称为多结构化。大数据系统可以由多个 V 特征描述，包括：

- 价值：大数据被认为是在互联网（通信）和云计算（计算）之后的下一个重大事物。它可以为社会和经济带来巨大价值。

- 容量：一个不断变化的目标，从 PB（10^15 字节）、EB（10^18）、ZB（10^21）到更多。





- **速度**：实时数据需要实时响应。

- **多样性**：来自不同来源、具有不同语义的数据被集成到不同的应用中。

- 数据结构的可变性：多结构化数据。

- **真实性**：处理大数据需要消除噪声并具备容错能力。

- **易失性**：并非所有数据都可以存储，有些数据会被永久删除，因此，大数据处理系统需要选择性地存储和组织数据，以最大化其价值。

大数据系统需要来自不同领域的技术。支持的关键技术包括基础设施、管理和分析技术，其中：

- **基础设施**：并行计算、云计算、存储和数据库设施。可扩展性是这里的关键问题，包括纵向扩展（scale up）和更重要的是横向扩展（scale out）。

- **管理**：组织数据和设施，包括数据表示和管理、NO-SQL（Not Only SQL）运动、用于非结构化数据的键值存储、用于优化和折中的 CAP（一致性与数据完整性、可用性与可靠性、分区与分布）理论、MapReduce 和 Hadoop。

- **分析技术**：专门针对特定应用中处理大数据而开发的技术，包括聚合和统计；例如，数据仓库、数据中心和 OLAP（联机分析处理）；索引、搜索和查询；关键字搜索与模式匹配（XML/RDF）；以及使用数据挖掘和统计建模进行知识发现。

MapReduce 的概念基于我们在第 4 章中讨论过的高阶函数 Map 和 Reduce，其中：

- **Map**：将数据列表分为 n 个子集，每个处理器对一个子集执行相同的操作进行计算。

- **Reduce**：将子集的结果合并为一个结果。

假设作业被分为 n 个片段。对于每个片段 i，其中 i = 0, 1, 2, ..., n-1。

- 一个 Map 操作接受一个键值对 <k1i, v1i> 并生成一个新对 <k2i, v2i>。所有 Map 操作将生成一个列表 <k2i, v2i>，其中 i = 0, 1, 2, ..., n-1。

```
Map: list < k1i, v1i > yields list < k2i, v2i >
```

- 一个 Reduce 操作接受来自所有 Map 的所有 n 个输出并生成一个单一元素 <k4, v3>。

```
Reduce: < k3, list v12 > yields < k4, v3 >
```

注意：示例中 Map 和 Reduce 不采用列表操作名称，因为该操作是隐含的。

大数据系统已应用于许多领域。例如：

- **医疗保健**：大数据系统可以关联所有患者数据、医生决策和结果，需要本体论。

- **国家安全**：犹他数据中心是全面国家网络安全计划的大数据系统。任务属于机密。

- **税务**：美国国税局收集所有组织和个人的所有数据，以检测任何逃税行为。

- **信用评分**：美国公司收集每个持有社会安全号码的人的多种金融相关活动。

- **零售商**：不仅亚马逊和 eBay 等在线零售商，而且沃尔玛和塔吉特等传统零售商，每小时都有数百万笔交易需要处理。

- **推荐系统**：信息过滤系统的一个子类，用于预测用户对物品的评分、排名和偏好，或用户购买该物品的概率。

- **房地产**：收集 GPS 信号，帮助购房者确定不同时间开车上班所需的时间。

## 6.8 总结

本章介绍了 C# 编程的基础知识以及新兴的 SOA 和其支持的编程范式。我们首先通过特性和示例比较和对比了 C++ 和 C#。然后，我们讨论了 SOC 范式，包括基本概念、服务提供者、服务代理和应用构建者的三方模型。我们讨论了 WS 及其支持技术。本章提供了作为服务提供者开发 WS、在服务目录中发布和发现 WS，以及使用现有 WS 组合 Forms 应用程序和网站应用程序的示例。

面向服务架构作为一种新的编程范式出现，并已证明其作为主导编程范式的强大实力。包括惠普、IBM、英特尔、微软、甲骨文、SAP 和 Sun Microsystems 在内的所有主要计算机公司都已进入这一新范式，并利用新范式生产软件甚至硬件系统。随着 SOA 应用部署的增加，对 SOA 编程技能的需求也在增加。这种新的 SOA 范式不仅在编程实践中很重要，而且也对编程理论的概念和原则做出了贡献。事实上，SOA 编程应用了更高层次的抽象，构建大型软件应用所需的技术细节更少。我们，本书的作者，是 SOA 编程领域的领先研究者和教育者。

面向服务架构已应用于 Web 应用程序和智能手机应用程序开发。本章讨论了用于 Web GUI 应用程序开发的 ASP.Net 开发环境，以及用于 GUI 和动画应用程序开发的 Silverlight。

## 6.9 作业、编程练习和项目

1. 选择题。每个问题只能选择一个答案。如果多个答案都可接受，请选择最佳答案。

- 1.1 哪种编程范式支持最高级别的抽象？
  - [ ] 命令式
  - [ ] 面向对象
  - [ ] 函数式
  - [ ] 面向服务

- 1.2 哪种语言支持自动垃圾回收？
  - [ ] C
  - [ ] C++
  - [ ] C#
  - [ ] 都不是

- 1.3 在 SOC 范式中，谁需要详细了解编程语言？
  - [ ] 服务提供者
  - [ ] 服务代理
  - [ ] 应用构建者
  - [ ] 都不是

- 1.4 在 SOC 范式中，哪一方需要使用面向对象编程语言？
  - [ ] 服务提供者
  - [ ] 服务代理
  - [ ] 应用构建者
  - [ ] 都不是

- 1.5 C# 不支持以下哪个特性？
  - [ ] 预处理器指令
  - [ ] 重写
  - [ ] 宏
  - [ ] switch 语句

- 1.6 C# 不支持以下哪个特性？
  - [ ] 多重继承
  - [ ] 指针
  - [ ] 数组
  - [ ] for each 语句

- 1.7 C# 的 using namespace 指令替换了什么？
  - [ ] C++ 中的声明
  - [ ] 指针
  - [ ] printf 语句
  - [ ] 头文件

- 1.8 哪种语言同时用于面向对象和面向服务计算？
  - [ ] C
  - [ ] C++
  - [ ] C#
  - [ ] Scheme

- 1.9 WSDL 用于描述什么？
  - [ ] Web 服务的控制流
  - [ ] Web 服务的语法
  - [ ] Web 服务的接口
  - [ ] Web 服务的语义

- 1.10 UDDI 用于什么？
  - [ ] 描述 Web 服务的接口
  - [ ] 发布 Web 服务
  - [ ] 组合 SOA 应用程序
  - [ ] 调用远程 Web 服务

- 1.11 UDDI 中的绿页用于什么？
  - [ ] 描述服务提供者的联系信息
  - [ ] 描述 Web 服务的服务类型
  - [ ] 描述远程调用 Web 服务的技术细节
  - [ ] 描述 Web 服务可靠性和可信度的测试结果

- 1.12 SOAP 用于什么？
  - [ ] 描述 Web 服务的接口
  - [ ] 组合 SOA 应用程序
  - [ ] 发布 Web 服务
  - [ ] 调用远程 Web 服务

- 1.13 Web 服务和 Web 应用程序有什么区别？
  - [ ] Web 服务旨在被计算机程序访问。
  - [ ] Web 服务旨在被人类用户访问。
  - [ ] Web 应用程序旨在被计算机程序访问。
  - [ ] Web 应用程序是 Web 服务的同义词。

- 1.14 在 Windows Phone 应用中，可以在哪里编程动画？选择所有适用项。
  - [ ] 在 HTML 文件中
  - [ ] 在 XAML 文件中
  - [ ] 在 C# 文件中
  - [ ] 在 Web.config 文件中

- 1.15 如果希望对象从一个点跳到另一个点，应该使用哪个动画类？
  - [ ] DoubleAnimation
  - [ ] PointAnimation
  - [ ] DoubleAnimationKeyFrame
  - [ ] SingleAnimation

- 1.16 SaaS 有哪些特性？
  - [ ] 它与 SOA 软件相同，没有区别。
  - [ ] SaaS 根本不使用 SOA 技术。
  - [ ] SaaS 类似于 SOA 软件；然而，它通常托管在云环境中。
  - [ ] SaaS 与 Web 服务相同。

- 1.17 PaaS 提供什么？
  - [ ] 软件组件和服务
  - [ ] 应用程序开发环境
  - [ ] 计算能力
  - [ ] 内存和磁盘空间

- 1.18 大数据系统处理哪种类型的数据？
  - [ ] 结构化数据
  - [ ] 半结构化数据
  - [ ] 非结构化数据
  - [ ] 所有这些类型

- 1.19 在大数据特性中，真实性是什么意思？
  - [ ] 噪声消除和容错
  - [ ] 多结构化数据
  - [ ] 实时数据处理
  - [ ] 数据的易失性

- 1.20 MapReduce 在大数据系统中用于哪里？
  - [ ] 基础设施
  - [ ] 管理





- [ ] 分析技术   - [ ] 数据类型

- 2. 在表 6.1 中添加一列，以比较 Java 与 C++ 和 C#。

- 3. 比较 C++ 和 C# 的异同。

- 3.1 C# 中可以使用作用域解析运算符吗？

- 3.2 C# 程序需要构造函数吗？C# 程序需要析构函数吗？

- 3.3 C# 中是否有全局函数（位于任何类之外的函数）？

- 3.4 C# 是否支持栈对象（从语言栈获取内存的对象）？

- 4. 第 3.1 节中 C++ 的队列和优先队列示例（`queue` 类）的一部分已在第 6.1 节中用 C# 重写。完成 C# 中的优先队列类。

- 5. 比较面向对象编程范式与面向服务编程范式的异同。

- 6. 面向对象软件开发与面向服务软件开发之间的主要区别是什么？

- 7. 对数组或数字列表进行排序是一项常用的服务。

- 7.1 使用高效算法（例如，归并排序）和 C# 编写一个用于浮点数的排序程序；将其封装为 Web 服务；并将其部署为 Web 服务。

- 7.2 将 Web 服务注册到免费的 UDDI 服务器。

- 7.3 构建一个需要排序服务的基于 Windows 的应用程序，并使用你放置在 Web 服务器上的 Web 服务来执行所需的排序任务。

- 8. 在本作业中，你将使用 C# 编写一个“拯救海龟”游戏。如图 6.29 所示，你的程序应显示一个带有海龟的随机图案，其中“M”表示站立的海龟，“W”表示仰躺的海龟。游戏的目标是使用最少时间和最少操作次数让所有海龟站立。玩家可以选择以下游戏动作之一：
  - 选择一列（例如，c2）：该列上的所有海龟将被翻转。（M → W 和 W → M）。
  - 选择一行号（例如，r3）：该行上的所有海龟将被翻转。
  - 选择一列和一行号（例如，c2r3）：该位置的海龟将被翻转。
  - 输入 q 退出游戏。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_411_0.png)

图 6.29. 两种图案及可能的解法。

游戏应提供不同大小和复杂度的多个级别，例如，不同的大小（3 x 3）、（5 x 5）、（7 x 7）和（9 x 9）以及不同的海龟放置方式。游戏从玩家选择的级别开始。在连续获胜一定次数后，游戏将进入下一级（如果有下一级）。在最高级别，将持续显示同一级别的游戏，直到输入 "q"。

每场比赛（图案）结束时的得分和总分将按以下公式计算：

比赛得分：MS = (200 + L)/t - 5* Nm - 10* Ni。如果 MS < 0，则设置 MS = 0。

总分：每场比赛后 TS = TS + MS，TS 的初始值为 0。

其中
- L 是 GameLevel 类型的级别，可取值为简单、中等、困难和极难。
- t 是从显示图案到玩家赢得一场比赛（所有海龟都站立）的时间间隔（以秒为单位）。
- Nm 是输入列号或行号时的翻转操作次数。
- Ni 是同时输入列号和行号时的单个翻转操作次数。

- 8.1 使用 C# 实现拯救海龟游戏。

- 8.2 将可重用函数转换为 Web 服务并将其放入 Web 服务器。游戏必须使用 Web 服务，而不是本地函数。

- 8.3 使用可重用函数构建另一个游戏；你可能需要添加一些额外的函数（Web 服务）。

- *8.4 将游戏保存为 Pocket PC 或 PDA 格式，以便游戏可以在 Pocket PC 或 PDA 上运行。

- 9. 这是一个小组项目。图 6.30 显示了一个教学助手本体（TAO）系统，可用于帮助教师保存他们的测试问题，也可供学生提问和获取答案。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_412_0.png)

图 6.30. 一个教学助手本体。

该系统允许教师向系统中添加新课程（例如，cse565），并向系统中添加章节、节、问题和解答。它还允许教师指定本体中数据之间的某些关系（限制），例如，限制 1：如果两个问题出现在同一份试卷中，则必须按给定顺序排列；限制 2：两个问题不能出现在同一份试卷中。

### 9.1 将以下函数实现为 Web 服务并将服务保存到 Web 服务器上。

- 1. addTreeNode(subRoot, name);

- 2. removeTreeNode(nodeName);

- 3. addTreeLeaf(subRoot, name);

- 4. removeTreeLeaf(leafName);

- 5. selectLeaf(leafName);

- 6. takeTest(testName);

- 7. gradeTest(testName, grade);

- 8. enterGrade(roster, testName, grade);

- 9. sort(roster);

- 10. display(roster, range);

- 11. login(userName, pwd);

- 12. logout();

### 9.2 将这些 Web 服务注册到免费的 UDDI 服务器。

### 9.3 利用上述 Web 服务构建以下应用程序。

- 1. testPaper(subRoot, name);
  - login(userName, pwd);
  - selectLeaf(name) ... selectLeaf(name_n);
  - buildTest(testName);
  - logout();

- 2. testGiving(testName);
  - login(userName, pwd);
  - takeTest(testName);
  - gradeTest(testName, grade);
  - enterGrade(roster, testName, grade);
  - logout();

- 3. reportGrade(roster, key1, key2, key3);
  - login(userName, pwd);
  - sort(roster);
  - display(roster, range);
  - logout();

- 10. 图 6.31 显示了在线书店的组件架构模型。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_413_0.png)

图 6.31. 在线书店的组件。

#### 10.1 使用流程规范语言（例如 BPEL4WS、PSML-S、WSFL 或 C#）定义书店的流程。

### 10.2 在可能的情况下，在互联网上查找现有服务，并将服务绑定到你的流程模型中以执行所需功能。

### *10.3 使用验证工具检查流程模型的属性，例如完整性、一致性、可达性、死锁等。

### *10.4 使用测试用例生成工具生成测试用例，并将测试用例应用于测试你的程序。

### *10.5 基于测试数据应用可靠性模型来评估程序的可靠性。

# 附录 A

# 基本计算机体系结构和汇编语言编程

在本附录中，我们首先介绍不同的计算机体系结构，并讨论体系结构如何影响汇编语言级别的程序编写方式。然后我们简要地考察局部变量如何在语言栈上分配。

## A.1 基本计算机组件和计算机体系结构

在最高层面上，计算机系统可以抽象为由五个组件组成：控制、数据通路、内存、输入和输出。

**控制** 告诉其他组件、数据通路、内存、输入和输出设备，根据程序指令该做什么。换句话说，计算机的控制组件解码指令，并向其他组件发送控制信号以执行所需操作。

**数据通路** 由一个指令寄存器（IR）、多个数据寄存器和一个算术逻辑单元（ALU）组成。数据寄存器缓冲从内存中获取的数据，ALU 对寄存器中以及可能在内存中存储的数据执行基本算术和逻辑操作。由于所有高级操作都分解为基本算术和逻辑操作，数据通路是以所需方式操作数据的组件。数据通路和控制也称为 **处理器**，因为它们密切相关，并且通常实现在单个芯片上。

**内存** 存储从程序翻译而来的指令（机器语言代码）和数据。

**输入和输出组件** 是用户与计算机之间的接口。输入组件将用户的输入写入内存，输出组件从内存中读取数据并将其发送给用户。键盘、鼠标和扫描仪是典型的输入设备，屏幕、打印机和扬声器是计算机系统的典型输出设备。

图 A.1 显示了五个组件及其交互。典型过程如下。计算机程序通过键盘输入并存储在内存中。程序被编译成机器码并存储到内存中。执行此程序时，一次将一条指令获取到数据通路中。

例如，假设一条加法指令

```
add R1, R2, R3 // R1 = R2 + R3
```

被获取到数据通路中的 IR。控制从 IR 读取指令，解码指令，并发现该指令是将寄存器 R2 和 R3 的内容相加，并将结果 R2+R3 存回寄存器 R1。然后控制向数据通路发送适当的控制信号以完成所需操作。





![](img/2d62ff58ee858b9744f03ead2bbceaf2_415_0.png)

图 A.1. 计算机系统的五组件模型。

在以下讨论中，我们将关注数据通路、存储器以及这两个组件的组织方式，因为它们与命令式编程直接相关。

图 A.2 展示了四种不同的计算机系统架构。图 A.2(a) 中的 **存储器-存储器架构** 在数据通路中没有数据寄存器，因此，ALU 必须直接从存储器获取操作数。由于存储器访问（MA）非常慢，这种架构简单但极其缓慢。图 A.2(b) 中的 **累加器架构** 具有一个称为累加器的数据寄存器。一个操作数始终位于累加器中，并且在任何 ALU 操作之前，数据都必须被加载到累加器中。结果也会写回累加器。在图 A.2(c) 中的 **栈架构** 中，数据寄存器被组织为后进先出栈。ALU 只能从栈顶获取操作数。结果会被压入栈顶。图 A.2(d) 中的图表称为 **加载-存储架构**。它是栈架构的一种推广，其中 ALU 可以从任何寄存器获取操作数，并将结果写回任何寄存器。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_415_1.png)

![](img/2d62ff58ee858b9744f03ead2bbceaf2_415_2.png)

![](img/2d62ff58ee858b9744f03ead2bbceaf2_415_3.png)

![](img/2d62ff58ee858b9744f03ead2bbceaf2_415_4.png)

图 A.2. 四种主要的计算机架构。

## A.2 计算机架构与汇编编程

为了了解架构如何影响我们编写程序的方式，我们在表 A.1 中展示了在四种架构上解决相同计算问题的汇编语言程序：

```
y = x1 * x2 + x3 * x4
```

其中 x1、x2、x3、x4 和 y 对应存储器位置。

我们现在比较四种架构上程序的指令计数（IC）和 MA。寄存器或累加器访问比存储器访问快得多，因此在分析中可以忽略。

在存储器-存储器架构上，这三条指令执行以下操作：

```
y1 = x1*x2;
y2 = x3*x4;
y = y1*y2;
```

由于每条指令都涉及从存储器读取两个操作数并将结果写回存储器，因此存储器访问总数为 9。

| 存储器-存储器 | 累加器 | 栈 | 加载-存储 |
|---|---|---|---|
| mult y1, x1, x2 | Load x1 | Push x1 (Load x1) | Load R1 x1 |
| mult y2, x3, x4 | mult x2 | Push x2 (Load x2) | Load R2 x2 |
| add y, y1, y2 | Store y1 | mult | Load R3 x3 |
| | Load x3 | Push x3 (Load x3) | Load R4 x4 |
| | mult x4 | Push x4 (Load x4) | mult R1 R1 R2 |
| | Add y1 | mult | mult R3 R3 R4 |
| | Store y | Add | Add R1 R1 R3 |
| | | Pop y (Store y) | Store R1 y |
| IC | MA | IC | MA | IC | MA | IC | MA |
| 3 | 9 | 7 | 7 | 8 | 5 | 8 | 5 |

表 A.1. 四种架构上的汇编语言程序。

在累加器架构中，所有算术运算的一个操作数默认位于唯一的寄存器（累加器）中，结果始终写回累加器。在本示例中，为了执行 x1*x2，x1 首先被加载到累加器中，乘法指令将累加器的内容与 x2 相乘，结果写回累加器。然后将累加器的内容存储到存储器位置 y1，从而为下一次乘法释放累加器。该程序有七条指令，每条指令恰好有一次 MA，共计七次存储器访问。

在栈架构中，所有操作的操作数都假设位于栈顶，结果也写回栈顶。栈由一组寄存器或一块可存储数据的内存组成，可以对数据执行两种操作：push x 和 pop x。前者从存储器位置 x 加载数据并将其放入栈顶，后者获取（并移除）栈顶数据并将其存储到存储器位置 x。图 A.3 展示了表 A.1 中基于栈的程序的执行过程。你可以把栈想象成一个只有一个访问点（push 和 pop）的存储隔间（或弹匣），并使用弹簧将可用项目保持在访问点处。当新项目被压入栈时，栈中已有的所有项目都会下移一位。当栈顶项目被移除时，栈中所有项目都会上移一位。

例如在表 A.1 中，x1、x2、x3 和 x4 的值存储在内存中。要计算：

```
y = x1 * x2 + x3 * x4
```

x1 的值通过操作 Push x1 被压入（复制到）栈中。然后 x2 被压入栈。操作 mult 会弹出栈顶的两个值（依次）并执行乘法。x1*x2 的结果，假设为 (x12)，被压回栈中。同样，x3 和 x4 被压入栈，x3*x4 的结果，假设为 (x34)，被压回栈中。操作 add 会弹出栈顶的两个值（依次）并执行加法。结果 (x12+x34) 被压回栈中。最后，操作 pop y 将栈顶数据移动到存储器位置 y。栈状态返回到开始操作前的状态。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_417_0.png)

图 A.3. 使用栈计算 y = x1 * x2 + x3 * x4。

在实际实现中，栈与内存或数组具有相同的结构。我们使用指针或索引变量“top”来保存栈顶的位置。在执行 pop 和 push 操作时，我们不需要将栈中所有数据上下移动，只需移动变量 top 的值即可。图 A.4 通过移动 top 变量的位置展示了栈的状态。

该程序共有八条指令；然而，只有 push 和 pop 指令涉及存储器访问。因此，只有五次存储器访问。

最后一种架构是栈架构的一种推广，其中寄存器可以以任意方式访问，也就是说，ALU 可以从任意两个寄存器获取输入，而不仅仅是从栈顶指针下方的两个寄存器获取。这种额外的灵活性在本示例中并未减少 IC 和 MA 的数量，但一般来说，它可以减少 IC 和 MA。它还使编程更加容易。加载-存储架构，也称为精简指令集计算机（RISC）架构，是当今计算机系统中使用的主流架构。在以下示例中，我们将解释如何在加载-存储架构上编写程序，以及内存、寄存器和 ALU 的作用是什么。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_418_0.png)

图 A.4. 执行期间的栈状态。

假设我们要组织一场涉及大量球队和比赛的游戏。在本示例中，我们考虑八支球队 t0、t1、t2、...、t7。我们假设 t0 对阵 t1，t2 对阵 t3，以此类推。在第一轮中，第一轮的胜者将在第二轮比赛，第二轮的胜者将在第三轮比赛，如图 A.5 所示。

现在我们将了解如何以高效的方式组织比赛。我们将球队安置在一家拥有大量房间以容纳大量球队的酒店中。然而，酒店距离比赛场馆不远，球队需要（例如乘坐巴士）被运送到比赛场馆。为了节省时间并消除不可预见的交通情况，球队将被运送（加载）到靠近比赛场馆的候选室中。游戏设施的组织如图 A.6 所示。游戏设施类似于加载-存储架构。酒店对应内存，候选室对应寄存器，比赛场馆对应 ALU，巴士路线对应连接内存和寄存器的数据总线。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_418_1.png)

图 A.5. 比赛方案。

图 A.5 中的比赛组织可以通过以下伪汇编语言程序实现。双斜杠 // 后面的注释解释了每条指令的作用。指令 match(Z, X, Y) 实际上是一个过程调用，该过程的定义在程序末尾给出。该过程只是在 X 和 Y 之间选择较大的值并将其放入 Z。





![](img/2d62ff58ee858b9744f03ead2bbceaf2_419_0.png)

### 图 A.6. 游戏设施的组织。

```
// This program implements the organization in figure A.5. The teams (data)
// are preloaded in the memory locations 21, 22, 23, 24, 25, 26, 27, 28.
// round 1, four matches
load R1, mem[21] // load the content in memory location 21 into R1
load R2, mem[22] // load the content in memory location 22 into R2
match R1, R1, R2 // call procedure match. The winner is put back into
R1
load R3, mem[23] // load the content in memory location 23 into R3
load R4, mem[24] // load the content in memory location 24 into R4
match R3, R3, R4 // call procedure match. The winner is put back into
R3
load R5, mem[25] // load the content in memory location 25 into R5
load R6, mem[26] // load the content in memory location 26 into R6
match R5, R5, R6 // call procedure match. The winner is put back into
R5
load R7, mem[27] // load the content in memory location 27 into R7
load R8, mem[28] // load the content in memory location 28 into R8
match R7, R7, R8 // call procedure match. The winner is put back into
R7
// round 2, two matches
match R1, R1, R3 // two winners in round 1 play and put winner in R1
match R5, R5, R7 // other two winners in round 1 play and put winner in
R5
// round 3, one match, and store the final result
match R1, R1, R5 // two winners in round 2 play and put winner in R1
store R1, mem[20] // store the champion in memory location 20
// the "match" instruction is implemented as a procedure
```

```
match(Z, X, Y): // match procedure needs 3 parameters
if X > Y branch G // if X > Y, then jump to label G below
move Z Y // Y is greater than X, put Y in Z
branch L // unconditionally jump to L
G: move Z X // X is greater than Y, put X in Z
L: return Z // The larger value is put in Z
```

## A.3 子程序与栈上的局部变量

当今大多数操作系统都支持多任务处理。子程序（过程或函数）在完成前可能会被中断，并由第二个调用者调用（可重入）。子程序也可能调用自身（递归）。在这两种情况（可重入）和（递归）中，子程序都需要为每次执行提供独立的工作区（局部变量）。换句话说，每次调用子程序时，都必须创建一个新的工作区。事实上，在汇编语言层面，调用是可重入还是递归调用并没有区别。

在汇编语言层面，局部变量通过栈中的 **堆栈帧** 实现，并通过 **帧指针** 访问。栈通常是一块内存。如图 A.7 所示，栈通过栈指针 sp 访问。栈指针通常存储在寄存器中。当调用子程序时，返回地址（即子程序调用处的下一条指令的地址）会被存入栈中，并递增 sp。然后会创建一个堆栈帧（一块内存），并使用一个寄存器作为帧指针 fp 来访问帧中的内存位置。下面的代码说明了子程序调用的过程：

```
stack[sp] = PC; // store return address onto stack. PC: program counter.
sp++; // increment stack pointer
fp = sp; // set frame pointer
sp = frame_size; // create frame of frame_size
```

然后，如图 A.7 所示，我们在 stack[fp] 和 stack[fp+frame_size] 之间拥有用于局部变量的内存空间。当子程序完成并返回到调用程序时，将执行以下操作以将栈恢复到子程序调用前的状态：

```
sp = fp; // deallocate the stack frame
PC = stack[--sp] // restore the PC and thus
// the control will return to the caller
```

为了支持可重入和递归子程序调用，上述的帧创建和删除操作可以重复执行，从而在栈上创建嵌套帧，如图 A.8 所示。

事实上，与每次重入（递归）关联的帧指针值将存储在其堆栈帧中，因此无论子程序被调用多少次，我们只需要一个寄存器来存放帧指针。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_421_0.png)

### 图 A.7. 为子程序中的局部变量创建堆栈帧。

总结一下，本附录讨论了以下问题：

- 计算机系统的主要组件和基本计算机体系结构。
- 如何在不同体系结构上编写汇编语言程序以及如何编写命令式程序：将数据存储在内存中，将数据移入寄存器，在 ALU 中操作数据，将结果放回寄存器，最后将数据存回内存。
- 基于加载-存储体系结构的汇编语言程序示例。
- 子程序调用的过程，以及如何在子程序的可重入和递归场景中为局部变量创建堆栈帧。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_421_1.png)

### 图 A.8. 子程序的多次重入。

# 附录 B

# 支持 C、C++、Scheme 和 Prolog 的编程环境

操作系统是人与计算机之间的接口。它监督计算机的操作，包括存储和检索文件（文件管理系统）、调度程序执行以及协调程序执行。它还通过运行不同的编译器、链接器和运行时来支持计算机程序的开发环境。在本附录中，我们将讨论 Unix/Linux 和 Windows 操作系统，以及本书中讨论的 C、C++、C#、Scheme 和 Prolog 的编程环境。

## B.1 操作系统简介

没有软件的计算机系统是无用的。软件大致可分为两类：控制计算机本身运行的系统程序，以及为用户解决问题的应用程序。

最基本的系统程序是操作系统，它管理所有系统资源，并为应用程序的编写和执行提供基础。操作系统的目标是提供一个环境，使用户能够以方便且高效的方式执行程序。

最初，操作系统被定义为 **单体资源管理器**。根据这一定义，计算机被视为一组资源（如处理器、内存、设备和文件），这些资源需要在竞争任务或作业之间进行复用。在此背景下，操作系统解决的主要问题是资源的有序共享和保护：提供计算任务共享公共机器资源，同时保证任务之间必要的相互保护。共享和保护的控制基于对资源使用情况的详细状态信息的维护。操作系统必须不断更新状态信息，并在一个大型单体程序中跟踪所有资源。

随着计算机容量和应用领域的增长，计算机资源需要更复杂的管理，资源使用情况和状态信息的维护与同步变得越来越复杂。设计为单体资源管理器的操作系统变得越来越难以处理、难以理解、难以维护和难以测试。

较新的操作系统被视为对硬件的 **扩展**，为用户提供 **虚拟机**。计算机系统被视为结构化的资源类，每类资源由一组独立的程序管理。

将操作系统视为一组将真实资源转换为虚拟资源的软件模块的概念推广开来，可以将整个操作系统视为一段软件，它将真实计算机（包括所有资源）转换为由虚拟资源组成的虚拟机，如图 B.1.(a) 所示。从这个角度看，操作系统只不过是计算机硬件的软件扩展，使硬件更易于用户编程。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_423_0.png)

图 B.1. 计算机系统和操作系统。

在图 B.1.(b) 中，详细阐述了操作系统的层次。操作系统的核心是其内核。不同的设备管理器和驱动程序构建在内核之上。可以在管理器和驱动程序之上构建不同的中间件，以促进不同类型应用程序的通信和执行。操作系统 shell 便于人机交互界面。

- **内核**：执行基本所需功能，包括磁盘文件管理、内存管理以及用于任务调度和分发的处理器管理。操作系统的内核不可替换。
  - **文件管理器**：它管理二级存储（通常是磁盘）中的目录（或文件夹）。它允许用户创建、删除、更改目录并访问目录中的文件。文件通过目录路径访问：目录中目录的序列。例如，DOS（磁盘操作系统）基本上是一个文件管理器，因为 shell 和其他内核管理器非常简单。DOS 一次运行一个程序，因此内存管理器很简单。
  - **内存管理器**：它为主内存中的每个程序分配空间。它可以通过虚拟内存创造计算机比实际拥有更多内存的错觉。它在主内存和二级存储（磁盘）之间来回移动数据块（页）。在多任务和多处理器系统中，内存管理器很复杂。为了提高内存访问速度，计算机系统还使用缓存来缓冲频繁访问的数据。
  - **任务调度器和分发器**：图 B.2 显示了操作系统中任务状态和状态转换的示例。任务调度器将新任务添加到任务队列并从队列中删除已完成的任务。分发器控制任务表（就绪状态的任务）中任务的时间片分配。其他状态转换可以在任务程序中控制。

- **设备管理器和驱动程序**负责连接到计算机系统的外围设备，例如打印机、显示器、鼠标、键盘等。用户可以安装和卸载外围设备及其驱动程序。

- **中间件**：是安装的软件包，用于将通用操作系统映射到更特定用途的系统。嵌入式系统通常通过安装中间件来实现，以将嵌入式应用程序映射到其传感器和执行器。例如，VIPLE 中间件安装在 Linux 操作系统上，以促进通信和数据解释之间



ASU VIPLE 软件及连接到硬件的设备（传感器和电机）（http://neptune.fulton.asu.edu/VIPLE/）。

- **应用程序：** 特殊目的操作系统有一组预安装的应用程序，以完成给定的任务。通用目的操作系统允许用户开发和安装应用程序。

- **外壳：** 负责与用户通信的人机用户界面。有基于文本的外壳，例如 DOS 和 Linux，以及图形用户界面（GUI），例如 Windows、iOS 和 Android。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_424_0.png)

**图 B.2.** 操作系统中的状态及状态之间的转换。

存在不同类型的操作系统，它们在不同时期开发，服务于不同类型的应用程序。

**批处理操作系统。** 批处理操作系统之所以得名，是因为工作以卡片批次的形式提交给它们。一批卡片定义了一个作业。作业由一组相关任务组成，例如程序的编译、加载和执行。通常，一批卡片包括控制卡和程序卡。控制卡是操作系统的命令，告诉它如何处理随后的程序卡。例如，仅编译；或加载、执行并将结果打孔；或作为输入传递给驻留在文件系统中的某个应用程序。**远程批处理系统**与批处理系统的区别在于一个简单事实：作业不是在计算机现场提交，而是在通过网络与批处理系统连接的远程卡片阅读器处提交。远程卡片阅读器通常与打印机一起安装，因此用户可以在提交作业的现场获得结果。虽然作业的脱机准备持续了一段时间，但它在大多数系统中很快被取代。磁盘系统广泛可用，并大大改进了脱机操作。

**磁盘操作系统。** 计算机在处理一个作业的同时，可以同时将其非常少量的 CPU 用于（或使用 I/O 处理器）读入一个或多个作业并将其写入磁盘。因此，当当前作业完成时，计算机可以从其磁盘中快速检索另一批工作（从磁盘读取比读取一批卡片快得多）。同样，当作业需要打印机输出一行时，计算机首先将该行写入磁盘。当打印机可用时，该行会稍后打印。这种 CPU 和 I/O 操作的重叠形式称为**假脱机**（Simultaneous Peripheral Operation On-Line）。显然，假脱机使 CPU 和 I/O 设备以更高的速率工作，对系统性能有直接的有益影响。

与假脱机不同，缓冲将作业的 I/O 与其自身的计算重叠。假脱机相对于缓冲的优势在于，假脱机将一个作业的 I/O 与其他作业的计算重叠。

**分时操作系统。** 在在线系统中，一方面必须区分共享多用户系统和私有单用户系统，另一方面必须区分用户可编程系统和不可编程系统。用户可编程和不可编程的术语分别意味着操作系统的用户被允许和不允许在操作系统环境下编写用户程序。在第一类中，共享且可编程的系统称为分时或交互式系统。分时一词意味着处理器时间在所有用户之间共享，切换发生得非常频繁，以至于用户可以在程序运行时与每个程序交互。因此，分时系统也称为交互式系统。分时一词可以用于任何同时服务于多个用户的系统。即使批处理系统也可以分时。然而，现代交互式系统在一个用户和另一个用户之间跳转的速率可能比批处理系统高 1000 倍。

**Web 操作系统。** 该概念大约在 1999 年由加州大学伯克利分校开发。当面向服务的计算范式和基于 Web 的计算模型在近年来成为面向对象的计算范式和基于桌面的计算概念的替代方案时，它开始挑战桌面操作系统。主要思想是通过浏览器连接到 Web 服务器，所有计算和资源都在服务器上，因此操作系统在服务器上运行。与 Web 操作系统相关的关键技术包括：

- 基于 Web 的计算概念；
- 面向服务的架构和面向服务的计算；
- 所有领域的 Web 应用程序，包括商业、金融和社会
- Web 2.0：Web 作为计算平台，Web 3.0：语义 Web
- 云计算，包括软件即服务（SaaS）、基础设施即服务（IaaS）和平台即服务（PaaS）；
- 通过并行计算和并行数据管理进行大数据处理。

## B.2 Unix 和 C/C++ 编程环境简介

本节介绍 Unix 操作系统以及 Unix 和 Linux 操作系统下的 GNU C 和 C++ 编程环境。

### B.2.1 Unix 和 Linux 操作系统

Unix 是一种多任务分时操作系统。设计原则包括：

- 简单性：保持操作系统简单，仅支持最少数量的功能
- 通用性和正交性：单一方法应服务于多种目的，例如：
  - 相同的系统调用用于读取（或写入）文件和设备；
  - 相同的命名、别名和访问保护机制适用于数据文件、目录和设备；
  - 相同的机制用于捕获中断和处理器陷阱。
- 可移植性：UNIX 的可移植性至少意味着三点：
  - UNIX 本身从一种计算机型号到另一种计算机型号的可移植性；
  - C 程序从一种计算机型号到另一种计算机型号的可移植性，其中两台计算机运行相同版本的 UNIX；
  - C 程序从一个 UNIX 版本到另一个 UNIX 版本的可移植性。
- 文件系统：UNIX 有三种文件：普通文件、目录和特殊文件。文件组织为多棵树。普通文件是字节序列。特殊文件是某种类型的设备（例如，磁带和通信线）或 FIFO（先进先出队列），这是一种用于在进程之间传递数据的机制。目录是包含如何查找其他文件信息的文件。

层次结构：UNIX 可以被视为分层结构，如图 B.3 所示，其中用户界面和程序员界面将作为本章其余部分的操作系统示例进行研究。

| | 人类用户 | | | |
|---|---|---|---|---|
| 外壳 | 用户界面 | | | |
| 系统程序 | 编译器、解释器和系统库 | | | |
| | 程序员接口（内核的系统调用） | | | |
| 内核和管理器 | 信号 | 文件系统 | 页面置换 | CPU 调度器 |
| | 终端处理 | 交换 | 请求分页 | 调度程序 |
| | I/O 系统 | 块 I/O 系统 | 虚拟内存 | |
| | 终端驱动程序 | 设备驱动程序 | | |
| | 内核与硬件的接口 | | | |
| 硬件 | 终端控制器 | 设备控制器 | 内存控制器 | 处理器 |
| | 终端 | 磁盘、打印机等 | 缓存、内存 | |

图 B.3. Unix 操作系统层次结构。

Unix 是许多公司使用和支持的操作系统标准，包括 Solaris、Intel、HP 等，用作工作站、大型机和服务器操作系统。这些通常是更大的计算机系统。

Linux 是 Unix 的免费开源版本。它通常用于较小的系统，例如 PC 和嵌入式系统。许多不同的商业产品已在 Linux 上开发，包括：

- Android（Google，美国）。已用于移动应用程序。
- Redhat（Red Hat，美国）。已广泛用作通用操作系统。
- Ubuntu（Canonical Ltd，英国）。已广泛用作通用和嵌入式操作系统。
- Yocto（https://www.yoctoproject.org/）。用于许多嵌入式应用程序，例如物联网（IoT）和机器人。

### B.2.2 Unix 外壳和命令

在 Unix 中，内置系统程序以及用户编写的程序，通常由命令行解释器执行，它被称为**外壳**，因为它围绕着操作系统。外壳不像内核那样永久驻留在主内存中，而是作为用户进程执行。用户可以编写自己的外壳。有几种广泛使用的外壳，例如 Bourne 外壳、Korn 外壳和 C 外壳。

一个外壳命令行由一个**命令名**（任何可执行文件的名称）组成，后跟选项和由空格分隔的参数列表。在执行期间，外壳加载命令中指定的文件，并使命令参数对其可访问。然后创建一个子进程来执行命令，而父进程（外壳）等待子进程终止。子进程终止后，外壳将提示符键入终端，以指示用户可以键入下一条命令。例如，命令

```
rm temp will remove (delete) the file temp;
ps will list all processes which are running;
kill PID will terminate the running process with process identifier PID;
```





test -f temp 将返回 True，如果文件 temp 存在且不是目录；
test -w temp 将返回 True，如果文件 temp 可写。

UNIX shell 可用作编程语言。命令的执行类似于子程序调用。命令文件（称为 shell 脚本）可以像任何其他简单命令一样执行。当前 shell 命令语言包括 shell 变量以及常见的高级编程语言控制结构，例如 if-then-else、case、while、for 等。例如，可执行文件

myScript

```
if test -f temp
then test -r temp
else rm temp
fi
ps
kill 27491
```

可以像 myScript 是一个简单命令一样执行。

在本节中，我们将简要介绍运行 C 和 C++ 程序可能需要的基本 Unix 命令。我们首先解释几个可以立即用于入门的命令。然后，你可能需要的大部分命令都列在本节末尾的表 B.1 中。

#### 当前目录

要查找当前所在的目录，只需输入

```
pwd
```

pwd 代表“打印工作目录”。输出显示从根目录到当前工作目录的路径。

#### 创建新目录

要在当前目录中创建新目录，请输入命令

```
mkdir dirname
```

#### 删除目录

要删除当前目录中的非空目录，请输入命令

```
rmdir directoryname
```

请注意，要删除的目录必须为空。如果目录非空，可以进入目录，然后使用 rm */*、rm *、rmdir */*、rm * 等命令删除目录中包含的所有文件和子目录，然后再删除该目录。

#### 列出目录和文件

要列出当前目录中的所有子目录和文件，请输入

```
ls ; only list directory or file names
```

```
ls -l ; will list details on directory and file, e.g., access permission
```

#### 更改目录

要更改为当前目录中的不同目录，请输入

```
cd directoryName ; enter the directory
cd .. ; return to the parent directory
```

输入 cd、一个空格和两个句点（句号），以在目录结构中向上移动一级或返回父目录。

#### Unix 在线手册

要读取命令的说明，请输入

```
man commandName
```

例如，man cd。如果不知道确切命令，可以尝试 apropos keyword，将打印与关键字相关的可能命令列表。然后可以使用 man 显示上述命令的完整帮助说明。

下表 B.1 列出了你可能需要的大部分命令。可以使用在线手册检查每个命令可用的选项和每个命令的完整说明。命令按字母顺序排列。

| Unix command | Description |
| :--- | :--- |
| cat [options] file | 连接并打印到标准输出 |
| cd [directory] | 更改目录 |
| chgrp [options] group file | 更改文件的组 |
| chmod [options] file | 更改文件或目录访问权限模式 |
| chown [options] owner file | 更改文件的所有权 |
| cmp [options] file1 file2 | 比较两个文件并列出差异发生位置（文本或二进制文件） |
| compress [options] file | 压缩文件并将其保存为 file.z |
| cp [options] file1 file2 | 将 file1 复制到 file2 |
| date [options] | 报告当前日期和时间 |
| diff [options] file1 file2 | 比较两个文件并显示差异（仅文本文件） |
| df [options] [resource] | 报告空闲和已用磁盘块的摘要 |
| du [options] [directory or file] | 报告正在使用的磁盘空间大小 |
| echo [text string] | 将文本字符串回显到 stdout |
| ed or ex [options] file | Unix 行导向文本编辑器 |
| emacs [options] file | 全屏编辑器 |
| file [options] file | 报告文件类型 |
| find directory [options] [actions] | 查找匹配类型或模式的文件 |
| finger [options] username@hostname | 报告本地和远程机器上用户的信息 |
| ftp [options] hostname | 使用文件传输协议进行文件传输 |
| gcc [options] file g++ [options] file | gcc 用于编译 C 和 C++ 程序，g++ 用于编译 C 和 C++ 程序，但 C 文件将被视为 C++ 程序 |
| gplc [options] file | GNU Prolog 编译器 |
| grep [options] 'search string' argument | 在文件中搜索模式 |
| gzip [options] file gunzip [options] file | 压缩或解压缩文件。压缩文件以 .gz 结尾 |
| head [-number] file | 显示文件的前 10 行或给定数量的行 |
| hostname | 显示当前机器的名称 |
| javac [options] file | Java 编译器 |
| kill [[options] [pid#] [%job] | 具有进程 ID 编号 (pid#) 的进程 |
| ln [options] source_file target | 将 source_file 链接到 target |
| login logout, or exit | 登录/退出 |
| lpq [options] | 显示打印作业状态 |
| lpr [options] file | 打印到定义的打印机 |
| lprm [options] [options] | 从打印队列中删除打印作业 |
| ls [options] [directory or file] | 列出目录内容或文件权限 |
| man [options] command | 显示命令的手册 (man) 页 |
| mkdir [options] directory | 创建目录 |
| mv [options] file1 file2 | 将文件名从 file1 更改为 file2 |
| passwd [options] | 更改登录密码 |
| pico [options] file | 文本编辑器 |
| ps [options] | 显示活动进程状态 |
| pwd | 打印工作（当前）目录 |
| rcp [options] hostname | 将文件从此机器远程复制到另一台机器 |
| rlogin [options] hostname | 远程登录到另一台机器 |
| rm [options] file | 删除文件 |
| rmdir [options] directory | 删除空目录 |
| sort [options] file | 根据所选选项对文件行进行排序 |
| tail [options] file | 显示文件的最后几行（或部分） |
| telnet [host [port]] | 使用 telnet 协议与另一台主机通信 |
| tr [options] string1 string2 | 将 string1 中的字符从 stdin 转换为 string2 在 stdout 中 |
| uncompress file.Z | 解压缩 file.Z 并将其保存为文件 |
| uniq [options] file | 删除文件中的重复行 |
| uudecode [file] | 解码 uuencoded 文件，重新创建原始文件 |
| uuencode [file] new_name | 将二进制文件编码为 7 位 ASCII，在通过电子邮件发送时很有用，在目标处解码为 new_name |
| vi [options] file | 可视的、面向屏幕的文本编辑器 |
| wc [options] [file(s)] | 显示文件的单词（或字符或行）计数 |
| who or w | 报告谁已登录以及正在运行哪些进程 |

#### 表 B.1. Unix 命令表。

### B.2.3 Unix 系统调用

操作系统中的系统调用为用户提供公共库函数，以访问操作系统管理的资源，包括访问文件系统、控制进程和实现进程间通信。系统调用在内核模式下运行。所有 Unix 系统调用都作为 C 库包含在内，可以像调用 C 库函数一样调用。表 B.2 列出了常见的 Unix 系统调用。

| 类别 | 功能描述 | 系统调用 |
| --- | --- | --- |
| 文件管理 | 创建文件和文件缓冲区 | create(); open(); close() |
| | 文件流读写 | read(); write(); |
| | 文件随机访问 | lseek(); |
| | 文件链接和取消链接 | link(); unlink |
| | 文件状态 | stat(); fstat() |
| | 安全和访问控制 | access(); chmod(); chown; umask; |
| | 设备控制 | ioctl(); |
| 进程管理 | 进程创建和终止 | exec(); fork(); kill(); exit(); |
| | 进程所有权和分组 | getuid(); geteuid(); getegid(); |
| | 进程 ID 访问 | getid(); getppid(); |
| | 更改进程工作目录 | chdir(); |
| 进程间通信 | 管道 | pipe(); |
| | 消息传递 | msgget(); msgsnd(); |
| | 进程同步 | Wait(); signal(); alarm(); |
| | 信号量 | semget(); semop(); |
| | 共享内存通信 | shmget(); shmat(); shmdt() |

#### 表 B.2. Unix 系统调用。

我们在 C 和 C++ 中使用的所有输入和输出函数以及文件操作都在调用操作系统调用来完成工作，因为只有系统调用才能访问系统中的文件系统、设备和进程，如第 2 章和第 3 章所述。

像所有现代操作系统一样，Unix 支持多任务编程。我们将使用系统调用来说明 Unix 中并行计算的实现。我们开始使用进程创建系统调用：



int fork();

当在一个进程中执行 fork() 时，它会创建一个新的（子）进程，该进程基本上是其父进程的副本。将复制相同的程序代码，包括 fork() 语句、状态、用户数据和系统数据段。唯一的区别是，两个进程（父进程和子进程）将从系统调用 fork() 接收不同的返回值。

子进程接收返回值 0，而父进程接收子进程的进程 ID。如果父进程接收到 "-1" 值，则在创建子进程时发生了错误。fork() 没有参数，调用者不可能做错什么。错误的唯一原因是资源耗尽（例如，内存不足）。在异常处理中，父进程可能希望等待一段时间（使用 sleep 调用），然后稍后再试。

另一个通常与 fork() 配合使用的 Unix 系统是 exec(parameters)。通常，子进程在 fork() 返回后执行 exec(parameters) 系统调用，而父进程则等待子进程终止或去做其他事情。图 B.4 显示了 fork() 和 exec(parameters) 的典型用法。

exec(parameters) 系统调用根据参数中给定的程序和数据文件重新初始化子进程。新进程的创建和重新初始化步骤在图 B.4 图表的下半部分中标记。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_431_0.png)

图 B.4. 系统调用 fork() 和 exec() 的典型应用

用于方便不同参数格式的系统调用有不同版本。以下是两个系统调用版本的 C 规范：

```
// Version 1: list all parameters
int execl(path, arg0, arg1, ..., argn, null)
char *path; // path (location) of program file
char *arg0; // first argument (program file)
char *arg1; // second argument
...
char *argn; // last argument
char *null; // null indicates end of arguments
// Version 2: Use a file name and an array as the parameters
int execvp(file, argv)
char *file; // program file name
char *argv[]; // pointer to the array of arguments
```

以下 C 程序展示了命令行解释器（CLI）的简化设计，它等待输入命令，并将与命令关联的程序作为其自身的子进程启动：

```
#include <fcntl.h> // Command Line Interpreter
static void main ( int argc, char *argv[] ) {
    while (TRUE) { // read, execute a command and wait for termination
        read_command(argv);
        // read command name in argv[0] and data in argv[1] ... argv[argc-1]
        switch(fork()) {
        case -1:
            printf("Cannot create new process \n");
            break;
        case 0:
            execvp (argv[0], argv);
            // The execvp function should never return. If it returns
            printf("Cannot execute \n"); // an error must have occurred
            break;
        default: // CLI process itself will come to this case
            if (wait(NULL) == -1)
                printf("Cannot execute wait system call \n");
            // Parent process receives the PID of child process
            // and then waits for the termination of child
        }
    }
}
```

### B.2.4 在 Unix 操作系统下入门 GNU GCC

GNU GCC 是 Unix 操作系统下的 C/C++ 开发环境。我们假设您知道如何编写 C/C++ 程序，并已阅读上一节关于 Unix 命令的内容。

首先，您需要编写 C/C++ 程序。您可以在台式计算机上编写程序，并使用 SSH 或 PuTTy 软件将程序传输到 Unix 操作系统。您也可以使用 Unix 上可用的不同文本编辑器（例如 pico、nano、vi 和 vim）在 Unix 中编写程序。

第 B.1 节简要介绍了 Unix 和基本 Unix 命令。如果您使用 SSH Secure Shell，可以通过选择菜单项“Window”，然后选择“New Terminal”来启动控制台窗口。要输入和编辑程序，可以使用任何 Unix 文本编辑器（例如 pico 或 vi）。例如，您输入：

- pico hello.c

将打开一个新的文本窗口，您可以开始输入程序。

```
// My first program, file name hello.c
```

```
#include <stdio.h> // the library functions standard I/O will be used
int main() {
    printf("hello, world\n");
    return 0;
}
```

输入程序后，输入 ctrl-X 退出 pico 编辑器。然后可以使用 GCC 编译器编译程序。

您可以执行命令

```
gcc -Wall hello.c -o output
```

该命令将获取您的 "hello.c" 文件并输出名为 "output" 的可执行文件。添加 -Wall 标志是个好主意，它启用编译器的警告消息，以便学习生成更好的代码。-o 标志也是可选的，因此如果您选择不指定输出文件名，它将默认将文件命名为 a.out。我们在下面的示例中运行 gcc -Wall hello.c -o output，可以看到编译器提供了几条警告消息，但没有错误，因此代码已成功编译。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_433_0.png)

现在，要运行可执行文件“output”，只需键入以下命令：

```
./output
```

它将执行程序并打印输出。

如果您的程序有语法错误，例如缺少分号，您将收到错误消息，如下所示：

![](img/2d62ff58ee858b9744f03ead2bbceaf2_434_0.png)

注意，您也可以使用 C++ 编译器 g++ 编译 C 程序，例如：

```
g++ hello.c -o output
```

如果未发现编译错误，该命令将创建目标代码（机器代码）并将代码存储在文件 output 中。要运行程序，您键入

```
./output
```

程序将被执行，输出将打印在屏幕上。

编译器 g++ 可以编译 C 和 C++ 程序。C 程序的名称必须带有扩展名 .c，而 C++ 程序的名称必须带有扩展名 .cpp。

注意，gcc 也可以用于编译 C 和 C++ 程序。区别在于 g++ 也会将 C 程序视为 C++ 程序，而 gcc 不会将 C 程序视为 C++ 程序。

### B.2.5 在 GNU GCC 中调试 C/C++ 程序

现在，我们将介绍如何在 GNU GCC 中进行基本调试。

- 1. 要调试程序，我们首先使用 -g 标志启用调试信息来编译代码。换句话说，gcc -g hello.c -o debugthis。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_434_1.png)

- 2. 现在，可以使用 gdb debugthis 运行调试器。

```
-bash-3.2$ ls
hello.c  output
-bash-3.2$ gcc -g hello.c -o debugthis
-bash-3.2$ ls
debugthis  hello.c  output
-bash-3.2$ gdb debugthis
GNU gdb (GDB) 7.6.1
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-unknown-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Reading symbols from /afs/asu.edu/users/k/1/k1/klaiao/CSE240/debugthis...done.
(gdb)
```

- 3. 注意，我们可以同时打开多个 SSH/PuTTy 终端，因此最好在一个终端中打开代码，在另一个终端中打开调试过程。一旦进入 `gdb`，就可以向程序添加断点，断点规定程序应在何处停止执行。可以为行号和函数调用添加断点。下面，我们分别使用命令 `break 10` 和 `break foo` 为第 10 行和函数调用 `foo()` 添加断点。

```
-bash-3.2$ gdb debugthis
GNU gdb (GDB) 7.6.1
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-unknown-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Reading symbols from /afs/asu.edu/users/k/1/k1/klaiao/CSE240/debugthis...done.
(gdb) Break 10 at 0x400538: file hello.c, line 10.
(gdb) break foo
Breakpoint 2 at 0x400524: file hello.c, line 5.
Breakpoint 1 out
```

- 4. 设置断点后，可以使用命令 `run` 运行程序，程序在命中断点时应停止。此时，可以开始逐行执行程序。一种方法是“逐语句进入”，它将逐行执行程序，包括所有函数调用。可以使用 `s` 命令逐语句进入，如下所示，我们逐语句进入 `foo()` 函数。





```
Breakpoint 1 at 0x400538: file hello.c, line 10.
(gdb) break foo
Breakpoint 2 at 0x400524: file hello.c, line 5.
(gdb) run
Starting program: /afs/asu.edu/users/x/l/kxiao8/CSE240/debugthis
warning: no loadable sections found in added symbol-file system-supplied DSO at
0x7aaaaaaab000
Breakpoint 1, main () at hello.c:10
warning: Source file is more recent than executable.
10
10
    printf("Hello CSE240!\n");
(gdb) s
Hello CSE240!
11
11
    foo();
(gdb) b a
Breakpoint 2, foo () at hello.c:5
5
5
    printf("foo\n");
(gdb)
```

- 5. 另一种选择是使用 "step-over" 或 n，在逐行执行时跳过函数调用。

- 6. 执行一行后，我们也可以使用 print i 打印变量值，例如。

```
Breakpoint 1 at 0x400538: file hello.c, line 10.
(gdb) run
Starting program: /afs/asu.edu/users/x/l/kxiao8/CSE240/debugthis
warning: no loadable sections found in added symbol-file system-supplied DSO at
0x7aaaaaaab000
Breakpoint 1, main () at hello.c:10
10
10
    printf("Hello CSE240!\n");
(gdb) n
Hello CSE240!
11
11
    foo();
(gdb) n
12
12
    int i = 2;
(gdb) n
13
13
    }
(gdb) print i
$1 = 2
```

- 7. 最后，要退出调试器，可以使用 quit，如果程序仍在运行，则输入 y。

内存泄漏检测工具也包含在 GNU GCC 中。例如，Valgrind 是一个 GNU GCC/C++ 内存泄漏检测工具。其详细信息可在以下网址找到：

http://www.valgrind.org/docs/

该工具已安装在 ASU 通用服务器的 GNU GCC/G++ 中。以下命令可用于包含内存泄漏检测工具：

```
g++ -o myProg -g myProg.cc // Compile
// The use of -g allows exact line numbers in error messages
valgrind --leak-check=full --tool=memcheck ./myProg
```

### B.2.6 常用 GCC 编译器选项

GCC 有许多可用选项。为方便起见，我们在表 B.3 中列出了一些常用选项。可以在一个命令中应用多个选项。

| 命令 | 编译选项描述 |
|---|---|
| gcc hello.c | 无选项。它生成默认可执行代码：a.out |
| gcc hello.c -o hello | -o 生成可执行代码：hello |
| gcc -Wall hello.c -o hello | -Wall 生成警告 |
| gcc -E hello.c > hello.i | -E 生成预处理器（宏）输出并将其重定向到 hello.i |
| gcc -S hello.c > hello.s | -S 生成汇编代码输出并将其重定向到 hello.s |
| gcc -c hello.c | -c 生成不链接的目标文件并保存为 hello.o |
| gcc -Wall -v hello.c -o hello | -v 打印编译步骤 |

表 B.3. 常用 GCC 编译选项。

### B.2.7 C/C++ 运算符

表 B.4 列出了 C 和 C++ 运算符、它们的优先级、描述和结合性。表格还在描述部分指明了无法重载的运算符。

[参考：https://en.wikipedia.org/wiki/Operators_in_C_and_C%2B%2B]

| 优先级 | 运算符 | 描述 | 结合性 |
|---|---|---|---|
| 1（最高） | :: | 作用域解析（仅限 C++）。不可重载。 | 无 |
| 2 | ++ | 后置递增 | 从左到右 |
| | -- | 后置递减 | |
| | () | 函数调用 | |
| | [] | 数组下标 | |
| | . | 通过值语义进行元素选择。不可重载。 | |
| | -> | 通过指针进行元素选择 | |
| | typeid() | 运行时类型信息（仅限 C++） | |
| | const_cast | 类型转换（仅限 C++）。不可重载。 | |
| | dynamic_cast | 类型转换（仅限 C++）。不可重载。 | |
| | reinterpret_cast | 类型转换（仅限 C++）。不可重载。 | |
| | static_cast | 类型转换（仅限 C++）。不可重载。 | |
| 3 | ++ | 前置递增 | 从右到左 |
| | -- | 前置递减 | |
| | + | 一元加（正号） | |
| | - | 一元减（负号） | |
| | ! | 逻辑非 | |
| | ~ | 按位非（补码） | |
| | (type) | 类型转换。 | |
| | * | 间接（解引用） | |
| | & | 取地址 | |
| | sizeof | 对象大小。不可重载 | |
| | new, new[] | 动态内存分配（仅限 C++） | |
| | delete, delete[] | 动态内存释放（仅限 C++） | |
| 4 | .* | 通过指向成员的指针名称选择对象的成员。不可重载。 | 从左到右 |
| | ->* | 指向成员的指针（仅限 C++）。 | |
| 5 | * | 乘法 | 从左到右 |
| | / | 除法 | |
| | % | 返回余数的模运算 | |
| 6 | + | 加法 | 从左到右 |
| | - | 减法 | |
| 7 | << | 按位左移 | 从左到右 |
| | >> | 按位右移 | |
| 8 | < | 小于 | 从左到右 |
| | <= | 小于或等于 | |
| | > | 大于 | |
| | >= | 大于或等于 | |
| 9 | == | 等于 | 从左到右 |
| | != | 不等于 | |
| 10 | & | 按位与 | 从左到右 |
| 11 | ^ | 按位异或（异或） | 从左到右 |
| 12 | `|` | 按位或（包含或） | 从左到右 |
| 13 | && | 逻辑与 | 从左到右 |
| 14 | `||` | 逻辑或 | 从左到右 |
| 15 | ?: | 三元条件运算。不可重载。 | 从右到左 |
| 16 | = | 直接赋值 | 从右到左 |
| | += | 按和赋值 | |
| | -= | 按差/减法赋值 | |
| | *= | 按积赋值 | |
| | /= | 按商赋值 | |
| | %= | 按余数赋值 | |
| | <<= | 按按位左移赋值 | |
| | >>= | 按按位右移赋值 | |
| | &= | 按按位与赋值 | |
| | ^= | 按按位异或赋值 | |
| | |= | 按按位或赋值 | |
| 17 | throw | 异常抛出运算符（仅限 C++） | 从右到左 |
| 18（最低） | , | 逗号 | 从左到右 |

表 B.4. C/C++ 运算符、其特性和重载能力。

### B.2.8 下载编程开发环境和教程

您可以从 GNU 主页下载 GNU GCC 的桌面版本：

http://www.gnu.org/

GNU GCC 页面：

http://www.gnu.org/software/gcc/gcc.html

本节相关的教程和参考资料可在以下网址找到：

- 1. Nano（Linux 命令行文本编辑器）初学者指南
  http://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/
- 2. 交互式 Vim 教程
  http://www.openvim.com/
- 3. Vim 教程
  https://linuxconfig.org/vim-tutorial
- 4. 终极 Vim 配置：vimrc
  https://github.com/amix/vimrc
- 5. 编译 C 和 C++ 程序
  http://pages.cs.wisc.edu/~beechung/ref/gcc-intro.html
- 6. gcc 和 gdb 教程
  http://cseweb.ucsd.edu/classes/fa09/cse141/tutorial_gcc_gdb.html
- 7. GDB 教程 – 带示例的演练
  https://www.cs.umd.edu/~srhuang/teaching/cmsc212/gdb-tutorial-handout.pdf
- 8. GDB 简介教程（视频）
  https://www.youtube.com/watch?v=sCIY-xRUyI

## B.3 开始使用 Visual Studio 编程环境

在本小节中，我们介绍支持开发 C/C++、C# 和 SOA 程序的 Visual Studio 环境。

您可以从 Microsoft DreamSpark (https://www.dreamspark.com) 下载免费的 Visual Studio Professional 副本。您必须是注册学生才能从此网站下载。您可以使用 Visual Studio 进行 C、C++ 和 C# 程序开发。

### B.3.1 在 Visual Studio 中创建 C/C++ 项目

Visual Studio 支持 C、C++ 和 C#。Visual Studio 中的 C# 和 SOA 编程在第 6 章中讨论。要启动 C 或 C++ 项目，可以按照以下步骤正确设置系统。

- 启动 Visual Studio。
- 选择 Visual Studio 菜单“文件”–“新建”–“项目...”：将弹出“新建项目”对话框。
- 在左侧窗口中选择“Visual C++ 项目”，然后在右侧窗口中选择“Win32 项目”。在两个窗口下方的文本框中输入项目名称。假设您的项目名称为“MyCprogram”。单击“确定”。
- 在“项目类型”下，选择“Win32”。
- 在“模板”下，选择“控制台应用程序”。
- 单击“下一步”。
- 将弹出一个新窗口。单击“应用程序类型”并选择“空项目”，如图 B.5 所示。
- 单击“完成”。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_440_0.png)

**图 B.5.** 创建新的 C/C++ 项目。

现在您已创建一个可用于运行 C/C++ 程序的空项目。将 C/C++ 程序添加到项目中有两种可能性：（1）您想在 Visual Studio 中输入程序。（2）您已将程序保存在 .c 文件或 .cpp 文件中。

#### 选项 1：在 Visual Studio 中输入您的程序

步骤 1。在解决方案资源管理器中，右键单击文件夹“源文件”，选择“添加” → “新建项...”，如图 B.6 所示：



![](img/2d62ff58ee858b9744f03ead2bbceaf2_441_0.png)

图 B.6. 将源文件添加到项目中。

步骤 2. 如图 B.7 所示，选择 C++ 文件模板。输入程序名称时，如果要编写 C 程序，请确保输入扩展名 .c。默认情况下，它会创建 C++ 程序。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_441_1.png)

图 B.7. 通过将扩展名更改为 .c 来添加 C 文件。

步骤 3. 单击“Add”。将创建一个空的 C 程序文件。您可以在文件中开始编写程序，如图 B.8 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_442_0.png)

图 B.8. 在新文件中键入 C 程序。

#### 选项 2：打开现有的 C/CPP 程序

假设您已创建名为 MyFirstCProgram.c 或 MyFirstCPPProgram1.cpp 的程序，现在可以按照以下步骤将程序添加到项目中：

步骤 1. 在“解决方案资源管理器”中，右键单击文件夹 "Source Files"，选择“添加” → “现有项目...”，而不是“添加” → “新建项目”。

步骤 2: 浏览到保存 .c 或 .cpp 文件的位置并打开该文件。

使用 Visual Studio，您可以轻松在 C++ 和 C# 中实现 GUI（图形用户界面）：创建新的 C++（或 C#）项目时，您可以选择“Windows 窗体应用程序”作为项目类型，而不是选择空项目。然后，GUI 工具和库将包含在您的项目堆栈中。您可以使用提供的工具和库函数，例如按钮（用于鼠标单击输入）、文本框（用于文本输入）和标签（用于输出），来实现不同类型的 GUI。有关更多详细信息，请参见第 6 章。

### B.3.2 在 Visual Studio 中调试 C/C++ 程序

Visual Studio 具有最强大的调试能力。如图 B.9 所示，您可以单击程序面板左侧边缘来添加断点。您可以选择“调试” → “开始调试”来运行程序。程序将在第一个断点处停止。您可以单击“继续”转到下一个断点。您也可以单击单步执行来移动到下一条语句。共有三种单步执行方法：

- **步入**：如果当前语句是函数调用，执行将进入该函数；
- **步过**：无论当前语句是简单语句还是函数调用，执行都将移动到下一条语句；
- **步出**：如果您进入了一个函数，并希望执行退出该函数并返回到函数调用后的下一条语句。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_443_0.png)

图 B.9. 调试 C 程序。

## B.4 支持 Scheme 编程的编程环境

在本节中，我们首先介绍如何开始编写简单的 Scheme 程序，然后解释如何使用 DrRacket 编程环境运行 Scheme 程序。

### B.4.1 DrRacket 入门

简单的 Scheme 程序非常简单。前缀表示法中的大多数数学表达式都是简单的 Scheme 程序。例如，

```
(+ 1 2)
```

是一个可执行的简单 Scheme 程序。要打印“hello world”，我们只需编写：

```
(print "hello world")
```

在本节的其余部分，我们将介绍 DrRacket，这是一个用于教育目的的免费 Scheme 编程环境。DrRacket 可从 http://racket-lang.org/download/ 下载。

下载并安装 DrRacket 后，您可以按照以下步骤设置并使用编程环境运行 Scheme 程序。我们指的是 DrRacket 版本 R5RS：

- 1. 启动 DrRacket 程序。如图 B.10 所示，将打开一个包含两个部分的窗口。在上半部分窗口中，您可以输入程序，在下半部分中，将显示求值结果和可能的错误消息。

- 2. 要获得完整功能，您需要选择正确的语言。在本文中，我们使用了 R5RS（专业版）。您也可以使用“高级学生”版本。但是，学生版不支持某些功能，例如对子数据结构及其操作的支持。

默认情况下，系统设置为“初学者学生”版本，该版本仅适用于基本函数。

- 3. 在上半窗口中输入您的程序。例如，

```
(print "hello world")
(newline)      ; start a newline for next print
(print (+ (* 3 8) 10))
(- 20 5)
```

- 4 单击“检查语法”以检查可能的语法错误。单击“运行”以执行程序。仅在选择“初学者学生”版本时，单步执行选项才可用。单击“停止”以中止执行。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_444_0.png)

图 B.10. DrRacket 编程环境和语言选择。

### B.4.2 下载 DrRacket 编程环境

DrRacket 主页：

```
http://racket-lang.org/
```

DrRacket 下载页面：

```
http://racket-lang.org/download/
```

## B.5 支持 Prolog 编程的编程环境

在本节中，我们将解释如何在 Unix 操作系统下使用 GNU Prolog 环境来编辑、编译和执行 Prolog 程序。附录 B.1 中简要介绍了 Unix 和基本 Unix 命令。

### B.5.1 GNU Prolog 环境入门

在已登录安装了 GNU Prolog 的 Unix 服务器后，您可以使用以下命令创建新目录：

```
mkdir Prologfiles
```

然后，您可以将所有 Prolog 文件和程序放在此目录中。您可以在此目录中创建子目录。

使用“更改目录”命令进入该目录：

```
cd Prologfiles
```

要编写 GNU Prolog 程序，您可以使用 Unix 编辑器（例如 pico 或 vi，pico 更方便），或者上传（例如，使用 FTP 客户端软件）预先编辑好的文件到 Prologfiles 目录中。Prolog 程序的名称应带有扩展名 .pl。

要编译 Prolog 程序（例如 myprologprog.pl），请在操作系统提示符 host> 处键入命令

```
host> gplc myprologprog.pl
```

其中 gplc 是 GNU Prolog 编译器。

编译器将生成机器码程序（有时称为可执行文件），并以 myprologprog 为名存储。

然后，您可以在操作系统提示符 host> 处键入 gprolog 来启动 GNU Prolog：

```
host> gprolog
```

在编写自己的程序之前，您可以在 GNU Prolog 环境中执行 Prolog 内置函数

```
| ?- write(hello). % hello is a constant
| ?- write(Hello). % Hello is a variable. Its address will be displayed'
| ?- write('hello world'). % a string is printed
| ?- read(Y), write('The variable entered is '), write(Y), nl.
% nl prints a newline. Type a period and an enter at the end of the input
| ?- X is 2+2.
| ?- Y is 5*8.
| ?- Y is 2*+10.
| ?- 2*2 =:= 2+2. % returns yes.
| ?- =:=(2*2, 2+2). % returns yes.
```

```
| ?- ==('Apple', 'Orange'). % returns no.
| ?- 'Apple' == 'Apple'. % returns yes.
| ?- length([a, b, x, y, 2, 45, z], L).
| ?- append([a, b, c, d], [4, 6, 8], LL).
| ?- append(X, Y, [a,b,c]). Then, type ";" to obtain all possible answers.
| ?- X is [1 | [2 | [3 | []]]], write(X). Explain the output.
```

如果您已编写自己的 Prolog 程序，可以执行由 gplc 编译器创建的可执行文件。例如，您可以键入

```
|?- [myprologprog].
```

来执行您的程序，其中 |?- 是 GNU Prolog 提示符。然后，您可以输入一个目标（问题）来搜索 myprologprog 的数据库。

要退出 GNU Prolog 系统，请在 Prolog 提示符处键入结束文件字符 ^d，即，

```
|?- ^d
```

您可以分别通过执行目标来打开和关闭调试工具（跟踪）：

```
|?- trace. // turn on trace tool
|?- notrace. // turn off trace tool
```

在处理大型源代码时，跟踪执行的每个步骤并不十分实用。您可以在感兴趣的谓词上定义一组监视点，当调试器到达这些谓词之一时，您将收到提示。可以使用 spy/1 添加监视点。

您可以使用 spy(PredSpec) 设置一组监视点，它会在 PredSpec 给出的所有谓词上设置监视点，其中 PredSpec 定义一个或多个谓词。

有关更多 Prolog 命令，请查看 GNU 在线手册：

http://www.gprolog.org/manual/gprolog.html

### B.5.2 Prolog 编程入门

要在 Unix 中编写 GNU Prolog 程序，您可以使用 Unix 编辑器（例如 pico 或 vi，pico 更方便），或者上传（使用 SSH）预先编辑好的文件到 Unix 环境中。GNU Prolog 程序的名称应带有扩展名 .pl。首先，您可以使用 pico 编辑器（或其他编辑器）输入以下程序，并将文件另存为 weather.pl;

/* Database for weather. It consists of facts rules. In this example, the rule will cause a number of goals to be called */
% Facts
weather(phoenix, spring, hot).
weather(phoenix, summer, hot).
weather(phoenix, fall, hot).
weather(phoenix, winter, warm).
weather(wellington, spring, warm).





weather(wellington, summer, warm).
weather(wellington, fall, hot).
weather(wellington, winter, cold).
weather(toronto, spring, cold).
weather(toronto, summer, hot).
weather(toronto, fall, cold).
weather(toronto, winter, cold).

#### 规则

```
warmer(C1, C2) :- weather(C1, spring, hot), weather(C2, spring, warm).
warmer(C1, C2) :- weather(C1, spring, hot), weather(C2, spring, cold).
```

/* 以下规则是一个复合问题。它会触发多个目标（问题）的调用。可以将其视为“主”程序。请注意，由于问题之间通过“与”关系连接，如果任何一个问题的回答是“否”，则会停止。你可以使用“或”关系来连接问题。复合问题将在“是”回答时停止 */

```
weatherquestions :-
    warmer(phoenix, X),
    write('Phoenix is warmer than '), write(X), nl,
    weather(City1, fall , hot),
    write('City1 = '), write(City1), nl,
    weather(City2, _ , hot),
    write('City2 = '), write(City2), nl,
    weather(_, Season , warm),
    write('Season = '), write(Season), nl,
    weather(C1, summer , hot),
    weather(C1, fall , hot),
    write('C1 = '), write(C1), nl,
    weather(C2, spring, warm),
    weather(C2, fall , warm),
    write('C2 = '), write(C2), nl, nl.
```

要编译 Prolog 程序（例如 myprologprog.pl），请在操作系统提示符下键入 gplc weather.pl

```
host> gplc weather.pl
```

编译器将生成名为 weather 的机器码程序。要启动 GNU Prolog，请在操作系统提示符下键入 "gprolog"

```
host> gprolog
```

进入 gprolog 模式后，可以尝试一些简单的程序语句：

要执行已编译的程序（Prolog 程序的机器码），例如 weather，请键入

```
| ?- [weather].
```

其中，|?- 是 GNU Prolog 提示符，你无需输入它。请勿忘记末尾的点。现在，你可以就 weather 程序提出以下问题：

```
| ?- warmer(phoenix, X).
| ?- weather(City, fall , hot).
| ?- weather(City, _ , hot).
% To see more answers, enter ";" after each answer.
| ?- weather(_, Season , warm).
| ?- weatherquestions. % this will call all questions in the rule.
```

要退出 GNU Prolog，请在主 Prolog 提示符处输入结束文件字符 ^d (Ctrl-d)。

你可以在 http://www.gprolog.org/manual/gprolog.html 找到一套完整的 GNU Prolog 命令。

### B.5.3 下载 Prolog 编程开发工具

GNU Prolog 在 Unix 操作系统中运行。要连接到 Unix 服务器，可以使用 telnet 客户端软件，或者如果服务器需要安全连接，可以使用像 SSH 这样的安全 telnet 客户端软件。

你可以从例如 www.openssh.com 下载个人版 SSH 程序。

完整的 GNU Prolog 手册可在以下网址查阅：

```
http://www.gprolog.org/manual/gprolog.html
```

可从 GNU Prolog 下载页面下载作为独立开发环境运行的 Windows 和 Mac 版本（Unix、Linux 和 MS Windows 版本）：

```
http://www.gprolog.org/#download
```

你也可以使用 SWI-Prolog 和 Quintus Prolog 执行 Prolog 程序，它们分别可在以下网站下载：

```
SWI-Prolog: http://www.swi-prolog.org/
```

```
Quintus Prolog: http://www.sics.se/isl/quintuswww/site/
```

# 附录 C

## ASCII 字符表

ASCII 代表美国信息交换标准代码。本附录列出了十进制、十六进制、二进制及其对应的字符值。

| Decimal | Hex | Binary | Char | Comment |
|---|---|---|---|---|
| 000 | 00 | 0000 0000 | NUL | 空字符 |
| 001 | 01 | 0000 0001 | SOH | 报头开始 |
| 002 | 02 | 0000 0010 | STX | 文本开始 |
| 003 | 03 | 0000 0011 | ETX | 文本结束 |
| 004 | 04 | 0000 0100 | EOT | 传输结束 |
| 005 | 05 | 0000 0101 | ENQ | 查询 |
| 006 | 06 | 0000 0110 | ACK | 确认 |
| 007 | 07 | 0000 0111 | BEL | 响铃 |
| 008 | 08 | 0000 1000 | BS | 退格 |
| 009 | 09 | 0000 1001 | HT | 水平制表 |
| 010 | 0A | 0000 1010 | LF | 换行 |
| 011 | 0B | 0000 1011 | VT | 垂直制表 |
| 012 | 0C | 0000 1100 | FF | 换页 |
| 013 | 0D | 0000 1101 | CR | 回车 |
| 014 | 0E | 0000 1110 | SO | 移出 |
| 015 | 0F | 0000 1111 | SI | 移入 |
| 016 | 10 | 0001 0000 | DLE | 数据链路转义 |
| 017 | 11 | 0001 0001 | DC1 | 设备控制 1 |
| 018 | 12 | 0001 0010 | DC2 | 设备控制 2 |
| 019 | 13 | 0001 0011 | DC3 | 设备控制 3 |
| 020 | 14 | 0001 0100 | DC4 | 设备控制 4 |
| 021 | 15 | 0001 0101 | NAK | 负确认 |
| 022 | 16 | 0001 0110 | SYN | 同步空闲 |
| 023 | 17 | 0001 0111 | ETB | 传输块结束 |
| 024 | 18 | 0001 1000 | CAN | 取消 |
| 025 | 19 | 0001 1001 | EM | 介质结束 |
| 026 | 1A | 0001 1010 | SUB | 替换 |
| 027 | 1B | 0001 1011 | ESC | 转义 |
| 028 | 1C | 0001 1100 | FS | 文件分隔符 |
| 029 | 1D | 0001 1101 | GS | 组分隔符 |
| 030 | 1E | 0001 1110 | RS | 记录分隔符 |
| 031 | 1F | 0001 1111 | US | 单元分隔符 |
| 032 | 20 | 0010 0000 | SP | 空格 |
| 033 | 21 | 0010 0001 | ! | 感叹号 |
| 034 | 22 | 0010 0010 | " | 双引号 |
| 035 | 23 | 0010 0011 | # | 井号 |
| 036 | 24 | 0010 0100 | $ | 美元符号 |
| 037 | 25 | 0010 0101 | % | 百分号 |
| 038 | 26 | 0010 0110 | & | 和符号 |
| 039 | 27 | 0010 0111 | ' | 单引号 |
| 040 | 28 | 0010 1000 | ( | 左括号 |
| 041 | 29 | 0010 1001 | ) | 右括号 |
| 042 | 2A | 0010 1010 | * | 星号 |
| 043 | 2B | 0010 1011 | + | 加号 |
| 044 | 2C | 0010 1100 | , | 逗号 |
| 045 | 2D | 0010 1101 | - | 连字符 |
| 046 | 2E | 0010 1110 | . | 句点 |
| 047 | 2F | 0010 1111 | / | 斜杠 |
| 048 | 30 | 0011 0000 | 0 | |
| 049 | 31 | 0011 0001 | 1 | |
| 050 | 32 | 0011 0010 | 2 | |
| 051 | 33 | 0011 0011 | 3 | |
| 052 | 34 | 0011 0100 | 4 | |
| 053 | 35 | 0011 0101 | 5 | |
| 054 | 36 | 0011 0110 | 6 | |
| 055 | 37 | 0011 0111 | 7 | |
| 056 | 38 | 0011 1000 | 8 | |
| 057 | 39 | 0011 1001 | 9 | |
| 058 | 3A | 0011 1010 | : | 冒号 |
| 059 | 3B | 0011 1011 | ; | 分号 |
| 060 | 3C | 0011 1100 | < | 小于号 |
| 061 | 3D | 0011 1101 | = | 等号 |
| 062 | 3E | 0011 1110 | > | 大于号 |
| 063 | 3F | 0011 1111 | ? | 问号 |
| 064 | 40 | 0100 0000 | @ | At 符号 |
| 065 | 41 | 0100 0001 | A | |
| 066 | 42 | 0100 0010 | B | |
| 067 | 43 | 0100 0011 | C | |
| 068 | 44 | 0100 0100 | D | |
| 069 | 45 | 0100 0101 | E | |
| 070 | 46 | 0100 0110 | F | |
| 071 | 47 | 0100 0111 | G | |
| 072 | 48 | 0100 1000 | H | |
| 073 | 49 | 0100 1001 | I | |
| 074 | 4A | 0100 1010 | J | |
| 075 | 4B | 0100 1011 | K | |
| 076 | 4C | 0100 1100 | L | |
| 077 | 4D | 0100 1101 | M | |
| 078 | 4E | 0100 1110 | N | |
| 079 | 4F | 0100 1111 | O | |
| 080 | 50 | 0101 0000 | P | |
| 081 | 51 | 0101 0001 | Q | |
| 082 | 52 | 0101 0010 | R | |
| 083 | 53 | 0101 0011 | S | |
| 084 | 54 | 0101 0100 | T | |
| 085 | 55 | 0101 0101 | U | |
| 086 | 56 | 0101 0110 | V | |
| 087 | 57 | 0101 0111 | W | |
| 088 | 58 | 0101 1000 | X | |
| 089 | 59 | 0101 1001 | Y | |
| 090 | 5A | 0101 1010 | Z | |
| 091 | 5B | 0101 1011 | [ | 左方括号 |
| 092 | 5C | 0101 1100 | \\ | 反斜杠 |
| 093 | 5D | 0101 1101 | ] | 右方括号 |
| 094 | 5E | 0101 1110 | ^ | 插入符号 |
| 095 | 5F | 0101 1111 | _ | 下划线 |
| 096 | 60 | 0110 0000 | ` | |
| 097 | 61 | 0110 0001 | a | |
| 098 | 62 | 0110 0010 | b | |
| 099 | 63 | 0110 0011 | c | |
| 100 | 64 | 0110 0100 | d | |
| 101 | 65 | 0110 0101 | e | |
| 102 | 66 | 0110 0110 | f | |
| 103 | 67 | 0110 0111 | g | |
| 104 | 68 | 0110 1000 | h | |
| 105 | 69 | 0110 1001 | i | |
| 106 | 6A | 0110 1010 | j | |
| 107 | 6B | 0110 1011 | k | |
| 108 | 6C | 0110 1100 | l | |
| 109 | 6D | 0110 1101 | m | |
| 110 | 6E | 0110 1110 | n | |
| 111 | 6F | 0110 1111 | o | |
| 112 | 70 | 0111 0000 | p | |
| 113 | 71 | 0111 0001 | q | |
| 114 | 72 | 0111 0010 | r | |
| 115 | 73 | 0111 0011 | s | |
| 116 | 74 | 0111 0100 | t | |
| 117 | 75 | 0111 0101 | u | |
| 118 | 76 | 0111 0110 | v | |
| 119 | 77 | 0111 0111 | w | |
| 120 | 78 | 0111 1000 | x | |
| 121 | 79 | 0111 1001 | y | |
| 122 | 7A | 0111 1010 | z | |
| 123 | 7B | 0111 1011 | { | 左花括号 |
| 124 | 7C | 0111 1100 | \| | 垂直杠 |
| 125 | 7D | 0111 1101 | } | 右花括号 |
| 126 | 7E | 0111 1110 | ~ | 波浪号 |
| 127 | 7F | 0111 1111 | DEL | 删除 |





# 参考文献

- Appleby, D., 和 J. VandeKopple. 《编程语言：范式与实践》. 第2版. 纽约: McGraw-Hill, 1997.

- Bal, H., 和 D. Grune. 《编程语言要义》. 波士顿: Addison Wesley, 1994.

- Brickley, D., 和 R. V. Guha. “RDF词汇描述语言1.0：RDF架构”. W3C推荐标准. 2004. http://www.w3.org/TR/rdf-schema/

- Chen, Y. 《通过确定性故障注入测试和评估容错协议》. 杜塞尔多夫: VDI-Verlag GmbH, 1993.

- Chen, Y. “分析和可视化编程物联网与自治分散系统”. 《仿真建模实践与理论》第65卷, 2016年6月, 第1–10页.

- Chen, Y., 和 G. De Luca. “VIPLE：面向计算机科学教育的可视化物联网/机器人编程语言环境”. IPDPS研讨会2016: 963-971.

- Chen, Y. 和 H. Hu. “智能物联网与机器人即服务”. 《仿真建模实践与理论》(2012). http://dx.doi.org/10.1016/j.simpat.2012.03.006.

- Chen, Y., H. Huang, 和 W. T. Tsai. “分布式无线嵌入式系统中的调度仿真”. 《SIMULATION：国际建模与仿真学会交易》81, 第6期 (2005年6月):425–36.

- Chen, Y., 和 Y. Kakuda. “Web计算环境中的自治分散系统”. 《关键计算机系统国际期刊》2, 第1期 (2011):1–5.

- Chen, Y. 和 W. T. Tsai. 《面向服务的计算与Web软件集成》. 第5版. 杜比克: Kendall Hunt, 2015.

- Chen, Y. 和 W. T. Tsai. “迈向可靠的面向服务的计算系统”. 《仿真建模实践与理论》17, 第8期 (2009年9月):1361–66.

- Clements, A. 《68000系列汇编语言》. 波士顿: Brooks/Cole, 1994.

- Cormen, T., C. Leiserson, R. Rivest, 和 C. Stein. 《算法导论》. 第2版. 剑桥: MIT, 2001.

- Deitel, H., 和 P. Deitel. 《C++：如何编程》. 第3版. 默里希尔: Prentice Hall, 2001.

- Díaz, D. “GNU Prolog”. 具有有限域约束求解的本地Prolog编译器. http://gnu-prolog.inria.fr/manual/index.html.

- Gunnerson, E. 《程序员的C#入门》. 伯克利: Apress, 2001.

- Hankins, T., 和 T. Luce. 《编程语言：范式与实践—Prolog微型手册》. 纽约: McGraw-Hill, 1991.

- Hennessy, J. L., 和 D. A. Patterson. 《计算机体系结构：量化研究方法》. 第2版. 伯灵顿: Morgan Kaufmann, 1995.

- Hull, R. G. 《编程语言：范式与实践—PC Scheme微型手册》. 纽约: McGraw-Hill, 1991.

- Kernighan, B. 《C程序设计：教程》. http://www.lysator.liu.se/c/bwk-tutor.html.

- Kernighan, B., 和 D. Ritchie. 《C程序设计语言》. 默里希尔: Prentice Hall, 1978.

- Kernighan, B., 和 R. Pike. 《UNIX程序设计环境》. Prentice Hall, 1984.

- Lister, A. M., 和 R. D. Eager. 《操作系统基础》. 第5版. 汉普郡: Macmillan, 1993.

- Manis, V., 和 J. Little. 《计算的图式》. 默里希尔: Prentice Hall, 1995.

- Manola, F., 和 E. Miller. “RDF入门”. W3C推荐标准. 2004. http://www.w3.org/TR/REC-rdf-syntax/.

- Muldner, T. 《揭示设计模式的C++编程》. 波士顿: Addison Wesley, 2002.

- Myers, G. J. 《软件测试的艺术》. 纽约: Wiley, 1979.

- Oualline, S. 《实用C程序设计》. 第3版. 塞巴斯托波尔: O’Reilly & Associates, 1997.

- Patterson, D., 和 J. Hennessy. 《计算机组成与设计：硬件/软件接口》. 第2版. 伯灵顿: Morgan Kaufmann, 1998.

- Paul, R., W. T. Tsai, Y. Chen, C. Fan, Z. Cao, 和 H. Huang. “高可靠性系统的端到端测试与评估”. 载于 Hoang Pham (编) 《Springer工程统计手册》. 伦敦: Springer-Verlag, 2006.

- Powell, R., 和 R. Weeks. 《C#与.Net框架：C++视角》. 印第安纳波利斯: Sams, 2002.

- Siewiorek, D., 和 R. S. Swarz. 《可靠计算机系统：设计与评估》. 第3版. 纳蒂克: A. K. Peters, 1998.

- Singh, M. P., 和 M. N. Huhns. 《面向服务的计算》. 纽约: Wiley, 2005.

- Stroustrup, B. 《C++程序设计语言》. 默里希尔: Addison Wesley, 1997.

- Tanenbaum, A. 《现代操作系统》. 第2版. 上萨德尔河: Prentice Hall, 2001.

- Tsai, W. T. “面向服务的系统工程：一种新范式”. IEEE面向服务的系统工程国际研讨会(SOSE), 北京, 2005年10月, 3-8.

- Tsai, W. T., X. Bai, 和 Y. Chen. 《面向服务的软件工程》. 北京: 清华大学出版社, 2008.

- Tsai, W. T., Y. Chen, C. Cheng, X. Sun, G. Bitter, 和 M. White. “面向高中生的面向服务计算入门课程”. 《信息技术教育期刊》7 (2008):323–46.

- Tsai, W. T., C. Fan, Y. Chen, 和 R. Paul. “DDOS，分布式面向服务仿真”. 第39届年度仿真研讨会(ANSS)论文集, 亨茨维尔, 阿拉巴马州, 2006年4月.

- Tsai, W. T., X. Liu, Y. Chen, 和 R. Paul. “基于策略强制执行的动态仿真验证与确认”. 第38届年度仿真研讨会, 2005年4月, 91–98.

- Tsai, W. T., R. A. Paul, B. Xiao, Z. Cao, 和 Y. Chen. “PSML-S：面向服务计算的过程规范与建模语言”. 第9届IASTED软件工程与应用国际会议(SEA), 凤凰城, 2005年11月, 160–67.

- Tsai, W. T., W. Song, R. Paul, Z. Cao, 和 H. Huang. “面向可靠分布式计算的服务导向动态重构框架”. IEEE COMPSAC 2004论文集, 554–59.

- Tsai, W. T., X. Wei, 和 Y. Chen. “基于完整性和一致性分析的Web服务验证鲁棒测试框架”. IEEE面向服务的系统工程国际研讨会(SOSE), 北京, 2005年10月, 151–58.

- Tsai, W. T., X. Wei, Y. Chen, B. Xiao, R. Paul, 和 H. Huang. “开发与保障可信Web服务”. 载于第7届自治分散系统国际研讨会论文集, 成都, 中国, 2005年4月4–8日, 43–50.

- Tsai, W. T., L. Wu, J. Elston, 和 Y. Chen. “使用维基网站进行计算机科学本科教育协作学习：一个案例研究”. 《IEEE教育期刊》54, 第1期 (2011年2月):114–24.

# 索引

- -- ........................ 20

- λ-演算...................260

- λ-表达式.................260

- & 59

- & & ......................... 46

- * 59

- ** ......................... 60

- := ........................ 152

- ::= ....................... 10

- ? : ....................... 46

- ++ ........................ 20

- <= ........................ 46

- == ........................ 46

- 抽象方法 ......... 102

- 抽象函数 ......... 177

- 累加器架构 .. 402

- 实际参数 ......... 97

- 添加服务引用 ... 374

- 添加Web引用 ....... 370

- 地址 ................... 58

- 取地址运算符 ....... 59

- ALF ....................... 6

- Algol ..................... 5

- Alice ..................... 7

- α归约 ........... 261

- 动画类 ......... 378

- 动画 ................ 384

- 匿名变量 ........ 301

- App Inventor .............. 7

- 应用 ............... 248

- 参数 .................. 248

- 算术逻辑单元(ALU) ... 401

- Prolog中的算术运算 ... 306

- 目数 ..................... 301

- 数组 ..................... 56

- 数组的数组 ........... 57

- 箭头运算符 ............ 83

- ASP.NET ................... 359

- 汇编器 ................. 4

- 汇编语言 ......... 4

- 赋值 ............... 9

- ASU VIPLE ................. 8

- 属性 ................ 347

- Autocoder ................. 4

- 自动垃圾回收 ... 343

- 回溯 .............. 323

- 平衡二叉树 ...... 110

- 基类 ................ 173

- 基本选择结构 . 45

- β归约 ............ 261

- 大数据 .................. 392

- 二叉搜索树 ........ 111

- 二叉树 ............... 110

- 黑盒测试 ......... 24

- 块 .................... 97

- BNF ....................... 9

- BNF表示法 .............. 300

- 函数体 ...................... 261

- 布尔 ................... 54

- 绑定 ..................... 261

- 装箱 .................... 352

- 断点 ............... 429

- 字节码 .................. 17

- C 5 ........................

- 带类的C ............ 5

- C# ........................ 6, 341

- C++ ....................... 5

- 按地址调用 ........... 99

- 按别名调用 ............. 98

- 按名调用 .............. 281

- 按引用调用 ......... 98, 310

- 按值调用 ............. 97, 310

- 按变量调用 .......... 98

- 强制转换 ...................... 194

- 捕获 ..................... 211

- 字符 ................. 53

- cin ....................... 43




- cin.get: 208
- cin.getline: 208
- cin.ignore: 95, 208
- 类: 151
- 类包含: 171
- 类层次结构: 174
- 类成员: 151
- 数据类型分类: 55
- 子句: 301
- 云计算: 389
- 强制转换: 14
- COI: 391
- 逗号分隔值 (CSV): 206
- 命令行参数: 138, 235
- 注释: 8
- 公共语言运行时: 17
- 编译: 16
- 复合条件返回点: 327
- 复合条件返回点: 326
- 组合正交性: 14
- 复合数据类型: 73
- 条件表达式: 46
- 条件运算符: 46
- 条件语句: 9
- 连接的: 313
- const限定符: 69
- const_cast: 194
- 常量: 69
- 构造函数: 153
- 包含机制: 172
- 上下文结构: 9
- CORBA: 7
- 正确性: 27
- cout: 43
- CPPA: 367
- C-Prolog: 7
- 切 (!): 324
- 数据中心: 389
- 数据类型: 13
- 数据通路: 401
- 数据库: 300
- DCOM: 7
- 调试: 24
- 在GNU GCC中调试: 421
- 在Visual Studio中调试: 429
- 声明: 51
- 声明式: 3
- 深度过滤: 285
- 深度映射: 286
- 定义: 247
- 定义宏: 247, 266
- 解引用运算符: 59
- 派生类: 173
- 设计: 24
- 析构函数: 153
- 有向图: 110, 245, 313, 314
- 有向树: 245
- 调度器: 410
- 分布式计算: 7
- 分布式对象计算: 7
- 点表示法: 77
- 双精度浮点数: 54
- 双向链表: 84
- DRacket: 430
- 动态绑定: 194
- 动态内存分配: 57, 80
- dynamic_cast: 194
- 急切求值: 248
- 早期绑定: 194
- enum: 70
- 枚举常量: 69
- 枚举类型: 70
- EOF: 41
- ESLPDPRO: 7
- η约简: 262
- 求值顺序: 248
- 异常: 209
- 异常变量: 211
- exec()系统调用: 418
- 执行引擎: 303
- 穷尽测试: 24
- 可扩展性: 116
- 导出: 264
- 事实库: 300
- 阶乘函数: 311
- 事实: 300
- 失败: 327
- 奇妙四重奏: 102, 270, 310
- fclose: 92
- feof: 93
- ferror: 93
- fflush: 95, 208
- fgetc: 92
- 斐波那契数: 311
- 文件和文件操作概念: 89
- 文件关闭: 92
- 文件打开操作: 91
- C语言中的文件操作: 90
- C++中的文件操作: 203
- Unix中的文件操作: 417
- 过滤: 284
- 最终方法: 23
- 一等对象: 243
- 浮点数: 54
- 流程图: 26
- fopen: 91
- for语句: 50
- fork(): 418
- for循环: 50
- Scheme的形式: 247
- 形式参数: 97
- 格式化输入/输出: 42
- Fortran: 5
- 前置声明: 53
- FP: 6
- fprintf: 92
- fputc: 92
- 帧指针: 407
- fread: 93
- free: 261
- 友元: 151
- Frolic: 7
- fscanf: 92
- 满二叉树: 110
- 函数: 247
- 函数重载: 196
- 函数式: 2
- 函数式编程: 242
- 功能测试: 24
- fwrite: 93
- g++: 421
- 垃圾: 84
- 垃圾回收: 159
- 垃圾回收器: 350
- gcc: 421
- 泛型类: 225
- 泛型函数: 225
- 泛型类型: 224
- getchar(): 41
- 白盒测试: 25
- 全局: 41
- 全局变量: 78
- GNU GCC: 419
- GNU Prolog: 7, 432
- 目标: 301
- 目标: 300
- Google App Engine: 389
- gplc: 432
- 绿页: 365
- GUI: 369, 371, 375, 429
- 汉诺伊塔: 312
- has-a: 173
- 头文件: 213
- 头文件: 214
- 堆: 84, 154
- 高阶函数: 242
- 高阶函数: 257, 279
- 高阶过程: 257
- 霍恩逻辑: 7
- IaaS: 389
- 标识符: 8, 12
- 命令式: 2
- 实现: 24
- 中缀: 244
- 继承: 174
- 继承机制: 173
- inline: 18, 23
- 内联: 19
- 中序遍历: 245
- 顺带: 97
- 输入: 401
- 输入用例: 24
- 插入排序: 106
- 指令寄存器 (IR): 401
- 整数: 53
- 中间语言: 17
- 物联网: 392
- 解释: 16
- 中断: 210
- IoT: 392
- is-a: 173
- Java: 5
- Java虚拟机: 17
- 跳转表: 49
- 内核: 410
- 关键字: 8
- 背包问题: 321
- KRC: 6
- lambda: 247
- 晚期绑定: 194
- 惰性求值: 44, 248
- let形式: 259, 264
- 词法结构: 8
- 库: 40
- Linux: 413
- Lisp: 6
- 列表简化规则: 254
- 字面量: 8
- 加载-存储架构: 402
- 逻辑: 3
- 逻辑运算符: 44, 46




- 循环体 ........................ 49
- 循环不变式 ................... 27
- 循环语句 .................. 9
- 左值 .......................... 58
- 宏 ........................ 18, 69, 266
- malloc ......................... 80, 159
- 地图着色 ................... 314
- 映射过程 .................. 280
- 映射 ........................ 280
- MapReduce .................... 226, 284, 393
- 匹配 .......................... 304
- 迷宫导航 ................ 388
- 成员函数 ............... 147
- 成员规则 ................... 318
- 成员变量 ............... 147
- 内存 ......................... 401
- 内存泄漏 .................. 84, 161, 164
- 内存泄漏检测 .......... 164
- 存储器-存储器体系结构 ..... 402
- 归并排序 ................... 108
- 方法 ...................... 147
- Microsoft Azure .............. 389
- 中间件 ................... 410
- Miranda ...................... 6
- ML ........................... 6
- MRDS VPL ..................... 8
- 多维数组 ...... 57
- 多重继承 ......... 177
- 多线程 ............... 7, 224, 226
- 名称 ......................... 58
- 名称等价 ............. 13
- 命名过程 .............. 247, 263
- 非终结符 .................. 10
- 非 .......................... 327
- 数字正交性 ......... 16
- 对象 ....................... 153
- 面向对象 .............. 2
- 反码 ............. 276
- 本体论 ................... 357
- 操作系统 ............. 409
- 运算符重载 ......... 198, 200
- 运算符 .................... 8
- Prolog中的运算符 .......... 306
- 求值顺序 .......... 249
- 执行顺序 ........... 22
- 正交性 ................ 3, 14
- 传出 .......................... 349
- 大纲 ................... 19
- 传出 .................. 97
- 输出 ....................... 401
- 重载构造函数 ...... 154

- 重载函数 ......... 197
- 重载运算符 ......... 198
- 重载 .................. 153
- OWL .......................... 330
- PaaS ......................... 389
- Prolog中的对 ............... 316
- 对简化规则 ..... 317
- 范式 ..................... 2
- 参数 .................... 248, 261
- 参数传递机制 . 310
- 部分正确性 .......... 27
- 分区测试 ............ 25
- Pascal ....................... 5
- 路径 ....................... 110, 245, 313
- 外设 .................. 410
- 电话应用 ............ 380
- 电话操作系统 ....... 380
- Plankalkül ................... 4
- 指针 ...................... 58
- 波兰表示法 .............. 244
- 多态函数 ......... 179
- 多态指针 .......... 179
- 多态性 ................. 191
- 后条件 ............... 23, 27
- 后缀 ...................... 244
- 后序遍历 ......... 245
- 前条件 ................ 23, 27
- 谓词 .................... 284
- 前缀 ....................... 244
- 前序遍历 .......... 245
- 预处理 ................ 18
- Scheme的原语 .......... 246
- printf ....................... 40
- 优先队列 ............... 173
- 私有 ...................... 151
- 过程式 ................... 2
- 过程式范式 .......... 241
- 过程 .................... 256
- Scheme的过程 .......... 247
- 过程 ................... 224
- 程序参数 ............ 138
- 程序测试 .............. 24
- 编程语言的特性 . 7
- Prolog ....................... 7
- Prolog函数 ............. 310
- Prolog列表 .................. 316, 336
- Prolog对 .................. 316
- Prolog递归函数 .... 311
- Prolog运行时 ............... 303
- Prolog变量 .............. 301
- 保护 .................... 151

- 公共 ........................ 151
- 纯虚函数 ......... 177
- putchar (x) ................... 41
- 队列 ......................... 152
- 快速排序 .................... 322
- Quintus Prolog ................ 7, 435
- 引用 ......................... 255
- 铁路轨道 ............... 11
- RDF ........................... 330, 357
- RDFS .......................... 357
- 递归 ..................... 101, 407
- 递归定义 .......... 254
- 递归退出点 ......... 326
- 递归过程 ........... 259
- 归约 ..................... 261
- 归约函数 ............ 283
- 可重入 .................... 407
- ref ........................... 349
- 引用类型 ................ 159, 346, 351
- reinterpret_cast .............. 195
- 关系运算符 .......... 46
- RELFUN ........................ 6
- 重复 ........................ 328
- 仓库 .................... 365
- 需求 ................... 23
- 资源描述框架 .... 330
- 返回值 .................. 243, 310
- 根 .......................... 245
- 有根树 ................... 245
- 规则库 ...................... 300
- 规则 ......................... 300
- 运行时栈 ................. 155
- 右值 ....................... 58
- SaaS .......................... 389
- SASL .......................... 6
- scanf ......................... 42, 95
- 调度器 ..................... 410
- Scheme ........................ 6, 430
- Scheme布尔值 ................ 250
- Scheme字符类型 ......... 251
- Scheme数据类型 .............. 249
- Scheme列表 ................... 254
- Scheme数字 ................. 249
- Scheme对 ................... 252
- Scheme对简化规则 ... 253
- Scheme字符串 ................. 252
- Scheme符号 ................. 252
- 作用域 ......................... 261
- 作用域解析运算符 ..... 152
- 作用域规则 .................... 52
- 搜索返回点 ....... 326

- 语义结构 ............ 9
- 语义Web .................. 330, 357
- 分离编译 .......... 116
- 分隔符 .................... 8
- 服务 ....................... 353
- 服务编排层 ... 7
- 服务仓库 ............ 367
- 面向服务架构 . 354
- 面向服务计算 .... 7
- 面向服务计算 .... 354, 356
- 面向服务企业 ... 354
- 面向服务系统工程 . 354
- 共享 ....................... 116
- shell ......................... 411, 413
- shell脚本 .................. 414
- Short Code .................... 4
- 副作用 ................... 20
- 无副作用 ............. 242
- Simula ........................ 5
- 单步执行 ......... 429
- 规模-(n-1)问题 ............ 102
- 规模-n问题 ................ 102
- Smalltalk ..................... 5
- 智能手机 .................. 377
- SOA ........................... 353
- SOC ........................... 7
- SOE ........................... 354
- SOI ........................... 354
- Solverlight ................... 377
- 排序正交性 ............ 15
- 排序算法 ............. 322
- 排序问题 ............... 106
- 排序规则 ................. 323
- 规格说明 ................. 23
- 自旋同步 .......... 226
- 栈 ......................... 86, 154, 403
- 栈体系结构 ............ 402
- 栈帧 ................... 156, 407
- 静态 ........................ 154
- 静态绑定 ................ 194
- 静态内存分配 ...... 57, 78
- 静态语义 .............. 9
- 静态类型检查 .......... 193
- static_cast ................... 194
- stdio ......................... 40
- 停止条件 ............ 102, 271
- 存储程序概念 ........ 2, 13
- 分镜脚本 .................... 384
- 强类型语言 ....... 13
- struct ........................ 73
- 结构等价 ........ 13




- 结构测试. . . . . . . . . . . . . . . . . . . 24
- 结构 . . . . . . . . . . . . . . . . . . . . . . . 73
- 结构类型 . . . . . . . . . . . . . . . . . . . . . 73
- 结构化程序设计 . . . . . . . . . . . . . . . . . 5
- 子程序 . . . . . . . . . . . . . . . . . . . . . . . 407
- 子类型 . . . . . . . . . . . . . . . . . . . . . . . 14
- SWI-Prolog . . . . . . . . . . . . . . . . . . . . . 7, 435
- switch . . . . . . . . . . . . . . . . . . . . . . . . 47
- 句法结构 . . . . . . . . . . . . . . . . . . 9
- 语法图 . . . . . . . . . . . . . . . . . . . . . . 11
- 系统调用 . . . . . . . . . . . . . . . . . . . . . . . 417
- 尾递归过程 . . . . . . . . . . . . . . . . . 101
- 终端 . . . . . . . . . . . . . . . . . . . . . . . . 10
- 终止 . . . . . . . . . . . . . . . . . . . . . . 27
- 测试用例 . . . . . . . . . . . . . . . . . . . . . . . 24
- 线程 . . . . . . . . . . . . . . . . . . . . . . . . 224
- throw . . . . . . . . . . . . . . . . . . . . . . . . 211
- time函数 clock() . . . . . . . . . . . . . . . . . . 71
- time函数 time() . . . . . . . . . . . . . . . . . . 72
- 全正确性 . . . . . . . . . . . . . . . . . . . 27
- 跟踪 . . . . . . . . . . . . . . . . . . . . . . . . . 309
- 树 . . . . . . . . . . . . . . . . . . . . . . . . . . 110
- try . . . . . . . . . . . . . . . . . . . . . . . . . 211
- 补码 . . . . . . . . . . . . . . . . . . . 276
- 类型检查 . . . . . . . . . . . . . . . . . . . . . 13
- 类型转换 . . . . . . . . . . . . . . . . . . . . . . 14
- UDDI . . . . . . . . . . . . . . . . . . . . . . . . . . 365
- 拆箱 . . . . . . . . . . . . . . . . . . . . . . . . . 352
- 无向图 . . . . . . . . . . . . . . . . . 110, 313, 314
- ungetc . . . . . . . . . . . . . . . . . . . . . . . . . 96
- 统一类型系统 . . . . . . . . . . . . . . . . . . 352
- 统一 . . . . . . . . . . . . . . . . . . . . . . . . . 303
- 联合 . . . . . . . . . . . . . . . . . . . . . . . . . 75
- Unix . . . . . . . . . . . . . . . . . . . . . . . . . . 412
- Unix命令 . . . . . . . . . . . . . . . . . . . . . 415
- Unix在线手册 . . . . . . . . . . . . . . . . . . . 415
- Unix系统调用 . . . . . . . . . . . . . . . . . . . 417
- 未映射代码 . . . . . . . . . . . . . . . . . . . . . 351
- 未命名过程 . . . . . . . . . . . . . . . . . . . 247
- 未命名过程 . . . . . . . . . . . . . . . . . . . . 263
- 不安全 . . . . . . . . . . . . . . . . . . . . . . . . 351
- 不安全方法 . . . . . . . . . . . . . . . . . . . . . 351
- 值 . . . . . . . . . . . . . . . . . . . . . . . . . 58
- 值类型 . . . . . . . . . . . . . . . . . . . . . . . 53, 351
- 无值 . . . . . . . . . . . . . . . . . . . . . . . 54
- 变量 . . . . . . . . . . . . . . . . . . . . . . . . . 58
- VIPLE . . . . . . . . . . . . . . . . . . . . . . . . . . 8, 411
- 虚基类 . . . . . . . . . . . . . . . . . . . 178
- 可视化编程语言 . . . . . . . . . . . . . . . . . . 8
- 可视化/图形化编程 . . . . . . . . . . . . . . . . 7
- VPL . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
- wchar_t . . . . . . . . . . . . . . . . . . . . . . . . . 54
- 弱类型语言 . . . . . . . . . . . . . . . . . . . . . . . 14
- Web应用程序 . . . . . . . . . . . . . . . . . . . . . 354
- Web本体语言 . . . . . . . . . . . . . . . . . . . . . . 330
- Web操作系统 . . . . . . . . . . . . . . . . . . . . . . . 412
- Web服务 . . . . . . . . . . . . . . . . . . . . . . . . . 354
- while循环 . . . . . . . . . . . . . . . . . . . . . . . . 49
- 白页 . . . . . . . . . . . . . . . . . . . . . . . 365
- 白盒测试 . . . . . . . . . . . . . . . . . . . . . . . . . 25
- 宽字符 . . . . . . . . . . . . . . . . . . . . . . . . . 54
- Windows窗体应用程序 . . . . . . . . . . . . . . . . 369
- Windows Presentation Foundation . . . . . . . . . . . . . . 377
- 工作区 . . . . . . . . . . . . . . . . . . . . . . . . . . 407
- XAML . . . . . . . . . . . . . . . . . . . . . . . . . . . 379
- XML . . . . . . . . . . . . . . . . . . . . . . . . . . . 357
- 黄页 . . . . . . . . . . . . . . . . . . . . . . . 365
