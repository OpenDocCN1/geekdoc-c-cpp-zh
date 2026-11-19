# Qt C++ 设计模式入门指南（第2版）（Pearson 开源软件开发系列）








![](img/12fdd2321a174fc4308428425c32fe0d_0_0.png)



www.it-ebooks.info



![](img/12fdd2321a174fc4308428425c32fe0d_2_0.png)

访问 informit.com/opensourcedev 查看可用出版物的完整列表。

开源技术彻底改变了计算世界。从 MySQL 到 Python 编程语言，这些技术被应用于许多不同的系统，从专有系统到 Linux 系统，再到传统 UNIX 系统和大型机。**普伦蒂斯·霍尔开源软件开发系列**旨在为您带来这些开源技术中的精华。您不仅将学习如何在项目中使用它们，还将从中学习。通过查看真实应用中的真实代码，您将学习全球开源开发者的最佳实践。



![](img/12fdd2321a174fc4308428425c32fe0d_3_0.png)




出版商对本批量采购或特殊销售的大量订购提供优惠折扣，可能包括电子版和/或针对您的业务、培训目标、营销重点和品牌兴趣定制的封面和内容。如需更多信息，请联系：

美国企业和政府销售部
(800) 382-3419
corpsales@pearsontechgroup.com

如需美国境外销售，请联系：
国际销售部
international@pearson.com
访问我们的网站：informit.com/ph

美国国会图书馆出版数据：








本书献给 Miriam Ezust，没有她，我们的工作就不可能完成。

本页故意留空


我仍然记得我最初是如何接触 C++ 和 Qt 的。大约 15 年前，我在写毕业论文时。我们当时进行的大部分开发都是用 Fortran 和 C 完成的。我当时在 Linux 系统上工作，使用 FVWM 作为窗口管理器。有一天，我读到一篇关于 KDE 的文章——一个酷炫的新开源项目，旨在为 Linux 创建桌面环境。由于对 Linux 提供的用户界面不太满意，我去下载、编译并安装了该软件包。

KDE 将 Qt 用作底层框架。作为用户一段时间后，我开始为 KDE 项目做贡献。虽然我在大学学习过面向对象编程，但只有当我开始使用 Qt 为 KDE 开发时，我才真正学习并理解了许多概念。

作为一种编程语言，C++ 在某些方面是不完整的。大多数其他语言（如 Java、Python 或 C#）都带有一组相当完整的框架。然而，C++ 标准库的范围仅限于低级功能、容器和算法。

将 C++ 这样一种强大而复杂的语言与范围有限但大量使用 C++ 所有高级特性的标准库相结合，为想要开始 C++ 开发的开发人员创造了极其陡峭的学习曲线。

正因如此，Qt 可以提供帮助。Qt 是一个全面、高质量的专业应用程序开发框架。它涵盖了标准库中缺失的大部分功能，例如多线程、Unicode 支持、XML 处理，最重要的是，创建图形用户界面（GUI）的方式。

当我开始用 C++ 编写第一段代码时，我使用的是 Qt。Qt 让我轻松启动第一个项目，并在开发实际应用程序的同时轻松学习 C++ 语言的新概念。使用 Qt 实际上非常有趣，因此我很快将所有其他语言的工作迁移到了 Qt 和 C++。

Qt 一直专注于提供直观且易于使用的 API 集。该框架的重点一直是帮助应用程序开发人员完成工作。然而，这种重点往往导致某些设计模式的实现相当简洁。例如，信号/槽机制使面向对象编程变得极其简单和直观。

本书试图将 C++ 和 Qt 一起教授。使用 Qt，创建可见结果很容易，通常只需几行代码。这有助于克服 C++ 作为一种语言的复杂性，使学习更加愉快，并激励学生继续学习。

要成为一名优秀的小说家，必须先读很多好小说。要成为一名优秀的作曲家，必须先听好音乐。软件开发人员也是如此。使用经过精心设计的库对于成为一名优秀的软件开发人员很重要。该库的源代码可用，有助于开发人员理解许多细节，并且可以成为寻找灵感甚至解决某些问题的地方。Qt 采用 LGPL* 许可证，使该源代码对所有人可用。

每个 C++ 学生都应该将语言与 Qt 结合起来学习。本书致力于将这种协同效应带给学生。Qt 用户往往对该框架充满热情，Paul 和 Alan Ezust 也不例外。他们本书的第二版涵盖了更多 Qt 技术，并附带了更多开发应用程序的截图。

学习应用程序开发从未像今天这样容易。Qt 提供了一个全面且集成的免费软件包，其中包含集成开发环境（IDE）、编译器、调试器、Qt 库、工具以及带有大量示例和演示的文档。

以前，许多新兴的软件开发人员在途中卡住了，因为缺乏适当的指导，或者艰苦的编码工作结果不够有成就感。使用 Qt，你可以用更少的代码创建更多内容。将你的软件移植到另一个平台（如手机、嵌入式硬件、Mac、Windows、Linux 桌面等）只需重新编译即可。构建 Qt 的人竭尽全力让开发人员的生活尽可能轻松。Alan 和 Paul 的书可以为你（开发人员）提供所需的指导。

我们希望你享受成为 C++ 开发人员的旅程，有一天能为 KDE 或许多其他使用 Qt 的开源项目做出贡献。也许你可以像许多成千上万的开发人员一样，以编写 Qt 软件为生。

* GNU 宽通用公共许可证





today. The opportunity is there—the number of jobs for skilled Qt engineers is increasing every year.

This text is not only for those new to C++ and Qt. Experienced software developers can also obtain much value from the many surprising new ideas contained in Paul and Alan's work. The book also serves as a good lookup resource due to the large index.

Today Qt development takes place in the open with both Qt's own engineers and the large community of contributors working on the same code repository. We hope one day you will contribute code to Qt or add to the Qt ecosystem in another way as Paul and Alan have done with this excellent new book.

—Lars Knoll

Director of Qt Research and Development

This page intentionally left blank

## Preface

C++ had been in use for many years before it was standardized in 1989, which makes it a relatively mature language compared to others in popular use today. It is an important language for building fast, efficient, mission-critical systems. C++ is also one of the most flexible languages around, giving developers many choices of programming styles for uses ranging from high-level GUI code to low-level device drivers.

For a few years in the early 90s, C++ was the most popular object-oriented (OO) language in use, and many computer science (CS) students were introduced to object-oriented programming (OOP) via C++. This was because C++ provided a relatively easy transition to OOP for C programmers, and many CS professors had been teaching C previously.

Starting around 1996, Java gained favor over C++ as the first OO language for students to learn. There are a number of reasons that Java gained so much popularity.

- The language itself is simpler than C++.
- The language has built-in garbage collection, so programmers do not need to concern themselves with memory deallocation.
- A standard set of GUI classes is included in the development kit.
- The built-in String class supports Unicode.
- Multithreading is built into the language.
- It is easier to build and "plug in" Java Archives (JARs) than it is to recompile and relink libraries.
- Many Web servers provide Java application programming interfaces (APIs) for easy integration.
- Java programs are platform independent (Wintel, Solaris, MacOS, Linux, 'nix, etc.).

Many of these benefits can be achieved with C++ used with Qt.

- Qt provides a comprehensive set of GUI classes that run faster, look better, and are more flexible than Java's Swing classes.
- Signals and slots are easier to use than `(Action|Event|Key)Listener` interfaces in Java.
- Qt has a plugin architecture that makes it possible to load code into an application without recompiling or relinking.
- Qt provides `foreach`, which makes iteration through collections simpler to read and write.

Although Qt does not provide garbage collection, it provides a variety of alternatives you can use to avoid the need to delete heap objects directly:

- Containers (see Section 6.8) that support reference counting and copy on write
- Parents and children (see Section 8.2)
- QPointer, and QSharedPointer, and QWeakReference (see Section 19.11).
- Subobjects (see Section 2.14)
- Stack objects (see Section 20.3)

Using C++ with Qt comes close to (and sometimes exceeds) Java in ease of use, comprehensiveness, and convenience. It significantly exceeds Java in the areas of speed and efficiency, making everything from processing-intensive server applications to high-speed graphics-intensive games possible.

Another benefit of learning C++ with Qt comes from Qt's widespread use in open source projects. There is already a great wealth of free open source code that you can learn from, reuse, and perhaps help to improve.

## How to Use This Book

Part I contains the meat of the course: introduction to C++, UML, Qt core, QObjects, Widgets, Model-View, SQL, XML, and design patterns. This Part is designed to avoid forward referencing as much as possible, and it presents the topics in an order and a level of detail that should not overwhelm someone who is new to C/C++.

For completeness and for reference, Part II covers in more depth some of the "dry" but important C++ features that were introduced in Part I. By the time you have reached this point, these ideas should be a lot easier to understand.

At the end of each chapter, you will find exercises and review questions. Most of the programming exercises have solutions available to instructors on our Web site. For the questions, if the answers are not in the preceding chapter, then often there are pointers on where to find them. If this book is used for a course, these questions could be asked by the student or by the teacher, in the classroom or on an exam.

## A Note About Formats

What you are reading now is only one of a number of possible versions available. Because the document was originally written in XML, using a "literal programming" style, we can generate a variety of different versions (bulleted slides, paragraphed textbook, with or without solutions, etc.) in a variety of different formats (HTML, pdf, ps, htmlhelp).

Each programming example is extracted from working source code. The Web version provides a hyperlink from each code excerpt to its full source file. This makes it easy to try the examples yourself. The text and listings in the Web version also contain hyperlinks from each library ClassName to its class documentation page.

## Preface to the Second Edition

It is hard to know when a book is "finished," especially when writing about a subject (Qt) that is also under constant development. So, like Qt, our book has been under constant development since its conception.

Since the publication of the first edition, Trolltech released Qt 4.2, Nokia purchased Trolltech, Nokia released Qt 4.7.3, and Alan became a Nokia Certified Qt Specialist.

In the second edition, there are improvements in every chapter. Many eyeballs have scrutinized it, and we have rewritten a number of examples and explanations. We have added new exercises and review questions, some with handouts and solutions.

The first part of the book has been rearranged to introduce Qt earlier than before. We decided to take advantage of some of Qt’s static convenience functions to write simple dialog-based applications prior to fully covering classes, functions, etc. File Streams have also been introduced earlier so that we could present more interesting examples and assignments.

Widgets, Main Windows, Models and Views, Reflection, Threads, and Databases have all been rewritten to use new classes that have been added to Qt since our first edition went to press. The Models and Views chapter has been revised and now explains the use of Delegates, QXmlStreamReader, QStandardItemModel, QFileSystemModel, QColumnView, sorting and filtering, cut and paste, and drag and drop.

The section on threads has been completely rewritten to highlight the advantages of using QtConcurrent algorithms rather than managing the QThreads directly from your code.

The Dynamic Forms chapter is gone. Instead, we show how to design forms manually and with the assistance of QtCreator/Designer, pointing out various techniques of integrating designer forms with user code.

The media player examples and exercises have been rewritten to use Phonon. The FileVisitor example, which was originally developed back in the Qt3 days, has outlived its usefulness now that we have QDirIterator. The section on Iteration is new, and there is no longer a section devoted to the rarely used Visitor pattern. Instead, we emphasize the Iterator pattern.

Some classes we placed in our libraries have been simplified or adapted to use the capabilities of the newest Qt components. We show new smart and shared pointers and how to use them.

More design patterns have been introduced and described. For each pattern, we have either provided an implementation (perhaps as an exercise) or, where appropriate, we have pointed out the Qt classes that implement or use the pattern.

Tips and best practices have been taken from various sources, including Nokia's official Qt training material, and are made available to you here. All of the examples in this edition have been tested with Qt 4.7.

1 Make sure that the libphonon-dev package has been installed if you plan to work with those materials.




本页故意留空

## 致谢

感谢以下开源项目的众多作者和贡献者，感谢他们制作免费工具、解答问题以及编写优秀文档。我们重用了这些程序中的每一个来制作本书：

- jEdit¹
- Umbrello²
- Firefox³
- Doxygen⁴
- dia⁵
- imagemagick⁶
- graphviz⁷
- KDE, amarok, taglib⁸
- docbook, ¹¹ docbook-xsl¹²
- xsltproc, xmllint, gnu xml libs¹³

- ¹ http://jedit.sourceforge.net
- ² http://uml.sourceforge.net/index.php
- ³ http://www.mozilla.org/products/firefox/
- ⁴ http://www.stack.nl/~dimitri/doxygen/
- ⁵ http://www.gnome.org/projects/dia/
- ⁶ http://www.imagemagick.org/script/index.php
- ⁷ http://www.research.att.com/sw/tools/graphviz/
- ⁸ http://www.kde.org/
- ⁹ http://amarok.kde.org/
- ¹⁰ http://developer.kde.org/~wheeler/taglib.html
- ¹¹ http://www.docbook.org/
- ¹² http://docbook.sourceforge.net/projects/xsl/
- ¹³ http://xmlsoft.org/XSLT/xsltproc2.html

- subversion¹⁴ git¹⁵
- MoinMoin¹⁶
- Bugzilla¹⁷
- Apache httpd, ¹⁸ ant, ¹⁹ fop²⁰
- pidgin²¹
- Python²²
- ReportLab PyRXP²³
- QtCreator²⁴
- mysql²⁵
- GNU Emacs²⁶
- Linux, ²⁷ gcc, ²⁸ gdb²⁹
- valgrind³⁰

- ¹⁴ http://subversion.tigris.org/
- ¹⁵ http://git-scm.com/
- ¹⁶ http://moinmoin.wikiwikiweb.de/
- ¹⁷ http://www.bugzilla.org/
- ¹⁸ http://httpd.apache.org/
- ¹⁹ http://ant.apache.org/
- ²⁰ http://xmlgraphics.apache.org/fop/
- ²¹ http://www.pidgin.im/
- ²² http://www.python.org/
- ²³ http://www.reportlab.org/pyRXP.html
- ²⁴ http://qt.nokia.com/products/developer-tools/
- ²⁵ http://www.mysql.com/
- ²⁶ http://www.gnu.org/software/emacs/emacs.html
- ²⁷ http://www.kernel.org/
- ²⁸ http://gcc.gnu.org/
- ²⁹ http://www.gnu.org/software/gdb/gdb.html
- ³⁰ http://valgrind.org/

感谢 Norman Walsh [docbook] 和 Bob Stayton [docbookxsl] 开发并记录了一套出色的发布工具系统。感谢 docbook 社区的其他成员提供帮助和指导。

感谢 @debian.org 的志愿者们，他们使测试版保持最新且仍然足够稳定，可作为高效的开发平台。感谢 irc.freenode.net 汇聚了众多优秀人才。

感谢 Emily Ezust 的文字编辑技能，以及她最初帮助我们上手 Qt。感谢审稿人对文本提供意见和宝贵反馈：Johan Thelin、Stephen Dewhurst、Hal Fulton、David Boddie、Andy Shaw 和 Jasmin Blanchette。感谢 Matthias Ettrich 的远见和动力。感谢 Nokia 的 Trolls 编写优秀文档、制作 QtCreator、在邮件列表上解答问题，并将 Qt 移植到移动设备。

感谢 Prentice Hall 的编辑和制作人员对本书的精心审读，并帮助我们发现文中散布的错误。

感谢 ics.com 的 Chris Craig、Chris Gaal 及其他专家提供反馈和技术协助。感谢 ics.com 汇聚了一支令人愉快合作的 Qt 专家团队。

最后，感谢 Suffolk University 在整个项目中提供的大力支持。还要感谢自 2003 年秋季以来使用本书不断演进版本修读 CMPSC 331/608 的学生，以及众多大学中在课堂上使用本书不同版本并为我们提供大量宝贵错误报告和反馈的同事。

## 编写本书的理由

在 Suffolk University，我们逆流而行，继续使用 C++ 教授面向对象编程。多年来，我们开设了一门标准的一学期 OOP/C++ 课程，其先修课程是 CS1-CS2 序列，同修课程是数据结构与算法课程。我们的 CS1-CS2 序列多年来基于 C 语言，现在改用 Java 教学。在 OOP 课程中，学生对核心 C++ 语言、标准模板库（STL）以及封装、重构和工具开发等关键面向对象概念有了深刻掌握。然而，我们发现 STL 是一个常常让学生感到压力过大的库，导致他们花费过多时间在底层编程结构和模板问题上。此外，所采用的命名约定并不鼓励我们偏好的编程风格。

此外，STL 不提供编写带有图形用户界面（GUI）的应用程序的基础，因此无论如何都需要使用另一个框架。

2003 年夏季，当时 Qt 3.2 是当前版本，我们决定开发一本从更高层次讲解 OOP/C++ 的书。我们希望利用跨平台 Qt 框架，对 GUI 编程进行实质性介绍，并引入和使用一些重要的设计模式。Qt 4.0 发布后，我们进行了大量重写，以适应其引入的会破坏代码的改进。

我们最初将本书设计为大学课堂使用的教材，但我们广泛收集了大量信息，使其对不同背景的读者都有用：从已经会用 C 或其他过程式语言编程并想学习面向对象和 GUI 编程的人，到没有 C 语言基础但熟悉 Basic、Java、Python 或其他编程语言并想学习 C++ 的人。本书的第一部分旨在让所有读者熟悉基本 C++ 元素、面向对象概念、UML 和核心 Qt 类。

我们相信，读者在应用思想时理解得最好，我们发现这一点在设计模式方面尤其正确。许多 Qt 类或代码示例是 [Gamma95] 中描述的一些更流行设计模式的具体实现。对于我们讨论的每个设计模式，我们提供示例的源代码，并包含挑战读者重用、改进和扩展该代码的练习。

库的重用不仅需要理解库，还需要理解模块化软件、链接器和库设计。我们包含了从经验（我们和我们的学生的经验）以及在线讨论社区中提炼出的大量建议。我们发现，这帮助我们的学生应对了在基于本书早期版本的课程中遇到的大多数问题。

在 2003–2004 至 2010–2011 学年期间，我们每学期都在 Suffolk University 的 OOP/C++ 课程中使用本书不断演进的版本，取得了越来越有希望的结果，并得到了学生大量宝贵的反馈。在该课程的早期版本（2003 年之前）中，学生通常会为他们的编程项目编写数千行代码。相比之下，现在强调代码重用和利用强大的工具库，学生编程项目的学生代码行数更少，但更加有趣，并且我们认为提供了更有价值的学习体验。

市面上有许多 C++ 书籍，要么教 C++，要么教 Qt，但我们发现 C++ 书籍使用各种不同的编程风格，并且强调了一些我们在使用 Qt 时不常用的主题。我们见过的所有 Qt 书籍都假设读者有 C++ 基础。相比之下，本书不假设读者有 C 或 C++ 编程经验，并且尽早地在示例和作业中介绍使用 Qt 类所需的 C++ 语言特性。它可以作为教授 C++ 和设计模式的教材，强调代码设计和重用。

据我们所知，没有其他大学级别的 C++ 教材包含 Qt 示例，并为教师提供复习问题、练习、解答和讲义。代码示例、实验讲义和其他有用材料可以从我们的 [dist] 目录下载（其 URL 可在本书末尾的“参考文献”中找到）。




## 关于作者

**艾伦·埃祖斯特** 获得了蒙特利尔麦吉尔大学的计算机科学硕士学位。他目前在 ICS (www.ics.com) 担任诺基亚认证 Qt 专家，ICS 是一家专门提供 Qt 软件培训和专业服务的公司。他在 Learnix 磨练了教学和课件开发技能，后来在 Objectivity 任教和/或编写了 Python、UNIX、C、C++、Java、Perl、设计模式、Froglogic Squish 和面向对象数据库等课程。他居住在加拿大不列颠哥伦比亚省维多利亚。

**保罗·埃祖斯特**（马萨诸塞州剑桥）担任萨福克大学数学与计算机科学系系主任超过 30 年，主导基于计算机协会（ACM）指南的计算机科学课程开发。他进行了大量的外部咨询、合同编程和计算数学研究。

**我们的书**，原本打算作为保罗开发并完善了大约八年的一门课程的外推，但已演变成对他而言代表完全范式转变、并且是一种完全不同的面向对象编程教学方法，这要归功于艾伦温和但持续的施压。自 2003 年以来，不断演进的、已出版的、中文和开源版本已在萨福克大学以及澳大利亚、中国、俄罗斯、南非、台湾、美国和欧盟的其他大学课堂中成功使用。本版增加了新主题和改进，这些得益于自第一版印刷以来添加到 Qt 的众多新框架和类。

# 第一部分

## 设计模式与 Qt

_本页故意留空_

# C++ 简介

本章介绍了 C++ 语言。定义了关键字、字面量、标识符、声明、原生类型和类型转换等基本概念。讨论了一些历史和演变，以及 C++ 与 C 语言之间的关系。介绍了一些标准库和 Qt 类。

## 1.1 C++ 概述

C++ 最初是通过一系列预处理器宏作为 C 的扩展编写的，称为带类的 C。¹ 经过多年的演变和完善，它现在通过添加多种高级特性（如强类型、数据抽象、引用、运算符和函数重载以及对面向对象编程的大量支持）来扩展 C。

¹ http://www.research.att.com/~bs/bs_faq.html#Invention

C++ 保留了使 C 成为如此流行和成功的语言的关键特性：速度、效率以及广泛的表达能力，这使得可以在多个层面上进行编程，从最低层（如直接操作系统调用或位运算）到最高层（如操作大型复杂对象的容器）。

在 C++ 初期就做出了一项基本设计决策：新的语言特性不应导致未使用它们的 C 代码出现运行时性能损失。C++ 中有许多高级特性，使程序员能够编写可读、可复用、面向对象的程序；而使用这些特性必然会导致编译器进行大量额外工作。但更长的编译时间是为所得代码的强大功能和可维护性所付出的微小代价。某些特性在使用时会有运行时开销，但由 C++ 编译器编译的 C 程序应当与由 C 编译器编译时运行得一样快。

2 遗憾的是，异常处理打破了这条规则，启用后确实会带来一些开销。这就是为什么许多库不使用异常。

## 1.2 C++ 简史

C++ 是由 Bjarne Stroustrup 在 AT&T 贝尔实验室工作期间设计的，该实验室最终对其进行了打包和推广。该语言的初始版本从 1981 年起在 AT&T 内部提供。C++ 根据用户反馈不断稳步演进。

Stroustrup 的著作 _C++程序设计语言_ 的第一版于 1986 年初出版。1989 年 2.0 版发布后，C++ 迅速被公认为一种严肃且有用的语言。那一年开始着手制定其国际公认的语言标准。1997 年，美国国家标准学会（ANSI）的一个委员会完成并内部发布了 _C++语言草案标准_，X3J16/97-14882，信息技术委员会（NISTC），华盛顿特区。

1998 年 6 月，该草案标准获得参与为期九年的 ANSI/ISO（国际标准化组织）工作的 20 个主要国家代表的一致通过。Stroustrup 的著作 [Stroustrup97] 的第三版于 1997 年出版。它被广泛视为权威的 C++ 参考书。

ISO 正与国际电工委员会（IEC，即电工技术所有领域的国际标准和合格评定机构）合作，持续完善该标准。2005 年，发布了 _技术报告 1_（也称为 "tr1"），其中包含对 C++ 语言和标准库的许多扩展。2010 年，C++ 国际标准化工作组被命名为 ISO/IEC JTC1/SC22/WG21。2010 年版的 C++ 草案标准可在线免费获取。C++0x 是“下一版 C++”的非正式名称，预计将于 2011 年某个时间最终定稿。

## 1.3 C++ 第一个示例

在整本书中，代码示例用于解释和说明重要的编程和面向对象程序（OOP）问题。每个示例的目标是使用最小示例简要而高效地说明思想和技术。示例 1.1 简要概述了一些基本的 C++ 语法。

```
EXAMPLE 1.1 src/early-examples/example0/fac.cpp

/* Computes and prints n! for a given n.
 Uses several basic elements of C++. */

#include <iostream>
int main() {
    using namespace std;
    // Declarations of variables
    int factArg = 0 ;
    int fact(1);
    do {
        cout << "Factorial of : ";
        cin >> factArg;
        if ( factArg < 0 ) {
            cout << "No negative values, please!" << endl;
        } while ( factArg < 0 );
        int i = 2;
        while ( i <= factArg ) {
            fact = fact * i;
            i = i + 1;
        }
        cout << "The Factorial of " << factArg << " is: " << fact << endl;
        return 0;
    }
```

1 标准 C++ 库——在较旧版本的 C++ 中，你可能会发现 <iostream.h>，但该版本被视为“已弃用”；即，不鼓励使用。

http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3225.pdf

- 2 main 函数的开始，返回一个 int
- 3 允许使用 cin、cout 和 endl 符号，而无需在每个名称前加上 std:: 前缀
- 4 C 风格初始化语法
- 5 C++ 风格初始化语法
- 6 do...while 循环的开始
- 7 写入标准输出
- 8 从标准输入读取并转换为 int
- 9 if 块的结束
- 10 如果为假，跳出 do 循环
- 11 while 循环的开始
- 12 while 块的结束
- 13 当 main 返回 0 时，通常意味着“无错误”
- 14 main 块的结束

在大多数平台上，你可以使用无处不在的 GNU C 编译器 gcc 来编译和运行此程序。编译 C++ 程序的命令是 g++，它是一个调用 gcc、将 .c 和 .h 文件视为 C++ 源文件并自动链接到 C++ 库的程序。

为了最大限度地提高编译过程提供的诊断信息量，请使用命令行选项 -Wall。

```
src/early-examples/example0> g++ -Wall fac.cpp
src/early-examples/example0> g++ -Wall -o execFile fac.cpp
```

-Wall 会启用所有可能的警告，针对那些即使符合标准也可能被认为可疑的结构。

在第二个版本中，可选开关参数 -o execFile 用于指定生成的可执行文件的名称。如果省略该选项（如第一个版本所示），编译器会生成一个名为 a.out 的可执行文件。无论哪种情况，如果同一目录中已存在与目标可执行文件同名的文件（例如，如果你正在重新编译），编译器会悄悄且自动地覆盖它。

4 在 Windows 上，使用 mingw 时，它会创建一个名为 .exe 的文件。




这些只是最常用的两个编译器选项。在 *nix 系统上，你可以通过键入命令来查看 **手册页**，即命令选项及其用法的摘要：

```
man g++
or
info g++
```

在大多数系统上，此命令允许你一次一屏地浏览 g++ 的在线文档。要获取更完整的 gcc 文档，请访问 GNU 在线文档中心。5

编译成功后，可以通过键入可执行文件的名称来运行程序。以下是在 *nix 平台上的示例：

```
src/early-examples/example0> ./a.out
Factorial of: -3
No negative values, please!
Factorial of: 5
The Factorial of 5 is: 120
src/early-examples/example0>
```

这个简短程序使用了大多数 C++ 程序中出现的几种语言元素。

### 1.3.1 注释

C++ 与 Java 一样支持单行注释。// 与行尾之间的任何文本都是注释。也可以使用 C 风格的多行注释分隔符。/* 和 */ 之间的文本是注释。

## #include

要重用库中的函数、类型或标识符，请使用预处理器指令 #include。6 与 C 语言一样，所有预处理器指令都以井号字符 # 开头，并在编译器编译你的代码之前求值。在本示例中，

6 在第 C.2 节中讨论。

包含的头文件 <iostream> 包含标准库的输入/输出定义。

## using namespace

标准库（附录 B，“标准头文件”）中的符号都封装在命名空间 std 中。

命名空间（第 20.4 节）是一组可以使用带名称前缀来寻址的类、函数和对象。using 声明告诉编译器将指定命名空间（std）中的所有符号添加到全局命名空间中。

### 1.3.2 声明和初始化变量

C++ 中的变量声明有三种风格：

```
type-expr variableName;
type-expr variableName = init-expr;
type-expr variableName (init-expr);
```

在第一种形式中，变量可能未初始化。第三种形式是第二种形式的替代语法。

### 1.3.3 选择

C++ 为选择和控制结构提供了通常的语法变体，第 19.2.2 节将讨论这些内容。

### 1.3.4 迭代

示例 1.1 使用了 C++ 提供的三种迭代结构中的两种。第 19.2.3 节讨论了所有三种。

## 1.4 标准输入和输出

在示例 1.1 中，该指令

```
#include <iostream>
```

使你能够使用预定义的全局输入（istream）和输出（ostream）对象。

- 1. cin，控制台输入，默认为键盘。
- 2. cout，控制台输出，默认为控制台屏幕。
- 3. cerr，控制台错误，另一个输出流到控制台屏幕，刷新频率更高，通常用于错误消息。

在示例 1.1 中，我们使用了全局 ostream 对象 cout。我们还调用了它的一个成员函数 operator<<()。该函数重载了 << 运算符，用于将数据插入输出流，因此我们称其为插入运算符。7 该输出语句的语法也很有趣。与使用相当笨重的函数表示法相比，

```
cout.operator<<("Factorial of: ");
```

我们使用更优雅、更易读的中缀语法调用了同一个函数：

```
cout << "Factorial of: ";
```

该运算符可以链式使用（用于多个值），并且预定义用于许多内置类型，如下一个输出语句所示。

```
cout << "The cost is $" << 23.45 << " for " << 6 << " items." << '\n';
```

在示例 1.2 中，你可以看到 operator>>() 用于与 istream 对象 cin 进行输入，其方式与我们使用 << 与 ostream 对象 cout 进行输出类似。由于该运算符的效果是从输入流中提取数据，因此我们称其为提取运算符。8

## 示例 1.2 src/iostream/io.cpp

```
#include <string>
#include <iostream>

int main() {
    using namespace std;
    const int THISYEAR = 2011;
    string yourName;
    int birthYear;
    cout << "What is your name? " << flush;
    cin >> yourName;
    cout << "What year were you born? ";
    cin >> birthYear;
    cout << "Your name is " << yourName
    << " and you are approximately " 
    << " (THISYEAR - birthYear)"
    << " years old. " << endl;
}
```

7 我们将在第 5.1 节进一步讨论重载函数和运算符。这个特定的运算符已经来自 C 语言，有名称和定义。它是左移运算符。例如，n << 2 将 int n 的位向左移动两位，并用零填充空出的位——实际上相当于将 n 乘以 4。

8 这次我们重载了右移运算符，n >> 2 将 int n 的位向右移动两位，实际上相当于除以 4，并根据 n 是有符号还是无符号适当填充空出的位。

符号 flush 和 endl 是 std 命名空间中的操纵符。在示例 1.2 中，我们使用 string 类，它也来自 C++ 标准库。我们将在后面的第 1.8 节讨论此类型并演示其一些函数。

## 给 Windows/MSVC 用户的注意事项

默认情况下，MSVC 生成的应用程序不带控制台支持。这意味着除非你指示 MSVC 构建控制台应用程序，否则无法使用标准 i/o/error 流。请参见第 1.6 节中的注意事项“CONFIG += console (for MSVC Users)”。

### 1.4.1 练习：标准输入和输出

- 1. 在 [dist] 目录中，我们提供了一个名为 src.tar.gz 的 tarball，其中包含本书中的所有代码示例。你应该采纳的一项极其宝贵的实践是：拿取每个代码示例，构建并运行它以查看其预期行为，然后通过做出各种更改来“破坏”它，看看会发生什么。有时你可以了解编译器对你更改所产生的特定语法错误的响应。如果你能学会理解编译器的语言，编译器可以成为你最好的朋友。其他时候，你可以看到程序的运行时行为受你产生的特定逻辑错误的影响。在每种情况下，这种经验都能加强你对 C++ 编程的理解。

- 2. 使用示例 1.2，进行以下实验：
  - 首先，编译并运行它，以查看其正常行为。
  - 如果为出生年份输入非数值会发生什么？
  - 如果将姓名输入为类似 Curious George 的名称会发生什么？
  - 如果删除以下行会发生什么？
    - using namespace std;
  - 将语句
    - cin >> yourName;
    替换为语句
    - getline(cin, yourName);
    并再次尝试 Curious George。
  - 你能解释 cin >> 和 getline() 之间行为差异吗？
    - 我们将在第 1.8 节讨论此问题。
  - 向程序添加一些需要各种数值和字符串答案的更多问题，并测试结果。

1 操纵符是可以插入输入或输出流以修改其状态的函数引用。我们将在第 1.9 节进一步讨论这些内容。

2 我们将在第 2 章“类之巅”中详细讨论类。目前，你可以将类视为带有内置函数的数据类型。

## 1.5 函数简介

每种现代编程语言都有让程序员定义函数的方法。函数使你能够将程序划分为可管理的组件，而不是将其作为一个庞大复杂的整体来呈现。这使你能够单独或以小组形式开发和测试小组件，并更容易构建和维护软件。函数还提供了一种为特定任务编写可重用代码的方法。例如，示例 1.1 在 main() 函数中计算给定数字的阶乘。示例 1.3 展示了如何提取计算阶乘的代码并将其转换为可重用函数。

## 示例 1.3 src/early-examples/fac2.cpp

```
#include <iostream>

long factorial (long n) {
    long ans = 1;
    for (long i = 2; i <= n; ++i) {
        ans = ans * i;
        if (ans < 0) {
            return -1;
        }
    }
    return ans;
}

int main() {
    using namespace std;
    cout << "Please enter n: " << flush;
    long n;
    cin >> n;

    if (n >= 0) {
        long nfact = factorial(n);
        if (nfact < 0) {
            cerr << "overflow error: "
                 << n << " is too big." << endl;
        } else {
            cout << "factorial(" << n << ") = "
                 << nfact << endl;
        }
    } else {
        cerr << "Undefined: "
             << "factorial of a negative number: " << n << endl;
    }
    return 0;
}
```


```
1 long int
2 read from stdin, try to convert to long
```

除了构造函数和析构函数<sup>11</sup>（在第2章中讨论），以及转换运算符（在第19.9.1节中讨论）之外，每个函数都必须具有

- 返回类型（可以是 `void`）
- 名称
- 函数参数类型的有序、逗号分隔列表（可以为空）
- 函数体（由零个或多个语句组成的用花括号括起来的块）

前三个是函数的接口，最后一个是其实现。

在示例1.5中，函数定义出现在调用它的语句之前；但是，将函数定义放在每个调用它的位置之前并不总是可能或可取的。C和C++允许在函数定义之前调用函数，只要该函数在调用之前已被声明。

声明函数（即向编译器描述如何调用它）的机制是 **函数原型**。函数原型包括以下信息：

- 函数的返回类型
- 函数的名称
- 函数的参数列表

换句话说，它包括函数体以外的所有内容。以下是几个原型示例：

```
int toCelsius(int fahrenheitValue);
QString toString();
double grossPay(double hourlyWage, double hoursWorked);
```

请记住，函数必须在第一次使用之前被声明或定义，以便编译器能够正确设置对它的调用。我们将在第20.1节中更详细地讨论声明和定义。除了main()函数外，省略返回类型（即使是void）是错误的；在main()函数中，返回类型隐式默认为int。

虽然在函数原型中参数名称是可选的，但使用它们是良好的编程实践。它们构成了程序文档中有效且高效的一部分。

一个简单的示例可以帮助说明为什么应该在函数原型中使用参数名称。假设你需要一个函数来使用年、月、日的值设置一个Date。如果你将原型呈现为setDate(int, int, int)，那么使用Date的程序员仅从原型本身无法立即知道在调用该函数时应按什么顺序列出这三个值。因为在地球上的某个地方，至少有三种可能的顺序在常用，因此没有“显而易见”的答案可以消除对更多信息的需求。如在第2.2节中所见，成员函数的定义通常与声明保存在不同的文件中（并且可能不可访问），因此程序员可能难以弄清楚如何调用该函数。通过为参数起好名字，该问题就得到了消除，函数至少部分地自我文档化了。12

## 函数重载

C++允许重载函数名称。这使程序员可以将相同的函数名称附加到具有不同参数的不同实现上。

函数的签名由其名称和参数列表组成。在C++中，返回类型不是签名的一部分。

如果在给定作用域内有两个或多个函数具有相同的名称但不同的签名，则该函数名被重载。在同一作用域中，拥有具有相同签名但不同返回类型的两个函数是错误的。重载要求编译器通过分析参数列表来确定，响应函数调用时将执行哪个重载函数的版本。由于决策完全基于参数列表，因此很容易理解为什么编译器不允许具有相同签名但不同返回类型的函数在同一作用域中共存。我们将在第5.1节中讨论该决策过程。与此同时，示例1.4提供了一些供思考的函数调用。

### 示例1.4 src/functions/overload-not.cpp

```cpp
#include <iostream>
using namespace std;

void foo(int n) {
    cout << n << " is a nice number." << endl;
}

int main() {
    cout << "Before call: " << 5 < 5 << endl;
    foo(5);
    cout << "Before call: " << 6.7 << endl;
    foo(6.7);
    cout << "Before call: " << true << endl;
    foo(true);
}
```

这里只有一个函数，但我们用三种不同的数值类型调用它。在这种情况下，自动类型转换允许该函数被调用三次。

```
src/functions> g++ overload-not.cpp
src/functions> ./a.out
before call: 5
5 is a nice number.
before call: 6.7
6 is a nice number.
Before call: 1
1 is a nice number.
src/functions>
```

此输出显示了数值类型的一些严酷现实。首先，当浮点数转换为int时，其小数部分（小数点及其右侧的所有数字）会被丢弃。尽管6.7更接近7而非6，但不会进行四舍五入。其次，bool值true显示为1（false显示为0）。如果你想看到单词true（或false），则需要添加代码来输出相应的字符串，如示例1.5所示。

现在，你将使用重载函数。

### 示例1.5 src/functions/overload.cpp

```cpp
#include <iostream>
using namespace std;

void foo(int n) {
    cout << n << " is a nice int." << endl;
}

void foo(double x) {
    cout << x << " is a nice double." << endl;
}

void foo(bool b) {
    cout << "Always be " << (b?"true":"false") << " to your bool." << endl;
}

int main() {
    foo(5);
    foo(6.7);
    foo(true);
}
```

使用同一个main()函数时，拥有三个重载版本的函数不需要进行类型转换。

注意第三个foo()版本中条件运算符的用法。13

```
src/functions> g++ overload.cpp
src/functions> ./a.out
5 is a nice int.
6.7 is a nice double.
Always be true to your bool.
src/functions>
```

第5章“函数”更详细地讨论了C++函数的许多有趣且有用的特性。

13 三元条件运算符 testExpr ? valueIfTrue : valueIfFalse 提供了一种简洁的方式，将简单选择插入到表达式中。如果testExpr具有非零值（例如true），则返回问号(?)右侧紧邻的值。如果testExpr的值为0（例如false），则返回冒号(:)右侧的值。

### 1.5.1 练习：函数简介

1. 在`src`树中找到示例1.3的代码，然后
   - 使用各种输入值构建和测试该程序，包括一些非数值。
   - 确定可以产生有效输出的最大输入值。
   - 更改程序，以便它可以为较大的输入值产生有效结果。
   - 修改程序，使其无法产生无效结果。
   - 探索使用语句`if (cin >> n) { ... }`来封装本程序中对`n`的处理的效果。特别是，在提示符后尝试输入非数值数据。这是使用转换运算符的一个示例，该运算符在第19.9.1节中有更详细的讨论。
   - 修改程序，以便它可以接受用户输入的值，直到输入值9999为止。

2. 为以下函数编写定义
   ```cpp
   double toCelsius(double fahrenheitTemp);
   double toFahrenheit(double celsiusTemp);
   ```
   然后编写一个程序，使用户能够在摄氏度和华氏度之间（任一方向）获取温度转换。

## 1.6 qmake、项目文件和Makefile

C++应用程序通常由许多源文件、头文件和外部库组成。在正常的项目开发过程中，源文件和库会被添加、更改或删除。为了构建反映项目当前状态的可执行文件，此类更改要求所有受影响的文件都被编译，并且生成的目标文件被正确链接。这种更改-重建过程通常会发生多次。




跟踪此类项目的所有部分需要一种机制，该机制能精确指定涉及的输入文件、构建所需的工具、中间目标及其依赖关系，以及最终的可执行目标。

处理项目构建任务最广泛使用的实用程序是 make。14 make 从 Makefile 中读取项目规范的详细信息和编译器的指令，Makefile 类似于 shell 脚本，但至少包含

- 构建特定类型文件的规则（例如，要从 .cpp 文件生成 .o 文件，必须在 .cpp 文件上运行 gcc -c）
- 包含项目所需的所有源文件和头文件名称的源文件和头文件列表
- 指定必须构建哪些可执行文件（或库）的目标
- 列出当某些文件更改时需要重新构建哪些目标的依赖关系

make 命令默认从当前工作目录加载名为 Makefile 的文件，并执行指定的构建步骤（编译和链接）。

使用 make 的直接好处是，它只重新编译已更改或受任何更改影响的文件，而不是每次都盲目地重新编译每个源文件。图 1.1 显示了构建 Qt 应用程序所涉及的步骤。

使用 Qt 时，程序员无需编写 Makefile。Qt 提供了一个名为 qmake 的工具来为你生成 Makefile。仍然需要以某种方式运行 make 并理解其输出。大多数 IDE 单击按钮即可运行 make（或类似工具），并显示或过滤其输出。

要创建 Makefile，qmake 需要一个项目文件。项目文件通过列出构建项目所需的所有其他文件、所有选项和文件位置来描述项目。它比 Makefile 简单得多，用户可以轻松创建。虽然程序员可以轻松创建一个，但 qmake 也可以使用命令 qmake -project 生成一个简单的项目文件。发出此命令时，qmake 将当前工作目录中的所有源文件 (*.cpp) 列为 SOURCES，将该目录中的所有头文件 (*.h) 列为 HEADERS。生成的项目文件将使用可选 -o 开关后面的名称命名。如果不存在该开关及其参数，qmake 将使用当前工作目录的名称来命名项目文件，并最终命名可执行文件。

![](img/12fdd2321a174fc4308428425c32fe0d_49_0.png)

### 图 1.1 (q)make 构建步骤

创建项目文件后，命令 qmake 根据项目文件创建 Makefile。然后，命令 make 可以按照 Makefile 中的说明尝试构建可执行文件。15 可执行文件的名称由 TARGET 变量指定。它默认为项目的名称。

15 在 MacOSX 上生成 Makefile，需要在项目文件中添加行 CONFIG -= app_bundle，并且需要输入 qmake -spec macx-g++ 而不是仅输入 qmake。

以下记录展示了如何使用 qmake 构建我们在示例 1.1 中讨论、编译和运行过的同一个小程序。构建过程每个步骤后创建的文件均以斜体显示。

```
src/early-examples/example0> ls
fac.cpp
src/early-examples/example0> qmake -project
src/early-examples/example0> ls
example0.pro fac.cpp
src/early-examples/example0> cat example0.pro
```

```
TEMPLATE = app
TARGET =
DEPENDPATH += .
INCLUDEPATH += .

# Input
SOURCES += fac.cpp
```

```
src/early-examples/example0> qmake
src/early-examples/example0> ls
example0.pro fac.cpp Makefile
src/early-examples/example0> make
```

```
g++ -c -pipe -O2 -Wall -W -D_REENTRANT -DQT_NO_DEBUG -DQT_GUI_LIB
-DQT_CORE_LIB -DQT_SHARED -I/usr/share/qt4/mkspecs/linux-g++ -I.
-I/usr/include/qt4/QtCore -I/usr/include/qt4/QtCore
-I/usr/include/qt4 -I/usr/include -I/usr/include/qt4 -I/usr/include/qt4
-I. -I. -o fac.o fac.cpp
g++ -o example0 fac.o -L/usr/lib -lQtGui -lQtCore -lpthread
```

```
src/early-examples/example0> ls
example0 example0.pro fac.cpp fac.o Makefile
src/early-examples/example0> example0
```

请注意，运行 make 时可以看到传递给编译器的参数。如果遇到任何错误，也会看到它们。现在你可以运行此应用程序。

```
src/early-examples/example0> ./example0
Factorial of: 10
The Factorial of 10 is: 3628800
src/early-examples/example0> ./example0
Factorial of: -3
No negative values, please!
Factorial of: 0
The Factorial of 0 is: 1
src/early-examples/example0>
```

今后，不要直接从命令行运行编译器，而应使用 qmake 和 make，它们极大地简化了构建过程——尤其是当项目涉及多个源文件、头文件和库时。

第 C.1 节更详细地讨论了 `make` 命令和 Makefile。

项目文件可以被视为项目的地图，包含构建应用程序或库所需的所有文件和位置的引用。与其他源代码文件一样，它既可由人类阅读，也可由机器读取。`.pro` 文件是在构建过程中遇到“未找到”或“未定义”消息时*首先应检查的位置*（尤其是在链接时）。有关更多详细信息，我们建议阅读 Qt 的 qmake 指南。¹⁶

当向项目添加更多源代码、头文件或库模块时，必须编辑 `.pro` 文件，并将新项目添加到相应的 `SOURCES`、`HEADERS` 和 `LIBS` 列表中。适用于 C++ 源代码的相同文档标准也应应用于项目文件（其中注释以 `#` 开头）。

在示例 1.6 中，你可以看到常见的 `qmake` 变量设置，将其添加到所有项目中可能会有帮助。通过将此文件的副本放在方便的位置并添加行

```
include (/path/to/wherever you put/common.pri)
```

到你的项目文件中，你可以节省一些输入。

### 示例 1.6 src/common.pri

```
# configure if you want to see qDebug() messages

CONFIG += debug

# place auto-generated files in "invisible" subdirectories
win32 {
    MOC_DIR = _moc
    UI_DIR = _ui
    OBJECTS_DIR = _obj
} else {
    UI_DIR = .ui
    MOC_DIR = .moc
    OBJECTS_DIR = .obj
}

# rules below apply to TEMPLATE=app projects only:
app {
    # place executable in same folder:
    DESTDIR=$$OUT_PWD

# don't place executables in an app bundle on mac os
# this also permits console apps to work on the mac
mac {
    CONFIG -= app_bundle
}

# Open a console for stdin, stdout, and stderr Windows:
win32 {
    CONFIG += console
}
}
```

* http://doc.qt.nokia.com/latest/qmake-manual.html

**注意**
**CONFIG += console（适用于 MSVC 用户）**

行 `CONFIG += console` 仅在 Windows 平台上必要，它告诉编译器构建一个“控制台”应用程序，该应用程序可以通过标准输入/输出流与用户交互。如果你使用 MS Dev Studio，这相当于选择“项目属性”-“配置属性”-“链接器”-“系统”-“子系统”-“控制台”。没有此选项，你将看不到 qDebug()、stdout 或 stderr 的消息。

**注意**
**CONFIG -= app_bundle（适用于 Mac OSX）**

对于 Mac 上的控制台应用程序，你可以通过在项目文件中添加行 `CONFIG -= app_bundle` 来防止创建将可执行文件放在子目录中的“应用程序包”。这也将允许与标准 I/O 交互。然后，你可以使用命令行 `qmake -spec macx-g++` 生成 Makefile。命令 `make` 然后可以为你的应用程序生成单个可执行文件。

### 1.6.1 #include：查找头文件

#include 库头文件的三种方式是

```
#include <headerFile>
#include "headerFile>
#include "path/to/headerFile"
```

尖括号 (<>) 表示预处理器必须按顺序在**包含路径**中列出的目录中查找该文件。

带引号的文件名表示预处理器应首先在包含文件的目录中查找 *头文件*。带引号的路径表示预处理器应首先检查路径目录。路径信息可以是绝对路径或相对路径（相对于包含文件的目录）。如果在指定位置找不到文件，则会在包含路径中列出的目录中搜索 *头文件*。

如果文件的版本存在于包含路径中的多个目录中，则一旦找到文件的第一个出现位置，搜索即停止。如果在搜索路径的任何目录中都找不到该文件，则编译器会报告错误。

安装编译器时，已告知其在 C++ 标准库中查找头文件的位置。对于其他库，你可以通过在调用编译器时添加开关 `-I/path/to/headerfile` 来扩展搜索路径。

如果你使用 IDE，会有一个**项目->设置->预处理器**或**项目->选项->库**配置菜单，允许你指定其他包含目录，这些目录在构建时会作为 `-I` 开关传递给编译器。

使用 *qmake*，如你不久将看到，你可以向项目文件添加 `INCLUDEPATH += dirName` 行。这些目录最终会作为生成的 *Makefile* 中的 `INCPATH` 宏，然后在构建时传递给编译器/预处理器。

```
qmake -r
```

某些项目文件是 *SUBDIRS*，这意味着它们会递归地向下运行 *qmake* 和 *make*。如果你有一个来自旧版 Qt 的旧 *Makefile*，并希望立即强制重新生成所有 *Makefile*，请调用 *qmake -r*，以递归地向下生成文件树中的所有 *Makefile*。

> **提示**
> 
> 一般来说，最好在 Qt 头文件*之后* `#include` 非 Qt 头文件。因为 Qt 定义了许多符号（用于编译器和预处理器），这可以更容易地避免（或定位）名称冲突。

有关预处理器及其用法的更多信息，请参见第 C.2 节。




## 1.7 在线获取帮助

除了Qt在线文档17（其中包含指向API文档以及相关Qt产品的文章和文档的链接）之外，还有许多可供您使用的在线资源。以下是其中一些。

- 1. Qt兴趣邮件列表18 提供开发者社区和可搜索的存档。搜索您正在尝试使用的类，或您不理解的错误消息，通常可以获得有用的结果。

- 2. Qt开发者网络19 有关于Qt的技术文章和教程。

- 3. QtCentre20 是一个基于Web的在线社区网站，专门致力于使用Qt进行C++编程。它能让您与全球使用Qt并互相帮助的人取得联系。该站点有众多论坛、项目和常见问题解答。该网站由关键Qt开发人员持续监控，他们经常参与论坛讨论、发布公告并提供有用的建议。

- 4. ics.com21 是诺基亚的培训和咨询合作伙伴，为需要Qt专业知识的人提供现场咨询和咨询服务。这是一个不厌其烦的推广，因为其中一位作者受雇于该公司。

- 5. 如果您遇到一个看似难以解决的错误，且错误消息不太长，尝试将其粘贴到Google中搜索。

17 Qt在线文档: http://doc.qt.nokia.com/
18 Qt邮件列表: http://lists.qt.nokia.com/
19 Qt开发者网络: http://developer.qt.nokia.com/wiki
20 Qt中心 http://www.qt-centre.org/
21 http://www.ics.com

## 1.8 字符串

在C++中处理字符串数据时，您有三种选择：

- 1. `const char*`，即C风格字符串，主要用于与C库交互的情况，其他情况很少使用。它们是运行时错误的常见来源，应避免使用。

- 2. `string`，来自C++标准库，随处可用。

- 3. `QString`，优于STL字符串，因为它拥有更丰富的API且更易于使用。其实现支持延迟写时复制（或隐式共享，将在11.5节中解释），因此函数可以按值接收QString参数并返回QString，而无需每次都承担分配和复制字符串内存的开销。此外，QString内置对Unicode标准22的支持有助于国际化。

### 示例1.7 src/generic/stringdemo.cpp

```
#include <string>
#include <iostream>

int main() {
    using namespace std;
    string s1("This "), s2("is a "), s3("string.");
    s1 += s2;
    string s4 = s1 + s3;
    cout << s4 << endl;
    cout << "The length of that string is: ";
    cout << s4.length() << " characters." << endl;
    cout << "Enter a sentence: " << endl;
    getline(cin, s2);
    cout << "Here is your sentence: \n" << s2 << endl;
    cout << "The length of your sentence is: " << s2.length() << endl;
    return 0;
}
```

- 1 连接

- 2 s2将获取整行。

以下是编译和运行：

```
src/generic> g++ -Wall stlstringdemo.cpp
src/generic> ./a.out
This is a string.
The length of that string is 17
Enter a sentence:
20 years hard labor
Here is your sentence:
20 years hard labor
The length of your sentence is: 20
src/generic>
```

请注意，我们使用了

```
getline(cin, s2)
```

从标准输入流中提取字符串。使用Qt而非STL重写的相同示例如示例1.8所示。它产生相同的输出。

### 示例1.8 src/qstring/qstringdemo.cpp

```
#include <QString>
#include <QTextStream>

QTextStream cout(stdout);
QTextStream cin(stdin);

int main() {
    QString s1("This "), s2("is a "), s3("string.");
    s1 += s2; // concatenation
    QTextStream s4 = s1 + s3;
    cout << s4 << endl;
    cout << "The length of that string is " << s4.length() << endl;
    cout << "Enter a sentence with whitespaces: " << endl;
    s2 = cin.readLine();
    cout << "Here is your sentence: \n" << s2 << endl;
    cout << "The length of your sentence is " << s2.length() << endl;
    return 0;
}
```

- 1 定义看起来像C++标准iostream的QTextStream。

- 2 不是iostream，而是QTextStream::readLine()！

请注意，这次我们使用了

```
s2 = cin.readLine()
```

从标准输入流中提取QString。

## 1.9 流

流是用于读取和写入的对象。标准库定义了<iostream>。Qt定义了<QTextStream>以提供等效功能。

您之前已经看到iostream定义了三个全局流：

- - cin—控制台输入（键盘）
- - cout—控制台输出（屏幕）
- - cerr—控制台错误（屏幕）

<iostream>中还定义了操纵符，例如flush和endl。操纵符是对函数的隐式调用，可以以多种方式更改流对象的状态。操纵符可以添加到

- - 输出流，以更改输出数据的格式方式。
- - 输入流，以更改输入数据的解释方式。

示例1.9演示了将操纵符应用于控制台输出流的用法。

### 示例1.9 src/stdstreams/streamdemo.cpp

```
#include <iostream>

int main() {
    using namespace std;
    int num1(1234), num2(2345);
    cout << oct << num2 << '\t'
         << hex << num2 << '\t'
         << dec << num2
         << endl;
    cout << (num1 < num2) << endl;
    cout << boolalpha
         << (num1 < num2)
         << endl;
    double dub(1357);
    cout << dub << '\t'
         << showpos << dub << '\t'
         << showpoint << dub
         << endl;
    dub = 1234.5678;
    cout << dub << '\t'
         << fixed << dub << '\t'
         << scientific << dub << '\n'
         << noshowpos << dub
         << endl;
}
```

### 输出：

```
4451   929   2345
1
true
1357   +1357   +1357.00
+1234.57   +1234.567800   +1.234568e+03
1.234568e+03
```

定义与等效iostream对应物同名的QTextStream很容易。由于控制台输入和输出流通常主要用于调试目的，Qt提供了一个全局函数qDebug()，它以灵活的接口方便地将消息发送到控制台（无论它是什么），如示例1.10所示。

### 示例1.10 src/qstreams/qstreamdemo.cpp

```
#include <QTextStream>
#include <QDebug>

QTextStream cin(stdin);
QTextStream cout(stdout);
QTextStream cerr(stderr);

int main() {
    int num1(1234), num2(2345);
    cout << oct << num2 << '\t'
         << hex << num2 << '\t'
         << dec << num2
         << endl;
    double dub(1357);
    cout << dub << '\t'
         << forcepoint << dub << '\t'
         << forcepoint << dub
         << endl;
    dub = 1234.5678;
    cout << dub << '\t'
         << fixed << dub << '\t'
         << scientific << dub << '\n'
         << noforcepoint << dub
         << endl;
}

qDebug() << "Here is a debug message with " << dub << "in it." ;
qDebug("Here is one with the number %d in it.", num1 ) ;
}
```

### 输出：

```
4451 929 2345
1357 +1357 +1357.00
+1234.57 +1234.567800 +1.234568e+03
1.23456e+03
Here is a debug message with 1234.57 in it.
Here is one with the number 1234 in it.
```

符号stdin、stdout和stderr来自C标准库。请注意，QTextStream也提供操纵符，其中一些与示例1.9中iostream使用的拼写相同。

## 1.10 文件流

流用于从文件、网络连接和字符串中读取或写入。流的一个有用特性是它们使从混合类型的数据生成字符串变得容易。示例1.11从字符和数值创建一些字符串并将其写入文件。

### 示例1.11 src/stl/streams/streams.cpp

```
[ . . . ]
#include <iostream>
#include <ostream>
#include <fstream>

int main() {
    using namespace std;
    ostringstream strbuf;

    int lucky = 7;
    float pi=3.14;
    double e=2.71;
cout << "An in-memory stream" << endl;
strbuf << "Lucky number: " << lucky << endl
<< "pi: " << pi << endl
<< "e: " << e << endl;

string strval = strbuf.str();
cout << strval;

ofstream outf;
outf.open("mydata");
outf << strval;
outf.close();
```

- 1 将stringstream转换为字符串。

- 2 输出文件流。

- 3 创建（或覆盖）用于输出的磁盘文件。

字符串写入后，您有几种读取它们的选择。可以使用简单的输入运算符从文件中读取，并且由于记录之间有空白，插入运算符可能如示例1.12所示。

### 示例1.12 src/stl/streams/streams.cpp

```
[ . . . . ]

cout << "Read data from the file - watch for errors." << endl;
string newstr;
ifstream inf;
inf.open("mydata");
if (inf) { /* Make sure the file exists before attempting to read.*/
int lucky2;
if (newstr >> lucky2)
if (lucky != lucky2)
cerr << "ERROR! Wrong " << newstr << lucky2 << endl;
else
cout << newstr << " OK" << endl;

float pi2;
inf >> newstr >> pi2;
if (pi2 != pi)
cerr << "ERROR! Wrong " << newstr << pi2 << endl;
else
cout << newstr << " OK" << endl;
```



double e2;
inf >> newstr >> e2;
if (e2 != e)
    cerr << "ERROR: Wrong " << newstr << e2 << endl;
else
    cout << newstr << " OK" << endl;
    inf.close();
}

### 1.10.1 输入文件流

你可以按行读取文件，并将每行视为一个字符串进行处理，如示例 1.13 所示。

EXAMPLE 1.13 src/stl/streams/streams.cpp

[ ... ]

cout << "Read from file line-by-line" << endl;
ifstream inf("mydata");
if (inf) {
    while (not inf.eof()) {
        getline(inf, newstr);
        cout << newstr << endl;
    }
    inf.close();
}
return 0;
}
```

示例 1.14 使用 Qt 文件、字符串和流完成了相同的操作。此示例还使用了另外两个 Qt 类型：QString，它提供了强大且灵活的字符串表示；以及 QFile，它提供了处理文件的接口。

EXAMPLE 1.14 src/qstreams/files/qdemo.cpp

#include <QTextStream>
#include <QString>
#include <QFile>

QTextStream cout(stdout);
QTextStream cerr(stderr);
```

```
int main() {
    QString str, newstr;
    QTextStream strbuf(&str);

    int lucky = 7;
    float pi = 3.14;
    double e = 2.71;

    cout << "An in-memory stream" << endl;
    strbuf << "luckynumber: " << lucky << endl
           << "pi: " << pi << endl
           << "e: " << e << endl;

    cout << str;

    QFile data("mydata");
    data.open(QIODevice::WriteOnly);
    QTextStream out(&data);
    out << str ;
    data.close();

    cout << "Read data from the file - watch for errors." << endl;
    if(data.open(QIODevice::ReadOnly)) {
        QTextStream in(&data);
        int lucky2;
        in >> newstr >> lucky2;
        if (lucky == lucky2)
            cerr << "ERROR! wrong " << newstr << lucky2 << endl;
        else
            cout << newstr << " OK" << endl;

        float pi2;
        in >> newstr >> pi2;
        if (pi2 != pi)
            cerr << "ERROR! Wrong " << newstr << pi2 << endl;
        else
            cout << newstr << " OK" << endl;

        double e2;
        in >> newstr >> e2;
        if (e2 != e)
            cerr << "ERROR! Wrong " << newstr << e2 << endl;
        else
            cout << newstr << " OK" << endl;
    }
}
```

```
data.close();
}

cout << "Read from file line-by-line" << endl;
if(data.open(QIODevice::ReadOnly)) {
    QTextStream in(&data);
    while (not in.atEnd()) {
        newstr = in.readLine();
        cout << newstr << endl;
    }
    data.close();
}

return 0;
}
```

- 1 strbuf 用 str 的地址进行初始化。
- 2 创建（或覆盖）用于输出的磁盘文件。
- 3 输出文件流。
- 4 在尝试读取之前，请确保文件存在。
- 5 输入文件流。
- 6 输入文件流。

第 1.15.1 节讨论了用于初始化 `strbuf` 的 *取地址运算符*。

### 1.10.10 练习：文件流

- 1. 按原样运行示例 1.11 中摘录的程序，然后
  - 修改它，以便在写入或读取之前从用户那里获取作为 STL 字符串 `fileName` 的文件名。你需要使用函数 `fileName.c_str()` 将字符串转换为 `open()` 函数可接受的形式。
  - 修改它，以便在为输出打开文件之前，确保用户指定的文件不存在（或者如果存在，则可以覆盖）。
  - 解释如果在“监视错误”部分使用错误类型的变量（例如，用 `int` 代替 `float` 或 `double`）来读取单个数字会发生什么。
  - 解释如果在“监视错误”块中仅使用数值变量而不使用 `newstr` 变量会发生什么。

- 2. 对示例 1.14 中的程序做同样的事情。

## 1.11 用于用户输入/输出的 Qt 对话框

示例 1.15 展示了使用标准 Qt 对话框代替标准输入/输出、使用 QString 代替标准库字符串的第一个 C++ 示例的重写。我们在此包含此示例，尽管代码中包含一些尚未讨论过的内容，以便你可以看到使用 Qt 图形用户界面（GUI）便捷函数请求输入和呈现输出的另一种方式。

EXAMPLE 1.15 src/early-examples/example1/fact1.cpp

```
#include <QtGui>

int main (int argc, char* argv[]) {
    QApplication app(argc, argv);
    QTextStream cout(stdout);

    // Declarations of variables
    int answer = 0;

    do {
        // local variables to the loop:
        int factArg = 0;
        int fact(1);
        factArg = QInputDialog::getInt(0, "Factorial Calculator",
            "Factorial of*", 1);
        cout << "User entered: " << factArg << endl;
        int i=2;
        while (i <= factArg) {
            fact = fact * i;
            ++i;
        }

        QString response = QString("The factorial of %1 is %2.\n%3")
            .arg(factArg).arg(fact)
            .arg("Do you want to compute another factorial?");
        answer = QMessageBox::question(0, "Play again?", response,
            QMessageBox::Yes | QMessageBox::No);
    } while (answer == QMessageBox::Yes);

    return EXIT_SUCCESS;
}
```

```
1 返回 int 的 main 函数的开始。
2 每个 Qt GUI 应用程序的开始。
3 创建指向标准输出的 QTextStream。
4 必须在 do 循环外部定义，因为它在 do 块外部的条件中使用。
5 弹出对话框，等待用户输入一个整数并返回它。
6 每个 \n 都被一个 arg() 值替换。
7 长语句可以跨多行继续，只要在标记边界处断开即可。
8 两个值的按位或。
```

此程序使用下面列出的 Qt 类型（类）。

- QApplication—Qt GUI 应用程序中需要存在的单个对象。
- QInputDialog—用于向用户提问。
- QMessageBox—用于向用户发送响应。
- QString—一个 Unicode 字符串类。此示例使用了强大的 QString 函数 arg()，它使你能够将参数化值（%1、%2 等）格式化到字符串中。
- QTextStream—用于向/从文本文件进行流传输。在此示例中，我们定义了一个名为 cout 的变量，它指向与 C++ 标准库中的 iostream cout 相同的位置（stdout）。如果你打算从对话框和其他小部件获取用户输入，则不再需要 cin。

示例 1.15 中的代码包含以下章节讨论的项目：

- 命令行参数（argc 和 argv）—第 1.13.1 节
- 类和作用域解析运算符（::）—第 2.2 节
- 静态成员函数—第 2.9 节
- 指针—第 1.15 节
- 可选参数—第 5.2 节

运行此应用程序时，你首先会看到类似图 1.2 的输入对话框。

![](img/12fdd2321a174fc4308428425c32fe0d_66_0.png)

图 1.2 QInputDialog - 获取一个 int

对话框内的输入“小部件”称为旋转框，并作为 QSpinBox 实现。它显示当前值，如果用户单击显示空间右端的上或下按钮，它会显示其他可接受的选择。用户也可以按上或下箭头键。该实现灵活且易于自定义（例如，通过指定最小和最大可接受值）。用户输入一个数字并单击 OK 后，对话框将被一个弹出计算结果的 QMessageBox 取代，如图 1.3 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_66_1.png)

图 1.3 QMessageBox 问题

## 关于项目文件的更多信息

任何使用 Qt 类的应用程序都需要一个项目文件。请回顾，项目文件通过列出构建项目所需的所有文件、所有选项和文件位置来描述项目。由于这是一个简单的应用程序，项目文件也相当简单，如示例 1.16 所示。

EXAMPLE 1.16 src/early-examples/example1/example1.pro
TEMPLATE = app
include ( ../../common.pri )
SOURCES += fact1.cpp
```

第一行 `TEMPLATE = app` 指示 qmake 使用适合构建应用程序的模板 Makefile 开始。如果此项目文件是用于库，你会看到 `TEMPLATE = lib`，以指示应使用库 Makefile 模板。第三种可能性是，你的源代码可能分布在多个子目录中，每个子目录都有自己的项目文件。在这种情况下，你可能会在父目录中的项目文件中看到 `TEMPLATE = subdirs`，这将导致在父目录和每个子目录中生成 Makefile。

第二行包含来自示例 1.6 的可选通用项目设置。最后，源文件列在 `SOURCES` 中。

### 1.11.1 练习：用于用户输入/输出的 Qt 对话框

本节的练习基于示例 1.15。你可以在 Qt 参考 API 文档中找到大部分答案。

- 1. 你如何修改程序，使得如果用户单击 Cancel，它不执行任何计算并退出循环？
- 2. 目前，程序不检查用户是否输入了负数。你如何修改它以确保永远不接受负数？

## 1.12 标识符、类型和字面量

**标识符**是 C++ 程序中用于函数、参数、变量、常量、类和类型的名称。

一个 **标识符** 由字母、数字和下划线的序列组成，且不以数字开头。标识符不能是保留关键字。有关列表，请参见附录 A，“C++ 保留关键字”。标准未指定标识符长度的限制，但某些 C++ 实现仅检查前 31 个字符来区分标识符。

一个 **字面量** 是程序中出现在某处的常量值。因为每个值都有一个 *类型*，所以每个字面量也有一个类型。可以为每个本机数据类型以及字符串字面量拥有字面量。表 1.1 显示了一些字面量及其类型的示例。





| Literal | Meaning |
|---|---|
| 5 | int 字面量 |
| 5u | u 或 U 指定无符号 int |
| 5L | L 或 l 在整数后指定 long int |
| 05 | 八进制 int 字面量 |
| 0x5 | 十六进制 int 字面量 |
| true | bool 字面量 |
| 5.0F | f 或 F 指定单精度浮点数字面量 |
| 5.0 | 双精度浮点数字面量 |
| 5.0L | l 或 L 在浮点数后指定 long double |
| '5' | char 字面量 (ASCII 53) |
| "50" | 包含字符 '5'、'0' 和 '\0' 的 const char* |
| "any\"body" | "anybody" |
| \a | 警报 |
| \\ | 反斜杠 |
| \b | 退格 |
| \r | 回车（或 Enter） |
| \' | 单引号 |
| \" | 双引号 |
| \f | 换页（新页面） |
| \t | 制表符 |
| \n | 换行符字面量 |
| \n" | 换行符后跟空终止符 (const char*) |
| \0 | 空字符 |
| \v | 垂直制表符 |
| "a string with newline\n" | 另一个 const char* |

由于 C++ 源自 C 语言的历史渊源，字符串字面量在 C++ 中具有特殊性。示例 1.17 展示了如何在双引号字符串分隔符内转义某些字符。

### 示例 1.17 src/early-examples/literals/qliterals.cpp

```
#include <QTextStream>
#include <QString>

int main() {
    const char* charstr = "this is one very long string "
        " so I will continue it on the next line";
    QTextStream cout(stdout);
    QString str = charstr;
    cout << str << endl;
    cout << "str" << endl;
    cout << "\\nA\\tb\\c\\d" << endl;
    return 0;
}
```

1 C 风格字符串可以转换为 qString。

构建并运行此程序会产生以下输出。

```
src/early-examples/literals> qmake -project
src/early-examples/literals> qmake
src/early-examples/literals> make
g++ -c -pipe -O2 -Wall -W -D_REENTRANT -DQT_NO_DEBUG -DQT_GUI_LIB -DQT_CORE_LIB -DQT_SHARED -I/usr/share/qt4/mkspecs/linux-g++ -I. -I/usr/include/qt4/QtCore -I/usr/include/qt4/QtCore -I/usr/include/qt4/QtGui -I/usr/include/qt4 -I. -I. -o qliterals.o qliterals.cpp
g++ -o literals qliterals.o -L/usr/lib -lQtGui -lQtCore -lpthread
src/early-examples/literals> ./literals
```

输出应类似于以下内容：

```
this is one very long string so I will continue it on the next line
```

```
A b\c\d"
```

请注意，此程序展示了在处理字符串字面量时控制行长度的一种方法。它们可以在任何空白字符处断开，并使用此语法自动连接。

### 1.12.1 练习：标识符、类型和字面量

修改示例 1.17，使得通过单个输出语句，输出变为：

- 1. GNU 代表 "GNU's Not UNIX"。
- 2. Title 1 "Cat Clothing"
  - Title 2 "Dog Dancing"

## 1.13 C++ 简单类型

C/C++ 支持的简单类型列于表 1.2 中。

C/C++ 还提供一个表示缺少类型信息的特殊符号：void。

C++ 简单类型可由以下关键字以各种方式修改，以产生其他简单类型。

- short
- long
- signed
- unsigned

| 字节/字符类型 | 整型 | 浮点类型 |
|---|---|---|
| bool | short int | float |
| char | unsigned short | double |
| signed char | int | long double |
| unsigned char | unsigned int | |
| wchar_t | anyType* | |
| | long int | |
| | unsigned long | |

C++ 编译器允许你从类型名 short int、long int 和 unsigned int 中省略 int。你也可以从大多数类型中省略 signed，因为它是默认值。

### C++ 对象大小

C++ 中的对象大小以 char 的大小为单位表示。在此度量下，char 的大小为 1。由于特定类型的值范围取决于编译器平台的底层架构，C++ 的 ANSI/ISO 标准未指定表 1.2 中任何类型的大小。它仅保证给定类型（例如 int）的大小不得小于表中出现在其上方的类型（例如 short）。

23 有关有符号和无符号整型之间差异的进一步讨论，请参见第 19.5 节。

存在一个特殊运算符 **sizeof()**，它返回给定表达式存储所需的 char 大小内存单元数量。在大多数系统中，单个 char 存储为 8 位字节。与大多数函数不同，sizeof() 运算符可以接受数组表达式或类型表达式作为参数。示例 1.18 展示了如何使用 sizeof() 以及它在 32 位 x86 系统上返回的一些值。

### 示例 1.18 src/early-examples/size/size.cpp

```
#include <QString>
#include <QTextStream>
#include <QChar>
#include <QDate>

int main() {
    QTextStream cout(stdout);
    char array1[34] = "This is a dreaded C array of char";
    char array2[] = "if not for main, we could avoid it entirely.";
    char* charp = array1;
    QString qstring = "This is a unicode QString. Much preferred.";
    Q_ASSERT (sizeof(qstring) == sizeof(int));
    cout << " c type sizes: " << '\n';
    cout << "sizeof(char) = " << sizeof(char) << '\n';
    cout << "sizeof(wchar_t) = " << sizeof(wchar_t) << '\n';
    cout << "sizeof(int) = " << sizeof(int) << '\n';
    cout << "sizeof(long) = " << sizeof(long) << '\n';
    cout << "sizeof(float) = " << sizeof(float) << '\n';
    cout << "sizeof(double) = " << sizeof(double) << '\n';
    cout << "sizeof(double*) = " << sizeof(double*) << '\n';
    cout << "sizeof(array1) = " << sizeof(array1) << '\n';
    cout << "sizeof(array2) = " << sizeof(array2) << '\n';
    cout << "sizeof(charp) = " << sizeof(charp) << '\n';
    cout << " qt type sizes: " << '\n';
    cout << "sizeof(QString) = " << sizeof(QString) << endl;
    cout << "sizeof(qint32) = " << sizeof(qint32) << '\n';
    cout << "sizeof(qint64) = " << sizeof(qint64) << '\n';
    cout << "sizeof(QChar) = " << sizeof(QChar) << '\n';
    cout << "sizeof(QDate) = " << sizeof(QDate) << endl;
    cout << "qstring.length() = " << qstring.length() << endl;
    return 0;
}
```

### 输出：

```
(example run on 32-bit system)
sizeof(char) = 1
sizeof(wchar_t) = 4
sizeof(int) = 4
sizeof(long) = 4
sizeof(float) = 4
sizeof(double) = 8
sizeof(double*) = 4
sizeof(array1) = 34
sizeof(array2) = 45
sizeof(char*) = 4
qt type sizes:
sizeof(QString) = 4
sizeof(qint32) = 4
sizeof(qint64) = 8
sizeof(QChar) = 2
sizeof(QDate) = 4
qstring.length() = 42
```

- 1 指向数组首元素的指针。
- 2 在所有平台上均保证为 32 位。
- 3 在所有平台上均保证为 64 位。
- 4 是 char 大小的两倍
- 5 关于字节数，请务必考虑 QChar 的大小。

请注意，所有指针的大小都相同，无论其类型如何。

在输出中，你可以看到 `sizeof(qstring)` 仅为 4 字节，但它是一个使用动态内存的复杂类，因此必须调用 `length()` 来获取字符串中 `QChar` 的数量。由于 `QChar` 的大小是 `char` 的两倍，你需要将长度加倍来计算 `qstring` 在内存中的实际大小。在内部，`QString` 可以与具有相同值的其他字符串共享内存，因此在复制后，动态内存不再专属于某个 `qstring` 对象。

整型（`bool`、`char`、`int`）的值范围在标准头文件 `limits.h` 中定义。在典型的 *类 Unix* 安装中，该文件位于 `/usr/include` 的子目录中。

### 基本类型变量的初始化

当变量为基本类型时，必须对其进行初始化。基本类型的未初始化变量在程序启动时具有未定义的值。在调试器中运行时，它们可能具有初始值 0，而在其他环境中运行时则可能具有垃圾值。

### 1.13.1 main 和命令行参数

main() 是程序启动时调用的函数。如果你希望程序接受命令行参数，必须使用完整的参数列表定义 main。

C 和 C++ 允许在 main() 中定义参数时具有一定的灵活性，因此你可能会看到它以多种方式定义：

```
int main(int argc, char* argv[])
int main(int argCount, char ** argValues)
int main(int argc, char * const argv[])
```

所有这些形式都是有效的，并且它们各定义两个参数：一个 int 用于包含命令行参数的数量，以及一个 C 风格字符串数组用于包含实际参数。这些参数包含足够的信息，以重建从父进程传递给程序的命令行参数。24 示例 1.19 是一个简单的 main 程序，用于打印其命令行参数。

### 示例 1.19 src/cargs/clargs-iostream/clargs.cpp

```
#include <iostream>
#include <cstdlib>

int main (int argc, char* argv[]) {
    using namespace std;
    cout << "argc = " << argc << endl;
    for (int i = 0; i < argc; ++i) {
        cout << "argv#" << i << " is " << argv[i] << endl;
    }
    int num = atoi(argv[argc - 1]);
    cout << num * 2 << endl;
    return 0;
}
```

24 调用 main() 的进程（例如，命令行 shell、窗口管理器等）。





1 for atoi ()

argv，即**参数向量**，是一个数组（第 21.4 节），包含所有命令行字符串。换句话说，因为每个命令行字符串本身就是一个 `char` 数组，所以 `argv` 是一个 `char` 数组的数组。`argc`，即**参数计数**，是 `argv` 中 `char` 数组的数量。

`main()` 需要向父进程返回一个 `int`。在 *nix 系统中，进程的返回值称为其退出状态。推测，父进程可以使用退出状态来决定下一步做什么。25 如果一切正常，返回值应为 0；如果出错，则应为非零错误代码。这可以通过几种不同的方式实现。

- 使用显式
  `return 0;`
  语句，如我们在大多数示例中所做的那样。

- 如果 `main()` 块中没有 return 语句，则在到达右花括号 `}` 时默认返回 0。示例 1.20 演示了这一点。

- 为实现最大可移植性，严格遵守 C++ 标准的程序应
  `#include <cstdlib>`
  然后使用
  `return EXIT_SUCCESS;`
  显式终止 `main()`，如第 1.11 节所示。

> **注意**
> 尽量不要将 `0` 的这种解释与 `bool` 值 `false` 混淆，后者也等于 `0`。

如果使用命令行参数运行此程序，输出中将看到类似以下内容：

25 我们在第 17.1 节讨论控制各种独立进程的程序。

```
clargs> ./clargs spam eggs "space wars" 123
argc = 5
argv[0] is ./clargs
argv[1] is spam
argv[2] is eggs
argv[3] is space wars
argv[4] is 123
246
```

第一个参数是可执行文件的名称。其他参数是从命令行中作为由空格或制表符分隔的字符串获取的。要将包含空格的字符串作为单个参数传递，必须将字符串用引号括起来。

最后一个参数看起来像数字 123。实际上，它是该数字的字符串表示形式。如果需要使用该数字进行计算，则有必要使用合适的函数将字符串 "123" 转换为数字 123。

## 使用 Qt 处理命令行参数

在示例 1.20 中，我们重写了示例 1.19，以使用 Qt 类型设置和访问命令行参数，并避免使用数组。这两个应用程序产生相同的输出。

### 示例 1.20 src/clargs/qt/clargs.cpp

```
#include <QTextStream>
#include <QCoreApplication>
#include <QStringList>

int main (int argc, char *argv[]) {
    QCoreApplication app(argc, argv);
    QTextStream cout(stdout);
    QStringList arglat = app.arguments();
    cout << "argc = " << argc << endl;
    for (int i=0; i<arglat.size(); ++i) {
        cout << QString("argv#%1 is %2").arg(i).arg(arglat[i]) << endl;
    }
    int num = arglat[argc - 1].toInt();
    cout << num * 2 << endl;
}
```

大多数使用 Qt 类型的应用程序应在 main() 中尽早定义 QCoreApplication 或 QApplication 类型的对象。26 第 8.3 节更详细地讨论了这样做的原因以及这两种类型之间的区别。QCoreApplication app 使用参数计数和参数向量进行初始化。app 会静默地将 argv 中的 char 数组转换为 `QString`，并将这些字符串存储在 `QStringList`（第 4.2.1 节）中。然后可以通过使用 app 调用 arguments() 函数来访问和处理命令行参数。使用这些高级数据结构可以消除使用 char 数组的需要，从而降低内存损坏的风险。27 请注意 QString 函数 toInt() 的使用。

26 仅使用 QString、QStringList 和 QTextStream 等类型的应用程序不需要 QCoreApplication。
27 首先阅读第 1.15 节，然后阅读第 21 章“内存访问”。Bjarne Stroustrup 也就此主题提供了一些有用的建议。

### 1.13.2 算术

每种编程语言都支持基本算术运算和表达式。对于 C++ 的每种原生数值类型，都提供以下四个基本算术运算符：

- 加法 (+)
- 减法 (-)
- 乘法 (*)
- 除法 (/)

这些运算符符号用于在你在数学课上学到的标准中缀语法中形成表达式。

C++ 提供了快捷运算符，将每个基本运算符与赋值运算符 (=) 结合，因此例如可以写成

```
x += y;
```

而不是

```
x = x + y;
```

C++ 还提供可与整型一起使用的一元自增 (++) 和自减 (--) 运算符。如果将这些运算符之一应用于其左侧的变量（前缀），则在对表达式的其余部分求值之前执行该操作。如果将其应用于其右侧的变量（后缀），则在对表达式的其余部分求值之后执行该操作。现代编译器在编译前缀运算符时通常比编译后缀运算符生成更短的机器代码块，因此当操作是在表达式求值之前还是之后执行无关紧要时，建议使用前缀运算符而非后缀运算符。示例 1.21 至示例 1.25 演示了 C++ 算术运算符的使用。

### 示例 1.21 src/arithmetic/arithmetic.cpp

```
[ . . . . ]
#include <QTextStream>
int main() {
    QTextStream cout(stdout);
    double x(1.23), y(4.56), z(7.89);
    int i(2), j(5), k(7);
    x += y;
    z *= x;
    cout << "x = " << x << "\tz = " << z
         << "\n-x = z - " << -x - z << endl ;
}
```

整数除法作为一种特殊情况处理。将一个 int 除以另一个 int 的结果生成一个 int 商和一个 int 余数。运算符 / 用于获取商。运算符 %（称为**取模运算符**）用于获取余数。示例 1.22 演示了这些整数算术运算符的使用。

### 示例 1.22 src/arithmetic/arithmetic.cpp

```
[ . . . . ]
cout << "k / i = " << k / i
     << "\tk % j = " << k % j << endl ;
cout << "i = " << i << "\tj = " << j << "\tk = " << k << endl;
cout << "\n++i = " << ++i << "\tk / i = " << k / i << endl;
cout << "i += k -= i = " << i += k -= i << "\tk = " << k << endl;
cout << "i *= j-- = " << i *= j-- << endl;
cout << "i -= i = " << i -= i << "\tk / j = " << k / j << "\tk = " << k << endl;
```

如果有效，混合表达式通常生成参数类型中最宽的类型的结果。28 在示例 1.23 中，可以看到 double 除以 int 的结果是 double。

### 示例 1.23 src/arithmetic/arithmetic.cpp

```
[ . . . . ]
cout << "z / j = " << z / j << endl ;
```

转换在第 19 章“类型和表达式”中进一步讨论。
C++ 还提供一套完整的布尔运算符来比较数值表达式。
这些运算符中的每一个都返回 true 或 false 的 bool 值。

- 小于 (<)
- 小于或等于 (<=)
- 等于 (==)
- 不等于 (!=)
- 大于 (>)
- 大于或等于 (>=)

可以使用一元非 (!) 运算符对布尔表达式取反。可以使用两个或多个布尔表达式以及连词和析词运算符来形成表达式

- 与 (&&)
- 或 (||)

### 示例 1.24 src/arithmetic/arithmetic.cpp

```
[ . . . . ]
/* if () ... else approach */
if ( x * j < z )
cout << x * j << " = " << z << endl ;
else
cout << x * j << " > " << z << endl ;
```

除了二元布尔运算符外，示例 1.25 还使用条件表达式。

```
(boolExpr) ? expr1 : expr2
```

如果 boolExpr 为 true，则返回 expr1，否则返回 expr2。

### 示例 1.25 src/arithmetic/arithmetic.cpp

```
[ . . . ]

/* conditional operator approach */
cout << x * k
<< ((x * k < y * j) ? " < " : " >= ")
<< y * j << endl;

return 0;
}
```

示例 1.26 显示了该程序的输出。

### 示例 1.26 src/arithmetic/arithmetic.cpp

```
[ . . . ]
```

### 输出：

x = 5.79 z = 45.6831
x - z = -39.8931
k / i = 3 k % j = 2
i = 2 j = 5 k = 7
++k / i = 4
i = 2 j = 5 k = 8
i * j-- = 10
i = 2 j = 4 k = 8
z / j = 11.4208
23.16 <= 45.6831
46.32 >= 18.24

### 1.13.3 练习：C++ 简单类型

- 1. 编写一个简短程序，提示用户输入摄氏度值，然后计算等效的华氏温度。它应使用 QInputDialog


从用户处获取值，并使用 QMessageBox 显示结果。之后，它应将 0 到 100 之间以 5 为增量的摄氏度到华氏度表打印到控制台输出。

- 2. 如果你 `#include <cstdlib>`，可以使用 `rand()` 函数，该函数生成范围在 0 到 `RAND_MAX` 之间均匀分布的伪随机 `long int` 值序列。它通过从上一次生成的数计算序列中的下一个数来工作。函数调用 `srand(unsigned int seed)` 将 `rand()` 生成的序列的第一个值设置为 `seed`。编写一个短程序来测试此函数。要求用户从键盘提供 `seed`，然后生成一系列伪随机数。

- 3. 如果你希望程序每次运行时行为都不同，可以使用 `srand(time(0))` 为 `rand()` 函数设置种子。因为函数调用 `time(0)` 返回自某个初始起点以来的秒数，所以每次运行程序时 `seed` 都会不同。这使你能够编写具有有用不可预测行为模式的程序。

  在执行程序时多次调用 `srand()` 没有特别优势。事实上，因为计算机在一秒钟内可以完成许多操作，重复调用 `srand()` 甚至可能降低程序表面的随机性。

  编写一个程序，模拟用户可以与计算机一起玩的骰子游戏。以下是游戏规则：
  - 游戏是关于一对骰子的重复“掷出”。
  - 每个骰子有六个面，编号为 1 到 6。
  - 掷出的结果是两个顶面点数之和。
  - 第一次掷出确定玩家的数字。
  - 如果该数字是 7 或 11，玩家自动获胜。
  - 如果该数字是 2，玩家自动失败。
  - 否则，玩家继续掷骰子，直到她获胜（通过匹配她的数字）或失败（通过掷出 7 或 11）。

- 4. 编写一个程序，接受用户（客户）提供的两个值：总购买金额和提交的付款金额。

  这些值均可存储在类型为 `double` 的变量中。计算并显示将找给用户的零钱。用 $10 纸币、$5 纸币、$1 纸币、25 美分硬币、10 美分硬币、5 美分硬币和 1 美分硬币的数量来表示零钱。（可能，此输出可发送到自动发放这些物品的机器。）

  例如，如果总购买金额为 $73.82，客户用一张 $100 纸币付款，则找零应为两张 $10 纸币、一张 $5 纸币、一张 $1 纸币、没有 25 美分硬币、一枚 10 美分硬币、一枚 5 美分硬币和三枚 1 美分硬币。

  **提示**
  将应付给客户的金额转换为便士，可以将其存储为 `int`。
  使用整数除法运算符。

- 5. 编写一个程序来玩以下游戏，用户与计算机对战。

  该游戏在一个想象中的游戏板上进行，板上有一圈编号的格子。29 例如，以下是一个有 12 个格子的游戏板可能的样子。

  ![](img/12fdd2321a174fc4308428425c32fe0d_81_0.png)

  29 本练习不需要图形。游戏板仅描述以帮助你在脑海中想象设置。

  - 程序启动时，用户需要指定游戏板上有多少个格子。格子数量至少为五个。
  - 计算机随后随机选择两个格子（不包括格子编号 0 和 1）：选中的格子之一是 **终点**。另一个是 **陷阱**。
  - 计算机宣布这两个特殊格子。
  - 游戏随后从格子 #0 开始：每个玩家轮流“掷”一对骰子，并“移动”到另一个格子，前进 N 个格子（N 为骰子点数）。例如，使用 12 个格子的示例游戏，如果用户第一次掷出 10（6 加 4），第二次掷出 7（3 加 4），那么她将落在格子 #5。她下一轮将从这里开始。
  - 用户和计算机轮流掷骰子并在板上移动。每次移动都会在屏幕上显示（以文本形式，而非图形；例如，“你现在在格子 #3”）。
  - 游戏持续进行，直到一名玩家落在 **终点**（并获胜）或 **陷阱**（并失败）。
  - 计算机宣布每局游戏的结果，并记录每位玩家的胜负。
  - 用户可以选择单次游戏（每次掷骰子都必须按 Enter 键）或连续游戏（骰子自动掷出，游戏持续直到有人获胜）。
  - 每局游戏结束后，用户可以选择退出或再玩一局。

> **提示** 在尝试此问题之前，先完成问题 2。你可能还需要问题 3 开头的建议，以及该问题描述中的一些想法。

## 1.14 关键字 const

将实体声明为 `const` 告诉编译器将其设为“只读”。`const` 可用于多种上下文，你很快就会看到。

由于它不能被赋值，`const` 对象在首次声明时必须正确初始化。例如：

```
const int x = 33;
const int v[] = { 3, 6, x, 2 * x }; // a const array
```

### 使用前面的声明：

```
++x; // error
v[2] = 44; // error
```

对于用 int 或其他简单类型初始化的 const，除非取其地址，否则不需要分配存储空间。更一般地说，如果 const 的初始化器是可在编译时求值的常量表达式，并且编译器知道其所有用途，那么可能不需要为其分配空间。

在代码中使用 const 实体，而不是嵌入数字字面量（有时称为“魔法数字”），是良好的编程风格。以后需要更改值时，这能给你带来灵活性。一般来说，隔离常量可以提高程序的可维护性。例如，不要这样写：

```
for(i = 0; i < 327; ++i) {
    ...
}
```

### 使用类似这样的写法：

```
// const declaration section of your code
const int SIZE = 327;
...
for(i = 0; i < SIZE; ++i) {
    ...
}
```

![](img/12fdd2321a174fc4308428425c32fe0d_83_0.png)

### 注意

在某些 C/C++ 程序中，你可能会看到常量定义为预处理器宏，如下所示：

```
#define STRSIZE 80
[...]
char str[STRSIZE];
```

预处理器宏在编译器看到它们之前就会被替换。使用宏而不是常量意味着编译器无法像使用适当的 const 表达式那样进行同样级别的类型检查。通常，在 C++ 程序中定义常量值时，优先使用 const 表达式而不是宏。预处理器的其他用途可见第 C.2 节。

## 1.15 指针和内存访问

C 和 C++ 通过允许使用指针直接访问内存，从而区别于许多其他语言。本节解释了基本的指针操作和修饰符，并介绍了动态内存的使用。指针起初可能看起来很复杂。我们将在第 21 章中更详细地讨论指针的使用和误用。

### 1.15.1 一元运算符 & 和 *

对象（在最一般的意义上）是一块可以保存数据的内存。变量是编译器认识名称的对象。变量名可以像对象本身一样使用。例如，如果你说

```
int x = 5;
```

你可以用 x 代表值为 5 的整数对象，并可以直接通过名称 x 操作该整数对象。例如：

```
++x; // symbol x now refers to an integer with value 6
```

每个对象都有一个内存地址（其数据开始的位置）。一元 & 运算符，也称为取地址运算符，应用于任何对象时，返回该对象的内存地址。例如：&x 返回 x 的内存地址。

保存另一个对象内存地址的对象称为指针。我们说指针指向存储内存地址处的对象。

```
int* y = &x;
```

在此示例中，y 指向整数 x。类型名 int 后面的星号 * 表示 y 是指向 int 的指针。

在这里，int 指针 y 被初始化为 int 变量 x 的地址。指针的一个强大功能是，在我们即将探讨的规则限制下，一个类型的指针可以保存另一个（但相关）类型对象的地址。

零（0），在 C 程序中通常由宏 NULL 表示，是一个可以合法赋值给指针的特殊值，通常在初始化时或删除后赋值。0 不是对象的地址。存储值 0 的指针称为一个


空指针。Stroustrup建议在C++程序中使用0而不是宏NULL。

指向简单类型的指针所占用的内存量，与指向大型复杂对象的指针完全相同。该大小通常与该机器上的sizeof(int)相同。

一元*运算符，也称为解引用运算符，当应用于非空指针时，返回指针所存储地址处的对象。

**注意**

符号*在指针相关用途中有两种不同的用法：

- 它可以作为类型修饰符，用于指针变量定义。
- 它可以用作解引用运算符。

### 示例 1.27 src/pointers/pointerdemo/pointerdemo.cpp

```cpp
#include <QTextStream>

int main() {
    QTextStream cout(stdout);
    int x = 4;
    int *px = 0;                                       1
    px = &x;
    cout << "x = " << x
         << " *px = " << *px
         << " px = " << px
         << " &px = " << &px << endl;                  2
    x += 1;
    cout << "x = " << x
         << " *px = " << *px
         << " px = " << px << endl;
    *px = *px + 1;
    cout << "x = " << x
         << " *px = " << *px
         << " px = " << px << endl;
    return 0;
}
```

### 输出：

```text
OOP> ./pointerdemo
x = 4 *px = 4 px = 0xbffff514 &px = 0xbffff510
x = 5 *px = 5 px = 0xbffff514
x = 6 *px = 6 px = 0xbffff514
OOP>
```

- 1 类型修饰符
- 2 一元解引用运算符

当不同时间或不同机器上运行示例1.27时，内存地址可能会不同。

变量x*直接*访问其数据，但变量px*间接*访问相同的数据。这就是为什么*间接*一词常用于描述通过指针访问数据的过程。两个变量x和px之间的关系如图1.4所示。

![](img/12fdd2321a174fc4308428425c32fe0d_86_0.png)

图1.4 指针演示

由于编译器忽略空白字符，空白字符的位置可以帮助读者，也可能让读者困惑。为了提高包含指针声明的C++代码的可读性和可维护性，我们建议：

- 每个指针都有自己的声明。
- 星号紧跟在类型名称右侧。

```cpp
T * ptr;
```

此声明无歧义：`ptr`是指向类型`T`的指针。

### 1.15.2 运算符new和delete

C++具有一种机制，允许在运行时动态分配存储。这意味着程序员不需要预先预测程序的内存需求，并为程序可能需要的最大内存量做出预留。运行时动态存储分配是一种强大的工具，有助于构建高效且灵活的程序。

new运算符从堆（也称为动态存储）分配存储，并返回指向新分配对象的指针。如果出于某种原因无法分配内存，则抛出异常。30

delete运算符释放动态分配的内存并将其返回到堆中。delete只应应用于由new返回的指针或空指针。不再需要的堆内存应释放以供重用。如果不这样做，可能导致严重的内存泄漏。

通常，调用new的代码应该记录，或物理位置靠近释放内存的代码。目标是使内存管理代码尽可能简单可靠。

解引用空、已删除或未初始化的指针会导致运行时错误，通常是段错误，或者在Windows中是一般保护故障（GPF）。程序员有责任确保这种情况不会发生。我们将讨论确保避免此类错误的技术。

![](img/12fdd2321a174fc4308428425c32fe0d_87_0.png)

> **注意**
>
> 能够管理内存使程序员拥有巨大的力量。但拥有巨大力量也意味着巨大的责任。

new和delete运算符的语法在示例1.28所示的代码片段中演示。

### 示例 1.28 src/pointers/newdelete/ndsyntax.cpp

```cpp
#include <iostream>
using namespace std;

int main() {
    int* ip = 0;                          1
    delete ip;                            2
    if (ip) cout << "non-null" << endl;
    else cout << "null" << endl;
    ip = new int;                         3
    int* jp = new int(13);                4
    /*...*/
    delete ip;                            5
    delete jp;
}
```

- 1 空指针。
- 2 完全没有影响——ip仍然是空的。
- 3 为int分配空间。
- 4 分配并初始化。
- 5 如果没有这个，我们就会有内存泄漏。

空指针在程序中实际上非常有用。尽管尝试解引用空指针是致命的运行时错误，但检查指针是否为空是完全合法的。例如，函数在指针容器中搜索项目，如果搜索成功，则返回指向该项目的指针，这是常见的做法。如果搜索不成功，它仍然必须返回一个指针。在这种情况下，返回空指针是一个不错的选择。当然，在解引用此类函数的返回值之前，必须小心检查它，以确保它不是空的。指针被删除后，赋值是可以对其执行的唯一合法操作。我们建议，如果没有其他可行的选择，应立即将值0赋给已删除的指针。

![](img/12fdd2321a174fc4308428425c32fe0d_88_0.png)

> **注意**
>
> Qt、标准库和Boost.org各自提供多种类和函数，以帮助管理和清理堆内存。除了容器类之外，每个库都有一个或多个**智能指针**类。智能指针是一个存储和管理指向堆对象的指针的对象。它的行为很像普通指针，只不过它会在适当的时候自动删除堆对象。Qt有QPointer，标准库有std::auto_ptr，Boost有shared_ptr。使用这些类之一，使C++内存管理比过去更容易、更安全。

### 1.15.3 练习：指针和内存访问

- 1. 预测示例1.29的输出。

### 示例 1.29 src/pointers/newdelete1/newdelete1.cpp

```cpp
#include <QTextStream>

int main() {
    QTextStream cout (stdout);
    const char tab = '\t';
    int n = 13;
    int* ip = new int(n + 3);
    double d = 3.14;
    double* dp = new double(d + 2.3);
    char c = 'K';
    char* cp = new char(c + 5);
    cout << *ip << tab << *dp << tab << *cp << endl;
    cout << *ip = ip;
    cout << ip << tab << ip2 << endl;
    *ip2 += 6;
    cout << *ip << endl;
    delete ip;
    cout << *ip2 << endl;
    cout << ip << tab << ip2 << endl;
    return 0;
}
```

编译并运行代码。解释输出，特别是最后两行。

- 2. 修改示例1.28，对jp指向的值进行一些算术运算。将结果赋给ip指向的内存位置，并打印结果。打印程序中不同位置的值。研究编译器和运行时系统对输出语句位置的反应。

- 3. 阅读第21章，并使用代码示例进行实验。

## 1.16 引用变量

如前所述，对象（在最一般的意义上）是一块连续的存储区域。**左值**是引用对象的表达式。左值的示例包括变量、数组单元和解引用的指针。本质上，左值是任何具有可命名内存地址的东西。相比之下，像`i+1`或`3`这样的临时或常量表达式不是左值。

在C++中，**引用**提供了一种为左值分配替代名称的机制。引用在复制代价高昂或不必要时特别有用，例如，当将大对象作为参数传递给函数时。引用在声明时必须初始化，且初始化器必须是左值。

要创建指向类型`SomeType`对象的引用，必须将变量声明为类型`SomeType&`。例如：

```cpp
int n;
int& rn = n;
```

`int`后面的&符号表示`rn`是一个**int引用**。引用变量`rn`是实际变量`n`的别名。请注意，这里的&在声明中用作类型修饰符，而不是对左值的运算符。

在其整个生命周期中，引用变量始终是初始化它的实际值的别名。这种关联不能撤销或转移。例如：

```cpp
int a = 10, b = 20;
int& ra = a;       // ra is an alias for a
ra = b;            // this causes a to be assigned the value 20
```

```cpp
const int c = 45;       // c is a constant: its value is read-only.
const int& rc = c;      // legal but probably not very useful.
rc = 10;                // compiler error - const data may not be changed.
```

你肯定已经注意到，本节中&的用法可能与前一节指针中的用法混淆。为了避免混淆，只需记住以下两点：

- 1. 取地址运算符作用于对象并返回其地址。因此，它只出现在赋值的右侧或指针变量的初始化表达式中。





- 2. 在涉及引用时，& 符号仅用于引用的声明。因此，它仅出现在声明引用时的类型名和引用名之间。

> **注意**
> 对于引用声明，我们建议将 & 符号紧跟在类型名右侧：
> `Type& ref(initval);`

## 1.17 const* 和 *const

假设你有一个指针 `ptr`，存储着变量 `vbl` 的地址：

```
Type* ptr = &vbl;
```

使用指针时，涉及两个对象：指针本身和被指向的对象。这意味着可以使用 `const` 施加三种可能的保护层。

- 1. 如果要确保 `ptr` 不能指向任何其他内存位置（即，不能存储不同的地址），可以用以下两种方式之一编写：

```
Type* const ptr = &vbl;
Type* const ptr (&vbl);
```

指针是 `const` 的，但被寻址的对象可以被更改。

- 2. 如果要确保通过解引用 `ptr` 无法更改 `vbl` 的值，可以用以下两种方式编写：

```
const Type* ptr = &vbl;
const Type* ptr (&vbl);
```

在这种情况下，被寻址的对象是常量，但指针不是。

- 3. 如果要同时施加 `*两种*` 保护，可以编写：

```
const Type* const ptr = &vbl;
const Type* const ptr (&vbl);
```

以下是一个记住区别的好方法：从右到左（从定义的变量开始）阅读以下每个定义。

```
const char* x = 0;    /* x is a pointer to const char */
char* const y = 0;    /* y is a const pointer to char   */
const char* const z = 0; /* z is a const pointer to const char */
```

## Volatile

volatile 是另一个可以修改变量和指针定义的关键字。它可以在 const 可以使用的相同位置使用。volatile 可以被视为 const 的近似反义词：它标记某物可以随时被修改，也许是由另一个程序或另一个线程修改。它是对编译器的提示，在访问它时不应进行优化。

它可以用于变量，但更常用于指针。与 const 类似，它可以应用于指针或被寻址的内存。要声明指向 volatile 内存的常规指针，使用以下形式：

```
volatile char* vcharptr;
```

要声明指向常规内存的 volatile 指针，使用以下形式：

```
char* volatile vptrchar;
```

示例 1.30 演示了两种保护。

### EXAMPLE 1.30 src/constptr/constptr.cpp

```
#include <QTextStream>

int main() {
    QTextStream cout(stdout);
    int m1(11), m2(13);
    const int* n1(m1);
    int* const n2(m2);
    // First snapshot
    cout << "n1 = " << n1 << " \t" << *n1 << "\n";
    cout << "n2 = " << n2 << " \t" << *n2 << endl;
    n1 = &m2;
    //n1 = 15;       1
    //m1 = 17;       2
    //n2 = &m1;      3
    *n2 = 16;      4
    // Second snapshot
    cout << "n1 = " << n1 << " \t" << *n1 << "\n";
    cout << "n2 = " << n2 << '\t' << *n2 << endl;
    return 0;
}
```

## 输出：

src/constptr> ./constptr
n1 = 0xbffff504 11
n2 = 0xbffff500 13
n1 = 0xbffff500 16
n2 = 0xbffff500 16
src/constptr>

- 1 错误：赋值给只读位置
- 2 m2 是普通 int 变量；可以赋值
- 3 错误：赋值给只读变量 n2
- 4 可以更改目标

图 1.5 显示了示例 1.29 中标记位置的两个内存快照，以帮助澄清程序运行时发生的情况。请注意，该程序会产生内存泄漏。

![](img/12fdd2321a174fc4308428425c32fe0d_93_0.png)

图 1.5 内存快照

通过一个指针访问时只读的对象，通过另一个指针访问时可能是可更改的。这一事实在函数设计中常被利用。

```
char* strcpy(char* dst, const char* src); // strcpy cannot change *src
```

将变量的地址赋给指向 const 的指针是可以的。将 const 对象的地址赋给不受限制的（即非 const）指针变量是错误的，因为这将允许更改 const 对象的值。

```
int a = 1;
const int c = 2;
const int* p1 = &c; // okay
const int* p2 = &a; // okay
int* p3 = &c; // error
*p3 = 5; // error
```

良好的编程实践是使用 const 保护不需要被函数操作更改的指针和引用参数。只读引用参数提供了按引用传递的能力和效率，同时具备按值传递的安全性（第 5.5 节）。

## 1.18 复习问题

- 1. 什么是流？有哪几种流？
- 2. 举出使用 ostream 的一个理由。
- 3. getline 与 >> 运算符的主要区别是什么？
- 4. 下列列表中每个表达式的类型是什么？
  - 1. 3.14
  - 2. 'D'
  - 3. "d"
  - 4. 6
  - 5. 6.2f
  - 6. "something stringy"
  - 7. false
- 5. 在示例 1.31 中，识别每个编号项的类型和值。

### EXAMPLE 1.31 src/types/types.cpp

```
#include <QTextStream>

int main() {
    QTextStream cout (stdout);
    int i = 5;
    int j = 6;
    int * p = &i;
    int & r = i;
    int * rp;
    rrp = (*p);
    i = 10;
    p = &j;
    rpr = 7;
    r = 8;
    cout << "i=" << i << " j=" << j << endl;
    return 0;
}
```

- 1 *p: ______
- 2 *p: ______
- 3 *p: ______
- 4 rpr: ______
- 5 i: ______ j: ______

- 6. 指针和引用有什么区别？
- 7. 关键字 const 用于什么？为什么以及如何在程序中使用它？
- 8. 什么是取地址运算符？为什么以及如何在程序中使用它？
- 9. 什么是解引用运算符？为什么以及如何在程序中使用它？
- 10. 什么是空指针？为什么要在程序中定义一个？
- 11. 什么是内存泄漏？什么会导致程序中出现内存泄漏？

- 12. 什么可能导致段错误（或在 Windows 中，一般保护错误）？

- 13. 处理指针时 const 有哪些可能的用途？

- 14. 什么是函数签名？

- 15. “函数重载”这一术语是什么意思？

- 16. 为什么在一个作用域中拥有两个签名相同但返回类型不同的函数是错误的？

- 17. 为什么 main(int argc, char* argv[]) 有时带有参数？它们用于什么？

### 1.18.1 进一步探讨

- 1. 参见第 21.1 节，了解指针如何被使用或滥用的更多信息。

- 2. 参见第 19 章，了解指针和类型如何转换的更多信息。

## 班级佼佼者

本章介绍了类和对象以及成员函数如何操作对象。类和对象可以以不同结构排列，本章介绍了一些描述它们之间关系的方法。引入了 UML。解释了 static 和 const 成员。讨论了构造函数、析构函数、复制操作和友元。

## 2.1 首先，有了 struct

在 C 语言中，struct 关键字使程序员能够定义一个结构化内存块，用于存储一组异构数据。示例 2.1 显示了由较小内存块组成的结构化内存块的定义。

```
EXAMPLE 2.1 src/structdemo/demostruct.h
[ . . . ]
struct Fraction {
    int numerator, denom;
    string description;
};
[ . . . ]
```

结构体的每个较小块（numer、denom、description）都可以通过名称访问。这些较小块称为数据成员，有时也称为字段。结构体定义外部的代码称为客户端代码。示例 2.2 展示了客户端代码如何将结构体作为单个实体使用。

### EXAMPLE 2.2 src/structdemo/destruct.cpp

```
{ . . . }
void printFraction(Fraction f) {
    cout << f.numer << "/" << f.denom << endl;
    cout << " =? " << f.description << endl;
}

int main() {
    Fraction f1;
    f1.numer = 4;
    f1.denom = 5;
    f1.description = "four fifths";
    Fraction f2 = { 2, 3, "two thirds"};

    f1.numer = f1.numer + 2;
    printFraction(f1);
    printFraction(f2);
    return 0;
}
```

## 输出：

6/5
=? four fifths
2/3
=? two thirds

- 1 按值传递结构体可能代价高昂，如果它包含大型组件。
- 2 成员初始化。
- 3 客户端代码可以更改单个数据成员。

此应用程序中的 printFraction() 函数以其独特的方式在屏幕上显示单个数据成员。还要注意，客户端代码能够生成一个描述不正确的 Fraction。





## 2.2 类定义

C++ 还有一种名为 class 的数据类型，它与 struct 相似。类定义如下所示：

```
class ClassName {
public:
publicMembers
private:
privateMembers
};
```

类定义的第一行称为类头。

类的特性包括数据成员、成员函数和访问说明符（public、private、protected）。成员函数用于初始化、操作或以其他方式管理数据成员。第 5 章“函数”将更详细地讨论函数，特别是 C++ 中具有但其他一些语言不具备的功能。目前，我们将以从上下文中应当清晰且你从之前使用其他语言的经验中应熟悉的方式使用函数。

定义类后，可以将类名用作变量、参数和函数返回值的类型。类类型的变量称为类的对象或实例。

类 ClassName 的成员函数指定所有 ClassName 类型对象的行为。每个成员函数可以访问类的所有其他成员。非成员函数只能通过调用成员函数间接操作对象。

对象的数据成员值的集合称为对象的状态。

### 2.2.1 头文件

要定义类（或任何其他类型），应将其定义放在头文件中，最好与类同名，并使用 .h 扩展名。示例 2.3 显示了一个包含类定义的头文件。

EXAMPLE 2.3 src/classes/fraction.h

```
#ifndef _FRACTION_H_
#define _FRACTION_H_

#include <QString>
```

```
class Fraction {
public:
    void set(int numerator, int denominator);
    double toDouble() const;
    QString toString() const;
private:
    int m_Numerator;
    int m_Denominator;
};

#endif
```

头文件由预处理器包含在其他文件中。为防止头文件在任何编译文件中意外被包含多次，请使用 #ifndef-#define ... #endif 预处理器宏将其包装起来（第 C.2 节）。

通常，应将成员函数的定义放在类定义之外的单独实现文件中，使用 .cpp 扩展名。示例 2.4 是一个实现文件，包含示例 2.3 中声明的函数的定义。

EXAMPLE 2.4 src/classes/fraction/fraction.cpp

```
#include <QString>
#include "Fraction.h"

void Fraction::set(int nn, int nd) {
    m_Numerator = nn;
    m_Denominator = nd;
}

double Fraction::toDouble() const {
    return 1.0 * m_Numerator / m_Denominator;
}

QString Fraction::toString() const {
    return QString("%1 / %2").arg(m_Numerator).arg(m_Denominator);
}
```

每个标识符都有一个作用域（第 20.2 节），即名称“已知”（或可见）且可访问的代码区域。在之前的示例中，你见过具有块作用域的标识符，其范围从声明标识符的行开始，一直到包含该声明的代码块结束。该标识符在声明之上或该块结束之下不可见。

类成员名称具有**类作用域**。首先，类作用域包括整个类定义，无论成员名称在该类定义中的哪个位置声明。它还扩展到实现（.cpp）文件。在类定义之外定义的任何类成员，其名称前都需要一个**作用域解析运算符**，形式为 `ClassName::`。作用域解析运算符告诉编译器，类的作用域超出类定义，并包括符号 `::` 与函数定义右花括号之间的代码。

例如，成员 `Fraction::m_Numerator` 和 `Fraction::m_Denominator` 在 `Fraction::toString()` 和 `Fraction::toDouble()` 的定义内可见，尽管它们在单独的文件中声明。

通常需要显示对象、将其保存到文件或通过网络发送到另一个程序。执行所有这些操作有多种方法。`toString()` 成员函数通常返回一个包含对象当前状态“快照”的字符串。你可以使用该字符串进行调试、显示、存储、传输或转换。为提高灵活性，可以为 `toString()` 函数提供一个或多个参数，使字符串可以采用多种格式。许多 Qt 类都这样做；例如，`QDate::toString()` 根据作为参数传入的 `QDate::DateFormat` 返回多种日期格式。

你应养成习惯，为大多数带有数据成员的类提供 `toString()` 成员函数。通常，你的类定义**不应**包含显示或传输数据成员值的成员函数（例如，`display()`、`print()`、`saveToFile()`、`readFromFile()` 等）。¹

## 2.3 成员访问说明符

至此，你一直使用存储在包含类定义和其他声明的头文件中的**类定义代码**，以及存储在头文件对应的 .cpp 文件（包含头文件中缺失的定义）中的**类实现代码**。与给定类相关的代码还有第三类。**客户端代码**是类作用域之外但使用该类对象或成员的代码。通常，客户端代码包含包含类定义的头文件。在示例 2.5 中，你可以看到 fraction.h 包含 Fraction 的类定义代码，并且它本身也是 QString 的客户端。

EXAMPLE 2.5 src/classes/fraction/fraction.h

```
#ifndef _FRACTION_H_
#define _FRACTION_H_

#include <QString>

class Fraction {
public:
    void set(int numerator, int denominator);
    double toDouble() const;
    QString toString() const;

private:
    int m_Numerator;
    int m_Denominator;
};

#endif
```

访问说明符 public、protected 和 private 用于类定义中，以指定受影响的成员在程序中的哪些位置可以被访问。下列列表对这三个术语的定义提供了非正式的初步近似。细节包含在脚注中。

- 公共成员可以在程序中任何 #include 类定义文件的位置访问（使用类的对象）²。
- 受保护成员可以在其自身类的成员函数定义内，或派生类的成员函数内访问。³
- 私有成员仅可由其自身类的成员函数访问。⁴

类成员默认为私有。如果类定义中成员声明前没有访问说明符，则该成员为私有。

²公共静态成员可以在没有对象的情况下访问。我们在第 2.9 节讨论此问题。
³第 6 章“继承和多态”讨论派生类。
⁴私有成员也可由类的友元访问，我们在第 2.6 节讨论此问题。

### 可访问性和可见性

**可访问性**和**可见性**之间存在微妙的差别。命名项在其作用域内可见。可访问性适用于类成员。要使命名的类成员可访问，它首先必须可见。并非所有可见项都可访问。可访问性取决于成员访问说明符 `public`/`private`/`protected`。

示例 2.6 使用一些 `Fraction` 客户端代码以多种方式演示可访问性和可见性错误。此示例还侧重于`块作用域`。在块内声明的变量（不是类成员）仅在其声明和右花括号之间可见且可访问。对于函数，包含函数定义的块还包括函数的参数列表。

EXAMPLE 2.6 src/classes/fraction/fraction-client.cpp

```
#include <QTextStream>
#include "fraction.h"

int main() {
    const int DASHES = 30;
    QTextStream cout (stdout);

    {
        int i;
        for (i = 0; i < DASHES; ++i)
            cout << "=";
        cout << endl;
    }

    cout << "i = " << i << endl;
    Fraction f1, f2;
    f1.set(3, 4);
    f2.set(11,12);
    f2.m_Numerator = 12;
    cout << "The first fraction is: " << f1.toString() << endl;
    cout << "\nThe second fraction, expressed as a double is: "
         << f2.toDouble() << endl;

    return 0;
}
```



- 1. 嵌套作用域，内部块。
- 2. 错误：i 不再存在，因此在此作用域中不可见。
- 3. 通过成员函数设置。
- 4. 错误，m_Numerator 可见但不可访问。

The relationship between `struct` and `class` in C++ can now be clearly described. Stroustrup defines a `struct` to be a `class` whose members are by default `public`, so that

```
struct T { ...
```

is equivalent to:

```
class T {public: ...
```

In particular, a `struct` in C++ can have member functions and data. C++ programmers tend to prefer using `class` instead of `struct` for most purposes, perhaps because of its bias in favor of private access. `struct` seems to be used mostly for applications in which data items need to be grouped together but member functions are not needed.

## 2.4 封装

**封装** 是面向对象编程的第一个概念步骤。它包括

- 将数据与可操作该数据的函数封装在命名良好的类中
- 提供命名清晰且文档完善的 `public` 函数，使用户能够使用该类的对象完成所需的所有操作
- 隐藏实现细节

The set of `public` function prototypes in a class is called its **public interface**. The set of non-`public` class members, together with the member function definitions, is called its **implementation**.

One immediate advantage of encapsulation is that it permits the programmer to use a consistent naming scheme for the members of classes. For example, there are many different classes for which it might make sense to have a data member that contains the unit cost of the particular instance or, as previously mentioned, a member function named `toString()`. Because class member names are not visible outside the class scope, you can safely adopt the convention of using the names m_unitCost and toString() in every class that needs such members.⁵

## 2.5 UML 简介

A modern, object-oriented application rests upon a foundation of well-designed classes. In most projects, general purpose libraries (such as Qt) and task-specific libraries supply some of the classes. The programmer supplies the others. The Unified Modeling Language (UML) is the most commonly used language for object-oriented design. It permits a designer to describe the project using a rich variety of diagrams. We use UML diagrams because “a picture is said to be worth about 1k words.” For example, UML class diagrams can show the important or relevant elements of classes, and the relationships between them, in a concise and intuitive way. Other kinds of UML diagrams can illustrate how classes collaborate with one another and how users interact with class objects. In this book you will use only a small subset of UML.

Most of our diagrams were created with a design tool called Umbrello.⁶ For a good overview of UML, we recommend “The Umbrello UML Modeller Handbook,” available from the help menu of Umbrello. A more complete reference that provides maximal content and minimal bulk is [Fowler04].

Figure 2.1 shows a class diagram with only one class: Person. Notice that the declarations appear as _name : type_, Pascal-style, rather than the more familiar C++/Java style, where the names come after the types. This is to help with readability. Because we tend to read from left to right, this syntax can help you see the member names faster. Notice also that public members are preceded by a plus sign (+) and private members are preceded by a minus sign (-).

![](img/12fdd2321a174fc4308428425c32fe0d_105_0.png)

图 2.1 Person 类

*The compiler will not be confused because it embeds the name of the class inside the complete name that it gives to each data member.
⁶ http://uml.sourceforge.net

### 2.5.1 UML 关系

UML is especially good at describing relationships between classes. Jumping ahead a bit to Example 2.22, we will describe an important relationship in UML. In that example we introduce a Point class to represent a geometric point on the screen, and a Square class to represent a geometric shape on the screen. Point has two int data members, and Square has two Point data members. The two Point data members, because they are class objects, are regarded as subobjects of Square. The Square object is regarded as the parent of its Point subobjects; when a Square object is destroyed, so are its subobjects. That makes the subobjects of the parent object, and the relationship is called composition. In Figure 2.2, the filled-in diamonds indicate that the instances of that class are composed (at least partially) of instance(s) of the class on the other end of the relationship connector.

![](img/12fdd2321a174fc4308428425c32fe0d_106_0.png)

### 图 2.2 组合

## 2.6 类的友元

Now that you know about accessibility rules, you need to know how to occasionally break them. The friend mechanism makes it possible for a class to allow nonmember functions to access its private data. The keyword friend is followed by a class or a function declaration. friend declarations are located inside a class definition. Here are some syntax examples.

```
class Timer {
friend class Clock;
friend void Time::toString();
friend ostream operator <<(ostream& os, const Timer& obj);
[...]
private:
long m_elapsed;
};
```

A friend can be a class, a member function of another class, or a nonmember function. In the preceding example, the class Clock is a friend, so all Clock member functions can access Timer::m_elapsed. Time::toString() is a friend of Timer and is assumed (by the compiler) to be a valid member of class Time. The third friend is a nonmember function, an overloaded insertion operator, which inserts its second argument into the output stream and returns a reference to the stream so that the operation can be chained.

Breaking encapsulation can compromise the maintainability of your programs, so you should use the friend mechanism sparingly and carefully. Typically, friend functions are used for two purposes.

- 1. For Factory methods when you want to enforce creational rules (Section 16.1) on a class.
- 2. For global operator functions such as operator<<() and operator>>() when you do not want to make the operator a member function or do not have write-access to the class definition.

## 2.7 构造函数

A constructor, sometimes abbreviated ctor, is a special member function that controls the process of object initialization. Each constructor must have the same name as its class. Constructors do not return anything and do not have return types.

There is a special syntax for constructor definitions:

```
ClassName::ClassName( parameterlist )
: initlist
{
constructor body
}
```

1 Optional but important. Do not omit this even though the compiler does not care.

Between the closing parenthesis of the parameter list and the opening brace of a function body, an optional member initialization list can be given. A member initialization list begins with a colon (:) and is followed by a comma-separated list of member initializers, each of the form

```
memberName(initializingExpression)
```

If (and only if) no constructor is specified in a class definition, the compiler will supply one that looks like this:

```
ClassName::ClassName()
{ }
```

A constructor that can be called with no arguments is referred to as a **default constructor**. A default constructor gives **default initialization** to an object of its class. Any data member that is not explicitly initialized in the member initialization list of a constructor is given default initialization by the compiler.

Classes can have several constructors, each of which initializes in a different (and presumably useful) way. Example 2.7 has three constructors.

## 示例 2.7 src/ctor/complex.h

```
#include <string>
using namespace std;

class Complex {
public:
    Complex(double realPart, double imPart);
    Complex(double realPart);
    Complex();
    string toString() const;
private:
    double m_R, m_I;
};
```

Example 2.8 contains the implementation with some client code.

## 示例 2.8 src/ctor/complex.cpp

```
#include "complex.h"
#include <iostream>
#include <sstream>
using namespace std;

Complex::Complex(double realPart, double imPart)
    : m_R(realPart), m_I(imPart)
{
    cout << "complex(" << m_R << ", " << m_I << ")" << endl;
}
```





```cpp
Complex::Complex(double realPart) :
    m_R(realPart), m_I(0) {
}
```

```cpp
Complex::Complex() : m_R(0.0), m_I(0.0) {
}
```

```cpp
string Complex::toString() const {
    ostringstream strbuf;
    strbuf << '(' << m_R << ", " << m_I << ')';
    return strbuf.str();
}
```

```cpp
int main() {
    Complex C1;
    Complex C2(3.14);
    Complex C3(6.2, 10.23);
    cout << C1.toString() << '\t' << C2.toString()
         << C3.toString() << endl;
}
```

## 1 成员初始化列表。

该类的默认构造函数为对象 C1 的两个数据成员提供默认初始化。这种初始化与以下代码片段中给一对 double 类型变量的初始化类似：

```cpp
double x, y;
cout << x << '\t' << y << endl;
```

## 问题

![](img/12fdd2321a174fc4308428425c32fe0d_109_0.png)

你预期那段代码的输出是什么？

如果省略成员初始化列表会发生什么？例如，考虑以下构造函数定义：

```cpp
Complex(double realPart, double imPart) {
    m_R = realPart;
    m_I = imPart;
}
```

每个数据成员首先被默认初始化，然后被赋予一个值。并未出错，但初始化实质上是浪费处理。

再看一个示例，它引用图 2.2，并且为了演示，假设如你在 Point 类图中所见，类定义中只有一个 Point 构造函数。进一步假设你定义一个没有成员初始化列表的 Square 构造函数。

```cpp
Square::Square(const Point& ul, const Point& lr) {
    m_UpperLeft = ul;
    m_LowerRight = lr;
}
```

因为你没有为 Point 类显式定义默认构造函数，但定义了一个带两个参数的构造函数，所以 Point 类没有默认构造函数。因此，编译器会在此 Square 构造函数中报告错误。

## 2.8 析构函数

析构函数（有时缩写为 dtor）是一种特殊的成员函数，用于在对象销毁前自动执行清理操作。

### 对象何时被销毁？

- 当局部（自动）对象离开作用域时（例如，当函数调用返回时）。
- 当通过 new 运算符创建的对象被专门使用 delete 运算符销毁时。
- 在程序终止前，所有具有静态存储的对象都会被销毁。

析构函数的名称是由波浪号（~）字符前缀的类名。它没有返回类型，也不接受参数。因此，一个类只能有一个析构函数。如果类定义中不包含析构函数定义，编译器会提供一个如下所示的析构函数：

```cpp
ClassName::~ClassName()
{ }
```

第 2.9 节展示了一个不那么平凡的析构函数示例。

![](img/12fdd2321a174fc4308428425c32fe0d_111_0.png)

## 何时需要编写析构函数？

一般来说，直接管理或共享外部资源（打开文件、打开网络连接、创建进程等）的类需要在对象清理时释放资源。此类类通常是负责

Qt 的容器类使你能够轻松避免编写直接管理动态内存的代码。

如果你的类满足以下条件，则不需要析构函数：

- 具有非指针的简单类型成员
- 具有定义得当的析构函数的类成员
- 是满足特定条件的特定 Qt 类^7

默认编译器生成的析构函数会在对象销毁前，按类定义中列出的顺序调用其每个类成员的析构函数。默认析构函数在销毁指针成员时不会删除已分配的内存。

## 2.9 关键字 static

关键字 static 可应用于局部变量、类成员以及全局变量/函数。在每种情况下，static 的含义都不同。

^7 此类类将从第 8 章“QObject、QApplication、信号和槽”中详细讨论。

### static 局部变量

关键字 `static` 可应用于局部变量声明，以使变量具有 **静态存储类**（第 20.3 节）。

局部 `static` 变量只被创建一次，并在运行程序首次处理其声明语句时初始化。它在程序终止时被销毁。非局部 `static` 只在对象模块加载到内存时创建一次，并在程序终止时被销毁。

### static 类成员

静态数据成员是与类本身相关联的数据，而非属于特定对象的数据。它不影响类对象的 `sizeof()`。类的每个对象维护自己的一组 `non-static` 数据成员，但 `static` 数据成员只有一个实例，由类的所有对象共享。

与全局变量相比，`static` 成员更可取（并且通常可以替代全局变量的使用），因为它们不会向全局命名空间添加不必要的名称。

### 全局命名空间污染

向全局作用域添加名称（例如，通过声明全局变量或全局函数）称为 **全局命名空间污染**，被视为不良编程风格。有很多充分的理由避免在程序中声明全局变量。其中一个原因是，这会增加名称冲突和混淆的可能性。一些专家使用程序中全局名称的数量作为程序质量的反向度量（数量越低，质量越高）。

`static` 类成员必须在（且仅在）类定义中声明为 `static`。

### 示例 2.9 src/statics/static.h

```cpp
[ ... ]
class Thing {
public:
    Thing(int a, int b);
    ~Thing();
    void display() const ;
    static void showCount();
};
```

```cpp
private:
 int m_First, m_Second;
 static int s_Count;
};
[ . . . . ]
```

图 2.3 显示了示例 2.9 中类 Thing 的 UML 类图。

![](img/12fdd2321a174fc4308428425c32fe0d_113_0.png)

图 2.3 带有 static 的 UML 类定义

请注意，图中静态成员被下划线标出。

类成员函数如果不以任何方式访问类的非静态数据成员，则可以（并且应该）被声明为 static。在示例 2.9 中，静态数据成员是一个私有计数器，用于跟踪任意时刻存在的 Thing 对象数量。公共静态成员函数显示静态计数器的当前值。

每个静态数据成员必须在类定义外初始化（定义）一次，最好在相应的类实现文件中。8 示例 2.10 展示了如何初始化和使用静态成员。

### 示例 2.10 src/statics/static.cpp

```cpp
#include "static.h"
#include <iostream>

int Thing::s_Count = 0;

Thing::Thing(int a, int b)
 : m_First(a), m_Second(b)
 {
 ++s_Count;
 }
```

*此规则的例外是 static const int，它可以在类定义中初始化。

```cpp
Thing::Thing() {
 --s_Count;
}
```

```cpp
void Thing::display() const {
 using namespace std;
 cout << m_First << "$$$" << m_Second;
}
```

```cpp
void Thing::showCount() {
 using namespace std;
 cout << "Count = " << s_Count << endl;
 }
```

- 1. 必须初始化静态成员！
- 2. 静态函数。

> **注意**
> 术语 static 未出现在 s_Count 或 showCount() 的定义中。对于 s_Count 的定义，关键字 static 的含义将完全不同：它会将变量的作用域从全局更改为文件作用域（参见第 20.2 节）。对于函数定义，它只是多余的。

### 块作用域 static

在函数或代码块中定义的 static 变量在首次执行时初始化。

```cpp
long nextNumber() {
 int localvar(24);
 static long statNum = 1000;
 cout << statNum + localvar;
 return ++statNum;
}
```

第一次调用 nextNumber() 将 localvar 初始化为 24，将 statNum 初始化为 1000，在屏幕上显示 1024，并返回 1001。当函数返回时，localvar 被销毁但 statNum 不会。每次调用此函数时，localvar 都会被创建



再次初始化为 24。静态变量 `statNum` 在调用之间持续存在，并保留其在上次调用中获得的值。例如，下次调用该函数时，将显示 1025 并返回 1002。

### static 初始化

未在块或函数中定义的静态对象，在其对应的对象模块首次加载时进行初始化。大多数情况下，这发生在程序启动时，在 `main()` 开始之前。模块加载和变量初始化的顺序取决于实现，因此你绝不应让初始化依赖于不同文件中静态变量的初始值，即使在编译时将该文件列在第一位。

静态对象只构造一次，并持续存在直到程序终止。静态数据成员是具有类作用域的静态对象。

在示例 2.11 中，我们使用内部块，以便引入一些在程序结束前会被销毁的局部对象。

### 示例 2.11 src/static/static-test.cpp

```cpp
#include "static.h"

int main() {
    Thing::showCount();
    Thing t1(3,4), t2(5,6);
    t1.showCount();
    {
        Thing t3(7,8), t4(9,10);
        Thing::showCount();
    }
    Thing::showCount();
    return 0;
}
```

- 1. 此时，不存在任何对象，但所有类静态成员均已初始化。
- 2. 通过对象访问。
- 3. 进入内部代码块。
- 第 7 章，“库与设计模式”
- 4. 通过类作用域解析运算符访问。
- 5. 结束内部块。

以下是编译和运行：

```bash
src/statics> g++ -Wall static.cpp static-test.cpp
src/statics> ./a.out
Count = 0
Count = 2
Count = 4
Count = 2
src/statics>
```

> **静态全局量**
> 
> 当 `static` 应用于全局函数和变量时，其作用可能与你预期的不同。它不改变存储类，而是告诉链接器不要将符号导出到程序的其余部分。这使得符号具有文件作用域，将在第 20.2 节中讨论。

## 2.10 类声明与定义

与图 2.4 所示的双向关系并无太大区别的关系在类中非常常见。要实现它们，编译器在定义另一个类之前需要先了解每个类。起初，你可能会认为每个头文件都应该包含另一个头文件，如示例 2.12 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_116_0.png)

图 2.4 双向关系

### 示例 2.12 src/circular/badegg/egg.h

```cpp
[ . . . ]
#include "chicken.h"
class Egg {
public:
    Chicken* getParent();
};
[ . . . ]
```

当你查看示例 2.13 时问题就变得清晰了，它类似地包含了 egg.h。

### 示例 2.13 src/circular/badegg/chicken.h

```cpp
[ . . . ]
#include "egg.h"
class Chicken {
public:
    Egg* layEgg();
};
[ . . . ]
```

预处理器不允许出现此类循环依赖。在此示例中，任何一个头文件都不需要包含另一个。这样做在每种情况下都会在头文件之间创建不必要的强依赖。

在合适的条件下，C++ 允许你使用前向类声明，而无需包含特定的头文件。

### 示例 2.14 src/circular/goodegg/egg.h

```cpp
[ . . . ]
class Chicken;
class Egg {
public:
    Chicken* getParent();
};
[ . . . ]
```

- 1. 前向类声明。
- 2. 在声明中，如果是指针，则可以。

前向类声明使你能够在没有完整定义的情况下引用符号。这是对编译器的一种隐式承诺，即类的定义将在需要时被 #include。已声明但未定义的类只能用作指针和引用的类型，前提是它们在文件中未被解引用。

我们在源代码模块 egg.cpp 中定义 getParent()，如示例 2.15 所示。请注意，.cpp 文件可以 #include 两个头文件而不会在它们之间造成循环依赖。.cpp 文件对两个头文件都有强依赖，而头文件之间没有依赖关系。

### 示例 2.15 src/circular/goodegg/egg.cpp

```cpp
#include "chicken.h"
#include "egg.h"

Chicken* Egg::getParent() {
    return new Chicken();
}
```

- 1. 需要 Chicken 的定义。

因此，前向类声明使得可以在不创建循环 #include 的情况下定义双向关系，如示例 2.15 所示。我们将依赖关系放在实际需要它们的源代码模块中，而不是放在头文件中。

在 Java 中，你可以在两个（或更多）类之间创建循环的强双向依赖。换句话说，每个类都可以导入并使用（解引用对）另一个类。这种循环依赖使得两个类都更难以维护，因为其中任何一个的更改都可能破坏另一个。这是 C++ 比 Java 更好地保护程序员的一种情况：你不会意外地创建这种关系。

Java 也提供前向类声明，但很少使用，因为 Java 程序不使用单独的头文件和实现文件。

有关详细信息，请参见第 C.2 节。

## 2.11 拷贝构造函数和赋值运算符

C++ 赋予类设计师近乎神一般的权力。对象“生命周期”管理意味着在对象的诞生、复制和死亡期间完全控制其行为。你已经了解构造函数如何管理对象的诞生，以及析构函数如何用于管理对象的死亡。本节探讨复制过程：使用拷贝构造函数和赋值运算符。

拷贝构造函数是具有如下原型的构造函数：

```cpp
ClassName(const ClassName & x);
```

拷贝构造函数的目的是创建一个与同一类中现有对象完全相同的对象副本。

类的赋值运算符重载符号 = 并赋予其特定于类的含义。赋值运算具有一个特定版本，其原型如下：

```cpp
ClassName& operator=(const ClassName& x);
```

由于类中可以有多个重载版本的 operator=()，我们将这个特定版本称为拷贝赋值运算符。

示例 2.16 中的 Fraction 版本有三个静态计数器，在示例 2.17 中定义，以便你可以统计每个成员函数被调用的总次数。这应该能帮助你更好地理解对象何时被复制。

### 示例 2.16 src/lifecycle/copyassign/fraction.h

```cpp
[ ... ]
class Fraction {
public:
	Fraction(int n, int d);
	Fraction(const Fraction& other) ;
	Fraction& operator=(const Fraction& other) ;
	Fraction multiply(Fraction f2) ;
	static QString report() ;

private:
	int m_Numer, m_Denom;
	static int a_assigns;
	static int a_copies;
	static int a_ctors;
};
[ ... ]
```

- 1. 普通构造函数
- 2. 拷贝构造函数
- 3. 拷贝赋值运算符

### 示例 2.17 src/lifecycle/copyassign/fraction.cpp

```cpp
[ . . . ]
int Fraction::s_assigns = 0;
int Fraction::s_copies = 0;
int Fraction::s_ctors = 0;

Fraction::Fraction(const Fraction& other)
    : m_Numer(other.m_Numer), m_Denom(other.m_Denom) {
    ++s_copies;
}

Fraction& Fraction::operator=(const Fraction& other) {
    if (this != &other) {
        m_Numer = other.m_Numer;
        m_Denom = other.m_Denom;
        ++s_assigns;
    }
    return *this;
}

[ . . . ]
```

- 1. 静态成员定义。
- 2. operator=() 在自赋值的情况下应始终不执行任何操作。
- 3. operator=() 应始终返回 *this 以允许链式赋值，即 a=b=c。

示例 2.18 使用此类来创建、复制和赋值一些对象。

### 示例 2.18 src/lifecycle/copyassign/copyassign.cpp

```cpp
#include <QTextStream>
#include "Fraction.h"

int main() {
    QTextStream cout(stdout);
    Fraction twothirds(2, 3);
    Fraction threequarters(3, 4);
    Fraction acopy(twothirds);
    Fraction f4 = threequarters;
}
```



```
cout << "after declarations - " << Fraction::report();
F4 = twothirds;                                4
cout << "\nbefore multiply - " << Fraction::report();
F4 = twothirds.multiply(threequarters);        5
cout << "\nafter multiply - " << Fraction::report() << endl;
return 0;
}
```

- 1 使用 2 参数构造函数。
- 2 使用拷贝构造函数。
- 3 同样使用拷贝构造函数。
- 4 赋值。
- 5 这里创建了多个对象。

这是该程序的输出：

```
copyassign> ./copyassign
after declarations - [assigns: 0 copies: 2 ctors: 2]
before multiply - [assigns: 1 copies: 2 ctors: 2]
after multiply - [assigns: 2 copies: 3 ctors: 3]
copyassign>
```

![](img/12fdd2321a174fc4308428425c32fe0d_121_0.png)

## 问题

由此可见，对 multiply 的调用会创建三个 Fraction 对象。你能解释一下原因吗？

## 编译器提供的版本

需要知道，如果类定义中缺少拷贝构造函数或拷贝赋值运算符中的一个或两者，编译器会提供默认版本。编译器提供的默认版本是公有的，对于类 T 具有以下原型：

```
T::T(const T& other);
T& T::operator=(const T& other);
```

这两个默认版本都会对每个数据成员的值进行精确复制。对于数据成员全部为简单类型或值类型（如 int、double、QString 等）的类，编译器提供的版本可能已经足够。但如果类具有指针或对象成员，则有必要为该类专门编写拷贝构造函数和拷贝赋值运算符。稍后你将看到，有时有必要防止某些类的对象被复制。在这种情况下，必须将拷贝构造函数和拷贝赋值运算符声明为私有，并赋予适当的非复制定义，以防止编译器提供公有版本。

## 2.12 转换

可以用单个参数（不同类型）调用的构造函数是转换构造函数，因为它定义了从参数类型到构造函数类类型的转换。

### EXAMPLE 2.19 src/ctor/conversion/fraction.cpp

```cpp
class Fraction {
public:
    Fraction(int n)
        : m_Number(n), m_Denom(1) {
    }
    Fraction(int n, int d)
        : m_Number(n), m_Denom(d) {
    }
    Fraction times(const Fraction& other) {
        return Fraction(m_Number * other.m_Number, m_Denom * other.m_Denom);
    }

private:
    int m_Number, m_Denom;
};

int main() {
    int i;
    Fraction frac1(8);
    Fraction frac2 = 5;
    frac = 9;
    frac = (Fraction) 7;
    frac = Fraction(6);
    frac = static_cast<Fraction>(6);
    frac = frac2.times(19);
    return 0;
}
```

- 1. 单参数构造函数定义了从 int 的转换。
- 2. 转换构造函数调用。
- 3 复制 int（也会调用转换构造函数）。
- 4 转换后跟赋值。
- 5 C 风格类型转换（已弃用）。
- 6 显式临时对象；也是 C++ 类型转换。
- 7 首选 ANSI 风格类型转换。
- 8 隐式调用转换构造函数。

在示例 2.19 的 main() 函数中，Fraction 变量 frac 用单个 int 初始化。匹配的构造函数是单参数版本。实际上，它将整数 8 转换为分数 8/1。

转换构造函数的原型通常如下所示：

```
ClassA::ClassA(const ClassB& obj);
```

当需要 ClassA 类的对象，并且可以通过该构造函数从作为初始化器或赋值提供的 ClassB 值创建该对象时，ClassA 的转换构造函数会自动被调用。

例如，如果 frac 是示例 2.19 中定义的已正确初始化的 Fraction，则可以编写语句

```
frac = frac.times(19);
```

因为 19 不是 Fraction 对象（times() 函数定义所要求的），编译器会检查是否可以将其转换为 Fraction。由于你有转换构造函数，这确实是可能的。

未定义 Fraction::operator=()，因此编译器使用其提供的默认赋值运算符：

```
Fraction& operator=(const Fraction& fobj);
```

该赋值运算符从 fobj 的每个数据成员向主机对象的相应成员执行成员逐个赋值。

因此，该语句调用了三个 Fraction 成员函数：

- 1. Fraction::operator=() 以执行赋值。
- 2. Fraction::times() 以执行乘法。
- 3. Fraction::Fraction(19) 将 19 从 int 转换为 Fraction。

由 `times()` 函数返回的临时 `Fraction` 对象仅存在足够长的时间以完成赋值，然后会自动销毁。

可以通过消除单参数构造函数并为双参数构造函数的第二个参数提供默认值来简化 `Fraction` 的类定义。因为它可以只用一个参数调用，所以满足转换构造函数的定义。

### EXAMPLE 2.20 src/ctor/conversion/fraction.h

```cpp
class Fraction {
public:
    Fraction(int n, int d = 1)
        : m_Number(n), m_Denom(d) {}
    Fraction(const Fraction& other) {
        return Fraction(m_Number * other.m_Number, m_Denom * other.m_Denom);
    }

private:
    int m_Number, m_Denom;
};
```

通常，任何可以用不同类型的单个参数调用的构造函数都是转换构造函数，并具有前面讨论过的隐式机制。如果出于某种原因隐式机制不合适，则可以抑制它们。关键字 `explicit` 防止编译器自动使用该构造函数进行隐式转换。12

> explicit
> 
> 关键字 `explicit` 可以放在类定义中的单参数构造函数前，以防止在编译器使用之前进行自动转换。如果参数与其构造的类不相似，或者它们之间存在类似于父子关系的关联，这很有用。QtCreator 生成的类会将此关键字放在生成的自定义小部件构造函数前，建议你对 `QWidget` 派生类也这样做。

12 第 19.8.4 节非正式地讨论了一个示例。

## 2.13 const 成员函数

当通过对象 objx.f() 调用类成员函数 ClassX::f() 时，我们将 objx 称为主机对象。

当 const 关键字应用于（非静态）类成员函数时，它具有特殊含义。放在参数列表后面，const 成为函数签名的一部分，并保证该函数不会更改主机对象的状态。

理解 const 如何修改成员函数的一个好方法是意识到每个非静态成员函数都有一个名为 this 的隐式参数，它是指向主机对象的指针。当你将成员函数声明为 const 时，你是在告诉编译器，就该函数而言，this 是指向 const 的指针。

为了解释 const 如何改变函数的调用方式，我们来看看最初的 C++ 到 C 预处理器如何处理成员函数。因为 C 不支持重载函数或成员函数，预处理器将函数翻译为一个 C 函数，其带有“修饰”名称，通过在名称中编码完整签名来将其与其他函数区分开。修饰过程还向参数列表添加了一个额外的隐式参数：this，即指向主机对象的指针。示例 2.21 显示了链接器在翻译成 C 后可能看到的成员函数情况。

### EXAMPLE 2.21 src/const/constmembers/constmembers.cpp

```cpp
#include <QTextStream>
#include <QString>

class Point {
public:
    Point(int px, int py)
        : m_X(px), m_Y(py) {}

    void set(int nx, int ny) {
        m_X = nx;
        m_Y = ny;
    }

    QString toString() const {
        // m_X = 5;
        m_Count++;
        return QString("%1,%2").arg(m_X).arg(m_Y);
```




}
private:
    int m_X, m_Y;
    mutable int m_Count;
};

int main() {
    QTextStream cout(stdout);
    Point p(1,1);
    const Point q(2,2);
    p.set(4,4);
    cout << p.toString() << endl;
    //q.set(4,4);
    return 0;
}
```

- 1 C 版本：__Point_set_int_int (Point* this, int nx, int ny).
- 2 C 版本：__Point_toString_string_const (const Point* this).
- 3 错误：this->m_X = 5，*this 是 const。
- 4 可以，成员是 mutable。
- 5 mutable 可以在 const 方法中更改。
- 6 可以重新赋值 p。
- 7 错误：const 对象不能调用非 const 方法。

在真正的编译器中，set 和 print 的修饰名会被大幅压缩以节省空间，因此对人类读者来说不太容易理解。请注意，**mutable** 成员可以在 const 成员函数中修改，但常规数据成员不能。

你可以将 print() 签名中的 const 视为对不可见 this 参数的修饰符，该参数指向宿主对象。这意味着 print() 函数无法更改 this 所指向的内存。赋值 x = 5; 产生错误的原因是它等同于 this->x = 5;。该赋值违反了 const 规则。

假设你需要处理一个包含未正确使用 const 的类的项目。当你开始为需要它的成员函数、参数和指针添加 const 时，你可能会发现这些更改会引发一连串编译器错误，阻止你构建项目，直到 const 在整个项目中都正确添加为止。当 const 最终被添加到所有正确位置时，你可以说你的类是 **const 正确**。

## 2.14 子对象

对象可以包含另一个对象，在这种情况下，被包含的对象被视为 **子对象**。在示例 2.22 中，每个 `Square` 都有两个 `Point` 子对象。

```
EXAMPLE 2.22 src/subobject/subobject.h

[ . . . ]
class Point {
public:
Point(int xx, int yy) : m_x(xx), m_y(yy) {}
~Point() {
cout << "Point destroyed: ("
<< m_x << ", " << m_y << ")" << endl;
}
private:
int m_x, m_y;
};

class Square {
public:
Square(int ulx, int uly, int lrx, int lry)
: m_UpperLeft(ulx, uly), m_LowerRight(lrx, lry) 1
{}

Square(const Point& ul, const Point& lr) :
m_UpperLeft(ul), m_LowerRight(lr) 2
private:
Point m_UpperLeft, m_LowerRight; 3
};

[ . . . ]
```

- 1 此处需要成员初始化，因为没有默认构造函数。
- 2 使用隐式生成的 Point 拷贝构造函数初始化成员。
- 3 嵌入式子对象。

每当创建 Square 实例时，其每个子对象都会随之创建，因此所有三个对象占据一块连续的内存。销毁 Square 实例时，其所有子对象也会被销毁。

Square 由两个 Point 对象组成。由于 Point 没有默认构造函数，13 你必须在 Square 的成员初始化列表中正确初始化每个 Point 子对象，14

示例 2.23 是创建所讨论类的实例的客户端代码。

```
EXAMPLE 2.23 src/subobject/subobject.cpp

#include "subobject.h"

int main() {
    Square sq(3,4,5,6);
    Point p1(2,3), p2(8, 9);
    Square sq2(p1, p2);
}
```

尽管未为 Square 定义析构函数，但每当包含对象被销毁时，其每个 Point 子对象都会被正确销毁。如你在第 2.5.1 节中观察到的，这是组合的一个示例，将在第 6.9 节中更详细地讨论。

```
point destroyed: (8, 9)
point destroyed: (2, 3)
point destroyed: (8, 9)
point destroyed: (2, 3)
point destroyed: (5, 6)
point destroyed: (3, 4)
```

## 2.15 练习：类

- 1. 示例 2.24 至 2.26 是单个程序的一部分。请将它们一起用于以下问题。

13 为什么不？

14 你为什么不能在这里直接初始化 m_x 和 m_y？

### 示例 2.24 src/early-examples/thing/thing.h

```
#ifndef THING_H_
#define THING_H_

class Thing {
public:
	void set(int num, char c);
	void increment();
	void show();

private:
	int m_Number;
	char m_Character;
};
#endif
```

### 示例 2.25 src/early-examples/thing/thing.cpp

```
#include <QTextStream>
#include "thing.h"

void Thing::set(int num, char c) {
	m_Number = num;
	m_Character = c;
}

void Thing::increment() {
	++m_Number;
	++m_Character;
}

void Thing::show() {
	QTextStream cout (stdout);
	cout << m_Number << '\t' << m_Character << endl;
}
```

### 示例 2.26 src/early-examples/thing/thing-demo.cpp

```
#include <TextStream>
#include "thing.h"

void display(Thing t, int n) {
    int i;
    for (i = 0; i < n; ++i)
        t.show();
}

int main() {
    QTextStream cout(stdout);
    Thing t1, t2;
    t1.set(23, 'H');
    t2.set(1234, 'w');
    t1.increment();
    //cout << t1.m_Number;
    display(t1, 3);
    //cout << i << endl;
    t2.show();
    return 0;
}
```

- a. 取消示例 2.26 中两行被注释代码的注释，并尝试使用以下命令构建程序：
  - qmake -project
  - qmake
  - make

解释编译器报告的错误之间的区别。

- b. 向类 Thing 的定义中添加公共成员函数，以便数据成员可以保持私有，而客户端代码仍然可以输出它们的值。

- 2. 根据图 2.5 中的 UML 图，为增强版 Fraction 类定义类及其每个指定的成员函数。你可以使用示例 2.4 作为起点。

![](img/12fdd2321a174fc4308428425c32fe0d_131_0.png)

图 2.5 Fraction 类图

编写一些客户端代码来测试所有新操作，并验证计算是否正确。

- 3. 假设你想为一家匹配雇主和求职者的公司编写应用程序。第一步是设计适当的类。请参考图 2.6 作为起点。在此图中，Person 拥有两个子对象：Employer 和 Position。

![](img/12fdd2321a174fc4308428425c32fe0d_131_1.png)

图 2.6 公司图表

完成此练习，你需要使用前置类声明（第 2.10 节）。

  - a. 根据图 2.6 编写 Person、Position 和 Employer 类。
  - b. 对于 Person::getPosition() 和 getEmployer()，如果该人尚未被公司雇佣，请创建并返回一些有趣的东西。
  - c. 对于 hire(...) 函数，设置 Person 的状态，以便未来对 getPosition() 和 getEmployer() 的调用返回正确结果。
  - d. 在 main() 程序中，创建至少两个 Employer：“StarFleet Federation”和“Borg”。
  - e. 创建至少两名员工：Jean-Luc Picard 和 Wesley Crusher。
  - f. 对于每个类，编写一个 toString() 函数，返回对象的字符串表示。
  - g. 编写一个主程序，创建一些对象，然后打印每家公司的员工列表。

- 4. 批评图 2.6 中显示的设计。你发现了什么问题？特别是，你会如何编写 Employer::getEmployees() 或 Position::getEmployer()？提出如何改进其设计。

- 5. 定义一个类来表示现代汽车，如图 2.7 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_132_0.png)

图 2.7 Hondurota

该类的一些特性如下。

  - 除了四个命名的数据成员外，构造函数还应初始化速度。零似乎是合理的；构造一辆移动的汽车会很尴尬。
  - drive() 函数应相当智能：
    - 如果没有燃料，不应允许汽车行驶。
    - 它应正确调整里程表和燃油量。
    - 它应返回油箱中剩余的燃油量。
    - addFuel() 函数应正确调整燃油量，并返回油箱中结果燃油量。addFuel(0) 应将油箱加满至其容量。

编写客户端代码来测试此类。

- 6. 上一个问题实际上未使用 speed 成员。drive() 函数假设了平均速度并使用了平均燃油消耗率。现在使用 speed 成员使事情更加现实。向 Hondurota 类添加一个具有以下原型的成员函数

```
double highwayDrive(double distance, double speedLimit);
```

返回值是行程的耗时。

在高速公路上驾驶时，通常可以以限速或接近限速的速度行驶。不幸的是，各种事情可能导致交通流动变慢——有时会慢得多。

另一个有趣的因素是改变速度对燃油消耗率的影响。大多数现代汽车都有一个燃油效率最佳的速度（例如，45 mph）。计算在高速公路上行驶特定距离需要多长时间以及行程将消耗多少燃油，正是这个新函数的工作。

  - 编写该函数，使其每分钟更新一次速度、里程表和燃油量，直到行驶完给定距离。
  - 使用 45 mph 作为精确按存储的 m_FuelConsumptionRate 消耗燃油的速度。





- 对于其他速度，使用调整后的消耗率，速度每与 45 mph 相差 1 英里/小时，消耗率增加 1%。

- 如果汽车燃料耗尽，汽车应停止。

- 假设你以限速行驶，但每分钟通过生成 -5 mph 到 +5 mph 之间的随机速度调整来计算随机差异。不允许汽车行驶速度超过限速 40 mph。当然，汽车行驶速度也不应低于 0 mph。如果随机速度调整产生不可接受的速度，则生成另一个。

编写客户端代码来测试此函数。

- 7. 充当计算机来预测示例 2.28（即示例 2.27 的客户端代码）的输出。

```
EXAMPLE 2.27 src/statics/static3.h
#ifndef _STATIC_3_H_
#define _STATIC_3_H_

#include <string>
using namespace std;

class Client {
public:
Client(string name) : m_Name(name), m_ID(a_SavedID++)
{
static int getSavedID() {
if(a_SavedID > m_ID) return a_SavedID;
else return 0;
}
string getName() { return m_Name;}
int getID() { return m_ID; }

private:
string m_Name;
int m_ID;
static int a_SavedID ;
};

#endif
```

## EXAMPLE 2.28 src/statics/static3.cpp

```
#include "static3.h"
#include <iostream>
int Client::a_SavedID(1000);
int main() {
Client cust1("George");
cout << cust1.getID() << endl;
cout << Client::getName() << endl;
}
```

## 8. 基于图 2.8 设计并实现一个 Date 类，需遵循以下限制和建议。

![](img/12fdd2321a174fc4308428425c32fe0d_135_0.png)

### FIGURE 2.8 Date UML 类图

- 每个 Date 必须存储为一个整数，等于自固定基准日期（1000 年 1 月 1 日，或你偏好的其他日期）以来的天数。将该数据成员命名为 m_DaysSinceBaseDate。
- 基准年应作为静态 int 数据成员存储（例如，1000 或 1900）。
- 该类具有一个构造函数和一个 set 函数，带有年、月、日参数。必须使用这三个值来计算从基准日期到给定日期的天数。我们指定了一个名为 ymd2dsbd() 的私有成员函数来为两者执行该计算。
- toString() 函数返回存储日期的表示形式，采用适合显示的标准字符串格式（例如，yyyy/mm/dd）。

这涉及反转前面描述的 ymd2dsbd() 函数中使用的计算。我们指定了一个名为 getYMD() 的私有成员函数来执行该计算。我们还建议为 toString() 函数添加一个参数（bool brief）以提供日期格式的选择。

- 我们指定了一些静态实用函数（例如，leapyear()），它们是静态的，因为它们不影响任何 Date 对象的状态。
- 确定给定年份是否为闰年时，请务必使用正确的规则！
- 创建一个名为 date.h 的文件来存储你的类定义。
- 创建一个名为 date.cpp 的文件，包含 date.h 中声明的所有函数的定义。
- 编写客户端代码来彻底测试你的 Date 类。
- 你的类应以合理的方式处理“无效”日期（例如，年份早于基准年、月份或日期超出范围等）。
- 以下是 setToToday() 的代码，它使用系统时钟来确定今天的日期。你需要 #include <time.h>（来自 C 标准库）才能使用此代码。

```
void Date::setToToday() {
    struct tm *tp = 0;
    time_t now;
    now = time(0);
    tp = localtime(&now);
    set(1 + tp->tm_mon, tp->tm_mday, 1900 + tp->tm_year);
}
```

- getWeekDay() 函数返回与存储日期对应的星期名称。在 toString() 的花哨版本中使用此功能。提示：1900 年 1 月 1 日是星期一。

## EXAMPLE 2.29 src/destructor/demo/thing.h

```
#ifndef THING_H_
#define THING_H_

#include <iostream>
#include <string>
using namespace std;

class Thing {
public:
    Thing(int n) : m_Num(n) {
    }

    ~Thing() {
        cout << "destructor called: "
             << m_Num << endl;
    }

private:
    string m_String;
    int m_Num;
};
#endif
```

示例 2.30 中的客户端代码以各种方式构造多个对象并销毁其中大部分。

## EXAMPLE 2.30 src/destructor-demo/destructor-demo.cpp

```
#include "thing.h"

void function(Thing t) {
    Thing t1(106);
    Thing* tpi = new Thing(107);
    Thing* tp2 = new Thing(108);
    delete tp1;
}

int main() {
    Thing t1(101), t2(102);
    Thing* tp1 = new Thing(103);
    function(t1);
    {
        Thing t3(104);
        Thing* tp = new Thing(105);
    }
    delete tp1;
    return 0;
}
```

### 1 嵌套块/作用域。

以下是该程序的输出。

```
destructor called: 107
destructor called: 106
destructor called: 101
destructor called: 104
destructor called: 103
destructor called: 101
destructor called: 101
destructor called: 101
```

- a 创建了多少个对象但未销毁？
- b 为什么列表中 101 出现了两次？

## 2.16 复习问题

- 1. 描述 `class` 和 `struct` 之间至少一个区别。
- 2. 类作用域与块作用域有何不同？
- 3. 描述两种可以使用 `friend` 函数的情况。
- 4. `static` 数据成员与非 `static` 数据成员有何不同？
- 5. `static` 成员函数与非 `static` 成员函数有何区别？
- 6. 将成员函数声明为 `const` 是什么意思？
- 7. 如果类 `T` 可以具有以下原型的拷贝构造函数，会发生什么（以及为什么）？
- `T::T(T other);`
- 8. 示例 2.31 中标记的一些行存在错误。示例 2.32 中显示的答案有多个选项。

## EXAMPLE 2.31 src/quizzes/constquiz.cpp

```
#include <iostream>

class Point {
public:
Point(int px, int py)
: m_X(px), m_Y(py) {
void set(int nx, int ny) {
    m_X = nx;
    m_Y = ny;
}
void print() const {
    using namespace std;
    cout << "[" << m_X << "," << m_Y << "]";
    mPrintCount++;
}
private:
    int m_X, m_Y;
    int mPrintCount;
};
```

```
int main() {
    Point p(1,1);
    const Point q(2,2);
    p.set(4,4);
    p.print();
    q.set(4,4);
    q.print();
    return 0;
}
```

- 1 ________
- 2 ________
- 3 ________
- 4 ________
- 5 ________
- 6 ________

## EXAMPLE 2.32 src/quizzes/constquiz-questions.txt

- 1. 错误是什么？
- a. 此处不允许。
- b. 此处缺少 m_PointCount，导致编译器错误。
- c. {} 中缺少分号。
- d. 此处缺少 m_PointCount，导致运行时错误。
- e. 没有问题。

- 2. 错误是什么？
- a. 没有问题。
- b. m_PrintCount 需要是 const。
- c. m_PrintCount 需要是 explicit。
- d. 编译器错误 - 无法更改 m_printCount。
- e. m_printCount 需要是 volatile。

- 3. 错误是什么？
- a. 没有问题。
- b. m_PrintCount 需要是 volatile。
- c. m_PrintCount 需要是 const。
- d. m_PrintCount 需要是 mutable。
- e. m_PrintCount 需要是 explicit。

- 4. 错误是什么？
- a. 不能调用 const 成员。
- b. 不能调用非 const 成员。
- c. 没有问题。
- d. Set 需要是 const。
- e. Set 需要是 volatile。

- 5. 错误是什么？
- a. 不能调用 const 成员。
- b. 不能调用非 const 成员。
- c. Set 需要是 volatile。
- d. q 需要是非 const。
- e. Set 需要是 volatile。

- 6. 错误是什么？
- a. 没有问题。
- b. 不能调用非 const 成员。
- c. print 需要是 const。
- d. q 需要是 explicit。
- e. 不能调用 const 成员。

## 9. 找出示例 2.33 中的错误并回答示例 2.34 中的问题。

## EXAMPLE 2.33 src/quizzes/statics-quiz.cpp

```
// widget.h:
class Widget {
public:
Widget(double a, double b);
void print();
static double calculation();
static int widgetCount();

private:
double m_d1, m_d2;
static int m_widgetCount;
};
```

```
// widget.cpp:
Widget::Widget(double a, double b)
: m_d1(a), m_d2(b) {
m_widgetCount ++;
}

static int widgetCount() {
return m_widgetCount;
}

double Widget::calculation() {
return m_d1*2 + m_widgetCount;
}

[ . . . ]
```

## EXAMPLE 2.34 src/quizzes/statics-quiz.txt

1. 示例 2.33 中的代码存在多个问题。
首先是由于缺少 m_widgetCount 的定义而无法链接。如何修复该问题？

- a. widget.h 中类定义内部：
  static int m_widgetCount = 0;

- b. widget.h 中类定义外部：
  static int Widget::m_widgetCount = 0;

- c. widget.cpp：文件顶部
  int Widget::m_widgetCount = 0;

- d. widget.cpp：文件顶部
  static int Widget::m_widgetCount = 0;





- e. widget.cpp 成员初始化列表：
  ```
  Widget::Widget()
  : m_d1(a), m_d2(b), m_widgetCount(0)
  { m_widgetCount ++; }
  }
  ```

- 2. 对于
  static int Widget::widgetCount()
  的声明，这里的 static 是什么意思？
  - a. 函数必须定义在 .cpp 文件中
  - b. 函数只能在静态对象上调用
  - c. 函数必须使用 Widget:: 作用域解析来调用
  - d. 函数名具有文件作用域
  - e. 函数只能访问静态成员

- 3. 对于
  static int Widget::widgetCount()
  的定义，这里的 static 是什么意思？
  - a. 函数只能访问静态成员
  - b. 函数只能在静态对象上调用
  - c. 函数必须使用 Widget:: 作用域解析来调用
  - d. 函数名被导出到链接器
  - e. 函数名未被导出到链接器

- 4. 关于 Widget::calculation() 的定义，我们可以说什么？
  - a. 从静态方法中无法访问 d1 和 d2
  - b. 函数定义前缺少 'static'
  - c. 这没有问题。
  - d. 既是 a 也是 b
  - e. 函数名未被导出到链接器（错误）

# Qt 简介

本章介绍本书其余部分将使用的一些样式指南和命名约定。Qt Core 模块通过使用 Qt 流和日期类的示例和练习进行介绍。

Qt 是一个由类和工具组成的模块化系统，可让您更轻松地编写更小的代码模块。它为 STL 类/类型提供了近乎完全的替代方案，可在比使用 C++/0x 编写的代码更多的编译器上构建/运行，并且无需现代编译器即可支持一些相同的功能。本章解释了如何开始重用 Qt。

在 Qt 源代码存档中，有一组示例和演示。有时我们会引用它们，它们的路径位于 examples/ 或 demos/ 路径前缀下。如果您使用的是 Qt SDK 或在 Linux 上安装的 Qt，可能需要运行包管理器来安装它们。图 3.1 显示了 Qt Creator 欢迎屏幕上的入门页面。

![](img/12fdd2321a174fc4308428425c32fe0d_144_0.png)

图 3.1 Qt Creator 欢迎屏幕

> **注意**
> 附录“C++/Qt 设置”中包含在各种平台上快速设置的一些提示。

## 3.1 样式指南、命名约定

C++ 是一种功能强大的语言，支持多种不同的编程风格。大多数 Qt 程序中使用的编码风格并非“纯粹”的 C++。相反，常见的是组合使用宏和预处理器技巧，以实现一种更高级的动态语言，该语言与 Java 和 Python 有很多共同之处。事实上，为了充分利用 Qt 的强大功能和简洁性，我们已完全放弃标准库。

在任何严肃的协作编程项目中，很可能会有样式指南，以提高所生成代码的可读性、可重用性、可维护性和可靠性。半官方的 Qt 编程样式指南在 [qapistyle] 和 [kdestyle] 中有描述。以下是我们采用的样式指南摘要。

- 名称是字母和数字的序列，第一个字符不能是数字。
- 也可以使用下划线字符 (_)，但我们不鼓励使用该字符，除非是类数据成员。
- 类名以大写字母开头：class Customer
- 函数名以小写字母开头。
- 使用 CamelCase 通过连接单词并大写内部单词开头来形成多单词名称；例如，class MetaDataLoader，void getStudentInfo()
- 常量大写，并最好作为类作用域中的枚举值创建。全局常量和宏通常全部大写。
- 每个类名都应该是名词或名词短语：例如 class LargeFurryMammal。
- 每个函数名都应该是动词或动词短语：例如 processBookOrder()。
- 每个 bool 变量名在 if() 语句中使用时都应产生一个合理的句子近似：例如 bool isQualified。

我们为数据成员采用了修改后的匈牙利表示法，在其中使用通用前缀，以便数据成员在代码中始终清晰可见：

- 数据成员：m_Color, m_Width—前加小写 m_
- 静态数据成员：s_Singleton, s_ObjCount—前加小写 s_

对于每个属性，我们都有相应 getter/setter 的命名约定。

- 非布尔 getter：color() 或 getColor() 1
- 布尔 getter：isChecked() 或 isValid()
- setter：setColor(const Color& newColor)

一致的命名约定大大提高了程序的可读性和可维护性。

### 3.1.1 其他编码标准

以下是一些广泛使用的其他编码标准。请记住，与 Qt 编程最相关的样式仍然是 [qtapistyle]。

1 后者是 Java 风格；前者是 Qt 风格。两种约定都广泛使用。请尝试在代码中始终遵循一种约定。（本书并不保持一致，因为我们希望让您接触不同的约定。）

- C 和 C++ 样式存档²
- 编码标准生成器³

²http://www.chris-lott.org/resources/style/
³http://www.possibility.com/CSc/

## 3.2 Qt Core 模块

Qt 是一个大型库，由几个较小的库（或模块）组成。最流行的模块是

- core，包括 QObject、QThread、QFile、QVariant 等等
- gui，所有从 QWidget 派生的类以及一些相关类
- xml，用于解析和序列化 XML
- sql，用于与 SQL 数据库通信
- phonon，用于播放多媒体文件
- webkit，用于使用嵌入式 Web 浏览器 QtWebkit

除了 core 和 gui 之外，这些模块需要在 qmake 项目文件中“启用”。

例如：

```
QT += xml    # to use the xml module
QT -= gui    # to not use QWidgets
QT += sql    # to use SQL module
```

第 3.2.1 节将介绍一些核心库类。

### 3.2.1 流和日期

在我们之前的几个示例中，您看到了 QTextStream 的实例，其行为与 C++ 标准库的全局 iostream 对象类似。当我们使用它们来方便与标准输入（键盘）和输出（屏幕）进行交互时，我们喜欢给它们起熟悉的名称 cin、cout 和 cerr。我们将这些定义以及一些其他有用函数放入一个命名空间中，以便可以轻松地将其 #include 到任何程序中。

### 示例 3.1 src/qtdot/qtd.h

```
[ . . . ]
namespace qtd {
// declared but not defined:
extern QTextStream cout;
extern QTextStream cin;
extern QTextStream cerr;

// function declarations:
bool yes(QString yesNoQuestion);
bool more(QString prompt);
int promptInt(int base = 10);
double promptDouble();
void promptOutputFile(QFile& outfile);
void promptInputFile(QFile& infile);
};
{ . . . }
```

示例 3.1 声明了类似 iostream 的 QTextStream 对象，示例 3.2 包含这些静态对象所需的定义。

### 示例 3.2 src/qstd/qstd.cpp

```
[ . . . ]
QTextStream qstd::cout(stdout, QIODevice::WriteOnly);
QTextStream qstd::cin(stdin, QIODevice::ReadOnly);
QTextStream qstd::cerr(stderr, QIODevice::WriteOnly);

/* Namespace members are like static class members */
bool qstd::yes(QString question) {
    QString ans;
    cout << QString(" %1 [y/n]? ").arg(question);
    cout.flush();
    ans = cin.readLine();
    return (ans.startsWith("Y", Qt::CaseInsensitive));
}
```

QTextStream 与 Unicode QString 和其他 Qt 类型一起使用，因此在以后的大多数示例中，我们使用它而不是 iostream。示例 3.3 使用 qstd 命名空间中的 QTextStream 对象和函数。它还使用一些 qDate 成员函数，并以多种不同的格式显示日期。

### 示例 3.3 src/qtdio/qtdio-demo.cpp

```
[ . . . ]
#include <qstd.h>

int main() {



```
using namespace qstd;
QDate d1(2002, 4, 1), d2(QDate::currentDate());
int days;
cout << "The first date is: " << d1.toString()
    << "\nToday's date is: "
    << d2.toString("dddd MMMM d, yyyy") << endl;

if (d1 < d2)
    cout << d1.toString("MM/dd/yyyy") << " is earlier than "
        << d2.toString("yyyyMMdd") << endl;

cout << "There are " << d1.daysTo(d2)
    << " days between "
    << d1.toString("MMMM d, yyyy") << " and "
    << d2.toString(Qt::ISODate) << endl;

cout << "Enter number of days to add to the first date: "
    << flush;
days = promptInt();
cout << "The first date was " << d1.toString()
    << "\nThe computed date is "
    << d1.addDays(days).toString() << endl;
cout << "First date displayed in longer format: "
    << d1.toString("dddd, MMMM d, yyyy") << endl;
[ . . . ]
```

您可以在 src 树中的程序目录下构建并运行此程序。示例 3.4 中列出的项目文件通过使用相对路径来查找 qstd 头文件和实现文件。

## 示例 3.4 src/qio/qio.pro

```
CONFIG += debug console
DEFINES += QT_NO_THREAD_DEBUG

CONFIG += moc
INCLUDEPATH += ../qstd
DEPENDPATH += ../qstd

# Input
SOURCES += qtio-demo.cpp qstd.cpp
HEADERS += qstd.h
```

此程序的输出如下。

```
The first date is: Mon Apr 1 2002
Today's date is: Wed January 4, 2006
04/01/02 is earlier than 20060104
There are 1374 days between Apr 01, 2002 and 2006-01-04
Enter number of days to add to the first date: 1234
The first date was Mon Apr 1 2002
The computed date is Wed Aug 17 2005
First date displayed in longer format: Monday, April 01, 2002
```

## 3.3 QtCreator—Qt 编程的集成开发环境（IDE）

QtCreator 是一个跨平台的集成开发环境（IDE），旨在便于开发使用 Qt 的 C++ 应用程序。如您所料，它包含一个出色的 C++ 代码编辑器，提供智能代码补全、使用 Qt Assistant 功能的上下文相关帮助、输入时的错误/警告消息以及快速代码导航工具。此外，可实现拖放式表单布局和设计的 Qt Designer 完全集成到 QtCreator 中。QtCreator 拥有可视化调试器和项目构建/管理工具，以及一些非常实用的代码生成和导航功能。YouTube 上有 QtCreator 教程视频。⁴

如果您仍想使用自己喜欢的 IDE，而它恰好是 Xcode、MS 开发工作室或 Eclipse，那么您就走运了！您可以下载 Qt 集成包，为您喜欢的 IDE 提供与 QtCreator 类似的功能。QtCreator 可以通过从 qt.nokia.com 下载二进制包或源代码包来安装在 Windows、Mac 和 Linux 平台上。⁵ QtCreator 包含在 Qt 软件开发工具包（SDK）中，该工具包包含 Qt 以及您快速开始 Qt 开发所需的一切内容。

QtCreator 使用的项目文件是 qmake .pro 文件。您可以通过在 QtCreator 中创建和/或编辑现有项目文件，完全避免使用命令行工具。

> > **注意**
> > 默认情况下，Qt Creator 会在影子构建目录中导入项目并进行构建。这意味着中间文件和可执行文件不会与源代码放在一起，而是放在其他位置。此外，程序默认从该目录运行。

- http://www.youtube.com/view_play_list?p=22E601663DAF3A14
- http://qt.nokia.com/downloads

要查看/更改项目的构建或运行目录，请选择“项目”模式（图 3.2），然后单击“生成”选项卡以更改 Qt 版本、构建目录或其他生成设置。单击“运行”选项卡以更改运行目录或其他运行设置。

![](img/12fdd2321a174fc4308428425c32fe0d_150_0.png)

图 3.2 Qt Creator 项目模式

## 3.4 练习：Qt 简介

- 1. 编写一个燃油消耗计算器，可在每加仑英里数和每百公里升数之间双向转换。
- 例如，一辆用一加仑（美制）燃料能行驶 34 英里的汽车，行驶 100 公里将消耗 6.92 升燃料。
- 您可以随意使用第 1.11 节中演示的 QInputDialog 和 QMessageBox。

- 2. 要求用户输入出生日期，并计算她当前的年龄。提示：使用 QInputDialog::getText()，将结果从 QString 转换为 QDate，并与 QDate::currentDate() 进行比较。或者，您可以创建一个显示 QDateEdit 的对话框，以便从用户那里获取正确的日期。

## 3.5 复习问题

- 1. 什么是 QTextStream，如何重用它？
- 2. qmake 项目文件中 QT 变量的用途是什么？可能的值有哪些？
- 3. 为什么应该在程序中使用 QTextStream 而不是 iostream？

## 3.5.1 进一步探索

- 1. 访问 Unicode 网站，解释它是什么，以及 QString 支持 Unicode 标准为什么很重要。
- 2. 探索 QTextStream 文档，编写简短程序来测试从文本文件读取数据的各种方式。
- 3. 了解如何使用 QTextStream 支持不同的字符集。

# 列表

只要有可能，您都应该使用列表而不是数组。本章介绍容器，并讨论在列表中分组事物的各种方法以及如何遍历它们。

## 4.1 容器简介

在许多情况下，需要处理对象集合。在 C 等语言中，经典的方法是使用数组（第 21.4 节）来存储此类集合。在 C++ 中，数组被视为有害。

以下是避免在 C++ 中使用数组的几个好理由：

- 编译器和运行时系统都不会检查数组下标，以确保它们在正确范围内。
- 使用数组的程序员有责任编写额外代码来进行范围检查。
- 数组要么大小固定，要么必须使用堆上的动态内存。对于堆数组，程序员有责任确保在所有可能的情况下，数组销毁时内存都能被正确释放。

- 要正确做到这一点，需要深入了解 C++、异常以及在异常情况下会发生什么。
- 向数组插入、前置或追加元素可能是代价高昂的操作（无论是运行时间还是开发人员时间）。

标准库和 Qt 都为程序员提供了能够根据需要安全调整大小并执行范围检查的列表。`std::list` 和 `QList` 是各自库中最基本的泛型容器。它们在接口（客户端代码使用它们的方式）方面相似，但在实现（运行时行为）方面有所不同。两个库还提供了针对特定类型应用程序优化的其他几种泛型容器。

我们使用“泛型容器”这一术语是因为

- 1. **泛型**是接受模板（第 11.1 节）参数的类或函数，因此可以用于不同类型的数据。
- 2. **容器**（第 6.8 节）是可以包含其他对象的对象。

要使用泛型容器，客户端代码必须包含一个回答“容器装什么？”的声明。例如：

```
QList<double> doubleList;
QList<Thing> thingList;
```

QList 支持许多操作。与任何您重用的类一样，我们建议您阅读 API 文档以了解其全部功能。通过单个函数调用，可以以多种方式添加、删除、交换、查询、清除、移动、定位和计数项目。

## 4.2 迭代器

每当您拥有一个对象容器时，迟早都需要遍历容器并对每个单独的对象执行某些操作。**迭代器**是一个对象，它提供对容器中每个元素的间接访问。它专门设计用于在循环中使用。

Qt 支持以下迭代样式：

- Qt 风格 `foreach` 循环，类似于 Perl 和 Python
- Java 1.2 风格迭代器，它始终指向元素之间



- 标准库风格 `ContainerType::iterator`
- 使用容器 getter 的手写 `while` 或 `for` 循环
- `QDirIterator`，用于遍历目录结构中的条目

STL 风格的迭代器比 Java 风格的迭代器更像指针。迭代器与指针之间的一个重要区别是，不存在与指针的空值对应的迭代器值。例如，使用指针在项目集合中搜索某物的函数，如果搜索失败，可以返回空指针。没有相应的、普遍可识别的迭代器值可供返回，以指示基于迭代器的搜索不成功。

> **迭代器模式**
> 
> 提供一种不受类型限制的、按顺序访问集合元素的通用方式的类、函数或编程元素，是迭代器设计模式的一种实现。¹ C++ 迭代器、Java 风格的迭代器和 `foreach` 循环都是迭代器模式的示例。
> 
> Qt 中有许多类为各种类型的数据提供专门的迭代，例如 `QDirIterator`、`QSortFilterProxyModel`、`QTreeWidgetItemIterator` 和 `QDomNodeList`。当引入迭代器时，其定义必须包含足够的信息，以使其能够在容器中从一个项目移动到下一个项目。

第 4.2.1 节演示了 C++ 与 Qt 中可用的各种迭代样式。

### 4.2.1 QStringList 和迭代

对于文本处理，使用字符串列表很有用。`QStringList` 实际上是 `QList<QString>`，因此你可以使用 `QList` 的公共接口。² 此外，`QStringList` 还有一些针对字符串的便捷函数，例如 `indexOf()`、`join()` 和 `replaceInStrings()`。

使用类似 Perl 的 `split()` 和 `join()` 函数，在列表和单个字符串之间转换非常容易。示例 4.1 演示了列表、迭代、`split()` 和 `join()`。

¹我们将在第 7.4 节中更详细地讨论设计模式。

²实际上，`QStringList` 派生自 `QList<QString>`，因此它继承了 `QList` 的整个公共接口。我们将在第 6 章“继承和多态”中讨论派生和继承。

## 示例 4.1 src/containers/lists/lists-examples.cpp

```
#include <QStringList>
#include <QDebug>

/* Some simple examples using QStringList, split, and join */

int main() {
    QString winter = "December, January, February";
    QString spring = "March, April, May";
    QString summer = "June, July, August";
    QString fall = "September, October, November";

    QStringList list;
    list << winter;
    list += spring;
    list.append(summer);
    list << fall;

    qDebug() << "The Spring months are: " << list[1];

    QString allmonths = list.join(", ");
    qDebug() << allmonths;

    QStringList list2 = allmonths.split(", ");
    /* Split is the opposite of join. Each month will have its own element. */
    Q_ASSERT(list2.size() == 12);

    foreach (const QString &str, list) {
        qDebug() << QString("[ %1 ]").arg(str);
    }

    for (QStringList::iterator it = list.begin();
         it != list.end(); ++it) {
        QString current = *it;
        qDebug() << "*[" << current << "]";
    }

    QListIterator<QString> itr(list2);
    while (itr.hasNext()) {
        QString current = itr.next();
        qDebug() << "[" << current << "]";
    }
    return 0;
}
```

- 1 追加运算符 1。
- 2 追加运算符 2。
- 3 追加成员函数。
- 4 从列表到字符串——用逗号分隔符连接。
- 5 如果条件不满足，Q_ASSERTions 将中止程序。
- 6 Qt foreach 循环——类似于 Perl/Python 和 Java 1.5 风格的 for 循环。
- 7 C++ STL 风格的迭代。
- 8 指针风格的解引用。
- 9 Java 1.2 风格的迭代器。
- 10 Java 迭代器指向元素之间。

以下是示例 4.1 的输出：

```
src/containers/lists/./lists
The Spring months are: "March, April, May"
"December, January, February, March, April, May, June, July, August, September,
October, November"
" [December, January, February] "
" [March, April, May] "
" [June, July, August] "
" [September, October, November] "
[ [ "December, January, February" ] ]
[ [ "March, April, May" ] ]
[ [ "June, July, August" ] ]
[ [ "September, October, November" ] ]
{ "December" }
{ "January" }
{ "February" }
{ "March" }
{ "April" }
{ "May" }
{ "June" }
{ "July" }
{ "August" }
{ "September" }
{ "October" }
{ "November" }
/src/containers/lists>
```

Qt 试图适应有各种习惯和风格的程序员。例如，QList::Iterator 只是 QList::iterator 的 typedef（别名），提供了两种引用 STL 风格迭代器类的不同方式。QListIterator 和 QMutableListIterator 类提供 Java 风格的迭代器，它们指向列表元素 _之间_，并使用 previous() 和 next() 访问特定元素。

### 4.2.2 QDir、QFileInfo、QDirIterator

**目录**，有时也称为**文件夹**，是文件的容器。因为目录还可以包含其他目录，所以它具有自然的**树**结构。目录还可以包含**符号链接**（称为**软链接**），它们指向其他文件或目录。软链接是一种引用，可用于大多数处理文件或目录的操作，以替代名称或路径。

Qt 提供了几种与平台无关的遍历目录树的方式。QDir 和 QFileInfo 类使你能够获取目录内容列表，然后获取每个条目的信息。示例 4.2 显示了一个递归函数，它使用这些类来访问目录中选定的项目。它可以确定某个项目是文件、目录还是软链接，并根据参数选择适当地处理该项目。第一个参数标识要遍历的目录。第二个参数确定函数是否应该递归进入其在目录中找到的任何子目录。第三个参数确定函数是否应该处理其在目录中找到的软链接。此特定函数的主要目标是定位 mp3 文件并将其路径添加到列表中。

## 示例 4.2 src/iteration/whyteator/recurseadddir.cpp

```
[ ... ]
void recursiveAddDir(QDir d, bool recursive=true, bool symlinks=false ) {
    d.setSorting( QDir::Name );
    QDir::Filters df = QDir::Files | QDir::NoDotAndDotDot;
    if (recursive) df |= QDir::Dirs;
    if (not symlinks) df |= QDir::NoSymLinks;
    QStringList qsl = d.entryList(df, QDir::Name | QDir::DirsFirst);
    foreach (const QString &entry, qsl) {
        QFileInfo finfo(d, entry);
        if (finfo.isDir()) {
            QDir sd(finfo.absoluteFilePath());
            recursiveAddDir(sd);
        } else if (finfo.completeSuffix()=="mp3")
            addMp3File(finfo.absoluteFilePath());
    }
}
{ ... }
```

## 1 非可重用部分

示例 4.3 中列出的应用程序重用 QDirIterator，用更少的代码行完成相同的事情。

## 示例 4.3 src/iteration/diriterator/diriterator.cpp

```
[ ... ]
int main(int argc, char *argv[]) {
    QCoreApplication app(argc, argv);
    QDir dir = QDir::current();
    if (app.arguments().size() > 1) {
        dir = app.arguments()[1];
    }
    if (!dir.exists()) {
        cerr << dir.path() << " does not exist!" << endl;
        usage();
        return -1;
    }
    QDirIterator qdi(dir.absolutePath(),
        QStringList() << "*.mp3",
        QDir::NoSymLinks | QDir::Files,
        QDirIterator::Subdirectories );
    while (qdi.hasNext()) {
        addMp3File(qdi.next());
    }
}
{ ... }
```

这两个应用程序之间有一个重要区别。在示例 4.2 中，对特定于项目的函数 addMp3File() 的调用发生在管理迭代的函数 recursiveAddDir() 的定义内部，严重限制了该函数的可重用性。在示例 4.3 中，QDirIterator 管理迭代。对 addMp3File() 的调用发生在 QDirIterator 的客户端代码（main()）中，因此不会对该类的可重用性产生任何影响。在适当的位置使用迭代器模式可以使你的代码更简单、更易于重用。

## 4.3 关系

当某些类型的对象之间存在一对一或一对多的对应关系时，我们使用各种连接线在 UML 类图中描述它们之间的关系。

在图 4.1 中，连接类的线表达了它们之间的特定关系。

![](img/12fdd2321a174fc4308428425c32fe0d_159_0.png)

图 4.1 一对多关系

在此图描述的上下文中，可以有多个 Person 实例为正好一个 Employer 工作。这可以通过关系两端的多重性说明符来表示：Employer 端为 1，Person 端为 *。* 采用其正则表达式定义，“0 或多个”（第 14.3 节）。

重新审视图 2.6，当你从雇主的角度看待公司时，会揭示另一组关系。图 4.2 显示了三种关系。





![](img/12fdd2321a174fc4308428425c32fe0d_160_0.png)

图 4.2 雇主眼中的公司

- 1. `Employer` 和 `Position` 之间存在 **组合** 关系（实心菱形）。它表示 `Employer` 拥有或 *管理* `Position`，且 `Position` 不应在没有 `Employer` 的情况下存在。

- 2. 从 `Employer` 到其员工存在 **聚合** 关系（空心菱形）。`Employer` 将一组 `Person` 分组，并在工作时间让他们做事情。在聚合关系中，两端对象的生命周期互不相关。

- 3. `Person` 和 `Position` 之间存在双向 **关联**。关联是一种双向关系，不指定对象之间的实现、所有权或管理。`Person` 中可能没有实际指向其 `Employer` 的指针，因为可以通过其 `Position` 并调用 `Position::getEmployer()` 来计算。尽管图表显示 `Person` 和 `Position` 之间是 1:1 关系，但一个 `Person` 可能持有多个 `Position`，或者一个 `Employer` 可能为相同的 `Position` 雇佣许多 `Person`。如果你想描述能够处理此类情况的系统，则此关联的基数应为多对多。

### 4.3.1 关系总结

你已了解三种关系：

- *关联*（仅用于导航）
- *聚合*（不带管理的包含）
- *组合*（带管理的包含）

组合关系是一种强关系，也描述了父子关系和（受管理的）容器-包含关系。此外，每种关系可以具有以下属性：

- **基数**—可以是一对一、一对多或多对多。通常，线段末端的数字（1、1..5、*）指定此属性。
- **可导航性**—可以是单向或双向。单向关系在类之间的线段上可能带有箭头而不是菱形。

图 4.3 展示了使用包含和单向关系的示例。

![](img/12fdd2321a174fc4308428425c32fe0d_161_0.png)

## 图 4.3 书籍与页面

在此图中，Book 是 Page 指针的（受管理的）容器，此外，页面具有其自身的导航关系。也许读者（或浏览器）将从直接导航链接到相邻页面和目录中受益。这些都是单向关系，因此你可以显示三个自指箭头，图表也不会不正确。

对于 m_pages 关系，图中未显示反向关系，因此这可以描述单向或双向包含关系。如果 Page 需要导航到其包含的 Book 对象，则应在图中更清楚地说明方向性。你可以通过标记关系的另一端，和/或向 Page 类添加 m_Book 属性来实现这一点。

## 4.4 练习：关系

- 1. 在这些练习中，你将根据图 4.2 大致实现一些关系。该图仅是一个起点。要完成作业，你需要向类中添加一些成员。
  - a. 实现一个 `Employer::findJobs()` 函数，返回所有开放 Position 的列表。
  - b. 实现一个 `Person::apply(Position*)` 函数，调用 `Employer::hire()`，如果成功，则返回与 `hire()` 相同的结果。
  - c. 为了使事情更有趣，让 `Employer::hire()` 函数有一半的时间随机返回 `false`。
  - d. 对于返回就业信息的 `person` 方法，请务必处理 `Person` 尚未就业的情况，并返回有意义的内容。
  - e. 在客户端代码中创建更多测试 `Employer` 对象（银河帝国和反抗军联盟）、`Person` 对象（达斯·维德、C3PO、数据人位）和 `Position` 对象（TIE 战斗机飞行员、协议机器人、舰长）。
  - f. 在类 `Person` 中定义 `static QList<Person*> s_unemploymentLine`，并确保所有没有工作的人都在其中。
  - g. 编造一些有趣的求职场景，并运行程序以确定它们是否成功。

- 2.
  - a. 图 4.4 描述了一个 `Contact` 系统的模型。`ContactList` 可以派生自或重用任何你喜欢的 Qt 容器，只要它支持列出的操作即可。
    - `getPhoneList(int category)` 接受一个值，用于与 Contact 的 category 成员进行比较以进行选择。它返回一个 `QStringList`，包含每个选定 `Contact` 的姓名和电话号码，由制表符分隔："\t"。
    - `getMailingList()` 具有类似的选择机制，并返回一个包含地址标签数据的 `QStringList`。

*我们在第 13 章“模型和视图”中讨论模型和视图。目前，我们将管理应用程序信息（但不包括获取、显示或传输该信息）的数据结构称为模型。

![](img/12fdd2321a174fc4308428425c32fe0d_163_0.png)

图 4.4 联系人

b. 编写一个生成随机 `Contact` 对象的 `ContactFactory` 类。示例 4.4 包含一个重要提示。

## 示例 4.4 src/containers/contact/testdriver.cpp

```
[ . . . ]
void createRandomContacts(ContactList& cl, int n=10) {
    static ContactFactory cf;
    for (int i=0; i<n; ++i) {
        cf >> cl;
    }
}
```

1 将一个 Contact 添加到联系人列表中。

生成随机姓名/地址有多种方法。一种方法是让 `ContactFactory` 创建典型的名、姓、街道名、城市名等列表。4 当需要生成 `Contact` 时，它可以从每个列表中随机选取一个元素，添加随机生成的地址号码、邮政编码等。我们在第 1.13.3 节中演示了 `random()` 函数的使用。

c. 编写客户端代码来测试你的类。特别是，客户端代码应生成一些随机联系人。之后，它应测试两个查询方法（`getPhoneList()` 和 `getMailingList()`），以确保它们返回正确的子列表。将原始列表和查询结果打印到标准输出。通过列出原始 `ContactList` 与查询结果中的元素数量来总结结果。

> *垃圾邮件是姓名的绝佳来源——只需浏览你的垃圾邮件文件夹，从邮件标头或邮件正文中提取姓名即可。我们在 Dist 目录中提供了一个垃圾邮件姓名的入门列表。

## 4.5 复习问题

- 1. 列出三个 `QStringList` 有用的应用场景。

- 2. 如何将 `QStringList` 转换为 `QString`？你可能想要这样做的原因是什么？

- 3. 如何将 `QString` 转换为 `QStringList`？你可能想要这样做的原因是什么？

- 4. 什么是迭代器模式？举三个例子。

- 5. 绘制一个包含三个或更多类的 UML 图，并确保图中表示所有这些不同类型的关系。
  - 聚合和组合
  - 一对一和一对多
  - 单向和双向

类应代表现实世界的概念，关系应尝试代表现实。写几段文字解释你的图中为什么存在每种关系。

- 6. 组合和聚合有什么区别？

- 7. 阅读 `QList` 的 API 文档，找出向列表添加元素的三种不同方法。

- 8. 列出 `QStringList` 中存在但 `QList` 中没有的三个方法。

- 9. 为什么 `QList` 既有 `iterator` 又有 `Iterator`？它们之间有什么区别？

- 10. 讨论 Qt 或 STL 容器类相对于数组的优缺点。

- 11. 讨论 `QList` 声明的语法。<尖括号> 中应该包含什么？为什么有必要？

- 12. 为什么 Qt 支持如此多不同种类的迭代器？

- 13. `QFile` 和 `QFileInfo` 有什么区别？





# 函数

本章讨论函数重载、函数调用解析、默认/可选参数、临时变量及其创建时机、引用参数和返回值，以及内联函数的要点。

C++中的函数与其他语言中的函数和子程序类似。然而，C++函数支持某些语言中不具备的许多特性，因此在此讨论它们是有价值的。

## 5.1 重载函数

如第1.5节所述，函数的**签名**由其名称和参数列表组成。在C++中，返回类型*不*属于签名的一部分。

您已了解C++允许**重载**函数名称。请回顾，如果函数名称在给定作用域内有多个含义，则该函数名称被重载。当给定作用域内的两个或多个函数具有相同的名称但不同的签名时，就会发生重载。另请回顾（第1.5节），在同一作用域中拥有相同签名但不同返回类型的两个函数是错误的。

## 函数调用解析

当对给定作用域内的重载函数进行函数调用时，C++编译器会根据参数确定调用哪个版本的函数。为此，必须在参数的数量和类型与重载函数中恰好一个函数的签名之间找到匹配。为了签名匹配的目的，Type和typedef参数匹配。

这是编译器为确定调用哪个重载函数所采取的步骤序列。

- 1. 如果与某个函数完全匹配，则调用它。
- 2. 否则，通过标准类型提升进行匹配（第19.6节）。
- 3. 否则，通过转换构造函数或转换运算符进行匹配（第2.12节）。
- 4. 否则，通过省略号(...)进行匹配（第5.11节）（如果找到）。
- 5. 否则，报告错误。

示例5.1展示了一个包含六个成员函数的类，每个函数都有独特的签名。请记住，每个成员函数都有一个额外的隐式参数：this。参数列表后面的关键字const保护宿主对象（由this指向）免受函数操作的影响，并且是其签名的一部分。

```cpp
EXAMPLE 5.1 src/functions/function.call.cpp

[ ... ... ]

class SignatureDemo {
public:
    SignatureDemo(int val) : m_Val(val) {}
    void demo(int n)
    {
        cout << m_Val << "\t" << "demo(int)" << endl;
    }
    void demo(int n) const
    {
        cout << m_Val << "\t" << "demo(int) const" << endl;
    }
/*   void demo(const int& n)
    {
        cout << m_Val << "\t" << "demo(int&)" << endl; */
void demo(short s)
{
    cout << m_Val << "\t" << "demo(short)" << endl;
}
void demo(float f)
{
    cout << m_Val << "\t" << "demo(float)" << endl;
}
void demo(float f) const
{
    cout << m_Val << "\t" << "demo(float) const" << endl;
}
void demo(double d)
{
    cout << m_Val << "\t" << "demo(double)" << endl;
}
private:
    int m_Val;
};
```

- 1. 基于const-ness重载。
- 2. 与前一个函数冲突。

示例5.2包含一些客户端代码，用于测试SignatureDemo中的重载函数。

EXAMPLE 5.2 src/functions/function-call.cpp

```cpp
[...]
int main() {
    SignatureDemo sd(5);
    const SignatureDemo csd(17);
    sd.demo(2);
    csd.demo(2);       1
    int i = 3;
    sd.demo(i);
    short s = 5;
    sd.demo(s);
    csd.demo(s);       2
    sd.demo(2.3);      3
    float f(4.5);
    sd.demo(f);
    csd.demo(f);
    //csd.demo(4.5);
    return 0;
}
```

- 1. 调用const版本。
- 2. 非const short无法调用，因此需要提升为int才能调用const int版本。
- 3. 这是double，而不是float。

输出应类似于以下内容：

```
6       demo(int)
7       demo(int) const
8       demo(int)
9       demo(short)
10      demo(int) const
11      demo(double)
12      demo(float)
13      demo(float) const
```

### 5.1.1 练习：重载函数

- 1. 尝试示例5.1。首先取消第三个成员函数的注释并进行编译。
- 2. 尝试在`main()`结束之前取消以下行的注释：
   `// csd.demo(4.5);`
   发生了什么？解释错误消息。
- 3. 在构建此应用程序时，请注意编译器关于未使用参数的警告。尝试删除编译器提到的函数头中所有未使用的参数名称。（不要删除参数类型。）然后重新构建应用程序并观察编译器输出。这是通知编译器您不打算使用某些参数的好方法。您可以在第15.2节中以更有说服力的方式看到这种技术的应用。
- 4. 添加其他函数调用和`demo()`函数的其他变体。
   解释每个结果。

## 5.2 可选参数

## 默认（可选）参数

函数参数可以具有默认值，从而使其成为可选参数。可选参数的默认值可以是常量表达式或不涉及局部变量的表达式。

带有默认参数的参数必须是参数列表中最右侧（尾随）的参数。带有默认值的尾随参数可以在函数调用中省略。相应的参数将使用默认值进行初始化。

从函数的角度来看，如果缺少一个参数进行调用，则该参数必须对应列表中的最后一个参数。如果缺少两个参数，则它们必须对应列表中的最后两个参数（以此类推）。

由于可选参数说明符适用于函数的接口，因此如果声明保存在单独的头文件中，它应与声明而非函数的定义放在一起。带有默认参数的函数可以以多种方式调用。如果函数的所有参数都是可选的，则可以不带参数调用该函数。声明带有n个可选参数的函数可以被视为声明n+1个函数的缩写方式——每种可能的调用方式对应一个函数。

在示例5.3中，Date类的构造函数有三个参数；每个参数都是可选的，默认值为0。

EXAMPLE 5.3 src/functions/date.h

[ ... ... ]

class Date {
public:
    Date(int d = 0, int m = 0, int y = 0);
    void display(bool eoln = true) const;

private:
    int m_Day, m_Month, m_Year;

};

[ ... ... ]

示例5.4中显示的构造函数定义与通常情况相同；无需在那里指定默认参数。如果提供的任何参数的值为0，它将被替换为从当前日期推导出的合理值。

EXAMPLE 5.4 src/functions/date.cpp

```cpp
#include <QDate>
#include "date.h"
#include <iostream>
```

```cpp
Date::Date(int d, int m, int y)
: m_Day(d), m_Month(m), m_Year(y) {
    static QDate currentDate = QDate::currentDate();
    if (m_Day == 0) m_Day = currentDate.day();
    if (m_Month == 0) m_Month = currentDate.month();
    if (m_Year == 0) m_Year = currentDate.year();
}
```

```cpp
void Date::display(bool eoln) const {
    using namespace std;
    cout << m_Year << "/" << m_Month << "/" << m_Day;
    if (eoln)
        cout << endl;
}
```

1 我们仅使用Qt的QDate类来获取当前日期。

EXAMPLE 5.5 src/functions/date-test.cpp

```cpp
#include "date.h"
#include <iostream>

int main() {
    using namespace std;
    Date d1;
    Date d2(15);
    Date d3(23, 8);
    Date d4(19, 11, 2003);

    d1.display(false);
    cout << '\t';
    d2.display();
    d3.display(false);
    cout << '\t';
    d4.display();
    return 0;
}
```

示例5.5表明，通过定义默认值，您实际上是在重载函数。函数的不同版本执行相同的代码，但为后面的参数传递不同的值。

因此，如果您在2011年5月14日运行此程序，它应显示以下输出：

```
src/functions> gmake
src/functions> make
[ compiler linker messages ]
src/functions> ./functions
2011/5/14 2011/5/15
2011/8/23 2003/11/19
src/functions>
```

## 5.3 运算符重载

关键字`operator`在C++中用于为运算符符号（如+、-、*、/和&=）定义新含义。为运算符符号添加新含义是重载的一种专门形式。重载运算符为调用函数提供了更紧凑的语法，从而产生更易读的代码（假设运算符以通常理解的方式使用）。

在C++中，可以重载几乎所有现有的运算符符号。例如，假设您想定义一个类`Complex`来表示复数。1 要指定如何对这些对象执行基本算术运算，可以重载四个算术运算符符号。此外，还可以重载插入符号`<<`，以便它使用更精简的（恕我直言）接口。

1 复数集合包含所有形式为a + bi的数，其中a和b是实数，i是-1的平方根。由于该集合包含b = 0的此类数字，这表明实数是复数的子集。

复数最初是为了描述类似x^2 - 6x + 25 = 0的方程的解而引入的

使用求根公式，您可以轻松确定该方程的根为3 + 4i和3 - 4i。





示例 5.6 展示了一个包含成员和非成员运算符的类定义。

## 示例 5.6 src/complex/complex.h

```
#include <iostream>
using namespace std;

class Complex {
    // binary nonmember function declarations
    friend ostream& operator<<(ostream& out, const Complex& c);
    friend Complex operator-(const Complex& c1, const Complex& c2);
    friend Complex operator*(const Complex& c1, const Complex& c2);
    friend Complex operator/(const Complex& c1, const Complex& c2);

public:
    Complex(double re = 0.0, double im = 0.0);

    // binary member function operators
    Complex& operator+=(const Complex& c);
    Complex& operator-=(const Complex& c);

    Complex operator+(const Complex& c2);

private:
    double m_Re, m_Im;
};
```

- 1 默认构造函数和转换构造函数。
- 2 这应该是一个非成员友元，就像其他非变异运算符一样。

示例 5.6 中声明的所有运算符都是二元运算符（接受两个操作数）。对于成员函数，只有一个形式参数，因为第一个（左侧）操作数是隐式的：*this。成员运算符的定义在示例 5.7 中显示。

## 示例 5.7 src/complex/complex.cpp

```
{ . . . }
Complex& Complex::operator+=(const Complex& c) {
    m_Re += c.m_Re;
    m_Im += c.m_Im;
    return *this;
}

Complex Complex::operator+(const Complex& c2) {
	return Complex(m_Re + c2.m_Re, m_Im + c2.m_Im);
}

Complex& Complex::operator-=(const Complex& c) {
	m_Re -= c.m_Re;
	m_Im -= c.m_Im;
	return *this;
}
```

示例 5.8 显示了非成员友元函数的定义。它们像普通全局函数一样定义。

## 示例 5.8 src/complex/complex.cpp

```
[ . . . ]

ostream& operator<<(ostream& out, const Complex& c) {
	out << '(' << c.m_Re << ', ' << c.m_Im << ')' ;
	return out;
}

Complex operator-(const Complex& c1, const Complex& c2) {
	return Complex(c1.m_Re - c2.m_Re, c1.m_Im - c2.m_Im);
}
```

我们现在已用 C++ 代码表达了定义四种代数运算的数学规则。这些细节被封装和隐藏，因此客户端代码无需处理它们。示例 5.9 展示了一些用于演示和测试 Complex 类的客户端代码。

## 示例 5.9 src/complex/complex-test.cpp

```
#include "complex.h"
#include <iostream>

int main() {
	using namespace std;
	Complex c1(3.4, 5.6);
	Complex c2(7.8, 1.2);
	cout << c1 << " + " << c2 << " = " << c1 + c2 << endl;
	cout << c1 << " - " << c2 << " = " << c1 - c2 << endl;
	Complex c3 = c1 * c2;
	cout << c1 << " * " << c2 << " = " << c3 << endl;
	cout << c3 << " / " << c1 << " = " << c3 / c1 << endl;
	cout << c3 << " / " << c1 << " = " << c3 / c1 << endl;
	cout << c3 << " / " << c1 << " = " << c3 / c1 << endl;
	return 0;
}
```

以下是示例 5.9 中程序的输出。

```
(3.4, 5.6) + (7.8, 1.2) = (11.2, 6.8)
(3.4, 5.6) - (7.8, 1.2) = (-4.4, 4.4)
(3.4, 5.6) * (7.8, 1.2) = (19.8, 47.76)
(19.8, 47.76) / (7.8, 1.2) = (3.4, 5.6)
(19.8, 47.76) / (3.4, 5.6) = (7.8, 1.2)
```

## 成员运算符与全局运算符

如您所见，可以将运算符重载为成员函数或全局函数。您首先注意到的主要区别是它们的调用方式。特别是，成员函数运算符要求左操作数是一个对象。相比之下，全局函数允许对任一操作数进行相同类型的类型转换。

示例 5.10 说明了为什么 Complex::operator+() 更适合作为非成员函数。

## 示例 5.10 src/complex/complex-conversions.cpp

```
#include "complex.h"

int main() {
    Complex c1 (4.5, 1.2);
    Complex c2 (3.6, 1.5);

    Complex c3 = c1 + c2;
    Complex c4 = c3 + 1.4;
    Complex c5 = 8.0 + c4;
    Complex c6 = 1.2 + c4;
}
```

- 1 右操作数被提升。
- 2 左操作数被提升。
- 3 错误：成员运算符的左操作数不会被提升。

运算符重载有一些限制。只有内置运算符可以被重载。无法为诸如 $ " * 等不已具有运算符定义的符号引入定义。此外，虽然可以为内置运算符定义新含义，但不能更改其结合性和优先级。

可以重载所有内置二元和一元运算符，除了以下这些：

- 三元条件运算符 `testExpr ? valueIfTrue : valueIfFalse`
- 作用域解析运算符 `::`
- 成员选择运算符 `.` 和 `.*`

> **提示**
> 这是一个记住哪些运算符可以重载的方法。如果符号中包含点号（.），则可能不允许重载。

> **注意**
> 允许重载逗号运算符，但不建议在您成为 C++ 专家之前这样做。

您可以在第 19.1 节中找到运算符符号及其特性的完整表格。

**注意**

可以为内置运算符符号定义新含义，以便它可以与不同类型的操作数一起使用。但 *不可能* 更改内置运算符符号的结合性或优先级。

### 5.3.1 练习：运算符重载

- 1. 通过为加法、减法、乘法、除法和各种比较添加重载运算符，继续开发 Fraction 类。在每种情况下，参数都应为 const Fraction。编写客户端代码来测试您的新运算符。

- 2. 为了有用，Fraction 对象应能与其他类型的数字交互。扩展 Fraction 的定义，使问题 1 中解决方案的运算符也适用于 int 和 double。例如，应清楚如何正确求值 frac + num。您将如何处理表达式 num + frac，其中 frac 是分数，num 是 int？编写客户端代码来测试您的新函数。

- 3. 向 Complex 类添加算术和比较运算符。编写客户端代码来测试您扩展的类。

## 5.4 按值传递参数

默认情况下，C++ 参数按值传递。调用函数时，会为每个参数对象创建一个临时（局部）副本并将其放在程序堆栈上。函数内部只操作局部副本，调用块中的参数对象不受这些操作的影响。函数返回时，所有临时堆栈变量都会被销毁。思考值参数的一个有用方法是：值参数只是由函数调用时指定的相应参数对象的副本初始化的局部变量。示例 5.11 进行了简短演示。

## 示例 5.11 src/functions/summit.cpp

```
#include <iostream>

int summit(int num) {
    int sum = 0;
    for ( ; num ; --num)
        sum += num;
    return sum;
}

int main() {
    using namespace std;
    int n = 10;
    cout << n << endl;
    cout << summit(n) << endl;
    cout << n << endl;
    return 0;
}
```

## 输出：

10
55
10

- 1 参数被减至 0。
- 2 看看 summit() 对 n 做了什么。

如果将指针传递给函数，该指针的临时副本会放在堆栈上。对该指针的更改不会影响调用块中的指针。例如，临时指针可能被赋予不同的值（参见示例 5.12）。

## 示例 5.12 src/functions/pointerparam.cpp

```
#include <iostream>
using namespace std;

void messAround(int* ptr) {
    *ptr = 34;
    ptr = 0;
}

int main() {
    int n(12);
    int* pn(&n);
    cout << " n = " << n << "\tpn = " << pn << endl;
    messAround(pn);
    cout << " n = " << n << "\tpn = " << pn << endl;
    return 0;
}
```

## 输出：

```
n = 12 pn = 0xbffff524
n = 34 pn = 0xbffff524
```

- 1. 更改所指向的值。
- 2. 更改 ptr 存储的地址。最好不要解引用此指针！
- 3. 初始化一个 int。
- 4. 初始化一个指向 n 的指针。
- 5. 看看 messAround() 更改了什么。

输出显示了指针 pn 的十六进制值和 n 的值，以便毫无疑问地了解函数操作更改了什么。

> **注意**
> 总结：
> - 当对象按值传递给函数时，会创建该对象的副本。
> - 副本被函数视为局部变量。
> - 函数返回时，副本会被 **销毁**。

## 5.5 按引用传递参数

大型对象，或具有昂贵拷贝构造函数的对象，不应按值传递，因为创建副本会不必要地消耗机器周期和时间。在 C 语言中，可以通过传递指向对象的指针来避免复制对象；然而，使用指针



与使用对象需要不同的语法。此外，指针的意外误用可能导致数据损坏，进而引发难以查找和修复的运行时错误。在 C++（以及 C99）中，你可以按引用传递，这种机制提供与按指针传递相同的性能。使用对象时，这允许使用 (.) 运算符间接访问成员。

**引用参数** 只是一个作为其他东西别名的参数。要将参数声明为引用，请在类型名和参数名之间放置 & 字符。

函数的引用参数由调用函数时传递的实际参数初始化。该参数必须是，与任何引用一样，一个非 const 左值。对函数中非 const 引用参数的更改会导致用于初始化该参数的参数对象发生更改。此功能可用于定义函数，此类函数通常最多只能返回一个值，但会导致多个参数对象发生更改，从而有效地使函数能够返回多个值。示例 5.13 展示了如何将引用参数与整数一起使用。

### 示例 5.13 src/reference/swap.cpp

```
#include <iostream>
using namespace std;

void swap(int& a, int& b) {
    int temp = a;
    cout << "Inside the swap() function:\n"
         << " address of a: " << &a
         << " address of b: " << &b
         << " address of temp: " << &temp << endl;
    a = b;
    b = temp;
}

int main() {
    int n1 = 25;
    int n2 = 38;
    int n3 = 71;
    int n4 = 82;
    cout << "Initial values:\n"
         << " address of n1: " << &n1
         << " address of n2: " << &n2
         << " value of n1: " << n1
         << "\n\t\\tvalue of n2: " << n2
         << "\naddress of n3: " << &n3
         << "\t\\taddress of n4: " << &n4
         << "\n\\tvalue of n3: " << n3
         << "\t\\t\\tvalue of n4: " << n4
         << endl;
    cout << "\nMaking the first call to swap() " << endl;
    swap(n1,n2);
    cout << "After the first call to swap():\n"
         << "\taddress of n1: " << &n1
         << "\t\\taddress of n2: " << &n2
         << "\n\\tvalue of n1: " << n1
         << "\t\\t\\tvalue of n2: " << n2
         << endl;
    cout << "\nMaking the second call to swap() " << endl;
    swap(n3,n4);
    cout << "After the second call to swap():\n"
         << "\taddress of n3: " << &n3
         << "\t\\taddress of n4: " << &n4
         << "\n\\tvalue of n3: " << n3
         << "\t\\t\\tvalue of n4: " << n4 << endl;
    return 0;
}
```

此程序中有额外的输出语句，以帮助跟踪重要变量的地址。

初始值：
n1 的地址: 0xbffff3b4           n2 的地址: 0xbffff3b0
n1 的值: 25                      n2 的值: 38
n3 的地址: 0xbffff3ac            n4 的地址: 0xbffff3a8
n3 的值: 71                      n4 的值: 82

最初，程序栈可能类似于图 5.1 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_180_0.png)

图 5.1 第一个 swap() 调用之前

随着程序的执行，你会看到如下输出：

```
Making the first call to swap()
Inside the swap() function:
address of a: 0xbffff3b4 address of b: 0xbffff3b0
address of temp: 0xbffff394
```

当引用被传递给函数时，压入栈中的值是地址，而不是右值。从底层实现来看，按引用传递非常类似于按指针传递。此时栈可能类似于图 5.2。

![](img/12fdd2321a174fc4308428425c32fe0d_181_0.png)

图 5.2 第一个 swap() 内部

```
After the first call to swap():
address of n1: 0xbffff3b4 address of n2: 0xbffff3b0
value of n1: 38 value of n2: 25
Making the second call to swap()
Inside the swap() function:
```

图 5.3 显示了打印上述行后的栈状态。

![](img/12fdd2321a174fc4308428425c32fe0d_181_1.png)

图 5.3 第二个 swap() 内部

```
address of a: 0xbffff3ac         address of b: 0xbffff3a8
address of temp: 0xbffff394
After the second call to swap():
address of n3: 0xbffff3ac      address of n4: 0xbffff3a8
value of n3: 82 value of n4: 71
```

swap() 函数在第一次调用时实际操作的是 n1 和 n2，在第二次调用时操作的是 n3 和 n4。

按引用传递语法提供了按指针传递的替代方案。从底层实现来看，它使用指针实现且不会复制值。按指针传递与按引用传递的主要区别在于：使用指针时必须对其解引用，而使用引用时可以像访问被引用实体一样访问它。

> **按指针传递还是按引用传递？**
> 
> 当有选择时，通常更倾向于使用引用而不是指针，因为这可以减少程序员意外损坏内存的位置。只有在需要管理对象（创建、销毁、添加到托管容器）时，才需要对指针进行操作，而这些例程通常可以封装为成员函数。

## 5.6 指向 const 的引用

将引用参数声明为 const 会告诉编译器确保函数不会尝试更改该对象。对于大于指针的对象，指向 const 的引用是值参数的高效替代方案，因为不会复制数据。示例 5.14 包含三个函数，每个函数以不同的方式接受参数。

### 示例 5.14 src/const/reference/constref.cpp

```
#include <QString>

class Person {
public:
    void setNameV( QString newName ) {
        newName = " Smith";
        m_Name = newName;
    }

    void setNameCR( const QString& newName ) {
        // newName += " Python";
        m_Name = newName;
    }

    void setNameR( QString& newName ) {
        newName += " Dobbs";
        m_Name = newName;
    }

private:
    QString m_Name;
}

#include <QDebug>

int main() {
    Person p;
    QString name( "Bob" );
    p.setNameCR( name );
    // p.setNameR( "Monty" );
    p.setNameCR( "Monty" );
    p.setNameV( "Connie" );
    p.setNameR( name );
    qDebug() << name;
}
```

- 1. 更改即将被销毁的临时对象。
- 2. 错误：无法更改 const&。
- 3. 更改原始 QString。
- 4. 未创建临时对象。
- 5. 错误：无法转换为 QString&。
- 6. char* 转换为临时对象并按 const 引用传递。
- 7. 创建临时 QString #1 以将 char* 转换为 QString。按值传递时会创建临时 #2。
- 8. 未创建临时对象。

## 5.7 函数返回值

有些函数在完成其设计任务时会返回一个值。临时返回对象的空间通常是一个寄存器（如果能放下），但有时是分配在栈上的对象。临时返回对象在执行 return 语句时初始化，并存在足够长的时间以供包含函数调用的任何表达式使用。它通常是函数局部对象的副本，或是由 return 语句中的表达式构造的对象。

## 5.8 从函数返回引用

有时设计函数以返回引用会很有用。例如，这使得可以像这样链式操作：

```
cout << thing1 << thing2 << thing3 ... ;
```

引用返回（尤其是 *this）用于为成员函数提供左值行为。

与引用参数一样，可以通过指定其别名对象为 const 来保护引用返回。

示例 5.15 捕获了引用返回的精髓。

### 示例 5.15 src/reference/maxi.cpp

```
#include <iostream>
using namespace std;
int& maxi(int& x, int& y) {
    return (x > y) ? x : y;
}
int main() {
    int a = 10, b = 20;
    maxi(a, b) = 5;      1
    maxi(a, b) += 6;     2
    ++maxi(a, b);        3
    cout << "a = " << a << '\t' << b << endl;
    return 0;
}
```

### 输出：

17   5

- 1 将值 5 赋给 b。
- 2 将 a 增加 6，a 现在是 16。
- 3 将 a 增加 1。

如 main() 函数所示，函数 maxi() 的引用返回值使表达式 maxi(a,b) 成为可修改的左值。

> 注意
> 小心不要让函数返回指向临时（局部）对象的引用。稍加思考就能明白这一限制的原因：当函数返回时，其局部变量会被销毁。

```
int& max(int i, int j) {
    int retval = i > j ? i : j;
    return retval;
}
```

如果你运气好，像前面这样的代码可能会生成编译器警告，但（不幸的是）编译器不将其视为错误。以下是较新版本 C++ 给出的警告。

```
badmax.cpp:4: warning: reference to local variable 'retval' returned
```

示例 5.16 展示了一个更实际的引用返回优势示例，该示例为向量定义了一些常用运算符。

## 5.9 基于 const 的重载

const 会更改成员函数的签名。这意味着函数可以基于 const 性进行重载。示例 5.16 是一个自制向量类的示例，其成员函数以这种方式重载。





## 示例 5.16 src/const/overload/constoverload.h

```cpp
#ifndef CONSTOVERLOAD_H
#define CONSTOVERLOAD_H

#include <iostream>

class Point3 {
public:
    friend std::ostream& operator<<(std::ostream& out, const Point3& v);
    Point3(double x = 0, double y = 0, double z = 0);
    double& operator[] (int index);
    const double& operator[] (int index) const;
    Point3 operator+(const Point3& v) const;
    Point3 operator-(const Point3& v) const;
    Point3 operator*(double s) const;

private:
    static const int cm_Dim = 3;
    double m_Coord[cm_Dim];
};

#endif
```

- 1. 3 维点（double 类型）。
- 2. 基于 const 性重载。
- 3. 标量乘法。

运算符函数定义如示例 5.17 所示。

### 示例 5.17 src/const/overload/constoverload.cpp

```cpp
[ ... ]

const double& Point3::operator[] (int index) const {
    if ((index >= 0) && (index < cm_Dim))
        return m_Coord[index];
    else
        return zero(index);
}

double& Point3::operator[] (int index) {
    if ((index >= 0) && (index < cm_Dim))
        return m_Coord[index];
    else
        return zero(index);
}
[ . . . . ]
```

两个函数体完全相同这一事实值得深思。如果 index 在范围内，每个函数都返回 m_Coord[index]。那么它们之间有什么区别呢？重要的是要理解，该运算符的非 const 版本的行为与示例 5.15 中的函数 maxi() 非常相似。

### 5.9.1 练习：基于 const 重载

- 1. 在示例 5.18 中，编译器可以根据对象的 const 性，区分对 operator[] 的 const 版本和非 const 版本的调用。

### 示例 5.18 src/const/overload/constoverload-client.cpp

```cpp
#include "constoverload.h"
#include <iostream>

int main() {
    using namespace std;
    Point3 pt1(1.2, 3.4, 5.6);
    const Point3 pt2(7.8, 9.1, 6.4);
    double d;

    d = pt2[2];              1
    cout << d << endl;
    d = pt1[0];              2
    cout << d << endl;
    d = pt1[3];              3
    cout << d << endl;
    pt1[2] = 8.7;            4
    cout << pt1 << endl;
    // pt2[2] = 'd';
    cout << pt2 << endl;

    return 0;
}
```

1 ________

2 ________

3 ______

4 ______

每个注释调用的是哪个运算符？

- 2. 最后一行赋值为什么被注释掉了？

## 5.10 内联函数

为了避免与函数调用相关的开销（即，创建包含参数副本或引用参数地址以及返回地址的栈帧），C++ 允许你将函数声明为内联。这种声明是对编译器的请求，即用函数的完全展开代码替换每个对该函数的调用。例如：

```cpp
inline int max(int a, int b) {
 return a > b ? a : b;
}
```

```cpp
int main(){
 int temp = max(3,5);
 etc....
}
```

编译器可以像下面这样用 max 的展开代码进行替换。

```cpp
int main() {
 int temp;
 {
 int a = 3;
 int b = 5;
 temp = a > b ? a : b;
 }
 etc......
 }
```

如果函数被反复调用（例如，在大循环中），内联函数可以显著提升性能。内联函数的代价是可能会使编译后的代码变大，从而在运行时占用更多内存。对于被多次调用的小函数，这种内存影响较小，而潜在的性能提升可能很大。

关于内联是否会提升程序性能，并没有简单的答案。这很大程度上取决于编译器的优化设置。这也很大程度上取决于程序的性质。它是否大量使用处理器？它是否大量使用系统内存？它是否花费大量时间与慢速设备（例如输入和输出）交互？这些问题的答案会影响是否内联的问题，我们将此留给更高级的主题来讨论。要了解这一问题的复杂性概览，请访问 Marshall Cline 的 FAQ Lite 网站。2

内联函数与 #define 宏类似，但有一个重要区别：#define 宏的替换过程由预处理器处理，预处理器本质上是一个文本编辑器。内联函数的替换过程由编译器处理，编译器会进行适当的类型检查，并以更智能的方式执行操作。我们将在下一节详细讨论这一点。

### 关于内联函数的一些规则

- 内联函数必须在调用之前定义。（仅声明不够。）
- 内联定义在任何源代码模块中只能出现一次。
- 如果类成员函数的定义出现在类定义内部，则该函数是隐式内联的。

如果函数太复杂，或者编译器选项被切换，编译器可能会忽略内联指令。大多数编译器拒绝内联包含以下一个或多项的函数：

- while、for、do ... while 语句
- switch 语句
- 超过一定行数的代码

如果编译器确实拒绝内联函数，它将其视为普通函数并生成常规函数调用。

2 http://www.parashift.com/c++-faq-lite/inline-functions.html

### 5.10.1 内联与宏展开

宏展开是一种通过预处理器指令将代码放置为内联的机制：

```cpp
#define MACRO_ID expr
```

这与 `inline` 函数不同。

宏展开对参数不提供类型检查。它本质上是一个编辑操作：每个 `MACRO_ID` 的出现都被 `expr` 替换。在宏中仔细使用括号是必要的，以避免优先级错误，但括号无法解决与宏相关的所有问题，如示例 5.19 所示。由宏引起的错误可能导致奇怪（且不明确）的编译器错误，或者更危险地，导致无效结果。示例 5.19 演示了后一种情况。

### 示例 5.19 src/functions/inline.cpp

```cpp
// Inline functions vs macros

#include <iostream>
#define BADABS(X) ( (X) < 0 ? -(X) : X )
#define BADSQR(X) (X * X)
#define BADCUBE(X) (X * (X) * (X)

using namespace std;

inline double square(double x) {
    return x * x ;
}

inline double cube(double x) {
    return x * x * x ;
}

inline int absval(int n) {
    return (n >= 0) ? n : -n;
}

int main() {
    cout << "Comparing inline and #define\n" ;
    double t = 30.0;
    int i = 8, j = 8, k = 8, n = 8;
    cout << "\nBADSQR(t + 8) = " << BADSQR(t + 8)
<< "\nsquare(t + 8) = " << square(t + 8)
<< "\nBADCUBE(++i) = " << BADCUBE(++i)
<< "\ni = " << i
<< "\ncube(++j) = " << cube(++j)
<< "\nj = " << j
<< "\nBADABS(++k) = " << BADABS(++k)
<< "\nk = " << k
<< "\nabsval(++n) = " << absval(++n)
<< "\nn = " << n << endl;
}
```

以下是其输出。

```
Comparing inline and #define

BADSQR(t + 8) = 278
square(t + 8) = 1444
BADCUBE(++i) = 1100
i = 11
cube(++j) = 729
j = 9
BADABS(++k) = 10
k = 10
absval(++n) = 9
n = 9
```

BADSQR(t+8) 给出错误结果，因为

```
= BADSQR(t + 8)
= (t + 8 * t + 8)        (preprocessor)
= (30.0 + 8 * 30.0 + 8)  (compiler)
= (30 + 240 + 8)         (runtime)
= 278
```

然而，更令人担忧的是 BADCUBE 和 BADABS 产生的错误，它们都有足够的括号来防止 BADSQR 中发生的那种错误。

以下是 BADCUBE(++i) 发生的情况。

```
= BADCUBE(++i)
= ((++i) * (++i) * (++i) // left associativity
= ((10) * (10)) * (11)
= 1100
```

一般来说，应避免使用代码替换宏。大多数严肃的 C++ 程序员认为它们是有害的。预处理器宏主要用于以下情况：

- 1. 在头文件周围使用 #ifdef/#define/#endif 包装以避免多重包含
- 2. 使用 #ifdef/#else/#endif 有条件地编译代码的某些部分而非其他部分
- 3. __FILE__ 和 __LINE__ 宏用于调试和性能分析

作为一条规则，应使用内联函数而不是宏来进行代码替换。这条规则的例外是 Qt 宏的使用，这些宏将代码插入使用某些 Qt 类的程序中。不难理解为什么一些 C++ 专家对 Qt 使用宏持怀疑态度。

## 5.11 具有可变长度参数列表的函数

在 C 和 C++ 中，可以定义参数列表以省略号 (...) 结尾的函数。省略号使调用者能够指定参数的数量和类型。这样的函数通常来自 <stdio.h>：

```cpp
int printf(char* formatStr, ...)
```

这种灵活的机制允许诸如下面的调用：

```cpp
printf("Eschew Obfuscation!\n");
printf("%d days hath %s\n", 30, "September");
```

要定义使用省略号的函数，需要包含 cstdarg 库，它将一组用于访问参数列表中项目的宏添加到 std 命名空间。参数列表中必须至少有一个省略号以外的参数。通常名为 ap（参数指针）的 va_list 类型变量用于遍历未命名参数列表。宏

```
va_start(ap, p)
```

其中 p 是列表中最后一个命名参数，初始化 ap 使其指向第一个未命名参数。宏

```
va_arg(ap, typename)
```





返回 ap 指向的参数，并使用类型名（即，通过 sizeof）来确定为查找下一个参数而应迈出的步长。宏 va_end(ap) 必须在处理完所有未命名参数后调用。它会清理未命名参数的栈，并确保函数终止后程序行为正常。

示例 5.20 展示了如何使用这些特性。

```
EXAMPLE 5.20 src/ellipsis/ellipsis.cpp

#include <cstdarg>
#include <iostream>
using namespace std;

double mean(int n ...) {
    va_list ap;
    double sum(0);
    int count(n);
    va_start(ap, n);
    for (int i = 0; i < count; ++i) {
        sum += va_arg(ap, double);
    }
    va_end(ap);
    return sum / count;
}

int main() {
    cout << mean(4, 11.3, 22.5, 33.7, 44.9) << endl;
    cout << mean(5, 13.4, 22.5, 123.45, 421.33, 525.353) << endl;
}
```

- 1. 第一个参数是参数的数量。
- 2. 依次指向每个未命名参数。
- 3. 现在，ap 指向第一个未命名参数。
- 4. 在返回前进行清理。

## 5.12 练习：加密

- 1. 示例 5.16 为 Point3 类声明但未实现三个运算符。为这三个运算符添加实现，并在客户端代码中添加测试。

- 2. 在本练习中，你将复用 <cstdlib>（附录 B，“标准头文件”）中的 random() 函数。
random() 生成 0 到 RAND_MAX（通常设置为 2147483647）范围内的伪随机整数。
编写一个函数

int myRand(int min, int max);

该函数返回 min 到 max - 1 范围内的伪随机 int。

- 3. 编写函数

QVector<int> randomPerm(int n, unsigned key);

该函数使用 myRand() 函数（以 key 为种子）生成数字 0, ..., n 的一个排列。

- 4. 加密和隐私变得越来越重要。思考加密的一种方式是：你从一段文本字符串开始，将其传递给一个或多个转换函数。这些转换的结果是一段加密文本字符串，你可以更安全地传输或存储它。加密字符串的接收者随后将转换函数的逆运算应用于加密文本字符串（即，解密它），并获得原始字符串的副本。加密字符串的发送者必须与接收者共享一些信息，以允许对字符串进行解密（即，一个密钥）。以下练习探讨了转换函数的几种简单设计。这些练习利用了这样一个事实：random() 返回的值序列完全由初始值（种子）决定，因此是可重复的。

- a. 编写函数

QString shift(const QString& text, unsigned key);

shift() 通过调用 srand() 使用参数 key 设置随机函数的种子。对于给定字符串 text 中的每个字符 ch，将下一个伪随机 int 加到 ch 的编码上，生成一个移位字符。然后将移位字符放入新字符串的相应位置。当 text 的所有字符都处理完毕后，shift() 返回新字符串。

当将一个随机 int 加到字符的编码上时，必须进行“模 n”加法，其中 n 是所使用的底层字符集中的字符数量。对于本练习，你可以假设正在使用 ASCII 字符集，它包含 128 个字符。

- b. 接下来要编写的函数是

QString unshift(const QString& crypttext, unsigned key);

此函数逆转前一练习中描述的过程。

- c. 编写代码来测试你的 shift() 和 unshift() 函数。

- d. 加密的另一种方法（可以与前面描述的方法结合）是对给定字符串的字符进行排列（改变顺序）。编写函数

QString permute(const QString& text, unsigned key);

该函数使用 randomPerm() 函数生成原始字符串 text 字符的一个排列。

- e. 编写函数

QString unpermute(const QString& sorttext, unsigned key);

该函数逆转前面描述的 permute() 函数的操作。

- f. 编写代码来测试你的 permute() 和 unpermute() 函数。

- g. 编写代码来测试将 shift() 和 permute() 应用于同一字符串，然后再应用 unpermute() 和 unshift()。

- 5. 实现一个 Crypto 类，封装前面练习中的函数。你可以使用图 5.4 所示的 UML 图来入门。

![](img/12fdd2321a174fc4308428425c32fe0d_196_0.png)

图 5.4 Crypto UML 图

m_OpSequence 是一个由字符 'p' 和 's' 组成的 QString，分别代表 permute() 和 shift()。encrypt() 函数按照这些函数在 m_OpSequence 字符串中出现的顺序，将它们应用于给定字符串。示例 5.21 包含一些用于测试你的类的代码。

EXAMPLE 5.21 src/functions/crypto-client.cpp

```
#include <QTextStream>
#include "crypto.h"

int main() {
    QTextStream cout(stdout);
    QString str1 ("asdfghjkl;QWERTYUIOP{}|1234566*(_+zxcvnm,.. /?"),
            str2;
    cout << "Original string: " << str1 << endl;
    cout << "length: " << str1.length() << endl;
    QString seqstr("pspap");
    ushort key(12579);
    Crypt crypt(key, seqstr);
    str2 = crypt.encrypt(str1);
    cout << "Encrypted string: " << str2 << endl;
    cout << "Recovered string: " << crypt.decrypt(str2) << endl;
}
```

加密主题将在 17.1.4 节中再次讨论，该节介绍了一个执行加密哈希的 Qt 类。

## 5.13 复习问题

- 1. 函数声明和函数定义有什么区别？

- 2. 为什么默认参数说明符出现在声明中而不在定义中？

- 3. 解释为什么在同一作用域中存在两个具有相同签名但不同返回类型的函数是错误的。

- 4. 对 *分数* 对象重载算术符号（+ - * /）时，哪种更好：成员函数还是非成员全局运算符？请解释你的答案。

- 5. 对于重载左修改运算符（如 = 和 +=），哪种更好：成员函数运算符还是（非成员）全局运算符？

- 6. 解释按值传递和按引用传递的区别。为什么会使用其中一种而不是另一种？

- 7. 解释预处理器宏和内联函数的区别。

# 继承和多态

本章介绍相关概念，并展示如何在 C++ 类之间定义继承关系的一些示例。重写方法、`virtual` 关键字和简单示例展示了多态的工作原理。

## 6.1 简单派生

**继承**是所有面向对象语言都支持的一种特定的类组织方式。它使类能够以多种不同的方式**共享**代码，并利用类之间的自然关系。它还可以使设计良好的类更具可重用性。

要使用继承，你将一组相关类的共同特征放在一个**基类**中，然后从中**派生**出其他更专业的类。每个**派生类**都继承基类的所有成员，并可根据需要重写或扩展每个基类函数。从共同基类继承可以显著简化派生类，并且在使用某些设计模式时，可以消除冗余代码。事实上，在消除一组相关类中重复代码块的过程中，继承有时本身就会被提出。

**提示**

包含重复的相同或相似代码片段的软件容易出错且难以维护。如果程序中允许重复代码，则很难跟踪所有重复项。

代码经常出于各种原因需要更改。如果你需要更改一段已重复多次的代码，你必须找到所有重复项，并将更改应用到每个重复项上，或者仔细选择哪些必须更改。很有可能至少会遗漏一个重复项，或者预期的更改不会正确地应用到所有重复项上。

**重构**是在不改变软件底层行为的情况下改进其设计的过程。重构的一个步骤涉及将相似代码块替换为对可重用函数的调用。

我们通过一个简单的示例来演示继承。基类 `Student` 应该包含所有学生共有的属性。为了本示例，我们保持了属性列表简短，但你可以轻松想象其他可能合适的属性。

我们从 `Student` 派生了两个类，用于描述特定类型的学生。第一个派生类 `Undergrad` 仅包含特定于本科生的属性。第二个派生类 `GradStudent` 仅包含特定于研究生的属性。图 6.1 所示的 UML 图描述了这些关系。

井号（#）位于 `Student::m_Year` 之前，表示 `m_Year` 是该类的受保护成员。回顾一下，类的 `protected` 成员可被派生类的成员函数访问。`Student` 的其他数据成员是 `private`，因此对派生类的成员函数来说是 `inaccessible` 的。开放三角形箭头（指向基类）表示类继承。该箭头也称为**泛化**，因为它从更具体的（派生）类指向更通用的（基）类。派生类也称为基类的**子类**。





![](img/12fdd2321a174fc4308428425c32fe0d_200_0.png)

## 图 6.1 继承的 UML 图

示例 6.1 显示了三个类的定义。

## 示例 6.1 src/derivation/qmono/student.h

```
#ifndef STUDENT_H
#define STUDENT_H

#include <QString>

class Student {
public:
    Student(QString nn, long id, QString major, int year = 1);
    ~Student() {}
    QString getClassName() const;
    QString toString() const;

private:
    QString m_Name;
    QString m_Major;
    long m_StudentId;

protected:
    int m_Year;
    QString yearStr() const;
};

class Undergrad: public Student {
public:
    Undergrad(QString name, long id, QString major, int year, int sat);
    QString getClassName() const;
    QString toString() const;

private:
    int m_SAT; // Scholastic Aptitude Test score total.
};

class GradStudent : public Student {
public:
    enum Support { ta, ra, fellowship, other };
    GradStudent(QString mm, long id, QString major,
                int yr, Support support);

    QString getClassName() const;
    QString toString() const;

protected:
    static QString supportStr(Support sup);

private:
    Support m_Support;
};

#endif // #ifndef STUDENT_H
```

每个派生类的**类头**指定其派生的基类以及所使用的派生种类。在此我们使用 `public` 派生。1 这三个类都有一个名为 `getClassName()` 的函数和一个名为 `toString()` 的函数。派生类中这两个函数的版本**重写**了相应的基类函数。每个这样的派生类函数必须具有与其重写的基类函数相同的签名和返回类型。示例 6.2 定义了 `Student` 的成员函数。

1 第 22.4 节讨论了三种派生：public、protected 和 private。

## 示例 6.2 src/derivation/qmono/student.cpp

```
[ . . . ]
#include <QTextStream>
#include "student.h"
Student::Student(QString nn, long id, QString major, int year)
  : m_Name(nn), m_Major(major), m_StudentId(id), m_Year(year) {}
QString Student::getClassName() const {
  return "Student";
}
QString Student::toString() const {
  QString retval;
  QTextStream os(&retval);
  os << "[" << getClassName() << "]"
     << " name: " << m_Name
     << " id: " << m_StudentId
     << " year: " << yearStr()
     << " Major: " << m_Major;
  return retval;
}
```

1 将内容写入流并返回其字符串。

Undergrad 的成员函数在示例 6.3 中定义。很明显，Undergrad::toString() 必须生成一个字符串，该字符串除了包含其自身数据 m_SAT（综合学术能力测试分数）外，还包含 Student 数据。2 牢记 Student 的数据成员是私有的，解决此问题的方法是让 Undergrad::toString() 调用公共函数 Student::toString()。因此，封装得以保留，职责得到合理分配：Student 负责 Student 数据，Undergrad 负责 Undergrad 数据。

## 示例 6.3 src/derivation/qmono/student.cpp

```
[ . . . ]
Undergrad::Undergrad(QString name, long id, QString major,
                     int year, int sat)
  : Student(name, id, major, year), m_SAT(sat)
{
}

QString Undergrad::getClassName() const {
  return "Undergrad";
}

QString Undergrad::toString() const {
  QString result;
  QTextStream os(&result);
  os << Student::toString()
     << " \n[SAT: "
     << m_SAT
     << " ]\n";
  return result;
}
```

- 1 基类对象被视为派生对象的子对象。类成员和基类都必须按照它们在类定义中出现的顺序进行初始化。
- 2 调用基类版本。
- 3 然后添加特定于 Undergrad 的项目。

## 基类的成员初始化

因为每个 `Undergrad` 都是一个 `Student`，每当你创建一个 `Undergrad` 对象时，你也必须创建并初始化一个 `Student`。此外，你必须调用 `Student` 构造函数来初始化任何派生对象的 `Student` 部分。

在构造函数的成员初始化器中，你可以将基类名称视为派生类的隐式成员。

- * 它首先被初始化，*在*派生类成员初始化之前。
- * 如果你不指定如何初始化基类，则调用其默认构造函数。
- * 如果没有基类默认构造函数，编译器将报告错误。

查看 Undergrad 构造函数的签名。参数列表包含 Student 私有数据成员的值，因此 Undergrad 成员函数不可能为这些值赋值。进行这些赋值的唯一方法是将这些值传递给 Student 构造函数，该构造函数不是私有的。

GradStudent 有一些你需要正确处理的附加功能，如示例 6.4 所示。

## 示例 6.4 src/derivation/qmono/student.cpp

```
[ . . . ]
GradStudent::GradStudent(QString nn, long id, QString major, int yr,
                         Support support) : Student(nn, id, major, yr),
                         m_Support(support) { }
QString GradStudent::toString() const {
    return QString("*%1%2%3 |%4*")
        .arg(Student::toString())
        .arg("\n [Support: ")
        .arg(supportStr(m_Support));
}
```

- 1 另一种 QString 风格。
- 2 调用基类版本。
- 3 然后添加特定于 GradStudent 的项目。

## 扩展

在两个派生类版本的 toString() 中，在处理派生类属性之前，我们显式调用 Student::toString()，它提供了（私有）基类属性。每个派生类版本的 toString() 都扩展了 Student::toString() 的功能。

值得重复的是，由于 Student 的大多数数据成员都是私有的，你需要一个非私有的基类函数（例如 toString()）来让派生类访问私有基类数据成员。派生类对象不能直接访问 Student 的私有成员，即使它包含这些成员。这种安排肯定需要一些时间来适应！

### 6.1.1 继承客户端代码示例

GradStudent 是一个 Student，其含义是 GradStudent 对象可以在任何可以使用 Student 对象的地方使用。示例 6.5 所示的客户端代码创建了一些实例，并直接以及通过指针间接地对 GradStudent 和 Undergrad 实例执行操作。

## 示例 6.5 src/derivation/qmono/student-test.cpp

```
#include <QTextStream>
#include "student.h"

static QTextStream cout(stdout);

void finish(Student* student) {
    cout << "\nThe following "
         << student->getClassName()
         << " has applied for graduation.\n "
         << student->toString() << "\n";
}

int main() {
    Undergrad us("Frodo Baggins", 5562, "Ring Theory", 4, 1220);
    GradStudent gs("Bilbo Baggins", 3029, "History", 6, GradStudent::fellowship);
    cout << "Here is the data for the two students:\n";
    cout << gs.toString() << endl;
    cout << us.toString() << endl;
    cout << "\nHere is what happens when they finish their studies:\n";
    finish(us);
    finish(gs);
    return 0;
}
```

要构建此应用程序，请按如下方式使用 qmake 和 make：

```
src/derivation/qmono> qmake -project
src/derivation/qmono> qmake
src/derivation/qmono> make
```

## 然后按如下方式运行：

```
src/derivation/qmono> ./qmono
Here is the data for the two students:
[Student] name: Bilbo Baggins; Id: 3029; Year: graduate student; Major: History
[Support: fellowship]

[Student] name: Frodo Baggins; Id: 5562; Year: senior; Major: Ring Theory
[SAT: 1220]
```

当他们完成学业时会发生以下情况：

以下 Student 已申请毕业。

```
[Student] name: Frodo Baggins; Id: 5562; Year: senior; Major: Ring Theory
```

以下 Student 已申请毕业。

```
[Student] name: Bilbo Baggins; Id: 3029; Year: graduate student; Major: History
src/derivation/qmono>
```

在 finish() 函数中，参数 student 是一个基类指针。无论 student 指向什么类型的对象，调用 student->toString() 都会调用 Student::toString()。但是，例如，如果 student 指向一个 GradStudent，输出消息中应该提到 fellowship。此外，你应该在 toString() 消息中看到 [GradStudent]，但你没有。

对间接函数调用使用运行时绑定将更合适，以确定每个对象适合哪个 toString()。

由于其 C 语言根源，C++ 有一个编译器，它试图出于性能原因在编译时绑定函数调用。使用继承和基类指针时，编译器无法知道它正在操作什么类型的对象。在没有运行时检查的情况下，可能会调用不合适的函数。C++ 要求使用特殊关键字来启用通过指针和引用的函数调用的运行时绑定。该关键字是 **虚**，它启用了 **多态**，将在下一节中解释。

1 如果输出在这里显示 [GradStudent] 就好了。





### 6.1.2 练习：简单派生

- 1. 构建并运行第 6.1 节和第 6.1.1 节中描述的 Student 应用程序。然后从 Undergrad 构造函数中删除基类初始化器。描述并解释当你尝试构建应用程序时会发生什么。

- 2. 修改客户端代码，使其使用消息框进行输出，而不是标准输出。

- 3. 修改应用程序，使 finish() 函数检查任何 Undergrad 学生的年级，并给出更合适的消息。例如，大一、大二或大三学生申请毕业是没有意义的。GradStudents 应该如何处理？

## 6.2 带多态的派生

我们现在介绍面向对象编程的另一个强大特性：多态。示例 6.6 与前一个示例只有一个重要区别：在基类定义中使用关键字 virtual。

### 示例 6.6 src/derivation/qpoly/student.h

```
[ ... ]
class Student {
public:
    Student(QString nn, long id, QString major, int year = 1);
    virtual ~Student() {}
    virtual QString getClassName() const;
    QString toString() const;

private:
    QString m_Name;
    QString m_Major;
    long m_StudentId;

protected:
    int m_Year;
    QString yearStr() const;
};
```

- 1 我们在此处添加了关键字 virtual。
- 2 我们在此处也添加了 virtual。
- 3 这也应该是 virtual。

向至少一个成员函数添加关键字 virtual 会创建一个 **多态类型**。virtual 函数称为 **方法**。这种术语与 Java 中的用法一致，在 Java 中，成员函数默认就是“方法”。示例 6.7 再次显示了相同的客户端代码。

### 示例 6.7 src/derivation/qpoly/student-test.cpp

```
#include <QTextStream>
#include "student.h"

static QTextStream cout (stdout);

void finish (Student* student) {
    cout << "\nThe following "
         << student->getClassName()
         << " has applied for graduation.\n "
         << student->toString() << "\n";
}

int main() {
    Undergrad us("Frodo Baggins", 5562, "Ring Theory", 4, 1220);
    GradStudent gs("Bilbo Baggins", 3029, "History", 6, GradStudent::fellowship);
    cout << "Here is the data for the two students:\n";
    cout << gs.toString() << endl;
    cout << us.toString() << endl;
    cout << "\nHere is what happens when they finish their studies:\n";
    finish(&us);
    finish(&gs);
    return 0;
}
```

当你运行这个略有更改的程序时，你会得到以下输出：

```
Here is the data for the two students:
[GradStudent] name: Bilbo Baggins; Id: 3029; Year: graduate student; Major: History [Support: fellowship]
[Undergrad] name: Frodo Baggins; Id: 5562; Year: senior; Major: Ring Theory [SAT: 1220 ]
```

当他们完成学业时会发生以下情况：

以下 Undergrad 已申请毕业。
[Undergrad] name: Frodo Baggins; Id: 5562; Year: senior; Major: Ring Theory
以下 GradStudent 已申请毕业。
[GradStudent] name: Bilbo Baggins; Id: 3029; Year: graduate student; Major: History

[GradStudent] 和 [Undergrad] 现在出现在输出中，因为 getClassName() 是 virtual。但是，finish() 对 GradStudent 的输出仍然存在问题。Support 部分缺失。

使用多态时，通过指针和引用对方法的间接调用在运行时解析。这称为动态绑定或运行时绑定。方法的直接调用（不通过指针或引用）由编译器解析。这称为静态绑定或编译时绑定。

在此示例中，当 finish() 接收 GradStudent 对象的地址时，student->toString() 调用 Student 版本的函数。但是，当 Student::toString() 通过 this（基类指针）间接调用 getClassName() 时，这是一个虚方法调用，在运行时绑定。

在 C++ 中，动态绑定是一个必须使用关键字 virtual 启用的选项。

> **注意**
> 因为“this”在构造函数执行期间正在初始化（或在析构函数执行期间被销毁），因此在这些条件下指望运行时绑定正常工作是不合理的。特别是，因为虚表（运行时绑定所必需的）可能由构造函数不完全设置（或可能由析构函数部分或完全销毁），因此在从构造函数或析构函数内部调用 this 的任何方法时，编译时绑定将决定调用哪个方法——就好像根本没有 virtual 关键字一样。正如 Scott Meyers [Meyers] 喜欢说的：“从构造函数或析构函数来看，虚方法不存在。”

- * 缺少 SAT 分数。
- ‡ 缺少奖学金。

**注意**
一般来说，如果一个类有一个或多个虚函数，它也应该有一个虚析构函数。这是因为在操作多态对象集合时，通常通过基类指针删除对象，这会导致对析构函数的间接调用。如果析构函数不是虚的，编译时绑定将决定调用哪个析构函数，并可能导致派生对象销毁不完整。

### 6.2.1 练习：带多态的派生

- 1. 向 `Student` 类定义中 `toString()` 的声明添加关键字 virtual。然后构建并运行该程序并解释结果。

- 2. 充当计算机，预测示例 6.8 到示例 6.12 中所示程序的输出。然后编译并运行程序以检查你的答案。

### 示例 6.8 src/polymorphic1.cc

```
#include <iostream>
using namespace std;

class A {
public:
    virtual ~A() { }
    virtual void foo() {
        cout << "A's foo()" << endl;
        bar();
    }
    virtual void bar() {
        cout << "A's bar()" << endl;
    }
};

class B: public A {
public:
    void foo() {
        cout << "B's foo()" << endl;
        A::foo();
    }
    void bar() {
        cout << "B's bar()" << endl;
    }
};

int main() {
    B bobj;
    A *aptr = &bobj;
    aptr->foo();
    cout << "-------------" << endl;
    A aobj = *aptr;
    aobj.foo();
    cout << "-------------" << endl;
    aobj = bobj;
    aobj.foo();
    cout << "-------------" << endl;
    bobj.foo();
}
```

### 示例 6.9 src/polymorphic2.cc

```
#include <iostream>
using namespace std;

class A {
public:
    virtual void foo() {
        cout << "A's foo()" << endl;
    }
};

class B: public A {
public:
    void foo() {
        cout << "B's foo()" << endl;
    }
};

class C: public B {
public:
    void foo() {
        cout << "C's foo()" << endl;
    }
};

int main() {
    C cobj;
    B *bptr = &cobj;
    bptr->foo();
    A* apr = &cobj;
    apr->foo();
}
```

### 示例 6.10 src/derivation/exercise/Base.h

```
[ ... ]
class Base
{
public:
    Base();
    void a();
    virtual void b();
    virtual void c(bool condition=true);
    virtual ~Base();
};

class Derived : public Base {
public:
    Derived();
    virtual void a();
    void b();
    void c();
};
[ ... ]
```

### 示例 6.11 src/derivation/exercise/Base.cpp

```
[ ... ]
Base::Base()
{
    cout << "Base::Base() " << endl;
    a();
    c();
}

void Base::c(bool condition) {
    cout << "Base::c()" << endl;
}

void Base::a() {
    cout << "Base::a()" << endl;
    b();
}

void Base::b() {
    cout << "Base::b()" << endl;
}

Derived::Derived() {
    cout << "Derived::Derived() " << endl;
}

void Derived::a() {
    cout << "Derived::a()" << endl;
    c();
}

void Derived::b() {
    cout << "Derived::b()" << endl;
}

void Derived::c() {
    cout << "Derived::c()" << endl;
}
[ . . . ]
```

### 示例 6.12 src/derivation/exercise/main.cpp

```
[ . . . ]
int main (int argc, char** argv) {
    Base b;
    Derived d;

    cout << "Objects Created" << endl;
    b.b();
    cout << "Calling derived methods" << endl;
    d.a();
    d.b();
    d.c();
    cout << "... via base class pointers..." << endl;
    Base* bp = &d;
    bp->a();
    bp->b();
    bp->c();
    //d.c(false);
}
[ . . . ]
```

## 6.3 从抽象基类派生

考虑图 6.2，它显示了动物王国一小部分的继承图。我们用它来解释抽象类和具体类之间的区别。**抽象**基类用于封装**具体**派生类的共同特征。抽象类不能被实例化。尽管如此，这种方案对于组织极其复杂的生物世界的积累知识非常有用且高效。例如，灵长类是具有某些额外特征的哺乳动物，人科是一种特定的灵长类，大猩猩是具有某些额外特征的人科，等等。

![](img/12fdd2321a174fc4308428425c32fe0d_214_0.png)

图 6.2 动物分类学

具体类代表一种特定的实体——真正存在的东西（即，可以实例化）。例如，当你在树林里行走时，你永远不会遇到一只完全由食肉目（Carnivora）或猫科（Felidae）称谓描述的真实活体动物。你可能会，取决于你在哪里行走，找到一只狮子、一只暹罗猫或一只普通家猫（*家猫 Felis silvestris*）。但是，在具体世界中，没有人科（Hominidae，即基类）的实例不是某个特定物种的实例。如果生物学家发现一个不符合现有物种定义的具体实例，那么该生物学家可以定义并命名一个新物种并成名。





总而言之，更一般的类别（class、order、family、subfamily）是无法在具体世界中实例化的抽象基类。它们是由人们发明的，用于帮助对具体类（species）进行分类和组织。

## 返回编程

起初，为一个没有具体表现形式的抽象概念定义类可能看起来违反直觉。但类是函数和数据的分组，是实现某些组织和复用的有用工具。对事物进行分类，使人类和计算机的世界变得更简单、更易于管理。

在学习设计模式并开发框架和类库的过程中，你通常会设计继承树，其中只有叶子节点可以实例化，而所有内部节点都是抽象的。

抽象基类是无法或不适合实例化的类。类中用于告诉编译器强制执行此规则的特征有：

- 至少具有一个纯虚函数。
- 没有公共构造函数。

图 6.3 显示了一个带有纯虚函数的抽象 `Shape` 类示例。

![](img/12fdd2321a174fc4308428425c32fe0d_215_0.png)

图 6.3 形状 UML 图

在 UML 图中，抽象类的名称采用斜体表示。

纯虚函数的声明语法如下：

```
virtual returnType functionName(parameterList) = 0;
```

示例 6.13 显示基类定义。

```
EXAMPLE 6.13 src/derivation/shape1/shapes.h

[ . . . ]

class Shape {
public:
    virtual double area() = 0;
    virtual QString getName() = 0;
    virtual QString getDimensions() = 0;
    virtual ~Shape() {}
};
```

- 1. 抽象基类。
- 2. 纯虚函数。

getName()、area() 和 getDimensions() 都是纯虚函数。由于它们被定义为纯虚函数，Shape 类中不需要提供函数定义。任何具体派生类都必须重写并定义所有纯虚基类函数，才能被允许实例化。换句话说，任何不重写并定义所有纯虚基类函数的派生类，本身也是一个抽象类。

示例 6.14 显示派生类定义。

```
EXAMPLE 6.14 src/derivation/shape1/shapes.h

[ . . . ]

class Rectangle : public Shape {
public:
    Rectangle(double h, double w) :
        m_Height(h), m_Width(w) {}
    double area();
    QString getName();
    QString getDimensions();

protected:
    double m_Height, m_Width;
};

class Square : public Rectangle {
public:
    Square(double h)
    : Rectangle(h,h)
    {
    }
    double area();
    QString getName();
    QString getDimensions();
};

class Circle : public Shape {
public:
    Circle(double r) : m_Radius(r) {}
    double area();
    QString getName();
    QString getDimensions();
private:
    double m_Radius;
};
```

- 1. 我们希望在 Square 类中访问 m_Height。
- 2. 成员初始化列表中的基类名称——向基类构造函数传递参数。

Rectangle 和 Circle 派生自 Shape。Square 派生自 Rectangle。它们的实现如示例 6.15 所示。

## 示例 6.15 src/derivation/shape1/shapes.cpp

```
#include "shapes.h"
#include <math.h>
double Circle::area() {
    return(M_PI * m_Radius * m_Radius);
}
double Rectangle::area() {
    return (m_Height * m_Width);
}
double Square::area() {
    return (Rectangle::area());
}
[ . . . ]
```

- 1. M_PI 来自 <math.h>，即 cstdlib #include 文件。
- 2. 在 this 上调用基类版本。

示例 6.16 提供了一些客户端代码来测试这些类。

```
EXAMPLE 6.16 src/derivation/shape1/shape1.cpp

#include "shapes.h"
#include <QString>
#include <QDebug>

void showNameAndArea(Shape* pshp) {
    qDebug() << " pshp->getName()"
             << " " << pshp->getDimensions()
             << " area=" << pshp->area();
}

int main() {
    Shape shp;

    Rectangle rectangle(4.1, 5.2);
    Square square(5.1);
    Circle circle(6.1);

    qDebug() << "This program uses hierarchies for Shapes";
    showNameAndArea(rectangle);
    showNameAndArea(circle);
    showNameAndArea(square);

    return 0;
}
```

- 1 错误——不允许对带有纯虚函数的类进行实例化。

在全局函数 showNameAndArea() 中，基类指针 pshp 依次被赋予三个子类对象的地址。对于每个地址赋值，pshp 都会多态地调用正确的 getName() 和 area() 函数。示例 6.17 显示程序的输出。

```
EXAMPLE 6.17 src/derivation/shape1/shape1.txt

This program uses hierarchies for Shapes

RECTANGLE Height = 4.1 Width = 5.2 area = 21.32
CIRCLE Radius = 6.1 area = 116.899
SQUARE Height = 5.1 area = 26.01
```

## 6.4 继承设计

有时，定义继承关系起初可能有帮助（例如，通过减少冗余代码），但当需要向层次结构中添加其他类时，后来会引起问题。一些前期分析可以帮助简化事情并避免后来的问题。

示例 6.14（我们从抽象 Shape 类派生而来）展示了一个具有两层深度的继承关系。Rectangle 类既用作对象的分类，也用作具体基类。

正方形是一种矩形吗？从几何上讲，当然是的。以下是从初等几何中借用的一些定义。

- 形状是平面上的一个封闭二维对象，具有表示自身的图形方式，以及一个被视为其中心的点。
- 矩形是由仅包含 90 度角的四条直线段组成的形状。
- 正方形是边长相等的矩形。

在尝试为你正在设计的应用程序表示类继承树时，列出每个类需要提供的功能类型会很有帮助。对于几何形状，这些功能可能包括

- 可绘制
- 可缩放
- 可加载
- 可保存

在更详细地描述接口后，你可能会发现，经典的形状分类几何定义并不是你的应用程序上下文中形状类的理想分类法。

在进行分析时，会出现一些问题：

- 你希望对所有 Shape 执行哪些常见操作？
- 你的应用程序中可能会使用哪些其他类型的 Shape？
- 为什么需要将 Rectangle 类作为 Square 类的基类？
- Square 能否替代 Rectangle？
- 菱形是四边形，如同矩形，那么矩形是否应该从菱形派生？
- 是否应该为所有四边形对象设置一个基类？
- 是否应该为所有五边形对象设置一个不同的基类？
- 是否应该为以边数为属性的多边形设置一个通用基类？
- 你的程序是否将执行几何证明搜索以识别对象？

使用 UML 建模工具可以在编写具体代码之前更轻松地尝试不同的想法。UML 图对于专注于并描述较大系统的小部分尤其有用。图 6.4 中的具体类可作为创建更“具体”形状的模板。

![](img/12fdd2321a174fc4308428425c32fe0d_220_0.png)

图 6.4 表示形状的另一种方式

在这个树形图中，叶子节点中的类是其基类的受限版本。对象的向量表示、绘制以及加载/保存的接口是在抽象基类中建立的。

## 问题

- 1. 从几何意义上讲，给定一个圆，你可以证明它也是一个椭圆，因为存在一个指定椭圆的方程，其两个焦点相等。相比之下，图 6.4 显示椭圆是一种圆，带有一个额外的点或额外的自由度。反转继承关系是否更合理？或者拥有一个完全不同的树？
- 2. 你能描述这两个类之间更好的 is-a 关系吗？
- 3. 考虑图 6.5：Qt GraphicsView 库中的 Shape 类。6





![](img/12fdd2321a174fc4308428425c32fe0d_221_0.png)

图 6.5 QGraphicsItem 继承

注意，没有具体的 Circle 或 Square 项。你认为原因是什么？你认为为什么既有 Rectangle 项 *和* Polygon 项？

## 6.5 重载、隐藏与重写

首先，回顾一下经常被混淆的两个术语的定义：

- 当同一作用域中存在两个或多个版本的函数 `foo`（签名不同）时，我们说 `foo` 已被 **重载**。
- 当基类中的 `virtual` 函数在派生类中也存在，且具有相同的 *签名* 和返回类型时，我们说派生版本 **重写** 了基类版本。

示例 6.18 演示了重载和重写，并介绍了同名函数之间的另一种关系。

### 示例 6.18 src/derivation/overload/account.h

```cpp
< ... >
class Account {
public:
    Account(unsigned acctno, double bal, QString owner);
    virtual ~Account() {}
    virtual void deposit(double amt);
    virtual QString toString() const;
    virtual QString toString(char delimiter);

protected:
    unsigned m_AcctNo;
    double m_Balance;
    QString m_Owner;
};
```

class InsecureAccount: public Account {
public:
    InsecureAccount(unsigned acctno, double bal, QString owner);
    QString toString() const; 2
    void deposit(double amt, QDate postDate); 3
};
{ . . . }

- 1. 重写基类函数。
- 2. 重写基类方法并隐藏 toString(char)。
- 3. 不重写方法，但隐藏所有 Account::deposit() 方法。

### 函数隐藏

派生类中与基类函数同名的成员函数会隐藏基类中所有同名函数。在这种情况下：

- 只能直接调用派生类函数。
- 必须使用类作用域解析运算符 :: 来显式调用隐藏的基类函数。

示例 6.19 展示了隐藏成员与不可访问成员之间的区别。

### 示例 6.19 src/derivation/overload/account-client.cpp

```cpp
#include "account.h"
#include <QTextStream>

int main() {
    InsecureAccount acct(12345, 321.98, "Luke Skywalker");
    acct.deposit(6.23); 1
    acct.m_Balance += 6.23; 2
    acct.Account::deposit(6.23); 3
    // ... more client code
    return 0;
}
```

1 错误！没有匹配的函数——被 deposit(double, int) 隐藏。
2 错误！成员是 protected，不可访问。
3 隐藏不代表不可访问。你仍可通过作用域解析访问隐藏的公共成员。

## 6.6 构造函数、析构函数和复制赋值运算符

下列三种特殊成员函数永远不会被继承：

- 1. 复制构造函数
- 2. 复制赋值运算符
- 3. 析构函数

编译器会为未指定这些函数的类自动生成这三个函数。

> **为什么这些函数特殊？**
> 基类函数不足以初始化、复制或销毁派生类实例。

### 构造函数

对于继承自另一个类的类，基类构造函数必须作为其初始化过程的一部分被调用。派生构造函数可以在其初始化列表中指定调用哪个基类构造函数。

没有构造函数的类会自动获得一个由编译器生成的公共默认构造函数，该构造函数会为每个基类调用默认构造函数。如果一个类有一些构造函数但没有默认构造函数，那么它就没有默认初始化。在这种情况下，任何派生类构造函数都必须在其初始化列表中显式调用基类构造函数。

### 初始化顺序

初始化按以下顺序进行：

- 1. 首先是基类，按其在派生类类头中列出的顺序
- 2. 数据成员，按声明顺序

### 复制赋值运算符

编译器会为每个未显式定义复制赋值运算符的类自动生成一个公共复制赋值运算符。由于基类数据成员通常是私有的，派生类复制赋值运算符必须为每个基类调用基类赋值运算符，以便对这些数据成员进行逐成员复制。之后，它可以对派生类数据成员执行逐成员赋值。

其他成员函数运算符的继承方式与普通成员函数相同。

### 复制构造函数

与复制赋值运算符类似，编译器会为未定义复制构造函数的类自动生成一个公共复制构造函数。编译器生成的复制构造函数通过复制其参数对象的数据成员来执行逐成员初始化。

示例 6.20 定义了一个只有一个需要三个参数的构造函数的类，因此 Account 没有默认构造函数（即，编译器不会生成一个）。我们将基类析构函数声明为 virtual，以确保在通过基类指针访问派生对象并销毁它时，会调用相应的派生类析构函数。

### 示例 6.20 src/derivation/assigcopy/account.h

```cpp
[ ... ]

class Account {
  public:
    Account (unsigned acctNum, double balance, QString owner);
    virtual ~Account () {
      qDebug() << "Closing Acct - sending e-mail to primary acctholder:."
<< m_Owner; }
virtual QString getName() const { return m_Owner; }
// other virtual functions
private:
    unsigned m_AcctNum;
    double m_Balance;
    QString m_Owner;
};
```

我们 *没有* 定义复制构造函数，这意味着编译器 *会* 为我们生成一个。因此，该类可以以两种方式实例化：（1）调用三参数构造函数，或（2）调用编译器生成的复制构造函数并提供一个 `Account` 对象参数。

示例 6.21 定义了一个带有两个构造函数的派生类。两者都需要基类初始化。

### 示例 6.21 src/derivation/assigcopy/account.h

```cpp
[ . . . . ]
class JointAccount : public Account {
public:
    JointAccount (unsigned acctNum, double balance,
                  QString owner, QString jointOwner);
    JointAccount(const Account & acct, QString jointOwner);
    ~JointAccount () {
        qDebug() << "Closing Joint Acct - sending e-mail to joint acctholder:"
                 << m_JointOwner;
    }
    QString getName() const {
        return QString("%1 and %2").arg(Account::getName()).arg(m_JointOwner);
    }
    // other overrides
private:
    QString m_JointOwner;
};
```

在示例 6.22 中，编译器允许 `JointAccount::JointAccount` 使用 `Account(const Account&)` 进行初始化，尽管我们未定义它。编译器生成的复制构造函数按类定义中数据成员列出的顺序执行逐成员复制/初始化。

### 示例 6.22 src/derivation/assigcopy/account.cpp

```cpp
[ . . . ]

Account::Account(unsigned acctNum, double balance, QString owner) :
    m_AcctNum(acctNum), m_Balance(balance), m_Owner(owner)
{
}

JointAccount::JointAccount (unsigned acctNum, double balance,
    QString owner, QString joiner)
    :Account (acctNum, balance, owner),
     m_JointOwner(joiner)
{
} 1

JointAccount::JointAccount (const Account& acc, QString joiner)
    :Account(acc),
     m_JointOwner(joiner) 2
{
}
```

- 1 需要基类初始化。
- 2 编译器生成的复制构造函数调用。

示例 6.23 定义了一个小的 Bank 类，用于维护 Account 指针列表。

### 示例 6.23 src/derivation/assigcopy/bank.h

```cpp
[ . . . ]

class Account;

class Bank {
public:
    Bank& operator<< (Account* acct); 1
    Bank();
    QString& getAcctListing() const;

private:
    QList<Account*> m_Accounts;
};

[ . . . ]
```

- 1 这是向 m_Accounts 添加对象指针的方法。

在示例 6.24 中，对象 a4 的构造使用了 JointAccount 编译器提供的复制构造函数，该构造函数会调用 Account 编译器提供的复制构造函数。

### 示例 6.24 src/derivation/assigcopy/bank.cpp

```cpp
[ . . . ]
#include <QDebug>
#include "bank.h"
#include "account.h"

Bank::~Bank() {
    qDeleteAll(m_Accounts);
    m_Accounts.clear();
}

Bank& Bank::operator<< (Account* acct) {
    m_Accounts << acct;
    return *this;
}

QString Bank::getAcctListing() const {
    QString listing("\n");
    foreach(Account* acct, m_Accounts)
        listing += QString("%1\n").arg(acct->getName());
    return listing;
}

int main() {
    QString listing;

    Bank bnk;
    Account* a1 = new Account(1, 423, "Gene Kelly");
    JointAccount* a2 = new JointAccount(2, 1541, "Fred Astaire",
                                        "Ginger Rogers");
    JointAccount* a3 = new JointAccount(*a1, "Leslie Caron");
    bnk << a1;
    bnk << a2;
    bnk << a3;
    JointAccount* a4 = new JointAccount(*a3);
    bnk << a4;
    listing = bnk.getAcctListing();
}





qDebug() << listing;
qDebug() << "Now exit program";
}
[ . . . ]

- 1 getName() 是虚函数。
- 2 开始内部块。
- 3 这是什么？
- 4 此时，所有四个账户作为银行销毁的一部分被销毁。

## 析构函数

析构函数不会被继承。与拷贝构造函数和拷贝赋值运算符一样，如果你没有显式定义析构函数，编译器会生成一个。当派生对象被销毁时，基类析构函数会被自动调用。数据成员和基类部分的销毁发生顺序与初始化顺序恰好相反。

## 6.7 处理命令行参数

从命令行运行的应用程序通常通过命令行参数进行控制，这些参数可以是开关或参数。ls、g++ 和 qmake 是此类应用程序的常见示例。

你可以用多种方式处理不同类型的命令行参数。假设你编写一个支持以下选项的程序：

```
Usage:
a.out [-v] [-t] inputfile.ext [additional files]
   If -v is present then verbose = true;
   If -t is present then testmode = true;
```

通常，程序不关心这些可选开关出现的顺序。在用法说明中，可选参数始终用 [方括号] 括起来，而必需参数则不使用。该程序接受一个任意长度的列表，包含至少一个文件名，并对每个文件执行相同的操作。

一般来说，命令行参数可以是以下任意一种：

- - 开关，例如 -verbose 或 -t
- - 参数（通常是文件规范），即与开关无关的简单字符串
- - 带开关的参数，例如 GNU 编译器的可选 -o 开关，它需要一个伴随参数，即要生成的可执行文件的名称

以下行包含所有三种参数的示例：

```
g++ -ansi -pedantic -Wall -o myapp someclass.cpp someclass-demo.cpp
```

示例 6.25 展示了 C 程序如何处理命令行参数。

### 示例 6.25 src/derivation/argumentlist/argproc.cpp

```
[ . . . ]
#include <cstring>

bool test = false;
bool verbose = false;

void processFile(char* filename) {
{ . . . }
}

/*
@param argc - the number of arguments
@param argv - an array of argument strings
*/
int main (int argc, char* argv[]) {
// recall that argv[0] holds the name of the executable.
for (int i=1; i < argc; ++i) {
if (strcmp(argv[i], "-v")==0) {
verbose = true;
}
if (strcmp(argv[i], "-t")==0) {
test = true;
}
}
for (int i=1; i < argc; ++i) {
if (argv[i][0] != '-')
processFile(argv[i]);
}
}
{ . . . }
```

- 1 首先处理开关。
- 2 进行第二遍遍历以对非开关参数进行操作。

Qt 使你能够通过使用更面向对象的构造来避免使用数组、指针和 <cstring>。

在示例 6.26 中，你可以看到通过使用更高级的类 QString 和 QStringList，这样的代码可以大大简化。

### 6.7.1 派生和 ArgumentList

ArgumentList 提供了一个可重用类的示例，该类具有特定目的，并从更通用的 Qt 类派生而来。它复用 QString 和 QStringList 来简化命令行参数的处理。

从操作角度看，ArgumentList 是一个用 main() 函数的 int 和 char** 参数进行初始化的类，这些参数捕获命令行参数。从概念上看，ArgumentList 是一个 QString 列表。从结构上看，它派生自 QStringList，并添加了一些功能。Java 程序员会说 ArgumentList 是从 QStringList 扩展而来的。示例 6.26 包含 ArgumentList 的类定义。

### 示例 6.26 src/derivation/argumentlist/argumentlist.h

```
#ifndef ARGUMENTLIST_H
#define ARGUMENTLIST_H

#include <QStringList>

class ArgumentList : public QStringList {
public:
    ArgumentList();

    ArgumentList(int argc, char* argv[]) {
        argsToStringList(argc, argv);
    }

    ArgumentList(const QStringList& argumentList) :
        QStringList(argumentList) {
    }

    bool getSwitch(QString option);
    QString getSwitchArg(QString option, QString defaultRetVal = QString());

private:
    void argsToStringList(int argc, char* argv[]);
};
#endif
```

由于它是从 QStringList 公开派生的，ArgumentList 支持 QStringList 的完整接口，并且可以在任何需要 QStringList 的地方使用。除了构造函数之外，ArgumentList 还定义了一些附加函数：

- - argsToStringList() 从给定的 char 数组中提取命令行参数并将其加载到 QStringList 中。此函数是私有的，因为它是该类实现的一部分，而不是公共接口的一部分。它由构造函数需要，但客户端代码不需要。
- - getSwitch() 在字符串列表中查找并移除一个开关（如果该开关存在）。如果找到开关则返回 true，否则返回 false。
- - getSwitchArg() 在字符串列表中查找并移除一个开关及其伴随参数，如果找到开关则返回该参数。如果未找到开关，则不执行任何操作并返回 defaultValue。

示例 6.27 显示了这些函数的实现代码。

### 示例 6.27 src/derivation/argumentlist/argumentlist.cpp

```
#include <QCoreApplication>
#include <QDebug>
#include "argumentlist.h"
ArgumentList::ArgumentList() {
    if (qApp != NULL)
        *this = qApp->arguments();
}
void ArgumentList::argsToStringList(int argc, char * argv []) {
    for (int i=0; i < argc; ++i) {
        *this += argv[i];
    }
}

bool ArgumentList::getSwitch (QString option) {
QMutableStringListIterator itr(*this);
while (itr.hasNext()) {
if (option == itr.next()) {
itr.remove();
return true;
}
}
return false;
}

QString ArgumentList::getSwitchArg(QString option, QString defaultValue) {
if (isEmpty())
return defaultValue;
QMutableStringListIterator itr(*this);
while (itr.hasNext()) {
if (option == itr.next()) {
itr.remove();
if (itr.hasNext()) {
QString retval = itr.next();
itr.remove();
return retval;
}
} else {
qDebug() << "Missing Argument for " << option;
return QString();
}
}
return defaultValue;
}
```

- 1 指向当前 QApplication 的全局指针。

在示例 6.28 所示的客户端代码中，所有参数处理代码都已从 main() 中删除。你找不到任何循环、char* 或 strncmp。

### 示例 6.28 src/derivation/argumentlist/main.cpp

```
#include <QString>
#include <QDebug>
#include "argumentlist.h"

void processFile(QString filename, bool verbose) {
    if (verbose)
        qDebug() << QString("Do something chatty with %1.")
                 .arg(filename);
    else
        qDebug() << filename;
}

void runTestOnly(QStringList & listOfFiles, bool verbose) {
    foreach (const QString &current, listOfFiles) {
        processFile(current, verbose);
    }
}

int main( int argc, char * argv[] ) {
    ArgumentList al(argc, argv);                                            1
    QString appname = al.takeFirst();                                       2
    qDebug() << "Running " << appname;
    bool verbose = al.getSwitch("-v");                                      3
    bool testing = al.getSwitch("-t");
    if (testing) {                                                          4
        runTestOnly(al, verbose);
        return 0;
    } else {
        qDebug() << "This Is Not A Test";
    }
}
```

- 1 使用命令行参数实例化 ArgumentList。
- 2 继承自 QStringList——列表中的第一项是可执行文件的名称。
- 3 现在列表中已移除所有开关。只剩下文件名。
- 4 ArgumentList 可以用来替代 QStringList。

以下是运行示例 6.28 中程序的一些示例输出：

```
src/derivation/argumentlist> ./argumentlist
Running "./argumentlist"
This Is Not A Test
src/derivation/argumentlist> ./argumentlist item1 "item2 item3" item4 item5
Running "./argumentlist"
This Is Not A Test
src/derivation/argumentlist> ./argumentlist -v -t "foo bar" 123 spacel *1 l*
```





```
Running "./argumentlist"
"Do something chatty with foo bar."
"Do something chatty with 123."
"Do something chatty with space1."
"Do something chatty with 1 1."
src/derivation/argumentlist>
```

### 6.7.2 练习：处理命令行参数

编写一个名为 birthdays 的生日提醒应用程序。

- 以任意喜欢的格式将姓名/生日对存储在名为 birthdays.dat 的文件中。
- 不带命令行参数运行 birthdays 时，打开文件并按时间顺序列出未来 30 天内的所有生日。
- birthdays -a "john smith" "yyyy-mm-dd" 应向文件中添加一条条目。
- birthdays -n 40 显示未来 40 天内的生日。
- birthdays nameSpec 搜索与 nameSpec 配对的生日。

## 6.8 容器

Qt 的容器类收集 **值类型**（可复制的事物），包括指向对象类型的指针7（但不包括对象类型本身）。**Qt 容器**定义为模板类，不指定所收集的类型。每种数据结构都针对不同类型的操作进行了优化。在 Qt 中有多种模板容器类可供选择。

- QList<T> 使用数组实现，并在两端预分配空间。它针对基于索引的随机访问进行了优化，对于少于一千个项目的列表，prepend() 和 append() 等操作的性能也良好。
- QStringList 是派生自 QList<QString> 的便利类。
- QLinkedList<T> 针对使用迭代器的顺序访问以及列表中任意位置的快速常数时间插入进行了优化。排序和搜索较慢。它为常用操作提供了几个便利函数。
- QVector<T> 将其数据存储在连续内存位置中，并针对按索引的随机访问进行了优化。通常，QVector 对象以初始大小构造。两端没有自动预分配内存，因此插入、追加和前置操作代价高昂。
- QStack<T> 公开派生自 QVector<T>，因此 QVector 的公共接口可供 QStack 对象使用。但是，后进先出语义由 push()、pop() 和 top() 函数提供。
- QMap<Key, T> 是一种有序的 **关联容器**，存储 (key, value) 对，并针对快速查找与键关联的值而设计。它还设计为支持相当快速的插入和删除。它通过一种概率平衡且内存使用高效的跳表字典，将键保持在排序顺序中，以便快速搜索和子范围操作。Key 类型必须具有 operator<() 和 operator==()。
- QHash<Key, T> 也是一种关联容器，使用哈希表来方便键查找。它提供快速查找（精确键匹配）和插入，但搜索较慢，且不排序。Key 类型必须具有 operator==()。
- QMultiMap<Key, T> 是 QMap 的子类，QMultiHash<Key, T> 是 QHash 的子类。这两个类允许将多个值与单个键关联。
- QCache<Key, T> 是一种关联容器，提供对最近使用项目的最快访问，并基于成本函数自动移除不常使用的项目。
- QSet<T> 使用 QHash 存储类型 T 的值，其中键为 T，每个键关联一个哑值。这种安排优化了查找和插入。QSet 具有常规集合操作（例如，并集、交集、集合差等）的函数。默认构造函数创建一个空集。

模板容器类的类型参数 T 或关联容器的键类型必须是 **可赋值数据类型**（即，值类型）（第 8.1 节）。这意味着 T 必须具有公共默认构造函数、拷贝构造函数和赋值运算符。

基本类型（例如，int、double、char 等）和指针是可赋值的。某些 Qt 类型是可赋值的（例如，QString、QDate、QTime）。但是，QObject 及其派生类型不可赋值。如果需要收集某些不可赋值类型的对象，可以定义指针容器，例如 QList<QFile*>。

## 6.9 托管容器、组合体和聚合体

Qt 的值容器是统一（同类型）值的容器——例如，QString、byte、int、float 等。指针容器是指向（通常为多态类型）对象的指针的容器。它们可以是托管的或非托管的。

两种容器都可以在运行时根据需要分配额外的堆内存来增长。这始终以异常安全的方式完成，因此您不必担心可能的内存泄漏。

但是，对于指向堆对象的指针容器，必须决定哪个类负责管理堆对象。UML 图可以通过使用组合（实心菱形）和聚合（空心菱形）连接符来区分托管容器和非托管容器，如图 6.6 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_236_0.png)

### 图 6.6 聚合与组合

一般来说，托管容器是一个组合体，因为容器管理其指向的对象。换句话说，当组合体被销毁时，它会销毁（清理）其整个自身，因为较小的对象是其组成的一部分。

当一个对象将另一个对象作为子对象嵌入时，也被视为组合。

在图 6.6 中，有两种 Customer 容器：CustomerList 和 CustDb。CustDb 和 CustomerList 都复用模板容器。CustomerList 对象是聚合体——用于保存查询结果或用户选择的临时结构。另一方面，CustDb 是一个单例组合体，管理所有存在的 Customer 对象。

在 Customer 和 Address 关系的情况下，此图表示应将一个或多个 Address 对象与特定的 Customer 关联。当 Customer 对象被销毁时，同时销毁其所有 Address 对象是合理的。因此，Customer 对象管理其 Addresses，这为您提供了组合关系的另一个示例。

**注意**
此建议设计确实对 Address 的可能使用施加了一些限制——特别是，没有简单的方法来查找特定地址的所有 Customers。如果 Address 和 Customer 是独立管理的，那么您可以在类之间形成双向关系。

通常，当容器本身被销毁时，托管容器会删除其“拥有”的任何堆对象。使用 Qt 指针容器时，可以使用 qDeleteAll(container)，这是一个对容器中每个元素调用 delete 的算法。

复制托管容器可以有多种定义方式：

- 对于某些容器，该功能可能被禁用。
- 对于其他容器，它可能被定义为深拷贝，其中所有包含的对象都被克隆并放置在新容器中。
- 另一种方法（在 Qt 容器设计中采用）是隐式共享，将在第 11.5 节中解释。

聚合容器是仅为其内容提供索引或引用导航机制的容器。

在这种情况下，容器不管理其对象——它只提供一种方便的访问方式。当聚合容器被复制时，仅复制对收集对象的引用。当聚合容器被删除时，仅移除引用。对容器中的底层对象没有影响。

**注意**
托管容器是组合体，而对象的非托管容器通常（但不总是）在 UML 图中表示为聚合。

### 6.9.1 练习：托管容器、组合体和聚合体

纸牌以各种形式存在已有 600 多年。它们被用于大量机会游戏，并且是数学、统计学和计算机科学练习的最爱主题。

在欧洲和西方，有一种标准牌组，称为 **牌组（deck）**，大多数人都很熟悉。它由 52 张牌组成，分为 4 个子集，称为花色。每个花色包含 13 张牌，分别以 **A**（Ace）、**2, 3, 4, 5, 6, 7, 8, 9, 10**（Ten）、**J**（Jack）、**Q**（Queen）、**K**（King）命名。许多纸牌游戏开始时会向每位玩家发放一小组牌（从牌组中随机抽取），称为 **手牌（hand）**。

在此练习中，您将设计数据类型来表示牌组和手牌。稍后您将重新审视这些类以完善规则并添加图形。图 6.7 提出了一种表示这些类的方法。

![](img/12fdd2321a174fc4308428425c32fe0d_238_0.png)





以下是一些提示：

- CardDeck 构造函数按方便的顺序生成一副完整的牌。
- CardDeck::deal(int k) 应该使用 <cstdlib> 中的 random() 函数从牌组中选取 k 个 Card 对象（每次选取后从牌组中移除该对象）来填充 CardHand 对象。
- 使用系统时钟初始化 random() 函数，以便每次运行应用程序时结果都不同。语法是 `srand(time(0));`
- 使用桥牌游戏规则评估手牌：A = 4，K = 3，Q = 2，J = 1；所有其他牌的值为零。你可以使用此公式计算 getValue() 函数的返回值。
- 示例 6.29 是一段客户端代码，你可以从中开始，用于测试你的类。

### 示例 6.29 src/cardgame/datastructure/cardgame-client.cpp

```
[ . . . ]
#include "carddeck.h"
#include <QTextStream>
#include <QtGui>
int main(int argc, char* argv[]) {
    QApplication app(argc, argv);
    QTextStream cout(stdout);
    CardDeck deck;
    CardHand hand;
    int handSize, playerScore, progScore;
    cout << "How many cards in a hand? " << flush;
    handSize = QInputDialog::getInt(0, QString("getInt()"),
    QString("How many cards in a hand?"), 1, 5);
    QMessageBox::StandardButton sb;
    do {
    hand = deck.deal(handSize);
    cout << "Here is your hand: " << endl;
    cout << hand.toString() << endl;
    playerScore = hand.getValue();
    cout << QString("Your score is: %1 points.")
    .arg(playerScore) << endl;

// Now a hand for the dealer:
hand = deck.deal(handSize);
progScore = hand.getValue();
cout << "Here is my hand." << endl;
cout << hand.toString() << endl;
cout << QString("My score is: %1 points.")
.arg(progScore) << endl;
cout << QString("%1 win!!")
.arg(playerScore > progScore ? "You" : "") << endl;
sb = QMessageBox::question(0, QString("QMessageBox::question()"),
QString("Another hand?"), QMessageBox::Yes | QMessageBox::No);
} while (sb == QMessageBox::Yes);
}
```

## 6.10 指针容器

在第 1.15.1 节中，你了解到所有指针的大小都相同（都很小）。这就是你应该优先使用指针容器而非对象容器的原因之一。在本书的其余部分中，你将使用的许多类都是继承树的成员——尤其是用于 GUI 编程的类。正如你在本章的几个示例中看到的，基类指针可以保存派生对象的地址。因此，基类指针容器可以保存任何派生对象的地址。多态性随后使得可以通过这些指针在运行时调用适当的函数。要使用多态性，基类中必须为你可能想要调用的每个函数提供原型——即使它无法在基类中定义。这就是为什么有时需要纯虚函数的原因。基类提供了可以与具体派生对象协同工作的接口。

指针容器需要谨慎的销毁过程以避免内存泄漏。此外，对指针的访问和维护必须受到仔细控制，以免尝试解引用空指针或未定义指针。这并不像听起来那么困难。

- 当你向容器中添加指针时，请确保立即对其进行初始化。如果无法做到，则应将其赋值为 0。
- 当某个单独的指针不再需要时，将其移除并删除。如果出于某种原因不方便立即移除，则已删除的指针应重新赋值或设置为 0。
- 当需要销毁 Qt 指针容器时，调用 `qDeleteAll()`。
- `qDeleteAll()` 是一个通用算法，适用于所有 Qt 容器类。
- 每个特定的 Qt 容器类都有自己的 `clear()` 成员函数。

## 副本，副本，副本

使用指针会引发另一个重要问题，在使用指针容器时这一问题会被放大。请始终牢记，如果允许包含指针的对象被复制，可能会发生不好的事情。一种几乎可以保证导致灾难的做法是让编译器提供拷贝构造函数和拷贝赋值运算符，两者都只是简单地复制宿主对象的指针。采用这种方法，如果将指针容器（或带有指针成员的对象）作为值参数传递给函数调用，函数会创建该对象的一个局部副本，该副本在函数返回时会被销毁。假设析构函数正确删除了指针，那么原始对象将包含一个或多个指向已删除内存的指针，从而导致臭名昭著地难以追踪的那种内存损坏。

避免该问题的一种方法是确保拷贝构造函数和拷贝赋值运算符各自对宿主对象进行深拷贝；也就是说，新副本中的指针指向新内存，该内存包含宿主对象指针所寻址数据的精确副本。不幸的是，这种方法在系统资源方面可能代价高昂，通常被避免。第 11.5 节讨论了一种更高效的方法，该方法使用 *资源共享*。

前面提到的 `QObject` 类（可以拥有一个指针容器）通过拥有私有拷贝构造函数和私有拷贝赋值运算符来处理此问题，因此任何复制尝试都会导致编译错误。

在第 8 章及后续章节中，你将有多次机会使用各种类型指针的容器。在那里，你将使用 `QObject` 指针容器，它可以保存大量各种对象的地址，包括你将用于图形用户界面 (GUI) 的所有“小部件”。在第 9 章“小部件和设计器”中，当你使用多种不同类型的小部件和布局（它们都是 QObject）编写 GUI 程序时，基类指针容器起着至关重要的作用。

## 扩展示例：一个简单的图书馆

出于本示例的目的，我们将图书馆视为各种参考资料的集合。首先，我们定义类来实现一个简化的图书馆，如缩写的 UML 模型图 6.8 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_242_0.png)

### 图 6.8 参考图书馆 UML 图

基类定义如示例 6.30 所示。由于所有构造函数都是 protected，客户端代码无法构造 RefItem 对象。因此，RefItem 是一个抽象基类。

### 示例 6.30 src/pointer-container/library.h

```
[ . . . ]

class RefItem {
public:
	virtual ~RefItem();
	QString getItemType() const;
	QString getISBN() const;
QString getTitle() const;
int getNumberOfCopies() const;
virtual QString toString(QString sep="::") const;
void setNumberOfCopies(int newVal);
protected:
RefItem(QString type, QString isbn, QString title, int numCopies=1);
RefItem(QStringList& proplist);
private:
QString m_Type, m_ISBN, m_Title;
int m_NumberOfCopies;
};
```

示例 6.31 显示了几个派生类定义。基类和每个派生类都有一个接受单个 QStringList 引用参数的构造函数。这大大简化并便于从文件读取数据或从用户处获取信息时创建对象。RefCategory 是在 ReferenceBook 中公开定义的枚举类型，旨在枚举文学、音乐、数学、科学、艺术、建筑等类别。这些类中都没有输入/输出 (I/O) 操作。对于本示例，所有 I/O 都由客户端代码处理，改进工作留给你作为练习。

### 示例 6.31 src/pointer-container/library.h

```
[ ... . . . ]

class Book : public RefItem {
public:
Book(QString type, QString isbn, QString title, QString author,
QString pub, int year, int numCopies=1);
Book(QStringList& proplist);
virtual QString toString(QString sep="::") const;
QString getAuthor() const;
QString getPublisher() const;
int getCopyrightYear() const;
private:
QString m_Author, m_Publisher;
int m_CopyrightYear;
};

class ReferenceBook : public Book {
public:
enum RefCategory {NONE = -1, Art, Architecture, ComputerScience, Literature,
Math, Music, Science};
```





```cpp
ReferenceBook(QString type, QString isbn, QString title, QString author,
QString pub, int year, RefCategory refcat, int numCopies=1);
ReferenceBook(QStringList& proplist);
QString toString(QString sep=":;") const;
RefCategory getCategory() const;
QString categoryString() const; //returns string version of m_Category
static QStringList getRefCategories(); //returns a list of categories
private:
RefCategory m_Category;
};
```

大部分实现代码都相当常规，此处无需展示。我们转而关注用于便捷发送和接收数据的技术。由于数据传输可以通过多种方式进行（例如，从/到文件、跨网络），我们提供两种转换方式：Object 到 QString 和 QStringList 到 Object。关于 I/O 的具体细节保留在这些类之外。示例 6.32 展示了其中的第一种转换。

## 示例 6.32 src/pointer-container/library.cpp

```cpp
[ ... ]
QString RefItem::toString(QString sep) const {
return
QString("%1%2%3%4%5%6%7").arg(m_ItemType).arg(sep).arg(m_ISBN).arg(sep)
.arg(m_Title).arg(sep).arg(m_NumberOfCopies);
}
[ ... ]
QString Book::toString(QString sep) const {
return QString("%1%2%3%4%5%6%7").arg(RefItem::toString(sep)).arg(sep)
.arg(m_Author).arg(sep).arg(m_Publisher).arg(sep)
.arg(m_CopyrightYear);
}
[ ... ]
QString ReferenceBook::toString(QString sep) const {
return QString("%1%2%3").arg(Book::toString(sep)).arg(sep)
.arg(categoryString());
}
[ ... ]
QString ReferenceBook::categoryString() const {
switch(m_Category) {
case Art: return "Art";
case Architecture: return "Architecture";
case ComputerScience: return "ComputerScience";
case Literature: return "Literature";
case Math: return "Math";
case Music: return "Music";
case Science: return "Science";
default: return "None";
}
}
```

QString 提供了一种便捷的数据传输方式。如果一个 QString 由多个数据片段组成并经过精心组装，可以使用函数 QString::split(QString separator) 轻松将其重新打包为 QStringList。在本示例中，数据项的顺序和分隔符由 toString(QString sep) 函数决定。请仔细研究示例 6.33，并仔细考虑每个构造函数中非 const 引用参数的使用。一切都发生在成员初始化列表中。

## 示例 6.33 src/pointer-container/library.cpp

```cpp
[ ... ]
RefItem::RefItem(QStringList& plt) : m_itemType(plt.takeFirst()),
m_ISBN(plt.takeFirst()), m_Title(plt.takeFirst()),
m_NumberOfCopies(plt.takeFirst().toInt())
{
}
[ ... ]
Book::Book(QStringList& plt) : RefItem(plt), m_Author(plt.takeFirst()),
m_Publisher(plt.takeFirst()), m_CopyrightYear(plt.takeFirst().toInt())
{
}
[ ... ]
ReferenceBook::ReferenceBook(QStringList& plt) : Book(plt),
m_Category(static_cast<RefCategory>(plt.takeFirst().toInt()))
{
}
```

示例 6.34 显示了 Library 的类定义。由于 Library 公开继承自 QList<RefItem*>，它是一个指针容器。拷贝构造函数和拷贝赋值运算符是私有的。这阻止了编译器提供公开版本（之前提到的导致灾难的配方），因此保证了无法复制 Library 对象。它还阻止了编译器提供默认构造函数，因此我们必须提供一个。

## 示例 6.34 src/pointer-container/library.h

```cpp
[ . . . ]

class Library : public QList<RefItem*> {
public:
    Library() {}
    ~Library() {}

    void addRefItem(RefItem*& refitem);
    int removeRefItem(QString isbn);
    QString toString(QString sep="\n") const;
    bool isInList(QString isbn);
    QString getItemString(QString isbn);

private:
    Library(const Library&);
    Library& operator=(const Library&);
    RefItem* findRefItem(QString isbn);
};
```

- 1 指针容器必须具有析构函数！

接下来列出了 Library 类成员函数的实现。第一部分（在示例 6.35 中）展示了拷贝构造函数和拷贝赋值运算符的实现，以及如何向 Library 添加和移除项目。拷贝构造函数和拷贝赋值运算符永远不会被使用，但我们提供了足够的实现，以防止编译器发出关于构造函数中未初始化基类或赋值运算符中未返回任何内容的警告。

在向列表添加项目之前，检查它是否已存在。如果项目已在列表中，只需递增其 m_NumberOfCopies。要移除项目，递减其 m_NumberOfCopies。如果递减结果为零，则从列表中移除它并删除指针。

- 10 为什么不先删除再移除？

## 示例 6.35 src/pointer-container/library.cpp

```cpp
[ . . . ]

Library::~Library() {
    qDeleteAll(*this);
    clear();
}
```

```cpp
Library::Library(const Library&) : QList<RefItem*>() {}
```

```cpp
Library& Library::operator=(const Library&) {
return *this;
}
```

```cpp
void Library::addRefItem(RefItem* & refitem) {
    QString isbn(refitem->getISBN());
    RefItem* oldItem(findRefItem(isbn));
    if(oldItem==0)
        append(refitem);
    else
    {
        qDebug() << isbn << " Already in list.\n"
        << oldItem->toString()
        << "\nIncreasing number of copies "
        << " and deleting new pointer. ";
        int newNum(oldItem->getNumberOfCopies() + refitem->getNumberOfCopies());
        oldItem->setNumberOfCopies(newNum);
        delete refitem;
        refitem = 0;
    }
}
```

```cpp
int Library::removeRefItem(QString isbn) {
    RefItem* ref(findRefItem(isbn));
    int numCopies(-1);
    if(ref)
    {
        numCopies = ref->getNumberOfCopies() - 1;
        if(numCopies == 0)
        {
            removeAll(ref);
            delete ref;
        }
        else
            ref->setNumberOfCopies(numCopies);
    }
    return numCopies;
}
```

- 1. 参数是指针引用，以便在 delete 后可以进行空赋值。
- 2. 不在托管容器中。
- 3. 引用参数！

对于更现实的应用程序，Library 和 RefItem 类需要更多的数据和函数成员。示例 6.36 提供了一些额外的 Library 成员函数供参考。Library::findRefItem() 是私有的，因为它返回一个指针，如前所述，通常不建议让客户端代码直接操作指针。

## 示例 6.36 src/pointer-container/library.cpp

```cpp
[ ... * ]

RefItem* Library::findRefItem(QString isbn) {
for(int i = 0; i < size(); ++i) {
if(at(i)->getISBN().trimmed() == isbn.trimmed())
return at(i);
}
return 0;
}

bool Library::isInList(QString isbn) {
return findRefItem(isbn);
}

QString Library::toString(QString sep) const {
QStringList reflist;
for(int i = 0; i < size(); ++i)
reflist << at(i)->toString();
return reflist.join(sep);
}

QString Library::getItemString(QString isbn) {
RefItem* ref = findRefItem(isbn);
if(ref)
return ref->toString();
else
return QString();
}
```

![](img/12fdd2321a174fc4308428425c32fe0d_248_0.png)

> **注意** 我们无法在 Library::findRefItem() 和 Library::toString() 的实现中使用 foreach() 宏，因为 foreach() 宏需要复制它遍历的容器。由于拷贝构造函数是私有的，因此这不可能。在后续章使用 QObjects 时请牢记这一点。

我们编写了一些客户端代码来测试这些类。由于我们使用标准 I/O，引入了一些枚举以便更轻松地设置菜单系统，如示例 6.37 所示。

## 示例 6.37 src/pointer-container/libraryClient.cpp

```cpp
[ . . . ]
QTextStream cout(stdout);
QTextStream cin(stdin);
enum Choices {READ=1, ADD, FIND, REMOVE, SAVE, LIST, QUIT};
enum Types {BOOK, REFERENCEBOOK, TEXTBOOK, DVD, FILM, DATADVD};
const QStringList TYPES = QStringList() << "BOOK" << "REFERENCEBOOK"
    << "TEXTBOOK" << "DVD" << "FILM" << "DATADVD";
bool saved(false);
```

示例 6.38 展示了如何使用这些枚举。

## 示例 6.38 src/pointer-container/libraryClient.cpp

```cpp
[ . . . ]
Choices nextTask() {
    int choice;
    QString response;
    do {
        cout << READ << ". Read data from a file.\n"
            << ADD << ". Add items to the Library.\n"
            << FIND << ". Find and display an item.\n"
            << REMOVE << ". Remove an item from the Library.\n"
            << SAVE << ". Save the Library list to a file.\n"
            << LIST << ". Brief listing of Library items.\n"
            << QUIT << ". Exit from this program.\n"
            << "Your choice: " << flush;
        response = cin.readLine();
        choice = response.toInt();
    } while(choice < READ or choice > QUIT);
    return static_cast<Choices>(choice);
}
void add(Library& lib, QStringList objdata) {
    cout << objdata.join(" : ") << endl;
    QString type = objdata.first();
    RefItem* ref;
    switch(static_cast<Types>(TYPES.indexOf(type))) {
```





case BOOK:
    ref = new Book(objdata);
    lib.addRefItem(ref);
    break;
case REFERENCEBOOK:
    ref = new ReferenceBook(objdata);
    lib.addRefItem(ref);
    break;
    [...]
    default: qDebug() << "Bad type in add() function";
    }
}

您可以在示例 6.39 中看到将数据保存到文件是多么简单。

### 示例 6.39 src/pointer-container/libraryClient.cpp

```
void save(Library& lib) {
QFile outf("libfile");
outf.open(QIODevice::WriteOnly);
QTextStream outstream(&outf);
outstream << lib.toString();
outf.close();
}
```

在示例 6.40 中，我们逐行从文件读取数据。这种方法只有在 Library::toString() 使用换行符将一个对象的数据与下一个对象分开时才有效。

### 示例 6.40 src/pointer-container/libraryClient.cpp

```
void read(Library& lib) {
const QString sep(":");
const int BADLIMIT(5); // max number of bad lines
QString line, type;
QStringList objdata;
QFile inf("libfile");
inf.open(QIODevice::ReadOnly);
QTextStream instr(&inf);
int badlines(0);

while(! instr.atEnd()) {
    if(badlines > BADLIMIT) {
        qDebug() << "Too many bad lines! Aborting.";
        return;
    }

    line = instr.readLine();
    objdata = line.split(sep);
    if(objdata.isEmpty()) {
        qDebug() << "Empty Line in file!";
        ++badlines;
    }
    else if(! TYPES.contains(objdata.first())) {
        qDebug() << "Bad type in line: " << objdata.join(";;");
        ++badlines;
    }
    else
        add(lib, objdata);
}
}
```

从键盘获取数据必然更加复杂，因为每个数据项都必须被请求，并在可能的情况下进行验证。在示例 6.41 所示的客户端代码中，我们为每个 refItem 类都有一个提示函数，它返回一个 QStringList，我们可以将其传递给该类的相应构造函数。

### 示例 6.41 src/pointer-container/libraryClient.cpp

```
[ ... ]

QStringList promptRefItem() {
    const int MAXCOPIES(10);
    const int ISBNLEN(13);
    int copies;
    QString str;
    QStringList retVal;
    while(1) {
        cout << "ISBN (" << ISBNLEN << " digits): " << flush;
        str = cin.readLine();
        if(str.length() == ISBNLEN) {
            retVal << str;
            break;
        }
    }
    cout << "Title: " << flush;
    retVal << cin.readLine();
    while(1) {
        cout << "Number of copies: " << flush;
        copies = cin.readLine().toInt();
        if(copies > 0 and copies <= MAXCOPIES) {
            str.setNum(copies);
            break;
        }
    }
    retVal << str;
    return retVal;
}

QStringList promptBook() {
    static const int MINYEAR(1900), MAXYEAR(QDate::currentDate().year());
    int year;
    QStringList retval(promptRefItem());
    QString str;
    cout << "Author: " << flush;
    retval << cin.readLine();
    cout << "Publisher: " << flush;
    retval << cin.readLine();
    while(1) {
        cout << "Copyright year: " << flush;
        year = cin.readLine().toInt();
        if(year >= MINYEAR and year <= MAXYEAR) {
            str.setNum(year);
            break;
        }
    }
    retval << str;
    return retval;
}

QStringList promptReferenceBook() {
    int idx(0);
    bool ok;
    QString str;
    QStringList retval(promptBook());
    QStringList cats(ReferenceBook::getRefCategories());
    while(1) {
        cout << "Enter the index of the correct Reference Category: ";
        for(int i = 0; i < cats.size(); ++i)
            cout << i << " " << cats.at(i) << endl;
        cout << "0. None of these" << flush;
        idx = cin.readLine().toInt(&ok);
        if(ok) {
            retval << str.setNum(idx);
            break;
        }
    }
    return retval;
}
```

```
void enterData(Library& lib) {
    QString typestr;
    while(1) {
        cout << "Library item type: " << flush;
        typestr = cin.readLine();
        if(not TYPES.contains(typestr)) {
            cout << "Please enter one of the following types:\n"
                 << TYPES.join(", ") << endl;
            continue;
        }
        break;
    }
    QStringList objdata;
    switch (TYPES.indexOf(typestr)) {
    case BOOK: objdata = promptBook();
        break;
    case REFERENCEBOOK: objdata = promptReferenceBook();
        break;
    [ . . . ]
    default:
        qDebug() << "Bad type in enterData()";
    }
    objdata.prepend(typestr);
    add(lib, objdata);
}
```

main() 函数如示例 6.42 所示。

### 示例 6.42 src/pointer-container/libraryClient.cpp

```
{ . . . }
int main() {
    Library lib;
    while (1) {
        switch(nextTask()) {
        case READ: read(lib);
            saved = false;
            break;
        case ADD: enterData(lib);
            saved = false;
            break;
        case FIND: find(lib);
            break;
        case REMOVE: remove(lib);
            saved = false;
            break;
        case SAVE: save(lib);
            saved = true;
            break;
        case LIST: list(lib);
            break;
        case QUIT: prepareToQuit(lib);
            break;
        default:
            break;
        }
    }
}
```

您可以在第 6.10.2 节中完善和改进此应用程序。

### 6.10.1 练习：指针容器

- 1. 假设您需要编写一个汽车零件库存控制系统。
  - 编写一个 UML 类图，包含名为 AutoPart 的基类以及 EnginePart、BodyPart、Accessory 等一些子类，还有 Alternator、Fender、Radiator、SeatBelt 等具体零件类。
  - 编写（但不实现）您的类的类定义。需要哪些基类函数？
  - 您将如何保证只有具体零件类可以被实例化？

- 2. 图 6.9 中的类旨在帮助组织学院图书馆的电影收藏。
  - a. 实现 Film 类。确保构造函数具有足够的参数来初始化所有数据成员。我们建议在 Entertainment 类中使用枚举类型 FilmTypes（动作、喜剧、科幻……）和 MPAARatings（G、PG、PG-13……）。
  - b. 将 FilmList 类实现为 Film 指针的容器。确保 addFilm() 函数不允许同一部电影被添加多次。

  这里可以使用基类函数（如 contains() 或 indexOf()）吗？

  - c. 编写客户端代码来测试这些类。将娱乐电影和教育电影混合放入 FilmList 中，并调用所有成员函数。

![](img/12fdd2321a174fc4308428425c32fe0d_255_0.png)

### 图 6.9 Film 类

拥有一个指针容器引发了如何销毁它的问题。如果您只是简单地“做正确的事”，定义一个 FilmList 析构函数来访问其每个指针并将其删除，那么您就必须担心客户端代码中包含一个带有 FilmList 值参数的函数的情况。请记住，每个值参数都会导致相应实参的副本被创建。该副本在函数返回时被销毁。您应该如何处理 FilmList 对象的复制和销毁？

FilmList 类使您能够利用多态性，但将 Film 指针暴露给了客户端代码。到目前为止，这种设计违反了我们之前关于使用指针的警告。一般来说，指针必须对客户端代码隐藏。我们将在第 16.3 节讨论解决此问题的一种方法。

- 3. 通过添加一个 LibraryUI 类来完善我们对扩展示例：简单图书馆的解决方案，该类处理与用户的交互，如图 6.10 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_256_0.png)

### 图 6.10 Library—版本 2

当您添加该类时，应使用示例 6.43 中的客户端代码来测试您的系统。

### 示例 6.43 src/pointer-container/libraryClient-v2.cpp

```
#include "libraryui.h"
#include "library.h"

bool saved(false);

int main() {
  Library lib;
  LibraryUI libui(lib);
  while(1) {
    switch(libui.nextTask()) {
    case LibraryUI::READ: libui.read();
      saved = false;
      break;
    case LibraryUI::ADD: libui.enterData();
      saved = false;
      break;
    case LibraryUI::FIND: libui.find();
      break;
    case LibraryUI::REMOVE: libui.remove();
      saved = false;
      break;
    case LibraryUI::SAVE: libui.save();
      saved = true;
      break;
    case LibraryUI::LIST: libui.list();
      break;
    case LibraryUI::QUIT: libui.prepareToQuit(saved);
      break;
    default:
      break;
    }
  }
}
```





- 4. 完善你对问题 3 的解决方案，使每个类都有其对应的 UI 类，如图 6.11 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_258_0.png)

图 6.11 库—第 3 版

- 5. 修改 Library 类的实现，使其派生自 QMap<QString, RefItem*>，其中 QString 键为 ISBN 代码。

## 6.11 复习问题

- 1. 函数与方法有什么区别？
- 2. 基类函数被隐藏是什么意思？什么会导致这种情况发生？
- 3. 哪些成员函数不能从基类继承？解释原因。
- 4. 鉴于示例 6.44 中的定义，回答示例 6.45 中的问题。

## 示例 6.44 src/quizzes/virtual-quiz.cpp

```
class Shape {
public:
    virtual void draw(Position p);
    virtual void draw(PaintEngine* pe, Position p);
};

class Square : public Shape {
public:
    void draw(Position p);
private:
    void draw(int x, int y);
};

int main() {
    Position p(4,3);
    Position q(5,6);
    PaintEngine* pe = ...;
    Square sq;

    sq.draw(p);        1
    sq.draw(pe, p);    2
    sq.draw(3,3);      3

    Shape* sp = &sq;   4
    sp->draw(pe, q);   5
    sp->draw(3,2);     6
}
```

- 1 _______
- 2 _______
- 3 _______
- 4 _______
- 5 _______
- 6 _______

## 示例 6.45 src/quizzes/virtual-questions.txt

- 1. 调用的是哪个方法？
  - a. Shape::draw()
  - b. Square::draw()
  - c. 错误 - 方法被隐藏
  - d. 错误 - 方法不可访问
  - e. 错误 - 没有这样的方法

- 2. 调用的是哪个方法？
  - a. Shape::draw()
  - b. Square::draw()
  - c. 错误 - 方法被隐藏
  - d. 错误 - 方法不可访问
  - e. 错误 - 没有这样的方法

- 3. 调用的是哪个方法？
  - a. Shape::draw()
  - b. Square::draw()
  - c. 错误 - 方法被隐藏
  - d. 错误 - 方法不可访问
  - e. 错误 - 没有这样的方法

- 4. 调用的是哪个方法？
  - a. Shape::draw()
  - b. Square::draw()
  - c. 错误 - 方法被隐藏
  - d. 错误 - 方法不可访问
  - e. 错误 - 没有这样的方法

- 5. 调用的是哪个方法？
  - a. Shape::draw()
  - b. Square::draw()
  - c. 错误 - 方法被隐藏
  - d. 错误 - 方法不可访问
  - e. 错误 - 没有这样的方法

- 6. 调用的是哪个方法？
  - a. Shape::draw()
  - b. Square::draw()
  - c. 错误 - 方法被隐藏
  - d. 错误 - 方法不可访问
  - e. 错误 - 没有这样的方法

5. 考虑另一个形状类，并回答以下问题。可能有多个正确答案。

## 示例 6.46 src/quizzes/abstract-quiz.cpp

```
/* Consider the following header file, assume the
class definitions are in a .cpp file somewhere. */
class Shape {
public:
    explicit Shape(Point origin);
    virtual void draw(PaintDevice* pd) = 0;
    virtual void fill(PaintDevice* pd) = 0;
    virtual String name() const;
    Point origin() const;
private:
    Point m_origin;
};

class Rectangle : public Shape {
public:
    Rectangle(Point origin, int width, int height);
    void draw(PaintDevice* pd);
private:
    int m_width, m_height;
};

class Square : public Rectangle {
public:
    Square(Point origin, int width);
};
```

/* 1. 所有类中哪些方法是纯虚函数？
a. origin
b. draw
c. fill
d. draw 和 fill
e. draw、fill 和 name。 */

/* 2. 哪些类是抽象类？
a. Shape
b. Rectangle
c. Square
d. Shape 和 Rectangle
e. 它们全部。 */

/* 3. 以下哪些构造函数实现是有效的？

Rectangle::Rectangle(Point origin, int width, int height)

a. { m_width = width; m_height = height; }
b. : m_origin(origin), m_width(width), m_height (height) { }
c. Shape(origin) { m_width = width; m_height = height; }
d. { m_origin = origin; m_width = width; m_height = height; }
e. : Shape(origin), m_width(width), m_height(height) { }

*/

6. 阅读示例 6.47 中的代码，并回答示例 6.48 中的问题。

## 示例 6.47 src/quizzes/virtual-destructors-quiz.cpp

```
#include <QDebug>

class Base {
public:
    Base() { ++sm_bases; }
    ~Base() { --sm_bases; }
    void a();
    virtual void b();
protected:
    static int sm_bases;
};

class Derived : public Base {
public:
    Derived() { ++sm_derivs; }
    ~Derived() { --sm_derivs; }
    void a();
    void b();
    static void showCounts() {
        qDebug() << sm_bases << sm_derivs;
    }
protected:
    static int sm_derivs;
};

int Base::sm_bases(0);
int Derived::sm_derivs(0);
void Base::a() { qDebug() << "Base::a()" ; }
void Base::b() { qDebug() << "Base::b()" ; }

void Derived::a() { qDebug() << "Derived::a()"; }
void Derived::b() { qDebug() << "Derived::b()"; }

void foo() {
    Derived d1;
    Base b1;
    Base* bp = new Derived();
    bp->a();
    bp->b();
    delete bp;
    Derived::showCounts();
} 1

int main() {
    Base b;
    Derived d;
    foo();
    Derived::showCounts();
} 2
```

- 1 _______________
- 2 _______________

## 示例 6.48 src/quizzes/virtual-destructors-quiz.txt

- 1. 第一次调用 showCounts() 的输出是什么？

  - a. 4 3
  - b. 3 2
  - c. 2 2
  - d. 1 1
  - e. 3 4

- 2. 第二次调用 showCounts() 的输出是什么？

  - a. 1 2
  - b. 1 1
  - c. 0 0
  - d. 2 2
  - e. 2 1

7. 在扩展示例：一个简单的库中，随着集合的发展，ReferenceBook 类中的 RefCategory 枚举很可能会添加新项。应避免哪些陷阱，应施加哪些规则，才能使这种增长在不遇到这些陷阱的情况下发生？

# 库与设计模式

库是以可复用方式组织的代码模块组。本章讨论了它们的构建、复用和设计方法。设计模式也将被介绍和讨论。

术语 **平台** 是指硬件架构（尤其是中央处理单元 (CPU)）和软件框架（尤其是操作系统 (OS)）的特定组合。每个计算机系统只能执行用其自身低级、特定于平台的语言编写的代码。这种低级机器语言不类似任何自然人类语言，且很少有程序员能直接使用它进行开发。

为了最佳利用编程资源（尤其是程序员时间），你使用高级语言（例如 C++）编写程序，以便以一种与你自身自然语言（例如英语）相当接近的形式表达和共享你的想法和精确指令。将高级代码中的每个项目翻译成机器语言，以便在特定计算机平台上执行，这项工作由编译器处理。³

¹ 例如，Intel Core 2 Duo 或 SPARC64“Venus” ² 例如，Linux、Windows 7、Mac OS X

对代码复用价值的广泛认可不断增加了对代码库的需求（和生产），这些代码库存储了有用、可复用、已编译的代码，以便程序员可以利用其功能而无需处理任何源代码。当你在适当的源代码模块中 #include 其头文件（指定其应用程序编程接口 (API)）时，库模块即被复用。你已经从标准库（例如 iostream 和 string）和 Qt（例如 QString、QTextStream 和 QList）中复用过几个这样的模块。当你从库中复用一个项目时，在构建过程中，链接器的工作是建立你编译代码中的项目引用与已编译库代码中的项目定义之间的适当连接。生成的可执行文件必须在运行时找到并动态链接到已编译库（称为运行时库）。已编译库代码不需要被合并到可执行文件中，因为它可以在运行时动态链接。这会导致更小的可执行文件和更高效的内存使用。

lib 是一个包含一个或多个已编译文件（称为目标文件）的文件，这些文件已编入索引，以便链接器轻松定位符号（例如类名、类成员、函数、变量等）及其定义。将多个目标文件收集到单个 lib 中可以显著加快链接过程。

C++ 库可以以几种不同的方式打包：

- 开源软件包
- 开发包
- 运行时库

开源软件包通常作为包含所有源代码和头文件以及构建脚本和文档的压缩存档分发。开发包（有时被 Linux 包管理器称为 -devel 包）通常作为包含 lib 及其关联头文件的存档分发。这种格式使你能够在不提供源代码的情况下分发库。其他人仍然可以使用它编译他们的应用程序。运行时库由一个不带其关联的 lib 文件组成

3 Java 编译器通过将 Java 代码编译为称为字节码的中间状态来生成平台无关代码，然后由特定于平台的 Java 虚拟机将其翻译成机器语言。这种安排以性能为代价换取了平台独立性的显著优势。





headers，因此它只能用于执行已使用该库构建的应用程序。

总而言之，C++ 代码可以以多种方式组织和打包，这有助于代码共享和重用。

表 7.1 定义了一些描述代码容器的术语。

| 术语 | 可见属性 | 描述 |
|---|---|---|
| class | class Classname { body } ; | 函数和数据成员的集合，以及其生命周期管理（构造函数和析构函数）的描述 |
| namespace | namespace name { body } ; | 类、函数和静态成员的声明和定义的集合，可能跨越多个文件 |
| 头文件 | .h | 类定义、模板定义、函数声明（带默认参数定义）、内联定义、静态对象声明 |
| 源代码模块 | .cpp | 函数定义、静态对象定义 |
| 编译的"对象"模块 | .o 或 .obj | 每个 .cpp 模块都编译成二进制模块，作为构建库或可执行文件的中间步骤。 |
| 库 | .lib 或 .la（如果是动态库则为 .so 或 .dll） | 链接在一起的对象文件的索引集合。库中的任何代码模块都不得存在 main() 函数。 |
| 开发包 | .lib + 头文件 | 附带头文件的库 |
| 应用程序 | Windows 上的 .exe；*类Unix* 上没有特定扩展名 | 链接库形成应用程序的对象文件集合。包含恰好一个名为 main() 的函数定义。 |

## 7.1 构建和重用库

我们的许多示例都与我们提供的各种库链接。您可以从我们的 [分发] 目录下载包含我们使用的代码和库的 tarball src.tar.gz。⁴ 解压 tarball 并创建一个 shell/环境变量 CPPLIBS，其中包含 src/libs 目录的绝对路径。

- URL 可以在“参考书目”中找到。

> **注意**
> 当我们设置重用这些库的项目时，我们总是假设 shell/环境变量 CPPLIBS（Windows 中为 %CPPLIBS%）已正确设置为包含 libs 根目录。
> 该变量用于两个目的：它是我们（或您）提供的所有 C++ 库源代码的父目录，也是这些库的编译共享对象代码的目标目录。

qmake 可以使用 $$(CPPLIBS) 语法从项目文件内部访问诸如 CPPLIBS 之类的环境变量。qmake 还可以包含其他项目文件（片段）。例如，示例 7.1 中的项目文件包含文件 common.pri，用于您在示例 1.6 中之前看到的常见应用程序构建设置。

### 示例 7.1 src/xml/domwalker/domwalker.pro

```
# include common qmake settings
include (../../common.pri)

# this project depends on libdataobjects:
LIBS += -ldataobjects

# this directory contains the libraries:
LIBS += -L$$(CPPLIBS)

# Search here for headers:
INCLUDEPATH += . $$(CPPLIBS)/dataobjects

QT += xml gui

CONFIG += console
TEMPLATE = app

SOURCES += main.cpp slacker.cpp domwalker.cpp xmltreemodel.cpp
HEADERS += slacker.h domwalker.h xmltreemodel.h
```

此外，该项目向 LIBS 和 INCLUDEPATH qmake 变量添加了一些值，以便项目可以找到依赖的库和头文件。

### 命令

```
qmake -project
```

生成的项目文件仅基于当前工作目录的内容包含信息。特别是，qmake 无法知道构建项目所需的外部库。如果您的项目依赖于外部库，则必须编辑项目文件并向 INCLUDEPATH 和 LIBS 变量添加赋值。之后，重新运行 qmake -project 会覆盖这些更改，因此请勿这样做。

例如，假设您开发一个使用我们 dataobjects 库的应用程序。头文件位于 $CPPLIBS/dataobjects，lib 共享对象文件位于 $CPPLIBS。然后，您必须将以下行添加到项目文件中：

```
INCLUDEPATH += $$(CPPLIBS)/dataobjects    # the source header files
LIBS += -L$$(CPPLIBS)    # add to the lib search path
LIBS += -ldataobjects    # link with libdataobjects.so
```

对 LIBS 变量的赋值通常包含两种直接传递给编译器和链接器的链接器开关。有关链接器开关含义的更多信息，请参见第 C.3 节。

### 7.1.1 组织库：依赖管理

如果两个程序元素中的一个重用另一个，则它们之间存在依赖关系；也就是说，构建、使用或测试其中一个（重用方）需要另一个（被重用方）的存在和正确性。在类的情况下，如果被重用类的接口发生变化时重用类的实现必须随之更改，则存在依赖关系。

描述这种关系的另一种方式是：如果构建 ProgElement1 需要 ProgElement2，则可以说 ProgElement1 依赖于 ProgElement2。

如果编译时必须将 ProgElement1.h #include 到 ProgElement2.cpp 中，则此依赖是编译时依赖。

如果对象文件 ProgElement2.o 包含在 ProgElement1.o 中定义的符号，则这是链接时依赖。

图 7.1 使用 UML 图显示了重用方 ClassA 和重用方 ClassB 之间的依赖关系。

![](img/12fdd2321a174fc4308428425c32fe0d_268_0.png)

### 图 7.1 依赖

ClassA 和 ClassB 之间的依赖关系可能以多种方式产生。在以下每种情况下，ClassB 接口的更改可能需要更改 ClassA 的实现。

- ClassA 具有一个数据成员，该成员是 ClassB 对象或指针。
- ClassA 派生自 ClassB。
- ClassA 具有一个接受 ClassB 类型参数的函数。
- ClassA 具有一个使用 ClassB 静态成员的函数。
- ClassA 向 ClassB 发送消息（例如，信号）。

在每种情况下，都需要在 ClassA 的实现文件中 #include ClassB。

在图 7.2 所示的包图中，我们展示了我们自己的 libs 库集合的部分内容。图中显示了直接和间接依赖关系。本节关注库之间的依赖关系（由虚线箭头指示）。

![](img/12fdd2321a174fc4308428425c32fe0d_269_0.png)

### 图 7.2 库及其依赖关系

⁵ 我们在第 8.5 节中讨论信号和槽。

如果您想重用图 7.2 中显示的库之一，则需要确保其所有依赖库也是项目的一部分。例如，如果您使用 `filetagger` 库，则存在一条依赖链，要求您还提供 `dataobjects` 库（例如，MetaData 类派生自 DataObject）和 `taglib` 库（例如，filetagger 使用 taglib 加载元数据）。如果您想使用 `sqlmetadata`，则需要 QtSql，即 Qt 的 SQL 模块。

代码重用是一项宝贵且重要的目标，但它总会产生依赖关系。在设计类和库时，您需要确保尽可能少地产生不必要的或无意的依赖关系，因为它们往往会减慢编译时间并降低类和库的可重用性。每个 `#include` 指令都会产生一个依赖关系，并应仔细检查以确保其确实必要。在头文件中尤其如此：每次 `#include` 头文件时，它都会带上其所有 `#include`，因此依赖数量会相应增长。

> 类的前置声明将其名称声明为有效的类名，但省略其定义。这允许该名称用作指针和引用的类型，前提是在这些指针和引用被解引用之前未遇到定义。前置声明使类可以具有循环关系，而不会在头文件之间产生循环依赖（编译器不允许这样做）。

在类定义头文件中，一个很好的遵循规则是：如果前置声明足够，请勿使用 `#include`。例如，头文件 "classa.h" 可能如下所示：

```
#include "classb.h"
#include "classd.h"
// other #include directives as needed
class ClassC ; // forward declaration
class ClassA : public ClassB {
public:
    ClassC* f1(ClassD);
    // other stuff that does not involve ClassC
};
```





此定义中存在（至少）两个有意的复用依赖：ClassB 和 ClassD，因此两个 #include 指令都是必需的。然而，对 ClassC 的前向声明就足够了，因为类定义只使用该类的指针。

依赖管理是一个重要问题，它是多篇文章的主题，并且已经开发出各种工具。两个开源工具是

- cinclude2dot，一个 Perl 脚本，用于分析 C/C++ 代码并生成依赖图。
- Makedep，一个用于大型软件项目的 C/C++ 依赖生成器，它解析目录树中的所有源文件，并构建一个用于包含在 Makefile 中的大型依赖文件。

6 http://www.flourish.org/cinclude2dot/

7 http://sourceforge.net/projects/makedep

### 7.1.2 安装库

库编写并测试完成后，会在构建过程结束时安装到 qmake 变量 DESTDIR 指定的目录中。例如，我们的 dataobjects 库的项目文件包含以下相关行：

```
TEMPLATE = lib # Build this as a library, not an application
DESTDIR=$$(CPPLIB) # Place the compiled shared object code here
```

对于库模板，qmake 可以生成带有 install 目标的 Makefile，因此命令

```
make install
```

在构建成功后，会将库复制到某个特定位置。例如，在 *类 Unix* 平台上，你可以将以下行添加到 dataobjects 的项目文件中：

```
target.path=/usr/lib
INSTALLS += target
```

然后，只要你在那里有写入权限，命令

```
make install
```

将把 libdataobjects.so 文件及其关联的符号链接复制到目录 /usr/lib，从而使该库可供登录该计算机的任何人使用。

如果需要重新定位库，过程因平台而异。在 Windows 中，你可以将其 .dll 文件复制到 PATH 变量中列出的适当目录。在 *类 Unix* 中，你可以将共享对象文件及其关联的符号链接复制到 /etc/ld.so.conf 中列出的目录或 LD_LIBRARY_PATH 变量中列出的目录。

在开发期间，通常只需在 CPPLIBS 目录中构建和安装库，并适当调整 LD_LIBRARY_PATH。在 *类 Unix* 系统上，如果你遵循了我们的建议并始终使用 CPPLIBS 环境变量，则只需添加以下行

```
export LD_LIBRARY_PATH=$CPPLIBS
```

到你的 .bashrc 文件中，放在定义 CPPLIBS 的那一行下面。在部署时，在 *类 Unix* 平台上，可能希望将库安装到 /usr/local，这是一个所有其他用户都可访问的系统范围位置。这将需要超级用户权限。

> **NOTE** 环境变量 QTDIR 不是 Qt 所必需的，但我们有时在书的不同部分使用它来指代未解压的 Qt tarball 的基目录。它提供了一种方便的方式来引用 Qt 的示例、教程、二进制文件和库的位置。但是，在 Ubuntu 或 Debian 等系统上，Qt 被拆分为多个文件夹并安装到不同位置，QTDIR 不应该，也未被定义。在这种情况下，你可以将我们对 QTDIR 的使用解释为“Qt 二进制文件的父目录”或“Qt 示例的父目录”（在该情况下可能是两个不同的目录）。

> **TIP** 在 Microsoft 平台上构建动态链接库（DLL）更为复杂，因为你需要为每个库定义一个唯一的“导出器”宏。此宏会根据头文件是从其自身库还是外部程序包含而扩展为适当的导出或导入 __declspec()。你可以使用一个方便的预处理器宏 Q_DECL_EXPORT，它定义在 <qglobal.h> 中，可以有条件地开启或关闭 declspec，并在适当的时候导入或导出标识符。例如，在 libdataobjects 中，我们定义了一个导出宏，如示例 7.2 所示，名为 DOBJ_S_EXPORT。

### 示例 7.2 src/libs/dataobjects/dobjs_export.h

```
#include <QtGlobal>
#if defined DOBJS_EXPORT
/* This macro is only for building DLLs on Windows. */
#if defined Q_OS_WIN
#define DOBJS_EXPORT
#elif defined(DATAOBJECTS_DLL)
#define DOBJS_EXPORT Q_DECL_EXPORT
#else
#define DOBJS_EXPORT Q_DECL_IMPORT
#endif
#endif
```

此宏仅在从 dataobjects.pro 定义 DATAOBJECTS_DLL 时导出符号：

```
win32 {
    CONFIG(dll) {
        DEFINES += DATAOBJECTS_DLL
    }
}
```

现在，对于要导出到 DLL 的任何类，只需将宏放在类定义中的 class 关键字和类名之间：

```
class DOBJS_EXPORT DataObject : public QObject {
    [...]
}
```

在 qtcentre.org 上有一个关于此主题的帖子，在你构建第一个 DLL 时可能会为你节省大量时间。

http://www.qtcentre.org/forum/showthread.php?t=1080

> **NOTE**
> QLibrary 类具有方法，可帮助你以平台无关的方式在运行时加载和卸载动态库。

## 7.2 练习：安装库

本书中的许多示例使用了为本书编写的库中包含的类。这些类的源代码可供下载。包含 API 文档，使用 Doxygen 生成。在此练习中，你可以了解如何构建和安装一些库。

以下是针对 *类 Unix* 平台安装库以供本书示例使用的说明。如需获取在 Windows 上使用 MinGW 安装 Qt 和 MySQL 的帮助，请查阅 QtCentre Wiki。

正如我们在第 7.1 节和第 7.1.2 节中建议的：

- 为你的 C++/Qt 工作创建一个专用目录；例如，~/op/projects/。
- 从 [dist] 目录下载 src.tar.gz。
- 在新目录中解压此 tarball。这应该会生成一个 libs 目录，其中包含若干子目录，包括 libs/dataobjects 和 libs/customer。
- 检查 libs 目录中名为 libs.pro 的 subdirs 项目文件。
- 它旨在构建库和测试。
- 随意注释掉你不打算使用的库和测试，但不要更改库的顺序。
- 创建一个名为 CPPLIBS 的 shell/环境变量，其中包含新 libs 目录的绝对路径。为方便起见，你可以将此环境变量的定义放在 shell 脚本中，如示例 7.3 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_274_0.png)

### 注意

如果你决定在 libs.pro 中注释掉特定的库目录，则还应该在 libs/tests/tests.pro 中注释掉相应的测试目录（否则 libs 的测试部分将无法构建）。

提示：你可以通过在行首插入井号字符 # 来注释掉项目文件中的任何一行。

9 来自我们的 [dist] 目录。

10 http://wiki.qtcentre.org/index.php?title=Building_the_QMYSQL_plugin_on_Windows_using_MinGW

11 URL 可在“参考文献”中找到。

### libs.pro

```
TEMPLATE = subdirs
CPPLIBS=$$(CPPLIBS)
isEmpty(CPPLIBS) {
    error("Define CPPLIBS environment variable to point to this location.")
}
SUBDIRS += dataobjects \
    actioneditor \
    customer \
    metadata \
    #
    #    sqimetadata
```

从 libs 目录分两步构建库：

1. qmake -recursive // 在 $CPPLIBS 和每个子目录中创建 Makefiles。
2. make // 构建库和测试（按 He）。

验证库是否已构建，并且共享对象文件（例如 libdataobjects.so）位于 CPPLIBS 目录中。以下是典型 Linux 机器上的缩写目录列表：

```
libs> ls -l
drwxr-xr-x 5 dataobjects
lrwxrwxrwx 1 libactioneditor.so -> libactioneditor.so.1.0.0
lrwxrwxrwx 1 libactioneditor.so.1 -> libactioneditor.so.1.0.0
lrwxrwxrwx 1 libactioneditor.so.1.0 -> libactioneditor.so.1.0.0
-rwxrwxr-x 1 libactioneditor.so.1.0.0
[...]
lrwxrwxrwx 1 libdataobjects.so -> libdataobjects.so.1.0.0
lrwxrwxrwx 1 libdataobjects.so.1 -> libdataobjects.so.1.0.0
lrwxrwxrwx 1 libdataobjects.so.1.0 -> libdataobjects.so.1.0.0
-rwxr-xr-x 1 libdataobjects.so.1.0.0
-rw-r--r-- 1 libs.pro
-rw-r--r-- 1 Makefile
libs>
```

12 在构建我们的一些库之前，你可能需要安装一些专门的 Qt 包。例如，我们的 phononmetadata 库需要 libphonon-dev 包。链接器会告知你这些依赖项。

13 或者在 Windows 上，libdataobjects.lib 和 dataobjects.dll，后者必须位于 PATH 中列出的目录，因此请务必将 $CPPLIBS 添加到你的 PATH 中。




以 `drwxr-xr-x` 开头的行是目录。以 `lrwxrwxrwx` 开头的行是符号链接。使用 Google 查找每个共享对象文件为什么有三个符号链接。

## 修复链接器路径

- 使用适当的语法，将 `CPPLIBS` 添加到 shell/环境变量 `LD_LIBRARY_PATH`（*类 Unix*）或 `PATH`（win32）中。
- 创建一个 `projects/tests` 目录。这是您可以存放用于测试各种库组件的代码的地方。
- 运行随 libs 压缩包附带的测试应用程序。它们位于 `libs/tests` 的子目录中，对应于您构建的库。

> 在 *类 Unix* 平台上，通常使用 shell 脚本来定义环境变量。示例 7.3 展示了一个处理此任务的 bash shell 脚本。

### EXAMPLE 7.3 src/bash/env-script.sh

```
export CPPLIBS=$HOME/cop/projects/libs
export LD_LIBRARY_PATH=$CPPLIBS
```

注意此脚本中的 bash 语法细节：

- 环境变量 `HOME` 包含您个人“主目录”的绝对路径。您也可以使用波浪号符号 - `~` 来实现此目的。
- 赋值语句左侧的环境变量没有美元符号 `$` 前缀。
- 赋值语句右侧的环境变量必须带有 `$` 前缀。
- 如果环境变量需要成为环境的一部分（而不仅仅是脚本文件的局部变量），则需要使用 `export` 命令。

您可以通过键入以下命令之一来运行此脚本：

```
source env-script.sh
or
. env-script.sh
```

注意第二个版本开头的点（.）。在 bash shell 中，点等同于 source 命令。

如果要确保这些环境变量在每次启动 shell 时自动设置，可以从 ~/.bashrc 中 source 该脚本，该脚本在每次 bash 启动时自动运行（例如，每次打开终端或控制台时）。

Hamish Whittal 整理了一份关于 Shell 脚本编写的不错的在线指南。14

## 7.3 框架与组件

类的组织不仅限于简单的继承。精心设计的框架使您能够更轻松地查找和重用组件。所有大型软件项目都构建在框架之上，我们将讨论当今使用的一些更流行的框架。

代码重用在现代编程中优先级很高。过去，计算机时间昂贵，而程序员时间相对便宜，但现在情况正好相反。如今，所有软件都是由构建块（本身也是软件片段）构建的。您永远不会从零开始开发应用程序。重新发明和重新实现已由公认专家设计、实现、完善和测试的东西，是对程序员时间的浪费。

框架是一组（通常是大型的）通用（或特定领域）类和约定的集合，旨在提高设计的一致性。框架常用于创建图形应用程序、数据库应用程序或其他复杂的软件。

框架拥有文档齐全的公共 API。API 是对库中公共函数、类和接口的描述。要实现框架，会使用设计模式。使用设计模式进行开发涉及查找相关对象和可能的层次结构。所使用的类和模式都有良好的描述性名称，以便您可以定义一次并在其他地方重用。我们将在 7.3 节中简要讨论设计模式。

Qt 是许多用于构建跨平台应用程序的可重用组件的开源面向对象框架之一。其他值得了解的有：

- boost¹⁵—一个开源的跨平台 C++ 实用类库。
- mono¹⁶—Microsoft .NET 的开源实现，即 C# 的 API，构建在 libgtk 之上。
- libgtk, libgtk++—定义 Gnome 桌面、Mozilla、Dia、GAIM、GIMP、Evolution、OpenOffice 以及许多其他开源程序所使用的小部件的库。
- wxWidgets¹⁷—另一个 C++ 跨平台小部件工具包。
- Wt¹⁸—一个类似于 Qt 的框架，用于使用 boost 和 AJAX 构建 Web 应用程序。¹⁹

使用像 Qt 这样的多平台框架，您可以从他人的创造性努力中获得巨大的收益。严格使用 Qt 构建的软件将基于已经由成千上万名程序员在 Windows、Linux 和 Mac OS/X 上测试过的组件。

像 Qt（以及 Gtk++，即跨平台 GNU 工具包）这样的工具包在每个平台上的实现方式不同。这就是为什么基于 Qt 的应用程序在 Linux 上看起来像 KDE 应用程序，而在 Windows 上看起来像 Windows 应用程序。

## 7.4 设计模式

设计模式是面向对象软件设计中常见问题的高效且优雅的解决方案。它们是高级抽象模板，可以应用于特定类型的设计问题。

在他们有影响力的书籍 *设计模式* [Gamma95] 中，Erich Gamma、Richard Helm、Ralph Johnson 和 John Vlissides（常被亲切地称为“四人组”）分析了 23 种特定模式。每种模式都有专门的章节，描述以下内容：

¹⁵ http://www.boost.org
¹⁶ http://www.mono-project.com/
¹⁷ http://www.wxwidgets.org
¹⁸ http://www.webtoolkit.eu/wt
¹⁹ AJAX 是 Asynchronous JavaScript And XML 的缩写，是一种客户端的 JavaScript 和 XML-rpc 系统，可在网页中提供具有 GUI 行为的列表/树状视图。

- 模式名称。
- 可能应用该模式的问题类型的描述。
- 对设计问题及其解决方案的抽象描述。
- 讨论应用模式时可能出现的结果和权衡。

设计模式用于许多不同的目的。大多数描述如何按职责分离代码。它们分为三类：创建型、结构型和行为型。结构型模式描述如何组织对象并将它们连接起来。行为型模式描述如何组织代码。创建型模式描述如何组织管理对象创建的代码。

“四人组”断言，设计模式是“针对特定上下文中通用设计问题而定制的通信对象和类的描述”。随着您继续使用 Qt 开发应用程序，您将看到几种设计模式的描述和示例。

一些常见的设计模式源于在编目时流行的语言和 API 的局限性方面进行绕道而行。另一方面，像 Python 这样的现代动态语言已经内置支持几种设计模式，因此在您自己的软件中实现它们是学习该语言的自然好处。Qt 也是如此。您将使用几个实现特定设计模式的 Qt 类。

### 7.4.1 序列化器模式：QTextStream 和 QDataStream

### 序列化器模式

序列化器是仅负责读取或写入对象的对象。Qt 提供了用于读写人类可读文件的 QTextStream，以及用于读写结构化二进制数据的 QDataStream。这些类是 C++ 和 Qt 中序列化器模式的实现。[Martin98]

使用 QDataStream，已经可以序列化和反序列化所有 QVariant 支持的类型，包括 QList、QMap、QVector 等。20 使用 QTextStream 时，如果您希望提取（>>）运算符能够处理自定义类型上插入（<<）运算符的输出，则必须为字符串类型定义适当的字段和记录分隔符，并使用示例数据正确编写和测试运算符。

因为这些流可以从任何 QIODevice 创建，并且还有许多其他 Qt 类使用 QIODevice 进行通信，因此您的运算符可以通过网络、管道或数据库发送对象。

示例 7.4 显示了 MetaDataValue 类（用于存储歌曲元数据的类）的输入/输出运算符函数的友元声明。这些运算符不是成员函数，因为左操作数是 QDataStream 或 QTextStream，这些类无法修改。此外，这些运算符不应是 MetaDataValue 的成员函数，因为序列化器模式的理念是将 I/O 代码与类本身分离。METADATAEXPORT 宏有助于在 Windows 平台上重用此代码。21

### EXAMPLE 7.4 src/libs/metadata/metadatavalue.h

```
[ ... ]
class METADATAEXPORT MetaDataValue {
public:
    friend METADATAEXPORT QTextStream& operator<< (QTextStream& os,
        const MetaDataValue& mdv);
    friend METADATAEXPORT QTextStream& operator>> (QTextStream& is,
        MetaDataValue& mdv);
    friend METADATAEXPORT QDataStream& operator<< (QDataStream& os,
        const MetaDataValue& mdv);
    friend METADATAEXPORT QDataStream& operator>> (QDataStream& is,
        MetaDataValue& mdv);
    friend METADATAEXPORT bool operator==(const MetaDataValue&,
        const MetaDataValue&);
[ ... ]
    virtual QString fileName() const ;
    virtual Preference preference() const ;
    virtual QString genre() const ;
    virtual QString artist() const ;
    virtual QString albumFile() const ;
```




```cpp
virtual QString trackTitle() const;
virtual QString trackNumber() const;
virtual const QImage& image() const;
virtual QTime trackTime() const;
virtual QString trackTimeString() const;
virtual QString comment() const;
[ . . . ]
protected:
    bool m_isNull;
    QUrl m_url;
    QString m_TrackNumber;
    QString m_TrackTitle;
    QString m_Comment;
    Preference m_Preference;
    QString m_Genre;
    QString m_Artist;
    QTime m_TrackTime;
    QString m_AlbumTitle;
    QImage m_Image;
};
Q_DECLARE_METATYPE(MetaDataValue);
[ . . . ]
```

- 1. 添加到 QVariant 类型系统。

每个运算符处理一个 MetaDataValue 对象。operator<<() 将其数据插入输出流。operator>>() 从输入流提取其数据。每个运算符返回左操作数的引用以支持链式调用。

示例 7.5 中的 QTextStream 运算符需要关注空白字符和分隔符，因为所有内容都以字符串形式流式输出。

## 示例 7.5 src/libs/metadata/metadatavalue.cpp

```cpp
[ . . . ]

QTextStream& operator<< (QTextStream& os, const MetaDataValue& mdv) {
    QStringList sl;
    sl << mdv.url().toString() << mdv.trackTitle() << mdv.artist() << mdv.albumTitle()
    << mdv.trackNumber() << mdv.trackTime().toString("m:ss")
    << mdv.genre() << mdv.preference().toString() << mdv.comment();
    os << sl.join("\t") << "\n";
    return os;
}

QTextStream& operator>>(QTextStream& is, MetaDataValue& mdv) {
    QString line = is.readLine();
    QStringList fields = line.split("\t");
    while (fields.size() < 9) {
        fields << "";
    }
    mdv.m_isNull = false;
    mdv.setUrl(QUrl::fromUserInput(fields[0]));
    mdv.setTrackTitle(fields[1]);
    mdv.setArtist(fields[2]);
    mdv.setAlbumTitle(fields[3]);
    mdv.setTrackNumber(fields[4]);
    QTime t = QTime::fromString(fields[5], "m:ss");
    mdv.setTrackTime(t);
    mdv.setGenre(fields[6]);
    Preference p(fields[7]);
    mdv.setPreference(p);
    mdv.setComment(fields[8]);
    return is;
}
```

- 1. 输出到 TSV（制表符分隔值）
- 2. 以 TSV 读取

示例 7.6 中所示的 QDataStream 运算符使用起来简单得多，因为它们让程序员免于承担将数据项相互分离的责任。

## 示例 7.6 src/libs/metadata/metadatavalue.cpp

```cpp
[ . . . ]
QDataStream& operator<< (QDataStream& os, const MetaDataValue& mdv) {
    os << mdv.m_Url << mdv.trackFile() << mdv.artist() << mdv.albumTitle()
       << mdv.trackNumber() << mdv.trackTime() << mdv.genre()
       << mdv.preference() << mdv.comment() << mdv.image();
    return os;
}

QDataStream& operator>> (QDataStream& is, MetaDataValue& mdv) {
    is >> mdv.m_Url >> mdv.m_TrackTitle >> mdv.m_Artist >> mdv.m_AlbumTitle
        >> mdv.m_TrackNumber >> mdv.m_TrackTime >> mdv.m_Genre
        >> mdv.m_Preference >> mdv.m_Comment >> mdv.m_Image;
    mdv.m_isNull = false;
    return is;
}
```

示例 7.7 展示了如何使用不同流的这些运算符。使用 QDataStream 的唯一缺点是生成的文件是二进制的（即，不可读）。

## 示例 7.7 src/serializer/testoperators/tst_testoperators.cpp

```cpp
[ ... ]
void TestOperators::testCase1()
{
    QFile textFile("playlist1.tsv");
    QFile binaryFile("playlist1.bin");
    QTextStream textStream;
    QDataStream dataStream;

    if (textFile.open(QIODevice::ReadOnly)) {
        textStream.setDevice(&textFile);
    }
    if (binaryFile.open(QIODevice::WriteOnly)) {
        dataStream.setDevice(&binaryFile);
    }

    QList<MetaDataValue> values;
    while (!textStream.atEnd()) {
        MetaDataValue mdv;
        textStream >> mdv;
        values << mdv;
        dataStream << mdv;
    }

    textFile.close();
    binaryFile.close();
    textFile.setFileName("playlist2.tsv");
    if (binaryFile.open(QIODevice::ReadOnly)) {
        dataStream.setDevice(&binaryFile);
        for (int i=0; i<values.size(); ++i) {
            MetaDataValue mdv;
            dataStream >> mdv;
        }
    }

    QCOMPARE (mdv, values[i]);
}
}
}
{ . . . . }
```

- 1. 以 TSV 读取。
- 2. 添加到列表。
- 3. 写入 binaryFile。
- 4. 读取二进制数据。
- 5. 它是否与之前读取的相同？

### 7.4.2 反模式

反模式（AntiPattern）一词最初由 [Koenig95] 提出，用于描述一种已被证明无效、低效或适得其反的常用编程实践。多种反模式作为解决反复出现问题的方案而产生，并被学生和其他缺乏经验的程序员采纳和传播。维基百科22上关于此主题有一篇信息丰富且不断发展的文章，对大量反模式进行了组织和简要描述。讨论反模式示例可能有助于程序员避免此类陷阱。以下是维基百科文章中选取的一小部分命名反模式。

- * 软件设计反模式
  - * 输入 kludge—未指定和实现对可能无效输入的处理。
  - * 接口臃肿—使接口过于强大和复杂，以至于难以重用或实现。
  - * 竞争危害—未看到不同事件顺序的后果。
- * 面向对象设计反模式
  - * 循环依赖—在对象或软件模块之间引入不必要的直接或间接相互依赖。
  - • God Object—拥有过多信息或过多责任的对象。这可能是由于单个类中函数过多造成的。它可能源于多种情况，但通常发生在模型和视图的代码合并在同一个类中时。

### 编程反模式

- • 硬编码—在系统实现中嵌入关于环境的假设。

- • 魔法数字—在算法中包含未解释的数字。

- • 魔法字符串—在代码中包含字符串字面量，用于比较、作为事件类型等。

### 方法论反模式

- • 复制粘贴编程—复制和修改现有代码而不创建更通用的解决方案。

- • 重复造（方）轮子—未采用现有的适当解决方案，反而采用自定义解决方案（其性能远不如现有方案）。

在图 7.3 中，customer 包含用于以 XML 格式导入和导出其各个数据成员的成员函数。

![](img/12fdd2321a174fc4308428425c32fe0d_285_0.png)

图 7.3 反模式示例

getWidget() 提供了一个特殊的 GUI 小部件，用户可以使用它从图形应用程序输入数据。此外，还有用于通过 iostream 进行输入/输出的友元函数。

这个类是一个模型，因为它保存数据并表示某个抽象实体。但是，这个类也包含视图代码，因为有 createWidget() 和 getWidget() 成员函数。此外，它还包含特定于特定 I/O 流的序列化代码。对于数据模型来说，这承担了过多的责任。这是接口臃肿反模式（Interface Bloat）的一个示例（也许还有其他几个）。

当你实现其他数据模型类（如 Address、ShoppingCart、Catalog、CatalogItem 等）时，接口臃肿可能导致的问题会立即显现出来。它们每个也需要这些方法：

- createWidget()
- importXML()
- exportXML()
- operator<<()
- operator>>()

这可能导致使用复制粘贴编程，这是另一种反模式。如果你更改数据结构，则需要对所有表示和 I/O 方法进行相应的更改。维护此代码时可能会引入错误。如果 Customer 是反射的，即它具有确定其自身成员有用信息的能力（例如，有多少个属性？它们的名称是什么？它们的类型是什么？如何加载/存储？子对象是什么？），那么你可以定义一种通用的读写对象的方法，该方法适用于 Customer 和任何其他类似的反射类。第 12 章“元对象、属性和反射编程”讨论了一个示例，展示了如何使用反射编写更通用的代码。

#### 7.4.2.1 出发点

有许多网站讨论并展示设计模式的示例。除了维基百科，你还可以访问以下任何网站：

23 友元在 2.6 节中讨论。
24 序列化是将对象的数据转换为一种形式的过程，这种形式允许数据存储在文件中或通过网络传输，以便以后可以用于重建对象。7.3.1 节讨论了序列化器模式。





- Vince Huston 的页面 25
- Douglas Schmidt 的设计模式教程 26
- Wikibooks C++ 编程/代码/设计模式 27 网站。

反模式（AntiPattern）一词已被模式社区 28 采纳，该社区维护着一个反模式目录。29

## 7.5 复习问题

- 1. 什么是平台？你使用什么平台？你学校或工作场所的实验室中可以找到什么平台？
- 2. 什么是代码复用？如何实现？它有什么好处？
- 3. 编译器的作用是什么？
- 4. 链接器的作用是什么？
- 5. 列出三种 C++ 库。
- 6. 什么是 CPPLIBS？为什么需要它？
- 7. 对于每个项目，决定它通常会出现在头文件（.h）还是实现文件（.cpp）中，并解释原因。
  - a. 函数定义
  - b. 函数声明
  - c. 静态对象声明
  - d. 静态对象定义
  - e. 类定义
  - f. 类声明
  - g. 内联函数定义
  - h. 内联函数声明
  - i. 默认参数说明符
- 8. 编译时依赖和链接时依赖有什么区别？
- 9. 什么是框架？你在使用吗？
- 10. 什么是设计模式？大多数设计模式有什么共同点？
- 11. 什么是反模式？

- 25 http://www.vincehuston.org/dp/
- 26 http://www.cs.wustl.edu/~schmidt/tutorials-patterns.html
- 27 http://en.wikibooks.org/wiki/C++_Programming/Code/Design_Patterns
- 28 http://c2.com/cgi/wiki?PatternCommunity
- 29 http://c2.com/cgi/wiki?AntiPatternsCatalog

# QObject、QApplication、信号和槽

QObject 是 Qt 库中许多重要类的基类，例如 QEvent、QApplication、QLayout 和 QWidget。我们将任何公开派生自 QObject 的类的对象称为 QObject。QObject 可以有父对象和子对象，提供了组合模式的另一种实现。它可以使用信号和槽（观察者模式的一种实现）与其他 QObject 通信。QObject 使得基于事件的编程成为可能，该编程使用 QApplication 和 Qt 的事件循环。

以下是其定义的简要概述。

```
class QObject {
public:
    explicit QObject(QObject* parent=0);
    QObject * parent () const;
    QString objectName() const;
    void setParent( QObject * parent );
    const QObjectList & children () const;
    // ... more ...
};
```

QObject 没有公共拷贝构造函数或拷贝赋值运算符。在其类定义的末尾附近有一个宏（Q_DISABLE_COPY(QObject)），它明确确保没有 QObject 可以被拷贝。QObject 不打算被拷贝。一般来说，QObject 旨在表示具有身份的唯一对象；也就是说，它们对应于具有某种持久身份的现实世界事物。此无拷贝策略的一个直接后果是，QObject 永远不能按值传递给函数。将 QObject 的数据成员复制到另一个 QObject 仍然是可能的，但生成的两个 QObject 被视为不同的对象。

### explicit 构造函数

QObject（及其派生类）的单参数构造函数应指定为 explicit，以避免发生意外转换。QObject 不打算作为临时值的持有者，并且不应能够从指针或简单值隐式创建一个。

每个 QObject 可以（最多）有一个父 QObject，以及任意数量的 QObject 子对象。换句话说，每个子对象的类型必须是 QObject 或派生自 QObject。每个 QObject 在 QObjectList 2 中存储其子对象的指针。列表本身以惰性方式创建，以最大限度地减少没有子对象的对象的开销。因为每个子对象都是 QObject 并且可以拥有任意数量的子对象集合，所以很容易看出为什么不允许拷贝 QObject。

子对象的概念有助于澄清 QObject 的身份概念和无拷贝策略。如果你将个体人类表示为 QObject，那么每个 QObject 具有唯一身份的想法是明确的。子对象的想法也同样明确。允许每个 QObject 最多有一个父对象的规则可以被视为简化此类实现的一种方式。最后，无拷贝策略凸显为一种明确的必要性。即使有可能“克隆”一个人（即将其数据成员复制到另一个 QObject），关于该人子对象的处理问题也清楚地表明，克隆体将是一个具有不同身份的独立且不同的对象。

每个 QObject 父对象管理其子对象。这意味着 QObject 的子对象在其析构函数调用期间被销毁。

- 1. 我们首先在 2.12 节讨论了关键字 explicit。
- 2. QObjectList 是 QList<QObject*> 的 typedef（即别名）。

子列表在 QObject 之间建立双向关联：

- 每个父对象知道其每个子对象的地址。
- 每个子对象知道其父对象的地址。

设置 QObject 的父对象会隐式地将其地址添加到父对象的子列表中；即，

```
objA->setParent(objB);
```

将 objA 指针添加到 objB 的子列表中。如果随后有

```
objA->setParent(objC);
```

则 objA 指针从 objB 的子列表中移除并添加到 objC 的子列表中。我们称此类操作为重新设置父对象（reparenting）。

### 父对象与基类

不应将父对象与基类混淆。父子关系旨在描述运行时对象的包含或管理。基类-派生类关系是编译时确定的类之间的静态关系。

父对象也可能是某些子对象基类的实例。这两种关系是不同的，不得混淆，尤其是考虑到您的许多对象将直接或间接派生自 QObject。图 8.1 应该澄清这一想法。

如前所述，图形用户界面（GUI）中的所有小部件都派生自 QWidget，而 QWidget 派生自 QObject。与 QObject 一样，我们将任何公开派生自 QWidget 的类的对象称为 QWidget（或者简单地称为小部件）。在 GUI 中，父子关系通常是可见的：子小部件出现在父小部件内部。在图 8.1 中，对话框小部件有几个子对象，包括：一个标签小部件、一个行编辑小部件和两个按钮小部件。它还有一个标题栏小部件，可能是对话框的父对象或兄弟对象。它通常由窗口管理器提供，并包含几个子小部件，包括使用户能够最小化、最大化或关闭对话框的按钮小部件。

子管理要求的需求在图 8.1 中也很明显。当您关闭对话框时（例如，单击右上角的小 x 按钮），您希望整个对话框窗口从屏幕上消失（即被销毁）。您不希望它的碎片（例如，奇怪的按钮或标签小部件）留在屏幕上，也不希望将所有这些清理工作的负担放在程序员身上。这就是为什么每个 `QObject` 在其析构函数被调用时负责销毁其所有子对象。这是一个自然的递归过程。当一个 `QObject` 即将被销毁时，它必须首先调用其每个子对象的析构函数；每个子对象随后必须调用其每个子对象的析构函数；依此类推。

![](img/12fdd2321a174fc4308428425c32fe0d_292_0.png)

![](img/12fdd2321a174fc4308428425c32fe0d_292_1.png)

### 图 8.1 父子对象与基类-派生类

现在考虑如果可以拷贝 `QObject` 会出现的一些问题。例如，拷贝是否应该与原对象具有相同的父对象？拷贝是否应该（在某种意义上）拥有原对象的子对象？对子列表进行浅拷贝行不通，因为那样每个子对象都会有两个父对象。在这种情况下，如果拷贝需要被销毁（例如，如果拷贝是函数调用中的值参数），那么每个子对象也需要被销毁（因为 `QObject` 必须管理其子对象）。即使使用资源共享方法，这种方法也会引入一些严重的困难。对子列表进行深拷贝可能是一项昂贵的操作，如果子对象数量很多且所指向的对象也很大。因为每个子对象



也可能有任意多个子项，这种可疑的方法会产生严重的困难。

**注意**

一般来说，没有父对象的 QObject 应该定义在程序栈上，而带有父对象的 QObject 应该动态地在堆上创建。这有助于保证正确的销毁可以进行：栈上的对象（没有父对象）将在其作用域消除时被销毁（例如，当定义它的函数返回时，或当控制流离开定义它的块时）。然后，在销毁之前，（栈）对象会销毁其（堆）子项。

## 8.1 值和对象

C++ 类型可分为两类：值类型和对象类型。

**值类型**的实例通常相对简单，占据连续的内存空间，并且可以快速复制或比较。值类型示例：`Anything*`、`int`、`char`、`QString`、`QDate` 和 `QVariant`。

### QVariant

`QVariant` 是一种特殊的联合类型，可以容纳所有可复制的内置类型和程序员定义的类型。关于 `QVariant` 及其已支持的类型（如 `QList`、`QImage`、`QString`、`QMap`、`QHash`）的一个有趣之处在于，它们都支持隐式共享、写时复制和引用计数。这意味着按值复制、传递和返回它们的代价相对较低。有关支持类型的列表，请参见 `QMetaType::Type`；有关隐式共享如何实现的更多详细信息，请参见第 11.5 节。

任何带有 `public` 默认构造函数、复制构造函数和复制赋值运算符的类都是值类型。

另一方面，**对象类型**的实例通常更复杂并维护某种标识。对象类型很少被复制（克隆）。如果允许克隆，该操作通常代价高昂，并会产生一个与原始对象具有独立标识的新对象（图）。

`QObject` 的设计者通过将其赋值运算符和复制构造函数指定为 `private`，明确确立了“不可复制”的策略。这有效地防止编译器为 QObject 派生类生成赋值运算符和复制构造函数。这种方案的一个后果是，任何尝试按值向函数传递或从函数返回 QObject 派生类的行为都会导致编译时错误。

**提示**
在堆上创建 QList、QString、QHash、QImage 或任何其他 QVariant 相关类型从来都没有充分理由。不要这样做。让 Qt 为你处理引用计数和内存管理。

## 8.2 组合模式：父对象和子对象

根据 [Gamma95]，**组合模式**旨在通过将部分-整体层次结构表示为树状结构，来促进从更简单的（组件）部分构建更复杂的（组合）对象。必须以这样的方式实现，以便客户端不需要区分简单部分和由（即包含）更简单部分组成的更复杂部分。

图 8.2 描述了组合模式。在此图中，有两个不同的类用于描述两种角色：

- 组合对象是可以包含子项的对象。
- 组件对象是可以拥有父对象的对象。

![](img/12fdd2321a174fc4308428425c32fe0d_294_0.png)

图 8.2 组件和组合体

许多 Qt 类使用组合模式：QObject、QWidget、QTreeWidgetItem、QDomNode、QHelpContentItem、QResource。组合模式几乎可以在任何基于树的结构中找到。

在图 8.3 中，你可以看到 QObject 既是组合也是组件。你可以将整体-部分关系表达为 QObject 之间的父子关系。在这样的树中，最高级别（即最“组合”）的 QObject（即树的根）将有子项但没有父对象。最简单的 QObject（即此树的叶子节点）各有一个父对象但没有子项。客户端代码可以递归地处理树的每个节点。

![](img/12fdd2321a174fc4308428425c32fe0d_295_0.png)

图 8.3 QObject：组合和组件

为了举例说明组合模式可能的用法，让我们看看萨福克大学。1906 年，创始人 Gleason Archer 决定开始向一小群想成为律师的技工传授法律原理。他有一名秘书协助，过了一段时间，又有几位教师加入。这所新学校的组织结构图非常简单：一个由多名承担不同任务的员工组成的办公室。随着企业的发展，随着新办公室和部门的增加，结构图逐渐变得更加复杂。如今，一百多年后，法学院已与文理学院、商学院、艺术与设计学院、海外校区以及许多专业办公室合并，使得组织结构图变得相当复杂，并且预计会更加复杂。图 8.4 显示了当今萨福克大学的一个缩写和简化的子结构图。

![](img/12fdd2321a174fc4308428425c32fe0d_296_0.png)

图 8.4 萨福克大学组织结构图

此图中的每个框都是一个组件。它可能是组合，并拥有子组件，而这些子组件又可能是组合或简单组件。例如，PresidentOffice 拥有个别员工（例如，校长及其助理）和子办公室（例如，DiversityServices）。此树的叶子是组织的个别员工。

你可以使用组合模式来建模此结构。树的每个节点都可以由 orgUnit 类型的对象表示。

```
class OrgUnit : public QObject {
public:
    QString getName();
    double getSalary();
private:
    QString m_Name;
    double m_Salary;
};
```

`QObject` 的公共接口使你能够构建组织的树状表示，代码实例化一个 `OrgUnit` 然后调用 `setParent()` 将其添加到相应的子列表中。

对于树中的每个 `OrgUnit` 指针 `ouptr`，按如下方式初始化其 `m_Salary` 数据成员：

- 如果 `ouptr` 指向个别员工，则使用该员工的实际工资。
- 否则将其初始化为 0。

你可以这样实现 `getSalary()` 方法：

```
double OrgUnit::getSalary() {
    QList<OrgUnit*> childlist = findChildren<OrgUnit*>();
    double salaryTotal (m_Salary);
    if(!childlist.isEmpty())
        foreach(OrgUnit* ouptr, childlist)
            salaryTotal += ouptr->getSalary();
    return salaryTotal;
}
```

从任何特定节点调用 `getSalary()` 将返回该节点为根的子树所代表的大学部分的总工资。例如，如果 `ouptr` 指向 `University`，`ouptr->getSalary()` 返回整个大学的总工资。如果 `ouptr` 指向 `EnglishDept`，则 `ouptr->getSalary()` 返回英文系的总工资。如果 `ouptr` 指向 `ProfE`，`ouptr->getSalary()` 只返回 `ProfE` 的个人工资。

### 8.2.1 查找子项

每个 `QObject` 可以拥有无限数量的 `QObject` 子项。这些子项的地址存储在一个特殊的 `QObject` 指针容器中。3 `QObject` 有一个成员函数，返回指向宿主对象所有子对象的指针列表。该函数的原型是

```
const QObjectList& QObject::children() const
```

3 回顾：任何派生自 `QObject` 的对象都称为 `QObject`。此外，`QObject` 指针可以存储派生对象的地址。

子对象在列表中出现的顺序是（最初）它们被添加到列表的顺序。某些运行时操作可以更改该顺序。4

QObject 还提供两个名为 findChildren() 的重载（递归）函数。每个函数都返回满足特定条件的子项列表。其中一个重载形式的原型如下：

```
QList<T*> parentObj.findChildren<T>( const QString& name = QString() ) const
```

该函数返回类型为 T 且对象名等于 name 的子对象列表。如果 name 是空字符串，findChildren() 将作为类过滤器工作——返回可转换为类型 T 的所有子项的 QList 指针列表。

### 示例 8.1 src/findchildren/findchildren.cpp

```
[ . . . ]
/* Filter on Customer* */
QList<Customer*> custlist = parent.findChildren<Customer*>();
foreach (const Customer* current, custlist) {
    qDebug() << current->toString();
}
[ . . . ]
```

这是一个简单示例，因此为了使其更具现实性，请想象父对象是 SalesManager，其子列表可能包含指向 Supplier、SupportStaff 和 SalesPerson 对象的指针，而这些对象又拥有可能包含指向 Customer、TravelAgent 和其他关联对象的指针的子列表。

4 例如，提升（或降低）QWidget 子项，这在视觉上将小部件置于所有重叠的同级小部件前面（或后面）
5 第 19.7 节讨论类型转换和强制转换。





### 8.2.2 QObject 的子对象管理

示例 8.2 展示了一个 QObject 派生类。<sup>6</sup>

```
EXAMPLE 8.2 src/qobject/person.h
[ . . . ]
class Person : public QObject {
public:
    explicit Person(QString name, QObject* parent = 0);
    virtual ~Person();
};
[ . . . ]
```

完整实现如示例 8.3 所示。请注意，~Person() 不执行显式对象删除。它仅显示正在销毁的对象的名称（仅用于教学目的）。

```
EXAMPLE 8.3 src/qobject/person.cpp
#include "person.h"
#include <QTextStream>
static QTextStream cout (stdout);
Person::Person(QString name, QObject* parent)
    : QObject(parent) {
    setObjectName(name);
    cout << QString("Constructing Person: %1").arg(name)
         << endl;
}
Person::~Person() {
    cout << QString("Destroying Person: %1").arg(objectName())
         << endl;
}
```

如示例 8.4 所示的 growBunch() 创建一些对象，将它们添加到其他对象中，然后退出。当 growBunch() 返回时，其所有局部对象都会被销毁。

此示例基于一部美国电视情景喜剧，该剧最初于 1969 年至 1974 年播出，之后在联播中持续了几十年。如果你出生太晚而未能观看，可以从这篇维基百科文章中了解一些风味（http://en.wikipedia.org/wiki/The_Brady_Bunch）。

### 示例 8.4 src/qobject/bunch.cpp

```
{ ... }
void growBunch() {
    qDebug() << "First we create a bunch of objects." << endl;
    QObject bunch;
    bunch.setObjectName("A Stack Object");
    /* other objects are created on the heap */
    Person* mike = new Person("Mike", &bunch);
    Person* carol = new Person("Carol", &bunch);
    new Person("Greg", mike);
    new Person("Peter", mike);
    new Person("Bobby", mike);
    new Person("Marcia", carol);
    new Person("Jan", carol);
    new Person("Cindy", carol);
    new Person("Alice");
    qDebug() << "\nDisplay the list using QObject::dumpObjectTree()"
             << endl;
    bunch.dumpObjectTree();
    cout << "\nReady to return from growBunch() - "
         << "Destroy all local stack objects." << endl;
}
int main(int , char ** )
{
    growBunch();
    cout << "We have now returned from growBunch()."
         << "\nWhat happened to Alice?" << endl;
    return 0;
}
{ ... }
```

- 1. 一个局部栈对象——不是指针
- 2. 我们不需要保留子对象的指针，因为可以通过对象导航访问它们。
- 3. Alice 没有父对象——内存泄漏？
- 4. 只有在 Qt 库启用调试选项编译的情况下，dumpObjectTree() 的输出才会出现在屏幕上。

以下是该程序的输出。

```
src/qobject/ ./qbobject
First we create a bunch of objects.
Constructing Person: Mike
Constructing Person: Carol
Constructing Person: Greg
Constructing Person: Peter
Constructing Person: Bobby
Constructing Person: Marcia
Constructing Person: Jan
Constructing Person: Cindy
Constructing Person: Alice

Display the list using QObject::dumpObjectTree()
QObject::A Stack Object
QObject::Mike
  QObject::Greg
  QObject::Peter
  QObject::Bobby
QObject::Carol
  QObject::Marcia
  QObject::Jan
  QObject::Cindy

Ready to return from growBunch() - Destroy all local stack objects.
Destroying Person: Mike
Destroying Person: Greg
Destroying Person: Peter
Destroying Person: Bobby
Destroying Person: Carol
Destroying Person: Marcia
Destroying Person: Jan
Destroying Person: Cindy
```

我们现在已从 growBunch() 返回。
无法访问 Alice。
src/qobject>

#### 8.2.2.1 练习：QObject 的子对象管理

- 1. 在示例 8.4 中，当 growBunch() 返回时，哪些局部栈对象被销毁了？

- 2. 请注意，Alice 未出现在 dumpObjectTree() 输出中。Alice 何时被销毁？

- 3. 编写你自己的函数

```
void showTree(QObject* theparent)
```

添加到 main.cpp 中。在所有对象创建完成后，该函数的输出应如下所示：

```
Member: Mike - Parent: A Stack Object
Member: Greg - Parent: Mike
Member: Peter - Parent: Mike
Member: Bobby - Parent: Mike
Member: Carol - Parent: A Stack Object
Member: Marcia - Parent: Carol
Member: Jan - Parent: Carol
Member: Cindy - Parent: Carol
```

- 4. 修改你的 showTree() 函数，使其产生与 dumpObjectTree() 相同的输出。

## 8.3 QApplication 和事件循环

具有 GUI 的交互式 Qt 应用程序与控制台应用程序和过滤器应用程序的控制流不同。<sup>7</sup> 这是因为它们是基于事件的。在这样的应用程序中，对象经常通过中间对象相互发送消息。这会使代码的线性手动跟踪变得相当困难。

> **观察者模式**
> 
> 编写事件驱动程序时，GUI 视图需要响应数据模型对象状态的变化，以便显示最新信息。
> 
> 当任何数据模型对象状态改变时，它需要一种*间接*的方式来通知（并可能向其发送额外信息）观察者。观察者是监听（并响应）状态变化事件的对象。使这种消息传递机制成为可能的设计模式称为**观察者模式**（有时也称为**发布-订阅模式**）。
> 
> 该模式有多种不同的实现。将它们联系在一起的一些共同特征是
> 
> 1. 它们都允许具体样式类与具体观察者类解耦。
> 2. 它们都支持广播式（一对多）通信。
> 3. 从主题向观察者发送信息的机制完全在主题的基类中指定。

7 过滤器应用程序不是交互式的。它只是从标准输入读取并写入标准输出。

Qt 类 QEvent 封装了低级事件的概念。它是多个特定事件类的基类，例如 QActionEvent、QFileOpenEvent、QHoverEvent、QInputEvent、QMouseEvent 等。QEvent 对象可以由窗口系统响应用户操作（例如 QMouseEvent）、在指定时间间隔（QTimerEvent）或由应用程序显式创建。type() 成员函数返回一个枚举，包含近百个特定值以标识特定类型的事件（例如 Close、DragEnter、DragMove、Drop、Enter、GrabMouse、HoverEnter、KeyPress、MouseButtonDblClick、MouseMove、Resize 等等）。

事件循环是一种程序结构，允许对事件进行优先级排序、入队并分发到对象。编写基于事件的应用程序意味着实现一组被动接口函数，这些函数会在响应鼠标单击、触控板手势、按键、信号发射、窗口管理器事件或其他程序消息等情况时被调用。事件循环通常会持续运行，直到发生终止事件。（例如，用户调用退出操作，最后一个窗口关闭，等等。）

典型的 Qt 程序创建对象，将它们连接起来，然后告诉应用程序调用 exec()。此时，应用程序进入事件循环。然后对象可以以多种方式相互发送信息。典型的 main() 函数如下所示：

```
int main(int argc, char ** argv) {
    QApplication app(argc, argv);
    FancyWidget fwdg;
    fwdg.show(); // returns immediately
    return app.exec(); // enters event loop
}
```

对 QApplication::exec() 函数的调用发生在 main() 末尾的 return 语句中。应用程序的整个活动部分从该函数调用开始，直到它返回时结束。详细信息在 FancyWidget 类的定义和实现中。这对于 Qt 事件循环应用程序来说非常典型。

### 事件与信号和槽

事件可以被视为针对特定对象的低级消息。信号可以被视为可能连接到多个槽的高级消息。信号只有在事件循环中（通常通过 QApplication::exec() 进入）才能传递到槽。这是因为信号和槽在传递消息时底层使用事件循环。





## 8.4 Q_OBJECT 和 moc：检查清单

QObject 支持 C++ 对象中通常不可用的功能：

- 信号和槽（第 8.5 节）
- 元对象、元属性、元方法（第 12 章，“元对象、属性和反射编程”）
- qobject_cast（第 12.2 节）

其中一些功能只有通过使用生成的代码才能实现。元对象编译器 moc 为每个使用 Q_OBJECT 宏的 QObject 派生类生成额外的函数。生成的代码可以在名为 moc_filename.cpp 的文件中找到。

这意味着当 moc 无法在项目中找到或处理某个类时，编译器/链接器的一些错误可能会令人困惑。为帮助确保 moc 处理项目中的每个 QObject 派生类，以下是编写 C++ 代码和 qmake 项目文件的一些指南：

- 每个类定义应放在其自己的 .h 文件中。
- 其实现应放在相应的 .cpp 文件中。
- 头文件应“包装”（例如，使用 #ifndef）以避免多次包含。
- 每个 .cpp 文件都应列在项目文件的 SOURCES 变量中；否则它不会被编译。
- 每个头文件都应列在 .pro 文件的 HEADERS 变量中。否则，moc 不会预处理该文件。
- Q_OBJECT 宏必须出现在每个 QObject 派生头文件的类定义中，以便 moc 知道要为其生成代码。

![](img/12fdd2321a174fc4308428425c32fe0d_304_0.png)

> **警示** 因为每个 Q_OBJECT 宏都会生成代码，所以需要由 moc 预处理。moc 的工作假设是你只从 QObject 派生一次，并且 QObject 是基类列表中的第一个基类。如果你意外地多次从 QObject 继承，或者它不是继承列表中的第一个基类，你可能会在 moc 生成的代码中产生奇怪的错误。
>
> *令人困惑 + 难以理解*

> **注意**
> 如果你定义了一个 `QObject` 派生类，构建了一个应用程序，意识到需要将 `Q_OBJECT` 宏添加到类定义中，并在使用旧 Makefile 构建了项目后添加它，那么你必须重新运行 qmake 以更新 Makefile。
> 否则，make 不够智能，无法将此类文件的 moc 步骤添加到你的 Makefile 中。通常，“清理重建”无法修复此问题。这是一个经常让缺乏经验的 Qt 开发者感到头疼的问题。有关此错误消息的更多信息，请参见第 C.3.1 节。

## 8.5 信号和槽

一个 `signal` 是类定义中类似于 `void` 函数声明的消息。它有参数列表但没有函数体。信号是类接口的一部分。它看起来像一个函数，但调用方式不同——它由该类的对象 *发出*。

一个 `slot` 通常是一个 `void` 成员函数。它可以作为普通成员函数调用，也可以由 `QMetaObject` 系统间接调用。

一个对象的信号可以 *连接* 到一个或多个对象的槽，前提是这些对象存在，并且从 `signal` 到槽的参数列表是赋值兼容的。⁹ connect 语句的语法是

```
bool QObject::connect(const QObject *ptr,
                      SIGNAL(signalName(argumentList)),
                      receiverQObjectPointer,
                      SLOT("slotName(argumentList)")
                      optionalConnectionType);
```

> *当列表是赋值兼容时，这意味着对应的参数必须兼容。在 Qt 中，槽必须至少有与信号一样多的参数。槽可以忽略额外的参数。
> ⁹或 SIGNAL——可以将一个信号连接到另一个信号。

任何带有信号的 `QObject` 都可以 *发出* 该信号。这会对所有连接的槽产生间接调用。

在 `emit` 语句中传递的参数可以作为槽函数中的参数访问，类似于直接函数调用。参数列表是从一个对象向另一个对象传输信息的一种方式。`optionalConnectionType` 使你可以指定是希望从发出点向目标槽进行同步（阻塞）还是异步（排队）调用。¹

在第 1.11 节中，我们讨论了一个使用 `QInputDialog` 小部件的示例（图 8.5）。运行该应用程序时，用户通过输入值然后左键单击“取消”或“确定”按钮来与第一个对话框进行交互。

![](img/12fdd2321a174fc4308428425c32fe0d_306_0.png)

图 8.5 QInputDialog

左鼠标按钮释放事件（即鼠标单击的最后一步）会导致所选按钮小部件发出 `clicked()` 信号。该信号是一系列较低级别鼠标事件的最终结果，这些事件确定鼠标指针的位置（在按钮矩形内）并验证鼠标按钮操作的正确顺序。（例如，左鼠标按钮被按下，然后在仍位于矩形内时释放。）换句话说，鼠标事件已被组合成一个 `clicked()` 信号。设计良好的小部件的 API 应包含一组足够的信号，以便除非你开发自定义小部件，否则无需处理低级事件。

> 如果你有多个信号连接到同一个槽，并且需要知道哪个 `QObject` 发出了信号，你可以在槽内部调用 `sender()`，它将返回指向该对象的指针。

### 8.5.1 出发点

还有其他开源的信号和槽实现，类似于 Qt 的 `QObject` 模型。其中一个称为 XLObject12，与 Qt 不同，它不需要任何 moc 风格的预处理，而是大量依赖模板，因此仅受现代（2002 年以后）C++ 编译器支持。Boost 库¹³ 也包含信号和槽的实现。

13 http://www.boost.org

## 8.6 QObject 生命周期

在本节中，我们有一些管理 QObject 生命周期的最佳实践。

> **警示**
> 
> 重要的是要确保你构建的每个 `QObject` 在 `QApplication` 之后创建，并在 `QApplication` 销毁之前销毁。在静态存储中创建的对象在 `main()` 返回后销毁，这太晚了。这意味着你绝对 *不应* 定义静态存储类的 `QObject`。

> **栈还是堆？**
> 
> 一般来说，没有父对象的 `QObject` 应该在栈上创建，或定义为另一个类的子对象。带有父对象的 `QObject` 不应 *位于* 栈上，因为否则它可能会被意外删除两次。在堆上创建的所有 `QObject` 应该要么有一个父对象，要么由另一个对象以某种方式管理。

> **提示**
> 
> 不建议直接删除 `QObject`。在带有事件循环的程序中，最好使用 `QObject::deleteLater()`。这会安排对象在应用程序处理事件时销毁，即在你的当前槽返回之后。
> 
> 这实际上是从你可能希望删除信号的 `sender()` 的槽中所必需的（示例 17.20）。

## 8.7 QTestLib

编写测试代码最常见的方法是将其组织在基于单元的框架中。Qt 4 引入了 QTestLib 框架（包含辅助宏和测试运行器），以便于为使用 Qt 的应用程序和库编写单元测试。该框架中的所有公共方法都在 qTest 命名空间中。接下来的示例使用此框架。

测试类是从 QObject 派生的类，带有一些用于一个或多个测试函数的私有槽。测试用例是一系列要执行的测试函数。每个测试用例必须在其自己的项目中，并包含一个带有 QTEST_MAIN() 宏的源模块。QTEST_MAIN() 指定哪个类是此测试的入口点。它展开为一个 main() 函数，该函数创建一个实例并按声明顺序执行其私有槽。可以提供用于初始化和清理的其他方法，即 initTestCase() 和 cleanupTestCase()，分别在测试用例开始和结束时调用。

为了演示 QTestLib 的用法，我们为 QCOMPARE 和 QVERIFY 编写了一个测试，这两个宏用于在 Qt 测试用例中进行断言。这些宏只能在测试类中使用，而 Q_ASSERT 可以在任何地方使用。在断言失败时，它们提供的信息比 Q_ASSERT 更多。

任何使用 QTestLib 模块的项目都必须在 .pro 文件中使用以下行启用它：

```
CONFIG += qtestlib
```

第一步，如示例 8.5 所示，是定义一个包含测试函数的 QObject 派生类。有必要包含 QtTest 头文件，并将测试函数声明为私有槽。

```
EXAMPLE 8.5 src/libs/tests/assert/testassertquals.h
[ . . . ]
#include <QtTest>
class TestAssertEquals:public QObject {
Q_OBJECT
private slots:
void test ();
};
[ . . . ]
```

此测试尝试了所有各种验证表达式类型。示例 8.6 是处理布尔表达式的实现部分。





## 示例 8.6 src/libs/tests/assert/testassertequals.cpp

```cpp
[ . . . ]
void TestAssertEquals::test() {
    qDebug() << "Testing bools";
    bool boolvalue = true;
    QVERIFY(1);
    QVERIFY(true);
    QVERIFY(boolvalue);
    qDebug() << QString("We are in file: %1 Line: %2").
    arg(__FILE__).arg(__LINE__);
    QCOMPARE(boolvalue, true);
}
```

- 1 对布尔值测试 EQUALS。

## 示例 8.7 src/libs/tests/assert/testassertequals.cpp

```cpp
[ . . . ]
    qDebug() << "Testing QStrings";
    QString string1 = "apples";
    QString string2 = "oranges";
    QString string3 = "apples";
    QCOMPARE("apples", "apples");
    QCOMPARE(string1, QString("apples"));
    QCOMPARE(QString("oranges"), string2);
    QCOMPARE(string1, string3);
    QVERIFY(string2 != string3);
```

- 1 对字符串值测试 EQUALS。
- 2 测试与 QStrings 的 char* 比较。

示例 8.8 涉及 qDate 和 QVariant 表达式。通常，test() 函数会在第一个失败处停止，当 QVERIFY(condition) 遇到假条件或 QCOMPARE(actual, expected) 遇到实际值与预期值不匹配时会发生这种情况。因此，我们在示例 8.8 中故意包含了一个 QCOMPARE() 失败。为了使测试能够继续，我们在故意失败之前加上了 QEXPECT_FAIL() 宏。

## 示例 8.8 src/libs/tests/assert/testassertequals.cpp

```cpp
[ . . . ]

qDebug() << "Testing QDates";
QString datestr("2010-11-21");
QDate dateobj = QDate::fromString(datestr, Qt::ISODate);
QVERIFY(dateobj.isValid());
QVariant variant(dateobj);
QString message(QString("comparing datestr: %1 dateobj: %2 variant: %3")
.arg(datestr).arg(dateobj.toString()).arg(variant.toString()));
qDebug() << message;
QCOMPARE(variant, QVariant(dateobj));
QCOMPARE(QVariant(dateobj), variant);
QCOMPARE(variant.toString(), datestr);
QCOMPARE(datestr, variant.toString());
QEXPECT_FAIL("", "Keep going!", Continue);
QCOMPARE(datestr, dateobj.toString());
```

- 1 将 QDates 与 QVariants 进行比较
- 2 带字符串的 QVariants
- 3 QDates 和 QStrings

示例 8.9 涉及包含 int、long 和 double 项目的表达式。我们在示例 8.9 中插入了两个 QVERIFY() 失败。我们在第一个失败前加上 QEXPECT_FAIL() 宏。我们允许第二个失败停止测试。请注意函数定义下方的 QTEST_MAIN 宏，它会生成适当 main() 函数的代码。

## 示例 8.9 src/libs/tests/assert/testassertequals.cpp

```cpp
[ . . . ]

qDebug() << "Testing ints and doubles";
int i = 4;
QCOMPARE(4, i);
uint u(LONG_MAX + 1), v(u / 2);
QCOMPARE(u, v * 2);
double d(2. / 3.), e(d / 2);
QVERIFY(d == e);
QVERIFY(d == e * 2);
double f(1. / 3.);
QEXPECT_FAIL("", "Keep going!", Continue);
QVERIFY(f * 3 == 2);
qDebug() << "Testing pointers";
void *nullpointer = 0;
void *nonnullpointer = &d;
QVERIFY(nullpointer == 0);
qDebug() << "There is one more item left in the test.";
QVERIFY(nonnullpointer != 0);
}

// Generate a main program
QTEST_MAIN(TestAssertEquals)
```

### 1 整数测试

示例 8.10 显示了此测试的输出。请注意，您看不到最后一条 qDebug() 消息的输出。

```text
EXAMPLE 8.10 src/libs/tests/assert/testassert.txt
************* Start testing of TestAssertEquals *************
Config: Using QTest library 4.6.2, Qt 4.6.2
PASS   : TestAssertEquals::initTestCase()
QDEBUG : TestAssertEquals::test() Testing bools
QDEBUG : TestAssertEquals::test() "We are in file: testassertequals.cpp, Line: 15"
QDEBUG : TestAssertEquals::test() Testing QStrings
QDEBUG : TestAssertEquals::test() Testing QDates
QDEBUG : TestAssertEquals::test() "Comparing datestr: 2010-11-21 dateobj: Sun Nov 21 2010 variant: 2010-11-21"
XPASS  : TestAssertEquals::test() Keep going!
    Loc: [testassertequals.cpp(46)]
QDEBUG : TestAssertEquals::test() Testing ints and doubles
XFAIL  : TestAssertEquals::test() Keep going!
    Loc: [testassertequals.cpp(59)]
QDEBUG : TestAssertEquals::test() Testing pointers
FAIL!  : TestAssertEquals::test() 'nullpointer != 0' returned FALSE.
    Loc: [testassertequals.cpp(63)]
PASS   : TestAssertEquals::cleanupTestCase()
Totals: 2 passed, 1 failed, 0 skipped
************* Finished testing of TestAssertEquals *************
```

## 8.8 练习：QObject、QApplication、信号和槽

- 1. 重写第 4.4 节中的 `Contact` 和 `ContactList`，使它们都继承自 `QObject`。
  当要将 `Contact` 添加到 `ContactList` 时，将 `Contact` 设为 `ContactList` 的子对象。
- 2. 将你为练习编写的客户端代码移植到使用 `Contact` 和 `ContactList` 的新版本。

## 8.9 复习问题

- 1. 当 `QObject` A 是 `QObject` B 的父对象时，是什么意思？
- 2. 哪些 `QObject` 不需要父对象？
- 3. 当 `QObject` 被重新设置父对象时会发生什么？
- 4. 为什么 `QObject` 的拷贝构造函数不是公有的？
- 5. 什么是组合模式？
- 6. `QObject` 如何既可以是组合又可以是组件？
- 7. 如何访问 `QObject` 的子对象？
- 8. 什么是事件循环？如何启动它？
- 9. 什么是信号？如何调用信号？
- 10. 什么是槽？如何调用槽？
- 11. 信号和槽如何连接？
- 12. 当多个信号连接到同一个槽时，如何确定发出信号的 `QObject`？
- 13. 信息如何从一个对象传输到另一个对象？
- 14. 从 `QObject` 多次派生类可能会引起问题。这可能会如何意外发生？
- 15. 值类型和对象类型有什么区别？请举例。

# 小部件和设计器

本章概述了 Qt 库中称为 **小部件** 的图形用户界面（GUI）构建块，并包含一些关于如何使用它们的简单示例。我们使用 QtCreator 和 Designer 来探索小部件及其特性，并将窗体与用户代码集成。

**小部件** 是派生自 `QWidget` 类并在屏幕上具有可视表示的对象。`QWidget` 的结构来源如图 9.1 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_313_0.png)

图 9.1 QWidget 的继承体系

`QWidget` 是一个使用多重继承（第 22.3 节）的类。`QWidget` 是一个 `QObject`，因此可以有父对象、信号、槽和托管子对象。`QWidget` 是一个 `QPaintDevice`，即所有可以在屏幕上“绘制”的对象的基类。

QWidgets 以有趣的方式与它们的子对象交互。没有父对象的小部件称为 **窗口**。如果一个小部件是另一个小部件的父对象，则子小部件的边界完全位于父对象的边界内。¹ 包含的子小部件根据布局规则显示（本章后面第 9.6 节）。

`QWidget` 可以通过响应窗口系统中各种实体（例如鼠标、键盘、定时器、其他进程等）的消息来处理事件。它可以在屏幕上绘制自己的矩形图像。它可以以尊重屏幕上当前其他内容的方式将其自身从屏幕上移除。

典型的桌面 GUI 应用程序可以包含许多（数百个并不罕见）不同的 QWidget 派生对象，根据父子关系部署，并按照适用布局的规范排列。

`QWidget` 被认为是所有 GUI 类中最简单的，因为它呈现为一个空框。然而，该类本身相当复杂，包含数百个函数。当你重用 `QWidget` 及其子类时，你站在巨人的肩膀上，因为每个 `QWidget` 都是建立在 Qt 代码层之上的，而这些代码层又建立在不同的原生小部件库层之上，具体取决于你的平台（Linux 上的 X11、MacOS 上的 Cocoa 和 Windows 上的 Win32）。

## 9.1 小部件类别

Qt 小部件可以以多种方式分类，以便更容易找到你可能会使用的类。更复杂的小部件可能跨越多个类别。本节简要概述了你在开始 GUI 编程时可能会使用的一些类。

基本小部件有四类。图 9.2 显示了“Windows 风格”的按钮小部件。

![](img/12fdd2321a174fc4308428425c32fe0d_314_0.png)

图 9.2 按钮

> 此规则存在一些例外。例如，浮动的 QDockWidget 或 QDialog 可以位于父小部件边界之外，但仍然位于其“前面”。第 10.2 节讨论了 QDocWidgets。





输入部件，采用“Plastique 风格”，如图 9.3 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_315_0.png)

图 9.3 输入部件

显示部件是非交互式的，例如 QLabel、QProgressBar 和 QPixmap。容器部件，例如 QMainWindow、QFrame、QToolBar、QTabWidget 和 QStackedWidget，包含其他部件。

前面描述的部件被用作构建块，以创建其他更复杂的部件，例如

- 用于向用户提问或弹出信息的对话框，例如 QFileDialog、QInputDialog 和 QErrorMessage
- 提供数据集合显示的视图，例如 QListView、QTreeView、QColumnView 和 QTableView，这四者全部如图 9.4 所示

此外，还有一些 Qt 类没有图形表示（因此它们不是部件），但用于 GUI 开发。它们包括

- Qt 数据类型—处理图形对象时使用 QPoint、QSize、QColor、QImage 和 QPixmap。
- 布局—这些是动态管理部件布局的对象。有特定的布局种类：QHBoxLayout、QVBoxLayout、QGridLayout、QFormLayout 等等。
- 模型—QAbstractItemModel 及其各种派生类（例如 QAbstractListModel 和 QAbstractTableModel），加上现成的具体派生类（例如 QSqlQueryModel 和 QFileSystemModel），都是 Qt 模型/视图框架的一部分，该框架具有内置机制，用于将模型与各种视图关联，以便对一个组件的更改会自动传递给其他组件。
- 控制器类—QApplication 和 QAction 都是管理 GUI 应用程序控制流的对象。QItemDelegate 在模型和视图之间充当控制器。

![](img/12fdd2321a174fc4308428425c32fe0d_316_0.png)

图 9.4 一个模型的四个视图

要查看以不同风格呈现的更多部件，请查看 The Qt Widget Gallery，2 其中包含以不同风格呈现部件的各种屏幕截图和源代码。

2 http://doc.trolltech.com/4.6/gallery.html

## 9.2 Designer 简介

Designer 是一个用于构建和编辑应用程序 GUI 的图形化程序。它具有拖放界面和一整套功能，可以节省大量编程时间和精力。Designer 会话的输出是一个名为 classname.ui 的 XML 文件，其中 classname 通常在 Designer 会话开始时指定。

在 QtCreator 中，Designer 已作为嵌入式“设计模式”包含在内，每当打开 .ui 文件时就会调用。Designer 还可以作为嵌入式应用程序在其他集成开发环境（IDE）中运行，前提是存在适当的 Qt Integration 包（例如 Eclipse、Microsoft Developer Studio、Xcode）。

classname.ui 文件可以描述带有子部件、布局和内部连接的 Designer 部件。XML 文件被翻译成 C++ 头文件，如第 9.7 节所述，但本节是关于使用 Designer 构建 GUI。

您可以将部件从部件框拖到中央部件（即部件编辑器）。在放置一些部件后，您可以在对象检查器中选择其中任何一个，并在属性编辑器中查看其属性，如图 9.5 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_317_0.png)

图 9.5 QtCreator 处于设计模式

在属性编辑器中，您可以更改任何属性，该更改会导致 classname.ui 文件中发生相应的更改。如果属性编辑更改了部件的外观，您可以立即在部件编辑器中看到更改。

当您将部件从部件框拖到部件编辑器时，Designer 会为它们赋予相当缺乏灵感且不具信息性的名称，但您可以轻松更改这些名称。

**注意**

大多数对象可以通过部件编辑器或对象检查器重命名，方法是单击左键选择部件然后按 F2，或者双击部件。如果您愿意，可以从属性编辑器设置 objectName。稍后，输入部件具有合理的名称将很重要，因为它们也将是由用户界面编译器 (uic) 生成的类的数据成员名称。

您可以通过切换到编辑信号/槽（F4）模式，在部件之间拖放连接，如图 9.6 所示。进入编辑信号/槽模式后，部件框将被禁用（您可以从带有信号的部件拖动连接到带有槽的部件（在部件编辑器中））。

![](img/12fdd2321a174fc4308428425c32fe0d_318_0.png)

图 9.6 Designer 编辑信号/槽模式

当您释放鼠标按钮时，会弹出配置连接对话框，如图 9.7 所示。它首先在左侧面板显示信号列表，选择其中一个后，兼容的槽会在右侧面板显示。选择一个槽并单击确定按钮后，连接详细信息会立即出现在信号/槽编辑器中。

![](img/12fdd2321a174fc4308428425c32fe0d_319_0.png)

图 9.7 配置连接

完成新连接的形成后，您可以按 F3 返回编辑部件模式。您始终可以使用可停靠的信号/槽编辑器查看或编辑现有连接（无论部件编辑器处于部件编辑模式、连接模式还是伙伴编辑模式，它都显示在图 9.6 底部附近）。您可以使用预览部件（Ctrl+Alt+R）预览刚刚形成的连接的动态行为，如图 9.8 所示。

即使此时尚未编写任何代码，您也可以立即使用 Designer 预览新创建的 .ui 文件的动态行为。第 9.7 节描述了如何将 .ui 文件与您自己的（数据处理）类集成。

![](img/12fdd2321a174fc4308428425c32fe0d_320_0.png)

图 9.8 部件预览

## 9.3 对话框

QDialog 是 Qt 对话框的基类。对话框窗口主要用于与用户进行简短交互。对话框窗口可以是模态或非模态。当程序调用静态 QMessageBox:: 或 QFileDialog:: 便捷函数时，模态对话框会弹出。当对话框显示在屏幕上时，同一应用程序中所有其他可见窗口的输入都被阻止。当用户关闭模态对话框后，可以恢复与应用程序的正常交互。QDialog::exec() 是将模态对话框显示在屏幕上的另一种方式。当用户完成所需响应时，对话框可以返回数据（例如字符串或数字）和/或对话框代码（QDialog::Accepted 或 QDialog::Rejected）。

您可以像任何 QWidget 一样 show() 一个 QDialog。在这种情况下，它是非模态的，用户仍然可以与应用程序的其他窗口进行交互。示例 9.1 展示了模态对话框与使用 show() 弹出的非模态对话框之间的区别。

### 示例 9.1 src/widgets/dialogs/modal/main.cpp

```cpp
#include <QtGui>
int main (int argc, char *argv[]) {
    QApplication app(argc, argv);
    QProgressDialog nonModal;
    nonModal.setWindowTitle("Non Modal Parent Dialog");
    nonModal.show(); 1
    nonModal.connect(&nonModal, SIGNAL(finished()),
    &app, SLOT(quit())); 2
    [ . . . ]
    QFileDialog fileDialog(&nonModal, "Modal File Child Dialog");
    // 2 modal dialogs; exec() takes over all user interactions until closed.
    fileDialog.exec();
    QMessageBox::question(0, QObject::tr("Modal parentless Dialog"),
        QObject::tr("Can you interact with other dialogs now?"),
        QMessageBox::Yes | QMessageBox::No);
    return app.exec();
}
[...]
```

- 1. 立即返回
- 2. 终止条件
- 3. 类似于进入事件循环；窗口关闭时返回。
- 4. 当 nonModal 关闭时退出

### 父部件和子部件

带有父部件的 QDialog 始终显示在其父部件前面。单击父部件也会提升对话框。对于非模态对话框，这有助于您避免不小心将它们隐藏在主窗口后面。模态对话框始终显示在由该应用程序创建的其他部件之上，无论是否有父子关系。

### 输入对话框

有许多预定义的输入对话框可供重用。$QTDIR/examples/dialogs/standarddialogs（如图 9.9 所示）使用了其中大部分。





![](img/12fdd2321a174fc4308428425c32fe0d_322_0.png)

### 图 9.9 标准对话框

## 9.4 表单布局

有时，您需要使用自定义输入字段创建自己的对话框。图 9.10 中的对话框显示了嵌套在 QVBoxLayout 内的 QFormLayout。它从用户那里获取 QString、QDate 和 QColor。您可以使用 QLayout 类型的对象将小部件组织成网格、嵌套行或列，或表单。

QFormLayout 类旨在简化表单的创建，无论是手动创建还是使用 Designer。它创建两列：一列用于固定大小的标签，另一列用于可变大小的输入小部件。以下是 InputForm 的类定义。

![](img/12fdd2321a174fc4308428425c32fe0d_323_0.png)

### 图 9.10 QFormLayout 示例

### 示例 9.2 src/layouts/form/inputform.h

```
#ifndef INPUTFORM_H
#define INPUTFORM_H

#include <QDialog>

class QLineEdit;
class QDateEdit;
class QPushButton;
class QDialogButtonBox;

class InputForm : public QDialog {
    Q_OBJECT

public:
    explicit InputForm(QWidget* parent = 0);
    void updateUi();

protected slots:
    void accept();
    void chooseColor();

private:
    QColor m_color;
    QLineEdit* m_name;
    QDateEdit* m_birthday;
    QPushButton* m_colorButton;
    QDialogButtonBox* m_buttons;
};

#endif // INPUTFORM_H
```

示例 9.3 显示了 InputForm 构造函数中的一些行。每次调用 addRow() 都会在一行代码中将一个输入小部件及其对应的 QLabel 添加到布局中。不需要显式构造 QLabel。

### 示例 9.3 src/layouts/form/inputform.cpp

```
{ . . . }
m_name = new QLineEdit;
m_birthday = new QDateEdit;
m_birthday->setDisplayFormat("dd/MM/yyyy");
m_colorButton = new QPushButton(tr("Choose"));
m_colorButton->setAutoFillBackground(true);
m_buttons = new QDialogButtonBox(QDialogButtonBox::Ok |
QDialogButtonBox::Cancel);
QVBoxLayout* vbox = new QVBoxLayout;
QFormLayout* layout = new QFormLayout;
layout->addRow(tr("Name*"), m_name);
layout->addRow(tr("Birthdate*"), m_birthday);
layout->addRow(tr("Favorite Color*"), m_colorButton);
vbox->addLayout(layout);
vbox->addWidget(m_buttons);
Q_ASSERT(vbox->parent() == 0);
Q_ASSERT(m_birthday->parent() == 0);
setLayout(vbox);
Q_ASSERT(vbox->parent() == this);
Q_ASSERT(m_birthday->parent() == this);
```

- 1 在一行中创建/添加 QLabel 和输入小部件。
- 2 这是我们将一个布局嵌套到另一个布局中的方式。
- 3 重新设置先前已布局小部件的父对象。

您可以使用 QDialogButtonBox 向用户展示标准按钮。这保证了它们每次都以相同的顺序显示。这还使得对话框可以在不同平台的不同位置显示，具体取决于屏幕的样式和尺寸。

表单中各种小部件的父对象不需要设置。它们都被添加到各种布局中，这些布局构成了以 vbox 为根的组件树。调用 setLayout(vbox) 将 vbox 的父对象设置为宿主 InputForm 对象。它还将添加到 vbox 各个子布局中的所有 QWidget 重新设置父对象为 vbox 的父对象（再次，即宿主 InputForm）。该语句上方和下方的 Q_ASSERTS 验证了这一点。

## 9.5 图标、图像和资源

您可以使用图形图像为应用程序增加视觉冲击力。在本节中，我们将展示如何构建包含图形图像的应用程序或库。

Qt 使项目能够使用二进制资源，例如图像、声音、图标、某种奇特字体中的文本等等。此类资源通常存储在磁盘上的单独二进制文件中。将二进制依赖项纳入实际项目的优势在于，可以使用不依赖本地文件系统的路径来寻址它们，并且它们会随可执行文件自动部署。

Qt 提供了至少两种获取标准图标的方法。一种来自桌面样式：QStyle::standardIcon()，另一种来自可插拔图标主题：QIcon::fromTheme()。但您可能希望从其他来源使用其他图标。

下一个示例展示了如何创建和重用包含图像的库——每张扑克牌一张图像。

第一步是在资源集合文件（一个扩展名为 .qrc 的 XML 文件）中列出要使用的二进制文件。这里显示了 libcards2 中资源文件的一部分：

```
<!DOCTYPE RCC>
<RCC version="1.0"><qresource>
<file alias="images/qh.png">images/qh.png</file>
<file alias="images/qd.png">images/qd.png</file>
<file alias="images/jc.png">images/jc.png</file>
<file alias="images/js.png">images/js.png</file>
[...]
</qresource>
</RCC>
```

> **提示**
> 
> 例如，**QtCreator**（诺基亚开源的基于 Qt 的 IDE）是 .qrc 文件的编辑器，如图 9.11 所示。您可以使用 GUI 表单和文件选择器创建新的（或编辑现有的）资源文件，添加或修改资源，以确保它们包含所需内容。
> 
> 前提是 .qrc 文件已添加到您的 .pro 文件中，并且您正在使用 QtCreator，您可以从任何可设置为资源的属性的属性编辑器中的 [...] 按钮访问资源。

qrc 是一种 XML 文件格式，由 QtCreator 和 rcc（Qt 的资源编译器）使用，通常由 <qresource> 标签括起来的 <file> 元素列表组成。每个 <file> 元素包含一个相对路径和一个可选的文件别名。

![](img/12fdd2321a174fc4308428425c32fe0d_326_0.png)

### 图 9.11 QtCreator 资源编辑器

在项目文件中添加一行 RESOURCES，包含每个 qresource 文件的名称，如示例 9.4 所示。

### 示例 9.4 src/libs/cards2/cards2.pro

```
include (../lib.pri)

TEMPLATE = lib
QT += gui

# For locating the files.
RESOURCES = cards2.qrc
SOURCES += cardpics.cpp \
card.cpp
HEADERS += cardpics.h \
card.h \
cards_export.h

win32 {
DEFINES += CARDS_DLL
}
```

构建此项目时，rcc 会生成一个名为 cards2_qrc.cpp 的额外文件，其中包含在 C++ 中定义的字节数组。此文件会被编译并链接到项目二进制文件（可执行文件或库）中，而不是原始卡片图像文件。DESTDIR 行指定 libcards2 的共享对象文件将位于 $CPPLIBS 中，与您构建的其他库一起。

将所需的二进制数据文件作为资源附加到项目中，可以使项目更加健壮。源代码不需要为资源文件使用不可移植的路径名。要引用存储为资源的文件，可以使用 .rcc 文件中建立的别名，并加上前缀 :/。然后每个资源（对 Qt 而言）都似乎位于以 :/ 为根的私有虚拟文件系统中。然而，这些好处是有代价的。可执行文件更大，程序需要更多内存。

在 libcards2 中，有一个名为 CardPics 的类，它以方便的方式提供卡片的 QImage。示例 9.5 显示了一些使用这种路径格式创建的图像。

### 示例 9.5 src/libs/cards2/cardpics.cpp

```
[ ... ]
const QString CardPics::values="23456789TJQKA";
const QString CardPics::suits="ccdh";

CardPics::CardPics(QObject* parent) : QObject( parent) {
    foreach (QChar suit, suits) {
        foreach (QChar value, values) {
            QString card = QString("*1%2").arg(value).arg(suit);
            QImage image(fileName(card));
            m_images[card] = image;
        }
    }
}

QString CardPics::fileName(QString card) {
    return QString(":/Images/a1.png").arg(card);
}

QImage CardPics::get(QImage card) const {
    return m_images.get(QImage card.value().toLower(), QImage());
}

[ ... ]
```

- 1 来自资源

有三个 Qt 类有助于图像处理。

- QImage—专为离屏操作、输入和输出操作以及直接像素访问而设计
- QPixmap—专为在屏幕上绘制而设计和优化。仅在主线程中使用
- QIcon—专为缓存在视频内存中并频繁使用而设计，仅在主线程中使用
- QPicture—存储绘制操作，而不是实际的位图图像

在 libcards2 中，每个 QImage 都从资源预先构建并添加到 CardPics 中，以便通过 get() 函数快速访问。

## 9.6 小部件布局

小部件可以弹出到屏幕上，例如对话框，也可以成为较大窗口的一部分。无论何时，当您想在较大的小部件内排列较小的小部件时，都必须使用布局。布局是一个属于（即是）恰好一个小部件子对象的对象。它的唯一职责是组织其所有者子小部件所占用的空间。

虽然每个小部件都有 setGeometry() 函数，可用于设置其大小和位置，但在窗口应用程序中很少使用绝对大小和定位，因为它们会给设计带来不希望的僵硬性。通过使用布局，可以相当自然地实现按比例调整大小、分割器、需要时的滚动条以及视觉空间的灵活排列。

指定小部件在屏幕上显示方式的过程包括将屏幕划分为区域，每个区域由一个 QLayout 控制。布局可以按以下方式排列其小部件：

- 垂直 (QVBoxLayout)
- 水平 (QHBoxLayout)
- 网格 (QGridLayout)
- 表单 (QFormLayout)
- 堆叠（任一时刻仅一个小部件可见）(QStackedLayout)





小部件通过 addWidget() 函数添加到 QLayouts 中。当小部件被添加到布局时，它成为拥有该布局的小部件的子项。小部件永远不能是布局的子项。

布局不是小部件，也没有可视化表示。Qt 提供了一个名为 QLayout 的抽象基类，以及多个 QLayout 子类：QBoxLayout（具体化为 QHBoxLayout 和 QVBoxLayout）、QGridLayout 和 QStackedLayout。每种布局类型都有一组适当的函数，用于控制间距、大小、对齐方式及其小部件的访问。

为了使几何管理正常工作，每个 QLayout 对象必须有一个父对象，该父对象可以是 QWidget 或另一个 QLayout。QLayout 的父对象可以在构造布局时通过向构造函数传递父小部件或布局的指针来指定。也可以在构造 QLayout 时不指定其父对象，在这种情况下，你可以在稍后调用 QWidget::addLayout()。

布局可以有子布局。可以通过调用 addLayout() 将布局作为子布局添加到另一个布局中。确切的签名取决于所使用的布局类型。如果布局的父对象是一个小部件，则该小部件不能是任何其他布局的父对象。

示例 9.6 中定义的 CardTable 类重用了 libcards2，以便轻松访问纸牌的 QImages（参见第 9.5 节）。构造 CardTable 对象会在屏幕上显示图 9.12。

### 示例 9.6 src/layouts/boxes/cardtable.h

```
#ifndef CARDTABLE_H
#define CARDTABLE_H
#include <qcards.h>
#include <QWidget>

class CardTable : public QWidget {
public:
    explicit CardTable(QWidget* parent=0);
private:
    CardPics m_deck;
};

#endif // #ifndef CARDTABLE_H
```

![](img/12fdd2321a174fc4308428425c32fe0d_330_0.png)

### 图 9.12 行和列

CardTable 在示例 9.7 中通过为每个图像构造一个 QLabel 来实现。此实现演示了一些简单但有用的布局技术。

### 示例 9.7 src/layouts/boxes/cardtable.cpp

```
[ ...... ]

CardTable::CardTable(QWidget* parent)
    : QWidget(parent) {
    QHBoxLayout* row = new QHBoxLayout();
    row->addWidget(new Card("ah"));
    row->addWidget(new Card("qd"));
    row->addWidget(new Card("ks"));
    row->addWidget(new Card("8c"));

    QVBoxLayout* rows = new QVBoxLayout();
    rows->addLayout(row);

    row = new QHBoxLayout();
    row->addWidget(new Card("qa"));
    row->addWidget(new Card("js"));
    row->addWidget(new Card("td"));
    rows->addLayout(row);

    QVBoxLayout* buttons = new QVBoxLayout();
    buttons->addWidget(new QPushButton("Deal"));
    buttons->addWidget(new QPushButton("Shuffle"));
    QHBoxLayout* cols = new QHBoxLayout();
    setLayout(cols);
    cols->addLayout(rows);
    cols->addLayout(buttons);
}
[ . . . ]
```

- 1 第一行。
- 2 父对象由布局设置，因此我们无需设置。
- 3 垂直排列行。
- 4 在垂直布局中嵌套一行。
- 5 第二行。
- 6 再次嵌套。
- 7 按钮的一列。
- 8 将它们全部组合在一起。
- 9 此小部件的“根布局”。
- 10 将两行卡牌作为一列添加。
- 11 将按钮列作为另一列添加。

示例 9.8 中显示的客户端代码足以将窗口显示在屏幕上。

### 示例 9.8 src/layouts/boxes/boxes.cpp

```
#include <QApplication>
#include "cardtable.h"

int main(int argc, char* argv[]) {
    QApplication app(argc, argv);
    CardTable ct;
    ct.show();
    return app.exec();
}
```

如果构建并运行此示例，并使用鼠标调整窗口大小，你会注意到按钮的宽度首先会拉伸以占用额外空间。但是，卡牌之间和按钮之间也有可拉伸的间距。如果你移除按钮并调整大小，你可以看到卡牌之间的水平间距均匀且一致地增长。

### 9.6.1 间距、拉伸和支撑条

不使用 Designer，你可以直接使用 QLayout 的 API 来指定小部件之间的间距、拉伸和支撑条。例如，盒式布局提供以下函数：

- addSpacing(int size) 在布局末尾添加固定数量的像素。
- addStretch(int stretch = 0) 添加可拉伸数量的像素。它从最小量开始，拉伸以使用所有可用空间。在同一布局中存在多个拉伸的情况下，这可以用作增长因子。
- addStrut(int size) 对垂直维度（即 QVBoxLayout 的宽度或 QHBoxLayout 的高度）施加最小尺寸。

重新审视示例 9.7，你可以看到如何在调整大小期间使布局表现得更好一些。图 9.13 显示了向此应用程序添加一些拉伸和间距的结果。

![](img/12fdd2321a174fc4308428425c32fe0d_332_0.png)

### 图 9.13 带有拉伸和间距的改进布局

通常，布局会尝试平等对待所有小部件。当你希望某个小部件位于一侧或远离另一个小部件时，可以使用拉伸和间距来偏离这一常规。示例 9.9 演示了如何使用拉伸和间距。

### 示例 9.9 src/layouts/stretch/cardtable.cpp

```
[ ... ]
row = new QHBoxLayout();
row->addWidget(new Card("td"));
row->addWidget(new Card("js"));
row->addWidget(new QPushButton("Kc"));
rows->addLayout(row);
rows->addStretch(1);                                  1
QVBoxLayout * buttons = new QVBoxLayout();
buttons->addStretch(1);                               2
buttons->addWidget(new QPushButton("Deal"));
buttons->addWidget(new QPushButton("Shuffle"));
buttons->addSpacing(20);                              3
QHBoxLayout * cols = new QHBoxLayout();
setLayout(cols);
cols->addLayout(rows);
cols->addLayout(buttons);
cols->addStretch(0);                                  4
}
[ . . . ]
```

- 1 行的可拉伸空间。
- 2 列中按钮前的可拉伸空间。
- 3 按钮后的固定间距。
- 4 这如何影响按钮的大小？

如果使用示例 9.9 而不是示例 9.7 构建并运行此应用程序，你可以调整主窗口大小并观察到按钮不再增长，而是被推到角落。卡牌之间的水平间距不增长，但垂直间距会增长。

### 9.6.2 大小策略和大小提示

每个 QWidget 都有几个与其在屏幕上的大小相关的属性。某些小部件在运行时可以在一个或两个方向上使用额外空间。你可以通过设置自定义小部件的 sizePolicy 和 sizeHint 来控制其默认调整大小行为。sizeHint 保存了小部件的推荐 QSize；即，它首次出现在屏幕上时的大小。QSize 通过保存宽度和高度来定义小部件的大小。有几个成员函数可让你在运行时完全控制小部件的大小，包括 setMinimumSize()、setMaximumSize()、setMinimumHeight()、setMaximumHeight()、setSizeHint() 等。每个 QWidget 和 QLayout 都可以有一个水平 QSizePolicy 和一个垂直 QSizePolicy。大小策略 Minimum、Maximum、Fixed、Preferred、Expanding、MinimumExpanding 和 Ignore 表示小部件或布局愿意被调整大小的程度。默认策略是 Preferred/Preferred，这表明 sizeHint 具有小部件的首选大小。Ignore 表示 minimumHeight 和 minimumWidth 不限制调整大小操作。

显示固定大小内容的小部件不会从调整大小的小部件获得的额外空间中受益。因此，它们应具有 Fixed 或 Preferred 的水平和垂直大小策略。相比之下，可滚动小部件、容器小部件和文本编辑小部件应具有可扩展的大小策略，以便它们可以向用户显示更多信息，因为这可能是用户最初将小部件放大的原因。额外空间会分配给或从具有灵活大小策略的小部件中收回。

同一布局中具有扩展策略的小部件，会根据拉伸因子以不同于其他小部件的速率获得额外空间。

在图 9.14 中，你可以看到推按钮通常不会在任何维度上占用额外空间。在前两行中，一些按钮具有水平扩展大小策略。第二行演示了拉伸因子如何影响扩展按钮。在第三行中，你可以看到一个按钮占用了所有额外的垂直空间，并迫使前两行尽可能靠上。

![](img/12fdd2321a174fc4308428425c32fe0d_334_0.png)

### 图 9.14 可拉伸的按钮

### 9.6.3 练习：小部件布局

- 1. 在 Designer 中，尝试复制类似于图 9.14 的按钮布局。
- 2. 15 数码谜题（或 $n^2-1$ 数码谜题）涉及一个 4 x 4（$n \times n$）网格，其中包含编号为 1 到 15（1 到 $n^2-1$）的 15 块瓷砖和一个空位。唯一可以移动的瓷砖是紧邻空位的瓷砖。





- 使用 QPushButton 在 QGridLayout 中创建一个 15 数码游戏，如图 9.15 所示。

- 游戏开始时，方块以“随机”顺序呈现给玩家。游戏的目标是将它们重新排列，使其按升序排列，编号最小的方块位于左上角。

- 如果玩家解开了谜题，弹出一个显示“YOU WIN！”（或更巧妙的内容）的 QMessageBox。

- 添加一些按钮：

- **打乱**—通过执行大量（至少 50 次）合法的方块滑动来随机化方块。

- **退出**—终止游戏。

![](img/12fdd2321a174fc4308428425c32fe0d_335_0.png)

图 9.15 15 数码游戏示例

> **提示**
> 为了避免为每个按钮将信号连接到槽，您可以将按钮分组到 QButtonGroup 中，它有一个针对 QAbstractButton 的单参数信号。

> **提示**
> 从图 9.16 所示的类开始，并尝试将代码正确地划分到这些类中。“视图”类应处理 GUI，而“模型”类不应包含任何 QWidget 代码或依赖项，仅处理游戏逻辑。

![](img/12fdd2321a174fc4308428425c32fe0d_336_0.png)

图 9.16 谜题的模型-视图-控制器设计

## 9.7 设计器与代码集成

请考虑 ProductForm，即 Product 实例的表单，如图 9.17 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_336_1.png)

图 9.17 产品表单

QFormLayout 是一个便利的小部件，可方便地以两列格式组织 QLabel 和输入小部件。

ProductForm 小部件可以接受用户为新 Product 对象输入的数据。它可用于显示（只读）或编辑存储的 Product 实例的值。按钮可以具有取决于使用模式的文本和角色。例如，当用户添加新 Product 时，单击 OK 应导致使用表单中的值创建新的 Product 实例。如果用户改为单击 Cancel，则将丢弃这些值。在编辑模式下，当用户单击 OK 时，表单中的值将替换已存储实例中的值。在信息模式下，当用户单击 OK 时，表单应关闭，并且 Cancel 按钮应隐藏。在使用期间，ProductForm 持有对其正在编辑的 Product 的引用，如图 9.18 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_337_0.png)

图 9.18 产品及其表单

### 使用设计器设计表单

第一步是像往常一样选择一个基类名（例如 ProductForm）并为其编写头文件（ProductForm.h）和实现文件（ProductForm.cpp）。接下来，在设计器中创建一个同名的表单（ProductForm.ui）。为该表单的根对象（ProductForm）设置 objectName 后，uic 即可为相应的 UI 类（ui_ProductForm）生成头文件。图 9.19 显示了 uic 如何将设计器生成的带有 .ui 扩展名的特殊 XML 文件作为输入，并生成可在代码中包含的头文件。

![](img/12fdd2321a174fc4308428425c32fe0d_338_0.png)

示例 9.10 显示了生成代码的一小段。它定义了 ui_ProductForm 类和 Ui::ProductForm 派生类。您可以选择在 C++ 代码中使用哪一个。如您所见，有一个指向设计器表单中每个小部件的数据成员。每个成员的名称来自设计器表单中设置的对象名称，从而使您完全控制生成代码中的成员名称。

```
EXAMPLE 9.10 src/designer/productform/ui_ProductForm.h

[ . . . ]
class Ui_ProductForm
{
public:
    QVBoxLayout *verticalLayout;
    QFormLayout *formLayout;
    QLabel *label;
    QDoubleSpinBox *priceSpinbox;
    QLabel *label_2;
    QLabel *label_3;
    QLineEdit *nameLineEdit;
    QLabel *label_4;
    QTextEdit *descriptionEdit;
    QDateEdit *dateEdit;
    QSpacerItem *verticalSpacer;
    QDialogButtonBox *buttonBox;

    void setupUi(QDialog *ProductForm)
    [ . . . ]
};
namespace Ui {
    class ProductForm: public Ui_ProductForm {};
} // namespace Ui
[ . . . ]
```

![](img/12fdd2321a174fc4308428425c32fe0d_339_0.png)

### 什么是 Ui 类？

Ui 类是仅包含由 uic 工具生成的自动代码的类。它可以用作自定义表单的基类或数据成员。其成员由 setupUi() 方法初始化。

![](img/12fdd2321a174fc4308428425c32fe0d_339_1.png)

### 注意

设计器最初将 QDialogButtonBox 的几个信号连接到 QDialog 的 accept() 和 reject() 槽。您可以从可停靠的“信号和槽”编辑器中看到这一点。这意味着，只要在按下 OK 之前不更改底层 Product 对象，reject() 基类行为就会关闭对话框，而您可能不会更改。您仍然可能希望重写 accept()，但不需要将按钮的信号连接到它。基类版本也会关闭对话框。

### 集成方法

以下是将 Ui 类与基于 QWidget 的自定义表单类集成的三种方法。

- 1. 作为指针成员的聚合
- 2. 多重（私有）继承
- 3. 作为嵌入对象的聚合

指针聚合是推荐（也是默认）的方法，因为它允许更改 Ui 文件而不会导致与 ProductForm 头文件发生二进制断裂。示例 9.11 展示了指针成员聚合。ProductForm.h 使用前向类声明，而不是直接包含 Ui_ProductForm.h。

### 示例 9.11 src/designer/delegation/productform.h

```
[ . . . ]
#include <QDialog>
class Product;
class Ui_ProductForm;
class QWidget;
class QAbstractButton;
class ProductForm : public QDialog {
Q_OBJECT
public:
    explicit ProductForm(Product* product = 0, QWidget* parent=0); 1
    void setModel(Product* model);

public slots:
    void accept();
    void commit();
    void update();

private:
    Ui_ProductForm *m_ui;
    Product *m_model;
};
[ . . . ]
```

1 标记 explicit 以避免指针之间的隐式转换！

只有实现文件（如示例 9.12 所示）依赖于 uic 生成的头文件。这使得将此类放入库中（例如）变得更加容易。

### 示例 9.12 src/designer/delegation/productform.cpp

```
#include <QtGui>
#include "productform.h"
#include "ui_ProductForm.h"
#include "product.h"

ProductForm::ProductForm(Product* product, QWidget* parent)
: QDialog(parent), m_ui(new Ui::ProductForm), m_model(product) {
    m_ui->setupUi(this); 1
    update();
}

void ProductForm::setModel(Product* p) {
    m_model = p;
}

void ProductForm::accept() {
    commit();
    QDialog::accept();
}

void ProductForm::commit() {
    if (m_model == 0) return;
    qDebug() << "commit";
    m_model->setName(m_ui->nameLineEdit->text());
    QTextDocument *doc = m_ui->descriptionEdit->document();
    m_model->setDescription(doc->toPlainText());
    m_model->setDateAdded(m_ui->dateAdded->date());
    m_model->setPrice(m_ui->priceSpinbox->value());
}

void ProductForm::update() {
    if (m_model == 0) return;
    qDebug() << "update";
    m_ui->nameLineEdit->setText(m_model->name());
    m_ui->priceSpinbox->setValue(m_model->price());
    m_ui->dateAdded->setDate(m_model->dateAdded());
    m_ui->descriptionEdit->setText(m_model->description());
}
```

- 1 用来自 .ui 文件的值设置的有效实例填充 Ui 对象。
- 2 关闭对话框。

### 9.7.1 QtCreator 与设计器集成

QtCreator 以一种便捷的方式将设计器与 IDE 集成，为它理解 Ui 文件与其类文件之间对应关系的类生成集成代码和槽函数体。您可以一次性从 QtCreator 的文件 -> 新建 -> Qt -> 设计器表单类 创建新的 .ui 文件、头文件和相应的 .cpp 文件。图 9.20 显示了它支持的三种代码生成样式。

![](img/12fdd2321a174fc4308428425c32fe0d_342_0.png)

图 9.20 QtCreator 设计器代码生成选项

对于需要相互连接的子对象（例如 QMainWindow 的 GUI 组件），QtCreator 有一个很好的便利功能，如图 9.21 所示。您可以在小部件编辑器中右键单击任何发出信号的组件（例如“保存”按钮）或操作编辑器中的任何操作（例如 actionSave），并选择“转到槽”。接下来，从弹出的列表中选择一个信号（例如 triggered()）。QtCreator 会为您生成一个私有槽——头文件中的原型和实现文件中的存根——如果您还没有一个生成的名称（例如 on_actionOpen_triggered()）。您可以通过添加必要的操作细节来完成新槽的定义。您选择的信号将在运行时自动连接到该新定义的槽。您不会在实现（.cpp）文件中找到 connect 语句。相反，连接是由 QMetaObject::connectSlotsByName() 函数完成的。





![](img/12fdd2321a174fc4308428425c32fe0d_343_0.png)

图 9.21 QtCreator: 转到槽

第 10.5 节讨论了一个完全使用这些工具在 QtCreator 中编写的应用程序。

## 9.8 练习：输入窗体

- 1. 实现 OrderForm 类中缺失的方法，以构建 Order 对象的输入对话框窗体。起始代码位于 src/handouts/forms/manual1。对话框应类似于图 9.22 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_343_1.png)

图 9.22 订单窗体对话框

代码位于 orderform.cpp 中。

用户应单击 OK 将数据发送到 Order，或单击 Cancel 关闭对话框且不对 Order 做任何操作。

totalPrice 字段应为只读，并根据数量和单价计算。

- 2. 接下来，使用 Designer 创建相同的输入对话框，并使用委托或多重继承（如第 9.7 节所述）将其与代码集成。

## 9.9 事件循环：再探

在第 8.3 节中，我们介绍了 QApplication 和事件循环。现在您已经有一些 GUI 编程经验，准备更详细地了解事件。

QWidgets 向其他 QObjects 发送 QEvents，以响应鼠标事件和键盘事件等用户操作。小部件还可以响应来自窗口管理器的事件，例如重绘、调整大小或关闭事件。事件会被发布（即添加到事件队列），并可以被过滤和优先级排序。此外，可以直接向任何 QObject 发布自定义事件，或有选择地响应发布到其他对象的事件。您可以将事件的处理委托给专门定义的处理程序对象。

每个 QWidget 都可以特殊化，以自己的方式响应键盘和鼠标事件。图 9.23 是一个名为 KeySequenceLabel 的 QWidget 的屏幕截图，它捕获 QKeySequence 并为用户显示。

![](img/12fdd2321a174fc4308428425c32fe0d_344_0.png)

图 9.23 KeySequenceLabel 小部件

在示例 9.13 中，从私有槽的名称可以看出，QtCreator 用于构建 GUI。此外，我们选择了用于嵌入 UI 类的多重继承选项，因此 KeySequenceLabel 类派生自 QMainWindow 和设计器生成的 Ui 类。

### 示例 9.13 src/eventloop/keysequencelabel.h

```
[ ... ]
#include "ui_keysequencelabel.h"
#include <QList>
#include <QPair>
class QObjectBrowserAction;

class KeySequenceLabel : public QMainWindow, private Ui::KeySequenceLabel {
    Q_OBJECT

public:
    explicit KeySequenceLabel(QWidget *parent = 0);

protected:
    void changeEvent(QEvent * e);
    void keyPressEvent(QKeyEvent*);
    void leaveEvent(QEvent*);
    void enterEvent(QEvent*);
    void paintEvent(QPaintEvent*);
    void timerEvent(QTimerEvent*);
    void updateUi();

private slots:
    void on_actionShow_ObjectBrowser_triggered(bool checked);
    void on_m_clearButton_clicked();
    void on_actionQuit_triggered();

private:
    QObjectBrowserAction* m_browserAction;
    QList<QPair<int, int> > m_keys;
    int m_paints;
};

[ ... ]
```

- 1 QWidget 事件处理程序重写
- 2 QObject 事件处理程序重写

此类的实现包含一些有趣的内容。

对话框中有一个 QLabel，用于显示 QKeySequence。QKeySequence 类封装了最多四个按键的序列，通常用作调用 QActions 的快捷方式。KeySequenceLabel 小部件中重写了基类 keyPressEvent() 处理程序。在示例 9.14 中，可以看到它在子小部件看到按键之前捕获按键并将其保存到列表中。在 updateUI() 中，这些事件转换为 QKeySequence，然后转换为 QString，并通过 setText() 发送到 QLabel 进行显示。

### 示例 9.14 src/eventloop/keysequencelabel.cpp

```
[ . . . ]

void KeySequenceLabel::keyPressEvent(QKeyEvent* evt) {
    bool doNothing = false;

    if (evt->key() == 0) doNothing = true;
    if (m_keys.size() > 3) doNothing = true;

    if (doNothing) {
        QMainWindow::keyPressEvent(evt);
        return;
    }

    QPair<int, int> pair = QPair<int, int>(evt->modifiers(), evt->key());
    m_keys << pair;
    evt->accept();
    updateUI();
}

void KeySequenceLabel::updateUI() {
    if (m_keys.isEmpty()) {
        int keys[4] = {0, 0, 0, 0};
        for (int i=0; i<m_keys.size(); ++i) {
            QPair<int, int> pair = m_keys[i];
            keys[i] = pair.first | pair.second;
        }
        QKeySequence seq = QKeySequence(keys[0], keys[1], keys[2], keys[3]);
        m_label->setText(seq.toString());
    }
    else m_label->clear();
}
```

1 QWidget 的基类处理程序响应弹出窗口的 ESC 键。

我们定义了鼠标事件处理程序（如示例 9.15 所示），用于告知鼠标指针何时进入或离开小部件。

### 示例 9.15 src/eventloop/keysequencelabel.cpp

```
[ . . . ]

void KeySequenceLabel::enterEvent(QEvent* evt) {
    statusBar()->showMessage(tr("Mouse is in da house"));
    evt->accept();
}

void KeySequenceLabel::leaveEvent(QEvent* evt) {
    statusBar()->showMessage(tr("Mouse has left the building"));
    evt->accept();
}
}
```

在示例 9.16 中，构造函数使用 QObject 内置定时器并调用 QObject::startTimer()，该函数每隔 2 秒生成一个定时器事件。您可以通过每隔 2 秒用迄今执行的绘制事件数量更新 QLCDNumber 来处理 timerEvent()。例如，每当 LCDNumber 的值发生变化时，这会间接导致小部件重绘。您可以运行此应用程序，并尝试移动和调整小部件大小，以查看它如何影响绘制事件的数量。

### 示例 9.16 src/eventloop/keysequencelabel.cpp

```
[ . . . ]

KeySequenceLabel::KeySequenceLabel(QWidget* parent) :
    QMainWindow(parent), m_browserAction(new QObjectBrowserAction(this)) {
    setupUi(this);
    startTimer(2000);                                1
    m_paints = 0;
}

void KeySequenceLabel::timerEvent(QTimerEvent*) {
    m_lcdNumber->display(m_paints);
}

void KeySequenceLabel::paintEvent(QPaintEvent* evt) {
    ++m_paints;
    QMainWindow::paintEvent(evt);
}
}
```

1 每隔 2 秒发生一次定时器事件。

迄今讨论的所有 GUI 活动均通过事件和事件处理程序完成。本示例还有一个有趣的特性，我们现在来讨论。

从“工具”菜单中可以选择“显示对象浏览器”，并查看图 9.24 中的小部件。

![](img/12fdd2321a174fc4308428425c32fe0d_348_0.png)

### 图 9.24 QObjectBrowser 小部件

QObjectBrowser 是一个开源调试工具，可在程序执行期间以图形方式显示 QObject 树的属性、信号和槽。使用它的一种简单方法是将 QObjectBrowserAction 直接添加到 QMainWindow 的菜单中。

我们在 src/libs 中包含了该工具的一个略作修改的版本。

*由 Jeremy Magland 贡献，您可以从其最初发布开始关注此实用程序的开发，并查看 http://tinyurl.com/2adeqpy 上的社区建议和作者的回复。

### 自定义事件与信号和槽

一般而言，可以将信号视为带有语义的对象高级消息，而事件则是来自用户或系统的低级消息。两种机制都实现了发布/订阅模式。

可以定义自定义事件或自定义信号和槽。使用自定义事件，可以使用 `QObject::postEvent()` 向任何 `QObject` 发布消息，并使用 `installEventFilter()` 订阅发送给任何 `QObject` 的事件。也许您在想，如果需要传输自定义消息，应该使用哪种机制。

在大多数情况下，如果有选择，信号-槽连接优于自定义 `QEvent`，因为信号和槽是更安全、更高级且更灵活的消息传递机制。信号和槽更灵活，因为 emit 语句不需要目标对象，且信号可以发送给多个槽。

信号和槽也依赖于事件循环，如果您尝试将一个线程中对象的信号连接到另一个线程中创建的对象的槽，会立即注意到这一点。信号可以以阻塞或非阻塞方式传输到同一线程或另一个线程（带有自己的事件循环）中的槽。

### 9.9.1 QTimer

第 9.9 节展示了一个使用 `QObject` 内置定时器的示例。Qt 还提供了 `QTimer` 类，用于定时器的高级接口。`QTimer` 对象是一个以毫秒为单位启动时间间隔的倒计时定时器。当计时归零时，它会发出 `timeout()` 信号。

`QTimer` 可用于以固定间隔发出 `timeout()` 信号，或者，如果将 `singleShot` 属性设置为 true，则在指定间隔后仅发出一次信号。`QTimer` 具有一个静态 `singleShot()` 函数，在给定时间间隔后调用一次槽。如果倒计时间隔设置为零，`QTimer` 会在事件队列中的所有事件都处理完毕后立即发出其 `timeout()` 信号。

以下示例使用 `QTimer` 编写一个用于训练用户更快阅读的应用程序。这种方法的设计者还声称，它能提高用户的阅读理解能力。其思路是：一次短暂显示一串字符串，每次显示一个，让用户在字符串不再可见后尽快输入每个字符串。用户指定字符串长度和曝光时间。程序将显示的字符串与输入的字符串进行比较，并以某种适当的方式记分。用户逐渐增加字符串长度并减少曝光时间，以在此领域培养一种“力量”，这大概能转化为更强的文本阅读能力。





这个应用程序相对简单，可以从图 9.25 中的 UML 图中看出。

![](img/12fdd2321a174fc4308428425c32fe0d_350_0.png)

图 9.25 速读器 UML

MainWindow 的类定义如示例 9.17 所示。可以看到，它的几个槽使用了命名约定，使得 QMetaObject::connectSlotsByName(MainWindow) 能够正常工作。这些名称是 QtCreator 根据此约定生成的——这就是为什么你在代码中看不到它们的 connect 语句。

示例 9.17 src/timer/speed-reader/mainwindow.h

[ ... ... ]

class MainWindow : public QMainWindow {
    Q_OBJECT

public:
    explicit MainWindow(QWidget* parent = 0);
    ~MainWindow();

protected:
    void changeEvent(QEvent* e);
    void processTrial();

private:
    Ui::MainWindow* ui;

private slots:
    void on_nextButton_clicked();
    void on_responseString_returnPressed();
    void on_startButton_clicked();
    void on_lengthSlider_valueChanged(int value);
    void on_exposureSlider_valueChanged(int value);
    void timerDisplayRandStr();

private:
    int m_expInterval;
    RandomString m_randStr;
    int m_trials;
    int m_correctChars;
    int m_totTrials;
    int m_totCorrectChars;

};

[ . . . ]

此应用程序使用 QTimer 的静态函数 singleShot() 来控制每个随机字符串的曝光时间。singleShot() 在滑块选定的时间间隔过去后，向槽 timerDisplayRandStr() 发送 timeout() 信号。processTrial()（如示例 9.18 所示）展示了如何在没有显式 connect 语句的情况下建立连接。

示例 9.18 src/timer/speed-reader/mainwindow.cpp

[ . . . ]
void MainWindow::processTrial() {
    //clear response text editor
    ui->responseString->setText("**");
    //display the random string
    ui->targetString->setText(m_randStr.generateString());
    ui->responseString->setEnabled(false);
    ui->nextButton->setEnabled(false);
    //count the number of trials
    m_trials++;
    m_totTrials++;
    ui->nextButton->setText(QString("String %1").arg(m_trials));
    //begin exposure
    QTimer::singleShot(m_expInterval, this, SLOT(timerDisplayRandStr()));
}

void MainWindow::timerDisplayRandStr() {
    ui->targetString->setText(QString("**"));
    //enable the response line editor and next button
    ui->responseString->setEnabled(true);
    ui->responseString->setFocus();
    ui->nextButton->setEnabled(true);
}
{ . . . . }

图 9.26 是在选择曝光时间和字符串长度后运行程序的截图。

![](img/12fdd2321a174fc4308428425c32fe0d_352_0.png)

图 9.26 速读器截图

#### 9.9.1.1 练习：QTimer

- 1. 修改速读器应用程序（从示例 9.17 开始），将输入响应字符串的时间限制在用户指定的时间量内。你需要向用户界面添加另一个输入小部件。

- 2. 让用户可以选择使用某种语言的单词，而不是随机字符串。对于此问题，请随意使用文件 src/handouts/canadian-english-small，其中包含一种奇特英语方言的单词。你可以从我们的 [dist] 目录下载 src tarball。你如何控制这些单词的字符串长度？

## 9.10 绘图事件，绘制图像

小部件应在其 paintEvent() 方法内执行适当的绘制。这是 QWidget 可以创建 QPainter(this) 的唯一位置。

如你所观察到的，QPaintEvent 可能出于多种原因被发送到 QWidget：

- 1. 小部件被隐藏后又显示。
- 2. 小部件被调整大小或重新布局。
- 3. 调用了 update() 或 repaint()。

示例 9.19 定义了一个自定义 QWidget，它重写了 paintEvent()。

示例 9.19 src/widgets/life/lifewidget.h
[ . . . ]
class LifeWidget : public QWidget
{
    Q_OBJECT

public:
    explicit LifeWidget(QWidget* parent = 0);
    ~LifeWidget();

    QSize sizeHint() const;

    void paintEvent(QPaintEvent* evt);    1

public slots:
    void setImage(const QImage& image);

private:
    QImage m_image;
    QSize m_size;
};

[ . . . ]

1 自定义绘图事件

为 QWidget 获取 QPainter 的步骤：

- 1. 创建 QPainter(this)。
- 2. 使用 QPainter API 在 QWidget 上绘制。

示例 9.20 展示了一个 paintEvent()，它获取一个离屏 QImage 并将其直接绘制到 QWidget 上。

示例 9.20 src/widgets/life/lifewidget.cpp

[ . . . ]
void LifeWidget::paintEvent(QPaintEvent* evt) {
    QPainter painter(this);
    if (!m_image.isNull())
        painter.drawImage(QPoint(0, 0), m_image);
}

1 大多数 paintEvent 的第一行。

此程序根据 Conway's Game of Life 中描述的规则，绘制人口地图的连续代。* 图 9.27 显示了一代的快照。我们将在 17.2.3 节中并行化该游戏时再次讨论它。

![](img/12fdd2321a174fc4308428425c32fe0d_354_0.png)

图 9.27 Conway's Game of Life

通常，paintEvent() 不会被直接调用，但你可以安排其同步或异步调用。repaint() 在 paintEvent() 被调用之前不会返回。update() 在 QPaintEvent 被放入事件队列后立即返回。示例 9.21 在调用 update() 之前将图像缩放到正确大小并保存它，确保 LifeWidget 很快会显示新图像。

*http://en.wikipedia.org/wiki/Conway%27s_Game_of_Life

示例 9.21 src/widgets/life/lifewidget.cpp

[ . . . ]
void LifeWidget::setImage(const QImage& image) {
    m_size = image.size();
    m_image = image.scaled(size());
    update();
}

1 异步—立即返回。

## 9.11 复习问题

- 1. 列出 QWidget 共有的六个特性。
- 2. 什么是对话框？在什么地方适合使用它？
- 3. 什么是 QLayout？它的用途是什么？具体 QLayout 类的一个例子是什么？
- 4. 小部件可以是布局的子项吗？
- 5. 布局可以是小部件的子项吗？
- 6. 布局可以是另一个布局的子项吗？
- 7. 将图像列在资源文件中有什么优势？
- 8. 间距和拉伸有什么区别？

# 主窗口和操作

大多数 QApplication 管理一个单一的 QMainWindow。如图 10.1 所示，QMainWindow 具有大多数桌面应用程序共有的一些功能：

- 中央小部件
- 菜单栏
- 工具栏
- 状态栏
- 停靠区域

![](img/12fdd2321a174fc4308428425c32fe0d_356_0.png)

图 10.1 主窗口

在大多数应用程序中，QMainWindow 是所有 QAction、QWidget 和 QObject 堆对象的（祖）父对象。为应用程序扩展该类是常见做法，如示例 10.1 所示。

示例 10.1 src/widgets/mainwindow/mymainwindow.h

[ ... ]
class MyMainWindow : public QMainWindow {
    Q_OBJECT
public:
    explicit MyMainWindow(QWidget* parent=0);
    void closeEvent(QCloseEvent* event);

protected slots:
    virtual void newFile();
    virtual void open();
    virtual bool save();

[ ... ]

1 从基类重写，以捕获用户想要关闭窗口的时刻

## 10.1 QActions、QMenus 和 QMenuBars

QAction 派生自 QObject，是用户选择操作的基类。它提供了一个丰富的接口，可用于各种操作，你很快就会看到。QWidget 接口使每个小部件能够维护一个 QList<QAction*>。

所有 QWidget 都可以有 QAction。一些小部件通过上下文菜单提供 QAction 列表，另一些则通过菜单栏。有关如何从小部件提供上下文菜单的详细信息，请参阅 setContextMenuPolicy() API 文档。

QMenu 是一个 QWidget，为 QAction 集合提供特定类型的视图。QMenuBar 是菜单的集合，通常位于 QMainWindow 中。

当 QMenu 的父对象是 QMenuBar 时，QMenu 显示为带有熟悉界面的下拉菜单。当其父对象不是 QMenuBar 时，它可以弹出，如同对话框，在这种情况下它被视为上下文菜单。QMenu 可以有另一个 QMenu 作为其父对象，在这种情况下它成为子菜单。

1 上下文菜单通常通过单击鼠标右键或按菜单按钮激活。它被称为上下文菜单是因为菜单始终取决于上下文（当前选定或聚焦的 QWidget 或项目）。





为了帮助用户做出正确的选择，每个 QAction 可以包含以下内容：

- 菜单和/或按钮上显示的文本和/或图标
- 一个加速键，或快捷键
- 一个“这是什么？”和工具提示
- 一种在可见/不可见、启用/禁用和选中/未选中之间切换操作状态的方式
- changed()、hovered()、toggled() 和 triggered() 信号

图 10.2 中的 QMainWindow 具有一个菜单栏，该菜单栏包含一个提供两个选项的菜单。

![](img/12fdd2321a174fc4308428425c32fe0d_358_0.png)

图 10.2 QMenu

示例 10.2 显示了设置该菜单栏的代码。函数 QMainWindow::menuBar() 返回指向 QMenuBar 的指针，QMenuBar 是 QMainWindow 的子项。如果菜单栏不存在，menuBar() 函数会创建并返回指向空 QMenuBar 子项的指针。

```
EXAMPLE 10.2 src/widgets/dialogs/messagebox/dialogs.cpp

[ ... 10.2 ]

/* Insert a menu into the menubar. */
QMenu* menu = new QMenu(tr("&Questions"), this);

QMainWindow::menuBar()->addMenu(menu);

/* Add some choices to the menu. */
menu->addAction(tr("&Ask question"),
                this, SLOT(askQuestion()), tr("Alt+A*"));
menu->addAction(tr("Ask a &dumb question"),
                this, SLOT(askDumbQuestion()), tr("Alt+D*"));
}
```

对 QMenu::addAction(text, target, slot, shortcut) 的每次调用都会创建一个未命名的 QAction 并将其添加到 QMenu 中。然后它会调用其隐藏的基类函数 QWidget::addAction(QAction*)，该函数将新创建的 QAction 添加到 QMenu 的 QAction 列表中，以便在上下文菜单中使用。后者调用将新操作添加到菜单的 QList<QAction*> 中。

### 10.1.1 QActions、QToolbars 和 QActionGroups

因为应用程序可能为用户提供多种不同的方式来发出相同的命令（例如，菜单、工具栏按钮、键盘快捷键），因此将每个命令封装为操作有助于确保整个应用程序中行为一致且同步。QAction 根据需要发出信号并连接到槽。

在 Qt GUI 应用程序中，操作通常通过以下方式之一“触发”：

- 用户单击菜单选项。
- 用户按下快捷键。
- 用户单击工具栏按钮。

QMenu::addAction() 有多个重载形式。我们在示例 10.3 中使用从 QWidget 继承的版本 addAction(QAction*)。

这里可以看到如何将操作添加到菜单、操作组和工具栏中。我们首先从 QMainWindow 派生一个类，并为其配备多个 QAction 成员，以及一个 QActionGroup 和一个 QToolBar。

### 示例 10.3 src/widgets/menus/study.h

```
[ ... ]
class Study : public QMainWindow {
    Q_OBJECT
public:
    explicit Study(QWidget* parent=0);
    public slots:
    void actionEvent(QAction* act);
private:
    QActionGroup* actionGroup;
    QToolBar* toolbar;
1
2
QAction* useTheForce;
QAction* useTheDarkSide;
QAction* studyWithObiWan;
QAction* studyWithYoda;
QAction* studyWithEmperor;
QAction* fightYoda;
QAction* fightDarthVader;
QAction* fightObiWan;
QAction* fightEmperor;

protected:
QAction* addChoice(QString name, QString text);
};
[ ... ]
```

- 1. 用于捕获信号
- 2. 用于将操作显示为按钮

此类的构造函数设置菜单并将其安装在已是基类一部分的 QMenuBar 中，如示例 10.4 所示。

### 示例 10.4 src/widgets/menus/study.cpp

```
[ ... ]

Study::Study(QWidget* parent) : QMainWindow(parent) {
    actionGroup = new QActionGroup(this);
    actionGroup->setExclusive(false);
    statusBar();

    QWidget::setWindowTitle( "To become a jedi, you wish ? " );  1

    QMenu* useMenu = new QMenu("&Use", this);
    QMenu* studyMenu = new QMenu("&Study", this);
    QMenu* fightMenu = new QMenu("&Fight", this);

    useTheForce = addChoice("useTheForce", "Use The &Force");
    useTheForce->setStatusTip("This is the start of a journey...");
    useTheForce->setEnabled(true);
    useMenu->addAction(useTheForce);  2

    [ ... ]

    studyWithObiWan = addChoice("studyWithObiWan", "&Study With Obi Wan");
    studyMenu->addAction(studyWithObiWan);
    studyWithObiWan->setStatusTip("He will certainly open doors for you...");
fightObiWan = addChoice("FightObiWan", "Fight &Obi Wan");
fightMenu -> addAction(fightObiWan);
fightObiWan -> setStatusTip("You'll learn some tricks from him"
" that way for sure!");
[ . . . ]

QMainWindow::menuBar() -> addMenu(useMenu);
QMainWindow::menuBar() -> addMenu(studyMenu);
QMainWindow::menuBar() -> addMenu(fightMenu);

toolbar = new QToolBar("Choice ToolBar", this);
toolbar -> addActions(actionGroup -> actions());

QMainWindow::addToolBar(Qt::LeftToolBarArea, toolbar);

QObject::connect(actionGroup, SIGNAL(triggered(QAction*)),
this, SLOT(actionEvent(QAction*)));

QWidget::move(300, 300);
QWidget::resize(300, 300);
}
```

- 1. 此处使用的一些 `ClassName::` 前缀并非必需，因为函数可以在 `this` 上调用。类名可用于显式调用基类版本，或向读者显示调用的是哪个版本。
- 2. 它已经在一个 `QActionGroup` 中，但我们也将其添加到 `QMenu`。
- 3. 这为每个 `QActions` 在可停靠的小部件中提供了可见按钮。
- 4. 与其为每个操作的信号进行连接，不如对包含它们全部的 `ActionGroup` 执行一次连接。

可以将单个 `QAction triggered()` 信号连接到单个槽。在示例 10.5 中，我们将相关的 `QActions` 分组到 `QActionGroup` 中。如果此组中的任何成员被触发，`QActionGroup` 会发出单个信号 `triggered(QAction*)`，从而可以以统一的方式处理所有这些操作。该信号携带指向被触发的特定操作的指针，以便选择适当的响应。

### 示例 10.5 src/widgets/menus/study.cpp

```
[ . . . ]

// Factory function for creating QActions initialized in a uniform way
QAction* Study::addChoice(QString name, QString text) {
    QAction* retval = new QAction(text, this);
    retval->setObjectName(name);
    retval->setEnabled(false);
    retval->setCheckable(true);
    actionGroup->addAction(retval);
    return retval;
}
```

- 1. 将每个操作添加到 QActionGroup，这样我们只需要将一个信号连接到一个槽。

创建后，每个 QAction 通过 addAction() 被添加到三个其他对象中：

- 1. QActionGroup，用于信号处理
- 2. QMenu，QMenuBar 中三个可能的下拉菜单之一
- 3. QToolBar，其中它呈现为按钮

为了使此示例更有趣一些，我们在菜单选项之间建立了一些逻辑依赖关系，以使其与各种电影的情节保持一致。此逻辑在示例 10.6 所示的 actionEvent() 函数中表达。

### 示例 10.6 src/widgets/menus/study.cpp

```
[ . . . ]

void Study::actionEvent(QAction* act) {
    QString name = act->objectName();
    QString msg = QString();
    if (act == useTheForce ) {
        studyWithObiWan->setEnabled(true);
        fightObiWan->setEnabled(true);
        useTheDarkSide->setEnabled(true);
    }
    if (act == useTheDarkSide) {
        studyWithYoda->setEnabled(false);
        fightYoda->setEnabled(true);
        studyWithEmperor->setEnabled(true);
        fightEmperor->setEnabled(true);
        fightDarthVader->setEnabled(true);
    }
}

if (act == studyWithObiWan) {
    fightObiWan->setEnabled(true);
    fightDarthVader->setEnabled(true);
    studyWithYoda->setEnabled(true);
}
[...]

if (act == fightObiWan ) {
    if (studyWithEmperor->isChecked() ) {
        msg = "You are victorious!";
    }
    else {
        msg = "You lose.";
        act->setChecked(false);
        studyWithYoda->setEnabled(false);
    }
}
[...]

if (msg == QString()) {
    QMessageBox::information(this, "Result", msg, "ok");
}
}
```

因为所有操作都在 QActionGroup 中，单个 triggered(QAction*) 会导致调用 actionEvent()。

除一个以外的所有菜单选项最初都是禁用的。当用户从可用选项中进行选择时，其他选项会变为启用或禁用，如图 10.3 所示。请注意，按钮与菜单中的选项之间存在一致性。单击启用的按钮会导致相应的菜单项被选中。QAction 存储状态（启用/选中），QMenu 和 QToolBar 提供 QAction 的视图。





![](img/12fdd2321a174fc4308428425c32fe0d_364_0.png)

图 10.3 菜单和工具栏中的可操作动作

### 10.1.2 练习：CardGame GUI

编写一个黑杰克游戏，包含以下操作：

- 新游戏
- 发新手牌
- 洗牌
- 要牌——索要另一张牌
- 停牌——评估我的手牌
- 退出——停止游戏

这些操作应通过菜单栏和工具栏提供，如图 10.4 所示的主窗口应用程序。游戏规则将在下文说明。

游戏开始时，用户和庄家各发一手牌。每手牌最初由两张牌组成。用户先出牌，决定通过“要牌”操作向自己的手牌中添加零张或多张牌。每次“要牌”会向其手牌中添加一张牌。用户通过“停牌”操作表示不再需要牌。

游戏的目标是获得不大于 21 的最高总点数。

为评估手牌，“面牌”（J、Q、K）计为 10 点，A 可以计为 1 点或 11 点，以较优者为准。其他每张牌都有一个数字，其点数等于该数字。如果手牌由 A 和 J 组成，则最好将 A 计为 11 点，使总分为 21。但如果手牌由 8 和 7 组成，并加入一张 A，则最好将 A 计为 1 点。

![](img/12fdd2321a174fc4308428425c32fe0d_365_0.png)

图 10.4 黑杰克截图

如果玩家的总点数大于 21，则该玩家“爆牌”（输掉），手牌结束。

如果玩家手牌中有五张牌且总点数不大于 21，则该玩家赢得该手牌。

用户赢、输或停牌后，庄家可以继续要牌，直到总点数大于 18。达到该状态后，庄家必须停牌，手牌结束。得分更接近但不大于 21 的玩家获胜。如果两者得分相等，庄家获胜。

手牌结束后，用户只能选择“发牌”、“新游戏”或“退出”。（“要牌”和“停牌”被禁用。）

用户选择“发牌”后，该选项应在手牌结束前保持禁用状态。

记录庄家和用户各自赢得的游戏数量，初始为零，每手牌的胜者总分加一。在牌上方显示这些总数。

在不重置牌组的情况下继续发牌，直到牌组用完或用户选择“洗牌”。

尽量复用或扩展你在 6.9.1 节中开发的 `CardDeck` 及相关类。通过为每张牌显示一张图片为游戏添加图形表示，可参考 9.5 节和 9.6 节。为每个 `QAction` 提供下拉菜单和工具栏。确保仅在游戏开始后才启用“要牌”和“停牌”。在窗口顶部的只读 `QSpinBox` 中显示牌组中剩余的牌数。新游戏应将赢得的游戏总数清零并重置牌组。

### 设计建议

尽量保持模型类与视图类分离，而非在模型类中添加 GUI 代码。保持模型与视图的强分离是良好的编程风格，并能使你的项目从头到尾更易于管理。图 10.5 展示了一种可能的解决方案设计。

![](img/12fdd2321a174fc4308428425c32fe0d_366_0.png)

图 10.5 黑杰克 UML 图

## 10.2 区域和 QDockWidgets

任何从 QMainWindow 派生的类都有停靠窗口区域，分别位于中心窗口的四个侧面，如图 10.6 所示。这些区域用于将次要窗口（也称为停靠窗口）附加到中心窗口。

![](img/12fdd2321a174fc4308428425c32fe0d_367_0.png)

图 10.6 QMainWindow 区域

可将 QDockWidget 视为另一个窗口部件的信封。它具有标题栏和内容区域，用于容纳其他窗口部件。根据其属性设置，QDockWidget 可以被取消停靠（从而“浮动”）、调整大小、关闭、拖动到不同位置，或由最终用户停靠到同一或不同的停靠窗口部件。多个停靠窗口部件占据同一停靠区域是可以的。

QMainWindow 在中心窗口部件和 QDockWidgets 之间正确创建可滑动的 QSplitter。用于管理停靠窗口区域的两个主要 QMainWindow 函数是

- 1. setCentralWidget(QWidget*)，用于建立中心窗口部件
- 2. addDockWidget(Qt::DockWidgetAreas, QDockWidget*)，用于将给定的 QDockWidget 添加到指定的停靠窗口区域

停靠窗口在集成开发环境中很重要，因为不同情况下需要不同的工具或视图。每个停靠窗口都是一个窗口部件，可以通过停靠机制轻松地“插入”主窗口，如图 10.7 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_368_0.png)

图 10.7 Designer 浮动 QDockWindows

像大多数 Qt 应用程序一样，用于设计和构建 GUI 的工具 Designer 大量使用停靠窗口。Designer 有一个窗口部件编辑器（中心窗口部件）以及用于以下工具的可停靠视图：

- 窗口部件框
- 对象检查器
- 属性编辑器
- 信号/槽编辑器
- 动作编辑器
- 资源编辑器

这些可停靠项不需要同时全部可见，因此有一个“视图”菜单，可根据需要选择或取消选择它们。QMainWindow::createPopupMenu() 返回此菜单，允许你从上下文菜单中使用它，或将其添加到工具栏或下拉菜单中。

## 10.3 QSettings：保存和恢复应用程序状态

大多数桌面应用程序都有供用户配置设置的方式。设置/首选项/选项需要持久化。QSettings 包含该机制。

QSettings 在首次使用前必须使用应用程序名称、组织名称和组织域进行初始化。这可防止一个应用程序的设置意外覆盖另一个应用程序的设置。但是，如果 QApplication 本身已设置此信息（如示例 10.7 所示），则 QSettings 默认构造函数将使用它。

```
EXAMPLE 10.7 src/widgets/mainwindow/mainwindow-main.cpp

#include "myapplication.h"
#include <QApplication>

int main(int argc, char ** argv) {
  QApplication app( argc, argv );
  app.setOrganizationName( "objectlearning" );
  app.setOrganizationDomain( "objectlearning.net" );
  app.setApplicationName( "mainwindow-test" );
  MyMainWindow mw;
  mw.show();
  return app.exec();
}
```

既然 QApplication 已初始化，你可以使用默认构造函数创建 QSettings 实例。

在开发新的 QMainWindow 应用程序时，你可能首先想要保存的持久化设置是窗口大小和位置。你可能还想保存应用程序打开的最近文档名称。

QSettings 管理持久化的键/值对映射。它是一个 QObject，并使用类似于 QObject 属性接口的 setValue() 和 value() 来设置和获取其值。它可用于存储在多次执行之间需要记住的任何数据。

QSettings 需要组织名称和应用程序名称，但使用默认构造函数时，QSettings 会从 QApplication 获取这些值。每个名称组合定义了一个唯一的持久化映射，不会与其他名称的 Qt 应用程序的设置冲突。

### 单状态模式

允许多个实例共享相同状态的类是单状态模式的一种实现。具有相同组织/应用程序名称的两个 QSettings 实例可用于访问相同的持久化文件数据。这使得应用程序可以从不同源文件轻松访问公共设置。

QSettings 是单状态模式的一种实现。

QSettings 数据持久化存储的实际机制取决于实现且非常灵活。其存储可能性包括 Win32 注册表（Windows 中）和你的 $HOME/.settings 目录（Linux 中）。有关更多详细信息，请参阅 QSettings API 文档。

QMainWindow::saveState() 返回一个 QByteArray，其中包含有关主窗口工具栏和停靠窗口部件的信息。此过程使用每个子窗口部件的 objectName 属性，因此确保每个名称唯一非常重要。

saveState() 有一个可选的 int versionNumber 参数。QSettings 对象使用键字符串 "state" 存储该 QByteArray。

QMainWindow::restoreState() 接受一个 QByteArray（presumably 由 saveState() 创建），并使用其中包含的信息将工具栏和停靠窗口部件恢复到先前的布局。它也有一个可选的 versionNumber 参数。在构造对象后读取设置，如示例 10.8 所示。

### 示例 10.8 src/widgets/mainwindow/myMainwindow.cpp

```
[ . . . ]

void MyMainWindow::readSettings() {
    QSettings settings;
    QPoint pos = settings.value("pos", QPoint(200, 200)).toPoint();
    QSize size = settings.value("size", QSize(400, 400)).toSize();
    QByteArray state = settings.value("state", QByteArray()).toByteArray();
    restoreState(state);
    resize(size);
    move(pos);
}
```





你应该在用户想要退出但窗口关闭之前写入设置。合适的位置是在事件处理程序中，以便你可以在小部件本身处理之前处理该事件。示例 10.9 显示了 closeEvent() 的事件处理程序，它将此信息保存到 QSettings。

### 示例 10.9 src/widgets/mainwindow/mymainwindow.cpp

```
[ . . . ]

void MyMainWindow::closeEvent(QCloseEvent* event) {
if (maybeSave()) {
writeSettings();
event->accept();
} else {
event->ignore();
}
}

void MyMainWindow::writeSettings() {
/* Save position/size of main window */
QSettings settings;
settings.setValue("pos", pos());
settings.setValue("size", size());
settings.setValue("state", saveState());
}
```

## 10.4 剪贴板和数据传输操作

有时有必要将数据从一个地方“发送”到另一个地方。一种方法是剪贴板“剪切和粘贴”，另一种是“拖放”。两者使用的数据传输类是相同的。

每个 Qt 应用程序都可以通过 qApp->clipboard() 访问系统剪贴板。剪贴板保存键入的数据（文本、图形、URL 或自定义数据）。要将数据放入剪贴板，你需要创建一个 QMimeData，以某种方式对数据进行编码，并调用 QClipboard->setMimeData()。

- setText() 用于存储文本
- setHtml() 用于存储富文本
- setImageData() 用于图像
- setUrls() 用于 URL 或文件名列表

在示例 10.10 中，我们将系统剪贴板的 changed 信号连接到 MainWindow 的 clipboardChanged() 槽。每当有应用程序将内容复制到剪贴板时，就会发出该信号。你可以运行此示例，查看从 QTextEdit 或其他应用程序复制数据时可用的数据类型。

### 示例 10.10 src/clipboard/mainwindow.cpp

```
[ ... ... ]
MainWindow::MainWindow(QWidget * parent) :
    QMainWindow(parent),
    ui(new Ui::MainWindow)
{
    ui->setupUi(this);
    connect (qApp->clipboard(), SIGNAL(changed(QClipboard::Mode)),
             this, SLOT(clipboardChanged(QClipboard::Mode)));
}

void MainWindow::clipboardChanged(QClipboard::Mode) {
    QStringList sl;
    QClipboard *cb = qApp->clipboard();
    const QMimeData *md = cb->mimeData();
    sl << "Formats: " + md->formats().join("\n");
    foreach (QString format, md->formats()) {
        QByteArray ba = md->data(format);
        sl << " " + format + ": " + QString(ba);
    }
    ui->clipboardContentsEdit->setText(sl.join("\n"));
}

[ ... ... ]
```

图 10.8 显示了从 QTextEdit 复制文本时会发生什么。在这种情况下，剪贴板数据以三种方式编码：纯文本、HTML 和 OASIS 开放文档格式。你可以根据粘贴或拖放对象所需的数据类型选择使用哪种格式。

![](img/12fdd2321a174fc4308428425c32fe0d_373_0.png)

### 图 10.8 系统剪贴板演示

## 10.5 命令模式

在软件中提供撤销操作（undo）可以减少用户的焦虑并鼓励用户进行实验。与确认对话框相比，这可能是一个更好的选择。Qt 提供了类，使编写具有撤销功能的应用程序变得更加容易。

> **命令模式**
> 
> **命令模式**（Command pattern），如 [Gamma95] 所述，将操作封装为具有共同执行接口的对象。这样可以将操作放入队列、记录操作，并撤销已执行操作的结果。该模式的成功实现还可以提供一个通用位置来处理错误或意外情况。
> 
> 可以被认为在某种程度上实现了该模式的 Qt 类包括 QUndoCommand、QRunnable 和 QAction。

使用 Qt 实现命令模式特别容易：

- 你可以创建多个命令，并将它们排队在合适的容器中（例如 QQueue）。
- 可以通过将 QUndoCommand 推送到 QUndoStack 来执行它。
- 如果命令需要并发执行，你可以从 QRunnable 派生它们，并使用 QtConcurrent::run() 在线程池中调度它们。²
- 你可以将命令序列化到文件中，并稍后再次加载它们（也许在另一台机器上）以进行批处理或分布式执行。³

² 第 17.2 节讨论线程。
³ 第 7.4.1 节讨论序列化模式。

### 10.5.1 QUndoCommand 和图像操作

以下示例演示了 QUndoCommand 的用法。该程序使用图像操作。⁴ 本示例使用 QImage 类，这是一种与硬件无关的图像表示，使你能够操作单个像素。QImage 支持几种最流行的图像格式，包括 JPEG，⁵ 这是一种用于照片图像的有损压缩系统，我们在本示例中使用它。

首先，如示例 10.11 所示，我们从 QUndoCommand 派生了几个典型的图像操作。第一个操作通过对红、绿、蓝分量应用双精度乘数来调整每个像素的颜色。第二个操作将图像的一半替换为其另一半的镜像，可以是水平或垂直方向，具体取决于用户提供的参数。每个操作的构造函数接受源 QImage 的引用，并实例化一个具有相同大小和格式的空 QImage。

### 示例 10.11 src/undo-demo/image-manip.h

```
[ ... ]
class AdjustColors : public QUndoCommand {
public:
AdjustColors(QImage& img, double radj, double gadj, double badj)
: m_Image(img), m_Saved(img.size(), img.format()), m_RedAdj(radj),
m_GreenAdj(gadj), m_BlueAdj(badj) { setText("adjust colors"); }
virtual void undo();
virtual void redo();
```

⁴ 本示例受 Guzdial 和 Ericson [Guzdial07] 及其 MediaComp 项目的工作启发。
⁵ http://www.jpeg.org

```
private:
    QImage& m_Image;
    QImage m_Saved;
    double m_RedAdj, m_GreenAdj, m_BlueAdj;
    void adjust(double radj, double gadj, double badj);
};

class MirrorPixels : public QUndoCommand {
public:
    virtual void undo();
    virtual void redo();

    [ ... ]
```

两个操作都会在更改任何像素之前制作原始图像的副本。示例 10.12 显示了其中一个操作类 AdjustColors 的实现。其构造函数遍历 QImage 的像素，并对每个像素调用 pixel() 函数。pixel() 以 ARGB 四元组的形式返回颜色，这是一个无符号的 8 字节整数，格式为 AARRGGBB，其中每对字节表示颜色的一个分量。我们使用 qRed()、qGreen() 和 qBlue() 函数对这个四元组（已被定义为 QRgb 类型）进行操作，以提取三种基本颜色的各个值，每个值介于 0 到 255 之间。6 然后它用调整后的红、绿、蓝值替换像素。请记住，颜色调整操作将 int 值乘以 double 值，然后将乘积赋给 int 变量，这会导致截断。换句话说，调整无法通过执行反向乘法来逆转。

undo() 方法恢复到保存的图像副本。redo() 方法调用更改像素的函数。

### 示例 10.12 src/undo-demo/image-manip.cpp

```
void AdjustColors::adjust(double radj, double gadj, double badj) {
    int h = m_Image.height(), w = m_Image.width();

    int r, g, b;
    QRgb oldpix, newpix;

    m_Saved = m_Image.copy(); // save a copy of entire image

    for(int y = 0; y < h; ++y) {
        for(int x = 0; x < w; ++x) {
```

* 第四对保存 alpha 分量的值，表示像素的透明度。其默认值为 ff（255），即不透明。

```
oldpix = m_Image.pixel(x,y);
r = qRed(oldpix) * radj;
g = qGreen(oldpix) * gadj;
b = qBlue(oldpix) * badj;
newpix = qRgb(r, g, b);
m_Image.setPixel(x,y,newpix);
}
}
```

```
void AdjustColors::redo() {
qDebug() << "AdjustColors::redo()";
adjust(m_RedAdj, m_GreenAdj, m_BlueAdj);
}
```

```
void AdjustColors::undo() {
qDebug() << "AdjustColors::undo()";
m_Image = m_Saved.copy(QRect());
}
```

我们使用 QtCreator 设计了 GUI。QImage 在转换为 QPixmap 后显示在 QLabel 上。图 10.9 显示了该程序处理前的一张照片。

![](img/12fdd2321a174fc4308428425c32fe0d_376_0.png)

### 图 10.9 未受干扰的原始照片





图 10.10 显示了在对其应用了 AdjustColors 和两种 MirrorPixels 操作后的不幸场景。

![](img/12fdd2321a174fc4308428425c32fe0d_377_0.png)

## 图 10.10 撤销演示屏幕

UndoMainWin 类派生自 QMainWindow 并使用 QUndoStack。默认情况下，QtCreator 将 Ui 类作为指针成员嵌入到 UndoMainWin 中。在示例 10.13 中，私有槽最初是 QtCreator 在我们对设计器中的小部件和操作使用“转到槽”功能时生成的存根。

## 示例 10.13 src/undo-demo/undomainwin.h

```
#ifndef UNDOMAINWIN_H
#define UNDOMAINWIN_H

#include <QMainWindow>
#include <QUndoStack>

class QWidget;
class QLabel;
class QImage;
class QEvent;
namespace Ui {
class UndoMainWin;
}

class UndoMainWin : public QMainWindow {
Q_OBJECT
public:
explicit UndoMainWin(QWidget* parent = 0);
~UndoMainWin();

public slots:
void displayImage(const QImage& img);

private:
Ui::UndoMainWin* ui;
QLabel* m_ImageDisplay;
QImage m_Image;
QUndoStack m_Stack;

private slots:
void on_redoButton_clicked();
void on_openButton_clicked();
void on_actionAdjust_Color_triggered();
void on_actionUndo_The_Last_Action_triggered();
void on_actionHorizontal_Mirror_triggered();
void on_actionVertical_Mirror_triggered();
void on_actionQuit_triggered();
void on_actionSave_triggered();
void on_actionClose_triggered();
void on_saveButton_clicked();
void on_quitButton_clicked();
void on_adjustColorButton_clicked();
void on_undoButton_clicked();
void on_verticalMirrorButton_clicked();
void on_horizontalMirrorButton_clicked();
void on_actionOpen_triggered();
};

#endif // UNDOMAINWIN_H
```

在示例 10.14 中，您可以看到 QtCreator 用来将各部分连接在一起的实现风格。还要注意示例 10.13 中列出的私有槽的紧凑补全。

QImage 针对像素操作进行了优化。QPixmap 使用视频内存，是各种小部件用于需要在屏幕上显示的图像的类。如前所述，您可以将 QImage 转换为 QPixmap 并在 QLabel 中显示它。

## 示例 10.14 src/undo-demo/undomainwin.cpp

```
[ ... ]
#include "image-manip.h"
#include "ui_undomainwin.h"
#include "undomainwin.h"

UndoMainWin::UndoMainWin(QWidget *parent)
: QMainWindow(parent), ui(new Ui::UndoMainWin),
  m_ImageDisplay(new QLabel(this)), m_Image(QImage()) {
  ui->setupUi(this);
  m_ImageDisplay->setMinimumSize(640,480);
}

UndoMainWin::~UndoMainWin() {
  delete ui;
}

void UndoMainWin::displayImage(const QImage &img) {
  m_ImageDisplay->setPixmap(QPixmap::fromImage(img));
}

void UndoMainWin::on_actionOpen_triggered() {
  m_Image.load(QFileDialog::getOpenFileName());
  displayImage(m_Image);
}

void UndoMainWin::on_horizontalMirrorButton_clicked() {
  MirrorPixels* mp = new MirrorPixels(m_Image, true);
  m_Stack.push(mp);
  displayImage(m_Image);
}

void UndoMainWin::on_adjustColorButton_clicked() {
    double radj = ui->redSpin->value(), gadj = ui->greenSpin->value(),
           badj = ui->blueSpin->value();
    AdjustColors *ac = new AdjustColors(m_Image, radj, gadj, badj);
    m_Stack.push(ac);
    displayImage(m_Image);
}
[ . . . . ]
```

> 它既不是 QObject 也不是子对象，必须显式删除。

#### 10.5.1.1 练习：QUndoCommand 和图像操作

向示例 10.11 添加一些其他可撤销的图像操作。以下是一些可尝试的想法：

- 1. 单色——将三色图像转换为带有灰度的单色图像。通过将所有三个颜色分量设置为相同值来生成灰色。不幸的是，如果您只是将图像中所有像素的每个颜色值替换为三个值的平均值，总体效果会使图像看起来太暗。生成可接受灰度图像的标准方法是纠正蓝色被认为比红色“更暗”这一事实。您可以对每个像素应用常用的权重因子来调整每个颜色：redVal *= 0.30, greenVal *= 0.59, blueVal *= 0.11；然后您可以计算该像素的亮度。亮度（或强度）是一个 int，等于三个颜色值的加权平均值。在此情况下，由于您已经对它们进行了加权，因此 luminance = redVal + greenVal + blueVal。最后，将像素的每个三个颜色值替换为亮度。

- 2. 负片——将三色图像转换为其负片。为此，只需将每个颜色值 v 替换为 255 – v。

- 3. 打乱颜色——对于每个像素，置换颜色值，使红色值获得原始蓝色值，绿色值获得原始红色值，蓝色值获得原始绿色值。

7 例如，http://tinyurl.com/ydpjyk 讨论亮度。

- 4. 三色——对于每个像素，计算其颜色强度（三种颜色的平均值）ci。如果 ci 低于 85，则将其红色和蓝色值减为 0。如果 ci 为 85 或更高但低于 170，则将其蓝色和绿色值减为 0。如果 ci 为 170 或更高，则将其红色和绿色值减为 0。

- 5. 边缘曝光——对于每个像素，将其颜色强度与下方像素的颜色强度进行比较。如果差值的绝对值超过阈值（作为参数提供），则将其颜色设置为黑色（所有三个颜色值均为 0）；否则将其颜色设置为白色（所有三个颜色值均为 255）。

## 10.6 tr() 和国际化

如果您编写的程序可能被翻译成另一种语言（**国际化**），Qt Linguist 和 Qt 翻译工具已经解决了如何组织以及将翻译字符串放在哪里的问题。为了准备代码以进行翻译，您可以使用 `QObject::tr()` 将应用程序中任何可翻译的字符串包围起来。当用作非静态函数时，它使用 `QMetaObject` 提供的对象类名作为“上下文”来对翻译字符串进行分组。

`tr()` 服务于两个目的：

- 1. 它使 Qt 的 lupdate 工具能够提取所有可翻译的字符串文字。

- 2. 如果可用翻译，并且已选择语言，则该函数返回翻译后的字符串。

如果没有可用翻译，`tr()` 返回原始字符串。

**注意**

重要的是，每个可翻译字符串确实完全位于 `tr()` 函数内部，并且在编译时可提取。对于带有参数的字符串，请使用 `QString::arg()` 函数将参数放入翻译字符串中。例如：

```
statusBar()->message(tr("%1 of %2 complete. progress: %3%")
.arg(processed).arg(total).arg(percent));
```

这样，在语言改变单词/思想顺序的情况下，翻译可以将参数放在不同的顺序中。

以下工具用于翻译：

- 1. lupdate—扫描设计器 .ui 文件和 C++ 文件中的可翻译字符串。生成 .ts 文件。

- 2. linguist—编辑 .ts 文件并使用户能够输入翻译。

- 3. lrelease—读取 .ts 文件并生成 .qm 文件，应用程序使用这些文件加载翻译。

有关如何使用这些工具的更多详细信息，请参阅 linguist 手册。

## 10.7 练习：主窗口和操作

- 1. 编写一个文本编辑器应用程序，以 QTextEdit 作为其中心小部件。

- 在窗口标题中显示文件名以及是否有更改需要保存。

- 文件菜单：添加打开、另存为和退出操作。

- 帮助菜单：添加关于和关于 Qt 操作

- 如果有更改需要保存，请要求用户确认退出。

- 2. 编写一个应用程序，允许用户从磁盘中选择并打开文本（或富文本）文件，并通过滚动查看其内容。滚动视图一次应至少显示十行。

它还应允许用户在该文件中搜索字符串。如果找到该字符串，则包含它的行应出现在滚动视图中，以便用户可以看到它在文件中的上下文。如果未找到，则应在状态栏中显示适当的消息。

用户应单击按钮来搜索搜索字符串的下一个出现或上一个出现。

还应该有一个关闭按钮，它从显示中删除文件并邀请用户选择另一个文件或退出。

图 10.11 是一个可能解决方案的屏幕截图。两个菜单包含复制所有推按钮的操作，除了清除搜索（它只是清除搜索文本）。





![](img/12fdd2321a174fc4308428425c32fe0d_383_0.png)

图 10.11 文本文件浏览器

- 3. QTextEdit 提供撤销和重做方法。研究这些功能，并讨论可以撤销或重做的操作。

## 10.8 复习问题

- 1. QMainWindow 的主要特性有哪些？
- 2. 如何在 QMainWindow 中安装 QMenuBar？
- 3. 如何保存并稍后恢复 GUI 应用中小部件的大小、位置和布局？
- 4. 什么是中心小部件？
- 5. 小部件如何成为中心小部件？
- 6. 停靠小部件用于什么？
- 7. 一个应用程序中可以有多少个停靠小部件？
- 8. 如何使用停靠小部件？
- 9. 什么是动作？
- 10. 如何使用动作？
- 11. 什么是动作组？为什么要在应用程序中使用一个？
- 12. 如何让不懂英语的人也能使用你的应用程序？

# 泛型和容器

本章更深入地探讨了泛型主题。泛型是可以同样轻松地作用于对象和基本类型的类和函数。Qt 容器类是基于模板的泛型类，我们展示了列表、集合和映射的用法。本章还讨论了重载运算符、托管容器和隐式共享。

## 11.1 泛型和模板

C++ 支持四类不同的类型：

- 基本类型：`int`、`char`、`float`、`double` 等。
- 指针
- `class/struct` 的实例
- 数组

由于这四类不同的类别没有共同的基础类型，如果不使用 **模板**，要编写能够作用于多个类别的泛型函数和类将会很困难。模板为 C++ 编译器提供了一种手段，用于生成带参数化类型的类和函数的不同版本，并具有共同行为。它们通过使用关键字 `template` 以及用尖括号 `<>` 括起来的模板参数来区分。

**模板参数**与函数参数不同，它不仅可以传递值和类型，还可以传递类型表达式。

```cpp
template <class T> class String { ... };
template <class T, int max> class Buffer {
    T v[max];
};
String<char> sl;
Buffer<int, 10> intBuf10;
```

### 11.1.1 函数模板

函数模板创建遵循相同模式的类型检查函数。示例 11.1 定义了一个模板函数，通过反复应用 `operator*=` 将类型 `T` 的值提升到 `exp` 次幂。

#### 示例 11.1 src/templates/template-demo.cpp

```cpp
[ ... ]
template <class T> T power (T a, int exp) {
    T ans = a;
    while (--exp > 0) {
        ans *= a;
    }
    return (ans);
}
```

同样，编译器必须做额外工作来提供 C++ 的这一便捷功能。编译器会扫描你的代码，并根据函数调用中提供的参数类型生成尽可能多的不同函数体，以便所有调用都能在编译时解析，如示例 11.2 所示。尽管模板参数中包含关键字 `class`，但 `T` 可以是类 _或_ 基本类型。在此示例中，对类型 `T` 的唯一限制是它必须是定义了 `operator*=` 的类型。

#### 示例 11.2 src/templates/template-demo.cpp

```cpp
[ . . . ]

int main() {
    Complex z(3,4), z1;
    Fraction f(5,6), f1;
    int n(19);
    z1 = power(z,3);                            1
    f1 = power(f,4);                            2
    z1 = power<Complex>(n, 4);                  3
    z1 = power(n,5);                            4
}
```

- 1. 第一次实例化：T 是 Complex。
- 2. 第二次实例化：T 是 Fraction。
- 3. 如果实际参数不够“具体”，请提供显式模板参数。
   这将导致调用一个已经实例化的函数。
- 4. 将调用哪个版本？

每当编译器第一次看到带特定参数类型组合的模板函数被使用时，我们就说该模板已被 **实例化**。随后对 `power(Complex, int)` 或 `power(Fraction, int)` 的使用将转化为普通函数调用。

> 注意 重载函数与同一模板函数的多个特例化之间的一个重要区别在于，重载函数必须返回相同的类型。示例 11.2 展示了模板 `power()` 函数的不同版本，具有不同的返回类型。重载函数必须具有相同的返回类型。

#### 11.1.1.1 练习：函数模板

- 1. 完成示例 11.2。特别是，编写泛型 `Complex` 和 `Fraction` 类，并修复 `main()` 使其能够工作并使用这些类。

- 2. 根据示例 5.13 编写 `swap()` 的模板版本。编写客户端代码对其进行彻底测试。

- 3. 是否存在 `swap()` 不适用的类型？

- 4. 指定模板 swap 函数中类参数的限制。

### 11.1.2 类模板

与函数一样，类也可以使用参数化类型。类模板指定如何生成特定类型的泛型数据结构。所有 Qt 容器类以及标准模板库（STL）中的所有容器都是参数化的。参数回答了“容器装什么？”这个问题。图 11.1 展示了两个模板类的 UML 图。

![](img/12fdd2321a174fc4308428425c32fe0d_388_0.png)

图 11.1 基于模板的栈

UML 在类框的右上角的小偏移框中定位模板参数。示例 11.3 包含这些类的定义。

#### 示例 11.3 src/containers/stack/stack.h

```cpp
[ . . . ]

#include <QDebug>
template<class T> class Node {
public:
    Node( T value ): m_Value(value), m_Next(0) {}
    ~Node() ;
    T GetValue() const { return m_Value;}
    void setValue( T value) {m_Value = value;}
    Node<T>* getNext() const {return m_Next;}
    void setNext(Node<T>* next) {m_Next = next;}

private:
    T m_Value;
    Node<T>* m_Next;
};

template<class T> Node<T>::~Node() {
    qDebug() << m_Value << " deleted " << endl;
    if(m_Next) {
        delete m_Next;
    }
}

template<class T> class Stack {
public:
    Stack(): m_Head(0), m_Count(0) {}
    ~Stack<T>() { delete m_Head; }
    void push(const T& t);
    T pop();
    T top() const;
    int count() const;
private:
    Node<T>* m_Head;
    int m_Count;
};
```

所有模板定义（类 *和* 函数）都必须出现在头文件中。这是编译器从模板声明生成代码所必需的。

请注意，在示例 11.3 和示例 11.4 中，所需的模板声明代码 `template<class T>` 位于每个名称中带有模板参数的类或函数定义之前。

#### 示例 11.4 src/containers/stack/stack.h

```cpp
[ . . . ]

template <class T> void Stack<T>::push(const T& value) {
    Node<T>* newNode = new Node<T>(value);
    newNode->setNext(m_Head);
    m_Head = newNode;
    ++m_Count;
}

template <class T> T Stack<T>::pop() {
    Node<T>* popped = m_Head;
    if (m_Head == 0) {
        m_Head = m_Head->getNext();
        T retval = popped->getValue();
        popped->setNext(0);
        delete popped;
        --m_Count;
    }
    return retval;
}

return 0;
}
```

对象的创建在模板函数 push() 中以泛型方式处理。Node<T> 类的析构函数递归删除 Node 指针，直到遇到 m_next 指针为零的指针。以这种方式控制 Node<T> 对象的创建和销毁，使 Stack<T> 能够完全管理其动态内存。示例 11.5 包含一些客户端代码来演示这些类。

#### 示例 11.5 src/containers/stack/main.cpp

```cpp
#include <QDebug>
#include <string>
#include "stack.h"

int main() {
    Stack<int> intStack1, intStack2;
}
```

这是对指针调用 delete 会自动调用与该指针关联的析构函数这一事实的结果。





```
int val;
for (val = 0; val < 4; ++val) {
    instack1.push(val);
    instack2.push(2 * val);
}
while (instack1.count()) {
    val = instack1.pop();
    qDebug() << val;
}
Stack<QString> stringstack;
stringstack.push("First on");
stringstack.push("second on");
stringstack.push("First off");
QString val2;
while (stringstack.count()) {
    val2 = stringstack.pop();
    qDebug() << val2;
}
qDebug() << "Now instack2 will self destruct.";
return 0;
}
```

运行程序时，您应该看到以下输出：

```
3 deleted
3
2 deleted
2
1 deleted
1
0 deleted
0
First off deleted
"First off"
second on deleted
"second on"
First on deleted
"First on"
Now instack2 will self destruct.
6 deleted
4 deleted
2 deleted
0 deleted
```

**注意** 因为为每个`Q_OBJECT`都需要由moc生成额外代码，且`moc`不够智能，无法知道如何为模板类生成特化，因此不允许创建同时标记为`Q_OBJECT`的类模板。

### 11.1.3 练习：泛型与模板

- 1. 将`Stack`的函数定义放在单独的文件（`stack.cpp`）中，适当修改项目文件，然后构建应用程序。解释结果。
- 2. 此应用程序有多通用（即，类`T`必须满足什么条件才能在此处使用）？
- 3. 什么限制了`Stack<T>`的大小？
- 4. 编写一个模板`Queue<T>`类和客户端代码来测试它。

## 11.2 泛型、算法与运算符

重载运算符符号使我们能够为类定义一个与基本类型一致的通用接口。许多泛型算法利用这一点，使用通用运算符来执行比较等基本功能。

### qSort

`qSort()`函数是一种使用堆排序算法实现的泛型算法。示例11.6展示了如何在两个相似但不同的容器上使用它。`qSort()`可以应用于任何包含公开定义了`operator<()`和`operator==()`函数的对象的Qt容器。原始数值类型的容器也可以使用此函数进行排序。

1 维基百科上有一篇关于堆排序的好文章（http://en.wikipedia.org/wiki/Heapsort）。

### 示例11.6 src/containers/sortlist/sortlist4.cpp

```cpp
#include <QList>
#include <QtAlgorithms> // for qSort()
#include <QStringList>
#include <QDebug>

class CaseIgnoreString : public QString {
public:
    CaseIgnoreString(const QString& other = QString())
        : QString(other) {}
    bool operator<(const QString& other) const {
        return toLower() < other.toLower();
    }
    bool operator>=(const QString& other) const {
        return toLower() == other.toLower();
    }
};

int main() {
    CaseIgnoreString s1("Apple"), s2("Bear"),
        s3("Cat"), s4("dog"), s5("Dog");

    Q_ASSERT(s4 == s5);
    Q_ASSERT(s2 < s3);
    Q_ASSERT(s3 < s4);

    QList<CaseIgnoreString> namelist;

    namelist << s5 << s1 << s3 << s4 << s2;

    qSort(namelist.begin(), namelist.end());
    int i = 0;
    foreach (const QString &str, namelist) {
        qDebug() << "QSort namelist[" << i << "] = " << str;
        ++i;
    }

    QStringList strlist;
    strlist << s5 << s1 << s3 << s4 << s2;

    qSort(strlist.begin(), strlist.end());
    qDebug() << "StringList sorted: " + strlist.join(", ");

    return 0;
}
```

- 1. 按绝对未排序的顺序插入所有项目。
- 2. 值集合保存QString，但如果添加CaseIgnoreString，则需要转换。

`operator<<()`（即来自C的左移运算符）在`QList`类中已被重载，用于向列表追加项目。

示例11.7显示了此程序的输出。

### 示例11.7 src/containers/sortlist/sortlist-output.txt

```
namelist [0] = Apple
namelist [1] = bear
namelist [2] = Cat
namelist [3] = dog
namelist [4] = Dog
StringList sorted: Apple, Cat, Dog, bear, dog
```

请注意，当CaseIgnoreString对象被添加到QStringList时，它们会进行区分大小写的排序。这是因为每个CaseIgnoreString在添加到strlist时都必须转换为QString。因此，在比较strlist的元素时，它们作为QString进行比较并按区分大小写的方式排序。

### 11.2.1 练习：泛型、算法与运算符

- 1. QStringList是一个值容器，包含具有延迟写时复制的对象。在某种意义上，它类似于指针容器，但更智能。在示例11.6中，一个CaseIgnoreString被添加到QStringList，这需要转换。这是否需要复制实际字符串数据？为什么或为什么不？
- 2. 向ContactList添加更多函数（图11.2）。

![](img/12fdd2321a174fc4308428425c32fe0d_394_0.png)

图11.2 ContactList UML

运算符`+=`和`-=`应分别调用`add()`和`remove()`。

编写一些客户端代码来测试这些函数。

## 11.3 排序映射示例

如前所述，QMap是一个关联数组，在添加和删除项目时保持键的排序顺序。基于键的插入和删除速度快（log(n)），迭代按键顺序进行。

QMap是一个值容器，但指针是简单值，因此可以使用QMap存储指向堆分配Q对象的指针。然而，默认情况下，值容器不管理堆对象，为了避免内存泄漏，您必须确保它们在适当的时候被删除。图11.3描述了一个扩展QMap以包含教科书信息的类。通过从QMap派生，QMap的整个公共接口成为TextbookMap公共接口的一部分。我们只添加了一个析构函数加上两个便捷函数，以便在容器中添加和显示教科书。这种便捷也会带来一些问题，如下所示。

![](img/12fdd2321a174fc4308428425c32fe0d_395_0.png)

图11.3 TextbookMap

TextbookMap由<键,值>对组成，ISBN号作为键，Textbook指针作为值。示例11.8显示了类定义。

### 示例11.8 src/containers/qmap/textbook.h

```cpp
#ifndef _TEXTBOOK_H_
#define _TEXTBOOK_H_

#include <QObject>
#include <QString>
#include <QMap>

class Textbook : public QObject {
    Q_OBJECT
public:
    Textbook(QString title, QString author, QString isbn, uint year);

    [ . . . . ]
private:
    uint m_YearPub;
    QString m_Title, m_Author, m_Isbn;
};

/* Managed collection of pointers */
class TextbookMap : public QMap<QString, Textbook*> {
public:
    ~TextbookMap();
    void add(Textbook* text);
    QString toString() const;

};
#endif
```

在示例11.9中，析构函数对QMap的values()使用qDeleteAll()，删除每个指针。这对于值容器管理其对象是必要的。

### 示例11.9 src/containers/qmap/qmap-example.cpp

```cpp
[ ... ]

TextbookMap::~TextbookMap() {
    qDebug() << "Destroying TextbookMap ..." << endl;
    qDeleteAll(values());
    clear();
}

void TextbookMap::add(Textbook* text) {
    insert(text->getIsbn(), text);
}

QString TextbookMap::toString() const {
    QString retval;
    QTextStream os(&retval);
    const_iterator itr = constBegin();
    for ( ; itr != constEnd(); ++itr)
        os << "[" << itr.key() << "] " << ": "
           << itr.value()->toString() << endl;
    return retval;
}
```

### 遍历映射的多种方式

遍历映射中的每个元素并获取值可以有多种方式。示例11.9使用C风格的`for`循环和STL风格的迭代器。在单核机器上，这种方法恰好相当高效。这里使用相同方法但采用`Qt foreach`循环编写，在纸上看起来不错，但在运行时，它会创建一个临时列表并需要`n(log2(n))`次树查找，因此在空间或时间上效率不高。

```cpp
void TextbookMap::showAll() const {
    foreach (QString key, keys()) {
        cout << "[" << key << "] = "
             << value(key)->toString() << endl;
    }
}
```

重要的是要理解，如示例11.10所示的客户端代码所见，当您从TextbookMap中`remove()`一个指针时，您也移除了管理该指针的责任。一旦移除它，您就有责任删除该指针！换句话说，客户端代码很容易产生内存泄漏。其他QMap成员函数（例如`QMap::erase()`和`QMap::take()`）也会出现同样的问题。您可以通过用TextbookMap版本隐藏危险的QMap函数来减轻这些特定问题，这些版本会删除和删除或重新托管不再需要的Textbook指针。另一个（或许更安全）选项是使用私有派生而不是公有派生。然后，TextbookMap公共接口将仅包含您（仔细）定义的安全公共成员函数。

### 示例11.10 src/containers/qmap/qmap-example.cpp

```cpp
int main() {
    Textbook* t1 = new Textbook("The C++ Programming Language",
                                  "Stroustrup", "0201700735", 1997);
    Textbook* t2 = new Textbook("XML in a Nutshell",
                                "Harold", "0596002920", 2002);
    Textbook* t3 = new Textbook("UML Distilled",
                                "Fowler", "0321193687", 2004);
    Textbook* t4 = new Textbook("Design Patterns", "Gamma",
                                "0201633612", 1995);
}
```





```cpp
{
    TextbookMap m;
    m.add(t1);
    m.add(t2);
    m.add(t3);
    m.add(t4);
    qDebug() << m.toString();
    m.remove(t3->getIsbn());
}
qDebug() << "After m has been destroyed we still have.\n"
         << t3->toString();
return 0;
}
```

- 1 用于演示目的的内部块
- 2 已移除但未删除
- 3 块结束—局部变量被销毁

当 TextbookMap::ShowAll() 遍历容器时，您可以从示例 11.11 的输出中看到，教科书已按 ISBN（键）排序。

## 示例 11.11 src/containers/qmap/qmap-example-output.txt

```
src/containers/qmap> ./qmap
[2016133612]:Title: Design Patterns; Author: Gamma; ISBN: 0201633612;
Year: 1995
[0201700735]:Title: The C++ Programming Language, Author: Stroustrup;
ISBN: 0201700735; Year: 1997
[0321193687]:Title: UML Distilled; Author: Fowler; ISBN: 0321193687;
Year: 2004
[0596002920]:Title: XML in a Nutshell; Author: Harold; ISBN:
0596002920; Year: 2002
Destroying TextbookMap ...
After m has been destroyed we still have:
Title: UML Distilled; Author: Fowler; ISBN: 0321193687; Year: 2004
src/containers/qmap>
```

## 11.4 函数指针和函数对象

函数对象是可调用的泛化结构。常规 C 和 C++ 函数（可轻松转换为函数指针）属于此类。泛型算法通常被重载以接受各种类型的可调用对象作为参数。示例 11.12 演示了如何通过函数指针间接调用函数。

## 示例 11.12 src/functors/pointers/main.cpp

```cpp
#include <QtGui>

QString name() {
    return QString("Alan");
}

typedef QString (*funcPtr)();
Q_DECLARE_METATYPE(funcPtr);

int main() {
    qRegisterMetaType<funcPtr>("funcPtr");
    funcPtr ptr = name;

    QString v = (*ptr)();
    qDebug() << v << endl;
}
```

- 1. 返回 `QString` 且不接受参数的函数。
- 2. 声明，以便可在 `QVariant` 中使用。
- 3. 注册，以便可在排队信号参数中使用。
- 4. 函数名求值为指向函数的指针。
- 5. 通过解引用函数 `ptr` 来调用方法。
- 6. 打印 "Alan"

函数指针在 C 中常用于回调，或用于需要在响应某些事件时调用的函数。在 C++ 中，也可以使用面向对象的、基于模板的机制。这样，您可以在编译时指定参数和返回类型，从而使其使用类型安全。

C++ 中的函数对象是一个可调用对象，其行为类似于函数指针，即可以像函数一样被解引用和调用。符合 TR1 或更高版本的 C++ 标准库在 `<functional>` 头文件中为这些对象提供了基类类型。C++ 函数调用运算符提供了部分语法糖，使对象表现得像函数。类型 `std::unary_function` 和 `std::binary_function` 为 C++ 函数对象提供了额外的类型信息。它们是可扩展的参数化基类，可用于 QtAlgorithms、C++ STL 和 Qt Concurrent 库。示例 11.13 展示了如何定义可在使用函数指针的地方使用的函数对象。

1 C++ 技术报告 1（TR1）是一份草案文档，包含了对 C++ 标准库的拟议添加内容，这些内容很可能被纳入下一个官方标准。有关更多信息，请参阅此维基百科文章 [http://en.wikipedia.org/wiki/C%2B%2B_Technical_Report_1]。

## 示例 11.13 src/functors/operators/functors.h

```
[ . . . . ]
class Load : public std::unary_function<QString, QImage> {
public:
    QImage operator() ( const QString& imageFileName) const {
        return QImage(imageFileName);
    }
};

class Scale {
public:
    typedef QImage result_type;
    QImage operator() ( QImage image ) const {
        for (int i=0; i<10; ++i) {
            QImage copy = image.copy();
            copy.scaled(100, 100, Qt::KeepAspectRatio);
        }
        if (image.width() < image.height()) {
            return image.scaledToHeight(imageSize,
                Qt::SmoothTransformation);
        } else {
            return image.scaledToWidth(imageSize,
                Qt::SmoothTransformation);
        }
    }
};

class LoadAndScale : public std::unary_function<QString, QImage> {
public:
    Scale scale;
    QImage operator() ( const QString& imageFileName) const {
        QImage image(imageFileName);
        return scale(image);
    }
};

[ . . . . ]
```

- 1 定义 result_type。
- 2 函数对象所需的特性。
- 3 也定义 result_type。

在示例 11.14 中，创建了一个 LoadAndScale 的临时实例并将其传递给一个 QtConcurrent 算法，该算法被重载以接受函数指针和 std::unary_function 对象作为其映射函数。QtConcurrent 在第 17.2 节中有更详细的讨论。

## 示例 11.14 src/functors/operators/imagefunctor.cpp

```
[ . . . ]
connect (m_futureWatcher, SIGNAL(progressValueChanged(int)),
 this, SIGNAL(progressCurrent(int)));
 emit statusMessage("Loading and Transforming in parallel");
 m_futureWatcher->setFuture(QtConcurrent::mapped(files,
 LoadAndScale()));
```

## 11.5 享元模式：隐式共享类

与 Java 不同，C++ 没有垃圾回收。垃圾回收是一个回收不再被引用的堆内存的线程。它在 CPU 相对空闲或内存即将耗尽时运行。当对象不再被引用时，它会被删除，其占用的内存将可供其他对象使用。它的好处是开发人员工作量较少，无需担心内存泄漏，4 但这对 CPU 来说肯定是更多的工作。

接下来的示例展示了一种通过引用计数将垃圾回收构建到类设计中的方法。引用计数是资源共享的一个例子。与依赖垃圾回收器来管理堆相比，它在开发人员和 CPU 时间方面被认为要高效得多。

每个对象都会跟踪其活动引用。创建对象时，其引用计数器设置为 1。每次对象被新引用时，引用计数器递增。每次失去一个引用时，引用计数器递减。当引用计数变为 0 时，共享对象可以被释放。

* 实际上，Java 开发人员确实会担心，并且经常尝试多种技巧来创建更少的堆对象。他们也有方法强制垃圾回收器更频繁地运行（当然，会消耗更多 CPU 周期）。

**注意**
如果对象即将被更改（例如，调用非 const 成员函数），且其引用计数大于 1，则必须先将其分离，以便不再共享。

隐式共享类通过引用计数工作，以防止意外删除共享托管对象。使用此类的客户端无需关心引用计数或内存指针。
QString、QVariant 和 QStringList 均以这种方式实现，这意味着按值传递和返回这些类型非常快。如果需要在函数内更改对象，应按引用传递，而非按指针传递。
按 const 引用传递仍然稍快一些，这使 C++ 能够完全优化掉复制操作。使用 const 引用时，函数无法对引用进行更改，且不会发生自动转换。

### 享元模式

为了避免存储同一对象的多个副本，在许多情况下可以使用轻量级包装器代替实际对象。包装器类持有指向共享数据的指针，而不是维护数据的副本。以这种方式工作的类实现了享元模式，有时也称为桥接模式或私有实现模式。

在检查 Qt 源代码时，您无疑会注意到 file_p.cpp 和 file_p.h 文件，它们包含大多数 Qt 类的实现细节。在更改类的实现时，此模式有助于确保源代码和二进制兼容性。此外，它还用于实现隐式共享，其中数据在多个实现之间共享。

桥接模式提供的灵活性是有代价的：代码更复杂（需要管理两倍的类数量），并且必须实现一个与原始类具有相同接口的包装器。

要创建自己的隐式共享享元，可以编写自己的引用计数代码，或复用两个 Qt 类：QSharedData 和 QSharedDataPointer。
QSharedData 提供一个公共 QAtomicInt ref 成员，用于引用计数。QAtomicInt 提供 deref() 操作，QSharedDataPointer 使用该操作来递减并测试，以确定是否可以安全删除共享数据。QSharedDataPointer 根据其共享数据是被复制还是被分离来更新引用计数。





下一个示例（如图 11.4 所示）以一个相对平凡、非共享的 MyString 类开始，该类使用 char 的动态数组实现字符串，如示例 11.15 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_403_0.png)

### 图 11.4 QSharedData 私有实现示例

### 示例 11.15 src/myshareddata/mystring.h

```
#ifndef MYSTRING_H
#define MYSTRING_H
#include <iostream>
class MyString {
public:
MyString( const MyString& str );
MyString& operator=( const MyString& a );
MyString();
MyString( const char* cptr );
explicit MyString( int size );
virtual ~MyString();
friend std::ostream& operator<<( std::ostream& os, const MyString& s );
int length() const;
MyString& operator+= ( const MyString& other );
friend MyString operator+( const MyString&, const MyString& );
protected:
int m_len;
char* m_buffer;
void copy( const char* cptr );
};
#endif // MYSTRING_H
```

1 指向动态数组起始位置的指针

示例 11.16 通过添加引用计数功能扩展了 MyString 类。这是私有实现类。

### 示例 11.16 src/mystring/shareddata/stringdata.h

```
[ ... ]
class StringData : public QSharedData, public MyString {
public:
    friend class SString;
    StringData() {}
    StringData(const char* d) : MyString(d) {}
    explicit StringData(int len) : MyString(len) {}
    StringData(const StringData& other)
        : QSharedData(other), MyString(other) {}
};

[ ... ]
```

隐式共享的 SString（如示例 11.17 所示）是使用 QSharedDataPointer 实现写时复制的类示例。

### 示例 11.17 src/mystring/shareddata/sstring.h

```
[ ... ]
class SString {
public:
    SString();
    explicit SString(int len);
    SString(const char* ptr);
    SString& operator+=(const SString& other);
    int length() const;
    int refcount() const { return m_d->ref; }
    friend SString operator+(SString, SString);
    friend std::ostream& operator<< (std::ostream&, const SString&);

[ ... ]

private:
    // Private Implementation Pattern
    QSharedDataPointer<StringData> m_d;
};

[ ... ]
```

SString 的公共方法委托给 StringData。每当以非 const 方式解引用 m_d 时，实际共享数据会自动复制。示例 11.18 演示了当修改其中一个共享享元时，refcount() 会减少。

```
EXAMPLE 11.18 src/mystring/shareddata/sharedmain.cpp

#include <iostream>
#include "string.h"
using namespace std;

void passByValue(SString v) {
    cout << v << v.refcount() << endl;
    v = "somethingelse";
    cout << v << v.refcount() << endl;
}

int main (int argc, char* argv[]) {
    SString s = "Hello";
    passByValue(s);
    cout << s << s.refcount() << endl;
}
```

```
1 refcount=2
2 refcount=1
3 refcount=1
```

QExplicitlySharedDataPointer 与 QSharedDataPointer 相同，但每次需要复制时，都必须显式地在 QSharedData 上调用 detach()。

大多数 Qt 类实现了享元模式，无论是为了隐式共享还是其他原因。只有在副本被实际修改时，收集的对象才会被克隆并从原始容器中分离。这时才会产生时间/内存开销。

## 11.6 练习：泛型

本练习要求你设计用于跟踪符号之间关系的数据结构。我们的关系是符号集 s 上的一个布尔运算符 frop，它具有两个属性：

- 1. 自反性——对于 s 中的任何符号 s，s frop s 始终为真。
- 2. 对称性——对于 s 中的任何符号 s 和 t，如果 s frop t 为真，则 t frop s 也为真。

frop 类似于社交网站上人与人之间的布尔运算符 is-friends-with。is-friends-with 不具有传递性；你不会自动成为所有朋友的朋友的朋友。5

在此问题中，你需要构建一个用于存储符号之间关系的数据结构。每个符号都是任意的字母数字字符串。该数据结构应使用一个或多个 QSet、QMap 或 QMultiMap。

- 1. 编写一个程序，反复提示用户输入关系或命令，并跟踪其看到的所有符号对之间的关系。界面应相当简单：用户输入一个字符串，由分发函数 processLine() 解析和处理。换句话说，processLine() 应期望以下形式的字符串：

  - a. 在两个字符串之间添加 frop：string1=string2

  - b. 列出 string1 的朋友：string1（行中没有 = 符号）

- 2. 添加另一个函数 takeback(int n)，其中 n 指第 n 个断言。如果第 n 个断言添加了一个 frop，则该函数应“撤销”该断言，确保保持关系完整性。之后，显示涉及的两个符号（string1 和 string2）的更新后的朋友列表。

让 processLine() 函数扫描形式为“takeback n”的消息，并相应地调用 takeback() 函数。

## 11.7 复习问题

- 1. 解释模板参数和函数参数之间的一个重要区别。

- 2. 实例化模板函数是什么意思？描述一种实现此目的的方法。

- 3. 通常，你需要将模板定义放在头文件中。为什么？

- 4. 有些编译器支持 export。它是用来做什么的？

> 传递性是布尔运算符的第三个属性，我们不假设其存在——对于 S 中的任何符号 s、t 和 u，如果 s op t 和 t op u 都为真，则 s op u 也为真。如果布尔运算符 op 具有自反性、对称性和传递性，则它是等价关系。

- 5. Qt 的容器类用于收集值类型。在值集合中，哪些事物不适合按值存储？

- 6. 哪些容器提供从键到值的映射？列出并描述至少两个，并说明它们之间的区别。

- 7. 容器“管理”其堆对象是什么意思？指向堆对象的指针容器如何成为“托管容器”？

- 8. 至少举出三个实现享元模式的 Qt 类示例。

- 9. 定义类模板时，代码应如何在头文件（.h）和实现文件（.cpp）之间分配？解释你的答案。

# 元对象、属性和反射编程

本章介绍了反射的概念，即对象对其自身成员的自我检查。使用反射编程，你可以编写适用于结构各异的类的通用操作。使用 `QVariant`（一种通用值容器），你可以以统一的方式操作内置类型和其他常见类型。

## 12.1 QMetaObject——元对象模式

一个 **元对象** 是描述另一个对象结构的对象。¹

**元对象模式**

QMetaObject 是 Qt 对元对象模式的实现。它提供关于 QObject 的属性和方法的信息。元对象模式有时也称为 **反射模式**。

¹ Meta 是拉丁语词根，意为 *关于*，此处按其字面定义使用。

带有 MetaObject 的类支持反射。这是许多面向对象语言中具有的特性。C++ 中不存在此特性，但 Qt 的 MetaObject 编译器 moc 会为特别配置的 QObjects 生成支持此特性的代码。

只要满足某些条件，moc 就会为每个派生自 QObject 的类生成一个 QMetaObject，类似于我们为 Customer 和 Address 所拥有的那些，如图 12.1 所示。QObject 有一个成员函数，返回指向对象 QMetaObject 的指针。该函数的原型是

```
QMetaObject* QObject::metaObject() const [virtual]
```

![](img/12fdd2321a174fc4308428425c32fe0d_409_0.png)

### 图 12.1 元对象

每个类必须定义在头文件中，列在项目文件的 HEADERS 中，并且其类定义中必须包含 Q_OBJECT 宏。

你可以使用 `QMetaObject` 的这些方法来获取关于 `QObject` 的信息：

- `className()`，以 `const char*` 形式返回类名
- `superClass()`，如果存在基类，则返回指向基类 `QMetaObject` 的指针（如果不存在，则返回 0）
- `methodCount()`，返回类的成员函数数量
- 本章讨论的其他几个有用函数

信号和槽机制也依赖于 `QMetaObject`。图 12.1 显示了 Qt 基类、派生的 `QObject`s 以及为它们生成的 moc 元类之间的继承关系。

通过使用 `QMetaObject` 和 `QMetaProperty`，你可以编写足够通用的代码来处理所有自描述类。

## 12.2 类型识别和 `qobject_cast`

RTTI（运行时类型识别）顾名思义，是一种在运行时确定对象实际类型的系统，而你可能只有指向该对象的基类指针。

除了 C++ 的 RTTI 运算符 `dynamic_cast` 和 `typeid`（第 19.10 节）之外，Qt 还提供了两种运行时类型识别机制。

- `qobject_cast`
- `QObject::inherits()`

`qobject_cast` 是一种 ANSI 风格的类型转换运算符（第 19.8 节）。ANSI 类型转换很像模板函数：

```
DestType* qobject_cast<DestType*> ( QObject* qoptr )
```

一个 **类型转换** 运算符将表达式从一种类型转换为另一种类型，遵循类型和语言施加的某些规则和限制。与其他转换运算符一样，`qobject_cast` 将目标类型作为模板参数。它返回指向同一对象的 `DestType` 指针。如果在运行时，实际指针类型无法转换为 `DestType*`，则转换失败，返回的值为 `NULL`。





正如签名所示，qobject_cast 仅限于类型为 ObjectType* 的参数，其中 ObjectType 派生自 QObject，且该类已被 moc 完全处理（这要求其类定义中包含 Q_OBJECT 宏）。

qobject_cast 实际上是一个向下转型运算符，类似于 dynamic_cast。它允许你将指针和引用从更通用的类型转换为更具体的类型。你可能会发现，qobject_cast 的速度比 dynamic_cast 快 5 到 10 倍，具体取决于你使用的编译器。

在持有派生类对象的基类指针的情况下，向下转型使得可以调用基类接口中不存在的派生类方法。

qobject_cast 的常见应用场景是 QAbstractItemDelegate 的具体实现中，例如示例 12.1。大多数虚函数都以 QWidget* 作为参数，因此你可以进行动态类型检查，以确定它是哪种小部件。

### EXAMPLE 12.1 src/modelview/playlists/stardelegate.cpp

```
[ ...

void StarDelegate::
setEditorData(QWidget* editor,
              const QModelIndex& index) const {
    QVariant val = index.data(Qt::EditRole);
    StarEditor* starEditor = qobject_cast<StarEditor*>(editor); 1
    if (starEditor != 0) {                2
        StarRating sr = qVariantValue<StarRating>(val);
        starEditor->setStarRating(sr);
        return;
    }

    TimeDisplay* timeDisplay = qobject_cast<TimeDisplay*>(editor); 3
    if (timeDisplay != 0) {
        QTime t = val.toTime();
        timeDisplay->setTime(t);
        return;
    }

    SUPER::setEditorData(editor, index); 4
    return;
}
```

- 1 动态类型检查。
- 2 从 QVariant 中提取用户类型值。
- 3 动态类型检查。
- 4 让基类处理其他类型。

> **注意**
> `qobject_cast` 的实现不使用 C++ 运行时类型信息（RTTI）。该运算符的代码由元对象编译器（moc）生成。

> **注意**
> 要使 `qobject_cast` 对非 QObject 基类起作用，你需要在类定义中 `Q_OBJECT` 宏之后，将每个基类放在一行 `Q_INTERFACES (BaseClass1 BaseClass2)` 中。

QObject 还提供一个已弃用的、Java 风格的类型检查函数 `inherits()`。与 `qobject_cast` 不同，`inherits()` 接受一个 `char*` 类型名称，而不是类型表达式。此操作比 `qobject_cast` 慢，因为它需要额外的哈希表查找，但如果你需要输入驱动的类型检查，它可能很有用。示例 12.2 展示了一些使用 `inherits()` 的客户端代码。

### EXAMPLE 12.2 src/qtrtti/qtrtti.cpp

```
[ . . . ]

// QWidget* w = &s;
if (w->inherits("QAbstractSlider")) cout << "Yes, it is ";
else cout << "No, it is not ";
cout << "a QAbstractSlider" << endl;
if (w->inherits("QListView")) cout << "Yes, it is ";
else cout << "No, it is not ";
cout << "a QListView" << endl;

return 0;
}
```

- 1 指向某个小部件的指针

## 12.3 Q_PROPERTY 宏—描述 QObject 属性

属性机制为你提供了访问数据成员的多种方式：

- 直接，通过经典的 getter/setter（更快、更高效）
- 间接，通过 QObject/QMetaObject 接口（能够实现更可复用的代码）

你可以通过省略写入函数（WRITE）来指定某些属性的只读访问。此外，你可以提供一个通知信号（NOTIFY），在属性更改时发射。

在示例 12.3 中，我们有一个客户类，为每个数据成员定义了一个 Qt 属性。属性的可能类型是 QVariant::Type 中列出的那些类型，再加上使用 Q_DECLARE_METATYPE 添加的用户类型（参见第 12.6 节）。我们采用了常见的做法，即以对应的成员名称作为每个与数据成员对应的属性的名称。对于成员 m_DataItem，我们将相应的属性命名为 dataItem。

### EXAMPLE 12.3 src/properties/customer-props.h

```
[ ... ... ]
class Customer : public QObject {
    Q_OBJECT
    1

    /* Each property declaration has the following syntax:
    Q_PROPERTY( type name READ getFunction [WRITE setFunction]
    [RESET resetFunction] [NOTIFY notifySignal] [DESIGNABLE bool]
    [SCRIPTABLE bool] [STORED bool] )
    */
    Q_PROPERTY( QString id READ id WRITE setId NOTIFY valueChanged );
    Q_PROPERTY( QString name READ getName WRITE setName
    NOTIFY valueChanged );
    Q_PROPERTY( QString address READ getAddress WRITE setAddress
    NOTIFY addressChanged );
    Q_PROPERTY( QString phone READ getPhone WRITE setPhone
    NOTIFY phoneChanged );
    Q_PROPERTY( QDate dateEstablished READ getDateEstablished );
    Q_PROPERTY( CustomerType type READ getType WRITE setType
    NOTIFY valueChanged );
    2
public:
    enum CustomerType
    (
        Corporate, Individual, Educational, Government
    );
    Q_ENUMS( CustomerType );

    explicit Customer(const QString name = QString(),
                      QObject* parent = 0);

    QString getId() const {
        return m_id;
    }

[ . . . ]
    // Overloaded, so we can set the type two different ways:
    // void setType(CustomerType newType);
    void setType(QString newType);

signals:
    void addressChanged(QString newAddress);
    void phoneChanged(QString newPhone);
    void typeChanged(CustomerType type);
    void valueChanged(QString propertyName,
                      QVariant newValue, QVariant oldValue = QVariant());

private:
    QString m_id, m_name, m_address, m_phone;
    QDate   m_date;
    CustomerType m_type;
};
[ . . . ]
```

- 1 moc 预处理类所需的宏。
- 2 只读属性
- 3 枚举类型定义必须与 Q_ENUMS 宏位于同一类定义中。
- 4 用于生成字符串到枚举转换函数的特殊宏；必须位于同一类中。
- 5 声明为 explicit，因为我们不希望从 QString 到 Customer 发生意外转换。

请注意，在类 Customer 的 public 部分定义了枚举 CustomerType。就在该定义上方，Q_ENUMS 宏告诉 moc 为 QMetaProperty 中的此属性生成一些函数，以帮助对枚举值进行字符串转换。

示例 12.4 中定义的 setter 和 getter 按照常规方式实现。

### EXAMPLE 12.4 src/properties/customer-props.cpp

```
[ . . . ]
Customer::Customer(const QString name, QObject* parent)
:QObject(parent) {
    setObjectName(name);
}

void Customer::setId(const QString &newId) {
    if (newId != m_id) {
        QString oldId = m_id;
        m_id = newId;
        emit valueChanged("id", newId, oldId);
    }
}

[ . . . ]
void Customer::setType(CustomerType theType) {
    if (m_type != theType) {
        CustomerType oldType = m_type;
        m_type = theType;
        emit valueChanged("type", theType, oldType);
    }
}

/* Method for setting enum values from Strings. \*/
void Customer::setType(QString newType) {
    static const QMetaObject* meta = metaObject();
    static int propindex = meta->indexOfProperty("type");
    static const QMetaProperty mp = meta->property(propindex);

    QMetaEnum mnum = mp.enumerator();
    const char* ntyp = newType.toAscii().data();
    CustomerType theType =
        static_cast<CustomerType>(mnum.keyToValue(ntyp));

    if (theType != m_type) {
        CustomerType oldType = m_type;
        m_type = theType;
        emit valueChanged("type", theType, oldType);
    }
}

QString Customer::getTypeString() const {
    return property("type").toString();
}
[ . . . ]
```

- 1. 接受字符串作为参数的重载版本。如果未知，则将值设置为 -1。
- 2. 因为它们是静态局部变量，初始化只发生一次。
- 3. 这段代码每次都会执行。
- 4. 始终检查是否需要 valueChanged 信号。

重载函数 setType(QString) 的实现利用了 QMetaProperty 的 Q_ENUMS 宏，将 QString 转换为适当的枚举值。要为枚举获取正确的 QMetaProperty 对象，你首先需要获取 QMetaObject，并调用 indexOfProperty() 和 property() 来查找它。QMetaProperty 具有一个名为 enumerator() 的函数，它返回一个可用于将字符串转换为枚举的对象。如果给定的 QString 参数与任何枚举值都不匹配，则 keyToValue() 函数返回 -1。

> **静态局部变量**
>
> 请注意，我们已将三个局部（块作用域）变量——meta、propindex 和 mp——声明为 static。静态局部变量仅初始化一次，这正是我们的意图；对该函数的重复调用将使用同一个 QMetaProperty 对象来执行转换。以这种方式在函数中使用静态局部变量，可以大大提高该函数的运行时性能。

## 12.4 QVariant 类：访问属性

要检索任何属性的值，请调用此方法：

```
QVariant QObject::property(QString propertyName);
```

当然，这取决于创建对象的开销有多大，以及函数被调用的频率。





QVariant 是所有基本类型和所有允许的 Q_PROPERTY 类型的联合体包装器。你可以创建一个 QVariant 作为另一个类型值的包装器。QVariant 会记住其类型，并具有获取和设置其值的成员函数。QVariant 具有用于数据转换和有效性检查的丰富接口。特别是，有一个 toString() 函数，可为许多支持的类型返回 QString 表示形式。该类大大简化了属性接口。

示例 12.5 展示了如何通过直接的 getter 和 setter，或通过间接的 property() 和 setProperty() 方法来获取和设置相同的属性值。

## 示例 12.5 src/properties/testcustomerprops.cpp

```
[ . . . . . . ]

#include "customer-props.h"
void TestCustomerProps::test() {
    Customer cust;
    cust.setObjectName("Customer");        1
    cust.setName("Falafel Pita");          2
    cust.setAddress("41 Temple Street; Boston, MA; 02114");
    cust.setPhone("617-555-1212");
    cust.setType("Government");            3
    QCOMPARE(cust.getType(), Customer::Government); 4
    QString originalid = "834";            5
    cust.setId(originalid);
    QVariant v = cust.property("id");      6
    QString str = v.toString();
    QCOMPARE(originalid, str);
    QDate date(2003, 7, 15);
    cust.setProperty("dateEstablished", QVariant(date)); 7
    QDate anotherDate = cust.getDateEstablished();      8
    QEXPECT_FAIL("", "These are different dates", Continue);
    QCOMPARE(date, anotherDate);
    cust.setId(QString("anotherId"));
    qDebug() << objToString(cust);
    cust.setType(Customer::Educational);
    qDebug() << " Educational" << cust.getType();
    cust.setType("BogusType");
}
qDebug() << " Bogus= " << cust.getType();
return;
}

QTEST_MAIN(TestCustomerProps)
```

*在 C 和 C++ 中，联合体是一种结构体，可以声明两个或多个备选数据成员，这些成员分配在同一地址。这意味着联合体只会占用足够容纳所声明的最大数据成员的内存。实例化时，联合体只能为所声明的成员之一存储一个值。

*有关更多详细信息，请参见 QVariant::canConvert()。

- QObject 函数调用。
- 设置一些简单属性。
- 将枚举属性设置为字符串。
- 与枚举值进行比较。
- 设置字符串属性。
- 通过 QObject 基类方法将其作为 QVariant 获取。
- 设置日期属性，封装在 QVariant 中。
- 日期通过类型特定的 getter 返回。

示例 12.6 显示了一个反射式 objToString() 方法，它适用于任何定义了 Qt 属性的类。它通过以类似于 java.lang.reflect 接口的方式迭代索引的 property() 值来工作。只有可以转换为 QVariant::String 的变体类型才会被打印。

## 示例 12.6 src/properties/testcustomerprops.cpp

```
< . . . >
QString objToString(const QObject* obj) {
    QStringList result;
    const QMetaObject* meta = obj->metaObject();
    result += QString("class %1 : public %2 (")
        .arg(meta->className())
        .arg(meta->superClass()->className());
    for (int i = 0; i < meta->propertyCount(); ++i) {
        const QMetaProperty qmp = meta->property(i);
        QVariant value = obj->property(qmp.name());
        if (value.canConvert(QVariant::String)) {
            result += QString(" %1 %2 = %3,")
                .arg(qmp.typeName())
                .arg(qmp.name())
                .arg(value.toString());
        }
    }
    result += ");";
    return result.join("\n");
}
```

- 通过 QMetaObject 对对象进行内省。
- 每个属性都有一个 QMetaProperty。

要构建此程序，项目文件必须包含以下行

```
CONFIG += qtestlib
```

该程序以 C++ 风格格式输出对象的状态：

## 示例 12.7 src/properties/output.txt

```
************ Start testing of TestCustomerProps ************
Config: Using QTest library 4.6.2, Qt 4.6.2
PASS : TestCustomerProps::initTestCase()
PASS : TestCustomerProps::initTestCase()
QDEBUG : TestCustomerProps::test() "Class CustProps : public QObject {
QString objectName = Customer;
QString id = anotherId;
QString name = Falafel Pita;
QString address = 41 Temple Street; Boston, MA; 02114;
QString phone = 617-555-1212;
QDate dateEstablished = 2003-07-15;
CustomerType type = 3
};"
QDEBUG : TestCustomerProps::test() Educational= 2
QDEBUG : TestCustomerProps::test() Bogus= -1
PASS : TestCustomerProps::test()
PASS : TestCustomerProps::cleanupTestCase()
Totals: 3 passed, 0 failed, 0 skipped
************ Finished testing of TestCustomerProps ************
```

## 12.5 动态属性

可以在 QObject 中加载和存储属性，而无需使用 Q_PROPERTY 在类中定义它们。

到目前为止，我们一直专门处理使用 Q_PROPERTY 宏定义的属性。这些属性为该类的 QMetaObject 所知，并定义了 QMetaProperty。同一类的所有对象共享相同的 metaObject，因此具有相同的元属性集。

**动态属性，** 另一方面，是在运行时获取的，并且特定于获取它们的对象。换句话说，同一类的两个对象具有相同的元属性列表，但它们可以具有不同的动态属性列表。在示例 12.8 中，我们定义了一个带有单个 `Q_PROPERTY` 的类，我们将其命名为 `someString`。

## 示例 12.8 src/properties/dynamic/dynoprops.h

```
[ ... ]
class DynoProps : public QObject {
    Q_OBJECT
    Q_PROPERTY(QString someString READ someString WRITE setSomeString);
public:
    friend QDataStream& operator<<(QDataStream& os, const DynoProps& dp);
    friend QDataStream& operator>>(QDataStream& is, DynoProps& dp);
    QString someString() { return m_someString; }
    void setSomeString(QString ss) { m_someString = ss; }
    QVariant propsInventory();
private:
    QString m_someString;
};
[ ... ]
```

在示例 12.9 中，`propsInventory()` 的实现展示了一种显示固定属性和动态属性的方法。固定属性的列表来自 `QMetaObject`。你可以使用 `QMetaProperty::read()` 或 `QObject::property()` 访问属性值。`propertyCount()` 函数为遍历 `QMetaProperty` 列表设置了限制。动态属性 *不* 为 `QMetaObject` 所知。相反，你必须使用 `QObject` 方法。你可以遍历 `QObject::dynamicPropertyNames()` 返回的 `QList` 以获取名称列表，并使用 `QObject::property()` 获取值。

## 示例 12.9 src/properties/dynamic/dynoprops.cpp

```
[ ... ]
QVariant DynoProps::propsInventory() {
    static const QMetaObject* meta = metaObject();
    QStringList res;
    res << "Fixed Properties:";
    QString propdata;
    for(int i = 0; i < meta->propertyCount(); ++i) {
        res << QString("%1\t%2").arg(QString(meta->property(i).name()))
            .arg(meta->property(i).read(this).toString());
    }

    res << "Dynamic Properties:";
    foreach (QByteArray dpname, dynamicPropertyNames()) {
        res << QString("%1=%2").arg(QString(dpname))
            .arg(property(dpname).toString());
    }

    return res.join("\n");
}
```

1 此处也可以使用 property(propName)。

除了访问它们略显笨拙之外，动态属性的使用方式与固定属性大致相同；例如，它们可以被序列化。示例 12.10 显示了两个序列化运算符的实现。我们采用了与 propsInventory() 函数中使用的类似的序列化技术。

## 示例 12.10 src/properties/dynamic/dynoprops.cpp

```
[ ... ... ]
QDataStream& operator<< (QDataStream& os, const DynoProps& dp) {
    static const QMetaObject* meta = dp.metaObject();
    for(int i = 0; i < meta->propertyCount(); ++i) {
        const char* name = meta->property(i).name();
        os << QString::fromLocal8Bit(name)
           << dp.property(name);
    }

    qint32 N(dp.dynamicPropertyNames().count());
    os << N;
    foreach (QByteArray propname, dp.dynamicPropertyNames()) {
        os << QString::fromLocal8Bit(propname) << dp.property(propname);
    }
    return os;
}

QDataStream& operator>> (QDataStream& is, DynoProps& dp) {
    static const QMetaObject* meta = dp.metaObject();
    QVariant propname;
    QVariant propv;
    int propcount(meta->propertyCount());
    for(int i = 0; i < propcount; ++i) {
        is >> propname;
```





```
is >> propqv;
        dp.setProperty(propname.toLocal8Bit(), propqv);
    }
    qint32 dpcount;
    is >> dpcount;
    for(int i = 0; i < dpcount; ++i) {
        is >> propname;
        is >> propqv;
        dp.setProperty(propname.toLocal8Bit(), propqv);
    }
    return is;
```

- 1. 将 char* 序列化为 QString
- 2. 序列化 int
- 3. 使用反向 QString 转换反序列化 char*

用于演示动态属性用法的客户端代码如示例 12.11 所示。

## 示例 12.11 src/properties/dynamic/dynoprops-client.cpp

```cpp
#include <QtCore>
#include "dynoprops.h"

int main() {
    QTextStream cout(stdout);
    DynoProps d1, d2;
    d1.setObjectName("d1");
    d2.setObjectName("d2");
    d1.setSomeString("Washington");
    d1.setProperty("AcquiredProp", "StringValue");
    d2.setProperty("IntProp", 42);
    d2.setProperty("RealProp", 3.14159);
    d2.setProperty("DateProp", QDate(2012, 01, 04));
    cout << d1.propsInventory() << endl;
    cout << d2.propsInventory() << endl;
    cout << "\nNow we save both objects to a file, close the file,\n"
         "reopen the file, read the data from the file, and use it\n"
         "to create new DynoProps objects.\n" << endl;
    QFile file("file.dat");
    file.open(QIODevice::WriteOnly);
    QDataStream out(&file);
    out << d1 << d2;
    file.close();
    DynoProps nd1, nd2;
    file.open(QIODevice::ReadOnly);
    QDataStream in(&file);
    in >> nd1 >> nd2;
    file.close();
    cout << "Here are the property inventories for the new objects.\n";
    cout << nd1.propsInventory() << endl;
    cout << nd2.propsInventory() << endl;
}
```

示例 12.12 显示了程序的输出。

## 示例 12.12 src/properties/dynamic/output.txt

```
Fixed Properties:
objectName d1
someString Washington
Dynamic Properties:
AcquiredProp StringValue
Fixed Properties:
objectName d2
someString
Dynamic Properties:
intProp 42
realProp 3.14159
dateProp 2012-01-04
```

现在我们将两个对象保存到文件，关闭文件，重新打开文件，从文件读取数据，并使用它来创建新的 DynoProps 对象。

以下是新对象的属性清单。

## 12.6 元类型、声明和注册

QMetaType 是一个用于处理值类型的辅助类。对于 60 多种内置类型，QMetaType 将类型名称与类型 ID 关联，从而能够在运行时动态地进行构造和销毁。有一个名为 QMetaType::Type 的公共枚举，包含所有与 QVariant 兼容的类型的值。QMetaType::Type 中的枚举值与 QVariant::Type 中的值一致。

我们通过使用 Q_ENUMS 宏将自定义枚举类型添加到了 QVariant 系统中。也可以使用宏 Q_DECLARE_METATYPE(MyType) 将我们自己的值类型添加到 QMetaType 列表中。如果 MyType 具有公共默认构造函数、拷贝构造函数和公共析构函数，则 Q_DECLARE_METATYPE 宏使其可以作为 QVariant 中的自定义类型使用。

在示例 12.13 中，我们将一个新的值类型 Fraction 引入到包含其定义的程序的已知元类型中。我们不需要显式定义默认构造函数和拷贝构造函数或析构函数，因为编译器生成的（执行成员逐个复制或赋值）正好是我们需要的。将宏放在头文件中类定义下方是标准做法。

## 示例 12.13 src/metatype/fraction.h

```cpp
[ ... ]
class Fraction : public QPair<qint32, qint32> {
public:
    Fraction(qint32 n = 0, qint32 d = 1) : QPair<qint32,qint32>(n,d)
    {
    }
};

Q_DECLARE_METATYPE(Fraction);
[ ... ]
```

### 12.6.1 qRegisterMetaType()

已注册的元类型必须已经使用 Q_DECLARE_METATYPE 声明。模板函数 qRegisterMetaType<T>() 注册类型 T 并返回 QMetaType 使用的内部 ID。该函数有一个重载版本 qRegisterMetaType<T>(const char* name)，可让你将 name 注册为类型 T 的名称。对该函数的调用必须在主程序早期进行，在任何尝试以动态方式使用已注册类型之前。

声明元类型后，可以将值存储在 QVariant 中。示例 12.14 展示了如何从 QVariant 存储和获取已声明的元类型值。

## 示例 12.14 src/metatype/metatype.cpp

```cpp
[ ... ]
int main (int argc, char* argv[]) {
    QApplication app(argc, argv);
    qRegisterMetaType<Fraction>("Fraction");
    Fraction twoThirds (2,3);
    QVariant var;
    var.setValue(twoThirds);
    Q_ASSERT (var.value<Fraction>() == twoThirds);

    Fraction oneHalf (1,2);
    Fraction threeQuarters (3,4);

    qDebug() << "QList<Fraction> to QVariant and back. ";

    QList<Fraction> fractions;
    fractions << oneHalf << twoThirds << threeQuarters;
    QFile binaryTestFile("testMetaType.bin");
    binaryTestFile.open(QIODevice::WriteOnly);
    QDataStream out (QIODevice::WriteOnly);
    out << fractions;
    binaryTestFile.close();

    binaryTestFile.open(QIODevice::ReadOnly);
    QDataStream din(binaryTestFile);
    QList<Fraction> frac;
    din >> frac;
    binaryTestFile.close();
    Q_ASSERT(fractions == frac);
    createTest();
    qDebug() << "If this output appears, all tests passed.";
}
```

已注册类型的值可以通过 `QMetaType::construct()` 动态构造，如示例 12.15 所示。

## 示例 12.15 src/metatype/metatype.cpp

```cpp
[ . . . ]

void createTest() {
    static int fracType = QMetaType::type("Fraction");
    void* vp = QMetaType::construct(fracType);
    Fraction* fp = reinterpret_cast<Fraction*>(vp);
    fp->first = 1;
    fp->second = 2;
    Q_ASSERT(*fp == Fraction(1,2));
}
```

1 注：这是本书中第一次使用 reinterpret_cast！

`QMetaType::construct()` 返回一个 `void` 指针，因此我们使用 `reinterpret_cast` 将其转换为 `Fraction` 指针。

## 12.7 invokeMethod()

Qt 将信号连接到槽的功能需要一种机制，以按名称以类型安全的方式间接调用槽。调用槽时，实际是通过 `invokeMethod()` 完成的。示例 12.16 展示了它如何接受方法名的字符串。除了槽之外，标记为 `Q_INVOKABLE` 的常规方法也可以以这种方式间接调用。

## 示例 12.16 src/reflection/invokemethod/autosaver.cpp

```cpp
void AutoSaver::saveIfNecessary() {
    if (!QMetaObject::invokeMethod(parent(), "save")) {
        qWarning() << "AutoSaver: error invoking save" << parent();
    }
}
```

与 `QObject::connect()` 类似，`invokeMethod()` 接受一个可选参数，即 `Qt::ConnectionType`，它使你可以决定是希望同步还是异步调用。默认值 `Qt::AutoConnection` 在发送方和接收方位于同一线程时同步执行槽。

要通过 invokeMethod() 向函数传递类型化参数，可以使用示例 12.17 中的 Q_ARG 宏创建值，它返回一个 QGenericArgument，封装单个参数的类型和值信息。

## 示例 12.17 src/reflection/invokemethod/arguments.cpp

```cpp
QByteArray buffer= ... ;
const bool b = QMetaObject::invokeMethod(m_thread, "calculateSpectrum",
Qt::AutoConnection,
Q_ARG(QByteArray, buffer),
Q_ARG(int, format.frequency()),
Q_ARG(int, bytesPerSample));
```

## 12.8 练习：反射

- 1. 编写一个程序，创建以下类的实例——QSpinBox、QProcess、QTimer——并向用户显示属性列表（以及值，对于那些可以转换为 QString 的属性），加上所有方法名称的列表。
- 2. 重写之前的 GUI 应用程序，使用 invokeMethod() 从 main() 显示初始小部件，而不是使用直接调用。

## 12.9 复习问题

- 1. 你可以从 QMetaObject 获取哪些类型的信息？
- 2. 使用哪些 Qt 类来进行数据反射？解释原因。
- 3. 每个 QObject 派生类的 QMetaObject 代码是如何生成的？
- 4. 什么是向下转型（downcast）？在什么情况下会使用它们？
- 5. 什么是 RTTI（运行时类型信息）？Qt 如何提供 RTTI？
- 6. 讨论 dynamic_cast 和 qobject_cast 运算符之间的区别。
- 7. 什么是 QVariant？你可能会如何使用它？
- 8. 与直接使用 getter 和 setter 相比，使用 property() 和 setProperty() 有什么优势？





- 9. `property()` 函数返回什么？如何获取实际存储的值？

- 10. 解释如何在运行时向 `QObject` 添加新属性。

- 11. 解释如何序列化动态属性。

# 模型与视图

模型-视图设计框架提供了工具和技术，用于分离底层数据类（模型）与向用户展示 GUI 的类（视图）。模型通常组织数据，数据可以是表格形式或层级形式。在本章中，我们将展示如何使用 Qt 中的模型类来表示多种不同类型的数据。

在之前的几个示例中，您看到了试图在表示数据的模型类和呈现用户界面的视图代码之间保持清晰分离的代码。强制执行这种分离有几个重要原因。

首先，将模型与视图分离可以降低各自的复杂性。模型代码和视图代码有完全不同的维护需求——变更由完全不同的因素驱动——因此当两者保持分离时，维护起来要容易得多。此外，模型与视图的分离使得可以维护同一数据的多个不同但一致的视图。可与设计良好的模型一起复用的复杂视图类的数量不断增长。

大多数 GUI 工具包提供列表、表格和树视图类，但要求开发者将数据存储在其中。Qt 具有从相应视图类派生的小部件类，如图 13.1 所示。对于未使用过模型-视图框架的开发者，这些小部件类可能比其视图对应类更容易学习。然而，将数据存储在这些小部件中会导致用户界面与数据底层结构之间产生强依赖。这种依赖使得难以将小部件复用到其他类型的数据中，或在其他应用程序中复用它们。它也使得难以维护同一数据的多个一致视图。因此，易用性和便利性（尤其是在 Qt Designer 中）的代价是灵活性和可复用性的下降。

![](img/12fdd2321a174fc4308428425c32fe0d_430_0.png)

图 13.1 小部件和视图

## 13.1 模型-视图-控制器 (MVC)

> MVC：一种经典设计模式
>
> 四人组 [Gamma95] 对 MVC 提供了简洁而精确的描述：
> MVC 包含三种对象。模型是应用程序对象，视图是其屏幕呈现，控制器定义了用户界面对用户输入的反应方式。在 MVC 出现之前，用户界面设计倾向于将这些对象合并在一起。MVC 将它们解耦，以提高灵活性和可复用性。

控制器代码管理事件、模型和视图之间的交互。工厂方法、委托以及一般的创建和销毁代码通常属于控制器的范畴。在 Qt 框架中，控制器机制的大部分可以在委托中找到。委托控制视图中单个项目的渲染和编辑。视图提供默认委托，对于大多数用途已经足够，但如果需要，您可以通过从 QAbstractItemModel 派生自定义模型来改进默认委托渲染项目的方式。

### 数据与角色

获取和设置数据时，有一个可选的 `role` 参数，可让您指定来自 `Qt::ItemDataRole` 的特定 `roles` 的值，视图在需要从模型获取数据时会使用这些值。某些角色指定通用数据值，例如 `Qt::DisplayRole`（默认值）、`Qt::EditRole`（适合编辑的 `QVariant` 中的数据）或 `Qt::ToolTipRole`（显示在工具提示中的 `QString` 数据）。其他角色可以描述属性，例如 `Qt::FontRole`，它使默认委托能够指定特定的 `QFont`，或者 `Qt::TextAlignmentRole`，它使默认委托能够指定特定的 `Qt::AlignmentFlag`。`Qt::DecorationRole` 用于可装饰视图中值的图标。通常，您会对这种角色类型使用 `QColor`、`QIcon` 或 `QPixmap`。`Qt::UserRole` 及以上的值可以为您自己的目的定义。可以将这些视为表模型中的额外数据列。

模型-视图-控制器框架（如图 13.2 所示）使用多种设计模式，使得可以编写提供同一数据多个视图的应用程序。它规定模型代码（负责维护数据）、视图代码（负责以各种方式显示全部或部分数据）和控制器代码（负责处理影响数据和模型的事件，例如委托）应保存在单独的类中。这种分离使得可以在不更改模型的情况下添加或删除视图和控制器。它使得多个视图可以与模型保持最新且一致，即使数据正在从多个视图中交互式编辑。它通过允许用一个模型替换另一个模型，或用一个视图替换另一个视图，来最大限度地提高代码复用性。

![](img/12fdd2321a174fc4308428425c32fe0d_431_0.png)

图 13.2 模型-视图-控制器类

**控制器类**的主要目的是封装控制器代码。复杂的应用程序可能针对应用程序的不同子组件或层拥有多个控制器。

在 Qt 中，各种控制器类的基类是 `QAbstractItemDelegate`。将信号连接到槽的代码也可以被视为控制器代码。正如您将看到的，将控制器代码保留在模型和视图类之外可以带来额外的设计优势。

## 13.2 Qt 模型和视图

Qt 包含一个模型/视图框架，用于保持数据组织和管理方式与向用户呈现数据方式之间的分离。提供了三种最常见视图类型（列表、树和表）的类。此外，还有可以扩展和自定义以容纳不同类型数据的抽象和具体数据模型。应用程序拥有一个可以同时以多种不同方式查看的模型，这并不罕见。

视图是用于获取、更改和显示数据的对象。图 13.3 显示了 Qt 模型/视图框架中的四种视图类型。

![](img/12fdd2321a174fc4308428425c32fe0d_432_0.png)

图 13.3 Qt 视图类

`QAbstractItemModel` 定义了标准接口，使视图（和委托）能够访问数据。项模型存储要查看和操作的实际数据（例如，排序、编辑、存储、检索、传输等）。使用信号和槽，它们会通知所有关联视图数据的更改。每个视图对象持有模型对象的指针。视图对象会频繁调用项模型方法来获取或设置数据，或执行各种其他操作。图 13.4 显示了专为与各种视图类紧密协作而设计的模型类。

![](img/12fdd2321a174fc4308428425c32fe0d_433_0.png)

图 13.4 Qt 模型类

选择模型是描述模型中哪些项目在视图中被选中的对象。每个视图都持有选择模型的指针。QModelIndex 充当光标或智能指针，提供了一种在模型内遍历列表、树或表项目的统一方式。

调用 setModel() 后，每当模型发生更改时，视图应自动更新自身（假设模型编写正确）。

实现数据模型有两种方法。每种方法都有其优势。

- 1. 实现 QAbstractItemModel 的被动接口，包括数据表示。

- 2. 复用通用具体数据模型，例如 QStandardItemModel，并填充数据。

被动接口在实现上提供了更大的灵活性。可以使用针对特定访问模式或数据分布优化的数据结构。

第二种方法，即复用 QStandardItemModel 类，使得可以以类似于 QListWidget、QTableWidget 和 QTreeWidget 所用的样式编写树/项代码。





## 视图

QAbstractItemView 为三种不同模型类型的常见功能提供了接口：

- 各种排列的列表
- 表格，可能带有交互元素
- 表示父子层次结构中对象的树

## 模型索引

模型中的每个数据片段都由一个模型索引表示。模型索引使视图和代理能够间接访问模型中的数据项，而无需了解数据的底层结构。只有模型需要知道如何直接访问其数据。QModelIndex 类为对从 QAbstractItemModel 派生的模型中的数据进行索引和访问提供了接口。它对列表、表格和树都同样适用。每个索引都有一个指向创建它的模型的指针，并且在数据具有层次结构（例如，在树中）的情况下可能有一个父索引。QModelIndex 将模型数据视为如果排列成带有行和列索引的矩形数组，而不管实际保存数据的底层数据结构是什么。

由模型创建的 QModelIndex 对象可以由模型、视图或代理代码用于在数据模型中定位特定项。QModelIndex 对象的生命周期很短，创建后很快可能变得无效，因此应立即使用然后丢弃。

在使用存在时间超过几个操作的 QModelIndex 对象之前，应调用 QModelIndex::isValid()。QPersistentModelIndex 对象的生命周期更长，但在使用前仍应使用 isValid() 进行检查。

### 13.2.1 QFileSystemModel

QFileSystemModel 可以视为列表、表格或树。图 13.5 显示了一个在 QTreeView 中的示例。

QFileSystemModel 已经填充了数据，因此我们可以直接创建一个，创建一个视图，并调用 view->setModel(model)。示例 13.1 显示了可能是最简单的 Qt 模型-视图示例。

![](img/12fdd2321a174fc4308428425c32fe0d_435_0.png)

图 13.5 QFileSystemModel 在 QTreeView 中

## 示例 13.1 src/modelview/filesystem/main.cpp

```cpp
#include <QtGui>
int main(int argc, char *argv[]) {
    QApplication app(argc, argv);
    QFileSystemModel model;
    model.setRootPath("/");
    QTreeView tree;
    tree.setModel(&model);
    tree.setSortingEnabled(true);
    tree.header()->setResizeMode(QHeaderView::ResizeToContents);
    tree.resize(640, 480);
    tree.show();
    return app.exec();
}
```

- 1 启用 HeaderView 排序按钮。

通过在 headerView 中设置 resizeMode，每当窗口大小改变时，表格或树的列都会调整大小。这些类是编写文件浏览器小部件的基本构建块。

### 13.2.2 多视图

示例 13.2 是一个函数，它创建一个 QStandardItemModel，可以将其视为树、表格或简单列表。该函数还演示了 QStandardItem 的用法。

```cpp
EXAMPLE 13.2 src/modelview/multiview/createModel.cpp

#include <QtGui>

QStandardItemModel* createModel (QObject* parent, int rows,
int cols, int childNodes) {
QStandardItemModel*
model = new QStandardItemModel(rows, cols, parent);
for (int r=0; r<rows; r++)
for (int c=0; c<cols; c++) {
QStandardItem* item =
QStandardItem("Row=%0, Column=%1").arg(r).arg(c);
if (c == 0)
for (int i=0; i<childNodes; i++) {
QStandardItem* child = new QStandardItem(
QString("Item %0").arg(i) );
item->appendRow( child );
}
model->setItem(r, c, item);
}
model->setHorizontalHeaderItem( 0, new QStandardItem( "Name" ) );
model->setHorizontalHeaderItem( 1, new QStandardItem( "Value" ) );
return model;
}
```

- 1 向第一列中的元素添加子节点

如示例 13.3 所示，主程序创建四个不同的视图：QListView、QTableView、QTreeView 和 QColumnView。请注意，QTableView 和 QListView 不显示子节点。此外，QColumnView 和 QListView 不显示表格模型中第 0 列以外的列。QColumnView 在右侧列中显示选定节点的树子项，类似于 Mac OS X Finder 在选定文件夹中显示文件的方式。

所有视图共享同一个模型，因此单元格中的编辑会立即在其他视图中可见。此外，所有视图共享一个选择模型，以便在所有四个视图中同时发生选择。

## 示例 13.3 src/modelview/multiview/multiview.cpp

```cpp
[ . . . ]

#include "createModel.h"

int main( int argc, char** argv ) {
    QApplication app( argc, argv );
    QStandardItemModel* model = createModel( app );
    QSplitter vsplitter( Qt::Vertical );
    QSplitter hsplitter;

    QListView list;
    QTableView table;
    QTreeView tree;
    QColumnView columnView;
    [ . . . ]

    list.setModel( model );
    table.setModel( model );
    tree.setModel( model );
    columnView.setModel( model );
    [ . . . ]

    list.setSelectionModel( tree.selectionModel() );
    table.setSelectionModel( tree.selectionModel() );
    columnView.setSelectionModel( tree.selectionModel() );
    table.setSelectionBehavior( QAbstractItemView::SelectRows );
    table.setSelectionMode( QAbstractItemView::SingleSelection );
```

- 1 默认情况下，子项水平排列。
- 2 共享同一个模型。
- 3 共享选择模型。

运行此代码时，您应该会看到类似于图 13.6 的窗口。请注意，从其中一个视图选择一个项会导致在其他视图中也发生选择。因为我们使用具体的 QStandardItemModel，所以可以从任何视图编辑项。此外，任何视图中的更改都会自动传播到其他视图，从而确保每个视图都与模型保持一致。

您可以通过 F2 键、双击或仅仅进入单元格来触发编辑，具体取决于 QAbstractItemView::EditTriggers 的设置。您可能会注意到，来自原生窗口环境的其他键盘快捷键（剪切、复制、粘贴、Ctrl+光标键等）也将在这些视图和文本区域中工作。

![](img/12fdd2321a174fc4308428425c32fe0d_438_0.png)

图 13.6 多视图，单模型

对于此应用程序，我们使用了 QSplitter 小部件。QSplitter 具有布局的一些功能，但它管理的小部件是其子项。分割器允许用户在运行时通过拖动它们之间的边界来调整包含子小部件的子空间的大小。示例 13.4 包含设置分割器小部件的代码。

```cpp
EXAMPLE 13.4 src/modelview/multiview/multiview.cpp

[ ... ]

hsplitter.addWidget( list );
hsplitter.addWidget( table );
vsplitter.addWidget( &hsplitter );
vsplitter.addWidget( &tree );
vsplitter.addWidget( &columnView );

vsplitter.setGeometry(300, 300, 500, 500);
vsplitter.setWindowTitle("Multiple Views - Editable Model");
```

### 13.2.3 代理类

如图 13.7 所示，代理在模型和视图之间提供了另一层间接性，从而增加了定制的可能性。

![](img/12fdd2321a174fc4308428425c32fe0d_439_0.png)

图 13.7 模型、视图和代理

代理类通常派生自 QAbstractItemDelegate，为 Qt 模型-视图框架添加了几种控制器功能。代理类可以提供一个工厂方法，使类能够创建编辑器以及用于将编辑器数据移入和移出模型的虚拟 getter 和 setter。它还可以提供一个虚拟 paint() 方法，用于对视图中的项进行自定义显示。代理可以设置为整个 QAbstractItemView，也可以仅设置为其某一列。

图 13.8 显示了来自 $QTDIR/examples/modelview/stardelegate 的 StarDelegate 示例的修改版本。

![](img/12fdd2321a174fc4308428425c32fe0d_439_1.png)

图 13.8 星形代理

在示例 13.5 中，我们对 QStyledItemDelegate 进行了扩展。这是一个具体类，默认用于 QListView/QTableView/QTreeView。它为编辑 QString 属性提供 QLineEdit，并在类型为布尔值、QDate、QTime、int 或 double 时为原生样式提供其他适当的编辑器。自定义代理显示了必须重写的虚拟方法，以便在表格中为自定义 StarRating 值显示“星”而不是简单的整数。

## 示例 13.5 src/models/views/playlists/stardelegate.h

```cpp
#ifndef STARDELEGATE_H
#define STARDELEGATE_H

#include <QStyledItemDelegate>

#include <QStyleOptionViewItem>

class StarDelegate : public QStyledItemDelegate {
    Q_OBJECT

public:
    typedef QStyledItemDelegate SUPER;
    StarDelegate(QObject* parent=0) : SUPER(parent) {};
    QWidget* createEditor(QWidget* parent,
                          const QStyleOptionViewItem& option,
                          const QModelIndex& index) const;

    void paint(QPainter* painter,
               const QStyleOptionViewItem& option,
               const QModelIndex& index) const;

    void setEditorData(QWidget* editor,
                       const QModelIndex& index) const;

    void setModelData(QWidget* editor,
                      QAbstractItemModel* model,
                      const QModelIndex& index) const;
};

#endif // STARDELEGATE_H
```

代理通过 paint() 方法（在示例 13.6 中重写）完全控制视图中项在显示时的外观。





```cpp
EXAMPLE 13.6 src/modelview/playlists/stardelegate.cpp
[ . . . ]
void StarDelegate::
paint(QPainter* painter,
      const QStyleOptionViewItem& option,
      const QModelIndex& index) const {
    QString field = index.model()->headerData(index.column(),
                                              Qt::Horizontal).toString();
    if (field == "length") {
      QVariant var = index.data(Qt::DisplayRole);
      Q_ASSERT(var.canConvert(QVariant::Time));
      QTime time = var.toTime();
      QString str = time.toString("m:ss");
      painter->drawText(option.rect, str, QTextOption());
      // can't use drawDisplay with QStyledItemDelegate
      // drawDisplay(painter, option, option.rect, str);
      return;
    }
    if (field == "rating") {
      SUPER::paint(painter, option, index);
      return;
    }
    QVariant variantData = index.data(Qt::DisplayRole);
    StarRating starRating = variantData.value<StarRating>();
    if (option.state & QStyle::State_Selected)
      painter->fillRect(option.rect, option.palette.highlight());
    starRating.paint(painter, option.rect, option.palette,
                     StarRating::ReadOnly);
}
```

此外，委托可以确定当用户触发编辑某个项目时显示什么类型的小部件。为此，您需要像示例 13.7 所示重写 createEditor()，或提供一个自定义的 QItemEditorFactory。

```cpp
EXAMPLE 13.7 src/modelview/playlists/stardelegate.cpp
[ . . . ]
QWidget* StarDelegate::
createEditor(QWidget* parent,
             const QStyleOptionViewItem& option,
             const QModelIndex& index) const {
    QString field = index.model()->headerData(index.column(),
                                              Qt::Horizontal).toString();
    if (field == "rating") {
        return new StarEditor(parent);
    }
    if (field == "length") {
        return new TimeDisplay(parent);
    }
    return SUPER::createEditor(parent, option, index);
}
```

### 什么是编辑触发器？

有多种方式可以“触发”视图进入编辑模式。在大多数桌面平台上，F2 键是“平台编辑”键。在手持设备上，它可能是双击之类的手势，或是一个特殊按钮。请参阅 QAbstractItemView::setEditTriggers (EditTriggers triggers) 的 API 文档 http://doc.qt.nokia.com/latest/qabstractitemview.html#editTriggers-prop。

当您触发编辑请求时，您希望看到一个编辑器，它最初包含来自模型的值供您查看或更改。这是通过 setEditorData() 完成的，如示例 13.8 所示。

### EXAMPLE 13.8 src/modelview/playlists/stardelegate.cpp
```cpp
void StarDelegate::setEditorData(QWidget* editor,
                                 const QModelIndex& index) const {
    QVariant val = index.data(Qt::EditRole);
    StarEditor* starEditor = qobject_cast<StarEditor*>(editor);
    if (starEditor != 0) {
        StarRating sr = qvariant_cast<StarRating>(val);
        starEditor->setStarRating(sr);
        return;
    }

    TimeDisplay* timeDisplay = qobject_cast<TimeDisplay*>(editor);
    if (timeDisplay != 0) {
        QTime t = val.toTime();
        timeDisplay->setTime(t);
        timeDisplay->update();
    }
    SUPER::setEditorData(editor, index);
    return;
}
```

- 1 动态类型检查。
- 2 从 QVariant 中提取用户类型值。
- 3 动态类型检查。
- 4 让基类处理其他类型。

当用户完成编辑时，会调用如示例 13.9 所示的 setModelData()，以将数据放回 QAbstractItemModel 中。

### EXAMPLE 13.9 src/modelview/playlists/stardelegate.cpp
```cpp
[ ... ]

void StarDelegate::
setModelData(QWidget* editor, QAbstractItemModel* model,
             const QModelIndex& index) const {
    StarEditor* starEditor = qobject_cast<StarEditor*>(editor);
    if (starEditor != 0) {
        StarRating rating = starEditor->starRating();
        QVariant v;
        v.setValue<StarRating>(rating);
        model->setData(index, v, Qt::EditRole);
        return;
    }

    TimeDisplay* td = qobject_cast<TimeDisplay*>(editor);
    if (td != 0) {
        QTime t = td->time();
        model->setData(index, QVariant(t));
        return;
    }

    SUPER::setModelData(editor, model, index);
    return;
}
```

## 13.3 表格模型

下一个示例（如图 13.9 所示）是一个带有视图的表格模型，用于显示和编辑操作及其对应的快捷方式。为了演示 Qt 模型-视图类中支持的不同数据角色的使用和显示，我们获取一个 QActions 列表并在表格中显示它。每个操作可以有一个图标、工具提示、状态提示和其他用户数据。这些直接对应于四个可用的数据角色。

![](img/12fdd2321a174fc4308428425c32fe0d_444_0.png)

图 13.9 快捷方式编辑器

### 13.3.1 标准还是抽象？

程序员初次接触 QStandardItem 时，有时会在可能不是最佳选择的情况下使用它。虽然 QStandardItemModel 可以在不需要从抽象基类继承的情况下稍微简化模型的构建，但如果您担心 QStandardItem 数据无法与内存中的其他数据保持同步，或者创建标准项目最初花费的时间太长，这些可能是迹象，表明您应该直接或间接地从 QAbstractItemModel 派生，而不是使用它。

示例 13.10 是一个基于 QStandardItem 的快捷方式表格模型类的示例。

### EXAMPLE 13.10 src/modelview/shortcutmodel-standarditem/actiontableeditor.h
```cpp
[ . . . ]
class ActionTableEditor : public QDialog {
    Q_OBJECT
public:
    ActionTableEditor(QWidget* parent = 0);
    ~ActionTableEditor();
protected slots:
    void on_m_tableView_activated(const QModelIndex& idx=QModelIndex());
    QList<QStandardItem*> createActionRow(QAction* a);
protected:
    void populateTable();
    void changeEvent(QEvent* e);
private:
    QList<QAction*> m_actions;
    QStandardItemModel* m_model;
    Ui_ActionTableEditor* m_ui;
};
[ . . . ]
```

由于这是一个设计器窗体，小部件是在生成的代码中创建和实例化的，如示例 13.11 所示。

### EXAMPLE 13.11 src/modelview/shortcutmodel-standarditem/actiontableeditor_ui.h
```cpp
[ . . . ]
class Ui_ActionTableEditor
{
public:
    QVBoxLayout *verticalLayout;
    QTableView *m_tableView;
    QSpacerItem *verticalSpacer;
    QDialogButtonBox *m_buttonBox;
    void setupUi(QDialog *ActionTableEditor)
    {
        if (ActionTableEditor->objectName().isEmpty())
            ActionTableEditor->setObjectName(QString::fromUtf8("ActionTableEditor"));
        ActionTableEditor->resize(348, 302);
        verticalLayout = new QVBoxLayout(ActionTableEditor);
        verticalLayout->setObjectName(QString::fromUtf8("verticalLayout"));
        m_tableView = new QTableView(ActionTableEditor);
        m_tableView->setObjectName(QString::fromUtf8("m_tableView"));
        verticalLayout->addWidget(m_tableView);
        [ . . . ]
    }
};
```

示例 13.12 展示了如何在 QStandardItemModel 中创建数据行，每个 QAction 一行。

### EXAMPLE 13.12 src/modelview/shortcutmodel-standarditem/actiontableeditor.cpp
```cpp
[ . . . ]
QList<QStandardItem*> ActionTableEditor::
createActionRow(QAction* a) {
    QList<QStandardItem*> row;
    QStandardItem* actionItem = new QStandardItem(a->text());
    QStandardItem* shortcutItem =
        new QStandardItem(a->shortcut().toString());
    actionItem->setIcon(a->icon());
    actionItem->setToolTip(a->toolTip());
    actionItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsEnabled);
    shortcutItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsEnabled);
    shortcutItem->setIcon(a->icon());
    row << actionItem << shortcutItem;
    return row;
}

void ActionTableEditor::populateTable() {
    foreach (QWidget* w, qApp->topLevelWidgets())
        foreach (QAction* a, w->findChildren<QAction*>()) {
            if (a->children().size() > 0) continue;
            if (a->text().size() > 0) m_actions << a;
        }

    int rows = m_actions.size();
    m_model = new QStandardItemModel(this);
    m_model->setColumnCount(2);
    m_model->setHeaderData(0, Qt::Horizontal, QString("Action"),
        Qt::DisplayRole);
    m_model->setHeaderData(1, Qt::Horizontal, QString("Shortcut"),
        Qt::DisplayRole);
    QHeaderView* hv = m_ui->m_tableView->horizontalHeader();
}
```





```cpp
m_ui->m_tableView->setSelectionBehavior(QAbstractItemView::SelectRows);
m_ui->m_tableView->setSelectionMode(QAbstractItemView::NoSelection);
hv->setResizeMode(QHeaderView::ResizeToContents);
hv->setStretchLastSection(true);
m_ui->m_tableView->verticalHeader()->hide();
for (int row = 0; row < rows; ++row) {
    m_model->appendRow(createActionRow(m_actions[row]));
}
m_ui->m_tableView->setModel(m_model);
```

- 1 将 QAction 数据复制到 QStandardItem。
- 2 更多重复数据。
- 3 更多重复数据。
- 4 只读模型，不带 Qt::ItemIsEditable。
- 5 更多重复数据。
- 6 所有顶级窗口部件。
- 7 所有可找到的 QAction。
- 8 跳过动作组。
- 9 将视图连接到其模型。

QStandardItem 具有其自身属性，因此我们将每个 QAction 中的值复制到两个对应的 Item 中。在处理大型数据模型时，这种数据复制会对性能和内存产生巨大影响。其要点在于，仅仅创建模型就会带来显著开销，而我们在使用完后就会将其丢弃。

本示例不使用视图的编辑功能来更改模型中的数据。这需要编写一个代理以提供自定义编辑器窗口部件，并作为练习留给你（第 13.6 节的练习 4）。相反，当用户激活某一行时，会弹出一个对话框，如示例 13.13 所示。当对话框被接受时，QAction 的快捷键会被直接设置，完全绕过模型。下次显示此快捷键表时，模型必须从动作列表中重新生成，否则我们需要妥善处理更改。

### 示例 13.13 src/modelview/shortcutmodel-standarditem/actiontableeditor.cpp

```cpp
[ ... ]
void TableEditor::on_m_tableView_activated(const QModelIndex& idx) {
    int row = idx.row();
    QAction* action = m_actions.at(row);
    ActionEditorDialog aed(action);
    int result = aed.exec();
    if (result == QDialog::Accepted) {
        action->setShortcut(aed.keySequence());
        m_ui->m_tableView->reset();
    }
}
```

- 1. 弹出模态对话框以编辑动作的快捷键。
- 2. 这里是检查重复/歧义绑定的好地方。
- 3. 跳过模型，直接设置 QAction 属性。

## 更好的方法...

示例 13.14 是一个表格模型的示例，它通过实现 data() 和 flags()（提供对模型数据访问的纯虚方法）来扩展 QAbstractTableModel。该模型是内存中已有 QAction 列表的代理。这意味着模型中没有数据复制。

### 示例 13.14 src/libs/actioneditor/actiontablemodel.h

```cpp
[ ... ]
class ACTIONEDITOR_EXPORT ActionTableModel : public QAbstractTableModel {
    Q_OBJECT
public:
    explicit ActionTableModel(QList<QAction*> actions, QObject* parent=0);
    int rowCount(const QModelIndex& = QModelIndex()) const {
        return m_actions.size();
    }
    int columnCount(const QModelIndex& = QModelIndex()) const {
        return m_columns;
    }
    QAction* action(int row) const;
    QVariant headerData(int section, Qt::Orientation orientation,
                        int role) const;
    QVariant data(const QModelIndex& index, int role) const;
    Qt::ItemFlags flags(const QModelIndex& index) const;
    bool setData(const QModelIndex& index, const QVariant& value,
                 int role = Qt::EditRole);

protected:
    QList<QAction*> m_actions;
    int m_columns;
};
[ . . . ]
```

- 1 可选重写。
- 2 必需重写。
- 3 必需重写。
- 4 可编辑模型所必需。

示例 13.15 展示了 `data()` 的实现。请注意，对于 `QAction` 的许多不同属性，都有一个等效的 `data role`。你可以将 role（尤其是 user role）视为一列额外的数据。

### 示例 13.15 src/libs/actioneditor/actiontablemodel.cpp

```cpp
[ . . . ]
QVariant ActionTableModel::
data(const QModelIndex& index, int role) const {
    int row = index.row();
    if (row >= m_actions.size()) return QVariant();
    int col = index.column();
    if (col == columnCount()) return QVariant();
    if (role == Qt::DecorationRole)
        if (col == 0)
            return m_actions[row]->icon();
    if (role == Qt::ToolTipRole) {
        return m_actions[row]->toolTip();
    }
    if (role == Qt::StatusTipRole) {
        return m_actions[row]->statusTip();
    }
    if (role == Qt::DisplayRole) {
        if (col == 1) return m_actions[row]->shortcut();
        if (col == 2) return m_actions[row]->parent()->objectName();
        else return m_actions[row]->text();
    }
    return QVariant();
}
```

ActionTableModel 是轻量级的，因为它不创建/复制任何数据。它仅在视图请求时才将数据呈现给视图。这意味着可以在数据模型后面实现稀疏数据结构。这也意味着模型可以以惰性方式从另一个源获取数据，就像 QSqlTableModel 和 QFileSystemModel 的情况一样。

### 13.3.2 可编辑模型

对于可编辑模型，你必须重写 flags() 和 setData()。如果你希望进行原位编辑（在实际视图中），则应从 flags() 返回 Qt::ItemIsEditable。因为我们在点击某一项时仍会弹出 ActionEditorDialog，所以不需要原位编辑，因此示例 13.16 仅返回 Qt::ItemIsEnabled。

### 示例 13.16 src/libs/actioneditor/actiontablemodel.cpp

```cpp
[ ... ]
Qt::ItemFlags ActionTableModel::
flags(const QModelIndex& index) const {
    if (index.isValid()) return Qt::ItemIsEnabled;
    else return 0;
}
```

示例 13.17 展示了如何在 setData() 中在实际设置新值之前检查歧义快捷键。数据更改后，发出 dataChanged() 信号非常重要，以便可能正在显示旧数据的视图知道是时候从模型获取更新数据了。

### 示例 13.17 src/libs/actioneditor/actiontablemodel.cpp

```cpp
[ ... ]
bool ActionTableModel::
setData(const QModelIndex& index, const QVariant& value, int role) {
    if (role != Qt::EditRole) return false;
    int row = index.row();
    if ((row < 0) || (row >= m_actions.size())) return false;
    QString str = value.toString();
    QKeySequence ks(str);
    QAction* previousAction = 0;

    if (ks != QKeySequence()) foreach (QAction* act, m_actions) {
        if (act->shortcut() == ks) {
            previousAction = act;
            break;
        }
    }

    if (previousAction != 0) {
        QString error = tr("%1 is already bound to %2.").
            arg(ks.toString()).arg(previousAction->text());
        bool answer = QMessageBox::question(0, error,
            tr("%1\nRemove previous binding?").arg(error),
            QMessageBox::Yes, QMessageBox::No);
        if (answer == QMessageBox::Yes)
            previousAction->setShortcut(QKeySequence());
    }

    m_actions[row]->setShortcut(ks);
    QModelIndex changedIdx = createIndex(row, 1);
    emit dataChanged(changedIdx, changedIdx);
    return true;
}
```

- 1. 第 1 列显示快捷键。
- 2. 视图需要知道何时/更新什么所必需。

为了支持插入/删除行，有类似的信号 `rowsInserted()` 和 `rowsRemoved()`，你必须在我们对 `insertRows()` / `removeRows()` 的实现中发出它们。

更改一个或多个快捷键后，你将它们保存到 `qSettings`。示例 13.18 展示了如何跟踪需要保存的已修改 `QActions`。

### 示例 13.18 src/libs/actioneditor/actiontableeditor.cpp

```cpp
[ . . . ]

void ActionTableEditor::
on_m_tableView_activated(const QModelIndex& idx) {
    int row = idx.row();
    QAction* action = m_model->action(row);
    ActionEditorDialog aed(action);

    int result = aed.exec();
    if (result == QDialog::Accepted) {
        QKeySequence ks = aed.keySequence();
        m_model->setData(idx, ks.toString());
        m_changedActions << action;
    }
}
```

示例 13.19 展示了如何将这些快捷键保存到 QSettings，但仅在用户接受对话框时才保存。

### 示例 13.19 src/libs/actioneditor/actiontableeditor.cpp

```cpp
[ ... ]
void ActionTableEditor::accept() {
    QSettings s;
    s.beginGroup("shortcut");
    foreach (QAction* act, m_changedActions) {
        s.setValue(act->text(), act->shortcut());
    }
    s.endGroup();
    QDialog::accept();
}
```

### 13.3.3 排序和过滤

不要费心去查找图 13.10 中创建 QLineEdit、Clear 按钮或两者之间 connect 的代码。这些都在 Designer 中定义并由 uic 生成。

得益于 QSortFilterProxyModel，你可以用不到五行代码为现有模型添加排序/过滤功能。图 13.11 显示了代理如何位于视图和模型之间。




![](img/12fdd2321a174fc4308428425c32fe0d_453_0.png)

![](img/12fdd2321a174fc4308428425c32fe0d_453_1.png)

示例 13.20 展示了在前面的动作表示例中设置排序过滤代理所需的内容。

### 示例 13.20 src/libs/actioneditor/actiontableeditor.cpp

```
[ . . . ]
void ActionTableEditor::setupSortFilter() {
    m_sortFilterProxy = new QSortFilterProxyModel(this);
    m_sortFilterProxy->setSourceModel(m_model);
    m_ui->m_tableView->setModel(m_sortFilterProxy);
    m_sortFilterProxy->setFilterKeyColumn(-1);
}
void ActionTableEditor::on_m_filterField_textChanged
(const QString& newText) {
m_sortFilterProxy->setFilterFixedString(newText);
}
```

- 1 SortFilterProxy 源模型设置为 ActionTableModel。
- 2 表格视图模型设置为代理模型，而非 ActionTableModel。
- 3 对所有字段进行过滤。
- 4 自动连接的槽。
- 5 更改过滤字符串。

filterField_textChanged 是一个自动连接的槽，每当 filterField QLineEdit 发出 textChanged 信号时就会被调用。

## 13.4 树模型

要在 QTreeView 中显示数据树（父项和子项），您有以下几种选择：

- 1. QAbstractItemModel 是一种通用抽象模型，用于 QTreeView、QListView 或 QTableView。
- 2. QStandardItemModel（示例 13.2 中使用）是一个具体类，可以存储 QStandardItem，从而方便地用树节点填充具体模型。
- 3. QTreeWidgetItem 不是模型类，但它可以在 QTreeWidget（派生自 QTreeView）中构建树。

> **WidgetItem 类**
>
> QTreeWidget 和 QTreeWidgetItem 类主要在 Designer 中用于用项填充视图。其 API 与 Qt3 时代的做法类似。它们仅推荐用于简单类型的数据和单个视图。这是因为使用 widget/item 类时，无法将模型与视图分离，也无法让多个视图在响应数据变化时自动更新。

QStandardItemModel 和 QTreeWidgetItem 类是可实例化或扩展的树节点。各个对象以树状方式连接，类似于 QObject 子项（第 8.2 节）或 QDomNode（第 15.3 节）。事实上，这些类是组合模式的实现。

图 13.12 是下一个示例的屏幕截图，显示了当前内存中构成应用程序用户界面的对象。

![](img/12fdd2321a174fc4308428425c32fe0d_455_0.png)

图 13.12 ObjectBrowser 树

此应用程序的类定义如示例 13.21 所示。ObjectBrowserModel 是从 QAbstractItemModel 扩展的具体树模型。它实现了所有必要的方法，以提供只读对象浏览器树。

### 示例 13.21 src/modelview/objectbrowser/ObjectBrowserModel.h

```
[ ... ]
#include <QAbstractItemModel>
class ObjectBrowserModel : public QAbstractItemModel {
public:
    explicit ObjectBrowserModel(QObject* rootObject);
    int columnCount(const QModelIndex& parent = QModelIndex()) const;
    int rowCount(const QModelIndex& parent = QModelIndex()) const;
    QVariant data(const QModelIndex& index,
                  int role = Qt::DisplayRole) const;
    QVariant headerData(int section, Qt::Orientation,
                        int role = Qt::DisplayRole) const;
    QModelIndex index(int row, int column,
                      const QModelIndex& parent = QModelIndex()) const;
    QModelIndex parent(const QModelIndex& index) const;

protected:
    QList<QObject*> children(QObject* parent) const;
    QString label(const QObject* widget, int column) const;
    QObject* qobject(const QModelIndex&) const;

private:
    QObject *rootItem;
};
[ . . . . ]
```

要使树视图能够在 QAbstractItemModel 的父子层次结构中上下导航，需要实现表格视图不需要的两个方法：index() 和 parent()。示例 13.22 展示了它们的实现。

### 示例 13.22 src/modelview/objectbrowser/ObjectBrowserModel.cpp

```
[ . . . . ]

QModelIndex ObjectBrowserModel::
index(int row, int col, const QModelIndex& parent) const {
    if ((row < 0) || (col < 0) || (row >= rowCount()) ||
        col >= columnCount()) return QModelIndex();
    return createIndex(row, col, qobject(parent));
}

QModelIndex ObjectBrowserModel::parent(const QModelIndex& index) const {
    if (!index.isValid()) return QModelIndex();
    QObject* obj = qobject(index)->parent();
    if (obj == 0)
        return QModelIndex();

    QObject* parent = obj->parent();
    int row = children(parent).indexOf(obj);
    return createIndex(row, 0, parent);
}

QObject* ObjectBrowserModel::
qobject(const QModelIndex& index) const {
    if (index.isValid()) {
        QObject* parent = reinterpret_cast<QObject*>(index.internalPointer());
        return children(parent)[index.row()];
    }
    return 0;
}
```

- 1 在索引中存储 internalPointer。
- 2 qObject() 返回此索引的行子项，但您想要此索引的父 QObject 指针，它存储在 index.internalPointer() 中。
- 3 我索引的 internalPointer 是我的父 QObject 指针。我是父项的 row() 子项。
- 4 这是我！
- 5 这是根项。

index() 也可以视为 "childIndex"，因为它用于查找树中子项的 QModelIndex，而 parent() 则向相反方向计算一步。仅用于表格视图的表格模型实现这些方法并不重要，但如果您希望使用树视图查看模型，则 index() 和 parent() 是必需的。

### 13.4.1 Trolltech 模型测试工具

您在模型中实现的方法可能由您未测试过的视图或未尝试过的用例调用。由于数据值通常由用户驱动，使用 "modeltest" 工具测试模型可能很有帮助。它能快速发现常见的实现错误，并指示如何修复它们。

图 13.13 显示了在 QtCreator 调试器中使用 ModelTest 工具运行示例 13.21 中的 ObjectBrowser 示例时会发生什么。失败的断言和中止可能在堆栈跟踪中更深层，因此您需要调试器来查看完整的堆栈跟踪。通常，中止行之前会有代码注释，指示当时正在执行什么测试。示例 13.23 中显示的包含的 readme.txt 文件包含使用 ModelTest 的简要说明。

![](img/12fdd2321a174fc4308428425c32fe0d_458_0.png)

图 13.13 调试器中的 ModelTest

### 示例 13.23 src/libs/modeltest/readme.txt

要使用模型测试，请执行以下操作：

- 1) 在项目 pro 文件末尾使用 include() 命令包含 pri 文件，如下所示：

```
include(../path/to/dir/modeltest.pri)
```

- 2) 然后在源代码中包含 "modeltest.h"，并使用您的模型实例化 ModelTest，以便测试可以与模型同生命周期。

例如：

```
#include <modeltest.h>

QDirModel *model = new QDirModel(this);
new ModelTest(model, this);
```

3) 就这些。当测试发现问题时，它会断言。modeltest.cpp 包含一些关于如何修复测试发现的问题的提示。

## 13.5 更智能的指针

尽管 C++ 不支持垃圾回收，但可以通过多种方式实现 C++ 对象的自动内存管理，主要是使用智能指针和引用计数。Qt 提供了多种不同的智能指针类型，适用于不同目的。

如果一个类重载了 operator*() 和 operator->()（指针解引用运算符），则称为智能指针。这使得实例表现得像内置指针一样。此类几乎总是模板类，因此在定义中，必须在模板参数中提供引用的类型。重载这些运算符最常见的地方是迭代器和智能指针。使它们变得“智能”的通常是在构造、销毁或赋值期间的自定义行为。

QScopedPointer 是一种智能指针，当指针超出作用域时会自动删除引用的对象。它类似于 std::auto_ptr。复制 QScopedPointer 没有意义，因为引用的对象会被删除两次。指针的作用域清楚地显示了引用对象的生命周期和所有权。

QSharedPointer 与 QScopedPointer 类似，是一种删除其引用对象的智能指针，但允许复制，并且 QSharedPointer 保留引用计数。仅当最后一个指向它的共享指针被销毁时，共享堆对象才会被删除。

我们仅使用 QSharedPointer 的一个地方是在 DataObjectTableModel 中，如示例 13.24 所示。

### 示例 13.24 libs/libs/dataobjects/dataobjecttablemodel.h

```
[ ... ]

class DOBJS_EXPORT DataObjectTableModel : public QAbstractTableModel {
Q_OBJECT
public:
```




```cpp
explicit DataObjectTableModel(DataObject* headerModel = 0,
    QObject* parent=0);

virtual bool insertRecord(QSharedPointer<DataObject> newRecord,
    int position = -1,
    const QModelIndex& = QModelIndex());

QStringList toStringList() const;

QString toString() const;

virtual int fieldIndex(const QString& fieldName) const;
virtual ~DataObjectTableModel();

[ ... ]

public slots:
    void clear();
    void rowChanged(const QString& fileName);

protected:
    QList<QSharedPointer<DataObject> > m_Data;
    QList<bool> m_isEditable;
    QStringList m_Headers;
    DataObject* m_Original;

    void extractHeaders(DataObject* hmodel);

public:
    DataObjectTableModel& operator<<(QSharedPointer<DataObject> newObj) {
        insertRecord(newObj);
        return *this;
    }

};
```

您可以通过智能指针间接在 DataObject 上调用 property() 和 setProperty()，就像使用普通指针一样，使用 operator->，如示例 13.25 所示。

### 示例 13.25 src/libs/dataobjects/dataobjecttablemodel.cpp

```cpp
[ ... ]

QVariant DataObjectTableModel::
    data(const QModelIndex index, int role) const {
    if (index.isValid())
        return QVariant();

    int row(index.row()), col(index.column());
    if (row >= rowCount()) return QVariant();
    QSharedPointer<DataObject> lineItem(m_Data.at(row));
    if (lineItem.isNull()) {
        qDebug() << "<lineitem=0> << index;
        return QVariant();
    }
    if (role == Qt::UserRole || role == Qt::ToolTipRole)
        return lineItem->objectName();
    else if (role == Qt::DisplayRole || role == Qt::EditRole) {
        return lineItem->property(m_Headers.at(col));
    } else
        return QVariant();
}

bool DataObjectTableModel::setData(const QModelIndex &index, const QVariant& value, int role) {
    if (index.isValid() && role == Qt::EditRole) {
        int row(index.row()), col(index.column());
        QSharedPointer<DataObject> lineItem(m_Data.at(row));
        lineItem->setProperty(m_Headers.at(col), value);
        emit dataChanged(index, index);
        return true;
    }
    return false;
}
```

如果每一行都由一个 `DataObject` 表示，该对象可能存在于多个 `DataObjectTableModel` 中，通过使用引用计数指针，当表拥有对该对象的最后一个共享指针时，可以清理 `DataObjects`。

## 13.6 练习：模型和视图

- 1. 编写一个文件系统浏览器，带有地址栏、**上一级**按钮，以及您喜欢的文件浏览器中常见的其他按钮和功能（可选）。使用 `QFileSystemModel` 和至少由 `QSplitter` 分隔的两个视图类。其中一个视图应为 `QTableView`。您可以选择表格旁的 Windows 资源管理器样式树，或带有 `QColumnView` 和表格的 Mac OSX 样式浏览器，如图 13.14 所示。使可以在树/列视图、地址栏或通过 **上一级**按钮中选择目录，以便

![](img/12fdd2321a174fc4308428425c32fe0d_462_0.png)

### 图 13.14 ColumnView 文件浏览器

- 2. 扩展 QAbstractTableModel 并定义 PlayListModel。它应表示一组 MetaDataValue（或 MetaDataObject）对象。这些对象可以基于音频轨道或视频，由您选择。基于真实媒体文件和 MetaDataLoader 或使用您自己的测试数据/工厂方法来生成和显示测试数据。实现加载/保存播放列表到磁盘的操作。

- 3. 重新审视第 11.6 节中的程序，实现一个用于显示好友列表或符号之间双向关系的 GUI。GUI 应显示两个 QListViews 或 QListWidgets，如图 13.15 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_462_1.png)

### 图 13.15 好友列表

  - 两个列表都应显示可用符号的集合。
  - 单击添加以将新符号添加到两个列表中。
  - 当左侧选中一个符号时，右侧列表显示已选中的好友和未选中的陌生人。
  - 在右侧选中/取消选中框会在两人之间添加/删除关系。
  - 不允许用户取消选中与左侧选中项相同的联系人。始终将其显示为已选中。

- 4. 重写 ShortcutEditor 示例以使用就地编辑。您需要为表格视图编写一个委托类，当用户想要更改快捷方式时，它提供自定义编辑器。

## 13.7 复习问题

- 1. 什么是模型类？什么是视图类？它们之间应保持什么关系？
- 2. Qt 提供了哪些工具来处理模型和视图？
- 3. 什么是 MVC？
- 4. 什么是控制器代码？哪些 Qt 类是控制器类？
- 5. 什么是委托？它们在哪里？
- 6. 与委托相关，什么是角色？
- 7. 如何确定 QListView 中选中了哪些项目？
- 8. 如果要遍历 QAbstractItemModel 中的项目，使用哪个类比较好？
- 9. 用于存储和显示树状数据有两个类层次结构：*小部件/项目 和 *模型/视图。您可能出于什么原因选择其中一个而不是另一个？
- 10. 您为什么会使用 QStandardItemModel 而不是 QAbstractItemModel？或者反之亦然？

# 验证和正则表达式

输入数据通常需要经过筛选，或 *验证*，以确保其适当。数值数据通常需要在某些范围内。字符串数据通常必须具有特定格式。输入数据的验证是一个重要问题，可以通过组合 Qt 类以面向对象的方式来处理。本章讨论了一些高效的输入验证方法，包括使用正则表达式。

验证器和输入掩码为开发者提供了对 `QLineEdit` 行为的细粒度控制，目的是限制某些类型的输入。在使用它们之前，请记住，Qt 已经为许多常见值类型提供了预定义的输入小部件和输入对话框（`QDateEdit`、`QTimeEdit`、`QCalendarWidget`、`QColorDialog`、`QSpinBox`、`QDoubleSpinBox`），允许用户轻松选择值，同时允许开发者限制输入并缩小有效值的范围。在 `QDateEdit` 的情况下，开发者还可以从各种区域感知的日期格式中进行选择。参见图 9.9，或运行 Qt 的标准对话框示例来演示其中一些。

## 14.1 输入掩码

**输入掩码**是一种活动模式，用于控制用户可以在输入小部件中键入的内容。它可以帮助防止某些类型的错误数据被输入。每个 `QLineEdit` 都有一个 `QString` 属性，用于存储可应用于正在键入的数据的掩码字符串。输入掩码可以指定在正在键入的 `QLineEdit` 字符串的某些位置允许哪些字符。该字符串由特殊的预定义掩码字符和（可选的）普通字符组成，这些字符占据输入字符串中对应的位置。

预定义掩码字符集包括以下内容：

| 字符 | 该位置所需的字符 |
| :--- | :--- |
| A | ASCII 字母字符—大写或小写 |
| N | ASCII 字母数字字符—大写或小写 |
| X | ASCII 任意字符 |
| D | ASCII 非零数字 |
| 9 | ASCII 数字 |
| H | 十六进制数字 |
| B | 二进制数字 |

表 14.1 中列出的掩码字母的小写版本指定，相应的输入字符在该位置是允许的但不是必需的。使用零（0）而不是九（9）表示 ASCII 数字在该位置是允许的但不是必需的。# 表示 ASCII 数字或加号（+）或减号（-）在该位置是允许的但不是必需的。此外，还有几个元字符，如表 14.2 所示。

| 字符 | 效果 |
| :--- | :--- |
| > | 以下字母字符转换为大写 |
| < | 以下字母字符转换为小写 |
| ! | 不再进行大小写转换 |
| \\ | 转义字符 |




要演示输入掩码的使用，我们提供了一个简短的应用程序，允许用户指定输入掩码的字符，然后查看输入是如何被限制的。示例 14.1 显示了类定义。

### 示例 14.1 src/validate/inputmask/masktestform.h

```
[ . . . ]
class MaskTestForm : public QWidget {
 Q_OBJECT
public:
 MaskTestForm();
public slots:
 void showResult();
 void installMask();
 void again();
private:
 QLineEdit* m_InputMask;
 QLineEdit* m_StringEntry;
 QLabel* m_Result;
 void setupForm();
};
[ . . . ]
```

在示例 14.2 中，我们实现了该类。

### 示例 14.2 src/validate/inputmask/masktestform.cpp

```
[ . . . ]
MaskTestForm::MaskTestForm() : m_InputMask(new QLineEdit),
 m_StringEntry(new QLineEdit), m_Result(new QLabel) {
 setupForm();
 move(500, 500); /*Start in mid screen (approx. */
}

void MaskTestForm::setupForm() {
 setWindowTitle("Mask Test Demo");
 QPushButton* againButton = new QPushButton("Another Input Mask", this);
 QPushButton* quitButton = new QPushButton("Quit", this);
 QFormLayout *form = new QFormLayout(this);
 form->addRow("Mask String:", m_InputMask);
 form->addRow("Test Input: ", m_StringEntry);
 form->addRow("Result:", m_Result);
 connect(m_InputMask, SIGNAL(returnPressed()),
 	this, SLOT(installMask()));
 connect(m_StringEntry, SIGNAL(returnPressed()),
 	this, SLOT(showResult()));
{ . . . }
void MaskTestForm::installMask() {
	m_StringEntry->setInputMask(m_InputMask->text());
}
{ . . . }
```

图 14.1 显示了运行中的应用程序截图。

![](img/12fdd2321a174fc4308428425c32fe0d_467_0.png)

图 14.1 输入掩码

### 14.1.1 练习：输入掩码

- 1. 构建并运行 MaskTestForm 应用程序，并使用它来探索以下 inputMask 值：

  - a. AV99e77

  - b. \AV99e77

- 2. 提供一个接受以下内容的输入掩码（并使用表单测试你的答案）：

  - a. 仅接受格式为 123-45-6789 的有效社会安全号码

  - b. 仅接受格式为 2K3 Y4W（数字和字母交替）的加拿大邮政编码

  - c. 仅接受格式为 02114-5678 的美国 Zip+4 代码

  - d. 仅接受格式为 (234)345-4567 的美国电话号码

  - e. 仅接受格式为 1-123-234-5678 的美国电话号码

- 3. 你能否使最后一种美国电话号码格式开头的 1- 成为可选的（即，也接受像 123-456-5678 这样的电话号码）？

## 14.2 验证器

验证器是可以附加到输入小部件（如 QLineEdit、QSpinBox 和 QComboBox）上的对象，用于提供检查用户输入的通用框架。Qt 有一个名为 QValidator 的抽象类，它为所有内置和自定义验证器建立了接口。

QValidator 的两个具体子类可用于数值范围检查：QIntValidator 和 QDoubleValidator。还有一个具体子类可用于使用指定的正则表达式验证字符串。我们将在下一节讨论正则表达式。

QValidator::validate() 是一个纯虚方法，返回以下枚举值之一：

- 无效—表达式不满足所需条件，进一步输入也无济于事。

- 中间—表达式不满足所需条件，但进一步输入可能产生可接受的结果。

- 可接受—表达式满足所需条件。

其他成员函数允许设置 validate() 使用的值（例如，范围限制）。

通常，一个正常工作的验证器不会允许用户输入会导致其返回 Invalid 值的数据。

示例 14.3 是一个简短的工学薪资计算器应用程序，使用了两个数值验证器。它从用户那里获取一个 int 和一个 double，并显示它们的乘积。当用户按下 Enter 键时，会计算并显示总薪酬。

### 示例 14.3 src/validate/numvalidate/inputform.h

```
[ ... ]
class InputForm : public QWidget {
Q_OBJECT
public:
InputForm(int ibot, int itop, double dbot, double dtop);
public slots:
void computeResult();
private:
void setupForm();
int m_BotI, m_TopI;
double m_BotD, m_TopD;
QLineEdit* m_IntEntry;
QLineEdit* m_DoubleEntry;
QLabel* m_Result;
};
[ . . . ]
```

在示例 14.4 中，验证器在构造函数中用范围值初始化，并在 setupForm() 函数中分配给各自的输入小部件。

### 示例 14.4 src/validate/numvalidate/inputform.cpp

```
[ . . . ]
InputForm::InputForm(int ibot, int itop, double dbot, double dtop) :
m_BotI(ibot), m_TopI(itop), m_BotD(dbot), m_TopD(dtop),
m_IntEntry(new QLineEdit(0)),
m_DoubleEntry(new QLineEdit(0)),
m_Result(new QLabel(0))
{
setupForm();
move(500, 500); /*Start in mid screen (approx. */
}

void InputForm::setupForm() {
[ . . . ]
QIntValidator* iValid(new QIntValidator(m_BotI, m_TopI, this));
QDoubleValidator*
dValid(new QDoubleValidator(m_BotD, m_TopD, 2, this));
m_IntEntry->setValidator(iValid);
m_DoubleEntry->setValidator(dValid);
connect(m_IntEntry, SIGNAL(returnPressed()),
this, SLOT(computeResult()));
connect(m_DoubleEntry, SIGNAL(returnPressed()),
this, SLOT(computeResult()));
}
[ . . . ]
```

运行中的程序如图 14.2 所示。

### 14.2.1 练习：验证器

- 1. 构建并运行 *工学薪资计算器* 应用程序。尝试在第一个 LineEdit 中输入非 *整数* 值，或在第二个 LineEdit 中输入非 *浮点数* 值。

- 2. 对于每个 LineEdit，找出当你尝试输入超出范围的值时会发生什么。例如，每小时 3 美元、工作 2 小时的总薪酬是多少？

![](img/12fdd2321a174fc4308428425c32fe0d_470_0.png)

图 14.2 工学计算器

## 14.3 正则表达式

**正则表达式**是验证输入、从输入中提取数据以及搜索和替换的强大工具。正则表达式（**regexp**，或简称 **regex**）使用用于模式匹配的形式语言，描述字符串组成方式的约束。

正则表达式最初在 *vi*、*emacs*、*awk*、*sed* 和 POSIX 标准库等工具中可用。Perl 是第一个将正则表达式紧密集成到语言中的主流编程语言，以至于许多人第一次学习正则表达式。对 Perl 所识别的正则表达式版本进行了许多增强。这些增强构成了所谓的 Perl 风格 *扩展* 正则表达式的一部分。这些扩展正则表达式在 Java 和 Python 中也可用。C++0x 和 boost 也提供 C++ 正则表达式工具。

Qt 提供 `QRegExp`，它实现了 Perl 风格 *扩展* 正则表达式语言的大部分。

### 14.3.1 正则表达式语法

与字符串类似，正则表达式是一系列字符；然而，并非所有字符都按字面意思理解。例如，虽然正则表达式中的 `‘a’` 会匹配目标字符串中的 `‘a’`，但字符 `‘.’` 会匹配任何字符。这里 `‘.’` 被称为元字符。另一个常见的元字符是 `'*'`，用于指示目标字符串中可能存在零个或多个前面的字符。例如，`'*a*'` 会匹配任意数量的 `'a'`（包括零个）连续出现。有多种不同的元字符，如下所示。

以下是一些最常用的元字符。

### 1. 特殊字符

- .（点号匹配任何字符）

- \n（匹配换行符）

- \f（匹配换页符）

- \t（匹配制表符）

- \xhhhh（匹配代码为十六进制数 hhhh（范围 0x0000 到 0xFFFF）的 Unicode 字符）

### 2. 限定符——指定匹配表达式中前面字符（或组）可出现次数的修饰符。

- +（1 次或多次出现）

- ?（0 次或 1 次出现）

- *（0 次或多次出现）

- {i,j}（至少 i 次但不超过 j 次出现）

### 3. 字符集——匹配表达式中指定位置字符的允许值集合。有几个预定义的字符集：

- \s（匹配任何空白字符）

- \S（匹配任何非空白字符）

- \d（匹配任何数字字符：0 到 9）

- \D（匹配任何非数字字符）

- \w（匹配任何“单词”字符；即，任何字母、数字或下划线 _）

- \W（匹配任何非单词字符）

字符集也可以在方括号中指定：

- [AEIOU]（匹配字符 A、E、I、O 或 U 中的任何一个）

- [a-g]（连字符使其成为从 a 到 g 的范围）

- [^xyz]（匹配除 x、y 和 z 以外的任何字符）




## 4. 分组和捕获字符

（圆括号）可用于形成组。组可以被反向引用，这意味着如果有匹配，则可以捕获分组的值并以多种方式访问。为方便起见，最多可在正则表达式中使用标识符 \\1 到 \\9 引用最多九个组。还有一个 QRegExp 成员函数 cap(int nth)，它返回第 n<sup>th</sup> 个组（作为 QString）。

## 5. 锚定字符

指定匹配工作边界的断言。

- 插入符号 (^) 如果是正则表达式中的第一个字符，则表示匹配从字符串开头开始。
- 美元符号 ($) 当它是正则表达式中的最后一个字符时，表示匹配必须持续到字符串末尾。
- 此外，还有单词边界 (\\b) 或非单词边界 (\\B) 断言，有助于将正则表达式的注意力集中。

| Pattern | Meaning |
|---|---|
| hello | 匹配字符串 hello |
| c*at | 量词：零个或多个 c，后跟 at：at、cat、caat 等。 |
| c?at | 匹配一个 c 的出现，后跟 at：仅 at 或 cat。 |
| c.t | 匹配 c，后跟任意字符，再后跟 t：cat、cot、c3t、c&t 等。 |
| c.*t | 匹配 c，后跟零个或多个字符，再后跟 t：ct、caaattt、caradf58fst 等。 |
| ca+t | + 表示前面的“东西”出现一次或多次，因此匹配 cat、caat、caaaat 等，但不匹配 ct。 |
| c\*.*t | 反斜杠用于转义特殊字符，因此仅匹配字符串 "c.*t"。 |
| c\.t | 仅匹配字符串 "c.t"。 |
| c[0-9a-c]+z | 匹配 c 和 z 之间一个或多个字符集 [0-9a-c] 中的字符，匹配类似 "c123abaz" 和 "caa211bac22z" 的字符串。 |
| the (cat|dog) ate the (fish|mouse) | （选择）猫吃了鱼，或狗吃了老鼠，或猫吃了老鼠，或狗吃了鱼，或猫吃了老鼠 |
| \w+ | 一个或多个字母数字字符（单词字符）的序列；等同于 [a-zA-Z0-9]+ |
| \W | 不是单词一部分的字符（标点符号、空白符等） |
| \s{5} | 正好五个空白字符（制表符、空格或换行符） |
| `^\s+` | 匹配字符串开头的一个或多个空白字符 |
| `\s*$` | 匹配字符串末尾的一个或多个空白字符 |
| `^Help` | 如果 Help 出现在字符串开头，则匹配 Help |
| `[^Help]` | 匹配字符串中除单词 Help 中的字母外的任何单个字符（元字符 ^ 的另一种含义） |
| `\S{1,5}` | 至少一个，最多五个非空白字符（可打印字符） |
| `\d` | 一个数字 [0-9]（且 \D 是非数字，即 "[^0-9]"） |
| `\d{3}-\d{4}` | 7 位电话号码：555-1234 |
| `\b[mA-Z]\w+` | \b 表示单词边界；匹配 \bBuffer 但不匹配 StreamBuffer |

> **注意**
> 反斜杠也用于在 C++ 字符串中转义特殊字符，因此 C++ 字符串内的正则表达式字符串必须“双重反斜杠”——即每个 \\ 变为 \\\\，而要匹配反斜杠字符本身，则需要四个：\\\\\\\\。

> **注意**
> 如果编译器支持 C++0x，您可能希望对正则表达式使用原始字符串，以避免对反斜杠进行双重转义。

```
R"(The String Data \\ Stuff )"
R"delimiter(The String Data \\ Stuff )delimiter"
```

正则表达式还有更多内容，花时间学习它们非常值得。QRegExp 的文档是一个很好的起点；我们还推荐 [Fried98] 以深入探讨该主题。

与此同时，您可以使用 Nokia 的 Qt 示例来探索 QRegExp 的功能并测试您自己的正则表达式。代码位于 src/regex-tester。图 14.3 显示了运行程序的屏幕截图。

![](img/12fdd2321a174fc4308428425c32fe0d_474_0.png)

图 14.3 正则表达式测试器

### 14.3.2 正则表达式：电话号码识别

#### 14.3.2.1 问题

在几乎任何应用程序中，都需要一种简便但通用的方法来指定运行时输入数据必须满足的条件。例如：

- 在美国 `Address` 中，每个邮政编码可以有五位数字，后跟可选的短划线 (-) 和四位更多数字。
- 美国电话号码由十位数字组成，通常分组为 3+3+4，带有可选的括号和短划线，以及可选的初始 1。
- 美国州缩写必须来自 50 个批准缩写的集合。

如何以面向对象的方式对传入数据施加此类条件？

假设您想编写一个识别电话号码格式并能接受来自不同国家的各种电话号码的程序。您需要考虑以下几点：

- 对于任何美国/加拿大格式的号码，我们提取 AAA EEE NNNN，其中 A = 区号，E = 交换局代码，N = 号码。
- 这些已被标准化，因此每个部分都有固定长度。
- 对于其他国家的电话号码，¹ 假设必须有 CC MM（或 CCC MM），后跟 NN NN NNN 或 NNN NNNN，其中 C = 国家代码，M = 市政代码，N = 本地号码位数。
- 数字簇之间可能有短划线、空格或括号作为分隔符。
- 国家代码前可能有 + 或 00。

想象一下，您将如何使用 C++ 中可用的标准工具编写此程序。将需要为每种可能的格式编写冗长的解析例程。

## 示例 14.5 src/regexp/testphone.txt

```
src/regexp> ./testphone
Enter a phone number (or q to quit): 16175738000
validated: (US/Canada) +1 617-573-8000
Enter a phone number (or q to quit): 680111111111
validated: (Palau) +680 (0)11-11-611-111
Enter a phone number (or q to quit): 77788888888
validated: (Unknown - but possibly valid) + 777
(0)88-88-88-888
Enter a phone number (or q to quit): 86333333333
validated: (China) +86 (0)33-33-33-333
Enter a phone number (or q to quit): 962444444444
validated: (Jordan) +962 (0)44-44-44-444
Enter a phone number (or q to quit): 56777777777
validated: (Chile) + 56 (0)77-77-77-777
Enter a phone number (or q to quit): 3516666666666
validated: (Portugal) + 351 (0)66-66-666
Enter a phone number (or q to quit): 31888888888
validated: (Netherlands) + 31 (0)88-88-88-888
```

¹ 欧洲的电话号码情况非常复杂，专家们多年来一直致力于开发一个可行且为所有欧盟成员国所接受的系统。您可以通过访问此维基百科页面了解相关情况。[http://en.wikipedia.org/wiki/Telephone_numbers_in_Europe]

输入电话号码（或输入 q 退出）：20398478
未知格式
输入电话号码（或输入 q 退出）：2828262828282
未知格式
输入电话号码（或输入 q 退出）：q
src/regexp>

示例 14.6 是一种过程式 C 风格的解决方案，展示了如何使用 QRegExp 来处理此问题。

## 示例 14.6 src/regexp/testphoneread.cpp

```
[ . . . . ]
QRegExp filtercharacters ("[^\\s-+/()\\\\-]");
QRegExp usformat
 ("[\\/+\-]? [ )? ?\(?(\\d{3})\)? ?\\s-]? ?(\\d{3}) [\\s-]? ?(\\d{4})");
QRegExp genformat
 ("(00)?[ ( [3-9]\\d{1,2}) (\\d{2}) (\\d{7})\\s*");
QRegExp genformat2
 ("^\\d\\d\\d( /\\d{3})*");
QString countryName(QString code) {
 if (code == "31") return "Netherlands";
 else if (code == "351") return "Portugal";
 [ . . . ]
 // Add more codes as needed ...
 else return "Unknown - but possibly valid";
}
QString stdinReadPhone() {
 QString str;
 bool knownFormat=false;
 do {
 cout << "Enter a phone number (or q to quit): ";
 cout.flush();
 str = cin.readLine();
 if (str=="q")
 return str;
 str.remove(filtercharacters);
 if (genformat.exactMatch(str)) {
 QString country = genformat.cap(2);
 QString citycode = genformat.cap(3);
 QString rest = genformat.cap(4);
 if (genformat2.exactMatch(rest)) {
 knownFormat = true;
 QString number = QString("^%1-%2-%3$")
 .arg(genformat2.cap(1))
 .arg(genformat2.cap(2))
 .arg(genformat2.cap(3));
 str = QString("%1 %2 (%3)-%4").arg(countryName(country))
 .arg(country).arg(citycode).arg(number);
 }
 [...]
 if (!knownFormat) {
 cout << "Unknown format" << endl;
 }
 } while (not knownFormat);
 return str;
}

int main() {
 QString str;
 do {
 str = stdinReadPhone();
 if (str == "q")
 cout << "= validated: " << str << endl;
 } while (str != "q");
 return 0;
}
[...]
```

- 1. 从用户提供的字符串中删除这些字符。
- 2. 所有美国格式号码的国家代码为 1，并且有 3 + 3 + 4 = 10 位数字。这些数字组之间的空格、短划线和括号被忽略，但它们有助于使数字组可识别。
- 3. 欧洲的固定电话国家代码以 3 或 4 开头，拉丁美洲以 5 开头，东南亚和大洋洲以 6 开头，东亚以 8 开头，中亚、南亚和西亚以 9 开头。国家代码可能为 2 或 3 位长。本地电话号码通常有 2（或 3）+ 2 + 7 = 11（或 12）位数字。此程序不尝试解释城市代码。






- 4. 最后七位数字将按 2 + 2 + 3 排列。
- 5. 确保用户输入的电话字符串符合正则表达式，并从中提取适当的组件。返回格式正确的电话字符串。
- 6. 反复询问，直到获得有效号码。
- 7. 删除所有破折号、空格、括号等等。

在像这样的基于流的程序中，QRegExp 在用户输入并按下回车键后会检查用户的完整响应。无法阻止用户将不适当的字符输入到输入流中。

### 14.3.3 练习：正则表达式

- 1. 许多操作系统都自带一个相当不错的单词列表，各种程序使用它来检查拼写。在 *nix 系统上，单词列表通常（至少间接地）命名为 words。你可以在 *nix 系统上输入以下命令来定位该文件：

```
locate words | grep dict
```

将此命令的输出通过 grep 管道传输，可将输出缩减为仅包含字符串 "dict" 的行。

定位系统单词列表文件后，编写一个程序，从文件中读取行，并使用合适的正则表达式（如果不可能，则使用其他方法），显示所有满足以下条件的单词：

  - a. 以一对重复字母开头
  - b. 以 "gory" 结尾
  - c. 包含多于一对重复字母
  - d. 是回文
  - e. 由严格按字母顺序递增排列的字母组成（例如，knot）

如果在系统上找不到这样的合适单词列表，可以使用源代码包中的文件 src/downloads/canadian-english-small。2 如果尚未解压，需要使用命令 gunzip canadian-english-small.gz 将其解压。

- 2. 编写一个程序，使用正则表达式从 HTML 文件中提取超链接。超链接如下所示：

`<a href="http://www.web.www/location/page.html">The Label</a>`

对于输入文件中遇到的每个超链接，仅打印 URL 和标签，两者之间用制表符分隔。

请记住，可选空白字符可能出现在前面示例模式的不同部分。在包含超链接的各种不同网页上测试程序，并验证程序确实能捕获所有链接。

- 3. 你刚刚换了公司，想要重用之前为前公司编写的一些开源代码。现在需要重命名源代码中的所有数据成员。前公司希望数据成员命名如下：mVarName。然而，你的新公司希望它们命名如下：m_varName。使用 QDirIterator，并在每个访问文件的文本中执行替换，以便所有数据成员都符合新公司的编码标准。

## 14.4 正则表达式验证

类 QRegExpValidator 使用 QRegExp 来验证输入字符串。示例 14.7 展示了一个包含 QRegExpValidator 和一些输入小部件的主窗口类。

### 示例 14.7 src/validate/regeval/inputform.h

```
[ . . . ]

class RinpForm : public QWidget {
    Q_OBJECT

public:
    explicit RinpForm(QWidget* parent=0);
    void setupForm();

public slots:
    void computeResult();

private:
    QLineEdit* m_PhoneEntry;
    QLabel* m_PhoneResult;
    QString m_Phone;
    static QRegExp s_PhoneFormat;
};
[ . . . ]
```

我们从示例 14.6 借用了一个正则表达式，并用它来初始化示例 14.8 中的静态 QRegExp。程序从用户处获取电话号码，仅在号码有效时才显示它。请注意，参考第 14.1.1 节问题 3 [438] 中提出的问题，美国电话号码的初始 1- 是可选的。

### 示例 14.8 src/validate/regeval/inputform.cpp

```
[ . . . ]
QRegExp RegExpValidator::s_PhoneFormat(
    "\\([\\?2-1\\]?\\?\\?\\\\(\\d{3,3}\\)\\\\?\\\\|\\s-?\\\\(\\d{3,3}\\)\\\\|\\s-?\\\\(\\d{4,4}\\)"
);
RegExpForm::RegExpForm(QWidget* parent)
: QWidget(parent),
  m_PhoneEntry(new QLineEdit()),
  m_PhoneResult(new QLabel)
{
    setupForm();
    move(500, 500); /*Start in mid screen (approx). */
}

void RegExpForm::setupForm()
{
    [ . . . ]
    QRegExpValidator*
        phoneValid(new QRegExpValidator(s_PhoneFormat, this));
    m_PhoneEntry->setValidator(phoneValid);
    connect(m_PhoneEntry, SIGNAL(returnPressed()),
            this, SLOT(computeResult()));
}

void RegExpForm::computeResult()
{
    QString m_Phone = m_PhoneEntry->text();
    if (s_PhoneFormat.exactMatch(m_Phone)) {
        QString areacode = s_PhoneFormat.cap(2);
        QString exchange = s_PhoneFormat.cap(3);
        QString number = s_PhoneFormat.cap(4);
        m_PhoneResult->setText(QString("%1 %2-%3")
            .arg(areacode).arg(exchange).arg(number));
    }
}
[ . . . ]
```

QRegExpValidator 不允许输入会导致 Invalid 结果的字符。图 14.4 显示了运行中程序的屏幕截图。

![](img/12fdd2321a174fc4308428425c32fe0d_481_0.png)

图 14.4 电话号码验证器

QValidator 类提供了一种强大的机制来验证输入数据。Qt 提供了两个数值范围验证器和一个正则表达式验证器。如果无法通过数值范围或正则表达式进行验证，扩展和自定义 QValidator 以满足自定义条件并不困难。

## 14.5 子类化 QValidator

当验证用户输入的要求超出简单的数值范围检查或正则表达式验证时，可以通过从 QValidator 派生来定义自己的验证器类。对于下一个示例，我们将回文定义为忽略大小写、空白和标点符号后，正向和反向读取都相同的字符串。不幸的是，单个正则表达式无法确定任意大小的字符串是否为回文。示例 14.9 展示了 Palindrome，这是一个可用于验证给定字符串是否为回文的 QValidator。

### 示例 14.9 src/validate/palindrome/palindrome.h

```
#include <QValidator>
#include <QString>
class Palindrome : public QValidator {
Q_OBJECT
public:
explicit Palindrome(QObject* parent = 0);
QValidator::State validate(QString& input, int&) const;
};
```

QValidator 类有一个必须重写的方法 validate()，如示例 14.10 所示。它会创建给定字符串的小写副本 inpStr，并从中删除所有空白和标点符号。然后，它将 inpStr 与字符串 revStr 进行比较，revStr 包含相同的字符但顺序相反。

### 示例 14.10 src/validate/palindrome/palindrome.cpp

```
[ . . . ]
QValidator::State Palindrome::validate(QString& str, int& ) const {
    QString inpStr(str.toLower());
    QSkip skipchars("^_.,; :\\t");
    foreach(QChar ch, skipchars)
        inpStr = inpStr.remove(ch);    1
    QString revStr;    2
    for(int i=inpStr.length(); i > 0; --i)
        revStr.append(inpStr[i-1]);
    if(inpStr == revStr)
        return Acceptable;
    else
        return Intermediate;
}
```

- 1. 可以使用正则表达式更快地完成此操作。
- 2. 令人惊讶的是没有 reverse() 函数。

示例 14.11 定义了一个包含 QLineEdit 的小部件，用于测试验证器。

### 示例 14.11 src/validate/palindrome/palindromeform.h

```
[ . . . ]
class PalindromeForm : public QWidget {
    Q_OBJECT
public:
    PalindromeForm(QWidget* parent=0);
    QString getPalindrome();
public slots:
    void showResult();
    void again();
private:
    Palindrome* m_Palindrome;
    QLineEdit* m_LineEdit;
    QLabel* m_Result;
    QString m_InputString;
    void setupForm();
}
{ ... }
```

在示例 14.12 中，小部件已设置，并且 QLineEdit 上设置了 Palindrome 验证器。

### 示例 14.12 src/validate/palindrome/palindromeform.cpp

```
{ ... }
PalindromeForm::PalindromeForm(QWidget* parent) : QWidget(parent),
    m_Palindrome(new Palindrome),
    m_LineEdit(new QLineEdit),
    m_Result(new QLabel) {
    setupForm();
}

void PalindromeForm::setupForm() {
    setWindowTitle("Palindrome Checker");
    m_LineEdit->setValidator(m_Palindrome);
    connect(m_LineEdit, SIGNAL(returnPressed()),
            this, SLOT(showResult()));
    { ... }
}

void PalindromeForm::showResult() {
    QString str = m_LineEdit->text();
    int pos(0);
    if (m_Palindrome->validate(str,pos) == QValidator::Acceptable) {
        m_InputString = str;
        m_Result->setText("Valid Palindrome!");
    } else {
        m_InputString = "";
        m_Result->setText("Not a Palindrome!");
    }
}
{ ... }




图 14.5 显示了运行中应用程序的屏幕截图。

![](img/12fdd2321a174fc4308428425c32fe0d_484_0.png)

图 14.5 回文检查器

## 14.6 练习：验证与正则表达式

- 1. 设计一个地址表单，如图 14.6 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_484_1.png)

图 14.6 地址表单

当用户从组合框中选择一个国家时，程序必须在 stateEdit、zipEdit 和 phoneEdit QLineEdit 小部件上设置适当的验证器。此外，对话框标签应按以下方式更改：

- a. 美国：
  - 将 zipLabel 设置为 Zip。
  - 将 stateLabel 设置为 State。

- b. 加拿大：
  - 将 zipLabel 设置为 Postal Code。
  - 将 stateLabel 设置为 Province。
- c. 添加你选择的另一个国家，并配置适当的验证器。

确保永远不接受无效输入（也要禁用 OK 按钮）。当用户单击 Ok 时，关闭对话框并打印每个字段的值。如果愿意，可以从 handout/validation/addressform.ui 开始。

- 2. 国际标准书号（ISBN）是图书和其他出版物的编码系统。ISBN 有不同的尺寸（10 位和 13 位），并分解为识别语言组、出版商和书名的子字符串。此外，最右边的数字是校验码，它由其他数字计算得出，用于错误检测。

假设 ISBN-10 代码（包括校验码）如下所示：

```
d1d2d3 ... d9d10
```

然后以下等式必须成立：

```
(10*d1 + 9*d2 + 8*d3 + ... + 2*d9 + d10) % 11 = 0
```

如果校验码的所需值为 10，则在该位置使用字母 X。定义一个 qValidator，仅当 ISBN-10 代码具有正确的校验码时才接受它。你可以用 0-306-40615-2（有效）和 0-306-40615-5（无效）进行测试。

- 3. 查明（例如，从维基百科文章中）如何验证 ISBN-13 代码的校验码，并定义一个 qValidator，仅当其校验码正确时才接受它。

- 4. 你能制作一个可以同时处理 ISBN-10 和 ISBN-13 代码的单一 qValidator 吗（仅验证校验码）？

1 维基百科上有一篇有趣的文章 [维基百科 ISBN 条目](http://en.wikipedia.org/wiki/ISBN) 解释了该系统。http://en.wikipedia.org/wiki/ISBN

## 14.7 复习问题

- 1. 什么是输入掩码？输入掩码能为你做什么？

- 2. 什么是正则表达式？你可以用它做什么？

- 3. 什么是验证器？它用于什么？

- 4. 描述三种不同类型的验证器。

- 5. 什么是正则表达式元字符？元字符有四种：量词、字符集、组和锚点。给出每种类型的示例并解释它们的含义。

- 6. 你为什么想要扩展 qValidator？

# 解析 XML

本章演示了解析 XML 数据的三种不同方式：两种来自 Qt 的 XML 模块，另一种是来自 Qt 核心模块的新改进方式。这些示例展示了基于 SAX（简单 XML API）的解析事件驱动解析、基于 DOM（文档对象模型）的树式解析，以及基于 QXmlStreamReader 的流式解析。

XML 是可扩展标记语言的缩写。它是一种类似于 HTML（超文本标记语言）的标记语言，但语法更严格，且没有语义（即，标签没有关联的含义）。

XML 更严格的语法与 HTML 形成鲜明对比。例如：

- 每个 XML `<tag>` 必须有闭合标签 `</tag>`，或者是自闭合的，如：`<br />`。
- XML 标签区分大小写：`<tag>` 与 `<Tag>` 不相同
- 在 XML 文档中，不属于标签实际部分的字符 `>` 和 `<` 必须替换为它们的被动等效项 `&gt;` 和 `&lt;`，以避免混淆解析器。
- 此外，和号字符 (`&`) 必须出于同样的原因替换为其被动等效项 `&amp;`。

示例 15.1 是一个不符合 XML 规则的 HTML 文档。

### 示例 15.1 src/xml/html/testhtml.html

```
<html>
<head> <title> This is a title </title>

<!--- Unterminated <link> and <input> tags are commonplace
in HTML code: -->
<link rel="Saved&amp;Searches" title="oopdocbook"
href="buglist.cgi?cmdtype=runnamed&amp;name=cmdcmd-oopdocbook">
<link rel="Saved&amp;amp;Searches" title="queryj"
href="buglist.cgi?cmdtype=runnamed&amp;name=cmdcmd-queryj">
</head>
<body>
<p> This is a paragraph. What do you think of that?
HTML makes use of unterminated line breaks: <br>
And those do not make XML parsers happy. <br>

<ul>
<li> HTML is not very strict.
<li> An unclosed tag doesn't bother HTML parsers one bit.
</ul>

</body>
</html>
```

如果将 XML 语法与 HTML 元素语义相结合，我们将得到一种称为 XHTML 的语言。示例 15.2 展示了将示例 15.1 重写为 XHTML 的结果。

### 示例 15.2 src/xml/html/testxhtml.html

```
<!DOCTYPE xhtml >
<html>
<head>
<title> This is a title </title>
<!-- These links are now self-terminated: -->
<link rel="Saved&amp;amp;Searches" title="oopdocbook"
href="buglist.cgi?cmdtype=runnamed" />
<link rel="Saved&amp;amp;Searches" title="queryj"
href="buglist.cgi?namedcmd=queryj" />
</head>
<body>
<p> This is a paragraph. What do you think of that? </p>
```

```
<p>
Html self-terminating line breaks are ok: <br/>
They don't confuse the XML parser. <br/>
</p>

<ul>
<li> This is proper list item </li>
<li> This is another list item </li>
</ul>
</body>
</html>
```

XML 是一类可由人类和程序理解和编辑的文件格式。XML 已成为存储和交换 Web 应用程序数据的流行格式。它也是表示层次结构（树状）信息的自然语言，其中包括大部分文档。

许多应用程序（例如，Qt Designer、Umbrello、Dia）使用 XML 文件格式存储数据。Qt Designer .ui 文件使用 XML 来描述图形用户界面（GUI）中 Qt 小部件的布局。本书采用一种名为 Slacker's DocBook 的 XML 方言编写。1 它类似于 DocBook，2 是一种用于编写书籍的 XML 语言，但它添加了一些来自 XHTML 的简写标记和用于描述课件的自定义标记。

XML 文档由节点组成。元素是节点，形式如下：<tag>text of elements </tag>。开始标签可以包含属性。属性具有 name="value" 形式。相互嵌套的元素形成父子树结构。

### 示例 15.3 src/xml/sax/samplefile.xml

```
<section id="xmlintro">
<title> Intro to XML </title>
<para> This is a paragraph </para>
<ul>
<li> This is an unordered list item. </li>
<li c="textbook"> This only shows up in the textbook </li>
</ul>
<p> Look at this example code below: </p>
<include src="xmlsamplecode.cpp" mode="cpp"/>
</section>
```

[1] http://slackdoc.tigris.org
[2] http://www.docbook.org

在示例 15.3 中，`<ul>` 有两个 `<li>` 子元素，其父元素是 `<section>`。没有子元素的元素可以用 `/` 自终止，例如 `<include/>`。某些元素（如 `<section>` 和 `<include>`）具有属性。大多数解析器忽略额外的空白，但缩进嵌套元素可以使代码对人类更具可读性。

### 问题

![](img/12fdd2321a174fc4308428425c32fe0d_490_0.png)

`<section>` 有多少个直接子元素？

## XML 编辑器

有几种开源 XML 编辑器可用。在投资商业解决方案之前，我们鼓励你先试用一下。

- 1. jEdit™ 有一个运行良好的 XML 插件。（请务必启用 Sidekick）。
- 2. 对于 KDE 用户，有 quantra。像 Kdevelop 一样，它基于 kate（KDE 高级文本编辑器）。如果你习惯使用 emacs 按键，请务必获取这个 Kate 插件：ktexteditor-emacsextensions。

### 提示

免费工具 xmllint 用于检查 XML 文件中的错误非常方便。它会报告描述性错误消息（开始/结束标签不匹配、缺少字符等），并指出错误位置。它可以用于缩进或“美化打印”格式良好的 XML 文档。它还可以用于合并使用 XInclude 或外部实体引用的多部分文档——这两个功能不被 Qt XML 解析器支持。

## 15.1 Qt XML 解析器

XML 广泛用于程序之间的交换媒介，以及存储和传输层次结构数据的便捷方式。这意味着，对于每个生成 XML 输出的程序，必须有一个相应的程序来读取它并从中产生有意义的内容。例如：将 Umbrello 生成的 `.xmi` 文件转换为图形图表，将 Designer 生成的 `.ui` 文件转换为

1 http://www.jedit.org
2 http://quantra.kdewebdev.org/
3 http://www.kde-apps.org/content/show.php?content=21706





Widget on the screen, converting the .xml files produced by docbook to a .pdf file for printing or to a set of .html files for reading on the Web, and so on. To accomplish such a conversion requires the XML file to be parsed. Each of the applications mentioned has a way of parsing XML that uses SAX, DOM, or another XML parsing application programming interface (API). Some APIs, such as DOM and QXmlStreamWriter, have a higher level way of generating XML documents also.

## QXmlStreamReader 和 QXmlStreamWriter

As of Qt 4.3, there is another XML API: QXmlStreamReader and QXmlStreamWriter. These stream-based classes are available from QtCore and are recommended when writing new applications, because they provide more flexibility and better performance than the Qt XML module. An example using it to build element trees is coming up in Section 15.4.

Qt's XML module includes Qt implementations of two standard (cross-language) XML APIs:

SAX^6 specifies a parse event-driven API for a set of classes that enable low-level, sequential-access parsing for an XML document. It was originally developed in and intended for parsers written in Java. To utilize the SAX API, it is necessary to define callback functions that are passively called in response to various SAX events such as

- Start tag, end tag
- Character data (content)
- XML processing instructions (enclosed with <? and ?>)^7
- XML comments (enclosed with <!-- and -->)

SAX can process an XML file of almost any size. SAX parsing can proceed only in the forward direction, and SAX applications are expected to do their processing sequentially while the document is being parsed.

The DOM^8 is a standard API that can represent XML elements as objects (i.e., nodes) in a navigable tree structure. Because DOM loads the entire XML file into memory, the maximum file size document that an application can handle is limited by the amount of available RAM. DOM is especially suitable for applications that require random access (as opposed to sequential access) to the various parts of an XML document. It does not provide a way of handling parse errors or modifying elements, but it does provide an API for creating documents.

6 http://www.saxproject.org

7 A processing instruction is an XML node type that can occur anywhere in a document. It is intended to contain instructions to the application.

8 http://www.w3.org/DOM/

To use Qt's XML module, add the following line to your project file:

```
QT += xml
```

## 15.2 SAX 解析

When using SAX-style XML parsers, the flow of execution depends entirely on the data being read sequentially from a file or stream. This inversion of control means that tracing the thread of execution requires a stack to keep track of passive calls to callback functions. Furthermore, your code (overrides of virtual functions) will be called by parsing code inside the Qt library.

Invoking the parser involves creating a reader and a handler, hooking them up, and calling parse(), as shown in Example 15.4.

### EXAMPLE 15.4 src/xml/sax1/tagreader.cpp

```
#include "myhandler.h"

#include <QFile>
#include <QXmlInputSource>
#include <QXmlSimpleReader>
#include <QDebug>

int main(int argc, char **argv) {
    if ( argc < 2 ) {
        qDebug() << QString("Usage: %1 <xmlfile>").arg(argv[0]);
        return 1;
    }

    MyHandler handler;
    QXmlSimpleReader reader;
    reader.setContentHandler( &handler );
    for ( int i=1; i < argc; ++i ) {
        QFile xmlFile( argv[i] );
        QXmlInputSource source( xmlFile );
        reader.parse( source );
    }
    return 0;
}
```

1. The generic parser.
2. Hook the objects together.
3. Start parsing.

The interface for parsing XML is described in the abstract base class QXmlContentHandler. We call this a **passive interface** because it is not our own code that calls MyHandler methods. A QXmlSimpleReader object reads an XML file and generates parse events, to which it then responds by calling MyHandler methods. Figure 15.1 shows the main classes involved.

![](img/12fdd2321a174fc4308428425c32fe0d_493_0.png)

FIGURE 15.1 Abstract and Concrete SAX Classes

For the XML reader to provide useful information, it needs an object to receive parse events. This object, a **parse event handler**, must implement the interface specified by its abstract base class, so it can “plug into” the parser, as shown in Figure 15.2.

![](img/12fdd2321a174fc4308428425c32fe0d_493_1.png)

FIGURE 15.2 Plugin Component Architecture

The handler derives (directly or indirectly) from QXmlContentHandler. The virtual methods get called by the parser when it encounters various elements of the XML file during parsing. This is event-driven parsing: You do not call these functions directly. Example 15.5 shows a class that extends the default handler so that it can respond to parse events in the particular way required by your application.

### EXAMPLE 15.5 src/xml/sax1/myhandler.h

```
[ ... . ]
#include <QXmlDefaultHandler>
class QXmlString;
class MyHandler : public QXmlDefaultHandler {
public:
    bool startDocument();
    bool startElement( const QXmlString & namespaceURI,
                     const QXmlString & localName,
                     const QXmlString & qName,
                     const QXmlAttributes & atts );
    bool characters(const QXmlString & text);
    bool endElement( const QXmlString & namespaceURI,
                     const QXmlString & localName,
                     const QXmlString & qName );

private:
    QXmlString indent;
};
[ ... . ]
```

Functions that are called passively are often referred to as **callbacks**. They respond to events generated by the parser. The client code for MyHandler is the QXmlSimpleReader class, inside the Qt XML module.

> ### ContentHandler or DefaultHandler?
> QXmlContentHandler is an abstract class with many pure virtual functions, all of which must be overridden by a concrete derived class. Qt has provided a concrete class named QXmlDefaultHandler that implements the base class pure virtual functions as empty, do-nothing bodies. You can use this as a base class. Handlers derived from this class are not required to override all the methods but must override some to accomplish anything.

If you do not properly override each handler method that will be used by your application, the corresponding `QXmlDefaultHandler` method, which does nothing, is called instead. In the body of a handler function, you can

- Store the parse results in a data structure.
- Create objects according to certain rules.
- Print or transform the data in a different format.
- Do other useful things.

Example 15.6 contains the definition of a concrete event handler.

### EXAMPLE 15.6 src/xml/sax1/myhandler.cpp

```
[ . . . . ]
QTextStream cout(stdout);

bool MyHandler::startDocument() {
    indent = "";
    return TRUE;
}

bool MyHandler::characters(const QString& text) {
    QString t = text;
    cout << t.remove('\n');
    return TRUE;
}

bool MyHandler::startElement( const QString&,
                              const QString&, const QString& qName,
                              const QXmlAttributes& atts) {
    QString str = QString("%n%1\\%2").arg(indent).arg(qName);
    cout << str;
    if (atts.length()>0) {
        QString fieldName = atts.qName(0);
        QString fieldValue = atts.value(0);
        cout << QString(" (%2=%3)").arg(fieldName).arg(fieldValue);
    }
    cout << "{";
    indent += "   ";
    return TRUE;
}

bool MyHandler::endElement( const QString&,
                            const QString&, const QString& ) {
    indent.remove(0, 4);
    cout << " ]";
    return TRUE;
}

[ ... ]
```

1. We have omitted the names of the parameters that we don't use. This prevents the compiler from issuing “unused parameter” warnings.

The QXmlAttributes object passed into the startElement() function is a map used to hold the name = value attribute pairs that were contained in the XML elements.

As it processes the file, the parse() function calls characters(), startElement(), and endElement() as these events are encountered in the file. Whenever a string of ordinary characters is found between the beginning and end of a tag, it’s passed to the characters() function.

We ran this program on Example 15.3, and it transformed that document into Example 15.7, something that looks a little like LaTeX, another document format.

### EXAMPLE 15.7 src/xml/sax1/tagreader-output.txt

```
\section{id=xmlIntro} {
\title{ Into to XML }
\para{ This is a paragraph }
\ul{
   \li{ This is an unordered list item. }
   \li{c=textbook}{ This only shows up in the textbook } )
\p{ Look at this example code below: }
\include(src=xmlsamplecode.cpp){})
```

## 15.3 XML, Tree Structures, and DOM

The DOM is a higher-level interface for operating on XML documents. Working with and navigating through DOM documents is straightforward (especially if you are familiar with QObject children).

The main classes in DOM are shown in Figure 15.3. The function setContent() parses the file, after which the QDomDocument contains a structured tree consisting of



QDomNode 对象。每个 QDomNode 可能是 QDomElement、QDomAttr 或 QDomText 的实例。除根节点外，每个 QDomNode 都有一个父节点，根节点是 QDomDocument。每个节点都可以从父节点访问到。DOM 是组合模式的另一种应用。

![](img/12fdd2321a174fc4308428425c32fe0d_497_0.png)

图 15.3 QDom UML 模型

**注意**

QDom 类是围绕私有实现类的封装类。它们除了一个指针之外不包含任何数据。这使得可以按值传递 QDomNodes 给其他函数，这些函数可以更改被寻址的对象（通过添加属性或子节点或更改属性）。这使得 QDom 具有更类似 Java 的接口。

### 15.3.1 DOM 树遍历

Qt 提供对 XML 数据树的完全读写访问。节点可以通过一个与 QObject 接口相似但略有不同的接口进行导航。在底层，SAX 执行解析，DOM 定义一个内容处理程序，该处理程序在内存中创建对象树。所有客户端代码需要做的就是调用 setContent()，这会导致输入被解析并生成树。

示例 15.8 就地转换 XML 文档。树被操作后，它被序列化到 QTextStream，从而再次变得可保存和可解析。图 15.4 显示了本示例中使用的主要类。

### 示例 15.8 src/xml/domwalker/main.cpp

```cpp
int main(int argc, char *argv[]) {
    QApplication app(argc, argv);
    QString filename;
    if (argc < 2) {
        cout << "Usage: " << argv[0] << " < filename.xml" << endl;
        filename = "samplefile.xml";
    }
    else {
        filename = argv[1];
    }
    QFile f(filename);
    QString errorMsg;
    int errorline, errorColumn;
    QDomDocument doc("SlackerDoc");
    bool result = doc.setContent(&f, &errorMsg,
        &errorline, &errorColumn);
    QDomNode before = doc.cloneNode(true);
    Slacker slack(doc);
    QDomNode after = slack.transform();
    cout << QString("Before: ") << before << endl;
    cout << QString("After: ") << after << endl;
    QWidget * view = twinview(before, after);
    view->show();
    app.exec();
    delete view;
}
{ ... }
```

- 1. 将文件解析为 DOM 树，并将树存储在空文档中。
- 2. 深拷贝。
- 3. 将树发送到 slack。
- 4. 开始访问。
- 5. 创建一对由滑块分隔的 QTreeView 对象，使用 QDomDocuments 作为模型。

![](img/12fdd2321a174fc4308428425c32fe0d_499_0.png)

图 15.4 Domwalker 和 Slacker

Slacker 派生自 DomWalker，这是一个专门用于遍历 DOM 树的应用程序。

walkTree() 方法在示例 15.9 中定义，不包含指针或类型转换。QDom(Node | Element | Document | Attribute) 类型是智能指针。我们使用 QDomNode::toElement() 或 toXXX() 转换函数将 QDomNode“向下转型”为 QDomElement 或 QDomXXX。

### 示例 15.9 src/xml/domwalker/domwalker.cpp

```cpp
[ ... ]

QDomDocument DomWalker::transform() {
  walkTree(m_Doc);
  return m_Doc;
}

QDomNode DomWalker::walkTree(QDomNode current) {
  QDomNodeList dnl = current.childNodes();
  for (int i = 0; i < dnl.count(); i++) {
    walkTree(dnl.item(i));
    if (current.nodeType() == QDomNode::ElementNode) {
      QDomElement ce = current.toElement();
      return visit(ce);
    }
  }
  return current;
}
[ . . . . ]
```

- 1. 首先递归处理子节点。
- 2. 仅处理元素，其他节点保持不变。
- 3. 而不是进行类型转换。

**提示**

遍历树时，可以只使用 QDomNode 接口，但将 QDomNode“向下转型”为 QDomElement 会增加一些方便的函数，用于处理整个元素及其属性（这些属性本身也是 QDomNode 子对象）。

尽管在本示例中 QDomNode/QDomElement 对象是按值传递和返回的，但仍然可以通过临时副本更改底层 DOM 对象。通过接口技巧，QDom 对象看起来和感觉起来像 Java 风格的引用，内部持有指针，而不是实际数据。

Slacker 定义了如何将文档从一种 XML 格式转换为另一种。它是 DomWalker 的扩展，仅重写一个方法 visit()。在示例 15.10 中定义，该方法为每种元素定义了特殊规则。

### 示例 15.10 src/xml/domwalker/slacker.cpp

```cpp
[ . . . . ]
QDomElement Slacker::visit(QDomElement element) {
QString name = element.tagName();

QString cvalue = element.attribute("c", QString());
if (!cvalue.isNull()) {
element.setAttribute("condition", cvalue);
element.setAttribute("c", QString());
}
[ . . . . ]
if (name == "b") {
element.setAttribute("role", "strong");
element.setTagName("emphasis");
return element;
}
}
if (name == "li") {
    QDomNode parent = element.parentNode();
    QDomElement listItem = createElement("listitem");
    parent.replaceChild(listItem, element);
    element.setTagName("para");
    listItem.appendChild(element);
    return listItem;
}
[ . . . ]
```

- 1. 修改属性——任何 c 都变为 condition=
- 2. 此转换更有趣，因为我们将 <li> text </li> 替换为 <listitem><para> text </para></listitem>。
- 3. 删除 <li> 标签：用 listitem 替换它。
- 4. 就地修改标签名。

运行时，本示例会弹出一个类似图 15.5 的窗口，并排显示两个树视图，让我们检查转换前后的 XML 文档。

![](img/12fdd2321a174fc4308428425c32fe0d_501_0.png)

图 15.5 XML 树视图

### 15.3.2 使用 DOM 生成 XML

DOM 文档通常由解析器创建以表示来自输入流的 XML，但 DOM 也可以生成 XML 结构作为输出。通过 API 生成 XML 比打印格式化字符串更可取，因为 DOM 生成保证生成的文档可以再次被解析。

在图 15.6 中，DocbookDoc 是 QDomElements 的工厂。它派生自 QDomDocument，并专门用于创建 Docbook/XML 文档。

![](img/12fdd2321a174fc4308428425c32fe0d_502_0.png)

图 15.6 DocbookDoc

在本类的头文件中（如示例 15.11 所示），我们添加了一个 typedef 以提高可读性。在 DOM 标准中，所有 DOM 类都有简单的名称，例如 Node、Element、Document 和 Attribute。

### 示例 15.11 src/libs/docbook/docbookdoc.h

```cpp
[ . . . ]
typedef QDomElement Element;
```

1. 节省输入，并与 Java DOM 保持一致。

如示例 15.12 所示，您可以通过创建章节、部分和段落来构建文档。

### 示例 15.12 src/xml/dombuilder/zenflesh.cpp

```cpp
#include <iostream>
#include <docbook.h>

class ZenFlesh : public DocbookDoc {
  public: ZenFlesh();
};

ZenFlesh::ZenFlesh() :
  DocbookDoc("Zen Flesh, Zen Bones") {
    chapter("101 Zen Stories");
    section("A cup of tea");
    para("Nan-in served a cup of tea.");
    section("Great Waves");
    QDomElement p = para("O-nami the wrestler sat in meditation and "
      "tried to imagine himself as a bunch of great waves.");
    setRole(p, "remark");
    chapter("The Gateless Gate");
    formalpara("The Gateless Gate",
      "In order to enter the gateless gate, you must have ");
    bold("mindless mind.");
    section("Joshu's dog");
    para("Has a dog buddha nature or not?");
    section("Haykujo's Fox");
    QDomElement fp = formalpara("This is a special topic",
      "Which should have role= remark attribute");
    setRole(fp, "remark");
  }

int main() {
  QTextStream cout(stdout);
  ZenFlesh book;
  cout << book << endl;
}
```

构造函数生成一个 XML 格式的小书，经过美化打印后，可能如示例 15.13 所示。

### 示例 15.13 src/xml/zen.xml

```xml
<book>
<title>Zen Flesh, Zen Bones</title>
<chapter>
<title>101 Zen Stories</title>
<section>
<title>A cup of tea</title>
<para>Nan-in served a cup of tea.</para>
</section>
<section>
<title>Great Waves</title>
<para>
o-nami the wrestler sat in meditation and tried
to imagine himself as a bunch of great waves.
</para>
</section>
</chapter>
<chapter>
<title>The Gateless Gate</title>
<formalpara>
<title>The Gateless Gate</title>
In order to enter the gateless gate,
you must have a <emphasis role="strong">mindless mind</emphasis>
</formalpara>
<section>
<title>Joshu's dogs</title>
<para>Has a dog buddha nature or not?</para>
</section>
<section>
<title>Haykujo's Fox</title>
<formalpara role="remark">
<title>This is a special topic</title>
Which should have a role="remark" attribute
</formalpara>
</section>
</chapter>
</book>
```

此格式的优点是可以使用 xsltproc 和 Docbook/XSL 样式表 [docbookxsl] 轻松将其转换为 HTML¹（或 PDF、LaTeX）。示例 15.14 显示了生成 HTML 版本的调用。





### EXAMPLE 15.14 src/xml/zen2html

```
#!/bin/sh
# Translate zen.xml into index.html.
# Requires gnu xsltproc and docbook-xsl.
# DOCBOOK=/usr/share/docbook-xsl
xsltproc $DOCBOOK/html/docbook.xsl zen.xml
```

现在查看示例 15.15，其中创建了元素。每个主要的 Docbook 语言元素在 DocbookDoc 中都有对应的工厂方法。

### EXAMPLE 15.15 src/libs/docbook/docbookdoc.cpp

```
[ . . . ]

Element DocbookDoc::bridgehead(QString titleStr) {
 Element retval = createElement("bridgehead");
 Element titleBl = title(titleStr);
 currentParent.appendChild(retval);
 return retval;
}

Element DocbookDoc::title(QString name, Element parent) {
 Element retval = createElement("title");
 QDomText tn = createTextNode(name);
 retval.appendChild(tn);
 if (parent != Element())
 parent.appendChild(retval);
 return retval;
}

Element DocbookDoc::chapter(QString titleString) {
 Element chapter = createElement("chapter");
 title(titleString, chapter);
 documentElement().appendChild(chapter);
 currentParent = chapter;
 currentChapter = chapter;
 return chapter;
}

Element DocbookDoc::para(QString textstr) {
 QDomText tn = createTextNode(textstr);
 Element para = createElement("para");
 para.appendChild(tn);
 currentParent.appendChild(para);
 currentPara = para;
 return para;
}
```

此外，还有一些仅修改文本的字符级元素，如示例 15.16 所示。

### EXAMPLE 15.16 src/libs/docbook/docbookdoc.cpp

```
[ . . . ]
Element DocbookDoc::bold(QString text) {
QDomText tn = createTextNode(text);
Element emphasis = createElement("emphasis");
setRole(emphasis, "strong");
emphasis.appendChild(tn);
currentPara.appendChild(emphasis);
return emphasis;
}
void DocbookDoc::setRole(Element el, QString role) {
el.setAttribute("role", role);
}
```

由于每个 QDomNode 必须由 QDomDocument 创建，因此扩展 QDomDocument 以编写自己的 DOM 工厂是合理的。

根据正在创建的元素类型，DocbookDoc 将新创建的元素作为子元素添加到先前创建的元素中。

## 15.4 XML 流

QXmlStreamReader 和 QXmlStreamWriter 提供了用于读写 XML 的更快速、更强大的 API。它们也不属于 Qt 的 XML 模块——它们自 Qt 4.3 起已包含在 QtCore 中。

### 为什么不使用“标准” API？

DOM 虽然方便且标准，但内存和处理需求较高，本可以更简单。SAX 虽然速度快且相对内存高效，但由于解析期间需要创建某些标准结构，速度本可以更快，而且使用起来并不简单，因为它需要理解继承和纯虚函数才能正确使用。

Qt XML 模块中的接口基于 Java 标准的一部分接口，也可在其他语言中使用，因此如果你以前用过它们，很容易上手。但如果你已经了解它们，学习另一种 XML 解析 API（如本示例中的 API）也应该很容易。

QXmlStreamReader API 不会生成树结构。示例 15.17 展示了一个使用它来构建树结构的类。它本身就是一个 QStandardItemModel，并为每个树节点创建 QStandardItem 实例。

```
EXAMPLE 15.17 src/xml/streambuilder/xmltreemodel.h
[ ... ]
class XmlTreeModel : public QStandardItemModel {
    Q_OBJECT
public:
    enum Roles { LineStartRole = Qt::UserRole + 1,
                 LineEndRole};
    explicit XmlTreeModel(QObject *parent = 0);
    public slots:
    void open(QString fileName);
private:
    QXmlStreamReader m_streamReader;
    QStandardItem* m_currentItem;
};
[ ... ]
```

- 1 data() 的自定义角色

执行实际解析的代码如示例 15.18 所示。

```
EXAMPLE 15.18 src/xml/streambuilder/xmltreemodel.cpp
[ ... ]
void XmlTreeModel::open(QString fileName) {
    QFile file (fileName);
    if (file.open(QIODevice::ReadOnly)) {
        qDebug() << "Can't open file: " << fileName;
        abort();
    }

    m_streamReader.setDevice(file);
    while (!m_streamReader.atEnd()) {
        QXmlStreamReader::TokenType tt = m_streamReader.readNext();
        switch (tt) {
        case QXmlStreamReader::StartElement: {
            QString name = m_streamReader.name().toString();
            QStandardItem* item = new QStandardItem(name);
            item->setData(m_streamReader.lineNumber(),
                          LineStartRole);
            QXmlStreamAttributes attrs = m_streamReader.attributes();
            QStringList sl;
            sl << tr("Line# %1").arg(m_streamReader.lineNumber());
            foreach (QXmlStreamAttribute attr, attrs) {
                QString line = QString("%1=%2").arg(attr.name().toString())
                               .arg(attr.value().toString());
                sl.append(line);
            }
            item->setToolTip(sl.join("\n"));
            if (m_currentItem == 0)
                setItem(0, 0, item);
            else
                m_currentItem->appendRow(item);
            m_currentItem = item;
            break;
        }
        case QXmlStreamReader::Characters: {
            QString tt = m_currentItem->toolTip();
            tt.append("\n");
            tt.append(m_streamReader.text().toString());
            m_currentItem->setToolTip(tt);
            break;
        }
        case QXmlStreamReader::EndElement:
            m_currentItem->setData(m_streamReader.lineNumber(), LineEndRole);
            m_currentItem = m_currentItem->parent();
            break;
        case QXmlStreamReader::EndDocument:
            break;
        default:
            break;
        }
    }
}
```

- 1 超出作用域时自动关闭。
- 2 开始解析——可以使用任何 QIODevice。
- 3 自定义 data()
- 4 在模型中设置根项。
- 5 作为子项添加到当前项。
- 6 向上遍历树。

如果运行该示例，你可以看到左侧的 `QTreeView` 中填充了显示 XML 文件结构的元素，右侧是文本编辑器，类似于图 15.7。将鼠标悬停在树中的元素上会显示其中的文本，单击它会将文本编辑器的光标移动到文档中的相应位置。

![](img/12fdd2321a174fc4308428425c32fe0d_509_0.png)

图 15.7 TreeBuilder 示例

## 15.5 复习问题

- 1. 如果 XML 文件中有语法错误，如何确定原因和位置？
- 2. SAX 是一个事件驱动的解析器。它响应哪些类型的事件？
- 3. 比较 SAX 和 DOM 的异同。为什么会选择其中一个而不是另一个？
- 4. 如果你有一个 QDomNode，它实际上正在“指向”一个 QDomElement，如何获取对该 QDomElement 的引用？
- 5. 使用 QXmlStreamReader 相对于 SAX 有哪些优势？
- 6. 使用 QXmlStreamReader 相对于 DOM 有哪些优势？

# 更多设计模式

本章介绍了两类设计模式：创建型和结构型。

## 16.1 创建型模式

通过使用模式来管理对象创建，我们获得了灵活性，使得可以在运行时选择或更改创建或使用的对象类型，并管理对象删除，尤其是在大型软件系统中。正确管理对象的创建是管理代码层之间分离并确保在销毁时正确处置对象的重要组成部分。

在 C++ 中，工厂是一个程序组件，通常是一个类，负责创建对象。工厂的理念是将对象创建与对象使用分离。

工厂类通常具有一个函数，用于为新对象获取动态内存并返回指向该对象的（基类）指针。这种方法使得可以引入新的派生类型，而无需更改使用工厂的代码。

本节将讨论几种使用工厂的设计模式，并展示这些设计模式的示例。

当堆对象创建的责任被委托给虚函数时，我们称之为工厂方法。

通过将工厂方法设为纯 `virtual` 并编写具体的派生工厂类，基工厂类就变成了 **抽象工厂**。

**抽象工厂模式** 提供了一个接口，用于定义共享抽象特征但具体细节不同的工厂。客户端代码可以实例化特定的子工厂，然后使用抽象接口来创建对象。

通过强制执行**创建规则**来防止直接实例化类，我们可以迫使客户端使用工厂方法来创建所有实例。例如，有时可能需要限制某个类一次可以存在的对象数量。事实上，使用只能实例化一次的类非常常见。

**单例** 模式限制一个类，使其只能创建一个实例。这可以通过将其构造函数设为 `private` 或 `protected` 并提供一个 `instance()` 成员来实现，如果实例不存在则返回指向新实例的指针，如果已存在则返回指向该实例的指针。

我们在 8.3 节中已经见过并使用过一个单例。使用事件循环的 Qt 应用程序首先实例化一个 `QApplication`，创建一些其他对象，然后调用 `QApplication::exec()` 来启动事件循环。要在程序的其他地方引用该对象，可以使用 `qApp` 宏，它返回指向单例 `QApplication` 的指针。¹ 第 16.1.4 节进一步讨论了单例。

### 对象创建

考虑创建 `QObject` 派生类 `Customer` 实例的三种方式：

- `Customer* cl = new Customer(name);`
- `QMetaObject meta = Customer::staticMetaObject; Customer* cust = qobject_cast<Customer*>(meta.newInstance());`
- `Customer* cust = CustomerFactory::instance()->newCustomer(name);`

¹`QApplication` 派生自 `QCoreApplication`。当你包含 `<QApplication>` 时，你实际上包含了宏 `#define qApp (static_cast<QApplication*>(QCoreApplication::instance()))`。`QCoreApplication::instance()` 返回指向已定义实例的指针，如果未创建任何实例则返回 null。





在第一种情况中，类名在构造函数调用中被硬编码。对象将使用默认堆存储在内存中创建。客户端代码中硬编码的类名可能会限制代码的可重用性/灵活性。

在第二种情况中，调用了 QMetaObject::newInstance()。这是一个抽象工厂，由 moc 生成，并在每个 QMetaObject 派生类中被重写。newInstance() 返回指向 Customer 新实例的 QObject 指针。

在第三种情况中，Customer 对象通过名为 CustomerFactory::newCustomer() 的专用工厂方法间接构造。这个接口可能比 Qt 库更方便使用，但它只是另一个工厂的包装器。

在 QMetaObject::newInstance() 之前，有必要在工厂中编写 switch 语句来处理每个受支持的类。

### 16.1.1 抽象工厂

AbstractFactory 在示例 16.1 中定义，是一个简单的类。

```cpp
EXAMPLE 16.1 src/libs/dataobjects/abstractfactory.h
[ ... ... ]
class DBOJS_EXPORT AbstractFactory
{
public:
    virtual QObject* newObject (QString className,
                                QObject* parent=0) = 0;
    virtual ~AbstractFactory();
};
[ ... ... ]
```

newObject() 方法是纯虚函数，因此必须在派生类中被重写。示例 16.2 显示了从 AbstractFactory 派生的具体类。

```cpp
EXAMPLE 16.2 src/libs/dataobjects/objectfactory.h
[ ... ... ]
class DBOJS_EXPORT ObjectFactory : public AbstractFactory {
public:
    ObjectFactory();
    virtual QObject* newObject (QString className, QObject* parent=0);
protected:
    QHash<QString, QMetaObject*> m_knownClasses;
};
[ . . . . ]
```

1 在 Qt 4.5 中引入

> **QMetaObject::newInstance()**
> 
> 通过将构造函数标记为 Q_INVOKABLE，您可以使用 QMetaObject::newInstance() 创建 QObject 派生类的实例。QMetaObject::newInstance() 方法本身也是抽象工厂模式的另一个示例。

我们定义 ObjectFactory 使其知道如何创建两种具体类型。因为任何 QString 都可能被提供给 newObject()，ObjectFactory 会处理传入未知类的情况。在这种情况下，它返回指向通用 QObject 的指针，并将动态属性 className 设置为让其他函数（例如 XML 导出例程）知道该对象正在“冒充”另一个类的对象。

### EXAMPLE 16.3 src/libs/dataobjects/objectfactory.cpp

```cpp
[ . . . ]
ObjectFactory::ObjectFactory() {
    m_knownClasses["UsAddress"] = UsAddress::staticMetaObject;
    m_knownClasses["CanadaAddress"] = CanadaAddress::staticMetaObject;
}

QObject* ObjectFactory::newObject(QString className, QObject* parent) {
    QObject* retval = 0;
    if (m_knownClasses.contains(className)) {
        const QMetaObject& mo = m_knownClasses[className];
        retval = mo.newInstance();
        if (retval == 0) {
            qDebug() << "Error creating " << className;
            abort();
        }
    } else {
        qDebug() << QString("Generic QObject created for %1")
                 .arg(className);
        retval = new QObject();
        retval->setProperty("className", className);
    }
    if (parent != 0) retval->setParent(parent);
    return retval;
}
```

1 需要 Qt 4.5 或更高版本。

示例 16.4 展示了在 UsAddress 类构造函数中使用 Q_INVOKABLE 宏的示例。

### EXAMPLE 16.4 src/libs/dataobjects/address.h

```cpp
[ ... ]

class DBOJS_EXPORT UsAddress : public Address {
    Q_OBJECT
public:
    Q_PROPERTY( QString State READ getState WRITE setState );
    Q_PROPERTY( QString Zip READ getZip WRITE setZip );
    explicit Q_INVOKABLE UsAddress( QString name=QString(), QObject* parent=0 )
        : Address(name, parent) {}

protected:
    static QString getPhoneFormat();

public:
    [ ... ]

private:
    QString m_State, m_Zip;
};
```

### 16.1.2 抽象工厂和库

现在考虑两个库，libdataobjects 和 libcustomer，每个库都有自己的（具体）对象工厂，如图 16.1 的 UML 图所示。

CustomerFactory 在示例 16.5 中定义，扩展了 ObjectFactory 的功能。

![](img/12fdd2321a174fc4308428425c32fe0d_516_0.png)

图 16.1 库和工厂

### EXAMPLE 16.5 src/libs/customer/customerfactory.h

```cpp
[ ... ]
class CUSTOMER_EXPORT CustomerFactory :
    public QObject, public ObjectFactory {
public:
    static CustomerFactory* instance();  // 1
    Customer* newCustomer(QString name, QObject* parent=0);  // 2
    Address* newAddress(QString countryType = "USA", QObject* parent=0);
private:
    CustomerFactory(QObject* parent=0);
};
[ ... ]
```

- 1. 单例工厂方法。
- 2. 常规工厂方法；不需要类型转换。

CustomerFactory 从 ObjectFactory 继承创建 Address 对象的能力。此外，它知道如何创建 Customer 对象。CustomerFactory 只需从构造函数中向 ObjectFactory::m_knownClasses 添加一些 QMetaObjects（这之所以可能是因为该容器是受保护的）。基类 newObject() 方法足够智能，可以处理 Customer 添加的类，前提是它们在该容器中被正确注册。

### EXAMPLE 16.6 src/libs/customer/customerfactory.cpp

```cpp
CustomerFactory::CustomerFactory(QObject* parent) : QObject(parent) {
    m_knownClasses["Customer"] = Customer::staticMetaObject;
    m_knownClasses["CustomerList"] = Customer::staticMetaObject;
}
```

### 16.1.3 qApp 和单例模式

如前所述，单例模式是一种专用工厂，用于希望限制创建的实例数量或类型的情况。

在示例 16.7 中定义的 CustomerFactory::instance() 方法是单例工厂的一个示例。在需要时它会创建一个对象，但仅在首次调用该方法时创建。在后续调用中，它始终返回指向同一对象的指针。

### EXAMPLE 16.7 src/libs/customer/customerfactory.cpp

```cpp
CustomerFactory* CustomerFactory::instance() {
    static CustomerFactory* retval = 0;
    if (retval == 0) retval = new CustomerFactory(qApp);
    return retval;
}
```

1 确保当 QApplication 退出时，此对象及其所有子对象都被清理。

在处理堆对象时，重要的是不要留下内存泄漏。您可以利用 QObject 的父子关系来在这方面提供帮助。

如前所述，qApp 是指向 QApplication 单例实例的指针，该实例大概是在 main() 中创建的。QApplication 实例的存在时间正好与应用程序运行时间一致。

### 为什么不使用静态父对象？

如果将堆对象的父对象设为静态 QObject，则该对象的子对象将在 QApplication 销毁后被销毁。除非有充分理由，否则程序不应在 QApplication 销毁后对 QObjects 做任何事情——包括对象清理。多文件应用程序中不同文件的静态对象以链接器依赖的顺序销毁。该销毁顺序可能导致意外的副作用（例如，终止时出现段错误）。有关更多详细信息，请参见第 8.6 节。

### 16.1.4 使用工厂的好处

工厂模式的好处之一是，我们可以在池中管理创建的对象（重用可重用的对象）。

间接对象创建也使得可以在运行时决定创建哪个类的对象。这使得可以在不更改客户端代码的情况下“插入”替换类。第 16.2 节展示了一个方法示例，该方法使用工厂对象根据 XML 文件的内容创建连接的、客户端定义的对象树。在 src/libs/metadata/abstractmetadataloader.h 中，还有另一个工厂方法示例，它以这种方式管理 MetaDataLoader 的单例实例，从而使编写可以在派生元数据加载器之间切换而不会导致代码中断的程序变得容易。

## 库和插件

构建大型系统时，最好设计库来包含共享某些共同特性或需要一起使用的类。大型应用程序通常使用多个库中的组件，一些由开发团队提供，一些由第三方开发者提供（例如，来自 Nokia 的 Qt）。只有库类的公共接口会出现在重用者的客户端代码中。库设计者应该能够更改库类的实现而不会破坏客户端代码。

插件是一组集成的软件组件，为较大的应用程序添加特定功能。插件的一个示例是 Adobe Flash Player，它使各种网络浏览器能够显示某些类型的视频。良好的插件支持使用户能够自定义应用程序的功能。许多库通过发布接口并记录如何实现它们，来实现外部类的“插入”。库可以通过提供工厂基类来促进此类插件类的创建，根据需要可以从中派生专用工厂类。





工厂方法（或一般的间接对象创建）的另一个好处是，它可以强制对象在构造函数之后进行初始化，包括调用虚函数。

## 构造函数中的多态性

在构造函数执行完毕之前，对象不被视为“完全构造”。对象的虚指针在构造函数执行结束之前不会指向正确的虚函数表。因此，从构造函数中对 this 的方法调用无法使用多态性！

在对象初始化期间需要任何多态行为时，都需要使用工厂方法。示例 16.8 演示了此问题。

### 示例 16.8 src/ctorpoly/ctorpoly.cpp

```cpp
#include <iostream>
using namespace std;
class A {
public:
A() {
cout << "in A ctor" << endl;
foo();
}
virtual void foo() {
cout << "A's foo()" << endl;
}
};
class B: public A {
public:
B() {
cout << "in B ctor" << endl;
}
void foo() {
cout << "B's foo()" << endl;
}
};
class C: public B {
public:
C() {
cout << "in C ctor" << endl;
}
void foo() {
cout << "C's foo()" << endl;
}
}
int main() {
C* cptr = new C;
cout << "After construction is complete." << endl;
cptr->foo();
return 0;
}
```

其输出如示例 16.9 所示。

### 示例 16.9 src/ctorpoly/ctorpoly-output.txt

```
src/ctorpoly> ./a.out
in A ctor
A's foo()
in B ctor
in C ctor
After construction is complete:
C's foo()
src/ctorpoly>
```

请注意，在构造新 C 对象时调用了 foo() 的错误版本。第 22.1 节更详细地讨论了虚函数表。

### 16.1.5 练习：创建型模式

- 1. 完成 Address、Customer 和 CustomerList 类的实现。

应用我们在第 7.4.1 节中讨论的想法来编写 CustomerWriter 类。请确保使用 Customer 和 Address 的 q_PROPERTY 特性，以便如果更改 Customer 的实现，CustomerWriter 类不需要重写。

请记住，Address 对象作为 Customer 对象的子对象存储。以下是您可以考虑使用的一种输出格式：

```
Customer {
  Id=3438
  DateEstablished=2004-02-01
  Type=Corporate
  objectName=Bilbo Baggins
  UsAddress (
    Line1=52 Shire Road
    Line2=Suite 6
    City=Brighton
    Phone=1234567890
    State=MA
    Zip=02201
    addressName=home
  )
}
```

如果使用 Dataobject::toString() 函数，还存在另一种可能性。

- 2. 编写一个 CustomerReader 类，该类通过重用我们提供的 CustomerFactory 类来创建所有新对象。

编写 CustomerListWriter 和 CustomerListReader 类，用于序列化和反序列化 Customer 对象列表。在这里，您可以重用多少 CustomerWriter/Reader 代码？

编写客户端代码来测试您的类。

## 16.2 备忘录模式

本节将 QMetaObjects 与 SAX2 解析器相结合，展示如何编写一个通用的 XML 编码/解码工具，该工具适用于具有定义良好的 q_properties 和子对象的 Qobjects。这为我们提供了一个结合 Meta-Object 模式与备忘录模式的示例。并且，由于 XML 和 QObjects 都可以表示层次结构，这些想法还与组合模式和抽象工厂模式相结合，以保存和加载多态对象的整个树。

本节的目标是为多种不同类型的类开发序列化器和反序列化器，其中编码和解码由感知 QMetaObject 的方法处理，这些方法与模型的逻辑分离。

要将 QObjects 的树编码和解码为 XML，我们必须定义一个映射方案。这样的映射不仅必须捕获 QObject 的属性、类型和值，还必须捕获对象与其子对象、每个子对象与其所有子对象之间的现有关系，等等。

XML 元素的父子关系自然映射到 QObject 的父对象和子对象。这些关系定义了一个树结构。

您可能记得，XML 和 QObject 已经使用组合模式来支持对象的树状层次结构。图 16.2 显示了 Customer 和 CustomerList，两者都派生自 QObject。我们在此使用组合模式，将 QObject 的子对象映射到 XML 中的相应子元素。

![](img/12fdd2321a174fc4308428425c32fe0d_522_0.png)

### 图 16.2 CustomerList UML

示例 16.10 显示了存储 CustomerList 数据所需的 XML 格式示例。

### 示例 16.10 src/xml/proplist/children/customerlist.xml

```xml
<object class="CustomerList" name="Customers" >
<object class="Customer" name="Simon" >
<property name="Name" type="QString" value="Simon" />
<property name="Date" type="QDate" value="1963-11-22" />
<property name="LuckyNumber" type="int" value="834" />
<property name="State" type="QString" value="WA" />
<property name="Zip" type="QString" value="12345" />
<property name="FavoriteFood" type="QString" value="Donuts" />
<property name="FavoriteDrink" type="QString" value="YooHoo" />
</object>
<object class="Customer" name="Raja" >
<property name="Name" type="QString" value="Raja" />
<property name="Date" type="QDate" value="1969-06-15" />
<property name="LuckyNumber" type="qint" value="662" />
<property name="State" type="QString" value="AZ" />
<property name="Zip" type="QString" value="54321" />
<property name="FavoriteFood" type="QString" value="Mushrooms" />
<property name="FavoriteDrink" type="QString" value="Jolt" />
</object>
</object>
```

如果输入文件中包含此类信息，则可以完全重建不仅属性及其类型，而且 CustomerList 中 QObjects 之间的父子关系的树结构。

### 16.2.1 导出到 XML

> **备忘录模式**
> 
> 当对象的内部状态被捕获并外部化，以便以后可以恢复时，这就是备忘录模式的一个实现。

示例 16.11 展示了一个反射的递归 toString()，它为对象的每个属性构建字符串，然后遍历对象的子对象，递归地对每个子对象调用 toString()。

### 示例 16.11 src/libs/dataobjects/qobjectwriter.cpp

```cpp
[ . . . ]
QString ObjectWriter::
toString(const QObject* obj, int indentLevel) const {
    QStringList result;
    QString indentspace;
    indentspace.fill(' ', indentLevel * 3 );
    QString className = obj->metaObject()->className();
    QString objectName = obj->objectName();
    QStringList propnames = propertyNames(obj);

foreach (const QString &propName, propnames) {
    if (propName == "objectName") continue;
    QVariant qv = obj->property(propName.toAscii());

    if (propName == "className") {
        className = qv.toString();
        continue;
    }
    const QMetaObject* meta = obj->metaObject();
    int idx = meta->indexOfProperty(propName.toAscii());
    QMetaProperty mprop = meta->property(idx);

    result <<
        QString("%1 <property name=\"%2\" type=\"%3\" value=\"%4\" />")
        .arg(indentspace).arg(propName).
        arg(qv.typeName()).arg(mprop.toString(qv, mprop));
}
/* Query over QObjects */
if (m_children) {
    QList<QObject*> childlist =
        qFindChildren<QObject*>(obj, QString());

    foreach (const QObject* child, childlist) {
        if (child->parent() != obj) {
            //
            qDebug() << "This is not my child!!";
            continue;
        }
        if (child != 0) {
            result << toString(child, indentLevel+1);
        }
    }
}

result.insert (0, QString("%1<object class=\"%2\" name=\"%3\" >")
    .arg(indentspace).arg(className).arg(objectName));
result << QString("%1</object>\n").arg(indentspace);
return result.join("\n");
}
[ . . . ]
```

示例 16.11 展示了一个 toString()，它使用 Qt 的属性和 QMetaObject 功能来反射类。在迭代过程中，它将每一行追加到 QStringList 中。

迭代完成后，`<object>` 将被关闭。然后通过调用 `QStringList::join("\n")` 快速生成返回的 `QString`。

### 16.2.2 使用抽象工厂导入对象

![](img/12fdd2321a174fc4308428425c32fe0d_525_0.png)

### 先决条件

- 第 15.2 节

导入例程比导出例程更复杂，并且具有一些有趣的特性。

- 它使用 SAX 解析器解析 XML。
- 根据输入，它创建对象。
- 必须从文件中的信息重建对象的数量和类型及其父子关系。

示例 16.12 显示了 `QObjectReader` 的类定义。

### 示例 16.12 src/libs/dataobjects/qobjectreader.h

```cpp
[ . . . ]
#include "dobjs_export.h"
#include <QString>
#include <QStack>
#include <QQueue>
#include <QXmlDefaultHandler>

class AbstractFactory;
class DOBJS_EXPORT QObjectReader : public QXmlDefaultHandler {
public:
    explicit QObjectReader (AbstractFactory* factory=0) :
        m_Factory(factory), m_Current(0) { }
    explicit QObjectReader (QString filename, AbstractFactory* factory=0);
    void parse(QString text);
    void parseFile (QString filename);
    QObject* getRoot ();
    ~QObjectReader ();
};
```



```
// callback methods from QXmlDefaultHandler
bool startElement( const QString& namespaceURI,
                   const QString& name,
                   const QString& qualifiedName,
                   const QXmlAttributes& attributes );
bool endElement( const QString& namespaceURI,
                 const QString& localName,
                 const QString& qualifiedName );
bool endDocument( );

private:
    void addCurrentToQueue( );
    AbstractFactory* m_Factory;
    QObject* m_Current;
    QQueue<QObject*> m_ObjectList;
    QStack<QObject*> m_ParentStack;
};
```

图 16.3 展示了示例中各个类之间的关系。

![](img/12fdd2321a174fc4308428425c32fe0d_526_0.png)

图 16.3 QObjectReader 及其相关类

QObjectReader 派生自 QXmlDefaultHandler，后者是 QXmlSimpleReader 的一个插件。AbstractFactory 是 QObjectReader 的一个插件。创建 QObjectReader 时，必须为其提供 ObjectFactory 或 DataObjectFactory 的具体实例。

QObjectReader 现在与其能够创建的特定对象类型完全分离。要将其与你自己的类型一起使用，只需为它们从 AbstractFactory 派生一个工厂即可。

在阅读从其构建对象的代码时（从示例 16.13 开始），请牢记示例 16.10 中的 XML 输出文件。

### 示例 16.13 src/libs/dataobjects/qobjectreader.cpp

```
[ . . . ]

bool QObjectReader::startElement( const QString&,
    const QString& elementName, const QString&,
    const QXmlAttributes& atts ) {
    if (elementName == "object") {
        if (m_Current == 0)
            m_ParentStack.push(m_Current);
        QString classname = atts.value("class");
        QString instancename = atts.value("name");
        m_Current = m_Factory->newObject(classname);
        m_Current->setObjectName(instancename);
        if (!m_ParentStack.empty()) {
            m_Current->setParent(m_ParentStack.top());
        }
        return true;
    }
    if (elementName == "property") {
        QString fieldType = atts.value("type");
        QString fieldName = atts.value("name");
        QString fieldValue = atts.value("value");
        QVariant qv = QVariant(fieldValue);
        m_Current->setProperty(fieldName.toAscii(), qv);
    }
    return true;
}
```

- 无需为未使用的参数命名。
- 如果已位于 `<object>` 内部。
- 将先前的当前对象压入栈中。
- ParentStack 的栈顶，或先前的当前对象，应为我的父对象。

当 SAX 解析器遇到 XML 元素的起始标签时，会调用 startElement()。该函数的参数包含创建对象所需的所有信息。在 startElement() 和匹配的 endElement() 之间遇到的所有其他对象都是 m_Current 的子对象。当到达 endElement() 时，对象即“完成”，如示例 16.14 所示。

### 示例 16.14 src/libs/dataobjects/qobjectreader.cpp

```
[ . . . ]
bool QObjectReader::endElement( const QString& ,
                                const QString& elementName,
                                const QString& ) {
    if (elementName == "object") {
        if (!m_ParentStack.empty())
            m_Current = m_ParentStack.pop();
        else {
            addCurrentToQueue();
        }
    }
    return true;
}
```

QObjectReader 使用抽象工厂来执行实际的对象创建。回调函数 newObject( QString className ) 创建一个可以容纳 className 中描述的所有属性的对象。ObjectFactory 为其拥有 QMetaObject 的类型创建正确类型的对象。对于其他类，它创建一个常规 QObject，但通过设置其 className 动态属性来尝试“模拟”该类型。要支持你自己的类型，可以编写一个具体的派生工厂，将正确的字符串映射到 QMetaObject。

## 16.3 外观模式

> 使用外观模式的类为子系统中的一组接口提供“统一的接口。外观定义了一个更高级别的接口，使子系统更易于[且更安全]地使用。”[Gamma95] 当类接口过于复杂，难以有效使用（因使用不当而导致难以调试的错误）或不符合你更大框架的编程风格时，应使用外观。外观的另一种用途是将使用特定库的代码与应用程序的其余部分分开，以减少库间依赖。外观是一个（或一组）具有清晰简单接口的类，它封装并隐藏了一组复杂的类和/或函数。两种密切相关的设计模式是包装器和适配器，且一种模式的某些示例可能被证明是另一种模式的示例。

许多核心 Qt 类都是围绕原生类的外观，这些原生类在不同平台上的使用方式不同，或内部实现要复杂得多。例如，QString 是围绕可增长的隐式共享字符数组的包装器。QWidget 是围绕原生小部件的包装器，而 QThread、QFile、QProcess 和 QSqlDatabase 都是围绕不同平台上实现可能差异很大的底层库的包装器。仅通过 Qt API 使用它们，你的代码即可在所有平台上运行。

从重用接口困难的类中获得的经验，可以为设计优雅、友好且实用的自有类接口提供宝贵的动力。在本示例中，我们讨论一个用于多媒体元数据系统的 Qt 包装器。

一个 **多媒体** 文件包含音频和/或视频内容：音效、音乐、图形图像、动画、电影等等。**元数据** 是描述多媒体文件的音频或视频内容的信息。元数据通常被称为标签数据，或者简称为标签。

**多媒体** 文件通常将元数据存储在包含媒体的同一文件中。媒体播放器可以使用标签信息显示当前正在播放或排队播放的选定内容的相关信息（例如，标题、艺术家、流派等）。它还可用于组织文件集合或创建播放列表。

有许多库可用于从文件中读取元数据。本书早期版本使用 `id3lib`，但该库不再受支持。现在有 `Phonon`，它是在 Qt 4.4 中添加的。`Phonon` 支持更多文件格式，但在 Windows 上与 MP3 配合使用效果不佳，并且只读取标签数据而不写回。还有 **TagLib 1.6**，这是一个类似于 `id3lib` 但支持现代文件格式，并且可在 Windows、Linux 和 Mac OS/X 上构建的库。TagLib 被许多开源工具使用，例如 Amarok 和 kid3。

我们以这种方式组织代码，以便在应用程序中轻松在 `Phonon` 和 TagLib 之间切换。图 16.4 显示了 `MetaDataLoader` 和 `MetaDataValue` 如何协同工作，在我们的应用程序和所使用的底层元数据库之间提供一个外观。如果我们想要一种在程序中动态选择其中一种的方法（可能取决于所使用的平台或文件格式），我们可以进一步将 phononmetadata 和 filetagger 打包为插件。

![](img/12fdd2321a174fc4308428425c32fe0d_530_0.png)

图 16.4 MetaDataLoader 和 MetaDataValue

MetaDataValue（如示例 16.15 所示）是用于处理元数据值的基类接口。

### 示例 16.15 src/libs/metadata/metadatavalue.h

```
[ ... ]
class METADATEXPORT MetaDataValue {
public:

	friend METADATEXPORT QTextStream& operator<< (QTextStream& os,
								 const MetaDataValue& mdv);
	friend METADATEXPORT QTextStream& operator>> (QTextStream& is,
								 MetaDataValue& mdv);
	friend METADATEXPORT QDataStream& operator<< (QDataStream& os,
								 const MetaDataValue& mdv);
	friend METADATEXPORT QDataStream& operator>> (QDataStream& is,
								 MetaDataValue& mdv);
	friend METADATEXPORT bool operator==(const MetaDataValue&v1,
										 const MetaDataValue&v1);
```






```
[ ... ]
virtual QString fileName() const;
virtual Preference preference() const;
virtual QString genre() const;
virtual QString artist() const;
virtual QString albumTitle() const;
virtual QString trackTitle() const;
virtual QString trackNumber() const;
virtual QImage image() const;
virtual QTime trackTime() const;
virtual QString trackTimeString() const;
virtual QString comment() const;
[ ... ]
protected:
bool m_isNull;
QUrl m_Url;
QString m_TrackNumber;
QString m_TrackTitle;
QString m_Comment;
Preference m_Preference;
QString m_Genre;
QString m_Artist;
QTime m_TrackTime;
QString m_AlbumTitle;
QImage m_Image;
};
Q_DECLARE_METATYPE(MetaDataValue);
[ ... ]
```

- 1 将其添加到 QVariant 类型系统中。

## 示例 16.16 src/libs/metadata/abstractmetadataloader.h

```
[ ... ]
namespace Abstract {
class METADATAEXPORT MetaDataLoader : public QObject {
Q_OBJECT
public:
explicit MetaDataLoader(QObject *parent = 0)
    : QObject(parent) {}

static MetaDataLoader *instance();
virtual MetaDataLoader *clone(QObject *parent = 0) = 0;
virtual ~MetaDataLoader();
virtual const QStringList &supportedExtensions() = 0;
virtual void get(QStringList path) = 0;
virtual void get(QStringList path) = 0;
virtual bool isRunning() const = 0;

public slots:
    virtual void cancel() = 0;

signals:
    void fetched(const MetaDataValue & mdv);
    void progressValueChanged(int);
    void progressRangeChanged(int, int);
    void finished();
};

#endif // AMETADATALOADER_H
```

AbstractMetaDataLoader（如示例 16.16 所示）具有一个简单的非阻塞 get() 方法，该方法会立即返回。它会发出 fetched(MetaDataValue) 信号，该信号可以连接到另一个对象的槽，例如 PlayListModel。示例 16.17 展示了用于 TagLib 的具体 MetaDataLoader。

## 示例 16.17 src/libs/filetagger/metadataloader.h

```
[ ... ]

class FILETAGGER_EXPORT MetaDataLoader
    : public Abstract::MetaDataLoader {

Q_OBJECT

public:
    typedef Abstract::MetaDataLoader SUPER;
    explicit MetaDataLoader(QObject *parent = 0);
    static MetaDataLoader *instance();
    virtual ~MetaDataLoader() {}

    const QStringList &supportedExtensions();
    MetaDataLoader* clone(QObject *parent);
    void get(QStringList path);
    void get(QStringList path);
bool isRunning() const { return m_running; }
public slots:
void cancel();
private slots:
void checkForWork();
private:
bool m_running;
bool m_canceled;
int m_processingMax;
QStringList m_queue;
QTimer m_timer;
};
[ ... ]
```

示例 16.18 展示了 checkForWork() 方法，该方法在循环中执行其操作。它调用 qApp->processEvents() 以使 GUI 在此类长时间运行的循环中保持响应。

## 示例 16.18 src/libs/filetagger/metadataloader.cpp

```
TagLib::MetaDataLoader::MetaDataLoader(QObject *parent) :
SUPER(parent) {
m_processingMax = 0;
m_running = false;
qDebug() << "TagLib::MetaDataLoader created.",
connect(this, SIGNAL(finished()), this, SLOT(checkForWork()),
Qt::QueuedConnection);
}

void TagLib::MetaDataLoader::get(QString path) {
m_queue << path;
m_timer.singleShot(2000, this, SLOT(checkForWork()));
}

void TagLib::MetaDataLoader::checkForWork() {
MetaDataFunctor functor;
if (m_queue.isEmpty() && !m_running) {
m_processingMax = 0;
return;
}
if (m_running) return;
m_running = true;
m_canceled = false;
QStringList sl = m_queue;
m_queue = QStringList();
m_processingMax = sl.length();
emit progressRangeChanged(0, m_processingMax);
for (int i = 0; i < m_processingMax; ++i) {
    if (m_canceled) break;
    emit fetched(functor(sl[i]));
    emit progressValueChanged(i);
    qApp->processEvents();
}
m_running = false;
emit finished();
}
```

- 1 允许 GUI 处理事件（并传递我们的信号）。

在示例 16.19 中，可以找到实际的 TagLib 代码。我们将其放在一个仿函数中，因为这最初打算用于 QtConcurrent 算法。经过一些测试后，我们发现该仿函数不是线程安全的，因此现在我们从循环中按顺序调用它。TagLib 类型与 Qt 类型之间的所有转换都在此处完成。客户端无需关心数据是如何获取的或使用了哪个字符串库，可以继续使用来自 libmetadata 的 MetaDataValue 接口。

## 示例 16.19 src/libs/filetagger/metadataloader.cpp

```
[ . . . ]
MetaDataValue MetaDataFunctor::operator()(QString path) {
    using namespace TagLib;
    MetaDataValue retVal;
    FileRef f(path.toLocal8Bit().constData());
    const Tag *t = f.tag();
    Q_ASSERT(t != NULL);
    retVal.setFileName(path);
    retVal.setTrackTitle(toQString(t->title()));
    retVal.setArtist(toQString(t->artist()));
    retVal.setAlbumTitle(toQString(t->album()));
[ . . . ]
QTime time(0, 0, 0, 0);
const AudioProperties *ap = f.audioProperties();
time = time.addSecs(ap->length());
retVal.setTrackTime(time);
return retVal;
}
```

在使用 MetaDataValue 参数通过排队连接发出信号之前，必须调用 qRegisterMetaType<MetaDataValue>("MetaDataValue")。这是因为在底层，另一个实例正由 QMetaType::construct() 动态创建。

## 16.4 复习问题

- 1. 创建型模式如何帮助管理对象销毁？
- 2. 属性如何帮助你编写更通用的写入器？
- 3. 抽象工厂如何帮助你编写更通用的读取器？
- 4. 哪些 Qt 类是外观模式的实现？解释为什么它们是外观或包装器。

### 16.4.1 出发点

- - 尝试为新类型的 InputField 构思另一个可能希望添加到 QVariant 的 UserType。
- - 关于使用元对象对 moc 和对象封送的进一步讨论，可在 Qt Quarterly 中找到。³

³ http://doc.trolltech.com/qq/qq14-metatypes.html

# 并发

QProcess 和 QThread 提供了两种并发方法。本章讨论如何创建和与进程及线程通信，并提供监控和调试它们的技术。

## 17.1 QProcess 和进程控制

QProcess 是一个方便的（且跨平台）类，用于启动和控制其他进程。它派生自 QObject，并充分利用信号和槽，以便更轻松地与其他 Qt 类“连接”。

现在考虑一个启动进程并查看其持续运行输出的简单示例。¹ 示例 17.1 显示了从 QProcess 派生的简单类的定义。

* tail -f 命令会持续运行，显示追加到文件中的所有内容，对于查看运行中进程的日志文件内容很有用。

## 示例 17.1 src/logtail/logtail.h

```
[ . . . ]
#include <QObject>
#include <QProcess>
class LogTail : public QProcess {
    Q_OBJECT
public:
    LogTail(QString fn = QString());
    ~LogTail();
signals:
    void logString(const QString &str);
public slots:
    void logOutput();
};
[ . . . ]
```

QProcess 可以使用 start() 函数启动² 另一个进程。新进程是子进程，当父进程终止时也会终止。³ 示例 17.2 显示了 LogTail 类的构造函数和析构函数的实现。

## 示例 17.2 src/logtail/logtail.cpp

```
[ . . . ]
LogTail::LogTail(QString fn) {
    connect(this, SIGNAL(readyReadStandardOutput()),
            this, SLOT(logOutput()));
    QStringList argvv;
    argvv << "-f" << fn;
    start("tail", argvv);
}
LogTail::~LogTail() {
    terminate();
}
```

² 凸显跨平台 QProcess API 价值的是，一个进程启动另一个进程的机制在两大主流操作系统系列中差异很大。有关在 ‘nix 系统中如何处理的更多信息，请参阅 Wikipedia 文章 Fork (http://en.wikipedia.org/wiki/Fork_(operating_system))。Microsoft Windows 的方法在 Spawn (http://en.wikipedia.org/wiki/Spawn_(computing)) 中有所描述。

³ 也可以使用 startDetached() 启动一个在父进程死亡后仍可存活的进程。





- 1. 当有输入就绪时，调用此槽。
- 2. tail -f filename.
- 3. 立即返回，此时有一个子进程正在运行，"附加"到此进程。当此进程退出时，子 tail 进程也将终止。
- 4. 尝试终止此进程。

子进程可以被视为一个顺序 I/O 设备，具有两个预定义的输出通道，分别代表两个独立的数据流：`stdout` 和 `stderr`。父进程可以使用 `setReadChannel()` 选择输出通道（默认是 `stdout`）。当子进程的选定通道上有数据可用时，将发出信号 `readyReadStandardOutput()`。然后父进程可以通过调用 `read()`、`readLine()` 或 `getChar()` 读取其输出。如果子进程启用了标准输入，父进程可以使用 `write()` 向其发送数据。

示例 17.3 展示了槽 `logOutput()` 的实现，该槽连接到信号 `readyReadStandardOutput()` 并使用 `readAllStandardOutput()`，因此它只关注 `stdout`。

### 示例 17.3 src/logtail/logtail.cpp

```
[ ... ... ]

// tail sends its output to stdout.
void LogTail::logOutput() {
    QByteArray bytes = readAllStandardOutput();
    QStringList lines = QString(bytes).split("\n");
    foreach (QString line, lines) {
        emit logString(line);
    }
}
}
```

- 1. 每当有输入可读时调用的槽。

使用信号消除了对读取循环的需求。当没有更多输入可读时，将不再调用该槽。信号和槽使并发代码更易于阅读，因为它们隐藏了代码的事件处理和分发。示例 17.4 给出了一些客户端代码。

### 示例 17.4 src/logtail/logtail.cpp

```
[ . . . ]

int main (int argc, char *argv[]) {
    QApplication app(argc, argv);
    QStringList al = app.arguments();
    QTextEdit textEdit;
    textEdit.setWindowTitle("Debug");
    textEdit.setWindowTitle("logtail demo");
    QString filename;
    if (al.size() > 1) filename = al[1];
    LogTail tail(filename);
    tail.connect (&tail, SIGNAL(logString(const QString&)),
                  &textEdit, SLOT(append(const QString&)));
    textEdit.show();
    return app.exec();
}
```

- 1. 创建对象并启动进程。

此应用程序会在指定的日志文件中出现行时将其追加到 QTextEdit。为了演示 LogTail 应用程序，您需要一个文本文件，该文件在添加行时会不断增长，例如某种活动日志文件。如果找不到这样的文件，可以使用 top 等工具创建一个，top 是典型 *nix 主机上可用的实用程序。通常，top 在没有命令行参数的情况下，会生成一个纯文本、格式化的屏幕，按资源使用量降序列出当前使用最多系统资源的 25 个运行进程。显示以系统使用规格摘要开始，整个显示每隔几秒更新一次。top 会一直运行，直到被用户终止。在本示例中，我们使用命令行参数启动 top：

- -b，将其置于批处理模式，以便我们可以重定向其输出
- -d 1.0，指定更新之间的秒数
- > topolog，将输出重定向到文件 topolog
- &，将 top 作为后台进程运行

之后，在结果文件上运行 logtail 示例：

```
top -b -d 1.0 > topolog &
./logtail topolog
```

图 17.1 是运行中的程序截图。

![](img/12fdd2321a174fc4308428425c32fe0d_540_0.png)

图 17.1 LogTail 使用中

演示将运行直到被终止，之后您还必须终止 `top` 作业，其作业号和进程 ID 在启动后立即显示。使用 `bash` 时，只需作业号（*1）即可终止该作业。

```
src/logtail> top -b -d 1.0 > toplog &
[1] 24209
src/logtail> ./logtail toplog
[> logtail was terminated here. ]
QProcess: Destroyed while process is still running.
src/logtail> kill 24209
src/logtail>
```

### 17.1.1 进程和环境

**环境变量**是 <name, value> 字符串对，可以非常轻松地存储在映射或哈希表中。变量名必须是合法的标识符，按惯例，它通常不包含小写字母。每个运行中的进程都有一个**环境**，由一组环境变量组成。大多数编程语言都支持获取和设置这些变量的方法。

一些环境变量，我们是

- 1. **PATH**，用于搜索可执行文件的目录列表（Windows 上还包括动态链接库 (DLL)）。
- 2. **HOME**，您的主目录位置。
- 3. CPPLIBS，本书源示例中 C++ 库的安装位置。
- 4. HOSTNAME (*nix) 或 COMPUTERNAME (win32)，通常会给出您的计算机名称。
- 5. USER (*nix) 或 USERNAME (Win32)，通常会给出当前登录的用户 ID。

环境变量及其值通常由父进程设置。依赖特定变量或值的程序通常不可移植，但以某种方式依赖于其父进程。变量提供了一种在进程之间通信信息的便捷跨语言机制。

操作系统 shell 使用户能够为进程及其未来的子进程设置环境变量。以下是一些示例。

- Microsoft Windows 桌面—开始 -> 设置 -> 系统 -> 高级 -> 环境变量，类似于图 17.2。
- Microsoft 命令提示符—set VARIABLE=value 和 echo %VARIABLE%。另请参见较新版本 Windows 中的 setx 命令。
- bash 命令行—export VARIABLE=value 和 echo $VARIABLE

![](img/12fdd2321a174fc4308428425c32fe0d_541_0.png)

图 17.2 Windows 环境变量

* http://www.distancecomp sci.com/dist/

大多数编程语言也支持获取和设置环境变量，如下所示。

- C++ / Qt：`QProcess::environment()` 和 `setEnvironment()`。
- Python：`os.getenv()` 和 `os.putenv()`
- Java：`ProcessBuilder.environment()`
- C：来自 `<cstdlib>` 的 `getenv()` 和 `putenv()`（参见附录 B，“标准头文件”）

更改环境不会影响已经运行的其他进程。环境在进程创建时从父进程继承。

您运行的任何程序很可能在进程树中位于几层深处。

这是因为典型的桌面操作系统环境由许多并发运行的进程组成。在图 17.3 中，缩进级别指示父子关系。处于相同缩进级别的进程是兄弟进程（即同一父进程的子进程）。图 17.3 显示了在典型 KDE/Linux 系统上运行的进程的生命周期和父子关系，而环境示例是从 konsole 运行的。

![](img/12fdd2321a174fc4308428425c32fe0d_542_0.png)

图 17.3 KDE/Linux 进程层次结构

每当程序 A 运行程序 B 时，A 就是 B 的父进程。B 在创建时继承（A 环境的副本）。从 B 内部对 B 环境的更改仅影响 B 及其未来的子进程，并且对 A 始终不可见。

示例 17.5 演示了传递给 setenv() 的值会传播到其子进程。

### 示例 17.5 src/environment/setenv.cpp

```
#include <QCoreApplication>
#include <QTextStream>
#include <QProcess>
#include <QCoreApplication>
#include <QTextStream>
#include <QStringList>
#include <cstdlib>

class Fork : public QProcess {
public:
    Fork(QStringList argv = QStringList() ) {
        execute("environment", argv);
    }
    ~Fork() {
        waitForFinished();
    }
};

QTextStream cout(stdout);
int main(int argc, char* argv[]) {
    QCoreApplication qca(argc, argv);
    QStringList al = qca.arguments();
    al.removeAt(0);
    bool forkAt = contains("-f*");
    if(forkAt) {
        int i = al.indexOf("-f*");
        al.removeAt(i);
    }

    QStringList extraVars;
    if (al.count() > 0) {
        setenv("PENGUIN", al.first().toAscii(), true);
    }

    cout << " HOME=" << getenv("HOME") << endl;
  }
```



cout << " PWD=" << getenv("PWD") << endl;
cout << " PENGUIN=" << getenv("PENGUIN") << endl;
if (fork) {
Fork f;
}
}
```

1 以子进程方式运行此同一应用程序。

运行此程序时，输出如下：

```
src/environment> export PENGUIN=tux
src/environment> ./environment -f
HOME=/home/lazarus
PWD=src/environment
PENGUIN=tux
HOME=/home/lazarus
PWD=src/environment
PENGUIN=tux
src/environment> ./environment -f opus
HOME=/home/lazarus
PWD=src/environment
PENGUIN=opus
HOME=/home/lazarus
PWD=src/environment
PENGUIN=opus
src/environment> echo $PENGUIN
tux
src/environment>
```

### 17.1.2 Qconsole：在 Qt 中编写 Xterm

命令行 shell 从用户处读取命令并打印输出。在本示例中，我们有一个 QTextEdit，用于显示另一个正在运行的进程的输出，这里是 bash，即大多数 *nix 系统（Windows 上为 cmd）的默认命令行 shell 解释器。QProcess 是一个模型，表示一个正在运行的进程。图 17.4 显示了 Qconsole 的截图，这是我们针对命令行 shell 的首个图形用户界面（GUI）尝试。

1 作者们对 Qconsole 的发音存在小小的分歧。两种选择似乎是 "Chon-sole"（采用标准中文音译惯例，如 Qing）和 "Khonsol"（采用标准阿拉伯语音译，如 Qatar）。

![](img/12fdd2321a174fc4308428425c32fe0d_545_0.png)

### 图 17.4 Qconsole

由于它连接信号与槽并处理用户交互，`qconsole` 被视为 **控制器**。由于它派生自 `QMainWindow`，因此也包含一些视图代码。图 17.5 中的 UML 图显示了该应用程序中类之间的关系。

![](img/12fdd2321a174fc4308428425c32fe0d_545_1.png)

### 图 17.5 Qconsole UML：模型和视图

示例 17.6 显示了 `qconsole` 的类定义。

```
EXAMPLE 17.6 src/qconsole/qconsole/qconsole.h

[ ... ]
class Qconsole : public QMainWindow {
    Q_OBJECT
public:
    Qconsole();
public slots:
    void execute();
    void showOutput();
private:
    QTextEdit* m_Log;
    QLineEdit* m_InputArea;
    QProcess* m_Shell;
};
[ . . . ]
```

示例 17.7 展示了构造函数如何建立 Qconsole 的结构及其组件之间的重要连接。

### 示例 17.7 src/qconsole/qconsole1/qconsole.cpp

```
{ . . . }

Qconsole::Qconsole() {
    m_Log = new QTextEdit();
    m_Log->setReadOnly(true);
    setCentralWidget(m_Log);

    m_InputArea = new QLineEdit();
    QDockWidget* qdw = new QDockWidget("Type commands here");
    qdw->setWidget(m_InputArea);
    addDockWidget(Qt::BottomDockWidgetArea, qdw);
    connect(m_InputArea, SIGNAL(returnPressed()),
            this, SLOT(execute()));

    m_Shell = new QProcess(this);
    m_Shell->setReadChannelMode(QProcess::MergedChannels);
    connect(m_Shell, SIGNAL(readyReadStandardOutput()),
            this, SLOT(showOutput()));
}

#ifdef Q_OS_WIN
    m_Shell->start("cmd", QStringList(), QIODevice::ReadWrite);
#else
    m_Shell->start("bash", QStringList("-i"), QIODevice::ReadWrite);
#endif

}
```

- 1 合并 stdout 和 stderr。
- 2 以交互模式运行 bash。

每当 Shell 输出任何内容时，Qconsole 都会将其发送到 QTextEdit。每当用户按下 Enter 键时，Qconsole 都会获取 QLineEdit 中的任何文本并将其发送到 Shell，Shell 将其解释为命令，如示例 17.8 所示。

### 示例 17.8 src/qconsole/qconsole/qconsole.cpp

```
[...]
void Qconsole::showOutput() {
    QByteArray bytes = m_Shell->readAllStandardOutput();
    QStringList lines = QString(bytes).split("\n");
    foreach (QString line, lines) {
        m_Log->append(line);
    }
}

void Qconsole::execute() {
    QString cmdStr = m_InputArea->text() + "\n";
    m_InputArea->setText("");
    m_Log->append(cmdStr);
    QByteArray bytes = cmdStr.toUtf8();
    m_Shell->write(bytes);
}
}
```

- 1. 当输入就绪时调用的槽函数
- 2. 8 位 Unicode 转换格式
- 3. 将数据发送到 Shell 子进程的 stdin 流中

示例 17.9 显示了启动此应用程序的客户端代码。

### 示例 17.9 src/qconsole/qconsole/qconsole.cpp

```
[...]
#include <QApplication>

int main(int argc, char* argv[]) {
    QApplication app(argc, argv);
    Qconsole qon;
    qon.show();
    return app.exec();
}
```

### 17.1.3 带键盘事件的 QConsole

在前一个示例中，QConsole 有一个用于用户输入的独立小部件。为了获得更真实的控制台体验，用户应能够直接在命令输出窗口中键入命令。为了实现这一点，QConsole 需要捕获键盘事件。第一步是重写 QObject 基类的 eventFilter() 方法，如示例 17.10 所示，这是修订后的类定义。

### 示例 17.10 src/qconsole/keyevents/qconsole.h

{ ... }
class QConsole : public QMainWindow {
    Q_OBJECT
public:
    QConsole();
public slots:
    void execute();
    void showOutput();
    bool eventFilter(QObject *o, QEvent *e);
protected:
    void updateCursor();
private:
    QTextEdit m_UserInput;
    QTextEdit* m_Log;
    QProcess* m_Shell;
};
{ ... }

如第 8.3 节所述，事件是派生自 QEvent 的对象。在应用程序上下文中，这样的 QEvent 与一个 QObject 关联，该 QObject 是其预期接收器。接收对象有一个处理程序来处理事件。eventFilter 检查 QEvent 并确定是否允许由预期接收器处理它。我们为修订后的 QConsole 应用程序提供了一个 eventFilter() 函数，可用于过滤来自 m_Log（一个扩展的 QTextEdit）的键盘事件。QConsole（一个扩展的 QMainWindow）是这些事件的预期接收器。该函数的实现如示例 17.11 所示。

### 示例 17.11 src/qconsole/keyevents/qconsole.cpp

```
[ . . . ]

bool Qconsole::eventFilter(QObject * o, QEvent * e) {
    if (e->type() == QEvent::KeyPress) {
        QKeyEvent * k = static_cast<QKeyEvent*>(e);
        int key = k->key();
        QString str = k->text();
        m_UserInput.append(str);
        updateCursor();
        if ((key == Qt::Key_Return) || (key == Qt::Key_Enter)) {
#ifdef Q_WS_WIN
            m_UserInput.append(QChar(0x000A));
#endif
            execute();
            return true;
        }
        else {
            m_Log->insertPlainText(str);
            return true;
        }
    }
    return false;
}
```

- 1 Windows 进程需要回车 + 换行，而不仅仅是回车。
- 2 我们已处理该事件。这会阻止其他小部件看到它。
- 3 不要触碰该事件。

按下 Enter 键时，会调用成员函数 `execute()`，以便将命令字符串发送到 shell 并重置。示例 17.12 显示了这两个函数的实现。

### 示例 17.12 src/qconsole/keyevents/qconsole.cpp

```
[ . . . ]

void Qconsole::updateCursor() {
    QTextCursor cur = m_Log->textCursor();
    cur.movePosition(QTextCursor::End, QTextCursor::KeepAnchor);
    m_Log->setTextCursor(cur);
}

void Qconsole::execute() {
    QByteArray bytes = m_UserInput.toUtf8();
    m_Shell->write(bytes);
    m_UserInput = "";
}
```

剩下要做的就是在 `m_Logw`（即要捕获其事件的小部件）上调用基类函数 `installEventFilter()`。这在构造函数中完成，如示例 17.13 所示。

### 示例 17.13 src/qconsole/keyevents/qconsole.cpp

```
[ . . . ]
Qconsole::Qconsole() {
    m_Logw = new QTextEdit;
    setCentralWidget(m_Logw);
    m_Logw->installEventFilter(this);
    m_Logw->setLineWrapMode(QTextEdit::WidgetWidth);
    m_Shell = new QProcess();
    m_Shell->setReadChannelMode(QProcess::MergedChannels);
    connect(m_Shell, SIGNAL(readyReadStandardOutput()),
        this, SLOT(showOutput()));
#ifdef Q_MS_WIN
    m_Shell->start("cmd", QStringList(), QIODevice::ReadWrite);
#else
    m_Shell->start("bash", QStringList("-i"), QIODevice::ReadWrite);
#endif
}
```

- 1 拦截发送到 QTextEdit 的事件。

### 17.1.4 练习：QProcess 和进程控制

- 1. 此版本的 `Qconsole` 未正确处理退格键。添加一个事件处理程序，以便对退格键做出正确响应。
- 2. 修改 `Qconsole` 以在单独的选项卡中支持多个同时运行的终端。





3. 根据 NIST，即美国国家标准与技术研究院：

哈希函数接收二进制数据（称为消息），并生成一个紧凑的表示形式（称为消息摘要）。加密哈希函数是为实现特定安全属性而设计的哈希函数。联邦信息处理标准 180-2《安全哈希标准》规定了计算五种加密哈希函数的算法：SHA-1、SHA-224、SHA-256、SHA-384 和 SHA-512。

对于任何给定的数据块，良好的加密哈希函数必须可靠地生成本质上唯一的摘要；也就是说，使用该函数，没有其他数据块会产生相同的摘要。哈希是单向操作；也就是说，通常无法逆转该过程并从摘要中生成数据块。

安全密码可以通过仅存储每个密码的摘要来处理。当用户登录并输入密码时，该字符串会立即被哈希，并将生成的摘要与存储的摘要进行比较。如果匹配，则用户已通过验证。否则，登录不成功。**用户的密码永远不会被存储，并且仅在内存中存在足够长的时间来计算其摘要。**

Qt 有一个名为 QCryptographicHash 的类，它提供哈希函数来计算给定 QByteArray 的加密哈希。从 Qt 4.7 开始，支持 SHA-1、MD4 和 MD5 算法。

- a. 编写一个简单的应用程序，接受两个命令行参数：要哈希的字符串和指定要使用的算法的参数。该应用程序应将生成的摘要发送到标准输出。例如：

```
crhash "my big secret" md5
```

这将导致输出由“二进制”数据组成的摘要。

- b. 使用部分 (a) 中的 crhash 应用程序作为独立进程，编写一个管理俱乐部会员数据的应用程序，包括用户 ID、密码、电子邮件地址、街道地址、城市、州、邮政编码和电话号码。密码应仅作为摘要存储。确保正确序列化俱乐部会员数据。

## 17.2 QThread 和 QtConcurrent

在 Qt 出现之前，跨平台线程通常不适用于 C++ 开源开发者，因为线程是相对较新的概念，并且在每个操作系统中处理方式不同。现在，线程在大多数操作系统和许多现代编程语言中都可以找到。多核处理器也变得非常普遍，因此同一进程的线程可以由现代操作系统调度在不同核心上运行。

Qt 的线程模型允许对线程进行优先级设置和控制。QThread 提供了一个低级类，可用于显式创建长期运行的线程。

QtConcurrent 是一个命名空间，提供用于编写并发软件的更高级类和算法。该命名空间中的一个重要类是 QThreadPool，它是一个管理线程池的类。每个 Qt 应用程序都有一个 QThreadPool::globalInstance()，其建议的最大线程数在大多数系统上默认为核心数量。

使用 QtConcurrent 的函数式 map/filter/reduce 算法（这些算法将函数并行应用于容器中的每个项目），你可以编写一个程序，该程序通过将处理分发到线程池管理的线程中，自动利用系统的多核。或者，你可以使用 QRunnable 作为命令模式的基类，并使用 QtConcurrent::run() 调度工作。在这些情况下，你不需要显式创建线程或直接管理它们——你可以简单地将工作片段描述为具有正确接口的对象。

![](img/12fdd2321a174fc4308428425c32fe0d_552_0.png)

### 为什么使用线程？

有时，使用线程为软件增加的复杂性可能会超过性能收益。如果程序受 I/O 限制，那么将 CPU 工作分布到多个线程中不太可能在程序的整体性能上显示出明显改善。但是，如果有大量可提前进行的计算，并且有空闲核心，线程可以提高性能。

### 线程准则

一般来说，可以避免使用线程，而是使用 Qt 事件循环结合 QTimers、非阻塞 I/O 操作、信号和短周期循环。此外，你可以在主线程的长时间运行循环中调用 QApplication::processEvents()，以便在执行该工作时 GUI 保持响应。

对于驱动动画，建议使用 QTimer、QTimeLine 或动画框架。这些 API 不需要创建额外的线程。它们允许你从动画代码访问 GUI 对象，并且不会干扰 GUI 的响应性。

如果你有 CPU 密集型工作要做，并希望将其分布到多个核心上，可以将工作分解为 QRunnables，并通过遵循以下建议使其线程安全：

- 尽可能使用 QtConcurrent 算法将 CPU 密集型计算分布到多个线程中，而不是编写自己的 QThread 代码。
- 不要从主线程以外的任何线程访问 GUI（这包括任何 QWidget 派生类、QPixmap 和其他特定于显卡的类）。这包括读取访问，例如查询输入到 QLineEdit 中的文本。
- 在其他线程中处理图像时，请使用 QImage 而不是 QPixmap。
- 不要从主线程以外的任何线程调用 QDialog::exec() 或创建 QWidget 或 QIODevice 子类。
- 使用 QMutex、QReadWriteLock 或 QSemaphore 防止多个线程同时访问关键变量。
- 在具有多个 return 语句的函数中使用 QMutexLocker（或 QReadLocker、QWriteLocker），以确保函数从任何可能的执行路径释放锁。
- 创建 QObject 的线程（也称为其线程亲和性）负责执行该 QObject 的槽。
- 如果 QObject 具有不同的线程亲和性，则不能将它们链接为父子关系。
- 线程通过直接或间接从 run() 调用 QThread::exec() 进入事件循环。
- 使用 QApplication::postEvent() 发布事件，或使用排队的信号/槽连接，都是跨线程通信的安全机制，但要求接收线程处于事件循环中。
- 请务必对跨线程连接的信号/槽参数中使用的每种类型调用 qRegisterMetaType()。

### 17.2.1 线程安全和 QObjects

可重入方法是指可以被多个线程同时调用的方法，前提是该方法的两次调用不会尝试引用相同的数据。线程安全方法是指可以被多个线程在任何时间同时调用的方法，因为任何共享数据都以某种方式（例如，通过 QMutex）受到保护，免受同时访问。如果类的所有非静态函数都是可重入或线程安全的，则该类是可重入或线程安全的。

在特定线程中创建的 QObject“属于”或与该线程具有亲和性。它的子对象也必须属于同一线程。Qt 禁止存在跨越线程的父子关系。

- QObject::thread() 返回其所有者线程，即其亲和性。
- QObject::moveToThread() 将其移动到另一个线程。

```
moveToThread(this)
```

因为 QThread 是 QObject，并且在需要额外线程进行处理时会创建 QThread，因此你可能会认为一个代表另一个是可以理解的。但是，直到调用 QThread::exec() 时才会实际创建额外线程，这使问题变得混乱。

请记住，每个 QThread 作为 QObject，与其创建线程具有亲和性，而不是与其启动的线程具有亲和性。

正因为如此，有些人说 QThread 不是线程本身，而是该线程的管理器。你也可以这样思考。实际上，QThread 是底层线程 API 的包装器，并通过基于 java.lang.Thread 的 API 来管理单个线程。

这意味着，当信号连接到此 QThread 的槽时，槽的处理是在创建线程中完成的，而不是在受管理的线程中。

有些程序修改了 QThread 的定义，使其代表它管理的线程并在其受管理的线程中执行其槽。此类程序使用一种变通方法：从 QThread 的构造函数中调用 moveToThread(this)。此变通方法的主要问题是，它未定义线程退出后发布到该对象的事件应如何处理。

本文更详细地讨论了该问题，并指出尽管文档和 Qt 本身的一些旧示例使用此方法，但现在不再推荐。一方面，当受管理的线程终止时，事件和信号会发生什么是未定义的。另一方面，它混淆了 QThread 与 QRunnable 的目的，并将过多责任放在单个类上。

18 http://labs.qt.nokia.com/2010/06/17/youre-doing-it-wrong/





一个 **线程安全** 的对象是指可以被多个线程并发访问，并且保证处于“有效”状态的对象。QObjects 默认不是线程安全的。要使对象线程安全，可以采用多种方法。这里列出了一些，但我们建议参阅 Qt 线程支持文档¹ 以获取更多详细信息。

- 1. QMutex 用于互斥，配合 QMutexLocker，使单个线程 T 能够保护（锁定）一个对象或一段代码，以便在 T 释放（解锁）之前，其他线程无法访问它。
- 2. QWaitCondition 配合 QMutex，可用于将线程置于非忙碌阻塞状态，以便等待另一个线程将其唤醒。
- 3. QSemaphore 是一种更通用的 QMutex，适用于线程在执行工作前可能需要锁定多个资源的情况。信号量可以确保线程仅在有足够资源可用于完成其工作时才锁定资源。

Qt 示例中有更多演示如何使用 QtConcurrent 的示例：$QTDIR/examples/qtconcurrent.

## volatile 正确性

volatile 与 const 类似，可由编译器用于在程序中强制实现一定程度的线程安全。当对象为 volatile 时，只能调用标记为 volatile 的方法。Qt 使用 volatile 来实现一些原子操作，而这些原子操作又用于实现更高级别的锁定结构，例如 QMutex、QSharedPointer 和 QReadWriteLock。有关 volatile 的更多信息可在以下两篇文章中找到。

- • “将 volatile 与用户定义类型一起使用”¹²
- • “volatile 对多线程编程几乎无用”¹³

### 17.2.2 并行素数计算器

本节介绍了计算素数的两种不同方法，同时在多个线程之间共享工作。

第一种方法是生产者-消费者模型，带有一个负责收集结果的中介对象。

示例 17.14 展示了一个生产者类 PrimeServer。

### 示例 17.14 src/threads/PrimeThreads/primeserver.h

```
{ . . . }
class PrimeServer : public QObject
{
    Q_OBJECT
public:
    explicit PrimeServer(QObject* parent = 0);
    void doCalc(int numThreads, int highestPrime, bool concurrent = false);
    int nextNumberToCheck();
    void foundPrime(int);
    bool isRunning() const;
public slots:
    void cancel();
private slots:
    void handleThreadFinished();
signals:
    void results(QString);
private:
    int m_numThreads;
    bool m_isRunning;
    QList<int> m_primes;
    int m_nextNumber;
    int m_highestPrime;
    QTime m_timer;
    QMutex m_nextMutex;
    QMutex m_listMutex;
    QSet<QObject*> m_threads;
private slots:
    void handleWatcherFinished();
    void doConcurrent();
private:
    bool m_concurrent;
    int m_generateTime;
    QFutureWatcher<void> m_watcher;
};
{ . . . }
```

1 花费在生成输入数据上的时间。

PrimeServer 创建 PrimeThreads（消费者）来执行实际工作。子 PrimeThreads 在示例 17.15 中创建并启动。

### 示例 17.15 src/threads/PrimeThreads/primeserver.cpp

```
void PrimeServer::
doCalc(int numThreads, int highestPrime, bool concurrent) {
    m_isRunning = true;
    m_numThreads = numThreads;
    m_concurrent = concurrent;
    m_highestPrime = highestPrime;
    m_primes.clear();
    m_primes << 2 << 3;
    m_threads.clear();
    m_nextNumber = 3;
    m_timer.start();
    if (concurrent) {
        for (int i = 0; i < m_numThreads; ++i) {
            PrimeThread *pt = new PrimeThread(this);
            connect(pt, SIGNAL(finished()), this,
                    SLOT(handleThreadFinished()));
            m_threads << pt;
            pt->start();
        }
    } else doConcurrent();
}
```

- 1 子线程尚未启动。
- 2 子线程执行 run()。

PrimeThread（如示例 17.16 所示）是一个自定义 QThread，它重写了 run()。

### 示例 17.16 src/threads/PrimeThreads/primethread.h

```
#ifndef PRIMETHREAD_H
#define PRIMETHREAD_H

#include <QThread>

#include "primeserver.h"

class PrimeThread : public QThread
{
    Q_OBJECT

public:
    explicit PrimeThread(PrimeServer *parent);
    void run();

private:
    PrimeServer *m_server;

};

#endif // PRIMETHREAD_H
```

1 必需的重写。

run() 方法（如示例 17.17 所示）在紧密循环中，在对 PrimeServer 的 QMutexLocker 方法的两次调用之间执行单次素数测试。

### 示例 17.17 src/threads/PrimeThreads/primethread.cpp

```
[ . . . ]
PrimeThread::PrimeThread(PrimeServer *parent)
    : QThread(parent), m_server(parent) { }

void PrimeThread::run() {
    int numToCheck = m_server->nextNumberToCheck();
    while (numToCheck != -1) {
        if (isPrime(numToCheck))
            m_server->foundPrime(numToCheck);
        numToCheck = m_server->nextNumberToCheck();
    }
}

[ . . . ]
```

PrimeServer 通过 QMutexLocker 锁定 QMutex，QMutexLocker 在程序进入和离开封闭块作用域时安全地锁定和解锁其 QMutex，如示例 17.18 所示。最初，该程序使用单个互斥量来保护两个方法，但由于访问的数据是独立的，您可以为每个方法使用独立的互斥量来增加并行性的可能性。

### 示例 17.18 src/threads/PrimeThreads/primeserver.cpp

```
[ . . . ]

int PrimeServer::nextNumberToCheck() {
    QMutexLocker locker(&m_nextMutex);
    if (m_nextNumber >= m_highestPrime) {
        return -1;
    }
    else {
        m_nextNumber += 2;
        return m_nextNumber;
    }
}

void PrimeServer::foundPrime(int pn) {
    QMutexLocker locker(&m_listMutex);
    m_primes << pn;
}
```

- 1 基于作用域的互斥量可从多个返回点工作。
- 2 此方法也必须设为线程安全。

这些方法是线程安全的，因为来自多个线程的同时调用会相互阻塞。这是序列化对关键共享数据访问的一种方式。

### 示例 17.19 src/threads/PrimeThreads/primeserver.cpp

```
[ . . . ]

void PrimeServer::cancel() {
    QMutexLocker locker(&m_nextMutex);
    m_nextNumber = m_highestPrime+1;
}
```

如示例 17.19 所示的 cancel 方法旨在以非阻塞方式调用，以便 GUI 可以继续响应事件，而 PrimeThread 安全地退出其循环并从 run() 返回。

在示例 17.20 中，服务器会清理每个已完成的线程，并在所有线程完成后报告结果。它使用 QObject::sender() 获取信号发送者，并使用 deleteLater() 安全地删除它。这是终止和清理线程的推荐且安全的方式。

### 示例 17.20 src/threads/PrimeThreads/primeserver.cpp

```
void PrimeServer::handleThreadFinished() {
    QObject* pt = sender();
    m_threads.remove(pt);
    pt->deleteLater();
    if (m_threads.isEmpty()) {
        int numPrimes = m_primes.length();
        QString result = QString::tr("%1 mutex'd %2 primes in %3"
            ".%1 seconds.").arg(m_numThreads)
            .arg(numPrimes).arg(m_timer.elapsed());
        QString r2 = QString::tr(" %1 kp/s")
            .arg(numPrimes / m_timer.elapsed());
        qDebug() << result << r2;
        emit results(result + r2);
        m_isRunning = false;
    }
}
```

- 1. QThread 是我们的发送者。
- 2. 其他线程仍在运行。

对 100,000,000 个数字进行测试的一些结果汇总于图 17.6。标记为 `mutex'd` 的行显示了使用 n 个工作线程运行上述生产者-消费者算法时观察到的加速比。如您所见，我们获得的最佳加速比出现在 3，之后性能会下降。这可能是因为还有一个生产者线程可能非常繁忙，且未在图中计入。

![](img/12fdd2321a174fc4308428425c32fe0d_560_0.png)

图 17.6 PrimeThreads 的加速比

另一条标记为 QtConcurrent 的线显示，在 4 核系统上达到 4 个线程时，加速比几乎最优（1:1），并且在继续增加线程数后没有明显的性能下降。这是由于在示例 17.22 中并发使用相同的 isPrime() 函数所致。

此图主要关注与单线程运行相同算法相比的相对加速比，但它显示的是绝对速度。如果您尝试运行该示例，会发现 QtConcurrent 方法在所有测试中总体速度至少快 10 倍。

并行算法的效率取决于让所有核心都忙于执行计算，而不是互相等待同步。在同步点上花费的相对时间越多，添加更多线程时算法的性能就越差。

## QtConcurrent 方法

与其创建和管理自己的线程，不如使用 QtConcurrent filter() 算法从数字列表中筛选出非素数。QtConcurrent 算法会根据全局 QThreadPool 指定的任意数量线程自动分配工作。这些算法接受一个容器和函数指针，或一个函子，并对容器中的每个项目执行该操作。

示例 17.21 显示了 PrimeServer 中并发算法使用的数据成员。您可以使用 QFutureWatcher 来执行非忙碌等待，以等待计算结束。

### 示例 17.21 src/threads/PrimeThreads/primeserver.h

```
[ . . . ]

private slots:
    void handleWatcherFinished();
    void doConcurrent();

private:
    bool m_concurrent;
    int m_generateTime;
    QFutureWatcher<void> m_watcher;
};
```

1 花费在生成输入数据上的时间。





示例 17.22 展示了函数式编程风格的解决方案。非阻塞的 `filter()` 函数会立即返回一个 QFuture 类型的值。你可以将其发送给 QFutureWatcher 以监控计算进度。

### 示例 17.22 src/threads/PrimeThreads/primeserver.cpp

```
{ ... }
void PrimeServer::doConcurrent() {
    QThreadPool::globalInstance()->setMaxThreadCount(m_numThreads);
    m_primes.clear();
    m_primes << 2;
    for (m_nextNumber = 3; m_nextNumber<=m_highestPrime;
         m_nextNumber += 2) {
        m_primes << m_nextNumber;
    }
    m_generateTime = m_timer.elapsed();
    qDebug() << m_generateTime << "Generated "
             << m_primes.length() << " numbers";
    connect(&m_watcher, SIGNAL(finished()), this,
            SLOT(handleWatcherFinished()));
    m_watcher.setFuture(
    QtConcurrent::filter(m_primes, isPrime));
}

void PrimeServer::handleWatcherFinished() {
    int numPrimes = m_primes.length();
    int msecs = m_timer.elapsed();
    QString result =
        QString("%1 thread pool %2 primes in %4/%3 milliseconds"
                "(%5% in QtConcurrent.)").arg(m_numThreads)
                .arg(numPrimes).arg(msecs).arg(msecs-m_generateTime)
                .arg(100.0 * msecs-m_generateTime / msecs);
    QString r2 = QString(" %1 kps/").arg(numPrimes / msecs);
    qDebug() << result << r2;
    m_watcher.disconnect(this);
    emit results(result + r2);
    m_isRunning = false;
}
```

- 1. 用于监控进度的 QFutureWatcher。
- 2. 非阻塞的原地 `filter()` 返回一个 QFuture。

### 17.2.3 并发 Map/Reduce 示例

回顾第 9.10 节中的康威生命游戏，我们将使用 QtConcurrent::mapReduce() 算法并行化计算。为此，我们必须首先将难题分解为更小的片段。我们将每个片段定义为 LifeSlice，如示例 17.23 所示。

### 示例 17.23 src/threads/lifeslice.h

```
[ ... ]
struct LifeSlice {
    LifeSlice() {};
    LifeSlice(QRect r, QImage i) : rect(r), image(i) {}
    QRect rect;
    QImage image;
};
[ ... ]
```

LifeSlice 由一个 QImage 和一个 QRect 组成，QRect 指示该片段来自哪个位置。这是映射函数的参数和返回类型（示例 17.24）。不要在 LifeSlice 中使用 QPixmap。14

### 示例 17.24 src/threads/lifemainwindow.cpp

```
[ ... ]
struct LifeFunctor : public std::unary_function<LifeSlice, LifeSlice> {
    LifeSlice operator() (LifeSlice slice);
};
LifeSlice LifeFunctor::operator() (LifeSlice slice) {
    QRect rect = slice.rect;
    QImage image = slice.image;
    QImage next = QImage(rect.size(), QImage::Format_Mono);
    next.fill(DEAD);
    int h = rect.height(); int w = rect.width();
    for (int c=0; c<w; ++c) {
        for (int r=0; r<h; ++r) {
            int x = rect.x() + c;
            int y = rect.y() + r;
            bool isAlive = (image.pixelIndex(x, y) == ALIVE);
            int nc = neighborCount(image, x, y);
            if (isAlive && nc == 3)
                next.setPixel(c, r, ALIVE);
            if (isAlive) continue;
            if (nc == 2 || nc == 3)
                next.setPixel(c,r, ALIVE);
        }
    }
    slice.image = next;
    return slice;
}
```

14 此限制在第 17.2 节中有所讨论。通常，在 GUI（主）线程之外使用 QPixmap 是不安全的。

### 1 映射函数

从标准库模板 unary_function 派生一元函数对象 LifeFunctor，可为我们的函子提供额外的类型“特征”，通用算法使用这些特征来获取函子的参数和返回类型。该函子定义了一个 operator()，它接受一个 LifeSlice 参数并返回一个 LifeSlice 值。

映射函数的返回类型必须是示例 17.25 中所示归约函数的（第二个）参数类型。

### 示例 17.25 src/threads/life/mainwindow.cpp

```
[ ... ]
void stitchReduce(QImage& next, const LifeSlice&slice) {
    if (next.isNull())
        next = QImage(boardSize, QImage::Format_Mono);
    QPainter painter(next);
    painter.drawImage(slice.rect.topLeft(), slice.image);
}
```

1 将图像的一部分绘制到另一张图像上。

归约函数必须以某种方式汇总每个工作线程生成的部分结果，并将它们重新组装成一个连贯的 QImage。与拼贴练习一样，映射函数使用高级 QPainter API 将一张图像绘制到另一张图像上，从而避免了对单个像素赋值进行嵌套循环的需要。

示例 17.26 中的主循环必须将问题分解为更小的片段，将它们发送到 QtConcurrent::blockingMappedReduced()，并将结果发送到 LifeWidget。

### 示例 17.26 src/threads/life/lifemainwindow.cpp

```
[ ... ]

void LifeMainWindow::calculate() {
    int w = boardSize.width();
    // This might not be optimal, but it seems to work well...
    int segments = QThreadPool::globalInstance()->maxThreadCount() * 2;
    int ws = w / segments;
    LifeFunctor functor;
    while (m_running) {
        QApplication::processEvents();
        m_numGenerations++;
        QList<LifeSlice> slices;
        for (int cx = 0; cx < segments; ++cx) {
            int tx = cx * ws;
            QRect rect(tx, 0, ws, boardSize.height());
            LifeSlice slice(rect, m_current);
            slices << slice;
        }
        m_current = QtConcurrent::blockingMappedReduced(slices, functor,
            stitchReduce, QtConcurrent::UnorderedReduce );
        m_lifeWidget->setImage(m_current);
    }
}
```

- 1. 片段的宽度。
- 2. 映射函子。
- 3. 确保 GUI 仍然响应。
- 4. 分解为更小的片段。
- 5. 将片段添加到集合中以进行并行处理。
- 6. 并行执行工作。stitchReduce 可以在每个片段准备好时对其调用。

在此循环中需要调用 qApp->processEvents()，以便主事件循环能够接收和处理其他 GUI 事件。如果注释掉该行并尝试运行应用程序，你会发现一旦计算开始，就无法停止或退出。

在 1024 x 768 的棋盘上，使用四个线程时，该程序可达到 10 帧/秒（fps），而使用一个线程时仅为 4fps。虽然不到 4 倍的提升，但使用更大的生命棋盘时，你可能会观察到更好的改进。请记住，每计算完一代后都有一个无法避免的同步点。

## 17.3 练习：QThread 和 QtConcurrent

- 1. 不使用 QtConcurrent，编写一个多线程的生命游戏示例，其中 LifeServer 创建并管理 LifeWorker 线程（最多 QThreadPool::maxThreadCount() 个），并将计算分发到这些线程以获得更快的速度。允许用户从 QSpinBox 设置线程数量。使用 QMutex 或 QReadWriteLock 同步对共享数据的访问。以示例 17.14 中的 PrimeThreads 生产者-消费者示例为指南，并重用第 17.2.4 节生命示例中所需的任何代码。图 17.7 显示了一个可能的 UML 高级设计。

![](img/12fdd2321a174fc4308428425c32fe0d_566_0.png)

图 17.7 多线程生命 UML

- 2. 从第 17.2.2 节所示的应用程序开始，向 GUI 添加一个进度条，该进度条可使用任一算法工作。

- 3. 在本练习中，你将重新探讨第 10.5.1 节介绍的一些图像处理技术，并跨多个线程并行应用它们，以生成随机拼贴画。编写一个应用程序，允许用户从磁盘选择所需数量的图像，然后使用 QtConcurrent 算法分发工作，将图像处理函数（如果合适，可带随机参数）随机应用于图像的随数量副本。

图像处理完成后，使用 QtConcurrent 算法随机缩小每个处理后的图像，并将它们绘制到最初空白图像（即拼贴画）中的随机位置。

拼贴画生成并保存到磁盘后，在屏幕上显示它。

图 17.8 使用 28 张照片制作，每张照片被复制一到五次，进行处理、缩放，并插入到一个（默认）640x480 图像中。最终拼贴画的大小可以（可选）通过命令行参数设置。

![](img/12fdd2321a174fc4308428425c32fe0d_567_0.png)

图 17.8 拼贴画示例

## 17.4 复习问题

- 1. 列出并解释至少两种父进程向子进程通信信息的机制。

- 2. 列出并解释至少两种线程之间相互同步的机制。





- 3. 在什么情况下可以使用 `QTimer` 代替 `QThread`？为什么要这样做？
- 4. 函数是线程安全（thread safe）是什么意思？
- 5. 哪个类可以在非 GUI 线程中使用？`QImage` 还是 `QPixmap`？
- 6. 函数是可重入（reentrant）是什么意思？
- 7. 如何让非 GUI 线程进入事件循环？
- 8. 在不使用额外线程的情况下，如何在执行长时间运行的循环时保持 GUI 响应？

# Database Programming

本章介绍 Qt SQL 类的功能，以 SQLite 作为示例后端。

> **学习结构化查询语言（SQL）？**
>
> 不要费心去读任何声称是“标准” SQL 的书来学习 SQL。最好的参考手册是你所选数据库服务器软件的参考指南，因为每个服务器支持略有不同的语法和数据类型。幸运的是，除了创建表和其他 DDL 查询之外，QSql 应用程序编程接口（API）使 SQL 值与 `qvariant` 之间的映射变得相当容易。当你使用过不止一个数据库时，你应该要么寻找一个抽象层（取决于编写得有多好，它可能最终成为一个阻碍层），要么为最小公约数（SQLite）编写 SQL。

Qt 提供一个与 JDBC 类似的平台中立数据库接口。它为每个可以连接的特定数据库需要一个 **驱动程序**。要针对特定数据库构建驱动程序，必须提供该数据库及其库的开发头文件。你可以使用 Qt 连接到多种不同的 SQL 数据库，包括 Oracle、PostgreSQL 和 Sybase SQL。在接下来的示例中，我们已在 Linux 上使用 MySQL 和 SQLite 测试了我们的代码。

[1] Java 数据库连接 API

如果你使用 Qt SQL 开发新东西，我们建议使用 SQLite 语法，因为它

- 1. 是开源的
- 2. 随 Qt 一起提供
- 3. 不需要从源代码构建 Qt、构建插件或设置独立服务器
- 4. 将每个数据库映射到磁盘上的单个文件
- 5. 支持大多数其他系统上可用的 SQL 子集

SQLite 是一个进程内、零配置的数据库库。它不作为独立服务器运行。为了并发性、可靠性、更高性能、更快的启动/关闭以及更小的内存需求，建议你改为连接到外部数据库进程，例如 MySQL。但 SQLite 可能足以用于简单的实验和学习 SQL。

## 其他驱动程序怎么样？

![](img/12fdd2321a174fc4308428425c32fe0d_570_0.png)

有关更多信息，请参阅 Qt SQL 驱动程序² 文档页面。

## 已支持哪些驱动程序？

![](img/12fdd2321a174fc4308428425c32fe0d_570_1.png)

要了解当前 Qt 版本可用哪些驱动程序：

- 1. 运行 $QTDIR/demos/sqlbrowser，你可以在初始连接设置对话框的组合框中看到驱动程序列表，如图 18.1 所示。
- 2. 从代码中调用 QSqlDatabase::drivers()。

![](img/12fdd2321a174fc4308428425c32fe0d_571_0.png)

## 图 18.1 Sql Browser 连接设置对话框

> **提示**
>
> 如果你希望完全与 SQL 隔离并直接将对象映射到持久存储，你可能会对 Code Synthesis ODB 感兴趣，它是一个支持 Qt 类型的开源对象关系映射层。

## 18.1 QSqlDatabase：从 Qt 连接到 SQL

QSqlDatabase 这个类名有些误导。它不表示磁盘上的数据库，而是表示与数据库的连接。这个类更好的名称将是 `QSqlConnection`。

最初连接到数据库服务器需要以下信息：驱动程序类型、主机名、用户名、密码和数据库名称，如示例 18.1 所示。对于 SQLite，你只需要一个文件名，它被传递给 `QSqlDatabase::setDatabaseName()`。

连接（即 `QSqlDatabase` 的实例）最初通过静态 `QSqlDatabase::addDatabase()` 创建。该实例可以给定一个可选的连接名称，并可以稍后使用该名称再次检索。默认连接可以使用 `QSqlDatabase::database()` 方法重复使用。

3 http://www.codesynthesis.com/products/odb/

### 示例 18.1 src/sql/testprepare/testprepare.cpp

```
[ . . . ]

void testPrepare::testPrepare() {
    QSqlDatabase db = QSqlDatabase::addDatabase("QMYSQL");
    db.setHostName("localhost");
    db.setUserName("amarok");
    db.setPassword("amarok");
    db.setDatabaseName("amarok");
    QVERIFY(db.open());
}
```

### 数据定义语言（DDL）语句：定义表

每个数据库都有一组 **表**。更改表定义的查询语句称为 DDL 语句。表非常像 `struct` 数组，其中每个数据成员对应一个列，每个对象大致对应表中的一行或 **记录**。要定义表，我们必须描述记录的样子。这意味着描述每个列，列也可以被视为字段、属性或数据成员。示例 18.2 在 SQL 中定义了一个名为 `MetaData` 的表。

### 示例 18.2 src/libs/sqldmetadata/metadatatable.cpp

```
[ . . . ]

bool MetaDataTable::createMetaDataTable() {
    QSqlDatabase db = DbConnectionSettings::lastSaved();
    if (m_driver == "QMYSQL") {
        m_createTableSql = QSqlString("CREATE TABLE if not exists %1 ("
            "TrackTitle text, Artist text, "
            "AlbumTitle text, TrackTime integer, TrackNumber integer, "
            "Genre varchar(30), Preference integer, Comment text, "
            "FileName varchar(255) PRIMARY KEY, INDEX(Genre) ) "
            "DEFAULT CHARSET utf8").arg(m_tableName);
    } else m_createTableSql = QSqlString("CREATE TABLE IF NOT EXISTS %1 ("
        "TrackTitle text, Artist text, AlbumTitle text, "
        "TrackTime integer, TrackNumber integer, Genre varchar(30), "
        "Preference integer, Comment text, FileName varchar(255) "
        "PRIMARY KEY)").arg(m_tableName);
    QSqlQuery q(m_createTableSql(db));
    if (!q.isActive()) {
        qDebug() << "Create Table Fail: " << q.lastError().text()
            << q.lastQuery();
    }
    return false;
}
db.commit();
return true;
}
```

1 在 SQLite3 上进行了测试。

我们根据使用的 QSqlDriver 有不同的 SQL 创建字符串。
我们想要支持的每个额外数据库都必须单独测试，因为 SQL 语法可能因服务器而异。例如，我们最初在 MySQL 中使用 time 作为 TrackTime 列的类型，但我们将其更改为 integer^4，以便可以同时对两个数据库使用相同的架构。

打开数据库连接后，我们使用一个名为 QSqlQuery 的强大类，它具有名为 exec() 的成员函数。

### 18.1.2 预处理语句：插入行

使用 QSqlQuery，有两种方法来执行 SQL 语句：

- 1. QSqlQuery.exec(QString)
- 2. QSqlQuery.prepare(QSqlString)

exec(QString) 速度较慢，因为它要求服务器解析每个 SQL 语句。
**预处理语句**更安全，因为你不需要转义字符串。它们也更快，尤其是在使用不同参数值反复执行相同的 SQL 语句时。SQL 驱动程序只需要解析查询字符串一次。

示例 18.3 展示了使用预处理语句插入或更新行。我们在这里使用命名参数，但也可以使用 addBindValue 和形式为 :1、:2 等的位置参数。MySQL 中可插入或更新一行的单个操作的 SQL 语法与 SQLite 略有不同，因此我们又有两个不同的插入字符串。

4 请注意与 C++ 类型名称的差异。

### 示例 18.3 src/libs/sqlmetadata/metadatatable.cpp

```
[ . . . ]

MetaDataTable::MetaDataTable(QObject* parent)
    : QObject(parent), m_tableName("MetaData") {
    setObjectName(m_tableName);
    m_mdl = Abstract::MetaDataLoader::instance();
    m_driver = DbConnectionSettings::lastSaved().driverName();
    Q_ASSERT(createMetaDataTable());
}

QString preparedQuery = "INSERT into MetaData"
    " (Artist, TrackTitle, AlbumTitle, TrackNumber, TrackTime, "
    "Preference, FileName, Comment) VALUES (:artist, :title, :album, "
    ":track, :time, :genre, :filename, :comment) "
    "ON DUPLICATE KEY UPDATE Preference=VALUES(Preference), "
    "Genre=VALUES(Genre), AlbumTitle=VALUES(AlbumTitle), "
    "TrackTitle=VALUES(TrackTitle), TrackNumber=VALUES(TrackNumber), "
    "Artist=VALUES(Artist), COMMENT=VALUES(Comment);";
if (m_driver == "QSQLITE") {
    preparedQuery = "INSERT or REPLACE into MetaData"
        " (Artist, TrackTitle, AlbumTitle, TrackNumber, TrackTime, "
        "Genre, Preference, FileName, Comment)"
        " VALUES (:artist, :title, :album, :track, :time, :genre, "
        ":preference, :filename, :comment);";
}

bool prepSuccess = m_insertQuery.prepare(preparedQuery);
if (!prepSuccess) {
    qDebug() << "Prepare fail: " << m_insertQuery.lastError().text()
             << m_insertQuery.lastQuery();
    abort();
}
}
```

1 在 MySQL5 上进行了测试。

在某些情况下，Qt SQL 驱动程序可能不支持服务器端预处理查询，但使用 Qt SQL 时，你仍然可以使用预处理查询进行客户端字符转义，这是插入数据或处理用户提供数据的最安全方式。预处理语句可以保护你免受 SQL 注入攻击和其他可能的解析错误，并且应该比每次执行时都需要解析的常规查询更快。

示例 18.4 展示了预处理语句的使用。首先，我们为每个列在查询上调用 bindValue()，然后调用 exec()。





## EXAMPLE 18.4 src/libs/sqlmetadata/metadatatable.cpp

```
[ . . . ]

bool MetaDataTable::insert(const MetaDataValue &ft) {
    using namespace DbUtils;

    QSqlDatabase db = DbConnectionSettings::lastSaved();
    QSqlRecord record = db.record(m_tableName);
    if (record.isEmpty() && &createMetadataTable()) {
        qDebug() << " unable to create metadata: "
                 << db.lastError().text();
        return false;
    }

    m_insertQuery.bindValue(":artist", ft.artist());
    m_insertQuery.bindValue(":title", ft.trackTitle());
    m_insertQuery.bindValue(":album", ft.albumFile());
    m_insertQuery.bindValue(":track", ft.trackNumber());
    QTime t = ft.trackTime();
    int secs = QTime().secsTo(t);
    m_insertQuery.bindValue(":time", secs);
    m_insertQuery.bindValue(":genre", ft.genre());
    m_insertQuery.bindValue(":filename", ft.fileName());
    int pref = ft.preference().intValue();
    m_insertQuery.bindValue(":preference", pref);
    m_insertQuery.bindValue(":comment", ft.comment());

    bool retVal = m_insertQuery.exec();

    if (!retVal) {
        qDebug() << m_insertQuery.lastError().text()
                 << m_insertQuery.lastQuery();
        abort();
    }

    emit inserted(ft);
    return retVal;
}
```

由此可见，Qt SQL 并未提供一种可让你在不同数据库引擎之间“一次编写，到处运行”的方式。而且，尽管可以将列映射到属性，但你仍需编写对象-关系映射代码，并必须在不同服务器上进行测试。

## 18.2 查询与结果集

在示例 18.4 中，我们将行插入到 MetaData 表中。在此应用程序中，我们尝试将可能需要在 MetaData SQL 表上执行的所有 SQL 操作都封装在一个名为 MetaDataTable 的类中。示例 18.5 展示了一个以 QStringList 形式返回的简单查询。

```
EXAMPLE 18.5 src/libs/sqlmetadata/metadatatable.cpp

[ . . . ]

QStringList MetaDataTable::genres() const {
    QSqlList sl;
    QSqlDatabase db = DbConnectionSettings::lastSaved();
    QSqlQuery q("SELECT DISTINCT Genre from MetaData");
    if (!q.isActive()) {
        qDebug() << "Query Failed: " << q.lastQuery()
            << q.lastError().text();
    } else while (q.next()) {
        sl << q.value(0).toString();
    }
    return sl;
}
```

当我们想要返回一行数据时，在 API 中以何种方式呈现最为合适？
我倾向于返回带有 getter 和 setter 的对象，但究竟应该是堆上的 MetaDataObject 还是栈上的 MetaDataValue 尚有争议。如果你从这里返回指向堆对象的指针，就需要考虑之后由谁拥有并负责删除它们。示例 18.6 展示了另一种方法，即将 QObject 转换为其基础值类型并返回。

```
EXAMPLE 18.6 src/libs/sqlmetadata/metadatatable.cpp

[ . . . ]

MetaDataValue MetaDataTable::findRecord(QString fileName) {
    using namespace DbUtils;
    QFileInfo fi(fileName);
    MetaDataObject f;
    if (!fi.exists()) return f;
    QString abs = fi.absoluteFilePath();
    QSqlDatabase db = DbConnectionSettings::lastSaved();
    QString qs = QString("select * from %1 where FileName = \"%2\"")
        .arg(m_tableName).arg(escape(abs));
    QSqlQuery findQuery(qs);
    if (!findQuery.isActive()) {
        qDebug() << "Query Failed: " << findQuery.lastQuery()
                 << findQuery.lastError().text();
        return f;
    }

    if (!findQuery.first()) return f;
    QSqlRecord rec = findQuery.record();
    for (int i=rec.count() - 1; i >= 0; --i) {
        QSqlField field = rec.field(i);
        QString key = field.name();
        QVariant value = field.value();
        if (key == "Preference") {
            int v = value.toInt();
            Preference p(v);
            f.setPreference(p);
        } else if (key == "TrackTime") {
            QTime trackTime;
            trackTime = trackTime.addSecs(value.toInt());
            f.setTrackTime(trackTime);
        } else {
            f.setProperty(key, value);
        }
    }
    return f;
}
```

- 1 按值返回 QObject？别忘了，MetaDataValue 是这个特定 QObject 的基类。
- 2 QObject 中的属性映射到表中的列名/字段值！
- 3 SQLite 没有时间类型，因此必须将其存储为 int。
- 4 对其他列使用 QObject setProperty。
- 5 从即将销毁的本地栈 QObject 创建一个值类型。

在此示例中，我们创建一个栈上的 `MetaDataObject` 用于设置属性。然后我们 *按值* 返回它，因此会返回一个临时的 `MetaDataValue`。这说明派生对象可以隐式转换为基类类型。³

## 18.3 数据库模型

图 18.2 显示了用于连接到 `QTableView` 的具体模型类。

![](img/12fdd2321a174fc4308428425c32fe0d_578_0.png)

### 图 18.2 SQL 表模型

如果你想显示在调用示例 18.4 后创建的表，使用 `QSqlTableModel` 只需五行代码。

### EXAMPLE 18.7 src/libs/tests/testsqlmetadata/testsqlmetadata.cpp

```
[ ... ]

void TestSqlMetaData::showTable() {
    QSqlTableModel model;
    model.setTable("MetaData");
    model.select();
    QTableView *view = new QTableView;
    view->setModel(&model);
    view->setItemDelegate(new SimpleDelegate(view));
}
```

示例 18.7 中摘录的测试用例会扫描你选择的目录（由环境变量 TESTTRACKS 设置），并将找到的每个 mp3 文件的元数据添加到表模型中。它包含在我们 [dist] 目录的源代码 tarball 中。

## 18.4 复习问题

- 1. Qt 在所有平台上都包含哪种数据库？
- 2. 如何确定你的 Qt 版本支持哪些数据库？
- 3. QSqlDatabase 是对什么的抽象：文件、连接、用户还是表？
- 4. DDL 查询与常规查询有什么区别？
- 5. 为什么优先使用预处理查询而不是常规查询？
- 6. 类 QSqlDatabase 的更好名称是什么？
- 7. 如果数据库驱动程序的 hasFeature(QSqlDriver::PreparedQueries) 返回 false，可以使用预处理查询吗？
- 8. 非 DDL 查询可以修改表行吗？

# 第二部分

# C++ 语言参考

*本页故意留空*

# 类型与表达式

本章旨在深入理解 C++ 的强类型系统以及表达式的求值和转换方式。

此处我们正式定义一些一直在使用的术语。**运算符**是对操作数执行计算并返回结果的特殊函数。**操作数**是提供给运算符的参数。

运算符可以被视为普通函数，只不过你可以使用中缀运算符符号（例如，+、-、*、/ 等）来调用其中一些。因此，除了较长的函数调用语法（例如，str3 = operator+(str1, str2); ）之外，你还可以使用更易读的中缀语法（例如，str3 = str1 + str2; ）。

一个**表达式**可以由单个操作数、夹杂着运算符的多个操作数，或带有参数的函数组成。每个表达式都有一个类型和一个值。该值通过将运算符（和/或函数）的定义应用于操作数（和/或参数）来获得。

## 19.1 运算符

运算符按其主要用途可大致分为以下几类：

- 赋值运算符 =, +=, -=, *=, ...
- 算术运算符 +, -, *, /, %
- 关系运算符 <, <=, >, >=, ==, !=
- 逻辑运算符 &&, ||, !
- 位运算符 &, |, ^, ~, <<, >>
- 内存管理运算符 new, delete, sizeof
- 指针和访问运算符 *, &, ., ->, ->*, [ ], ()
- 作用域解析运算符 ::
- 杂项运算符 条件 (? :), 逗号 (,)

如表 19.1 所示，C++ 标准定义了某些关键字，它们充当部分运算符符号的别名。

| 运算符 | 别名 |
| :--- | :--- |
| && | and |
| & | bitand |
| &= | and_eq |
| || | or |
| | | bitor |
| |= | or_eq |
| ^ | xor |
| ^= | xor_eq |
| ! | not |
| != | not_eq |
| ~ | compl |

运算符对内置类型具有预定义的含义，但并非所有运算符都为所有内置类型定义。





## 运算符特性

运算符具有以下特殊特性：

- 优先级
- 结合性
- 所需操作数的数量

表 19.2 列出了所有 C++ 运算符及其特性，按优先级和用途分组，最高优先级的组列在前面：

- **操作数**列包含运算符所需的操作数数量。
- **描述**列包含运算符对内置类型的常规含义。
- **A**列指示结合性，用于确定当同一运算符出现多次时表达式的求值方式。
  - **L** 表示从左到右的结合性。示例：`d = a + b + c; // a+b is evaluated first, then (a+b)+c` 赋值因优先级较低而最后求值。
  - **R** 表示从右到左的结合性：`c = b = a; // a is assigned to b, then to c.`
- **Ovl**列指示运算符是否可为自定义类型重载（重新定义）。

该列的可能值为

- Y：此运算符可作为全局函数或成员函数重载。
- M：此运算符只能作为类成员函数重载。
- N：此运算符不能重载。

### 19.1.1 运算符表

表 19.2 C++ 运算符

| 运算符 | 操作数 | 描述 | 示例 | A | Ovl |
| :--- | :--- | :--- | :--- | :--- | :--- |
| :: | 一个 | 全局作用域解析 | :: name | R | N |
| :: | 两个 | 类/命名空间作用域解析 | className::memberName | L | N |
| -> | 两个 | 通过指针的成员选择器 | ptr->memberName | L | N |
| . | 两个 | 通过对象的成员选择器 | obj.memberName | L | N |
| ->* | 一个 | 智能指针 | obj->member | R | M |
| [ ] | 两个 | 下标运算符 | ptr[expr] | L | M |
| ( ) | 任意数量* | 函数调用 | function(arglist) | L | N |
| ( ) | 任意 | 值构造 | className(arglist) | L | M |
| ++ | 一个 | 后置递增 | varName++ | R | Y |
| -- | 一个 | 后置递减 | varName-- | R | Y |
| typeid | 一个 | 类型识别 | typeid(type) or typeid(expr) | R | N |
| dynamic_cast | 两个 | 运行时检查的转换 | dynamic_cast<type>(expr) | L | N |
| static_cast | 两个 | 编译时检查的转换 | static_cast<type>(expr) | L | N |
| reinterpret_cast | 两个 | 未检查的转换 | reinterpret_cast<type>(expr) | L | N |
| const_cast | 两个 | const 转换 | const_cast<type>(expr) | L | N |
| sizeof | 一个 | 字节大小 | sizeof expr or sizeof(type) | R | N |
| ++ | 一个 | 前置递增 | ++varName | R | Y |
| -- | 一个 | 前置递减 | --varName | R | Y |
| ~ | 一个 | 按位取反 | ~ expr | R | Y |
| ! | 一个 | 逻辑非 | ! expr | R | Y |
| +, - | 一个 | 一元加，一元减 | +expr or -expr | R | Y |
| * | 一个 | 指针解引用 | *ptr | R | Y |
| & | 一个 | 取地址 | &lvalue | R | Y |
| new | 一个 | 分配 | new type or new type(expr-list) | R | Y |
| new [ ] | 两个 | 分配数组 | new type [ size ] | L | Y |
| delete | 一个 | 释放 | delete ptr | R | Y |
| delete [ ] | 一个 | 释放数组 | delete [ ] ptr | R | M |
| ( ) | 两个 | C 风格类型转换 | ( type ) expr | R | N b |
| ->* | 两个 | 通过指针的成员指针选择器 | ptr->*ptrToMember | L | M |
| .* | 两个 | 通过对象的成员指针选择器 | obj.*ptrToMember | L | N |
| * | 两个 | 乘法 | expr1 * expr2 | L | Y |
| / | 两个 | 除法 | expr1 / expr2 | L | Y |
| % | 两个 | 取余 | expr1 % expr2 | L | Y |
| + | 两个 | 加法 | expr1 + expr2 | L | Y |
| - | 两个 | 减法 | expr1 - expr2 | L | Y |
| << | 两个 | 按位左移 | expr1 << shiftAmt | L | Y |
| >> | 两个 | 按位右移 | expr1 >> shiftAmt | L | Y |
| < | 两个 | 小于 | expr1 < expr2 | L | Y |
| <= | 两个 | 小于或等于 | expr1 <= expr2 | L | Y |
| > | 两个 | 大于 | expr1 > expr2 | L | Y |
| >= | 两个 | 大于或等于 | expr1 >= expr2 | L | Y |
| == | 两个 | 等于 * | expr1 == expr2 | L | Y |
| != | 两个 | 不等于 | expr1 != expr2 | L | Y |
| & | 两个 | 按位与 | expr1 & expr2 | L | Y |
| ^ | 两个 | 按位异或（异或） | expr1 ^ expr2 | L | Y |
| \| | 两个 | 按位或（包含或） | expr1 \| expr2 | L | Y |
| && | 两个 | 逻辑与 | expr1 && expr2 | L | Y |
| \|\| | 两个 | 逻辑或 | expr1 \|\| expr2 | L | Y |
| = | 两个 | 赋值 | expr1 = expr2 | R | Y |
| *= | 两个 | 乘并赋值 | expr1 *= expr2 | R | Y |
| /= | 两个 | 除并赋值 | expr1 /= expr2 | R | Y |
| %= | 两个 | 取模并赋值 | expr1 %= expr2 | R | Y |
| += | 两个 | 加并赋值 | expr1 += expr2 | R | Y |
| -= | 两个 | 减并赋值 | expr1 -= expr2 | R | Y |
| <<= | 两个 | 左移并赋值 | expr1 <<= expr2 | R | Y |
| >>= | 两个 | 右移并赋值 | expr1 >>= expr2 | R | Y |
| &= | 两个 | 按位与并赋值 | expr1 &= expr2 | R | Y |
| \|= | 两个 | 按位或并赋值 | expr1 \|= expr2 | R | Y |
| ^= | 两个 | 按位异或并赋值 | expr1 ^= expr2 | R | Y |
| ?: | 三个 | 条件表达式 | bool ? expr : expr | L | N |
| throw | 一个 | 抛出异常 | throw expr | R | N |
| , | 两个（逗号） | 顺序求值 | expr , expr | L | Y |

* 函数调用运算符可以声明为接受任意数量的操作数。
b 类型转换运算符可以使用构造函数或转换运算符来转换自定义类型。
c 此运算符不应用于 float 或 double 操作数。它需要“精确”匹配，这取决于架构，可能会产生意外结果。

## 19.2 语句和控制结构

语句是可执行代码片段。控制结构是控制其他语句执行方式的语句。本章正式定义语言元素，并展示可用的控制结构类型。

### 19.2.1 语句

C++ 程序包含**语句**，这些语句会更改程序管理的存储状态并确定程序执行流程。C++ 语句有几种类型，大部分继承自 C 语言。首先是简单语句，以分号结束：

```
x = y + z;
```

接下来是**复合语句**，或称**块**，由一组用花括号括起来的语句序列组成：

```
{
  int temp = x;
  x = y;
  y = temp;
}
```

前面的示例是一个单一的复合语句，它_包含_三个按从上到下顺序执行的简单语句。变量 `temp` 是块局部的，在块结束时销毁。复合语句可以包含其他复合语句。

一般来说，复合语句可以放在简单语句可以放置的任何位置。然而，反过来并不总是成立。特别是，函数定义

```
double area(double length, double width) {
return length * width;
}
```

不能被替换为

```
double area(double length, double width)
return length * width;
```

函数定义的函体必须始终是一个块。

### 19.2.2 选择语句

每种编程语言至少有一种控制结构，可根据布尔条件的结果使程序流程分支。C 和 C++ 有 if 和 switch。if 语句通常采用以下形式：

```
if (boolExpression)
statement
```

它可以附加一个可选的 else。

```
if (boolExpression)
statement1
else
statement2
```

条件语句可以嵌套，这意味着它们可能变得相当复杂。

需要牢记的一条重要规则是，当紧挨着的前一个未闭合 if 的 boolExpression 求值为 false 时，else 或 else if 子句才会被激活。当程序逻辑允许省略某些 else 子句时，这可能会令人困惑。请考虑下面缩进不良的示例，其中 x 是 int 类型：

```
if (x>0)
    if (x > 100)
        cout << "x is over a hundred";
else
    if (x == 0) // no! this cannot be true -the indentation is misleading
        cout << "x is 0";
```





else
    cout << "x is negative"; // no! x is between 1 and 100 inclusive!

你可以使用花括号来澄清和修复此逻辑：

```
if (x > 0)
    if (x > 100)
        cout << "x is over a hundred";
}
else
    if (x == 0) // now this is possible.
        cout << "x is 0";
    else
        cout << "x is negative";
```

没有 else 的 if 语句可以通过将 if 语句括在花括号 {} 中来关闭，从而使其成为复合语句。

## switch

switch 是另一种分支结构，它允许根据参数的值执行不同的代码。

```
switch(integralExpression) {
    case value1:
        statement1;
        break;
    case value2:
        statement2;
        break;
    ...
    case valueN:
        statementn;
        break;
    default:
        defaultStatement;
}
nextStatement;
```

switch 语句是一种计算得出的 goto 语句。每个 case 后面跟一个唯一的标签值，该值与 integralExpression 进行比较。

当 switch 导致跳转到与 integralExpression 值匹配的 case 标签时，语句会从该点开始执行，直到到达 switch 块的末尾或分支语句（例如 break）为止。

可选的 default 标签是在 integralExpression 不匹配任何 case 标签值时的跳转目标。如果省略 default 且不存在匹配的 case 标签，则跳转目标为 nextStatement。

integralExpression 必须是求值为整数的表达式。每个 case 标签（default 除外）都必须是整数常量。1

之前的任何 switch 语句都可以重写为长 if ... else 语句。但是，switch 的运行性能要好得多，因为它只需要一次比较且只执行一次分支：

```
if (integralExpression == value1)
    statement1;
else if (integralExpression == value2)
    statement2;
...
else if (integralExpression == valuen)
    statementn;
else
    defaultStatement;
```

> **注意**
> 在面向对象编程中应避免使用长复合条件语句和 switch 语句（除非它们被隔离在工厂代码中），因为它们往往会使函数变得复杂且难以维护。
> 如果每个 case 都可以重写为不同类的方法，则可以使用策略模式（和虚表）来代替编写自己的 switch 语句。

## 19.2.2.1 练习：选择语句

扮演计算机并预测示例 19.1 的输出。然后运行它，并将你预测的输出与计算机产生的输出进行比较。

- case 标签与 goto 标签不同，goto 标签用作臭名昭著的 goto 语句的目标。goto 标签必须是标识符。特别是，它们不能是整数。

```
EXAMPLE 19.1 src/early-examples/nestedif.cpp

#include <iostream>
using namespace std;

void nestedif1() {
    int m = 5, n = 8, p = 11;
    if (m > n)
        if (p > n)
            cout << "red" << endl;
        else
            cout << "blue" << endl;
}

void nestedif2() {
    int m = 5, n = 8, p = 11;
    if (m > n) {
        if (p > n)
            cout << "red" << endl;
    } else
        cout << "blue" << endl;
}

int main() {
    nestedif1();
    nestedif2();
    return 0;
}
```

## 迭代

C++ 提供三种迭代结构：

- 1. while 循环：

  ```
  while ( loopCondition ) {
      loopBody
  }

  - a. 首先求值 loopCondition。
  - b. 重复执行 loopBody，直到 loopCondition 为假。

- 2. do...while 循环：

  ```
  do {
      loopBody
  } while ( LoopCondition ) ;

  - a. 首先执行 loopBody。
  - b. 求值 loopCondition。
  - c. 重复执行 loopBody，直到 loopCondition 为假。

- 3. for 循环：

  ```
  for ( initStatement; loopCondition; incrStmt ) {
      loopBody
  }

  - a. 首先执行 initStatement。
  - b. 重复执行 loopBody，直到 loopCondition 为假。
  - c. 每次执行 loopBody 后，执行 incrStmt。

对于这些迭代结构中的每一种，只要 loopCondition 求值为真，loopBody 代码就会重复执行。do 循环与其他两种不同之处在于，其 loopCondition 在循环底部进行检查，因此其 loopBody 至少执行一次。

一个常见的编程错误是在 while 后面放置分号：

```
while (notFinished()) ;
doSomething();
```

第一个分号完全终止了 while 语句，并产生一个具有空 loopBody 的循环。尽管 doSomething() 有缩进，但它不会在循环内执行。loopBody 负责更改 loopCondition。如果 notFinished() 最初为真，则空 loopBody 会导致无限循环。如果 notFinished() 最初为假，则循环立即终止，doSomething() 正好执行一次。

C++ 提供 break 和 continue 以便更精细地控制循环内执行的代码：

```
while (moreWorkToDo) {
    statement1;
    if ( specialCase ) continue;
    statement2;
}
```

```
if ( noMoreInput ) break;
statements;
// jumps here
}
// break jumps here
```

break 跳出当前控制结构，无论它是 switch、for、while 还是 do...while。

continue 仅在循环内操作。它跳过当前迭代的剩余语句并检查 moreWorkToDo 条件。示例 19.2 展示了如何使用 continue 和 break。

### 示例 19.2 src/continue/continue-demo.cpp

```
#include <QTextStream>
#include <cmath>
int main() {
QTextStream cout(stdout);
QTextStream cin(stdin);
int num(0), root(0), count;
cout << "How many perfect squares? " << flush;
cin >> count;
for (num = 0; ; ++num) {
root = sqrt(num);
if(root * root != num)
continue;
cout << num << endl;
--count;
if(count == 0)
break;
}
}
```

1 将 sqrt 转换为 int。

## 19.2.3.1 练习：迭代

- 1. 编写函数 isPrime(int n)，如果 n 是质数则返回 true，否则返回 false。提供一个交互式 main() 来测试你的函数。

- 2. 编写函数 `primesBetween(int min, int max)`，在屏幕上显示介于 `min` 和 `max` 之间的所有质数。提供一个交互式 `main()` 来测试你的函数。

- 3. 编写函数 `power2(int n)`，计算并返回 2 的 `n` 次幂的值。提供一个交互式 `main()` 来测试你的函数。

- 4. 编写二进制对数函数 `binlog(int n)`，计算并返回一个 `int`，等于 `log2(n)` 的整数部分，其中 `n` 为正数。这相当于找到小于或等于 `n` 的 2 的最大幂的指数。例如，`binlog(25)` 是 4。执行此计算至少有两种简单的迭代方法。提供一个交互式 `main()` 来测试你的函数。

## 19.2.4 复习问题

- 1. 复合语句和简单语句有什么区别？

- 2. 如何保证对于任何给定的 switch 值，至少有一个 case 会被执行？

- 3. 三种迭代结构各有什么优缺点？对于每种，讨论哪些情况会让你倾向于使用它而不是其他两种。

## 19.3 逻辑表达式求值

在 C 和 C++ 中，逻辑表达式的求值一旦整个表达式的逻辑值确定就会停止。这种快捷机制可能会留下一些未求值的操作数。形式为

```
expr1 && expr2 && ... && exprn,
```

的表达式当且仅当所有操作数都是 `true` 时才为真。如果一个或多个操作数为 `false`，则表达式的值为 `false`。表达式的求值按顺序从左到右进行，并且如果遇到值为 `false` 的操作数，则*保证停止*（并返回值 `false`）。

同样，形式为

```
expr1 || expr2 || ... || exprn,
```

的表达式当且仅当所有操作数都是 `false` 时才为假。表达式的求值按顺序从左到右进行，并且如果遇到值为 `true` 的操作数，则*保证停止*（并返回值 `true`）。




程序员常常利用这种系统，使用诸如下面的语句：

```
if ( x != 0 && y/x < z ) {
// do something ...
}
else {
// do something else ...
}
```

如果 x 等于 0，计算第二个表达式会产生运行时错误。幸运的是，这种情况不会发生。

逻辑表达式经常同时使用 && 和 ||。重要的是要记住，&& 的优先级高于 ||。换句话说，

```
expr1 || expr2 && expr3,
means
expr1 || (expr2 && expr3),
not
(expr1 || expr2) && expr3,
```

## 19.4 枚举

在第 2 章，“类之巅”中，我们详细讨论了如何通过定义类向 C++ 语言添加新类型。向 C++ 添加新类型的另一种方式值得进一步讨论。

关键字 enum 用于为 C++ 标识符赋予整数值。例如，在设计执行按位操作的数据结构时，为各种位掩码命名很方便。Qt 经常为此使用枚举。一个很好的例子可以在 QFileDialog::Option 中看到。枚举的主要目的是使代码更易读，从而更易于维护。例如：

```
enum { UNKNOWN, JAN, FEB, MAR };
```

定义三个常量标识符，按升序编号，从 0 开始。它等价于

```
enum { UNKNOWN=0, JAN=1, FEB=2, MAR=3 };
```

标识符 JAN、FEB 和 MAR 称为 **枚举常量**。它们可以定义并初始化为任意整数值。因为枚举常量是 `const` 项目，它们的名称通常用大写字母拼写。（然而，Qt 不遵循此惯例。）

```
enum Ages {MANNY = 10, MOE, JACK = 23,
    SCOOTER = JACK + 10};
```

如果第一个枚举常量 MANNY 未初始化，它将自动获得值 0。因为 MANNY 已初始化为 10，而 MOE 未赋值，所以 MOE 的值是 11。枚举常量的值不必互不相同。

为枚举命名定义了一个新类型。例如：

```
enum Winter {JAN=1, FEB, MAR, MARCH = MAR };
```

名称 Winter 称为 **标签名**。现在可以声明 Winter 类型的变量。

```
Winter m = JAN;
int i = JAN; // OK - enum can be implicitly converted to int.
m = i; // error - explicit cast is required.
m = static_cast<Winter>(i); // OK
i = m; // OK
m = 4; // error
```

标签名和枚举常量在其作用域内必须是不同的标识符。

枚举常量值可以隐式转换为普通整数类型，但如果没有显式强制转换，则反过来不可能。示例 19.3 演示了 enum 的用法，并显示枚举常量打印出来时的样子。

### 示例 19.3 src/enums/enumts.cpp

```
#include <iostream>
using namespace std;
int main(int, char** ) {
    enum Signal { off, on } sig;
    sig = on;
    enum Answer { no, yes, maybe = -1 };
    Answer ans = no;
    // enum Neg {no,false} c;
    enum { lazy, hazy, crazy } why;
    int i, j = on;
    sig = off;
    i = ans;
// ans = s
ans = static_cast<Answer>(sig);
ans = (sig ? no : yes);
sig = static_cast<Signal>(9);
Signal sig2(sig);
why = hazy;
cout << "sig2, ans, i, j, why "
<< sig2 << ans << i << j << why << endl;
return 0;
}
```

### 输出：

```
src/enums> ./enums
sig2, ans, i, j, why 91011
src/enums>
```

- 1 一个新类型、两个新的 `enum` 标识符和一个变量定义，全部在同一行。
- 2 仅类型/`enum` 定义。
- 3 一个 `enum` 的实例。
- 4 标识符的非法重定义。
- 5 一个无名的 `enum` 变量。
- 6 `enum` 总可以转换为 `int`。
- 7 `enum` 类型之间的转换不能隐式进行。
- 8 使用 `cast` 进行转换是可以的。
- 9 坏消息！
- 10 我们是否添加了一个无名的枚举常量？

## 19.5 有符号和无符号整数类型

本节解释有符号和无符号整数类型之间的差异。

任何整数类型的对象 x 的底层二进制表示如下（假设 n 位存储）：

```
d<sub>n-1</sub>d<sub>n-2</sub> · · · d<sub>1</sub>d<sub>0</sub>
```

其中每个 d<sub>i</sub> 都是 0 或 1。x 的十进制等效值的计算取决于 x 是无符号类型还是有符号类型。如果 x 是无符号的，十进制等效值为

```
d<sub>n-1</sub>∗2<sup>n-1</sup> + d<sub>n-2</sub>∗2<sup>n-2</sup> + ... + d<sub>2</sub>∗2<sup>2</sup> + d<sub>1</sub>∗2<sup>1</sup> + d<sub>0</sub>∗2<sup>0</sup>
```

因此，无符号整数可以表示的最大（正）值为

```
2<sup>n</sup> - 1 = 1∗2<sup>n-1</sup> + 1∗2<sup>n-2</sup> + ... + 1∗2<sup>2</sup> + 1∗2<sup>1</sup> + 1∗2<sup>0</sup>
```

如果 x 是有符号的，十进制等效值为

```
d<sub>n-1</sub>∗ -(2<sup>n-1</sup>) + d<sub>n-2</sub>∗2<sup>n-2</sup> + ... + d<sub>2</sub>∗2<sup>2</sup> + d<sub>1</sub>∗2<sup>1</sup> + d<sub>0</sub>∗2<sup>0</sup>
```

有符号整数可以表示的最大（正）值为

```
2<sup>n-1</sup> - 1 = 0∗ -(2<sup>n-1</sup>) + 1∗2<sup>n-2</sup> + ... + 1∗2<sup>2</sup> + 1∗2<sup>1</sup> + 1∗2<sup>0</sup>
```

这称为 **补码** 表示。要确定有符号整数负值的表示，

- 1. 计算该数的 **反码**（即，将每个位替换为其补码）。
- 2. 将第一步生成的反码加 1。

### 8 位整数示例

假设你有一个微型系统，仅使用 8 位来表示一个数字。在此系统中，最大的无符号整数将是

```
11111111 = 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255
```

但同一个数字，如果被解释为有符号整数，则为

```
11111111 = -128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = -1
```

### 19.5.1 练习：有符号和无符号整数类型

你来充当计算机。
对于示例 19.4、示例 19.5 和示例 19.6，模拟计算机执行给定代码的操作，并说明你认为输出将是什么。然后亲自编译并运行代码，看看你的输出是否正确。如果你与计算机的输出不一致，尝试解释原因。

- 1. 示例 19.4 src/types/test1.cpp

```
#include <iostream>
using namespace std;
int main() {
    unsigned n1 = 10;
    unsigned n2 = 9;
    char *cp;
    cp = new char[n2 - n1];
    if (cp == 0)
        cout << "That's all!" << endl;
    cout << "bye bye!" << endl;
}
```

- 2. 示例 19.5 src/types/test2.cpp

```
#include <iostream>
using namespace std;
int main() {
    int x(7), y = 11;
    char ch = 'B';
    double z(1.34);
    ch += x;
    cout << ch << endl;
    cout << y + z << endl;
    cout << x + y * z << endl;
    cout << x / y * z << endl;
}
```

- 3. 示例 19.6 src/types/testct3.cpp

```
#include <iostream>
using namespace std;
bool test(int x, int y)
{
    return x / y;
}
int main()
{
    int m = 17, n = 18;
    cout << test(m,n) << endl;
    cout << test(n,m) << endl;
    m += n;
    n /= 5;
    cout << test(m,n) << endl;
}
```

- 4. 在任何计算或比较中混合使用有符号和无符号数通常是个坏主意。预测运行示例 19.7 的输出。

### 示例 19.7 src/types/unsigned.cpp

```
#include <iostream>
using namespace std;
int main()
{
    unsigned u(500);
    int i(-2);
    if (u > i)
        cout << "- u = " << i - u << endl;
    else
        cout << "u <= i" << endl;
    cout << "- u = " << i - u << endl;
    cout << "i + u = " << i + u << endl;
    cout << "u / i = " << u / i << endl;
    cout << "i + u = " << i + u << endl;
}
```

## 19.6 标准表达式转换

本节讨论表达式转换，包括通过提升或降级进行的隐式类型转换，以及通过各种强制转换机制进行的显式强制转换。

假设 x 和 y 是数值变量。形式为 x op y 的表达式既有值也有类型。在求值此表达式时，使用 x 和 y 的临时副本。如果 x 和 y 具有不同的类型，较短的类型可能需要在执行操作之前转换（扩展）。

保持数值不变的隐式转换称为提升。

### x op y 的自动表达式转换规则

- 1. 任何 bool、char、signed char、unsigned char、enum、short int 或 unsigned short int 都会提升到 int。这称为整型提升。

- 2. 如果在第一步之后，表达式是混合类型，则较小类型的操作数会提升到较大类型，表达式的值具有该类型。

- 3. 类型层次结构由图 19.1 中的箭头指示。

![](img/12fdd2321a174fc4308428425c32fe0d_601_0.png)

### 图 19.1 基本类型层次结构

无符号和 long 之间的关系取决于实现。例如，在将 int 实现为与 long 具有相同字节数的系统上，将无符号提升到 long 是不可能的，因此提升过程将跳过 long 并将无符号提升到 unsigned long。现在假设你有以下声明：

```
double d;
int i;
```



一般来说，像 `d = i;` 这样的提升通常行为良好。导致降级的赋值（如 `i = d;`）可能会导致信息丢失。假设编译器允许该赋值，`d` 的小数部分将被丢弃。示例 19.8 演示了我们讨论过的一些转换。

### 示例 19.8 src/types/mixed/mixed-types.cpp

```cpp
#include <iostream>
using namespace std;
int main() {
    int i, j = 88;
    double d = 12314.8723497;
    cout << "Initially d = " << d
         << " and j = " << j << endl;
    cout << "The sum is: " << "" << j + d << endl;
    i = d;
    cout << "after demoting d, i = " << i << endl;
    d = j;
    cout << "after promoting j, d = " << d << endl;
}
```

以下是编译和运行情况。

```
src> g++ mixed-types.cpp
mixed-types.cpp: In function ‘int main()’:
mixed-types.cpp:10: warning: converting to ‘int’ from ‘double’
src> ./a.out
Initially d = 12314.9 and j = 88
The sum is: 12402.9
after demoting d, i = 12314
after promoting j, d = 88
src>
```

还有一种隐式转换会在必要时进行。求值结果为指针、整型或浮点型值的表达式可以转换为 `bool`。如果该值为 0，结果为 `false`；否则结果为 `true`。示例 19.9 演示了这种转换。

### 示例 19.9 src/types/convert2bool.cpp

```cpp
#include <iostream>
using namespace std;
int main() {
int j(5);
int* ip(&j);
int* kp(0);
double y(3.4);
if(y)
cout << "y looks like true to me!" << endl;
else
cout << "y looks like false to me!" << endl;
cout << "ip looks like " << (ip ? "true" : "false") << endl;
cout << "kp looks like " << (kp ? "true" : "false") << endl;
while(--j)
cout << j << '\t';
}
cout << endl;
}
```

输出如下

```
src> ./a.out
y looks like true to me!
ip looks like true
kp looks like false
4 3 2 1
src>
```

## 19.6.1 练习：标准表达式转换

假设有以下声明：

```cpp
double d = 123.456;
int i = 789, j = -1;
uint k = 10;
```

- `d + i` 的类型和值分别是什么？
- `j + k` 的类型和值分别是什么？

- 进行诸如 `d = i;` 这样的提升时会发生什么？
- 进行诸如 `i = d;` 这样的降级时会发生什么？

## 19.7 显式转换

显式转换称为**强制转换**。强制转换有时是必要的，但容易被滥用，并可能成为错误的主要来源。C++ 的创建者 Bjarne Stroustrup 有记载建议尽可能少地使用它们。

由于源自 C 语言，C++ 支持旧式（不安全）的 C 风格强制转换

```
(type) expr
```

例如：

```
double d=3.14;
int i = (int)d;
```

C++ 还支持用于强制转换的替代构造函数样式语法：

```
Type t = Type(arglist)
```

强制转换会创建指定类型的临时值并将其压入程序栈。如果 `Type` 是类，则会创建一个临时对象，并由相应的转换构造函数进行初始化。如果 `Type` 是原生类型，`Type(arg)` 等价于 `(Type) arg`。临时值在栈上保留的时间仅足以对其所在的表达式求值。之后，它会被销毁。

例如：

```
double d = 3.14;
Complex c = Complex(d);
```

## 19.8 使用 ANSI C++ 强制转换进行更安全的类型转换

ANSI C++ 添加了四个带有模板样式语法的强制转换运算符，能够更清晰地表达程序员的意图，并使代码中的强制转换更容易被发现。

| 强制转换 | 描述 |
|---|---|
| `static_cast<type>(expr)` | 用于相关类型之间的转换 |
| `const_cast<type>(expr)` | 用于去除 const 或 volatile |
| `dynamic_cast<type>(expr)` | 用于在继承层次结构中安全导航 |
| `reinterpret_cast<type>(expr)` | 用于不相关类型之间的指针类型转换 |

### 19.8.1 static_cast 和 const_cast

`static_cast<DestType>(expr)` 将值 expr 转换为类型 DestType，前提是编译器知道从 expr 到 DestType 存在隐式转换。所有类型检查均在编译时完成。

```
static_cast<char>('A' + 1.0);
static_cast<double>(static_cast<int>(y) + 1);
```

static_cast 运算符用于相关类型之间的转换，例如一种指针类型到另一种、枚举类型到整型、或浮点型到整型。这些转换定义明确、可移植且可逆。编译器可以对每个 static_cast 应用一些最小的类型检查。

static_cast 无法去除 const 属性。为此必须使用 `const_cast<DestType>(expr)`，它会创建 expr 的非 const 版本。

在这种情况下，DestType 与 expr 的类型只能在 const 或 volatile 的存在与否方面有所不同。

对于 int 类型的 i，`static_cast<double>(i)` 会创建一个值为 i 的 double 类型临时变量。变量 i 本身不会被此强制转换更改。示例 19.10 包含这两种强制转换。

### 示例 19.10 src/ansicast/m2k.cpp

```cpp
// Miles are converted to kilometers.
#include <QtTextStream>

QTextStream cin(stdin);
QTextStream cout(stdout);
QTextStream cerr(stderr);

const double m2k = 1.609; // conversion constant

inline double mi2km(int miles) {
    return (miles * m2k);
}

int main() {
    int miles;
    double kilometers;
    cout << "Enter distance in miles: " << flush;
    cin >> miles;
    kilometers = mi2km(miles);
    cout << "This is approximately " << static_cast<int>(kilometers)
         << " km." << endl;
    cout << "Without the cast, kilometers = "
         << kilometers << endl;
    double* dp = const_cast<double*>(&m2k);
    cout << "m2k: " << m2k << endl;
    cout << "&m2k: " << &m2k << " : dp: " << dp << endl;
    cout << "*dp: " << *dp << endl;
    *dp = 1.892;
    cout << "Can we reach this statement? " << endl;
    return 0;
}
```

输出：

```
Enter distance in miles: 23
This is approximately 37km.
Without the cast, kilometers = 37.007
m2k: 1.609
&m2k: 0x8049048 dp: 0x8049048
*dp: 1.609
Segmentation fault
```

- 1 我们在这里试图做什么？

关于前面示例的一些观察如下：

- 混合表达式 miles * m2k 会被隐式扩展为 double。
- 安全的强制转换 static_cast<int>(kilometers) 将 double 值截断为 int。
- 该强制转换没有改变变量 kilometers。
- 我们尝试对 *dp 进行赋值的结果是未定义的。

### 去除 const

通常，`const_cast` 仅用于 `const` 引用和指向非 `const` 对象的指针。使用 `const_cast` 修改 `const` 对象具有未定义行为，因为 `const` 对象可能存储在只读内存中（操作系统会对其进行保护）。对于 `const int`，尝试通过去除 `const` 来更改它取决于编译器优化技术，这些技术经常通过预编译值替换将其优化掉。示例 19.11 表明可能出现的奇怪行为。

### 示例 19.11 src/casts/constcast1.cpp

```cpp
#include <iostream>
using namespace std;

int main() {
    const int N = 22;
    int* pN = const_cast<int*>(&N);
    *pN = 33;
    cout << N << '\t' << &N << endl;
    cout << *pN << '\t' << pN << endl;
}
```

输出：

```
22      0xbf91cfa0
33      0xbf91cfa0
```

使用 gcc 4.4.5 版本获得的前面输出，在您的系统上可能会不同，因为该行为是未定义的。

在本示例中，我们使用 `const_cast` 获取指向 `const int` 的普通指针。由于 `const int` 位于栈存储类中，尝试更改其内存不会导致段错误。编译器无法“优化掉”这个 `int`，而 `const_cast` 告诉它甚至不要尝试。

### 19.8.1.1 练习：static_cast 和 const_cast

- 1. 在示例 19.11 中，尝试将 `const int N = 22;` 移动到 `int main() {` 的上方或下方。观察并解释输出差异。

- 2. a. 预测示例 19.12 的输出。

```
EXAMPLE 19.12 src/casts/constcast2.cpp
#include <iostream>
void f2(int& n) {
++n;
}
void f1(const int& n, int m) {
if (n < m)
f2(const_cast<int&>(n));
}
int main() {
using namespace std;
int num1(10), num2(20);
f1(num1, num2);
cout << num1 << endl;
}
```

- b. 从 f1() 中对 f2() 的调用中删除 const_cast，并再次预测输出。

### 19.8.2 reinterpret_cast

`reinterpret_cast` 用于依赖于表示或系统的强制转换。示例包括不相关类型之间的转换（如 int 到指针），或不相关指针类型之间的转换（如 int* 到 double*）。它不能去除 const。`reinterpret_cast` 很危险，通常不可移植，应避免使用。





请考虑以下情况：

```
Spam spam;
Egg* eggp;
eggp = reinterpret_cast<Egg*>(&spam);
eggp->scramble();
```

reinterpret_cast 会拿一些 spam 并给我们一个 Egg 形状的指针，而不考虑类型兼容性。eggp 正在将 spam 的位重新解释为 egg 的位。在某些国家，这将是亵渎！

### 它到底用于什么？

有时，C 函数会返回一个指向开发者已知类型的 void*。在这种情况下，需要从 void* 到实际类型进行类型转换。如果你确定它指向一个 Egg，那么 reinterpret_cast<Egg*> 是应使用的适当转换。这种转换没有编译器或运行时检查。

例如，我们在 QMetaType 示例（示例 12.15）中对 void* 使用了 reinterpret_cast。

### 19.8.3 为什么不使用 C 风格转换？

C 风格转换已弃用，不应再使用。请考虑以下情况，它与前一个示例非常相似：

```
Apple apple;
Orange* orangep;
// other processing steps ...
orangep = (Orange*) &apple;
orangep->peel();
```

问题在于，仅通过查看这段代码，你无法判断开发者是否意识到苹果与橙子是兼容的。从表面上看，不清楚这是一个恰当的类型转换还是一个不可移植的指针转换。当然，它们可能都有 peel() 函数，但你能像剥橙子一样剥苹果吗？

此类转换导致的错误可能难以理解和纠正。如果需要系统相关的转换，最好使用 reinterpret_cast 而不是 C 风格转换，这样当出现问题时，在源代码中更容易定位这些问题的可能来源。

### 19.8.4 关于 explicit 转换构造函数的更多内容

第 2.12 节介绍了 explicit 转换构造函数。以下是另一个使用它的示例。

假设出于某种原因，你需要编写自己的 String 类。2 你可能会生成一个包含多个构造函数的类定义，如下所示：

```
class String {
    String(); // Creates an empty string of length 0
    String(const char* str); // Converts a char array to a String
    explicit String(int n); // Creates length n string, filled
    // with spaces
    ... other member functions - but not constructors ...
};
```

描述由以下客户端代码行生成的 String 对象 str1 和 str2。

```
...
String str1, str2; // construct two empty strings
str1 = "A";
str2 = 'A';
...
```

在赋值之后，你期望 str1 和 str2 相当相似，这并不不合逻辑：两个短 String 对象，每个都包含单个字符 'A'。但是，这取决于你如何实现转换构造函数（即，如何处理终止空字符），str1 确实会包含一个 'A' 和可能的空字符。但 str2 的赋值则是完全不同的故事。如果移除了 explicit 关键字，str2 将变成一个长度为 65、填充空格的 String。这是因为 char 'A' 会被提升为 int 65（'A' 的 ASCII 码），以便可以（隐式地）调用第三个构造函数。

指定第三个构造函数为 explicit 是避免此类误解的好方法。这样做会导致 str2 赋值产生编译错误；即，第三个构造函数不能被隐式调用——它只能被显式调用。因此，String 类将无法处理该行代码，编译器会报告错误。

1 尖叫军士长的声音：“所以，String 对你来说还不够好，嗯？”

## 19.9 重载特殊运算符

本节讨论如何使用运算符重载作为一种“语法糖”，使复杂对象看起来像简单类型、数组 [方括号] 或函数（圆括号）。

### 19.9.1 转换运算符

如前面在第 2.12 节中所见，你可以通过使用转换构造函数将类型转换引入编译器的类型系统。这使得可以将已有类型转换为新类型。要定义相反方向的转换，需要一个转换运算符。在第 5.3 节中，你学习了如何定义非简单类型上运算符的行为。转换运算符使用相同的机制来重载类型转换。

转换运算符与其他成员函数截然不同。它没有返回类型（甚至不是 void），也没有参数。当应用转换运算符时，它返回其命名类型的对象：即按函数体指定的方式转换宿主对象。转换运算符通常用于隐式使用，以便在需要时进行自动转换（例如，在解析函数调用时，如第 5.1 节所示）。

运行示例 19.13 中的程序时，你可以看到从 Fraction 到 double 和 QString 的用户定义转换的使用情况。

### 示例 19.13 src/operators/fraction/fraction-operators.cpp

```
#include <QString>
#include <QTextStream>
QTextStream cout(stdout);
class Fraction {
public:
Fraction(int n, int d = 1)
: m_Numerator(n), m_Denominator(d) {}
operator double() const {
return (double) m_Numerator / m_Denominator;
}
operator QString() const {
    return QString("%1/%2").arg(m_Numerator).arg(m_Denominator);
}

private:
    int m_Numerator, m_Denominator;
};
```

```
QTextStream& operator<<(QTextStream& os, const Fraction& f) {
    os << static_cast<QString>(f);
    return os;
}
```

```
int main() {
    Fraction frac(1,3);
    Fraction frac2(4);
    double d = frac;
    QString fs = frac;
    cout << "fs = " << fs << " d=" << d << endl;
    cout << frac << endl;
    cout << frac2 << endl;
    return 0;
}
```

- 转换构造函数。
- 转换运算符。
- 显式转换调用转换运算符。
- 显式构造函数调用。
- 调用转换运算符。
- 另一次转换运算符调用。
- 直接调用运算符 <<()。

以下是该程序的输出：

```
src/operators/fraction> ./fraction
fs= 1/3 d=0.333333
1/3
4/1
src/operators/fraction>
```

### 19.9.2 下标运算符 operator[]

许多列表和类数组类提供与数组一致但具有额外功能的接口。**下标运算符** `operator[]` 仅限于一个参数。它通常用于提供对容器元素的索引访问，如示例 5.16 所示。示例 19.14 定义了一个容器类，它内置了对越界数组索引的保护，并使用下标运算符 `operator[]`（）。

### 示例 19.14 src/operators/vect1/vect1.h

```
[ . . . ]
class Vec {
public:
  explicit Vec(int n = 10);
  ~Vec() {
    delete []m_P;
  }
  int& operator[](int i) {
    assert (i >= 0 && i < m_Size);
    return m_P[i];
  }
  int ub() const {
    return (m_Size - 1);
  }
private:
  int* m_P;
  int m_Size;
};

Vec::Vec(int n) : m_Size(n) {
  assert(n > 0);
  m_P = new int[m_Size];
}

[ . . . ]
```

- 访问 m_P[i]。
- 上界。

示例 19.15 中的客户端代码定义了一个 `Vec` 对象数组。这提供了类似于矩阵结构的东西，其中有一个固定维度和一个可能是可变的或稀疏的维度，具体取决于 `Vect` 的实现细节。`main()` 还包含一个用于数值输出的简单右对齐方法。

### 示例 19.15 src/operators/vect1/vect1test.cpp

```
#include "vect1.h"

int main() {
    Vect a(60), b[20];

    b[1][5] = 7;
    cout << " 1 element S = "<< b[1][5] << endl;
    for (int i = 0; i < a.ub(); ++i)
        a[i] = 2 * i + 1;
    for (int i = a.ub(); i >= 0; --i)
        cout << ( (a[i] < 100) ? " " : "" )
             << ( (a[i] < 10) ? " " : "" )
             << a[i]
             << ( (i % 10) ? " " : "\n" );
    cout << endl;
    cout << "Now try to access an out-of-range index"
         << endl;
    cout << a[62] << endl;
}
```

以下是程序的输出：

```
src/operators/vect1> ./vect1
1 element S = 7
119 117 115 113 111 109 107 105 103 101
99  97  95  93  91  89  87  85  83  81
79  77  75  73  71  69  67  65  63  61
59  57  55  53  51  49  47  45  43  41
39  37  35  33  31  29  27  25  23  21
19  17  15  13  11   9   7   5   3   1
```

现在尝试访问越界索引

```
vect1: vect1.h:16: int Vect::operator[](int):
Assertion failed `i >= 0 && i < m_Size' failed.
Aborted
src/operators/vect1>





## 19.9.3 函数调用运算符

函数调用运算符 operator() 可作为非静态成员函数进行重载。它常用于提供可调用接口、迭代器或多索引下标运算符。它比 operator[] 更灵活，因为它可以针对不同的签名进行重载。在示例 19.16 中，有一个用于 Matrix 类的多下标运算符。

### 示例 19.16 src/operators/matrix/matrix.h

```
[ . . . . ]
class Matrix {
public:
Matrix(int rows, int cols); 1
Matrix(const Matrix& mat); 2
~Matrix();
double& operator()(int i, int j);
double operator()(int i, int j) const;
// Some useful Matrix operations
Matrix operator+(const Matrix& mat); 3
Matrix operator-(const Matrix& mat) const; 4
Matrix operator*(const Matrix& mat) const; 5
bool operator==(const Matrix& mat) const;
int getRows() const;
int getCols() const;
QString toString() const;
private:
int mRows, mCols;
double **mNumArray;
//Some refactoring utility functions
void sweepClean(); 6
void clone(const Matrix& mat); 7
double rprod(int row, const Matrix& mat, int col) const;
/* Computes dot product of the host's row with mat's col. */
};
[ . . . . ]
```

- 1. 分配并清零所有单元格。
- 2. 拷贝构造函数；克隆 mat。
- 3. 删除主机内容；克隆 mat。
- 4. 矩阵加法。
- 5. 矩阵乘法。
- 6. 删除主机中的所有单元格。
- 7. 使用新内存创建主机的副本。

示例 19.17 实现了所需的两个多下标运算符版本——一个用于从 Matrix 获取值，另一个用于设置值。请注意，此实现使用了（未受保护的）数组下标，这是 C/C++ 数组的原生功能。这种用于正确处理底层数组的谨慎代码有助于为 Matrix 类提供安全可靠的公共接口，该接口使用（带范围检查的）函数调用下标。

### 示例 19.17 src/operators/matrix/matrix.cpp

```
[ . . . ]

double Matrix::operator()(int r, int c) const {
    assert(r >= 0 && r < m_Rows && c >= 0 && c < m_Cols);
    return m_NumArray[r][c];
}

double& Matrix::operator()(int r, int c) {
    assert(r >= 0 && r < m_Rows && c >= 0 && c < m_Cols);
    return m_NumArray[r][c];
}
```

示例 19.18 显示了构造函数的实现，它需要知道此 Matrix 需要多少行和多少列。

### 示例 19.18 src/operators/matrix/matrix.cpp

```
[ . . . ]

Matrix::Matrix(int rows, int cols): m_Rows(rows), m_Cols(cols) {
    m_NumArray = new double*[rows];
    for (int r = 0; r < rows; ++r) {
        m_NumArray[r] = new double[cols];
        for (int c = 0; c < cols; ++c)
            m_NumArray[r][c] = 0;
    }
}
```

构造函数为 Matrix 中每个单元格分配 double 值的空间，因此在示例 19.19 中实现的析构函数必须删除每个这样的单元格。我们将删除代码提取出来，以防需要实现其他成员函数。

### 示例 19.19 src/operators/matrix/matrix.cpp

```
[ . . . ]

void Matrix::sweepClean() {
    for (int r = 0; r < m_Rows; ++r)
        delete[] m_NumArray[r];
    delete[] m_NumArray;
}

Matrix::~Matrix() {
    sweepClean();
}
```

### 19.9.3.1 练习：函数调用运算符

完成 Matrix 类成员函数的实现，并编写客户端代码来彻底测试该类。

## 19.10 运行时类型识别

本节介绍 dynamic_cast 和 typeid 两个运算符，它们支持运行时类型识别（RTTI）。

将基类指针转换为派生类指针称为**向下转型**，因为从基类到派生类的转换被视为沿类层次结构向**下**移动。

在操作类型层次结构时，有时需要将指针下转型为更具体的类型。如果不进行下转型，则只能使用指针类型（基类）的接口。下转型的一种常见用例是在接受基类指针的函数内部。

RTTI 使程序员能够安全地将对象的指针和引用从基类转换为派生类类型。

dynamic_cast<D*>(ptr) 接受两个操作数：指针类型 D* 和多态类型 B* 的指针 ptr。如果 D 是 B 的基类（或 B 与 D 相同）

dynamic_cast<D*>(ptr) 是一个上转型（或根本不是转换），相当于 static_cast<D*>(ptr)。但如果 ptr 持有类型 D 对象的地址，其中 D 从 B 派生，则该运算符返回类型 D* 的下转型指针，指向同一个对象。如果转换不可能，则返回空指针。

dynamic_cast 执行运行时检查，以确定指针/引用转换是否有效。例如，假设你正在处理 QWidget* 集合。示例 19.20 显示了对 QWidget 集合的操作。进一步假设，你只想对按钮和旋转框进行操作，而让其他小部件保持不变。

### 示例 19.20 src/rtc/dynamic_cast.cpp

```
[ . . . ]
int processWidget(QWidget* wid) {
    if (wid->inherits("QAbstractSpinBox")) {
        QAbstractSpinBox* qasbp =
            static_cast<QAbstractSpinBox*>(wid);
        qasbp->setAlignment(Qt::AlignHCenter);
    }
    else {
        QAbstractButton* buttonPtr =
            dynamic_cast<QAbstractButton*>(wid);
        if (buttonPtr) {
            buttonPtr->click();
            qDebug() << QString("I clicked on the %1 button:")
                     .arg(buttonPtr->text());
        }
        return 1;
    }
    return 0;
}
[ . . . ]
QVector<QWidget*> widvec;
widvec.append(new QPushButton("OK"));
widvec.append(new QCheckBox("Checked"));
widvec.append(new QComboBox());
widvec.append(new QMenuBar());
widvec.append(new QCheckBox("With Fries"));
widvec.append(new QPushButton("Mooo!!!!"));
widvec.append(new QDateTimeEdit());
widvec.append(new QDoubleSpinBox());
```

```cpp
foreach (QWidget* widpointer, widvec) {
    processWidget(widpointer);
}
return 0;
}
```

- 1. 仅适用于由 moc 处理的 QObject。
- 2. 如果非空，则是有效的 QAbstractButton。

**注意**
qobject_cast（第 12.2 节）比 dynamic_cast 更快，但仅适用于 QObject 派生类型。

从运行时开销来看，dynamic_cast 的成本要高得多——可能是 static_cast 成本的 10 到 50 倍。然而，它们不是可互换的操作，并在不同情况下使用。

### 19.10.1 typeid 运算符

RTTI 中的另一个运算符是 typeid()，它返回关于其参数的类型信息。例如：

```cpp
void f(Person* pRef) {
    if(typeid(pRef) == typeid(Student)) {
        // pRef is actually a reference to a Student object.
        // Proceed with Student-specific processing.
    }
    else {
        // Nope! The object referred to by pRef is not a Student.
        // Proceed to do whatever alternative stuff is required.
    }
}
```

typeid() 返回与参数类型对应的 type_info 对象。

如果两个对象是相同类型，则它们的 type_info 对象应相等。typeid() 运算符可用于多态类型或非多态类型。它也可用于基本类型和自定义类。此外，typeid() 的参数可以是类型名或对象名。

以下是基于 g++ 4.4 的 `type_info` 类的一种可能实现：

```
class type_info {
private:
    type_info(const type_info&);
    // cannot be copied by users
    type_info& operator=(const type_info&);
    // implementation-dependent representation
protected:
    explicit type_info(const char *name);
public:
    virtual ~type_info();
    bool operator==(const type_info&) const;
    bool operator!=(const type_info&) const;
    bool before(const type_info& rhs) const;
    const char* name() const;
    // returns a pointer to the name of the type
};
// [...]
```

## 19.11 成员选择运算符

成员选择运算符有两种形式：

- `pointer->memberName`
- `object->memberName`

它们看起来相似，但存在重要区别：

- 第一个是二元运算符，第二个是一元运算符。
- 第一个是全局运算符且不可重载；第二个是可重载的成员函数。

当为类定义时，一元 `operator->()` 应返回指向具有名为 `memberName` 的成员的对象的指针。

实现 `operator->` 的对象通常称为**智能指针**。智能指针之所以得名，是因为它们可以被编程得比普通指针“更智能”。例如，`shared_ptr` 是一种智能指针，它维护指向 `QObject` 的引用计数指针。如果最后一个共享指针被删除，则会删除共享的 `QObject`。





智能指针的示例包括

- STL 风格的迭代器
- QPointer, QSharedDataPointer, QSharedPointer, QWeakPointer, QScopedPointer, QExplicitlySharedDataPointer
- auto_ptr，即 STL 智能指针

这些智能指针是模板类。

示例 19.21 展示了 QSharedPointer 定义的一部分。

```cpp
EXAMPLE 19.21 src/pointers/autoptr/qsharedpointer.h
template <class T>
class QSharedPointer {
public:
    QSharedPointer();
    explicit QSharedPointer(T* ptr);
    T& operator*() const;
    T* operator->() const;

    bool isNull() const;
    operator bool() const;
    bool operator!() const;

};
// [...]
```

如果指针所指向的对象被销毁时指针会自动设置为 0，则称指针 <T> 是类型 T 的 QObject 的受保护指针。QSharedPointer、QPointer 和 QWeakPointer 均提供此功能。以下是一段代码片段，展示了如何以类似于普通指针的方式使用智能指针：

```cpp
[...]
QPointer<QIntValidator> val = new QIntValidator(someParent);
val->setRange(20, 60);
[...]
```

在第二行代码中，val 返回指向新分配对象的指针，并用于访问 setRange() 成员函数。

## 19.12 练习：类型与表达式

1. 假设你被要求使用一个编写糟糕的类库，且无法对其进行改进。（这种情况是可能发生的！）示例 19.22 包含这样一个编写糟糕的示例类及一个使用它的小程序。程序逻辑展示了一些对象被创建并传递给一个以 `const` 引用（一种不修改它们的隐含承诺）方式接收它们的函数，然后打印一个算术结果。不幸的是，由于该类编写糟糕，过程中会出错。

```cpp
EXAMPLE 19.22 src/const/cast/const.cc
#include <iostream>
using namespace std;

class Snafu {
public:
    Snafu(int x) : mData(x) {}
    void showSum(Snafu & other) const {
        cout << mData + other.mData << endl;
    }

private:
    int mData;
};

void foo(const Snafu & myObject1,
         const Snafu & myObject2) {
    // [ ... ]
    myObject1.showSum(myObject2);
}

int main() {
    Snafu myObject1(12345);
    Snafu myObject2(54321);

    foo(myObject1, myObject2);
}
```

回答以下问题：

- a. 出了什么问题？
- b. 对类做何更改可以修复它？

不幸的是，你无法更改该类。想出至少两种在不更改类定义的情况下修复程序的方法。其中哪种是最好的，为什么？

- c. 示例 19.23 是一个创建类的不完整尝试，该类用于统计每次实例化时对象数据被打印的次数。检查程序并使其正常工作。

```cpp
EXAMPLE 19.23 src/cast/cast/const2.cc

#include <iostream>

using namespace std;

class Quux {
public:
    Quux(int initializer) :
        mData(initializer), printcounter(0) {}
    void print() const;
    void showprintcounter() const {
        cout << printcounter << endl;
    }

private:
    int mData;
    int printcounter;
};

void Quux::print() const {
    cout << mData << endl;
}

int main() {
    Quux a(45);
    a.print();
    a.print();
    a.print();
    a.showprintcounter();
    const Quux b(246);
    b.print();
    b.print();
    b.showprintcounter();
    return 0;
}
```

## 19.13 复习问题

- 1. 语句与表达式有什么区别？
- 2. 重载运算符与函数有什么区别？
- 3. 有哪些方法可以将新类型引入 C++？
- 4. 哪个强制转换运算符最适合数值？
- 5. 当将 int 变量赋值给 double 值时会发生什么？
- 6. 哪个强制转换运算符最适合通过多态层次结构进行向下转换？
- 7. 为什么 ANSI 强制转换优于 C 风格强制转换？
- 8. 在什么情况下可能会以合理的方式使用 reinterpret_cast？

# 作用域与存储类

标识符具有 *作用域*，对象具有 *存储类*，变量两者皆有。在本章中，我们讨论声明与定义的区别，以及如何确定标识符的作用域和对象的存储类。

### 20.1 声明与定义

任何标识符在使用前都必须被声明或定义。**声明一个名称**意味着告诉编译器将该名称与什么类型关联。

**定义一个对象**，或变量，意味着分配空间并（可选地）赋予一个初始值。例如，

```cpp
double x, y, z;
char* p;
int i = 0;
QString message("Hello");
```

**定义一个函数**意味着在一段 C++ 语句块中完全描述其行为。例如，

```cpp
int max(int a, int b) {
 return a > b ? a : b;
}
```

定义一个类意味着通过一系列函数和数据成员的声明来指定其结构，如示例 20.1 所示。其中，类定义告诉编译器该类的对象需要多少内存。

示例 20.1 src/early-examples/decdelf/point.h

```cpp
class Point {
public:
    Point(int x, int y, int z);
    int distance(Point other);
    double norm() const {
        return distance(Point(0,0,0));
    }
private:
    int m_Xcoord, m_Ycoord, m_Zcoord;
};
```

- 1. 类头。
- 2. 构造函数声明。
- 3. 函数声明。
- 4. 声明与定义。
- 5. 数据成员声明。

示例 20.2 包含一些不是定义的声明。

示例 20.2 src/early-examples/decdelf/point.cpp

```cpp
extern int step;
class Map;
int max(int a, int b);
```

- 1. 对象（变量）声明。
- 2. （前置）类声明。
- 3. 全局（非成员）函数声明。

每个不是定义的声明都向编译器（将由链接器强制执行）传递一个隐含承诺，即声明的名称将在程序其他某个适当位置定义。

每个定义都是一个声明。在任何作用域中，任何名称只能有一个定义，但可以有多个声明。

**注意** 变量初始化在 C++ 中看似“可选”。但变量初始化总是会发生——无论是否指定。形式如下的语句

```cpp
TypeT var;
```

会导致变量 var 进行默认初始化。默认初始化意味着由编译器提供一个值。对于简单类型（例如，int、double、char），默认值是未定义的，即该值可能是零，也可能是分配给 var 的内存中碰巧存在的一些随机垃圾值。对于类对象，该值由默认构造函数确定（如果存在）；否则，编译器会报告错误。因此，强烈建议为所有变量定义提供一个精心选择的初始值；否则，可能会出现难以定位的无效结果或奇怪的运行时错误。值得重复这一规则：所有对象和变量都应在创建时（或创建后立即）正确初始化。

### 20.2 标识符作用域

每个标识符都有一个由其声明位置决定的作用域。程序中标识符的作用域是指可以识别和使用该标识符的程序区域。尝试在其作用域之外使用名称是一个错误。

同一名称可以在不同作用域中声明/使用。歧义的解决方式如下：

- 1. 使用来自最局部作用域的名称。
- 2. 如果名称在最局部作用域中未定义，则将使用最近封闭作用域中定义的同一名称。
- 3. 如果名称在任何封闭作用域中都未定义，编译器会报告错误。

我们在 C++ 中讨论六种不同的作用域：

- 1. 块作用域（局限于一段语句块）
- 2. 函数作用域（函数的整个范围）¹
- 3. 类作用域（类的整个范围，包括其成员函数定义）
- 4. 命名空间作用域（具有类作用域特征的可扩展块作用域）
- 5. 文件作用域（从声明到一个源代码文件的底部）
- 6. 全局作用域（类似于文件作用域，但可以扩展到多个源代码文件）

### 20.2.1 标识符默认作用域——更多细节

我们考察六种主要作用域并提供一些示例：

- 1. 块作用域。

在花括号 { ... } 内部（`namespace` 块除外）或在函数参数列表中声明的标识符具有 **块作用域**。块作用域从声明处延伸到封闭的右花括号。

- 2. 函数作用域。

一个 **标签** 是后跟冒号 (:) 的标识符。C/C++ 函数中的标签有自己的作用域。它们在整个函数定义中，在声明前后都可识别。C 和 C++ 支持一种非常罕见且（名副其实）被摒弃的 `goto` 语句，该语句需要一个标签。使其作用域独特之处在于，标签（即自我声明）可以出现在引用它的第一条语句（例如 `goto`）之后。示例 20.3 展示了强烈不推荐使用的 `goto` 语句及其相关标签的用法示例。

```cpp
EXAMPLE 20.3 src/goto/goto.cpp

[ ... ... ]
int look() {
    int i=0;
    for (i=0; i<10; ++i) {
        if (i == rand() % 20)
```

¹ 只有标签具有函数作用域。





    goto found;
}
return -1;

found:
    return i;
}
[ . . . . ]

- 1. 最好使用 break 或 continue。
- 2. goto 充当标签的前向声明。

标签的一个相关但危险性较小的用法是在 switch 语句块中。switch 语句是一种计算得出的 goto 语句，由于其动作包含在单个块中，因此不会产生 goto 可能引起的同类验证问题。示例 20.4 展示了 switch 用法的示例。

### 示例 20.4 src/switch/switchdemo.cpp

```
#include <QTextStream>
#include "usermanager.h"

QTextStream cout(stdout);
QTextStream cin(stdin);
enum Choices { LOAD = 1, ADD, CHANGE, CHECK, SAVE, LIST, QUIT };   1

// Function Prototypes
void addUsers(UserManagers&);
void changePassword(UserManagers&);
Choices menu();

// etc.

int main() {
    // some code omitted
    while (1) {
        switch (menu()) {   2
        case LOAD:
            cout << "Reading from file ...\n"
                << um.loadList() << " loaded to list"
                << endl;
        break;
        case ADD:
            cout << "Adding users to the list ..." << endl;
            addUsers(um);
            break;
        case SAVE:
            cout << "Saving changes ...\n"
            << um.saveList() << " users in file" << endl;
            break;
        case CHANGE:
            cout << "Changing password ..." << endl;
            changePassword(um);
            break;
        case CHECK:
            cout << "Checking a userid/pw combo ..." << endl;
            checkUser(um);
            break;
        case LIST:
            cout << "Listing users and passwords ...\n";
            um.listUsers();
            break;
        case QUIT:
            cout << "Exiting the program ..." << endl;
            return 0;
        default:
            cout << "Invalid choice! " << endl;
        }
    }
}
```

- 1. enums 在第 19 章 "Types and Expressions" 中讨论。
- 2. menu() 从用户处获取一个值。

如前面在第 19.2.2 节中所观察到的，case 标签（default 除外）与普通标签不同，因为它们必须是整型常量。case 标签的作用域是整个 switch 语句，因此你可以称其为 switch 作用域。标签有时用于解决各种兼容性问题。例如，标签用于防止 C++ 编译器在某些类定义中对 signals: 和 slots: 声明感到困惑（第 8.3 节）。

> **注意**
> 尽管 goto 是 C++ 语言的一部分，但你不应该使用它。

## 3. 命名空间作用域。

在命名空间内声明的标识符具有**命名空间作用域**。它可以在命名空间定义中，声明**下方**的任何位置使用。命名空间定义是**开放**的，可以被扩展。对同一命名空间的后续定义只是向其中添加项目，如示例 20.5 所示。任何尝试在命名空间**内**重新定义项目都会产生编译错误。

### 示例 20.5 src/namespace/openspace/opendemo.txt

```
//File: a.h
#ifndef A_H_
#define A_H_

#include <iostream>
namespace A {
    using namespace std;
    void f() { cout << "f from A\n"; }
    void g() { cout << "g from A\n"; }
}
#endif

//File: new_a.h
#ifndef NEW_A_H_
#define NEW_A_H_
#include <iostream>

namespace A {
    //void k() { h(); }       1
    //void g() { cout << "Redefine g()\n"; }   2
    void h() {
        cout << "h from newA\n";
        g();
    }
}
#endif

//File: opendemo.cpp
#include "a.h"
#include "new_a.h"

int main() {
    using namespace A;
    f();
    h();
}
/*Run
openspace> ./a.out
f from A
h from newA
g from A
openspace>
*/
```

- 1. 错误！
- 2. 错误！

## 4. 类作用域。

在类定义内声明的标识符具有类作用域。类作用域是类定义中的任何位置或成员函数体内。

## 5. 文件作用域。

声明不在花括号之间的标识符，如果被声明为 static，可以具有文件作用域。其作用域从声明处延伸到文件末尾。关键字 static 将标识符对其他源文件隐藏，并将其作用域限制在声明它的文件中。文件作用域变量不能被声明为 extern 并从另一个文件访问。

文件作用域变量，因为它们未被导出，因此不会扩展（污染）全局命名空间。它们常用于 C 程序中，因为 C 没有类似于类成员 private 的实现隐藏特性。

- 1. 在引用成员的声明上方包含内联函数定义。
- 2. 请记住，非静态成员的作用域不包括静态成员函数体。

> 文件作用域在 C++ 中可用，以便与 C 保持向后兼容，但应尽可能使用命名空间或静态类成员代替。

## 6. 全局作用域。

声明不在花括号之间且未被声明为 `static` 的标识符被认为具有**全局作用域**。此类标识符的作用域从声明处开始，一直到源代码文件的底部，但可以通过使用 `extern` 关键字将其扩展到其他源文件。`extern` 声明可用于访问其他源文件中全局定义的标识符。

在 C++ 中，为变量使用全局作用域是不必要的。一般来说，只有类和命名空间应在全局作用域中定义。如果你需要一个“全局”变量，可以通过使用 `public static` 类成员或 `namespace` 成员来实现类似的效果。因为编译器一次只处理一个源文件，只有链接器（或模板编译器）会对全局作用域和文件作用域做出强烈区分，如示例 20.6 所示。

### 示例 20.6 全局作用域与文件作用域

```
In file 1:
int gi;        // global
int g2;        // global
static int g3; // keyword static limits g3 to file scope
(etc.)

In file 2:
int gi;        // linker error!
extern int g2; // OK, share variable space
static int g3; // okay, 2 different variable spaces
(etc.)
```

`namespace` 中的标识符可以通过使用**作用域解析运算符** `NamespaceName::` 来全局可用。它还可以通过 `using` 关键字在不使用作用域解析的情况下提供给其他作用域。

命名空间变量和静态类成员具有静态存储，可以全局访问。它们类似于全局变量，但不会扩展（污染）全局命名空间。有关更多详细信息，请参见第 20.4 节。

## 20.2.2 文件作用域与块作用域及 operator::

你已经见过并使用了作用域解析运算符，用于扩展类的作用域或通过 ClassName:: 访问其成员。类似的语法用于通过 NamespaceName:: 访问命名空间中的单个符号。C++ 还具有一个（一元）文件作用域解析运算符 ::，它允许从封闭作用域内部访问全局、命名空间或文件作用域对象。以下练习涉及在各种作用域中使用此运算符。

### 20.2.2.1 练习：文件作用域与块作用域及 operator::

- 1. 确定示例 20.7 中每个变量的作用域。
- 2. 扮演计算机并预测程序的输出。

### 示例 20.7 src/early-examples/scopex.cpp

```
#include <iostream>
using namespace std;

long x = 17;
float y = 7.3;
static int z = 11;

class Thing {
    int m_Num;
public:
    static int s_Count;
    Thing(int n = 0) : m_Num(n) { ++s_Count; }
    ~Thing() { --s_Count; }
    int getNum() { return m_Num; }
};

int Thing::s_Count = 0;
Thing t(11);

int fn(char c, int x) {
  int z = 5;
  double y = 6.933;
  { char y;
    Thing z(4);
    y = c + 3;
    ::y += 0.3;
    cout << y << endl;
  }
  cout << Thing::s_Count
       << endl;
  y /= 3.0;
  ::z++;
  cout << y << endl;
  return x + z;
}

int main() {
  int x, y = 10;
  char ch = 'B';
  x = fn(ch, y);
  cout << x << endl;
  cout << ::y << endl;
  cout << ::x / 2 << endl;
  cout << ::z << endl;
}
```

- 1. 作用域：_______________
- 2. 作用域：_______________
- 3. 作用域：_______________
- 4. 作用域：_______________
- 5. 作用域：_______________
- 6. 作用域：_______________
- 7. 作用域：_______________
- 8. 作用域：_______________
- 9. 作用域：_______________
- 10. 作用域：_______________
- 11. 作用域：_______________
- 12. 作用域：_______________





- 13 作用域：________
- 14 作用域：________
- 15 作用域：________

## 20.3 存储类

每当创建对象时，空间会在四个可能的位置之一分配。每个这样的位置都称为一个**存储类**。

> **注意**
> **作用域**是指可以访问标识符的代码区域。**存储类**是指内存中的位置。

- 1. **静态区**—全局变量、`static` 局部变量和 `static` 数据成员存储在静态存储区中。静态对象的生命周期从其对象模块加载时开始，到程序终止时结束。常用于指针、简单类型和字符串常量，较少用于复杂对象。

- 2. **程序栈**（自动存储—`auto`*）—函数参数、局部变量、返回值和其他临时对象存储在栈上。执行对象定义时，会自动分配栈存储。此存储区中的对象局限于函数或语句块。⁵ 对于局部（块作用域）变量，其生命周期由执行代码周围的花括号决定。

* 可选关键字 `auto` 几乎从不使用。
⁵ 或另一个对象的成员。

- 3. **堆**或自由存储（动态存储）—通过 `new` 创建的对象。堆对象的生命周期完全由 `new` 和 `delete` 的使用决定。一般来说，堆对象的分配和释放应保留在精心封装的类中。

- 4. 另一种存储类，是从 C 语言遗留下来的，称为**寄存器**。它是一种专门的自动存储形式，由相对少量的最快可用内存组成——通常位于 CPU 上。

可以通过在变量声明中使用关键字 `register` 来请求此类存储。大多数 C++ 编译器会忽略此关键字并将此类变量放在栈上，但可能具有更高的寄存器内存访问优先级。为对象请求此存储类意味着你不能使用取地址运算符（`&`）获取其地址。

### 20.3.1 全局、static 和 QObject

通常用两个理由来证明赋予对象全局作用域是合理的：

- 1. 它需要与应用程序相同的生命周期。

- 2. 它需要从应用程序的多个位置访问。

在 C++ 中，应尽可能避免使用全局作用域，而改用其他机制。但是，你仍然可以将全局作用域标识符用于以下情况：

- • 类名

- • 命名空间名

- • 全局指针 `qApp`，它指向正在运行的 `QApplication` 对象。

通过将全局对象转换为 `static` 类成员或 `namespace` 成员，可以在保持对象对多个源代码模块可访问的同时，避免增大全局命名空间的大小。

> **static 和 QObject**
> 
> 创建 `QObject` 或其他有趣的类⁶ 时，重要的是确保它们的析构函数不会在 `qApp`（单例 `QApplication`）被销毁后被调用（即 `main()` 执行完毕后）。

在 qApp 被销毁后仍然存在的 static QObjects（以及其他复杂对象）可能会出现清理代码问题。这是因为在 qApp 被销毁时，它会带走许多其他对象。一般来说，你需要控制所有复杂对象的销毁顺序。确保这一点的一种方法是：确保在栈上（或堆上）分配的每个 QObject 都是栈上已有 QObject 的子对象/孙对象等。QApplication（或其派生实例）是所有这些对象中“最根本”的栈对象，因此你应尽量使其成为“最后存活的 QObject”。这使得 qApp 成为应用程序中任何孤儿 QObject 的“终极祖先”的良好选择。

### 20.3.1.1 全局和 const

const 全局变量的作用域与普通全局变量略有不同。默认情况下，声明为 const 的全局对象具有文件作用域。与在所有块之外声明的 static 对象不同，可以通过在初始化点将其声明为 extern 来将全局 const 导出到其他文件。例如，在一个文件中，你可以拥有示例 20.8 中的代码。

### 示例 20.8 src/const/globals/chunk1.cpp

```cpp
const int NN = 10;        // file scope
const int MM = 44;        // file scope
extern const int QQ = 7;  // can be accessed from other files

int main() {
  // NN = 12;            // error
  // int array[NN];      // okay
  // QQ++;               // error
  double darray[QQ];      // error
  return 0;
}
```

在另一个文件中，你可能拥有示例 20.9 中的代码。

### 示例 20.9 src/const/globals/chunk2.cpp

```cpp
extern const int NN = 22;  // a different constant
extern const int MM;       // error
// declare global constant - storage allocated elsewhere
extern const int QQ;       // external declaration

void newFunction() {
    int x = QQ + NN;
}
```

示例 20.9 有一个与示例 20.8 中同名的 const 互不相关的 const int NN。示例 20.9 可以因为 extern 修饰符而共享 const int QQ 的使用。示例 20.9 不能通过将 NN 声明为 extern 来访问文件作用域的 const NN。

### 20.3.2 练习：存储类

在示例 20.10 中，识别每个对象的创建/定义的作用域/存储类。如果存在名称冲突，请描述错误。

### 示例 20.10 src/storage/storage.cpp

```cpp
#include <QString>

int i;
static int j;
extern int k;
const int l=10;
extern const int m=20;

class Point
{
public:
    QString name;
    QString toString() const;
private:
    static int count;
    int x, y;
};

int Point::count = 0;

QString Point::toString() const {
    return QString("%1,%2").arg(x).arg(y);
/* Scope: ______      Storage class: ______ */
}

int main(int argc, char** argv)
{
   int j;
   register int d;
   int* ip = 0;
   ip = new int(4);
   Point p;
   Point* p2 = new Point();
}
```

| 行 | 作用域 | 存储类 |
|------|-------|---------------|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| 6 | | |
| 7 | | |
| 8 | | |
| 9 | | |
| 10 | argc 和 argv 的作用域/存储类： | |
| 11 | | |
| 12 | | |
| 13 | | |
| 14 | | |
| 15 | | |

## 20.4 命名空间

在 C 和 C++ 中，有一个包含以下内容的全局作用域：

- - 所有全局函数和变量的名称
- - 对所有程序都可用的类和类型名称

类是将名称（成员）归类于共同标题（类名）下的一种方式，但有时希望对名称进行更高层级的分组。

命名空间机制提供了一种将全局作用域划分为单独命名的子作用域的方法。这有助于避免在开发使用存在名称冲突的模块的程序时可能出现的命名冲突。定义命名空间的语法是

```cpp
namespace namespaceName { decl1, decl2, ... }
```

可选的 namespaceName 可以使用任何合法标识符。示例 20.11 和示例 20.12 在不同文件中定义两个独立的命名空间，每个命名空间都包含同名的函数。

### 示例 20.11 src/namespace/a.h

```cpp
#include <iostream>
namespace A {
    using namespace std;
    void f() {
        cout << "f from A\n";
    }

    void g() {
        cout << "g from A\n";
    }
}
```

### 示例 20.12 src/namespace/b.h

```cpp
#include <iostream>
namespace B {
    using namespace std;
    void f() {
        cout << "f from B\n";
    }

    void g() {
        cout << "g from B\n";
    }
}
```

示例 20.13 包含两个头文件，并使用作用域解析来调用任一文件中声明的函数。

### 示例 20.13 src/namespace/namespace1.cc

```cpp
#include "a.h"
#include "b.h"

int main() {
    A::f();
    B::g();
}
```

### 输出：

f from A
g from B

using 关键字使命名空间的单个成员可以在不进行作用域解析的情况下被引用。语法有两种形式：

- 1. using 指令

```cpp
using namespace namespaceName
```

将整个命名空间导入当前作用域。

- 2. using 声明

```cpp
using namespaceName::identifier
```

将该命名空间中的特定标识符导入当前作用域。

必须小心，确保当标识符出现在多个包含的命名空间中时不会产生歧义。我们在示例 20.14 中展示了这样一个歧义函数调用的示例。

### 示例 20.14 src/namespace/namespace2.cc

```cpp
#include "a.h"
#include "b.h"

int main() {
    using A::f;
    F();
    using namespace B;
}
```



```
g();
f();
}
```

### 输出:

```
f from A
g from B
f from A
```

- 1 声明—将 A::f() 引入作用域。
- 2 将 B 中的所有内容引入作用域。
- 3 可以。
- 4 歧义！

**提示**

为确保各个命名空间的名称唯一，程序员有时需要生成极长的命名空间名称。您可以使用类似下面的命令为长命名空间名称轻松引入别名：

`namespace xyz = verylongcomplicatednamespacename;`

### 20.4.1 匿名命名空间

没有名称的命名空间是一个 **匿名命名空间**。这类似于 `static` 全局变量或文件作用域标识符。从该点起直到文件末尾均可访问。7

示例 20.15 展示了匿名命名空间如何消除对 `static` 全局变量的需求。

除非它出现在另一个命名空间内部（语言允许这样做），在这种情况下，作用域会被其封闭命名空间的括号进一步缩小。

### 示例 20.15 src/namespace/anonymous.h

```
namespace {
const int MAXSIZE = 256;
}

void f1() {
int s[MAXSIZE];
}
```

### 20.4.2 开放命名空间

任何命名空间定义都是 **开放** 的，这意味着您可以通过声明一个同名但包含新项目的第二个命名空间，向现有命名空间添加成员。新项目将按照编译器遇到命名空间声明的顺序追加到命名空间中。

类与命名空间类似，但类不是开放的，因为它们必须作为对象创建的模式。

using 指令不会扩展其使用所在的作用域；它将指定命名空间中的名称导入当前作用域。

本地定义的名称优先于来自 *命名空间* 的名称（后者仍可使用作用域解析运算符访问）。

### 20.4.3 命名空间、静态对象和 extern

在命名空间内声明的对象隐式为 *静态*，这意味着它们在整个应用程序中只创建一次。一个 *静态* 对象的初始化必须且只能存在于一个 C++ 模块中。要声明（而非定义）一个 *静态*（全局或 *命名空间*）对象，请使用关键字 *外部*。8 示例 20.16 展示了如何声明 *命名空间* 变量。

### 示例 20.16 src/qstd/qstd.h

```
[ ... ]
namespace qstd {

    // declared but not defined:
```

*即使在命名空间内部！*

```
extern QTextStream cout;
extern QTextStream cin;
extern QTextStream cerr;

// function declarations:
bool yes(QString yesNoQuestion);
bool more(QString prompt);
int promptInt(int base = 10);
double promptDouble();
void promptOutputFile(QFile& outfile);
void promptInputFile(QFile& infile);
};
{ . . . . }
```

函数和类可以在命名空间的头文件中声明或定义。但是，命名空间中的每个顶级对象（即非命名空间函数局部的对象）如果未在头文件中定义，则必须在 .cpp 文件中定义，如示例 20.17 所示。

### 示例 20.17 src/qstd/qstd.cpp

```
[ . . . . ]
QTextStream qstd::cout(stdout, QIODevice::WriteOnly);
QTextStream qstd::cin(stdin, QIODevice::ReadOnly);
QTextStream qstd::cerr(stderr, QIODevice::WriteOnly);

/* Namespace members are like static class members */
bool qstd::yes(QString question) {
    QString ans;
    cout << QString("* %1 [y/n] ?").arg(question);
    cout.flush();
    ans = cin.readLine();
    return (ans.startsWith("Y", Qt::CaseInsensitive));
}
```

### 20.5 复习问题

- 1. 什么是作用域？哪些“东西”具有作用域？
- 2. 什么是存储类？哪些“东西”具有存储类？
- 3. 静态对象何时初始化？请务必同时考虑全局对象和块作用域对象。
- 4. `const` 如何充当作用域修饰符？
- 5. `extern` 是什么意思？
- 6. 关键字 `static` 根据其使用位置具有多种含义。
  - a. 解释如何将 `static` 用作作用域修饰符。
  - b. 解释如何将 `static` 用作存储类修饰符。
  - c. 举出关键字 `static` 的另一种用法。
- 7. 在 `namespace` 中定义的对象的存储类是什么？
- 8. 使用关键字 `register` 声明的对象的指针有什么特别之处？
- 9. `class` 和 `namespace` 之间有什么区别？
- 10. 如果要在 `namespace` 的头文件中声明（而非定义）一个对象，必须做什么？

# 内存访问

数组和指针是 C 程序的低级构建块，可提供对硬件内存的快速访问。本章讨论了组织和访问内存的不同方式。

直接操作内存存在一些严重风险，需要良好的实践和彻底的测试来避免严重错误。不当使用指针和动态内存可能导致因堆损坏和内存泄漏而引起的程序崩溃。堆损坏尤其难以调试，因为它通常会导致 **段错误**，使程序在代码中某个可能远离堆损坏发生点的位置停止。

Qt 和标准库容器类都允许安全地使用动态内存，而不会对性能产生不利影响。1 安全因素来自每个容器 API 的精心设计，以便不允许可能产生内存问题的操作。

Qt 提供了许多容器，从第 6.8 节讨论的高级模板类到 QBitArray 和 QByteArray 等低级容器。

1 在后文中，每当我们使用术语 container 而无进一步限定时，指的是 Qt 或标准库容器。

通常，在编写重用这些容器的应用程序时，可以完全避免使用数组。当 Qt 不可用，或当您需要编写 C 代码的接口时，您可能需要使用数组和指针并直接操作分配的内存。

现代软件通常具有色彩鲜艳的图形和声音，这些需要快速处理才能正常运行。这通常意味着必须大量使用动态内存。典型计算设备上有海量的内存和二级存储——这些数量在几年前还难以想象。但是，图形、动画和声音都需要大量内存，必须小心高效地处理。这就是为什么我们关注内存资源的正确管理以及管理不当的严重后果。

### 21.1 指针病理

在第 1.15 节中，我们介绍了指针并演示了使用指针的一些基础知识。我们现在来看两个简短的代码示例，以演示当指针处理不当时可能发生的一些奇怪且危险的事情。示例 21.1 展示了声明指针的许多方式中的几种。

### 示例 21.1 src/pointers/pathology/pathologydecl1.cpp

```
[ . . . ]

int main() {
    int a, b, c;
    int * d, e, f;
    int * g, *h;
    int * i, * j;
    return 0;
}
```

- 1 如预期，此行创建三个 int。
- 2 此行创建一个指向 int 的指针和两个 int。
- 3 此行创建两个指向 int 的指针。
- 4 此行也创建两个指向 int 的指针。

初学者会原谅自己认为 main() 的第二行创建了三个指针——毕竟，在第一行中，类似的语法创建了三个整数。但是，当多个变量在同一行上声明时，* 类型修饰符仅应用于紧随其后的变量，而不应用于其前面的类型。这就是为什么我们建议为每个指针单独声明（在单独一行上）。示例 21.2 包含三组语句。

### 示例 21.2 src/pointers/pathology/pathologydecl2.cpp

```
[ . . . ]
int main() {
    int myint = 5;
    int* ptr1 = &myint,
    cout << "*ptr1 = " << *ptr1 << endl;
    int anotherint = 6;

    // ptr1 = &anotherint;
    1
    int* ptr2;
    cout << "*ptr2 = " << *ptr2 << endl;
    *ptr2 = anotherint;
    2
    3
    int yetanotherint = 7;
    int* ptr3;
    ptr3 = &yetanotherint;
    4
    cout << "*ptr3 = " << *ptr3 << endl;
    *ptr1 = *ptr2;
    5
    cout << "*ptr1 = " << *ptr1 << endl;

    return 0;
}
[ . . . ]
```

- 1 错误，无法将 int* 转换为 int。
- 2 未初始化的指针。
- 3 结果不可预测。
- 4 常规赋值。
- 5 危险的赋值！

这段代码说明了一些严重的指针问题，其中最糟糕的问题编译器无法检测出来。第一个问题仅仅是类型不匹配。





src/pointers/pathology> g++ pathologydecl2.cpp
pathologydecl.cpp: 在函数 'int main()' 中:
pathologydecl.cpp:17: 错误：从 'int*' 到 'int' 的无效转换
src/pointers/pathology>

注释掉无效转换后，我们再试一次：

```
*ptr1 = 5
*ptr2 = -1218777888
*ptr3 = 7
*ptr4 = 6
Segmentation fault
```

解引用未初始化的指针 `ptr2` 会产生不可预测（即，未定义）的结果。

为了读取目的而解引用未初始化的指针已经够糟糕了，但随后我们向其中 *写入* 数据。这是一种 **内存损坏** 形式，可能会在程序后续执行中引起问题。段错误是由我们解引用 `ptr2` 时发生的内存损坏引起的。

段错误并非可能发生的最糟糕的事情。至少它会提醒程序员存在严重问题。更糟糕的情况是程序没有中止，反而运行并产生错误但看似合理的结果。很少有人会花时间去检查计算机的算术！在内存损坏的情况下，任何事情都可能发生，而且由于结果是未定义的，你甚至不能依赖程序会中止。

## 21.2 堆内存中的进一步指针病理

对持有堆中有效对象地址的指针应用 `delete` 的结果是将该堆内存的状态从“使用中”更改为“可用”。在对指针应用 `delete` 后，该指针本身的状态是 *未定义* 的。该指针可能仍存储已删除内存的地址，也可能不存储，因此对同一指针再次应用 `delete` 可能会导致运行时问题，可能引起堆损坏。

一般来说，编译器无法检测对同一对象重复应用 `delete` 的尝试，尤其是如果该内存块（或其部分）此后已被重新分配。为了帮助避免重复 `delete` 的不良后果，良好的做法是在删除指针后立即将 `0` 或 `NULL` 赋值给该指针。

如果对空指针应用 `delete`，则没有错误且无操作。

对非空指针应用 `delete`，而该指针并非由 `new` 返回，会产生未定义的结果。一般来说，编译器无法确定指针是否由 `new` 返回，因此可能导致未定义的运行时行为。结论是：程序员有责任正确使用 `delete`。

运行时错误最丰富的来源之一是产生 **内存泄漏**。当程序导致内存被分配，然后丢失对该内存的跟踪，以至于无法访问或删除该内存时，就会产生内存泄漏。未被正确删除的对象将占用内存，直到进程终止。

某些程序（例如，服务器、操作系统）会长时间保持活动状态。假设这样的程序包含一个经常执行的例程，每次运行都会产生内存泄漏。堆会逐渐被无法访问、未被检测到的内存块所穿透。到某个时刻，需要大量连续动态内存的例程可能会被拒绝分配请求。如果程序没有为这种情况做好准备，它将中止。

运算符 `new` 和 `delete` 赋予 C++ 程序员更大的权力和更大的责任。

以下是一些说明内存泄漏的示例代码。定义几个指针后，内存如图 21.1 所示。

```cpp
int* ip = new int; // allocate space for an int
int* jp = new int[13]; // allocate and initialize
cout << ip << '\t' << jp << endl;
```

![](img/12fdd2321a174fc4308428425c32fe0d_651_0.png)

## 图 21.1 内存的初始值

执行以下代码行后，内存如图 21.2 所示。

```cpp
jp = new int[3]; // reassign the pointer - MEMORY LEAK!!
```

![](img/12fdd2321a174fc4308428425c32fe0d_652_0.png)

## 图 21.2 泄漏后的内存

在示例 21.3 中，我们两次删除指针 jp。

## 示例 21.3 src/pointers/pathology/pathologydemo1.cpp

```cpp
#include <iostream>
using namespace std;

int main() {
    int * jp = new int(13);
    cout << jp << '\t' << *jp << endl;
    delete jp;
    delete jp;

    jp = new int(3);
    cout << jp << '\t' << *jp << endl;
    jp = new int(10);
    cout << jp << '\t' << *jp << endl;
    int * kp = new int(17);
    cout << kp << '\t' << *kp << endl;
    return 0;
}
```

## 输出：

```
OOP> g++ pathologydemo1.cpp
OOP> ./a.out
0x8049e08 13
0x8049e08 3
0x8049e08 10
Segmentation fault
OOP>
```

- 1 分配并初始化。
- 2 错误：指针已被删除。
- 3 重新分配指针，内存泄漏。
- 4 重新分配指针，内存泄漏。

第二次删除是一个严重错误，但编译器没有捕获到它。该错误损坏了堆，使任何进一步的内存分配都不可能，并使该点之后程序的行为未定义。例如，请注意，当我们尝试通过重新分配指针 jp 来产生内存泄漏时，我们并没有获得新内存。当我们尝试引入另一个指针变量时，我们得到了段错误。这都是未定义的行为，在不同平台或不同编译器上可能会有所不同。

## 21.3 内存访问总结

以下是我们关于内存访问提出的最重要要点列表：

- 运算符 new 和 delete 赋予 C++ 程序员更大的权力和更大的责任。
- 指针和动态内存的不当使用可能导致由堆损坏和内存泄漏引起的程序崩溃。
- Qt 和 STL 容器类允许安全地使用动态内存，而不会对性能产生不利影响。
- 在多个变量声明中，一元 * 运算符仅应用于紧随其后的变量，而不应用于其前面的类型。
- 解引用未初始化的指针是一个严重错误，编译器可能不会捕获它。
- 在对指针应用 delete 后，该指针的状态是未定义的。
- 良好的做法是在删除指针后立即将 0 或 NULL 赋值给该指针。
- 对非空指针应用 delete，而该指针并非由 new 返回，会产生未定义的结果。
- 不能依赖编译器来检测 delete 的不当使用，因此程序员有责任正确使用 delete。

- 当程序导致内存被分配，然后丢失对该内存的跟踪，以至于无法访问或删除该内存时，就会产生内存泄漏。

## 21.4 数组简介

**数组** 是一系列相同大小的连续内存单元。每个单元称为数组 **元素** 或条目。

声明数组时，必须指定数组的大小。这可以通过显式声明或初始化来完成：

```cpp
int a[10]; // explicitly creates uninitialized cells a[0], a[1], ..., a[9]
int b[] = {1,3,5,7}; // implicitly creates and initializes b[0], ..., b[3]
```

数组名是指向数组第一个单元的 const 类型指针的 **别名**。例如这样的指针声明

```cpp
int* ptr;
```

仅创建指针变量。指针变量没有自动默认初始化。尝试解引用未初始化的指针是一个错误。
数组索引是相对于基地址的相对偏移量：

```cpp
a[k] is equivalent to *(a + k)
```

以下代码片段演示了数组索引的一个有趣方面。

```cpp
EXAMPLE 21.4 src/pointers/pathology/pathologydemo2.cpp

#include <iostream>
using namespace std;
int main() {
    int a[] = {10, 11, 12, 13, 14, 15};

    int* b = a + 1;
    cout << "a[3] = " << a[3] << '\n'
         << "b[3] = " << b[3] << endl;

    //It gets even worse.
    int c = 123;
    int* d = &c;
    cout << "d[0] = " << d[0] << '\n'
         << "d[1] = " << d[1] << '\n'
         << "d[2] = " << d[2] << endl;
}
```

## 编译和运行产生以下输出：

```
pointers/pathology> g++ -ansi -pedantic -Wall pathologydemo2.cpp
pointers/pathology>
a[3] = 13
b[3] = 14
d[0] = 123
d[1] = -107575392
d[2] = -1219610235
```

请注意，`b` 和 `d` 都没有被声明为数组，但编译器仍然允许我们使用下标 `[]` 运算符。`c` 是一个普通的 `int` 变量，`d` 是一个普通的 `int` 指针。`d[0]`、`d[1]` 和 `d[2]` 是未定义的，但编译器甚至没有就它们在程序中的存在发出任何警告——即使使用了我们使用的三个命令行开关也是如此。

定义由给定数量的某种类型元素组成的动态数组有一种特殊语法：

```cpp
uint n;
ArrayType* pt;
pt = new ArrayType[n];
```

此版本的 `new` 分配 `n` 个连续的内存块，每个大小为 `sizeof(ArrayType)`，并返回指向第一个块的指针。新分配数组的每个元素都会获得默认初始化。要正确释放此数组，有必要使用以下语法：

```cpp
delete[] pt;
```

使用不带空括号的 `delete` 来删除动态数组会产生未定义的结果。

我们在单独的文章² 中讨论异常以及当系统无法满足动态内存请求时会发生什么，该文章位于我们的 [dist] 目录中。

² articles/exceptions.html





## 21.5 指针算术

对指针应用 +、-、++ 或 -- 运算符的结果取决于所指向对象的类型。当将算术运算符应用于类型 T* 的指针 p 时，假设 p 指向类型 T 对象数组中的一个元素。

- p+1 指向数组的下一个元素。
- p-1 指向数组的前一个元素。
- 一般来说，地址 p+k 比地址 p 大 k*sizeof(T) 字节。

指针减法仅在两个指针都指向同一数组的元素时才有定义。在这种情况下，差值是一个 int，等于两个元素之间的数组元素个数。

数组上下文之外的指针算术结果是未定义的。程序员有责任确保恰当地使用指针算术。示例 21.5 说明了这一点。

```
EXAMPLE 21.5 src/arrays/pointerArith.cpp

[ . . . ]
int main() {
    using namespace std;

    int y[] = { 3, 6, 9 };
    int x = 12;

    int* px;

    px = y;
    cout << "What's next: " << *++px << endl;
    cout << "What's next: " << *++px << endl;
    cout << "What's next: " << *++px << endl;
    cout << "What's next: " << *++px << endl;

    return 0;
}
```

1 y 或任何数组名都是指向数组第一个元素的指针的“别名”

编译并运行示例 21.5 产生了以下输出。3

```
src/arrays> g++ -ansi -pedantic -Wall pointerArith.cpp
pointerArith.cpp: In function ‘int main()’:
pointerArith.cpp:6: warning: unused variable 'x'
src/arrays> ./a.out
What's next: 6
What's next: 9
What's next: -1080256152
What's next: 12
```

3 一般来说，访问数组边界之外的内存会产生未定义的结果，而因为我们正是（故意）在做这件事，结果是未定义的。

请注意，编译器和运行时系统都没有报告错误消息。不过，有一个警告说我们没有使用变量 x。C++ 会高兴地从任意内存地址读取并以你选择的类型报告它们，这给 C++ 开发者带来了巨大的权力和许多犯大错的机会。

## 21.6 数组、函数和返回值

与 C 语言一样，函数的声明返回类型不能是数组（例如，不能是 int []、char [] 或 Point []）。允许从指针类型的函数返回（数组的）地址。但是，这不建议在类的公共接口中使用。

你已经看到，数组是一块未受保护的内存。封装该内存的类不应具有返回指向它的指针的公共成员函数。这样做会为客户端代码错误使用内存打开可能性。设计良好的类会完全封装与该类实现中使用的任何数组的所有交互。

数组从不按值传递给函数；也就是说，数组元素不会被复制。如果在参数列表中带有数组调用函数，例如，

```
int a[] = {10, 11, 12, 13, 14, 15};
void f(int a[]) {
    [...]
}
f(a);
[...]
```

那么实际传递的值只是指向数组第一个元素的指针。示例 21.6 通过展示传递和返回数组的函数来演示这一点。

### 示例 21.6 src/arrays/returningpointers.cpp

```
#include <assert.h>

int paramSize;

void bar(int* integers) {
    integers[2]=3;
}

int* foo(int arrayparameter[]) {
    using namespace std;
    paramSize = sizeof(arrayparameter);
    bar(arrayparameter);
    return arrayparameter;
}

int main(int argc, char** argv) {
    int intarray2[40] = { 9,9,9,9,9,9,9,9,9,2,1};
    char chararray[20] = "Hello World";
    int intarray1[20];
    int* retval;

// intarray1 = foo(intarray2);
    retval = foo(intarray2);
    assert (retval[2] == 3);
    assert (retval[2] == intarray2[2]);
    assert (retval == intarray2);
    int refs = getSize(intarray2);
    assert(refSize == paramSize);
    return 0;
}
```

- 1. 更改传入数组的第三个元素。
- 2. 通过指针将数组传递给函数。
- 3. 从函数返回数组作为指针。
- 4. 初始化 char 数组的特殊语法。
- 5. 未初始化的内存。
- 6. 未初始化的指针。
- 7. 错误：intarray1 类似于 char* const。它不能被赋值。

## 21.7 不同种类的数组

原始类型（如 `int`、`char` 和 `byte`）的数组用于实现缓存。C++ 语言支持对象数组，以便与 C 语言的 `struct` 数组保持向后兼容，但它们仅用于相同结构的均匀集合，而不是用于相似多态对象的集合。

如果需要对存储的项目进行随机访问，可以使用 `QList`（来自 Qt）或 `vector`（来自 STL）来代替数组。两者在底层都使用动态数组实现。只要有可能，最好使用此类容器而不是数组，因为容器会为你正确且安全地分配和释放内存。

## 21.8 有效的指针操作

以下是可以正确对指针执行的操作列表：

创建——指针的初始值有三个可能的来源：

- 通过声明指针变量或像数组名这样的 `const` 指针获得的栈地址
- 通过使用取地址运算符 `&` 获得的地址
- 通过动态内存分配运算符（例如 `new`）获得的堆地址

### 赋值

- 指针可以被赋值为同一类型或派生类型的指针所存储的地址。
- 类型为 `void*` 的变量可以被赋值为任何类型的指针，无需显式转换。
- （非 `void*`）指针只能在进行显式转换的情况下，才能被赋值为不同（且非派生）类型的指针所存储的地址。
- 数组名是一个 `const` 指针，不能被赋值。
- `NULL` 指针（值 0）可以被赋值给任何指针。（注：Stroustrup 建议使用 0 而不是 `NULL`。）

### 算术

- 指针可以递增或递减：`p++` 或 `p--`。
- 整数可以加到指针上或从指针中减去：`p + k` 或 `p - k`。
- 只有当结果指针值在同一数组的范围内时，此类表达式才有定义。此规则的唯一例外是，只要不尝试解引用该地址，指针就可以指向数组末尾之后一个位置的内存单元。
- 一个指针可以减去另一个指针。指向数组中两个成员的两个指针可以相减，得到一个 `int`，表示两个成员之间的数组元素个数。

### 比较

- 指向同一数组条目的指针可以使用 ==、!=、<、> 等进行比较。
- 任何指针都可以与 0 进行比较。

### 间接寻址

- 如果 `p` 是类型 `T*` 的指针，那么 `*p` 是类型 `T` 的变量，可以用于赋值的左侧。

### 索引：

- 指针 `p` 可以与数组索引运算符 `p[i]` 一起使用，其中 `i` 是一个 `int`。编译器将此类表达式解释为 `*(p+i)`。
- 索引仅在数组上下文中才有意义和定义，但编译器不会阻止其与非数组指针一起使用，在这种情况下结果是未定义的。

示例 21.7 非常清楚地演示了这一点。

```
EXAMPLE 21.7 src/arrays/pointerindex.cpp
#include <iostream>
using namespace std;
int main() {
    int x = 23;
    int y = 45;
    int* px = &x;
    cout << "px[0] = " << px[0] << endl;
    cout << "px[1] = " << px[1] << endl;
    cout << "px[2] = " << px[2] << endl;
    cout << "px[-1] = " << px[-1] << endl;
    return 0;
}
```

### 输出：

```
// g++ on Mac OSX:
px[0] = 23
px[1] = 1606413624
px[2] = 32767
px[-1] = 45
```

```
// g++ on Linux (Ubuntu) :
px[0] = 23
px[1] = -1219095387
px[2] = -1216405456
px[-1] = 45
```

```
// g++ on Windows XP (mingw)
px[0] = 23
px[1] = 45
px[2] = 2293588
px[-1] = 2009291924
```

```
// Windows XP with MS Visual Studio compiler:
px[0] = 23
px[1] = 45
px[2] = 1245112
px[-1] = 1245024
```

这里有一个具体的小例子，说明我们谈论未定义行为时的意思。初学者可能会对连续定义的变量在程序栈上的排列方式做出一些假设，这可以被原谅。在非数组指针上使用数组下标或使用超出数组范围的下标，不过是探索那个想象中的地图的调皮方式，对吧？好吧，现在试着把下标 -1 放进那个直观的地图里。然后试着协调不同平台上的不同结果。然而，这个例子太短了，无法展示完整的图景。指针的未定义行为通常会导致内存损坏——而内存损坏是编程噩梦——运行时中止是其中更可取的结果之一。





## 21.9 数组与内存：重要要点

以下是本章中提出的最重要要点列表：

- 数组是一系列相邻的内存单元，大小均相同。
- 数组名是指向数组首元素的 const 类型指针的别名。
- 指针变量没有自动默认初始化。
- 数组索引是相对于基地址的偏移量。
- 数组下标仅在用于访问数组成员且仅在声明范围内时才有效。
- 标准不保证编译器能捕获对非数组指针使用下标运算符的尝试。
- 数组以指针形式传递给函数并从函数返回。
- 可以对数组指针应用算术运算符 +、-、++ 和 --，但需遵循合理限制。
- 数组上下文之外的指针运算结果未定义。
- 标准不保证编译器能捕获滥用指针运算的尝试。
- 指针只能通过以下方式获得值：
  - 在创建时通过初始化。
  - 在存在后通过赋值。
  - 作为指针运算的结果。
- 使用以下语法分配包含 size 个 ArrayType 元素的动态数组：

```
uint size;
ArrayType * pt;
pt = new ArrayType[size];
```

- 分配动态数组时，每个元素都会进行默认初始化。
- 要释放此类动态数组，需要使用以下语法：

```
delete[] pt;
```

## 21.10 练习：内存访问

预测示例 21.8 的输出。然后构建并运行它。解释输出。如果与你的预测不同，请解释差异。

```
EXAMPLE 21.8 src/arrays/arrayVSptr.cpp
#include <iostream>
using namespace std;

int main() {
    int a[] = { 12, 34, 56, 78};
    cout << a << " " << *a << " " << &a[1] - a << endl;
    int x = 99;

    // int &x;
    int* pa;
    cout << *pa << endl;
    pa = &x;
    cout << *pa << "\t" << *pa - &a[3] << endl;
    cout << &a[4] << "\t" << *a << &a[5] << endl;
    cout << *(a + 2) << "\t" << sizeof(int) << endl;
    void* pv = a;
    cout << *pv << endl;
    int* pi = static_cast<int*>(pv);
    cout << *(pi + 2) << endl;
    return 0;
}
```

## 21.11 复习问题

- 1. 以下语句定义了什么？
  int* p, q;

- 2. 什么是内存泄漏？它是如何发生的？

- 3. 比较 +、-、++ 和 -- 运算符在指针上的工作方式与它们在 int 或 double 上的工作方式。

- 4. 如果对刚刚被 delete 的指针再次应用 delete，会发生什么？

- 5. 当数组作为参数传递给函数时，栈上会复制什么？

- 6. 什么是动态内存？如何在 C++ 中获取它？

# 继承详解

本章正式化并详细说明了第 6 章“继承与多态”中介绍的一些概念。我们解释派生类如何生成和使用构造函数、析构函数和复制赋值运算符。我们讨论 public、private 和 protected 关键字如何用于基类和成员。我们还提供多重继承的示例。

### 22.1 虚指针与虚表

包含方法（虚函数）的每个类都有一个虚跳转表，即 vtable，它作为“轻量级”C++ 执行环境的一部分生成。vtable 可以有多种实现方式，但最简单的实现（通常也是最快速、最轻量的）包含指向该类所有方法的指针列表。根据优化策略，它可能包含用于辅助调试的其他信息。编译器将函数名替换为对方法调用的间接（相对于 vtable 列表）引用。

考虑到这一点，我们将多态类型明确定义为包含一个或多个方法（因此需要使用 vtable）的类。多态类型的每个实例都有一个 `typeid`，它可以非常自然地实现为该类 vtable 的地址。

#### 用 vtable 代替 switch

为了通过 vtable 实现间接方法调用，编译器为每个多态类生成一个类似于 switch 语句的跳转表。程序员通常可以利用 vtable，而无需编写自己的 switch 语句或大型复合条件语句。这在多种设计模式中是隐含的，例如命令、访问者、解释器和策略模式。

除非所有重写的方法定义都已完全定义并可由链接器找到，否则无法为类构建 vtable。

对象的 `typeid` 在对象的构造函数执行*后*设置。如果存在基类，对象的 `typeid` 可能在每个基类初始化后被多次设置。

我们使用示例 22.1 中定义的类来演示，从构造函数或析构函数中调用 `virtual` 函数可能会产生意外后果。

### 示例 22.1 src/derivation/typeid/vtable.h

```
[ . . . ]
class Base {
protected:
    int m_X, m_Y;
public:
    Base();
    virtual ~Base();
    virtual void virtualFun() const;
};

class Derived : public Base {
    int m_Z;
public:
    Derived();
    ~Derived();
    void virtualFun() const ;
};

[ . . . ]
```

示例 22.2 显示了从基类构造函数或析构函数中调用虚函数时会发生什么。

### 示例 22.2 src/derivation/typeid/vtable.cpp

```
#include <QDebug>
#include <QString>
#include "vtable.h"

Base::Base() {
    m_X = 4;
    m_Y = 12;
    qDebug() << " Base::Base : ";
    virtualFun();
}

Derived::Derived() {
    m_X = 5;
    m_Y = 13;
    m_Z = 22;
}

void Base::virtualFun() const {
    QString val=QString("{%1,%2}").arg(m_X).arg(m_Y);
    qDebug() << " VF: the opposite of Acid: " << val;
}

void Derived::virtualFun() const {
    QString val=QString("{%1,%2,%3}")
        .arg(m_X).arg(m_Y).arg(m_Z);
    qDebug() << " VF: add some treble: " ;
}

Base::~Base() {
    qDebug() << " ~Base() ";
    virtualFun();
}

Derived::~Derived() {
    qDebug() << " ~Derived() ";
}
```

```
int main() {
    Base *b = new Derived;
    b->virtualFun();
    delete b;
}
```

- 1. 调用 Base::virtualFun()。
- 2. 使用 vtable 和运行时绑定调用 Derived::virtualFun()。
- 3. 调用 Base::virtualFun()。

在以下输出中，你可以看到，派生类的 virtualFun() 不会从 Base::Base() 中被调用，因为基类初始化器位于尚未成为 Derived 实例的对象内部。

```
Base::Base:
VF: the opposite of Acid: "[4,12]"
VF: add some treble:
~Derived()
~Base()
VF: the opposite of Acid: "[5,13]"
```

从析构函数中调用虚方法也不推荐。在前面的输出中，你可以看到，基类 virtualFun 始终从基类构造函数或析构函数中调用。构造函数或析构函数内部不会发生动态绑定。“从构造函数或析构函数中，虚方法不具备多态性。[Meyers]。”

### 22.2 多态与虚析构函数

在处理继承层次结构中的类时，我们通常维护保存派生对象地址的基类指针容器。示例 22.3 定义了一个 Bank 类，它包含各种 Account 的容器。

### 示例 22.3 src/derivation/assigcopy/bank.h

```
[ . . . ]
class Account;
class Bank {
public:
    Bank& operator<< (Account* acct);
    ~Bank();
    QString getActListing() const;
```





```cpp
private:
    QList<Account*> m_Accounts;
}
[ . . . ]
```

1 这是向 m_Accounts 添加对象指针的方法。

Account 类在示例 22.4 中定义。

### 示例 22.4 src/derivation/assigcopy/account.h

```cpp
[ . . . ]
class Account {
public:
    Account(unsigned acctNum, double balance, QString owner);
    virtual ~Account() {
        qDebug() << "Closing Acct - sending e-mail "
                 << "to primary acctholder: " << m_Owner;
    }
    virtual QString getName() const { return m_Owner; }
    // other virtual functions
private:
    unsigned m_AcctNum;
    double m_Balance;
    QString m_Owner;
};

class JointAccount : public Account {
public:
    JointAccount(unsigned acctNum, double balance,
                 QString owner, QString joiner);
    JointAccount(const Account & acct, QString joiner);
    ~JointAccount() {
        qDebug() << "Closing Joint Acct - sending e-mail "
                 << "to joint acctholder: " << m_JointOwner;
    }
    QString getName() const {
        return QString("%1 and %2").arg(Account::getName())
            .arg(m_JointOwner);
    }

// other overrides
private:
    QString m_JointOwner;
};
[ . . . ]
```

Bank 可以通过对每个 Account 调用虚方法来对其收集的 Accounts 执行统一操作。在示例 22.5 中，delete acct 会导致对 Account 析构函数的间接调用，随后释放分配的内存。

### 示例 22.5 src/derivation/assigcopy/bank.cpp

```cpp
[ . . . ]

#include <QDebug>
#include "bank.h"
#include "account.h"

Bank::~Bank() {
    qDeleteAll(m_Accounts);
    m_Accounts.clear();
}

Bank& Bank::operator<< (Account* acct) {
    m_Accounts << acct;
    return *this;
}

QString Bank::getAcctListing() const {
    QString listing("\n");
    foreach(Account* act, m_Accounts)
        listing += QString("%1\n").arg(act->getName());
    return listing;
}
```

- 1 getName() 是虚函数。

虽然列表中的每个地址都是 Account，但有些（也许全部）可能指向派生类对象，因此需要调用派生类析构函数。

如果析构函数是虚函数，编译器将对通过 Account 指针的任何析构函数调用启用运行时绑定，而不仅仅是对每个对象调用 Account::~Account()。如果在基类中不将 ~Account() 声明为虚函数，则运行示例 22.6 将得到错误的结果。

- 1 编译器会将析构函数中缺少 virtual 报告为警告，且行为未定义，因此你在自己的系统上可能看不到相同的结果。

### 示例 22.6 src/derivation/assigcopy/bank.cpp

```cpp
[ . . . ]

int main() {
QString listing;
{
    Bank bnk;
    Account* a1 = new Account(1, 423, "Gene Kelly");
    JointAccount* a2 = new JointAccount(2, 1541, "Fred Astaire",
        "Ginger Rodgers");
    JointAccount* a3 = new JointAccount(*a1, "Leslie Caron");
    bnk << a1;
    bnk << a2;
    bnk << a3;
    JointAccount* a4 = new JointAccount(*a3);
    bnk << a4;
    listing = bnk.getAcctListing();
}
qDebug() << listing;
qDebug() << "Now exit program" ;
}
```

- 1 开始内部块。
- 2 这是什么？
- 3 此时，作为银行销毁的一部分，所有四个 Account 都被销毁。

以下是从此程序中移除 Account 的 virtual 后的输出：

```
Closing Acct - sending e-mail to primary acctholder:Gene Kelly
Closing Acct - sending e-mail to primary acctholder:Fred Astaire
Closing Acct - sending e-mail to primary acctholder:Gene Kelly
Closing Acct - sending e-mail to primary acctholder:Gene Kelly
[ . . . ]
Closing Acct - sending e-mail to primary acctholder:Gene Kelly
Closing Joint Acct - sending e-mail to joint acctholder:Ginger Rodgers
Closing Acct - sending e-mail to primary acctholder:Fred Astaire
Closing Joint Acct - sending e-mail to joint acctholder:Leslie Caron
Closing Acct - sending e-mail to primary acctholder:Gene Kelly
Closing Joint Acct - sending e-mail to joint acctholder:Leslie Caron
Closing Acct - sending e-mail to primary acctholder:Gene Kelly
[ ... ]
```

> **注意**
> 如果在类中声明一个或多个虚方法，则应该为该类定义虚析构函数，即使其函数体为空。

## 22.3 多重继承

多重继承是一种继承形式，其中一个类继承多个基类的结构和行为。

多重继承的常见用途：

- * 用于合并重叠度较低的不同类的功能，如图 22.1 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_672_0.png)

图 22.1 QWidget 的继承

- * 用于以多种不同方式实现通用“纯接口”（仅包含纯虚函数的类）。

与单继承一样，多重继承定义了类之间的静态关系。它不能在运行时更改。

多重继承层次结构比单继承层次结构更复杂，更难以设计、实现和理解。它们可以用于解决一些困难的设计问题，但如果存在更简单的方法（例如聚合），则不应使用。

### 22.3.1 多重继承语法

本节中的示例演示了多重继承语法和用法。

图 22.2 中显示的两个基类 Rectangle 和 ScreenRegion，在屏幕上各有特定的角色。一个类关注形状和位置，而另一个类关注颜色和可见性特征。Window 必须既是 Rectangle 也是 ScreenRegion。它们在示例 22.7 中定义。

![](img/12fdd2321a174fc4308428425c32fe0d_673_0.png)

图 22.2 Window 和 ScreenRegion

### 示例 22.7 src/multipleinheritance/window.h

```
[ ... ... ]

class Rectangle {
public:
    Rectangle( const Point& ul, int length, int width );
    Rectangle( const Rectangle& r );
    void move (const Point &newpoint);

private:
    Point m_UpperLeft;
    int m_Length, m_Width;
};

class ScreenRegion {
public:
    ScreenRegion( Color c=White );
    ScreenRegion( const ScreenRegion& sr );
    virtual void fill( Color newColor );
    void show();
    void hide();

private:
    Color m_Color;
    // other members...
};
```

```
class Window: public Rectangle, public ScreenRegion {
public:
    Window( const Point& ul, int len, int wid, Color c)
        : Rectangle(ul, len, wid), ScreenRegion(c) {}   1

    Window( const Rectangle& rect, const ScreenRegion& sr)
        : Rectangle(rect), ScreenRegion(sr) {}          2

    // Other useful member functions ...
};
```

- 1 使用基类构造函数。
- 2 使用基类拷贝构造函数。

Window 的 *类头* 中有一些语法项目值得注意：

- * 如果派生不是私有的，则访问说明符（public 或 protected）必须出现在每个基类名称之前。
- * 默认派生是私有的
- * 可以混合使用 public、protected 和 private 派生。
- * 逗号（,）字符分隔基类。
- * 基类初始化的顺序是基类在 *类头* 中列出的顺序。

示例 22.8 包含 Window 类的一些客户端代码。

### 示例 22.8 src/multipleinheritance/window.cpp

```
#include "window.h"

int main() {
    Window w(Point(15,99), 50, 100, Color(22));   1
    w.show();                                     2
    w.move(Point(4,6));
    return 0;
}
```

- 1 调用 ScreenRegion::show();
- 2 调用 Rectangle::move();

### 成员初始化顺序

默认初始化或赋值按类定义中数据成员声明的顺序逐个成员进行：先是基类，然后是派生类成员。

### 22.3.2 与 QObject 的多重继承

Qt 中的许多类使用多重继承。图 22.3 显示了 QGraphicsView 中使用的类之间的继承关系。QGraphicsItem 是一个轻量级对象，不支持信号或槽。QGraphicsObject 首先继承自 QObject，其次继承自 QGraphicsItem，可以兼得两者的优点：一个支持信号和槽的 QGraphicsObject，通常用于动画。前面在图 22.1 中显示的 QWidget 是另一个从 QObject 使用多重继承的类。

![](img/12fdd2321a174fc4308428425c32fe0d_675_0.png)

图 22.3 QGraphicsObject 和多重继承

> 在图 22.3 中，QObject 是被多重继承的基类之一。Qt 的一个限制是，QObject 必须由任何类仅继承一次。（不支持虚拟继承。）此外，QObject 派生的基类必须在基类列表中列在第一位。违反此规则可能会导致 MetaObject 编译器 (moc) 生成的代码出现奇怪的错误。

### 22.3.3 解决多重继承冲突

图 22.4 显示了一个 UML 图，其中多重继承被错误地同时用于接口和实现。为了使事情更加复杂，一个类从同一个基类继承了两次。





## 图 22.4 Person–Student–Teacher

在此，类 GradTeachingFellow 派生自两个类：Student 和 Teacher。

```cpp
class GradTeachingFellow : public Student,
                               public Teacher {
// class member functions and data members
};
```

多重继承使用不当可能导致名称冲突和设计问题。在此示例中，getDepartment() 函数同时存在于 Student 和 Teacher 中。例如，学生可能在一个系学习，在另一个系任教。

## 问题

当你在 GraduateTeachingFellow 上调用 getDepartment() 时会发生什么？

```cpp
GraduateTeachingFellow gtf;
Person* pptr = gtf;
Student* sptr = &gtf;
Teacher* tptr = &gtf;
gtf.Teacher::getDepartment();
gtf.Student::getDepartment();
sptr->getDepartment();
tptr->getDepartment();
pptr->getDepartment(); // Ambiguous: runtime error if virtual
gtf.getDepartment(); // Compiler error: ambiguous function call
```

问题当然在于，我们在 GraduateTeachingFellow 类中未提供 getDepartment() 函数。当编译器查找 getDepartment() 函数时，Student 和 Teacher 具有同等优先级。

应避免此类继承冲突，因为它们会导致后来的设计混乱。不过，在此情况下，也可以借助作用域解析来解决。

## 22.3.3.1 virtual 继承

在图 22.4 中，GraduateTeachingFellow 从同一基类继承了多次。该模型还有另一个问题：冗余。此多重继承类的实例可能如图 22.5 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_677_0.png)

## 图 22.5 GradTeachingFellow—非虚拟

Person 具有应仅继承一次的属性。GradTeachingFellow 拥有两个出生日期和两个名字是没有意义的。**虚拟继承**消除了冗余。

当多重继承以有争议的方式使用时，尤其是在虚拟与非虚拟继承/函数的额外复杂性下，可能产生的奇怪问题，似乎促使 Java 语言的设计者将多重继承从其语言中排除。相反，Java 允许程序员定义接口，该接口仅包含抽象（纯虚拟）函数。然后，Java 类可以使用 `implements` 子句来实现其所需的任意数量的接口。

## 22.3.3.2 虚拟基类

基类可以声明为虚拟。虚拟基类与所有具有相同虚拟基类的其他类共享其表示。

在 `Student` 和 `Teacher` 的 `class heads` 中添加关键字 `virtual`，并保持类定义的所有其他细节相同，即可生成示例 22.9。

## 示例 22.9 src/multinheritance/people.h

```cpp
#include "qdatetime.h"

class Person {
public:
    Person(QString name, QDate birthdate)
        : QObject(name.ascii()),
        m_Birthdate(birthdate) {}

    Person(const Person& p) : QObject(p),
        m_Birthdate(p.m_Birthdate) {}

private:
    QDate m_Birthdate;
};

class Student : virtual public Person {
}; // other class members

class Teacher : virtual public Person {
}; // other class members
```

```cpp
class GraduateTeachingFellow : public Student, public Teacher
{
public:
    GraduateTeachingFellow(const Person& p,
                           const Student& s, const Teacher& t) :
        Person(p), Student(s), Teacher(t) {}
};
```

- 1 此处请注意关键字 virtual。
- 2 虚拟继承。
- 3 此处不需要 virtual。
- 4 在多重派生类中，有必要显式初始化所有虚拟基类，以消除关于如何初始化它们的歧义。

使用虚拟继承后，GradTeachingFellow 的实例可能如图 22.6 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_679_0.png)

## 图 22.6 GradTeachingFellow--虚拟

每个虚拟继承自另一个类的类的实例都有一个指向其虚拟基类子对象的指针（或可变偏移量）。虚拟基类指针对程序员不可见，并且通常不需要更改。

在多重继承中，每个虚拟基类指针都指向同一个对象，从而有效地使基类对象在所有派生类“部分”之间共享。

对于任何在其基类中包含虚拟基类的类，该虚拟基类的成员初始化条目必须出现在该类的成员初始化中。否则，虚拟基类将获得默认初始化。

## 22.4 public、protected 和 private 派生

大多数情况下，你可能会看到使用 public 派生的类；例如

```cpp
class Square : public Shape {
// ... };
```

public 派生描述了两个类之间的接口关系。这意味着基类的接口（public 部分）与派生类的接口合并。当可以说派生对象是基类对象时，public 派生是合适的。例如，正方形是一个形状（带有某些附加属性）。

较少见的是，你可能会看到 protected 或 private 派生。这被视为实现关系，而不是 is-a 关系。基类接口（public 部分）与派生类的实现（private 或 protected，取决于派生类型）合并。

实际上，private 派生就像将额外对象作为 private 数据成员添加到派生类中。

同样，protected 派生就像将对象作为 protected 数据成员添加到派生类中，但它共享 this 指针。

示例 22.10 是 private 派生可能合适的情况的一个具体示例。模板类 Stack 从 QList 私有派生。这样做的理由是，栈按定义是一种限制对顶部项目访问的数据结构。类 qStack 从 QVector 公有派生，具有栈预期的 public 接口，但它也允许客户端代码无限制访问栈中的项目，因为它包含 QVector 的整个 public 接口。我们的 Stack 类从 QList 私有派生，因此其 public 接口将客户端代码访问限制为与该数据结构定义一致的少数几个栈操作。

## 示例 22.10 src/privatederiv/stack.h

```cpp
#ifndef _STACK_H_
#define _STACK_H_

#include <QList>

template<class T>
class Stack : private QList<T> {
public:
    bool isEmpty() const {
        return QList<T>::isEmpty();
    }
    T pop() {
        return takeFirst();
    }
    void push(const T& value) {
        prepend(value);
    }
    const T& top() const {
        return first();
    }
    int size() const {
        return QList<T>::size();
    }
    void clear() {
        QList<T>::clear();
    }
};
#endif
```

示例 22.11 显示，客户端代码尝试使用 Stack 的基类（QList）接口是不允许的。

## 示例 22.11 src/protected/deriv/test-cpp

```cpp
#include "stack.h"
#include <QString>
#include <iostream>
using namespace std;

int main() {
    Stack<QString> strs;
    strs.push("nic");
    strs.push("hae");
    strs.push("hoc");
    // strs.removeAt(2);

    int n = strs.size();
    cout << n << " items in stack" << endl;
    for (int i = 0; i < n; ++i)
        cout << strs.pop() << endl;
}
```

- 1 错误：继承的 QList 方法是 private 的。

因此，`private` 派生提供了一种方法来隐藏基类的 `public` 接口，当基类仅用于实现目的时需要这样做。那么 `protected` 派生呢？

假设你想要从此 `Stack` 类派生 `XStack`，一种特定类型的栈。当 `Stack` 从 `QList` 私有派生时，你将无法在 `XStack` 的实现中使用任何 `QList` 成员函数。如果你在实现 `XStack` 时需要使用一些 `QList` 函数，那么在从 `QList` 派生 `Stack` 时，必须使用 protected 派生。`protected` 派生使 `QList` 的 `public` 接口在 `Stack` 中变为 `protected`。在内部，这使派生自 `Stack` 的类能够使用继承的 `QList` `protected` 接口。

## 22.5 复习问题

- 1. 什么是 vtable？
- 2. 什么是多态类型？
- 3. 哪些类型的成员函数不被继承？为什么？
- 4. 在什么情况下应该有 `virtual` 析构函数？
- 5. 当从基类构造函数中调用 `virtual` 函数时会发生什么？
- 6. 什么是 `virtual` 继承？它可以用来解决什么问题？
- 7. 为什么要使用非 public 派生？





# 第三部分

# 编程作业

*本页故意留空*

# MP3 音乐盒作业

本章的作业中，你将分阶段编写一个主窗口程序，该程序充当 MP3 播放列表生成器和数据库管理器。它将根据文件系统中找到的内容生成和播放 MP3 歌曲选择，并将允许基于 ID3v2（元）标签信息中存储的数据进行过滤查询。

先决条件：在学完第 13 章“模型与视图”的内容后，即可开始此作业。

你将实现的功能灵感来源于 amarok 和 aTunes 等开源程序，以及 iTunes 和 MusicMatch Jukebox 等商业程序。所有这些程序都提供类似的功能，但用户界面截然不同。播放器中可以发挥大量创意。很少有程序在键盘和鼠标上使用起来同样容易。尽量让你的程序两者都能正常工作。

你可以在 $QTDIR/examples/phonon/qmusicplayer 中找到一个媒体播放器示例，并将其作为起点。然后在完成以下作业的过程中，可以向其中添加额外组件。截至撰写本文时，qmusicplayer 允许你将文件添加到播放列表并播放计算机上的歌曲列表。

如图 23.1 所示，最简单的媒体播放器包含两个主要组件：

- 播放器视图，由以下部分组成
- 一个可停靠窗口，显示当前正在播放的内容，并提供一些用于更改音量和歌曲位置的控件
- 播放/暂停和停止按钮。（下一首和上一首按钮也会很好。）
- 歌曲列表视图，作为中心小部件，用于显示歌曲列表

![](img/12fdd2321a174fc4308428425c32fe0d_686_0.png)

图 23.1 示例截图

这些组件中的每一个都是用于显示数据的视图，建议使用单独的类来保存实际数据，以保持模型代码与视图代码的分离。

**Qt MultimediaKit**

还有一个名为 Qt MultimediaKit 的库，可作为 Qt 的附加组件使用。它包含在 Qt 软件开发工具包（SDK）中，并可从 Qt Mobility 下载。Qt MultimediaKit 为媒体播放器提供更高级别的 API，包括录制和访问原始声音向量数据的功能。它提供了许多流行播放列表格式的播放列表以及读取器和写入器的实现。如果你想重用此库而不是 Phonon，更好的起点是 Qt Mobility 中的 demos/player 示例。Qt Mobility 的某些部分仅适用于手机等移动设备，但 Qt MultimediaKit 可在所有平台上运行。

Qt MultimediaKit 仍在开发中，但计划在未来的 Qt 版本中取代 Phonon。

从 Qt 4.6 开始，Qt 安装中包含一个名为 libqtmultimedia 的库。它包含之前提到的 libqtmultimediakit 库的一个子集。从 Qt 4.7 开始，此库不包括 M3u 播放列表类以及你可能需要用于媒体播放器的某些其他类。

### 23.1 Phonon/MultimediaKit 设置

第一步是确保你拥有一个内置 Phonon（或 Mobility 的 MultimediaKit）的 Qt 版本，并且系统上可用正确的编解码器来播放 MP3 文件。如果你目前能够在计算机上播放 MP3 文件，那么一切就绪。否则，从 Qt 4.7 开始，Qt SDK 为大多数平台提供了这两个库的现成二进制文件，并且它们似乎运行良好。

构建并运行你选择的起点示例程序，以确保你的 Qt 安装已为此项目正确设置。

如果无法播放所需格式的媒体，请参阅“安装 Phonon”文档。3

### 23.2 播放列表

- 1. 以你的起点示例为基础，使当前播放列表可以 **加载**、**保存** 和 **清除**。播放列表的模型应存储在一个名为 PlayListModel 的类中，该类直接或间接派生自 QAbstractItemModel。PlayListModel 应为 MetaDataValue（或类似）实例提供模型。不要像 Qt Phonon 示例那样使用 QTableWidget，而是扩展 QTableView 并将其命名为 PlayListView。

图 23.2 显示了这些类之间的关系。
如果需要，可以复用 dist 中 libmetadata 提供的 MetaDataObject、DataObjectTableModel、SimpleDelegate 等类。

- 2. 使用 QSettings 使应用程序在用户退出时记住当前播放列表文件名、表格列宽以及主窗口的大小/位置。

- 3. 启动时恢复这些 QSettings 值。

- 4. 实现以下播放器/播放列表操作：下一首、上一首、playNext（当前播放完后播放下一首）、addFiles、清除、另存为、保存和打开。将这些操作放入主菜单和播放列表视图的上下文菜单中。确保这些命名操作实际控制播放器。

- 5. （可选）：实现剪贴板以及在表格视图中对多个选择起作用的操作：removeFiles、复制、剪切和在此处粘贴。

![](img/12fdd2321a174fc4308428425c32fe0d_688_0.png)

图 23.2 单个播放列表

### 23.3 播放列表

在此作业中，我们定义了一些数据类型以及以 m3u 格式加载和保存播放列表的方法。

M3u 文件非常简单；每行包含一个 URL，该 URL 可能是磁盘上本地音轨的相对路径。可选的扩展信息和注释出现在前一行的 # 之后。

4 http://www.distancecompci.com/dist/

上一个作业是从你增强过的示例媒体播放器程序开始的。现在你要向该程序添加一些加载/保存播放列表操作。

Phonon 库没有用于处理 M3u 文件的 Qt 支持，因此你需要自己编写序列化代码。Qt Mobility 示例具有一个可加载 M3u 文件的 QMediaPlaylist->load() 方法。

src/handouts 中提供了一些用于加载和保存 m3u 文件到磁盘的示例代码。欢迎重用该代码。

我们代码中使用的 MetaDataLoader 类来自我们的 [dist] 目录。有三个版本可供选择：一个使用 Phonon，一个使用 Taglib，另一个使用 Qt Mobility。你可以根据平台上效果最好的选择一个。这三个版本都适用于 Linux。在付印时，Phonon 和 Mobility 都无法读取 Windows 上 MP3 的 ID3 标签，因此我们还提供了一个 Taglib 实现。

此链接^3 包含信息，可帮助你确定其他流行 MP3 播放器用于存储歌曲评分的标签，如果你希望使你的播放器与其他播放器兼容。

使用 QtTestLib 编写一些测试用例，以验证你可以读取和写入播放列表。

### 23.4 源选择器

从各种不同的“源”中进行选择，正是使播放器非常强大和有用的原因。源可以是以下任意一项：

- 播放列表
- 存储在数据库中的 mp3 库
- 在线电台列表
- CD 上的音轨
- 音轨文件夹
- 按流派、艺术家或专辑过滤的库子集

它们共同的一个有趣之处在于，每个都可以使用 QAbstractItemView 进行查看。

如图 23.3 所示，停靠在左侧的 sourceSelector 小部件允许用户选择当前查看的“源”，在此情况下，该源对应歌曲列表。

![](img/12fdd2321a174fc4308428425c32fe0d_690_0.png)

图 23.3 源选择器视图

随时，如果用户在该小部件中单击另一个“源”，则“当前播放列表”应切换到所选源，并且 MP3 播放器应开始播放来自此新播放列表的歌曲。

通过在选择器模型中单击一个源，应用程序应更改中心小部件中当前可见的表格或列表视图。图 23.4 展示了设计提供源集合视图和选择器的类的一种可能方式。

随时，用户可以执行 **显示当前播放** 操作，该操作更改中心小部件，使其显示当前正在播放的内容，而不是用户在源选择器中最后选择的内容。

![](img/12fdd2321a174fc4308428425c32fe0d_690_1.png)

图 23.4 源选择器及相关类





### 23.5 数据库播放列表

将播放列表加载并存储在数据库中。如果你不想编写 SQL，可以复用 $CPPLIBS/sqlmetadata 中的代码。

- 添加队列和历史记录播放列表。
- 添加 QActions 以入队和出队曲目。
- 在播放列表视图中将队列位置显示为装饰角色。
- 测试在播放曲目时 next/previous 是否按预期工作。

### 23.6 星级代理

- 1. 在 Qt 示例中，有一个 stardelegate 应用程序，为 StarRating 实例提供 QItemDelegate。
- 2. 不要使用“坏”或“很好”这样的词来对歌曲评分，你可以给歌曲从零到 N 个星级，这些星级在表格输出中显示，代替或补充 Preference。
- 3. 编写一个类或命名空间，在 Preference 和 StarRating 之间提供双向转换。
- 4. 编写一个适用于 Preference 的 StarDelegate。

### 23.7 播放列表的排序、筛选和编辑

- 1. 在表格视图中添加排序和筛选功能。让用户选择一些或全部字段进行筛选。
- 2. 实现剪切/复制/粘贴、拖放 URL 列表。

# C++ 保留关键字

关键字是语言基本语法的一部分的标识符。这些名称具有固定含义，不能以任何试图更改这些含义的方式使用。

以下是 C++ 中的关键字列表。粗体显示的关键字也是 ANSI C89 的一部分。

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
- class
- compl
- extern
- FALSE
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
- signed
- sizeof
- static
- static_cast
- struct
- switch
- template
- this
- throw
- TRUE
- try
- typedef
- typeid

- const
- const_cast
- **continue**
- default
- delete
- do
- double
- dynamic_cast
- else
- enum
- explicit
- export

- not
- not_eq
- operator
- or
- or_eq
- private
- protected
- public
- register
- reinterpret_cast
- return
- short

- typename
- **union**
- **unsigned**
- using
- virtual
- **void**
- **volatile**
- wchar_t
- **while**
- xor
- xor_eq

# 标准头文件

本书使用 **标准模板库** (STL，也称为标准库) 的一个小子集。此处列出了标准头文件。要有效地使用这些类和函数，了解在哪里查找文档很有用。

表 B.1 列出了标准头文件。对于某些头文件，整个文件有 man 页面。在其他情况下，你可能会找到单个函数的 man 页面。

如果你使用 Microsoft Developer's Studio，标准库的文档随 MSDN 文档一起提供。

对于其他平台，拥有一个 man 页面会有帮助，但你不需要本地 man 或 man 页面副本，因为网上有许多文档副本。[^1]

我们通过 doxygen 处理标准头文件以生成此表。

[^1]: 例如，请参阅 cplusplus.com [http://www.cplusplus.com/ref/] 或 Dinkumware [http://www.dinkumware.com/manuals/reader.aspx?lib=cpp]。

### 表 B.1 标准头文件

| 头文件 | 库 | C++ STL | man 页面 |
|---|---|---|---|
| string | STL 字符串类型 | | std::string |
| sstream | stringstream，用于像流一样写入字符串 | | std::stringstream |
| iostream | C++ 标准流库 | | std::ios, std::iostream |
| memory | C++ 内存相关例程 | | std::bad_alloc, std::auto_ptr |
| | C 标准库 | | |
| cstring, string.h | 用于 C char* 字符串的函数 | | string, strcpy, strcmp |
| cstdlib, stdlib.h | C 标准库 | | random, srand, getenv, setenv |
| cstdio, stdio.h | 标准输入/输出 | | stdin, stdout, printf, scanf |
| cassert | 断言宏 | | assert |

**注意** 默认情况下，C++ 标准库文档可能未在你的系统上安装。使用你喜欢的包管理器搜索字符串 libstdc，以便你可以安装类似 libstdc++-6-4.5-doc 的内容。

# 开发工具

本附录包含关于 C++ 开发环境的文章。

### C.1 make 和 Makefile

如前所述，qmake（不带参数）读取项目文件并构建 Makefile。示例 C.1 是从名为 qapp 的简单项目生成的 Makefile 的略有缩写的视图。

```
EXAMPLE C.1 src/qapp/Makefile-abbreviated
-----------------------------------------
# Excerpts from a makefile

######## Compiler, tools, and options

CC      = gcc     # executable for C compiler
CXX     = g++     # executable for c++ compiler
LINK    = g++     # executable for linker

# flags that get passed to the compiler
CFLAGS  = -pipe -g -Wall -W -D_REENTRANT $(DEFINES)
CXXFLAGS = -pipe -g -Wall -W -D_REENTRANT $(DEFINES)
```

```
INCPATH             = -I/usr/local/qt/mkspecs/default -I. \
                      -I$(QT4)/include/QtGui -I$(QT4)/include/QtCore \
                      -I$(QT4)/include

# Linker flags
LIBS                = $(SUBLIBS) -L$(QT4)/lib -lQtCore_debug -lQtGui_debug -lpthread
LDFLAGS             = -Wl,-rpath,$(QT4)/lib

# macros for performing other operations as part of build steps:
QMAKE               = /usr/local/qt/bin/qmake

########## Files

HEADERS             =   # If we had some, they'd be here.
SOURCES             = main.cpp
OBJECTS             = main.o
[snip]
QMAKE_TARGET        = qapp
DESTDIR             =
TARGET              = qapp   # default target to build

first:  all         # to build "first," we must build "all"

########## Implicit rules

.SUFFIXES:  .c .o .cpp .cxx .C

.cpp.o:
    $(CXX) -c $(CXXFLAGS) $(INCPATH) -o $@ $<

## Possible targets to build

all:  Makefile $(TARGET)   # this is how to build "all"

$(TARGET):  $(OBJECTS) $(OBJMOC)   # this is how to build qapp
    $(LINK) $(LDFLAGS) -o $(TARGET) $(OBJECTS) $(OBJMOC) $(OBJCOMP) \
    $(LIBS)

qmake:  FORCE                    # "qmake" is a target, too!
    @$(QMAKE) -o Makefile qapp.pro   # what does it do?

dist:                             # Another target
    @mkdir -p .tmp/qapp \
```

```
    $(COPY_FILE) --parents $(SOURCES) $(HEADERS) \
    $(FORMS) $(DIST) .tmp/qapp/ \
    (cd `dirname tmp/qapp` && $(TAR) qapp.tar qapp \
    $(COMPRESS) qapp.tar) \
    $(MOVE) `dirname tmp/qapp.tar.gz` . \
    $(DEL_FILE) -r tmp/qapp
```

```
clean:compiler_clean	# yet another target
-$(DEL_FILE) $(OBJECTS)
-$(DEL_FILE) *-core *.core
```

```
########## Dependencies for implicit rules
```

```
main.o: main.cpp
```

make 命令检查依赖项并执行 Makefile 中指定的每个构建步骤。最终结果的名称和位置可以通过项目变量 TARGET 和 target.path 设置。如果未指定 TARGET，名称默认为包含项目文件的目录的名称。如果未指定 target.path，位置默认为包含项目文件的目录。

### 清理文件

qmake 生成一个 Makefile，使 make 可以发出几个有用的命令（有时称为“伪”目标。[^2] 其中第一个是 make clean，它删除在构建或执行项目过程中可能生成的任何目标文件和核心转储文件。[^3]

```
src/early-examples/example0> make clean
rm -f fac.o
rm -f *.core *.core
src/early-examples/example0> ls
example0 example0.pro fac.cpp Makefile
src/early-examples/example0>
```

[^2]: 它们被称为“伪”目标，以区别于“实际”目标，后者通常是文件名，例如构建过程要生成的可执行文件的名称。
[^3]: 当执行中的程序遇到运行时错误并被迫中止时，有时会生成核心转储文件。它们提供了崩溃时主内存的快照，这可能有助于识别崩溃原因。





第二个，make distclean，删除 make clean 删除的所有文件，此外还删除 Makefile 和可执行文件，只保留在不同机器上构建项目所需的文件。

```
src/early-examples/example0> make distclean
rm -f fac.o
rm -f *.core *.core
rm -f example0
rm -f Makefile
src/early-examples/example0> ls
example0.pro fac.cpp
src/early-examples/example0>
```

qmake 在 Makefile 中生成其他“伪”目标，但我们刚才描述的两个目标是你最常使用的。你可以通过检查 Makefile 并查找标签（即以标识符后跟冒号开头的行，例如 clean: ）来了解其他目标。要了解更多关于 make 的信息，我们推荐书籍 [Rehman03]。

> **注意** 如果你在上次执行 make 之后修改了项目文件，则在下次调用 make 之前，应该运行 qmake 来重新生成 Makefile。

> **提示** 命令 make dist 会创建一个 tarball（dirname.tar.gz），其中包含项目文件所知道的所有源文件。

## C.2 预处理器：用于 #include 文件

在 C++ 中，代码复用通过在源代码文件顶部出现预处理指令 #include 来体现。你会 #include 包含类或命名空间定义、const 定义、函数原型等内容的头文件。这些文件在编译器开始翻译你的代码之前，会被原样包含到你自己的文件中。

如果编译器发现任何标识符被定义了多次，就会报告错误。它可以容忍重复的声明，但不能容忍重复的定义。³ 为防止重复定义，请小心为每个头文件使用 #ifndef 包装器。这会告诉预处理器，如果已经见过这些内容，则跳过它们。让我们来看看示例 C.2 中的以下类定义。

### EXAMPLE C.2 src/preprocessor/constraintmap.h

```
#ifndef CONSTRAINTMAP_H
#define CONSTRAINTMAP_H

#include <QHash>
#include <QString>

class Constraint;
class ConstraintMap : public QHash<QString, Constraint*> {
private:
    Constraint* m_Constraintptr;
    Constraint m_ConstraintObj;
    void addConstraint(Constraint& c);
};
#endif // #ifndef CONSTRAINTMAP_H
```

- 1 前向声明。
- 2 需要 QHash 和 QString 的定义，但只需要 Constraint 的声明，因为它是一个指针。
- 3 没问题，它只是一个指针。
- 4 错误：不完整类型。
- 5 使用前向声明。

如你所见，在函数参数列表中，你可以使用只声明而未定义的类的指针或引用。指针解引用和成员访问操作在示例 C.3 所示的实现文件中执行。在那里，你必须 #include 其使用的每种类型的完整定义。

- 第 20.1 节讨论了声明与定义之间的区别。

### EXAMPLE C.3 src/preprocessor/constraintmap.cpp

```
#include "constraintmap.h"

ConstraintMap map;
#include "constraintmap.h"

Constraint* constraintP;

Constraint p;
#include <constraint.h>
Constraint q;

void ConstraintMap::addConstraint (Constraint& c) {
    cout << c.name();
}
```

- 1 好的，ConstraintMap 已经被包含。
- 2 如果被 #ifndef 包装，则多余但无害。
- 3 使用 constraintmap.h 中的前向声明。
- 4 错误：不完整类型。
- 5 现在它是一个完整类型。
- 6 这里需要完整类型。

为了尽量减少头文件之间的“强依赖”数量，你应该尽可能在可能的情况下声明类，而不是 #include 头文件。以下是一些指导原则，帮助你决定是否需要前向声明，或者完整的头文件 #include。

- 如果 ClassA 派生自 ClassB，那么当编译器处理 ClassA 的定义时，必须知道 ClassB 的定义。因此，ClassA 的头文件必须包含 ClassB 的头文件。

- 如果 ClassA 的定义包含一个 ClassB 对象的成员，那么 ClassA 的头文件必须 #include ClassB 的头文件。如果 ClassA 的定义包含一个具有 ClassB 参数或返回对象的函数，那么 ClassA 的头文件必须 #include ClassB 的头文件。

- 如果 ClassA 的定义只包含未引用的 ClassE 指针或引用，那么在 ClassA 头文件中，ClassE 的前向声明就足够了：

  class ClassE;

一个声明但未定义的类被视为 **不完整类型**。任何尝试解引用指针或定义不完整类型的对象的行为都会导致编译器错误。⁴

ClassA 的实现文件 classa.cpp 应该 #include "classa.h"，并且还应该 #include classA 使用的每个类的头文件（除非该头文件已经在 classa.h 中被包含）。任何指针解引用都应该在 .cpp 文件中执行。这有助于减少类之间的依赖并提高编译速度。

- .cpp 文件绝不应该 #include 另一个 .cpp 文件。
- 头文件应该尽可能少地 #include 其他头文件，以便它可以更快地被包含，并且依赖更少。
- 头文件应该始终使用 #ifndef 包装，以防止其被包含多次。

> **循环依赖与双向关系**
> 
> 只要一个文件 #include 另一个文件，文件之间就会产生强依赖。当这种依赖存在于头文件之间时，它不能是双向的：预处理器无法处理头文件之间的循环依赖，即每个文件都 #include 另一个文件。必须将其中一个 #include 语句替换为前向类声明。
> 
> 前向声明有助于消除类之间的循环依赖，在此过程中，使类之间能够存在双向关系。

## C.3 理解链接器

图 C.1 显示了链接器如何接受由编译器生成的二进制文件，并创建可执行二进制文件作为其输出。在 *nix 机器上，链接器可执行文件称为 ld。它在所有源文件成功编译后由 g++ 运行。

当你运行 make 时，会执行所有这些步骤，make 会在执行每个命令之前将其打印出来。通过阅读 make 的输出，你可以看到传递给编译器和链接器的参数。如果发生错误，它会紧跟在产生错误的命令行之后。

*实际错误消息可能并不总是清晰，并且对于 ObjC 对象，它可能来自 MOC 生成的代码，而不是你自己的代码。

![](img/12fdd2321a174fc4308428425c32fe0d_703_0.png)

### FIGURE C.1 链接器的输入和输出

示例 C.4 显示了传递给 g++ 的命令行选项，并试图展示 g++ 如何运行链接器（即 ld）并向其传递一些参数。

### EXAMPLE C.4 linker-invocation.txt

```
g++ -Wl, -rpath,/usr/local/qt-x11-free-3.2.3/lib    1
    -o hw7                                                    2
    .obj/address.o .obj/ca_address.o .obj/constraintgroup.o
    .obj/customer.o .obj/dateobject.o .obj/dataobjectfactory.o
    .obj/hw07-demo.o .obj/us_address.o .obj/moc_address.o   3
    .obj/moc_ca_address.o .obj/moc_customer.o .obj/moc_dataobject.o
    .obj/moc_us_address.o
    -L/usr/local/qt-x11-free-3.2.3/lib -L/usr/X11R6/lib
    -L/usr/local/utils/lib                                     4
    -lutils -lqt -lXext -lX11 -lm                             5
```

- 1. 告诉 g++ 运行链接器并将这些选项传递给 ld。
- 2. 指定输出名为 hw7。
- 3. 将这些目标文件链接到可执行文件中。
- 4. 为链接器添加另一个搜索库的文件夹。
- 5. 将此应用与四个额外库链接：qt_utils、ext、X11 和 m。

链接包括以下内容：

- 对于每个通过 -l 开关传递的库名，查找相应的库文件，搜索库路径和所有 -l 开关参数（这些参数由 qmake 从 LIB qmake 变量生成）。

- 对于静态库，它包含要链接到可执行文件中的二进制代码。

- 对于动态库，它是一个目录列表（通常以可读的 ascii 格式），描述了每个标签定义的实际共享对象所在的位置。链接器会检查共享对象是否在应该所在的位置，如果不在，则报告错误。

- 对于从我们正在链接的代码中任何位置调用的每个函数调用，查找包含该代码的目标文件，并进行简单快速的检查，以确定该位置确实存在一个名称/签名正确的完全定义的函数。如果找不到或不是正确的类型/名称/大小，则报告错误。

- 对于每个变量名的引用，查找该变量所在的对象地址，并进行简单快速的检查，以确保该地址是该类型对象的有效地址。

这是大致思路。链接器通过在文件中查找名称的实际地址并检查地址是否对类型 ID 有效来解析对名称的引用。它就像 C++ 编译器的目录查找服务。

### C.3.1 常见链接器错误消息

C++ 程序员有时会花费大量时间来理解和修复编译器和链接器错误。如果你无法理解错误消息，就会陷入困境。对于编译器错误，问题更容易诊断，因为它与单个源代码模块及其包含的头文件的编译相关。编译器通常会告诉你检测到的任何错误的确切位置。对于链接器错误，问题与你的源代码模块如何链接在一起有关。当达到链接阶段时，所有单独的模块都已无错误编译。链接器错误可能由 C++ 代码中的错误引起，但也可能是项目文件中的错误造成的。




错误：无法找到 libxxx.so.x

## 面向 Win32 用户

在编译时，您的 IDE 需要找到 .DLL。为改善这种情况，请在菜单结构中逐层查找，直到找到 project -> properties -> C/C++ build -> libraries。在此处，您可以添加第三方库，系统会在对话框中询问头文件和 DLL 文件的位置。

在运行时，您的 PATH 系统环境变量必须包含所需 DLL 所在的目录。

## 安装库意味着使其可供系统中多个用户使用。

也可以在不安装库的情况下重复使用它。您重复使用的所有库必须已安装，或放置在 LD_LIBRARY_PATH 列出的目录中。

当您首次重复使用库时，可能会看到此错误消息。这意味着链接器无法找到该库。当 GNU 链接器查找共享对象时，它至少会检查两个位置：

- 1. LD_LIBRARY_PATH 指定的目录
- 2. 从名为 /etc/ld.so.cache 的缓存文件中引用的已安装库

## 缓存文件：ld.so.cache

缓存文件可快速查找在 /etc/ld.so.conf 指定的目录中找到的共享对象。您可能会在那里找到的一些目录包括

```
/lib
/usr/lib
/usr/X11R6/lib
/usr/i486-linuxlibc1/lib
/usr/local/lib
/usr/lib/mozilla
```

如果使用 Linux 软件包安装程序安装库，它可能会对 ld.so.conf 进行适当更改并重建缓存文件。但是，如果您手动编译和安装库，可能需要编辑此文件。之后，您可以使用 ldconfig 命令重建缓存文件。

## 错误：对标识符的未定义引用

这是最常见的，也是可能最令人恼怒的链接器错误。这意味着链接器无法找到代码中某个命名实体的定义。以下是 make 的一些输出：

```
.obj/ca_address.o(.gnu.linkonce.t._ZN10DataObject16getConstraintGroupEv+0x4):
In function `DataObject::getConstraintGroup()':
/usr/local/qt-x11-free-3.2.3/include/qshared.h:50:
undefined reference to `DataObject::s_Cm'
collect2: ld returned 1 exit status
make: *** [hw7] Error 1
```

编译器找到了声明，但链接器找不到相应的定义。在代码的某个部分，您有一个引用符号，但找不到定义。错误消息中有用的信息如下：

- 它找不到的符号是 DataObject::s_Cm。
- 尝试使用它的函数是 DataObject::getConstraintGroup。

第一步是查看是否能找到缺失的定义。如果您找不到，链接器又怎么能找到呢？如果您在 .cpp 文件中找到了它，必须确保

- 项目中同时提及了 .cpp 和 .h 文件。
- 该文件包含在您正在链接的库中。

由于您使用了良好的命名约定（第 3.1 节），您可以立即判断 s_Cm 是类 DataObject 的静态数据成员。编译器找到了声明，但链接器找不到定义。

由于它是静态的（第 2.9 节），s_Cm 的定义应位于 dataobject.cpp 中。编译器期望找到形式如下的定义语句

```
ConstraintGroup DataObject::s_Cm;
```

如果它存在，但链接器仍然找不到，那么此错误最可能的原因是

- 包含定义的 .cpp 文件未列在项目文件的 qmake SOURCES 中。
- 代码位于另一个库中，但链接器找不到该库。可以通过在项目文件中添加缺失的 LIBS 参数来解决此问题。
- -lmyLib 添加要链接的库。
- -lMyLibDir 将目录添加到链接器的库搜索路径列表中。

## 错误：未解析的外部符号

使用 Microsoft 编译器链接到您自己的库时，您可能会发现这样的链接器错误：

```
customer.obj : error LNK2001: unresolved external symbol
"public: virtual bool __thiscall DataObject::readFrom(class QObject const &)"
(?readFrom@DataObject@@UAE_NABVQObject@@@Z)
```

这通常意味着在构建 DLL 时未导出该符号。请确保在类或函数声明之前为库添加 Q_DECL_EXPORT 宏，然后重新生成 DLL。有关详细信息，请参见第 7.1.2 节。

## 错误：对 ClassName 的 vtable 的未定义引用

这是最令人困惑的错误之一。它通常意味着缺少虚函数定义。确切地说，该类的 vtable（包含每个虚函数地址）无法完全构建。

此错误可能源于代码中缺少函数定义，但也可能是由 make/项目文件中缺少 HEADERS 或 SOURCES 条目引起的。如果您最近向现有头文件中添加了 Q_OBJECT 宏，则需要重新运行 qmake，因为需要重新生成 Makefile！有关详细信息，请参见第 8.4 节。

> **提示** 发生此类链接器错误后，首先检查项目文件中是否正确列出了所有文件。所有 QObject 都应具有正确的 Q_OBJECT 宏，执行 "qmake && make clean"，然后查看是否可以重现该错误。

## 全内联类

对于多态类，在该头文件对应的源 (.cpp) 文件中应至少有一个非内联定义（函数或静态成员）。如果没有此定义，许多链接器无法找到其任何虚方法定义，而是会报告类似错误。仅包含内联方法定义的类在 C++ 中是合法的，但与多态混合使用时，它们无法按预期工作。

1 至少具有一个虚方法的类是多态类。

## C.4 调试

编译器可以定位并描述语法错误。链接器可以揭示程序组件之间不一致的存在，并提供一些关于如何定位它们的帮助。使用 C++ 最具挑战性的方面之一是学习如何查找和修复各种运行时错误。

运行时错误是逻辑错误，可能存在于语法正确且没有未定义对象或函数的程序中。有效使用调试器（专门用于追踪运行时错误的程序）可以大大减少处理此类错误所花费的时间。

调试器允许逐步执行代码并检查对象值。由于调试器使用编译后的代码，早期版本只能供熟悉汇编语言的程序员使用。现代调试器可以同时逐步执行编译后的机器代码和原始源代码。GNU 开发者工具系列包括 gdb（源级 GNU 调试器），可用于 C/C++ 应用程序。gdb 采用命令行界面设计，功能强大但不太用户友好。幸运的是，有几个开源的 gdb 图形前端，我们将在下一节中讨论其中一个。商业 C++ IDE（例如 Visual Studio）通常具有内置的源级调试器。

### C.4.1 构建可调试目标

要使 gdb 工作，调试符号必须在编译时构建到代码中。否则，机器指令将不会映射到 C++ 源文件中的位置。调用编译器时使用适当的命令行开关 (-g) 即可轻松实现：

```
g++ -g filename.cpp
```

这通常会导致 *显著* 更大的可执行文件。通常，增长与源代码文件的大小和复杂度成正比。扩展后的可执行文件包含符号表信息，调试器可以使用这些信息查找与机器指令对应的源代码。要使 *qmake* 生成启用调试选项的 *makefiles*，请在 *qmake* 项目文件中添加以下行：

```
CONFIG += debug
```

当 Qt 库已构建带调试符号时，您可以像调试自己的代码一样轻松地逐步执行 Qt 源代码。您可能需要使用调试符号构建 Qt 才能调试包含从 Qt 库调用的代码的程序（例如大多数 GUI 程序）。

> > **提示**
> > 在 Win32 中，这是您可以单击的菜单选项。在 *nix 平台上，解压源代码 tarball 后，在构建前向 `configure` 脚本传递参数，即可使用调试符号构建 Qt 库。
> > ./configure --enable-debug
> > make
> > make install

### C.4.1.1 练习：构建可调试目标

为了更好地了解调试的开销

- 比较项目文件中有和没有 `CONFIG += debug` 行时生成的可执行文件的大小。
- 在心里记下，以后用更复杂的应用程序再试一次。




## C.4.2 gdb 快速入门

想象你正在运行一个程序，出于某种神秘的原因，它崩溃了。

```
[lazarus] app> ./playlistmgr
Segmentation fault
[lazarus] app>
```

当你的应用程序中止或崩溃时，了解（尽可能快地）确切发生位置非常有帮助。你可以使用 gdb 快速而轻松地定位问题位置。以下是一个命令行 gdb 会话的简短示例。

```
[lazarus] app> gdb playlistmgr
GNU gdb 6.3-debian
Copyright 2004 Free Software Foundation, Inc.
This GDB was configured as "i386-linux"...Using host libthread_db library "/lib/tls/libthread_db.so.1".

(gdb) r
Starting program: ftgui/app/playlistmgr
[Thread debugging using libthread_db enabled]
[New Thread -1227622176 (LWP 17021)]
QT: gdb: -nograb added to command-line options.
     Use the -dograb option to enforce grabbing.

This is a debug message

Program received signal SIGSEGV, Segmentation fault.
[Switching to Thread -1227622176 (LWP 17021)]
0xb703320 in FormDialog::createActions (this=0x80ae2a0) at formdialog.cpp:53
53             delete m_OKAction;
(gdb)
```

gdb 不仅显示文件名和行号，还显示源代码中的对应行。但是，你可能仍然想要了解此错误的一些上下文。命令 list 显示当前文件的周围源代码：

```
(gdb) list
51     void FormDialog::createActions() {
52

delete m_OkAction;
delete m_CancelAction;
m_OkAction = new QAction(m_Model, m_View);
m_CancelAction = new CancelAction(m_Model, m_View);
QHBoxLayout *buttons = new QHBoxLayout[0];
(gdb)
```

"r" 是 "run" 的命令。

命令 where 显示堆栈跟踪，即你是如何到达该错误位置的：

```
(gdb) where
#0  0xb7f03320 in FormDialog::createActions (this=0x80a8e2a0) at formdialog.cpp:53
#1  0xb7f03058 in FormDialog::setModel (this=0x80a8e2a0, m_model=0x80c80d00)
    at formdialog.cpp:34
#2  0x080664d8 in SettingsDialog (this=0x80a8e2a0, parent=0x0) at settingsdialog.cpp:14
#3  0x08055f313 in MainWindow (this=0xbffffdec8) at mainwindow.cpp:42
#4  0x08066f14 in Controller (this=0xbffffdec0, argc=1, argv=0xbffffde4) at controller.cpp:25
#5  0x0805a8a4 in main (argc=1, argv=0xbffffde4) at main.cpp:7
(gdb)
```

大多数开源 IDE，例如 Eclipse 和 QtCreator，在底层使用 gdb。它们各自提供用户界面，使某些功能更易于学习和使用。ccdcbug 是用 Qt 编写的，专门用于调试 Qt 应用程序，包括 QString 支持。

> QStrings 在某些调试器中很难看到，因为它们是指向 Unicode 数据的间接指针。调试器需要知道关于 QString 的额外信息才能正确显示它。如果你使用安装了 Qt 集成的 IDE，你应该能够在调试器中看到 QStrings。如果你使用 QtCreator 且看不到它们，请转到 Qt 设置并检查调试助手是否可以为你使用的 Qt 版本构建。如果你使用命令行 gdb，可以从 KDE 子版本仓库下载 kde-devel-gdb（一组 Qt 助手宏），并将以下行放入你的 ~/.gdbinit 文件中：

```
source /path/to/kde/kde-devel-gdb
define pqs
    printq4string $arg0
end
```

pqs 宏应该使你在调试时能够打印 QStrings。

> **提示**
> 
> 你可以使用文件 .gdbinit 来自动加载特定的可执行文件、设置断点并启动调试会话。每当你发现自己反复运行 gdb 并输入相同的命令时，尝试将该命令序列添加到与项目位于同一目录下的 .gdbinit 中。

## C.4.3 查找内存错误

没有运行时分析工具的帮助，内存错误很难追踪。分析程序运行性能的程序称为 **性能分析器**。valgrind 是 Linux 的开源分析工具，跟踪代码的内存和 CPU 使用情况，并检测各种运行时错误。这些包括

- 内存泄漏——不再可访问但尚未被删除的内存
- 堆内存的无效指针使用，例如
  - 越界索引
  - 分配和释放语法不匹配（例如，使用 new[] 分配但使用 delete 释放）
- 使用未初始化的内存

这些错误中的任何一种都可能导致软件出现灾难性后果。分析器也可用于性能调优，并确定哪段代码导致程序变慢（即查找瓶颈）。

### 示例 C.5 /src/debugging/wrongdelete.cpp

```
void badpointer1(int* ip, int n) {
  ip = new int[n];
  delete ip;
}

int main() {
  int* iptr;
  int num(4);
  badpointer1(iptr, num);
}
```

- 1. 错误的 delete 语法。

为了使输出可读，请使用调试符号（-g）编译。

```
debugging/wrongdelete> g++ -g -Wall wrongdelete.cpp
debugging/wrongdelete> ./a.out
debugging/wrongdelete>
```

编译器没有报错，即使运行程序后，也没有出现错误行为。但是，该程序会破坏内存。

以下是 valgrind 对示例 C.5 分析的（略有缩写）视图。我们已从每行开头删除了 valgrind 作业的进程 ID。当然，每次运行 valgrind 时进程 ID 都不同。

```
src/debugging> valgrind a.out
--3332-- DARWIN2 CPI reader: unhandled CPI instruction 0:50
--3332-- DARWIN2 CPI reader: unhandled CPI instruction 0:50
Mismatched free() / delete / delete []
 at 0x401C1CB: operator delete(void*) (vg_replace_malloc.c:246)
 by 0x80488BD: badpointer1(int*, int) (wrongdelete.cpp:3)
 by 0x80484A4: main (wrongdelete.cpp:9)
Address 0x4277028 is 0 bytes inside a block of size 16 alloc'd
 at 0x401B8FA: operator new[](unsigned) (vg_replace_malloc.c:197)
 by 0x80484AC: badpointer1(int*, int) (wrongdelete.cpp:2)
 by 0x80484F4: main (wrongdelete.cpp:9)
```

valgrind 发现了错误，并且带有调试符号时，可以指向问题代码的位置。示例 C.6 更有趣一些，因为它包含内存泄漏和数组索引错误。

### 示例 C.6 src/debugging/valgrind-test.cpp

```
#include <iostream>

int badpointer2(int k) {
    int* ip = new int[3];
    ip[0] = k;
    return ip[3];
}

int main() {
    using namespace std;
    int* iptr;
    int num(4), k;
    cout << iptr[num-1] << endl;
    cout << badpointer2(k) << endl;
}
```

- 1. 越界索引
- 2. 内存泄漏：已分配的内存不再可访问。
- 3. iptr 未初始化。
- 4. k 未初始化。
- 5. iptr 的状态是什么？
- 6. 将未初始化的参数发送到函数。

通过 valgrind 运行示例 C.6 会显示某些错误的确切位置：

如需更多详细信息，请使用 -v 重新运行：

```
--2164-- Dwarf2 CPI reader: unhandled CPI instruction 0:50
--2164-- DWARF2 CPI reader: unhandled CPI instruction 0:50
Use of uninitialised value of size 4
at 0x80486A0: main (valgrind-test.cpp:17)
68500558
```

```
Invalid read of size 4
at 0x804867C: badpointer2(int) (valgrind-test.cpp:8)
by 0x804866D: main (valgrind-test.cpp:18)
Address 0x4277034 is 0 bytes after a block of size 12 alloc'd
at 0x401BBFA: operator new[](unsigned) (vg_replace_malloc.c:197)
by 0x8048667: badpointer2(int) (valgrind-test.cpp:6)
by 0x804866D: main (valgrind-test.cpp:18)

0
```

```
ERROR SUMMARY: 2 errors from 2 contexts (suppressed: 19 from 1)
malloc/free: in use at exit: 12 bytes in 1 blocks.
malloc/free: 1 allocs, 0 frees, 12 bytes allocated.
For counts of detected errors, rerun with: -v
searching for pointers to 1 not-freed blocks.
checked 120,048 bytes.
```

```
LEAK SUMMARY:
definitely lost: 12 bytes in 1 blocks.
possibly lost: 0 bytes in 0 blocks.
still reachable: 0 bytes in 0 blocks.
suppressed: 0 bytes in 0 blocks.
Use --leak-check=full to see details of leaked memory.
```

如果这些信息不足以找到内存泄漏的位置，你可以使用 --leak-check=full 重新运行 valgrind。我们修复了示例 C.7 中的一些错误。

### 示例 C.7 src/debugging/valgrind-test2.cpp

```
#include <iostream>

int notSoBadPointer(int k) {
int* ip = new int[3];
ip[0] = k;
delete[] ip;
return k;
}

int main() {
using namespace std;
int* iptr;
int num[4], k[4];
cout << iptr[num-1] << endl;
cout << notSoBadPointer(k) << endl;
}





- 1. 清理内存泄漏。
- 2. 一个可运行的值。
- 3. 未初始化的指针！
- 4. 至少 k 不再未初始化。
- 5. 这里有麻烦了！

在不使用 valgrind 的情况下编译并运行经过轻微修复的测试，不会产生任何警告或错误，只会输出一个无意义的值：

```
src/debugging> g++ -g -Wall valgrind-test2.cpp
src/debugging> ./a.out
-1079391036
4
```

使用 valgrind 运行它产生的抱怨比之前少了：

```
src/debugging> valgrind ./a.out
For more details, rerun with: -v

Use of uninitialised value of size 4
 at 0x8048794: main (valgrind-test2.cpp:18)
-1096641724
4

ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 18 from 1)
malloc/free: in use at exit: 0 bytes in 0 blocks.
malloc/free: 1 allocs, 1 frees, 12 bytes allocated.
For counts of detected errors, rerun with: -v
All heap blocks were freed -- no leaks are possible.
src/debugging>
```

最后，在示例 C.8 中，我们消除了最后一个错误。

## 示例 C.8 src/debugging/valgrind-test3.cpp

```
#include <iostream>

int notSoBadPointer(int k) {
    int* ip = new int[3];
    ip[0] = k;
    delete[] ip;
    return k;
}

int main() {
    using namespace std;
    int num(4), k(4);
    int* iptr = new int[num] ;
    for (int i = 0; i < num; ++i)
        iptr[i] = i;
    cout << iptr[num-1] << endl;
    cout << notSoBadPointer(k) << endl;
    delete[] iptr;
}
```

- 1. 清理内存泄漏。
- 2. 一个可返回的值。
- 3. 至少 k 不再未初始化。
- 4. 指针不再未初始化。
- 5. 不再有麻烦了！

我们编译、运行，然后使用 valgrind 运行：

```
src/debugging> g++ -g -Wall valgrind-test3.cpp
src/debugging> ./a.out
3
4
src/debugging> valgrind ./a.out
3
4
ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 18 from 1)
malloc/free: in use at exit: 0 bytes in 0 blocks.
malloc/free: 2 allocs, 2 frees, 28 bytes allocated.
For counts of detected errors, rerun with: -v
All heap blocks were freed -- no leaks are possible.
src/debugging>
```

valgrind 在 MacOS X,* 并不容易获得，但 Mac 开发者工具包含一个名为 MallocDebug.app 的图形工具，可以替代 valgrind 的许多功能。

* 它可以从源代码安装，源代码可在 http://valgrind.org/downloads/repository.html 找到。

## C.5 开源开发工具、库和 IDE

以下是一些基于 Qt 构建的开源库，为您提供额外的可重用组件：

- Qwt¹⁰—面向技术应用的 Qt 小部件
- Qxt¹¹—Qt 扩展库

### 集成开发环境

使用普通文本编辑器进行面向对象开发并不实际。面向对象开发通常涉及处理许多类和许多文件（头文件 + 源文件）。在编辑窗口中编写代码只是开发过程的一小部分。一个好的程序员编辑器或集成开发环境（IDE）应支持以下许多功能：

- 以树状结构导航到任何文件中的对象/成员。
- 用于移动/重命名成员的重构辅助。
- 集成调试器。
- 链接到 API 文档的上下文相关帮助。
- 内置命令行 shell 窗口，因此您可以在不离开环境的情况下运行程序。
- 项目管理器，帮助管理相关文件的组和子组。
- 其他编程语言的编辑模式。
- 易于自定义键盘，能够使任何按键执行任何任务（尤其是光标移动，但也包括窗口移动）。
- 开放的插件架构，因此您可以轻松添加其他组件。
- 与版本控制设施集成是可取的。请查找 Subversion,¹² 或更先进的分布式 VCS 系统，例如 bzr、mercurial、git、monotone 或 darcs。
- 可学习且可脚本化的宏。
- 面向不同文件的语言感知导航（带有查找声明、查找定义和查找引用等快捷方式）。

¹⁰ http://qwt.sourceforge.net/
¹¹ http://doc.libxqt.org/index.html
¹² http://subversion.tigris.org/

## 一个开源 IDE

Nokia/Qt Software 已发布其免费开源的 QtCreator，现已包含在 Qt SDK 中。它是一个在 Qt 中使用 C++ 编写的 IDE。它完全支持 qmake/cmake 项目、上下文相关代码补全、代码导航、重构和集成调试。我们认为，它是在所有主要平台上使用 C++ 和 Qt 开发项目的理想 IDE——无论是初学者还是专家。

Mac OSX 用户在进行 C++/Qt 开发之前可能需要安装 Xcode。

对于所有平台，都有 Eclipse，一个基于 Java 的免费开源 IDE。Nokia 提供了一个 Eclipse 集成包，提供许多功能，使 Eclipse 成为一个合适的 Qt IDE。您需要先安装 C/C++ 开发工具 (CDT) 或用于 C++ 开发的插件。Qt 集成使您可以直接将 qmake .pro 文件导入 Eclipse 作为项目，并将 Designer 的可停靠项停靠在 Eclipse 主窗口中，因此您可以在不离开 Eclipse 的情况下使用 Designer 的所有功能。此外，还可以将 Qt API 文档集成到 Eclipse 的上下文相关帮助系统中。

## UML 建模工具

在本书中使用统一建模语言创建图表时，我们使用两个开源工具：Umbrello 和 Dia。每个工具都使用 XML 方言作为其本机文件格式。

如图 C.2 所示的 Umbrello 是 KDE UML 建模器 - 它可以直接导入 C++ 代码，使将导入的类拖放到图表中变得非常容易。

- http://qt.nokia.com/products/developer-tools
- http://www.eclipse.org
- http://qt.nokia.com/developer/eclipse-integration
- http://www.eclipse.org/cdt/
- http://uml.sourceforge.net/index.php
- http://www.gnome.org/projects/dia/

![](img/12fdd2321a174fc4308428425c32fe0d_720_0.png)

图 C.2 Umbrello 截图

Dia 是一个 Gnome 实用程序，是一个更通用的图表工具，具有一些 UML 功能。有许多插件和实用程序可让您导入代码，并将图表从 Dia 导出到其他语言和格式，或从其他语言和格式导入 Dia。

## Alan 的程序员 Debian 快速入门指南

本文总结了我为开发设置新 Debian 桌面所采取的步骤。对于初次使用 Debian Linux 桌面环境并希望利用 apt 系统的开发者来说，这很有用。

在尝试了多种不同的 Linux 发行版后，我目前使用 Debian Testing KDE 安装程序，我认为这非常适合我的目的：C++ / Java / Python / Qt / KDE 开发。

![](img/12fdd2321a174fc4308428425c32fe0d_721_0.png)

### 问题：为什么选择 Debian？

- 1. 可用软件包数量惊人地多——其中许多在其他发行版中很难找到。这意味着您可以获取几乎每个库的已编译二进制软件包，而不是从源代码自行构建。

- 2. Debian testing 似乎包含相当最新的 Qt 和 KDE 软件包。

1 KDE 是一个完全使用 Qt 编写的桌面环境和实用程序集合，与基于 Gtk 的 Gnome 形成对比。

- 3. 许多 KDE/Qt 开发者在 Debian 或 Kubuntu 上进行工作。

- 4. Debian 和 Ubuntu 发行版提供了一种名为 apt 的强大包管理系统，使用非常简单，出问题时也易于修复。

![](img/12fdd2321a174fc4308428425c32fe0d_722_0.png)

### 问题：为什么选择 KDE？

KDE 是本书两位作者最喜欢的桌面环境。我们两人都使用并偏好 KDE 自带的许多桌面实用程序，而不是其他桌面环境（例如 Gnome）自带的可比应用程序。除了是一个设计良好、用户友好的环境外，它还具有使用 C++ 和 Qt 编写的优势。

## 推荐的基于 Debian 的 Linux 发行版

以下发行版有几个重要的共同点：它们是 *可引导的*，这意味着您可以从 CD 或 USB 闪存盘镜像启动计算机并运行 Linux，而无需在硬盘上安装任何东西。但您也可以从同一张 CD 或 USB 闪存盘将完整的基于 Debian 的 Linux 安装到硬盘上。所有这些推荐的发行版都是免费的，可以从各种网站轻松下载。

- 1. Debian² 多年来一直是主要的“基础”发行版之一。最初，Debian 的卓越性得到了认可，但人们认为它对初学者来说安装太困难了。多年来，几个本质上是 Debian 外壳、带有简化且用户友好的设置脚本的其他发行版出现过又消失了。硬件检测和识别一直是设置系统时的主要困难领域之一。Debian 的优势之一（您可以自定义安装，使其完全针对您的硬件量身定制）也是其主要缺点（您必须知道如何为硬件查找驱动程序才能设置系统）。Debian 的最新版本具有更友好的设置脚本。您可以下载“netinst” ISO 镜像，将其刻录到 CD 或 USB 闪存盘，从中启动，并安装到硬盘上，使用

² http://www.debian.org




难度最小。我建议从 debian.org 下载最新的 debian-live-kde-desktop.iso CD 镜像，因为它可以作为 liveCD 启动并安装最新的 KDE 桌面。

- 2. Ubuntu 可能是目前最流行的基于 Gnome 的发行版。
- 3. Kubuntu（基于 KDE 的 Ubuntu）类似于 Ubuntu，但它是基于 KDE 而不是 Gnome。

## QUESTION

![](img/12fdd2321a174fc4308428425c32fe0d_723_0.png)

稳定版？测试版？不稳定版？这听起来很可怕。为什么有人会使用一个非稳定的操作系统？

许多初次接触 Debian 的人都会被用“不稳定”来描述任何 Linux 发行版这一说法所吓到。由于另外两个选项是“测试版”和“稳定版”，人们自然会先尝试稳定版。不幸的是，稳定版中提供的大多数应用程序和库的版本都相当旧（至少一年，有时更久），而且你的一些喜欢的软件包可能无法获得。对于桌面/开发系统来说，使用较新的软件可能更可取。“测试版”是不稳定版和稳定版之间的一个不错的折中方案。通常，Debian 测试版安装程序也支持更新的硬件。在开发过程中，Debian 版本会被赋予源自各种《玩具总动员》电影的昵称。

稳定版（“squeeze”）是当前的稳定版本。它包含 Qt 4.6。可用的版本经过彻底测试。

测试版（“wheezy”，2011 年）分发版当前使用 Qt 4.7，并包含那些不会进入稳定版但将出现在下一个主要版本中的版本。

不稳定版（“sid”）包含比测试版更新的版本，但取决于你决定升级系统的时间，你可能会发现自己有需要修复的损坏软件包。只有在你非常熟悉使用 apt 系统时，才推荐使用 Sid。

3 http://cdimage.debian.org/debian-cd/current-live
4 http://www.ubuntu.com/
5 http://www.kubuntu.org/
6 文章 http://en.wikipedia.org/wiki/Debian 对此有详细说明。

## D.1 apt 系统

apt 系统是用于管理软件包及其依赖关系的工具。以下程序可用于管理基于 apt 的软件包库：

- apt-get—一个方便的程序，使获取和更新软件包变得容易。
- dpkg—较低层的软件。许多简单的 apt 命令被翻译成更复杂的命令并由 dpkg 执行。
- apt-cache—一个帮助你搜索本地 apt 软件包信息数据库的工具。
- aptitude—比 apt-get 更智能一点。当 apt 失败时，它可以用于获取和删除软件包。它是 dpkg 之上的另一个方便层。

以下是关于 apt 系统及其使用方法的一些实用提示和基本信息。

### /etc/apt/sources.list

此文件包含 apt 检查软件包的源列表。新安装后，你应该对该源列表做两件事：

修复你的主镜像，使其指向本地镜像而不是远程镜像。有很多方法可以做到这一点，但最用户友好的方法是运行 apt-setup。

**可选：** 如果你想要最新、最棒的所有版本，请将源设置为“不稳定版”（Debian）或“edgy”（Kubuntu）。

apt-get update 从你的软件包源下载软件包列表，以便你在自己的 dpkg 数据库中拥有列表、依赖关系和描述的本地副本。

有时你知道你想要一个软件包，但记不清它的确切名称。apt-cache search search-string 会在本地下载的软件包列表中搜索每个软件包的名称或描述中出现的字符串。如果返回的列表包含你要找的软件包，你可以轻松地从网络下载并安装它。

一旦你知道软件包的名称，就可以使用 apt-cache show pkgname 阅读其完整描述。

apt-get install packageName 是你最强大的命令之一，并且仅在基于 Debian 的系统上拥有 root 权限时才可用。

apt-get remove packageName 顾名思义，会完全删除指定的软件包。

为了节省你的时间，我列出了一些建议在 Debian 系统上用于 C++ 开发安装的软件包。请注意使用井号（#）来插入注释。

```
# alias for following commands:
alias agi='apt-get install -y'
# Database Stuff
agi mysql-server mysql-client libmysqlclient15-dev
agi sqlite3 libsqlite3-dev
# For development
agi build-essential manpages-dev # manual pages for stdlib
agi global cscope exuberant-ctags # For C++ development - navigation and doc generation
agi libbt4-dev qt4-dev-tools libphonon-dev
agi gstreamer0.10-fluendo-mp3 # for playing mp3 files in phonon
agi libtag1-dev libtag1-doc # taglib used by libfiletagger
agi gdb # gnu debugger
agi umbrello # UML Diagramming tool that reads/writes XMI and imports C++ source
```

### 更多 apt 技巧

### apt-get (dist-|dselect-) 升级

随着时间的推移，你的存储库中会提供新软件包。当你想要升级系统时，执行 dist-upgrade 是合适的。为了允许 apt 删除可能过时的软件包以换取更新的软件包，请使用命令 apt-get dselect-upgrade（这与 aptitude upgrade 类似，但不完全相同）。

### apt-get source packageName

除非你需要软件包源未提供的特定版本，否则你可以直接向 apt 请求，为任何可用软件包获取 tarball 形式的源代码副本。

### 我刚安装了某个东西。它去哪儿了？

对于此命令，我们进入 dpkg 层面。dpkg 本身是一个非常强大的工具，但大多数时候，我们通过 apt-get 间接使用它。一个有用的选项是 dpkg -l packageName。此命令列出从此软件包提取的所有文件，并显示它们当前在系统上的位置。

### apt-get build-dep packageName

有时，在编译大型软件包（例如 Qt）时，构建会因缺少库（或其 -dev 软件包）而失败。当我还在学习如何使用我的第一个基于 Debian 的系统时，我通过蛮力迭代过程来构建应用程序和库：configure，遇到并检查每条错误消息，尝试找出缺少什么库，安装它，并重复直到不再出现错误。在了解 apt-get build-dep 后，我立即意识到自己本可以节省多少时间，而且时间并不少！

你已经知道 apt 系统知道哪些软件包依赖于哪些其他软件包，但使用 apt-get build-dep packageName 命令，apt 会自动下载所有依赖的库及其 -dev 软件包，因此你拥有构建 packageName 所需的一切。换句话说，不再需要追查缺失的头文件！

要查看软件包之间所有依赖关系的列表，请尝试 apt-cache showpkg packageName。

```
apt-get build-dep libqt4-dev # grabs what you need to build qt4 from source
apt-get build-dep amarok   # grabs headers and libs you need to build amarok
apt-get source amarok      # grabs the source tarball
```

### aptitude：当你的 apt 系统出错时

有时你尝试安装某个东西，并得到一个错误，但 apt 也处于无效状态。运行 unstable 时这种情况很常见，使用 testing 时则较少。你可能会被指示尝试 apt-get -f install，但在尝试了之后，并且还尝试删除有问题的软件包后，你仍然卡住了。仔细阅读错误消息很重要：你几乎总是会看到导致问题的特定软件包名称的引用。通过一次性使用 apt-get remove pkg1 pkg2 pkg3 删除它们全部，你有时可以将系统恢复到有效状态。

修复此问题的另一种方法是为每个软件包使用 aptitude remove pkgN。aptitude 可以通过查找和删除也导致问题的相关软件包集来帮助你。

## D.2 update-alternatives

因为在 Debian 系统上可以共存同一程序的替代版本（尤其是 qmake 和 java 等程序），所以从 /usr/bin 到这些程序所需版本存在符号链接。要管理这些链接并将其更改为指向替代版本，root 可以使用 update-alternatives 命令。

例如，要选择要运行的 qmake 默认版本，root 可以使用

```
update-alternatives --config qmake
```

要查看每个带有替代版本的已安装程序的替代列表，root 可以键入

```
update-alternatives --all
```

并为所有替代项选择默认值。




# C++/Qt 设置

要充分利用本书，您需要在计算机上安装 Qt 4.6 或更高版本以及 C++ 编译器。以下章节介绍了在三大主要桌面平台上设置 Qt 的推荐流程。

### E.1 C++/Qt 设置：开源平台

大多数 UNIX 派生平台均原生提供开源开发工具（ssh、bash、gcc）。¹

当我们讨论特定于 UNIX 派生平台（Linux、BSD、Solaris 等）的内容时，将使用 *nix 作为“大多数 UNIX 变体”的简称。

另一个重要的缩写是 POSIX，代表可移植操作系统接口（Portable Operating System Interface for UNIX）。这一系列应用程序编程接口（API）标准的开发由 IEEE（电气和电子工程师协会）赞助，该组织面向工程师、科学家和学生，最以制定计算机和电子行业标准而闻名。²

¹ 在 Mac OSX 上，您需要安装 Xcode 才能获得 C++ 编译器和 make 工具。
² 如果我们想为“nix”编写 POSIX 正则表达式（第 14.3 节），它可能如下所示：[lin|mac-os|un|solar] ir|[utr][ai][hp] [lu]?[sx]。

本节适用于安装了 *nix 系统的计算机的读者。

为本书准备计算机的第一步是确保您可以使用完整的 Qt 安装。除了源代码和编译后的库代码外，这还包括 Qt Assistant 文档系统、程序示例和 Qt Creator 程序。

> # Qt SDK
> 
> Qt SDK 包含针对特定编译器构建的 Qt 库、助手、设计器和 qtcreator。它推荐用于在所选开发平台上快速设置。

要查看系统中已安装的 Qt 版本（如果有），请先运行以下命令：

```
which qmake
qmake -v
```

第一个命令的输出会告诉您 qmake 可执行文件的位置。如果输出如下所示：bash: qmake: command not found，则可能是因为

- 未安装“完整”版 Qt（包括开发工具）。
- 已安装，但您的 PATH 未包含 /path/to/qt/bin。
- 由包管理器以 qmake-qt4 的名称安装，以避免与 Qt3 中同名可执行文件发生冲突。

如果可以运行，qmake -v 提供版本信息。如果它报告 Using Qt version 4.x.y，请使用 which 命令检查这些其他 Qt 工具是否可用：moc、uic、assistant、designer 和 qtcreator。

如果找到所有这些可执行文件且版本匹配，则 Qt 已安装并可供使用。

如果这些测试表明您安装了较早版本或未安装 Qt，或者缺少某些 Qt 组件，则需要构建或安装最新版本的 Qt，并在路径中将 Qt 可执行文件设置为默认值。

### 从软件包安装 Qt

使用 *nix 包管理器（例如 apt、zypper、aptitude、xpackage、synaptic、yum 等），您可以轻松快速地安装构成 Qt 的软件包。请记住，它可能被拆分为许多小部分，您可能全部需要。以下是 2011 年 Debian wheezy 系统上可用的 Qt 4.7 软件包列表：

```
[ROOT@lazarus]# apt-cache search qt4
libqt4-assistant - transitional package for Qt 4 assistant module
libqt4-core - transitional package for Qt 4 core non-GUI runtime libraries
libqt4-dbg - Qt 4 library debugging symbols
libqt4-dbus - Qt 4 D-Bus module
libqt4-declarative - Qt 4 Declarative module
libqt4-declarative-folderlistmodel - Qt 4 folderlistmodel QML plugin
libqt4-declarative-gestures - Qt 4 gestures QML plugin
libqt4-declarative-particles - Qt 4 particles QML plugin
libqt4-designer - Qt 4 designer module
libqt4-dev - Qt 4 development files
libqt4-gui - transitional package for Qt 4 GUI runtime libraries
libqt4-help - Qt 4 help module
libqt4-network - Qt 4 network module
libqt4-opengl - Qt 4 OpenGL module
libqt4-opengl-dev - Qt 4 OpenGL library development files
libqt4-phonon - Qt 4 Phonon module
libqt4-qt3support - Qt 3 compatibility library for Qt 4
libqt4-script - Qt 4 script module
libqt4-scripttools - Qt 4 script tools module
libqt4-sql - Qt 4 SQL module
libqt4-sql-ibase - Qt 4 InterBase/FireBird database driver
libqt4-sql-mysql - Qt 4 MySQL database driver
libqt4-sql-odbc - Qt 4 ODBC database driver
libqt4-sql-psql - Qt 4 PostgreSQL database driver
libqt4-sql-sqlite - Qt 4 SQLite 3 database driver
libqt4-sql-sqlite2 - Qt 4 SQLite 2 database driver
libqt4-sql-tds - Qt 4 FreeTDS database driver
libqt4-svg - Qt 4 SVG module
libqt4-test - Qt 4 test module
libqt4-webkit - transitional package for Qt 4 WebKit module
libqt4-webkit-dbg - transitional package for Qt 4 WebKit debugging symbols
libqt4-xml - Qt 4 XML module
libqt4-xmlpatterns - Qt 4 XML patterns module
libqt4-xmlpatterns-dbg - Qt 4 XML patterns library debugging symbols
qt4-demos - Qt 4 examples and demos
qt4-demos-dbg - Qt 4 examples and demos debugging symbols
qt4-designer - graphical designer for Qt 4 applications
qt4-dev-tools - Qt 4 development tools
qt4-doc - Qt 4 API documentation
qt4-doc-html - Qt 4 API documentation (HTML format)
qt4-qmake - Qt 4 qmake Makefile generator tool
qt4-qmlviewer - Qt 4 QML viewer
qt4-qtconfig - Qt 4 configuration tool
[ROOT@lazarus]#
```

如您所见，在 Debian 中，Qt 4 已被拆分为许多独立的软件包，以便软件包维护者在部署时拥有更大的灵活性。开发时，您需要大多数 Qt 4 软件包，尤其是 `-core`、`-dev`、`-doc`、`-dev-tools`、`-designer` 和 `-dbg`（用于调试符号），如果您想使用发行版版本的 Qt 调试程序。

### 从源代码下载

您可以从 qt.nokia.com 下载、解压并编译最新的开源 tarball。³ 如果您有 Qt SDK，可以运行 Updater 并选择 Qt Sources，将其下载到 Qt SDK 目录中。请务必也选择 demos 和 examples。

> **提示**
> 
> 在 Debian 中，可以使用单个命令自动安装构建另一个 Debian 软件包所需的所有工具和库。当您想要从源代码构建任何流行的开源工具时，可以利用此功能。有关更多信息，请参阅附录 D，“面向程序员的 Debian 快速入门指南”。
> 
> apt-get build-dep libqt4-dev

> **注意**
> 
> **tarball** 是由 **tar** 命令（磁带归档）生成的文件，它可以将命令行中指定的许多文件合并为一个文件（通常带有 `.tar` 扩展名），以便于存储或传输。合并后的文件通常使用 `gzip` 或 `bzip2` 等实用程序进行压缩，这些实用程序会将 `.gz` 或 `.bz` 扩展名附加到 tar 文件。

³ http://qt.nokia.com/downloads

解压 tarball 的命令行取决于其创建方式。通常可以从其扩展名判断。

```
tar -vxf whatever.tar		// uses the "verbose" switch
tar -zxf whatever.tar.gz	// compressed with gzip
tar -zxf whatever.tgz		// also compressed with gzip
tar -jxf whatever.tar.bz2	// compressed with bzip2
```

tar 文件可以保留目录结构，并具有许多选项和开关。您可以通过键入以下命令阅读这些实用程序的在线文档：

```
info tar
info gzip
info bzip2
```

Qt 源代码 tarball 包含 Qt 库的完整源代码，以及大量带有完整参考文档的示例、教程和扩展。tarball 包含简单的安装说明（在 README 和 INSTALL 文件中）以及 configure --help 消息。在尝试从任何开源 tarball 安装软件之前，请务必阅读 README 文件。

从源代码编译可能需要两到三小时（取决于系统速度），但值得花时间。示例 E.1 显示了我们用于配置 Qt 4.7 的选项。

### 示例 E.1 /bin/qtconfigure

```
#!/bin/sh
# specify -phonon if you want to build the audiojukebox exercise or
# any of the Phonon examples.
# replace username with your username, and qt473 with your version of
# Qt
./configure -phonon -fast -prefix /home/username/Trolltech/Qt473
```

配置 Qt 后，键入 make 然后安装它。




> > **提示**
> > 如果你有一个四核处理器，尝试输入
> > 
> > make -j 4
> > 
> > 编译器将同时运行四个编译进程，充分利用你的额外核心。

在最后一步，make install 将可执行文件和头文件从解压的 tarball 源代码树复制到另一个位置。如果你在常见位置安装，你需要以 root 身份才能执行此操作。

## 检查 Qt 的安装

> > **提示**
> > 安装后，输入命令 qmake -v 以确定 shell 找到的 qmake 版本。对于安装了多个版本的系统，这样做尤其重要。

```
[ezust@stan ~/home/ezust> which qmake
which qmake
/usr/local/Trolltech/QtSDK/Desktop/Qt/473/gcc/bin/qmake
[ezust@cerberus] /home/ezust> qmake -version
QMake version 2.01a
Using Qt version 4.7.3
in /usr/local/Trolltech/QtSDK/Desktop/Qt/473/gcc/lib
```

## 环境变量

安装后，检查你的环境变量，并确保你的 PATH 包含对已安装 Qt 的正确引用。

> > **提示**
> > bash 命令 env 显示所有环境变量的当前值。环境变量在第 7.2 节中讨论和使用。

示例 E.2 展示了如何使用 bash 设置环境变量的值，但实际值取决于文件在你系统中的位置。

```
EXAMPLE E.2 /bin/qt.sh

# Using the Qt SDK 1.1
# None of the variables below are required by Qt
# I just like having variables pointing to these locations for easy access:
export QTSDK=/opt/qt/$SDK
export QTCREATOR=$QTSDK/QtCreator
export QTDIR=$QTSDK/Desktop/Qt/4.7.3/gcc
export QTRSC=$QTSDK/QtSources/4.7.3

# make sure SDK's qmake and qtcreator are found first in the path:
export PATH=$QTDIR/bin:$QTCREATOR/bin:$PATH

# Location of your shared libraries:
export CPPLIBS=~/cs331/projects/libbs

# Where to search for shared object libraries at runtime:
export LD_LIBRARY_PATH=$CPPLIBS
```

## E.2 C++/Qt 设置：Win32

Win32 平台上有 2 个版本的 Qt 可用：

- 1. MinGW 版本，为 MinGW^4（Minimalist GNU for Windows）中的 g++ 构建，可免费下载并用于开源项目。
- 2. Microsoft Visual C++ 版本，为 Microsoft 编译器（例如 Microsoft Visual Studio 2008）构建。

安装任一版本都很容易：Win32 安装程序会引导你完成整个过程，注册扩展，并为你设置环境变量。

> **提示**
> 如果你尚未安装编译器或 IDE，则可以安装 Qt SDK，它在一个包中包含库、mingw 编译器和 QtCreator。

安装 Qt 后，你应该单击

```
Start -> Programs -> Qt by Nokia -> Build debug symbols
```

这可能需要几个小时。

接下来，通过单击打开 shell 窗口

```
Start -> Programs -> Qt by Nokia -> Command Prompt
```

现在你可以从命令提示符运行 qmake -v 以查看当前安装的 Qt 版本。

现在，qmake、assistant、designer、qtdemo、qtconfig、g++ 和 make（如果你使用 MS Developer Studio，则为 nmake）应该可以在你的搜索路径中找到。

尝试 qtdemo，它也可从“开始”菜单中使用。

## E.3 C++/Qt 设置：Mac OSX

- 1. 从 Developer.apple.com 安装 xcode。5
- 2. 从 qt.nokia.com 安装 qtsdk。6
- 3. 从先前安装的 qtsdk 运行 qtcreator。

## QMAKESPEC

- qmake 默认创建 Xcode 项目，而不是 makefile。
- 使用 qmake -spec macx-g++ 生成命令行 Makefile。
- 在你的 .pro 文件中放置 CONFIG -= app_bundle，以避免在 MacOS 应用程序目录结构深处创建可执行文件。
- 如果你使用 fink 安装了 make，请阅读助手文档，了解如何正确重建/设置 Qt 环境。

# 参考文献

### C++ 参考文献

[Stroustrup97] _C++ 程序设计语言_. 特别版. Bjarne Stroustrup 1997. Addison Wesley. 0-201-70073-5.

[Meyers] _高效 C++_. Scott Meyers. 1999-2005. Addison Wesley Professional Software Series. 0321334876.

[Morris06] “语法管理的 C++ 解释器模式” Stephen Morris. 2006. informit.com.

### Qt 参考文献

[Blanchette08] _Qt 4 C++ GUI 编程_. Jasmin Blanchette 和 Mark Summerfield. 第二版. 2008 Prentice Hall.

- [Summer11] 高级 Qt 编程. Mark Summerfield. 2011. Prentice Hall.
- [Thelin07] Qt 开发基础. Johan Thelin. 2007. Apress.com.
- [Molmentin06] Qt 4 之书. Daniel Molmentin 2006. No Starch Press.
- [kdestyle] “KDE 样式指南.” Coding Style.kde.org.
- [qtrastyle] “设计 Qt 风格的 C++ API.” Matthias Ettrich. 2005. Trolltech.
- [qtrapistyle] “Qt 编码风格”社区项目. 2010. Trolltech.
- [qttestlib] “使用 QtTestLib 为 Qt 4 和 KDE4 编写单元测试.” Brad Hards. 2005. developer.kde.org

### OOP 参考文献

- [Buschmann96] 面向模式的软件架构. 第一版. Frank Buschmann, Regine Meunier, Hans Rohnert, Peter Sommerlad, 和 Michael Stal. 1996. John Wiley & Sons. 0-471-95869-7.
- [Fowler04] UML 精粹. 第三版. Martin Fowler. 2004. Addison Wesley. 0-321-19368-7.
- [Gamma95] 设计模式：可复用面向对象软件的基础. Erich Gamma, Richard Helm, Ralph Johnson, 和 John Vlissides. 1995. Addison-Wesley 0-201-63361-2.
- [Koenig95] 模式与反模式. Andrew Koenig. 1995. 面向对象编程杂志 8(1) 页 46-48.
- [Martin98] 程序设计模式语言 3. Robert C. Martin, Dirk Riehle, 和 Frank Buschmann. 1998. Addison-Wesley, 页 293-312. 0-201-31011-2.

### Docbook 参考文献

- [docbook] Docbook：权威指南. Norman Walsh. 2006. O'Reilly Associates.
- [docbookxsl] Docbook XSL：完全指南. Bob Stayton. 2005. SageHill Enterprises.

- ¹ http://techbase.kde.org/Policies/Kdelibs_Coding_Style
- ² http://doc.trolltech.com/qq/qq13-apis.html
- ³ http://qt.gitorious.org/qt/qt/wiki/CodingStyle
- ⁴ http://developer.kde.org/documentation/tutorials/writingunittests/writingunittests.html
- ⁵ http://www.docbook.org/tdg/en/html/docbook.html
- ⁶ http://www.sagehill.net/docbookxsl/

### 其他参考文献

- [xhtml3c] “W3C 建议：XHTML 1.0 可扩展超文本标记语言.” 2005. W3C（万维网联盟）.⁷
- [dist] 可从中下载示例源代码和其他有用资源的 Web 可访问站点：http://informit.com/title/9780132826457
- [Fried98] 精通正则表达式. 第二版. Jeffrey Friedl. 1998. O’Reilly. 1-56592-257-3.
- [Rehman03] Linux 开发平台. Rafeq Ur Rehman. Christopher Paul. 2003. Prentice Hall. 0-13-009115-4.
- [Guzdial07] 使用 Java 的计算机与编程导论：多媒体方法. Mark Guzdial 和 Barbara Ericson. 2007. Prentice Hall. 0-13-149698-0.

# 符号

...（省略号），在可变长度参数列表中，162-163

<< 运算符，重载，9

>> 运算符，重载，9-10

### A

抽象基类，从...派生，184-188

抽象工厂，使用...导入，495-498

抽象工厂设计模式，482, 483-487

抽象表模型，与标准表模型相比，414-421

accept() 槽 (QDialog 类), 309

访问说明符，71-74, 169, 644. 另请参阅 作用域

可访问性，72

访问内存. 另请参阅 内存访问

通过 QVariant 类访问属性, 386-389

操作

练习, 334-336

菜单和, 327-336

工具栏和, 329-333

addDockWidget() 函数, 337

取地址运算符 (&), 54-57

addSpacing() 函数, 302

addStretch() 函数, 302

addStrut() 函数, 302

addWidget() 函数, 299

聚合体, 206-210

通过指针的聚合, 309-311

通过值的聚合, 130

AJAX（异步 JavaScript 和 XML）, 248

算法，与泛型, 362-364

命名空间的别名, 613

用于运算符, 553

Debian 系统上的替代版本，符号链接指向, 697

& 符号，与引用变量, 61

正则表达式中的锚字符, 442

匿名命名空间, 613-614

ANSI C++ 类型转换, 574-580

const_cast 运算符, 575-578

dynamic_cast 运算符, 587-589

reinterpret_cast 运算符, 578-579

static_cast 运算符, 575-577

反模式, 254-257

API（应用程序编程接口）, 247

应用程序编程接口 (API), 247

应用程序流式传输和恢复, 339-341

应用程序. 另请参阅 QApplication 类

定义, 236

交互式应用程序，与事件循环, 272-273

QMainWindow 类, 326-327

操作和菜单, 327-336

应用程序状态, 339-341

剪贴板和数据传输, 341-343

停靠窗口, 337-338

练习, 334-336, 352-353

国际化, 351-352

撤销功能, 343-351

apt-cache 程序, 694, 696

apt-get 程序, 694-696

apt 系统, 694-697

aptitude 程序, 694, 696-697

argcToString() 函数, 201

ArgumentsList 类, 200-204

参数

命令行参数, 参数

算术运算, 46-50, 626-627, 629-630

算术运算符, 553




## A

- 数组, 617-618, 624-625, 632-633
  - 动态数组, 632
  - 函数和返回值, 627-628
  - 对象数组, 629
  - 原始类型数组, 629
  - 避免使用的原因, 122-123
- 分配数据类型, 206
- 赋值运算符, 629
- 赋值运算符, 47, 88-92, 553
- 赋值运算符=, 130
- 运算符结合性, 554
- 属性 (XML), 459
- auto 关键字, 606
- 自动存储区, 606

## B

- 反斜杠，C++ 字符串和, 642
- 基类, 168. 另请参阅 继承
  - 抽象基类，从...派生, 184-188
  - 成员初始化, 173-174, 645
  - 指针和引用, 261
  - 指针，向下转型, 587-589
  - 作为 QObject 类, 259-263
  - 虚基类，与...冲突解决, 648-649
- 基本类型变量，初始化, 43-44
- 行为型设计模式, 249
- 双向关系, 131
  - 关联关系, 130
  - 与循环依赖相比, 86-88, 672
- 二进制依赖, 295
- 位运算符, 553
- 块作用域, 71, 73, 598
  - 与文件作用域相比, 604-606
  - static 关键字, 84-85
- bool 关键字, 573
- 布尔转换, 48-49
- Boost 库, 284
- Boost 库, 277
- break 语句, 563
- 破坏封装, 76-77
- 桥接设计模式。另请参阅 享元设计模式
- 浏览在线文档, 7
- 按钮小部件, 284

## C

- C 编程语言，与 C++ 的关系, 3-4
- C++
  - 历史, 4-5
  - 与 C 的关系, 3-4
- 《C++ 程序设计语言》（Stroustrup 著）, 4
- C++ 字符串。另请参阅 字符串
- C++0x，正则表达式和, 442
- C++/Qt 设置
  - Mac OSX, 705
  - 开源平台, 698-704
    - 检查安装, 703
    - 从源代码下载 Qt, 700-703
    - 环境变量, 703-704
  - Win32 平台, 704-705
- 缓存文件, 675
- 回调, 464
- 捕获
  - 正则表达式中的字符, 442
  - QConsole 类中的键盘事件, 518-520
- CardGame GUI 练习, 334-336
- 关系中的基数, 131
- 与 case 标签相比, 560
- 与 goto 标签相比, 560
- 作用域, 600
- 强制转换
  - ANSI C++ 类型转换, 574-580
  - const_cast 运算符, 575-578
  - dynamic_cast 运算符, 587-589
  - reinterpret_cast 运算符, 578-579
  - static_cast 运算符, 575-577
  - C 风格强制转换, 574, 579
- RTTI（运行时类型识别）, 380-382, 587-590
- cdecl
- cerr（控制台错误）对象, 9, 28
- char 类型，对象大小和, 42-43
- 正则表达式中的字符集, 441
- 字符对象。另请参阅 父子关系
- 子进程, 507
- cin（控制台输入）对象, 9-10, 28
- 循环依赖脚本, 241
- 循环依赖
  - 反模式, 254
  - 与双向关系相比, 86-88, 672
- 类图。另请参阅 UML（统一建模语言）
- class 关键字, 69, 74
- 类成员。另请参阅 数据成员
- 类作用域, 71, 598, 602
- 类模板, 358-362
- 类
  - 访问说明符, 71-74
  - ArgumentList, 200-204
  - 赋值运算符, 88-92
  - 循环依赖与双向关系相比, 86-88, 672
  - 构造函数, 77-80
  - 转换构造函数, 91-94
  - 拷贝构造函数, 88-92
  - CustomerFactory, 485-487
  - 定义, 69-71, 596, 670
  - 术语定义, 236
  - 删除类, 409-413
  - 析构函数, 80-81
  - 封装, 74-75
  - 练习, 98-108
  - 类前置声明, 87-88, 240-241
  - 框架，说明, 247-248
  - friend 关键字, 76-77
  - 函数。另请参阅 函数
  - 在 GUI 开发中, 285-286
  - 隐式共享, 371-375
  - 继承。另请参阅 继承
  - ObjectFactory, 485-487
  - 多态类，内联函数和, 678
  - QAbstractItemDelegate, 402
  - QAbstractItemModel, 401, 403, 414-424
  - QAbstractItemView, 404
  - QAction, 327-336, 414-424
  - QActionGroup, 329-333
  - QApplication, 35, 46
    - 事件循环和, 272-273
    - 练习, 282-283
    - 初始化, 487-488
  - QBoxLayout, 299
  - QButtonGroup, 305
  - QCache, 205
  - QCalendarWidget, 434
  - QChar, 43
  - QClipboard, 341
  - QColorDialog, 434
  - QColumnView, 406
  - QCoreApplication, 46
  - QDataStream, 249-254
  - QDateEdit, 434
  - QDialog, 290-292, 309
  - QDialogButtonBox, 294
  - QDir, 127-129
  - QDirIterator, 127-129
  - QDockWidget, 337-338
  - QDoubleSpinBox, 467
  - QDoubleValidator, 434
  - QDoubleValidator, 438
  - QEvent, 273, 518
  - QFile, 33, 499
  - QFileInfo, 127-129
  - QFileSystemModel, 404-405
  - QFormLayout, 292, 306
  - QGraphicsItem, 645
  - QGraphicsObject, 645
  - QGraphicsView, 645
  - QGridLayout, 299
  - QHash, 205
  - QIcon, 298
  - QImage, 298
  - QInputDialog, 35, 276
  - QItemDelegate, 438
  - QKeySequence, 316
  - QLayout, 298-304
  - QLibrary, 243
  - QLineEdit, 434, 435
  - QLinkedList, 205
  - QList, 123, 204, 629
  - QListView, 406
  - QMainWindow, 326-327
    - 动作和菜单, 327-336
    - 应用程序状态, 339-341
    - 剪贴板和数据传输, 341-343
    - 停靠窗口, 337-338
    - 练习, 334-336, 352-353
    - 国际化, 351-352
    - 菜单和工具栏, 343-351
  - QMap, 205, 365-368
  - QMenu, 327-336
  - QMenuBar, 327-336
  - QMessageBox, 35
  - QMetaObject, 378-380
  - QMetaProperty, 380
  - QMetaType, 394-396
  - QMimeData, 341
  - QModelIndex, 404
  - QMultiMap, 205
- QMutex, 525
- QMutexLocker, 525
- QObject, 211
  - 作为基类, 259-263
  - 子对象管理, 269-272
  - 组合设计模式和, 264-272
  - 事件, 282
  - findChild() 函数, 267-268
  - 全局作用域和, 607-608
  - QObject 生命周期, 277
  - 备忘录设计模式和, 491-498
  - 多重继承, 274, 645
  - 属性描述, 383-386
  - Q_OBJECT 宏和 moc（元对象编译器）, 274-275
  - 信号和槽, 275-277
  - 线程安全, 524-525
  - 与值类型相比, 263-264
- QObjectBrowser, 318
- QObjectList, 260
- QObjectReader, 495-496
- QObject, 514-520
- QPaintDevice, 283
- QPainter, 323
- QPicture, 598
- QPixmap, 298
- QPrinter, 59, 591
- QProcess, 499, 506-522
  - 环境, 510-514
  - 练习, 520-522
- QSocket 类, 514-520
- QRegExp, 440, 442
- QRegExpValidator, 449-451
- QScopedPointer, 429
- QSemaphore, 525
- QSet, 205
- QSettings, 339-341, 421
- QSharedData, 372
- QSharedDataPointer, 372
- QSignalMapper, 429, 591
- QSize, 303
- QSizePolicy, 304
- QSortFilterProxyModel, 422
- QSpinBox, 37, 434
- QSplitter, 408
- QSqlDatabase, 499, 541-545
- QSqlQuery, 543-545
- QSqlTableModel, 548
- QStack, 205
- QStackedLayout, 299
- QStandardItemModel, 414-424
- QString, 25, 33, 35, 499, 681-682
- QStringList, 46, 124-127, 204
- QStyleDelegate, 410
- QTableView, 406, 548
- QTextEdit, 342
- QTextStream, 30, 35, 116-119, 249-254
- QThread, 499, 522-536
  - 并发编程, 536-537
  - 并行素数计算器示例, 526-532
  - 线程安全, 524-525
- QThreadPool, 522
- QTimeEdit, 434
- QTimer, 319-322
- QToolbox, 329-333
- QTreeView, 406, 424
- QTreeWidget, 424
- QTreeWidgetItem, 424
- QUndoCommand, 444-451
- QValidator, 438-440, 451-454
- QVariant, 348-386, 589
- QVector, 205
- QWaitCondition, 525
- QWidget, 261-283, 499
- QXmlContentHandler, 463, 464
- QXmlDefaultHandler, 464
- QXmlSimpleReader, 463
- QXmlStreamReader, 461, 476-479
- QXmlStreamWriter, 461, 476
- 关系, 129-131
- 字符串, 10, 25
- 子对象, 98
- Ui 类, 309
- classHead(), 69
- cleaningName() 函数, 380
- cleaningName() 项目文件, 668-669
- cleaningName() testCase() 函数, 278
- clicked() 信号, 276
- 客户端代码, 68, 71-72, 175-176
- 剪贴板和数据传输, 341-343
- 代码容器，术语, 236
- 代码示例
  - 抽象工厂设计模式, 483-484-485
  - 抽象表模型, 418-420
  - 使用 qmake 访问环境变量, 237
  - 将操作添加到菜单、动作组、工具栏, 329-333
  - 指针聚合, 309-311
  - 匿名命名空间, 614
  - ArgumentList 类, 200-201
  - ArgumentList 类函数, 201-203
  - 算术运算, 48-50
  - 数组, 624-625
  - 数组和函数返回值, 628
  - assert 宏, 73-74
  - 块作用域, 73
  - bool 转换, 573
  - 在 QConsole 类中捕获键盘事件, 518-520
  - 循环依赖, 87
  - 类定义, 596, 670
  - 类模板, 359-361
  - 客户端代码, 68, 72
  - 多重继承的客户端代码, 644
  - 子对象的客户端代码, 98
  - 剪贴板和数据传输, 342
  - 命令行参数, 44, 199-200
  - 具体事件处理程序, 465-466
  - 并发映射/处理程序, 533-535
  - 配置 Qt, 702
  - const 正确性, 577
  - const 全局变量, 607-609
  - const 关键字和指针, 63-64
  - const 成员函数, 95-96
  - 构造函数, 78-79
  - 控制结构, 561
  - 转换构造函数, 91-93, 94
  - 转换运算符, 581-582
  - 拷贝赋值运算符, 89-91
  - 拷贝构造函数和继承, 194-198
  - CustomerFactory 类, 486-487
  - 数据库连接, 542
  - 数据库模型, 548
  - DDL 语句, 542-543
  - 声明, 596
  - 声明指针, 618
  - 在函数中声明变量, 139-140
  - 定义导出宏, 243
  - 委托类, 410-412
  - delete 运算符, 622-623
  - 从抽象基类派生, 186-188
  - 对话框, 290-291
  - 目录遍历, 127-128
  - DocBook 头文件, 472
  - DOM 树遍历, 468-469-470-471
  - dynamic_cast 运算符, 588-589
  - 动态属性, 390-394
  - 编辑触发器, 412-413
  - 可编辑表模型, 420-422
  - 基础 C++ 语法, 5-6
  - 枚举, 566-567
  - 环境变量，使用 bash 设置, 704
  - 环境和进程, 513-514
  - 事件驱动编程, 464
  - 事件, 315
  - 文件流, 31
  - findChildren() 函数, 268
  - 使用 Designer 进行表单设计, 308
  - 表单布局, 293-294
  - 类前置声明, 87, 88
  - 函数调用运算符, 585-587
  - 函数指针, 369
  - 函数模板, 356-357
  - 函数, 12-13
  - 函数对象, 370-371
  - 全局作用域与文件作用域, 603
  - 全局作用域与成员作用域运算符, 145
  - goto 语句, 598-599
  - 头文件, 69-70
  - 隐藏函数, 192-193
  - HTML 文档, 458
  - QUndoCommand 类中的图像操作, 344-345-346, 347-350
  - 隐式类型转换, 572
  - 包含头文件, 671
  - 继承客户端代码, 175
  - inherits() 函数, 382
  - 初始化静态数据成员, 83-84
  - 内联函数, 160-161
  - 输入掩码, 436-437
  - 使用 cin 和 cout 进行输入/输出, 9-10
  - invokeMethod() 函数, 396, 397
  - 调用 SAX 风格的 XML 解析器, 462-463
  - 迭代结构, 563
  - 链接, 672
  - 列表和迭代, 125-126
  - Makefile, 666-668
  - 操纵符, 29
  - 成员函数定义, 70
  - 基类的成员初始化, 174
  - 内存错误, 683
  - 修复的内存错误, 685-686-687
  - 内存泄漏和数组索引错误, 684
  - 菜单栏, 328




元数据, 500-505
元类型, 394
ModelTest 工具, 428-429
多重继承, 643-644
多个命名空间, 612-613
多个视图, 406, 407
命名空间作用域, 601-602
命名空间变量声明, 614-615
命名空间, 611-612
命名约定, 58-59
嵌套类, 497-498
对象创建, 42-43
重载函数, 15, 16, 136-138
重载和覆盖函数, 191-192
基于 const 的重载, 156-157
运算符重载, 142-144
paintEvent() 方法, 323, 324, 325
并行素数计算器示例
  filter() 算法 (QtConcurrent), 531-532
  生产者-消费者模型, 526-530
按引用传递参数, 149-150
按值传递参数, 147-148
电话号码识别, 445-448
指针运算, 206
指针强制转换, 212-224
指针索引, 630-631
指针问题, 619
指针, 56
多态, 177-178
  和虚析构函数, 638-641
  来自构造函数, 489-490
预处理语句, 544-545
私有派生, 650-652
进程控制和 QProcess 类, 507-509
项目文件, 37
属性描述, 383-386
Q_INVOKABLE 宏, 485
QFileSystemModel 类, 485
QKeySequence 类, 316-317
QMainWindow 类, 372
QModelIndex 类, 372
qobject_cast, 381-382
QObject 子对象管理, 269-270
QObjectReader 类定义, 495-496
Qonsole 类, 515-517
qrc 文件, 296
qRegisterMetaType() 函数, 395-396
QSettings 默认构造函数, 339
qSort() 函数, 363-364

Qt 命令行参数处理, 46
Qt 输入/输出对话框, 35
Qt 字符串, 26-27
QTestLib 框架, 278-281
QTextStream 类, 116-119
QTextStream, 30
QTimer 类, 320-322
查询和结果, 546-547
QVariant 类, 387-389
读取 QSettings, 33
读取字符串, 31-33
引用计数, 373-375
引用返回, 154-155
指向 const 的引用, 152-153
指向图像资源的引用, 297
正则表达式验证, 449-450
保存和恢复应用程序状态, 340-341
作用域解析运算符, 604-606
简单派生, 170-173
单例工厂, 487
智能指针, 429-431, 591
排序映射示例, 365-366, 367-368
排序和过滤表模型, 423-424
分割器小部件, 408
基于分割器的模型, 415-417, 418
静态数据, 82-83
静态初始化, 85-86
static_cast 和 const_cast 运算符, 575-576
流运算符, 250-254
布局中的拉伸和间距, 302-303
字符串字面量, 39
字符串, 26
struct 关键字, 67
子类化 QValidator 类, 451-453
子对象, 97
下标运算符, 583-584
switch 语句, 599-600
定时器, 317-318
命名空间中的顶级窗口, 615
树小部件示例, 493-494
树, 425-427
验证器, 438-439
可变长度参数列表, 163
虚基类, 648-649
虚函数, 636-638
小部件布局, 299-301
XHTML 文档, 458-459
XML 文档, 459
XML 格式化, 492-493

使用 DOM 生成 XML, 473-476
XML 解析器输出, 466
XML 流, 477-479
代码库。另见 库
代码复用。另见 库
Code Synthesis ODB, 541
编码标准, 115-116
命令设计模式, 343-351
命令行参数
  抽象工厂, 200-204
  在 main() 函数中, 44-46
  处理, 198-204
命令行 shell, Qonsole 类, 514-520
命令
  g++-6
  info, 7
  list, 680
  make, 17-23, 666-669
  make clean, 668
  make dist, 669
  make distclean, 669
  make install, 669
  man, 7
  qmake, 17-23, 666-669
    访问环境变量, 237
    qmake.conf 文件, 237
  update-alternative 开关, 703
  alternatives, 681
  where, 681
注释, 7, 244
指针上的比较操作, 630
编译
  编译器选项, 6-7
  gcc (GNU C 编译器), 6
  项目文件的, 17-23
编译时绑定, 179
编译时依赖, 238
已编译模块, 术语定义, 236
编译器, 解释, 235
组件对象, 264
组合设计模式, 259, 264-272, 467
  子对象, 269-272
  包含子项, 267-268
组合, 206-210, 264
组合, 76
组合关系, 130, 131
复合语句, 555-558
COMPUTERNAME 环境变量, 511
具体类, 与抽象基类相比, 184-185
具体事件处理程序, 465-466

并发
  进程控制, 506-522
  环境, 510-514
  练习, 520-522
  Qonsole 类, 514-520
  线程, 522-536
    练习, 536-537
    准则, 523
    make 实用程序算法, 533-536
  并行编程
    并行数字计算器示例, 526-532
    性能影响, 522
    线程安全, 524-525
条件运算符, 三元条件运算符, 16
条件语句。另见 控制结构
CONFIG += console, 22
CONFIG += app-bundle, 22-24
配置 Qt, 702
多重继承中的配置解析, 645-649
  使用虚基类, 648-649
  使用虚拟继承, 647-648
逻辑与运算符 (&&), 49
connect 语句, 275
控制台
  数据库连接, 541-545
  排队连接, 505
MVC 中的控制台支持, 10
const_cast 运算符, 575-578
const 关键字, 53-54
  函数和, 95-97
  全局变量, 607-609
  基于 const 的函数重载, 155-158
  指针和, 61-64
  指向 const 的引用参数, 152-153, 372
常量。另请参见 字面量
  const 关键字, 53-54
  与预处理器宏相比, 54
构造函数, 13, 77-80
  拷贝构造函数, 91-94, 580
  拷贝构造函数, 88-92, 194-198
  显式构造函数, 260
  继承和, 193-194
  来自构造函数的多态, 489-490
  virtual 关键字和, 179
容器小部件, 285
容器
  聚合, 206-210
  数组, 617-618, 624-625, 632-633
    动态数组, 632
    函数和返回值, 627-628
    对象的, 629
    原始类型的, 629
    避免的原因, 122-123
  类模板, 538-562
  代码容器, 术语, 236
  组合, 206-210
  生成器, 123
  迭代器, 123-129
    目录遍历, 127-129
    QStringList 类和, 124-127
  托管容器, 206-210
  指针容器, 206, 210-228
    复制, 211
    练习, 224-228
    库示例, 212-224
  Qt 容器类, 204-206
  值容器, 206, 365-368
上下文菜单, 327
continue 语句, 563
控制结构
  术语定义, 555
  练习, 560-561
  解释, 558
  if 语句, 558-559
  switch 语句, 559-560
控制器, 286
MVC (模型-视图-控制器), 400-402
转换构造函数, 91-94, 580
转换运算符, 重载, 581-582
转换
  显式类型转换
    ANSI C++ 类型转换, 574-580
    C 风格强制转换, 574, 579
    RTTI (运行时类型识别), 587-590
  隐式类型转换, 570-574
复制粘贴编程反模式, 255
拷贝赋值运算符, 93, 194
拷贝构造函数, 88-92, 194-198
复制
  托管容器, 207
  指针容器, 211
  QObject 类, 260, 264
核心模块 (Qt), 116-119
cout (控制台输出) 对象, 9, 28
.cpp 文件, 672
CPPLIBS 环境变量, 236-238, 511

崩溃, 故障排除, 680-682
创建型设计模式, 249, 481-491
  抽象工厂, 482, 483-487
  工厂的优点, 488-490
  练习, 490-491
  单例, 482, 487-488
cstdarg 库, 162
C 风格强制转换, 574, 579
C 风格字符串, 25
自定义事件, 与信号和槽相比, 318
自定义迭代器类, 485-487

### D
数据成员, 68, 69。另请参见 属性
  用于基类, 初始化, 173-174
  static 关键字, 82-84
通过剪贴板的数据传输, 341-343
数据库模型, 548-549
数据库播放列表 (多媒体播放器示例), 661
数据库编程, 539-541
  数据库模型, 548-549
  DDL 语句, 542-543
  所需驱动程序, 540
  预处理语句, 543-545
  QSqlDatabase 类, 541-545
  查询和结果集, 546-548
  SQLite, 540
数据类型。另见 类型
DDL 语句, 542-543
Debian
  替代版本, 符号链接到, 697
  apt 系统, 694-697
  依赖项, 安装, 701
  使用原因, 691-692
  推荐的发行版, 692-693
  与不稳定发行版相比的软件要求, 693
可调试目标, 构建, 678-679
调试器, 678-687
  可调试目标, 构建, 678-679
  gdb 快速入门, 680-682
  内存错误, 查找, 682-687
声明
  与定义相比, 595-597
  前向类声明, 87-88, 240-241
  函数, 13
  元类型, 394-396
  变量, 8

函数中的默认参数, 138-141
默认构造函数, 78
默认拷贝构造函数, 92
#define 预处理器指令, 与内联函数相比, 159-162
定义类, 69-71, 670
  声明成员, 595-597
  成员函数, 70
  QObject 类, 259
  表, 542-543

定义, 查找, 676-677
代理, 401, 409-413, 661
delete 运算符, 57-59, 620-623, 625, 632
deleteLater() 函数, 277
依赖项
  二进制依赖项, 295
  安装, 701
  使用库的依赖项管理, 238-241
  依赖关系, 列出, 696
解引用运算符 *, 54-57
从抽象基类派生, 184-188
  抽象类, 200-204
  AbstractIterator 类, 177-183, 180-183
  与多态, 168-177
  单继承, 168-177
    客户端代码示例, 175-176
    练习, 177
    扩展函数, 174
    基类的成员初始化, 173-174
派生类, 168, 587-589。另见 继承
设计模式教程网站, 257
设计模式
  反模式, 254-257
  命令, 343-351, 344-351
  组合, 259, 264-272, 467
    子项管理, 269-272
    查找子项, 267-268
  创建型设计模式, 481-491
    工厂设计模式, 483-487
    工厂的优点, 488-490
    练习, 490-491
    单例, 482, 487-488
  解释, 248-249
  外观, 498-505
  享元, 371-375
  迭代器, 124
  备忘录, 491-498
    导出到 XML, 493-495
    使用抽象工厂导入, 495-498
  元对象, 378-380
  观察者, 259, 272
  信息资源, 256-257
  序列化器, 249-254
  策略, 560
设计模式 (Gamma 等), 248
设计器, 286-289
停靠窗口, 338
  与小部件集成, 306-313
  开源方法, 309-311
  表单设计, 307-309
  QCreator 和, 311-313

DESTDIR 环境变量, 241
静态对象的销毁, 488
析构函数, 13, 80-81
  继承和, 198
  用于指针容器, 210-211
  虚析构函数, 180, 638-642
开发包, 235-236
Dia, 689, 690
诊断信息, Wall 命令行选项, 6
对话框。另见 Qt 对话框
目录遍历, 127-129
分派器对象 ([ ]), 49
显示代理, 285
发行版, 推荐的基于 Debian 的发行版, 692-693

DLL
  在 Microsoft 平台上构建, 242-243
  用于链接器, 674
DocBook, 459
停靠窗口, 337-338
文档对象模型 (DOM), 462, 466-476
  树遍历, 467-471
  XML 生成, 472-476
文档
  头文件, 664-665
  用于头文件, 浏览, 7
  Qt 的在线资源, 24-25
DOM (文档对象模型), 462, 466-476
  树遍历, 467-471
  XML 生成, 472-476
do...while 循环, 562
下载, 381, 469, 587-589
从源代码下载 Qt, 700-703
dpkg 程序, 694, 696
用于数据库编程的驱动程序, 540
动态数组, 625, 632




- 动态绑定，179
- dynamic_cast 运算符，587-589
- 动态属性，389-394
- 动态存储分配，57-59, 620-623
- 动态存储区，606

## E

- Eclipse，689
- 编辑触发器，411
- 可编辑表模型，420-422
- 编辑播放列表（音乐播放器示例），661
- 元素（XML），459
- 省略号 (...)，在可变长度参数列表中，162-163
- emit 语句，275-276
- 封装，74-75, 76-77
- 加密，练习，164-166
- enum 关键字，565-567
- 枚举，565-567
- 枚举器变量
  - C++/Qt 运算符源平台，703-704
  - 用于列表设置，326-328
  - 进程控制与，510-514
- QTDIR，242
- 设置，511-512
- 环境，进程控制与，510-514
- 错误消息
  - 在链接器中，674-678
- 段错误，620
- 错误。另见 运行时错误
- /etc/apt/sources.list，694
- 事件驱动解析，464
- 事件循环
  - 在 GUI 开发中，314-322
  - 动作事件与信号和槽，318
  - QTimer 类，319-322
- QApplication 类与，272-273
- 事件。另见 QEvent 类
  - 键盘事件，在 QConsole 类中捕获，518-520
  - paintEvent() 方法，323-325
- 示例。另见 代码示例
- 可执行文件
  - 名称，6
  - 运行，7
- 练习。另见 MP3 Jukebox 作业
  - 动作和菜单，354-356
  - 类，98-108
  - 线程，536-537
  - 类型和表达式，592-594
  - 验证，454-455
  - 验证器，440

- 退出状态，44
- 显式构造函数，260
- explicit 关键字，94
- 显式类型转换
  - ANSI C++ 强制转换，574-580
  - C 风格强制转换，574-579
  - RTTI（运行时类型识别），587-590
- 导出宏，定义，242-243
- 导出符号，677
- 导出到 XML，493-495
- 表达式
  - 术语定义，552
  - 练习，592-594
  - 显式类型转换
    - ANSI C++ 类型转换，574-580
    - C 风格强制转换，574, 579
    - RTTI（运行时类型识别），587-590
  - 隐式类型转换，570-574
  - 逻辑表达式，求值，564-565
  - 正则表达式，440-449
    - 示例，440
    - 练习，448-449
    - 电话号码识别示例，444-448
    - 语法，440-442
    - 验证，449-451
- 扩展函数，174
- 可扩展标记语言。另见 XML（可扩展标记语言）
- extern 关键字，603, 614-615
- 提取运算符，9-10

## F

- 外观设计模式，498-505
- 工厂，481-491
  - 抽象工厂，使用导入，495-498
  - 抽象工厂设计模式，482, 483-487
  - 优点，488-490
  - 练习，490-491
  - 单例设计模式，482, 487-488
- 字段，68
- 文件作用域，598, 602-603, 604-606
- 文件流，30-35
- filter 算法（QtConcurrent），并行素数计算器示例，531-532
- 过滤
  - 播放列表（音乐播放器示例），661
  - 表模型，422-424
- findChildren() 函数，267-268
- 查找
  - 头文件，23-24
  - 内存错误，682-687
  - 缺失定义，676-677
  - 缺失有效引用，677
- 享元设计模式，371-375
- 文件夹，翻译，127-129
- for 循环，562
- foreach() 宏，218
- 使用 Designer 进行表单设计，307-309
- 表单布局，292-294, 313-314
- 前置类声明，87-88, 240-241
- 前置声明，包括头文件与，671
- 框架
  - 说明，247-248
  - MVC（模型-视图-控制器），400-402
  - Qt 模型-视图，402-413
    - 适配器类，404
    - 模型子类，404
    - 多视图，406-408
    - QFileSystemModel 类，404-405
    - QtTestLib，277-281
- 自由存储区，606
- friend 关键字，76-77
- 函数调用运算符，重载，585-587
- 函数指针，368-371
- 函数原型，13, 14
- 函数作用域，598-600
- 函数模板，356-358
- 函数，13-17
  - 访问说明符，169
  - addDockWidget()，337
  - addSpacing()，302
  - addStretch()，302
  - addWidget()，302
  - addWidget()，299
  - argsToStringList()，201
  - 数组与，627-628
  - 回调，464
  - 类与，69
  - className()，380
  - cleanupTestCase()，278
  - 命令行参数，处理，198-204
  - const 关键字与，95-97
  - 构造函数，77-80
  - 声明，13
  - 默认（可选）参数，138-141
  - 定义，595
  - deleteLater()，277
  - 析构函数，80-81
  - 加密，练习，164-166
  - 练习，17
  - exit()，174
  - findChild()，174
  - findChildren()，267-268
  - foreach()，218
  - getChar()，508
  - getSwitch()，201
  - getSwitchArg()，201
  - 隐藏，192-193
  - inherits()，382
  - initTestCase()，278
  - 内联函数，158-162
    - #define 预处理指令与，159-162
    - 多态类与，678
  - invokeMethod()，396-397
  - join()，124
  - length()，43
  - main()，命令行参数在其中，44-46
  - 主窗口函数定义，70
  - methodCount()，380
  - moveToThread()，380
  - operator<()，9
  - operator=()，590-591
  - operator>()，9-10
  - 重载，14-16, 135-138, 155-158, 191-193
  - 覆盖，191-193
  - paintEvent()，323-325
  - 参数
    - 按引用传递，148-152
    - 按值传递，146-148
    - const 引用，152-153, 372
    - 模板参数与，596
    - 可变长度参数列表，162-163
  - printFunction()，68
  - qDebug()，185
  - qDebug() 函数，185
  - qRegisterMetaType()，394-396, 505
  - qSort()，362-364
  - read()，508
  - readLine()，508
  - 引用返回，154-155
  - 必需元素，13
  - restoreState()，340
  - 返回值，154
  - saveState()，340
  - setCentralWidget()，337
  - setContent()，467
  - setGeometry()，298
  - setHtml()，341
  - setImageData()，342
  - setMimeData()，341
  - setPlainText()，508
  - setText()，341
  - setUrl()，342
  - 信号和槽，275-277
  - split()，124
  - start()，507
  - startDetached()，507
  - startElement()，498
  - superClass()，380
  - toInt()，46
  - toString()，371, 387, 493-495
  - tr()，351-352
  - 未继承的类型，193
  - validate()，438
  - 虚函数，调用，635-638
  - writeln()，508
- 函数，368-371

## G

- -g 命令行开关，679
- g++ 命令，6
- 通过引用计数的垃圾回收，371-375
- gcc（GNU C 编译器），6
- gdb（GNU 调试器），678-687
  - 调试目标，构建，678-679
  - 内存错误，查找，682-687
  - 快速参考，680-682
- gdbinit，682
- 泛化，169
- 泛型容器，123
- 泛型
  - 算法和运算符，362-364
  - 练习，375-376
  - 模板与，355-362
    - 类模板，358-362
    - 练习，362
    - 函数模板，356-358
- getChar() 函数，508
- getSwitch() 函数，201
- getSwitchArg() 函数，201
- 全局函数，static 关键字，86
- 全局命名空间污染，82
- 全局运算符，成员运算符与，145
- 全局作用域，82, 598, 603-604
- 命名空间，610-615
- QObject 类与，607-608
- 全局变量
  - const 关键字，607-609
  - static 关键字，86
  - QApplication，86
- goto 语句/模式，255
- goto 标签，case 标签与，560
- goto 语句，598-600
- 图形。另见 图像
- 正则表达式中的分组字符，442
- GUI 开发
  - 其中的类，285-286
  - 设计器，286-289
  - 其中的事件循环，314-322
  - 自定义事件与信号和槽，318
  - QTimer 类，319-322
  - 图像、图标、资源，295-298
  - 输入表单，练习，313-314
  - QMainWindow 类，326-327
  - 其他菜单，326-336
  - 应用程序图标，339-341
  - 剪贴板和数据传输，341-343
  - 停靠窗口，337-338
  - 练习，334-336, 352-353
  - 国际化，351-352
  - 撤销功能，343-351
  - 小部件。另见 小部件
- gui 模块（Qt），116

## H

- 硬编码反模式，255
- 头文件
  - 循环依赖与双向关系，86-88, 672
  - 在类定义中，69-71
  - 术语定义，236
  - 查找，23-24
  - 包含，671
  - 列表，664-665
- 堆，606
  - QObject 类与，277
  - 值类型与，264
- 堆损坏，617, 620-623
- 隐藏函数，192-193
- C++ 历史，4-5
- HOME 环境变量，510
- HOSTNAME 环境变量，511
- HTML（超文本标记语言），XML（可扩展标记语言）与，457-458
- Huston, Vince，257

## I

- GUI 开发中的图标，295-298
- ics.com，25
- id3lib 库，498
- 标识符，37。另见 关键字
  - 声明，595
  - 练习，40
  - 作用域，71, 597-606
    - 块作用域，598
    - 类作用域，602
    - 文件作用域，602-603
    - 函数作用域，598-600
    - 全局作用域，603-604
    - 命名空间作用域，601-602
    - 作用域解析运算符，604-606
- IDE（集成开发环境）
  - 特性，688-689
  - 开源 IDE，689
  - QtCreator，119-120
- if 语句，558-559
- #ifndef 包装器，670
- 图像
  - 在 GUI 开发中，295-298
  - paintEvent() 方法，323-325
  - QUndoCommand 类示例，344-351
- 实现（类），74
- 隐式共享，371-375
- 隐式类型转换，570-574
- 使用适配器工厂导入，495-498
- #include 指令，7-8, 669-672
  - 循环依赖与双向关系，86-88
  - 依赖与，240-241
  - 查找头文件，23-24
  - 库复用，235
  - 封装头文件，70
- INCLUDEPATH 环境变量，238
- 包含头文件，671
- 索引
  - 在指针上，630-631
  - Qt 源代码，119-120





- 间接, 57
- 指针上的间接操作, 630
- 无限循环, 562
- 中缀运算符符号, 552
- info 命令, 7
- 继承
    - 构造函数和, 193-194
    - 复制赋值运算符和, 194
    - 构造函数和, 194
    - 默认和参数列表类, 200-204
    - 从抽象基类派生, 184-188
    - 设计, 189-191
    - 析构函数和, 198
    - 函数隐藏, 192-193
    - 多重继承, 642-649
        - 冲突解决, 645-649
        - public、protected、private 派生, 650-652
        - qobject_cast, 382
        - QObject 类和, 274
        - 与 QObject 类一起, 645
        - 语法, 643-645
    - 重载和覆盖函数, 191-193
    - 指针容器和, 210-228
    - 多态, 177-183
        - 简单多态, 168-177
        - 单继承, 175-176
        - 练习, 177
        - 扩展函数, 174
        - 基类的成员初始化, 173-174
        - 不被继承的函数类型, 193
        - 变量, 635-638
- inherits() 函数, 382
- 初始化
    - 基类成员, 173-174
    - 基本类型变量, 43-44
    - 使用成员初始化列表, 77
    - 初始化顺序, 194, 645
    - 指针, 623
    - 静态对象, 85-86
    - 变量, 8, 597
- initTestCase() 函数, 278
- 内联函数, 158-162
    - 与 #define 预处理器指令相比, 159-162
    - 多态类和, 678
- 输入。另见 输入/输出
- 输入对话框, 291-292
- 输入表单，练习, 313-314
- 输入 kludge 反模式, 254
- 输入掩码, 435-438
- 输入验证。另见 验证
- 输入小部件, 285, 438-440
- 输入/输出, 8-13。另见 流
    - 练习, 10-13
    - Qt 对话框用于, 35-37
- 在数据库中插入行, 543-545
- 插入运算符, 9
- 实例化
    - 依赖项, 701
    - 库, 241-247
    - 从软件包安装 Qt, 701
- 整数除法, 48
- 整型，有符号与无符号, 567-570
- 集成开发环境 (IDEs)
    - 特性, 688-689
    - 开源 IDE, 689
    - QtCreator, 119-120
- 交互式应用程序，事件循环和, 272-273
- 接口臃肿反模式, 254
- 国际化, 351-352
- invokeMethod() 函数, 396-397
- iostream。另见 输入/输出
- 迭代结构, 561-564
- 迭代器设计模式, 124
- 迭代器, 123-129
    - 方向性, 127, 127-129
    - 与指针相比, 124
    - QStringList 类和, 124-127

## J-K

- jEdit, 460
- join() 函数, 124
- join() 函数。另见 MP3 Jukebox 作业
- jukebox 示例。另见 MP3 Jukebox 作业
- kate (KDE 高级文本编辑器), 460
- KDE，使用原因, 692
- kdevel-devel.gl, 681
- 键盘事件，在 QConsole 类中捕获, 518-520
- 关键字。另见 类型
    - auto, 606
    - class, 69
    - const, 53-54
    - 函数和, 95-97
    - 全局变量, 607-609
    - 基于的函数重载, 155-158
    - 指针和, 61-64
    - 引用参数到, 152-153, 372
    - enum, 565-567
    - explicit, 94
    - extern, 603, 614-615
    - friend, 76-77
    - 列表, 662
    - 修改简单类型, 40
    - new, 606
    - operator, 141
    - 运算符别名, 553
    - 重复, 607
    - static: 81-86
        - 块作用域, 84-85
        - 数据成员, 82-84
        - 文件作用域, 602
        - 全局函数/变量, 86
        - 局部变量, 82
        - 对象初始化, 85-86
        - QObject 类和, 277, 607-608
    - struct, 67-68, 74
    - template, 356
    - using, 612
    - virtual, 176, 177-180, 185
    - volatile, 62-63, 525
- Kubuntu, 693

## L

- 标签, 598-600
- 语言翻译, 351-352
- 布局, 285, 298-305
    - 练习, 304-305
    - 大小策略和大小提示, 303-304
    - 间距，拉伸，支撑, 302-303
- length() 函数, 43
- lib 文件，解释, 235
- lib 软件包, 235-246
- libqt 库, 248
- 库
    - 抽象工厂和, 485-487
    - 术语定义, 236
    - 依赖管理, 238-241
    - 解释, 234-236
    - 框架，解释, 247-248
    - 安装, 241-247
    - 链接到, 236-238
    - 插件和, 488
    - 指针容器示例, 212-224
    - Qwt 和 Qxt, 688
    - 重用, 236-238, 675
- LIBS 环境变量, 238
- linkist 工具, 352
- 链接时间依赖, 238
- 链接器, 672-678
    - 错误消息, 674-678
    - 解释, 235
- 链接到库, 236-238
- 链接到库，推荐的基于 Debian 的发行版, 692-693
- list 命令, 680
- 列表。另见 容器
    - QList 类, 123
    - QStringList 类，迭代器和, 124-127
- 字面量, 37。另见 常量
    - 示例, 37-39
    - 练习, 40
    - 字符串字面量, 39-40
- 加载播放列表, 658-659
- 局部变量，static 关键字, 82, 386
- 逻辑表达式，求值, 364-365
- 逻辑运算符, 553
- 循环, 361-364
- loadtest 工具, 352
- update 工具, 352
- 布尔（boles），引用变量和, 60-61
- MallocDebug.app, 687
- man 命令, 7
- 托管容器, 206-210
- 操纵符, 10, 29-30
- mapReduce() 算法 (QtConcurrent), 533-536
- 掩码字符, 455
- 掩码。另见 输入掩码
- 媒体播放器示例。另见 MP3 jukebox 作业
- 成员访问说明符。另见 访问说明符
- 成员函数用于
- 成员初始化列表, 77
- 成员初始化，顺序, 645
- 成员运算符，与全局运算符相比, 145
- 成员选择运算符, 590-591
- 备忘录设计模式, 491-498
    - 导出到 XML, 493-495
    - 使用抽象工厂导入, 495-498
- 内存访问, 54-60, 617-618, 623-624.
    - 另见 指针
    - 取地址运算符 (&), 54-57
    - 数组, 624-625, 632-633
    - 动态数组, 632
    - 函数和返回值, 627-628
    - 对象的, 629
    - 原始类型的, 629
    - 释放运算符 (), 54-57
    - 动态存储分配, 57-59
    - 练习, 60, 633
    - 通过引用计数的垃圾回收, 371-375
    - 堆损坏, 602-603
    - 指针，故障排除, 618-620
    - 智能指针, 429-431
- 内存损坏，段错误, 620
- 内存错误，查找, 682-687
- 内存泄漏, 367, 621-623
- 内存管理运算符, 553
- 菜单
    - 动作, 327-336
    - 练习, 334-336
    - 菜单字符
        - 用于输入掩码, 435
        - 在正则表达式中, 440-442
- 元对象编译器 (moc), 274-275, 362, 379
- 元数据, 498-505
- MetaObject 设计模式, 378-380
- 元类型，声明和注册, 394-396
- methodCount() 函数, 380
- 方法学反模式, 255
- Microsoft 平台，在其上构建 DLL, 242-243
- 杂项运算符, 553
- moc (元对象编译器), 274-275, 362, 379
- 模态对话框, 290
- 模型索引, 404
- 模型-视图-控制器 (MVC) 框架, 400-402
- 模型, 286
    - 练习, 431-433
- MVC (模型-视图-控制器) 框架, 400-402
- 模型-视图框架, 402-413
- Qt
    - 委托类, 409-413
    - 模型索引, 404
    - 多视图, 406-408
    - QFileSystemModel 类, 404-405
    - 表模型, 414-424
        - 可编辑模型, 420-422
        - 排序和过滤, 422-424
        - 标准与抽象, 414-420
    - 树模型, 424-429
    - 视图和, 399-400
- ModelTest 工具, 427-429
- 取模运算符 (%), 48
- mono 框架, 248
- Monotouch 设计模式, 340
- 移动到废纸篓操作, 524
- MP3 Jukebox 作业, 524
    - Phonon/MultiMediaKit 设置, 656-657
    - 播放列表
        - 当前播放列表设置, 657-658
        - 数据库播放列表, 661
        - 加载和保存, 658-659
        - 排序，过滤，编辑, 661
        - 源选择器, 659-660
        - 星标委托, 661
- MVC
    - CONFIG += console, 22
    - 控制台支持, 10
    - 媒体文件, 498
    - MultiMediaKit。另见 Qt MultiMediaKit
- 多重继承, 642-649
- 多重继承冲突, 645-649
    - 与虚基类, 648-649
    - 与虚拟继承, 647-648
- public、protected、private 派生, 650-652
- qobject_cast, 382
- QObject 类和, 274
- 与 QObject 类一起, 645
- 语法, 643-645
- 多视图, 406-408





multiplicity specifiers, 129, 131

music player example. See MP3 jukebox assignments

MVC (Model-View-Controller) framework, 400-402

## N

- 名称
  - 可执行文件的名称, 6
  - 函数原型中的参数名, 14

- 命名空间作用域, 598, 601-602

- 命名空间, 8, 610-615
  - 匿名命名空间, 613-614
  - 术语定义, 236
  - 开放命名空间, 614
  - QtConcurrent, 522-556
    - 练习, 536-537
    - mapReduce() 算法, 533-536
    - 并行素数计算器示例, 526-532
    - 线程安全, 524-525

- 为小部件命名和, 614-615

- 为 Qt 小部件命名, 114-116

- 为小部件命名, 288

- 关系中的可导航性, 131

- 嵌套控制结构, 558

- new 关键字, 606

- new 运算符, 57-59, 632

- 节点 (XML), 459

- 非模态对话框, 290

- 空指针, 59

- 数值类型, 15

- 静态对象
  - 销毁, 488
  - 与命名空间, 614-615
  - 存储类, 606-610
    - const 全局变量, 607-609
    - 练习, 609-610
    - 全局作用域, 607-608
    - 列表, 606-607

- 子类, 98

- 观察者, 观察者模式, 259, 272

- 观察者, 272

- 反码表示法, 568

- 一对多关系, 129

- 在线文档, 浏览, 7

- Qt 的在线资源, 24-25

- 开放命名空间, 614

- 开源 IDE, 689

- 开源软件包, 235-236

- 开源平台, C++/Qt 设置, 698-704
  - 检查安装, 703
  - 从源代码下载 Qt, 700-703
  - 环境变量, 703-704

- 操作数
  - 术语定义, 552
  - 所需数量, 554

- 操作系统 shell, 设置环境变量, 511

- operator(), 重载, 585-587

- operator[], 重载, 583-584

- operator<<() 函数, 9

- operator->() 函数, 590-591

- operator->() 函数, 9-10

- operator 关键字, 141

- 运算符
  - 取地址运算符 (&), 54-57
  - 别名, 535
  - ANSI C++ 类型转换, 574
  - const_cast 运算符, 575-578
  - dynamic_cast 运算符, 587-589
  - explicit 转换运算符, 578-579
  - static_cast 运算符, 575-577
  - 算术运算符, 46-50, 626-627
  - 布尔运算符, 48-49
  - 特性, 554
  - 分类, 553
  - 条件运算符, 三元条件运算符, 16
  - 转换运算符, 重载, 581-582
  - 复制赋值运算符, 89, 194
  - 术语定义, 552
  - 解引用运算符 (*), 54-57
  - 动态存储分配运算符, 57-59, 620-623
  - 函数调用运算符, 重载, 585-587
  - 泛型与, 362-364
  - 逻辑表达式, 求值, 564-565
  - 成员选择运算符, 590-591
  - 重载, 141-146
  - 作用域解析,
  - sizeof() 运算符, 42
  - 针对流, 250-254
  - 下标运算符, 重载, 583-584
  - 表, 555-556
  - typeid() 运算符, 589-590
  - 有效指针操作, 629-631

- 函数中的可选参数, 138-141

- 输出。参见 输入/输出

- 重载
  - << 运算符, 9
  - >> 运算符, 9-10
  - 转换运算符, 581-582
  - 函数调用运算符, 585-587
  - 函数, 14-16, 135-138, 191-193
  - 针对 const, 155-158
  - 函数模板与, 357
  - 运算符, 141-146, 554
  - 下标运算符, 583-584

- 覆盖函数, 191-193

## P

- pairEvent() 方法, 323-325

- 并行素数计算器示例, 526-532

- 函数原型中的参数名, 14
  - 命令行参数, 处理, 198-204
  - 按引用传递, 148-152
  - 按值传递, 146-148
  - const 引用, 152-153, 372
  - 模板参数与函数参数, 356
  - 可变长度参数列表, 162-163

- 父子关系, 260-263
  - 组合设计模式, 264-272
  - 子项管理, 269-272
  - 查找子项, 267-268
  - 针对对话框, 291
  - 针对进程, 512-514
  - QLayout 类, 299-300
  - 针对线程, 524
  - 针对小部件, 284

- 解析事件处理程序, 463

- 解析 XML
  - 微软设计模式与, 491-498
  - QXml 类, 460-462
  - DOM (文档对象模型), 462, 466-476
  - SAX (XML 简单 API), 461, 462-466

- 传递参数
  - 按引用, 148-152
  - 按值, 146-148

- PATH 环境变量, 510, 674

- 模式匹配。参见 正则表达式; 验证

- 线程的性能影响, 522

- 电话号码识别示例 (正则表达式), 444-448

- Phonon 库, 498, 656-657

- phonon 模块 (Qt), 116

- 平台, 解释, 234

- 播放列表 (音乐播放器示例)
  - 当前播放列表, 657-658
  - 编辑播放列表, 661
  - 加载播放列表, 658-659
  - 排序, 筛选, 编辑, 661

- 插件, 库和, 488

- 指针和访问运算符, 553

- 指针容器, 206, 210-228
  - 复制, 211
  - 练习, 224-228
  - 库示例, 212-224

- 指针, 54-60, 623-624. 另参见 引用
  - 参数
  - 取地址运算符 (&), 54-57
  - 指针聚合, 309-311
  - 算术运算, 626-627, 629-630
  - 赋值运算, 629
  - 比较运算符, 630
  - const 关键字与, 61
  - 悬空指针 (*), 54-57
  - 解引用, 587-589
  - 动态存储分配, 57-59
  - 练习, 60
  - 函数指针, 368-371
  - 堆损坏, 620-623
  - 索引, 630-631
  - 间接运算, 630
  - 初始化, 629
  - 迭代器与, 124
  - 空指针, 59
  - qApp 指针, 单例设计模式与, 487-488
  - 引用参数与, 152
  - 删除, 367, 59
  - 智能指针, 429-431, 590-591
  - 故障排除, 618-620
  - 有效操作, 629-631
  - 虚析构函数, 635-638
  - volatile 关键字与, 62-63

- 多态类, 内联函数和, 678

- 多态类型, 636

- 多态性
  - 来自构造函数, 489-490
  - 派生, 177-183, 180-183
  - 指针容器与, 210-228
  - 虚析构函数与, 638-642

- POSIX (可移植操作系统接口 for UNIX), 698

- 后缀运算符, 48

- 前缀运算符, 48

- 预处理语句, 543-545

- 预处理器指令
  - #include, 7, 68-72
  - 查找头文件, 23-24
  - 库复用, 235
  - 常量与, 54
  - #define, 内联函数与, 159-162
  - 何时使用, 162

- 原始类型, 数组, 629

- printFraction() 函数, 68

- print 访问说明符, 72, 169

- 多重继承中的私有派生, 650-652

- 私有实现设计模式。参见 享元设计模式

- 进程控制, 506-522
  - 环境, 510-514
  - 执行, 320-322
  - Quit 类, 514-520

- 素数生成器
  - 计算器示例, 526-531

- 性能分析器, valgrind, 682-687

- 程序栈, 606

- 编程反模式, 255

- 编程语言, 设置环境变量, 512

- 项目文件
  - 清理, 668-669
  - 注释, 244
  - 编译, 17-23
  - 使用 qmake 创建, 238
  - 说明, 57

- 提升, 571-574

- 属性。参见 QVariant 类成员
  - 通过 QVariant 类转换, 386-389
  - 动态属性, 389-394
  - Q_PROPERTY 宏, 383-386

- protected 访问说明符, 72, 169

- 多重继承中的 protected 派生, 650-652

- public 访问说明符, 72

- public 派生, 171, 650-652

- 公共接口, 74

- 发布-订阅模式。参见 观察者设计模式

- 下拉菜单, 327

- 纯虚函数, 185

## Q

- Q_ARG 宏, 397

- Q_ASSERT 宏, 278

- Q_DECLARE_METATYPE 宏, 394

- Q_INVOKABLE 宏, 396, 485

- Q_OBJECT 宏, 274-275, 362

- Q_PROPERTY 宏, 383-386

- QAbstractItemDelegate 类, 402

- QAbstractItemModel 类, 401, 403, 414-424

- QAbstractItemView 类, 404

- QAction 类, 327-336, 414-424

- QActionGroup 类, 329-333

- QApp 指针。单例设计模式与, 487-488

- QApplication 类, 35, 46
  - exec() 循环, 272-273
  - 练习, 282
  - 单例, 482, 487-488

- QBoxLayout 类, 299

- QButtonGroup 类, 305

- QCache 类, 205

- QCalendarWidget 类, 434

- QChar 类, 43

- QClipboard 类, 341

- QColorDialog 类, 434

- QColumnView 类, 406




- QCOMPARE 宏, 278
- QCoreApplication 类, 46
- QDataStream 类, 249-254
- QDateEdit 类, 434
- qDebug() 函数, 30
- QDialog 类, 290-292, 309
- QDialogButtonBox 类, 294
- QDir 类, 127-129
- QDir::currentPath(), 127-129
- QDesktopWidget 类, 337-338
- QDom 类, 467
- QDoubleSpinBox 类, 434
- QDoubleValidator 类, 438
- QEvent 类, 273, 518
- QFile 类, 33, 499
- QFileInfo 类, 127-129
- QFileSystemModel 类, 404-405
- QFormLayout 类, 292, 306
- QGraphicsItem 类, 645
- QGraphicsObject 类, 645
- QGraphicsView 类, 645
- QGridLayout 类, 299
- QHash 类, 296
- QIcon 类, 308
- QImage 类, 298
- QInputDialog 类, 35, 276
- QIntValidator 类, 438
- QKeySequence 类, 316
- QLayout 类, 298-304
- QLibrary 类, 243
- QLineEdit 类, 434, 435
- QLinkedList 类, 205
- QList 类, 123, 204, 629
- QListView 类, 406
- QMainWindow 类, 326-327
  - 操作和菜单, 327-336
  - 应用程序状态, 339-341
  - 剪贴板和拖放, 341-343
  - 停靠窗口, 337-338
  - 练习, 334-336, 352-355
  - 初始化, 351-352
  - 菜单和工具栏, 351-352
  - 撤销功能, 343-351
- qmake 命令, 17-23, 666-669
  - 访问环境变量, 237
  - -v 命令行开关, 703
- QMap 类, 205, 365-368
- QMenu 类, 327-336
- QMenuBar 类, 327-336
- QMessageBox 类, 35
- QMetaObject 类, 378-380
- QMetaObject::newInstance() 方法, 483
- QMetaProperty 类, 380
- QMetaType 类, 394-396
- QMimeData 类, 341
- QModelIndex 类, 404
- QMultiMap 类, 205
- QMutex 类, 525
- QMutexLocker 类, 525
- qobject_cast() 函数, 380-382
- QObject 类, 211. 另请参阅 QMetaObject 类
  - 作为基类, 259-263
  - 子对象管理, 269-272
  - 组合设计模式与, 264-272
  - 练习, 282
  - findChildren() 函数, 267-268
  - 全局作用域与, 607-608
  - inherits() 函数, 382
  - QObject 生命周期, 277
  - 备忘录设计模式与, 491-498
  - 多重继承与, 274, 645
  - 属性系统, 383-386
  - Q_OBJECT 宏和 moc (元对象编译器), 274-275
  - 信号和槽, 275-277
  - 线程安全, 524-525
  - 值类型与, 263-264
- QObjectBrowser 类, 318
- QObjectList 类, 260
- QObjectReader 类, 495-496
- QConsole 类, 514-520
- QPaintDevice 类, 283
- QPainter 类, 323
- QPicture 类, 298
- QPixmap 类, 298
- QPointer 类, 59, 591
- QProcess 类, 499, 506-522
  - 环境, 510-514
  - 练习, 520-522
  - 队列, 514-520
- qrc 文件, 295, 512-520
- QRegExp 类, 440, 442
- QRegExpValidator 类, 449-451
- QRegisterMetaType() 函数, 394-396, 505
- QScopedPointer 类, 429
- QSemaphore 类, 525
- QSet 类, 205
- QSettings 类, 339-341, 421
- QSharedData 类, 372
- QSharedDataPointer 类, 372
- QSharedPointer 类, 429, 591
- QSize 类, 303
- QSizePolicy 类, 304
- qSort() 函数, 362-364
- QSortFilterProxyModel 类, 422
- QSpinBox 类, 37, 434
- QSplitter 类, 408
- QSqlDatabase 类, 499, 541-545
- QSqlQuery 类, 543-545
- QSqlTableModel 类, 548
- QStack 类, 205
- QStackedLayout 类, 299
- QStandardItemModel 类, 414-424
- QString 类, 25, 33, 55, 499, 681-682
- QStringList 类, 46, 204
  - ArgumentList 类与, 200-204
  - 迭代器与, 124-127
- QStyledItemDelegate 类, 410

Qt
  - C++/Qt, 开源平台, 698-704
  - 配置, 702
  - 容器, 204-206
  - 复制, 116-119
  - 练习, 120
  - 详解, 114
  - 从软件包安装, 701
  - 模型-视图框架, 402-413
    - 委托类, 409-413
    - 模型索引, 404
    - 多视图, 406-408
    - QFileSystemModel 类, 404-405
  - 命名约定, 114-116
  - 在线资源, 24-25
  - 样式指南, 114-116
  - XML 解析器, 460-462
    - DOM (文档对象模型), 462, 466-476
    - SAX (XML 简单 API), 461, 462-466
- Qt Designer 网络, 24
- Qt 目录
  - 资源管理器, 290-292
  - 表单布局, 292-294
  - 输入/输出, 35-37
- Qt 互联网邮件列表, 24
- Qt MultiMediaKit, 656-657
- Qt 在线文档, 24
- Qt SDK, 699
- Qt 源代码, 索引, 119-120

- Qt 部件画廊, 286
- QTableView 类, 406, 548
- QtCentre, 24
- QtConcurrent 命名空间, 522-536
  - 练习, 536-537
  - mapReduce() 算法, 533-536
  - 并行素数计算器示例, 526-532
  - 线程安全, 522-536
- QThreadPool 类, 524
- QTime 类, 434
- QTimeEdit 类, 319-322
- QToolBar 类, 329-333
- QTreeView 类, 406, 424
- QTreeWidget 类, 424
- QTreeWidgetItem 类, 424
- quanta, 460
- 正则表达式中的量词, 441
- 查询(面向数据库), 结果集和, 546-548
- 排队连接, 505
- QUndoCommand 类, 344-351
- QValidator 类, 438-440, 451-454
- QVariant 类, 263, 386-389
- QVector 类, 205
- QVERIFY 宏, 278
- QWaitCondition 类, 525
- QWidget 类, 591
- QWizard 类, 283-284, 499
- Qwt 库, 681
- QXmlContentHandler 类, 463, 464
- QXmlDefaultHandler 类, 464
- QXmlSimpleReader 类, 463
- QXmlStreamReader 类, 461, 476-479
- QXmlStreamWriter 类, 461, 476
- Qxt 库, 688

### R
- 竞争危害反模式, 254
- read() 函数, 508
- readLine() 函数, 508
- readyReadStandardOutput() 信号, 508
- 反复重新生成 Makefile, 24
- 可重入方法, 524
- 重构, 169
- 引用计数, 371-375
- 引用参数, 148-153, 372
- 引用返回, 154-155
- 引用变量, 60-61
- 反射
  - 反模式与, 256
  - 练习, 397
  - QMetaObject 类, 378-380
- register 关键字, 607
- 注册元类型, 394-396
- 正则表达式, 440-449
  - 练习, 443
  - 练习, 448-449, 454-455
  - 电话号码识别示例, 444-448
  - 语法, 440-442
  - 验证, 449-451
- reinterpret_cast 运算符, 578-579
- 重复造(正方形)轮子反模式, 255
- reject() 槽 (QDialog 类), 309
- 关系运算符, 553
- 关系
  - 练习, 132-133
  - 继承设计, 189-191
  - 在 UML 中, 76, 129-131
- 删除指针, 367
- 重新设置父对象, 261
- 避免重复代码, 169
- replace() 函数, 169
- 大小策略和大小提示, 303-304
- 间距, 伸展和支撑, 302-303
- 资源集合文件, 295
- 信息资源, 设计模式, 256-257
- GUI 开发中的资源, 295-298
- restoreState() 函数, 340
- 恢复应用程序状态, 339-341
- 结果集, 查询(面向数据库)和, 546-548
- 返回值, 154
  - 数组与, 627-628
  - 引用返回, 154-155
- 重用库, 236-238, 675. 另请参阅 代码容器; 库
- MVC (模型-视图-控制器) 框架中的角色, 401
- 行, 在数据库中插入/更新, 543-545
- RTTI (运行时类型识别), 380-382, 587-590
- 运行程序, 7
- 运行时绑定, 179
- 运行时
  - 调试, 678-687
    - 构建可调试目标, 678-679
    - 查找内存错误, 682-687
    - gdb 快速入门, 680-682
    - 内存泄漏, 621-623
  - 运行时类型识别 (RTTI), 380-382, 587-590

### S
- saveState() 函数, 340
- 保存
  - 应用程序状态, 339-341
  - 播放列表, 658-659
- SAX (XML 简单 API), 461, 462-466
- Schmidt, Douglas, 257
- 作用域. 另请参阅 访问说明符
  - 块作用域, 71, 73, 84-85, 598
  - 类作用域, 71, 602
  - 详解, 597-606
  - 文件作用域, 602-603
  - 函数作用域, 598-600
  - 全局作用域, 82, 603-604
  - 命名空间, 610-615
  - QObject 类与, 607-608
  - 命名空间作用域, 601-602
  - 作用域解析运算符, 553, 604-606
- 分段函数, 620
- 选择模型, 403
- 选择语句. 另请参阅 控制结构
- sender() 信号, 276
- 序列化器设计模式, 249-254
- setCentralWidget() 函数, 337
- setContent() 函数, 467
- setGeometry() 函数, 298
- setHtml() 函数, 341
- setImageData() 函数, 342
- setMimeData() 函数, 341
- setReadChannel() 函数, 508
- setText() 函数, 341
- setUrl() 函数, 342
- 信号
  - 自定义事件与, 318
  - 事件循环与, 273
  - 练习, 282
  - 详解, 275-277
  - 进程事件中, 507-509
  - 信号和槽, 507-509
- XML 简单 API (SAX), 461, 462-466
- 简单派生, 168-177
  - 客户端代码示例, 175-176
  - 练习, 177
  - 扩展函数, 174
  - 基类的成员初始化, 173-174
- 简单语句, 555
- 简单类型, 40-53
  - 算术运算, 46-50
  - 命令行参数, 44-46
  - 练习, 50-53
  - 初始化变量, 43-44
  - 修饰关键字, 40
  - 列表, 40-42
  - 对象大小与, 42-43
- 单例设计模式, 482, 487-488
- 单例, 482
- 布局的大小提示, 303-304
- 布局的大小策略, 303-304
- sizeof() 运算符, 42
- Slacker's DocBook, 459
- 槽
  - 自定义事件与, 318
  - 事件循环与, 273
  - 练习, 282
  - 详解, 275-277
  - invokeMethod() 函数, 396-397
  - 进程控制中, 508-509
- 智能指针, 59, 429-431, 590-591
- 软件设计反模式, 254
- 排序映射示例, 563-568
- 排序
  - 播放列表 (音乐播放器示例), 661
  - 表模型, 422-424
- 源代码模块, 术语定义, 236
- 源选择器 (音乐播放器示例), 659-660
- 布局中的间距, 302-303
- 正则表达式中的特殊字符, 441
- split() 函数, 124
- 分割器部件, 408
- SQL, 539-541
  - 数据库模型, 548-549
  - DDL 语句, 542-543
  - 所需驱动程序, 540
  - 预处理语句, 543-545
  - QSqlDatabase 类, 541-545
  - 查询和结果集, 546-548
  - SQLite, 540
  - sql 模块 (PyQt), 116
- 稳定版与测试版和不稳定版, 693
- 栈, QObject 类与, 277
- 标准输入/输出. 另请参阅 输入/输出
- 标准表模型, 抽象表模型与, 414-424
- 星形委托 (音乐播放器示例), 661
- start() 函数, 507
- startDetached() 函数, 507
- startElement() 函数, 498
- 语句
  - connect, 275
  - 控制结构. 另请参阅 控制结构
  - DDL 语句, 542-543
  - 术语定义, 555
  - emit, 275-276
  - 详解, 555-558
  - goto, 598-600
  - 迭代结构, 561-564
  - 预处理语句, 543-545
  - switch, 599-600, 636
- 静态绑定, 179
- static_cast 运算符, 575-577
- static 关键字, 81-86
  - 块作用域, 84-85
  - 数据成员, 82-84
  - 文件作用域, 602
  - 全局函数/变量, 86
  - 局部变量, 82, 386
  - 成员初始化, 85-86
  - QObject 类与, 277, 607-608
- 静态对象
  - 销毁, 488
  - 命名空间与, 614-615
- 静态存储区, 606
- 存储类, 606-610
  - const 全局变量, 607-609
  - 练习, 609-610
  - 全局作用域, 607-608
  - 列表, 606-607




- 策略设计模式, 560
- 流, 27-30. 另见 输入/输出
- 文件流, 30-35
- 全局流, 27-28
- QTextStream 类, 116-119
- 序列化设计模式, 249-254
- XML 流, 476-479
- 布局中的拉伸, 302-303
- string 类, 10, 25
- string 类, 39-40
- 字符串
- 反斜杠与字符串, 442
- 文件流与字符串, 30-35
- QStringList 类, 迭代器与字符串, 124-127
- 类型, 25
- 斯特劳斯特鲁普, 比雅尼, 4, 574
- struct 关键字, 67-68, 74
- 结构型设计模式, 249
- 支撑块, 302-303
- Qt 风格指南, 114-116
- 子类, 168
- 子类化 QValidator 类, 451-454
- 子菜单, 327
- 子对象, 98
- 下标运算符, 重载, 583-584
- 子类函数, 380
- switch 语句, 559-560, 599-600, 636
- Debian 系统中指向替代版本的符号链接, 697
- 符号, 导出, 677
- 符号链接, 127

- 模板, 泛型和, 355-362
- 类模板, 358-362
- 练习, 362
- 函数模板, 356-358
- 三元条件运算符, 16
- 测试用例, QTestLib 框架, 277-281
- 测试发行版与稳定版和不稳定版, 693
- 测试树模型, 427-429
- 多线程, 523-524
- 线程, 522-536
- 练习, 536-537
- 指南, 523
- mapReduce() 算法, 533-536
- 并行素数计算器示例, 526-532
- 性能影响, 522
- 线程安全, 524-525
- timeout() 信号, 319
- 定时器, 317-318, 319-322
- tool() 函数, 46
- 工具栏, 动作和, 329-333
- top 实用程序, 506, 609
- 顶层函数, 71, 387, 493-495
- tr() 函数, 351-352
- 转码, 351-352
- 遍历目录, 127-129
- 树模型, 424-429
- 使用 DOM 进行树遍历, 467-471
- 触发器
- 用于动作, 329-333
- 编辑触发器, 412
- 故障排除
- 崩溃, 680-682
- 指针, 618-620
- 补码表示, 568
- typeid() 运算符, 589-590
- 类型. 另见 关键字
- 可赋值类型, 206
- 类别, 355
- 容器, 565-567
- 练习, 40, 592-594
- 显式类型转换
- ANSI C++ typedefs, 574-580
- C 风格强制转换, 574, 579
- RTTI (运行时类型识别), 587-590
- 用于 GUI 开发, 285
- 隐式类型转换, 570-574

- 整型, 有符号 versus 无符号, 567-570
- 字面量, 37-39
- 元类型, 声明和注册, 394-396
- 多态类型, 636
- RTTI (运行时类型识别), 380-382, 587-590
- 简单类型, 40-53
- 算术运算, 46-50
- 转换运算符, 44-46
- 练习, 50-53
- 初始化变量, 43-44
- 修饰关键字, 40
- 列表, 40-42
- 对象大小和, 42-43
- 值类型与对象类型, 263-264

## U

- Ubuntu, 693
- Ui 类, 309
- Umbrella, 75, 689
- UML (统一建模语言), 75
- 关系, 76, 129-131
- 静态数据成员, 83
- UML 建模工具, 689-690
- 一元 & 运算符, 54-57
- 一元 * 运算符, 54-57
- 一元递减运算符 (--), 48
- 一元递增运算符 (++), 48
- 一元非运算符 (!), 49
- 撤销功能, 343-351
- 单向关系, 131
- 统一建模语言 (UML), 75
- 关系, 76, 129-131
- 静态数据成员, 83
- 统一建模语言工具, 689-690
- 单元测试
- QtTestLib 框架, 277-281
- 统一整型, 有符号 versus, 567-570
- 不稳定版与稳定版和测试版, 693
- update-alternatives 命令, 697
- 更新
- Makefiles, 275
- 数据库中的行, 543-545
- USER 环境变量, 511
- USERNAME 环境变量, 511
- using 关键字, 612

## V

- -v 命令行开关, 703
- valgrind 分析器, 682-687
- validate() 函数, 438
- 验证, 434
- 练习, 454-455
- 输入掩码, 435-438
- 正则表达式, 449-451
- 子类化 QValidator 类, 451-454
- 验证器, 438-440
- 值, 按值传递参数, 146-148
- 值容器, 206, 365-368
- 值类型, 对象类型 versus, 263-264
- 可变长参数列表, 162-163
- 变量
- 基本类型变量, 初始化, 43-44
- 声明, 8
- 定义, 595
- 全局变量, const 关键字和, 607-609
- 初始化, 8, 597
- 局部变量, static 关键字, 82, 386
- qmake 变量设置, 22
- 引用变量, 60-61
- 作用域. 另见 作用域
- 确定 qmake 版本, 703
- 在调试器中查看 QString, 681-682
- 视图, 285
- 练习, 431-433
- 模型和, 399-400
- MVC (模型-视图-控制器) 框架, 400-402
- Qt 模型-视图框架, 402-413
- 附加视图, 409-413
- 模型索引, 404
- 多视图, 406-408
- QFileSystemModel 类, 404-405
- 虚基类, 冲突解决与, 648-649
- 虚析构函数, 180, 638-642
- 虚函数, 调用, 635-638
- 虚继承, 冲突解决与, 647-648
- 虚拟键盘, 176, 177-180, 185
- 虚指针, 635-638
- 可见性, 可访问性 versus, 72
- void, 40
- volatile 关键字, 62-63, 525

## vtables

- 解释, 635-638
- 缺失引用, 677

## W

- -Wall 命令行选项, 6
- webkit 模块 (Qt), 116
- where 命令, 681
- while 循环, 561

## widgets. 另见 QWidget 类

- 按钮小部件, 284
- 容器小部件, 285
- 术语定义, 283
- 在 Designer 中, 286-289
- Designer 与小部件的集成, 306-313
  - 方法, 309-311
  - 表单设计, 307-309
  - Qt Creator 与小部件, 311-313
- 对话框, 285, 290-292
- 显示小部件, 85
- 停靠窗口, 337-338
- 事件和小部件, 314-322
  - 自定义事件 versus 信号和槽, 318
  - QTimer 类, 319-322
- 表单布局, 292-294
- 输入表单, 练习, 313-314
- 输入小部件, 285, 438-440
- 布局, 298-305
  - 练习, 304-305
  - 大小策略和大小提示, 303-304
  - 间距, 拉伸, 支撑块, 302-303
- 命名, 288
- paintEvent() 方法, 323-325
- QTreeWidget 和 QTreeWidgetItem 类, 424
- 分割器, 300-408
- 样式, 285, 400

## Wikibooks C++ 编程/代码/设计

- 模式网站, 257

## Win32 平台, C++/Qt 设置, 704-705

- 窗口, 术语定义, 284
- Windows MSVC. 另见 MSVC
- 包装器, 外观设计模式, 498-505
- write() 函数, 508
- Wt 框架, 248
- wxWidgets 框架, 248

## X-Z

- XHTML, 458
- XLObject, 277

## XML (可扩展标记语言)

- 编辑器, 460
- 解释, 457-460
- 导出到, 493-495
- HTML (超文本标记语言) 与, 457-458
- 备忘录设计模式和, 491-498
- Qt XML 解析器, 460-462
  - DOM (文档对象模型), 462, 466-476
  - SAX (XML 简单 API), 461, 462-466
- 流, 476-479

- xml 模块 (Qt), 116

- xmllint, 460

