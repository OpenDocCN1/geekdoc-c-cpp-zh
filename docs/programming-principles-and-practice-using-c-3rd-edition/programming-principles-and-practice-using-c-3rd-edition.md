# C++ 编程：原则与实践






## 前言

> 管它水雷！
> 全速前进。
> – 法拉格上将

编程是表达问题解决方案的艺术，以便计算机能够执行这些方案。编程的大部分精力都花在寻找和改进解决方案上。通常，只有通过为问题编写解决方案的过程，才能完全理解这个问题。

本书面向从未编程过但愿意努力学习的人。它帮助你使用 C++ 编程语言理解编程原理并掌握实用技能。它也可供具有一定编程知识、希望更深入掌握编程原理和当代 C++ 的人使用。

你为什么想要编程？我们的文明依赖软件运行。不理解软件，你就会沦为相信“魔法”，并被许多最有趣、最有利可图且对社会最有用的技术领域所拒之门外。当我谈论编程时，我指的是从带有图形用户界面（GUI）的个人计算机应用程序，到工程计算和嵌入式系统控制应用程序（如数码相机、汽车和手机），再到许多人文和商业应用中常见的文本处理应用程序的整个计算机程序谱系。像数学一样，编程——当做得好时——是一项宝贵的智力锻炼，能磨练我们的思维能力。然而，得益于来自计算机的反馈，编程比大多数数学形式更具体，因此更多人可以接触。这是一种触及并改变世界的方式——理想情况下是向好的方向。最后，编程可以非常有趣。

编程有多种类型。本书旨在为那些希望为他人编写非平凡程序并负责任地做到这一点、提供体面系统质量的人服务。也就是说，我假设你希望达到专业水平。因此，我为本书选择的主题涵盖了开始实际编程所需的内容，而不仅仅是容易教学和学习的内容。如果你需要一种技术来正确完成基本工作，我会描述它，演示支持该技术所需的概念和语言设施，并为其提供练习。如果你只想理解玩具程序或编写仅调用他人提供代码的程序，你可以用远少于我所呈现的内容来应付。在这种情况下，你可能也会从一种比 C++ 更简单的语言中获益更多。另一方面，我不会用实际重要性边缘的材料浪费你的时间。如果某个想法在这里被解释，那是因为你几乎肯定会用到它。

编程是通过编写程序来学习的。在这方面，编程与其他具有实践成分的活动类似。你不能仅通过读书就学会游泳、演奏乐器或开车——你必须练习。同样，不阅读和编写大量代码，你也无法成为一名优秀的程序员。本书专注于与解释性文本和图表紧密相关的代码示例。你需要这些来理解编程的思想、概念和原理，并掌握用于表达它们的语言结构。这是必不可少的，但仅凭此本身无法让你掌握编程的实践技能。为此，你需要做练习，并熟悉编写、编译和运行程序的工具。你需要犯自己的错误并学会纠正它们。没有什么能替代编写代码。此外，乐趣也在于此！

编程远不止遵循几条规则和阅读手册那么简单——远不止于此。本书并不专注于“C++ 语法”。C++ 用于说明基本概念。理解基本理念、原则和技术才是优秀程序员的精髓。此外，“基础”是经久不衰的：在当今的编程语言和工具演变或被取代很久之后，它们仍然是必不可少的。

代码可以既有用又优美。本书旨在帮助你理解代码优美意味着什么，帮助你掌握创建此类代码的原则，并培养创建此类代码的实践技能。祝你编程愉快！

## 以前版本

第三版的 *使用 C++ 进行编程：原理与实践* 大约是第二版的一半大小。需要携带本书的学生会欣赏其更轻的重量。缩小尺寸的原因很简单：关于 C++ 及其标准库的更多信息现在可在网上查阅。本书通常用于编程课程的精髓就在这第三版（“PPP3”）中，已更新至 C++20 加上少量 C++23。前一版（“PPP2”）的第四部分旨在为学生提供在需要时查阅的额外信息，并可在网上查阅：

- * 第 1 章：计算机、人与编程
- * 第 11 章：自定义输入和输出
- * 第 22 章：思想与历史
- * 第 23 章 文本处理
- * 第 24 章：数值计算
- * 第 25 章：嵌入式系统编程
- * 第 26 章：测试
- * 第 27 章：C 编程语言
- * 术语表

当我认为引用这些章节有用时，引用格式如下：PPP2.Ch22 或 PPP2.§27.1。





## Acknowledgments

特别感谢审阅本书草稿并提出许多改进建议的人士：Clovis L. Tondo、Jose Daniel Garcia Sanchez、J.C. van Winkel 和 Ville Voutilainen。此外，Ville Voutilainen 将 GUI/图形界面库非平凡地映射到 Qt，使其可移植到惊人的多种系统上。

此外，感谢许多为本书第一版和第二版做出贡献的人士。他们的许多意见都体现在本第三版中。

此页故意留空

## Notes to the Reader

> e^(i*pi) + 1
> - Leonhard Euler

本章是一本杂烩式的信息集锦；其目的是让你对本书其余部分有个大致了解。请快速浏览，阅读你感兴趣的内容。在编写任何代码之前，请先阅读“PPP 支持”（§0.4）。教师会发现大部分内容立即有用。如果你是作为初学者阅读本书，请不要试图理解一切。等你对编写和执行小型程序感到自如后，可能会想回来重读本章。

- §0.1 本书结构
- 总体方法；练习、习题等；读完本书后？
- §0.2 教学与学习的理念
- 给学生的说明；给教师的说明
- §0.3 ISO 标准 C++
- 可移植性；保证；C++ 简史
- §0.4 PPP 支持
- Web 资源
- §0.5 作者简介
- §0.6 参考书目

## 0.1 本书结构

本书由三部分组成：

- 第一部分（第 1 章至第 8 章）介绍编程的基本概念和技术，以及开始编写代码所需的 C++ 语言和库设施。这包括类型系统、算术运算、控制结构、错误处理，以及函数和用户定义类型的设计、实现和使用。
- 第二部分（第 9 章至第 14 章）首先描述如何从键盘和文件获取数值和文本数据，以及如何将相应输出产生到屏幕和文件。然后，我们展示如何将数值数据、文本和几何图形呈现为图形输出，以及如何从图形用户界面（GUI）获取程序输入。作为其中一部分，我们介绍面向对象编程的基本原理和技术。
- 第三部分（第 15 章至第 21 章）侧重于 C++ 标准库的容器和算法框架（通常称为 STL）。我们展示容器（如 vector、list 和 map）的实现和使用。在此过程中，我们介绍指针、数组和动态内存等低级设施。我们还展示如何使用异常处理错误，以及如何使用模板参数化我们的类和函数。作为其中一部分，我们介绍泛型编程的基本原理和技术。我们还演示标准库算法（如 sort、find 和 inner_product）的设计和使用。

主题的顺序由编程技术决定，而非编程语言特性。

为了便于复习，并在你初次阅读时遗漏关键点（此时你还未发现哪类信息至关重要）时提供帮助，我们在页边距中放置了三种“警报标记”：

- CC：概念和技术（本段即为示例）
- AA：建议
- XX：警告

使用 CC、AA 和 XX，而非不同颜色的单个标记，是为了在颜色难以区分的地方提供帮助。

### 0.1.1 总体方法

本书直接对你说话。这比大多数科学论文中常见的常规“专业”间接称呼方式更简单、更清晰。这里的“你”指“你，读者”，而“我们”指“你、作者和教师”，共同解决问题，仿佛我们身处同一房间。当我指代自己的工作或个人观点时，我使用“我”。

本书设计为从头到尾逐章阅读。通常，你会想回头再看一两次。事实上，这是唯一合理的方法，因为你总会匆匆掠过一些你暂时看不出要点的细节。在这种情况下，你最终会再次回头。尽管有索引和交叉引用，但这不是一本你可以随意翻开某页开始阅读并期望成功的书。每个部分和每一章都假设你理解之前的内容。

每一章都是一个相对自成体系的单元，旨在“一次读完”（从逻辑上讲，尽管对于日程紧张的学生来说并不总是可行）。这是将文本分章的主要标准之一。其他标准包括：一章适合作为练习和习题的单元，且每一章都介绍某个特定概念、想法或技术。这些多重标准导致少数章节过长，因此请不要过分字面地理解“一次读完”。特别是，一旦你思考了复习问题、完成了练习并做了几道习题，你通常会发现需要回头重读几个部分。

对教科书常见的赞美是：“它在我刚想到问题时就回答了所有问题！”这是针对次要技术问题的理想状态，早期读者在本书中观察到了这一现象。然而，这不能成为全部理想。我们提出初学者可能不会想到的问题。我们旨在提出并回答你在为他人编写高质量软件时需要考虑的问题。学习提出正确（往往是困难）的问题是学习像程序员一样思考的重要部分。只提出容易和显而易见的问题会让你感觉良好，但这无法帮助你成为一名程序员。

我们努力尊重你的智慧并体谅你的时间。在我们的表述中，我们追求专业而非俏皮，宁可低调陈述观点，也不愿大肆渲染。我们尽量不夸大某项编程技术或语言特性的重要性，但请不要低估像“这通常很有用”这样的简单陈述。如果我们悄悄强调某事很重要，我们的意思是，如果你不掌握它，迟早会浪费几天时间。

我们使用幽默的程度比我们希望的要有限，但经验表明，人们对什么是有趣的看法差异巨大，而失败的幽默尝试可能会令人困惑。

我们并不假装我们的想法或提供的工具是完美的。没有工具、库、语言或技术是程序员面临的众多挑战的“万能解决方案”。最好，一种语言可以帮助你开发和表达你的解决方案。我们努力避免“善意的谎言”；即，我们避免那些清晰易懂但在真实语言和真实问题的语境下并不正确的过度简化的解释。

### 0.1.2 练习、习题等

编程不仅仅是智力活动，因此编写程序对于掌握编程技能是必要的。我们提供三个级别的编程练习：

- 练习：练习是为培养实用、近乎机械的技能而设计的非常简单的习题。练习通常由对单个程序的一系列修改组成。你应该完成每个练习。练习不要求深入理解、巧妙或主动性。我们认为练习是本书基本构成的一部分。如果你没有完成练习，就算不上“读完”了本书。
- 习题：有些习题很琐碎，有些则非常困难，但大多数旨在锻炼一定的主动性和想象力。如果你认真对待，你会做相当多的习题。至少要做足够多的习题，以了解哪些对你来说有困难。然后再多做几道那些困难的习题。这样你学得最多。习题旨在无需非凡的巧妙即可完成，而不是要成为棘手的谜题。然而，我们希望提供的习题足够难，足以挑战任何人，并且数量足够多，足以耗尽即使是最优秀学生的可用时间。我们不指望你全部完成，但欢迎你尝试。





- 试试看：有些人喜欢在读完一章之前先放下书，尝试一些示例；另一些人则倾向于先读到结尾，再尝试让代码运行。为了支持前者偏好的读者，我们在文本的自然断点处提供了标记为“试试看”的简单实践工作建议。“试试看”通常具有练习的性质，但紧密聚焦于其前面的主题。如果你跳过一个“试试看”而没有尝试——也许是因为你不在电脑旁，或者觉得文本引人入胜——在做章节练习时请务必回到它；一个“试试看”要么补充章节练习，要么是其组成部分。

In addition, at the end of each chapter we offer some help to solidify what's learned:

- 此外，在每章末尾，我们提供一些帮助来巩固所学内容：

- Review: At the end of each chapter, you'll find a set of review questions. They are intended to point you to the key ideas explained in the chapter. One way to look at the review questions is as a complement to the exercises: the exercises focus on the practical aspects of programming, whereas the review questions try to help you articulate the ideas and concepts. In that, they resemble good interview questions.

- 复习：在每章末尾，你会找到一组复习问题。它们旨在指引你关注章节中解释的关键思想。看待复习问题的一种方式是将其视为练习的补充：练习侧重于编程的实践方面，而复习问题则试图帮助你阐述思想和概念。在这方面，它们类似于好的面试问题。

- Terms: A section at the end of each chapter presents the basic vocabulary of programming and of C++. If you want to understand what people say about programming topics and to articulate your own ideas, you should know what each term means.

- 术语：每章末尾的一个部分介绍了编程和C++的基本词汇。如果你想理解人们关于编程话题的表述，并阐述自己的想法，你应该知道每个术语的含义。

- Postscript: A paragraph intended to provide some perspective for the material presented.

- 后记：一段旨在为所呈现材料提供一些视角的段落。

In addition, we recommend that you take part in a small project (and more if time allows for it). A project is intended to produce a complete useful program. Ideally, a project is done by a small group of people (e.g., three people) working together (e.g., while progressing through the later chapters of the book). Most people find such projects the most fun and that they tie everything together.

- 此外，我们建议你参与一个小型项目（如果时间允许，可参与更多）。项目旨在产生一个完整的实用程序。理想情况下，项目由一小群人（例如，三人）共同完成（例如，在推进本书后面章节的同时）。大多数人发现此类项目最有趣，并且能将一切串联起来。

Learning involves repetition. Our ideal is to make every important point at least twice and to reinforce it with exercises.

- 学习涉及重复。我们的理想是让每个重要观点至少出现两次，并通过练习加以加强。

### 0.1.3 读完本书后呢？

### 0.1.3 读完本书后呢？

At the end of this book, will you be an expert at programming and at C++? Of course not! When done well, programming is a subtle, deep, and highly skilled art building on a variety of technical skills. You should no more expect to become an expert at programming in four months than you should expect to become an expert in biology, in math, in a natural language (such as Chinese, English, or Danish), or at playing the violin in four months – or in half a year, or a year. What you should hope for, and what you can expect if you approach this book seriously, is to have a really good start that allows you to write relatively simple useful programs, to be able to read more complex programs, and to have a good conceptual and practical background for further work.

读完本书后，你就会成为编程和C++方面的专家了吗？当然不是！当做得好时，编程是一门微妙、深奥且高度技术性的艺术，建立在各种技术技能之上。你不应指望在四个月内成为编程专家，就像你不应指望在四个月内成为生物学、数学、自然语言（如中文、英文或丹麦语）或小提琴演奏方面的专家一样——或者半年，或者一年。你应该期望的，如果你认真对待本书，你可以期望的是，拥有一个非常好的开端，使你能够编写相对简单的实用程序，能够阅读更复杂的程序，并为进一步工作奠定良好的概念和实践基础。

The best follow-up to this initial course is to work on a project developing code to be used by someone else; preferably guided by an experienced developer. After that, or (even better) in parallel with a project, read either a professional-level general textbook, a more specialized book relating to the needs of your project, or a textbook focusing on a particular aspect of C++ (such as algorithms, graphics, scientific computation, finance, or games); see §0.6.

对这门初始课程最好的后续学习是参与一个为他人开发代码的项目；最好由经验丰富的开发人员指导。之后，或者（更好的是）与项目并行，阅读一本专业水平的通用教材、一本与你的项目需求相关的更专业的书籍，或一本专注于C++特定方面（如算法、图形、科学计算、金融或游戏）的教材；参见§0.6。

Eventually, you should learn another programming language. We don't consider it possible to be a professional in the realm of software – even if you are not primarily a programmer – without knowing more than one language. Why? No large program is written in a single language. Also, different languages typically differ in the way code is thought about and programs are constructed. Design techniques, availability of libraries, and the way programs are built differ, sometimes dramatically. Even when the syntaxes of two languages are similar, the similarity is typically only skin deep. Performance, detection of errors, and constraints on what can be expressed typically differ. This is similar to the ways natural languages and cultures differ. Knowing only a single language and a single culture implies the danger of thinking that “the way we do things” is the only way or the only good way. That way opportunities are missed, and sub-optimal programs are produced. One of the best ways to avoid such problems is to know several languages (programming languages and natural languages).

最终，你应该学习另一种编程语言。我们不认为在软件领域成为专业人士是可能的——即使你主要不是程序员——如果不懂多于一种语言。为什么？没有大型程序是用单一语言编写的。此外，不同的语言通常在思考代码和构建程序的方式上有所不同。设计技术、库的可用性以及程序构建的方式有所不同，有时差异巨大。即使两种语言的语法相似，这种相似性通常也仅限于表面。性能、错误检测以及可表达内容的约束通常也有所不同。这类似于自然语言和文化的差异方式。只了解一种语言和一种文化意味着存在这样的危险：认为“我们做事的方式”是唯一方式或唯一好的方式。这样一来，机会就会被错过，并且会产生次优程序。避免此类问题的最佳方法之一是了解多种语言（编程语言和自然语言）。

## 0.2 A philosophy of teaching and learning

## 0.2 教学与学习的理念

What are we trying to help you learn? And how are we approaching the process of teaching? We try to present the minimal concepts, techniques, and tools for you to do effective practical programs, including

我们试图帮助你学习什么？我们如何进行教学过程？我们试图呈现最小限度的概念、技术和工具，以便你能够编写有效的实用程序，包括

- Program organization
- Debugging and testing
- Class design
- Computation
- Function and algorithm design
- Graphics (two-dimensional only)
- Graphical user interfaces (GUIs)
- Files and stream input and output (I/O)
- Memory management
- Design and programming ideals
- The C++ standard library
- Software development strategies

- 程序组织
- 调试和测试
- 类设计
- 计算
- 函数和算法设计
- 图形（仅二维）
- 图形用户界面（GUIs）
- 文件和流输入输出（I/O）
- 内存管理
- 设计与编程理念
- C++标准库
- 软件开发策略

To keep the book lighter than the small laptop on which it is written, some supplementary topics from the second edition are placed on the Web (§0.4.1):

为了使本书比编写它的小型笔记本电脑更轻便，第二版中的一些补充主题已放置在网上（§0.4.1）：

- Computers, People, and Programming (PPP2.Ch1)
- Ideals and History (PPP2.Ch22)
- Text manipulation (incl. Regular expression matching) (PPP2.Ch23)
- Numerics (PPP2.Ch24)
- Embedded systems programming (PPP2.Ch25)
- C-language programming techniques (PPP2.Ch27)

- 计算机、人与编程（PPP2.Ch1）
- 理想与历史（PPP2.Ch22）
- 文本操作（包括正则表达式匹配）（PPP2.Ch23）
- 数值计算（PPP2.Ch24）
- 嵌入式系统编程（PPP2.Ch25）
- C语言编程技术（PPP2.Ch27）

Working our way through the chapters, we cover the programming techniques called procedural programming (as with the C programming language), data abstraction, object-oriented programming, and generic programming. The main topic of this book is programming, that is, the ideals, techniques, and tools of expressing ideas in code. The C++ programming language is our main tool, so we describe many of C++’s facilities in some detail. But please remember that C++ is just a tool, rather than the main topic of this book. This is “programming using C++,” not “C++ with a bit of programming theory.”

在学习各章的过程中，我们涵盖了称为过程式编程（如C语言编程）、数据抽象、面向对象编程和泛型编程的编程技术。本书的主题是编程，即在代码中表达思想的理念、技术和工具。C++编程语言是我们的主要工具，因此我们详细描述了C++的许多特性。但请记住，C++只是一个工具，而不是本书的主题。这是“使用C++进行编程”，而不是“带有一点编程理论的C++”。

Each topic we address serves at least two purposes: it presents a technique, concept, or principle and also a practical language or library feature. For example, we use the interface to a two-dimensional graphics system to illustrate the use of classes and inheritance. This allows us to be economical with space (and your time) and also to emphasize that programming is more than simply slinging code together to get a result as quickly as possible. The C++ standard library is a major source of such “double duty” examples – many even do triple duty. For example, we introduce the standard-library vector, use it to illustrate widely useful design techniques, and show many of the programming techniques used to implement it. One of our aims is to show you how major library facilities are implemented and how they map to hardware. We insist that craftsmen must understand their tools, not just consider them “magical.”

我们涉及的每个主题至少服务于两个目的：它呈现一种技术、概念或原则，同时也呈现一种实用的语言或库特性。例如，我们使用二维图形系统的接口来说明类和继承的使用。这使我们能够节省空间（和你的时间），同时也强调编程不仅仅是为了尽快得到结果而随意拼凑代码。C++标准库是此类“双重职责”示例的主要来源——许多甚至承担三重职责。例如，我们介绍标准库vector，用它来说明广泛有用的设计技术，并展示用于实现它的许多编程技术。我们的目标之一是向你展示主要库设施是如何实现的，以及它们如何映射到硬件。我们坚持认为，工匠必须理解他们的工具，而不仅仅是将它们视为“神奇的”。

Some topics will be of greater interest to some programmers than others. However, we encourage you not to prejudice your needs (how would you know what you’ll need in the future?) and at least look at every chapter. If you read this book as part of a course, your teacher will guide your selection.

某些主题对某些程序员来说会比对其他人更感兴趣。然而，我们鼓励你不要预设自己的需求（你怎么知道未来会需要什么？），并且至少浏览每一章。如果你作为课程的一部分阅读本书，你的老师会指导你的选择。

We characterize our approach as “depth-first.” It is also “concrete-first” and “concept-based.” First, we quickly (well, relatively quickly, Chapter 1 to Chapter 9) assemble a set of skills needed for writing small practical programs. In doing so, we present a lot of tools and techniques in minimal detail. We focus on simple concrete code examples because people grasp the concrete faster than the abstract. That’s simply the way most humans learn. At this initial stage, you should not expect to understand every little detail. In particular, you’ll find that trying something slightly different from what just worked can have “mysterious” effects. Do try, though! Please do the drills and exercises we provide. Just remember that early on you just don’t have the concepts and skills to accurately estimate what’s simple and what’s complicated; expect surprises and learn from them.

我们将我们的方法描述为“深度优先”。它也是“具体优先”和“基于概念的”。首先，我们快速（嗯，相对快速，从第1章到第9章）掌握一组编写小型实用程序所需的技能。在此过程中，我们以最小细节介绍大量工具和技术。我们专注于简单具体的代码示例，因为人们比抽象概念更快地掌握具体事物。这只是大多数人类的学习方式。在这个初始阶段，你不应指望理解每一个小细节。特别是，你会发现尝试与刚才有效的东西略有不同的方法可能会产生“神秘”的效果。不过，请务必尝试！请完成我们提供的练习和习题。请记住，早期你还没有准确估计什么简单、什么复杂所需的概念和技能；要预期意外，并从中学习。

We move fast in this initial phase – we want to get you to the point where you can write interesting programs as fast as possible. Someone will argue, “We must move slowly and carefully; we must walk before we can run!” But have you ever watched a baby learning to walk? Babies really do run by themselves before they learn the finer skills of slow, controlled walking. Similarly, you will dash ahead, occasionally stumbling, to get a feel of programming before slowing down to gain the necessary finer control and understanding.

在这个初始阶段，我们进展很快——我们希望你尽快能够编写有趣的程序。有人会争辩说：“我们必须慢慢小心地前进；必须先学会走路才能跑步！”但是，你有没有观察过婴儿学习走路？婴儿在学习缓慢、受控走路的更精细技能之前，确实会自己跑步。同样，你会向前冲，偶尔绊倒，以获得编程的感觉，然后再放慢速度以获得必要的更精细控制和理解。

It is essential that you don’t get stuck in an attempt to learn “everything” about some language detail or technique. For example, you could memorize all of C++’s built-in types and all the rules for their use. Of course you could, and doing so might make you feel knowledgeable. However, it would not make you a programmer. Skipping details will get you “burned” occasionally for lack of knowledge, but it is the fastest way to gain the perspective needed to write good programs. Note that our approach is essentially the one used by children learning their native language and also the most effective approach used to learn a foreign language. We encourage you to seek help from teachers, friends, colleagues, Mentors, etc. on the inevitable occasions when you are stuck. Be assured that nothing in these early chapters is fundamentally difficult. However, much will be unfamiliar and might therefore feel difficult at first.

至关重要的是，不要试图学习某个语言细节或技术的“一切”而卡住。例如，你可以背诵所有C++内置类型及其所有使用规则。当然你可以，这样做可能会让你感到有知识。然而，这不会让你成为程序员。跳过细节偶尔会因为缺乏知识而让你“吃亏”，但这是获得编写好程序所需视角的最快方式。请注意，我们的方法本质上与儿童学习母语的方法相同，也是学习外语最有效的方法。我们鼓励你在不可避免地卡住时，向老师、朋友、同事、导师等寻求帮助。请放心，这些早期章节中没有任何东西在根本上是困难的。然而，大部分内容会很陌生，因此起初可能会感觉困难。

Later, we build on your initial skills to broaden your base of knowledge. We use examples and exercises to solidify your understanding, and to provide a conceptual base for programming. We place a heavy emphasis on ideals and reasons. You need ideals to guide you when you look for practical solutions – to know when a solution is good and principled. You need to understand the reasons behind those ideals to understand why they should be your ideals, why aiming for them

稍后，我们将在你的初始技能基础上扩展你的知识基础。我们使用示例和练习来巩固你的理解，并为编程提供概念基础。我们高度重视理念和原因。当你寻找实用解决方案时，你需要理念来指导你——以了解何时解决方案是好的且有原则的。你需要理解这些理念背后的原因，以了解为什么它们应该是你的理念，为什么为之努力



将帮助你和你的代码的用户。没有人应该满足于“因为事情就是这样”作为解释。更重要的是，对理想和原因的理解使你能够从已知推广到新情况，并以新颖的方式组合思想和工具来解决新问题。知道“为什么”是获得编程技能的重要部分。相反，仅仅记忆大量理解不佳的规则是有限的，是错误的根源，也是巨大的时间浪费。我们认为你的时间宝贵，并尽量不浪费它。

许多 C++ 语言技术细节被放到了其他来源中，大多在网络上（§0.4.1）。我们假设你在需要时有主动搜索信息的意愿。使用索引和目录。不要忘记编译器的在线帮助功能。不过，请记住，在有理由相信其可靠之前，应将每个网络资源视为高度可疑。许多看起来权威的网站是由编程新手或有东西要卖的人建立的。其他网站只是过时了。我们在支持网站上提供了一系列链接和信息：www.stroustrup.com/programming.html。

请不要对“现实世界”的例子过于急切。我们理想的例子是直接说明语言特性、概念或技术的最短、最简单的代码。大多数现实世界的例子比我们的要混乱得多，但并不超出我们所演示内容的组合。拥有数十万行代码的成功商业程序基于我们在十几个 50 行程序中阐明的技术。理解现实世界代码的最快方法是对基础有良好的理解。

我们不使用“涉及可爱动物的可爱例子”来说明观点。我们假设你的目标是编写供真实人士使用的真实程序，因此每个非专门语言技术性质的示例都取自现实世界用途。我们的基本语气是专业人士面向（未来）专业人士的语气。

- C++ 建立在两大支柱之上：
  - 对机器资源的高效直接访问：使 C++ 在许多应用领域中必不可少的低级、贴近机器的编程变得高效。
  - 强大的（零开销）抽象机制：通过提供高级编程所需的优雅、灵活、类型和资源安全且高效的设施，使人们能够摆脱容易出错的低级编程。

本书教授这两个层次。我们使用高级抽象的实现作为主要示例，来介绍低级语言特性和编程技术。目标始终是以最高可负担的层次编写代码，但这通常需要使用低级设施和技术构建的基础。我们的目标是让你掌握这两个层次。

### 0.2.1 给学生的说明

成千上万的大学一年级学生使用本书前两版学习，此前从未见过一行代码。大多数人都成功了，所以你也可以。

你不必将本书作为课程的一部分来阅读。本书广泛用于自学。然而，无论你是作为课程的一部分还是独立学习，都尽量与他人合作。编程有一种——不公平的——孤独活动的名声。当大多数人成为有共同目标的群体一员时，他们工作得更好，学习得更快。与朋友一起学习和讨论问题不是作弊！这是进步最有效——也是最愉快——的方式。除此之外，与朋友合作迫使你表达你的想法，

这几乎是测试你的理解并确保你记得的最有效方法。你实际上不必亲自发现每个晦涩语言和编程环境问题的答案。但是，请不要通过不做练习和相当数量的习题来欺骗自己（即使没有老师强迫你这样做）。记住：编程是（其中之一）一项实践技能，你必须通过练习来掌握。

大多数学生——尤其是深思熟虑的好学生——都会遇到怀疑自己努力是否值得的时候。当（不是如果）这种情况发生在你身上时，休息一下，重读本章，查看网络上发布的“计算机、人与编程”和“理想与历史”章节（§0.4.1）。在那里，我试图阐述我对编程感到兴奋的原因，以及为什么我认为它是为世界做出积极贡献的关键工具。

请不要太不耐心。学习任何重大的新技能都需要时间。

本书的主要目标是帮助你将想法表达为代码，而不是教你如何获得这些想法。在此过程中，我们给出了许多如何解决问题的示例，通常是通过分析问题，然后逐步完善解决方案。我们将编程本身视为一种问题解决形式：只有通过对问题及其解决方案的完全理解，你才能为其表达正确的程序，并且只有通过构建和测试程序，你才能确定你的理解是完整的。因此，编程本质上是获得理解努力的一部分。然而，我们的目标是通过示例来演示这一点，而不是通过“说教”或展示问题解决的详细处方。

### 0.2.2 给教师的说明

不。这不是传统的计算机科学 101 课程。这是一本关于如何构建可工作软件的书。因此，它省略了计算机科学学生传统上接触到的许多内容（图灵完备性、状态机、离散数学、文法等）。甚至硬件也被忽略，假设学生从幼儿园起就以各种方式使用过计算机。本书甚至不试图提及大多数重要的 CS 主题。它是关于编程（或更广泛地说，关于如何开发软件），因此它比许多传统课程对更少的主题进行了更详细的阐述。它试图只把一件事做好，而计算机科学不是单一课程的主题。如果本书/课程作为计算机科学、计算机工程、电气工程（我们最初的许多学生是电气工程专业）、信息科学或任何其他课程的一部分，我们期望它与其他课程一起教授，作为全面介绍的一部分。

许多学生喜欢了解为什么教授某些科目，以及为什么以这种方式教授它们。请在教学过程中尽量向学生传达我的教学理念、一般方法等。此外，为了激励学生，请展示 C++ 被广泛使用的领域和应用的简短示例，例如航空航天、医学、游戏、动画、汽车、金融和科学计算。

## 0.3 ISO 标准 C++

C++ 由 ISO 标准定义。第一个 ISO C++ 标准于 1998 年批准，因此该版本的 C++ 称为 C++98。本书此版的代码使用当代 C++，即 C++20（加上少量 C++23）。如果你的编译器不支持 C++20 [C++20]，请获取新编译器。优秀的现代 C++ 编译器可以从多个供应商处下载；请参见 www.stroustrup.com/compilers.html。使用较早且支持较少的语言版本学习编程可能会不必要地困难。

另一方面，你可能处于只能使用 C++14 或 C++17 的环境中。本书的大部分内容仍然适用，但你会在 C++20 引入的功能上遇到困难：

- modules（§7.7.1）。不要使用模块，而要使用头文件（§7.7.2）。特别是，使用 #include "PPPheaders.h" 来编译我们的示例和你的练习，而不是 #include "PPP.h"（§0.4）。
- ranges（§20.7）。使用显式迭代器，而不是 ranges。例如，使用 sort(v.begin(),v.end()) 而不是 ranges::sort(v)。如果/当这变得乏味时，为你喜欢的算法编写自己的 ranges 版本（§21.1）。
- span（§16.4.1）。回退到旧的“指针和大小”技术。例如，使用 void f(int* p, int n); 而不是 void f(span<int> s); 并根据需要自行进行范围检查。
- concepts（§18.13）。使用普通的 template<typename T> 并抱有最好的期望。对于简单错误，由此产生的错误消息可能非常糟糕。

### 0.3.1 可移植性

编写可在各种机器上运行的 C++ 代码是常见的！主要的 C++ 应用程序运行在我们从未听说过的机器上！我们认为在各种机器架构和操作系统上使用 C++ 至关重要。本书中几乎每个示例不仅是 ISO 标准 C++，而且也是可移植的。就可移植性而言，我们的意思是，除了假设可用最新的符合标准的 C++ 实现外，我们不对计算机、操作系统和编译器做任何假设。除非特别说明，我们展示的代码应该在每个 C++ 实现上工作，并已在多台机器和操作系统上进行了测试。

编译、链接和运行 C++ 程序的细节因系统而异。此外，大多数系统为你提供多种编译器和工具的选择。解释众多且经常变化的工具集超出了本书的范围。我们可能会将此类信息添加到 PPP 支持网站（§0.4）。

如果你在使用流行但相当复杂的 IDE（集成开发环境）时遇到困难，我们建议你尝试从命令行工作；它出乎意料地简单。例如，以下是在 Linux 系统上使用 GNU C++ 编译器编译、链接和执行由两个源文件 my_file1.cpp 和 my_file2.cpp 组成的简单程序所需的完整命令集：

```
c++ -o my_program my_file1.cpp my_file2.cpp
./my_program
```

是的，真的只需要这些。

另一种入门方式是使用构建系统，例如 CMake（§0.4）。然而，最好在有经验的人可以指导那些初步步骤时再走这条路。





### 0.3.2 保证

除在说明错误时外，本书中的代码是类型安全的（对象仅按其定义使用）。我们遵循 _C++ 核心指南_ 的规则来简化编程并消除常见错误。您可以在网上找到核心指南 [CG]，当需要保证符合性时，可使用规则检查器。

我们不建议您在初学者阶段深入研究此内容，但可以放心的是，本书中展示的推荐风格和技术都有工业界支持。一旦您熟悉 C++ 并理解潜在错误（例如在第 16 章之后），我们建议您阅读 CG 的介绍，并尝试其中一个 CG 检查器，看看它们如何在错误进入运行代码之前将其消除。

### 0.3.3 C++ 简史

我于 1979 年底开始设计和实现 C++，大约六个月后支持了第一个用户。最初的特性包括带有构造函数和析构函数的类（§8.4.2，§15.5）以及函数参数声明（§3.5.2）。最初，该语言被称为 _带类的 C_，但为了避免与 C 混淆，于 1984 年更名为 C++。

C++ 的基本理念是结合 C 高效利用硬件的能力（例如，设备驱动程序、内存管理器和进程调度器）[K&R] 与 Simula 组织代码的设施（尤其是类和派生类）[Simula]。我需要这一点来构建一个分布式 Unix 项目。如果我成功了，它可能成为第一个 Unix 集群，但 C++ 的开发“分散”了我的注意力。

1985 年，第一个 C++ 编译器和基础库的实现商业化发布。我编写了其中的大部分内容及其大部分文档。第一本关于 C++ 的书，_C++ 程序设计语言_（TC++PL）同时出版。随后，该语言支持了所谓的数据抽象和面向对象编程（§12.3，§12.5）。此外，它对泛型编程（§21.1.2）的支持较为薄弱。

在 1980 年代末，我致力于异常（§4.6）和模板（第 18 章）的设计。模板旨在支持沿 Alex Stepanov 工作思路的 _泛型编程_ [AS,2009]。

1989 年，几家大公司决定我们需要一个 C++ 的 ISO 标准。我与 Margaret Ellis 合著了一本书，它成为 C++ 标准化的基础文档“The ARM” [ARM]。第一个 ISO 标准于 1998 年由 20 个国家批准，称为 C++98。十年来，C++98 支持了 C++ 使用的大幅增长，并为其进一步演进提供了大量宝贵反馈。除了语言之外，标准还规定了一个广泛的标准库。在 C++98 中，最重要的标准库组件是 STL，它提供迭代器（§19.3.2）、容器（如 `vector`（§3.6）和 `map`（§20.2））以及算法（§21）。

C++11 是一次重大升级，增加了改进的编译时计算设施（§3.3.1）、lambda 表达式（§13.3.3，§21.2.3）以及对并发的正式支持。并发从 C++ 早期就已使用，但这个有趣且重要的主题超出了本书的范围。最终，请参见 [AW2019]。C++11 标准库添加了许多有用的组件，尤其是随机数生成（§4.7.5）和资源管理指针（_独占指针_（§18.5.2）和 _共享指针_（§18.5.3））。

C++14 和 C++17 增加了许多有用特性，但未引入对显著新编程风格的支持。

C++20 [C++20] 是 C++ 的重大改进，其重要性约与 C++11 相当，并接近我 1994 年在 *C++ 的设计与演进* 中阐述的 C++ 理想 [DnE]。在众多扩展中，它增加了模块（§7.7.1）、概念（§18.1.3）、协程（超出本书范围）和范围（§20.7）。

数十年来的这些变化一直是演进式的，高度关注向后兼容性。我仍有 1980 年代的小程序可以在今天运行。当旧代码无法编译或无法正确工作时，原因通常是操作系统或第三方库的变化。这种稳定性被维护使用数十年软件的组织视为一大特性。

要更深入地讨论 C++ 的设计和演进，请参见 *C++ 的设计与演进* [DnE] 和我的三篇 *编程史* 论文 [HOPL-2] [HOPL-3] [HOPL-4]。不过，这些并非为初学者编写。

## 0.4 PPP 支持

本书中的所有代码均为 ISO 标准 C++。要开始编译和运行示例，请在代码开头添加两行：

```
import std;
using namespace std;
```

这将使用可用的标准库。

不幸的是，标准不保证对容器（例如标准 `vector`）进行范围检查，大多数实现默认也不强制执行。通常，必须通过不同编译器之间不同的选项来启用强制执行。我们认为范围检查对于简化学习和减少挫败感至关重要。因此，我们提供了一个模块 `PPP.support`，它提供了一个带有下标保证范围检查的 C++ 标准库版本（参见 `www.stroustrup.com/programming.html`）。因此，不要直接使用模块 `std`，而要使用：

```
#include "PPP.h"
```

我们还为那些无法使用模块支持良好的编译器的人提供了与 “PPP.h” 类似的 “PPPheaders.h” 版本。它提供的 C++ 标准库比 “PPP.h” 少，编译速度也会更慢。

除了范围检查之外，`PPP_support` 还提供了一个方便的 `error()` 函数和一个简化的标准随机数设施接口，许多学生过去发现这很有用。我们强烈建议始终使用 `PPP.h`。

有些人评论说，我们为 PPP1 和 PPP2 使用支持头文件，“使用非标准头文件不是真正的 C++。” 好吧，这是因为这些头文件的内容是 100% 的 ISO C++，并且不会改变正确程序的含义。我们认为，我们的 PPP 支持能够很好地帮助您避免不可移植代码和意外行为非常重要。此外，编写使支持良好且高效代码更容易的库是 C++ 的主要用途之一。`PPP_support` 只是一个简单的示例。

如果您无法下载支持 PPP 的文件，或者在编译它们时遇到困难，请直接使用标准库，但尽量弄清楚如何启用范围检查。所有主要的 C++ 实现都有相关选项，但并不总是容易找到和启用。对于所有启动问题，最好向有经验的人寻求建议。

此外，当您进入第 10 章并需要运行图形和 GUI 代码时，您需要安装 Qt/GUI 系统以及专为本书设计的接口库。请参见 _显示系统_ 和 www.stroustrup.com/programming.html。

### 0.4.1 Web 资源

网上关于 C++ 的材料数量惊人，包括文本和视频。不幸的是，质量参差不齐，许多面向高级用户，许多已过时。因此，请谨慎使用，并保持健康的怀疑态度。

本书的支持网站是 www.stroustrup.com/programming.html。在那里，您可以找到

- PPP_support 模块源代码（§0.4）。
- PPP.h 和 PPPheaders.h 头文件（§0.4）。
- 一些 PPP 支持安装指南。
- 一些代码示例。
- 勘误表。
- 来自 PPP2（《使用 C++ 进行编程：原理与实践》第二版）[PPP2] 的章节，这些章节从印刷版中删除，以节省篇幅，并且因为替代来源已可用。这些章节可在 www.stroustrup.com/programming.html 上找到，并在 PPP3 文本中像这样引用：PPP2.Ch22 或 PPP2.§22.1.2。

其他 Web 资源：

- 我的网站 www.stroustrup.com 包含大量与 C++ 相关的材料。
- C++ 基金会的网站 www.isocpp.org 有各种有用且有趣的信息，大部分关于标准化，但也包括一系列文章和新闻。
- 我推荐 cppreference.com 作为在线参考。我自己每天都使用它来查找语言和标准库的晦涩细节。我不建议将其用作教程。
- 主要的 C++ 实现者，如 Clang、GCC 和 Microsoft，提供其产品的良好版本的免费下载（www.stroustrup.com/compilers.html）。所有都有强制执行下标范围检查的选项。
- 有几个网站提供（免费）在线 C++ 编译，例如，编译器探索器 https://godbolt.org。这些易于使用，对于测试小示例以及查看不同编译器和不同版本的编译器如何处理源代码非常有用。
- 关于如何使用现代 C++ 的指导，请参见 C++ 核心指南：C++ 核心指南 (https://github.com/isocpp/CppCoreGuidelines) [CG] 及其小型支持库 (https://github.com/microsoft/GSL)。除在说明错误时外，本书中使用 CG。
- 对于第 10 章到第 14 章，我们使用 Qt 作为图形和 GUI 代码的基础：www.qt.io。





## 0.5 作者简介

你可能会合理地问：“你凭什么认为自己能帮助我学习编程？”以下是一段现成的简介：

Bjarne Stroustrup 是 C++ 的设计者和最初实现者，也是《C++ 程序设计语言》（第 4 版）、《C++ 之旅》（第 3 版）、《使用 C++ 进行编程：原理与实践》（第 3 版）以及许多流行和学术出版物的作者。他是纽约市哥伦比亚大学计算机科学教授。Stroustrup 博士是美国国家工程院院士，以及 IEEE、ACM 和 CHM 会士。他获得了 2018 年查尔斯·斯塔克·德雷珀奖、IEEE 计算机学会 2018 年计算机先驱奖和 2017 年 IET 法拉第奖章。在加入哥伦比亚大学之前，他是德克萨斯 A&M 大学的杰出大学教授，以及摩根士丹利的技术院士和董事总经理。他大部分最重要的工作是在贝尔实验室完成的。他的研究兴趣包括分布式系统、设计、编程技术、软件开发工具和编程语言。为了使 C++ 成为现实世界软件开发稳定且最新的基础，他在 ISO C++ 标准化工作中担任领军人物已有 30 多年。他拥有奥胡斯大学的数学硕士学位，在那里他是计算机科学系的荣誉教授，以及剑桥大学的计算机科学博士学位，在那里他是丘吉尔学院的荣誉院士。他是马德里卡洛斯三世大学的荣誉博士。www.stroustrup.com。

换句话说，我拥有严肃的工业和学术经验。

我使用本书的早期版本教过成千上万的大一大学生，其中许多人一生中从未写过一行代码。除此之外，我教过各个层次的人，从本科生到资深开发人员和科学家。我目前在哥伦比亚大学教授大四本科生和研究生。

我确实有工作之外的生活。我已婚，有两个孩子和五个孙辈。我读很多书，包括历史、科幻、犯罪和时事。我喜欢大多数类型的音乐，包括古典、经典摇滚、蓝调和乡村音乐。和朋友一起吃好食物是必不可少的，我喜欢游览世界各地有趣的地方。为了能享受美食，我跑步。

有关更多传记信息，请参见 www.stroustrup.com/bio.html。

## 0.6 参考文献

本节除了列出本章中提到的出版物外，还包括您可能会发现有帮助的出版物。

- [ARM] M. Ellis 和 B. Stroustrup: 带注释的 C++ 参考手册 Addison Wesley. 1990. ISBN 0-201-51459-1.
- [AS,2009] Alexander Stepanov 和 Paul McJones: 编程原理. Addison-Wesley. 2009. ISBN 978-0-321-63537-2.
- [AW,2019] Anthony Williams: C++ 并发编程实战：实用多线程（第 2 版）. Manning Publishing. 2019. ISBN 978-1617294693.
- [BS,2022] B. Stroustrup: _C++ 之旅（第 3 版）_. Addison-Wesley, 2022. ISBN 978-0136816485.
- [CG] B. Stroustrup 和 H. Sutter: _C++ 核心指南_. https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md.
- [C++20] Richard Smith（编辑）: _C++ 标准_. ISO/IEC 14882:2020.
- [DnE] B. Stroustrup: _C++ 的设计与演化_. Addison-Wesley, 1994. ISBN 0201543303.
- [HOPL-2] B. Stroustrup: _C++ 的历史：1979–1991_. ACM 编程语言历史会议（HOPL-2）论文集. ACM Sigplan Notices. 第 28 卷，第 3 期. 1993.
- [HOPL-3] B. Stroustrup: _在现实世界中和为现实世界演进语言：C++ 1991-2006_. ACM HOPL-III. 2007 年 6 月.
- [HOPL-4] B. Stroustrup: _在拥挤和变化的世界中蓬勃发展：C++ 2006-2020_. ACM/SIGPLAN 编程语言历史会议，HOPL-IV. 2021 年 6 月.
- [K&R] Brian W. Kernighan 和 Dennis M. Ritchie: _C 程序设计语言_. Prentice-Hall, 1978. ISBN 978-0131101360.
- [Simula] Graham Birtwistle, Ole-Johan Dahl, Bjørn Myrhaug, 和 Kristen Nygaard: _SIMULA BEGIN_. Studentlitteratur, 1979. ISBN 91-44-06212-5.
- [TC++PL] B. Stroustrup: _C++ 程序设计语言（第 4 版）_. Addison-Wesley, 2013. ISBN 0321563840.

## 后记

每个章节都提供一段简短的“后记”，试图对本章所呈现的信息提供一些视角。我们这样做是意识到这些信息可能——而且常常是——令人生畏的，只有在做练习、阅读后续章节（这些章节应用了本章的理念）以及之后复习后才能完全理解。*别慌！* 放松；这是自然且预期的。你不会一天之内成为专家，但随着你逐章学习本书，你可以成为一名相当称职的程序员。在此过程中，你将遇到大量信息、许多示例和许多技巧，成千上万的程序员认为这些内容很有趣且很有乐趣。

## 第一部分
基础

第一部分介绍了编程的基本概念和技术，以及开始编写代码所需的 C++ 语言和库设施。这包括类型系统、算术运算、控制结构、错误处理，以及函数和用户定义类型的设计、实现和使用。

- 第 1 章：你好，世界！
- 第 2 章：对象、类型和值
- 第 3 章：计算
- 第 4 章：错误！
- 第 5 章：编写程序
- 第 6 章：完成程序
- 第 7 章：技术细节：函数等
- 第 8 章：技术细节：类等

此页故意留空

## 你好，世界！

> 编程是通过编写程序来学习的。
> - Brian Kernighan

在这里，我们展示一个实际能做点事的最简单 C++ 程序。编写此程序的目的是

- 让您尝试您的编程环境
- 让您初步了解如何让计算机为您做事

因此，我们介绍了程序的概念，使用编译器将程序从人类可读形式转换为机器指令的想法，最后执行这些机器指令。

- §1.1 程序
- §1.2 经典的第一个程序
- §1.3 编译
- §1.4 链接
- §1.5 编程环境

### 1.1 程序

要让计算机做某事，你（或其他人）必须精确地——以极其详细的方式——告诉它要做什么。这种对“要做什么”的描述称为 _程序_，而 _编程_ 是编写和测试此类程序的活动。

从某种意义上说，我们都编程过。毕竟，我们给出过要完成的任务的描述，例如“如何开车去最近的电影院”、“如何找到楼上的浴室”和“如何在微波炉里加热一顿饭”。此类描述与程序之间的区别在于精确程度：人类倾向于通过使用常识来弥补指令不足，但计算机不会。例如，“在走廊里向右转，上楼梯，它就在你左边”可能是描述如何去楼上浴室的一个不错的描述。然而，当你看那些简单的指令时，你会发现语法草率，指令不完整。人类很容易补偿。例如，假设你坐在桌子旁，询问去浴室的路。你不需要被告知要从椅子上起来才能到达走廊，以某种方式绕过（而不是穿过或爬过）桌子，不要踩到猫，等等。你也不需要被告知不要带上刀叉，或者要记得打开灯以便看到楼梯。进入浴室前打开门，这可能也是你不需要被告知的事情。

相比之下，计算机是 _真的_ 很笨。它们必须对所有事情进行精确和详细的描述。再考虑一下“在走廊里向右转，上楼梯，它就在你左边。”走廊在哪里？什么是走廊？“向右转”是什么？哪些楼梯？我怎么上楼梯？（一次一步？两步？沿着扶手滑上去？）我左边是什么？什么时候它会在我的左边？为了能够为计算机精确地描述“事物”，我们需要一种具有特定语法的精确定义语言（英语对此而言结构过于松散）以及针对我们想要执行的操作类型的明确定义词汇。这种语言称为 _编程语言_，而 C++ 是一种为各种编程任务设计的编程语言。当计算机能够根据简单的指令执行复杂任务时，这是因为有人通过提供程序教会了它这样做。

如果你想了解有关计算机、程序和编程的更多哲学细节，请参见 PPP2.Ch1 和 PPP2.Ch22。在这里，我们从一个非常简单的程序以及你需要让它运行的工具和技术开始。

### 1.2 经典的第一个程序

以下是经典第一个程序的一个版本。它在屏幕上写出“Hello, World！”：

```
// This program outputs the message "Hello, World!" to the monitor

import std;          // gain access to the C++ standard library

int main()           // C++ programs start by executing the function main
{
    std::cout << "Hello, World!\n";   // output "Hello, World!"
    return 0;
}
```




把这段文本看作是我们给计算机执行的一组指令，就像我们会给厨师一份食谱让他遵循，或者像我们组装新玩具时遵循的一组说明一样。让我们来讨论一下这个程序的每一行是做什么的，从这一行开始

```cpp
std::cout << "Hello, World!\n"; // output "Hello, World!"
```

这一行才是实际产生输出的行。它打印字符 Hello, World! 后跟一个换行；也就是说，在写出 Hello, World! 之后，光标将被放置在下一行的开头。光标是一个闪烁的小字符或线条，显示你可以输入下一个字符的位置。

在 C++ 中，字符串字面量由双引号 (") 分隔；也就是说，"Hello, World!" 是一串字符。\n 是一个特殊字符，表示换行。名称 cout 指的是标准输出流。使用输出运算符 << 将字符 "放入 cout" 中，它们将出现在屏幕上。名称 cout 读作 "see-out"，是 "character output stream" 的缩写。你会发现缩写在编程中非常常见。当然，第一次看到缩写并需要记住它时，它可能有点麻烦，但一旦你开始反复使用缩写，它们就会变得司空见惯，并且对于保持程序文本简短和易于管理至关重要。

std::cout 中的 std:: 表示 cout 位于我们通过 import std; 使其可访问的标准库中。

行末

```cpp
// output "Hello, World!"
```

是一条注释。行中写在标记 //（即字符 /，称为 "slash"，两次）之后的任何内容都是注释。注释会被编译器忽略，是为阅读代码的程序员编写的。在这里，我们使用注释来告诉你该行开头实际做了什么。

注释是用来描述程序意图做什么的，并且通常提供对人类有用但无法直接在代码中表达的信息。最可能从你代码中的注释中受益的人就是你自己——当你下周或明年回到那段代码，并且已经忘记当初为什么那样写代码时。所以，请好好记录你的程序。在 §4.7.2.1 和 §6.6.4 中，我们将讨论什么是好的注释。

程序是为两类读者编写的。当然，我们编写代码是为了让计算机执行。然而，我们花费大量时间阅读和修改代码。因此，程序员也是程序的另一类读者。所以，编写代码也是一种人与人之间的沟通形式。事实上，将我们代码的人类读者视为主要受众是有道理的：如果他们（我们）觉得代码不够容易理解，那么代码不太可能变得正确。所以，请不要忘记：代码是用来阅读的——尽你所能让它易于阅读。

程序的第一行是一个典型的注释；它只是告诉人类读者程序应该做什么：

```cpp
// This program outputs the message "Hello, World!" to the monitor
```

这样的注释很有用，因为代码本身说明了程序做什么，而不是我们本意要它做什么。此外，我们通常可以比在代码中向计算机详细表达它更简洁地向人类解释（大致）程序应该做什么。通常，这样的注释是我们编写的程序的第一部分。除此之外，它提醒我们正在尝试做什么。

下一行

```cpp
import std;
```

是一个模块导入语句。它指示计算机使名为 std 的模块中的设施可用（“导入”）。这是一个标准模块，使 C++ 标准库中的所有设施都可用。我们会在讲解过程中说明其内容。对于这个程序，std 的重要性在于我们使标准 C++ 流 I/O 设施可用。在这里，我们只使用标准输出流 cout 及其输出运算符 <<。

计算机如何知道从哪里开始执行程序？它会查找名为 main 的函数，并开始执行它找到的指令。以下是我们 "Hello, World!" 程序中的 main 函数：

```cpp
int main() // C++ programs start by executing the function main
{
    std::cout << "Hello, World!\n"; // output "Hello, World!"
    return 0;
}
```

### 1.2 经典的第一个程序

每个 C++ 程序都必须有一个名为 main 的函数来告诉它从哪里开始执行。函数基本上是一组命名的指令序列，计算机按编写顺序执行。函数有四个部分：

- 返回类型，这里是 int（意为“整数”），它指定函数会向请求执行它的人返回什么样的结果（如果有的话）。单词 int 是 C++ 中的保留字（关键字），因此 int 不能用作其他任何东西的名称。
- 名称，这里是 main。
- 括号括起来的参数列表（参见 §7.2 和 §7.4），这里是 (); 在这种情况下，参数列表为空。
- 花括号 { } 括起来的函数体，它列出了函数要执行的操作（称为语句）。

因此，最小的 C++ 程序只是

```cpp
int main() { }
```

不过，这没什么用，因为它什么也不做。我们 "Hello, World!" 程序的 main()（“主函数”）在其函数体中有两条语句：

```cpp
std::cout << "Hello, World!\n"; // output "Hello, World!"
return 0;
```

首先，它会在屏幕上写出 Hello, World!，然后会向调用它的人返回一个值 0（零）。由于 main() 是由“系统”调用的，我们不会使用那个返回值。但是，在某些系统（尤其是 Unix/Linux）上，它可以用来检查程序是否成功。main() 返回零（0）表示程序已成功终止。

C++ 程序中指定一个操作的部分称为语句。

### 1.3 Compilation

C++ 是一种编译语言。这意味着要让程序运行，你必须首先将其从人类可读的形式翻译成机器可以“理解”的形式。这种翻译是由一个称为编译器的程序完成的。你阅读和编写的内容称为源代码或程序文本，而计算机执行的内容称为目标代码或机器代码。通常，C++ 源代码文件的后缀为 .cpp（例如，hello_world.cpp），目标代码文件的后缀为 .obj（Windows 上）或 .o（Linux）。因此，单词 code 本身是歧义的，可能会引起混淆；只有在其含义显而易见时才谨慎使用。除非另有说明，我们使用 code 来表示“源代码”甚至“除注释外的源代码”，因为注释确实只是为我们人类编写的，编译器在生成目标代码时看不到注释。

![](img/6af7720f6819df1efc73b9c641320024_33_0.png)

编译器读取你的源代码，并试图理解你写的内容。它会检查你的程序在语法上是否正确，每个单词是否有定义的含义，以及是否有任何在不实际执行程序的情况下就能检测出来的明显错误。你会发现编译器对语法非常挑剔。遗漏程序中的任何细节，例如导入模块文件、分号或花括号，都会导致错误。同样，编译器对拼写错误绝对零容忍。让我们通过一系列示例来说明这一点，每个示例都有一个微小的错误。每个错误都是我们经常犯的一种错误的示例：

```cpp
int main()
{
    std::cout << "Hello, World!\n";
    return 0;
}
```

我们没有向编译器提供任何内容来解释 std::cout 是什么，因此编译器会报错。要纠正这一点，让我们添加导入：

```cpp
import std;
int main()
{
    cout << "Hello, World!\n";
    return 0;
}
```

编译器再次报错：我们使标准库可用，但忘记告诉编译器在 std 中查找 cout。编译器还反对这个：

```cpp
import std;
int main()
{
    std::cout << "Hello, World!\n";
    return 0;
}
```


我们没有用双引号终止字符串。编译器也反对这一点：

```cpp
import std;
integer main()
{
    std::cout << "Hello, World!\n";
    return 0;
}
```

C++中使用缩写int而不是单词integer。编译器不喜欢这一点：

```cpp
import std;
int main()
{
    std::cout << "Hello, World!\n";
    return 0;
}
```

我们使用了<（小于运算符）而不是<<（输出运算符）。另一个错误：

```cpp
import std;
int main()
{
    std::cout << "Hello, World!\n";
    return 0;
}
```

我们使用单引号而不是双引号来界定字符串。最后，编译器对此报错：

```cpp
import std;
int main()
{
    std::cout << "Hello, World!\n"
    return 0;
}
```

我们忘记在输出语句后加分号。请注意，许多C++语句都以分号（;）终止。编译器需要这些分号来知道一条语句在哪里结束，下一条语句在哪里开始。没有真正简短、完全正确且非技术性的方式来总结在哪里需要分号。目前，请照搬我们的使用模式，可以总结为：“在每个不以右花括号（}）结尾的表达式后加上分号。”

最后，让我们尝试一下出乎意料能行的东西：

```cpp
import std;
int main()
{
    std::cout << "Hello, World!\n";
}
```

出于历史原因，我们可以省略main中的return语句（仅限main），这就像我们写了return 0；并在main函数体的末尾以指示成功完成。

为什么我们要花两页宝贵的篇幅和你宝贵的几分钟时间，来展示一个简单程序中琐碎错误的示例？为了说明这一点：你——和所有程序员一样——将花费大量时间在程序源代码中查找错误。大多数时候，我们查看的都是有错误的文本。毕竟，如果我们确信某段代码是正确的，我们就会去看其他代码或休息一下。早期那些杰出的计算机程序员发现自己会犯错，并且必须花费大量时间来查找错误，这对他们来说是一个巨大的惊喜。对大多数编程新手来说，这仍然是一个惊喜。

编程时，你有时会被编译器惹恼。有时它似乎在抱怨不重要的细节（例如缺少分号）或你认为“显然正确”的事情。然而，编译器通常是正确的：当它给出错误消息并拒绝从你的源代码生成目标代码时，你的程序有些不太对劲，也就是说，你所写内容的含义并未被C++标准精确定义。

编译器没有常识（它不是人类）并且对细节非常挑剔。既然它没有常识，你就不会希望它试图猜测你对某个“看起来没问题”但不符合C++定义的东西的意思。如果它这样做了，并且它的猜测与你的不同，你最终可能会花费大量时间去弄清楚为什么程序没有做你以为你告诉它要做的事情。归根结底，编译器使我们免于许多自找的麻烦。它使我们免于比它造成的更多问题。所以，请记住：编译器是你的朋友；可能，编译器是你编程时最好的朋友。

### 1.4 链接

程序通常由几个独立的部分组成，这些部分通常由不同的人开发。例如，“Hello, World！”程序由我们编写的部分加上C++标准库的部分组成。这些独立的部分（有时称为模块或翻译单元）必须被编译，生成的目标代码文件必须链接在一起以形成可执行程序。将这些部分链接在一起的程序（不出所料）称为链接器。

![](img/6af7720f6819df1efc73b9c641320024_35_0.png)

链接器的输出称为可执行文件，在Windows上其名称通常带有.exe后缀。请注意，目标代码和可执行文件在不同系统之间不可移植。例如，当你为Windows机器编译时，你会得到Windows目标代码，它无法在Linux机器上运行。

库只是一些代码——通常由他人编写——我们通过在导入的模块中找到的声明来访问它。例如：

![](img/6af7720f6819df1efc73b9c641320024_36_0.png)

声明是指定一段代码如何使用的程序语句；我们将在稍后详细探讨声明（§3.5.2，§7.2）。编译器发现的错误称为编译时错误，链接器发现的错误称为链接时错误，直到程序运行时才发现的错误称为运行时错误或逻辑错误。通常，编译时错误比链接时错误更容易理解和修复，链接时错误通常比运行时错误更容易找到和修复。在§4中，我们将更详细地讨论错误及其处理方式。

### 1.5 编程环境

要进行编程，我们使用一种编程语言。我们还使用编译器将源代码翻译成目标代码，并使用链接器将目标代码链接成可执行程序。此外，我们还使用一些程序将源代码文本输入计算机并对其进行编辑。这些只是构成你程序员工具箱或“编程开发环境”的第一个也是最关键的工具。

如果你像许多专业程序员一样从命令行窗口工作，你将不得不自己发出编译和链接命令（§0.3.1）。如果你改为使用IDE（“交互式开发环境”或“集成开发环境”），许多专业程序员也这样做，只需单击正确的按钮即可完成工作。

IDE通常包含一个带有有用功能的编辑器，例如颜色编码，以帮助区分注释、关键字和程序源代码的其他部分，此外还有其他设施来帮助你调试代码、编译它并运行它。调试是在程序中查找错误并删除它们的活动；你在学习过程中会听到很多关于它的内容。程序中的错误通常被称为bug，因此有了“调试”这个术语。之所以将错误称为“bug”，是因为在一个非常早期的系统中，一个程序失败是因为一只昆虫进入了计算机。p. 22，§2.2.2.2。

使用本书时，你可以使用任何提供最新且符合标准的C++实现的系统。我们所说的大部分内容对于所有C++实现都成立，代码将在任何地方运行。在我们的工作中，我们使用几种不同的实现。

## 练习

迄今为止，我们已经讨论了编程、代码和工具（例如编译器）。现在你必须让一个程序运行起来。这是本书的一个关键点，也是学习编程的重要一步。这是你开始培养实践技能和良好编程习惯的地方。本章的练习旨在让你熟悉你的软件开发环境。一旦你让“Hello, World！”程序运行起来，你作为程序员就跨过了第一个重要里程碑。

练习的目的是建立或加强你的实践编程技能，并让你获得使用编程环境工具的经验。通常，练习是对单个程序的一系列修改，将其从完全琐碎的东西“成长”为可能成为真实程序有用部分的东西。传统的练习集旨在测试你的主动性、聪明才智或创造力。相比之下，练习很少需要你的创造力。通常，顺序至关重要，每个单独的步骤都应该简单（甚至琐碎）。请不要试图聪明地跳过步骤；平均而言，这会拖慢你的速度，甚至让你困惑。

你可能认为你理解了所读的一切以及导师或教师告诉你的一切，但重复和练习对于培养编程技能是必要的。在这方面，编程就像体育、音乐、舞蹈或任何基于技能的手工艺。想象一下，人们试图在没有定期练习的情况下在这些领域中竞争。你知道他们的表现会有多好。持续练习——对专业人士来说意味着终身持续练习——是培养和保持高水平实践技能的唯一方法。

所以，无论你多么想跳过，永远不要跳过练习；它们对学习过程至关重要。只需从第一步开始并继续，在进行过程中测试每个步骤以确保你做得正确。

如果你不理解所使用的语法的每一个细节，不要惊慌，也不要害怕向教师或朋友寻求帮助。继续前进，完成所有练习和许多练习题，一切都会在适当的时候变得清晰。

那么，这是你的第一个练习：

- [1] 弄清楚如何在你的机器上编译和运行程序。这可能是一个向以前做过的人寻求帮助的好时机。

- [2] 如果你使用IDE，设置一个名为`hello_world`的空控制台C++项目。否则，如果你计划使用命令行，打开一个命令窗口，弄清楚如何使用编辑器输入代码，并参阅§0.3.1。

- [3] 按照下面的指定输入`hello_world.cpp`，将其保存在你的练习目录（文件夹）中，并将其包含在你的`hello_world`项目中。

```
import std;
int main() // C++ programs start by executing the function main
{
    std::cout << "Hello, World!"; // output "Hello, World!"
}
```

如果你没有支持模块std的最新C++实现怎么办？那么，使用一种自C语言早期就行之有效的不那么优雅且效率较低的技术：如§7.7.2中所述，#include一个头文件：

```
#include<iostream>
int main() // C++ programs start by executing the function main
{
    std::cout << "Hello, World!"; // output "Hello, World!"
}
```

- [4] 编译并运行“Hello, World！”程序。IDE会有一个编译并运行按钮。即使是像“Hello, World！”这样简单的东西，在第一次尝试使用新编程语言或新编程环境时，也很少能一次编译并运行成功。





找到问题并修复它！向更有经验的人寻求帮助是明智的，但请务必理解所展示的内容，以便在继续之前能够完全独立完成。

[5] 到现在为止，你可能已经遇到过一些错误并不得不纠正它们。现在是时候更好地了解编译器的错误检测和错误报告设施了！尝试§1.3中的八个程序，看看你的编程环境会如何反应。想想你在输入程序时可能犯的至少五个其他错误（例如，输入单词时开启大写锁定键，或输入逗号而不是分号），并逐一尝试，看看当你尝试编译和运行这些版本时会发生什么。

## 复习

这些复习问题的基本理念是让你有机会检查自己是否注意到了并理解了本章的关键点。你可能需要回到文本中查找答案来回答问题；这很正常，也是预期之中的。你可能需要重新阅读整个章节；这也是正常且预期的。但是，如果你需要重新阅读整个章节，或者对每个复习问题都有困难，你应该考虑你的学习方式是否有效。你阅读得太快了吗？你是否遵循了一些“尝试一下”的建议？你是否应该和朋友一起学习，以便讨论文本中的解释问题？

- [1] “Hello, World!”程序的目的是什么？
- [2] 列出函数的四个部分。
- [3] 列出每个 C++ 程序中都必须出现的一个函数。
- [4] 在“Hello, World!”程序中，return 0; 这一行的目的是什么？
- [5] 编译器的目的是什么？
- [6] import 语句的目的是什么？
- [7] #include 指令的目的是什么？
- [8] 在 C++ 中，文件名末尾的 .cpp 后缀表示什么？
- [9] 链接器为你的程序做什么？
- [10] 源文件和目标文件有什么区别？
- [11] 什么是可执行文件？
- [12] 什么是 IDE，它为你做什么？
- [13] 如何运行已编译的程序？
- [14] 什么是注释？
- [15] 基础训练的目的是什么？
- [16] 如果你理解了教科书中的所有内容，为什么仍然需要练习？

大多数复习问题在出现它们的章节中都有明确的答案。但是，我们偶尔会包含一些问题，以提醒你其他章节中的相关信息，有时甚至涉及本书之外的世界。我们认为这是公平的；编写优秀软件并思考其影响所涉及的内容，远比单个章节或书籍所能容纳的要多。

## 术语

这些术语介绍了编程和 C++ 的基本词汇。如果你想理解人们关于编程话题的表述，并能清晰表达自己的想法，你应该知道每个术语的含义。

| // | 可执行文件 | main() | << |
|---|---|---|---|
| 函数 | 目标代码 | C++ | 头文件 |
| 输出 | 注释 | IDE | 程序 |
| 编译器 | import | 源代码 | 编译期 |
| 错误 | 库 | 语句 | cout |
| 链接器 | 模块 | #include | std |
| 命令行 | bug | 调试 | |

你不妨逐渐用自己的话编写一个术语表。你可以通过为每个章节重复下面的练习 5 来做到这一点。

## 练习

我们将基础训练与习题分开列出；在尝试习题之前，请务必先完成本章的基础训练。这样做可以节省你的时间。

- [1] 修改程序以输出两行
  你好，编程！
  我们开始吧！

- [2] 在所学知识的基础上，编写一个程序，列出计算机寻找楼上浴室的指令（在 §1.1 中讨论过）。你能想到人们会默认但计算机不会默认的更多步骤吗？将它们添加到你的列表中。这是“像计算机一样思考”的一个良好开端。警告：对大多数人来说，“去浴室”是一个完全足够的指令。对于没有房子或浴室经验的人（想象一个石器时代的人，不知怎么被带到了你的餐厅）来说，所需的指令列表可能非常长。请不要超过一页。为了读者的利益，你可以添加你想象的房子布局的简短描述。

- [3] 写一段描述，说明如何从你的宿舍房间、公寓、房子等的前门走到教室门口（假设你正在上学；如果不是，请选择另一个目标）。让朋友尝试按照指令操作，并在过程中添加改进建议。为了保持友谊，在把指令给朋友之前，最好自己先“实地测试”这些指令。

- [4] 找一本好的食谱。阅读烘焙蓝莓松饼的说明（如果你所在的国家“蓝莓松饼”是一种陌生的异国菜肴，请改用更熟悉的菜肴）。请注意，在稍加帮助和指导下，世界上大多数人都能烤出美味的蓝莓松饼。这不被视为高级或困难的精细烹饪。然而，对于作者来说，本书中很少有练习像这一个那么困难。稍加练习，你能做到的事情令人惊叹。
  - 重写这些说明，使每个单独的动作都在自己的编号段落中。仔细列出每个步骤中使用的所有食材和所有厨房用具。注意关键细节，例如所需的烤箱温度、预热烤箱、松饼模的准备、计时烹饪的方法，以及从烤箱中取出松饼时保护双手的必要性。
  - 从烹饪新手的角度考虑这些说明（如果你不是新手，请找一位不会做饭的朋友帮忙）。填补书的作者（几乎肯定是经验丰富的厨师）因为显而易见而省略的步骤。
  - 建立所用术语的术语表。（什么是松饼模？预热有什么作用？你所说的“烤箱”是什么意思？）
  - 现在烤一些松饼，享受你的成果。

- [5] 为“术语”中的每个术语写一个定义。首先尝试不查看章节就能否完成（不太可能），然后浏览章节以找到定义。你可能会发现你的第一次尝试与书中的版本之间的差异很有趣。你可以查阅一些合适的在线术语表，例如 www.stroustrup.com/glossary.html。在查阅之前先写出自己的定义，可以加强你通过阅读所获得的学习效果。如果你需要重新阅读某个部分来形成定义，那也有助于你理解。请随意使用自己的话来撰写定义，并使定义尽可能详细。通常，主定义后的示例会很有帮助。你可以将定义存储在文件中，以便以后从后续章节的“术语”部分中添加内容。

## 后记

“Hello, World!”程序有什么重要之处？它的目的是让我们熟悉编程的基本工具。每当我们接触新工具时，都倾向于做一个极其简单的示例，例如“Hello, World!”。这样，我们将学习分为两部分：首先用一个简单的程序学习工具的基础知识，然后再学习更复杂的程序，而不会被工具分散注意力。同时学习工具和语言远比先学一个再学另一个要困难得多。通过将复杂任务分解为一系列小的（且更易管理的）步骤来简化学习的方法，不仅限于编程和计算机。这种方法在生活的大多数领域都很常见且有用，尤其是涉及某些实践技能的领域。

## 对象、类型和值

> 机遇垂青于有准备的头脑。
> – 路易·巴斯德

本章介绍了在程序中存储和使用数据的基础知识。为此，我们首先专注于从键盘读取数据。在确立对象、类型、值和变量的基本概念后，我们介绍了几个运算符，并给出了 char、int、double 和 string 类型变量的许多使用示例。

- §2.1 输入
- §2.2 变量
- §2.3 输入和类型
- §2.4 运算和运算符
- §2.5 赋值和初始化
- 示例：检测重复单词；复合赋值运算符；示例：查找重复单词
- §2.6 名称
- §2.7 类型和对象
- §2.8 类型安全
- §2.9 转换
- §2.10 类型推导：auto





### 2.1 输入

"Hello, World!" 程序只是向屏幕写入内容。它产生输出。它不读取任何内容；它不从用户那里获取输入。这相当乏味。真正的程序倾向于根据我们给它们的输入产生结果，而不是每次执行时都做完全相同的事情。

要读取某物，我们需要一个读取的目标；也就是说，我们需要在计算机内存中有一个地方来放置读取的内容。我们称这样的“地方”为对象。对象是带有类型的内存区域，该类型指定可以放入其中什么样的信息。名为对象的称为变量。例如，字符串被放入字符串变量，整数被放入 int 变量。你可以将对象视为一个“盒子”，你可以将对象类型的值放入其中：

![](img/6af7720f6819df1efc73b9c641320024_42_0.png)

这将表示一个名为 age、类型为 int 且包含整数值 42 的对象。使用字符串变量，我们可以从输入读取一个字符串并再次将其写出，如下所示：

```
// read and write a first name
#include "PPP.h"

int main()
{
    cout << "Please enter your first name (followed by 'enter'):\n";
    string first_name;        // first_name is a variable of type string
    cin >> first_name;        // read characters into first_name
    cout << "Hello, " << first_name << "!\n";
}
```

#include 和 main() 来自第 1 章，很熟悉。由于 #include 或等效的直接 import 使用对我们所有程序都是必需的，我们将在演示中省略它以避免分心。同样，我们有时会展示只有放在 main() 或其他某个函数中才能工作的代码，如下所示：

```
cout << "Please enter your first name (followed by 'enter'):\n";
```

我们假设你能想出如何将此类代码放入完整程序中进行测试。

main() 的第一行只是写出一条消息，鼓励用户输入名。此类消息通常称为提示符，因为它提示用户采取行动。接下来的几行定义一个名为 first_name 的 string 类型变量，从键盘读取输入到该变量，并写出问候语。让我们逐行查看这三行：

```
string first_name; // if first_name is a variable of type string
```

这为保存一串字符预留了一块内存区域，并将其命名为 first_name：

![](img/6af7720f6819df1efc73b9c641320024_43_0.png)

将新名称引入程序并为变量预留内存的语句称为 *定义*。

下一行从输入（键盘）读取字符到该变量：

```
cin >> first_name; // read characters into first_name
```

名称 `cin` 指的是标准库中定义的标准输入流（发音为“see-in”，意为“字符输入”）。`>>` 运算符（“从...获取”）的第二个操作数指定输入的去向。因此，如果我们输入某个名，例如 `Nicholas`，后跟一个换行符，字符串“Nicholas”将成为 `first_name` 的值：

![](img/6af7720f6819df1efc73b9c641320024_43_1.png)

换行符是引起机器注意所必需的。在输入换行符（按下 Enter 键）之前，计算机只是收集字符。这种“延迟”让你在按下 Enter 之前有机会改变主意，擦除一些字符并用其他字符替换它们。换行符不会成为存储在内存中的字符串的一部分。

将输入字符串放入 `first_name` 后，我们可以使用它：

```
cout << "Hello, " << first_name << "!\n";
```

这在屏幕上打印 `Hello,`，后跟 `Nicholas`（`first_name` 的值），后跟 `!` 和一个换行符（`\n`）：

*你好，尼古拉斯！*

如果我们喜欢重复和额外敲击，我们本可以改为编写三条独立的语句：

```
cout << "Hello, ";
cout << first_name;
cout << "!\n";
```

然而，我们是漠不关心的打字员，并且——更重要的是——强烈讨厌不必要的重复（因为重复会提供出错的机会），因此我们将这三个输出操作合并为一条语句。

请注意我们在“Hello，”周围使用引号，但不用于 `first_name`。当我们想要一个字符串常量时，我们使用引号。当我们不加引号时，我们引用带有名称的某物的值。考虑：

```
cout << "first_name" << " is " << first_name;
```

在这里，“first_name”给我们十个字符 `first_name`，而普通的 `first_name` 给我们变量 `first_name` 的值，在此例中为 `Nicholas`。因此，我们得到

*first_name 是 Nicholas*

### 2.2 变量

基本上，如果不像上面示例中那样将数据存储在内存中，我们就无法用计算机做任何有趣的事情。我们存储数据的“地方”称为对象。要访问对象，我们需要一个名称。名为对象的称为变量，并具有一个特定类型（例如 int 或 string），该类型决定可以放入对象中什么（例如，123 可以放入 int，"Hello, World!" 可以放入 string）以及可以应用哪些操作（例如，我们可以使用 * 运算符相乘 int，并使用 <= 运算符比较字符串）。我们放入变量中的数据项称为值。定义变量的语句（不出所料）称为定义，定义可以（并且通常应该）提供一个初始值。考虑：

```
string name = "Annemarie";
int number_of_steps = 39;
```

= 后面的值称为初始化器。

你可以这样可视化这些变量：

| int: | string: |
|---|---|
| number_of_steps: 39 | name: Annemarie |

你不能将错误类型的值放入变量：

```
string name2 = 39; // error: 39 isn't a string
int number_of_steps = "Annemarie"; // error: "Annemarie" is not an int
```

编译器会记住每个变量的类型，并确保你按照其定义中指定的类型使用它。

C++ 提供了相当多的类型。你可以在网上找到完整列表（例如，cppreference.com）。但是，你可以只使用其中五种来编写完全不错的程序：

```
int number_of_steps = 39; // int for integers
double flying_time = 3.5; // double for floating-point numbers
char decimal_point = '.'; // char for individual characters
string name = "Annemarie"; // string for character strings
bool tax_on_pay = true; // bool for logical variables
```

double 这个名称的原因是历史性的：double 是“双精度浮点数”的缩写。浮点数是计算机对实数数学概念的近似。

请注意，这些类型中的每一种都有其自身特有的字面量样式：

- 39 // int：一个整数
- 3.5 // double：一个浮点数
- '.' // char：一个用单引号括起来的单个字符
- "Annemarie" // string：一个由双引号分隔的字符序列
- true // bool：true 或 false

也就是说，一串数字（例如 1234、2 或 976）表示一个整数，单引号中的单个字符（例如 '1'、'@' 或 'x'）表示一个字符，带小数点的一串数字（例如 1.234、0.12 或 .98）表示一个浮点值，而用双引号括起来的一串字符（例如 "1234"、"Howdy!" 或 "Annemarie"）表示一个字符串。

### 2.3 输入和类型

输入操作 >>（“从...获取”）对类型敏感；也就是说，它根据你读入的变量的类型进行读取。例如：

```
int main()    // read name and age
{
    cout << "Please enter your first name and age\n";
    string first_name = "???";    // string variable ("???" indicates "don't know the name")
    int age = -1;                 // integer variable (-1 means "don't know the age")
    cin >> first_name >> age;     // read a string followed by an integer
    cout << "Hello, " << first_name << " (age " << age << ")\n";
}
```

因此，如果你输入 Carlos 22，>> 运算符将把 Carlos 读入 first_name，把 22 读入 age，并产生以下输出：

你好，Carlos（年龄 22）

为什么它不会把（全部的）Carlos 22 读入 first_name？因为，按照惯例，字符串的读取由所谓的空白字符终止，即空格、换行符和制表符。否则，>> 默认会忽略空白字符。例如，你可以在要读取的数字前添加任意多个空格，>> 只会跳过它们并读取数字。

正如我们可以在单个输出语句中写入多个值一样，我们可以在单个输入语句中读取多个值。请注意，<< 与 >> 一样，也对类型敏感，因此我们可以输出 int 变量 age、字符串变量 first_name 以及字符串常量 "Hello, "、"(age " 和 "in"。

如果你输入 22 Carlos，你会看到一些在你思考之前可能令人惊讶的东西。错误的输入 22 Carlos 将输出

你好，22（年龄 -1）

22 将被读入 first_name，毕竟 22 是一串字符，并且由空白字符终止。另一方面，Carlos 不是整数，因此不会被读取。输出将是 22 和 age 的初始值 -1。为什么？你没有成功地将值读入它，因此它保留其初始值。

使用 >> 读取的字符串（默认情况下）由空白字符终止；也就是说，它读取一个单词。但是，有时我们想读取多个单词。当然，有很多方法可以做到这一点。例如，我们可以这样读取由两个单词组成的名：

```
int main()
{
    cout << "Please enter your first and second names\n";
    string first;
    string second;
    cin >> first >> second;    // read two strings
    cout << "Hello, " << first << " " << second << "\n";
}
```

我们只是使用了两次 >>，每个名一次。当我们想将名写入输出时，必须在它们之间插入一个空格。





注意用于输入目标的两个字符串（first 和 second）没有初始化器。默认情况下，字符串被初始化为空字符串，即 ""。

### 试试看
让“姓名和年龄”示例运行起来。然后，修改它以以月数输出年龄：以年读取输入，并乘以（使用 * 运算符）12。将年龄读入 double 类型，以便允许那些对自己五岁半而不是仅仅五岁感到非常自豪的儿童。

### 2.4 运算和运算符

除了指定变量可以存储什么值之外，变量的类型还决定了我们可以对其应用哪些操作以及它们的含义。例如：

```
int age = -1;
cin >> age;         // >> reads an integer into age

string name;
cin >> name;        // >> reads a string into name

int a2 = age+2;     // + adds integers
string n2 = name + " Jr. ";  // + concatenates strings

int a3 = age-2;     // - subtracts integers
string n3 = name - " Jr. ";  // error: isn't defined for strings
```

这里所说的“错误”是指编译器会拒绝尝试对字符串进行减法的程序。编译器确切知道哪些操作可以应用于每个变量，因此可以防止许多错误。然而，编译器不知道哪些操作对你来说对哪些值有意义，因此它会很高兴接受合法的操作，即使其结果在你看来可能很荒谬。例如：

age = -100;
对你来说，年龄不能为负数（为什么？）可能显而易见，但没有人告诉编译器，因此它会为该定义生成代码。

以下是一些常见且有用类型的有用运算符表：

| operation | bool | char | int | double | string |
|---|---|---|---|---|---|
| 赋值 | = | = | = | = | = |
| 加法 | | | + | + | |
| 连接 | | | | | + |
| 减法 | | | - | - | |
| 乘法 | | | * | * | |
| 除法 | | | / | / | |
| 取余（模） | | | % | | |
| 自增 1 | | | ++ | ++ | |
| 自减 1 | | | -- | -- | |
| 增量 n | | | += n | += n | |
| 添加到末尾 | | | | | += |
| 减量 n | | | -= n | -= n | |
| 乘并赋值 | | | *= | *= | |
| 除并赋值 | | | /= | /= | |
| 取余并赋值 | | | %= | | |
| 从 s 读入 x | s >> x | s >> x | s >> x | s >> x | s >> x |
| 将 x 写入 s | s << x | s << x | s << x | s << x | s << x |
| 等于 | == | == | == | == | == |
| 不等于 | != | != | != | != | != |
| 大于 | > | > | > | > | > |
| 大于或等于 | >= | >= | >= | >= | >= |
| 小于 | < | < | < | < | < |
| 小于或等于 | <= | <= | <= | <= | <= |

空白方格表示该操作对该类型不可用直接使用（尽管可能有间接使用该操作的方法；参见 §2.9）。

我们将在后面解释这些操作以及更多内容。这里的关键点是有很多有用的运算符，并且它们的含义对于相似类型往往是相同的。

让我们尝试一个涉及浮点数的示例：

```
int main() // simple program to exercise operators
{
    cout << "Please enter a floating-point value: ";
    double n = 0;
    cin >> n;
    cout << "n == " << n
    << "\nn+1 == " << n+1
    << " three times n == " << 3*n
    << " twice n == " << n+n
    << " n squared == " << n*n
    << " half of n == " << n/2
    << " square root of n == " << sqrt(n)
    << '\n';
}
```

显然，常见的算术运算具有我们从小学就熟知的常见记法和含义。例外情况是，等号的记法是 ==，而不是仅 =。普通 = 用于赋值。当然，我们可能想对浮点数做的并非所有事情（例如求平方根）都可以作为运算符使用。许多操作表示为命名函数。在此例中，我们使用标准库中的 sqrt() 来获取 n 的平方根：sqrt(n)。这种记法在数学中很常见。我们将在后面使用函数，并在 §3.5 和 §7.4 中详细讨论它们。

### 试试看
让这个小程序运行起来。然后，修改它以读取 `int` 而不是 `double`。此外，“练习”其他一些操作，例如取模运算符 %。请注意，对于 `int` 类型，/ 是整数除法，% 是取余（模），因此 5/2 等于 2（而不是 2.5 或 3），而 5%2 等于 1。整数 /、* 和 % 的定义保证，对于两个正整数 a 和 b，有 a/b * b + a%b == a。

字符串的运算符较少，但有大量命名操作（PPP2.Ch23）。然而，它们拥有的运算符可以按惯例使用。例如：

```cpp
int main()     // read first and second name
{
    cout << "Please enter your first and second names\n";
    string first;
    string second;
    cin >> first >> second;     // read two strings
    string name = first + " " + second;     // concatenate strings
    cout << "Hello, " << name << "\n";
}
```

对于字符串，+ 表示连接；也就是说，当 s1 和 s2 为字符串时，s1+s2 是一个字符串，其中 s1 的字符后跟 s2 的字符。例如，如果 s1 的值为 "Hello"，s2 的值为 "World"，则 s1+s2 的值将为 "HelloWorld"。字符串比较特别有用：

```cpp
int main()     // read and compare names
{
    cout << "Please enter two names\n";
    string first;
    string second;
    cin >> first >> second;     // read two strings

    if (first == second)
        cout << "that's the same name twice\n";
    if (first < second)
        cout << "first is " << "alphabetically before " << second << "\n";
    if (first > second)
        cout << "first is " << "alphabetically after " << second << "\n";
}
```

在此，我们使用了 if 语句，它将在 §3.4.1.1 中详细解释，用于根据条件选择操作。

### 2.5 赋值和初始化

从许多方面来看，最有趣的运算符是赋值，表示为 =。它给变量赋予一个新值。例如：

```
int a = 3; // a starts out with the value 3
a = 4; // a gets the value 4 (becomes 4)
int b = a; // b starts out with a copy of a's value (that is, 4)
b = a+5; // b gets the value a+5 (that is, 9)
a = a+7; // a gets the value a+7 (that is, 11)
```

最后那个赋值值得注意。首先，它清楚地表明 = 不表示等于——显然，a 不等于 a+7。它表示赋值，即将新值放入变量中。对于 a=a+7 所做的操作如下：

- [1] 首先，获取 a 的值；即整数 4。
- [2] 接下来，将 7 加到该 4 上，得到整数 11。
- [3] 最后，将该 11 放入 a 中。

我们也可以使用字符串来说明赋值：

```
string a = "alpha"; // a starts out with the value "alpha"
a = "beta"; // a gets the value "beta" (becomes "beta")
string b = a; // b starts out with a copy of a's value (that is, "beta")
b = a+"gamma"; // b gets the value a+"gamma" (that is, "betagamma")
a = a+"delta"; // a gets the value a+"delta" (that is, "betadelta")
```

我们使用“初始值为”和“获得”来区分两个相似但在逻辑上不同的操作：

- 初始化：给变量赋予其初始值。
- 赋值：给变量赋予一个新值。

从逻辑上讲，赋值和初始化是不同的。原则上，初始化总是发现变量是空的。另一方面，赋值（原则上）必须在放入新值之前清除变量中的旧值。你可以将变量视为一种小盒子，将值视为你放入其中的具体事物，例如一枚硬币。在初始化之前，盒子是空的，但初始化后它总是持有一枚硬币，因此要放入一枚新硬币，你（即赋值运算符）首先必须移除旧硬币（“销毁旧值”）。在计算机内存中事情并不完全如此字面化，但这并不是思考正在发生的事情的糟糕方式。

### 2.5.1 示例：检测重复单词

当我们想要将新值放入对象时，需要赋值。仔细想一下，显而易见，当你多次执行某事时，赋值最有用。当我们想要用不同的值再次做某事时，需要赋值。让我们看看一个小程序，它检测单词序列中相邻的重复单词。此类代码是大多数语法检查器的一部分：

```
int main()
{
    string previous; // previous word; initialized to ""
    string current; // current word
    while (cin>>current) { // read a stream of words
        if (previous == current) // check if the word is the same as last
            cout << "repeated word: " << current << "\n";
        previous = current;
    }
}
```

这个程序不是最有帮助的，因为它没有告诉你重复单词在文本中出现的位置，但暂时可以用。我们将从以下内容开始逐行查看此程序：

```
string current; // current word
```

默认情况下，字符串被初始化为空字符串，因此我们不需要显式初始化它。我们使用以下内容将单词读入 current：

```
while (cin>>current)
```

这种结构称为 while 语句，本身很有趣，我们将在 §3.4.2.1 中进一步探讨它。while 表示，只要输入操作 cin>>current 成功，后面的语句（cin>>current）就会重复执行，而只要标准输入上有字符可读，cin>>current 就会成功。请记住，对于字符串，>> 读取由空白分隔的单词。你通过向程序提供一个结束输入字符（通常称为文件结束符）来终止此循环。在 Windows 机器上，这是 Ctrl+Z（同时按下 Control 和 Z），然后按 Enter（回车）。在 Linux 机器上，这是 Ctrl+D（同时按下 Control 和 D）。

因此，我们所做的是将单词读入 current，然后将其与之前的单词（存储在 previous 中）进行比较。如果它们相同，我们就说明：



if (previous == current) // check if the word is the same as last
cout << "repeated word: " << current << '\n';

然后我们需要为下一个单词做好再次执行此操作的准备。我们通过将当前单词复制到 previous 来实现这一点：

```
previous = current;
```

只要我们能开始，这就能处理所有情况。对于第一个单词（没有可比较的 previous 单词）我们该怎么办？这个问题通过 previous 的定义来解决：

```
string previous; // previous word; initialized to ""
```

空字符串不是单词。因此，第一次执行 while 语句时，测试

```
if (previous == current)
```

失败（正如我们所期望的那样）。

理解程序流程的一种方法是“扮演计算机”，即逐行跟踪程序，执行其指定的操作。只需在一张纸上画出方框，并将它们的值写入其中。按照程序指定的方式更改存储的值。

**尝试一下**
亲自使用一张纸执行此程序。使用输入 The cat cat jumped。即使是经验丰富的程序员也会使用这种技术来可视化小段代码的操作，这些代码以某种方式似乎并不完全明显。

**尝试一下**
让“重复单词检测程序”运行起来。用句子 She she laughed “he he he!” because what he did did not look very very good good 来测试它。有多少个重复单词？为什么？这里使用的单词定义是什么？重复单词的定义是什么？（例如，She she 算重复吗？）

#### 2.5.2 复合赋值运算符

递增变量（即向其加 1）在程序中非常常见，因此 C++ 为其提供了特殊语法。例如：

```
++counter
```

表示

```
counter = counter + 1
```

基于变量当前值更改其值的其他常见方式有很多。例如，我们可能希望向其加 7、减去 9，或将其乘以 2。C++ 也直接支持此类操作。例如：

```
a += 7; // means a = a+7
b -= 9; // means b = b-9
c *= 2; // means c = c*2
```

一般来说，对于任何二元运算符 oper，a oper= b 表示 a = a oper b。作为开端，该规则为我们提供了运算符 +=、-=、*=、/= 和 %=。这提供了一种令人愉悦的紧凑表示法，直接反映了我们的想法。例如，在许多应用领域中，== 和 /= 被称为“缩放”。

#### 2.5.3 示例：查找重复单词

考虑上面检测重复相邻单词的示例。我们可以通过给出重复单词在序列中的位置来改进它。该想法的一个简单变体只是计算单词并输出重复单词的计数：

```
int main()
{
    int number_of_words = 0;
    string previous;     // previous word; initialized to ""
    string current;
    while (cin>>current) {
        ++number_of_words;     // increase word count
        if (previous == current)
            cout << "word number " << number_of_words << " repeated: " << current << '\n';
        previous = current;
    }
}
```

我们将单词计数器从 0 开始。每次看到一个单词，我们就递增该计数器：

```
++number_of_words;
```

这样，第一个单词变为编号 1，下一个变为编号 2，依此类推。我们也可以通过以下方式完成同样的事情：

```
number_of_words += 1;
```

甚至

```
number_of_words = number_of_words+1;
```

但 ++number_of_words 更短，并直接表达了递增的概念。

注意此程序与 §2.5.1 中的程序有多么相似。显然，我们只是取了 §2.5.1 中的程序并稍作修改以服务于我们的新目的。这是一种非常常见的技术：当我们需要解决问题时，我们会寻找类似的问题，并对该问题的解决方案进行适当修改来使用。除非真的不得已，否则不要从头开始。使用程序的先前版本作为修改基础通常可以节省大量时间，并且我们可以从原始程序中投入的大量努力中受益。

### 2.6 名称

我们为变量命名，以便记住它们并从程序的其他部分引用它们。在 C++ 中，什么可以是名称？在 C++ 程序中，名称以字母开头，且仅包含字母、数字和下划线。例如：

- x
- number_of_elements
- Fourier_transform
- z2
- Polygon

以下不是名称：

```
2x          // a name must start with a letter
time@to@market  // @ is not a letter, digit, or underscore
Start menu     // space is not a letter, digit, or underscore
```

当我们说“不是名称”时，我们的意思是 C++ 编译器不会将其作为名称接受。如果你阅读系统代码或机器生成的代码，可能会看到以下划线开头的名称，例如 __foo。永远不要自己编写这些名称；此类名称保留给实现和系统实体。通过避免以下划线开头，你永远不会发现你的名称与实现生成的某个名称冲突。

名称区分大小写；即，大写和小写字母是不同的，因此 x 和 X 是不同的名称。

这个小程序至少有四个错误：

```
import std;
int Main() {
    STRING s = "Goodbye, cruel world!";
    cOut << S << '\n';
}
```

通常定义仅在字符大小写上不同的名称不是个好主意，例如 one 和 One；这不会让编译器困惑，但很容易让程序员困惑。

> **尝试一下**
> 编译“Goodbye, cruel world!”程序并检查错误消息。编译器找到了所有错误吗？它指出了什么问题？编译器是否困惑并诊断出超过四个错误？逐个删除错误，从词法上第一个开始，看看错误消息如何变化（并改进）。

C++ 语言将许多名称保留为关键字，例如 if、else、class、int 和 module。你可以在网上找到完整列表（例如，cppreference.com）。你不能使用这些名称来命名变量、类型、函数等。例如：

```
int if = 7;    // error: if is a keyword
```

你可以使用标准库中的设施名称，例如 string，作为你自己的变量，但你不应该。如果你将来想使用标准库，重用如此常见的名称会造成麻烦：

```
int string = 7;    // this will lead to trouble
```

为变量、函数、类型等选择名称时，请选择有意义的名称；即，选择有助于人们理解你程序的名称。即使是你自己，如果在程序中到处都是像 x1、x2、s3 和 p7 这样“易于输入”的名称，也会难以理解程序应该做什么。缩写和首字母缩略词可能会让人困惑，因此请谨慎使用。这些首字母缩略词在我们编写时显而易见，但我们预计你至少会对其中一个感到困惑：

```
mtbf TLA myw NBV
```

我们预计几个月后，我们也会对至少一个感到困惑。

短名称，例如 x 和 i，在按惯例使用时是有意义的；即，x 应该是局部变量或参数（参见 §3.5 和 §7.4），而 i 应该是循环索引（§3.4.2.3）。

不要使用过长的名称；它们难以输入，会使行太长而无法在屏幕上显示，并且难以快速阅读。这些可能没问题：

```
partial_sum element_count stable_partition
```

这些可能太长了：

```
the_number_of_elements remaining_free_slots_in_symbol_table
```

我们的“内部风格”是使用下划线分隔标识符中的单词，例如 element_count，而不是诸如 elementCount 和 ElementCount 之类的替代方案。我们从不使用全大写字母的名称，例如 ALL_CAPITAL_LETTERS，因为这通常保留给宏（PPP2,§27.8），我们避免使用宏。我们为定义的类型使用首字母大写，例如 Square 和 Graph。C++ 语言和标准库不使用首字母大写风格，因此是 int 而不是 Int，string 而不是 String。因此，我们的约定有助于最大限度地减少我们的类型与标准类型之间的混淆。

避免使用容易误输入、误读或混淆的名称。例如：

```
Name names namesName foo 100 fl f1 fl fi
```

字符 0（零）、o（小写 O）、O（大写 o）、1（一）、I（大写 i）和 l（小写 L）特别容易引起麻烦。

### 2.7 类型和对象

类型概念是 C++ 和大多数其他编程语言的核心。让我们更仔细、更技术性地看一下类型：

- 类型定义一组可能的值和一组操作（针对对象）。
- 对象是保存给定类型值的一些内存。
- 值是根据类型解释的内存中的一组位。
- 变量是命名对象。
- 声明是为对象赋予名称和类型的语句。
- 定义是为对象分配内存的声明。

非正式地，我们将对象视为一个可以放入给定类型值的盒子。int 盒子可以容纳整数，例如 7、42 和 –399。string 盒子可以容纳字符串值，例如


“互操作性”、“运算符: +--/%”和“老麦克唐纳有一个农场”。从图形上看，我们可以这样理解：

| 声明 | 表示 |
| :--- | :--- |
| `int a = 7;` | `a: 7` |
| `int b = 9;` | `b: 9` |
| `char c = 'a';` | `c: a` |
| `double x = 1.2;` | `x: 1.2` |
| `string s1 = "Hello, World!";` | `s1: 13 | Hello, World!` |
| `string s2 = "1.2";` | `s2: 3 | 1.2` |

字符串的表示比 int 稍微复杂一些，因为字符串会跟踪它所持有的字符数量。请注意，double 存储的是数字，而 string 存储的是字符。例如，x 存储数字 1.2，而 s2 存储三个字符 '1'、'.' 和 '2'。字符和字符串字面量的引号不会被存储。

每个 int 的大小都相同；也就是说，编译器为每个 int 预留相同的固定内存量。在典型的计算机或手机上，该量为 4 字节（32 位）。同样，布尔型、字符型和双精度型也是固定大小。通常，计算机为布尔型或字符型使用 1 字节（8 位），为双精度型使用 8 字节。请注意，不同类型的对象占用的空间不同。特别是，char 占用的空间比 int 少，而 string 与 double、int 和 char 的不同之处在于，不同的字符串可以占用不同的空间。

内存中比特的含义完全取决于用于访问它的类型。可以这样想：计算机内存并不了解我们的类型；它只是内存。只有当我们决定如何解释该内存时，内存中的比特才有意义。这与我们每天使用数字时的做法类似。12.5 是什么意思？我们不知道。它可能是 $12.5、12.5 厘米或 12.5 加仑。只有当我们提供单位时，12.5 这个表示法才有意义。

例如，当作 int 来看时表示整数值 120 的同一组内存比特，当作 char 来看时就是字符 'x'。如果当作 string 来看，那就完全说不通，如果我们尝试使用它，还会变成运行时错误。我们可以像下面这样从图形上说明这一点，使用 1 和 0 来表示内存中比特的值：

![](img/6af7720f6819df1efc73b9c641320024_55_0.png)

这是内存区域（一个字）的比特设置，可以读作 int（120）或 char（'x'，仅查看最右侧 8 位）。比特是计算机内存的一个单位，可以保存值 0 或 1。

### 2.8 类型安全

每个对象在定义时都会被赋予一个类型，且该类型永不改变。当程序（或程序的一部分）中的所有对象仅按照其类型的规则使用时，该程序就是类型安全的。完全类型安全是该语言的理想状态和通用规则。不幸的是，C++ 编译器无法自行保证对任意代码的完全类型安全，因此我们必须避免不安全的技术。也就是说，我们必须遵守一些编码规则以实现类型安全。有强制执行此类规则的方法，但从历史上看，此类规则被认为过于严格，并且没有得到一致执行。考虑到较旧版本的 C++（早于最近的 ISO C++ 标准）以及从 C 语言采用的技术，这是不可避免的，因此并不不合理。但是，当使用现代 C++ 和现代分析工具时，大多数 C++ 用例都可以验证类型安全。理想状态是永不使用在程序开始执行之前无法证明其类型安全的语言特性：静态类型安全。除了用于说明不安全技术的代码（例如，§16.1.1）这一明显例外外，本书中的代码遵循 C++ Core Guidelines [CG]，并已验证为类型安全。

在编写可靠代码时，类型安全的理想状态至关重要。这就是为什么我们在书中这么早就花时间讨论它。请注意陷阱并避免它们。如果不这样做，你将面临很多沮丧，你的代码将包含许多晦涩的错误。

```cpp
For example, using an uninitialized variable is not type-safe:
int main()
{
    double x;        // If we "forget" to initialize: the value of x is undefined
    double y = x;    // If the value of y is undefined
    double z = 2.0 * x; // If the meaning of + and the value of z are undefined
}
```

请务必初始化你的变量！实现可以轻松强制执行此规则，但不幸的是，它们通常默认不这样做。幸运的是，string 和 vector 等类型除外，因为默认初始化是有保证的（§2.5、§7.2.3、§8.4.2）。找出如何启用警告（通常是 -Wall 编译器选项）并遵守它们。这样做将为你节省大量麻烦。

现代 C++ 实现还附带重要的静态分析工具，使我们能够防止更微妙的问题。专业人士广泛使用此类工具，如果你成为或希望成为一名专业人士，你也会使用它们，但在这个学习初期，只需遵循本书中使用的规则和风格即可。

### 2.9 转换

在 §2.4 中，我们看到不能直接相加 chars 或将 double 与 int 进行比较。但是，C++ 提供了间接的方法来做这两件事。在表达式中需要时，char 会转换为 int，int 会转换为 double。例如：

```cpp
char c = 'x';
int i1 = c;        // i1 gets the integer value of c
int i2 = c + 1000;   // i2 gets the integer value of c added to 1000
double d = i2 + 7.3; // d gets the floating-point value of i2 plus 7.3
```

在这里，它得到的值是 120，这是字符 'x' 在流行的 8 位字符集 ASCII 中的整数值。这是获取字符数字表示的一种简单方法。要得到 i2 的值，加法使用整数运算进行，结果为 1120。据说在加法之前 char 被提升为 int。

同样，当浮点值和整数值混合时，整数会被提升为浮点数以给出意料之中的结果。在这里，d 得到的值是 1127.3。

- 转换分为两种
  - 扩大转换：保留信息的转换，例如 char 到 int。
  - 缩小转换：可能丢失信息的转换，例如 int 到 char。

扩大转换将一个值转换为相等的值，或相等值的最佳近似。扩大转换通常对程序员有益，并简化了编写代码。

不幸的是，C++ 也允许隐式缩小转换。缩小是指将一个值转换为另一种不等于原始值的类型的值。

考虑 int 和 char。从 char 到 int 的转换没有缩小问题。但是，char 只能容纳非常小的整数值。通常，char 是 8 位字节，而 int 是 4 字节：

![](img/6af7720f6819df1efc73b9c641320024_57_0.png)

我们不能将 1000 这样的大数放入 char 中。此类转换被称为缩小转换，因为它们将一个值放入可能太小（“窄”）而无法容纳所有内容的对象中。不幸的是，大多数编译器默认会接受 double 到 int 和 int 到 char 这样的转换，尽管它们是缩小转换。为什么这可能是个问题？因为我们通常不会怀疑正在发生缩小（信息破坏）转换。考虑：

```cpp
double x = 2.7;
// ... lots of code ...
int y = x; // y becomes 2
```

在将 x 赋值给 y 之前，我们可能已经忘记了 x 是 double，或者 double 到 int 的转换会截断（始终向下舍入，向零方向），而不是使用常规的 4/5 舍入（四舍五入到最接近的整数）。发生的情况是明确定义的，但 y = x; 中没有任何东西提醒我们信息（.7）被丢弃了。

为了了解转换并理解为什么必须避免缩小转换，请进行实验。考虑这个程序，它展示了在你的机器上如何执行 double 到 int 的转换以及 int 到 char 的转换：

```cpp
int main()
{
    double d = 0;
    while (cin >> d) { // repeat the statements below as long as we type in numbers
        int i = d; // try to squeeze a floating-point value into an integer value
        char c = i; // try to squeeze an integer into a char
        cout << d // the original double
            << " i=" << i // double converted to int
            << " c=" << c // int value of char
            << " char(" << c << ")\n"; // the char
    }
}
```




> 试试看
> 
> 用各种输入运行此程序：
> 
> * 小值（例如，2 和 3）。
> * 大值（大于 127，大于 1000）。
> * 负值。
> * 56、89 和 126。
> * 非整数值（例如，56.9 和 56.2）。
> 
> 你会发现，许多输入在转换时会产生“不合理”的结果。基本上，我们试图将一加仑倒入一品脱的壶中（大约将 4 升倒入 500 毫升的杯子）。

为什么人们会接受窄化转换的问题？主要原因是历史：C++ 从其祖先语言 C 继承了窄化转换，因此从 C++ 第一天起，就存在大量依赖窄化转换的代码。此外，许多此类转换实际上不会造成问题，因为涉及的值碰巧在范围内，而且许多程序员反对“编译器告诉他们该做什么”。特别是，窄化转换的问题在小型程序中以及对有经验的程序员来说，通常是可以管理的。不过，它们可能是大型程序中错误的来源，也是新手程序员遇到问题的重要原因。幸运的是，编译器可以警告窄化转换——而且许多编译器确实会这样做。请遵循这些警告。

当我们确实需要窄化时，可以使用 narrow<T>(x) 来检查 x 是否可以在不丢失信息的情况下窄化为 T（§7.4.7）。当我们需要四舍五入时，可以使用 round_to_int(x)。两者均由 PPP_support 提供。

出于历史和实际原因，C++ 提供了四种初始化表示法。例如：

```
int x0 = 7.8; // narrows, some compilers warn
int x1 {7.8}; // error: {} doesn't narrow
int x2 = {7.8}; // error: {} doesn't narrow (the redundant = is allowed)
int x3 {7.8}; // narrows, some compilers warn
```

= 和 {} 表示法可以追溯到 C 语言的早期。当初始化仅仅是复制其初始化器时，我们使用 = 表示法；而对于更复杂的初始化，以及当我们希望获得针对窄化的编译时保护时，则使用 {} 和 ={} 表示法。

```
int x = 7;
double d = 7.7;
string s = "Hello, World\n";
vector v = {1, 2, 3, 5, 8}; // see §17.3
pair p {"Hello", 17}; // see §20.2.2
```

我们将 {} 初始化保留给少数几种非常特殊的情况（§17.3）。

### 2.10 类型推导：auto

你可能注意到定义中有一些重复。请考虑：

```
int x = 7;
double d = 7.7;
```

我们知道 7 是整数，7.7 是浮点数，编译器也知道。那么，我们为什么还要说 int 和 double 呢？嗯，除非我们想这样做，否则不必；我们可以让编译器从初始化器的类型推导出类型：

```
auto x = 7;     // x is an int (because 7 is)
auto d = 7.7;   // d is a double (because 7.7 is)
```

使用 auto 的这个版本与使用显式类型的版本完全相同。只有当类型从初始化器中显而易见且我们不希望进行任何转换时，我们才使用 auto。

当我们使用较长的类型名称（§18.5.2、§20.2.1）以及在泛型编程（§18.1.2）中时，auto 的表示便利性就变得显著。例如：

```
auto z = complex<double>{1,3,3,4};
auto p = make_unique<Pair<string,int>>("Harlem",10027); // if unique_ptr<Pair<string,int>> (§18.5.2)
auto b = list.begin(); // list.begin is a vector<int>::iterator (§19.3.2)
```

在此之前，请抵制滥用 auto 的诱惑。滥用 auto 会使代码变得晦涩，从而导致不愉快的意外。

## 练习

在练习的每个步骤之后，运行你的程序以确保它确实在做你期望它做的事情。记录你犯的错误列表，以便将来尽量避免这些错误。

- [1] 编写一个程序，根据用户输入生成一封简单的格式信。首先输入 §2.1 中的代码，提示用户输入其名，并输出 "你好，first_name"，其中 first_name 是用户输入的名。然后按以下方式修改代码：将提示更改为 "输入你想写信的人的姓名"，并将输出更改为 "亲爱的 first_name,"。不要忘记逗号。

- [2] 添加一两行引言，例如 "你好吗？我很好。我想你。" 请务必缩进第一行。添加几行你选择的内容——这是你的信。

- [3] 现在提示用户输入另一位朋友的姓名，并将其存储在 friend_name 中。在你的信中添加一行："你最近见到 friend_name 了吗？"

- [4] 提示用户输入收件人的年龄，并将其赋给 int 变量 age。让你的程序输出 "我听说你刚过完生日，你 age 岁了。" 如果 age 小于或等于 0 或大于或等于 110，则使用来自 PPP_support 的 simple_error() 调用 simple_error("你在开玩笑吧！")。

- [5] 在你的信中添加以下内容：
- 如果你的朋友未满 12 岁，写出 "明年你将 age+1 岁。" 如果你的朋友 17 岁，写出 "明年你将能够投票。" 如果你的朋友超过 70 岁，写出 "你退休了吗？"
- 检查你的程序，确保它对每种值都能做出适当响应。

- [6] 添加 "此致敬礼。"，后跟两个空行用于签名，然后是你的名字。

## 复习

- [1] 术语 `prompt` 是什么意思？

- [2] 你使用哪个运算符来读取变量？

- [3] 你可以使用哪些表示法来初始化对象？

- [4] 如果你希望用户为名为 `number` 的变量输入一个整数值，你可以编写哪两行代码来请求用户这样做并将值输入到你的程序中？

- [5] `in` 叫什么，它有什么作用？

- [6] 什么终止对字符串的输入？

- [7] 什么终止对整数的输入？

- [8] 你将如何将以下内容写成一行代码：

```
cout << "Hello, ";
cout << first_name;
cout << "!\n";
```

- [9] 什么是对象？

- [10] 什么是字面量？

- [11] 有哪几种字面量？

- [12] 什么是变量？

- [13] `char`、`int` 和 `double` 的典型大小是多少？

- [14] 我们使用什么度量单位来衡量内存中小型实体（如 `int` 和 `string`）的大小？

- [15] `=` 和 `==` 之间有什么区别？

- [16] 什么是定义？

- [17] 什么是初始化，它与赋值有何不同？

- [18] 什么是字符串连接，如何在 C++ 中实现它？

- [19] 可以对 `int` 应用哪些运算符？

- [20] 以下哪些是 C++ 中的合法名称？如果名称不合法，为什么？

| This_little_pig | This_1_is_fine | 2_For_1_special | 最新事物 |
|---|---|---|---|
| George@home | _this_is_ok | MineMineMine | number |
| correct? | stroustrup.com | $PATH | |

- [21] 举出五个合法但不应使用的名称示例，因为它们可能会引起混淆。

- [22] 选择名称有一些什么好的规则？

- [23] 什么是类型安全，为什么它很重要？

- [24] 为什么从 `double` 到 `int` 的转换可能是一件坏事？

- [25] 定义一条规则，以帮助判断从一种类型到另一种类型的转换是安全还是不安全。

- [26] 我们如何避免不希望的转换？

- [27] `auto` 有哪些用途？

## 术语

| 赋值 | 定义 | 操作 | cin |
|------------|------------|-----------|-----|
| 自增 | 运算符 | 连接 | 初始化 |
| 类型 | 转换 | 名称 | 类型安全 |
| 声明 | 窄化 | 值 | 自减 |
| 对象 | 变量 | 拓宽 | 截断 |
| int | double | string | auto |
| == | != | = | ++ |
| < | <= | > | >= |

## 习题

- [1] 如果你还没有这样做，请完成本章中的“试试看”练习。

- [2] 编写一个 C++ 程序，将英里转换为千米。你的程序应该有一个合理的提示，让用户输入英里数。提示：1 英里是 1.609 千米。

- [3] 编写一个什么也不做的程序，但声明一些合法和非法名称的变量（例如 int double = 0.），以便你可以看到编译器的反应。

- [4] 编写一个程序，提示用户输入两个整数值。将这些值存储在名为 val1 和 val2 的 int 变量中。编写你的程序来确定这些值的较小值、较大值、和、差、积和商，并将其报告给用户。

- [5] 修改上面的程序，要求用户输入浮点值，并将其存储在 double 变量中。为你选择的一些输入比较两个程序的输出。结果相同吗？应该相同吗？有什么区别？

- [6] 编写一个程序，提示用户输入三个整数值，然后按数字顺序输出这些值，用逗号分隔。因此，如果用户输入 10 4 6，输出应为 4, 6, 10。如果两个值相同，它们应仅按顺序排列在一起。因此，输入 4 5 4 应给出 4, 4, 5。

- [7] 做第 6 题，但使用三个字符串值。因此，如果用户输入 Steinbeck、Hemingway、Fitzgerald，输出应为 Fitzgerald, Hemingway, Steinbeck。

- [8] 编写一个程序来测试一个整数值，以确定它是奇数还是偶数。一如既往，确保你的输出清晰完整。换句话说，不要只输出 yes 或 no。你的输出应该能够独立存在，例如 "值 4 是偶数。" 提示：参见 §2.4 中的余数（模运算）运算符。

- [9] 编写一个程序，将拼写出来的数字（如 "zero" 和 "two"）转换为数字（如 0 和 2）。当用户输入一个数字时，程序应打印出相应的数字。对 0、1、2、3 和 4 执行此操作，如果用户输入不匹配的内容（例如 "stupid computer!"），则输出 "not a number I know"。

- [10] 编写一个程序，接受一个运算符后跟两个操作数并输出结果。例如：
  + 100 3.14
  + 4 5



将操作读入名为 operation 的字符串，并使用 if 语句来判断用户想要哪种操作，例如 if (operation == "+")。将操作数读入 double 类型的变量。为名为 +、-、/、*、plus、minus、mul 和 div 的操作实现此功能，它们具有显而易见的含义。

- [11] 编写一个程序，提示用户输入若干枚便士（1 分硬币）、镍币（5 分硬币）、一角硬币（10 分硬币）、25 分硬币、半美元硬币（50 分硬币）和一美元硬币（100 分硬币）。分别询问用户每种硬币的数量，例如，“你有多少枚便士？”然后你的程序应该输出类似如下内容：

```
You have 23 pennies.
You have 17 nickels.
You have 14 dimes.
You have 7 quarters.
You have 9 half dollars.
The value of all of your coins is 573 cents.
```

进行一些改进：如果只报告了一枚某种硬币，则使输出在语法上正确，例如，14 枚一角硬币和 1 枚一角硬币（而不是 1 dimes）。另外，以美元和美分报告总和，即 .73 而不是 573 美分。

## 后记

## 计算

> 如果不需要产生正确结果，我可以让它运行得任意快。——Gerald M. Weinberg

本章介绍计算的基础知识。具体而言，我们讨论如何从一组操作数（表达式）计算出一个值，如何在备选操作之间进行选择（选择），以及如何对一系列值重复执行计算（迭代）。我们还展示如何将特定的子计算单独命名和指定（函数）。我们的首要关注点是以能够产生正确且组织良好的程序的方式表达计算。为了帮助你进行更现实的计算，我们引入了 vector 类型来保存值的序列。

- §3.1 计算
- §3.2 目标与工具
- §3.3 表达式
- 常量表达式；运算符
- §3.4 语句
- 选择；迭代
- §3.5 函数
- 何必使用函数？；函数声明
- §3.6 vector
- 遍历 vector；扩展 vector；数值示例；文本示例
- §3.7 语言特性

### 3.1 计算

从某个角度来看，程序所做的一切都是计算；也就是说，它获取一些输入并产生一些输出。毕竟，我们称运行程序的硬件为“计算机”。只要我们对输入和输出的构成采取广义的看法，这种观点就是合理的：

![](img/6af7720f6819df1efc73b9c641320024_64_0.png)

输入可以来自键盘、鼠标、触摸屏、文件、其他输入设备、其他程序或程序的其他部分。“其他输入设备”是一个包含非常有趣的输入源的类别：音乐键盘、视频录像机、网络连接、温度传感器、图像传感器、电源等。

为了处理输入，程序通常包含一些数据，有时称为其数据结构或状态。例如，日历程序可能包含各国假日列表和你的约会列表。其中一些数据从一开始就是程序的一部分；其他数据则是在程序读取输入并从中收集有用信息的过程中构建起来的。例如，日历程序可能会根据你提供的输入来构建你的约会列表。对于日历程序，主要输入是查看你要求的月份和日期的请求（可能使用鼠标单击）以及你让它跟踪的约会（可能通过在键盘上输入信息）。输出是日历和约会的显示，以及日历程序在你的屏幕上编写的用于输入的按钮和提示。此外，日历可能会向你发送提醒，并与其他日历程序副本同步。

输入来自各种各样的来源。同样，输出可以发送到各种各样的目标。输出可以发送到屏幕、文件、网络连接、其他输出设备、其他程序以及程序的其他部分。输出设备的示例包括网络接口、音乐合成器、电动机、光发生器、加热器等。

从编程角度来看，最重要且最有趣的类别是“与另一个程序交互”和“与程序的其他部分交互”。本书的其余大部分内容可以被视为在讨论最后一类：如何将程序表达为一组协作的部分，以及它们如何共享和交换数据？这些是编程中的关键问题。我们可以在图形中说明这一点：

![](img/6af7720f6819df1efc73b9c641320024_64_1.png)

缩写 I/O 代表“输入/输出”。在这种情况下，一部分代码的输出是下一部分的输入。这样的“程序部分”共享的是存储在主内存、持久存储设备（例如磁盘）上的数据，或通过网络连接传输的数据。所谓“程序部分”，是指诸如从一组输入参数生成结果的函数（例如，从浮点数计算平方根）、对物理对象执行操作的函数（例如，在屏幕上绘制一条线的函数），或修改程序内某个表格的函数（例如，向客户表添加姓名的函数）等实体。

当我们说“输入”和“输出”时，通常是指进入和退出计算机的信息，但如你所见，我们也可以将这些术语用于给程序部分提供或由其产生的信息。传递给程序部分的输入通常称为参数，程序部分产生的输出通常称为结果。

计算简单来说就是基于某些输入产生某些输出的行为，例如使用计算（函数）square（参见 §3.5）从参数（输入）7 生成结果（输出）49。作为一个可能有帮助的冷知识，我们指出，直到 20 世纪 50 年代，计算机被定义为执行计算的人，例如会计、领航员或物理学家。今天，我们只是将大多数计算委托给各种形式的计算机，例如智能手机。

### 3.2 目标与工具

作为程序员，我们的工作是以如下方式表达计算：

- 正确地
- 简单地
- 高效地

请注意这些理想的顺序：如果程序给出错误的结果，那么它运行得有多快都无关紧要。同样，一个正确且高效的程序可能过于复杂，以至于必须被丢弃或完全重写以产生新版本（release）。请记住，有用的程序总会被修改以适应新需求、新硬件等。因此，程序——以及程序的任何部分——应尽可能简单地完成其任务。例如，假设你为当地学校的儿童编写了一个教授基本算术的完美程序，但其内部结构一团糟。你用什么语言与孩子们交流？英语？英语和西班牙语？如果我想在芬兰使用它呢？在科威特呢？你会如何更改与孩子交流所使用的（自然）语言？如果程序的内部结构一团糟，那么更改与用户交流所使用的自然语言这一在逻辑上简单（但在实践中几乎总是非常困难）的操作将变得不可逾越。

一旦我们开始为他人编写代码并接受相应的责任，正确性、简单性和效率方面的关注就成为我们的关注；我们所说的接受责任，是指当我们决定成为专业人士时。从实际角度来看，这意味着我们不能只是随意拼凑代码直到它看起来能运行；我们必须关注代码的结构。出人意料的是，对结构和“代码质量”的关注往往是让东西运行起来的最快方式。当编程做得好时，这些关注可以最大限度地减少编程中最令人沮丧的部分：调试；也就是说，开发过程中的良好程序结构可以最大限度地减少犯错的数量以及查找和删除此类错误所需的时间。





我们组织程序的主要工具——也是我们编程时组织思路的主要工具——是将一个大的计算分解为许多小的计算。这种技术有两种变体：

- 抽象：将我们不需要使用某个设施（“实现细节”）的细节隐藏在一个方便且通用的接口背后。例如，与其考虑如何排序电话簿的细节（关于如何排序已有厚书著述），我们不如直接调用C++标准库中的排序算法。我们只需要知道如何调用（call）该算法，就可以编写`sort(b)`，其中`b`指代电话簿；`sort()`是标准库排序算法的一个版本（§21.5）。另一个例子是我们使用计算机内存的方式。直接使用内存可能会非常混乱，因此我们通过带类型和名称的变量（§2.2）、标准库向量（§3.6）、映射（§20.2）等来访问它。

- 分而治之：这里我们将一个大问题分解为几个小问题。例如，如果我们需要构建一个字典，可以将这项工作分为三部分：读取数据、排序数据和输出数据。每个产生的问题都比原问题小得多。

这有什么帮助？毕竟，由部分组成的程序可能比将所有内容最优合并在一起的程序稍大一些。原因是我们不太擅长处理大问题。我们实际处理它们的方式——在编程和其他领域——是将它们分解为更小的问题，并不断将这些问题分解为更小的部分，直到得到足够简单以理解和解决的东西。从编程角度来看，你会发现，一个1000行程序的初稿中的错误数量远多于100行程序错误数量的十倍，因此我们尝试用少于100行的部分来组成1000行的程序。对于大型程序，比如10,000,000行，应用抽象和分而治之不仅是一种选择，而是一项基本要求。我们根本无法编写和维护大型单体程序。看待本书其余部分的一种方式是将其视为一长串需要分解为更小部分的问题示例，以及完成此任务所需的工具和技术。

当我们考虑划分程序时，必须始终考虑我们有哪些可用工具来表达各个部分及其通信。一个好的库，提供表达想法的有用设施，可以关键影响我们将功能分布到程序不同部分的方式。我们不能只是坐在那里“想象”如何最好地划分程序；我们必须考虑我们有哪些可用库来表达各个部分及其通信。虽然还早，但指出这一点为时不早：如果你可以使用现有库，例如C++标准库，你可以节省大量工作，不仅在编程方面，还包括测试和文档。`iostreams`使我们无需直接处理硬件的输入/输出端口。这是使用抽象划分程序的第一个示例。每个新章节都将提供更多示例。

请注意对结构和组织的强调：仅仅编写大量语句并不能获得好代码。我们为什么现在提到这一点？在这个阶段，你（或至少许多读者）对代码是什么知之甚少，而且要过几个月你才准备好编写其他人可以依赖其生命或生计的代码。我们提到这一点是为了帮助你把握学习的重点。很容易急于前进，专注于编程中具体且立即有用的部分（如本章其余部分所描述的），而忽视软件开发艺术中“较软”、更具概念性的部分。然而，优秀的程序员和系统设计师知道（往往是吃过苦头才学到的），结构问题处于优秀软件的核心，而忽视结构会导致昂贵的混乱局面。

没有结构，你（比喻地说）就在用泥砖建造。这可以做到，但你永远无法建到第十层（古典泥砖缺乏这种结构强度）。如果你有雄心建造一些相对持久或大型的东西，你应该在过程中关注代码结构和组织问题，而不是在失败后才回来学习它们。

### 3.3 表达式

程序中最基本的构建块是表达式。表达式从若干操作数计算出一个值。最简单的表达式只是一个字面量值，例如`10`、`'a'`、`3.14`或`"Norah"`。

变量名也是表达式。变量代表其名称所指的对象。请考虑：

```
int length = 20;    // a literal integer (used to initialize a variable)
int width = 40;
int area = length*width; // a multiplication
```

这里，字面量`20`和`40`用于初始化变量`length`和`width`。然后，`length`和`width`相乘；也就是说，我们将`length`和`width`中找到的值相乘。这里，`length`只是“名为`length`的对象中找到的值”的简写。还请考虑

```
length = 99; // assign 99 to length
```

在这里，作为赋值的左操作数，`length`表示“名为`length`的对象”，因此赋值表达式读作“将`99`放入名为`length`的对象中”。我们区分`length`在赋值或初始化左侧的用法（`length`的lvalue：“名为`length`的对象”）和`length`在赋值或初始化右侧的用法（`length`的rvalue：“名为`length`的对象的值”，或简称“`length`的值”）。在此语境下，我们发现将变量可视化为一个由其名称标记的盒子很有用（§2.2，§2.5）：

![](img/6af7720f6819df1efc73b9c641320024_67_0.png)

也就是说，`length`是包含值`99`的`int`类型对象的名称。有时（作为lvalue）`length`指代盒子（对象），有时（作为rvalue）`length`指代盒子中的值。

我们可以像习惯的那样使用`+`和`*`等运算符来构建更复杂的表达式。在需要时，我们可以使用括号来对表达式进行分组：

```
int perimeter = (length+width)*2; // add then multiply
```

如果没有括号，我们就不得不说

```
int perimeter = length+2*width*2;
```

这很笨拙，我们甚至可能犯下这样的错误：

```
int perimeter = length+width+2; // add width*2 to length
```

最后这个错误是逻辑错误，编译器无法发现。编译器看到的只是一个名为`perimeter`的变量，由一个有效表达式初始化。如果该表达式的结果是胡说八道，那你就得自己负责了。你知道周长的数学定义，但编译器不知道。

通常的数学运算符优先级规则适用，因此`length+width*2`表示`length+(width*2)`。同样，`a+b/c+d`表示`(a+b)+(c/d)`，而不是`a/(b+c)/d`。有关运算符优先级表，请参见cppreference（§0.4.1）。

使用括号的第一条规则简单来说就是“拿不准就加括号”，但请务必学习足够的表达式知识，以至于对`a+b+c+d`不再拿不准。过度使用括号，例如`(a+b)+(c/d)`，会降低可读性。

为什么要关心可读性？因为你和可能的其他人会阅读你的代码。糟糕的代码会减慢阅读和理解速度。糟糕的代码不仅难以阅读，而且也更难写正确。糟糕的代码常常隐藏逻辑错误。不要编写荒谬复杂的表达式，例如

```
a=b+c/d-(e/f/g)*h/7 // too complicated
```

并且始终尽量选择有意义的名称。

#### 3.3.1 常量表达式

程序通常使用大量常量。例如，几何程序可能会使用`pi`，而英寸到厘米转换程序会使用诸如`2.54`之类的转换因子。显然，我们希望为这些常量使用有意义的名称（就像我们对待`pi`那样；我们没有说`3.14159`）。同样，我们不希望意外更改这些常量。因此，C++提供了符号常量的概念，即一个命名对象，在初始化后不能为其赋予新值。例如：

```
constexpr double pi = 3.14159;
pi = 7; // error: assignment to constant
double c = 2*pi+r; // OK: we just read pi; we don't try to change it
```

这样的常量有助于保持代码可读性。如果你在某些代码中看到`3.14159`，可能会认出它是`pi`的近似值，但你会认出`299792458`吗？另外，如果有人要求你修改一些代码，以使用精度为12位的`pi`进行计算，你可以在代码中搜索`3.14`，但如果有人不小心使用了`22/7`，你可能找不到它。将`pi`的定义更改为使用更合适的值会好得多：

```
constexpr double pi = 3.14159265359;
```

因此，我们更倾向于在代码的大多数地方不使用字面量（非常明显的如`0`和`1`除外）。相反，我们使用带有描述性名称的常量。代码中不明显的字面量（在符号常量定义之外）被轻蔑地称为魔术常量。顺便说一句，`299792458`是宇宙的基本常数之一：以米每秒为单位的真空光速。如果你没有立即认出它，为什么还期望不会被代码中嵌入的其他字面量弄糊涂并减慢速度呢？避免魔术常量！





constexpr 符号常量必须赋予在编译时已知的值（常量表达式）。例如：

```cpp
constexpr int max = 100;
int n;
cin >> n;

constexpr int c1 = max+7; // OK: c1 is 107
constexpr int c2 = n+7; // error: we don't know the value of n
```

为了处理那些用在编译时未知但初始化后永不变化的值初始化的常量的情况，C++ 提供了第二种形式的常量（const）：

```cpp
int n;
cin >> n;

const int c3 = n; // OK
c3 = 7; // error: c3 is a const
```

这种“常量变量”非常常见，原因有二：

- “C++98 没有 constexpr，所以人们使用 const。
- “变量”若不是常量表达式（其值在编译时未知），但初始化后不改变值，本身也非常有用。

#### 3.3.2 运算符

我们刚刚使用了最简单的运算符。然而，当你想要表达更复杂的操作时，很快就会需要更多运算符。大多数运算符都是常规的，因此我们将在需要时稍后解释，你可以在需要时查阅详细信息。以下是一些常用运算符：

| 示例 | 名称 | 注释 |
|---|---|---|
| lval=a | 赋值 | 不要与 == 混淆 |
| ++lval | 前递增 | 递增并使用递增后的值 |
| --lval | 前递减 | 递减并使用递减后的值 |
| !a | 非 | 结果是 bool |
| -a | 一元负号 | |
| a*b | 乘法 | |
| a/b | 除法 | |
| a%b | 取模（余数） | 仅适用于整数类型 |
| a+b | 加法 | |
| a-b | 减法 | |
| out<<b | 将 b 写入 out | 其中 out 是 ostream |
| in>>b | 从 in 读取 b | 其中 in 是 istream |
| lval op= a | 复合赋值 | lval = lval op a，同样适用于 /, *, %, +, - |
| f(a) | 函数调用 | 将 a 作为参数传递给 f（§3.5） |
| f<Ts>(a) | 函数模板调用 | 将 a 作为参数传递给 f<Ts>（§21.2） |
| [](a){S} | lambda 表达式 | 创建一个以 a 为参数的函数对象（§21.2.3） |

当运算符修改操作数时，我们使用了 lval（lvalue 的缩写，即可以出现在赋值左侧的值）。

| 示例 | 名称 | 注释 |
|---|---|---|
| a<b | 小于 | 结果是 bool |
| a<=b | 小于或等于 | 结果是 bool |
| a>b | 大于 | 结果是 bool |
| a>=b | 大于或等于 | 结果是 bool |
| a==b | 等于 | 不要与 = 混淆 |
| a!=b | 不等于 | 结果是 bool |
| a&&b | 逻辑与 | 结果是 bool |
| a||b | 逻辑或 | 结果是 bool |
| T(a) | 扩大转换 | 结果是将 a 转换为类型 T 的值 |

有关运算符的完整列表，请参见 cppreference（§0.4.1）。有关逻辑运算符 &&（和）、||（或）和 !（非）的使用示例，请参见 §4.5.1、§6.7 和 §9.3.1。

请注意，a<b<c 表示 (a<b)<c，且 a<b 的求值结果为布尔值：true 或 false。因此，a<b<c 等价于 true<c 或 false<c。特别是，a<b<c 并不表示“b 是否在 a 和 c 之间”，尽管许多人天真地（而且并非毫无道理地）这样假设。因此，a<b<c 基本上是一个无用的表达式。不要编写包含两个比较操作的此类表达式，如果在别人的代码中发现此类表达式，应非常怀疑——这很可能是一个错误。

- 递增可以用至少三种方式表示：
  - ++a
  - a++
  - a+=1

我们应该使用哪种表示法？为什么？我们更喜欢第一种形式，++a，因为它更直接地表达了递增的概念。它说明了我们想要做什么（递增 a），而不是如何做（给 a 加 1 然后将结果写回 a）。一般来说，如果一种程序表达方式比另一种更直接地表达一个想法，那么它就更好。结果更简洁，也更容易让读者理解。如果我们写 a=a+1，读者很容易怀疑我们是否真的想递增 1。也许我们只是误写成了 a=b+1、a=a+2，甚至 a=a-1；而使用 ++a 则几乎没有这样的疑虑。请注意，这是关于可读性和正确性的逻辑论证，而非关于效率的论证。与普遍看法相反，当 a 是内置类型之一时，现代编译器倾向于从 a=a+1 和 ++a 生成完全相同的代码。同样，我们更喜欢 a-=scale 而不是 a=a-scale。

### 3.4 语句

表达式使用 §3.3 中提到的运算符，从一组操作数计算出一个值。当我们想要产生多个值时该怎么办？当我们想要多次执行某个操作时该怎么办？当我们想要在多个选项中进行选择时该怎么办？当我们想要获取输入或产生输出时该怎么办？在 C++ 中，如同许多语言一样，你使用称为语句的语言结构来表达这些内容。

到目前为止，我们已经看到了两种语句：表达式语句和声明。表达式语句只是一个表达式后跟一个分号。例如：

```cpp
a = b;
a += c;
```

这两个都是表达式语句。请注意，赋值 = 是一个运算符，因此 a=b 是一个表达式，我们需要终止分号才能使 a=b; 成为一个语句。为什么需要这些分号？原因在很大程度上是技术性的。考虑：

```cpp
a = b
+ c;    // syntax error: missing semicolon
```

没有分号，编译器不知道我们是指 a=b++; c; 还是 a=b; ++c;。此类问题并不仅限于计算机语言；考虑感叹句 "man eating tiger!" 谁在吃谁？标点符号的存在就是为了消除此类问题："man-eating tiger!"。

当语句相互紧随其后时，计算机按它们编写的顺序执行。例如：

```cpp
int a = 7;
cout << a << "\n";
```

在这里，带有初始化的声明在输出表达式语句之前执行。

一般来说，我们希望语句产生一些效果。没有效果的语句通常是无用的。例如：

```cpp
1+2;    // do an addition, but don't use the sum
a*b;    // do a multiplication, but don't use the product
```

此类无效语句通常是逻辑错误，编译器经常会对此发出警告。因此，表达式语句通常是赋值、I/O 语句或函数调用。

我们还要提到一种语句：“空语句”。考虑代码：

```cpp
if (x == 5);
y = 3;
```

这看起来像是一个错误，而且几乎可以肯定是错误。第一行中的 ; 不应该出现在那里。但是，不幸的是，这是 C++ 中的合法结构。它被称为空语句，即什么都不做的语句。分号前的空语句很少有用。

如果运行此代码会发生什么？编译器会测试 x 是否等于 5。如果此条件为真，则执行下一条语句（空语句），无任何效果。然后程序继续到下一行，将值 3 赋给 y（这正是你希望 x 等于 5 时发生的情况）。否则，如果 x 不等于 5，编译器不会执行空语句（仍无效果），并像之前一样继续将值 3 赋给 y（这不是你希望发生的情况，除非 x 等于 5）。换句话说，if 语句无关紧要；无论 x 是否等于 5，y 都将得到值 3。这是初学者常见的错误，而且很难发现，所以要小心，并希望你的编译器能发出警告。

下一节专门介绍在求值顺序之后使用的语句，以便我们能够表达比仅按编写顺序执行语句所能获得的更有趣的计算。

#### 3.4.1 选择

在程序中，如同在生活中，我们常常需要在多个选项中进行选择。在 C++ 中，这是通过 if 语句或 switch 语句来完成的。

##### 3.4.1.1 if 语句

最简单的选择形式是 if 语句，它在两个选项中进行选择。例如：

```cpp
int a = 0;
int b = 0;
cout << "Please enter two integers\n";
cin >> a >> b;

if (a<b) // condition
    cout << a << " is smaller than " << b << '\n'; // 1st alternative (if condition is true)
else
    cout << a << " is larger or equal to " << b << '\n'; // 2nd alternative (if condition is false)
```

if 语句在两个选项中进行选择。如果其条件为真，则执行第一条语句；否则，执行第二条语句。这个概念很简单。大多数基本编程语言特性也是如此。事实上，编程语言中的大多数基本设施只是你在小学（甚至更早）学过的事物的新表示法。例如，你可能在幼儿园就被告知，在交通灯处过马路，必须等待灯变绿：“如果交通灯是绿色，就通过”和“如果交通灯是红色，就等待。”在 C++ 中，这变成类似于

```cpp
if (traffic_light==green)
    go();
```

和

```cpp
if (traffic_light==red)
    wait();
```

因此，基本概念很简单，但也很容易以过于简单化的方式使用 if 语句。考虑一下下面代码有什么问题：

```cpp
// convert from inches to centimeters or centimeters to inches
// a suffix 'i' or 'c' indicates the unit of the input

constexpr double cm_per_inch = 2.54; // number of centimeters in an inch
double length = 1; // length in inches or centimeters
char unit = 0;
cout << "Please enter a length followed by a unit (c or i)" << "\n";
cin >> length >> unit;
```



if (unit == 'i')
    cout << length << " in == " << length*cm_per_inch << " cm\n";
else
    cout << length << " cm == " << length/cm_per_inch << " in\n";

实际上，这个程序大致按广告所述工作：输入 1i，你会得到 1in == 2.54cm；输入 2.54c，你会得到 2.54cm == 1in。试试看；这是很好的练习。

问题在于我们没有测试错误输入。程序假设用户输入的是正确的输入。条件 unit=='i' 将单位为 'i' 的情况与所有其他情况区分开来。它从不查找 'c'。

如果用户输入了 15f（表示英尺）“只是想看看会发生什么”呢？条件 (unit == 'i') 将失败，程序将执行 else 部分（第二个分支），从厘米转换为英寸。推测当我们输入 'f' 时，这并不是我们想要的。

我们必须始终用“坏”输入来测试我们的程序，因为有人最终——无论是有意还是无意——会输入错误的输入。即使用户不理智，程序也应该表现得合理。

以下是 if 语句的改进版本：

```
if (unit == 'i')
    cout << length << " in == " << length*cm_per_inch << " cm\n";
else if (unit == 'c')
    cout << length << " cm == " << length/cm_per_inch << " in\n";
else
    cout << "Sorry, I don't know a unit called " << unit << "\n";
```

我们首先测试 unit=='i'，然后测试 unit=='c'，如果都不是，我们就说“对不起。” 这看起来像是我们使用了“else-if 语句”，但在 C++ 中并没有这样的东西。相反，我们组合了两个 if 语句。if 语句的一般形式是

```
if (expression)
    statement
else
    statement
```

也就是说，一个 if，后跟括号中的表达式，后跟一个语句，后跟一个 else，后跟一个语句。我们将一个 if 语句用作另一个 if 语句的 else 部分：

```
if (expression)
    statement
else if (expression)
    statement
else
    statement
```

对于我们的程序，这给出了以下结构：

```
if (unit == 'i')    // 1st alternative
    ...
else if (unit == 'c')    // 2nd alternative
    ...
else    // 3rd alternative
    ...
```

这样一来，我们可以编写任意复杂的测试，并为每个分支关联一个语句。然而，请记住，代码的一个理想是简单性，而非复杂性。你不能通过编写最复杂的程序来展示你的聪明才智。相反，你通过编写完成工作的最简单代码来展示你的能力。

### 试试看

以上示例作为模型，编写一个将日元（'y'）、克朗（'k'）和英镑（'p'）转换为美元的程序。如果你喜欢现实感，可以在网上查找汇率。

##### 3.4.1.2 switch 语句

实际上，将 unit 与 'i' 和 'c' 进行比较是最常见的选择形式之一：基于将一个值与多个常量进行比较的选择。这种选择非常常见，以至于 C++ 为其提供了一种特殊语句：switch 语句。我们可以重写单位示例的选择部分为

```
switch (unit) {
case 'i':
    cout << length << "in == " << length*cm_per_inch << "cm\n";
    break;
case 'c':
    cout << length << "cm == " << length/cm_per_inch << "in\n";
    break;
default:
    cout << "Sorry, I don't know a unit called " << unit << "\n";
    break;
}
```

switch 语句的语法虽然古老，但仍比嵌套 if 语句更清晰，尤其是在与许多常量进行比较时。switch 后面括号中的值将与一组常量进行比较。每个常量都作为 case 标签的一部分呈现。如果值等于 case 标签中的常量，则选择该 case 的语句。每个 case 由 break 终止。如果值与任何 case 标签都不匹配，则选择由 default 标签标识的语句。你不必提供 default，但除非你绝对确定已经列出了每个分支，否则最好提供 default。如果你还不知道，编程会教会你，对任何事情都绝对确定（并且正确）是很难的。

##### 3.4.1.3 Switch 技术细节

以下是关于 switch 语句的一些技术细节：

- [1] 我们进行 switch 的值必须是整型、char 或枚举（§8.5）类型。特别是，你不能对字符串或浮点值进行 switch。
- [2] case 标签中的值必须是常量表达式（§3.3）。特别是，你不能在 case 标签中使用变量。
- [3] 不能为两个 case 标签使用相同的值。

- [4] 可以为单个 case 使用多个 case 标签。

- [5] 不要忘记为每个 case 加上 break。不幸的是，如果你忘记，编译器可能不会警告你。

例如：

```
// you can switch only on integers, etc.:

cout << "Do you like fish?\n";
string s;
cin >> s;

switch (s) { // error: the value must be integer, char, or enum type
    case "no":
        // ...
        break;
    case "yes":
        // ...
        break;
}
```

要基于字符串进行选择，你必须使用 if 语句或 map（第 19 章）。switch 语句会生成针对一组常量进行比较的优化代码。对于较大的常量集，这通常比一组 if 语句产生更高效的代码。然而，这意味着 case 标签值必须是不同的常量。例如：

```
// case labels must be distinct and constants:

int y = 'y'; // this is going to cause trouble
constexpr char n = 'n';

cout << "Do you like fish?\n";
char a = 0;
cin >> a;

switch (a) {
    case n:
        // ...
        break;
    case y: // error: variable in case label
        // ...
        break;
    case 'n': // error: duplicate case label (n's value is 'n')
        // ...
        break;
    default:
        // ...
        break;
}
```

在 switch 中，你通常希望对一组值执行相同的操作。重复该操作会很乏味，因此你可以用一组 case 标签来标记单个操作。例如：

```
// if you can label a statement with several case labels:

cout << "Please enter a digit\n";
char a = 0;
cin >> a;

switch (a) {
case '0': case '2': case '4': case '6': case '8':
    cout << "is even\n";
    break;
case '1': case '3': case '5': case '7': case '9':
    cout << "is odd\n";
    break;
default:
    cout << "is not a digit\n";
    break;
}
```

switch 语句中最常见的错误是忘记用 break 终止一个 case。例如：

```
switch (unit) {
case 'i':
    cout << length << "in == " << length*cm_per_inch << "cm\n";
case 'c':
    cout << length << "cm == " << length/cm_per_inch << "in\n";
}
```

不幸的是，编译器会接受这种写法，当你完成 case 'i' 后，你会直接“穿透”到 case 'c'，因此如果你输入 2i，程序将输出

```
2in == 5.08cm
2cm == 0.787402in
```

你已被警告！

在罕见的情况下，如果你希望穿透到下一个 case，你可以并且应该明确说明：

```
switch (check) {
case checked:
    if (val==0)
        val = 0;
    [[fallthrough]];
case unchecked:
    // ... use val ...
    break;
}
```

[[fallthrough]] 是一个使我们的意图明确化的属性。

### 试试看

将之前“试试看”中的货币转换器程序重写为使用 switch 语句。添加从瑞士法郎的转换。哪个版本的程序更容易编写、理解和修改？为什么？

### 3.4.2 迭代

我们很少只做一件事。因此，编程语言提供了多次执行某项操作的便捷方式。对一系列对象执行相同操作称为迭代。

#### 3.4.2.1 while 语句

作为迭代的示例，考虑在存储程序计算机（EDSAC）上运行的第一个程序。它由 David J. Wheeler 在 1949 年 5 月 6 日于英国剑桥大学计算机实验室编写并运行，用于计算并打印一个简单的平方列表，如下所示：

```
0	0
1	1
2	4
3	9
4	16
...
98	9604
99	9801
```

每一行是一个数字，后跟一个“制表符”字符（“\t”），后跟该数字的平方。C++ 版本如下所示：

```
int main()
// calculate and print a table of squares 0-99
{
    int i = 0; // start from 0
    while (i < 100) {
        cout << i << '\t' << square(i) << '\n'; // increment i (that is, i becomes i+1)
        ++i;
    }
}
```

square(i) 的记法仅表示 i 的平方。稍后，我们将解释如何使其具有该含义（§3.5）。

不，这个第一个现代程序实际上并不是用 C++ 编写的，但逻辑如下所示：

- 我们从 0 开始。
- 我们检查是否已达到 100，如果是，则完成。
- 否则，我们打印数字及其平方，用制表符（“\t”）分隔，增加数字，然后再试一次。

显然，要做到这一点，我们需要

- 一种重复某个语句的方法（循环）
- 一个用于跟踪我们经历了多少次循环的变量（循环变量或控制变量），这里是名为 i 的 int





- 循环变量的初始化器，此处为 0
- 终止条件，此处是我们希望循环执行 100 次
- 每次循环要执行的操作（循环体）

我们使用的语言结构称为 while 语句。紧随其后的区分性关键字 while 之后，它有一个位于“顶部”的条件，后跟其循环体：

```cpp
while (i<100)     // loop condition testing the loop variable i
{
    cout << i << '\t' << square(i) << '\n';
    ++i;          // increment the loop variable i
}
```

循环体是一个由花括号界定的块，用于输出表格的一行并递增循环变量 i。我们每次进入循环时先测试 i<100。如果成立，说明尚未结束，可以执行循环体。如果已到达末尾，即 i 为 100，则退出 while 语句并执行接下来的内容。在这个程序中，接下来的是程序结束，因此我们退出程序。

while 语句的循环变量必须在 while 语句之外（之前）定义并初始化。如果未能定义它，编译器会报错。如果定义了但未初始化，大多数编译器会警告我们，类似于“局部变量 i 未设置”，但如果我们坚持，它们也会允许执行程序。不要坚持！当编译器警告未初始化的变量时，它几乎可以肯定是正确的。未初始化的变量是错误的常见来源。在此例中，我们写了

```cpp
int i = 0;     // start from 0
```

这样一切就都没问题了。

基本上，编写循环很简单。不过，要针对现实世界的问题写对它可能很棘手。特别是，正确表达条件并初始化所有变量以使循环正确启动可能很困难。

> 试试看
> 
> 字符 'b' 是 char('a'+1)，'c' 是 char('a'+2)，依此类推。使用循环输出字符及其对应整数值的表格：
> 
> a   97
> b   98
> ...
> z   122

#### 3.4.2.2 Blocks

注意我们如何将 while 需要执行的两条语句分组：

```cpp
while (i<100) {
    cout << i << '\t' << square(i) << '\n';
    ++i;     // increment i (that is, i becomes i+1)
}
```

由花括号 { 和 } 界定的一系列语句称为块语句或复合语句。块是一种语句。空块 { } 有时用于表示不执行任何操作。例如：

```cpp
if (a<b) {    // do nothing
}
else {        // swap a and b:
    int t = a;
    a = b;
    b = t;
}
```

#### 3.4.2.3 for-statements

遍历一组数字非常常见，因此 C++ 像大多数其他编程语言一样，为此有特殊语法。for 语句类似于 while 语句，只不过控制变量的管理集中在顶部，便于查看和理解。我们本可以这样编写“第一个程序”：

```cpp
int main()
{   // calculate and print a table of squares 0-99
    for (int i = 0; i<100; ++i)
        cout << i << '\t' << square(i) << '\n';
}
```

这意味着“以 i 从 0 开始执行循环体，每次执行后递增 i，直到达到 100。”for 语句总是等价于某个 while 语句。在此例中

```cpp
for (int i = 0; i<100; ++i) cout << i << '\t' << square(i) << '\n';
```

意味着

```cpp
{
    int i = 0;        // the for-statement initializer
    while (i<100) {   // the for-statement condition
        cout << i << '\t' << square(i) << '\n'; // the for-statement body
        ++i;          // the for-statement increment
    }
}
```

一些初学者偏好 while 语句，另一些初学者偏好 for 语句。然而，只要循环可以定义为具有简单初始化器、条件和递增操作的 for 语句，使用 for 语句就能产生更易理解、更易维护的代码。只有在不满足这种情况时才使用 while 语句。永远不要在 for 语句的循环体内修改循环变量。这会违背读者对循环行为的合理假设。请看下例。

```cpp
// bad code:

for (int i = 0; i<100; ++i) { // for i in the [0:100) range
    cout << i << " " << square(i) << "\n"; // what's going on here? It smells like an error!
    ++i;
}
```

任何看到这个循环的人都会合理地假设循环体会执行 100 次。但实际上并非如此。循环体中的 ++i 确保每次循环 i 递增两次，因此我们只能得到 i 的 50 个偶数值的输出。如果看到这样的代码，我们会认为是错误，可能是由于从 while 语句粗心地转换而来。如果你想每次递增 2，请明确写出：

// 计算并输出 [0:100) 范围内偶数平方的表格：

```cpp
for (int i = 0; i<100; i+=2)
    cout << i << " " << square(i) << "\n";
```

请注意，更清晰、更显式的版本比混乱的版本更短。这很典型。

> > **试试看**
> > 将之前的字符值示例改写为使用 for 语句。然后修改你的程序，同时输出大写字母和数字的整数值表格。

还有一种更简单的“范围 for 循环”用于遍历数据集合，例如向量；参见 §3.6。

### 3.5 Functions

在上面的程序中，square(i) 是什么？它是一个函数调用。具体来说，是带参数 i 的名为 square 的函数调用。函数是一组有名字的语句。函数可以返回一个结果（也称为返回值）。标准库提供了许多有用的函数，例如我们在 §2.4 中使用的平方根函数 sqrt()。不过，我们自己也会编写许多函数。以下是 square 的一个合理定义：

```cpp
int square(int x) // return the square of x
{
    return x*x;
}
```

定义的第一行告诉我们这是一个函数（这就是括号的含义），它名为 square，接受一个 int 参数（此处称为 x），并且返回一个 int（函数声明中结果类型位于最前面）；也就是说，我们可以这样使用它：

```cpp
cout << square(2) << " " << square(10) << "\n"; // print 4 100
```

我们不必使用函数调用的结果，但必须向函数提供它所需的精确参数。请看：

```cpp
square(2);              // probably a mistake: unused return value
int v1 = square();      // error: argument missing
int v2 = square;        // error: parentheses missing
int v3 = square(1,2);   // error: too many arguments
int v4 = square("two"); // error: wrong type of argument; int expected
```

许多编译器会警告未使用的结果，所有编译器都会如指示般报错。你可能认为计算机应该足够聪明，能明白字符串 "two" 你实际是指整数 2。然而，C++ 编译器故意不那么聪明。编译器的工作是在验证你的代码符合 C++ 定义后，严格按照你的指示执行。如果编译器猜测你的意思，它偶尔会猜错，那么你——或你程序的用户——会感到相当恼火。在没有编译器“帮忙”猜疑你的情况下，你就已经很难预测代码会做什么了。

函数体是实际完成工作的块（§3.4.2.2）。

```cpp
{
    return x*x;   // return the square of x
}
```

对于 square，工作很简单：我们计算参数的平方并将其作为结果返回。用 C++ 表达这一点比用英语说出来更容易。对于简单的想法，这很典型。毕竟，编程语言的设计就是为了简单而精确地表达此类简单想法。

函数定义的语法可以这样描述：

```
function-definition:
type-identifier function-identifier ( parameter-list ) function-body
```

也就是说，一个类型（返回类型），后跟一个标识符（函数名），后跟括号中的参数列表，后跟函数体（要执行的语句）。函数所需的参数列表称为参数列表，其元素称为参数（或形式参数）。参数列表可以为空，如果我们不想返回结果，则将 void（意为“无”）作为返回类型。例如：

```cpp
void write_sorry()    // take no argument; return no value
{
    cout << "Sorry\n";
}
```

函数的语言技术方面将在第 7 章中更详细地探讨。

#### 3.5.1 Why bother with functions?

当我们希望将一个带名称的独立计算封装为函数时，我们会定义函数，因为这样做

- 使计算在逻辑上独立
- 使程序文本更清晰（通过为计算命名）
- 使函数可以在程序的多个位置使用
- 便于测试

在后续内容中，我们会看到这些原因的许多示例，并偶尔提及某个原因。请注意，现实世界的程序使用成千上万个函数，有些甚至有几百个


成千上万个函数。显然，如果程序的各个部分（例如，计算）没有被清晰地分离和命名，我们就永远无法编写或理解这样的程序。此外，你很快就会发现许多函数反复有用，你很快就会厌倦重复编写等效代码。例如，你可能乐于编写 x*x 和 7-7 和 (x+7)*(x+7) 等等，而不是 square(x) 和 square(7) 和 square(x+7) 等等。然而，这仅仅是因为 square 是一个非常简单的计算。考虑平方根（在 C++ 中称为 sqrt）：你更愿意编写 sqrt(x) 和 sqrt(7) 和 sqrt(x+7) 等等，而不是重复编写计算平方根的（有些复杂且多行长）代码。更好的是：你甚至不需要查看平方根的计算，因为知道 sqrt(x) 返回 x 的平方根就足够了。

在 §7.4 中，我们将讨论许多函数的技术细节，但目前，我们只举另一个例子。如果我们希望将“第一个程序”（§3.4.2.3）中 main() 里的循环写得非常简单，我们本可以写成

```
void print_square(int v)
{
    cout << v << " " << v*v << '\n';
}

int main()
{
    for (int i = 0; i<100; ++i)
        print_square(i);
}
```

我们为什么没有使用使用 print_square() 的版本？该版本并不比使用 square() 的版本简单多少，并且请注意

- print_square() 是一个相当专用的函数，我们不能指望以后能够使用它，而 square() 是其他用途的明显候选者
- square() 几乎不需要文档，而 print_square() 显然需要解释

这两者的根本原因是 print_square() 执行了两个逻辑上分离的操作：

- 它打印。
- 它计算平方。

通常，如果每个函数执行单个逻辑操作，程序更容易编写和理解。基本上，square() 版本是更好的设计。

最后，为什么在问题的第一个版本中我们使用 square(i) 而不是简单的 i+i？嗯，函数的目的之一是通过将复杂计算分离为命名函数来简化代码，而对于该程序的 1949 版本，没有硬件直接实现“乘法”。因此，在该程序的 1949 版本中，i+i 实际上是一个相当复杂的计算，类似于你用一张纸手动计算时所做的。此外，该原始版本的作者大卫·惠勒是现代计算中函数（当时称为子程序）的发明者，因此在这里使用它似乎很合适。

### 尝试一下

在不使用乘法运算符的情况下实现 `square()`；也就是说，通过重复加法来执行 `x*x`（将变量 `result` 从 0 开始，向其中加 `x` 次 `x`）。然后使用该 `square()` 运行“第一个程序”的某个版本。

#### 3.5.2 函数声明

你是否注意到调用函数所需的信息在其定义的第一行？例如：

```
int square(int x)
```

有了这些，我们知道足够多的信息来说

```
int x = square(44);
```

我们实际上不需要查看函数体。在实际程序中，我们大多数时候不想查看函数体。为什么我们要查看标准库 `sqrt()` 函数的函数体？我们知道它计算其参数的平方根。为什么我们想看看我们的 `square()` 函数的函数体？当然，我们可能只是出于好奇。但绝大多数时候，我们只是想知道如何调用一个函数——查看定义只会分散注意力。幸运的是，C++ 提供了一种将该信息与完整的函数定义分开提供的方法。它被称为 *函数声明*：

```
int square(int); // declaration of square
double sqrt(double); // declaration of sqrt
```

请注意终止分号。函数声明中使用分号，而不是相应函数定义中使用的函数体：

```
int square(int x) // definition of square
{
    return x*x;
}
```

因此，如果你只想使用一个函数，只需编写——或者更常见的是 `import` 或 `#include`——其声明即可。函数定义可以在其他地方。我们将在 §7.3–§7.7.1 中讨论那个“其他地方”可能在哪里。声明和定义之间的这种区别在较大的程序中变得至关重要，我们在其中使用声明来隐藏大部分代码，以便一次专注于程序的一个部分（§3.2）。

### 3.6 vector

要在程序中做几乎任何有趣的事情，我们都需要一组可供处理的数据。例如，我们可能需要电话号码列表、足球队成员列表、课程列表、去年读过的书列表、可供下载的歌曲目录、汽车的一组支付选项、下周天气预报列表、不同网上商店中相机的价格列表等等。可能性几乎是无穷无尽的，因此在程序中无处不在。我们将看到存储数据集合的各种方式（各种数据容器；参见第 19 章和第 20 章）。在这里，我们将从存储数据的最简单、可以说是最有用的方式之一入手：向量。

向量只是一组元素序列，你可以通过索引访问它们。例如，这里有一个名为 v 的向量：

![](img/6af7720f6819df1efc73b9c641320024_84_0.png)

也就是说，第一个元素的索引为 0，第二个元素的索引为 1，依此类推。我们通过用元素的索引下标向量名称来引用元素，因此这里 v[0] 的值为 5，v[1] 的值为 7，依此类推。向量的索引始终从 0 开始并以 1 递增。这应该很熟悉：标准库向量只是 C++ 标准库对一个古老而众所周知的想法的实现。我绘制该向量是为了强调它“知道自己的大小”；也就是说，向量不仅存储其元素，还存储其大小。

我们可以这样创建这样的向量：

```
vector<int> v = {5, 7, 9, 4, 6, 8}; // vector of 6 ints
```

我们指定元素的类型和初始元素集。元素类型在 vector 之后的尖括号 (<>) 中，这里是 <int>。这里是另一个示例：

```
vector<string> philosopher = {"Kant", "Plato", "Hume", "Kierkegaard"}; // vector of 4 strings
```

当然，向量只接受其声明的元素类型：

```
philosopher[2] = 99; // error: trying to assign an int to a string
v[2] = "Hume"; // error: trying to assign a string to an int
```

我们也可以定义一个给定大小的向量而不指定元素值。在这种情况下，我们使用 (n) 表示法，其中 n 是元素的数量，元素根据元素类型被赋予默认值。例如：

```
vector<int> v(6); // vector of 6 ints initialized to 0
vector<string> vs(4); // vector of 4 strings initialized to ""
```

没有字符的字符串 “” 称为空字符串。

请注意，你不能简单地引用向量中不存在的元素：

```
v[20000] = 44; // run-time error
```

我们将在下一章讨论运行时错误和下标。

#### 3.6.1 遍历向量

向量“知道”自己的大小，因此我们可以这样打印向量的元素：

```
vector<int> v = {5, 7, 9, 4, 6, 8};
for (int i = 0; i<v.size(); ++i)
cout << v[i] << '\n';
```

调用 v.size() 返回名为 v 的向量的元素数量。一般来说，v.size() 使我们能够访问向量的元素，而不会意外引用向量范围之外的元素。向量 v 的范围是 [0:v.size())。这是半开元素序列的数学表示法。v 的第一个元素是 v[0]，最后一个元素是 v[size()-1]。如果 v.size()==0，则 v 没有元素，也就是说，v 是一个空向量。半开序列的概念在 C++ 和 C++ 标准库中到处使用（§19.2，§20.7）。

语言利用半开序列的概念来提供遍历序列所有元素的简单循环，例如向量的元素。例如：

```
vector<int> v = {5, 7, 9, 4, 6, 8};
for (int x : v) // for each x in v
    cout << x << ' ';
```

这被称为范围 for 循环，因为单词 range 通常用来表示“元素序列”的含义。我们将 for (int x : v) 读作“对 v 中的每个 int x”，循环的含义与对下标 [0:v.size()) 的等效循环完全相同。我们使用范围 for 循环来遍历序列的所有元素，一次查看一个元素。更复杂的循环，例如查看向量中每第三个元素、仅查看向量的后半部分或比较两个向量的元素，通常最好使用更复杂、更通用的传统 for 语句（§4.2.2.3）来完成。

#### 3.6.2 增长向量

通常，我们从空向量开始，并在读取或计算想要放入其中的数据时将其增长到所需的大小。这里的关键操作是 push_back()，它向向量添加一个新元素。新元素成为向量的最后一个元素。例如：

```
vector<double> v; // v starts off empty; that is, v has no elements
v: [ 0 ]
v.push_back(2.7); // add an element 2.7 to v at the end (back)
v: [ 1 ] -----> 2.7
v.push_back(5.6); // add an element 5.6 to v at the end (back)
v: [ 2 ] -----> 2.7 5.6
```

请注意 push_back() 调用的语法。这称为成员函数调用；push_back() 是 vector 的成员函数，必须使用此点号表示法调用：
object-name.member-function-name ( argument-list )

向量的大小可以通过调用 vector 的另一个成员函数 size() 来获得。最初 v.size() 为 0，在第二次调用 push_back() 后，v.size() 变为 2。

如果你以前编程过，你会注意到向量与 C 及其他语言中的数组相似。但是，你不需要预先指定向量的大小（长度），并且可以添加任意数量的元素。随着学习的深入，你会发现 C++ 标准向量还有其他有用的属性。




#### 3.6.3 数值示例

让我们看一个更现实的例子。通常，我们有一系列值想要读入程序，以便对它们做些什么。这个“做些什么”可能是绘制值的图表、计算平均值和中位数、找到最大元素、对它们排序、将它们与其他数据合并、搜索“有趣”的值、将它们与其他数据比较，等等。我们对数据可能执行的计算范围没有限制，但首先需要将数据放入计算机内存中。下面是将未知（可能很大）的数据量读入计算机的基本技术。作为具体示例，我们选择读入表示温度的浮点数：

```cpp
int main()
{
    // read some temperatures into a vector
    vector<double> temps;        // temperatures
    for (double temp; cin>>temp;) // read into temp
        temps.push_back(temp);   // put temp into vector
    // ... do something ...
}
```

那么，这里发生了什么？首先，我们声明一个 vector 来保存数据：

```cpp
vector<double> temps; // temperatures
```

这里提到了我们期望的输入类型。我们读取并存储双精度浮点数。

接下来是实际的读取循环：

```cpp
for (double temp; cin>>temp;) // read into temp
    temps.push_back(temp);    // put temp into vector
```

我们定义一个类型为 double 的变量 temp 来读取数据。cin>>temp 读取一个 double，并将该 double 压入 vector（放在末尾）。我们之前见过这些单独的操作。这里新的地方在于，我们将输入操作 cin>>temp 用作 for 语句的条件。基本上，如果 cin>>temp 正确读取了一个值，则为 true，否则为 false，因此该 for 语句会读取我们给它的所有 double，直到我们给它其他内容为止。例如，如果你输入

1.2 3.4 5.6 7.8 9.0 |

那么 temps 将获得五个元素 1.2、3.4、5.6、7.8、9.0（按此顺序，例如 temps[0]==1.2）。我们使用字符 "|" 来终止输入——任何不是 double 的内容都可以。在 §9.4 中，我们讨论如何终止输入以及如何处理输入错误。

为了将输入变量 temp 的作用域限制在循环内，我们使用了 for 语句，而不是 while 语句：

```cpp
double temp;
while (cin>>temp)    // read
    temps.push_back(temp); // put into vector
// ... temp might be used here ...
```

和往常一样，for 循环将情况“前置展示”，使代码更易于理解，且意外错误更难发生。

一旦将数据放入 vector，我们就可以轻松地对其进行操作。例如，让我们计算平均温度和中位数：

```cpp
int main()
{   // compute mean and median temperatures
    vector<double> temps;     // temperatures
    for (double temp; cin>>temp; )  // read into temp
        temps.push_back(temp);  // put temp into vector

    // compute mean temperature:
    double sum = 0;
    for (double x : temps)
        sum += x;
    cout << "Average temperature: " << sum/temps.size() << '\n';

    // compute median temperature:     // sort the temperatures
    sort(temps);                      // sort the temperatures
    cout << "Median temperature: " << temps[temps.size()/2] << '\n';
}
```

我们通过将所有元素加入 sum 来计算平均值（均值），然后将 sum 除以元素个数（即 temps.size()）：

```cpp
// compute average temperature:
double sum = 0;
for (double x : temps) sum += x;
cout << "Average temperature: " << sum/temps.size() << '\n';
```

注意 += 运算符多么方便。

要计算中位数（即一半值较低、另一半值较高的那个值），我们需要对元素进行排序。为此，我们使用标准库 sort 算法的一个变体，即 sort()：

```cpp
// compute median temperature:     // sort the temperatures
sort(temps);                      // sort the temperatures
cout << "Median temperature: " << temps[temps.size()/2] << '\n';
```

我们将在后面（第 21 章）详细解释标准库算法。一旦温度被排序，找到中位数就很容易：我们只需选取中间元素，即索引为 temps.size()/2 的元素。如果你想较真（如果你想，那你就开始像程序员一样思考了），你可能会注意到，根据我们上面给出的定义，我们找到的值可能不是中位数。本章末尾的练习 3 旨在解决这个问题。

我们故意在那段代码中留下了一个潜在的更严重问题。你发现了吗？如果我们不输入任何温度值，会发生什么？在这种情况下，一切正常，直到你尝试输出中位数温度。那时，我们试图读取 temps[temps.size()/2]，但 temps.size() 为零，因此没有元素可读！幸运的是，如果你使用执行范围检查的 vector 实现，错误会被捕获并报告。如果你使用我们的 PPP 支持，情况就是如此。在迭代时忘记考虑无元素的情况是一个常见问题；请始终考虑这种可能性。

#### 3.6.4 文本示例

我们介绍温度示例并非因为我们特别对温度感兴趣。许多人——例如气象学家、农学家和海洋学家——对温度数据及其基础上的值（如平均值和中位数）非常感兴趣。然而，我们不是。从程序员的角度来看，这个示例有趣的地方在于其通用性：vector 及其上的简单操作可以用于大量应用。可以公平地说，无论你对什么感兴趣，如果你需要分析数据，你就会使用 vector（或类似的数据结构；参见第 15 章）。作为示例，让我们构建一个简单的字典：

```cpp
int main()
{
    // simple dictionary: list of sorted words
    {
    vector<string> words;
    for(string temp; cin>>temp; ) // read whitespace-separated words
        words.push_back(temp); // put into vector
    cout << "Number of words: " << words.size() << "\n";
    ranges::sort(words); // sort the words
    for (int i = 0; i<words.size(); ++i)
        if (i==0 || words[i-1]!=words[i]) // is this a new word?
            cout << words[i] << "\n";
    }
}
```

如果我们向该程序输入一些单词，它会按顺序输出它们，且不重复单词。例如，给定

```
a man a plan a canal panama
it will write
a
a
canal
man
panama
plan
```

我们如何停止读取字符串输入？换句话说，如何终止输入循环？

```cpp
for (string temp; cin>>temp; ) // read
    words.push_back(temp); // put into vector
```

当我们读取数字时（在 §3.6.2 中），我们只需输入一个不是数字的字符。在这里我们不能这样做，因为每个（普通）字符都可以读入字符串。幸运的是，存在“非普通”字符。如在 §2.5.1 中所述，Ctrl+Z 在 Windows 下终止输入流，Ctrl+D 在 Linux 下执行此操作。

该程序的大部分与我们为温度所做的工作非常相似。事实上，我们是通过从“温度程序”剪切粘贴来编写“字典程序”的。唯一新的地方是这个测试

```cpp
if (i==0 || words[i-1]==words[i]) // is this a new word?
```

如果你删除了那个测试，输出将是

```
a
a
a
canal
man
panama
plan
```

我们不喜欢重复，因此使用该测试消除了它。这个测试做什么？它检查我们之前打印的单词是否与即将打印的单词不同（words[i-1]==words[i]），如果是，我们打印该单词；否则，不打印。显然，在即将打印第一个单词时（i==0），我们无法谈论之前的单词，因此我们先测试这一点，并使用 ||（或）运算符将这两个测试组合起来：

```cpp
if (i==0 || words[i-1]==words[i]) // is this a new word?
```

请注意，我们可以比较字符串。这里我们使用 ==（等于）：==（等于）、<（小于）、<=（小于或等于）、>（大于）和 >=（大于或等于）也适用于字符串。<、> 等运算符使用通常的字典序，因此 "Ape" 排在 "Apple" 之前，"Chimpanzees" 也一样。

> 试试看
>
> 编写一个程序，将你不喜欢的单词“哔”掉；也就是说，使用 cin 读取单词，然后在 cout 上再次打印它们。如果一个单词在你定义的几个单词中，则输出 BLEEP 而不是该单词。先从一个“不喜欢的单词”开始，例如
>
> string disliked = "Broccoli";
>
> 当它工作正常后，再添加更多。

### 3.7 语言特性

温度程序和字典程序使用了本章介绍的大部分基本语言特性：迭代（for 语句和 while 语句）、选择（if 语句）、简单算术（++ 和 += 运算符）、比较和逻辑运算符（==、!= 和 || 运算符）、变量以及函数（例如 main()、sort() 和 size()）。此外，我们还使用了标准库设施，例如 vector（元素容器）、cout（输出流）和 sort()（算法）。

如果你数一数，会发现我们用相当少的特性实际上完成了大量工作。这就是理想状态！每种编程语言特性都存在以表达一个基本概念，我们可以以巨大的（真的，无限的）方式组合它们来编写有用的程序。这是一个关键概念：计算机不是具有固定功能的小工具。相反，它是一台我们可以编程来执行任何我们能想到的计算的机器，而且鉴于我们可以将计算机连接到与外部世界交互的小工具上，原则上我们可以让它做任何事情。





## 练习

请逐步完成本练习。不要试图通过跳过步骤来加快速度。每个步骤都要输入至少三组数值进行测试——输入更多数值会更好。

- [1] 编写一个程序，包含一个 while 循环（每次循环时读取两个 int 然后打印它们）。当输入终止符 ‘|’ 时退出程序。

- [2] 修改程序，输出“较小的值是：”后跟数字中较小的一个，以及“较大的值是：”后跟数字中较大的一个。

- [3] 扩展程序，使其仅在两数相等时输出一行“数字相等”。

- [4] 修改程序，使其使用 doubles 而不是 ints。

- [5] 修改程序，使其在输出哪个较大和哪个较小之后，如果两个数字相差小于 1/100，则输出“数字几乎相等”。

- [6] 现在修改循环体，使其每次只读取一个 double。定义两个变量来跟踪目前为止看到的最小值和最大值。每次循环时输出输入的值。如果它是目前为止最小的，则在数字后输出“目前为止最小”。如果它是目前为止最大的，则在数字后输出“目前为止最大”。

- [7] 为每个输入的 double 添加一个单位；也就是说，输入诸如 10cm、2.5in、5ft 或 3.33m 之类的值。接受四个单位：cm、m、in、ft。假设换算系数 1m=100cm、1in=2.54cm、1ft=12in。将单位指示符读入一个字符串。你可以认为 12 m（数字和单位之间有空格）等同于 12m（没有空格）。

- [8] 拒绝没有单位或带有“非法”单位表示的值，例如 y、yard、meter、km 和 gallons。

- [9] 跟踪输入值的总和（以及最小值和最大值）和输入值的数量。当循环结束时，打印最小值、最大值、值的数量和值的总和。请注意，为了保持总和，你必须决定使用哪个单位来表示该总和；使用米。

- [10] 将所有输入的值（转换为米后）保存在一个 vector 中。最后，输出这些值。

- [11] 在输出 vector 中的值之前，对它们进行排序（这样它们将按递增顺序输出）。

## 复习

- [1] 什么是计算？

- [2] 我们所说的计算的输入和输出是什么意思？举例子说明。

- [3] 程序员在表达计算时应牢记哪三个要求？

- [4] 表达式的作用是什么？

- [5] 如本章所述，语句和表达式有什么区别？

- [6] 什么是 lvalue？列出需要 lvalue 的运算符。为什么这些运算符（而不是其他运算符）需要 lvalue？

- [7] 什么是常量表达式？

- [8] 什么是字面量？

- [9] 什么是符号常量，我们为什么使用它们？

- [10] 什么是魔法常量？举例子说明。

- [11] 我们可以用于整数和浮点值的一些运算符有哪些？

- [12] 哪些运算符可以用于整数但不能用于浮点数？

- [13] 可以用于字符串的一些运算符有哪些？

- [14] 程序员在什么情况下会更倾向于使用 switch 语句而不是 if 语句？

- [15] switch 语句有一些常见的问题吗？

- [16] for 循环头部每一部分的作用是什么，它们按什么顺序执行？

- [17] 什么时候应该使用 for 循环，什么时候应该使用 while 循环？

- [18] 描述函数定义中 char*foo(int x) 这一行的含义。

- [19] 什么时候应该为程序的一部分定义一个单独的函数？列出原因。

- [20] 你可以对 int 做什么而不能对 string 做？

- [21] 你可以对 string 做什么而不能对 int 做？

- [22] vector 中第三个元素的索引是多少？

- [23] 如何编写一个打印 vector 中每个元素的 for 循环？

- [24] vector<char> alphabet(26); 起什么作用？

- [25] 描述 push_back() 对 vector 的作用。

- [26] vector 的成员 size() 起什么作用？

- [27] 什么让 vector 如此流行/有用？

- [28] 如何对 vector 中的元素进行排序？

## 术语

| 抽象 | 基于范围的 for 语句 | push_back() | for 语句 |
|---|---|---|---|
| 函数 | 重复 | 计算 | if 语句 |
| rvalue | 条件语句 | 自增 | 选择 |
| 声明 | 输入 | size() | 定义 |
| 迭代 | 排序 | 分而治之 | 循环 |
| 语句 | else | lvalue | switch 语句 |
| while 语句 | 成员函数 | vector | 表达式 |
| 输出 | | | |

## 习题

- [1] 如果你还没有做过，请完成本章中的 TRY THIS 练习。

- [2] 编写一个程序，从输入中读取一个字符串，然后对读取的每个字符，在一行上打印出该字符及其整数值。

- [3] 如果我们将序列的中位数定义为“一个数，使得序列中位于它之前的元素数量正好等于位于它之后的元素数量”，则修复 §3.6.3 中的程序，使其始终输出一个中位数。提示：中位数不必是序列的一个元素。

- [4] 将一组 double 值读入 vector。将每个值视为给定路线上两个城市之间的距离。计算并打印总距离（所有距离之和）。找出并打印两个相邻城市之间的最小距离和最大距离。找出并打印两个相邻城市之间的平均距离。

- [5] 编写一个程序来玩数字猜谜游戏。用户想一个 1 到 100 之间的数字，你的程序通过提问来猜出这个数字（例如，“你想的数字小于 50 吗？”）。你的程序应该能在不超过七个问题后找出这个数字。

- [6] 编写一个充当非常简单计算器的程序。你的计算器应该能够处理两个输入值上的四个基本数学运算——加、减、乘、除。你的程序应该提示用户输入三个参数：两个 double 值和一个表示运算的字符。如果输入参数是 35.6、24.1 和 ‘+’，程序输出应为 The sum of 35.6 and 24.1 is 59.7。在第 5 章和第 6 章中，我们将探讨一个更复杂的简单计算器。

- [7] 创建一个包含十个字符串值“zero”、“one”、...“nine”的 vector。在一个程序中使用它，将数字转换为相应的拼写形式；例如，输入 7 输出 seven。让同一个程序，使用相同的输入循环，将拼写形式的数字转换为数字形式；例如，输入 seven 输出 7。

- [8] 修改练习 6 中的“小型计算器”，使其接受（仅）以数字或拼写形式书写的个位数。

- [9] 有一个古老的故事，皇帝想感谢国际象棋的发明者，并请发明者开出奖赏。发明者要求为第一个方格给一粒米，第二个方格给两粒，第三个方格给四粒，以此类推，64 个方格每个都翻倍。这听起来可能很谦虚，但帝国里并没有那么多米！编写一个程序，计算需要多少个方格才能给发明者至少 1000 粒米、至少 1,000,000 粒米和至少 1,000,000,000 粒米。你当然需要一个循环，可能还需要一个 int 来跟踪当前在第几个方格，一个 int 来保存当前方格上的米粒数，以及一个 int 来跟踪所有前面方格上的米粒数。我们建议你在循环的每次迭代中输出所有变量的值，以便你可以看到发生了什么。

- [10] 尝试计算上述练习 9 中发明者要求的米粒数量。你会发现这个数字太大，int 或 double 都无法容纳。观察当数字太大无法作为 int 和 double 精确表示时会发生什么。你可以计算确切米粒数的最大方格数是多少（使用 int）？你可以计算近似米粒数的最大方格数是多少（使用 double）？

- [11] 编写一个玩“石头剪刀布”游戏的程序。如果你不熟悉这个游戏，请做一些研究（例如，在网上使用 Google 搜索）。研究是程序员的常见任务。使用 switch 语句来解决这个练习。此外，机器应该给出随机答案（即随机选择下一个石头、剪刀或布）。真正的随机性目前太难提供，所以只需构建一个带有值序列的 vector 来用作“下一个值”。如果你只是将 vector 内置到程序中，它将始终玩同样的游戏，所以也许你应该让用户输入一些值。尝试变体，使用户不太容易猜出机器下一步会出什么招。





- 创建一个程序，找出 1 到 100 之间的所有质数。一种方法是编写一个函数来检查一个数是否为质数（即，看该数能否被比它小的质数整除），使用按顺序排列的质数向量（所以如果向量名为 primes，则 primes[0]==2，primes[1]==3，primes[2]==5，等等）。然后编写一个从 1 到 100 的循环，检查每个数是否为质数，并将找到的每个质数存储在向量中。编写另一个循环来列出你找到的质数。你可以通过将你的质数向量与 primes 进行比较来检查结果。将 2 视为第一个质数。

- 创建一个程序，找出 1 到 100 之间的所有质数。有一种经典方法叫做“埃拉托斯特尼筛法”。如果你不了解该方法，请上网查阅。使用此方法编写你的程序。

- 编写一个程序，读取输入值 n，然后找出前 n 个质数。

- 在该练习中，你编写了一个程序，给定一系列数字，找出该系列的最大值和最小值。在序列中出现次数最多的数字称为众数。创建一个程序，找出一组正整数的众数。

- 编写一个程序，找出一组字符串的最小值、最大值和众数。

- 编写一个程序来求解一元二次方程。一元二次方程的形式为 ax^2 + bx + c = 0。如果你不知道求解此类表达式的公式，请进行一些研究。请记住，在程序员能教会计算机如何求解问题之前，研究如何求解问题往往是必要的。为用户输入的 a、b 和 c 使用双精度浮点数。由于一元二次方程有两个解，请输出 x1 和 x2。

- 编写一个程序，首先输入一组姓名-数值对，例如 Joe 17 和 Barbara 22。对于每对，将姓名添加到名为 names 的向量中，将数字添加到名为 scores 的向量中（在对应位置，因此如果 names[7]=="Joe"，则 scores[7]=17）。使用 NoName 0 终止输入。检查每个姓名是否唯一，如果输入了重复的姓名，则显示错误消息并终止。逐行输出所有 (姓名,分数) 对，每行一对。

- 修改上一练习中的程序，以便在输入姓名-数值对后，程序会询问数值。在循环中，当你输入一个姓名时，程序将输出对应的分数或“未找到姓名”。

- 修改上一练习中的程序，以便在输入姓名-数值对后，程序会询问姓名。在循环中，当你输入一个数值时，程序将输出所有具有该分数的姓名或“未找到分数”。

## 后记

从哲学角度来看，你现在可以做计算机能做的一切事情——其余的只是细节！这其中表明了“细节”的价值和实践技能的重要性，因为很明显你作为程序员才刚刚起步。但我们是认真的。迄今介绍的工具确实允许你使用任意数量的变量（包括向量和字符串）来表达每一种计算，你有算术运算和比较，还有选择和迭代。每一种计算都可以使用这些原语来表达。你有文本和数字输入与输出，并且每个输入或输出都可以表示为文本（甚至图形）。你甚至可以将计算组织为一组命名函数。你剩下要做的“只是”学习编写好程序，即编写正确、可维护且效率合理的程序。重要的是，你必须努力以合理的精力学会这样做。

本页故意留空

## 错误！

> 我意识到，从今以后，我生命中很大一部分时间
> 将用于发现和
> 改正我自己的错误。
> – 莫里斯·威尔克斯，1949

在本章中，我们讨论程序的正确性、错误和错误处理。如果你是真正的新手，有时会觉得讨论有些抽象，有时又痛苦地详细。错误处理真的能这么重要吗？是的，在你编写出他人愿意使用的程序之前，你总会以某种方式学到这一点。我们试图向你展示“以程序员的方式思考”意味着什么。它结合了相当抽象的策略与对细节和替代方案的细致分析。

- 4.1 简介
- 4.2 错误来源
- 4.3 编译时错误
- 语法错误；类型错误
- 4.4 链接时错误
- 4.5 运行时错误
- 调用者处理错误；被调用者处理错误；错误报告
- 4.6 异常
- 错误参数；范围错误；错误输入
- 4.7 避免和查找错误
- 估计；调试；断言；测试；随机数

### 4.1 简介

我们在前几章中反复提到错误，并且——在完成练习和一些习题后——你大概明白为什么。在开发程序时，错误无法避免，但最终程序必须没有错误，或者至少没有我们认为不可接受的错误。

- 对错误有多种分类方式。例如：
  - 编译时错误：编译器发现的错误。我们可以根据它们违反的语言规则进一步分类编译时错误，例如：
    - 语法错误
    - 类型错误
  - 链接时错误：链接器在尝试将目标文件合并为可执行程序时发现的错误。
  - 运行时错误：运行中的程序通过检查发现的错误。我们可以将运行时错误进一步分类为
    - 计算机（硬件和/或操作系统）检测到的错误
    - 库（例如，标准库）检测到的错误
    - 用户代码检测到的错误
  此类错误也称为逻辑错误。

这个列表实际上有点过于乐观。我们“忘记”提到两种最棘手的错误：

- 未检测到的逻辑错误导致崩溃或错误结果。
- 用户需要与代码提供的内容之间的不匹配。

说程序员的工作是消除所有错误，这很诱人。那当然是理想状态，但往往不可行。事实上，对于现实世界中的程序，很难确切知道“所有错误”是什么意思。如果我们在你的程序运行时拔掉电源线，那算是你应该处理的错误吗？在许多情况下，答案是“显然不是”，但如果我们谈论的是医疗监控程序或电话交换机的控制程序呢？在这些情况下，用户有理由期望，即使你的计算机断电或宇宙射线损坏了保存你程序的内存，你的程序所在系统中的某些东西也会做出合理的反应。关键问题变成了：

我的程序应该检测到那个错误吗？

- 对所有合法输入都应产生所需结果
- 对所有非法输入都应给出合理的错误消息
- 无需担心硬件故障
- 无需担心系统软件故障
- 在发现错误后允许终止

基本上，假设 3、4 或 5 不成立的所有程序都可以被视为高级程序，超出了本书的范围。然而，假设 1 和 2 包含在基本专业精神的定义中，而专业精神是我们的目标之一。即使我们不能 100% 达到那个理想，它也必须是理想。

当我们编写程序时，错误是自然且不可避免的；问题是：我们如何处理它们？我们猜测，在开发严肃软件时，避免、查找和纠正错误需要占据 90% 或更多的精力。对于安全关键程序，精力可能更多。对于小程序，你可以做得好得多；另一方面，如果你马虎大意，很容易做得更差。

基本上，我们提供三种生成可接受软件的方法：

- 组织软件以最大限度地减少错误。
- 通过调试和测试消除我们犯的大部分错误。
- 确保剩余的错误不严重。

这些方法中没有一种能够单独完全消除错误；我们必须同时使用这三种方法。

经验在生成可靠程序方面至关重要，即可以依赖的程序，它们以可接受的错误率做它们应该做的事情。请不要忘记，理想状态是我们的程序总是做正确的事情。我们通常只能近似于那个理想，但这不是不努力尝试的借口。

### 4.2 错误来源

以下是一些错误来源：

- **规格说明不佳：** 如果我们对程序应该做什么不够具体，我们不太可能充分审查“暗角”并确保所有情况都得到处理（即，每个输入都给出正确答案或适当的错误消息）。
- **不完整的程序：** 在开发过程中，显然存在我们尚未处理的情况。这是不可避免的。我们必须努力做到知道何时已经处理了所有情况。
- **意外参数：** 函数接受参数。如果给函数一个我们不处理的参数，我们就有问题了。一个示例是用 –1.2 调用标准库平方根函数：sqrt(–1.2)。由于 sqrt() 的 double 返回 double，不存在可能的正确返回值。§4.5 和 §4.7.3.1 讨论了此类问题。
- **意外输入：** 程序通常读取数据（来自键盘、文件、GUI、网络连接等）。程序对这类输入做出许多假设，例如，用户将输入一个数字。如果用户输入“aw, shut up！”而不是预期的整数怎么办？§4.5 和 §9.4 讨论了此类问题。
- **意外状态：** 大多数程序会保留大量数据（“状态”）供系统不同部分使用。示例包括地址列表、电话簿和温度读数向量。如果此类数据不完整或错误怎么办？程序的各个部分仍必须处理。PPP.26.3.5 讨论了此类问题。
- **逻辑错误：** 即代码根本没有做它应该做的事情；我们只需找出并修复此类问题。§5.6 和 §5.7 提供了查找此类问题的示例。

此列表具有实际用途。在考虑程序进展到何种程度时，我们可以将其用作检查清单。在考虑了所有这些潜在错误来源之前，没有一个程序是完整的。事实上，从项目一开始就将它们牢记在心是明智的，因为一个不考虑错误就随意拼凑起来的程序，几乎不可能在没有严重重写的情况下找出并删除其错误。





### 4.3 编译时错误

当你编写程序时，编译器是你抵御错误的第一道防线。在生成代码之前，编译器会分析代码以检测语法错误和类型错误。只有当它发现程序符合语言规范时，才会允许你继续。编译器发现的许多错误只是由拼写错误或源代码编辑不完整引起的“低级错误”。其他错误则源于我们对程序各部分交互方式理解中的缺陷。对初学者来说，编译器常常显得吹毛求疵，但当你学会使用语言设施——尤其是类型系统——来直接表达你的想法时，你会开始欣赏编译器检测问题的能力，否则这些问题会让你花费数小时进行枯燥的错误查找。

作为示例，我们将查看这个简单函数的一些调用：

```
int area(int length, int width); // calculate area of a rectangle
```

#### 4.3.1 语法错误

如果我们这样调用 area() 会怎样：

```
int s1 = area(7,2);    // error: ) missing
int s2 = area(7,2);    // error: ; missing
int s3 = area(7,2);    // error: Int (with a capitalized 'I') is not a type
int s4 = area(7,2);    // error: non-terminated character ; terminating ' is missing
```

那些行中的每一行都有一个语法错误；也就是说，它们根据 C++ 语法结构不正确，因此编译器会拒绝它们。不幸的是，语法错误并不总是能以你（程序员）容易理解的方式报告。这是因为编译器可能需要读取比错误位置更远的内容才能确定确实存在错误。其影响是，尽管语法错误通常完全是微不足道的（一旦你发现错误，你往往会很难相信自己会犯这样的错误），但报告往往晦涩难懂，偶尔会指向程序中更后面的行。因此，对于语法错误，如果你在编译器指出的行中没有发现任何问题，也要查看程序中更早的行。

请注意，编译器不知道你想要做什么，因此它无法根据你的意图报告错误，只能根据你所做的操作报告错误。例如，鉴于上面 s3 声明中的错误，编译器不太可能说 You misspelled int; don’t capitalize the i。相反，它会说类似 'Syntax error: missing ';' before identifier 's3' 's3' missing storage class or type identifiers 'Int' missing storage-class or type identifiers 这样的内容。

这些消息在你习惯之前往往晦涩难懂，并且使用的词汇可能难以理解。不同的编译器对同一段代码可能会给出截然不同的错误消息。幸运的是，你很快就会习惯阅读此类内容。毕竟，快速浏览那些晦涩的行可以理解为

在 s3 之前存在语法错误，它与 int 或 s3 的类型有关。鉴于此，找到问题并非难事。

> 试试这个
> 尝试编译这些示例，看看编译器如何响应。

#### 4.3.2 类型错误

一旦你消除了语法错误，编译器就会开始报告类型错误；也就是说，它会报告你为变量、函数等声明（或忘记声明）的类型，与你赋给它们、作为函数参数传递的值或表达式的类型之间的不匹配。例如：

```
int x0 = area(7,2);      // error: undeclared function
int x1 = area(7);        // error: wrong number of arguments
int x2 = area("seven",2); // error: 1st argument has a wrong type
```

让我们考虑这些错误。

- 对于 area(7,2)，我们将 area 拼写错误为 arena，因此编译器认为我们想要调用名为 arena 的函数。（它还能“想”什么呢？我们就是这么说的。）假设不存在名为 arena() 的函数，你将收到一条关于未声明函数的错误消息。如果存在名为 arena 的函数，并且该函数接受 (7,2)，那么你就有更严重的问题了：程序将编译通过，但会执行你意想不到的操作（这是一个逻辑错误；参见 §4.5）。

- 对于 area(7)，编译器检测到参数数量错误。在 C++ 中，每个函数调用都必须提供预期数量的参数，类型正确，顺序正确。当类型系统被适当使用时，这可以成为避免运行时错误（§12.1）的强大工具。

- 对于 area("seven")，你可能希望计算机查看 "seven" 并明白你指的是整数 7。它不会。如果函数需要整数，你不能给它一个字符串。C++ 不支持隐式类型转换（参见 §2.9），但 string 到 int 除外。编译器不会试图猜测你的意思。对于 area("Hovel lane",2)、area(7.2") 和 area("sieben","dos")，你会期望什么结果？

这些只是几个示例。编译器还会为你发现更多错误。

> 试试这个
> 尝试编译这些示例，看看编译器如何响应。自己再想几个错误并尝试那些。

当你使用编译器时，你会希望它足够聪明，能够理解你的意思；也就是说，你希望它报告的一些错误并非错误。这是很自然的。更令人惊讶的是，随着经验的积累，你会开始希望编译器拒绝更多代码，而不是更少。考虑：

```
int x4 = area(10,-7);      // OK: but what is a rectangle with a width of minus 7?
int x5 = area(10.7,9.3);   // OK: but calls area(10,9)
char x6 = area(100,9999);  // OK: but truncates the result
```

对于 x4，我们没有收到编译器的任何错误消息。从编译器的角度来看，area(10,-7) 没问题：area() 要求两个整数，你给了它；没有人说过这些参数必须是正数。

对于 x5，一个好的编译器会警告将浮点值 10.7 和 9.3 截断为整数 10 和 9（参见 §2.9）。然而，（古老的）语言规则规定你可以将 double 隐式转换为 int，因此编译器不允许拒绝调用 area(10.7,9.3)。如果你确实想要缩小类型，请显式进行（§7.4.7）。

随着经验的积累，你将学会如何充分利用编译器检测错误的能力，并规避其已知的弱点。然而，不要过度自信：“我的程序编译通过”并不意味着它会正确运行。即使它运行了，起初也通常会给出错误的结果，直到你找到逻辑中的缺陷。

此外，还有许多工具可以通过检测和报告那些不明显违反语言规则但我们希望捕获的结构来提供帮助。许多此类工具是领域特定的，因为在一种程序中可接受的内容在另一种程序中可能不可接受。强制执行 C++ Core Guidelines [CG] 的程序就是此类工具的示例。

### 4.4 链接时错误

程序由几个单独编译的部分组成，称为翻译单元或模块。程序中的每个函数在使用它的每个翻译单元中都必须声明为完全相同的类型。每个函数在程序中也必须且只能定义一次。如果违反其中任何一条规则，链接器将报错。我们将在 §7.6 和 §7.7 中讨论如何避免链接时错误。目前，这里是一个可能出现典型链接器错误的程序示例：

```
int area(int length, int width);    // calculate area of a rectangle

int main()
{
    int x = area(2,3);
}
```

除非有人在另一个源文件中定义了 area() 并将该源文件生成的代码与此代码链接，否则链接器会抱怨它没有找到 area() 的定义。

area() 的定义必须具有完全相同的类型（返回类型和参数类型，与我们在文件中使用的一样），即：

```
int area(int x, int y) { /* ... */ }    // "our" area()
```

同名但类型不同的函数不会匹配，并将被忽略：

```
double area(double x, double y) { /* ... */ }    // not "our" area()
int area(int x, char y) { /* ... */ }    // not "our" area()
```

请注意，拼写错误的函数名通常不会导致链接器错误。相反，当编译器看到对未声明函数的调用时，会立即报错。这是件好事：编译时错误比链接时错误更早被发现，并且通常更容易修复。

如上所述，函数的链接规则也适用于程序中的所有其他实体，例如变量和类型：给定名称的实体必须且只能有一个定义，但可以有许多声明，并且所有声明都必须在其类型上完全一致。另请参见 §7.2 和 §7.3。





### 4.5 运行时错误

一旦我们消除了最初的编译器和链接器错误，程序就能运行。通常，接下来发生的情况是没有产生任何输出，或者程序产生的输出完全错误。这可能由多种原因引起。也许你对底层程序逻辑的理解有误；也许你没有写出你以为自己写的内容；或者你在某个 if 语句中犯了一些“愚蠢的错误”，诸如此类。这类逻辑错误通常是最难发现和消除的，因为在这个阶段，计算机完全按照你的要求去做。你现在的任务是弄清楚你写的为什么不是你真正想要的。基本上，计算机是一个非常快的傻瓜。它完全按照你告诉它的去做，而这可能非常令人谦卑。当你编写程序时，你能够发现错误，但一旦在运行时捕获了错误，并不总是容易知道该如何处理。考虑：

```
int area(int length, int width)
// calculate area of a rectangle
{
    return length*width;
}
```

```
int framed_area(int x, int y)
// calculate area within frame
{
    return area(x-2,y-2);
}
```

```
void test(int x, int y, int z)
{
    int area1 = area(x,y);
    int area2 = framed_area(1,z);
    int area3 = framed_area(y,z);
    double ratio = double(area1)/area3; // convert to double to get floating-point division
    // ...
}
```

我们知道，一个整数除以另一个整数会得到一个整数结果（§2.4），因此，我们没有直接使用 area1/area3，而是将 area1 转换为 double 以获得正确的比率。

```
int main()
{
    test(-1,2,3);
}
```

我们将值 -1、2 和 3 的定义与它们在 test() 中的使用分离开来，以使问题对人类读者来说不那么明显，并且更难被编译器检测。然而，这些调用导致表示面积的负值被赋给 area1 和 area2。我们应该接受这些错误的结果吗？它们违反了大多数数学和物理概念。如果不应该，谁应该检测错误：area() 的调用者还是函数本身？又该如何报告此类错误？

在回答这些问题之前，请看上面代码中比率的计算。它看起来足够无害。你注意到有什么问题了吗？如果没有，再看一遍：area3 将为 0，因此 double(area1)/area3 会除以零。这会导致一个由硬件检测到的错误，并伴随一些与硬件相关的晦涩消息终止程序。如果你不检测并合理处理运行时错误，你——或你的用户——将不得不处理此类错误。大多数人对此类“硬件违规”容忍度很低，因为对于不熟悉该程序的任何人来说，提供的所有信息都是“某处出了问题！”这不足以采取任何建设性行动，因此我们会感到愤怒，并想对提供程序的人大吼大叫。

那么，让我们来解决 area() 的参数错误问题。我们有两个明显的选择：

- 让 area() 的调用者处理错误的参数。
- 让 area()（被调用的函数）处理错误的参数。

#### 4.5.1 调用者处理错误

让我们先尝试第一个选择（“用户需自行小心！”）。如果 area() 是一个我们无法修改的库中的函数，这就是我们不得不选择的方案。好歹，这是最常见的方法。

在 main() 中保护对 area(x,y) 的调用相对容易：

```
if (x<=0)
    error("non-positive x");
if (y<=0)
    error("non-positive y");
int area1 = area(x,y);
```

实际上，唯一的问题是如果发现错误该怎么办。在这里，我们调用了一个名为 error() 的函数，我们假设它会做一些合理的事情。事实上，在 PP_support 中，我们提供了一个 error()，默认情况下它会以系统错误消息加上我们作为参数传递给 error() 的字符串来终止程序。如果你更喜欢编写自己的错误消息或采取其他操作，你可以捕获 runtime_error（§4.6.3、§6.3、§6.7）。这种方法对大多数学生程序来说已经足够，并且是一种可用于更复杂错误处理的风格示例。

如果我们不需要为每个参数提供单独的错误消息，我们可以简化：

```
if (x<=0 || y<=0)       // if means 'or'
    error("non-positive area argument");
int area1 = area(x,y);
```

为了完整地保护 area() 免受错误参数的影响，我们必须处理通过 framed_area() 进行的调用。我们可以写

```
if (x<=2)
    error("non-positive 2nd area argument called by framed_area()");
int area2 = framed_area(1,z);
...
if (y<=2 || z<=2)
    error("non-positive area argument called by framed_area()");
int area3 = framed_area(y,z);
```

这很混乱，但还有根本性的问题。我们之所以能这样写，只是因为确切地知道 framed_area() 如何使用 area()。我们必须知道 framed_area() 从每个参数中减去了 2。我们不应该需要知道这些细节！如果有人将 framed_area() 修改为使用 1 而不是 2 怎么办？这样做的人将不得不查看 framed_area() 的每个调用，并相应地修改错误检查代码。这种代码被称为“脆弱”的，因为它很容易出错。这也是“魔法常量”（§3.3.1）的一个示例。我们可以通过给 framed_area() 减去的值命名来使代码不那么脆弱：

```
constexpr int frame_width = 2;

int framed_area(int x, int y)
// calculate area within frame
{
    return area(x-frame_width,y-frame_width);
}
```

该名称可以被调用 framed_area() 的代码使用：

```
if (x-frame_width<=0 || z-frame_width<=0)
    error("non-positive argument for area() called by framed_area()");
int area2 = framed_area(1,z);
if (y-frame_width<=0 || z-frame_width<=0)
    error("non-positive argument for area() called by framed_area()");
int area3 = framed_area(y,z);
```

看看那段代码！你确定它是正确的吗？你觉得它漂亮吗？它易读吗？实际上，我们觉得它非常丑陋（因此容易出错）。我们将代码的大小增加了三倍多，并暴露了 framed_area() 的实现细节。一定有更好的方法！

看看原始代码：

```
int area2 = framed_area(1,z);

int area3 = framed_area(y,z);
```

它可能是错误的，但至少我们可以看到它本意要做什么。如果我们将检查放在 framed_area() 内部，就可以保留这段代码。

#### 4.5.2 被调用者处理错误

在 framed_area() 内部检查有效参数很容易，error() 仍然可以用来报告问题：

```
int framed_area(int x, int y)
// calculate area within frame
{
    constexpr int frame_width = 2;
    if (x-frame_width<=0 || y-frame_width<=0)
        error("non-positive argument called by framed_area()");
    return area(x-frame_width,y-frame_width);
}
```

这相当不错，我们不再需要为 framed_area() 的每个调用编写测试。对于在大型程序中调用 500 次的有用函数，这可能是一个巨大的优势。此外，如果错误处理有任何变化，我们只需在一个地方修改代码。

请注意一件有趣的事情：我们几乎不自觉地从“调用者必须检查参数”的方法滑向了“函数必须检查其自身参数”的方法（后者也称为“被调用者检查”，因为被调用的函数通常被称为“被调用者”）。后一种方法的一个好处是，参数检查代码位于一个地方。我们不必在整个程序中搜索调用。此外，那个地方正是参数将被使用的地方，因此我们进行检查所需的所有信息都很容易获得。

```
int area(int length, int width)
    // calculate area of a rectangle
{
    if (length<=0 || width<=0)
        error("non-positive area argument");
    return length*width;
}
```

这将捕获对 area() 的所有调用中的错误，因此我们不再需要在 framed_area() 中检查。不过，我们可能希望这样做，以获得更好、更具体的错误消息。

在函数中检查参数似乎很简单，那么为什么人们不总是这样做呢？对错误处理的不关注是一个答案，粗心大意是另一个，但也有值得尊重的原因：

- 我们无法修改函数定义：该函数位于一个出于某种原因无法更改的库中。也许它被其他人使用，而他们不认同我们关于什么是良好错误处理的观念。也许它由他人拥有，而你没有源代码。也许它位于一个库中，该库会定期发布新版本，因此如果你在自己的副本中做了更改，你就必须为库的每个新版本重复你的更改。
- 被调用的函数不知道在出错时该怎么办：这通常是库函数的情况。库编写者可以检测到错误，但只有你（调用者）知道当发生错误时该怎么做。
- 被调用的函数不知道它是从哪里被调用的：当你收到错误消息时，它会告诉你有什么地方出了问题，但不会告诉你执行的程序是如何到达那个点的。有时，你希望错误消息更具体。
- 性能：对于小函数，检查的成本可能高于计算结果的成本。例如，这就是 area() 的情况，检查还使函数的大小增加了一倍多（即需要执行的机器指令数量，而不仅仅是源代码的长度）。对于某些程序，这可能至关重要，尤其是当相同的信息在函数相互调用、或多或少不变地传递信息时被反复检查。

那么你应该怎么做呢？除非你有充分的理由不这样做，否则请在函数中检查你的参数。

在考察了几个相关主题之后，我们将回到 §4.6.1 中如何处理错误参数的问题。





#### 4.5.3 错误报告

让我们考虑一个略有不同的问题：一旦你检查了一组参数并发现了一个错误，你应该怎么做？有时你可以返回一个“错误值”。例如：

```
char ask_user(string question)
// ask user for a yes-or-no answer;
// return 'b' to indicate a bad answer (i.e., not yes or no)
{
    cout << question << "? (yes or no)";
    string answer;
    cin >> answer;
    if (answer=="y" || answer=="yes")
        return 'y';
    if (answer=="n" || answer=="no")
        return 'n';
    return 'b'; // 'b' for "bad answer"
}
```

```
int area(int length, int width)
// calculate area of a rectangle;
// return -1 to indicate a bad argument
{
    if (length<=0 || width<=0)
        return -1;
    return length*width;
}
```

这样一来，我们可以让被调用函数进行详细检查，同时让每个调用者按需处理错误。这种方法看起来似乎可行，但它有几个问题，使得在许多情况下无法使用：

- 现在被调用函数和所有调用者都必须进行测试。调用者只需做一个简单的测试，但仍然必须编写该测试，并决定如果测试失败该怎么办。
- 调用者可能忘记测试。这可能导致程序后续出现不可预测的行为。
- 许多函数没有“额外”的返回值可用于指示错误。例如，一个从输入读取整数的函数（如 cin 的 operator>>）显然可以返回任何 int 值，因此没有 int 值可用于指示失败。

上面的第二种情况——调用者忘记测试——很容易导致意外。例如：

```
int f(int x, int y, int z)
{
    int area1 = area(x,y);
    if (area1<0)
        error("non-positive area");
    int area2 = framed_area(1,z);
    int area3 = framed_area(y,z);
    double ratio = double(area1)/area3;
    // ...
}
```

你看到错误了吗？这种错误很难找到，因为没有明显的“错误代码”可供检查：错误在于缺少测试。

> 试试这个
> 用各种值测试这个程序。打印出 area1、area2、area3 和 ratio 的值。插入更多测试，直到捕获所有错误。你怎么知道你捕获了所有错误？这不是一个陷阱问题。在这个特定示例中，你可以给出一个有效的论证来证明已捕获所有错误。

还有另一种解决该问题的方法：使用异常。

### 4.6 异常

像大多数现代编程语言一样，C++ 提供了一种帮助处理错误的机制：异常。其基本思想是将错误的检测（应在被调用函数中完成）与错误的处理（应在调用函数中完成）分开，同时确保检测到的错误不能被忽略；也就是说，异常提供了一种机制，使我们能够结合迄今所探讨的各种错误处理方法的优点。没有什么能让错误处理变得容易，但异常使其更容易。

基本思想是，如果一个函数发现了它无法处理的错误，并且不能指望其直接调用者来处理，它就不会正常返回；相反，它会抛出一个指示出了什么问题的异常。任何直接或间接的调用者都可以捕获异常，也就是说，指定如果被调用代码使用了 throw 时该怎么做。一个函数通过使用 try-block（如下一小节所述）来表达对异常的兴趣，并在 try-block 的 catch 部分中列出它想要处理的异常类型。如果没有调用者捕获异常，程序将终止。

我们将在稍后（§18.3、§18.4、§18.5）再次讨论异常，以了解如何以更高级的方式使用它们。目前，只需使用它们来报告无法在本地处理的错误。也就是说，对被视为“异常”的错误使用异常。这并不意味着函数无法处理的每个问题。例如，当我们尝试打开一个文件时，文件不可用或无法以我们请求的方式使用并不算异常。因此，尝试打开文件的函数必须准备好处理此类错误；参见 §9.3。

#### 4.6.1 错误的参数

下面是使用异常的 area() 版本：

```cpp
class Bad_area { }; // a type specifically for reporting errors from area()

int area(int length, int width)
// calculate area of a rectangle;
// throw a Bad_area exception in case of a bad argument
{
    if (length<=0 || width<=0)
        throw Bad_area{};
    return length*width;
}
```

也就是说，如果参数没问题，我们像往常一样返回面积；如果有问题，我们使用 throw 退出 area()，希望某个 catch 能提供适当的响应。Bad_area 是我们定义的一种新类型，其唯一目的是从 area() 中抛出某个唯一的东西，以便某个 catch 能将其识别为 area() 抛出的那种异常。用户定义的类型（类和枚举）将在第 9 章讨论。符号 Bad_area{} 的意思是“创建一个类型为 Bad_area 的对象，使用默认值”，因此 throw Bad_area{} 的意思是“创建一个类型为 Bad_area 的对象并抛出它。”

```cpp
void test(int x, int y, int z)
{
    int area1 = area(x,y);
    int area2 = framed_area(1,z);
    int area3 = framed_area(y,z);
    double ratio = area1/area3;
}

int main()
{
    try {
        test(-1,2,4);
    }
    catch (Bad_area) {
        cout << "Oops! bad arguments to area()\n";
    }
}
```

首先要注意的是，这处理了所有对 area() 的调用，包括 main() 中的调用以及通过 framed_area() 的两次调用。其次，要注意的是错误的处理与错误的检测被清晰地分开了：main() 不知道哪个函数执行了 throw Bad_area()，而 area() 也不知道哪个函数（如果有的话）关心捕获它抛出的 Bad_area 异常。这种分离在使用许多库编写的大型程序中尤其重要。在这样的程序中，没有人可以“通过在需要的地方放置一些代码来处理错误”，因为没有人愿意同时修改应用程序和所有库中的代码。

#### 4.6.2 超出范围的错误

大多数现实世界的代码都处理数据集合；也就是说，它使用各种表格、列表等数据元素来完成工作。在 C++ 的语境下，我们通常将“数据集合”称为容器。最常见且最有用的标准库容器是我们在 §3.6 中介绍的 vector。vector 保存若干元素，我们可以通过调用 vector 的 size() 成员函数来确定该数量。一般表示法 [low:high) 表示从 low 到 high–1 的索引，即包括 low 但不包括 high。

![](img/6af7720f6819df1efc73b9c641320024_107_0.png)

如果我们尝试使用一个索引（下标）不在有效范围 [0:v.size()) 内的元素会怎样？在回答这个问题之前，我们应该提出另一个问题：

你为什么要这么做？

毕竟，你知道 v 的下标应该在范围 [0,v.size()) 内，所以只要确保总是如此就行！碰巧的是，说起来容易，做起来有时却很难。考虑这段看似合理的代码：

```cpp
vector<int> v;
for (int i; cin>>i;)        // i a vector of ints
    v.push_back(i);         // get values
for (int i = 0; i<v.size(); ++i)    // print values
    cout << "v[" << i << "] == " << v[i] << "\n";
```

你看到错误了吗？请在继续阅读前先试着找出来。这并不是一种罕见的错误。我们自己也犯过这样的错误——尤其是深夜疲惫的时候。当你疲惫或匆忙时，错误总是更常见。我们使用 0 和 size() 来尝试确保在执行 v[i] 时 i 始终在范围内。

![](img/6af7720f6819df1efc73b9c641320024_108_0.png)

不幸的是，我们犯了一个错误。看那个 for 循环：终止条件是 i<=v.size()，而不是正确的 i<v.size()。这有不幸的后果：如果我们读入五个整数，我们会尝试写出六个。我们尝试读取 v[5]，这超出了 vector 的末尾一个位置。这种错误非常常见且“著名”，以至于有几个名称：它是离一错误的一个例子，是范围错误，因为索引（下标）不在 vector 要求的范围内，也是边界错误，因为索引不在 vector 的限制（边界）之内。

为什么我们没有使用范围 for 语句来表达那个循环？使用范围 for 时，我们不会搞错循环的结束。然而，对于这个循环，我们不仅想要每个元素的值，还想要索引（下标）。范围 for 不会在不付出额外努力的情况下提供这些。

下面是一个更简单的版本，它产生与循环相同的范围错误：

```cpp
vector<int> v(5);
int x = v[5];
```

然而，我们怀疑你是否会认为这很现实且值得认真关注。

那么，当我们犯这种范围错误时，实际会发生什么呢？vector 的下标操作知道 vector 的大小，因此可以进行检查（我们使用的 vector 确实如此；参见 §3.6 和 §18.3）。如果该检查失败，下标操作会抛出类型为 out_of_range 的异常。因此，如果上面的离一错误代码是一个捕获异常的程序的一部分，我们至少会得到一个不错的错误消息：

```cpp
int main()
{
try {
    vector<int> v;        // a vector of ints
    for (int x; cin>>x; )
        v.push_back(x);   // set values
    for (int i = 0; i<=v.size(); ++i) // print values
        cout << "v[" << i << "] == " << v[i] << "\n";
}
```



```cpp
catch (out_of_range) {
    cerr << "Oops! Range error\n";
    return 1;
}
```

```cpp
catch (...) { // catch all other exceptions
    cerr << "Exception: something went wrong\n";
    return 2;
}
```

请注意，范围错误实际上是我们在§4.5.2中讨论的参数错误的一种特殊情况。我们不信任自己能始终如一地检查vector索引的范围，因此让vector的下标操作替我们完成这项工作。出于我们概述的原因，vector的下标函数（称为vector::operator[]）通过抛出异常来报告发现错误。它还能做什么呢？它完全不知道在发生范围错误时我们希望发生什么。vector的作者甚至无法知道vector代码将成为哪些程序的一部分。

#### 4.6.3 错误输入

我们将把如何处理错误输入的详细讨论推迟到§9.4。但是，一旦检测到错误输入，就会使用与参数错误和范围错误相同的技术和语言特性来处理。在这里，我们只展示如何判断输入操作是否成功。考虑读取一个浮点数：

```cpp
double d = 0;
cin >> d;
```

我们可以通过测试cin来判断上一次输入操作是否成功：

```cpp
if (cin) {
    // ... all is well, and we can try reading again ...
} else {
    // ... the last read didn't succeed, so we take some other action ...
}
```

该输入操作失败有几种可能的原因。目前你应该关注的是，没有可供>>读取的double。

在开发的早期阶段，我们通常希望表明已经发现了一个错误，但尚未准备好对此做出任何特别巧妙的处理；我们只想报告错误并终止程序。后来，也许我们会回来做一些更合适的事情。例如：

```cpp
double some_function()
{
    double d = 0;
    cin >> d;
    if (!cin) error("couldn't read a double in 'some_function()'");
    // ... use d ...
}
```

条件!cin（“非cin”，即cin不处于良好状态）意味着之前对cin的操作失败了。

传递给error()的字符串随后可以打印出来，作为调试的帮助或向用户显示的消息。我们该如何编写error()才能在许多程序中有用？它不能返回一个值，因为我们不知道该如何处理那个值；相反，error()应该在将其消息写出后终止程序。此外，在退出之前，我们可能想采取一些次要操作，例如保持窗口存活足够长的时间以便我们读取消息。这是异常的一个明显用途（参见§6.3）。

标准库定义了几种异常类型，例如vector抛出的out_of_range。它还提供了runtime_error，这非常适合我们的需求，因为它持有一个可由错误处理程序使用的字符串。因此，我们可以这样编写简单的error()：

```cpp
void error(string s)
{
    throw runtime_error(s);
}
```

当我们想要处理runtime_error时，只需捕获它即可。对于简单的程序，在main()中捕获runtime_error是理想的：

```cpp
int main()
try {
    // ... our program ...
    return 0;     // 0 indicates success
}
catch (runtime_error& e) {
    cerr << "runtime error: " << e.what() << '\n';
    return 1;     // 1 indicates failure
}
```

调用e.what()从runtime_error中提取错误消息。catch(runtime_error& e) {中的&是一个指示，表示我们希望“按引用传递异常”。目前，请将此视为一个无关紧要的技术细节。在§7.4.5中，我们将解释按引用传递的含义。

请注意，我们用cerr而不是cout进行错误输出：cerr与cout完全一样，只是它用于错误输出。默认情况下，cerr和cout都写入屏幕，但cerr未经过优化，因此对错误更具鲁棒性，并且在某些操作系统上可以将其重定向到不同的目标，例如文件。使用cerr还有一个简单的效果，即记录我们写的内容与错误有关。因此，我们对错误消息使用cerr。

碰巧的是，out_of_range不是runtime_error，因此捕获runtime_error无法处理我们可能因滥用vector和其他标准库容器类型而得到的out_of_range错误。但是，out_of_range和runtime_error都是“异常”，因此我们可以捕获exception来同时处理两者：

```cpp
int main()
try {
    // our program
    return 0; // 0 indicates success
}
catch (exception& e) {
    cerr << "error: " << e.what() << '\n';
    return 1; // 1 indicates failure
}
catch (...) {
    cerr << "Oops: unknown exception!\n";
    return 2; // 2 indicates failure
}
```

我们添加了catch(...)来处理任何类型的异常。

通过单一类型exception（据说是两者的共同基类/超类型）来处理out_of_range和runtime_error两种类型的异常，是一种有用且通用的技术，我们将在第12章及其他地方探讨。

再次请注意，main()的返回值会传递给调用程序的“系统”。某些系统（如Linux）通常会使用该值，而其他系统（如Windows）通常会忽略它。零表示成功完成，main()的非零返回值表示某种失败。

当你使用error()时，通常希望传递两段信息来描述问题。在这种情况下，只需连接描述这两段信息的字符串。这种情况非常普遍，因此我们为此提供了error()的第二个版本：

```cpp
void error(string s1, string s2)
{
    throw runtime_error(s1+s2);
}
```

这种简单的错误处理暂时足够使用，直到我们的需求显著增加，以及我们作为设计师和程序员的娴熟程度相应提高。请注意，无论在通往错误的过程中进行了多少次函数调用，都可以独立使用error()：error()会找到最近的runtime_error catch，通常是main()中的那个。有关异常和error()的使用示例，请参见§6.3和§6.7。如果你不捕获异常，将会得到一个默认系统错误（即“未捕获异常”错误）。

试试这个

要了解未捕获异常错误的样子，请运行一个使用error()但不捕获任何异常的小程序。

### 4.7 避免和查找错误

我们知道我们第一次编写的程序不会完美。因此，我们必须培养发现问题并修复问题的技能（§4.7.1、§4.7.2、§4.7.4）。其中很大一部分是组织我们的代码，使错误更难隐藏（§7.3、§4.7.3）。

#### 4.7.1 估算

想象你编写了一个执行简单计算的程序，例如计算六边形的面积。你运行它，它给出的面积是-34.56。你立刻就知道这是错的。为什么？因为没有任何图形具有负面积。所以，你修复了那个错误（不管它是什么），得到了21.65685。这是对的吗？这就很难说了，因为我们并不确切记得六边形面积公式。在交付一个产生荒谬结果的程序而出丑之前，我们必须做的只是检查答案是否合理。在这种情况下，这很容易。六边形很像正方形。我们在纸上画一个正六边形，目测它大约是一个3乘3正方形的大小。这样的正方形面积是9。糟糕，我们的21.65685不可能是对的！所以我们再次检查程序，得到了10.3923。现在，这可能是对的了！

这里的一般观点与六边形无关。关键是，除非我们对正确答案会是什么样子有所了解——哪怕只是大致的——否则我们就不知道结果是否合理。始终问自己这个问题：

- 这个问题的答案合理吗？
- 我如何识别合理的结果？

在这里，我们并不问“确切答案是什么？”或“正确答案是什么？”那是我们编写程序来告诉我们的。我们只想知道答案不荒谬。只有在知道我们有一个合理的答案时，继续进一步工作才有意义。

估算是一门高尚的艺术，它结合了常识和应用于少数事实的一些非常简单的算术。有些人擅长在脑海中进行估算，但我们更喜欢在“信封背面”涂涂写写，因为我们发现这样不容易混淆。我们在这里称之为估算的是一套非正式技术，有时（幽默地）被称为*估测*，因为它们结合了一点猜测和一点计算。

试试这个

我们的六边形是正六边形，边长为2厘米。我们得出的答案对吗？只需做一次“信封背面”的计算。拿一张纸在上面涂涂写写。不要觉得这有失身份。许多著名科学家因能用铅笔和信封背面（或餐巾纸）得出近似答案而备受赞赏。这是一种能力——其实是一种简单的习惯——可以为我们节省大量时间和困惑。

通常，进行估算涉及估算进行正确计算所需但我们尚未拥有的数据。想象你必须测试一个估算城市间驾驶时间的程序。从纽约市到丹佛，15小时33分钟的驾驶时间合理吗？从伦敦到尼斯呢？为什么或为什么不？为了回答这些问题，你需要“猜测”哪些数据？通常，快速的网络搜索非常有帮助。例如，2000英里是纽约市到丹佛公路距离的一个不错的猜测，而要保持每小时130英里的平均速度既困难又违法，因此15小时是不合理的（15*130略小于2000）。你可以检查：我们高估了距离和平均速度，但对于合理性检查，我们不必完全正确；我们只需猜测得足够好即可。





## 试试看

估算那些驾车时间。同时，估算相应的飞行时间（使用普通商业航空旅行）。然后，尝试使用适当的来源（如地图和时刻表）来验证你的估算。我们会使用在线来源。

#### 4.7.2 调试

当你写完（草拟？）一个程序后，它会有错误。小程序偶尔也会在你第一次尝试时就编译并正确运行。但如果对于任何非完全平凡的程序都发生这种情况，你起初应该非常、非常怀疑。如果它真的第一次就正确运行了，就去告诉你的朋友并庆祝吧——因为这种情况一年也不会发生几次。

所以，当你写了一些代码后，你必须找出并删除错误。这个过程通常称为*调试*，而错误称为*bug*。*bug*一词常被认为起源于计算机仍由机架式电子管和继电器组成、占据整个房间的时代，电子设备中昆虫导致的硬件故障。有几个人因发现并将*bug*一词应用于软件错误而受到赞誉。其中最著名的是Grace Murray Hopper，COBOL编程语言的发明者（PPP.§22.2.2.2）。无论是谁在50多年前发明了这个术语，*bug*都很形象且无处不在。故意查找并删除错误的活动称为*调试*。

- 调试大致如下：
- [1] 让程序编译通过。
- [2] 让程序链接通过。
- [3] 让程序按预期运行。

基本上，我们一遍又一遍地经历这个序列：成百上千次，成千上万次，对于非常大的程序，年复一年地反复进行。每次出现问题时，我们都要找出问题原因并修复它。我认为调试是编程中最乏味、最浪费时间的方面，并在设计和编程过程中不遗余力地减少查找错误所花费的时间。其他人则觉得这种追寻过程令人兴奋，是编程的精髓——它可能和任何视频游戏一样令人上瘾，让程序员连续几天几夜地坐在电脑前（我可以从个人经验中证明这一点）。

以下是*不*该调试的方式：

```
while (the program doesn't appear to work) { // pseudo code
    Randomly look through the program for something that "looks odd"
    Change it to look better
}
```

我们为什么要提这个？这显然是一个成功率很低的糟糕算法。不幸的是，这种描述只是许多人深夜里感到特别迷茫和不知所措、尝试过“其他所有方法”后所做之事的略微夸张描写。调试中的关键问题是

*我怎么知道程序是否实际正确运行了？*

如果你能回答这个问题，那么你将面临一场漫长而乏味的调试会话，而你的用户很可能也会感到沮丧。我们不断回到这一点，因为任何有助于回答这个问题的东西都能最大限度地减少调试，并帮助生成正确且易于维护的程序。

基本上，我们希望设计程序，让错误无处藏身。这通常要求过高，但我们的目标是构建程序，以最大限度地降低出错机会，并最大限度地提高发现潜入错误的机会。

##### 4.7.2.1 实用调试建议

在写第一行代码之前就开始考虑调试。一旦你写了大量代码，就为时已晚，无法尝试简化调试了。

决定如何报告错误：“在main()中使用error()并捕获异常”（§4.6）将是本书中的默认答案。

让程序易于阅读，这样你才有机会发现错误：

- 为你的代码写好注释。这并不简单意味着“添加大量注释”。你不应该用英语说出那些用代码更好地说明的内容。相反，你应该在注释中——尽可能清晰简洁地说明——那些在代码中无法清晰表达的内容：
  - 程序的名称
  - 程序的目的
  - 谁写了这段代码以及何时写的
  - 版本号
  - 复杂代码片段应该做什么
  - 一般设计思路是什么
  - 源代码如何组织
  - 对输入做出了哪些假设
  - 代码中哪些部分仍然缺失，哪些情况尚未处理
  - 对支持材料的引用（例如，解释所用算法的书籍）
- 使用有意义的名称。这并不简单意味着“使用长名称”。
- 使用一致的代码布局。
  - 你的IDE会尝试提供帮助，但它无法做所有事情，你才是负责人。
  - 本书使用的风格是一个合理的起点。
- 将代码分解为小函数，每个函数表达一个逻辑动作。
  - 尽量避免函数超过一两页；大多数函数会短得多。
- 避免复杂的代码序列。
  - 尽量避免嵌套循环、嵌套if语句、复杂条件等。不幸的是，有时你需要这些，但请记住，复杂的代码是错误最容易藏身的地方。
- 尽可能使用库功能，而不是你自己的代码。
  - 库通常比你在忙于解决主要问题时能够产生的替代方案设计得更好、测试得更充分。

这目前相当抽象，但随着我们深入，会举出一个又一个示例。

让程序编译通过。显然，你的编译器在这里是你最好的帮手。它的错误消息通常很有帮助——尽管我们总是希望有更好的消息——并且，除非你是真正的专家，否则应假设编译器总是正确的；如果你是真正的专家，这本书就不是为你写的。偶尔，你会觉得编译器强制执行的规则很愚蠢且不必要（它们很少是），事情本可以且应该更简单（确实如此，但事实并非如此）。然而，正如俗话说的，“拙匠怨工具差。”优秀的工匠了解其工具的优缺点，并据此调整工作。有关常见编译时错误，请参见§4.3；有关一些链接时错误，请参见§4.4。

程序编译和链接通过后，接下来通常是最难的部分：弄清楚为什么程序没有按预期运行。你查看输出，试图弄清楚你的代码如何产生了那个结果。实际上，首先你常常会面对一个空白屏幕（或窗口），想知道你的程序怎么可能没有产生任何输出。

查找错误时，要从你确定代码最后正确的一点开始，仔细逐行跟踪代码。假装你就是执行程序的计算机。输出是否符合你的预期？当然不符合，否则你就不会在调试了。

通常，当我们看不到问题时，原因是我们“看到”的是我们期望看到的东西，而不是实际写下的内容。请看：

```
for (int i = 0; i<max; ++i) { // oops!
    for (int j = 0; j<v.size(); ++j) // print the elements of v
        cout << "v[" << j << "]=" << v[j] << '\n';
    // ...
}
```

最后这个示例相当于一位经验丰富的程序员编写的真实程序中的代码。我们推测它是在某个深夜很晚的时候写的。

当我们看不到问题时，通常是因为在程序产生最后一次正确输出和下一次输出（或没有输出）之间执行了太多代码。大多数编程环境都提供一种逐条执行（“单步执行”）程序语句的方法。最终，你会学会使用这些设施，但对于简单的问题和简单的程序，你可以暂时添加几条额外的输出语句（使用错误报告输出流cerr）来帮助你了解发生了什么。例如：

```
int my_fct(int a, double d)
{
    cerr << "my_fct() " << a << " " << d << "\n";
    int res = 0;
    // ...misbehaving code here...
    cerr << "my_fct() returns " << res << "\n";
    return res;
}
```

在怀疑隐藏错误的代码部分插入检查不变量（即应该始终成立的条件；参见§4.7.3和§8.4）的语句。例如：

```
int my_complicated_function(int a, int b, int c)
// if the arguments are positive and a < b < c
{
    if (!(0<=a && a<b && b<c)) // ! means "not" and && means "and"
        error("bad arguments for mct");
    // ...
}
```





#### 4.7.3 断言

A statement that states (asserts) an invariant is called an _assertion_ (or just an _assert_) and sometimes a _contract_.

Interestingly enough, there are many effective ways of programming. Different people successfully use dramatically different techniques. Many differences in debugging technique come from differences in the kinds of programs people work on; others seem to have to do with differences in the ways people think. To the best of our knowledge, there is no one best way to debug. One thing should always be remembered, though: messy code can easily harbor bugs. By keeping your code as simple, logical, and well formatted as possible, you decrease your debug time.

##### 4.7.3.1 前置条件

Now, let us return to the question of how to deal with bad arguments to a function. The call of a function is basically the best point to think about correct code and to catch errors: this is where a logically separate computation starts (and ends on the return). Look at what we did in the piece of advice above:

```cpp
int my_complicated_function(int a, int b, int c)
    // The arguments are positive and a < b < c
    {
    if (!(0<a && a<b && b<c)) // ! means "not" && means "and"
        error("bad arguments for mcf");
    // ...
    }
```

First, we stated (in a comment) what the function required of its arguments, and then we checked that this requirement held (throwing an exception if it did not).

This is a good basic strategy. A requirement of a function upon its argument is often called a _precondition_: it must be true for the function to perform its action correctly. The question is just what to do if the precondition is violated (doesn't hold). We basically have two choices:

- [1] Ignore it (hope/assume that all callers give correct arguments).
- [2] Check it (and report the error somehow).

Looking at this way, argument types are just a way of having the compiler check the simplest preconditions for us and report them at compile time. For example:

```
my_complicated_function(1, 2, "horsfeathers")
```

Here, the compiler will catch that the requirement (precondition) that the third argument be an integer was violated. Basically, what we are talking about here is what to do with the requirements/preconditions that the compiler can't check.

Our suggestion is to always document preconditions in comments (so that a caller can see what a function expects). A function with no comments will be assumed to handle every possible argument value. But should we believe that callers read those comments and follow the rules? Sometimes we have to, but the "check the arguments in the callee" rule could be stated, "Let a function check its preconditions.” We should do that whenever we don’t see a reason not to. The reasons most often given for not checking preconditions are:

- Nobody would give bad arguments.
- It would slow down my code.
- It is too complicated to check.

The first reason can be reasonable only when we happen to know “who” calls a function – and in real-world code that can be very hard to know.

The second reason is valid far less often than people think and should most often be ignored as an example of “premature optimization.” You can always remove checks if they really turn out to be a burden. You cannot easily gain the correctness they ensure or get back the nights’ sleep you lost looking for bugs those tests could have caught.

The third reason is the serious one. It is easy (once you are an experienced programmer) to find examples where checking a precondition would take significantly more work than executing the function. An example is a lookup in a dictionary: a precondition is that the dictionary entries are sorted – and verifying that a dictionary is sorted can be far more expensive than a lookup. Sometimes, it can also be difficult to express a precondition in code and to be sure that you expressed it correctly. However, when you write a function, always consider if you can write a quick check of the preconditions, and do so unless you have a good reason not to.

##### 4.7.3.2 expect()

Writing preconditions (even as comments) also has a significant benefit for the quality of your program: it forces you to think about what a function requires. If you can’t state that simply and precisely in a couple of comment lines, you probably haven’t thought hard enough about what you are doing. Experience shows that writing those precondition comments and precondition tests helps you avoid many design mistakes. We did mention that we hated debugging; explicitly stating preconditions helps in avoiding design errors as well as catching usage errors early. Writing

```cpp
int my_complicated_function(int a, int b, int c)
    // The arguments are positive and a < b < c
{
    if (!(0<a && a<b && b<c))         // ! means "not" && means "and"
        error("bad arguments for mcf");
    // ...
}
```

saves you time and grief compared with the apparently simpler

```cpp
int my_complicated_function(int a, int b, int c)
{
    // ...
}
```

Following the advice of checking preconditions soon leads to a couple of problems:

- Some preconditions cannot be checked simply and cheaply. For those, stay with the comments and check only what can be checked simply and cheaply.
- We can’t see whether an if-statement checks an invariant or is part of the ordinary logic of the function.

To deal with the second problem, we introduce a function called expect to do the checking. As arguments expect() takes a function to test and a string used to report errors:

```cpp
bool ordered_positive(int a, int b, int c)
{
    return 0<a && a<b && b<c;
}
```

```cpp
int my_complicated_function(int a, int b, int c)
{   // the arguments are positive and a < b < c
    expect(ordered_positive(a,b,c), "bad arguments for mcf");
    ...
}
```

now we can see what my_complicated_function() expects from its arguments, but for tests we don't use often in our source code, we'd rather have them expressed directly where they are used. We can do that:

```cpp
int my_complicated_function(int a, int b, int c)
{   // the arguments are positive and a < b < c
    expect([]{ return 0<a && a<b && b<c; },"bad arguments for mcf");
    ...
}
```

The construct

```
[&]{ return 0<a && a<b && b<c; }
```

is called a lambda expression and will be explained in §21.2.3. The syntax isn't as clean as we might like, but it constructs a function that tests

```
0<a && a<b && b<c
```

for expect() to call. If that test fails,

```
error("bad arguments for mcf")
```

is called exactly as when we used the named function ordered_positive()).

##### 4.7.3.3 后置条件

Stating preconditions and inserting calls to expect() help us improve our design and catch usage errors early. Can this idea of explicitly stating requirements be used elsewhere? Yes, one more place immediately springs to mind: the return value! After all, we typically have to state what a function returns; that is, if we return a value from a function, we are always making a promise about the return value (how else would a caller know what to expect?). Let's look at our area function (from §4.6.1) again:

```cpp
int area(int length, int width)
// calculate area of a rectangle
// the arguments are positive
{
    expect(0 < length && 0 < width, "bad arguments to area()");
    return length*width;
}
```

It checks its precondition, but just assumes that the computation is correct (that's probably OK for such a trivial computation). A check on the correctness is called a _postcondition_. For `area()` the postcondition would be that the result really was the area. We can't check the complete postcondition, but we can check that the result should be positive:

```cpp
int area(int length, int width)
// the arguments are positive
{
    expect(0 < length && 0 < width, "bad arguments to area()");
    int a = length*width;
    expect(0 < a, "bad area() result");
    return a;
}
```

This code looks rather bloated compared to the straightforward

```cpp
int area(int length, int width)
{
    return length*width;
}
```

but it illustrates a technique that can be enormously useful when writing programs where correct results are critically important.

> TRY THIS
> Find a pair of values so that the precondition of this version of area holds, but the postcondition doesn't.

Preconditions and postconditions provide basic sanity checks in code. As such they are closely connected to the notion of invariants (§8.4.3), correctness (§3.2, §4.2), and testing (§4.7.4).

Note that `error()` and `expect()` are not part of the ISO C++ standard library. They are just part of the `PPP.support` module. There is work going on in the standards committee for direct support for preconditions and postconditions, but at the time of writing, that work is not complete.

#### 4.7.4 测试

How do we know when to stop debugging? Well, we keep debugging until we have found all the bugs – or at least we try to. How do we know that we have found the last bug? We don't. "The last bug" is a programmers' joke: there is no such creature; we never find "the last bug" in a large program. By the time we might have, we are busy modifying the program for some new use.

In addition to debugging, we need a systematic way to search for errors. This is called _testing_ and we'll get back to that in §6.3 and the exercises in Chapter 9. Basically, testing is executing a



使用一个大型且经过系统选择的输入集的程序，并将结果与预期结果进行比较。使用给定输入集的一次运行称为一个测试用例。现实的程序可能需要数百万个测试用例，因此系统测试无法由人类一个接一个地输入测试来完成。正确进行测试所需的工具是可用的，但超出了本书的范围。目前，请以发现错误是好事的态度来对待测试。考虑：

- 态度 1：我比任何程序都聪明！我要把那个 @#%* 代码搞砸！
- 态度 2：我打磨这段代码两周了。它是完美的！

你认为谁会找到更多错误？当然，最好的是一个带有一点“态度 1”的有经验的人，他冷静、镇定、耐心且系统地检查程序可能的缺陷。好的测试人员价值连城。

我们在选择测试用例时力求系统化，并且总是尝试正确和错误的输入。§6.3 给出了这方面的第一个示例。

对于工业用途，称为测试框架的程序与其他开发支持集成，并且几乎被普遍使用。示例包括 Boost.Test、Catch2、CTest、Google Test、Microsoft Unit Testing Framework for C++ 和 UnitTest++。它们都允许你编写一组代码示例，并为每个示例说明执行它的预期结果，例如产生特定结果或抛出特定异常。当你对编程和 C++ 了解多一些后，我们鼓励你尝试并使用此类框架。与所有工具一样，最好能让有经验的开发人员帮助你入门。

#### 4.7.5 随机数

随机数是指从一组数字中选出的一个数字，在已知前面数字的情况下，很难（甚至不可能）确定下一个数字。有些随机序列是真正的随机，例如，盖革计数器读取的背景辐射，但大多数是伪随机，即由数学公式生成。

随机数在计算的许多领域都很重要，例如模拟、游戏、密码学、安全性和测试。也就是说，在我们需要不可预测的结果或输入的地方。例如，在测试函数时，用一系列随机输入调用它以查看它是否响应适当可能很有用。C++ 标准库提供了一个复杂的随机数组件，它被描述为“每个随机数库长大后想要成为的样子”，但这里我们只是描述一般概念和几个简单示例。

我们首先生成一系列随机值。这是通过一个引擎完成的：

```
default_random_engine engine; // the simplest engine
```

default_random_engine 对大多数用途来说已经足够好，也是我们在这里将使用的唯一一个。标准库为专业用途提供了几个引擎。

为了有用，引擎生成的随机数必须转换成我们需要的分布，例如 [1:6] 范围内的整数来模拟一个骰子：

```
uniform_int_distribution<int> dist(1,6); // the distribution we want
for (int i=0; i<10; ++i)
    cout << dist(engine) << ' '; // get a value from the distribution using the engine
```

如果在多次掷骰子时，范围内的所有值以相同的频率出现——对于一枚没有做手脚的骰子确实如此——则该分布称为 uniform_int_distribution。标准库提供了许多最有用的分布，包括 normal_distribution 用于建模围绕均值的变化，以及 exponential_distribution 用于建模等待时间。

通常，我们希望在一个地方选择引擎和分布，然后通过一个简单的接口使用它们。我们在 PPP_support 中通过提供几个访问函数做到了这一点：

```cpp
int random_int(int min, int max);       // get an int from the range [min:max]
int random_int(int max);                // get an int from the range [0:max]
```

我们现在可以说：

```cpp
for (int i=0; i<10; ++i)
    cout << random_int(1,6) << ' ';     // get a value from the distribution using the engine
```

在 §20.4 中我们将展示如何做到这一点。这很简单，但需要几个我们尚未解释的特性。

一旦有了随机数，我们就可以生成其他类型的随机值序列。例如，这会生成随机字符串，我们可以用它们来测试针对字符串容器的算法：

```cpp
string random_letters(int n, int m)
    // generate a string with between 4 and 24 random lower-case characters
{
    string s(random_int(n,m),'x');      // a string with a size in the [n:m] range
    for (char& ch : s)
        ch = narrow<char>(random_int('a','z'));   // a lower-case letter
    return s;
}
```

在构建给定大小的字符串时，其字符必须初始化为某个值；这里，我们选择了 'x'。此外，我们使用 narrow 来明确将 random_int() 返回的 int 缩小为我们需要的 char（§7.4.7）。

与 random_int() 一样，random_letters() 可以在 PPP_support 中找到。我们可以使用它来生成 (name, value) 对的 vector 以用于测试：

```cpp
vector<pair<string, int>> generate(int n)
    // generate n random (name,value) pairs
{
    vector<pair<string, int>> res;
    for (int i = 0; i < n; ++i)
        res.push_back(random_letters(4,24),random_int(1'000'000));
    return res;
}
```

随机数生成器每次创建和使用时都会提供相同的序列。这对于调试和测试非常有用，因为我们希望结果可重复，但在需要不可预测输出时则不理想。例如，在游戏中，我们不希望怪物每次我们玩时都总是在同一地点、同一时间、以同一方式攻击的巨魔。

为了从引擎获得不同的序列，我们对其设置种子：

```
default_random_engine engine2(7777); // use 7777 instead of the default starting value
// ...
engine2.seed(9876); // start a new sequence from 9876
```

为了使序列不可预测，请用不可预测的东西（例如创建时间）为其设置种子。在 PPP_support 中，我们提供一个 seed() 函数来为 random_int() 使用的引擎设置种子：

```
void seed(int s); // seed with s
void seed(); // seed with a really unpredictable value
```

random_int() 和 seed() 函数仅暴露了标准库复杂随机组件的一小部分，但它很简单，足以满足广泛的用途。

## 练习

以下是 25 个代码片段。每个都旨在插入到这个“脚手架”中：

```
#include "PPP.h"
int main()
try {
<your code here>
return 0;
}
catch (exception& e) {
cerr << "error: " << e.what() << '\n';
return 1;
}
catch (...) {
cerr << "Oops: unknown exception!\n";
return 2;
}
```

每个片段都有零个或多个错误。你的任务是找出并删除每个程序中的所有错误。当你删除了这些错误后，生成的程序将编译、运行并输出“Success！”即使你认为已经发现了一个错误，你仍然需要输入（原始的、未改进的）程序片段并对其进行测试；你可能对错误的性质猜错了，或者一个片段中的错误比你发现的更多。此外，这个练习的一个目的是让你了解编译器对不同类型错误的反应。不要输入 25 次脚手架——那是剪切粘贴或类似“机械”技术的工作。不要通过简单地删除一条语句来修复问题；通过更改、添加或删除几个字符来修复它们。

- [1] cout << "Success!\n";
- [2] cout << "Success!\n";
- [3] cout << "Success!" << '!n';
- [4] cout << success << '\n';
- [5] string res = 7; vector<int> v(10); v[5] = res; cout << "Success!\n";
- [6] vector<int> v(10); v[5] = 7; if (v[5]!=7) cout << "Success!\n";
- [7] if (cond) cout << "Success!\n"; else cout << "Fail!\n";
- [8] bool c = false; if (c) cout << "Success!\n"; else cout << "Fail!\n";
- [9] string s = "ape"; bool c = "foo"<=s; if (c) cout << "Success!\n";
- [10] string s = "ape"; if (s=="fool") cout << "Success!\n";
- [11] string s = "ape"; if (s=="foo") cout << "Success!\n";
- [12] string s = "ape"; if (s=="foo") cout << "Success!\n";
- [13] vector<char> v(5); for (int i = 0; i<v.size(); ++i) cout << "Success!\n";
- [14] vector<char> v(5); for (int i = 0; i<=v.size(); ++i) cout << "Success!\n";
- [15] string s = "Success!\n"; for (int i = 0; i<6; ++i) cout << s[i];
- [16] if (true) then cout << "Success!\n"; else cout << "Fail!\n";
- [17] int x = 2000; cout << x; if (x==2000) cout << "Success!\n";
- [18] string s = "Success!\n"; for (int i = 0; i<10; ++i) cout << s[i];
- [19] vector v(5); for (int i = 0; i<=v.size(); ++i) cout << "Success!\n";
- [20] int i = 0; int j = 9; while (i<10) ++j; if (j<count) cout << "Success!\n";
- [21] int x = 2; double d = 5/(x-2); if (d==2*x+0.5) cout << "Success!\n";
- [22] string<char> s = "Success!\n"; for (int i = 0; i<=10; ++i) cout << s[i];
- [23] int i = 0; while (i<10) ++i; if (j<count) cout << "Success!\n";
- [24] int x = 4; double d = 5/(x-2); if (d==2*x+0.5) cout << "Success!\n";
- [25] cin << "Success!\n";

## 复习

- [1] 列出四种主要的错误类型，并简要定义每一种。
- [2] 在学生程序中可以忽略哪些类型的错误？
- [3] 每个完成的项目应提供哪些保证？
- [4] 列出我们可以采用的三种方法来消除程序中的错误并生成可接受的软件。
- [5] 为什么我们讨厌调试？
- [6] 什么是语法错误？给出五个示例。
- [7] 什么是类型错误？给出五个示例。
- [8] 什么是链接错误？给出三个示例。
- [9] 什么是逻辑错误？给出三个示例。
- [10] 列出文中讨论的四种程序错误的潜在来源。
- [11] 你如何知道一个结果是否合理？你有哪些技术来回答这类问题？
- [12] 你如何测试输入操作是否成功？
- [13] 比较和对比由函数调用者处理运行时错误与由被调用函数处理运行时错误。
- [14] 在什么情况下抛出异常比返回“错误值”更可取？
- [15] 在什么情况下返回“错误值”比抛出异常更可取？
- [16] 描述异常抛出和捕获的过程。
- [17] 为什么，对于名为 v 的 vector，v[v.size()] 是一个范围错误？调用它会产生什么结果？





## 术语

| 参数错误 | 异常 | 需求 | 断言 |
| 不变式 | 运行时错误 | 捕获 | 链接时错误 |
| 语法错误 | 编译时错误 | 逻辑错误 | 测试 |
| 容器 | 后置条件 | 抛出 | 调试 |
| 前置条件 | 类型错误 | 错误 | 范围错误 |
| expect() | random_int() | seed() | 分布 |

## 练习

- [18] 什么是断言？
- [19] 定义前置条件和后置条件；给出一个示例（不是本章中的 area() 函数），最好是一个需要循环的计算。
- [20] 什么情况下不测试前置条件？
- [21] 什么情况下不测试后置条件？
- [22] 调试程序的步骤是什么？
- [23] 为什么在调试时添加注释有帮助？
- [24] 测试与调试有何不同？
- [25] 什么是随机数？
- [26] 如何使用 random_int() 和 seed()？

- [1] 如果你还没有做过，请完成本章中的“TRY THIS”练习。
- [2] 下面的程序读取摄氏温度值并将其转换为开尔文温度。这段代码中有许多错误。找出错误，列出它们，并修正代码。

```cpp
double ctok(double c)     // converts Celsius to Kelvin
{
    int k = c + 273.25;
    return k;
}
int main()
{
    double c = 0;         // declare input variable
    cin >> c;             // retrieve temperature to input variable
    double k = ctok(c);   // convert temperature
    cout << k << '\n';    // print out temperature
}
```

- [3] 绝对零度是可达到的最低温度，即 -273.15°C 或 0K。即使修正后，上述程序在输入低于此值的温度时也会产生错误结果。在主程序中添加一个检查，如果输入的温度低于 -273.15°C，则产生一个错误。

- [4] 再次做练习 3，但这次在 main() 内部处理错误。

- [5] 向程序中添加功能，使其也能将开尔文转换为摄氏度。

- [6] 编写一个程序，在摄氏度和华氏度之间相互转换。使用估算（§4.7.1）来检查结果是否合理。

- [7] 二次方程的形式为 $ax^2+bx+c=0$。求解这类方程时，使用求根公式：$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$。不过，存在一个问题：如果 $b^2 - 4ac$ 小于零，则求解会失败。编写一个能够计算二次方程 x 值的程序。创建一个函数，给定 a、b、c，打印出二次方程的根。当程序检测到没有实根的方程时，让它打印一条消息。你怎么知道你的结果是合理的？你能检查它们是否正确吗？

- [8] 编写一个程序，读取并存储一系列整数，然后计算前 N 个整数的和。先询问 N，然后将值读入向量，再计算前 N 个值的和。例如：
请输入要求和的值的个数：3
请输入一些整数（按 ‘|’ 停止）：12 23 13 24 15 |
前 3 个数字（ 12 23 13 ）的和是 48
处理所有输入。例如，如果用户要求求和的数字多于向量中的数字，请务必给出错误消息。

- [9] 修改上一个练习中的程序，如果结果无法表示为 int，则输出一个错误。

- [10] 修改上一个练习中的程序，使用 double 而不是 int。此外，创建一个包含相邻值之间 N-1 个差值的 double 向量，并输出该差值向量。

- [11] 编写一个程序，输出斐波那契数列的前 N 个值，即以 1 1 2 3 5 8 13 21 34 开头的数列。数列中的下一个数是前两个数之和。找出能放入 int 中的最大斐波那契数。

- [12] 实现一个名为“公牛与奶牛”（出于某些晦涩的原因）的小型猜谜游戏。程序中有一个包含 0 到 9 范围内四个不同整数的向量（例如，1234 但不是 1122），用户的任务是通过反复猜测来找出这些数字。假设要猜的数字是 1234，用户猜测 1359；响应应该是“1 公牛和 1 奶牛”，因为用户猜对了一个数字（1）并且位置正确（公牛），并且猜对了一个数字（3）但位置错误（奶牛）。猜测将持续进行，直到用户得到四个公牛，即四个数字都正确且顺序正确。

- [13] 这个程序有点乏味，因为答案被硬编码在程序中。制作一个版本，让用户可以反复游玩（无需停止并重新启动程序），并且每局游戏都有一组新的四位数字。你可以通过四次调用来自 PPP_support（§4.7.5）的随机数生成器 random_int(0,9) 来获取四个随机数字。你会注意到，如果反复运行程序，每次启动程序时都会选出同一组四位数字序列。为避免这种情况，请用户输入一个数字（任意数字），并调用 seed(n)（同样来自 PPP_support），其中 n 是用户在调用 random_int(0,9) 之前输入的数字。这样的 n 称为种子，不同的种子会产生不同的随机数序列。

- [14] 从标准输入读取（星期几，值）对。例如：

Tuesday 23 Friday 56 Tuesday -3 Thursday 99

将每个星期几的所有值收集到一个 vector<int> 中。输出七个星期几向量的值。输出每个向量中值的总和。忽略非法的星期几，例如 Funday，但接受常见的同义词，例如 Mon 和 monday。输出被拒绝的值的数量。

## 后记

你觉得我们是否过分强调错误了？作为初学者程序员，我们当初也会这么认为。显而易见且自然的反应是“事情不可能那么糟糕！”好吧，事实就是那么糟糕。世界上许多最优秀的头脑都对编写正确程序的困难感到震惊和困惑。根据我们的经验，优秀的数学家最可能低估错误的问题，但我们所有人很快就会超出自己首次就编写出正确程序的自然能力。你已经被警告过了！幸运的是，经过大约 70 年，我们在组织代码以最大限度减少问题以及查找那些我们——尽管尽了最大努力——在首次编写程序时不可避免会留在程序中的错误方面，积累了大量经验。本章中的技术和示例是一个很好的起点。

## 编写程序

> 编程即理解，
> - Kristen Nygaard

编写程序涉及逐步完善我们想要做什么以及如何表达的想法。在本章和下一章中，我们将从一个最初的模糊想法出发，经过分析、设计、实现、测试、重新设计和重新实现等阶段来开发一个程序。我们的目的是让你了解在开发一段代码时会进行哪种思考。在此过程中，我们将讨论程序组织、用户定义的类型和输入处理。

- §5.1 一个问题
- §5.2 思考问题
  - 开发阶段：策略
- §5.3 回到计算器！
  - 第一次尝试；标记；实现标记；使用标记
- §5.4 重新规划
  - 文法；编写文法
- §5.5 将文法转换为代码
  - 实现文法规则；表达式；项；主表达式
- §5.6 尝试第一个版本
- §5.7 尝试第二个版本
- §5.8 标记流
  - 实现 Token_stream；读取标记；读取数字
- §5.9 程序结构

### 5.1 一个问题

编写程序始于一个问题；也就是说，你有一个希望程序能帮助解决的问题。理解该问题是编写好程序的关键。毕竟，一个解决错误问题的程序，无论多么优雅，对你来说可能都没什么用。偶尔会出现幸运的意外，即一个问题碰巧对其从未打算用途的事情有用，但我们不能依赖于这种罕见的运气。我们想要的是一个简单而清晰地解决我们决定解决的问题的程序。

- 说明设计和编程技术
- 让我们有机会探索程序员必须做出的决策类型以及做出此类决策时的考虑因素
- 不需要太多新的编程语言结构
- 足够复杂，需要思考其设计
- 允许其解决方案有许多变体
- 解决一个易于理解的问题
- 解决一个值得解决的问题
- 具有一个足够小的解决方案，可以完整地呈现和完全理解

我们选择“让计算机对我们输入的表达式进行普通算术运算”；也就是说，我们想要编写一个简单的计算器。这样的程序显然很有用；每台个人电脑和现代手机都自带这样的程序。

例如，如果你输入

```
2+3*1+4
```

程序应该响应

```
14.4
```

不幸的是，这样的计算器程序并没有给我们计算机上已经没有的东西，但对第一个程序来说，要求这个就太过分了。

### 5.2 思考问题

那么我们如何开始呢？基本上，先思考一下问题及其解决方法。首先思考程序应该做什么，以及你希望如何与它交互。之后，你可以思考程序如何编写才能实现这一点。尝试写下一个解决方案的简要草图，看看最初想法有什么问题。也许可以和朋友讨论问题及其解决方法。向朋友解释某事是找出想法中问题的绝妙方式，甚至比写下来更好；纸张（或计算机）不会回击你并挑战你的假设。理想情况下，设计不是一项孤独的活动。

不幸的是，没有一种适用于所有人和所有问题的通用问题解决策略。有整本书声称能帮助你提高问题解决能力，还有另一个庞大的文献分支涉及程序设计。我们不会深入探讨。相反，我们将介绍一页左右的建议，作为个人可能面临的较小问题的解决策略。之后，我们将迅速将这些建议应用到我们的小型计算器问题上。





阅读我们关于计算器程序的讨论时，我们建议您采取比平时更怀疑的态度。为了真实起见，我们通过一系列版本演进程序，并在过程中阐述导致每个版本的推理。显然，其中大部分推理必定不完整甚至有误，否则我们就会过早结束本章。在阐述过程中，我们提供设计师和程序员时常面对的各类顾虑和推理示例。直到下一章结束，我们才会得到一个令自己满意的程序版本。

请牢记，对于本章和下一章，我们达到程序最终版本的方式——经历部分解决方案、想法和错误的旅程——至少与该最终版本同样重要，且比我们在途中遇到的语言技术细节更为重要（我们稍后会回到这些细节）。

#### 5.2.1 开发阶段

以下是关于程序开发的一些术语。在处理问题时，您会反复经历这些阶段：

- **分析**：弄清楚应该做什么，并撰写您对当前理解的描述。这种描述称为*需求集*或*规格说明*。我们不会详细介绍此类需求是如何开发和编写的。这超出了本书的范围，但随着问题规模的增大，它变得越来越重要。

- **设计**：为系统创建整体结构，决定实现应包含哪些部分以及这些部分如何通信。作为设计考虑的一部分，考虑哪些工具（例如库）可以帮助您构建程序。

- **实现**：编写代码，对其进行调试，并测试它是否按预期工作。

#### 5.2.2 策略

以下是一些建议——当深思熟虑且富有想象力地应用时——有助于许多编程项目：

- [1] 要解决什么问题？首先要做的是，尽量明确您想要完成什么。这通常涉及构建问题描述，或者——如果是别人给出了这样的陈述——试图弄清楚它的真正含义。此时，您应采用用户的视角（而非程序员/实现者的视角）；也就是说，您应询问程序应该做什么，而不是它将如何实现。问：“这个程序能为我做什么？”以及“我希望如何与这个程序交互？”请记住，我们大多数人作为计算机用户拥有丰富的经验可以借鉴。

  - 问题陈述清晰吗？对于实际问题，从来都不清晰。即使是学生练习，也很难做到足够精确和具体。因此，我们尝试将其澄清。如果解决了错误的问题，那将很遗憾。另一个陷阱是要求过多。当我们试图弄清楚自己想要什么时，很容易变得过于贪婪/野心过大。几乎总是要求更少更好，以使程序更容易规格化、更容易理解、更容易使用，并且（希望）更容易实现。一旦它能工作，我们就可以始终根据经验构建更花哨的“版本2.0”。

  - 考虑到可用的时间、技能和工具，问题似乎可管理吗？着手一个您根本无法完成的项目几乎没有意义。如果没有足够的时间来实现（包括测试）一个完成所有要求的程序，通常明智的做法是不要开始。相反，获取更多资源（尤其是更多时间）或（最好是）修改需求以简化您的任务。

- [2] 尝试将问题分解为可管理的部分。即使是解决实际问题的最简单程序，也足够大，可以细分。

  - 您知道有哪些可能有帮助的工具、库等吗？答案几乎总是肯定的。即使在学习编程的最早阶段，您也有C++标准库的一部分。后来，您将了解标准库的大部分内容以及如何找到更多。您将拥有图形和GUI库等。一旦获得了一点经验，您就能通过简单的Web搜索找到成千上万的库。请记住：在构建实际使用的软件时，重复造轮子几乎没有价值。学习编程时则不同；那时，重复造轮子以了解其工作原理通常是个好主意。使用好库节省的任何时间都可以用于问题的其他部分，或者用于休息。您如何知道一个库是否适合您的任务且质量足够？这是一个难题。部分解决方案是询问同事、在讨论组中提问，并在决定使用某个库之前先尝试小示例。

  - 寻找可以单独描述（并可能在程序中的多个位置甚至其他程序中使用）的解决方案部分。找到此类部分需要经验，因此我们在本书中提供了许多示例。我们已经使用过vector、string和iostreams（cin和cout）。本章给出了作为用户定义类型（Token和Token_stream）提供的程序部分的设计、实现和使用的首个完整示例。第7章、第11章–第14章提供了更多示例及其设计原理。暂时，请考虑一个类比：如果我们要设计一辆汽车，我们将首先识别部件，例如车轮、发动机、计算机、座椅、门把手等，以便在组装完整汽车之前分别处理它们。现代汽车有成千上万个此类部件。实际程序在这方面也不例外，当然，部件全都是代码。我们不会试图直接从原材料（如铁、塑料和木材）制造汽车。同样，我们也不会试图直接从语言提供的（仅）表达式、语句和类型构建大型程序。设计和实现此类部分是本书及软件开发的一般主题；请参见关于用户定义类型（第8章）、类层次结构（第12章）和泛型类型（第19章）的讨论。

- [3] 构建解决问题关键部分的小型、受限版本的程序。开始时，我们很少真正了解问题。我们常常自以为知道（谁不了解计算器程序是什么呢？），但实际上并不了解。只有思考问题（分析）与实验（设计和实现）相结合，才能给我们编写好程序所需的扎实理解。因此，首先，我们构建一个小型、受限版本。

  - 为了暴露我们在理解、想法和工具方面的问题。

  - 为了查看问题陈述的细节是否需要更改，以使问题可管理。当我们分析问题并进行初始设计时，很少发现我们预料到了一切。我们应该利用编写代码和测试所带来的反馈。

有时，这种以实验为目的的受限初始版本被称为原型。如果（很可能）我们的第一个版本无法工作，或者又丑又笨拙以至于我们不想使用它，我们就将其丢弃，并根据经验制作另一个受限版本。重复此过程，直到找到令我们满意的版本。不要在一团糟的基础上继续；混乱只会随时间增长。

- [4] 构建全规模解决方案，理想情况下使用初始版本的部分。理想的方式是从可工作的部分生长程序，而不是一次性编写所有代码。另一种方式是寄希望于某个未经测试的想法能通过奇迹发挥作用并实现我们的目标。

### 5.3 回到计算器！

我们希望如何与计算器交互？这很简单：我们知道如何使用cin和cout，但图形用户界面（GUI）直到第14章才会讲解，因此我们将坚持使用键盘和控制台窗口。给定从键盘输入的表达式，我们对其求值并将结果值写入屏幕。例如：

```
Expression: 2+2
Result: 4
Expression: 2+2*3
Result: 8
Expression: 2+3-25/5
Result: 0
```

表达式（例如2+2和2+2*3）应由用户输入；其余部分由程序生成。我们选择输出Expression:来提示用户。我们本可以选择输出Please enter an expression后跟一个换行，但这似乎冗长且毫无意义。另一方面，一个简短的提示符，例如>，似乎又太晦涩。尽早勾勒出此类使用示例很重要。它们对程序应至少做什么提供了非常实际的定义。在讨论设计和分析时，此类使用示例称为用例。

当第一次面对计算器问题时，大多数人会为程序的主逻辑想出如下的第一个想法：

```
read_a_line
calculate    // do the work
write_result
```

这种“涂鸦”显然不是代码；它被称为伪代码。在设计早期，当我们还不完全确定自己的记号意味着什么时，我们倾向于使用它。例如，“calculate”是一个函数调用吗？如果是，它的参数是什么？回答此类问题还为时过早。





#### 5.3.1 第一次尝试

At this point, we are not really ready to write the calculator program. We simply haven't thought hard enough, but thinking is hard work and – like most programmers – we are anxious to write some code. So let's take a chance, write a simple calculator, and see where it leads us. The first idea is something like

```
#include "PPP.h"

int main()
{
    cout << "Please enter expression (we can handle + and -): ";
    int lval = 0;
    int rval = 0;
    char op = 0;
    int res = 0;
    cin >> lval >> op >> rval;    // read something like 1 + 3

    if (op=='+')        // addition
        res = lval + rval;
    else if (op=='-')   // subtraction
        res = lval - rval;
    cout << "Result: " << res << '\n';
}
```

That is, read a pair of values separated by an operator, such as 2+2, compute the result (in this case 4), and print the resulting value. We chose the variable names lval for left-hand value and rval for right-hand value.

This (sort of) works! So what if this program isn't quite complete? It feels great to get something running. Maybe this programming and computer science stuff is easier than the rumors say. Well, maybe, but let's not get too carried away by an early success. Let's

- [1] Clean up the code a bit
- [2] Add multiplication and division (e.g., 2·3)
- [3] Add the ability to handle more than one operand (e.g., 1+2+3)

In particular, we know that we should always check that our input is reasonable (in our hurry, we "forgot") and that testing a value against many constants is best done by a switch-statement rather than an if-statement.

The "chaining" of operations, such as 1+2+3+4, we will handle by adding the values as they are read; that is, we start with 1, see +2 and add 2 to 1 (getting an intermediate result 3), see +3 and add that to our intermediate result (3), and so on. After a few false starts and after correcting a few syntax and logic errors, we get

```
#include "PPP.h"

int main()
{
    cout << "Please enter expression (we can handle +, -, *, and /)\n";
    cout << "add an x to end expression (e.g., 1+2+3x): ";
    int lval = 0;
    int rval = 0;
    cin>>rval;        // read left-most operand
    if (!cin)         // no first operand
        error("no first operand");

    for (char op; cin>>op; ) {    // read operator and right-hand operand repeatedly
        if (op!='x')
            cin>>rval;
        if (!cin)
            error("no second operand");
        switch(op) {
        case '+':
            lval += rval;     // add: lval = lval + rval
            break;
        case '-':
            lval -= rval;     // subtract: lval = lval - rval
            break;
        case '*':
            lval *= rval;     // multiply: lval = lval * rval
            break;
        case '/':
            lval /= rval;     // divide: lval = lval / rval
            break;
        default:              // not another operator: print result
            cout << "Result: " << lval << '\n';
            return 0;
        }
    }
    error("bad expression");
}
```

This isn't bad, but then we try 1+2+3 (really 1+2+3x, but let's ignore the terminating x for now) and see that the result is 9 and not the 7 our arithmetic teacher told us was the right answer. Similarly, 1-2-3 gives -3 rather than the -5 we expected. We are doing the operations in the wrong order: 1+2+3 is calculated as (1+2)+3 rather than as the conventional 1+(2+3). Similarly, 1-2-3 is calculated as (1-2)-3 rather than as the conventional 1-(2-3). Bummer! We might consider the convention that “multiplication binds tighter than addition” as a silly old convention, but hundreds of years of convention will not disappear just to simplify our programming.

#### 5.3.2 标记（Token）

So, (somehow), we have to “look ahead” on the line to see if there is a * (or a /). If so, we have to (somehow) adjust the evaluation order from the simple and obvious left-to-right order. Unfortunately, trying to barge ahead here, we immediately hit a couple of snags:

- [1] We don't actually need for an expression to be on one line. For example:

```
1
+
2
```

works perfectly with our code so far.

- [2] How do we search for a * (or a /) among digits, plusses, minuses, and parentheses on several input lines?
- [3] How do we remember where a * was?
- [4] How do we handle evaluation that's not strictly left-to-right (e.g., 1+2*3)?

Having decided to be super-optimists, we'll solve problems 1-3 first and not worry about 4 until later.

Also, we'll ask around for help. Surely someone will know a conventional way of reading "stuff," such as numbers and operators, from input and storing it in a way that lets us look at it in convenient ways. The conventional and very useful answer is "tokenize": first input characters are read and assembled into *tokens*, so if you type in

```
45+11.5/7
```

the program should produce a list of tokens representing

```
45
+
11.5
/
7
```

A token is a sequence of characters that represents something we consider a unit, such as a number or an operator. That's the way a C++ compiler deals with its source. Actually, "tokenizing" in some form or another is the way most analysis of text starts. Following the example of C++ expression, we see the need for three kinds of tokens:

- Floating-point-literals: as defined by C++, e.g. 3.14, 0.27462e (i.e., 0.274*10^10), and 42
- Operators: e.g., +, -, *, /, ^, and %
- Parentheses: ( and )

The floating-point-literals look as if they may become a problem: reading 12 seems much easier than reading 12.34e-6 (i.e., 12.3*10^-10, i.e., 12.3/10000), but calculators do tend to do floating-point arithmetic. Similarly, we suspect that we'll have to accept parentheses to keep our calculator deemed useful.

How do we represent such tokens in our program? We could try to keep track of where each token started (and ended), but that gets messy. Also, if we keep a number as a string of characters, we later have to figure out what its value is; that is, if we see 42 and store the characters 4 and 2 somewhere, we then later have to figure out that those characters represent the numerical value 42 (i.e., 4*10+2). The obvious – and conventional – solution is to represent each token as a (*kind*, value) pair. The kind tells us if a token is a number, an operator, or a parenthesis. For a number, and in this example only for a number, we use its numerical value as its *value*.

So how do we express the idea of a (*kind*, *value*) pair in code? We define a type Token to represent tokens. Why? Remember why we use types: they hold the data we need and give us useful operations on that data. For example, ints hold integers and give us addition, subtraction, multiplication, division, and remainder, whereas strings hold sequences of characters and give us concatenation and subscripting. The C++ language and its standard library give us many types such as char, int, double, string, vector, and ostream, but not a Token type. In fact, there is a huge number of types – thousands or tens of thousands – that we would like to have, but the language and its standard library do not supply them. Among our favorite types that are not supported are Matrix (see PPP2.ch24), Shape (see Chapter 10) and infinite precision integers (try researching the Web for Bignum). If you think about it for a second, you’ll realize that a language cannot supply tens of thousands of types: who would define them, who would implement them, how would you find them, and how thick would the manual have to be? Like most modern languages, C++ escapes that problem by letting us define our own types (user-defined types) when we need them.

#### 5.3.3 实现标记（Token）

What should a token look like in our program? In other words, what would we like our Token type to be? A Token must be able to represent operators, such as + and -, and numeric values, such as 42 and 3.14. The obvious implementation is something that can represent what “kind” a token is and hold the numeric value for tokens that have one:

| Token: | Token: |
| :--- | :--- |
| kind: plus | kind: number |
| value: | value: 3.14 |

There are many ways that this idea could be represented in C++ code. Here is the simplest that we found useful:

```cpp
class Token { // a very simple user-defined type
public:
    char kind;
    double value;
};
```

A Token is a type (like int or char), so it can be used to define variables and hold values. It has two parts (called members): kind and value. The keyword class means “user-defined type”; it indicates that a type with zero or more members is being defined. The first member, kind, is a character, char, so that it conveniently can hold ‘+’ and ‘*’ to represent + (plus) and * (multiply). We can use it to make types like this:

```cpp
Token t1; // t1 is a Token
t1.kind = '+'; // t1 represents a +
Token t2; // t2 is another Token
t2.kind = '8'; // we use the digit 8 as the “kind” for numbers
t2.value = 3.14;
```

We use the member access notation to access a member:

`object_name.member_name`

You can read t1.kind as “t1’s kind” and t2.value as “t2’s value.” We can copy Tokens just as we can copy ints:



```
Token tt = t;     // copy initialization
if (tt.kind == t.kind)
    error("impossible!");
t = t2;           // assignment
cout << t.value;  // will print 3.14
```

我们可以用七个 Token 来表示表达式 (1.5+4)*11：

| '(' | 8 | '*' | 8 | ')' | '*' | 8 |
|---|---|---|---|---|---|---|
| 1.5 |   |     | 4 |     |     | 11 |

请注意，对于简单的标记，例如 +，我们不需要值，因此不使用其值成员。我们需要一个字符来表示“数字”，选了 8，仅仅是因为“8”显然不是运算符或标点字符。用“8”表示“数字”有点晦涩，但暂时足够了。

Token 是 C++ 用户定义类型的一个示例。用户定义类型可以包含成员函数（操作）以及数据成员。在这里，我们只提供两个函数，以便更方便地初始化 Token。

```
class Token {
public:
    char kind;        // what kind of token
    double value;     // for numbers: a value
    Token(char k): kind(k), value(0.0) { }   // construct from one value
    Token(char k, double v): kind(k), value(v) { }   // construct from two values
};
```

我们现在可以初始化（“构造”）Token 了。例如：

```
Token t1 {'+'};     // initialize t1 so that t1.kind == '+'
Token t2 {'8',11.5}; // initialize t2 so that t2.kind == '8' and t2.value == 11.5
Token t3;           // error: initializer missing for '8'
```

有关初始化类对象的更多信息，请参见 §8.4.2 和 §8.7。

#### 5.3.4 使用标记

那么，也许现在我们可以完成计算器了！不过，提前做一点规划或许是值得的。我们如何在计算器中使用 Token？我们可以将输入读入一个 Token 向量：

```
Token get_token();   // function to read a token from cin
vector<Token> tok; // we'll put the tokens there
```

```
int main()
{
    // ...
    while (cin) {
        Token t = get_token();
        tok.push_back(t);
    }
    // ...
}
```

现在我们可以先读取表达式，稍后再求值。例如，对于 11+12，我们得到

| '8' | '+' | '8' |
|---|---|---|
| 11 | | 12 |

我们可以查看它来找到乘法及其操作数。做完这些后，我们可以轻松执行乘法，因为数字 11 和 12 存储为数值，而不是字符串。

现在让我们看看更复杂的表达式。给定 1+2*3，tok 将包含五个 Token：

| '1' | '+' | '2' | '*' | '3' |
|---|---|---|---|---|
| 1 | | | | 3 |

现在我们可以通过一个简单的循环来找到乘法操作：

```
for (int i = 0; i<tok.size(); ++i) {
    if (tok[i].kind=='*') { // we found a multiply!
        double d = tok[i-1].value*tok[i+1].value; // now what?
    }
}
```

是的，但现在怎么办？我们要用这个乘积 d 做什么？我们如何决定子表达式的求值顺序？嗯，+ 在 * 之前，所以我们不能简单地从左到右求值。我们可以尝试从右到左求值？这样可以正确计算 1+2*3，但不能正确计算 1+2+3。更糟糕的是，考虑 1+2+3*4。这个例子必须“从内到外”求值：1+2(3*4)。那么括号如何处理，因为我们最终不得不处理括号？我们似乎走到了死胡同。我们需要退后，停止编程一段时间，思考如何读取和理解输入字符串，并将其作为算术表达式求值。

因此，解决这个问题（编写计算器）的第一次热情尝试戛然而止。初次尝试出现这种情况并不罕见，它起到了帮助我们理解问题的重要作用。在此例中，它甚至给我们带来了 Token 的有用概念，而 Token 本身就是（名称，值）对概念的一个示例，我们将一再遇到。然而，我们必须始终确保这种相对草率和未经计划的“编程”不会占用太多时间。在进行至少一些分析（理解问题）和设计（决定解决方案的总体结构）之前，我们应该进行很少的编程。

另一方面，为什么我们不能找到这个问题的简单解决方案呢？它似乎并不那么困难。如果没有别的，尝试也会让我们更好地理解问题和最终的解决方案。考虑一下你可能立即要做什么。例如，查看输入 12.5+2。我们可以对其进行标记化，决定表达式很简单，并计算答案。这可能有点混乱，但很直接，所以也许我们可以朝这个方向前进，找到足够好的东西！考虑一下如果在行 2+3-4 中同时发现 + 和 - 该怎么办。这也可以通过“暴力法”来处理。我们如何处理复杂的表达式，例如 1+2+3/4%5+(6-7/(8))？我们又如何处理错误，例如 2+3 和 28&3？考虑一下，也许在一张纸上随手涂鸦，尝试概述可能的解决方案和有趣或重要的输入表达式。

### 5.4 回到绘图板

现在，我们将再次审视问题，并尽量不要匆忙采取另一个不成熟的解决方案。我们确实发现的一件事是，让程序（计算器）只求值一个单一表达式很乏味。我们希望能够在一次程序调用中计算多个表达式；也就是说，我们的伪代码变成了

```
while (not_finished) {
    read_a_line
    calculate    // do the work
    write_result
}
```

显然这是一个复杂化，但当我们思考如何使用计算器时，我们意识到进行多次计算非常常见。我们能否让用户多次调用我们的程序来进行多次计算？我们可以，但不幸的是（而且不合理的是），许多现代操作系统上的程序启动很慢，所以我们最好不要依赖这一点。

当我们审视这个伪代码、早期的解决方案尝试以及使用示例时，会出现几个问题——有些问题有暂定的答案：

- [1] 如果我们输入 45+57，如何在输入中找到各个部分 45、+、5、/ 和 7？（标记化！）
- [2] 什么终止输入表达式？当然是换行！（始终要对“当然”保持怀疑；“当然”不是理由。）
- [3] 如何将 45+57 表示为数据以便我们可以对其求值？在进行加法之前，我们必须以某种方式将字符 4 和 5 转换为整数值 45（即 4·10+5）。（因此，标记化是解决方案的一部分。）
- [4] 如何确保 45+57 被求值为 45/(5+7) 而不是 (45+5)/7？
- [5] 577 的值是多少？大约是 .71，但这不是整数。根据使用计算器的经验，我们知道人们期望浮点结果。我们也应该允许浮点输入吗？当然！

[6] 我们可以有变量吗？例如，我们能否写

```
v=7
m=9
v=m
```

好主意，但让我们等到以后。让我们先让基础功能运行起来。

这里可能最重要的决定是问题 6 的答案。在 §6.8 中，你会看到，如果我们说“是”，我们将使初始项目的规模几乎翻倍。这将使让初始版本运行所需的时间增加一倍多。我们猜测，如果我们真的是新手，这至少会使所需的努力增加四倍，并且很可能会将项目推超出你的耐心范围。在项目早期避免“功能蔓延”至关重要。相反，始终先构建一个简单的版本，仅实现基本功能。一旦有东西运行起来，我们就可以更有雄心。分阶段构建程序比一次性构建要容易得多。对问题 6 说“是”还会产生另一个不良影响：它会使以后很难抵制添加进一步“酷功能”的诱惑。要添加常见的数学函数吗？要添加循环吗？一旦我们开始添加“酷功能”，就很难停下来。

从程序员的角度来看，问题 1、3 和 4 是最令人困扰的。它们也是相关的，因为一旦我们找到了 45 或 +，我们要用它们做什么？也就是说，我们如何在程序中存储它们？显然，标记化是解决方案的重要组成部分，但只是其中一部分。

有经验的程序员会怎么做？当我们面对棘手的技术问题时，通常有一个标准答案。我们知道，人们编写计算器程序的时间至少和计算机从键盘接收符号输入的时间一样长。这至少有 70 年了。一定有一个标准答案！在这种情况下，有经验的程序员会咨询同事和/或文献。一头扎进去，希望在一个上午就超越 70 年的经验，那将是愚蠢的。

#### 5.4.1 语法

关于如何理解表达式的问题有一个标准答案：首先读取输入字符并将其组装成标记（正如我们所发现的）。所以，如果你输入

```
45+11.5/7
```

程序应该生成一个表示以下内容的标记列表：

- 45
- +
- 11.5
- /
- 7

标记是一系列字符，代表我们视为一个单元的东西，例如数字或运算符。

在生成标记后，程序必须确保完整的表达式被正确理解。例如，我们知道 45+11.5/7 表示 45+(11.5/7) 而不是 (45+11.5)/7，但如何教会程序这条有用的规则（除法“结合更紧密”于加法）呢？标准答案是，我们编写一个定义输入语法的语法，然后编写一个程序

实现该语法的规则。例如：

```
// a simple expression grammar:
Expression:
    Term
    Expression "+" Term   // addition
    Expression "-" Term   // subtraction
Term:
    Primary
    Term "*" Primary      // multiplication
    Term "/" Primary      // division
    Term "%" Primary      // remainder (modulo)
Primary:
    Number
    "(" Expression ")"    // grouping
Number:
    floating-point-literal
```

这是一组简单的规则。最后一条规则读作“一个 Number 是一个浮点数字面量。”倒数第二条规则说，“一个 Primary 是一个 Number，或者一个 “(” 后跟一个 Expression，再后跟一个 “)”。Expression 和 Term 的规则类似；每个都是用规则和标记来定义的。

如 §5.3.2 所示，我们的标记——借鉴自 C++ 定义——如下

- * 浮点数字面量（按 C++ 定义，例如 3.14、0.274e2 或 42）
- * +、-、*、/、%（运算符）
- * (、)（括号）

从最初的尝试性伪代码到这种方法，使用标记和语法实际上是一个巨大的概念飞跃。这是我们希望实现但很少在没有帮助的情况下能够做到的飞跃。经验、文献和导师正是为此而存在的。

乍一看，语法可能看起来完全是胡言乱语。技术符号常常如此。不过，请记住，这是一种通用且优雅（你最终会体会到）的符号，用于表示你从初中（或更早）就能做的事情。你计算 1–2+3、1+2–3 和 3*2+4/2 没有任何问题。这似乎是大脑中硬连线的。然而，你能解释你是怎么做到的吗？你能解释得足够好，让从未见过常规算术的人也能理解吗？你能针对每一种运算符和操作数的组合都做到吗？为了以足够详细且足够精确的方式阐述解释，使计算机能够理解，我们需要一种符号——而语法是为此目的最强大、最常用的工具。

我们如何读取语法？基本上，给定一些输入，我们从“顶层规则” Expression 开始，搜索规则以找到与读取的标记相匹配的项。该策略称为自顶向下。或者，我们可以查看一个标记，看看哪些语法规则可能有意义，然后查看下一个标记，看看哪个仍然有意义，直到找到唯一答案。该策略称为自底向上。

根据语法读取标记流称为解析，执行此操作的程序通常称为解析器或语法分析器。有关如何表达语法以及如何为其编写解析器的厚书已有很多。还有程序，即解析器生成器，用于从语法生成解析器。然而，我们这里的主题是编程，我们故意在不深入理解解析器理论的情况下摸索前进，探索设计和编程技巧。

我们的解析器从左到右读取标记，就像我们输入和阅读它们一样。让我们尝试一个非常简单的例子：2 是一个表达式吗？

2 是一个浮点数字面量，它是一个 Number，是一个 Primary，是一个 Term，是一个 Expression

所以，是的，根据我们的语法，2 是一个表达式。

让我们尝试稍微复杂一点的例子：2+3 是一个 Expression 吗？自然，大部分推理过程与 2 相同：

接下来，我们看到一个 +：

- 左侧是一个 Expression 吗？是的，2 是一个 Expression。
- + 的右侧是一个 Term 吗？是的，3 是一个 Term。

我们对语法感兴趣的真正原因是，它们可以解决如何正确解析同时包含 + 和 * 的表达式的问题，所以让我们尝试 45+11.5*7。然而，像上面那样详细地“模拟计算机”遵循规则很乏味，所以让我们跳过一些我们已经为 2 和 2+3 经历过的中间步骤。显然，45、11.5 和 7 都是浮点数字面量，它们是 Number，是 Primary，所以我们可以忽略 Primary 下方的所有规则。因此我们得到：

- 1. 45 是一个 Expression，后跟一个 +，所以我们寻找一个 Term 来完成 Expression+Term 规则。
- 2. 11.5 是一个 Term，后跟一个 *，所以我们寻找一个 Primary 来完成 Term+Primary 规则。是的，11.5*7 是一个 Term。
- 3. 现在我们可以看到，根据 Expression+Term 规则，45+11.5*7 是一个 Expression。特别是，它是一个先进行乘法 11.5*7 然后进行加法 45+11.5*7 的 Expression，就像我们写了 45+(11.5*7) 一样。

你可能最初会觉得这个逻辑难以跟上，但简单的语法并不特别难以理解。然而，我们并不是真的想教你理解 2+3 或 45+11.5*7。显然，你已经知道了。我们试图找到一种方法，让计算机“理解”45+11.5*7 以及你可能给它求值的所有其他复杂表达式。实际上，复杂的语法不适合人类阅读，但计算机擅长此道。它们能轻松快速且正确地遵循语法规则。遵循精确规则正是计算机擅长的。

#### 5.4.2 编写语法

我们是如何选择那些表达式语法规则的？诚实的答案是“经验”。我们的做法只是人们通常编写表达式语法的方式。然而，编写一个简单的语法相当直接：我们需要知道如何

- 1. 区分规则和标记
- 2. 将一个规则放在另一个规则之后（顺序）
- 3. 表达替代模式（替代）
- 4. 表达重复模式（重复）
- 5. 识别要从中开始的语法规则

不同的教科书和不同的解析器系统使用不同的记号惯例和不同的术语。例如，有些人将标记称为终结符，将规则称为非终结符或产生式。我们只是将标记放在（双）引号中，并从第一条规则开始。替代项放在单独的行上。例如：

```
List:
"{" Sequence "}"
Sequence:
Element
Element "," Sequence
Element:
"A"
"B"
```

因此，Sequence 要么是一个 Element，要么是一个 Element 后跟一个 Sequence，两者之间用逗号分隔。Element 要么是字母 A，要么是字母 B。List 是花括号中的 Sequence。我们可以生成这些 List（如何生成？）：

- { A }
- { B }
- { A,B }
- { A,A,A,A,B }

然而，这些不是 List（为什么不是？）：

- [ ]
- A
- { A,A,A,A,B
- { A,A,C,A,B }
- { A B C }
- { A,A,A,A,B, }

这个序列规则不是你在幼儿园学过的，也不是大脑中硬连线的，但它仍然不算是火箭科学。有关我们如何使用语法来表达语法思想的示例，请参见 §6.4 和 §6.8.1。

### 5.5 将语法转换为代码

让计算机遵循语法有很多方法。我们将使用最简单的一种：我们为每条语法规则编写一个函数，并使用我们的类型 Token 来表示标记。实现语法的程序通常称为解析器。

#### 5.5.1 实现语法规则

要实现我们的计算器，我们需要四个函数：一个用于读取标记，加上语法中每条规则对应的一个函数：

```
get_token() // read characters and compose tokens; uses cin
expression() // deal with + and -; calls term() and get_token()
term() // deal with *, /, and %; calls primary() and get_token()
primary() // deal with numbers and parentheses; calls expression() and get_token()
```

注意：每个函数处理表达式的特定部分，并将其他一切留给其他函数；这大大简化了每个函数。这很像一群人类处理问题，让每个人处理自己擅长的问题，将所有其他问题交给同事。

这样的解析函数应该返回什么？我们真正想要的答案怎么样？例如，对于 2+3，expression() 可以返回 5。毕竟，所有信息都在那里。我们就这么做！这样做将使我们免于回答列表中最难的问题之一：“我如何将 45+57 表示为数据，以便我可以对其求值？” 与其在内存中存储 45+5/7 的表示，不如在从输入读取时直接对其求值。这个小想法真是一个重大突破！如果让 expression() 返回某个复杂的东西以供以后求值，程序的大小将是现在的四倍。我们刚刚节省了大约 80% 的工作量。

“格格不入”的是 get_token()；因为它处理的是标记而不是表达式，所以它无法返回子表达式的值。例如，+、( 和 ) 都不是表达式。因此，它必须返回一个 Token。

我们得出结论，我们希望函数与语法规则相匹配。

```
Token get_token();        // read characters and compose tokens
double expression();      // deal with + and -
double term();            // deal with *, /, and %
double primary();         // deal with numbers and parentheses
```

#### 5.5.2 表达式

让我们先编写 expression()。语法如下：

```
Expression:
  Term
  Expression "+" Term
  Expression "-" Term
```

由于这是我们第一次尝试将一组语法规则转换为代码，我们将经历几次错误的开端。新技术通常就是这样，我们在过程中会学到有用的东西。特别是，新手程序员可以通过观察类似代码片段截然不同的行为来学到很多东西。阅读代码是一项值得培养的有用技能。

##### 5.5.2.1 表达式：第一次尝试

查看 Expression "+" Term 规则，我们先尝试调用 expression()，然后查找 +（和 -），然后调用 term()：

```
double expression()
{
    double left = expression();    // read and evaluate an Expression
    Token t = get_token();         // get the next token
    switch (t.kind) {              // see which kind of token it is
    case '+':
        return left + term();      // read and evaluate a Term, then do an add
    case '-':
        return left - term();      // read and evaluate a Term, then do a subtraction
    default:
        return left;               // return the value of the Expression
    }
}
```


看起来不错。它几乎只是语法的平凡转录。其实很简单：先读取一个表达式，然后看它后面是否跟着 + 或 -，如果是，就读取一个项。

不幸的是，这说不通。我们怎么知道表达式在哪里结束，以便查找 + 或 - 呢？事实上，我们的程序是从左到右读取的，无法向前窥视来查看是否有 + 即将出现。事实上，这个 expression() 永远无法越过其第一行：expression() 开始时调用 expression()，而 expression() 开始时又调用 expression()，如此“永远”下去。这被称为无限递归，实际上在计算机内存耗尽、无法保存“永无止境”的 expression() 调用序列后不久就会终止。递归一词用于描述函数调用自身时发生的情况。并非所有递归都是无限的，递归是一种非常有用的编程技术（参见 §7.4.8）。

##### 5.5.2.2 表达式：第二次尝试

那我们该怎么办？每个项都是表达式，但并非每个表达式都是项；也就是说，我们可以先查找一个项，只有在找到 + 或 - 时才去查找一个完整的表达式。例如：

```
double expression()
{
    double left = term();    // read and evaluate a Term
    Token t = get_token();   // get the next token
    switch (t.kind) {        // see which kind of token that is
    case '+':
        return left + expression();  // read and evaluate an Expression, then do an add
    case '-':
        return left - expression();  // read and evaluate an Expression, then do a subtraction
    default:
        return left;             // return the value of the Term
    }
}
```

这实际上——多少有点——可行。我们在完成的程序中尝试过，它能解析我们给它的每一个正确表达式（而非非法表达式）。它甚至能正确求值大多数表达式。例如，1+2 被读作一个项（值为 1），后跟 +，再后跟一个值为 2 的表达式，结果为 3。同样，1+2+3 结果为 6。

我们可以花很长时间讨论什么有效，但长话短说：1-2-3 呢？这个表达式会将 1 读作一个项，然后继续将 2-3 读作一个表达式（由项 2 后跟表达式 3 组成）。然后它将用 1 减去 2-3 的值。换句话说，它将求值 1-(2-3)。(2-3) 的值为 -1，因此 1-(2-3) 的值为 0。然而，我们从小学（甚至更早）就学过，1-2-3 表示 (1-2)-3，因此其值为 -4（负四）。

于是我们得到了一个非常漂亮的程序，但它就是做不对事。这很危险。尤其危险的是，它在许多情况下都能给出正确答案。例如，1+2+3 给出了正确答案（6），因为 1+(2+3) 等于 (1+2)+3。

从编程角度来看，我们根本上做错了什么？每当发现错误时，我们都应该问自己这个问题。这样我们或许就能避免一遍又一遍地犯同样的错误。

根本上，我们只是看了看代码然后猜测。这很少够好！我们必须理解代码在做什么，并且能够解释为什么它做对了。

分析我们的错误通常也是找到正确解决方案的最佳方式。我们在这里所做的是定义 expression() 先查找一个项，然后，如果该项后面跟着 + 或 -，就去查找一个表达式。我们的代码实际上实现了略有不同的语法：

```
Expression:
Term
Term "+" Expression    // addition
Term "-" Expression    // subtraction
```

与我们期望的语法的区别正好在于，我们希望 1-2-3 是表达式 1-2 后跟 - 再后跟项 3，但这里得到的是项 1 后跟 - 再后跟表达式 2-3。也就是说，我们希望 1-2-3 表示 (1-2)-3，但我们得到了 1-(2-3)。

是的，调试可能枯燥、棘手且耗时，但在此例中，我们实际上是在梳理你在小学学过并学会轻松应用的规则。问题在于，我们必须将规则教给计算机——而计算机的学习速度远不如你。

我们本可以定义 1-2-3 表示 1-(2-3) 而非 (1-2)-3，从而完全避免这次讨论。通常，最棘手的编程问题出现在我们必须匹配那些在我们开始使用计算机很久之前就由人类为人类建立的惯例规则时。

##### 5.5.2.3 表达式：第三次幸运

那么，现在怎么办？再看一遍语法（§5.5.2 中的正确语法）：任何表达式都以一个项开始，而这样的项后面可以跟着 + 或 -。因此，我们必须查找一个项，看它后面是否跟着 + 或 -，并不断这样做，直到不再有加号或减号。例如：

```
double expression() {
    double left = term();        // read and evaluate a Term
    Token t = get_token();       // get the next token
    while (t.kind=='+' || t.kind=='-') {    // look for a + or a -
        if (t.kind == '+')        // evaluate Term and add
            left += term();
        else
            left -= term();       // evaluate Term and subtract
        t = get_token();
    }
    return left;                 // finally: no more + or -; return the answer
}
```

这有点杂乱：我们不得不引入一个循环来不断查找加号和减号。我们也变得有点重复；我们对 + 和 – 进行了两次测试，并两次调用 get_token()。因为这掩盖了代码的逻辑，让我们就去掉对 + 和 - 测试的重复部分。

```
double expression()
{
    double left = term();     // read and evaluate a Term
    Token t = get_token();    // get the next token
    while (true) {
        switch (t.kind) {
        case '+':
            left += term();   // evaluate Term and add
            t = get_token();
            break;
        case '-':
            left -= term();   // evaluate Term and subtract
            t = get_token();
            break;
        default:
            return left;      // finally: no more + or -; return the answer
        }
    }
}
```

请注意——除了循环之外——这实际上与我们的第一次尝试（§5.6）非常相似。我们所做的是移除 expression() 中对 expression() 的引用，并用一个循环替代它。换句话说，我们将表达式语法规则中的 Expression 翻译成了一个循环，用于查找后跟 + 或 - 的项。

#### 5.5.3 项

项的语法规则与表达式规则非常相似：

- 项：
- 主表达式
- 项 "*" 主表达式
- 项 "/" 主表达式
- 项 "%" 主表达式

因此，代码也应该非常相似。这是第一次尝试：

```
double term()
{
    double left = primary();
    Token t = get_token();
    while (true) {
        switch (t.kind) {
        case '*':
            left *= primary();
            t = get_token();
            break;
        case '/':
            {
            double d = primary();
            if (d == 0) error("divide by zero");
            left /= d;
            t = get_token();
            break;
            }
        default:
            return left;
        }
    }
}
```

不幸的是，这无法编译：取余运算（%）未针对浮点数定义。编译器友好地告诉了我们这一点。当我们在第 §5.4 中自信地回答“可以！”以应对问题 5——“我们是否也应允许浮点输入？”时，我们实际上并未想透这个问题，成了 _功能蔓延_ 的受害者。这总是会发生！那我们该怎么办？我们可以在运行时检查 % 的两个操作数是否为整数，如果不是则报错。或者，我们可以干脆从计算器中去掉 %。现在先采用最简单的做法。我们随时可以稍后再添加 %（§6.5）。

在消除 % 情况后，该函数可正常工作；项被正确解析和求值。然而，有经验的程序员会注意到一个不希望的细节，这使得 `term()` 不可接受。如果你输入 2/0 会怎样？你不能除以零。如果尝试，计算机硬件会检测到这一点，并用一条不太有帮助的错误消息终止你的程序。缺乏经验的程序员会以痛苦的方式发现这一点。因此，我们最好进行检查并给出一条合适的错误消息：

```
double term()
{
    double left = primary();
    Token t = get_token();
    while (true) {
        switch (t.kind) {
        case '*':
            left *= primary();
            t = get_token();
            break;
        case '/':
            {
            double d = primary();
            if (d == 0) error("divide by zero");
            left /= d;
            t = get_token();
            break;
            }
    }
}





default:
    return left;
} } }

我们为什么要将处理 / 的语句放入一个块中？（§3.4.2.2，花括号 "{ }" 之间）。编译器坚持要求这样做。如果你想在 switch 语句的一个 case 中定义和初始化变量，必须将它们放在一个块内。

#### 5.5.4 原始表达式

原始表达式的语法规则也很简单：

```
Primary:
Number
"(" Expression ")"
```

实现它的代码有点混乱，因为语法错误的机会更多：

```
double primary()
{
    Token t = get_token();
    switch (t.kind) {
    case '(': // handle "( expression )"
    {
    double d = expression();
    t = get_token();
    if (t.kind != ')')
    error("')' expected");
    return d;
    }
    case '8': // we use '8' to represent a number
    return t.value; // return the number's value
    default:
    error("primary expected");
    }
    }
```

与 expression() 和 term() 相比，基本没有什么新内容。我们使用相同的语言原语、相同的处理 Token 的方式以及相同的编程技术。

### 5.6 尝试第一个版本

要运行这些计算器函数，我们需要实现 get_token() 并提供一个 main()。main() 非常简单：我们只需不断调用 expression() 并打印其结果：

```
int main()
try {
    while (cin)
        cout << expression() << '\n';
}
catch (exception& e) {
    cerr << e.what() << '\n';
    return 1;
}
catch (...) {
    cerr << "exception\n";
    return 2;
}
```

错误处理是常见的“样板代码”（§4.6.3）。我们将 get_token() 实现的描述推迟到 §5.8，先测试这个计算器的第一个版本。

### 试试看

这个计算器程序的第一个版本（包括 get_token()）可作为文件 calculator00.cpp 获得。让它运行起来并试用一下。

毫不奇怪，这个计算器的第一个版本并不完全像我们预期的那样工作。于是我们耸耸肩，问：“为什么不是？”或者更确切地说：“那么，它为什么是这样工作的？”以及：“它做了什么？”输入一个 2 并回车。无响应。再试一个回车，看看它是否在睡觉。仍然无响应。输入一个 3 并回车。无响应！输入一个 4 并回车。它回答 2！现在屏幕看起来像这样：

```
+   2
+   3
+   4
+   2
```

我们继续输入 5+6。程序响应一个 5，因此屏幕看起来像这样：

```
+   2
+   3
+   4
+   2
+   5+6
+   5
```

除非你以前编程过，否则你很可能非常困惑！事实上，即使是经验丰富的程序员也可能会困惑。这里发生了什么？此时，你试图退出程序。怎么做呢？我们“忘记”编写退出命令，但错误会导致程序退出，所以你输入一个 x，程序打印 Bad token 并退出。终于，有东西按计划工作了！

然而，我们忘记区分屏幕上的输入和输出。在尝试解决主要谜题之前，让我们先修复输出，以便更好地看到我们在做什么。暂时添加一个 = 来指示输出即可：

```
while (cin)
cout << "=" << expression() << "\n"; // version 2: '=' added
```

现在，输入与之前完全相同的字符序列，我们得到

```
2
3
4
=2
5+6
=5
x
Bad token
```

奇怪！试着弄清楚程序做了什么。我们试了另外几个例子，但让我们只看这个。这是一个谜题：

- 程序在第一个 2 和 3 以及回车后为什么没有响应？
- 我们输入 4 后，程序为什么没有响应 2，而是响应了 4？
- 5+6 之后，程序为什么回答 5，而不是 11？

从这样神秘的结果出发，有许多可能的处理方式。我们将在下一章中检查其中一些，但在这里，让我们先思考一下。程序可能在做错误的算术吗？这不太可能；计算机擅长算术。考虑当我们输入时会发生什么：

```
1 2 3 4 5+6 7+8 9 10 11 12
```

并回车。我们得到

```
1 2 3 4 5+6 7+8 9 10 11 12
=1
=4
=6
=8
=10
```

呃？没有 2 或 3。为什么是 4 而不是 9（即 4+5）？为什么是 6 而不是 13（即 6+7）？仔细看：程序输出每第三个标记！也许程序在不求值的情况下“吃掉”了我们的一些输入？确实如此。考虑 expression()：

```
double expression()
{
    double left = term();    // read and evaluate a Term
    Token t = get_token(); // get the next token
    while (true) {
        switch (t.kind) {
        case '+': // evaluate Term and add
            left += term();
            t = get_token();
            break;
        case '-':
            left -= term();    // evaluate Term and subtract
            t = get_token();
            break;
        default:
            return left;       // finally: no more + or -: return the answer
        }
    }
}
```

当 get_token() 返回的 Token 不是 + 或 – 时，我们就返回。我们不使用那个 Token，也不将其存储在任何地方供其他函数稍后使用。这不聪明。在甚至不确定输入是什么的情况下就丢弃输入，不可能是个好主意。快速查看显示 term() 有完全相同的问题。这解释了为什么我们的计算器每使用一个标记就吃掉两个标记。

让我们修改 expression()，使其不再“吃掉”标记。当程序不需要下一个标记 (t) 时，我们应该把它放在哪里？我们可以想出许多复杂的方案，但让我们直接得出显而易见的答案（一旦你看到它，就显而易见）：那个标记将由某个正在从输入读取标记的其他函数使用，所以让我们把标记放回输入流，以便其他函数可以再次读取它！实际上，你可以将字符放回 istream，但那不是我们真正想要的。我们想要处理标记，而不是操纵字符。我们想要一个处理标记的输入流，并且你可以将已经读取的标记放回其中。

所以，假设我们有一个标记流——一个名为 ts 的 Token_stream。再假设 Token_stream 有一个名为 get() 的成员函数，用于返回下一个标记，还有一个名为 putback(t) 的成员函数，用于将标记放回流中。我们将在了解如何使用它之后，在 §5.8 中实现这个 Token_stream。有了 Token_stream，我们可以重写 expression()，使其将不使用的标记放回 Token_stream：

```
double expression()
{
    double left = term();    // read and evaluate a Term
    Token t = ts.get();      // get the next Token from the Token stream
    while (true) {
        switch (t.kind) {
        case '+':
            left += term();    // evaluate Term and add
            t = ts.get();
            break;
        case '-':
            left -= term();    // evaluate Term and subtract
            t = ts.get();
            break;
        default:
            ts.putback(t); // put t back into the token stream
            return left; // finally: no more + or -; return the answer
        }
    }
}
```

此外，我们必须对 term() 做出相同的更改：

```
double term()
{
    double left = primary();
    Token t = ts.get(); // get the next Token from the Token stream
    while (true) {
        switch (t.kind) {
        case '*':
            left *= primary();
            t = ts.get();
            break;
        case '/':
            {
            double d = primary();
            if (d == 0) error("divide by zero");
            left /= d;
            t = ts.get();
            break;
            }
        default:
            ts.putback(t); // put t back into the Token stream
            return left;
        }
    }
}
```

对于我们的最后一个解析器函数 primary()，我们只需将 get_token() 改为 ts.get()；primary() 使用它读取的每个标记。

这里使用的解析器风格称为递归下降，在工业规模上非常流行，因为它能产生简洁的代码并提供良好的错误消息。

### 5.7 尝试第二个版本

那么，我们准备好测试第二个版本了。这个计算器程序的第二个版本（包括 Token_stream）可作为文件 calculator01.cpp 获得。让它运行起来并试用一下。输入一个 2 并回车。无响应。再试一个回车，看看它是否在睡觉。仍然无响应。输入一个 3 并回车，它回答 2。尝试 2+2 并回车，它回答 3。现在你的屏幕看起来像这样：



```
2
3
=2
2+2
=3
```

嗯。也许我们在 expression() 和 term() 中引入和使用 putback() 并没有解决问题。让我们尝试另一个测试：

```
2 3 4+2*3-3
=2
=3
=4
=5
```

是的！这些是正确答案！但最后一个答案（6）缺失了。我们仍然有一个符号前瞻问题。不过，这次问题不在于我们的代码“吃掉”字符，而在于在输入下一个表达式之前，不会对表达式产生任何输出。表达式的结果不会立即打印；输出会被推迟，直到程序看到下一个表达式的第一个符号。不幸的是，程序在输入下一个表达式后按下回车键之前，看不到那个符号。问题并非真正错误；只是响应有点慢。

我们该如何修复这个问题？一个显而易见的解决方案是要求一个“打印命令”。因此，让我们在表达式后接受一个分号来终止它并触发输出。顺便，让我们添加一个“退出命令”以允许优雅退出。字符 q（表示“退出”）非常适合作为退出命令。在 main() 中，我们有

```
while (cin) {
    cout << "= " << expression() << '\n'; // version 2: '=' added
}
```

我们可以将其改为更杂乱但更有用的版本

```
double val = 0; // version 3: 'q' and ';' added
while (cin) {
    Token t = ts.get();
    if (t.kind == 'q') // 'q' for 'quit'
        break;
    if (t.kind == ';') // ';' for 'print now'
        cout << "= " << val << '\n';
    else {
        ts.putback(t);
        val = expression();
    }
}
```

现在计算器实际上可以使用了。例如，我们得到

```
2;
=2
2+3;
=5
3+4*5;
=23
q
```

此时，我们有了计算器的一个良好初始版本。它不完全是我们想要的，但我们有一个可以用作构建更可接受版本基础的程序。重要的是，我们现在可以逐一纠正问题并添加功能，同时在进行过程中保持一个可运行的程序。

### 5.8 符号流

在进一步改进计算器之前，让我们展示 Token_stream 的实现。毕竟，在获得正确输入之前，什么都不起作用——完全什么都不起作用。我们首先实现了 Token_stream，但在展示最小解决方案之前，不想过多偏离计算问题。

我们计算器的输入是一串符号，就像上面为 (1.5.4)+11 所示的那样（§5.3.3）。我们需要的是从标准输入 cin 读取字符，并在程序请求时向其提供下一个符号的东西。此外，我们发现——即我们的计算器程序——经常读取多了一个符号，因此我们必须能够将其放回以供稍后使用。这很典型且基础；当你看到 1.5+4 并严格从左到右阅读时，你怎么能在不读取 + 的情况下知道数字 1.5 已经完全读取了呢？在看到 + 之前，我们可能正在读取 1.55555。因此，我们需要一个“流”，当我们使用 get() 请求时它会产生一个符号，并且我们可以使用 putback() 将符号放回流中。我们在 C++ 中使用的一切都有类型，因此我们必须从定义 Token_stream 类型开始。

你可能注意到了 §5.3.3 中 Token 定义里的 public:。在那里，它没有明显的目的。对于 Token_stream，我们需要它并必须解释其功能。C++ 用户定义的类型通常由两部分组成：公共接口（标记为 public:）和实现细节（标记为 private:）。其思想是将类型用户方便使用所需的内容与我们实现该类型所需的细节分开，但我们宁愿用户不要去碰这些细节：

```
class Token_stream {
public:
    // user interface
private:
    // implementation details
    // (not directly accessible to users of Token_stream)
};
```

显然，用户和实现者通常只是我们“扮演不同的角色”，但区分（面向用户的）公共接口和（仅供实现者使用的）私有实现细节，是构建代码的强大工具。公共接口应仅包含用户需要的内容，通常是一组函数。私有实现包含实现这些公共函数所需的内容，通常是用户不需要知道也不应直接使用的数据和处理杂乱细节的函数。

让我们稍微详细说明一下 Token_stream 类型。用户从它那里想要什么？显然，我们想要 get() 和 putback() 函数——这就是我们发明符号流概念的原因。Token_stream 的作用是从它读取的输入字符中生成 Tokens，因此我们需要定义一个从 cin 读取的 Token_stream。因此，最简单的 Token_stream 如下所示：

```
class Token_stream {
public:
    Token get();    // get a Token
    void putback(Token t);    // put a Token back
private:
    // ... implementation details ...
};
```

用户使用 Token_stream 所需的就是这些。有经验的程序员会好奇为什么 cin 是字符的唯一可能来源，但我们决定从键盘获取输入。我们将在第 6 章的练习中重新审视这个决定。

为什么我们使用“冗长”的名称 putback() 而不是逻辑上足够的 put()？我们想强调 get() 和 putback() 之间的不对称性；这是一个输入流，而不是也可用于一般输出的东西。此外，istream 有一个 putback() 函数：命名一致性是系统的有用属性。它帮助人们记住，并帮助人们避免错误。

现在我们可以创建并使用一个 Token_stream：

```
Token_stream ts;    // a Token_stream called ts
Token t = ts.get();    // get next Token from ts
// ...
ts.putback(t);    // put the Token back into ts
```

编写计算器其余部分所需的就是这些。

#### 5.8.1 实现 Token_stream

现在，我们需要实现这两个 Token_stream 函数。我们如何表示一个 Token_stream？也就是说，我们需要在 Token_stream 中存储什么数据才能完成它的工作？我们需要为放回 Token_stream 的任何符号预留空间。为了简化，假设我们一次最多只能放回一个符号。这恰好对我们的程序（以及许多许多类似的程序）是足够的。这样，我们只需要一个 Token 的空间和一个指示该空间是满还是空的指示符：

```
class Token_stream {
public:
    Token get();    // get a Token (get() is defined in §5.8.2)
    void putback(Token t);    // put a Token back
private:
    bool full = false;    // is there a Token in the buffer?
    Token buffer;    // putback() saves its token here
};
```

请注意我们可以在类内部初始化数据成员的方式。这称为默认成员初始化或类内初始化（§8.4.2）。

现在，我们可以定义这两个成员函数。putback() 很简单，所以我们先定义它。putback() 成员函数将其参数放回 Token_stream 的缓冲区：

```
void Token_stream::putback(Token t)
{
    buffer = t;    // copy t to buffer
    full = true;   // buffer is now full
}
```

关键字 void（意为“无”）用于指示 putback() 不返回值。

当我们在类定义之外定义类的成员时，必须说明该成员属于哪个类。我们使用 class_name::member_name 表示法来实现这一点。在此例中，我们定义 Token_stream 的成员 putback。

为什么我们要在类之外定义 Token？主要原因是清晰性：类定义（主要）说明类能做什么。成员函数定义是指定如何做事情的实现。我们更喜欢将它们放在“不会分散注意力的其他地方”。我们的理想是程序中的每个逻辑实体都能放在一屏幕上。如果成员函数定义放在类定义之外，类定义通常可以做到这一点，但如果放在类定义内部（“类内”），则不行。

如果我们想确保在两次使用 putback() 之间不尝试在没有读取中间放回内容（使用 get()）的情况下再次使用它，我们可以添加一个测试：

```
void Token_stream::putback(Token t)
{
    if (full) error("putback() into a full buffer");
    buffer = t;    // copy t to buffer
    full = true;   // buffer is now full
}
```

对 full 的测试检查前置条件（§4.7.3.1）“缓冲区是否已满？”

显然，Token_stream 应该一开始是空的。也就是说，full 应该在第一次调用 get() 之前保持 false。我们通过在 Token_stream 的定义中直接初始化成员 full 来实现这一点。

#### 5.8.2 读取符号

所有的实际工作都由 get() 完成。如果 Token_stream::buffer 中没有已有的 Token，get() 必须从 cin 读取字符并将它们组合成 Tokens：



```
Token Token_stream::get()
{
 if (full) { // do we already have a Token ready?
 full = false; // remove Token from buffer
 return buffer;
 }
 char ch = 0;
 if (cin >> ch) // note that >> skips whitespace (space, newline, tab, etc.)
 error("no input");

 switch (ch) {
 case ';': // for "print"
 case 'q': // for "quit"
 case '?':
 case '(': case ')': case '+': case '-': case '*': case '/':
 case '%': // let each character represent itself

 case '0': case '1': case '2': case '3': case '4':
 case '5': case '6': case '7': case '8': case '9':
 {
 cin.putback(ch); // put digit back into the input stream
 double val = 0;
 cin >> val; // read a floating-point number
 return Token('8',val); // let '8' represent "a number"
 }
 default:
 error("Bad token");
 }
}
```

让我们详细检查 get()。首先我们检查缓冲区中是否已经有一个 Token。如果有，我们可以直接返回它：

```
if (full) {
 full = false; // remove Token from buffer
 return buffer;
}
```

只有当 full 为 false（即缓冲区中没有 token）时，我们才需要处理字符。在这种情况下，我们读取一个字符并适当处理它。我们查找括号、运算符和数字。任何其他字符都会导致调用 error() 从而终止程序：

```
default:
error("Bad token");
```

error() 函数在 §4.6.3 中有描述，我们在 PPP_support 中使其可用。

我们必须决定如何表示不同种类的 Token；也就是说，我们必须为成员 kind 选择值。为了简单和易于调试，我们决定让 Token 的 kind 就是括号和运算符本身。这导致对括号和运算符进行极其简单的处理：

```
case '(': case ')': case '*': case '-': case '+': case '/':
    return Token(ch); // let each character represent itself
```

老实说，在我们的第一个版本中，我们忘记了用于“print”的 ';' 和用于“quit”的 'q'。直到我们在第二个解决方案中需要它们时才添加它们。

#### 5.8.3 读取数字

现在我们只需处理数字。这其实并不容易。我们如何真正找到 123 的值？嗯，那是 100+20+3，但 12.34 呢，我们应该接受科学计数法吗，例如 12.94e5？我们可以花几小时或几天来把这做对，但幸运的是，我们不必这样做。输入流知道 C++ 浮点数字面量长什么样，以及如何将其转换为 double 类型的值。我们所要做的就是想办法让 cin 在 get() 内部为我们完成此事：

```
case '.':
case '0': case '1': case '2': case '3': case '4':
case '5': case '6': case '7': case '8': case '9':
{
    cin.putback(ch); // put digit back into the input stream
    double val = 0;
    cin >> val; // read a floating-point number
    return Token('8',val); // let '8' represent "a number"
}
```

我们——有些武断地——选择了 '8' 来在 Token 中表示“一个数字”。

我们如何知道一个数字即将到来？嗯，如果我们根据经验猜测或查阅 C++ 参考手册（§0.4.1），我们会发现数字字面量必须以数字或 .（小数点）开头。因此，我们对此进行测试。接下来，我们希望让 cin 读取数字，但我们已经读取了第一个字符（数字或点），所以直接让 cin 处理其余部分会得到错误的结果。我们可以尝试将第一个字符的值与 cin 读取的“其余部分”的值结合起来；例如，如果有人输入了 123，我们会得到 1，cin 会读取 23，然后我们需要给 23 加上 100。真糟糕！而这只是个简单的情况。幸运的是（这并非偶然），cin 的工作方式很像 Token_stream，你可以把一个字符放回它。因此，我们不进行任何复杂的算术运算，只是把初始字符放回 cin，然后让 cin 读取整个数字。

请注意，我们一次又一次地避免进行复杂的工作，而是寻找更简单的解决方案——通常依赖于库功能。这就是良好编程的本质：不断追求简单。有时这被——有些戏谑地——表述为“好程序员是懒惰的”。就这个意义上说（也只有在这个意义上），我们应该“懒惰”；如果我们能找到编写更少代码的方法，为什么要写大量代码呢？

### 5.9 程序结构

正如谚语所说，有时一叶障目，不见泰山。同样，在查看程序的所有函数、类等时，很容易失去对整体程序的把握。因此，让我们来看看省略了细节的程序：

```
#include "PPP.h"

class Token { ... };
class Token_stream { ... };

void Token_stream::putback(Token t) { ... }
Token Token_stream::get() { ... }

Token_stream ts; // provides get() and putback()
double expression(); // declaration so that primary() can call expression()

double primary() { ... } // deal with numbers and parentheses
double term() { ... } // deal with * and /
double expression() { ... } // deal with + and -

int main() { ... } // main loop and deal with errors
```

声明的顺序很重要。你不能在声明名称之前使用它，因此 ts 必须在 ts.get() 使用它之前被声明，且来自 PPP_support 的 error() 必须在解析器函数之前被声明，因为它们都使用它。

我们可以用图形表示（省略对 error() 的调用——每个人都会调用 error()）：

![](img/6af7720f6819df1efc73b9c641320024_159_0.png)

调用图中有一个有趣的循环：expression() 调用 term()，term() 调用 primary()，primary() 又调用 expression()。这意味着我们不能仅仅定义这三个函数：不存在一种顺序能让我们在每个函数被使用之前都定义它。我们需要至少一个不是定义的声明。我们选择声明（“前置声明”）expression()。

但这有效吗？在某种意义上说，它是有效的。它可以编译、运行，正确地计算表达式，并给出不错的错误消息。但它以我们喜欢的方式工作吗？出乎意料的答案是“并不完全是”。我们尝试了 §5.6 中的第一个版本并修复了一个严重错误。这个第二个版本（§5.7）仍然存在问题。但这没问题（也是预料之中的）。它足以满足其主要目的，即作为我们可以用来验证基本想法并获得反馈的东西。就此而言，它是成功的，但试试看：它（仍然）会让你抓狂！

### 试试这个

让上面展示的计算器运行起来，看看它做什么，并尝试弄清楚它为什么是这样工作的。

## 练习

这个练习涉及对一个有缺陷的程序进行一系列修改，将其从无用变成相当有用的东西。

- [1] 从文件 `calculator02buggy.cpp` 中获取计算器。使其能够编译。你需要找到并修复一些错误。这些错误不在书的文本中。在 `calculator02buggy.cpp` 中找到故意插入的三个逻辑错误并删除它们，以便计算器产生正确的结果。
- [2] 将用作退出命令的字符从 `q` 改为 `x`。
- [3] 将用作打印命令的字符从 `;` 改为 `=`。
- [4] 在 `main()` 中添加一行欢迎语：
  "欢迎使用我们的简单计算器。
  请使用浮点数输入表达式。"
- [5] 通过提及可用的运算商以及如何打印和退出来改进该欢迎语。

## 复习

- [1] 我们所说的“编程即理解”是什么意思？
- [2] 本章详细介绍了计算器程序的创建。写一篇简短的分析，说明计算器应该能够做什么。
- [3] 你如何将问题分解为更小的可管理部分？
- [4] 为什么创建程序的小型有限版本是个好主意？
- [5] 为什么功能蔓延是个坏主意？
- [6] 软件开发的三个主要阶段是什么？
- [7] 什么是“用例”？
- [8] 测试的目的是什么？
- [9] 根据本章的大纲，描述 Term、Expression、Number 和 Primary 之间的区别。
- [10] 在本章中，输入被分解为其组成部分：Terms、Expressions、Primaries 和 Numbers。为 (17+4)/(5-1) 执行此操作。
- [11] 为什么程序中没有名为 `number()` 的函数？
- [12] 什么是标记（token）？
- [13] 什么是语法？什么是语法规则？
- [14] 什么是类？我们使用类来做什么？
- [15] 我们如何为类的成员提供默认值？
- [16] 在 expression 函数中，为什么 `switch` 语句的默认情况是“放回”token？





- [17] 什么是“前瞻”？
- [18] putback() 的作用是什么，为什么它有用？
- [19] 为什么余数（取模）运算 % 在 term() 中难以实现？
- [20] Token 类的两个数据成员分别用于什么？
- [21] 为什么我们（有时）将类的成员分为私有成员和公有成员？
- [22] 当 Token_stream 类的缓冲区中有一个标记且调用 get() 函数时会发生什么？
- [23] 为什么在 Token_stream 类的 get() 函数的 switch 语句中添加了 ':' 和 'q' 字符？
- [24] 我们何时应该开始测试程序？
- [25] 什么是“用户定义类型”？我们为什么需要它？
- [26] C++“用户定义类型”的接口是什么？
- [27] 为什么我们希望依赖代码库？

## 术语

| 分析 | 语法 | 原型 | 类 |
|---|---|---|---|
| 实现 | 伪代码 | 类成员 | 接口 |
| 公有 | 数据成员 | 成员函数 | 语法分析器 |
| 设计 | 解析器 | 标记 | 除以零 |
| 私有 | 用例 | 标记流 | 前瞻 |

## 练习

- [1] 如果你还没有做，请完成本章中的 TRY THIS 练习。
- [2] 在程序中添加使用 {} 以及 () 的功能，使 {(4+5)+6} / (3+4) 成为有效表达式。
- [3] 添加阶乘运算符：使用符号 ! 运算符表示“阶乘”。例如，表达式 7! 表示 7 · 6 · 5 · 4 · 3 · 2 · 1。使 ! 的优先级高于 * 和 /；也就是说，7+8! 表示 7+(8!) 而不是 (7+8)!。首先修改语法以考虑更高级别的运算符。为了符合阶乘的标准数学定义，让 0! 求值为 1。提示：计算器函数处理 double 类型，但阶乘仅定义于 int 类型，因此仅对于 x!，将 x 赋值给 int 并计算该 int 的阶乘。
- [4] 定义一个类 Name_value，它保存一个字符串和一个值。重新编写第 3 章练习 20，使用 vector<Name_value> 而不是两个 vector。
- [5] 为按位逻辑表达式编写语法。按位逻辑表达式与算术表达式非常相似，只是运算为 !（非）、~（补码）、&（与）、|（或）和 ^（异或）。每个运算符对其整数操作数的每个位执行操作（参见 PPP2 §25.5）。! 和 ~ 是前缀一元运算符。^ 的优先级高于 +（就像 * 的优先级高于 +），因此 x|y^z 表示 x|(y^z) 而不是 (x|y)^z。& 运算符的优先级高于 ^，因此 x&y^z 表示 x&(y^z)。
- [6] 重做第 4 章练习 12 中的“公牛与奶牛”游戏，使用四个字母而不是四个数字。

- [7] 编写一个程序，读取数字并将它们组合成整数。例如，123 被读取为字符 1、2 和 3。程序应输出 123 is 1 hundred and 2 tens and 3 ones。数字应作为 int 值输出。处理一位、两位、三位或四位数字。提示：要从字符 '5' 得到整数值 5，减去 '0'，即 '5'-'0'==5。

- [8] 排列是集合的有序子集。例如，假设你想为保险柜选一个组合。有 60 个可能的数字，你需要三个不同的数字作为组合。组合有 P(60,3) 个排列，其中 P 由公式 P(a, b) = (a!)/((a - b)!) 定义，其中 ! 用作后缀阶乘运算符。例如，4! 是 4*3*2*1。

组合与排列类似，只是对象的顺序无关。例如，如果你要制作一个“香蕉分割”圣代，并希望从你拥有的五种冰淇淋口味中使用三种不同的口味，你可能不在乎是将一勺香草味放在开始、结束还是盛菜盘中。组合的公式是 C(a, b) = (P(a, b))/(b!)。

设计一个程序，要求用户输入两个数字，询问他们是否想要计算排列或组合，并打印出结果。这将有几个部分。对上述要求进行分析。写出程序将要做的确切内容。然后，进入设计阶段。为程序编写伪代码，并将其分解为子组件。该程序应具有错误检查。确保所有错误输入都会生成良好的错误消息。

## 后记

理解输入是编程的基本活动之一。每个程序以某种方式都面临这个问题。理解直接由人类产生的东西是最难的问题之一。例如，语音识别的许多方面仍然是研究问题。这个问题的简单变体，例如我们的计算器，通过使用语法来定义输入来应对。

## 完成程序

> 保持简单：
> 尽可能简单，
> 但不要过于简单。
> – Albert Einstein

编写程序涉及逐步完善我们想要做什么以及如何表达它的想法。在第 5 章中，我们生成了计算器程序的初始工作版本。在这里，我们将对其进行改进。完成程序——即使其适合用户和维护者——涉及改进用户界面，对错误处理进行一些严肃的工作，添加一些有用的功能，并重构代码以便于理解和修改。

- §6.1 简介
- §6.2 输入和输出
- §6.3 错误处理
- §6.4 负数
- §6.5 余数：%
- §6.6 清理代码
- 符号常量。函数的使用。代码布局。注释
- §6.7 从错误中恢复
- §6.8 变量
- 变量和定义。引入名称。预定义名称。我们到那里了吗？

### 6.1 简介

当你的程序第一次开始“合理”运行时，你可能大约完成了一半。对于大型程序或如果行为不当可能造成伤害的程序，你离完成还远得多。一旦程序“基本能工作”，真正的乐趣就开始了！那时我们有足够的可工作代码来尝试想法。

在本章中，我们将指导你了解专业程序员在尝试改进第 5 章计算器时可能有的考虑。请注意，这里提出的关于程序的问题和考虑的问题远比计算器本身更有趣。我们所做的是给出一个示例，说明真实程序如何在需求和约束的压力下演变，以及程序员如何逐步改进代码。

### 6.2 输入和输出

如果你回顾第 5 章的开头，你会发现我们决定用以下内容提示用户：

- 表达式：
- 并用以下内容报告答案：
- 结果：

在急于让程序运行时，我们完全忘记了这一点。这很典型。我们不能一直考虑一切，所以当我们停下来反思时，我们会发现我们忘记了什么。

对于某些编程任务，初始需求无法更改。这通常是一项过于僵化的政策，会导致程序成为解决其编写所要解决的问题的不必要的糟糕方案。因此，让我们考虑一下，假设我们可以更改程序应该做什么的规范，我们会怎么做。我们真的希望程序写出 表达式：和 结果：吗？我们怎么知道？仅仅“思考”很少有帮助。我们必须尝试并看看什么效果最好。

```
2+3;5+7;2+9;
```

目前给出

```
= 5
= 35
= 11
```

如果我们使用 表达式：和 结果：，我们会得到

```
Expression: 2+3; 5+7; 2+9;
Result: 5
Expression: Result: 35
Expression: Result: 11
Expression:
```

我们确信有些人会喜欢一种风格，而其他人会喜欢另一种。在这种情况下，我们可以考虑给人们选择，但对于这个简单的计算器来说，这会过于复杂，所以我们必须决定。我们认为写出 表达式：和 结果：有点太“沉重”和分散注意力了。

使用这些，实际的表达式和结果只占屏幕上显示内容的一小部分，既然表达式和结果才是重要的，就不应该有任何东西分散注意力。另一方面，除非我们以某种方式将用户输入的内容与计算机输出的内容分开，否则结果可能会令人困惑。在初始调试期间，我们添加了 = 作为结果指示器。我们还希望有一个简短的“提示”来指示程序想要输入。> 字符通常用作提示：

```
> 2+3;
= 5
> 5-7;
= 35
>
```

这看起来好多了，我们可以通过对 main() 的主循环进行微小更改来实现：

```
double val = 0;
while (cin) {
    cout << " > ";        // print prompt
    Token t = ts.get();
    if (t.kind == 'q') break;
    if (t.kind == ';')
        cout << " = " << val << '\n';  // print result
    else
        ts.putback(t);
    val = expression();
}
```

不幸的是，将多个表达式放在一行上的结果仍然很混乱：

```
> 2+3; 5-7; 2+9;
= 5
> = 35
> = 11
>
```

基本问题是，我们在开始时没有考虑到一行上有多个表达式（至少我们假装没有考虑）。我们想要的是

```
> 2+3; 5-7; 2+9;
= 5
= 35
= 11
>
```

这看起来是对的，但不幸的是，没有真正明显的方法来实现它。我们首先查看了 main()。有没有一种方法可以只在 > 后面不是紧跟 = 时才写出 >？我们不知道！我们需要在 get() 之前查看 Token，但我们不知道 get() 实际上是读取新字符，还是只是给我们一个来自它已经从键盘读取的字符的 Token。换句话说，我们必须对 Token_stream 进行一些修改才能做出这个最终改进。

目前，我们决定现有的就足够了。如果我们发现必须修改 Token_stream，我们会重新考虑这个决定。但是，为了获得微小的优势而进行重大结构更改是不明智的，而且我们还没有彻底测试计算器。





### 6.3 错误处理

一旦我们有了一个“基本可用”的程序，首先要做的就是尝试破坏它；也就是说，我们尝试向它输入数据，希望让它表现异常。我们说“希望”，因为这里的挑战是尽可能多地发现错误，以便在别人发现之前修复它们。如果你带着“我的程序能运行，我不会犯错！”的态度进行这项练习，你就不会发现很多 bug，而且在发现 bug 时会感到难过。你就是在跟自己玩心理游戏！测试时的正确态度是“我要破坏它！我比任何程序都聪明——甚至比我自己的程序也聪明！”。因此，我们向计算器输入一组正确和错误的表达式。例如：

```
1+2+3+4+5+6+7+8
1-2-3-4
1+2
:::
(1+3;
(1+4;
1+2/3%4+5-6;
();
1+;
+1
1++;
1/0;
1.0;
10;
1+2;
-2;
-2;;;
234567890123456;
'a';
q
1+q
1+2; q
```

> **试试看**
> 向计算器输入几个这样的“有问题”的表达式，并尝试找出有多少种方法可以让它表现异常。你能让它崩溃吗，也就是说，绕过我们的错误处理并产生机器错误？我们认为你做不到。你能让它在没有有用错误消息的情况下退出吗？你可以。

从技术上讲，这被称为测试（§4.7.4）。有些人靠做这件事——破坏程序——为生。测试是软件开发中非常重要的一部分，而且实际上很有趣。一个大问题是：“我们能否系统地测试程序，从而找出所有错误？”这个问题没有一般性答案；也就是说，没有适用于所有程序的答案。但是，当你认真对待测试时，对于许多程序你可以做得相当好。你尝试系统地创建测试用例，并且以防你选择测试的策略不完整，你会做一些“不合理”的测试，例如

```
Mary had a little lamb
srvrtqiowcbel7treaewre-wqcntretrewu754389652743nvcqnwq;
|@#%&^('{);
```

有一次，在测试编译器时，我养成了将报告编译器错误的电子邮件直接输入编译器的习惯——包括邮件头、用户的解释以及所有内容。这并不“合理”，因为“没有人会这样做”。但是，理想情况下，程序应该捕获所有错误，而不仅仅是合理的错误，很快那个编译器就对“奇怪的输入”非常有抵抗力了。

计算器从键盘获取输入。这使得测试变得乏味：每次我们做出改进，都必须再次输入大量测试用例，以确保没有破坏任何东西。如果我们能将测试用例存储在某个地方，并用单个命令运行它们，那会好得多。某些操作系统（尤其是 Unix）使得让 cin 从文件读取而无需修改程序变得非常简单，同样可以将 cout 的输出重定向到文件。如果这不方便，我们必须修改程序以使用文件（参见 §9）。

现在考虑：

```
1+2; q
```

和

```
1+2 q
```

我们希望两者都打印结果（3）然后退出程序。奇怪的是，

```
1+2 q
```

做到了，但看起来更整洁的

```
1+2; q
```

会引发 Primary expected 错误。我们应该在哪里查找这个错误？当然是在处理 ; 和 q 的 main() 中。我们相当仓促地添加了那些“打印”和“退出”命令，以使计算器能够工作（§5.7）。现在我们为那种仓促付出了代价。再考虑一下：

```
double val = 0;
while (cin) {
    cout << "> ";
    Token t = ts.get();
    if (t.kind == 'q')
        break;
    if (t.kind == ';')
        cout << "= " << val << '\n';
    else
        ts.putback(t);
    val = expression();
}
```

如果我们发现分号，就会立即调用 expression() 而不检查 q。expression() 首先做的事情是调用 term()，term() 首先调用 primary()，primary() 找到 q。字母 q 不是 Primary，因此我们会得到错误消息。所以，我们应该在检查分号后测试 q。顺便修正逻辑时，我们觉得需要稍微简化一下逻辑，因此完整的 main() 如下

```
int main()
try
{
    while (cin) {
        cout << "? ";
        Token t = ts.get();
        while (t.kind == ";");    // eat ';'
        t = ts.get();
        if (t.kind == 'q')    return 0;
        ts.putback(t);
        cout << "= " << expression() << "\n";
    }
    return 0;
}
catch (exception& e) {
    cerr << e.what() << "\n";
    return 1;
}
catch (...) {
    cerr << "exception \n";
    return 2;
}
```

这使得错误处理相当健壮。因此，我们可以开始考虑还可以做些什么来改进计算器。

### 6.4 负数

如果你测试了计算器，你会发现它不能优雅地处理负数。例如，这是一个错误：

```
-1/2
```

我们必须写

```
(0-1)/2
```

这不可接受。

在后期调试和测试中发现此类问题很常见。只有现在，我们才有机会看到我们的设计实际上做了什么，并获得允许我们完善想法的反馈。在规划项目时，明智的做法是尽量保留时间和灵活性，以便从我们在这里学到的教训中受益。不幸的是，常常“发布 1.0”在没有必要的完善的情况下就被交付，因为紧迫的进度或僵化的项目管理策略阻止了对规范的“晚期”更改。“晚期”添加“功能”尤其令人畏惧。实际上，当一个程序对其设计者的简单使用已经足够好，但尚未准备好交付时，它在开发序列中并不是“晚期”；而是我们可以从与程序的扎实经验中受益的最早时间。现实的进度表会考虑到这一点。

在这种情况下，我们基本上需要修改语法以允许一元负号。最简单的更改似乎在 Primary 中。我们有

```
Primary:
    Number
    "(" Expression ")"
```

我们需要类似这样的东西

```
Primary:
    Number
    "(" Expression ")"
    "-" Primary
    "+" Primary
```

我们添加了一元加号，因为 C++ 就是这样做的。当我们有了一元负号，有人总是会尝试一元加号，直接实现它比解释它为什么无用更容易。实现 Primary 的代码变为。

```
double primary()
{
    Token t = ts.get();
    switch (t.kind) {
    case '(':              // handle "(" expression ")"
        {
            double d = expression();
            t = ts.get();
            if (t.kind != ')') error("')' expected");
            return d;
        }
    case '8':              // we use '8' to represent a number
        return t.value;    // return the number's value
    case '-':
        return - primary();
    case '+':
        return primary();
    default:
        error("primary expected");
    }
}
```

这如此简单，以至于第一次就成功了。

### 6.5 余数：%

当我们最初分析计算器的理念时，我们希望有余数（取模）运算符：%。但是，% 对浮点数未定义，所以我们退让了。现在我们可以再次考虑它。这应该很简单：

- [1] 我们将 % 添加为一个 Token。
- [2] 我们为 % 定义一个含义。

我们知道 % 对整数操作数的含义。例如：

```
> 2%3;
> 2
> 3%2;
> 1
> 5%3;
> 2
```

但是，我们应该如何处理不是整数的操作数？考虑：

```
> 6.7%3.3;
```

结果值应该是什么？没有完美的技术答案。但是，取模通常定义为浮点操作数。特别是，x%y 可以定义为 x%y=x-y*int(x/y)，因此 6.7%3.3=6.7-3.3*int(6.7/3.3)，即 0.1。这可以使用标准库函数 fmod()（浮点取模）（PPP2，§24.8）轻松完成。我们修改 term() 以包含

```
case '%':
{
    double d = primary();
    if (d == 0)
        error("%:divide by zero");
    left = fmod(left,d);
    t = ts.get();
    break;
}
```

或者，我们可以禁止在浮点参数上使用 %。我们检查浮点操作数是否有小数部分，如果有则给出错误消息。确保 % 的 int 操作数的问题是缩小问题（§2.9）的变体，因此我们可以使用 narrow（§7.4.7）来解决它：

```
case '%':
{
    int i1 = narrow_int(left);
    int i2 = narrow_int(primary());
    if (i2 == 0)
        error("%: divide by zero");
    left = i1%i2;
    t = ts.get();
    break;
}
```

对于一个简单的计算器，任一解决方案都可以。

### 6.6 清理代码

我们对代码做了几处更改。我们认为，这些都是改进，但代码开始看起来有点混乱。现在是审查代码的好时机，看看是否可以使其更清晰、更简短，添加和改进注释等。换句话说，我们还没有完成



将程序开发至适合由他人接手维护的状态。除了几乎完全没有注释之外，计算器代码其实并不糟糕，但让我们做一些清理工作。

#### 6.6.1 符号常量

回过头来看，我们发现使用'8'来表示包含数值的Token很奇怪。用来表示数字Token的值是什么其实并不重要，只要该值与表示其他各种Token的所有值都不同即可。然而，代码看起来有点奇怪，我们不得不在注释中不断提醒自己：

```
case '8':
    return t.value;    // we use '8' to represent a number
case '-':
    return -primary();
```

老实说，我们也犯了一些错误，输入了'0'而不是'8'，因为我们忘记了自己选择使用哪个值。换句话说，在操作Token的代码中直接使用'8'是粗心的、难以记住的且容易出错的；'8'是我们在§3.3.1中警告过的那些"魔法常量"之一。我们本应该做的是为用来表示数字的常量引入一个符号名称。

```
constexpr char number = '8'; // t.kind=number means that t is a number Token
```

constexpr修饰符（§3.3.1）只是告诉编译器，我们正在定义一个不应该更改的对象：例如，赋值number='0'会导致编译器给出错误消息。有了number的定义，我们就不再需要显式使用'8'了。上面primary中的代码片段现在变成了

```
case number:
    return t.value;    // return the number's value
case '-':
    return -primary();
```

这不需要注释。我们不应该在注释中说明代码能够清晰直接表达的内容。反复解释某事的注释通常表明代码应该得到改进。

同样，Token_stream::get()中识别数字的代码变成了

```
case '-':
    case '0': case '1': case '2': case '3': case '4':
    case '5': case '6': case '7': case '8': case '9':
    {
        cin.putback(ch);    // put digit back into the input stream
        double val;
        cin >> val;    // read a floating-point number
        return Token{number,val};
    }
```

我们可以考虑为所有Token引入符号名称，但这似乎有点过度了。毕竟，'('和'+'作为(和+的表示法，已经是再直观不过了。浏览所有Token，只有用于"print"（或"终止表达式"）的';'和用于"quit"的'q'似乎是任意的。为什么不用'p'和

'e'呢？在较大的程序中，这种晦涩且任意的表示法迟早会成为问题的根源，因此我们引入了

```
constexpr char quit = 'q'; // t.kind==quit means that t is a quit Token
constexpr char print = ';'; // t.kind==print means that t is a print Token
```

现在我们可以这样写main()循环：

```
while (cin) {
    cout << ">";
    Token t = ts.get();
    while (t.kind == print)
        t=ts.get();
    if (t.kind == quit)
        return 0;
    ts.putback(t);
    cout << "=" << expression() << '\n';
}
```

为"print"和"quit"引入符号名称使代码更易读。此外，这不会鼓励阅读main()的人对"print"和"quit"的表示方式做出假设。例如，如果我们决定将"quit"的表示更改为"e"（表示"exit"），也不足为奇。现在这不需要对main()进行任何更改。

现在字符串">"和"="显得突出。为什么代码中会有这些"魔法"字面量？阅读main()的新程序员怎么能猜到它们的用途呢？也许我们应该添加注释？添加注释可能是个好主意，但引入符号名称更有效：

```
constexpr string prompt = "> ";
constexpr string result = "= "; // used to indicate that what follows is a result
```

如果我们想更改提示符或结果指示符，只需修改这些constexpr即可。

循环现在读作

```
while (cin) {
    cout << prompt;
    Token t = ts.get();
    while (t.kind == print)
        t=ts.get();
    if (t.kind == quit)
        return 0;
    ts.putback(t);
    cout << result << expression() << '\n';
}
```

#### 6.6.2 函数的使用

我们使用的函数应该反映程序的结构，函数名称应该标识代码中逻辑上分离的部分。基本上，到目前为止，我们的程序在这方面做得相当好：expression()、term()和primary()直接反映了我们对表达式语法的理解，而get()处理输入和Token识别。然而，查看main()时，我们注意到

它做了两件逻辑上分离的事情：

- main()提供通用的“脚手架”：启动程序、结束程序和处理“致命”错误。
- main()处理计算循环。

理想情况下，一个函数执行单个逻辑动作（§3.5.1）。让main()同时执行这两个动作会模糊程序的结构。显而易见的解决方案是将计算循环变成一个单独的函数calculate()：

```
void calculate()
{
    // expression evaluation loop

    while (cin) {
        cout << prompt;
        Token t = ts.get();
        while (t.kind == print)    // first discard all "prints"
            t=ts.get();
        if (t.kind == quit) {
            return;
        }
        ts.putback(t);
        cout << result << expression() << '\n';
    }
}
```

```
int main()
try {
    calculate();
    return 0;
}
catch (runtime_error& e) {
    cerr << e.what() << '\n';
    return 1;
}
catch (...) {
    cerr << "exception\n";
    return 2;
}
```

这更直接地反映了结构，因此更容易理解。

#### 6.6.3 代码布局

在代码中寻找丑陋的代码时，我们发现

```
switch (ch) {
    case 'q': case ';': case '(': case ')': case '+': case '-': case '*': case '/':
    return Token(ch);    // let each character represent itself
}
```

在添加了'q'、';'和'%'之后，这还不算太糟，但现在开始变得晦涩难懂了。难以阅读的代码是bug更容易藏匿的地方。为每个case使用一行并添加几条注释有所帮助。因此，Token_stream的get()变成了

```
Token Token_stream::get()
// read characters from cin and compose a Token
{
    if (full) { // check if we already have a Token ready
        full = false;
        return buffer;
    }
    char ch;
    cin >> ch; // note that >> skips whitespace (space, newline, tab, etc.)

    switch (ch) {
    case quit:
    case print:
    case '(':
    case ')':
    case '+':
    case '-':
    case '*':
    case '/':
    case '%':
    case '=':
        return Token(ch); // let each character represent itself
    case '.':
    case '0': case '1': case '2': case '3': case '4':
    case '5': case '6': case '7': case '8': case '9': { // numeric literal
        cin.putback(ch); // put digit back into the input stream
        double val;
        cin >> val; // read a floating-point number
        return Token(number,val);
    }
    default:
        error("Bad token");
    }
}
```

当然，我们也可以为每个数字case单独一行，但这似乎并没有带来任何清晰度。此外，这样做会阻止get()在屏幕上一次性完整显示。我们的理想是每个函数都能在屏幕上显示完整；bug藏匿的一个明显位置是我们看不到的代码，因为它在屏幕之外。代码布局很重要。

还要注意，我们将普通的'q'更改为了符号名称quit。这提高了可读性。在清理代码时，我们可能会意外引入错误。清理后务必重新测试程序。更好的做法是，在每组小改进后进行一些测试，这样如果出了问题，你仍然能记得自己做了什么。记住：尽早且经常地测试。

#### 6.6.4 注释

我们在编写过程中添加了一些注释。好的注释是编写代码的重要组成部分。我们在编程的热情中往往会忘记注释。当你回到代码进行清理时，这是检查程序每个部分以查看注释的绝佳时机。





你最初写的内容是

- [1] 仍然有效（你写注释后可能已经更改了代码）
- [2] 对读者来说足够（通常并非如此）
- [3] 不会过于冗长以至于分散对代码的注意力

为了强调最后一点顾虑：最适合用代码表达的内容，就应该用代码表达。避免编写那些对懂编程语言的人来说已经再清楚不过的内容的注释。例如：

```
x = b+c; // add b and c and assign the result to x
```

你会在本书中发现这样的注释，但仅限于我们试图解释你可能尚不熟悉的语言特性时。

注释用于代码表达不佳的内容。一个例子是意图：代码说明它做什么，而不是它本意要做什么（§4.7.2）。查看计算器代码。有东西缺失了：函数展示了我们如何处理表达式和标记。但没有指示（除了代码）我们所说的表达式和标记是什么意思。语法是放在注释或计算器某些文档中的一个不错的候选内容。

```
Simple calculator

Revision history:

Revised by Bjarne Stroustrup (bjarne@stroustrup.com) November 2023
Revised by Bjarne Stroustrup November 2013
Revised by Bjarne Stroustrup May 2007
Revised by Bjarne Stroustrup August 2006
Revised by Bjarne Stroustrup August 2004
Originally written by Bjarne Stroustrup (bs@cs.tamu.edu) Spring 2004.

This program implements a basic expression calculator.
Input from cin; output to cout.
The grammar for input is:

Statement:
    Expression
    Print
    Quit

Print:
    ';'

Quit:
    'q'

Expression:
    Term
    Expression "+" Term
    Expression "-" Term
```

```
Term:
  Primary
  Term "++" Primary
  Term "/" Primary
  Term "%" Primary
Primary:
  Number
  "(" Expression ")"
  "-" Primary
  "+" Primary
Number:
  floating-point-literal
```

```
/* Input comes from cin through the Token_stream called ts. */
```

这里我们使用了块注释，它以 /* 开始并持续到 */。在实际程序中，修订历史将包含所做的更正和改进的说明。请注意，注释不是代码。事实上，这个语法简化了一点：将 Statement 的规则与实际发生的情况进行比较（例如，看一下下一节中的代码）。注释未能解释 calculate() 中允许我们在一次程序运行中进行多次计算的循环。我们将在 §6.8.1 中回到这个问题。

### 6.7 从错误中恢复

当我们发现错误时，为什么要退出？当时这似乎简单而明显，但为什么呢？我们难道不能只写一条错误消息然后继续吗？毕竟，我们经常会犯一些小的输入错误，这样的错误并不意味着我们决定不进行计算了。所以让我们尝试从错误中恢复。这基本上意味着我们必须捕获异常，并在清理留下的任何混乱之后继续。

到目前为止，所有错误都表示为异常并由 main() 处理。如果我们想从错误中恢复，calculate() 必须捕获异常，并在尝试求值下一个表达式之前尝试清理混乱：

```
void calculate()
{
    while (cin)
    try {
        cout << prompt;
        Token t = ts.get();
        while (t.kind == print)     // first discard all "prints"
            t=ts.get();
        if (t.kind == quit) return;
        ts.putback(t);
        cout << result << expression() << "\n";
    }
```

```
catch (exception& e) {
    cerr << e.what() << "\n";  // write error message
    clean_up_mess();
}
}
```

我们只是将 while 循环的块变成了一个 try 块，用于写入错误消息并清理混乱。完成后，我们照常继续。

“清理混乱”包括什么？基本上，在处理完错误后准备再次计算，意味着确保所有数据都处于良好且可预测的状态。在计算器中，我们在单个函数之外保留的唯一数据是 Token_stream。所以我们需要做的是确保没有与中止的计算相关的标记留在周围以混淆下一次计算。例如，

1+2+3; 4+5;

会导致错误，在第二个 + 触发异常后，2+3; 4+5 会留在 Token_stream 和 cin 的缓冲区中。我们有两种选择：

- [1] 清除 Token_stream 中的所有标记。
- [2] 清除 Token_stream 中当前计算的所有标记。

第一种选择会丢弃所有内容（包括 4+5），而第二种选择只丢弃 2+3;，留下 4+5 以供求值。两种选择都可能是合理的，也都可能让用户感到惊讶。碰巧的是，两者实现起来难度差不多。我们选择了第二种方案，因为它简化了测试。

所以我们需要读取输入，直到找到分号。这似乎很简单。我们有 get() 来为我们读取，因此可以这样编写 clean_up_mess()：

```
void clean_up_mess() {    // naive
    while (true) {        // skip until we find a print
        Token t = ts.get();
        if (t.kind == print) return;
    }
}
```

不幸的是，这并不怎么奏效。为什么呢？考虑这个输入：

1@z; 1+3;

@ 将我们带入 while 循环的 catch 子句。然后，我们调用 clean_up_mess() 来查找下一个分号。然后，clean_up_mess() 调用 get() 并读取 z。这会导致另一个错误（因为 z 不是一个标记），我们发现自己处于 main() 的 catch(..) 处理程序中，程序退出。哎呀！我们没有机会求值 1+3。回到原点！

我们可以尝试更复杂的 try 和 catch，但基本上我们正在陷入更大的混乱。许多 try 块是设计不佳的迹象；我们有更好的技术（§18.4.1，§18.4.2）。错误很难处理，而错误处理过程中的错误比其他错误更糟糕。所以，让我们尝试设计一种从 Token_stream 中刷出字符的方法，这种方法绝不可能抛出异常。将输入放入计算器的唯一方式是 get()，而它——正如我们刚才痛苦地发现的那样——可能会抛出异常。所以我们需要一个新操作。放置它的明显位置是在 Token_stream 中：

```
class Token_stream {
public:
    Token get();        // get a Token
    void putback(Token t);  // put a Token back
    void ignore(char c);    // discard characters up to and including a c
private:
    bool full = false;  // is there a Token in the buffer?
    Token buffer = 0;   // putback() saves its token here
};
```

这个 ignore() 函数需要是 Token_stream 的成员，因为它需要查看 Token_stream 的缓冲区。我们选择将“要查找的东西”作为 ignore() 的参数——毕竟，Token_stream 不需要知道计算器认为哪个字符适合用于错误恢复。我们决定该参数应该是一个字符，因为我们不想冒组合 Token 的风险——我们看到了尝试那样做时发生了什么。所以我们得到

```
void Token_stream::ignore(char c)
// c represents the kind of Token
{
    if (full && c==buffer.kind) {    // first look in buffer
        full = false;
        return;
    }
    full = false;

    // now search input:
    char ch = 0;
    while (cin>>ch)
        if (ch==c) return;
}
```

这段代码首先查看缓冲区。如果那里有一个 c，丢弃该 c 后我们就完成了；否则，我们需要从 cin 读取字符，直到找到 c。

我们现在可以相当简单地编写 clean_up_mess()：

```
void clean_up_mess()
{
    ts.ignore(print);
}
```

处理错误总是棘手的。它需要大量的实验和测试，因为很难想象可能发生的所有错误。试图使程序万无一失始终是一项非常技术性的活动；业余爱好者通常不在意。高质量的错误处理是专业人士的标志之一。

### 6.8 变量

在处理完样式和错误处理后，我们可以回到寻找计算器功能的改进。我们现在有一个运行良好的程序；我们如何改进它？计算器的第一个愿望清单中包含了变量。拥有变量为我们提供了更好的方式来表达更长的计算。同样，对于科学计算，我们希望有内置的命名值，例如 pi 和 e，就像科学计算器上一样。

添加变量和常量是对计算器的重大扩展。它将涉及代码的大部分。这是我们在没有充分理由和足够时间的情况下不应轻率着手的那种扩展。在这里，我们添加变量和常量，因为这给了我们一个机会再次审视代码并尝试一些更多的编程技巧。

#### 6.8.1 变量和定义

显然，变量和内置常量的关键在于计算器程序保留（名称，值）对，以便我们可以根据名称访问值。我们可以这样定义 Variable：

```
class Variable {
public:
    string name;
    double value;
};
```

我们将使用 name 成员来标识 Variable，并使用 value 成员来存储与该名称对应的值。

我们如何存储 Variable，以便可以搜索具有给定名称字符串的 Variable 来查找其值或为其赋予新值？回顾我们迄今遇到的编程工具，我们只找到一个好答案：Variable 的 vector：

```
vector<Variable> var_table;
```

我们可以将任意数量的 Variable 放入 vector var_table 中，并通过逐个查看 vector 元素来搜索给定名称。我们可以编写一个 get_value() 函数，它查找给定名称字符串并返回其对应的值：

```
double get_value(string s)
// return the value of the Variable named s
{
    for (const Variable& v : var_table)
        if (v.name == s) return v.value;
    error("trying to read undefined variable ", s);
}
```

代码其实很简单：遍历 var_table 中的每个 Variable（从第一个元素开始，一直到最后一个），看看它的名称是否与参数字符串 s 匹配。如果是，返回它的值。

同样，我们可以定义一个 set_value() 函数来为 Variable 赋予新值：



void set_value(string s, double d)
// set the Variable named s to d
{
    for (Variable& v : var_table)
        if (v.name == s) {
            v.value = d;
            return;
        }
    error("trying to write undefined variable ", s);
}

你注意到最后两个函数中的 & 了吗？它意味着 v 是 var_table 中一个 Variable 的引用，而不是副本。对于 set_value，这一点至关重要，因为给副本（即表中不存在的东西）赋予新值是无用的。引用对许多重要的编程技术都是必不可少的。它们将在 §7.4 和 §16.2 中详细介绍。

我们现在可以读写 var_table 中表示为 Variable 的“变量”了。如何将一个新 Variable 放入 var_table？我们的计算器用户需要写什么来定义一个新变量，并稍后获取其值？我们可以考虑 C++ 的表示法

```
double var = 7.2;
```

这可行，但此计算器中所有变量都存储 double 值，因此说“double”将是多余的。我们能否省略显式的“声明指示符”？例如：

```
var = 7.2;
```

可能可以，但那样我们就无法区分新变量的声明和拼写错误了：

```
var1 = 7.2;    // define a new variable called var1
var1 = 3.2;    // define a new variable called var2
```

哎呀！显然，我们本意是 var2 = 3.2；但我们没有这么说（注释中除外）。我们可以接受这种情况，但我们将遵循 C++ 等语言的传统，区分带初始化的声明和赋值。我们可以使用 double，但对于计算器，我们希望更简短，因此——借鉴另一项古老传统——我们选择关键字 let

```
let var = 7.2;
```

语法将如下

- 计算：
    - 语句
    - 打印
    - 退出
    - 计算语句

- 语句：
    - 声明
    - 表达式

声明：
"let" 名称 "=" 表达式

Calculation 是语法的新顶层产生式规则（规则）。它表达了 calculate() 中的循环，允许我们在计算器程序的一次运行中执行多个计算。它依赖 Statement 产生式来处理表达式和声明。我们可以这样处理一个语句：

```
double statement()
{
    Token t = ts.get();
    switch (t.kind) {
    case let:
        return declaration();
    default:
        ts.putback(t);
        return expression();
    }
}
```

我们现在可以在 calculate() 中使用 statement() 代替 expression()：

```
void calculate()
{
    while (cin)
    try {
        cout << prompt;
        Token t = ts.get();
        while (t.kind == print)    // first discard all "prints"
            t=ts.get();
        if (t.kind == quit)    // quit
            return;
        ts.putback(t);
        cout << result << statement() << '\n';
    }
    catch (exception& e) {
        cerr << e.what() << '\n';    // write error message
        clean_up_mess();
    }
}
```

我们现在必须定义 declaration()。它应该做什么？它应该确保 let 后面跟着的是一个名称，接着是 =，再接着是一个表达式。这就是我们的语法所说的。对于这个名称，我们应该怎么做？我们应该将一个带有该名称字符串和表达式值的 Variable 添加到我们名为 var_table 的 vector<Variable> 中。完成后，我们可以使用 get_value() 检索值，并使用 set_value() 更改它。然而，在编写此代码之前，我们必须决定如果定义了两次同一个变量会发生什么。例如：

```
let v1 = 7;
let v1 = 8;
```

我们选择将这种重新定义视为错误。通常，这只是一个拼写错误。与其写下我们写的内容，我们可能本意是

```
let v1 = 7;
let v2 = 8;
```

在逻辑上，定义一个名为 var、值为 val 的 Variable 有两个部分：

- [1] 检查 var_table 中是否已存在名为 var 的 Variable。
- [2] 将 (var,val) 添加到 var_table。

我们不需要未初始化的变量。我们定义了函数 is_declared() 和 define_name() 来表示这两个在逻辑上分离的操作：

```
bool is_declared(string var)
{
    // is var already in var_table?
    for (const Variable& v : var_table)
        if (v.name == var)
            return true;
    return false;
}
```

```
double define_name(string var, double val)
{
    // add (var,val) to var_table
    if (is_declared(var))
        error("declared twice");
    var_table.push_back(Variable(var,val));
    return val;
}
```

向 vector<Variable> 添加一个新 Variable 很容易：这就是 vector 的 push_back() 成员函数所做的：

```
var_table.push_back(Variable(var,val));
```

Variable(var,val) 会创建适当的 Variable 并调用 push_back()，然后将该 Variable 添加到 var_table 的末尾。基于此，并假设我们可以处理 let 和 name 标记，declaration() 很容易编写：

```
double declaration()
{
    // assume we have seen "let"
    // handle: name = expression
    // declare a variable called "name" with the initial value "expression"
    Token t = ts.get();
    if (t.kind != name)
        error("name expected in declaration");
    Token t2 = ts.get();
    if (t2.kind != "=")
        error("= missing in declaration of ", t.name);
    double d = expression;
    define_name(name,d);
    return d;
}
```

请注意，我们返回了新变量中存储的值。当初始化表达式并不平凡时，这很有用。例如：

```
let v = d/(2-t1);
```

此声明将定义 v 并打印其值。此外，打印已声明变量的值简化了 calculate() 中的代码，因为每个 statement() 都返回一个值。一般规则倾向于保持代码简单，而特殊情况倾向于导致复杂性。

这种跟踪 Variable 的机制通常称为符号表，可以使用标准库 map 来大幅简化；参见 PP2.§21.6.1。

#### 6.8.2 引入名称

这一切都很好，但不幸的是，它并不完全可行。到现在，这不应该令人惊讶。我们的初版从不——好吧，几乎从不——可行。在这里，我们甚至还没完成程序——它还不能编译。我们没有 '=' 标记，但这很容易通过在 Token_stream::get() 中添加一个 case 来处理（§6.6.3）。但是，我们如何将 let 和 name 表示为标记？显然，我们需要修改 get() 来识别这些标记。怎么做？这里有一种方法：

```
const char name = 'a'; // name token
const char let = 'L'; // declaration token
const string declkey = "let"; // declaration keyword

Token Token_stream::get()
{
  if (full) {
    full = false;
    return buffer;
  }

  char ch;
  cin >> ch;
  switch (ch) {
    // ... as before ...
  default:
    if (isalpha(ch)) {
      cin.putback(ch);
      string s;
      cin >> s;
      if (s == declkey)
        return Token(let); // declaration keyword
      return Token(name,s);
    }
    error("Bad token");
  }
}
```

首先要注意对 isalpha(ch) 的调用。这个调用回答了问题“ch 是字母吗？”；isalpha() 是标准库的一部分。有关更多字符分类函数，参见 §9.10.4。识别名称的逻辑与识别数字的逻辑相同：找到第一个合适类型的字符（这里是字母），然后使用 putback() 将其放回，并使用 >> 读取整个名称。

不幸的是，这无法编译；我们没有能够存储字符串的 Token，因此编译器拒绝 Token(name)。为处理此问题，我们必须修改 Token 的定义，使其能够存储字符串或 double，并处理三种形式的初始化，例如

- 仅一个种类；例如，Token(' ')
- 一个种类和一个数字；例如，Token(number,4.321)
- 一个种类和一个名称；例如，Token(name,"pi")

我们通过引入三个初始化函数来处理此问题，这些函数被称为构造函数，因为它们构造对象：

```
class Token {
public:
    char kind;
    double value;
    string name;
    Token():kind(0) {}             // default constructor
    Token(char ch, double val) :kind(ch), value(val) {} // initialize kind with ch
    Token(char ch, double val) :kind(ch), value(val) {} // initialize kind and value
    Token(char ch, string n) :kind(ch), name(n) {} // initialize kind and name
};
```

构造函数为初始化增加了重要的控制程度和灵活性。我们将在 §8.4.2 和 §8.7 中详细探讨构造函数。

我们选择“L”作为 let 标记的表示，并将字符串 let 作为我们的关键字。显然，通过更改我们将 s 与之比较的字符串 declkey，将该关键字更改为 double、var、# 或其他任何内容都是微不足道的。

现在我们再次尝试该程序。如果你输入以下内容，你会看到一切正常：

```
let x = 3.4;
let y = 2;
x + y - 2;
```

然而，这行不通：

```
let x = 3.4;
let y = 2;
x+y-2;
```

这两个示例有什么区别？看看发生了什么。

问题在于，我们对 Name 的定义过于随意。我们甚至“忘记”在语法中定义 Name 产生式（§6.8.1）。哪些字符可以作为名称的一部分？字母？当然。数字？当然，只要它们不是起始字符。下划线？呃？+ 字符？嗯？呃？再看一遍代码。在首字母之后，我们使用 >> 读入一个字符串。它会接受每个字符，直到遇到空白字符。例如，x+y-2; 是一个单一的名称——甚至尾随的分号也被读作名称的一部分。这不是本意，也是不可接受的。





我们应该怎么做？首先，我们必须精确指定一个名称应该是什么，然后必须修改 get() 以实现这一点。以下是名称的一个可行规范：以字母开头的字母和数字序列。根据这个定义，

```
a
ab
a1
Z12
asdsddfsdfdasdas434RTHTD12345dfsda8fsd888fadsf
```

是名称，而

```
1a
as_s
#
as*
a car
```

不是。除了省略下划线外，这是 C++ 的规则。我们可以在 get() 的 default 分支中实现这一点：

```
default:
    if (isalpha(ch)) {
        string s;
        s += ch;
        while (cin.get(ch) && (isalpha(ch) || isdigit(ch)))
            s+=ch;
        cin.putback(ch);
        if (s == "declkey")
            return Token(declkey);    // declaration keyword
        return Token(name,s);
    }
    error("Bad token");
```

与直接读入字符串 s 不同，我们读取字符，只要它们是字母或数字，就将它们放入 s 中。s+=ch 语句将字符 ch 追加到字符串 s 的末尾。下面这个奇怪的语句

```
while (cin.get(ch) && (isalpha(ch) || isdigit(ch)))
    s+=ch;
```

将字符读入 ch（使用 cin 的成员函数 get()），并检查它是否是字母或数字。如果是，则将 ch 添加到 s 中并再次读取。get() 成员函数的工作方式与 >> 类似，只是它默认不会跳过空白字符。

#### 6.8.3 预定义名称

有了名称后，我们可以轻松预定义一些常用名称。例如，如果我们想象计算器将用于科学计算，我们会希望有 pi 和 e。应该在代码的哪里定义它们？在 main() 中 calculate() 调用之前，或者在 calculate() 中循环之前。我们将把它们放在 main() 中，因为这些定义实际上不属于任何计算的一部分：

```
int main()
try {
    // predefined names:
    define_name("pi",3.1415926535);
    define_name("e",2.7182818284);
    calculate();
    return 0;
}
catch (exception& e) {
    cerr << e.what() << '\n';
    return 1;
}
catch (...) {
    cerr << "exception \n";
    return 2;
}
```

#### 6.8.4 我们完成了吗？

还没有。我们做了这么多更改，需要重新测试一切，清理代码，并审查注释。此外，我们可以定义更多有用的操作。例如，我们“忘记”提供赋值运算符（参见练习 2），如果有了赋值，我们可能希望区分变量和常量（练习 3）。

最初，我们退缩了，不想在计算器中拥有命名变量。回头看看实现它们的代码，我们可能会有两种可能的反应：

- [1] 实现变量并不那么糟糕；只用了大约三六行代码。

- [2] 实现变量是一项重大扩展。它几乎触及了每个函数，并为计算器增加了一个全新的概念。它使计算器的大小增加了 45%，而且我们甚至还没有实现赋值！

在第一个相当复杂的程序的语境下，第二种反应是正确的。更一般地说，这是对任何在程序大小和复杂性上都增加约 50% 的建议的正确反应。当必须这样做时，这更像是基于之前的程序编写一个新程序，而不应该以其他方式对待。特别是，如果你能像我们对计算器所做的那样分阶段构建程序，并在每个阶段进行测试，那么这样做远比试图一次性完成整个程序要好得多。

## 练习

- [1] 从文件 calculator08buggy.cpp 开始，使计算器能够编译。

- [2] 浏览整个程序并添加适当的注释。

- [3] 在添加注释时，你发现了错误（这些错误是特意插入的，供你找到）。修复它们；它们不在书的文本中。

- [4] 测试：准备一组输入并用它们测试计算器。你的列表相当完整吗？你应该查找什么？包括负值、0、非常小的值、非常大的值以及“愚蠢”的输入。

- [5] 进行测试并修复在添加注释时遗漏的任何错误。

- [6] 添加一个表示 1000 的预定义名称 k。

- [7] 为用户提供一个平方根函数 sqrt()，例如 sqrt(2+6.7)。自然，sqrt(x) 的值是 x 的平方根；例如，sqrt(9) 是 3。使用标准库的 sqrt() 函数来实现计算器的 sqrt()。记得更新注释，包括语法。

- [8] 捕获对负数求平方根的尝试并打印适当的错误消息。

- [9] 允许用户使用 pow(x,i) 表示“将 x 与自身相乘 i 次”；例如，pow(2.5,3) 是 2.5*2.5*2.5。要求 i 为整数，使用我们用于 % 的技术（§6.5）。

- [10] 将“声明关键字”从 let 改为 #。

- [11] 将“退出关键字”从 quit 改为 exit。这将涉及为 quit 定义一个字符串，就像我们在 §6.8.2 中为 let 所做的那样。

## 复习

- [1] 在第一个版本可用后继续修改程序的目的是什么？列出原因。

- [2] 为什么在计算器中输入 1+2; q 并在收到错误后不会退出？

- [3] 我们为什么选择创建一个名为 number 的常量字符？

- [4] 我们将 main() 分成了两个独立的函数。新函数做什么，我们为什么要拆分 main()？

- [5] 我们为什么将代码拆分为多个函数？说明原则。

- [6] 注释的目的是什么？

- [7] 符号常量有什么用？

- [8] 我们为什么关心代码布局？

- [9] 我们如何处理浮点数的 %（余数）？

- [10] is_declared() 做什么，它是如何工作的？

- [11] let 的输入表示超过一个字符。在修改后的代码中，它是如何作为单个标记被接受的？

- [12] 计算器程序中名称可以和不可以是什么的规则是什么？

- [13] 为什么增量构建程序是个好主意？

- [14] 你什么时候开始测试？

- [15] 你什么时候重新测试？

- [16] 你如何决定什么应该是一个独立的函数？

- [17] 你如何为变量和函数命名？列出可能的原因。

- [18] 注释中应该包含什么，不应该包含什么？

- [19] 我们什么时候认为程序完成了？

## 术语

| 代码布局 | 维护 | 脚手架 | 注释 |
|---|---|---|---|
| 恢复 | 符号常量 | 错误处理 | 修订历史 |
| 测试 | 功能蔓延 | 魔术常量 | |

## 练习

- [1] 允许计算器变量名中包含下划线。

- [2] 提供一个赋值运算符 =，以便你在使用 let 引入变量后可以更改其值。讨论为什么这可能有用，以及它如何可能成为问题的根源。

- [3] 提供命名常量，其值确实无法更改。提示：你需要向 Variable 添加一个成员来区分常量和变量，并在 set_value() 中检查它。如果你想让用户定义常量（而不仅仅是将 pi 和 e 定义为常量），你需要添加一种表示法来让用户表达这一点，例如 const pi = 3.14;。

- [4] get_value()、set_value()、is_declared() 和 define_name() 函数都作用于变量 var_table。定义一个名为 Symbol_table 的类，包含类型为 vector<Variable> 的成员 var_table 以及成员函数 get()、set()、is_declared() 和 declare()。重写计算器以使用 Symbol_table 类型的变量。

- [5] 修改 Token_stream::get()，使其在遇到换行符时返回 Token(print)。这意味着要查找空白字符，并特殊处理换行符 ('\n')。你可能会发现标准库函数 isspace(ch)（如果 ch 是空白字符则返回 true）很有用。

- [6] 每个程序都应该做的一部分是为用户提供一些帮助方式。如果用户按下 H 键（不区分大小写），让计算器打印出有关如何使用计算器的一些说明。

- [7] 将 q 和 h 命令分别更改为 quit 和 help。

- [8] §6.6.4 中的语法是不完整的（我们确实警告过不要过度依赖注释）；它没有定义语句序列，例如 4+4; 5-6;，也没有包含 §6.8 中概述的语法更改。修复该语法。此外，添加你认为作为计算器程序第一条注释及其总体注释所需的任何内容。

- [9] 为计算器提出三项改进（本章未提及）。实现其中一项。

- [10] 修改计算器，使其仅对 int 进行操作；对溢出和下溢给出错误。提示：使用 narrow（§6.5）。

- [11] 重新审视你为 §3 或第 4 章的练习编写的两个程序。根据本章概述的规则清理该代码。看看在此过程中是否发现任何错误。

- [12] 修改计算器，使其接受来自任何 istream 的输入。





## 后记

碰巧，我们现在已经看到了编译器工作原理的一个简单示例。计算器将输入分解为标记，并根据语法进行理解。这正是编译器所做的。在分析输入后，编译器会生成一个表示（目标代码），我们稍后可以执行它。计算器会立即执行它分析过的表达式；这样做的程序称为解释器，而非编译器。

本页故意留空

## 技术细节：函数等

> 无论多么天才，都无法克服对细节的执着。
> - 传统

在本章和下一章中，我们将关注点从编程转移到我们编程的主要工具上：C++ 编程语言。我们介绍语言技术细节，以便对 C++ 的基本设施有稍广泛的了解，并对这些设施提供更系统的视角。这些章节还对迄今介绍的许多编程表示法进行了回顾，并提供了一个探索我们工具的机会，而无需添加新的编程技术或概念。

- §7.1 技术细节
- §7.2 声明和定义
- 声明的种类；变量和常量声明；默认初始化
- §7.3 作用域
- §7.4 函数调用和返回
- 声明参数和返回类型；返回值；按值传递；按常量引用传递；按引用传递；按值传递与按引用传递；参数检查和转换；函数调用实现：编译时计算；后置返回类型
- §7.5 求值顺序
- 表达式求值；全局初始化
- §7.6 命名空间
- using-声明和 using-指令
- §7.7 模块和头文件
- 模块；头文件

### 7.1 技术细节

如果有选择，我们宁愿谈论编程，也不愿谈论编程语言特性；也就是说，我们认为将想法表达为代码远比我们用来表达这些想法的编程语言的技术细节有趣得多。借用自然语言的类比：我们宁愿讨论好小说中的想法以及表达这些想法的方式，也不愿研究英语的语法和词汇。重要的是想法以及如何在代码中表达这些想法，而不是单个语言特性。

然而，我们并非总是有选择。当你开始编程时，你的编程语言是一门外语，你需要查阅“语法和词汇”。这就是我们在本章和下一章中要做的，但请不要忘记：

- 我们的主要研究对象是编程。
- 我们的产出是程序/系统。
- 编程语言（只是）一种工具。

牢记这一点似乎出奇地困难。许多程序员会过分关注语言语法和语义中看似微不足道的细节。特别是，太多人错误地认为他们第一门编程语言的做法是“唯一正确的方式”。请不要掉进那个陷阱。C++ 在很多方面是一门非常好的语言，但它并不完美；其他任何编程语言也都不完美。

大多数设计和编程概念都是通用的，许多此类概念都得到流行编程语言的广泛支持。这意味着，我们在优秀的编程课程中学到的基本思想和技术可以从一种语言迁移到另一种语言。它们可以应用于所有语言，只是难易程度各不相同。然而，语言技术细节是特定于给定语言的。幸运的是，编程语言并非在真空中发展，因此你在这里学到的许多内容在其他语言中都有相当明显的对应物。特别是，C++ 属于一个还包括 C (PP2.Ch27)、Java 和 C# 的语言群体，因此与这些语言共享许多技术细节。

请注意，在讨论语言技术问题时，我们故意使用不具描述性的名称，例如 f、g、X 和 y。我们这样做是为了强调此类示例的技术性，使这些示例非常简短，并尽量避免将语言技术细节与真正的程序逻辑混淆而让你困惑。当你看到不具描述性的名称（这类名称在实际代码中绝不应使用）时，请关注代码的语言技术方面。技术示例通常包含仅用于说明语言规则的代码。如果你编译并运行它们，你会收到许多“变量未使用”警告，而这样的技术程序片段很少能做出任何有意义的事情。

请注意，我们在这里写的内容并非对 C++ 语法和语义的完整描述——即使对于我们描述的设施也是如此。2023 年 ISO C++ 标准大约有 1600 页密集的技术语言，面向有经验的程序员（大约 3/4 的内容定义了标准库）。我们并不试图在完整性和全面性上与标准竞争；我们竞争的是可理解性和阅读时间的价值。

### 7.2 声明和定义

声明是一条将名称引入作用域的语句（§7.3）

- 为所命名的内容指定类型（例如，变量或函数）
- 可选地，指定初始化器（例如，初始化值或函数体）

例如：

```
int a = 7;          // an int variable
const double cd = 8.7; // a double-precision floating-point constant
double sqrt(double);   // a function taking a double argument and returning a double result
vector<Token> v;       // a vector-of-Tokens variable
```

在 C++ 程序中使用名称之前，必须先声明它。考虑：

```
int main()
{
    std::cout << f() << "\n";
}
```

编译器会对此报告至少四个“未声明的标识符”错误：std、cout、f 和 i 在这段程序片段中均未声明。我们可以通过导入标准库模块 std 来声明 cout，该模块包含其声明：

```
import std;    // we find the declaration of cout in here

int main()
{
    std::cout << f() << "\n";
}
```

现在，我们只收到两个“未定义”错误。在编写实际程序时，你会发现大多数声明都位于模块或头文件中（§7.7）。这就是我们定义“其他地方”定义的有用设施接口的地方。基本上，声明定义了如何使用某物；它定义了函数、变量或类的接口。请注意使用声明的一个显而易见但不可见的优势：我们不必查看 cout 及其 << 运算符是如何定义的细节；我们只需导入它们的声明。我们甚至不必查看它们的声明：从教科书、手册、代码示例或其他来源，我们都知道 cout 应该如何使用。编译器读取头文件中它需要“理解”我们代码的声明。

然而，我们仍然需要声明 f 和 i。我们可以这样做：

```
import std;    // we find the declaration of cout in here

int f(int);    // declaration of f

int main()
{
    int i = 7;    // declaration of i
    cout << f(i) << "\n";
}
```

这将能够编译，因为每个名称都已声明，但无法链接（§1.4），因为我们没有定义 f；也就是说，我们没有在任何地方指定 f 实际上做什么。

尝试一下
编译上面的三个示例，看看编译器如何报错。然后添加 f 的定义，即可得到一个可运行的版本。

一个同时完全指定所声明实体的声明称为定义。例如：

```
int a = 7;
vector<double> v;
double sqrt(double d) { /* ... */ }
```

每个定义（按定义）也是声明，但只有部分声明也是定义。以下是一些不是定义的声明示例；如果所引用的实体被使用，每个声明都必须在代码的其他地方有对应的定义：

```
double sqrt(double); // no function body here
extern int a; // "extern plus no initializer" means "not definition"
```

当我们对比定义和声明时，我们遵循惯例，使用“声明”来指代“不是定义的声明”，尽管这种术语略显不严谨。

定义精确地指定了名称所指代的内容。特别是，变量的定义会为该变量分配内存。因此，你不能定义同一个东西两次。例如：

```
double sqrt(double d) { /* ... */ } // definition
double sqrt(double d) { /* ... */ } // error: double definition
```

```
int a; // definition
int a; // error: double definition
```

相比之下，一个不是定义的声明只是告诉你如何使用一个名称；它只是一个接口，不分配内存或指定函数体。因此，只要你保持一致，你可以随意多次声明某物：

```
int x = 7; // definition
extern int x; // declaration
extern int x; // another declaration
```

```
double sqrt(double); // declaration
double sqrt(double d) { /* ... */ } // definition
double sqrt(double); // another declaration of sqrt
double sqrt(double); // yet another declaration
```

```
int sqrt(double); // error: inconsistent declarations of sqrt
```

为什么最后那个声明是错误？因为不能有两个名为 sqrt、接受 double 类型参数但返回不同类型（int 和 double）的函数。

在 x 的第二个声明中使用的 extern 关键字只是声明这个 x 的声明不是定义。它很少有用。我们建议你不要使用它，但你会在其他人的代码中看到它，尤其是那些使用过多全局变量的代码（参见 §7.3 和 §7.5.2）。




我们可以在图形上表示定义与非定义的声明之间的区别：

![](img/6af7720f6819df1efc73b9c641320024_195_0.png)

为什么 C++ 既提供声明也提供定义？声明/定义的区别反映了使用某事物所需的内容（接口）与使该事物按预期工作所需的内容（实现）之间的根本区别。对于变量，声明提供类型，但只有定义提供对象（内存）。对于函数，声明同样提供类型（参数类型加返回类型），但只有定义提供函数体（可执行语句）。请注意，函数体作为程序的一部分存储在内存中，因此可以说函数和变量的定义会占用内存，而声明不会。

声明/定义的区别允许我们将程序分成许多可以单独编译的部分。声明允许程序的每个部分在不关心其他部分定义的情况下，对程序的其余部分保持一个视图。由于所有声明（包括那一个定义）必须保持一致，整个程序中名称的使用也会保持一致。我们将在 §7.7 中进一步讨论这一点。这里，我们只是提醒你第 5 章中的表达式解析器：expression() 调用 term()，term() 调用 primary()，primary() 调用 expression()。由于 C++ 程序中的每个名称都必须在使用前声明，因此我们无法仅仅定义那三个函数：

```
double expression();    // just a declaration, not a definition

double primary()
{
    // ...
    expression();
    // ...
}

double term()
{
    // ...
    primary();
    // ...
}

double expression()
{
    // ...
    term();
    // ...
}
```

我们可以以任何顺序排列这四个函数；总会有一个对定义在其下方的函数的调用。某处，我们需要一个“前置”声明。因此，我们在 primary() 的定义之前声明了 expression()，一切就绪。这种循环调用链非常常见。

为什么名称必须在使用前声明？我们不能只要求语言实现读取程序（就像我们一样）并找到定义，以查看函数应如何被调用吗？我们可以，但这会导致“有趣”的技术问题，尤其是在大型程序中，因此我们决定不这么做。C++ 定义要求在使用前声明（类成员除外；参见 §8.4.4）。此外，这也是普通（非程序）写作的惯例：当你阅读教科书时，你期望作者在使用术语之前定义它；否则，你必须不断猜测或查阅索引。只需了解我们所使用的内容的声明，就能让我们（和编译器）免于浏览大量的程序文本。

#### 7.2.1 声明的种类

程序员可以在 C++ 中定义许多种实体。最有趣的有

- 变量和常量 (§7.2.2)
- 函数 (§7.4)
- 命名空间 (§7.6)
- 模块 (§7.7)
- 类型（类和枚举；第 8 章）
- 模板（第 18 章）
- 概念 (§18.1.3)

#### 7.2.2 变量和常量声明

变量或常量的声明指定一个名称、一个类型，以及可选的初始化器：

```
int a;        // no initializer
double d = 7; // initializer using the = syntax
vector<int> vi(10); // initializer using the ( ) syntax
vector<int> vi2 {1, 2, 3, 4}; // initializer using the { } syntax
```

常量的声明语法与变量相同。它们的区别在于 const 或 constexpr 作为其类型的一部分，并且需要一个初始化器（§3.3.1）：

```
const int x = 7; // initializer using the = syntax
const int x2 {9}; // initializer using the { } syntax
const int y;     // error: no initializer
```

要求 const 必须有初始化器的原因显而易见：如果一个 const 没有值，它怎么可能是常量呢？几乎总是给变量初始化也是个好主意；未初始化的变量是晦涩 bug 的温床。例如：

```
void f(int z)
{
    int x;            // uninitialized
    ...
    x = 7;            // give x a value
    ...
}
```

这看起来足够无害，但如果第一个 ... 包含对 x 的使用呢？例如：

```
void f(int z)
{
    int x;            // uninitialized
    // ... no assignment to x here ...
    if (z > x) {
        ...
    }
    x = 7;            // give x a value
    ...
}
```

由于 x 未初始化，执行 z > x 的结果将是未定义的。比较 z > x 在不同机器上可能给出不同结果，在同一机器上的不同程序运行中也可能给出不同结果。在实践中，z > x 可能导致程序因硬件错误而终止，但大多数情况下不会发生这种情况。相反，我们会得到不可预测的结果。

当然，我们不会故意这样做，但如果我们不始终初始化变量，这最终会因错误而发生。请记住，大多数“愚蠢的错误”（例如在变量被赋值之前使用未初始化的变量）发生在你忙碌或疲劳时。编译器会尝试发出警告，但在复杂代码中——此类错误最可能发生的地方——编译器不足以捕获所有此类错误。有些人没有初始化变量的习惯。有些人因为学习过不允许或鼓励一致初始化的语言而不这么做。另一些人习惯于每个变量都初始化为默认值的语言（这在所有情况下可能合适也可能不合适）。因此，你会在别人的代码中看到未初始化变量的示例。请不要通过忘记初始化你自己定义的变量来增加问题。

我们偏好对仅复制值的初始化使用 = 语法，对进行更复杂构造的初始化使用 { } 初始化器语法。

#### 7.2.3 默认初始化

你可能已经注意到，我们通常不为字符串和向量提供初始化器。例如：

```
vector<string> v;
string s;
while (cin >> s)
    v.push_back(s);
```

这并不是变量必须在使用前初始化这一规则的例外。这里发生的情况是，string 和 vector 被定义为，当我们不显式提供初始化器时，这些类型的变量会用默认值进行初始化。因此，在到达循环之前，v 是空的（没有元素），s 是空字符串（""）。保证默认初始化的机制称为默认构造函数（§8.4.2）。

不幸的是，语言不允许我们对内置类型做出此类保证。然而，未初始化的变量是重要的 bug 来源，核心指南禁止它们 [CG: ES.20]。你已被警告！

### 7.3 作用域

作用域是程序文本的一个区域。名称在一个作用域中声明，并从其声明点起直到其声明所在作用域的结束处都有效（处于“作用域内”）。例如：

```
void f()
{
    g();        // error: g() isn't (yet) in scope
}
```

```
void g()
{
    f();        // OK: f() is in scope
}
```

```
void h()
{
    int x = y;  // error: y isn't (yet) in scope
    int y = x;  // OK: x is in scope
    g();        // OK: g() is in scope
}
```

作用域中的名称可以从其内嵌作用域中看到。例如，对 f() 的调用位于 g() 的作用域内，而 g() 是“嵌套”在全局作用域中的。全局作用域是不嵌套在任何其他作用域中的作用域。名称必须在使用前声明这一规则仍然适用，因此 f() 不能调用 g()。

- 全局作用域：任何其他作用域之外的文本区域
- 模块作用域：模块内的文本区域（§7.7.1）
- 命名空间作用域：嵌套在全局作用域或另一个命名空间中的命名作用域（§7.6）
- 类作用域：类内的文本区域（§8.2）
- 局部作用域：块的 { ... } 花括号之间或在函数参数列表中
- 语句作用域：例如，在 for 语句中

作用域的主要目的是使名称保持局部，以免它们干扰在其他地方声明的名称。例如：



```cpp
int max(int a, int b)     // max is global; a and b are local
{
    int m;                // m is local
    if (a>=b)
        m = a;
    else
        m = b;
    return m;
}
```

```cpp
int abs(int a)     // abs is global; a is local
{
    return (a>=0) ? a : -a;
}
```

图形如下：

![](img/6af7720f6819df1efc73b9c641320024_199_0.png)

`max()` 中的 `a` 与 `abs()` 中的 `a` 不同。它们不会“冲突”，因为它们位于不同的作用域中。同一作用域中的两个不兼容声明通常被称为冲突。

`abs()` 中使用的 `?` 构造称为 *算术 if* 或 *条件表达式*。`(a>=0)?a:-a` 的值在 `a>=0` 时为 `a`，否则为 `-a`。在许多情况下，条件表达式可以避免我们编写像 `max()` 中那样使用 `if` 的冗长代码。它还能让我们免于因“我们马上就要给它赋值”而使用未初始化变量的诱惑。你可以在标准库中找到 `max()` 和 `abs()`，因此无需自己编写它们。

因此，除了全局作用域这一显著例外之外，作用域会使名称保持局部。在大多数情况下，局部性是有益的，因此应尽可能使名称保持局部。当我在函数、类、命名空间等内部声明我的变量、函数等时，它们不会干扰你的代码。请记住：实际程序中有成千上万个命名实体。为了使此类程序易于管理，大多数名称必须是局部的。

下面是一个更大的技术示例，说明名称如何在语句和块（包括函数体）结束时超出作用域：

```cpp
// no i, j, or v here
class My_vector {
    vector<int> v;     // v is in class scope
public:
    int largest()
    {
        int r = 0;                      // r is local
        for (int i = 0; i<x.size(); ++i)  // i is in the for's statement scope
            r = max(r,abs(v[i]));
        // ... no r here ...
        return r;
    }
};                                  // ... no r here ...
// no v here
```

```cpp
int x = 0;                      // a global variable -- avoid those where you can
int y = 0;
```

```cpp
int f()
{
    int x = 0;                      // a local variable, hides the global x
    x = 7;                          // the local x
    {
        int x = y;                  // local x initialized by global y, hides the previous local x
        ++x;                        // the x from the previous line
    }
    ++x;                            // the x from the first line of f()
    return x;
}
```

只要可能，就避免这种复杂的嵌套和隐藏。请记住：“保持简单！”

名称的作用域越大，其名称就应该越长、越具描述性：x、y 和 i 作为全局名称非常糟糕。你不希望程序中有全局变量的主要原因是，很难知道哪些函数修改了它们。在大型程序中，基本不可能知道哪些函数修改了全局变量。想象一下，你正在调试一个程序，发现一个全局变量具有意外的值。是谁给它赋的这个值？为什么？哪些函数向该值写入？你怎么会知道？向该变量写入错误值的函数可能位于你从未见过的源文件中！一个好的程序只有极少数（比如说一两个），如果有的话，全局变量。例如，第 5 章和第 6 章中的计算器有两个全局变量：标记流 ts 和符号表 names。

请注意，大多数定义作用域的 C++ 构造都可以嵌套：

- 类中的函数：成员函数（参见 §8.4.2）

```cpp
class C {
public:
    void f();
    void g() { /* ... */ }   // a member function can be defined within its class
    // ...
};
```

- 类中的类：成员类（也称为嵌套类）

```cpp
class C {
public:
    class M {
    };
    // ...
};
```

这通常仅在复杂的类中有用；请记住，理想状态是保持类小而简单。

- 函数中的类：局部类

```cpp
void f()
{
    class L {
    };
    // ...
}
```

- 函数中的函数：局部函数（也称为嵌套函数）

```cpp
void f()
{
    void g() { /* ... */ } // error: nested function
    // ...
}
```

在 C++ 中，函数嵌套是不合法的。相反，请使用 lambda（§13.3.3，§21.2.3）。

- 函数和其他块中的块：嵌套块

```cpp
void f(int x, int y)
{
    if (x>y) {
    // ...
    }
    else {
    {
    // ...
    }
    // ...
    }
}
```

嵌套块是不可避免的，但要警惕复杂的嵌套：它很容易隐藏错误。同样，如果你觉得需要局部类，那么你的函数可能太长了。

我们使用缩进来指示嵌套。如果没有一致的缩进，嵌套构造将变得难以阅读。请看：

```cpp
// dangerously ugly code
struct X {
    void f(int x) {
        struct Y {
            int f() { return 1; } int m; };
        int m;
        m=x; Y m2;
        return f(m2.f());
    }
    int m; void g(int m) {
        if (0<m) {f(m2);} else {
            g(m+2,3); }
        X() { int m3() {
        }
    }
}
void main() {
    X a; f(2);
}
```

难以阅读的代码通常会隐藏错误。当你使用 IDE 时，它会尝试自动使你的代码缩进正确（根据某种“正确”的定义），并且存在“代码美化工具”可以为你重新格式化源代码文件（通常会提供多种格式供你选择）。但是，代码可读性的最终责任在于你。

> 试试看
> 输入上面的示例并正确缩进。你现在能发现哪些可疑的构造和错误？

### 7.4 函数调用与返回

函数是我们表示动作和计算的方式。每当我们想要做一些值得命名的事情时，我们就会编写一个函数。C++ 语言为我们提供运算符（例如 + 和 *），我们可以用它们在表达式中从操作数生成新值；还提供语句（例如 for 和 if），我们可以用它们来控制执行顺序。为了组织由这些基本构件组成的代码，我们有函数。
为了完成工作，函数通常需要参数，许多函数会返回结果。本节重点介绍如何指定和传递参数。

#### 7.4.1 声明参数和返回类型

在 C++ 中，我们使用函数来命名和表示计算与动作。函数声明由返回类型、函数名以及括号中的参数列表组成。例如：

```cpp
double fct(int a, double d);        // declaration of fct (no body)
double fct(int a, double d)         // definition of fct
{
    return a+d;
}
```

定义包含函数体（调用时要执行的语句），而不是定义的声明只有分号。参数通常称为 *形参*。如果你不希望函数接受参数，只需省略形参即可。例如：

```cpp
int current_power();        // current_power doesn't take an argument
```

如果你不希望函数返回值，请将其返回类型设为 void。例如：

```cpp
void increase_power(int level);     // increase_power(void) doesn't return a value
```

在这里，void 表示“不返回值”或“返回空”。

在声明和定义中，你可以根据需要为参数命名，也可以不命名。例如：

```cpp
int my_find(vector<string>& vs, string s, int hint);        // naming arguments: search starting from hint
int my_find(vector<string>&, string, int);                  // not naming arguments
```

在声明中，形参名在逻辑上并非必需，但对于编写良好的注释非常有用。从编译器的角度来看，my_find() 的第二个声明与第一个同样好：它包含调用 my_find() 所需的所有信息。

通常，我们会在定义中为所有参数命名。例如：

```cpp
int my_find(vector<string>& vs, string s, int hint)
// look for s in vs starting at hint
{
    if (hint<0 || vs.size()<=hint)
        hint = 0;
    for (int i = hint; i<vs.size(); ++i)        // search starting from hint
        if (vs[i]==s)
            return i;
    for (int i = 0; i<hint; ++i)                // if we didn't find s, so search before hint
        if (vs[i]==s)
            return i;
    return -1;
}
```

提示使代码变得相当复杂，但提供提示是基于这样的假设：用户大致知道字符串会在向量中的哪个位置被找到，从而能够很好地使用它。然而，假设我们使用了 my_find() 一段时间，然后发现调用者很少能很好地使用 hint，以至于它实际上损害了性能。现在我们不再需要 hint 了，但外部有大量代码会带着 hint 调用 my_find()。我们不想重写那段代码（或者因为那是别人的代码而无法重写），因此不想更改 my_find() 的声明。相反，我们只是不使用最后一个参数。既然不使用它，就可以将其留作无名：


int my_find(vector<string> vs, string s, int) // 3rd argument unused
{
    for (int i = 0; i<vs.size(); ++i)
        if (vs[i]==s) return i;
    return -1;
}

#### 7.4.2 返回一个值

我们使用 return 语句从函数中返回一个值：

```
T f() // f() returns a T
{
    V v;
    ...
    return v;
}
```

这里，返回的值正是我们将用类型 V 的值初始化类型 T 的变量时所能得到的值：

```
V v;
...
T t(v); // initialize t with v
```

也就是说，值返回是一种初始化形式。不幸的是，它是可能收窄的初始化形式（§2.9），但编译器通常会发出警告，而核心准则会捕捉收窄问题。

声明返回值的函数必须返回一个值。特别是，“函数运行至末尾”而不返回值是错误的：

```
double my_abs(int x) // warning: buggy code
{
    if (x < 0)
        return -x;
    else if (x > 0)
        return x;
} // error: no value returned if x == 0
```

实际上，编译器可能不会注意到我们“忘记”了 x==0 的情况。原则上它可以注意到，但很少有编译器那么聪明。对于复杂的函数，编译器可能无法知道你是否返回了一个值，所以要小心。这里，“小心”意味着要确保为函数的每一个可能退出路径都提供了 return 语句或 error()。

出于历史原因，main() 是一个特例。从 main() 底部“落空”相当于返回值 0，表示程序“成功完成”。

在不返回值的函数中，可以使用不带值的 return 来从函数返回。例如：

```
void print_until(vector<string> v, string quit)
    // print until the string called "quit" is found
{
    for (string s : v) {
        if (s==quit) return;
        cout << s << "\n";
    }
}
```

如你所见，在 void 函数中“运行到底”是可以接受的。这相当于一个 return；

#### 7.4.3 按值传递

向函数传递参数的最简单方法是将用作参数的值的副本给函数。函数 f() 的参数是 f() 中的局部变量，每次调用 f() 时都会初始化。例如：

```
// pass-by-value (give the function a copy of the value passed)
int f(int x)
{
    x = x+1; // give the local x a new value
    return x;
}
```

```
int xx = 0;
cout << f(xx) << "\n"; // write: 1
cout << xx << "\n"; // write: 0; f() doesn’t change xx
```

```
int yy = 7;
cout << f(yy) << "\n"; // write: 8
cout << yy << "\n"; // write: 7; f() doesn’t change yy
```

由于传递的是副本，f() 中的 x=x+1 不会改变两次调用中传入的 xx 和 yy 的值。我们可以这样说明按值传递参数：

![](img/6af7720f6819df1efc73b9c641320024_205_0.png)

按值传递非常直观，其开销就是复制值的开销。

#### 7.4.4 按常量引用传递

当我们传递小值（如 int、double 或 Token（§5.3.2））时，按值传递简单、直接且高效。但如果值很大，例如图像（通常为数百万位）、大型值表（比如说，成千上万个整数）或长字符串（比如说，几百个字符）呢？那么，复制可能代价高昂。我们不应过分关注成本，但做不必要的工作可能会令人尴尬，因为这表明我们没有直接表达我们想要做什么。例如，我们可以这样编写一个打印浮点数向量的函数：

```
void print(vector<double> v)        // pass-by-value: appropriate?
{
    cout << "{";
    for (int i = 0; i<v.size(); ++i) {
        cout << v[i];
        if (i<v.size()-1)
            cout << ", ";
    }
    cout << "}\n";
}
```

我们可以对所有大小的向量使用这个 print()。例如：

```
void f(int x)
{
    vector<double> vd1(10);         // small vector
    vector<double> vd2(10000000);   // large vector
    vector<double> vd3(x);          // vector of some unknown size

    // ... fill vd1, vd2, vd3 with values ...

    print(vd1);
    print(vd2);
    print(vd3);
}
```

这段代码可以工作，但第一次调用 print() 需要复制十个 double（可能是 80 字节），第二次调用需要复制一百万个 double（可能是 8 兆字节），而我们不知道第三次调用需要复制多少。我们在这里必须问自己：“我们为什么要复制任何东西？”我们只是想打印向量，而不是复制它们的元素。显然，必须有一种方法可以让我们在不复制的情况下将变量传递给函数。打个比方，如果你被委托列出图书馆中的书籍，图书管理员不会把图书馆大楼及其所有内容的副本运给你；他们会把图书馆的地址发给你，这样你就可以去查看书籍。因此，我们需要一种方法，将向量的“地址”而不是向量的副本给我们的 print() 函数。这样的“地址”称为引用，用法如下：

```
void print(const vector<double>& v) // pass-by-const-reference
{
    cout << "[";
    for (int i = 0; i<v.size(); ++i) {
        cout << v[i];
        if (i!=v.size()-1)
            cout << ", ";
    }
    cout << "]";
}
```

& 表示“引用”，const 的存在是为了防止 print() 意外修改其参数。除了参数声明的更改外，其他一切都与之前相同；唯一的变化是，print() 现在不再对副本进行操作，而是通过引用回到参数。注意短语“回引”；这样的参数被称为引用，因为它们“引用”在其他地方定义的对象。我们可以像以前一样调用这个 print()：

```
void f(int x)
{
    vector<double> vd1(10); // small vector
    vector<double> vd2(1000000); // large vector
    vector<double> vd3(x); // vector of some unknown size
    // ... fill vd1, vd2, vd3 with values ...
    print(vd1);
    print(vd2);
    print(vd3);
}
```

我们可以在图形中说明这一点：

![](img/6af7720f6819df1efc73b9c641320024_207_0.png)

与 §7.4.3 中的按值传递示例进行比较。

常量引用有一个有用的特性，即我们不能意外修改传递的对象。例如，如果我们犯了一个愚蠢的错误，并尝试在 print() 内部为元素赋值，编译器会捕捉到它：

```
void print(const vector<double>& v) // pass-by-const-reference
{
    // ...
    v[i] = 7; // error: v is a const (is not mutable)
    // ...
}
```

按常量引用传递是一种有用且流行的机制。再考虑一下 my_find() 函数（§7.4.1），它在字符串向量中查找字符串。按值传递可能代价不必要地高昂：

```
int my_find(vector<string> vs, string s); // pass-by-value: copy
```

如果向量包含成千上万个字符串，即使在快速计算机上，你也可能会注意到花费的时间。因此，我们可以通过让 my_find() 按常量引用接收其参数来改进它：

```
int my_find(const vector<string>& vs, const string& s); // pass-by-const-reference: no copy, read-only
```

#### 7.4.5 按引用传递

但如果我们确实想要修改其参数呢？有时，这是完全合理的期望。例如，我们可能希望有一个 init() 函数，为向量元素赋值：

```
void init(vector<double>& v)     // pass-by-reference
{
    for (int i = 0; i<v.size(); ++i)
        v[i] = i;
}
```

```
void g(int x)
{
    vector<double> vd1(10);      // small vector
    vector<double> vd2(1000000); // large vector
    vector<double> vd3(x);       // vector of some unknown size

    init(vd1);
    init(vd2);
    init(vd3);
}
```

在这里，我们希望 init() 修改参数向量，因此我们没有复制（未使用按值传递）或将引用声明为 const（未使用按常量引用传递），而是简单地向向量传递了一个“普通引用”。

让我们从更技术的角度考虑引用。引用是一种允许我们为对象声明新名称的构造。例如，int& 是 int 的引用，因此我们可以写

```
int x = 7;
int& r = x;
```

或者在图形中：

![](img/6af7720f6819df1efc73b9c641320024_208_0.png)




也就是说，对 r 的任何使用实际上都是对 x 的使用。

引用可作为简写非常有用。例如，我们可能有一个

```
vector< vector<double> > v; // vector of vector of double
```

并且我们需要多次引用某个元素 `v[f(i)][g(y)]`。显然，`v[f(i)][g(y)]` 是一个我们不想重复超过必要次数的复杂表达式。如果我们只需要它的值，可以写

```
double val = v[f(i)][g(y)]; // val is the value of v[f(i)][g(y)]
```

并反复使用 `val`。但是，如果我们既需要从 `v[f(i)][g(y)]` 读取，又需要向 `v[f(i)][g(y)]` 写入呢？这时，引用就很有用了：

```
double& var = v[f(i)][g(y)]; // var is a reference to v[f(i)][g(y)]
```

现在我们可以通过 `var` 读取和写入 `v[f(i)][g(y)]`。例如：

```
var = var/2+sqrt(var);
```

引用的这一关键特性，即引用可以作为某个对象的方便简写，使得它们作为参数非常有用，如 §7.4.4 中 `print()` 所示。

按引用传递显然是一种非常强大的机制：我们可以让函数直接对传递引用的任何对象进行操作。例如，交换两个值是许多算法（如排序）中极其重要的操作。使用引用，我们可以编写一个交换 double 的函数，如下所示：

```
void swap(double& d1, double& d2)
{
    double temp = d1; // copy d1's value to temp
    d1 = d2; // copy d2's value to d1
    d2 = temp; // copy d1's old value to d2
}
```

```
int main()
{
    double x = 1;
    double y = 2;
    cout << "x=" << x << " y=" << y << "\n"; // write: x=1 y=2
    swap(x,y);
    cout << "x=" << x << " y=" << y << "\n"; // write: x=2 y=1
}
```

标准库为每种可复制的类型提供了 `swap()`，因此你不必为每种类型自己编写 `swap()`。

#### 7.4.6 按值传递与按引用传递

何时应该使用按值传递、按引用传递和按常量引用传递？首先考虑一个技术示例：

```
void f(int a, int& r, const int& cr)
{
 ++a; // change the local a
 ++r; // change the object referred to by r
 ++cr; // error: cr is const
}
```

如果你想更改传递对象的值，必须使用非常量引用：按值传递会给你一个副本，而按常量引用传递会阻止你更改传递对象的值。因此，我们可以尝试

```
void g(int a, int& r, const int& cr)
{
 ++a; // change the local a
 ++r; // change the object referred to by r
 int x = cr; // read the object referred to by cr
}
```

```
int main()
{
 int x = 0;
 int y = 0;
 int z = 0;

 g(x,y,z); // x=0; y=1; z=0
 g(1,2,3); // error: reference argument r needs a variable to refer to
 g(1,y,3); // OK: since cr is const we can pass a literal
}
```

因此，如果你想更改通过引用传递的对象的值，就必须传递一个对象。从技术上讲，整数字面量 2 只是一个值（右值），而不是持有值的对象。你需要为 g() 的参数 r 提供一个左值，即可以出现在赋值语句左侧的东西。

请注意，常量引用不需要左值。它可以像初始化或按值传递一样执行转换。基本上，在最后一次调用 g(1,y,3) 中，编译器会预留一个 int 供 g() 的参数 r 引用：

```
g(1,y,3); // means: int compiler_generated = 3; g(1,y, compiler_generated)
```

这样的编译器生成的对象称为临时对象，或简称临时对象。

##### 我们的经验法则是：

- [1] 使用按值传递来传递非常小的对象。
- [2] 使用按常量引用传递来传递不需要修改的大对象。
- [3] 返回结果，而不是通过引用参数修改对象。
- [4] 只有在不得不的情况下才使用按引用传递。

这些规则能产生最简单、最不易出错且最高效的代码。所谓“非常小”，是指一两个 int、一两个 double 或类似的东西。

第三条规则反映了当你想使用函数来更改变量值时，你有选择。考虑：

```
int incr1(int a) { return a+1; } // return the new value as the result
void incr2(int& a) { a += 1; } // modify object passed as reference
```

```
int x = 7;
x = incr1(x); // pretty obvious
incr2(x); // pretty obscure
```

我们为什么要使用非常量引用参数？偶尔，它们是必不可少的

- 用于操作容器（例如 vector）和其他大对象
- 用于更改多个对象的函数

例如：

```
void larger(vector<int>& v1, vector<int>& v2)
// make each element in v1 the larger of the corresponding elements in v1 and v2;
// similarly, make each element of v2 the smaller
{
if (v1.size()<=v2.size())
error("larger(): different sizes");
for (int i=0; i<v1.size(); ++i)
if (v1[i]<v2[i])
swap(v1[i], v2[i]);
}
```

对于 larger() 这样的函数，使用按引用传递参数（或其逻辑等价物；§19.3.2）是唯一合理的选择。

如果我们仅仅为了避免复制而使用引用，则使用常量引用。因此，当我们看到非常量引用参数时，我们假设该函数会更改其参数的值；也就是说，当我们看到按非常量引用传递时，我们假设该函数不仅可以修改传递的参数，而且会修改，因此我们必须仔细检查调用，以确保它按我们预期的方式工作。

#### 7.4.7 参数检查和转换

传递参数是用调用中指定的实际参数初始化函数的形式参数。考虑：

```
void f(T x);
f(y); // initialize x with y (see §7.2.2)
T x = y;
```

只要初始化 T x = y; 合法，调用 f(y) 就是合法的，并且当合法时，两个 x 获得相同的值。例如：

```
void f(double x);
void g(int y)
{
f(y);
double x = y; // initialize x with y (see §7.2.2)
}
```

请注意，要用 y 初始化 x，我们需要将 int 转换为 double。在调用 f() 时也会发生同样的情况。f() 接收到的 double 值与存储在 x 中的值相同。

转换通常很有用，但偶尔会产生令人惊讶的结果（参见 §2.9）。因此，我们必须小心处理它们，并希望编译器发出警告。例如：

```
g(7.8); // truncate 7.8 to 7; did you really mean to do that?
int x = 7.8; // truncate 7.8 to 7; did you really mean to do that?
```

如果你确实想将 double 值截断为 int，请明确说明 [CG: ES.46]。我们可以使用 Core Guideline 支持库中的缩小操作，作为 PPP_support 的一部分提供：narrow<T>(x)：检查 x，如果将 x 转换为 T 后会丢失信息，则抛出 narrowing_error。例如：

```
void conv1(double y)
{
    int x = narrow<int>(y); // checked conversion
}
```

这样，下一个查看此代码的程序员就可以看出你考虑过潜在问题，并且如果丢失信息，你会得到一个错误。另一方面，当我们想要四舍五入时，可以使用 PPP_support 中的 round_to()。例如：

```
void conv2(double y)
{
    int x = round_to<int>(y); // 4/5 rounding
}
```

在科学计算中，我们经常需要在整数和浮点值之间进行转换。你可以在我们的图形库中找到示例（§11.7.5 和 §13.3）。对于从 int 到 double 的转换，我们使用 double() 表示法：例如：

```
void conv3(int x, int y)
{
    double z = double(x)/y; // x/y would have truncated
}
```

> 试试这个
> 尝试类似上面的示例，转换 int、double 和 char 的所有组合。使用值 1001、7.7 和 'x'。尝试隐式转换和 narrow。写出程序能够编译的情况的结果。你得到了哪些错误和警告？

#### 7.4.8 函数调用实现

但是，计算机究竟如何执行函数调用？第 5 章和第 6 章中的 expression()、term() 和 primary() 函数非常适合用来说明这一点，除了一个细节：它们不接受任何参数，因此我们无法用它们来解释参数是如何传递的。但是等等！它们必须接受一些输入；如果不接受，它们就无法做任何有用的事情。它们确实接受一个隐式参数：它们使用一个名为 ts 的 Token_stream 来获取输入；ts 是一个全局变量。这有点


狡猾。我们可以通过让这些函数接受一个 Token_stream& 参数来改进它们。下面是添加了 Token_stream& 参数并移除了所有与函数调用实现无关内容的版本。

首先，expression() 非常直接；它有一个参数（ts）和两个局部变量（left 和 t）：

```cpp
double expression(Token_stream& ts)
{
    double left = term(ts);
    Token t = ts.get();
    // ...
}
```

其次，term() 与 expression() 很相似，只是它多了一个局部变量（d），用于保存 '/' 的除数结果：

```cpp
double term(Token_stream& ts)
{
    double left = primary(ts);
    Token t = ts.get();
    // ...
    case '/':
    {
        double d = primary(ts);
        // ...
    }
    // ...
}
```

第三，primary() 与 term() 很相似，只是它没有局部变量 left：

```cpp
double primary(Token_stream& ts)
{
    Token t = ts.get();
    switch (t.kind) {
    case '(':
    {
        double d = expression(ts);
        // ...
    }
    // ...
    }
}
```

现在它们不再使用任何“狡猾的全局变量”，非常适合我们的说明：它们有参数，有局部变量，并且互相调用。你可以趁此机会回忆一下完整的 expression()、term() 和 primary() 长什么样，但就函数调用而言，这里呈现的就是其显著特征。

当调用函数时，语言实现会预留一个名为函数激活记录的数据结构，其中包含其所有参数和局部变量的副本。例如，当第一次调用 expression() 时，编译器会确保创建如下结构：

| expression() 调用： |
| :--- |
| ts |
| left |
| t |
| 实现细节 |

“实现细节”因实现而异，但基本上就是函数返回到其调用者并向其调用者返回值所需的信息。每个函数都有其激活记录的详细布局。请注意，从实现的角度来看，参数只是另一个局部变量。

到目前为止一切顺利，现在 expression() 调用 term()，因此编译器会确保为这次 term() 调用生成一个激活记录：

| term() 调用： | expression() 调用： | 栈增长方向 |
| :--- | :--- | :--- |
| ts | ts | |
| left | left | |
| t | t | |
| 实现细节 | 实现细节 | |
| | ts | |
| | left | |
| | t | |
| | d | |
| | 实现细节 | |

请注意，term() 有一个额外的变量 d 需要存储，因此我们在调用中为其预留了空间，即使代码可能永远不会用到它。这没关系。对于合理的函数（例如本书中我们直接或间接使用的每个函数），设置函数激活记录的运行开销不取决于它有多大。局部变量 d 只有在执行其 case '/': 时才会初始化。接下来，term() 调用 primary()，我们得到

| term() 调用： | expression() 调用： | primary() 调用： | 栈增长方向 |
| :--- | :--- | :--- | :--- |
| ts | ts | ts | |
| left | left | left | |
| t | t | t | |
| 实现细节 | 实现细节 | 实现细节 | |
| | ts | left | |
| | left | t | |
| | t | d | |
| | d | 实现细节 | |
| | 实现细节 | | |

这开始有点重复，但现在 primary() 调用 expression()：

| 标签 | 内容 |
| :--- | :--- |
| term() 调用： | ts |
| | left |
| | t |
| | 实现细节 |
| expression() 调用： | ts |
| | left |
| | t |
| | d |
| | 实现细节 |
| primary() 调用： | ts |
| | left |
| | t |
| | d |
| | 实现细节 |
| expression() 调用： | ts |
| | left |
| | t |
| | 实现细节 |

*栈增长方向*

因此，这次 expression() 调用拥有自己的激活记录，不同于第一次 expression() 调用。这很好，否则我们就会陷入一团糟，因为两次调用中的 left 和 t 会不同。直接或（如这里所示）间接调用自身的函数称为递归函数。

因此，每次调用函数时，激活记录栈（通常简称为栈）就会增长一条记录。相反，当函数返回时，其记录不再被使用。例如，当最后一次 expression() 调用返回到 primary() 时，栈将恢复为：

| 标签 | 内容 |
| :--- | :--- |
| term() 调用： | ts |
| | left |
| | t |
| | 实现细节 |
| expression() 调用： | ts |
| | left |
| | t |
| | d |
| | 实现细节 |
| primary() 调用： | ts |
| | left |
| | t |
| | d |
| | 实现细节 |

*栈增长方向*

当该 primary() 调用返回到 term() 时，我们回到了

![](img/6af7720f6819df1efc73b9c641320024_216_0.png)

依此类推。栈，也称为 _调用栈_，是一种数据结构，它在一端根据“后进先出”原则增长和收缩。

请记住，调用栈的实现和使用细节因 C++ 实现而异，但基本原理如这里所述。你需要知道函数调用是如何实现的才能使用它们吗？当然不需要！在本实现小节之前，你已经做得足够好了，但许多程序员喜欢了解这些知识，并且许多人使用“激活记录”和“调用栈”等短语，因此最好知道它们的含义。

#### 7.4.9 编译时计算

函数代表一个计算，有时我们希望在编译时执行计算。希望编译器对计算求值的原因通常是为了避免在运行时进行数百万次相同的计算。我们使用函数来使计算易于理解，因此我们有时希望在常量表达式中使用函数。我们通过将函数声明为 constexpr（§3.3.1）来表达希望编译器对其求值的意图。如果给 constexpr 函数提供常量表达式作为参数，编译器可以对其求值。例如：

```cpp
constexpr double xscale = 10; // scaling factors
constexpr double yscale = 0.8;
```

```cpp
constexpr Point scale(Point p) { return Point{xscale*p.x, yscale*p.y}; };
```

假设 Point 是一个简单的结构体，包含表示二维坐标的成员 x 和 y。现在，当我们向 scale() 传递一个 Point 参数时，它将返回一个 Point，其坐标根据 xscale 和 yscale 因子进行缩放。例如：

```cpp
void user(int x, int y)
{
    Point p1 (x,y); // at compile time, we don’t know the value of p1
    constexpr Point p2 {10,10};
    Point p3 = scale(p1); // OK: p3 == (100,8); run-time evaluation is fine
    constexpr Point p4 = scale(p2); // OK: p4 == (100,8); scale(p2) is a constant
}
```

```cpp
constexpr Point p5 = scale(p1); // error: scale (p1) is not a constant expression
} ...
```

constexpr 函数的行为就像普通函数一样，直到你在需要常量的地方使用它。然后，它会在编译时计算，其参数必须是常量表达式（例如 p2），如果不是（例如 p1）则会报错。为了实现这一点，constexpr 函数必须足够简单，以便编译器（每个符合标准的编译器）都能对其求值。这包括简单的循环和局部变量。例如：

```cpp
constexpr int sum(const vector<int>& v)
{
    int s = 0;
    for (int x : v)
        s += x;
    return s;
}
```

在常量表达式中调用时，constexpr 函数不能有副作用；也就是说，它不能更改其函数体外部对象的值。在编译时，此类对象不存在。

如果你希望函数只能在编译时求值，请将其声明为 consteval 而不是 constexpr。例如：

```cpp
consteval double half(double d) { return d/2; }
double x1 = half(7); // OK: 7 is a constant
double x2 = half(x1); // error: x1 is a non-const variable
```

#### 7.4.10 后置返回类型

我们迄今所使用的传统函数声明语法是：

```
type-identifier function-identifier ( parameter-list )
```

例如：

```cpp
double expression(Token_stream& ts); // double is the result of calling expression(ts)
```

然而，还有另一种表示法，它将返回类型放在末尾，这 arguably 更合适：

```
auto function-identifier ( parameter-list ) -> type-identifier
```

例如：

```cpp
auto expression(Token_stream& ts) -> double; // call expression(ts) and get a double
```

这被称为后置返回类型表示法或尾返回表示法。当返回类型用参数类型表示时，它偶尔是必需的，并且具有名称对齐的良好特性。例如：

```cpp
auto Token_stream::get() -> Token;
auto statement() -> double;
auto find_all(string s) -> vector<Variable>;
```

与之相对

Token Token_stream::get();
double statement();
vector<Variable> find_all(string s);

当返回名称变得更长、更复杂时，这种差异会更加明显。

使用 `auto` 引入函数定义时，返回类型可以从 `return` 语句中推导：

```
auto expression(Token_stream& ts)    // deduce the return type from the definition
{
    double left = term(ts);
    // ...
    return left;
}
```

与 `auto` 对象定义（§2.10）一样，返回类型从初始化器（这里是函数体）中推导。不应滥用这种推导机制，就像一般不应滥用 `auto` 一样，因为它可能导致更难以阅读的代码。更糟的是，函数的类型可能会因其实现的改变而无意中发生变化。

### 7.5 求值顺序

程序的求值（也称为程序的执行）按照语言规则逐条语句进行。当这个“执行线程”到达变量的定义时，变量被构造；也就是说，为对象分配内存并对对象进行初始化。当变量超出作用域时，变量被销毁；也就是说，它所引用的对象在原则上被移除，编译器可以将其内存用于其他用途。例如：

```
string program_name = "silly";
vector<string> v;        // v is global

void f()
{
    string s;            // s is local to f
    while (cin>>s && s!="quit") {    // s is local to f
        string stripped;    // stripped is local to the loop
        string not_letters;
        for (char x : s)    // x has statement scope
            if (isalpha(x))
                stripped += x;
            else
                not_letters += x;
        v.push_back(stripped);
    }    // ... we can still use s here ...
}
```

全局变量，例如 `program_name` 和 `v`，在执行 `main()` 的第一条语句之前进行初始化。它们“存活”直到程序终止，然后被销毁。它们按照定义的顺序进行构造（即 `program_name` 在 `v` 之前），并按逆序销毁（即 `v` 在 `program_name` 之前）。

当有人调用 f() 时，首先构造 s；也就是说，s 被初始化为空字符串。它将存活直到我们从 f() 返回。

每次进入 while 语句体的块时，stripped 和 not_letters 都会被构造。由于 stripped 在 not_letters 之前定义，stripped 在 not_letters 之前被构造。它们存活到循环结束，在条件重新求值之前，按构造的逆序销毁（即 not_letters 在 stripped 之前）。因此，如果在遇到字符串 quit 之前看到了十个字符串，stripped 和 not_letters 都将各被构造和销毁十次。

每次到达 for 语句时，x 都会被构造。每次退出 for 语句时，x 在到达 v.push_back(stripped); 语句之前被销毁。

请注意，编译器（和链接器）是聪明的家伙，只要结果与我们这里描述的等价，它们就被允许——并且确实会——优化代码。特别是，编译器擅长避免比真正必要的更频繁地分配和释放内存。例如，任何时候只使用一个 stripped，因此 f() 的栈帧将只包含一个 stripped 的空间，该空间将被反复重用。

#### 7.5.1 表达式求值

子表达式的求值顺序由旨在取悦优化器而非简化程序员生活的规则所控制。这很不幸，但你无论如何都应该避免复杂的表达式，并且有一条简单的规则可以让你避免麻烦：如果在表达式中更改变量的值，请不要在同一个表达式中读取或写入它两次。

例如：

```
f(++i,++i); // don’t: undefined order of evaluation
x = ++i + i; // don’t: undefined order of evaluation
z = f(x)(g(y) // don’t if the order of f(x) and g(y) matters
h(f(x),g(y)) // don’t if the order of f(x) and g(y) matters
```

不幸的是，并非所有编译器在你编写这种糟糕代码时都会发出警告；这种代码之所以糟糕，是因为如果你将代码移到另一台计算机、使用不同的编译器或使用不同的优化器设置，你无法依赖结果相同。编译器对这种代码确实有很大差异；请不要这样做。

幸运的是，已经规定了一些顺序。对于 x、x->y、x[y]、x.(*y)、x->*y、x++、x--、x&&y 和 x||y，求值顺序是从左到右。对于赋值（例如 x=y 和 x+=y），顺序是从右到左。这实际上使大多数合理的结构表现得就像人们天真地期望的那样。例如：

```
if (0<x && x[v[i]]=0) ... // v[i] will never be executed for x<0
v[i] = ++i; // i will be incremented before being used as a subscript
cout << ++i << ' ' << ++i; // will print "2 3" if invoked with i==1
```

对于 &&，除非第一个（左侧）操作数为真，否则不会执行第二个（右侧）操作数。同样，对于 ||，除非第一个操作数为假，否则不会执行第二个操作数。这有时被称为短路求值。

#### 7.5.2 全局初始化

在极少数有限的情况之外使用全局变量通常不是个好主意。程序员没有真正有效的方法知道大型程序的哪些部分读取和/或写入全局变量（§7.3）。不幸的是，全局变量在旧代码中很常见。

单个翻译单元（§7.7.1）中的全局变量（和命名空间变量；参见 §7.6）按照它们出现的顺序进行初始化。例如：

```cpp
// file f1.cpp
int x1 = 1;
int y1 = x1+2;  // y1 becomes 3
```

从逻辑上讲，这种初始化发生在“执行 main() 中的代码之前”。然而，不同翻译单元中全局变量的初始化顺序是未定义的。例如：

```cpp
// file f2.cpp
extern int y1;
int y2 = y1+2;  // y2 becomes 2 or 5
```

出于多种原因，应避免这种代码：它使用全局变量，它给全局变量起短名称，并且它使用复杂的全局变量初始化。如果 f1.cpp 中的全局变量在 f2.cpp 中的全局变量之前初始化，y2 将被初始化为 5（程序员可能天真地且合理地期望的结果）。然而，如果 f2.cpp 中的全局变量在 f1.cpp 中的全局变量之前初始化，y2 将被初始化为 2（因为用于全局变量的内存在尝试复杂初始化之前被初始化为 0）。避免这种代码，当你看到带有非平凡初始化器的全局变量时，要非常怀疑。对于全局变量，将任何不是常量表达式的初始化器视为复杂。

但是当我们确实需要一个带有复杂初始化器的全局变量（或常量）时，我们能做什么呢？一个合理的例子是每天早上程序启动时将 Date 初始化为当前日期。

```cpp
const Date today = get_date_from_clock();  // suspicious definition
```

我们怎么知道 today 在被初始化之前从未被使用过？基本上，我们不知道，所以不应该写那个定义。我们最常用的技术是调用一个返回值的函数。例如：

```cpp
const Date today()
{
    return get_date_from_clock();  // return today’s date
}
```

每次调用 today() 时都会构造一个 Date。如果 today() 被频繁调用且调用 get_date_from_clock() 代价高昂，我们希望只构造一次该 Date。我们可以通过使用静态局部变量来做到这一点：

```cpp
const Date& today()
{
    static const Date today = get_date_from_clock();  // initialize today the first time we get here
    return today;
}
```

这个 Date 仅在其函数第一次被调用时初始化（构造）。请注意，我们返回了一个引用以消除不必要的复制。特别是，我们返回了一个 const 引用以防止调用函数意外更改值。关于如何传递参数（§7.4.6）的论点也适用于返回值。

### 7.6 命名空间

我们使用块来组织函数内的代码（§7.3）。我们使用类来将函数、数据和类型组织成一个类型（第 8 章）。函数和类都为我们做两件事：

- 它们允许我们定义若干个“实体”，而无需担心它们的名称与程序中的其他名称冲突。
- 它们给我们一个名称来引用我们定义的内容。

迄今为止，我们缺少一种东西来将类、函数、数据和类型组织成程序中可识别且有名称的部分，而无需定义一个类型。用于此类声明分组的语言机制是命名空间。例如，我们可能希望提供一个带有名为 Color、Shape、Line、Function 和 Text 的类的图形库（参见第 11 章）：

```
namespace Graph_lib {
struct Color { ... };
struct Shape { ... };
struct Line : Shape { ... };
struct Function : Shape { ... };
struct Text : Shape { ... };
// ...
int gui_main() { ... }
}
```

很可能世界上其他人已经使用过这些名称，但现在这不重要了。你可能定义了一个名为 Text 的东西，但我们的 Text 不会干扰。Graph_lib::Text 是我们的一个类，而你的 Text 不是。只有当你有一个名为 Graph_lib 且其成员为 Text 的类或命名空间时，我们才会有问题。Graph_lib 是一个略显丑陋的名称；我们选择它是因为“漂亮而明显”的名称 Graphics 已经在某处被使用的可能性更大。

假设你的 Text 是文本操作库的一部分。促使我们将图形设施放入命名空间 Graph_lib 的相同逻辑，也应该促使你将文本操作设施放入名为类似 TextLib 的命名空间中：

```
namespace TextLib {
class Text { ... };
class Glyph { ... };
class Line { ... };
// ...
}
```

如果我们都使用了全局命名空间，我们可能会陷入真正的麻烦。试图同时使用我们两个库的人会为 Text 和 Line 遇到非常糟糕的名称冲突。更糟的是，如果我们都有库的用户，我们将无法更改我们的名称，例如 Line 和 Text，以避免冲突。我们通过使用命名空间避免了这个问题；也就是说，我们的 Text 是


Graph_lib::Text 和你的是 TextLib::Text。由命名空间名称（或类名）和成员名称通过 :: 组合而成的名称称为完全限定名。

#### 7.6.1 using 声明和 using 指令

编写完全限定名称可能很乏味。例如，C++ 标准库的设施定义在命名空间 std 中，可以这样使用：

```cpp
import std;     // get the ISO C++ standard library

int main()
{
    std::string name;
    std::cout << "Please enter your first name\n";
    std::cin >> name;
    std::cout << "Hello, " << name << '\n';
}
```

我们已经无数次见过标准库的 string 和 cout，并不总是想用它们“正式”的完全限定名称 std::string 和 std::cout 来引用它们。一个解决方案是说：“说 string，我指的是 std::string，”“说 cout，我指的是 std::cout，”等等：

```cpp
using std::string;     // from here on, string means std::string
using std::cout;       // from here on, cout means std::cout
// ...
```

这种结构称为 using 声明；它相当于在房间里没有其他 Greg 时，用普通的“Greg”来指代 Greg Hansen 的编程等价物。

有时，我们更喜欢对命名空间中的名称使用更强的“简写”：“如果在当前作用域中找不到某个名称的声明，请在 std 中查找。”表达这一点的方法是使用 using 指令：

```cpp
using namespace std;   // make names from std directly accessible
```

因此我们得到这种常见风格：

```cpp
import std;          // get the ISO C++ standard library
using namespace std; // make names from std directly accessible

int main()
{
    string name;
    cout << "Please enter your first name\n";
    cin >> name;
    cout << "Hello, " << name << '\n';
}
```

cin 是 std::cin，string 是 std::string，等等。只要你使用 PPP_support，就不需要担心标准头文件和 std 命名空间。

通常，最好避免为任何命名空间使用 using 指令，除非是像 std 这样在应用领域中极其知名的命名空间。过度使用 using 指令的问题是，你会失去对名称来源的追踪，从而再次开始出现名称冲突。使用命名空间名称进行显式限定和 using 声明不存在这个问题。因此，在头文件中放置 using 指令（使用户无法避免）是一个非常糟糕的习惯。然而，为了简化我们的初始代码，我们确实在 PPP_support 中放置了一个针对 std 的 using 指令。这使我们可以编写：

```cpp
import PPP_import;

int main()
{
    string name;
    cout << "Please enter your first name\n";
    cin >> name;
    cout << "Hello, " << name << "\n";
}
```

### 7.7 模块和头文件

我们如何管理声明和定义？毕竟，它们必须保持一致，在实际程序中可能有成千上万个声明；拥有数十万个声明的程序并不罕见。通常，当我们编写程序时，我们使用的大多数定义并非由我们编写。例如，cout 和 sqrt() 的实现是多年前由其他人编写的。我们只是使用它们。

在 C++ 中，管理在“其他地方”定义的设施的声明的关键是模块和头文件。

- 头文件：一种用于从文件组合程序的古老且成熟的机制。
- 模块：一种用于直接表达模块化的现代语言机制。

模块是确保模块化并从而加快编译的远优机制。然而，头文件已使用超过 50 年，有数十亿行代码使用它们，因此我们必须知道如何很好地使用它们。

#### 7.7.1 模块

假设我们想将 Token_stream 抽象打包为一个独立的设施，供人们整体（包括类、函数等）导入到他们的程序中。我们可以通过定义一个名为 Tokenstream 的模块来实现这一点：

```cpp
module Tokenstream; // if we are defining a module called "Tokenstream"

import std; // implementation "details"
using namespace std; // implicitly accessing std - only within Tokenstream
```

```cpp
export class Token {
public:
    char kind;        // what kind of token
    double value;     // for numbers: a value
    Token(char k):kind(k), value(0.0) { }     // construct from one value
    Token(char k, double v):kind(k), value(v) { }   // construct from two values
};
```

```cpp
export class Token_stream {
public:
    Token get();          // get a Token (get() is defined in §5.8.2)
    void putback(Token t);  // put a Token back
private:
    bool full = false;        // is there a Token in the buffer?
    Token buffer;         // putback() saves its token here
};
```

```cpp
void Token_stream::putback(Token t)
{
    if (full) error("Token_stream::putback() into a full buffer");
    buffer = t;       // copy t to buffer
    full = true;      // buffer is now full
}
```

```cpp
Token Token_stream::get()
{
    if (full) {        // do we already have a Token ready?
        full = false;   // remove Token from buffer
        return buffer;
    }
    // ... use istream and create a Token ...
}
```

这当然是一个非常小的模块。像 std 和 PPP_support 这样的模块提供了更显著的好处，但 Tokenstream 作为一个易于管理的示例。

标记为 export 的定义可供导入模块的用户使用。模块本身可以导入它需要的模块，这里对 std 就是这样做的。重要的是，只有导出的声明才可供使用，因此在这种情况下，Tokenstream 的用户不会隐式地承担导入模块 std 的所有标准库。

我们可以图形化表示 Tokenstream 的使用：

Tokenstream 生成的接口：

```cpp
// declarations:
export class Token { /* ... */ };
export class Token_stream { /* ... */ };
// ... definitions are implicitly made available ...
```

Tokenstream 模块定义：

```cpp
module Tokenstream;
// implementation support:
import std;
using namespace std;
// definitions:
export class Token { /* ... */ };
export class Token_stream { /* ... */ };
void Token_stream::putback(Token t) { /* ... */ }
void Token_stream::get() { /* ... */ }
```

calculator.cpp：

```cpp
import Tokenstream;
// uses:
// ...
Token_stream ts;
// ...
Token t = ts.get();
// ...
ts.putback(t);
// ...
```

不幸的是，模块定义没有标准化的后缀（Microsoft 使用 .ixx，GCC 使用 .cxx，Clang 使用 .cppm）。要编译和使用模块，你需要知道你的特定 C++ 实现如何处理此问题；cppreference.com 和 www.stroustrup.com/programming.html 可能会提供一些帮助（§0.4.1）。

生成的模块接口不供程序员查看，仅用于导入。

模块提供许多好处，包括快速编译——比替代方案快得多的编译——以及更好的关注点隔离。也就是说，像在 Tokenstream 中使用 iostream 库这样的“实现细节”对导入代码不可见。这有重要的影响，例如模块可以按任何顺序导入：

```cpp
import m1;
import m2;
means the same as
import m2;
import m1;
```

这对编译器和人类读者都有很大帮助。

#### 7.7.2 头文件

撰写本文时，模块在 C++ 中仍然相当新。在此之前，50 年来，模块化是通过使用头文件概念进行文件操作来“模拟”的。考虑到数十亿行代码使用头文件，数百万程序员熟悉它们，它们将在未来许多年内继续使用。

基本上，一个 _头文件_ 是声明的集合，通常定义在一个文件中，因此头文件也称为 _头文件_。这些头文件随后被 #include 到我们的源文件中。例如，我们可能决定通过分离出令牌管理来改进计算器（第 5 章和第 6 章）的源代码组织。我们可以定义一个名为 token.h 的头文件，包含使用 Token 和 Token_stream 所需的声明：

![](img/6af7720f6819df1efc73b9c641320024_226_0.png)

Token 和 Token_stream 的声明在头文件 token.h 中。它们的定义在 token.cpp 中。.h 后缀是 C++ 头文件最常见的后缀，.cpp 后缀是 C++ 源文件最常见的后缀。实际上，C++ 语言不关心文件后缀，但某些编译器和大多数程序开发环境坚持要求，因此请为你的源代码使用此约定。

原则上，#include "file.h" 只是将 file.h 中的声明复制到你的文件中的 #include 处。例如，我们可以编写一个头文件 f.h：

```cpp
// f.h
int f(int);
```

并在我们的文件 user.cpp 中包含它：

```cpp
// user.cpp
#include "f.h"

int g(int i)
{
    return f();
}
```

编译 user.cpp 时，编译器会执行 #include 并编译



int f(int);
int g(int i)
{
    return f();
}

由于 #includes 在逻辑上发生在编译器做任何其他事情之前，处理 #includes 属于所谓的预处理（PPP.§27.8）。

为了便于一致性检查，我们在使用其声明的源文件和为这些声明提供定义的源文件中都 #include 一个头文件。这样，编译器就会尽早捕获错误。例如，假设 Token_stream::putback() 的实现者犯了错误：

```
Token Token_stream::putback(Token t)
{
    buffer.push_back(t);
    return t;
}
```

这看起来足够无害。幸运的是，编译器捕获了错误，因为它看到了 Token_stream::putback() 的 (#include) 声明。将该声明与我们的定义进行比较，编译器发现 putback() 不应该返回一个 Token，而 buffer 是一个 Token，而不是 vector<Token>，因此我们不能使用 push_back()。当我们在改进代码时，却没有使更改在整个程序中保持一致时，就会发生此类错误。

同样，请考虑这些错误：

```
Token t = ts.gett(); // error: no member gett
// ...
ts.putback(); // error: argument missing
```

编译器会立即给出错误；头文件 token.h 为其提供了进行检查所需的所有信息。

头文件通常会被包含在许多源文件中。这意味着头文件只应包含可以在多个文件中重复的声明（例如函数声明、类定义和数值常量定义）。

在 §10.8.1 中，我们提供了一个稍微更现实的头文件使用示例。

## 基础练习

- [1] 编写三个函数 swap_v(int,int)、swap_r(int&,int&) 和 swap_cr(const int&, const int&)。

每个函数都应具有以下函数体

```
{ int temp; temp = a, a=b; b=temp; }
```

其中 a 和 b 是参数的名称。

尝试按如下方式调用每个 swap：

```
int x = 7;
int y = 9;
swap(x,y); // replace ? by v, r, or cr
swap({7,7,9});
const int cx = 7;
const int cy = 9;
swap(?c,x,y);
swap({7,7,9.9});
double dx = 7.7;
double dy = 9.9;
swap(?d,dx,dy);
swap({7,7,9.9});
```

哪些函数和调用编译通过了，为什么？在每个编译通过的 swap 之后，打印调用后参数的值，看看它们是否真的被交换了。如果结果让你感到惊讶，请查阅 §7.5。

- [2] 编写一个程序，使用单个文件包含三个命名空间 X、Y 和 Z，使以下 main() 能够正确工作：

```
int main()
{
    X::var = 7;
    X::print(); // print X's var
    using namespace Y;
    var = 9;
    print(); // print Y's var
    {
        using Z::var;
        using Z::print;
        var = 11;
        print(); // print Z's var
    }
    print(); // print Y's var
    X::print(); // print X's var
}
```

每个命名空间都需要定义一个名为 var 的变量和一个名为 print() 的函数，该函数使用 cout 输出相应的 var。

- [3] 创建一个名为 foo 的模块，使用适合您系统的后缀：

```
int foo = 0;
export void print_foo() { ... };
export void set_foo(int x) { foo = x; }
export int get_foo() { return ...; }
```

添加必要内容以使 ... 部分能够打印 foo。编写导入 foo 并对其进行测试的文件 use.cpp。使生成的程序能够编译和运行。

- [4] 创建头文件 foo.h：

```
extern int foo;
void print_foo();
void print(int);
```

编写实现 foo.h 中声明的函数的文件 foo.cpp。编写 #include foo.h 并对其进行测试的文件 use.cpp。使生成的程序能够编译和运行。

## 复习

- [1] 声明和定义有什么区别？
- [2] 我们如何在语法上区分函数声明和函数定义？
- [3] 我们如何在语法上区分变量声明和变量定义？
- [4] 为什么在事先声明一个或多个函数之前，不能使用第 5 章计算器程序中的函数？
- [5] int a; 是定义还是仅仅是声明？
- [6] 在声明变量时对其进行初始化是个好主意，为什么？
- [7] 函数声明可以包含什么？
- [8] 什么是后置返回类型表示法，你为什么可能会使用它？
- [9] 缩进有什么好处？
- [10] 声明的作用域是什么？
- [11] 有哪几种作用域？分别举个例子。
- [12] 类作用域和局部作用域有什么区别？
- [13] 为什么程序员应该尽量减少全局变量的数量？
- [14] 按值传递和按引用传递有什么区别？
- [15] 按引用传递和按常量引用传递有什么区别？
- [16] 什么是 swap()？
- [17] 你会定义一个以 vector<double> 为按值参数的函数吗？
- [18] 举一个求值顺序未定义的例子。为什么未定义的求值顺序可能是个问题？
- [19] x&&y 和 x||y 分别是什么意思？
- [20] 以下哪项是符合标准的 C++：函数内嵌函数、类内嵌函数、类内嵌类、函数内嵌类？
- [21] 活动记录中包含什么？
- [22] 什么是调用栈，为什么我们需要它？
- [23] 命名空间的目的是什么？
- [24] 命名空间与类有何不同？
- [25] 什么是 using 声明？
- [26] 为什么应该避免在头文件中使用 using 指令？
- [27] 什么是 namespace std？

## 术语

| 活动记录 | 函数 | 按引用传递 | 实参 |
| --- | --- | --- | --- |
| 函数定义 | 按值传递 | 实参传递 | 全局作用域 |
| 递归 | 调用栈 | 头文件 | 返回 |
| 类作用域 | 初始化器 | 返回值 | const |
| 局部作用域 | 作用域 | constexpr | 命名空间 |
| 语句作用域 | 声明 | 命名空间作用域 | 无名 |
| 定义 | 嵌套块 | 未声明的标识符 | extern |
| 形参 | using 声明 | 前置声明 | 按常量引用传递 |
| using 指令 | auto | -> | 后置返回类型 |

## 练习

- [1] 修改第 6 章的计算器程序，将输入流作为显式参数（如 §7.4.8 所示），而不仅仅是使用 cin。同时，为 Token_stream 构造函数（§6.8.2）添加一个 istream& 参数，以便当我们弄清楚如何创建自己的 istream（例如，附加到文件）时，可以将计算器用于这些流。提示：不要尝试复制 istream。

- [2] 编写一个 print() 函数，将 int 向量打印到 cout。给它两个参数：一个用于“标记”输出的字符串和一个向量。

- [3] 创建一个斐波那契数字向量，并使用练习 2 中的函数打印它们。要创建向量，请编写一个函数 fibonacci(x,y,n)，其中整数 x 和 y 是 int，v 是一个空的 vector<int>，n 是要放入 v 的元素个数；v[0] 将是 x，v[1] 将是 y。斐波那契数是属于这样一个序列的数，其中每个元素是前两个元素之和。例如，从 1 和 2 开始，我们得到 1, 2, 3, 5, 8, 13, 21, ... 。你的 fibonacci() 函数应使用其 x 和 y 参数生成这样的序列。

- [4] int 只能容纳直到某个最大值的整数。使用 fibonacci() 找出该最大值的近似值。

- [5] 编写两个函数，反转 vector<int> 中元素的顺序。例如，1, 3, 5, 7, 9 变为 9, 7, 5, 3, 1。第一个 reverse 函数应生成一个包含反转序列的新向量，保持原向量不变。另一个 reverse 函数应在不使用任何其他向量的情况下反转其向量的元素（提示：swap）。

- [6] 编写练习 5 中函数的版本，但使用 vector<string>。

- [7] 将五个名字读入 vector<string> name，然后提示用户输入这些人的年龄，并将年龄存储在 vector<double> age 中。然后打印出五个 (name[i],age[i]) 对。对名字进行排序（sort(name.begin(),name.end())）并打印出 (name[i],age[i]) 对。这里的棘手之处在于使 age 向量的顺序正确以匹配排序后的 name 向量。提示：在对 name 进行排序之前，先取一个副本，并使用它在对 name 排序后以正确顺序制作 age 的副本。

- [8] 做上一个练习，但允许任意数量的名字。

- [9] 编写一个函数，给定两个 vector<double> price 和 weight，计算一个值（一个“索引”），即所有 price[i]*weight[i] 之和。确保 weight.size()==price.size()。





- [10] 编写一个函数 maxv()，返回向量参数中最大的元素。

- [11] 编写一个函数，查找向量参数中最小和最大的元素，并计算均值和中位数。不要使用全局变量。要么返回一个包含结果的结构体，要么通过引用参数将它们传回。你更喜欢哪种返回多个结果值的方式？为什么？

- [12] 改进 §7.4.2 中的 print_until_s()。对其进行测试。什么构成了一组好的测试用例？说明理由。然后，编写一个 print_until_ss()，它打印直到看到第二次出现其退出参数。

- [13] 编写一个函数，接受 vector<string> 参数并返回一个 vector<int>，包含每个字符串的字符数。还要找出最长和最短的字符串以及字典序排在第一和最后的字符串。你会为这些任务使用多少个独立的函数？为什么？

- [14] 我们可以将非引用函数参数声明为 const 吗（例如，void f(const int)）？这可能意味着什么？我们为什么想要这样做？为什么人们不常这样做？试一下；编写几个小程序来看看什么有效。

## 后记

我们本可以将本章（以及下一章的大部分内容）放入附录。然而，你在本书其余部分中需要用到此处描述的大部分功能。你也将很快遇到这些功能最初发明来帮助解决的大多数问题。你可能承担的大多数简单编程项目都需要解决此类问题。因此，为了节省时间并尽量减少混乱，需要一种有些系统的方法，而不是一系列“随机”地查阅手册和附录。

此页故意留空

## 技术细节：类等

> 记住，事情需要时间。
> - Piet Hein

在本章中，我们将重点放在我们编程的主要工具上：C++ 编程语言。我们介绍语言技术细节，主要与用户定义的类型有关，即类和枚举。语言特性的介绍大多采用逐步改进 Date 类型的形式。这样，我们也有机会演示一些有用的类设计技术。

- §8.1 用户定义的类型
- §8.2 类和成员
- §8.3 接口和实现
- §8.4 演进一个类：Date
    - 结构体和函数；成员函数和构造函数；保持细节私有；
    - 定义成员函数；引用当前对象；报告错误
- §8.5 枚举
    - "普通" 枚举
- §8.6 运算符重载
- §8.7 类接口
    - 参数类型；复制；默认构造函数；const 成员函数；成员函数和辅助函数；ISO 标准

### 8.1 用户定义的类型

C++ 语言为你提供了一些内置类型，例如 char、int 和 double。如果编译器知道如何表示该类型的对象以及可以对其执行哪些操作（例如 + 和 -），而无需程序员在源代码中提供的声明来告知，则该类型称为内置类型。

非内置类型称为用户定义类型。它们可以是标准库类型——作为每个 ISO 标准 C++ 实现的一部分，对所有 C++ 程序员可用——例如 string、vector 和 iostream（第 9 章），也可以是我们自己构建的类型，例如 Token 和 Token_stream（§5.3.2 和 §5.8）。一旦我们掌握了必要的技术细节，我们就会构建图形类型，例如 Shape、Line 和 Text（第 11 章）。标准库类型与内置类型一样是语言的一部分，但我们仍将其视为用户定义类型，因为它们是使用与我们自己构建的类型相同的原语和相同的技术构建的：标准库构建者并没有你所没有的特殊权限或设施。与内置类型一样，大多数用户定义类型提供操作。例如，vector 拥有 [ ] 和 size()（§3.6.1），ostream 拥有 <<（§9），Token_stream 拥有 get()（§5.8），Shape 拥有 add(Point) 和 set_color()（§12.2）。

我们为什么要构建类型？编译器不知道我们可能希望在程序中使用的所有类型。它不可能知道，因为有用的类型太多了——没有语言设计者或编译器实现者能知道所有类型。我们每天都在发明新的类型。为什么？类型有什么用？类型有助于在代码中直接表示想法。当我们编写代码时，理想情况是直接在代码中表示我们的想法，以便我们、我们的同事和编译器能够理解我们写了什么。当我们想要进行整数运算时，int 非常有帮助；当我们想要操作文本时，string 非常有帮助；当我们想要操作计算器输入时，Token 和 Token_stream 非常有帮助。这种帮助有两种形式：

- * 表示：一种类型“知道”如何表示对象所需的数据。
- * 操作：一种类型“知道”可以对对象应用哪些操作。

许多想法都遵循这种模式：“某物”拥有表示其当前值（有时称为当前状态）的数据，以及一组可以应用的操作。考虑计算机文件、网页、烤面包机、音乐播放器、咖啡杯、电动机、手机、电话簿：所有这些都可以由一些数据来描述，并且都有一组或多或少固定的标准操作可供你执行。在每种情况下，操作的结果都取决于对象的数据——当前状态。

因此，我们希望在代码中将这种“想法”或“概念”表示为一个数据结构加上一组函数。问题是：“具体怎么做？”本章介绍了在 C++ 中做到这一点的基本方法的技术细节。

C++ 提供两种用户定义类型：类和枚举。类是迄今为止最通用、最重要的，因此我们首先关注类。类直接表示程序中的一个概念。类是一种（用户定义的）类型，它指定了其类型的对象如何表示、如何创建这些对象、如何使用这些对象以及如何销毁这些对象（第 17 章）。如果你将某物视为一个独立的实体，那么你很可能应该定义一个类来表示程序中的那个“东西”。示例包括 vector、矩阵、输入流、string、FFT（快速傅里叶变换）、阀门控制器、机器人手臂、设备驱动程序、屏幕上的图片、对话框、图表、窗口、温度读数和时钟。

在 C++ 中，类是大型程序的关键构建块——对小型程序也非常有用，正如我们在计算器中所见（第 5 章和第 6 章）。

### 8.2 类和成员

类是一种用户定义类型。它由内置类型、其他用户定义类型和函数组成。用于定义类的部分称为成员。一个类可以有零个或多个成员。例如：

```
class X {
public:
    int m;            // data member
    int mf(int v) { int old = m; m=v; return old; } // function member
};
```

成员可以是各种类型。大多数成员要么是数据成员，用于定义类对象的表示，要么是函数成员，用于提供对这类对象的操作。我们使用 object.member 表示法访问成员。例如：

```
X var;            // var is a variable of type X
var.m = 7;        // assign to var's data member m
int x = var.mf(9); // call var's member function mf()
```

你可以将 var.m 读作 var.m。大多数人将其发音为“var dot m”或“var m”。成员的类型决定了我们可以对其执行哪些操作。例如，我们可以读取和写入 int 成员并调用成员函数。

成员函数，例如 X::mf()，不需要使用 var.m 表示法。它可以使用普通成员名称（本例中的 m）。在成员函数内部，成员名称指的是调用该成员函数的对象中同名的成员。因此，在调用 var.mf(9) 中，mf() 定义中的 m 指的是 var.m。

### 8.3 接口和实现

通常，我们认为一个类由接口和实现组成。接口是类声明中用户直接访问的部分。实现是类声明中用户仅通过接口间接访问的部分。公共接口由标签 public: 标识，实现由标签 private: 标识。你可以这样考虑类声明：

```
class X {     // this class’s name is X
public:
    // the interface to users (accessible by all)
    // functions, types, and data (data is often best kept private)
private:
    // the implementation details (used by members of this class only)
    // functions, types, and data
};
```





类成员默认为私有；也就是说，

```cpp
class X {
  int mf(int);
  // ...
};
```

意味着

```cpp
class X {
private:
  int mf(int);
  // ...
};
```

因此

```cpp
X x; // variable x of type X
y = x.mf(); // error: mf is private (i.e., inaccessible)
```

用户不能直接引用私有成员。相反，我们必须通过一个可以使用它的公共函数来访问。例如：

```cpp
class X {
  int m;
  int mf(int);
public:
  int f(int i) { m=i; return mf(i); }
};
```

```cpp
X x;
int y = x.f(2);
```

我们使用 private 和 public 来表示接口（用户对类的视图）与实现细节（实现者对类的视图）之间的重要区别。我们将在后面详细解释这一点，并给出大量示例。这里我们只需提到，对于仅仅是数据的东西，这种区别没有意义。因此，对于没有私有实现细节的类，有一种有用的简化表示法。struct 是一种成员默认为公共的类：

```cpp
struct X {
  int m;
  // ...
};
```

意味着

```cpp
class X {
public:
  int m;
  // ...
};
```

structs 主要用于数据结构，其中成员可以取任何值；也就是说，我们无法定义任何有意义的不变式（§8.4.3）。

### 8.4 演化类：Date

让我们通过展示如何——以及为什么——我们可能将一个简单的数据结构演化为一个带有私有实现细节并支持操作的类，来说明支持类的语言设施和使用它们的基本技术。我们使用看似平凡的问题：如何在程序中表示一个日期（例如 1954 年 8 月 14 日）。许多程序中对事务的需求是显而易见的（商业交易、天气数据、日历程序、工作记录、库存管理等）。唯一的问题是我们如何表示它们。

#### 8.4.1 struct 和函数

我们如何表示一个日期？当被问及时，大多数人会回答：“嗯，年份、月份和日期怎么样？”这不是唯一的答案，也不总是最好的答案，但对于我们这里的用途来说已经足够了，所以我们就这么做。我们的第一个尝试是一个简单的 struct。

```cpp
// simple Date (too simple?)
struct Date {
    int y; // year
    int m; // month in year
    int d; // day of month
};
```

```cpp
Date today; // a Date variable (a named object)
```

一个 Date 对象，例如 today，将仅仅是三个 int：

| 日期： |
|---|
| y: 2025 |
| m: 12 |
| d: 24 |

与 Date 相关的任何地方都不依赖于隐藏数据结构的“魔法”——本章中每个版本的 Date 都将是这种情况。

所以，我们现在有了 Dates；我们能用它们做什么？从某种意义上说，我们可以做所有事情，因为我们可以访问 today（以及任何其他 Date）的成员，并随意读取和写入它们。问题是，没有什么是真正方便的。几乎我们想要对 Date 做的任何事情都必须以对这些成员的读取和写入来编写。例如：

```cpp
today.y = 2025; // set today to December 24, 2025
today.m = 24;
today.d = 12;
```

这既乏味又容易出错。你发现错误了吗？凡是乏味的事情都容易出错！有些错误更难发现。那

```cpp
Date y; // set today to December 24, 2025:
y.y = 2000;
y.m = 2;
y.d = 29;
```

2000 年是闰年吗？你确定吗？
我们接下来要做的是提供一些 *辅助函数* 来为我们完成最常见的操作。
这样，我们就不必一遍又一遍地重复相同的代码，也不会一遍又一遍地犯同样的错误、发现同样的错误并修复同样的错误。对于几乎每种类型，初始化和赋值都是最常见的操作之一。对于 *Date*，增加 *Date* 的值是另一个常见操作，因此我们将这些作为辅助函数添加进去。

```cpp
void init_day(Date& dd, int y, int m, int d)
{
    // ... check that (y,m,d) is a valid date. If it is, use it to initialize dd ...
}

void add_day(Date& dd, int n)
{
    // ... increase dd by n days ...
}
```

我们现在可以尝试使用 *Date*：

```cpp
void f()
{
    Date today;
    init_day(today, 12, 24, 2025); // oops! (no day 2025 in year 12)
    add_day(today,1);
}
```

首先，我们注意到这种“操作”的有用性——这里作为辅助函数实现。检查一个日期是否有效足够困难和乏味，以至于如果我们不一次性编写一个检查函数，我们就会偶尔跳过检查并得到有 bug 的程序。每当我们定义一个类型，我们都希望为它提供一些操作。我们想要多少操作以及哪种类型会有所不同。我们如何提供它们（作为函数、成员函数或运算符）也会有所不同，但每当我们决定提供一个类型时，我们都会问自己：“我们希望为这个类型提供哪些操作？”

#### 8.4.2 成员函数和构造函数

我们为 *Date*s 提供了一个初始化函数，它对 *Date*s 的有效性提供了重要的检查。然而，如果我们不使用检查函数，它们就没什么用。例如，假设我们为 *Date* 定义了输出运算符 <<：

```cpp
void f()
{
    Date today;
    // ...
    cout << today << '\n'; // use today
    // ...
    init_day(today,2008,3,30);
    // ...
    Date tomorrow;
    tomorrow.y = today.y;
    tomorrow.m = today.m;
    tomorrow.d = today.d + 1; // add 1 to today

    cout << tomorrow << '\n'; // use tomorrow
}
```

这里，我们“忘记”立即初始化 `today`，而“有人”在我们调用 `init_day()` 之前就使用了它。“另一个人”决定调用 `add_day()` 是浪费时间——或者可能没听说过它——并手动构造了 `tomorrow`。碰巧的是，这是糟糕的代码——非常糟糕的代码。有时，可能大部分时间，它能工作，但小的变化会导致严重的错误。例如，写入未初始化的 `Date` 会产生垃圾输出，而仅仅通过给其成员 `d` 加 `1` 来增加一天是一个定时炸弹：当 `today` 是月份的最后一天时，增加会产生一个无效日期。这种“非常糟糕的代码”最糟糕的方面是，它看起来并不糟糕。

这种思维方式导致了对一个无法被遗忘的初始化函数以及不太可能被忽略的操作的需求。实现这一点的基本工具是 *成员函数*，即在类体内声明为类成员的函数。例如：

```cpp
// simple Date
// guarantee initialization with constructor and provide some notational convenience
struct Date {
    int y, m, d; // year, month, day
    Date(int y, int m, int d); // check for valid date and initialize
    void add_day(int n); // increase the Date by n days
};
```

与其类同名的成员函数是特殊的。它被称为 *构造函数*，并将用于类对象的初始化（“构造”）。忘记初始化一个具有需要参数的构造函数的类的对象是一个错误——会被编译器捕获——并且有一种特殊的便捷语法来进行这样的初始化：

```cpp
Date birthday; // error: birthday not initialized
Date today(12,24,2027); // oops! run-time error
Date last(2005,12,31); // OK (colloquial style)
Date next = {2014,2,14}; // also OK (slightly verbose)
Date Beethoven = Date(1770,12,16); // also OK (verbose style)
```

声明 `birthday` 的尝试失败，因为我们没有指定所需的初始值。声明 `today` 的尝试将通过编译器，但构造函数中的检查代码将在运行时捕获非法日期（12,24,2027 – 第 12 年的第 24 个月没有第 2027 天）。

`last` 的定义提供了初始值——`Date` 构造函数所需的参数——作为变量名后面紧跟的 `{ }` 列表。这是具有需要参数的构造函数的类的变量初始化的最常见样式。我们也可以使用更冗长的样式，即显式创建一个对象（这里是 `Date(1976,12,24)`），然后使用 `=` 初始化语法用它来初始化变量。除非你真的喜欢打字，否则你很快就会厌倦那种做法。




我们现在可以尝试使用新定义的变量：

```
last.add_day(1);
add_day(2); // error: what date?
```

请注意，成员函数 `add_day()` 是针对特定 `Date` 使用点成员访问符号调用的。我们将在 §8.4.4 中展示如何定义成员函数。

在 C++98 中，人们使用圆括号来界定初始化列表，因此你会看到大量如下代码：

```
Date last(2000,12,31); // OK (old style)
```

我们更喜欢使用 `{}` 作为初始化列表，因为它清楚地表明何时进行初始化（构造），而且这种表示法也更加通用。从逻辑上讲，即使是内置类型也有构造函数，因此我们可以写：

```
int x {7}; // OK (initializer list style)
x = int(9);
```

当我们编写可用于内置类型和用户定义类型混合的函数时（第 18 章），使用统一表示法的能力就变得至关重要。

#### 8.4.3 将细节保持私有

我们仍然有一个问题：如果有人忘记使用成员函数 `add_day()` 怎么办？如果有人决定直接修改月份怎么办？毕竟，我们“忘记”提供相应的功能：

```
Date birthday(1960,12,31); // December 31, 1960
birthday.d = 32; // ouch! Invalid date (birthday.d=32 makes birthday invalid)
```

```
Date today (1924,2,3);
today.m = 14; // ouch! Invalid date (today.m=14 makes today invalid)
```

只要我们让 `Date` 的表示对所有人都可访问，总会有人——无论是无意还是故意——把它搞乱；也就是说，有人会做出产生无效值的事情。在这些示例中，我们给 `Date` 赋予了与日历日期不符的值。这种无效对象是定时炸弹；迟早会有人天真地使用无效值，从而导致运行时错误，或者——通常更糟——产生错误的结果。

这些考虑使我们得出结论：`Date` 的表示应对用户不可访问，除非通过我们提供的公共成员函数。以下是初步版本：

```
// simple Date (control access)
class Date {
 int y, m, d; // year, month, day
 public:
 Date(int y, int m, int d); // check for valid date and initialize
 void add_day(int n); // increase the Date by n days
 int month() { return m; }
 int day() { return d; }
 int year() { return y; }
};
```

我们可以这样使用它：

```
Date birthday (1970, 12, 30);      // OK
birthday.m = 14;                   // error: Date::m is private
cout << birthday.month() << "\n";  // we provided a way to read m
```

“有效 Date”的概念是有效值这一思想的一个重要特例。我们努力设计类型，使得值保证是有效的；也就是说，我们隐藏表示，提供只创建有效对象的构造函数，并设计所有成员函数，使其期望有效值，并在返回时只留下有效值。对象的值通常称为其 _状态_，因此有效值的概念通常被称为对象的有效 _状态_。

另一种选择是每次使用对象时都检查其有效性，或者只是希望没有人留下无效值。经验表明，“希望”可能会导致“相当不错”的程序。然而，作为专业人士，生产那些偶尔产生错误结果并偶尔崩溃的“相当不错”的程序，绝非赢得朋友和尊重的方式。我们更喜欢编写可以证明是正确的代码。

定义什么是有效值的规则称为 _不变量_。Date 的不变量（“Date 必须表示过去、现在或未来的某一天”）异常难以精确表述：要记住闰年、公历、时区等。然而，对于 Date 的简单实际用途，我们可以做到。例如，如果我们在分析互联网日志，就不必受公历、儒略历或玛雅历的困扰。如果想不出好的不变量，我们可能只是在处理普通数据。如果是这样，请使用 struct。

#### 8.4.4 定义成员函数

到目前为止，我们一直从接口设计者和用户的角度来看 Date。但迟早，我们必须实现这些成员函数。首先，这里是 Date 的一个子集，重新组织以符合先提供公共接口的常见风格：

```
// simple Date (many people prefer implementation details last)
class Date {
public:
    Date(int y, int m, int d);   // constructor: check for valid date and initialize
    void add_day(int n);         // increase the Date by n days
    int month();                 // ...
private:
    int y, m, d;                 // year, month, day
};
```

许多人将公共接口放在前面，因为大多数人关心的是接口。原则上，用户无需查看实现细节。在现实中，我们通常出于好奇，会快速浏览一下，看看实现是否合理，以及实现者是否使用了我们可以学习的技术。然而，除非我们是实现者，否则我们确实倾向于花更多时间在公共接口上。编译器不关心类函数和数据成员的顺序；它会按你喜欢的任何顺序接受声明。

当在类外部定义成员时，我们需要说明它属于哪个类。我们使用 _类名_::_成员名_ 表示法来实现这一点：

```
Date::Date(int yy, int mm, int dd) // constructor
    :y(yy), m(mm), d(dd) // note: member initializers
{
}

void Date::add_day(int n)
{
    // ...
}

int month() // oops: we forgot Date::
{
    return m; // not the member function, can't access m
}
```

y(yy)、m(mm)、d(dd) 表示法称为（成员）初始化列表。我们使用此类列表来显式初始化成员。我们本可以写

```
Date::Date(int yy, int mm, int dd) // constructor
{
    y = yy;
    m = mm;
    d = dd;
}
```

然而，原则上，我们会先对成员进行默认初始化，然后再给它们赋值。这样还会打开在成员被初始化之前意外使用它的可能性。y(yy)、m(mm)、d(dd) 表示法更直接地表达了我们的意图。这种区别与以下两者之间的区别完全相同：

```
int x; // first define the variable x
    // ...

    x = 2; // later assign to x

and

int x = 2; // define and immediately initialize with 2
```

我们也可以直接在类定义中定义成员函数：

```
class Date {
public:
    Date(int yy, int mm, int dd)
        :y(yy), m(mm), d(dd)
    {
    }

    void add_day(int n)
    {
        // ...
    }
}
```

```
int month() { return m; }

// ...
private:
int y, m, d; // year, month, day
};
```

我们首先注意到，类声明变得更大且“更混乱”。在这个示例中，构造函数和 `add_day()` 的代码各可能有十几行。这使得类声明大了好几倍，并且在实现细节中更难找到接口。因此，我们不在类声明中定义大型函数。

不过，请看 `month()` 的定义。它很简单，比将 `Date::month()` 放在类声明外的版本更短。对于这种简短、简单的函数，我们可以考虑直接在类声明中编写定义。

请注意，`month()` 可以引用 `m`，尽管 `m` 定义在 `month()` 之后（下方）。成员可以引用其类的函数或数据成员，而与该其他成员在类中的声明位置无关。在类的有限作用域内，名称必须在使用之前声明这一规则被放宽了。

在类定义中编写成员函数定义有三个效果：

- 该函数将是 `inline`；也就是说，编译器会尝试在每个调用点为函数生成代码，而不是使用函数调用指令来调用公共代码。对于几乎不做任何事情但使用频繁的函数（如 `month()`），这可能是一个显著的性能优势。
- 每当我们修改内联函数的函数体时，该类的所有使用都必须重新编译。如果函数体在类声明之外，只有在类声明本身更改时才需要重新编译用户。函数体更改时不重新编译，在大型程序中这是一个巨大的优势。
- 类定义变得更大。因此，在成员函数定义中查找成员可能更困难。

显而易见的经验法则是：除非你知道需要通过内联微小函数来获得性能提升，否则不要将成员函数体放在类声明中。大型函数（例如五行或更多代码）不受内联的好处，并使类声明更难阅读。我们很少内联包含一两个以上表达式的函数。

**试试这个**

运行目前为止 `Date` 版本的一些示例用例。为此，我们需要 `Date` 的输出运算符。`PPP_support` 中有一个，但目前请使用：

```cpp
ostream& operator<<(ostream& os, Date d)
{
    return os << d.year() << '<' << d.month() << '<' << d.day();
}
```

第 9 章解释了它为什么以及如何工作。




#### 8.4.5 引用当前对象

Consider a simple use of the Date class so far:

```cpp
class Date {
    // ...
    int month() { return m; }
    // ...
private:
    int y, m, d; // year, month, day
};

void f(Date d1, Date d2)
{
    cout << d1.month() << ' ' << d2.month() << '\n';
}
```

How does Date::month() know to return the value of d1.m in the first call and d2.m in the second? Look again at Date::month(): its declaration specifies no function argument! How does Date::month() know for which object it was called? A class member function, such as Date::month(), has an implicit argument which it uses to identify the object for which it is called. So in the first call, m correctly refers to d1.m and in the second call it refers to d2.m. See §15.8 for more uses of this implicit argument.

#### 8.4.6 报告错误

What do we do when we find an invalid date? Where in the code do we look for invalid dates? From §4.6, we know that the answer to the first question is “Throw an exception,” and the obvious place to look is where we first construct a Date. If we don’t create invalid Dates and also write our member functions correctly, we will never have a Date with an invalid value. So, we’ll prevent users from ever creating a Date with an invalid state:

```cpp
// simple Date (prevent invalid dates)
class Date {
public:
    class Invalid {}; // to be used as exception
    Date(int y, int m, int d); // check for valid date and initialize
    // ...
    bool is_valid(); // return true if date is valid
private:
    int y, m, d; // year, month, day
};
```

We put the testing of validity into a separate is_valid() function because checking for validity is logically distinct from initialization and because we might want to have several constructors. As you can see, we can have private functions as well as private data:

```cpp
Date::Date(int yy, int mm, int dd)
    : y{yy}, m{mm}, d{dd}    // initialize data members
{
    if (!is_valid())        // check for validity
        throw Invalid{};
}
```

```cpp
bool Date::is_valid()       // return true if date is valid
{
    return 0<m && m<13;     // very incomplete check
}
```

Given that definition of Date, we can write

```cpp
void f(int x, int y)
try {
    Date dxy {2024,x,y};
    cout << --dxy << '\n';
    dxy.add_day(2);
}
catch(Invalid) {
    error("Invalid date");    // error() defined in §4.6.3
}
```

We know that << and add_day() will have a valid Date on which to operate.

Before completing the evolution of our Date class (§8.7), we take a detour to describe a couple of general language facilities that we need to do that well: enumerations and operator overloading.

### 8.5 枚举

An enum (an enumeration) is a very simple user-defined type, specifying its set of values (its enumerators) as symbolic constants. For example:

```cpp
enum class Month {
    jan, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};
```

The “body” of an enumeration is simply a list of its enumerators. The class in enum class means that the enumerators are in the scope of the enumeration. That is, to refer to jan, we have to say Month::jan.

You can give a specific representation value for an enumerator, as we did for jan here, or leave it to the compiler to pick a suitable value. If you leave it to the compiler to pick, it’ll give each enumerator the value of the previous enumerator plus one. Thus, our definition of Month gave the months consecutive values starting with 1. We could equally have written

```cpp
enum class Month {
    jan, feb=2, mar=3, apr=4, may=5, jun=6, jul=7, aug=8, sep=9, oct=10, nov=11, dec=12
};
```

However, that’s tedious and opens the opportunity for errors. It is better to let the compiler do simple, repetitive “mechanical” things. The compiler is better at such tasks than we are, and it doesn’t get bored.

If we don’t initialize the first enumerator, the count starts with 0. For example:

```cpp
enum class Day {
    monday, tuesday, wednesday, thursday, friday, saturday, sunday
};
```

Here monday is represented as 0 and sunday is represented as 6. Starting with 0 is often a good choice.

We can use our Month like this:

```cpp
Month m1 = Month::feb;
Month m2 = feb;        // error: feb is not in scope
Month m3 = 7;          // error: can't assign an int to a Month
Month m4 = Month(7);   // OK: explicit conversion
Month m5(7);           // OK: explicit initialization
int x1 = m1;           // error: can't assign a Month to an int
int x2 = int(m1);      // error: narrowing conversion
int x3 = to_int(m1);   // OK: convert Month to int; see below
```

Month is a separate type from its “underlying type” int. Every Month has an equivalent integer value, but most ints do not have a Month equivalent. For example, we really do want this initialization to fail:

```cpp
Month bad = 9999;      // error: can't convert an int to a Month
```

The explicit(Month) constructor is unchecked so use it only when you are certain that the value to be converted really fits your idea of a Month. We cannot define a constructor for an enumeration to check initializer values, but it is trivial to write a simple checking function:

```cpp
Month int_to_month(int x) // checked conversion
{
    if (x<to_int(Month::jan) || to_int(Month::dec)<x)
        error("bad month");
    return Month(x);
}
```

We use the to_int(Month::jan) notation to get the int representation of Month::jan. For example:

```cpp
void f(int m)
{
    Month mm = int_to_month(m);
    // ...
}
```

The ways of converting a Month to its underlying type int are a bit messy, so in PPP_support, we define a function to do it:

```cpp
int to_int(Month m)
{
    return static_cast<int>(m);
}
```

What do we use enumerations for? Basically, an enumeration is useful whenever we need a set of related named integer constants. That happens all the time when we try to represent sets of alternatives (up, down, yes, no, maybe; on, off; n, ne, e, se, s, sw, w, nw) or distinctive values (red, blue, green, yellow, maroon, crimson, black).

#### 8.5.1 “普通”枚举

In addition to the enum classes, also known as scoped enumerations, there are “plain” enumerations that differ from scoped enumerations by implicitly “exporting” their enumerators to the scope of the enumeration and allowing implicit conversions to int. For example:

```cpp
enum Month {
    // note: no “class”
    jan, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};
```

```cpp
Month m1 = feb;        // OK: feb in scope
Month m2 = Month::feb; // also OK
Month m3 = 7;          // error: can’t assign an int to a Month
Month m4 = Month(7);   // OK: explicit conversion
```

```cpp
int x1 = m1;           // OK: we can assign a Month to an int
```

Obviously, “plain” enums are less strict than enum classes. Their enumerators can “pollute” the scope in which their enumerator is defined. That can be a convenience, but it occasionally leads to surprises. For example, if you try to use this Month together with the iostream formatting mechanisms (§9.10.1), you will find that dec for December clashes with dec for decimal.

Similarly, having an enumeration value convert to int can be a convenience by saving us from being explicit when we want a conversion to int. However, when we don’t want such implicit conversion, it can lead to surprises and errors. For example:

```cpp
void bad_code(Month m)
{
    if (m==17)             // huh: 17th month?
        do_something();    // huh: compare month to Monday?
    if (m==monday)
        do_something_else();
}
```

If Month is an enum class, neither condition will compile. If Month is a plain enum and monday is an enumerator of a “plain” enum, rather than an enum class, both comparisons will succeed, most likely with undesirable results.

Prefer the simpler and safer enum classes to “plain” enums, but expect to find “plain” enums in older code: enum classes were new in C++11.





### 8.6 运算符重载

你可以为类或枚举操作数定义几乎所有 C++ 运算符。这通常被称为 *运算符重载*。当我们希望为自己设计的类型提供常规表示法时，我们会使用它。例如，我们可以为我们的 *Month* 类型提供一个递增运算符：

```
enum class Month {
jan=1, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};
```

```
Month operator++(Month& m) // prefix increment operator
{
m = (m==Month::dec) ? Month::jan : Month(to_int(m)+1); // "wrap around"
return m;
}
```

`? :` 构造是一种“算术 if”：如果 `m==Dec`，则 `m` 变为 Jan，否则为 `Month(to_int(m)+1)`。这是一种相当优雅的方式，用来表达月份在 12 月之后会“循环”的事实。现在可以这样使用 Month 类型：

- Month m = Month::oct;
- ++m; // m 变为 nov
- ++m; // m 变为 dec
- +++m; // m 变为 jan（“循环”）

你可能不认为递增 Month 足够常见，值得定义一个特殊运算符。也许确实如此，但输出运算符呢？我们可以这样定义一个：

```
vector<string> month_tbl = {"Not a month", "January", "February", "March", /* ... */ };
```

```
ostream& operator<<(ostream& os, Month m)
{
return os << month_tbl[to_int(m)];
}
```

我们给 Month::jan 赋予了常规整数值 1，因此 month_tbl[0] 不代表一个月份。现在，我们可以通过更改 month_tbl 来控制月份在输出时的显示方式。例如，我们可以将 month_tbl[to_int(Month::mar)] 设置为 "marzo" 或该月份的其他合适名称；参见 §9.9.3。

我们可以为自己的类型定义 C++ 提供的几乎任何运算符，但只能是现有的运算符，例如 +、-、/、%、[]、()、->、&、<、<=、> 和 >=。我们不能定义自己的运算符；我们可能希望在程序中使用 ** 或 @ 作为运算符，但 C++ 不允许。我们只能使用运算符的常规操作数个数来定义运算符。例如，我们可以定义一元 -，但不能定义一元 <=（小于等于），也可以定义二元 +，但不能定义二元 !（非）。基本上，该语言允许我们为自己定义的类型使用现有语法，但不允许扩展该语法。

重载运算符必须至少有一个用户定义的类型作为操作数：

```
int operator+(int,int); // error: you can’t overload built-in +
Vector operator+(const Vector&, const Vector&); // OK
Vector operator+=(const Vector&, int); // OK
```

一般来说，除非你确定为某个类型定义运算符能对代码产生重大积极影响，否则最好不要这样做。此外，只应使用运算符的常规含义来定义运算符：+ 应该表示加法，二元 * 表示乘法，[] 表示访问，() 表示调用，等等。这只是建议，而不是语言规则，但这是很好的建议：运算符的常规用法，例如 + 表示加法，可以显著帮助我们理解程序。毕竟，这种用法是数百年来数学符号经验的结果。相反，晦涩的运算符和运算符的非常规用法可能会造成显著的干扰，并成为错误的来源。我们不会详细阐述这一点。相反，在接下来的章节中，我们将仅在我们认为合适的少数几个地方使用运算符重载。

请注意，最有趣的重载运算符并不是人们常认为的 +、-、* 和 /，而是 =（赋值）、==（相等）、<（小于）、->（解引用）、[]（下标）和 ()（调用）。

```
TRY THIS
Write, compile, and run a small example using ++ and << for Month.
```

### 8.7 类接口

我们一直主张，类的公共接口和实现部分应该分开。只要我们为仅仅是数据集合的类型保留使用 struct 的可能性，很少有专业人士会不同意。但是，我们如何设计一个好的接口？什么区分了良好的公共接口和一团糟？这个问题的一部分答案只能通过示例来给出，但有一些我们可以列出的一般原则，并且在 C++ 中得到了一定的支持：

- 保持接口完整。
- 保持接口最小。
- 提供构造函数。
- 支持复制（或禁止它）（参见 §12.4.1）。
- 使用类型提供良好的参数检查。
- 识别非修改成员函数（参见 §8.7.4）。
- 在析构函数中释放所有资源（参见 §15.5）。

另请参见 §4.5（如何检测和报告运行时错误）。

前两个原则可以合并为

- 保持接口尽可能小，但不能更小。

我们希望接口尽可能小，因为小的接口易于学习和记忆，实现者也不会浪费大量时间去实现不必要且很少使用的功能。小的接口还意味着，当出现问题时，只需检查少数几个函数就能找到问题。平均而言，类的公共成员函数越多，找到 bug 就越困难。但当然，我们希望接口是完整的；否则，它将毫无用处。我们无法使用一个不允许我们完成所有真正需要的操作的接口。对于最小集之外的操作，请使用“辅助函数”（§8.7.5）。

让我们来看看其他一些——不那么抽象且更直接支持的——理想。

#### 8.7.1 参数类型

当我们在 §8.4.3 中为 `Date` 定义构造函数时，我们使用了三个 `int` 作为参数。这引起了一些问题：

```
Date d1 (4,5,2005); // oops: year 4, day 2005
Date d2 (2005,4,5); // April 5 or May 4?
```

第一个问题（月份中的非法日期）可以通过构造函数中的测试轻松解决。第二个问题仅仅是书写月份和月内日期的惯例不同；例如，4/5 在美国是 4 月 5 日，在英国是 5 月 4 日。我们无法通过计算来解决这个问题，因此必须采取其他措施。明显的解决方案是使用 `Month` 类型：

```
enum class Month {
    jan=1, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};
```

```
// simple Date (use Month type)
class Date {
public:
    Date(int y, Month m, int d); // check for valid date and initialize
    // ...
private:
    int y; // year
    Month m;
    int d; // day
};
```

当我们使用 `Month` 类型时，如果交换了月份和日期，编译器会捕获我们。并且，将枚举用作 `Month` 类型还为我们提供了可用的符号名称。通常，读写符号名称比玩弄数字更容易，因此也更不容易出错：

```
Date d1 (1998, 4, 3); // error: 2nd argument not a Month
Date d2 (1998, 4, Month::mar); // error: 2nd argument not a Month
Date d3 (4, Month::mar, 1998); // oops: run-time error: day 1998
Date d4 (Month::mar, 4, 1998); // error: 2nd argument not a Month
Date d5 (1998, Month::mar, 30); // OK
```

这解决了大多数“意外”。请注意，使用枚举名称限定枚举项 `mar`：`Month::mar`。我们不说 `Month::mar` 是因为 `Month` 不是对象（它是类型），而 `mar` 不是数据成员（它是枚举项——一个符号常量）。在类、枚举或命名空间名称后使用 `::`（§7.6.1），在对象名称后使用 .（点）。

当我们有选择时，我们会在编译时而不是运行时捕获错误。我们更希望编译器找到错误，而不是让我们尝试弄清楚代码中问题出在哪里。重要的是，在编译时捕获的错误不需要我们编写测试和错误处理代码。在编译时捕获错误可以使代码更简单、更快。

这样想的话，我们也能捕获月内日期和年份的交换吗？可以，但解决方案不像 `Month` 那样简单或优雅：毕竟，曾经有过公元 4 年，你可能希望表示它。即使我们将自己限制在现代，相关年份可能也太多，无法全部列在枚举中。

可能我们能做的最好的（在不了解 `Date` 预期用途的情况下）是一个最小的 `Year` 类型：

```
struct Year {
    int y;
};
```

```
class Date {
public:
    Date(Year y, Month m, int d);     // check for valid date and initialize
    // ...
private:
    Year y;
    Month m;
    int d;    // day
};
```

现在我们得到

```
Date dx1 {Year{1998}, 4, 3};    // error: 2nd argument not a Month
Date dx2 {Year{1998}, 4, Month::mar};    // error: 2nd argument not a Month
Date dx3 {4, Month::mar, Year{1998}};    // error: 1st argument not a Month
Date ddc {Month::mar, 4, Year{1998}};    // error: 2nd argument not a Month
Date did {Year{1998}, Month::mar, 30};    // OK
Date ddd {Year{4}, Month::mar, 1998};    // run-time error: Year::Invalid
```

我们可以修改 `Year` 来检查不太可能的年份，但额外的工作值得吗？当然，这取决于你使用 `Date` 解决的问题类型所受的约束。

编程时，我们总是要问自己，对于给定的应用程序，什么是足够好的。我们通常没有奢侈地在已经找到一个足够好的解决方案后，永远地搜索完美的解决方案。再搜索下去，我们甚至可能会想出一些过于复杂、比简单的早期解决方案更糟糕的东西。这就是“最好是好的敌人”（伏尔泰）这句话的一个含义。

#### 8.7.2 复制

我们总是需要创建对象；也就是说，我们必须始终考虑初始化和构造函数。可以说，它们是类中最重要的成员：编写它们时，你必须决定初始化对象需要什么，以及值有效意味着什么（不变量是什么？）。仅仅思考初始化就会帮助你避免错误。

接下来要考虑的通常是：我们可以复制对象吗？如果可以，如何复制它们？

对于 `Date` 或 `Month`，答案是我们显然希望复制该类型的对象，并且 `copy` 的含义是平凡的：只需复制所有成员。实际上，这是默认情况。因此，只要你不说其他内容，编译器就会正是这样做。例如，如果你将 `Date` 作为初始化器或赋值的右侧进行复制，则会复制其所有成员：

```
Date holiday {Year{1978}, Month::jul, 4};    // initialization
Date d2 = holiday;
Date d3 = Date{Year{1978}, Month::jul, 4};
```


holiday = Date{Year(1978), Month::dec, 24}; // assignment
d3 = holiday;

这一切都将按预期工作。Date{Year(1978), Month::dec, 24} 表示法会创建合适的无名 Date 对象，随后你可以适当地使用它。例如：

```cpp
cout << Date{Year(1978), Month::dec, 24};
```

这是使用构造函数，其行为很像类类型的字面量。它常常作为先定义变量或 const 然后再使用一次的便捷替代方案。

如果我们不想要复制的默认含义怎么办？我们可以定义自己的（§17.4），或者删除拷贝构造函数和拷贝赋值运算符（§12.4.1）。

#### 8.7.3 默认构造函数

未初始化的变量可能是错误的严重来源。为应对这一问题，我们有构造函数的概念，以保证类的每个对象都被初始化。例如，我们声明了构造函数 Date::Date(int,Month,int) 以确保每个 Date 都被正确初始化。对于 Date 来说，这意味着程序员必须提供正确类型的三个参数。例如：

```cpp
Date d0; // error: no initializer
Date d1 {}; // error: empty initializer
Date d2 {Year(1998)}; // error: too few arguments
Date d3 {Year(1),2,3,4}; // error: too many arguments
Date d4 {Year(1), "jan", 2}; // error: wrong argument type
Date d5 {Year(1),Month::jan,2}; // OK: use the three-argument constructor
Date d6 {d5}; // OK: use the copy constructor
```

请注意，尽管我们为 Date 定义了构造函数，我们仍然可以复制 Date。

许多类都有良好的默认值概念；也就是说，对于“如果我没有提供初始化器，它应该有什么值？”这个问题有一个显而易见的答案。例如：

```cpp
string s1; // default value: the empty string ""
vector<string> v1; // default value: the empty vector; no elements
```

这看起来合理。它甚至像注释所指示的那样工作。这是通过为 vector 和 string 各提供一个默认构造函数来实现的，该构造函数隐式地提供所需的初始化。可以不带参数调用的构造函数称为默认构造函数。

使用默认构造函数不仅仅是外观问题。试想一下，如果我们可以拥有未初始化的 string 或 vector，可能会出现什么错误：

```cpp
string s; // imagine that s could be uninitialized
for (int i = 0; i<s.size(); ++i) // oops: loop an undefined number of times
s[i] = toupper(s[i]); // oops: read and write a random memory location
```

```cpp
vector<string> v; // imagine that v could be uninitialized
v.push_back("bad"); // oops: write to random address
```

如果 `s` 和 `v` 的值真的是未定义的，`s` 和 `v` 将不知道它们包含多少个元素，或者（使用常见的实现技术；参见第 17 章）这些元素应该存储在哪里。结果将是使用随机地址——这可能导致最严重的错误。基本上，没有构造函数，我们就无法建立不变式——我们就无法确保这些变量中的值是有效的（§8.4.3）。我们必须坚持这样的变量被初始化。我们可以坚持要求一个初始化器，然后写：

```cpp
string s2 = "";
vector<string> v2 {};
```

这并不特别美观，而且有点啰嗦。然而，“空”是 `string` 和 `vector` 的一个合理且有用的默认值，因此标准库提供了它。

然而，对于许多类型，找到一个表示默认值的合理表示法并不容易。对于许多类型，最好定义一个构造函数，为没有显式初始化器的对象创建赋予意义。

日期没有明显的默认值。这就是迄今为止我们没有为 `Date` 定义默认构造函数的原因，但让我们提供一个（只是为了展示我们可以）。我们必须选择一个默认日期。21 世纪的第一个日期可能是一个合理的选择：

```cpp
class Date {
public:
    Date() :y{Year(2001)}, m{Month::jan}, d{1} // default constructor (takes no arguments)
    { ... }
    // ...
}
```

现在我们可以写：

```cpp
Date d; // d = {Year(2001),Month::jan,1}
```

与其在构造函数中放置成员的默认值，不如将它们放在成员本身上：

```cpp
class Date {
public:
    // ...
    Date() {}
    Date(Year y, Month m, int d);
    Date(Year y); // January 1 of year y
    // ...
    bool is_valid();
private:
    Year y {2001};
    Month m {Month::jan};
    int d = 1;
};
```

这样，默认值对每个构造函数都可用。例如：

```cpp
Date::Date(Year yy)     // January 1 of year y
    : y{yy}
{
}
```

因为 Date(int) 没有显式初始化月份（m）或日期（d），所以指定的初始化器（Month::jan 和 1）会被隐式使用。因为我们对 Date::y 的值没有施加任何约束，所以不需要调用 is_valid()。

对于类型 T，T{} 是默认构造函数定义的默认值表示法，因此我们可以写

```cpp
string s1;              // default value: the empty string ""
vector<string> v1;      // default value: the empty vector; no elements
```

然而，在初始化中，我们更喜欢口语化的写法

```cpp
string s1;              // default value: the empty string ""
vector<string> v1 = vector<string>();  // default value: the empty vector; no elements
```

对于内置类型，如 int 和 double，默认构造函数表示法意味着 0，因此 int() 是表示 0 的一种复杂方式，double() 是表示 0.0 的一种冗长方式。然而，{} 可以用于缩短变量的初始化：

```cpp
void test()
{
    double x0;          // uninitialized; don't do that
    double x1 = 0;      // initialize to 0
    double x2 = 0;      // initialize to 0
    double x3 {};       // initialize to 0
}
```

#### 8.7.4 const 成员函数

有些变量是用来更改的——这就是我们称它们为“变量”的原因——但有些不是；也就是说，我们有代表不可变值的“变量”。那些，我们通常称之为常量变量（sic）、常量或简称 const。考虑：

```cpp
Date d;
const Date start_of_term;     // OK

int a = d.day();              // OK
int b = start_of_term.day();  // should be OK (why?), but isn't

d.add_day(3);                 // OK
start_of_term.add_day(3);     // error
```

在这里，d 是可变的，但 start_of_term 是 const。更改 start_of_term 的值是不可接受的。到目前为止，一切都好，但那么为什么使用 day() 读取 start_of_term 的日期是可以的呢？就目前的 Date 定义而言，start_of_term.day() 是一个错误，因为编译器不知道 day() 不会更改其 Date。我们从未告诉过它，因此编译器假设 day() 可能会修改其 Date，就像 add_day() 所做的那样，并报告错误。

我们通过将类上的操作分类为修改和非修改来处理这个问题。这是一个基本的区别，有助于我们理解类。它也有实际重要性：不修改对象的操作可以在 const 对象上调用。例如：

```cpp
class Date {
public:
    // ...
    int day() const;     // const member: can't modify the object
    Month month() const; // const member: can't modify the object
    Year year() const;   // const member: can't modify the object

    void add_day(int n); // non-const member: can modify the object
    void add_month(int n); // non-const member: can modify the object
    void add_year(int n); // non-const member: can modify the object

private:
    Year y;
    Month m;
    int d;     // day of month
};
```

```cpp
Date d (2000, Month::jan, 20);
const Date cd (2001, Month::feb, 21);
cout << d.day() << " -- " << cd.day() << "\n"; // OK
d.add_day(1);     // OK
cd.add_day(1);    // error: cd is a const
```

我们在成员函数声明的参数列表后面使用 const 来指示该成员函数可以在 const 对象上调用。一旦我们将成员函数声明为 const，编译器就会要求我们遵守不修改对象的承诺。例如：

```cpp
int Date::day() const
{
    ++d;    // error: attempt to change object from const member function
    return d;
}
```

当然，我们不会故意以这种方式“作弊”。然而，编译器通过防止意外违规来帮助类实现者。

#### 8.7.5 成员函数和辅助函数

当我们将接口设计为最小（尽管完整）时，我们必须省略许多仅仅有用的操作。一个可以作为独立函数（即非成员函数）简单、优雅且高效地实现的函数应该在类之外实现。这样，该函数中的错误就不能直接损坏类对象中的数据。不访问表示很重要，因为常见的调试技术是“抓捕常见嫌疑人”；也就是说，当类出问题时，我们首先查看函数


直接访问表示：其中之一几乎肯定做到了。如果有十几个这样的函数，我们会比有 50 个时高兴得多。

Date 类有五十个函数！你一定会怀疑我们是否在开玩笑。我们没有：几年前我调查了若干商用 Date 库，发现它们充满了像 next_Sunday()、next_workday() 这样的成员函数。对于一个为用户便利而非易于理解、实现和维护而设计的类来说，五十个并非不合理的数量。

还要注意，如果表示发生变化，只有直接访问表示的函数才需要重写。这是保持接口最小化的另一个强有力的实际理由。在我们的 Date 示例中，我们可能会决定，一个表示自 1900 年 1 月 1 日以来天数的整数，比 (year,month,day) 对我们的用户来说是一个更好的表示。只有成员函数需要更改。

以下是一些辅助函数的示例：

```
Date next_Sunday(const Date& d)
{
    // access d using d.day(), d.month(), and d.year()
    // make new Date to return
}

Date next_weekday(const Date& d) { /* ... */ }

bool leap_year(int y) { /* ... */ }

bool operator==(const Date& a, const Date& b)
{
    return a.year()==b.year()
        && a.month()==b.month()
        && a.day()==b.day();
}

bool operator!=(const Date& a, const Date& b)
{
    return !(a==b);
}
```

辅助函数也被称为便利函数、辅助函数和许多其他名称。这些函数与其他非成员函数之间的区别是逻辑上的；也就是说，“辅助函数”是一个设计概念，而不是编程语言概念。辅助函数通常接受它们所辅助的类的参数。不过，也有例外：请注意 leap_year()。通常，我们使用命名空间来标识一组辅助函数；参见 §7.6：

```
namespace Chrono {
    enum class Month { /* ... */ };
    class Date { /* ... */ };
    bool is_date(int y, Month m, int d);    // true for valid date
}
```

```
Date next_Sunday(const Date& d) { /* ... */ }
Date next_weekday(const Date& d) { /* ... */ }

bool leap_year(int y) { /* ... */ }    // see exercise 10
bool operator==(const Date& a, const Date& b) { /* ... */ }

// ...
}
```

请注意 == 和 != 函数。它们是典型的辅助函数。对于许多类，== 和 != 显然有意义，但由于它们并非对所有类都有意义，编译器无法像编写复制构造函数和复制赋值运算符那样为你编写它们。

还要注意，我们引入了一个辅助函数 is_date()。该函数取代了 Date::is_valid()。该函数取代 Date::is_valid() 是因为检查日期是否有效在很大程度上与 Date 的表示无关。例如，我们不需要知道 Date 对象是如何表示的，就能知道 "January 30, 2028" 是有效日期，而 "February 30, 2028" 不是。日期仍然可能有一些依赖于表示的方面（例如，我们能否表示 "October 14, 1066"），但（如果需要）Date 的构造函数可以处理这个问题。

#### 8.7.6 ISO 标准

我们的 Date 并不糟糕，但远不如 ISO C++ 标准库中处理时间、日期和时区的设施那么复杂。然而，现在你已经了解了标准库 chrono 组件（§20.4）中使用的大多数语言设施和设计技术，其中与我们的 Date 等价的称为 year_month_day。使用它，你可以写出

```
auto birthday = December/16/1770; // year_month_day(year){1770,December}{16}
```

Date 是那些作为练习构建很有用，但之后重要的是丢弃的类型之一：标准库的版本不仅设计更好；重要的是，它也是由专家实现、有详尽文档、经过广泛测试，并被数百万程序员熟知的。其他此类带有标准库版本的有用“练习类”是 string 和 vector。我们将在第 15 章、第 19 章、第 20 章和第 21 章中访问更多标准库内容。

## 练习

按上述描述编写 Day、Month 及其关联函数。使用默认构造函数、is_valid()、Month、Year 等完成 Date 的最终版本。定义一个名为 today 的 Date，初始化为 2020 年 2 月 2 日。然后，定义一个名为 tomorrow 的 Date，通过将 today 复制到它并使用 add_day() 将其天数增加一来赋值。最后，使用如 §9.6 和 §9.7 中定义的 << 输出 today 和 tomorrow。

你对有效日期的检查 is_valid() 可以非常简单。可以随意忽略闰年。但是，不要接受不在 [1,12] 范围内的月份或不在 [1,31] 范围内的日期。用至少一个无效日期（例如，2004, 13, -5）测试每个版本。

## 复习

- [1] 章中描述的类的两个部分是什么？
- [2] 类中的接口和实现有什么区别？
- [3] §8.4.1 中的 `struct Date` 有哪些局限性和问题？
- [4] 为什么为 `Date` 类型使用构造函数而不是 `init_day()` 函数？
- [5] 什么是不变量？举出例子。
- [6] 函数何时应放在类定义中，何时应定义在类外部？为什么？
- [7] 什么是默认构造函数，何时需要它？
- [8] 什么是默认成员初始化器？
- [9] 程序中何时应使用运算符重载？列出你可能希望重载的运算符（每个附带理由）。在 C++ 中哪些可以定义？
- [10] 为什么类的公共接口应尽可能小？
- [11] 向成员函数添加 `const` 有什么作用？
- [12] 为什么“辅助函数”最好放在类定义之外？
- [13] `enum class` 与“普通” `enum` 有何不同？

## 术语

| 内置类型 | 枚举值 | 表示 | 类 |
| :--- | :--- | :--- | :--- |
| 辅助函数 | 结构体 | const | 实现 |
| 结构 | 构造函数 | 类内初始化器 | 用户定义类型 |
| 析构函数 | 内联 | 有效状态 | 枚举 |
| 接口 | 枚举 | 不变量 | enum class |
| 运算符重载 | 默认成员初始化器 | | |

## 练习

- [1] 列出 §8.1 中现实世界对象示例（例如，烤面包机）的合理操作。
- [2] 设计并实现一个 `Name_pairs` 类，用于保存 (name,age) 对，其中 `name` 是 `string`，`age` 是 `double`。将其表示为一个 `vector<string>`（名为 `names`）和一个 `vector<double>`（名为 `age`）成员。提供一个输入操作 `read_names()`，用于读取一系列 `names`。提供一个 `read_ages()` 操作，为每个 `name` 提示用户输入年龄。提供一个 `print()` 操作，按 `name` 向量确定的顺序打印出 (`name[i]`、`age[i]`) 对（每行一个）。提供一个 `sort()` 操作，按字母顺序对 `name` 向量进行排序，并重新组织 `age` 向量以匹配。将所有“操作”实现为成员函数。测试该类（当然：早期且经常测试）。
- [3] 用一个（全局）`operator <<` 替换 `Name_pair::print()`，并为 `Name_pairs` 定义 `==` 和 `!=`。
- [4] 再次做上一个练习，但使用 `Name_pair` 类实现 `Name_pairs`。
- [5] 本练习和接下来的几个练习要求你设计并实现一个 `Book` 类，例如你可以想象作为图书馆软件的一部分。类 `Book` 应该有 ISBN、标题、作者和版权日期的成员。还要存储书籍是否被借出的数据。创建返回这些数据值的函数。创建借入和借出书籍的函数。对输入到 Book 中的数据进行简单验证；例如，仅接受 n-n-n-x 形式的 ISBN，其中 n 是整数，x 是数字或字母。将 ISBN 存储为 string。
- [6] 为 Book 类添加运算符。让 == 运算符检查两本书的 ISBN 号是否相同。让 <= 也比较 ISBN 号。让 < 运算符在单独的行上打印标题、作者和 ISBN。
- [7] 为 Book 类创建一个名为 Genre 的枚举类型。类型为 fiction、nonfiction、periodical、biography 和 children。给每本书一个 Genre，并对 Book 构造函数和成员函数做出适当更改。
- [8] 为图书馆创建一个 Patron 类。该类将有用户姓名、图书馆卡号和图书馆费用（如果欠费）。提供访问这些数据的函数，以及设置用户费用的函数。提供一个辅助函数，根据用户是否欠费返回布尔值（bool）。
- [9] 创建一个 Library 类。包括 Books 和 Patrons 的向量。包括一个名为 Transaction 的结构体，用于记录书籍借出时间。让它包括一本书、一位 Patron 和一个 Date。创建一个 Transactions 向量，以记录哪些书被借出。创建向图书馆添加书籍、向图书馆添加读者和借出书籍的函数。每当用户借出一本书时，让图书馆确保用户和书都在图书馆中。如果不在，报告错误。然后检查以确保用户没有欠费。如果用户欠费，报告错误。如果没有，创建一个 Transaction，并将其放入 Transactions 向量中。还要编写一个函数，返回一个包含所有欠费 Patron 姓名的向量。
- [10] 实现 leap_year(int)。
- [11] 为 Date 类设计并实现一组有用的辅助函数，例如 next_workday()（假设任何不是星期六或星期日的一天都是工作日）和 week_of_year()（假设第 1 周是包含 1 月 1 日的那一周，且一周的第一天是星期日）。
- [12] 将 Date 的表示更改为自 1970 年 1 月 1 日以来的天数（称为第 0 天），表示为 long int（即可以容纳比普通 int 更大整数的 int），并重新实现 §8.4.2 中的 Date 成员函数。确保拒绝我们无法以这种方式表示范围之外的日期（可以随意拒绝第 0 天之前的日期，即没有负天数）。
- [13] 设计并实现一个有理数类 Rational。有理数有两部分：分子和分母，例如 5/6（五分之六，也称为约等于 .833333）。如果需要，请查阅定义。提供赋值、加法、减法、乘法、除法和相等运算符。还提供转换为 double 的功能。人们为什么想要使用 Rational 类？
- [14] 设计并实现一个 Money 类，用于涉及美元和美分的计算，其中算术必须使用 4/5 舍入规则（.5 美分进位，小于 .5 的舍去）精确到最后一美分。将货币金额表示为 long int 中的美分数，但以美元和美分输入和输出，例如，$1,234.50。不必担心无法放入 long int 的金额。
- [15] 通过添加货币（作为构造函数参数）来完善 Money 类。只要浮点初始值可以精确表示为 long int，就接受它。不要接受非法操作。例如，Money+Money 没有意义，且 USD1.23+DKK5.00



只有在您提供定义美元（USD）与丹麦克朗（DKK）之间转换系数的转换表时，才有意义。

- [16] 定义一个输入运算符（>>），用于读取带有货币面额的金额（如 USD1.23 和 DKK5.00）到 Money 变量中。同时定义相应的输出运算符（<<）。

- [17] 举一个计算示例，其中 Rational 给出的数学结果比 Money 更好。

- [18] 举一个计算示例，其中 Rational 给出的数学结果比 double 更好。

## 后记

用户定义的类型有很多要讲的，远比我们在这里介绍的多。用户定义的类型，尤其是类，是 C++ 的核心，也是许多最有效的设计技术的关键。本书其余大部分内容都是关于类的设计和使用。类——或一组类——是我们在代码中表示概念的机制。在这里，我们主要介绍了类的语言技术方面；在其他地方，我们关注如何优雅地将有用的想法表达为类。

作为工业级日期库的良好示例，请参阅标准库 chrono。例如，在 cppreference.com 上查找它。它是 std 模块的一部分。请不要过度深入研究。它使用了一些尚未介绍的高级特性。

## 第二部分
输入和输出

第二部分首先描述如何从键盘和文件中获取数值和文本数据，以及如何将相应的输出发送到屏幕和文件。然后，我们展示如何将数值数据、文本和几何图形呈现为图形输出，以及如何从图形用户界面（GUI）获取程序输入。作为其中的一部分，我们介绍面向对象编程的基本原理和技术。

- 第 9 章：输入和输出流
- 第 10 章：显示模型
- 第 11 章：图形类
- 第 12 章：类设计
- 第 13 章：绘制函数和数据
- 第 14 章：图形用户界面

本页故意留空

## 输入和输出流

> > 科学是我们学到的关于如何不自欺欺人的知识。
> > – 理查德·P·费曼

在本章中，我们介绍 C++ 标准库用于处理来自各种来源的输入和输出的设施：I/O 流。我们展示如何读写文件、如何处理错误、如何处理格式化输入，以及如何为用户定义的类型提供和使用 I/O 运算符。本章侧重于基本模型：如何读写单个值，以及如何打开、读取和写入整个文件。

- §9.1 输入和输出
- §9.2 I/O 流模型
- §9.3 文件
  - 打开文件；读取和写入文件
- §9.4 I/O 错误处理
- §9.5 读取单个值
  - 将问题分解为可管理的部分；将对话与函数分离
- §9.6 用户定义的输出运算符
- §9.7 用户定义的输入运算符
- §9.8 标准输入循环
- §9.9 读取结构化文件
  - 内存表示；读取结构化值；更改表示
- §9.10 格式化
  - 整数 I/O；浮点数 I/O；字符串 I/O；字符 I/O；扩展 I/O；format()
- §9.11 字符串流

### 9.1 输入和输出

没有数据，计算就毫无意义。我们需要将数据导入程序以进行有趣的计算，并需要再次将结果输出。在 §3.1 中，我们提到了输出数据源和目标的令人眼花缭乱的多样性。如果我们不小心，最终会编写出只能从特定源接收输入并只能向特定输出设备传递输出的程序。对于专用应用程序（如数码相机或热传感器）来说，这可能是可以接受的（有时甚至是必要的），但对于更常见的任务，我们需要一种方法来分离我们程序的读写方式与实际使用的输入和输出设备。如果我们必须直接寻址每种设备，那么每当市场上出现新的屏幕或磁盘时，我们都必须更改程序，或者将用户限制在我们碰巧喜欢的屏幕和磁盘上。那将是荒谬的。

大多数现代操作系统将 I/O 设备的详细处理分离到设备驱动程序中，程序随后通过 I/O 库访问设备驱动程序，该库使来自/向不同来源的 I/O 尽可能相似。通常，设备驱动程序位于大多数用户看不到的操作系统深处，而 I/O 库提供了 I/O 的抽象，因此程序员不必考虑设备和设备驱动程序：

![](img/6af7720f6819df1efc73b9c641320024_264_0.png)

当使用这样的模型时，输入和输出可以被视为由输入/输出库处理的字节（字符）流。更复杂的 I/O 形式需要专业知识，超出了本书的范围。我们作为应用程序员的工作则变为：

- [1] 将 I/O 流设置到适当的数据源和目标
- [2] 从这些流中读取和写入

我们的字符实际如何从设备传输到/从设备的细节由 I/O 库和设备驱动程序处理。在本章中，我们将看到如何使用 C++ 标准库执行由格式化数据流组成的 I/O。

从程序员的角度来看，有许多不同种类的输入和输出。一种分类是：

- • 许多数据项的流（通常从/到文件、网络连接、录制设备或显示设备）
- • 与键盘上的用户交互
- • 通过图形界面与用户交互（输出对象、接收鼠标单击等）

这种分类并非唯一可能的分类，三种 I/O 之间的区别也没有看起来那么清晰。例如，如果输出字符流恰好是面向浏览器的 HTML 文档，结果看起来非常像用户交互，并且可以包含图形元素。相反，与 GUI（图形用户界面）交互的结果可能以字符序列的形式呈现给程序。然而，这种分类符合我们的工具：前两种 I/O 由 C++ 标准库 I/O 流提供，并由大多数操作系统相当直接地支持。我们自第 1 章起一直在使用 iostream 库，并将在本章和下一章中专注于此。图形输出和图形用户交互由各种不同的库提供，我们将在第 10 章到第 14 章中专注于这种 I/O。

### 9.2 I/O 流模型

C++ 标准库提供了 istream 类型来处理输入流，提供了 ostream 类型来处理输出流。我们已经使用了名为 cin 的标准 istream 和名为 cout 的标准 ostream，因此我们知道如何使用标准库的这一部分（通常称为 iostream 库）的基础知识。

- ostream
  - 将各种类型的值转换为字符序列
  - 将这些字符发送到“某处”（例如控制台、文件、主内存或另一台计算机）

我们可以这样在图形上表示 ostream：

![](img/6af7720f6819df1efc73b9c641320024_265_0.png)

缓冲区是 ostream 在与操作系统通信时用来内部存储你给它的数据的数据结构。如果你注意到向 ostream 写入与字符出现在目标位置之间存在“延迟”，通常是因为它们仍在缓冲区中。缓冲对性能很重要，如果你处理大量数据，性能很重要。

- istream
  - [1] 从某处获取字符（例如控制台、文件、主内存或另一台计算机）
  - [2] 将这些字符序列转换为各种类型的值

我们可以这样在图形上表示 istream：

![](img/6af7720f6819df1efc73b9c641320024_265_1.png)

与 ostream 类似，istream 使用缓冲区与操作系统通信。使用一个


对于 istream，缓冲区对用户来说可能非常明显。当你使用一个附加到键盘上的 istream 时，你输入的内容会留在缓冲区中，直到你按下 Enter（回车/换行）键，并且你可以使用擦除（Backspace）键“改变主意”（直到你按下 Enter）。

输出的主要用途之一是生成供人类阅读的数据。想想电子邮件、学术文章、网页、账单记录、商业报告、联系人列表、目录、设备状态读出等。因此，ostreams 提供了许多用于格式化文本以适应各种偏好的功能。同样，大量输入是由人类编写的，或者被格式化以便于人类阅读。因此，istreams 提供了用于读取 ostreams 产生的那种输出的功能。我们将在 §9.10 中讨论格式化。与输入相关的大部分复杂性都与如何处理错误有关。为了能够提供更现实的示例，我们将首先讨论 iostream 错误模型如何与数据文件相关联。

### 9.3 文件

我们通常拥有的数据远多于计算机主内存所能容纳的量，因此我们将大部分数据存储在磁盘或其他大容量存储设备上。此类设备还具有理想的特性，即断电后数据不会消失——数据是持久的。在最基本的层面上，一个文件只是从 0 开始编号的字节序列：

![](img/6af7720f6819df1efc73b9c641320024_266_0.png)

文件具有一种格式；也就是说，它有一组规则来确定字节的含义。例如，如果我们有一个文本文件，前 4 个字节将是前四个字符。另一方面，如果我们有一个使用整数二进制表示的文件，那些完全相同的前 4 个字节将被视为第一个整数的（二进制）表示。格式对磁盘上的文件所起的作用，与类型对主内存中的对象所起的作用相同。只有（且仅当）我们知道文件的格式时，才能理解文件中的位。

对于文件，ostream 将主内存中的对象转换为字节流并将其写入磁盘。istream 则正好相反；也就是说，它从磁盘获取字节流并从中组合对象：

![](img/6af7720f6819df1efc73b9c641320024_266_1.png)

大多数时候，我们假设这些“磁盘上的字节”实际上是我们常用字符集中的字符。情况并非总是如此，但凭借这一假设我们可以走得很远，其他表示形式也不难处理。我们也谈论仿佛所有文件都位于某种永久存储上（即旋转磁存储或固态存储）。同样，情况并非总是如此（想想远程存储的文件），但在这种编程层面上，实际存储并无区别。这是文件和流抽象的优点之一。

要读取文件，我们必须
- 知道其名称
- 打开它（用于读取）
- 读取字符
- 关闭它（虽然这通常是隐式完成的）

要写入文件，我们必须
- 为其命名
- 打开它（用于写入）或创建一个同名的新文件
- 写出我们的对象
- 关闭它（虽然这通常是隐式完成的）

我们已经了解读写的基础知识，因为附加到文件上的 `ostream` 与我们迄今所做的 `cout` 表现完全相同，而附加到文件上的 `istream` 与我们迄今所做的 `cin` 表现完全相同。我们将在 PPP2.§11.3.3 中介绍仅适用于文件的操作，但目前我们只需了解如何打开文件，然后专注于适用于所有 `istream` 和所有 `iostream` 的操作和技术。

#### 9.3.1 打开文件

如果要从文件读取或写入文件，必须专门为该文件打开一个流。`ifstream` 是用于从文件读取的 `istream`，`ofstream` 是用于写入文件的 `ostream`，而 `fstream` 是可同时用于读取和写入的 `iostream`。在使用文件流之前，必须将其附加到文件。例如：

```
cout << "Please enter input file name: ";
string iname;
cin >> iname;
ifstream ist (iname);    // ist is an input stream for the file named name
if (!ist) error("can't open input file ",iname);
```

使用名称字符串定义 `istream` 会以读取方式打开同名文件。对 `ist` 的测试会检查文件是否已正确打开。之后，我们可以像从任何其他 `istream` 读取一样从文件中读取。例如，假设输入运算符 `>>` 已为类型 `Point` 定义，我们可以编写

```
vector<Point> points;
for (Point p; ist>>p; )
    points.push_back(p);
```

对文件的输出由 `ofstream` 以类似方式处理。例如：

```
cout << "Please enter name of output file: ";
string oname;
cin >> oname;
ofstream ost (oname);    // ost is an output stream for a file named oname
if (!ost) error("can't open output file ",oname);
```

使用名称字符串定义 `ofstream` 会以写入方式打开同名文件。对 ost 的测试会检查文件是否已正确打开。之后，我们可以像向任何其他 ostream 写入一样向文件写入。例如：

```
for (Point p: points)
    ost << "(" << p.x << "," << p.y << ")\n";
```

当文件流离开作用域时，其关联的文件会被关闭。当文件关闭时，其关联的缓冲区会被“刷新”；也就是说，缓冲区中的字符会被写入文件。

通常最好在程序早期打开文件，在进行任何严肃计算之前。毕竟，做大量工作却发现无法完成，因为没有地方写入结果，那是一种浪费。

将文件打开作为 ostream 或 istream 创建的一部分是隐式的，这很理想，文件流在作用域退出时会隐式关闭其文件；参见 §15.5。例如：

```
void fill_from_file(vector<Point>& points, string& name)
{
    ifstream ist (name);        // open file for reading
    if (!ist) error("can't open input file ",name);
    // ... use ist
    // the file is implicitly closed when we leave the function
}
```

打开流后别忘了对其进行测试。

你也可以使用显式的 open() 和 close() 操作。例如：

```
ifstream ifs;
ifs.open(name,ios::in);    // open file named name for reading
...
ifs.close();               // close file
```

然而，这很冗长。此外，依赖作用域来控制文件何时打开，可以最大限度地减少有人在文件打开之前或关闭之后尝试使用它的可能性。

你为什么要显式使用 open() 或 close() 呢？偶尔，与文件的连接的生命周期无法方便地由作用域限制，所以你不得不这样做。但这种情况足够罕见，我们在这里无需担心。更关键的是，你会在由那些使用不具备 iostream（以及 C++ 标准库的其余部分，§18.4.2）所使用的作用域惯例的语言和库风格的人编写的代码中发现这种用法。

#### 9.3.2 读取和写入文件

考虑一下如何从文件中读取一组测量结果并在内存中表示它们。这些可能是气象站的温度读数：

```
0 60.7
1 60.6
2 60.3
3 59.22
...
```

此数据文件包含一系列 (hour,temperature) 对。小时编号为 0 到 23，温度以华氏度为单位。不假设任何进一步的格式；也就是说，文件不包含任何特殊标题信息（例如读数位置）、值的单位、标点符号（例如每对值周围的括号）或终止指示符。这是最简单的情况。

我们可以使用 Reading 类型来表示温度读数：

```
struct Reading { // a temperature reading
    int hour; // hour after midnight [0:23]
    double temperature; // in Fahrenheit
};
```

鉴于此，我们可以这样读取：

```
vector<Reading> temps; // store the readings here
int hour;
double temperature;
while (ist >> hour >> temperature) {
    if (hour < 0 || 23 < hour)
        error("hour out of range");
    temps.push_back(Reading{hour,temperature});
}
```

这是一个典型的输入循环。名为 ist 的 istream 可以是前一节所示的输入流（ifstream）、标准输入流（cin）的别名，或任何其他类型的 istream。对于这样的代码，istream 从何处获取数据并不重要。我们的程序关心的只是 ist 是一个 istream 并且数据具有预期的格式。下一节将探讨如何检测输入数据中的错误以及在检测到格式错误后可以采取什么措施这一有趣的问题。

写入文件通常比从文件读取更简单。同样，一旦流被初始化，我们就不需要知道它确切是什么类型的流。特别是，我们可以像使用任何其他 ostream 一样使用上一节中的输出文件流（ost）。例如，我们可能希望将读数输出为每对值都带有括号的形式：

```
for (Reading x : temps)
    ost << "(" << x.hour << "," << x.temperature << ")\n";
```

生成的程序将读取原始温度读数文件，并生成一个以 (hour,temperature) 格式存储数据的新文件。

由于文件流在离开作用域时会自动关闭其文件，完整的程序变为

```
struct Reading { // a temperature reading
    int hour; // hour after midnight [0:23]
    double temperature; // in Fahrenheit
};
```




```cpp
int main()
{
    cout << "Please enter input file name: ";
    string iname;
    cin >> iname;
    ifstream ist {iname};    // ist reads from the file named iname
    if (!ist) error("can't open input file ",iname);

    string oname;
    cout << "Please enter name of output file: ";
    cin >> oname;
    ofstream ost {oname};    // ost writes to a file named oname
    if (!ost) error("can't open output file ",oname);

    vector<Reading> temps;    // store the readings here
    int hour = -1;
    double temperature = -700;
    while (ist >> hour >> temperature) {
        if (hour < 0 || 23 < hour)
            error("hour out of range");
        temps.push_back(Reading{hour,temperature});
    }

    for (int x : temps)
        ost << "< " << x.hour << ", " << x.temperature << ">\n";
}
```

### 9.4 I/O 错误处理

处理输入时，我们必须预料到错误并妥善处理。什么样的错误？如何处理？错误之所以发生，是因为人会犯错（误解指令、输入错误、让猫走过键盘等），是因为文件未能符合规格，是因为我们（作为程序员）的预期有误，等等。输入错误的可能性是无限的！然而，istream 将所有情况归结为四种可能，称为流状态：

| 流状态 | 含义 |
|---|---|
| good() | 操作成功。 |
| eof() | 遇到输入末尾（“文件结束”，即“eof”）。 |
| fail() | 发生了意外情况（例如，我们在查找数字时却发现了 'x'）。 |
| bad() | 发生了意外且严重的情况（例如，磁盘读取错误）。 |

遗憾的是，fail() 和 bad() 之间的区别并未精确定义，为定义新类型 I/O 操作的程序员们所争议。然而，基本思想很简单：如果输入操作遇到简单的格式错误，它会让流进入 fail() 状态，假设你（我们输入操作的使用者）可能能够恢复。如果，另一方面，发生了真正糟糕的事情，例如磁盘读取错误，输入操作会让流进入 bad() 状态，假设除了放弃从该流获取数据之外，你无能为力。处于 bad() 状态的流也是 fail() 状态。这留给我们以下通用逻辑：

```cpp
int i = 0;
cin >> i;
if (cin) // if cin.bad()
    // we get here only if an input operation failed
    if (cin.bad()) // stream corrupted
        error("cin is bad"); // let's get out of here!
if (cin.eof()) {
    // ... this is often when we want a sequence of input operations to end ...
}
if (cin.fail()) { // stream encountered something unexpected
    cin.clear(); // make ready for more input
    // ... somehow recover ...
}
```

!cin 可以理解为“cin 不是 good 状态”或“cin 出了问题”或“cin 的状态不是 good()”。它是“操作成功”的反义词。请注意处理 fail() 时的 cin.clear()。当流失败时，我们可能能够恢复。为了尝试恢复，我们显式地将流移出 fail() 状态，以便能够再次从中读取字符；clear() 正是这样做的——在 cin.clear() 之后，cin 的状态为 good()。

以下是使用流状态的示例。考虑如何将一系列整数读入 vector，该系列可能由字符 * 或“文件结束”（Windows 上的 Ctrl+Z，Linux 上的 Ctrl+D）终止。例如：

- 1 2 3 4 5 *

这可以使用如下函数来完成：

```cpp
void fill_vector(istream& ist, vector<int>& v, char terminator)
// read integers from ist into v until we reach eof() or terminator
{
    for (int x; ist>>x; ) {
        v.push_back(x);
        if (ist.eof()) // fine: we found the end of file
            return;
        if (ist.bad()) // stream corrupted:
            error("ist is bad"); // let's get out of here!
        if (ist.fail()) { // clear up the mess as best we can and report the problem
            ist.clear(); // clear stream state, so that we can look for terminator
            char c = 0;
            ist >> c; // read a character, hopefully terminator
            if (c != terminator) { // unexpected character
                ist.unget(); // put that character back
                ist.clear(ios::failbit); // set the state to fail()
            }
        }
    }
}
```

请注意，即使未找到终止符，我们仍然返回了。毕竟，我们可能已经收集了一些数据，而 fill_vector() 的调用者可能能够从 fail() 中恢复。由于我们清除了状态以便检查字符，因此必须将流状态重新设置为 fail()。我们通过 ist.clear(ios::failbit) 来实现这一点。这里和那里出现的 ios 是 iostream 的一部分，用于保存 failbit 等常量以及其他用于控制流行为的有用内容。你使用 :: 运算符来引用它们，例如 ios::badbit。带参数使用 clear() 可能会令人困惑：clear() 会设置提到的 iostream 状态标志（位），并清除未提到的标志。

通过将状态设置为 fail()，我们表示遇到了格式错误，而非更严重的问题。我们使用 unget() 将字符放回 ist；fill_vector() 的调用者可能会用到该字符。unget() 函数是 putback()（§5.8）的简化版本，它依赖于流记住最后生成的字符，因此你无需指定该字符。

如果你调用了 fill_vector() 并想知道读取是由什么终止的，可以测试 fail() 和 eof()。你也可以捕获 error() 抛出的 runtime_error 异常，但通常认为从处于 bad() 状态的 istream 获取更多数据不太可能。大多数调用者不会费心。这意味着，在几乎所有情况下，如果我们遇到 bad()，想要做的唯一事情就是抛出异常。为了方便，我们可以让 istream 替我们完成此操作：

```cpp
ist.exceptions(ist.exceptions()|ios::badbit); // make ist throw if it goes bad
```

这种写法可能看起来奇怪，但其效果仅是：从该语句起，如果 ist 进入 bad() 状态，它就会抛出标准库异常 exception::failure。在程序中只需为 istream 执行一次该 exceptions() 调用。这将允许我们通过忽略 bad() 来简化 ist 上的所有输入循环：

```cpp
void fill_vector(istream& ist, vector<int>& v, char terminator)
    // read integers from ist into v until we reach eof() or terminator
{
    for (int x; ist>>x; ) {
        v.push_back(x);
        if (ist.eof()) // fine: we found the end of file
            return;

        // if we get here ist is not good(), bad(), nor eof(), so ist must be fail()
        ist.clear(); // clear stream state
        char c = 0;
        ist >> c; // read a character, hopefully terminator
        if (c != terminator) { // ouch: not the terminator, so we must fail
            ist.unget(); // maybe the caller can use that character
            ist.clear(ios::failbit); // set the state to fail()
        }
    }
}
```

有时，我们不想在本地尝试从格式错误中恢复。那么，我们可以要求流在 fail() 时也抛出异常：

```cpp
ist.exceptions(ist.exceptions()|ios::badbit|ios::failbit); // throw on any failure
```

如果想要一个非常简洁的 fill_vector()，还可以省略对终止符的检查，得到简单而明显的循环：

```cpp
void fill_vector(istream& ist, vector<int>& v)
// read integers from ist into v until we reach eof()
{
    for (int x; ist>>x; )
        v.push_back(x);
}
```

对于输出设备很可能不可用、已满或损坏的程序，我们可以在每次输出操作后进行测试，就像在每次输入操作后测试一样。`ostream` 具有与 `istream` 完全相同的状态：`good()`、`fail()`、`eof()` 和 `bad()`。然而，对于输出，我们通常可以通过让 `bad()` 和 `fail()` 抛出异常来简化代码。

### 9.5 读取单个值

因此，我们知道如何读取以文件结束或终止符结尾的一系列值。我们会在后续展示更多示例，但先来看看一个广受欢迎的想法：反复询问一个值，直到输入一个可接受的值为止。这个示例将让我们审视几种常见的设计选择。我们将通过一系列针对“如何从用户那里获取可接受值”这一简单问题的替代方案来讨论这些替代方案。我们从一个令人不快的混乱的明显“初步尝试”开始，经过一系列改进版本。我们的基本假设是，我们正在处理交互式输入，即人类正在输入内容并阅读程序的消息。让我们要求输入一个 1 到 10（包含）之间的整数：

```cpp
int get10()
{
    cout << "Please enter an integer in the range 1 to 10 (inclusive):\n";
    int n = 0;
    while (cin>>n) { // read
        if (1<=n && n<=10) // check range
            return n;
        cout << "Sorry " << n << " is not in the [1:10] range; please try again\n";
    }
}
```

这很丑陋，但它“勉强能用”。为什么它只能“勉强能用”？如果用户仔细输入整数，它就能工作。如果用户打字不佳，按了 `r` 而不是 `6`（在许多键盘上，`t` 就在 `6` 下方），程序会在不改变 `n` 值的情况下退出循环，因此 `n` 将具有超出范围的值。我们不会称之为高质量代码。一个爱开玩笑的人（或一个勤奋的测试人员）也可能从键盘发送文件结束。同样，我们会在 `n` 超出范围的情况下退出循环。换句话说，为了获得健壮的读取，我们必须处理三个问题：

- [1] 用户输入超出范围的值
- [2] 未获取任何值（文件结束）
- [3] 用户输入了错误类型的内容（这里，不是整数）

在这三种情况下，我们想要做什么？这往往是编写程序时的问题：我们到底想要什么？在这里，针对这三种错误，我们各有三种替代方案：


- 1. 在执行读取操作的代码中处理问题。
- 2. 抛出异常，让其他人处理问题（可能会终止程序）。
- 3. 忽略问题。

事实上，这些是处理错误状况的三种非常常见的替代方案。因此，这是我们必须对错误进行思考的一个很好的例子。

很容易说第三种替代方案（忽略问题）总是不可接受的，但那会显得居高临下。如果我只是为自己编写一个简单的程序，我可以随心所欲，包括忽略错误检查，可能会导致糟糕的后果。然而，对于我编写后可能想要使用超过几个小时的程序，留下这样的错误可能是愚蠢的，如果我想与任何人共享该程序，我就不应该在代码的错误检查中留下这样的漏洞。请注意此处使用第一人称单数；“we”会产生误导。即使只有两个人参与，我们也不认为替代方案 3 是可接受的。

在替代方案 1 和 2 之间做出选择是真实存在的；也就是说，在给定的程序中，选择任何一方都可能有充分的理由。首先我们注意到，在大多数程序中，没有本地且优雅的方法来处理键盘前用户没有输入的情况：输入流关闭后，要求用户输入数字也没多大意义。我们可以重新打开 cin（使用 cin.clear()），但用户不太可能意外关闭了该流（你怎么会意外按下 Ctrl+Z 呢？）。如果程序想要一个整数却遇到了文件结束，试图读取整数的程序部分通常必须放弃，并希望程序的其他部分能够处理；也就是说，我们请求用户输入的代码必须抛出异常。

更深层的问题是，什么应被视为有效输入。例如，我们应该在哪里拒绝“December 32, 2022”？通常，输入例程只能处理相对简单的、与格式相关的问题。与输入含义相关的问题通常必须在程序的更高层级处理，因为在那里才知道数据的预期用途。例如，在大多数程序中，年份 202 是个坏年份（“超出可能范围”），但在分析历史数据的程序中，它可能是一个完全合理的值。我们将反复讨论此类问题，因为验证输入是编写好程序的关键部分。

#### 9.5.1 将问题分解为可管理的部分

让我们尝试在本地同时处理超出范围的输入和类型错误的输入：

```cpp
int get10()
{
    cout << "Please enter an integer in the range 1 to 10 (inclusive):\n";
    int n = 0;
    while (true) {
        cin >> n;
        if (cin)     // we got an integer; now check it
            if (1<=n && n<=10)
                return n;
        cout << "Sorry " << n << " is not in the [1:10] range; please try again\n";
    }
}
```

```cpp
else if (cin.fail()) { // we found something that wasn't an integer
    cin.clear(); // set the state back to good(); we want to look at the characters
    cout << "Sorry, that was not a number; please try again\n";
    for (char ch; cin>>ch && !isdigit(ch); ) // throw away non-digits
        ; // nothing ;
    if (!cin) // we didn't find a digit: give up
        error("no input:");
    cin.unget(ch); // put the digit back, so that we can read the number
}
else
    error("no input:"); // bad: give up
}
```

这很混乱，而且相当啰嗦。事实上，它混乱到我们无法推荐人们每次需要从用户那里获取整数时都编写这样的代码。另一方面，我们确实需要处理潜在的错误，因为人们确实会犯错，那么我们能做什么呢？代码之所以混乱，是因为处理多个不同关注点的代码全都混在一起了：

- 读取值
- 提示用户输入
- 编写错误消息
- 跳过“坏”的输入字符
- 将输入与范围进行比较

使代码更清晰的方法通常是将逻辑上不同的关注点分离到不同的函数中。例如，我们可以分离出在看到“坏”（即意外）字符后恢复的代码：

```cpp
void skip_to_int() {
    if (cin.fail()) { // we found something that wasn't an integer
        cin.clear(); // we'd like to look at the characters
        for (char ch; cin>>ch; ) { // throw away non-digits
            if (isdigit(ch) || ch=='-') {
                cin.unget(ch); // put the digit back, so that we can read the number
                return;
            }
        }
    }
    error("no input"); // eof or bad: give up
}
```

有了 skip_to_int()“实用函数”，我们可以编写：

```cpp
int get10() {
    cout << "Please enter an integer in the range 1 to 10 (inclusive):\n";
    int n = 0;
    while (true) {
        if (cin>>n) {     // we got an integer; now check it
            if (1<=n && n<=10)
                return n;
            cout << "Sorry " << n << " is not in the [1:10] range; please try again\n";
        }
        else {
            cout << "Sorry, that was not a number; please try again\n";
            skip_to_int();
        }
    }
}
```

这段代码更好，但仍然太长、太混乱，而且太专用（例如，为什么是 [1:10]？）。

我们真正希望拥有什么操作？一个合理的答案是“一个读取 int（任何 int）的函数，以及另一个读取给定范围内 int 的函数”。

```
int get_int();     // read an int from cin
int get_int(int low, int high); // read an int in [low:high] from cin
```

如果我们有这些函数，就可以简单且正确地使用它们。它们并不难编写：

```cpp
int get_int() {
    int n = 0;
    while (true) {
        if (cin >> n)
            return n;
        cout << "Sorry, that was not a number; please try again\n";
        skip_to_int();
    }
}
```

基本上，get_int() 固执地继续读取，直到找到可以解释为整数的数字。如果我们想退出 get_int()，必须提供一个整数或文件结束（文件结束会导致 skip_to_int() 抛出异常）。

使用这个通用的 get_int()，我们可以编写带范围检查的 get_int()：

```cpp
int get_int(int low, int high) {
    cout << "Please enter an integer in the range "
         << low << " to " << high << " (inclusive):\n";
    while (true) {
        int n = get_int();
        if (low<=n && n<=high)
            return n;
        cout << "Sorry "
             << n << " is not in the [" << low << ":" << high << "] range; please try again\n";
    }
}
```

这个 get_int() 和另一个一样固执。它会从非范围 get_int() 中不断获取整数，直到获取的整数在预期范围内。

我们现在可以这样可靠地读取整数：

```cpp
int n = get_int(1,10);
cout << "n: " << n << '\n';
int m = get_int(2,300);
cout << "m: " << m << '\n';
```

不过，如果你想在 get_int() 真的无法为我们读取数字的（可能很少见）情况下获得不错的错误消息，请不要忘记在某个地方捕获异常。

#### 9.5.2 将对话与功能分离

get_int() 函数仍然将读取与向用户写入消息混在一起。这对于简单的程序可能已经足够，但在大型程序中，我们可能希望更改写给用户的消息。我们可能希望这样调用 get_int()：

```cpp
int strength = get_int(1,10, "enter strength", "Not in range, try again");
cout << "strength: " << strength << '\n';
int altitude = get_int(0,50000, "Please enter altitude in feet", "Not in range, please try again");
cout << "altitude: " << altitude << " above sea level\n";
```

我们可以这样实现：

```cpp
int get_int(int low, int high, const string& greeting, const string& sorry)
{
    cout << greeting << ": [" << low << "<- " << high << "]\n";
    while (true) {
        int n = get_int();
        if (low<=n && n<=high)
            return n;
        cout << sorry << ": [" << low << "<- " << high << "]\n";
    }
}
```

很难组合任意消息，因此我们对消息进行了“样式化”。这通常是可以接受的，而组合真正灵活的消息（例如支持许多自然语言所需的消息，如阿拉伯语、孟加拉语、中文、丹麦语、英语和法语）并非新手的任务。

请注意，我们的解决方案仍然不完整：没有范围的 get_int() 仍然在“喋喋不休”。这里更深层的观点是，我们在程序多个部分使用的“实用函数”不应该将消息“硬编码”在其中。此外，旨在在许多程序中使用的库函数根本不应该向用户写入消息——毕竟，库编写者甚至可能不知道运行该库的程序是在有人观看的机器上使用的。这就是我们的 error() 函数不只是写入错误消息的原因之一（§4.6.3）；通常，我们不知道写到哪里。




### 9.6 用户定义的输出运算符

为给定类型定义输出运算符 << 通常很简单。主要的设计问题是，不同的人可能偏好输出的外观不同，因此难以就单一格式达成一致。然而，即使没有单一输出格式适用于所有场景，为用户定义的类型定义 << 通常也是个好主意。这样，我们至少可以在调试和早期开发中轻松地输出该类型的对象。之后，我们可能会提供一个更复杂的 <<，允许用户提供格式信息。另外，如果我们想要与 << 提供的输出不同的外观，可以简单地绕过 <<，按照我们在应用中喜欢的方式输出用户定义类型的各个部分。

这里是 §8.7.4 中 Date 的一个简单输出运算符，它只需在括号中用逗号分隔地打印年、月、日：

```
ostream& operator<<(ostream& os, const Date& d)
{
    return os << '(' << d.year()
            << ',' << as_int(d.month())
            << ',' << d.day() << ')';
}
```

这将把 2004 年 8 月 30 日打印为 (2004,8,30)。这种简单的元素列表表示法是我们通常用于成员较少的类型的表示法，除非我们有更好的想法或更具体的需求。

在 §8.6 中，我们提到用户定义的运算符是通过调用函数来处理的。下面是一个如何做到的示例：给定 Date 的 << 定义，

```
cout << d1;
```

其中 d1 是 Date，其含义是调用

```
operator<<(cout,d1);
```

请注意 operator<<() 将 ostream& 作为其第一个参数，并将其作为返回值返回。这就是输出流被传递的方式，以便你可以“链式”输出操作。例如，我们可以这样输出两个日期：

```
cout << d1 << d2;
```

这将先解析第一个 <<，然后解析第二个 << 来处理：

```
cout << d1 << d2; // means operator<<(cout,d1) << d2;
// means operator<<(operator<<(cout,d1),d2);
```

也就是说，先将 d1 输出到 cout，然后将 d2 输出到第一个输出操作的结果（即 cout）所代表的输出流。事实上，我们可以使用这三种变体中的任何一种来输出 d1 和 d2。不过，我们知道哪一种更易读。

### 9.7 用户定义的输入运算符

为给定类型和输入格式定义输入运算符 >> 基本上是一个错误处理练习。因此，这可能相当棘手。

下面是 §8.7.4 中 `Date` 的一个简单输入运算符，它将读取由上面定义的输出 `<<` 运算符写出的日期：

```
istream& operator>>(istream& is, Date& dd)
{
    int y, m, d;
    char ch1, ch2, ch3, ch4;
    is >> ch1 >> y >> ch2 >> m >> ch3 >> d >> ch4;
    if (!is) return is;
    if (ch1!='(' || ch2!=',' || ch3!=',' || ch4!=')') { // oops: format error
        is.clear(ios::failbit);
        return is;
    }
    dd = Date{y,Month(m),d}; // update dd
    return is;
}
```

这个 >> 将读取类似 (2004,8,20) 的项，并尝试用这三个整数构造一个 Date。一如既往，输入比输出更难处理。输入可能出错的地方比输出多得多，而且往往确实会出错。

如果这个 >> 没有找到 ( integer , integer , integer ) 格式的内容，它会将流置于不良状态（fail、eof 或 bad），并保持目标 Date 不变。clear() 成员函数用于设置 istream 的状态。显然，ios::failbit 将流置于 fail() 状态。读取失败时保持目标 Date 不变是理想的做法；这往往能带来更清晰的代码。operator>>() 的理想情况是不消耗（丢弃）任何未使用的字符，但在这种情况下这太困难了：在我们发现格式错误之前，可能已经读取了大量字符。例如，考虑 (2004, 8, 30)。只有当我们看到最后的 ) 时，才知道我们遇到了格式错误，而且我们通常不能依赖于回退许多字符。一个字符的 unget() 是普遍保证的全部。如果这个 operator>>() 读取了一个无效的 Date，例如 (2004,8,32)，Date 的构造函数将抛出一个异常，这将使我们退出这个 operator>>()。

### 9.8 标准输入循环

在 §9.3.2 中，我们了解了如何读写文件。然而，那是在我们更仔细地研究错误（§9.4）之前，因此输入循环简单地假设我们可以从文件开头读取到文件末尾。这是一个合理的假设，因为我们通常会应用单独的检查来确保文件有效。然而，我们通常希望在读取过程中检查读取操作。下面是一个一般策略，假设 ist 是一个 istream：

```
for (My_type var; ist>>var); // read until end-of-file
// ... maybe check that var is valid ...
// ... do something with var ...
}
```

// 我们很少能从 bad 中恢复；除非万不得已，不要尝试：
if (ist.bad())
    error("bad input stream");

if (ist.fail()) {        // ... 这是一个可接受的终止符吗？...
    // 继续：我们找到了文件末尾
}

也就是说，我们将一系列值读入变量，当无法再读取任何值时，我们检查流状态以了解原因。与 §9.4 类似，我们可以稍微改进这一点，让 istream 在出错时抛出类型为 failure 的异常。这省去了我们不断检查的麻烦：

```
// somewhere: make it throw an exception if it goes bad:
ist.exceptions(ist.exceptions()|ios::badbit);
```

我们也可以决定将一个字符指定为终止符：

```
for (My_type var; ist>>var; ) {        // read until end-of-file
    // ... maybe check that var is valid ...
    // ... do something with var ...
}

if (ist.fail()) {            // use '|' as terminator and/or separator
    ist.clear();
    char ch;
    if ((ist>>ch) && ch=='|')
        error("bad termination of input");
}
// carry on: we found end-of-file or a terminator
```

如果我们不想接受终止符——也就是说，只接受文件末尾作为结束——我们只需删除 error() 调用前的测试。然而，当读取带有嵌套结构的文件时，终止符非常有用，例如包含每日读数的月度读数文件，其中包含每小时读数等等，因此我们将继续考虑终止字符的可能性。不幸的是，这段代码仍然有点混乱。特别是，如果我们读取许多值，重复终止符测试很乏味。我们可以编写一个函数来处理这个问题：

```
void end_of_loop(istream& ist, char term, const string& message)
{
    if (ist.fail()) {        // use term as terminator and/or separator
        ist.clear();
        char ch = 0;
        if (ist>>ch && ch==term)
            return;        // all is fine
        error(message);
    }
}
```

这将输入循环简化为

```
for (My_Type var; ist>>var; ) {
    // ... maybe check that var is valid ...
    // ... do something with var ...
}
end_of_loop(ist,"bad termination of file"); // test if we can continue
// carry on: we found end-of-file or a terminator
```

end_of_loop() 只有在流处于 fail() 状态时才会执行操作。我们认为这对于许多目的来说已经足够简单且足够通用。

### 9.9 读取结构化文件

让我们尝试用这个“标准循环”来处理一个具体的示例。一如既往，我们将使用示例来说明广泛适用的设计和编程技术。假设你有一个温度读数文件，其结构如下：

- 文件包含年份（月份的读数）。一年从 { year 开始，后跟一个表示年份的整数，例如 1900，并以 } 结束。
- 一年包含月份（天数的读数）。一个月从 { month 开始，后跟一个三个字母的月份名称，例如 jan，并以 } 结束。
- 一个读数包含时间和温度。一个读数从 ( 开始，后跟一个月中的日期、一天中的小时和温度，并以 ) 结束。

例如：

```
{ year 1990 :
(year 1991 { month jun ]
{ year 1992 { month jan { 10 61.5) } { month feb { 1 64) (2 2 65.2) } }
(year 2000
{ month feb { 1 1 68 ) (2 3 66.66 ) ( 1 0 67.2)}
{ month dec { 15 15 -9.2) { 15 14 -8.8) { 14 0 -2 )
}
```

这种格式有些奇特。文件格式往往如此。行业正在向更规则、更具层次结构的文件（例如 HTML、XML 和 JSON 文件）发展，但现实仍然是，我们很少能控制需要读取的文件所提供的输入格式。文件就是它们的样子，我们只需读取它们。如果格式太糟糕或文件包含太多错误，我们可以编写一个格式转换程序来生成更适合我们主程序的格式。另一方面，我们通常可以选择内存中的数据表示形式以满足我们的需求，并且通常可以选择输出格式以满足需求和口味。

因此，让我们假设我们得到了上面的温度读数格式，并且不得不与之共存。幸运的是，它具有自标识组件，例如年份和月份（有点像 HTML 或 XML）。另一方面，单个读数的格式有些不方便。例如，如果有人将一个月中的日期值与一天中的小时值颠倒，或者有人生成了一个温度以摄氏度表示而程序期望华氏度（或反之亦然）的文件，则没有信息可以帮助我们。我们只能应对。





#### 9.9.1 内存表示

我们应如何在内存中表示这些数据？最明显的首选是三个类，Year、Month 和 Reading，以精确匹配输入。在操作数据时，Year 和 Month 显然很有用；我们想要比较不同年份的温度、计算月平均值、比较一年中的不同月份、比较不同年份的同一月份，将温度读数与日照记录和湿度读数匹配等。基本上，Year 和 Month 符合我们对温度和天气的一般思考方式；Month 包含一个月的信息，Year 包含一年的信息。但 Reading 呢？那是一个与某个硬件（传感器）匹配的低级概念。Reading 的数据（月中的日期、日中的小时、温度）是“奇怪”的，并且只有在 Month 中才有意义。它也是非结构化的：我们无法保证读数按月中的日期或日中的小时顺序排列。基本上，每当我们想对读数做任何有趣的事情时，都必须先对它们进行排序。

为了在内存中表示温度数据，我们做出以下假设：

- 如果我们对某个月有任何读数，那么我们倾向于对该月有许多读数。
- 如果我们对某一天有任何读数，那么我们倾向于对该天有许多读数。

在这种情况下，将 Year 表示为 12 个 Month 的 vector、将 Month 表示为约 30 个 Day 的 vector、将 Day 表示为 24 个温度值（每小时一个）是有意义的。这简单且易于操作，适用于各种用途。因此，Day、Month 和 Year 是简单的数据结构，每个都有一个构造函数。由于我们计划在知道有哪些温度读数之前，先作为 Year 的一部分创建 Months 和 Days，因此我们需要一个“非读数”的概念，用于表示一天中尚未（或尚未）读取数据的小时。

```cpp
const int not_a_reading = -7777; // less than absolute zero
```

同样，我们注意到经常会有没有数据的月份，因此引入了“非月份”的概念来直接表示这种情况，而不是不得不搜索所有天数以确保没有数据潜伏在某处。

```cpp
const int not_a_month = -1;
```

然后三个关键类变为

```cpp
struct Day {
vector<double> temp = vector<double>(24,not_a_reading); // note: parentheses
};
```

也就是说，Day 拥有 24 小时的温度值，每个都初始化为 not_a_reading。

```cpp
struct Month { // a month of temperature readings
int month = not_a_month; // [0:11] January is 0
vector<Day> day = vector<Day>(32); // [1:31] one vector of readings per day
};
```

我们“浪费”了 day[0] 以保持代码简单。

```cpp
struct Year { // a year of temperature readings, organized by month
int year; // positive == A.D.
vector<Month> month = vector<Month>(12); // [0:11] January is 0
};
```

每个类基本上都是一个简单的“部分” vector，Month 和 Year 分别具有标识成员 month 和 year。

这里有几个“魔法常量”（例如，24、32 和 12）。我们在代码中尽量避免这种字面常量。这些常量非常基础（一年中的月份数量很少改变），并且不会在代码的其余部分中使用。然而，我们将它们保留在代码中，主要是为了提醒你“魔法常量”的问题；符号常量几乎总是更可取（§6.6.1）。用 32 表示一个月的天数肯定需要解释；32 在这里显然是“魔法”的。

为什么我们不写

```cpp
struct Day {
    vector<double> temp [24,not_a_reading]; // note: curly brackets
};
```

那会更简单，但不幸的是，我们会得到一个包含两个元素（24 和 -7777）的 vector。当我们想要为 vector 指定元素数量，而整数可以转换为元素类型时，我们不幸的是必须使用 ( ) 初始化器语法（§7.2.2）。

#### 9.9.2 读取结构化值

Reading 类仅用于读取输入，并且很简单：

```cpp
struct Reading {
    int day;
    int hour;
    double temperature;
};
```

```cpp
istream& operator>>(istream& is, Reading& r)
// read a temperature reading from is into r. format: ( 3 4 9.7 )
// check format, but don't bother with data validity
{
    char ch1;
    if (is>>ch1 && ch1!='(') { // could it be a Reading?
        is.unget();
        is.clear(ios::failbit);
        return is;
    }

    char ch2;
    if ((is >> r.day >> r.hour >> r.temperature >> ch2) && ch2!=')') // messed-up Reading?
        error("bad reading");
    return is;
}
```

基本上，我们检查格式是否看起来合理。如果不是，我们将文件状态设置为 fail() 并返回。这允许我们尝试以其他方式读取信息。另一方面，如果在读取一些数据后发现格式错误，以至于没有真正的恢复机会，我们就使用 error() 退出。

Month 的输入操作大致相同，只是它需要读取任意数量的 Readings，而不是一组固定的值（如 Reading 的 >> 所做的）：

```cpp
istream& operator>>(istream& is, Month& m)
// Read a month from into m. format: {month feb . . . }
{
    char ch = 0;
    if (is >> ch && ch != '{') {
        is.unget();
        is.clear(ios::failbit);    // we failed to read a Month
        return is;
    }

    string month_marker;
    string mm;
    is >> month_marker >> mm;
    if (is || month_marker != "month")
        error("bad start of month");
    m.month = month_to_int(mm);

    int duplicates = 0;
    int invalids = 0;
    for (Reading r; is >> r;) {
        if (is_valid(r)) {
            if (m.day[r.day].temp[r.hour] != not_a_reading)
                ++duplicates;
            m.day[r.day].temp[r.hour] = r.temperature;
        }
        else
            ++invalids;
    }
    if (invalids)
        error("invalid readings in month", invalids);
    if (duplicates)
        error("duplicate readings in month", duplicates);
    end_of_loop(is, "bad end of month");
    return is;
}
```

我们稍后会回到 month_to_int()；它将月份的符号表示法（例如 jun）转换为 [0:11] 范围内的数字。请注意使用 §9.8 中的 end_of_loop() 来检查终止符。我们统计无效和重复 Readings 的数量；有人可能会感兴趣。

Month 的 >> 在存储前会快速检查 Reading 是否合理：

```cpp
constexpr int implausible_min = -200;
constexpr int implausible_max = 200;
```

```cpp
bool is_valid(const Reading& r)
// a rough test
{
    if (r.day < 1 || 31 < r.day)
        return false;
    if (r.hour < 0 || 23 < r.hour)
        return false;
    if (r.temperature < implausible_min || implausible_max < r.temperature)
        return false;
    return true;
}
```

最后，我们可以读取 Years。Year 的 >> 与 Month 的 >> 相似：

```cpp
istream& operator>>(istream& is, Year& y)
// read a year from is into y. format: { year 1972 ... }
{
    char ch = 0;
    is >> ch;
    if (ch!='{') {
        is.unget();
        is.clear(ios::failbit);
        return is;
    }

    string year_marker;
    int yy = -1;
    is >> year_marker >> yy;
    if (is || year_marker!="year")
        error("bad start of year");
    y.year = yy;

    while(true) {     // get a clean m each time around
        Month m;
        if(!(is >> m)) break;
        y.month[m.month] = m;
    }

    end_of_loop(is, "bad end of year");
    return is;
}
```

我们更希望是“无聊地相似”而不仅仅是“相似”，但存在显著差异。看看读取循环。你是否期望类似下面的内容？

```
for (Month m; is >> m;)
    y.month[m.month] = m;
```

你可能应该期望，因为这是我们迄今编写的所有读取循环的方式。这实际上是我们最初写的，而且是错的。问题是 operator>>(istream& is, Month& m) 不会为 m 赋予一个全新的值；它只是将 Readings 的数据添加到 m 中。因此，重复的 is>>m 会不断向我们唯一的 m 中添加数据。哎呀！每个新月份都会得到该年所有先前月份的所有读数。我们需要每次执行 is>>m 时都读入一个全新的、干净的 Month。最简单的方法是将 m 的定义放在循环内部，以便每次循环时都对其进行初始化。替代方案是让 operator>>(istream& is, Month& m) 在读取前将 m 赋值为一个空 Month，或者让循环来做：

```cpp
for (Month m; is >> m;) {
    y.month[m.month] = m;
    m = Month{}; // "reinitialize" m
}
```

让我们尝试使用它：

```cpp
// open an input file:
cout << "Please enter input file name\n";
string iname;
cin >> iname;
ifstream ifs {iname};
if (!ifs) error("can't open input file",iname);

ifs.exceptions(ifs.exceptions()|ios::badbit); // throw for bad()
```

```cpp
// open an output file:
cout << "Please enter output file name\n";
string oname;
cin >> oname;
ofstream ofs {oname};
if (!ofs) error("can't open output file",oname);
```

```cpp
// read an arbitrary number of years:
vector<Year> ys;
while (true) {
    Year y; // get a freshly initialized Year each time around
    if (!(ifs>>y)) break;
    ys.push_back(y);
}
```

```cpp
cout << "<read> " << ys.size() << " years of readings\n";
```

```cpp
for (Year& y : ys)
    print_year(ofs,y);
```

我们将 print_year() 作为练习留给读者。





#### 9.9.3 更改表示

要使 Month >> 工作，我们需要提供一种读取月份符号表示的方法。为了对称，我们将提供一个使用符号表示的匹配写入。乏味的方法是编写一个 if 语句来转换：

```cpp
if (ss=="jan")
    m = 1;            // Months start at 1
else if (ss=="feb")
    m = 2;
...
```

这不仅乏味；它还将月份名称硬编码到代码中。最好将这些名称放在某个表中，这样即使我们需要更改符号表示，主程序也可以保持不变。我们决定将输入表示表示为一个 vector<string> 加上一个初始化函数和一个查找函数：

```cpp
vector<string> month_input_tbl = {
    "not a month","jan","feb","mar","apr","may","jun","jul","aug","sep","oct","nov","dec"
};
int month_to_int(string s)
// is s the name of a month? If so return its index [1:12] otherwise -1
{
    for (int i=1; i<13; ++i)
        if (month_input_tbl[i]==s)
            return i;
    return 0;
}
```

如果你在想：C++ 标准库确实提供了一种更简单的方法来做到这一点。有关 map<string,int>，请参见 §20.2。

当我们想要生成输出时，我们面临相反的问题。我们有一个表示月份的 int，并且希望打印一个符号表示。我们的解决方案在根本上是相似的，但我们不是使用一个表从字符串转换为 int，而是使用一个表从 int 转换为字符串：

```cpp
vector<string> month_print_tbl = {
    "not a month",
    "January", "February", "March", "April", "May", "June", "July",
    "August", "September", "October", "November", "December"
};
string int_to_month(int i)
// i months [1:12]
{
    if (i<1 || 12<i)
        error("bad month index");
    return month_print_tbl[i];
}
```

那么，你真的读完了所有这些代码和解释吗？还是说你的眼睛发直，直接跳到了结尾？请记住，学习编写好代码的最简单方法是阅读大量代码。信不信由你，我们在这个示例中使用的技术很简单，但如果没有帮助，要发现它们并不平凡。读取数据是基础。正确编写循环（正确初始化使用的每个变量）是基础。在表示之间转换是基础。也就是说，你将学会做这些事情。唯一的问题是你是否能学会把它们做好，以及你是否在失去太多睡眠之前学会了基本技术。

### 9.10 格式化

iostream 库——即 ISO C++ 标准库的输入/输出部分——为文本的输入和输出提供了一个统一且可扩展的框架。我们所说的“文本”是指几乎任何可以表示为字符序列的东西。因此，当我们谈论输入和输出时，我们可以将整数 1234 视为文本，因为我们可以使用字符 1、2、3 和 4 来写出它。迄今为止，我们一直假设对象的类型完全决定了其输入和输出的布局。这并不完全正确，而且也不够。例如，我们通常希望指定在输出时用于表示浮点数的位数（其精度）。本节介绍了几种我们可以根据需要定制输入和输出的方法。

人们对必须阅读的输出中看似微不足道的细节非常在意。例如，对于物理学家来说，1.25（保留小数点后两位）与 1.24670477 可能大不相同；对于会计师来说，（1.25）在法律上可能与（1.2467）不同，并且与 1.25 完全不同（在财务文档中，括号有时用于表示亏损，即负值）。作为程序员，我们的目标是使我们的输出尽可能清晰，并尽可能接近程序“消费者”的预期。输出流（ostreams）提供了多种方式来格式化内置类型的输出。对于用户定义的类型，由程序员定义合适的 << 操作。

I/O 的细节似乎是无限的。它们很可能确实如此，因为它们仅受人类创造力和任性的限制。例如，我们没有考虑自然语言所隐含的复杂性。英语中写作 12.35 的内容，在大多数欧洲语言中通常表示为 12,35。自然，C++ 标准库提供了处理该问题以及许多其他与自然语言相关的 I/O 方面的设施。你如何编写中文字符？你如何比较使用马拉雅拉姆字符编写的字符串？有答案，但它们远远超出了本书的范围。如果你需要知道，请查阅更专业或更高级的书籍以及库和系统文档。查找“locale”；这通常是用于处理自然语言差异的设施的术语。

![](img/6af7720f6819df1efc73b9c641320024_288_0.png)

另一种复杂性和灵活性的来源是缓冲：标准库 iostreams 依赖于一个称为 streambuf 的概念。对于使用 iostreams 进行高级工作——无论是出于性能还是功能——这些 streambufs 是不可避免的。如果你觉得需要定义自己的 ostreams 或将 iostreams 调整到新的数据源/接收器，请查找它们。

#### 9.10.1 整数 I/O

整数值可以以二进制（基数-2）、八进制（基数-8）、十进制（我们通常的基数-10 数字系统）和十六进制（基数-16）的形式文本输出。大多数输出使用十进制。十六进制常用于输出与硬件相关的信息。原因是十六进制数字精确地表示一个 4 位值。因此，两个十六进制数字可以用于表示 8 位字节的值，四个十六进制数字给出 2 字节的值（这通常是一个半字），八个十六进制数字可以表示 4 字节的值（这通常是 int 的大小）。当 C++ 的祖先 C 最初设计时（在 1970 年代），八进制常用于表示位模式，但现在很少使用。

```cpp
For example:
int x = 1234;
cout << x << ' ' << hex << x << ' ' << oct << x << ' ' << dec << x << '\n';
```

```
1234 – 4d2 – 2322 – 1234
```

符号 << hex 不输出值。相反，hex 通知流，任何进一步的整数值都应以十六进制显示。它们被称为操纵符，因为它们操纵流的状态。我们还有 dec 和 oct 操纵符。

> TRY THIS
> Output your birth year in decimal, hexadecimal, and octal form. Label each value.
> Line up your output in columns using the tab character. Now output your age.

默认情况下，>> 假设数字使用十进制表示法：

```cpp
int a = 0;
int b = 0;
int c = 0;
cin >> a >> hex >> b >> oct >> c;
cout << dec;
cout << a << ' ' << b << ' ' << c << '\n';
cout << hex;
cout << a << ' ' << b << ' ' << c << '\n';
```

字符 '\t' 称为“制表符”（“tabulation character”的缩写——机械打字机时代的遗留）。

如果你输入

```
1234 4d2 2322
```

```
1234 1234 1234
4d2 4d2 4d2
```

请注意，控制格式的运算符（例如 hex）是“粘性的”；也就是说，它们会一直保持直到被更改，因此我们可以为流设置一次，其效果将持续多次操作。我们不需要反复应用它们。

没有标准的 bin 操纵符来给我们二进制输出。如果我们想要二进制输出，我们必须自己编写一个或使用 format()（§9.10.6）。

#### 9.10.2 浮点数 I/O

在科学计算和许多其他领域，我们处理浮点值的格式化。它们使用 iostream 操纵符进行处理，方式与整数值非常相似。例如：

```cpp
constexpr double d = 1234.56789;

cout << "format: " << d << " - "
<< hexfloat << d << " - " // use hexadecimal notation for d
<< scientific << d << " - " // use 1.123e2 style format for d
<< fixed << d << " - " // use 123.456 style format for d
<< defaultfloat << d << '\n'; // use the default format for d
```

```
format: 1234.57 -0x.134a455844c6e7p+10 - 1.234568e+03 - 1234.567890 - 1234.57
```

基本的浮点输出格式化操纵符如下：

| 浮点格式 |
| --- |
| fixed 使用定点表示法 |
| scientific 使用尾数和指数表示法；尾数始终在 [1:10) 范围内；也就是说，小数点前只有一个非零数字 |
| defaultfloat 选择 fixed 或 scientific 以给出数值上最准确的表示 |
| hexfloat 使用带有十六进制尾数和指数的科学计数法 |

我们通常希望控制的一个关键属性是精度：即打印浮点数时使用的位数。精度定义为：

| 浮点精度 |
| --- |
| defaultfloat 精度是总位数 |
| scientific 精度是小数点后的位数 |
| fixed 精度是小数点后的位数 |

除非有理由不使用，否则请使用默认值（默认 defaultfloat 格式，精度为 6）。通常不使用的原因是“因为我们需要更高的输出精度”。

浮点数是四舍五入而不是简单截断，并且 precision() 不影响整数输出。例如：

```cpp
cout << "precision: " << d << " - " << setprecision(8) << d << " - " << setprecision(16) << d << '\n';
```

```
precision: 1234.57 - 1234.5679 - 1234.56789
```





当打印大量数字时，我们通常希望它们以整齐的行和列呈现。这可以通过使用 setw(n) 指定写入值的字段宽度来实现。例如：

```
cout << "width: " << d << " - " << setw(8) << d << " - " << setw(16) << d << '\n';
```

这将打印：

```
width: 1234.57 - 1234.57 - 1234.57
```

请注意，setw 仅应用于其后的数字或字符串。还有更多此类控制。如果你需要它们，请自行查阅。

#### 9.10.3 字符串 I/O

>> 运算符会根据给定类型的标准格式读入相应类型的对象。例如，当读入 int 时，>> 会一直读取直到遇到非数字字符；当读入 string 时，>> 会一直读取直到遇到空白字符。标准库 iostream 库还提供读取整行的功能。请看：

```
string name;
cin >> name;            // input: Dennis Ritchie
cout << name << '\n';   // output: Dennis
```

如果我们想一次性读取该行上的所有内容，并稍后决定如何格式化，该怎么办？可以使用 getline() 函数来实现。例如：

```
string name;
getline(cin, name);     // input: Dennis Ritchie
cout << name << '\n';   // output: Dennis Ritchie
```

现在我们得到了整行内容。为什么要这样做？一个好的回答是：“因为我们想做一些 >> 无法完成的事情。” 通常，答案很差：“因为用户输入了一整行。” 如果你想不出更好的理由，就坚持使用 >>，因为一旦你读入了整行，通常就需要以某种方式解析它。

#### 9.10.4 字符 I/O

通常，我们按照格式约定读取整数、浮点数、单词等。但是，我们可以——有时必须——下降到更低的抽象级别，逐个字符地读取。这更费力，但当我们逐个字符读取时，我们可以完全控制自己在做什么。考虑对表达式进行标记化（§5.8.2）。在那里，我们希望将 1+4<<x>=y/5 分离为十一个标记：

```
1 + 4 * x < = y / z + 5
```

我们可以使用 >> 来读取数字，但尝试将标识符读取为字符串会导致 x<=y 被读取为一个字符串（因为 < 和 = 不是空白字符），z+ 也会被读取为一个字符串（因为 + 也不是空白字符）。相反，我们可以编写：

```
for (char ch; cin.get(ch); ) {
    if (isspace(ch)) {
        // do nothing; i.e., skip whitespace (e.g. space or tab)
    }
    else if (isdigit(ch)) {
        // ... read a number ...
    }
    else if (isalpha(ch)) {
        // ... read an identifier ...
    }
    else { // ... deal with operators ...
    }
}
```

istream::get() 函数将单个字符读入其参数。它不会跳过空白字符。与 >> 类似，get() 返回其 istream 的引用，以便我们可以测试其状态。

当我们逐个字符读取时，通常希望对其进行分类：这个字符是数字吗？这个字符是大写字母吗？等等。有一组标准库函数可用于此：

| 字符分类 | |
| :--- | :--- |
| isspace(c) | c 是否为空白字符（' '、'\t'、'\n' 等）？ |
| isalpha(c) | c 是否为字母（"a..z"、"A..Z"）（注意：不包括 "_"）？ |
| isdigit(c) | c 是否为十进制数字（"0..9"）？ |
| isxdigit(c) | c 是否为十六进制数字（十进制数字或 'a'..'f' 或 'A'..'F'）？ |
| isupper(c) | c 是否为大写字母？ |
| islower(c) | c 是否为小写字母？ |
| isalnum(c) | c 是否为字母或十进制数字？ |
| iscntrl(c) | c 是否为控制字符（ASCII 0..31 和 127）？ |
| ispunct(c) | c 是否不是字母、数字、空白字符或不可见控制字符？ |
| isprint(c) | c 是否可打印（ASCII " ".."~"）？ |
| isgraph(c) | c 是否为 isspace(c) 或 isdigit(c) 或 ispunct(c)（注意：不包括空格）？ |

请注意，分类可以使用“或”运算符（||）组合。例如，isalnum(c) 表示 isalpha(c)||isdigit(c)；也就是说，“c 是字母还是数字？”

此外，标准库还提供两个有用的函数来消除大小写差异：

| 字符大小写 | |
| :--- | :--- |
| x=toupper(c) | x 变为 c 或 c 的大写等效字符 |
| x=tolower(c) | x 变为 c 或 c 的小写等效字符 |

当你希望忽略大小写差异时，这些函数很有用。例如，在用户输入中，Right、right 和 RIGHT 很可能表示同一意思（right 最可能是不幸地按下了大写锁定键的结果）。对这些字符串中的每个字符应用 tolower() 后，每个字符串都变为 right。我们可以对任意字符串这样做：

```
void tolower(string& s) // put s into lowercase
{
    for (char& x : s)
        x = tolower(x);
}
```

我们使用按引用传递（§7.4.5）来实际修改字符串。如果我们想保留旧字符串，可以编写一个函数来创建小写副本。优先使用 tolower() 而不是 toupper()，因为它在某些自然语言（如德语）的文本中效果更好，在德语中，并非每个小写字符都有大写等效字符。

检查字符串或输入流中单个字符的最常见原因可能是为了分隔项目；参见 §20.2。

#### 9.10.5 扩展 I/O

流 I/O 是可扩展的，因此我们可以为自己定义的（用户定义的）类型定义 <<（§9.7、§9.6）。幸运的是，标准库为相当多的类型定义了 << 和 >>。除了基本数字、字符串和字符之外，<< 还可以处理时间和日期。duration、time_point、year_month_day、weekday、month 和 zoned_time（§20.4、§20.4.1）。例如：

```
cout << "birthday" << November/28/2021 << '\n';
cout << "zt: " << zoned_time(current_zone(), system_clock::now()) << '\n';
```

这将产生：

```
birthday: 2021-11-28
zt: 2021-12-05 10:33:5.945638 EST
```

标准还为复数、位集（PPP2, §25.5.2）、错误代码、布尔值和指针定义了 <<（§15.3、§15.4）。

#### 9.10.6 format()

有人可靠地认为 printf() 是 C 语言中最流行的函数，也是 C 语言成功的重要因素。例如：

```
printf("an int %g and a string %s", 123, "Hello");
```

这种“格式字符串后跟参数”的风格从 BCPL 采纳到 C 语言，并被许多语言沿用。当然，printf() 一直是 C++ 标准库的一部分，但它缺乏类型安全性，也缺乏扩展性以处理用户定义的类型。

然而，标准库提供了一种类型安全且可扩展的 printf()-style 格式化机制。format() 函数生成一个字符串：

```
string s = format("Hello, {}!\n", val);
```

格式字符串中的普通字符会直接放入输出字符串。另一方面，由 { 和 } 分隔的字符指定了格式字符串后的参数如何插入到输出字符串中。最简单的格式字符串是空字符串。{} 会从参数列表中获取下一个参数，并根据其 << 默认值（如果有）插入。因此，如果 val 是 "World"，我们会得到经典的 "Hello, World!\n"。如果 val 是 127，我们会得到 "Hello, 127!\n"。

format() 最常见的用法是输出其结果：

```
cout << format("Hello, {}", val);
```

为了了解其工作原理，让我们先重复 (§9.10.1) 中的示例：

```
int x = 1234;
cout << format("{} - {:x} - {:o} - {:d} - {:b}", x, x, x, x);
```

这与 §9.10.1 中整数示例的输出相同，只是我添加了 b 用于二进制，而 ostream 不直接支持二进制：

```
1234 - 4d2 - 2322 - 1234 - 10011010010
```

格式指令前面带有冒号。整数格式化选项如下

- x: 十六进制
- o: 八进制
- d: 十进制
- b: 二进制
- none: d

格式字符串依赖于一整套小型编程语言来指定值的呈现方式。解释所有这些超出了本书的范围。如果你需要更多信息，请参阅一些更详细的来源，例如 https://en.cppreference.com/w/cpp/utility/format/format/。

对于浮点数，§9.10.2 中描述的选项由以下表示：

- a: 十六进制浮点数
- e: 科学计数法
- f: 定点
- g: 常规，精度为 6
- none: 常规，默认精度

例如：

```
constexpr double d = 1234.56789;
cout << format("format: {} - {:a} - {:e} - {:f} - {:g}", d, d, d, d, d);
```

这将打印：

```
format: 1234.5679 - 1.34a4584f6e7p+10 - 1.234568e+03 - 1234.567890 - 1234.57
```

我们还可以指定用于值的字符位置数量。§9.10.2 中的“宽度示例”可以这样写：

```
cout << format("width: {} - {:8} - {:20} -\n", d, d, d);
```

这将打印：

```
width: 1234.56789 - 1234.56789 - 1234.56789 -
```

精度由点后的数字指定：

```
cout << format("precision: {} - {:.8} - {:.20} -\n", d, d, d);




这将打印：
精度：1234.56789 - 1234.57 - 1234.567890000000034 -

你可以组合格式指令。例如：
cout << format("{:12} - {:12.8} - {:30.20e} - '\n', d, d, d);

### 试试看
看看最后一条语句打印什么，并解释一下。尝试其他格式。

### 9.11 字符串流

你可以将字符串用作 istream 的来源或 ostream 的目标。从字符串读取的 istream 称为 istringstream，而将写入的字符存储在字符串中的 ostream 称为 ostringstream。例如，istringstream 可用于从格式化字符串中提取值：

```cpp
Point get_coordinates(const string& s) // extract {x,y} from "(x,y)"
{
    istringstream is{s}; // make a stream so that we can read from s
    Point xy;
    char left_paren, ch, right_paren;
    is >> left_paren >> xy.x >> ch >> xy.y >> right_paren;
    if (!is || left_paren != '(' || ch != ',' || right_paren != ')')
        error("format error: ",s);
    return xy;
}
```

```cpp
// testing:
auto c1 = get_coordinates("2.3");
auto c2 = get_coordinates(" 200, 300 ");
auto c3 = get_coordinates("100,400"); // will call error()
```

如果尝试读取超过 istream 字符串末尾的内容，istream 将进入 eof() 状态。这意味着我们可以对 istringstream 使用“通常的输入循环”；istringstream 确实是一种 istream。

字符串流通常用于将实际 I/O 与处理分开。例如，get_coordinates() 的字符串参数通常源自文件（例如 Web 日志）、GUI 库或键盘。同样，我们在 my_code() 中组合的消息最终会写入屏幕的某个区域。

ostringstream 的一个简单用途是通过连接来构建字符串。例如：

```cpp
int seq_no = get_next_number(); // get the number of a log file
ostringstream name;
name << "myfile" << seq_no << ".log"; // e.g., myfile17.log
ofstream logfile(name.str()); // e.g., open myfile17.log
```

对于日志文件，人们通常希望文件名长度固定。在这种情况下，我们可以用适当数量的前导零来填充文件名：

```cpp
name << "myfile" << setw(6) << setfill('0') << seq_no << ".log"; // i.e., myfile000017.log
```

是的，外部约束会使 I/O 变得混乱。

通常，我们用字符串初始化 istream，然后使用输入操作从该字符串读取字符。相反，我们通常将 ostringstream 初始化为空字符串，然后使用输出操作填充它。

## 练习

- [1] 创建一个名为 Test_Output.cpp 的程序。声明一个整数 birth_year 并将其赋值为你出生的年份。

- [2] 以十进制、十六进制和八进制形式输出你的 birth_year。

- [3] 为每个值标记所使用的进制名称。

- [4] 你是否使用制表符将输出对齐成列？如果没有，请这样做。

- [5] 现在输出你的年龄。

- [6] 出现问题了吗？发生了什么？将输出修复为十进制。

- [7] 回到第 2 题，使你的输出为每个输出显示进制。

- [8] 尝试以八进制、十六进制等读取：
  ```cpp
  cin >> a >> oct >> b >> hex >> c >> d;
  cout << a << "\t" << b << "\t" << c << "\t" << d << "\n";
  ```
  使用以下输入运行此代码：
  ```
  1234 1234 1234 1234
  ```
  解释结果。

- [9] 编写一些代码，三次打印数字 1234567.89，首先使用 defaultfloat，然后是 fixed，最后是 scientific 形式。哪种输出形式为用户提供了最准确的表示？解释原因？

- [10] 制作一个简单的表格，包括你自己和至少五位朋友的姓、名、电话号码和电子邮件地址。使用字符串保存所有值，即使是电话号码。尝试不同的字段宽度，直到你对表格的呈现效果满意为止。

- [11] 定义一个名为 Point 的数据类型，它具有两个坐标成员 x 和 y。如 §9.3.1 中所讨论，为 Point 定义 << 和 >>。

- [12] 使用 §9.3.1 中的代码和讨论，提示用户输入七个 (x,y) 对。在输入数据时，将其存储在名为 original_points 的 vector<Point> 中。

- [13] 打印 original_points 中的数据以查看其外观。

- [14] 打开一个 ofstream 并将每个点输出到名为 mydata.txt 的文件。我们建议使用 .txt 后缀，以便如果你使用 Windows，可以更轻松地用普通文本编辑器查看数据。

- [15] 为 mydata.txt 打开一个 ifstream。从 mydata.txt 读取数据并将其存储在名为 processed_points 的新 vector 中。

- [16] 打印两个 vector 中的数据元素。

- [17] 比较两个 vector，如果元素数量或元素值不同，则打印 "出了点问题！"。

## 复习

- [1] 为什么 I/O 对程序员来说很棘手？

- [2] 符号 << hex 有什么作用？

- [3] 十六进制数在计算机科学中用于什么？为什么？

- [4] 列出一些你可能希望为格式化整数输出实现的选项。

- [5] 什么是操纵符？

- [6] 浮点值的默认输出格式是什么？

- [7] 解释 setprecision() 和 setw() 的作用。

- [8] 以下哪些操纵符不会“粘住”：hex, scientific, setprecision(), setw()？

- [9] 在 format() 中，如何指定参数在输出中的位置？

- [10] 举出两个 stringstream 有用的例子。

- [11] 在什么情况下你会更倾向于使用面向行的输入而不是类型特定的输入？

- [12] isalnum(c) 有什么作用？

- [13] 在处理输入和输出时，大多数现代计算机如何处理各种设备？

- [14] 从根本上说，istream 做什么？

- [15] 从根本上说，ostream 做什么？

- [16] 从根本上说，什么是文件？

- [17] 什么是文件格式？

- [18] 列出四种可能需要程序进行 I/O 的不同类型的设备。

- [19] 读取文件的四个步骤是什么？

- [20] 写入文件的四个步骤是什么？

- [21] 列出并定义四种流状态。

- [22] 讨论如何解决以下输入问题：
  a. 用户输入超出范围的值
  b. 没有获取到值（文件结束）
  c. 用户输入了错误类型的内容

- [23] 输入通常比输出难在哪里？

- [24] 输出通常比输入难在哪里？

- [25] 我们为什么（通常）希望将输入和输出与计算分开？

- [26] istream 成员函数 clear() 的两个最常见用途是什么？

- [27] 对于用户定义的类型 X，<< 和 >> 的通常函数声明是什么？

- [28] 在 format() 中，如何指定参数插入到格式字符串的哪个位置？

- [29] 在 format() 中，十进制值的进制表示法是什么？

- [30] 在 format() 中，如何指定浮点值的精度？

## 术语

| 二进制 | 十六进制 | 八进制 | getline() |
|---|---|---|---|
| 字符分类 | 输出格式化 | 十进制 | 面向行的输入 |
| defaultfloat | 操纵符 | scientific | get() |
| setprecision() | fixed | << | >> |
| bad() | good() | ostream | 缓冲区 |
| ifstream | 输出设备 | clear() | 输入设备 |
| 输出运算符 | close() | 输入运算符 | 流状态 |
| 设备驱动程序 | iostream | 结构化文件 | eof() |
| istream | 终止符 | fail() | ofstream |
| unget() | 文件 | open() | format() |
| tolower() | setw() | setfill() | isdigit() |
| isalpha() | | | |

## 习题

- [1] 编写一个程序，读取文本文件并将其输入转换为全小写，生成一个新文件。

- [2] 编写一个程序，给定文件名和一个单词，输出包含该单词的每一行及其行号。提示：getline()。

- [3] 编写一个程序，从文件中删除所有元音字母（“去元音”）。例如，Once upon a time! 变成 nc pn tm!。出乎意料的是，结果通常仍然可读；试着在你的朋友身上试试。

- [4] 编写一个名为 multi_input.cpp 的程序，提示用户输入若干整数，可以是八进制、十进制或十六进制的任意组合，使用 0 和 0x 进制前缀；正确解释这些数字；并将它们转换为十进制形式。然后你的程序应该以适当间距的列输出这些值，如：
  ```
  0x43 hexadecimal converts to 67 decimal
  0123 octal converts to 83 decimal
  65 decimal converts to 65 decimal
  ```

- [5] 编写一个程序，读取字符串，并为每个字符串输出每个字符的字符分类，分类定义如 §9.10.3 中介绍的字符分类函数所示。请注意，一个字符可以有多个分类（例如，x 既是字母也是字母数字字符）。

- [6] 编写一个程序，将标点符号替换为空白字符。请考虑 .（句点）;（分号）,（逗号）?（问号）-（破折号）'（单引号）等标点字符。不修改一对双引号 "" 内的字符。例如，-- don't use the as-if rule. 变成 -- don t use the as if rule 。

- [7] 修改上一题的程序，使其将 don't 替换为 do not，can't 替换为 cannot，等等；保留单词内的连字符完整（这样我们就得到 -- do not use the as-if rule ）；并将所有字符转换为小写。

- [8] 使用上一题的程序制作一个单词的排序列表。在多页文本文件上运行结果，查看结果，看看是否可以改进程序以制作一个

更好的列表。

- [9] 编写一个函数 `vector<string> split(const string& s)`，它返回一个由参数 `s` 中以空白字符分隔的子字符串组成的 `vector`。

- [10] 编写一个函数 `vector<string> split(const string& s, const string& w)`，它返回一个由参数 `s` 中以空白字符分隔的子字符串组成的 `vector`，其中空白字符定义为“普通空白字符”加上 `w` 中的字符。

- [11] 反转文本文件中字符的顺序。例如，`asdfghjkl` 变为 `lkjhgfdsa`。
警告：没有真正优秀、可移植且高效的方法来逆向读取文件。

- [12] 反转文件中单词（定义为以空白字符分隔的字符串）的顺序。例如，`Norwegian Blue parrot` 变为 `parrot Blue Norwegian`。假设文件中的所有字符串都能一次性装入内存。

- [13] 编写一个程序，读取文本文件并输出文件中每个字符分类（§9.10.3）的字符数量。

- [14] 编写一个程序，读取一个包含以空白字符分隔的数字的文件，并输出一个数字文件，使用科学计数法格式和精度 8，每行四个字段，每个字段 20 个字符。

- [15] 编写一个程序，读取一个包含以空白字符分隔的数字的文件，并按顺序（最小值优先）输出它们，每行一个值。每个值只写一次，如果出现多次，则在其行上写出其出现次数。例如，`7 5 5 7 3 117 5` 应给出

```
3
5 3
7 2
117
```

- [16] 编写一个程序，计算包含以空白字符分隔的整数的文件中所有数字的总和。

- [17] 编写一个程序，创建一个以 §9.3.2 中定义的温度 `Reading` 类型形式的数据文件。为进行测试，向文件中填充至少 50 个“温度读数”。将此程序命名为 `store_temps.cpp`，它创建的文件命名为 `raw_temps.txt`。

- [18] 编写一个程序，将练习 2 中创建的 `raw_temps.txt` 的数据读入 vector，然后计算数据集中的平均温度和中位温度。将此程序命名为 `temp_stats.cpp`。

- [19] 修改练习 2 中的 `store_temps.cpp` 程序，以包含摄氏温度的后缀 `c` 或华氏温度的后缀 `f`。然后修改 `temp_stats.cpp` 程序来测试每个温度，在将其放入 vector 之前将摄氏度读数转换为华氏度。

- [20] 编写 §9.9.2 中提到的函数 `print_year()`。

- [21] 定义一个 `Roman_int` 类，用于保存罗马数字（作为 `int`），并带有 `<<` 和 `>>`。为 `Roman_int` 提供一个 `as_int()` 成员，返回 `int` 值，这样如果 `r` 是一个 `Roman_int`，我们就可以写 `cout << "Roman" << r << " equals " << r.as_int() << '\n';`。

- [22] 制作第 6 章计算器的一个版本，它接受罗马数字而不是通常的阿拉伯数字，例如，`XXI + CIV = CXXV`。

- [23] 编写一个程序，接受两个文件名，并生成一个新文件，该文件是第一个文件的内容后跟第二个文件的内容；即，该程序将两个文件连接起来。

- [24] 编写一个程序，接受两个包含已排序的以空白字符分隔的单词的文件，并将它们合并，保持顺序。

- [25] 向第 6 章的计算器添加一个命令 `x`，使其从文件 `x` 获取输入。向计算器添加一个命令 `y`，使其将其输出（标准输出和错误输出）写入文件 `y`。根据 §6.3 的想法编写一组测试用例，并使用它来测试计算器。讨论你将如何使用这些命令进行测试。

- [26] 编写一个程序，计算文本文件中所有以空白字符分隔的整数的总和。例如，`bears: 17 elephants 9 end` 应输出 26。

## 后记

大量计算工作涉及将大量数据从一个地方移动到另一个地方，例如，将文本从文件复制到屏幕，或将音乐从计算机移动到 MP3 播放器。在传输过程中，通常需要对数据进行某种转换。iostream 库是处理许多此类任务的一种方式，其中数据可以被视为一系列值（流）。输入和输出可能是常见编程任务中出人意料的大部分。这部分是因为我们（或我们的程序）需要大量数据，部分是因为数据进入系统的点是可能发生大量错误的地方。因此，我们必须努力保持 I/O 简单，并尽量降低坏数据“溜进”我们系统的机会。

输入和输出很混乱，因为我们的人类品味和惯例并未遵循简单陈述的规则和直接的数学定律。作为程序员，我们很少处于可以规定用户必须偏离其偏好的位置，即使处于该位置，我们通常也不应自大到认为自己能提供比经过数十年或数百年积累的惯例更优的替代方案。因此，我们必须预期、接受并适应输入和输出的某种混乱，同时仍努力保持程序尽可能简单——但不能过于简单。

## 显示模型

> 那时世界是黑白的。
> 直到 20 世纪 30 年代某个时候
> 才变成彩色。
> -卡尔文的爸爸

本章介绍了一个显示模型（GUI 的输出部分），并给出了使用示例以及屏幕坐标、线条和颜色等基本概念。Line、Lines、Polygons、Axis 和 Text 是 Shapes 的示例。Shape 是内存中的一个对象，我们可以在屏幕上显示和操作它。接下来的两章将进一步探讨这些类，其中第 11 章侧重于其实现，第 12 章侧重于设计问题。

- §10.1 为什么使用图形？
- §10.2 显示模型
- §10.3 第一个示例
- §10.4 使用 GUI 库
- §10.5 坐标
- §10.6 形状
- §10.7 使用 Shape 原语
- 图形头文件和 main；Axis；绘制函数：Polygons：Rectangles：Fill；
- Text：Images：以及更多内容
- §10.8 运行第一个示例
- 源文件：将所有内容整合在一起

### 10.1 为什么使用图形？

我们为什么要花四章篇幅讲图形，一章讲 GUI（图形用户界面）？毕竟，这是一本关于编程的书，而不是一本图形书。有大量有趣的软件主题我们不讨论，在图形主题上我们最多只能浅尝辄止。那么，“为什么使用图形？”基本上，图形是一个允许我们探索软件设计、编程和编程语言设施中几个重要领域的学科：

- * 图形很有用。编程远不止图形，软件远不止通过 GUI 操作的代码。然而，在许多领域，良好的图形要么是必不可少的，要么是非常重要的。例如，如果没有绘制数据的能力，我们不会想去研究科学计算、数据分析或几乎任何定量学科。第 13 章提供了用于绘制数据的简单（但通用）设施。还要考虑浏览器、游戏、动画、科学可视化、手机和控制显示器。

- * 图形很有趣。在很少的计算领域中，一段代码的效果能像图形这样立即显而易见，并且——当最终摆脱 bug 后——如此令人愉悦。即使图形没有用处，我们也会忍不住想玩弄它！

- * 图形提供了大量有趣的代码可供阅读。学习编程的一部分是阅读大量代码，以了解良好代码的样子。同样，成为一名优秀的英文写作者的方法是阅读大量书籍、文章和高质量报纸。由于屏幕上所见与程序中所写之间存在直接对应关系，简单的图形代码比大多数同等复杂度的代码更易读。本章将证明，在几分钟的介绍后，你就可以阅读图形代码；第 11 章将演示在再花几个小时后，你如何编写它。

- * 图形是设计示例的丰富来源。实际上，设计和实现一个良好的图形和 GUI 库很困难。图形是设计决策和设计技术的具体且实用示例的非常丰富的来源。设计类、设计函数、将软件分离为层（抽象层）以及构建库等一些最有用的技术，可以用相对较少的图形和 GUI 代码来阐明。

- * 图形为通常称为面向对象编程及其支持的语言特性提供了良好的介绍。尽管有相反的传言，面向对象编程并非为了能够进行图形处理而发明的（参见 PPP2 §22.2.3），但它很快就被应用于此，而图形提供了一些最易于理解和最具体的面向对象设计示例。

- * 图形的一些关键概念并非平凡。因此，它们值得教授，而不是留给你自己的主动性（和耐心）去寻找信息。如果我们不展示图形和 GUI 是如何完成的，你可能会将它们视为“魔法”，从而违反了本书的一个基本目标。

### 10.2 显示模型

iostream 库面向读写字符流，这些字符流可能出现在数值列表或书籍中。对图形位置概念的唯一直接支持是换行符和制表符。你可以嵌入颜色和二维


位置等，全部排列在一个一维字符流中。这就是 Troff、TeX、Word、Markup、HTML 和 XML 等布局（排版、“标记”）语言（及其相关的图形包）所做的。例如：

```
<h2>
<h2>
Organization
<h2>
This list is organized in three parts:
<ul>
<li><b>Proposals</b>, numbered EPDdd, ...</li>
<li><b>Issues</b>, numbered EIdd, ...</li>
<li><b>Suggestions</b>, numbered ESddd, ...</li>
</ul>
<p>
We try to ...
<p>
```

这是一段 HTML 代码，用于指定标题（<h2> ... </h2>）、带列表项（<li> ... </li>）的列表（<ul> ... </ul>）以及段落（<p>）。我们省略了大部分实际文本，因为这里无关紧要。关键在于，你可以用纯文本表达布局概念，但所写字符与屏幕上显示内容之间的联系是间接的，由解释这些“标记”命令的程序控制。这种技术从根本上说很简单且非常有用（你读到的几乎所有东西都是用它们制作的），但它们也有局限性。

在本章和接下来的四章中，我们将介绍一种替代方案：一种直接面向计算机屏幕的图形和图形用户界面概念。基本概念本质上是图形的（且是二维的，适应计算机屏幕的矩形区域），例如坐标、线条、矩形和圆。从编程角度来看，目标是内存中的对象与屏幕上的图像之间建立直接对应关系。

基本模型如下：我们使用图形系统提供的基本对象（例如线条）来组合对象。我们将这些图形对象“附加”到表示物理屏幕的窗口对象上。一个我们可以将其视为显示本身、视为“显示引擎”、视为“我们的图形库”、视为“GUI 库”，甚至（幽默地说）视为“坐在屏幕后面的小矮人”的程序，然后获取我们附加到窗口上的对象并将其绘制到屏幕上：

![](img/6af7720f6819df1efc73b9c641320024_303_0.png)

“显示引擎”在屏幕上绘制线条、在屏幕上放置文本字符串、为屏幕区域着色，等等。为简单起见，我们将使用“我们的 GUI 库”甚至“系统”这两个短语来指代显示引擎，尽管我们的 GUI 库所做的远不止绘制对象。就像我们的代码让 GUI 库为我们完成大部分工作一样，GUI 库也将其大部分工作委托给操作系统。

### 10.3 第一个示例

我们的任务是定义类，从中创建我们想要在屏幕上看到的对象。例如，我们可能希望将图表绘制为一系列连接的线条。下面是一个非常简单版本的小程序：

```cpp
#include "Simple_window.h"    // get access to our window library
#include "Graph.h"            // get access to our graphics library facilities

int main()
{
    using namespace Graph_lib;    // our graphics facilities are in Graph_lib

    Application app;            // start a Graphics/GUI application

    Point tl (900,500);          // to become top left corner of window

    Simple_window win (tl,600,400,"Canvas");    // make a simple window

    Polygon poly;               // make a shape (a polygon)
    poly.add(Point(300,200));   // add a point
    poly.add(Point(350,100));   // add another point
    poly.add(Point(400,200));   // add a third point
    poly.set_color(Color::red); // adjust properties of poly

    win.attach (poly);          // connect poly to the window
    win.wait_for_button();      // give control to the display engine
}
```

运行此程序时，屏幕大致如下所示：

![](img/6af7720f6819df1efc73b9c641320024_304_0.png)

在我们窗口的背景中，我们看到一个笔记本电脑屏幕（为此次场景进行了整理）。对于对无关细节感到好奇的人，我们可以告诉你，我的背景是丹麦画家 Peder Severin Krøyer 的一幅著名画作。画中的女士是 Anna Ancher 和 Marie Krøyer，两位著名画家。如果你仔细看，会注意到我们正在运行 Microsoft C++ 编译器，但我们也同样可以使用其他编译器（例如 GCC 或 Clang）。让我们逐行浏览程序，看看做了什么。

首先，我们 #include 我们的图形接口库：

```cpp
#include "Simple_window.h" // get access to our window library
#include "Graph.h" // get access to our graphics library facilities
```

为什么我们不使用模块 Graph_lib（§7.7.1）？原因之一是，在编写本书时，并非所有实现都能使用模块来完成这项相对复杂的任务。例如，我们用来实现图形库的系统 Qt，使用头文件（§7.7.2）导出其功能。另一个原因是，外面有大量使用头文件（§7.7.2）的 C++ 代码，我们需要在某个地方展示一个现实的示例。

然后，在 main() 中，我们首先告诉编译器，我们的图形功能位于 Graph_lib 中：

```cpp
using namespace Graph_lib; // our graphics facilities are in Graph_lib
```

然后启动我们的显示引擎（§10.2）：

```cpp
Application app; // start a Graphics/GUI application
```

然后，我们定义一个点，将其用作窗口的左上角：

```cpp
Point tl(100,500); // to become top left corner of window
```

接下来，我们在屏幕上编写一个窗口：

```cpp
Simple_window win(tl,600,400,"Canvas"); // make a simple window
```

我们使用名为 Simple_window 的类来表示我们 Graph_lib 接口库中的窗口。这个特定 Simple_window 的名称是 win；也就是说，win 是 Simple_window 类的一个变量。win 的初始化列表以要用作左上角的点 tl 开始，后跟 600 和 400。它们分别是窗口在屏幕上显示的宽度和高度，单位为像素。我们将在后面详细说明，但这里的主要观点是，我们通过给出宽度和高度来指定一个矩形。字符串“Canvas”用于标记窗口。如果你观察，可以在窗口框架的左上角看到单词 Canvas。

接下来，我们将一个对象放入窗口中：

```cpp
Polygon poly; // make a shape (a polygon)
poly.add(Point(300,200)); // add a point
poly.add(Point(350,100)); // add another point
poly.add(Point(400,200)); // add a third point
```

我们定义一个多边形 poly，然后向其中添加点。在我们的图形库中，Polygon 初始为空，我们可以向其中添加任意数量的点。由于我们添加了三个点，因此得到一个三角形。点只是一对值，给出窗口内的 x 和 y（水平和垂直）坐标。

只是为了炫耀，我们随后将多边形的线条涂成红色：

```cpp
poly.set_color(Color::red); // adjust properties of poly
```

最后，我们将 poly 附加到我们的窗口 win 上：

```cpp
win.attach(poly); // connect poly to the window
```

如果程序运行不够快，你会注意到到目前为止屏幕上什么都没发生：完全没有。我们创建了一个窗口（确切地说，是 Simple_window 类的一个对象），创建了一个多边形（名为 poly），将该多边形涂成红色（Color::red），并将其附加到窗口（名为 win），但我们尚未要求将该窗口显示在屏幕上。这是由程序的最后一行完成的：

```cpp
win.wait_for_button(); // give control to the display engine
```

要使 GUI 系统在屏幕上显示对象，必须将控制权交给“系统”。我们的 wait_for_button() 完成此操作，并且在继续之前还会等待你“按下”（“单击”）Simple_window 右上角的“Next”按钮。这给了你一个机会，在程序结束并关闭窗口之前查看窗口。当你按下按钮时，程序终止，关闭窗口。

在其余的图形和 GUI 章节中，我们消除窗口周围的干扰，仅显示窗口本身。

![](img/6af7720f6819df1efc73b9c641320024_306_0.png)

你会注意到我们稍微“作弊”了。那个标记为“Next”的按钮从何而来？我们将其内置到了 Simple_window 类中。在第 14 章中，我们将从 Simple_window 过渡到“普通”Window，它没有内置任何可能多余的功能，并展示如何编写自己的代码来控制与窗口的交互。

在接下来的三章中，我们将简单地使用那个“Next”按钮，在想要分阶段（“逐帧”）显示信息时，从一个“显示”转到下一个“显示”。

本章和后续章节中的图片是在 Microsoft Windows 系统上制作的，因此你可以“免费”获得右上角的通常三个按钮。这很有用：如果你的程序陷入真正的混乱（在调试过程中肯定有时会这样），你可以通过点击 X 来终止它。





### 10.4 使用 GUI 库

在本书中，我们不会直接使用操作系统的图形和 GUI（图形用户界面）设施。这样做会将我们的程序限制在单一操作系统上运行，还会迫使我们直接处理大量混乱的细节。与文本 I/O 一样，我们将使用一个库来平滑操作系统差异、I/O 设备差异等，并简化我们的代码。不幸的是，C++ 不像提供标准流 I/O 库那样提供标准 GUI 库，因此我们使用众多可用的 C++ GUI 库中的一个。为了不让你直接绑定到其中某个 GUI 库，并避免你一次性面对 GUI 库的全部复杂性，我们使用一组简单的接口类，这些类可以用几百行代码针对几乎任何 GUI 库实现。

我们目前（间接）使用的 GUI 工具包名为 Qt，来自 www.qt.io。只要 Qt 可用（Windows、Mac、Linux、许多嵌入式系统、手机、浏览器等），我们的代码就可移植。我们的接口类也可以使用其他工具包重新实现，因此使用它们的代码可能更具可移植性。

我们的接口类所呈现的编程模型远比常见工具包提供的简单。例如，我们完整的图形和 GUI 接口库大约有 600 行 C++ 代码，而 Qt 文档则有数千页。你可以从 www.qt.io 下载 Qt，但我们暂时不建议你这样做。你可以先不用那么详细地下载。第 10 章 – 第 14 章中介绍的一般思想可以与任何流行的 GUI 工具包一起使用。我们当然会解释我们的接口类如何映射到 Qt，以便你（最终）了解在必要时如何直接使用它（以及类似的工具包）。

我们可以这样说明我们的“图形世界”的各个部分：

![](img/6af7720f6819df1efc73b9c641320024_307_0.png)

我们的接口类提供了一个简单且可用户扩展的二维图形基本概念，对颜色的使用支持有限。为了驱动这一点，我们介绍了一种基于“回调”函数的简单 GUI 概念，这些函数由屏幕上用户定义的按钮等触发（第 14 章）。

### 10.5 坐标

计算机屏幕是由像素组成的矩形区域。像素是一个可以赋予某种颜色的微小点。在程序中对屏幕建模最常见的方式是将其视为一个像素矩形。每个像素由一个 x（水平）坐标和一个 y（垂直）坐标标识。x 坐标从 0 开始，表示最左侧的像素，并向右增加到最右侧像素。y 坐标从 0 开始，表示最顶端的像素，并向下增加到最底端像素：

![](img/6af7720f6819df1efc73b9c641320024_308_0.png)

请注意，y 坐标是“向下增长”的。尤其是数学家，会觉得这很奇怪，但屏幕（和窗口）有多种尺寸，左上角点几乎是它们共有的全部特征。

可用像素的数量取决于屏幕，差异很大（例如，600×1024、1280×1024、1920×1080、2412×1080 和 2880×1920）。

在使用屏幕与计算机交互的上下文中，窗口是屏幕上专用于某个特定目的并由程序控制的矩形区域。窗口的寻址方式与屏幕完全相同。基本上，我们将窗口视为一个小屏幕。例如，当我们说

```
Simple_window win (tl,600,400,"Canvas");
```

我们请求了一个宽 600 像素、高 400 像素的矩形区域，可以按 0–599（从左到右）和 0–399（从上到下）寻址。窗口中可绘图的区域通常称为画布。600×400 区域指的是窗口的“内部”，即系统提供的框架内的区域；它不包括系统用于标题栏、退出按钮等的空间。

### 10.6 图形

我们用于在屏幕上绘图的基本工具箱由大约十几个类组成，包括：

![](img/6af7720f6819df1efc73b9c641320024_309_0.png)

箭头表示指向的类可以在需要所指向的类的地方使用。例如，Polygon 可以在需要 Shape 的地方使用；也就是说，Polygon 是一种 Shape。

- 我们将首先介绍和使用
- Simple_window, Window
- Shape, Text, Polygon, Line, Lines, Rectangle, Function, Circle, Ellipse 等
- Color, Line_style, Point
- Axis

稍后（第 14 章），我们将添加 GUI（用户交互）类：

- Button, In_box, Menu 等

我们可以轻松添加更多类（某种意义上的“轻松”），例如

- Spline, Grid, Block_chart, Pie_chart 等

然而，定义或描述一个具有所有设施的完整 GUI 框架超出了本书的范围。

### 10.7 使用 Shape 原语

在本节中，我们将带你了解我们图形库的一些基础设施：Simple_window、Window、Shape、Text、Polygon、Line、Lines、Rectangle、Color、Line_style、Point、Axis。目的是让你大致了解可以使用这些设施做什么，但尚未详细理解其中任何一个类。在接下来的章节中，我们将探讨每个类的设计。

我们现在将逐行讲解一个简单的程序，解释代码并展示每行在屏幕上的效果。当你运行程序时，你会看到当我们向窗口添加图形并修改现有图形时，图像如何变化。基本上，我们是通过查看程序的执行过程来“动画化”代码的进度。

#### 10.7.1 Axis

一个几乎空白的窗口不太有趣，所以我们最好添加一些信息。我们想显示什么？只是为了提醒你图形不仅仅是娱乐，我们将从一些严肃且有些复杂的东西开始，即坐标轴。没有坐标轴的图表通常是一种耻辱。没有坐标轴，你根本不知道数据代表什么。也许你在某些伴随文本中解释了一切，但添加坐标轴要安全得多；人们通常不阅读解释，而且一个漂亮的图形表示常常与其原始上下文分离。因此，图表需要坐标轴：

```
Axis xa (Axis::x, Point(20,300), 280, 10, "x axis"); // make an Axis
// an Axis is a kind of Shape
// Axis::x means horizontal
// starting at (20,300)
// 280 pixels long
// with 10 "notches"
// label the axis "x axis"
```

```
win.attach(xa);
win.set_label("x Axis"); // re-label the window
win.wait_for_button(); // display!
```

操作顺序是：创建坐标轴对象，将其添加到窗口，最后显示它：

![](img/6af7720f6819df1efc73b9c641320024_310_0.png)

我们可以看到 Axis::x 是一条水平线。我们看到所需数量的“刻度”（10）和标签“x axis”。通常，标签会解释坐标轴和刻度代表什么。自然，我们选择将 x 轴放在窗口底部附近。在实际生活中，我们会用符号常量表示高度和宽度，这样我们就可以将“底部上方”表示为类似 y_max-bottom_margin 的东西，而不是“魔法常量”，例如 300（§3.3.1，§13.6.3）。

为了帮助识别我们的输出，我们使用 Window 的成员函数 set_label() 将屏幕重新标记为 X axis。

现在，让我们添加一个 y 轴：

```
Axis ya (Axis::y, Point(20,300), 280, 10, "y axis");
ya.set_color(Color::cyan); // choose a color for the y axis
ya.label_set_color(Color::dark_red); // choose a color for the text
win.attach(ya);
win.set_label("Y axis");
win.wait_for_button();         // display!
```

仅为了展示一些功能，我们将 y 轴着色为青色，标签着色为深红色。

![](img/6af7720f6819df1efc73b9c641320024_311_0.png)

我们实际上并不认为为 x 轴和 y 轴使用不同颜色是个好主意。我们只是想向你展示如何设置图形及其各个元素的颜色。使用大量颜色不一定是个好主意。特别是，初学者往往对颜色的热情多于品味。

#### 10.7.2 Graphing a function

接下来呢？我们现在有一个带有坐标轴的窗口，所以绘制函数似乎是个好主意。我们创建一个表示正弦函数的图形并将其附加：

```
double dsin(double d) { return sin(d); } // close the right sin() (§13.3)

Function sine (dsin,0,100,Point(20,150),1000,50,50); // sine curve
// plot sin() in the range [0:100] with (0,0) at (20,150)
// using 1000 points; scale x values *50, scale y values *50

win.attach(sine);
win.set_label("Sine");
win.wait_for_button();
```

在这里，名为 sine 的 Function 将使用标准库函数 sin(double) 生成值来绘制正弦曲线。我们将在 §13.3 中解释如何绘制函数的细节。目前，只需注意



要绘制一个函数，我们需要说明它从哪里开始（一个 Point），以及我们希望看到它的输入值集合（一个范围），还需要提供一些关于如何将这些信息压缩到我们的窗口中的信息（缩放）：

![](img/6af7720f6819df1efc73b9c641320024_312_0.png)

注意，当曲线碰到窗口边缘时会直接停止。绘制在窗口矩形之外的点会被 GUI 系统简单地忽略，永远不会显示。

#### 10.7.3 多边形

绘制的函数是数据展示的一个示例。我们将在第 11 章中看到更多相关内容。不过，我们也可以在窗口中绘制不同种类的对象；几何图形。我们使用几何图形进行图形说明，指示用户交互元素（例如按钮），并通常使我们的展示更有趣。Polygon 由一系列点定义，Polygon 类通过线条连接这些点。第一条线连接第一个点到第二个点，第二条线连接第二个点到第三个点，最后一条线连接最后一个点到第一个点。

```
sine.set_color(Color::blue);        // we changed our mind about sine's color

Polygon poly;                     // a polygon: a Polygon is a kind of Shape
poly.add(Point(300,200));         // three points make a triangle
poly.add(Point(350,100));
poly.add(Point(400,200));
poly.set_color(Color::red);
win.attach(poly);
win.set_label("Triangle");
win.wait_for_button();
```

这次我们改变正弦曲线（sine）的颜色，只是为了演示如何操作。然后，我们添加一个三角形，就像 §10.3 中的第一个示例一样，作为多边形的示例。同样，我们设置了颜色，最后设置了样式。Polygon 的线条有一个“样式”。默认情况下是实线，但我们也可以根据需要将这些线条设置为虚线、点线等（§11.5）。我们得到

![](img/6af7720f6819df1efc73b9c641320024_313_0.png)

#### 10.7.4 矩形

屏幕是一个矩形，窗口是一个矩形，一张纸也是一个矩形。事实上，我们现代世界中大量形状都是矩形（或者至少是圆角矩形）。这有其原因：矩形是处理起来最简单的形状。例如，它很容易描述（左上角加宽度加高度，或者左上角加右下角，或者其他方式），很容易判断一个点是在矩形内部还是外部，也很容易让硬件快速绘制一块矩形像素。

因此，大多数高级图形库处理矩形比处理其他封闭形状更好。因此，我们将 Rectangle 作为一个与 Polygon 类分开的类提供。Rectangle 由其左上角加宽度和高度来定义：

```
Rectangle r(Point(200,200), 100, 50); // top left corner, width, height
win.attach(r);
win.set_label("Rectangle");
win.wait_for_button();
```

由此，我们得到

![](img/6af7720f6819df1efc73b9c641320024_314_0.png)

请注意，在正确位置放置四个点来制作一条折线，并不足以构成一个 Rectangle。很容易制作一个看起来像屏幕上矩形的 Closed_polyline（你甚至可以制作一个看起来完全像矩形的 Open_polyline）。例如：

```
Closed_polyline poly_rect;
poly_rect.add(Point(100,50));
poly_rect.add(Point(200,50));
poly_rect.add(Point(200,100));
poly_rect.add(Point(100,100));
```

```
win.set_label("Polyline");
win.attach(poly_rect);
win.wait_for_button();
```

那个多边形看起来完全——直到最后一个像素——像一个矩形：

![](img/6af7720f6819df1efc73b9c641320024_315_0.png)

然而，它只是看起来像一个 Rectangle。没有 Rectangle 有四个点：

```
poly_rect.add(Point(50,75));
win.set_label("Polyline 2");
win.wait_for_button();
```

没有矩形有五个点：

![](img/6af7720f6819df1efc73b9c641320024_315_1.png)

事实上，屏幕上 4 点 poly_rect 的图像是一个矩形。然而，内存中的 poly_rect 对象不是 Rectangle，它对矩形一无所知。

在对我们的代码进行推理时，重要的是 Rectangle 不仅仅是碰巧在屏幕上看起来像个矩形；它维护了矩形的基本保证（正如我们从几何中了解到的那样）。我们编写的代码依赖于 Rectangle 实际上在屏幕上是一个矩形，并且保持这种状态。

#### 10.7.5 填充

我们一直以轮廓形式绘制图形。我们也可以用颜色“填充”矩形：

```
r.set_fill_color(Color::yellow);    // color inside of the rectangle
poly.set_style(Line_style(Line_style::dash,4));
poly.rect.set_style(Line_style(Line_style::dash,2));
poly_rect.set_fill_color(Color::green);
win.set_label("Fill");
win.wait_for_button();
```

我们还决定不喜欢三角形（poly）的线条样式，因此将其线条样式设置为“粗（厚度是正常的四倍）虚线”。同样，我们更改了 poly_rect（现在不再看起来像矩形）的样式，并用绿色填充了它：

![](img/6af7720f6819df1efc73b9c641320024_316_0.png)

如果你仔细观察 poly_rect，你会发现轮廓印在填充之上。

可以填充任何封闭形状（§11.7，§11.7.2）。矩形只是在填充的简便性（和速度）方面比较特殊。

#### 10.7.6 文本

最后，没有一个绘图系统如果没有一种简单的文本编写方式就是不完整的——将每个字符绘制成一组线条远远不够。我们给窗口本身加上标签，坐标轴可以有标签，但我们也可以使用 `Text` 对象在任何位置放置文本：

```
Text t{Point{150,150}, "Hello, graphical world!"};
win.attach(t);
win.set_label("Text");
win.wait_for_button();
```

![](img/6af7720f6819df1efc73b9c641320024_317_0.png)

从你在这个窗口中看到的基本图形元素出发，你可以构建几乎任何复杂度和精妙程度的显示。目前，请注意本章代码的一个特点：没有循环，没有选择语句，所有数据都被“硬编码”了。输出只是以最简单的方式由基本元素组成。一旦我们开始使用数据和算法组合这些基本元素，事情就会变得有趣起来。

我们已经看到如何控制文本的颜色：`Axis`（§10.7.1）的标签只是一个 `Text` 对象。此外，我们可以选择字体并设置字符大小：

```
t.set_font(Font::times_bold);
t.set_font_size(20);
win.set_label("Bold text");
win.wait_for_button();
```

我们将 `Text` 字符串 `Hello, graphical world!` 的字符放大到 20 磅，并选择了粗体 Times 字体：

![](img/6af7720f6819df1efc73b9c641320024_318_0.png)

#### 10.7.7 图像

我们还可以从文件加载图像：

![](img/6af7720f6819df1efc73b9c641320024_318_1.png)

这是通过以下方式完成的：

```
Image copter (Point(100,50),"mars_copter.jpg");
win.attach(copter);
win.set_label("Mars copter");
win.wait_for_button();
```

那张照片相对较大，我们将它直接放在文本和图形之上。因此，为了稍微清理一下窗口，让我们把它移开一点：

```
copter.move(100,250);
win.set_label("Move");
win.wait_for_button();
```

![](img/6af7720f6819df1efc73b9c641320024_319_0.png)

注意，照片中不适合窗口的部分根本不会显示。原本会出现在窗口外面的部分会被“裁剪”掉。

#### 10.7.8 还有更多

下面是更多代码，不再赘述：

```
Circle c (Point(100,200),50);
```

```
Ellipse e (Point(100,200), 75,25);
e.set_color(Color::dark_red);
```

```
Mark m (Point(100,200),'x');
m.set_color(Color::red);
```

```
ostringstream oss;
oss << "screen size: " << x_max() << " x " << y_max()
    << "; window size: " << win.x_max() << " x " << win.y_max();
Text sizes{Point{100,20},oss.str()};
Image scan{Point{275,225},"scandinavia.jpg"};
scan.set_scale(150,200);
win.attach(c);
win.attach(m);
win.attach(s);
win.attach(sizes);
win.attach(scan);
win.set_label("Final!");
win.wait_for_button();
```

你能猜出这段代码的作用吗？这很明显吗？

![](img/6af7720f6819df1efc73b9c641320024_320_0.png)

代码与屏幕上显示内容之间的联系是直接的。如果你还不明白那段代码是如何产生那个输出的，很快就会清楚。

请注意我们使用 ostringstream（§9.11）来格式化显示大小的文本对象的方式。在 oss 中组合的字符串被称为 oss.str()。





### 10.8 让第一个示例运行起来

我们已经了解如何创建窗口以及如何在其中绘制各种形状。在接下来的章节中，我们将了解这些 Shape 类是如何定义的，并展示更多使用它们的方法。

让这个程序运行起来需要比我们迄今所展示的程序更多的内容。除了 main() 中的代码外，我们还需要让界面库代码被编译并链接到我们的代码，最后，除非我们使用的 GUI 系统已安装并正确链接到我们的代码，否则什么都无法运行。PPP 代码的早期版本使用 FLTK 库；当前版本使用更现代的 Qt 库。两者都适用于多种系统。

看待这个程序的一种方式是，它由四个不同的部分组成：

- 我们的程序代码（main() 等）
- 我们的界面库（Window、Shape、Polygon 等）
- Qt 库
- C++ 标准库

间接地，我们也使用操作系统。

#### 10.8.1 源文件

我们的图形和 GUI 界面库仅由五个头文件组成：

- 面向用户的头文件（又称“用户面向头文件”）：
  - Point.h
  - Window.h
  - Simple_window.h
  - Graph.h
  - GUI.h
- 为实现这些头文件提供的功能，还使用了几个其他文件。实现头文件：
  - Qt 头文件：
    - GUI_private.h
    - Image_private.h
  - Colormap.h
- 代码文件：
  - Window.cpp
  - Graph.cpp
  - GUI.cpp
  - GUI_private.cpp
  - Image_private.cpp
  - Colormap.cpp
  - Qt 代码

我们可以这样表示面向用户的头文件：

![](img/6af7720f6819df1efc73b9c641320024_322_0.png)

箭头表示 #include。在第 14 章之前，你可以忽略 GUI 头文件。

实现面向用户头文件的代码文件 #include 该头文件以及其代码所需的任何头文件。例如，我们可以这样表示 Window.cpp：

![](img/6af7720f6819df1efc73b9c641320024_322_1.png)

通过这种方式，我们使用文件将用户看到的内容（面向用户的头文件，如 Window.h）与这些头文件的实现所使用的内容（例如，Qt 头文件和 GUI_private.h）分开。在模块中，这种区别由导出说明符控制（§7.7.1）。

与工业系统相比，这种“文件混乱”微不足道，工业系统中成千上万个文件很常见，不少有数万个文件。这就是我们偏好模块的原因之一；它们有助于组织代码。幸运的是，我们一次不需要考虑超过几个文件就能完成工作。我们在这里就是这样做的：作为图形界面库的用户，操作系统、C++ 标准库和 Qt 的众多文件对我们不可见。

#### 10.8.2 把所有内容组合在一起

不同的系统（如 Windows、Mac 和 Linux）有不同的安装库（如 Qt）以及编译和链接程序（如我们的程序）的方法。更糟糕的是，这些设置程序会随时间而变化。因此，我们将说明放在网页上：www.stroustrup.com/programming.html，并尽力保持这些描述的最新。在设置你的第一个项目时，要小心，并做好可能遇到挫折的准备。设置像这样的相对复杂的系统可能非常简单，但通常会有对新手不明显的“东西”。如果你是课程的一部分，你的老师或助教可以帮助你，甚至可能找到了更简单的入门方法。无论如何，安装新系统或库正是更有经验的人能提供重大帮助的地方。

## 练习

练习是图形等价的“Hello, World!”程序。它的目的是让你熟悉最简单的图形输出工具。

- [1] 获取一个大小为 600 乘 400、标签为 My window 的空 Simple_window，并编译、链接和运行。请注意，你需要链接 Qt 库，在代码中 #include Graph.h 和 Simple_window.h，并将 Graph.cpp 和 Window.cpp 编译并链接到你的程序中。
- [2] 现在逐个添加 §10.7 中的示例，并在添加每个子节示例之间进行测试。
- [3] 逐一检查，对每个子节示例做一个小改动（例如，在颜色、位置或点数方面）。

## 复习

- [1] 我们为什么使用图形？
- [2] 我们什么时候尽量不使用图形？
- [3] 图形对程序员来说为什么有趣？
- [4] 什么是窗口？
- [5] 我们将图形界面类（我们的图形库）放在哪个命名空间中？
- [6] 使用我们的图形库进行基本图形需要哪些头文件？
- [7] 最简单的窗口是什么？
- [8] 最小窗口是什么？
- [9] 什么是窗口标签？
- [10] 如何给窗口加标签？
- [11] 屏幕坐标如何工作？窗口坐标？数学坐标？
- [12] 我们可以显示哪些简单的“形状”示例？
- [13] 哪个命令将形状附加到窗口？
- [14] 你会使用哪个基本形状来绘制六边形？
- [15] 如何在窗口的某个位置写文本？
- [16] 如何将你最好朋友的照片放入窗口中（使用你自己编写的程序）？
- [17] 你创建了一个 Window 对象，但屏幕上什么都没有显示。可能的原因有哪些？
- [18] 我们使用哪个库来实现我们的图形/GUI 界面库？为什么不直接使用操作系统？

## 术语

| 颜色 | 图形 | JPEG | 坐标 |
|---|---|---|---|
| GUI | 线条样式 | 显示 | PPP_graphics |
| 库 | 软件层 | 填充 | Shape |
| 颜色 | HTML | 窗口 | Qt |
| 图像 | XML | Simple_window | |

## 练习题

我们建议你为这些练习使用 Simple_window。

1. 将矩形绘制为 Rectangle 和 Polygon。将 Polygon 的线条设为红色，Rectangle 的线条设为蓝色。
2. 绘制一个 100 乘 30 的 Rectangle，并将文本 "Howdy!" 放在其中。
3. 将你的首字母绘制为 150 像素高。使用粗线。每个首字母使用不同的颜色。
4. 绘制一个 3 乘 3 的井字棋棋盘，由交替的白色和红色方块组成。
5. 在一个高度为屏幕四分之三、宽度为屏幕三分之二的矩形周围绘制一个红色的 1/4 英寸框。
6. 当你绘制一个不适合其窗口的 Shape 时会发生什么？当你绘制一个不适合屏幕的 Window 时会发生什么？编写两个程序来说明这两种现象。
7. 绘制一个从正面看的二维房子，就像孩子画的那样：带有门、两个窗户和一个带烟囱的屋顶。随意添加细节；也许可以让“烟”从烟囱里冒出来。
8. 绘制奥运五环。如果你记不住颜色，可以去查一下。
9. 在屏幕上显示一张图像，例如朋友的照片。用窗口标题和窗口中的说明来标记图像。
10. 绘制 §10.8.1 中的源文件图。
11. 绘制一系列正多边形，一个套在一个里面。最内层应该是等边三角形，被正方形包围，被五边形包围，依此类推。仅限数学高手：让每个 N 边形的所有点都接触 (N+1) 边形的边。提示：三角函数位于 <cmath> 和模块 std 中（PPP，§24.8）。
12. 超椭圆是一个由方程 |x/a|^m + |y/b|^n = 1 定义的二维形状；其中 m > 0 且 n > 0。
在网上查找 superellipse 以更好地了解此类形状的外观。编写一个程序，通过连接超椭圆上的点来绘制“星状”图案。

将 a、b、m、n 和 N 作为参数。在由 a、b、m 和 n 定义的超椭圆上选择 N 个点。使这些点按某种“相等”的定义等距分布。将这些 N 个点中的每一个连接到一个或多个其他点（如果你愿意，可以将要连接的点数作为另一个参数，或者直接使用 N–1，即所有其他点）。

13. 找到一种方法为上一个练习中的线条添加颜色。让一些线条是一种颜色，其他线条是另一种颜色或其他颜色。

## 后记

程序设计的理想是让我们的概念直接作为程序中的实体表示。因此，我们常常用类来表示想法，用类的对象表示现实世界实体，并用函数表示动作和计算。图形是一个该想法有明显应用的领域。我们有圆和多边形等概念，并在程序中将它们表示为类 Circle 和类 Polygon。图形不同寻常之处在于，在编写图形程序时，我们还有机会在屏幕上看到这些类的对象；也就是说，程序的状态直接呈现在我们面前供我们观察——在大多数应用程序中，我们并没有那么幸运。想法、代码和输出之间的这种直接对应关系，正是图形编程如此吸引人的原因。不过，请记住，图形/GUI 只是使用类直接在代码中表示概念这一一般思想的一个示例。这一思想要通用和有用得多：几乎我们能想到的任何东西都可以在代码中表示为一个类、一个类的对象或一组类。





此页故意留空

## 图形类

> 一门不改变你思维方式的语言不值得学习。
> —— 传统

第 10 章让我们了解了可以使用一组简单的接口类在图形方面做些什么，以及如何实现。本章介绍了所提供的许多类。这里的重点是单个接口类（如 Point、Color、Polygon 和 Open_polyline）的设计、使用和实现及其用途。下一章将介绍设计相关类集合的思路，并介绍更多实现技术。

- §11.1 图形类概览
- §11.2 点和线
- §11.3 线条
- 初始化
- §11.4 颜色
- §11.5 线条样式
- §11.6 折线
- Open_polyline; Closed_polyline; Marked_polyline; Marks
- §11.7 封闭图形
- Polygon; Rectangle; 管理无名对象; Circle; Ellipse
- §11.8 文本
- §11.9 标记
- §11.10 图像

### 11.1 图形类概览

图形和 GUI 库提供了大量功能。所谓“大量”，是指有数百个类，每个类通常都有几十个适用的函数。阅读描述、手册或文档，有点像在查看一本老式植物学教科书，其中列出了成千上万种植物的细节，并按照晦涩的分类特征进行组织。这令人望而生畏！但也令人兴奋——查看现代图形/GUI 库的功能，会让你感觉自己像个在糖果店里的孩子，但很难弄清楚从哪里开始，什么对你真正有益。

我们接口库的一个目的是减少全功能图形/GUI 库复杂性带来的冲击。我们仅介绍了大约两打几乎没有任何操作的类。然而，它们允许你生成有用的图形输出。一个密切相关的目标是通过这些类介绍关键的图形和 GUI 概念。现在，你已经可以编写显示简单图形结果的程序了。学完本章后，你的图形程序范围将扩大到超出大多数人的初始要求。学完第 14 章后，你将理解所涉及的大多数设计技术和思想，从而可以根据需要加深理解并扩展图形表达范围。你可以通过两种方式做到这一点：一是在此处描述的设施基础上进行扩展，二是采用全功能的 C++ 图形/GUI 库。

关键的接口类如下：

| 图形接口类（在 Graph.h 中） | |
|---|---|
| Color | 用于线条、文本和填充图形 |
| Line_style | 用于绘制线条 |
| Point | 用于表示屏幕和 Window 中的位置 |
| Mark | 由字符（如 x 或 o）标记的点 |
| Line | 屏幕上看到的线条，由其两个端点 Point 定义 |
| Lines | 由点对定义的 Line 集合 |
| Open_polyline | 由点序列定义的连接 Line 序列 |
| Closed_polyline | 类似于 Open_polyline，但有一条 Line 将最后一个 Point 连接到第一个 |
| Marks | 由标记（如 x 和 o）指示的点序列 |
| Marked_polyline | 其点由标记指示的 Open_polyline |
| Polygon | 任意两条 Line 不相交的 Closed_polyline |
| Rectangle | 为快速便捷显示而优化的常见形状 |
| Circle | 由中心和半径定义的圆 |
| Ellipse | 由中心和两个轴定义的椭圆 |
| Function | 在范围内绘制的单变量函数 |
| Axis | 带标签的轴 |
| Text | 字符串 |
| Image | 图像文件的内容 |

第 13 章考察 Function 和 Axis。第 14 章介绍了主要的 GUI 接口类：

| 窗口接口类 |
| :--- |
| Window | 我们在其中显示图形对象的屏幕区域。在 Window.h 中。 |
| Simple_window | 带有“下一步”按钮的窗口。在 Simple_window.h 中。 |
| Application | 提供我们与 Qt 接口的类 |

每个 GUI/图形程序都需要从定义 Application 对象开始。

| GUI 接口类（在 GUI.h 中） |
| :--- |
| Button | 窗口中通常带标签的矩形，我们可以按下它来运行其中一个函数。 |
| In_box | 窗口中通常带标签的框，用户可以在其中键入字符串 |
| Out_box | 窗口中通常带标签的框，我们的程序可以在其中写入字符串 |
| Menu | Button 向量 |

此图形/GUI 库以模块 PPP_graphics 的形式提供。在撰写本文时，并非每个 C++ 实现都有出色的模块支持，因此我们还按照 §10.8.1 中描述的方式，将库源代码作为源文件提供。

除图形类之外，我们还介绍了一个类，它碰巧对保存 Shapes 或 Widgets 的集合很有用：

| Shapes 或 Widgets 的容器。在 Graph.h 中。 |
| :--- |
| Vector_ref | 一个带有接口的向量，使其便于保存无名元素 |

阅读以下各节时，请不要走得太快。这里几乎没有什么不明显的内容，但本章的目的不仅仅是向你展示一些漂亮的图片——你每天在电脑屏幕、电视和手机上都能看到漂亮的图片。本章的主要要点是

- 显示代码与生成的图片之间的对应关系。
- 让你习惯阅读代码并思考代码的工作原理。
- 让你思考代码的设计——特别是思考如何在代码中将概念表示为类。为什么这些类看起来是这样的？它们还可以是什么样子？我们做出了许多设计决策，其中大多数本可以合理地做出不同的决定，在某些情况下甚至截然不同。

所以请不要匆忙。如果你匆忙，你会错过一些重要的内容，然后可能会发现练习没必要地困难。

### 11.2 点和线

任何图形系统中最基本的部分是点。定义点就是定义我们如何组织几何空间。这里，我们使用一种常规的、面向计算机的二维点布局，由 (x,y) 整数坐标定义。如 §10.5 中所述，x 坐标从 0（表示屏幕左侧）到 x_max()（表示屏幕右侧）；y 坐标从 0（表示屏幕顶部）到 y_max()（表示屏幕底部）。

Point 只是一对 int（坐标）：

```
struct Point {
    int x, y;
};
```

```
bool operator==(Point a, Point b) { return a.x==b.x && a.y==b.y; }
bool operator!=(Point a, Point b) { return !(a==b); }
```

出现在 Window 中的任何东西都是 Shape，我们将在第 12 章中详细介绍。因此，Line 是一种连接两个 Point 的 Shape：

```
struct Line : Shape {       // a Line is a Shape defined by two Points
    Line(Point p1, Point p2);   // Construct a Line from two Points
};
```

Line 是一种 Shape。这就是 : Shape 的含义。Shape 被称为 Line 的基类，或者简称为 Line 的基。Shape 提供了使 Line 的定义变得简单所需的设施。一旦我们对特定形状（如 Line 和 Open_polyline）有了感觉，我们将解释这意味着什么（§12.2）。

Line 由两个 Point 定义。我们可以像这样创建线条并使其被绘制：

```
#include "PPP.h"
#include "PPP/Simple_window.h"
#include "PPP/Graph.h"

using namespace Graph_lib;

int main()   // draw two lines
{
    constexpr Point x (100,100);

    Simple_window win (x,600,400,"two lines");

    Line horizontal (Point(200,100), Point(300,100));   // make a horizontal line
    Line vertical (Point(150,50),Point(150,150));       // make a vertical line

    win.attach(horizontal);     // attach the lines to the window
    win.attach(vertical);

    win.wait_for_button();      // display!
}
catch (...) {
    cout << "something went wrong\n";
}
```

提醒一下，我们保留了“脚手架”（#includes 等，如 §10.3 中所述）。

执行该代码，我们得到



![](img/6af7720f6819df1efc73b9c641320024_331_0.png)

作为一个为简洁性设计的用户界面，Line 工作得相当不错。你不需要是爱因斯坦就能猜到
Line vertical (Point(150,50),Point(150,150));
创建一条从 (150,50) 到 (150,150) 的（垂直）线。当然，有实现细节，但你不必了解它们来创建 Lines。Line 构造函数的实现相应地很简单：

```
Line::Line(Point p1, Point p2) // construct a line from two points
{
    add(p1); // add p1 to this shape
    add(p2); // add p2 to this shape
}
```

也就是说，它只是简单地“添加”两个点。添加到什么？Line 如何在窗口中绘制？答案在于 Shape 类。正如我们将在第 12 章中描述的那样，Shape 可以保存定义线的点，知道如何绘制由点对定义的线，并提供一个 add() 函数，允许对象向其 Shape 添加一个 Point。这里的关键点（sic!）是，定义 Line 是微不足道的。大部分实现工作由“系统”完成，以便我们可以专注于编写易于使用的简单类。

从现在起，我们还将省略 Simple_window（§14.3）的定义以及 attach() 和 set_label() 的调用。这些只是我们为完整程序需要的更多“脚手架”，但对特定 Shape 的讨论帮助不大。

### 11.3 Lines

事实证明，我们很少只绘制一条线。我们倾向于思考由许多线组成的对象，例如三角形、多边形、路径、迷宫、网格、条形图、数学函数、数据图等。最简单的此类“复合图形对象类”之一是 Lines：

```
struct Lines : Shape { // related lines
    Lines(initializer_list<Point*> lst = {}); // by default, an empty list
    void draw_specific(Painter& painter) const override;
    void add(Point p1, Point p2);
};
```

override 意味着“为 Lines 使用此 draw_specific 而不是 Shape 的”（§12.3.3）。

Lines 对象只是一个 Shape（§12.2），它由一组线组成，每条线由一对 Points 定义。例如，如果我们将 §11.2 中 Line 示例的两条线视为单个图形对象的一部分，我们可以这样定义它们：

```
Lines y;
y.add(Point{100,100}, Point{200,100}); // first line: horizontal
y.add(Point{150,50}, Point{150,150}); // second line: vertical
```

这产生的输出与 Line 版本无法区分（直到最后一个像素）：

![](img/6af7720f6819df1efc73b9c641320024_332_0.png)

我们能分辨出这是不同窗户的唯一方式是我们给它们贴了不同的标签。

一组 Line 对象与 Lines 对象中的一组线之间的区别，完全在于我们对正在发生的事情的看法。通过使用 Lines，我们表达了我们的观点：这两条线属于一起，应该一起操作。例如，我们可以用单个命令更改 Lines 对象中所有线的颜色。另一方面，我们可以给单个 Line 对象的线赋予不同的颜色。作为更现实的例子，考虑如何定义网格。网格由若干等间距的水平线和垂直线组成。然而，我们将网格视为一个“东西”，因此我们将这些线定义为 Lines 对象的一部分：

```
int x_size = win3.x_max();        // I get the size of our window
int y_size = win3.y_max();
int x_grid = 80;
int y_grid = 40;
```

```
Lines grid;
for (int x=x_grid; x<x_size; x+=x_grid)
    grid.add(Point(x,0),Point(x,y_size));    // vertical line
for (int y = y_grid; y<y_size; y+=y_grid)
    grid.add(Point(0,y),Point(x_size,y));    // horizontal line
```

注意我们如何使用 x_max() 和 y_max() 获取窗口的尺寸。这也是我们第一次编写计算要显示哪些对象的代码。如果为每条网格线定义一个命名变量来定义这个网格，那将是极其乏味的。从该代码，我们得到

![](img/6af7720f6819df1efc73b9c641320024_333_0.png)

让我们回到 Lines 的设计。类 Lines 的成员函数是如何实现的？Lines 仅提供两个构造函数和两个操作。

add() 函数只是将由点对定义的一条线添加到要显示的线集中，并要求在窗口中重绘修改后的对象：

```
void Lines::add(Point p1, Point p2)
{
    Shape::add(p1);
    Shape::add(p2);
    redraw();
}
```

是的，需要 Shape:: 限定符，因为否则编译器会将 add(p1) 视为试图调用 Lines 的 add() 而不是 Shape 的 add() 的（非法）尝试。

draw_specific() 函数绘制使用 add() 定义的线：

```
void Lines::draw_specific(Painter& painter) const
{
    if (color().visibility())
    for (int i=1; i<number_of_points(); i+=2)
    painter.draw_line(point(i-1),point(i));
}
```

也就是说，Lines::draw_specific() 每次取两个点（从点 0 和 1 开始），并使用底层库的线绘制函数（Painter::draw_line()）绘制它们之间的线。Painter 是一个持有屏幕上对象应如何显示的信息的对象。它定义了我们接口库中的概念（例如 Color 和 Line_style）到表示为 QPainter 的 Qt 版本的此类概念的映射。QPainter 是一个复杂且高度优化的类，我们不会描述它。高效的高质量信息渲染是一门非平凡的艺术，这里我们将以简单的方式使用 painters，例如绘制直线。

对于此示例，我们只是使用了默认颜色（黑色）。可见性是 Lines 的 Color 对象（§11.4）的属性，因此我们必须在绘制前检查线是否应可见。我们不需要检查点的数量是否为偶数 – Lines 的 add() 只能添加点对。函数 number_of_points() 和 point() 在类 Shape（§12.2）中定义，具有其明显的含义。

正如我们在 §12.2.3 中解释的，draw_specific() 由 draw() 调用，而 draw() 则在 Shape 需要显示时由“系统”调用。这两个函数提供对 Shape 点的只读访问。成员函数 draw_specific() 被定义为 const（参见 §8.7.4），因为它不修改形状。

#### 11.3.1 初始化

Lines 构造函数接受一对 Points 的 initializer_list，每对定义一条线。鉴于该初始化列表构造函数（§17.3），我们可以简单地定义从 0、1、2、3、... 条线开始的 Lines。例如，第一个 Lines 示例可以这样写：

```
Lines x = {
    {Point{100,100}, Point{200,100}}, // first line: horizontal
    {Point{150,50}, Point{150,150}} // second line: vertical
};
```

或者甚至这样：

```
Lines x = {
    {{100,100}, {200,100}}, // first line: horizontal
    {{150,50}, {150,150}} // second line: vertical
};
```

初始化列表构造函数很容易定义；只需检查点的数量是否为偶数，并让 Shape 的列表构造函数完成工作：

```
void Lines::Lines(initializer_list<Point> lst)
    : Shape(lst)
{
    if (lst.size() % 2)
        error("odd number of points for Lines");
}
```

initializer_list 类型在标准库中定义（§17.3, §20.2.2）。

默认构造函数 Lines() 只是看到一个空列表 () 并创建一个空对象（不包含任何线）：不带点的模型构造函数然后根据需要 add() 点对的方法比任何构造函数都更灵活。特别是，它允许我们稍后添加线。

### 11.4 颜色

Color 是我们用来表示颜色的类型。我们可以这样使用 Color：

```
grid.set_color(Color::red);
```

这将 grid 中定义的线着色为红色，因此我们得到

![](img/6af7720f6819df1efc73b9c641320024_335_0.png)

Color 定义了颜色的概念，并为一些更常见的颜色提供了符号名称：

```
struct Color {
    enum Color_type {
        red, blue, green,
        yellow, white, black,
        magenta, cyan, dark_red,
        dark_green, dark_yellow, dark_blue,
        dark_magenta, dark_cyan,
        palette_index,
        rgb
    };
    enum Transparency { invisible = 0, visible=255 };

    Color(Color_type c) :ct(c), v{visible} { } // named colors
    Color(Color_type cc, Transparency vv) :ct{cc}, v{vv} { }
    Color(int cc) // choose from palette of 256 popular colors
        :ct(Color_type::palette_index), v{visible} { }
    Color(Transparency vv) :ct(Color_type::black), v{vv} { }
    Color(int r, int g, int b) :ct(Color_type::rgb), rgb_color{r,g,b}, v{visible} { } // RGB

    int as_int() const { return c; }
    int red_component() const { return rgb_color.r; }
    int green_component() const { return rgb_color.g; }
    int blue_component() const { return rgb_color.b; }
    Color_type type() const { return ct; }

    char visibility() const { return v; }
    void set_visibility(Transparency vv) { v=vv; }

    private:
        int c = 0;
        Color_type ct = black;
        struct Rgb { int r; int g; int b; };
        Rgb rgb_color = {0,0,0};
        Transparency v;
};
```

Color 的目的是

- 隐藏实现的颜色概念
- 在颜色的整数编码和实现的颜色概念之间进行映射
- 为颜色常量提供作用域
- 提供简单的透明度版本（可见和不可见）

一如既往，当一个类代表人们可以看到和关心的现实世界中的事物时，复杂性和替代方案就会悄然出现。

你可以选择颜色

- 从命名颜色列表中选择，例如 Color::dark_blue。
- 通过从大多数屏幕显示良好的小“调色板”中选择颜色，方法是指定 0–255 范围内的值；例如，Color(99) 是深绿色（§11.7.3）。




- 通过在 RGB（红、绿、蓝）系统中选择一个值来实现，这里我们不做解释。如果需要，请自行查阅。特别是，在网上搜索“RGB color”会得到许多来源，例如 http://en.wikipedia.org/wiki/RGB_color_model。另请参见练习 6。

请注意构造函数的使用，它允许 Colors 既可以从 Color::type 创建，也可以从普通 int 创建。成员 c 由每个构造函数初始化。你可能会认为 c 这个名字太短、太晦涩，不宜使用，但由于它仅在 Color 的小范围内使用，且不打算供一般用途，这大概也没问题。我们将成员 c 设为私有，以防止用户直接使用。对于数据成员 c 的表示，我们使用一个普通 int，并针对 Color::type 适当地使用它。我们提供了读取函数，例如 as_int() 和 red_component()，以便用户确定 Color 对象代表什么颜色。此类函数不会更改其作用的 Color 对象，因此我们将它们声明为 const。

透明度由成员 v 表示，它可以保存 Color::visible 和 Color::invisible 值，其含义显而易见。你可能会惊讶于“invisible color”竟然有用，但让复合图形的一部分不可见却非常有用。这种设计允许我们扩展设计以支持多种透明度，如果我们发现有此必要的话。

### 11.5 Line_style

在窗口中绘制多条线时，我们可以通过颜色、样式或两者来区分它们。线条样式是用于勾勒线条的图案。与 set_color() 类似，set_style() 适用于图形的所有线条。我们可以这样使用 Line_style：

```
grid.set_style(Line_style::dot);
```

这将 grid 中的线条显示为一系列点，而不是实线：

![](img/6af7720f6819df1efc73b9c641320024_337_0.png)

这在一定程度上“稀疏”了网格，使其更加离散。

Line_style 类型如下所示：

```
struct Line_style {
    enum Line_style_type {
        solid, // ------
        dash, // - - - -
        dot, // .......
        dashdot, // - . - .
        dashdotdot // - . . - .
    };
    Line_style(Line_style_type ss):ss(ss) { }
    Line_style(Line_style_type ss, int ww):ss(ss), w(ww) { }
    Line_style() {}
    int width() const { return w; }
    int style() const { return s; }
    private:
    int s = solid;
    int w = 1;
};
```

Line_style 有两个“组件”：

- 样式属性（例如，使用虚线或实线）。
- 宽度（所用线条的粗细）。默认宽度为 1，表示一个像素。

### 尝试一下

复制上面的网格示例，但使用不同的颜色和不同的线条样式。

定义 Line_style 的编程技术与我们用于 Color 的技术完全相同。在这里，我们隐藏了 Qt 使用其自身 QFont 类型来表示线条样式这一事实。为什么隐藏这样的东西是有价值的？因为正是这样的细节可能会随着库的演变或我们更换底层图形库而改变。特别是，本书早期版本使用了 FLTK，其中使用普通 int 来表示字体，因此隐藏该细节使我们免于更新用户代码。在实际软件中，这种稳定性至关重要。

大多数时候，我们根本不担心样式；我们只是依赖默认值（默认宽度和实线）。当我们没有显式指定时，默认线宽由构造函数定义。设置默认值是构造函数擅长的事情之一，良好的默认值可以显著帮助类的用户。

我们可以这样请求一条粗虚线：

```
grid.set_style(Line_style(Line_style::dash,2));
```

这将产生：

![](img/6af7720f6819df1efc73b9c641320024_339_0.png)

当我们想要分别控制线条的颜色或样式时，必须像我们在 §11.2 中所做的那样，将它们定义为独立的 Lines。例如：

```
horizontal.set_color(Color::red);
vertical.set_color(Color::green);
```

这将给我们：

![](img/6af7720f6819df1efc73b9c641320024_339_1.png)

### 11.6 Polylines

折线是一系列连接的线条。Poly 是希腊语中“多”的意思，折线是由许多线条组成的形状的一个相当常规的名称。折线是许多形状的基础，尤其是图表。

在此形状库中，我们支持：

- Open_polyline
- Closed_polyline
- Marked_polyline
- Marks

#### 11.6.1 Open_polyline

Open_polyline 是由一系列点定义的一系列连接 Lines 组成的形状。例如：

```
Open_polyline opl = {
(100,100), (150,200), (250,250), (300,200)
};
```

这将绘制通过连接这四个点所得到的形状：

![](img/6af7720f6819df1efc73b9c641320024_340_0.png)

基本上，Open_polyline 是一个花哨的词，指我们在幼儿园玩“Connect the Dots”时遇到的东西。

类 Open_polyline 定义如下：

```
struct Open_polyline : Shape { // open sequence of lines
 Open_polyline(initializer_list<Point> lst = {}) : Shape(lst) {}
 void add(Point p) { Shape::add(p); redraw(); }
 void draw_specific(Painter& painter) const override;
 };
```

Open_polyline 继承自 Shape。Open_polyline 的 add() 函数旨在允许 Open_polyline 的用户访问 Shape 中的 add()（即 Shape::add()）。对于 Open_polyline，draw_specific() 是用 Lines 连接点的函数：

```
void Open_polyline::draw_specific(Painter& painter) const
{
 if (color().visibility())
 for (int i = 1; i < number_of_points(); ++i)
 painter.draw_line(point(i-1), point(i));
 }
```

Painter 是将我们的绘图函数映射到 Qt 用于“painting”屏幕的函数的类。它从不由我们的 Graphics/GUI 类的用户直接使用。

#### 11.6.2 Closed_polyline

Closed_polyline 与 Open_polyline 类似，只不过我们还会从最后一个点向第一个点绘制一条线。例如，我们可以使用与 §11.6.1 中 Open_polyline 相同的点来创建 Closed_polyline：

```
Closed_polyline cpl = { {100,100}, {150,200}, {250,250}, {300,200} };
```

结果（当然）与 §11.6.1 相同，只是多了那条最终的闭合线：

![](img/6af7720f6819df1efc73b9c641320024_341_0.png)

Closed_polyline 的定义如下：

```
struct Closed_polyline : Open_polyline { // closed sequence of lines
    using Open_polyline::Open_polyline;
    void draw_specific(Painter& painter) const override;
};
```

```
void Closed_polyline::draw_specific(Painter& painter) const
{
    painter.draw_polygon(this);
}
```

using 声明（§7.6.1）表示 Closed_polyline 具有与 Open_polyline 相同的构造函数。Closed_polyline 需要自己的 draw_specific() 来绘制连接最后一个点和第一个点的那条闭合线。结果发现，Qt 为此有一个优化的函数，因此我们使用它。

我们只需处理 Closed_polyline 与 Open_polyline 所提供内容不同的那个小细节。这很重要，有时被称为“programming by difference”。我们只需编程派生类（这里是 Closed_polyline）与基类（这里是 Open_polyline）所提供内容之间的差异。

那么，我们如何绘制那条闭合线呢？我们不绘制。Qt 库 QPainter 知道如何绘制多边形。因此，我们的 Painter 只是调用这个底层图形库。然而，与其他情况一样，对 Qt 的提及被保留在我们类的实现中，而不是暴露给用户。不需要任何用户代码使用 painter。如果我们愿意，可以用另一个 GUI 库替换 Qt，对用户代码的影响非常小。

#### 11.6.3 Marked_polyline

我们经常想要在图表上“label”点。显示图表的一种方式是作为开放折线，因此我们需要一个在点处带有“marks”的开放折线。Marked_polyline 正是这样做的。例如：

```
Marked_polyline mpl {"1234", {{100,100}, {150,200}, {250,250}, {300,200}}};
```

“1234”是我们用来标记点的字符，第二个初始化器是点的列表。

我们本可以这样定义 mpl：

```
Marked_polyline mpl {"1234"};
mpl.add(Point{100,100});
mpl.add(Point{150,200});
mpl.add(Point{250,250});
mpl.add(Point{300,200});
```

这很啰嗦，但它展示了如何在 Marked_polyline 对象的初始定义之后添加点。

无论哪种方式，这都会产生：


![](img/6af7720f6819df1efc73b9c641320024_343_0.png)

Marked_polyline 的定义如下

```
struct Marked_polyline : Open_polyline {
    Marked_polyline(const string& m, initializer_list<Point> lst = {});

    void set_font(Font f) { fnt = f; redraw(); }
    Font font() const { return fnt; }

    void set_font_size(int s) { fnt_sz = s; redraw(); }
    int font_size() const { return fnt_sz; }

    void set_color(Color col) { Shape::set_color(col); set_mark_color(col); }
    void set_mark_color(Color c) { m_color = c; redraw(); }
    Color mark_color() const { return m_color; }

    void draw_specific(Painter& painter) const override;

protected:
    void hide_lines(bool hide = true); // make the lines invisible or visible

private:
    string mark;
    Font fnt = Font::courier;
    int fnt_sz = 14; // at least 14 point
    Color m_color;
};
```

通过从 Open_polyline 派生，我们可以“免费”获得 Points 的处理；我们需要做的就是处理标记。我们希望控制标记的外观，这意味着需要添加函数来操作字体、颜色和大小。另一种方案是将这些数据成员设为公有。然而，字体和颜色正是那种随时间推移实现可能会改变的属性，因此我们将它们隐藏在功能接口之后。特别是，draw_specific() 变为

```
void Marked_polyline::draw_specific(Painter& painter) const
{
    Open_polyline::draw_specific(painter);
    painter.set_line_style(style());
    painter.set_color(m_color);
    painter.set_font(font());
    painter.set_font_size(font_size());
    for (int i=0; i<number_of_points(); ++i)
        draw_mark(painter, point(i), mark()[i%mark.size()]);
}
```

Open_polyline::draw_specific() 调用负责处理线条的样式，因此我们只需处理“标记”。我们将标记作为字符串提供，并按顺序使用：marks[i%marks.size()] 会选择下一个要使用的字符，方法是在创建 Marked_polyline 时循环使用提供的字符。% 是取模（余数）运算符。这个 draw_specific() 使用一个小的辅助函数 draw_mark() 来在给定点实际输出一个字母：

```
void draw_mark(Painter& painter, Point xy, char c)
{
    string m(1,c);
    painter.draw_centered_text(xy, m);
}
```

字符串 m 构造为仅包含单个字符 c。构造函数接受该初始化列表，并简单地将列表转发给 Open_polyline 的初始化列表构造函数：

```
Marked_polyline::Marked_polyline(const string& m, initializer_list<Point> lst)
    : Open_polyline(lst), mark(m == "" ? " *" : m)
{ }
```

对空字符串的 ? 测试是必要的，以避免 draw_specific() 尝试访问不存在的字符。

#### 11.6.4 标记

有时，我们希望在不连接线条的情况下显示标记。我们为此提供了 Marks 类。例如，我们可以标记在各种示例中使用过的四个点，而不使用线条将它们连接起来：

```
Marks pp {"x", {(100,100), (150,200), (250,250), (300,200)}};
```

这将产生：

![](img/6af7720f6819df1efc73b9c641320024_345_0.png)

Marks 的一个明显用途是显示代表离散事件的数据，以便绘制连接线是不合适的。一个例子是一组人员的（身高，体重）数据。

Marks 只是一个线条不可见的 Marked_polyline：

```
struct Marks : Marked_polyline {
    Marks(const string& m, initializer_list<Point> lst = {})
        : Marked_polyline(m, lst) {
        Color orig = color();
        Marked_polyline::set_color(Color::invisible); // hide the lines
        set_mark_color(orig);
    }
    void set_color(Color col) { set_mark_color(col); }
};
```

: Marked_polyline(m) 表示法用于初始化 Marks 对象的 Marked_polyline 部分。这种表示法是用于初始化成员的语法的一种变体（§8.4.4）。

我们需要做的就是让线条不可见，并提供一种方法让用户设置用作标记的字符的颜色。

### 11.7 闭合图形

闭合图形与折线的区别在于它有明确的内部和外部。我们可以给闭合图形的内部上色，但折线——即使是 closed_polyline——可能没有可上色的内部。在这个形状库中，我们支持：

- Polygon
- Rectangle
- Circle
- Ellipse

这些 Shapes 支持填充颜色的概念（§12.2）。

#### 11.7.1 Polygon

Polygon 和 Closed_polyline 的区别在于 Polygon 不允许线条相交。例如，§11.6.2 中的 Closed_polyline 看起来像一个多边形，但我们可以添加另一个点：

```
cpl.add(Point(100,250));
```

结果是

![](img/6af7720f6819df1efc73b9c641320024_346_0.png)

根据经典定义，这个 Closed_polyline 不是多边形。我们如何定义 Polygon，以便在不违反几何规则的情况下正确捕捉它与 Closed_polyline 的关系？上面的介绍包含一个强烈的提示。Polygon 是线条不相交的 Closed_polyline。或者，我们可以强调形状是由点构建的方式，并说 Polygon 是一个 Closed_polyline，其中我们无法添加一个定义与 Polygon 现有线条之一相交的 Line 的 Point。

基于这个想法，我们这样定义 Polygon：

```
struct Polygon : Closed_polyline {    // closed sequence of nonintersecting lines
    using Closed_polyline::Closed_polyline;    // use Closed_polyline's constructors
    void add(Point p);
    void draw_specific(Painter& painter) const override;
};
```

```
void Polygon::add(Point p)
{
 // ... check that the new line doesn't intersect existing lines (code not shown) ...
 Closed_polyline::add(p);
}
```

在这里，我们继承了 Closed_polyline 对 draw_specific() 的定义，从而节省了大量工作并避免了代码重复。不幸的是，我们必须检查每个 add()。这会产生一个低效的（N 平方阶）算法：定义一个有 N 个点的 Polygon 需要 N*(N-1)/2 次 intersect() 调用。实际上，我们假设 Polygon 类将用于点数较少的多边形。例如，创建一个有 24 个点的 Polygon 涉及 24*(24-1)/2 == 276 次 intersect() 调用。这可能是可以接受的，但如果我们想要一个有 2000 个点的多边形，将花费大约 2,000,000 次调用，我们可能会寻找更好的算法，这可能需要修改接口。

使用初始化列表构造函数（§17.3），我们可以这样创建一个多边形：

```
Polygon poly = {
 (100,100), (150,200), (250,250), (300,200)
};
```

显然，这创建了一个（直到最后一个像素）与我们原来的 Closed_polyline 完全相同的 Polygon：

![](img/6af7720f6819df1efc73b9c641320024_347_0.png)

确保 Polygon 真正代表一个多边形结果证明出乎意料地复杂。我们从 Polygon::add() 中省略的交点检查可以说是整个图形库中最复杂的部分。如果你对几何的琐碎坐标操作感兴趣，可以看看代码。

问题是，Polygon 的不变量“点代表一个多边形”直到所有点都定义后才能验证；也就是说，我们没有——如强烈建议的那样——在构造函数中建立 Polygon 的不变量。我们考虑过删除 add() 并要求 Polygon 始终由至少包含三个点的初始化列表完全指定，但这会使程序生成一系列点的场景变得复杂。

#### 11.7.2 Rectangle

屏幕上最常见的形状是矩形。部分原因是文化上的（我们的大多数门、窗户、图片、墙壁、书架、页面等也都是矩形的），部分原因是技术上的（在矩形空间内保持坐标比在任何其他形状的空间中都更简单）。无论如何，矩形如此常见，以至于 GUI 系统直接支持它们，而不是简单地将其视为碰巧有四个角和直角的多边形。

```
struct Rectangle : Shape {
    Rectangle(Point xy, int ww, int hh);
    Rectangle(Point x, Point y);

    void draw_specific(Painter& painter) const override;

    int height() const { return h; }
    int width() const { return w; }

private:
    int w;    // width
    int h;    // height
};
```

我们可以通过两个点（左上角和右下角）或通过一个点（左上角）以及宽度和高度来指定矩形。构造函数可以这样定义：

```
Rectangle::Rectangle(Point xy, int ww, int hh)
: w(ww), h(hh)
{
    if (h<=0 || w<=0)
        error("Bad rectangle: non-positive side");
    add(xy);
}
```

```
Rectangle::Rectangle(Point x, Point y)
: w{ y.x - x.x }, h{ y.y - x.y }
{
    if (h<=0 || w<=0)
        error("Bad rectangle: first point is not top left");
    add(x);
}
```

每个构造函数都适当地初始化成员 h 和 w（使用成员初始化语法；参见 §8.2），并将左上角点存储在 Rectangle 的基类 Shape 中（使用 add()）。此外，它还进行简单的合理性检查；我们确实不希望宽度或高度为非正值的 Rectangles。





一些图形/GUI系统将矩形视为特殊对象的原因之一，是判断哪些像素位于矩形内部的算法比其他形状（如多边形和圆形）简单得多——因此也快得多。

填充颜色的概念对所有封闭图形都通用，因此由 Shape 提供。我们可以在构造函数中设置填充颜色，或通过操作 set_fill_color() 进行设置：

```
Rectangle rect100 (Point{150,100},200,100);
Rectangle rect11 (Point{50,50},Point{250,150});
Rectangle rect12 (Point{50,50},Point{250,250}); // just below rect11
Rectangle rect21 (Point{250,50},200,100); // just to the right of rect11
Rectangle rect22 (Point{250,150},200,100); // just below rect21
rect100.set_fill_color(Color::yellow);
rect11.set_fill_color(Color::blue);
rect12.set_fill_color(Color::red);
rect21.set_fill_color(Color::green);
```

这将产生：

![](img/6af7720f6819df1efc73b9c641320024_349_0.png)

当没有填充时，矩形是透明的；这就是你可以看到黄色 rect100 的一个角的原因。

我们可以在窗口中移动图形（§12.2.3）。例如：

```
rect11.move(400,0); // to the right of rect21
rect11.set_fill_color(Color::white);
```

这将产生：

![](img/6af7720f6819df1efc73b9c641320024_350_0.png)

还要注意图形是如何一层层叠放的。这就像你在桌子上放纸张一样。你先放的那张会在最底部。例如：

```
win12_put_on_top(rect0);
```

这将产生：

![](img/6af7720f6819df1efc73b9c641320024_350_1.png)

请注意，白色 rect11 的只有部分适合窗口。不适合的部分会被“裁剪”；也就是说，它在屏幕上的任何位置都不会显示。

请注意，即使我们填充了（除一个以外的所有）矩形，我们仍然可以看到构成矩形的线条。如果不喜欢这些轮廓，可以将其移除：

```
rect00_set_color(Color::invisible);
rect11_set_color(Color::invisible);
rect12_set_color(Color::invisible);
rect21_set_color(Color::invisible);
rect22_set_color(Color::invisible);
```

我们得到：

![](img/6af7720f6819df1efc73b9c641320024_351_0.png)

请注意，当填充颜色和线条颜色都设置为不可见时，rect22 将不再可见。

因为 Rectangle 需要同时处理线条颜色和填充颜色，所以它的 draw_specific() 有点混乱：

```
void Rectangle::draw_specific(Painter& painter) const
{
    painter.draw_rectangle(point(0), w, h);
}
```

如你所见，Qt 的 Painter 提供了绘制矩形的函数。默认情况下，我们在填充之上绘制线条/轮廓。

#### 11.7.3 管理无名对象

到目前为止，我们为所有图形对象都命名了。当我们需要大量对象时，这变得不可行。例如，让我们绘制一个调色板中 256 种颜色的简单颜色图表；也就是说，让我们制作 256 个彩色方块，并以一组流行颜色和颜色范围将它们绘制成 32×8 的矩阵。首先，这是结果：

![](img/6af7720f6819df1efc73b9c641320024_352_0.png)

为那 256 个方块命名不仅乏味，而且愚蠢。左上角方块明显的“名称”是它在矩阵中的位置 (0,0)，任何其他方块也同样由坐标对 (i,j) 标识（“命名”）。我们在这个例子中需要的是对象矩阵的等价物。我们曾考虑使用 vector<Rectangle>，但结果证明它不够灵活。例如，拥有一个元素不全是同一类型的无名对象（元素）集合可能很有用。我们在 §12.3 中讨论了该灵活性问题。在这里，我们将展示我们的解决方案：一种可以容纳有名对象和无名对象的 vector 类型：

```
template<class T>
class Vector_ref {
    // ...
public:
    Vector_ref() {}
    Vector_ref(T& a);
    Vector_ref(unique_ptr<T> x);

    void push_back(T& s);    // add a named variable
    void push_back(unique_ptr<T> x); // add an unnamed object

    T& operator[](int i);
    const T& operator[](int i);

    int size() const;
    // ...
};
```

使用它的方式与标准库 vector 非常相似：

```
Vector_ref<Rectangle> rect;
```

```
Rectangle x{Point{100,200},Point{200,300}}; // add a named variable
rect.push_back(x);
```

```
rect.push_back(make_unique<Rectangle>(Point(50,60),Point(80,90))); // add an unnamed object
```

```
for (int i=0; i<rect.size(); ++i) // use rect
    rect[i].move(10,10);
```

我们在 §15.5.2 和 §18.5.2 中解释了标准库 make_unique()。目前，只需知道我们可以使用它来容纳无名对象即可。

有经验的程序员会很高兴地听到，我们在这个示例中没有引入内存泄漏（§15.4.5）。此外，Vector_ref 为范围-for 循环（§17.6）提供了所需的支持。

有了 Rectangle 和 Vector_ref，我们就可以玩转颜色。例如，我们可以绘制上面显示的 256 种颜色的简单颜色图表：

```
Vector_ref<Rectangle> vr;
const int max = 32; // number of columns
const int side = 18; // size of color rectangle
const int left = 10; // left edge
const int top = 100; // top edge
int color_index = 0;
for (int i = 0; i < max; ++i) { // all columns
    for (int j = 0; j < 8; ++j) { // 8 rows in each column
        vr.push_back(make_unique<Rectangle>(Point{ i+side-left,j*side+top }, side, side));
        vr[vr.size()-1].set_fill_color(color_index);
        ++color_index; // move to the next color
        vr.attach(vr[vr.size()-1]);
    }
}
```

我们创建了一个包含 256 个 Rectangle 的 Vector_ref，在窗口中以 32×8 矩阵的形式图形化组织，反映其可能的用途。我们给 Rectangle 赋予颜色 0、1、2、3、4，依此类推。创建每个 Rectangle 后，我们将其附加到窗口，以便将其显示：

![](img/6af7720f6819df1efc73b9c641320024_354_0.png)

调色板中的颜色被选择为便于访问流行颜色和流行颜色范围。

#### 11.7.4 圆

仅为了表明世界并非完全由矩形组成，我们提供了类 Circle 和类 Ellipse。圆由一个中心和一个半径定义：

```
struct Circle : Shape {
    Circle(Point p, int rr) : r(rr)    // center and radius
    {
        add(Point{ p.x - r, p.y - r });
    }
    void draw_specific(Painter& painter) const override;
    Point center() const { return { point(0).x + r, point(0).y + r }; }
    void set_radius(int rr) { r=rr; redraw(); }
    int radius() const { return r; }
private:
    int r;
};
```

我们可以这样使用 Circle：

```
Circle c1 {Point{100,200},50};
Circle c2 {Point{150,200},100};
c2.set_fill_color(Color::red);
c1.put_on_top();
Circle c3 {Point{200,200},150};
```

这将产生三个不同大小的圆，它们的中心排成一条水平线：

![](img/6af7720f6819df1efc73b9c641320024_355_0.png)

Circle 实现的主要特殊之处在于，存储的点不是中心，而是包围圆的正方形的左上角。这样，Circle 提供了另一个示例，说明如何使用类来呈现概念的不同（且据称更好）视图，而不是其实现：

```
Circle::Circle(Point p, int rr)    // center and radius
:r(rr)
{
    add(Point{p.x-r,p.y-r});    // store top left corner
}

Point Circle::center() const
{
    return {point(0).x+r, point(0).y+r};
}
```

```
void Circle::draw_specific(Painter& painter) const
{
    painter.draw_ellipse(center(), r, r);
}
```

请注意使用 Painter 来绘制圆。Qt 提供了一个绘制椭圆的优化函数，因此我们使用它。

#### 11.7.5 椭圆

椭圆与圆类似，但它是用长轴和短轴定义的，而不是半径；也就是说，要定义一个椭圆，我们给出中心的坐标、中心到 x 轴上一点的距离，以及中心到 y 轴上一点的距离：

```
struct Ellipse : Shape {
    Ellipse(Point p, int ww, int hh) // center, min, and max distance from center
    : w{ww}, h{hh} {
        add(Point{ p.x - ww, p.y - hh });
    }

    void draw_specific(Painter& painter) const override;

    Point center() const { return {point(0).x+w, point(0).y+h}; }
    Point focus1() const;
    Point focus2() const;

    void set_major(int ww) { w=ww; redraw(); }
    int major() const { return w; }
    void set_minor(int hh) { h=hh; redraw(); }
    int minor() const { return h; }

private:
    int w;
    int h;
};
```

我们可以这样使用 Ellipse：

```
Ellipse e1 {Point{200,200},50,50};
Ellipse e2 {Point{200,200},100,50};
Ellipse e3 {Point{200,200},100,150};
```

这给了我们三个具有共同中心但不同大小轴的椭圆：



![](img/6af7720f6819df1efc73b9c641320024_357_0.png)

请注意，当 major()=minor() 时，椭圆看起来完全像一个圆。

对于椭圆，长轴上有两个点，使得椭圆上任意一点到这两个点（称为焦点）的距离之和相同。给定一个椭圆，我们可以计算一个焦点。例如：

```
Point focus1() const
{
    return { center().x + round_to<int>(sqrt(w*w-h*h)), center().y };
}

Point focus2() const
{
    return { center().x - round_to<int>(sqrt(w*w-h*h)), center().y };
}
```

为什么圆不是椭圆？从几何上讲，每个圆都是椭圆，但并非每个椭圆都是圆。特别是，圆是两个焦点重合的椭圆。假设我们将 Circle 定义为 Ellipse。我们可以这样做，代价是在其表示中需要一个额外的值（圆由一个点和一个半径定义；椭圆需要一个中心和一对轴）。我们不喜欢不必要的空间开销，但 Circle 不是 Ellipse 的主要原因是，如果不这样定义，就无法在不彻底禁用 set_major() 和 set_minor() 的情况下实现。毕竟，如果我们可以使用 set_major() 使得 major()!=minor()，那么它就不是圆（正如数学家所认识的）了——至少在这样做之后它就不再是圆了。我们不能有一个对象，有时是一种类型（即当 major()=minor() 时），有时又是另一种类型（即当 major()!=minor() 时）。我们可以拥有的是一个对象（一个 Ellipse），它有时看起来像圆。另一方面，Circle 永远不会变形为具有两个不等轴的椭圆。

在设计类时，我们必须小心不要过于聪明，也不要被我们的“直觉”所迷惑，去定义在代码中作为类说不通的类。相反，我们必须确保我们的类代表某个连贯的概念，而不仅仅是数据和函数成员的集合。不考虑我们所代表的思想/概念就随意拼凑代码是“黑客行为”，会导致我们无法解释、他人无法维护的代码。如果你不觉得利他，请记住，“其他人”可能是几个月后的你。这样的代码也更难调试。

### 11.8 文本

显然，我们希望能够在显示中添加文本。例如，我们可能希望为 §11.6.2 中的“奇数” Closed_polyline 添加标签：

```
Text t{Point(150,200),"A closed polyline that isn't a polygon"};
t.set_color(Color::blue);
```

![](img/6af7720f6819df1efc73b9c641320024_358_0.png)

基本上，Text 对象定义从一个 Point 开始的一行文本。该 Point 将是文本的左下角。将字符串限制为单行的原因是为了确保跨系统的可移植性。不要尝试插入换行符；它在你的窗口中可能是或可能不是换行符。字符串流（§9.11）对于为 Text 对象组成用于显示的字符串很有用（示例在 §10.7.8、§14.5）。Text 定义如下：

```
struct Text : Shape {
    Text(Point x, const string& s) : lab{s} { add(x); } // the point is the bottom left of the first letter
    void draw_specific(Painter& painter) const override;
    void set_label(const string& s) { lab = s; redraw(); }
    string label() const { return lab; }
    void set_font(Font f) { fnt = f; redraw(); }
    Font font() const { return Font(fnt); }
    void set_font_size(int s) { fnt_sz = s; redraw(); }
    int font_size() const { return fnt_sz; }
private:
    string lab;        // label
    Font fnt = Font::courier;
    int fnt_sz = 14;   // font size in the conventional "point" unit
};
```

如果你希望字体字符大小不同于默认值（14），则必须显式设置。这是一个保护用户免受底层库行为可能变化影响的测试示例。在此情况下，在我们接口库的早期版本中，我们当时使用的 FLTK 库的一次更新以一种方式更改了其默认值，导致字符变得微小，从而破坏了现有程序。我们决定防止该问题。

我们将 fnt 和 fnt_sz 的初始化器作为成员初始化器提供，而不是作为构造函数初始化列表的一部分，因为这些初始化器不依赖于构造函数参数。

**文本** 有其自己的 `draw_specific()`，因为只有 `Text` 类知道其字符串是如何存储的：

```
void Text::draw_specific(Painter& painter) const
{
    painter.set_font(font());
    painter.set_font_size(font_size());
    painter.draw_text(point(0), lab);
}
```

字符的颜色的确定方式与由线条组成的形状（如 Open_polyline 和 Circle）中的线条完全相同，因此你可以使用 set_color() 为它们选择颜色，并使用 color() 查看当前使用的颜色。字符大小和字体的处理方式类似。有一小部分预定义字体：

```
struct Font {
    enum Font_type {
        helvetica, helvetica_bold, helvetica_italic, helvetica_bold_italic,
        courier, courier_bold, courier_italic, courier_bold_italic,
        times, times_bold, times_italic, times_bold_italic,
        symbol,
        screen, screen_bold,
        zapf_dingbats
    };
    Font(Font_type ff) : f(ff) {}
    int as_int() const { return f; }
private:
    int f = courier;
};
```

用于定义 Font 的类定义风格与我们用于定义 Color（§11.4）和 Line_style（§11.5）的风格相同。

我们可以使用它来使文本更加突出：

```
t.set_font(Font::helvetica_bold_italic);
t.set_color(Color::blue);
```

![](img/6af7720f6819df1efc73b9c641320024_360_0.png)

### 11.9 标记

Point 只是 Window 中的一个位置。它不是我们绘制的东西，也不是我们能看到的东西。如果我们想标记一个单个 Point 以便能够看到它，我们可以像 §11.2 中那样用一对线条指示它，或者使用 Marks（§11.6.4）。这有点冗长，因此我们有一个简单的 Marks 版本，它由一个点和一个字符初始化。例如，我们可以像这样标记 §11.7.4 中圆的中心：

```
Mark m1(Point(100,200),'x');
Mark m2(Point(150,200),'y');
Mark m3(Point(200,200),'z');
```

```
c1.set_color(Color::blue);
c2.set_color(Color::red);
c3.set_color(Color::green);

m1.set_mark_color(Color::blue);
m2.set_mark_color(Color::red);
m3.set_mark_color(Color::green);
```

![](img/6af7720f6819df1efc73b9c641320024_361_0.png)

Mark 只是一个 Marks，其初始（通常也是唯一）点立即给出：

```
struct Mark : Marks {
    Mark(Point xy, char c) : Marks(string(1,c))
    {
        add(xy);
    }
};
```

string(1,c) 是 string 的一个构造函数，将字符串初始化为仅包含单个字符 c。

Mark 提供的全部内容是一种方便的表示法，用于创建一个用单个字符标记单个点的 Marks 对象。定义 Mark 值得我们费劲吗？还是它只是“多余的复杂性和混淆”？没有明确、逻辑的答案。我们在这个问题上反复权衡，但最终决定它对用户有用，并且定义它所需的努力很小。

为什么使用字符作为“标记”？我们本可以使用任何小形状，但字符提供了一组有用且简单的标记。能够使用各种“标记”来区分不同的点集通常很有用。x、o、+ 和 - 等字符围绕中心非常对称。

### 11.10 图像

普通个人电脑在文件中存储了成千上万张图像，并可以通过 Web 访问数百万张更多图像。自然，我们希望即使在相当简单的程序中也能显示其中一些图像。例如，这是一张图像（rita_path.gif），显示飓风 Rita 在接近德克萨斯州海湾沿岸时的预计路径。

![](img/6af7720f6819df1efc73b9c641320024_362_0.png)

在我们的图形接口库中，我们将内存中的图像表示为 Image 类的一个对象：

```
// Implementation class that provides the interface to Qt classes
class ImagePrivate;
struct Image : Shape {
    Image(Point xy, string s);
    void set_mask(Point xy, int ww, int hh) { w = ww; h = hh; cx = xy.x; cy = xy.y; redraw(); }
    void move(int dx, int dy) override { Shape::move(dx, dy); redraw(); }
    void scale(int ww, int hh, bool keep_aspect_ratio = true);
    ImagePrivate& get_impl() const { return *impl; }
    void draw_specific(Painter& painter) const override;
private:
    int w, h, cx, cy; // define "masking box" within image relative to position (cx, cy)
    Text fn;
    std::unique_ptr<ImagePrivate> impl;
};
```

Image 构造函数尝试打开给定名称的文件。图形库中图像的处理相当复杂，但我们图形接口类的主要复杂性



Image::Image(Point xy, string s)
    :w(0), h(0), fn(xy,""), impl(std::make_unique<ImagePrivate>() )
{
    add(xy);
    if (!can_open(s)) {
        fn.set_label("cannot open \"" + s + "\"");
        return;
    }
    impl->load(s);
}

如果图像无法显示（例如，因为找不到文件），Image 会显示一个包含无法打开的文件名的 Text。这样，我们就可以直接在屏幕上看到问题，而不是试图在代码中查找问题。这是 GUI 库中的一种常见技术。

图像可以以令人眼花缭乱的多种格式编码，例如 JPEG 和 GIF。我们使用文件的后缀，例如 jpg 或 gif，来选择用于保存图像的对象类型。

从我们的接口库到 Qt 设施的这种映射由 ImagePrivate 完成。我们使用 unique_ptr 访问 ImagePrivate，它负责其正确的删除（§18.5）

现在，我们只需实现 can_open() 来测试是否可以打开指定文件进行读取：

```
bool can_open(const string& s)
    // check if a file named s exists and can be opened for reading
{
    ifstream ifs(s);
    return ifs.is_open();
}
```

打开文件然后再关闭它，是一种相当笨拙的可移植方式，用于将与“无法打开文件”相关的错误与与文件中数据格式相关的错误分开开来。

> 试试看
> 编写、编译并运行一个显示你选择的图片的简单程序。
> 它适合你的窗口吗？如果不适合，发生了什么？

我们选择了该图像文件的一部分，并添加了一张从太空中看到的 Rita 的照片（rita.jpg）：

```
Image path(Point(0,0),"rita.path.gif");
path.set_mask(Point(50,250), 600, 400); // I select likely landfall
Image rita( Point(0,0),"rita.jpg" );
rita.scale(300, 200);
```

![](img/6af7720f6819df1efc73b9c641320024_364_0.png)

set_mask() 操作选择要显示的图像的子图片。在这里，我们从 rita_path.gif（作为 path 加载）中选择了一个 (600,400) 像素的图像，其左上角点位于 path 的点 (50,250)。仅选择图像的一部分进行显示是如此常见，以至于我们选择直接支持它。

形状按附加顺序铺设，就像桌子上的纸片一样，因此我们通过在 rita 之前附加 path，简单地让 path "在底部"。

## 练习

- [1] 创建一个 800×1000 的 Simple_window。
- [2] 在该窗口最左侧的 800×800 区域上放置一个 8×8 的网格（使每个方块为 100×100）。
- [3] 将从左上角开始的对角线上的八个方块设为红色（使用 Rectangle）。
- [4] 找一个 200×200 像素的图像（JPEG 或 GIF），并在网格上放置三份副本（每个图像覆盖四个方块）。如果找不到正好是 200×200 的图像，请使用 set_mask() 从较大的图像中选取一个 200×200 的区域。不要遮挡红色方块。
- [5] 添加一个 100×100 的图像。当你单击“下一步”按钮时，让它在方块之间移动。只需在循环中放入 wait_for_button()，并附上一些为图像选择新方块的代码。

## 复习

- [1] 我们为什么不“直接”使用商业或开源图形库？
- [2] 要进行简单的图形输出，大约需要我们图形接口库中的多少个类？
- [3] 使用图形接口库需要哪些头文件？
- [4] 哪些类定义了闭合形状？
- [5] 我们为什么不为每个形状都使用 Line？
- [6] Point 的参数表示什么？
- [7] Line_style 的组成部分是什么？
- [8] Color 的组成部分是什么？
- [9] 什么是 RGB？
- [10] 两个 Lines 和包含两条线的 Lines 之间有什么区别？
- [11] 可以为每个 Shape 设置哪些属性？
- [12] 由五个 Points 定义的 Closed_polyline 有多少条边？
- [13] 如果定义了一个 Shape 但不将其附加到 Window，你会看到什么？
- [14] Rectangle 与由四个 Points（角）组成的 Polygon 有何不同？
- [15] Polygon 与 Closed_polyline 有何不同？
- [16] 哪个在上面：填充还是轮廓？
- [17] 我们为什么不费心定义 Triangle 类（毕竟，我们确实定义了 Rectangle）？
- [18] 如何将 Shape 移动到 Window 中的另一个位置？
- [19] 如何用一行文本为 Shape 标记标签？
- [20] 可以为 Text 中的文本字符串设置哪些属性？
- [21] 什么是字体，为什么我们要关心它？
- [22] Vector_ref 是什么以及如何使用它？
- [23] Circle 和 Ellipse 有什么区别？
- [24] 如果尝试显示一个文件名不指向包含图像的文件的 Image，会发生什么？
- [25] 如何显示 Image 的一部分？
- [26] 如何缩放 Image？

## 术语

| 闭合形状 | Image | Point | Shape |
| :--- | :--- | :--- | :--- |
| Color | 图像编码 | Polygon | Text |
| Ellipse | 不可见 | polyline | Open_polyline |
| fill | JPEG | 未命名对象 | Closed_polyline |
| Font | Line | Vector_ref | Lines |
| 字体大小 | Line_style | 可见 | Marked_polyline |
| GIF | 开放形状 | Rectangle | Mark |

## 习题

对于每个“定义类”的习题，显示该类的几个对象以证明它们可以工作。

- [1] 定义一个 Arrow 类，它绘制带有箭头的线。
- [2] 定义函数 n()、s()、e()、w()、center()、ne()、se()、sw() 和 nw()。每个函数接受一个 Rectangle 参数并返回一个 Point。这些函数定义矩形上和内部的“连接点”。例如，nw() 是名为 r 的 Rectangle 的西北（左上）角。
- [3] 为 Circle 和 Ellipse 定义习题 2 中的函数。将连接点放置在形状上或外部，但不要超出边界矩形。
- [4] 编写一个程序，绘制类似 §10.6 中的类图。如果你先定义一个 Box 类（即带有文本标签的矩形），事情会简单一些。
- [5] 制作一个 RGB 颜色图表（例如，在网上搜索“RGB 颜色图表”）。
- [6] 定义一个 Regular_hexagon 类（正六边形是六边形且所有边长度相等）。使用中心和从中心到角点的距离作为构造函数参数。
- [7] 用 Regular_hexagons 铺设窗口的一部分（至少使用八个六边形）。
- [8] 定义一个 Regular_polygon 类。使用中心、边数（>2）和从中心到角的距离作为构造函数参数。
- [9] 绘制一个 300×200 像素的椭圆。通过椭圆中心绘制一个 400 像素长的 x 轴和一个 300 像素长的 y 轴。标记焦点。标记椭圆上不在任何一条轴上的一个点。绘制从焦点到该点的两条线。
- [10] 绘制一个圆。在圆上移动一个标记（每次点击“下一步”按钮时让它移动一点）。
- [11] 绘制 §11.7.3 中的颜色矩阵，但不要在每种颜色周围绘制线条。
- [12] 定义一个直角三角形类。用八种不同颜色的直角三角形组成一个八边形形状。
- [13] 用小直角三角形“铺设”一个窗口。
- [14] 做上一道习题，但使用六边形。
- [15] 做上一道习题，但使用几种不同颜色的六边形。
- [16] 定义一个 Poly 类，它表示一个多边形，但在构造函数中检查其点是否真的构成一个多边形。提示：你需要将点提供给构造函数。
- [17] 定义一个 Star 类。一个参数应该是点数。绘制几个点数不同、线条颜色不同和填充颜色不同的星星。
- [18] Graph.h 中有一个 Arc 类。找到它并使用它来定义一个带圆角的框。

## 后记

第 10 章展示了如何成为类的用户。本章将我们提升到程序员“食物链”的上一级：在这里，我们除了是工具使用者之外，还成为工具构建者。

## 类设计

> 功能性、耐用性、美观性。
> – 维特鲁威

图形章节的目的有两方面：我们希望提供用于显示信息的有用工具，但我们也使用图形接口类家族来说明一般的设计和实现技术。特别是，本章介绍了一些接口设计的想法和继承的概念。顺便，我们需要稍作绕道来检查最直接支持面向对象编程的语言特性：类派生、虚函数和访问控制。我们不相信设计可以脱离使用和实现单独讨论，因此我们对设计的讨论相当具体。你可以把本章视为“类设计与实现”，甚至“面向对象编程”。

### 12.1 设计原则
类型：操作；命名；可变性

### 12.2 Shape
抽象类；访问控制；绘制形状

### 12.3 基类和派生类
对象布局；派生类和定义虚函数；重写；访问；纯虚函数

### 12.4 其他函数
复制；移动形状

### 12.5 面向对象编程的优点





### 12.1 设计原则

本章主要介绍通常称为面向对象编程的技术。作为补充，我们还有具体类（第 8 章、第 17 章）和参数化类（第 18 章）及其相关技术。

#### 12.1.1 类型

我们的图形接口类的设计原则是什么？首先：这是什么问题？什么是“设计原则”，为什么我们需要研究这些，而不是直接着手制作漂亮图片的正事？

图形是一个应用领域的示例。因此，我们在这里看到的是如何向程序员（比如我们自己）展示一组基本的应用概念和设施的示例。如果这些概念在我们的代码中表现得令人困惑、不一致、不完整或以其他方式表现不佳，那么生成图形输出的难度就会增加。我们希望我们的图形类能最大限度地减少程序员学习和使用它们所需的精力。

我们程序设计的理想是直接在代码中表示应用领域的概念。这样，如果你理解了应用领域，你就理解了代码，反之亦然。例如：

- 窗口 – 操作系统呈现的窗口
- 线条 – 屏幕上看到的线条
- 点 – 坐标点
- 颜色 – 屏幕上看到的颜色
- 形状 – 我们图形/GUI 世界观中所有形状共有的特征

最后一个示例，Shape，与其余示例不同，因为它是一种泛化，一个纯粹的抽象概念。我们在屏幕上从未只看到一个形状；我们看到的是特定的形状，例如线条或六边形。你会在我们的类型定义中发现这一点：尝试创建一个 Shape 变量，编译器会阻止你。

我们的图形接口类集合是一个库；这些类旨在一起使用并相互组合。当你定义类来表示其他图形形状时，它们旨在作为遵循的示例，并作为此类类的构建块。我们不仅仅是在定义一组不相关的类，因此我们不能孤立地为每个类做出设计决策。我们的类共同呈现了一种进行图形处理的观点。我们必须确保这个观点相当优雅且连贯。考虑到我们库的大小和图形应用领域的庞大，我们无法指望完整。相反，我们追求简单性和可扩展性。

事实上，没有哪个类库能直接模拟其应用领域的所有方面。这不仅不可能，而且也毫无意义。考虑编写一个用于显示地理信息的库。你想显示植被吗？国家、州及其他政治边界？道路系统？铁路？河流？突出社会和经济数据？温度和湿度的季节性变化？大气中的风向模式？航空路线？标记学校的位置？快餐“餐厅”的位置？当地风景名胜？“所有这些！”对于全面的地理应用可能是一个好答案，但对于单个显示来说不是答案。这可能是支持此类地理应用的库的答案，但这样一个库不太可能同时涵盖其他图形应用，例如自由手绘、编辑照片图像、科学可视化和飞机控制显示。

因此，与往常一样，我们必须决定对我们来说什么很重要。在这种情况下，我们必须决定我们想要做好哪种图形/GUI。试图做所有事情是失败的配方。一个好的库从特定角度直接且清晰地模拟其应用领域，强调应用程序的某些方面并弱化其他方面。

我们在此提供的类专为简单图形和简单图形用户界面设计。它们主要面向需要从数值/科学/工程应用程序中呈现数据和图形输出的用户。你可以在我们的类“基础上”构建自己的类。如果这还不够，我们在实现中公开了足够的 Qt 细节，让你了解如何直接使用该（或类似的“功能齐全”的工业级图形/GUI库），如果你愿意的话。但是，如果你决定走这条路，请等到你吸收了第 15 章、第 16 章和第 17 章之后再行。这些章节包含你成功直接使用大多数图形/GUI库所需的指针和内存管理信息。

一个关键决策是提供大量操作很少的“小”类。例如，我们提供 Open_polyline、Closed_polyline、Polygon、Rectangle、Marked_polyline、Marks 和 Mark，而本可以提供一个单一类（可能称为“polyline”），带有大量参数和操作，允许我们指定对象是哪种折线，甚至可能将一种折线突变为另一种。这种思维的极端做法是将每种形状都作为单一类 Shape 的一部分提供。我们认为

- 使用许多小类最紧密且最有用地模拟我们的领域。
- 提供“一切”的单一类会让用户在没有框架帮助理解、调试和性能的情况下处理数据和选项。
- 大型类和大型函数比一组较小的类和函数更难做正确。
- “许多小类”模型简化了向库中添加新类。

例如，想象在两种表示形状的替代方式中添加 Spline 或 Clock_face 会需要什么。

#### 12.1.2 操作

我们在每个类中提供最少的操作。我们的理想是允许我们做想做的事情的最小接口。在需要更大便利性的地方，我们始终可以通过添加非成员函数或另一个类来提供。

我们希望我们的类接口显示出共同的风格。例如，不同类中执行类似操作的所有函数都具有相同的名称，接受相同类型的参数，并且尽可能要求参数按相同顺序传递。考虑构造函数：如果形状需要位置，它将 Point 作为其第一个参数：

```
Line ln (Point(100,200),Point(300,400));
Mark m (Point(100,200),'x'); // display a single point as an 'x'
Circle c (Point(200,200),250);
```

所有处理点的函数都使用类 Point 来表示它们。这似乎显而易见，但许多库展示了混合的风格。例如，想象一个用于绘制线条的函数。我们可以使用两种风格之一：

```
void draw_line(Point p1, Point p2); // from p1 to p2 (our style)
void draw_line(int x1, int y1, int x2, int y2); // from (x1,y1) to (x2,y2)
```

我们甚至可以允许两者，但为了保持一致性、改进类型检查和改进可读性，我们专门使用第一种风格。一致地使用 Point 还可以避免我们在坐标对和另一对常见的整数（宽度和高度）之间混淆。例如，考虑：

```
draw_rectangle(Point{100,200}, 300, 400); // our style
draw_rectangle(100,200,300,400); // an alternative
```

第一个调用使用点、宽度和高度绘制矩形。这相当容易猜到，但第二个调用呢？它是由点 (100,200) 和 (300,400) 定义的矩形吗？还是由点 (100,200)、宽度 300 和高度 400 定义的矩形？或者是完全不同的东西（尽管对某些人来说似乎合理）？一致地使用 Point 类型可以避免这种混淆。

顺便说一句，如果函数需要宽度和高度，它们总是按此顺序呈现（就像我们总是先给出 x 坐标再给出 y 坐标一样）。使这些小细节保持一致，对易用性和避免运行时错误有着惊人的大影响。

在逻辑上相同的操作具有相同的名称。例如，每个向任何类型的形状添加点、线等的函数都称为 add()。这种统一性帮助我们记住（通过提供更少需要记住的细节），并在我们设计新类时提供帮助（“照常做即可”）。有时，它甚至允许我们编写适用于多种不同类型的代码，因为这些类型上的操作具有相同的模式。这种代码称为泛型代码；参见第 19 章、第 20 章和第 21 章。

#### 12.1.3 命名

在逻辑上不同的操作具有不同的名称。同样，这似乎显而易见，但请考虑：为什么我们将 Shape“附加”到 Window，却将 Line“添加”到 Shape？在两种情况下，我们都“将某物放入某物中”，那么这种相似性不应该由共同名称来体现吗？不。相似性掩盖了根本差异。考虑：

```
Open_polyline opl;
opl.add(Point{100,100});
opl.add(Point{150,200});
opl.add(Point{250,250});
```

在这里，我们将三个点复制到 opl 中。在调用 add() 之后，形状 opl 不关心“我们的”点；它保留自己的副本。事实上，我们很少保留点的副本——我们将此留给形状。另一方面，请考虑：

```
win.attach(opl);
```

在这里，我们在窗口 win 和我们的形状 opl 之间创建一个连接：win 不会复制 opl——它创建对 opl 的引用。我们可以更新 opl，下次 win 绘制 opl 时，我们的更改将出现在屏幕上。

我们可以在图形上说明 attach() 和 add() 之间的区别：



![](img/6af7720f6819df1efc73b9c641320024_371_0.png)

基本上，add() 使用按值传递（副本），而 attach() 使用按引用传递（共享单个对象）。我们本可以选择将图形对象复制到 Windows 中。然而，那会带来不同的编程模型，我们本会通过使用 add() 而非 attach() 来指明这一点。事实上，我们只是将一个图形对象“附加”到 Window 上。这有重要的影响。例如，我们不能创建一个对象，附加它，允许该对象被销毁，并期望生成的程序能正常工作：

```
void f(Simple_window& w)
{
    Rectangle r {Point{100,200},50,30};
    w.attach(r);
    // oops: the lifetime of r ends here
}

```

```
int main()
{
    Simple_window win {Point{100,100},600,400,"My window"};
    // ...
    f(win); // asking for trouble
    // ...
    win.wait_for_button();
}

```

当我们退出 f() 并到达 wait_for_button() 时，win 无法再引用和显示 r。在第 15 章中，我们将展示如何在函数内创建对象，并使它们在函数返回后继续存在。在此之前，我们必须避免附加那些无法存活到 wait_for_button() 调用的对象。我们有 Vector_ref（§11.7.3）来帮助解决这个问题。

请注意，我们本应将 f() 声明为接受 const 引用参数的 Window（如 §7.4.6 所建议），编译器本会阻止我们的错误。然而，我们不能将 r 附加到 const Window 上，因为 attach() 需要对 Window 进行更改以记录 Window 对 r 的兴趣。

#### 12.1.4 可变性

当我们设计一个类时，“谁可以修改数据（表示）？”以及“如何修改？”是我们必须回答的关键问题。我们努力确保对象状态的修改仅由其自身类完成。public/private 区别对此至关重要，但我们将展示采用更灵活/微妙机制（protected）的示例。这意味着我们不能只是给类一个数据成员，比如说一个名为 label 的字符串，我们还必须考虑构造后是否可以修改它，如果可以，如何修改。我们还必须决定，除了我们类的成员函数之外的代码是否需要读取 label 的值，如果需要，如何读取。例如：

```
struct Circle {
    // ...
    private:
        int r; // radius
};

```

```
Circle c {Point{100,200},50};
c.r = 9; // OK? No, compile-time error: Circle::r is private

```

如您在第 11 章中可能注意到的，我们决定阻止对大多数数据成员的直接访问。不直接暴露数据使我们有机会检查“愚蠢”的值，例如半径为负的 Circle。为了实现简单，我们没有充分利用这个机会来检查错误，所以请务必小心您的值。不一致且不完全检查的决定反映了保持代码简洁以供展示的愿望，以及这样的认识：如果用户（你，我们）提供“愚蠢”的值，结果仅仅是屏幕上一团混乱的图像，而不是宝贵数据的损坏。

我们将屏幕（视为一组 Windows）纯粹视为输出设备。我们可以显示新对象并删除旧对象，但我们永远不会向“系统”询问我们自己从构建表示图像的数据结构中不知道（或无法知道）的信息。

### 12.2 Shape

类 Shape 表示可以在屏幕上的 Window 中出现的事物的一般概念：

- 它是将我们的图形对象与 Window 抽象联系起来的表示法，而后者又提供了与操作系统和物理屏幕的连接。
- 它是处理颜色和用于绘制线条的样式的类。为此，它持有一个 Line_style、一个用于线条的 Color 和一个用于填充的 Color。
- 它可以保存一系列 Points，并具有绘制它们的基本表示法。

有经验的设计师会认识到，做三件事的类可能存在普遍性问题。然而，在这里，我们需要的东西远比最通用的解决方案简单得多。

我们将首先展示完整的类，然后讨论其细节：

```
struct Shape { // deals with color and style, and holds sequence of lines
    virtual ~Shape() {} // destructor: see §15.5.2

    Shape(const Shape&) = delete; // prevent copying: see §12.4.1
    Shape& operator=(const Shape&) = delete;

    virtual void move(int dx, int dy); // move the shape +=dx and +=dy

    void set_color(Color col) { lcolor = col; redraw(); } // write
    Color color() const { return lcolor; } // read
    void set_style(Line_style sty) { is = sty; redraw(); }
    Line_style style() const { return is; }

    void set_fill_color(Color col) { fcolor = col; redraw(); }
    Color fill_color() const { return fcolor; }

    Point point(int i) const { return points[i]; }
    int number_of_points() const { return int(points.size()); }

    void set_window(Window* win) { parent_window = win; }

    void draw(Painter& painter) const; // deal with color and draw_specifics
protected:
    Shape(std::initializer_list<Point> lst = {}); // add() the Points to this Shape

    void add(Point p) { points.push_back(p); redraw(); }
    void set_point(int i, Point p) { points[i] = p; redraw(); }

    void redraw();
private:
    virtual void draw_specifics(Painter& painter) const = 0; // draw this specific shape
    Window* parent_window = nullptr; // The window in which the Shape appears
    vector<Point> points; // not used by all shapes
    Color lcolor = Color::black;
    Line_style ls; // use the default line style
    Color fcolor = Color::invisible; // fill color
};
```

这是一个相对复杂的类，旨在支持各种图形类并表示屏幕上形状的一般概念。然而，它仍然只有 5 个数据成员和 19 个函数。此外，这些函数都非常简单，以便我们可以专注于设计问题。在本节的其余部分，我们将逐一介绍成员并解释它们在设计中的作用。

#### 12.2.1 抽象类

首先考虑 Shape 的构造函数：

```
protected:
Shape::Shape(initializer_list<Point> lst = {}); // add() the Points to this Shape
```

构造函数将其参数列表中的元素添加到 Shape 的 vector<Point> 中：

```
Shape::Shape(initializer_list<Point> lst)
{
for (Point p : lst)
add(p);
}
```

如果我们不提供一组 Points，则默认使用空的 `initializer_list`。

构造函数是 `protected` 的。这意味着它只能直接从使用 `Shape` 表示法派生自 `Shape` 的类中使用。也就是说，针对特定形状，例如 `Circle` 和 `Closed_polyline`，而不是形状的一般概念。使用 `Shape` 表示法定义的类称为 *派生类*，而 `Shape` 称为它们的 *基类*（§12.3）。该 `protected:` 的目的是确保我们不直接创建 `Shape` 对象。例如：

```
Shape ss; // error: cannot construct Shape
```

通过禁止直接创建 `Shape` 对象，我们直接模拟了这样一个观念：我们不能拥有/使用一般形状，只能使用特定形状，例如 `Circle` 和 `Closed_polyline`。想想看！一个形状长什么样？唯一合理的回答是反问：“什么形状？”我们用 `Shape` 表示的形状概念是一个抽象概念。这是一个重要且经常有用的设计观念，因此我们不想在程序中妥协它。允许用户直接创建 `Shape` 对象将违背我们将类视为概念直接表示的理想。

如果一个类只能用作基类，则它是 *抽象类*。实现这一点的另一种——更常见——方式称为 *纯虚函数*（§12.3.5）。可用于创建对象的类——即抽象类的对立面——称为 *具体类*。请注意，*抽象类* 和 *具体类* 仅仅是日常区别的技术术语。我们可能会去商店买一台相机。然而，我们不能只要求一台相机就带回家。什么类型的相机？什么品牌的相机？哪个特定型号的相机？单词“相机”是一个概括；它指代一个抽象概念。Olympus E-M5 指代一种特定的相机，我们（支付一大笔现金后）可能会获得其特定实例：一台带有唯一序列号的特定相机。因此，“相机”很像抽象（基）类；“Olympus E-M5”很像具体（派生）类，而我手中的实际相机（如果我买了它）很像该类的一个对象。

#### 12.2.2 访问控制

类 `Shape` 将所有数据成员声明为 `private`：

```
private:
    Window* parent_window = nullptr; // The window in which the Shape appears
    vector<Point> points; // not used by all shapes
    Color lcolor = Color::black; // color for lines and characters (with default)
    Line_style ls; // use the default line style
    Color fcolor = Color::invisible; // fill color (default: no color)
```

数据成员的初始化器不依赖于构造函数参数，因此我们在数据成员声明中指定了它们。一如既往，vector 的默认值为“空”，因此我们不必明确说明。构造函数将应用这些默认值。

由于 `Shape` 的数据成员被声明为 `private`，我们需要提供访问函数。有几种可能的样式来做到这一点。我们选择了一种我们认为简单、方便且易读的样式。如果我们有一个表示属性 `X` 的成员，我们提供一对函数 `X()` 和 `set_X()`，分别用于读取和写入。例如：



```cpp
void Shape::set_color(Color col)
{
 icolor = col;
}
```

```cpp
Color Shape::color() const
{
 return icolor;
}
```

这种风格的主要不便之处在于，你不能让成员变量与其读取函数同名。一如既往，我们为函数选择了最方便的名称，因为它们是公共接口的一部分。我们称呼私有变量为什么，关系远没有那么大。请注意我们使用 const 的方式，以指示读取函数不会修改其 Shape（§8.7.4）。

Shape 维护一个名为 points 的 Point 向量，Shape 为其派生类维护这个向量。我们提供 add() 函数用于向 points 添加 Point：

```cpp
void Shape::add(Point p) // protected
{
 points.push_back(p);
}
```

当然，points 初始为空。我们决定为 Shape 提供一个完整的函数式接口，而不是让用户（甚至包括从 Shape 派生的类的成员函数）直接访问数据成员。对有些人来说，提供函数式接口是不言而喻的，因为他们认为将类的任何数据成员设为公共都是糟糕的设计。对另一些人来说，我们的设计似乎过于限制，因为我们不允许直接写入派生类的所有成员。

从 Shape 派生的形状，例如 Circle 和 Polygon，知道其点的含义。基类 Shape 不“理解”这些点；它只存储它们。因此，派生类需要控制如何添加点。例如：

- Circle 和 Rectangle 不允许用户添加点；那根本说不通。多出来一个点的矩形是什么东西？（§10.7.4，§11.7.5）。
- Lines 只允许添加点对（而不是单个点；§11.3）。
- Open_polyline 和 Marks 允许添加任意数量的点。
- Polygon 只允许通过检查交点的 add() 添加点（§11.7.1）。

我们将 add() 设为 protected（即仅从派生类可访问），以确保派生类控制如何添加点。如果 add() 是 public（任何人都可以添加点）或 private（只有 Shape 可以添加点），这种功能与我们形状理念的紧密匹配就不可能实现。

同样，我们将 set_point() 设为 protected。一般来说，只有派生类才知道点的含义，以及是否可以在不违反不变式（§8.4.3）的情况下更改它。例如，如果我们有一个定义为六个点集合的 Regular_hexagon 类，仅更改单个点就会使结果图形“不是正六边形”。事实上，在我们的示例类和代码中并未发现 set_point() 的需求，因此提供 set_point() 只是为了确保“可以读取和设置 Shape 的每个属性”这一规则成立。例如，如果我们想要一个 Mutable_rectangle，可以从 Rectangle 派生它并提供更改点的操作。

我们将 Point 向量 points 设为 private，以防止其被不希望的修改。为了使其有用，我们还需要提供对它的访问：

```cpp
void Shape::set_point(int i, Point p)     // not used; not necessary so far
{
    points[i] = p;
}

Point Shape::point(int i) const
{
    return points[i];
}

int Shape::number_of_points() const
{
    return points.size();
}
```

在派生类成员函数中，这些函数的使用方式如下：

```cpp
void Lines::draw_specs(Painter& painter) const     // draw lines connecting pairs of points
{
    if (color().visibility())
        for (int i=1; i<number_of_points(); i+=2)
            painter.draw_line(point(i-1),point(i));
}
```

你可能会担心所有这些平凡的访问函数。它们效率低下吗？它们会减慢程序吗？它们会增加生成代码的大小吗？不，编译器会将它们全部内联（“inlined”）掉。例如，调用 number_of_points() 占用的内存字节数和执行的指令数，与直接调用 points.size() 完全相同。

这些访问控制考量和决策很重要。我们本可以提供这个接近最小化的 Shape 版本：

```cpp
struct Shape {     // close-to-minimal definition - too simple - not used
    Shape(Initializer_list<Point> = {});     // deal with color and draw_specs
    void draw() const;     // draw this specific shape
    virtual void draw_specs(Painter& painter) const;     // draw this specific shape
    virtual void move(int dx, int dy);     // move the shape +=dx and +=dy
    virtual ~Shape(){};

    Window* parent_window;
    vector<Point> points;     // not used by all shapes
    Color icolor;
    Line_style ls;
    Color fcolor;
};
```

通过额外的 14 个成员函数和两行访问说明（private: 和 protected:），我们增加了什么价值？基本答案是，保护表示形式可以确保它不会以类设计师未预料的方式改变，从而让我们以更少的努力编写更好的类。这是关于“不变式”（§8.4.3）的论点。在这里，在定义从 `Shape` 派生的类时，我们将指出这些优势。一个简单的例子是，`Shape` 的早期版本使用

```cpp
FL_Color lcolor;    // earlier: use FLTK's color type
int line_style;     // earlier: use a plain integer to represent a line style
```

结果证明这太受限了（`int` 线型不优雅地支持线宽，且 `FL_Color` 不支持 `invisible`），并导致了一些混乱的代码。如果这两个变量是公共的并且在用户代码中使用，我们只能以破坏该代码为代价来改进我们的接口库（因为它提到了 `lcolor` 和 `line_style` 这些名称）。

此外，访问函数通常提供记法上的便利。例如，`s.add(p)` 比 `s.points.push_back(p)` 更易于读写。

我们可以通过移除所有形状不需要的内容来进一步简化 `Shape`。例如，`Line` 不使用填充颜色，而 `Circle` 只使用一个 `Point`，而不是 `Point` 的 `vector`。这将使 `Shape` 成为 §12.3.5 中描述的纯接口，但也会迫使我们在特定形状的实现中重复大量代码。

#### 12.2.3 绘制形状

我们现在已经描述了类 `Shape` 的几乎所有内容，但真正的核心尚未描述：

```cpp
void draw(Painter& painter) const;    // deal with color and style and call draw_specifics
virtual void draw_specifics(Painter& painter) const;  // draw this specific shape appropriately
```

Shape 最基本的工作是绘制形状。我们可以从 `Shape` 中移除所有其他功能，或者让它不拥有自己的数据，而不会造成重大的概念损害（§12.5），但绘制是 `Shape` 的核心业务。它使用 Qt 和操作系统的基本机制来完成此工作，但从用户的角度来看，它仅提供两个函数：

- draw() 选择颜色和样式；然后调用 `draw_specifics()`；然后恢复颜色和样式。
- draw_specifics() 为特定的 `Shape` 在屏幕上绘制像素。

`draw()` 函数不使用任何新颖的技术。它只是调用 Qt 函数将颜色和样式设置为 `Shape` 中指定的内容，调用 `draw_specifics()` 在屏幕上执行实际绘制，然后将颜色和样式恢复到调用前的状态：

```cpp
void Shape::draw(Painter& painter) const
{
    painter.save();
    painter.set_line_style(style());
    painter.set_color(color());
    painter.set_fill_color(fill_color());
    draw_specifics(painter);
    painter.restore();
}
```

`Shape::draw()` 不直接处理填充颜色或线条的可见性。这些由单独的 `draw_specifics()` 函数处理，因为它们更了解如何解释这些内容。例如，对于非闭合形状（§11.7），`set_fill_color()` 是一个“空操作”，什么也不做。原则上，所有颜色和样式处理都可以委托给单独的 `draw_specifics()` 函数，但那会相当重复。

现在考虑一下我们如何处理 draw_specs()。稍微思考一下，你就会意识到，Shape 函数很难为每种形状绘制所有需要绘制的内容。要做到这一点，将要求每种形状的每个像素以某种方式存储在 Shape 对象中。如果我们保留 vector<Point> 模型，就必须存储大量的点。更糟的是，“屏幕”（即图形硬件）已经这样做了——而且做得更好。

为了避免这项额外工作和额外存储，Shape 采用了另一种方法：它给每个 Shape（即每个从 Shape 派生的类）一个机会来定义绘制它意味着什么。Text、Rectangle 或 Circle 类可能有自己聪明的绘制方式。事实上，大多数此类类都有。毕竟，此类类“确切地知道”它们应该代表什么。例如，Circle 由一个点和一个半径定义，而不是，比如说，大量的线段。在需要时从点和半径生成 Circle 所需的位图并不真的那么困难或昂贵。因此，Circle 定义了自己的 draw_specs()（我们希望调用它而不是 Shape 的 draw_specs()）。这就是 Shape::draw_specs() 声明中 virtual 的含义：

```cpp
struct Shape {
    // ...
    virtual void draw_specs(Painter& painter) const; // draw this specific shape appropriately
    // ...
};
```

```cpp
struct Circle : Shape {
    // ...
    void draw_specs(Painter& painter) const override;
    // ...
};
```

因此，Shape 的 draw_specs() 必须以某种方式在 Shape 是 Circle 时调用 Circle 的 draw_specs()，在 Shape 是 Rectangle 时调用 Rectangle 的 draw_specs()。这就是 draw_specs() 声明中 virtual 这个词所确保的：Circle 已经定义了自己的 draw_specs()（与 Shape 的 draw_specs() 具有相同的类型），因此将调用 Circle::draw_specs()。第 13 章展示了如何为 Text、Circle、Closed_polyline 等实现这一点。在派生类中定义一个函数，以便可以通过基类提供的接口使用它，这称为覆盖（overriding）。

请注意，尽管 draw_specs() 在 Shape 中起着核心作用，但它是 protected 的；它不打算由“普通用户”调用——那是 draw() 的作用——而只是作为 draw() 和从 Shape 派生的类使用的“实现细节”。

这完成了我们来自 §10.2 的显示模型。驱动屏幕的系统了解 Window。Window 了解 Shape 并可以调用 Shape 的 draw()。最后，draw() 调用特定种类形状的 draw_specs()。

如果我们对 Shape 进行更改，我们会调用 redraw() 来通知 Window 必须相应地刷新其在屏幕上的图像。

在用户代码中调用 Application 的 gui_main() 将启动显示引擎。





![](img/6af7720f6819df1efc73b9c641320024_379_0.png)

What gui_main()? 目前为止，我们在代码中实际上还没有见过 gui_main()（§14.7）。相反，我们使用 wait_for_button()，它以一种更简单直接的方式隐式调用显示引擎。

### 12.3 基类和派生类

让我们从更技术的角度来看基类和派生类；也就是说，仅在本节中，我们将讨论焦点从编程、应用设计和图形转移到编程语言特性上。在设计我们的图形接口库时，我们依赖三种关键的语言机制：

- 派生：一种从另一个类构建一个类的方法，使得新类可以用来替代原类。例如，Circle 派生自 Shape，换句话说，“Circle 是一种 Shape”或“Shape 是 Circle 的基类”。派生类（这里是 Circle）除了拥有自己的成员外，还获得其基类（这里是 Shape）的所有成员。这通常被称为继承，因为派生类“继承”了其基类的所有成员。在某些语境下，派生类被称为子类，基类被称为超类。

- 虚函数：在基类中定义一个函数的能力，当用户调用基类函数时，派生类中同名同类型的函数会被调用。例如，当 Window 为一个实际上是 Circle 的 Shape 调用 draw_specifics()（通过 draw()）时，执行的是 Circle 的 draw_specifics()，而不是 Shape 自己的 draw_specifics()。这通常被称为运行时多态、动态分派或运行时分派，因为被调用的函数是在运行时根据所用对象的类型确定的。

- 私有和受保护成员：我们将类的实现细节保持为私有，以保护它们免受可能使维护复杂化的直接使用（§12.2.2）。这通常被称为封装。

继承、运行时多态和封装的使用是面向对象编程最常见的定义。因此，除了其他编程风格外，C++ 直接支持面向对象编程。例如，在第 20 章和第 21 章中，我们将看到 C++ 如何支持泛型编程。C++ 从 Simula67 借用了——并明确致谢——其关键机制，Simula67 是第一种直接支持面向对象编程的语言（PPP2，第 22 章）。

这可是一大堆技术术语！但这一切到底是什么意思？它实际上在我们的计算机上是如何工作的？让我们先画一个简单的图形接口类图，展示它们的继承关系：

![](img/6af7720f6819df1efc73b9c641320024_380_0.png)

箭头从派生类指向其基类。此类图表有助于可视化类关系，并且常常出现在程序员的白板上。与商业框架相比，这是一个只有 16 个类的小型类层次结构，只有在 Open_polyline 的众多后代的情况下，层次结构才超过一层。显然，共同基类（Shape）是这里最重要的类，尽管它代表一个抽象概念，因此我们从不直接创建一个形状。

#### 12.3.1 对象布局

对象在内存中是如何布局的？如我们在 §8.4.1 中所见，类的成员定义了对象的布局：数据成员在内存中一个接一个地存储。当使用继承时，派生类的数据成员只是简单地添加在基类的数据成员之后。例如：

![](img/6af7720f6819df1efc73b9c641320024_381_0.png)

![](img/6af7720f6819df1efc73b9c641320024_381_1.png)

一个 Circle 拥有 Shape 的数据成员（毕竟，它是一种 Shape），并且可以作为 Shape 使用。此外，Circle 有其自己的数据成员 r，放置在继承的数据成员之后。

为了处理虚函数调用，我们需要（并且拥有）Shape 对象中的一段额外数据：一些东西来告诉我们当调用 Shape 的 draw_specifics() 时，实际上调用的是哪个函数。通常的做法是添加一个函数表的地址。这个表通常被称为 vtbl（“虚表”或“虚函数表”），其地址通常被称为 vptr（“虚指针”）。我们将在第 17 章和第 18 章讨论指针；在这里，它们表现得像引用。给定的实现可能为 vtbl 和 vptr 使用不同的名称。将 vptr 和 vtbl 添加到图中，我们得到：

![](img/6af7720f6819df1efc73b9c641320024_381_2.png)

由于 draw_specifics() 是第一个虚函数，它在 vtbl 中获得第一个槽位，随后是 move()，即第二个虚函数。一个类可以拥有你想要的任意数量的虚函数；其 vtbl 将根据需要足够大（每个虚函数一个槽位）。现在当我们调用 x.draw_specifics() 时，编译器生成对 x 的 vtbl 中 draw_specifics() 槽位所找到的函数的调用。基本上，代码只是遵循图中的箭头。所以如果 x 是一个 Circle，将调用 Circle::draw_specifics()。如果 x 是一种类型，比如说 Open_polyline，它使用与 Shape 定义的完全相同的 vtbl，将调用 Shape::draw_specifics()。同样，Circle 没有定义自己的 move()，所以如果 x 是一个 Circle，x.move() 将调用 Shape::move()。基本上，为虚函数调用生成的代码只是找到 vptr，利用它找到正确的 vtbl，然后在那里调用适当的函数。代价大约是两次内存访问加上普通函数调用的代价。这很简单且很快。

Shape 是一个抽象类，所以你实际上不能拥有一个仅仅是 Shape 的对象，但 Open_polyline 将具有与“普通形状”完全相同的布局，因为它既不添加数据成员也不定义虚函数。每个带有虚函数的类只有一个 vtbl，而不是每个对象一个，因此 vtbl 倾向于不会显著增加程序的目标代码大小。

请注意，我们在这张图中没有画任何非虚函数。我们不需要这样做，因为调用此类函数的方式没有什么特别之处，并且它们不会增加其类型对象的大小。

定义一个与基类中的虚函数（例如 Circle::draw_specifics()）同名同类型的函数，使得派生类的函数被放入 vtbl 而不是基类的版本，这称为覆盖。例如，Circle::draw_specifics() 覆盖了 Shape::draw_specifics()。

为什么我们要告诉你 vtbl 和内存布局？你需要知道这些才能使用面向对象编程吗？不需要。然而，许多人强烈偏好了解事物是如何实现的（我们属于这类人），当人们不理解某事时，神话就会产生。我们遇到过害怕虚函数的人，“因为它们很昂贵。”为什么？多昂贵？与什么相比？成本在哪里会重要？我们解释虚函数的实现模型，以便你不会有这样的恐惧。当我们需要在运行时从未知的一组替代方案中进行选择时，我们无法通过使用其他语言特性来比虚函数调用编写出更快或使用更少内存的功能。你可以亲自验证：在对效率发表看法之前先进行测量（§20.4）。

#### 12.3.2 派生类和定义虚函数

我们通过在类名之后提及一个基类来指定一个类是派生类。例如：

```
struct Circle : Shape { /* ... */ };
```

默认情况下，struct 的成员是公有的（§8.3），这将包括基类的公有成员。我们也可以等价地说：

```
class Circle : public Shape { public: /* ... */ };
```

Circle 的这两个声明完全等价，但你可以和人们就哪个更好进行许多漫长而无果的讨论。我们认为时间可以花在其他更有成效的话题上。

当你需要 public 时，当心忘记它。例如：

```
class Circle : Shape { private: /* ... */ }; // 可能是个错误
```

这将使 Shape 成为 Circle 的私有基类，使得 Circle 无法访问 Shape 的公有函数。这不太可能是你的本意。一个好的编译器会警告这个可能的错误。私有基类是有用的，但那些超出了本书的范围。

虚函数必须在其类声明中声明为 virtual，但关键字 virtual 在类之外既不需要也不允许。例如：



```cpp
struct Shape {
  // ...
  virtual void draw_specifics(Painter& painter) const;
  virtual void move();
  // ...
};
```

```cpp
virtual void Shape::draw_specs(Painter& painter) const { /* ... */ } // error: "virtual" outside class
void Shape::move() { /* ... */ } // OK
```

#### 12.3.3 重写

当你想要重写一个虚函数时，必须使用与基类中完全相同的名称和类型。例如：

```cpp
struct Circle : Shape {
  void draw_specifics(int) const; // probably a mistake (int argument?)
  void drawlines() const; // probably a mistake (misspelled name?)
  void draw_specifics(); // probably a mistake (const missing?)
  void draw_specifics() const; // probably a mistake (Painter& argument missing?)

  void draw_specifics(Painter&) const; // OK: implicit override
  void draw_specifics(Painter&) const override; // OK: explicit override
  // ...
};
```

这里，编译器会看到四个与 Shape::draw_specs() 无关的函数（因为它们名称或类型不同），因此不会重写它们。一个好的编译器会警告这些可能的错误。

draw_specs() 示例是真实的，因此在所有细节上可能难以跟上，所以这里有一个纯粹的技术示例来说明重写：

```cpp
struct B {
  virtual void f() const { cout << "B::f "; }
  void g() const { cout << "B::g "; } // not virtual
};
```

```cpp
struct D : B {
  void f() const { cout << "D::f "; } // overrides B::f
  void g() const { cout << "D::g "; }
};
```

```cpp
struct DD : D {
  void f() { cout << "DD::f "; } // doesn't override D::f (not const)
  void g() const { cout << "DD::g "; }
};
```

这里，我们有一个带有（仅）一个虚函数 f() 的小型类层次结构。我们可以尝试使用它。特别是，我们可以尝试调用 f() 和非虚函数 g()，这是一个不知道它要处理什么类型的对象的函数，只知道它是 B（或从 B 派生的某个东西）：

```cpp
void call(const B& b)
{
    b.f();
    b.g();
}
```

```cpp
int main()
{
    B b;
    D d;
    DD dd;
    call(b);
    call(d);
    call(dd);

    b.f();
    b.g();

    d.f();
    d.g();

    dd.f();
    dd.g();
}
```

你将得到

```
B::f B::g D::f D::g B::f B::g D::f D::g DD::f DD::g
```

当你明白为什么时，你就了解了继承和虚函数的机制。

显然，很难跟踪哪个派生类函数旨在重写哪个基类函数。幸运的是，我们可以获得编译器的帮助来检查。我们可以显式声明一个函数旨在重写。假设派生类函数旨在重写，我们可以通过添加 override 来说明，示例变为

```cpp
struct B {
    virtual void f() const { cout << "B::f "; }
    void g() const { cout << "B::g "; }    // not virtual
};
```

```cpp
struct D : B {
    void f() const override { cout << "D::f\n"; } // overrides B::f
    void g() override { cout << "D::g\n"; } // error: no virtual B::g to override
};

struct DD : D {
    void f() override { cout << "DD::f\n"; } // error: doesn't override: D::f is not const
    void g() const override { cout << "DD::g\n"; } // error: no virtual D::g to override
};
```

在大型复杂的类层次结构中，显式使用 override 特别有用。

#### 12.3.4 访问控制

C++ 提供了访问类成员的简单模型。类的成员可以是：

- 私有：如果成员是私有的，其名称只能由声明它的类的成员使用。
- 保护：如果成员是保护的，其名称只能由声明它的类的成员以及从该类派生的类的成员使用。
- 公有：如果成员是公有的，其名称可以由所有函数使用。

或者图形化表示：

![](img/6af7720f6819df1efc73b9c641320024_385_0.png)

基类也可以是私有、保护或公有：

- 如果类 D 的基类是私有的，其公有和保护成员名称只能由 D 的成员使用。
- 如果类 D 的基类是保护的，其公有和保护成员名称只能由 D 的成员以及从 D 派生的类的成员使用。
- 如果基类是公有的，其公有成员名称可以由所有函数使用。

这些定义忽略了“友元”概念和一些次要细节，这些超出了本书的范围。如果你想成为语言律师，你需要研究 Stroustrup: The Design and Evolution of C++ [DnE]、C++ 编程语言史论文 [HOPL-4] 以及 The C++ Programming Language。C++ 的官方定义是 ISO C++ 标准。我们不建议成为语言律师（知道语言每一个细微细节的人）；成为程序员（软件开发人员、工程师、用户，或者你喜欢称呼实际使用语言的人）要有趣得多，并且通常对社会更有用。

#### 12.3.5 纯虚函数

抽象类是只能用作基类的类。我们使用抽象类来表示抽象概念；也就是说，我们使用抽象类来表示相关实体共同特征的概括。厚厚的哲学书籍试图精确定义 _抽象概念_（或 _抽象_ 或 _概括_ 或 ...）。无论我们如何在哲学上定义它，抽象概念的概念都非常有用。例如，“动物”（与任何特定类型的动物相对）、“设备驱动程序”（与任何特定类型设备的驱动程序相对）和“出版物”（与任何特定类型的书籍或杂志相对）。在程序中，抽象类通常定义相关类组（_类层次结构_）的接口。

在 §12.2.1 中，我们了解了如何通过将构造函数声明为 `protected` 来使类成为抽象类。还有另一种——且更常见——使类成为抽象类的方法：声明一个或多个虚函数必须在某个派生类中重写。例如：

```cpp
class B { // abstract base class
public:
    virtual void f() = 0; // pure virtual function
    virtual void g() = 0;
};
```

```cpp
B b; // error: B is abstract
```

奇怪的 `=0` 表示法表示虚函数 `B::f()` 和 `B::g()` 是“纯”的；也就是说，它们必须在某个派生类中重写。由于 `B` 具有纯虚函数，我们无法创建类 `B` 的对象。重写纯虚函数解决了这个“问题”：

```cpp
class D1 : public B {
public:
    void f() override;
    void g() override;
};
```

```cpp
D1 d1; // OK
```

请注意，除非所有纯虚函数都被重写，否则生成的类仍然是抽象类：

```cpp
class D2 : public B {
public:
    void f() override;
    // no g()
};
```

```cpp
D2 d2; // error: D2 is (still) abstract
```

```cpp
class D3 : public D2 {
public:
    void g() override;
};
```

```cpp
D3 d3; // OK
```

具有纯虚函数的类往往是纯接口；也就是说，它们往往没有数据成员（数据成员将在派生类中），因此也没有构造函数（如果没有数据成员需要初始化，不太可能需要构造函数）。

### 12.4 其他 Shape 函数

为了完善 Shape，我们需要处理 Shape 的复制。我们还展示如何在屏幕上移动 Shape。

#### 12.4.1 复制

Shape 类声明了其拷贝构造函数和拷贝赋值运算符为已删除：

```cpp
Shape(const Shape&) = delete;
Shape& operator=(const Shape&) = delete; // prevent copying
```

这消除了 Shapes 以及每个从 Shape 派生且未定义其自身复制操作的类的默认复制操作（我们不会这样做）。考虑：

```cpp
void copy_to(Circle& c, Rectangle& r)
{
    c = r; // this doesn't look innocent at all (and fortunately it is an error)
    ...
}
```

将 Rectangle 赋值给 Circle 没有意义：

- Rectangle 由两个 Points 表示。
- Circle 由一个 Point 和一个 int 表示。

这两个对象甚至大小都不相同！如果允许，Rectangle 会被复制到哪个空间中（§12.3.1）？此外，Circle 和 Rectangle 有完全不同的 draw_specific() 函数。

那么，如果我们没有禁止它，c=r 为什么会起作用呢？如果允许复制 Shapes，将调用 Shape 的拷贝赋值运算符，将 Circle 和 Rectangle 视为 Shapes：

```cpp
Shape& operator=(const Shape&); // copy assignment
```

要使其有意义地实现通常是不可能的。例如，将 Circle 赋值给 Rectangle 根本没有意义。对于那些赋值有意义的 Shape 对，我们可以定义函数来处理这些特殊情况。

基本上，类层次结构加上按引用传递和默认复制是不兼容的。当你设计一个旨在作为基类（即至少有一个虚函数）的类时，使用 =delete 禁用其拷贝构造函数和拷贝赋值运算符，就像对 Shape 所做的那样。另请参见 §12.3。





#### 12.4.2 移动图形

Shape 的 move() 函数只是移动相对于当前位置存储的每个点：

```cpp
void Shape::move(int dx, int dy) // move the shape +=dx and +=dy
{
    for (auto& xy : points) {
        xy.x += dx;
        xy.y += dy;
    }
    redraw();
}
```

与 draw_specifics() 类似，move() 是虚函数，因为派生类可能拥有需要移动而 Shape 不知道的数据。例如，参见 Axis (§10.7.1, §13.4)。每个从 Shape 派生且不将所有数据都存储在 Shape 中的类都必须定义自己的 move()。

请注意 redraw() 的调用。对 Shape 进行更改后，必须告诉 Window 刷新该 Shape 在屏幕上的图像 (§12.2.3)。

### 12.5 面向对象编程的优势

当我们说 Circle 是从 Shape 派生的，或者说 Circle 是一种 Shape 时，我们这样做是为了获得（两者之一或两者兼有）

- 接口继承：期望一个 Shape（通常作为引用参数）的函数可以接受一个 Circle（并可以通过 Shape 提供的接口使用 Circle）。
- 实现继承：当我们定义 Circle 及其成员函数时，可以利用 Shape 提供的设施（如数据和成员函数）。

不提供接口继承的设计（即派生类对象不能作为其公有基类对象使用的设计）是糟糕且容易出错的设计。例如，我们可以定义一个名为 Never_do_this 的类，以 Shape 作为其公有基类。然后我们可以用一个不绘制图形，而是将其中心向左移动 100 像素的函数来重写 Shape::draw_specifics()。这种“设计”有致命缺陷，因为尽管 Never_do_this 提供了 Shape 的接口，但其实现并未维护 Shape 所要求的语义（含义、行为）。千万不要这样做！

接口继承之所以得名，是因为其优势来自使用基类提供的接口（“接口”：此处为 Shape）的代码，而无需了解派生类（“实现”：此处为从 Shape 派生的类）。

实现继承之所以得名，是因为其优势来自基类（此处为 Shape）提供的设施对派生类（例如 Circle）实现的简化。

请注意，我们的图形设计在很大程度上依赖接口继承：“图形引擎”调用 Shape::draw()，而 Shape::draw() 又调用 Shape 的虚函数 draw_specifics() 来完成在屏幕上放置图像的实际工作。既“图形引擎”也好，Shape 类也罢，都不知道存在哪些种类的图形。特别是，我们的“图形引擎”（目前是 Qt 加上操作系统的图形设施）是在我们的图形类之前多年编写和编译的！我们只需定义特定的图形，并将它们作为 Shape attach() 到 Window 上（Window::attach() 接受一个 Shape& 参数）。此外，由于 Shape 类不知道你的图形类，因此每次定义新的图形接口类时，都不需要重新编译 Shape。

换句话说，我们可以在不修改现有代码的情况下向程序中添加新的 Shape。这是软件设计/开发/维护的圣杯：在不修改系统的情况下扩展系统。在不修改现有类的情况下可以进行的更改是有限的（例如，Shape 提供的服务范围相当有限），并且该技术并不适用于所有编程问题（例如，参见第 15 章 – 第 18 章，我们在其中定义了一个 Vector；继承对此帮助不大）。然而，接口继承是设计和实现能够抵御变化的系统的最强大技术之一。

同样，实现继承也有很多可提供的，但它并非万能药。通过将有用的服务放在 Shape 中，我们避免了在派生类中一遍又一遍地重复工作。这在实际代码中可能非常重要。然而，代价是：对 Shape 接口的任何更改或对 Shape 数据成员布局的任何更改都需要重新编译所有派生类及其用户。对于广泛使用的库，这种重新编译可能根本不可行。当然，有方法可以在避免大部分问题的同时获得大部分好处；参见 §12.3.5。

## 练习

不幸的是，我们无法为理解一般设计原则构建练习，因此这里我们专注于支持面向对象编程的语言特性。

- [1] 定义一个带有虚函数 vf() 和非虚函数 f() 的类 B1。在类 B1 内部定义这两个函数。使每个函数输出其名称（例如，B1::vf()）。将函数设为公有。创建一个 B1 对象并调用 f()。
- [2] 从 B1 派生一个类 D1 并重写 vf()。创建一个 D1 对象并为其调用 vf() 和 f()。
- [3] 定义一个 B1 的引用（B1&）并将其初始化为刚才定义的 D1 对象。为该引用调用 vf() 和 f()。
- [4] 现在为 D1 定义一个名为 f() 的函数并重复 1–3。解释结果。
- [5] 向 B1 添加一个名为 pvf() 的纯虚函数并尝试重复 1–4。解释结果。
- [6] 定义一个从 D1 派生的类 D2 并在 D2 中重写 pvf()。创建一个 D2 类对象并为其调用 f()、vf() 和 pvf()。
- [7] 定义一个带有纯虚函数 pvf() 的类 B2。定义一个带有字符串数据成员和重写 pvf() 的成员函数的类 D21；D21::pvf() 应输出字符串的值。定义一个与 D21 完全相同但其数据成员为 int 的类 D22。定义一个接受 B2& 参数并为其参数调用 pvf() 的函数 f()。用 D21 和 D22 调用 f()。

## 复习

- [1] 什么是应用领域？
- [2] 命名的理想是什么？
- [3] 我们可以命名什么？
- [4] Shape 提供哪些服务？
- [5] 抽象类与非抽象类有何不同？
- [6] 如何使类成为抽象类？
- [7] 访问控制控制什么？
- [8] 将数据成员设为私有有什么好处？
- [9] 什么是虚函数，它与非虚函数有何不同？
- [10] 什么是基类？
- [11] 什么使类成为派生类？
- [12] 我们所说的对象布局是什么意思？
- [13] 你可以做什么来使类更易于测试？
- [14] 什么是继承图？
- [15] 受保护成员与私有成员有何区别？
- [16] 从类派生的类可以访问哪些成员？
- [17] 纯虚函数与其他虚函数有何不同？
- [18] 为什么要将成员函数设为虚函数？
- [19] 为什么 _不_ 将成员函数设为虚函数？
- [20] 为什么要将虚成员函数设为纯虚函数？
- [21] 重写是什么意思？
- [22] 为什么应该始终禁止类层次结构中类的复制操作？
- [23] 接口继承与实现继承有何不同？
- [24] 什么是面向对象编程？

## 术语

| 抽象类 | 可变性 | 公有 | 访问控制 |
| :--- | :--- | :--- | :--- |
| 对象布局 | 纯虚函数 | 基类 | 面向对象 |
| 子类 | 派生类 | 重写 | 父类 |
| 分发 | 多态 | 虚函数 | 封装 |
| 私有 | 虚函数调用 | 继承 | 受保护 |
| 虚函数表 | =0 | OOP | =delete |

## 课后练习

- [1] 定义两个类 Smiley 和 Frowny，它们都从类 Circle 派生，并各有两只眼睛和一张嘴。接下来，从 Smiley 和 Frowny 派生类，为每个类添加一个合适的帽子。
- [2] 尝试复制一个 Shape。会发生什么？
- [3] 定义一个抽象类并尝试定义该类型的对象。会发生什么？
- [4] 定义一个类 Immutable_Circle，它与 Circle 类似但不能移动。
- [5] 定义一个 Striped_rectangle，其中不使用填充，而是通过在矩形内部绘制一像素宽的水平线来“填充”矩形（例如，每隔一条线这样绘制）。你可能需要调整线宽和行间距以获得喜欢的图案。





- [6] 使用 Striped_rectangle 的技术定义一个 Striped_circle。
- [7] 使用 Striped_rectangle 的技术定义一个 Striped_closed_polyline（这需要一些算法上的创造性）。
- [8] 定义一个表示正八边形的类 Octagon。编写一个测试来测试它的所有函数（由你定义或从 Shape 继承而来）。
- [9] 定义一个类 Rounded，它类似于 Rectangle，只是带有圆角。使用你可以在 www.stroustrup.com/programming.html 的 PPP 支持代码中找到的类 Arc。测试它。
- [10] 定义一个类 Box，它是一个像 Rectangle 这样的封闭形状（因此具有填充颜色），只是带有圆角。使用你可以在 www.stroustrup.com/programming.html 的 PPP 支持代码中找到的类 Pie。
- [11] 定义一个 Group，它是 Shapes 的容器，对 Group 的各个成员应用合适的操作。提示：Vector_ref。使用 Group 定义一个跳棋（西洋跳棋）棋盘，其中棋子可以在程序控制下移动。
- [12] 定义一个类 Pseudo_window，尽可能使其看起来像一个 Window，无需费太大力气。它应该有圆角、标签和控制图标。也许你可以添加一些假的“内容”，例如图像。它不需要真正做任何事情。让它出现在 Simple_window 内是可以接受的（并且确实推荐的）。
- [13] 定义一个从 Shape 派生的 Binary_tree 类。将层数作为参数（levels=0 表示没有节点，levels=1 表示一个节点，levels=2 表示一个顶部节点带有两个带有两个子节点的节点，levels=3 表示一个顶部节点带有两个子节点，每个子节点又带有两个子节点，以此类推）。让一个节点由一个小圆表示。用线连接节点（按惯例）。附注：在计算机科学中，树通常从顶部节点向下生长（有趣但合乎逻辑地，常被称为根）。
- [14] 修改 Binary_tree，使用虚函数来绘制其节点。然后，从 Binary_tree 派生一个新类，覆盖该虚函数以使用不同的节点表示（例如三角形）。
- [15] 修改 Binary_tree，接受一个参数（或多个参数）以指示用于连接节点的线条类型（例如，向下的箭头或向上的红色箭头）。注意本练习和上一个练习如何使用两种替代方法使类层次结构更灵活、更有用。
- [16] 向 Binary_tree 添加一个操作，向节点添加文本。你可能需要修改 Binary_tree 的设计以优雅地实现这一点。选择一种识别节点的方式；例如，你可以给出字符串 "lrlr" 用于在二叉树中向左、向右、向左、向右、向左下导航（根节点将同时匹配初始 l 和初始 r）。
- [17] 定义一个带有四个虚函数 on()、off()、set_level(int) 和 show() 的 Controller 类。从 Controller 派生至少两个类。一个应该是一个简单的测试类，其中 show() 打印出类是设置为开启还是关闭以及当前级别是什么。第二个派生类应该以某种方式控制 Shape 的线条颜色；“级别”的确切含义由你决定。尝试找到第三个可以用这样的 Controller 类控制的“东西”。
- [18] C++ 标准库中定义的异常，例如 exception、runtime_error 和 out_of_range（§4.6.3），被组织成一个类层次结构（带有一个返回字符串的虚函数 what()，该字符串据说解释了哪里出错了）。搜索你的信息来源，了解 C++ 标准异常类层次结构，并绘制其类层次结构图。

## 后记

软件的理想不是构建一个能做所有事情的单一程序。理想是构建大量紧密反映我们概念的类，它们协同工作，使我们能够以优雅的方式构建应用程序，付出最小的努力（相对于任务的复杂性），具有足够的性能，并且对产生的结果是正确的有信心。这样的程序是可理解且可维护的，而仅仅是为了尽快完成特定工作而随意拼凑的代码则不是。类、封装（由 private 和 protected 支持）、继承（由类派生支持）和运行时多态性（由虚函数支持）是我们用于构建系统的最强大工具之一。

## 绘制函数和数据

> 最好是好的敌人。– 伏尔泰

如果你从事任何经验科学领域，你需要绘制数据图。如果你从事任何使用数学建模现象的领域，你需要绘制函数图像。本章讨论了此类图形的基本机制。一如既往，我们展示了这些机制的使用，并讨论了它们的设计。关键示例是绘制一个参数的函数以及显示从文件读取的值。

- §13.1 简介
- §13.2 绘制简单函数
- §13.3 Function
  - 默认参数；更多示例；Lambda 表达式
- §13.4 Axis
- §13.5 近似
- §13.6 绘制数据
  - 读取文件；常规布局；缩放数据；构建图形

### 13.1 简介

与你若将此类可视化作为主要职业时会使用的专业软件系统相比，这里介绍的设施很原始。我们的主要目标不是输出的优雅，而是理解如何生成此类图形输出以及所使用的编程技术。你会发现，这里介绍的设计技术、编程技术和基本数学工具比所介绍的图形设施具有更长期的价值。因此，请不要太快地浏览代码片段——它们包含的内容远不止它们计算和绘制的形状。

### 13.2 绘制简单函数

让我们开始。让我们看看我们可以绘制什么以及绘制它们需要什么代码。特别是，查看所使用的图形接口类。首先，这里是一个抛物线、一条水平线和一条斜线：

![](img/6af7720f6819df1efc73b9c641320024_394_0.png)

实际上，由于本章是关于绘制函数的，那条水平线不只是一条水平线；它是我们从绘制函数中得到的

```
double one(double) { return 1; }
```

这是我们能想到的最简单的函数：它是一个带有一个参数的函数，对于每个参数都返回 1。由于我们不需要该参数来计算结果，因此无需为其命名。对于每个作为参数传递给 one() 的 x，我们得到 y 值 1；也就是说，该线由所有 x 的 (x,y)==(x,1) 定义。

像所有初学者的数学论证一样，这有些琐碎和吹毛求疵，所以让我们看看一个稍微复杂一点的函数：

```
double slope(double x) { return 0.5*x; } // the slope is 0.5
```

这是生成斜线的函数。对于每个 x，我们得到 y 值 0.5*x。换句话说，(x,y)==(x,0.5*x)。两条线相交的点是 (2,1)。

现在我们可以尝试一些稍微有趣的东西，即这本书中反复出现的平方函数：

```
double square(double x) { return x*x; }
```

如果你记得高中几何（即使你不记得），这定义了一个抛物线，其最低点在 (0,0) 并且关于 y 轴对称。换句话说，(x,y)==(x,x*x)。因此，抛物线与斜线接触的最低点是 (0,0)。

以下是绘制这三个函数的代码：

```
constexpr int xmax = 600; // window size
constexpr int ymax = 400;

constexpr int x_orig = xmax/2; // position of (0,0) is center of window
constexpr int y_orig = ymax/2;
constexpr Point orig(x_orig,y_orig);

constexpr int r_min = -10; // range [-10:11]
constexpr int r_max = 11;

constexpr int n_points = 400; // number of points used in range

constexpr int x_scale = 30; // scaling factors
constexpr int y_scale = 30;

Simple_window win(Point(100,100),xmax,ymax,"Three functions");

Function s(one,r_min,r_max,orig,n_points,x_scale,y_scale);
Function s2(slope,r_min,r_max,orig,n_points,x_scale,y_scale);
Function s3(square,r_min,r_max,orig,n_points,x_scale,y_scale);

win.attach(s);
win.attach(s2);
win.attach(s3);
win.wait_for_button();
```

首先，我们定义一堆常量，这样就不必在代码中到处使用“魔术常量”。然后，我们创建一个窗口，定义函数，将它们附加到窗口，最后将控制权交给图形系统以进行实际绘制。

除了三个 Function s、s2 和 s3 的定义外，所有这些都是重复和“样板代码”：



```
Function s1 (one_r,min_r,max_r,orig,n_points,x_scale,y_scale);
Function s2 (slope_r,min_r,max_r,orig,n_points,x_scale,y_scale);
Function s3 (square_r,min_r,max_r,orig,n_points,x_scale,y_scale);
```

每个 Function 指定如何在窗口中绘制其第一个参数（一个接受一个 double 参数并返回 double 的函数）。第二个和第三个参数给出 x 的范围（即要绘图的函数的参数）：[r_min:r_max]。第四个参数（这里为 orig）告诉 Function 原点 (0,0) 应位于窗口中的何处。

如果你觉得参数过多令人困惑，我们同意。我们的理想是参数尽可能少，因为参数过多会造成混淆并为错误提供机会。然而，在这里我们需要它们。我们将在稍后解释最后三个参数（§13.3）。不过，首先，让我们为图表添加标签：

![](img/6af7720f6819df1efc73b9c641320024_396_0.png)

我们总是努力使图表自解释。人们并不总是阅读周围的文字，好的图表会被移动，导致周围文字“丢失”。我们作为图片本身一部分放入的任何内容最有可能被注意到，并且——如果合理的话——最有可能帮助读者理解我们正在展示的内容。在这里，我们只是在每个图表上放置一个标签。“标签”代码是三个 Text 对象（§11.8）：

```
Text ts (Point(100,y_orig-40),"one");
Text ts2 (Point(100,y_orig-orig/2-20),"0.5*x");
Text ts3 (Point(x_orig-100,20),"x*x");
win.set_label("Function graphing: label functions");
win.wait_for_button();
```

从本章开始，我们将省略将形状附加到窗口、为窗口添加标签以及等待用户点击“Next”的重复代码。

然而，那张图仍然不令人满意。我们注意到 0.5*x 在 (0,0) 处与 x*x 相切，而 one 在 (2,1) 处与 0.5*x 相交，但这太微妙了；我们需要坐标轴来给读者一个明确的线索，说明发生了什么。坐标轴的代码是两个 Axis 对象（§13.4）：

```
constexpr int xlength = xmax-40; // make the axis a bit smaller than the window
constexpr int ylength = ymax-40;
```

```
Axis x {Axis::x,Point{20,y_orig}, xlength, xlength/x_scale, "one notch == 1"};
Axis y {Axis::y,Point{x_orig,20}, ylength, ylength/y_scale, "one notch == 1"};
```

使用 xlength/x_scale 作为刻度数可确保一个刻度表示 1、2、3 等值。让坐标轴在 (0,0) 处交叉很方便。如果你更喜欢它们沿左边和底边（这与数据显示的惯例一致，§13.6），你当然也可以这样做。

为了区分坐标轴和数据，我们使用颜色：

```
x.set_color(Color::red);
y.set_color(Color::red);
```

结果如下

![](img/6af7720f6819df1efc73b9c641320024_397_0.png)

这可以接受，不过出于美观考虑，我们可能希望顶部留有一些空白，以匹配底部和两侧。将 x 轴标签进一步向左推可能也是个更好的主意。我们保留这些瑕疵是为了能够提及它们——总有更多美学细节可以改进。程序员艺术的一部分在于知道何时停止，并将节省的时间用于更好的事情（例如学习新技术或睡眠）。请记住：“最好是好的敌人。”

### 13.3 Function

Function 图形接口类定义如下：

```
using Fct = std::function<double(double)>; // function taking a double argument and returning a double

struct Function : Open_polyline {
    Function(Fct f, double r1, double r2, Point orig, int count = 100, double xscale = 25, double yscale = 25);
};
```

Function 是一个 Shape，其构造函数生成大量线段并将其存储在其 Shape 部分中。这些线段近似函数 f 的值。f 的值在 [r1:r2] 范围内均匀间距的值上计算 count 次：

```
Function::Function(Fct f, double r1, double r2, Point xy, int count, double xscale, double yscale)
// graph f(x) for x in [r1:r2] using count line segments with (0,0) displayed at xy
// x coordinates are scaled by xscale and y coordinates scaled by yscale
{
    if (r2-r1<=0) error("bad graphing range");
    if (count==0) error("non-positive graphing count");
    double dist = (r2-r1)/count;
    double r = r1;
    for (int i = 0; i<count; ++i) {
        add(Point{xy.x+round_to_int(r*xscale),xy.y-round_to_int(f(r)*yscale)});
        r += dist;
    }
}
```

xscale 和 yscale 值分别用于缩放 x 坐标和 y 坐标。我们通常需要缩放值，以使它们适当地适应窗口的绘图区域。

请注意，Function 对象不存储传递给其构造函数的值，因此我们无法稍后询问函数其原点在哪里、用不同的缩放重新绘制它等。它所做的只是存储点（在其 Shape 中）并在屏幕上绘制自身。如果我们希望在构造后更改 Function 的灵活性，我们将不得不存储想要更改的值（参见练习 2）。

当尝试将 Fct 与标准库数学函数（例如 cos）一起使用时，我们会得到一个不愉快的惊喜：

```
Function f3 {cos,min_r,max_r,orig,200,30,30}; // error: can't deduce type of argument "cos"
```

问题在于标准库提供了多个名为 cos 的余弦函数，因此编译器无法知道我们想要哪一个。解决这个问题有几种方法，但最简单的是定义一个专门为我们想要的类型（这里是 double）执行 cos 的函数：

```
double dcos(double d) { return cos(d); } // dcos() chooses cos(double)

// ...

Function f3 {dcos,min_r,max_r,orig,200,30,30};
```

#### 13.3.1 默认参数

请注意 Function 构造函数参数 xscale 和 yscale 在声明中被赋予了初始化值。这样的初始化值称为默认参数，如果调用者未提供值，则使用这些值。例如：

```
Function s(one, r_min, r_max, orig, n_points, x_scale, y_scale);
Function s2(slope, r_min, r_max, orig, n_points, x_scale); // no yscale
Function s3(square, r_min, r_max, orig, n_points); // no xscale, no yscale
Function s4(dsort, r_min, r_max, orig); // no count, no xscale, no yscale
```

这等价于

```
Function s(one, r_min, r_max, orig, n_points, x_scale, y_scale);
Function s2(slope, r_min, r_max, orig, n_points, x_scale, 25);
Function s3(square, r_min, r_max, orig, n_points, 25, 25);
Function s4(dsort, r_min, r_max, orig, 100, 25, 25);
```

默认参数作为提供多个重载函数的替代方案使用。与其定义一个带有三个默认参数的构造函数，我们本可以定义四个构造函数。那将需要更多工作，并且在四个构造函数的版本中，默认参数的性质隐藏在构造函数定义中，而不是从声明中一目了然。默认参数经常用于构造函数，但也可用于各种函数。你只能为尾随参数定义默认参数。例如：

```
Function(Fct f, double r1, double r2, Point orig,
int count = 100, double xscale, double yscale); // error
```

如果一个参数有默认参数，则所有后续参数也必须有一个：

```
Function(Fct f, double r1, double r2, Point orig,
int count = 100, double xscale=25, double yscale=25);
```

有时，选择好的默认参数很容易。例如 string 的默认值（空字符串）和 vector 的默认值（空向量）。在其他情况下，例如 Function，选择默认值就不那么容易了：我们经过一些实验和一次失败的尝试后才找到了我们使用的默认值。请记住，你不必提供默认参数，如果你觉得难以提供一个，就让用户来指定该参数。

#### 13.3.2 更多示例

我们添加了几个更多函数，一个来自标准库的简单余弦（cos），以及——仅为了展示如何组合函数——一个沿 0.5*x 斜率的斜率余弦：

```
double sloping_cos(double x) { return cos(x)+slope(x); }
```

结果如下



![](img/6af7720f6819df1efc73b9c641320024_400_0.png)

```
Function s4 (dcos, r_min, r_max, orig, 400, 30, 30);
s4.set_color(Color::blue);

Function s5 (sloping_cos, r_min, r_max, orig, 400, 30, 30);
s5.set_color(Color::green);

x.label.move(-160, 0);
x.notches.set_color(Color::dark_red);
```

除了添加这两个函数之外，我们还移动了 x 轴的标签，并且（仅为了展示如何操作）稍微改变了其刻度的颜色。

最后，我们绘制了一个对数函数、一个指数函数、一个正弦函数和一个余弦函数：

```
Function f1 (dlog, 0.000001, r_max, orig, 200, 30, 30); // log() logarithm, base e
Function f2 (dsin, r_min, r_max, orig, 200, 30, 30); // sin()
f2.set_color(Color::blue);

Function f3 (dcos, r_min, r_max, orig, 200, 30, 30); // cos()
Function f4 (dexp, r_min, r_max, orig, 200, 30, 30); // exp() exponential e^x
```

由于 log(0) 未定义（在数学上为负无穷），我们将 log 的范围从一个很小的正数开始。

这很混乱，仅仅是我们可以做的事情的一个示例，而不是风格推荐。

我们没有为这些函数加标签，而是使用了颜色。

结果是

![](img/6af7720f6819df1efc73b9c641320024_401_0.png)

#### 13.3.3 Lambda 表达式

仅为了将函数作为参数传递给 Function 而定义一个函数可能会很乏味。因此，C++ 提供了一种表示法，用于定义在需要的位置充当函数的东西。例如，我们可以这样定义 sloping_cos 形状：

```
Function s5([(double x) { return cos(x)+slope*x; }], r_min, r_max, orig, 400, 30, 30);
```

[(double x) { return cos(x)+slope*x; } 是一个 Lambda 表达式；也就是说，它是一个无名函数，可以在需要作为参数的位置直接定义。[] 被称为 Lambda 引入符。在 Lambda 引入符之后，Lambda 表达式指定所需的参数（参数列表）以及要执行的操作（函数体）。返回类型可以从 Lambda 体中推导。在这里，返回类型是 double，因为那是 cos(x)+slope(x) 的类型。如果我们愿意，可以使用后置返回类型表示法（§7.4.10）显式指定返回类型：

```
Function s5([(double x) -> double { return cos(x)+slope*x; }], r_min, r_max, orig, 400, 30, 30);
```

在我们的 Function 示例中，我们本可以使用 Lambda 表达式，而不是命名函数，来解决重载问题（§13.3）。例如：

```
Function f3([(double d) { return cos(d); }], r_min, r_max, orig, 200, 30, 30); // use cos(double)
```

如果我们只在一个地方需要 cos(double)，这样做是有意义的；但如果我们需要反复使用它，则不然。

为 Lambda 表达式指定返回类型很少有必要。主要原因是 Lambda 表达式应保持简单，以避免成为错误和混淆的来源。如果一段代码做了重要的事情，它应该被命名，并且可能需要注释，以便除原程序员以外的人也能理解。我们建议对任何不容易放在一两行中的内容使用命名函数。

Lambda 引入符可以用于让 Lambda 表达式访问局部变量（§21.2.3）。

### 13.4 坐标轴

无论在哪里呈现数据（例如，§13.6.4），我们都使用 Axis，因为没有允许我们理解其比例的信息的图表通常是可疑的。一个 Axis 由一条线、该线上的若干“刻度”以及一个文本标签组成。Axis 构造函数计算坐标轴线和（可选地）用作该线上刻度的线：

```
struct Axis : Shape {     // representation left public
    enum Orientation { x, y, z };
    Axis(Orientation d, Point xy, int length, int number_of_notches=0, string label = "");
    void draw_specifics(Painter& painter) const override;
    void move(int dx, int dy) override;
    void set_color(Color c);
    Text label;
    Line line;
    Lines notches;
};
```

label 和 notches 对象被设为公共，以便用户可以操作它们。例如，您可以给刻度设置与线不同的颜色，并 move() 标签到更方便的位置。Axis 是由若干半独立对象组成的对象示例。

Axis 构造函数放置线，并在 number_of_notches 大于零时添加“刻度”：

```
Axis::Axis(Orientation d, Point xy, int length, int n, string lab)
    :label(Point(0,0),lab), line(xy, (d==x) ? Point(xy.x+length,xy.y) : Point(xy.x,xy.y-length))
{
    if (length<0) error("bad axis length");
    switch (d) {
    case Axis::x:
        if (0<n) {        // add notches
            int dist = length/n;
            int x = xy.x+dist;
            for (int i = 0; i<n; ++i) {
                notches.add(Point(x,xy.y),Point(x,xy.y-5));
                x += dist;
            }
        }
        label.move(xy.x+length, xy.y+20);    // put the label under the line
        break;
    case Axis::y:
        if (0<n) {                    // add notches
            int dist = length/n;
            int y = xy.y+dist;
            for (int i = 0; i<n; ++i) {
                notches.add(Point(xy.x,y),Point(xy.x-5,y));
                y += dist;
            }
        }
        label.move(xy.x-10, xy.y-length);    // put the label at top
        break;
    case Axis::z:
        error("z axis not implemented");
    }
}
```

与大多数现实世界代码相比，这个构造函数非常简单，但请好好看一下它，因为它并不完全平凡，并且说明了一些有用的技术。请注意，我们如何将线存储在 Axis 的 Shape 部分中（使用 Shape::add()），但刻度存储在一个单独的对象（notches）中。这样，我们就可以独立操作线和刻度；例如，我们可以为每个设置自己的颜色。同样，标签放置在相对于其坐标轴的固定位置，但由于它是一个单独的对象，我们始终可以将其移动到更好的位置。我们使用枚举 Orientation 为用户提供方便且不易出错的表示法。

由于 Axis 有三个部分，当我们想要将 Axis 作为一个整体进行操作时，必须提供函数。例如：

```
void Axis::draw_specifics(Painter& painter) const
{
    line.draw_specifics(painter);    // the line
    notches.draw(painter);    // the notches may have a different color from the line
    label.draw(painter);    // the label may have a different color from the line
}
```

我们对刻度和标签使用 draw() 而不是 draw_specifics()，以便能够使用存储在它们中的颜色。线存储在 Axis::Shape 本身中，并使用存储在那里的颜色。我们可以单独设置线、刻度和标签的颜色，但从风格上讲，通常最好不要这样做，因此我们提供一个函数将三者都设置为相同的颜色：

```
void Axis::set_color(Color c)
{
    line.set_color(c);
    notches.set_color(c);
    label.set_color(c);
    redraw();
}
```

同样，Axis::move() 将 Axis 的所有部分一起移动：

```
void Axis::move(int dx, int dy)
{
    line.move(dx,dy);
    notches.move(dx,dy);
    label.move(dx,dy);
    redraw();
}
```

### 13.5 近似

在这里，我们给出了绘制函数的另一个小示例：我们“动画化”了指数函数的计算。目的是帮助您了解数学函数（如果您还不了解的话），展示图形如何用于说明计算，为您提供一些可阅读的代码，最后警告计算中常见的问题。

计算指数函数的一种方法是计算级数

$e^x \equiv 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \frac{x^4}{4!} + \cdots$

我们计算的这个序列的项数越多，e^x 的值就越精确；也就是说，我们计算的项数越多，结果中数学上正确的位数就越多。我们将计算这个序列，并在每一项之后绘制结果。这里的感叹号用于常见的数学含义：阶乘；也就是说，我们按顺序绘制这些函数：

```
exp0(x) = 0       // no terms
exp1(x) = 1       // one term
exp2(x) = 1+x     // two terms; pow(x,1)/fac(1)==x
exp3(x) = 1+x+pow(x,2)/fac(2)
exp4(x) = 1+x+pow(x,2)/fac(2)+pow(x,3)/fac(3)
exp5(x) = 1+x+pow(x,2)/fac(2)+pow(x,3)/fac(3)+pow(x,4)/fac(4)
...
```

每个函数都比前一个函数更接近 e^x 的近似值。在这里，pow(x,n) 是标准库函数，返回 x^n。标准库中没有阶乘函数，因此我们必须定义自己的：

```
int fac(int n)    // factorial(n); n!
{
    int r = 1;
    while (n>1) {
        r*=n;
        --n;
    }
    return r;
}
```





有关 fac() 的替代实现，请参见练习 1。有了 fac()，我们可以这样计算级数的第 n 项：

```cpp
double term(double x, int n) { return pow(x,n)/fac(n); } // nth term of series
```

有了 term()，计算精度为 n 项的指数现在很容易了：

```cpp
double exp_n(double x, int n) // sum of n terms for x
{
    double sum = 0;
    for (int i=0; i<n; ++i)
        sum+=term(x,i);
    return sum;
}
```

让我们用它来生成一些图形。首先，我们将提供一些坐标轴和“真实”的指数，即标准库 exp()，以便我们可以看到使用 exp_n() 的近似值有多接近：

```cpp
Function real_exp(exp_r,min_r,max_r,orig,200,x_scale,y_scale);
```

```cpp
real_exp.set_color(Color::blue);
```

但是我们如何使用 exp_n() 呢？从编程角度来看，困难在于我们的绘图类 Function 接受一个只有一个参数的函数，而 exp_n() 需要两个参数。就目前所见的 C++ 而言，这个问题没有真正优雅的解决方案。然而，lambda 表达式提供了一种方法（§21.2.3）。请考虑：

```cpp
for (int n = 0; n<50; ++n) {
    ostringstream ss;
    ss << "exp approximation: n==" << n ;
    win.set_label(ss.str());
    // get next approximation:
    Function e([n](double x) { return exp_n(x,n); },min_r,max_r,orig,200,x_scale,y_scale);
    win.attach(e);
    win.wait_for_button();
    win.detach(e);
}
```

lambda 引入符 [n] 表示 lambda 表达式可以访问局部变量 n。这样一来，对 exp_n(x,n) 的调用在创建其 Function 时获得其 n，并在 Function 内部的每次调用中获得其 x。

请注意循环中的最后一条 detach(e)。Function 对象 e 的作用域是 for 语句的块。每次进入该块时，我们都会得到一个名为 e 的新 Function，每次退出该块时，该 e 就会消失，并被下一个替换。窗口不得记住旧的 e，因为它已经被销毁了。因此，detach(e) 确保窗口不会尝试绘制已销毁的对象。

这首先会给出一个只有坐标轴和以蓝色呈现的“真实”指数的窗口：

![](img/6af7720f6819df1efc73b9c641320024_406_0.png)

我们可以看到 exp(0) 是 1，因此我们的蓝色“真实指数”在 (0,1) 处穿过 y 轴。如果仔细看，你会发现我们实际上将零项近似值（exp_n(x,0)=0）绘制为一条正好位于 x 轴上的黑线。点击“Next”，我们得到只使用一项的近似值。请注意，我们在窗口标签中显示近似值中使用的项数：

![](img/6af7720f6819df1efc73b9c641320024_406_1.png)

这就是函数 exp_n(x,1)=1，即仅使用序列中一项的近似值。它在 (0,1) 处与指数完美匹配，但我们可以做得更好：

![](img/6af7720f6819df1efc73b9c641320024_407_0.png)

使用两项（1+x），我们得到一条在 (0,1) 处穿过 y 轴的对角线。使用三项（1+x+pow(x,2)/fac(2)），我们可以看到收敛的开始：

![](img/6af7720f6819df1efc73b9c641320024_407_1.png)

使用十项时，对于大于 -3 的值，我们的效果相当好：

![](img/6af7720f6819df1efc73b9c641320024_408_0.png)

如果我们不太深入思考，可能会认为只需使用越来越多的项就能获得越来越好的近似值。然而，存在限制，在 13 项之后，奇怪的事情开始发生。首先，近似值开始变得稍微差一些，而在 18 项时会出现垂直线：

![](img/6af7720f6819df1efc73b9c641320024_408_1.png)

计算机的算术并非纯粹的数学。浮点数只是固定位数下对实数的近似。如果尝试将一个过大的整数放入 int 中，它会溢出，而 double 存储的是一个近似值。当我看到较大项数时的奇怪输出时，我最初怀疑我们的计算开始产生无法表示为 double 的值，因此我们的结果开始偏离数学上正确的答案。后来，我意识到 fac() 产生了无法存储在 int 中的值。将 fac() 修改为生成 double 解决了该问题。有关更多信息，请参见第 6 章的练习 10。

这张最后的图片也是对“看起来没问题”与“经过测试”并不相同这一原则的很好说明。在将程序交给他人使用之前，请先超出最初看起来合理的范围进行测试。除非你更清楚，否则稍微运行程序更长时间或使用稍微不同的数据可能会导致一团糟——就像本例中一样。

### 13.6 绘制数据

显示数据是一项技能高超且备受重视的工艺。做得好时，它结合了技术和艺术方面，并能显著增强我们对复杂现象的理解。然而，这也使得绘图成为一个巨大的领域，其大部分与编程技术无关。在这里，我们将只展示一个从文件读取数据并显示的简单示例。所示数据代表了几十年来日本人的年龄组。2023 线右侧的数据是预测：

![](img/6af7720f6819df1efc73b9c641320024_409_0.png)

我们将使用此示例来讨论呈现此类数据所涉及的编程问题：

- 读取文件
- 缩放数据以适应窗口
- 显示数据
- 为图表添加标签

我们不会深入探讨艺术细节。基本上，这是“极客图表”，而不是“图形艺术”。显然，当你需要时，你可以在艺术上做得更好。

给定一组数据，我们必须考虑如何最好地显示它。为了简化，我们将只处理使用二维易于显示的数据，但这占大多数人处理的数据的很大一部分。请注意，柱状图、饼图和类似的常见显示实际上只是以花哨的方式显示的二维数据。三维数据通常可以通过生成一系列二维图像、将多个二维图叠加到单个窗口中（如“日本年龄分布”示例中所做），或用信息标记单个点来处理。如果我们想超越这一点，我们将不得不编写新的图形类或采用另一个图形库。

因此，我们的数据基本上是值对，例如 (year,number of children)。如果我们有更多数据，例如 (year,number of children, number of adults,number of elderly)，我们只需决定想要绘制哪一对值——或哪些值对。在我们的示例中，我们简单地绘制了 (year,number of children)、(year,number of adults) 和 (year,number of elderly)。

查看一组 (x,y) 值对有多种方式。在考虑如何绘制此类集合时，重要的是要考虑一个值是否在某种程度上是另一个值的函数。例如，对于 (year,steel production) 值对，将钢产量视为年份的函数并将数据显示为连续线是非常合理的。Open_polyline (§11.6.1) 是绘制此类数据的明显选择。如果 y 不应被视为 x 的函数，例如 (gross domestic product per person,population of country)，则可以使用 Marks (§11.6.4) 来绘制未连接的点。

现在，回到我们的日本年龄分布示例。

#### 13.6.1 读取文件

年龄分布文件由类似这样的行组成：

```
{2010 : 13.1 63.8 23.0}
{2015 : 12.5 60.7 26.8}
{2020 : 11.7 59.2 29.1}
```

冒号后的第一个数字是人口中儿童（0–14 岁）的百分比，第二个是成年人（15–64 岁）的百分比，第三个是老年人（65 岁以上）的百分比。我们的任务是读取这些数据。请注意，数据的格式略显不规则。和往常一样，我们必须处理此类细节。

为了简化该任务，我们首先定义一个名为 Distribution 的类型来保存数据项，并定义一个输入运算符来读取此类数据项：

```cpp
struct Distribution {
    int year;
    double young, middle, old;
};
```





istream& operator>>(istream& is, Distribution& d)
// assume format: year : young middle old
{
    char ch1 = 0;
    char ch2 = 0;
    char ch3 = 0;
    Distribution dd;

    if (is >> ch1 >> dd.year
        >> ch2 >> dd.young >> dd.middle >> dd.old
        >> ch3) {
    }
    if (ch1 != ':' || ch2 != ':' || ch3 != '}') // format error
        is.clear(ios_base::failbit);
    else
        d = dd;
    return is;
}

这是第9章思想的直接应用。如果这段代码对你不清楚，请复习该章节。我们不需要定义Distribution类型和>>运算符。然而，与“只读取数字并绘制它们”的蛮力方法相比，它简化了代码。我们使用Distribution将代码分割成逻辑部分，以帮助理解和调试。不要害怕引入类型“只是为了让代码更清晰”。我们定义类，使代码更直接地对应我们对代码中概念的思考方式。即使对于代码中仅非常局部使用的“小”概念，例如表示某一年龄分布的一行数据，这样做也非常有帮助。

string file_name = "japanese-age-data.txt";
ifstream ifs (file_name);
if (!ifs) {
    Text err_label(Point(20,20),"Can't open file");
    win.attach(err_label);
    win.wait_for_button();
    error("can't open ", file_name);
}

也就是说，我们尝试打开文件japanese-age-data.txt，如果找不到该文件则退出程序。通常不将文件名“硬编码”到源代码中（如我们在此所做）是个好主意，但我们将此程序视为一个小型“一次性”工作示例，因此不想用更适合长寿命应用程序的设施来增加代码负担。另一方面，我们确实将japanese-age-data.txt放入了一个命名的字符串变量中，因此如果我们想使用它——或其部分代码——来做其他事情，程序很容易修改。

错误消息结果不太有帮助，因为窗口消失了，因此我们在退出前添加了一段有用的文本。事实上，我们需要一个更好的图形程序错误函数；另见§11.10。

Given Distribution, the read loop becomes

for (Distribution d; ifs >> d;) {
    if (d.year < base_year || end_year < d.year)
        error("year out of range");

    double all = d.young + d.middle + d.old;
    if (all-100 > 1.5 || all-100 < -1.5) // !take rounding errors into account
        error("percentages don't add up");

    // ... use the data ...
}

读取循环检查读取的年份是否在预期范围内，以及百分比是否加起来约为100。这是对数据的基本合理性检查。数据通常是“脏”的，因此我们总是需要检查。由于>>检查每个单独数据项的格式，我们没有在主循环中费心进行进一步检查。

#### 13.6.2 布局

那么，我们希望屏幕上显示什么？你可以在§13.6开头看到我们的答案。数据似乎要求三个Open_polylines——每个年龄组一个。这些图表需要标签，我们决定在窗口左侧为每条线写一个“标题”。在这种情况下，这似乎比常见的替代方案（将标签放在线本身的某个位置）更清晰。此外，我们使用颜色来区分图表并关联其标签。

我们希望用年份标记x轴。穿过2023年的垂直线指示图表从硬数据过渡到预测数据的位置。我们决定直接使用窗口的标签作为图表的标题。

使绘图代码既正确又美观可能出人意料地棘手。主要原因是我们需要进行大量关于大小和偏移量的琐碎计算。为了简化这一点，我们首先定义一组符号常量，定义我们如何使用屏幕空间：

constexpr int xmax = 600;    // window size
constexpr int ymax = 400;

constexpr int xoffset = 100; // distance from left-hand side of window to y axis
constexpr int yoffset = 60;  // distance from bottom of window to x axis

constexpr int xspace = 40;   // space beyond axis
constexpr int yspace = 40;

constexpr int xlength = xmax - xoffset - xspace;   // length of axes
constexpr int ylength = ymax - yoffset - yspace;

基本上，这定义了一个矩形空间（窗口），其中包含另一个矩形（由轴定义）：

![](img/6af7720f6819df1efc73b9c641320024_413_0.png)

如果没有这样的“示意图”来显示窗口中事物的位置以及定义它们的符号常量，当我们的输出不符合我们的意愿时，我们往往会迷失并感到沮丧。

#### 13.6.3 缩放数据

接下来，我们需要定义如何将数据放入该空间。我们通过缩放数据使其适应轴定义的空间来实现这一点。为此，我们需要缩放因子，即数据范围与轴范围之间的比率：

constexpr int base_year = 2010;
constexpr int end_year = 2040;

constexpr double xscale = double(xlength)/(end_year-base_year);
constexpr double yscale = double(ylength)/100;

我们希望缩放因子（xscale和yscale）是浮点数——否则我们的计算可能会受到严重的舍入错误的影响。为了避免整数除法，我们在除法前将长度转换为double（§7.4.7）。

现在，我们可以通过减去其基值（1960）、用xscale缩放并添加xoffset，将数据点放在x轴上。y值的处理方式类似。我们发现，当我们尝试反复这样做时，永远无法记得完全正确。这可能是一个平凡的计算，但它既琐碎又冗长。为了简化代码并尽量减少出错的机会（并尽量减少令人沮丧的调试），我们定义了一个小类来为我们执行计算：

class Scale { // data value to coordinate conversion
    int cbase; // coordinate base
    int vbbase; // base of values
    double scale;
public:
    Scale(int b, int vb, double s) :cbase{ b }, vbbase{ vb }, scale{ s } { }
    int operator()(double v) const { return cbase+(v-vbbase)*scale; } // see §21.2
};

我们想要一个类，因为计算依赖于三个我们不想不必要地重复的常量值。鉴于此，我们可以定义

Scale xs(xoffset, base_year, xscale);
Scale ys(ymax - yoffset, 0, -yscale);

请注意，我们如何将ys的缩放因子设为负数，以反映y坐标向下增长，而我们通常更喜欢较高的值由图表上较高的点表示。现在，我们可以使用xs将年份转换为x坐标。同样，我们可以使用ys将百分比转换为y坐标。

#### 13.6.4 构建图表

最后，我们拥有了以相当优雅的方式编写绘图代码的所有先决条件。我们首先创建窗口并放置轴：

Simple_window win (Point{100,100},xmax,ymax,"Aging Japan");
Axis x (Axis::x, Point(xoffset,ymax - yoffset), xlength, (end_year-base_year)/5, // one notch per 5 years
"year"
"2010 2015 2020 2025 "
"2030 2035 2040"
);
x.move(-100,0);
x.set_font_size(10);
Axis y (Axis::y, Point(xoffset,ymax-yoffset), ylength, 10,"% of population");

int now = 2023;
Line current_year (Point{xs(now),ys(0)},Point{xs(now),ys(100)});
current_year.set_style(Line_style::dash);

轴在Point{xoffset,ymax - yoffset}处交叉，表示(1960,0)。请注意刻度的放置方式以反映数据。在y轴上，我们有十个刻度，每个代表10%的人口。在x轴上，每个刻度代表五年，刻度的精确数量是从base_year和end_year计算得出的，因此如果我们更改该范围，轴将自动重新计算。这是在代码中避免“魔法常量”的一个好处。x轴上的标签违反了该规则：它只是调整标签字符串直到数字位于刻度下方正确位置的结果。要做得更好，我们将不得不为各个“刻度”寻找一组单独的标签。

请注意标签字符串的奇特格式。我们使用了两个相邻的字符串字面量：

"year"
"2010 2015 2020 2025 "
"2030 2035 2040"

相邻的字符串字面量由编译器连接，因此这等同于

"year 2010 2015 2020 2025 2030 2035 2040"

这可以是一个有用的“技巧”，用于排列长字符串字面量，使我们的代码更易读。

current_year是一条垂直线，将硬数据与预测数据分开。请注意xs和 ys是如何用来正确放置和缩放该线的。





有了坐标轴，我们可以继续处理数据。我们定义三个 Open_polylines 并在读取循环中填充它们：

```cpp
Open_polyline children;
Open_polyline adults;
Open_polyline aged;

for (Distribution d: fs->ds) {    // ... data validation ...
    const int x = xd(year);
    children.add(Point(x,ys(d.young)));
    adults.add(Point(x,ys(d.middle)));
    aged.add(Point(x,ys(d.old)));
}
```

使用 xs 和 ys 使得数据的缩放和放置变得简单。“小类”，例如 Scale，对于简化记法和避免不必要的重复至关重要——从而提高可读性并增加正确性的可能性。

为了使图表更易读，我们为每个图表添加标签并应用颜色：

```cpp
Text children_label (Point(20,children.point(0).y),"age 0-14");
children.set_color(Color::red);
children_label.set_color(Color::red);
children_label.set_font_size(10);
children_label.set_style(Line_style::dash);

Text adults_label (Point(20,adults.point(0).y),"age 15-64");
adults.set_color(Color::blue);
adults_label.set_color(Color::blue);
adults_label.set_font_size(10);
adults_label.set_style(Line_style::dash);

Text aged_label (Point(20,aged.point(0).y),"age 65+");
aged.set_color(Color::dark_green);
aged_label.set_color(Color::dark_green);
aged_label.set_font_size(10);
aged_label.set_style(Line_style::dashdotdot);
```

最后，我们需要将各种 Shapes 附加到 Window 并启动 GUI 系统（§12.2.3）：

```cpp
win.attach(children);
win.attach(adults);
win.attach(aged);

win.attach(children_label);
win.attach(adults_label);
win.attach(aged_label);

win.attach(x);
win.attach(y);
win.attach(current_year);

win.wait_for_button();
```

所有代码都可以放在 main() 内部，但我们更倾向于将辅助类 Scale 和 Distribution 以及 Distribution 的输入运算符保留在外部。

万一你忘记了我们正在制作什么，这里再次展示输出：

![](img/6af7720f6819df1efc73b9c641320024_416_0.png)

## 练习

### 图形绘制练习：

- [1] 创建一个标记为 "Function graphs" 的空 600x600 窗口。
- [2] 添加 x 轴和 y 轴，每个长度为 400，标记为 "1 == 20 pixels"，每 20 个像素有一个刻度。坐标轴应在 (300,300) 处交叉。
- [3] 将两个坐标轴设为红色。
- [4] 在范围 [-10,11] 中绘制函数 double one(double x) { return 1; }，将 (0,0) 放在 (300,300)，使用 400 个点且不进行缩放（在窗口中）。
- [5] 将其更改为使用 x_scale 20 和 y_scale 20。
- [6] 从现在起，对所有图表使用该范围、缩放等。
- [7] 将 double slope(double x) { return 0.5*x; } 添加到窗口。
- [8] 用 Text "0.5x" 标记斜率，位置在其左下端点上方一点。
- [9] 将 double square(double x) { return x*x; } 添加到窗口。
- [10] 将余弦添加到窗口（不要编写新函数）。
- [11] 将余弦设为蓝色。
- [12] 编写一个函数 sloping_cos()，将余弦添加到 slope()（如上定义）中，并将其添加到窗口。

### 类定义练习：

- [13] 定义一个包含 string name 和 int age 的 struct Person。
- [14] 定义一个 Person 类型的变量，用 "Goofy" 和 63 初始化它，并将其写入屏幕（cout）。
- [15] 为 Person 定义输入（>>）和输出（<<）运算符；从键盘（cin）读入一个 Person 并将其写出到屏幕（cout）。
- [16] 为 Person 提供一个初始化 name 和 age 的构造函数。
- [17] 将 Person 的表示设为私有，并提供 const 成员函数 name() 和 age() 以读取 name 和 age。
- [18] 修改 >> 和 << 以适用于重新定义的 Person。
- [19] 修改构造函数以检查 age 是否在 [0:150] 范围内，并且 name 不包含任何字符 ; . " [ ] ' & * % $ # @ !。出错时使用 error()。进行测试。
- [20] 从输入（cin）读取一系列 Person 到 vector<Person> 中；再将它们写出到屏幕（cout）。使用正确和错误的输入进行测试。
- [21] 将 Person 的表示更改为使用 first_name 和 second_name 而不是 name。未提供名和姓均应视为错误。务必同时修复 >> 和 <<。进行测试。

## 复习

- [1] 什么是单参数函数？
- [2] 什么时候会使用（连续）线来表示数据？什么时候使用（离散）点？
- [3] 哪个函数（数学公式）定义斜率？
- [4] 什么是抛物线？
- [5] 如何创建 x 轴？y 轴？
- [6] 什么是默认参数，什么时候会使用它？
- [7] 如何将函数相加？
- [8] 如何为绘制的函数着色和添加标签？
- [9] 当我们说一个级数近似一个函数时是什么意思？
- [10] 为什么在编写绘图代码之前要先勾勒图表的布局？
- [11] 你会如何缩放图表以使输入适应？
- [12] 你会如何在不通过试错的情况下缩放输入？
- [13] 为什么要格式化输入，而不是让文件仅包含“数字”？
- [14] 你如何规划图表的整体布局？如何在代码中体现该布局？

## 术语

| 近似 | Function | 缩放 | 默认参数 |
| lambda 表达式 | 屏幕布局 | Axis | 溢出 |

## 练习

- [1] 定义阶乘函数的另一种方法如下：

int fact(int n) { return n>1 ? n*fact(n-1) : 1; } // factorial n!

它将先判断由于 `4>1` 所以必须是 `4*fact(3)`，这显然是 `4*3*fact(2)`，进而又是 `4*3*2*fact(1)`，即 `4*3*2*1`。试着理解它是如何工作的。一个调用自身的函数被称为 **递归** 的。§13.5 中的替代实现被称为 **迭代**，因为它遍历这些值（使用 `while`）。通过计算 0、1、2、3、4 直到包括 20 的阶乘，验证递归 `fact()` 能否工作并与迭代 `fact()` 给出相同的结果。你更喜欢哪种 `fact()` 实现，为什么？

- [2] 定义一个类 `Fct`，它与 `Function` 类似，只是它存储其构造函数参数。为 `Fct` 提供“重置”操作，以便可以反复用于不同的范围、不同的函数等。

- [3] 修改上一个练习中的 `Fct`，使其接受一个额外参数来控制精度或其他内容。将该参数的类型设为模板参数以获得额外的灵活性。

- [4] 在单个图表上绘制正弦（`sin()`）、余弦（`cos()`）、它们的和（`sin(x)+cos(x)`）以及它们的平方和（`(sin(x)*sin(x)+cos(x)*cos(x))`）。务必提供坐标轴和标签。

- [5] “动画化”（如 §13.5 中所示）级数 `1–3+1/5–1/7+1/9–1/11+ ...`。它被称为莱布尼茨级数，收敛于 `pi/4`。

- [6] 设计并实现一个柱状图类。其基本数据是一个包含 `N` 个值的 `vector<double>`，每个值应由一个“柱”表示，该柱是一个矩形，其高度表示该值。

- [7] 扩展柱状图类，以允许对图表本身及其各个柱子进行标记。允许使用颜色。

- [8] 以下是一组以厘米为单位的身高，以及该身高人群中的人数（四舍五入到最近的 5 厘米）：(170,7), (175,9), (180,23), (185,17), (190,6), (195,1)。你会如何绘制这些数据？如果想不出更好的方法，就做一个柱状图。记住提供坐标轴和标签。将数据放入文件并从该文件读取。

- [9] 找到另一组身高数据（1 英寸为 2.54 厘米），并使用上一个练习中的程序对其进行绘图。例如，在网上搜索“身高分布”或“美国人的身高”，忽略大量垃圾信息，或者向朋友询问他们的身高。理想情况下，对于新数据集你不需要更改任何内容。从数据计算缩放是一个关键思想。从输入读取标签也有助于在重用代码时尽量减少更改。

- [10] 哪种数据不适合用折线图或柱状图表示？找到一个例子并找到一种显示它的方法（例如，作为一组带标签的点）。

- [11] 找出两个或多个地点一年中每个月的平均最高气温（例如，英格兰剑桥和马萨诸塞州剑桥；有很多名为“剑桥”的城镇），并将它们一起绘图。一如既往，要注意坐标轴、标签、颜色使用等。





## 后记

数据的图形表示很重要。我们对精心制作的图表的理解，往往优于用来制作它的那组数字。大多数人在需要绘制图表时，都会使用别人的代码——即一个库。这类库是如何构建的？如果你手头没有现成的库，该怎么办？什么是“普通绘图工具”背后的基本理念？现在你知道了：这既不是魔术，也不是脑外科手术。我们只讲解了二维图表；三维绘图在科学、工程、市场营销等领域也非常有用，而且可能更有趣。总有一天，去探索它吧！

本页故意留空

## 图形用户界面

> 计算已不再是关于
> 计算机的事。
> 它是关于生活的。
> – Nicholas Negroponte

图形用户界面（GUI）允许用户通过按按钮、从菜单中选择、以各种方式输入数据，并在屏幕上显示文本和图形实体，从而与程序进行交互。当我们与计算机和网站交互时，这就是我们习惯的方式。在本章中，我们展示了如何编写代码来定义和控制GUI应用程序的基础知识。特别是，我们展示了如何编写使用回调与屏幕上的实体进行交互的代码。我们的GUI设施是构建在“系统设施之上”的。低级特性和接口在网上可用的代码中有所介绍，这些代码使用了第15章和第16章中介绍的特性和技术。这里我们专注于用法。

- §14.1 用户界面替代方案
- §14.2 “下一步”按钮
- §14.3 一个简单的窗口
  - 等待循环
- §14.4 按钮和其他小部件
  - 小部件：按钮、In_box 和 Out_box；菜单
- §14.5 示例：绘制线条
  - 控制反转；添加菜单
- §14.6 简单动画
- §14.7 调试GUI代码

### 14.1 用户界面替代方案

每个程序都有用户界面。运行在小型设备上的程序可能仅限于从几个推按钮获取输入，并以闪烁的灯光作为输出。其他计算机仅通过一根电线与外部世界连接。在这里，我们将考虑常见情况：我们的程序与一个正在观看屏幕并使用键盘和指针设备（例如鼠标）的用户进行通信。在这种情况下，作为程序员，我们有三种主要选择：

- 使用控制台输入和输出：对于输入简单且为文本的技术/专业工作，这是一个强有力的竞争者，输入由命令和简短的数据项（例如文件名和简单的数据值）组成。如果输出是文本，我们可以将其显示在屏幕上或存储在文件中。C++标准库iostreams（第9章）为此提供了合适且方便的机制。如果需要图形输出，我们可以使用图形显示库（如第10章至第14章所示），而无需对编程风格进行重大更改。

- 使用图形用户界面（GUI）库：当我们希望用户交互基于在屏幕上操作对象的隐喻（指向、单击、拖放、悬停等）时，我们就会这样做。通常（但不总是），这种风格伴随着高度的图形化信息显示。任何使用过现代计算机或手机的人都知道哪些地方这样做很方便。任何希望匹配Windows/Mac应用程序“感觉”的人都必须使用GUI交互风格。

- 使用Web浏览器界面：为此，我们需要使用标记（布局）语言，例如HTML，并且通常需要使用脚本语言，例如JavaScript、Python和PHP。展示如何做到这一点超出了本书的范围，但对于需要远程访问的应用程序来说，这通常是理想的。在这种情况下，程序与屏幕之间的通信再次是文本的（使用字符流）。浏览器是一种GUI应用程序，它将其中一些文本翻译成图形元素，并将鼠标单击等翻译成可以发送回程序的文本数据。

对许多人来说，使用GUI是现代编程的精髓，有时与屏幕上的对象交互被视为编程的核心关注点。我们不同意：GUI是一种I/O形式，将应用程序的主要逻辑与I/O分离是我们软件的主要理想之一。只要有可能，我们更希望在主要程序逻辑与用于获取输入和生成输出的程序部分之间保持清晰的接口。这种分离使我们能够改变程序向用户展示的方式，将我们的程序移植到不同的I/O系统上，并且——最重要的是——分别思考程序的逻辑及其与用户的交互。

话虽如此，GUI从多个角度来看都很重要且有趣。本章既探讨了我们可以将图形元素集成到应用程序中的方式，也探讨了如何防止界面问题主导我们的思维。我们的Graphics/GUI库可以直接在手机或计算机上运行，也可以在浏览器中运行。

### 14.2 “下一步”按钮

我们是如何提供那个用于驱动第10章图形示例的“下一步”按钮的？在那里，我们在窗口中使用按钮进行图形处理。显然，这是一种简单的GUI编程形式。事实上，它简单到我们可以争辩说这不算“真正的GUI”。然而，让我们看看它是如何完成的，因为这将直接导向每个人都认可为GUI编程的那种编程方式。

第10章至第13章中的代码通常按如下结构组织：

```
// ... create objects and/or manipulate objects, display them in Window win ...
win.wait_for_button();
```

```
// ... create objects and/or manipulate objects, display them in Window win ...
win.wait_for_button();
```

```
// ... create objects and/or manipulate objects, display them in Window win ...
win.wait_for_button();
```

每次我们到达wait_for_button()时，都可以查看屏幕上的对象，直到点击按钮以获取程序下一部分的输出。从程序逻辑的角度来看，这与向屏幕（控制台窗口）写入输出行的程序无不同，该程序会不时停止以接收来自键盘的输入。例如：

```
// ... define variables and/or compute values, produce output ...
cin >> var; // wait for input
```

```
// ... define variables and/or compute values, produce output ...
cin >> var; // wait for input
```

```
// ... define variables and/or compute values, produce output ...
cin >> var; // wait for input
```

这两种程序的实现方式截然不同。当你的程序执行cin >> var时，它会停止并等待“系统”将你输入的字符传回来。然而，负责照顾你的屏幕并在你使用时跟踪鼠标的系统（图形用户界面系统）基于相当不同的模型工作：GUI会跟踪鼠标的位置以及用户正在用鼠标做什么（单击等）。当你的程序需要一个操作时，它必须

- • 告诉GUI要查找什么（例如，“有人单击了‘下一步’按钮”）
- • 告诉当有人这样做时要执行什么操作
- • 等待直到GUI检测到程序感兴趣的操作

这里新颖且不同之处在于，GUI不会停止并等待用户响应；它被设计为对不同的用户操作以不同的方式做出响应，例如单击众多按钮中的一个、调整窗口大小、在窗口被另一个窗口遮挡后重新绘制窗口，以及弹出弹出式菜单。这称为控制反转（参见§14.5.1）。

首先，我们只想说：“当有人单击我的按钮时，请叫醒我”；也就是说，“请停止执行我的程序，直到有人单击鼠标按钮且光标位于显示我按钮图像的矩形区域内。然后叫醒我。”这几乎是我们所能想象的最简单的操作。然而，这样的操作并未由“the


system" 所以我们自己写了一个。了解 GUI 编程的第一步就是看看这是如何完成的。

### 14.3 一个简单的窗口

基本上，“系统”（GUI 库与操作系统的组合）会持续跟踪鼠标的位置以及其按钮是否被按下。程序可以表达对屏幕某个区域的兴趣，并请求“系统”在发生“某些有趣的事情”时调用一个函数。在此特定情况下，当鼠标按钮在“我们的按钮”上被点击时，我们请求系统调用我们的一个函数（一个“回调函数”）。为此，我们必须

- 定义一个按钮
- 将其显示出来
- 定义一个供 GUI 调用的函数
- 告知 GUI 该按钮和该函数
- 等待 GUI 调用我们的函数

让我们来做。按钮是 Window 的一部分，因此（在 Simple_window.h 中）我们定义类 Simple_window 以包含成员 next_button：

```
struct Simple_window : Window {
    Simple_window(Point xy, int w, int h, const string& title);
    Simple_window() {}
    void wait_for_button();
private:
    Button next_button;
};
```

显然，Simple_window 派生自 Graph_lib 的 Window。我们所有的窗口都必须直接或间接派生自 Graph_lib::Window，因为它是（通过 Qt）将我们对窗口的概念与系统的窗口实现连接起来的类。有关 Window 实现的详细信息，请参阅 www.stroustrup.com/programming.html 上的 Window.h。

我们的按钮在 Simple_window 的构造函数中初始化：

```
Simple_window::Simple_window(Point xy, int w, int h, const string& title)
    : Window(xy,w,h,title),
      next_button(Point(x_max()-70,0), 70, 20, "Next", []{})
{
    attach(next_button);
}
```

不出所料，Simple_window 将其位置 (xy)、大小 (w,h) 和标题 (title) 传递给 Graph_lib 的 Window 来处理。接下来，构造函数用位置 (Point(x_max()-70,0))（大约是右上角）、大小 (70,20)、标签 ("Next") 和动作 [](i) 初始化 next_button。前四个参数与我们对 Window 做的完全平行：我们在屏幕上放置一个矩形形状并为其贴上标签。

{} 是最小的动作。它是一个 lambda（§13.3.3, §21.2.3），表示不执行任何操作。这意味着按钮被按下（“点击”）后，处理过程会简单地继续。在我们的程序中定义的、由系统响应某些用户操作（例如，“点击”按钮）而调用的动作称为 _回调_。也就是说，系统会回调到我们的程序中。这里，`[]` 表示“什么都不做并继续。”大多数回调会做更多事情。在展示那段代码之前，让我们先考虑一下这里发生了什么：

![](img/6af7720f6819df1efc73b9c641320024_425_0.png)

我们的程序运行在多层软件之上。它直接使用我们用 Qt 实现的图形/GUI 库。Qt 反过来是使用操作系统接口实现的。在操作系统中还有更多层，直到我们到达将像素放置在屏幕上并跟踪鼠标操作的设备驱动程序。这种分层有助于我们管理复杂的系统，让我们一次专注于一层或仅几层。

#### 14.3.1 等待循环

因此，在此——我们最简单的——情况下，每次按钮被“按下”时，我们希望 `Simple_window` 做什么？我们希望停止程序的执行，以便我们有机会看看到目前为止做了什么。然后，程序应该等待我们按下按钮以继续：

```
// ... create some objects and/or manipulate some objects, display them in a window ...
win.wait_for_button(); // next() causes the program to proceed from here
// ... create some objects and/or manipulate some objects ...
```

实际上，这很容易做到，因为我们依赖于 Qt 设施，而不是原始系统：

```
void Simple_window::wait_for_button() // wait for button to be pushed
{
    get_impl().wait_for_button(&next_button); // pass &next_button to the Window’s implementation
}
```

这看起来很简单，但这里隐藏着显著的复杂性。例如，该代码可在不同操作系统之间移植，包括 MacOS、iOS、Linux、Android 和 Windows。在我们的接口库中，Qt 特定代码“隐藏”在一个名为 WidgetPrivate 的类中，该类是我们 Window 类实现的一部分。

与大多数 GUI 系统一样，Qt 提供一个函数，用于挂起（停止）程序直到发生某事。Qt 版本称为 exec()，每当我们的程序表达过兴趣的任何事情发生时，它都会唤醒我们的程序。在此情况下，通过将 next_button 附加到窗口，我们表达了对按钮“点击”的兴趣。因此，当有人单击我们的“Next”按钮时，exec() 会调用我们的 [] 动作并返回（以等待更多事件）。

### 14.4 按钮和其他小部件

我们这样定义 Button：

```
using Callback = std::function<void()>; // a callback takes no argument and returning nothing

struct Button : Widget {
    Button(Point xy, int w, int h, const string& label, Callback cb);
    void attach(Window&);
};
```

因此，Button 是一个带有位置 (xy)、大小 (w,h)、文本标签 (label) 和回调 (cb) 的 Widget。基本上，屏幕上出现的任何带有关联动作（例如回调）的东西都是 Widget。

#### 14.4.1 Widget

是的，widget 确实是一个技术术语。对 widget 更具描述性但不那么生动的名称是 control。我们使用 widget 来定义通过 GUI（图形用户界面）与程序交互的形式。我们的 Widget 接口类如下所示：

```
class Widget {
    // Widget is a handle to a QWidget - it is 'not' a QWidget
    // We keep our interface classes at arm's length from Qt

public:
    Widget(Point xy, int w, int h, const string& s, Callback cb);

    Widget& operator=(const Widget&) = delete; // don't copy Widgets
    Widget(const Widget&) = delete;

    virtual void move(int dx, int dy);
    virtual void hide();
    virtual void show();
    virtual void attach(Window&) = 0;

    Point loc;
    int width;
    int height;
    string label;
    Callback do_it; // the action

    virtual ~Widget();

    WidgetPrivate& get_impl() const { return *impl; }

private:
    std::unique_ptr<WidgetPrivate> impl;
};
```

Widget 与 Shape 相似，但不同之处在于它能够执行涉及用户的操作。因此，它是一种稍微复杂一些的机制，与 GUI 引擎有更深层的集成。因此，尽管在界面和用途上有相似之处，Widget 并不是 Shape，反之亦然。

Widget 有两个有趣的函数，我们可以用于 Button（以及任何其他从 Widget 派生的类，例如 Menu：参见 §14.5.2）：

- hide() 使 Widget 不可见。
- show() 使 Widget 可见。

Widget 初始状态为可见。与 Shape 一样，我们可以在其 Window 中移动 Widget，并且在使用前必须将其 attach() 到 Window。请注意，我们将 attach() 声明为纯虚函数（§12.3.5）；每个从 Widget 派生的类都必须定义附加到 Window 的含义。事实上，系统级小部件是在 Window::attach() 中创建的。Widget::attach() 和 Shape::attach() 函数由 Window 作为其自身 attach() 实现的一部分调用。基本上，连接窗口和小部件是一场微妙的小舞蹈，各方都必须完成自己的部分。结果是窗口了解其小部件，而每个小部件都了解其窗口：

![](img/6af7720f6819df1efc73b9c641320024_427_0.png)

请注意，Window 不知道它处理的是什么类型的 Widget。如 §12.5 所述，我们使用基本面向对象编程来确保 Window 可以处理每种类型的 Widget。同样，Window 不知道它处理的是什么类型的 Window。

我们有点马虎，让数据成员可访问。然而，替代方案将是添加 10 个访问函数，但基本没有语义上的好处。impl 成员是 Widget 与其 Qt 实现的链接。用户界面类 Widget 的用户不应该干预其实现，因此我们将其保持为私有。Widget 是一个唯一对象的接口，该对象不能被复制——它代表屏幕上的一个区域及其关联的动作——因此我们删除其复制操作（§12.4.1）。

#### 14.4.2 Button

Button 是我们处理的最简单的 Widget。它所做的就是在我们单击它时调用一个回调：

```
class Button : public Widget {
public:
    Button(Point xy, int ww, int hh, const string& s, Callback cb);
    void attach(Window&) {}
};
```



```cpp
Button::Button(Point xy, int w, int h, const string& label, Callback cb)
    :Widget(xy,w,h,label,cb)
{
    WidgetPrivate& w_impl = get_impl();
    QPushButton* button = new QPushButton();
    w_impl.widget = button;
    button->setText(fromStdString(label));
    QObject::connect(button, SIGNAL(PushButton::clicked, [this]{ do_it(); }));
}
```

就这些。构造函数包含所有（相对）混乱的连接到 Qt 的代码。目前，请只需注意定义一个简单的 Widget 并不特别困难。connect() 的调用最有趣：它表示当有人单击按钮时，将调用回调 do_it()。

我们不处理按钮（和其他 Widget）在屏幕上外观的有些复杂且混乱的问题。问题在于选择几乎是无限的，而且某些系统规定了某些样式。另外，从编程技术角度来看，表达按钮外观并不需要真正新的东西。如果你感到绝望，我们指出在按钮上放置一个 Shape 不会影响按钮的功能——而且你知道如何让一个 Shape 看起来像任何东西。

#### 14.4.3 In_box 和 Out_box

我们提供一个 Widget 用于将文本输入到我们的程序中：

```cpp
struct In_box : Widget {
    In_box(Point xy, int w, int h, const string& s, Callback cb);
    int get_int();
    string get_string();
    int get_int_keep_open();
    string get_string_keep_open();
    void attach(Window& win) override;
    void dismiss();
    void hide() override;
    void show() override;
    void hide_buttons();
    void show_buttons();
    enum State {idle, accepted, rejected};
    State last_result();
    void clear_last_result();
    string last_string_value();
    int last_int_value();

    struct ResultData {
        State state = idle;
        string last_string;
        int last_int = 0;
    };
  private:
    ResultData result;
    bool waiting = false;
};
```

一个 `In_box` 可以接受键入其中的文本，我们可以使用 `get_string()` 将该文本读取为字符串，或使用 `get_int()` 将其读取为整数。我们可以通过按键盘的回车/Enter 键来表示已在 `In_box` 中输入完毕。或者，我们可以弹出一个按钮供用户在完成时单击（使用 `show_buttons()`）。一个接受输入并生成输出的框通常称为 `dialog box`。

我们的 `In_box` 有点复杂——显然是不必要的复杂——因为它是为支持超出本书范围的对话框变体而编写的，例如弹出式对话框。这是广泛使用的库中的常见现象：它们是为服务许多用户而编写的，而其中许多用户的需求与我们当前的需求不同。我们应该对这种复杂性保持宽容，因为明年或以后我们可能就是那些“其他用户”之一。

`Out_box` 用于向用户显示某些消息。类比于 `In_box` 的 `get` 函数，我们可以将整数或字符串放入 `Out_box` 中：

```cpp
struct Out_box : Shape {
 enum Kind { horizontal, vertical };
 Out_box(Point p, const string& s, Kind k = horizontal);
 void set_parent_window(Window* win) override;
 void put(int);
 void put(const string&);
 void draw_specific(Painter& painter) const override;
 Text label;
 Text data;
 Kind orientation; // does the Label come before or above the data?
};
```

`Out_box` 比 `In_box` 简单得多，因为它不需要与用户交互，它只是显示一个值。因此，`Out_box` 只是一个 Shape，而 `In_box` 是一个 Widget。我们本可以提供 `get_point()`、`get_complex()` 等，但我们没有费心，因为你可以获取字符串，将其插入 `stringstream`，并以这种方式进行任何你喜欢的输入格式化（§9.11）。

§14.5 给出了 `In_box` 和 `Out_box` 的使用示例。

#### 14.4.4 Menu

我们提供一个非常简单的菜单概念：

```cpp
struct Menu : Widget {
    enum Kind { horizontal, vertical };
    Menu(Point xy, int w, int h, Kind kk, const string& label);

    using Window::attach;     // attach the menu to the window

    int attach(Button& b);    // attach a named button to the menu
    int attach(unique_ptr<Button> p); // attach an unnamed button to the menu

    void show()       // show all buttons
    {
        for (auto&& x : selection)
            x->show();
    }

    void hide()       // hide all buttons
    {
        for (auto&& x : selection)
            x->hide();
    }

    void move(int dx, int dy)   // move all buttons
    {
        for (auto&& x : selection)
            x->move(dx,dy);
    }

private:
    Vector_ref<Button> selection;
    Kind k;
    int offset;

    void layoutButtons(Button& b);   // horizontal or vertical
    void layoutMenu();   // tells the Widget where the Menu is in the Window
};
```

Menu 基本上是一个按钮向量。和往常一样，Point xy 是左上角。宽度和高度用于在将按钮添加到菜单时调整其大小。有关示例，请参见 §14.5 和 §14.5.2。每个菜单按钮（“菜单项”）都是一个独立的 Widget，作为参数传递给 attach() 提供给 Menu。同样，Menu 提供一个 attach() 操作以将其所有按钮附加到 Window。Menu 使用 Vector_ref (§17.7.3) 来跟踪其按钮。如果你想要一个“弹出式”菜单，你必须自己制作；请参见 §14.5.2。

### 14.5 示例：绘制线条

![](img/6af7720f6819df1efc73b9c641320024_431_0.png)

该程序允许用户显示一系列线条（一个开放折线；§11.6.1），指定为一系列坐标对。其思想是用户反复在“next_xy”框中输入 (x, y) 坐标。示例：100,200。请注意，需要逗号且不接受括号。在每个坐标对之后，用户按回车/Enter 键。上面的窗口显示了输入四个坐标对后的结果：(50,50)、(100,100)、(100,200)、(200,100)。

最初，“current (x,y)”框为空，程序等待用户输入第一个坐标对。完成后，起点出现在“current (x,y)”框中，每输入一个新的坐标对就会绘制一条线：从当前点（其坐标在“current (x,y)”框中显示）到新输入的 (x, y) 绘制一条线，该 (x, y) 成为新的当前点。

这将绘制一个开放折线。当用户对这项活动感到厌倦时，有“Quit”按钮用于退出。这非常简单直接，该程序练习了几个有用的 GUI 功能：文本输入和输出、线条绘制以及多个按钮。

让我们定义一个类来表示这样的窗口。这非常简单直接：

```cpp
struct Lines_window : Window {
    Lines_window(Application& application, Point xy, int w, int h, const string& title);
    Open_polyline lines;
    void wait_for_button();

private:
    Application* app = nullptr;
    Button quit_button; // a Widget
    In_box next_xy; // a Widget
    Out_box xy_out; // a Shape
    void next();
    void quit();
};
```

线条表示为 Open_polyline。按钮和框被声明（作为 Buttons、In_boxes 和 Out_boxes），并且为每个按钮定义了一个实现所需操作的成员函数。我们决定消除“样板”回调函数，改用 lambda 表达式。

```cpp
Lines_window::Lines_window(Application& application, Point xy, int w, int h, const string& title)
: Window(xy,w,h,title),
application(application),
quit_button(Point(x_max()-70,0), 70, 20, "Quit", [this]{ (this)->quit(); }),
next_xy(Point(250,0), 50, 20, "next xy:", [this]{ (this)->next(); }),
xy_out(Point(10,10), "current (x,y): ")
{
attach(lines);
attach(quit_button);

next_xy.hide_buttons(); // a Qt input box comes with buttons; we decided to hide them
attach(next_xy);
next_xy.show(); // but we do want the box itself to show

xy_out.label.set_font_size(8); // use a smaller than default font
xy_out.data.set_font_size(8);
attach(xy_out);
}
```

也就是说，每个 Widget 和 Shape 都被构造，然后附加到窗口。请注意，初始化器的顺序与数据成员定义的顺序相同。这是编写初始化器的正确顺序。事实上，成员初始化器始终按照其数据成员声明的顺序执行。一些编译器（有帮助地）会在基类或成员构造函数顺序不当时给出警告。

```cpp
void Lines_window::quit()
{
quit_button.wait(); // don’t wait anymore
next_xy.dismiss(); // clean up
app->quit();
}
```

所有实际工作都在 next_xy 按钮的 next() 中完成：它读取一对坐标，更新 Open_polyline，并更新位置读数：



```cpp
void Lines_window::next()    // The action performed by next_xy when woken up
{
    int x = 0;
    char ch = 0;
    int y = 0;
    if (next_xy_last_result()== In_box::accepted) {    // check if the value has changed
        string s = next_xy_last_string_value();    // read coordinate pair
        istringstream iss { s };
        iss >> x >> ch >> y;
        Lines.add(Point{x, y});
    }
    ostringstream oss;    // update current position readout
    oss << "(" << x << ", " << y << ">";
    xy_out.put(oss.str());
    next_xy.clear_last_result();    // clear the box
}
```

我们使用 istringstream（§9.11）从输入中读取整数坐标，并使用 ostringstream（§9.11）格式化要放入 Out_box 的字符串。如果用户输入的不是整数坐标值，我们就将其默认设为零。这个测试是为了处理用户按下 ESC 而不是按下 enter/return 的情况。

那么这个程序有什么奇特和不同之处呢？让我们来看看它的 main()：

```cpp
#include "GUI.h"

int main()
try {
    Application app;    // create a GUI application
    Lines_window win(app.Point(100,100), 600, 400, "lines");    // our window
    return app.gui_main();    // start the GUI application
}
catch(exception& e) {
    cerr << "exception: " << e.what() << '\n';
}
catch (...) {
    cerr << "Some exception\n";
    return 2;
}
```

这里基本什么都没有！main() 的主体只是我们窗口 win 的定义，前面是创建 Qt GUI 应用程序的请求，后面是将控制权交给 GUI 系统的调用。这里没有其他函数、if、switch 或循环——没有第 5 章和第 6 章中看到的那种代码——只是一个变量定义和对 GUI 系统主循环 gui_main() 的调用，它只是一个无限循环。

除了少数实现细节外，我们已经看过了使我们的“lines”程序运行的所有代码。我们已经看过了所有基本逻辑。那么会发生什么呢？

#### 14.5.1 控制反转

发生的情况是，我们将执行顺序的控制权从程序转移到了小部件上：用户激活哪个小部件，哪个小部件就会运行。例如，单击按钮，其回调就会运行。当该回调返回时，程序会重新安顿下来，等待用户做其他事情。基本上，调用 app.exec() 告诉“系统”去监视小部件并调用相应的回调。从理论上讲，app.exec() 可以告诉你，程序员，哪个小部件请求了关注，并留给你去调用相应的函数。然而，在 Qt 和大多数其他 GUI 系统中，app.exec() 只是调用相应的回调，省去了你编写代码来选择它的麻烦。

一个“常规程序”的组织方式如下：

![](img/6af7720f6819df1efc73b9c641320024_434_0.png)

一个“GUI 程序”的组织方式如下：

![](img/6af7720f6819df1efc73b9c641320024_434_1.png)

这种“控制反转”的一个含义是，执行顺序完全由用户的操作决定。这既使程序组织复杂化，也使调试复杂化。很难想象用户会做什么，也很难想象随机回调序列的每一种可能影响。这使得系统测试变成了一场噩梦。处理 GUI 测试的技术超出了本书的范围，但我们鼓励你在通过回调处理用户驱动的代码时格外小心。除了明显的控制流问题外，还有可见性问题，以及难以跟踪哪个小部件连接到什么数据的困难。为了尽量减少麻烦，保持程序的 GUI 部分简单并以增量方式构建 GUI 程序（在每个阶段进行测试）是至关重要的。在处理 GUI 程序时，绘制对象及其交互的小图几乎是必不可少的。

由各种回调触发的代码如何通信？最简单的方法是让函数操作存储在窗口中的数据，就像在 §14.5 的示例中所做的那样。在那里，按下“Next point”按钮调用的 Lines_window 的 next() 函数，从 in_box（next_xy）读取数据并更新 lines 成员变量和 Out_box（xy_out）。显然，由回调调用的函数可以做任何事情：它可以打开文件、连接到 Web 等等。然而，目前，我们只考虑将数据保存在窗口中的简单情况。

#### 14.5.2 添加菜单

让我们通过为我们的“lines”程序提供一个菜单，来探讨“控制反转”引起的控制和通信问题。首先，我们将简单地提供一个菜单，允许用户更改 lines 成员变量中所有线条的颜色。我们添加菜单 color_menu 及其回调：

```cpp
struct Color_window : Lines_window {
    Color_window(Application& app, Point xy, int w, int h, const string& title);
    void change(Color c) { lines.set_color(c); }
private:
    Button menu_button;
};
```

定义了 color_menu 成员后，我们需要对其进行初始化：

```cpp
Color_window::Color_window(Application& app, Point xy, int w, int h, const string& title)
    : Lines_window(app, xy, w, h, title) ,
      color_menu(Point{x_max() - 70, 40}, 70, 20, Menu::vertical, "color")
{
    color_menu.attach(make_unique<Button>(Point(0,0), 0, 0, "red", [&]{ change(Color::red); }));
    color_menu.attach(make_unique<Button>(Point(0,0), 0, 0, "blue", [&]{ change(Color::blue); }));
    color_menu.attach(make_unique<Button>(Point(0,0), 0, 0, "black", [&]{ change(Color::black); }));
    attach(color_menu);
}
```

按钮被动态地附加到菜单上（使用 attach()），并可根据需要删除和/或替换。Menu::attach() 调整按钮的大小和位置，并将其附加到窗口。仅此而已。在输入几个坐标对并按下“red”后，我们得到：

![](img/6af7720f6819df1efc73b9c641320024_435_0.png)

玩了一会儿之后，我们决定我们真正想要的是一个“弹出菜单”；也就是说，除了在使用菜单时，我们不想在菜单上浪费宝贵的屏幕空间。因此，我们添加了一个“color menu”按钮；按下它，颜色菜单就会弹出。当我们做出选择后，菜单再次隐藏，按钮重新出现。

![](img/6af7720f6819df1efc73b9c641320024_436_0.png)

我们看到新的“color menu”按钮和一些线条。按下“color menu”，菜单出现：

![](img/6af7720f6819df1efc73b9c641320024_436_1.png)

请注意，“color menu”按钮现在已隐藏。在我们使用完菜单之前不需要它。按下“red”，我们得到

![](img/6af7720f6819df1efc73b9c641320024_437_0.png)

线条现在变成了红色，“color menu”按钮重新出现了。

为了实现这一点，我们添加了“color menu”按钮并修改了“pressed”函数以调整菜单和按钮的可见性。以下是我们所有修改后的完整 Color_window：

```cpp
struct Color_window : Lines_window {
    Color_window(Application& app, Point xy, int w, int h, const string& title);

private:
    void change(Color c) { lines.set_color(c); }
    void hide_menu() { color_menu.hide(); menu_button.show(); }

    Button menu_button;
    Menu color_menu;
};

Color_window::Color_window(Application& app, Point xy, int w, int h, const string& title)
    : Lines_window(app, xy, w, h, title),
      menu_button(Point{x_max()-80, 30}, 80, 20, "color menu",
          [&] { menu_button.hide(); color_menu.show(); }),
      color_menu(Point{x_max()-70, 40}, 70, 20, Menu::vertical, "color")
{
    attach(color_menu);
    color_menu.attach(make_unique<Button>(Point(0,0), 0, 0, "red",
        [&] { change(Color::red); hide_menu(); }));
    color_menu.attach(make_unique<Button>(Point(0,0), 0, 0, "blue",
        [&] { change(Color::blue); hide_menu(); }));
    color_menu.attach(make_unique<Button>(Point(0,0), 0, 0, "black",
        [&] { change(Color::black); hide_menu(); }));
    attach(menu_button);
    hide_menu();
}
```

请注意，除了构造函数外，其他都是私有的。基本上，这个 Window 类就是程序。所有发生的事情都通过其回调发生，因此不需要窗口外部的代码。

### 14.6 简单动画

按钮、文本和菜单都很好，但它们是静态的：什么都不动！好吧，我们可以加载带有一些动画的图像，但就目前所介绍的功能而言，最好的做法是每当单击按钮时让某物移动。然而，Window 提供了一种等待一段时间然后重绘的机制。如果我们在重绘之前抓住机会更改窗口上的内容，就可以实现移动。下面是一个每两秒变化一次的简单交通灯。首先

```cpp
Window w(140, 240, "Traffic light");
Rectangle r({10, 10}, 120, 220);
r.set_fill_color(Color::black);
Circle red({70, 50}, 30);
Circle amber({70, 120}, 30);
Circle green({70, 190}, 30);
```

附加这四个 Shape，我们就有了一个静态 Window。但是，我们现在可以添加操作了：

```cpp
const int second = 1000; // 1000 milliseconds == 1 second; the timer counts milliseconds
const int yellow_delay = 10*second;
const int red_green_delay = 120*second;
while (true)
for (int i = 0; i < 3; ++i) {
    red.set_fill_color(Color::red);
    w.timer_wait(red_green_delay);
    amber.set_fill_color(Color::yellow);
    w.timer_wait(yellow_delay);
    red.set_fill_color(Color::black);
    amber.set_fill_color(Color::black);
    green.set_fill_color(Color::green);
    w.timer_wait(red_green_delay);
```





amber.set_fill_color(Color::yellow);
green.set_fill_color(Color::black);
w.timer_wait(yellow_delay);
amber.set_fill_color(Color::black);
}

现在，交通灯缓慢地从红色，到红黄灯，到绿色，再到黄色循环：

![](img/6af7720f6819df1efc73b9c641320024_439_0.png)

timer_wait(yellow_delay) 只是简单地等待 10,000 毫秒（十秒）：

```cpp
void Window::timer_wait(int milliseconds)
{
    impl->timer_wait(milliseconds);
}
```

你还可以将一个操作（“回调”）作为参数添加。该操作在延迟后被调用。

```cpp
void Window::timer_wait(int milliseconds, std::function<void()> cb)
{
    impl->timer_wait(milliseconds, cb);
}
```

回调模式的一个好处是，在动画运行时，“系统”仍然会关注其他用户操作。这样，按钮、菜单等仍然可以工作。

交通灯示例是我们能想到的最简单的例子，但我们相信你能想到更有趣的例子。请记住，一个应用程序可以有多个窗口，因此我们可以同时运行多个独立的动画。此外，在 timer_wait() 之间，我们可以更新多个不同的“动画对象”。

### 14.7 调试 GUI 代码

一旦 GUI 程序开始运行，调试通常相当容易：所见即所得。然而，在第一批图形和小部件开始在窗口中出现，甚至在窗口出现在屏幕上之前，往往有一段最令人沮丧的时期。尝试这个 main()：

```cpp
int main()
{
    Application app;
    Lines_window app(Point(100,100),600,400,"lines");
    app.gui_main();
}
```

- 你看到错误了吗？无论你看到与否，你都应该试一下：程序会编译并运行，但 Lines_window 不会给你机会绘制线条，你最多只会在屏幕上看到一闪而过的光。你如何在这样的程序中找到错误？
  - 通过仔细使用经过验证的程序部分（类、函数、库）
  - 通过简化所有新代码，从最简单的版本开始慢慢“增长”程序，并仔细逐行检查代码
  - 通过检查所有链接器设置
  - 通过将代码与已经可以工作的程序进行比较
  - 通过向朋友解释代码

你会发现难以做的一件事是跟踪代码的执行。如果你学过使用调试器，你会有机会，但在这种情况下，仅仅插入“输出语句”是行不通的——问题在于没有任何输出出现。即使是调试器也会遇到问题，因为同时有几件事在进行（“多线程”）——你的代码不是唯一试图与屏幕交互的代码。简化代码和系统地理解代码是关键。

那么问题出在哪里？以下是正确版本（来自 §14.5）：

```cpp
int main()
{
    Application app;
    Lines_window win(Point(100,100),600,400,"lines");
    app.gui_main();
}
```

我们“忘记”了 Lines_window 的名称 win。由于我们实际上不需要那个名称，这似乎很合理，但编译器随后决定，既然我们没有使用那个窗口，它可以立即销毁它。哎呀！那个窗口存在的时间大约只有毫秒级。难怪我们没注意到。

另一个常见问题是将一个窗口完全放在另一个窗口上方。这显然（或者更确切地说，一点也不明显）看起来好像只有一个窗口。另一个窗口去哪里了？我们可能会花大量时间在代码中寻找不存在的错误。如果我们将一个图形放在另一个图形上方，也会出现同样的问题。

最后——更糟糕的是——当我们使用 GUI 库时，异常并不总是像我们希望的那样工作。由于我们的代码由 GUI 库管理，我们抛出的异常可能永远无法到达我们的处理程序——库或操作系统可能会“吃掉”它。也就是说，它们可能依赖于与 C++ 异常不同的错误处理机制，并且可能确实完全不了解 C++。

调试过程中发现的常见问题包括 Shapes 和 Widgets 未显示，因为它们未被附加，以及对象行为异常，因为它们已超出作用域。考虑一下程序员如何将菜单中按钮的创建和附加提取出来：

```cpp
void load_disaster_menu(Menu& m)    // helper function for loading buttons into a menu
{
    Point orig{0,0};
    Button b1 {orig,0,0,"flood","cb_flood"};
    Button b2 {orig,0,0,"fire","cb_fire"};
    // ...
    m.attach(b1);
    m.attach(b2);
    // ...
}
```

```cpp
int main()
{
    // ...
    Menu disasters {Point{100,100},60,20,Menu::horizontal,"disasters"};
    load_disaster_menu(disasters);
    win.attach(disasters);
    // ...
}
```

这行不通。所有这些按钮都是 `load_disaster_menu` 函数的局部对象，将它们附加到菜单也不会改变这一点。故事的要点是，在 `load_disaster_menu()` 返回后，这些局部对象已被销毁，而 `disasters` 菜单引用的是不存在的（已销毁）对象。结果可能是令人惊讶且不美观的。编译器可以且应该捕获此类错误，但不幸的是并非所有编译器都能做到。解决方案是使用由 `make_unique` 创建的无名对象，而不是命名的局部对象：

```cpp
void load_disaster_menu(Menu& m)    // helper function for loading buttons into a menu
{
    Point orig{0,0};
    m.attach(make_unique<Button>(orig,0,0,"flood","cb_flood"));
    m.attach(make_unique<Button>(orig,0,0,"fire","cb_fire"));
    // ...
}
```

正确的解决方案甚至比（太过常见的）错误更简单。

## 练习

- [1] 使用 Qt 的链接器设置创建一个全新的项目（www.stroustrup.com/programming.html）。
- [2] 使用 Graph_lib 的功能，输入 §14.5 中的线条绘制程序并使其运行。
- [3] 修改程序以使用 §14.5.2 中描述的弹出菜单并使其运行。
- [4] 修改程序以添加第二个菜单用于选择线条样式并使其运行。

## 复习

- [1] 你为什么想要图形用户界面？
- [2] 你什么时候想要非图形用户界面？
- [3] 什么是软件层？
- [4] 你为什么想要对软件进行分层？
- [5] 什么是回调？
- [6] 什么是小部件？
- [7] Qt 是首字母缩写吗？
- [8] 你如何发音 Qt？
- [9] 你听说过哪些其他 GUI 工具包？
- [10] 哪些系统使用 widget 这个术语，哪些更倾向于使用 control？
- [11] widget 的示例有哪些？
- [12] 你什么时候会使用收件箱？
- [13] 存储在收件箱中的值的类型是什么？
- [14] 你什么时候会使用按钮？
- [15] 你什么时候会使用菜单？
- [16] 什么是控制反转？
- [17] 调试 GUI 程序的基本策略是什么？
- [18] 为什么调试 GUI 程序比调试“使用流进行 I/O 的普通程序”更难？
- [19] 你如何为小部件制作动画？

## 术语

| 按钮 | 对话框 | 可见/隐藏 | 回调 |
| GUI | 等待输入 | 控制台 I/O | GUI I/O |
| 菜单 | 等待循环 | 控件 | 软件 |
| 层 | 小部件 | 控制反转 | 用户界面 |
| 浏览器 I/O | Application | Qt | In_box |
| Out_box | 动画 | timer_wait() | |

## 练习

- [1] 创建一个 My_window，它有点像 Simple_window，但有两个按钮，next 和 quit。
- [2] 创建一个窗口（基于 My_window），包含 4x4 的方形按钮棋盘格。当按钮被按下时，它会执行一个简单的操作，例如在输出框中打印其坐标，或变成略有不同的颜色（直到按下另一个按钮）。
- [3] 将图像放在 Button 上方；当按钮被推动时，两者一起移动。使用来自 PPP__support 的这个随机数生成器为“图像按钮”选择新位置：

```cpp
inline int rand_int(int min, int max)
{
    static default_random_engine ran;
    return uniform_int_distribution<>(min,max)(ran);
}
```

它返回范围 [min,max) 中的随机 int。

- [4] 创建一个菜单，其中包含分别生成圆、正方形、等边三角形和六边形的菜单项。创建一个（或两个）输入框用于给出坐标对，并将按菜单项生成的形状放置在该坐标处。抱歉，不支持拖放。
- [5] 编写一个程序，绘制你选择的形状，并且每次点击“Next”时将其移动到新点。新点应由从输入流读取的坐标对确定。
- [6] 制作一个“模拟时钟”，即带有移动指针的时钟。你通过库调用从操作系统获取一天中的时间。提示：chrono::now(), sleep()。
- [7] 使用之前练习中开发的技术，在窗口中让一架飞机的图像“飞来飞去”。有一个“Start”按钮和一个“Stop”按钮。
- [8] 提供一个货币转换器。启动时从文件中读取转换率。在输入窗口中输入金额，并提供一种选择要转换的货币的方式（例如，一对菜单）。
- [9] 修改第 6 章的计算器，使其从输入框获取输入并在输出框中返回结果。
- [10] 提供一个程序，你可以在其中从一组函数（例如 sin() 和 log()）中选择，为这些函数提供参数，然后绘制它们。

## 后记

GUI 是一个庞大的话题。其中大部分涉及样式与现有系统的兼容性。此外，还有大量令人眼花缭乱的小部件种类（例如 GUI 库提供几十种备选按钮样式），足以让传统植物学家感到如鱼得水。然而，其中很少涉及基本编程技术，因此我们不会朝那个方向深入。其他主题，如缩放、旋转、变形、三维对象、阴影等，需要图形和/或数学方面的高级知识，而我们在此不做假设。

你应该知道的一件事是，大多数 GUI 系统都提供一个“GUI 构建器”，它允许你以图形方式设计窗口布局，并将回调和操作附加到以图形方式指定的按钮、菜单等。对于许多应用程序，使用这样的 GUI 构建器非常值得，可以减少编写“脚手架代码”（例如我们的回调）的乏味工作。但是，始终尝试理解生成的程序是如何工作的。有时，生成的代码等同于你在本章中看到的内容。有时，会使用更复杂和/或更昂贵的机制。





## 第三部分

## 数据与算法

第三部分侧重于 C++ 标准库的容器与算法框架（通常称为 STL）。它展示了容器（如 vector、list 和 map）的实现与使用方法。在此过程中，我们介绍了指针、数组、动态内存、异常和模板。作为其中的一部分，我们介绍了泛型编程的基本原理和技术。我们还演示了标准库算法（如 sort、find 和 inner_product）的设计与使用。

- 第 15 章：Vector 与自由存储
- 第 16 章：数组、指针与引用
- 第 17 章：基本操作
- 第 18 章：模板与异常
- 第 19 章：容器与迭代器
- 第 20 章：映射与集合
- 第 21 章：算法

## Vector 与自由存储

> 将 vector 作为默认选择！
> - Alex Stepanov

本章及接下来的五章描述了 C++ 标准库中传统称为 STL 的容器与算法部分。我们描述了 STL 的关键设施及其一些用途。此外，我们还介绍了用于实现 STL 的关键设计与编程技术，以及为此使用的一些低级语言特性。其中包括指针、数组和自由存储。本章及接下来三章的重点是最常见、最有用的 STL 容器 vector 的设计与实现。

- §15.1 简介
- §15.2 vector 基础
- §15.3 内存、地址与指针
- sizeof 运算符
- §15.4 自由存储与指针
- 自由存储分配：通过指针访问；初始化；空指针；
- 自由存储释放
- §15.5 析构函数
- 生成的析构函数；虚析构函数
- §15.6 元素访问
- §15.7 示例：列表
- 列表操作；列表使用
- §15.8 this 指针
- 更多链接用法

### 15.1 简介

C++ 标准库中最有用的容器是 vector。vector 提供给定类型元素的序列。你可以通过其索引（下标）引用元素，使用 push_back() 或 resize() 扩展 vector，使用 size() 询问 vector 的元素数量，并对 vector 的访问进行检查以防止越界访问。标准库 vector 是一个方便、灵活、高效（在时间和空间上）、静态类型安全的元素容器。标准 string 具有类似属性，还有其他有用的标准容器类型，如 list 和 map，我们将在第 20 章中描述。然而，计算机的内存并不直接支持这种有用的类型。硬件直接支持的只有字节序列。例如，对于 vector<double> v，操作 v.push_back(2.3) 将 2.3 添加到 double 序列中，并使 v 的元素计数（v.size()）增加 1。在最低层面，计算机对 push_back() 这种复杂的操作一无所知；它所知道的只是如何一次读写几个字节。

在本章及接下来的三章中，我们展示如何利用每位程序员都可使用的基本语言设施来构建一个 Vector。逐渐地，我们的 Vector 将逼近标准库 vector。这种方法使我们能够说明有用的概念和编程技术，并了解它们如何使用 C++ 语言特性来表达。在我们的 Vector 实现中遇到的语言设施和编程技术通常很有用且应用非常广泛。

一旦我们了解了 vector 的设计、实现和使用方法，就可以继续查看其他标准库容器，如 map，并考察 C++ 标准库提供的用于其使用的优雅且高效的设施（第 20 章和第 21 章）。这些设施使我们无需自己编写涉及数据的常见任务。相反，我们可以使用每个 C++ 实现中都可用的内容来简化代码的编写和测试。

我们通过一系列越来越复杂的 Vector 实现来学习 C++ 标准库 vector。首先，我们构建一个极其简单的 Vector。然后，我们看看该 Vector 有什么不足之处并加以修正。请不要将 Vector 的版本与真正的 vector 混淆。这些版本被简化以一次解决一个问题，因此存在缺陷。当你在我们提到并在后续版本中修正之前发现缺陷时，请感到高兴。发现缺陷意味着当你在自己的代码或他人代码中看到它时，你很可能能够识别出来。当我们多次改进那些严重有缺陷的早期版本后，我们将得到一个逼近标准库 vector 的 Vector——即随你的 C++ 编译器一起提供、你在之前章节中一直在使用的那个。这种逐步改进的过程反映了我们通常处理新编程任务的方式。在此过程中，我们会遇到并探讨许多与内存和数据结构使用相关的经典问题。基本计划如下：

- 第 15 章（本章）：我们如何处理不同数量的内存？特别是，不同的 vector 如何拥有不同数量的元素？这引导我们去考察自由存储（也称为堆和动态内存）和指针。我们介绍了析构函数这一关键概念。
- 第 16 章：我们介绍数组并探讨其与指针的关系。我们讨论指针与引用之间的关系。我们介绍 C 风格字符串。我们提供 span、array 和 string 作为使用低级构造的替代方案。
- 第 17 章：我们如何复制 vector？如何为它们提供下标操作？如何更改 vector 的大小？我们介绍了一组类在其生命周期和资源管理中需要的基本操作概念。
- 第 18 章：我们如何拥有不同元素类型的 vector？以及如何处理越界错误？为了回答这些问题，我们探索 C++ 模板和异常设施。我们介绍了一个逼近标准库 vector 的 Vector，以及资源管理指针 unique_ptr 和 shared_ptr。

除了我们为实现一个灵活、高效且类型安全的 vector 而引入的新语言设施和技术外，我们还使用了许多已经见过的语言设施和编程技术。偶尔，我们会抓住机会对这些设施给出稍微更正式和技术性的定义。

那么，我们终于来到了直接处理内存的时刻。为什么我们必须这样做？

我们的 vector 和 string 非常有用且方便；我们可以直接使用它们。毕竟，vector 和 string 等容器的设计目的就是为了让我们免受真实内存的一些不愉快方面的影响。然而，除非我们甘愿相信魔法，否则我们必须考察内存管理的最低层面。为什么你不应该“只相信魔法”？或者——为了说得更积极一些——为什么你不应该“只相信 vector 的实现者知道他们在做什么”？毕竟，我们并不建议你去考察使计算机内存能够工作的器件物理。如果那样，我们可以直接跳到第 19 章。

好吧，我们是程序员（计算机科学家、软件开发人员，或其他任何身份），而不是物理学家。如果我们学习的是器件物理，我们就不得不深入研究计算机内存设计的细节。然而，既然我们学习的是编程，我们就必须深入研究程序的详细设计。在理论上，我们可以将低级内存访问和管理设施视为“实现细节”，就像我们对待器件物理一样。然而，如果我们这样做，我们不仅不得不“相信魔法”，而且在需要时（而这并不罕见）也无法实现一个新容器。此外，我们也无法阅读大量直接使用内存的 C 和旧版 C++ 代码。正如我们在接下来的几章中将看到的那样，指针（一种低级且直接引用对象的方式）也有许多与内存管理无关的用途。如果不偶尔使用指针，就很难很好地使用 C++。

更从哲学角度来说，我属于大量持此观点的计算机专业人士群体：如果你缺乏对程序如何映射到计算机内存和操作的基本且实用的理解，你将很难牢固掌握数据结构、算法和操作系统等更高级的主题。

### 15.2 vector 基础

我们通过考虑 vector 的一个非常简单的用法，开始对我们的 Vector 进行增量式设计：

```
vector<double> age(4);    // a vector with 4 elements of type double
age[0]=0.33;
age[1]=22.0;
age[2]=27.2;
age[3]=54.2;
```

这创建了一个包含四个 double 类型元素的 vector，并将这四个元素的值设为 0.33、22.0、27.2 和 54.2。这四个元素的编号为 0、1、2、3。元素的编号在



C++ 标准库容器总是从 0（零）开始。从 0 开始编号非常普遍，也是 C++ 程序员之间的通用惯例。向量的元素数量称为其大小。所以，age 的大小是 4。向量的元素从 0 编号（索引）到 size-1。例如，age 的元素编号为 0 到 age.size()-1。我们可以像这样图形化地表示 age：

![](img/6af7720f6819df1efc73b9c641320024_450_0.png)

我们如何在计算机内存中实现这种“图形设计”？我们如何像这样存储和访问值？显然，我们必须定义一个类，并且想将这个类命名为 Vector。此外，它需要一个数据成员来保存大小，另一个来保存元素。但是，我们如何表示一组元素，其元素数量可以变化？我们可以使用标准库 vector，但在这种情况下 – 这将是作弊；我们正在构建自己的 Vector。那么，我们如何表示上面图中的数组？考虑不使用它。我们可以定义一个固定大小的数据结构：

```
class Vector {
int size;
double age0, age1, age2, age3;
};
```

忽略一些表示细节，我们将得到类似这样的东西：

| 大小： | age0： | age1： | age2： | age3： |
|---|---|---|---|---|
| 4 | 0.33 | 22.0 | 27.2 | 54.2 |

这很简单也很好，但第一次我们尝试使用 push_back() 添加元素时就完了：我们无法添加元素；元素数量在程序文本中固定为四个。我们需要的不仅仅是一个保存固定数量元素的数据结构。如果我们定义的 Vector 具有固定数量的元素，那么改变向量元素数量的操作（例如 push_back()）就无法实现。基本上，我们需要一个指向元素集合的数据成员，以便在需要更多空间时可以让它指向不同的元素集合。我们需要类似于第一个元素的内存地址的东西。在 C++ 中，可以保存地址的数据类型称为指针，并在语法上通过后缀 * 加以区分，因此 double* 表示“指向 double 的指针”。鉴于此，我们可以定义 Vector 类的第一个版本：

```
class Vector { // a very simplified vector of doubles (like vector<double>)
int sz; // the size
double* elem; // pointer to the first element (of type double)
public:
Vector(int s); // constructor: allocate s doubles,
// let elem point to them and sz hold the size (s)
int size() const { return sz; } // the current size
};
```

在继续 Vector 设计之前，让我们详细研究一下“指针”的概念。“指针”概念——以及与其密切相关的“数组”概念——是 C++“内存”概念的关键（§16.1）。

### 15.3 内存、地址和指针

计算机的内存是一系列字节。我们可以从 0 编号到最后一个字节。我们称这种“指示内存位置的数字”为地址。你可以将地址视为一种整数值。内存的第一个字节地址为 0，下一个地址为 1，依此类推。我们可以像这样可视化一兆字节的内存：

![](img/6af7720f6819df1efc73b9c641320024_451_0.png)

我们放入内存中的每样东西都有一个地址。例如：

```
int var = 17;
```

这会在某处为 var 预留一块“int 大小”的内存，并将值 17 放入该内存。我们还可以存储和操作地址。保存地址值的对象称为指针。例如，保存 int 地址所需的类型称为“指向 int 的指针”或“int 指针”，其表示法为 int*：

```
int* ptr = &var; // ptr holds the address of var
```

“取地址”运算符，一元 &，用于获取对象的地址。因此，如果 var 碰巧从地址 4096（也称为 2^12）开始，ptr 将保存值 4096：

![](img/6af7720f6819df1efc73b9c641320024_451_1.png)

基本上，我们将计算机内存视为从 0 编号到内存大小减 1 的字节序列。在某些机器上这是一种简化，但作为内存的初始编程模型，这已经足够了。

每种类型都有相应的指针类型。例如：

```
int x = 17;
int* pi = &x; // pointer to int

double e = 2.71828;
double* pd = &e; // pointer to double
```

如果我们想查看所指向对象的值，可以使用“内容”运算符，一元 *。例如：

```
cout << "pi = " << pi << "; contents of pi = " << *pi << "\n";
cout << "pd = " << pd << "; contents of pd = " << *pd << "\n";
```

*pi 的输出将是整数 17，*pd 的输出将是双精度浮点数 2.71828。pi 和 pd 的输出将取决于编译器在内存中分配变量 x 和 e 的位置。用于指针值（地址）的表示法也可能因系统使用的惯例而异。

“内容”运算符（通常称为解引用运算符）也可以用于赋值的左侧：

```
*pi = 27; // OK: you can assign 27 to the int pointed to by pi
*pd = 3.14159; // OK: you can assign 3.14159 to the double pointed to by pd
*pd = *pi; // OK: you can assign an int (*pi) to a double (*pd)
```

请注意，尽管指针值可以作为整数打印，但指针并不是整数。“int 指向什么？”不是一个格式正确的问题；int 不会指向，指针才会。指针类型提供适用于地址的操作，而 int 提供适用于整数的算术运算。因此，指针和整数不会隐式混合：

```
int i = pi; // error: can't assign an int* to an int
int i = 7; // error: can't assign an int to an int*
```

同样，指向 char 的指针（char*）不是指向 int 的指针（int*）。例如：

```
char* pc = pi; // error: can't assign an int* to a char*
pi = pc; // error: can't assign a char* to an int*
```

将 pc 赋给 pi 为什么是错误？考虑一个答案：char 通常比 int 小得多，所以考虑一下：

```
char ch1 = 'a';
char ch2 = 'b';
char ch3 = 'c';
char ch4 = 'd';
int* pi = &ch3; // error: we cannot assign a char* to an int*, but let's pretend we could
*pi = 12345; // write to an int-sized piece of memory
*pi = 67890;
```

编译器在内存中分配变量的确切方式是由实现定义的，但我们很可能会得到类似这样的东西：

![](img/6af7720f6819df1efc73b9c641320024_452_0.png)

现在，如果编译器允许这段代码，我们将把 12345 写入从 &ch3 开始的内存。这肯定会改变附近内存的值，例如 ch2 或 ch4。如果我们真的很不幸（这很可能），我们会覆盖 pi 本身的一部分！在这种情况下，下一次赋值（*pi=67890）会将 67890 放在内存的完全不同部分。庆幸这样的赋值是不允许的。这被称为内存损坏。然而，这是编译器在如此低级的编程级别提供的极少数保护之一。

在这里，我们非常接近硬件。对程序员来说，这不是一个特别舒适的地方。我们只有几个原始操作可用，几乎没有来自语言或标准库的支持。然而，我们必须来到这里才能了解 vector 等高级设施是如何实现的。我们需要了解如何在这个级别编写代码，因为并非所有代码都可以是“高级”的（PPP2,第25章）。此外，一旦我们体验过高级软件缺失的情况，我们可能会欣赏其便利性和相对安全性。我们的目标始终是，在给定问题及其解决方案约束的前提下，在可能的最高抽象级别工作。在本章以及第 16 章到第 18 章中，我们展示了如何通过实现 Vector 来回到更舒适的抽象级别。

#### 15.3.1 sizeof 运算符

那么 int 到底占用多少内存？指针呢？运算符 sizeof 回答了这类问题：

```
void sizes(char ch, int i, int *p)
{
    cout << "the size of char is " << sizeof(char) << " < " << sizeof(ch) << " < 'n";
    cout << "the size of int is " << sizeof(int) << " < " << sizeof(i) << " < 'n";
    cout << "the size of int* is " << sizeof(int*) << " < " << sizeof(p) << " < 'n";
}
```

如你所见，我们可以将 sizeof 应用于类型名或表达式；对于类型，sizeof 给出该类型对象的大小，而对于表达式，它给出结果类型的大小。sizeof 的结果是一个正整数，单位是 sizeof(char)，定义为 1。通常，char 存储在一个字节中，因此 sizeof 报告字节数。

**尝试一下**
执行上面的示例并看看你得到什么。然后扩展示例以确定 bool、double 和其他一些类型的大小。

类型的大小在每个 C++ 实现中不保证相同。如今，在笔记本电脑或台式机上，sizeof(int) 通常为 4。使用 8 位字节，这意味着 int 是 32 位。然而，具有 16 位 int 的嵌入式系统处理器和具有 64 位 int 的高性能架构很常见。

向量使用多少内存？我们可以尝试

```
vector<int> v(1000); // vector with 1000 elements of type int
cout << "the size of vector<int>(1000) is " << sizeof(v) << '\n';
```

输出将类似于

```
the size of vector<int>(1000) is 20
```

解释将在本章和下一章中变得明显（另请参见 §16.1.1），但显然，sizeof 不会计算向量元素。





### 15.4 自由存储和指针

考虑 §15.2 末尾的 Vector 实现。Vector 从何处获取元素的空间？我们如何让指针 elem 指向它们？当你启动 C++ 程序时，编译器会为你的代码（有时称为代码存储或文本存储）以及你定义的全局变量（称为静态存储）预留内存。它还会预留一些内存，以便在调用函数时使用，函数需要空间来存放它们的参数和局部变量（§7.4.8），这称为栈存储或自动存储。计算机内存的其余部分可能可用于其他用途；它是“空闲”的。我们可以图形化地说明这一点：

![](img/6af7720f6819df1efc73b9c641320024_454_0.png)

C++ 语言通过一个名为 new 的运算符使这个自由存储（也称为堆和动态内存）可用。例如：

```
double* p = new double[4]; // It allocate 4 doubles on the free store
```

这要求 C++ 运行时系统在自由存储上分配四个 double，并将指向第一个 double 的指针返回给我们。我们使用该指针来初始化指针变量 p。我们可以图形化地表示这一点：

![](img/6af7720f6819df1efc73b9c641320024_454_1.png)

new 运算符返回指向它创建的对象的指针。如果它创建了多个对象（对象数组），它将返回指向这些对象中第一个对象的指针。如果该对象的类型是 X，则 new 返回的指针类型为 X*。例如：

```
char* q = new double[4]; // error: a double* assigned to a char*
```

new 返回一个指向 double 的指针，而 double 不是 char，因此我们不应该（也不能）将其赋给指向 char 的变量 q。

我们说指针 q 指向一个包含四个 double 类型元素的数组。数组是给定类型元素的连续序列。

#### 15.4.1 自由存储分配

我们通过 new 运算符请求在自由存储上分配内存：

- new 运算符返回指向已分配内存的指针。
- 指针值是内存第一个字节的地址。
- 指针指向指定类型的对象。
- 指针不知道它指向多少个元素（这是许多问题的根源）。

new 运算符可以分配单个元素或元素序列（数组）。例如：

```
int* pi = new int; // allocate one int
int* qi = new int[4]; // allocate 4 ints (an array of 4 ints)
double* pd = new double; // allocate one double
double* qd = new double[n]; // allocate n doubles (an array of n doubles)
```

请注意，分配的对象数量可以是变量。这一点很重要，因为它允许我们在运行时选择要分配多少个对象。如果 n 为 2，我们得到：

![](img/6af7720f6819df1efc73b9c641320024_455_0.png)

指向不同类型对象的指针是不同的类型。例如：

```
pi = pd; // error: can’t assign a double* to an int*
pd = pi; // error: can’t assign an int* to a double*
```

为什么？毕竟，我们可以将 int 赋给 double，也可以将 double 赋给 int。但是，int 和 double 的大小可能不同。如果是这样：

- 通过指向比分配的更大元素的指针进行写入可能会覆盖无关的变量（§15.3）。
- []（运算符）依赖于元素类型的大小来确定元素的位置。因此，如果 sizeof(int)==sizeof(double)，如果我们允许 qi 指向为 qd 分配的内存，我们可能会得到一些相当奇怪的结果。

这就是“实际解释”。理论解释很简单：“允许赋值不同类型的指针将允许类型错误。”

#### 15.4.2 通过指针访问

除了对指针使用解引用运算符 * 之外，我们还可以使用下标运算符 []。例如：

```
double* p = new double[4]; // allocate 4 doubles on the free store
double x = *p; // read the (first) object pointed to by p
double y = p[0]; // read the 1st object pointed to by p
double z = p[2]; // read the 3rd object pointed to by p
```

不出所料，指针的下标运算符从 0 开始计数，就像 vector 的下标运算符一样，因此 p[2] 指的是第三个元素；p[0] 是第一个元素，所以 p[0] 的含义与 *p 完全相同。[] 和 * 运算符也可用于写入：

```
*p = 7.7; // write to the (first) object pointed to by p
p[2] = 9.9; // write to the 3rd object pointed to by p
```

指针指向内存中的一个对象。“内容”运算符（也称为解引用运算符）允许我们读写指针 p 所指向的对象：

```
double x = *p; // read the object pointed to by p
*p = 8.8; // write to the object pointed to by p
```

当应用于指针时，[] 运算符将内存视为对象序列（由指针声明指定的类型），第一个对象由指针 p 指向：

```
double x = p[3]; // read the 4th object pointed to by p
p[3] = 4.4; // write to the 4th object pointed to by p
double y = p[0]; // p[0] is the same as *p
```

就是这样：没有检查，没有实现技巧，只是对计算机内存的简单访问：

| p[0]: | p[1]: | p[2]: | p[3]: |
| :--- | :--- | :--- | :--- |
| 8.8 | | 9.9 | 4.4 |

这正是我们实现 vector 所需的访问内存的简单且最优高效的机制。

我们可以拥有指向内存中任何对象的指针。这包括类类型的对象，例如 vector。例如：

```
vector<int>* p = new vector<int>{7,8,9};
cout << p->size(); // access using ->
cout << (*p).size(); // access using .
```

我们使用 -> 运算符通过指针访问类成员。或者，等价地，我们可以解引用指针（使用运算符 *），然后使用运算符 .（点）。

#### 15.4.3 初始化

一如既往，我们希望确保在使用对象之前已为其赋值；也就是说，我们希望确保我们的指针已初始化，并且它们指向的对象也已初始化。考虑：

```
double *p0;                    // uninitialized: likely trouble
double *p1 = new double;       // get (allocate) an uninitialized double
double *p2 = new double{5.5};  // get a double initialized to 5.5
double *p3 = new double[5];    // get (allocate) 5 uninitialized doubles
```

显然，声明 p0 而不初始化它就是在找麻烦。考虑：

```
*p0 = 7.0;
```

这将把 7.0 赋给内存中的某个位置。我们不知道那会是内存的哪一部分。这可能无害，但永远、永远、永远不要依赖此。迟早，我们会得到与越界访问相同的结果：“我的程序神秘地崩溃了”或“我的程序输出错误。”旧式 C++ 程序（“C 风格程序”）中严重问题的可怕百分比是由通过未初始化指针和越界访问造成的。我们必须尽一切努力避免这种访问，部分是因为我们追求专业性，部分是因为我们不想浪费时间去查找那种错误。很少有活动像追踪这种 bug 一样令人沮丧和乏味。防止 bug 比寻找 bug 要愉快和高效得多。始终初始化你的变量。

new 分配的内存对于内置类型未初始化。如果你不喜欢这样，你可以指定值，就像我们对 p2 所做的那样：*p2 是 5.5。注意使用 { } 进行初始化。这与使用 [ ] 表示“数组”形成对比。

我们可以为 new 分配的对象数组指定初始化列表。例如：

```
double* p4 = new double[5] {0,1,2,3,4};
double* p5 = new double[] {0,1,2,3,4};
```

现在 p4 指向包含值 0.0、1.0、2.0、3.0 和 4.0 的 double 类型对象。p5 也是如此；当提供一组元素时，可以省略元素的数量。

一如既往，我们应该担心未初始化的对象，并确保在读取它们之前为其赋值。请注意，编译器通常具有“调试模式”，默认情况下将每个变量初始化为可预测的值（通常为 0）。这意味着，在关闭调试功能以交付程序、运行优化器，或者仅仅是在不同机器上编译时，带有未初始化变量的程序可能会突然运行不同。不要让未初始化的变量出问题。标准库 vector 通过初始化其元素来帮助避免这种情况。

当我们定义自己的类型时，我们对初始化有更好的控制。如果类型 X 具有默认构造函数（§8.4.2），我们得到：

```
X* px1 = new X;    // one default-initialized X
X* px2 = new X[17]; // 17 default-initialized Xs
```

如果类型 Y 有构造函数，但没有默认构造函数，我们必须显式初始化：



```
Y* py1 = new Y; // error: no default constructor
Y* py2 = new Y{13}; // OK: initialized to Y{13}
Y* py3 = new Y[7]; // error: no default constructor
Y* py4 = new Y[7] {0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16};
```

对于 `new` 的长初始化列表可能不切实际，但当我们只想要少量元素时，它们非常有用，而这是一种常见情况。

#### 15.4.4 空指针

如果没有其他指针可用于初始化指针，请使用空指针 `nullptr`：

```
double* p0 = nullptr; // the null pointer
```

通常，我们通过检查指针是否为 `nullptr` 来测试指针是否有效（即是否指向某个对象）。例如：

```
if (p0 != nullptr) // consider p0 valid
```

这不是一个完美的测试，因为 `p0` 可能包含一个恰好非零的“随机”值（例如，如果我们忘记初始化，或者是指向已被 `deleted` 的对象的地址（参见 §15.4.5）。然而，这通常是我们所能做的最好的了。我们实际上不必显式提及 `nullptr`，因为 if 语句实际上检查其条件是否为 `nullptr`：

```
if (p0) // consider p0 valid; equivalent to p0!=nullptr
```

我们更喜欢这种更简短的形式，认为它更直接地表达了 "`p0` 是有效的" 这一想法，但见解不一。

当我们有一个指针有时指向对象、有时不指向对象时，需要使用空指针。这比许多人想象的要少得多；请考虑：如果你没有一个对象让指针指向，那你为什么要定义那个指针？难道不能等到有了对象再定义吗？

在旧代码中，人们经常使用 0（零）或 `NULL` 而不是 `nullptr`。这两种旧替代方案都可能导致混淆和/或错误，因此请优先使用更具体的 `nullptr`。

#### 15.4.5 自由存储释放

`new` 运算符从自由存储分配（“获取”）内存。由于计算机内存有限，在使用完内存后将其归还给自由存储通常是个好主意。这样，自由存储可以重用该内存进行新分配。对于大型程序和长期运行的程序，这种为了重用而释放内存是必不可少的。例如：

```
double* calc(int res_size, int max)
{
    double* p = new double[max];
    double* res = new double[res_size];
    // ... use p to calculate results to be put in res ...
    delete[] p; // return the array pointed to by p to the free store
    return res;
}
```

```
double* r = calc(100,1000);
// ... use the result ...
delete[] r; // return the array pointed to by r to the free store
```

用于将内存归还给自由存储的运算符称为 delete。我们将 delete 应用于 new 返回的指针，以使内存可供自由存储未来分配。如果 new 分配的内存是一个数组，我们在 delete 中添加 []。

忘记删除由 new 创建的对象称为内存泄漏，通常是一个严重的错误。

删除一个对象两次也是一个严重的错误。例如：

```
int* p = new int[5];
delete p; // fine: p points to an object created by new
// ...
delete p; // error: p points to memory owned by the free-store manager
```

第一次 delete 之后，你不再拥有所指向的对象，因此自由存储管理器可能已修改所指向的内存，或将该内存给了程序中使用 new 的其他部分。

### 15.5 析构函数

必须记住调用 delete 是一种容易出错的麻烦，因此将此留给类来处理，例如 vector 会隐式地这样做。例如：

```
vector<double> calc2(int res_size, int max)
{
    vector<double> p(max);
    vector<double> res(res_size);
    // ... use p to calculate results to be put in res ...
    return res;
}
```

```
void use()
{
    // ...
    vector<double> r = calc2(100,1000);
    // ... use the result ...
}
```

这是更短、更整洁的代码——无需跟踪 new 和 delete——并且（令人惊讶？）与原始版本一样高效。

new 和 delete 消失在 vector 中了。让我们看看这是如何做到的：

```
class Vector { // a very simplified vector of doubles
public:
    Vector(int s); // constructor: allocate elements on the free store and initialize them
    ~Vector() { delete[] elem; } // destructor: return elements to free store
    // ...
private:
    int sz; // the size
    double* elem; // a pointer to the elements
};
Vector::Vector(int s) // constructor
: sz(s), // initialize sz
  elem(new double[s]) // initialize elem to elements on the free store
{
    for (int i=0; i<s; ++i) // initialize elements
        elem[i]=0;
}
Vector::~Vector() // destructor
{
    delete[] elem; // return elements to free store
}
```

因此，sz 是元素的数量。我们在构造函数中初始化它，vector 的用户可以通过调用 size() 获取元素数量。元素的空间在构造函数中使用 new 分配，从自由存储返回的指针存储在成员指针 elem 中。

这个 Vector 不会泄漏内存。基本思想是让编译器知道一个与构造函数相反操作的函数，就像它知道构造函数一样。不可避免地，这样的函数被称为析构函数，其名称是类名称前加上补运算符 ~。这里是 'Vector'。就像在创建类对象时会隐式调用构造函数一样，当对象超出作用域时会隐式调用析构函数。构造函数确保对象被正确创建和初始化。相反，析构函数确保对象在销毁前被正确清理。

我们这里不会详细讨论析构函数的用途，但它们非常适合处理需要先获取（从某处）然后归还的资源：文件、线程、锁等。还记得 iostream 如何清理自身吗？它们刷新缓冲区、关闭文件、释放缓冲区空间等。这就是由它们的析构函数完成的。每个“拥有”资源的类都需要一个析构函数。

构造函数/析构函数对的使用是一些最有效的 C++ 编程技术的关键。析构函数使资源归还变得隐式。这一点至关重要，因为我们从生活的许多领域和许多编程问题中知道，记得在使用完某物后归还它出乎意料地困难。

#### 15.5.1 生成的析构函数

如果类的成员具有析构函数，那么当包含该成员的对象被销毁时，将调用该析构函数。例如：

```
struct Customer {
    string name;
    vector<string> addresses;
    // ...
};

void some_fct()
{
    Customer fred {"Fred", {"17 Oak St.", "232 Rock Ave."}};
    // ... use fred ...
}
```

当我们退出 some_fct()，使 fred 超出作用域时，fred 被销毁；也就是说，name 和 addresses 的析构函数被调用。这显然是析构函数有用所必需的，有时表述为“编译器为 Customer 生成了一个析构函数，它调用成员的析构函数。”这确实通常是实现析构函数被调用这一显而易见且必要的保证的方式。生成的析构函数通常被称为默认析构函数。

成员的析构函数——以及基类（§12.3）的析构函数——会从派生类析构函数（无论是用户定义的还是生成的）中隐式调用。基本上，所有规则归结为：“当对象被销毁时调用析构函数”，通过超出作用域、通过 delete 等方式。

#### 15.5.2 虚析构函数

析构函数在概念上很简单，但却是许多最有效的 C++ 编程技术的基础。基本思想很简单：

- 无论类对象需要什么资源才能运行，它都会在构造函数中获取这些资源。
- 在对象的生命周期内，它可能会释放资源并获取新资源。
- 在对象生命周期结束时，析构函数会释放对象仍然拥有的每个资源。

处理 vector 自由存储内存的匹配构造函数/析构函数对是典型示例。我们将在 §18.4 中以更多示例回到这一想法。在这里，我们将考察一种重要的应用，它来自自由存储和类层次结构的结合使用。

考虑 §12.2 和 §11.8 中 Shape 和 Text 的用法：

```
Shape* fct()
{
    Text tt {Point{200,200},"Anya"};        // local Text variable
    // ...
    return new Text{Point{100,100},"Courtney"};  // Text object on the free store
}

void user()
{
    Shape* q = fct();
    // ... use the Shape without caring exactly which kind of shape it is ...
    delete q;
}
```





这看起来相当合理——确实如此。一切都能正常工作，但让我们看看它是如何工作的，因为这揭示了一种优雅、重要、简单的技术。Text（§11.8）对象 tt 在 fct() 退出时被正确销毁。Text 有一个 string 成员，显然需要调用其析构函数——string 处理内存获取和释放的方式与 vector 完全相同。对于 tt，这很简单：编译器就像 §15.5.1 中描述的那样，调用 Text 生成的析构函数。但是从 fct() 返回的 Text 对象呢？调用函数 user() 不知道 q 指向一个 Text；它只知道 q 指向一个 Shape。那么 delete q 如何调用 Text 的析构函数呢？

在 §12.2 中，我们轻描淡写地跳过了 Shape 有析构函数这一事实。实际上，Shape 有一个虚析构函数。这就是关键。当我们说 delete q 时，delete 会查看 q 的类型，看是否需要调用析构函数，如果需要，就调用它。因此，delete q 调用 Shape 的析构函数（§12.3.2）——但是 'Shape' 是虚的，所以——使用虚调用机制（§12.3.2）——该调用会调用 Shape 派生类的析构函数，在这里就是 Text()。如果 Shape::Shape() 不是虚的，Text::Text() 就不会被调用，Text 的 string 成员也就不会被正确销毁。

经验法则是：如果一个类有虚函数，它需要一个虚析构函数。原因是，如果一个类有虚函数，它很可能被用作基类，其派生类的对象很可能使用 new 分配，并通过指向其基类的指针进行操作。因此，这样的派生类对象很可能通过指向其基类的指针被删除。

对于作用域对象，析构函数会被隐式调用，或者通过 delete 间接调用。它们不会被直接调用。这省去了大量棘手的工作。

> 试试这个
> 编写一个小程序，使用基类和成员，在构造函数和析构函数中定义输出一行信息，当它们被调用时。然后，创建一些对象，看看它们的构造函数和析构函数是如何被调用的。

但是 delete q 呢？我们刚刚认为必须记住删除既繁琐又容易出错（§15.4.5）。标准库有一个智能指针（也称为资源管理指针）来处理这个问题：

```cpp
unique_ptr<Shape> fct()
{
    Text tt (Point(200,200),"Annemarie"); // local Text variable
    // ...
    return make_unique<Text>(Point(100,100),"Nicholas"); // Text object on the free store
}

void user()
{
    unique_ptr<Shape> q = fct();
    // ... use the Shape without caring exactly which kind of shape it is ...
}
```

unique_ptr 对象持有一个指针（§18.5.2）。当 unique_ptr 超出作用域时，其析构函数会对该指针调用 delete。同样，我们看到通过依赖带有析构函数的类，代码变得更短、更简单。

另外，请记住，构造函数外的“裸” new 是一个忘记删除 new 创建的对象的机会，从而造成潜在的严重资源泄漏。“裸” new 和“裸” delete 是严重错误的根源。相反，请使用资源管理类，例如 vector、unique_ptr（§18.5.2）或 Vector_ref（§17.7.3）。将 new 放在构造函数中，将 delete 放在析构函数中（以及相关的资源管理函数（§17.4）中）。

### 15.6 访问元素

为了让 Vector 可用，我们需要一种读写元素的方法。首先，我们可以提供简单的 get() 和 set() 成员函数：

```cpp
class Vector {
    // a very simplified vector of doubles
public:
    Vector(int s):sz{s}, elem{new double[s]} { ... }  // constructor
    ~Vector() { delete[] elem; }                    // destructor

    int size() const { return sz; }                 // the current size

    double get(int n) const { return elem[n]; }     // access: read
    void set(int n, double v) { elem[n]=v; }        // access: write

private:
    int sz;             // the size
    double* elem;       // a pointer to the elements
};
```

get() 和 set() 都使用 elem 指针上的 [] 运算符来访问元素：elem[n]。

现在我们可以创建一个 double 类型的 Vector 并使用它：

```cpp
Vector v(5);
for (int i=0; i<v.size(); ++i) {
    v.set(i,1.1*i);
    cout << "v[" << i << "]==" << v.get(i) << '\n';
}
```

这将输出

```
v[0]=0
v[1]=1.1
v[2]=2.2
v[3]=3.3
v[4]=4.4
```

这仍然是一个过于简单的 vector，与通常的下标表示法相比，使用 get() 和 set() 的代码相当丑陋。但是，我们从小而简单开始，然后逐步扩展程序，并在过程中进行测试。这种增长和反复测试的策略可以最大限度地减少错误和调试。

### 15.7 示例：列表

列表是最常见、最有用的数据结构之一。通常，列表由“链接”组成，每个链接保存一些信息和指向其他链接的指针。这是指针的经典用途之一。例如，我们可以像这样表示一份简短的北欧神祇列表：

![](img/6af7720f6819df1efc73b9c641320024_464_0.png)

这样的列表称为双向链表，因为给定一个链接，我们可以找到它的前驱和后继。只能找到后继的列表称为单向链表。当我们希望轻松删除元素时，我们使用双向链表。我们可以像这样定义这些链接：

```cpp
struct Link {
    Link(const string& v, Link* p = nullptr, Link* s = nullptr)
        : value(v), prev(p), succ(s) {}
    string value;
    Link* prev;
    Link* succ;
};
```

也就是说，给定一个 Link，我们可以使用 succ 指针找到它的后继，使用 prev 指针找到它的前驱。我们使用 nullptr 表示一个 Link 没有后继或前驱。我们可以像这样构建我们的北欧神祇列表：

```cpp
Link* norse_gods = new Link("Thor", nullptr, nullptr);
norse_gods = new Link("Odin", nullptr, norse_gods);
norse_gods->succ->prev = norse_gods;
norse_gods = new Link("Freja", nullptr, norse_gods);
norse_gods->succ->prev = norse_gods;
```

我们通过创建 Links 并按照图片将它们连接起来构建了该列表：首先是 Thor，然后是作为 Thor 前驱的 Odin，最后是作为 Odin 前驱的 Freja。你可以跟随指针来验证我们是否正确，以便每个 succ 和 prev 都指向正确的神祇。但是，代码很晦涩，因为我们没有显式定义和命名插入操作：

```cpp
Link* insert(Link* p, Link* n) // Insert n before p (incomplete)
{
    n->succ = p; // p comes after n
    p->prev->succ = n; // n comes after what used to be p’s predecessor
    n->prev = p->prev; // p’s predecessor becomes n’s predecessor
    p->prev = n; // n becomes p’s predecessor
    return n;
}
```

只要 p 确实指向一个 Link，并且 p 指向的 Link 确实有一个前驱，这段代码就能工作。请你自己确认这一点确实成立。在思考指针和链式结构（例如由 Link 组成的列表）时，我们总是在纸上画小方框和箭头图来验证代码对小示例是否有效。请不要太自负而不愿依赖这种有效的低技术设计技巧。

insert() 的那个版本是不完整的，因为它没有处理 n、p 或 p->prev 为 nullptr 的情况。我们为空指针添加了适当的测试，得到了更混乱但正确的版本：

```cpp
Link* insert(Link* p, Link* n) // insert n before p; return n
{
    if (n==nullptr)
        return p;
    if (p==nullptr)
        return n;
    n->succ = p; // p comes after n
    if (p->prev)
        p->prev->succ = n;
    n->prev = p->prev; // p's predecessor becomes n's predecessor
    p->prev = n; // n becomes p’s predecessor
    return n;
}
```

有了这个，我们可以这样写

```cpp
Link* norse_gods = new Link("Thor");
norse_gods = insert(norse_gods, new Link("Odin"));
norse_gods = insert(norse_gods, new Link("Freja"));
```

现在，所有与 prev 和 succ 指针进行的容易出错的操作都不见了。指针操作既繁琐又容易出错，应该隐藏在编写良好、经过充分测试的函数中。特别是，传统代码中的许多错误源于人们忘记测试指针是否为 nullptr——就像我们在 insert() 的第一个版本中（故意）做的那样。

请注意，我们使用了默认参数（§13.3.1），以避免用户在每个构造函数调用中都提及前驱和后继。

#### 15.7.1 列表操作

标准库提供了一个 list 类，我们将在 §19.3 中描述它。它隐藏了所有链接操作，但在这里我们将基于 Link 类详细阐述我们对列表的概念，以了解列表类“内部”发生了什么，并看到更多指针使用示例。

我们的 Link 类需要哪些操作才能让用户避免“指针操作”？这在某种程度上是个人喜好的问题，但这里有一组有用的操作：

- 构造函数
- insert：在元素之前插入
- add：在元素之后插入
- erase：删除元素
- find：查找具有给定值的 Link
- advance：获取第 n 个后继

我们可以像这样编写这些操作：



```cpp
Link* add(Link* p, Link* n)     // insert n after p; return n
{
    // ... much like insert() ...
}
```

```cpp
Link* erase(Link* p)     // remove 'p' from list; return p's successor
{
    if (p==nullptr)
        return nullptr;
    if (p->succ)
        p->succ->prev = p->prev;
    if (p->prev)
        p->prev->succ = p->succ;
    return p->succ;
}
```

```cpp
Link* find(Link* p, const string& s)     // find s in list; return nullptr for "not found"
{
    while (p) {
        if (p->value == s)
            return p;
        p = p->succ;
    }
    return nullptr;
}
```

```cpp
Link* advance(Link* p, int n)     // move n positions in list; return nullptr for "not found"
    // positive n moves forward, negative backward
{
    if (p==nullptr)
        return nullptr;
    while (0<n) {
        --n;
        if (p->succ)
            p = p->succ;
        return nullptr;
    }
    while (n<0) {
        ++n;
        if (p->prev)
            p = p->prev;
        return nullptr;
    }
    return p;
}
```

我们本可以将在列表之外调用 advance() 视为错误并抛出异常，但我们选择返回 nullptr，从而迫使用户处理这种可能性。为什么？主要是因为在指针使用的这个层面上，用户无论如何都必须时刻意识到 nullptr 的可能性。是的，这容易出错，所以我们尽可能使用更高级的构造（例如标准库列表；§20.6）。

#### 15.7.2 列表使用

作为一个小练习，让我们构建两个列表：

```cpp
Link* norse_gods = new Link("Thor");
norse_gods = insert(norse_gods,new Link("Odin"));
norse_gods = insert(norse_gods,new Link("Zeus"));
norse_gods = insert(norse_gods,new Link("Freja"));
```

```cpp
Link* greek_gods = new Link("Hera");
greek_gods = insert(greek_gods,new Link("Athena"));
greek_gods = insert(greek_gods,new Link("Mars"));
greek_gods = insert(greek_gods,new Link("Poseidon"));
```

"不幸的是，"我们犯了几个错误：宙斯是希腊神，而不是北欧神，而希腊战神是阿瑞斯，而不是马尔斯（马尔斯是他的拉丁/罗马名字）。我们可以修复这个问题：

```cpp
Link* p = find(greek_gods, "Mars");
if (p)
    p->value = "Ares";
```

请注意，我们对 find() 可能返回 nullptr 保持谨慎。我们认为这种情况在这里不可能发生（毕竟，我们刚刚将 Mars 插入到了 greek_gods 中），但在实际示例中，有人可能会修改这段代码。

同样，我们可以将宙斯移到他正确的神谱中：

```cpp
Link* p = find(norse_gods,"Zeus");
if (p) {
    erase(p);
    insert(greek_gods,p);
}
```

你注意到这个 bug 了吗？它相当隐蔽（除非你习惯于直接操作链接）。如果我们 erase() 的 Link 正是 norse_gods 指向的那个呢？同样，这在实际中并未发生，但为了编写优秀、易维护的代码，我们必须考虑到这种可能性：

```cpp
Link* p = find(norse_gods, "Zeus");
if (p) {
    if (p == norse_gods)
        norse_gods = p->succ;
    erase(p);
    greek_gods = insert(greek_gods,p);
}
```

顺便提一下，我们还修正了第二个错误：当我们在第一个希腊神之前插入宙斯时，需要让 greek_gods 指向宙斯的 Link。指针非常有用且灵活，但也很微妙。它们必须小心处理，并且在可能的情况下应避免使用，转而采用不易出错的替代方案。

最后，让我们打印出这些列表：

```cpp
void print_all(Link* p)
{
    cout << " {";
    while (p) {
        cout << p->value;
        if (p->succ)
            cout << ", ";
    }
    cout << " }";
}
```

```cpp
print_all(norse_gods);
cout << "\n";
print_all(greek_gods);
cout << "\n";
```

这应该输出：

```cpp
{ Freja, Odin, Thor }
{ Zeus, Poseidon, Ares, Athena, Hera }
```

### 15.8 this 指针

请注意，我们的每个列表函数都将 Link* 作为其第一个参数，并访问该对象中的数据。这类函数通常会被设计为成员函数。我们能否通过将操作设为成员来简化 Link（或链接的使用）？我们是否可以将指针设为私有，这样只有成员函数才能访问它们？我们可以：

```cpp
class Link {
public:
    string value;
    Link(const string& v, Link* p = nullptr, Link* s = nullptr)
        : value(v), prev(p), succ(s) { }
    Link* insert(Link* n);     // insert n before this object
    Link* add(Link* n);        // insert n after this object
    Link* erase();             // remove this object from list
    Link* find(const string& s); // find s in list
    const Link* find(const string& s) const; // find s in const list (see oper.const_)
    Link* advance(int n) const; // move n positions in list
    Link* next() const { return succ; }
    Link* previous() const { return prev; }

private:
    Link* prev;
    Link* succ;
};
```

这看起来很有希望。我们将不改变 Link 状态的操作定义为 const 成员函数。我们添加了（非修改性的）next() 和 previous() 函数，以便用户可以遍历链表（Link 列表）——现在禁止直接访问 succ 和 prev，这些函数是必需的。我们将 value 保留为公共成员，因为（到目前为止）我们没有理由不这样做；它只是“纯数据”。

现在，让我们尝试通过复制我们的全局 insert() 并对其进行修改来实现 Link::insert()：

```cpp
Link::insert(Link* n)     // insert n before p; return n
{
    Link* p = this;            // pointer to this object
    if (n==nullptr) return n;  // nothing to insert
    if (p==nullptr) return n;  // nothing to insert into
    if (p->succ==n) return n;
    n->succ = p;               // p comes after n
    if (p->prev)
        p->prev->succ = n;
    n->prev = p->prev;         // p's predecessor becomes n's predecessor
    p->prev = n;               // n becomes p's predecessor
    return n;
}
```

但是，我们如何获得调用 Link::insert() 的那个对象的指针呢？没有语言的帮助，我们做不到。然而，在每个成员函数中，标识符 this 是一个指针，指向调用该成员函数的对象。或者，我们可以直接使用 this 而不是 p：

```cpp
Link::insert(Link* n)     // insert n before this object; return n
{
    if (n==nullptr) return n;
    if (this==nullptr) return n;
    if (this->succ==n) return n;
    n->succ = this;            // this object comes after n
    if (this->prev)
        this->prev->succ = n;
    n->prev = this->prev;      // this object's predecessor becomes n's predecessor
    this->prev = n;            // n becomes this object's predecessor
    return n;
}
```

这有点冗长，但我们访问成员时不需要提及 this，因此可以缩写：

```cpp
Link* Link::insert(Link* n) // insert n before this object; return n
{
    if (n==nullptr) return this;
    if (this==nullptr) return n;
    n->succ = this; // this object comes after n
    if (prev)
        prev->succ = n;
    n->prev = prev; // this object's predecessor becomes n's predecessor
    prev = n; // n becomes this object's predecessor
    return n;
}
```

换句话说，每次访问成员时，我们都在隐式地使用 **this** 指针——即指向当前对象的指针。只有在需要引用整个对象时，才需要显式地提及它。

请注意，**this** 具有特定含义：它指向调用成员函数的对象。它不指向任何旧对象。编译器确保我们不会在成员函数中更改 **this** 的值。例如：

```cpp
struct S {
    // ...
    void mutate(S* p)
    {
        this = p; // error: this is immutable
        // ...
    }
};
```

#### 15.8.1 更多链接使用

在解决了实现问题后，我们可以看到现在的使用情况是怎样的：

```cpp
Link* norse_gods = new Link("Thor");
norse_gods = norse_gods->insert(new Link("Odin"));
norse_gods = norse_gods->insert(new Link("Zeus"));
norse_gods = norse_gods->insert(new Link("Freia"));
```

```cpp
Link* greek_gods = new Link("Hera");
greek_gods = greek_gods->insert(new Link("Athena"));
greek_gods = greek_gods->insert(new Link("Mars"));
greek_gods = greek_gods->insert(new Link("Poseidon"));
```

这与之前非常相似。与之前一样，我们纠正我们的“错误”。在这种情况下，战神的名字是错的，所以我们将其更改：



```
Link* p = greek_gods->find("Mars");
if (p)
    p->value = "Ares";
```

将 Zeus 移至其正确的神谱：

```
Link* p2 = norse_gods->find("Zeus");
if (p2) {
    if (p2==norse_gods)
        norse_gods = p2->next();
    p2->erase();
    greek_gods = greek_gods->insert(p2);
}
```

最后，让我们打印出这些列表：

```
void print_all(Link* p)
{
    cout << "{\n";
    while (p) {
        cout << p->value;
        if (p=p->next())
            cout << ", ";
    }
    cout << "}\n";
}
```

```
print_all(norse_gods);
cout << "\n";
```

```
print_all(greek_gods);
cout << "\n";
```

这应再次给出

{ Freja, Odin, Thor }
{ Zeus, Poseidon, Ares, Athena, Hera }

那么，你更喜欢哪个版本：insert() 等为成员函数的版本，还是它们为独立函数的版本？在这种情况下，差别不大，但请参见 §8.7.5。

这里有一点需要注意：我们仍然没有列表类，只有链接类。这迫使我们不断担心哪个指针是指向第一个元素的指针。这段 Link 代码到处都是裸 new，却看不到 delete 的踪影。我们希望你注意到了，并且这让你有点不安。我们可以做得更好——通过定义一个 List 类——但此处展示的设计非常常见，Link 示例旨在说明指针操作，而非资源管理。标准库列表在 §19.3 中介绍。一般来说，微妙的指针操作最好封装在一个类中（§12.3）。

## 练习

这个练习有两部分。第一部分锻炼/构建你对自由存储分配数组的理解，并对比数组与向量：

- [1] 使用 new 在自由存储上分配一个包含十个 int 的数组。
- [2] 将这十个 int 的值打印到 cout。
- [3] 释放该数组（使用 delete[]）。
- [4] 编写一个函数 print_array(ostream& os, int* a, int n)，将 a 的值（假设有 n 个元素）打印到 os。
- [5] 在自由存储上分配一个包含十个 int 的数组；用 100、101、102 等值对其初始化；并打印出其值。
- [6] 在自由存储上分配一个包含 11 个 int 的数组；用 100、101、102 等值对其初始化；并打印出其值。
- [7] 在自由存储上分配一个包含 20 个 int 的数组；用 100、101、102 等值对其初始化；并打印出其值。
- [8] 你记得删除这些数组了吗？（如果没有，请执行。）
- [9] 使用向量而不是数组，使用 print_vector() 而不是 print_array() 来执行 5、6 和 7。

第二部分关注指针及其与数组的关系。使用 print_array()：

- [1] 分配一个 int，将其初始化为 7，并将其地址赋给变量 p1。
- [2] 打印出 p1 的值以及它所指向的 int 的值。
- [3] 分配一个包含七个 int 的数组；将其初始化为 1、2、4、8 等；并将其地址赋给变量 p2。
- [4] 打印出 p2 的值以及它所指向的数组的值。
- [5] 声明一个名为 p3 的 int* 并用 p2 对其初始化。
- [6] 将 p1 赋给 p2。
- [7] 将 p3 赋给 p2。
- [8] 打印出 p1 和 p2 的值以及它们所指向的内容。
- [9] 释放你从自由存储分配的所有内存。
- [10] 分配一个包含十个 int 的数组；将其初始化为 1、2、4、8 等；并将其地址赋给 p1。
- [11] 分配一个包含十个 int 的数组；并将其地址赋给变量 p2。
- [12] 将 p1 所指向数组中的值复制到 p2 所指向的数组中。
- [13] 使用向量而不是数组重复 10–12。

## 复习

- [1] 为什么我们需要元素数量可变的数据结构？
- [2] 典型程序有哪四种存储方式？
- [3] 什么是自由存储？它通常还有什么别名？哪些运算符支持它？
- [4] 什么是指针？
- [5] 什么是解引用运算符，为什么我们需要它？
- [6] 什么是地址？C++ 中如何操作内存地址？
- [7] 指针拥有关于所指对象的哪些信息？它缺少哪些有用信息？
- [8] 指针可以指向什么？
- [9] 什么是泄漏？
- [10] 什么是资源？
- [11] “自由存储”的另一个术语是什么？
- [12] 我们如何初始化一个指针？
- [13] 什么是空指针？什么时候需要使用它？
- [14] 什么时候需要指针（而不是引用或命名对象）？
- [15] 什么是析构函数？什么时候需要它？
- [16] 什么时候需要虚析构函数？
- [17] 成员的析构函数是如何被调用的？
- [18] 我们如何通过指针访问类的成员？
- [19] 什么是双向链表？
- [20] 什么是 this，什么时候需要使用它？

## 术语

| 地址 | 析构函数 | nullptr | 取地址: & |
| :--- | :--- | :--- | :--- |
| 自由存储 | 指针 | 分配 | Link |
| 数组 | 列表 | 资源泄漏 | 解引用: * |
| 向量 | 容器 | 成员访问: -> | 下标: [] |
| 释放 | 内存 | this | 内存损坏 |
| delete | 内存泄漏 | 空指针 | delete[] |
| new | virtual | | |

## 习题

- [1] 在你的实现中，指针值的输出格式是什么？提示：不要阅读文档。
- [2] 一个 int 有多少字节？一个 double 呢？一个 bool 呢？除了验证你的答案外，不要使用 sizeof。
- [3] 列出指针可能被以潜在灾难性方式误用的两种方式。给出示例。
- [4] 考虑 §15.4 中的内存布局。编写一个程序，说明静态存储、栈和自由存储在内存中的布局顺序。栈向哪个方向增长：向上朝向更高地址，还是向下朝向更低地址？在自由存储上的数组中，较高索引的元素是分配在更高地址还是更低地址？
- [5] 我们尚未说明使用 new 时内存耗尽会发生什么。这称为内存耗尽。找出会发生什么。你有两个明显的选择：查找文档，或编写一个带有无限循环的程序，该程序分配内存但从不释放。两者都试试。在失败前，你大约设法分配了多少内存？
- [6] 编写一个程序，从 cin 读取字符到你在自由存储上分配的数组中。逐个字符读取，直到输入感叹号（!）。不要使用 std::string。不必担心内存耗尽。
- [7] 再做一次上一个练习，但这次读入一个 `std::string`，而不是读入你放在自由存储上的内存（`string` 知道如何为你使用自由存储）。
- [8] 栈向哪个方向增长：向上（朝向更高地址）还是向下（朝向更低地址）？自由存储最初向哪个方向增长（即，在你使用 `delete` 之前）？编写一个程序来确定答案。
- [9] 查看你对练习 6 的解决方案。输入有任何方式导致数组溢出吗；也就是说，你是否有可能输入比你分配的空间更多的字符（这是一个严重错误）？如果你尝试输入比分配的更多字符，会发生任何合理的事情吗？
- [10] 完成 §15.7 中的“众神列表”示例并运行它。
- [11] 我们为什么在 §15.8 中定义了两个版本的 `find()`？
- [12] 修改 §15.7 中的 `Link` 类，使其持有一个 `struct God` 类型的值。`struct God` 应该具有 `string` 类型的成员：name、mythology、vehicle 和 weapon。例如，`God("Zeus", "Greek", "", "lightning")` 和 `God("Odin", "Norse", "Eight-legged flying horse called Sleipner", "Spear called Gungnir")`。编写一个 `print_all()` 函数，每行列出一个神及其属性。添加一个成员函数 `add_ordered()`，将其新元素放在正确的字典序位置。使用值类型为 `God` 的 `Link`s，创建一个来自三种神话的神列表；然后将该列表中的元素（神）移动到三个字典序排列的列表中，每种神话一个。
- [13] 修改 §15.7 中的“众神列表”示例，使其不泄漏内存。
- [14] §15.7 中的“众神列表”示例能否使用单向链表编写；也就是说，我们是否可以从 `Link` 中省略 `prev` 成员？我们为什么想要这样做？对于什么样的示例，使用单向链表是合理的？仅使用单向链表重新实现该示例。
- [15] 查找（例如，在网上）`skip list` 并实现这种列表。这不是一个容易的练习。

## 后记

既然可以简单地使用 `vector`，为什么还要费心去处理指针和自由存储这种混乱的底层东西呢？嗯，一个答案是，有人必须设计和实现 `vector` 及类似的抽象，了解其工作原理通常很有用。有些编程语言回避了低级编程的问题。基本上，这类语言的程序员将涉及直接访问硬件的任务委托给 C++ 程序员（以及其他适合低级编程的语言的程序员）。然而，我们最喜欢的理由很简单：在你没有见过软件如何与硬件交互之前，你就不能真正声称理解计算机和编程。不了解指针、内存地址和其他基本低级设施的人，往往对其编程语言设施的工作原理有最奇怪的想法；这种错误的想法可能导致代码“糟糕得有趣”（即缓慢和/或不可维护）。





## 数组、指针和引用

> 买者自慎！
> – 良言相劝

本章描述数组和指针的底层概念。我们探讨指针的用途，例如数组遍历和地址运算，以及由此产生的问题。我们还介绍了广泛使用的C风格字符串；即以空字符结尾的字符数组。指针和数组是实现那些使我们免于容易出错地使用指针的类型的关键，例如vector、string、span、not_null、unique_ptr和shared_ptr。作为示例，我们展示了几种可以实现函数的方法，该函数用于确定字符序列是否表示回文。

- §16.1 数组
  - 指针运算
- §16.2 指针和引用
  - 指针和引用参数；将指针作为参数
- §16.3 C风格字符串
- §16.4 指针使用的替代方案
  - span；array；not_null
- §16.5 示例：回文
  - 使用string的回文；使用数组的回文；使用指针的回文；使用span的回文

### 16.1 数组

迄今为止，我们已将所有数组都分配在自由存储区；这是实现vector所需的。然而，我们也可以在栈和静态内存中拥有数组（§15.4）。例如：

```cpp
int ai[4]; // static array of 4 ints

void fct()
{
    char ac[8]; // on-stack array of 8 chars
}
```

C++使用常规的下标表示法[]来指示“数组”。在大多数用途中，vector<T>比T[]更适合表示类型T的元素的连续序列。“连续”意味着元素之间没有间隙。

你可能已经察觉到，我们对向量（vector）胜过数组持有一种不太隐晦的偏好。在有选择的地方请使用std::vector——在大多数场景中你都有选择。然而，数组在向量出现之前就已存在，并且大致相当于其他语言（尤其是C）所提供的内容，因此我们必须了解数组，并且要透彻了解，以便能够应对旧代码以及由那些不认识到向量优势的人编写的代码。

指向数组的指针的主要问题是，指针并不“知道”它指向多少个元素。指向数组的指针是指向数组第一个元素的指针，而不是指向某个“数组对象”。请看：

```cpp
void use(double* pd)
{
    pd[2] = 2.2;
    pd[3] = 3.3;
    pd[-2] = -2.2;
}
```

```cpp
void test()
{
    double a[3]; // a converts to a pointer to a[0] when used as an argument
    use(a);
}
```

use()“看到”的内容可以图形化表示：

| pd: | | | | | |
|---|---|---|---|---|---|
| pd[-2]: | pd[-1]: | pd[0]: | pd[1]: | pd[2]: | pd[3]: |
| -2.2 | | | | 2.2 | 3.3 |

pd是否有第三个元素pd[2]？它是否有第四个元素pd[3]？如果我们查看use(a)，我们会发现答案分别是肯定和否定。然而，编译器不知道这一点；它不会跟踪指针值。我们的代码将简单地访问内存，仿佛我们已经分配了足够的内存。它甚至会访问pd[-2]，仿佛pd所指向位置之前两个double的位置也是我们分配的一部分。

我们不知道标记为pd[-2]和pd[3]的内存位置用于什么。然而，我们确实知道它们本不打算作为pd所指向的三个double数组的一部分被使用。很可能，它们是其他对象的一部分，而我们只是在那些地方乱写了一通。这不是个好主意。事实上，这通常是个灾难性的糟糕主意：“灾难性”如同“我的程序神秘崩溃”或“我的程序输出错误”。试着大声说出来；这听起来一点也不悦耳。我们会竭尽全力避免这种情况。

越界访问通常被称为范围错误或缓冲区溢出。此类错误特别棘手，因为程序中看似无关的部分会受到影响。越界读取会给我们一个“随机”值，该值可能取决于某些完全无关的计算。越界写入可以将某个对象置于“不可能”的状态，或者简单地给它一个完全意外且错误的值。此类写入通常在发生很久后才会被发现，因此特别难以定位。更糟的是：用略有不同的输入两次运行带有越界错误的程序，可能会产生不同的结果。此类错误（“瞬态错误”）是最难找到的错误之一。

我们必须确保此类越界访问不发生。我们使用vector而不是直接使用new分配的内存的原因之一是，vector知道自己的大小，因此它（或我们）可以轻松防止越界访问。

使防止越界访问变得困难的一件事是，我们可以将一个double*赋值给另一个double*，而不管各自指向多少个对象。指针确实不知道它指向多少个对象。例如：

```cpp
double* p = new double;        // allocate a double
double* q = new double[1000];  // allocate 1000 doubles

q[700] = 7.7;                  // fine: q points to 1000 doubles
q = p;                         // let q point to the same object as p does
double d = q[700];             // bad: q points to a single double: out-of-range access!
```

在此，仅三行代码中，q[700]就指向了两个不同的内存位置，而最后一次使用是越界访问，很可能导致灾难。

![](img/6af7720f6819df1efc73b9c641320024_477_0.png)

到现在，我们希望你在问：“但为什么指针不能记住大小？”显然，我们可以设计一个正好做到这一点的“指针”——vector几乎就是这样，如果你查阅C++文献和库，你会发现许多“智能指针”来弥补底层内置指针的弱点（例如，参见§16.4.1中的span）。然而，无论我们需要触及硬件层面并理解对象如何寻址——机器地址并不“知道”它寻址什么。此外，理解指针对于理解大量现实世界的代码至关重要。

#### 16.1.1 指针运算

指针可以指向数组的一个元素。请看：

```cpp
double ad[8];
double* p = &ad[4];    // point to ad[4]; the 5th element of ad
```

现在我们有一个指向名为ad[4]的double的指针p：

![](img/6af7720f6819df1efc73b9c641320024_478_0.png)

我们可以对该指针进行下标访问和解引用：

```cpp
*p = 7;
p[2] = 6;
p[-2] = 9;
```

我们得到

![](img/6af7720f6819df1efc73b9c641320024_478_1.png)

也就是说，我们可以用正数和负数对指针进行下标访问。只要结果元素在范围内，一切就好。然而，访问所指向数组范围之外的内容是非法的（与在自由存储区分配的数组一样；参见§16.1）。通常，访问数组范围之外的内容不会被编译器检测到，并且（迟早）会导致灾难。

一旦指针指向数组，就可以使用加法和下标访问使其指向数组的另一个元素。例如：

```cpp
p += 2;    // move p 2 elements to the right
```

我们得到

![](img/6af7720f6819df1efc73b9c641320024_478_2.png)

我们也可以向后移动：

```cpp
p -= 4; // move p 4 elements to the left
```

我们得到

![](img/6af7720f6819df1efc73b9c641320024_479_0.png)

使用+、-、+=和-=来移动指针称为指针运算。显然，如果我们这样做，必须非常小心以确保结果不指向数组外的内存：

```cpp
p += 1000; // insane: p points into an array with just 8 elements
double d = *p; // illegal: probably a bad value
*p = 12.34; // illegal: probably scrambles some unknown data
```

不幸的是，并非所有涉及指针运算的糟糕错误都那么容易发现。最好的策略是简单地避免指针运算，除非是在实现没有合理替代方案的功能时。

指针运算最常见的用途是递增指针（使用++）以指向下一个元素，以及递减指针（使用--）以指向前一个元素。例如，我们可以这样打印ad的元素值：

```cpp
const int max = sizeof(ad)/sizeof(*ad); // one way to determine the number of elements of ad
for (double* p = ad; p<&ad[max]; ++p)
    cout << *p << '\n';
```

或者向后：

```cpp
for (double* p = &ad[max-1]; p>=&ad[0]; --p)
    cout << *p << '\n';
```

这种指针运算的用法并不少见。然而，我们发现最后一个（“向后”）示例相当容易出错。为什么是&ad[max-1]而不是&ad[max]？为什么是>=而不是>？这些示例同样可以（并且同样高效地）使用下标访问来完成。此类示例也可以同样好地使用对vector或span（§16.4.1）的下标访问来完成，这更容易进行范围检查。此外，许多示例可以使用范围-for（§3.6.1）而不是下标访问来完成。

查找数组中元素数量的方法（这里是sizeof(ad)/sizeof(*ad））可能看起来很奇怪，但请考虑：sizeof以存储对象所用的字节数报告大小，因此sizeof(ad)将是8·sizeof(double)，因为我们给ad赋予了八个double类型的元素。要获取元素数量（这里是8），我们必须除以元素的大小（这里是*ad）。当我们降低抽象级别时，我们的代码会变得更混乱且更容易出错，而sizeof几乎是我们能达到的最低级别。

请注意，现实世界中大多数指针运算的用法涉及作为函数参数传递的指针（如§16.1中的use示例）。在这种情况下，编译器完全不知道所指向数组中有多少个元素：你只能靠自己。这是我们尽可能避免的情况。





为什么 C++ 会有指针运算？它可能非常麻烦，而且一旦有了下标运算，就不提供任何新东西。例如：

```
double* pd = &d[0];
double d1 = (*pd-7);
double d2 = &pd[7];
if (d2 != d3)
    cout << "impossible!\n";
```

主要原因是历史性的。这些规则是在几十年前为 C 语言制定的，如果要移除它们，会破坏大量代码。部分原因是，在某些重要的底层应用（如内存管理器）中使用指针运算可以带来一些便利。

### 16.2 指针和引用

你可以把引用看作是一个自动解引用的不可变指针，或者看作是对象的另一个名称。指针和引用的区别在于：

- 对指针进行赋值会改变指针的值（而不是被指向的值）。
- 对引用进行赋值会改变被引用对象的值（而不是引用本身）。
- 初始化指针时，你使用一个指针、一个 new、一个 & 或数组的名称。
- 初始化引用时，你使用一个对象（可能是通过 * 或 [] 解引用的指针）。
- 访问指针所指向的对象时，我们使用 * 或 []（§16.1）。
- 访问引用所引用的对象时，我们只需使用引用的名称。
- 警惕空指针（§15.4.4）。
- 引用必须在初始化时引用一个对象，并且不能被改为引用另一个对象。

例如：

| 指针 | 引用 | 注释 |
| :--- | :--- | :--- |
| int x = 10; | int x = 10; | |
| int* p = &x; | int& r = x; | &x 用于获取指针 |
| p = x; | r = x; | 类型错误 |
| *p = 7; | r = 7; | 写入被指向/引用的对象 |
| p = 7; | *r = 7; | 类型错误 |
| int x2 = *p; | int x2 = r; | 读取被指向/引用对象的值 |
| int* p2 = p; | int& r2 = r; | 使 p2 指向 p 所指向的对象 |
| | | 使 r2 引用 r 所引用的对象 |
| p = nullptr; | r = "nullref"; | 不存在 nullref |
| p = &x2; | | 使 p 指向 x2 |
| | r = x2; | 将 x2 赋给 r 所引用的对象 |

请注意，r=x2 不会使引用引用 x2。初始化后，没有办法让引用引用另一个对象，这是一项宝贵的保证。相反，r=x2 将 x2 的值赋给 r 所引用的对象；也就是赋给 x。如果你需要在不同时间指向不同的东西，请使用指针。

关于何时以及如何使用指针的想法，请参见 §15.7 和 §16.5。

引用和指针都是通过使用内存地址来实现的。它们只是以不同的方式使用该地址，为你——程序员——提供略有不同的功能。

#### 16.2.1 指针和引用参数

当你想要将一个变量的值更改为由函数计算出的值时，你有三种选择。例如：

```
int incr_v(int x) { return x+1; }    // compute a new value and return it
void incr_p(int* p) { ++*p; }        // pass a pointer (dereference it and increment the result)
void incr_r(int& r) { ++r; }         // pass a reference
```

你如何选择？我们认为返回值通常会导致最明显（因此也最不容易出错）的代码；即：

```
int x = 2;
x = incr_v(x);    // copy x to incr_v(); then copy the result out and assign it
```

对于小对象（如 int），我们偏好这种风格。此外，如果一个“大对象”（如 vector）具有移动构造函数（§17.4.4），我们可以高效地将其来回传递。

在使用引用参数和使用指针参数之间如何选择？不幸的是，两种方式都有其吸引力和问题，因此答案并不十分明确。你必须根据单个函数及其可能的用途来做出决定。

如果你将指针用作函数参数，函数必须注意有人可能会用空指针（即 nullptr）来调用它。例如：

```
incr_p(nullptr);    // crash: incr_p() will try to dereference the null pointer
int* p = nullptr;
incr_p(p);          // crash: incr_p() will try to dereference the null pointer
```

这显然很糟糕。编写 incr_p() 的人可以防止这种情况：

```
void incr_p(int* p)
{
    if (p==nullptr)
        error("null pointer argument to incr_p()");
    ++*p;    // dereference the pointer and increment the object pointed to
}
```

但现在 incr_p() 突然不再像以前那样简单和有吸引力。第 4 章讨论了如何处理错误的参数。相比之下，引用的用户（如 incr_r()）有权假设引用引用了一个对象。

如果从函数语义的角度来看，“不传递任何东西”（不传递对象）是可以接受的，那么我们必须使用指针参数。但是，对于我们的递增操作来说，“不传递任何东西”是不可接受的——因此需要为 p==nullptr 抛出异常。

所以，真正的答案是：“选择取决于函数的性质”。

- 对于微小对象，优先使用按值传递。所谓“微小”，是指一个或两个内置类型的值（例如，两个 double），或一个或两个等效大小的类对象。
- 对于将“无对象”（由 nullptr 表示）作为有效参数的函数，使用指针参数（并记得检查 nullptr）。
- 否则，使用引用参数。

另请参见 §7.4.6，不要忘记按 const 引用传递。

#### 16.2.2 指针作为参数

指针作为参数很常见。例如：

```
void print_n(int* p, int n)
{
    if (p==nullptr)     // protect against nullptr
        return;

    for (int i= 0; i<n; ++i)
        cout << p[i] << ' ';
}
```

```
void user()
{
    int a[12];
    int* p = new int[10];
    // ... fill a and 'p' ...
    print_n(a,12);
    print_n(p,12);
}
```

这段代码有很多问题：冗长、魔法常量（§3.3.1）、内存泄漏（§15.4.5）和范围错误（§4.6.2）。

问题的根源在于，指针（按定义）并不知道它指向的元素数量，却被用作参数。我们建议不要将一系列元素作为 (pointer,count) 对来传递。应假设指针参数指向单个对象或为 nullptr。相反，应传递表示范围的对象，例如 span（§16.4.1）。例如：

```
void print_n(span<int> s)     // a span points to an array and “remembers” its number of elements (§16.4.1)
{
    for (int x : s)
        cout << x << ' ';
}
```

```
void user()
{
    int a[12];
    vector<int> v(10);
    // ... fill a and v ...
    print_n(a);     // prints 12 ints
    print_n(v);     // prints 10 ints
}
```

### 16.3 C 风格字符串

自 C 语言早期以来，字符串在内存中就被表示为以零结尾的字符数组，并通过指针访问（PPP2，§27.5）。例如：

```
const char* s = "Danger";
```

我们可以这样表示 s：

![](img/6af7720f6819df1efc73b9c641320024_483_0.png)

我们的字符串字面量是 C 风格字符串。请注意，字符串字面量的字符是 const 的。如果我们想更改字符，需要使用数组：

```
char s1[] = "Modifiable";
cout << "Modifiable: " << s1;    // writes "Modifiable"
```

```
s1[6] = 'e';
s1[7] = 'd';
s1[8] = 0;    // terminating zero
```

```
cout << "Modifiable: " << s1;    // writes "Modified"
```

要获取 C 风格字符串中的字符数，我们使用 strlen()：

```
cout << strlen(s);    // writes 8
```

请注意，strlen() 不计算终止符 0；它给出直到（但不包括）该 0 的字符数。这也意味着，如果你在字符串中间放置一个 0，就像我们对 s 所做的那样，我们就无法再确定为该字符串分配了多少内存。

我们的 C 风格“字符串”是指针，并具有指针语义。这意味着赋值、复制和 sizeof 适用于指针，而不是它所指向的内容。考虑：

```
string cat(const string& name, const string& addr)
{
    return name + '@' + addr;
}
```

使用 C 风格字符串而不是 std::string，这将变为：

```
char* cat2(const char* name, const char* addr)
{
    int nz = strlen(name);
    int sz = nz+strlen(addr)+2;    // +2 for '@' and the terminating zero
    char* res = (char*) malloc(sz);    // using the old allocation function
    strcpy(res,name);    // copy from 'name' to 'res' until a zero is seen
    res[nz+1] = '@';
}



```cpp
strcpy(res+2,addr);
return res;
```

C 和 C++ 标准库函数 `malloc()` 在自由存储区上分配内存；由 `malloc()` 分配的内存必须使用 `free()` 归还给自由存储区管理器。你常在 C 风格代码中看到这种做法，而非 `new/delete`——`string`、`new` 和 `delete` 都不是 C 的一部分。C 和 C++ 标准库函数 `strcpy()` 将其第二个参数所指向的字符复制到其第一个参数所指向的位置，直到遇到空终止符。空终止符也会被复制。

这类代码冗长且易出错。它使用了混乱的指针运算，而且谁来释放 `cat2()` 返回的内存呢？我们强烈建议使用 `std::string` 或类似的高级字符串，而非 C 风格字符串。作为代码的读者或维护者，你宁愿看到 `cat()` 还是 `cat2()`？

谁会设计出像 C 风格字符串这样的东西呢？当 C 风格字符串被发明时，计算机的内存按几十千字节计算，或者——如果你运气好——几百千字节。我记得当我拿到一台拥有整整一兆字节内存的计算机时，我欣喜若狂！C 风格字符串在当时编写的那类程序中，在时间和空间上都接近最优。原因在于，它们不会计算或存储你可能不需要的任何信息。此外，C 风格字符串的早期用户远比当今的平均程序员要优秀得多。他们根本不会犯大多数显而易见的编程错误。

如今谁还会写这样的代码呢？嗯，有很多 C 程序员没有替代方案，并且常常将他们的习惯带到 C++ 中。此外，许多程序员相信他们可以在不出错的情况下编写最优代码。他们几乎总是错的。

老实说，C 风格字符串有许多特性，对于不熟悉它的人来说可能会感到惊讶。C 风格字符串确实就是指针。例如，`=` 赋值的是指针，而不是它们所指向的值。

你已经被警告过！如果有选择，请优先使用 `std::string`。如果你没有这个选择，请查找更多教程信息和文档（例如，[cppref]）。

### 16.4 指针使用的替代方案

指针几乎可以用于任何事情。这就是为什么我们尽量避免使用它们：查看指针密集的代码时，我们无法可靠地确定程序员的意图。这使得许多指针的用法容易出错。请考虑替代方案：

- 保存一组值时，使用标准库容器，例如 vector、set（§20.5）、map（§20.2）、unordered_map（§20.3）或 array（§16.4.2）
- 保存字符串时，使用标准库 string（§2.4、§9.10.3 PPP2、§23.2）。
- 指向你拥有（即必须 delete）的对象时，使用标准库 unique_ptr（§18.5.2）或 shared_ptr（§18.5.3）。
- 指向你不拥有的连续元素序列时，使用标准库 span（§16.4.1）。
- 为系统性地避免解引用空指针，使用 not_null（§16.4.3）

通常，标准库组件有替代方案，但请将标准库作为你的默认选择。

#### 16.4.1 Span

指针的大多数用途涉及跟踪指针所指向的元素数量。与所有权无关的大多数问题都源于元素数量错误。因此，我们采用显而易见的补救措施：一种跟踪其元素数量的“指针”。该类型称为 span。例如：

```
int arr[8];
span sp(arr); // a span<int> that points to 8 ints
```

或者以图形方式：

![](img/6af7720f6819df1efc73b9c641320024_485_0.png)

在这里，sp 的定义中未提及元素类型或元素数量，这些是从 arr 的定义中推导出来的。我们并不总是拥有这些信息，也不总是想要整个数组。那么，我们必须显式指定：

```
const int max = 1024;
int buf[max];
span<int> sp(buf,max/2); // first half of buf
```

使用 span，我们可以获得范围检查和基于范围的 for 循环：

```
void test(span<int> s)
{
    cout << "size: " << s.size() << "\n";
    for (int x : s)
        cout << x << "\n";
    try {
        int y = s[s.size()];
    }
    catch (...) {
        cout << "we have range checking\n";
        return;
    }
    cout << "no range checking! Boo Hoo\n";
    terminate(); // exit the program
}
```

不幸的是，std::span 不保证进行范围检查，尽管 PPP_support 中的版本会进行范围检查。

#### 16.4.2 array

内置数组在稍有触动时就会转换为指针。生成的指针缺少大小信息，并可能与需要被 delete 的指针混淆。然而，标准库提供了一种不隐式生成指针的 array 类型。例如：

```
std::array<int,8> arr {0,1,2,3,4,5,6,7};
int* p = arr; // error (and that's good)
```

| arr: | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|

与 vector 和 string 不同，array 不是指向其他位置分配的元素的句柄：

无论好坏，与内置数组一样，array 是一种比 vector 更简单、更不灵活的类型。它的大小不存储在内存中，而是由类型系统记住。除非你使用 new 创建数组，否则数组不会使用自由存储区。相反，数组仅使用你创建它时所用的那种内存（例如，栈或静态内存），这可能很重要。

不幸的是，数组的元素数量永远不会被推导，因此必须显式说明。另一方面，如果元素多于初始化器，其余部分将被默认初始化。

```
std::array<string,4> as { "Hello", "", "World" }; // as[3] is the empty string
```

#### 16.4.3 not_null

考虑 strlen() 的一个可能实现：

```
int strlen(const char* p)
{
    if (p == nullptr)
        return 0;
    int n = 0;
    while (*p++)
        ++n;
    return n;
}
```

检查 nullptr 是否必要？如果没有它，strlen(p)（其中 p 是空指针）很可能会导致崩溃；如果有，它会给出错误的结果。如果有它，它应该给出结果吗？也就是说，我们是否应该假装 nullptr 所指向的（想象中的）字符串有零个元素？或者给出一个错误（例如，抛出异常）会更好？

> 试试看
> 查找 std::strlen() 的定义以了解标准的要求。然后，尝试
> char * p = nullptr; size_t x = strlen(p); 以查看你的实现会做什么。

每当我们使用指针时，关于如何处理 nullptr 的问题立即浮出水面。nullptr 有定义好的含义吗？这是一个 bug 吗？如果是 bug，谁负责捕获它？调用者还是被调用者？文档或注释可能会给出答案，但我们并不总是阅读手册。PPP_support 提供了一个简单的解决方案：一种检查其参数是否为 nullptr 的类型，如果是，则抛出 not_null_error。经过该检查后，not_null 的行为就像指针一样。如果 strlen() 不允许 nullptr，我们本可以这样定义它：

```
int strlen(not_null<const char*> p)
{
    int n = 0;
    while (*p++)
        ++n;
    return n;
}
```

如果 strlen() 不是这样定义的——而且作为 1970 年代的 C 函数，它确实不是——实现者必须决定是信任调用者，还是防范 nullptr 参数的可能性。此外，每个用户都必须决定是否确保传给 strlen 的任何参数都不是 nullptr。这就是低抽象级别下的生活。理想情况下，我们通过使用更高级的类型（如 vector 和 string）来避免此类两难困境。在不可能的情况下，对来自你不控制的代码的指针参数使用 not_null。

### 16.5 示例：回文

技术示例就这些！让我们来尝试一个小谜题。回文是指从两端拼写起来相同的单词。例如，anna、pepet 和 malayalam 是回文，而 ida 和 homestick 不是。判断一个单词是否为回文有两种基本方法：

- 将字母按逆序复制一份，并将该副本与原件进行比较。
- 检查第一个字母是否与最后一个相同，然后检查第二个字母是否与倒数第二个相同，继续下去，直到到达中间。

在这里，我们将采用第二种方法。根据我们如何表示单词以及如何跟踪比较字符的进度，有很多种方式在代码中表达这个想法。我们将编写一个小程序，以几种不同的方式测试单词是否为回文，只是为了看看不同的语言特性如何影响代码的外观和工作方式。

#### 16.5.1 使用 string 的回文

首先，我们尝试一个使用标准库 string 和 int 索引的版本，以跟踪比较的进度：

```
bool is_palindrome(const string& s)
{
    int first = 0;        // index of first letter
    int last = s.length()-1;  // index of last letter
    while (first < last) {
        if (s[first]!=s[last]) // we haven't reached the middle
            return false;
        ++first;        // move forward
        --last;         // move backward
    }
    return true;
}
```



如果我们到达中间而未发现差异，则返回 true。我们建议你查看这段代码，以确保当字符串中没有字母、只有一个字母、字母数为偶数以及字母数为奇数时，代码都是正确的。当然，我们不应仅依赖逻辑来验证代码的正确性，还应该进行测试。我们可以这样测试 is_palindrome()：

```
int main()
{
    for (string s; cin>>s; ) {
        cout << s << " is ";
        if (!is_palindrome(s))
            cout << "not ";
        cout << " a palindrome\n";
    }
}
```

基本上，我们之所以使用 string，是因为“字符串适合处理单词。”将以空白符分隔的单词读入 string 非常简单，而且 string 知道自己的大小。如果我们想要使用包含空白符的字符串来测试 is_palindrome()，本可以使用 getline() 读取（11.5 节）。那样的话，ah ha 和 as df fd sa 都会被判定为回文。

#### 16.5.2 使用数组的回文

如果没有 string（或 vector），不得不使用数组来存储字符，该怎么办？让我们来看看：

```
bool is_palindrome(const char s[], int n)
// s points to the first char of an array of n characters
{
    int first = 0;        // index of first letter
    int last = n-1;       // index of last letter
    while (first < last) { // we haven't reached the middle
        if (s[first]!=s[last])
            return false; // move forward
        ++first;          // move backward
        --last;
    }
    return true;
}
```

要测试 is_palindrome()，我们首先需要将字符读入数组。一种安全的做法（即不会导致数组溢出的风险）如下：

```
istream& read_word(istream& is, char* buffer, int max)
// read at most max-1 characters from is into buffer
{
    is.width(max);        // read at most max-1 characters in the next >>
    is >> buffer;         // read whitespace-terminated word and add zero after the last character read
    return is;
}
```

适当设置 istream 的 width 可以防止下一次 >> 操作时发生缓冲区溢出。不幸的是，这也意味着我们不知道读取是因遇到空白符而结束，还是因为缓冲区已满（因此需要读取更多字符）。此外，谁还记得输入时 width() 行为的细节呢？标准库的 string 和 vector 作为输入缓冲区要好得多，因为它们可以根据输入量自动扩展。需要那个终止字符 0，是因为许多流行的字符数组操作（C 风格字符串）都假设存在终止零。使用 read_word() 我们可以编写

```
int main()
{
    constexpr int max = 128;
    for (char s[max]; read_word(cin,s,max); ) {
        cout << s << " ";
        if (!is_palindrome(s,strlen(s)))
            cout << "not";
        cout << " is a palindrome\n";
    }
}
```

strlen(s) 调用返回 read_word() 调用后数组中的字符数，而 cout<<s 输出数组中直到终止字符 0 之前的字符。

我们认为这种“数组方案”比“字符串方案”要混乱得多，如果试图认真处理长字符串的可能性，情况会更糟。参见练习 10。

#### 16.5.3 使用指针的回文

与其使用索引来标识字符，不如使用指针：

```
bool is_palindrome(const char* first, const char* last)
// first points to the first char, last to the last letter
{
    while (first < last) { // we haven’t reached the middle
        if (*first != *last)
            return false;
        ++first; // move forward
        --last; // move backward
    }
    return true;
}
```

这可以说是迄今为止最简洁的 is_palindrome()，但其简洁是通过将确定范围的任务推给其使用者来实现的：

```
int main()
{
    const int max = 128;
    for (char s[max]; read_word(cin,s,max); ) {
        cout << s << " is";
if (!(is_palindrome(&s[0],&s[strlen(s)-1])))
    cout << " not";
    cout << " a palindrome\n";
}
```

只是为了好玩，我们这样重写 is_palindrome()：

```
bool is_palindrome(const char* first, const char* last)
    // If first points to the first letter, last to the last letter
{
    if (first==last)
        return (first==last) ? is_palindrome(first+1,last-1) : false;
    return true;
}
```

当我们重新表述回文的定义时，这段代码就显而易见了：如果一个单词的首尾字符相同，并且去掉首尾字符后得到的子串也是回文，那么这个单词就是回文。

#### 16.5.4 使用 span 的回文

基本上，span 只是使用数组或指针的一种不同的、通常更好的替代方案。例如：

```
bool is_palindrome(span<char> s)
{
    return (s.size()) ? is_palindrome(s.data(),s.data()+s.size()) : true; // implemented using pointers
}
```

与所有标准库类型一样，span 拥有的有用成员函数多到本书无法一一介绍。这里，我们使用了返回 span 首元素指针的 data()。空 span 没有首元素，因此我们首先检查了 s 的大小。

这个 is_palindrome() 是如何将一种风格映射到另一种风格的示例，这里是从使用 span 的现代风格映射到使用指针的旧风格。在大型的多年项目中，随着设施和时尚的演变，同时存在多种风格并不罕见。我们也可以进行反向映射：

```
bool is_palindrome(const char* first, const char* last)
{
    return is_palindrome(span<char>{first,last-first}); // implemented using span
}
```

不幸的是，没有简单可靠的运行时测试来验证指针对 first 和 last 是否合理，因此通常最好始终使用 span：

```
bool is_palindrome(span<char> s)
{
    if (s.size()<2)
        return true;
    return (s.front()==s.back()) ? is_palindrome(span<char>{s.data()+1,s.size()-2}) : false;
}
```

## 练习

本章有两个练习：一个用于练习数组，另一个用于以大致相同的方式练习 vector。两个都要做，并比较每个所需的精力。

### 数组练习：

- [1] 定义一个全局 int 数组 ga，包含十个 int，初始化为 1、2、4、8、16 等等。
- [2] 定义一个函数 f()，接受一个 int 数组参数和一个表示数组元素个数的 int 参数。
- [3] 在 f() 中：
  - 定义一个局部 int 数组 la，包含十个 int。
  - 将 ga 的值复制到 la。
  - 打印 la 的元素。
  - 定义一个指向 int 的指针 p，并用与参数数组具有相同元素个数的在自由存储区上分配的数组对其进行初始化。
  - 将参数数组的值复制到自由存储区数组。
  - 打印自由存储区数组的元素。
  - 释放自由存储区数组。
- [4] 在 main() 中：
  - 以 ga 作为参数调用 f()。
  - 定义一个包含十个元素的数组 aa，并用前十个阶乘值对其初始化（1、2*1、3*2*1、4*3*2*1 等等）。
  - 以 aa 作为参数调用 f()。

### 标准库 vector 练习：

- [1] 定义一个全局 vector<int> gv；用十个 int 对其初始化。1、2、4、8、16 等等。
- [2] 定义一个接受 vector<int> 参数的函数 f()。
- [3] 在 f() 中：
  - 定义一个与参数 vector 具有相同元素个数的局部 vector<int> lv。
  - 将 gv 的值复制到 lv。
  - 打印 lv 的元素。
  - 定义一个局部 vector<int> lv2；将其初始化为参数 vector 的副本。
  - 打印 lv2 的元素。
- [4] 在 main() 中：
  - 以 gv 作为参数调用 f()。
  - 定义一个 vector<int> vv，并用前十个阶乘值对其初始化（1、2*1、3*2*1、4*3*2*1 等等）。
  - 以 vv 作为参数调用 f()。

### 复习

- [1] “买者自负！”是什么意思？
- [2] 什么是数组？
- [3] 如何复制数组？
- [4] 如何初始化数组？
- [5] 什么时候应该优先使用指针参数而不是引用参数？为什么？





- [6] 什么时候应该优先选择 span 而不是指针？为什么？
- [7] std::array 与内置数组有何不同？
- [8] 范围检查有什么好处？
- [9] 进行范围检查需要哪些信息？
- [10] not_null 有什么好处？
- [11] 什么是 C 风格字符串？
- [12] 什么是回文？

## Terms

| 数组 | 指针 | 回文 | 指针运算 |
|---|---|---|---|
| span | 数组 | 非空 | C 风格字符串 |
| * | & | -> | 下标运算 |
| [] | strlen() | 范围错误 | 空指针解引用 |

## Exercises

- [1] 编写一个函数，`void to_lower(char* s)`，将 C 风格字符串 s 中所有大写字符替换为其小写等价字符。例如，Hello World 变成 hello, world!。不要使用任何标准库函数。C 风格字符串是一个以零结尾的字符数组，所以如果你找到值为 0 的 char，就说明到达了末尾。
- [2] 编写一个函数，`char* str_dup(const char*)`，将 C 风格字符串复制到它在自由存储区分配的内存中。不要使用任何标准库函数。
- [3] 编写一个函数，`char* find_x(const char* s, const char* x)`，查找 C 风格字符串 x 在 s 中首次出现的位置。
- [4] 编写一个函数，`int strcmp(const char* s1, const char* s2)`，比较 C 风格字符串。如果 s1 在字典序上位于 s2 之前，则返回负数；如果 s1 等于 s2，则返回零；如果 s1 在字典序上位于 s2 之后，则返回正数。不要使用任何标准库函数。不要使用下标运算；改用解引用运算符 + 代替。
- [5] 考虑如果你将 str_dup()、find_x() 和 strcmp() 的指针参数传入一个不是 C 风格字符串的指针会发生什么。试试看！首先想办法得到一个不指向以零结尾的字符数组的 char*，然后使用它（在真实的非实验代码中永远不要这样做；它可能会造成混乱）。尝试使用自由存储分配和栈分配的“假 C 风格字符串”。如果结果看起来仍然合理，关闭调试模式。重新设计并重新实现这三个函数，使它们接受另一个参数，指定参数字符串中允许的最大元素数量。然后，用正确的 C 风格字符串和“坏”字符串测试这些函数。
- [6] 看看如果你将标准库函数 strlen() 的指针参数传入一个不是 C 风格字符串的指针会发生什么。
- [7] 编写一个函数，`string cat_dot(const char* s1, const char* s2)`，用点连接两个字符串。例如，cat_dot("Niels", "Bohr") 将返回一个包含 Niels.Bohr 的 string。

- [8] 编写一个版本的 cat_dot()，接受 const string& 参数。

- [9] 修改前两个练习中的 cat_dot()，使其接受一个作为分隔符（而不是点）的 string 作为其第三个参数。

- [10] 编写前几个练习中 cat_dot() 的版本，接受 C 风格字符串作为参数，并返回一个自由存储分配的 C 风格字符串作为结果。在实现中不要使用标准库函数或类型。用多个标准测试这些函数。确保使用 delete 释放所有从自由存储区（使用 new）分配的内存。将本练习所需的工作量与练习 5 和 6 所需的工作量进行比较。

- [11] 重写 §16.5（回文）中的所有函数，采用制作字符串的副本并反向，然后比较的方法；例如，取 "home"，生成 "emoh"，比较这两个字符串以发现它们不同，因此 "home" 不是回文。

- [12] 查看 §16.5.2 中回文问题的“数组解决方案”。修复它以处理长字符串：(a) 如果输入字符串太长则报告，(b) 允许任意长度的字符串。评论两个版本的复杂度。

- [13] 实现一个版本的游戏“猎食沃帕斯（Hunt the Wumpus）”。“猎食沃帕斯”（或简称“Wump”）是一个简单的（非图形）计算机游戏，最初由 Gregory Yob 发明。基本前提是，一只相当臭的怪物住在一个由相连房间组成的黑暗洞穴中。你的任务是使用弓箭杀死沃帕斯。除了沃帕斯，洞穴还有两种危险：无底坑和巨型蝙蝠。如果你进入一个有无底坑的房间，游戏对你来说就结束了。如果你进入一个有蝙蝠的房间，蝙蝠会抓起你并把你扔到另一个房间。如果你进入有沃帕斯的房间，或者他进入你的房间，他会吃掉你。当你进入一个房间时，你会被告知附近是否有危险：
  - "I smell the wumpus"：它在一个相邻房间。
  - "I feel a breeze"：一个相邻房间是无底坑。
  - "I hear a bat"：一只巨型蝙蝠在一个相邻房间。

为了方便起见，房间都有编号。每个房间通过隧道与另外三个房间相连。进入房间时，你会被告知类似 "You are in room 12; there are tunnels to rooms 1, 13, and 4; move or shoot?" 的内容。可能的回答是 m13（“移动到房间 13”）和 s13–4–3（“通过房间 13、4 和 3 射箭”）。箭的射程是三个房间。游戏开始时，你有五支箭。射击的麻烦在于它会唤醒沃帕斯，他会移动到他所在房间的相邻房间——那可能是你的房间。

这个练习可能最棘手的部分是通过选择哪些房间与哪些其他房间相连来构建洞穴。你可能想要使用随机数生成器（例如，PPP_support 中的 randint()）来使程序的不同运行使用不同的洞穴，并移动蝙蝠和沃帕斯。提示：确保有一种方法可以输出洞穴状态的调试信息。

## Postscript

指针和数组在 C 代码和旧式 C++ 代码中无处不在。例如，字符串字面量是 C 风格字符串。因此，我们必须理解它们的用法，并学习如何避免误用。标准库的 span、array 和 not_null 解决了许多与范围错误相关的问题，并且可以在无法始终一致地使用高级类型（如 vector）的地方使用。

This page intentionally left blank

## Essential Operations

> When someone says
> I want a programming language in which
> I need only say what I wish done,
> give him a lollipop.
> – Alan Perlis

本章描述了如何通过下标运算复制和访问 vector。为此，我们讨论一般情况下的复制，并介绍每种类型都必须考虑的基本操作：构造、默认构造、复制、移动和析构。像许多类型一样，vector 提供比较操作，因此我们展示如何提供 == 和 < 等操作。最后，我们探讨了改变 vector 大小的问题：为什么以及如何？

- §17.1 Introduction
- §17.2 Access to elements
- §17.3 List initialization
- §17.4 Copying and moving
  - Copy constructors; Copy assignments; Copy terminology; Moving
- §17.5 Essential operations
  - Explicit constructors; Debugging constructors and destructors
- §17.6 Other useful operations
  - Comparison operators; Related operators
- §17.7 Remaining Vector problems
- §17.8 Changing size
  - Representation; reserve() and capacity(); resize(); push_back(); Assignment
- §17.9 Our Vector so far

### 17.1 Introduction

要让飞机起飞，它必须沿着跑道加速，直到速度足够快“跳”入空中。当飞机在跑道上笨重地行驶时，它只不过是一辆特别笨重且难以操控的卡车。一旦进入空中，它就会翱翔，成为一种完全不同、优雅且高效的交通工具。它回归了其真正的本质。

在本章中，我们正处于“奔跑”的过程中，以收集足够的编程语言特性和技术，从而摆脱普通计算机内存的限制和困难。我们希望达到能够使用基于逻辑需求提供所需精确属性的类型进行编程的地步。为了“到达那里”，我们必须克服与直接访问裸机相关的许多基本限制，例如：

- 内存中的对象具有固定大小。
- 内存中的对象位于一个特定位置。
- 计算机仅对这些对象提供少数基本操作（例如复制一个字、将两个字的值相加等）。

基本上，这些是 C++ 内置类型和操作的限制（通过 C 继承自硬件；参见 PPP2 §22.5.2 和 PPP2.Ch27）。在第 15 章中，我们看到了 Vector 类型的开端，它控制对其元素的所有访问，并从用户的角度（而非硬件的角度）提供看起来“自然”的操作。

本章关注复制的概念。这是一个重要但相当技术性的问题：复制一个非平凡对象意味着什么？复制操作后，副本在多大程度上是独立的？有哪些复制操作？我们如何指定它们？它们与其他基本操作（如初始化和清理）有何关系？

请注意，vector 的细节特定于 vector 以及 C++ 从较低级别构建新的高级类型的方式。然而，每种语言中的每个“高级”类型（string、vector、list、map 等）都是以某种方式从相同的机器原语构建的，并反映了对这里描述的基本问题的各种解决方案。

### 17.2 Access to elements

与第 15 章结束时的 Vector 相比，它仍然远远不如 std::vector 完善。特别是，它缺乏一种优雅的方式来访问其元素。它只有 get() 和 set() 函数一对。与通常的下标表示法相比，使用 get() 和 set() 访问元素的代码相当丑陋：

```
Vector v(3);
v.set(0,1);
v.set(1,2);
v.set(2,3);
int x = v.get(2);
```

我们可以做得更好。获得通常的 v[i] 表示法的方法是定义一个名为 operator[] 的成员函数。这是我们第一次（天真的）尝试：



```cpp
class Vector {
  int sz;          // the size
  double* elem;    // a pointer to the elements
public:
  // ...
  double operator[](int n) { return elem[n]; }  // return element
};
```

这看起来不错，尤其是看起来很简单，但不幸的是它太简单了。让下标运算符（operator[]()）返回一个值可以实现元素的读取，但不能实现写入：

```cpp
Vector v(10);
double x = v[2];   // fine
v[3] = x;          // error: v[3] is not an lvalue (§3.3)
```

在这里，v[3] 被解释为对 v.operator[](3) 的调用，该调用返回 v 的第 3 个元素的值。对于这个过于天真的 Vector，v[3] 是一个浮点值，而不是一个浮点变量。

> 试试这个
> 
> 制作一个足够完整以供编译的此 Vector 版本，并查看编译器对 v[3]=x; 产生的错误消息。

我们的下一次尝试是让 operator[]() 返回指向相应元素的指针：

```cpp
class Vector {
  // ...
  double* operator[](int n) { return &elem[n]; }  // return pointer
};
```

有了这个定义，我们可以写

```cpp
Vector v(10);
for (int i=0; i<v.size(); ++i) {
  *v[i] = i;       // works, but still too ugly
  cout << *v[i];
}
```

在这里，v[i] 被解释为对 v.operator[](i) 的调用，该调用返回指向 v 的第 i 个元素的指针。问题是我们必须写 * 来解引用该指针以访问元素。这几乎和不得不编写 set() 和 get() 一样糟糕。从下标运算符返回引用解决了这个问题：

```cpp
class Vector {
  // ...
  double& operator[](int n) { return elem[n]; }   // return a reference
  const double& operator[](int n) const { return elem[n]; }  // return a const& for a const (§8.7.4)
};
```

引用不仅仅用于函数参数。

现在我们可以写

```cpp
Vector v(10);
for (int i=0; i<v.size(); ++i) { // works!
    v[i] = i; // v[i] returns a reference element i
    cout << v[i];
}
```

我们已经实现了常规记法：`v[i]` 被解释为对 `v.operator[](i)` 的调用，并且该调用返回对 v 的第 i 个元素的引用。

由于向量通常通过 `const` 引用传递，`operator[]()` 的 `const` 版本是必不可少的补充。该版本可以返回一个普通的 `double`，而不是 `double&`。

### 17.3 列表初始化

再次考虑我们的 Vector：

```cpp
class Vector {
    int sz; // the size
    double* elem; // a pointer to the elements
public:
    Vector(int s):sz{s}, elem{new double[s]} { ... } // constructor: allocates memory
    ~Vector() { delete[] elem; } // destructor: deallocates memory
    ...
}
```

这没问题，但我们希望用一组值来初始化 Vector。例如：

```cpp
Vector v1 = {1.2, 7.89, 12.34};
```

仅设置大小然后赋予所需的值既繁琐又容易出错：

```cpp
Vector v2(2); // tedious and error-prone
v2[0] = 1.2;
v2[1] = 7.89;
v2[2] = 12.34; // Ouch! range error
```

那么，我们如何编写一个接受初始化列表作为参数的构造函数呢？类型 T 的元素 { } 分隔列表以标准库类型 `initializer_list<T>` 的对象形式呈现给程序员，即 T 的列表。其第一个元素由 `begin()` 标识，列表末尾由 `end()` 标识，因此我们可以写：

```cpp
class Vector {
    int sz; // the size
    double* elem; // a pointer to the elements
public:
    Vector(int s) // constructor (s is the element count)
        :sz{s}, elem{new double[s]} // uninitialized memory for elements
    {
        for (int i = 0; i<sz; ++i)
            elem[i] = 0.0; // initialize to a default value
    }

    Vector(initializer_list<double> lst)     // initializer-list constructor
        :sz(lst.end()-lst.begin()),          // uninitialized memory for elements
         elem(new double[sz]) {              // initialize using std::copy()
        copy(lst.begin(),lst.end(),elem);
    }
    ...
};
```

我们使用了标准库 copy 算法。它将由其前两个参数标识的元素序列（这里是 initializer_list 的 begin() 和 end()）复制到由其第三个参数标识的内存（这里是 elem）中。这种代码风格在标准库中非常普遍，并在 §17.6 中简要描述，在第 19 章和第 21 章中详细描述。

成员初始化器必须按照成员本身的顺序出现。这意味着我们可以将一个成员用作后续成员初始化器的一部分（这里，就像我们对 sz 所做的那样）。

```cpp
Vector v1 = {1,2,3};     // three elements 1.0, 2.0, 3.0
Vector v2(3);            // three elements each with the (default) value 0.0
```

请注意我们如何使用 ( ) 表示元素计数，使用 { } 表示元素列表。我们需要一种记法来区分它们。例如：

```cpp
Vector v1(3);     // one element with the value 3.0
Vector v2{3};     // three elements each with the (default) value 0.0
```

这并不十分优雅，但它是有效的。如果有选择，编译器将把 { } 列表中的值解释为元素值，并将其作为 initializer_list 的元素传递给初始化列表构造函数。

在大多数情况下——包括本书中将遇到的所有情况——{ } 初始化列表前面的 = 是可选的，因此我们可以写

```cpp
Vector v11 = {1,2,3};     // three elements 1.0, 2.0, 3.0
Vector v12 {1,2,3};       // three elements 1.0, 2.0, 3.0
```

区别纯粹是一种风格问题。

请注意，我们按值传递 initializer_list<double>。这是故意为之，并且由语言规则要求：initializer_list 只是指向“其他地方”分配的元素的句柄。

当然，当我们可以用列表初始化 Vector 时，我们期望能够将列表赋值给 Vector。例如：

```cpp
v1 = {7,8,9,0};
```

为此，我们定义 Vector::operator=(initializer_list<double>)。

### 17.4 复制和移动

再次考虑我们不完整的 Vector：

```cpp
class Vector {
    int sz;             // the size
    double* elem;       // a pointer to the elements
public:
    Vector(int s):sz(s), elem(new double[s]){ /* ... */ }  // constructor: allocates memory
    ~Vector() { delete[] elem; }     // destructor: deallocates memory
    // ...
};
```

让我们尝试复制其中一个向量：

```cpp
void f(int n)
{
    Vector v(3);        // define a vector of 3 elements
    v[2] = 2.2;
    Vector v2 = v;      // what happens here?
    // ...
}
```

理想情况下，v2 成为 v 的副本（即，= 进行复制），也就是说，v2.size()==v.size() 且对于范围 [0:v.size()) 中的所有 i，v2[i]==v[i]。此外，在 f() 退出时，所有内存都将返回到自由存储区。标准库向量当然就是这样做的，但对于我们仍然过于简单的 Vector 来说，情况并非如此。如果你运气好，编译器会警告你。

我们的任务是改进我们的 Vector，使其能够正确处理此类示例，但首先让我们弄清楚当前版本实际上做了什么。它到底做错了什么？怎么做的？为什么？一旦我们知道，我们可能就能修复这些问题。更重要的是，当我们在其他上下文中看到类似问题时，我们有机会识别并避免它们。

类的默认复制含义是“复制所有数据成员”。这通常很有意义。例如，我们通过复制坐标来复制一个 Point。但对于指针成员，仅仅复制成员会引起问题。特别是，对于我们示例中的 Vectors，这意味着复制后，我们有 v.sz==v2.sz 和 v.elem==v2.elem，因此我们的向量看起来像这样：

![](img/6af7720f6819df1efc73b9c641320024_500_0.png)

也就是说，v2 没有 v 元素的副本；它共享 v 的元素。我们可以写

```cpp
v[1] = 99;      // modify v
v2[0] = 88;     // modify v2
cout << v[1] << " " << v2[1];
```

结果将输出 88 99。这不是我们想要的。如果 v 和 v2 之间没有“隐藏”的连接，我们将得到输出 0 0，因为我们从未写入 v[0] 或 v2[1]。你可能会说我们得到的行为是“有趣的”、“巧妙的”或“有时”



有用”，但这并非我们本意，也不是标准库 vector 提供的行为。另外，从 f() 返回时会发生一场彻头彻尾的灾难。接着，v 和 v2 的析构函数会被隐式调用：v 的析构函数使用

```
delete[] elem;
```

释放元素所占用的存储，v2 的析构函数也是如此。由于 elem 在 v 和 v2 中都指向同一内存位置，该内存将被释放两次，很可能导致灾难性后果。

#### 17.4.1 拷贝构造函数

那么，我们该怎么办？我们采取显而易见的做法：提供一个拷贝元素的拷贝操作，并确保在用另一个 Vector 初始化一个 Vector 时调用该拷贝操作。

类对象的初始化由构造函数完成。因此，我们需要一个执行拷贝的构造函数。不出所料，这样的构造函数称为拷贝构造函数。它被定义为接受一个引用作为参数，指向要从中拷贝的对象。因此，对于类 Vector 我们需要：

```
Vector(const Vector&); // copy a Vector
```

当我们尝试用另一个 Vector 初始化一个 Vector 时，将调用该构造函数。我们按引用传递，因为我们（显然）不希望拷贝定义拷贝的构造函数的参数。我们按 const 引用传递，因为我们不想修改参数（§7.4.4）。因此，我们将 Vector 细化如下：

```
class Vector {
    int sz;
    double* elem;
public:
    Vector(const Vector&); // copy constructor: define copy
    // ...
};
```

拷贝构造函数在从参数 Vector 复制元素值之前，设置元素数量（sz）并为元素分配内存（初始化 elem）：

```
Vector::Vector(const Vector& arg) // allocate elements, then initialize them by copying
    :sz(arg.sz), elem(new double[arg.sz])
{
    copy(arg.elem,arg.elem+sz,elem); // copy elements [0:sz) from arg.elem into elem
}
```

有了这个拷贝构造函数，再来看看我们的示例：

```
Vector v2 = v;
```

这个定义将以 v 为参数调用 Vector 的拷贝构造函数来初始化 v2。再次给定一个包含三个元素的 Vector，我们现在得到

![](img/6af7720f6819df1efc73b9c641320024_502_0.png)

鉴于此，析构函数可以正确处理。每组元素都被正确释放。显然，现在两个 Vector 是独立的，因此我们可以更改 v 中元素的值而不影响 v2，反之亦然。例如：

```
v[1] = 99;        // modify v
v2[0] = 88;       // modify v2
cout << v[1] << ' ' << v2[1];
```

这将输出 0 0。

#### 17.4.2 拷贝赋值

我们处理了拷贝构造（初始化），但也可以通过赋值来拷贝 Vector。与拷贝初始化一样，拷贝赋值的默认含义是成员逐个拷贝，因此，对于目前定义的 Vector，赋值会导致双重删除（与 §17.4 中拷贝构造函数所示完全相同）加上内存泄漏。例如：

```
void f2(int n)
{
    Vector v(n);    // define a vector
    v[2] = 2.2;
    Vector v2(4);
    Vector v = v2;  // assignment: what happens here?
    // ...
}
```

我们希望 v2 是 v 的副本（标准库 vector 也是如此），但由于我们没有说明我们的 Vector 的赋值含义，因此使用了默认赋值；也就是说，赋值是成员逐个拷贝，因此 v2 的 sz 和 elem 分别变得与 v 的 sz 和 elem 相同。我们可以这样说明：

![](img/6af7720f6819df1efc73b9c641320024_502_1.png)

当我们离开 f2() 时，我们会遇到与在 §17.4 中添加拷贝构造函数之前离开 f() 时相同的灾难：v 和 v2 所指向的元素被释放两次（隐式使用 delete[]）。此外，我们泄漏了最初为 v2 的四个元素分配的内存。我们“忘记”释放它们。如果你曾经犯过这个错误，希望有编译器警告。

修复这个有缺陷的拷贝赋值的方法，本质上与修复有缺陷的拷贝初始化相同：我们定义一个正确拷贝的赋值：

```
class Vector {
    int sz;
    double* elem;
public:
    Vector& operator=(const Vector&); // copy assignment
    // ...
};
```

```
Vector& Vector::operator=(const Vector& a) // make this Vector a copy of a
{
    double* p = new double[a.sz]; // allocate new space
    copy(a.elem,a.elem+a.sz,p); // copy elements [0:sz) from a.elem into p
    delete[] elem; // deallocate old space
    elem = p; // now we can reset elem
    sz = a.sz;
    return *this; // return a self-reference (§15.8)
}
```

赋值比构造稍微复杂一些，因为我们必须处理旧元素。我们的基本策略是从源 Vector 复制元素的副本：

```
double* p = new double[a.sz]; // allocate new space
copy(a.elem,a.elem+a.sz,p); // copy elements [0:sz) from a.elem into p
```

然后，我们释放目标 Vector 的旧元素：

```
delete[] elem; // deallocate old space
```

最后，我们让 elem 指向新元素：

```
elem = p; // now we can reset elem
sz = a.sz;
```

我们可以用图形表示结果，如下所示：

![](img/6af7720f6819df1efc73b9c641320024_503_0.png)

现在我们有一个不会泄漏内存，也不会释放（delete[]）任何内存两次的 Vector。

在实现赋值时，你可以考虑通过在创建副本之前释放旧元素的内存来简化代码，但在确定可以替换之前丢弃信息通常不是个好主意。另外，如果你这样做，当将一个 Vector 赋值给它自身时，会发生奇怪的事情：

```cpp
Vector v(10);
v = v;    // self-assignment
```

请检查我们的实现是否正确处理了这种情况（即使不是最优高效）。

#### 17.4.3 拷贝术语

拷贝在大多数程序和大多数编程语言中都是一个问题。基本问题是你是拷贝指针（或引用），还是拷贝被指向（被引用）的信息：

- 浅拷贝只拷贝指针，因此两个指针现在引用同一个对象。指针和引用就是这样做的。
- 深拷贝拷贝指针所指向的内容，因此两个指针现在引用不同的对象。vector、string 等就是这样做的。当我们希望我们的类的对象进行深拷贝时，我们会定义拷贝构造函数和拷贝赋值。

下面是浅拷贝的示例：

```cpp
int* p = new int(77);
int* q = p;    // copy the pointer p
*p = 88;    // change the value of the int pointed to by p and q
```

我们可以这样说明：

![](img/6af7720f6819df1efc73b9c641320024_504_0.png)

相比之下，我们可以进行深拷贝：

```cpp
int* p = new int(77);
int* q = new int(*p); // allocate a new int, then copy the value pointed to by p
*p = 88;    // change the value of the int pointed to by p
```

我们可以这样说明：

![](img/6af7720f6819df1efc73b9c641320024_504_1.png)

使用这个术语，我们可以说，我们最初的 Vector 的问题在于它进行了浅拷贝，而不是拷贝其 elem 指针所指向的元素。我们改进的 Vector（如 std::vector）通过为元素分配新空间并复制它们的值来进行深拷贝。提供浅拷贝的类型（如指针）被认为具有指针语义或引用语义（它们拷贝地址）。提供深拷贝的类型（如 string 和 vector）被认为具有值语义（它们拷贝被指向的值）。从用户角度来看，具有值语义的类型表现得好像没有涉及指针——只是可以拷贝的值。思考具有值语义的类型的一种方式是，就拷贝而言，它们“就像整数一样工作”。

#### 17.4.4 移动

如果一个 vector 有大量元素，拷贝可能代价高昂。因此，我们应该只在需要时拷贝 Vector。考虑一个示例：

```
Vector fill(istream& is)
{
    Vector res;                                    // assuming we have a default constructor (§17.5)
    for (double x; is>>x;)                         // assuming support for range-for (§17.6)
        res.push_back(x);                          // assuming we have a Vector::push_back (§17.8.4)
    return res;
}

void use()
{
    Vector vec = fill(cin);                        // ... use vec ...
}
```

在这里，我们从输入流填充局部 Vector res，并将其返回到 use()。将 res 从 fill() 复制到 vec 可能代价高昂。但是为什么要拷贝？我们不想要副本！返回后我们永远无法使用原始对象（res）。事实上，res 作为 fill() 返回的一部分被销毁。那么，我们如何避免拷贝？考虑如果我们输入了 0.0 1.1 2.2，res 在内存中的表示形式：

![](img/6af7720f6819df1efc73b9c641320024_505_0.png)

我们希望“偷取” res 的表示形式来供 vec 使用。换句话说，我们希望 vec 引用 res 的元素，而无需任何拷贝。

在将 res 的元素指针和元素计数移动到 vec 后，res 不再持有任何元素。我们已成功将 res 中的值从 fill() 移动到 vec。现在，res 可以被销毁（简单高效），而不会产生任何不良副作用：

![](img/6af7720f6819df1efc73b9c641320024_505_1.png)





我们成功地将 3 个 double 从 fill() 移出到其调用者中，代价是 4 次单字赋值。如果我们将 100,000 个 double 从 fill() 移出，代价也会相同。

在这种情况下，编译器可以想出更好的方法，而且有些编译器几十年来一直这样做。它只是在 vec 的位置构造 res。这样，就永远不会有一个单独的 res 需要复制。这称为复制省略。但是，为了避免在每种情况下都进行复制，我们需要在 C++ 代码中表达这样的移动。怎么做？我们定义移动操作来补充复制操作：

```
class Vector {
    int sz;
    double* elem;
public:
    Vector(Vector&& arg);        // move constructor
    Vector& operator=(Vector&& arg); // move assignment
    // ...
};
```

这种古怪的 && 记法称为右值引用。我们用它来定义移动操作。请注意，移动操作不接受 const 参数；也就是说，我们写 (Vector&&) 而不是 (const Vector&)。移动操作的部分目的是修改源对象，使其变为“空”。移动操作的定义通常很简单。它们往往比其复制等价物更简单、更高效。对于 Vector，我们得到

```
Vector::Vector(Vector&& arg)     // copy arg’s elem and sz
    :sz{arg.sz}, elem{arg.elem}
{
    arg.sz = 0;         // make arg the empty Vector
    arg.elem = nullptr;
}
```

```
Vector& Vector::operator=(Vector&& arg)    // move arg to this Vector
{
    if (this != &arg) {     // protect against self-assignment (e.g., v=v)
        delete[] elem;      // deallocate old space
        elem = arg.elem;    // copy arg’s elem and sz
        sz = arg.sz;
        arg.elem = nullptr; // make arg the empty Vector
        arg.sz = 0;
    }
    return *this;           // return a self-reference (§15.8)
}
```

通过定义移动构造函数，我们可以轻松且廉价地移动大量信息，例如包含许多元素的 vector。再考虑一下：

```
Vector fill(istream& is)
{
    Vector res;             // assuming we have a default constructor (§17.5)
    for (double x; is>>x;) // assuming support for range-for (§17.6)
        res.push_back(x); // assuming we have a Vector::push_back (§17.8.4)
    return res;
}
```

移动构造函数被隐式地用于实现返回。编译器知道即将返回的局部值 (res) 即将超出作用域，因此可以从它移动，而不是复制。

移动构造函数的重要性在于，我们不必处理指针或引用就能从函数中获取大量信息。考虑这个有缺陷（但常见）的替代方案：

```
Vector& fill2(istream& is)
{
    Vector* res = new Vector;
    for (double x; is>>x;)
        res->push_back(x);
    return res;
}
```

```
void use2()
{
    Vector& vec = fill2(cin);
    // ... use vec ...
    delete vec;
}
```

现在我们必须记住删除 Vector。如 §15.4.5 所述，删除放置在自由存储区上的对象并不像看起来那样容易做到一致且正确。

### 17.5 必要操作

我们现在已经可以讨论如何决定一个类应该有哪些构造函数、是否应该有析构函数，以及是否需要提供复制和移动操作。有七个必要操作需要考虑：

- 一个或多个参数的构造函数
- 默认构造函数 (§17.5)
- 复制构造函数（复制同类型对象；§17.4.1）
- 复制赋值（复制同类型对象；§17.4.2）
- 移动构造函数（移动同类型对象；§17.4.4）
- 移动赋值（移动同类型对象；§17.4.4）
- 析构函数 (§15.5)

通常，我们需要一个或多个接受初始化对象所需参数的构造函数。例如：

```
string s {"cat.jpg"}; // initialize s to the character string "cat.jpg"
Image ii {Point{200,300},"cat.jpg"}; // initialize a Point with the coordinates(200,300),
// then display the contents of file cat.jpg at that Point
```

初始化器的含义/用法完全由构造函数决定。标准 string 的构造函数使用字符串作为初始值，而 Image 的构造函数则使用该字符串作为要打开的文件名。通常，我们使用构造函数来建立不变式（§8.4.3）。如果我们无法为类定义其构造函数可以建立的良好不变式，那么我们可能拥有一个设计不良的类或一个纯数据结构。

接受参数的构造函数因所服务的类而异。其余操作则具有更规律的模式。

我们如何知道一个类是否需要默认构造函数？如果我们希望在不指定初始化器的情况下创建类的对象，则需要默认构造函数。最常见的例子是当我们想要将类的对象放入标准库 vector 中时。以下代码之所以能工作，仅仅是因为我们为 int、string 和 vector<int> 提供了默认值：

```
vector<double> vd(10);        // vector of 10 doubles, each initialized to 0.0
vector<string> vs(10);        // vector of 10 strings, each initialized to ""
vector<vector<int>> vvi(10);  // vector of 10 vectors, each initialized to vector<>()
```

因此，拥有默认构造函数通常很有用。问题变成了：“什么时候有默认构造函数是有意义的？” 一个答案是：“当我们可以用有意义且明显的默认值为类建立不变式时。” 对于每种类型 T，如果存在默认值，T() 就是默认值。例如，double() 是 0.0，string() 是 ""，vector<int>() 是空的 int vector，在 §8.4.2 中我们将 Date() 设为 2001 年 1 月 1 日。对于我们的 Vector，这将是：

```
class Vector {
public:
    Vector() : sz{0}, elem{nullptr} {}
    // ...
};
```

如果类获取了资源，则需要析构函数。资源是你“从某处获取”并在使用完毕后必须归还的东西。明显的例子是你从自由存储区（使用 new）获取并必须归还给自由存储区（使用 delete 或 delete[]）的内存。我们的 Vector 获取内存来保存其元素，因此必须归还该内存；因此，它需要析构函数。随着程序变得更加雄心勃勃和复杂，你可能会遇到的其他资源包括文件（如果打开一个，也必须关闭它）、锁、线程句柄和套接字（用于与进程和远程计算机通信）。

类需要析构函数的另一个迹象是它拥有指针或引用成员。如果类有指针或引用成员，它通常需要析构函数和复制操作。

需要析构函数的类几乎总是也需要复制和/或移动操作（构造函数和赋值）。原因是，如果对象已获取资源（并且有一个指向它的指针成员），则复制的默认含义（浅拷贝，逐成员复制）几乎肯定是错误的。再次，vector 是经典示例。

此外，派生类可能具有析构函数的基类需要虚析构函数（§15.5.2）。

如果类需要任何一个必要操作，它可能需要所有操作。这总结为两条流行的经验法则：

- 零规则：如果不需要，不要定义任何必要操作。
- 全规则：如果需要定义任何必要操作，请定义所有操作。

那条第二条规则通常被称为“三法则”或“五法则”，因为人们对如何计算操作不一致（例如，你是将赋值和构造算作一还是两个？const 和非 const 版本呢？）

例如，这样的类不需要显式定义必要操作，因为编译器会从 string 和 vector 提供的操作中正确生成它们：

```
struct Club {
 string name;
 vector<Member> members;
 };
```

#### 17.5.1 显式构造函数

接受单个参数的构造函数定义了从其参数类型到其类的转换。这可能非常有用。例如：

```
class complex {
 public:
 complex(double); // defines double-to-complex conversion
 complex(double,double);
 ...
 };
```

```
complex z1 = 3.14; // OK: convert 3.14 to (3.14,0)
 complex z2 = complex{1,2, 3,4};
```

但是，隐式转换应谨慎且适度地使用，因为它们可能导致意外且不希望的效果。例如，目前为止定义的我们的 Vector 有一个接受 int 的构造函数。这意味着它定义了从 int 到 Vector 的转换。例如：

```
class Vector {
 ...
 Vector(int);
 ...
 };
```

```
Vector v = 10; // odd: makes a Vector of 10 doubles
 v = 20; // eh? Assigns a new Vector of 20 doubles to v
```

```
void f(const Vector&);
 f(10); // eh? Calls f with a new Vector of 10 doubles
```

似乎我们得到了比预期更多的东西。幸运的是，抑制将构造函数用作隐式转换的用法很简单。显式构造函数仅提供通常的构造语义，而不提供隐式转换。例如：



```cpp
class Vector {
 // ...
 explicit Vector(int);
 // ...
};
```

```cpp
Vector v = 10; // error: no implicit int-to-Vector conversion
v = 20; // error: no implicit int-to-Vector conversion
Vector v(10); // OK: considered explicit

void f(const Vector&);
f(10); // error: no implicit int-to-Vector conversion
f(Vector(10)); // OK: considered explicit
```

为了避免令人惊讶的转换，我们——如同标准库一样——将 Vector 的单参数构造函数定义为 explicit。遗憾的是，构造函数并非默认 explicit；如果有疑问，将任何可以用单个参数调用的构造函数设为 explicit。

#### 17.5.2 调试构造函数和析构函数

构造函数和析构函数在程序执行的明确且可预测的点被调用。然而，我们并不总是编写显式调用，例如 `vector<double>(2)`；相反，我们会做一些事情，比如从函数返回 vector、按值传递 vector 作为参数，或使用 `new` 在自由存储区创建 vector。这可能会让习惯从语法角度思考的人感到困惑。触发构造函数的语法不止一种。更简单的思考方式如下：

- 只要创建类型 X 的对象，就会调用 X 的一个构造函数。
- 只要销毁类型 X 的对象，就会调用 X 的析构函数。

只要其类的对象被销毁，就会调用析构函数；这发生在名称超出作用域、程序终止，或对指向对象的指针使用 `delete` 时。只要其类的对象被创建，就会调用构造函数（某个合适的构造函数）；这发生在变量被初始化、使用 `new` 创建对象时（内置类型除外），以及对象被复制时。

但这发生在什么时候？了解这一点的好方法是在构造函数、赋值运算符和析构函数中添加打印语句，然后尝试运行。例如：

```cpp
struct X { // simple test class
 int val;
 void out(const string& s, int n) { cout << this << "->" << s << ": " << val << " (" << n << ")"; }
 X() { out("X()", 0); val=0; } // default constructor
 X(int x) { out("X(int)", x); val=x; }
 X(const X& x) { out("X(&X)", x.val); val=x.val; } // copy constructor
 X(X&& x) { out("X(X&&)", x.val); val=x.val; x.val=0; } // move constructor
 X& operator=(const X& x) { out("X copy assignment",x.val); val=x.val; return *this; }
 X& operator=(X&& x) { out("X move assignment",x.val); val=x.val; x.val=0; return *this; }
 ~X() { out("~X()",0); } // destructor
};
```

我们对这个 X 做的任何事情都会留下可供研究的痕迹。例如：

```cpp
X glob{2}; // a global variable
```

```cpp
X copy(X a) { cout << "copy()in"; return a; }
X copy2(X & a) { cout << "copy2()in"; X aa = a; return aa; }
X& ref_to(X & a) { cout << "<ref_to()in"; return a; }
X make(int i) { cout << "make()in"; X a(i); return new X(a); }
```

```cpp
struct XX { X a; X b; }; // members
```

```cpp
int main()
{
    X loc{4};         // local variable
    X loc2{loc};      // copy construction
    loc = X{5};       // copy assignment
    loc2 = copy(loc); // call by value and return
    loc2 = copy2(loc);
    X loc3 {6};
    X & r = ref_to(loc); // call by reference and return
    delete make(7);
    delete make(8);   // default values
    XX xx{4,4};
    X* p = new X[9];  // an X on the free store
    delete p;
    X* pp = new X[5]; // an array of Xs on the free store
    delete[] pp;
}
```

> **试试这个**
> 
> 尝试运行它。然后移除移动操作并再次运行。编译器在避免不必要的复制方面可以非常聪明。我们是认真的：请运行此示例并尝试解释结果。如果你这样做，你将了解关于对象构造和销毁的大部分知识。

取决于编译器的质量，你可能会注意到与我们对 `copy()` 和 `copy2()` 的调用相关的一些“缺失的复制”。（人类）可以看到这些函数什么都不做；它们只是从输入到输出原样复制一个值。编译器被允许假设复制操作只复制且不做其他任何事情。基于此，它可以消除冗余的复制（复制省略；§17.4.4）。同样，编译器假设移动操作只移动且不做其他任何事情。

现在考虑一下。为什么我们要费心研究这个“愚蠢的类 X”？这有点像音乐家必须做的手指练习。做完这些之后，其他重要的事情就会变得更容易。另外，如果你在构造函数和析构函数方面遇到问题，可以在真实类的构造函数中插入这样的打印语句，以查看它们是否按预期工作。对于较大的程序，这种精确的跟踪会变得乏味，但类似的技术仍然适用。例如，你可以通过查看构造次数减去析构次数是否等于零来判断是否存在内存泄漏。忘记为分配内存或持有对象指针的类定义拷贝构造函数和拷贝赋值运算符，是一个常见的——且容易避免的——问题来源。

如果你的问题变得太大，无法通过如此简单的方法处理，你将学到足够的知识来开始使用查找此类问题的专业工具；它们通常被称为“泄漏检测器”。当然，理想的做法是使用防止此类泄漏的技术来避免内存泄漏。

### 17.6 其他有用的操作

除了基本操作之外，还有许多操作对于常见用途非常重要：

- 比较运算符，例如 `==` 和 `<`（§17.6.1）
- `initializer_list` 构造和赋值（§17.3）
- 迭代支持函数，例如 `begin()` 和 `end()`，用于范围 for 循环
- `swap()`（§7.4.5，§18.4.3）

对于 vector，`begin()` 返回序列中第一个元素的位置，`end()` 返回尾后位置。对于 Vector，则变为：

```cpp
double* Vector::begin() const { return elem; }
double* Vector::end() const { return elem+sz; }
```

或者从图形上看：

![](img/6af7720f6819df1efc73b9c641320024_512_0.png)

`begin()`/`end()` 对被许多算法（第 21 章）和范围 for 循环用于实现元素遍历。

#### 17.6.1 比较运算符

我们可以为自己的类型定义运算符，不仅限于 `[]` 和 `=`，而是几乎所有运算符。当我们定义赋值 `=` 时，通常也需要定义相等性 `==`，以便说明赋值的目标与源具有相同值意味着什么。通常，`a=b` 意味着赋值后我们有 `a==b`。对于我们的 Vector，这很容易实现：

```cpp
bool operator==(const Vector& v1, const Vector& v2)
{
    if (v1.size()!=v2.size())
        return false;
    for (int i = 0; i<v1.size(); ++i)
        if (v1[i]!=v2[i])
            return false;
    return true;
}
```

请注意开头对元素数量的比较。如果没有这个，我们可能会在发现两个不相等的元素之前浪费时间比较许多元素。此外，一旦确定大小相等，在遍历元素时就不需要再检查两个大小。在处理容器时，这种简单的优化可能非常有效。

#### 17.6.2 相关运算符

运算符很少单独存在，它们以“相关运算符簇”的形式出现，共同提供所需的语义：

- `+`、`-`、`*`、`/` 以及有时 `%` 倾向于一起出现。
- 我们之前看到过指针需要 `+`、`-` 和 `[]`。
- 当我们有 `==` 时，通常也想要 `!=`。
- 当我们有 `=` 时，通常也想要 `+=` 和 `-=`。
- `<`、`<=`、`>` 和 `>=` 是比较运算符。当我们有这些时，通常也想要 `==` 和 `!=`。

运算符有惯用含义，我们应当小心遵循这些含义。一个执行减法的 `+` 会严重误导读者。

从一组相关运算符中构建一个运算符，通常最简单且最高效的方式是依赖于其中的另一个。以下是我们 `Vector` 的 `!=`：

```cpp
bool operator!=(const Vector& v1, const Vector& v2)
{
    return !(v1==v2);
}
```

出于历史原因，定义运算符被称为 *运算符重载*，因为这样做为该运算符添加了含义。

自然，标准库的 `std::vector` 具有比较运算符：`==`、`!=`、`<`、`>` 和 `>=`。我们在这里所做的一切，都是继续努力按照标准库的形象来构建我们的 `Vector`。

你可以为自己的类型定义的其他运算符包括

- `()` 应用/调用
- `,` 逗号
- `<` 和 `>>`
- `&` 按位与，`|` 按位或，`^` 按位异或，以及 `~` 按位取反
- `&&` 逻辑与，和 `||` 逻辑或
- 但不幸的是不包括 `.`（点）





不，你不能定义自己的运算符（例如，`**` 或 `==`），也不能重新定义内置类型上的运算符含义（例如，整数上的 `+` 始终执行加法）。我们决定，允许这种灵活性带来的额外混淆超过了在相对较少情况下获得的好处。

### 17.7 向量的剩余问题

我们的 Vector 类已经发展到可以：

- 创建包含双精度浮点元素（即 Vector 类的对象）的向量，元素数量可任意指定。
- 使用赋值和初始化来复制我们的向量。
- 使用赋值和初始化，以低成本将向量从一个作用域移动到另一个作用域。
- 使用 initializer_lists 进行赋值和初始化。
- 依赖向量在超出作用域时正确释放其内存。
- 使用常规下标表示法访问向量元素（无论是在赋值语句的右侧还是左侧）。
- 使用运算符 == 和 != 比较向量。
- 支持范围 for（配合 begin() 和 end()）。

这一切都很好且有用，但为了达到我们期望的精致程度（基于对 std::vector 的经验），我们还需要解决三个问题：

- 我们如何更改向量的大小（更改元素数量）？
- 我们如何检查并报告越界的向量元素访问？
- 我们如何将向量的元素类型作为参数指定？

例如，我们如何定义 Vector，使得如下代码合法，就像 std::vector 一样：

```
Vector<double> vd; // elements of type double
for (double d; cin >> d; )
    vd.push_back(d); // grow vd to hold all the elements

Vector<char> vc(100); // elements of type char
int n = 0;
if (cin >> n && n < 100)
    vc.resize(n); // make vc have n elements
```

显然，拥有允许此类操作的向量很好且有用，但从编程角度来看，这为什么很重要？什么使得它对收集有用编程技术以备将来使用的人来说很有趣？我们正在使用两种灵活性。我们有一个单一的实体，即向量，对于它我们可以改变两件事：

- 元素数量
- 元素类型

这种可变性以相当根本的方式很有用。我们总是在收集数据。环顾我的书桌，我看到一摞摞的银行对账单、信用卡账单和电话账单。这些基本上都是各种类型信息行的列表：字母字符串和数值。我面前放着一部电话；它保存着电话号码和姓名列表。房间对面的书架上，摆满了书。我们的程序往往也类似：我们拥有各种类型元素的容器。我们有多种不同类型的容器（vector 只是最广泛有用的一种），它们包含诸如电话号码、姓名、交易金额和文档等信息。我书桌和房间里几乎所有示例都源于某个计算机程序。明显的例外是电话：它是一台计算机，当我查看上面的号码时，我看到的就像我们正在编写的程序一样的程序输出。事实上，这些号码很可能存储在 std::vector<Number> 中。

并非所有向量都具有相同类型的元素。我们需要双精度、温度读数、记录（各种类型）、字符串、操作、GUI 按钮、形状、日期、指向 Windows 的指针等向量。可能性是无穷无尽的。我们将该程序留给第 18 章。

并非所有容器都具有相同数量的元素。我们能否接受大小由其初始定义固定的向量；也就是说，我们能否编写不使用 push_back()、resize() 和等效操作的代码？当然可以，这种类向量的容器非常有用。然而，这会给程序员带来不必要的负担：与固定大小容器共存的基本技巧是，当元素数量增长到超过初始大小时，将元素移动到更大的容器中。例如，我们可以这样读取到向量中而永远不更改向量的大小：

```
void grow(Vector& v) // read elements into a vector without using push_back:
{
    int n = 0; // number of elements
    for (double d; cin >> d;) {
        if (n == v.size()) {
            Vector v2(v.size() * 2);
            for (int i = 0; i < v.size(); ++i) v2[i] = v[i];
            v = v2;
        }
    }
    v[n] = d; // add the new element
}
```

这不太优雅。你确信我们做对了吗？如果我们曾经超过原始大小，这将极其低效！使用 vector 等容器的原因之一就是为了做得更好；也就是说，我们希望我们的 Vector 在内部处理此类变化，以省去我们——其用户——的麻烦和犯错的机会。换句话说，我们通常更喜欢能够增长以容纳我们恰好需要的精确元素数量的容器。上述代码的标准库等价物要简单得多，也高效得多：

```
void grow(vector<double>& v) // use the standard library
{
    for (double d; cin >> d;) v.push_back(d);
}
```

此类大小变化常见吗？如果不常见，更改大小的功能仅仅是小便利。然而，此类大小变化非常常见。最明显的例子是从输入中读取未知数量的值。其他示例包括从搜索中收集一组结果（我们事先不知道会有多少结果）以及逐个从集合中删除元素。因此，问题不是我们是否应该处理容器的大小变化，而是如何处理。

我们为什么要费心更改大小呢？为什么不“只分配足够的空间然后就完事了”？这似乎是最简单、最高效的策略。然而，只有在我们能可靠地分配足够空间而又不分配大量过多空间时才行——而我们做不到。即使可以，我们仍然需要跟踪预分配空间中已使用了多少。经验表明，这并非易事，而且是错误的根源。除非我们仔细且系统地检查越界访问，否则我们将遭遇灾难。因此，我们更愿意让设计良好且实现谨慎的库来处理此事。

存在多种容器。这是一个重要的观点，由于其有重要的影响，不应在未经思考的情况下接受。为什么不能所有容器都是向量？如果我们可以只使用一种容器（例如 vector），我们就可以摆脱所有关于如何编程它的顾虑，并将其作为语言的一部分。如果我们可以只使用一种容器，我们就不必费心去了解不同种类的容器；我们只会一直使用 vector。

嗯，数据结构是大多数重要应用的关键。有关如何组织数据的厚实且有用的书籍有很多，其中大部分信息可以描述为对问题“我如何最好地存储我的数据？”的答案。因此，答案是我们需要多种不同类型的容器，但这是一个过于庞大的主题，无法在此充分讨论。然而，我们已经广泛使用了向量和字符串（字符串是字符的容器）。在接下来的章节中，我们将看到列表、映射（映射是值对的树）和矩阵（PPP2,§24.5）。因为我们需要多种不同的容器，构建和使用容器所需的语言特性和编程技术非常有用。事实上，我们用于存储和访问数据的技术是所有非平凡形式计算中最基本、最有用的技术之一。

在最基本的内存级别，所有对象都有固定大小且不存在类型。我们在这里所做的是引入语言设施和编程技术，使我们能够提供各种类型对象的容器，并且我们可以改变元素的数量。这为我们提供了根本有用的灵活性和便利性。

### 17.8 更改大小

std::vector 提供哪些更改大小的设施？它提供三个简单的操作。给定

```
vector<double> v; // v.size()==0
```

我们可以通过三种方式更改其大小：

```
v.resize(10); // v now has 10 elements
v.push_back(7); // add an element with the value 7 to the end of v; v.size() increases by 1
v = v2; // assign another vector; v is now a copy of v2; v.size() now equals v2.size()
```

标准库 vector 提供更多可以更改向量大小的操作，例如 erase() 和 insert()，但在这里我们将只看如何为我们的 Vector 实现 resize()、push_back() 和 operator=()。





#### 17.8.1 Representation

在 §17.7 中，我们展示了一种简单、天真的改变大小的策略；即为新的元素数量分配空间，并将旧元素复制到新空间。但是，如果你经常调整大小，那效率低下。在实践中，如果我们改变一次大小，通常会多次这样做。特别是，我们很少只看到一次 push_back()。因此，我们可以通过预料到这种大小变化来优化程序。事实上，所有 vector 实现都会跟踪元素数量和为“未来扩展”保留的“空闲空间”数量。例如：

```cpp
class Vector {
  // ...
private:
  int sz;       // number of elements
  double* elem; // address of first element
  int space;    // number of elements plus “free space”/slots for new elements
};
```

我们可以这样图形化表示：

![](img/6af7720f6819df1efc73b9c641320024_517_0.png)

我们从 0 开始对元素编号，因此 sz（元素数量）指向最后一个元素之后的一个位置，而 space 指向最后一个已分配槽位之后的一个位置。所示的指针实际上是 elem+sz 和 elem+space。

当 Vector 首次构造时，space==sz；也就是说，没有“空闲空间”：

![](img/6af7720f6819df1efc73b9c641320024_517_1.png)

在开始改变元素数量之前，我们不会开始分配额外的槽位。通常，space==sz，因此除非使用 push_back()，否则没有内存开销。

Vector 的默认构造函数将其整数成员设置为 0，将其指针成员设置为 nullptr：

```cpp
Vector(): sz{0}, elem{nullptr}, space{0} {}
```

这给出了

![](img/6af7720f6819df1efc73b9c641320024_518_0.png)

那个超出末尾的元素完全是虚构的。默认构造函数不进行自由存储分配，且占用最小存储空间（但参见练习 16）。

请注意，我们的 Vector 说明了可用于实现标准 vector（和其他数据结构）的技术，但标准库实现被给予了相当大的自由度，因此你系统上的 std::vector 可能使用不同的技术。

#### 17.8.2 reserve() 和 capacity()

当我们改变大小（即改变元素数量）时，最基本的操作是 Vector::reserve()。这是我们用来为新元素添加空间的操作：

```cpp
void Vector::reserve(int newalloc)
{
    if (newalloc <= space)        // never decrease allocation
        return;
    double * p = new double[newalloc]; // allocate new space
    for (int i = 0; i < sz; ++i)    // copy old elements
        p[i] = elem[i];
    delete[] elem;              // deallocate old space
    elem = p;
    space = newalloc;
}
```

请注意，我们不会初始化保留空间的元素。毕竟，我们只是在保留空间：使用该空间存放元素是 push_back() 和 resize() 的工作。

显然，Vector 中可用的空闲空间数量可能对用户有用，因此我们（像标准一样）提供一个成员函数来获取该信息：

```cpp
int Vector::capacity() const { return space; }
```

也就是说，对于名为 v 的 Vector，v.capacity()-v.size() 是我们可以 push_back() 到 v 而不导致重新分配的元素数量。

标准库 vector 永远不会隐式减少其分配。它假设如果我们曾经需要一定量的内存，那么我们很可能会再次需要。如果不需要，v.shrink_to_fit() 将把 capacity 减少到 size()。

#### 17.8.3 resize()

有了 reserve()，为我们的 Vector 实现 resize() 就相当简单了。我们需要处理几种情况：

- 新大小大于旧分配。
- 新大小大于旧大小，但小于或等于旧分配。
- 新大小等于旧大小。
- 新大小小于旧大小。

让我们看看结果：

```cpp
void Vector::resize(int newsize)
// make the vector have newsize elements
// initialize each new element with the default value 0.0

{
    reserve(newsize);
    for (int i = sz; i < newsize; ++i)     // initialize new elements
        elem[i] = 0;
    sz = newsize;
}
```

我们让 reserve() 处理内存的艰苦工作。循环初始化新元素（如果有的话）。

我们在这里没有显式处理任何情况，但你仍然可以验证所有情况都被正确处理。

> TRY THIS
>
> 如果我们想让自己相信这个 resize() 是正确的，需要考虑（并测试）哪些情况？newsize == 0 呢？newsize == -77 呢？

#### 17.8.4 push_back()

乍一看，push_back() 可能看起来实现起来很复杂，但有了 reserve() 它就很简单了：

```cpp
void Vector::push_back(double d)
// increase vector size by one; initialize the new element with d

{
    if (space == 0)             // start with space for 8 elements
        reserve(8);
    else if (sz == space)
        reserve(2 * space);     // get more space
    elem[sz] = d;             // add d at end
    ++sz;                     // increase the size (sz is the number of elements)
}
```

换句话说，如果没有备用空间，我们就将分配大小加倍。在实践中，这对绝大多数 vector 用途来说都是一个非常好的选择，也是大多数 std::vector 实现所采用的策略。

#### 17.8.5 赋值

我们可以以几种不同的方式定义 vector 赋值。例如，我们本可以决定只有当涉及的两个向量具有相同数量的元素时，赋值才合法。

但是，在 §17.4 中我们决定 vector 赋值应具有一般且可以说是最明显的含义：赋值 v1=v2 之后，向量 v1 是 v2 的副本。考虑：

![](img/6af7720f6819df1efc73b9c641320024_520_0.png)

显然，我们需要像在 §17.4.2 中那样复制元素，但是 space 空间呢？我们会“复制”末尾的“空闲空间”吗？不会；新的 Vector 将获得元素的副本，但由于我们不知道新 Vector 将如何使用，因此不必在末尾添加额外空间：

![](img/6af7720f6819df1efc73b9c641320024_520_1.png)

最简单的实现如下：

- 为副本分配内存。
- 复制元素。
- 删除旧分配。
- 将 sz、elem 和 space 设置为新值。

像这样：

```cpp
Vector& Vector::operator=(const Vector& a)
// like copy constructor, but we must deal with old elements
{
    double* p = new double[a.sz];        // allocate new space
    for (int i = 0; i < a.sz; ++i)         // copy elements
        p[i] = a.elem[i];
    delete[] elem;                       // deallocate old space
    space = sz = a.sz;                   // set new size
    elem = p;                            // set new elements
    return *this;                        // return self-reference
}
```

按照惯例，赋值运算符返回对被赋值对象的引用。该表示法为 `this`，在 §15.8 中有说明。

这个实现是正确的，但仔细看看，我们会发现进行了大量冗余的分配和释放。如果我们赋值的目标 `Vector` 比被赋值的 `Vector` 拥有更多元素怎么办？如果我们赋值的目标 `Vector` 与被赋值的 `Vector` 拥有相同数量的元素怎么办？在许多应用中，后一种情况非常常见。在这两种情况下，我们都可以直接将元素复制到目标 `Vector` 已有的空间中：

```cpp
Vector& Vector::operator=(const Vector& a)
{
    if (this == &a)
        return *this;        // self-assignment, no work needed

    if (a.sz <= space) {       // enough space, no need for new allocation
        for (int i = 0; i < a.sz; ++i) // copy elements
            elem[i] = a.elem[i];
        sz = a.sz;
        return *this;
    }

    double* p = new double[a.sz];  // allocate new space
    for (int i = 0; i < a.sz; ++i)   // copy elements
        p[i] = a.elem[i];
    delete[] elem;                 // deallocate old space

    space = sz = a.sz;             // set new size
    elem = p;                      // set new elements
    return *this;                  // return a self-reference
}
```

在这里，我们首先测试自赋值（例如 `v=v`）；在这种情况下，我们什么都不做。该测试在逻辑上是冗余的，但有时是一个重要的优化。不过，它展示了 `this` 指针的一个常见用途：检查参数 `a` 是否与调用成员函数（这里是 `operator=()`）的对象是同一个对象。

请让自己相信，如果删除 `this==&a` 情况，这段代码实际上仍然有效。`a.sz<=space` 也只是一个优化。请让自己相信，如果删除 `a.sz<=space` 情况，这段代码实际上仍然有效。

### 17.9 目前为止的我们的 Vector

现在我们有了一个几乎真正的 `Vector` of `doubles`：



```cpp
class Vector {
/*
   invariant:
   if 0<=n<sz, elem[n] is element n
   sz<=space;
   if sz<space there is space for (space-sz) doubles after elem[sz-1]
*/
   int sz;             // the size
   double* elem;       // pointer to the elements (or 0)
   int space;          // number of elements plus number of free slots
public:
   Vector() : sz{0}, elem{nullptr}, space{0} { }
   explicit Vector(int s) : sz{s}, elem{new double[s]}, space(s)
   {
      for (int i=0; i<sz; ++i) elem[i]=0;  // elements are initialized
   }
   Vector(initializer_list<double> lst);   // list initializer
   Vector& operator=(initializer_list<double> lst); // list assignment
   Vector(const Vector&);                  // copy constructor
   Vector& operator=(const Vector&);       // copy assignment
   Vector(Vector&&);                       // move constructor
   Vector& operator=(Vector&&);            // move assignment
   ~Vector() { delete[] elem; }            // destructor
   double& operator[] (int n) { return elem[n]; }   // access: return reference
   const double& operator[](int n) const { return elem[n]; }
   int size() const { return sz; }
   int capacity() const { return space; }
   void resize(int newsize);               // growth
   void push_back(double d);
   void reserve(int newalloc);
   double* begin() const { return elem; }  // iteration support
   double* end() const { return elem+sz; }
};
bool operator==(Vector& v1, Vector& v2);
bool operator!=(Vector& v1, Vector& v2);
```

注意它具有基本操作（§17.5）：构造函数、默认构造函数、复制操作、移动操作和析构函数。它具有用于访问数据（下标：[]）的操作，用于提供有关该数据的信息（size() 和 capacity()）以及用于控制增长（resize()、push_back() 和 reserve()）的操作。

## 基础练习

编写一个名为 Ptr 的类，其中包含一个名为 p 的 double* 私有成员。按照 §17.5 中描述的方式为 Ptr 提供基本操作。构造函数应接受一个 double 参数，在自由存储区上分配一个 double，将指向它的指针赋值给 p，并将参数复制到 *p 中。为 Ptr 提供一个 operator *，允许读取和写入 *p。测试 Ptr。

## 复习

- [1] 类对象的复制默认含义是什么？
- [2] 类对象复制的默认含义在什么情况下合适？在什么情况下不合适？
- [3] 什么是复制构造函数？
- [4] 什么是复制赋值？
- [5] 什么是移动构造函数？
- [6] 什么是移动赋值？
- [7] 什么是默认构造函数？
- [8] 复制构造函数和移动构造函数有什么区别？
- [9] 复制构造函数和复制赋值有什么区别？
- [10] 什么是浅拷贝？什么是深拷贝？
- [11] vector 的副本与其源相比如何？
- [12] 复制省略（copy elision）的目的是什么？
- [13] 类的基本操作有哪些？
- [14] 什么是显式构造函数？
- [15] 在什么情况下你希望构造函数不是显式的？
- [16] 如何为容器定义遍历？
- [17] 类对象有哪些运算符可能被隐式调用？
- [18] 哪些运算符通常是用户定义的？
- [19] 什么是零规则（rule of zero）？
- [20] 什么是全规则（rule of all）？
- [21] 为什么我们不总是定义一个足够大的 vector 来应对所有情况？
- [22] 哪些 vector 操作可以在构造后改变 vector 的大小？
- [23] reserve() 和 resize() 有什么区别？
- [24] 我们为新 vector 分配多少备用空间？
- [25] 什么时候必须将 vector 元素复制到新位置？
- [26] 复制后 vector 的值是多少？

## 术语

| reserve() | 深拷贝 | 浅拷贝 | 移动赋值 |
|---|---|---|---|
| 容量 | 默认构造函数 | 移动构造 | 列表初始化 |
| 复制赋值 | 基本操作 | begin() | end() |
| 复制构造函数 | 显式构造函数 | && | push_back() |
| resize() | 大小 | 比较 | 遍历 |
| 零规则 | 全规则 | == 和 != | |

## 习题

- [1] 定义一个名为 Matrix 的类，用于表示二维 double 矩阵。构造函数应接受两个整数参数，分别指定行数和列数，例如 Matrix(3,4) 具有 3 行和 4 列。为 Matrix 提供运算符 =（赋值）、==（相等）、[ ]（下标）和 +（对应元素相加）。下标运算符应接受一对索引，例如 m(2,3) 返回第 2 行的第 3 个元素。索引应从零开始。对索引进行范围检查。拒绝对不同维度的两个 Matrix 进行操作。如果编译器不允许 [ ] 有多个参数，请改用 ( )。将 Matrix 的元素存储在一个 vector 中。测试 Matrix。

- [2] 为你的 Matrix 提供 << 和 >>。

- [3] 将 Matrix 的表示设为私有。Matrix 的更完整的成员集合应该是什么？例如，你是否希望有一个 += 运算符？哪些构造函数比较好？列出一张清单，并为每个操作给出简要理由。实现并测试你更完整的 Matrix。

- [4] 实现一个 row(i) 成员函数，返回第 i 行的副本（以 vector 形式）。实现一个 column(i) 成员函数，返回第 i 列的副本（以 vector 形式）。

## 后记

标准库 vector 是由较低级别的内存管理设施（例如指针和数组）构建而成，其主要作用是帮助我们避免那些设施的复杂性。每当我们设计一个类时，都必须考虑基本操作：初始化、复制、移动和销毁。此外，我们还应考虑该类型所需的其他操作。对于大多数类型：== 和 !=。对于容器：列表初始化和赋值、begin()、end() 和 swap()。此类操作的最终目的是为我们提供一个具有连贯且熟悉语义的类型。最后，我们通过添加允许更改 Vector 大小的操作（push_back()、resize() 和 reserve()）大大提高了 Vector 的灵活性。

基本操作允许我们控制对象的生命周期，并在作用域之间移动对象。它是可靠且高效的资源管理的基础。其他运算符允许我们将应用领域中的概念建模为类型或一组类型。这是 C++ 直接支持我们所使用的那种概念、那些在涂鸦板和白板上绘制的实体的基础。

## 模板和异常

> 成功从未终结。
> – 温斯顿·丘吉尔

本章完成了最常见、最有用的 STL 容器 vector 的设计与实现。我们展示了如何指定元素类型为参数的容器，以及如何处理范围错误。惯例一样，所使用的技术具有普遍适用性，而不仅仅局限于 vector 的实现，甚至不局限于容器的实现。这些技术依赖于模板和异常，因此我们展示了如何定义模板，并介绍了良好使用异常的关键资源管理基本技术。在此背景下，我们讨论了名为“资源获取即初始化”（RAII）的通用资源管理技术、资源管理保证，以及标准库资源管理指针 unique_ptr 和 shared_ptr。

- §18.1 模板
- 作为模板参数的类型；泛型编程；概念；容器与继承；值模板参数

- §18.2 泛化 Vector
- 分配器

- §18.3 范围检查和异常
- 旁注：设计考虑；模块 PPP_support

- §18.4 资源和异常
- 潜在的资源管理问题；资源获取即初始化；资源管理保证；Vector 的 RAII

- §18.5 资源管理指针
- 通过移动返回 unique_ptr；shared_ptr

### 18.1 模板

显然，并非所有 vector 都具有相同的元素类型。我们需要 double、温度读数、各种记录、字符串、操作、GUI 按钮、形状、日期、指向窗口的指针等方面的 vector。可能性是无穷无尽的。我们希望能像这样自由地为我们的 Vector 指定元素类型：

```cpp
Vector<double>
Vector<int>
Vector<Month>
Vector<Window>    // Vector of pointers to Windows
Vector<Vector<Records>>    // Vector of Vectors of Records
Vector<char>
```

要做到这一点，我们必须了解如何定义模板。我们从第一天起就使用了模板，但直到现在才有定义模板的需求。标准库提供了迄今为止我们所需要的一切，但我们不能迷信“魔法”，因此必须考察标准库的设计者和实现者是如何提供诸如 vector 类型和 sort() 函数（§21.5）之类的设施的。这不仅仅具有理论意义，因为——惯例一样——标准库所使用的工具和技术对我们自己的代码也非常有用。例如，在第 19 章到第 21 章中，我们展示了如何使用模板来实现标准库容器和算法。

基本上，模板是一种机制，允许程序员将类型用作类或函数的参数。编译器随后在我们提供特定类型作为参数时生成特定的类或函数。

#### 18.1.1 作为模板参数的类型

我们希望将元素类型作为我们的 Vector 的参数。因此，我们采用 Vector 并将 double 替换为 T，其中 T 是一个可以赋予“值”的参数，例如 double、int、string、Vector<Records> 和 Window。引入类型参数 T 的 C++ 表示法是 template<typename T> 前缀，意为“对于所有类型 T”。例如：

```cpp
template<typename T>    // for all types T (just like in math)
class Vector {
    int sz;            // the size
    T* elem;           // a pointer to the elements
    int space;         // size + free space
public:
    Vector(): sz{0}, elem{nullptr}, space{0} { }
    explicit Vector(int s): sz{s}, elem{new T[s]}, space{s}
    {
        for (int i=0; i<sz; ++i) elem[i]=0;    // elements are initialized
    }
    Vector(initializer_list<T>);    // list constructor
    Vector& operator=(initializer_list<T>);    // list assignment
```





```
Vector(const Vector&); // copy constructor
Vector& operator=(const Vector&); // copy assignment

Vector(Vector&&); // move constructor
Vector& operator=(Vector&&); // move assignment

~Vector() { delete elem; } // destructor

T& operator[](int n) { return elem[n]; } // access: return reference
const T& operator[](int n) const { return elem[n]; }

int size() const { return sz; } // the current size
int capacity() const { return space; } // the current capacity

void resize(int newsize); // growth
void push_back(const T& d);
void reserve(int newalloc);

T* begin() const { return elem; } // iteration support
T* end() const { return elem+sz; }
};
```

```
template<typename T>
bool operator==(const Vector<T>&, const Vector<T>&);
```

```
template<typename T>
bool operator!=(const Vector<T>&, const Vector<T>&);
```

That's just our Vector of doubles from §18.1 with double replaced by the template parameter T. We can use this class template Vector like this:

```
Vector<> vd; // T is double
Vector<> vi; // T is int
Vector<> vpd; // T is double*
Vector<> vvi; // T is Vector<T>, in which T is int
```

One way of thinking about what a compiler does when we use a template is that it generates the class with the actual type (the template argument) in place of the template parameter. For example, when the compiler sees Vector<char> in the code, it (somewhere) generates something like this:

```
class Vector_char {
int sz; // the size
char* elem; // a pointer to the elements
int space; // size + free space
public:
Vector_char(): sz(0), elem(nullptr), space(0) { }

explicit Vector_char(int s) :sz(s), elem(new char[s]), space(s)
{
    for (int i=0; i<sz; ++i)
        elem[i]=0; // elements are initialized
}

Vector_char(initializer_list<char>); // list constructor
Vector_char& operator=(initializer_list<char>); // list assignment

Vector_char(const Vector_char&); // copy constructor
Vector_char& operator=(const Vector_char&); // copy assignment

Vector_char(Vector_char&&); // move constructor
Vector_char& operator=(Vector_char&&); // move assignment

~Vector_char(); // destructor

char& operator[](int n) { return elem[n]; } // access: return reference
const char& operator[](int n) const { return elem[n]; }

int size() const; // the current size
int capacity() const; // the current capacity

void resize(int newsize); // growth
void push_back(const char& d);
void reserve(int newalloc);

char* begin() const { return elem; }
char* end() const { return elem+sz; }
};
```

```
bool operator==(const Vector_char&, const Vector_char&);
bool operator!=(const Vector_char&, const Vector_char&);
```

Similarly, for Vector<double>, the compiler generates roughly the Vector (of double) from §17.9 (using a suitable internal name meaning Vector<double>).

Sometimes, we call a class template a type generator. The process of generating types (classes) from a class template given template arguments is called specialization or template instantiation. For example, Vector<char> and Vector<Open_polyline> are said to be specializations of Vector. In simple cases, such as our Vector, instantiation is a pretty simple process. In the most general and advanced cases, template instantiation is horrendously complicated. Fortunately for the user of templates, that complexity is in the domain of the compiler writer, not the template user. Template instantiation (generation of template specializations) takes place at compile time or link time, not at run time.

Naturally, we can use member functions of such a class template. For example:

```
void fct(Vector<string>& v)
{
    int n = v.size();
    v.push_back("Ada");
    // ...
}
```

When such a member function of a class template is used, the compiler generates the appropriate function. For example, when the compiler sees v.push_back("Ada"), it generates a function

```
void Vector<string>::push_back(const string& d) { /* ... */ }
```

from the template definition

```
template<typename T>
void Vector<T>::push_back(const T& d) { /* ... */ };
```

That way, there is a function for v.push_back("Ada") to call. In other words, when you need a function for given object and argument types, the compiler will write it for you based on its template.

Instead of writing template<typename T>, you can write template<class T>. The two constructs mean exactly the same thing, but some prefer typename "because it is clearer" and "because nobody gets confused by typename thinking that you can't use a built-in type, such as int, as a template argument." We are of the opinion that class already means type, so it makes no difference. Also, class is shorter.

#### 18.1.2 泛型编程

Templates are the basis for generic programming in C++. In fact, the simplest definition of "generic programming" in C++ is "using templates." That definition is a bit too simpleminded, though. We should not define fundamental programming concepts in terms of programming language features. Programming language features exist to support programming techniques — not the other way around. As with most popular notations, there are many definitions of "generic programming." We think that the most useful simple definition is

- Generic programming: Writing code that works with a variety of types presented as arguments, as long as those argument types meet specific syntactic and semantic requirements.

For example, the elements of a vector must be of a type that we can copy and move. In Chapter 19 to Chapter 21, we will see templates that require arithmetic operations on their arguments. When what we parameterize is a class, we get a class template (often called a parameterized type or a parameterized class). When what we parameterize is a function, we get a function template, (often called a parameterized function and sometimes also an algorithm). Thus, generic programming is sometimes referred to as "algorithm-oriented programming"; the focus of the design is more the algorithms than the data types they use.

Since the notion of parameterized types is so central to programming, let's explore the somewhat bewildering terminology a bit further. That way we have a chance of not getting too confused when we meet such notions in other contexts.

This form of generic programming relying on explicit template parameters is often called parametric polymorphism. In contrast, the polymorphism you get from using class hierarchies and virtual functions is called ad hoc polymorphism and that style of programming is called object-oriented programming (§12.3). The reason that both styles of programming are called *polymorphism* is that each style relies on the programmer to present many versions of a concept by a single interface. *Polymorphism* is Greek for “many shapes,” referring to the many different types you can manipulate through a common interface. In the Shape examples from Chapter 10 to Chapter 13 we accessed many shapes (such as Text, Circle, and Polygon) through the interface defined by Shape. When we use vectors, we use many vectors (such as `vector<int>`, `vector<double>`, and `vector<Shape*>`) through the interface defined by the vector template.

There are several differences between object-oriented programming (using class hierarchies and virtual functions) and generic programming (using templates). The most obvious is that the choice of function invoked when you use generic programming is determined by the compiler at compile time; whereas for object-oriented programming, it is not determined until run time. For example:

```
v.push_back(x); // put x into the vector v
v.draw(); // draw the shape s
```

For `v.push_back(x)` the compiler will determine the element type for `v` and use the appropriate `push_back()`, but for `s.draw()` the compiler will indirectly call some `draw()` function (using `s`’s vtbl; see §12.3.1). This gives object-oriented programming a degree of freedom that generic programming lacks, but leaves run-of-the-mill generic programming more regular, easier to understand, and better performing (hence the “ad hoc” and “parametric” labels).

To sum up:

- Generic programming: supported by templates, relying on compile-time resolution
- Object-oriented programming: supported by class hierarchies with virtual functions, allowing run-time resolution

Combinations of the two are possible and useful. For example:

```
void draw_all(vector<Shape*>& v)
{
    for (auto x : v)
        x->draw();
}
```

Here, we call a virtual function (`draw()`) on a base class (`Shape`) – that’s certainly object-oriented programming. However, we also kept `Shape*` in a vector, which is a parameterized type, so we also used (simple) generic programming.

So – assuming you have had your fill of philosophy for now – what do people actually use templates for? For unsurpassed flexibility and performance:

- Use templates where performance is essential (e.g., numerics and hard real time; see PP2.Ch24 and PP2.Ch25).
- Use templates where flexibility in combining information from several types is essential (e.g., the C++ standard library; see Chapter 19 to Chapter 21).

#### 18.1.3 Concepts

Templates with unconstrained parameters, template-typename `T`s, have many useful properties, such as great flexibility and near-optimal performance. In addition, we need a precise specification of what a template requires of its template arguments. For example, in much older C++ code, we find



像这样：

```cpp
template<typename T> // for all types T
class Vector {
    // ...
};
```

这并未精确说明对参数类型 T 的要求。

我们将一组模板参数要求称为一个 *概念*（concept）。例如，一个 *向量*（vector）要求其元素可以被复制和移动、可以取地址，并且可以被默认构造（如需要）。换句话说，元素必须满足一组要求，我们可以称其为 *元素*（Element）。我们可以将其显式化：

```cpp
template<typename T> // for all types T
requires Element<T>() // such that T is an Element
class Vector {
    // ...
};
```

这表明概念实际上是一个类型谓词，即一个在编译时求值（*constexpr*）的函数，如果类型参数（此处为 T）具有概念（此处为 *元素*）所要求的属性则返回 true，否则返回 false。这种表示法有些冗长，因此一种简写表示法将我们带到

```cpp
template<Element T> // for all types T, such that Element<T>() is true
class Vector {
    // ...
};
```

我们用来描述概念的数学词汇反映了概念的数学根源。概念代表一种谓词逻辑。

标准库提供了许多有用的概念，其中一些我们将在第 19 章到第 21 章中使用。届时，它们的含义和实用性将变得清晰。

- `range<C>()`: C 可以容纳 Elements 并作为 [begin:end) 序列进行访问。
- `input_iterator<In>()`: In 可以用来只读取一次序列 [b:e)（类似于输入流）。
- `output_iterator<Out>()`: Out 可以用于写入输出（类似于输出流）。我们不能使用 Out 进行读取。
- `forward_iterator<For>()`: For 可以用于遍历序列 [b:e)（类似于链表、向量或数组）。我们可以使用 For 反复遍历 [b:e)。
- `random_access_iterator<Ran>()`: Ran 可以用于反复读取和写入序列 [b:e)，并支持使用 [] 进行下标访问。
- `random_access_range<Ran>()`: 具有 random_access_iterators 的范围。
- `equality_comparable<T>()`: 我们可以使用 == 比较两个 T 是否相等，以获得布尔结果。
- `equality_comparable_with<T,U>()`: 我们可以使用 == 比较一个 T 和一个 U 是否相等，以获得布尔结果。
- `predicate<P,T...>()`: 我们可以用 N 个指定类型 T1, T2, ... 的参数集调用 P，以获得布尔结果。
- `indirect_unary_predicate<P>()`: 我们可以用类型 I 的迭代器参数调用 P，以获得布尔结果。
- `invocable<F, T...>()`: 我们可以用 N 个指定类型 T1, T2, ... 的参数集调用 F。
- `totally_ordered<T>()`: 我们可以使用 ==, !=, <, >, <=, 和 >= 比较两个 T，以获得表示全序的布尔结果。
- `totally_ordered_with<T,U>()`: 我们可以使用 ==, !=, <, >, <=, 和 >= 比较一个 T 和一个 U，以获得表示全序的布尔结果。
- `binary_operation<B,T,U>()`: 我们可以使用 B 对两个 T 执行操作。
- `binary_operation<B,T,U>()`: 我们可以使用 B 对一个 T 和一个 U 执行操作。
- `derived_from<D,B>()`: D 从 B 公开派生。
- `convertible_to<F,T>()`: 一个 F 可以转换为 T。
- `integral<T>()`: T 是整数类型（如 int）。
- `floating_point<T>()`: T 是浮点类型（如 double）。
- `copyable<T>()`: T 可以被复制。
- `movable<T>()`: T 可以被移动。
- `semiregular<T>()`: T 可以被复制、移动和交换。
- `regular<T>()`: T 是半正规（semiregular）且可相等比较（equality_comparable）。
- `sortable<...>()`: I 是一个具有可使用 < 进行比较的 value_type 元素的 random_access_iterator。
- `sortable<...>()`: I 是一个具有可使用 < 进行比较的 value_type 元素的 random_access_iterator。

还有许多其他概念用于满足各种需求。此外，我们在此定义了一些需要的概念：

- `Element<E>()`: E 可以是容器中的一个元素。大致上，这意味着 E 是半正规（semiregular）。
- 对 vector<E> 的单个操作可以施加更严格的要求。
- `Boolean<T>()`: T 可以用作布尔值（如 bool）。
- `Number<N>()`: N 表现得像一个数字，支持 +, -, *, 和 /。
- `Allocator<A>()`: A 可以用于获取和释放内存（如自由存储区）。

对于标准库容器和算法，这些概念（以及更多）被详细规定。在此，尤其是在第 19 章到第 21 章中，我们使用它们来指定我们的容器和算法。

容器或迭代器类型 T 的元素类型称为其值类型（Value type），通常定义为成员类型 T::value_type；参见 vector 和 list（§19.3）。

#### 18.1.4 容器与继承

人们总是尝试的一种面向对象编程与泛型编程的组合，但它行不通：试图将派生类对象的容器用作基类对象的容器。例如：

```cpp
vector<Shape> vs;
vector<Circle> vc;
vs = vc; // error: vector<Shape> required
void f(vector<Shape>&);
f(vc); // error: vector<Shape> required
```

但为什么不行？毕竟，你说，我可以将 Circle 转换为 Shape！实际上，不行（§12.4.1）。你可以将 Circle* 转换为 Shape*，将 Circle& 转换为 Shape&，但我们故意禁用了 Shape 的赋值，以免你不必思考如果将一个带有半径的 Circle 放入一个没有半径的 Shape 变量中会发生什么（§12.3.1）。如果允许这样做，会发生什么呢？这将被称为切片（slicing）；也就是说，只会复制 Circle 的 Shape 部分，结果将是一个不完整的 Shape，如果使用会导致运行时错误。这相当于整数截断的类对象版本（§2.9）。因此，我们再次尝试使用指针：

```cpp
vector<Shape*> vps;
vector<Circle*> vpc;
vps = vpc;    // error: vector<Shape*> required
void f(vector<Shape*>&);    // error: vector<Shape*> required
f(vpc);
```

再次，类型系统进行了抵制。为什么？考虑 f() 可能会做什么：

```cpp
void f(vector<Shape*>& v)
{
    Shape* s = new Rectangle(Point(0,0),Point(100,100));
    v.push_back(s);    // put a Rectangle* into a vector<Shape*>
}
```

显然，我们可以将 Rectangle* 放入 vector<Shape*>，但不能放入 Circle*。毕竟，Rectangle* 不指向一个 Circle。然而，如果类型系统允许 f(vpc)，那将正是它所做的事。继承是一种强大而微妙的机制，而模板不会隐式扩展其范围。有使用模板来表达继承的方法，但它们超出了本书的范围。只需记住，“D 是 B”并不意味着对于任意模板 C，“C<D> 是 C<B>”——我们应将其视为防止意外类型违规的保护。另见 PPP2,254.4。

#### 18.1.5 值模板参数

显然，用类型参数化类是有用的。用“其他东西”参数化类怎么样，例如整数值和字符串值？基本上，任何类型的参数都可能有用，但值模板参数的详细描述超出了本书的范围，因此我们将只展示一个示例。考虑一个缓冲区类型：

```cpp
template<typename T, int sz>
class Buffer {
public:
    using value_type = T;
    const int size() { return sz; }
    // ... useful operations ...
private:
    T elem[sz];
};
```

我们可以使用它在需要的地方放置固定大小的缓冲区。例如：

```cpp
Buffer<int,1024> global;
void use()
{
    Buffer<Message,12> local;
    // ...
}
```

当我们不想使用自由存储区时，像 Buffer 这样的类型很有用。

### 18.2 泛型 Vector

当我们将 Vector 从一个类“双精度浮点数向量”泛型化为模板“T 向量”时，我们没有审查 push_back()、resize() 和 reserve() 的定义。我们现在必须这样做，因为正如它们在 §17.8.2、§17.8.3 和 §17.8.4 中定义的那样，它们对双精度浮点数成立的假设，并不适用于我们希望用作 Vector 元素类型的所有类型，例如字符串和日期：

- 当 X 没有默认值时，我们如何处理 Vector<X>？
- 当元素类型具有可能抛出异常的复制运算符时，我们如何应对？
- 当我们使用完元素后，如何确保元素被销毁？

我们必须解决这些问题吗？我们可以说，“不要尝试创建没有默认值的类型的 Vector”以及“不要以造成问题的方式使用带有析构函数的类型的 Vector”。对于面向“通用用途”的设施来说，这样的限制对用户很烦人，并给人一种设计师没有想透问题或不太关心用户的印象。通常，这种怀疑是正确的，但标准库的设计师并没有留下这些瑕疵。为了镜像标准库 vector，我们必须解决这些问题。

我们可以通过给用户提供在需要“默认值”时指定要使用的值的选项，来处理没有默认值的类型：

```cpp
template<Element T>
void Vector<T>::resize(int newsize, T def = T());
```

也就是说，除非用户另有说明，否则使用 T() 作为默认值。例如：

```cpp
Vector<double> v1;
v1.resize(100);         // add 100 copies of double{}, that is, 0.0
v1.resize(200, 0.0);    // add 100 copies of 0.0 – mentioning 0.0 is redundant
v1.resize(300, 1.0);    // add 100 copies of 1.0
```

```cpp
class No_default {
    No_default(int);      // the only constructor
};                        // ...
```

```cpp
Vector<No_default> v2(10);  // error: tries to make 10 No_default{}s
Vector<No_default> v3;      // OK: makes no elements
```



v3.resize(100, No_default(2)); // add 100 copies of No_default(2)
v3.resize(200); // error: tries to add 100 No_default()s

析构函数问题更难解决。基本上，我们需要处理一件非常尴尬的事情：在存在析构函数和异常的情况下，一个由一些已初始化数据和一些未初始化数据组成的数据结构。到目前为止，我们一直竭力避免未初始化数据以及通常伴随它的编程错误。现在——作为 `Vector` 的实现者——我们必须面对这个问题，以便我们——作为 `Vector` 的用户——在应用程序中不必面对它。

#### 18.2.1 分配器

首先，我们需要找到一种方法，在操作未初始化存储时正确地完成构造和销毁。幸运的是，标准库提供了一个名为 `allocator` 的类，它提供未初始化内存。一个稍微简化的版本如下：

```cpp
template<typename T>
class allocator {
public:
...
T* allocate(int n); // allocate space for n objects of type T
void deallocate(T* p, int n); // deallocate n objects of type T starting at p
};
```

不出所料，`allocator` 正是我们实现 `Vector<T>::reserve()` 所需要的。我们首先给 `Vector` 添加一个分配器参数：

```cpp
template<Element T, typename A = allocator<T>>
class Vector {
A alloc; // use allocate to handle memory for elements
...
};
```

标准库的分配器模型基于一种名为 `pmr` (_多态内存资源_) 的类型，它是我们 `allocator` 的泛化。如果你觉得需要比运算符 `new` 使用的默认分配器更高级的东西，请查阅它。

除了提供一个 `allocator` —— 并且默认使用标准分配器而非 `new` —— 之外，一切都与以前一样。作为 `Vector` 的用户，我们可以忽略分配器，直到我们发现自己需要一个以不寻常方式为其元素管理内存的 `Vector`。作为 `Vector` 的实现者，以及试图理解基本问题和学习基本技术的学生，我们必须了解 `Vector` 如何处理未初始化内存，并向其用户呈现正确构造的对象。受影响的唯一代码是直接处理内存的 `Vector` 成员函数，例如 `Vector<T>::reserve()`：

```cpp
template<Element T, Allocator A>
void Vector<T,A>::reserve(int newalloc)
{
    if (newalloc<=space) // never decrease allocation
        return;
    T* p = alloc.allocate(newalloc); // allocate new space
    uninitialized_move(elem,&elem[sz],p); // move elements into uninitialized space
    destroy(elem,space); // destroy old elements
    alloc.deallocate(elem,capacity()); // deallocate old space
    elem = p;
    space = newalloc;
}
```

我们通过在未初始化空间中构造副本然后销毁原件的方式，将元素移动到新空间。我们不能使用赋值，因为对于 string 等类型，赋值假设目标区域已被初始化。我们使用标准库函数 uninitialized_move() 将元素移动到新分配的空间：uninitialized_move(b,e,p) 将范围 [b:e) 中的元素移动到范围 [p+p-(e-b)) 中。我们使用标准库函数 destroy() 来调用旧副本的析构函数；destroy(b,e) 会为范围 [b:e) 中的元素调用析构函数。在第 21 章中，我们展示了许多在半开区间上运行的更多算法，例如 [b:e)。

```cpp
template<Element T, Allocator A> void Vector<T,A>::push_back(const T& val)
{
    reserve((space==0) ? 8 : 2*space); // get more space
    construct_at(&elem[sz],val); // add val at end
    ++sz; // increase the size
}
```

这使用了标准库函数 construct_at()，在未初始化空间的正确位置构造新元素。

同样，Vector<T,A>::resize() 也并不太难：

```cpp
template<Element T, Allocator A> void Vector<T,A>::resize(int newsize, T val = T())
{
    reserve(newsize);
    if (sz<newsize)
        uninitialized_fill(&elem[sz],&elem[newsize],val); // initialize added elements to val
    if (newsize<sz)
        destroy(&elem[newsize],&elem[sz]); // destroy surplus original elements
    sz = newsize;
}
```

请注意，由于某些类型没有默认构造函数，我们再次提供提供一个值作为新元素初始值的选项。uninitialized_fill() 是 uninitialized_move() 的“表亲”，它反复赋予单个值，而不是从一系列元素中移动。

这里的另一件新事是，在缩小 Vector 时销毁“多余元素”。可以把析构函数看作将类型化对象转回“原始内存”。相反，构造函数将“原始内存”转变为类型化对象。

“摆弄分配器”是相当高级且棘手的内容。在你准备成为专家之前，请不要碰它。

### 18.3 范围检查和异常

我们审视目前的 Vector，发现（恐惧的是）访问没有进行范围检查。operator[] 的实现很简单：

```cpp
template<Element T, Allocator A>
T& Vector<T,A>::operator[](int n)
{
    return elem[n];
}
```

那么，考虑：

```cpp
Vector<int> v(100);
v[-200] = v[200];        // oops!
for (int i = cin>>i; )
    v[i] = 99;            // maul an arbitrary memory location
```

这段代码可以编译和运行，访问不属于我们 Vector 的内存。这可能意味着大麻烦！在实际程序中，这样的代码是不可接受的。让我们尝试改进我们的 Vector 来解决这个问题。最简单的方法是添加一个名为 at() 的检查访问操作：

```cpp
struct out_of_range { /* ... */ };   // class used to report range access errors

template<Element T, Allocator A = allocator<T>>
class Vector {
    // ...
    T& at(int n);                    // checked access
    const T& at(int n) const;        // checked access

    T& operator[](int n);            // unchecked access
    const T& operator[](int n) const; // unchecked access
    // ...
};
```

```cpp
template<Element T, Allocator A>
T& Vector<T,A>::at(int n)
{
    if (n<0 || sz<=n)
        throw out_of_range();
    return elem[n];
}
```

```cpp
template<Element T, Allocator A>
T& Vector<T,A>::operator[](int n)     // as before
{
    return elem[n];
}
```

有了这个，我们可以编写：

```cpp
void print_some(Vector<int>& v)
{
    int i = -1;
    while(cin>>i && i!=-1)
    try {
        cout << "v[" << i << "]=" << v.at(i) << "\n";
    }
    catch(out_of_range) {
        cout << "bad index: " << i << "\n";
    }
}
```

在这里，我们使用 at() 来获取经过范围检查的访问，并在发生非法访问时捕获 out_of_range。

一般思路是：当我们知道索引有效时使用 [] 下标，而当索引可能超出范围时使用 at()。

显然，这些范围检查只有在 Vector 的 size() 合理时才有意义。Vector(–100) 怎么样？这说不通，我们“忘记”检查 Vector 构造函数的 size 参数。然而，我们的构造函数使用了 new T[s]，而 new 会测试其 size 参数，–100 会导致它抛出 bad_array_new_length 异常。标准库 vector 对什么是合理有自己的看法，并会抛出 length_error。我们可以为 Vector 做同样的事：

```cpp
int reasonable_size = std::numeric_limits<int>::max(); // largest int (possibly 2'147'483'647)

template<Element T>
explicit Vector(int s) :sz(s), elem(new T[s]), space(s)
{
    if (!(0<s && s<reasonable_size))
        throw std::length_error("size too large for Vector");
    for (int i=0; i<sz; ++i)
        elem[i]=T(); // elements are initialized
}
```

#### 18.3.1 旁注：设计考量

目前为止一切良好，但我们为什么不直接在 operator[]() 中添加范围检查呢？嗯，std::vector 提供了检查过的 at() 和潜在未检查的 operator[]()，如这里所示。让我们尝试解释这如何说得通。基本上有四个论点：
- [1] 兼容性：在 C++ 有异常之前很久，人们就一直在使用未检查的下标。
- [2] 效率：你可以在一个最快的未检查访问运算符之上构建一个检查访问运算符，但你不能在一个检查访问运算符之上构建一个最快的访问运算符。
- [3] 约束：在某些环境中，异常是不可接受的。
- [4] 可选检查：标准实际上并没有说你不能对 vector 进行范围检查，所以如果你想要检查，请使用一个进行检查的实现，例如来自 PPP_support 的实现，但最好是由你的标准库提供商支持的实现。





##### 18.3.1.1 兼容性

人们真的，真的不喜欢自己的旧代码出故障。例如，如果你有一百万行代码，将其全部重新编写以正确使用异常可能是一件非常昂贵的事情。我们可以争辩说额外的工作会让代码变得更好，但那时我们不是那些必须付出代价（时间或金钱）的人。此外，现有代码的维护者通常争辩说未经检查的代码在原则上可能不安全，但他们的特定代码已经经过多年测试和使用，所有bug都已被发现。我们对这个论点持怀疑态度，但同样，任何没有不得不为真实代码做出此类决定的人都不应过于苛责。当然，在标准库vector被引入C++标准之前，没有代码使用它，但有数百万行代码使用了非常相似的向量（属于预标准），它们没有使用异常。其中大部分代码后来被修改为使用标准。

##### 18.3.1.2 效率

是的，在极端情况下，范围检查可能是一种负担，例如网络接口缓冲区和高性能科学计算中的矩阵。然而，在我们大多数人大部分时间都在进行的“普通计算”中，范围检查的成本很少成为问题。因此，只要可能，我们都推荐并使用经过范围检查的vector实现。一般来说，试图优化程序的每一个细节是一个错误。这会导致脆弱的代码，并分散对整体程序优化的注意力。

##### 18.3.1.3 约束

反对使用异常的论点对某些程序员和某些应用程序成立。事实上，它对大量程序员都成立，不应被轻易忽视。但是，如果你在不涉及硬实时（PPP2.Ch25.2.1）的环境中启动一个新程序，请优先使用基于异常的错误处理和经过范围检查的向量。

##### 18.3.1.4 可选检查

ISO C++标准简单地指出，越界的vector访问不保证具有任何特定语义，并且应避免此类访问。当程序尝试越界访问时抛出异常完全符合标准。因此，如果你喜欢vector抛出异常，并且对于特定应用不需要担心前三个原因，请使用经过范围检查的vector实现。这就是我们为本书所做的。简而言之，现实世界的设计可能比我们希望的更混乱，但有应对的方法。

#### 18.3.2 模块 PPP_support

像我们的Vector一样，大多数std::vector的实现不保证对下标运算符（[]）进行范围检查，但提供检查的at()。那么，我们程序中的那些std::out_of_range异常是从哪里来的？基本上，我们从§18.3.1中选择了“选项4”：vector实现没有义务对[]进行范围检查，但也不禁止这样做，因此我们安排了进行检查。你可能一直在使用的是我们来自PPP_support的版本。它以很少的性能代价减少了错误和调试时间。

模块PPP_support的大纲如下：

```cpp
export module PPP_support;

export import std;

export namespace PPP {
    using namespace std;  // make all of std available

    // except for what we want to provide ourselves for PPP:

    template<Element T>
    class Checked_vector : std::vector<T> { /* ... */ };  // range-checked vector

    class Checked_string : std::string { /* ... */ };  // range-checked string

    template<Element T>
    class Checked_span : std::span { /* ... */ };  // range-checked span

    // added features:

    // ...

}  // namespace PPP
```

这展示了模块、命名空间和继承的强大功能。

PPP_support::Checked_vector的定义如下：

```cpp
namespace PPP {
    template<Element T>
    struct Checked_vector : public std::vector<T> {  // constrain element types
        using size_type = typename std::vector<T>::size_type;
        using value_type = T;
        using vector<T>::vector;  // use vector<T>'s constructors

        T& operator[](size_type i)  // rather than return at(i);
        {
            return std::vector<T>::at(i);
        }

        const T& operator[](size_type i) const
        {
            return std::vector<T>::at(i);
        }
    };  // Checked_vector
}  // namespace PPP
```

从std::vector派生为PPP_support::Checked_vector提供了vector的所有成员函数：第一个using为std::vector的size_type引入了一个方便的同义词。第二个using为元素类型命名。第三个using为PPP_support::Checked_vector提供了std::vector的所有构造函数。

这个PPP_support::Checked_vector在调试非平凡程序时很有用。替代方案是使用完整标准库vector的系统性检查实现。不幸的是，没有标准、可移植、完整且干净的方法来从std::vector的[]实现中获得范围检查。所有主要的标准库实现都有一个，但在撰写本文时，没有标准的方法来安装它们。我们发现模块PPP_support非常有帮助，尤其是在我们使用C++ Core Guidelines规则检查器来避免语言中令人不快的“黑暗角落”时。一般来说，避免使用没有足够信息来进行范围检查的数据结构。

### 18.4 资源和异常

因此，vector可以抛出异常，我们建议当函数无法执行其所需操作时，它抛出异常以告知其调用者（第4章）。现在是时候考虑当我们编写必须处理vector操作和其他我们调用的函数抛出的异常的代码时该怎么做了。天真的答案——“使用try块捕获异常，写入错误消息，然后终止程序”——对于许多系统来说太粗糙了。例如，许多嵌入式系统不能只是停止，金融系统不能在交易中间中止。通常，我们需要在终止前进行一些清理，或者以已知良好的状态重新启动系统。对于某些类型的错误，我们了解足够的程序状态以能够恢复。例如，无法计算答案时，我们可以尝试使用不同的算法或不同的资源集再次尝试。对于某些类型的错误，我们甚至可能决定不恢复，而是产生一个不是期望的但被认为无害的答案。例如，无法正确显示图像时，我们可能决定显示一张表示“我们无法生成您要求的图像：”的图像。

编程的基本原则之一是，如果我们获取了一个资源，我们必须——直接或间接地——将其归还到管理该资源的系统的任何部分。资源示例包括

- 内存
- 锁
- 文件句柄
- 线程句柄
- 套接字
- 窗口

基本上，我们将资源定义为必须被归还（释放）或由某个“资源管理器”回收的东西。最简单的例子是使用new获取并使用delete归还到自由存储区的自由存储区内存。例如：

```cpp
void suspicious(int s, int x)
{
    int* p = new int[s];    // acquire memory
    // ...
    delete[] p;             // release memory
}
```

如我们在§15.4.5中所见，记住释放内存并不总是容易的。当我们将异常加入图景时，资源泄漏可能变得普遍；只需无知或缺乏细心即可。特别是，我们对像`suspicious()`这样明确使用`new`并将生成的指针分配给局部变量的代码持高度怀疑态度。要编写可靠的软件，我们必须使资源（如内存）的释放隐式化。这样做也使编写代码更容易。

我们称负责释放资源的对象（如vector）为该资源的*所有者*或*句柄*。

#### 18.4.1 潜在的资源管理问题

对看似无害的指针赋值持怀疑态度的一个原因是

```cpp
int* p = new int[s]; // acquire memory
```

是很难验证`new`是否有对应的`delete`。至少`suspicious()`有一个可能释放内存的`delete[]`语句，但让我们想象一些可能导致释放不发生的事情。我们可以在`suspicious()`的...部分放置什么来导致内存泄漏？我们发现的有问题的示例应该让你深思并对这类代码持怀疑态度。它们还应该让你欣赏这种代码的简单而强大的替代方案。

考虑：

```cpp
void suspicious(int s, int x)
{
    int* p = new int[s]; // acquire memory
    // ...
    if (x<0)
        p = 0; // make p point to another object
    if (x==0)
        return; // we may return
    if (0<x)
        p[x] = v.at(x); // subscripting may throw
    // ...
    delete[] p; // release memory
}
```

这段代码永远不会删除p；它会泄漏内存。原因取决于x的值。显然，我们并非故意写出如此混乱的代码，但这里说明的三种搞砸的方式确实出现在现实世界的代码中，那里的函数更长，控制结构更复杂。通常，问题不在原始代码中，而是多年后由维护代码的人错误地插入的。

当人们第一次遇到这个问题的异常抛出版本时，他们往往将其视为异常的问题，而不是一般的资源管理问题。在错误分类根本原因后，他们提出了涉及捕获异常的解决方案：

```cpp
void suspicious(int s, int x) // messy code
{
    int* p = new int[s]; // acquire memory
    vector<int> v;
    // ...
```





```cpp
try {
    if (x)
        p[x] = v.at(x); // subscripting may throw
    // ...
}
catch (...) { // catch every exception
    delete[] p; // release memory
    throw; // re-throw the exception
}
// ...
delete[] p; // release memory
```

这段代码以增加一些代码为代价解决了问题。换句话说，这个解决方案很丑陋；更糟的是，它的推广性不好。考虑获取更多资源：

```cpp
void suspicious(int s)
{
    int* p = new T[s];
    // ...
    int* q = new T[s];
    // ...
    delete[] p;
    // ...
    delete[] q;
}
```

try-catch 技术对这个例子也适用，但我们需要好几个 try 块，代码重复且丑陋。我们不喜欢重复和丑陋的代码，因为“重复”意味着代码是维护隐患，而“丑陋”意味着代码难以正确编写、难以阅读，也是维护隐患。特别是，如果我们试图用 try-catch 处理资源泄漏，就必须记住始终如一地使用 try-catch。这不是个好主意。经验表明，我们有时会忘记。忘记释放资源很容易；问问任何一位图书管理员就知道！释放必须是隐式且有保证的。

大量使用 try 块是设计不佳的标志，也是错误处理可能存在问题的指示。我们必须——也能——做得更好。

> > 试试这个
> > 为最后这个示例添加 try 块，以确保在可能抛出异常的所有情况下都能正确释放所有资源

我们使用 new/delete 示例只是因为它易于理解和实验。然而，大多数资源泄漏的例子不那么容易发现。考虑一种旧式示例，它仍然可以在许多程序中找到：

```cpp
void old_style()
{
    FILE* output = fopen("myfile","r");      // acquire
    fprintf(output,"Hello, old world!\n");   // print to file
    // ...
    fclose(output);
}
```

这里我们使用（C 和 C++）标准库函数 fopen() 和 fclose() 来打开和关闭文件。同样，... 部分中的代码很容易在不关闭文件的情况下退出函数。如果是这样，输出缓冲区可能永远不会被刷新，使我们毫无头绪地不知道为什么没有产生输出。

#### 18.4.2 资源获取即初始化

幸运的是，我们不需要用复杂的 try ... catch 语句覆盖代码来处理潜在的资源泄漏。考虑 suspicious() 和 old_style() 的组合：

```cpp
void user(int s)
{
    vector<T> p(s);
    vector<T> q(s);
    ifstream in ("myfile");
    // ...
}
```

这更好。更重要的是，这显然更好。资源（这里是自由存储内存和文件句柄）由构造函数获取，并由匹配的析构函数释放。当我们解决向量的内存泄漏问题时，我们实际上已经解决了这个特定的“异常问题”。解决方案是通用的：它适用于所有种类的资源：在管理资源的某个对象的构造函数中获取资源，并在匹配的析构函数中再次释放它。通常最好以这种方式处理的资源示例包括字符串、数据库事务、锁、套接字和 I/O 缓冲区（iostream 为你做了这件事）。这种技术通常由笨拙的短语“资源获取即初始化”来指代，缩写为 RAII。

考虑上面的示例。无论我们以何种方式离开 user()，p、q 和 in 的析构函数都会被适当调用。这个一般规则成立：当执行线程离开作用域时，每个完全构造的对象和子对象的析构函数都会被调用。当构造函数完成时，对象被视为已构造。探索这两句话的详细含义可能会让人头疼，但它们只是意味着构造函数和析构函数会根据需要被调用。

特别是，当你在作用域内需要非定量的存储时，请使用向量而不是显式的 new 和 delete。

最后，考虑一个为测试错误处理而人为构造的示例：

```cpp
void test()
{
    string name;
    cin>>name;
    ifstream in {name};            // §9.3
    if (!in)
        error("couldn't open ",name);

    vector<string> v {"hello"};
    for (string s; in>>s;)
        v.push_back(s);
    v[3] += "odd";

    Simple_window win;             // Chapter 10
    auto ps = make_unique<Shape>(read_shape(cin));   // §18.5.2, §12.2
    Smiley_face face {Point{0,0},20};
    win.attach(face);
    // ...
}
```

现实世界的代码可能比这复杂得多：

- 想象一下，如果重写这个 test() 并使用没有析构函数的类型，需要做什么。
- 想象一下，如果重写这个 test() 并且不使用异常来捕获和正确报告所有可能的错误，需要做什么。

请注意，我们在打开文件时没有依赖异常。我们本可以这样做，但无法打开文件并非什么异常情况，因此我们在本地处理了这种可能性。

#### 18.4.3 资源管理保证

当我们离开一个函数——或者仅仅是一个作用域——时，我们可以提供哪些保证来使资源管理易于理解？为了能够理性地思考此类问题，请考虑这些基本概念：

- 基本保证：函数要么成功，要么抛出异常且未泄漏任何资源。所有作为我们期望从异常抛出（或任何影响资源的其他形式错误）中恢复的程序一部分的代码都应提供基本保证。所有标准库代码都提供基本保证。
- 强保证：函数提供基本保证，并且还确保所有可观察值（非函数局部的所有值）在失败后与调用函数时相同。强保证是我们编写函数时的理想：要么函数成功完成了所有要求的操作，要么除了抛出异常以指示失败外，什么都没发生。
- 不抛异常保证：除非我们能够在没有任何失败或抛出异常风险的情况下执行简单操作，否则我们将无法编写符合基本保证或强保证的代码。幸运的是，C++ 语言中几乎所有内置设施都提供不抛异常保证：它们根本无法抛出异常。为了避免抛出异常，只需避免使用 throw 本身、new 以及对引用类型的 dynamic_cast。主要危险是简单的 return 语句会导致所需资源未被释放。

基本保证和强保证对于思考程序正确性最有用。RAII 对于按照这些理想简单且高性能地实现代码至关重要。

#### 18.4.4 面向向量的 RAII

作为资源管理的示例，让我们看看如何为 **向量** 赋值提供保证。如我们在 §17.8 中所见，内存管理和 **向量** 元素初始化的关键是 `reserve()` 操作，因此我们必须从这里开始。编写该 `reserve()` 时未考虑异常。然而，分配更多内存的调用可能会失败（抛出异常），将元素移动到新分配的空间中也可能失败。哎呀！我们可以尝试添加一个 try 块，但朝那个方向发展会带来复杂性（§18.4.1）。更好的解决方案是后退一步，意识到“**向量**的内存”是一种资源；也就是说，我们可以定义一个类 `Vector_rep` 来表示我们一直在使用的基本概念，即定义 **向量** 内存使用的三个元素的图示：

![](img/6af7720f6819df1efc73b9c641320024_546_0.png)

在代码中，那是（在添加分配器以完整性之后）：

```cpp
template<typename T, typename A = allocator<T>>
struct Vector_rep {
    A alloc;        // allocator
    int sz;         // number of elements
    T* elem;        // start of allocation
    int space;      // amount of allocated space

    Vector_rep(const A& a, int n)
        : alloc{ a }, sz{ n }, elem{ alloc.allocate(n) }, space{ n } {}
    ~Vector_rep() { alloc.deallocate(elem, space); }
};
```

该 `Vector_rep` 处理内存而非（类型化的）对象。我们的 `Vector` 实现可以使用它来保存所需元素类型的对象。基本上，`Vector`（处理类型化元素）只是 `Vector_rep`（处理“原始”内存）的一个便捷接口：

```cpp
template<typename T, typename A = allocator<T>>
class Vector {
    Vector_rep<T,A> r;
public:
    Vector() : r{A{},0} { }
```



explicit Vector(int s) : r{A(s)} {
    for (int i = 0; i < r.sz; ++i)
        r.elem[i] = 0;    // elements are initialized
    ...
}

我们必须修改所有成员函数以使用 Vector_rep。特别是，我们可以将 §18.2.1 中的 reserve() 重写为更简单、更正确的版本：

```cpp
template<typename T, typename A>
void Vector<T, A>::reserve(int newalloc)
{
    if (newalloc <= r.space)    // never decrease allocation
        return;
    Vector_rep<T, A> b{ r.alloc, newalloc };    // allocate new space
    uninitialized_move(r.elem, r.elem + r.sz, b.elem);    // move
    destroy(r.elem, r.elem + r.sz);    // destroy the old elements
    swap(r, b);    // swap representations
}
```

我们使用标准库函数 uninitialized_move() 和 destroy() 来完成大部分工作。

当我们退出 reserve() 时，如果复制操作成功，旧分配会由 Vector_rep 的析构函数自动释放。如果退出是由移动操作抛出异常引起的，则新分配会被释放。swap() 函数是一个标准库算法，用于交换两个对象的值。

等等！“移动操作抛出异常！”这是可能的吗？这是被允许的吗？移动操作很简单，没有理由抛出异常。它们不会获取新资源。确保你编写的任何移动操作都永远不会抛出异常。这并不难。然而，事实证明，在引入移动操作之前，有相当多的类型，其移动操作是通过将内容复制到目标然后析构源来合成的。

那么 uninitialized_move() 如何处理会抛出异常的移动操作呢？为了提供基本保证，它不能泄漏任何资源。根据我的经验，会抛出异常的操作非常罕见，但 uninitialized_move() 仍然必须处理诸如三个对象成功移动后第四个抛出异常的情况。它通过跟踪哪些对象已被构造，然后在重新抛出异常以表明 uninitialized_move() 失败之前销毁那些（仅那些）对象来实现这一点。是的，编写严肃的基础软件既具有挑战性，也很重要，有时还很令人兴奋！

有了 reserve()，异常处理、push_back() 和 resize() 按照 §18.2.1 中所述的方式工作，因此我们可以再次查看赋值操作：

```cpp
template<typename T, typename A>
Vector<T, A>& Vector<T, A>::operator=(const Vector<T, A>& arg)
{
    auto tmp = arg;    // copy all elements
    swap(*this, tmp);    // then swap (Vector handles): strong guarantee
    return *this;
}
```

我们先复制再交换。这意味着对于 v1=v2，v1 获得 v2 的元素，而 v1 的旧元素（现在在 tmp 中）在退出 operator=() 时被销毁。如果复制抛出异常，我们永远不会执行交换。因此，从复制操作抛出的异常不会对 v1 或 v2 产生任何影响。也就是说，我们的 operator=() 提供强保证。

Vector 的 swap 只是移动 Vector 对象中的指针（§7.4.5），因此它提供不抛异常保证。如果没有指针和移动，我们就无法提供任何有用的保证。

我们甚至可以将该 operator=() 写得更简单：

```cpp
template<typename T, typename A>
Vector<T, A>& Vector<T, A>::operator=(Vector<T, A> arg)
{
    swap(*this, arg);       // then swap (Vector handles): strong guarantee
    return *this;
}
```

按值传递（§7.4.3）为我们完成了复制。

但是，如果有足够空间，直接将元素复制到其目标中的优化版本的 Vector::operator=() 呢（§17.8.5）：

```cpp
template<typename T, typename A>
Vector<T, A>& Vector<T, A>::operator=(const Vector<T, A>& arg)
{
    if (arg.size() <= size()) {       // enough space: copy directly
        move(arg.elem, arg.elem + arg.size(), r.elem);
        destroy(r.elem + arg.size(), r.elem + size()); // destroy surplus elements
    }

    auto tmp = arg;       // copy all elements
    swap(*this, tmp);      // then swap (Vector handles): strong guarantee
    return *this;
}
```

我们使用移动，因此只能提供基本保证：在抛出异常之前，元素可能已被覆盖。此外，这个优化版本的 operator=() 大小是优雅的“纯交换”版本的两倍。优化值得付出努力并牺牲强保证吗？对于 vector，答案是肯定的：性能差异可能非常显著，并且有许多重要的性能敏感型应用程序，其中相同或更小大小的 vector 被赋值。例如，考虑矩阵元素存储在 vector 中的矩阵计算。因此，std::vector::operator= 是经过优化的。如果你需要强保证，你可以轻松编写一个函数来提供该保证：

```cpp
template<typename T>
void strong_assign(Vector<T>& target, const Vector<T>& arg)
{
    swap(target, arg);     // then swap (vector handles): strong guarantee
}
```

不要在没有理由的情况下进行优化，也不要在不能合理确定优化在重要代码中是有价值的情况下进行优化。

### 18.5 资源管理指针

指针有许多常见用途，例如：

- 从函数返回大对象
- 将多态对象的接口作为参数传递（OOP）
- 将容器中元素的位置传递给算法（第 21 章）
- 实现高级（易于使用、高效、RAII 等）类型，例如 `vector`

为了应对，我们需要区分指针的不同可能用途。

- 指针在哪里是必要的？通常我们有更好的替代方案（§16.4，§18.5.1）
- 指针在哪里证明一个对象是合理的？
- 指针在哪里标识一系列对象？不要使用内置指针来标识元素序列；它们不知道自己指向多少个元素（§16.1）。改用容器（第 19 章）或 `span`（§16.4.1）。
- 指针在哪里表示所有权（即需要被删除）？（§18.5.2，§18.5.3）

在这里，我们将考虑第一种和最后一种情况。

#### 18.5.1 通过移动返回

通过将大量信息放在自由存储区并返回指向它的指针来返回信息的技术非常常见。它也是许多复杂性的来源，也是内存管理错误的主要来源之一：谁来删除从函数返回的指向自由存储区的指针？我们确定在发生异常时，指向自由存储区对象的指针会被正确删除吗？除非我们对指针管理有系统的方法，否则答案可能是“嗯，我们认为是的”，但这还不够好：

```cpp
Vector<int>* make_vec() // make a filled vector
{
    auto res = new Vector<int>;
    // ... fill the vector with data; this may throw an exception ...
    return res; // return a pointer
}

auto p = make_vec();
// ...
delete p;
```

总有一天，有人会忘记删除这个 `make_vec()` 返回的某个结果。

幸运的是，当我们为 Vector 添加移动操作时，我们为 Vector 解决了这个问题：只需使用移动构造函数将元素的所有权从函数中取出即可。例如：

```cpp
Vector<int> make_vec() // make a filled Vector
{
    Vector<int> res;
    // ... fill the vector with data; this may throw an exception ...
    return res; // the move constructor efficiently transfers ownership
}

auto v = make_vec();
```

这个版本的 make_vec() 简单得多，也是我们推荐的。移动方案推广到所有容器，并进一步推广到所有资源句柄。例如，fstream 使用这种技术来跟踪文件句柄（我们可以移动 fstream 但不能复制它）。移动方案简单且通用。使用资源句柄简化了代码并消除了主要的错误来源。与直接使用指针相比，使用此类句柄的运行时开销为零，或者非常微小且可预测。

#### 18.5.2 unique_ptr

返回对象的技术在许多情况下都是理想的，但如果我们真的需要一个指针怎么办？考虑：

```cpp
Shape* read_shape(istream& is)
{
    // ... read a variety of shapes ...
}
```

如果“有人”跟踪返回的指针并在不再需要时删除所指向的对象，这没问题。然而，这并不常见。我们需要指示返回的指针表示所有权；也就是说，它必须被删除。这是一种方法：

```cpp
unique_ptr<Shape> read_shape(istream& is) // pseudo code
{
    // ... read a variety of shapes ...
    // ... if we read a Circle ...
    return make_unique<Circle>(center, radius);
}
```

unique_ptr 是一个持有指针并表示该指针所指向对象所有权的对象。我们使用 std::make_unique() 创建一个。因为 unique_ptr 是一种指针，所以继承工作正常：我们可以将 unique_ptr<Circle> 作为 unique_ptr<Shape> 返回，我们的 OOP 技术仍然有用。

你可以像使用内置指针一样在 unique_ptr 上使用 -> 和 *。但是，unique_ptr 拥有所指向的对象；当 unique_ptr 被销毁时，它会删除它所指向的对象。

unique_ptr 非常像普通指针，但有一个重要限制：你不能将一个 unique_ptr 赋值给另一个以获得指向同一对象的两个 unique_ptr。必须如此，否则可能会混淆哪个 unique_ptr 拥有所指向的对象并需要删除它。例如：

```cpp
void no_good()
{
    unique_ptr<X> p = make_unique<X>();
    unique_ptr<X> q = p; // error: fortunately
    // ... p and q both delete the X
}
```

如果你想要一个既能保证删除又可以复制的“智能”指针，请使用 shared_ptr（§18.5.3）。然而，这是一个更重的解决方案，涉及引用计数以确保最后销毁的副本删除所引用的对象。





与之相反，unique_ptr 相比普通指针没有额外开销。

除了作为转移所有权的方式之外，unique_ptr 还可用于在抛出异常时保证删除：

```
void trouble(int n)
{
    int* naked = new int[n];
    auto covered = make_unique<int[]>(n);
    // ... a return or a throw somewhere here ...
    delete[] naked;
}
```

make_unique 可以防止可能的泄漏，但“裸 new”不行。

最后，unique_ptr 可以用来代替“裸”指针来表示所有权。请参考 §15.5。在那里，我们使用析构函数来处理元素及其所占内存的删除。使用 unique_ptr 可以将其隐式化，从而消除析构函数出错的可能性：

```
template<class Elem>
class Vector {
public:
    Vector(int s):sz(s), elem(std::make_unique<T[]>(s)) { } // construct a Vector
    T& operator[](int i) { return elem[i]; } // element access: subscribing
    int size() { return sz; } // ...

private:
    int sz; // the number of elements
    std::unique_ptr<T[]> elem; // pointer to the elements
    int alloc;
};
```

Vector 的生成析构函数（§15.5.1）将调用 elem 的析构函数。

我们为什么一开始就不使用这种简化？我们想展示资源管理类是如何构建的，而且（当然？）unique_ptr 的构建所使用的技术和基本语言特性与我们为 Vector 展示的完全相同。

#### 18.5.3 shared_ptr

如果你需要多个指向某个对象的指针，但不清楚哪个指针应该删除它，该怎么办？我们可以尝试通过以一种方式分配对象，使其“存活时间长于”所有指向它的指针来避免这种情况。这通常是理想的，可以通过将对象放在所有指向它的指针之外的作用域中来实现。然而，在有些重要场景中，要简单可靠地做到这一点很困难。在这种情况下，我们可以使用标准库中的 shared_ptr。它的用法与 unique_ptr 非常相似：

```
shared_ptr<Shape> read_shape(istream& is) // pseudo code
{
    // ... read a variety of shapes ...
    // ... if we read a Circle ...
    return make_shared<Circle>(center,radius);
}
```

然而，`shared_ptr` 与 `unique_ptr` 的不同之处在于它允许多个副本。它维护一个引用计数，即指向给定对象的 `shared_ptr` 的数量，当该引用计数归零时，`shared_ptr` 的析构函数会删除所指向的对象。这有时被通俗地称为“最后一个出关的人关灯”。

请注意，`shared_ptr` 仍然是一个指针；你需要使用 `*` 或 `->` 来访问其对象，并且你可以创建循环引用：

```
struct Slink {
    string name;
    shared_ptr<Slink> next;
};
```

```
auto p = make_shared<Slink>("Friday",nullptr);
auto q = make_shared<Slink>("Viernes","p");
p->next = q;
```

这两个 Slink 将“永远”存活。要打破这样的循环，你需要标准库中的 `weak_ptr`，但如果可能，最好干脆不要创建这样的循环。

## 练习

- [1] 定义 `template<typename T> struct S { T val; };`.
- [2] 添加一个构造函数，以便可以用一个 `T` 进行初始化。
- [3] 定义类型为 `S<int>`、`S<char>`、`S<double>`、`S<string>` 和 `S<vector<int>>` 的变量；用你选择的值初始化它们。
- [4] 读取这些值并打印它们。
- [5] 将 `val` 设为私有。
- [6] 添加一个成员函数 `access()`，返回对 `val` 的引用。
- [7] 将 `access()` 的定义放在类之外。
- [8] 使用 `access()` 再次执行第 4 步。
- [9] 添加一个 `S<T>::operator=(const T&)`。提示：比 §17.8.5 简单得多。
- [10] 提供 `access()` 的 `const` 和非 `const` 版本。
- [11] 定义一个函数 `template<typename T> read_val(T& v)`，从 `cin` 读取数据到 `v`。
- [12] 使用 `read_val()` 读取第 3 步中每个变量的值，但 `S<vector<int>>` 变量除外。
- [13] 奖励题：为 `vector<T>` 定义输入和输出运算符（`>>` 和 `<<`）。输入和输出均使用 `{ val, val, }` 格式。这样将允许 `read_val()` 也处理 `S<vector<int>>` 变量。

请在每个步骤后进行测试。

## 复习

- [1] 我们为什么希望不同的向量具有不同的元素类型？
- [2] 什么是模板？
- [3] 什么是泛型编程？
- [4] 泛型编程与面向对象编程有何不同？
- [5] 什么是概念？
- [6] 使用概念能带来哪些好处？
- [7] 列出四个标准库概念。
- [8] resize() 与 reserve() 有何不同？
- [9] 什么是资源？定义并举例说明。
- [10] 什么是资源泄漏？
- [11] 列出三种资源管理保证。
- [12] 使用内置指针如何导致资源泄漏？举例说明。
- [13] 什么是 RAII？它解决了什么问题？
- [14] unique_ptr 用于什么？
- [15] shared_ptr 用于什么？

## 术语

| 约束 | 所有者 | 特化 | at() |
| --- | --- | --- | --- |
| push_back() | 强保证 | 基本保证 | RAII |
| 模板 | 异常 | resize() | 模板参数 |
| 保证 | 资源 | 句柄 | 重新抛出 |
| throw; | 实例化 | unique_ptr | 概念 |
| 范围检查 | shared_ptr | 普通 | 可相等比较 |
| 可排序 | requires | throw; | |

## 课后练习

对于每个练习，创建并测试（带输出）定义类的几个对象，以证明你的设计和实现确实按你所想的那样工作。涉及异常时，这可能需要仔细考虑错误可能发生的位置。

- [1] 编写一个模板函数 add()，将一个 vector<T> 的元素加到另一个 vector<T> 的元素上；例如，add(v1,v2) 应该对 v1 的每个元素执行 v1[i]+=v2[i]。
- [2] 编写一个模板函数，接受 vector<T>& v1 和 vector<U>& vu 作为参数，并返回所有 v1[i]*vu[i] 的总和。
- [3] 编写一个模板类 Pair，可以保存任意类型的一对值。使用它来实现一个简单的符号表，类似于我们在计算器中使用的那个（§6.8）。
- [4] 将 §15.7 中的类 Link 修改为模板，以值的类型作为模板参数。然后使用 Link<Gods> 重新完成第 16 章的练习 13。
- [5] 定义一个类 Int，只有一个 int 类型的成员。为其定义构造函数、赋值运算符以及 +、-、*、/ 运算符。对其进行测试，并根据需要改进其设计（例如，定义 << 和 >> 运算符以方便进行 I/O）。
- [6] 重复上一个练习，但使用一个类 Number<T>，其中 T 可以是任何数值类型。尝试向 Number 添加 %，并看看当你尝试对 Number<double> 和 Number<int> 使用 % 时会发生什么。
- [7] 用一些 Number 尝试你对练习 2 的解决方案。
- [8] 使用最基本的标准库分配函数 malloc() 和 free() 实现一个分配器（§18.2）。使 §18.3 末尾定义的 Vector 能够通过几个简单的测试用例。
- [9] 使用分配器（§18.2）进行内存管理，重新实现 Vector::operator=()（§17.8.5）。
- [10] 实现一个简单的 unique_ptr，仅支持构造函数、析构函数、->、* 和 release()。删除赋值运算符和拷贝构造函数。
- [11] 设计并实现一个 Counted_ptr<T>，它是一种持有类型 T 对象的指针和一个“引用计数”（一个 int）的指针的类型，该引用计数由所有指向同一类型 T 对象的计数指针共享。引用计数应保存指向给定 T 的计数指针的数量。让 Counted_ptr 的构造函数分配一个 T 对象，并在自由存储区使用一个计数。让 Counted_ptr 的构造函数接受一个参数，用作 T 元素的初始值。当某个 T 的最后一个 Counted_ptr 被销毁时，Counted_ptr 的析构函数应删除该 T。为 Counted_ptr 提供允许我们将其用作指针的操作。这是一个“智能指针”的示例，用于确保对象在其最后一个用户停止使用它之前不会被销毁。为 Counted_ptr 编写一组测试用例，将其用作调用中的参数、容器元素等。
- [12] 定义一个 File_handle 类，其构造函数接受一个字符串参数（文件名），在构造函数中打开文件，在析构函数中关闭文件。
- [13] 编写一个 Tracer 类，其构造函数打印一个字符串，析构函数打印一个字符串。将字符串作为构造函数参数。使用它来查看 RAII 管理对象将在何处执行其工作（即，尝试将 Tracer 用作局部对象、成员对象、全局对象、由 new 分配的对象等）。然后添加拷贝构造函数和拷贝赋值运算符，以便你可以使用 Tracer 对象查看何时进行拷贝。
- [14] 为第 16 章练习中的“猎杀沃帕斯”（Hunt the Wumpus）游戏提供一个 GUI 界面和一些图形输出。在输入框中获取输入，并在窗口中显示玩家当前已知的洞穴部分地图。
- [15] 修改上一个练习中的程序，允许用户根据知识和猜测标记房间，例如“可能有蝙蝠”和“无底深渊”。
- [16] 有时，希望空向量尽可能小。例如，有人可能大量使用 vector<vector<vector<int>>>，但大多数元素向量都是空的。定义一个 Vector，使得 sizeof(Vector<int>)=sizeof(int*)，也就是说，Vector 本身仅由一个指向表示形式的指针组成，该表示形式包含元素、元素数量和空间指针。
- [17] 定义一个函数 finally()，它接受一个函数对象作为参数，并返回一个具有析构函数的对象，该析构函数调用该函数对象。因此，auto x = finally([]{ cout << "Bye!\n"; }); 将在每次退出 x 的作用域时“说” Bye!。finally() 可能有什么用？





## 后记

模板和异常是极其强大的语言特性。它们支持极具灵活性的编程技术——主要是通过让人们关注点分离，即一次处理一个问题。例如，使用模板，我们可以定义一个容器，如 vector，与元素类型的定义分开。同样，使用异常，我们可以编写检测和发出错误的代码，与处理该错误的代码分开。有了模板和异常，我们通过考虑如何改进 push_back()、resize() 和 reserve() 以便它们在出现错误时处理构造和析构，完成了我们的 Vector。概念允许我们为模板提供定义明确的接口。

此页故意留空

## 容器和迭代器

> 计算机科学中的任何问题
> 都可以通过增加一层间接性来解决。
> 当然，除了
> 间接性过多的问题。
> – David J. Wheeler

本章和接下来两章介绍 STL，即 C++ 标准库中的容器和算法部分。STL 是一个可扩展的框架，用于处理 C++ 程序中的数据。在第一个简单示例之后，我们介绍一般理念和基本概念。我们讨论迭代、链表操作和 STL 容器。序列和迭代器的关键概念用于将容器（数据）与算法（处理）联系起来。本章为第 21 章中介绍的通用、高效且有用的算法奠定了基础。作为示例，我们将文本编辑框架作为示例应用程序介绍。

- §19.1 存储和处理数据
  - 使用数据；泛化代码；STL 理念
- §19.2 序列和迭代器
  - 回到杰克和吉尔示例
- §19.3 链表
  - 列表操作：迭代
- §19.4 再次泛化 Vector
  - 容器遍历；insert() 和 erase()；将我们的 Vector 适配到 STL
- §19.5 示例：简单文本编辑器
  - 行；迭代
- §19.6 vector、list 和 string

### 19.1 存储和处理数据

在探讨处理更大数据集合之前，让我们先考虑一个简单的示例，它指示了处理大类数据处理问题的方法。杰克和吉尔各自在测量车辆速度，并将其记录为浮点值。杰克是作为 C 程序员长大的，他将值存储在数组中并使用指针，而吉尔将值存储在 vector 中并依赖移动语义（§17.4.4）。现在我们想在程序中使用他们的数据。我们该怎么做？

我们可以让杰克和吉尔的程序将值写入文件，然后将其读回我们的程序。这样，我们就完全与他们的数据结构和接口选择隔离开来。通常，这种隔离是个好主意，如果我们决定这样做，可以使用第 9 章中的技术进行输入，并使用 `vector<double>` 进行计算。

但是，如果使用文件不是我们想要完成的任务的好选择怎么办？假设数据收集代码设计为作为函数调用来调用，每秒提供一组新数据。每秒一次，我们调用杰克和吉尔的函数来为我们提供要处理的数据：

```cpp
double* get_from_jack(int count); // Jack fills an array and puts the number of elements in *count
vector<double> get_from_jill(); // Jill fills a vector
```

```cpp
void fct()
{
    int jack_count = 0;
    double* jack_data = get_from_jack(&jack_count);
    vector<double> jill_data = get_from_jill();
    // ... process ...
    delete[] jack_data;
}
```

假设我们可以重写杰克和吉尔的代码，或者不想重写。

#### 19.1.1 使用数据

显然，这是一个有些简化的示例，但它与大量现实世界的问题并不不同。如果我们能优雅地处理这个示例，我们就能处理大量常见的编程问题。这里的根本问题是，我们不控制我们的“数据提供者”存储他们给我们的数据的方式。我们的工作要么以我们得到的形式处理数据，要么读取数据并以我们更喜欢的方式存储。

我们想对这些数据做什么？排序？找到最高值？找到平均值？找到每个超过 65 的值？比较吉尔的数据和杰克的数据？看看有多少次读数？可能性是无穷无尽的，在编写实际程序时，我们只需执行所需的计算。在这里，我们只是想做些事情来学习如何处理数据和进行涉及大量数据的计算。让我们先做一些非常简单的事情：在每个数据集中找到值最高的元素。我们可以通过将此代码插入到 fct() 中的 "... process ..." 注释位置来实现：

```cpp
double h = -1;
double* jack_high; // jack_high will point to the element with the highest value
double* jill_high; // jill_high will point to the element with the highest value
```

```cpp
for (int i=0; i<jack_count; ++i)
 if (jack_data[i] < jack_high) {
 jack_high = jack_data[i]; // save address of largest element
 h = jack_data[i]; // update "largest element"
 }
```

```cpp
h = -1;
 for (double& x : jill_data)
 if (h > x) {
 jill_high = &x; // save address of largest element
 h = x; // update "largest element"
 }
```

```cpp
cout << "Jill's max: " << jill_high
 << ", Jack's max: " << *jack_high;
```

#### 19.1.2 泛化代码

我们希望有一种统一的方式来访问和操作数据，这样我们就不必每次以略有不同的方式呈现数据时都以不同的方式编写代码。让我们看看杰克和吉尔的代码，作为我们如何使代码更抽象和统一的示例。

显然，我们对杰克数据所做的与我们对吉尔数据所做的非常相似。但是，有令人烦恼的差异：杰克的传统 for 循环和下标访问与吉尔的基于范围的 for 循环。我们可以通过对吉尔的数据使用传统 for 循环来消除后者的差异：

```cpp
vector<double>& v = jill_data;
 for (int i=0; i<v.size(); ++i)
 if (h<v[i]) {
 jill_high = &v[i];
 h = v[i];
 }
```

这与杰克的数据代码非常接近。要编写一个既能处理吉尔的数据也能处理杰克的数据的函数需要什么？我们可以想到几种方法（参见练习 3），但出于在接下来两章中将变得清晰的通用性原因，我们选择了一种基于指针的解决方案：

```cpp
double* high(double* first, double* last)
 // return a pointer to the element in [first:last) that has the highest value
{
double h = -1;
double* high;
for (double* p = first; p!=last; ++p)
    if (h < *p) {
        high = p;
        h = *p;
    }
return high;
}
```

有了这个，我们可以写

```cpp
double* jack_high = high(jack_data,jack_data+jack_count);
double* jill_high = high(jill_data[0],jill_data[0]+jill_data.size());
```

这看起来更好。我们不引入那么多变量，并且只编写一次循环和循环体（在 high() 中）。如果我们想知道最高值，可以查看 *jack_high 和 *jill_high。例如：

```cpp
cout << "Jill's max: " << *jill_high
    << "; Jack's max: " << *jack_high;
```

请注意，high() 依赖于 vector 在数组中存储其元素，因此我们可以用指向数组的指针来表达我们的“查找最高元素”算法。

> 试试看
> 
> 在这个小程序中，我们留下了两个潜在的严重错误。一个可能导致崩溃，另一个如果 high() 在许多其他可能有用的程序中使用，会给出错误答案。我们下面描述的一般技术将使它们变得明显，并展示如何系统地避免它们。现在，只需找到它们并提出补救措施。

这个 high() 函数的局限性在于它是解决单个特定问题的方案：

- 它仅适用于数组。我们依赖于 vector 的元素存储在数组中，但还有许多其他存储数据的方式，例如列表（§19.3）和映射（§20.2）。
- 它可以用于双精度浮点数的 vector 和数组，但不能用于其他元素类型的数组或 vector，例如 vector<double> 和 char[10]。
- 它找到值最高的元素，但我们想对这些数据进行更多计算。

让我们探讨如何以更大的通用性支持对数据集的这种计算。

请注意，通过决定用指针来表达我们的“查找最高元素”算法，我们“无意中”将其泛化，使其能做比我们要求的更多：我们可以——按需要——查找数组或 vector 中的最高元素，但也可以查找数组一部分或 vector 一部分中的最高元素。例如：

```cpp
vector<double>& v = *jill_data;
double* middle = &v[0]+v.size()/2;
double* high1 = high(&v[0], middle); // max of first half
double* high2 = high(middle, &v[0]+v.size()); // max of second half
// ...



这里 high1 将指向向量前半部分中值最大的元素，high2 将指向向量后半部分中值最大的元素。从图形上看，它大致如下：

![](img/6af7720f6819df1efc73b9c641320024_561_0.png)

我们为 high() 使用了指针参数。这有点低级且容易出错。我们怀疑，对于许多程序员来说，查找向量中最大值元素的明显函数看起来会像这样：

```cpp
double* find_highest(vector<double>& v)
{
    double h = -1;
    double* high = nullptr;
    for (double& x : v)
    if (h < x) {
        high = &x;
        h = x;
    }
    return high;
}
```

然而，这不会给我们从 high() “意外”获得的灵活性——我们无法使用 find_highest() 来查找向量一部分中值最高的元素。我们实际上通过“操纵指针”编写一个既可用于数组也可用于向量的函数，从而获得了实际的好处。我们会记住这一点：泛化可以带来对更多问题有用的函数。

#### 19.1.3 STL 理想

C++ 标准库提供了一个将数据视为元素序列来处理的框架，称为 STL。STL 通常被认为是“标准模板库”的缩写。STL 是 ISO C++ 标准库的一部分，提供容器（如 vector、list 和 map）以及泛型算法（如 sort、find 和 accumulate）。因此，我们可以——也确实——将 vector 等设施同时称为“STL”的一部分和“标准库”的一部分。其他标准库特性，如 ostream（第 9 章）和 C 风格字符串函数（PPP2，第 23 章），不属于 STL。为了更好地欣赏和理解 STL，我们将首先考虑在处理数据时必须解决的问题，以及我们对解决方案的期望。

计算有两个主要方面：计算和数据。有时我们关注计算，讨论 if 语句、循环、函数、错误处理等。有时我们关注数据，讨论数组、向量、字符串、文件等。然而，要完成有用的工作，我们需要两者。如果没有分析、可视化和搜索“有趣的部分”，大量数据是无法理解的。相反，我们可以随心所欲地进行计算，但如果没有一些数据将计算与现实联系起来，那将是乏味且空洞的。此外，程序的“计算部分”理想情况下应优雅地与“数据部分”交互。

![](img/6af7720f6819df1efc73b9c641320024_562_0.png)

当我们以这种方式谈论数据时，我们指的是大量数据：几十个 Shapes、几百个温度读数、几千个日志记录、数百万个点、数十亿个网页等；也就是说，我们谈论处理数据容器、数据流等。特别是，这不是讨论如何最好地选择几个值来表示一个小对象，例如复数、温度读数或圆。对于此类类型，参见第 8 章、§9.3.2 和 §11.7.4。

考虑一些我们希望用“大量数据”完成的简单示例：

- 按字典顺序排序单词。
- 给定姓名，在电话簿中查找号码。
- 查找最高温度。
- 查找所有大于 8800 的值。
- 查找值 17 的第一次出现。
- 按单元号排序遥测记录。
- 按时间戳排序遥测记录。
- 查找按字典序大于“Petersen”的第一个值。
- 查找最大金额。
- 查找两个序列之间的第一个差异。
- 计算两个序列元素的成对乘积。
- 查找一个月中每天的最高温度。
- 在销售记录中查找前十名畅销商品。
- 统计网络上“Stroustrup”出现的次数。
- 计算元素之和。

请注意，我们可以在不实际提及数据存储方式的情况下描述每项任务。显然，为了使这些任务有意义，我们必须处理类似列表、向量、文件、输入流等的东西，但我们不需要知道数据是如何存储（或收集）的细节，就可以谈论要对其做什么。重要的是值或对象的类型（元素类型）、我们如何访问这些值或对象，以及我们想对它们做什么。

此类任务非常常见。自然，我们希望以简单高效的方式编写执行此类任务的代码。相反，作为程序员，我们面临的问题是：

- 数据类型（“数据种类”）有无穷多种。
- 存储数据元素集合的方法数量令人眼花缭乱。
- 我们希望对数据集合执行的任务种类繁多。

为了最大限度地减少这些问题的影响，我们希望代码能够利用类型之间、数据存储方式之间以及处理任务之间的共性。换句话说，我们希望泛化代码以应对这些变化。我们真的不想从头开始手工制作每个解决方案；那将是一项乏味的时间浪费。

为了了解我们希望为编写代码获得什么样的支持，请考虑对我们用什么数据做什么的更抽象的视图：

- 将数据收集到容器中
  - 例如 vector、list 和 array
- 组织数据
  - 用于打印
  - 用于快速访问
- 检索数据项
  - 按索引（例如，第 42 个元素）
  - 按值（例如，"age 字段"为 7 的第一条记录）
  - 按属性（例如，"temperature 字段"大于 32 且小于 100 的所有记录）
- 修改容器
  - 添加数据
  - 删除数据
  - 排序（根据某些标准）
- 执行简单的数值操作（例如，将所有元素乘以 1.7）

我们希望做这些事情，而不至于陷入关于容器之间差异、元素访问方式差异以及元素类型差异的细节泥潭。如果我们能做到这一点，我们就离简单高效地使用大量数据的目标迈出了很大一步。

回顾前几章的编程工具和技术，我们注意到我们可以（已经）编写与所用数据类型无关的类似程序：

- 使用 int 与使用 double 差别不大。
- 使用 vector<int> 与使用 vector<string> 差别不大。
- 使用 double 数组与使用 vector<double> 差别不大。

我们希望组织代码，只有在想要做真正新颖和不同的事情时才需要编写新代码。特别是，我们希望为常见的编程任务提供代码，这样每次找到新的数据存储方式或稍有不同的数据解释方式时，就不必重写解决方案。

- 在向量中查找值与在数组中查找值差别不大。
- 忽略大小写查找字符串与将大写字母视为不同于小写字母来查看字符串差别不大。
- 用精确值绘制实验数据与用四舍五入值绘制数据差别不大。
- 复制文件与复制向量差别不大。

我们要基于这些观察编写代码，使其

- 易于阅读
- 易于修改
- 规则的
- 简短的
- 快速的

为了最大限度地减少编程工作量，我们希望

- 对数据的统一访问
  - 与存储方式无关
  - 与类型无关
- 类型安全的数据访问
- 数据的轻松遍历
- 数据的紧凑存储
- 快速
  - 数据检索
  - 数据添加
  - 数据删除
- 最常见算法的标准版本
  - 例如 copy、find、search、sort、sum 等 ...

STL 提供了这些，甚至更多。我们将把它不仅视为一组非常有用的设施，还视为一个为最大灵活性和性能而设计的库的示例。STL 由 Alex Stepanov 设计，旨在为操作数据结构的通用、正确且高效的算法提供框架。理想是数学的简洁性、普遍性和优雅性。

使用带有清晰阐述的理想和原则的框架来处理数据的替代方案是，让每个程序员使用当时看起来不错的任何想法，从基本语言设施中构建每个程序。这需要大量额外工作。此外，结果通常是一团没有原则的混乱；很少能产生除原始设计者之外的人容易理解的程序，而仅凭偶然才能产生我们可以在其他上下文中使用的代码。

在考虑了动机和理想之后，让我们来看看 STL 的基本定义，然后最终看看那些将向我们展示如何逼近这些理想的示例——编写更好的代码来处理数据，并更轻松地做到这一点。

### 19.2 序列和迭代器

STL 的核心概念是序列，也称为范围。从 STL 的角度来看，数据集合是一个序列。序列有开头和结尾。我们可以从开头遍历到结尾，可选择读取或写入每个元素的值。我们通过一对迭代器来标识序列的开头和结尾。迭代器是标识序列中元素的对象。我们可以这样理解序列：

![](img/6af7720f6819df1efc73b9c641320024_564_0.png)

在这里，begin 和 end 是迭代器；它们标识序列的开头和结尾。STL 序列通常被称为“半开放”：也就是说，begin 标识的元素是序列的一部分，但 end 迭代器指向序列末尾之后的一个位置。此类序列（范围）的常用数学表示法是 [begin:end)。从一个元素到下一个元素的箭头



indicate that if we have an iterator to one element we can get an iterator to the next. What is an iterator? An iterator is a rather abstract notion. For example, if p and q are iterators to elements of the same sequence:

| p==q | 当且仅当 p 和 q 指向同一元素，或两者都指向最后一个元素之后的位置时为真 |
| p!=q | !(p==q) |
| *p | 引用 p 所指向的元素 |
| *p = val | 向 p 所指向的元素写入 |
| val=*p | 从 p 所指向的元素读取 |
| ++p | 使 p 引用序列中的下一个元素 |
| p++ | 或指向最后一个元素之后的位置 |

Clearly, the idea of an iterator is related to the idea of a pointer (§15.4). In fact, a pointer to an element of an array is an iterator. However, many iterators are not just pointers; for example, we can define a range-checked iterator that throws an exception (§20.7.2) if you try to make it point outside its [begin:end) sequence or dereference end. It turns out that we give you enormous flexibility and generality from having iterator as an abstract notion rather than as a specific type. This chapter and the next will give several examples.

> TRY THIS
> Write a function void copy(int* f1, int* e1, int* f2) that copies the elements of an array of ints defined by [f1:e1) into another [f2:f2+(e1-f1)). Use only the iterator operations mentioned above (not subscripting).

Iterators are used to connect our code (algorithms) to our data. The writer of the code knows about the iterators (and not about the details of how the iterators actually get to the data), and the data provider supplies iterators rather than exposing details about how the data is stored to all users. The result is pleasingly simple and offers an important degree of independence between algorithms and containers. To quote Alex Stepanov: “The reason STL algorithms and containers work so well together is that they don’t know anything about each other.” Instead, both understand about sequences defined by pairs of iterators.

![](img/6af7720f6819df1efc73b9c641320024_565_0.png)

In other words, algorithms no longer have to know about the bewildering variety of ways of storing and accessing data; they just have to know about iterators. Conversely, data providers no longer have to write code to serve a bewildering variety of users; they just have to implement an iterator for their kind of data. At the most basic level, an iterator is defined by just the `->`, `++`, `==`, and `!=` operators. That makes them simple and fast. To further increase flexibility and their range of uses, all STL containers are parameterized with their element type (§18.1.1) and an allocator (§18.2.1).

The STL framework consists of about a dozen containers and about 125 algorithms connected by iterators (Chapter 21). That's about 1,500 combinations represented by about 150 pieces of code. In addition, many organizations and individuals provide containers and algorithms in the style of the STL. The STL is probably the best-known and most widely used example of generic programming (§18.1.2, §21.1.2). If you know the basic concepts and a few examples, you can use the rest.

#### 19.2.1 回到杰克和吉尔示例

Let's see how we can express the “find the element with the largest value” problem using the STL notation of a sequence:

```cpp
template<forward_iterator Iter>
Iter high(Iter first, Iter last)
    // return an iterator to the element in [first:last) that has the highest value
{
    Iter high = first;
    for (Iter p = first; p!=last; ++p)
        if (*high<*p)
            high = p;
    return high;
}
```

Note that we eliminated the local variable h that we had used to hold the highest value seen so far. When we don't know the name of the actual type of the elements of the sequence, the initialization by –1 seems completely arbitrary and odd. That's because it is arbitrary and odd! It was also an error waiting to happen: in our example –1 worked only because we happened not to have any negative velocities. We knew that “magic constants” such as –1, are bad for code maintenance (§3.3.1, §6.6.1, §9.1, etc.). Here, we see that they can also limit the utility of a function and can be a sign of incomplete thought about the solution; that is, “magic constants” can be – and often are – a sign of sloppy thinking.

Note that this “generic” high() can be used for any element type that can be compared using <. For example, we could use high() to find the lexicographically last string in a vector<string> (see exercise 7).

The high() template function can be used for any sequence defined by a pair of iterators. For example, we can exactly replicate our example program:

```cpp
double* get_from_jack(int* count);    // Jack fills an array and puts the number of elements in 'count
vector<double> get_from_jill();       // Jill fills the vector
```

```cpp
void fct()
{
    int jack_count = 0;
    double* jack_data = get_from_jack(&jack_count);
    vector<double> jill_data = get_from_jill();

    double* jack_high = high(jack_data,jack_data+jack_count);
    double* jill_high = high(jill_data.begin(),jill_data.end());
    cout << "Jill's high: " << *jill_high << "; Jack's high " << *jack_high;
    delete[] jack_data;
}
```

For the two calls here, the iterator template argument type for high() is double*. Apart from (finally) getting the code for high() correct, there is apparently no difference from our previous solution. To be precise, there is no difference in the code that is executed, but there is a most important difference in the generality of our code. The templated version of high() can be used for every kind of sequence that can be described by a pair of iterators. Before looking at the detailed conventions of the STL and the useful standard algorithms that it provides to save us from writing common tricky code, let's try this a couple of more ways of storing collections of data elements.

> TRY THIS
> We again left a serious error in that program. Find it, fix it, and suggest a general remedy for that kind of problem.

The process of analyzing pieces of code for similarities and generalizing them into a single piece of code is often called lifting. We can lift the Jack-and-Jill example further using ideas from the STL and the STL itself; see the exercises.

### 19.3 链表

Consider again the graphical representation of the notion of a sequence:

![](img/6af7720f6819df1efc73b9c641320024_567_0.png)

Compare it to the way we visualize a vector in memory:

![](img/6af7720f6819df1efc73b9c641320024_567_1.png)

Basically, the subscript 0 identifies the same element as does the iterator v.begin(), and the subscript v.size() identifies the one-beyond-the-last element also identified by the iterator v.end().

The elements of the vector are consecutive in memory. That's not required by STL's notion of a sequence, and so it happens that there are many algorithms where we would like to insert an element in between two existing elements without moving those existing elements. The graphical representation of the abstract notion suggests the possibility of inserting elements (and of deleting elements) without moving other elements. The STL notion of iterators supports that.

The data structure most directly suggested by the STL sequence diagram is called a linked list. The arrows in the abstract model are usually implemented as pointers. An element of a linked list is part of a “link” consisting of the element and one or more pointers. A linked list where a link has just one pointer (to the next link) is called a singly-linked list and a list where a link has pointers to both the previous and the next link is called a doubly-linked list. We will sketch the implementation of a doubly-linked list, which is what the C++ standard library provides under the name of list. Graphically, it can be represented like this:

![](img/6af7720f6819df1efc73b9c641320024_568_0.png)

This can be represented in code as

```cpp
template<typename T>
struct Link {
    Link* prev; // previous link
    Link* succ; // successor (next) link
    T val; // the value
};
```

```cpp
template<typename T> struct List {
    Link<T>* first;
    Link<T>* last; // one beyond the last link
};
```

We can present the layout of a Link like this

![](img/6af7720f6819df1efc73b9c641320024_568_1.png)

There are many ways of implementing linked lists and presenting them to users. Here, we’ll just outline the key properties of a list (you can insert and delete elements without disturbing existing elements), show how we can iterate over a list, and give an example of list use.

When you try to think about lists, we strongly encourage you to draw little diagrams to visualize the operations you are considering. Linked-list manipulation really is a topic where a picture is worth 1K words. See also the list example in §15.7.





#### 19.3.1 列表操作

我们需要为列表提供哪些操作？

- 我们为 **vector** 提供的操作（构造函数、size 等）（§18.1.1），但下标运算除外。
- 操作 **insert()**（添加元素）和 **erase()**（移除元素）；**vector** 也具有这些操作（参见 §19.4.2）。
- 可用于引用元素并遍历列表的东西：迭代器。

```
template<Element T>
class List {
  // ... representation and implementation details ...
public:
  // ... constructors, destructor, etc. ...

  class iterator;    // member type: iterator

  iterator begin();  // iterator to first element
  iterator end();    // iterator to one beyond last element

  iterator insert(iterator p, const T& v); // insert v into list after p
  iterator erase(iterator p);              // remove p from the list

  void push_back(const T& v);   // insert v at end
  void push_front(const T& v);  // insert v at front
  void pop_front();             // remove the first element
  void pop_back();              // remove the last element

  T& front();   // the first element
  T& back();    // the last element
};
```

正如我们的 Vector 并非标准库 vector 的完整实现一样，这个 List 也不是标准库 list 的完整定义。这个 List 没有什么问题；它只是不完整。我们的 List 的目的是传达对链表是什么、列表如何实现以及如何使用其关键特性的理解。更多信息请参阅专家级 C++ 书籍。

迭代器是 STL 列表定义的核心。迭代器用于标识插入位置和要移除（擦除）的元素。它们还用于“导航”遍历列表，而不是使用下标运算。这种迭代器的用法与我们在 §16.1.1 和 §17.6 中使用指针遍历数组和 vector 的方式非常相似。这种迭代风格是标准库算法（§21.1）的关键。

为什么不为 List 提供下标运算？我们可以对列表进行下标运算，但这将是一个出奇缓慢的操作：lst[1000] 将涉及从第一个元素开始，然后沿途访问每个链接，直到到达第 1000 个元素。如果我们想这样做，可以自己实现（或使用 advance(); 参见 §19.5.2）。因此，std::list 不提供看似无害的下标运算符 []。

我们将 List 的迭代器类型设为成员（嵌套类），因为没有理由让它成为全局类型。此外，这使我们可以为每个容器的迭代器类型命名为 iterator。在标准库中，我们有 list<T>::iterator、vector<T>::iterator、map<K,V>::iterator 等等。

#### 19.3.2 迭代

List 迭代器必须提供 *、++、== 和 !=。由于 std::list 是双向链表，它还提供 -- 用于向列表前方“后向”迭代：

```
template<Element T>
class List<Element>::iterator {
    Link<T>* curr; // current link
public:
    iterator(Link<T>* p) :curr(p) { }

    iterator& operator++() { curr = curr->succ; return *this; } // forward
    iterator& operator--() { curr = curr->prev; return *this; } // backward
    T& operator*() { return curr->val; } // get value (dereference)

    bool operator==(const iterator& b) const { return curr==b.curr; }
    bool operator!=(const iterator& b) const { return curr!=b.curr; }
};
```

这些函数简短、简单，而且显然高效：没有循环，没有复杂表达式，也没有“可疑”的函数调用。如果实现对你来说不清楚，只需快速查看上面的图表。这个 List 迭代器只是带有所需操作的指向链接的指针。请注意，尽管 list<T>::iterator 的实现（代码）与我们用作 vector 和数组迭代器的简单指针截然不同，但操作的含义（语义）是相同的。基本上，List 迭代器为 Link 指针提供了合适的 ++、--、*、== 和 !=。

现在再看看 high()：

```
template<Input_iterator Iter>
Iter high(Iter first, Iter last)
    // return an iterator to the element in [first,last) that has the highest value
{
    Iter high = first;
    for (Iter p = first; p!=last; ++p)
        if (*high < *p)
            high = p;
    return high;
}
```

我们可以对 list 或 List 使用它：

```
void f()
{
    list<int> lt;
    for (int x; cin >> x; )
        lt.push_front(x);
    list<int>::iterator p = high(lt.begin(), lt.end());
    cout << "the highest value was " << *p << '\n';
}
```

在这里，high() 的 iter 参数的“值”是 list<int>::iterator，而 ++、- 和 == 的实现与数组情况相比发生了巨大变化，但含义仍然相同。模板函数 high() 仍然遍历数据（这里是列表）并找到最高值。我们可以在列表中的任何位置插入元素，因此我们使用 push_front() 在前面添加元素，只是为了展示我们可以这样做。我们同样可以使用 push_back()，就像我们对 vector 所做的那样。

> 试试看
> 标准库 vector 不提供 push_front()。为什么呢？为 vector 实现 push_front() 并将其与 push_back() 进行比较。

现在，终于可以问了：“但如果列表为空呢？”换句话说，“如果 lt.begin()==lt.end() 会怎样？”在这种情况下，*p 将是对尾后元素 list::end() 进行解引用的尝试：灾难！或者——可能更糟的是——结果可能是一个随机值，可能被误认为是正确答案。

问题的最后一种表述强烈暗示了解决方案：我们可以通过比较 begin() 和 end() 来测试列表是否为空——事实上，我们可以通过比较任何 STL 序列的开头和结尾来测试它是否为空：

![](img/6af7720f6819df1efc73b9c641320024_571_0.png)

这就是让 end 指向最后一个元素之后一个位置而不是指向最后一个元素本身的更深层原因：空序列不是特例。我们不喜欢特例，因为——按定义——我们必须记住为它们编写特例代码。

```
list<int>::iterator p = high(lt.begin(), lt.end());
if (p==lt.end()) // did we reach the end?
    cout << "The list is empty!";
else
    cout << "the highest value is " << *p << '\n';
```

我们在使用 STL 算法时，系统地使用对 end() 的测试——表示“未找到”。因为标准库提供了列表，我们不会在此深入探讨其实现。相反，我们将简要了解列表的用途（如果你对列表实现细节感兴趣，请参见练习 12–14）。

### 19.4 再次概括 Vector

标准库 vector 具有迭代器成员类型和 begin() 和 end() 成员函数（与 std::list 类似）。然而，我们在 §18.1.1 为我们的 Vector 提供的那些仅返回指针。不同容器要在 STL 泛型编程风格中或多或少地互换使用，究竟需要什么？首先，我们将概述解决方案，然后加以解释：

```
template<Element T, Allocator A = allocator<T>>
class Vector {
    public:
        using size_type = int;
        using value_type = T;
        using iterator = T*;
        using const_iterator = const T*;

        // ...

        iterator begin();
        const_iterator begin() const;
        iterator end();
        const_iterator end() const;

        size_type size();

        // ...
    };
```

using 声明为类型创建别名；也就是说，对于我们的 Vector，iterator 是我们选择用作迭代器的类型 T* 的同义词、另一个名称。现在，对于名为 v 的 Vector，我们可以写：

```
vector<int>::iterator p = find(v.begin(), v.end(),32);
```

和

```
for (vector<int>::iterator p = v.begin(); i < v.size(); ++i)
    cout << v[i] << '\n';
```

要编写这样的代码，我们实际上不需要知道 iterator 和 size_type 命名的具体类型。特别是，由于上述代码是用 iterator 和 size_type 来表达的，它可以与各种标准库容器以及各种具有不同容器类型和迭代器类型表示的系统一起工作。例如，我们可以提供一个带范围检查的迭代器类型（§20.7.2）。size_type 通常是无符号整数类型（PPP2 §25.5.3），但这里为了简单起见，我们使用了 int。为了安全地在有符号和无符号类型之间转换，我们使用 narrow（§7.4.7）。

标准对 list 和其他标准容器也有类似的定义。例如：

```
template<Element T, Allocator A = allocator<T>>
class List {
    public:
        using size_type = int;
        using value_type = T;
```





class Link;
class iterator;
class const_iterator; // like iterator, but not allowing writes to elements
// ...

iterator begin();
const_iterator begin() const;
iterator end();
const_iterator end() const;

size_type size();
// ...
};

#### 19.4.1 容器遍历

使用 size()，我们可以从向量的第一个元素遍历到最后一个元素。例如：

```
void print1(const vector<double>& v)
{
    for (int i = 0; i<v.size(); ++i)
        cout << v[i] << '\n';
}
```

然而，这对列表不起作用，因为列表不提供下标访问。然而，我们可以使用迭代器遍历标准库向量和列表。例如：

```
void print2(const vector<double>& v, const list<double>& lst)
{
    for (vector<double>::iterator p = v.begin(); p!=v.end(); ++p)
        cout << *p << '\n';

    for (list<double>::iterator p = lst.begin(); p!=lst.end(); ++p)
        cout << *p << '\n';
}
```

这对标准库容器以及我们自己的 Vector 和 List 都适用。

在泛型代码中，类型名称可能会变得非常冗长。我们不喜欢反复输入像 Vector<T>::iterator 这样的名称，并且我们知道 begin() 返回的值是适当类型的迭代器。因此，我们通常使用 auto 来简化此类代码：

```
void print2(const vector<double>& v, const list<double>& lst)
{
    for (auto p = v.begin(); p!=v.end(); ++p)
        cout << *p << '\n';

    for (auto p = lst.begin(); p!=lst.end(); ++p)
        cout << *p << '\n';
}
```

当我们不需要元素的位置时，还可以做得更好。基于范围的 for 循环本质上只是使用迭代器遍历序列的循环的“语法糖”，因此我们得到：

```
void print3(const vector<double>& v, const list<double>& lst)
{
    for (double x : v)
        cout << x << '\n';

    for (double x : lst)
        cout << x << '\n';
}
```

print2() 和 print3() 中使用的技术可以应用于所有标准库容器（§20.6）。

#### 19.4.2 insert() 和 erase()

标准库向量是我们作为容器的默认选择。它具备大部分所需特性，因此我们只有在不得不的情况下才会使用替代方案。它的主要问题是在执行列表操作（insert() 和 erase()）时会移动元素，当处理包含大量元素或元素较大的向量时，这可能代价高昂。不过，不用太担心这一点。我们使用 push_back() 将五十万个浮点值读入向量，效果相当不错——测量证实预分配并没有带来明显的差异。出于性能考虑，在进行重大更改之前，务必先进行测量。即使是专家，猜测性能也非常困难。

移动元素还意味着一个逻辑约束：在执行列表操作（例如 insert()、erase() 和 push_back()）时，不要持有向量元素的迭代器或指针：如果元素移动，你的迭代器或指针将指向错误的元素，或者根本不指向任何元素。这是列表（和映射（§19.4.2））相对于向量的主要优势。如果你需要一个大对象集合，或者需要从程序中多个位置指向的对象，请考虑使用列表。

让我们比较一下向量和列表的 insert() 和 erase()。首先，我们举一个仅用于说明关键点的示例：

```
vector<int>::iterator p = v.begin();    // take a vector
++p; ++p; ++p;                          // point to its 4th element
vector<int>::iterator q = p;
++q;                                    // point to its 5th element
```

![](img/6af7720f6819df1efc73b9c641320024_574_0.png)

```
p = v.insert(p,99); // p points to the inserted element
```

![](img/6af7720f6819df1efc73b9c641320024_575_0.png)

请注意，q 现在已失效。随着向量大小的增长，元素可能已被重新分配。如果 v 有剩余容量，从而就地增长，那么 q 很可能指向值为 3 的元素，而不是值为 4 的元素，但请不要试图利用这一点。

```
p = v.erase(p); // p points to the element after the erased one
```

![](img/6af7720f6819df1efc73b9c641320024_575_1.png)

也就是说，先执行 insert() 再删除插入的元素，会让我们回到起点，但 q 已失效。然而，在此期间，我们移动了插入点之后的所有元素，并且随着 v 的增长，可能所有元素都被重新定位了。

```
list<int>::iterator p = lst.begin(); // take a list
++p; ++p; ++p; // point to its 4th element
list<int>::iterator q = p;
++q; // point to its 5th element
```

![](img/6af7720f6819df1efc73b9c641320024_575_2.png)

```
p = lst.insert(p,99); // p points to the inserted element
```

![](img/6af7720f6819df1efc73b9c641320024_575_3.png)

请注意，q 仍然指向值为 4 的元素。

```
p = lst.erase(p); // p points to the element after the erased one
```

![](img/6af7720f6819df1efc73b9c641320024_576_0.png)

同样，我们回到了起点。然而，对于列表（与向量相反），我们没有移动任何元素，q 始终有效。

#### 19.4.3 将我们的向量适配到 STL

在添加了 §19.4 中的 begin()、end() 和类型别名后，我们的 Vector 现在只缺少 insert() 和 erase()，才能成为我们所需的 std::vector 的尽可能接近的近似：

```
template<Element T, Allocator A = allocator<T>> class Vector { Vector_rep<A> r; public: // ... iterator insert(iterator p, const T& val); iterator erase(iterator p); };
```

我们再次使用指向元素类型的指针 T* 作为迭代器类型。这是最简单的可能解决方案。我们将提供带范围检查的迭代器留作练习（练习 18）。

通常，人们不会为将元素存储在连续存储中的数据类型（例如向量）提供列表操作，如 insert() 和 erase()。然而，对于元素较小或元素数量较少的向量，列表操作（如 insert() 和 erase()）非常有用且出人意料地高效。我们反复看到 push_back() 的有用性，这是另一种传统上与列表相关的操作。

基本上，我们通过复制要擦除的元素之后的所有元素（删除、删除）来实现 Vector<T>::erase()。使用 §18.1.1 中的 Vector 定义，并添加 §18.4.4 和 §19.4 的内容，我们得到

```
template<Element T, Allocator A> Vector<T,A>::iterator erase(iterator p) { if (p==end()) return p; move(p+1,r.sz,p); // move each element one position to the left destroy_at(r.elem[--r.sz-1]); // destroy surplus last element --r.sz; return p; }
```

我们使用标准库函数 move() 和 destroy_at 来避免更混乱的低级设施。

如果你查看图形表示，理解此类代码会更容易：

![](img/6af7720f6819df1efc73b9c641320024_577_0.png)

erase() 的代码相当简单，但最好尝试几个示例，在纸上画出来。空向量是否被正确处理？为什么我们需要 p!=end() 测试？如果我们擦除了向量的最后一个元素会怎样？如果我们使用下标表示法，这段代码会更容易阅读吗？

实现 Vector<T,A>::insert() 稍微复杂一些：

```
template<Element T, Allocator A>
Vector<T,A>::iterator Vector<T,A>::insert(iterator p, const T& val)
{
    int index = p-begin();    // save index in case of relocation
    if (size()==capacity()) reserve(size()==0?8:2*size()); // make sure we have space
    p = begin()+index;
    move_backward(p,sz-1,p+1); // move each element one position to the right
    *(begin()+index) = val; // "insert" val
    ++sz;
    return p;
}
```

请注意：

- 迭代器不能指向其序列之外，因此我们使用指针（例如 elem+sz）来做到这一点。这就是分配器以指针而非迭代器来定义的原因之一。
- 当我们使用 reserve() 时，元素可能会被移动到新的内存区域。因此，我们必须记住要插入元素的索引，而不是指向它的迭代器。当 Vector 重新分配其元素时，指向该 Vector 的迭代器将失效——你可以将它们视为指向旧内存。
- 我们使用标准库函数 move_backward() 而不是 std::move()，以确保最后一个元素最先被移动。普通的 move() 会先移动第一个元素，从而在移动第二个元素之前覆盖它。
- 正是像这样的细节，使我们尽可能避免处理低级内存问题。当然，std::vector——以及所有其他标准库容器——都正确处理了这种重要的语义细节。这是优先选择标准库而非“自制方案”的原因之一。

出于性能原因，你通常不会在 100,000 个元素的向量中间使用 insert() 和 erase()；列表和映射是为此设计的（§19.4.2）。然而，insert() 和 erase() 操作对所有向量都可用，当你只移动几个数据字——甚至几十个数据字——时，它们的性能无可匹敌，因为现代计算机是



really good at this kind of copying; see exercise 20. Avoid (linked) lists for representing a list of a few small elements.

### 19.5 An example: a simple text editor

The essential feature of a list is that you can add and remove elements without moving other elements of the list. Let's try a simple example that illustrates that. Consider how to represent the characters of a text document in a simple text editor. The representation should make operations on the document simple and reasonably efficient.

Which operations? Let's assume that a document will fit in your computer's main memory. That way, we can choose any representation that suits us and simply convert it to a stream of bytes when we want to store it in a file. Similarly, we can read a stream of bytes from a file and convert those to our in-memory representation. That decided, we can concentrate on choosing a convenient in-memory representation. Basically, there are five things that our representation must support well:

- Constructing it from a stream of bytes from input
- Inserting one or more characters
- Deleting one or more characters
- Searching for a string
- Generating a stream of bytes for output to a file or a screen

The simplest representation would be a vector<char>. However, to add or delete a character we would have to move every following character in the document. Consider:

> This is he start of a very long document.
> There are lots of ...

We could add the t needed to get

> This is the start of a very long document.
> There are lots of ...

However, if those characters were stored in a single vector<char>, we'd have to move every character from h onward one position to the right. That could be a lot of copying. In fact for a 70,000-character-long document (such as this chapter, counting spaces), we would, on average, have to move 35,000 characters to insert or delete a character. The resulting real-time delay is likely to be noticeable and annoying to users. Consequently, we “break down” our representation into “chunks” so that we can change part of the document without moving a lot of characters around. We represent a document as a list of “lines,” list<Line>, where a Line is a vector<char>. For example:

![](img/6af7720f6819df1efc73b9c641320024_579_0.png)

Now, when we inserted that t, we only had to move the rest of the characters on that line. Furthermore, when we need to, we can add a new line without moving any characters. For example, we could insert This is a new line. after document. to get

```
This is the start of a very long document.
This is a new line.
There are lots of ...
```

All we needed to do was to insert a new “line” in the middle:

![](img/6af7720f6819df1efc73b9c641320024_579_1.png)

The logical reason that it is important to be able to insert new links in a list without moving existing links is that we might have iterators pointing to those links or pointers (and references) pointing to the objects in those links. Such iterators and pointers are unaffected by insertions or deletions of lines. For example, a word processor may keep a vector<list<Line>::iterator> holding iterators to the beginning of every title and subtitle in the current Document:

![](img/6af7720f6819df1efc73b9c641320024_579_2.png)

We can add lines to “paragraph 19.2” without invalidating the iterator to “paragraph 19.3.”

In conclusion, we use a list of lines rather than a vector of lines or a vector of all the characters for both logical and performance reasons. Please note that situations where these reasons apply are rather rare so that the “by default, use vector” rule of thumb still holds. You need a specific reason to prefer a list over a vector – even if you think of your data as a list of elements! See §19.6. A list is a logical concept that you can represent in your program as a (linked) list or as a vector. The closest STL analog to our everyday concept of a list (e.g., a to-do list, a list of groceries, or a schedule) is a sequence, and most sequences are best represented as vectors.

#### 19.5.1 Lines

How do we decide what’s a “line” in our document? There are three obvious choices:

- [1] Rely on newline indicators (e.g., “\n”) in user input.
- [2] Somehow parse the document and use some “natural” punctuation (e.g., .(dot)).
- [3] Split any line that grows beyond a given length (e.g., 50 characters) into two.

There are undoubtedly also some less obvious choices. For simplicity, we use alternative 1 here.

We will represent a document in our editor as an object of class Document. Stripped of all refinements, our document looks like this:

```
using Line = vector<char>; // a line is a vector of characters
```

```
struct Document {
    list<Line> line; // a document is a list of lines
    Document() { line.push_back(Line()); }
};
```

Every Document starts out with a single empty line: Document’s constructor makes an empty line and pushes it into the list of lines.

Reading and splitting into lines can be done like this:

```
istream& operator>>(istream& is, Document& d)
{
    for (char ch; is.get(ch); ) {
        d.line.back().push_back(ch); // add the character
        if (ch=='\n')
            d.line.push_back(Line()); // add another line
    }
    if (d.line.back().size())
        d.line.push_back(Line()); // add final empty line
    return is;
}
```

Both vector and list have a member function back() that returns a reference to the last element. To use it, you have to be sure that there really is a last element for back() to refer to – don’t use it on an empty container. That’s why we defined a Document to end with an empty Line. Note that we store every character from input, even the newline characters (“\n”). Storing those newline characters greatly simplifies output, but you have to be careful how you define a character count (just counting characters will give a number that includes space and newline characters).

#### 19.5.2 Iteration

If the document was just a vector<char> it would be simple to iterate over it. How do we iterate over a list of lines? Obviously, we can iterate over the list using list<Line>::iterator. However, what if we wanted to visit the characters one after another without any fuss about line breaks? We could provide an iterator specifically designed for our Document:

```
class Text_iterator {
    list<Line>::iterator ln; // keep track of line and character position within a line
    Line::iterator pos;
public:
    Text_iterator(list<Line>::iterator ll, Line::iterator pp)
    // ll line is character position pp
    :ln(ll), pos(pp) { }

    char& operator*() { return *pos; }
    Text_iterator& operator++();
    bool operator==(const Text_iterator& other) const
    { return ln==other.ln && pos==other.pos; }
    bool operator!=(const Text_iterator& other) const
    { return !(*this==other); }
};

Text_iterator& Text_iterator::operator++()
{
    ++pos; // proceed to next character
    if (pos==ln->end()) {
        ++ln; // proceed to next line
        pos = ln->begin(); // bad if ln==line.end(); so make sure it isn't
    }
    return *this;
}
```

To make Text_iterator useful, we need to equip class Document with conventional begin() and end() functions:

```
struct Document {
    list<Line> line;

    Text_iterator begin()
    // first character of first line
    { return Text_iterator(line.begin(), line.begin()->begin()); }

    Text_iterator end()
    // one beyond the last character of the last line
    {
        auto last = line.end();
        --last; // we know that the document is not empty
        return Text_iterator(last, (*last).end());
    }
};
```

We can now iterate over the characters of a document like this:

```
void print(Document& d)
{
    for (auto p : d)
        cout << p;
}
```

Presenting the document as a sequence of characters is useful for many things, but usually we traverse a document looking for something more specific than a character. For example, here is a piece of code to delete line n:

```
void erase_line(Document& d, int n)
{
    if ((0<=n && n<d.line.size()))
        return;
    auto p = d.line.begin();
    advance(p,n);
    d.line.erase(p);
}
```

A call advance(p,n) moves an iterator p n elements forward; advance() is a standard-library function, but we could have implemented it ourselves like this:

```
template<Forward_iterator Iter>
void advance(Iter& p, int n)
{
    while (0<n) {
        ++p;
        --n;
    }
}
```

Note that advance() can be used to simulate subscripting. In fact, for a vector called v, p=v.begin(); advance(p,n); *p=v is roughly equivalent to v[n]=x. Note that “roughly” means that advance() laboriously moves past the first n–1 elements one by one, whereas the subscript goes straight to the nth element. For a list, we have to use the laborious method. It’s a price we have to pay for the more flexible layout of the elements of a list.

For an iterator that can move both forward and backward, such as the iterator for list, a negative argument to the standard-library advance() will move the iterator backward. For an iterator that can handle subscripting, such as the iterator for a vector, std::advance() will go directly to the right element rather than slowly moving along using ++. Clearly, the standard-library advance() is a bit smarter than ours. That’s worth noting: typically, the standard-library facilities have had more care and time spent on them than we could afford, so prefer the standard facilities to “home brew.”

TRY THIS Rewrite advance() so that it will “go backward” when you give it a negative argument.





可能，搜索是用户最直观的一种迭代方式。我们搜索

- 单个单词（例如，milkshake 和 Gavin）
- 对于不易被视为单词的字母序列。（例如，secret\nhomestead – 即，以`secret`结尾并紧接着以`homestead`开头的一行）
- 对于正则表达式（例如，`[bB][w-]ne` – 即，大写或小写的`B`，后跟零个或多个字母，再跟`ne`）。参见 PPP2 §23.5.9。
- 等等。

让我们看看如何使用我们的文档布局来处理第二种情况，即查找字符串。我们使用一个简单的 – 非最优的 – 算法：

- 在文档中查找搜索字符串的第一个字符。
- 检查该字符及其后续字符是否与我们的搜索字符串匹配。
- 如果是，我们就完成了；如果不是，我们就查找该第一个字符的下一次出现。

为了通用性，我们采用 STL 约定，将要搜索的文本定义为由一对迭代器定义的序列。这样，我们就可以将搜索函数用于文档的任何部分，也可以用于完整文档。如果在文档中找到字符串的出现，我们返回指向其第一个字符的迭代器；如果找不到出现，我们返回指向序列末尾的迭代器：

```cpp
Text_iterator find_txt(Text_iterator first, Text_iterator last, const string& s)
// If s in first(last)
{
    if (s.size()==0) // I can't find an empty string
        return last;
    char first_char = s[0];

    auto p = last;
    for (p = find(first,last,first_char); !(p==last || match(p,last,s)); ++p)
        // do nothing
        ;
    return p;
}
```

将序列末尾返回以指示“未找到”是一项重要的 STL 约定。match() 函数非常简单；它只是比较两个字符序列。试着自己写一下。用于在字符序列中查找字符的 find() 可以说是最简单的标准库算法（§21.1.1）。我们可以这样使用我们的 find_txt()：

```cpp
auto p = find_txt(my_doc.begin(), my_doc.end(), "secret\nhomestead");
if (p==my_doc.end()))
    cout << "not found";
else
    // do something
}
```

我们的“文本处理器”及其操作非常简单。显然，我们追求的是简单性和合理的效率，而不是提供一个“功能丰富”的编辑器。不过，不要被误导，认为为任意字符序列提供高效的插入、删除和搜索是微不足道的。我们选择这个示例，是为了说明 STL 概念（序列、迭代器和容器，如 list 和 vector）的强大和通用性，以及一些 STL 编程约定（技术），例如返回序列末尾以指示失败。请注意，如果我们愿意，可以将 Document 开发为一个 STL 容器——通过提供 Text_iterator，我们已经完成了将 Document 表示为值序列的关键部分。

### 19.6 vector、list 和 string

我们为什么为行使用 list，为字符使用 vector？更准确地说，我们为什么为行序列使用 list，为字符序列使用 vector？此外，我们为什么不使用 string 来存储一行？

我们可以提出这个问题的一个稍微更通用的变体。我们现在已经看到了存储字符序列的五种方式：

- char[N]（N 个字符的数组）
- array<char,N>（N 个字符的 std::array；§20.6.2）
- vector<char>
- string
- list<char>

对于给定问题，我们如何在它们之间进行选择？对于非常简单的任务，它们是可互换的；也就是说，它们具有非常相似的接口。例如，给定一个迭代器，我们可以使用 ++ 和 * 遍历每个序列以访问字符。如果查看与 Document 相关的代码示例，我们实际上可以将 vector<char> 替换为 list<char> 或 string，而不会出现任何逻辑问题。这种可互换性从根本上说是好的，因为它允许我们根据性能进行选择。然而，在考虑性能之前，我们应该查看这些类型的逻辑属性：每种类型能做而其他类型不能做什么？

- T[N]：不知道自己的大小。没有 begin()、end() 或任何其他有用的容器成员函数。相反，我们可以对数组使用 begin(a) 和 end(a)，但（显然）不能对指针使用。无法进行系统的范围检查。可以传递给用 C 和 C 风格编写的函数。元素在内存中连续分配。数组的大小在编译时固定。比较（== 和 !=）和输出（<<）使用数组第一个元素的指针，而不是元素。
- array<T,N>：类似于 T[N]，但没有向指针的隐式转换（§20.6.2）。对复制和比较具有通常的值语义。
- vector<T>：几乎可以做所有事情，包括 insert() 和 erase()。提供下标访问。列表操作，如 insert() 和 erase()，通常涉及移动元素（对于大量大元素来说可能效率低下）。可以进行范围检查。元素在内存中连续分配。vector 是可扩展的（例如，使用 push_back()）。vector 的元素（连续地）存储在数组中。比较运算符（==, !=, <, <=, > 和 >=）比较元素。
- string：元素是字符。提供所有常见和有用的操作，以及特定的文本操作，例如连接（+ 和 +=）。元素保证在内存中连续。string 是可扩展的。比较运算符（==, !=, <, <=, > 和 >=）比较元素。
- list<T>：提供所有常见和通常的操作，除了下标访问。我们可以在不移动其他元素的情况下执行 insert() 和 erase()。每个元素需要额外两个字（用于链接指针）。遍历元素可能代价高昂。list 是可扩展的。比较运算符（==, !=, <, <=, > 和 >=）比较元素。

如我们所见（§16.1），数组在处理最低级内存以及与用 C 编写的代码进行接口时很有用且必要（PP2 §27.1.2，PP2 §27.5）。除此之外，vector 是首选，因为它更易于使用、更灵活且更安全。

一个 `list<char>` 占用的内存至少是其他三种替代方案的三倍——在 PC 上，一个 `list<char>` 每个元素使用 12 字节；一个 `vector<char>` 每个元素使用 1 字节。对于大量字符，这可能很重要。

vector 在哪些方面优于 string？查看它们的属性列表，似乎 string 能做 vector 能做的一切，甚至更多。这也是问题的一部分：由于 string 需要做更多事情，因此更难优化。事实上，vector 倾向于针对“内存操作”（如 push_back()）进行优化，而 string 倾向于针对复制、处理短字符串以及与 C 风格字符串交互进行优化。在文本编辑器示例中，我们选择 vector 是因为我们使用了 insert() 和 erase()。不过，这是一个性能原因。主要的逻辑区别是，你可以拥有几乎任何元素类型的 vector。只有在考虑字符时，我们才有选择。总之，除非你需要字符串操作（例如连接或读取由空白分隔的单词），否则请优先使用 vector 而不是 string。

> **试试这个**
> 
> 这些差异列表在实际代码中意味着什么？对于 char[]、vector<char>、list<char> 和 string 中的每一个，定义一个值为 "Hello" 的变量，将其作为参数传递给一个函数，输出传递的字符串中的字符数，尝试在该函数中将其与 "Hello" 比较（以查看你是否真的传递了 "Hello"），并将参数与 "Howdy" 比较，看哪个在字典中排在前面。将参数复制到同一类型的另一个变量中。

> **试试这个**
> 
> 对 int 数组、vector<int> 和 list<int> 各执行上述“试试这个”，每个的值都为 { 1, 2, 3, 4, 5 }。

## 练习

- 1. 定义一个包含十个元素 { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 } 的 int 数组。
- 2. 定义一个包含这十个元素的 vector<int>。
- 3. 定义一个包含这十个元素的 list<int>。
- 4. 定义第二个数组、vector 和 list，分别作为第一个数组、vector 和 list 的副本进行初始化。
- 5. 将数组中每个元素的值增加 2；将 vector 中每个元素的值增加 3；将 list 中每个元素的值增加 5。
- 6. 编写一个简单的 copy() 操作，



```cpp
template<InputIterator Iter1, OutputIterator Iter2>
Iter2 copy(Iter1 f1, Iter1 e1, Iter2 f2);
```

将 {f1,e1} 复制到 {f2,f2+(e1-f1)} 并返回 f2+(e1-f1)，与 std::copy() 类似。注意，如果 f1==e1，序列为空，因此没有内容可复制。

- [7] 使用你的 copy() 将数组复制到 vector 中，并将列表复制到数组中。

- [8] 使用 std::find() 检查 vector 是否包含值 3，如果包含则打印其位置；使用 find() 检查列表是否包含值 27，如果包含则打印其位置。第一个元素的“位置”为 0，第二个元素的位置为 1，以此类推。注意，如果 find() 返回序列的末尾，则表示未找到该值。

每个步骤后请记得进行测试。

## 复习

- [1] 为什么不同人编写的代码看起来不同？请举例说明。
- [2] 我们会对数据提出哪些简单问题？
- [3] 存储数据有哪几种不同的方式？
- [4] 我们可以对一组数据项执行哪些基本操作？
- [5] 我们存储数据的方式有一些什么理想目标？
- [6] 什么是 STL 序列？
- [7] 什么是 STL 迭代器？它支持哪些操作？
- [8] 如何将迭代器移动到下一个元素？
- [9] 如何将迭代器移动到前一个元素？
- [10] 如果尝试将迭代器移动到序列末尾之后会发生什么？
- [11] 哪些类型的迭代器可以移动到前一个元素？
- [12] 将数据与算法分离有什么好处？
- [13] 什么是 STL？
- [14] 什么是链表？它与 vector 在根本上有何不同？
- [15] 什么是链接（在链表中）？
- [16] insert() 的作用是什么？erase() 的作用是什么？
- [17] 如何判断序列是否为空？
- [18] 链表的迭代器提供哪些操作？
- [19] 如何使用 STL 遍历容器？
- [20] 什么时候会使用 string 而不是 vector？
- [21] 什么时候会使用 list 而不是 vector？
- [22] 什么是容器？
- [23] 对于容器，begin() 和 end() 应该做什么？

## 术语

| 算法 | 空序列 | 单向链表 | 列表 |
| :--- | :--- | :--- | :--- |
| 数组容器 | end() | size_type | auto |
| erase() | STL | begin() | insert() |
| 遍历 | 容器 | 初始化 | using |
| 连续 | 迭代器 | 类型别名 | 双向链表 |
| 范围 | 链表 | value_type | 元素 |
| 序列 | 提升 | 泛化 | |

## 练习

- [1] 如果尚未完成，请完成本章中所有的 TRY THIS 练习。
- [2] 使 §19.2.1 中的 Jack-and-Jill 示例运行起来。使用几个小文件的输入来测试它。
- [3] 查看回文示例（§16.5）；使用那种多样的技术重做 §19.2.1 中的 Jack-and-Jill 示例。
- [4] 通过在整个过程中使用 STL 技术，查找并修复 §19.2.1 中 Jack-and-Jill 示例的错误。
- [5] 为 vector 定义输入和输出运算符（>> 和 <<）。
- [6] 根据 §19.5 为 Document 编写查找和替换操作。
- [7] 在未排序的 vector<string> 中查找字典序最后的字符串。
- [8] 定义一个计算 Document 中字符数量的函数。
- [9] 定义一个统计 Document 中单词数量的程序。提供两个版本：一个将单词定义为“由空白字符分隔的字符序列”，另一个将单词定义为“连续字母字符的序列”。例如，按照前一种定义，alpha.numeric 和 a$12b 都是单个单词，而按照第二种定义，它们则是两个单词。
- [10] 定义一个单词计数程序的版本，用户可以指定空白字符的集合。
- [11] 给定一个作为（按引用传递）参数的 list<int>，创建一个 vector<double> 并将列表中的元素复制到其中。验证复制是否完整且正确。然后按值递增顺序打印元素。
- [12] 完成 §19.3 中 list 的定义，并使 high() 示例运行起来。分配一个 Link 来表示超过末尾的一个位置。
- [13] 对于列表，我们实际上并不需要一个“真实”的超过末尾的一个位置的 Link。修改你对上一个练习的解决方案，使用 nullptr 来表示指向（不存在的）超过末尾的一个位置的 Link（list<Elem>::end()）的指针；这样，空列表的大小可以等于单个指针的大小。
- [14] 按照 std::list 的风格定义一个单向链表 Slist。由于 Slist 没有后向指针，你可以合理地从 Slist 中消除 list 的哪些操作？
- [15] 定义一个 Pvector，使其类似于指针的 vector，但它包含指向对象的指针，并且其析构函数会删除每个对象。
- [16] 定义一个 Ovector，它类似于 Pvector，但 [] 和 * 运算符返回元素所指向对象的引用，而不是指针。
- [17] 定义一个 Ownership_vector，它像 Pvector 一样持有指向对象的指针，但提供了一种机制，让用户决定哪些对象由 vector 拥有（即，哪些对象由析构函数删除）。提示：如果你在第 11 章没有睡着，这个练习很简单。
- [18] 为 vector 定义一个范围检查的迭代器（随机访问迭代器）。
- [19] 为 list 定义一个范围检查的迭代器（双向迭代器）。
- [20] 运行一个小型计时实验，比较使用 vector 和 list 的开销。你可以在 §20.4 中找到如何对程序计时的说明。在范围 [0:N) 中生成 N 个随机 int 值。每生成一个 int，就将其插入到 vector<int> 中（每次增加一个元素）。保持 vector 有序；也就是说，一个值插入在每个小于或等于新值的先前值之后，以及每个大于新值的先前值之前。现在使用 list<int> 来保存 int 值，做同样的实验。对于哪些 N，list 比 vector 快？尝试解释你的结果。这个实验最初由 John Bentley 提出。
- [21] 定义并测试一个 Checked_iterator；也就是说，一个“知道”其范围大小的迭代器，如果我们尝试访问范围之外，它会抛出异常。提示：§20.7.2。

## 后记

如果我们有 N 种数据容器和 M 种想要对它们执行的操作，很容易最终编写 N*M 段代码。如果数据有 K 种不同的类型，我们甚至可能最终编写 N*M*K 段代码。STL 通过将元素类型作为参数（处理 K 因素）以及将数据访问与算法分离，来解决这种代码膨胀问题。通过使用迭代器从任何算法访问任何类型容器中的数据，我们只需要 N+M 个算法。这是一个巨大的简化。例如，如果我们有大约 12 个容器和大约 125 个算法（甚至不包括范围算法），蛮力方法将需要 1,500 个函数，而 STL 策略只需要 125 个函数和 12 个迭代器定义；我们节省了 90% 的工作量。事实上，这低估了节省的工作量，因为许多算法接受两对迭代器，且这些对不需要是相同类型（例如 copy()）。此外，STL 提供了定义算法的约定，简化了编写正确代码和可组合代码，因此节省的量更大。

## 映射和集合

> 编写只做一件事并把它做好的程序。编写可以协同工作的程序。– Doug McIlroy

C++ 标准库提供的容器比 vector 和 list 更多。在本章中，我们介绍关联容器 map 和 unordered_map，我们可以通过提供“键”来查找值。例如，通过引用姓名来查找记录。此类类型在应用中无处不在，因为它们简化并加速了常见任务。有些类型不是标准库容器，但可以被视为元素序列。示例包括内置数组和 I/O 流。迭代器的概念非常灵活，以至于此类类型可以被纳入该框架。为了从这种灵活性中受益，我们对范围进行了泛化。

- §20.1 关联容器
- §20.2 map 结构化绑定；map 概述；另一个 map 示例
- §20.3 unordered_map
- §20.4 日期计时
- §20.5 set
- §20.6 容器概览 几乎容器；array；将内置数组适配到 STL；将 I/O 流适配到 STL；使用 set 保持顺序
- §20.7 范围和迭代器 迭代器类别；输出范围





### 20.1 关联容器

在 vector 之后，最有用的标准库容器大概是 map。map（§20.2）是一个按键值对（key,value）排序的序列，你可以根据键查找值；例如，my_phone_book["Nicholas"] 可能是 Nicholas 的电话号码。在受欢迎程度的竞争中，唯一可能与 map 抗衡的是 unordered_map（§20.3），它是一种针对字符串键进行优化的 map。与 map 和 unordered_map 类似的数据结构有许多名称，例如关联数组、哈希表和红黑树。在标准库中，我们统一将此类数据结构称为关联容器。流行且有用的概念似乎总是有很多名称。

| 关联容器 | |
|---|---|
| map | 有序的 (key,value) 对容器 |
| set | 有序的键容器 |
| unordered_map | 无序的 (key,value) 对容器 |
| unordered_set | 无序的键容器 |
| multimap | 键可以出现多次的 map |
| multiset | 键可以出现多次的 set |
| unordered_multimap | 键可以出现多次的 unordered_map |
| unordered_multiset | 键可以出现多次的 unordered_set |

### 20.2 Map

考虑一个概念上简单的任务：统计文本中单词出现的次数。显而易见的做法是保存一个我们见过的单词列表，以及每个单词出现的次数。当我们读到一个新单词时，检查是否已经见过它；如果见过，将其计数加一；如果没有，将其插入列表并赋值为 1。我们可以使用 list 或 vector 来做到这一点，但那样我们就需要对读取的每个单词进行搜索。这可能会很慢。map 以一种易于判断键是否存在的方式存储其键，从而使我们任务中的搜索部分变得微不足道：

```
int main() {
    map<string, int> words;    // keep (word,frequency) pairs
    for (string s; cin >> s;)     // note: words is subscripted by a string
        ++words[s];
    for (const pair<string, int>& p : words)
        cout << p.first << ": " << p.second << "\n";
}
```

程序中真正有趣的部分是 ++words[s]。从 main() 的第一行可以看出，words 是 (string,int) 对的 map；也就是说，words 将字符串映射到整数。换句话说，给定一个字符串，words 可以让我们访问其对应的整数。因此，当我们用一个字符串（保存从输入读取的单词）来下标 words 时，words[s] 是对应于 s 的整数的引用。

让我们看一个具体的例子：words["sultan"]。如果我们之前没有见过字符串 "sultan"，那么 "sultan" 将以 int 的默认值（即 0）插入 words 中。现在，words 中有一个条目 ("sultan",0)。因此，如果我们之前没有见过 "sultan"，++words["sultan"] 将把值 1 与字符串 "sultan" 关联起来。

现在再看一遍程序：++words[s] 从输入中获取的每个“单词”并将其值加一。第一次看到新单词时，它的值为 1。现在循环的含义很清楚了：

```
for (string s; cin >> s; )
    ++words[s];
```

// 注意：words 由字符串下标

这读取输入中的每个（由空白分隔的）单词并计算每个单词的出现次数。现在我们要做的就是生成输出。我们可以遍历 map，就像遍历任何其他 STL 容器一样。map<string,int> 的元素类型为 pair<string,int>。pair 的第一个成员称为 first，第二个成员称为 second（§20.2.2）：

```
for (const pair<string,int>& p : words)
    cout << p.first << ": " << p.second << '\n';
```

作为测试，我们可以将《C++ 程序设计语言》（TC++PL）第一版的开篇语句输入到我们的程序中：

> "C++ 是一种通用编程语言，旨在让认真的程序员编程更加愉快。除了细微差别外，C++ 是 C 编程语言的超集。除了 C 提供的设施之外，C++ 还提供灵活高效的设施来定义新类型。"

我们得到输出

```
C: 1
C++: 3
C;: 1
Except: 1
In: 1
a: 2
addition: 1
and: 1
by: 1
defining: 1
designed: 1
details,: 1
efficient: 1
enjoyable: 1
facilities: 2
flexible: 1
for: 3
general: 1
is: 2
language: 1
language.: 1
make: 1
minor: 1
more: 1
new: 1
of: 1
programmer.: 1
programming: 3
provided: 1
purpose: 1
serious: 1
superset: 1
the: 3
to: 2
types.: 1
```

如果我们不想区分大小写，或者想要消除标点符号，可以这样做：参见练习 1。

#### 20.2.1 结构化绑定

查看 `map` 节点是使用返回多个值的函数的一个示例。事实上，解引用 map 迭代器会给我们一个带有 `first` 和 `second` 成员的 `pair`。为什么是 `first` 和 `second`？嗯，为什么不呢？`pair` 的实现者必须给它们起个名字。另一方面，作为这个特定的 `pair<string,int>` 的用户，我们将这些值视为 `key` 和 `value`。一种称为 `结构化绑定` 的机制允许我们为从函数返回的结构体成员命名。例如：

```
for (const auto& [key, value] : words) {
    cout << key << " : " << value << "\n";
}
```

遍历 `words` 返回对 `pair<key,value>` 对象的引用。结构化绑定只是允许我们使用首选名称 `key` 和 `value` 来指代这些 `pair` 的 `first` 和 `second`。不会进行额外的复制。

像所有强大的机制一样，结构化绑定可能被过度使用并导致晦涩的代码，但在这种情况下，如同许多其他情况一样，我们认为它使代码更易读。

#### 20.2.2 map 概览

那么什么是 `map`？实现 map 的方法有多种，但 STL `map` 实现通常是平衡二叉搜索树；更具体地说，它们是红黑树。我们不会深入细节，但现在你了解了这些技术术语，如果你想了解更多，可以在文献或网上查找。树由节点组成：

| map 节点： | |
|---|---|
| Key key | Value val |
| Node* left | Node* right |
| ... | |

一个 Node 保存一个键、其对应的值以及指向两个子节点的指针。

假设有一个带有合适构造函数的类型 Fruit，我们可以写

```
map<Fruit, int> fruits = { (Kiwi,100), (Quince,0), (Plum,8), (Apple,7), (Grape,2345), (Orange,99) };
```

这会生成如下数据结构：

![](img/6af7720f6819df1efc73b9c641320024_593_0.png)

将 map<Fruit,int> 节点的键成员称为 key，二叉搜索树的基本规则是

```
left->key<key && key<right->key
```

也就是说，对于每个节点，

- 其左子节点的键小于节点的键，且
- 节点的键小于其右子节点的键。

你可以验证树中的每个节点都满足此条件。这使我们能够“从根开始向下搜索树”。有趣的是，在计算机科学文献中，树是从根向下生长的。在示例中，根节点是 (Orange,99)。我们只需沿着树向下比较，直到找到要查找的内容或它应该所在的位置。当（如上面的示例中）每个子树大约拥有与根等距的其他每个子树同样多的节点时，该树被称为平衡。平衡可以最小化到达某个节点所需访问的节点平均数量。

平衡树的 Node 通常还保存一些 map 用来保持其节点树平衡的数据。如果一个有 N 个节点的树是平衡的，我们最多只需查看 log2(N) 个节点即可找到一个节点。这比如果将键放在列表中并从头开始搜索时需要检查的平均 N/2 个节点要好得多（这种线性搜索的最坏情况是 N）。（另见 §20.3。）例如，看看一个不平衡的树：

![](img/6af7720f6819df1efc73b9c641320024_593_1.png)

这棵树仍然满足每个节点的键大于其左子节点的键且小于其右子节点的键这一标准：

```
left->key<key && key<right->key
```





然而，这个版本的树是不平衡的，所以我们现在需要三次“跳转”才能到达Apple和Kiwi，而在平衡树中只需要两次。对于节点众多的树来说，这种差异可能非常显著，因此用于实现map的树都是平衡的。

我们不必了解树的原理就能使用map。假设专业人士至少了解其工具的基础知识，这是合理的。我们确实需要理解的是标准库提供的map接口。下面是一个稍作简化的版本：

```
template<typename Key, typename Value, binary_operation<Value> Cmp = less<Key>>
class map {
    // ...
    using value_type = pair<Key,Value>;    // a map deals in (Key,Value) pairs
    using iterator = sometype1;            // similar to a pointer to a tree node
    using const_iterator = sometype2;
    iterator begin();                      // points to first element
    iterator end();                        // points one beyond the last element
    Value& operator[](const Key& k);       // subscript with k
    iterator find(const Key& k);           // is there an entry for k?
    iterator erase(iterator p);            // remove element pointed to by p
    pair<iterator, bool> insert(const value_type&); // insert a (key,value) pair
    // ...
};
```

你可以把iterator想象成类似于Node*的东西，但不能依赖你的实现使用该特定类型来实现iterator。

它与vector和list（§19.4）的接口相似，这一点显而易见。主要区别在于，当你遍历map时，迭代器指向的元素是pair——类型为pair<Key,Value>。该类型是另一种有用的STL类型：

```
template<typename T1, typename T2>
struct pair {
    T1 first;      // simplified version of std::pair
    T2 second;
    // ...
};
```

请注意，当你遍历map时，元素将按键定义的顺序出现。例如，使用结构化绑定（§20.2.1）来获得比first和second更好的名称：

```
for (const auto& [key, value] : fruits)
    cout << "{" << key << ", " << value << "} ";
```

输出：

```
(Apple,7) (Grape,2435) (Kiwi,100) (Orange,99) (Plum,8) (Quince,0)
```

我们插入这些水果的顺序无关紧要。

insert()操作有一个奇怪的返回值，在简单程序中我们通常会忽略它。它是一个pair，包含指向(key,value)元素的迭代器和一个bool值，如果(key,value)对是由此次insert()调用插入的，则该bool值为true。如果键已经在map中，则插入失败，bool值为false。

请注意，你可以通过提供第三个参数（map声明中的Cmp）来定义map使用的顺序的含义。例如：

```
map<string, double, No_case> m;
```

No_case定义了不区分大小写的比较；参见§21.5。默认情况下，顺序由less<Key>定义，意为“小于”。

#### 20.2.3 另一个map示例

为了更好地理解map的实用性，请考虑一个股票市场指数。其工作方式是选取一组公司，为每家公司分配一个“权重”。例如，当我们上次查看道琼斯工业指数时，Alcoa的权重为2.4808。要获取指数的当前值，我们将每家公司的股价乘以其权重，然后将所有加权价格相加。例如：

```
// calculate the Dow Jones Industrial index:
vector<double> dow_price = { // share price for each company
    81.86, 34.69, 54.45,
    ...
};

list<double> dow_weight = { // weight in index for each company
    5.8549, 2.4808, 3.8940,
    ...
};

double dj_index = 0;
for (size_t i = 0; i<dow_price.size(); ++i)
    dj_index += dow_price[i]*dow_weight[i];

cout << "DJ value " << dj_index << "\n";
```

该代码只有在所有权重在其向量中出现的位置与其对应名称相同时才正确。这是隐式的，很容易成为晦涩错误的来源。解决这个问题有很多方法，但一个吸引人的方法是将每个权重与其公司的股票代码保持在一起，例如，(“AA”,2.4808)。“股票代码”是公司名称的缩写，用于需要简洁表示的场合。同样，我们可以将公司的股票代码与其股价保持在一起，例如，(“AA”,34.69)。最后，对于那些不经常处理美国股市的人来说，我们可以将公司的股票代码与公司名称保持在一起，例如，(“AA”,“Alcoa Inc.”)；也就是说，我们可以保存三个包含对应值的map。

首先，我们创建(symbol,price)map：

```
map<string,double> dow_price = { // Dow Jones Industrial index (symbol,price);
 // for up-to-date quotes see www.djindexes.com
 {"MMM",104.48},
 {"AAPL",165.02},
 {"MSFT",285.76},
 // ...
 };
```

(symbol,weight)map：

```
map<string,double> dow_weight = { // Dow (symbol,weight)
 {"MMM", 2.41},
 {"AAPL",2.84},
 {"MSFT",4.88},
 // ...
 };
```

(symbol,name)map：

```
map<string,string> dow_name = { // Dow (symbol,name)
 {"MMM","3M"},
 {"AAPL","Apple"},
 {"MSFT","Microsoft"},
 // ...
 };
```

有了这些map，我们可以方便地提取各种信息。例如：

```
double caterpillar = dow_price["CAT"]; // read values from a map
double boeing_price = dow_price["BA"];
```

```
if (dow_price.find("INTC") != dow_price.end()) // find an entry in a map
 cout << "Intel is in the Dow\n";
```

遍历map很容易：

```
for (const auto& (symbol,price) : dow_price)
 cout << symbol << " <" << price << ">\n";
```

为什么有人会选择在map中保存此类数据，而不是使用vector？我们使用map是为了使不同值之间的关联显式化。这是一个常见的原因。另一个原因是，map会按其键定义的顺序保存元素。当我们上面遍历dow时，我们按字母顺序输出了符号；如果使用vector，我们就不得不进行排序。使用map的最常见原因很简单：我们希望根据键查找值。对于大型序列，使用find()查找某个东西远比在排序结构（如map）中查找要慢得多。

> 试试看
> 让这个小示例运行起来。然后添加几家你自己选择的公司，并使用你自己选择的权重。

#### 20.3 unordered_map

要在vector中查找一个元素，find()需要检查从开头到具有正确值的元素或到末尾的所有元素。平均而言，成本与向量的长度（N）成正比；我们称该成本为O(N)。

要在map中查找一个元素，下标运算符需要检查树中从根到具有正确值的元素或到叶子节点的所有元素。平均而言，成本与树的深度成正比。存储N个元素的平衡二叉树最大深度为log2(N)，因此查找成本为O(log2(N))；也就是说，成本与log2(N)成正比，与O(N)相比，这实际上相当不错。

| N | 16 | 128 | 1024 | 16*1024 | 1024*1024 | 1024*1024*1024 |
|---|---|---|---|---|---|---|
| log2(N) | 4 | 7 | 10 | 14 | 20 | 30 |

实际成本将取决于我们在搜索中多早找到值，以及比较和迭代的开销有多大。通常，追踪指针（如map查找所做的）比递增指针（如find()在vector中所做的）要稍微昂贵一些。

对于某些类型，特别是整数和字符串，我们可以比map的树搜索做得更好。我们不会深入细节，但其思想是：给定一个键，我们计算一个指向向量的索引。该索引称为哈希值，计算它的函数称为哈希函数，使用这种技术的容器通常称为哈希表。可能的键的数量远大于哈希表中的槽位数量。例如，我们通常使用哈希函数将数十亿个可能的字符串映射为包含1000个元素的向量的索引。这可能很棘手，但可以处理好，并且对于实现大型map特别有用。哈希表的主要优点是，平均而言，查找成本是（近似）常数，与表中的元素数量无关，即O(1)。显然，这对于大型map（例如包含500,000个URL的map）来说可能是一个显著优势。有关哈希查找的更多信息，你可以查看unordered_map的文档（可在网上找到）或几乎任何关于数据结构的基础教材（查找“哈希表”和“哈希”）。标准库为内置类型和字符串提供了合理的哈希函数。从图形上看：

- 在未排序的向量中查找：

![](img/6af7720f6819df1efc73b9c641320024_597_0.png)

- 在map（平衡二叉树）中查找：

![](img/6af7720f6819df1efc73b9c641320024_597_1.png)





- 在 unordered_map（哈希表）中查找：

![](img/6af7720f6819df1efc73b9c641320024_598_0.png)

STL 的 unordered_map 使用哈希表实现，正如 STL 的 map 使用平衡二叉树实现，STL 的 vector 使用数组实现一样。STL 的部分用途在于将所有这些存储和访问数据的方式，连同算法一起，纳入一个共同框架中。经验法则是：

- 除非有充分理由不使用，否则请使用 unordered。
- 如果需要基于值进行查找（且键类型具有合理且高效的小于运算），请使用 map。
- 如果需要在大型 map 中进行大量查找且不需要有序遍历（且能为键类型找到良好的哈希函数），请使用 unordered_map。

此处，我们不会详细描述 unordered_map。你可以像使用 map 一样使用键类型为 string 或 int 的 unordered_map，只不过在遍历元素时，元素将无序。例如，我们可以像这样重写 §20.2.3 中 Dow Jones 示例的一部分：

```
unordered_map<string, double> dow_price;
```

```
for (const auto& [symbol,price] : dow_price)
    cout << symbol << ':' << price << ':' << dow_name[symbol] << '\n';
```

在 dow 中的查找现在可能更快了。但这并不显著，因为该指数中只有 30 家公司。如果我们记录了纽约证券交易所所有公司的价格，我们可能会注意到性能差异。然而，我们会注意到一个逻辑差异：遍历的输出现在不再按字母顺序排列。

### 20.4 计时

我们已提及效率和操作速度。但这些容器实际上运行得有多快？我们认为，在没有具体测量的情况下谈论“效率”是可疑的。不要在没有用测量结果支持这些说法的情况下，对效率做出声明。big-O 复杂度度量（§20.3）都非常好，是一个——通常是极好的——考虑因素，但如果性能可能很重要，我们希望测量一段代码实际运行需要多长时间。请考虑：

```
using namespace chrono; // that's where the timing support is
auto t0 = system_clock::now(); // the point of time of the call
auto x = do_something();
auto t1 = system_clock::now();
cout << "res: " << x << '\n';
cout << t1-t0 << '\n'; // that's how long it took
```

基本技术就这么简单，但现代计算机很快，因此这种测量方式需要相当多的计算才能得到有意义的结果。它还要求我们反复运行测试，比如 3 次或 5 次，以使结果不太可能被计算机上其他正在进行的事情所干扰。

时钟的 now() 函数返回一个时间点，因此减去两个 time_point 得到一段时间，即 duration。

我们为什么要将 res 写入输出？嗯，如果我们没有使用 do_something() 的结果，优化器会决定不需要运行该代码并将其消除。也就是说，测量的时间将为 0。

话虽如此，让我们尝试使用 §4.7.5 中的随机数生成器来测量在 vector 和 map 中查找的代价：

```
using namespace chrono; // that's where the timing support is
vector<pair<string, int>> v = generate(1'000'000); // generate some data (§4.7.5):
string x = v[v.size()/2].first; // pick a string to search for (§20.2.2)
auto t0 = system_clock::now(); // the point time of the call
auto pv = ranges::find_if(v, [&x](const auto& s) { return s.first == x; }); // linear search
auto t1 = system_clock::now();
cout << "vector: " << pv-v.begin() << '\n'; // count() is a number of "clock ticks"
map<string, int> m(v.begin(), v.end());
auto t2 = system_clock::now();
auto vm = m[x]; // tree search; may add an element
auto t3 = system_clock::now();
cout << "map: " << vm << '\n';
cout << duration_cast<microseconds>(t3-t2).count() << "us\n";
auto t22 = system_clock::now();
auto pm = ranges::find_if(m, [&x](const auto& s) { return s.first == x; }); // linear search
auto t32 = system_clock::now();
cout << "map find_if: " << pm->second << '\n';
cout << duration_cast<microseconds>(t32-t22).count() << "us\n";
```

我们得到了：

vector: 665618
3085us
map: 665618
2us
map find_if: 665618
81749us

确切结果在你的机器上会有所不同。

我们本可以用更简单的语句输出结果：
cout << t1-t0 << "\n";

然而，我们更倾向于明确测量单位，而 duration_cast 正好做到了这一点；us 是 microsecond 的常见缩写，因为它看起来有点像希腊字母 µ。

我们发现简单的计时测量对于了解运行时开销非常有用。它们并不完美，但远比猜测好。在现代计算机上猜测实际代码的性能是非常困难的。

试试看
运行你自己的计时实验版本。至少运行三次，并使用至少三种不同的元素数量。解释你的结果。

在 §4.7.5 中，我们承诺介绍 random_int() 函数的工作原理。以下是实现：

```
namespace Random {
    using engine = default_random_engine;
    using distribution = uniform_int_distribution;

    engine ran;

    int random_int(int min, int max) { return distribution(min, max)(ran); }
    int random_int(int max) { return random_int(0, max); }
    void seed(int s) { Random::ran.seed(s); }
    void seed() { Random::ran.seed(random_device()()); }
}
```

PPP::random_int() 和其他函数是多余的；它们只是调用其 Random 等价物。在专业代码中，我们会使用 Random::random_int()。

命名空间 Random 的原因是为所有用途提供一个共同的引擎，而不是一堆不同的引擎，同时仍避免污染全局命名空间。使用单个引擎可以提高随机性。seed() 的定义有点黑魔法。它深入操作环境的内部以获得近乎完美的随机性，但它仍然是 ISO C++ 标准库的一部分。using 声明允许我们快速更改引擎和分布。我们本可以用整数类型参数化这些函数，但决定坚持使用 int 以保持简单。

#### 20.4.1 日期

日期与 unordered_map 或容器无关，但在讨论计时以及 time_point 和 duration 的概念后，我们不可避免地会想到天、周和日期。

这是一个简单的示例：

```
using namespace chrono;

auto now = system_clock::now(); // clock's precision, probably microseconds or less
auto today = floor<days>(now); // round the time to days
cout << weekday{today} << '\n'; // Tue
cout << format("{:%A}", today); // Tuesday
```

首先我们获取时间，然后将日期向下舍入到天的精度（而不是更小的时间单位），然后输出星期几。默认输出是 Tue，但如果我们不喜欢缩写，可以通过使用 format()（§10.10.6）得到 Tuesday。

我们可以使用 chrono 中的设施来创建日历及其操作。例如：

```
sys_days xmas = December/25/2024;
cout << "New Year " << xmas + days{7} << '\n';
```

很可能你需要编写处理人类尺度时间的代码，请阅读标准库 chrono 中关于日期和时区的设施。这个库组件比某人的“自制”代码更有可能给出正确结果。标准库组件经过测试并有文档。此外，其设计者可能考虑到了比我们在解决需要在合理时间内完成的问题时更多的现实需求和约束。例如，chrono 正确处理时区和闰秒。如果你对这个信息点的反应是“但时区每年都以不合理的方式变化！”以及“什么是闰秒？”，那么你就理解我们的观点了。

除此之外，chrono 库速度极快。

### 20.5 集合

我们可以将集合视为一个我们不关心值的 map，或者更确切地说，是一个没有单独值的 map。我们可以这样可视化集合节点：

| 字段 |
|-------|
| Key key |
| Node* left |
| Node* right |
| ... |

我们可以像这样表示 map 示例（§20.2.2）中使用的水果集合：



![](img/6af7720f6819df1efc73b9c641320024_602_0.png)

集合有什么用？说来也巧，有很多问题都要求我们记住是否见过某个值。跟踪哪些水果可用（与价格无关）是一个例子；构建字典是另一个。略有不同的用法是拥有一组“记录”；也就是说，元素是可能包含“大量”信息的对象——我们只需使用一个成员作为键。例如：

```
struct Fruit {
 string name;
 int count;
 double unit_price;
 Date last_sale_date;
};
```

```
struct Fruit_order {
 bool operator()(const Fruit& a, const Fruit& b) const
 {
 return a.name<b.name;
 }
 };
```

```
set<Fruit, Fruit_order> inventory; // use Fruit_order(x,y) to compare Fruits
```

再次，我们看到使用函数对象（§21.2）可以显著增加STL组件有用的问题范围。

由于set没有值类型，它也不支持下标访问（operator[]）。我们必须改用“列表操作”，例如insert()和erase()。不幸的是，map和set也不支持push_back()——原因显而易见：决定新值插入位置的是set，而不是程序员。请改用insert()。例如：

```
inventory.insert(Fruit("quince", 5));
inventory.insert(Fruit("apple", 200, 0.37));
```

set相对于map的一个优势是，你可以直接使用迭代器获得的值：解引用运算符返回元素类型的值：

```
for (auto p = inventory.begin(); p!=inventory.end(); ++p)
 cout << *p << '\n';
```

当然，前提是你已为Fruit定义了<<。或者我们也可以等价地写成：

```
for (const auto& x : inventory)
 cout << x << '\n';
```

### 20.6 容器概览

STL提供了相当多的容器：

| 容器 | 描述 |
| --- | --- |
| vector | 连续分配的元素序列；将其用作默认容器 |
| list | 双向链表；当需要在不移动现有元素的情况下插入和删除元素时使用 |
| forward_list | 单向链表；用于大部分为空的列表 |
| deque | 列表和vector的混合体；在对算法和机器架构具有专家级知识之前不要使用 |
| map | 平衡有序树；当需要按值访问元素时使用（§20.2） |
| multimap | 平衡有序树，其中键可以有多个副本；当需要按值访问元素时使用 |
| unordered_map | 哈希表；map的优化版本；当需要高性能且能设计良好哈希函数时用于大型映射（§20.3） |
| unordered_multimap | 哈希表，其中键可以有多个副本；multimap的优化版本；当需要高性能且能设计良好哈希函数时用于大型映射 |
| set | 平衡有序树；当需要跟踪单个值时使用（§20.5） |
| multiset | 平衡有序树，其中键可以有多个副本；当需要跟踪单个值时使用 |
| unordered_set | 类似于unordered_map，但只有值，没有（键，值）对 |
| unordered_multiset | 类似于unordered_multimap，但只有值，没有（键，值）对 |

你可以在书籍和在线文档中查阅关于这些容器及其用途的大量额外信息。

你觉得被欺骗了吗？你觉得我们应该向你解释关于容器及其用途的一切吗？这根本不可能。标准设施太多，有用的技术太多，有用的库太多，你无法一次性全部吸收。编程是一个太过丰富的领域，没有人能了解所有设施和技术——它也可以是一门高尚的艺术。作为程序员，你必须养成在需要时主动查找关于语言设施、库和技术的新信息的习惯。编程是一个动态且快速发展的领域，因此仅仅满足于你已知和熟悉的东西，就是落后的配方。“查一下”是许多问题的完全合理的答案，随着你的技能增长和成熟，它将越来越经常成为答案。

另一方面，你会发现，一旦你理解了vector、list、map以及第21章介绍的标准算法，你就会发现其他STL和STL风格的容器很容易使用。你还会发现，你具备理解非STL容器及使用它们的代码的基本知识。

什么是容器？你可以在上述所有来源中找到STL容器的定义。这里我们只给出一个非正式的定义。STL容器

- 拥有一个元素序列 [begin();end())。
- 提供复制所有元素的复制操作。
- 提供移动所有元素的移动操作。
- 将其元素类型命名为 value_type。
- 拥有名为 iterator 和 const_iterator 的迭代器类型。迭代器提供 *、++（前缀和后缀）、== 和 !=，并具有适当的语义。list 的迭代器还提供 — 用于在序列中向后移动；这称为双向迭代器。vector 的迭代器还提供 — [、+ 和 –，并称为随机访问迭代器（§20.7.1）。
- 提供 insert() 和 erase()、front() 和 back()、push_back() 和 pop_back()、size()、swap() 等；vector 和 map 还提供下标访问（例如 operator []）。
- 提供比较运算符（==、<=、<、> 和 >=）来比较元素。容器对 <、<=、> 和 >= 使用字典序；也就是说，它们按顺序从第一个元素开始比较其元素。

forward_list 是一个仅提供正向迭代器而不提供更多功能的容器示例。也就是说，我们可以从头到尾遍历 forward_list，但不能反向遍历。

![](img/6af7720f6819df1efc73b9c641320024_604_0.png)

例如：

```
forward_list<double> lst = {0.0,1.1,2.2,3.3};
for (auto p = lst.begin(); p!=lst.end(); ++p) // OK (but verbose)
    cout << *p << '\n';
for (auto p = lst.end(); p!=lst.begin(); --p) // error: can't go backwards (no --)
    cout << *p << '\n';
for (const int x : lst) // OK
    cout << x << '\n';
size_t sz = lst.size(); // error: a forward_list doesn't have size()
int sz = 0;
for (auto p = lst.begin(); p!=lst.end(); ++p) // OK
    ++sz;
```

为什么没有 size()？由于不存储大小，forward_list 可以表示为指向其第一个节点（如果有的话）的单个指针。这种最小大小很重要，因为 forward_list 的常见用例是需要成千上万个通常为空的容器。如果你想知道 forward_list 的元素数量，只需计数即可。

请注意，在示例中我们遍历了 lst 三次。输入迭代器和正向迭代器的区别在于，你可以使用正向迭代器反复遍历序列。

#### 20.6.1 几乎容器

某些数据类型提供了标准容器所需的大部分功能，但并非全部。我们有时将这些称为“几乎容器”。其中最有趣的有：

| T[N] | 内置数组；没有 size() 或其他成员函数；当有选择时，优先使用 vector、string 或 array 等容器，而非内置数组。 |
| --- | --- |
| array | 固定大小的数组，不受大多数与内置数组相关问题的影响（§20.6.2）。 |
| string | 仅保存字符，但提供有用于文本操作的操作，例如连接（+ 和 +=）；优先使用标准 string 而非其他字符串。 |
| valarray | 带有数学向量操作的数值向量，但有许多限制以鼓励高性能实现；仅在进行大量向量运算时使用。 |

此外，许多人和许多组织已经生产出符合标准容器要求，或几乎符合的容器。

如果不确定，请使用 vector。除非你有充分的理由不使用，否则请使用 vector。

#### 20.6.2 array

我们反复指出了内置数组的弱点：它们会在稍有诱因下隐式转换为指针，不能使用赋值进行复制，不知道自己的大小，等等（§16.1）。我们也指出了它们的主要优势；它们几乎完美地模拟物理内存。为了兼得两者之长，标准库提供了 array<T,N>，它“知道”自己的大小是 N（§16.4.2）。例如，我们可以编写 §19.3.2 中 high() 示例的 array 版本：

```
void f()
{
    array<double,6> arr = { 0.0, 1.1, 3.3, 5.5, 2.2, 4.4 };
    auto p = high(arr.begin(), arr.end());
    cout << "the highest value was " << *p << '\n';
}
```

请注意，我们在编写 high() 时并未考虑 array。能够对数组使用 high() 只是同时遵循两者标准约定的简单结果。

在序列中查找最大元素是常见需求，因此标准库提供了一个版本。我们甚至可以说：

```
auto p = ranges::max_element(arr); // p is an iterator to the highest value element in arr
```

鉴于 array<T,N> 知道其元素数量，我们可以（并且确实）提供赋值、==、!= 等，就像 vector 一样。





#### 20.6.3 将内置数组适配到 STL

当作用域中有内置数组的定义时，我们实际上可以看到它有多少个元素。例如：

```cpp
void f(int a1[]) // int[] looks like an array, but really is just a pointer: int*
{
    int a2[10]; // obviously 10 elements
    // ...
}
```

我们拥有将 a2 引用为 [begin:end) 序列所需的所有信息，只需要一种方便的方式来引用它。标准库提供了 begin() 和 end()：

```cpp
void f(int a1[]) // int[] looks like an array argument, but really is just a pointer: int*
{
    int a2[10]; // obviously 10 elements
    // ...
    sort(begin(a2), end(a2)); // OK
    sort(begin(a1), end(a1)); // error: we don't know where the end of a1 is
    // ...
}
```

begin() 和 end() 的定义使用了一种称为 traits 的通用机制。如果你真的需要，可以去查一下，但大多数程序员不需要。它还允许我们对 vector 使用 begin(v) 而不是 v.begin()。

#### 20.6.4 将 I/O 流适配到 STL

你可能听过“复制到输出”和“从输入复制”这样的说法。这是思考某些 I/O 形式的一种不错且有用的方式，我们实际上可以使用标准库的 copy() 来精确地做到这一点。

请记住，序列是指

- 具有开头和结尾
- 可以使用 `++` 获取下一个元素
- 可以使用 `*` 获取当前元素的值

现在序列是一个非常通用的概念，因此我们可以将输入和输出流纳入该模型。标准库提供了 ostream_iterator，这是一个你可以用来写入类型 T 值的迭代器。例如：

```cpp
ostream_iterator<string> oo(cout); // *oo to write to cout
*oo = "Hello, "; // meaning cout << "Hello, "
++oo; // “get ready for next output operation"
*oo = "World\n"; // meaning cout << "World\n"
```

你可以想象这如何实现。

同样，标准库提供了用于读取类型 T 值的 istream_iterator<T>：

```cpp
istream_iterator<string> ii(cin); // ii is to read a string from cin
```

```cpp
string s1 = *ii;        // meaning cin>>s1
++ii;                   // "get ready for the next input operation"
string s2 = *ii;        // meaning cin>>s2
```

使用 `ostream_iterator` 和 `istream_iterator`，我们可以对 I/O 使用 `copy()`。例如，我们可以这样做一个“快速且粗糙”的字典：

```cpp
int main()
{
    string from, to;
    cin >> from >> to;      // get source and target file names

    ifstream is (from);     // open input stream
    ofstream os (to);       // open output stream

    istream_iterator<string> ii (is);   // make input iterator for stream
    istream_iterator<string> eos;       // make input sentinel
    ostream_iterator<string> oo (os,"\n"); // make output iterator for stream

    vector<string> b (ii,eos);  // b is a vector initialized from input
    sort(b.begin(), b.end());   // sort the buffer
    copy(b.begin(), b.end(), oo); // copy buffer to output
}
```

迭代器 `eos` 是流迭代器对“输入结束”的表示。当 `istream` 达到输入结束（通常称为 `eof`）时，其 `istream_iterator` 将等于默认的 `istream_iterator`（这里称为 `eos`）。

请注意，我们使用一对迭代器初始化了 `vector`。作为容器的初始化器，一对迭代器 (a,b) 的意思是“将序列 [a,b) 读入容器”。自然，我们使用的一对迭代器是 (ii,eos) —— 输入的开头和结尾。这使我们免于显式使用 `>>` 和 `push_back()`。我们强烈建议不要使用替代方案

```cpp
vector<string> b (max_size);    // don't guess about the amount of input!
copy(ii, eos, begin());
```

试图猜测输入最大大小的人通常会发现他们低估了，并且由此产生的缓冲区溢出会导致严重问题——对他们或其用户而言。此类溢出也是安全问题的来源。

> 试试这个
> 首先让按原样编写的程序运行起来，并用一个包含几百个单词的小文件对其进行测试。然后尝试 *强烈不推荐* 的版本，该版本会猜测输入的大小，看看当输入缓冲区 `b` 溢出时会发生什么。请注意，最坏的情况是溢出在你的特定示例中没有导致任何不良后果，因此你可能会被诱惑将其交付给用户。

在我们的小程序中，我们读入单词然后对其进行排序。当时这似乎是一种显而易见的做法，但为什么我们要把单词放在“错误的位置”，以至于后来还要排序呢？更糟糕的是，我们发现存储一个单词并打印它在输入中出现的次数。

我们可以通过使用 unique_copy() 而不是 copy() 来解决后一个问题。unique_copy() 只是不复制重复的相同值。例如，使用普通 copy() 时，程序会将 the man bit the dog 处理为

```
bit
dog
man
the
the
```

如果我们使用 unique_copy()，程序会写出

```
bit
dog
man
the
```

这些换行符从哪里来？带分隔符的输出非常常见，以至于 ostream_iterator 的构造函数允许你（可选地）指定一个在每个值之后打印的字符串：

```cpp
ostream_iterator<string> oo (os,"\n"); // make output iterator for stream
```

显然，换行符是面向人类阅读的输出的常见选择，但也许我们更喜欢空格作为分隔符？我们可以写

```cpp
ostream_iterator<string> oo (os, " "); // make output iterator for stream
```

这将给我们以下输出

```
bit dog man the
```

#### 20.6.5 使用 set 保持顺序

获得该输出还有更简单的方法；使用 set 而不是 vector：

```cpp
int main()
{
    string from, to;
    cin >> from >> to; // get source and target file names

    ifstream is (from); // make input stream
    ofstream os (to); // make output stream

    set<string> b (istream_iterator<string>(is), istream_iterator<string>());
    copy(b.begin(), b.end(), ostream_iterator<string>(os, " ")); // copy buffer to output
}
```

当我们将值插入 set 时，重复项会被忽略。此外，set 的元素保持有序，因此不需要排序。有了合适的工具，大多数任务都很简单。

自然，我们甚至可以使用 ranges::copy()：

```cpp
ranges::copy(b, ostream_iterator<string>(os, "")); // copy buffer to output
```

### 20.7 范围和迭代器

我们已经使用范围有一段时间了。它们是我们使用序列和对序列应用算法的首选方式，因为它们更容易编写，并且不会像直接使用迭代器那样提供犯错的机会。考虑：

```cpp
sort(v.end(), v.start()); // Oops!
sort(v1.start(), v2.end()); // Oops!
```

范围比显式使用迭代器灵活性较低，这意味着犯错的机会更少：

```cpp
ranges::sort(v); // if this doesn't make sense the compiler will tell us
```

迄今为止，我们一直认为范围是由一对迭代器定义的，分别指向第一个元素（如果有的话）和最后一个元素之后的一个位置。然而，流迭代器表明这种观点是一种简化。实际上，我们可以用三种方式定义范围：

- {begin,end}: 一对迭代器
- {begin,length}: 一个迭代器和一个元素数量
- {begin,predicate}: 一个迭代器和一个用于确定是否到达末尾的谓词

#### 20.7.1 迭代器类别

我们大多在谈论迭代器，仿佛所有迭代器都可以互换。如果你只执行最简单的操作，例如遍历序列一次且每个值只读取一次，那么它们是可以互换的。如果你想做更多操作，例如反向迭代或下标访问，则需要使用更高级的迭代器之一。

| 迭代器类别 | 描述 |
|---|---|
| input iterator | 可以使用 `++` 向前迭代并使用 `*` 读取元素值。这是 istream 提供的迭代器类型；参见 §20.6.4。如果 `(*p).m` 有效，`p->m` 可用作简写。 |
| output iterator | 可以使用 `++` 向前迭代并使用 `*` 写入元素值。这是 ostream 提供的迭代器类型；参见 §20.6.4。 |
| forward iterator | 可以反复遍历序列并反复从元素读取或写入元素的输入迭代器。这是 forward_list 提供的迭代器类型 §20.6。 |
| bidirectional iterator | 可以向后移动（使用 `--`）的前向迭代器。这是 list、map 和 set 提供的迭代器类型。 |
| random-access iterator | 可以使用 `+=n`、`-=n` 和 `-` 向前和向后移动 n 个位置的双向迭代器。 |
| contiguous iterator | 元素连续分配的随机访问迭代器。这是 vector 提供的迭代器类型。 |





从所提供的操作可以看出，无论在哪里可以使用输出迭代器或输入迭代器，都可以使用前向迭代器。双向迭代器也是前向迭代器，随机访问迭代器也是双向迭代器。从图形上看，我们可以这样表示迭代器类别：

![](img/6af7720f6819df1efc73b9c641320024_610_0.png)

请注意，由于迭代器类别不是类，因此这个层次结构不是使用派生实现的类层次结构。有表示这些迭代器类别的概念（§18.1.3）。

对于每个迭代器类别，都有一个对应的范围类别。例如：

```
template< input_iterator In >
    // ill simplified
    In find(In b, In e);
```

```
template< random_access_iterator R >
    ranges::iterator_t<R> find(R r);
```

自然地，由于 R 是 input_range，其迭代器（称为 iterator_t<R>）是 input_iterator。你可能会问，当我们无法指向输入末尾时，如何拥有一个输入范围，但迭代器的概念足够灵活，可以处理“从输入开始到输入结束”的想法（§20.6.4）。

#### 20.7.2 输出范围

标准库提供输出迭代器，但不幸的是不提供输出范围。这很遗憾，因为输出范围可以用于捕获范围错误。输出范围就像一个跟踪我们正在向其中写入哪个元素的输出迭代器。考虑这个想法的简单实现：

```
template< ranges::range R >
class Output_range {
    public:
        using value_type = ranges::range_value_t<R>;
        using difference_type = int;

        Output_range(R r) : b{r.begin()}, e{ r.end() }, p{ b } { }

        Output_range& operator++() { check_end(); ++p; return *this; }
        Output_range operator++(int) { check_end(); auto t{ *this }; ++p; return t; }
        value_type& operator*() const { check_end(); return *p; }
    private:
        void check_end() const { if (p == e) throw Overflow(); }
        ranges::iterator_t<R> b;
        ranges::iterator_t<R> e;
        ranges::iterator_t<R> p;
};
```

显然，与使用普通迭代器相比，这有代价，但范围错误也常常会带来代价。

这并非“工业级”或“ISO C++ 标准库质量”，但它实际上适用于多种用途：

```
vector<int> v = {0,1,2,3,4,5};
vector<int> v1(10);
vector<int> v2(5);
ranges::copy(v, Output_range{v1}); // copies v into v1
ranges::copy(v, Output_range{v2}); // throws Range_error
```

STL 是一个可扩展的框架。有时我们必须扩展它才能得到想要的东西。然而，这很少是初学者的任务。

Output_range 实际上是一个跟踪其正在迭代的范围的迭代器，因此我们本可以将其称为 Checked_iterator。

## 练习

- [1] 定义结构体 Item { string name; int id; double value; // ... }，创建 vector<Item> vi，并从文件中填入十个项目。
- [2] 按名称对 vi 进行排序。
- [3] 按 id 对 vi 进行排序。
- [4] 按 value 对 vi 进行排序；按 value 递减顺序打印（即最大值优先）。
- [5] 插入 Item{ "horse shoe",99,12.34} 和 Item{ "Canon S400", 9988,499.95}。
- [6] 从 vi 中删除（erase）两个按名称标识的 Item。
- [7] 从 vi 中删除（erase）两个按 id 标识的 Item。
- [8] 使用 list<Item> 而不是 vector<Item> 重复此练习。

现在尝试使用 map：

- [1] 定义一个名为 msi 的 map<string,int>。
- [2] 向其中插入十个 (name,value) 对，例如 msi["lecture"]=21。
- [3] 以你选择的某种格式将 (name,value) 对输出到 cout。
- [4] 从 msi 中删除 (name,value) 对。
- [5] 编写一个函数，从 cin 读取值对并将其放入 msi。
- [6] 从输入读取十对并将其输入到 msi。
- [7] 将 msi 的元素写入 cout。
- [8] 输出 msi 中（整数）值的总和。
- [9] 定义一个名为 mis 的 map<int,string>。
- [10] 将 msi 中的值输入到 mis；也就是说，如果 msi 有一个元素 ("lecture",21)，则 mis 应该有一个元素 (21,"lecture")。
- [11] 将 mis 的元素输出到 cout。

## 复习

- [1] 什么是容器？
- [2] STL 提供哪些容器？
- [3] 什么是关联容器？至少举三个例子。
- [4] list 是关联容器吗？为什么不是？
- [5] 什么是哈希函数？
- [6] 二叉树的基本有序属性是什么？
- [7] 树（大致）什么时候被称为平衡？
- [8] map 每个元素占用多少空间？
- [9] vector 每个元素占用多少空间？
- [10] 当有（有序）map 可用时，为什么有人会使用 unordered_map？
- [11] 什么是大 O 表示法？
- [12] set 与 map 有何不同？
- [13] multimap 与 map 有何不同？
- [14] 关联容器与其他容器有何不同？
- [15] 为什么数组不是容器？
- [16] 为什么要给代码计时？
- [17] 如何给一段代码计时？
- [18] 结构化绑定何时能澄清代码？何时会使代码变得晦涩？
- [19] STL 提供哪些容器？
- [20] 什么是迭代器类别？
- [21] STL 提供哪几种迭代器？至少提及八种。
- [22] 随机访问迭代器提供而双向迭代器不提供哪些操作？

## 术语

| 关联容器 | map | 关联数组 | 结构化绑定 |
|---|---|---|---|
| 平衡树 | unordered_map | 大 O 表示法 | duration |
| now() | time_point | clock | date |
| set | container | 准容器 | array |
| istream_iterator | ostream_iterator | 范围 | 迭代器类别 |
| 随机访问迭代器 | 输出范围 | 哈希函数 | ranges:: |

## 习题

- 1. 重写 §20.2 中的单词计数程序，使其不区分大小写，并将标点字符视为空白。
- 2. 在 Fruit 示例（§20.5）中，我们将 Fruits 复制到 set 中。如果我们不想复制 Fruits 呢？我们可以使用 set<Fruit*> 代替。然而，要做到这一点，我们必须为该 set 定义一个比较操作。使用 set<Fruit*, Fruit_comparison> 实现 Fruit 示例。讨论两种实现之间的差异。
- 3. 采用 §20.2 中的单词频率示例，并修改它以按频率顺序（而不是按字典顺序）输出其行。示例行应为 3: C++ 而不是 C++: 3。
- 4. 将整数文件读入 vector。测量读取所需时间。使用 chrono（§20.4）。对 vector 进行排序，并测量排序所需时间。你需要一个大文件才能获得任何有用数据。使用 random（§20.4）生成至少包含一百万个整数的文件。
- 5. 将前一个练习中的整数文件读入 set。测量读取和创建 set 所需时间。
- 6. 用 unordered_set 做前一个练习。这个练习和前两个练习的计时是否符合你的预期？
- 7. 用随机字符串文件重复前三个练习。每个字符串应仅包含字母和数字。每个字符串长度应在 4 到 24 个字符之间。
- 8. 将一系列 (name,height) 对读入 map。名称应表示为字符串，身高应表示为 int。按名称按字典顺序输出这些对。每行打印一个 name : height。
- 9. 按身高递减顺序（最高者优先）输出前一个练习中的这些对。
- 10. 从文本文件中读取行并输出唯一行（每行只输出一次）。提示：将行读入 map，仅当该行之前未出现过时才输出。这是 AWK 程序 {a[$0]++}。
- 11. 构建一个包含等义词的 (英语单词, 西班牙语单词) 对的 map。每个单词都是字符串。从文件中读取这些对，并在屏幕上显示。几十对即可。让用户选择按英语字典顺序或西班牙语字典顺序显示单词。
- 12. 重复前一个练习，但处理单词具有多个含义的情况。例如，(sheet,hoja) 和 (leaf,hoja)。提示：multimap。

## 后记

为应用程序的数据选择合适的数据结构是简化代码和最大化性能的关键。关于此问题已有厚书著述。在此，我们关注几种通常是不错选择的容器类型：map、unordered_map、set、array、string，当然还有 vector。事实上，这些容器相对简单，因此紧凑且快速。广泛的参数化使它们极其灵活。它们的设计和实现技术为开发更具体的容器提供了有用的模式。





## 算法

> 理论上，实践很简单。
> - 特赖格韦·雷恩斯考格

本章完成了我们对 STL 基本思想的介绍以及对其提供的设施的调查。在这里，我们专注于算法。我们的首要目标是介绍大约十几个最有用的算法，它们能为我们节省数天，甚至数月的工作。每个算法都附有其用途和所支持的编程技术的示例。我们在这里的第二个目标是，当你需要超出标准库和其他可用库所能提供的内容时，为你提供足够的工具来编写自己的——优雅且高效的——算法。

- §21.1 标准库算法
  - 最简单的算法：find(); 通用用途；泛化搜索：find_if()
- §21.2 函数对象
  - 函数对象的抽象视图；类成员上的谓词；Lambda 表达式
- §21.3 数值算法
  - Accumulate；泛化 accumulate()；内积；泛化 inner_product()
- §21.4 复制
  - 最简单的复制：copy(); 泛化复制：copy_if()
- §21.5 排序和搜索

### 21.1 标准库算法

标准库提供了大约 125 个算法。所有算法对某些人在某些时候都有用；我们关注那些对许多人经常有用，以及那些对某些人偶尔非常有用的算法：

| 函数 | 描述 |
|---|---|
| p=find(b,e,v) | p 指向 [b:e) 中 v 的第一次出现。 |
| p=find_if(b,e,p) | p 指向 [b:e) 中第一个使 p(x) 为真的元素 x。 |
| x=count(b,e,v) | x 是 [b:e) 中 v 出现的次数。 |
| x=count_if(b,e,p) | x 是 [b:e) 中使 p(x) 为真的元素个数。 |
| sort(b,e) | 使用 < 对 [b:e) 进行排序。 |
| sort(b,e,p) | 使用 p 对 [b:e) 进行排序。 |
| x=is_sorted(b,e) | 如果 [b:e) 已排序，则 x 为 true。 |
| b2=copy(b,e,b2) | 将 [b:e) 复制到 [b2:b2+(e-b))。 |
| b2=move(b,e,b2) | 最好在 b2 之后有足够的元素来容纳 [b:e)。将 [b:e) 移动到 [b2:b2+(e-b))。 |
| b2=uninitialized_copy(b,e,b2) | 将 [b:e) 复制到未初始化的 [b2:b2+(e-b))。 |
| b2=unique_copy(b,e,b2) | 将 [b:e) 复制到 [b2:b2+(e-b))；不复制相邻重复项。 |
| e2=merge(b,e,b2,e2,r) | 将两个已排序序列 [b:e) 和 [b2:e2) 合并到 [r:r+(e-b)+(e2-b2))。 |
| [p,q]=equal_range(b,e,v) | [p:q) 是已排序范围 [b:e) 中值为 v 的子序列，基本上是对 v 进行二分查找。 |
| equal(b,e,b2) | [b:e) 和 [b2:b2+(e-b)) 的所有元素是否都相等？ |
| x=accumulate(b,e,i) | x 是 i 与 [b:e) 中元素的和。 |
| r=max(x,y) | r 是 x 和 y 中较大者的引用。 |
| p=max_element(b,e) | p 指向 [b:e) 中的最大元素。 |
| iota(b,e,i) | [b:e) 变为序列 i, i+1, i+2, ... |

默认情况下，相等比较使用 == 进行，顺序基于 <（小于）进行。这些算法接受一个或多个序列。输入序列由一对迭代器定义；输出序列由指向其第一个元素的迭代器定义。通常，算法由一个或多个操作参数化，这些操作可以定义为函数对象或函数。算法通常通过返回输入序列的末尾来报告“失败”。例如，如果 find(b,e,v) 没有找到 v，则返回 e。

序列也可以表示为范围（§20.7），因此我们可以编写 ranges::find(rv) 而不是 find(b,e,v)。大多数算法都是这种情况。

此外，标准库提供了关键算法的并行和向量化版本，以便人们能更好地利用硬件设施。如果你需要比算法默认实现提供的更高性能，请查找这些版本。

STL 算法、容器和迭代器提供了一种模型，我们可以使用它来编写自己的版本，以满足标准未直接涵盖的需求。

#### 21.1.1 最简单的算法：find()

可以说，最简单的有用算法是 find()。它在序列中查找具有给定值的元素：

```cpp
template<Input_Iterator In, equality_comparable<In>::value_type T> // §18.1.3
In find(In first, In last, const T& val) // find the first element in [first,last) that equals val
{
    while (first!=last && *first!=val)
        ++first;
    return first;
}
```

让我们来看看 find() 的这个定义。与你在 std::find() 实现中看到的相比，它略有简化，例如，它不处理 int* 这样的普通指针，因为它们没有 value_type 成员。处理该问题的技术超出了本书范围（如果你非常好奇，可以查找 iterator_traits）。当然，你可以在不知道其实现细节的情况下使用 find()——事实上，我们已经使用过它了（例如，§19.5.2）。然而，find() 的定义说明了许多有用的设计思想，因此值得一看。

首先，find() 对由一对迭代器定义的序列进行操作。我们在半开序列 [first:last) 中查找值 val。find() 返回的结果是一个迭代器。该结果要么指向序列中值为 val 的第一个元素，要么指向 last。返回指向序列中最后一个元素之后位置的迭代器是 STL 报告“未找到”的最常见方式。因此，我们可以这样使用 find()：

```cpp
void f(vector<int>& v, int x)
{
    auto p = find(v.begin(),v.end(),x);
    if (p!=v.end()) {
        // ... we found x in v; we can use 'p' ...
    }
    else { // ... no x in v; don't dereference p ...
        // ...
    }
}
```

这里，像通常一样，序列由容器（一个 STL 向量）的所有元素组成。我们将返回的迭代器与序列的末尾进行比较，以查看是否找到了我们的值。返回值的类型是作为参数传递的迭代器类型。

为了避免命名 find() 返回的类型，我们使用了 auto（§2.10）。auto 类型说明符在泛型代码中特别有用，例如在 find() 中，命名实际类型（这里是 vector<int>::iterator）可能会很繁琐。

现在我们知道如何使用 find()，因此也知道如何使用许多遵循与 find() 相同约定的其他算法。在继续介绍更多用途和更多算法之前，让我们仔细看看那个定义：

![](img/6af7720f6819df1efc73b9c641320024_617_0.png)

```cpp
template<input_iterator In, equality_comparable<In::value_type> T>
In find(In first, In last, const T& val) // find the first element in [first,last) that equals val
{
 while (first!=last && *first!=val)
   ++first;
 return first;
}
```

你乍一看觉得那个循环显而易见吗？我们不觉得。它实际上是最小的、高效的，并且是基本算法的直接表示。然而，在看到几个示例之前，它并不明显。让我们用“平庸的方式”写出来，看看那个版本与之相比如何：

```cpp
template<input_iterator In, equality_comparable<In::value_type> T>
In find(In first, In last, const T& val) // find the first element in [first,last) that equals val
{
 for (In p = first; p!=last; ++p)
   if (*p==val)
     return p;
 return last;
}
```

这两个定义在逻辑上是等价的，一个非常好的编译器会为两者生成相同的代码。然而，在现实中，许多编译器不足以消除那个额外变量（p）并重新排列代码，使所有测试都在一个地方进行。为什么要担心和解释？部分原因是，find() 的第一个（也是首选）版本的风格已经变得非常流行，你必须理解它才能阅读他人的代码；部分原因是，性能对于处理大量数据的小型、频繁使用的函数至关重要。

> 试试这个
> 你确定这两个定义在逻辑上是等价的吗？你如何确定？试着构建一个证明它们等价的论据。做完之后，在一些数据上尝试两者。一位著名的计算机科学家（唐纳德·克努斯）曾说过：“我只证明了算法的正确性，没有测试它。”即使是数学证明也可能包含错误。为了有信心，你既需要推理，也需要测试。

#### 21.1.2 通用用途

find() 算法是泛型的。这意味着它可以用于不同的数据类型。事实上，它以两种方式是泛型的：它可以用于

- 任何 STL 风格的序列（可读取的）
- 任何元素类型（可与迭代器的值类型进行比较的）

以下是一些示例（如果你感到困惑，请参阅 §19.3 中的图表）：

```cpp
void f(vector<int>& v, int x) // works for vector of int
{
 vector<int>::iterator p = find(v.begin(),v.end(),x);
```






if (p!=v.end()) {
 // ...we found x ...
 }
 } // ...
```

这里，find() 使用的迭代操作是 vector<int>::iterator 的操作；也就是说，++（在 ++first 中）只是将指针移动到内存中的下一个位置（向量的下一个元素存储在那里），而 *（在 *first 中）解引用这样的指针。迭代器比较（在 first!=last 中）是指针比较，值比较（在 *first==val 中）只是比较两个整数。

让我们尝试用 list：

```
void f(list<string>& v, string x) // works for list of string
 {
 list<string>::iterator p = find(v.begin(),v.end(),x);
 if (p!=v.end()) {
 // ... we found x ...
 }
 } // ...
```

这里，find() 使用的迭代操作是 list<string>::iterator 的操作。这些运算符具有所需的含义，因此逻辑与上面的 vector<int> 相同。不过，实现非常不同；也就是说，++（在 ++first 中）只是沿着元素 Link 部分中的指针，找到存储列表下一个元素的位置，而 *（在 *first 中）找到 Link 的值部分。迭代器比较（在 first!=last 中）是 Link::s 的指针比较，值比较（在 *first==val 中）使用 string 的 == 运算符比较字符串。

因此，find() 非常灵活：只要我们遵守迭代器的简单规则，就可以使用 find() 查找我们能想到的任何序列以及我们关心定义的任何容器中的元素。例如，我们可以使用 find() 在 §19.5 中定义的 Document 中查找字符：

```
void f(Document& v, char x) // works for Document of char
 {
 Text_iterator p = find(v.begin(),v.end(),x);
 if (p!=v.end()) {
 // ... we found x ...
 }
 } // ...
```

这种灵活性是 STL 算法的标志，使它们比大多数人初次接触时所想象的更有用。

像 find() 这样的算法最常见的用法是查看完整的容器。在这种情况下，编译器可以为我们找到相关的 begin() 和 end()，我们可以编写

```
template<class T>
 void use(vector<T>& v, T& x)
 {
 auto p = ranges::find(v,x);
 if (p!=v.end()) {
     // ... we found x ...
 }
 // ...
}
```

不得不编写那个 ranges:: 非常不幸。原因与同时拥有旧式无约束算法版本（出于兼容性原因）和正确约束（类型检查）版本相关的问题有关。

#### 21.1.3 泛化搜索：find_if()

我们实际上并不经常查找特定值。更常见的是，我们有兴趣查找满足某些条件的值。然后，当我们可以自己定义搜索条件时，就可以获得更有用的查找操作。也许我们想查找大于 42 的值。也许我们想比较字符串，而不考虑大小写（大写 vs. 小写）。也许我们想查找第一个奇数值。也许我们想查找地址字段为“17 Cherry Tree Lane”的记录。

基于用户提供的条件进行搜索的标准算法是 find_if()：

```
template<class InputIterator, predicate<class::value_type> Pred>
In find_if(In first, In last, Pred pred)
{
    while (first!=last && !pred(*first))
        ++first;
    return first;
}
```

显然（当你比较源代码时），它与 find() 很像，只是它使用 pred(*first) 而不是 *first==val；也就是说，它在谓词 pred() 成功时停止搜索，而不是在元素等于某个值时停止。

谓词是返回 true 或 false 的函数。显然，find_if() 需要一个接受一个参数的谓词，这样它就可以说 pred(first)。我们可以轻松编写一个检查值某些属性的谓词，例如“字符串是否包含字母 x？”、“值是否大于 42？”、“数字是否为奇数？”例如，我们可以这样在 int 向量中查找第一个奇数值：

```
bool odd(int x) { return x%2; } // % is the modulo operator
```

```
void f(vector<int>& v)
{
    auto p = find_if(v.begin(), v.end(), odd);
    if (p!=v.end()) {
        // ... we found an odd number ...
    }
    // ...
}
```

对于该 find_if() 调用，find_if() 会为每个元素调用 odd()，直到找到第一个奇数值。请注意，当你将函数作为参数传递时，不要在其名称后添加 ()，因为这样做会调用它。

同样，我们可以这样查找列表中第一个值大于 42 的元素：

```
bool larger_than_42(double x) { return x>42; }
```

```
void find(list<double>& v)
{
    auto p = find_if(v.begin(), v.end(), larger_than_42);
    if (p!=v.end()) {
        // ... we found a value > 42 ...
    }
    // ...
}
```

不过，这个最后的例子不太令人满意。如果我们接下来想查找大于 41 的元素怎么办？我们将不得不编写一个新函数。查找大于 19 的元素？再编写一个函数。必须有更好的方法！

如果我们想与任意值 v 进行比较，我们需要以某种方式将 v 作为 find_if() 谓词的隐式参数。我们可以尝试（选择 v_val 作为不太可能与其他名称冲突的名称）

```
double v_val; // The value to which larger_than_v() compares its argument
bool larger_than_v(double x) { return x>v_val; }
```

```
void find(list<double>& v, int x)
{
    v_val = 31; // set v_val to 31 for the next call of larger_than_v
    auto p = find_if(v.begin(), v.end(), larger_than_v);
    if (p!=v.end()) {
        // ... we found a value > 31 ...
    }

    v_val = x; // set v_val to x for the next call of larger_than_v
    auto q = find_if(v.begin(), v.end(), larger_than_v);
    if (q!=v.end()) {
        // ... we found a value > x ...
    }
    // ...
}
```

真糟糕！我们确信编写这种代码的人最终会自食其果，但我们同情他们的用户以及任何不得不维护他们代码的人。再说一遍：必须有更好的方法！而且，当然，有。

> 试试看
> 我们为什么对 v 的这种用法如此反感？举出至少三种这可能导致晦涩错误的方式。列出三种你特别不希望发现这种代码的应用。

### 21.2 函数对象

因此，我们想将一个谓词传递给 find_if()，并且我们希望该谓词将元素与我们作为某种参数指定的值进行比较。特别是，我们想编写类似这样的内容：

```
void f(list<double>& v, int x)
{
    auto p = find_if(v.begin(), v.end(), Larger_than(31));
    if (p!=v.end()) {
        // ... we found a value > 31 ..
    }

    auto q = find_if(v.begin(), v.end(), Larger_than(x));
    if (q!=v.end()) {
        // ... we found a value > x ...
    }
    // ...
}
```

显然，Larger_than 必须是某种可以：

- 作为谓词调用，例如 pred(first)
- 保存一个值，例如 31 或 x，以便在调用时使用

的东西。

为此，我们需要一个“函数对象”；也就是说，一个可以表现得像函数的对象。我们需要一个对象，因为对象可以存储数据，例如用于比较的值。例如：

```
class Larger_than {
    int v;
public:
    Larger_than(int vv) : v{vv} { }    // store the argument
    bool operator()(int x) const { return x>v; }    // compare
};
```

有趣的是，这个定义使上面的示例按指定方式工作。现在我们只需要弄清楚它为什么有效。当我们说 Larger_than(31) 时，我们（显然）创建了一个 Larger_than 类的对象，将 31 保存在其数据成员 v 中。例如：

```
find_if(v.begin(),v.end(),Larger_than(31))
```

在这里，我们将该对象作为名为 pred 的参数传递给 find_if()。对于 v 的每个元素，find_if() 都会进行一次调用

```
pred(first)
```

这会使用参数 *first 为我们的函数对象调用调用运算符，即 operator()。结果是将元素的值 first 与 31 进行比较。

我们在这里看到，函数调用可以被视为一个运算符，即“()”运算符，就像任何其他运算符一样。“()”运算符也称为函数调用运算符和应用运算符。因此，pred(first) 中的 () 由 Larger_than::operator() 赋予含义，就像 v[i] 中的下标由 vector::operator[] 赋予含义一样。





#### 21.2.1 函数对象的抽象视图

我们这里有一种机制，允许一个“函数”随身携带它所需的数据。显然，函数对象为我们提供了一种非常通用、强大且方便的机制。考虑一下函数对象的更一般概念：

```
class F { // abstract example of a function object
    S s; // state
    public:
    F(const S& ss):s(ss) { /* establish initial state */ }
    T operator()(const S& ss) const
    {
        // do something with ss to s
        // return a value of type T (T is often void, bool, or S)
    }

    const S& state() const { return s; } // reveal state
    void reset(const S& ss) { s = ss; } // reset state
};
```

类 F 的对象在其成员 s 中保存数据。如果需要，函数对象可以拥有许多数据成员。说某物保存数据的另一种说法是它“具有状态”。当我们创建一个 F 时，可以初始化该状态。随时可以读取该状态。对于 F，我们提供了一个操作 state() 来读取该状态，以及另一个操作 reset() 来写入它。但是，在设计函数对象时，我们可以自由提供任何我们认为合适的访问其状态的方式。当然，我们可以使用普通的函数调用表示法直接或间接调用函数对象。我们定义 F 在被调用时接受一个参数，但我们可以定义具有任意所需参数数量的函数对象。

在 STL 中，使用函数对象是参数化的主要方法。我们使用函数对象来指定在搜索中（§21.2.1）要查找的内容，用于定义排序标准（§21.2.2），用于在数值算法中（§21.3）指定算术运算，用于定义值相等的含义（§21.1.3），以及更多用途。使用函数对象是灵活性和通用性的主要来源。

函数对象通常非常高效。特别是，将小函数对象按值传递给模板函数通常会带来最佳性能。原因很简单，但对于更习惯于将函数作为参数传递的人来说却令人惊讶：通常，传递函数对象会产生比传递函数小得多且更快的代码！只有当对象很小（例如零、一或两个字的数据）或按引用传递，并且函数调用运算符很小（例如，使用 < 的简单比较）并定义为内联（例如，其定义在类本身内）时，这才成立。本章中的大多数示例都遵循此模式。小而简单的函数对象高性能的基本原因是它们保留了足够的类型信息，以便编译器生成最优代码。即使是优化器不够复杂的旧编译器，也可以为 Larger_than 中的比较生成简单的“大于”机器指令，而不是调用函数。调用函数通常比执行简单比较操作要慢 10 到 50 倍。此外，函数调用的代码比简单比较的代码大几倍。

#### 21.2.2 类成员上的谓词

正如我们所见，标准算法与基本类型（如 int 和 double）的元素序列配合使用效果良好。然而，在许多领域，类值容器要常见得多。考虑一个在许多领域应用中至关重要的示例：按多个标准对记录进行排序：

```
struct Record {
    string name;        // standard string for ease of use
    char addr[24];      // old style to match database layout
    // ...
};
```

```
vector<Record> vr;
```

有时我们想按名称对 vr 进行排序，有时我们想按地址对其进行排序。除非我们能优雅且高效地同时做到这两点，否则我们的技术实际价值有限。幸运的是，这样做很容易。我们可以写

```
// ...
ranges::sort(vr, Cmp_by_name{});    // sort by name
// ...
ranges::sort(vr, Cmp_by_addr{});    // sort by addr
// ...
```

Cmp_by_name 是一个函数对象，它通过比较两个 Record 的 name 成员来比较它们。Cmp_by_addr 是一个函数对象，它通过比较两个 Record 的 addr 成员来比较它们。为了允许用户指定此类比较标准，标准库排序算法接受一个可选的第三个参数来指定排序标准。Cmp_by_name{} 为 sort() 创建一个 Cmp_by_name 以用于比较 Record。这看起来还可以——意味着我们不介意维护看起来像这样的代码。现在我们要做的就是定义 Cmp_by_name 和 Cmp_by_addr：

```
// different comparisons for Record objects:
```

```
struct Cmp_by_name {
    bool operator()(const Record& a, const Record& b) const
    { return a.name < b.name; }
};
```

```
struct Cmp_by_addr {
    bool operator()(const Record& a, const Record& b) const
    { return strncmp(a.addr, b.addr, 24) < 0; }   // Huh?
};
```

Cmp_by_name 类非常明显。函数调用运算符 operator() 只是使用标准字符串的 < 运算符来比较名称字符串。但是，Cmp_by_addr 中的比较很丑陋。这是因为我们选择了一种丑陋的地址表示：一个 24 个字符的数组（未以空字符结尾）。我们部分是为了展示函数对象如何用于隐藏丑陋且容易出错的代码而选择它，部分是因为这种特定的表示曾经被作为一个挑战呈现给我：“一个 STL 无法处理的丑陋且重要的现实世界问题。”好吧，STL 可以处理。比较函数使用 C（和 C++）标准库函数 strncmp()，它比较固定长度的字符数组，如果第二个字符串在词典顺序上位于第一个字符串之后，则返回负数。如果您需要这种晦涩的比较，请查阅它。

#### 21.2.3 Lambda 表达式

在程序的一个位置定义函数对象（或函数），然后在另一个位置使用它可能很乏味。特别是，如果我们想要执行的操作非常容易指定、易于理解，并且永远不再需要，这会很麻烦。在这种情况下，我们可以使用 Lambda 表达式（§13.3.3）。思考 Lambda 表达式的最佳方式可能是将其视为定义函数对象（带有 operator() 的类）并立即创建其对象的简写表示法。例如，我们本可以写

```
...
ranges::sort(vr, [](const Record& a, const Record& b) { return a.name < b.name; });
...
ranges::sort(vr, [](const Record& a, const Record& b) { return strncmp(a.addr, b.addr, 24) < 0; });
...
```

在这种情况下，我们想知道命名函数对象是否会产生更易于维护的代码。也许 Cmp_by_name 和 Cmp_by_addr 有其他用途。

但是，考虑 §21.1.3 中的 find_if 示例。在那里，我们需要将一个操作作为参数传递，并且该操作需要随身携带数据：

```
void f(list<double>& v, int x)
{
    auto p = ranges::find_if(v, [](double a) { return a>31; });
    if (p!=v.end()) {
        // ... we found a value > 31 ...
    }

    auto q = ranges::find_if(v, [&](double a) { return a>x; });
    if (q!=v.end()) {
        // ... we found a value > x ...
    }
    ...
}
```

与局部变量 x 的比较使 Lambda 版本很有吸引力。特别是，不需要在两个地方查看就能理解发生了什么，这非常有帮助。当唯一的操作没有明显的简单名称时，这可能很重要。

[], [&] 和 [=] 称为 Lambda 捕获：

- []: 如果 [ 和 ] 之间没有任何内容，Lambda 就像普通函数一样：它可以访问其参数、其自己的局部变量以及全局（命名空间）作用域中的名称（§7.3）。
- [&]: 如果使用 [&]，Lambda 还可以使用其定义所在作用域（即其封闭作用域）中的名称。现在它表现得像一个局部函数。
- [=]: 你甚至可以要求访问封闭作用域中变量的副本：[=]。

还有更微妙的捕获方式，但那些超出了本书的范围。





### 21.3 数值算法

大多数标准库算法处理数据管理问题：它们复制、排序、搜索等数据。然而，少数算法有助于数值计算。在进行计算时，这些数值算法可能很重要，并且它们作为在 STL 框架内表达数值算法的示例。

以下是一些 STL 风格的标准库数值算法：

| 签名 | 描述 |
| :--- | :--- |
| `x=accumulate(b,e,i)` | 对一系列值求和；例如，对于 {a,b,c,d} 生成 i+a+b+c+d。结果 `x` 的类型是初始值 `i` 的类型。 |
| `x=inner_product(b,e,b2,i)` | 将两个序列中成对的值相乘并求和结果；例如，对于 {a,b,c,d} 和 {e,f,g,h} 生成 i+a*e+b*f+c*g+d*h。结果 `x` 的类型是初始值 `i` 的类型。 |
| `r=partial_sum(b,e,r)` | 生成 `[b:e)` 中前 `n` 个元素的部分和序列；例如，对于 {a,b,c,d} 生成 {a, a+b, a+b+c, a+b+c+d}。 |
| `r=adjacent_difference(b,e,b2,r)` | 生成 `[b:e)` 中元素之间的差值序列；例如，对于 {a,b,c,d} 生成 {a,b-a,c-b,d-c}。 |
| `iota(b,e,v)` | 用值 `v, v+1, v+2, ...` 填充范围 `[b:e)`。这些值使用前缀 `++` 计算。 |
| `x=midpoint(a,b)` | 计算 `a` 和 `b` 之间的中点；大约是 `(a+b)/2` 且不会溢出 |
| `x=gcd(a,b)` | `x` 是 `a` 和 `b` 的最大公约数 |
| `x=lcm(a,b)` | `x` 是 `a` 和 `b` 的最小公倍数 |

我们将在此描述前两个，如果你有需要，可以自行探索其余算法。此外，还有 inclusive_scan()、exclusive_scan()、transform_inclusive_scan() 和 transform_exclusive_scan()，但这些超出了本书的范围。

#### 21.3.1 累加

最简单且最有用的数值算法是 accumulate()。在其最简单的形式中，它对一系列值求和：

```
template<Input_iterator In, Number T>
T accumulate(In first, In last, T init)
{
    while (first!=last) {
        init = init + *first;
        ++first;
    }
    return init;
}
```

给定一个初始值 init，它只是将 [first:last) 序列中的每个值加到该变量上并返回总和。用于计算总和的变量 init 通常被称为累加器。例如：

```
int a[] = { 1, 2, 3, 4, 5 };
cout << accumulate(a, a+sizeof(a)/sizeof(int), 0);
```

这将打印 15，即 0+1+2+3+4+5（0 是初始值）。显然，accumulate() 可用于各种序列。

```
void f(vector<double>& v, int* p, int n)
{
    double sum = accumulate(v.begin(), v.end(), 0.0);
    int sum2 = accumulate(p,p+n,0);
}
```

出于神秘的原因，数值算法的范围版本未进入 C++20，但它们不难定义。例如：

```
template<Input_range R, output_iterator Out, typename T>
T accumulate(R r, Out oo, T init)
{
    return accumulate(begin(r),end(r),oo,init);
}
```

结果（总和）的类型是 accumulate() 用于保存累加器的变量的类型。这提供了一种可能很重要的灵活性。例如：

```
void g(vector<int>& v)
{
    int s1 = accumulate(v, 0);              // if sum into an int
    long s1 = accumulate(v, long(0));       // if sum the ints into a long
    double s2 = accumulate(v, 0.0);         // if sum the ints into a double
}
```

在某些计算机上，long 比 int 具有更多有效数字。double 可以表示比 int 更大（和更小）的数字，但可能精度较低。

使用你希望存放结果的变量作为初始值，是指定累加器类型的常见惯用法：

```
void f(vector<double>& v)
{
    double s1 = 0;
    s1 = accumulate(v, s1);
    s2 = accumulate(v, s2);        // oops
    float s3 = 0;
    accumulate(v, s3);             // oops
}
```

请记住初始化累加器，并将 accumulate() 的结果赋给变量。在此示例中，s2 在自身被初始化之前就被用作初始值；因此结果是未定义的。我们将 s3 传递给 accumulate()（按值传递；参见 §7.4.3），但结果从未被赋值给任何地方；这种编译纯属浪费时间。

#### 21.3.2 泛化 accumulate()

因此，基本的三参数 `accumulate()` 执行加法。然而，还有许多其他有用的操作，例如乘法和减法，我们可能希望对序列执行这些操作，因此 STL 提供了第二个四参数版本的 `accumulate()`，我们可以在其中指定要使用的操作：

```
template<InputIterator In, typename T, invocable<T, In::value_type> BinOp>
[nodiscard] // I warn if the return value isn't used by a caller
T accumulate(In first, In last, T init, BinOp op)
{
    while (first!=last) {
        init = op(init, *first);
        ++first;
    }
    return init;
}
```

invocable 概念来自标准库（§18.1.3）。任何接受累加器类型和迭代器的 `value_type` 两个参数的二元运算都可以在此处使用。例如：

```
vector<double> a = { 1.1, 2.2, 3.3, 4.4 };
cout << accumulate(a.begin(), a.end(), 1.0, multiplies<double>());
```

这将打印 35.1384，即 1.0*1.1*2.2*3.3*4.4（1.0 是初始值）。此处提供的二元运算符 `multiplies<double>()` 是一个标准库函数对象，用于乘法；`multiplies<double>()` 乘以 double，`multiplies<int>()` 乘以 int，等等。还有其他二元函数对象：plus（它相加）、minus（它相减）、divides 和 modulus（它取余数）。

请注意，对于浮点数，明显的初始值是 1.0。

与 `sort()` 示例（§21.2.2）一样，我们通常关心类对象中的数据，而不仅仅是普通内置类型。例如，我们可能希望根据单价和单位数量计算物品的总成本：

```
struct Record {
    double unit_price;
    int units; // number of units sold
    // ...
};
```

我们可以让 `accumulate` 的运算符从 `Record` 元素中提取 `units`，并将其乘到累加器值上：

```
double price(double v, const Record& r)
{
    return v + r.unit_price * r.units; // calculate price and accumulate
}
```

```
void f(const vector<Record>& vr)
{
    double total = accumulate(vr.begin(), vr.end(), 0.0, price);
    // ...
}
```

我们“偷懒”了，使用了函数而不是函数对象来计算价格——只是为了表明我们也可以这样做。我们倾向于优先使用函数对象（包括 lambda）：

- 如果它们需要在调用之间存储一个值，或
- 如果它们足够短，以至于内联可以带来改变（最多几个原始操作）

在此示例中，我们可能出于第二个原因选择了函数对象。

试试这个
定义一个 vector<Record>，用四条你选择的记录初始化它，并使用上面的函数计算它们的总价格。

#### 21.3.3 内积

取两个向量，将相同下标的每对元素相乘，然后将所有这些乘积相加。这称为两个向量的内积，是许多领域（例如，物理学和线性代数）中最有用的操作。如果你更喜欢代码而非文字，以下是 STL 版本：

```
template<Input_iterator In, input_iterator In2, typename T>
T inner_product(In first, In last, In2 first2, T init)
// Note: this is the way we multiply two vectors (yielding a scalar)
{
    while(first!=last) {
        init = init + (*first) * (*first2); // multiply pairs of elements
        ++first;
        ++first2;
    }
    return init;
}
```

这将内积的概念推广到任何类型元素的任何种类序列。作为示例，考虑 §20.2.3 中的股票市场指数示例。其工作原理是取一组公司并为每个公司分配一个“权重”。我们可以用单个 inner_product 调用替换计算 DJII 的循环，该循环使用 dow_price 和 dow_weight 的向量版本：

```
double dj_index = inner_product( // multiply (weight*value) pairs and add
    dow_price.begin(), dow_price.end(),
    dow_weight.begin(),
    0.0
);
```

```
cout << "DJ value = " << dj_index << '\n';
```

请注意，inner_product() 接受两个序列。然而，它只接受三个参数：只提到了第二个序列的开头。第二个序列应至少包含与第一个序列一样多的元素。如果不是，则会发生运行时错误。就 inner_product() 而言，第二个序列比第一个序列包含更多元素也是可以的；那些“多余元素”将简单地不被使用。





试试这个
定义一个接受两个输入范围的 inner_product()。然后用你的版本尝试上面的示例。

#### 21.3.4 泛化 inner_product()

inner_product() 可以像 accumulate() 一样进行泛化。不过，对于 inner_product() 我们需要两个额外的参数：一个用于将累加器与新值组合，这与 accumulate() 完全相同；另一个用于组合元素值对：

```
template<input_iterator In, input_iterator In2, typename T, typename BinOp, typename BinOp2>
requires invocable<BinOp,T,In::value_type>
&& invocable<BinOp2,T,In2::value_type>
T inner_product(In first, In last, In2 first2, T init, BinOp op, BinOp2 op2)
{
    while(first!=last) {
        init = op(init, op2(*first, *first2));
        ++first;
        ++first2;
    }
    return init;
}
```

我们甚至可以直接使用 dow_price 和 dow_weight 的 map 版本进行一些计算。特别是，我们可以使用标准库算法 inner_product()（§21.3.3）来计算指数。我们需要从各自的 map 中提取股票值和权重并将它们相乘。我们可以轻松编写一个函数，为任何两个 map<string,double> 执行此操作：

```
double weighted_value(const pair<string,double>& a, const pair<string,double>& b)
// if extract values and multiply
{
    return a.second * b.second; // using the pairs' second member
}
```

现在我们只需将该函数插入 inner_product() 的泛化版本中，就能得到我们的指数值：

```
double dj_index = inner_product(
    dow_price.begin(), dow_price.end(), // all companies
    dow_weight.begin(), // their weights
    0.0, // initial value
    plus<double>(), // add (as usual)
    weighted_value // extract values and weights, then multiply
);
```

inner_product() 的 ranges 版本会让那段代码更加优雅。

### 21.4 复制

在 §21.1.1 中，我们认为 find() 是“最简单的实用算法”。当然，这一观点可以被讨论。许多简单的算法都很有用——即使有些是轻而易举就能写出的。但既然别人已经为你编写并调试好了代码，无论多么简单，为什么还要费心编写新代码呢？说到简单和实用，copy() 也能与 find() 一较高下。STL 提供了三个版本的 copy：

| | 复制操作 |
| :--- | :--- |
| `b2=copy(b,e,b2)` | 将 [b:e) 复制到 [b2:b2+(e-b))。 |
| `b2=unique_copy(b,e,b2)` | 将 [b:e) 复制到 [b2:b2+(e-b))；抑制相邻副本。 |
| `b2=copy_if(b,e,b2,p)` | 将 [b:e) 复制到 [b2:b2+(e-b))，但仅复制满足谓词 p 的元素。 |

#### 21.4.1 最简单的复制：copy()

基本的 copy 算法定义如下：

```
template<input_iterator In, Output_iterator Out>
Out copy(In first, In last, Out res)
{
    while (first!=last) {
        *res = *first;    // copy element
        ++res;
        ++first;
    }
    return res;
}
```

给定一对迭代器，copy() 将一个序列复制到由指向其首元素的迭代器指定的另一个序列中。例如：

```
void f(vector<double>& vd, list<int>& li)
    // copy the elements of a list of ints into a vector of doubles
{
    if (vd.size() < li.size())
        error("target container too small");
    copy(li.begin(), li.end(), vd.begin());
    // ...
}
```

请注意，copy() 的输入序列类型可以与输出序列类型不同。这是 STL 算法的一种有用的通用性：它们适用于各种序列，而不会对其实现做出不必要的假设。我们记得检查输出序列中是否有足够的空间来容纳我们放入的元素。检查此类大小是程序员的工作。STL 算法是为最大通用性和最佳性能而编程的；它们默认不会进行范围检查或其他可能代价高昂的测试来保护用户。有时，你会希望它们这样做，但当你需要检查时，可以像我们上面那样添加检查。

#### 21.4.2 泛化复制：copy_if()

copy() 算法无条件复制。unique_copy() 算法抑制具有相同值的相邻元素。第三个复制算法仅复制谓词为真的元素：

```
template<input_iterator In, output_iterator Out, predicate<In::value_type> Pred>
Out copy_if(In first, In last, Out res, Pred p)
// copy elements that fulfill the predicate p into res
{
    while (first!=last) {
        if (p(*first)) {
            *res = *first;
            ++res;
        }
        ++first;
    }
    return res;
}
```

例如，使用 copy_if() 的 ranges 版本，我们可以像这样复制序列中所有大于 6 的元素：

```
void f(const vector<int>& v) // copy all elements with a value larger than 6 into v2
{
    vector<int> v2(v.size());
    ranges::copy_if(v, v2.begin(), [](int x){ return x>6;});
    // ...
}
```

### 21.5 排序与搜索

通常，我们希望数据是有序的。我们可以通过使用维护顺序的数据结构（如 map 和 set）来实现这一点，也可以通过排序来实现。STL 中最常见、最有用的排序操作是我们已经多次使用过的 sort()。默认情况下，sort() 使用 < 作为排序标准，但我们也可以提供自己的标准：

```
template<random_access_iterator Ran>
void sort(Ran first, Ran last);

template<random_access_iterator Ran, less_than_comparable<Ran::value_type> Cmp>
void sort(Ran first, Ran last, Cmp cmp);
```

作为基于用户指定标准进行排序的示例，我们将展示如何在不考虑大小写的情况下对字符串进行排序：

```
struct No_case {
    bool operator()(const string& x, const string& y) const // is lowercase(x) < lowercase(y)?
    {
        for (int i = 0; i<x.length(); ++i) {
            if (i == y.length()) // y<x
                return false;
            char xx = tolower(x[i]);
            char yy = tolower(y[i]);
            if (xx<yy) // x<y
                return true;
            if (yy<xx) // y<x
                return false;
        }
        if (x.length()==y.length()) // x==y
            return false;
        return true; // x<y (fewer characters in x)
    }
};
```

```
void sort_and_print(vector<string>& vc)
{
    ranges::sort(vc,No_case{});
    for (const auto& s : vc)
        cout << s << '\n';
}
```

一旦序列被排序，我们就不再需要使用 find() 从头开始搜索；我们可以利用顺序进行二分查找。基本上，二分查找的工作原理如下：

- 如果元素的值等于 x，我们就找到了！
- 如果元素的值小于 x，任何值为 x 的元素都必须在右侧，因此我们查看右半部分（对该半部分进行二分查找）。
- 如果 x 的值小于元素的值，任何值为 x 的元素都必须在左侧，因此我们查看左半部分（对该半部分进行二分查找）。
- 如果我们到达了最后一个元素（无论向左还是向右）仍未找到 x，那么不存在具有该值的元素。

对于较长的序列，二分查找比 find()（一种线性搜索）快得多。用于二分查找的标准库算法是 binary_search() 和 equal_range()。我们所说的“较长”是什么意思？这取决于具体情况，但十个元素通常足以让 binary_search() 相对于 find() 具有优势。对于 1000 个元素的序列，binary_search() 大约会比 find() 快 200 倍，因为其开销是 O(log2(N))；参见 §20.3。

binary_search 算法有两个变体：

```
template<random_access_range Ran, typename T>
bool binary_search(Ran r, const T& val);

template<random_access_range Ran, typename T, predicate<Ran::value_type,Ran::value_type> Cmp>
bool binary_search(Ran r, const T& val, Cmp cmp);
```

显然，也有接受一对迭代器的版本。这些算法要求并假设其输入序列是排序过的。如果不是，“有趣的事情”，例如无限循环，可能会发生。binary_search() 只是告诉我们一个值是否存在：

```
void f(vector<string>& vs)
// vs is sorted
{
    if (binary_search(vs.begin(),vs.end(),"starfruit")) {
    // if we have a starfruit
    }
    // ...
}
```

因此，当我们只关心一个值是否在序列中时，binary_search() 是理想的选择。如果我们关心找到的元素，可以使用 lower_bound()、upper_bound() 或 equal_range()（PPP2,§23.4）。在我们关心找到哪个元素的情况下，原因通常是该对象包含的信息不仅仅是键，可能存在许多具有相同键的元素，或者我们想知道哪个元素满足了搜索标准。例如：

```
template<class T>
void print_same(const vector<T>& v, const T& x)
{
    for (const auto& x : ranges::equal_range(v,x)) // equal_range() returns a sub-range
        cout << x << '\n';
}
```

### 练习

- 1. 从文件中读取一些浮点值（至少 16 个值）到名为 vd 的 vector<double> 中。
- 2. 将 vd 输出到 cout。
- 3. 创建一个与 vd 具有相同元素数量的 vector<int> 类型的 vi；将 vd 的元素复制到 vi 中。
- 4. 将 (vd[i], vi[i]) 的对输出到 cout，每行一对。
- 5. 输出 vd 元素的总和。
- 6. 输出 vd 元素之和与 vi 元素之和的差值。
- 7. 有一个名为 reverse 的标准库算法，它接受一个序列（一对迭代器）作为参数；反转 vd，并将 vd 输出到 cout。
- 8. 计算 vd 中元素的平均值；输出它。
- 9. 创建一个名为 vd2 的新 vector<double>，并将 vd 中所有值低于（小于）平均值的元素复制到 vd2 中。
- 10. 对 vd 进行排序；再次输出它。





## Review

- [1] 有哪些有用的 STL 算法示例？
- [2] find() 的作用是什么？至少举出五个示例。
- [3] count_if() 的作用是什么？
- [4] sort(b,e) 使用什么作为其排序标准？
- [5] STL 算法如何将容器作为输入参数？
- [6] STL 算法如何将容器作为输出参数？
- [7] STL 算法通常如何指示“未找到”或“失败”？
- [8] 什么是函数对象？
- [9] 函数对象与函数在哪些方面不同？
- [10] 什么是谓词？
- [11] 为什么会使用函数或函数对象而不是 lambda 作为参数？
- [12] accumulate() 的作用是什么？
- [13] inner_product() 的作用是什么？
- [14] 当我们可以“只写一个简单循环”时，为什么要使用 copy 算法？
- [15] 什么是二分查找？

## Terms

| accumulate() | find_if() | searching | algorithm |
| --- | --- | --- | --- |
| function object | sequence | application: () | generic |
| set | sort() | iota() | find() |
| inner_product() | sorting | binary_search() | upper_bound() |
| lambda | copy() | lower_bound() | predicate |
| unique_copy() | copy_if() | equal_range() | invocable |

## Exercises

- [1] 浏览本章，完成所有尚未做过的“试一试”练习。
- [2] 找到一个可靠的 STL 文档来源，列出每个标准库算法。
- [3] 自己实现 count()。测试它。
- [4] 自己实现 count_if()。测试它。
- [5] 如果不能返回 end() 来指示“未找到”，我们需要做什么？重新设计并重新实现 find() 和 count()，使其接受指向第一个和最后一个元素的迭代器。将结果与标准版本进行比较。
- [6] 为 vector<int> 编写一个二分查找函数（不使用标准库函数）。你可以选择任何喜欢的接口。测试它。你对自己的二分查找函数是否正确有多大把握？现在为 list<string> 编写一个二分查找函数。测试它。这两个二分查找函数彼此有多相似？如果你不知道 STL，你认为它们会有多相似？
- [7] 定义一个 Order 类，包含（客户）姓名、地址、日期和 vector<Purchase> 成员。Purchase 是一个包含（产品）名称、unit_price 和 count 成员的类。定义从文件读取和写入 Orders 的机制。定义打印 Orders 的机制。创建一个包含至少十个 Orders 的文件，将其读入 vector<Order>，按名称（客户）排序，并将其写回文件。创建另一个包含至少十个 Orders 的文件，其中大约三分之一与第一个文件中的相同，将其读入 list<Order>，按地址（客户）排序，并将其写回文件。使用 std::merge() 将两个文件合并到第三个文件中。
- [8] 计算前一个练习中两个文件中订单的总价值。单个 Purchase 的价值（当然）是其单价乘以数量。
- [9] 为将 Orders 输入到文件中提供 GUI 界面。
- [10] 为查询 Orders 文件提供 GUI 界面。例如，“查找来自 Joe 的所有订单”，“查找文件 Hardware 中订单的总价值”，“列出文件 Clothing 中的所有订单”。提示：首先设计一个非 GUI 界面；然后，在此基础上构建 GUI。
- [11] 编写一个程序来“清理”文本文件，以供单词查询程序使用；也就是说，将标点替换为空格，将单词转换为小写，将 don't 替换为 do not（等等），并删除复数（例如，ships 变为 ship）。不要过于雄心勃勃。例如，一般来说很难确定复数，所以如果你同时发现 ship 和 ships，就只删除一个 s。在至少包含 5000 个单词的真实世界文本文件（例如，研究论文）上使用该程序。
- [12] 编写一个程序（使用前一个练习的输出）来回答诸如：“文件中 ship 出现了多少次？”“哪个单词出现频率最高？”“文件中最长的单词是什么？”“最短的是什么？”“列出所有以 s 开头的单词。”“列出所有四个字母的单词。”等问题。
- [13] 为前一个练习的程序提供 GUI。

## Postscript

STL 是 ISO C++ 标准库中涉及容器和算法的部分。因此，它提供了非常通用、灵活且有用的基本工具。它可以为我们节省大量工作：重新发明轮子可能很有趣，但很少有成果。除非有充分的理由不使用，否则请使用 STL 容器和基本算法。而且，STL 是泛型编程的一个示例，展示了具体问题和具体解决方案如何催生一组强大且通用的工具。如果你需要操作数据——大多数程序员都需要——STL 提供了一个示例、一组想法和一种方法，通常可以提供帮助。

## Index

> 知识分为两种。
> 我们自己了解一门学科，
> 或者我们知道
> 在哪里可以找到关于它的信息。
> ——塞缪尔·约翰逊

- Token
- != 不相等 500
- & 地址 439
- 引用到 194, 196
- && 移动 494
- 右值引用 494
- () 应用, 运算符 610
- 调用, 运算符 610
- 初始化器 46
- vector 初始化器 72
- . 内容 439
- 解引用 440, 444
- 迭代器 553
- += 缩放 40
- + 加法 34
- 连接 36
- ++ 递增 39, 58
- 迭代器 553
- += 39
- -> auto 205
- 解引用 444
- 成员访问 444
- . 成员 73, 223
- 成员访问 444
- // 注释 163
- /* 注释 19
- :: 144
- 成员 229
- 命名空间 209
- ; 分号 59
- << 输出运算符 19
- 用户定义 266
- < 小于 500
- 小于运算符 58
- 顺序 604
- = 494
- == 和 35
- 赋值 36
- 赋值运算符 57, 490
- 删除 375
- 初始化器 32, 46
- Vector 赋值 507
- == 和 = 35
- 相等 34, 500, 604
- 相等运算符 57
- 迭代器 553
- = 初始化器 46
- =0 纯虚函数 374
- >> 输入运算符 31, 33
- string 33
- 用户定义 267
- [] lambda 412
- map 578
- 下标 444, 464, 466
- {} 块 484
- 块 66
- format() 参数 281
- 初始化器 36, 46
- lambda [] 412
- ~ 析构函数名 448

### A

- AA 2
- 抽象类 361
- 抽象 54
- 访问 373
  - .成员 444
  - -> 成员 444
  - 控制 362
- accumulate() 614
- 累加器, 累积 201
- 临时多态 517
- Ada 516
- 加法, + 34
- 地址, & 439
- adjacent_difference() 614
- 年龄组示例 397
- Alan Perlis 483
- Alexander Stepanov 151
- Alex Stepanov 435, 553
- 算法 517
  - 和容器 553
  - 失败 604
  - 最小值 614
  - 并行 604
  - 范围 604
  - 标准库 604
  - STL 604
  - string 604
- 全部, 规则 496
- 分配, new 443
- 分配器 523

- 几乎容器 593
- 替代方案
  - I/O 错误处理 261
  - 到指针 472
- 分析 117
- 动画 426
- 动画 32
- Anya 449
- Anya 应用程序
  - 域 356
  - operator() 610
- Application_gui_main() 421
- 近似 392
- 参数 69
  - [] format() 281
  - 检查函数 199
  - 转换函数 199
  - 声明 190
  - 默认 387
  - 错误 94
  - 找到 90
  - 名称 191
  - 指针 470
  - 值模板 521
- 算术指针 466
- 数组 443
  - 关联 578
  - 内置 594
- 数组 473, 593
- 断言 104
- 断言 36

- = Vector 507
  - 和初始化 38
  - 复制 490
  - 移动 494
  - 运算符, 49, 57, 490
  - 自身 491
- 关联
  - 数组 578
  - 容器 578
- attach() 291
- 属性
  - [[fallthrough]] 64
  - [[nodiscard]] 616
- auto 361
  - 返回类型 205
  - 返回变量 46
- 自动存储 442
- 避免错误 99
- Axis 297, 385, 390

### B

- b, format() 282
- bad() 588
- bad_cast 580
- 基类 318, 367
- 基础保证 533
- begin() 594
- end() 500
- 行为 OOP 376
- 参考文献 13
- 大 O 表示法 585, 621
- 二叉树 580
- 二元操作, 概念 520
- binary_search() 621
- bind() 580
- Bjarne Stroustrup 10, 13
- 块, {} 66
- 函数体 69
- Box 69
- 自底向上, 自顶向下 128
- 盒子, 对话框 417
- Brian Kernighan 17
- 浏览器 I/O 410
- 缓冲区 143
  - I/O 253
  - 溢出 465
- 构建器, GUI 431
- 内置
  - 数组 594
  - 类型 222
- Button 415
- 字节 439

### C

- C
- C++ 和 10
- 带有类 10
- C++
  - 和 C 10
  - 和 Simula 10
  - 编译器 12
  - 核心准则 10, 12
  - 设计 11
  - 异常 11
  - 基金会 12
  - 历史 10
  - ISO 8
  - 稳定性 11
- C++11 11
- C++14 11
- C++17 11
- C++20 11
- C++98 10
- 计算器示例 119

- 调用
  - 虚函数调用开销 370
  - 实现, 函数 200
  - 运算符 () 610
  - 递归函数 203
  - 栈, 跟踪 203
- 被调用方
  - 错误处理 91
- 调用方
  - 错误处理 90
- capacity(), Vector 506
- 捕获, lambda 613
- case 62
- call() 471
- 回调 95
  - 异常 95
  - try 530
- 迭代器类别 597
- CC 2
- CG 12
- char 32
- 字符字面量 32
- Checked_iterator 599
- 作弊 599
  - 函数参数 199
  - 可选 527
  - 范围 525
- chrono 245, 586
- Chrono 513
- cin 输入流 31
- Circle 342
  - 和 Ellipse 345
- 类 123, 226
  - 抽象 361
  - 基 318, 367
  - 构造函数 227
  - 派生 367, 370
  - 垃圾回收 316
  - GUI 界面 316
  - 层次结构 368
  - 实现 223
  - 接口 223, 237
  - 成员 123, 223
  - 成员函数 226
  - 参数化 517
  - 私有 142
  - 公有 142
  - 静态 186
  - 模板 517
- 分类, I/O 252
- 清理代码 158
- 裁剪 339
- Clock 329
  - 和 Polygon 334
  - 和 Rectangle 302
- 代码
  - 清理 158
  - 文件, 对象 21



- file_source 21
- generalized 547
- pseudo 119
- ugly 56, 190
- Color 323
- invisible 339
- RGB 323
- comparison 102, 162
- // 19
- /= 163
- comparison operator 500
- complexity 527
- compilation 21
- compiler 12
- C++ 12
- explore 12
- compiler construction 204
- error 24, 84, 86
- completing a program 152
- compiler-deduced 52
- constructor 204
- concatenation, + 36
- concept, predicate 620
- concept 518
  - binary_operation 520
  - concept_map 520
  - copyable 520
  - derived_from 520
  - equality_comparable 519
  - equality_comparable_with 519
  - floating_point 520
  - forward_iterator 519
  - indirect_unary_predicate 520
  - input_iterator 519
  - integral 520
  - invocable 616, 618
  - invocable 520
  - movable 520
  - output_iterator 519
  - predicate 519
  - random_access_iterator 519
  - random_access_range 519
  - range 519
  - regular 520
  - semiregular 520
  - sortable 520
  - totally_ordered 520
  - totally_ordered_with 520
- console I/O 410
- const 57
  - declaration 184
  - member function 242
  - reference, pass-by 194
- constant 56
  - expression 56
- magic 159
  - symbolic 159
- consteval 205
- constexpr 56, 204
- constraint on solution 527
- construct_at() 524
- constructor 227
  - copy 239, 489
  - default 240, 496
  - explicit 497
  - move 494
- contains 553
  - algorithm and 553
- almost 593
- and inheritance 520
- assignment 578
- list 591
- map 578
- multimap 591
- multiset 591
- set 589
- STL 592
- unordered_map 585
- vector 591
- construction of 439
- contract 104
- control 414
  - access 362
  - inversion 441, 411, 422
- composition argument 199
- function 45
- narrowing 45
- to enum 234
- conversion 46
- convertible_to_accept 520
- coordinate 296
- copy 488
  - assignment 490
  - constructor 239, 489
  - deep 492
  - default 488
  - elision 494
  - I/O example 594
  - shallow 492
- copy() 487, 619
- copyable concept 520
- copy() 620
- Code Guidelines C++ 10, 12
- correctness 53
- cryptography memory 440
- cost 370
  - of virtual call 370
  - of virtual memory 370
- Courtney 449
- cout output stream 19
- cpp 21
- override 12
- C-style string 471

## D

- ::d_format() 282
- data 546
- data graphing 397
- date 589
- Date example 266, 270
- David Wheeler 65, 545
- deadlock 446
- delete 465
- delete[] 446
- debugging 101, 498
- GUI 427
- declarator 42, 181
  - argument 190
  - const 184
  - function 71
  - return type 190
  - union 210
  - variable 184
- deep copy 492
- default 387
  - argument 240, 496
  - copy 488
  - destructor 448
  - initialization 34, 185
  - member initializer 242
- default 62
- default_random_engine 108
- definition 42, 182
  - function 69
  - in-class 144
  - member 229
  - operator 236, 501
- delete 375
  - deallocation 446
  - naked 450
  - new 446
- delete[] deallocation 446
- dereference 444
  - * 444
  - -> 440, 444
- nullptr 469
- derived 366
  - class 367, 370
- derived_from concept 520
- design 117
  - C++ 11
  - strategy 117
- destroy() 523
- destroy_all() 564
- destructor 447-448
  - default 448
  - generated 448
  - member 448
  - pointer 496
  - resource 496
  - virtual 449, 496
- development strategy 117
- device 252
  - input 252
  - output 252
- dialog box 417
- directive, using 210
- dispatch 367
- dial() 290
- distribution, random number 108
- divide-and-conquer 54
- domain, application 356
- Donald Knuth 666
- do-while 32
  - int to 89
- doubly-linked list 556, 591
- Doug McIlroy 577
- Doug McIlroy 583
- draw() 291
- draw_all() example 518
- Drill 3, 24
- duration 587
- duration_cast 588
- dynamic memory 442

## E

- editor example 566
- efficiency 53, 527
- Einstein, Albert 151
- Ellipse copy 494
- Ellipse 344
  - Circle and 345
- else 60
- empty statement 59
  - string 34
  - string 72
- encapsulation private 368
- end() 594
  - begin() 500
  - fail 604
- engine, random number 108, 588
- entity 184
- enum class 233
  - conversion to 234
- enumeration 233
- plain 235
- scoped 233
- underlying type 234
- enumeration, enum 233
- enumerator 233
- enum() 234
- eof() 288
- equal_ = 34, 500, 604
- equality operator, == 57
- equality_comparable, concept 519
- equality_comparable_with concept 519
- erase() 622
  - list 562
  - Vector 564
  - vector 562
- error
  - argument 94
  - avoiding 99
  - compile-time 24, 84, 86
  - finding 99
  - handling 154
  - handling alternatives, I/O 261
  - handling, callee 91
  - handling, caller 90
  - input 92
  - I/O 258
  - link-time 24, 84, 88
  - logic 24, 84, 89
  - range 95, 465
  - reporting 89
  - run-time 24, 84, 89
  - sources of 85
  - syntax 84, 86
  - throw on I/O 260
  - types 465
- error() 84, 487
- errors 90
- essential operation 495
- estimation 100
- Euler, Leonard 1
- evaluator 1
  - order of 206-207
  - short-circuit 207
- evolution, C++ 11
- example 1
  - age group 397
  - calculator 119
  - copy I/O 594
  - Date 266, 270
  - Duration 83
  - draw_all() 518
  - editor 566
  - exponentiation 392
  - Expression 128
  - Fruit 589
  - getitem() 261
  - get_int() 264
  - gods 452
  - grid 321
  - grow() 503
  - int_to_month() 234
  - Linked_list 546, 554
  - Larger_than 610
  - Lines_window 419
  - Link 452
  - Menu 418
  - N 620
  - Output_range 598
  - palindrome() 76, 475
  - Random 588
  - Reading 257
  - read_value() 261
  - Record 612
  - skip_to_int() 263
  - suspicious() 530
  - TCP/IP 579
  - trace 74, 256
  - Text_iterator 569
  - to_int() 234
  - Token 121
  - Token_stream 142
  - token-like 426
  - Vector 437, 451, 502, 514, 522, 534, 560, 564
  - word counting 578
- except 525
- catch 95
- exception 98
  - out_of_range 96
  - resource and 529
  - runtime_error 98
- exception 98
- exception execution 23
- executable file 23
- Exercise 3
- expect() 105
- expression 497
- expression compiler 12
- exponential_distribution 108
- exponentiation example 392
- export 211
- expression 55
  - constant 56
  - lambda 106, 389, 613
- Expression example 128
- extern 182

## F

- fail algorithm 604
- end() 604
- fail() 258
- fall through 192
- [fallthrough] attribute 64
- false 32
- false creep 127, 135
- Feynman, Richard 251
- file 254
  - executable 23
  - header 25, 213
  - object code 21
  - read 256, 261
  - seek 264
  - stream, filestream 255
  - stream, ifstream 255
  - stream, ofstream 255
- fill() 304
- finally() 542
- find() 605
- find_if() 608
- finding factor 99
- first() 580
- five, rule of 496
- floating_point literal 32
- floating_point, concept 520
- Font 347
- for 73, 562
  - range statement 67
- formal argument 190
- format() 281
- format() argument {} 281
- :b 282
- :d 282
- :x 282
- forward_iterator, concept 519
- forward_list 592
- Foundation, C++ 12
- framework 108
- free store 442
- free() 472
- Fruit example 589
- fstream file 255
- Function 68
  - activating record 201
  - argument checking 199
  - argument conversion 199
  - body 69
  - class member 200
  - call, recursive 203
  - call stack 203
  - class member 226
  - const member 242
  - declaration 71
  - definition 69
  - definition, member 229
  - graphing 382
  - hash 585
  - local 613
  - member 73
  - modifying 243
  - object 610-611
  - parameterized 517
  - pure virtual 374
  - purpose of 69
  - table 569
  - template 517
  - utility 265
  - virtual 367, 370
- Function 299, 386

## G

- Gavin 571
- generalize code 547
- generated destructor 448
- generation random number 109
- type 516
- generic programming 517-518
- Gerald Weinberg 51
- getline() example 261
- git 354
- git init example 354
- global initialization of 208
- gods example 186
- gods example 452
- good() 258
- grammar 127
  - notation 129
- graphical notation 357
- graphical layout 400
- graphics 290, 356
  - interface class 316
  - model 295
- graphical data 397
- function 382
- Graph_lib namespace 292
- graph example 321
- graph example 73
- grow() factor 503
- guarantee basic 533
- no-throw 533
- resource 533
- strong 533
- GUI builder 431
- debugging 427
- interface class 316
- I/O 410
- starting with 311
- Guidelines, C++ Core 10, 12
- gui_main() 367
- Application 421

## H

- handling, error 154
- hash
  - function 585
  - table 578
- header
  - file 25, 213
  - PPP.h 11
  - PPP/readers.h 11
- heap 444
- Hein, Piet 221
- Hello, World! 18
- hiding, implementation 453
- hierarchy, class 368
- high-level programming 7
- history, C++ 10

## I

- ideal 380
- ideals, STL 549
- if statement 60
- ifstream file stream 255
- Image 306, 350
- implementation 117
  - class 223
  - function call 200
  - hiding 453
  - inheritance 376
- implicit
  - release 530
  - release of resource 448
- import 20, 211
- In_box 416
- in_class
  - definition 144
  - initializer 242
- #include 25, 213
- increment, ++ 39, 58
- indentation 190
- indirect_unary_predicate, concept 520
- interface
  - container and 520
  - implementation 376
  - interface 376
  - initialization 376
  - assignment and 38
  - default 34, 185
  - of global 208
  - with list 486
- initializer
  - {} 36, 46
  - () 46
  - = 32, 46
  - default 72
  - () vector 72
  - default member 242
  - new 445
  - order, member 420, 487
- initializer_list 486
- inline 231
- in-place representation 42, 270
- inner_product() 617
- input 52
  - device 252
  - error 97
  - istream_iterator 31, 33
  - stream, cin 31
- input_iterator, concept 519
- insert()
  - list 562
  - Vector 565
  - vector 562
- installation instructions 311
- installing Qt 311
- instantiation, template 516
- instantiation, installation 311
- int 32
  - to double 89
- integer literal 32
- integral concept 520
- interface
  - class 223, 237
  - class, graphics 316
  - class, GUI 316
  - inheritance 376
- internal 357
- int_to_month() example 234
- invariant 229, 335
- inversion, control 411, 422
- invocable 339
- invocable
  - concept 616, 618
  - concept 520
- I/O 53
  - buffer 410
  - classification 253
  - console 252
  - error 410
  - error 238
  - error handling alternatives 261




错误抛出 260
GUI 410
流 253
total() 614
是一种 318, 367
ISO
C++ 8
标准 245
istream 253
width() 477
istream_iterator 594
istreambuf_iterator 283
迭代 65, 558
迭代语句 65
迭代器 553
++ 553
+= 553
== 553
类别 597
范围 597
序列和 552

## J

- Jack-and-Jill 示例 546, 554
- 约翰逊，塞缪尔 627
- JPB 306, 351

## K

- 克尼汉，布莱恩 17
- 关键字 41
- 克努斯，唐纳德 606
- 克里斯滕·涅高尔 115

## L

- lambda
  - [] 412
  - 捕获 613
  - 表达式 106, 389, 613
  - 示例 610
- 布局
  - 图形对象 368
- lcd() 614
- 泄漏
  - 内存 447
  - 资源 530, 539
- 莱昂哈德·欧拉 500
- 小于运算符 1
- 小于运算符，< 58
- 库 118
- 标准 20
- 提升 555
- Line 318
- Lines 320
- Lines_style 325
- Lines_window 示例 419
- 链接
  - link() 452
- 链接 23
- 链接时错误 24, 84, 88
- 列表
  - 双向链接 556, 591
  - 使用初始化 486
  - 已初始化 452
  - 操作 453
  - 单向链接 556, 591
- 列表
  - 容器 591
  - erase() 562
  - insert() 562
  - 字符串
    - vector 572
- 字面量
  - 字符 32
  - 浮点数 32
  - 整数 32
  - 字符串 19, 32
- 局部
  - 函数 613
  - 作用域 186
  - 静态变量 208
- 逻辑错误 24, 84, 89
- 逻辑
  - 循环头 121
- 循环
  - 变量 66-67
  - while 413
- 路易·巴斯德 29
- 小写 620
- 低级编程 7
- 左值 55, 58

## M

- 魔法常量 159
- main() 20, 192
- make_shared() 539
- make_unique() 450, 538
- malloc() 472
- 手动
  - 资源 530
- 映射
  - [] 580
  - 容器 578
  - map<string, int> 578
- Marked_line 330
- Marks 332
- 马库斯·威尔克斯 83
- 麦克罗伊，道格 577

## N

- 测量时间 586
- 成员 73, 223
  - ::
  - 访问 299
  - 访问: 444
  - 访问 > 123, 223
  - 类 73
  - 函数 226
  - 函数，类 242
  - 函数，const 242
  - 函数定义 242
  - 函数，默认 242
  - 初始化器 420, 487
- 内存 439
  - 损坏 440
  - 虚拟内存成本 370
  - 系统 442
  - 精简 447
  - 原始 524
- Menu 示例 418
- method() 614
- 元类 357
- 模型 356
  - 图形 295
- 修改函数 243
- 模块 23, 211
  - PPP 292, 317
  - PPP_support 11, 527
  - 作用域 186
  - std 20
- 移动 499
  - & 494
  - 赋值 494
  - 构造函数 494
  - 返回 537
- 移动 520
- multimap 容器 591
- multiset 容器 591
- 可变性 359

- \n 19
- 裸
  - delete 450
  - new 450
  - new 539
  - 40
- 名称: 448
  - 析构函数 448
  - 参数 191
- 命名空间 209
  - :: 209
  - 全局 292
  - 作用域 186
  - std 196
- 命名风格 358

- narrow() 200
- 缩窄转换 45
- 尼古拉斯·尼葛洛庞帝 409
- 嵌套作用域 188
- new 442
  - 和 delete 443
  - 和 delete 446
  - 初始化器 445
  - 裸 450
  - 裸 539
- 尼科尔斯 31
- Nic 409
- 无操作 365
- No_case 示例 620
- [nodiscard] 属性 616
- Norah 55
- 不等于: != 500
- not_equal 129
  - 语法 519
- noexcept 保证 533
- noexcept 574
- now() 586
- null 586
  - 指针 468
- nullptr 446
  - 解引用 469
  - 测试 469
- 数值算法 614
- 涅高尔，克里斯滕 115

## O

- o, format() 282
- 对象 30, 212
  - 代码文件 21
  - 函数 610-611
  - 布局 368
- 面向对象编程 368, 518
- 当然 126
- ostream 流 255
- OOL 368
  - 优点 376
- Open_polyline 328
- 操作 495
  - 必要 495
  - 列表 453
  - 风格 357
- 运算符 34, 57
  - () 应用 610
  - = 赋值 57, 490
  - () 调用 610
  - == 相等 57
  - >> 输入 31, 33
  - < 小于 58
  - << 输出 19
  - [] 下标 484
  - 比较 500
  - 定义 236, 501
  - 重载 236, 501
  - 关系 500
- 可选检查 527
- 顺序 < 604

## P

- 画家，Qt 329
- pair 582
  - first 580
  - second 580
- palindrome() 示例 76, 475
- 参数化
  - 参数 604
  - 参数 69, 190
  - 类型模板 514
  - 类 517
  - 函数 517
- 参数多态 517
- 解析器 128, 130
  - 递归下降 140
- parse-by-sum() 614

- 按传递-
  - const_reference 194
  - reference 196
  - value 193
  - value or const_reference 197
- 巴斯德，路易 29
- 完美 29
- 珀利斯，艾伦 483
- 哲学，教学 5
- 皮特·海因 221
- Point 317
- 指针 439
  - 替代方案 472
  - 和引用 468-469
  - 算术 470
  - 析构函数 496
  - null 468
  - 问题 443, 464-465
  - 正割 492
  - this 456
  - 使用 537

- Polygon
  - 和 Cloudy_polyline 334
  - polyline 228
- 多态
  - ad hoc 517
  - 参数 517
  - 运行时 367
- 可移植性 9, 106
- 后置条件 106
- Postscript 4
- PPP 支持 4
- PPP 图形模块 292, 317
- PPP GUI 11
- PPPHeaders.h 头文件 11
- PPP 支持模块 11, 527
- 前置条件 104
- 谓词 612
  - 概念 519
  - 概念 620
- printf() 215, 281
- printf() 223, 362
- private 142
  - 类 238, 368
  - 封装 443, 464-465
- 问题，指针 12
- 问题
  - 开始 18
  - 完成一个 152
  - 结构 146
- 编程
  - 环境 24
  - 泛型 517-518
  - 高级 7
  - 低级 7
  - 面向对象 368, 518
- 编程的 44
- protected 368
- 原型 119
- 伪代码 119
- public 223
  - 类 142

- 纯
  - virtual =0 374
  - 虚函数 374
- 函数的目的 69
- push_back()
  - Vector 507
  - vector 73

## Q

- Qt
  - 12, 295
  - 安装 311
  - Painter 329

## R

- RAII 532
- 随机
  - 数字 108
  - 数字分布 108
  - 数字引擎 108, 588
  - 数字生成器 109
  - 数字 seed() 588
- Random 示例
- random_access_iterator 概念 519
- random_access_iterator
  - 概念 519
- random_int() 109, 588
- 范围
  - 检查 525
  - 错误 95, 465
  - for 73, 562
  - 迭代器 597
  - 输出 598
  - 序列 552
- range_error 519
- range_for 519
- range_check 算法 664
- 原始内存 524
- 读取文件 256, 269
- 读取字符示例 257
- range_value 示例 261
- Record 612
- Rectangle 301, 336
- Recursive_descent_parser 302
- 递归下降解析器 140
  - 函数调用 203
- 红黑树 578
- redraw() 366
- 雷恩斯考，特赖格韦 603
- 引用
  - && 值 494
  - 材料 13
  - null 468
  - 按传递 196
  - 按传递 const 194
  - 打印机和 468-469
  - 语义 492
  - 到，& 194, 196
- regular_concept 520
- 关系运算符 500
- 释放
  - 1.0 56
  - 实现 530
  - 资源的隐式释放 448
- 重复 65
- 报告，错误 93
- 报告
  - 内存中 42, 270
  - Vector 505
- 需求 517
- 要求 519
- resize(), Vector 506
- 资源
  - 和异常 529
  - 析构函数 496
  - 垃圾 533
  - 隐式释放 448
  - 泄漏 530, 539
  - 管理 530
  - 资源，Web 12
- 返回
  - 类型，auto 205
  - 类型，后缀 205
- 返回
  - 移动 537
  - 类型声明 190
  - 值 192
- 回顾 4, 26
- RGB 颜色 325
- 理查德·费曼 251
- 规则
  - 全部 496
  - 五 496
  - 零 496
- 运行时
  - 错误 24, 84, 89
  - 多态 367
- runtime_error 异常 98
- 值 55
- 引用，&& 494

## S

- 安全，类型 43
- 萨缪尔森，约翰 627
- 缩放 401
- == 40
- 作用域
  - 类 186
  - 全局 186
  - 局部 186
  - 模块 186
  - 命名空间 186
  - 嵌套 188
  - 语句 186
- 扫描
- 排序 620
- 树 580
- second pair 580
- seed() 随机数
- seed() 语句 60
- 自赋值 491
- 语义
  - 指针 492
  - 引用 492
- 分号 ; 59
- 分号 ; 492
- 半正规概念 520
- 序列
  - 反向迭代器 552
  - 和范围 552
  - vector 71
- set 容器 589
- setfill() 284
- setw() 492
- Shape 297, 560
- Shared_ptr 339
- 短路求值 207
- 简写表示法 519
- Simple_window 293, 412
- 抛出 53
- Simula，C++ 和 10
- 单向链表 556, 591
- size(), vector 72
- sizeof 44
- skip_to_int() 示例 263
- 切片 521
- 切片，常量 527
- 解决方案，自信于
- 排序搜索 76, 620
- sortable_concept 520
- 源代码文件 21
- 错误来源 85
- span 473
- span 117
- 稳定性 11
- 稳定 C++ 11
- 栈
  - 函数调用 203
  - 存储 442
- 状态 52, 222
- 流
  - 有效 229
- 语句
  - 空 59
  - for 67
  - if 60
  - 迭代 65
  - 作用域 186
  - 选择 60
  - switch 62
  - throw 65
- 静态存储 442
- 静态变量，局部 208
- std
  - 模块 20
  - 命名空间 19
- 斯泰潘诺夫，亚历克斯 435, 553
- STL
  - 算法 604
  - 容器 592
  - 理想 549
- 存储
  - 自动 442
  - 自由 442
  - 栈 442
- 策略
  - 设计 117
  - 开发 117
- strcpy() 472
- 字符串
  - cin 输入 31
  - cout 输出 19
  - fstream 文件 255
  - 头文件 255
  - I/O 255
  - iostream 文件 255
  - 状态 258
  - string 283
  - strstr
    - C 风格 471
  - 空 72
  - 字面量 19, 32
  - string 30, 32, 593
  - 空 34
  - 流 283
  - vector 列表 572
- strlen() 472
- stringstream 533
- 斯特劳斯特鲁普，雅各布 10, 13
- 结构，程序 146
- 结构化绑定 580
- 风格
  - 命名 358




- 操作 357
- 下标 367
- 订阅
  - [[ 444, 464, 466
- 运算符 [] 484
- 后缀 467
- super() 205
- 支持, PPP 367, 11
- 当然！135
- suspicious() 示例 530
- switch 语句 62
- 符号表 159
- 语法错误 84, 86
- sys_days 589
- system_clock 586

## T

- 表
  - 哈希 578
  - 虚函数 369
- TC++PL 示例 579
- 教学理念 5
- 模板 80
- 温度示例 74, 256
- 模板, 514
  - 实参, 值 521
  - 类 517
  - 函数 517
  - 实例化 516
  - 形参, 类型 514
- 术语 4
- 测试 107, 117, 162
  - 框架 108
  - nullptr 469
- 测试 154
- 文本 305, 346
- Text_iterator 示例 569
- 思考 116
- this 指针 456
- 抛出
  - 异常 94
  - I/O 错误 260
- 时间, 测量 586
- time_point 587
- timer_wait() 426
- b_init() 示例 424
- 标记 121
- Token_stream 示例 142
- 自顶向下 自底向上 128
- totally_ordered 概念 520
- totally_ordered_with 概念 520
- traits-light 示例 426
- 元组 465
- 翻译单元 23
- 透明性 325

- traverse_vector 72
- 树
  - 平衡 580
  - 二叉 580
  - 红黑 578
  - 搜索 580
- 真 32
- 截断 45
- 试试这个 4
- try catch 530
- 特赖格维 603
- trygve_reknag 603
- 类型 30, 42
  - auto 返回 205
  - auto 变量 46
  - 内置 222
  - 枚举 无序 234
  - char 84, 87
  - 生成器 316
  - 安全 43
  - 后缀返回 205
  - 模板形参 514
  - 用户定义 222

## U

- 丑陋代码 56, 190
- 底层类型, 枚举 234
- uniform_int_distribution 108
- uninitialized_copy 44
- uninitialized_fill 524
- uninitialized_move() 523
- unique_copy() 619
- unique_ptr 430, 538
  - 值 539
- 单位 588
- 翻译 23
- unordered_map 容器 585
- 使用
  - 用例 119
  - 指针 537
- 用户定义
  - >> 267
  - << 266
  - 类型 222
- using
  - 声明 210
  - 指令 210
- 实用函数 265

## V

- valarray 593
- 有效状态 229
- 值 42
  - 或 const-引用, 按传递 197
  - 按传递 193
  - 返回 192
  - 语义 492
  - 模板实参 521
- 变量 30, 32, 42
  - 声明 184
  - 初始化 208
  - 循环 66-67
  - 类型, auto 46
  - 未初始化 44
- vector 赋值 = 507
  - capacity() 506
  - erase() 564
  - 示例 437, 451, 502, 514, 522, 534, 560, 564
  - insert() 463
  - push_back 507
  - 表示 505
  - reserve() 506
  - resize() 506
  - size() 539
- vector 容器 436
  - erase() 591
  - grow() 562
  - initialize() 72
  - insert() 562
  - 列表 字符串 572
  - push_back() 73
  - reserve() 71
  - size() 72
  - 遍历 72
  - vector<int> 72
  - vector<string> 72
- virtual = 367
  - = 0, 纯 374
  - 调用, 开销 370
  - 析构函数 449, 496
  - 函数 367, 370
  - 函数指针 374
  - 函数表 369
  - 内存开销 370
- 维特鲁威 355
- void 191
- 飞鱼座 381
- 伏特 369

## W

- 等待循环 413
- wait_for_button() 359, 367, 411, 413
- Web 资源 12
- weekday() 589
- 温伯格, 杰拉尔德 51
- 威勒, 大卫 65, 545

- while 语句 65
- 空白 33
- 扩展转换 45
- 小部件 414
  - 和 窗口 415
- 小部件, iostream 477
- 威尔德, 格雷格 83
- 窗口, 小部件 和 415
- 温斯顿·丘吉尔 513
- 单词计数示例 578
- 写入文件 256

## X

- x. format() 282
- XX 2

## Y

- year_month_date 245

## Z

- 零, 法则 496

本页故意留空

## C++ In-Depth 系列
### 伯雅尼·斯特劳斯特鲁普, 系列编辑

![](img/6af7720f6819df1efc73b9c641320024_653_0.png)

访问 informit.com/series/indepth 查看可用出版物的完整列表。

C++ In-Depth 系列是一套简洁且专注的图书集合，为现实世界的程序员提供关于 C++ 编程语言的可靠信息。

该系列由 C++ 的设计者和最初实现者伯雅尼·斯特劳斯特鲁普精选，并由该领域经过精心挑选的专家撰写，系列中的每本书要么深入探讨单一主题，技术水平与该主题相适应，要么提供快节奏的概览，以便快速理解更广泛的语言特性。无论哪种情况，该系列的实用方法旨在将专业人士（以及有志成为专业人士的人）提升到下一级的编程技能或知识水平。

请务必与我们联系！
informit.com/socialconnect

