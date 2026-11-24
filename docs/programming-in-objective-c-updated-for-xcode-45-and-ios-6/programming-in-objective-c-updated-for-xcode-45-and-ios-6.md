# Objective-C 编程（Xcode 4.5 和 iOS 6 更新版）









![](img/baa6a987bf81f56f303131b940ee64a8_0_0.png)










2008049771













❖
致 Roy 和 Vé，两位我深深怀念的人
❖

## 开发者文库

### 编程专业人士的必备参考资料

开发者文库系列图书旨在为在职程序员提供其日常工作中所使用的编程语言和技术的独特、高质量参考资料和教程。

开发者文库中的所有图书均由技术实践专家撰写，他们尤其擅长以对其他程序员有用的方式组织和呈现信息。

主要书目包括各自主题领域中一些最佳、最受赞誉的图书：

| 书名 | 作者 | ISBN |
|-------|--------|------|
| PHP & MySQL Web Development | Luke Welling & Laura Thomson | ISBN-13: 978-0-672-32916-6 |
| MySQL | Paul DuBois | ISBN-13: 978-0-672-32938-8 |
| Linux Kernel Development | Robert Love | ISBN-13: 978-0-672-32946-3 |
| Python Essential Reference | David Beazley | ISBN-13: 978-0-672-32862-6 |
| Programming in Objective-C | Stephen G. Kochan | ISBN-13: 978-0-321-56615-7 |
| PostgreSQL | Korry Douglas | ISBN-13: 978-0-672-33015-5 |

开发者文库图书在大多数零售和在线书店均有销售，也可通过 Safari Books Online (safari.informit.com) 订阅。

开发者文库
informit.com/devlibrary

## 关于作者

Stephen Kochan 是多本关于 C 语言的畅销书的作者和合著者，包括《C 程序设计》（Sams, 2004）、《ANSI C 程序设计》（Sams, 1994）和《C 编程专题》（Wiley, 1991），以及多本 Unix 图书，包括《探索 Unix 系统》（Sams, 1992）和《Unix Shell 编程》（Sams, 2003）。他自 1984 年第一台 Macintosh 面世起就在 Macintosh 计算机上编程，并作为 Apple Press Library 的一部分编写了《Macintosh C 编程》。2003 年，Kochan 编写了《Objective-C 程序设计》（Sams, 2003），随后又出版了另一本与 Mac 相关的书籍《AppleScript 入门》（Wiley, 2004）。

## 关于技术审稿人

Michael Trent 自 1997 年起便开始使用 Objective-C 编程——编写 Mac 程序的时间更早。他是 Steven Frank 的 www.cocoa-dev.com 网站的常客撰稿人，众多书籍和杂志文章的技术审稿人，偶尔也会参与 Mac OS X 开源项目。目前，他正在使用 Objective-C 和 Apple Computer 的 Cocoa 框架为 Mac OS X 开发专业视频应用程序。Michael 拥有威斯康星州贝洛伊特学院（Beloit College）的计算机科学学士学位和音乐学士学位。他与可爱的妻子 Angela 住在加利福尼亚州圣克拉拉。

## 我们希望听到您的声音！

作为本书的读者，您是我们最重要的批评家和评论员。我们重视您的意见，想知道我们做得好的地方、可以改进的地方、我们希望在哪些领域出版图书，以及您愿意分享的任何其他宝贵建议。

您可以直接给我发电子邮件或写信，告诉我您喜欢或不喜欢本书的哪些方面，以及我们可以做些什么来让我们的图书更出色。

请注意，我无法帮助您解决与本书主题相关的技术问题，而且由于我收到的邮件量很大，可能无法回复每一条信息。

写信时，请务必注明本书的书名和作者，以及您的姓名和电话或电子邮件地址。我会仔细审阅您的意见，并将其分享参与本书编写的作者和编辑。

- 电子邮件：feedback@developers-library.info
- 邮寄：Mark Tabul
- 副出版商
- Sams Publishing
- 800 East 96th Street
- 印第安纳波利斯，IN 46240，美国

## 读者服务

访问我们的网站并在 www.informit.com/title/9780321566157 注册本书，以便方便地获取本书可能提供的任何更新、下载内容或勘误表。

## 1 简介

Dennis Ritchie 在 AT&T 贝尔实验室率先开发了 C 编程语言，时间大约在 20 世纪 70 年代初。然而，直到 20 世纪 70 年代末，这种编程语言才开始获得广泛的普及和支持。这是因为，在那之前，C 编译器在贝尔实验室之外并不容易用于商业用途。最初，这种普及程度的增长也部分得益于 UNIX 操作系统（几乎完全用 C 编写）同等甚至更快的普及增长。

Brad J. Cox 在 20 世纪 80 年代初设计了 Objective-C 语言。该语言基于一种名为 SmallTalk-80 的语言。Objective-C 在 C 语言之上构建，意味着对 C 进行了扩展，以创建一种新的编程语言，该语言允许创建和操作对象。

NeXT Software 于 1988 年获得了 Objective-C 语言的许可，并开发了其库以及名为 NEXTSTEP 的开发环境。1992 年，Objective-C 支持被添加到自由软件基金会的 GNU 开发环境中。该软件属于公共领域，这意味着任何想要学习如何使用 Objective-C 编程的人都可以免费下载其工具。

1994 年，NeXT Computer 和 Sun Microsystems 发布了 NEXTSTEP 系统的标准化规范，称为 OPENSTEP。自由软件基金会对 OPENSTEP 的实现称为 GNUstep。一个包含 Linux 内核和 GNUstep 开发环境的 Linux 版本，名为 LinuxSTEP，命名再合适不过了。

1996 年 12 月 20 日，Apple Computer 宣布收购 NeXT Software，NEXTSTEP/OPENSTEP 环境成为 Apple 操作系统下一个主要版本 OS X 的基础。Apple 版本的这个开发环境称为 Cocoa。凭借对 Objective-C 语言的内置支持，并结合 Project Builder（或其后继产品 Xcode）和 Interface Builder 等开发工具，Apple 为 Mac OS X 上的应用程序开发创建了一个强大的开发环境。

2007 年，Apple 发布了 Objective-C 语言的更新版本，并将其标记为 Objective-C 2.0。本书第二版涵盖了该语言版本。

## 第 1 章 简介

2007 年 iPhone 发布时，开发者们纷纷要求为这款革命性设备开发应用程序。起初，Apple 不欢迎第三方应用程序开发。该公司安抚渴望成为 iPhone 开发者的人的方式是允许他们开发基于 Web 的应用程序。基于 Web 的应用程序在 iPhone 的内置 Safari 浏览器下运行，并要求用户连接到托管该应用程序的网站才能运行。开发者对基于 Web 的应用程序的众多固有局限性不满意，Apple 随后宣布开发者将能够为 iPhone 开发所谓的原生应用程序。

原生应用程序是指驻留在 iPhone 上并在 iPhone 操作系统下运行的应用程序，其运行方式与 iPhone 的内置应用程序（如“联系人”、“iPod”和“天气”）在设备上运行的方式相同。iPhone 的操作系统实际上是 Mac OS X 的一个版本，这意味着例如可以在 MacBook Pro 上开发和调试应用程序。事实上，Apple 很快提供了一个强大的软件开发工具包（SDK），允许快速进行 iPhone 应用程序开发和调试。iPhone 模拟器的可用性使开发者可以直接在其开发系统上调试应用程序，从而无需下载并在实际 iPhone 或 iPod Touch 设备上测试程序。

### 你将从本书中学到什么

当我考虑编写一本 Objective-C 教程时，我不得不做出一个根本性的决定。与其他 Objective-C 教材一样，我可以假设读者已经知道如何编写 C 程序来编写我的书。我也可以从使用丰富的例程库（例如 Foundation 和 Application Kit 框架）的角度来教授该语言。有些教材还采用教授如何使用开发工具（例如 Mac 的 Xcode 和 Interface Builder）的方法。

采用这种方法我有几个顾虑。首先，在学习 Objective-C 之前先学习整个 C 语言是错误的。C 是一种过程式语言，包含许多在 Objective-C 编程中不需要的特性，尤其是在初学者级别。事实上，诉诸其中一些特性违背了坚持良好面向对象编程方法论的原则。在学习面向对象语言之前先学习过程式语言的所有细节也不是个好主意。这会让程序员走上错误的方向，并为培养良好的面向对象编程风格提供错误的方向和思维方式。仅仅因为 Objective-C 是 C 语言的扩展，并不意味着你必须先学习 C。

因此，我决定既不先教授 C，也不假设读者有该语言的先验知识。相反，我决定采用一种非传统的方法：从面向对象编程的角度，将 Objective-C 和底层的 C 语言作为一种单一的集成语言来教授。本书的目的正如其名称所示：教你如何使用 Objective-C 2.0 进行编程。本书不承诺详细教授如何使用可用于输入和调试程序的开发工具，也不提供



关于使用 Cocoa 开发交互式图形应用程序的深入说明。你可以在其他地方更详细地学习所有这些材料，在学习如何用 Objective-C 编写程序之后。事实上，当你对如何用 Objective-C 编程有了坚实的基础后，掌握这些材料会容易得多。本书不假设你有多少（如果有的话）之前的编程经验。事实上，如果你是初学者程序员，你应该能够将 Objective-C 作为你的第一门编程语言来学习。

本书通过示例来教授 Objective-C。在介绍语言的每个新特性时，我通常会提供一个小的完整程序示例来说明该特性。正如一图胜千言，精心选择的程序示例同样如此。强烈建议你运行每个程序（所有程序均可在线获取），并将在你系统上获得的结果与文中所示的结果进行比较。通过这样做，你不仅会学习语言及其语法，还会熟悉编译和运行 Objective-C 程序的过程。

### 本书的组织方式

本书分为三个逻辑部分。第一部分，“Objective-C 2.0 语言”，教授语言的基础知识。第二部分，“Foundation 框架”，教授如何使用构成 Foundation 框架的丰富预定义类集合。第三部分，“Cocoa 编程和 iPhone SDK”，让你了解 Cocoa 的 Application Kit 框架，然后引导你使用 UIKit 框架开发简单的 iPhone 应用程序的过程，并使用 Xcode 和 Interface Builder 开发和调试代码。

框架是一组逻辑上分组在一起的类和例程，以使程序开发更加容易。Objective-C 编程的大部分力量都依赖于可用的广泛框架。

第 2 章，“用 Objective-C 编程”，首先教你如何编写第一个 Objective-C 程序。

由于本书不是关于 Cocoa 编程的书，图形用户界面（GUI）没有被广泛教授，直到第三部分才被简要提及。因此，需要一种方法将输入传入程序并产生输出。本文中的大多数示例从键盘获取输入，并在窗口中产生输出：如果你从命令行使用 gcc，则是终端窗口；如果你使用 Xcode，则是控制台窗口。

第 3 章，“类、对象和方法”，介绍面向对象编程的基础知识。本章介绍了一些术语，但保持在最低限度。我也介绍了定义类的机制以及向实例或对象发送消息的方式。教师和经验丰富的 Objective-C 程序员会注意到，我使用静态类型来声明对象。我认为这是学生入门的最佳方式，因为编译器可以捕获更多错误，使程序更具自我文档性，并鼓励新程序员在已知数据类型时显式声明数据类型。因此，id 类型及其强大功能的概念直到第 9 章，“多态性、动态类型和动态绑定”，才得到充分探讨。

## 4 第 1 章 简介

第 4 章，“数据类型和表达式”，描述了基本的 Objective-C 数据类型以及如何在程序中使用它们。
第 5 章，“程序循环”，介绍了可在程序中使用的三个循环语句：for、while 和 do。
做出决策是任何计算机编程语言的基础。第 6 章，“做出决策”，详细介绍了 Objective-C 的 if 和 switch 语句。
第 7 章，“关于类的更多内容”，更深入地探讨了使用类和对象。这里讨论了方法、方法的多个参数以及局部变量的详细信息。
第 8 章，“继承”，介绍了继承的关键概念。此功能使程序开发更加容易，因为你可以利用从父类继承的内容。继承和子类的概念使修改和扩展现有类定义变得容易。
第 9 章讨论了 Objective-C 语言的三个基本特征：多态性、动态类型和动态绑定是此处涵盖的关键概念。
第 10–15 章完成了对 Objective-C 语言的讨论，涵盖对象初始化、协议、类别、预处理器以及一些底层 C 特性等问题，包括函数、数组、结构体和指针。在首次开发面向对象应用程序时，这些底层特性通常是不必要的（而且通常最好避免使用）。建议你第一次阅读文本时浏览第 13 章，“底层 C 特性”，并在需要了解语言特定特性时再返回阅读。
第二部分从第 14 章，“Foundation 框架简介”开始，该章介绍了 Foundation 框架以及如何访问其文档。
第 15–19 章涵盖 Foundation 框架的重要特性。这些包括数字和字符串对象、集合、文件系统、内存管理以及复制和归档对象的过程。
当你完成第二部分时，你将能够使用 Foundation 框架开发相当复杂的 Objective-C 程序。
第三部分从第 20 章，“Cocoa 简介”开始。在这里，你将快速了解 Application Kit，它提供了在 Mac 上开发复杂图形应用程序所需的类。
第 21 章，“编写 iPhone 应用程序”，介绍了 iPhone SDK 和 UIKit 框架。本章说明了编写简单 iPhone（或 iTouch）应用程序的逐步方法，接着是一个计算器应用程序，它使你能够使用 iPhone 对分数进行简单的算术计算。
由于面向对象术语涉及大量术语，附录 A，“术语表”，提供了一些常用术语的定义。
附录 B，“Objective-C 语言摘要”，提供了 Objective-C 语言的摘要，供你快速参考。
附录 C，“通讯录源代码”，提供了本文第二部分中大量开发和使用的两个类的源代码清单。这些类定义了地址卡和通讯录类。方法使你能够执行简单的操作，例如从通讯录中添加和删除地址卡、查找某人、列出通讯录的内容等等。

学习如何编写 Objective-C 程序后，你可以向几个方向发展。你可能想了解更多关于底层 C 编程语言的知识——或者你可能想开始编写在 Mac OS X 上运行的 Cocoa 程序，或开发更复杂的 iPhone 应用程序。无论如何，附录 D，“资源”，将指引你走向正确的方向。

## 致谢

我要感谢几位人士在准备本文第一版时提供的帮助。首先，我想感谢 Tony Iannino 和 Steven Levy 审阅手稿。我也感谢 Mike Gaines 提供他的意见。

我也想感谢我的技术编辑，Jack Purdum（第一版）和 Mike Trent。我很幸运 Mike 审阅了本文的两个版本。他提供了我写过的任何书籍中最彻底的审阅。他不仅指出了不足之处，还慷慨地提供了他的建议。由于 Mike 在第一版中的评论，我改变了教授内存管理的方法，并努力确保本书中的每个程序示例都是“无泄漏”的。Mike 还为我的 iPhone 编程章节提供了宝贵的意见。

在第一版中，Catherine Babin 提供了封面照片，并为我提供了许多精美的图片供选择。来自朋友的封面艺术使本书更加特别。

我非常感谢 Pearson 的 Mark Tiber 忍受了所有延误，并足够友善地围绕我的日程安排工作，并在编写第二版期间容忍我一贯错过截止日期。来自 Pearson，我还想感谢我的开发编辑 Michael Thurston、我的复制编辑 Krista Hansing 和我的项目编辑 Mandie Frank，她们专业地管理了冲刺终点线的疯狂过程。

一如既往，我的孩子们在整个夏天（然后是秋天！）编写本书期间表现出了惊人的成熟和耐心。Gregory、Linda 和 Julia，我爱你们！

Stephen G. Kochan

2008 年 10 月





# 第一部分
# Objective-C 2.0 语言

- 1 简介
- 2 Objective-C 编程
- 3 类、对象和方法
- 4 数据类型和表达式
- 5 程序循环
- 6 做决策
- 7 类的更多内容
- 8 继承
- 9 多态、动态类型和动态绑定
- 10 变量和数据类型的更多内容
- 11 类别和协议
- 12 预处理器
- 13 底层 C 语言特性

## Objective-C 编程

在本章中，我们直接进入主题，向你展示如何编写第一个 Objective-C 程序。你暂时不会使用对象；那是下一章的主题。我们希望你理解输入程序以及编译和运行程序所涉及的步骤。我们特别关注 Windows 和 Macintosh 计算机上的这一过程。

首先，让我们选择一个相当简单的示例：一个在屏幕上显示短语“Programming is fun！”的程序。废话不多说，程序 2.1 展示了一个完成此任务的 Objective-C 程序：

```
// First program example
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSLog (@"Programming is fun!");
    [pool drain];
    return 0;
}
```

### 编译和运行程序

在详细解释此程序之前，我们需要介绍编译和运行程序所涉及的步骤。你可以使用 Xcode 来编译和运行程序，也可以在终端窗口中使用 GNU Objective-C 编译器。让我们使用这两种方法逐一介绍步骤。然后你可以决定在本书剩余部分中如何处理你的程序。

**注意**
这些工具应预装在所有随 OS X 附带的 Mac 上。如果你单独安装了 OS X，请确保也安装开发者工具。

### 使用 Xcode

Xcode 是一个功能复杂的应用程序，使你能够轻松输入、编译、调试和执行程序。如果你打算在 Mac 上进行严肃的应用程序开发，学习如何使用这个强大工具是值得的。我们在这里只是让你入门。稍后我们将回到 Xcode，带你了解使用它开发图形应用程序的步骤。

首先，Xcode 位于开发者文件夹内名为 applications 的子文件夹中。图 2.1 显示了它的图标。

启动 Xcode。在“文件”菜单下，选择“新建项目”（参见图 2.2）。

![](img/baa6a987bf81f56f303131b940ee64a8_20_0.png)

图 2.1 Xcode 图标

将出现一个窗口，如图 2.3 所示。

![](img/baa6a987bf81f56f303131b940ee64a8_20_1.png)

图 2.2 启动新项目

![](img/baa6a987bf81f56f303131b940ee64a8_21_0.png)

图 2.3 启动新项目：选择应用程序类型

向下滚动左侧窗格，直到找到 Command Line Utility。在右上角窗格中，选中 Foundation Tool。你的窗口现在应如图 2.4 所示。

![](img/baa6a987bf81f56f303131b940ee64a8_21_1.png)

图 2.4 启动新项目：创建 Foundation 工具

单击 Choose。这将打开一个新窗口，如图 2.5 所示。

![](img/baa6a987bf81f56f303131b940ee64a8_22_0.png)

图 2.5 Xcode 文件列表窗口

我们将第一个程序命名为 prog1，因此在“另存为”字段中输入该名称。你可能希望创建一个单独的文件夹来存储所有项目。在我的系统中，我将本书的项目保存在名为 objc Progs 的文件夹中。

单击 Save 按钮以创建新项目。这将为你提供一个项目窗口，如图 2.6 所示。请注意，如果你之前使用过 Xcode 或更改了任何选项，你的窗口可能显示不同。

现在是时候输入你的第一个程序了。在右上角窗格中选择文件 prog1.m。你的 Xcode 窗口现在应如图 2.7 所示。

Objective-C 源文件使用 .m 作为文件名的最后两个字符（即其扩展名）。表 2.1 列出了其他常用的文件扩展名。

表 2.1 常见文件扩展名

| 扩展名 | 含义 |
| :--- | :--- |
| .c | C 语言源文件 |
| .cc, .cpp | C++ 语言源文件 |
| .h | 头文件 |
| .m | Objective-C 源文件 |
| .mm | Objective-C++ 源文件 |
| .pl | Perl 源文件 |
| .o | 目标（已编译）文件 |

![](img/baa6a987bf81f56f303131b940ee64a8_23_0.png)

图 2.6 Xcode prog1 项目窗口

![](img/baa6a987bf81f56f303131b940ee64a8_23_1.png)

图 2.7 文件 prog1.m 和编辑窗口

返回到你的 Xcode 项目窗口，窗口右下角显示名为 prog1.m 的文件，并包含以下行：

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    // insert code here...
    NSLog (@"Hello, World!");
    [pool drain];

    return 0;
}
```

**注意**
如果你看不到文件内容显示，可能需要单击并向上拖动右下角窗格以显示编辑窗口。同样，如果你之前使用过 Xcode，也可能出现这种情况。

你可以在这个窗口中编辑文件。Xcode 已为你创建了一个模板文件。

对编辑窗口中显示的程序进行更改，使其与程序 2.1 匹配。你在 prog1.m 开头添加的以两个斜杠字符（//）开头的行称为注释；我们稍后将详细讨论注释。

你在编辑窗口中的程序现在应如下所示：

```
// First program example

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"Programming is fun!");

    [pool drain];

    return 0;
}
```

不要担心屏幕上显示的文本的所有颜色。Xcode 使用不同颜色来表示值、保留字等。

现在是时候编译和运行你的第一个程序了——在 Xcode 术语中，这称为构建和运行。不过，你首先需要保存程序，方法是从“文件”菜单中选择“保存”。如果你在先保存文件的情况下尝试编译和运行程序，Xcode 会询问你是否要保存它。

在“构建”菜单下，你可以选择“构建”或“构建并运行”。选择后者，因为如果构建没有错误，它会自动运行程序。你也可以单击工具栏中出现的“构建并运行”图标。

> **注意**
> “构建并运行”意味着“构建，然后执行我上次要求你做的事情”，这可能是运行、调试、使用 Shark 或 Instruments 运行等。第一次在项目中使用此功能时，“构建并运行”意味着构建并运行程序，因此使用此选项应该没问题。但是，请注意“Build and Go”和“Build and Run”之间的区别。

如果你的程序中有错误，你会在此步骤中看到列出的错误消息。在这种情况下，返回，修复错误，并重复该过程。在程序中删除所有错误后，将出现一个名为 prog1 – 调试器控制台的新窗口。此窗口包含你的程序的输出，并且应类似于图 2.8。如果此窗口没有自动出现，请转到主菜单栏，从“运行”菜单中选择“控制台”。我们稍后将讨论控制台窗口的实际内容。

![](img/baa6a987bf81f56f303131b940ee64a8_25_0.png)

图 2.8 Xcode 调试器控制台窗口

你现在已完成使用 Xcode 编译和运行第一个程序的过程部分（耶！）。以下总结了使用 Xcode 创建新程序所涉及的步骤：

- 1. 启动 Xcode 应用程序。
- 2. 如果这是一个新项目，请选择“文件”，然后选择“新建项目”。
- 3. 对于应用程序类型，请选择 Command Line Utility，Foundation Tool，然后单击 Choose。





- 4. 为你的项目选择一个名称，并可选择一个目录来存储你的项目文件。单击 Save。

- 5. 在右上角窗格中，你将看到文件 prog1.m（或你为项目指定的任何名称，后跟 .m）。突出显示该文件。将你的程序键入该窗格下方直接出现的编辑窗口中。

- 6. 通过选择 File，Save 来保存你输入的更改。

- 7. 通过选择 Build，Build and Run，或单击 Build and Go 按钮来构建并运行你的应用程序。

- 8. 如果你遇到任何编译器错误，或者输出不是你预期的那样，对程序进行更改并重复步骤 6 和 7。

## 使用终端

有些人可能希望避免学习 Xcode 来开始使用 Objective-C 编程。如果你习惯使用 UNIX shell 和命令行工具，你可能希望使用 Terminal 应用程序来编辑、编译和运行你的程序。这里我们将探讨如何做到这一点。

第一步是在 Mac 上启动 Terminal 应用程序。Terminal 应用程序位于应用程序文件夹中，存放在 Utilities 下。图 2.9 显示了它的图标。启动 Terminal 应用程序。你将看到一个类似于图 2.10 的窗口。

![](img/baa6a987bf81f56f303131b940ee64a8_26_0.png)

图 2.9 Terminal 程序图标

在每一行的 $（或 s，具体取决于你的 Terminal 应用程序配置）之后输入命令。如果你熟悉使用 UNIX，你会发现这很简单。

首先，你需要将程序 2.1 中的行输入到一个文件中。你可以先创建一个目录来存储你的程序示例。然后你必须运行一个文本编辑器，例如 vi 或 emacs，来输入你的程序：

```
sh-2.05a$ mkdir Progs        Create a directory to store programs in
sh-2.05a$ cd Progs           Change to the new directory
sh-2.05a$ vi prog1.m         Start up a text editor to enter program
..
```

![](img/baa6a987bf81f56f303131b940ee64a8_27_0.png)

图 2.10 Terminal 窗口

> 注意
> 在前面的示例以及本文其余部分中，你（用户）输入的命令以粗体表示。

对于 Objective-C 文件，你可以选择任何想要的名称；只需确保最后两个字符是 .m。这向编译器指示你有一个 Objective-C 程序。

在将程序输入到文件后，你可以使用名为 gcc 的 GNU Objective-C 编译器来编译和链接你的程序。这是 gcc 命令的一般格式：

```
gcc -framework Foundation files -o progname
```

此选项表示使用有关 Foundation 框架的信息：

```
-framework Foundation
```

只需记住在命令行中使用此选项。files 是要编译的文件列表。在我们的示例中，我们只有一个这样的文件，我们将其命名为 prog1.m。progname 是如果程序在没有任何错误的情况下编译，将包含可执行文件的文件的名称。

我们将程序命名为 prog1；那么，以下是编译你的第一个 Objective-C 程序的命令行：

```
$ gcc -framework Foundation prog1.m -o prog1 Compile prog1.m & call it prog1
$
```

如果命令提示符返回且没有任何消息，则表示程序中未发现错误。现在你可以在命令提示符下输入 prog1 来随后执行该程序：

```
$ prog1 Execute prog1
```

## 第 2 章 在 Objective-C 中编程

```
sh: prog1: command not found
$
```

除非你以前使用过 Terminal，否则你可能会得到这个结果。UNIX shell（运行你的程序的应用程序）不知道 `prog1` 位于何处（我们在这里不深入讨论所有细节），因此你有两个选择：一种是在程序名称前加上字符 `./`，以便 shell 知道在当前目录中查找要执行的程序。另一种是将存储程序的目录（或者简单地说是当前目录）添加到 shell 的 `PATH` 变量中。这里我们采用第一种方法：

```
$ ./prog1
2008-06-08 18:40:44.210 prog1[7195:10b] Programming is fun!
$
```

你应该注意，从终端编写和调试 Objective-C 程序是一种有效的方法。然而，这不是一个好的长期策略。如果你想构建 Mac OS X 或 iPhone 应用程序，除了可执行文件之外，还需要将其“打包”到应用程序包中。从 Terminal 应用程序中做到这一点并不容易，这是 Xcode 的专长之一。因此，我建议你开始学习使用 Xcode 来开发你的程序。这样做有一个学习曲线，但最终付出的努力将是非常值得的。

### 你的第一个程序说明

既然你已经熟悉了编译和运行 Objective-C 程序所涉及的步骤，让我们更仔细地看看这个第一个程序。它如下：

```
// First program example

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"Programming is fun!");
    [pool drain];

    return 0;
}
```

在 Objective-C 中，小写字母和大写字母是不同的。此外，Objective-C 不在乎你在行上的哪个位置开始输入——你可以在行上的任何位置开始输入你的语句。你可以利用这一点来开发更易于阅读的程序。

程序的第一行介绍了注释的概念：

```
// First program example
```

注释语句用于在程序中记录程序并增强其可读性。注释告诉程序的读者——无论是程序员还是负责维护程序的其他人——程序员在编写特定程序或特定语句序列时心中所想。

你可以用两种方式将注释插入到 Objective-C 程序中。一种是使用两个连续的斜杠字符（//）。编译器会忽略这些斜杠后面的任何字符，直到行尾。

你也可以使用字符 /* 和 * 来启动注释。这标记了注释的开始。这类注释必须终止。要结束注释，你使用字符 * 和 /，同样中间不带任何嵌入空格。开头 /* 和结尾 */ 之间包含的所有字符都被视为注释语句的一部分，并被 Objective-C 编译器忽略。当注释跨越多行代码时，通常使用这种形式的注释，如下所示：

```
/*
 This file implements a class called Fraction, which
 represents fractional numbers. Methods allow manipulation of
 fractions, such as addition, subtraction, etc.

 For more information, consult the document:
 /usr/docs/classes/fractions.pdf
 */
```

你使用哪种注释风格完全取决于你。只需注意，你不能嵌套 /* 风格的注释。

养成在编写或输入程序到计算机时插入注释语句的习惯，有三个很好的理由。第一，在特定程序逻辑仍然记忆犹新时记录程序，远比在程序完成后回头重新思考逻辑要容易得多。第二，在如此早期的阶段向程序中插入注释，你可以在调试阶段受益于注释，此时程序逻辑错误被隔离和调试。注释不仅可以帮助你（和其他人）阅读程序，还可以帮助指出逻辑错误的来源。最后，我还没有发现一个真正喜欢记录程序的程序员。事实上，在调试完程序后，你可能不愿意回头给程序插入注释。在开发程序时插入注释，使这项有时枯燥的任务变得容易处理一些。

程序 2.1 的下一行告诉编译器查找并处理名为 Foundation.h 的文件。

```
#import <Foundation/Foundation.h>
```

这是一个系统文件——也就是说，不是你创建的文件。#import 表示将该文件中的信息导入或包含到程序中，就好像文件的内容在该点被输入到程序中一样。你导入了文件 Foundation.h，因为它包含有关程序后面将使用的其他类和函数的信息。




## 第 2 章 Objective-C 编程

在程序 2.1 中，这一行指定程序的名称为 main：

```
int main (int argc, const char * argv[])
```

main 是一个特殊名称，精确指示程序开始执行的位置。位于 main 之前的保留字 int 指定 main 返回的值的类型，即整数（稍后详述）。我们暂时忽略圆括号之间的内容；这些与命令行参数有关，这是我们在第 13 章“理解 C 语言特性”中讨论的主题。

现在您已向系统标识了 main，准备好精确指定此例程要执行的操作。这是通过将例程的所有程序语句括在一对花括号内来完成的。在最简单的情况下，语句只是以分号结尾的表达式。系统将花括号之间包含的所有程序语句视为 main 例程的一部分。程序 2.1 有四条语句。

程序 2.1 中的第一条语句读作

```
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
```

它在内存中为自动释放池预留空间。我们在第 17 章“内存管理”中详细讨论此内容。Xcode 会自动将此行作为模板的一部分放入您的程序中，因此暂时留在那里即可。

下一条语句指定将调用名为 NSLog 的例程。要传递或交给 NSLog 例程的参数（或称实参）是以下字符串：

```
@"Programming is fun!"
```

这里，@ 符号紧跟在一对双引号括起来的字符串之前。统称为常量 NSString 对象。

> 注意 如果您有 C 语言编程经验，可能会对开头的 @ 字符感到困惑。没有这个开头的 @ 字符，您编写的是常量 C 风格字符串；有了它，您编写的是 NSString 字符串对象。

NSLog 例程是 Objective-C 库中的一个函数，它只是显示或记录其参数（或多个参数），您很快就会看到。不过，在此之前，它会显示例程执行的日期和时间、程序名称以及我们在此不作描述的一些其他数字。在本书余下部分，我们不再显示 NSLog 在您的输出之前插入的这段文本。

在 Objective-C 中，必须用分号 (;) 终止所有程序语句。这就是为什么分号紧跟在 NSLog 调用的右括号之后。

在退出程序之前，您应该使用类似以下的行来释放与之关联的已分配内存对象：

[pool drain];

同样，Xcode 会自动将此行插入您的程序中。同样，我们将对其作用的详细解释推迟到以后。

main 中的最后一条程序语句如下：

return 0;

它表示终止 main 的执行并返回状态值 0。按照惯例，0 表示程序正常结束。任何非零值通常表示发生了某些问题——例如，程序可能找不到它需要的文件。

如果您使用 Xcode 并回头查看调试控制台窗口（请参见图 2.8），您会记得在 NSLog 的输出行之后显示了以下内容：

调试器已退出，状态为 0。

现在您应该理解该消息的含义了。

既然我们已经讨论完了您的第一个程序，让我们修改它，使其还显示短语“And programming in Objective-C is even more fun!”。您可以通过简单地再添加一次 NSLog 调用来实现，如程序 2.2 所示。请记住，每条 Objective-C 程序语句都必须以分号结尾。

### 程序 2.2

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"Programming is fun!");
    NSLog (@"Programming in Objective-C is even more fun!");

    [pool drain];
    return 0;
}
```

如果您输入程序 2.2 然后编译并执行它，可以期望以下输出（同样，不显示 NSLog 通常在输出前添加的文本）：

### 程序 2.2 输出

```
Programming is fun
Programming in Objective-C is even more fun!
```

从下一个程序示例中您会看到，您不需要为每行输出单独调用一次 NSLog 例程。反斜杠 (`\`) 和字母 n 统称为特殊的两字符序列。反斜杠 (`\`) 和字母 n 统称为换行符。换行符告诉系统做其名称所暗示的准确操作：换行。换行符之后要打印的任何字符随后会出现在显示器的下一行。事实上，换行符在概念上与打字机上的回车键非常相似（还记得那些吗？）。

研究程序 2.3 中列出的程序，并在查看输出之前尝试预测结果（请勿作弊）。

### 程序 2.3

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"Testing...\n...1...\n...2...\n...3");
    [pool drain];

    return 0;
}
```

### 程序 2.3 输出

```
Testing...
...1
...2
...3
```

### 显示变量的值

NSLog 不仅可以显示简单的短语，还可以显示变量的值和计算结果。程序 2.4 使用 NSLog 例程显示两个数字 50 和 25 相加的结果。

### 程序 2.4

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int sum;

    sum = 50 + 25;

    NSLog (@"The sum of 50 and 25 is %i", sum);
    [pool drain];

    return 0;
}
```

### 程序 2.4 输出

50 和 25 的和是 75

在自动释放池设置好后，main 内的第一条程序语句将变量 sum 定义为整数类型。您必须在使用程序变量之前先定义所有程序变量。变量的定义向 Objective-C 编译器说明程序应如何使用它。编译器需要这些信息来生成正确的指令，以将值存入变量并从变量中取出值。定义为 int 类型的变量只能用于存储整数值——即没有小数位的值。整数值的示例包括 3、-5、-20 和 0。带有小数位的数字，例如 2.14、2.455 和 27.0，称为浮点数，是实数。

整数变量 sum 存储两个整数 50 和 25 相加的结果。我们在该变量定义后故意留空一行，以便在视觉上将例程的变量声明与程序语句分开；这纯粹是一种风格问题。有时在程序中添加一个空行可以使程序更易读。

该程序语句与大多数其他编程语言中的读法相同：

sum = 50 + 25;

数字 50（由加号指示）被加到数字 25，结果（由赋值运算符即等号指示）存储在变量 sum 中。

程序 2.4 中的 NSLog 调用现在在括号内有两个参数。这些参数由逗号分隔。传递给 NSLog 例程的第一个参数始终是要显示的字符串。但是，在显示字符串的同时，您通常还希望显示某些程序变量的值。在此示例中，您希望在显示这些字符后显示变量 sum 的值。

50 和 25 的和是

第一个参数内的百分号是 NSLog 函数识别的特殊字符。百分号后紧跟的字符指定在该点要显示的值的类型。在前一个程序中，NSLog 例程将字母 i 识别为表示要显示整数值。

每当 NSLog 例程在字符串中找到 %i 字符时，它会自动显示传递给该例程的下一个参数的值。因为 sum 是传递给 NSLog 的下一个参数，所以其值会自动显示在“50 和 25 的和是”之后。

现在尝试预测程序 2.5 的输出。

### 程序 2.5

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int value1, value2, sum;

    value1 = 50;
    value2 = 25;
    sum = value1 + value2;

    NSLog (@"The sum of %i and %i is %i", value1, value2, sum);

    [pool drain];
    return 0;
}
```

### 程序 2.5 输出

50 和 25 的和是 75

main 内的第二条程序语句定义了三个名为 value1、value2 和 sum 的变量，均为 int 类型。该语句也可以等价地用三条独立语句表示，如下所示：

```
int value1;
int value2;
int sum;
```

定义这三个变量后，程序将值 50 赋给变量 value1，然后将值 25 赋给 value2。然后计算这两个变量的和，并将结果赋给变量 sum。




对 `NSLog` 例程的调用现在包含四个参数。再次说明，第一个参数通常称为 *格式字符串*，它向系统描述了其余参数应如何显示。*值1* 的值将紧跟在短语“The sum of.”之后显示。同样，*值2* 和 *总和* 的值将打印在格式字符串中下两个 %i 字符出现的位置。

## 摘要

阅读完关于在 Objective-C 中开发程序的这篇入门章节后，你应该对编写 Objective-C 程序所涉及的内容有了良好的了解——并且你应该能够独立开发一个小程序。在下一章中，你将开始探讨这种强大而灵活的编程语言的一些复杂之处。但首先，尝试一下接下来的练习，以确保你理解本章介绍的概念。

## 练习

- 1. 输入并运行本章介绍的五个程序。将每个程序产生的输出与每个程序后呈现的输出进行比较。

- 2. 编写一个显示以下文本的程序：
  在 Objective-C 中，小写字母有区别。
  main 是程序执行开始的地方。
  开括号和闭括号括住例程中的程序语句。
  所有程序语句都必须以分号结束。

- 3. 你预期以下程序会产生什么输出？

```
#import <Foundation/Foundation.h>

int main (int argc, const char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int i;

    i = 1;
    NSLog (@"Testing ...");
    NSLog (@"%i", i);
    NSLog (@"%i + %i", i + 1);
    NSLog (@"%i", i + 2);

    [pool drain];
    return 0;
}
```

## 第 2 章 在 Objective-C 中编程

4. 编写一个程序，从 87 中减去值 15 并显示结果，以及一条适当的消息。

5. 找出以下程序中的语法错误。然后输入并运行修正后的程序，以确保你已找出所有错误：

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int sum;
    /* COMPUTE RESULT */
    sum = 25 + 37 - 19
    // DISPLAY RESULTS
    NSLog (@"The answer is %i" sum);

    [pool drain];
    return 0;
}
```

6. 你预期以下程序会产生什么输出？

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int answer, result;

    answer = 100;
    result = answer - 10;

    NSLog (@"The result is %i\n", result + 5);

    [pool drain];
    return 0;
}
```

## 类、对象和方法

在本章中，你将了解面向对象编程的一些关键概念，并开始在 Objective-C 中使用类。你需要学习一些术语，但我们会保持比较非正式。我们这里也只介绍一些基本术语，因为你很容易感到不知所措。有关这些术语的更精确定义，请参阅本书末尾的附录 A，“术语表”。

### 到底什么是对象？

对象是一个事物。将面向对象编程视为一个事物以及你想对该事物做的某件事。这与 C 等编程语言（称为过程式编程语言）形成对比。在 C 中，你通常先考虑想做什么，然后再担心对象，这几乎与面向对象编程相反。

考虑日常生活中的一个例子。假设你拥有一辆汽车，它显然是一个对象，而且是你拥有的。你不是拥有任意一辆汽车；你拥有一辆特定的汽车，它是在工厂制造的，也许在底特律，也许在日本，或者也许在其他地方。你的汽车有一个车辆识别号码（VIN），它唯一地标识该汽车。

在面向对象术语中，你的汽车是汽车的一个实例。继续使用术语，car 是创建此实例的类的名称。因此，每次制造一辆新汽车时，就会从汽车类中创建一个新实例，每个汽车实例都被称为对象。

你的汽车可能是银色的，有黑色内饰，是敞篷车或硬顶车，等等。此外，你会对汽车执行某些操作。例如，你开你的车，给它加油，（希望）洗车，送去保养，等等。表 3.1 描述了这一点。

| 对象 | 你对它做什么 |
| :--- | :--- |
| 你的车 | 开它 |
| | 给它加油 |
| | 洗它 |
| | 保养它 |

表 3.1 中列出的操作可以用于你的汽车，也可以用于其他汽车。例如，你的姐姐开她的车，洗车，加油，等等。

### 实例和方法

类的唯一出现是一个实例，对实例执行的操作称为方法。在某些情况下，方法可以应用于类的实例或类本身。例如，洗车适用于实例（事实上，表 3.1 中列出的所有方法都可以被视为实例方法）。找出制造商制造多少种汽车适用于类，因此它将是一个类方法。

假设你有两辆从装配线下来的看似相同的汽车：它们都有相同的内饰、相同的油漆颜色，等等。它们可能开始时是一样的，但随着每辆汽车被其各自的车主使用，它会获得自己独特的特征。例如，一辆车可能最终上面有一道划痕，而另一辆车可能行驶了更多里程。每个实例或对象不仅包含从工厂获得的初始特征的信息，还包含其当前特征。这些特征可以动态变化。当你开你的车时，油箱会耗尽，车会变脏，轮胎会磨损一些。

将方法应用于对象可以影响该对象的 *状态*。如果你的方法是“给我的车加满油”，执行该方法后，你的车的油箱就会加满。该方法然后影响了汽车油箱的状态。

这里的关键概念是，对象是类的唯一表示，每个对象包含一些通常私有于该对象的信息（数据）。方法提供了访问和更改该数据的手段。

Objective-C 编程语言有以下用于将方法应用于类和实例的特定语法：

```
[ ClassOrInstance method ];
```

在这种语法中，左括号后面跟着类名或该类的实例名，后面跟着一个或多个空格，后面跟着你想执行的方法。最后，用右括号和终止分号将其关闭。当你要求类或实例执行某个操作时，你可以说你正在发送一条 *消息*：该消息的接收者称为 *接收者*。因此，查看先前描述的一般格式的另一种方式如下：

```
[ receiver message ];
```

让我们回到前面的列表，用这种新语法写出所有内容。不过，在此之前，你需要先得到你的新车。为此去工厂，如下所示：

```
yourCar = [Car new]; get a new car
```

你向 Car 类（消息的接收者）发送一条消息，要求它给你一辆新车。生成的对象（代表你的独特汽车）随后存储在变量 yourCar 中。从现在起，yourCar 可以用来引用你从工厂得到的汽车实例。

因为你去工厂取车，所以方法 new 被称为工厂方法或类方法。你新车上的其余操作将是实例方法，因为它们适用于你的车。以下是你可能为你的车编写的一些示例消息表达式：

```
[yourCar prep]; get it ready for first-time use
[yourCar drive]; drive your car
[yourCar wash]; wash your car
[yourCar getGas]; put gas in your car if you need it
[yourCar service]; service your car

[yourCar topDown]; if it’s a convertible
[yourCar topUp];
currentMileage = [sueCar currentOdometer];
```

最后一个示例显示一个返回信息的实例方法——大概是里程表上显示的当前里程。这里我们将该信息存储在程序中名为 currentMileage 的变量内。

你的姐姐 Sue 可以对她自己的汽车实例使用相同的方法：

```
[sueCar drive];
[sueCar wash];
[sueCar getGas];
```

将相同的方法应用于不同对象是面向对象编程的关键概念之一，你将在以后了解更多。

你可能不需要在程序中处理汽车。你的对象可能是面向计算机的事物，例如窗口、矩形、文本片段，或者甚至是计算器或歌曲播放列表。就像用于汽车的方法一样，你的方法可能看起来相似，如下所示：

```
[myWindow erase]; Clear the window
[myRect getArea]; Calculate the area of the rectangle
[userText spellcheck]; Spell-check some text
[deskCalculator clearEntry]; Clear the last entry
[favoritePlaylist showSongs]; Show the songs in a playlist of favorites
[phoneNumber dial]; Dial a phone number
```





### 用于处理分数的 Objective-C 类

现在是时候在 Objective-C 中定义一个实际的类，并学习如何处理该类的实例了。

再次强调，你将先学习过程。因此，实际的程序示例可能看起来不太实用。我们稍后会深入更实用的内容。

假设你需要编写一个处理分数的程序。也许你需要处理加法、减法、乘法等等。如果你不了解类，你可能会从一个看起来像这样的简单程序开始：

### 程序 3.1

```
// Simple program to work with fractions
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int   numerator = 1;
    int   denominator = 3;

    NSLog (@"The fraction is %i/%i", numerator, denominator);

    [pool drain];
    return 0;
}
```

### 程序 3.1 输出

分数是 1/3

在程序 3.1 中，分数是用其分子和分母来表示的。

创建自动释放池后，main 中的两行都将变量 numerator 和 denominator 声明为整数，并分别将它们的初始值设置为 1 和 3。这等同于以下几行：

```
int numerator, denominator;
```

```
numerator = 1;
```

```
denominator = 3;
```

我们通过将 1 存储在变量 numerator 中、将 3 存储在变量 denominator 中来表示分数 1/3。如果你需要在程序中存储大量分数，这可能会很麻烦。每次你想引用该分数时，都必须引用相应的分子和分母。对这些分数进行操作也同样尴尬。

如果你能将分数定义为一个条目，并用一个单一的名称（例如 myFraction）来统一引用其分子和分母，那会更好。在 Objective-C 中你可以做到这一点，它从定义一个新类开始。

程序 3.2 使用一个名为 Fraction 的新类复制了程序 3.1 的功能。下面是该程序，随后是关于其工作原理的详细解释。

### 程序 3.2

```
// Program to work with fractions – class version
#import <Foundation/Foundation.h>
//----- @interface section -----
@interface Fraction: NSObject
{
    int numerator;
    int denominator;
}
-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
@end
//----- @implementation section -----
@implementation Fraction
-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}
-(void) setNumerator: (int) n
{
    numerator = n;
}
-(void) setDenominator: (int) d
{
    denominator = d;
}
@end

// ---- program section ----

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *myFraction;

    // Create an instance of a Fraction
    myFraction = [Fraction alloc];
    myFraction = [myFraction init];

    // Set fraction to 1/3
    [myFraction setNumerator: 1];
    [myFraction setDenominator: 3];

    // Display the fraction using the print method
    NSLog (@"The value of myFraction is:");
    [myFraction print];
    [myFraction release];

    [pool drain];
    return 0;
}
```

### 程序 3.2 输出

myFraction 的值为：
1/3

正如你从程序 3.2 的注释中所见，该程序在逻辑上分为三个部分：

- @interface 部分
- @implementation 部分
- 程序部分

这些部分中的每一个都是每个 Objective-C 程序的一部分，尽管你可能不需要自己编写每个部分。正如你将看到的，每个部分通常放在其自己的文件中。但目前，我们将所有内容保持在一个文件中。

### @interface 部分

当你定义一个新类时，需要做几件事。首先，你必须告诉 Objective-C 编译器该类来自哪里。也就是说，你必须命名其父类。其次，你必须指定要存储在此类的对象中是什么类型的数据。也就是说，你必须描述类的成员将包含的数据。这些成员称为*实例变量*。最后，你需要定义在使用此类的对象时可以使用的操作类型，即*方法*。所有这些都在程序中称为*接口部分*的特殊部分中完成。该部分的一般格式如下：

```
@interface NewClassName: ParentClassName
{
    memberDeclarations;
}

methodDeclarations;
@end
```

按照惯例，类名以大写字母开头，尽管这不是强制性的。这使得阅读你程序的人可以通过仅查看名称的第一个字符来区分类名和其他类型的变量。让我们稍作偏离，谈谈在 Objective-C 中形成名称。

### 选择名称

在第 2 章“用 Objective-C 编程”中，你使用了几个变量来存储整数值。例如，你在程序 2.4 中使用了变量 sum 来存储两个整数 50 和 25 相加的结果。

Objective-C 语言允许你在变量中存储不仅仅是整数的数据类型，只要在程序中使用变量之前对其进行正确声明即可。变量可以用于存储浮点数、字符，甚至对象（或者更准确地说，对象的引用）。

形成名称的规则非常简单：它们必须以字母或下划线 (_) 开头，后面可以跟任何组合的字母（大写或小写）、下划线或数字 0–9。以下是有效名称列表：

- sum
- pieceFlag
- myLocation
- numberOfMoves
- _eyeFlag
- ChessBoard

另一方面，以下名称出于所述原因无效：

- sum$value —$ 不是有效字符。
- piece flag—不允许嵌入空格。
- 3spencer—名称不能以数字开头。
- int—这是一个保留字。

int 不能用作变量名，因为它对 Objective-C 编译器具有特殊含义。这种用法称为*保留名称*或*保留字*。一般来说，任何对 Objective-C 编译器具有特殊意义的名称都不能用作变量名。附录 B“Objective-C 2.0 语言摘要”提供了此类保留名称的完整列表。

请始终记住，在 Objective-C 中，大写和小写字母是不同的。因此，变量名 `sum`、`Sum` 和 `SUM` 各自指代不同的变量。如前所述，命名类时，应以大写字母开头。另一方面，实例变量、对象和方法名称通常以小写字母开头。为了帮助可读性，名称内部使用大写字母来表示新单词的开始，如以下示例所示：

- AddressBook—这可能是一个类名。
- currentEntry—这可能是一个对象。
- current_entry—一些程序员使用下划线作为单词分隔符。
- addNewEntry—这可能是一个方法名。

在决定名称时，请记住一条建议：不要偷懒。选择能反映变量或对象预期用途的名称。原因显而易见。就像注释语句一样，有意义的名称可以大大提高程序的可读性，并在调试和文档阶段带来回报。事实上，文档任务可能会容易得多，因为程序会更具自解释性。

以下是程序 3.2 中的 @interface 部分，再次列出如下。

```
//--- @interface section ---
@interface Fraction: NSObject
{
    int numerator;




int denominator;
}
-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
@end

新类的名称（NewClassName）是 Fraction，其父类是 NSObject。（我们将在第 8 章“继承”中更详细地讨论父类。）NSObject 类定义在文件 NSObject.h 中，每当你导入 Foundation.h 时，该文件会自动包含在你的程序中。

### 实例变量

memberDeclarations 部分指定了在 Fraction 中存储的数据类型，以及这些数据类型的名称。如你所见，该部分包含在其自己的花括号内。对于你的 Fraction 类，这些声明表明 Fraction 对象有两个整数成员，分别名为 numerator 和 denominator：

```
int numerator;
int denominator;
```

在此部分中声明的成员称为实例变量。如你将看到，每次创建新对象时，也会创建一组新的且唯一的实例变量。因此，如果你有两个 Fraction，一个名为 fracA，另一个名为 fracB，每个都将有自己的实例变量集。也就是说，fracA 和 fracB 各自都有自己独立的 numerator 和 denominator。Objective-C 系统会自动为你跟踪这些内容，这是使用对象时的一个优点。

### 类方法和实例方法

你必须定义方法来操作你的 Fraction。你需要能够将分数的值设置为特定值。因为你无法直接访问分数的内部表示（换句话说，无法直接访问其实例变量），所以你必须编写方法来设置 numerator 和 denominator。你还需要一个名为 print 的方法来显示分数的值。以下是接口文件中 print 方法的声明示例：

```
- (void) print;
```

开头的减号（ - ）告诉 Objective-C 编译器该方法是实例方法。唯一的其他选项是加号（ + ），它表示类方法。类方法是对类本身执行某些操作的方法，例如创建类的新实例。这类似于制造一辆新车，汽车是类，而你想要创建一辆新车，这将是一个类方法。

实例方法对类的特定实例执行某些操作，例如设置其值、检索其值、显示其值等等。参照汽车示例，在制造汽车后，你可能需要给它加油。加油操作是针对特定汽车执行的，因此它类似于实例方法。

### 返回值

当你声明一个新方法时，必须告诉 Objective-C 编译器该方法是否返回值，如果返回，返回值的类型是什么。你可以通过在开头的减号或加号后用括号括起来的返回类型来实现。因此，此声明指定名为 `retrieveNumerator` 的实例方法返回一个整数值：

```
-(int) retrieveNumerator;
```

同样，这一行声明了一个返回双精度值的方法。（你将在第 4 章“数据类型和表达式”中了解更多关于这种数据类型的内容。）

```
-(double) retrieveDoubleValue;
```

值通过 Objective-C 的 `return` 语句从方法中返回，这与我们在之前的程序示例中从 `main` 返回值的方式类似。

如果方法不返回值，则使用类型 `void` 来指示，如下所示：

```
-(void) print;
```

这声明了一个名为 `print` 且不返回值的实例方法。在这种情况下，你不需要在方法末尾执行 `return` 语句。或者，你可以执行不带任何指定值的 `return`，如下所示：

```
return;
```

你不需要为方法指定返回类型，尽管如果你这样做，编程习惯会更好。如果不指定类型，`id` 是默认值。你将在第 9 章“多态、动态类型和动态绑定”中了解更多关于 `id` 数据类型的内容。基本上，你可以使用 `id` 类型来引用任何类型的对象。

### 方法参数

程序 3.2 的 `@interface` 部分中还声明了另外两个方法：

```
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
```

这两个都是不返回值的实例方法。每个方法都接受一个整数参数，这由参数名前面的 `(int)` 指示。对于 `setNumerator`，参数名是 `n`。这个名称是任意的，是方法用来引用参数的名称。因此，`setNumerator` 的声明指定将向方法传递一个名为 `n` 的整数参数，并且不会返回任何值。setDenominator 的情况类似，只是其参数名为 d。

请注意这些方法声明的语法。每个方法名以冒号结尾，这告诉 Objective-C 编译器该方法期望看到一个参数。接下来，指定参数的类型，用一组括号括起来，这与为方法本身指定返回类型的方式非常相似。最后，指定用于在方法中标识该参数的符号名称。整个声明以分号结束。图 3.1 描绘了此语法。

![](img/baa6a987bf81f56f303131b940ee64a8_47_0.png)

图 3.1 声明方法

当方法接受参数时，引用方法时也要在方法名后追加冒号。因此，setNumerator: 和 setDenominator: 是识别这两个方法的正确方式，每个方法都接受一个参数。另外，不带尾随冒号地标识 print 方法表示该方法不接受任何参数。在第 7 章“关于类的更多内容”中，你将看到如何识别接受多个参数的方法。

### @implementation 部分

如前所述，@implementation 部分包含你在 @interface 部分中声明的方法的实际代码。就术语而言，你说你在 @interface 部分中声明方法，并在 @implementation 部分中定义它们（即，给出实际代码）。

@implementation 部分的一般格式如下：

```
@implementation NewClassName
methodDefinitions;
@end
```

NewClassName 是 @interface 部分中用于类的相同名称。你可以使用尾随冒号后跟父类名称，如我们在 @interface 部分中所做：

```
@implementation Fraction: NSObject
```

但是，这是可选的，通常不这样做。

## 第 3 章：类、对象和方法

@implementation 部分的 methodDefinitions 部分包含 @interface 部分中指定的每个方法的代码。与 @interface 部分类似，每个方法的定义都从识别方法类型（类或实例）、其返回类型及其参数和参数类型开始。但是，行尾不是分号，而是方法代码紧随其后，包含在一组花括号内。

考虑程序 3.2 中的实现部分：

```
// ---- implementation section ----
// Implementation Fraction
-(void) print
{
    NSLog(@"%i/%i", numerator, denominator);
}

-(void) setNumerator: (int) n
{
    numerator = n;
}

-(void) setDenominator: (int) d
{
    denominator = d;
}

@end
```

print 方法使用 NSLog 显示实例变量 numerator 和 denominator 的值。但是，此方法引用的是哪个 numerator 和 denominator 呢？它引用的是消息接收者对象所包含的实例变量。这是一个重要概念，我们稍后将回到它。

setNumerator: 方法将名为 n 的整数参数存储在实例变量 numerator 中。同样，setDenominator: 将其参数 d 的值存储在实例变量 denominator 中。

## 程序部分

程序部分包含解决你特定问题的代码，如果需要，可以分布在多个文件中。如前所述，你必须在某处有一个名为 main 的例程。程序始终从此处开始执行。以下是程序 3.2 中的程序部分：

```
// ---- program section ----

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];




```objc
Fraction *myFraction;

// Create an instance of a Fraction

myFraction = [Fraction alloc];
myFraction = [myFraction init];

// Set fraction to 1/3

[myFraction setNumerator: 1];
[myFraction setDenominator: 3];

// Display the fraction using the print method

NSLog (@"The value of myFraction is:");
[myFraction print];

[myFraction release];
[pool drain];

return 0;
}
```

在 main 中，你使用以下行定义一个名为 myFraction 的变量：

```objc
Fraction *myFraction;
```

这一行表明 myFraction 是 Fraction 类型的对象；也就是说，myFraction 用于存储来自你新 Fraction 类的值。myFraction 前面的星号（*）是必需的，但现在不用担心它的用途。从技术上讲，它表明 myFraction 实际上是指向 Fraction 的引用（或指针）。

既然你有了一个用于存储 Fraction 的对象，你需要创建一个，就像你要求工厂为你制造一辆新车一样。这是通过以下行完成的：

```objc
myFraction = [Fraction alloc];
```

alloc 是 allocate 的缩写。你想要为新的分数分配内存存储空间。这个表达式向你新创建的 Fraction 类发送一条消息：

```objc
[Fraction alloc];
```

你要求 Fraction 类应用 alloc 方法，但你从未定义过 alloc 方法，那么它从哪里来呢？该方法是从父类继承的。第 8 章“类、对象和方法”详细讨论了这个话题。

当你向类发送 alloc 消息时，你会得到该类的一个新实例。

在 Program 3.2 中，返回值存储在你的变量 myFraction 内。alloc 方法保证将对象的所有实例变量清零。然而，这并不

## 40 第 3 章：类、对象和方法

意味着该对象已为使用而正确初始化。你需要在分配对象后对其进行初始化。

这是通过 Program 3.2 中的下一条语句完成的，该语句如下：

```objc
myFraction = [myFraction init];
```

同样，你在这里使用的是你自己没有编写的方法。init 方法初始化类的实例。请注意，你正在向 myFraction 发送 init 消息。也就是说，你想在这里初始化一个特定的 Fraction 对象，因此你不将其发送到类，而是发送到类的实例。在继续之前，请确保你理解这一点。

init 方法还返回一个值——即初始化后的对象。你将返回值存储在你的 Fraction 变量 myFraction 中。

在 Objective-C 中，分配类的新实例然后初始化的两行代码序列非常常见，以至于这两条消息通常被组合在一起，如下所示：

```objc
myFraction = [[Fraction alloc] init];
```

首先求值这个内部消息表达式：

```objc
[Fraction alloc]
```

如你所知，这个消息表达式的结果是实际分配的 Fraction。与之前将分配结果存储在变量中不同，你直接将 init 方法应用于它。因此，同样，首先你分配一个新的 Fraction，然后初始化它。初始化的结果随后被赋给 myFraction 变量。

作为最后一种简写技巧，分配和初始化通常直接合并到声明行中，如下所示：

```objc
Fraction *myFraction = [[Fraction alloc] init];
```

在本书的其余部分，我们经常使用这种编码风格，因此理解它很重要。到目前为止，你在每个程序中都见过带有自动释放池分配的情况：

```objc
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
```

这里向 NSAutoreleasePool 类发送一条 alloc 消息，请求创建一个新实例。然后向新创建的对象发送 init 消息以对其进行初始化。

回到 Program 3.2，你现在准备好设置分数的值了。这些程序行正是这样做的：

```objc
// Set Fraction to 1/3
[myFraction setNumerator: 1];
[myFraction setDenominator: 3];
```

第一条消息语句向 myFraction 发送 setNumerator: 消息。提供的参数是值 1。然后控制权被传递给你为 Fraction 类定义的 setNumerator: 方法。Objective-C 系统知道应该使用这个类的方法，因为它知道 myFraction 是 Fraction 类的一个对象。

在 setNumerator 方法内部，传递的值 1 存储在变量 n 中。该方法中的单行程序代码将该值存储在实例变量 numerator 中。因此，你实际上已将 myFraction 的分子设置为 1。

接下来是调用 myFraction 上的 setDenominator: 方法的消息。参数 3 被赋给 setDenominator: 方法内部的变量 d。然后该值存储在分母实例变量中，从而完成将值 1/3 赋给 myFraction。现在你准备好显示分数的值了，你可以使用 Program 3.2 中的以下代码行：

```objc
// display the fraction using the print method
NSLog (@"The value of myFraction is:");
[myFraction print];
```

NSLog 调用仅显示以下文本：

myFraction 的值是：

以下消息表达式调用 print 方法：

```objc
[myFraction print];
```

在 print 方法内部，显示实例变量 numerator 和 denominator 的值，中间用斜杠字符分隔。

程序中的这条消息释放或释放了用于 Fraction 对象的内存：

```objc
[myFraction release];
```

这是良好编程风格的关键部分。每当你创建一个新对象时，你都在为该对象请求分配内存。同样，当你使用完对象后，你有责任释放它所使用的内存。虽然确实当你的程序终止时内存也会被释放，但在你开始开发更复杂的应用程序后，你可能最终会处理成百上千个占用大量内存的对象。等待程序终止以释放内存是浪费内存的，可能会减慢程序的执行速度，而且不是良好的编程风格。所以，从现在开始，养成在可能时立即释放内存的习惯。

Apple 运行时系统提供了一种称为垃圾回收的机制，有助于自动清理内存。但是，最好学习如何自己管理内存使用，而不是依赖这种自动机制。事实上，在编程针对某些不支持垃圾回收的平台（例如 iPhone）时，你不能依赖垃圾回收。出于这个原因，我们要在本书的后面部分才讨论垃圾回收。

似乎你在 Program 3.2 中写了很多更多的代码来复制你在 Program 3.1 中所做的事情。对于这个简单的示例来说确实如此；然而，使用对象的最终目标是使你的程序更易于编写、维护和扩展。你以后会意识到这一点。

本章的最后一个示例展示了如何在程序中处理多个分数。在 Program 3.3 中，你将一个分数设置为 2/3，将另一个设置为 3/7，并显示它们。

## Program 3.3

```objc
// Program to work with fractions - cont'd

#import <Foundation/Foundation.h>

////// - interface section ----

@interface Fraction: NSObject
{
    int numerator;
    int denominator;
}

-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
@end

////// - implementation section ----

@implementation Fraction
-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

-(void) setNumerator: (int) n
{
    numerator = n;
}

-(void) setDenominator: (int) d
{
    denominator = d;
}
@end
////--- program section ----
int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *frac1 = [[Fraction alloc] init];
    Fraction *frac2 = [[Fraction alloc] init];

    // Set 1st fraction to 2/3
    [frac1 setNumerator: 2];
    [frac1 setDenominator: 3];

    // Set 2nd fraction to 3/7
    [frac2 setNumerator: 3];
    [frac2 setDenominator: 7];

    // Display the fractions
    NSLog (@"First fraction is:");
    [frac1 print];
    NSLog (@"Second fraction is:");
    [frac2 print];

    [frac1 release];
    [frac2 release];

    [pool drain];
    return 0;
}
```

## Program 3.3 输出

```
First fraction is:
2/3
Second fraction is:
3/7
```

@interface 和 @implementation 部分与 Program 3.2 保持不变。该程序创建两个 Fraction 对象，分别名为 frac1 和 frac2，然后将值 2/3 赋给第一个分数，将 3/7 赋给第二个。请注意，当将 setNumerator: 方法应用于 frac1 以将其分子设置为 2 时，实例变量 frac1 的实例变量 numerator 被设置为 2。同样，当 frac2 使用相同的方法将其分子设置为 3 时，其不同的实例变量 numerator 被设置为



值 3. 每次创建新对象时，它都会获得自己独特的一组实例变量。图 3.2 描绘了这一点。

根据哪个对象接收消息，会引用正确的实例变量。因此，这里每当 `setNumerator:` 在方法内部使用名称 `numerator` 时，都会引用 `frac1` 的分子：

```
[frac setNumerator: 2];
```

这是因为 `frac` 是消息的接收者。

![](img/baa6a987bf81f56f303131b940ee64a8_54_0.png)

图 3.2 唯一的实例变量

### 访问实例变量和数据封装

你已经看到，处理分数的方法如何直接通过名称访问两个实例变量 numerator 和 denominator。事实上，实例方法始终可以直接访问其实例变量。但是，类方法不能，因为它只处理类本身，而不是类的任何实例（想一想）。但是，如果你想从其他地方访问实例变量——例如，从你的 `main` 例程内部——该怎么办？你不能直接这样做，因为它们是隐藏的。它们对你隐藏这一事实是一项称为数据封装的关键概念。它使编写类定义的人能够扩展和修改类定义，而不必担心程序员（即类的用户）是否在摆弄类的内部细节。数据封装在程序员和类开发者之间提供了一个很好的绝缘层。

你可以通过编写特殊方法来检索实例变量的值，以干净的方式访问它们。例如，你将创建两个名为 `numerator` 和 `denominator` 的新方法，以访问消息接收者 `Fraction` 的相应实例变量。结果是相应的整数值，你将其返回。以下是两个新方法的声明：

```
-(int) numerator;
-(int) denominator;
```

以下是定义：

```
-(int) numerator
{
    return numerator;
}
-(int) denominator
{
    return denominator;
}
```

请注意，方法名称与它们访问的实例变量名称相同。这样做没有问题；事实上，这是常见做法。程序 3.4 测试你的两个新方法。

## 程序 3.4

```
// Program to access instance variables - cont'd

#import <Foundation/Foundation.h>
//--- @interface section ---
@interface Fraction: NSObject
{
    int numerator;
    int denominator;
}
-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
-(int) numerator;
-(int) denominator;
@end

//---- @implementation section ----
@implementation Fraction
-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

-(void) setNumerator: (int) n
{
    numerator = n;
}

-(void) setDenominator: (int) d
{
    denominator = d;
}

-(int) numerator
{
    return numerator;
}
-(int) denominator
{
    return denominator;
}
@end

//--- program section ----
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *myFraction = [[Fraction alloc] init];

    // Set fraction to 1/3
    [myFraction setNumerator: 1];
    [myFraction setDenominator: 3];

    // Display the fraction using our two new methods
    NSLog (@"The value of myFraction is: %i/%i",
           [myFraction numerator], [myFraction denominator]);
    [myFraction release];
    [pool drain];

    return 0;
}
```

## 程序 3.4 输出

myFraction 的值是 1/3

此 NSLog 语句显示向 myFraction 发送两条消息的结果：第一条用于检索其分子的值，第二条用于检索其分母的值：

```
NSLog (@"The value of myFraction is: %i/%i",
       [myFraction numerator], [myFraction denominator]);
```

顺便说一句，设置实例变量值的方法通常统称为设置器，而用于检索实例变量值的方法称为获取器。对于 Fraction 类，setNumerator: 和 setDenominator: 是设置器，而 numerator 和 denominator 是获取器。

## 注意

很快你将学习 Objective-C 2.0 的一个方便特性，它允许自动创建获取器和设置器方法。

我们还应该指出，还有一个名为 new 的方法，它结合了 alloc 和 init 的操作。因此，可以使用此行来分配并初始化一个新的 Fraction：

```
Fraction *myFraction = [Fraction new];
```

通常最好使用两步分配和初始化方法，以便在概念上理解正在发生两个不同的事件：你首先创建一个新对象，然后对其进行初始化。

### 总结

现在你知道如何定义自己的类、创建该类的对象或实例，以及向这些对象发送消息。我们将在后续章节中回到 Fraction 类。你将学习如何向方法传递多个参数、如何将类定义分成单独的文件，以及如何使用继承和动态绑定等关键概念。但是，现在是时候了解更多关于 Objective-C 中的数据类型和编写表达式的内容了。首先，尝试以下练习来测试你对本章重要要点的理解。

### 练习

- 1. 以下哪些是无效的名称？为什么？
  - Int playNextSong 6_05
  - __calloc Xx alphaBetaARoutine
  - clearScreen __1312 z
  - ReInitialize – A$

- 2. 基于本章中汽车的示例，想想你每天使用的一个对象。为该对象确定一个类，并编写你对该对象执行的五个操作。

- 3. 鉴于练习 2 中的列表，使用以下语法将列表重写为此格式：
  `[instance method];`

- 4. 假设你除了汽车还拥有一艘船和一辆摩托车。列出你将对每个对象执行的操作。这些操作之间有任何重叠吗？

- 5. 基于问题 4，假设你有一个名为 vehicle 的类和一个名为 myVehicle 的对象，它可以是 Car、Motorcycle 或 Boat。假设你编写了以下内容：
  ```
  [myVehicle prep];
  [myVehicle getGas];
  [myVehicle service];
  ```
  你能看到将一个操作应用于可能来自多个类之一的对象有什么好处吗？

- 6. 在 C 等过程式语言中，你思考操作，然后编写代码在各种对象上执行该操作。参考汽车示例，你可以在 C 中编写一个过程来清洗车辆，然后在该过程中编写代码来处理清洗汽车、清洗船只、清洗摩托车等等。如果你采用这种方法，然后想要添加一种新的车辆类型（参见上一个练习），你能看到使用这种过程式方法相对于面向对象方法的优点或缺点吗？

- 7. 定义一个名为 XYPoint 的类，用于保存笛卡尔坐标 (x, y)，其中 x 和 y 为整数。定义方法来分别设置点的 x 和 y 坐标并检索它们的值。编写一个 Objective-C 程序来实现你的新类并对其进行测试。

## 数据类型和表达式

### 数据类型和常量

你已经接触过 Objective-C 的基本数据类型 int。如你所记得，声明为 int 类型的变量只能用于包含整数值——即不包含小数位的值。

Objective-C 编程语言提供了三个其他基本数据类型：float、double 和 char。声明为 float 类型的变量可用于存储浮点数（包含小数位的值）。double 类型与 float 类型相同，只是精度大约高出一倍。最后，char 数据类型可用于存储单个字符，例如字母 a、数字字符 6 或分号（稍后将详细介绍）。

在 Objective-C 中，任何数字、单个字符或字符串都称为常量。例如，数字 58 表示一个常量整数值。字符串 @"Programming in Objective-C is fun!\n" 是字符串对象的一个示例。完全由常量值组成的表达式称为常量表达式。因此，这个表达式是常量表达式，因为表达式的每个项都是常量值：

```
128 + 7 - 17
```

但是，如果 `i` 被声明为整数变量，则这个表达式不表示常量表达式：

```
128 + 7 - 1
```

### int 类型

在 Objective-C 中，整数常量由一个或多个数字组成。序列前面的负号表示该值为负。值 158、-10 和 0 都是整数常量的有效示例。不允许在之间嵌入空格



## 第 4 章 数据类型和表达式

the digits, and values larger than 999 cannot be expressed using commas. (So the value 12,000 is not a valid integer constant and must be written as 12000.)

Objective-C中有两种特殊格式可用于将整数常量表示为非十进制（基数10）的进制。如果整数值的第一个数字是0，则该整数被视为使用八进制表示法——即基数8。在这种情况下，该值的其余数字必须是有效的基数8数字，因此必须是0–7。所以，要在Objective-C中表示基数8的值50（相当于十进制的值40），使用记法050。同样，八进制常量0177表示十进制值127（1 x 64 + 7 x 8 + 7）。可以使用NSLog调用的格式字符串中的格式字符%o以八进制表示法显示整数值。在这种情况下，该值以八进制显示且没有前导零。格式字符%#o确实会在八进制值前显示前导零。

如果整数常量前面有一个0和字母x（小写或大写均可），则该值被视为使用十六进制（基数16）表示法。紧随x之后的是十六进制值的数字，可以由数字0–9和字母a–f（或A–F）组成。字母分别表示值10–15。因此，要将十六进制值FFEFD0赋给名为rgbColor的整数变量，可以使用此语句：

```
rgbColor = 0xFFEFD0;
```

格式字符%x允许以十六进制格式显示值，不带前导0x，并使用小写字母a–f作为十六进制数字。要显示带前导0x的值，请使用格式字符%#x，如下所示：

```
NSLog (@"color is %#x", rgbColor);
```

大写X，如%X或%#X，可用于显示前导x及其后的十六进制数字，使用大写字母。

每个值，无论是字符、整数还是浮点数，都有与之关联的值范围。这个范围与分配用于存储特定数据类型的存储量有关。一般来说，该量在语言中未定义；它通常取决于你运行的计算机，因此被称为实现相关或机器相关。例如，整数在你的计算机上可能占用32位，或者可能存储在64位中。

你永远不应该编写对数据类型大小做出假设的程序。但是，保证为每个基本数据类型预留最小存储量。例如，保证整数值将存储在最小32位存储中。但是，再次说明，这并不保证。有关数据类型大小的更多信息，请参见附录B“Objective-C语言摘要”中的表B.2。

### 类型 float

你可以使用声明为float类型的变量来存储包含小数位的值。浮点常量由小数点的存在来区分。你可以省略小数点前的数字或小数点后的数字，但显然，两者不能都省略。值3.、125.8和.0001都是浮点常量的有效示例。要显示浮点值，使用NSLog转换字符%f。

浮点常量也可以用所谓的科学计数法表示。值1.7e4是使用此记法表示的浮点值，表示值1.7 x 10^4。字母e之前的值称为尾数，而随后的值称为指数。这个指数可以带可选的加号或减号，表示尾数要乘以的10的幂。因此，在常量2.25e-3中，2.25是尾数的值，-3是指数的值。这个常量表示值2.25 x 10^-3，即0.00225。顺便说一句，分隔尾数和指数的字母e可以写成小写或大写。

要以科学计数法显示值，应在NSLog格式字符串中指定格式字符%e。可以使用格式字符%g让NSLog决定是以普通浮点记法还是科学计数法显示浮点值。此决定基于指数的值：如果指数小于-4或大于5，则使用%e（科学计数法）格式；否则，使用%f格式。

十六进制浮点常量由前导0x或0X组成，后跟一个或多个十进制或十六进制数字，后跟p或P，后跟可选带符号的二进制指数。例如，0x0.3p10表示值3/16 x 2^10 = 0.5。

### 类型 double

类型double与类型float类似，但在float变量提供的范围不足时使用。声明为double类型的变量可以存储大约是float变量两倍的有效数字。大多数计算机使用64位表示double值。

除非另有说明，否则Objective-C编译器将所有浮点常量视为double值。要显式表示float常量，请在数字末尾追加f或F，例如：12.5f

要显示double值，可以使用格式字符%f、%e或%g，这些与显示float值使用的格式字符相同。

### 类型 char

你可以使用char变量来存储单个字符。字符常量由将字符括在一对单引号中形成。因此，'a'、';'和'0'都是字符常量的有效示例。第一个常量表示字母a，第二个是分号，第三个是字符零——它与数字零不同。不要将字符常量（单引号括起来的单个字符）与C风格字符字符串（双引号括起来的任意数量的字符）混淆。如上一章所述，由@字符前导的双引号括起来的字符串是NSString字符串对象。

> 注意
> 附录B讨论了通过特殊转义序列、通用字符和宽字符存储扩展字符集中字符的方法。

字符常量'\n'（换行符）是有效的字符常量，尽管它似乎与之前引用的规则相矛盾。原因是反斜杠字符在Objective-C系统中是特殊字符，实际上不计为字符。换句话说，Objective-C编译器将字符'\n'视为单个字符，尽管它实际上由两个字符组成。其他特殊字符以反斜杠字符开头。有关完整列表，请参见附录B。格式字符%c可以在NSLog调用中用于显示char变量的值。

程序4.1使用基本的Objective-C数据类型。

```
Program 4.1
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int     integerVar = 100;
    float   floatingVar = 331.79;
    double  doubleVar = 8.44e+11;
    char    charVar = 'W';

    NSLog (@"integerVar = %i", integerVar);
    NSLog (@"floatingVar = %f", floatingVar);
    NSLog (@"doubleVar = %e", doubleVar);
    NSLog (@"doubleVar = %g", doubleVar);
    NSLog (@"charVar = %c", charVar);

    [pool drain];

    return 0;
}
```

```
Program 4.1 Output
integerVar = 100
floatingVar = 331.790009
doubleVar = 8.440000e+11
doubleVar = 8.44e+11
charVar = 'W'
```

在程序输出的第二行中，请注意，赋给floatingVar的值331.79实际上显示为331.790009。这种不准确的原因是计算机内部表示数字的特殊方式。你在使用计算器处理数字时可能遇到过同样的不准确。如果在计算器上将1除以3，你会得到结果.3333333，末尾可能还会附加一些3。这串3是计算器对三分之一的近似值。理论上，应该有无限多个3。但计算器只能容纳有限的数字，因此机器存在固有的不准确性。同样的不准确性也适用于此。某些浮点值无法在计算机内存中精确表示。

### 限定符：long、long long、short、unsigned和signed

如果限定符long直接放在int声明之前，则在某些计算机系统上声明的整数变量具有扩展范围。long int声明的示例可能是：

```
long int factorial;
```

这将变量factorial声明为长整数变量。与float和double一样，long变量的特定精度取决于你的特定计算机系统。在许多系统中，int和long int具有相同的范围，可用于存储最多32位宽的整数值（2^31 - 1，即2,147,483,647）。

long int类型的常量值可通过在整数常量末尾可选追加字母L（大写或小写）来形成。数字和L之间不允许有空格。因此，该声明将变量numberOfPoints声明为long int类型，初始值为131,071,100：

```
long int numberOfPoints = 13107100100L;
```

要使用NSLog显示long int的值，字母l用作整数格式字符i、o和x之前的修饰符。这意味着，格式字符%li可用于以十进制格式显示long int的值，字符%lo可用于以八进制格式显示该值，字符%lx可用于以十六进制格式显示该值。

long long整数数据类型可以这样使用：

```
long long int maxAllowedStorage;
```

这将指示变量声明为指定的扩展精度，保证至少为64位宽。在NSLog字符串中显示long long整数时，不使用单个字母l，而是使用两个l，如"%lli"。

限定符long也允许放在double声明前面，如：

```
long double US_deficit_2004;
```




## 第 4 章 数据类型和表达式

长双精度常量写作紧跟一个 l 或 L 的浮点常量，如下所示：

```
1.234e+7L
```

要显示 long double，请使用 l 修饰符。因此 %lf 会以浮点表示法显示 long double 值，%le 会以科学计数法显示相同的值，而 %lg 会指示 NSLog 在 %lf 和 %le 之间选择。

限定符 short 放在 int 声明前面，会告诉 Objective-C 编译器，正在声明的特定变量用于存储相当小的整数值。使用 short 变量的动机主要是节省内存空间，当程序需要大量内存且可用内存有限时，这可能是一个问题。

在某些机器上，short int 占用的存储空间是普通 int 变量的一半。无论如何，可以保证分配给 short int 的空间不会少于 16 位。

在 Objective-C 中没有显式写入 short int 类型常量的方法。要显示 short int 变量，请在任何普通整数转换字符前放置字母 h：%hi、%ho 或 %hx。或者，可以使用任何整数转换字符来显示 short int，因为它们在作为参数传递给 NSLog 例程时可以转换为整数。

可以放在 int 变量前面的最后一个限定符用于整数变量仅存储正数的情况。以下声明告诉编译器，变量 counter 仅用于包含正值：

```
unsigned int counter;
```

将整数变量的使用限制为仅存储正整数，扩展了整数变量的精度。

无符号 int 常量通过在常量后放置 u 或 U 形成，如下所示：

```
0x00ffU
```

写整数常量时可以组合 u（或 U）和 l（或 L），因此这告诉编译器将常量 20000 视为 unsigned long：

```
20000UL
```

如果整数常量后面没有跟 u、U、l 或 L 中的任何字母，且太大而无法放入普通大小的 int 中，编译器会将其视为 unsigned int。如果它太小而无法放入 unsigned int，编译器将其视为 long int。如果仍然无法放入 long int，编译器会将其设为 unsigned long int。

在声明 long int、short int 或 unsigned int 类型的变量时，可以省略关键字 int。因此，无符号变量 counter 可以等价地声明如下：

```
unsigned counter;
```

也可以将 char 变量声明为无符号。

signed 限定符可用于明确告诉编译器某个特定变量是带符号量。它主要用于 char 声明前面，进一步讨论超出了本书范围。

### 类型 id

id 数据类型用于存储任何类型的对象。从某种意义上说，它是一种泛型对象类型。例如，这一行声明 number 为 id 类型的变量：

```
id number;
```

方法可以声明为返回 id 类型的值，如下所示：

```
- (id) newObject: (id) type;
```

这声明了一个名为 newObject 的实例方法，它接受一个名为 type 的单个整数参数并返回 id 类型的值。请注意，id 是返回值和参数类型声明的默认类型。因此，以下声明了一个返回 id 类型值的类方法：

```
+ allocWithZone:
```

id 数据类型是本书中经常使用的重要数据类型。这里为了完整性顺便提及。id 类型是 Objective-C 中非常重要的特性（称为多态性和动态绑定）的基础，第 9 章“多态性、动态类型和动态绑定”将广泛讨论这些内容。

表 4.1 总结了基本数据类型和限定符。

| 类型 | 常量示例 | NSLog 字符 |
| :--- | :--- | :--- |
| char | 'a', '\n' | %c |
| short int | — | %hi, %hx, %ho |
| unsigned short int | — | %hu, %hx, %ho |
| int | 12, -97, 0xFFE0, 0177 | %i, %x, %o |
| unsigned int | 12U, 100U, 0xFFu | %u, %x, %o |
| long int | 12L, 2001, 0xFFfL | %li, %lx, %lo |
| unsigned long int | 12LU, 100Ux, 0xFFuL | %lu, %lx, %lo |
| long long int | 0xE5e5e5e5LL, 500ll | %lli, %llx, %llo |
| unsigned long long int | 12Ull, 0xFeeULL | %llu, %llx, %llo |
| float | 12.34, 3.1e-5, 0x1.5p10, 0x1.5P-1 | %f, %e, %g, %a |
| double | 12.34, 3.1e-5, 0x.1p3 | %f, %e, %g, %a |
| long double | 12.341, 3.1e-5l | %Lf, %Le, %Lg |
| id | nil | %p |

### 算术表达式

在 Objective-C 中，如同几乎所有编程语言一样，加号（+）用于相加两个值，减号（-）用于相减两个值，星号（*）用于相乘两个值，斜杠（/）用于相除两个值。这些运算符被称为二元算术运算符，因为它们作用于两个值或项。

### 运算符优先级

你已经看到如何在 Objective-C 中执行诸如加法之类的简单操作。下面的程序进一步说明了减法、乘法和除法的操作。程序中执行的最后两个操作引入了这样一个概念：一个运算符可以比另一个运算符具有更高的优先级或先后顺序。事实上，Objective-C 中的每个运算符都有关联的优先级。

这种优先级用于确定具有多个运算符的表达式如何求值：优先级较高的运算符首先求值。包含相同优先级运算符的表达式，根据运算符不同，要么从左到右求值，要么从右到左求值。这称为运算符的结合性。附录 B 提供了运算符优先级及其结合规则的完整列表。

### 程序 4.2

```
// Illustrate the use of various arithmetic operators

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int   a = 100;
    int   b = 2;
    int   c = 25;
    int   d = 4;
    int   result;

    result = a - b;       //subtraction
    NSLog (@"a - b = %i", result);

    result = b * c;       //multiplication
    NSLog (@"b * c = %i", result);

    result = a / c;       //division
    NSLog (@"a / c = %i", result);

    result = a + b * c;    //precedence
    NSLog (@"a + b * c = %i", result);
    NSLog (@"a * b + c * d = %i", a * b + c * d);
    [pool drain];
    return 0;
}
```

### 程序 4.2 输出

```
a - b = 98
b * c = 50
a / c = 4
a + b * c = 150
a * b + c * d = 300
```

在声明整数变量 a、b、c、d 和 result 后，程序将用 a 减 b 的结果赋给 result，然后通过适当的 NSLog 调用显示其值。

下一条语句的作用是将 b 的值乘以 c 的值，并将乘积存储在 result 中：

```
result = b * c;
```

然后使用你现在应该很熟悉的 NSLog 调用显示乘法结果。

下一个程序语句引入了除法运算符，即斜杠。NSLog 语句显示将 100 除以 25 得到的结果 4，紧随 a 除以 c 之后。

尝试将一个数除以零会导致在尝试除法时发生异常终止或异常。即使程序没有异常终止，这种除法得到的结果也是无意义的。在第 6 章“做出决策”中，你将看到如何在执行除法操作之前检查除以零的情况。如果确定除数为零，可以采取适当措施并避免除法操作。

这个表达式不会产生 2550（102 x 25）的结果；相反，相应的 NSLog 语句显示的结果是 150。

```
a + b * c
```

这是因为 Objective-C 像大多数其他编程语言一样，有关于表达式中多个操作或项的求值顺序的规则。表达式的求值通常从左到右进行。但是，乘法和除法运算优先于加法和减法运算。因此，系统对表达式求值




## 第 4 章 数据类型和表达式

```
a + b * c
```

如下所示：

```
a + (b * c)
```

（如果应用基本代数规则，该表达式的求值方式与此相同。）

如果要更改表达式中各项的求值顺序，可以使用括号。事实上，前面列出的表达式是一个完全有效的 Objective-C 表达式。因此，下面的语句本可以替换程序 4.2 中的语句以达到相同的结果：

```
result = a + b * c;
```

但是，如果改用这个表达式，则赋给 result 的值将是 2550：

```
result = (a + b) * c;
```

这是因为在乘以 c 的值（25）之前，a 的值（100）会先与 b 的值（2）相加。括号也可以嵌套，在这种情况下，表达式的求值将从最内层的一组括号向外进行。只需确保右括号的数量与左括号的数量相同即可。

从程序 4.2 的最后一条语句可以看出，将表达式作为参数传递给 NSLog 是完全有效的，无需先将表达式求值结果赋给变量。表达式

```
a + b + c + d
```

根据前面所述规则，其求值结果为

```
(a * b) + (c * d)
```

或

```
(100 * 2) + (25 * 4)
```

结果 300 将传递给 NSLog 例程。

### 整数运算和一元减运算符

程序 4.3 加强了我们刚才讨论的内容，并介绍了整数运算的概念。

### 程序 4.3

```
// More arithmetic expressions

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int a = 25;
    int b = 2;
    int result;
    float c = 25.0;
    float d = 2.0;

    NSLog (@"6 + a / 5 * b = %i", 6 + a / 5 * b);
    NSLog (@"a / b * b = %i", a / b * b);
    NSLog (@"a / c * d = %f", c / d * d);
    NSLog (@"a - a = %i", -a);

    [pool drain];
    return 0;
}
```

### 程序 4.3 输出

```
6 + a / 5 * b = 16
a / b * b = 24
c / d * d = 25.000000
-a = -25
```

我们在前三条语句中 `int` 与 `a`、`b` 和 `result` 的声明之间插入了额外的空格，以对齐每个变量的声明。这有助于使程序更易读。你可能还注意到，在迄今为止展示的每个程序中，每个运算符周围都放置了空格。这同样不是必需的，仅出于美观原因而这样做。一般来说，只要允许放置单个空格的地方，几乎都可以添加额外的空格。如果由此产生的程序更易读，多按几次空格键是值得的。

程序 4.3 中第一个 `NSLog` 调用中的表达式加强了运算符优先级的概念。该表达式的求值过程如下：

- 1. 因为除法的优先级高于加法，所以先将 `a` 的值（25）除以 5。这得到中间结果 5。
- 2. 因为乘法的优先级也高于加法，所以中间结果 5 接下来乘以 2（即 `b` 的值），得到新的中间结果 10。
- 3. 最后，执行 6 和 10 的加法，得到最终结果 16。

第二个 `NSLog` 语句引入了一个新的转折。你可能会期望将 `a` 除以 `b` 然后再乘以 `b` 会返回 `a` 的值（已设置为 25）。但情况似乎并非如此，输出显示为 24。计算机在过程中丢失了一位吗？非常不可能。事实是，这个表达式是使用整数运算求值的。

如果回头看变量 a 和 b 的声明，你会回忆起两者都声明为 int 类型。每当表达式中要求求值的项由两个整数组成时，Objective-C 系统就会使用整数运算执行操作。在这种情况下，数字的所有小数部分都会丢失。因此，当 a 的值除以 b 的值，即 25 除以 2 时，你得到的中间结果是 12，而不是你可能期望的 12.5。将这个中间结果乘以 2 得到最终结果 24，从而解释了“丢失”的数字。

从程序 4.3 中倒数第二个 NSLog 语句可以看出，如果使用浮点值而不是整数执行相同的操作，你将得到预期的结果。

是否使用 float 变量还是 int 变量，应根据变量的预期用途来决定。如果不需要任何小数位，请使用整数变量——生成的程序将更高效——也就是说，在许多计算机上运行速度更快。另一方面，如果你需要小数位精度，选择就很明确。你随后必须回答的唯一问题是使用 float 还是 double。这个问题的答案取决于你要处理的数字所需的精度以及它们的大小。

在最后一个示例中，变量 a 的值通过使用一元减运算符语句被取反，该运算符作用于单个值，与作用于两个值的二元运算符不同。减号实际上有双重作用：作为二元运算符，它用于减去两个值；作为一元运算符，它用于对值取反。

一元减运算符的优先级高于所有其他算术运算符，除了优先级相同的一元加运算符（+）。因此，下面的表达式会导致 -a 与 b 相乘：
c = -a * b;

再次，你将在附录 B 中找到一个表，总结了各种运算符及其优先级。

### 取模运算符

本章要介绍的最后一个算术运算符是取模运算符，用百分号（%）表示。尝试通过分析程序 4.4 的输出来确定该运算符的工作原理。

### 程序 4.4

```
// The modulus operator

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int a = 25, b = 5, c = 10, d = 7;

    NSLog (@"a % b = %i", a % b);
    NSLog (@"a % c = %i", a % c);
    NSLog (@"a % d = %i", a % d);
    NSLog (@"a / d * d + a % d = %i", a / d * d + a % d);

    [pool drain];
    return 0;
}
```

### 程序 4.4 输出

```
a % b = 0
a % c = 5
a % d = 4
a / d * d + a % d = 25
```

请注意 main 内部在单个语句中定义并初始化变量 a、b、c 和 d 的语句。

如你所知，NSLog 使用紧跟在百分号后面的字符来确定如何打印其下一个参数。但是，如果紧跟在后面的是另一个百分号，NSLog 例程会将其视为你确实打算显示百分号的指示，并在程序输出的适当位置插入一个。

如果你得出结论，取模运算符 % 的功能是给出第一个值除以第二个值的余数，那么你是正确的。在第一个示例中，25 除以 5 后的余数显示为 0。如果将 25 除以 10，你得到的余数是 5，如第二行输出所示。将 25 除以 7 得到的余数是 4，如第三行输出所示。

现在让我们将注意力转向最后一条语句中求值的最后一个算术表达式。你会回想起，在 Objective-C 中，两个整数值之间的任何操作都使用整数运算执行。因此，两个整数值相除产生的任何余数都会被简单地丢弃。如表达式 a / d 所示，将 25 除以 7 得到的中间结果是 3。将此值乘以 d 的值（7）得到中间结果 21。最后，如表达式 a % d 所示，加上 a 除以 d 的余数，得到最终结果 25。这个值与变量 a 的值相同并非巧合。一般来说，这个表达式始终等于 a 的值，当然，前提是 a 和 b 都是整数值：

```
a / b * b + a % b
```

事实上，取模运算符 % 定义为仅适用于整数值。

就优先级而言，取模运算符的优先级与乘法和除法运算符相同。这当然意味着，例如这样的表达式

```
table + value % TABLE_SIZE
```

将被求值为

```
table + (value % TABLE_SIZE)
```





## 第 4 章 数据类型和表达式

### 整数和浮点数转换

要有效地开发 Objective-C 程序，你必须了解 Objective-C 中用于浮点数和整数值隐式转换的规则。程序 4.5 演示了数值数据类型之间的一些简单转换。

### 程序 4.5

```
// Basic conversions in Objective-C

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    float   f1 = 123.125, f2;
    int     i1, i2 = -150;
    int     mask = 0xF;

    i1 = f1;        // floating to integer conversion
    NSLog (@"f1 assigned to an int produces %i", i1);

    f2 = i2;        // integer to floating conversion
    NSLog (@"i2 assigned to a float produces %f", f2);

    f1 = i2 / 100;  // integer divided by integer
    NSLog (@"i2 divided by 100 produces %f", f1);

    f2 = i2 / 100.0;  // integer divided by a float
    NSLog (@"i2 divided by 100.0 produces %f", f2);

    f2 = (float) i2 / 100;  // type cast operator
    NSLog (@"(float) i2 / 100 produces %f", f2);

    [pool drain];
    return 0;
}
```

### 程序 4.5 输出

f1 赋给 int 产生 123
i2 赋给 float 产生 -150.000000
i2 除以 100 产生 -1.000000
i2 除以 100.0 产生 -1.500000
(float) i2 / 100 产生 -1.500000

在 Objective-C 中，每当将浮点数值赋给整数变量时，数字的小数部分都会被截断。因此，在前面的程序中，当 f1 的值赋给 i1 时，数字 123.125 被截断，这意味着只有其整数部分（即 123）被存储在 i1 中。程序输出的第一行验证了这一点。

将整数变量赋给浮点变量不会改变数字的值，系统只是转换该值并将其存储在浮点变量中。程序输出的第二行验证了 i2（-150）的值已被正确转换并存储在浮点变量 f2 中。

程序输出的接下来两行说明了在形成算术表达式时需要记住的两点。第一点与整数运算有关，我们在本章中已经讨论过。每当表达式中的两个操作数都是整数时（这也适用于短整型、无符号整型和长整型），运算都遵循整数运算规则。因此，除法运算产生的任何小数部分都会被丢弃，即使结果被赋给浮点变量（如我们在程序中所做的那样）。当整数变量 i2 被整数常量 100 除时，系统将其作为整数除法执行。因此，-150 除以 100 的结果是 -1，这就是存储在浮点变量 f1 中的值。

前面程序中进行的下一次除法涉及一个整数变量和一个浮点常量。在 Objective-C 中，如果两个值中有任何一个是浮点变量或常量，则两个值之间的任何操作都作为浮点操作执行。因此，当 i2 的值除以 100.0 时，系统将除法视为浮点除法并产生 -1.5 的结果，该结果被赋给浮点变量 f2。

### 类型转换运算符

你已经看到，在声明和定义方法时，将类型括在一组括号内用于声明返回类型和参数类型。当在表达式中使用时，它服务于不同的目的。

程序 4.5 中最后一次除法的输出（如下所示）介绍了类型转换运算符：

```
f2 = (float) i2 / 100; // type cast operator
```

类型转换运算符的效果是将变量 i2 的值转换为 float 类型，以便对表达式求值。该运算符绝不会永久影响变量 i2 的值；它是一个一元运算符，其行为与其他一元运算符相同，就像表达式 -a 对变量 a 的值没有永久影响一样，表达式 (float) a 也没有。

类型转换运算符的优先级高于所有算术运算符，除了单目减号和单目加号。当然，如果需要，你始终可以在表达式中使用括号来强制按任何所需顺序对项求值。

作为类型转换运算符用法的另一个示例，表达式

```
(int) 29.55 + (int) 21.99
```

在 Objective-C 中求值为

```
29 + 21
```

因为将浮点值转换为整数的效果是截断浮点数值。类型转换表达式

```
(float) 6 / (float) 4
```

产生 1.5 的结果，以下表达式也是如此：

```
(float) 6 / 4
```

类型转换运算符常用于将泛型 id 类型的对象强制转换为特定类的对象。例如，以下行将 id 变量 myNumber 的值转换为 Fraction 对象：

```
id myNumber;
Fraction *myFraction;
...
myFraction = (Fraction *) myNumber;
```

转换的结果被赋给 Fraction 变量 myFraction。

### 赋值运算符

Objective-C 语言允许你使用以下通用格式将算术运算符与赋值运算符组合：

```
op=
```

在此格式中，op 可以是任何算术运算符，包括 +、-、*、/ 或 %。此外，op 还可以是后面讨论的用于移位和掩码的任何位运算符。

考虑以下语句：

```
count += 10;
```

所谓“加等”运算符 += 的效果是将运算符右侧的表达式加到运算符左侧的表达式上，并将结果存回运算符左侧的变量中。因此，前面的语句等效于以下语句：

```
count = count + 10;
```

以下表达式使用“减等”赋值运算符从 counter 的值中减去 5：

```
counter -= 5
```

它等效于以下表达式：

```
counter = counter - 5
```

这是一个稍微复杂一点的表达式：

```
a /= b + c
```

它将 a 除以等号右侧出现的任何内容——或者 b 和 c 的和——并将结果存储在 a 中。加法首先执行，因为加法运算符的优先级高于赋值运算符。事实上，除了逗号运算符之外的所有运算符的优先级都高于赋值运算符，而所有赋值运算符的优先级都相同。

在这种情况下，该表达式与以下表达式相同：

```
a = a / (b + c);
```

使用赋值运算符的动机有三点。首先，程序语句变得更容易编写，因为运算符左侧出现的内容不需要在右侧重复。第二，生成的表达式通常更易于阅读。第三，使用这些运算符可以使程序执行速度更快，因为编译器有时可以生成更少的代码来求值表达式。

### 计算器类

现在是时候定义一个新类了。我们将创建一个计算器类，这是一个简单的四则运算计算器，可用于对数字进行加法、乘法、减法和除法。与普通计算器类似，这个计算器必须跟踪运行总数，通常称为 *累加器*。因此，方法必须允许你将累加器设置为特定值、清除它（或将其设置为零），并在完成时检索其值。程序 4.6 包含新类定义和一个测试程序，供你试用计算器。

### 程序 4.6

```
// Implement a Calculator class

#import <Foundation/Foundation.h>

@interface Calculator: NSObject
{
    double accumulator;
}

// accumulator methods
-(void) setAccumulator: (double) value;
-(void) clear;
-(double) accumulator;

// arithmetic methods
-(void) add: (double) value;
-(void) subtract: (double) value;
-(void) multiply: (double) value;
-(void) divide: (double) value;
@end

@implementation Calculator
-(void) setAccumulator: (double) value
{


## 第 4 章 数据类型和表达式

```
}
    accumulator = value;
}

-(void) clear
{
    accumulator = 0;
}

-(double) accumulator
{
    return accumulator;
}

-(void) add: (double) value
{
    accumulator += value;
}

-(void) subtract: (double) value
{
    accumulator -= value;
}

-(void) multiply: (double) value
{
    accumulator *= value;
}

-(void) divide: (double) value
{
    accumulator /= value;
}

@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    deskCalc = [[Calculator alloc] init];

    [deskCalc clear];
    [deskCalc setAccumulator: 100.0];
    [deskCalc add: 200.0];
    [deskCalc divide: 15.0];
    [deskCalc subtract: 10.0];
    [deskCalc multiply: 3];
    NSLog (@"The result is %g", [deskCalc accumulator]);
    [deskCalc release];

    [pool drain];
    return 0;
}
```

### 程序 4.6 输出

结果是 50

计算器类只有一个实例变量，即一个双精度值，用于保存累加器的值。方法定义本身非常直截了当。

注意调用 multiply 方法的消息：

```
[deskCalc multiply: 5];
```

方法的参数是整数，但该方法期望一个双精度值。这里没有问题，因为传递给方法的数值参数会自动转换以匹配预期的类型。multiply: 期望一个双精度值，因此当函数被调用时，整数值 5 会自动转换为双精度浮点值。尽管会发生这种自动转换，但在调用方法时提供正确的参数类型是更好的编程实践。

请注意，与 Fraction 类不同，在 Fraction 类中你可能会处理许多不同的分数，而在你的程序中，你可能只想使用一个计算器对象。然而，定义一个新类来简化对该对象的操作仍然是有意义的。某个时候，你可能想为计算器添加一个图形前端，以便用户可以实际点击屏幕上的按钮，就像你可能在系统或手机上安装的计算器应用程序一样。

在接下来的几个练习中，你会发现，定义计算器类的一个额外好处在于它易于扩展。

### 位运算符

Objective-C 语言中的各种运算符用于处理数字内部的特定位。表 4.2 列出了这些运算符。

### 表 4.2 位运算符

| 符号 | 操作 |
|------|------|
| `&` | 按位与 |
| `\|` | 按位包含或 |
| `^` | 按位异或 |
| `~` | 按位取反 |
| `<<` | 左移 |
| `>>` | 右移 |

表 4.2 中列出的所有运算符，除了按位取反运算符 (~) 之外，都是二元运算符，因此接受两个操作数。位操作可以对任何类型的整数值执行，但不能对浮点值执行。

### 按位与运算符

当两个值进行与运算时，这些值的二进制表示会逐位比较。每个对应的位，如果在第一个值中是 1 且在第二个值中也是 1，则在结果的相应位位置产生 1；其他情况产生 0。如果 b1 和 b2 表示两个操作数的相应位，则下表（称为真值表）显示了 b1 与 b2 进行与运算的结果，适用于 b1 和 b2 的所有可能值。

| b1 | b2 | b1 & b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

例如，如果 w1 和 w2 被定义为 short int 类型，并且 w1 设置为十六进制 15，w2 设置为十六进制 0c，则以下 C 语句将值 0x04 赋给 w3：

```
w3 = w1 & w2;
```

通过将 w1、w2 和 w3 的值视为二进制数，可以更容易地看出这一点。假设你正在处理 16 位的 short int 大小：

```
w1 0000 0000 0001 0101 & 0x15
w2 0000 0000 0000 1100 & 0x0c
-----------------------------
w3 0000 0000 0000 0100 0x04
```

按位与运算经常用于掩码操作。也就是说，该运算符可以用于轻松地将数据项的特定位设置为 0。例如，以下语句将 w1 与常数 3 按位与的结果赋给 w3：

```
w3 = w1 & 3;
```

这会将 w3 中除了最右边 2 位之外的所有位设置为 0，并保留 w1 的最右边 2 位。

与 Objective-C 中所有二元算术运算符一样，二元位运算符也可以通过添加等号用作赋值运算符。因此，语句

```
word &= 15;
```

将执行与以下语句相同的功能：

```
word = word & 15;
```

并会将 word 中除了最右边 4 位之外的所有位设置为 0。

### 按位包含或运算符

在 Objective-C 中，当两个值进行按位包含或运算时，这两个值的二进制表示再次逐位比较。这次，每个在第一个值中是 1 或在第二个值中是 1 的位，都会在结果的相应位中产生 1。包含或运算符的真值表如下所示。

| b1 | b2 | `b1 | b2` |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

所以，如果 `w1` 是一个等于十六进制 19 的 `short int`，而 `w2` 是一个等于十六进制 6a 的 `short int`，那么 `w1` 和 `w2` 的按位包含或运算将产生十六进制 7b 的结果，如下所示：

| w1 | 0000 0000 0001 1001 | 0x19 |
|---|---|---|
| w2 | 0000 0000 0110 1010 | 0x6a |
| | 0000 0000 0111 1011 | 0x7b |

按位包含或运算（常简称为按位或运算）用于将字的一些指定位设置为 1。例如，以下语句将 `w1` 的三个最右位设置为 1，无论执行操作前这些位的状态如何。

```
w1 = w1 | 07;
```

当然，你也可以在语句中使用特殊的赋值运算符，如下面的语句所示：

```
w1 |= 07;
```

说明包含或运算符用法的程序示例将放在后面介绍。

### 按位异或运算符

按位异或运算符（通常称为 XOR 运算符）的工作原理如下：对于两个操作数的相应位，如果其中一位是 1，但不是两位都是 1，则结果的相应位是 1；否则，它是 0。该运算符的真值表如下所示。

| b1 | b2 | b1 ^ b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

如果 w1 和 w2 分别设置为十六进制 5e 和 d6，那么 w1 与 w2 异或的结果将是十六进制 e8，如下所示：

```
w1 0000 0000 0101 1110 0x5e
w2 0000 0000 1101 0110 ^ 0xd6
--------------------------------
0000 0000 1110 1000 0xe8
```

### 按位取反运算符

按位取反运算符是一个一元运算符，其效果只是“翻转”其操作数的位。操作数中每个为 1 的位都会变为 0，每个为 0 的位都会变为 1。这里仅为了完整性提供真值表。

| b1 | ~b1 |
|---|---|
| 0 | 1 |
| 1 | 0 |

如果 w1 是一个 16 位长的 short int，并设置为十六进制 a52f，则对此值取按位补码将产生十六进制 5ab0 的结果：

```
w1 1010 0101 0010 1111 0xa52f
~w1 0101 1010 1101 0000 0x5ab0
```

按位取反运算符在你不知道操作中所处理的数量的精确位大小时很有用，它的使用可以帮助使程序不那么依赖于特定的整数数据类型大小。例如，要将名为 w1 的 int 的低位设置为 0，你可以将 w1 与一个由全 1 组成、只有最右边一位为 0 的 int 进行与运算。因此，像下面这样的 C 语句在整数由 32 位表示的机器上工作正常：

```
w1 &= 0xFFFFFFFE;
```

如果你用下面的语句替换前面的语句，w1 将在任何机器上与正确的值进行与运算：

```
w1 &= ~1;
```

这是因为 1 的按位补码将被计算，并将由尽可能多的最左边 1 位组成，以填充 int 的大小（在 32 位整数系统中为 31 个最左边位）。

现在是时候展示一个实际的程序示例，说明各种位运算符的用法（参见程序 4.7）。

### 程序 4.7

```
// Bitwise operators illustrated
```

```
#import <Foundation/Foundation.h>
```



## 程序 4.7 输出

```
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    unsigned int w1 = 0xA0A0A0A0, w2 = 0xFFFFF000,
    w3 = 0x00007777;
    NSLog (@"%x %x %x", w1, w2, w1 | w2);
    NSLog (@"%x %x %x", ~w1, ~w2, ~w3);
    NSLog (@"%x %x %x", w1 | w2, w1 & w2, w1 | w2 | w3);
    NSLog (@"%x %x", w1 | w2 & w3, w1 & w2 | ~w3);
    NSLog (@"%x %x", ~(w1 & ~w2), ~(w1 | ~w2));
    [pool drain];
    return 0;
}
```

```
aaa0000 ffffda00 55fa0a00
55f55f55 ffff ffff8888
0 aaa0 ffff????
aaaaaaaa 55555555
ffff0000 aaaaaaaa
```

通过逐一分析程序 4.7 中的每个运算，验证你是否理解结果是如何得出的。

在第四个 NSLog 调用中，需要注意的是，按位与运算符的优先级高于按位或运算符，因为这一事实会影响表达式的结果值。关于运算符优先级的摘要，请参见附录 B。

第五个 NSLog 调用说明了德摩根定律：~(~a & ~b) 等价于 a | b，而 ~(~a | ~b) 等于 a & b。程序中紧接着的一系列语句验证了交换运算的工作方式，如在关于异或运算符的章节中所讨论。

### 左移运算符

对一个值执行左移操作时，该值中的位会被实际向左移动。与此操作相关的是要移动的位数（位位置）。通过数据项的高位移出的位会丢失，而 0 总是通过值的低位移入。所以如果 w1 等于 3，则表达式

```
w1 = w1 << 1;
```

也可以表示为

```
w1 <<= 1;
```

将导致 3 向左移动一位，从而将 6 赋值给 w1：

```
w1 ... 0000 0011 0x03
w1 << 1 ... 0000 0110 0x06
```

<< 运算符左侧的操作数是要移动的值，而右侧的操作数是要移动的位位数。如果我们再将 w1 向左移动一位，将得到十六进制 0C：

```
w1 ... 0000 0110 0x06
w1 << 1 ... 0000 1100 0x0C
```

### 右移运算符

正如其名称所暗示的，右移运算符 >> 将一个值的位向右移动。从值的低位移出的位会丢失。对无符号值进行右移时，左侧（即通过高位）总是移入 0。对于有符号值，左侧移入的内容取决于被移动值的符号，以及该操作在你的计算机系统上的实现方式。如果符号位为 0（表示值为正），则无论使用何种机器，都会移入 0。但是，如果符号位为 1，在某些机器上会移入 1，而在其他机器上会移入 0。前一种操作称为算术右移，而后一种称为逻辑右移。

> 注意
> 
> 切勿假设系统实现的是算术右移还是逻辑右移。对有符号值进行右移的程序，在一个系统上可能运行正确，但在另一个系统上可能因这种假设而失败。

如果 w1 是一个用 32 位表示的 unsigned int，且 w1 设置为十六进制 F77BE22，那么使用语句将 w1 向右移动一位

```
w1 >>= 1;
```

将把 w1 设置为十六进制 0x7BBF711，如下所示：

```
w1 1111 0111 1011 0111 1110 1110 0010 0010 0xF77BE22
w1 >> 1 0111 1011 1011 0111 1110 1110 0010 0001 0x7BBF711
```

如果 w1 被声明为（有符号）short int，则在某些计算机上会产生相同的结果；而在其他计算机上，如果该操作作为算术右移执行，结果将是 FBFBF711。

需要注意的是，如果尝试将一个值向左或向右移动的位数大于或等于数据项大小的位数，Objective-C 语言不会产生定义的结果。例如，在以 32 位表示整数的机器上，将整数向左或向右移动 32 位或更多位，并不能保证在程序中产生定义的结果。你还应该注意，如果将值移动负数位，结果同样是未定义的。

### 类型：_Bool、_Complex 和 _Imaginary

在离开本章之前，我们应该提及语言中的另外三种类型：_Bool，用于处理布尔值（即 0 或 1）；_Complex 和 _Imaginary，分别用于处理复数和虚数。

Objective-C 程序员倾向于使用 BOOL 数据类型而非 _Bool 来在程序中处理布尔值。这种“数据类型”实际上本身并不是一种数据类型，而是 char 数据类型的另一个名称。这是通过语言的特殊 typedef 关键字完成的，该关键字在第 10 章“变量和数据类型进阶”中有所描述。

### 练习

- 1. 以下哪些是无效常量？为什么？
  
  23.456 0x10.5 0X0GI
  0001 0xFFFP 123L
  0xab05 00.001 -597.25
  123_5e2 .001 144
  89e7 08.70 112778
  9996 -12E-12 07777
  1234uL 1.29E-7 15,000
  1.234L 197u 1000
  0xABCDEFUL 0xabcu +123

- 2. 编写一个程序，使用以下公式将 27° 从华氏度（F）转换为摄氏度（C）：
  C = (F – 32) / 1.8

- 3. 你预期以下程序的输出是什么？

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    char c, d;
    c = 'a';
    d = c;
    NSLog (@"d = %c", d);
    [pool drain];
    return 0;
}
```

- 4. 编写一个程序来计算下面所示多项式的值：
  
  3x^3 - 5x + 6
  当 x = 2.55 时

- 5. 编写一个程序来计算以下表达式并显示结果（记住使用指数格式显示结果）：
  
  (3.31 x 10^-8 x 2.01 x 10^-7) / (7.16 x 10^4 + 2.01 x 10^-8)

- 6. 复数是包含两个分量的数：实部和虚部。如果 a 是实分量，b 是虚分量，则使用以下表示法来表示该数：
  a + b i
  
  编写一个 Objective-C 程序，定义一个名为 Complex 的新类。遵循为 Fraction 类建立的范式，为新类定义以下方法：
  
  ```
  - (void) setReal: (double) a;
  - (void) setImaginary: (double) b;
  - (void) print; // display as a + bi
  - (double) real;
  - (double) imaginary;
  ```
  
  编写一个测试程序来测试你的新类和方法。

- 7. 假设你正在开发一个用于操作图形对象的例程库。首先定义一个名为 Rectangle 的新类。目前，只需跟踪矩形的宽度和高度。开发方法来设置矩形的宽度和高度，检索这些值，并计算矩形的面积和周长。假设这些矩形对象描述的是积分网格上的矩形，例如计算机屏幕。在这种情况下，假设矩形的宽度和高度是整数值。
  
  以下是 Rectangle 类的 @interface 部分：
  
  ```
  @interface Rectangle: NSObject
  {
  int width;
  int height;
  }
  
  - (void) setWidth: (int) w;
  - (void) setHeight: (int) h;
  - (int) width;
  - (int) height;
  - (int) area;
  - (int) perimeter;
  @end
  ```
  
  编写实现部分和一个测试程序来测试你的新类和方法。

- 8. 修改程序 4.6 中的 add、subtract、multiply 和 divide 方法，使其返回累加器的值。测试新方法。

- 9. 完成练习 8 后，将以下方法添加到计算器类并测试它们：

```
-(double) changeSign; // change sign of accumulator
-(double) reciprocal; // 1/accumulator
-(double) xSquared; // accumulator squared
```

- 10. 为程序 4.6 中的计算器类添加内存功能。实现以下方法声明并测试它们：

```
-(double) memoryClear; // clear memory
-(double) memoryStore; // set memory to accumulator
-(double) memoryRecall; // set accumulator to memory
-(double) memoryAdd; // add accumulator to memory
-(double) memorySubtract; // subtract accumulator from memory
```

每个方法都应返回累加器的值。




## 5 程序循环

在 Objective-C 中，可以用多种方式反复执行一段代码。这些循环功能是本章的主题，包括以下内容：

- for 语句
- while 语句
- do 语句

我们从一个简单的例子开始：计数。

如果你要把 15 颗弹珠排列成三角形，你会得到一种可能如图 5.1 所示的排列。

![](img/baa6a987bf81f56f303131b940ee64a8_87_0.png)

图 5.1 三角形排列示例

三角形的第一行包含一颗弹珠，第二行包含两颗弹珠，依此类推。一般来说，形成包含 n 行的三角形所需的弹珠数量将是 1 到 n 的整数之和。这个和被称为三角数。

如果从 1 开始，第四个三角数将是连续整数 1 + (1 + 2) + (1 + 2 + 3) + ... 之和，即 10。

假设你想编写一个程序，在终端上计算并显示第八个三角数的值。显然，你可以轻松地在脑海中计算出这个数字，但为了讨论起见，让我们假设你想用 Objective-C 编写一个程序来执行此任务。程序 5.1 说明了这样的程序。

### 程序 5.1

```
#import <Foundation/Foundation.h>

// Program to calculate the eighth triangular number

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int triangularNumber;

    triangularNumber = 1 + 2 + 3 + 4 + 5 + 6 + 7 + 8;

    NSLog (@"The eighth triangular number is %i", triangularNumber);

    [pool drain];
    return 0;
}
```

### 程序 5.1 输出

第八个三角数是 36

程序 5.1 的技术对于计算相对较小的三角数效果很好，但如果你需要找到第 200 个三角数的值，例如，会发生什么呢？显然，修改程序 5.1 以显式相加 1 到 200 的所有整数将是非常乏味的。幸运的是，有一种更简单的方法。

计算机的基本属性之一是其重复执行一组语句的能力。这些循环功能使程序员能够开发包含重复过程的简洁程序，否则这些过程可能需要数千甚至数百万个程序语句才能执行。Objective-C 语言包含三个用于程序循环的程序语句。

### for 语句

让我们看看一个使用 for 语句的程序。程序 5.2 的目的是计算第 200 个三角数。看看你能否确定 for 语句的工作原理。

### 程序 5.2

```
// Program to calculate the 200th triangular number
// Introduction of the for statement

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int n, triangularNumber;

    triangularNumber = 0;

    for ( n = 1; n <= 200; n = n + 1 )
        triangularNumber += n;

    NSLog (@"The 200th triangular number is %i", triangularNumber);

    [pool drain];

    return 0;
}
```

### 程序 5.2 输出

第 200 个三角数是 20100

对程序 5.2 需要一些解释。用于计算第 200 个三角数的方法实际上与之前程序中用于计算第 8 个三角数的方法相同：将 1 到 200 的整数相加。

在到达 for 语句之前，变量 triangularNumber 被设置为 0。一般来说，你需要在程序中使用所有变量之前将其初始化为某个值（就像你的对象一样）。正如你稍后将学到的，某些类型的变量会被赋予默认初始值，但最好不要依赖这些默认值，你应该无论如何都设置它们。

for 语句使你可以避免显式编写 1 到 200 的每个整数。从某种意义上说，此语句会为你生成这些数字。

for 语句的一般格式如下：

```
for ( init_expression; loop_condition; loop_expression )
    program statement
```

括号内的三个表达式——init_expression、loop_condition 和 loop_expression——为程序循环设置环境。紧随其后的程序语句（当然，由分号终止）可以是任何有效的 Objective-C 程序语句，并构成循环体。此语句将执行 for 语句中设置的参数所指定的次数。

for 语句的第一个组件，标记为 init_expression，用于在循环开始前设置初始值。在程序 5.2 中，for 语句的这部分用于将 n 的初始值设置为 1。如你所见，赋值是表达式的有效形式。

for 语句的第二个组件指定循环继续所需的条件。换句话说，只要满足此条件，循环就会继续。再次参考程序 5.2，for 的 loop_condition 由以下关系表达式指定：

n <= 200

此表达式可读作“n 小于或等于 200”。“小于或等于”运算符（即小于字符 [<] 后紧跟等号 [=]）只是 Objective-C 编程语言中提供的几个关系运算符之一。这些运算符用于测试特定条件。如果条件满足，测试答案为是（或 TRUE）；如果条件不满足，则为否（或 FALSE）。

表 5.1 列出了 Objective-C 中可用的所有关系运算符。

| 运算符 | 含义 | 示例 |
|---|---|---|
| == | 等于 | count == 10 |
| != | 不等于 | flag != DONE |
| < | 小于 | a < b |
| <= | 小于或等于 | low <= high |
| > | 大于 | points > POINT_MAX |
| >= | 大于或等于 | j >= 0 |

关系运算符的优先级低于所有算术运算符。这意味着，例如，表达式

```
a < b + c
```

将被求值为

```
a < (b + c)
```

这正是你所期望的。如果 a 的值小于 b + c 的值，则为 TRUE，否则为 FALSE。

特别注意“等于”运算符 (==)，不要将其用法与赋值运算符 (=) 混淆。表达式

```
a == 2
```

测试 a 的值是否等于 2，而表达式

```
a = 2
```

将数字 2 赋给变量 a。

使用哪个关系运算符取决于所进行的特定测试，在某些情况下，还取决于你的个人偏好。例如，关系表达式

```
n < 200
```

可以等价地表示为

```
n < 201
```

回到前面的示例，构成 for 循环主体的程序语句—triangularNumber += n;—会重复执行，只要关系测试的结果为 TRUE，或者在此例中，只要 n 的值小于或等于 200。此程序语句的效果是将 n 的值加到 triangularNumber 的值上。

当 loop_condition 不再满足时，程序执行将继续于紧随 for 循环之后的程序语句。在此程序中，循环终止后，执行将继续于 NSLog 语句。

for 语句的最后一个组件包含一个表达式，该表达式在每次执行循环体后求值。在程序 5.2 中，此 loop_expression 将 1 加到 n 的值上。因此，在 n 的值被加到 triangularNumber 的值之后，n 的值每次增加 1，其范围从 1 到 201。

值得注意的是，n 达到的最后一个值 201 没有被加到 triangularNumber 的值中，因为一旦循环条件不再满足（或一旦 n 等于 201），循环就会终止。

总之，for 语句的执行过程如下：

- 1. 求值初始表达式。此表达式通常设置一个在循环内使用的变量，通常称为索引变量，并将其设置为某个初始值（例如 0 或 1）。
- 2. 求值循环条件。如果条件不满足（表达式为 FALSE），则循环立即终止。执行继续于紧随循环之后的程序语句。
- 3. 执行构成循环体的程序语句。
- 4. 求值循环表达式。此表达式通常用于更改索引变量的值，通常是向其加 1 或从中减 1。
- 5. 返回步骤 2。

请记住，循环条件在进入循环时立即求值，在循环体执行一次之前。还要记住，不要在循环末尾的右括号后加分号，因为这会立即结束循环。

程序 5.2 在实现其最终目标的过程中实际上会生成前 200 个三角数，因此生成这些数字的表格可能不错。但是，为了节省空间，让我们假设您只想打印前 10 个三角数的表格。程序 5.3 执行此任务。

### 程序 5.3

```
// Program to generate a table of triangular numbers

#import <Foundation/Foundation.h>
```




## 第 5 章 程序循环

```
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int     n, triangularNumber;

    NSLog (@"TABLE OF TRIANGULAR NUMBERS\n");
    NSLog (@" n   Sum from 1 to n\n");
    NSLog (@"---   ---------------------");

    triangularNumber = 0;

    for ( n = 1; n <= 10; ++n ) {
        triangularNumber += n;
        NSLog (@" %2i          %i", n, triangularNumber);
    }

    [pool drain];
    return 0;
}
```

### 程序 5.3 的输出

| n | 1 到 n 的和 |
|---|---|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |
| 6 | 21 |
| 7 | 28 |
| 8 | 36 |
| 9 | 45 |
| 10 | 55 |

在程序 5.3 中，前三个 NSLog 语句的目的仅仅是提供一个通用标题，并标记输出的列。

显示适当的标题后，程序计算前 10 个三角数。变量 n 用于计算当前正在求和的数字（从 1 到 n），变量 triangularNumber 用于存储三角数 n 的值。

for 语句的执行首先将变量 n 的值设置为 1。如前所述，紧跟在 for 语句之后的程序语句构成了程序循环体。但是，如果你想重复执行的不是单个程序语句，而是一组程序语句，该怎么办呢？可以通过将所有此类程序语句括在一对花括号内来实现。然后，系统将这组（或块）语句视为一个整体。一般来说，在 Objective-C 程序中允许使用单个语句的任何地方，都可以使用语句块，只要记得将块括在一对花括号内即可。

因此，在程序 5.3 中，将 n 加到 triangularNumber 值中的表达式以及紧随其后的 NSLog 语句共同构成了程序循环体。请特别注意程序语句的缩进方式。乍一看，你可以轻松确定哪些语句属于 for 循环。你还应该注意，程序员使用不同的编码风格；有些人更喜欢以这种方式编写循环：

```
for ( n = 1; n <= 10; ++n )
{
    triangularNumber = n;
    NSLog (@"%i %i", n, triangularNumber);
}
```

在这里，左花括号放在 for 语句的下一行。这纯粹是个人喜好问题，对程序没有任何影响。

下一个三角数是通过将 n 的值加到前一个三角数上来计算的。第一次执行 for 循环时，前一个三角数为 0，因此当 n 等于 1 时，triangularNumber 的新值就是 n 的值，即 1。然后显示 n 和 triangularNumber 的值，并在格式字符串中插入适当数量的空格，以确保两个变量的值对齐在相应的列标题下。

由于循环体现已执行，接下来将对循环表达式求值。然而，这个 for 语句中的表达式看起来有点奇怪。你肯定是打错了字，本想插入 n = n + 1，而不是这个看起来古怪的表达式：

```
++n
```

但是 ++n 实际上是一个完全有效的 Objective-C 表达式。它在 Objective-C 编程语言中引入了一个新的（相当独特）运算符：递增运算符。双加号（即递增运算符）的功能是给其操作数加 1。在程序中，加 1 是如此常见的操作，以至于专门为此创建了一个运算符。因此，表达式 ++n 等价于表达式 n = n + 1。乍一看，n = n + 1 可能更易读，但你很快就会习惯这个运算符的功能，甚至学会欣赏它的简洁性。

当然，任何提供用于加 1 的递增运算符的编程语言，如果没有相应的用于减 1 的运算符，就不算完整。如你所料，这个运算符的名字是递减运算符，由双减号表示。因此，在 Objective-C 中读作

```
bean_counter = bean_counter - 1
```

可以使用递减运算符等价地表示为：

```
--bean_counter
```

有些程序员更喜欢将 ++ 或 -- 放在变量名之后，例如 n++ 或 bean_counter--。这是可以接受的，属于个人偏好问题。

你可能已经注意到，程序 5.3 输出的最后一行没有对齐。你可以通过用以下 NSLog 语句替换程序 5.3 中的相应语句来纠正这个小问题：

```
NSLog (@"%2i %i", n, triangularNumber);
```

为了验证此更改解决了问题，以下是修改后的程序（称为程序 5.3A）的输出。

### 程序 5.3A 的输出

三角数表

| n | 1 到 n 的和 |
|---|---|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |
| 6 | 21 |
| 7 | 28 |
| 8 | 36 |
| 9 | 45 |
| 10 | 55 |

对 NSLog 语句所做的主要更改是包含字段宽度说明。字符 %2i 不仅告诉 NSLog 例程你想在该特定位置显示整数值，还告诉它要显示的整数在显示中应至少占用两列。任何通常占用少于两列的整数（即整数 0–9）都将显示带前导空格。这称为右对齐。因此，通过使用 %2i 的字段宽度说明，你保证至少将使用两列来显示 n 的值；你还确保 triangularNumber 的值将对齐。

### 键盘输入

程序 5.2 计算第 200 个三角数，仅此而已。如果你想计算第 50 个或第 100 个三角数呢？如果是这种情况，你将不得不修改程序，使 for 循环执行正确的次数。你还必须更改 NSLog 语句以显示正确的消息。

一个更简单的解决方案可能是让程序以某种方式询问你想计算哪个三角数。然后，在你给出答案后，程序可以计算所需的三角数。你可以通过使用一个名为 scanf 的例程来实现这样的解决方案。scanf 例程在概念上与 NSLog 例程类似。NSLog 例程用于显示值，而 scanf 例程的目的是使程序员能够将值输入到程序中。当然，如果你正在编写使用图形用户界面（UI）的 Objective-C 程序，例如 Cocoa 或 iPhone 应用程序，那么你可能根本不会在程序中使用 NSLog 或 scanf。

程序 5.7 询问用户应计算哪个三角数，计算该数字，然后显示结果。

### 程序 5.4

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int n, number, triangularNumber;

    NSLog (@"What triangular number do you want?");
    scanf ("%i", &number);

    triangularNumber = 0;

    for ( n = 1; n <= number; ++n )
        triangularNumber += n;

    NSLog (@"Triangular number %i is %i", number, triangularNumber);

    [pool drain];
    return 0;
}
```

在以下程序输出中，用户输入的数字（100）设置为粗体，以便与程序显示的输出区分开来。

### 程序 5.4 的输出

你想要哪个三角数？
100
三角数 100 是 5050

根据输出，用户输入了数字 100。然后程序计算了第 100 个三角数，并在终端上显示了结果 5050。例如，如果用户想计算那些特定的三角数，他或她也同样可以轻松输入数字 10 或 30。

程序 5.4 中的第一个 NSLog 语句用于提示用户输入一个数字。当然，提醒用户要输入什么总是件好事。消息打印后，将调用 scanf 例程。传递给 scanf 的第一个参数是格式字符串，它不以 @ 字符开头。与 NSLog 不同，NSLog 的第一个参数始终是 NSString 对象，而传递给 scanf 的第一个参数是 C 风格字符串。如前所述，C 风格字符串前面没有 @ 字符。

格式字符串告诉 scanf 要从控制台（或终端窗口，如果你使用终端应用程序编译程序）读取哪些类型的值。与 NSLog 一样，%i 字符用于指定整数值。

传递给 scanf 例程的第二个参数指定存储用户输入值的位置。在这种情况下，变量 number 前面的字符是必要的。不过，不用担心它在这里的功能。我们将在讨论第 13 章“理解 C 语言特性”中详细讨论这个字符，它实际上是一个运算符。

根据前面的讨论，你现在可以看到，程序 5.4 中的 scanf 调用指定要读取一个整数值并将其存储到变量 number 中。这个值表示用户想要计算的特定三角数。

用户输入这个数字（并按键盘上的 Enter 键以表示数字输入完成）后，程序计算请求的三角数。这与程序 5.2 的做法相同；唯一的区别是，不再使用 200 作为限制，而是使用 number 作为限制。

计算所需的三角数后，将显示结果。程序执行随后完成。

### 嵌套 for 循环

程序 5.4 让用户可以灵活地让程序计算任何所需的三角数。但是，假设用户有一个包含五个三角数的列表需要计算？在这种情况下，用户可以简单地执行五次程序，每次输入列表中要计算的下一个三角数。

实现相同目标的另一种方法，就学习 Objective-C 而言，是一种更有趣的方法，即让程序来处理这种情况。

可以通过在程序中插入一个循环来重复整个计算系列五次来实现这一点。你可以使用 for 语句设置这样的循环。程序 5.5 及其相关输出说明了这种技术。

### 程序 5.5

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
```




```
int n, number, triangularNumber, counter;

for ( counter = 1; counter <= 5; ++counter ) {
    NSLog(@"What triangular number do you want?");
    scanf("%i", &number);

    triangularNumber = 0;

    for ( n = 1; n <= number; ++n )
        triangularNumber += n;

    NSLog(@"Triangular number %i is %i", number, triangularNumber);
}

[pool drain];

return 0;
}
```

### 程序 5.5 输出

```
What triangular number do you want?
12
Triangular number 12 is 78
What triangular number do you want?
25
Triangular number 25 is 325
What triangular number do you want?
50
Triangular number 50 is 1275
What triangular number do you want?
75
Triangular number 75 is 2850
What triangular number do you want?
83
Triangular number 83 is 3486
```

该程序包含两层 for 语句。最外层的 for 语句如下：

```
for ( counter = 1; counter <= 5; ++counter )
```

## 第 5 章 程序循环

这指定程序循环将被精确执行五次。counter 的值最初设置为 1，并每次递增 1，直到它不再小于或等于 5（换句话说，直到它达到 6）。

与之前的程序示例不同，变量 counter 在程序的其他任何地方都没有被使用。它的功能仅作为 for 语句中的循环计数器。尽管如此，因为它是一个变量，你必须在程序中声明它。

程序循环实际上由所有剩余的程序语句组成，如大括号所示。如果你将其概念化为以下形式，你可能更容易理解这个程序的运行方式：

```
For 5 times
{
    Get the number from the user.
    Calculate the requested triangular number.
    Display the results.
}
```

前面提到的循环部分（即“计算所请求的三角数”）实际上包括将变量 triangularNumber 的值设置为 0，加上计算三角数的 for 循环。因此，一个 for 语句实际上包含在另一个 for 语句中。这在 Objective-C 中是完全有效的，嵌套可以继续到任何所需的层次。

在处理更复杂的程序结构（例如嵌套 for 语句）时，正确使用缩进变得更加关键。乍一看，你可以轻松确定哪些语句包含在每个 for 语句中。

### for 循环变体

在结束对 for 循环的讨论之前，我们应该提及构成此循环时允许的一些语法变体。在编写 for 循环时，你可能会发现你希望在循环开始前初始化多个变量，或者也许你希望在每次循环中求值多个表达式。你可以在 for 循环的任何字段中包含多个表达式，只要用逗号分隔这些表达式即可。例如，在以下开始的 for 语句中

```
for ( i = 0, j = 0; i < 10; ++i )
```

i 的值设置为 0，j 的值设置为 0，在循环开始前。两个表达式 i = 0 和 j = 0 之间用逗号分隔，两个表达式都被视为循环 init_expression 字段的一部分。另一个示例是，以下开始的 for 循环

```
for ( i = 0, j = 100; i < 10; ++i, j -= 10 )
```

设置两个索引变量：i 和 j，在循环开始前分别初始化为 0 和 100。每次循环体执行后，i 的值递增 1，j 的值递减 10。

正如你可能需要在 for 语句的特定字段中包含多个表达式一样，你也可能需要从语句中省略一个或多个字段。你可以简单地省略所需的字段，并用分号标记其位置来实现这一点。for 语句中省略字段的最常见应用是不需要求值初始表达式时。在这种情况下，你可以简单地将 init_expression 字段留空，只要仍然包含分号即可：

```
for ( ; j <= 100; ++j )
{ ... }
```

如果 j 在进入循环前已被设置为某个初始值，则可能会使用此语句。

省略其 looping_condition 字段的 for 循环实际上设置了一个无限循环——即理论上将永远执行的循环。只要使用其他手段退出循环（例如执行 return、break 或 goto 语句，如本书后面所述），就可以使用这样的循环。

你也可以在 for 循环的初始表达式中定义变量。这是使用我们过去定义变量的典型方式完成的。例如，以下可用于设置一个 for 循环，其中整数变量 counter 既被定义又初始化为值 1，如下所示：

```
for ( int counter = 1; counter <= 5; ++counter )
```

变量 counter 仅在 for 循环执行期间可用（它被称为局部变量），不能在循环外访问。另一个示例是，以下 for 循环定义两个整数变量并相应地设置它们的值：

```
for ( int n = 1, triangularNumber = 0; n <= 200; ++n )
triangularNumber += n;
```

最后一个循环变体，即对对象集合执行所谓的快速枚举，将在第 15 章“数字、字符串和集合”中详细描述。

### while 语句

while 语句进一步扩展了 Objective-C 语言的循环功能库。此常用结构的语法如下：

```
while ( expression )
program statement
```

括号内指定的表达式将被求值。如果表达式求值的结果为 TRUE，则立即执行紧随其后的程序语句。执行此语句（或语句，如果用大括号括起来）后，再次求值 expression。如果求值结果为 TRUE，则再次执行程序语句。此过程持续进行，直到 expression 最终求值为 FALSE，此时循环终止。程序执行随后继续执行紧随 program statement 之后的语句。

作为其用法的示例，以下程序设置了一个 while 循环，该循环仅从 1 计数到 5。

### 程序 5.6

```
// This program introduces the while statement

#import <Foundation/Foundation.h>

#import <stdio.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int count = 1;

    while ( count <= 5 ) {
        NSLog (@"%i", count);
        ++count;
    }

    [pool drain];

    return 0;
}
```

### 程序 5.6 输出

```
1
2
3
4
5
```

程序最初将 count 的值设置为 1；然后开始执行 while 循环。因为 count 的值小于或等于 5，所以执行紧随其后的语句。大括号将 NSLog 语句和递增 count 的语句都定义为 while 循环的主体。从程序的输出中，你可以看到该循环执行五次，或者直到 count 的值达到 5。

你可能从这个程序中意识到，你可以很容易地使用 for 语句来完成相同的任务。事实上，for 语句始终可以翻译成等效的 while 语句，反之亦然。例如，一般的 for 语句

```
for ( init_expression; loop_condition; loop_expression )
```

program statement

可以等效地表示为 while 语句的形式，如下：

```
init_expression;
while ( loop_condition )
{
    program statement
    loop_expression;
}
```

当你熟悉 while 语句的使用后，你将更好地了解在什么情况下使用 while 语句更合理，以及在什么情况下应该使用 for 语句。一般来说，执行预定次数的循环是实现为 for 语句的首选候选。此外，如果初始表达式、循环表达式和循环条件都涉及同一个变量，那么 for 语句可能是正确的选择。

下一个程序提供了 while 语句使用的另一个示例。该程序计算两个整数值的最大公约数。两个整数的最大公约数（我们将其简称为 gcd）是能均匀整除这两个整数的最大整数值。例如，10 和 15 的 gcd 是 5，因为 5 是能均匀整除 10 和 15 的最大整数。

一种可用于求得两个任意整数最大公约数的过程或算法，基于欧几里得在公元前 300 年左右最初开发的过程。它可以陈述如下：

- **问题：** 找出两个非负整数 u 和 v 的最大公约数。
- **步骤 1：** 如果 v 等于 0，则我们完成，最大公约数等于 u。
- **步骤 2：** 计算 temp = u % v, u = v, v = temp，并返回步骤 1。

不要担心之前算法的工作细节——只需深信不疑即可。我们在这里更关注开发一个查找最大公约数的程序，而不是分析算法的工作原理。

在将查找最大公约数问题的解决方案用算法表达后，开发计算机程序变得简单得多。对算法步骤的分析表明，只要 v 的值不等于 0，步骤 2 就会重复执行。这一认识导致使用 while 语句在 Objective-C 中自然地实现此算法。

程序 5.7 查找用户输入的两个非负整数值的最大公约数。

### 程序 5.7

```
// This program finds the greatest common divisor
// of two nonnegative integer values

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])


```
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    unsigned int u, v, temp;

    NSLog (@"Please type in two nonnegative integers.");
    scanf ("%u %u", &u, &v);

    while ( v != 0 ) {
        temp = u % v;
        u = v;
        v = temp;
    }

    NSLog (@"Their greatest common divisor is %u", u);

    [pool drain];

    return 0;
}
```

### 程序 5.7 输出

请输入两个非负整数。
150 35
它们的最大公约数是 5

### 程序 5.7 输出（重运行）

请输入两个非负整数。
1026 540
它们的最大公约数是 54

将两个整数值输入并存储在变量 u 和 v 中（使用 %u 格式字符读取无符号整数值）后，程序进入 while 循环以计算它们的最大公约数。退出 while 循环后，表示 v 和 u 原始值的最大公约数的 u 的值将伴随适当消息显示出来。

在第 7 章“更多关于类”中，当你重新处理分数时，将再次使用查找最大公约数的算法。

为了说明下一个程序中 while 语句的用法，让我们考虑从终端输入的整数的数字反转任务。例如，如果用户输入数字 1234，程序应反转该数字的数字并显示结果 4321。

> 注意
> 使用 NSLog 调用会导致每个数字在输出的单独行上显示。熟悉 printf 函数的 C 程序员可以改用该例程，以使数字连续显示。

### while 语句

要编写这样的程序，你首先必须想出一个完成所述任务的算法。通常，分析你自己解决问题的方法会得出一个算法。对于反转数字数字的任务，解决方案可以简单地表述为“从右到左依次读取数字的数字”。你可以通过开发一个过程来让计算机程序依次读取数字的数字，该过程从最右边的数字开始，依次隔离或提取数字的每个数字。提取的数字可以作为反转数字的下一个数字，依次在终端上显示。

你可以通过取整数除以 10 后的余数来从整数中提取最右边的数字。例如，1234 % 10 给出值 4，即 1234 的最右边数字，也是反转数字的第一个数字。（请记住，模运算符给出一个整数除以另一个整数的余数。）如果你先将数字除以 10，并记住整数除法的工作方式，则可以使用相同的过程来获取数字的下一个数字。因此，1234 / 10 给出结果 123，而 123 % 10 给出 3，即反转数字的下一个数字。

你可以继续此过程，直到提取了最后一个数字。在一般情况下，当最后一次整数除以 10 的结果为 0 时，你知道数字的最后一个数字已被提取。

程序 5.8 提示用户输入一个数字，然后继续显示该数字从最右边到最左边的数字。

```
Program 5.8

// Program to reverse the digits of a number

#import <Foundation/Foundation.h>

int main (int argc, char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int number, right_digit;

    NSLog (@"Enter your number:");
    scanf ("%i", &number);

    while ( number != 0 ) {
        right_digit = number % 10;
        NSLog (@"%i", right_digit);
        number /= 10;
    }

    [pool drain];

    return 0;
}
```

## 程序 5.8 输出

```
Enter your number.
13579
9
7
5
3
1
```

### do 语句

本章迄今讨论的两个循环结构都在循环执行前测试条件。因此，如果条件不满足，循环体可能永远不会执行。在开发程序时，你有时希望在循环结束时而不是在开始时进行测试。自然，Objective-C 语言提供了一种特殊的语言结构来处理这种情况，称为 do 语句。该语句的语法如下：

```
do
    program statement
while ( expression );
```

do 语句的执行过程如下：首先执行程序语句。接下来，计算括号内的表达式。如果计算表达式的结果为 TRUE，则循环继续，并再次执行程序语句。只要表达式的计算结果继续为 TRUE，就会反复执行程序语句。当表达式的计算结果证明为 FALSE 时，循环终止，程序中的下一条语句按正常顺序执行。

do 语句只是 while 语句的一种置换，将循环条件放在循环末尾而不是开头。

程序 5.8 使用 while 语句来反转数字的数字。回到该程序，并尝试确定如果用户输入 0 而不是 13579 会发生什么。while 语句的循环将永远不会执行，并且不会显示任何输出。如果你使用 do 语句而不是 while 语句，则可以确保程序循环至少执行一次，从而保证在所有情况下都显示至少一个数字。程序 5.9 说明了 do 语句的用法。

```
// Program to reverse the digits of a number
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int number, right_digit;

    NSLog (@"Enter your number.");
    scanf ("%i", &number);

    do
    {
        right_digit = number % 10;
        NSLog (@"%i", right_digit);
        number /= 10;
    }
    while ( number != 0 );

    [pool drain];
    return 0;
}
```

### 程序 5.9 输出

请输入你的数字。
155
5
3
1

### 程序 5.9 输出（重运行）

请输入你的数字。
0
0

从程序的输出可以看出，当 0 被输入程序时，程序正确显示数字 0。

### break 语句

有时在执行循环时，你希望一旦发生某个条件就立即离开循环——例如，也许你检测到错误条件或过早到达数据末尾。你可以为此目的使用 break 语句。执行 break 语句会导致程序立即退出它正在执行的循环，无论是 for、while 还是 do 循环。循环中的后续语句被跳过，循环执行终止。执行继续执行循环后面的任何语句。

如果在一组嵌套循环中执行 break，则仅终止执行 break 的最内层循环。

break 语句的格式只是关键字 break 后跟一个分号，如下所示：

```
break;
```

### continue 语句

continue 语句与 break 语句类似，但它不会导致循环终止。在执行 continue 语句的点上，continue 语句之后直到循环结束的任何语句都被跳过。否则，循环执行照常继续。

continue 语句最常用于根据某些条件绕过循环内的一组语句，但否则继续执行循环。continue 语句的格式如下：

```
continue;
```

在你非常熟悉编写程序循环并优雅地退出它们之前，请不要使用 break 或 continue 语句。这些语句太容易被滥用，可能导致难以跟踪的程序。

### 摘要

现在你已经熟悉了 Objective-C 语言提供的所有基本循环结构，你准备好学习另一类语言语句了，这类语句使你能够在程序执行期间做出决策。下一章将详细描述这些决策功能。

### 练习

- 1. 编写一个程序，生成并显示 n 和 n² 的表格，n 的整数值范围从 1 到 10。确保打印适当的列标题。
- 2. 对于任何整数值 n，三角数也可以通过以下公式生成：triangularNumber = n (n + 1) / 2 例如，第 10 个三角数 55 可以通过将 10 作为 n 的值代入前面的公式来计算。编写一个程序，使用前面的公式生成三角数表。让程序生成 5 到 50 之间的每第五个三角数（即，5、10、15、...、50）。
- 3. 整数 n 的阶乘，写作 n!，是连续整数 1 到 n 的乘积。例如，5 的阶乘计算如下：5! = 5 x 4 x 3 x 2 x 1 = 120 编写一个程序，生成并打印前 10 个阶乘的表格。





## 练习

- 4. 在字段宽度说明前放置一个减号会导致字段左对齐显示。用下面的 NSLog 语句替换程序 5.2 中的相应语句，运行程序，并比较两个程序产生的输出：

```
NSLog(@"%+2i %i", n, triangularNumber);
```

- 5. 程序 5.5 只允许用户输入五个不同的数字。修改该程序，以便用户可以输入要计算的三角数的数量。

- 6. 将程序 5.2 到 5.5 重写，将所有 for 语句的使用替换为等效的 while 语句。运行每个程序以验证两个结果是否相同。

- 7. 如果在程序 5.8 中输入一个负数会发生什么？试试看。

- 8. 编写一个程序，计算整数各位数字之和。例如，数字 2155 的各位数字之和是 2 + 1 + 5 + 5，即 13。程序应接受用户输入的任意整数。

## 6 做出决策

任何编程语言的基本特征之一是其做出决策的能力。在执行循环语句以确定何时终止循环时，会做出决策。Objective-C 编程语言还提供了几种其他决策构造，本章将介绍：

- if 语句
- switch 语句
- 条件运算符

### if 语句

Objective-C 编程语言以一种名为 `if` 语句的语言构造形式提供了通用的决策能力。此语句的一般格式如下：

```
if ( expression )
program statement
```

想象一下，你可以将诸如“如果不下雨，我就去游泳”这样的语句翻译成 Objective-C 语言。使用 `if` 语句的先前格式，这在 Objective-C 中可能“写作”如下：

```
if ( it is not raining )
I will go swimming
```

`if` 语句用于根据指定条件规定程序语句（或如果用大括号括起来的多个语句）的执行。如果不下雨，我就去游泳。同样，在程序语句

```
if ( count > MAXIMUM_SONGS )
[playlist addExceeded];
```

中，`maxExceeded` 消息仅在 `count` 的值大于 `MAXIMUM_SONGS` 的值时发送给 `playlist`；否则，它将被忽略。

## 100 第 6 章：做出决策

一个实际的程序示例将有助于深入理解这一点。假设你想编写一个程序，接受从键盘输入的整数，然后显示该整数的绝对值。计算整数绝对值的简单方法是：如果数字小于零，则对其取负。前一句中的“如果小于零”这句话表明程序必须做出决策。可以通过使用 if 语句来影响此决策，如下面的程序所示。

### 程序 6.1

```
// Calculate the absolute value of an integer

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int number;

    NSLog(@"Type in your number: ");
    scanf ("%i", &number);

    if ( number < 0 )
        number = -number;

    NSLog(@"The absolute value is %i", number);

    [pool drain];

    return 0;
}
```

### 程序 6.1 输出

请输入您的数字：
-100
绝对值是 100

### 程序 6.1 输出（重新运行）

请输入您的数字：
2000
绝对值是 2000

该程序运行了两次以验证其运行正常。当然，你可能希望多运行几次以获得更高的信心，从而确保它确实工作正确，但至少你知道你已经检查了程序决策的两种可能结果。

在向用户显示一条消息并将输入的整数值存储在 number 之后，程序测试 number 的值以查看它是否小于零。如果是，则执行以下 if 语句，该语句对 number 的值取负。如果 number 的值不小于零，则自动跳过此程序语句。（如果它已经是正数，你就不想对其取负。）然后程序显示 number 的绝对值，程序执行结束。

让我们看看另一个使用 if 语句的程序。我们将向 Fraction 类添加一个名为 convertToNum 的方法。该方法将提供以实数表示的分数值。换句话说，它将分子除以分母，并将结果作为双精度值返回。因此，如果你有分数 1/2，你希望该方法返回值 0.5。

此类方法的声明可能如下所示：

```
-(double) convertToNum;
```

编写其定义的方法如下：

```
-(double) convertToNum
{
    return numerator / denominator;
}
```

嗯，不完全是。按此定义，该方法实际上有两个严重问题。你能发现它们吗？第一个问题与算术转换有关。回想一下，numerator 和 denominator 都是整数变量。那么当你除以两个整数时会发生什么？没错，它是作为整数除法执行的！如果你想转换分数 1/2，前面的代码会给你零。这可以通过使用类型转换运算符在除法发生之前将一个或两个操作数转换为浮点值来轻松纠正：

```
(double) numerator / denominator
```

回想一下该运算符的相对较高优先级，在除法发生之前，numerator 的值首先转换为 double。此外，你不需要转换分母，因为算术转换规则会为你处理这一点。此方法的第二个问题是，你应该检查除以零的情况（你应该始终检查这一点！）。调用此方法的人可能无意中忘记设置分数的分母，或者可能将分数的分母设置为零，你不希望程序异常终止。

convertToNum 方法的修改版本如下所示：

```
-(double) convertToNum
{
    if (denominator == 0)
        return (double) numerator / denominator;
    else
        return 0.0;
}
```

我们任意决定，如果分数的分母为零，则返回 0.0。还有其他选项可用（例如打印错误消息、抛出异常等），但我们不会在此深入探讨。让我们在程序 6.2 中使用这个新方法。

### 程序 6.2

```objective-c
#import <Foundation/Foundation.h>

@interface Fraction: NSObject
{
    int numerator;
    int denominator;
}

-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
-(int) numerator;
-(int) denominator;
-(double) convertToNum;
@end

@implementation Fraction
-(void) print
{
    NSLog(@"%i/%i ", numerator, denominator);
}

-(void) setNumerator: (int) n
{
    numerator = n;
}

-(void) setDenominator: (int) d
{
    denominator = d;
}

-(int) numerator
{
    return numerator;
}

-(int) denominator
{
    return denominator;
}
-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return 0.0;
}
@end

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];

    [aFraction setNumerator: 1]; // 1st fraction is 1/4
    [aFraction setDenominator: 4];

    [aFraction print];
    NSLog(@" = ");
    NSLog(@"%g", [aFraction convertToNum]);

    [bFraction print]; // never assigned a value
    NSLog(@" = ");
    NSLog(@"%g", [bFraction convertToNum]);

    [aFraction release];
    [bFraction release];

    [pool drain];

    return 0;
}
```

### 程序 6.2 输出

1/4
=
0.25
0/0
=
0



将 aFraction 设置为 1/4 后，程序使用 convertToNum 方法将分数转换为小数值。然后将该值显示为 0.25。

在第二种情况下，bFraction 的值未被显式设置，因此其分子和分母被初始化为零，这是实例变量的默认值。这解释了 print 方法的结果。它还导致 convertToNum 方法内部的 if 语句返回值 0，如输出所示。

### if-else 构造

如果有人问你某个特定数字是奇数还是偶数，你很可能会通过检查该数字的最后一位来做出判断。如果这位数字是 0、2、4、6 或 8，你会毫不犹豫地说明该数字是偶数。否则，你会声称该数字是奇数。

计算机判断某个特定数字是奇数还是偶数的更简单方法，不是通过检查该数字的最后一位是否为 0、2、4、6 或 8，而是简单地判断该数字是否能被 2 整除。如果是，则该数字是偶数；否则，它是奇数。

你已经看到过取模运算符 % 如何用于计算一个整数除以另一个整数的余数。这使得它成为判断整数是否能被 2 整除的理想运算符。如果除以 2 后的余数为 0，则它是偶数；否则，它是奇数。

现在让我们编写一个程序，判断用户输入的整数值是奇数还是偶数，然后在终端显示相应的消息——参见程序 6.3。

## 程序 6.3

```
// Program to determine if a number is even or odd

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int number_to_test, remainder;

    NSLog (@"Enter your number to be tested: ");
    scanf ("%i", &number_to_test);

    remainder = number_to_test % 2;

    if ( remainder == 0 )
        NSLog (@"The number is even.");
    if ( remainder != 0 )
        NSLog (@"The number is odd.");

    [pool drain];
    return 0;
}
```

### 程序 6.3 输出

输入要测试的数字：
2455
该数字是奇数。

### 程序 6.3 输出（重新运行）

输入要测试的数字：
1210
该数字是偶数。

输入数字后，计算除以 2 后的余数。第一个 if 语句测试该余数的值，看它是否等于零。如果是，则显示消息“该数字是偶数”。

第二个 if 语句测试余数是否不等于零，如果是，则显示一条声明该数字是奇数的消息。

每当第一个 if 语句成功时，第二个必然失败，反之亦然。如果你还记得本节开头关于奇偶数的讨论，我们说过如果一个数能被 2 整除，则它是偶数；否则，它是奇数。

在编写程序时，经常需要这种“else”概念，因此几乎所有现代编程语言都提供一种特殊的构造来处理这种情况。在 Objective-C 中，这被称为 if-else 构造，其一般格式如下：

```
if ( expression )
    program statement 1
else
    program statement 2
```

if-else 实际上只是 if 语句一般格式的扩展。如果表达式求值结果为 TRUE，则执行紧随其后的程序语句 1；否则，执行程序语句 2。无论哪种情况，都会执行程序语句 1 或程序语句 2，但不会两者都执行。

你可以将 if-else 语句融入之前的程序中，用一个 if-else 语句替换两个 if 语句。你将看到这种新的程序构造实际上在某种程度上有助于降低程序的复杂性，并提高其可读性。

### 程序 6.4

```
// Determine if a number is even or odd (Ver. 2)

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int  number_to_test, remainder;

    NSLog (@"Enter your number to be tested:");
    scanf ("%i", &number_to_test);

    remainder = number_to_test % 2;

    if ( remainder == 0 )
        NSLog (@"The number is even.");
    else
        NSLog (@"The number is odd.");

    [pool drain];
    return 0;
}
```

### 程序 6.4 输出

输入要测试的数字：
1234
该数字是偶数。

### 程序 6.4 输出（重新运行）

输入要测试的数字：
6551
该数字是奇数。

不要忘记，双等号 (==) 是相等性测试，而单等号是赋值运算符。忘记这一点并不小心在 if 语句中使用赋值运算符，可能会带来很多麻烦。

### 复合关系测试

本章迄今为止你使用的 if 语句建立了两个数字之间的简单关系测试。程序 6.1 将 number 的值与零进行比较，而程序 6.2 将分数的分母与零进行比较。有时，如果不是必要的话，建立更复杂的测试是可取的。例如，假设你想统计考试成绩在 70 到 79 之间（包含两端）的成绩数量。在这种情况下，你希望将成绩值不仅与一个限制进行比较，而是与两个限制 70 和 79 进行比较，以确保它在指定范围内。

Objective-C 语言提供了执行此类复合关系测试所需的机制。复合关系测试只是一个或多个简单关系测试，通过逻辑 AND 或逻辑 OR 运算符连接而成。这些运算符分别由字符对 && 和 ||（两个竖线字符）表示。例如，以下 Objective-C 语句仅在 grade 的值大于或等于 70 且小于或等于 79 时才会使 grades_70_to_79 的值加 1：

```
if ( grade >= 70 && grade <= 79 )
    ++grades_70_to_79;
```

类似地，以下语句会在 index 小于 0 或大于 99 时导致执行 NSLog 语句：

```
if ( index < 0 || index > 99 )
    NSLog (@"Error - Index out of range");
```

复合运算符可用于在 Objective-C 中形成极其复杂的表达式。Objective-C 语言赋予程序员在形成表达式时的最大灵活性，但这种灵活性是程序员经常滥用的一种能力。更简单的表达式几乎总是更易于阅读和调试。

在形成复合关系表达式时，应大量使用括号以帮助表达式的可读性，并避免因为对表达式中运算符优先级的错误假设而惹上麻烦。（&& 运算符的优先级低于任何算术或关系运算符，但高于 || 运算符。）空格也有助于提高表达式的可读性。在 && 和 || 运算符周围额外添加空格，可以在视觉上将这些运算符与它们连接的表达式区分开来。

为了在实际程序示例中说明复合关系测试的用法，让我们编写一个程序来测试一年是否为闰年。我们都知道，如果一年能被 4 整除，则它是闰年。然而，你可能没有意识到，能被 100 整除的年份不是闰年，除非它也能被 400 整除。

试着思考一下你会如何为这种条件设置测试。首先，你可以计算年份除以 4、100 和 400 后的余数，并将这些值分别赋给命名适当的变量，例如 rem_4、rem_100 和 rem_400。然后，你可以测试这些变量，以确定是否满足闰年的所需条件。

如果我们重新表述之前对闰年的定义，可以说，如果一年能被 4 整除但不能被 100 整除，或者能被 400 整除，则它是闰年。停下来片刻，思考这句话，并向自己验证它与先前陈述的定义是等价的。现在我们已经以这种方式重新表述了定义


## 第 6 章：做出决策

术语，将其转换为程序语句就变得相对简单，如下所示：

```
if ( (rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
    NSLog (@"It's a leap year.");
```

以下子表达式周围的括号不是必需的：

```
rem_4 == 0 && rem_100 != 0
```

这是因为表达式无论如何都会以这种方式求值：请记住，&& 的优先级高于 ||。

事实上，在这个特定示例中，以下测试同样有效：

```
if ( rem_4 == 0 && ( rem_100 == 0 || rem_400 == 0 ) )
```

如果在测试前添加一些语句来声明变量并使用户能够从终端输入年份，你最终会得到一个程序，用于确定年份是否为闰年，如程序 6.5 所示。

### 程序 6.5

```
// This program determines if a year is a leap year

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int  year, rem_4, rem_100, rem_400;

    NSLog (@"Enter the year to be tested: ");
    scanf ("%i", &year);

    rem_4   = year % 4;
    rem_100 = year % 100;
    rem_400 = year % 400;

    if ( rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
        NSLog (@"It's a leap year.");
    else
        NSLog (@"Nope, it's not a leap year.");

    [pool drain];

    return 0;
}
```

### 程序 6.5 输出

输入要测试的年份：
1955
不，这不是闰年。

### 程序 6.5 输出（重新运行）

```
Enter the year to be tested:
2000
It's a leap year.
```

### 程序 6.5 输出（重新运行）

```
Enter the year to be tested:
1800
Nope, it's not a leap year.
```

之前的示例使用了一个不是闰年的年份，因为它不能被 4 整除（1955），一个是闰年的年份，因为它能被 400 整除（2000），以及一个不是闰年的年份，因为它能被 100 整除但不能被 400 整除（1800）。为了完成测试用例的运行，你还应该尝试一个能被 4 整除但不能被 100 整除的年份。这留作练习由你完成。

我们提到，Objective-C 为程序员在形成表达式时提供了极大的灵活性。例如，在之前的程序中，你不必计算中间结果 rem_4、rem_100 和 rem_400——你可以直接在 if 语句中执行计算，如下所示：

```
if ( ( year % 4 == 0 && year % 100 != 0 ) || year % 400 == 0 )
```

使用空格来分隔各个运算符仍然使前面的表达式可读。如果你决定忽略这一点并删除不必要的括号组，你可能会得到一个如下所示的表达式：

```
if (year%4==0&&year%100!=0)||year%400==0)
```

这个表达式完全有效，而且，信不信由你，它与紧随其后的表达式执行完全相同。显然，这些额外的空格在很大程度上有助于我们理解复杂的表达式。

### 嵌套 if 语句

在讨论 if 语句的一般格式时，我们指出，如果括号内表达式的求值结果为真，则会执行紧随其后的语句。这个程序语句完全可以是另一个 if 语句，如下面的语句所示：

```
if ( [chessGame isOver] == NO )
if ( [chessGame whoseTurn] == YOU )
[chessGame yourMove];
```

如果向 chessGame 发送 isOver 消息返回的值为 NO，则会执行以下语句；而该语句本身又是另一个 if 语句。这个 if 语句将 whoseTurn 方法返回的值与 YOU 进行比较。如果两个值相等，则向 chessGame 对象发送 yourMove 消息。因此，只有在游戏未结束且轮到你行动时，才会发送 yourMove 消息。事实上，这个语句也可以使用复合关系运算符以等价的方式表述，如下所示：

```
if ( [chessGame isOver] == NO || [chessGame whoseTurn] == YOU )
    [chessGame yourMove];
```

嵌套 if 语句的一个更实际示例可能涉及向前面的示例添加 else 子句，如下所示：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame myMove];
```

执行此语句的过程与之前描述的一样。但是，如果游戏未结束且不是你的回合，则会执行 else 子句。这会向 chessGame 发送 myMove 消息。如果游戏结束，则会跳过随后的整个 if 语句，包括其关联的 else 子句。

请注意，else 子句与测试 whoseTurn 方法返回值的 if 语句相关联，而不是与测试游戏是否结束的 if 语句相关联。一般规则是，else 子句始终与最后一个不包含 else 的 if 语句相关联。

你可以更进一步，向前面示例中最外层的 if 语句添加一个 else 子句。如果游戏结束，则会执行这个 else 子句：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame myMove];
else
    [chessGame finish];
```

当然，即使你使用缩进来指示你认为语句在 Objective-C 语言中将如何被解释，它也不一定总是与系统实际解释语句的方式一致。例如，从前面的示例中删除第一个 else 子句，不会导致语句按其格式所示的方式被解释：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
else
    [chessGame finish];
```

相反，该语句将按以下方式解释：

```
if ( [chessGame isOver] == NO )
if ( [chessGame whoseTurn] == YOU )
    [chessGame yourMove];
else
    [chessGame finish];
```

这是因为 else 子句与最后一个未匹配的 if 相关联。当最内层的 if 不包含 else 但外层的 if 包含 else 时，你可以使用大括号来强制不同的关联。大括号的作用是结束 if 语句。因此，以下语句可以达到预期效果：

```
if ( [chessGame isOver] == NO ) {
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
}
else
    [chessGame finish];
```

### else if 构造

你已经看到，当需要针对两个可能条件进行测试时——要么数字是偶数，要么是奇数；要么年份是闰年，要么不是——else 语句就会发挥作用。但是，你需要做出的编程决策并不总是如此非黑即白。考虑编写一个程序的任务：如果用户输入的数字小于零，则显示 –1；如果数字等于零，则显示 0；如果数字大于零，则显示 1。（这实际上是通常所说的符号函数的一个实现。）显然，在这种情况下，你必须进行三次测试来确定输入的数字是负数、零还是正数。简单的 if-else 构造无法实现。当然，在这种情况下，你可以始终使用三个独立的 if 语句，但这种解决方案并不总是有效——尤其是当测试不是互斥的时候。

你可以通过在 else 子句中添加一个 if 语句来处理刚才描述的情况。我们提到，else 后面跟随的语句可以是任何有效的 Objective-C 程序语句，那么为什么不能是另一个 if 呢？因此，在一般情况下，你可以编写如下内容：

```
if ( expression 1 )
    program statement 1
else if ( expression 2 )
    program statement 2
else
    program statement 3
```

这实际上将 if 语句从二值逻辑决策扩展到了三值逻辑决策。你可以继续按照刚才所示的方式向 else 子句添加 if 语句，从而有效地将决策扩展到 n 值逻辑决策。




## 112 第 6 章：做出决策

前面的结构使用非常频繁，因此通常被称为 else if 结构，并且其格式通常与之前所示的不同：

```
if ( expression 1 )
    program statement 1
else if ( expression 2 )
    program statement 2
else
    program statement 3
```

后一种格式化方法提高了语句的可读性，并使得正在进行三向决策更加清晰。

下一个程序通过实现前面讨论过的 sign 函数，说明了 else if 结构的用法。

## 程序 6.6

```
// Program to implement the sign function

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int number, sign;

    NSLog (@"Please type in a number: ");
    scanf ("%i", &number);

    if ( number < 0 )
        sign = -1;
    else if ( number == 0 )
        sign = 0;
    else       // Must be positive
        sign = 1;

    NSLog (@"Sign = %i", sign);
    [pool drain];
    return 0;
}
```

## 程序 6.6 输出

请输入一个数字：
1121
Sign = 1

## 程序 6.6 输出 (重新运行)

-158
Sign = -1

## 程序 6.6 输出 (重新运行)

请输入一个数字：
0
Sign = 0

如果输入的数字小于零，则 sign 被赋值为 -1；如果数字等于零，则 sign 被赋值为 0；否则，数字必须大于零，因此 sign 被赋值为 1。

下一个程序分析从终端输入的字符，并将其分类为字母字符（a–z 或 A–Z）、数字（0–9）或特殊字符（其他任何字符）。要从终端读取单个字符，在 scanf 调用中使用格式字符 %c。

## 程序 6.7

```
// Program to categorize a single character
// that is entered from the keyboard

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    char        c;

    NSLog (@"Enter a single character:");
    scanf ("%c", &c);

    if ( ( c >= 'a'  &&  c <= 'z' )  ||  ( c >= 'A'  &&  c <= 'Z' ) )
        NSLog (@"It's an alphabetic character.");
    else if ( c >= '0'  &&  c <= '9' )
        NSLog (@"It's a digit.");
    else
        NSLog (@"It's a special character.");

    [pool drain];

    return 0;
}
```

## 程序 6.7 输出

请输入一个字符：
&
它是一个特殊字符。

## 程序 6.7 输出 (重新运行)

请输入一个字符：
8
它是一个数字。

## 程序 6.7 输出 (重新运行)

请输入一个字符：
B
它是一个字母字符。

读取字符后进行的第一个测试是确定 char 变量 c 是否为字母字符。这是通过测试字符是小写字母还是大写字母来完成的。前一个测试由以下表达式进行：

```
( c >= 'a' && c <= 'z' )
```

如果 c 在字符 'a' 到 'z' 的范围内，则该表达式为 TRUE；也就是说，如果 c 是小写字母。后一个测试由以下表达式进行：

```
( c >= 'A' && c <= 'Z' )
```

如果 c 在字符 'A' 到 'Z' 的范围内，则该表达式为 TRUE；也就是说，如果 c 是大写字母。这些测试适用于以称为 ASCII 的格式在机器内部存储字符的计算机系统。

如果变量 c 是字母字符，则第一个 if 测试成功，并显示消息 "它是一个字母字符。"。如果测试失败，则执行 else if 子句。该子句确定字符是否为数字。请注意，此测试将字符 c 与字符 '0' 和 '9' 进行比较，而不是与整数 0 和 9 进行比较。这是因为从终端读取了一个字符，而字符 '0' 到 '9' 与数字 0–9 不同。事实上，在 ASCII 中，字符 '0' 在内部表示为数字 48，字符 '1' 表示为数字 49，以此类推。

如果 c 是数字字符，则显示短语 "它是一个数字。"。否则，如果 c 不是字母且不是数字，则执行最终的 else 子句并在终端显示短语 "它是一个特殊字符。"。程序执行随后完成。

请注意，尽管这里使用 scanf 仅读取单个字符，但键入字符后仍必须按 Enter 键将输入发送到程序。一般来说，每当从终端读取数据时，程序在按下 Enter 键之前都看不到行上键入的任何数据。

### if 语句

假设在下一个示例中，您想要编写一个允许用户键入以下形式的简单表达式的程序：数字 运算符 数字

该程序将求值表达式并在终端显示结果。您希望识别的运算符是加法、减法、乘法和除法的常规运算符。这里使用第 4 章“数据类型和表达式”中程序 4.6 的计算器类。每个表达式都将交给计算器进行计算。

以下程序使用带有许多 else if 子句的大型 if 语句来确定要执行哪个操作。

> 注意
> 最好使用标准库中名为 islower 和 isupper 的例程，并完全避免内部表示问题。为此，请在程序中包含行 #import <ctype.h>。但是，我们在此仅出于说明目的才放置此内容。

## 程序 6.8

```
// Program to evaluate simple expressions of the form
// number operator number

// Implement a calculator class

#import <Foundation/Foundation.h>

@interface Calculator: NSObject
{
    double accumulator;
}

// accumulator methods
-(void) setAccumulator: (double) value;
-(double) accumulator;
-(void) clear;

// arithmetic methods
-(void) add: (double) value;
-(void) subtract: (double) value;
-(void) multiply: (double) value;
-(void) divide: (double) value;
@end

@implementation Calculator
-(void) setAccumulator: (double) value
{
    accumulator = value;
}

-(void) clear
{
    accumulator = 0;
}

-(double) accumulator
{
    return accumulator;
}

-(void) add: (double) value
{
    accumulator += value;
}

-(void) subtract: (double) value
{
    accumulator -= value;
}

-(void) multiply: (double) value
{
    accumulator *= value;
}

-(void) divide: (double) value
{
    accumulator /= value;
}
@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    double      value1, value2;
    char        operator;

    Calculator *deskCalc = [[Calculator alloc] init];

    NSLog (@"Type in your expression.");
    scanf ("%lf %c %lf", &value1, &operator, &value2);

    [deskCalc setAccumulator: value1];

    if ( operator == '+' )
        [deskCalc add: value2];
    else if ( operator == '-' )
        [deskCalc subtract: value2];
    else if ( operator == '*' )
        [deskCalc multiply: value2];
    else if ( operator == '/' )
        [deskCalc divide: value2];
    NSLog (@"%g %g", [deskCalc accumulator]);
    [deskCalc release];
    [pool drain];
    return 0;
}
```

## 程序 6.8 输出

请输入您的表达式。
123.5 + 59.3
182.80

## 程序 6.8 输出 (重新运行)

请输入您的表达式。
198.7 / 26
7.64

## 程序 6.8 输出 (重新运行)

请输入您的表达式。
89.3 * 2.5
223.25

scanf 调用指定要将三个值读入变量 value1、operator 和 value2。双精度值可以使用 %lf 格式字符读入。这是用于读取变量 value1 的值的格式，该变量是要在终端读取的表达式的第一个操作数。

接下来，读取运算符。因为运算符是字符（'+'、'-'、'*' 或 '/'）而不是数字，所以将其读入字符变量 operator。%c 格式字符告诉系统从终端读取下一个字符。格式字符串内的空格表示输入中允许任意数量的空格。这使您在键入这些值时可以用空格将操作数与运算符分隔开。

读取两个值和运算符后，程序将第一个值存储在计算器的累加器中。接下来，将 operator 的值与四个允许的运算符进行测试。当正确匹配时，相应的消息将发送到



计算器以执行该操作。在最后的 NSLog 中，累加器的值被取出以供显示。程序执行至此即告完成。

此时，有必要就程序的严谨性说几句话。虽然前面的程序确实完成了我们着手执行的任务，但该程序并不真正完整，因为它没有考虑用户的错误操作。例如，如果用户错误地将 7 输入为运算符会怎样？程序将简单地跳过 if 语句，终端上永远不会出现任何消息来提醒用户他输入的表达式有误。

另一个被忽略的情况是，当用户输入除数为零的除法运算时。到目前为止，你已经知道在 Objective-C 中绝不应该尝试将一个数除以零。程序应该检查这种情况。

试图预测程序可能失败或产生不想要结果的方式，然后采取预防措施来应对这种情况，是编写优质可靠程序的必要部分。对程序运行足够数量的测试用例，通常可以指出程序中未考虑某些情况的部分。但这还远远不够。在编写程序时，必须将其作为一种自律，始终问自己“如果……会怎样？”，并插入必要的程序语句来正确处理情况。

程序 6.8A 是程序 6.8 的修改版，它考虑了除以零和输入未知运算符的情况。

## 程序 6.8A

```
// Program to evaluate simple expressions of the form
// value operator value

#import <Foundation/Foundation.h>

// Insert interface and implementation sections for
// Calculator class here

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    double      value1, value2;
    char        operator;
    Calculator  *deskCalc = [[Calculator alloc] init];

    NSLog (@"Type in your expression.");
    scanf ("%lf %c%lf", &value1, &operator, &value2);

    [deskCalc setAccumulator: value1];

    if ( operator == '+' )
        [deskCalc add: value2];
    else if ( operator == '-' )
        [deskCalc subtract: value2];
    else if ( operator == '*' )
        [deskCalc multiply: value2];
    else if ( operator == '/' )
        if ( value2 == 0 )
            NSLog (@"Division by zero.");
        else
            [deskCalc divide: value2];
    else
        NSLog (@"Unknown operator.");
    NSLog (@"%.2f", [deskCalc accumulator]);
    [deskCalc release];
    [pool drain];
    return 0;
}
```

## 程序 6.8A 输出

```
Type in your expression.
123.5 + 59.3
182.80
```

## 程序 6.8A 输出（重运行）

```
Type in your expression.
198.7 / 0
Division by zero.
198.7
```

## 程序 6.8A 输出（重运行）

```
Type in your expression.
125 $ 28
Unknown operator.
125
```

当输入的运算符是用于除法的斜杠时，会进行另一项测试以确定 value2 是否为 0。如果是，则在终端上显示适当的消息；否则，执行除法运算并显示结果。请仔细注意此处 if 语句的嵌套及其关联的 else 子句。

程序末尾的 else 子句会捕获任何遗漏的情况。因此，任何与所测试的四个字符都不匹配的 operator 值都会导致执行此 else 子句，从而在终端上显示“未知运算符。”。

处理除以零问题的更好方法是在处理除法的方法内部执行测试。你可以按如下所示修改你的 divide: 方法：

```
-(void) divide: (double) value
{
    if ( value != 0.0 )
        accumulator /= value;
    else
    {
        NSLog (@"Division by zero.");
        accumulator = 99999999.;
    }
}
```

如果 value 非零，则执行除法；否则，显示消息并将累加器设置为 9999999。这是任意的；你也可以将其设置为零，或者设置一个特殊变量来指示错误条件。一般来说，让方法处理特殊情况比依赖使用该方法的程序员的机智要好。

### switch 语句

你在上一个程序示例中遇到的这种 if-else 语句链——一个变量的值依次与不同的值进行比较——在程序开发中使用非常普遍，以至于 Objective-C 语言中存在一种专门的程序语句来执行此功能。该语句的名称是 switch 语句，其一般格式如下：

```
switch ( expression )
{
    case value1:
        program statement
        program statement
        ...
        break;
    case value2:
        program statement
        program statement
        break;
    ...
    case valueN:
        program statement
        program statement
        break;
    default:
        program statement
        program statement
        ...
}
```

括号内的表达式将依次与值 value1、value2、...、valuen 进行比较，这些值必须是简单常量或常量表达式。如果找到一个值等于 expression 值的 case，则执行该 case 后面的程序语句。请注意，当包含多个此类程序语句时，它们不必用大括号括起来。

break 语句标志着特定 case 的结束，并导致 switch 语句的执行终止。请记住在每个 case 的末尾包含 break 语句。如果忘记为某个 case 这样做，那么每当执行该 case 时，程序执行将继续进入下一个 case。有时这是故意如此；如果你选择这样做，请务必插入注释以提醒他人你的目的。

名为 default 的特殊可选 case 会在 expression 的值与任何 case 值都不匹配时执行。这在概念上等同于前面示例中使用的兜底 else。实际上，switch 语句的一般形式可以等价地表示为 if 语句，如下所示：

```
if ( expression == value1 )
{
    program statement
    program statement
    ...
}
else if ( expression == value2 )
{
    program statement
    program statement
    ...
}
...
else if ( expression == valuen )
{
    program statement
    program statement
    ...
}
else
{
    program statement
    program statement
    ...
}
```

牢记前面的代码，你可以将程序 6.8A 中的大型 if 语句转换为等价的 switch 语句。这在程序 6.9 中所示。

## 程序 6.9

```
// Program to evaluate simple expressions of the form
// value operator value

#import <Foundation/Foundation.h>

// Insert interface and implementation sections for
// Calculator class here

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    double value1, value2;
    char operator;

    Calculator *deskCalc = [[Calculator alloc] init];

    NSLog (@"Type in your expression.");

    scanf ("%lf %c %lf", &value1, &operator, &value2);

    [deskCalc setAccumulator: value1];

    switch (operator) {
        case '+':
            [deskCalc add: value2];
            break;

        case '-':
            [deskCalc subtract: value2];
            break;

        case '*':
            [deskCalc multiply: value2];
            break;

        case '/':
            [deskCalc divide: value2];
            break;

        default:
            NSLog (@"Unknown operator.");
            break;
    }

    NSLog (@"%.2f", [deskCalc accumulator]);

    [deskCalc release];

    [pool drain];
    return 0;
}
```

## 程序 6.9 输出

```
Type in your expression.
178.99 - 326.8
-147.81
```

读取表达式后，operator 的值将依次与每个 case 指定的值进行比较。找到匹配项时，将执行 case 内部包含的语句。然后 break 语句将执行发送到 switch 语句之外，程序执行在此完成。如果没有任何 case 匹配 operator 的值，则执行 default case（显示“未知运算符。”）。

在前面的程序中，default case 中的 break 语句实际上是不必要的，因为 switch 内部此 case 后面没有语句。尽管如此，记住在每个 case 的末尾包含 break 仍然是一个良好的编程习惯。

编写 switch 语句时，请记住没有两个 case 值可以相同。但是，你可以将多个 case 值与特定的一组程序语句关联起来。只需在要执行的公共语句之前列出多个 case 值（每个 case 在值之前使用关键字 case，在值之后使用冒号）即可。例如，在以下 switch 语句中，如果 operator 等于星号或小写字母 x，则执行 multiply: 方法：

```
switch ( operator )
{
...
case '*':
case 'x':
[deskCalc multiply: value2];
break;
...
}
```

### 布尔变量

几乎每个学习编程的人很快都会面临编写程序生成素数表的任务。为了刷新你的记忆，正整数 p 是素数，如果它不能被 1 和它本身以外的任何其他整数整除。第一个素数定义为 2。下一个素数是 3，因为它不能被 1 和 3 以外的任何整数整除；4 不是素数，因为它能被 2 整除。

生成素数表有多种方法。例如，如果你的任务是生成 50 以内的所有素数，那么生成此类表最直接（也是最简单）的算法就是对每个整数 p，从 2 到 p - 1 的所有整数进行可除性测试。如果任何这样的整数能整除 p，那么 p 就不是素数；否则，它就是素数。

程序 6.10 生成 2 到 50 的素数列表。





## 第 6 章：做出决策

### 程序 6.10

```
// Program to generate a table of prime numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int  p, d, isPrime;

    for ( p = 2;  p <= 50;  ++p )  {
        isPrime =  1;

        for ( d = 2;  d < p;  ++d )
            if ( p % d == 0 )
                isPrime = 0;

        if ( isPrime != 0 )
            NSLog (@"%i ", p);
    }

    [pool drain];

    return 0;
}
```

### 程序 6.10 输出

- 2
- 3
- 5
- 7
- 11
- 13
- 17
- 19
- 23
- 29
- 31
- 37
- 41
- 43
- 47

关于程序 6.10 有几点值得注意。最外层的 for 语句设置一个循环，以遍历整数 2–50。循环变量 p 表示当前正在测试是否为质数的值。循环中的第一条语句将值 1 赋给变量 `isPrime`。该变量的用途将在稍后变得明显。

第二个循环用于用 2 到 p - 1 的整数除以 p。在循环内部，会执行一个测试，以查看 p 除以 d 的余数是否为 0。如果是，则你知道 p 不能是质数，因为除了 1 和它本身之外的一个整数可以整除它。为了表明 p 不再是质数的候选者，变量 `isPrime` 的值被设置为 0。

当最内层循环执行完毕后，会测试 `isPrime` 的值。如果其值不等于零，则未找到可以整除 p 的整数；因此，p 必须是质数，并显示其值。

你可能已经注意到，变量 `isPrime` 只能取 0 或 1，没有其他值。只要 p 仍然符合质数条件，其值就是 1。但一旦找到一个偶数除数，它就会被设置为 0，以表明 p 不再满足质数的标准。以这种方式使用的变量通常被称为布尔变量。标志通常只能采用两个不同值中的一个。此外，程序中通常至少会测试一次标志的值，以查看它是开启（`TRUE` 或 1）还是关闭（`FALSE` 或 0），并根据测试结果采取特定操作。

在 Objective-C 中，将标志视为 `TRUE` 或 `FALSE` 的概念最自然地翻译为值 1 和 0。因此，在程序 6.10 中，当你在循环内将 `isPrime` 的值设置为 1 时，实际上是将其设置为 `TRUE`，以指示 p “是质数”。在内部 `for` 循环执行过程中，如果找到一个偶数除数，`isPrime` 的值会被设置为 `FALSE`，以指示 p 不再“是质数”。

值 1 通常用于表示 `TRUE` 或开启状态，而 0 用于表示 `FALSE` 或关闭状态，这并非巧合。这种表示对应于计算机中单个比特的概念。当比特开启时，其值为 1；当比特关闭时，其值为 0。但在 Objective-C 中，支持这些逻辑值有一个更有说服力的论点。这与 Objective-C 语言处理 `TRUE` 和 `FALSE` 概念的方式有关。

在本章开始讨论时，我们指出，如果 `if` 语句内指定的条件满足，则紧随其后的程序语句将被执行。但 _满足的_ 究竟是什么意思？在 Objective-C 语言中，_满足的_ 表示非零，仅此而已。因此，语句

```
if ( 100 )
    NSLog (@"This will always be printed.");
```

会导致执行 `NSLog` 语句，因为 `if` 语句中的条件（在此例中，仅为值 100）是非零的，因此是满足的。

在本章的每个程序中，我们都使用了“非零表示满足”和“零表示不满足”的概念。这是因为，在 Objective-C 中，无论关系表达式如何求值，如果表达式满足，则其值为 1；如果不满足，则其值为 0。因此，语句

```
if ( number < 0 )
    number = -number;
```

的求值过程实际上如下：求值关系表达式 number < 0。如果条件满足——即 number 小于零——则表达式的值为 1；否则，其值为 0。

`if` 语句测试表达式求值的结果。如果结果非零，则执行紧随其后的语句；否则，跳过该语句。

前面的讨论也适用于 for、while 和 do 语句内条件的求值。以下语句中复合关系表达式的求值也按前面概述的方式进行：

```
while ( char == 'e' && count < 80 )
```

如果两个指定条件都有效，则结果为 1；但如果任一条件无效，则求值结果为 0。然后检查求值结果。如果结果为 0，while 循环终止；否则，继续。

回到程序 6.10 和标志的概念，在 Objective-C 中，使用如下表达式测试标志的值是否为 TRUE 是完全有效的：

```
if ( isPrime )
```

此表达式等同于以下内容：

```
if ( isPrime != 0 )
```

要轻松测试标志的值是否为 FALSE，请使用逻辑否定运算符 `!`。在以下表达式中，逻辑否定运算符用于测试 isPrime 的值是否为 FALSE（将此语句读作“如果 not isPrime”）：

```
if ( !isPrime )
```

一般来说，如下表达式会对表达式的逻辑值进行否定：

```
! expression
```

因此，如果 expression 为 0，逻辑否定运算符会产生 1。如果 expression 的求值结果非零，则否定运算符会产生 0。

逻辑否定运算符可用于轻松翻转标志的值，如下表达式所示：

```
my_move = !my_move;
```

如你所料，该运算符的优先级与一元减运算符相同，这意味着它的优先级高于所有二元算术运算符和所有关系运算符。要测试变量 x 的值是否不小于变量 y 的值，例如

```
! ( x < y )
```

需要括号以确保表达式得到正确求值。当然，你也可以将前面的语句等价地表示为：

```
x >= y
```

Objective-C 中的几个内置功能使使用布尔变量变得更加容易。一种是特殊类型 `BOOL`，可用于声明包含 true 或 false 值的变量。另一个是内置值 `YES` 和 `NO`。在程序中使用这些预定义值可以使它们更易于编写和阅读。请看重写后的程序 6.10，以利用这些功能。

> 注意
> 类型 `BOOL` 实际上是通过称为预处理器的机制添加的。

### 程序 6.10A

```
// Program to generate a table of prime numbers
// second version using BOOL type and predefined values

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int      p, d;
    BOOL     isPrime;

    for ( p = 2;  p <= 50;  ++p ) {
        isPrime =  YES;

        for ( d = 2;  d < p;  ++d )
            if ( p % d == 0 )
                isPrime =  NO;

        if ( isPrime ==  YES )
            NSLog (@"%i ", p);
    }

    [pool drain];
    return 0;
}
```

### 程序 6.10A 输出

```
2
3
5
7
11
13
17
19
23
29
31
37
41
43
47
```

### 条件运算符

Objective-C 语言中最不寻常的运算符之一称为条件运算符。与 Objective-C 中的所有其他运算符（要么是一元运算符，要么是二元运算符）不同，条件运算符是一个三元运算符；也就是说，它接受三个操作数。用于表示该运算符的两个符号是问号 (?) 和冒号 (:)。第一个操作数放在 ? 之前，第二个放在 ? 和 : 之间，第三个放在 : 之后。

条件表达式的一般格式如下所示：

```
condition ? expression1 : expression2
```

在此语法中，condition 是一个表达式，通常是关系表达式，Objective-C 系统在每次遇到条件运算符时都会先对其求值。如果 condition 的求值结果为 TRUE（即非零），则求值 expression1，其求值结果成为操作的结果。如果 condition 求值为 FALSE（即零），则求值 expression2，其结果成为操作的结果。

条件表达式最常用于根据某个条件将两个值之一赋给变量。例如，假设你有一个整数变量 x 和另一个整数变量 a。如果你希望在 x 小于 0 时将 –1 赋给 a，否则将 x 的值赋给 a，则可以编写以下语句：

```
a = (x < 0) ? -1 : x * x;
```

执行前面的语句时，会先测试条件 x < 0。通常会在条件表达式周围加上括号，以帮助提高语句的可读性。不过，这通常不是必需的，因为条件运算符的优先级非常低——实际上，低于所有其他运算符，但赋值运算符和逗号运算符除外。

如果 x 的值小于零，则求值 ? 后面紧跟的表达式。该表达式只是常量整数值 –1，如果 x 小于零，则将其赋给变量 a。





### 条件运算符

如果 x 的值不小于零，则紧随 : 之后的表达式会被求值并赋给 a。因此，如果 x 大于或等于零，则 x * x，或 x，的值会被赋给 s。

作为条件运算符的另一个示例，以下语句将 a 和 b 的最大值赋给变量 max_value。

```
max_value = ( a > b ) ? a : b;
```

如果 : 后面的表达式（“else”部分）由另一个条件运算符组成，则可以实现 else if 子句的效果。例如，程序 6.6 中实现的 sign 函数可以使用两个条件运算符写在一行程序中，如下所示：

```
sign = ( number < 0 ) ? -1 : ( ( number == 0 ) ? 0 : 1 );
```

如果 number 小于零，则 sign 被赋值为 -1；如果 number 等于零，则 sign 被赋值为 0；否则，它被赋值为 1。前一个表达式中“else”部分周围的括号实际上是不必要的。这是因为条件运算符从右到左结合，这意味着在单个表达式中多次使用此运算符，例如在

```
e1 ? e2 : e3 ? e4 : e5
```

从右到左分组，因此求值如下：

```
e1 ? e2 : ( e3 ? e4 : e5 )
```

条件表达式不必用于赋值语句的右侧——它们可以用于任何可以使用表达式的情况。这意味着你可以在不先将其赋给变量的情况下，使用 NSLog 语句显示变量 number 的符号，如下所示：

```
NSLog ( @"sign = %i", ( number < 0 ) ? -1 :
      ( number == 0 ) ? 0 : 1 );
```

在 Objective-C 中编写预处理器宏时，条件运算符非常方便。你可以在第 12 章“预处理器”中详细了解这一点。

## 练习

- 1. 编写一个程序，提示用户输入两个整数值。测试这两个数字以确定第一个是否能被第二个整除，然后在终端显示适当的消息。

- 2. 程序 6.8 即使输入了无效运算符或尝试除以零，也会显示累加器中的值。修复该问题。

- 3. 修改 Fraction 类的 print 方法，使整数按其本身显示（因此分数 5/1 应仅显示为 5）。同时修改该方法，使分子为 0 的分数仅显示为零。

## 130 第 6 章：做出决策

- 4. 编写一个充当简单打印计算器的程序。程序应允许用户输入以下形式的表达式：number operator 程序应识别以下运算符：+ - * / S E  S 运算符告诉程序将累加器设置为输入的数字，E 运算符告诉程序执行结束。算术运算在累加器的内容上执行，键入的数字作为第二个操作数。以下是示例运行，展示程序应如何工作：

```
Begin Calculations
10 S           Set Accumulator to 10
= 10.000000    Contents of Accumulator
2 /            Divide by 2
= 5.000000     Contents of Accumulator
55 -
= -50.00000    Subtract 55
100.25 S       Set Accumulator to 100.25
= 100.250000
4 *            Multiply by 4
= 401.000000
0 E            End of program
= 401.000000
End of Calculations.
```

确保程序检测除以 0 并检查未知运算符。使用程序 6.8 中开发的 Calculator 类进行计算。

- 5. 我们开发了程序 5.9 来反转从终端输入的整数的数字。但是，如果输入负数，该程序无法正常工作。找出这种情况下会发生什么，然后修改程序以正确处理负数。也就是说，例如，如果输入数字 -8645，程序的输出应为 5468-。

- 6. 编写一个程序，从终端读取一个整数，提取并以英文显示该整数的每个数字。因此，如果用户输入 932，程序应显示以下内容：nine three two

（请记住，如果用户仅输入 0，则显示 zero）。注意：这个练习很难！

## 练习 131

- 7. 程序 6.10 有几处低效之处。一种低效源于检查偶数。因为任何大于 2 的偶数显然不可能是质数，因此程序可以简单地跳过所有偶数作为可能的质数和可能的除数。内层 for 循环也很低效，因为 p 的值始终被 2 到 p-1 的所有 d 值除。如果你在 for 循环的条件中添加对 isPrime 值的测试，可以避免这种低效。这样一来，你可以设置 for 循环，只要未找到除数且 d 的值小于 p，循环就继续。修改程序 6.10 以包含这两项更改；然后运行程序以验证其操作。

## 关于类的更多内容

在本章中，你将继续学习如何使用类和编写方法。你还将应用上一章学到的一些概念，例如编译程序、循环、做出决策和处理表达式。首先，我们讨论将程序拆分为多个文件，以便更轻松地处理较大的程序。

### 分离接口和实现文件

是时候习惯将类声明和定义放在单独的文件中了。

如果你使用 Xcode，请启动一个名为 FractionTest 的新项目。将以下程序键入文件 FractionTest.m 中：

### 程序 7.1 主测试程序：FractionTest.m

```objc
#import "Fraction.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *myFraction = [[Fraction alloc] init];

    // set fraction to 1/3
    [myFraction setNumerator: 1];
    [myFraction setDenominator: 3];

    // display the fraction
    NSLog (@"The value of myFraction is:");
    [myFraction print];
    [myFraction release];

    [pool drain];
    return 0;
}
```

## 134 第 7 章 关于类的更多内容

请注意，此文件不包含 Fraction 类的定义。但是，它确实导入了一个名为 Fraction.h 的文件。

通常，类声明（即 @interface 部分）放在其自己的文件中，名为 class.h。定义（即 @implementation 部分）通常放在同名文件中，使用 .m 扩展名。因此，让我们将 Fraction 类的声明放在文件 Fraction.h 中，定义放在 Fraction.m 中。

在 Xcode 中执行此操作，从文件菜单中选择新建文件。在左侧窗格中，选择 Cocoa。在右上角窗格中，选择 Objective-C 类。你的窗口应如图 7.1 所示。

单击下一步。将文件名键入为 Fraction.m。保留“同时创建 Fraction.h”复选框处于选中状态。此文件的位置应与包含 FractionTest.m 文件的文件夹相同。你的窗口应如图 7.2 所示。

![](img/baa6a987bf81f56f303131b940ee64a8_144_0.png)

图 7.1 Xcode 新建文件菜单。

现在单击完成。Xcode 已向项目添加了两个文件：Fraction.h 和 Fraction.m。图 7.3 显示了这一点。

在这里我们不使用 Cocoa，因此更改文件 Fraction.h 中读取为

```
#import <Cocoa/Cocoa.h>
```

为

```
#import <Foundation/Foundation.h>
```

![](img/baa6a987bf81f56f303131b940ee64a8_145_0.png)

图 7.2 向项目添加新类。

![](img/baa6a987bf81f56f303131b940ee64a8_145_1.png)

图 7.3 Xcode 为新类创建文件。

在同一文件（Fraction.h）中，你现在将输入 Fraction 类的接口部分，如程序 7.1 所示：

### 程序 7.2 接口文件 Fraction.h

```
// Fraction.h
// FractionTest
//
// Created by Steve Kochan on 7/5/08.
// Copyright 2008 __MyCompanyName__. All rights reserved.
//
#import <Foundation/Foundation.h>
// The Fraction class
@interface Fraction : NSObject
{
    int numerator;
    int denominator;
}
-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
-(int) numerator;
-(int) denominator;
-(double) convertToNum;
@end
```

接口文件告诉编译器（以及其他程序员，你稍后会了解）Fraction 类的样子：它包含名为 numerator 和 denominator 的两个实例变量，两者都是整数。它还有六个实例方法：print、setNumerator:、setDenominator:、numerator、denominator 和 convertToNum。前三个方法不返回值，接下来两个返回 int，最后一个返回 double。setNumerator: 和 setDenominator: 方法各接受一个整数参数。

Fraction 类实现的详细信息在文件 Fraction.m 中。

### 程序 7.1 实现文件：Fraction.m

```
// Fraction.m
// FractionTest
//
// Created by Steve Kochan on 7/5/08.
// Copyright 2008 __MyCompanyName__. All rights reserved.
//
#import "Fraction.h"
```




@implementation Fraction
-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}
-(void) setNumerator: (int) n
{
    numerator = n;
}
-(void) setDenominator: (int) d
{
    denominator = d;
}
-(int) numerator
{
    return numerator;
}
-(int) denominator
{
    return denominator;
}
-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return 1.0;
}
@end

请注意，接口文件通过以下语句导入到实现文件中：

#import "Fraction.h"

这样做是为了让编译器了解你为 Fraction 类声明的类和方法，并确保两个文件之间保持一致。同时请记住，你通常不需要在实现部分重新声明类的实例变量（虽然可以这样做），因此编译器需要从 Fraction.h 包含的接口部分获取这些信息。

还需要注意的是，导入的文件用一组双引号括起来，而不是 < 和 > 字符，这与 <Foundation/Foundation.h> 的情况不同。双引号用于本地文件（你创建的文件），而不是系统文件，它们告诉编译器在哪里查找指定的文件。使用双引号时，编译器通常首先在当前目录中查找指定的文件，然后在其他位置列表中查找。如果需要，你可以指定编译器实际搜索的位置。

以下是我们示例的测试程序，已输入到文件 FractionTest.m 中。

### 程序 7.1 主测试程序：FractionTest.m

#import "Fraction.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *myFraction = [[Fraction alloc] init];

    // set fraction to 1/3
    [myFraction setNumerator: 1];
    [myFraction setDenominator: 3];

    // display the fraction
    NSLog (@"The value of myFraction is:");
    [myFraction print];
    [myFraction release];

    [pool drain];
    return 0;
}

请再次注意，测试程序 FractionTest.m 包含的是接口文件 Fraction.h，而不是实现文件 Fraction.m。现在你已将程序分成三个独立的文件。对于小型程序示例来说，这可能看起来是很多工作，但当你开始处理更大的程序并与其他程序员共享类声明时，其有用性将变得明显。

现在你可以和之前一样编译并运行程序：从“构建”菜单中选择“构建并运行”，或在主 Xcode 窗口中点击“构建并运行”图标。

如果你从命令行编译程序，请将两个 ".m" 文件名都提供给 Objective-C 编译器。使用 gcc 时，命令行如下所示：

gcc -framework Foundation Fraction.m FractionTest.m -o FractionTest

这将构建一个名为 FractionTest 的可执行文件。运行程序后的输出如下：

### 程序 7.1 FractionTest 输出

The value of myFraction is:
1/3

### 合成的访问器方法

从 Objective-C 2.0 开始，你可以让编译器自动为你生成 setter 和 getter 方法（统称为访问器方法）。截至目前，我们还没有向你展示如何这样做，因为让你亲自学习编写这些方法很重要。不过，这是语言提供的一个便利功能，因此是时候学习如何利用这一特性了。

第一步是在接口部分使用 @property 指令来标识你的属性。这些属性通常是你的实例变量。在我们的 Fraction 类中，两个实例变量 numerator 和 denominator 属于此类。以下是添加了新 @property 指令后的新接口部分。

@interface Fraction : NSObject
{
    int numerator;
    int denominator;
}
@property int numerator, denominator;
-(void) print;
-(void) setTo: (int) n over: (int) d;
-(double) convertToNum;
@end

请注意，我们不再包含 getter 和 setter 方法的定义：numerator、denominator、setNumerator: 和 setDenominator:。我们将让 Objective-C 编译器自动为我们生成或合成这些方法。如何实现？只需在实现部分使用 @synthesize 指令，如下所示：

#import "Fraction.h"
@implementation Fraction
@synthesize numerator, denominator;
-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

-(double) convertToNum
{
    if (denominator == 0)
        return (double) numerator / denominator;
    else
        return 1.0;
}

@end

以下行指示 Objective-C 编译器为列出的两个实例变量（numerator 和 denominator）中的每一个生成一对 getter 和 setter 方法：

@synthesize numerator, denominator;

一般来说，如果你有一个名为 x 的实例变量，在实现部分包含以下行会导致编译器自动合成一个名为 x 的 getter 方法和一个名为 setX 的 setter 方法。

@synthesize x;

虽然这里这可能看起来不是什么大事，但让编译器为你做这件事是值得的，因为生成的访问器方法将高效运行，并能在多线程、多机器、多核环境下安全运行。

现在回到程序 7.1，按指示对接口和实现部分进行更改，以便为你合成访问器方法。验证在不对 FractionTest.m 进行任何更改的情况下，程序仍然产生相同的输出。

### 使用点运算符访问属性

Objective-C 语言允许你使用更方便的语法来访问属性。要获取存储在 myFraction 中的 numerator 的值，你可以这样写：

[myFraction numerator]

这会向 myFraction 对象发送 numerator 消息，从而返回所需的值。从 Objective-C 2.0 开始，你还可以使用点运算符编写以下等效表达式：

myFraction.numerator

这里的通用格式是：

instance.property

你也可以使用类似的语法来赋值：

instance.property = value

这等同于编写以下表达式：[instance setProperty:value]

在程序 7.1 中，你使用以下两行代码将分数的分子和分母设置为 1/3：

[myFraction setNumerator: 1];
[myFraction setDenominator: 3];

编写相同两行的等效方式如下：

myFraction.numerator = 1;
myFraction.denominator = 3;

在本文的其余部分，我们将使用这些新特性来合成方法和访问属性。

### 方法的多个参数

让我们继续使用 Fraction 类并进行一些扩展。你已经定义了六个方法。最好能有一个方法通过单条消息同时设置分子和分母。你定义接受多个参数的方法，只需列出每个后续参数并加上冒号。这将成为方法名称的一部分。例如，名为 addEntryWithName:andEmail: 的方法接受两个参数，据推测是姓名和电子邮件地址。方法 addEntryWithName:andEmail:andPhone: 接受三个参数：姓名、电子邮件地址和电话号码。

一个用于同时设置分子和分母的方法可以命名为 setNumerator:andDenominator:，你可以这样使用它：

[myFraction setNumerator: 1 andDenominator: 3];

这还不错。而且这实际上是方法名称的第一选择。但我们可以想出一个更易读的方法名称。例如，setTo:over 怎么样？乍一看可能不太吸引人，但将这条消息与之前的消息进行比较，即将 myFraction 设置为 1/3：

[myFraction setTo: 1 over: 3];

我认为这读起来稍好一些，但选择权在你（有些人可能实际上更喜欢第一个名称，因为它明确引用了类中包含的实例变量名称）。同样，选择好的方法名对于程序可读性很重要。写出实际的消息表达式可以帮助你选择一个好的名称。

让我们把这个新方法用起来。首先，将 setTo:over: 的声明添加到接口文件中，如程序 7.2 所示。




## 142 第 7 章 更多关于类

### 程序 7.2 接口文件：Fraction.h

```objc
#import <Foundation/Foundation.h>

// Define the Fraction class
@interface Fraction : NSObject
{
    int numerator;
    int denominator;
}

@property int numerator, denominator;

- (void) print;
- (void) setTo: (int) n over: (int) d;
- (double) convertToNum;
@end
```

接下来，将新方法的定义添加到实现文件中。

### 程序 7.2 实现文件：Fraction.m

```objc
#import "Fraction.h"

@implementation Fraction
@synthesize numerator, denominator;

- (void) print
{
    NSLog(@"%i/%i", numerator, denominator);
}

- (double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return 1.0;
}

- (void) setTo: (int) n over: (int) d
{
    numerator = n;
    denominator = d;
}

@end
```

新的 setTo:over: 方法只是将其两个整数参数 n 和 d 分配给分数的相应实例变量 numerator 和 denominator。以下是尝试新方法的测试程序。

### 程序 7.2 测试文件：FractionTest.m

```objc
#import "Fraction.h"

int main (int argc, char *argv[])
{
    Fraction *aFraction = [[Fraction alloc] init];
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    [aFraction setTo: 100 over: 200];
    [aFraction print];
    [aFraction setTo: 1 over: 3];
    [aFraction print];
    [aFraction release];
    [pool drain];
    return 0;
}
```

### 程序 7.2 输出

```
100/200
1/3
```

### 没有参数名的方法

在创建方法名称时，参数名实际上是可选的。例如，您可以这样声明方法：

```objc
- (int) set: (int) n: (int) d;
```

请注意，与之前的示例不同，这里未为方法的第二个参数命名。此方法名为 set::，两个冒号表示该方法接受两个参数，尽管它们并非都有名称。

要调用 set:: 方法，请使用冒号作为参数分隔符，如下所示：

```objc
[aFraction set: 1 : 3];
```

### 分数运算

让我们继续使用 Fraction 类。首先，您将编写一个方法，使您能够将一个分数加到另一个分数上。您将该方法命名为 add:，并让它接受一个分数作为参数。新方法的声明如下：

```objc
- (void) add: (Fraction *) f;
```

请注意参数 f 的声明：

```objc
(Fraction *) f
```

这表明 add: 方法的参数是 Fraction 类类型。星号是必需的，因此以下声明不正确：

```objc
(Fraction) f
```

您将一个分数作为参数传递给 add: 方法，并让该方法将其添加到消息的接收器；以下消息表达式将 Fraction bFraction 添加到 Fraction aFraction：

```objc
[aFraction add: bFraction];
```

作为快速数学复习，要添加分数 a/b 和 c/d，请按以下方式进行计算：

![](img/baa6a987bf81f56f303131b940ee64a8_154_0.png)

您将新方法的此代码放入 @implementation 部分：

```objc
// add a Fraction to the receiver
- (void) add: (Fraction *) f {
  // To add two fractions:
  // a/b + c/d = ((a*d) + (b*c)) / (b * d)
  numerator = numerator * f.denominator
  + denominator * f.numerator;
  denominator = denominator * f.denominator;
}
```

别忘了，您可以通过其字段（numerator 和 denominator）引用作为消息接收器的 Fraction。另一方面，您不能以这种方式直接引用参数 f 的实例变量。相反，您必须通过对 f 应用点运算符（或向 f 发送适当消息）来获取它们。

假设您已将新 add: 方法的先前声明和定义添加到接口和实现文件中。程序 7.3 是示例测试程序和输出。

### 程序 7.3 测试文件：FractionTest.m

```objc
#import "Fraction.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];

    // Set two fractions to 1/4 and 1/2 and add them together
    [aFraction setTo: 1 over: 4];
    [bFraction setTo: 1 over: 2];

    // Print the results
    [aFraction print];
    NSLog(@"+");
    [bFraction print];
    NSLog(@" = ");
    [aFraction add: bFraction];
    [aFraction print];
    [aFraction release];
    [bFraction release];

    [pool drain];
    return 0;
}
```

### 程序 7.3 输出

```
1/4
+
1/2
=
6/8
```

该测试程序足够简单。分配并初始化了两个名为 aFraction 和 bFraction 的 Fraction。然后将它们分别设置为 1/4 和 1/2。接下来，将 Fraction bFraction 添加到 Fraction aFraction；然后显示加法结果。请再次注意，add: 方法将参数添加到消息的对象中，因此该对象会被修改。在 main 结束时打印 aFraction 的值时可以验证这一点。您必须在调用 add: 方法之前打印 aFraction 的值，以便在方法更改它之前显示其值。本章稍后，您将重新定义 add: 方法，使 add: 不影响其参数的值。

### 局部变量

您可能已经注意到，将 1/4 加到 1/2 的结果显示为 6/8，而不是 3/4，这可能是您更喜欢（甚至期望）的。这是因为您的加法例程只进行数学运算，仅此而已——它不关心减少您的结果。因此，为了继续添加新方法来处理分数的练习，让我们创建一个新的 reduce 方法，将分数减少到最简形式。

再次回顾高中数学，您可以通过找到能同时整除分数的分子和分母的最大数，然后将它们除以该数来减少分数。从技术上讲，您想要找到分子和分母的最大公约数（gcd）。您已经从程序 5.7 中知道如何做到了。您可能希望参考该程序示例来刷新记忆。

有了算法，您现在可以编写新的 reduce 方法：

```objc
- (void) reduce
{
    int u = numerator;
    int v = denominator;
    int temp;

    while ( v != 0 ) {
        temp = u % v;
        u = v;
        v = temp;
    }

    numerator /= u;
    denominator /= u;
}
```

请注意此 reduce 方法中有新的地方：它声明了三个名为 u、v 和 temp 的整数变量。这些变量是局部变量，意味着它们的值仅在 reduce 方法执行期间存在，并且只能从定义它们的方法内部访问。从这个意义上说，它们类似于您在 main 例程中声明的变量；那些变量也是 main 的局部变量，只能直接从 main 例程内部访问。您开发的任何方法都无法直接访问在 main 中定义的那些变量。

局部变量没有默认初始值，因此必须在使用前将其设置为某个值。reduce 方法中的三个局部变量在使用前已设置值，因此这里不是问题。并且与实例变量（在方法调用之间保留其值）不同，这些局部变量没有内存。因此，方法返回后，这些变量的值会消失。每次调用方法时，该方法中定义的每个局部变量都会初始化为变量声明中指定的值（如果有）。

### 方法参数

您用来引用方法参数的名称也是局部变量。执行方法时，传递给方法的任何参数都会复制到这些变量中。因为方法处理的是参数的副本，所以它无法更改传递给方法的原始值。这是一个重要概念。假设您有一个名为 calculate: 的方法，定义如下：

```objc
- (void) calculate: (double) x
{
    x *= 2;
    ...
}
```

还假设您使用了以下消息表达式来调用它：

```objc
[myData calculate: ptVal];
```

无论变量 ptVal 包含什么值，当执行 calculate 方法时，都会复制到局部变量 x 中。因此，在 calculate: 内部更改 x 的值不会影响 ptVal 的值——只会影响存储在 x 中的其值的副本。

顺便说一句，对于对象参数，您可以更改该对象中存储的实例变量。您将在下一章中了解更多相关信息。

### static 关键字

您可以通过在变量声明前放置关键字 static，使局部变量在多次调用方法时保留其值。例如，以下内容将整数 hitCount 声明为静态变量：

```objc
static int hitCount = 0;
```

与其他普通局部变量不同，静态变量确实具有初始值 0，因此之前显示的初始化是多余的。此外，它们仅在程序执行开始时初始化一次，并在连续方法调用之间保留其值。





## 第 7 章 更多关于类

The following code sequence might appear inside a showPage method that wanted to keep track of the number of times it was invoked (or, in this case, perhaps the number of pages that have been printed, for example):

```
-(void) showPage
{
    static int pageCount = 0;
    ...
    ++pageCount;
    ...
}
```

The local static variable would be set to 0 only once when the program started and would retain its value through successive invocations of the showPage method.

Note the difference between making pageCount a local static variable and making it an instance variable. In the former case, pageCount could count the number of pages printed by all objects that invoked the showPage method. In the latter case, the variable would count the number of pages printed by each individual object because each object would have its own copy of pageCount.

Remember that static or local variables can be accessed only from within the method in which they're defined. So even the static pageCount variable can be accessed only from within showPage. You can move the declaration of the variable outside any method declaration (typically near the beginning of your implementation file) to make it accessible to any methods, like so:

```
#import "Printer.h"
static int pageCount;
@implementation Printer
...
@end
```

Now any instance or class method contained in the file can access the pageCount variable. Chapter 10, “More on Variables and Data Types,” covers this topic of variable scope in greater detail.

Returning to fractions, you can incorporate the code for the reduce method into your Fraction.m implementation file. Don’t forget to declare the reduce method in your Fraction.h interface file as well. With that done, you can test your new method in Program 7.4.

### Program 7.4 Test File FractionTest.m

```
#import "Fraction.h"
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];

    [aFraction setTo: 1 over: 4]; // set 1st fraction to 1/4
    [bFraction setTo: 1 over: 2]; // set 2nd fraction to 1/2

    [aFraction print];
    NSLog (@" + ");
    [bFraction print];
    NSLog (@" = ");

    [aFraction add: bFraction];

    // reduce the result of the addition and print the result
    [aFraction reduce];
    [aFraction print];

    [aFraction release];
    [bFraction release];

    [pool drain];

    return 0;
}
```

### Program 7.4 Output

```
1/4
+
1/2
=
3/4
That's better!
```

### The self Keyword

In Program 7.4, we decided to reduce the fraction outside of the add: method. We could have done it inside add: as well; the decision was completely arbitrary. However, how would we go about identifying the fraction to be reduced to our reduce method? We know how to identify instance variables inside a method directly by name, but we don't know how to directly identify the receiver of the message.

You can use the keyword self to refer to the object that is the receiver of the current method. If inside your add: method you wrote

```
[self reduce];
```

the reduce method would be applied to the Fraction that was the receiver of the add: method, which is what you want. You will see throughout this book how useful the self keyword can be. For now, use it in your add: method. Here's what the modified method looks like:

```
-(void) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    numerator = numerator * [f denominator] +
                (denominator * [f numerator]);
    denominator = denominator * [f denominator];

    [self reduce];
}
```

After the addition is performed, the fraction is reduced.

### Allocating and Returning Objects from Methods

We noted that the add: method changes the value of the object that is receiving the message. Let's create a new method add: that will instead make a new fraction to store the result of the addition. In this case, we need to return the new Fraction to the message sender. Here is the definition for the new add: method:

```
-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    // result will store the result of the addition
    Fraction *result = [[Fraction alloc] init];
    int resultNum, resultDenom;

    resultNum = numerator * f.denominator +
                denominator * f.numerator;
    resultDenom = denominator * f.denominator;

    [result setTo: resultNum over: resultDenom];
    [result reduce];
    return result;
}
```

The first line of your method definition is this:

```
-(Fraction *) add: (Fraction *) f;
```

It says that your add: method will return a Fraction object and that it will take one as its argument as well. The argument will be added to the receiver of the message, which is also a Fraction.

The method allocates and initializes a new Fraction object called result and then defines two local variables called resultNum and resultDenom. These will be used to store the resulting numerator and denominators from your addition.

After performing the addition before and after assigning the resulting numerators and denominators to your local variables, you can set result with the following message expression:

```
[result setTo: resultNum over: resultDenom];
```

After reducing the result, you return its value to the sender of the message with the return statement.

Note that the memory occupied by the Fraction result that is allocated inside the add: method is returned and does not get released. You can't release it from the add: method because the invoker of the method needs it. Therefore, it is imperative that the user of this method know that the object being returned is a new instance and must be subsequently released. This can be communicated through suitable documentation that is made available to users of the class.

Program 7.5 tests your new add: method.

### Program 7.5 Test File main.m

```
#import "Fraction.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];
    Fraction *resultFraction;

    [aFraction setTo: 1 over: 4]; // set 1st fraction to 1/4
    [bFraction setTo: 1 over: 2]; // set 2nd fraction to 1/2

    [aFraction print];
    NSLog (@"*");
    [bFraction print];
    NSLog (@"=");

    resultFraction = [aFraction add: bFraction];
    [resultFraction print];

    // This time give the result directly to print
    // memory leakage here!

    [[aFraction add: bFraction] print];
    [aFraction release];
    [bFraction release];
    [resultFraction release];

    [pool drain];

    return 0;
}
```

### Program 7.5 Output

```
1/4
*
1/2
=
3/4
3/4
```

Some explanation is in order here. First, you define two Fraction—aFraction and bFraction—and set their values to 1/4 and 1/2, respectively. You also define a Fraction called resultFraction (why doesn't it have to be allocated and initialized)? This variable will store the result of your addition operations that follow.

The following lines of code first send the add: message to aFraction, passing along the Fraction bFraction as its argument:

```
resultFraction = [aFraction add: bFraction];
[resultFraction print];
```

The resulting Fraction that the method returns is stored in resultFraction and then displayed by passing it a print message. Note that you must be careful at the end of the program to release resultFraction, even though you didn't allocate yourself in main. The add: method allocated it, but it's still your responsibility to clean it up. The following message expression might look nice, but it actually creates a problem:

```
[[aFraction add: bFraction] print];
```

Because you take the Fraction that add: returns and send it a message to print, you have no way of subsequently releasing the Fraction object that add: created. This is an example of memory leakage. If you do this type of nested messaging many times in your program, you'll end up accumulating storage for fractions whose memory will not be released. Each time, you would be adding, or leaking, just a little bit more memory that you could not directly recover.

One solution to the problem is to have the print: method return its receiver, which you could then release. But that seems a little roundabout. A better solution is to divide the nested messages into two separate messages, as was done earlier in the program.

By the way, you could have avoided using the temporary variables resultNum and resultDenom completely in your add: method. Instead, this single message call would have done the trick:

```
[result setTo: numerator * f.denominator + denominator * f.numerator over: denominator * f.denominator];
```

We're not suggesting that you write such concise code. However, you might see it when you examine other programmers' code, so it is useful to learn how to read and understand these powerful expressions.

Let's take one last look at fractions in this chapter. For our example, let's consider calculation of the following series:

![](img/baa6a987bf81f56f303131b940ee64a8_163_0.png)

The sigma notation is shorthand for a summation. Its use here means to add the values of 1/2^i, where i varies from 1 to n. That is, add 1/2 + 1/4 + 1/8 ... . If you make the value of n large enough, the sum of this series should approach 1. Let's experiment with different values for n to see how close we get.

Program 7.6 prompts for the value of n to be entered and performs the indicated calculation.

### Program 7.6 FractionTest.m

```
#import "Fraction.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
```





## 154 第 7 章 更多关于类

```
Fraction *aFraction = [[Fraction alloc] init];
Fraction *sum = [[Fraction alloc] init];
int i, n, pow2;

[sum setTo: 0 over: 1]; // set last fraction to 0

NSLog (@"Enter your value for n:");
scanf ("%i", &n);

pow2 = 2;
for ( i = 1; i <= n; ++i ) {
    [sum add: aFraction]; // add 1/pow2
    [sum release]; // release previous sum
    sum = [sum add: aFraction];
    pow2 *= 2;
}
NSLog (@"After %i iterations, the sum is %g", n, [sum convertToNum]);
[aFraction release];
[sum release];
[pool drain];
return 0;
}
```

### 程序 7.6 输出

请输入 n 的值：
5
5 次迭代后，和为 0.96875

### 程序 7.6 输出（重新运行）

请输入 n 的值：
10
10 次迭代后，和为 0.999023

### 程序 7.6 输出（重新运行）

请输入 n 的值：
15
15 次迭代后，和为 0.999969

通过将分子设置为 0、分母设置为 1，将 Fraction 的 sum 设置为 0（如果将分子和分母都设置为 0，会发生什么？）。程序随后提示用户输入 n 的值，并使用 scanf 读取它。然后进入 for 循环来计算级数的和。首先，将变量 pow2 初始化为 2。该变量用于存储 2 的值。每次循环时，其值都会乘以 2。

for 循环从 1 开始，一直运行到 n。每次循环时，将 aFraction 设置为 1/pow2，即 1/2。然后使用之前定义的 add: 方法将此值加到累积和中。add: 的结果被赋给 sum2 而不是 sum，以避免内存泄漏问题。（如果直接将其赋给 sum，会发生什么？）然后释放旧的 sum，并将新的 sum（即 sum2）赋给 sum，以便在下一次循环中使用。研究代码中分数的释放方式，以便你对避免内存泄漏所采用的策略感到熟悉。还要意识到，如果这是一个执行数百次或数千次的 for 循环，而你对释放分数不够谨慎，你会迅速积累大量浪费的内存空间。

for 循环完成后，使用 convertToNum 方法将最终结果显示为十进制值。你只剩下两个对象需要释放：aFraction 和存储在 sum 中的最终 Fraction 对象。程序执行随后完成。

输出显示了我们在 MacBook Air 上分三次运行程序时发生的情况。第一次，计算了级数的和，并显示了结果值 0.99975。第三次，我们使用 n 为 15 的值运行了程序，得到了非常接近 1 的结果。

### 扩展类定义和接口文件

你现在已经开发了一小套用于处理分数的方法。事实上，下面是完整的接口文件，以便你可以看到你用这个类完成了所有工作：

```
#import <Foundation/Foundation.h>

// Define the Fraction class

@interface Fraction : NSObject
{
    int numerator;
    int denominator;
}

@property int numerator, denominator;

-(void) print;
-(double) convertToNum;
-(Fraction *) add: (Fraction *) f;
-(void) reduce;
@end
```

你可能不需要处理分数，但这些示例展示了如何通过添加新方法来不断完善和扩展类。你可以将这个接口文件交给另一个处理分数的人，这对于该人来说足以编写处理分数的程序。如果该人需要添加新方法，他可以直接通过扩展类定义来完成，也可以通过定义自己的子类并添加自己的新方法来间接完成。你将在下一章学习如何做到这一点。

### 练习

- 1. 向 Fraction 类添加以下方法，以完善分数的算术运算。在每种情况下，在方法内缩减结果：
  // Subtract argument from receiver
  // (Fraction *) subtract: (Fraction *) f;
  // Multiply receiver by argument
  // (Fraction *) multiply: (Fraction *) f;
  // Divide receiver by argument
  // (Fraction *) divide: (Fraction *) f;

- 2. 修改 Fraction 类的 print 方法，使其接受一个可选的 BOOL 参数，指示分数是否应为显示而缩减。如果需要缩减，请确保不对分数本身进行任何永久更改。

- 3. 修改程序 7.7，使其也将结果和显示为分数，而不仅仅是实数。

- 4. 你的 Fraction 类能否处理负分数？例如，你能否将 -1/4 和 -1/2 相加并得到正确结果？当你认为自己有答案时，编写一个测试程序来尝试。

- 5. 修改 Fraction 的 print 方法，以将大于 1 的分数显示为带分数。例如，分数 5/3 应显示为 2 1/3。

- 6. 第 4 章“数据类型和表达式”中的练习 7 定义了一个名为 Complex 的新类，用于处理复数虚数。添加一个名为 add: 的新方法，可用于添加两个复数。要添加两个复数，只需将实部和虚部相加，如下所示：
  (5.3 + 7i) + (2.7 + 4i) = 8 + 11i
  让 add: 方法将结果作为新的 Complex 号存储并返回，基于以下方法声明：
  - (Complex *) add: (Complex *) complexNum;
  确保在测试程序中解决任何潜在的内存泄漏问题。

- 7. 鉴于在第 4 章练习 7 中开发的 Complex 类以及本章练习 6 中所做的扩展，创建单独的 complex.h 和 complex.m 接口和实现文件。创建一个单独的测试程序文件来测试一切。

## 第 8 章 继承

在本章中，你将学习使面向对象编程如此强大的关键原则之一。通过继承的概念，你将在现有类定义的基础上构建，并将其定制为你自己的应用程序。

### 一切始于根

你在第 3 章“类、对象和方法”中了解了父类的概念。父类本身也可以有父类。没有父类的类位于层次结构的顶部，称为根类。在 Objective-C 中，你有能力定义自己的根类，但通常你不希望这样做。相反，你希望利用现有的类。到目前为止我们定义的所有类都是名为 NSObject 的根类的后代，你在接口文件中像这样指定它：

```
@interface Fraction: NSObject
...
@end
```

Fraction 类派生自 NSObject 类。因为 NSObject 位于层次结构的顶部（即其上没有类），所以它被称为根类，如图 8.1 所示。Fraction 类称为子类。

![](img/baa6a987bf81f56f303131b940ee64a8_167_0.png)

图 8.1 根类和子类

## 158 第 8 章 继承

从术语角度来看，我们可以谈论类、子类和父类。类似地，我们可以谈论类、子类和超类。你应该熟悉这两种术语。

每当定义一个新类（新根类除外）时，该类会继承某些属性。例如，来自父类的所有实例变量和方法都隐式成为新类定义的一部分。这意味着子类可以直接访问这些方法和实例变量，就好像它们直接在类定义中定义一样。

一个简单的例子（虽然有些牵强）有助于说明这一关键的继承概念。以下是一个名为 ClassA 的对象的声明，它具有一个名为 initVar 的方法：

```objective-c
@interface ClassA: NSObject
{
    int x;
}
-(void) initVar;
@end
```

initVar 方法只是将 ClassA 的实例变量的值设置为 100：

```objective-c
@implementation ClassA
-(void) initVar
{
    x = 100;
}
@end
```

现在让我们也定义一个名为 ClassB 的类：

```objective-c
@interface ClassB: ClassA
-(void) printVar;
@end
```

声明的第一行

```objective-c
@interface ClassB: ClassA
```

说明，ClassB 不是 NSObject 的子类，而是 ClassA 的子类。因此，虽然 ClassA 的父类（或超类）是 NSObject，但 ClassB 的父类是 ClassA，图 8.2 说明了这一点。

如图 8.2 所示，根类没有超类，而位于层次结构底部的 ClassB 没有子类。因此，ClassA 是 NSObject 的子类，ClassB 是 ClassA 的子类，也是 NSObject 的子类（从技术上讲，它是子子类或孙类）。此外，NSObject 是 ClassA 的超类，而 ClassA 是 ClassB 的超类。

NSObject 也是 ClassB 的超类，因为它在其层次结构中更靠下的位置存在。

以下是 ClassB 的完整声明，它定义了一个名为 printVar 的方法：

```objective-c
@interface ClassB: ClassA
```




## 第 8 章 继承

-(void) printVar;
@end

@implementation ClassB
-(void) printVar
{
    NSLog(@"%x %i", x);
}
@end

printVar 方法打印实例变量 x 的值，但你在 ClassB 中并未定义任何实例变量。这是因为 ClassB 是 ClassA 的子类——因此，它继承了 ClassA 的所有实例变量（在此例中，只有一个）。图 8.3 展示了这一点。

![](img/baa6a987bf81f56f303131b940ee64a8_169_0.png)

![](img/baa6a987bf81f56f303131b940ee64a8_169_1.png)

（当然，图 8.3 未显示从 NSObject 类继承的任何方法或实例变量——有好几个。）

让我们通过将所有内容整合到一个完整的程序示例中来看看这是如何工作的。为简洁起见，我们将所有类声明和定义放入一个文件中（参见程序 8.1）。

### 程序 8.1

```objc
// Simple example to illustrate inheritance
#import <Foundation/Foundation.h>

// ClassA declaration and definition
@interface ClassA: NSObject
{
    int x;
}
-(void) initVar;
@end

@implementation ClassA
-(void) initVar
{
    x = 100;
}
@end

// Class B declaration and definition
@interface ClassB : ClassA
-(void) printVar;
@end

@implementation ClassB
-(void) printVar
{
    NSLog (@"x = %i", x);
}
@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    ClassB *b = [[ClassB alloc] init];

    [b initVar];    // will use inherited method
    [b printVar];   // reveal value of x;

    [b release];
    [pool drain];

    return 0;
}
```

### 程序 8.1 输出

```
x = 100
```

首先，你将 b 定义为一个 Class 对象。在分配并初始化 b 之后，你向其发送消息以应用 initVar 方法。但回顾 ClassB 的定义，你会发现你从未定义过这样的方法。initVar 是在 ClassA 中定义的，因为 ClassA 是 ClassB 的父类，ClassB 得以使用 ClassA 的所有方法。因此，对于 ClassB 来说，initVar 是一个继承方法。

> 注意
> 我们在此之前简要提到过，alloc 和 init 是你一直在使用的方法，但它们从未在你的类中定义。这是因为你利用了它们是继承方法这一事实。

在向 b 发送 initVar 消息后，你调用 printVar 方法来显示实例变量 x 的值。x = 100 的输出证实了 printVar 能够访问这个实例变量。这是因为，与 initVar 方法一样，它也是被继承的。

请记住，继承的概念贯穿整个链条。因此，如果你定义了一个名为 ClassC 的新类，其父类是 ClassB，如下所示

```objc
@interface ClassC: ClassB
...
@end
```

那么 ClassC 将继承 ClassB 的所有方法和实例变量，而 ClassB 又继承了 ClassA 的所有方法和实例变量，ClassA 又继承了 Object 的所有方法和实例变量。

请务必理解，类的每个实例都有自己的实例变量，即使它们是继承的。因此，ClassC 对象和 ClassB 对象各自都有自己不同的实例变量。

### 寻找正确的方法

当你向对象发送消息时，你可能会想知道如何为该对象选择正确的方法。规则实际上非常简单。首先，检查对象所属的类，看是否在该类中明确定义了特定名称的方法。如果是，则使用该方法。如果未在那里定义，则检查父类。如果方法在那里定义，则使用该方法。如果不是，搜索将继续。

会检查父类，直到发生以下两种情况之一：要么找到包含指定方法的类，要么一直追溯到根类后仍未找到该方法。如果是前一种情况，一切就绪；如果是后一种情况，你就有问题了，并且会生成如下所示的警告消息：

```
warning: 'ClassB' may not respond to '-inity'
```

在这种情况下，你无意中试图向类型为 ClassB 的变量发送名为 inity 的消息。编译器告诉你，该类类型的变量不知道如何响应这样的方法。同样，这是在检查 Class 的方法及其父类的方法，一直追溯到根类（在此例中为 NSObject）后确定的。

在某些情况下，如果未找到方法，则不会生成消息。这涉及使用一种称为转发的机制，在第 9 章“多态、动态类型和动态绑定”中简要讨论。

### 通过继承进行扩展：添加新方法

继承常用于扩展类。例如，假设你刚刚被分配开发一些用于处理 2D 图形对象（如矩形、圆形和三角形）的类的任务。目前，我们只关注矩形。让我们回到第 4 章“数据类型和表达式”的练习 7，并从该示例的 @interface 部分开始：

```objc
@interface Rectangle: NSObject
{
    int width;
    int height;
}

@property int width, height;
-(int) area;
-(int) perimeter;
@end
```

你将拥有合成方法来设置矩形的宽度和高度并返回这些值，以及你自己的方法来计算其面积和周长。让我们添加一个方法，允许你用同一条消息调用来设置矩形的宽度和高度，如下所示：

```objc
-(void) setWidth: (int) w andHeight: (int) h;
```

假设你将这个新类声明输入到名为 Rectangle.h 的文件中。实现文件 Rectangle.m 可能如下所示：

```objc
#import "Rectangle.h"

@implementation Rectangle
@synthesize width, height;
-(void) setWidth: (int) w andHeight: (int) h
{
    width = w;
    height = h;
}

-(int) area
{
    return width * height;
}

-(int) perimeter
{
    return (width + height) * 2;
}
@end
```

每个方法定义都足够简单：程序 8.2 显示了一个用于测试的 main 例程。

### 程序 8.2

```objc
#import "Rectangle.h"
#import <stdio.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Rectangle *myRect = [[Rectangle alloc] init];
    [myRect setWidth: 5 andHeight: 8];
    NSLog (@"w = %i, h = %i",
        myRect.width, myRect.height);
    NSLog (@"area = %i, perimeter = %i",
        [myRect area], [myRect perimeter]);
    [myRect release];
    [pool drain];
    return 0;
}
```

### 程序 8.2 输出

Rectangle: w = 5, h = 8
Area = 40, Perimeter = 26

myRect 被分配并初始化；然后其宽度设置为 5，高度设置为 8。第一个 printf 调用验证了这一点。接下来，通过适当的消息调用计算矩形的面积和周长，并将返回的值交给 NSLog 进行显示。

## 第 8 章 继承

假设你现在需要处理正方形。你可以定义一个名为 Square 的新类，并在其中定义与 Rectangle 类类似的方法。或者，你可以认识到正方形只是矩形的一种特殊情况，其宽度和高度碰巧相同。

因此，处理此问题的一个简单方法是创建一个名为 Square 的新类，并使其成为 Rectangle 的子类。这样，你除了定义自己的方法外，还可以使用 Rectangle 的所有方法和变量。目前，你可能想要添加的唯一方法是将正方形的边设置为特定值并检索该值。程序 8.3 显示了新 Square 类的接口和实现文件。

### 程序 8.3 Square.h 接口文件

```objc
#import "Rectangle.h"

@interface Square: Rectangle
-(void) setSide: (int) s;
-(int) side;
@end
```

### 程序 8.3 Square.m 实现文件

```objc
#import "Square.h"

@implementation Square
-(void) setSide: (int) s
{
    [self setWidth: s andHeight: s];
}

-(int) side
{
    return width;
}
@end
```

注意你在这里所做的。你将 Square 类定义为 Rectangle 的子类，后者在头文件 Rectangle.h 中声明。你不需要在这里添加任何实例变量，但你确实添加了名为 setSide: 和 side 的新方法。

正方形只有一条边，但在内部你将其表示为两个数字——这没关系。所有这些对 Square 类的用户都是隐藏的。如果有必要，你随时可以稍后重新定义 Square 类，该类的任何用户都不必担心内部细节，因为前面讨论过的数据封装概念。

setSide: 方法利用了这样一个事实：你已经有一个从 Rectangle 类继承的方法，用于设置矩形的宽度和高度值。




### 通过继承进行扩展：添加新方法

因此，setSide: 调用 Rectangle 类中的 setWidth:andHeight: 方法，将参数 s 作为宽度和高度的值传递。你实际上不需要做其他事情。使用 Square 对象的人现在可以通过 setSide: 设置正方形的尺寸，并可以利用 Rectangle 类中的方法来计算正方形的面积、周长等等。程序 8.3 显示了你新 Square 类的测试程序和输出。

### 程序 8.3 测试程序

```
#import "Square.h"
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Square *mySquare = [[Square alloc] init];

    [mySquare setSide: 5];

    NSLog (@"Square s = %i", [mySquare side]);
    NSLog (@"Area = %i, Perimeter = %i.",
        [mySquare area], [mySquare perimeter]);

    [mySquare release];

    [pool drain];

    return 0;
}
```

### 程序 8.3 输出

```
Square s = 5
Area = 25, Perimeter = 20
```

你定义 Square 类的方式是使用 Objective-C 处理类的一种基本技术：扩展你或他人已经完成的工作以满足你的需求。此外，一种称为“类别（categories）”的机制使你能够以模块化的方式向现有类定义添加新方法——也就是说，无需不断向同一接口和实现文件中添加新定义。当你想要对没有源代码访问权限的类执行此操作时，这尤其方便。你将在第 11 章“Tying Up Some Loose Ends”中了解类别。

### 点类与内存分配

Rectangle 类仅存储矩形的尺寸。在实际的图形应用程序中，你可能需要跟踪各种额外信息，例如矩形的填充颜色、线条颜色、窗口内的位置（原点）等等。你可以轻松地扩展类来实现这一点。目前，让我们先探讨矩形原点的概念。假设“原点”是指矩形左下角在某个笛卡尔坐标系（x, y）中的位置。如果你正在编写一个绘图应用程序，这个点可能表示矩形在窗口中的位置，如图 8.4 所示。

![](img/baa6a987bf81f56f303131b940ee64a8_176_0.png)

图 8.4 窗口中绘制的矩形

在图 8.4 中，矩形的原点显示在 (x1, y1)。
你可以扩展 Rectangle 类，将矩形原点的 x、y 坐标作为两个独立的值来存储。或者，你可能意识到，在开发图形应用程序时，你将不得不处理大量坐标，因此决定定义一个名为 XYPoint 的类（你可能还记得这是第 3 章练习 7 中的问题）：

```
#import <Foundation/Foundation.h>

@interface XYPoint: NSObject
{
    int x;
    int y;
}
@property int x, y;

-(void) setX: (int) xVal andY: (int) yVal;
@end
```

现在让我们回到 Rectangle 类。你希望能够存储矩形的原点，因此你将向 Rectangle 类的定义中添加另一个名为 origin 的实例变量：

```
@interface Rectangle: NSObject
{
    int width;
    int height;
    XYPoint *origin;
}
...
```

添加一个方法来设置和获取矩形的原点似乎是合理的。为了说明一个重要点，我们现在不会为原点合成访问器方法：相反，我们将自己编写它们。

### @class 指令

现在你可以处理矩形（以及正方形），并能够设置它们的宽度、高度和原点。首先，让我们完整地看一下 Rectangle.h 接口文件：

```
#import <Foundation/Foundation.h>

@class XYPoint;
@interface Rectangle: NSObject
{
    int width;
    int height;
    XYPoint *origin;
}

@property int width, height;

-(XYPoint *) origin;
-(void) setOrigin: (XYPoint *) pt;
-(void) setWidth: (int) w andHeight: (int) h;
-(int) area;
-(int) perimeter;
@end
```

你在 Rectangle.h 头文件中使用了一个新指令：

```
@class XYPoint;
```

你需要这样做是因为编译器需要知道 XYPoint 是什么，当它作为矩形定义的实例变量出现时。类名也分别用于 setOrigin: 和 origin 方法的参数和返回类型声明中。你还有另一种选择。你可以改为导入头文件，如下所示：

```
#import "XYPoint.h"
```

168 第 8 章 继承

使用 @class 指令更高效，因为编译器不需要处理整个 XYPoint.h 文件（尽管它相当小）；它只需要知道 XYPoint 是一个类的名称。如果你需要引用 XYPoint 类的某个方法，@class 指令就不够了，因为编译器需要更多信息；它需要知道该方法接受多少个参数、参数的类型是什么，以及方法的返回类型是什么。

让我们为你的新 XYPoint 类和 Rectangle 方法填空，以便你可以在程序中测试一切。首先，程序 8.4 显示了你 XYPoint 类的实现文件。首先，程序 8.4 显示了 Rectangle 类的新方法。

### 程序 8.4 Rectangle.m 添加的方法

```
#import "XYPoint.h"

-(void) setOrigin: (XYPoint *) pt
{
    origin = pt;
}

-(XYPoint *) origin
{
    return origin;
}
@end
```

以下是 XYPoint 和 Rectangle 类的完整定义，随后是一个用于尝试它们的测试程序。

### 程序 8.4 XYPoint.h 接口文件

```
#import <Foundation/Foundation.h>

@interface XYPoint: NSObject
{
    int x;
    int y;
}
@property int x, y;

-(void) setX: (int) xVal andY: (int) yVal;
@end
```

### 程序 8.4 XYPoint.m 实现文件

```
#import "XYPoint.h"

@implementation XYPoint

@synthesize x, y;
-(void) setX: (int) xVal andY: (int) yVal
{
    x = xVal;
    y = yVal;
}
@end
```

### 程序 8.4 Rectangle.h 接口文件

```
#import <Foundation/Foundation.h>

@class XYPoint;
@interface Rectangle: NSObject
{
    int width, height;
    XYPoint *origin;
}
@property int width, height;

-(XYPoint *) origin;
-(void) setOrigin: (XYPoint *) pt;
-(void) setWidth: (int) w andHeight: (int) h;
-(int) area;
-(int) perimeter;
@end
```

### 程序 8.4 Rectangle.m 实现文件

```
#import "Rectangle.h"

@implementation Rectangle

@synthesize width, height;

-(void) setWidth: (int) w andHeight: (int) h
{
    width = w;
    height = h;
}
-(void) setOrigin: (XYPoint *) pt
{
    origin = pt;
}
-(int) area
{
    return width * height;
}
-(int) perimeter
{
    return (width + height) * 2;
}
-(XYPoint *) origin
{
    return origin;
}
@end
```

### 程序 8.4 测试程序

```
#import "Rectangle.h"
#import "XYPoint.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Rectangle *myRect = [[Rectangle alloc] init];
    XYPoint *myPoint = [[XYPoint alloc] init];

    [myPoint setX: 100 andY: 200];

    [myRect setWidth: 5 andHeight: 8];
    myRect.origin = myPoint;

    NSLog (@"rectangle w = %i, h = %i",
        myRect.width, myRect.height);

    NSLog (@"origin at (%i, %i)",
       myRect.origin.x, myRect.origin.y);

    NSLog (@"area = %i, Perimeter = %i",
       [myRect area], [myRect perimeter]);
    [myRect release];
    [myPoint release];

    [pool drain];
    return 0;
}
```

### 程序 8.4 输出

Rectangle w = 5, h = 8
Origin at (100, 200)
Area = 40, Perimeter = 26

在 main 例程中，你分配并初始化了一个名为 myRect 的矩形和一个名为 myPoint 的点。使用 setX:andY: 方法，你将 myPoint 设置为 (100, 200)。在将矩形的宽度和高度分别设置为 5 和 8 之后，你调用了 setOrigin 方法，将矩形的原点设置为 myPoint 指示的点。随后的三个 printf 调用检索并打印这些值。表达式

myRect.origin.x

获取由访问器方法 origin 返回的 XYPoint 对象，并应用点运算符来获取矩形原点的 x 坐标。以类似的方式，以下表达式获取矩形原点的 y 坐标：

myRect.origin.y

### 拥有其对象的类

你能解释程序 8.5 的输出吗？

### 程序 8.5

```
#import "Rectangle.h"
#import "XYPoint.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    Rectangle *myRect = [[Rectangle alloc] init];
    XYPoint *myPoint = [[XYPoint alloc] init];
```


## 第 8 章 继承

```
[myPoint setX: 100 andY: 200];
[myRect setWidth: 5 andHeight: 8];
myRect.origin = myPoint;
NSLog (@"Origin at (%i, %i)",
myRect.origin.x, myRect.origin.y);
[myPoint setX: 50 andY: 50];
NSLog (@"Origin at (%i, %i)",
myRect.origin.x, myRect.origin.y);
[myRect release];
[myPoint release];
[pool drain];
return 0;
}
```

### 程序 8.5 输出

原点位于 (100, 200)
原点位于 (50, 50)

你在程序中将 XYPoint myPoint 从 (100, 200) 改为了 (50, 50)，显然这也改变了矩形的原点！但为什么会这样呢？你并没有显式地重置矩形的原点，那矩形的原点为什么会变化呢？如果你回到 setOrigin: 方法的定义，或许就能明白原因：

```
-(void) setOrigin: (XYPoint *) pt {
origin = pt;
}
```

当使用表达式
myOrigin = myPoint;

调用 setOrigin: 方法时，myPoint 的值作为参数传递给该方法。这个值指向内存中存储该 XYPoint 对象的位置，如图 8.5 所示。

![](img/baa6a987bf81f56f303131b940ee64a8_182_0.png)

图 8.5 内存中的 XYPoint 对象 myPoint

存储在 myPoint 中的那个值（即指向内存的指针）被复制到方法内部定义的局部变量 pt 中。现在 pt 和 myPoint 都引用内存中存储的相同数据。图 8.6 说明了这一点。

![](img/baa6a987bf81f56f303131b940ee64a8_183_0.png)

图 8.6 将矩形的原点传递给方法

当在方法内部将 origin 变量设置为 pt 时，pt 中存储的指针被复制到实例变量 origin 中，如图 8.7 所示。

![](img/baa6a987bf81f56f303131b940ee64a8_183_1.png)

图 8.7 设置矩形的原点

因为 myPoint 和 myRect 中存储的 origin 变量（以及局部变量 pt）都引用内存中的同一区域，所以当你随后将 myPoint 的值更改为 (50, 50) 时，矩形的原点也会随之改变。

你可以通过修改 setOrigin: 方法来避免这个问题，使其分配自己的点并将原点设置为该点。如下所示：

```
-(void) setOrigin: (XYPoint *) pt
{
    origin = [[XYPoint alloc] init];
    [origin setX: pt.x andY: pt.y];
}
```

该方法首先分配并初始化一个新的 XYPoint。消息表达式

```
[origin setX: pt.x andY: pt.y];
```

将新分配的 XYPoint 设置为方法参数的 x、y 坐标。请研究这个消息表达式，直到你完全理解其工作原理。

对 setOrigin: 方法的更改意味着每个 Rectangle 实例现在拥有自己的 XYPoint 实例。尽管它现在负责为该 XYPoint 分配内存，但也应该负责释放该内存。一般来说，当一个类包含其他对象时，有时你会希望它拥有其中一些或全部对象。在矩形的情况下，Rectangle 类拥有其 origin 对象是合理的，因为这是矩形的基本属性。

但是，你如何释放 origin 使用的内存呢？释放矩形的内存并不会同时释放你为 origin 分配的内存。释放内存的一种方法是在 main 中插入如下一行：

```
[myRect origin] release;
```

这将释放 origin 方法返回的 XYPoint 对象。你必须在释放 Rectangle 对象本身的内存之前执行此操作，因为对象的内存释放后，对象中包含的任何变量都无效。因此，正确的代码顺序如下：

```
[myRect origin] release; // Release the origin's memory
[myRect release]; // Release the rectangle's memory
```

自己记住要释放 origin 的内存确实有点麻烦。毕竟，分配它的不是你，而是 Rectangle 类。在下一节“重写方法”中，你将学习如何让 Rectangle 释放内存。

使用你修改后的方法，重新编译并重新运行程序 8.5 会产生图 8.8 所示的错误消息。

![](img/baa6a987bf81f56f303131b940ee64a8_184_0.png)

图 8.8 编译器错误消息

哎呀！这里的问题是，你在修改后的程序中使用了一些 XYPoint 类的方法，因此编译器需要关于它的更多信息，而 @class 指令提供的信息不够。在这种情况下，你必须返回并用 import 替换该指令，如下所示：

```
#import "XYPoint.h"
```

### 程序 8.5B 输出

```
Origin at (100, 200)
Origin at (100, 200)
```

这就好多了。这次，在 main 中将 myPoint 的值更改为 (50, 50) 对矩形的原点没有影响，因为在 Rectangle 的 setOrigin 方法中对点进行了副本复制。顺便说一句，我们在这里没有合成 origin 方法，因为合成的 setter 方法 setOrigin: 的行为将与你最初编写的方法相同。也就是说，默认情况下，合成 setter 的操作只是简单地复制对象指针，而不是对象本身。
你可以合成另一种类型的 setter 方法，它确实会复制对象。但是，要做到这一点，你需要学习如何编写特殊的复制方法。我们将在第 17 章“内存管理”中重新讨论这个话题。

### 重写方法

我们在本章前面提到过，你无法通过继承来删除或减少方法。但是，你可以通过重写来更改继承方法的定义。

回到你的两个类 ClassA 和 ClassB，假设你想为 ClassB 编写自己的 initVar 方法。你已经知道 ClassB 将继承在 ClassA 中定义的 initVar 方法，但你可以定义一个同名的新方法来替换继承的方法吗？答案是肯定的，你只需定义一个同名的新方法即可。与父类同名定义的方法将替换（或重写）继承的定义。你的新方法必须具有与你要重写的方法相同的返回类型，并接受相同数量和类型的参数。

### 程序 8.6

```
// Overriding Methods

#import <Foundation/Foundation.h>

// ClassA declaration and definition

@interface ClassA: NSObject
{
    int x;
}

-(void) initVar;
@end

@implementation ClassA
-(void) initVar
{
    x = 100;
}
@end
// ClassB declaration and definition
@interface ClassB: ClassA
-(void) initVar;
-(void) printVar;
@end

// Implementation ClassB
-(void) initVar // added method
{
x = 200;
}

-(void) printVar
{
NSLog (@"x = %i", x);
}
@end

int main (int argc, char *argv[])
{
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
ClassB *b = [[ClassB alloc] init];
[b initVar]; // uses overriding method in B
[b printVar]; // reveal value of x;
[b release];
[pool drain];
return 0;
}
```

### 程序 8.6 输出

x = 200

显然，消息
[b initVar];

会导致使用在 ClassB 中定义的 initVar 方法，而不是在 ClassA 中定义的方法，这与之前的示例情况不同。图 8.9 说明了这一点。

![](img/baa6a987bf81f56f303131b940ee64a8_187_0.png)

### 选择哪个方法？

我们介绍了系统如何向上搜索层次结构以查找应用于对象的方法。如果你在不同的类中具有同名方法，则根据消息接收者的类来选择正确的方法。程序 8.7 使用与之前相同的 classA 和 classB 类定义。

### 程序 8.7

```
#import <Foundation/Foundation.h>

// insert definitions for ClassA and ClassB here

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    ClassA *a = [[ClassA alloc] init];
    ClassB *b = [[ClassB alloc] init];

    [a initVar];        // uses ClassA method
    [a printVar];       // reveal value of x;

    [b initVar];        // use overriding ClassB method
    [b printVar];       // reveal value of x;
    [a release];
    [b release];

    [pool drain];

    return 0;
}
```

构建此程序时，你会收到此警告消息：
warning: 'ClassA' may not respond to '-printVar'

这里发生了什么？我们在前一节中讨论过这个问题。请看一下 classA 的声明：

```
// ClassA declaration and definition
```




## 第 8 章 继承

```
@interface ClassA: NSObject
{
    int x;
}
-(void) initVar;
@end
```

请注意，未声明 printVar 方法。该方法在 ClassB 中声明和定义。因此，尽管 ClassA 对象及其后代可以通过继承使用此方法，但 ClassA 对象不能，因为该方法在层次结构中更靠下的位置定义。

> **注意** 你可以以某种方式强制使用此方法，但我们在此不深入探讨——此外，这不是良好的编程实践。

回到我们的示例，让我们向 ClassA 添加一个 printVar 方法，以便你可以显示其实例变量的值：

// ClassA 的声明和定义

```
@interface ClassA: NSObject
{
    int x;
}
-(void) initVar;
-(void) printVar;
@end

@implementation ClassA
-(void) initVar
{
    x = 100;
}

-(void) printVar
{
    NSLog (@"x = %i", x);
}

@end
```

ClassB 的声明和定义保持不变。让我们再次尝试编译和运行此程序。

## 程序 8.7 输出

```
x = 100
x = 200
```

现在我们可以讨论实际示例了。首先，a 和 b 分别被定义为 ClassA 和 ClassB 对象。在分配和初始化后，向 a 发送一条消息，要求它应用 initVar 方法。该方法在 ClassA 的定义中定义，因此选择此方法。该方法只是将实例变量 x 的值设置为 100 并返回。接下来，你刚刚添加到 ClassA 的 printVar 方法被调用以显示 x 的值。

与 ClassA 对象一样，ClassB 对象 b 被分配和初始化，其实例变量 x 被设置为 200，最后显示其值。

请务必理解，根据 a 和 b 属于哪个类，如何为它们选择正确的方法。这是 Objective-C 中面向对象编程的基本概念。

作为练习，考虑从 ClassB 中删除 printVar 方法。这样可行吗？为什么或为什么不？

### 重写 dealloc 方法和 super 关键字

现在你知道如何重写方法了，让我们回到程序 8.5B 以学习释放 origin 所占内存的更好方法。setOrigin: 方法现在分配其自己的 XYPoint origin 对象，你有责任释放其内存。程序 8.6 中使用的方法是让 main 通过类似以下的语句释放该内存：

```
[myRect origin release];
```

你不必担心释放类的所有单个成员；你可以重写继承的 dealloc 方法（它从 NSObject 继承）并在其中释放 origin 的内存。

> **注意**
> 你不重写 release 方法——你重写 dealloc 方法。正如你将在后面章节中学到的，release 有时会放弃对象使用的内存，有时不会。只有当没有其他对象引用该对象时，它才会放弃对象占用的内存。它通过调用对象的 dealloc 方法来实现这一点，该方法实际释放内存。

如果你决定重写 dealloc，你还必须确保释放不仅由你自己的实例变量占用的内存，还有任何继承的实例变量占用的内存。

为此，你需要利用特殊关键字 super，它指的是消息接收者的父类。你可以向 super 发送消息以执行重写的方法。这是此关键字最常见的用法。因此，消息表达式

```
[super release];
```

当在方法内部使用时，会调用在父类中定义（或由父类继承）的 release 方法。该方法在消息接收者上调用——换句话说，即在 self 上。

因此，为你的 Rectangle 类重写 dealloc 方法的策略是：首先释放 origin 占用的内存，然后调用父类的 dealloc 方法来完成工作。这将释放 Rectangle 对象本身占用的内存。以下是新方法：

```
-(id) dealloc
{
    if (origin)
        [origin release];

    return [super dealloc];
}
```

dealloc 方法定义为返回 id 类型的值。你可以通过查看头文件 <NSObject.h> 中的声明来知道这一点。在 dealloc 方法内部，会进行测试以查看 origin 是否非零，然后再释放它。矩形的 origin 可能从未被设置；在这种情况下，它具有默认值零。然后我们调用父类的 dealloc 方法，这是 Rectangle 类如果没有重写就会继承的相同方法。

你也可以将 dealloc 方法更简单地写为

```
-(id) dealloc
{
    [origin release];

    return [super dealloc];
}
```

因为向 nil 对象发送消息是可以的。另外，你在这里小心地释放 origin 而不是 dealloc 它。如果没有其他对象使用 origin，release 最终也会在 origin 上调用 dealloc 方法来释放其空间。

有了新方法，你现在只需释放分配的矩形，而无需担心它们包含的 XYPoint 对象。程序 8.5 中显示的两条 release 消息现在足以释放程序中分配的所有对象，包括 setOrigin: 创建的 XYPoint 对象：

```
[myRect release];
[myPoint release];
```

还有一个问题。如果你在程序执行期间将单个 Rectangle 对象的 origin 设置为不同值，则必须在分配和分配新 origin 之前释放旧 origin 占用的内存。例如，考虑以下代码序列：

```
myRect.origin = startPoint;
...
```

```
myRect.origin = endPoint;
...
[startPoint release];
[endPoint release];
[myRect release];
```

存储在 myRect 的 origin 成员中的 XYPoint startPoint 的副本不会被释放，因为它被存储在那里的第二个 origin（endPoint）覆盖了；当矩形本身被释放时，基于你的新释放方法，该 origin 会被正确释放。

你必须确保，在为矩形设置新 origin 之前，旧的 origin 已被释放。你可以在 setOrigin: 方法中这样处理，如下所示：

```
-(void) setOrigin: (XYPoint *) pt
{
    if (origin)
        [origin release];

    origin = [[XYPoint alloc] init];

    [origin setX: pt.x andY: pt.y];
}
```

幸运的是，当你合成访问器方法时，你还可以让编译器自动为你处理此问题。

### 通过继承扩展：添加新实例变量

你不仅可以添加新方法来有效扩展类的定义，还可以添加新实例变量。在两种情况下，效果都是累积的。你永远不能通过继承减少方法或实例变量；你只能添加——或者，在方法的情况下，添加或重写。

让我们回到我们简单的 ClassA 和 ClassB 类并做一些更改。向 ClassB 添加一个新实例变量 y，如下所示：

```
@interface ClassB : ClassA
{
    int y;
}
-(void) printVar;
@end
```

尽管 ClassB 可能看起来只有一个名为 y 的实例变量，基于前面的声明，但实际上它有两个：它从 ClassA 继承变量 x 并添加其自己的实例变量 y。

> **注意**
> 当然，它也有从 NSObject 类继承的实例变量，但我们暂时选择忽略这个细节。

让我们将此整合到一个简单示例中以说明此概念（参见程序 8.8）。

## 程序 8.8

```
// Extension of instance variables
#import <Foundation/Foundation.h>
// Class A declaration and definition
@interface ClassA: NSObject
{
    int x;
}
-(void) initVar;
@end
@implementation ClassA
-(void) initVar
{
    x = 100;
}
@end
// ClassB declaration and definition
@interface ClassB: ClassA
{
    int y;
}
-(void) initVar;
-(void) printVar;
@end
@implementation ClassB
-(void) initVar
{
    x = 200;
    y = 300;
}
-(void) printVar
{


## 程序 8.8 输出

```
NSLog(@"x = %i", x);
NSLog(@"y = %i", y);
}
@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    ClassB *b = [[ClassB alloc] init];

    [b initVar];   // uses overriding method in ClassB
    [b printVar];  // reveal values of x and y;

    [b release];
    [pool drain];
    return 0;
}
```

x = 200
y = 300

ClassB 对象 b 通过调用在 ClassB 中定义的 initVar 方法进行初始化。请回顾，此方法重写了来自 ClassA 的 initVar 方法。该方法还将从 ClassA 继承的 x 的值设置为 200，将在 ClassB 中定义的 y 的值设置为 300。接下来，使用 printVar 方法显示这两个实例变量的值。

围绕响应消息选择正确方法的理念，存在更多细微之处，特别是当接收者可能是多个类中的一个时。这是一个称为动态绑定的强大概念，也是下一章的主题。

### 抽象类

结束本章，还有比介绍一些术语更好的方式吗？我们在此处介绍它，因为它与继承概念直接相关。

有时创建类只是为了让他人更容易创建子类。出于这个原因，这些类被称为抽象类，或者说，抽象超类。方法和实例变量在类中定义，但没有人期望实际从该类创建实例。例如，考虑根对象 NSObject。你能想到从该类定义对象有什么用处吗？

第二部分，“基础框架”中介绍的 Foundation 框架，包含几个所谓的抽象类。例如，Foundation 的 NSNumber 类是一个抽象类，它是为将数字作为对象来处理而创建的。整数和浮点数通常具有不同的存储要求。NSNumber 为每种数值类型都有单独的子类。由于这些子类（与它们的抽象超类不同）实际存在，因此被称为具体子类。每个具体子类都隶属于 NSNumber 类，并统称为簇。当你向 NSNumber 类发送消息以创建新整数对象时，将使用适当的子类来分配整数对象所需的存储空间，并适当设置其值。这些子类实际上是私有的。你不会直接访问它们；它们是通过抽象超类间接访问的。抽象超类为处理所有类型的数字对象提供了一个通用接口，并使你免于需要知道数字对象中存储的是哪种数字类型以及如何设置和检索其值。

诚然，这场讨论可能有点“抽象”（抱歉）；别担心——在这里，对概念的基本掌握就足够了。

### 练习

- 1. 向程序 8.1 中添加一个名为 ClassC 的新类，它是 ClassB 的子类。创建一个 initVar 方法，将其实例变量 x 的值设置为 300。编写一个测试例程，声明 ClassA、ClassB 和 ClassC 对象，并调用它们各自的 initVar 方法。

- 2. 在处理高分辨率设备时，你可能需要使用一种坐标系统，它允许你将点指定为浮点数值，而不是简单的整数。修改本章中的 XYPoint 和 Rectangle 类，以处理浮点数。矩形的宽度、高度、面积和周长也都应支持浮点数。

- 3. 修改程序 8.1，添加一个名为 ClassB2 的新类，它和 ClassB 一样，是 ClassA 的子类。你能说出 ClassB 和 ClassB2 之间的关系吗？识别 Object 类、ClassA、ClassB 和 ClassB2 之间的层次关系。ClassB 的超类是什么？ClassB2 的超类是什么？一个类可以有多少个子类，可以有多少个超类？

- 4. 编写一个名为 translate: 的 Rectangle 方法，它接受一个名为 XYPoint (x, y) 的向量作为参数。使其按指定向量平移矩形的原点。

- 5. 定义一个名为 GraphicObject 的新类，并将其设为 NSObject 的子类。在新类中按如下方式定义实例变量：

```
int fillColor; // 32-bit color
BOOL filled; // is the object filled?
int lineColor; // 32-bit line color
```

编写方法以设置和检索先前定义的变量。
将 Rectangle 类设为 GraphicObject 的子类。
定义新类 Circle 和 Triangle，它们也是 GraphicObject 的子类。编写方法以设置和检索这些对象的各种参数，并计算圆的周长和面积，以及三角形的周长和面积。

- 6. 编写一个名为 intersect: 的 Rectangle 方法，它接受一个矩形作为参数，并返回一个表示两个矩形之间重叠区域的矩形。例如，给定图 8.10 中显示的两个矩形，该方法应返回一个矩形，其原点位于 (400, 420)，宽度为 50，高度为 60。

![](img/baa6a987bf81f56f303131b940ee64a8_195_0.png)

### 图 8.10 相交矩形

如果矩形不相交，则返回一个宽度和高度为零且原点位于 (0, 0) 的矩形。

- 7. 为 Rectangle 类编写一个名为 draw 的方法，它使用短划线和垂直条字符绘制矩形。以下代码序列

```
Rectangle *myRect = [[Rectangle alloc] init];
[myRect setWidth: 10 andHeight: 3];
[myRect draw];
[myRect release];
```

将产生以下输出：

![](img/baa6a987bf81f56f303131b940ee64a8_195_1.png)

## 多态、动态类型和动态绑定

在本章中，你将了解 Objective-C 语言的特性，这些特性使其成为一种强大的编程语言，并使其区别于其他一些面向对象编程语言，例如 C++。本章描述了三个关键概念：多态、动态类型和动态绑定。多态使得程序可以这样开发：不同类的对象可以定义共享相同名称的方法。动态类型将确定对象所属类的操作推迟到程序执行时。动态绑定将确定要在对象上调用的实际方法的操作推迟到程序执行时。

### 多态：相同名称，不同类

程序 9.1 显示了一个名为 Complex 的类的接口文件，该类用于在程序中表示复数。

### 程序 9.1 接口文件 Complex.h

```
// Interface file for Complex class

#import <Foundation/Foundation.h>

@interface Complex: NSObject
{
    double real;
    double imaginary;
}

@property double real, imaginary;

-(void) print;
-(void) setReal: (double) a andImaginary: (double) b;
-(Complex *) add: (Complex *) f;

@end
```

188 第 9 章 多态、动态类型和动态绑定

你应该已在第四章，“数据类型和表达式”的练习 6 中完成了此类的实现部分。我们添加了一个额外的 setReal:andImaginary: 方法，使你能够用单条消息设置数字的实部和虚部，并且还合成了访问器方法。如下所示。

### 程序 9.1 实现文件 Complex.m

```
// Implementation file for Complex.m
#import "Complex.h"
@implementation Complex
@synthesize real, imaginary;
-(void) print
{
    NSLog(@" %g + %gi ", real, imaginary);
}
-(void) setReal: (double) a andImaginary: (double) b
{
    real = a;
    imaginary = b;
}
-(Complex *) add: (Complex *) f
{
    Complex *result = [[Complex alloc] init];
    result.real = real + [f real];
    result.imaginary = imaginary + [f imaginary];
    return result;
}
@end
```

### 程序 9.1 测试程序 main.m

```
// Shared Method Names: Polymorphism
#import "Fraction.h"
#import "Complex.h"
int main (int argc, char *argv[])
{



```
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

Fraction *f1 = [[Fraction alloc] init];
Fraction *f2 = [[Fraction alloc] init];
Fraction *result = [[Fraction alloc] init];
Complex *c1 = [[Complex alloc] init];
Complex *c2 = [[Complex alloc] init];
Complex *compResult;

[f1 setTo: 10 over: 10];
[f2 setTo: 2 over: 15];

[c1 setReal: 10.0 andImaginary: 2.5];
[c2 setReal: -5.0 andImaginary: 3.2];

// add and print 2 complex numbers

[c1 print]; NSLog (@"   +"); [c2 print];
NSLog (@"   =");
compResult = [c1 add: c2];
[compResult print];

NSLog (@"\n");

[c1 release];
[c2 release];
[compResult release];

// add and print 2 fractions

[f1 print]; NSLog (@"   +"); [f2 print];
NSLog (@"   =");
result = [f1 add: f2];
[result print];

[f1 release];
[f2 release];
[result release];

// pool drain

[pool drain];

return 0;
}
```

## 190 第9章 多态、动态类型和动态绑定

## 程序9.1 输出

```
18 + 2.5i
- 5 + - 3.2i
----------------
13 + 5.71i
1/10
+
2/15
----------------
7/30
```

请注意，Fraction和Complex类都包含add:和print方法。因此，在执行消息表达式时

```
compResult = [c1 add: c2];
[compResult print];
```

系统如何知道执行哪些方法？很简单：Objective-C运行时知道c1（第一条消息的接收者）是一个Complex对象。因此，它会选择为Complex类定义的add:方法。

Objective-C运行时系统还确定compResult是一个Complex对象，因此它会选择Complex类中定义的print方法来显示加法结果。同样的讨论适用于以下消息表达式：

```
fracResult = [f1 add: f2];
[fracResult print];
```

> **注意**
> 
> 如第13章“底层语言特性”中更详细地描述，系统始终携带有关对象所属类的信息。这使它能够在运行时而不是编译时做出这些关键决策。

根据f1和fracResult的类，会选择Fraction类中的相应方法来计算消息表达式。

如前所述，在不同类之间共享相同方法名的能力称为多态性。多态性使你能够开发一组类，每个类都可以响应相同的方法名。每个类定义都封装了响应该特定方法所需的代码，这使其独立于其他类定义。这还使你能够稍后添加可以响应同名方法的新类。

**注意**
在离开本节之前，请注意，Fraction和Complex类都应负责释放其add:方法生成的结果，而不是测试程序。事实上，这些对象应该被自动释放。我们将在第18章“复制对象”中更详细地讨论这一点。

### 动态绑定和id类型

第4章简要介绍了id数据类型，并指出它是一种通用对象类型。也就是说，id可以用于存储属于任何类的对象。这种数据类型的真正威力在于在程序执行期间使用它在变量中存储不同类型的对象。请研究程序9.2及其相关输出。

## 程序9.2

```
// Illustrate Dynamic Typing and Binding

#import "Fraction.h"
#import "Complex.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    id      dataValue;
    Fraction *f1 = [[Fraction alloc] init];
    Complex *c1 = [[Complex alloc] init];

    [f1 setTo: 2 over: 5];
    [c1 setReal: 10.0 andImaginary: 2.5];

    // first dataValue gets a fraction
    dataValue = f1;
    [dataValue print];

    // now dataValue gets a complex number
    dataValue = c1;
    [dataValue print];

    [c1 release];
    [f1 release];

    [pool drain];

    return 0;
}
```

## 第9章 多态、动态类型和动态绑定

## 程序9.2 输出

```
2/5
10 + 2.5i
```

变量dataValue被声明为id对象类型。因此，dataValue可以用于保存程序中任何类型的对象。请注意，声明行中未使用星号：

```
id dataValue;
```

Fraction f1被设置为2/5，复数c1被设置为(10 + 2.5i)。赋值

```
dataValue = f1;
```

将Fraction f1存储在dataValue中。那么，你可以对dataValue做什么呢？嗯，你可以使用dataValue调用任何可用于Fraction对象的方法，即使dataValue的类型是id而不是Fraction。但是，如果dataValue可以存储任何类型的对象，系统如何知道调用哪个方法？也就是说，当它遇到消息表达式

```
[dataValue print];
```

它如何知道调用哪个print方法？你为Fraction和Complex类都定义了print方法。

如前所述，答案在于Objective-C系统始终跟踪对象所属的类。这也在于动态类型和动态绑定的概念——也就是说，系统在运行时而不是编译时动态决定对象的类，因此决定调用哪个方法。

因此，在程序执行期间，系统在向dataValue发送print消息之前，首先会检查dataValue中存储的对象的类。在程序9.2的第一种情况中，该变量包含一个Fraction，因此使用Fraction类中定义的print方法。这由程序的输出验证。

在第二种情况下，会发生同样的事情。首先，复数c1被赋值给dataValue。接下来，执行以下消息表达式：

```
[dataValue print];
```

这一次，因为dataValue包含属于Complex类的对象，所以会从该类中选择相应的print方法来执行。

这是一个简单的示例，但你可以将这一概念推广到更复杂的应用中。当与多态性结合时，动态绑定和动态类型使你能够轻松编写代码，这些代码可以向不同类的对象发送相同的消息。

例如，考虑一个可用于在屏幕上绘制图形对象的draw方法。你可能为每个图形对象（如文本、圆形、矩形、窗口等）定义了不同的draw方法。例如，如果要绘制的特定对象存储在名为currentObject的id变量中，你可以简单地通过向其发送draw消息来在屏幕上绘制它：

```
[currentObject draw];
```

你甚至可以先对其进行测试，以确保currentObject中存储的对象确实响应draw方法。你将在本章后面的“询问关于类的问题”部分中看到如何做到这一点。

### 编译时与运行时检查

因为id变量中存储的对象类型在编译时可能不确定，因此某些测试会推迟到运行时——即程序执行期间。

考虑以下代码序列：

```
Fraction *f1 = [[Fraction alloc] init];
[f1 setReal: 10.0 andImaginary: 2.5];
```

回想一下，setReal:andImaginary:方法适用于复数而不是分数，因此在编译包含这些行的程序时，会发出以下消息：

```
prog3.m: In function ‘main’:
prog3.m:13: warning: ‘Fraction’ does not respond to ‘setReal:andImaginary:’
```

Objective-C编译器知道f1是一个Fraction对象，因为它是以这种方式声明的。它还知道，当它看到消息表达式时

```
[f1 setReal: 10.0 andImaginary: 2.5];
```

Fraction类没有setReal:andImaginary:方法（也没有继承此方法）。因此，它会发出先前显示的警告消息。

现在考虑以下代码序列：

```
id dataValue = [[Fraction alloc] init];
...
[dataValue setReal: 10.0 andImaginary: 2.5];
```

这些行不会从编译器产生警告消息，因为编译器在处理源文件时不知道dataValue中存储的是什么类型的对象。

在运行包含这些行的程序之前，不会报告错误消息。错误看起来类似于这样：

```
obj: Fraction: does not recognize selector -setReal:andImaginary:
dynamics: received signal: Abort trap
When attempting to execute the expression
[dataValue setReal: 10.0 andImaginary: 2.5];
```

运行时系统首先检查dataValue中存储的对象类型。因为dataValue中存储了一个Fraction，所以运行时系统会检查以确保


方法 setReal:andImaginary: 是为类 Fraction 定义的方法之一。因为它不存在，所以会发出先前显示的错误消息并终止程序。

### id 数据类型和静态类型

如果 id 数据类型可用于存储任何对象，为什么不直接将所有对象都声明为 id 类型呢？出于几个原因，你不想养成过度使用这种通用类数据类型的习惯。

首先，当你定义一个变量为特定类的对象时，你正在使用所谓的静态类型。单词 static 指的是该变量始终用于存储特定类的对象。因此，存储在该类型中的对象的类是预定的，即静态的。当你使用静态类型时，编译器会尽力确保变量在整个程序中被一致地使用。编译器可以检查，以确保应用于对象的消息是由该类定义或继承的；如果不是，它会发出警告消息。因此，当你在程序中声明一个名为 myRect 的矩形变量时，编译器会检查你在 myRect 上调用的任何方法是否在矩形类中定义，或是从其超类继承的。

**注意**
某些技术使得可以调用由变量指定的方法，在这种情况下编译器无法为你检查。

然而，即使运行时会为你执行检查，为什么还要关心静态类型呢？你关心是因为在程序的编译阶段发现错误，总比在执行阶段发现要好。如果你把它留到运行时，当错误发生时，你甚至可能不是运行程序的人。如果你的程序投入生产，某个可怜的、毫无戒心的用户可能会在运行程序时发现，某个特定对象不认识某个方法。

使用静态类型的另一个原因是，它使你的程序更易读。考虑以下声明。

```
id f1;
```

与

```
Fraction *f1;
```

你认为哪个更易懂——也就是说，哪个更清楚地说明了变量 f1 的预期用途？静态类型与有意义的变量名称（我们在前面的示例中故意没有选择）的结合，可以很大程度上使你的程序更具自我文档化特征。

### 带动态类型的参数和返回类型

如果你使用动态类型来调用方法，请注意以下规则：如果同名方法在多个类中实现，则每个方法必须在参数类型和返回值类型上保持一致，以便编译器可以为你的消息表达式生成正确的代码。

编译器会对其所见的每个类声明进行一致性检查。如果一个或多个方法在参数类型或返回类型上存在冲突，编译器会发出警告消息。例如，Fraction 和 Complex 类都包含 add: 方法。但是，Fraction 类将其参数作为 Fraction 对象并返回 Fraction 对象，而 Complex 类则接受并返回 Complex 对象。如果 frac1 和 myFract 是 Fraction 对象，而 compl 和 myComplex 是 Complex 对象，那么 result = [myFract add: frac1]; 和 result = [myComplex add: compl]; 之类的语句不会引起任何问题。这是因为，在这两种情况下，消息的接收者都是静态类型的，编译器可以检查方法在接收者类中定义时的一致使用。

如果 dataValue1 和 dataValue2 是 id 变量，语句 result = [dataValue1 add: dataValue2]; 会导致编译器生成代码，将参数传递给 add: 方法，并通过做出假设来处理其返回值。

在运行时，Objective-C 运行时系统将检查 dataValue1 内部存储的对象的实际类，并从正确的类中选择适当的方法来执行。但是，在更一般的情况下，编译器可能会生成错误的代码来将参数传递给方法或处理其返回值。例如，如果一个方法将对象作为其参数，而另一个方法将浮点值作为其参数，就会发生这种情况。或者，如果一个方法返回对象，而另一个方法返回整数，也会发生这种情况。如果两个方法之间的不一致仅仅是不同类型的对象（例如，Fraction 的 add: 方法将 Fraction 作为其参数并返回一个，而 Complex 的 add: 方法接受并返回一个 Complex 对象），编译器仍然会生成正确的代码，因为内存地址（即指针）无论如何都作为对象的引用传递。

### 询问关于类的问题

当你开始使用可能包含不同类对象的变量时，你可能需要提出诸如以下之类的问题：

- 这个对象是矩形吗？
- 这个对象支持 print 方法吗？
- 这个对象是 Graphics 类的成员或其后代之一吗？

## 第 9 章 多态、动态类型和动态绑定

然后，你可以使用这些问题的答案来执行不同的代码序列、避免错误，或在程序执行时检查程序的完整性。

表 9.1 总结了对象类支持的一些基本方法，用于提出这类问题。在此表中，class-object 是一个类对象（通常使用 class 方法生成），而 selector 是 SEL 类型的值（通常使用 @selector 指令创建）。

### 表 9.1 用于处理动态类型的方法

| 方法 | 问题或操作 |
| :--- | :--- |
| - (BOOL) isKindOfClass: class-object | 对象是 class-object 的成员或后代吗？ |
| - (BOOL) isMemberOfClass: class-object | 对象是 class-object 的成员吗？ |
| - (BOOL) respondsToSelector: selector | 对象能否响应 selector 指定的方法？ |
| + (BOOL) instancesRespondToSelector: selector | 指定类的实例能否响应 selector？ |
| + (BOOL) isSubclassOfClass: class-object | 对象是指定类的子类吗？ |
| - (id) performSelector: selector | 应用 selector 指定的方法。 |
| - (id) performSelector: selector withObject: object | 应用 selector 指定的方法，传递参数对象。 |
| - (id) performSelector: selector withObject: object1 withObject: object2 | 应用 selector 指定的方法，并传递参数 object1 和 object2。 |

此处未介绍其他方法。一种方法使你能够询问对象是否符合某个协议（参见第 11 章，“Trying Up Some Loose Ends”）。其他方法使你能够询问关于动态解析方法的问题（本文未介绍）。

要从类名或另一个对象生成类对象，你向它发送 class 消息。因此，要从名为 Square 的类获取类对象，你编写以下内容：

```
[Square class]
```

如果 mySquare 是 Square 对象的实例，你通过编写以下内容获取其类：

```
[mySquare class]
```

要查看变量 obj1 和 obj2 中存储的对象是否来自同一个类，你编写以下内容：

```
if ([obj1 class] == [obj2 class])
```

...

要查看 myFract 是否是 Fraction 类的成员，你测试表达式的结果，如下所示：

```
[myFract isMemberOfClass: [Fraction class]]
```

要生成表 9.1 中列出的所谓选择器之一，你将 @selector 指令应用于方法名。例如，以下内容为名为 alloc 的方法生成 SEL 类型的值，该方法是你已知从 NSObject 类继承的方法：

```
@selector (alloc)
```

以下表达式为你在 Fraction 类中实现的 setTo:over: 方法生成一个选择器（记住方法名中的那些冒号字符）：

```
@selector (setTo:over:)
```

要查看 Fraction 类的实例是否响应 setTo:over: 方法，你可以测试表达式的返回值，如下所示：

```
[Fraction instancesRespondToSelector: @selector (setTo:over:)]
```

请记住，该测试涵盖继承的方法，而不仅仅是类定义中直接定义的方法。

performSelector: 方法及其变体（未在表 9.1 中显示）使你能够向对象发送消息，其中消息可以是存储在变量中的选择器。例如，考虑以下代码序列：

```
SEL action;
id graphicObject;
...
action = @selector (draw);
...
[graphicObject performSelector: action];
```

在此示例中，由 SEL 变量 action 指示的方法被发送到存储在 graphicObject 中的任何图形对象。presumably，action 在程序执行期间可能会变化——也许基于用户的输入——尽管我们已将 action 视为 draw。为了首先确保对象可以响应 action，你可能希望使用类似以下的内容：

```
if ([graphicObject respondsToSelector: action] == YES)
    [graphicObject performSelector: action]
else
    // error handling code here
```





**注意** 你也可以通过重写`doesNotRecognize:`方法来捕获错误。每当向类发送未识别的消息时，都会调用此方法，并将未识别的选择器作为其参数传递。

你也可以采用其他策略。你可以使用`forward:`方法将消息转发给其他人来处理，或者你可以尝试无论如何都发送该方法，并在发生时捕获异常。我们稍后将介绍后一种技术。

程序9.3询问了第8章“继承”中定义的Square和Rectangle类的一些问题。在查看实际输出之前，尝试预测此程序的结果（不要偷看！）。

## Program 9.3

```
#import "Square.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Square *mySquare = [[Square alloc] init];

    // isMemberOf:
    if ([mySquare isMemberOfClass: [Square class]] == YES )
        NSLog (@"mySquare is a member of Square class");

    if ([mySquare isMemberOfClass: [Rectangle class]] == YES )
        NSLog (@"mySquare is a member of Rectangle class");

    if ([mySquare isMemberOfClass: [NSObject class]] == YES )
        NSLog (@"mySquare is a member of NSObject class");

    // isKindOf:
    if ([mySquare isKindOfClass: [Square class]] == YES )
        NSLog (@"mySquare is a kind of Square");

    if ([mySquare isKindOfClass: [Rectangle class]] == YES )
        NSLog (@"mySquare is a kind of Rectangle");

    if ([mySquare isKindOfClass: [NSObject class]] == YES )
        NSLog (@"mySquare is a kind of NSObject");

    // respondsTo:

    if ( [mySquare respondsToSelector: @selector (setSide:)] == YES )
        NSLog (@"mySquare responds to setSide: method");

    if ( [mySquare respondsToSelector: @selector (setWidth:andHeight:)] == YES )
        NSLog (@"mySquare responds to setWidth:andHeight: method");

    if ( [Square respondsToSelector: @selector (alloc)] == YES )
        NSLog (@"Square class responds to alloc method");

    // instancesRespondTo:

    if ( [Rectangle instancesRespondToSelector: @selector (setSide:)] == YES )
        NSLog (@"Instances of Rectangle respond to setSide: method");

    if ( [Square instancesRespondToSelector: @selector (setSide:)] == YES )
        NSLog (@"Instances of Square respond to setSide: method");

    if ( [Square isSubclassOfClass: [Rectangle class]] == YES )
        NSLog (@"Square is a subclass of a rectangle");

    [mySquare release];
    [pool drain];

    return 0;
}
```

确保使用第8章“继承”中介绍的Square、Rectangle和XYPoint类的实现文件来构建此程序。

## Program 9.3 Output

```
mySquare is a member of Square class
mySquare is a kind of Square
mySquare is a kind of Rectangle
mySquare is a kind of NSObject
mySquare responds to setWidth:andHeight: method
Square class responds to alloc method
Instances of Square respond to setSide: method
Square is a subclass of a rectangle
```

程序9.3的输出应该很清楚。请记住，isMemberOfClass:测试类中的直接成员身份，而isKindOfClass:检查继承层次结构中的成员身份。因此，mySquare是Square类的成员——但它也是Square、Rectangle和NSObject的“一种”，因为它存在于该类层次结构中（显然，所有对象在NSObject类上的isKindOf:测试中都应该返回YES，除非你定义了新的根对象）。

测试

```
if ( [Square respondsToSelector: @selector (alloc)] == YES )
```

检查类Square是否响应类方法alloc，它确实如此，因为它是从根对象NSObject继承的。请注意，你始终可以在消息表达式中直接使用类名作为接收者，并且不需要在前面的表达式中编写此内容（当然，如果你愿意也可以）：

```
[Square class]
```

这是你可以这样做的唯一地方。在其他地方，你需要应用类方法来获取类对象。

### 使用@try的异常处理

良好的编程实践要求你尝试预见程序中可能出现的问题。你可以通过测试可能导致程序异常终止的条件并处理这些情况来做到这一点，例如记录一条消息并优雅地终止程序或采取其他纠正措施。例如，你在本章前面已经看到如何测试对象是否响应特定消息。在错误避免的情况下，在程序执行期间执行此测试使你能够避免向对象发送未识别的消息。当尝试发送此类未识别的消息时，你的程序通常会立即抛出所谓的异常并立即终止。

查看程序9.4。Fraction类中没有定义名为noSuchMethod的方法。编译程序时，你会收到相关的警告消息。

## Program 9.4

```
#import "Fraction.h"

int main (int argc, char * argv []) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *f = [[Fraction alloc] init];
    [f noSuchMethod];
    NSLog (@"Execution continues!");
    [f release];
    [pool drain];
    return 0;
}
```

尽管收到警告消息，你仍可以运行程序。如果这样做，你可以预期程序会异常终止，并出现类似以下的错误：

## Program 9.4 Output

```
-[Fraction noSuchMethod]: unrecognized selector sent to instance 0x101280
*** Terminating app due to uncaught exception 'NSInvalidArgumentException',
reason: '*** -[Fraction noSuchMethod]: unrecognized selector sent
to instance 0x101280'
Stack: (
2482177003,
2489756859,
2482746186,
2482139332,
2482799730
)
Trace/BPT trap
```

为了避免在这种情况下程序异常终止，你可以将一个或多个语句放入一个特殊的语句块中，其格式如下：

```
@try {
	statement
	statement
	...
}
@catch (NSException *exception) {
	statement
	statement
	...
}
```

@try块中的每个语句都按正常顺序执行。但是，如果块中的某个语句抛出异常，执行不会终止，而是立即转到@catch块并继续执行。在该块中，你可以处理异常。这里一种合理的操作序列是记录错误消息、清理资源并终止执行。

程序9.5说明了异常处理。其后是程序的输出。

## Program 9.5 Exception Handling

```
#import <Foundation/Foundation.h>
int main (int argc, char *argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *f = [[Fraction alloc] init];

    @try {
        [f noSuchMethod];
    }
    @catch (NSException *exception) {
        NSLog(@"Caught %@: %@", [exception name], [exception reason]);
        NSLog(@"%@ execution continues!", [exception name]);
        [pool drain];
        return 0;
    }
}
```

## Program 9.5 Output

```
*** [Fraction noSuchMethod]: unrecognized selector sent to instance 0x103280
caught NSInvalidArgumentException: *** -[Fraction noSuchMethod]:
unrecognized selector sent to instance 0x103280
Execution continues!
```

当异常发生时，@catch块会被执行。一个包含异常信息的NSException对象会作为参数传入此块。如你所见，name方法获取异常的名称，reason方法提供原因（运行时系统也之前自动打印过）。

在@catch块中的最后一条语句执行完毕后（这里我们只有一条），程序将继续执行紧随块之后的语句。在此例中，我们执行一个NSLog调用来验证执行已继续且未终止。

这是一个非常简单的示例，用于说明如何在程序中捕获异常。@finally块可用于包含无论@try块中的语句是否抛出异常都要执行的代码。

@throw指令允许你抛出自己的异常。你可以使用它来抛出特定异常，或者在@catch块内抛出将你带入该块的同一异常，如下所示：

```
@throw;
```

在你自己处理完异常后（例如执行清理工作后），你可能希望这样做。然后你可以让系统处理其余工作。最后，你可以有多个按顺序排列的@catch块来捕获和处理不同类型的异常。





## 练习

- 1. 如果在执行完加法之后（但在释放 compResult 之前）将消息表达式 [compResult reduce]; 插入到 Program 9.1 中，会发生什么？尝试一下看看。

- 2. 如 Program 9.2 中所定义的 id 变量 dataValue，能否赋值为你在第 8 章中定义的 Rectangle 对象？也就是说，语句 dataValue = [[Rectangle alloc] init]; 是否有效？为什么或为什么不？

- 3. 为你在第 8 章中定义的 XYPoint 类添加一个 print 方法。让它以 (x, y) 的格式显示该点。然后修改 Program 9.2 以包含一个 XYPoint 对象。让修改后的程序创建一个 XYPoint 对象，设置其值，将其赋给 id 变量 dataValue，然后显示其值。

- 4. 基于本章关于参数和返回类型的讨论，修改 Fraction 和 Complex 类中的两个 add: 方法，使其接受并返回 id 对象。然后编写一个包含以下代码序列的程序：

```
result = [dataValue1 add: dataValue2];
[result print];
```

在这里，result、dataValue1 和 dataValue2 都是 id 对象。确保在程序中适当设置 dataValue1 和 dataValue2，并在程序终止前释放所有对象。

- 5. 鉴于你在本教材中一直使用的 Fraction 和 Complex 类定义以及以下定义

```
Fraction *fraction = [[Fraction alloc] init];
Complex *complex = [[Complex alloc] init];
id number = [[Complex alloc] init];
```

确定以下消息表达式的返回值。然后将它们输入程序以验证结果。

```
[fraction isMemberOfClass: [Complex class]];
[complex isMemberOfClass: [NSObject class]];
[complex isKindOfClass: [NSObject class]];
[fraction isKindOfClass: [Fraction class]];
[fraction respondsToSelector: @selector (print)];
[complex respondsToSelector: @selector (print)];
[Fraction instancesRespondToSelector: @selector (print)];
[number respondsToSelector: @selector (print)];
[number isKindOfClass: [Complex class]];
[number respondsToSelector: @selector (release)];
[[number class] respondsToSelector: @selector (alloc)];
```

## 第 9 章 多态、动态类型和动态绑定

- 6. 修改你在第 4 章练习中开发的 `Calculator` 类，使除法在 `@try` 块中执行。如果除法抛出异常，记录错误消息并继续程序执行。

## 第 10 章 更多关于变量和数据类型

在本章中，我们将更详细地介绍变量作用域、对象的初始化方法以及数据类型。

对象的初始化值得特别关注，我们将在此给予关注。我们在第 7 章“更多关于类”中简要讨论了实例变量以及静态变量和局部变量的作用域。我们将在此更多地讨论静态变量，并介绍全局变量和外部变量的概念。此外，你可以向 Objective-C 编译器提供某些指令，以更精确地控制实例变量的作用域。我们也将在本章中介绍这些指令。

枚举数据类型使你能够为仅用于存储指定值列表的数据类型定义名称。Objective-C 语言的 typedef 语句允许你为内置或派生数据类型分配自己的名称。最后，在本章中，我们将更详细地描述 Objective-C 编译器在表达式求值过程中转换数据类型时所遵循的精确步骤。

### 初始化类

你以前见过一种模式：你分配一个对象的新实例，然后对其进行初始化，使用类似这样的熟悉序列：

```
Fraction *myFract = [[Fraction alloc] init];
```

调用这两个方法后，你通常会给新对象赋一些值，例如：

```
[myFract setTo: 1 over: 3];
```

初始化对象然后将其设置为某些初始值的过程通常合并为一个方法。例如，你可以定义一个 initWith: 方法，它初始化一个分数，并将其分子和分母设置为提供的两个（未命名）参数。

包含许多方法和实例变量的类通常也有多个初始化方法。例如，Foundation 框架的 NSArray 类包含以下六个初始化方法：

- initWithArray:
- initWithArray:copyItems:
- initWithContentsOfFile:
- initWithContentsOfURL:
- initWithObjects:
- initWithObjects:count:

数组可能会被分配，然后使用类似这样的序列进行初始化：

```
myArray = [[NSArray alloc] initWithArray: myArray];
```

类中所有初始化器都以 init... 开头是常见做法。如你所见，NSArray 的初始化器遵循这一约定。编写初始化器时，你应遵循以下两种策略。

如果你的类包含多个初始化器，其中一个应该是你的指定初始化器，所有其他初始化方法都应该使用它。通常，这是你最复杂的初始化方法（通常是接受参数最多的那个）。创建指定初始化器将主要初始化代码集中在单个方法中。任何子类化你的类的人都可以重写你的指定初始化器，以确保新实例被正确初始化。

确保任何继承的实例变量都被正确初始化。最简单的方法是先调用父类的指定初始化方法，这通常是 init。之后，你可以初始化自己的实例变量。

基于上述讨论，你的 Fraction 类的初始化方法 initWith: 可能如下所示：

```
-(Fraction *) initWith: (int) n: (int) d
{
    self = [super init];
    if (self)
        [self setTo: n over: d];
    return self;
}
```

该方法首先调用父初始化器，即 NSObject 的 init 方法（请记住这是 Fraction 的父类）。你必须将结果重新赋给 self，因为初始化器有权更改或移动内存中的对象。

在 super 初始化之后（以及其成功，由返回非零值表示），你使用 setTo:over: 方法设置 Fraction 的分子和分母。与其他初始化方法一样，你需要返回初始化后的对象，你在这里就是这样做的。

程序 10.1 测试你的新 initWith:: 初始化方法。

### 程序 10.1

```
#import "Fraction.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *a, *b;

    a = [[Fraction alloc] initWith: 1: 3];
    b = [[Fraction alloc] initWith: 3: 7];

    [a print];
    [b print];

    [a release];
    [b release];

    [pool drain];

    return 0;
}
```

### 程序 10.1 输出

```
1/3
3/7
```

当程序开始执行时，它会将 initialize 调用方法发送到所有类。如果你有一个类及其关联子类，父类首先接收该消息。该消息仅发送一次给每个类，并且保证在任何其他消息发送到该类之前发送。其目的是让你在此时执行任何类初始化。例如，你可能希望此时初始化与该类关联的一些静态变量。

### 作用域再探

你可以通过多种方式影响程序中变量的作用域。你可以对实例变量以及定义在函数内部或外部的普通变量这样做。在以下讨论中，我们使用术语 module 来指代包含在单个源文件中的任意数量的方法或函数定义。

### 控制实例变量作用域的指令

到目前为止，你知道实例变量的作用域仅限于为类定义的实例方法。因此，任何实例方法都可以直接通过名称访问其实例变量，而无需做任何特殊操作。

你还知道实例变量会被子类继承。继承的实例变量也可以直接通过名称从该子类中定义的任何方法访问。同样，这无需做任何特殊操作。

你可以在接口部分声明实例变量时，在其前面放置四个指令，以更精确地控制其作用域：

- @protected—类中定义的方法及任何子类可以直接访问其后的实例变量。这是默认情况。
- @private—类中定义的方法可以直接访问其后的实例变量，但子类不能。
- @public—类中定义的方法以及任何其他类或模块可以直接访问其后的实例变量。
- @package—对于 64 位映像，实例变量可以在实现该类的映像中的任何位置访问。

如果你想定义一个名为 Printer 的类，它保留两个名为 pageCount 和 tonerLevel 的私有实例变量，并且只能由 Printer 类中的方法访问，你可能会使用如下所示的接口部分：

```
@interface Printer: NSObject
{
@private
    int pageCount;
    int tonerLevel;
@protected
/* other instance variables
*/
}
...
@end
```

任何子类化 Printer 的人都无法访问这两个实例变量，因为它们被设置为私有。

这些特殊指令像“开关”一样：出现在这些指令之后的所有变量（直到标记变量声明结束的右花括号）都具有指定的作用域，除非使用了另一个指令。在前面的示例中，@protected 指令确保其后直到 } 的实例变量将由子类和 Printer 类方法访问。

@public 指令通过使用指针运算符 (->)（将在第 13 章“底层 C 语言特性”中介绍）使实例变量可被其他方法或函数访问。将实例变量设为公共不被认为是



良好的编程实践，因为它违背了数据封装的概念（即，类隐藏其实例变量）。

### 外部变量

如果在程序开头编写以下语句——在任何方法、类定义或函数之外——则可以从该模块的任何位置引用其值。在这种情况下，我们说 gMoveNumber 被定义为全局变量。按照惯例，小写 g 通常用作全局变量的首字母，以向程序读者指示其作用域。

```
int gMoveNumber = 0;
```

实际上，对变量 gMoveNumber 的同一定义还使其值可从其他文件访问。具体来说，前面的语句将变量 gMoveNumber 定义不仅为全局变量，而且为外部全局变量。

外部变量是指其值可以被任何其他方法或函数访问和更改的变量。在要访问外部变量的模块内，变量以正常方式声明，并在声明前放置关键字 extern。这向系统发出信号，表示将访问来自另一文件的全局定义变量。以下是将变量 gMoveNumber 声明为外部变量的示例：

```
extern int gMoveNumber;
```

出现前面声明的模块现在可以访问和修改 gMoveNumber 的值。其他模块也可以通过在文件中使用类似的 extern 声明来访问 gMoveNumber 的值。

使用外部变量时需遵循的重要规则是：变量必须在源文件的某处定义。这是通过在任何方法或函数之外声明变量，且不带关键字 extern 来完成的，如下所示：

```
int gMoveNumber;
```

在此，可以选择为变量分配初始值，如前面所示。

定义外部变量的第二种方法是在任何函数之外声明变量，在声明前放置关键字 extern，并显式为其分配初始值，如下所示：

```
extern int gMoveNumber = 0;
```

然而，这不是首选的做法，编译器会警告你同时声明了变量为 extern 并为其分配了值。这是因为使用 extern 关键字使其成为变量的声明，而非定义。请记住，声明不会为变量分配存储空间，但定义会。前面的示例通过强制将声明视为定义（通过为其分配初始值）违反了此规则。

## 第 10 章 变量与数据类型进阶

处理外部变量时，可以在多个位置将变量声明为 **extern**，但只能定义一次。

请参考以下小程序示例，以说明外部变量的用法。假设我们已定义一个名为 Foo 的类，并将以下代码输入到名为 main.m 的文件中。

```
#import "Foo.h"

int gGlobalVar = 5;

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Foo *myFoo = [[Foo alloc] init];
    NSLog (@"%i", gGlobalVar);

    [myFoo setGlobalVar: 100];
    NSLog (@"%i", gGlobalVar);
    [myFoo release];
    [pool drain];

    return 0;
}
```

前面程序中全局变量 gGlobalVar 的定义使其值可被任何使用适当 extern 声明的方法（或函数）访问。

假设你的 Foo 方法 setGlobalVar: 如下所示：

```
-(void) setGlobalVar: (int) val
{
    extern int gGlobalVar;
    gGlobalVar = val;
}
```

该程序将产生以下输出：

```
5
100
```

这将验证方法 setGlobalVar: 能够访问并更改外部变量 gGlobalVar 的值。

如果许多方法都需要访问 gGlobalVar 的值，在文件开头只进行一次 extern 声明会更容易。但是，如果只有一个方法或少数几个方法需要访问此变量，则在每个此类方法中单独进行 extern 声明也有其道理；这会使程序更有条理，并将特定变量的使用隔离到实际使用它的函数中。请注意，如果变量定义在包含访问该变量的代码的文件内，则不需要单独的 extern 声明。

### 静态变量

刚才所示的示例违背了数据封装和良好面向对象编程技术的概念。但是，你可能需要处理其值在不同方法调用之间共享的变量。尽管将 gGlobalVar 设为 Foo 类中的实例变量可能不合理，但更好的方法可能是通过将其访问限制为为该类定义的 setter 和 getter 方法，将其“隐藏”在 Foo 类中。

你现在知道，在方法之外定义的任何变量不仅是全局变量，也是外部变量。在许多情况下，你希望定义一个全局但不外部的变量。换句话说，你希望定义一个局限于特定模块（文件）的全局变量。如果除了特定类定义中包含的方法之外，没有其他方法需要访问该特定变量，那么以这种方式定义变量是有意义的。你可以通过在包含特定类实现的文件中将变量定义为 static 来实现这一点。

如果在任何方法（或函数）之外进行，以下语句使 gGlobalVar 的值可从定义出现的文件中的任何后续位置访问，但不能从其他文件中包含的方法或函数访问：

```
static int gGlobalVar = 0;
```

请记住，类方法无法访问实例变量（你可能需要再想想为什么会这样）。但是，你可能希望类方法能够设置和访问变量。一个简单的例子是类分配器方法，你希望它跟踪已分配的对象数量。你可以通过在类的实现文件中设置静态变量来完成此任务。分配方法随后可以直接访问此变量，因为它不是实例变量。类的用户不需要知道此变量。因为它在实现文件中定义为静态变量，其作用域限制在该文件内。因此，用户无法直接访问它，数据封装的概念也不会被违反。如果需要从类外部访问，你可以编写一个方法来检索此变量的值。

程序 10.2 通过添加两个新方法扩展了 Fraction 类定义。alloc 类方法分配一个新的 Fraction 并跟踪已分配了多少个 Fraction，而 count 方法返回该计数。请注意，后者也是一个类方法。它也可以实现为实例方法，但询问类分配了多少个实例比向类的特定实例发送消息更合理。

以下是要添加到 Fraction 头文件中的两个新类方法的声明：

```
+(Fraction *) alloc;
```

```
+(int) count;
```

请注意，此处未重写继承的 alloc 方法；相反，你定义了自己的分配器方法。你的方法将利用继承的 alloc 方法。将此代码放在 Fraction.m 实现文件中：

```
static int gCounter;
```

```
@implementation Fraction

+(Fraction *) alloc
{
    extern int gCounter;
    ++gCounter;

    return [Fraction alloc];
}

+(int) count
{
    extern int gCounter;

    return gCounter;
}

// other methods from Fraction class go here
...
@end
```

> **注意**
> 
> 重写 `alloc` 不被视为良好的编程实践，因为该方法涉及内存的物理分配。你不应该介入那个层级。

对 counter 的静态声明使其可被实现部分中定义的任何方法访问，但不会使其可从文件外部访问。`alloc` 方法只是递增 `gCounter` 变量，然后使用 `alloc` 方法创建一个新的 `Fraction` 并返回结果。count 方法只是返回计数器的值，从而将其直接访问与用户隔离开来。

请记住，这两个方法中不需要 `extern` 声明，因为 `gCounter` 变量是在文件内定义的。它只是帮助方法的读者理解正在访问在方法之外定义的变量。变量名中的 `g` 前缀对读者也起到同样的作用；因此，大多数程序员通常不包含 `extern` 声明。

程序 10.2 测试新方法。





## 程序 10.2

```
#import "Fraction.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *a, *b, *c;

    NSLog (@"Fractions allocated: %i", [Fraction count]);

    a = [[Fraction alloc] init];
    b = [[Fraction alloc] init];
    c = [[Fraction alloc] init];

    NSLog (@"Fractions allocated: %i", [Fraction count]);

    [a release];
    [b release];
    [c release];

    [pool drain];

    return 0;
}
```

## 程序 10.2 输出

已分配的 Fraction 数量：0
已分配的 Fraction 数量：3

当程序开始执行时，计数器的值会自动设置为 0（请记住，如果你想对整个类执行任何特殊初始化，例如将静态变量设置为某个非零值，可以重写继承的类 initialize 方法）。使用 alloc 方法分配（然后初始化）三个 Fraction 后，count 方法检索 counter 变量，其值正确设置为 3。如果你想重置计数器或将其设置为特定值，也可以向类添加一个 setter 方法，不过此应用不需要这样做。

### 存储类说明符

你已经遇到过可以放在变量名前面的存储类说明符，例如 extern 和 static。在这里，我们将讨论更多说明符，它们向编译器提供关于程序中变量预期用途的信息。

### auto

此关键字用于声明自动局部变量，而不是静态变量。它是函数或方法内部声明的变量的默认值——但你永远不会看到有人使用它。下面是一个示例：

```
auto int index;
```

这将 index 声明为自动局部变量，这意味着当进入块（可以是花括号括起来的语句序列、方法或函数）时，它会自动分配，并在退出块时自动释放。因为这是块内部的默认行为，所以语句

```
int index;
```

等同于：

```
auto int index;
```

与默认初始值为 0 的静态变量不同，除非你显式赋值，否则自动变量是未定义的。

### const

编译器允许你将 const 属性关联到程序不会更改其值的变量上。也就是说，这告诉编译器，指定的变量在程序执行期间具有恒定值。如果你尝试在初始化后给 const 变量赋值，或尝试递增或递减它，编译器会发出警告消息。作为 const 属性的示例，以下行声明了 const 变量 pi：

```
const double pi = 3.141592654;
```

这告诉编译器，程序不会修改此变量。当然，因为 const 变量的值随后不能被修改，所以你必须在定义它时对其进行初始化。

将变量定义为 const 变量有助于自文档化过程，并告诉程序的读者，程序不会更改该变量的值。

### volatile

这有点像 const 的反义。它明确告诉编译器，指定的变量会更改其值。它被包含在语言中，是为了防止编译器优化掉对变量的看似冗余的赋值，或反复检查其值看似未改变的变量。一个很好的示例是 I/O 端口，这涉及对指针的理解（参见第 13 章）。

假设你有一个输出端口的地址存储在程序中名为 outPort 的变量中。如果你想向端口写入两个字符——假设是 O 后跟 N——你可能会编写以下代码：

```
*outPort = '0';
*outPort = 'N';
```

第一行表示将字符 0 存储在 outPort 指定的内存地址中。第二行表示然后将字符 N 存储在同一位置。一个聪明的编译器可能会注意到对同一位置的两次连续赋值，并且因为 outPort 在中间没有被修改，所以可能会从程序中删除第一个赋值。为了防止这种情况发生，你将 `outPort` 声明为 `volatile` 变量，如下所示：`volatile char *outPort;`

### 枚举数据类型

Objective-C 语言允许你指定可以分配给变量的一系列值。枚举数据类型定义由关键字 `enum` 启动。紧随其后的是枚举数据类型的名称，然后是一组标识符（用一组花括号括起来），这些标识符定义了可以分配给该类型的允许值。例如，以下语句定义了一个数据类型 `flag`：

```
enum flag { false, true };
```

理论上，该数据类型可以在程序中分配值 `true` 和 `false`，不能有其他值。不幸的是，Objective-C 编译器不会在违反此规则时生成警告消息。

要声明一个类型为 `enum flag` 的变量，你再次使用关键字 `enum`，后跟枚举类型名称，然后是变量列表。因此，以下语句定义了两个变量 `endOfData` 和 `matchFound`，类型为 `flag`：

```
enum flag endOfData, matchFound;
```

（理论上）可以分配给这些变量的唯一值是名称 `true` 和 `false`。因此，诸如

```
endOfData = true;
```

和 `if ( matchFound == false )` ... 之类的语句是有效的

如果你想将特定的整数值与枚举标识符关联，可以在定义数据类型时将整数分配给标识符。随后出现在列表中的枚举标识符将从指定的整数值加一开始分配连续的整数值。

在以下定义中，枚举数据类型 `direction` 被定义，值为 `up`、`down`、`left` 和 `right`：

```
enum direction { up, down, left = 10, right };
```

编译器将值 0 分配给 `up`，因为它在列表中排第一，将值 1 分配给 `down`，因为它排在下一位，将值 10 分配给 `left`，因为它被显式分配了这个值，并将值 11 分配给 `right`，因为它是列表中前一个 `enum` 的递增值。

枚举标识符可以共享相同的值。例如，在

## 第 10 章 更多关于变量和数据类型

```
enum boolean { no = 0, false = 0, yes = 1, true = 1 };
```

将 no 或 false 的值赋给 enum boolean 变量会将其赋值为 0；将 yes 或 true 赋给它会将其赋值为 1。

作为枚举数据类型定义的另一个示例，以下定义了类型 enum month，可以分配给此类型变量的允许值是一年中的月份名称：

```
enum month { january = 1, february, march, april, may, june, july, august, september, october, november, december };
```

Objective-C 编译器实际上将枚举标识符视为整数常量。如果你的程序包含以下两行，值 2 将被分配给 thisMonth（而不是名称 february）：

```
enum month thisMonth;
...
thisMonth = february;
```

程序 10.3 显示了一个使用枚举数据类型的简单程序。该程序读取一个月份号，然后进入 switch 语句以查看输入了哪个月。请记住，编译器将枚举值视为整数常量，因此它们是有效的 case 值。变量 days 被分配为指定月份的天数，其值在退出 switch 后显示。包含一个特殊测试以查看月份是否是二月。

## 程序 10.3

```
// print the number of days in a month
int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    enum month { january = 1, february, march, april, may, june,
                 july, august, september, october, november,
                 december };

    enum month month;
    int days;

    NSLog (@"Enter month number: ");
    scanf ("%i", &month);
}




```swift
switch (amonth) {
    case january:
    case march:
    case may:
    case july:
    case august:
    case october:
    case december:
        days = 31;
        break;
    case april:
    case june:
    case september:
    case november:
        days = 30;
        break;
    case february:
        days = 28;
        break;
    default:
        NSLog (@"bad month number");
        days = 0;
        break;
}

if ( days == 0 )
    NSLog (@"Number of days is %i", days);

if ( amonth == february )
    NSLog (@"...or 29 if it's a leap year");

[pool drain];
return 0;
}
```

## 程序 10.3 输出

```
Enter month number:
5
Number of days is 31
```

## 程序 10.3 输出（重新运行）

```
Enter month number:
2
Number of days is 28
...or 29 if it's a leap year
```

可以显式地将整数值赋给枚举数据类型变量；应该使用类型转换运算符来执行此操作。因此，例如，如果 monthValue 是一个值为 6 的整数变量，则以下表达式是允许的：

```
lastMonth = (enum month) (monthValue - 1);
```

如果不使用类型转换运算符，编译器（不幸的是）不会对此发出警告。

在使用带有枚举数据类型的程序时，尽量不要依赖枚举值被视为整数这一事实。相反，应将其视为不同的数据类型。枚举数据类型为您提供了一种将符号名称与整数关联的方法。如果您随后需要更改该数字的值，只需在定义枚举的位置进行更改即可。如果您基于枚举数据类型的实际值做出假设，就丧失了使用枚举的这一好处。

定义枚举数据类型时允许一些变体：可以省略数据类型的名称，并且可以在定义类型时声明变量为特定的枚举类型。作为同时展示这两个选项的示例，语句，

```
enum { east, south, west, north } direction;
```

定义了一个（未命名的）枚举数据类型，其值为 east、west、south 或 north，并声明变量（direction）为该类型。

在块内定义枚举数据类型会将该定义的作用域限制在该块内。另一方面，在程序开头（任何块之外）定义枚举数据类型，会使该定义在整个文件中全局有效。

定义枚举数据类型时，必须确保枚举标识符与同一作用域内定义的其他变量名和枚举标识符唯一。

## typedef 语句

Objective-C 提供了一种功能，使程序员可以为数据类型分配替代名称。这是通过称为 typedef 的语句来完成的。以下语句将名称 counter 定义为等同于 Objective-C 数据类型 int：

```
typedef int counter;
```

随后可以声明变量为 counter 类型，如以下语句所示：

```
counter j, n;
```

Objective-C 编译器将先前所示的变量 j 和 n 的声明视为普通整数变量。在此情况下使用 typedef 的主要优势在于，它为变量的定义增加了可读性。对 j 和 n 的定义清楚地说明了这些变量在程序中的预期用途。以传统方式将它们声明为 int 类型，并不会使这些变量的预期用途变得清晰。

以下 typedef 定义了一个名为 NumberObject 的类型，使其为 Number 对象：

```
typedef Number *NumberObject;
```

随后声明为 NumberObject 类型的变量，如下所示：

```
NumberObject myValue1, myValue2, myResult;
```

将被视为在程序中以常规方式声明：

```
Number *myValue1, *myValue2, *myResult;
```

使用 typedef 定义新类型名称时，请遵循以下步骤：

- 1. 编写语句，仿佛正在声明所需类型的变量。
- 2. 在通常出现声明变量名称的位置，替换为新类型名称。
- 3. 在最前面放置关键字 typedef。

作为此过程的示例，要定义一个名为 direction 的类型，使其为由 east、west、north 和 south 方向组成的枚举数据类型，请写出枚举类型定义，并将名称 Direction 替换为通常出现变量名的位置。在最前面放置关键字 typedef：

```
typedef enum { east, west, south, north } Direction;
```

有了这个 typedef 之后，随后可以声明变量为 Direction 类型，如以下所示：

```
Direction step1, step2;
```

Foundation 框架在其一个头文件中有以下针对 NSComparisonResult 的 typedef 定义：

```
typedef enum _NSComparisonResult {
    NSOrderedAscending = -1, NSOrderedSame, NSOrderedDescending
} NSComparisonResult;
```

Foundation 框架中执行比较的一些方法返回此类型的值。例如，Foundation 的字符串比较方法 compare: 在比较两个为 NSString 对象的字符串后，返回 NSComparisonResult 类型的值。该方法的声明如下：

```
-(NSComparisonResult) compare: (NSString *) string;
```

要测试名为 userName 和 savedName 的两个 NSString 对象是否相等，您可以在程序中包含类似下面的一行：

```
if ( [userName compare: savedName] == NSOrderedSame ) {
    // The names match
}
```

### 数据类型转换

第 4 章，“数据类型和表达式”简要说明了，有时系统在求值表达式时会隐式进行转换。您研究了涉及 float 和 int 数据类型的一个案例。您了解到，涉及 float 和 int 的操作会作为浮点运算执行，整数数据项会自动转换为浮点数。

您还了解到，可以使用类型转换运算符来显式地规定转换。因此，鉴于 total 和 n 都是整数变量

```
average = (float) total / n;
```

变量 total 的值会在执行操作之前转换为 float 类型，从而保证除法将作为浮点运算执行。

### 转换规则

Objective-C 编译器在求值由不同数据类型组成的表达式时，遵循非常严格的规则。

以下总结了表达式中两个操作数求值时转换发生的顺序：

- 1. 如果任一操作数为 long double 类型，则另一个转换为 long double，且结果类型为 long double。
- 2. 如果任一操作数为 double 类型，则另一个转换为 double，且结果类型为 double。
- 3. 如果任一操作数为 float 类型，则另一个转换为 float，且结果类型为 float。
- 4. 如果任一操作数为 _Bool、char、short int、int 或位字段，¹ 或为枚举数据类型，则将其转换为 int。
- 5. 如果任一操作数为 long long int 类型，则另一个转换为 long long int，且结果类型为 long long int。
- 6. 如果任一操作数为 long int 类型，则另一个转换为 long int，且结果类型为 long int。

¹ 第 13 章简要讨论了位字段。

- 7. 如果到达此步骤，则两个操作数均为 int 类型，且结果类型为 int。

这实际上是表达式中操作数转换所涉及步骤的简化版本。当涉及无符号操作数时，规则会变得更加复杂。有关完整规则集，请参阅附录 B，“Objective-C 语言摘要。”

从这一系列步骤中可以意识到，每当到达某个步骤并指出“结果类型为...”时，转换过程即告完成。

作为遵循这些步骤的示例，让我们看看以下表达式将如何求值，其中 f 定义为 float，i 为 int，l 为 long int，s 为 short int 变量：

```
f * i + 1 / s
```

首先考虑 f 与 i 的乘法，即 float 与 int 的乘法。根据步骤 3，由于 f 为 float 类型，另一个操作数 (i) 也将转换为 float 类型，且这将是乘法结果的类型。

接下来，1 除以 s，即 long int 除以 short int。步骤 4 告诉您，short int 将提升为 int。继续，步骤 6 显示，因为一个操作数 (i) 是 long int，另一个操作数将转换为 long int，这也将是结果的类型。因此，此除法将产生 long int 类型的值，除法产生的任何小数部分都将被截断。

最后，步骤 3 表明，如果表达式中的任何操作数为 float 类型（如 f * i 的乘积），则另一个操作数将转换为 float 类型，且这将是结果的类型。因此，在 1 除以 s 之后，该操作的结果将转换为 float 类型，然后加到 f 与 i 的乘积中。因此，前面表达式的最终结果将是 float 类型的值。

请记住，类型转换运算符始终可以用于显式强制转换，从而控制特定表达式的求值方式。

因此，如果您不希望在前面的表达式求值中截断 1 除以 s 的结果，可以将其中一个操作数类型转换为 float，从而强制将求值作为浮点除法执行：

```
f * i + (float) 1 / s
```

在此表达式中，1 将在执行除法操作之前转换为 float，因为类型转换运算符的优先级高于除法运算符。由于除法的一个操作数此时为 float 类型，另一个操作数 (s) 将自动转换为 float 类型，且这将是结果的类型。

### 符号扩展

每当将有符号 int 或有符号 short int 转换为更大的整数时，在执行转换时会将符号向左扩展。这确保了，例如，值为 -5 的 short int 在转换后仍将具有值 -5。





转换为 long int。每当将无符号整数转换为更大的整数类型时，都不会发生符号扩展，正如你所期望的那样。

在某些机器上（例如当前 Macintosh 系列计算机中使用的 Intel 处理器，以及目前用于 iPhone 和 iTouch 的 ARM 处理器），字符被视为有符号量。这意味着当字符转换为整数时，会发生符号扩展。只要使用标准 ASCII 字符集中的字符，这永远不会成为问题。但是，如果使用不属于标准字符集的字符值，则在转换为整数时可能会扩展其符号。例如，在 Mac 上，字符常量 '\377' 被转换为值 -1，因为当其被视为有符号 8 位量时，其值为负数。

请记住，Objective-C 语言允许将字符变量声明为无符号，从而避免此潜在问题。也就是说，无符号 char 变量在转换为整数时永远不会扩展其符号；其值始终大于或等于零。对于典型的 8 位字符，有符号字符变量的取值范围因此为 -128 到 +127（包含两端）。无符号字符变量的取值范围可为 0 到 255（包含两端）。

如果要强制对字符变量进行符号扩展，可以将此类变量声明为 signed char 类型。这确保了在将字符值转换为整数时会发生符号扩展，即使在默认不执行此操作的机器上也是如此。

在第 15 章“数字、字符串和集合”中，你将学习如何处理多字节 Unicode 字符。这是处理可能包含来自包含数百万个字符的字符集的字符的字符串的首选方法。

## 练习

- 1. 使用第 8 章“继承”中的 Rectangle 类，根据以下声明添加一个初始化方法：-(Rectangle *) initWithWidth: (int) w andHeight: (int) h；

- 2. 假设你将练习 1 中开发的方法标记为矩形类的指定初始化器，并基于第 8 章中的 Square 和 Rectangle 类定义，根据以下声明为 Square 添加一个初始化方法：-(Square *) initWithSide: (int) side；

- 3. 向 Fraction 类的 add 方法添加一个计数器，以统计其被调用的次数。如何获取计数器的值？

- 4. 使用 typedef 和枚举数据类型，定义一个名为 day 的类型，其可能值为 Sunday、Monday、Tuesday、Wednesday、Thursday、Friday 和 Saturday。

- 5. 使用 typedef，定义一个名为 FractionObj 的类型，使你能够编写如下语句：

```
FractionObj f1 = [[Fraction alloc] init],
f2 = [[Fraction alloc] init];
```

- 6. 基于以下定义 float f = 1.00; short int i = 100; long int l = 500L; double d = 15.00；以及本章中关于表达式操作数转换的七个步骤，确定以下表达式的类型和值：

```
float f = 1.00;
short int i = 100;
long int l = 500L;
double d = 15.00;
```

```
f + i
i / i
i + i * f
1 * i
f / 2
i / (d + f)
1 / (i * 2.0)
1 + i / (double) 1
```

- 7. 编写一个程序，以确定你的机器上是否对 signed char 变量执行符号扩展。

## 类别和协议

在本章中，你将学习如何通过使用类别以模块化的方式向类添加方法，以及如何为其他人实现创建标准化的方法列表。

### 类别

有时，你可能正在使用一个类定义，并想向其中添加一些新方法。例如，你可能决定为你的 `Fraction` 类，除了用于添加两个分数的 `add:` 方法外，还希望拥有用于减去、乘以和除以两个分数的方法。

另一个例子，假设你正在从事一个大型编程项目，作为该项目的一部分，你的小组正在定义一个包含许多不同方法的新类。你被分配了编写与文件系统交互的类方法的任务。其他项目成员被分配了负责创建和初始化类的实例、对类中的对象执行操作以及在屏幕上绘制类对象表示的方法。

最后一个例子，假设你已经学习了如何使用库中的一个类（例如，Foundation 框架中名为 `NSArray` 的数组类），并意识到你希望该类实现了一个或多个方法。当然，你可以编写 `NSArray` 类的一个新子类并实现新方法，但也许存在更简单的方法。

类别是解决所有这些情况的实用方案。类别提供了一种简单的方法，让你将类的定义模块化为相关方法的组或类别。它还为你提供了一种简单的方式来扩展现有类定义，而无需访问该类的原始源代码，也无需创建子类。这是一个强大而易于学习的概念。

让我们回到第一个案例，展示如何向 `Fraction` 类添加一个新类别来处理四个基本数学运算。我们先向你展示原始的 `Fraction` 接口部分：

```
#import <Foundation/Foundation.h>
```

## 第 11 章 类别和协议

```
#import <stdio.h>

// Define the Fraction class

@interface Fraction : NSObject
@property int numerator, denominator;
-(void) setTo: (int) n over: (int) d;
-(Fraction *) add: (Fraction *) f;
-(void) reduce;
-(double) convertToNum;
-(void) print;
@end
```

接下来，让我们从此接口部分中删除 add: 方法，并将其连同你想要实现的其他三个数学运算一起添加到一个新类别中。以下是你的新 MathOps 类别的接口部分示例：

```
#import "Fraction.h"

@interface Fraction (MathOps)
-(Fraction *) add: (Fraction *) f;
-(Fraction *) mul: (Fraction *) f;
-(Fraction *) sub: (Fraction *) f;
-(Fraction *) div: (Fraction *) f;
@end
```

请注意，尽管这是一个接口部分定义，但它是对现有接口的扩展。因此，你必须包含原始接口部分，以便编译器了解 Fraction 类（除非你将新类别直接合并到原始 Fraction.h 头文件中，这是一个选项）。

在 #import 之后，你会看到以下行：

```
@interface Fraction (MathOps)
```

这告诉编译器，你正在为 Fraction 类定义一个新类别，其名称为 MathOps。类别名称位于类名后面的一对括号中。请注意，你在这里不列出 Fraction 的父类；编译器已从 Fraction.h 中知道它。此外，你不像在之前定义的所有接口部分中那样告诉它实例变量。事实上，如果你尝试列出父类或实例变量，你会从编译器那里得到语法错误。

此接口部分告诉编译器，你正在名为 MathOps 的类别下为名为 Fraction 的类添加扩展。MathOps 类别包含四个实例方法：add:、mul:、sub: 和 div:。每个方法都以一个分数作为参数，并返回一个分数。

你可以将所有方法的定义放入一个实现部分中。也就是说，你可以在一个实现部分中定义 Fraction.h 接口部分中的所有方法以及 MathOps 类别中的所有方法。或者，你可以在单独的实现部分中定义你的类别的方法。在这种情况下，这些方法的实现部分也必须标识方法所属的类别。与接口部分一样，你通过将类别名称括在类名后面的括号中来实现这一点，如下所示：

```
@implementation Fraction (MathOps)
// code for category methods
...
@end
```

在程序 11.1 中，新 MathOps 类别的接口和实现部分连同测试例程一起分组到一个文件中。

### 程序 11.1 MathOps 类别和测试程序

```
#import "fraction.h"

@interface Fraction (MathOps)
-(Fraction *) add: (Fraction *) f;
-(Fraction *) sub: (Fraction *) f;
-(Fraction *) mul: (Fraction *) f;
-(Fraction *) div: (Fraction *) f;
@end

@implementation Fraction (MathOps)
-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    Fraction *result = [[Fraction alloc] init];
    int resultNum, resultDenom;

    resultNum = numerator * f.denominator +
                denominator * f.numerator;
    resultDenom = denominator * f.denominator;

    [result setTo: resultNum over: resultDenom];
    [result reduce];

    return result;
}

-(Fraction *) sub: (Fraction *) f
{



## 第 11 章 类别和协议

```objectivec
// To sub two fractions:
// a/b - c/d = ((ad) - (bc)) / (b * d)

Fraction *result = [[Fraction alloc] init];
int resultNum, resultDenom;

resultNum = numerator * f.denominator -
              denominator * f.numerator;
resultDenom = denominator * f.denominator;

[result setTo: resultNum over: resultDenom];
[result reduce];

return result;
}

-(Fraction *) mul: (Fraction *) f
{
    Fraction *result = [[Fraction alloc] init];

    [result setTo: numerator * f.numerator
         over: denominator * f.denominator];
    [result reduce];

    return result;
}

-(Fraction *) div: (Fraction *) f
{
    Fraction *result = [[Fraction alloc] init];

    [result setTo: numerator * f.denominator
         over: denominator * f.numerator];
    [result reduce];

    return result;
}
@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    Fraction *a = [[Fraction alloc] init];
    Fraction *b = [[Fraction alloc] init];
    Fraction *result;

    [a setTo: 1 over: 3];
    [b setTo: 2 over: 5];

    [a print]; NSLog (@" + "); [b print]; NSLog (@" = ");
    result = [a add: b];
    [result print];
    NSLog (@"");
    [result release];

    [a print]; NSLog (@" -"); [b print]; NSLog (@"-----");
    result = [a sub: b];
    [result print];
    NSLog (@"");
    [result release];

    [a print]; NSLog (@" *"); [b print]; NSLog (@"-----");
    result = [a mul: b];
    [result print];
    NSLog (@"");
    [result release];

    [a print]; NSLog (@" /"); [b print]; NSLog (@"-----");
    result = [a div: b];
    [result print];
    NSLog (@"");
    [result release];
    [a release];
    [b release];

    [pool drain];

    return 0;
}
```

### 程序 11.1 输出

```
1/3
+
2/5
-----
11/15

1/3
-
2/5
-----
-1/15

1/3
*
2/5
-----
2/15

1/3
/
2/5
-----
5/6
```

## 230 第 11 章 类别和协议

再次意识到，在 Objective-C 中编写如下语句完全是合法的：

```
[a div: b print];
```

这一行直接打印将分数 a 除以 b 的结果，从而避免了像程序 11.1 中那样将结果中间赋值给变量 result。但是，你需要执行这种中间赋值，以便捕获生成的分数并随后释放其内存。否则，每次对分数执行算术运算时，你的程序都会泄漏内存。

程序 11.1 将新类别的接口和实现部分放在与测试程序相同的文件中。如前所述，此类别的接口部分可以放在原始 Fraction.h 头文件中，以便所有方法都在一个地方声明；也可以放在其自己的头文件中。

如果将类别放入主类定义文件中，则该类的所有用户都可以访问类别中的方法。如果你无法直接修改原始头文件（例如，如第二部分“基础框架”中所示，为库中的现有类添加类别），那么除了将其保持分离之外，你别无选择。

### 关于类别的一些说明

关于类别有几点值得一提。首先，虽然类别可以访问原始类的实例变量，但它不能添加自己的实例变量。如果你需要这样做，请考虑子类化。

此外，类别可以重写类中的另一个方法，但这通常被视为不良编程习惯。一方面，重写方法后，你将无法再访问原始方法。因此，你必须小心在替换方法中复制被重写方法的所有功能。如果你确实需要重写方法，子类化可能是正确的选择。如果你在子类中重写方法，你仍然可以通过向 super 发送消息来引用父类的方法。因此，你不必了解被重写方法的所有复杂细节；你可以简单地调用父类的方法，并将自己的功能添加到子类的方法中。

你可以按照我们概述的规则定义任意多个类别。如果一个方法在多个类别中定义，语言不指定将使用哪一个。

与普通接口部分不同，你不需要实现类别中的所有方法。这对于增量式程序开发很有用，因为你可以声明类别中的所有方法，并随时间逐步实现它们。

请记住，通过类别添加新方法来扩展类不仅影响该类，还影响其所有子类。例如，如果你向根对象 NSObject 添加新方法，这可能会很危险，因为每个人都将继承这些新方法，无论这是否是你的本意。

你通过类别向现有类添加的新方法完全可以满足你的目的，但它们可能与类的原始设计或意图不一致。例如，通过添加新类别和一些方法将正方形变成圆形（诚然，这是一种夸张），这会模糊类的定义，并不是良好的编程实践。

另外，对象/类别命名对必须是唯一的。在给定的 Objective-C 命名空间中，只能存在一个 `NSString (Private)` 类别。这可能很棘手，因为 Objective-C 命名空间在程序代码和所有库、框架及插件之间共享。这对于编写屏幕保护程序、偏好设置面板和其他插件的 Objective-C 程序员尤其重要，因为他们的代码将被注入到他们不控制的应用程序或框架代码中。

### 协议

协议是类之间共享的方法列表。协议中列出的方法没有相应的实现；它们旨由其他人（比如你！）来实现。协议提供了一种定义一组以指定名称相互关联的方法的方法。这些方法通常有文档说明，以便你知道它们如何执行，并且如果需要，你可以在自己的类定义中实现它们。

如果你决定实现特定协议的所有必需方法，则你被认为符合或采用该协议。

定义协议很简单：你只需使用 @protocol 指令，后跟协议名称（由你决定）。之后，你声明方法，就像在接口部分中声明一样。直到 @end 指令之前的所有方法声明都成为协议的一部分。

如果你选择使用 Foundation 框架，你会发现定义了几个协议。其中一个名为 NSCopying，它声明了一个方法，如果你的类要通过 copy（或 copyWithZone:）方法支持对象复制，则需要实现该方法。（第 18 章“复制对象”详细介绍了复制对象的主题。）

NSCopying 协议在标准 Foundation 头文件 NSObject.h 中的定义如下：

```
@protocol NSCopying
- (id)copyWithZone: (NSZone *)zone;
@end
```

如果在你的类中采用 NSCopying 协议，则必须实现名为 copyWithZone: 的方法。你通过在 @interface 行的一对尖括号（<>）内列出协议名称来告诉编译器你正在采用协议。协议名称位于类名及其父类名称之后，如下所示：

```
@interface AddressBook: NSObject <NSCopying>
```

这表示 AddressBook 是一个父类为 NSObject 的对象，并声明它符合 NSCopying 协议。因为系统已经知道协议中之前定义的方法（在此示例中，它从头文件 NSObject.h 中知道），所以你不需要在接口部分声明这些方法。但是，你需要在实现部分定义它们。

在此示例中，在 AddressBook 的实现部分，编译器期望看到定义 copyWithZone: 方法。

如果你的类采用多个协议，只需在尖括号内列出它们，并用逗号分隔：

```
@interface AddressBook: NSObject <NSCopying, NSCoding>
```

这告诉编译器 AddressBook 类采用 NSCopying 和 NSCoding 协议。同样，编译器期望在 AddressBook 实现部分中实现这些协议列出的所有必需方法。

如果你定义自己的协议，不必亲自实现它。但是，你正在提醒其他程序员，如果他们想采用该协议，则必须实现这些方法。这些方法可以从超类继承。因此，如果一个类符合 NSCopying 协议，则其子类也符合（尽管这并不意味着这些方法对该子类正确实现）。

你可以使用协议来定义你希望其他子类化你的类的人实现的方法。也许你可以为 GraphicObject 类定义一个 Drawing 协议；在其中，你可以定义 paint、erase 和 outline 方法：

```
@protocol Drawing
-(void) paint;
-(void) erase;
@optional
-(void) outline;
@end
```

作为 GraphicObject 类的创建者，你不一定想实现这些绘图方法。但是，你希望指定子类化 GraphicObject 类的人需要实现的方法，以符合他们试图创建的绘图对象的标准。





## 第 11 章 类别和协议

> 注意
> 请注意此处使用了可选指令。在该指令之后列出的任何方法都是可选的。也就是说，采用 Drawing 协议的对象不必实现 outline 方法即可符合该协议。（之后您可以在协议定义内使用 @required 指令切换回列出必需的方法。）

因此，如果您创建一个名为 Rectangle 的 GraphicObject 子类，并宣传（即，文档化）您的 Rectangle 类符合 Drawing 协议，那么该类的用户将知道他们可以向该类的实例发送 paint、erase 和（可能）outline 消息。

> 注意
> 不管怎么说，理论上是这样。编译器允许您声明符合某个协议，并且只有在您未实现这些方法时才会发出警告消息。

请注意，该协议不引用任何类，它是无类的。任何类都可以符合 Drawing 协议，而不仅仅是 GraphicObject 的子类。

您可以使用 conformsToProtocol: 方法来检查对象是否符合某个协议。例如，如果您有一个名为 currentObject 的对象，并想查看它是否符合 Drawing 协议，以便向其发送绘图消息，则可以编写如下代码：

```
id currentObject;
...
if ([currentObject conformsToProtocol: @protocol (Drawing)] == YES)
{
  // Send currentObject paint, erase and/or outline msgs
  ...
}
```

此处使用的特殊 @protocol 指令接受一个协议名称并生成一个 Protocol 对象，这就是 conformsToProtocol: 方法所期望的参数。

您可以通过在类型名称后的尖括号中包含协议名称来借助编译器检查变量的符合性，如下所示：

```
id <Drawing> currentObject;
```

这告诉编译器 currentObject 将包含符合绘图协议的对象。如果您将一个不符合绘图协议的静态类型对象（假设您有一个不符合的 Square 类）赋值给 currentObject，编译器会发出类似这样的警告消息：

warning: class 'Square' does not implement the 'drawing' protocol

这是编译器检查；因此，将 id 变量赋值给 currentObject 不会生成此消息，因为编译器无法得知 id 变量中存储的对象是否符合绘图协议。

如果变量将持有符合多个协议的对象，则可以列出多个协议，如下行所示：

```
id <NSCopying, NSCoding> myDocument;
```

定义协议时，可以扩展现有协议的定义。此协议声明表示 Drawing3D 协议也采用 Drawing 协议：

```
@protocol Drawing3D <Drawing>
```

因此，任何采用 Drawing3D 协议的类都必须实现该协议列出的方法，以及 Drawing 协议中的方法。

最后，类别也可以采用协议，如下所示：

```
@interface Fraction (Stuff) <NSCopying, NSCoding>
```

此处 Fraction 有一个名为 Stuff 的类别（好吧，这不是最好的命名选择！），它采用 NSCopying 和 NSCoding 协议。

与类名一样，协议名称必须唯一。

### 非正式协议

您在阅读中可能会遇到非正式协议的概念。这实际上是一个列出一组方法但不实现它们的类别。每个人（或几乎所有人）都从同一个根对象继承，因此非正式类别通常为根类定义。有时非正式协议也被称为抽象协议。

如果您查看头文件 <NScriptWhoseTests.h>，可能会发现一些看起来如下的方法声明：

```
@interface NSObject (NSCopyComparisonMethods)
- (BOOL)isEqualTo:(id)object;
- (BOOL)isLessThanOrEqualTo:(id)object;
- (BOOL)isLessThan:(id)object;
- (BOOL)isGreaterThanOrEqualTo:(id)object;
- (BOOL)isGreaterThan:(id)object;
- (BOOL)isGreaterThan:(id)object;
- (BOOL)isEqualTo:(id)object;
- (BOOL)isLike:(NSString *)object;
- (BOOL)isInstanceVariable:(NSString *)object;
@end
```

这为 NSObject 类定义了一个名为 NSCopyComparisonMethods 的类别。这个非正式协议列出了一组方法（此处列出了九个），这些方法可以作为该协议的一部分来实现。非正式协议实际上只不过是在一个名称下对方法进行分组。这从文档化和方法模块化的角度来说，在某种程度上有所帮助。

声明非正式协议的类本身并不实现这些方法，而选择实现这些方法的子类需要在其接口部分重新声明它们，并实现其中一个或多个。与正式协议不同，编译器对非正式协议不提供任何帮助；没有编译器符合性或测试的概念。

如果对象采用正式协议，则该对象必须符合协议中的所有必需消息。这可以在运行时和编译时强制执行。如果对象采用非正式协议，则该对象可能不需要采用协议中的所有方法，具体取决于协议。对非正式协议的符合性可以在运行时（通过 respondsToSelector:）强制执行，但不能在编译时强制执行。

> **注意**
> 之前描述的添加到 Objective C 2.0 语言中的 @optional 指令旨在取代非正式协议的使用。您可以看到这在几个 UIKit 类中被使用（UIKit 是 Cocoa Touch 框架的一部分）。

### 复合对象

您已经学习了通过子类化、使用类别和 posing 等技术扩展类定义的几种方法。另一种技术涉及定义一个由一个或多个其他类的对象组成的类。这个新类的对象被称为复合对象，因为它由其他对象组成。

举例来说，请考虑您在第 8 章“继承”中定义的 Square 类。您将其定义为 Rectangle 的子类，因为您认识到正方形只是边长相等的矩形。当您定义子类时，它会继承父类的所有实例变量和方法。在某些情况下，这是不希望的——例如，父类中定义的一些方法可能不适合子类使用。Rectangle 的 setWidth:andHeight: 方法被 Square 类继承，但实际上不适用于正方形（尽管它能正常工作）。此外，当您创建子类时，必须确保所有继承的方法都能正常工作，因为类的使用者将能够访问它们。

作为子类化的替代方案，您可以定义一个新类，将其一个实例变量设置为您想要扩展的类的一个对象。然后，您只需在新类中定义适合该类的那些方法。回到 Square 示例，以下是定义正方形的另一种方法：

```
@interface Square: NSObject
{
    Rectangle *rect;
}
-(int) setSide: (int) s;
-(int) side;
-(int) area;
-(int) perimeter;
@end
```

此处 Square 类定义了四个方法。与子类版本不同，子类版本可让您直接访问 Rectangle 的方法（setWidth:、setHeight:、setWidth:andHeight:、width 和 height），这些方法不在此 Square 定义中。这很合理，因为在处理正方形时，这些方法确实不合适。

如果您以这种方式定义 Square，它就负责为其包含的矩形分配内存。例如，在不重写方法的情况下，语句

```
Square *mySquare = [[Square alloc] init];
```

会分配一个新的 Square 对象，但不会分配存储在其实例变量 rect 中的 Rectangle 对象。

解决方案是重写 init 或添加一个新方法（如 initWithSide:）来执行分配。该方法可以分配 Rectangle rect 并适当设置其边长。您还需要重写 dealloc 方法（您在第 8 章中学习过如何使用 Rectangle 类来做到这一点），以在释放 Square 本身时释放 Rectangle rect 所使用的内存。

在 Square 类中定义方法时，您仍然可以利用 Rectangle 的方法。例如，以下是实现 area 方法的方法：

```
-(int) area
{
    return [rect area];
}
```

实现其余方法留作练习（请参见随后的练习 5）。

### 练习

- 1. 扩展程序 11.1 中的 MathOps 类别，添加一个 invert 方法，该方法返回接收者的倒数形式的 Fraction。

- 2. 为 Fraction 类添加一个名为 comparison 的类别。在此类别中，根据以下声明添加两个方法：
  - -(BOOL) isEqualTo: (Fraction *) f;
  - -(int) compare: (Fraction *) f;
  第一个方法如果两个分数相同则应返回 YES，否则返回 NO。比较分数时要小心（例如，将 3/4 与 6/8 进行比较应返回 YES）。
  第二个方法如果接收者小于参数所表示的分数则应返回 -1，如果两者相等则返回 0，如果接收者大于参数则返回 1。





### 练习

- 3. 通过添加符合本章前面列出的非正式协议 NSComparisonMethods 的方法来扩展 Fraction 类。实现该协议中的前六个方法（isEqualTo:, isLessThanOrEqualTo:, isLessThan:, isGreaterThanOrEqualTo:, isGreaterThan:, 和 isNotEqualTo:）并对其进行测试。

- 4. 函数 sin()、cos() 和 tan() 是标准库的一部分（scanf() 也是如此）。这些函数在头文件 <math.h> 中声明，你应使用以下行将其导入程序：

    `#import <math.h>`

    你可以使用这些函数分别计算其 double 参数的正弦、余弦或正切值，该参数以弧度表示。结果也作为双精度浮点值返回。因此，你可以使用以下行来计算 d 的正弦值，其中角度 d 以弧度表示。

    `result = sin(d);`

    向第 6 章“决策制定”中定义的计算器类添加一个名为 Trig 的类别。根据以下声明向此类别添加方法来计算正弦、余弦和正切：

    `-(double) sin;`
    `-(double) cos;`
    `-(double) tan;`

- 5. 鉴于本章中关于复合对象的讨论以及以下接口部分：

    ```
    @interface Square: Object
    {
        Rectangle *rect;
    }
    -(Square *) initWithSide: (int) s;
    -(void) setSide: (int) s;
    -(int) side;
    -(int) area;
    -(int) perimeter;
    -(id) dealloc; // Override to release the Rectangle object's memory
    @end
    ```
    编写 Square 的实现部分和一个测试程序来检查其方法。

## 第 12 章 预处理器

预处理器提供了工具，使你能够开发更易于开发、读取、修改和移植到不同系统的程序。你还可以使用预处理器来字面上自定义 Objective-C 语言，以适应特定的编程应用或你自己的编程风格。

预处理器是 Objective-C 编译过程的一部分，用于识别可以分布在整个程序中的特殊语句。正如其名称所暗示的，预处理器实际上在分析 Objective-C 程序本身之前处理这些语句。预处理语句由井号（#）的存在来标识，该符号必须是行上的第一个非空格字符。正如你将看到的，预处理语句的语法与普通 Objective-C 语句略有不同。我们首先来看看 #define 语句。

### #define 语句

#define 语句的主要用途之一是为程序常量分配符号名称。预处理语句

```
#define TRUE 1
```

定义名称 TRUE 并使其等同于值 1。随后，名称 TRUE 可以在程序中任何可以使用常量 1 的地方使用。每当出现此名称时，预处理器会自动将其定义的值 1 替换到程序中。例如，你可能有以下使用定义名称 TRUE 的 Objective-C 语句：

```
gameOver = TRUE;
```

此语句将 TRUE 的值赋给 gameOver。你无需关心为 TRUE 定义的实际值，但因为你知道将其定义为 1，所以前面的语句效果是将 1 赋给 gameOver。预处理语句

```
#define FALSE 0
```

定义名称 FALSE 并使其在程序中的后续使用等同于指定值 0。因此，语句

```
gameOver = FALSE;
```

将 FALSE 的值赋给 gameOver，而语句

```
if ( gameOver == FALSE ) ...
```

将 gameOver 的值与定义的 FALSE 值进行比较。

定义的名称不是变量。因此，除非替换定义值的结果是变量，否则不能向其赋值。每当在程序中使用定义的名称时，预处理器会自动将 #define 语句中定义名称右侧出现的所有内容替换到程序中。这类似于使用文本编辑器进行查找和替换；在此情况下，预处理器用其关联文本替换定义名称的所有出现。

请注意，#define 语句具有特殊语法：不使用等号将值 1 赋给 TRUE。此外，语句末尾没有分号。你很快就会明白这种特殊语法存在的原因。

#define 语句通常放在程序开头，位于 #import 或 #include 语句之后。这不是必需的；它们可以出现在程序中的任何位置。但是，名称必须在被程序引用之前定义。定义的名称不表现得像变量：不存在局部 define 这一说法。定义名称后，随后可以在程序中的任何位置使用它。大多数程序员将他们的 define 放在头文件中，以便多个源文件可以使用。

作为使用定义名称的另一个示例，假设你想要编写两个方法来查找圆对象的面积和周长。因为这两个方法都需要使用常量 PI，而 PI 不是一个特别容易记住的常量，因此在程序开始时定义此常量的值一次，然后在每个方法中需要的地方使用此值可能是有意义的。

因此，你可以在程序中包含以下内容：

```
#define PI 3.141592654
```

然后，你可以在两个 Circle 方法中这样使用它（这假设 Circle 类有一个名为 radius 的实例变量）：

```
-(double) area
{
    return PI * radius * radius;
}
```

```
-(double) circumference
{
    return 2.0 * PI * radius;
}
```

将常量分配给符号名称，使你无需在每次想要在程序中使用特定常量时都要记住它。此外，如果你需要更改常量的值（例如，如果你发现自己使用了错误的值），则只需在程序的一个位置更改该值：在 #define 语句中。如果不采用这种方法，你将不得不在整个程序中搜索，并在每次使用常量时显式更改其值。

你可能已经意识到，迄今所示的所有 define（TRUE、FALSE 和 PI）都采用大写字母编写。这样做是为了在视觉上区分定义的值和变量。一些程序员采用约定，即所有定义的名称都大写，以便轻松确定名称何时表示变量或对象、类名或定义的名称。另一种常见约定是用字母 k 作为 define 的前缀。在这种情况下，名称的以下字符不大写：kMaximumValues 和 kSignificantDigits 是遵循此约定的两个定义名称示例。

为常量值使用定义的名称有助于使程序更易于扩展。例如，当你学习如何处理数组时，你可以定义一个值，而不是将要分配的数组大小硬编码：

```
#define MAXIMUM_DATA_VALUES 1000
```

然后，你可以基于此定义的值来对数组的大小（例如内存中的数组分配）和该数组的有效索引的所有引用进行依据。

另外，如果程序在使用数组大小的所有情况下都编写为使用 MAXIMUM_DATA_VALUES，那么如果以后需要更改数组大小，前面的定义可能是程序中唯一需要更改的值。

### 更高级的定义类型

名称的定义可以包含不仅仅是简单常量值。它可以包含表达式，而且，正如你很快将看到的，几乎可以包含任何其他内容！

以下定义了名称 TWO_PI，使其等于 2.0 和 3.141592654 的乘积：

```
#define TWO_PI 2.0 * 3.141592654
```

你随后可以在程序中任何表达式 2.0 * 3.141592654 有效的地方使用这个定义的名称。因此，你可以用以下语句替换前一个示例中 circumference 方法的 return 语句：

```
return TWO_PI * radius;
```

每当在 Objective-C 程序中遇到定义的名称时，#define 语句中该名称右侧出现的所有内容都会在程序的该点被逐字替换为该名称。因此，当预处理器在先前显示的 return 语句中遇到名称 TWO_PI 时，它会用 #define 语句中为此名称出现的内容来替换此名称。因此，预处理器



只要程序中出现已定义的名称 TWO_PI，就会将其字面替换为 2.0 * 3.141592654。

预处理器每当出现已定义的名称时都会执行字面文本替换，这就是为什么你通常不希望在 #define 语句末尾加上分号的原因。如果你这样做了，分号也会在已定义的名称出现的每个位置被替换到程序中。如果你将 PI 定义为

```
#define PI 3.141592654
```

然后编写

```
return 2.0 * PI * r;
```

预处理器会将已定义名称 PI 的出现替换为 3.141592654。因此，编译器会将此语句视为

```
return 2.0 * 3.141592654 * r;
```

在预处理器完成替换后，这将导致语法错误。请记住，除非你确定确实需要分号，否则不要在 define 语句末尾加上分号。

预处理器定义本身不必是一个有效的 Objective-C 表达式，只要结果表达式在使用的任何位置都是有效的即可。例如，你可以设置这些定义：

```
#define AND &&
#define OR ||
```

然后你可以编写诸如

```
if ( x > 0 AND x < 10 )
```

...

以及

```
if ( y == 0 OR y == value )
```

...

的表达式。

你甚至可以为相等性测试包含一个 #define：

```
#define EQUALS ==
```

然后，你可以编写如下语句：

```
if ( y EQUALS 0 OR y EQUALS value )
```

...

这消除了在相等性测试中错误地使用单个等号的非常现实的可能性。

虽然这些示例说明了 #define 的强大功能，但你应该注意，以这种方式重新定义底层语言的语法通常被认为是不良的编程实践。此外，这会使其他人更难理解你的代码。

为了使事情更加有趣，已定义的值本身可以引用另一个已定义的值。因此，这两个 #define 行是完全有效的：

```
#define PI 3.141592654
#define TWO_PI 2.0 * PI
```

名称 TWO_PI 是基于先前定义的名称 PI 定义的，从而无需再次拼写出值 3.141592654。

像本示例中那样颠倒定义的顺序也是有效的：

```
#define TWO_PI 2.0 * PI
#define PI 3.141592654
```

规则是，只要在程序中使用已定义名称时所有内容都已定义，你就可以在定义中引用其他已定义的值。

良好地使用 #define 通常可以减少程序中对注释的需求。

考虑以下语句：

```
if ( year % 4 == 0 && year % 100 != 0 || year % 400 == 0 )
...
```

此表达式测试变量 year 是否为闰年。现在考虑以下 #define 语句及随后的 if 语句：

```
#define IS_LEAP_YEAR year % 4 == 0 && year % 100 != 0 \
|| year % 400 == 0
```

```
if ( IS_LEAP_YEAR )
...
```

通常，预处理器假设定义包含在程序的一行中。如果需要第二行，则该行的最后一个字符必须是反斜杠字符。该字符向预处理器发出继续信号，否则会被忽略。对于多个继续行也是如此；每个要继续的行都必须以反斜杠字符结尾。

前面的 #define 语句比直接显示在它前面的语句要容易理解得多。不需要注释，因为该语句是自解释的。当然，该定义将你限制为测试变量 year 以查看它是否为闰年。如果你可以编写一个定义来查看任何年份是否为闰年，而不仅仅是变量 year，那将很好。实际上，你可以编写一个接受一个或多个参数的定义，这引出了我们下一个讨论点。

IS_LEAP_YEAR 可以定义为接受一个或多个参数 y，如下所示：

```
#define IS_LEAP_YEAR(y) y % 4 == 0 && y % 100 != 0 \
|| y % 400 == 0
```

与方法定义不同，你在这里不定义参数 y 的类型，因为你只是执行字面文本替换——你并没有调用函数。请注意，在定义带参数的名称时，定义名称与参数列表的左括号之间不允许有空格。

使用前面的定义，你可以编写如下语句：

```
if ( IS_LEAP_YEAR ( year ) )
...
```

这测试 year 的值是否为闰年。或者你可以编写此内容来测试 nextYear 的值是否为闰年：

```
if ( IS_LEAP_YEAR ( nextYear ) )
...
```

在前面的语句中，IS_LEAP_YEAR 的定义直接替换在 if 语句内部，参数 nextYear 在定义中出现的任何地方都替换 y。因此，编译器实际上会将 if 语句视为如下内容：

```
if ( nextYear % 4 == 0 && nextYear % 100 != 0 || nextYear % 400 == 0 )
...
```

定义通常被称为宏。此术语更常用于接受一个或多个参数的定义。

这个名为 SQUARE 的宏只是对其参数求平方：

```
#define SQUARE(x) x * x
```

虽然 SQUARE 的宏定义很简单，但在定义宏时必须避免一个有趣的陷阱。正如我们所描述的，语句 `y = SQUARE (v);` 将 v 的值赋给 y。考虑一下以下语句会发生什么：

```
y = SQUARE (v + 1);
```

此语句不会像你预期的那样将 (v + 1) 的值赋给 y。因为预处理器将参数执行字面文本替换到宏定义中，前面的表达式实际上会被求值为：

```
y = v + 1 * v + 1;
```

这显然不会产生预期的结果。为了正确处理这种情况，SQUARE 宏的定义中需要括号：

```
#define SQUARE(x) ((x) * (x))
```

尽管前面的定义可能看起来很奇怪，但请记住，传递给 SQUARE 宏的整个表达式会在定义中 x 出现的任何地方被字面替换。使用新的 SQUARE 宏定义，语句

```
y = SQUARE (v + 1);
```

随后会被正确求值为

```
y = ( (v + 1) * (v + 1) );
```

以下宏允许你轻松地从 Fraction 类中即时创建新分数：

```
#define MakeFract(x,y) [[Fraction alloc] initWith: x over: y]
```

然后你可以编写诸如

```
myFract = MakeFract ( 1, 3); // Make the fraction 1/3
```

或甚至

```
sum = [MakeFract (n1, d1) add: MakeFract (n2, d2)];
```

的表达式，以添加分数 n1/d1 和 n2/d2。

在定义宏时，条件表达式运算符特别有用。

以下定义了一个名为 MAX 的宏，用于返回两个值中的最大值：

```
#define MAX(a,b) ( (a) > (b) ? (a) : (b) )
```

此宏使你随后可以编写诸如

```
limit = MAX (x + y, minValue);
```

的语句。

这将 x + y 和 minValue 中的最大值赋给 limit。整个 MAX 定义周围都放置了括号，以确保诸如

```
MAX (x, y) * 100
```

这样的表达式被正确求值。

每个参数周围都单独放置了括号，以确保诸如

```
MAX (x & y, 2)
```

这样的表达式被正确求值。

& 运算符是按位与运算符，其优先级低于宏中使用的 > 运算符。如果没有宏定义中的括号，> 运算符将在按位与之前被求值，从而产生错误的结果。

以下宏测试字符是否为小写字母：

```
#define IS_LOWER_CASE(x) ( (x) >= 'a' && (x) <= 'z' )
```

因此，它允许你编写诸如

```
if ( IS_LOWER_CASE (c) )
```

...

的表达式。

你甚至可以在另一个宏定义中使用此宏，将字符从小写转换为大写，并保持任何非小写字符不变：

```
#define TO_UPPER(x) ( IS_LOWER_CASE (x) ? (x) - 'a' + 'A' : (x) )
```

同样，这里你处理的是标准 ASCII 字符集。当你在第二部分学习 Foundation 字符串对象时，你将看到如何执行也适用于国际（Unicode）字符集的大小写转换。





### # 运算符

如果你在宏定义中将 # 放在参数前面，当宏被调用时，预处理器会将宏参数创建为一个常量 C 风格字符串。例如，定义

```
#define str(x) # x
```

会导致随后的调用

```
str (testing)
```

被预处理器展开为

```
"testing"
```

因此，printf 调用

```
printf (str ("Programming in Objective-C is fun.\n"));
```

等同于

```
printf ("Programming in Objective-C is fun.\n");
```

预处理器在实际宏参数周围插入双引号。预处理器保留参数中的任何双引号或反斜杠。因此

```
str ("hello")
```

产生

```
"\"hello\""
```

# 运算符的一个更实际示例可能出现在以下宏定义中：

```
#define printint(var) printf (# var " = %i\n", var);
```

此宏用于显示整数变量的值。如果 count 是一个值为 100 的整数变量，语句

```
printint (count);
```

将展开为：

```
printf ("count" " = %i\n", count);
```

编译器将两个相邻的字符串字面量连接成一个字符串。因此，在对两个相邻字符串执行连接后，语句变为

```
printf ("count = %i\n", count);
```

### ### 运算符

## 运算符用于宏定义中连接两个标记。它前面（或后面）是宏的参数名。预处理器取调用宏时提供的实际参数，并将该参数与 ## 后面（或前面）的任何标记合并为一个标记。

例如，假设你有一个从 x1 到 x100 的变量列表。你可以编写一个名为 printx 的宏，它只接受一个 1–100 的整数值作为参数，并显示相应的 x 变量，如下所示：

```
#define printx(n) printf ("%i\n", x ## n)
```

define 中读取为

```
x ## n
```

的部分表示使用 ## 前后出现的标记（分别是字母 x 和参数 n），并将它们合并为一个标记。因此，调用

```
printx (20);
```

将展开为以下内容：

```
printf ("%i\n", x20);
```

printx 宏甚至可以使用先前定义的 printint 宏来显示变量名及其值：

```
#define printx(n) printf (x ## # n)
```

调用

```
printx (10);
```

首先展开为

```
printf (x10);
```

然后展开为

```
printf ("%i" " = %i\n", x10);
```

最后展开为以下内容：

```
printf ("x10 = %i\n", x10);
```

### #import 语句

当你用 Objective-C 编程一段时间后，你会发现自己正在开发一组自己的宏，并希望在每个程序中使用它们。但与其在编写的每个新程序中重新输入这些宏，不如利用预处理器将所有定义收集到一个单独的文件中，然后使用 #import 语句将它们包含到程序中。这些文件（类似于你之前遇到但未亲自编写的文件）通常以 .h 字符结尾，被称为头文件或包含文件。

假设你正在编写一系列用于执行各种公制换算的程序。你可能希望为执行换算所需的各种常量设置一些 #define 语句：

```
#define INCHES_PER_CENTIMETER 0.394
#define CENTIMETERS_PER_INCH (1 / INCHES_PER_CENTIMETER)

#define QUARTS_PER_LITER 1.057
#define LITERS_PER_QUART (1 / QUARTS_PER_LITER)

#define OUNCES_PER_GRAM 0.035
#define GRAMS_PER_OUNCE (1 / OUNCES_PER_GRAM)
...
```

假设你将之前的定义输入到系统中名为 metric.h 的单独文件中。任何随后需要使用 metric.h 文件中包含的任何定义的程序，都可以通过简单地发出此预处理器指令来实现：

```
#import "metric.h"
```

此语句必须出现在 metric.h 中包含的任何 #define 语句被引用之前，通常放在源文件的开头。预处理器在系统中查找指定的文件，并有效地将文件内容复制到 #import 语句出现的精确位置的程序中。因此，文件中的任何语句都被视为就好像它们直接在该点输入到程序中一样。

头文件名周围的双引号指示预处理器在一个或多个文件目录中查找指定的文件（通常，首先在包含源文件的目录中查找，但预处理器实际搜索的位置可以通过修改 Xcode 中的相应项目设置来指定）。

相反，将文件名括在 < 和 > 字符内，如

```
#import <Foundation/Foundation.h>
```

会导致预处理器仅在特殊的“系统”头文件目录或目录中查找包含文件，当前目录不会被搜索。同样，在 Xcode 中，你可以通过从菜单中选择 Project，Edit Project Settings 来更改这些目录。

> **注意**
> 
> 在编译本书此部分的程序时，Foundation.h 头文件是从我系统上的此目录导入的：
> 
> /Developer/SDKs/MacOSX10.5.sdk/System/Library/Frameworks/Foundation.framework/Versions/C/Headers.

要查看包含文件在实际程序示例中的用法，请将先前给出的六个 #define 语句输入到名为 metric.h 的文件中。然后以通常方式输入并运行程序 12.1。

## 程序 12.1

```
/* Illustrate the use of the #import statement
   Note: This program assumes that definitions are
   set up in a file called metric.h */
#import <Foundation/Foundation.h>
#import "metric.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    float liters, gallons;

    NSLog (@"*** Liters to Gallons ***");
    NSLog (@"Enter the number of liters:");
    scanf (@"%f", &liters);

    gallons = liters * QUARTS_PER_LITER / 4.0;
    NSLog (@"%g liters = %g gallons", liters, gallons);

    [pool drain];
    return 0;
}
```

## 程序 12.1 输出

```
*** Liters to Gallons ***
Enter the number of liters:
55.75
55.75 liters = 14.7319 gallons.
```

程序 12.1 相当简单，因为它只显示了从包含文件 metric.h 引用的一个定义值（QUARTS_PER_LITER）。尽管如此，观点已经很明确：定义输入到 metric.h 后，它们可以在任何使用适当 #import 语句的程序中使用。

包含文件功能最好的一点之一是，它使你能够集中定义，从而确保所有程序引用相同的值。此外，包含文件中包含的值中发现的错误只需在该一处进行更正，从而消除了更正每个使用该值的程序的需要。任何引用了错误值的程序只需重新编译，而无需编辑。

其他系统包含文件包含存储在底层 C 系统库中的各种函数的声明。例如，文件 limits.h 包含指定各种字符和整数数据类型大小的系统相关值。例如，int 的最大大小由该文件中的名称 INT_MAX 定义。unsigned long int 的最大大小由 ULONG_MAX 定义，依此类推。

float.h 头文件提供有关浮点数据类型的信息。例如，FLT_MAX 指定最大浮点数，FLT_DIG 指定 float 类型的十进制精度位数。

文件 string.h 包含执行字符串操作（如复制、比较和连接）的库例程的声明。如果你专门使用 Foundation 字符串类（在第 15 章“数字、字符串和集合”中讨论），你可能不需要在程序中使用这些例程中的任何一个。

### 条件编译

Objective-C 预处理器提供一项称为条件编译的功能。条件编译常用于创建一个可以编译为在不同计算机系统上运行的程序。它也常用于在程序中开启或关闭各种语句，例如打印变量值或跟踪程序执行流程的调试语句。

### #ifdef、#endif、#else 和 #ifndef 语句

不幸的是，程序有时必须依赖于系统相关参数，这些参数需要在不同处理器（例如，Power PC 与 Intel）或特定操作系统版本（例如，Tiger 与 Leopard）上以不同方式指定。

如果你有一个大型程序，它对计算机系统的特定硬件和/或软件有许多此类依赖（你应尽可能将其最小化），你可能最终会有许多定义，当程序移植到另一台计算机系统时，这些定义的值需要更改。

你可以通过使用预处理器的条件编译功能，帮助减少程序移植时更改这些定义的问题，并可以将每台不同机器的这些定义的值纳入程序中。作为一个简单示例，以下语句的效果是：如果符号 MAC_OS_X 之前已定义，则将 DATADIR 定义为“/unix/data”，否则定义为“/usr/data”：

```
#ifdef MAC_OS_X
# #define DATADIR "/unix/data"
#else
# #define DATADIR "/usr/data"
#endif
```





## 条件编译

如您在此处所示，在以 # 开头的预处理器语句后面，可以放置一个或多个空格。

#ifdef、#else 和 #endif 语句的行为与您预期的一致。如果 #ifdef 行中指定的符号已经定义（通过 #define 语句或在编译程序时通过命令行定义），编译器将处理其后直到 #else、#elif 或 #endif 的行，否则将忽略这些行。

要向预处理器定义符号 POWER_PC，请使用以下语句：

```
#define POWER_PC 1
```

或者甚至只需

```
#define POWER_PC
```

即可。如您所见，在定义的名称后面不需要出现任何文本即可满足 #ifdef 测试。编译器还允许您在编译程序时，通过编译器命令的特殊选项向预处理器定义一个名称。命令行

```
gcc -framework Foundation -D POWER_PC program.m -
```

该命令行向预处理器定义名称 POWER_PC，导致 program.m 内的所有 #ifdef POWER_PC 语句求值为 TRUE（请注意，必须在命令行上在程序名称之前键入 -D POWER_PC）。这种技术使您无需编辑源程序即可定义名称。

在 Xcode 中，您可以在“项目设置”下选择“添加用户定义设置”来添加新的定义名称并指定其值。

#ifndef 语句与 #ifdef 遵循相同的原则。该语句的用法类似，只不过它会在指定符号未定义时处理随后的行。

如前所述，条件编译在调试程序时非常有用。

您的程序中可能嵌入了许多 printf 调用，用于显示中间结果和跟踪执行流程。如果定义了特定名称（例如 DEBUG），您可以通过条件编译将这些语句编译到程序中来启用它们。例如，您可以使用以下语句序列，仅在程序已使用定义的名称 DEBUG 进行编译时才显示某些变量的值：

```
#ifdef DEBUG
NSLog (@"User name = %s, id = %i", username, userid);
#endif
```

您的程序中可能有许多这样的调试语句。在调试程序时，可以定义 DEBUG 进行编译，以便编译所有调试语句。当程序正常工作时，可以在未定义 DEBUG 的情况下重新编译。这还有一个额外的好处，即减小程序的大小，因为所有调试语句都不会被编译进去。

### #if 和 #elif 预处理器语句

#if 预处理器语句提供了一种更通用的方式来控制条件编译。#if 语句可用于测试常量表达式是否求值为非零。如果表达式的结果非零，则处理随后直到 #else、#elif 或 #endif 的行；否则，将跳过这些行。

作为这种用法的示例，Foundation 头文件 NSString.h 中出现了以下行：

```
#ifndef NS_MAX_STRING_LENGTH
#define NSMaximumStringLength (INT_MAX-1)
#endif
```

这会测试已定义变量 MAC_OS_X_VERSION_MIN_REQUIRED 的值与已定义变量 MAC_OS_X_VERSION_10_5 的值。如果前者小于后者，则处理随后的 #define；否则，将跳过它。推测，如果程序在 MAC OS X 10.5 或更高版本上编译，这会将字符串的最大长度设置为整数的最大大小减 1。

特殊运算符

```
defined (name)
```

也可以在 #if 语句中使用。这组预处理器语句的作用相同：

```
#if defined (DEBUG)
#endif
```

和

```
#ifdef DEBUG
...
#endif
```

以下语句出现在 NSObjCRuntime.h 头文件中，目的是根据正在使用的特定编译器定义 NS_INLINE（如果尚未定义）：

```
#if defined(__NS_INLINE__)
 #if defined(__GNUC__)
 #define NS_INLINE __attribute__((always_inline))
 #elif defined(__MWERKS__) || defined(__cplusplus)
 #define NS_INLINE static __inline
 #elif defined(__MSC_VER)
 #define NS_INLINE static __inline
 #elif defined(__WATCOMC__)
 #define NS_INLINE static __inline__
#endif
```

#if 的另一种常见用法出现在如下所示的代码序列中：

```
#if defined (DEBUG) && DEBUG
...
#endif
```

这会导致 #if 之后直到 #endif 之前的语句仅在 DEBUG 已定义且具有非零值时才被处理。

### #undef 语句

有时您需要使已定义的名称变为未定义。您可以使用 #undef 语句来实现这一点。要删除特定名称的定义，请编写以下内容：

```
#undef name
```

因此，此语句删除 POWER_PC 的定义：

```
#undef POWER_PC
```

随后的 #ifdef POWER_PC 或 #if defined (POWER_PC) 语句求值为 FALSE。

至此，我们对预处理器的讨论结束。附录 B，“Objective-C 语言摘要”描述了此处未介绍的其他一些预处理器语句。

## 练习

- 1. 在您的机器上找到系统头文件 limits.h 和 float.h。检查这些文件以查看其中包含的内容。如果这些文件包含其他头文件，请务必也找到它们，以检查其内容。

- 2. 定义一个名为 MIN 的宏，用于返回两个值中的较小值。然后编写一个程序来测试该宏定义。

- 3. 定义一个名为 MAX3 的宏，用于返回三个值中的最大值。编写一个程序来测试该定义。

- 4. 编写一个名为 IS_UPPER_CASE 的宏，如果字符是大写字母，则返回非零值。

- 5. 编写一个名为 IS_ALPHABETIC 的宏，如果字符是字母字符，则返回非零值。该宏应使用章节文本中定义的 IS_LOWER_CASE 宏和练习 4 中定义的 IS_UPPER_CASE 宏。

- 6. 编写一个名为 IS_DIGIT 的宏，如果字符是 0 到 9 的数字，则返回非零值。在另一个名为 IS_SPECIAL 的宏的定义中使用此宏，如果字符是特殊字符（即不是字母也不是数字），则该宏返回非零结果。请务必使用练习 5 中开发的 IS_ALPHABETIC 宏。

254 第 12 章 预处理器

- 7. 编写一个名为 `ABSOLUTE_VALUE` 的宏，用于计算其参数的绝对值。确保该宏能正确求值类似这样的表达式：`ABSOLUTE_VALUE (x + delta)`

- 8. 考虑本章中 `printf` 宏的定义：

```
#define printx(n) printf ( "%i\n", x # n )
```

以下代码能否用于显示 100 个变量 x1-x100 的值？为什么或为什么不？

```
for ( i = 1; i <= 100; ++i )
    printx ( i );
```

## 第 13 章

### 底层 C 语言特性

本章描述了编写 Objective-C 程序不一定需要知道的 Objective-C 语言特性。事实上，其中大部分来自底层 C 编程语言。函数、结构、指针、联合和数组等特性最好按需学习。由于 C 是过程式语言，其中一些特性与面向对象编程相悖。它们还可能干扰 Foundation 框架实现的一些策略，例如内存分配方法或处理包含多字节字符的字符串。

> **注意**
> 在 Objective-C 层面有处理多字节字符的方法，但 Foundation 通过其 `NSString` 类提供了一个更优雅的解决方案。

另一方面，某些应用程序可能要求您使用较低级别的方法，也许是为了优化。例如，如果您正在处理大型数据数组，可能希望使用 Objective-C 的内置数组数据结构，而不是 Foundation 的数组对象（在第 15 章“数字、字符串和集合”中有描述）。如果需要将重复操作分组并模块化程序，函数也很有用。

浏览本章以了解材料概览，读完第二部分“Foundation 框架”后再回来。或者，您可以完全跳过本章，直接进入第二部分（涵盖 Foundation 框架）。如果您最终需要支持他人的代码或开始浏览某些 Foundation 框架头文件，您将遇到本章中介绍的一些结构。几个 Foundation 数据类型，例如 `NSRange`、`NSPoint` 和 `NSRect`，需要对结构有基本的了解，结构在此章中有描述。在这种情况下，您可以返回本章并阅读相应部分以理解这些概念。





### 数组

Objective-C 语言允许用户定义一组称为数组的有序数据项。本节介绍如何定义和操作数组。后续章节将说明数组如何与函数、结构体、字符串和指针协同工作。

假设你想将一组成绩读入计算机，然后对这些成绩执行一些操作，例如按升序排序、计算平均值或求中位数。在对一组成绩进行排序的过程中，你必须输入每个成绩后才能执行此类操作。

在 Objective-C 中，你可以定义一个名为 grades 的变量，它代表的不是单个成绩值，而是一整组变量。然后，你可以使用称为索引号或下标的数字来引用集合中的每个元素。而在数学中，带下标的变量 $x_i$ 指的是集合中第 i 个元素 x，在 Objective-C 中，等效的记法如下：

```
x[i]
```

因此，表达式
```
grades[5]
```
（读作 "grades sub 5"）引用名为 grades 的数组中的第 5 个元素。在 Objective-C 中，数组元素从编号 0 开始，因此
```
grades[0]
```
实际上引用数组的第一个元素。

你可以在任何可以使用普通变量的地方使用单个数组元素。例如，你可以用这样的语句将数组值赋给另一个变量：
```
g = grades[50];
```
该语句将 grades[50] 中包含的值赋给 g。更一般地，如果 i 被声明为整数变量，语句
```
g = grades[i];
```
将 grades 数组中第 i 个元素包含的值赋给 g。

只需将数组元素指定在等号左侧，就可以将值存储在数组元素中。在语句
```
grades[100] = 95;
```
中，值 95 被存储在 grades 数组的第 100 个元素中。

你可以通过改变用作数组下标的变量的值，轻松遍历数组中的元素。因此，for 循环
```
for ( i = 0; i < 100; ++i )
    sum += grades[i];
```
遍历 grades 数组的前 100 个元素（元素 0–99），并将每个成绩的值加到 sum 中。当 for 循环结束时，变量 sum 包含 grades 数组前 100 个值的总和（假设在进入循环前 sum 已设置为 0）。

### 定义

与其他类型的变量一样，在使用数组之前必须声明数组。声明数组涉及声明数组中将包含的元素类型，例如 int、float 或对象，以及数组中将存储的最大元素数量。

```
Fraction *fractions [100];
```

定义 fractions 为包含 100 个分数的数组。你可以使用下标 0–99 对此数组进行有效引用。

### 表达式

```
fractions[2] = [fractions[0] add: fractions[1]];
```

调用 Fraction 的 add: 方法，将 fractions 数组中的前两个分数相加，并将结果存储在数组的第三个位置。

### 程序 13.1

程序 13.1 生成前 15 个斐波那契数的表格。尝试预测其输出。表格中每个数字之间存在什么关系？

```
// Program to generate the first 15 Fibonacci numbers
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int Fibonacci [15], i;

    Fibonacci[0] = 0; /* by definition */
    Fibonacci[1] = 1; /* ditto */

    for ( i = 2; i < 15; ++i )
        Fibonacci[i] = Fibonacci[i-2] + Fibonacci[i-1];

    for ( i = 0; i < 15; ++i )
        NSLog (@"%i", Fibonacci[i]);

    [pool drain];

    return 0;
}
```

### 程序 13.1 输出

```
0
1
1
2
3
5
8
13
21
34
55
89
144
233
377
```

我们称之为 $F_0$ 和 $F_1$ 的前两个斐波那契数分别定义为 0 和 1。因此，每个后续斐波那契数 $F_i$ 定义为前两个斐波那契数 $F_{i-2}$ 和 $F_{i-1}$ 的和。所以 $F_2$ 是通过将 $F_0$ 和 $F_1$ 的值相加来计算的。在前面的程序中，这直接对应于通过将 `Fibonacci [0]` 和 `Fibonacci [1]` 的值相加来计算 `Fibonacci [2]`。此计算在 `for` 循环内执行，该循环计算 $F_2-F_{14}$ 的值（或等效地，`Fibonacci [2]` 到 `Fibonacci [14]`）。

### 初始化数组元素

正如你可以在声明变量时为其赋予初始值一样，你可以为数组元素赋予初始值。只需从第一个元素开始列出数组的初始值即可。列表中的值用逗号分隔，整个列表用一对花括号括起来。

```
int integers[5] = { 0, 1, 2, 3, 4 };
```

将 `integers[0]` 的值设置为 0，`integers[1]` 设置为 1，`integers[2]` 设置为 2，依此类推。

字符数组的初始化方式类似；因此，语句
```
char letters[5] = { 'a', 'b', 'c', 'd', 'e' };
```
定义字符数组 `letters`，并将五个元素分别初始化为字符 'a'、'b'、'c'、'd' 和 'e'。

你不必完全初始化整个数组。如果指定的初始值较少，则只初始化相同数量的元素；数组中剩余的值设置为零。因此，声明
```
float sample_data[500] = { 100.0, 300.0, 500.0 };
```
将 sample_data 的前三个值初始化为 100.0、300.0 和 500.0，并将剩余 497 个元素设置为 0。

通过将元素编号括在一对方括号中，你可以按任意顺序初始化特定的数组元素。例如，
```
int x = 1233;
int a[] = { [9] = x + 1, [2] = 3, [1] = 2, [0] = 1 };
```
定义一个名为 a 的 10 元素数组（基于数组中的最高索引），并将最后一个元素初始化为 x + 1 的值（1234）。此外，它将前三个元素分别初始化为 1、2 和 3。

### 字符数组

程序 13.2 说明了如何使用字符数组。然而，有一点值得讨论。你能发现吗？

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    char word[] = { 'H', 'e', 'l', 'l', 'o', '!', '\0' };
    int i;

    for ( i = 0; i < 6; ++i )
        NSLog (@"%c", word[i]);

    [pool drain];

    return 0;
}
```

### 程序 13.2 输出

```
H
e
l
l
o
!
```

前面程序中最显著的一点是字符数组 word 的声明。数组未提及元素数量。Objective-C 语言允许你在不指定元素数量的情况下定义数组。在这种情况下，数组的大小根据初始化元素的数量自动确定。因为程序 13.2 为数组 word 列出了六个初始值，Objective-C 语言隐式地将数组维度设置为六个元素。

只要在定义数组时初始化数组中的每个元素，这种方法就很好。如果不是这种情况，你必须显式地指定数组维度。

如果在字符数组末尾放置一个终止空字符 ('\0')，你就创建了通常所说的字符串。如果你用下面这行代码替换程序 13.2 中 word 的初始化
```
char word[] = { 'w', 'o', 'r', 'd', '\0', '!', '\0' };
```
你可以随后用单个 NSLog 调用显示字符串，如下所示：
```
NSLog (@"%s", word);
```

这样做之所以有效，是因为 %s 格式字符告诉 NSLog 继续显示字符，直到遇到终止空字符。这就是你放在 word 数组末尾的字符。

### 多维数组

迄今为止你所见到的数组类型都是线性数组——也就是说，它们都只处理单个维度。该语言允许你定义任意维度的数组。本节将介绍二维数组。

二维数组最自然的应用之一出现在矩阵的情况下。考虑这里显示的 4x5 矩阵：

| 10 | 5 | -3 | 17 | 82 |
| --- | --- | --- | --- | --- |
| 9 | 0 | 0 | 8 | -7 |
| 32 | 20 | 1 | 0 | 14 |
| 0 | 0 | 8 | 7 | 6 |

在数学中，矩阵的元素通常使用双下标来引用。如果前面的矩阵称为 M，则记法 Mij 指的是第 i 行第 j 列的元素，其中 i 从 1 到 4，j 从 1 到 5。记法 M3,2 指的是值 20，它位于矩阵的第三行第二列。类似地，M4,5 指的是第四行第五列包含的元素（值 6）。

在 Objective-C 中，引用二维数组元素时使用类似的记法。但是，因为 Objective-C 喜欢从 0 开始编号事物，矩阵的第一行实际上是第 0 行，第一列是第 0 列。前面的矩阵将具有如下图所示的行和列标识：



| 行 (i) | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 0 | 10 | 5 | -3 | 17 | 82 |
| 1 | 9 | 0 | 0 | 8 | -7 |
| 2 | 32 | 20 | 1 | 0 | 14 |
| 3 | 0 | 0 | 8 | 7 | 6 |

而在数学中使用的记号是 M<sub>i,j</sub>，在 Objective-C 中等效的记号如下：

```
M[i][j]
```

请记住，第一个索引号指的是行号，而第二个索引号引用列。因此，语句

```
sum = M[0][2] + M[2][4];
```

将行 0、列 2 中包含的值（即 -3）与行 2、列 4 中包含的值（即 14）相加，并将结果 11 赋给变量 sum。

二维数组的声明方式与一维数组相同；因此，

```
int M[4][5];
```

声明数组 M 为一个由 4 行和 5 列组成的二维数组，总共 20 个元素。数组中的每个位置都定义为包含一个整数值。

二维数组的初始化方式与其一维数组对应物类似。在列出用于初始化的元素时，值按行列出。花括号对用于将一行的初始化器列表与下一行分隔开。因此，要定义并初始化数组 M 为前表中列出的元素，可以使用如下语句：

```
int M[4][5] = {
    { 10, 5, -3, 17, 82 },
    { 9, 0, 0, 8, -7 },
    { 32, 20, 1, 0, 14 },
    { 0, 0, 8, 7, 6 }
};
```

请特别注意前一条语句的语法。请注意，除了最后一行外，每个结束一行的花括号后都需要逗号。内部花括号对的使用实际上是可选的。如果未提供这些，初始化将按行进行。因此，前一条语句也可以写成如下形式：

```
int M[4][5] = { 10, 5, -3, 17, 82, 9, 0, 0, 8, -7, 32,
                    20, 1, 0, 14, 0, 0, 8, 7, 6 };
```

与一维数组一样，不需要初始化整个数组。如下语句仅将矩阵每一行的前三个元素初始化为指定值：

```
int M[4][5] = {
    { 10, 5, -3 },
    { 9, 0, 0 },
    { 32, 20, 1 },
    { 0, 0, 8 }
};
```

其余值设置为 0。请注意，在这种情况下，需要内部花括号对来强制执行正确的初始化。如果没有它们，则会改为初始化前两行和第三行的前两个元素。（请自行验证情况是否如此。）

### 函数

NSLog 例程是迄今为止你在每个程序中都使用过的一个函数示例。事实上，每个程序也都使用过一个名为 main 的函数。让我们回到你编写的第一个程序（程序 2.1），它在终端上显示了短语“编程很有趣。”。

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"Programming is fun.");
    [pool drain];

    return 0;
}
```

这个名为 printMessage 的函数产生相同的输出：

```
void printMessage (void)
{
    NSLog (@"Programming is fun.");
}
```

printMessage 与程序 2.1 中的函数 main 唯一的区别在于第一行：函数定义的第一行告诉编译器关于函数的四件事：

- 谁可以调用它
- 它返回的值的类型
- 它的名称
- 它接受的参数的数量和类型

printMessage 函数定义的第一行告诉编译器 printMessage 是函数的名称，并且它不返回任何类型（第一次使用关键字 void）。与方法不同，你不将函数的返回类型放在一组括号内。事实上，如果你这样做，会得到编译器错误。

在告诉编译器 printMessage 不返回值之后，第二次使用关键字 void 表示它不接受参数。

请记住，main 是 Objective-C 系统中一个特别认可的名称，它始终指示程序开始执行的位置。必须始终有一个 main。因此，你可以向前面的代码添加一个 main 函数，从而得到一个完整的程序，如程序 13.3 所示。

### 程序 13.3

```
#import <Foundation/Foundation.h>

void printMessage (void)
{
    NSLog (@"Programming is fun.");
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    printMessage ();
    [pool drain];

    return 0;
}
```

### 程序 13.3.4 输出

编程很有趣。

程序 13.3 包含两个函数：printMessage 和 main。如前所述，调用函数的概念并不新鲜。因为 printMessage 不接受参数，所以你只需列出其名称，后跟一对打开和关闭的括号来调用它。

### 参数和局部变量

在第 5 章“程序循环”中，你开发了用于计算三角数的程序。在这里，你定义一个函数来生成三角数，并恰当地将其命名为 calculateTriangularNumber。作为函数的参数，你指定要计算哪个三角数。然后函数计算所需的数字并显示结果。程序 13.4 显示了完成该任务的函数和一个用于尝试的 main 例程。

## 264 第 13 章 底层 C 语言特性

### 程序 13.4

```
#import <Foundation/Foundation.h>

// Function to calculate the nth triangular number

void calculateTriangularNumber (int n)
{
    int i, triangularNumber = 0;

    for ( i = 1; i <= n; ++i )
        triangularNumber += i;

    NSLog (@"Triangular number %i is %i", n, triangularNumber);
}

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    calculateTriangularNumber (10);
    calculateTriangularNumber (20);
    calculateTriangularNumber (30);
    calculateTriangularNumber (50);

    [pool drain];

    return 0;
}
```

### 程序 13.4 输出

```
Triangular number 10 is 55
Triangular number 20 is 210
Triangular number 30 is 1275
Triangular number 50 is 1275
```

calculateTriangularNumber 函数的第一行如下：

```
void calculateTriangularNumber (int n)
```

它告诉编译器 calculateTriangularNumber 是一个不返回值的函数（关键字 void），并且它接受一个名为 n 的参数，该参数是 int 类型。请再次注意，你不能将参数类型放在括号内，就像你编写方法时习惯做的那样。

左花括号表示函数定义的开始。因为你想计算第 n 个三角数，所以必须设置一个变量来存储计算过程中的三角数值。你还需要一个变量作为循环索引。变量 triangularNumber 和 i 为此目的而定义，并声明为 int 类型。你以与以前程序中在 main 例程内定义和初始化变量相同的方式定义和初始化这些变量。

函数中的局部变量的行为与方法中的相同：如果在函数内给变量赋予初始值，那么每次调用函数时，该初始值都会分配给变量。

在函数内定义的变量（如同在方法中）被称为自动局部变量，因为它们在每次调用函数时会自动“创建”，并且它们的值局限于函数内部。

静态局部变量使用关键字 static 声明，在函数调用之间保留其值，并且默认初始值为 0。

局部变量的值只能由定义该变量的函数访问。其值不能直接从函数外部访问。

回到我们的程序示例，在定义局部变量后，函数计算三角数并在终端上显示结果。然后右花括号定义函数的结束。

在 main 例程中，值 10 作为参数传递给第一次对 calculateTriangularNumber 的调用。然后执行直接转移到函数，其中值 10 成为函数内形式参数 n 的值。然后函数计算第 10 个三角数的值并显示结果。

下次调用 calculateTriangularNumber 时，传递参数 20。如前所述，在类似的过程中，此值成为函数内 n 的值。然后函数计算第 20 个三角数的值并显示答案。

### 返回函数结果

与方法一样，函数可以返回一个值。使用 return 语句返回的值的类型必须与为函数声明的返回类型一致。以如下形式开始的函数声明

```
float kmh_to_mph (float km_speed)
```

开始定义一个名为 kmh_to_mph 的函数，它接受一个名为 km_speed 的 float 参数并返回一个浮点值。同样，

```
int gcd (int u, int v)
```

定义了一个名为 gcd 的函数，带有整数参数 u 和 v 并返回一个整数值。

让我们以函数形式重写程序 5.7 中使用的最大公约数算法。传递给函数的两个参数是你想要计算其最大公约数（gcd）的两个数字（参见程序 13.5）。

### 程序 13.5

```
#import <Foundation/Foundation.h>

// This function finds the greatest common divisor of two
// nonnegative integer values and returns the result
```





## 第 13 章 底层 C 语言特性

```
int gcd (int u, int v)
{
    int temp;

    while ( v != 0 )
    {
        temp = u % v;
        u = v;
        v = temp;
    }

    return u;
}
```

```
main ()
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int result;

    result = gcd (150, 35);
    NSLog (@"The gcd of 150 and 35 is %i", result);

    result = gcd (1026, 405);
    NSLog (@"The gcd of 1026 and 405 is %i", result);

    NSLog (@"The gcd of 83 and 240 is %i", gcd (83, 240));
    [pool drain];
    return 0;
}
```

## 程序13.5 输出

150和35的最大公约数是5
1026和405的最大公约数是27
83和240的最大公约数是1

函数gcd定义为接受两个整数参数。该函数通过其形式参数名u和v来引用这些参数。在将变量temp声明为int类型后，程序在终端上显示参数u和v的值，以及一条适当的消息。然后该函数计算并返回两个整数的最大公约数。

语句
result = gcd (150, 35);
表示使用参数150和35调用函数gcd，并将该函数返回的值存储在变量result中。

如果省略了函数的返回类型声明，编译器假设该函数将返回一个整数——如果它返回值的话。许多程序员利用这一事实，省略返回整数的函数的返回类型声明。然而，这是一种你应该避免的不良编程习惯。编译器会警告你返回类型默认为int，这表明你做错了什么！

函数的默认返回类型与方法不同。请回顾，如果未为方法指定返回类型，编译器假设它返回类型id的值。同样，你应该始终为方法声明返回类型，而不是依赖这一事实。

### 声明返回类型和参数类型

我们之前提到过，Objective-C编译器默认假设函数返回int类型的值。更具体地说，每当对函数进行调用时，编译器都假设该函数返回int类型的值，除非发生以下任一情况：

- 在遇到函数调用之前，函数已在程序中定义。
- 在遇到函数调用之前，已声明了函数返回的值。为函数声明返回类型和参数类型称为原型声明。

函数声明不仅用于声明函数的返回类型，还用于告诉编译器函数接受多少个参数以及它们的类型是什么。这类似于在定义新类时在@interface部分中声明方法。

要将absoluteValue声明为返回float类型值且接受单个参数（同样为float类型）的函数，可以使用以下原型声明：

```
float absoluteValue (float);
```

如你所见，你只需在括号内指定参数类型，而不需要指定其名称。如果需要，可以在类型后可选地指定一个“虚拟”名称：

```
float absoluteValue (float x);
```

这个名称不必与函数定义中使用的名称相同——编译器无论如何都会忽略它。

编写原型声明的一种万无一失的方法是简单地复制函数实际定义的第一行。记得在末尾加上分号。

如果函数接受可变数量的参数（如NSLog和scanf的情况），则必须通知编译器。声明

```
void NSLog (NSString format, ...);
```

告诉编译器NSLog以NSString对象作为其第一个参数，后面跟着任意数量的其他参数（使用...）。NSLog在特殊文件`Foundation/Foundation.h`中声明，这就是为什么你一直在每个程序开头放置以下行：

```
#import <Foundation/Foundation.h>
```

如果没有这一行，编译器可能假设`NSLog`接受固定数量的参数，这可能导致生成错误的代码。

只有在函数调用之前放置了函数的定义或声明了函数及其参数类型时，编译器在调用函数时才会自动将你的数值参数转换为相应的类型。

关于函数，请参考以下提示和建议：

- 默认情况下，编译器假设函数返回int。
- 定义返回int的函数时，应将其定义为int。
- 定义不返回值的函数时，应将其定义为void。
- 只有在先前定义或声明了函数时，编译器才会将你的参数转换为函数期望的类型。

为保险起见，声明程序中的所有函数，即使它们在被调用之前已定义。（你以后可能决定将它们移动到文件的其他位置，甚至移动到另一个文件。）一个好的策略是将函数声明放在头文件中，然后将该文件导入到你的模块中。

函数默认是外部的。也就是说，函数的默认作用域是它可以被任何与该函数链接的文件中包含的任何函数或方法调用。你可以通过将函数设为static来限制其作用域。你可以通过在函数声明前放置关键字static来实现，如下所示：

```
static int gcd (int u, int v)
{
    ...
}
```

静态函数只能由出现在包含函数定义的同一文件中的其他函数或方法调用。

### 函数、方法和数组

要将单个数组元素传递给函数或方法，请以通常方式将数组元素指定为参数。因此，如果你有一个用于计算平方根的squareRoot函数，并想要获取averages[i]的平方根并将结果赋给名为sq_root_result的变量，那么如下语句即可工作：

```
sq_root_result = squareRoot (averages[i]);
```

* 从技术上讲，它定义在文件NSObjCRuntime.h中，该文件从Foundation.h内部导入。

### 函数

将整个数组传递给函数或方法是完全不同的事情。要传递数组，你只需在函数或方法调用中列出数组名，不带任何下标。例如，如果假设grade_scores已被声明为包含100个元素的数组，则表达式minimum (grade_scores)将数组grade_scores中的全部100个元素传递给名为minimum的函数。自然，minimum函数必须期望将整个数组作为参数传递，并必须做出相应的形式参数声明。

此函数查找包含指定数量元素的数组中的最小整数值：

```
// Function to find the minimum in an array
int minimum (int values[], int numElements)
{
    int    minValue, i;

    minValue = values[0];

    for ( i = 1;  i < numElements;  ++i )
        if ( values[i] < minValue )
            minValue = values[i];

    return (minValue);
}
```

函数minimum定义为接受两个参数：首先是你想要查找其最小值的数组，其次是数组中的元素个数。函数头中紧跟在values后面的方括号告知Objective-C编译器values是一个整数数组。编译器不关心它的大小。

形式参数numElements充当for语句中的上限。因此，for语句遍历数组，从values[1]到数组的最后一个元素，即values[numElements - 1]。

如果函数或方法更改了数组元素的值，则该更改会作用于传递给函数或方法的原始数组。即使在函数或方法执行完成后，此更改仍然有效。

数组与简单变量或数组元素（函数或方法无法更改其值）表现不同的原因，值得稍作解释。我们指出，当调用函数或方法时，作为参数传递的值会被复制到相应的形式参数中。这一说法仍然有效。然而，在处理数组时，数组的全部内容不会被复制到形式参数数组中。相反，会传递一个指针，指示数组在计算机内存中的位置。因此，对形式参数数组所做的任何更改实际上都是对


原始数组，而非数组的副本。因此，当函数或方法返回时，这些更改仍然有效。

### 多维数组

你可以像传递普通变量或一维数组元素一样，将多维数组元素传递给函数或方法。该语句

```
result = squareRoot (matrix[j][j]);
```

调用 squareRoot 函数，将 matrix[j][j] 中包含的值作为参数传递。

你可以像处理一维数组一样，将整个多维数组作为参数传递：只需列出数组名即可。例如，如果矩阵 measuredValues 被声明为整数的二维数组，你可以使用 Objective-C 语句

```
scalarMultiply (measuredValues, constant);
```

以调用一个函数，该函数将矩阵中的每个元素乘以 constant 的值。当然，这意味着函数本身可以更改 measuredValues 数组中包含的值。关于一维数组的此主题讨论同样适用于此：在函数内部对形式参数数组的任何元素进行赋值，都会对传递给函数的数组进行永久更改。

我们提到，在将一维数组声明为形式参数时，不需要数组的实际维度。你只需使用一对空括号来告知 Objective-C 编译器该参数是一个数组。但这并不完全适用于多维数组。对于二维数组，你可以省略数组中的行数，但声明必须包含数组中的列数。以下声明

```
int arrayValues[100][50]
```

和

```
int arrayValues[50][50]
```

都是名为 arrayValues 的形式参数数组的有效声明，该数组包含 100 行 50 列。然而，以下声明

```
int arrayValues[100][]
```

和

```
int arrayValues[][]
```

无效，因为你必须指定数组中的列数。

### 结构体

Objective-C 语言除了数组之外，还提供了另一种用于分组元素的工具。你也可以使用结构体，它们构成了本节讨论的基础。

假设你想在程序中存储一个日期——例如 7/18/09——也许用于程序输出的标题，甚至用于计算目的。存储日期的自然方法是将月份赋给名为 month 的整数变量，将日期赋给名为 day 的整数变量，将年份赋给名为 year 的整数变量。因此，以下语句

```
int month = 7, day = 18, year = 2009;
```

运作良好。这是一种完全可接受的方法。但是，如果你的程序还需要存储多个日期呢？最好能以某种方式将这些三个变量的集合分组。

你可以在 Objective-C 语言中定义一个名为 date 的结构体，它由表示月份、日期和年份的三个组件组成。此类定义的语法相当简单：

```
struct date
{
   int month;
   int day;
   int year;
};
```

刚刚定义的 date 结构体包含三个整数成员，分别名为 month、day 和 year。本质上，date 的定义在语言中定义了一种新类型，因此可以随后声明变量为 struct date 类型，如下面的定义所示：

```
struct date today;
```

你也可以通过单独的定义定义一个名为 purchaseDate 的相同类型的变量：

```
struct date purchaseDate;
```

或者你可以简单地将两个定义放在同一行：

```
struct date today, purchaseDate;
```

与 int、float 或 char 类型的变量不同，处理结构体变量时需要特殊语法。访问结构体的成员时，需要指定变量名，后跟一个句点（称为点运算符），然后是成员名。例如，要将变量 today 中 day 的值设置为 21，你可以这样写：

```
today.day = 21;
```

请注意，变量名、句点和成员名之间不允许有空格。

等等！这不是我们用来调用对象属性的同一个运算符吗？回想一下，我们可以写这样的语句

```
myRect.width = 12;
```

以调用 Rectangle 对象的设置方法（名为 setWidth:），并将参数值 12 传递给它。这里不会产生混淆。编译器会确定点运算符左侧是结构体还是对象，并妥善处理情况。

回到 struct date 示例，要将 today 中的 year 设置为 2010，可以使用此表达式：

```
today.year = 2010;
```

最后，要测试 month 的值是否等于 12，可以使用如下语句：

```
if ( today.month == 12 )
    next_month = 1;
```

程序 13.6 将前面的讨论整合到一个实际程序中。

## 程序 13.6

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    struct date
    {
        int month;
        int day;
        int year;
    };

    struct date today;

    today.month = 9;
    today.day = 25;
    today.year = 2009;

    NSLog (@"Today's date is %i/%i/%.2i.", today.month,
           today.day, today.year % 100);

    [pool drain];
    return 0;
}
```

## 程序 13.6 输出

今天的日期是 9/25/09。

main 内的第一条语句定义名为 date 的结构体包含三个整数成员，分别名为 month、day 和 year。第二条语句将变量 today 声明为 struct date 类型。因此，第一条语句只是定义日期结构体在 Objective-C 编译器中的样子，不会在计算机内部保留存储空间。第二条语句声明一个 struct date 类型的变量，因此会为存储结构体变量 today 的三个整数成员保留内存。

赋值后，适当的 NSLog 调用会显示结构体中包含的值。today.year 除以 100 的余数在传递给 NSLog 函数之前计算，以便仅显示年份的两位数字。NSLog 调用中的 %.2f 格式字符指定至少显示两个字符，从而强制显示年份的前导零。

在表达式求值方面，结构体成员遵循与 Objective-C 语言中普通变量相同的规则。整数结构体成员除以另一个整数时，按整数除法执行，如下所示：

```
century = today.year / 100 + 1;
```

假设你想编写一个简单程序，接受用户输入的今天日期，并向用户显示明天的日期。乍一看，这似乎是一个完全简单的任务。你可以要求用户输入今天的日期，然后通过一系列语句计算明天的日期，如下所示：

```
tomorrow.month = today.month;
tomorrow.day = today.day + 1;
tomorrow.year = today.year;
```

当然，上述语句对大多数日期都能正常工作，但以下两种情况无法正确处理：

- 如果今天的日期是月末
- 如果今天的日期是年末（即今天的日期是 12 月 31 日）

判断今天的日期是否是月末的一个简单方法是建立一个整数数组，对应每个月的天数。然后在数组中查找特定月份，即可得到该月的天数（参见程序 13.7）。

## 程序 13.7

## 第 274 页 第 13 章 底层 C 语言特性

```
// Program to determine tomorrow's date
#import <Foundation/Foundation.h>

struct date
{
    int month;
    int day;
    int year;
};

// Function to calculate tomorrow's date
struct date dateUpdate (struct date today)
{
    struct date tomorrow;
    int numberOfDays (struct date d);

    if ( today.day != numberOfDays (today) )
    {
        tomorrow.day = today.day + 1;
        tomorrow.month = today.month;
        tomorrow.year = today.year;
    }
    else if ( today.month == 12 ) // end of year
    {
        tomorrow.day = 1;
        tomorrow.month = 1;
        tomorrow.year = today.year + 1;
    }
    else        // end of month
    {
        tomorrow.day = 1;
        tomorrow.month = today.month + 1;
        tomorrow.year = today.year;
    }

    return (tomorrow);
}

// Function to find the number of days in a month
int numberOfDays (struct date d)
{
    int answer;
    BOOL isLeapYear (struct date d);
    int daysPerMonth[12] =
    { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };

    if ( isLeapYear (d) == YES && d.month == 2 )
        answer = 29;
    else
        answer = daysPerMonth[d.month - 1];
}


```
return (answer);
}
```

```
// Function to determine if it's a leap year
BOOL isLeapYear (struct date d)
{
 if ( (d.year % 4 == 0 && d.year % 100 != 0) ||
 d.year % 400 == 0 )
 return YES;
 else
 return NO;
}
```

```
int main (int argc, char *argv[])
{
 NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
 struct date dateUpdate, today;
 struct date thisDay, nextDay;

 NSLog (@"Enter today's date (mm dd yyyy): ");
 scanf ("%i%i%i", &thisDay.month, &thisDay.day,
 &thisDay.year);

 nextDay = dateUpdate (thisDay);

 NSLog (@"Tomorrow's date is %i/%i/%.2i.",nextDay.month,
 nextDay.day, nextDay.year % 100);

 [pool drain];
 return 0;
}
```

## 程序 13.7 输出

请输入今天的日期 (mm dd yyyy):
2 28 2012
明天的日期是 2/29/12.

## 程序 13.7 输出 (重新运行)

请输入今天的日期 (mm dd yyyy):
10 2 2009
明天的日期是 10/3/09.

## 程序 13.7 输出 (重新运行)

请输入今天的日期 (mm dd yyyy):
12 31 2010
明天的日期是 1/1/10.

尽管你在本程序中未使用任何类，但仍导入了 foundation.h 文件，因为你想使用 BOOL 类型以及定义 YES 和 NO。它们在该文件中定义。

请注意，日期结构的定义首先出现，且位于任何函数之外。这是因为结构定义的行为很像变量：如果在某个特定函数内定义结构，则只有该函数知道其存在。这是局部结构定义。如果在任何函数之外定义结构，则该定义是全局的。全局结构定义使得程序中随后定义的任何变量（无论在函数内部还是外部）都可以声明为该结构类型。多个文件共享的结构定义通常集中在头文件中，然后导入到想要使用该结构的文件中。

在 main 例程中，声明

```
struct date dateUpdate (struct date today);
```

告诉编译器，dateUpdate 函数以日期结构作为参数，并且也返回一个日期结构。在这里你不需要该声明，因为编译器之前已经在文件中见过实际的函数定义。不过，这仍然是良好的编程习惯。例如，如果你随后将函数定义和 main 分离到不同的源文件中，该声明就是必需的。

与普通变量一样（但与数组不同），函数对结构参数中包含的值所做的任何更改都不会影响原始结构。它们只影响函数调用时创建的结构副本。

在将日期输入并存储在日期结构变量 thisDay 中后，dateUpdate 函数的调用方式如下：

```
nextDay = dateUpdate (thisDay);
```

该语句调用 dateUpdate，并将日期结构 thisDay 的值传递给它。在 dateUpdate 函数内部，原型声明

```
int numberOfDays (struct date d);
```

告知 Objective-C 编译器，numberOfDays 函数返回一个整数值，并接受一个类型为 struct date 的单个参数。

语句

```
if ( today.day == numberOfDays (today) )
```

指定将结构 today 作为参数传递给 numberOfDays 函数。在该函数内部，必须做适当的声明，以告知系统预期将结构作为参数，如下所示：

```
int numberOfDays (struct date d);
```

numberOfDays 函数首先确定是否为闰年以及月份是否为二月。前者是通过调用名为 isLeapYear 的另一个函数来判断的。

isLeapYear 函数足够简单；它只需测试作为参数传入的日期结构中包含的年份，如果是闰年则返回 YES，否则返回 NO。

请确保你理解程序 13.7 中函数调用的层次结构：main 函数调用 dateUpdate，dateUpdate 调用 numberOfDays，而 numberOfDays 本身又调用 isLeapYear 函数。

### 初始化结构

初始化结构与初始化数组类似——元素只需列在一对花括号内，并用逗号分隔每个元素。

要将日期结构变量 today 初始化为 2011 年 7 月 2 日，可以使用以下语句：

```
struct date today = { 7, 2, 2011 };
```

与数组初始化一样，列出的值可以少于结构包含的成员。因此，语句

```
struct date today = { 7 };
```

将 today.month 设置为 7，但不为 today.day 或 today.year 提供初始值。在这种情况下，它们的默认初始值是未定义的。

可以使用

```
.member = value
```

的表示法在初始化列表中以任意顺序指定特定成员进行初始化，例如

```
struct date today = { .month = 7, .day = 2, .year = 2011 };
```

和

```
struct date today = { .year = 2011 };
```

最后一条语句仅将结构中的年份设置为 2011。如你所知，其他两个成员是未定义的。

### 结构数组

使用结构数组非常简单。定义

```
struct date birthdays[15];
```

定义了包含 15 个 struct date 类型元素的 birthdays 数组。引用数组中特定的结构元素非常自然。要将 birthdays 数组中的第二个生日设置为 1996 年 2 月 22日，以下语句序列可行：

```
birthdays[1].month = 2;
birthdays[1].day = 22;
birthdays[1].year = 1996;
```

语句

```
n = numberOfDays (birthdays[0]);
```

将数组中的第一个日期发送到 numberOfDays 函数，以找出该日期指定的月份包含多少天。

### 结构中的结构

Objective-C 在定义结构方面提供了极大的灵活性。例如，你可以定义一个结构，其本身将其他结构作为一个或多个成员，或者定义包含数组的结构。

你已经看到如何将月、日和年逻辑上分组到名为 date 的结构中。假设你有一个名为 time 的类似结构，用于分组表示时间的小时、分钟和秒。在某些应用程序中，你可能需要同时逻辑分组日期和时间。例如，你可能需要设置一个事件列表，这些事件将在特定的日期和时间发生。

前面的讨论表明，你希望有一种方便的方法来关联日期和时间。你可以在 Objective-C 中通过定义一个新结构（也许称为 date_and_time）来实现这一点，该结构包含两个元素作为其成员：日期和时间：

```
struct date_and_time
{
    struct date sdate;
    struct time stime;
};
```

该结构的第一个成员类型为 struct date，名为 sdate；date_and_time 结构的第二个成员类型为 struct time，名为 stime。date_and_time 结构的定义要求编译器之前已定义日期结构和时间结构。

现在可以将变量定义为 struct date_and_time 类型：

```
struct date_and_time event;
```

要引用变量 event 的日期结构，语法相同：

```
event.sdate
```

因此，你可以用此日期作为参数调用 dateUpdate 函数，并通过以下语句将结果赋回同一位置：

```
event.sdate = dateUpdate (event.sdate);
```

你可以对 date_and_time 结构中包含的时间结构做同样的操作：

```
event.stime = timeUpdate (event.stime);
```

要引用这些结构内部的特定成员，请在末尾添加一个句点后跟成员名：

```
event.sdate.month = 10;
```

该语句将 event 中包含的日期结构的月份设置为 10 月，而语句

```
++event.stime.seconds;
```

将时间结构中包含的秒数加 1。

你可以按预期方式初始化 event 变量：

```
struct date_and_time event =
    { { 12, 17, 1989 }, { 3, 30, 0 } };
```

这将 event 变量中的日期设置为 1989 年 12 月 17 日，并将时间设置为 3:30:00。

当然，你可以设置一个 date_and_time 结构数组，如以下声明所示：

```
struct date_and_time events[100];
```

events 数组声明为包含 100 个 struct date_and_time 类型的元素。数组中包含的第 4 个 date_and_time 按常规方式引用为 events[3]，而数组中的第 25 个时间可以按以下方式发送到 dateUpdate 函数：

```
events[24].sdate = dateUpdate (events[24].sdate);
```

要将数组中的第一个时间设置为中午，可以使用以下语句系列：

```
events[0].stime.hour = 12;
events[0].stime.minutes = 0;
events[0].stime.seconds = 0;
```





### 关于结构体的更多细节

应该提到，在定义结构体时你有一定的灵活性。首先，你可以在定义结构体的同时声明一个变量为特定的结构体类型。你只需在结构体定义的终止分号之前包含变量名即可。例如，下面的语句定义了结构体 date，并同时声明变量 todaysDate 和 purchaseDate 为该类型：

```
struct date
{
   int month;
   int day;
   int year;
} todaysDate, purchaseDate;
```

你也可以以常规方式为变量赋予初始值。因此，下面的语句定义了结构体 date 和变量 todaysDate，并赋予如所示的初始值：

```
struct date
{
   int month;
   int day;
   int year;
} todaysDate = { 9, 25, 2010 };
```

如果在定义结构体时就定义了特定结构体类型的所有变量，你可以省略结构体名称。因此，下面的语句定义了一个名为 dates、包含 100 个元素的数组：

```
struct
{
   int month;
   int day;
   int year;
} dates[100];
```

每个元素都是一个包含三个整数成员的结构体：month、day 和 year。由于每个结构体都没有为结构体提供名称，因此之后声明相同类型变量的唯一方法是显式地再次定义该结构体。

### 位段

Objective-C 中有两种方法可以将信息打包在一起。一种方法是简单地将数据表示在一个整数内，然后使用第 4 章“数据类型与表达式”中描述的位运算符来访问整数所需的位。

另一种方法是使用 Objective-C 中称为位段的构造来定义包含打包信息的结构体。这种方法在结构体定义中使用特殊语法，使你能够定义一个位字段并为该字段指定名称。

要定义位段赋值，例如，你可以定义一个名为 packedStruct 的结构体，如下所示：

```
struct packedStruct
{
    unsigned int f1:1;
    unsigned int f2:1;
    unsigned int f3:1;
    unsigned int f4:4;
    unsigned int index:9;
};
```

结构体 packedStruct 被定义为包含五个成员。第一个成员名为 f1，是一个 unsigned int。紧跟在成员名称后面的 :1 指定该成员将存储在 1 位中。标志 f2 和 f3 同样被定义为 1 位长。该成员被定义为占用 4 位，而成员 index 被定义为 9 位长。

编译器会自动将前面的位段定义打包在一起。这种方法的好处是，定义为 packedStruct 类型的变量的字段现在可以以与普通结构体成员相同的便捷方式引用。因此，如果你按如下方式声明了一个名为 packedData 的变量

```
struct packedStruct packedData;
```

你可以使用这个简单的语句轻松地将 packedData 的 type 字段设置为 7：

```
packedData.type = 7;
```

你也可以使用类似的语句将此字段设置为 n 的值：

```
packedData.type = n;
```

在这种情况下，你不必担心 n 的值是否太大而无法放入 type 字段；只有 n 的低 4 位会被赋值给 packedData.type。

从位段中提取值也会自动处理，因此语句

```
n = packedData.type;
```

从 packedData 中提取 type 字段（根据需要自动将其移动到低位）并将其赋值给 n。

你可以在普通表达式中使用位段，并自动将其转换为整数。因此，语句

```
i = packedData.index / 5 + 1;
```

完全有效，以下语句也是如此：

```
if ( packedData.f2 )
```

...

这用于测试标志 f2 是开启还是关闭。关于位段值得注意的一点是，没有保证字段在内部是从左到右还是从右到左分配。因此，如果位段从右到左分配，f1 将位于低位位置；f2 位于 f1 左侧紧邻的位位置，以此类推。除非你处理的是由不同程序或不同机器创建的数据，否则这不应构成问题。

你也可以在包含位段的结构体中创建普通数据类型。因此，如果你想定义一个包含 int、char 和两个 1 位标志的结构体，以下定义是有效的：

```
struct table_entry
{
    int    count;
    char   c;
    unsigned int f1:1;
    unsigned int f2:1;
};
```

位段按其在结构体定义中出现的顺序打包到单元中，其中单元的大小由实现定义，很可能是一个字。Objective-C 编译器不会重新排列位段定义以尝试优化存储空间。

可以指定一个没有名称的位段，以跳过字内的位。

以下定义定义了一个名为 x_entry 的结构体，其中包含一个名为 count 的 4 位字段：

```
struct x_entry
{
    unsigned int type:4;
    unsigned int :3;
    unsigned int count:9;
};
```

未命名字段指定 type 与 count 字段之间隔离了 3 位。

关于字段说明的最后一点涉及长度为 0 的未命名字段的特殊情况。你可以使用它来强制结构体中下一个字段在单元边界的开头对齐。

### 不要忘记面向对象编程！

现在你知道如何定义结构体来存储日期，并且已经编写了各种例程来操作该日期结构体。但是面向对象编程呢？你难道不应该创建一个名为 Date 的类，然后开发方法来处理日期对象吗？那难道不是更好的方法吗？嗯，是的。希望当我们讨论在程序中存储日期时，这个想法已经进入了你的脑海。

当然，如果你在程序中需要处理大量日期，定义类和方法来处理日期是更好的方法。事实上，Foundation 框架有两个类，称为 NSDate 和 NSCalendarDate，专为此目的定义。我们将实现一个 Date 类来处理日期对象而不是结构体作为练习留给你。

### 指针

指针使你能够有效地表示复杂的数据结构，更改作为参数传递给函数和方法的值，并更简洁高效地处理数组。在本章末尾，我们还会让你了解它们对 Objective-C 语言中对象实现的重要性。

我们在第 8 章“继承”中介绍了指针的概念，当时我们讨论了 Point 和 Rectangle 类，并指出你可以对同一个对象拥有多个引用。

要理解指针的工作方式，你首先必须理解间接的概念。我们在日常生活中目睹了这一概念。例如，假设我需要为打印机购买新的墨粉盒。在我工作的公司，采购部门处理所有采购。因此，我会给采购部门的 Jim 打电话，请他为我订购新墨粉盒。Jim 然后会给当地供应商打电话订购墨粉盒。为了获得我的新墨粉盒，我会采取间接方法，因为我不会直接从供应商那里订购墨粉盒。

同样的间接概念也适用于 Objective-C 中指针的工作方式。指针提供了一种访问特定数据项值的间接方式。同样，就像有理由通过采购部门订购新墨粉盒（例如，我不需要知道墨粉盒是从哪家特定商店订购的），在 Objective-C 中有时使用指针也是有充分理由的。

废话不多说；是时候看看指针实际如何工作了。假设你按如下方式定义了一个名为 count 的变量：

```
int count = 10;
```

你可以定义另一个名为 intPtr 的变量，使用以下声明来间接访问 count 的值：

```
int *intPtr;
```

星号向 Objective-C 系统定义变量 intPtr 是指向 int 类型的指针。这意味着程序将使用 intPtr 来间接访问一个或多个整数变量的值。

你已经看到我们在之前程序的 scanf 调用中如何使用 & 运算符。这个一元运算符称为地址运算符，在 Objective-C 中创建指向变量的指针。因此，如果 x 是特定类型的变量，表达式 &x 就是指向该变量的指针。如果需要，你可以将表达式 &x 赋值给任何已声明为与 x 相同类型的指针的指针变量。

因此，使用 count 和 intPtr 的给定定义，你可以编写如下语句：

```
intPtr = &count;
```





## 284 第 13 章 底层 C 语言特性

to set up the indirect reference between intPtr and count. The address operator assigns to the variable intPtr not the value of count, but a pointer to the variable count. Figure 13.1 illustrates the link made between intPtr and count. The directed line illustrates the idea that intPtr does not directly contain the value of count, but contains a pointer to the variable count.

![](img/baa6a987bf81f56f303131b940ee64a8_294_0.png)

To reference the contents of count through the pointer variable intPtr, you use the indirection operator, which is the asterisk (*). If x were defined to be of type int, the statement

```
x = *intPtr;
```

would assign the value that is indirectly referenced through intPtr to the variable x. Because intPtr was previously set pointing to count, this statement would have the effect of assigning the value contained in the variable count—which is 10—to the variable x.

Program 13.8 incorporates the previous statements and illustrates the two fundamental pointer operators: the address operator (&) and the indirection operator (*).

### Program 13.8

```
// Program to illustrate pointers

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int count = 10, x;
    int *intPtr;

    intPtr = &count;
    x = *intPtr;

    NSLog (@"count = %i, x = %i", count, x);

    [pool drain];
    return 0;
}
```

### Program 13.8 Output

count = 10, x = 10

The variables count and x are declared to be integer variables in the normal fashion.
On the next line, the variable intPtr is declared to be of type “pointer to int.” Note that
the two lines of declarations could have been combined into a single line:

```
int count = 10, x, *intPtr;
```

Next, the address operator is applied to the variable count, which has the effect of creating a pointer to this variable, which the program then assigns to the variable intPtr.

Execution of the next statement in the program

```
x = *intPtr;
```

proceeds as follows: The indirection operator tells the Objective-C system to treat the variable intPtr as containing a pointer to another data item. This pointer is then used to access the desired data item, whose type is specified by the declaration of the pointer variable. Because you told the compiler when you declared the variable that intPtr points to integers, the compiler knows that the value referenced by the expression *intPtr is an integer. Also, because you set intPtr to point to the integer variable count in the previous program statement, this expression indirectly accesses the value of count.

Program 13.9 illustrates some interesting properties of pointer variables. This program uses a pointer to a character.

### Program 13.9

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    char c = 'Q';
    char *charPtr = &c;

    NSLog (@"%c %c", c, *charPtr);

    c = '/';
    NSLog (@"%c %c", c, *charPtr);

    *charPtr = '(';
    NSLog (@"%c %c", c, *charPtr);

    [pool drain];
    return 0;
}
```

### Program 13.9 Output

```
Q Q
/ /
( (
```

## Chapter 13 Underlying C Language Features

The character variable c is defined and initialized to the character 'Q'. In the next line of the program, the variable charPtr is defined to be of type "pointer to char," meaning that whatever value stored inside this variable should be treated as an indirect reference (pointer) to a character. Notice that you can assign an initial value to this variable in the normal fashion. The value you assign to charPtr in the program is a pointer to the variable c, which is obtained by applying the address operator to the variable c. (Note that this initialization would have generated a compiler error had c been defined after this statement because a variable must always be declared before its value can be referenced in an expression.)

The declaration of the variable charPtr and the assignment of its initial value could have been equivalently expressed in two separate statements, as follows

```
char *charPtr;
charPtr = &c;
```

(and not by the statements

```
char *charPtr;
*charPtr = &c;
```

as might be implied from the single line declaration).

Remember that the value of a pointer in Objective-C is meaningless until it is set to point to something.

The first NSLog call simply displays the contents of the variable c and the contents of the variable referenced by charPtr. Because you set charPtr to point to the variable c, the value displayed is the contents of c, as verified by the first line of the program's output. In the next line of the program, the character '/' is assigned to the character variable c.

Because charPtr still points to the variable c, displaying the value of *charPtr in the subsequent NSLog call correctly displays this new value of c at the terminal. This is an important concept. Unless the value of charPtr changes, the expression *charPtr always accesses the value of c. Thus, as the value of c changes, so does the value of *charPtr.

The previous discussion can help you understand how the program statement that appears next in the program works. We mentioned that unless charPtr were changed, the expression *charPtr would always reference the value of c. Therefore, in the expression

```
*charPtr = '(';
```

the left parenthesis character is being assigned to c. More formally, the character '(' is assigned to the variable that charPtr points to. You know that this variable is c because you placed a pointer to c in charPtr at the beginning of the program.

The previous concepts are the key to your understanding of pointer operation. Review them at this point if they still seem a bit unclear.

### Pointers and Structures

You have seen how to define a pointer to point to a basic data type such as an int or a char. But you can also define a pointer to point to a structure. Earlier in this chapter, you defined your date structure as follows:

```
struct date
{
    int month;
    int day;
    int year;
};
```

Just as you defined variables to be of type struct date, as in
struct date todaysDate;

you can define a variable to be a pointer to a struct date variable:

```
struct date *datePtr;
```

You can then use the variable datePtr, as just defined, in the expected fashion. For example, you can set it to point to todaysDate with the following assignment statement:

```
datePtr = &todaysDate;
```

After such an assignment, you can indirectly access any of the members of the date structure that datePtr points to in the following way:

```
(*datePtr).day = 21;
```

This statement sets the day of the date structure to by datePtr to 21. The parentheses are required because the structure member operator . has higher precedence than the indirection operator *.

To test the value of month stored in the date structure that datePtr points to, you can use a statement such as this:

```
if ( (*datePtr).month == 12 )
    ...
```

Pointers to structures are so often used that the language has a special operator. The structure pointer operator ->, which is the dash followed by the greater-than sign, permits expressions that would otherwise be written as

```
(*x).y
```

to be more clearly expressed as

```
x->y
```

So you can conveniently write the previous if statement as follows:

```
if ( datePtr->month == 12 )
    ...
```

We rewrite Program 13.6, the first program to illustrate structures, using the concept of structure pointers. Program 13.10 presents this program.

### Program 13.10

```
// Program to illustrate structure pointers
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    struct date
    {
        int month;
        int day;
        int year;
    };

    struct date today, *datePtr;

    datePtr = &today;

    datePtr->month = 9;
    datePtr->day = 25;
    datePtr->year = 2009;

    NSLog (@"Today's date is %i/%i/%.2i",
           datePtr->month, datePtr->day, datePtr->year % 100);

    [pool drain];

    return 0;
}
```

### Program 13.10 Output

Today's date is 9/25/09.

### Pointers, Methods, and Functions

You can pass a pointer as an argument to a method or function in the normal fashion, and you can have a function or method return a pointer as its result. When you think about it, that's what your alloc and init methods have been doing all along—returning pointers. We cover that in more detail at the end of this chapter.

Now consider Program 13.11.

### Program 13.11

```
// Pointers as arguments to functions
#import <Foundation/Foundation.h>

void exchange (int * pint1, int * pint2)



```c
{
    int temp;

    temp = *pint1;
    *pint1 = *pint2;
    *pint2 = temp;
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    void exchange (int *pint1, int *pint2);

    int i1 = -5, i2 = 66, *p1 = &i1, *p2 = &i2;

    NSLog (@"i1 = %i, i2 = %i", i1, i2);

    exchange (p1, p2);

    NSLog (@"i1 = %i, i2 = %i", i1, i2);

    exchange (&i1, &i2);

    NSLog (@"i1 = %i, i2 = %i", i1, i2);

    [pool drain];

    return 0;
}
```

## 程序 13.11 输出

```
i1 = -5, i2 = 66
i1 = 66, i2 = -5
i1 = -5, i2 = 66
```

exchange 函数的目的是交换其两个参数所指向的两个整数值。在进行交换时，局部整数变量 temp 用于保存其中一个整数值。其值被设置为 pint1 所指向的整数。然后，将 pint2 所指向的整数复制到 pint1 所指向的整数中，并将 temp 的值存储在 pint2 所指向的整数中，从而完成交换。

main 例程定义了值分别为 -5 和 66 的整数 i1 和 i2。然后定义两个整数指针 p1 和 p2，并分别使其指向 i1 和 i2。接下来，程序显示 i1 和 i2 的值，并调用 exchange 函数，将两个指针（p1 和 p2）作为参数传递。exchange 函数交换 p1 所指向的整数所包含的值与 p2 所指向的整数所包含的值。因为 p1 指向 i1，p2 指向 i2，所以该函数交换了 i1 和 i2 的值。第二次 NSLog 调用的输出验证了交换工作正常。

第二次调用 exchange 稍微有趣一些。这次，传递给函数的参数是通过对这两个变量应用地址运算符即时生成的指向 i1 和 i2 的指针。因为表达式 &i1 生成一个指向整数变量 i1 的指针，这与你的函数对第一个参数所期望的类型（指向整数的指针）一致。第二个参数也是如此。正如你从程序输出中所见，exchange 函数完成了它的工作，并将 i1 和 i2 的值切换回了它们的原始值。

详细研究程序 13.11。它通过一个小示例说明了在 Objective-C 中处理指针时的关键概念。

### 指针和数组

如果你有一个名为 values 的100个整数的数组，可以定义一个名为 valuesPtr 的指针，并使用以下语句访问该数组中包含的整数：

```c
int *valuesPtr;
```

当定义一个将用于指向数组元素的指针时，你不应将指针指定为“指向数组的指针”类型，而应将指针指定为指向数组中包含的元素类型。

如果你有一个名为 fractions 的分数对象数组，可以同样使用以下语句定义一个指针，用于指向 fractions 中的元素：

```c
Fraction *fractionsPtr;
```

请注意，这是定义 Fraction 对象所使用的相同声明。

要使 valuesPtr 指向 values 数组的第一个元素，只需编写以下内容：

```c
valuesPtr = values;
```

在这种情况下不使用地址运算符，因为 Objective-C 编译器将没有下标的数组名视为指向数组第一个元素的指针。因此，仅指定没有下标的 values 就会生成一个指向 values 第一个元素的指针。

生成指向 values 开头的指针的等效方法是将地址运算符应用于数组的第一个元素。因此，语句

```c
valuesPtr = &values[0];
```

的作用相同，即将指向 values 第一个元素的指针放入指针变量 valuesPtr 中。

要显示 fractionsPtr 指向的 fractions 数组中的 Fraction 对象，你会编写以下语句：

```c
[fractionsPtr print];
```

使用指针访问数组的真正威力在于当你想要遍历数组元素时。如果 `valuesPtr` 按前面所述定义，并指向 `values` 的第一个元素，你可以使用表达式

```c
*valuesPtr
```

以访问 `values` 数组的第一个整数——即 `values[0]`。要通过 `valuesPtr` 变量引用 `values[3]`，可以向 `valuesPtr` 加 3，然后应用间接运算符：

```c
*(valuesPtr + 3)
```

一般来说，你可以使用表达式

```c
*(valuesPtr + i)
```

以访问 `values[i]` 中包含的值。

因此，要将 `values[10]` 设置为 27，你会编写以下表达式：

```c
values[10] = 27;
```

或者，使用 `valuesPtr`，你会编写以下内容：

```c
*(valuesPtr + 10) = 27;
```

要使 `valuesPtr` 指向 `values` 数组的第二个元素，你将地址运算符应用于 `values[1]` 并将结果赋给 `valuesPtr`：

```c
valuesPtr = &values[1];
```

如果 `valuesPtr` 指向 `values[0]`，你可以通过简单地向 `valuesPtr` 的值加 1 来使其指向 `values[1]`：

```c
valuesPtr += 1;
```

这是 Objective-C 中一个完全有效的表达式，可用于任何数据类型的指针。

一般来说，如果 `a` 是类型 `x` 元素的数组，`px` 是“指向 `x` 的指针”类型，且 `i` 和 `n` 是整数常量或变量，则语句

```c
px = a;
```

将 `px` 设置为指向 `a` 的第一个元素，而表达式

```c
*(px + i)
```

随后引用 `a[i]` 中包含的值。此外，语句

```c
px += n;
```

将 `px` 设置为指向数组中再往后 `n` 个元素的位置，无论数组包含什么类型的元素。

假设 `fractionsPtr` 指向存储在分数数组中的一个分数。进一步假设你想将其添加到数组下一个元素中包含的分数

## 292 第13章 底层C语言特性

并将结果赋给 Fraction 对象 result。你可以通过编写以下内容来实现：

```c
result = [fractionsPtr add: fractionsPtr + 1];
```

递增和递减运算符（++ 和 --）在处理指针时特别方便。对指针应用递增运算符的效果与向指针加 1 相同，而对指针应用递减运算符的效果与从指针减 1 相同。因此，如果 textPtr 被声明为 char 指针，并设置为指向名为 text 的字符数组的开头，则语句

```c
++textPtr;
```

将使 textPtr 指向 text 中的下一个字符，即 text[1]。同样，语句

```c
--textPtr;
```

将使 textPtr 指向 text 中的前一个字符（当然，假设在执行此语句之前 textPtr 并未指向 text 的开头）。

在 Objective-C 中比较两个指针变量是完全有效的。在比较同一数组中的两个指针时，这特别有用。例如，你可以测试指针值 textPtr，看它是否指向包含100个元素的数组末尾之后，方法是将其与指向数组最后一个元素的指针进行比较。因此，表达式 valuesPtr >= values[99]

```c
valuesPtr >= values[99]
```

如果 valuesPtr 指向 values 数组最后一个元素之后，则该表达式为 TRUE（非零），否则为 FALSE（零）。根据我们之前的讨论，你可以用其等价表达式替换前面的表达式：

```c
valuesPtr > values + 99
```

这是可能的，因为没有下标的 values 是指向 values 数组开头的指针。（请记住，这与编写 &values[0] 相同。）

程序 13.12 说明了指向数组的指针。arraySum 函数计算整数数组中包含的元素之和。

## 程序 13.12

```c
// Function to sum the elements of an integer array

#import <Foundation/Foundation.h>

int arraySum (int array[], int n)
{
    int sum = 0, *ptr;
    int *arrayEnd = array + n;

    for ( ptr = array; ptr < arrayEnd; ++ptr )
        sum += *ptr;
}
```





```c
return (sum);
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int arraySum (int *array, int n);
    int values[10] = { 3, 7, -9, 3, 6, -1, 7, 9, 1, -5 };

    NSLog (@"The sum is %i", arraySum (values, 10));
    [pool drain];
    return 0;
}
```

## 程序 13.12 输出

和为 21

在 arraySum 函数中，定义了整型指针 arraySum，并将其指向数组最后一个元素之后的位置。随后设置一个 for 循环来遍历数组的元素；进入循环时，ptr 的值被设置为指向数组的开头。每次循环时，ptr 指向的数组元素会被加到 sum 中。for 循环接着递增 ptr 的值，使其指向数组中的下一个元素。当 ptr 指过数组末尾时，for 循环退出，并将 sum 的值返回给调用者。

### 它是数组，还是指针？

向函数传递数组时，只需指定数组名，就像之前调用 arraySum 函数时所做的那样。但本节也提到，要生成指向数组的指针，只需指定数组名。这意味着在调用 arraySum 函数时，指向数组 values 的指针被传递给了函数。情况正是如此，这也解释了为什么你可以在函数内部修改数组的元素。

但是，如果将指向数组的指针传递给函数，为什么函数内部的形参没有声明为指针呢？换句话说，在 arraySum 函数中对 array 的声明中，为什么不使用如下声明？

```
int *array;
```

难道函数内部对数组的所有引用都应该使用指针变量吗？

要回答这些问题，我们必须首先重申之前关于指针和数组的内容。我们提到，如果 valuesPtr 指向与名为 values 的数组中包含的元素相同类型的元素，那么表达式 *(valuesPtr + 1) 等价于表达式 values[1]，前提是 valuesPtr 已被设置为指向 values 的开头。由此可知，你也可以使用表达式 *(values + i) 来引用数组 values 的第 i 个元素——一般而言，如果 x 是任意类型的数组，表达式 x[i] 在 Objective-C 中始终可以等价地表示为 *(x + i)。由此可见，在 Objective-C 中指针和数组关系密切，这就是为什么你可以在 arraySum 函数中将 array 声明为“int 数组”类型，也可以声明为“指向 int 的指针”类型。上述程序中两种声明都可以正常工作——你可以试一下。如果你打算使用索引号来引用数组的元素，请将相应的形参声明为数组。这更准确地反映了函数对数组的使用。同样，如果你打算将参数用作指向数组的指针，请将其声明为指针类型。

### 指向字符串的指针

使用指向数组的指针最常见的应用之一是作为指向字符串的指针。这样做的原因是记号简洁且高效。为了展示使用指向字符串的指针有多简单，让我们编写一个名为 copyString 的函数，用于将一个字符串复制到另一个字符串中。如果你使用常规的数组索引方法来编写此函数，可能会像下面这样编写：

```
void copyString (char to[], char from[])
{
    int i;

    for ( i = 0; from[i] != '\0'; ++i )
        to[i] = from[i];

    to[i] = '\0';
}
```

for 循环在空字符被复制到 to 数组之前退出，因此解释了函数中最后一条语句的必要性。

如果你使用指针来编写 copyString，就不再需要索引变量 i 了。程序 13.13 展示了指针版本。

## 程序 13.13

```
#import <Foundation/Foundation.h>

void copyString (char *to, char *from)
{
    for ( ; *from != '\0'; ++from, ++to )
        *to = *from;

    *to = '\0';
}
```

```
int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    void copyString (char *to, char *from);
    char string1[] = "A string to be copied.";
    char string2[50];

    copyString (string2, string1);
    NSLog (@"%s", string2);

    copyString (string2, "So is this.");
    NSLog (@"%s", string2);

    [pool drain];
    return 0;
}
```

## 程序 13.13 输出

要复制的字符串。
这也是。

copyString 函数将两个形参 to 和 from 定义为字符指针，而不是字符数组，这与之前版本的 copyString 不同。这反映了函数对这两个变量的使用方式。

随后进入一个 for 循环（没有初始条件），用于将 from 指向的字符串复制到 to 指向的字符串中。每次循环时，from 和 to 指针各自递增 1。这使得 from 指针指向源字符串中下一个要复制的字符，并使 to 指针指向目标字符串中下一个字符要存储的位置。

当 from 指针指向空字符时，for 循环退出。随后函数将空字符放在目标字符串的末尾。

在 main 例程中，copyString 函数被调用了两次——第一次是将 string1 的内容复制到 string2，第二次是将常量字符串 "So is this." 的内容复制到 string2。

请注意程序中字符串 "A string to be copied." 和 "So is this." 的用法。
它们不是字符串对象，而是 C 风格的字符字符串，区别在于字符串前面没有 @ 字符。这两种类型不能互换。如果函数期望 char 数组作为参数，你可以传递 char 类型的数组或 C 风格的字符串字面量，但不能传递字符串对象。

### 常量字符串和指针

之前程序中调用 copyString (string2, "So is this.") 能够正常工作，这意味着当常量字符串作为参数传递给函数时，该字符串实际上是作为指针传递的。这不仅在此情况下成立，还可以概括为：在 Objective-C 中，只要使用常量字符串，就会生成一个指向该字符串的指针。

这一点现在听起来可能有点令人困惑，但如我们在第 4 章中简要提到过，这里提到的常量字符串称为 C 风格字符串。它们不是对象。如你所知，常量字符串对象是通过在字符串前加上 @ 符号创建的，例如 @"This is okay."。你不能互相替换。

因此，如果 textPtr 被声明为字符指针，如下所示：

```
char *textPtr;
```

那么语句

```
textPtr = "A character string.";
```

会将指向常量字符串 "A character string." 的指针赋给 textPtr。请注意在此处区分字符指针和字符数组，因为之前所示的这种赋值在字符数组中是无效的。例如，如果 text 被定义为 char 数组，如下所示：

```
char text[80];
```

你就不能写这样的语句：

```
text = "This is not valid.";
```

Objective-C 允许你对字符数组进行这种类型赋值的唯一情况是在初始化时。

```
char text[80] = "This is okay.";
```

以这种方式初始化 text 数组，并不会将指向字符串 "This is okay." 的指针存储在 text 中。相反，实际字符本身后面跟着一个终止空字符，存储在 text 数组的相应元素中。

如果 text 是字符指针，用语句

```
char *text = "This is okay.";
```

会将指向字符串 "This is okay." 的指针赋给它。

### 再谈自增和自减运算符

到目前为止，每当你使用自增或自减运算符时，它都是表达式中唯一出现的运算符。当你编写表达式 ++x 时，你


知道这会将变量 x 的值加 1。正如你刚才看到的，如果 x 是指向数组的指针，这会使 x 指向数组的下一个元素。

你可以在出现其他运算符的表达式中使用递增和递减运算符。在这种情况下，更精确地了解这些运算符的工作原理变得很重要。

每当你使用递增和递减运算符时，你总是将它们放在被递增或递减的变量之前。因此，要递增变量 i，你只需编写如下内容

```
++i;
```

你也可以将递增运算符放在变量之后，如下所示：

```
i++;
```

这两个表达式都是有效的，并且都达到相同的结果——递增 i 的值。在第一种情况中，++ 放在其操作数之前，递增操作更准确地被标识为前置递增。在第二种情况中，++ 放在其操作数之后，该操作被标识为后置递增。

同样的讨论也适用于递减运算符。因此，语句

```
--i;
```

从技术上讲执行 i 的前置递减，而语句

```
i--;
```

执行 i 的后置递减。两者都有相同的净结果，即从 i 的值中减去 1。

当递增和递减运算符用于更复杂的表达式时，这些运算符的前置和后置性质之间的区别就体现出来了。

假设你有两个整数，分别称为 i 和 j。如果你将 i 的值设置为 0 然后编写语句

```
j = ++i;
```

赋给 j 的值是 1——而不是 0，正如你可能期望的那样。在前置递增运算符的情况下，变量在其值用于表达式之前被递增。因此，在前面的表达式中，i 的值先从 0 递增到 1，然后其值被赋给 j，就好像编写了以下两个语句：

```
++i;
j = i;
```

如果你在语句中使用后置递增运算符

```
j = i++;
```

## 第 298 页 第 13 章 底层 C 语言特性

i 在其值被赋给 j 之后才被递增。因此，如果在执行前面的语句之前 i 为 0，则 0 会被赋给 j，然后 i 递增 1，就好像使用了以下语句：

```
j = i;
++i;
```

作为另一个示例，如果 i 等于 1，语句

```
x = a[--i];
```

其效果是将 a[0] 的值赋给 x，因为变量 i 在其值用于索引 a 之前被递减。语句

```
x = a[i--];
```

改用该语句会将 a[1] 的值赋给 x，因为 i 在其值用于索引 a 之后才被递减。

作为前置和后置递增及递减运算符之间区别的第三个示例，函数调用

```
NSLog (@"%i", ++i);
```

先递增 i，然后将其值发送到 NSLog 函数，而调用

```
NSLog (@"%i", i++);
```

在其值发送到函数之后递增 i。因此，如果 i 等于 100，第一个 NSLog 调用会在终端显示 101，而第二个 NSLog 调用会显示 100。无论哪种情况，语句执行后 i 的值都将等于 101。

在展示程序之前，作为本主题的最后一个示例，如果 textPtr 是字符指针，表达式

```
*(++textPtr)
```

先递增 textPtr，然后获取其指向的字符，而表达式

```
*(textPtr++)
```

在其值递增之前获取 textPtr 指向的字符。无论哪种情况，都不需要括号，因为 * 和 ++ 运算符具有相同的优先级，但从右到左结合。

让我们回到程序 13.13 中的 copyString 函数，并重写它以将递增运算符直接纳入赋值语句中。

因为 to 和 from 指针在 for 循环内部的赋值语句执行后每次都会被递增，所以它们应作为后置递增操作纳入赋值语句中。程序 13.13 的修订版 for 循环则变成如下：

```
for ( ; *from != '\0' )
    *to++ = *from++;
```

循环内部赋值语句的执行过程如下。将检索 from 指向的字符，然后 from 递增以指向源字符串中的下一个字符。被引用的字符将存储在 to 指向的位置，然后 to 递增以指向目标字符串中的下一个位置。

前面的 for 语句似乎不太值得，因为它没有初始化表达式和循环表达式。事实上，当以 while 循环的形式表达时，逻辑会更好。程序 13.14 就是这样做的，它展示了 copyString 函数的新版本。while 循环利用了空字符等于值 0 的事实，这是经验丰富的 Objective-C 程序员常用的做法。

## 程序 13.14

```
// Function to copy one string to another
// pointer version 2
//

#import <Foundation/Foundation.h>

void copyString (char *to, char *from)
{
    while ( *from )
        *to++ = *from++;

    *to = '\0';
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    void copyString (char *to, char *from);

    char string1[] = "A string to be copied.";
    char string2[50];

    copyString (string2, string1);
    NSLog (@"%@", string2);

    copyString (string2, "So is this.");
    NSLog (@"%@", string2);

    [pool drain];
    return 0;
}
```

## 程序 13.14 输出

A string to be copied.
So is this.

### 指针上的操作

如你在本章中所见，你可以从指针中加上或减去整数值。此外，你可以比较两个指针，以查看它们是否相等，或者一个指针是否小于或大于另一个指针。指针上允许的唯一其他操作是减去同一类型的两个指针。在 Objective-C 中，减去两个指针的结果是这两个指针之间包含的元素数量。因此，如果 a 指向任意类型元素的数组，而 b 指向同一数组中更靠后的另一个元素，则表达式 b - a 表示这两个指针之间的元素数量。例如，如果 p 指向数组 x 中的某个元素，语句

```
n = p - x;
```

将 p 指向的 x 内部元素的索引号赋给变量 n（此处假设为整数变量）。因此，如果 p 已通过类似以下语句设置为指向 x 中的第 100 个元素

```
p = x[199];
```

执行前面的减法后，n 的值将是 99。

### 函数指针

一种稍高级的概念，但为完整起见在此介绍，即函数指针的概念。使用函数指针时，Objective-C 编译器不仅需要知道指针变量指向一个函数，还需要知道该函数返回的值的类型，以及其参数的数量和类型。要声明一个名为 fnPtr 的变量，其类型为“指向返回 int 且不接受参数的函数的指针”，你将编写此声明：

```
int (*fnPtr) (void);
```

*fnPtr 周围的括号是必需的；否则，Objective-C 编译器会将前面的语句视为名为 fnPtr 的函数的声明，该函数返回指向 int 的指针（因为函数调用运算符 () 的优先级高于指针间接运算符 *）。

要将函数指针设置为指向特定函数，只需将函数名赋给它即可。因此，如果 lookup 是一个返回 int 且不接受参数的函数，语句

```
fnPtr = lookup;
```

这将把指向该函数的指针存储在函数指针变量 fnPtr 中。在函数名后不跟一组括号的写法，与不带下标的数组名的写法处理方式类似。Objective-C 编译器会自动生成指向指定函数的指针。允许在函数名前加上取地址符，但不是必需的。




如果程序中之前未定义查找函数，则必须在进行上述赋值之前声明该函数。例如这样的语句

```
int lookup (void);
```

在将指向该函数的指针赋给变量 fnPtr 之前，需要这样的语句。

可以通过对指针应用函数调用运算符，并在括号内列出函数的任何参数，来间接调用通过指针变量引用的函数。例如

```
entry = fnPtr ();
```

调用 fnPtr 指向的函数，并将返回值存储在变量 entry 中。

函数指针的一个常见应用是将它们作为参数传递给其他函数。标准库在函数 qsort 中使用了这种方式，qsort 对数据元素数组执行快速排序。该函数的一个参数是指向函数的指针，每当 qsort 需要比较正在排序的数组中的两个元素时，就会调用该函数。这样一来，qsort 可以用于排序任何类型的数组，因为数组中任意两个元素的实际比较是由用户提供的函数完成的，而不是由 qsort 函数本身完成的。

在 Foundation 框架中，有些方法将函数指针作为参数。例如，方法 sortUsingFunction:context: 定义在 NSMutableArray 类中，每当待排序数组中的两个元素需要比较时，就会调用指定的函数。

函数指针的另一个常见应用是创建分发表。你不能将函数本身存储在数组的元素中。但是，你可以将函数指针存储在数组中。基于此，你可以创建包含待调用函数指针的表。例如，你可以创建一个表来处理用户输入的不同命令。表中的每个条目可以同时包含命令名称和用于处理该特定命令的函数指针。现在，每当用户输入命令时，你可以在表中查找该命令并调用相应的函数来处理它。

### 指针和内存地址

在结束对 Objective-C 中指针的讨论之前，我们应该指出其实现的具体细节。计算机内存可以被概念化为一系列存储单元的集合。计算机内存中的每个单元都有一个与之关联的编号，称为地址。通常，计算机内存的第一个地址编号为 0。在大多数计算机系统中，一个单元为 1 字节。

计算机使用内存来存储计算机程序的指令，以及与程序相关的变量的值。因此，如果你声明一个名为 count 的 int 类型变量，系统会在程序执行期间在内存中分配位置来保存 count 的值。例如，该位置可能位于计算机内存中的地址 1000FF16。

302 第 13 章 底层 C 语言特性

幸运的是，你不需要关心分配给变量的特定内存地址——系统会自动处理它们。然而，了解每个变量都与唯一的内存地址相关联，将有助于你理解指针的工作方式。

每当你在 Objective-C 中对变量应用地址运算符时，生成的值就是该变量在计算机内存中的实际地址（显然，地址运算符的名称即源于此。）因此，语句

```
intPtr = &count;
```

将分配给变量 count 的计算机内存地址赋给 intPtr。因此，如果 count 位于地址 1000FF16，该语句将把值 0x1000FF 赋给 intPtr。

对指针变量应用间接运算符，如表达式

```
*intPtr
```

其效果是将指针变量中包含的值视为内存地址。然后获取该内存地址处存储的值，并根据指针变量声明的类型进行解释。因此，如果 intPtr 是指向 int 的指针类型，系统将把 *intPtr 所给出的内存地址处存储的值解释为整数。

### 联合体

Objective-C 编程语言中较为不寻常的构造之一是联合体。这种构造主要用于更高级的编程应用，当你需要在同一存储区域中存储不同类型的数据时。例如，如果你想定义一个名为 x 的单个变量，用于存储单个字符、浮点数或整数，你首先会定义一个联合体（也许称为 mixed），如下所示：

```
union mixed
{
    char c;
    float f;
    int i;
};
```

联合体的声明与结构体的声明相同，只是在原本应指定关键字 struct 的地方使用关键字 union。结构体和联合体之间的真正区别在于内存分配的方式。将变量声明为 union mixed 类型，如

```
union mixed x;
```

这并不定义 x 包含三个名为 c、f 和 i 的不同成员；相反，它定义 x 包含一个单一成员，该成员可以称为 c、f 或 i。这样，你可以使用变量 x 存储 char、float 或 int 中的一种，但不能同时存储三种（甚至不能存储其中两种）。你可以使用以下语句在变量 x 中存储一个字符：

```
x.c = 'k';
```

要在 x 中存储浮点值，请使用记法 x.f：

```
x.f = 786.3899;
```

最后，要将整数 count 除以 2 的结果存储到 x 中，请使用此语句：

```
x.i = count / 2;
```

因为 x 的 float、char 和 int 成员共存于内存中的同一位置，所以 x 同一时间只能存储一个值。此外，你必须确保从联合体中检索的值与其在联合体中最后一次存储的方式一致。

定义联合体时，联合体的名称不是必需的，变量可以在定义联合体的同时声明。你也可以声明指向联合体的指针，其语法和操作规则与结构体相同。最后，你可以像这样初始化联合体变量：

```
union mixed x = { 'k' };
```

这将 x 的第一个成员（即 c）设置为字符 'k'。特定成员也可以按名称初始化，如下所示：

```
union mixed x = { .f = 123.4 };
```

你可以将自动联合体变量初始化为同一类型的另一个联合体变量。

联合体使你能够定义可用于存储不同数据类型元素的数组。例如，以下语句设置了一个名为 table 的数组，包含 kTableEntries 个元素：

```
struct
{
    char *name;
    int type;
    union
    {
        int i;
        float f;
        char c;
    } data;
} table[ kTableEntries ];
```

数组的每个元素包含一个结构体，该结构体由名为 name 的字符指针、名为 type 的整数成员和名为 data 的联合体成员组成。数组的每个 data 成员可以包含 int、float 或 char。你可以使用整数成员 type 来跟踪 data 成员中存储的值的类型。例如，如果它包含 int，可以将其赋值为 INTEGER（我们假设已适当定义）；如果包含 float，则为 FLOATING；如果包含 char，则为 CHARACTER。这些信息将使你知道如何引用特定数组元素的特定 data 成员。

304 第 13 章 底层 C 语言特性

要将字符 '*' 存储在 table[5] 中，并随后设置 type 字段以指示该位置存储的是字符，你将使用以下两条语句：

```
table[5].data.c = '*';
table[5].type = CHARACTER;
```

在遍历 table 的元素时，你可以通过设置适当的一系列测试语句来确定每个元素中存储的数据值的类型。例如，以下循环将在终端上显示 table 中的每个名称及其关联值：

```
enum symbolType { INTEGER, FLOATING, CHARACTER };
...
for ( j = 0; j < kTableEntries; ++j )
{
    NSLog (@"%s =", table[j].name);
    switch ( table[j].type )
    {
    case INTEGER:
        NSLog (@"%i", table[j].data.i);
        break;
    case FLOATING:
        NSLog (@"%g", table[j].data.f);
        break;
    case CHARACTER:
        NSLog (@"%c", table[j].data.c);
        break;
    default:
        NSLog (@"Unknown type (%i), element %i",
               table[j].type, j );
        break;
    }
}
```

前面所示类型的应用在存储符号表时可能很实用，符号表可能包含每个符号的名称、类型和值（以及可能有关符号的其他信息）。





### 它们不是对象！

现在你已经知道如何定义数组、结构、字符串和联合，以及如何在程序中操作它们。请记住一个基本事实：它们不是对象。因此，你不能向它们发送消息。你也不能利用它们来充分利用诸如 Foundation 框架提供的内存分配策略等好东西。这就是我鼓励你跳过本章并稍后再回来的原因之一。总的来说，你最好学习如何使用定义数组和字符串为对象的 Foundation 类，而不是使用语言内置的类型。只有在真正需要时才使用本章定义的类型——希望你不会需要！

### 杂项语言特性

有些语言特性不太适合放在其他章节，因此我们将它们放在这里。

### 复合字面量

复合字面量是用括号括起来的类型名，后跟一个初始化列表。它创建一个指定类型的无名值，其作用域限于创建它的块，如果在任何块之外定义，则具有全局作用域。在后一种情况下，所有初始化器都必须是常量表达式。

请看示例：

```
(struct date) { .month = 7, .day = 2, .year = 2004 }
```

该表达式生成一个类型为 struct date 的结构，具有指定的初始值。你可以将其赋值给另一个 struct date 结构，如下所示：

```
theDate = (struct date) { .month = 7, .day = 2, .year = 2004 };
```

或者你可以将其传递给期望 struct date 类型参数的函数或方法，如下所示：

```
setStartDate (struct date) { .month = 7, .day = 2, .year = 2004 };
```

此外，你还可以定义非结构类型。例如，如果 intPtr 是 int * 类型，则语句

```
intPtr = (int [100]) { 0, 1, [50] = 50, [99] = 99 };
```

（该语句可以出现在程序中的任何位置）将 intPtr 指向一个包含 100 个整数的数组，其元素按指定方式初始化。

如果未指定数组的大小，则由初始化列表确定。

### goto 语句

执行 goto 语句会导致程序直接跳转到指定的位置。要识别程序中跳转的位置，需要一个标签。标签是一个与变量名遵循相同规则的名称；它后面必须紧跟一个冒号。标签放置在要跳转到的语句之前，并且必须出现在与 goto 相同的函数或方法中。

例如，语句

```
goto out_of_data;
```

会导致程序立即跳转到由标签 out_of_data 前置的语句。该标签可以位于函数或方法中的任何位置，在 goto 之前或之后，并可以如下所示使用：

```
out_of_data: NSLog(@"Unexpected end of data.");
```

...

懒惰的程序员经常滥用 goto 语句来跳转到代码的其他部分。goto 语句中断了程序的正常顺序流。因此，程序更难以跟踪。在程序中使用大量 goto 会使其无法解读。出于这个原因，goto 语句不被视为良好编程风格的一部分。

### 空语句

Objective-C 允许你在任何可以出现普通程序语句的地方放置一个单独的分号。这种语句（称为空语句）的效果是什么也不做。这看起来可能相当无用，但程序员经常在 while、for 和 do 语句中这样做。例如，以下语句的目的是将从标准输入（默认情况下是你的终端）读取的所有字符存储到 text 指向的字符数组中，直到遇到换行符。该语句使用库例程 getchar，它一次从标准输入读取并返回一个字符：

```
while ( (text++ = getchar () ) != '\n' ) ;
```

所有操作都在 while 语句的循环条件部分执行。需要空语句是因为编译器将循环表达式后面的语句视为循环体。如果没有空语句，编译器会将程序中跟在后面的任何语句视为程序循环的循环体。

### 逗号运算符

可以说，位于优先级图腾柱底部的是逗号运算符。在第 5 章“程序循环”中，我们指出，在 for 语句中，你可以通过用逗号分隔每个表达式，在任何字段中包含多个表达式。例如，以以下内容开头的 for 语句：

```
for ( i = 0, j = 100; i <= 10; ++i, j -= 10 )
```

...

在循环开始前将 `i` 的值初始化为 0，将 `j` 的值初始化为 100，并在循环体执行后递增 `i` 的值并从 `j` 的值中减去 10。

因为 Objective-C 中的所有运算符都会产生一个值，所以逗号运算符的值是最右侧表达式的值。

### sizeof 运算符

虽然你不应该对程序中数据类型的大小做任何假设，但有时你需要知道这些信息。这可能发生在使用 `malloc` 等库例程进行动态内存分配时，或者在将数据写入或存档到文件时。Objective-C 提供了一个名为 `sizeof` 的运算符，你可以使用它来确定数据类型或对象的大小。`sizeof` 运算符以字节为单位返回指定项目的大小。`sizeof` 运算符的参数可以是变量、数组名、基本数据类型的名称、对象、派生数据类型的名称或表达式。例如，编写

```
sizeof (int)
```

给出存储整数所需的字节数。在我的 MacBook Air 上，这会产生 4（或 32 位）的结果。如果 `x` 被声明为包含 100 个 `int` 的数组，则表达式

```
sizeof (x)
```

将给出存储 `x` 的 100 个整数所需的存储量。

鉴于 `myFract` 是一个包含两个 `int` 实例变量（`numerator` 和 `denominator`）的 `Fraction` 对象，表达式

```
sizeof (myFract)
```

在任何使用 4 字节表示指针的系统上，这都会产生值 4。事实上，这是 `sizeof` 对任何对象产生的值，因为在这里你询问的是指向对象数据的指针的大小。要获取存储 `Fraction` 对象实例的实际数据结构的大小，你应该改为编写以下内容：

```
sizeof ("myFract")
```

在我的 MacBook Air 上，这给我一个值为 12。即 `numerator` 和 `denominator` 各 4 字节，加上本章末尾“事物如何工作”部分中提到的继承的 `isa` 成员的另外 4 字节。

表达式

```
sizeof (struct data_entry)
```

其值为存储一个 `data_entry` 结构所需的存储量。如果 `data` 被定义为 `struct data_entry` 元素的数组，则表达式

```
sizeof (data) / sizeof (struct data_entry)
```

给出 data 中包含的元素数量（data 必须是先前定义的数组，而不是形式参数或外部引用的数组）。表达式

```
sizeof (data) / sizeof (data[0])
```

产生相同的结果。

尽可能使用 sizeof 运算符，以避免在程序中计算并硬编码大小。

### 命令行参数

通常会开发出需要用户在终端输入少量信息的程序。这些信息可能包括一个表示你想要计算的三角数的数字，或者一个你想在字典中查找的单词。

与其让程序向用户请求此类信息，不如在执行程序时将信息提供给程序。命令行参数提供了此功能。

我们已经指出，函数 main 唯一的特殊之处在于它的名称是特殊的；它指定了程序执行开始的位置。事实上，运行时系统在程序执行开始时实际上会调用函数 main，就像你从自己的程序中调用函数一样。当 main 执行完成后，控制权返回给运行时系统，它随后就知道你的程序已完成。

当运行时系统调用 main 时，会向该函数传递两个参数。第一个参数，按惯例称为 argc（参数计数），是一个整数值，指定命令行上输入的参数数量。传递给 main 的第二个参数是字符指针数组，按惯例称为 argv（参数向量）。此外，该数组中包含 argc + 1 个字符指针。数组中的第一个条目要么是指向正在执行的程序名称的指针，要么是如果系统上不可用程序名称，则是指向空字符串的指针。数组中的后续条目指向与启动程序执行的命令在同一行中指定的值。argv 数组中的最后一个指针，argv[argc]，被定义为 null。

要访问命令行参数，main 函数必须适当地声明为接受两个参数。我们在本书中所有程序中使用的常规声明就足够了：

```
int main (int argc, char *argv[])
{
    ...
}
```

请记住，argv 的声明定义了一个包含“指向 char 的指针”类型元素的数组。作为命令行参数的实际用途，假设你开发了一个在字典中查找单词并打印其含义的程序。你



可以使用命令行参数，以便在执行程序的同时指定要查找含义的单词，如下面的命令所示：

```
lookup aardvark
```

这样就无需程序提示用户输入单词，因为单词是在命令行上输入的。

如果执行了前面的命令，系统会自动将指向字符串“aardvark”的指针传递给 main 函数的 argv[1]。请记住，argv[0] 包含指向程序名称的指针，在此例中为“lookup”。

main 例程可能如下所示：

```
#include <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    struct entry dictionary[100] =
    {
        { "aardvark", "a burrowing African mammal" },
        { "abyss", "a bottomless pit" },
        { "acumen", "mentally sharp; keen" },
        { "addle", "to become confused" },
        { "aerie", "a high nest" },
        { "affix", "to append; attach" },
        { "agar", "a jelly made from seaweed" },
        { "ahoy", "a nautical call of greeting" },
        { "aigrette", "an ornamental cluster of feathers" },
        { "ajar", "partially opened" }
    };

    int entries = 10;
    int entryNumber;
    int lookup (struct entry dictionary [], char search[],
                int entries);

    if ( argc != 2 )
    {
        NSLog (@"No word typed on the command line.");
        return (1);
    }

    entryNumber = lookup (dictionary, argv[1], entries);

    if ( entryNumber != -1 )
        NSLog (@"%s", dictionary[entryNumber].definition);
    else
        NSLog (@"Sorry, %s is not in my dictionary.", argv[1]);
    return (0);
}
```

main 例程会测试以确保在执行程序时在程序名称后输入了一个单词。如果没有，或者输入了多个单词，则 argc 的值不等于 2。在这种情况下，程序会将错误消息写入标准错误并终止，返回退出状态 1。

如果 argc 等于 2，则会调用 lookup 函数来查找 argv[1] 指向的字典中的单词。如果找到该单词，则显示其定义。

请记住，命令行参数始终存储为字符串。因此，使用命令行参数 2 和 16 执行程序 power（如 power 2 16）会将指向字符串 "2" 的指针存储在 argv[1] 中，将指向字符串 "16" 的指针存储在 argv[2] 中。如果程序要将参数解释为数字（如我们怀疑 power 程序的情况一样），则程序本身必须对其进行转换。程序库中提供了几个用于此类转换的例程：scanf、atoi、atol、strtod 和 strtol。在第二部分中，你将学习如何使用名为 NSScanner 的类来以字符串对象而非 C 字符串的形式访问命令行参数。

### 事物的工作原理

如果我们在本章结束前不先将几件事联系起来，那我们就有失职责了。由于 Objective-C 语言底层是 C 语言，因此提及两者之间的一些联系是有价值的。你可以忽略这些实现细节，也可以利用它们来更好地了解事物的工作原理，就像了解指针作为内存地址可以帮助你更好地理解指针一样。我们在这里不会过于详细；我们只是陈述关于 Objective-C 与 C 关系的四个事实。

### 事实 #1：实例变量存储在结构中

当你定义一个新类及其实例变量时，这些实例变量实际上存储在一个结构中。这就是你可以操作对象的方式；它们实际上是结构，其成员是你的实例变量。因此，继承的实例变量加上你在类中添加的变量构成一个单一结构。当你使用 alloc 分配新对象时，会预留足够空间来容纳这样的结构。

结构中的一个继承成员（来自根对象）是一个名为 isa 的受保护成员，用于标识对象所属的类。由于它是结构的一部分（因此也是对象的一部分），它会随对象一起传递。这样一来，运行时系统就可以始终通过查看其 isa 成员来识别对象的类（即使你将其分配给通用 id 对象变量）。

你可以通过将对象结构的成员设为公共来直接访问它们（参见第 10 章“变量与数据类型进阶”的讨论）。例如，如果你对 Fraction 类的 numerator 和 denominator 成员这样做，那么你可以在程序中编写诸如

```
myFrac->numerator
```

的表达式，以直接访问 myFrac 中 Fraction 对象的 numerator 成员。但我们强烈建议不要这样做。如第 10 章中所述，这违背了数据封装的原则。

### 事实 #2：对象变量实际上是指针

当你定义一个对象变量（例如 Fraction）时，如

```
Fraction *myFrac;
```

你实际上是在定义一个名为 myFrac 的指针变量。该变量被定义为指向类型为 Fraction 的内容，即你的类名。当你使用

```
myFrac = [Fraction alloc];
```

分配一个新的 Fraction 实例时，你是在内存中分配空间来存储一个新的 Fraction 对象（即结构的空间），然后将返回的指向该结构的指针存储在指针变量 myFrac 中。

当你将一个对象变量赋值给另一个对象变量时，如

```
myFrac2 = myFrac1;
```

你只是在复制指针。两个变量最终都指向内存中某处存储的同一结构。因此，通过 myFrac2 引用（即指向）的成员所做的任何更改，都会更改 myFrac1 引用的同一实例变量（即结构成员）。

### 事实 #3：方法是函数，消息表达式是函数调用

方法实际上是函数。当你调用一个方法时，你会调用与接收者类相关联的函数。传递给函数的参数是接收者（self）和方法的参数。因此，无论你谈论的是函数还是方法，关于向函数传递参数、返回值以及自动变量和静态变量的所有规则都是相同的。Objective-C 编译器使用类名和方法名的组合为每个函数创建一个唯一名称。

### 事实 #4：id 类型是通用指针类型

由于对象是通过指针引用的，而指针只是内存地址，因此你可以在 id 变量之间自由分配它们。返回 id 类型的方法实际上只是返回指向内存中某个对象的指针。然后你可以将该值赋给任何对象变量。由于对象无论走到哪里都携带其 isa 成员，因此始终可以识别其类，即使你将其存储在类型为 id 的通用对象变量中。

## 练习

- 1. 编写一个函数，计算 10 个浮点数值数组的平均值并返回结果。

- 2. 你的 Fraction 类中的 reduce 方法查找分子和分母的最大公约数来约分分数。修改该方法，使其使用程序 13.5 中的 gcd 函数。你认为应该将函数定义放在哪里？将函数设为 static 有什么好处吗？你认为哪种方法更好：使用 gcd 函数，还是像之前那样将代码直接合并到方法中？为什么？

- 3. 一种称为埃拉托斯特尼筛法的算法可以生成素数。该过程的算法如下所示。编写一个程序来实现该算法。让程序找出 n = 150 以下的所有素数。与文中用于计算素数的算法相比，你对这个算法有什么看法？
  - 步骤 1：定义一个整数数组 P。将所有元素 P[i] 设为 0，2 <= i <= n。
  - 步骤 2：将 i 设为 2。
  - 步骤 3：如果 i > n，算法终止。
  - 步骤 4：如果 P[i] 为 0，则 i 是素数。
  - 步骤 5：对于所有正整数 j，使得 i×j <= n，将 P[i×j] 设为 1。
  - 步骤 6：将 i 加 1 并转到步骤 3。

- 4. 编写一个函数，将传递给它的数组中的所有 Fraction 相加，并将结果作为 Fraction 返回。

- 5. 为名为 Date 的 struct date 编写一个 typedef 定义，以便你可以在程序中进行诸如 Date todaysDate; 的声明。

- 6. 如文中所述，定义日期类而不是日期结构更符合面向对象编程的概念。定义这样一个类，并提供适当的设置器和获取器方法。还添加一个名为 dateUpdate 的方法，返回其参数之后的一天。
  - 你认为将 Date 定义为类而不是结构有什么优势吗？
  - 你认为有什么劣势吗？





## 7. 鉴于以下定义

```
char *message = "Programming in Objective-C is fun";
char *message2 = "You said it";
NSString *str1 = @"x @1";
int x = 100;
```

确定以下各组中每个 NSLog 调用是否有效，并产生与该组中其他调用相同的输出。

```
/* set 1 */
NSLog (@"Programming in Objective-C is fun");
NSLog (@"%s", "Programming in Objective-C is fun");
NSLog (@"%s", message);
```

```
/* set 2 */
NSLog (@"You said it");
NSLog (@"%s", message2);
NSLog (@"%s", message2[0]);
```

```
/* set 3 */
NSLog (@"it");
NSLog (@"%s", message2 + 4);
NSLog (@"%s", message2[4]);
```

8. 编写一个程序，打印其所有命令行参数，每行一个，在终端中显示。注意将包含空格字符的参数用引号括起来的效果。

## 9. 以下哪些语句会产生输出 This is a test？请解释。

```
NSLog (@"This is a test");
NSLog ("This is a test");
NSLog (@"%s", "This is a test");
NSLog (@"%s", @"This is a test");
NSLog (@"%s", @"This is a test");
NSLog (@"%s", @"This is a test");
NSLog (@"%s", @"This is a test");
NSLog (@"%s", @"This is a test");
```

# Part II

# The Foundation Framework

- 14 Introduction to the Foundation Framework
- 15 Numbers, Strings, and Collections
- 16 Working with Files
- 17 Memory Management
- 18 Copying Objects
- 19 Archiving

## Introduction to the Foundation Framework

框架是一组逻辑上分组在一起的类、方法、函数和文档，旨在使程序开发更加容易。在 Mac OS X 上，有超过 80 个框架可用于开发程序，因此您可以轻松处理 Mac 的通讯录结构、刻录 CD、播放 DVD、使用 QuickTime 播放电影、播放歌曲等等。

为所有程序开发提供基础或基石的框架称为 Foundation 框架。本框架是本书第二部分的主题，它使您能够使用基本对象（如数字和字符串）以及对象集合（如数组、字典和集合）。其他功能包括处理日期和时间、使用自动内存管理、使用底层文件系统、存储（或归档）对象，以及处理点和矩形等几何数据结构。

Application Kit 框架包含大量用于开发交互式图形应用程序的类和方法。这些功能使您能够轻松处理文本、菜单、工具栏、表格、文档、剪贴板和窗口。在 Mac OS X 中，Cocoa 这一术语统称为 Foundation 框架和 Application Kit 框架。Cocoa Touch 这一术语统称为 Foundation 框架和 UIKit 框架。第三部分“Cocoa 和 iPhone SDK”对此主题提供了更多细节。附录 D“资源”中也列出了许多资源。

### Foundation Documentation

为了参考，您应该知道系统中 Foundation 头文件的存储位置。它们位于以下目录：

```
/System/Library/Frameworks/Foundation.framework/Headers
```

> 头文件实际上链接到另一个存储它们的目录，但这对您来说并无区别。

在系统中导航到此目录并熟悉其内容。您还应该利用存储在系统上的 Foundation 框架文档（深藏在 /Developer/Documentation 目录中），该文档也可在 Apple 网站上在线查阅。大部分文档以 HTML 文件形式存在，供浏览器查看，或以 Acrobat PDF 文件形式存在。该文档中包含所有 Foundation 类以及所有已实现的方法和函数的描述。

如果您使用 Xcode 开发程序，可以通过 Xcode 帮助菜单中提供的文档窗口轻松访问文档。该窗口使您能够轻松搜索和访问存储在本地计算机上或在线提供的文档。图 14.1 显示了在 Xcode 文档窗口中搜索字符串 "foundation framework" 的结果。从显示标题 "Foundation Framework Reference" 的窗格中，您可以轻松访问所有 Foundation 类的文档。

![](img/baa6a987bf81f56f303131b940ee64a8_328_0.png)

图 14.1 使用 Xcode 查阅 Foundation 参考文档

如果您在 Xcode 中编辑文件，并希望立即访问特定头文件、方法或类的文档，只需在编辑器窗口中选中文本并右键单击即可。从出现的菜单中，您可以根据需要选择“在文档中查找所选文本”或“在 API 参考中查找所选文本”。Xcode 将搜索文档库并显示与您的查询匹配的结果。让我们看看这是如何工作的。`NSString` 类是一个 Foundation 类，用于处理字符串。（它在下一章中有详细说明。）假设您正在编辑一个使用此类的程序，并希望了解有关它及其方法的更多信息。您可以在编辑窗口中选中出现的单词 `NSString` 并右键单击它。如果随后从出现的菜单中选择“在 API 参考中查找所选文本”，您将看到一个类似于图 14.2 所示的文档窗口。

![](img/baa6a987bf81f56f303131b940ee64a8_329_0.png)

图 14.2 获取 NSString 类的文档。

如果在标记为“NSString 类参考”的窗格中向下滚动，您将找到（among other things）该类支持的所有方法列表。这是查找类实现的方法信息（包括其工作原理和预期参数）的简便方法。您也可以在 developer.apple.com/referencecelibrary 上在线访问文档，并通过点击 Cocoa、Frameworks、Foundation Framework Reference 链接找到 Foundation 参考文档。在此网站上，您还将

## Chapter 14 Introduction to the Foundation Framework

您将找到大量涵盖特定编程问题的文档，例如内存管理、字符串和文件管理。

除非您使用 Xcode 订阅特定的文档集，否则在线文档可能比存储在磁盘上的文档更及时。

这就结束了我们对 Foundation 框架的简要介绍。现在是时候了解其一些类，以及如何在应用程序中使用它们了。

### Numbers, Strings, and Collections

本章介绍了如何使用 Foundation 框架提供的一些基本对象。这些包括数字、字符串和集合，集合是指以数组、字典和集合形式处理对象组的能力。

Foundation 框架包含大量可供您使用的类、方法和函数。在 Mac OS X 上，大约有 125 个头文件可用。为方便起见，您可以直接使用以下导入：

```
#import <Foundation/Foundation.h>
```

由于 Foundation.h 文件导入了几乎所有其他 Foundation 头文件，您无需担心是否导入了正确的头文件。Xcode 会自动将此头文件插入您的程序中，如本书中每个示例所示。

使用此语句会显著增加编译时间。但是，您可以通过使用预编译头文件来避免这额外的时间。这些是编译器已预处理的文件。默认情况下，所有 Xcode 项目都受益于预编译头文件。

在本章中，您将为使用的每个对象使用特定的头文件。这将是一个有用的练习，帮助您熟悉每个头文件包含的内容。

> > **注意** 如果您愿意，可以继续只导入 Foundation.h，但如果您导入每个示例中显示的单独文件，则应删除 Xcode 在您创建新的 Foundation 工具项目时自动为您包含的文件 project_name_Prefix.pch。当您从项目中删除该文件时，当 Xcode 提示时，请务必选择“删除引用”。





### 数字对象

到目前为止，我们所接触的所有数值数据类型，例如整数、浮点数和长整数，都是 Objective-C 语言中的基本数据类型——也就是说，它们不是对象。例如，你不能向它们发送消息。不过，有时你需要将这些值作为对象来处理。例如，Foundation 类 `NSArray` 使你能够设置一个数组，用于存储值。这些值必须是对象，因此你不能直接将任何基本数据类型存储在这些数组中。相反，要存储任何基本数值数据类型（包括 `char` 数据类型），你可以使用 `NSNumber` 类从这些数据类型创建对象。（参见程序 15.1。）

## 程序 15.1

```
// Working with Numbers

#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSValue.h>
#import <Foundation/NSString.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSNumber *myNumber, *floatNumber, *intNumber;
    NSInteger myInt;

    // integer value
    intNumber = [NSNumber numberWithInteger: 100];
    myInt = [intNumber integerValue];
    NSLog (@"%li", (long) myInt);

    // long value
    myNumber = [NSNumber numberWithLong: 0xabcdef];
    NSLog (@"%li", [myNumber longValue]);

    // char value
    myNumber = [NSNumber numberWithChar: 'X'];
    NSLog (@"%c", [myNumber charValue]);

    // float value
    floatNumber = [NSNumber numberWithFloat: 100.01];
    NSLog (@"%g", [floatNumber floatValue]);

    // double
    myNumber = [NSNumber numberWithDouble: 12345e15];
    NSLog(@"%lg, %@", myNumber.doubleValue);

    // Wrong access here
    NSLog(@"%i", myNumber.integerValue);

    // Test two Numbers for equality
    if ([number1 isEqualToNumber: floatNumber] == YES)
        NSLog(@"Numbers are equal");
    else
        NSLog(@"Numbers are not equal");

    // Test if one Number is <, ==, or > second Number
    if ([number1 compare: number2] == NSOrderedAscending)
        NSLog(@"First number is less than second");

    [pool drain];
    return 0;
}
```

## 程序 15.1 输出

```
100
abcdef
z
100
1.2345e+19
0
Numbers are equal
First number is less than second
```

需要文件 <Foundation/NSValue.h> 才能使用 NSNumber 类的对象。

### 自动释放池简介

程序 15.1 中的第一行在本书的每个程序中都出现过。以下行在内存中为你分配给 pool 的自动释放池预留空间：

```
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
```

## 324 第 15 章 数字、字符串和集合

自动释放池会自动释放添加到该池中的对象所使用的内存。当向对象发送 autorelease 消息时，该对象会被添加到池中。当池被释放时，添加到其中的所有对象也会被释放。因此，所有此类对象都会被销毁，除非它们被指定为超出自动释放池作用域存在（由其引用计数指示）。

一般来说，你不需要担心释放 Foundation 方法返回的对象。有时，该对象由返回它的方法拥有。其他时候，该对象是由方法新创建并添加到自动释放池中的。如第一部分“Objective-C 2.0 语言”中详细所述，当你使用完通过 alloc 方法显式创建的任何对象（包括 Foundation 对象）时，你仍然需要释放它们。

注意
你还需要释放由 copy 方法创建的对象，如在第 17 章中所学。

第 17 章“内存管理”详细描述了引用计数、自动释放池和自动垃圾回收的概念。

让我们回到程序 15.1。NSNumber 类包含许多方法，允许你使用初始值创建 NSNumber 对象。例如，以下行

```
intNumber = [NSNumber numberWithInteger: 100];
```

从值为 100 的整数创建一个对象。

从 NSNumber 对象中检索的值必须与存储在其中的值类型一致。因此，在程序中接下来的语句中，消息表达式

```
[intNumber integerValue]
```

从 intNumber 中检索存储的整数值，并将其存储在 NSInteger 变量 myInt 中。请注意，NSInteger 不是对象，而是基本数据类型的 typedef。它针对 64 位构建 typedef 为 long，针对 32 位构建 typedef 为 int。NSUInteger 也有类似的 typedef，用于在程序中处理无符号整数。

在 NSLog 调用中，我们将 NSInteger myInt 强制转换为 long，并使用格式字符 %li 来确保即使程序针对 32 位架构编译，值也能被正确传递和显示。

对于每个基本值，一个类方法会分配一个 NSNumber 对象并将其设置为指定值。这些方法以 numberWith 开头，后跟类型，例如 numberWithLong:、numberWithInt: 等等。此外，可以使用实例方法将先前分配的 NSNumber 对象设置为指定值。这些方法都以 initWith 开头，例如 initWithInt: 和 initWithFloat:。

表 15.1 列出了用于设置 NSNumber 对象值的类方法和实例方法，以及检索其值的相应实例方法。

| 创建和初始化类方法 | 初始化实例方法 | 检索实例方法 |
| :--- | :--- | :--- |
| numberWithChar: | initWithChar: | charValue |
| numberWithUnsignedChar: | initWithUnsignedChar: | unsignedCharValue |
| numberWithShort: | initWithShort: | shortValue |
| numberWithUnsignedShort: | initWithUnsignedShort: | unsignedShortValue |
| numberWithInteger: | initWithInteger: | integerValue |
| numberWithUnsignedInteger: | initWithUnsignedInteger: | unsignedIntegerValue |
| numberWithInt: | initWithInt: | intValue |
| numberWithUnsignedInt: | initWithUnsignedInt: | unsignedIntValue |
| numberWithLong: | initWithLong: | longValue |
| numberWithUnsignedLong: | initWithUnsignedLong: | unsignedLongValue |
| numberWithLongLong: | initWithLongLong: | longLongValue |
| numberWithUnsignedLongLong: | initWithUnsignedLongLong: | unsignedLongLongValue |
| numberWithFloat: | initWithFloat: | floatValue |
| numberWithDouble: | initWithDouble: | doubleValue |
| numberWithBool: | initWithBool: | boolValue |

回到程序 15.1，程序接下来使用类方法创建 long、char、float 和 double NSNumber 对象。注意使用以下行创建 double 对象后会发生什么：

```
myNumber = [NSNumber numberWithDouble: 123.45e+15];
```

然后尝试（错误地）使用以下行检索和显示其值：

```
NSLog (@"%i", [myNumber integerValue]);
```

你会得到以下输出：

```
0
```

此外，系统不会给出任何错误消息。一般来说，你需要确保如果你将值存储在 NSNumber 对象中，你会以一致的方式检索它。

在 %i 语句中，消息表达式

```
[intNumber isEqualToNumber: floatNumber]
```

使用 isEqualToNumber 方法在数值上比较两个 NSNumber 对象。程序测试返回的布尔值，以查看两个值是否相等。

你可以使用 compare: 方法来测试一个数值是否在数值上小于、等于或大于另一个数值。消息表达式

```
[intNumber compare: myNumber]
```

如果 intNumber 中存储的数值小于 myNumber 中包含的数值，则返回 NSOrderedAscending；如果两个数字相等，则返回 NSOrderedSame；如果第一个数字大于第二个数字，则返回 NSOrderedDescending。返回的值在头文件 NSObject.h 中为你定义。

请注意，你不能重新初始化先前创建的 NSNumber 对象的值。例如，你不能使用以下类似语句设置存储在 NSNumber 对象 myNumber 中的整数值：

```
[myNumber initWithInt: 1000];
```

该语句在程序执行时会生成错误。所有数字对象都必须是新创建的，这意味着你必须在 NSNumber 类上调用表 15.1 第一列中列出的方法之一，或使用 alloc 方法的结果调用第 2 列中列出的方法之一：

```
myNumber = [[NSNumber alloc] initWithInt: 1000];
```

当然，基于之前的讨论，如果你以这种方式创建 myNumber，那么在使用完它后，你有责任使用以下类似语句对其进行释放：

```
[myNumber release];
```

在本章余下的程序中，你将再次遇到 NSNumber 对象。

### 字符串对象

你在程序中之前已经遇到过字符串对象。每当你将一系列字符串括在一对双引号内时，例如

```
@"Programming is fun!"
```

你就在 Objective-C 中创建了一个字符串对象。Foundation 框架支持一个名为 NSString 的类，用于处理字符串对象。与由 char 字符组成的 C 风格字符串不同，NSString 对象由 unichar 字符组成。根据 Unicode 标准，unichar 字符是多字节字符。这使你能够处理可以包含数百万个字符的字符集。幸运的是，你不必担心字符串中字符的内部表示，因为 NSString 类会自动为你处理这一点。通过使用此类中的方法，你可以更轻松地开发可本地化的应用程序——即可以在世界各地不同语言中工作的应用程序。

- 目前，unichar 字符占用 16 位，但 Unicode 标准提供了比该大小更大的字符。因此，在未来，unichar 字符可能大于 16 位。结论是，永远不要对 Unicode 字符的大小做任何假设。





如您所知，在 Objective-C 中，您可以通过在双引号括起来的字符串前面加上 @ 字符来创建一个常量字符串对象。因此，表达式 @"Programming is fun!" 会创建一个常量字符串对象。具体来说，它是属于类 NSStringConstantString 的常量字符串。NSStringConstantString 是字符串对象类 NSString 的子类。要在程序中使用字符串对象，请包含以下行：

#import <Foundation/NSString.h>

### 关于 NSLog 函数的更多内容

接下来的程序 15.2 演示了如何定义一个 NSString 对象并为其赋予初始值。它还展示了如何使用格式字符 %@ 来显示一个 NSString 对象。

## 程序 15.2

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *str = @"Programming is fun!";

    NSLog (@"%@", str);

    [pool drain];
    return 0;
}
```

## 程序 15.2 输出

Programming is fun!

在以下行中
NSString *str = @"Programming is fun!";
常量字符串对象 Programming is fun 被赋值给 NSString 变量 str。然后使用 NSLog 显示其值。

NSLog 格式字符 %@ 不仅可以用于显示 NSString 对象，还可以用于显示任何对象。例如，给定如下内容

```
NSNumber *intNumber = [NSNumber numberWithInteger: 100];
```

NSLog 调用

```
NSLog (@"%@", intNumber);
```

会产生以下输出：

100

您甚至可以使用 %@ 格式字符来显示数组、字典和集合的完整内容。事实上，它们还可以显示您自己的类，只要您重写由您自己的类继承的 description 方法即可。如果您不重写该方法，NSLog 只会显示类名和对象在内存中的地址（这是从 NSObject 类继承的 description 方法的默认实现）。

### 可变对象与不可变对象

当您通过编写如下表达式来创建字符串对象时

```
@"Programming is fun!"
```

您会创建一个内容不可更改的对象。这被称为不可变对象。NSString 类处理不可变字符串。通常，您会想要处理字符串并更改字符串中的字符。例如，您可能想要从字符串中删除一些字符，或在字符串上执行查找和替换操作。这些类型的字符串通过 NSMutableString 类来处理。

程序 15.3 展示了在程序中处理不可变字符串的基本方法。

## 程序 15.3

```
// Basic String Operations

#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSString *str1 = @"This is string A";
    NSString *str2 = @"This is string B";
    NSString *res;
    NSComparisonResult compareResult;

    // Count the number of characters
    NSLog (@"length of str1: %lu", [str1 length]);

    // Copy one string to another
    res = [NSString stringWithString: str1];
    NSLog (@"Copy: %@", res);

    // Copy one string to the end of another
    str2 = [str1 stringByAppendingString: str2];
    NSLog (@"Concatenation: %@", str2);

    // Test if 2 strings are equal
    if ([str1 isEqualToString: res] == YES)
        NSLog (@"str1 == res");
    else
        NSLog (@"str1 != res");

    // Test if one string is <, == or > than another
    compareResult = [str1 compare: str2];

    if (compareResult == NSOrderedAscending)
        NSLog (@"str1 < str2");
    else if (compareResult == NSOrderedSame)
        NSLog (@"str1 == str2");
    else if (compareResult == NSOrderedDescending)
        NSLog (@"str1 > str2");

    // Convert a string to uppercase
    res = [str1 uppercaseString];
    NSLog (@"Uppercase conversion: %@", [res UTF8String]);

    // Convert a string to lowercase
    res = [str1 lowercaseString];
    NSLog (@"Lowercase conversion: %@", res);

    NSLog (@"Original string: %@", str1);

    [pool drain];
    return 0;
}
```

## 程序 15.3 输出

Length of str1: 16
Copy: This is string A
Concatenation: This is string AThis is string B
str1 == res
str1 > str2
Uppercase conversion: THIS IS STRING A
Lowercase conversion: this is string a
Original string: This is string A

## 第 15 章 数字、字符串和集合

程序 15.3 首先声明了三个不可变的 NSString 对象：str1、str2 和 res。前两个被初始化为常量字符串对象。声明

```
NSComparisonResult compareResult;
```

声明 compareResult 用于保存程序稍后将执行的字符串比较的结果。

您可以使用 length 方法来计算字符串中的字符数量。它返回类型为 NSUInteger 的无符号整数值。输出验证了字符串

```
@"This is string A"
```

包含 16 个字符。语句

```
res = [NSString stringWithString: str1];
```

展示了如何使用另一个字符串的内容创建一个新字符串。生成的 NSString 对象被赋值给 res，然后显示以验证结果。这里对字符串的内容进行了实际副本，而不仅仅是内存中同一字符串的另一个引用。这意味着 str1 和 res 引用两个不同的字符串对象，这与简单执行简单赋值不同，如下所示：

```
res = str1;
```

这只是在内存中创建对同一对象的另一个引用。

stringByAppendingString: 方法可以连接两个字符串。因此，表达式

```
[str1 stringByAppendingString: str2]
```

创建一个新字符串对象，该对象由 str1 的字符后跟 str2 的字符组成，并返回结果。原始字符串对象 str1 和 str2 不受此操作的影响（它们不可能受影响，因为它们都是不可变字符串对象）。

接下来使用 isEqualToString: 方法来测试两个字符串是否相等——也就是说，它们是否包含相同的字符。如果您需要确定两个字符串的顺序（例如，如果您想对它们的数组进行排序），可以改用 compare 方法。与您之前用于比较两个 NSNumber 对象的 compare: 方法类似，如果第一个字符串在词汇上小于第二个字符串，比较结果为 NSOrderedAscending；如果两个字符串相等，则为 NSOrderedSame；如果第一个字符串在词汇上大于第二个字符串，则为 NSOrderedDescending。如果您不想执行区分大小写的比较，请使用 caseInsensitiveCompare: 方法而不是 compare: 来比较两个字符串。在这种情况下，两个字符串对象 @"Gregory" 和 @"gregory" 使用 caseInsensitiveCompare: 时会被视为相等。

uppercaseString 和 lowercaseString 是程序 15.3 中用于分别将字符串转换为大写和小写的两个 NSString 方法。同样，转换不会影响原始字符串，如输出的最后一行所验证的那样。

程序 15.4 说明了处理字符串的其他方法。这些方法使您能够从字符串中提取子字符串，以及在一个字符串中搜索另一个字符串的出现。

某些方法要求您通过指定范围来识别子字符串。范围由起始索引号加上字符数组成。索引号从零开始，因此字符串中的前三个字符将由数字对 (0, 3) 指定。

NSMutableString 类（以及其他 Foundation 类）的某些方法使用特殊数据类型 NSRange 来创建范围规范。它在 <Foundation/NSRange.h> 中定义（该文件已为您包含在 <Foundation/Foundation.h> 内），实际上是一个结构体的 typedef 定义，该结构体有两个成员 location 和 length，它们均定义为 NSUInteger 类型。

程序 15.4 使用此数据类型。

> **注意**
> 您可以在第 13 章“底层 C 语言特性”中阅读有关结构体的内容。但是，您可能可以从本章后面的讨论中获得足够的信息来使用它们。

## 程序 15.4

```
// Basic String Operations - Continued

#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[]) {
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSString *str1 = @"This is string A";
    NSString *str2 = @"this is string B";
    NSString *res;
    NSRange range;

    // Extract first 4 chars from string
    res = [str1 substringToIndex: 3];
    NSLog (@"First 3 chars of str1: %@", res);

    // Extract chars to end of string starting at index 6
    res = [str1 substringFromIndex: 5];
    NSLog (@"Chars from index 5 of str1: %@", res);

    // Extract chars from index 8 through 13 (6 chars)
    res = [str1 substringWithRange: NSMakeRange (8, 6)];
    NSLog (@"Chars from index 8 through 13: %@", res);

    // An easy way to do the same thing
    res = [str1 substringWithRange: NSMakeRange (8, 6)];
}
```





## 第 15 章 数字、字符串和集合

```
NSLog (@"chars from index 8 through 11: %@", res);
// Locate one string inside another
subrange = [str1 rangeOfString: @"string A"];
NSLog (@"string is at index %lu, length is %lu",
subrange.location, subrange.length);
subrange = [str1 rangeOfString: @"string B"];
if (subrange.location == NSNotFound)
NSLog (@"A string not found");
else
NSLog (@"string is at index %lu, length is %lu",
subrange.location, subrange.length);
[pool drain];
return 0;
}
```

### 程序 15.4 输出

```
First 3 chars of str1: Thi
Chars from index 5 of str1: is string A
Chars from index 8 through 13: string
Chars from index 8 through 13: string
String is at index 8, length is 6
String not found
```

`substringToIndex:` 方法从字符串的开头字符开始创建子字符串，直到但不包括指定的索引号。因为索引从 0 开始，参数 3 从字符串中提取字符 0、1 和 2，并返回生成的字符串对象。对于任何将索引号作为参数之一的字符串方法，如果在字符串中提供无效的索引号，您会收到“Range or index out of bounds”错误消息。

`substringFromIndex:` 方法返回从接收者开始的子字符串，从指定索引处的字符开始，一直到字符串末尾。

表达式 `res = [[str1 substringFromIndex: 8] substringToIndex: 6];` 展示了如何将这两个方法组合起来，从字符串内部提取子字符串。首先使用 `substringFromIndex:` 方法从索引号 8 提取字符到字符串末尾；然后将 `substringToIndex:` 应用于结果以获取前六个字符。最终结果是一个表示原始字符串中字符范围 (8, 6) 的子字符串。

`substringWithRange:` 方法在一步内完成我们刚才在两步中所做的事：它接受一个范围并返回指定范围中的字符。特殊函数

```
NSMakeRange (8, 6)
```

根据其参数创建一个范围并返回结果。这作为参数传递给 `substringWithRange:` 方法。

要在另一个字符串中定位一个字符串，可以使用 `rangeOfString:` 方法。如果指定的字符串在接收者中被找到，返回的范围精确指定了它在字符串中的位置。但是，如果未找到字符串，返回的范围的 location 成员将被设置为 `NSNotFound`。

因此，语句

```
subRange = [str1 rangeOfString: @"a string A"];
```

将该方法返回的 `NSRange` 结构赋给 `NSRange` 变量 `subRange`。请务必注意，`subRange` 不是对象变量，而是结构变量（程序中 `subRange` 的声明也不包含星号）。可以使用结构成员运算符点号 (.) 检索其成员。因此，表达式 `subRange.location` 给出结构的 location 成员的值，`subRange.length` 给出 length 成员。这些值被传递给 `NSLog` 函数以供显示。

### 可变字符串

`NSMutableString` 类可用于创建其字符可以更改的字符串对象。因为这个类是 `NSString` 的子类，所以所有 `NSString` 的方法也可以使用。

当我们谈论可变与不可变字符串对象时，我们指的是更改字符串中的实际字符。可变或不可变字符串对象在程序执行期间始终可以设置为完全不同的字符串对象。例如，考虑以下内容：

```
str1 = @"this is a string";
```

```
str1 = [str1 substringFromIndex: 5];
```

在这种情况下，`str1` 首先被设置为常量字符串对象。稍后在程序中，它被设置为子字符串。在这种情况下，`str1` 可以声明为可变或不可变字符串对象。请务必理解这一点。

程序 15.5 展示了在程序中使用可变字符串的一些方法。

### 程序 15.5

```
// Basic String Operations - Mutable Strings

#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *str1 = @"This is string A";
    NSString *search, *replace;
    NSMutableString *mstr;
    NSRange substr;

    // Create immutable string from nonmutable
    mstr = [NSMutableString stringWithString: str1];
    NSLog (@"%@", mstr);

    // Insert characters
    [mstr insertString: @" mutable" atIndex: 7];
    NSLog (@"%@", mstr);

    // Effective concatenation if insert at end
    [mstr insertString: @" and string B" atIndex: [mstr length]];
    NSLog (@"%@", mstr);

    // Or can use appendString directly
    [mstr appendString: @" and string C"];
    NSLog (@"%@", mstr);

    // Delete substring based on range
    [mstr deleteCharactersInRange: NSMakeRange (16, 13)];
    NSLog (@"%@", mstr);

    // Find range first and then use it for deletion
    substr = [mstr rangeOfString: @"string B and "];
    if (substr.location != NSNotFound) {
        [mstr deleteCharactersInRange: substr];
        NSLog (@"%@", mstr);
    }

    // Set the mutable string directly
    [mstr setString: @"This is string A"];
    NSLog (@"%@", mstr);

    // Now let's replace a range of chars with another
    [mstr replaceCharactersInRange: NSMakeRange(8, 8)
                 withString: @"a mutable string"];
    NSLog (@"%@", mstr);

    // Search and replace
    search = @"This is";
    replace = @"An example of";
    substr = [mstr rangeOfString: search];
    if (substr.location != NSNotFound) {
        [mstr replaceCharactersInRange: substr
                 withString: replace];
        NSLog (@"%@", mstr);
    }

    // Search and replace all occurrences
    search = @"a";
    replace = @"X";
    substr = [mstr rangeOfString: search];
    while (substr.location != NSNotFound) {
        [mstr replaceCharactersInRange: substr
                 withString: replace];
        substr = [mstr rangeOfString: search];
    }
    NSLog (@"%@", mstr);
    [pool drain];
    return 0;
}
```

### 程序 15.5 输出

```
This is string A
This is mutable string A
This is mutable string A and string B
This is mutable string A and string B and string C
This is mutable string A and string B and string C
This is mutable string C
This is string A
This is a mutable string
An example of a mutable string
An exXmple of X mutaXble string
```

### 声明

```
NSMutableString *mstr;
```

声明 `mstr` 为一个保存字符串对象的变量，该对象的内容在程序执行期间可能会更改。该行

### 该行

```
mstr = [NSMutableString stringWithString: str1];
```

将 `mstr` 设置为其内容是 `str1` 中字符副本的字符串对象，即“This is string A”。当将 `stringWithString:` 方法发送给 `NSMutableString` 类时，会返回一个可变字符串对象。当它发送给 `NSString` 类时，如在程序 15.5 中，您会得到一个不可变字符串对象。

`insertString:atIndex:` 方法将指定的字符串插入到接收者的指定索引号处。在此示例中，您使用字符串“string B”插入到从索引号 7 开始的字符串中，即在字符串的第八个字符之前。与不可变字符串对象方法不同，这里不返回任何值，因为接收者被修改了——您可以这样做，因为它是一个可变字符串对象。

`appendString:` 方法使这项任务更加简单。

通过使用 `deleteCharactersInRange:` 方法，您可以从字符串中删除指定数量的字符。范围 (16, 13) 应用于字符串 `This is mutable string A and string B and string C` 时，会删除从索引号 16 开始的 13 个字符（即字符串中的第 17 个字符），也就是“string A”和后面的内容。如图 15.1 所示。

This is mutable string A and string B and string C

![](img/baa6a987bf81f56f303131b940ee64a8_346_0.png)





### 字符串对象

在程序 15.5 的后续行中，`rangeOfString:` 方法被用来演示如何先定位字符串，然后再将其删除。在先验证字符串 @"string @" 确实存在于 mstr 之后，`deleteCharactersInRange:` 方法被用来删除字符，使用 `rangeOfString:` 方法返回的范围作为其参数。

你可以使用 `setString:` 方法直接设置可变字符串对象的内容。在使用此方法将 mstr 设置为字符串 @"This is string @" @"A" 之后，`replaceCharactersInRange:` 方法用另一个字符串替换字符串中的一些字符。字符串的大小不必相同；你可以用大小相等或不相等的另一个字符串来替换一个字符串。因此，在语句 [mstr replaceCharactersInRange: NSMakeRange(8, 0) withString: @"a mutable string"];

中，8 个字符 @"string @" @"A" 被 16 个字符 @"a mutable string" 替换。程序示例的其余行展示了如何执行查找和替换。首先，你在字符串 mstr 中定位字符串 @"This is @"，该字符串包含所有 @"a" 的出现。接下来，程序设置一个循环来说明如何实现查找并替换所有操作。查找字符串设置为 @"a"，替换字符串设置为 @"ax"。如果替换字符串也包含查找字符串（例如，考虑将字符串 @"a" 替换为字符串 @"ax"），你将陷入无限循环。

其次，如果替换字符串为空（即，它不包含任何字符），则实际上会删除所有查找字符串的出现。空常量字符串对象由一对相邻的引号指定，中间没有空格：replace: @"";。

当然，如果你只是想删除一个字符串的出现，可以改用 `deleteCharactersInRange:` 方法，就像你之前看到的那样。

最后，NSString 类还包含一个名为 `replaceOccurrencesOfString:withString:options:range:` 的方法，你可以使用它对字符串执行查找并替换所有操作。事实上，你可以用这条单独的语句替换程序 15.5 中的整个循环：

```
[mstr replaceOccurrencesOfString: search
withString: replace
options: nil
range: NSMakeRange (0, [mstr length]));
```

这能达到相同的结果，并避免无限循环的潜在风险，因为该方法防止此类情况发生。

### 所有这些对象都去哪里了？

程序 15.4 和 15.5 涉及各种 `NSString` 和 `NSMutableString` 方法和返回。如本章开头所讨论，你不负责释放这些对象使用的内存；对象的创建者负责。推测，创建者已将所有这些对象添加到自动释放池中，并且当池被释放时，对象将被释放。但是，请注意，如果你正在开发一个创建大量临时对象的程序，这些对象使用的内存可能会累积。在这种情况下，你可能需要采用不同的策略，以允许在程序执行期间（而不仅仅是在结束时）释放内存。第 17 章描述了这一概念。目前，只需意识到这些对象占用内存，并且随着程序的执行，内存可能会扩展。

`NSString` 类包含 100 多个可用于处理不可变字符串对象的方法。表 15.2 总结了一些更常用的方法，表 15.3 列出了 `NSMutableString` 类提供的一些其他方法。其他一些 `NSString` 方法（例如，使用路径名和将文件内容读入字符串）将在本书余下部分向你介绍。

在表 15.2、15.3 和 15.4 中，`url` 是一个指定文件路径的 `NSURL` 对象，`nstring` 是一个 `NSString` 对象，`i` 是一个表示字符串中有效字符编号的 `NSUInteger` 值，`enc` 是一个指定字符编码的 `NSStringEncoding` 对象，`err` 是一个描述发生错误（如果有）的 `NSError` 对象，`size` 和 `opts` 是 `NSUInteger`，而 `range` 是一个表示字符串中有效字符范围的 `NSRange` 对象。

### 表 15.2 常用 NSString 方法

| 方法 | 描述 |
| :--- | :--- |
| `+(id) stringWithContentsOfFile: path encoding: enc error: err` | 创建一个新字符串并将其设置为由 *路径* 指定的文件的内容，使用字符编码 *编码*，如果 *错误* 非空则返回错误 |
| `+(id) stringWithContentsOfURL: url encoding: enc error: err` | 创建一个新字符串并将其设置为 *URL* 的内容，使用字符编码 *编码*，如果 *错误* 非空则返回错误 |
| `+(id) string` | 创建一个新的空字符串 |
| `+(id) stringWithString: nstring` | 创建一个新字符串，并将其设置为 *nstring* |
| `-(id) initWithString: nstring` | 将新分配的字符串设置为 *nstring* |
| `-(id) initWithContentsOfFile: path encoding: enc error: err` | 将字符串设置为由 *路径* 指定的文件的内容 |
| `-(id) initWithContentsOfURL: url encoding: enc error: err` | 将字符串设置为 `url` (`NSURL *`) `url` 的内容，使用字符编码 `enc`，如果 `err` 非空则返回错误 |
| `-(NSUInteger) length` | 返回字符串中的字符数 |
| `-(unichar) characterAtIndex: i` | 返回索引 `i` 处的 Unicode 字符 |
| `-(NSString *) substringFromIndex: i` | 返回从索引 `i` 处的字符到结尾的子字符串 |
| `-(NSString *) substringWithRange: range` | 根据指定范围返回子字符串 |
| `-(NSString *) substringToIndex: i` | 返回从字符串开头到索引 `i` 处的字符的子字符串 |
| `-(NSComparator *) caseInsensitiveCompare: nstring` | 比较两个字符串，忽略大小写 |
| `-(NSComparator *) compare: nstring` | 比较两个字符串 |
| `-(BOOL) hasPrefix: nstring` | 测试字符串是否以 `nstring` 开头 |
| `-(BOOL) hasSuffix: nstring` | 测试字符串是否以 `nstring` 结尾 |
| `-(BOOL) isEqualToString: nstring` | 测试两个字符串是否相等 |
| `-(NSString *) capitalizedString` | 返回一个字符串，其中每个单词的首字母大写（并且每个单词的其余字母转换为小写） |
| `-(NSString *) lowercaseString` | 返回转换为小写的字符串 |
| `-(NSString *) uppercaseString` | 返回转换为大写的字符串 |
| `-(const char *) UTF8String` | 返回转换为 UTF-8 C 风格字符字符串的字符串 |
| `-(double) doubleValue` | 返回转换为双精度浮点数的字符串 |
| `-(float) floatValue` | 返回转换为浮点值的字符串 |
| `-(NSInteger) integerValue` | 返回转换为 `NSInteger` 整数的字符串 |
| `-(int) intValue` | 返回转换为整数的字符串 |

表 15.3 中的方法要么创建，要么修改 NSMutableString 对象。

### 表 15.3 常用 NSMutableString 方法

| 方法 | 描述 |
|---|---|
| + (id) stringWithCapacity: size | 创建一个最初包含 size 个字符的字符串。 |
| - (id) initWithCapacity: size | 用 size 个字符的初始容量初始化字符串。 |
| - (void) setString: nstring | 将字符串设置为 nstring。 |
| - (void) appendString: nstring | 将 nstring 追加到接收者的末尾。 |
| - (void) deleteCharactersInRange: range | 删除指定范围内的字符。 |
| - (void) insertString: nstring atIndex: i | 从索引 i 开始将 nstring 插入到接收者中。 |
| - (void) replaceCharactersInRange: range withString: nstring | 用 nstring 替换指定范围内的字符。 |
| - (void) replaceOccurrencesOfString: nstring1 withString: nstring2 options: opts range: range | 根据选项 opts 替换指定范围内的所有 nstring1 出现项。选项可以包括 NSBackwardsSearch（搜索从范围末尾开始）、NSAnchoredSearch（nstring1 仅从范围开头匹配）、NSLiteralSearch（执行逐字节比较）和 NSCaseInsensitiveSearch 的按位 OR 组合。 |

NSString 对象在本书余下部分被广泛使用。如果你需要将字符串解析为标记，可以查看 Foundation 的 NSString 类。





### 数组对象

Foundation 数组是对象的有序集合。数组中的元素通常属于同一种特定类型，但这不是必须的。正如存在可变字符串和不可变字符串一样，也存在可变数组和不可变数组。不可变数组由 NSArray 类处理，而可变数组由 NSMutableArray 类处理。后者是前者的子类，这意味着它继承其方法。要在程序中使用数组对象，请包含以下行：

```
#import <Foundation/NSArray.h>
```

程序 15.6 设置一个数组来存储一年中的月份名称，然后将其打印。

### 程序 15.6

```
#import <stdio.h>
#import <Foundation/NSObject.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[]) {
    int     i;
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    // Create an array to contain the month names

    NSArray *monthNames = [NSArray arrayWithObjects:
                   @"January", @"February", @"March", @"April",
                   @"May", @"June", @"July", @"August", @"September",
                   @"October", @"November", @"December", nil ];

    // Now list all the elements in the array

    NSLog (@"Month   Name");
    NSLog (@"=====   =====");

    for (i = 0; i < 12; ++i)
        NSLog (@"%2i   %@", i + 1, [monthNames objectAtIndex: i]);

    [pool drain];

    return 0;
}
```

### 程序 15.6 输出

| 月份 | 名称 |
|-------|------|
| 1 | 一月 |
| 2 | 二月 |
| 3 | 三月 |
| 4 | 四月 |
| 5 | 五月 |
| 6 | 六月 |
| 7 | 七月 |
| 8 | 八月 |
| 9 | 九月 |
| 10 | 十月 |
| 11 | 十一月 |
| 12 | 十二月 |

你可以使用类方法 `arrayWithObjects:` 创建一个以对象列表为元素的数组。在这种情况下，对象按顺序列出并用逗号分隔。这是可接受可变数量参数的方法使用的特殊语法。要标记列表的末尾，必须将 `nil` 指定为列表中的最后一个值——它实际上并未存储在数组内部。

在程序 15.6 中，`monthNames` 被设置为 `arrayWithObjects:` 参数指定的 12 个字符串值。

数组中的元素通过其索引号进行标识。与 `NSString` 对象类似，索引从零开始。因此，包含 12 个元素的数组的有效索引号为 0–11。要使用索引号检索数组中的元素，请使用 `objectAtIndex:` 方法。

该程序仅执行一个 `for` 循环，使用 `objectAtIndex:` 方法从数组中提取每个元素。每个检索到的元素都转换为 `C` 字符串，然后使用 `printf` 显示。

程序 15.7 生成一个质数表。因为你将在生成质数时将其添加到数组中，所以需要可变数组。`NSMutableArray` 类 `primes` 使用 `arrayWithCapacity:` 方法分配。你给出的参数 20 指定了数组的初始容量；可变数组的容量会在程序运行时根据需要自动增加。

尽管质数是整数，但你不能直接将 `int` 值存储在数组中。你的数组只能保存对象。因此，你需要将 `NSNumber` 整数对象存储在 `primes` 数组中。

### 程序 15.7

```
#import <Foundation/NSObject.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSValue.h>

#define MAXPRIME  50

int main (int argc, char *argv[])
{
    int     i, p, prevPrime;
    BOOL    isPrime;
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    // Create an array to store the prime numbers
    NSMutableArray  *primes =
        [[NSMutableArray arrayWithCapacity: 20] retain];

    // Store the first two primes (2 and 3) into the array
    [primes addObject: [NSNumber numberWithInteger: 2]];
    [primes addObject: [NSNumber numberWithInteger: 3]];

    // Calculate the remaining primes
    for (p = 5; p <= MAXPRIME; p += 2) {
        // we are testing to see if p is prime
        isPrime = YES;

        i = 1;
        do {
            prevPrime = [[primes objectAtIndex: i] integerValue];

            if (p % prevPrime == 0)
                isPrime = NO;
            ++i;
        } while (isPrime == YES && p / prevPrime >= prevPrime);

        if (isPrime)
            [primes addObject: [NSNumber numberWithInteger: p]];
    }

    // Display the results
    for (i = 0; i < [primes count]; ++i)
        NSLog (@"%11ld", [long] [[primes objectAtIndex: i] integerValue]);

    [pool drain];
    return 0;
}
```

344 第 15 章 数字、字符串和集合

### 程序 15.7 输出

```
2
3
5
7
11
13
17
19
23
29
31
37
41
43
47
```

你将 MAXPRIME 定义为程序要计算的最大质数，在此例中为 50。

分配 primes 数组后，使用以下语句设置数组的前两个元素：

```
[primes addObject: [NSNumber numberWithInteger: 2]];
[primes addObject: [NSNumber numberWithInteger: 3]];
```

addObject: 方法将对象添加到数组末尾。这里你分别添加从整数值 2 和 3 创建的 NSNumber 对象。

程序随后进入一个 for 循环，从 5 开始查找质数，一直增加到 MAXPRIME，中间跳过偶数（p += 2）。

对于每个可能的候选数 p，你想看看它是否能被之前发现的质数整除。如果可以，则它不是质数。作为额外的优化，你只用早于它的质数且不超过其平方根的质数来测试候选数是否能被整除。这是因为如果一个数不是质数，它必须能被小于或等于其平方根的某个质数整除（啊，又回到了高中数学！）。因此，表达式

```
p / prevPrime >= prevPrime
```

仅当 prevPrime 小于 p 的平方根时，该表达式才保持为真。

如果 do-while 循环退出时标志 isPrime 仍等于 YES，则你找到了另一个质数。在这种情况下，候选数 p 被添加到 primes 数组中，执行继续。

这里关于程序效率的一点评论：用于处理数组的 Foundation 类提供了许多便利。然而，在使用复杂算法操作大型数字数组的情况下，学习使用语言提供的较低级别的数组结构来执行此类任务可能更高效，无论是内存使用还是执行速度方面。有关更多信息，请参阅第 13 章中标题为“数组”的部分。

### 制作通讯录

让我们看一个示例，该示例通过创建通讯录来开始结合你迄今所学的大量内容。你的通讯录将包含地址卡。为了简单起见，你的地址卡将仅包含一个人的姓名和电子邮件地址。将此概念扩展到其他信息（例如地址和电话号码）是简单的，但我们将此作为本章末尾的练习留给你。

* Mac OS X 提供了一个完整的通讯录框架，用于处理通讯录，提供了极其强大的功能。

### 创建地址卡

我们首先定义一个名为 AddressCard 的新类。你希望能够创建新地址卡、设置其姓名和电子邮件字段、检索这些字段并打印卡片。在图形环境中，你可以使用 Application Kit 框架提供的一些好例程将卡片绘制在屏幕上。但这里你坚持使用简单的控制台界面来显示地址卡。

程序 15.8 显示了新 AddressCard 类的接口文件。我们暂时不合成访问器方法；自己编写它们能提供宝贵的教训。

### 程序 15.8 接口文件 AddressCard.h

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>

@interface AddressCard: NSObject
{
    NSString *name;
    NSString *email;
}

-(void) setName: (NSString *) theName;
-(void) setEmail: (NSString *) theEmail;

-(NSString *) name;
-(NSString *) email;

-(void) print;

@end
```




这很直接，程序15.8中的实现文件也是如此。

### 程序 15.8 实现文件 AddressCard.m

```
#import "AddressCard.h"

@implementation AddressCard

-(void) setName: (NSString *) theName
{
    name = [[NSString alloc] initWithString: theName];
}

-(void) setEmail: (NSString *) theEmail
{
    email = [[NSString alloc] initWithString: theEmail];
}

-(NSString *) name
{
    return name;
}

-(NSString *) email
{
    return email;
}

-(void) print
{
    NSLog (@"********************");
    NSLog (@"  %-31s %@", [name UTF8String]);
    NSLog (@"  %-31s %@", [email UTF8String]);
    NSLog (@"********************");
    NSLog (@"");
    NSLog (@"");
    NSLog (@"  O             O");
    NSLog (@"");
}

@end
```

你可以让 setName: 和 setEmail: 方法将对象直接存储在各自的实例变量中，方法定义如下：

```
-(void) setName: (NSString *) theName
{
    name = theName;
}
```

```
- (void) setEmail: (NSString *) theEmail
{
    email = theEmail;
}
```

但是 AddressCard 对象不会拥有其成员对象。我们在第8章“继承”中讨论过对象获取所有权的动机，当时是关于 Rectangle 类拥有其 origin 对象。

以如下方式定义这两种方法也是一种错误的方法，因为 AddressCard 方法仍然不会拥有其 name 和 email 对象——NSString 会拥有它们：

```
- (void) setName: (NSString *) theName
{
    name = [NSString stringWithString: theName];
}
```

```
- (void) setEmail: (NSString *) theEmail
{
    email = [NSString stringWithString: theEmail];
}
```

回到程序15.8，print 方法试图以类似索引卡（还记得那些吗？）的格式向用户展示一个漂亮的地址卡片显示。NSLog 的 %-31s 格式说明符用于在31个字符的字段宽度内左对齐显示 UTF8 C 字符串。这确保了地址卡片的右边缘在输出中对齐。在本示例中，它仅出于美观原因使用。

有了 AddressCard 类，你可以编写一个测试程序来创建地址卡片、设置其值并显示它（参见程序15.8）。

### 程序 15.8 测试程序

```
#import "AddressCard.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jlewis377@mac.com";
    AddressCard *card1 = [[AddressCard alloc] init];
```

### 第 15 章 数字、字符串和集合

```
[card1 setName: aName];
[card1 setEmail: aEmail];

[card1 print];

[card1 release];
[pool drain];
return 0;
}
```

### 程序 15.8 输出

![](img/baa6a987bf81f56f303131b940ee64a8_358_0.png)

在这个程序中，行
[card1 release];
用于释放地址卡片使用的内存。你应该从之前的讨论中意识到，以这种方式释放 AddressCard 对象不会同时释放你为其 name 和 email 成员分配的内存。为了使 AddressCard 没有内存泄漏，你需要重写 dealloc 方法，以便在释放 AddressCard 对象的内存时释放这些成员。

这是你 AddressCard 类的 dealloc 方法：

```
-(void) dealloc
{
    [name release];
    [email release];
    [super dealloc];
}
```

dealloc 方法必须在使用 super 销毁对象本身之前释放其自身的实例变量！这是因为对象在被释放后不再有效。

为了使你的 AddressCard 没有内存泄漏，你还必须修改 setName: 和 setEmail: 方法，以释放存储在各自实例变量中的对象所使用的内存。如果有人更改卡片上的名称，你需要在用新名称替换之前释放旧名称占用的内存。同样，对于电子邮件地址，你必须在用新地址替换之前释放其使用的内存。

这些是新的 setName: 和 setEmail: 方法，它们确保我们有一个正确处理内存管理的类：

```
- (void) setName: (NSString *) theName
{
    [name release];
    name = [[NSString alloc] initWithString: theName];
}
```

```
- (void) setEmail: (NSString *) theEmail
{
    [email release];
    email = [[NSString alloc] initWithString: theEmail];
}
```

你可以向 nil 对象发送消息；因此，即使 name 或 email 之前未设置，以下消息表达式也是可以的：

- [name release];
- 和
- [email release];

### 合成的 AddressCard 方法

现在我们已经讨论了编写访问器方法 setName: 和 setEmail: 的正确方法，并且你理解了重要原则，我们可以回过头来让系统为你生成访问器方法。考虑 AddressCard 接口文件的第二个版本：

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>

@interface AddressCard: NSObject
{
    NSString    *name,
                *email;
}
```

```
@property (copy, nonatomic) NSString *name, *email;

- (void) print;

end
```

下面这行

```
@property (copy, nonatomic) NSString *name, *email;
```

列出了属性的 copy 和 nonatomic 特性。copy 特性表示在 setter 方法中对实例变量进行副本，就像你在编写的版本中所做的那样。默认操作不是制作副本，而是执行简单的赋值（即默认属性 assign），这是我们最近讨论过的一种错误方法。nonatomic 特性指定 getter 方法在返回值之前不应保留或自动释放实例变量。第18章将更详细地讨论此主题。程序15.9 是新的 AddressCard 实现文件，它指定访问器方法是合成的。

### 程序 15.9 带有合成方法的实现文件 AddressCard.m

```
#import "AddressCard.h"
@implementation AddressCard
@synthesize name, email;
-(void) print
{
    NSLog (@".......................");
    NSLog (@"");
    NSLog (@" %-2s %@", [name UTF8String]);
    NSLog (@" %-2s %@", [email UTF8String]);
    NSLog (@"");
    NSLog (@" %-2s %@", @"Name:", name);
    NSLog (@" %-2s %@", @"Email:", email);
    NSLog (@"");
    NSLog (@" %-2s %@", @" ", @" ");
    NSLog (@".......................");
}
@end
```

我们将验证带有合成访问器方法的新 AddressCard 定义是否与程序15.9中显示的测试程序配合使用，作为练习留给你。

现在让我们向你的 AddressCard 类添加另一个方法。你可能希望用一次调用同时设置卡片的名称和电子邮件字段。为此，添加一个新方法 setName:andEmail:。新方法如下所示：

```
-(void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    self.name = theName;
    self.email = theEmail;
}
```

- 你可能还需要一个 initWithName:andEmail: 初始化方法，但我们在这里不展示它。

通过依赖合成的 setter 方法来设置适当的实例变量（而不是在方法内部直接设置它们），你增加了一层抽象，因此使程序对其内部数据结构稍微更独立一些。你还利用了合成方法的属性，在这种情况下，它会复制而不是赋值给实例变量。程序15.9 测试你的新方法。

### 程序 15.9 测试程序

```
#import <Foundation/Foundation.h>
#import "AddressCard.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jwk337@axlc.com";
    NSString *aMail = @"Tony Iommi";
    NSString *aWeb = @"www.tonyiommi@techfitness.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];

    [card1 setName: aName andEmail: aEmail];
    [card2 setName: aName andEmail: bEmail];

    [card1 print];
    [card2 print];
    [card1 release];
    [card2 release];
    [pool drain];

    return 0;
}
```

### 程序 15.9 输出

```
Julia Kochan
jwk337@axlc.com

0   0
```




## 352 第 15 章 数字、字符串和集合

![](img/baa6a987bf81f56f303131b940ee64a8_362_0.png)

你的 AddressCard 类似乎工作正常。如果你想处理大量的 AddressCard 呢？将它们收集在一起是有意义的，而这正是你通过定义一个名为 AddressBook 的新类所要做的。AddressBook 类将存储地址簿的名称和一组 AddressCard，你将把它们存储在一个数组对象中。首先，你将能够创建一个新地址簿，向其中添加新的地址卡，找出其中有多少个条目，并列出其内容。稍后，你将希望能够搜索地址簿、删除条目、可能编辑现有条目、对其排序，甚至复制其内容。

让我们从一个简单的接口文件开始（参见 程序 15.10）。

## 程序 15.10 AddressBook.h 接口文件

```
#import <Foundation/NSArray.h>
#import "AddressCard.h"

@interface AddressBook: NSObject
{
    NSString        *bookName;
    NSMutableArray  *book;
}

-(id) initWithName: (NSString *) name;
-(void) addCard: (AddressCard *) theCard;
-(int) entries;
-(void) list;
-(void) dealloc;
@end
```

initWithName: 方法设置用于保存地址卡的初始数组并存储簿的名称，而 addCard: 方法将一个 AddressCard 添加到簿中。entries 方法报告你簿中地址卡的数量，而 list: 方法给出其全部内容的简洁列表。程序 15.10 显示了你地址簿类的实现文件。

## 程序 15.10 AddressBook.m 实现文件

```
#import "AddressBook.h"

@implementation AddressBook;

// set up the AddressBook's name and an empty book
-(id) initWithName: (NSString *) name
{
  self = [super init];

  if (self) {
    bookName = [[NSString alloc] initWithString: name];
    book = [[NSMutableArray alloc] init];
  }

  return self;
}

-(void) addCard: (AddressCard *) theCard
{
  [book addObject: theCard];
}

-(int) entries
{
  return [book count];
}

-(void) list
{
  NSLog(@"=========== Contents of: %@ ===========", bookName);

  for ( AddressCard *theCard in book )
    NSLog(@"%-20s %-12s", [theCard.name UTF8String],
          [theCard.email UTF8String]);

  NSLog(@"============================================");
}

-(void) dealloc
{
  [bookName release];
  [book release];
  [super dealloc];
}

@end
```

initWithName: 方法首先调用超类的 init 方法以执行其初始化。接下来，它创建一个字符串对象（使用 alloc 以便拥有它），并将其设置为作为 name 传入的地址簿名称。随后是分配和初始化一个空的可变数组，该数组存储在实例变量 book 中。

你定义 initWithName: 返回一个 id 对象，而不是 AddressBook 对象。如果 AddressBook 被子类化，传递给 initWithName: 的参数不是 AddressBook 对象；其类型是子类的类型。出于这个原因，你将返回类型定义为通用对象类型。

还要注意，在 initWithName: 中，你通过使用 alloc 获取 bookName 和 book 实例变量的所有权。例如，如果你使用 NSMutableArray 的 array 方法为 book 创建数组，如

```
book = [NSMutableArray array];
```

你仍然不是 book 数组的所有者；NSMutableArray 将拥有它。因此，当你释放 AddressBook 对象的内存时，你将无法释放其内存。

addCard: 方法将作为其参数给出的 AddressCard 对象添加到地址簿中。

count 方法给出数组中的元素数量。entries 方法使用此方法来返回存储在地址簿中的地址卡数量。

### 快速枚举

list 方法的 for 循环展示了你之前未见过的一种结构：

```
for ( AddressCard *theCard in book )
    NSLog(@"%@ - %@", [theCard.name UTF8String], [theCard.email UTF8String]);
```

这使用了一种称为快速枚举的技术来遍历地址簿中的每个元素。语法足够简单。你定义一个变量，它将依次保存数组中的每个元素（AddressCard *theCard）。随后跟上关键字 in，然后列出数组的名称。当 for 循环执行时，它将数组的第一个元素分配给指定变量，然后执行循环体。接着，它将数组的第二个元素分配给变量并执行循环体。这会按顺序继续，直到数组的所有元素都分配给变量，并且每次都执行了循环体。

请注意，如果 theCard 之前已定义为 AddressCard 对象，则 for 循环将更简单地变成这样：

```
for ( theCard in book )
    ...
```

程序 15.10 是你新 AddressBook 类的测试程序。

## 程序 15.10 测试程序

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"julia@thirdfloor.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.iannino@techfitness.com";
    NSString *cName = @"Stephen Kochan";
    NSString *cEmail = @"steve@classroomM.com";
    NSString *dName = @"Julie Baker";
    NSString *dEmail = @"jbaker@kochan-wood.com";
    NSString *eName = @"Julie Baker";
    NSString *eEmail = @"jbaker@kochan-wood.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];
    AddressCard *card5 = [[AddressCard alloc] init];

    AddressBook *myBook = [[AddressBook alloc] init];

    // First set up four address cards
    [card1 setName: aName andEmail: aEmail];
    [card2 setName: bName andEmail: bEmail];
    [card3 setName: cName andEmail: cEmail];
    [card4 setName: dName andEmail: dEmail];

    // Now initialize the address book
    myBook = [myBook initWithName: @"Linda's Address Book"];
    NSLog (@"Entries in address book after creation: %i",
           [myBook entries]);

    // Add some cards to the address book
    [myBook addCard: card1];
    [myBook addCard: card2];
    [myBook addCard: card3];
    [myBook addCard: card4];
    NSLog (@"Entries in address book after adding cards: %i",
           [myBook entries]);

    // List all the entries in the book now
    [myBook list];

    [card1 release];
    [card2 release];
    [card3 release];
    [card4 release];
    [myBook release];
    [pool drain];

    return 0;
}
```

## 程序 15.10 输出

```
Entries in address book after creation: 0
Entries in address book after adding cards: 4

================= Contents of: Linda's Address Book =================
Julia Kochan                jewell337@aol.com
Tony Iannino                tony_iannis@techfitness.com
Stephen Kochan              steve@kochan-wood.com
Mike Baker                  mikesbaker@wood.com
===================================================================
```

该程序设置四个地址卡，然后创建一个名为 Linda's Address Book 的新地址簿。然后使用 addCard: 方法将四张卡添加到地址簿中，并使用 list 方法列出内容并验证地址簿的内容。

### 在地址簿中查找某人

当你拥有一个大型地址簿时，每次想要查找某人时，你都不希望列出其完整内容。因此，添加一个方法来为你完成这项工作是有意义的。让我们将该方法命名为 lookup:，并让它将要查找的名称作为其参数。该方法将搜索地址簿以查找匹配项（不区分大小写），如果找到，则返回匹配的条目。如果名称不在电话簿中，则让它返回 nil。

以下是新的 lookup: 方法：

```
// lookup address card by name – assumes an exact match
- (AddressCard *) lookup: (NSString *) theName
{
```





for ( AddressCard *nextCard in book )
    if ( [[nextCard name] caseInsensitiveCompare: theName] == NSOrderedSame )
        return nextCard;
return nil;
}

如果将此方法的声明放在接口文件中，定义放在实现文件中，则可以编写测试程序来试用新方法。程序 15.11 展示了这样的程序，其输出紧随其后。

## 程序 15.11 测试程序

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jwolfe3173@aol.com";
    NSString *bName = @"Tony Ianno";
    NSString *bEmail = @"tony.lamiano@techfitness.com";
    NSString *cName = @"Steve Kochan";
    NSString *cEmail = @"stevekocham@wood.com";
    NSString *dName = @"Jamie Baker";
    NSString *dEmail = @"jbaker@wood.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];

    AddressBook *myBook = [AddressBook alloc];
    AddressCard *myCard;

    // First set up our four address cards
    [card1 setName: aName andEmail: aEmail];
    [card2 setName: aName andEmail: aEmail];
    [card3 setName: aName andEmail: aEmail];
    [card4 setName: aName andEmail: aEmail];

    myBook = [myBook initWithName: @"Linda's Address Book"];

    // Add some cards to the address book
    [myBook addCard: card1];
    [myBook addCard: card2];
    [myBook addCard: card3];
    [myBook addCard: card4];

    // Look up a person by name
    NSLog (@"Stephen Kochan");
    myCard = [myBook lookup: @"stephen kochan"];

    if (myCard == nil)
        [myCard print];
    else
        NSLog (@"not found");

    // Try another lookup
    NSLog (@"Lookup: Haibo Zhang");
    myCard = [myBook lookup: @"Haibo Zhang"];

    if (myCard == nil)
        [myCard print];
    else
        NSLog (@"not found");

    [card1 release];
    [card2 release];
    [card3 release];
    [card4 release];
    [myBook release];

    [pool drain];

    return 0;
}
```

## 程序 15.11 输出

查找: Stephen Kochan

![](img/baa6a987bf81f56f303131b940ee64a8_368_0.png)

查找: Haibo Zhang
未找到！

当查找方法在地址簿中找到 Stephen Kochan 时（利用了不区分大小写的匹配这一事实），该方法将生成的地址卡交给 addressCard 的 print 方法进行显示。在第二次查找的情况下，名字 Haibo Zhang 未被找到。

此查找消息非常原始，因为它需要找到整个名字的精确匹配。更好的方法应能执行部分匹配并处理多个匹配项。例如，消息表达式

```
[myBook lookup: @"steve"]
```

可以匹配 "Steve Kochan"、"Fred Stevens" 和 "steve levy" 的条目。由于会存在多个匹配项，一个好的方法可能是创建一个包含所有匹配项的数组，并将该数组返回给方法调用者（参见本章末尾的练习 2），如下所示：

```
matches = [myBook lookup: @"steve"];
```

### 从地址簿中删除某人

没有删除条目功能的地址簿管理器是不完整的，即使它允许添加条目。你可以创建一个 removeCard: 方法来从地址簿中删除特定的 AddressCard。另一种可能性是创建一个 remove: 方法，根据姓名删除某人（参见本章末尾的练习 6）。

由于你对接口文件做了一些更改，程序 15.12 再次展示了它，其中包含新的 removeCard: 方法。其后是新的 removeCard: 方法。

## 程序 15.12 AddressBook.h 接口文件

```
#import "Foundation/NSArray.h"
#import "AddressCard.h"

@interface AddressBook: NSObject
{
    NSString        *bookName;
    NSMutableArray  *book;
}

-(AddressBook *) initWithName: (NSString *) name;

-(void) addCard: (AddressCard *) theCard;
-(void) removeCard: (AddressCard *) theCard;

-(AddressCard *) lookup: (NSString *) theName;
-(int) entries;
-(void) list;

@end
```

360 第 15 章 数字、字符串和集合

下面是新的 removeCard 方法：

```
-(void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}
```

就被视为相同对象的目的而言，我们使用的是内存中相同位置的概念。因此，removeObjectIdenticalTo: 方法不认为两个包含相同信息但位于内存不同位置的地址卡是相同的（例如，如果你复制了一个 AddressCard，就可能发生这种情况）。

顺便说一句，removeObjectIdenticalTo: 方法会删除所有与其参数相同的对象。然而，只有当你的数组中存在同一对象的多个实例时，这才是个问题。

你可以采用更复杂的方法来处理相等对象：使用 removeObject: 方法，然后为自己的类编写 isEqual: 方法来测试两个对象是否相等。如果使用 removeObject:，系统会自动为数组中的每个元素调用 isEqual: 方法，并传入两个元素进行比较。在此例中，由于你的地址簿包含 AddressCard 对象作为其元素，你需要向该类添加一个 isEqual: 方法（你将覆盖该类从 NSObject 继承的方法）。然后该方法可以自行决定如何判断相等性。比较两个对应的姓名和电子邮件是合理的。如果两者都相等，则可以从方法中返回 YES；否则，返回 NO。你的方法可能如下所示：

```
-(BOOL) isEqual: (AddressCard *) theCard
{
    if ([name isEqualToString: theCard.name] == YES &&
        [email isEqualToString: theCard.email] == YES)
        return YES;
    else
        return NO;
}
```

请注意，其他 NSArray 方法（如 containsObject: 和 indexOfObject:）也依赖这种 isEqual: 策略来判断两个对象是否被视为相等。

程序 15.12 测试新的 removeCard: 方法。

## 程序 15.12 测试程序

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jwolfe1373@aol.com";
    NSString *aInternet = @"www.jewelsofthesea.com";
    NSString *aHome = @"tony_ianninos@techfitness.com";
    NSString *cName = @"Stephen Kochan";
    NSString *cEmail = @"stevekocham@wood.com";
    NSString *cInternet = @"www.classroomM.com";
    NSString *cHome = @"baker";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];

    AddressBook *myBook = [[AddressBook alloc] init];

    // First set up four address cards
    [card1 setName: aName andEmail: aEmail];
    [card2 setName: aName andEmail: aEmail];
    [card3 setName: aName andEmail: aEmail];
    [card4 setName: aName andEmail: aEmail];

    myBook = [myBook initWithName: @"Linda's Address Book"];

    // Add some cards to the address book
    [myBook addCard: card1];
    [myBook addCard: card2];
    [myBook addCard: card3];
    [myBook addCard: card4];

    // Look up a person by name
    NSLog (@"Stephen Kochan");
    myCard = [myBook lookup: @"Stephen Kochan"];

    if (myCard != nil)
        [myCard print];
    else
        NSLog (@"not found");
}
```

第 15 章 数字、字符串和集合

```
// Now remove the entry from the phone book

[myBook removeCard: myCard];
[myBook list]; // verify it's gone

[card1 release];
[card2 release];
[card3 release];
[card4 release];
[myBook release];
[pool drain];

return 0;
}
```

## 程序 15.12 输出

查找: Stephen Kochan

```
Stephen Kochan
steve@kochan-wood.com

0   0
```

```
====== Contents of: Linda's Address Book ======
Julia Kochan jewels337@aol.com
Tony Iammino tony.iammino@techfitness.com
Jamie Baker jbaker@kochan-wood.com
================================================
```

在查找地址簿中的 Stephen Kochan 并确认他存在后，你将生成的 AddressCard 传递给新的 removeCard: 方法将其删除。地址簿的最终列表验证了删除操作。

### 对数组进行排序

如果你的地址簿包含大量条目，按字母顺序排列可能很方便。你可以通过向 AddressBook 类添加排序方法，并利用名为 sortUsingSelector: 的 NSMutableArray 方法来轻松实现。该方法将一个选择器作为其参数，sortUsingSelector: 方法使用该选择器来比较两个元素。数组可以包含任何类型的对象，因此实现排序的唯一方法是



## 第 15 章 数字、字符串和集合

通用排序方法是让你决定数组中的元素是否有序。为此，你必须添加一个方法来比较数组中的两个元素。该方法返回的结果应为 NSComparisonResult 类型。如果你希望排序方法将第一个元素放在数组中第二个元素之前，则应返回 NSOrderedAscending；如果两个元素被视为相等，则返回 NSOrderedSame；如果第一个元素应该在排序后的数组中位于第二个元素之后，则返回 NSOrderedDescending。

首先，下面是 AddressBook 类中的新 sort 方法：

```
- (void) sort
{
    [book sortUsingSelector: @selector(compareNames:)];
}
```

如在第9章“多态、动态类型和动态绑定”中所学，表达式 @selector(compareNames:) 从指定的方法名创建一个类型为 SEL 的选择器；这就是 sortUsingSelector: 用来比较数组中两个元素的方法。当需要进行此类比较时，它会调用指定的方法，将消息发送到数组中的第一个元素（接收器），以便与其参数进行比较。返回值应为 NSComparisonResult 类型，如前所述。

因为你的地址簿中的元素是 AddressCard 对象，所以比较方法必须添加到 AddressCard 类中。你必须回到 AddressCard 类并向其添加 compareNames: 方法。如下所示：

```
// Compare the two names from the specified address card
- (NSComparisonResult) compareNames: (id) element
{
    return [name compare: [element name]];
}
```

因为你正在对地址簿中的两个名称进行字符串比较，所以可以使用 NSString compare: 方法来完成这项工作。

- 一个名为 sortingFunction:context: 的方法允许你使用函数而不是方法来执行比较。

如果你将 sort 方法添加到 AddressBook 类，并将 compareNames: 方法添加到 AddressCard 类，则可以编写一个测试程序来对其进行测试（参见程序 15.13）。

### 程序 15.13 测试程序

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jwj@31337aol.com";
    NSString *aName = @"Tony Iannino";
    NSString *aEmail = @"tony.iannino@techfitness.com";
    NSString *aName = @"Stephen Kochan";
    NSString *aEmail = @"steve@kochan-wood.com";
    NSString *aName = @"Janie Baker";
    NSString *aEmail = @"jbaker@kochan-wood.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];

    AddressBook *myBook = [[AddressBook alloc]];

    // First set up four address cards
    [card1 setName: aName andEmail: aEmail];
    [card2 setName: aName andEmail: aEmail];
    [card3 setName: aName andEmail: aEmail];
    [card4 setName: aName andEmail: aEmail];

    myBook = [myBook initWithName: @"Linda's Address Book"];

    // Add some cards to the address book
    [myBook addCard: card1];
    [myBook addCard: card2];
    [myBook addCard: card3];
    [myBook addCard: card4];

    // List the unsorted book
    [myBook list];

    // Sort it and list it again
[myBook sort];
[myBook list];

[card1 release];
[card2 release];
[card3 release];
[card4 release];
[myBook release];

[pool drain];

return 0;
}
```

### 程序 15.13 输出

```
------------------ Contents of: Linda's Address Book ------------------
Julia Kochan             jwj@31337aol.com
Tony Iannino             tony.iannino@techfitness.com
Stephen Kochan           steve@kochan-wood.com
Dave Baber               daveb@roadrunner.com
------------------------------------------------------------
------------------ Contents of: Linda's Address Book ------------------
Janie Baker              jbaker@kochan-wood.com
Julia Kochan             jwj@31337aol.com
Stephen Kochan           steve@kochan-wood.com
Tony Iannino             tony.iannino@techfitness.com
------------------------------------------------------------
```

请注意，排序是升序的。但是，你可以通过修改 AddressCard 类中的 compareNames: 方法来轻松执行降序排序，以反转返回值的含义。

可用于处理数组对象的方法超过 50 个。表 15.4 和 15.5 分别列出了用于处理不可变数组和可变数组的一些常用方法。因为 NSMutableArray 是 NSArray 的子类，所以前者继承了后者的方法。

在表 15.4 和 15.5 中，obj、obj1 和 obj2 是任意对象；i 是表示数组中有效索引号的 NSUInteger 整数；selector 是类型为 SEL 的选择器对象；size 是 NSUInteger 整数。

### 表 15.4 常用 NSArray 方法

| Method | Description |
| :--- | :--- |
| +(id) arrayWithObjects: obj1, obj2, ... nil | 使用 obj1、obj2、... 作为元素创建一个新数组 |
| -(BOOL) containsObject: obj | 确定数组是否包含 obj（使用 isEqual: 方法） |
| -(NSUInteger) count | 指示数组中的元素数量 |
| -(NSUInteger) indexOfObject: obj | 指定包含 obj 的第一个元素的索引号（使用 isEqual: 方法） |
| -(id) objectAtIndex: i | 指示存储在元素 i 中的对象 |
| -(void) makeObjectsPerformSelector: (SEL) selector | 将 selector 指示的消息发送到数组的每个元素 |
| -(NSArray *) sortedArrayUsingSelector: (SEL) selector | 根据 selector 指定的比较方法对数组进行排序 |
| -(BOOL) writeToFile: path atomically: (BOOL) flag | 将数组写入指定文件，如果 flag 为 YES，则先创建一个临时文件 |

### 表 15.5 常用 NSMutableArray 方法

| Method | Description |
| :--- | :--- |
| +(id) array | 创建一个空数组 |
| +(id) arrayWithCapacity: size | 创建具有指定初始大小的数组 |
| -(id) initWithCapacity: size | 使用指定的初始大小初始化新分配的数组 |
| -(void) addObject: obj | 将 obj 添加到数组末尾 |
| -(void) insertObject: obj atIndex: i | 将 obj 插入到数组的元素 i 中 |
| -(void) replaceObjectAtIndex: i withObject: obj | 使用 obj 替换数组的元素 i |
| -(void) removeObject: obj | 从数组中删除 obj 的所有出现项 |
| -(void) removeObjectAtIndex: i | 从数组中删除元素 i，并将所有从 i+1 到末尾的元素向下移动 |
| -(void) sortUsingSelector: (SEL) selector | 根据 selector 指示的比较方法对数组进行排序 |

## 字典对象

字典是由键-对象对组成的数据集合。就像你在字典中查找单词定义一样，你可以通过键从 Objective-C 字典中获取值（对象）。字典中的键必须是唯一的，并且可以是任何对象类型，尽管它们通常是字符串。与键关联的值也可以是任何对象类型，但不能是 nil。

字典可以是可变的或不可变的；可变字典可以动态添加和删除条目。字典可以根据特定键进行搜索，并且其内容可以枚举。程序 15.14 设置了一个可变字典，用作 Objective-C 术语的术语表，并填充了前三个条目。

要在程序中使用字典，请包含以下行：

### 程序 15.14

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSMutableDictionary.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSMutableDictionary *glossary = [NSMutableDictionary dictionary];

    // Store three entries in the glossary

    [glossary setObject: @"a class defined so other classes can inherit from it"
                 forKey: @"abstract class"];
    [glossary setObject: @"to implement all the methods defined in a protocol"
                 forKey: @"adopt"];
    [glossary setObject: @"a temporary storage area for an object for later use"
                 forKey: @"archiving"];

    // Retrieve and display them

    NSLog (@"abstract class: %@", [glossary objectForKey: @"abstract class"]);
    NSLog (@"adopt: %@", [glossary objectForKey: @"adopt"]);
    NSLog (@"archiving: %@", [glossary objectForKey: @"archiving"]);
}
```



```
[pool drain];
return 0;
}
```

## 程序 15.14 输出

```
abstract class: A class defined so other classes can inherit from it adopt: To implement all the methods defined in a protocol archiving: Storing an object for later use
```

### 表达式

```
(NSMutableDictionary dictionary)
```

creates an empty mutable dictionary You can add key-value pairs to the dictionary using the setObject:forKey: method. After the dictionary has been constructed, you can retrieve the value for a given key using the objectForKey: method. Program 15.14 shows how the three entries in the glossary were retrieved and displayed. In a more practical application, the user would type in the word to define and the program would search the glossary for its definition.

### 枚举字典

Program 15.15 illustrates how a dictionary can be defined with initial key-value pairs using the dictionaryWithObjectsAndKeys: method. An immutable dictionary is created, and the program also shows how a fast enumeration loop can be used to retrieve each element from a dictionary one key at a time. Unlike array objects, dictionary objects are not ordered, so the first key-object pair placed in a dictionary might not be the first key extracted when the dictionary is enumerated.

## 程序 15.15

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSDictionary.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSDictionary *glossary =
        [NSDictionary dictionaryWithObjectsAndKeys:
        @"A class defined so other classes can inherit from it",
        @"abstract class",
        @"To implement all the methods defined in a protocol",
        @"adopt",
        @"Storing an object for later use",
        @"archiving",
        nil];
    // Print all key-value pairs from the dictionary
    for ( NSString *key in glossary )
    NSLog ( @"%@ %@", key, [glossary objectForKey: key] );
    [pool drain];
    return 0;
}
```

## 程序 15.15 输出

```
abstract class: A class defined so other classes can inherit from it adopt: To implement all the methods defined in a protocol archiving: Storing an object for later use
```

The argument to dictionaryWithObjectsAndKeys: is a list of object-key pairs (yes, in that order), each separated by a comma. The list must be terminated with the special nil object.

After the program creates the dictionary, it sets up a loop to enumerate its contents. As noted, the keys are retrieved from the dictionary in turn, in no special order. If you wanted to display the contents of a dictionary in alphabetical order, you could retrieve all the keys from the dictionary, sort them, and then retrieve all the values for those sorted keys in order. The method keysSortedByValueUsingSelector: does half of the work for you, returning the sorted keys in an array based on your sorting criteria.

We have just shown some basic operations with dictionaries here. Tables 15.6 and 15.7 summarize some of the more commonly used methods for working with immutable and mutable dictionaries, respectively. Because NSMutableDictionary is a subset of NSDictionary, it inherits its methods.

In Tables 15.6, 15.7, key, key1, key2, obj1, obj2, and obj3 are any objects, and size is an NSUInteger unsigned integer.

## 表 15.6 常用 NSDictionary 方法

| Method | Description |
| :--- | :--- |
| `+ (id) dictionaryWithObjectsAndKeys: obj1, key1, obj2, key2, ..., nil` | Creates a dictionary with key-object pairs {key1, obj1}, {key2, obj2}, ... |
| `- (id) initWithObjectsAndKeys: obj1, key1, obj2, key2, ..., nil` | Initializes a newly allocated dictionary with key-object pairs {key1, obj1}, {key2, key2}, ... |
| `- (unsigned int) count` | Returns the number of entries in the dictionary |
| `-(NSEnumerator *) keyEnumerator` | Returns an NSEnumerator object for all the keys in the dictionary |
| `-(NSArray *) keysSortedByValueUsingSelector: (SEL) selector` | Returns an array of keys in the dictionary sorted according to the comparison method selector specifies |
| `-(NSEnumerator *) objectEnumerator` | Returns an NSEnumerator object for all the values in the dictionary |
| `-(id) objectForKey: key` | Returns the object for the specified key |

## 表 15.7 常用 NSMutableDictionary 方法

| Method | Description |
| :--- | :--- |
| `+(id) dictionaryWithCapacity: size` | Creates a mutable dictionary with an initial specified size |
| `-(id) initWithCapacity: size` | Initializes a newly allocated dictionary to be of an initial specified size |
| `-(void) removeAllObjects` | Removes all entries from the dictionary |
| `-(void) removeObjectForKey: key` | Removes the entry for the specified key from the dictionary |
| `-(void) setObject: obj forKey: key` | Adds obj to the dictionary for the key key and replaces the value if key already exists |

### 集合对象

A set is a collection of unique objects, and it can be mutable or immutable. Operations include searching, adding, and removing members (mutable sets); comparing two sets; and finding the intersection and union of two sets.

To work with sets in your program, include the following line:

```
#import <Foundation/NSSet.h>
```

Program 15.16 shows some basic operations on sets. Say you wanted to display the contents of your sets several times during execution of the program. You therefore have decided to create a new method called printing. You add the print method to the NSSet class by creating a new category called Printing. NSMutableSet is a subclass of NSSet, so mutable sets can use the new print method as well.

## 程序 15.16

## 第 15 章 数字、字符串和集合

```
#import <Foundation/NSObject.h>
#import <Foundation/NSObject.h>
#import <Foundation/NSValue.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSString.h>

// Create an integer object
#define INTOBJ(v) [NSNumber numberWithInteger: v]

// Add a print method to NSSet with the Printing category
@interface NSSet (Printing);
- (void) print;
@end

@implementation NSSet (Printing);
- (void) print {
    printf ("");
    for (NSNumber * element in self)
        printf (" %li ", (long) [element integerValue]);
    printf ("\n");
}
@end

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSMutableSet *set1 = [NSMutableSet setWithObjects:
        INTOBJ(1), INTOBJ(3), INTOBJ(5),
        INTOBJ(10), INTOBJ(10), nil];
    NSSet *set2 = [NSSet setWithObjects:
        INTOBJ(5), INTOBJ(100), INTOBJ(3), INTOBJ(5), nil];
    NSSet *set3 = [NSSet setWithObjects:
        INTOBJ(12), INTOBJ(200), INTOBJ(3), nil];
    NSLog(@"set1: ");
    [set1 print];
    NSLog(@"set2: ");
    [set2 print];

    // Equality test
    if ([set1 isEqualToSet: set2] == NO)
        NSLog(@"set1 equals set2;");
    else
        NSLog(@"set1 is not equal to set2");

    // Membership test
    if ([set1 containsObject: INTOBJ(10)] == YES)
        NSLog(@"set1 contains object 10;");
    else
        NSLog(@"set1 does not contain 10");

    if ([set2 containsObject: INTOBJ(10)] == YES)
        NSLog(@"set2 contains object 10;");
    else
        NSLog(@"set2 does not contain 10");

    // add and remove objects from mutable set set1
    [set1 addObject: INTOBJ(4)];
    [set1 removeObject: INTOBJ(10)];
    NSLog(@"set1 after adding 4 and removing 10: ");
    [set1 print];

    // get intersection of two sets
    [set1 intersectSet: set2];
    NSLog(@"set1 intersect set2: ");
    [set1 print];

    // union of two sets
    [set1 unionSet: set1];
    NSLog(@"set1 union set3: ");
    [set1 print];

    [pool drain];
    return 0;
}
```

## 程序 15.16 输出

```
set1:
{ 10 1 5 }
set2:
{ 100 -3 5 }
set1 is not equal to set2
set2 does not contain 10
set1 after adding 4 and removing 10:
{ 1 5 4 }
set1 intersect set2:
{ 3 5 }
set1 union set3:
{ 12 3 5 200 }
```

The print method uses the fast enumeration technique previously described to retrieve each element from the set. You also defined a macro called FOREACH to create an object from an integer value. This enables you to make your program more concise and saves some unnecessary typing. Of course, your print method is not that general because it works only with sets that have integer members in them. But it's a good reminder here of how to add methods to a class through a category. (Note that the C library's printf routine is used in the print method to display the elements of each set on a single line.)
setWithObjects: creates a new set from a nil-terminated list of objects. After creating three sets, the program displays the first two using your new print method. The isEqualToSet: method then tests whether set1 is equal to set2—it isn't.

The containsObject: method sees first whether the integer 10 is in set1 and then whether it is in set2. The Boolean values the method returns verify that it is in the first set, not in the second.

The program next uses the addObject: and removeObject: methods to add and remove 4 and 10 from set1, respectively. Displaying the contents of the set verifies that the operations were successful.

You can use the intersect: and union: methods to calculate the intersection and union of two sets. In both cases, the result of the operation replaces the receiver of the message.

The Foundation framework also provides a class called NSCountedSet. These sets can represent more than one occurrence of the same object; however, instead of the object appearing multiple times in the set, a count of the number of times is maintained. So the first time an object is added to the set, its count is 1. Subsequently adding the object to

> "A more general method could invoke each object's description method for displaying each member of the set. That would allow sets containing any types of objects to be displayed in a readable format. Also note that you can display the contents of any collection with a single call to NSLog, using the "print object" format characters "%@"."





## 374 第 15 章 数字、字符串和集合

the set increments the count, whereas removing the object from the set decrements the count. If it reaches zero, the actual object itself is removed from the set. The countForObject: retrieves the count for a specified object in a set.

One application for a counted set might be a word counter application. Each time a word is found in some text, it can be added to the counted set. When the scan of the text is complete, each word can be retrieved from the set along with its count, which indicates the number of times the word appeared in the text.

We have just shown some basic operations with sets. Tables 15.8 and 15.9 summarize commonly used methods for working with immutable and mutable sets, respectively. Because NSMutableSet is a subclass of NSSet, it inherits its methods.

In Tables 15.8 and 15.9, obj1, obj2, and obj3 are any objects; nsset is an NSSet object and nsmutableset is an NSMutableSet object.

| Method | Description |
| --- | --- |
| +(id) setWithObjects: obj1, obj2, ..., nil | Creates a new set from the list of objects |
| -(id) initWithObjects: obj1, obj2, ..., nil | Initializes a newly allocated set with a list of objects |
| -(NSUInteger) count | Returns the number of members in the set |
| -(BOOL) containsObject: obj | Determines whether the set contains obj |
| -(BOOL) member: obj | Determines whether the set contains obj (using the isEqual: method) |
| -(NSEnumerator *) objectEnumerator | Returns an NSEnumerator object for all the objects in the set |
| -(BOOL) isSubsetOfSet: nsset | Determines whether every member of the receiver is present in nsset |
| -(BOOL) intersectsSet: nsset | Determines whether at least one member of the receiver appears in nsset |
| -(BOOL) isEqualToSet: nsset | Determines whether the two sets are equal |

| Method | Description |
| --- | --- |
| -(id) setWithCapacity: size | Creates a new set with an initial capacity to store size members |
| -(id) initWithCapacity: size | Sets the initial capacity of a newly allocated set to size members |
| -(void) addObject: obj | Adds obj to the set |
| -(void) removeObject: obj | Removes obj from the set |
| -(void) removeAllObjects | Removes all members of the receiver |
| -(void) unionSet: nsset | Adds each member of nsset to the receiver |
| -(void) minusSet: nsset | Removes all members of nsset from the receiver |
| -(void) intersectSet: nsset | Removes all members from the receiver that are not also in nsset |

### Exercises

- 1. Look up the `NSCalendarDate` class in your documentation. Then add a new category to `NSCalendarDate` called `ElapsedDays`. In that new category, add a method based on the following method declaration:
  `- (unsigned long) numberOfElapsedDays: (NSCalendarDate *) theDate;`
  Have the new method return the number of elapsed days between the receiver and the argument to the method. Write a test program to test your new method. (Hint: Look at the `years:months:days:hours:minutes:seconds:sinceDate:` method.)

- 2. Modify the `lookup:` method developed in this chapter for the `AddressBook` class so that partial matches of a name can be made. The message expression `[myBook lookup: @"steve"]` should match an entry that contains the string `steve` anywhere within the name.

- 3. Modify the `lookup:` method developed in this chapter for the `AddressBook` class to search the address book for all matches. Have the method return an array of all such matching address cards, or `nil` if no match is made.

- 4. Add new fields of your choice to the `AddressCard` class. Some suggestions are separating the name field into first and last name fields, and adding address (perhaps with separate state, city, zip, and country fields) and phone number fields. Write appropriate setter and getter methods, and ensure that the print and list methods properly display the fields.

- 5. After completing exercise 3, modify the `lookup:` method from exercise 2 to perform a search on all the fields of an address card. Can you think of a way to design your `AddressCard` and `AddressBook` classes so that the latter does not have to know all the fields stored in the former?

- 6. Add the method `removeName:` to the `AddressBook` class to remove someone from the address book given this declaration for the method:
  `- (BOOL) removeName: (NSString *) theName;`
  Use the `lookup:` method developed in exercise 2. If the name is not found or if multiple entries exist, have the method return `NO`. If the person is successfully removed, have it return `YES`.

## 376 第 15 章 数字、字符串和集合

- 7. Using the `Fraction` class defined in Part I, set up an array of fractions with some arbitrary values. Then write some code that finds the sum of all the fractions stored in the array.

- 8. Using the `Fraction` class defined in Part I, set up a mutable array of fractions with arbitrary values. Then sort the array using the `sortUsingSelector:` method from the `NSMutableArray` class. Add a comparison category to the `Fraction` class and implement your comparison method in that category.

- 9. Define three new classes, called `Song`, `Playlist`, and `MusicCollection`. A `Song` object will contain information about a particular song, such as its title, artist, album, and playing time. A `Playlist` object will contain the name of the playlist and a collection of songs. A `MusicCollection` object will contain a collection of playlists, including a special master playlist called `library` that contains every song in the collection. Define these three classes and write methods to do the following:

  - Create a `Song` object and set its information.

  - Create a `Playlist` object, and add songs to and remove songs from a playlist. A new song should be added to the master playlist if it's not already there. Make sure that if a song is removed from the master playlist, it is removed from all playlists in the music collection as well.

  - Create a `MusicCollection` object, and add playlists to and remove playlists from the collection.

  - Search and display the information about any song, any playlist, or the entire music collection.

  - Make sure all your classes do not leak memory!

- 10. Write a program that takes an array of `NSInteger` objects and produces a frequency chart that lists each integer and how many times it occurs in the array. Use an `NSCountedSet` object to construct your frequency counts.

## 第 16 章 使用文件

The Foundation framework enables you to get access to the file system to perform basic operations on files and directories. This is provided by NSFileManager, whose methods include the capability to

- Create a new file
- Read from an existing file
- Write data to a file
- Rename a file
- Remove (delete) a file
- Test for the existence of a file
- Determine the size of a file as well as other attributes
- Make a copy of a file
- Test two files to see whether their contents are equal

Many of these operations can also be performed on directories. For example, you can create a directory, read its contents, or delete it. Another feature is the ability to link files. That is, the ability to have the same file exist under two different names, perhaps even in different directories.

To open a file and perform multiple read-and-write operations on the file, you use the methods provided by NSFileHandle. The methods in this class enable you to

- Open a file for reading, writing, or updating (reading and writing)
- Seek to a specified position within a file
- Read or write a specified number of bytes from and to a file

The methods provided by NSFileHandle can also be applied to devices or sockets. However, we will focus only on dealing with ordinary files in this chapter.

### Managing Files and Directories: NSFileManager

A file or directory is uniquely identified to NSFileManager using a pathname to the file. A pathname is an NSString object that can either be a relative or full pathname. A relative pathname is one that is relative to the current directory. So, the filename copy1.m would mean the file copy1.m in the current directory. Slash characters separate a list of directories in a path. The filename ch16/copy1.m is also a relative pathname, identifying the file copy1.m stored in the directory ch16, which is contained in the current directory.

Full pathnames, also known as absolute pathnames, begin with a leading /. Slash is actually called the root directory. On my Mac, the full pathname to my home directory is /Users/stevekochon. This pathname specifies three directories: / (the root directory), Users, and stevekochon.

The special tilde character (~) is used as an abbreviation for a user's home directory. ~linda would, therefore, be an abbreviation for the user linda's home directory, which might be the path /Users/linda. A solitary tilde character indicates the current user's home directory, so the pathname ~/copy.m would reference the file copy.m stored in the current user's home directory. Other special UNIX-style pathname characters, such as for the current directory "." and for the parent directory "..", should be removed from pathnames before they're used by any of the Foundation file-handling methods. An assortment of path utilities are available that you can use for this, and they're discussed later in this chapter.

You should try to avoid hard-coding pathnames into your programs. As you'll see in this chapter, methods and functions are available that enable you to obtain the pathname for the current directory, a user's home directory, and a directory that can be used for creating temporary files. You should avail yourself of these as much as possible. You'll see later in this chapter that Foundation has a function for obtaining a list of special directories, such as a user's Documents directory.

Table 16.1 summarizes some basic NSFileManager methods for working with files. In that table, path, path1, path2, from, and to are all NSString objects; attr is an NSDictionary object; and handler is a callback handler that you can provide to handle errors in your own way. If you specify nil for handler, the default action will be taken, which for methods that return a BOOL is to return YES if the operation succeeds and NO if it fails. We won't be getting to writing your own handler in this chapter.

### Table 16.1 Common NSFileManager File Methods

| Method | Description |
| --- | --- |
| - (NSData *) contentsAtPath: path | Reads data from a file |
| - (BOOL) createFileAtPath: path contents: (NSData *) data attributes: attr | Writes data to a file |





## 表 16.1 常用 NSFileManager 文件方法

| 方法 | 描述 |
| --- | --- |
| -(BOOL) removeFileAtPath: path handler: handler | 删除文件 |
| -(BOOL) movePath: fromPath toPath: to handler: handler | 重命名或移动文件（目标路径不能已存在） |
| -(BOOL) copyPath: fromPath toPath: to handler: handler | 复制文件（目标路径不能已存在） |
| -(BOOL) contentsEqualAtPath: path1 andPath: path2 | 比较两个文件的内容 |
| -(BOOL) fileExistsAtPath: path | 测试文件是否存在 |
| -(BOOL) isReadableFileAtPath: path | 测试文件是否存在且可读 |
| -(BOOL) isWritableFileAtPath: path | 测试文件是否存在且可写 |
| -(NSDictionary *) fileAttributesAtPath: path traverseLink: (BOOL) flag | 获取文件属性 |
| -(BOOL) changeFileAttributes: attr atPath: path | 更改文件属性 |

每个文件方法都在通过向类发送 defaultManager 消息创建的 NSFileManager 对象上调用，如下所示：

```
NSFileManager *fm;
...
fm = [NSFileManager defaultManager];
```

例如，要删除当前目录中名为 todolist 的文件，你首先需要像之前所示创建 NSFileManager 对象，然后调用 removeFileAtPath: 方法，如下所示：

```
[fm removeFileAtPath: @"todolist" handler: nil];
```

你可以测试返回的结果，以确保文件删除成功：

```
if ([fm removeFileAtPath: @"todolist" handler: nil] == NO) {
    NSLog(@"Couldn't remove file todolist");
    return 1;
}
```

属性字典可让你指定（除其他外）正在创建的文件的权限，或获取/更改现有文件的信息。对于文件创建，如果为该参数指定 nil，则为文件设置默认权限。fileAttributesAtPath:traverseLink: 方法返回包含指定文件属性的字典。traverseLink: 参数针对符号链接为 YES 或 NO。如果文件是符号链接且指定了 YES，则返回链接目标文件的属性。如果指定 NO，则返回链接本身的属性。

对于预先存在的文件，属性字典包含文件所有者、大小、创建日期等信息。字典中的每个属性都可以根据其键提取，所有键均定义在 <Foundation/NSFileManager.h> 中。例如，NSFileSize 是文件大小的键。

程序 16.1 展示了文件的一些基本操作。此示例假设你在当前目录中有一个名为 testfile 的文件，包含以下三行文本：

这是一个包含一些数据的测试文件。这里是另一行数据。还有一行。

## 程序 16.1.

```
// Basic file operations
// Assumes the existence of a file called "testfile"
// in the current working directory

#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSDictionary.h>
#import <Foundation/NSFileManager.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *fName = @"testfile";
    NSFileManager *fm;
    NSMutableDictionary *attr;

    // Need to create an instance of the file manager
    fm = [NSFileManager defaultManager];

    // Let's make sure our test file exists first
    if ([fm fileExistsAtPath: fName] == NO) {
        NSLog (@"File doesn't exist!");
        return 1;
    }

    // Now let's make a copy
    if ([fm copyPath: @"testfile" toPath: @"newfile" handler: nil] == NO) {
        NSLog (@"File copy failed!");
        return 2;
    }

// Let's test to see if the two files are identical
if ([fm contentsEqualAtPath: fName andPath: @"newfile"] == NO) {
    NSLog (@"Files are not equal!");
}

// Now let's rename the copy
if ([fm movePath: @"newfile" toPath: @"newfile2"
    handler: nil] == NO) {
    NSLog (@"File rename failed!");
    return 4;
}

// Get size of newfile2
if ((attr = [fm fileAttributesAtPath: @"newfile2"
    traverseLink: NO]) == nil) {
    NSLog (@"Couldn't get file attributes!");
    return 5;
}

NSLog (@"File size is %i bytes.",
    [[attr objectForKey: NSFileSize] intValue]);

// And finally, let's delete the original file
if ([fm removeFileAtPath: fName handler: nil] == NO) {
    NSLog (@"File removal failed!");
    return 6;
}

NSLog (@"all operations were successful!");

// Display the contents of the newly-created file
NSLog (@"%s", [NSString stringWithContentsOfFile: @"newfile2"]);

[pool drain];
return 0;
}
```

## 程序 16.1 输出

```
File size is 94 bytes
All operations were successful!

This is a test file with some data in it.
Here's another line of data.
And a third.
```

程序首先测试 testfile 是否存在。如果存在，它会制作该文件的副本，然后测试两个文件是否相等。有经验的 UNIX 用户应注意，你不能仅通过为 copyPath:toPath: 和 movePath:toPath: 方法指定目标目录来将文件移动或复制到某个目录中；必须显式指定该目录中的文件名。

你可以通过在 Xcode 的“文件”菜单中选择“新建文件...”来创建 testfile。在出现的左侧窗格中，突出显示“其他”，然后在右侧窗格中选择“空文件”。将 testfile 作为文件名输入，并确保将其创建在与可执行文件相同的目录中。这将位于项目的 Build/Debug 文件夹中。

movePath:toPath: 方法可用于将文件从一个目录移动到另一个目录。（它也可用于移动整个目录。）如果两个路径引用同一目录中的文件（如我们的示例所示），其效果只是重命名文件。因此，在程序 16.1 中，你使用此方法将文件 newfile 重命名为 newfile2。

如表 16.1 所示，在执行复制、重命名或移动操作时，目标不能已存在。如果已存在，操作将失败。

newfile 的大小通过使用 fileAttributesAtPath:traverseLink: 方法来确定。你测试以确保返回非 nil 字典，然后使用 NSDictionary 方法 objectForKey: 通过键 NSFileSize 从字典中获取文件大小。然后显示来自字典的整数值。

程序使用 removeFileAtPath:handler: 方法删除原始文件 testfile。

最后，使用 NSString 的 stringWithContentsOfFile: 方法将文件 newfile2 的内容读入字符串对象，然后将其作为参数传递给 NSLog 以显示。

程序 16.1 中的每个文件操作都会测试是否成功。如果任何操作失败，将使用 NSLog 记录错误，并且程序通过返回非零退出状态退出。每个非零值（按惯例表示程序失败）都基于错误类型而唯一。如果你编写命令行工具，这是一种有用的技术，因为另一个程序可以测试返回值，例如在 shell 脚本中。

### 使用 NSData 类

使用文件时，你经常需要将数据读入临时存储区，通常称为缓冲区。在收集数据以便随后输出到文件时，也经常使用存储区。Foundation 的 NSData 类提供了一种简单的方法来设置缓冲区、将文件内容读入其中，或将缓冲区内容写入文件。而且，以防你好奇，对于 32 位应用程序，NSData 缓冲区最多可存储 2GB。对于 64 位应用程序，它最多可容纳 2EB（即艾字节）或 8,000GB 的数据！

如你所料，你可以定义不可变（NSData）或可变（NSMutableData）存储区。我们将在本章及后续章节中介绍此类的方法。

程序 16.2 展示了将文件内容读入内存缓冲区是多么容易。

该程序读取文件 newfile2 的内容并将其写入名为 newfile3 的新文件。从某种意义上说，它实现了文件复制操作，尽管不如 copyPath:toPath:handler: 方法那么直接。

## 程序 16.2

```
// Make a copy of a file

#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSFileManager.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSData.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSFileManager *fm;
    NSData * fileData;

    fm = [NSFileManager defaultManager];

    // Read the file newfile2
    fileData = [fm contentsAtPath: @"newfile2"];

    if (fileData == nil) {
        NSLog (@"file read failed");
        return 1;
    }

    // Write the data to newfile3
    if ([fm createFileAtPath: @"newfile3" contents: fileData
        attributes: nil] == NO) {
        NSLog (@"Couldn't create the copy!");
        return 2;
    }
}
```




}
NSLog(@"file copy was successful!");
[pool drain];
return 0;
}

### 程序 16.2 输出

文件复制成功！

NSData 的 contentsAtPath: 方法只需接受一个路径名，即可将指定文件的内容读入其创建的存储区中，并将该存储区对象作为结果返回；如果读取失败（例如，文件不存在或你无法读取该文件），则返回 nil。

createFileAtPath:contents:attributes: 方法使用指定的属性创建一个文件（如果为 attributes 参数提供 nil，则使用默认属性）。然后将指定 NSData 对象的内容写入该文件。在我们的示例中，此数据区包含先前读取的文件的内容。

### 使用目录

表 16.2 汇总了 NSFileManager 提供的一些用于处理目录的方法。其中许多方法与处理普通文件时使用的方法相同，如表 16.1 所示。

### 表 16.2 常用的 NSFileManager 目录方法

| 方法 | 描述 |
| :--- | :--- |
| - (NSString *) currentDirectoryPath | 获取当前目录 |
| - (BOOL) changeCurrentDirectoryPath: path | 更改当前目录 |
| - (BOOL) copyPath: fromPath: toPath: handler: | 复制目录结构；to 不能预先存在 |
| - (BOOL) createDirectoryAtPath: path attributes: attr | 创建新目录 |
| - (BOOL) fileExistsAtPath: path isDirectory: (BOOL *) flag | 测试文件是否为目录（YES/NO 结果存储在 [flag] 中） |
| - (NSArray *) directoryContentsAtPath: path | 列出目录的内容 |
| - (NSDirectoryEnumerator *) enumeratorAtPath: path | 枚举目录的内容 |
| - (BOOL) removeFileAtPath: path handler: handler | 删除空目录 |
| - (BOOL) movePath: from toPath: to handler: handler | 重命名或移动目录；to 不能预先存在 |

程序 16.3 演示了目录的基本操作。

### 程序 16.3

```
// Some basic directory operations

#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSFileManager.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *docName = @"testdir";
    NSString *path;
    NSFileManager *fm;

    // Need to create an instance of the file manager
    fm = [NSFileManager defaultManager];

    // Get current directory
    path = [fm currentDirectoryPath];
    NSLog (@"Current directory path is %@", path);

    // Create a new directory
    if ([fm createDirectoryAtPath: dirName attributes: nil] == NO) {
        NSLog (@"Couldn't create directory!");
        return 1;
    }

    // Rename the new directory
    if ([fm movePath: dirName toPath: @"newdir" handler: nil] == NO) {
        NSLog (@"Directory rename failed!");
        return 2;
    }

    // Change into the new directory
    if ([fm changeCurrentDirectoryPath: @"newdir"] == NO) {
        NSLog (@"Change directory failed!");
        return 3;
    }

    // Now get and display current working directory
    path = [fm currentDirectoryPath];
    NSLog (@"Current directory path is %@", path);
    NSLog (@"All operations were successful!");

    [pool drain];
    return 0;
}
```

### 程序 16.3 输出

当前目录路径是 /Users/stevekochian/prog/ch16
当前目录路径是 /Users/stevekochian/prog/ch16/newdir
所有操作均成功！

程序 16.3 相对自解释。首先出于信息目的获取当前目录路径。接下来，在当前目录中创建一个名为 testdir 的新目录。然后程序使用 movePath:toPath:handler: 方法将新目录从 testdir 重命名为 newdir。请记住，此方法也可用于将整个目录结构（即包括其内容）从文件系统的一个位置移动到另一个位置。

重命名新目录后，程序使用 changeCurrentDirectoryPath: 方法将该新目录设为当前目录。然后显示当前目录路径以验证更改是否成功。

### 枚举目录的内容

有时你需要获取目录内容的列表。此枚举过程可以使用 enumeratorAtPath: 或 directoryContentsAtPath: 方法来完成。在前一种情况下，指定目录中的每个文件会逐个枚举，并且默认情况下，如果其中某个文件是目录，其内容也会被递归枚举。在此过程中，你可以通过向枚举对象发送 skipDescendants 消息来动态阻止这种递归，以便其内容不会被枚举。

对于 directoryContentsAtPath:，将枚举指定目录的内容，并由该方法在数组中返回文件列表。如果目录中包含的任何文件本身是目录，则此方法不会递归枚举其内容。

程序 16.4 展示了如何在程序中使用任一方法。

### 程序 16.4

```
// Enumerate the contents of a directory

#import <Foundation/NSString.h>
#import <Foundation/NSFileManager.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSArray.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString    *path;
    NSFileManager *fm;
    NSDirectoryEnumerator *dirEnum;
    NSArray    *dirArray;

    // Need to create an instance of the file manager
    fm = [NSFileManager defaultManager];

    // Get current working directory path
    path = [fm currentDirectoryPath];

    // Enumerate the directory
    dirEnum = [fm enumeratorAtPath: path];

    NSLog (@"Contents of %@", path);

    while ( (path = [dirEnum nextObject]) != nil )
        NSLog (@"%@", path);

    // Another way to enumerate a directory
    dirArray = [fm directoryContentsAtPath:
                [fm currentDirectoryPath]];
    NSLog (@"contents using directoryContentsAtPath:");

    for ( path in dirArray )
        NSLog (@"%@", path);

    [pool drain];
    return 0;
}
```

### 程序 16.4 输出

/Users/stevekochian/mysrc/ch16 的内容：
a.out
dir1.m
dir2.m
file1.m
newdir
newdir/file1.m
output
path
testfile

使用 directoryContentsAtPath: 的内容：
a.out
dir1.m
dir2.m
file1.m
newdir
path.m
testfile

让我们仔细看一下以下代码序列：

```
dirEnum = [fm enumeratorAtPath: path];

NSLog (@"contents of %@", path);

while ( (path = [dirEnum nextObject]) != nil )
    NSLog (@"%@", path);
```

你通过向文件管理器对象发送 enumeratorAtPath: 消息来开始枚举目录，在此例中，enumeratorAtPath: 方法返回一个 NSDirectoryEnumerator 对象，并将其存储在 dirEnum 中。现在，每次向该对象发送 nextObject 消息时，你都会得到正在枚举的目录中下一个文件的路径。当没有更多文件可枚举时，将返回 nil。

你可以从程序 16.4 的输出中看到两种枚举技术之间的区别。enumeratorAtPath: 方法列出 newdir 目录的内容，而 directoryContentsAtPath: 则不列出。如果 newdir 包含子目录，它们也会被 enumeratorAtPath: 枚举。

如前所述，在程序 16.4 的 while 循环执行期间，你可以通过对代码进行以下更改来阻止枚举任何子目录：

```
while ((dirEnum = [dirEnum nextObject]) != nil) {
    NSLog (@"%@", path);
    [fm fileExistsAtPath: path isDirectory: &flag];
    if (flag == YES)
        [dirEnum skipDescendants];
}
```

这里 flag 是一个 BOOL 变量。如果指定路径是目录，fileExistsAtPath: 会在 flag 中返回 YES；否则，它存储 NO。

顺便提醒一下，你可以使用这一条 NSLog 调用来显示 dirArray 的全部内容：

```
NSLog (@"%@", dirArray);
```

而不是像程序中那样使用快速枚举。

### 使用路径：NSPathUtilities.h

NSPathUtilities.h 包含函数和 NSString 的分类扩展，使你能够操作路径名。你应尽可能使用这些内容，以使你的程序更不依赖于文件系统的结构以及特定文件和目录的位置。程序 16.5 展示了如何使用 NSPathUtilities.h 提供的几个函数和方法。

### 程序 16.5

```
// Some basic path operations
#import <Foundation/NSString.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSFileManager.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSPathUtilities.h>
```




## 第 16 章：使用文件

```objc
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *path = @"*.path";
    NSFileManager *fm;
    NSString *path, *extension, *homedir, *fullpath;
    NSString *upath = @"~stevekochan/progs/.../ch16/.path.m";
    NSArray *components;

    fm = [NSFileManager defaultManager];

    // Get the temporary working directory
    tempdir = NSTemporaryDirectory ();

    NSLog (@"Temporary directory is %@", tempdir);

    // Extract the base directory from current directory
    path = [fm currentDirectoryPath];
    NSLog (@"Base dir is %@", [path lastPathComponent]);

    // Create a full path to the file fname in current directory
    fullpath = [path stringByAppendingPathComponent: fname];
    NSLog (@"fullpath to %s is %@", fname, fullpath);

    // Get the file name extension
    extension = [fullpath pathExtension];
    NSLog (@"extension for %s is %@", fullpath, extension);

    // Get user's home directory
    homedir = NSHomeDirectory ();
    NSLog (@"Your home directory is %@", homedir);

    // Divide a path into its components
    components = [homedir pathComponents];

    for ( path in components)
        NSLog(@"%@", path);

    // *Standardize* a path,
    NSLog(@"%@ => %@", path,
          [path stringByStandardizingPath]);

    [pool drain];
    return 0;
}
```

### 程序 16.5 输出

临时目录是 /var/folders/HT/HtyGIsvMITu6N8nMru07Q+++TI/-Tmp-/
基目录是 examples
path.m 的完整路径是 /Users/stevekocham/prog/examples/path.m
/Users/stevekocham/prog/examples/path.m 的扩展名是 m
你的主目录是 /Users/stevekochan
Users
stevekocham
stevekocham/prog/.../ch15/.path.m
stevekocham/ch15/path.m

函数 NSTemporaryDirectory 返回系统上可用于创建临时文件的目录的路径名。如果你在此目录中创建临时文件，完成后请务必将其删除。此外，请确保你的文件名是唯一的，特别是如果同一时间可能有多个应用程序实例在运行。（参见本章末尾的练习 5。）如果系统上有多个用户登录并运行同一应用程序，这很容易发生。

lastPathComponent 方法提取路径中的最后一个文件。当你拥有绝对路径名并只想从中获取基本文件名时，这很有用。

stringByAppendingPathComponent: 方法用于将文件名附加到路径末尾。如果指定的接收者路径名不以斜杠结尾，该方法会在路径名中插入一个斜杠以将其与附加的文件名分开。通过将 currentDirectory 方法与 stringByAppendingPathComponent: 方法相结合，你可以创建当前目录中文件的完整路径名。程序 16.5 演示了这种技术。

pathExtension 方法提供所提供路径名的文件扩展名。在示例中，对于文件 path.m，扩展名是 m，由该方法返回。如果文件没有扩展名，该方法简单地返回一个空字符串。

NSHomeDirectory 函数返回当前用户的主目录。你可以使用 NSHomeDirectoryForUser 函数来获取任何特定用户的主目录，将用户名作为参数传递给该函数。

### 使用路径的常用方法

pathComponents 方法返回一个数组，包含指定路径的每个组件。程序 16.5 遍历返回数组的每个元素，并在输出的单独行上显示每个路径组件。

最后，有时路径名包含波浪号 (~) 字符，如前面讨论过的。FileManager 方法接受 ~ 作为用户主目录的缩写，或 ~user 作为指定用户主目录的缩写。如果你的路径名可能包含波浪号字符，可以使用 stringByStandardizingPath 方法将其解析。该方法返回消除或标准化这些特殊字符的路径。你也可以使用 stringByExpandingTildeInPath 方法仅扩展路径名中出现的波浪号字符。

### 表 16.3 常用路径实用方法

| 方法 | 描述 |
| :--- | :--- |
| `+ (NSString *) pathWithComponents: (NSArray *) components` | 从 components 的元素构建有效路径 |
| `- (NSArray *) pathComponents` | 将路径解构为其组成部分 |
| `- (NSString *) lastPathComponent` | 提取路径中的最后一个组件 |
| `- (NSString *) pathExtension` | 从路径的最后一个组件中提取扩展名 |
| `- (NSString *) stringByAppendingPathComponent: (NSString *) path` | 将 path 添加到现有路径的末尾 |
| `- (NSString *) stringByAppendingPathExtension: (NSString *) ext` | 将指定的扩展名添加到路径的最后一个组件 |
| `- (NSString *) stringByDeletingLastPathComponent` | 删除最后一个路径组件 |
| `- (NSString *) stringByDeletingPathExtension` | 从最后一个路径组件中删除扩展名 |
| `- (NSString *) stringByExpandingTildeInPath` | 将路径中的任何波浪号扩展为用户的主目录 (~) 或指定用户的主目录 (~user) |
| `- (NSString *) stringByResolvingSymlinksInPath` | 尝试解析路径中的符号链接 |
| `- (NSString *) stringByStandardizingPath` | 通过尝试解析 ~、.. (父目录)、. (当前目录) 和符号链接来标准化路径 |

表 16.4 展示了获取用户、其主目录以及用于存储临时文件的目录信息的可用函数。

### 表 16.4 用户和目录信息函数

| 函数 | 描述 |
| :--- | :--- |
| `NSString *NSUserName (void)` | 返回当前用户的登录名 |
| `NSString *NSFullUserName (void)` | 返回当前用户的全名 |
| `NSString *NSHomeDirectory (void)` | 返回当前用户主目录的路径 |
| `NSString *NSHomeDirectoryForUser (NSString *user)` | 返回用户的主目录 |
| `NSString *NSTemporaryDirectory (void)` | 返回可用于创建临时文件的目录的路径 |

你可能还想查看 Foundation 函数 NSSearchPathForDirectoriesInDomains，你可以使用它来定位系统上的特殊目录，例如应用程序目录。

### 复制文件和使用 NSProcessInfo 类

程序 16.6 说明了一个命令行工具，用于实现简单的文件复制操作。此命令的用法如下：copy from-file to-file

与 NSFileManager 的 copyPath:toPath:handler: 方法不同，你的命令行工具允许 to-file 是目录名。在这种情况下，文件会以 from-file 的名称复制到 to-file 目录中。也与该方法不同，如果 to-file 已存在，你允许其内容被覆盖。这更符合标准 UNIX 复制命令 cp。

你可以通过 main 的 argc 和 argv 参数从命令行获取文件名。这两个参数分别填充了命令行上输入的参数数量（包括命令名）和指向 C 风格字符串数组的指针。

与其处理 C 字符串（使用 argv 时必须这样做），不如使用名为 NSProcessInfo 的 Foundation 类。NSProcessInfo 包含允许你设置和检索有关运行中应用程序（即你的进程）的各种信息的方法。这些方法在表 16.5 中总结。

### 表 16.5 NSProcessInfo 方法

| 方法 | 描述 |
| :--- | :--- |
| `+ (NSProcessInfo *) processInfo` | 返回有关当前进程的信息 |
| `- (NSArray *) arguments` | 以 `NSString` 对象数组形式返回当前进程的参数 |
| `- (NSDictionary *) environment` | 返回表示当前环境变量（如 `PATH` 和 `HOME`）及其值的变量/值对字典 |
| `- (int) processIdentifier` | 返回进程标识符，这是操作系统分配给每个运行进程的唯一编号 |
| `- (NSString *) processName` | 返回当前执行进程的名称 |
| `- (NSString *) globallyUniqueString` | 每次调用时返回不同的唯一字符串。这可用于生成唯一的临时文件名（参见练习 5） |
| `- (NSString *) hostName` | 返回主机系统的名称（在我的 Mac OS X 系统上返回 `Steve-Kochans-Computer.local`） |
| `- (NSUInteger) operatingSystem` | 返回表示操作系统的数字（在我的 Mac 上返回值 5） |
| `- (NSString *) operatingSystemName` | 返回操作系统的名称（在我的 Mac 上返回常量 `NSMACOperatingSystem`，可能的返回值在 `NSProcessInfo.h` 中定义） |
| `- (NSString *) operatingSystemVersionString` | 返回操作系统的当前版本（在我的 Mac OS X 系统上返回 `version 10.5.4 (Build 9E17`） |
| `- (void) setProcessName: (NSString *) name` | 将当前进程的名称设置为 `name`。应谨慎使用，因为可能会对你的进程名称做出某些假设（例如，由用户默认设置） |





## 程序 16.6
// Implement a basic copy utility

```
#import <Foundation/NSString.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSFileManager.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSPathUtilities.h>
#import <Foundation/NSProcessInfo.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSFileManager *fm;
    NSString *source, *dest;
    BOOL isdir;
    NSProcessInfo *procInfo;
    NSArray *args;

    procInfo = [NSProcessInfo processInfo];
    args = [procInfo arguments];

    fm = [NSFileManager defaultManager];

    // Check for two arguments on the command line
    if (argc != 3) {
        NSLog (@"Usage: %s src dest", [procInfo processName]);
        return 1;
    }

    source = [args objectAtIndex: 1];
    dest = [args objectAtIndex: 2];

    // Make sure the source file can be read
    if ([fm isReadableFileAtPath: source] == NO) {
        NSLog (@"Can't read %@", source);
        return 1;
    }

    // See if the destination file is a directory
    // If it is, add the source to the end of the destination
    [fm fileExistsAtPath: dest isDirectory: &isdir];

    if (isdir == YES)
        dest = [dest stringByAppendingPathComponent:
                [source lastPathComponent]];

    // Remove the destination file if it already exists
    [fm removeFileAtPath: dest handler: nil];

    // Okay, time to perform the copy
```

## 第 16 章：使用文件

```
if ([fm copyPath: source toPath: dest handler: nil] == NO) {
    NSLog (@"Copy failed!");
    return 3;
}

NSLog (@"copy of %@ to %@ succeeded!", source, dest);

[pool drain];

return 0;
}
```

## 程序 16.6 输出

```
$ ls -l    see what files we have
total 96
-rw-r--r--  1 stevekoc  staff   19956 Jul 24 14:33 copy
-rw-r--r--  1 stevekoc  staff   1484 Jul 24 14:32 copy.m
-rw-r--r--  1 stevekoc  staff    68 Jul 24 13:00 file.in
drwxr-xr-x  2 stevekoc  staff    68 Jul 24 14:12 newdir
-rw-r--r--  1 stevekoc  staff   1567 Jul 24 14:12 pathin.m
-rw-r--r--  1 stevekoc  staff    84 Jul 24 13:22 testfile
$ cp    try with no args
Usage: copy source_file dest_file
$ cp foo copy2
Can't read file foo
$ copy copy.m backup.m
Copy of copy.m to backup.m succeeded!
$ diff copy.m backup.m    compare the files
$ copy copy.m newdir    try copy into directory
Copy of copy.m to newdir/copy.m succeeded!
$ ls newdir
total 8
-rw-r--r--  1 stevekoc  staff  1484 Jul 24 14:44 copy.m
$
```

NSProcessInfo 的 arguments 方法返回一个字符串对象数组。数组的第一个元素是进程的名称，其余元素包含在命令行上输入的参数。

首先，你需要检查命令行上是否输入了两个参数。这是通过测试从 arguments 方法返回的 args 数组的大小来完成的。如果此测试成功，程序将从 args 数组中提取源文件名和目标文件名，并将它们的值分别赋给 source 和 dest。

接下来，程序检查源文件是否可读，如果不可读，则发出错误消息并退出。

```
[fm fileExistsAtPath: dest isDirectory: &isdir];
```

检查 dest 指定的文件是否为目录。如前面所见，答案——YES 或 NO——存储在变量 isdir 中。如果 dest 是目录，则要将源文件名的最后一个路径组件追加到目录名称的末尾。为此，你使用路径实用工具方法 stringByAppendingPathComponent:。因此，如果 source 的值为字符串 /tmp/copy1.m，而 dest 的值为 /Users/stevekochans/progs/copy1.m 目录，则将 dest 的值更改为 /Users/stevekochans/progs/copy1.m。copyPath:toPath:handler: 方法不允许覆盖文件。因此，为避免错误，程序先尝试使用 removeFileAtPath:handler: 方法删除目标文件。此方法是否成功并不重要，因为如果目标文件不存在，它无论如何都会失败。当程序运行到末尾时，你可以假设一切顺利，并发出相应消息。

### 基本文件操作：NSFileHandle

NSFileHandle 提供的方法使你能够更紧密地处理文件。在本章开头，我们列出了可以使用这些方法完成的一些操作。

通常，处理文件时遵循以下三个步骤：

- 1. 打开文件并获取一个 NSFileHandle 对象，以便在后续 I/O 操作中引用该文件。
- 2. 在打开的文件上执行 I/O 操作。
- 3. 关闭文件。

表 16.6 总结了一些常用的 NSFileHandle 方法。在此表中，fh 是一个 NSFileHandle 对象，data 是一个 NSData 对象，path 是一个 NSString 对象，offset 是一个 unsigned long long。

## 表 16.6 常用 NSFileHandle 方法

| 方法 | 描述 |
| --- | --- |
| + (NSFileHandle *) fileHandleForReadingAtPath: path | 以读取方式打开文件 |
| + (NSFileHandle *) fileHandleForWritingAtPath: path | 以写入方式打开文件 |
| + (NSFileHandle *) fileHandleForUpdatingAtPath: path | 以更新方式打开文件（读取和写入） |
| - (NSData *) availableData | 返回可从设备或通道读取的数据 |
| - (NSData *) readDataToEndOfFile | 读取文件剩余数据，最多读取 (UINT_MAX) 字节 |
| - (NSData *) readDataOfLength: (NSUInteger) bytes | 从文件中读取指定数量的字节 |
| - (void) writeData: data | 将数据写入文件 |
| - (unsigned long long) offsetInFile | 获取当前文件偏移量 |
| - (void) seekToFileOffset: offset | 设置当前文件偏移量 |
| - (void) seekToEndOfFile | 将当前文件偏移量定位到文件末尾 |
| - (void) truncateFileAtOffset: offset | 将文件大小设置为 offset 字节（如有需要则填充） |
| - (void) closeFile | 关闭文件 |

此处未显示用于获取标准输入、标准输出、标准错误和空设备的 NSFileHandles 的方法。这些方法的形式为 fileHandleWithDevice:，其中 Device 可以是 StandardInput、StandardOutput、StandardError 或 NullDevice。

此处也未显示用于在后台（即异步）读取和写入数据的方法。

应当注意，NSFileHandle 类不提供创建文件的功能。这必须使用 fileManager 方法来完成，如我们之前所述。因此，fileHandleForWritingAtPath: 和 fileHandleForUpdatingAtPath: 都假设文件存在，如果不存在则返回 nil。在这两种情况下，文件偏移量都设置为文件开头，因此写入（或在更新模式下读取）从文件开始处进行。另外，如果你习惯在 UNIX 下编程，应当注意，以写入方式打开文件不会截断文件。如果你有此意图，需要自行执行截断操作。

程序 16.7 打开你在本章开头创建的原始 testfile，读取其内容，并将其复制到名为 testout 的文件中。

## 程序 16.7

```
// Some basic file handle operations
// Assumes the existence of a file called "testfile"
// in the current working directory

#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSFileHandle.h>
#import <Foundation/NSFileManager.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSData.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSFileHandle    *inFile,    *outFile;
    NSData          *buffer;

    // Open the file testfile for reading
    inFile = [NSFileHandle fileHandleForReadingAtPath: @"testfile"];

    if (inFile == nil) {
        NSLog (@"Open of testfile for reading failed");
        return 1;
    }

    // Create the output file first if necessary
    [[NSFileManager defaultManager] createFileAtPath: @"testout"
                      contents: nil attributes: nil];

    // Now open outfile for writing
    outFile = [NSFileHandle fileHandleForWritingAtPath: @"testout"];

    if (outFile == nil) {
        NSLog (@"Open of testout for writing failed");
        return 2;
    }

    // Truncate the output file since it may contain data
    [outFile truncateFileAtOffset: 0];

    // Read the data from inFile and write it to outFile
    buffer = [inFile readDataToEndOfFile];
    [outFile writeData: buffer];

    // Close the two files
    [inFile closeFile];
    [outFile closeFile];

    // Verify the file's contents
    NSLog (@"%@", [[NSString stringWithContentOfFile: @"testout"]]);

    [pool drain];
    return 0;
}
```





## 程序 16.7 输出

这是一个包含一些数据的测试文件。
这里是另一行数据。
这是第三行。

方法 readDataToEndOfFile: 一次最多读取 UINT_MAX 个字节的数据，
该值定义在 <limits.h> 中，等于 FFFFFFFF16。这对于你需要编写的任何应用程序来说都足够大。
你也可以将操作分解为执行较小尺寸的读取和写入。你甚至可以设置一个循环，一次在文件之间
传输一个缓冲区的字节，使用 readData:length: 方法。例如，你的缓冲区大小可能是
8,192（8Kb）或 131,072（128Kb）字节。通常使用 2 的幂，因为
底层操作系统通常以这种大小的数据块执行其 I/O 操作。你可能想在你的系统上尝试不同的值，以
看看哪种效果最好。

如果读取方法在未读取任何数据的情况下到达文件末尾，它将返回一个
空的 NSData 对象（即，一个没有字节的缓冲区）。你可以对缓冲区应用 length
方法，并测试其是否等于零，以查看文件中是否还有数据可读。

如果你以更新模式打开一个文件，文件偏移量将被设置为文件开头。你可以
通过在文件中查找来更改该偏移量，然后对文件执行读取或写入操作。
因此，要查找句柄为 databaseHandle 的文件中的第 10 个字节，
你可以编写以下消息表达式：

```
[databaseHandle seekToFileOffset: 10];
```

相对文件定位是通过获取当前文件偏移量，然后对其进行加法或减法操作来完成的。
因此，要跳过文件中的接下来 128 个字节，请编写以下内容：

```
[databaseHandle seekToFileOffset: [databaseHandle offsetInFile] + 128];
```

要将文件中的位置向后移动相当于五个整数的大小，请编写以下内容：

```
[databaseHandle seekToFileOffset: [databaseHandle offsetInFile] - 5 * sizeof (int)];
```

## 程序 16.8

```
// Append the file "file1" to the end of "file2"

#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSFileHandle.h>
#import <Foundation/NSFileManager.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSData.h>
int main (int argc, char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSFileHandle
        *inFile,
        *outFile;
    NSData
        *buffer;
// Open the file fileA for reading
inFile = [NSFileHandle fileHandleForReadingAtPath: @"fileA"];
if (inFile == nil) {
    NSLog (@"Open of fileA for reading failed");
    return 1;
}
// Open the file fileB for updating
outFile = [NSFileHandle fileHandleForWritingAtPath: @"fileB"];
if (outFile == nil) {
    NSLog (@"Open of fileB for writing failed");
    return 2;
}
// Seek to the end of outFile
[outFile seekToEndOfFile];
// Read inFile and write its contents to outFile
buffer = [inFile readDataToEndOfFile];
[outFile writeData: buffer];
// Close the two files
[inFile closeFile];
[outFile closeFile];
[pool drain];
return 0;
}
```

### 运行程序 16.8 之前 FileA 的内容

这是第一个文件中的第 1 行。
这是第一个文件中的第 2 行。

## 第 16 章：使用文件

### 运行程序 16.8 之前 FileB 的内容

这是第二个文件中的第 1 行。
这是第二个文件中的第 2 行。

## 程序 16.8 输出

fileB 的内容
这是第二个文件中的第 1 行。
这是第二个文件中的第 2 行。
这是第一个文件中的第 1 行。
这是第一个文件中的第 2 行。
这是第一个文件中的第 1 行。

你可以从输出中看到，第一个文件的内容已成功追加到第二个文件的末尾。顺便说一句，seekToEndOfFile 在执行查找后返回当前文件偏移量。我们选择忽略该值；如果需要，你可以使用该信息在程序中获取文件的大小。

## 练习

- 1. 修改在程序 16.6 中开发的复制程序，使其接受多个源文件复制到一个目录中，类似于标准 UNIX cp 命令。因此，命令
  ```
  $ cp copy1.m file1.m file2.m progs
  ```
  应将三个文件 copy1.m、file1.m 和 file2.m 复制到目录 progs 中。请确保当指定多个源文件时，最后一个参数确实是一个现有目录。

- 2. 编写一个名为 myfind 的命令行工具，它接受两个参数。第一个是开始搜索的起始目录，第二个是要定位的文件名。因此，命令行
  ```
  $ myfind /Users/proposal.doc
  /Users/stevekochian/MyDocuments/proposals/proposal.doc
  $
  ```
  将从 /Users 开始搜索文件系统以定位文件 proposal.doc。如果找到文件，则打印其完整路径（如所示）；如果未找到，则打印适当的消息。

- 3. 编写你自己的标准 UNIX 工具 basename 和 dirname 的版本。

- 4. 使用 NSProcessInfo，编写一个程序以显示其每个 getter 方法返回的所有信息。

- 5. 鉴于本章中描述的 NSPatUtilities.h 函数 NSTemporaryDirectory 和 NSProcessInfo 方法 globallyUniqueString，向 NSString 添加一个名为 TempFile 的类别，并在其中定义一个名为 temporaryFileName 的方法，该方法每次调用时都返回一个不同的、唯一的文件名。

- 6. 修改程序 16.7，使文件一次读取和写入 knufsiz 个字节，其中 knufsiz 在程序开头定义。请务必在大文件（即大于 knufsiz 字节的文件）上测试该程序。

- 7. 打开一个文件，每次读取其内容 128 个字节，并将其写入终端。使用 fileHandleWithStandardOutput 方法获取终端输出的句柄。

## 内存管理

在本书中，我们一直关注内存管理这一主题。到现在为止，你应该了解在什么情况下负责释放对象，在什么情况下不负责。尽管本书中的示例都很小，但我们一直强调关注内存管理的重要性，以教授良好的编程实践并开发无泄漏的程序。

取决于你正在编写的应用程序类型，审慎使用内存可能至关重要。例如，如果你正在编写一个交互式绘图应用程序，该程序在执行过程中会创建许多对象，你必须注意你的程序在运行过程中不会继续消耗更多的内存资源。在这种情况下，明智地管理这些资源并在不再需要时释放它们成为你的责任。这意味着在程序执行过程中释放资源，而不是仅仅等到结束。

在本章中，你将更详细地了解 Foundation 的内存分配策略。这涉及对自动释放池和保留对象概念的更深入讨论。你还将了解对象的引用计数。最后，我们讨论一种称为垃圾回收的机制，它减轻了在使用完对象后需要保留并随后释放对象的负担。然而，正如你将看到的，垃圾回收不能用于 iPhone 应用程序，因此你仍然必须理解本书中（以及本章中更详细地）描述的内存管理技术。

### 自动释放池

你从本书第二部分之前的程序示例中已经熟悉自动释放池。在处理 Foundation 程序时，你必须设置此池才能使用 Foundation 对象。这个池是系统用于跟踪你的对象以便稍后释放的地方。正如你所看到的，你的应用程序可以通过如下调用设置此池：

```
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
```





## 406 第 17 章 内存管理

设置好池后，Foundation 会自动将某些数组、字符串、字典及其他对象添加到该池中。当你使用完池后，可以通过向其发送 drain 消息来释放它所占用的内存：

```
[pool drain];
```

自动释放池之所以得名，是因为任何被标记为 autorelease 并因此添加到池中的对象，在池本身被释放时都会自动释放。事实上，你的程序中可以有多个自动释放池，并且它们可以相互嵌套。

如果你的程序生成大量临时对象（在循环内执行代码时很容易发生这种情况），你可能需要在程序中创建多个自动释放池。例如，以下代码片段说明了如何设置自动释放池，以释放 for 循环每次迭代创建的临时对象：

```
for (i = 0; i < n; ++i) {
    tempPool = [[NSAutoreleasePool alloc] init];
    ...
    // lots of work with temporary objects here
    [tempPool drain];
}
```

请注意，自动释放池并不包含实际对象本身——只包含在池被释放时要释放的对象的引用。

你可以通过向对象发送 autorelease 消息，将其添加到当前自动释放池中以便稍后释放：

```
[myFraction autorelease];
```

系统随后会将 myFraction 添加到自动释放池中，以便稍后自动释放。正如你将看到的，autorelease 方法非常适合在方法内部标记对象，以便稍后处置。

### 引用计数

在讨论基本 Objective-C 类 NSObject 时，我们指出内存是通过 alloc 方法分配的，随后可以通过发送 release 消息来释放。不幸的是，事情并不总是那么简单。运行中的应用程序可以在多个位置引用你创建的对象；例如，对象也可以存储在数组中，或由其他地方的实例变量引用。在确定所有人都已不再使用该对象之前，你无法释放该对象占用的内存。

幸运的是，Foundation 框架提供了一种优雅的解决方案来跟踪对象的引用数量。它涉及一种名为引用计数的相当直接的技术。概念如下：创建对象时，其引用计数设置为 1。每次你需要确保对象被保留时，通过向其发送 retain 消息将其引用计数加 1，如下所示：

```
[myFraction retain];
```

Foundation 框架中的某些方法也会递增此引用计数，例如当对象被添加到数组时。

当你不再需要对象时，通过发送 release 消息将其引用计数减 1，如下所示：

```
[myFraction release];
```

当对象的引用计数达到 0 时，系统知道该对象不再需要（因为在理论上，它不再被引用），因此会释放（dealloc）其内存。这是通过向对象发送 dealloc 消息来完成的。

此策略的成功运行需要你作为程序员的谨慎，以确保在程序执行期间适当地递增和递减引用计数。系统会处理其中的一部分，但不是全部，正如你将看到的。

让我们更详细地了解一下引用计数。可以向对象发送 retainCount 消息以获取其引用（或保留）计数。你通常永远不需要使用此方法，但这里为了说明目的（参见程序 17.1）它很有用。请注意，它返回类型为 NSUInteger 的无符号整数。

### 程序 17.1

```
// Introduction to reference counting
```

```
#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSValue.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSNumber *myInt = [NSNumber numberWithInteger: 100];
    NSNumber *myInt2;
    NSMutableArray *myArr = [NSMutableArray array];

    NSLog (@"myInt retain count = %lx",
           (unsigned long) [myInt retainCount]);

    [myArr addObject: myInt];
    NSLog (@"after adding to array = %lx",
           (unsigned long) [myInt retainCount]);

    myInt2 = myInt;
    NSLog (@"after assignment to myInt2 = %lx",
           (unsigned long) [myInt retainCount]);

    [myInt retain];
    NSLog (@"myInt after retain = %lx",
           (unsigned long) [myInt retainCount]);

    NSLog (@"myInt2 after retain = %lx",
        (unsigned long) [myInt2 retainCount]);

    [myInt release];
    NSLog (@"myInt after release = %lx",
        (unsigned long) [myInt retainCount]);

    [myArr removeObjectAtIndex: 0];
    NSLog (@"myInt after removal from array = %lx",
        (unsigned long) [myInt retainCount]);

    [pool drain];
    return 0;
}
```

### 程序 17.1 输出

```
myInt retain count = 1
after adding to array = 2
after assignment to myInt2 = 2
myInt after retain = 3
myInt2 after retain = 3
after release = 2
after removal from array = 1
```

NSNumber 对象 myInt 被设置为整数值 100，输出显示其初始保留计数为 1。接下来，该对象使用 addObject: 方法被添加到数组 myArr 中。请注意，其引用计数随后变为 2。addObject: 方法会自动完成此操作；如果你查看 addObject: 方法的文档，会看到对此的描述。将对象添加到任何类型的集合中都会递增其保留计数。这意味着如果你随后释放已添加的对象，它仍将来自数组内部的有效引用，并且不会被释放。

接下来，你将 myInt 赋值给 myInt2。请注意，这不会递增引用计数——这日后可能意味着潜在的麻烦。例如，如果 myInt 的引用计数被递减到 0 且其空间被释放，myInt2 将持有一个无效的对象引用（请记住，将 myInt 赋值给 myInt2 不会复制实际对象——只会复制内存中指向对象位置的指针）。

由于 myInt 现在有另一个引用（通过 myInt2），你通过向其发送 retain 消息来递增其引用计数。这是在程序 17.1 的下一行中完成的。如你所见，发送 retain 消息后，其引用计数变为 3。第一个引用是实际对象本身；第二个来自数组，第三个来自赋值。虽然将元素存储在数组中会自动递增引用计数，但将其赋值给另一个变量不会，因此你必须自己执行此操作。从输出中可以看到，myInt 和 myInt2 的引用计数均为 1；这是因为它们都引用内存中的同一个对象。

假设你在程序中已使用完 myInt 对象。你可以通过向该对象发送 release 消息来告知系统。如你所见，其引用计数随后从 3 回落到 2。因为它不是 0，所以对象的其他引用（来自数组和通过 myInt2）仍然有效。只要对象的引用计数不为 0，系统就不会释放该对象所占用的内存。

如果你使用 removeObjectAtIndex: 方法从数组 myArr 中移除第一个元素，你会注意到 myInt 的引用计数会自动递减到 1。一般来说，从任何集合中移除对象的副作用是递减其引用计数。这意味着以下代码序列可能会导致麻烦：

```
myInt = [myArr objectAtIndex: 0];
...
[myArr removeObjectAtIndex: 0];
...
```

这是因为，在这种情况下，如果 removeObjectAtIndex: 方法被调用且 myInt 的引用计数递减到 0，myInt 引用的对象可能会变得无效。当然，解决方法是在从数组中检索 myInt 后对其执行 retain 操作，这样其他地方对其引用的变化就无关紧要了。

### 引用计数与字符串

程序 17.2 展示了引用计数如何作用于字符串对象。

### 程序 17.2

```
// Reference counting with string objects

#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>
#import <Foundation/NSArray.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString
        *myStr1 = @"Constant string";
    NSString
        *myStr2 = [NSString stringWithString: @"string 2"];
    NSMutableString
        *myStr3 = [NSMutableString stringWithString: @"string 3"];
    NSMutableArray
        *myArray = [NSMutableArray array];

    NSLog (@"retain count: myStr1: %lx, myStr2: %lx, myStr3: %lx",
        (unsigned long) [myStr1 retainCount],
        (unsigned long) [myStr2 retainCount],
        (unsigned long) [myStr3 retainCount]);

    [myArray addObject: myStr1];




## 第 17 章 内存管理

```
[myArr addObject: myStr2];
[myArr addObject: myStr3];

NSLog (@"Retain count: myStr1 %lx, myStr2: %lx, myStr3: %lx",
(unsigned long) [myStr1 retainCount],
(unsigned long) [myStr2 retainCount],
(unsigned long) [myStr3 retainCount]);

[myArr addObject: myStr1];
[myArr addObject: myStr2];
[myArr addObject: myStr3];

NSLog (@"Retain count: myStr1 %lx, myStr2: %lx, myStr3: %lx",
(unsigned long) [myStr1 retainCount],
(unsigned long) [myStr2 retainCount],
(unsigned long) [myStr3 retainCount]);

[myStr1 retain];
[myStr2 retain];
[myStr3 retain];

NSLog (@"Retain count: myStr1 %lx, myStr2: %lx, myStr3: %lx",
(unsigned long) [myStr1 retainCount],
(unsigned long) [myStr2 retainCount],
(unsigned long) [myStr3 retainCount]);

// Bring the reference count of myStr3 back down to 2

[pool drain];
return 0;
}
```

### 程序 17.2 输出

```
Retain count: myStr1: ffffffff, myStr2: ffffffff, myStr3: 1
Retain count: myStr1: ffffffff, myStr2: ffffffff, myStr3: 2
Retain count: myStr1: ffffffff, myStr2: ffffffff, myStr3: 3
```

NSString 对象 myStr1 被赋值为 NSString * @"Constant string"。常量字符串在内存中的分配方式与其他对象不同。常量字符串没有引用计数机制，因为它们永远不会被释放。这就是为什么当向 myStr1 发送 retainCount 消息时，它返回的值为 0xfffffffe。（该值实际上在标准头文件 <limits.h> 中定义为最大可能的无符号整数值，即 UINT_MAX。）

> **注意**
> 显然，在某些系统上，Program 17.2 中常量字符串返回的保留计数为 0x7fffffff（而不是 0xffffffff），这是最大可能的有符号整数值，即 INT_MAX。

请注意，同样适用于用常量字符串初始化的不可变字符串对象。它也没有保留计数，这一点由显示的 myStr2 保留计数所验证。

> **注意**
> 这里系统很聪明，能够确定不可变字符串对象是由常量字符串对象初始化的。在 Leopard 发布之前，并未进行此优化，myStr2 会有一个保留计数。

在语句

```
NSMutableString *myStr3 = [NSMutableString stringWithString: @"string 3"];
```

中，变量 myStr3 被设置为由常量字符串 @"string 3" 的副本构成的字符串。必须制作字符串的副本，因为向 NSMutableString 类发送了 stringWithString: 消息，表明字符串内容在程序执行过程中可能会更改。由于常量字符串的内容不能更改，系统不能仅将 myStr3 变量设置为指向常量字符串 @"string 3"，就像对 myStr2 所做的那样。

因此，字符串对象 myStr3 确实有一个引用计数，这一点由输出所验证。引用计数可以通过将字符串添加到数组或向其发送 retain 消息来更改，这一点由最后两个 NSLog 调用的输出所验证。Foundation 的 stringWithString: 方法在创建此对象时将其添加到自动释放池中。Foundation 的数组方法也将数组 myArr 添加到池中。

在自动释放池本身被释放之前，myStr3 被释放。这使其引用计数降至 2。然后，自动释放池的释放将此对象的引用计数递减至 0，导致其被释放。这是如何发生的？当自动释放池被释放时，池中的每个对象会为每次收到 autorelease 消息而收到一条 release 消息。因为字符串对象 myStr3 在 stringWithString: 方法创建它时被添加到自动释放池中，所以它会收到一条 release 消息。这使其引用计数降至 1。当自动释放池中的数组被释放时，其每个元素也会被释放。因此，当 myArr 从池中被释放时，其每个元素（包括 myStr3）都会收到 release 消息。这使其引用计数降至 0，从而导致其被释放。

必须小心不要过度释放对象。在 Program 17.2 中，如果在池被释放之前将 myStr3 的引用计数降至 2 以下，池中将包含对无效对象的引用。然后，当池被释放时，对无效对象的引用很可能会导致程序以段错误异常终止。

### 引用计数与实例变量

在处理实例变量时，您也必须注意引用计数。
例如，回顾 AddressCard 类中的 setName: 方法：

```
-(void) setName: (NSString *) theName
{
    [name release];
    name = [[NSString alloc] initWithString: theName];
}
```

412 第 17 章 内存管理

假设我们改为这样定义 `setName:`，并且不让它持有其名称对象的所有权：

```
-(void) setName: (NSString *) theName
{
    name = theName;
}
```

此版本的方法获取表示人名的字符串，并将其存储在 name 实例变量中。这看似简单直接，但请考虑以下方法调用：

```
NSString *newName;
...
[myCard setName: newName];
```

假设 `newName` 是您想添加到地址卡的人名的临时存储空间，并且稍后您想释放它。您认为 `myCard` 中的 name 实例变量会发生什么？其 name 字段将不再有效，因为它将引用一个已被销毁的对象。这就是为什么您的类需要拥有其自身成员对象的原因。您不必担心这些对象会被意外释放或修改。

接下来的几个示例将更详细地说明这一点。让我们先定义一个名为 `ClassA` 的新类，它具有一个实例变量：一个名为 `str` 的字符串对象。您只需为该变量编写 setter 和 getter 方法。我们这里不合成这些方法，而是亲自编写它们，以便清楚地了解正在发生的事情。

### Program 17.3

```
// Introduction to reference counting

#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>

@interface ClassA: NSObject
{
    NSString *str;
}

-(void) setStr: (NSString *) s;
-(NSString *) str;
@end

@implementation ClassA
-(void) setStr: (NSString *) s
{
    str = s;
}
-(NSString *) str
{
    return str;
}
@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableString *myStr = [[NSMutableString stringWithString: @"A string"]];
    ClassA *myA = [[ClassA alloc] init];

    NSLog (@"myStr retain count: %x", [myStr retainCount]);

    [myA setStr: myStr];
    NSLog (@"myStr retain count: %x", [myStr retainCount]);

    [myA release];
    [pool drain];

    return 0;
}
```

### 程序 17.3 输出

myStr retain count: 1
myStr retain count: 1

该程序只是分配一个名为 myA 的 ClassA 对象，然后调用 setter 方法将其设置为由 myStr 指定的 NSString 对象。myStr 的引用计数在调用 setStr 方法之前和之后都是 1，正如您所期望的那样，因为该方法只是将其参数的值存储在其实例变量 str 中。然而，再次强调，如果程序在调用 setStr 方法后释放了 myStr，则存储在 str 实例变量中的值将变得无效，因为其引用计数将递减到 0，并且其引用对象所占用的内存空间将被释放。

在 Program 17.3 中，当自动释放池被释放时就会发生这种情况。尽管我们没有显式地将其添加到该池中，但当我们使用 stringWithString: 方法创建字符串对象 myStr 时，该方法将其添加到了自动释放池中。当池被释放时，myStr 也被释放。因此，在池释放后尝试访问它将是无效的。

程序 17.4 对 setStr: 方法进行了修改，以保留 str 的值。这可以防止其他人稍后释放 str 引用的对象。





## 程序 17.4

```objc
// Retaining objects
#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>
#import <Foundation/NSArray.h>

@interface ClassA: NSObject
{
    NSString *str;
}

-(void) setStr: (NSString *) s;
-(NSString *) str;
@end

@implementation ClassA
-(void) setStr: (NSString *) s
{
    str = s;
    [str retain];
}

-(NSString *) str
{
    return str;
}
@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *myStr = [[NSString alloc] initWithString: @"A string"];
    ClassA *myA = [[ClassA alloc] init];

    NSLog (@"myStr retain count: %x", [myStr retainCount]);

    [myA setStr: myStr];
    NSLog (@"myStr retain count: %x", [myStr retainCount]);

    [myStr release];
    NSLog (@"myStr retain count: %x", [myStr retainCount]);

    [myA release];
    [pool drain];

    return 0;
}
```

## 程序 17.4 输出

```
myStr retain count: 1
myStr retain count: 2
myStr retain count: 1
```

可以看到，在调用 `setStr:` 方法后，`myStr` 的保留计数增加到 2，因此这个特定问题已得到解决。随后在程序中释放 `myStr`，其通过实例变量的引用仍然有效，因为其保留计数仍为 1。

由于你在程序中使用 `alloc` 分配了 `myA`，你仍有责任自行释放它。如果不想自己操心释放，可以通过向其发送 `autorelease` 消息将其添加到自动释放池中：

```
[myA autorelease];
```

如果需要，可以在对象分配后立即执行此操作。请记住，将对象添加到自动释放池并不会释放它或使其失效；它只是将其标记为稍后释放。你可以继续使用该对象，直到它被释放（deallocated），这发生在池被释放且此时对象的保留计数变为 0 时。

你可能仍然发现了一些潜在问题。你的 `setStr:` 方法确实保留了作为参数传入的字符串对象，但该字符串对象何时被释放？另外，你正在覆盖的实例变量 `str` 的旧值又该如何处理？难道不应该释放其值以释放内存吗？程序 17.5 为这个问题提供了解决方案。

## 程序 17.5

```
// Introduction to reference counting

#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>
#import <Foundation/NSArray.h>

@interface ClassA: NSObject
{
    NSString *str;
}

-(void) setStr: (NSString *) s;
-(NSString *) str;
-(void) dealloc;
@end

@implementation ClassA
-(void) setStr: (NSString *) a
{

// free up old object since we're done with it
// [str autorelease];

// retain argument in case someone else releases it
str = [a retain];
}

-(NSString *) str
{
return str;
}

-(void) dealloc {
NSLog (@"ClassA dealloc");
[str release];
[super dealloc];
}

int main (int argc, char * argv[])
{
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
NSString *myStr = [[NSString alloc] initWithString: @"A string"];
ClassA *myA = [[ClassA alloc] init];

NSLog (@"myStr retain count: %x", [myStr retainCount]);
[myA autorelease];

[myA setStr: myStr];
NSLog (@"myStr retain count: %x", [myStr retainCount]);

[pool drain];

return 0;
}
```

## 第 17 章 内存管理

## 程序 17.5 输出

myStr 保留计数: 1
myStr 保留计数: 2
ClassA dealloc

`setStr:` 方法首先将当前存储在 `str` 实例变量中的内容自动释放。也就是说，它将其标记为稍后释放。如果在程序执行过程中该方法可能被多次调用，以将同一字段设置为不同值，这一点非常重要。每次存储新值时，都应将旧值标记为释放。释放旧值后，新值会被保留并存储在 `str` 字段中。消息表达式

```
str = [a retain];
```

利用了 `retain` 方法返回其接收者这一特性。

注意。如果 `str` 变量为 nil，那也不是问题。Objective-C 运行时将所有实例变量初始化为 nil，向 nil 发送消息也是可以的。

`dealloc` 方法并不新鲜；你在第 15 章“数字、字符串和集合”中，通过 AddressBook 和 AddressCard 类已经接触过它。重写 `dealloc` 提供了一种整洁的方式，在 `str` 实例变量引用的对象内存即将被释放（即其保留计数变为 0）时处理掉最后一个对象。在这种情况下，系统会调用从 NSObject 继承的 `dealloc` 方法，而你通常不希望重写它。对于在方法中重新保留、使用 `alloc` 分配或复制（使用下一章讨论的某个复制方法）的对象，你可能需要重写 `dealloc`，以便有机会释放它们。语句

```
[str release];
```

```
[super dealloc];
```

首先释放 `str` 实例变量，然后调用父类的 `dealloc` 方法来完成工作。

`NSLog` 调用被放置在 `dealloc` 方法中，以便在调用时显示一条消息。我们这样做只是为了验证当自动释放池被释放时，类对象是否被正确释放。

你可能已经发现 `setStr:` 设置器方法的最后一个陷阱。再看一遍程序 17.5。假设 `myStr` 是一个可变字符串而不是不可变字符串，并且进一步假设在调用 `setStr:` 后 `myStr` 中的一个或多个字符被更改了。由于 `myStr` 引用的字符串和实例变量引用的字符串引用的是同一个对象，对 `myStr` 引用的字符串所做的更改也会影响实例变量引用的字符串。请重读最后一句，确保你理解这一点。还要意识到，将 `myStr` 设置为完全新的字符串对象不会引起这个问题。只有当字符串的一个或多个字符以某种方式被修改时，问题才会发生。

解决这个特定问题的方法是，如果你想保护字符串并使其完全独立于设置器的参数，就在设置器内部创建字符串的副本。这就是为什么你在第 15 章的 `setName:` 和 `setEmail:` AddressCard 方法中选择复制 name 和 email 成员的原因。

### 自动释放池示例

让我们看看本章的最后一个程序示例，以确保你真正理解引用计数、保留以及释放/自动释放对象的工作原理。请查看程序 17.6，它定义了一个名为 Foo 的虚拟类，具有一个实例变量，并且只有继承的方法。

### 程序 17.6

```
#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>

@interface Foo: NSObject
{
 int x;
}
@end

@implementation Foo
@end

int main (int argc, char *argv[])
{
 NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
 Foo *myFoo = [ [Foo alloc] init];

 NSLog (@"myFoo retain count = %x", [myFoo retainCount]);

 [pool drain];
 NSLog (@"after pool drain = %x", [myFoo retainCount]);

 pool = [[NSAutoreleasePool alloc] init];
 [myFoo autorelease];
 NSLog (@"after autorelease = %x", [myFoo retainCount]);

 [myFoo retain];
 NSLog (@"after retain = %x", [myFoo retainCount]);

 [pool drain];
 NSLog (@"after second pool drain = %x", [myFoo retainCount]);

 [myFoo release];
 return 0;
}
```

### 程序 17.6 输出

myFoo 保留计数 = 1
池释放后 = 1
自动释放后 = 1
保留后 = 2
第二次池释放后 = 1

该程序分配一个新的 `Foo` 对象并将其赋值给变量 `myFoo`。其初始保留计数为 1，正如你已经看到的那样。该对象尚未成为自动释放池的一部分，因此释放池不会使对象失效。然后分配一个新池，并通过向 `myFoo` 发送 `autorelease` 消息将其添加到池中。请注意，其引用计数没有变化，因为将对象添加到自动释放池不会影响其引用计数——它只是将其标记为稍后释放。

接下来，你向 `myFoo` 发送 `retain` 消息。这会将其引用计数更改为 2。当你第二次释放池时，`myFoo` 的引用计数会减 1，因为它之前已收到 `autorelease` 消息，因此在池被释放时会收到 `release` 消息。

由于 `myFoo` 在池被释放前已被保留，其递减后的引用计数仍大于 0。因此，`myFoo` 经受住了池释放，仍然是一个有效对象。当然，你现在必须自己释放它，我们在程序 17.6 中正是如此，以便正确清理并避免内存泄漏。

如果你对自动释放池的解释仍感到有些模糊，请重读此说明。当你理解程序 17.6 时，你将彻底理解自动释放池及其工作原理。

### 内存管理规则总结

让我们总结一下你在本章中关于内存管理所学到的内容：

- 释放对象可以释放其内存，如果你在程序执行过程中创建许多对象，这可能是一个问题。一个好规则是，在使用完自己创建或保留的对象时将其释放。
- 发送 `release` 消息不一定会销毁对象。当对象的引用计数递减到 0 时，对象被销毁。系统通过向对象发送 `dealloc` 消息来释放其内存。
- 自动释放池在池本身被释放时提供对象的自动释放。系统通过向池中每个对象发送 `release` 消息来实现这一点，发送次数等于该对象被自动释放的次数。自动释放池中每个引用计数降至 0 的对象都会收到 `dealloc` 消息以销毁对象。
- 如果你在方法中不再需要某个对象，但需要返回它，请向其发送 `autorelease` 消息以将其标记为稍后释放。`autorelease` 消息不会影响对象的引用计数。因此，它使对象可以被消息发送者使用，但在自动释放池被释放时仍可稍后释放。
- 当你的应用程序终止时，无论对象是否在自动释放池中，其占用的所有内存都会被释放。





## 第 17 章 内存管理

- 当你开发更复杂的应用程序（例如 Cocoa 应用程序）时，自动释放池可以在程序执行期间创建和销毁（对于 Cocoa 应用程序，每次发生事件时都会发生）。在这种情况下，如果你希望确保当自动释放池本身被释放时，你的对象能够幸免于自动释放，你需要显式地对其执行 retain 操作。所有引用计数大于其收到的自动释放消息数量的对象都将在池释放后存活。

- 如果你直接使用 alloc 或 copy 方法（或使用 allocWithZone:、copyWithZone: 或 mutableCopy 方法）创建对象，你有责任释放它。每次你对对象执行 retain 操作时，都应该对该对象执行 release 或 autorelease 操作。

- 你不必担心释放由前一条规则中未提及的方法返回的对象。这不是你的责任；那些方法应该已经对这些对象执行了 autorelease 操作。这就是为什么你最初需要在程序中创建自动释放池的原因。stringWithString: 等方法会通过向新创建的字符串对象发送 autorelease 消息，将其自动添加到池中。如果你没有设置池，你会收到一条消息，指出你尝试在没有池的情况下对对象执行 autorelease 操作。

### 垃圾回收

到目前为止，本书中你创建的程序都运行在内存托管的运行时环境中。前几节总结的内存管理规则适用于这种环境，在这种环境中，你需要处理自动释放池、与保留和释放对象相关的问题以及对象所有权。

从 Objective-C 2.0 开始，一种称为垃圾回收的替代内存管理形式可用。使用垃圾回收时，你不必担心保留和释放对象、自动释放池或保留计数。系统会自动跟踪哪些对象拥有哪些其他对象，并在程序执行期间需要空间时自动释放（或垃圾回收）不再被引用的对象。

如果事情可以如此简单，为什么我们不在整本书中都利用垃圾回收，跳过所有关于内存管理的讨论呢？有三个原因：首先，即使在支持垃圾回收的环境中，最好也要知道谁拥有你的对象，并跟踪你何时不再需要它们：这会让你在编写代码时更加严谨，因为你将理解对象之间的关系以及它们在程序中的生命周期。

第二个原因，如前面所述，是 iPhone 运行时环境不支持垃圾回收，因此在为该平台开发程序时你没有选择。

第三个原因适用于你计划编写库例程、插件或共享代码的情况。由于该代码可能被加载到支持垃圾回收或不支持垃圾回收的进程中，因此它必须能够在两种环境下工作。这意味着，你需要使用本书中描述的内存管理技术编写代码。这也意味着你需要在禁用和启用垃圾回收的情况下测试你的代码。

如果你决定使用垃圾回收，则必须在使用 Xcode 构建程序时将其打开。你可以通过“项目 > 编辑项目设置”菜单完成此操作。在“GCC 4.0 – 代码生成”设置下，你会看到一个名为“Objective-C 垃圾回收”的设置。将其从默认值“不支持”更改为“必需”，指定你的程序将在启用自动垃圾回收的情况下构建（参见图 17.1）。

![](img/baa6a987bf81f56f303131b940ee64a8_431_0.png)

### 图 17.1 启用垃圾回收。

启用垃圾回收后，你的程序仍然可以调用 retain、autorelease、release 和 dealloc 方法。但是，这些调用都将被忽略。这样一来，你可以开发一个既能在内存托管环境下运行，也能在垃圾回收环境下运行的程序。然而，这也意味着，如果你的代码需要在两种环境下运行，你就不能在提供的 dealloc 方法中执行任何工作。这是因为，如所述，启用垃圾回收时会忽略 dealloc 调用。

> **注意**
> 
> 本章描述的内存管理技术足以应付大多数应用程序。然而，在更高级的情况下，例如编写多线程应用程序时，你可能需要做更多工作。要了解这些问题以及与垃圾回收相关的其他问题，请参阅附录 D，“资源。”

## 练习

- 1. 编写一个程序来测试在字典中添加和删除条目对你添加和删除的对象的引用计数的影响。

- 2. 你认为 NSArray 的 replaceObjectAtIndex:withObject: 方法会对数组中被替换对象的引用计数产生什么影响？它会对放入数组中的对象产生什么影响？编写一个程序来测试它。然后查阅关于该方法的文档以验证你的结果。

- 3. 回到你在第一部分“Objective-C 语言”中使用的 Fraction 类。为方便起见，它列在附录 D，“资源”中。修改该类以在 Foundation 框架下工作。然后在各种 MathOps 类别方法中根据需要添加消息，将每次运算产生的分数添加到自动释放池中。完成后，你能写出这样的语句吗：
  `[[fraction add: fraction] print];`
  而不泄漏内存？请解释你的答案。

- 4. 回到第 15 章中的 AddressBook 和 AddressCard 示例。修改每个 dealloc 方法，使其在方法被调用时打印一条消息。然后运行一些使用这些类的示例程序，以确保在到达 main 的末尾之前，程序中使用的每个 AddressBook 和 AddressCard 对象都会收到 dealloc 消息。

- 5. 选择本书中的任意两个程序，在启用垃圾回收的情况下在 Xcode 中构建和运行它们。验证当垃圾回收开启时，retain、autorelease 和 release 等方法调用会被忽略。

## 第 18 章 对象复制

本章讨论了复制对象所涉及的一些细微差别。我们介绍了浅拷贝与深拷贝的概念，并讨论了如何在 Foundation 框架下制作副本。

第 8 章“继承”讨论了当你使用简单的赋值语句将一个对象赋给另一个对象时会发生什么，例如：

```
origin = pt;
```

在此示例中，origin 和 pt 都是我们像这样定义的 XYPoint 对象：

```
@interface XYPoint: NSObject
{
    int x;
    int y;
}
...
@end
```

请记住，赋值的效果只是将对象 pt 的地址复制到 origin。在赋值操作结束时，两个变量都指向内存中的同一位置。使用诸如

```
[origin setX: 100 andY: 200];
```

这样的消息更改实例变量，会更改 origin 和 pt 变量引用的 XYPoint 对象的 x,y 坐标，因为它们都引用内存中的同一个对象。

同样的情况也适用于 Foundation 对象。将一个变量赋给另一个变量只是创建对对象的另一个引用（但不会增加引用计数，如第 17 章“内存管理”中所述）。因此，如果 dataArray1 和 dataArray2 都是 NSMutableArray 对象，以下语句会从两个变量引用的同一个数组中删除第一个元素：

```
dataArray2 = dataArray1;
[dataArray2 removeObjectAtIndex: 0];
```

### copy 和 mutableCopy 方法

Foundation 类实现了名为 copy 和 mutableCopy 的方法，你可以使用它们来创建对象的副本。这是通过实现符合 <NSCopying> 协议的方法来制作副本的。如果你的类需要区分对象的可变副本和不可变副本，你还必须根据 <NSMutableCopying> 协议实现一个方法。你将在本节稍后学习如何做到这一点。

回到 Foundation 类的 copy 方法，给定前一节中描述的两个 NSMutableArray 对象 dataArray2 和 dataArray，语句

```
dataArray2 = [dataArray mutableCopy];
```

在内存中创建 dataArray 的新副本，复制其所有元素。随后，执行语句

```
[dataArray2 removeObjectAtIndex: 0];
```

会从 dataArray2 中删除第一个元素，但不会从 dataArray 中删除。程序 18.1 说明了这一点。

### 程序 18.1

```
#import <Foundation/NSObject.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
                             @"one", @"two", @"three", @"four", nil];
    NSMutableArray *dataArray2;

    // simple assignment
    dataArray2 = dataArray;
    [dataArray2 removeObjectAtIndex: 0];

    NSLog (@"dataArray: ");
    for (NSString *elem in dataArray)
        NSLog (@" %@", elem);
    NSLog (@"dataArray2: ");
    for (NSString *elem in dataArray2)
        NSLog (@" %@", elem);

    // try a Copy, then remove the first element from the copy




```objective-c
dataArray2 = [dataArray mutableCopy];
[dataArray2 removeObjectAtIndex: 0];

NSLog (@"dataArray: ");
for ( NSString *elem in dataArray )
    NSLog (@" %@", elem);

NSLog (@"dataArray2: ");
for ( NSString *elem in dataArray2 )
    NSLog (@" %@", elem);

[dataArray2 release];
[pool drain];

return 0;
}
```

### 程序 18.1 输出

```
dataArray:
two
three
four
dataArray2:
two
three
four
dataArray:
one
three
four
dataArray2:
two
three
four
```

该程序定义可变数组对象 dataArray，并将其元素分别设置为字符串对象 @"one"、@"two"、@"three" 和 @"four"。

如前所述，赋值语句
dataArray2 = dataArray;
仅在内存中创建对同一数组对象的另一个引用。当你从 dataArray2 移除第一个对象，随后打印两个数组对象的元素时，第一个元素（字符串 @"one"）从两个数组对象引用中消失，这并不奇怪。

接下来，你创建 dataArray 的可变副本，并将生成的副本赋值给 dataArray2。这在内存中创建了两个不同的可变数组，均包含三个元素。现在，当你从 dataArray2 移除第一个元素时，这不会影响 dataArray 的内容，正如程序输出的最后两行所验证的那样。

请注意，对象的可变副本并不要求被复制的对象本身是可变的。不可变副本亦然：你可以对可变对象制作不可变副本。

另外，在复制数组时，复制操作会自动递增数组中每个元素的保留计数。因此，如果你复制了一个数组，随后释放原始数组，副本仍然包含有效元素。

由于程序使用 mutableCopy 方法制作了 dataArray 的副本，你有责任释放其内存。上一章介绍了这样一条规则：你有责任释放使用任一复制方法创建的对象。这解释了为什么在程序 18.1 末尾附近包含了这一行：

```
[dataArray2 release];
```

### 浅拷贝与深拷贝

程序 18.1 使用不可变字符串填充 dataArray 的元素（回顾一下，常量字符串对象是不可变的）。在程序 18.2 中，你将改用可变字符串填充它，以便可以更改数组中的某个字符串。请查看程序 18.2，看看你是否理解其输出。

### 程序 18.2

```objective-c
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
                                 [NSString stringWithString: @"one"],
                                 [NSMutableString stringWithString: @"two"],
                                 [NSMutableString stringWithString: @"three"],
                                 nil];
    NSMutableArray *dataArray2;
    NSMutableArray *mStr;
    NSLog (@"dataArray: ");
    for (NSString *elem in dataArray)
        NSLog (@" %@", elem);
// make a copy, then change one of the strings
dataArray2 = [dataArray mutableCopy];

mStr = [dataArray objectAtIndex: 0];
[mStr appendString: @"ONE"];

NSLog (@"dataArray:  @" );
for ( NSString *elem in dataArray )
    NSLog (@"  %@", elem );

NSLog (@"dataArray2: @" );
for ( NSString *elem in dataArray2 )
    NSLog (@"  %@", elem );

[dataArray2 release];
[pool drain];
return 0;
}
```

### 程序 18.2 输出

```
dataArray:
one
two
three
dataArray:
oneONE
two
three
dataArray2:
oneONE
two
three
```

你使用以下语句获取了 dataArray2 的第一个元素：

```
mStr = [dataArray2 objectAtIndex: 0];
```

然后你使用以下语句将字符串 @"ONE" 追加到它：

```
[mStr appendString: @"ONE"];
```

请注意原始数组及其副本的第一个元素的值：两者都被修改了。也许你能理解为什么 dataArray 的第一个元素被更改了，但不明白为什么它的副本也被更改了。当你从集合中获取一个元素时，你得到的是对该元素的新引用，而不是新副本。因此，当在 dataArray 上调用 objectAtIndex: 方法时，返回的对象指向内存中与 dataArray 第一个元素相同的对象。随后修改字符串对象 mStr 会产生副作用，也会更改 dataArray 的第一个元素，正如你从输出中所见。

但你制作的副本呢？为什么它的第一个元素也被更改了？这是因为默认情况下副本是浅拷贝。因此，当使用 mutableCopy 方法复制数组时，内存中为新数组对象分配了空间，并将各个元素复制到新数组中。但是，将数组中的每个元素从原始位置复制到新位置，仅意味着将数组中一个元素的引用复制到另一个元素。最终结果是，两个数组的元素都引用内存中的相同字符串。这与将一个对象赋值给另一个对象没有区别，我们在本章开头已经介绍过。

要制作数组中每个元素的独立副本，你必须执行深拷贝。这意味着制作数组中每个对象内容的副本，而不仅仅是对象引用的副本（想想如果数组元素本身是一个数组对象，这意味着什么）。但是，当你对 Foundation 类使用 copy 或 mutableCopy 方法时，默认不会执行深拷贝。在第 19 章“归档”中，我们将展示如何使用 Foundation 的归档功能来创建对象的深拷贝。

例如，当你复制数组、字典或集合时，会得到该集合的新副本。但是，如果你想对一个集合进行更改而不更改其副本，你可能需要自行制作各个元素的副本。例如，如果你想更改程序 18.2 中 dataArray2 的第一个元素，但不更改 dataArray，你可以制作一个新字符串（使用 stringWithString: 等方法），并将其存储到 dataArray2 的第一个位置，如下所示：

```
mStr = [NSMutableString stringWithString: [dataArray2 objectAtIndex: 0]];
```

然后，你可以对 mStr 进行更改，并使用 replaceObjectAtIndex:withObject: 方法将其添加到数组中，如下所示：

```
[mStr appendString: @"ONE!"];
[dataArray2 replaceObjectAtIndex: 0 withObject: mStr];
```

希望你意识到，即使在数组中替换了对象后，mStr 和 dataArray2 的第一个元素仍引用内存中的同一对象。因此，程序中对 mStr 的后续更改也会更改数组的第一个元素。如果这不是你想要的，你始终可以释放 mStr 并分配一个新实例，因为 replaceObjectAtIndex:withObject: 方法会自动保留对象。

## 第 18 章 对象复制

### 实现 <NSCopying> 协议

如果你尝试在自己的类上使用 copy 方法——例如，在你的地址簿类上，如下所示：

```
NewBook = [myBook mutableCopy];
```

你会收到类似这样的错误消息：

```
*** -[AddressBook copyWithZone:]: selector not recognized
*** Uncaught exception:
*** -[AddressBook copyWithZone:]: selector not recognized
```

如前所述，要在自己的类中实现复制功能，必须根据 <NSCopying> 协议实现一两个方法。

我们现在展示如何为你的 Fraction 类添加一个复制方法，该类在第一部分“Objective-C 2.0 语言”中被广泛使用。请注意，这里描述的复制策略技术对你自己的类也同样适用。如果这些类是任何 Foundation 类的子类，你可能需要实现更复杂的复制策略。你必须考虑到超类可能已经实现了自己的复制策略。

请回顾，你的 Fraction 类包含两个名为 numerator 和 denominator 的整型实例变量。要制作其中一个对象的副本，必须为新分数分配空间，然后将两个整数的值简单地复制到新分数中。

当你实现 <NSCopying> 协议时，你的类必须实现 copyWithZone: 方法来响应复制消息。（类消息只是向你的类发送一个参数为 nil 的 copyWithZone: 消息。）如果你想区分可变副本和不可变副本，如前所述，你还需要根据 <NSMutableCopying> 协议实现 mutableCopyWithZone: 方法。如果同时实现这两个方法，copyWithZone: 应该返回不可变副本，而 mutableCopyWithZone: 应该返回可变副本。对象的可变副本并不要求被复制的对象本身也是可变的（反之亦然）；想要对不可变对象制作可变副本（例如字符串对象）是完全合理的。

@interface 指令应如下所示：

```
@interface Fraction: NSObject <NSCopying>
```

Fraction 是 NSObject 的子类，并符合 NSCopying 协议。





## 430 第 18 章 对象复制

在实现文件 Fraction.m 中，为你的新方法添加以下定义：

```
-(id) copyWithZone: (NSZone *) zone
{
    Fraction *newFract = [[Fraction allocWithZone: zone] init];
    [newFract setTo: numerator over: denominator];
    return newFract;
}
```

zone 参数与你在程序中可以分配和使用的不同内存区域有关。只有在编写分配大量内存的应用程序，并希望通过将内存分组到这些区域来优化分配时，才需要处理这些区域。你可以将传递给 copyWithZone: 的值交给名为 allocWithZone: 的内存分配方法。该方法在指定区域中分配内存。

分配新的 Fraction 对象后，将接收者的 numerator 和 denominator 变量复制到其中。copyWithZone: 方法应该返回对象的新副本，你就在你的方法中这样做。

### 程序 18.3

// 复制分数

```
#import "Fraction.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *f1 = [[Fraction alloc] init];
    Fraction *f2;

    [f1 setTo: 2 over: 5];
    f2 = [f1 copy];

    [f2 setTo: 1 over: 3];

    [f1 print];
    [f2 print];

    [f1 release];
    [f2 release];
    [pool drain];

    return 0;
}
```

### 程序 18.3 输出

2/5
1/3

该程序创建一个名为 f1 的 Fraction 对象并将其设置为 2/5。然后它调用 copy 方法来创建副本，这会向你的对象发送 copyWithZone: 消息。该方法创建一个新的 Fraction，将 f1 的值复制到其中，并返回结果。回到 main 中，你将该结果赋给 f2。随后将 f2 中的值设置为分数 1/3，验证这对原始分数 f1 没有影响。将程序中读取为

```
f2 = [f1 copy];
```

的行更改为：

```
f2 = f1;
```

并删除程序末尾对 f2 的 release，以查看你将获得的不同结果。

如果你的类可能被子类化，你的 copyWithZone: 方法将被继承。在这种情况下，你应该更改方法中读取为

```
Fraction *newFract = [[Fraction allocWithZone: zone] init];
```

的行，改为读取

```
Fraction *newFract = [[self class] allocWithZone: zone] init];
```

这样，你就从接收副本的类分配一个新对象。（例如，如果它已被子类化为名为 NewFraction 的类，请确保在继承的方法中分配一个新的 NewFraction 对象，而不是 Fraction 对象。）

如果你为一个超类也实现了 <NSCopying> 协议的类编写 copyWithZone: 方法，你应该首先在超类上调用 copy 方法来复制继承的实例变量，然后添加你自己的代码来复制你可能添加到类中的任何其他实例变量（如果有）。

你必须决定是要在类中实现浅拷贝还是深拷贝。只需为你的类的其他用户记录它，让他们知道。

## 432 第 18 章 对象复制

### 在设置器和获取器方法中复制对象

每当你实现设置器或获取器方法时，都应该考虑你在实例变量中存储什么，你在检索什么，以及是否需要保护这些值。例如，当你使用 setName: 方法为 AddressCard 对象设置名称时，请考虑这一点：

```
[newCard setName: newName];
```

假设 newName 是一个包含新卡片名称的字符串对象。假设在设置器例程中，你只是将参数赋给相应的实例变量：

```
-(void) setName: (NSString *) theName
{
    name = theName;
}
```

那么，如果程序后来更改了 newName 中包含的一些字符，你认为会发生什么？它也会无意中更改地址卡中相应的字段，因为两者都引用同一个字符串对象。

如你已经看到，更安全的方法是在设置器例程中复制对象，以防止这种无意的影响。我们通过使用 alloc 方法创建一个新字符串对象，然后使用 initWithString: 将其设置为方法提供的参数值来实现这一点。

你也可以编写一个使用 copy 的 setName: 方法版本，如下所示：

```
-(void) setName: (NSString *) theName
{
    name = [theName copy];
}
```

当然，为了使这个设置器例程对内存管理友好，你应该首先 autorelease 旧值，如下所示：

```
-(void) setName: (NSString *) theName
{
    [name autorelease];
    name = [theName copy];
}
```

如果你在实例变量的属性声明中指定 copy 属性，合成的方法将使用类的 copy 方法（你编写的或继承的）。因此，以下属性声明

```
@property (nonatomic, copy) NSString *name;
```

### 在设置器和获取器方法中复制对象 433

将生成一个表现如下的合成方法：

```
-(void) setName: (NSString *) theName
{
    if (theName == name) {
        [name release];
        name = [theName copy];
    }
}
```

这里使用 nonatomic 告诉系统不要用互斥锁（mutex，互斥）保护属性访问器。编写线程安全代码的人使用互斥锁来防止两个线程同时执行相同的代码，这种情况通常会导致严重问题。但这些锁会减慢程序速度，如果你知道这段代码只会在单线程中运行，可以避免使用它们。

如果未指定 nonatomic 或改为指定 atomic（这是默认值），则你的实例变量将受到互斥锁保护。此外，合成的获取器方法在返回值之前会对实例变量进行 retain 和 autorelease。在非垃圾回收环境中，这可以保护实例变量免遭被设置器方法调用覆盖，该调用在设置新值之前释放实例变量的旧值。获取器方法中的 retain 确保旧值不会被释放。

> > **注意**
> > 尽管在垃圾回收环境中 retain/autorelease 问题无关紧要（回忆那些方法调用被忽略），但互斥锁问题不是。因此，如果你的代码将在多线程环境中运行，请考虑使用 atomic 访问器方法。

关于保护实例变量值的相同讨论也适用于获取器例程。如果你返回一个对象，必须确保对返回值的更改不会影响实例变量的值。在这种情况下，你可以复制实例变量并返回该副本。

回到 copy 方法的实现，如果你正在复制包含不可变对象（例如不可变字符串对象）的实例变量，你可能不需要复制对象的内容。仅通过 retain 对象来创建对该对象的新引用可能就足够了。例如，如果你正在为 AddressCard 类实现 copy 方法，该类包含 name 和 email 成员，那么以下 copyWithZone: 实现就足够了：

```
-(AddressCard *) copyWithZone: (NSZone *) zone
{
    AddressCard *newCard = [[AddressCard allocWithZone: zone] init];
    [newCard retainName: name andEmail: email];
    return newCard;
}
```

## 434 第 18 章 对象复制

```
-(void) retainName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = [theName retain];
    email = [theEmail retain];
}
```

这里没有使用 setNameAndEmail: 方法来复制实例变量，因为该方法会对其参数创建新副本，这将违背本练习的整个目的。相反，你只是使用一个名为 retainName:andEmail: 的新方法保留了两个变量。你本可以直接在 copyWithZone: 方法中设置 newCard 中的两个实例变量，但这涉及指针操作，到目前为止我们一直能够避免。当然，指针操作会更高效，并且不会让该类的用户接触到一个非公开使用的方法 [retainName:andEmail:] ，因此你可能需要在某个时候学习如何做到这一点——只是现在还不需要！

意识到你在这里可以通过保留实例变量（而不是对它们进行完整副本）来应付，因为复制卡片的所有者无法影响原始卡片的 name 和 email 成员。你可能需要花一点时间来验证这是否属实（提示：这与设置器方法有关）。

### 练习

- 1. 根据 NSCopying 协议为 AddressBook 类实现一个 copy 方法。同时实现 mutableCopy 方法是否有意义？为什么或为什么不？

- 2. 修改第8章中定义的 Rectangle 和 XYPoint 类，使其符合 <NSCopying> 协议。为两个类都添加 copyWithZone: 方法。确保 Rectangle 使用 XYPoint 的 copy 方法复制其 XYPoint 成员 origin。为这些类实现可变和不可变副本是否有意义？请解释。

- 3. 创建一个 NSMutableDictionary 字典对象并用一些键/值对填充它。然后创建可变和不可变副本。制作的是深拷贝还是浅拷贝？验证你的答案。

- 4. 在本章实现的 copyWithZone: 方法中，谁负责释放为新 AddressCard 分配的内存？为什么？





## 19 归档

在 Objective-C 术语中，归档是将一个或多个对象以某种格式保存的过程，以便以后可以恢复。这通常涉及将对象写入文件，以便随后读取。本章讨论了两种归档数据的方法：属性列表和键值编码。

### 使用 XML 属性列表进行归档

Mac OS X 应用程序使用 XML 属性列表（或 plist）来存储默认偏好设置、应用程序设置和配置信息等内容，因此了解如何创建和读取它们很有用。但是，它们用于归档目的的用途有限，因为在为数据结构创建属性列表时，不会保留特定的对象类，不会存储对同一对象的多个引用，并且不会保留对象的可变性。

> 注意
> 所谓的“旧式”属性列表以与 XML 属性列表不同的格式存储数据。如果可能，请在程序中坚持使用 XML 属性列表。

如果您的对象是 NSString、NSDictionary、NSArray、NSData 或 NSNumber 类型，可以使用这些类中实现的 writeToFile:atomically: 方法将数据写入文件。在写出字典或数组的情况下，该方法以 XML 属性列表的格式将数据写入文件。程序 19.1 展示了如何将您在第 15 章“数字、字符串和集合”中创建的简单术语表字典作为属性列表写入文件。

### 程序 19.1

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSDictionary.h>
#import <Foundation/NSAutoreleasePool.h>
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSDictionary * glossary = ...;
    ...
    @"abstract class defined so other classes can inherit from it.", @"abstract class",
    @"To implement all the methods defined in a protocol.", @"adopt",
    @"Storing an object for later use. ", @
```

将 writeToFile:atomically: 消息发送到您的字典对象 glossary，导致字典以属性列表的形式写入名为 glossary 的文件。atomically 参数设置为 YES，这意味着您希望写操作先在临时备份文件上执行；成功后，最终数据将移动到指定的名为 glossary 的文件。这是一种保护措施，可防止文件损坏，例如，如果系统在写操作过程中崩溃。在这种情况下，原始 glossary 文件（如果之前存在）不会受到损害。

如果您检查程序 19.1 创建的 glossary 文件的内容，它看起来如下：

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN"
    "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>abstract class</key>
    <string>A class defined so other classes can inherit from it.</string>
    <key>adopt</key>
    <string>To implement all the methods defined in a protocol.</string>
    <key>archiving</key>
    <string>Storing an object for later use. </string>
</dict>
</plist>
```

从创建的 XML 文件可以看出，字典是作为一组键（<key>...</key>）值（<string>...</string>）对写入文件的。

从字典创建属性列表时，字典中的键必须全部是 NSString 对象。数组的元素或字典中的值可以是 NSString、NSArray、NSDictionary、NSData、NSDate 或 NSNumber 对象。

要将 XML 属性列表从文件读入程序，请使用 dictionaryWithContentsOfFile: 或 arrayWithContentsOfFile: 方法。要读回数据，请使用 dataWithContentsOfFile: 方法；要读回字符串对象，请使用 stringWithContentsOfFile: 方法。程序 19.2 读取程序 19.1 中写入的术语表，然后显示其内容。

### 程序 19.2

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSDictionary.h>
#import <Foundation/NSEnumerator.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSDictionary *glossary;

    glossary = [NSDictionary dictionaryWithContentsOfFile: @"glossary"];

    for (NSString *key in glossary )
        NSLog (@"%@: %@", key, [glossary objectForKey: key]);

    [pool drain];
    return 0;
}
```

### 程序 19.2 输出

归档：将对象存储以供以后使用。抽象类：定义为供其他类继承的类。采用：实现协议中定义的所有方法

您的属性列表不需要从 Objective-C 程序创建；属性列表可以来自任何来源。您可以使用简单的文本编辑器创建自己的属性列表，也可以使用位于 Mac OS X 系统 /Developer/Applications/Utilities 目录中的属性列表编辑器程序。

### 使用 NSKeyedArchiver 进行归档

一种更灵活的方法使您可以将任何类型的对象保存到文件，而不仅仅是字符串、数组和字典。这是通过使用 NSKeyedArchiver 类创建键控归档来完成的。

Mac OS X 自版本 10.2 起支持键控归档。在此之前，顺序归档是使用 NSArchiver 类创建的。顺序归档要求归档中的数据必须以写入时的完全相同顺序读回。

键控归档是指归档中的每个字段都有一个名称。当您归档一个对象时，您会为其赋予一个名称或键。当您从归档中检索它时，您会使用相同的键检索它。这样一来，对象可以以任何顺序写入归档并从中检索。此外，如果向类添加或移除了新的实例变量，您的程序可以考虑到这一点。

请注意，NSArchiver 在 iPhone SDK 中不可用。如果您想在 iPhone 上使用归档，必须使用 NSKeyedArchiver。

要使用键控归档，您需要导入

```
#import <Foundation/NSKeyedArchiver.h>
```

程序 19.3 显示，可以使用 NSKeyedArchiver 类的 archiveRootObject:toFile: 方法将术语表保存到磁盘上的文件。要使用此类，请在程序中包含文件

```
#import <Foundation/NSKeyedArchiver.h>
```

在您的程序中。

### 程序 19.3

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSDictionary.h>
#import <Foundation/NSKeyedArchiver.h>
#import "Fraction.h"
#import "MutableReleasePool.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSDictionary *glossary = [NSDictionary dictionaryWithObjectsAndKeys:
        @"NSObject", @"abstract class",
        @"NSString", @"other objects can inherit from it",
        @"abstract class", @"To implement all the methods defined in a protocol",
        @"adopt", @"Sending an object for later use",
        @"archiving", @"nil"
    ];
    [NSKeyedArchiver archiveRootObject: glossary toFile: @"glossary.archive"];
    [pool release];
    return 0;
}
```

程序 19.3 在终端中不会产生任何输出。但是，语句

```
[NSKeyedArchiver archiveRootObject: glossary toFile: @"glossary.archive"];
```

将字典 glossary 写入文件 glossary.archive。可以为文件指定任何路径名。在这种情况下，文件写入当前目录。稍后创建的归档文件可以使用 NSKeyedUnarchiver 的 unarchiveObjectWithFile: 方法读入程序，如程序 19.4 所示。

### 程序 19.4

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSDictionary.h>
#import <Foundation/NSEnumerator.h>
#import <Foundation/NSKeyedArchiver.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSDictionary *glossary;

    glossary = [NSKeyedUnarchiver unarchiveObjectWithFile:
                @"glossary.archive"];

    for ( NSString *key in glossary )
        NSLog (@"%@: %@", key, [glossary objectForKey: key]);

    [pool drain];

    return 0;
}
```

### 程序 19.4 输出

- 抽象类：定义为供其他类继承的类。
- 采用：实现协议中定义的所有方法
- 归档：将对象存储以供以后使用。

语句
glossary = [NSKeyedUnarchiver unarchiveObjectWithFile: @"glossary.archive"];
会打开指定的文件并读取其内容。此文件必须是先前归档操作的结果。您可以为文件指定完整路径名或相对路径名，如示例所示。
术语表恢复后，程序只需枚举其内容以验证恢复是否成功。





### 编写编码和解码方法

基本的 Objective-C 类对象，如 NSString、NSArray、NSDictionary、NSSet、NSDate、NSNumber 和 NSData，可以按照刚才描述的方式进行归档和恢复。这也包括嵌套对象，例如包含字符串甚至其他数组对象的数组。

这意味着你不能直接使用这种技术归档你的 AddressBook，因为 Objective-C 系统不知道如何归档 AddressBook 对象。如果你尝试通过插入如下代码行来归档它：

```
[NSKeyedArchiver archiveRootObject: myAddressBook toFile: @"addressbook.archive"];
```

并在程序中运行，你会看到以下消息：

```
*** -[AddressBook encodeWithCoder:]: selector not recognized
*** Uncaught exception: <NSInvalidArgumentException>
*** -[AddressBook encodeWithCoder:]: selector not recognized
archiveTest: received signal: Trace/BPT trap
```

从错误消息中可以看出，系统正在 AddressBook 类中查找名为 encodeWithCoder: 的方法，但你从未定义过这样的方法。

要归档列表中未包含的对象，你必须告诉系统如何归档（或编码）你的对象，以及如何解档（或解码）它们。这是通过在类定义中添加 encodeWithCoder: 和 initWithCoder: 方法来完成的，依据是 <NSCoding> 协议。对于我们的地址簿示例，你需要将这些方法添加到 AddressBook 和 AddressCard 类中。

每次归档器想要编码指定类中的对象时，都会调用 encodeWithCoder: 方法，该方法告诉它如何执行此操作。类似地，每次要解码指定类中的对象时，都会调用 initWithCoder: 方法。

通常，编码器方法应指定如何归档要保存的对象中的每个实例变量。幸运的是，你在做这件事时有帮助。对于前面描述的基本 Objective-C 类，你可以使用 encodeObject:forKey: 方法。对于基本的底层 C 数据类型（如整数和浮点数），你使用表 19.1 中列出的方法之一。解码器方法 initWithCoder: 的工作方式相反。你使用 decodeObjectForKey: 来解码基本 Objective-C 类，并为基本数据类型使用表 19.1 中显示的相应解码器方法。

## 表 19.1 键归档中基本数据类型的编码和解码

| 编码器 | 解码器 |
|---|---|
| encodeBool:forKey: | decodeBool:forKey: |
| encodeInt:forKey: | decodeInt:forKey: |
| encodeInt32:forKey: | decodeInt32:forKey: |
| encodeInt64:forKey: | decodeInt64:forKey: |
| encodeFloat:forKey: | decodeFloat:forKey: |
| encodeDouble:forKey: | decodeDouble:forKey: |

程序 19.5 将两个编码和解码方法添加到 AddressCard 和 AddressBook 类中。

## 程序 19.5 AddressCard.h 接口文件

```
#import <Foundation/NSObjCRuntime.h>
#import <Foundation/NSString.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSKeyedArchiver.h>

@interface AddressCard: NSObject <NSCoding, NSCopying>
{
    NSString *name;
    NSString *email;
}

@property (copy, nonatomic) NSString *name, *email;

-(void) setName: (NSString *) theName andEmail: (NSString *) theEmail;
-(NSComparisonResult) compareNames: (id) element;
-(void) print;

// Additional methods for NSCopying protocol
-(AddressCard *) copyWithZone: (NSZone *) zone;
-(void) retainName: (NSString *) theName andEmail: (NSString *) theEmail;

@end
```

这些是用于 AddressCard 类的两个新方法，需要添加到实现文件中：

```
-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}

-(id) initWithCoder: (NSCoder *) decoder
{
    name = [[decoder decodeObjectForKey: @"AddressCardName"] retain];
    email = [[decoder decodeObjectForKey: @"AddressCardEmail"] retain];

    return self;
}
```

## 第 19 章 归档

编码方法 `encodeWithCoder:` 将 `NSCoder` 对象作为其参数传递。由于你的 `AddressCard` 类直接继承自 `NSObject`，你不需要担心编码继承的实例变量。如果你需要，并且知道你的类的超类符合 `NSCoding` 协议，你应该用类似下面的语句开头你的编码方法，以确保继承的实例变量被编码：

```
[super encodeWithCoder: encoder];
```

你的地址簿有两个名为 `name` 和 `email` 的实例变量。因为它们都是 `NSString` 对象，你可以使用 `encodeObject:forKey:` 方法依次对它们进行编码。这两个实例变量随后被添加到归档中。

`encodeObject:forKey:` 方法对对象进行编码，并将其存储在指定的键下，以便稍后使用该键进行检索。键名是任意的，只要你在检索（解码）数据时使用的名称与归档（编码）时使用的名称相同，你就可以指定任何喜欢的键。唯一可能出现冲突的情况是，如果同一个键用于正在编码的对象的子类。为了防止这种情况发生，你可以在构建归档的键时将类名放在实例变量名称前面，就像在程序 19.5 中所做的那样。

请注意，`encodeObject:forKey:` 可以用于任何在其类中实现了相应 `encodeWithCoder:` 方法的对象。

解码过程是相反的。传递给 `initWithCoder:` 的参数同样是一个 `NSCoder` 对象。你不需要担心这个参数；只需记住它是接收你想要从归档中提取的每个对象的消息的对象。

同样，由于我们的 `AddressCard` 类直接继承自 `NSObject`，你不需要担心编码继承的实例变量。如果你需要，你会在解码方法的开头插入类似下面的行（假设你的类的超类符合 `NSCoding` 协议）：

```
self = [super initWithCoder: decoder];
```

然后通过调用 `decodeObjectForKey:` 方法并传递用于编码该变量的相同键来解码每个实例变量。

类似于你的 `AddressCard` 类，你将编码和解码方法添加到 `AddressBook` 类中。你在接口文件中需要更改的唯一行是 `@interface` 指令，以声明 `AddressBook` 类现在符合 `NSCoding` 协议。更改如下：

```
@interface AddressBook: NSObject <NSCoding, NSCopying>
```

以下是要包含在实现文件中的方法定义：

```
-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: bookName forKey: @"AddressBookBookName"];
    [encoder encodeObject: book forKey: @"AddressBook"];
}
-(id) initWithCoder: (NSCoder *) decoder
{
    bookName = [[decoder decodeObjectForKey: @"AddressBookBookName"] retain];
    book = [[decoder decodeObjectForKey: @"AddressBook"] retain];
    return self;
}
```

接下来显示的测试程序是程序 19.6。

## 程序 19.6 测试程序

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[])
{
    NSString *aName = @"Julia Kochan";
    NSString *bName = @"Joe Smith";
    NSString *cName = @"Tony Iannino";
    NSString *dName = @"tony_iannino@techfitness.com";
    NSString *eName = @"Stephen Kochan";
    NSString *fName = @"steve@classroomM.com";
    NSString *gName = @"Jane Baker";
    NSString *hName = @"jane baker@hotmail.com";
    NSString *iName = @"j baker@hitM.com";

    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];

    AddressBook *myBook = [[AddressBook alloc]];

    // First set up four address cards
    [card1 setName: aName andEmail: aEmail];
    [card2 setName: bName andEmail: bEmail];
    [card3 setName: cName andEmail: cEmail];
    [card4 setName: dName andEmail: dEmail];

    myBook = [myBook initWithName: @"Steve's Address Book"];
```





## 第 19 章 归档

```
// Add some cards to the address book
[myBook addCard: card1];
[myBook addCard: card2];
[myBook addCard: card3];
[myBook addCard: card4];

[myBook sort];

if ( [[NSKeyedArchiver archiveRootObject: myBook toFile: @"addrbook.arch"] == NO)
    NSLog (@"archiving failed");

[card1 release];
[card2 release];
[card3 release];
[card4 release];
[myBook release];

[pool drain];

return 0;
}
```

此程序创建通讯录，然后将其归档到文件 addrbook.arch 中。在创建归档文件的过程中，请注意 AddressBook 和 AddressCard 类的编码方法都被调用了。如果你想要证据，可以在这些方法中添加一些 NSLog 调用。

### 程序 19.7

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    AddressBook    *myBook;
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    myBook = [[NSKeyedUnarchiver unarchiveObjectWithFile: @"addrbook.arch"]];

    [myBook list];

    [pool drain];

    return 0;
}
```

### 程序 19.7 输出

```
----- Contents of Steve's Address Book -----
Jamie Baker    jbaker@thielmail.com
Julia Kochan   jkoh137@ixxic.com
Stephen Kochan steve@steve-kochan.com
Tony Iannino   tony.iannino@techfitness.com
--------------------------------------------
```

在解归档通讯录的过程中，添加到你两个类中的解码方法会被自动调用。注意将通讯录读回程序是多么容易。

如前所述，encodeObject:forKey: 方法适用于内置类以及你根据 NSCoding 协议编写编码和解码方法的类。如果你的实例包含一些基本数据类型，例如整数或浮点数，你需要知道如何对它们进行编码和解码（参见表 19.1）。

下面是一个名为 Foo 的类的简单定义，它包含三个实例变量——一个是 NSString，另一个是 int，第三个是 float。该类具有一个设置方法、三个获取方法，以及两个用于归档的编码/解码方法：

```
@interface Foo: NSObject <NSCoding>
{
    NSString *strVal;
    int    intVal;
    float  floatVal;
}
@property (copy, nonatomic) NSString *strVal;
@property int intVal;
@property float floatVal;
@end
```

实现文件如下：

```
@implementation Foo
@synthesize strVal, intVal, floatVal;
-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: strVal forKey: @"FooStrVal"];
    [encoder encodeInt: intVal forKey: @"FooIntVal"];
    [encoder encodeFloat: floatVal forKey: @"FooFloatVal"];
}
-(id) initWithCoder: (NSCoder *) decoder
{
    strVal = [decoder decodeObjectForKey: @"FooStrVal"];
    intVal = [decoder decodeIntForKey: @"FooIntVal"];
    floatVal = [decoder decodeFloatForKey: @"FooFloatVal"];

    return self;
}
@end
```

编码例程首先使用之前展示过的 forKey: 方法对字符串值 strVal 进行编码。

### 程序 19.8 测试程序

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSKeyedArchiver.h>
#import <Foundation/NSKeyedUnarchiver.h>
#import "foo.h" // Definition for our Foo class

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Foo *myFoo1 = [[Foo alloc] init];
    Foo *myFoo2;

    [myFoo1 setStrVal: @"This is the string"];
    [myFoo1 setIntVal: 12345];
    [myFoo1 setFloatVal: 98.6];

    [NSKeyedArchiver archiveRootObject: myFoo1 toFile: @"foo.arch"];

    myFoo2 = [NSKeyedUnarchiver unarchiveObjectWithFile: @"foo.arch"];
    NSLog (@"%@\n%@\n%@", [myFoo2 strVal], [myFoo2 intVal], [myFoo2 floatVal]);
    [pool drain];

    return 0;
}
```

### 程序 19.8 输出

This is the string
12345
98.6

以下消息会归档对象中的三个实例变量：

```
[encoder encodeObject: strVal forKey: @"FooStrVal"];
[encoder encodeInt: intVal forKey: @"FooIntVal"];
[encoder encodeFloat: floatVal forKey: @"FooFloatVal"];
```

表 19.1 中未列出一些基本数据类型，例如 char、short、long 和 long long；你必须确定数据对象的大小并使用相应的例程。例如，short int 通常为 16 位，int 和 long 可以是 32 位或 64 位，而 long long 是 64 位。（你可以使用第13章“理解 C 语言特性”中描述的 sizeof 运算符来确定任何数据类型的大小。）因此，要归档一个 short int，先将其存储在 int 中，然后使用 encodeInt:forKey: 对其进行归档。要取回它，则反向操作：使用 decodeIntForKey:，然后将其赋值给你的 short int 变量。

### 使用 NSData 创建自定义归档

你可能不想像前面的程序示例中那样，直接使用 archiveRootObject:toFile: 方法将对象写入文件。例如，也许你想要收集一些或所有对象，并将它们存储在单个归档文件中。你可以在 Objective-C 中使用名为 NSData 的通用数据流对象类来实现这一点，我们在第16章“使用文件”中简要介绍过它。

如第16章中所述，NSData 对象可用于预留一块内存区域，你可以将数据存储在其中。此数据区域的典型用途可能是为随后将写入文件的数据提供临时存储，或者用于保存从磁盘读取的文件内容。创建可变数据区域的最简单方法是使用 data 方法：

```
dataArea = [NSMutableData data];
```

这将创建一个空缓冲区，其大小会在程序执行过程中根据需要动态扩展。

举个简单的例子，假设你想要将通讯录和一个 Foo 对象归档到同一文件中。假设在此示例中，你已为 AddressBook 和 AddressCard 类添加了键控归档支持（参见程序 19.9）。

### 程序 19.9

```
#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>
#import <Foundation/NSKeyedArchiver.h>
#import <Foundation/NSArray.h>
#import "AddressCard.h"
#import "AddressBook.h"
#import "Foo.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Foo     *myFoo1 = [[Foo alloc] init];
    Foo     *myFoo2;
    NSMutableData *dataArea;
    NSKeyedArchiver *archiver;
    AddressBook   *myBook;

    // Insert code from Program 19.7 to create an Address Book
    // in myBook containing four address cards

    [myFoo1 setStrVal: @"This is the string"];
    [myFoo1 setIntVal: 12345];
    [myFoo1 setFloatVal: 98.6];

    // Set up a data area and connect it to an NSKeyedArchiver object
    dataArea = [NSMutableData data];

    archiver = [[NSKeyedArchiver alloc]
                initForWritingWithMutableData: dataArea];

    // Now we can begin to archive objects
    [archiver encodeObject: myBook forKey: @"myaddressbook"];
    [archiver encodeObject: myFoo1 forKey: @"myFoo1"];
    [archiver finishEncoding];

    // Write the archived data area to a file
    if ( [dataArea writeToFile: @"myArchive" atomically: YES] == NO)
        NSLog (@"Archiving failed!");

    [archiver release];

    [myBook release];
    [pool drain];
    return 0;
}
```

在分配 NSKeyedArchiver 对象后，会向其发送 initForWritingWithMutableData: 消息以指定写入归档数据的区域，即你之前创建的 NSMutableData 数据区域。存储在 archiver 中的 NSKeyedArchiver 对象现在可以发送编码消息来归档程序中的对象。事实上，在接收到 finishEncoding 消息之前，它会将所有编码消息归档并存储在指定的数据区域中。

这里有两个对象需要编码——第一个是你的通讯录，第二个是你的 Foo 对象。你可以对这些对象使用 encodeObject:，因为你之前已为 AddressBook、AddressCard 和 Foo 类实现了编码器和解码器方法。（理解这个概念很重要。）





### 使用 NSData 创建自定义归档

当你完成对两个对象的归档后，向归档器对象发送 finishEncoding 消息。在那之后，不能再编码任何对象，你需要发送此消息以完成归档过程。

你预留并命名为 dataArea 的区域现在包含了你的归档对象，其形式可以写入文件。消息表达式

```
[data writeToFile: @"myArchive" atomically: YES];
```

向你的数据流发送 writeToFile:atomically: 消息，要求它将数据写入你命名为 myArchive 的指定文件。

从 if 语句可以看出，writeToFile:atomically: 方法返回一个 BOOL 值：如果写入操作成功则为 YES，如果失败则为 NO（也许指定了无效的文件路径名，或者文件系统已满）。

从归档文件恢复数据很简单：你只需逆向操作即可。首先，你需要像之前一样分配一个数据区域。接下来，你需要将归档文件读入数据区域；然后你必须创建一个 NSKeyedUnarchiver 对象，并指示它从指定区域解码数据。你必须调用解码方法来提取和解码你的归档对象。完成后，向 NSKeyedUnarchiver 对象发送 finishDecoding 消息。

所有这些都在程序 19.10 中完成。

## 程序 19.10

```
#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>
#import <Foundation/NSEnumerator.h>
#import <Foundation/NSCoder.h>
#import <Foundation/NSData.h>
#import "AddressBook.h"
#import "toDo.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSData    *dataArea;
    NSKeyedUnarchiver *unarchiver;
    Foo    *myFoo;
    AddressBook    *myBook;
    int    i;
    // Read in the archive and connect an
    // NSKeyedUnarchiver object to it
    dataArea = [NSData dataWithContentsOfFile: @"myArchive"];
```

## 第 19 章 归档

```
if (!dataArea) {
    NSLog (@"Can't read back archive file");
    return (1);
}

unarchiver = [[NSKeyedUnarchiver alloc]
              initForReadingWithData: dataArea];

// Decode the objects we previously stored in the archive
myBook = [unarchiver decodeObjectForKey: @"myAddressBook"];
myFoo = [unarchiver decodeObjectForKey: @"myFoo"];

[unarchiver finishDecoding];

[unarchiver release];

// Verify that the restore was successful
// (myBook list);
NSLog (@"%@\n%@\n", [myFoo strVal],
       [myBook floatVal]);

[pool release];

return 0;
}
```

## 程序 19.10 输出

```
Contents of: Steve's Address Book =================
Jesse Kiser jbaker@hillmail.com
Julie Marquet jmarquet@mac.com
Stephen Kochan steve@stevekochan.com
Tony Iannino tony.iannino@techfitness.com
===============================================
This is the string
12345
98.6
```

输出验证了地址簿和你的 Foo 对象已成功从归档文件中恢复。

### 使用归档器复制对象

在程序 19.2 中，你尝试复制一个包含可变字符串元素的数组，并了解了如何对数组进行浅拷贝。也就是说，实际的字符串本身并未被复制——只复制了对它们的引用。

你可以使用 Foundation 的归档功能来创建对象的深拷贝。例如，程序 19.11 通过将 dataArray 归档到缓冲区，然后将其解档，并将结果赋值给 dataArray2，从而将 dataArray 复制到 dataArray2。此过程不需要使用文件；归档和解档过程都可以在内存中完成。

## 程序 19.11

```
#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>
#import <Foundation/NSKeyedArchiver.h>
#import <Foundation/NSArray.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *data;
    NSMutableArray *dataArray = [[NSMutableArray arrayWithObjects:
                                 [NSString stringWithString: @"one"],
                                 [NSString stringWithString: @"two"],
                                 [NSString stringWithString: @"three"],
                                 nil] retain];

    NSMutableArray *dataArray2;
    NSMutableString *mStr;
    data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
    dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];

    mStr = [dataArray2 objectAtIndex: 0];
    [mStr appendString: @"ONE"];

    NSLog (@"dataArray:");
    for (NSString *elem in dataArray)
        NSLog (@"%@", elem);

    NSLog (@"dataArray2:");
    for (NSString *elem in dataArray2)
        NSLog (@"%@", elem);

    [pool drain];
    return 0;
}
```

## 程序 19.11 输出

```
dataArray:
one
two
three
dataArray2:
oneONE
two
three
```

输出验证了更改 dataArray2 的第一个元素对 dataArray 的第一个元素没有影响。这是因为通过归档/解档过程创建了字符串的新副本。

程序 19.11 中的复制操作通过以下两行代码执行：

```
data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];
```

你甚至可以避免中间赋值，使用单条语句执行复制，如下所示：

```
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData:
[NSKeyedArchiver archivedDataWithRootObject: dataArray]];
```

下次当你需要对对象或不支持 NSCopying 协议的对象进行深拷贝时，或许会想到这种技术。

## 练习

- 1. 在第 15 章中，程序 15.8 生成了一个素数表。修改该程序，将生成的数组作为 XML 属性列表写入文件 primes.pl。然后检查文件的内容。

- 2. 编写一个程序，读入练习 1 中创建的 XML 属性列表，并将值存储在数组对象中。显示数组的所有元素，以验证恢复操作是否成功。

- 3. 修改程序 19.2，以显示存储在 /Library/Preferences 文件夹中的某个 XML 属性列表（.plist 文件）的内容。

- 4. 编写一个程序，读入归档的 AddressBook，并根据命令行提供的名称查找条目，如下所示：
  $ lookup gregory

# 第三部分

# Cocoa 和 iPhone SDK

由 David Mease 授权

- 20 Cocoa 简介
- 21 编写 iPhone 应用程序

![](img/baa6a987bf81f56f303131b940ee64a8_463_0.png)

## Cocoa 简介

在本书中，你开发的程序都具有简单的用户界面。你依赖 NSLog 例程在控制台上显示消息。然而，尽管这个例程很有用，但其功能非常有限。当然，你在 Mac 上使用的其他程序并不那么不友好。事实上，Mac 的声誉建立在其用户友好的对话框和易用性之上。幸运的是，Xcode 与 Interface Builder 应用程序的结合正好可以解救你。这种组合不仅提供了一个强大的程序开发环境，包括编辑和调试工具以及便捷的在线文档访问，还提供了一个轻松开发复杂图形用户界面（GUI）的环境。

为你的应用程序提供丰富用户体验支持的框架称为 Cocoa，它实际上由两个框架组成：你已经熟悉的 Foundation 框架，以及 Application Kit（或 AppKit）框架。后者提供与窗口、按钮、列表等相关的类。

### 框架层

通常使用图来阐明将最顶层的应用程序与底层硬件分隔开的不同层次。图 20.1 展示了其中一种表示形式。

内核以设备驱动程序的形式提供与硬件的低级通信。它管理系统资源，包括调度程序执行、管理内存和电源，以及执行基本 I/O 操作。

顾名思义，Core Services 为比上层提供的更低或“核心”级别提供支持。例如，在这里你可以找到对集合、网络、调试、文件管理、文件夹、内存管理、线程、时间和电源的支持。

Application Services 层包括对打印和图形渲染的支持，包括 Quartz、OpenGL 和 Quicktime。





## 456 第 20 章 Cocoa 简介

![](img/baa6a987bf81f56f303131b940ee64a8_466_0.png)

图 20.1 应用程序层次结构

在你的应用程序直接下方是 Cocoa 层。如前所述，Cocoa 包括 Foundation 和 AppKit 框架。Foundation 提供用于处理集合、字符串、内存管理、文件系统、归档等方面的类。AppKit 提供用于管理视图、窗口、文档以及 Mac OS X 闻名的丰富用户界面的类。

从这个描述来看，某些层之间似乎存在功能重复。集合既存在于 Cocoa 层，也存在于 Core Services 层。然而，前者建立在后者的支持之上。此外，在某些情况下，可以绕过某个层。例如，某些 Foundation 类（如处理文件系统的类）直接依赖 Core Services 层的功能，从而绕过了 Application Services 层。在许多情况下，Foundation 框架定义了较低级别 Core Services 层（主要用过程式 C 语言编写）中定义的数据结构的面向对象映射。

### Cocoa Touch

iPhone 包含一台运行缩减版 Mac OS X 的计算机。iPhone 硬件中的一些功能，例如其加速度计，是手机特有的，在其他 Mac OS X 计算机（如 MacBook 或 iMac）中不存在。

> > 注意
> > 实际上，Mac 笔记本电脑包含一个加速度计，以便在计算机掉落时可以停放硬盘驱动器；但是，你无法直接从程序中访问这个加速度计。

而 Cocoa 框架专为 Mac OS X 桌面和笔记本电脑应用程序开发而设计，Cocoa Touch 框架则用于面向 iPhone 和 iTouch 的应用程序。

Cocoa 和 Cocoa Touch 都共享 Foundation 框架。然而，UIKit 在 Cocoa Touch 下取代了 AppKit 框架，为许多相同类型的对象（如窗口、视图、按钮、文本字段等）提供支持。

此外，Cocoa Touch 提供用于处理加速度计、使用 GPS 和 WiFi 信号进行定位三角测量以及触控驱动界面的类，并消除了不需要的类（例如支持打印的类）。

这就结束了对 Cocoa 的简要概述。在下一章中，你将学习如何使用 iPhone SDK 中包含的模拟器为 iPhone 编写应用程序。

## 21 编写 iPhone 应用程序

在本章中，你将开发两个简单的 iPhone 应用程序。第一个应用程序说明了一些基本概念，让你熟悉使用 Interface Builder、建立连接以及理解代理、出口和操作。对于第二个 iPhone 应用程序，你将构建一个分数计算器。它结合了你在开发第一个应用程序时所学的内容，以及你在本书其余部分学到的内容。

### iPhone SDK

要编写 iPhone 应用程序，你需要安装 Xcode 和 iPhone SDK。该 SDK 可从 Apple 的网站免费获取。要下载 SDK，你首先需要注册成为 Apple 开发者。该过程也是免费的。要获取相应链接，你可以从 developer.apple.com 开始，导航到相应位置。熟悉这个网站是个好主意。附录 D，“资源”列出了该网站上一些可能对你有兴趣的特定位置的直接链接。

本章的讨论基于 Xcode 3.1.1 和 iPhone OS 2.1 的 iPhone SDK。任一工具的后续版本都应该与这里描述的内容兼容。

### 你的第一个 iPhone 应用程序

第一个应用程序向你展示如何在 iPhone 屏幕上放置一个黑色窗口，允许用户按下按钮，然后响应按钮按下显示一些文本。

> 注意 第二个应用程序更有趣！你将使用第一个应用程序获得的知识来构建一个简单的计算器，用于执行分数运算。你可以使用本书前面使用过的 Fraction 类，以及一个修改后的计算器类。这次，你的计算器需要知道如何处理分数。

让我们直接进入第一个程序。本章采用的教学法不是涵盖所有细节；如前所述，这里根本没有足够的空间来做到这一点。相反，我们将一步步引导你，为你打下必要的基础（此处无意双关！），以便你可以借助单独的 Cocoa 或 iPhone 编程教材自行探索和学习更多概念。

图 21.1 显示了你为 iPhone 开发的第一个应用程序，在 iPhone 模拟器上运行（稍后将详细介绍）。

![](img/baa6a987bf81f56f303131b940ee64a8_470_0.png)

图 21.1 第一个 iPhone 应用程序。

此应用程序的设计是：当你按下标记为“1”的按钮时，相应的数字会出现在显示屏上（参见图 21.2）。它仅此而已！这个简单的应用程序为第二个分数计算器应用程序奠定了基础。

你将使用 Xcode 创建应用程序，并使用 Interface Builder 创建用户界面。到本书此时，如果你一直使用 Xcode 来输入和测试程序，你应该已经非常熟悉使用它。如前所述，Interface Builder 是一种工具，它允许你通过在类似 iPhone 屏幕的窗口中放置表格、标签和按钮等 UI 元素来设计用户界面。使用 Interface Builder 像任何强大的开发工具一样，需要一些时间来适应。

Apple 将 iPhone 模拟器作为 iPhone SDK 的一部分分发。该模拟器复制了你 iPhone 环境的大部分，包括其主屏幕、Safari 网络浏览器、

![](img/baa6a987bf81f56f303131b940ee64a8_471_0.png)

图 21.2 iPhone 应用程序结果。

联系人应用程序等等。模拟器使调试应用程序变得容易得多；你不需要将应用程序的每个迭代下载到实际的 iPhone 设备上然后在那里调试。这可以为你节省大量时间和精力。

要在 iPhone 设备上运行应用程序，你需要注册 iPhone 开发者计划并向 Apple 支付 99 美元的费用（截至撰写本文时）。作为回报，你将收到一个激活代码，该代码将允许你获得 iPhone 开发证书，以便在你的 iPhone 上测试和安装应用程序。不幸的是，即使是为你自己的 iPhone 开发应用程序，如果不经过这个过程也是不行的。请注意，本章开发的应用程序将在 iPhone 模拟器上加载和测试，而不是在 iPhone 设备上。

### 创建新的 iPhone 应用程序项目

让我们回到开发你的第一个应用程序。安装 iPhone SDK 后，启动 Xcode 应用程序。从文件菜单中选择新建项目。在 iPhone OS 下（如果在左侧窗格中看不到此项，则表示你尚未安装 iPhone SDK），单击应用程序。你应该会看到一个窗口，如图 21.3 所示。

这里你可以看到为不同类型的应用程序提供起点的模板，如表 21.1 所总结。

![](img/baa6a987bf81f56f303131b940ee64a8_472_0.png)

图 21.3 开始新的 iPhone 项目。

表 21.1 iPhone 应用程序模板

| 应用程序类型 | 描述 |
|---|---|
| 基于导航 | 用于使用导航控制器的应用程序。联系人是此类型的示例应用程序。 |
| OpenGL ES | 用于基于 OpenGL 图形的应用程序，例如游戏。 |
| 选项卡栏 | 用于使用选项卡栏的应用程序。示例是 iPod 应用程序。 |
| 实用工具 | 用于具有翻面视图的应用程序。股票报价应用程序是此类型的示例。 |
| 基于视图 | 用于具有单个视图的应用程序。你在视图中绘制，然后在窗口中显示该视图。 |
| 基于窗口 | 用于仅以主 iPhone 窗口启动的应用程序。你可以将其用作任何应用程序的起点。 |





### 你的第一个 iPhone 应用程序

返回到你的新建项目窗口，在最右上角的窗格中选择基于窗口的应用程序，然后单击选择按钮。当下次提示输入项目名称（在另存为框中）时，输入文本 iPhone_1 并单击保存。这也默认成为你的应用程序名称。正如你从之前使用 Xcode 创建的项目中所知，现在将为你创建一个新项目，其中包含你想要使用的文件模板。如图 21.4 所示。

![](img/baa6a987bf81f56f303131b940ee64a8_473_0.png)

图 21.4 新 iPhone 项目 iPhone_1 已创建。

根据你的设置和之前使用 Xcode 的情况，你的窗口可能不会完全如图 21.4 所示。你可以选择按照当前布局的样子进行操作，或者尝试使其更紧密地匹配图示。

在 Xcode 窗口的左上角，你会看到一个下拉菜单，上面标记了你当前选择的 SDK 和活动配置。因为我们不是开发直接在 iPhone 上运行的应用程序，所以你希望 SDK 设置为与 iPhone 模拟器一起运行，并且配置设置为调试。如果下拉菜单未标记为调试，请按图 21.5 所示设置适当选项。

### 输入你的代码

现在我们准备好修改一些项目文件了。请注意，为你创建了一个名为 project-name AppDelegate.h 和 project-name AppDelegate.m 的类，在本示例中，project-name 是 iPhone_1。处理你正在创建的这种基于窗口的应用程序中各种按钮和标签的工作被委托给一个名为 project-name AppDelegate 的类，或者在此例中，iPhone_1 AppDelegate。在这个类中，我们将定义方法

![](img/baa6a987bf81f56f303131b940ee64a8_474_0.png)

图 21.5 设置了 SDK 和配置选项的 iPhone_1 项目。

以响应 iPhone 窗口中发生的操作，例如按下按钮或滑动滑块。正如你将看到的，在 Interface Builder 应用程序中，你建立这些控件与相应方法之间的实际连接。

该类还将具有实例变量，其值对应于 iPhone 窗口中的某个控件，例如标签上的名称或可编辑文本框中显示的文本。这些变量称为出口，就像你的动作例程一样，在 Interface Builder 中，你将实例变量连接到 iPhone 窗口中的实际控件。

对于我们的第一个应用程序，我们需要一个响应按下标记为 1 的按钮的操作的方法。我们还需要一个出口变量，其中包含（除其他信息外）要在我们在 iPhone 窗口顶部创建的标签中显示的文本。

编辑文件 iPhone_1AppDelegate.h 以添加一个名为 display 的新 UILabel 变量，并声明一个名为 clickIt: 的动作方法以响应按钮的按下。你的接口文件应如程序 21.1 所示。（文件头部自动插入的注释行在此处未显示。）

## 程序 21.1 iPhone_1AppDelegate.h

```
#import <UIKit/UIKit.h>

@interface iPhone_1AppDelegate : NSObject <UIApplicationDelegate> {
UIWindow *window;
IBOutlet ...
UILabel *display;
}
@property (nonatomic, retain) IBOutlet UIWindow *window;
@property (nonatomic, retain) IBOutlet UILabel *display;
- (IBAction)click:(id) sender;
@end
```

请注意，iPhone 应用程序导入头文件 <UIKit/UIKit.h>。这个头文件反过来导入其他 UIKit 头文件，方式类似于 Foundation.h 头文件导入你需要的其他头文件，例如 NSString.h 和 NSObject.h。如果你想查看此文件的内容，需要找找。在撰写本文时，它在我的系统上的安装位置是：/Developer/Platforms/iPhoneSimulator.platform/Developer/SDKs/iPhoneSimulator2.1.sdk/System/Library/Frameworks/UIKit.framework/Headers/UIKit.h。

iPhone AppDelegate 类现在有两个实例变量。第一个是名为 window 的 UIWindow 对象。当你创建项目时，该实例变量会自动创建，并且它引用 iPhone 的主窗口。你添加了另一个属于 UILabel 类的实例变量，名为 display。这将是一个出口变量，将连接到一个标签。当你设置此变量的文本字段时，它会更新窗口中标签的相应文本。为 UILabel 类定义的其他方法允许你设置和检索标签的其他属性，例如其颜色、行数和字体大小。

随着你对 iPhone 编程了解得更多，你会想在接口中使用其他类：我们在此不予描述。其中一些类的名称能让你了解它们的用途：UITextField、UIFont、UIImage、UITableView、UIImageView、UIImage 和 UILabel。

window 和 display 实例变量都是出口，在这两个变量的属性声明中，请注意使用 IBOutlet 标识符。IBOutlet 在 UIKit 头文件 UIKit.h 中实际上被定义为空。（也就是说，它在源文件中被预处理器字面替换为空。）然而，它是必需的，因为 Interface Builder 在读取你的头文件以确定哪些变量可以用作出口时会查找 IBOutlet。

在接口文件中，请注意我们声明了一个名为 click: 的方法，它接受一个名为 sender 的单个参数。当调用 click: 方法时，该方法将接收与此参数相关的事件信息。例如，如果你有一个用于处理不同按钮按下的单一动作例程，可以查询该参数以确定按下了哪个特定按钮。

click: 方法被定义为返回 IBAction 类型的值。（这在 UIKit.h 头文件中定义为 void。）与 IBOutlet 类似，Interface Builder 在检查你的头文件以识别可用作动作的方法时会使用此标识符。

现在是时候修改你的类的相应 iPhone_1AppDelegate.m 实现文件了。在这里，你为 display 变量合成访问器方法（窗口访问方法已为你合成），并添加 clickMe: 方法的定义。

编辑你的实现文件，使其类似于程序 21.1 中所示的文件。

## 程序 21.1 iPhone_1AppDelegate.m

```
#import "iPhone_1AppDelegate.h"
@implementation iPhone_1AppDelegate

@synthesize window, display;

- (void) applicationDidFinishLaunching:(UIApplication *)application {
    // Override point for customization after application launch
    [window makeKeyAndVisible];
}

- (IBAction) clickMe: (id) sender
{
    [display setText: @"1"];
}

- (void) dealloc {
    [window release];
    [super dealloc];
}

@end
```

applicationDidFinishLaunching: 方法由 iPhone 运行时自动调用一次；正如其名称所暗示的，你的应用程序已完成启动。这是你可以初始化实例变量、在屏幕上绘制内容并使窗口可见以显示其内容的地方。最后一个操作是通过在方法末尾向你的窗口发送 makeKeyAndVisible 消息来完成的。

clickMe: 方法使用 UILabel 的 setText: 方法将出口变量 display 设置为字符串 1。在你将按钮按下连接到此方法的调用后，它可以执行将 1 放入 iPhone 窗口中显示区域的所需操作。要建立连接，你现在必须学习如何使用 Interface Builder。在此之前，构建程序以删除任何编译器警告或错误消息。

### 设计界面

如图 21.4 所示，在你的 Xcode 主窗口中，请注意一个名为 mainWindow.xib 的文件。xib 文件包含你程序用户界面的所有信息，包括有关其窗口、按钮、标签、选项卡栏、文本字段等的信息。当然，你还没有用户界面！这是下一步。

双击 mainWindow.xib 文件。这会启动另一个名为 Interface Builder 的应用程序。你也可以从项目的资源文件夹访问 xib 文件。

当 Interface Builder 启动时，你的屏幕上会出现一系列窗口，如图 21.6、21.7 和 21.8 所示。实际打开的窗口可能与图示不同。

![](img/baa6a987bf81f56f303131b940ee64a8_477_0.png)

图 21.6 Interface Builder 库窗口。

库窗口提供了一组可用于你界面的控件调色板。

该窗口在图 21.6 中显示为其一种显示格式。

mainWindow.xib 窗口（图 21.7）是建立应用程序代码与界面之间连接的控制窗口，如你将很快看到的。





![](img/baa6a987bf81f56f303131b940ee64a8_478_0.png)

图 21.7 Interface Builder MainWindow.xib.

仅标记为 Window 的窗口显示了 iPhone 主窗口的布局。因为你尚未为 iPhone 窗口设计任何内容，所以它一开始是空的，如图 21.8 所示。

我们要做的第一件事是将 iPhone 窗口设置为黑色。为此，首先单击标记为 Window 的窗口内部。现在，从工具菜单中选择 Inspector。这应该会打开 Inspector 窗口，如图 21.9 所示。

确保你的 Inspector 窗口标记为 Window Attributes，如图 21.8 所示。如果不是，请单击顶部选项卡栏中最左侧的选项卡，以显示正确的窗口。

如果你向下查看窗口的 View 部分，你会看到一个标记为 Background 的属性。如果双击 Background 旁边白色填充矩形内部，它会为你弹出一个颜色选择器。从选择器中选择黑色，这会将 Inspector 中 Background 属性旁边的矩形从白色更改为黑色（见图 21.10）。

如果你查看标记为 Window 的窗口（它代表 iPhone 的显示窗口），你会发现它已更改为黑色，如图 21.11 所示。

现在你可以通过从库窗口将对象拖放到 iPhone 窗口中，向 iPhone 界面窗口添加对象。当标签靠近窗口中心且靠近顶部时，将 Label 拖放进去，如图 21.12 所示。

当你在窗口内移动标签时，蓝色辅助线会出现在你的窗口中。有时它们出现是为了帮助你将对象与窗口中先前放置的其他对象对齐。其他时候，它们出现是为了确保你的对象与其他对象以及窗口边缘保持足够的间距，以符合 Apple 的界面指南。

![](img/baa6a987bf81f56f303131b940ee64a8_479_0.png)

图 21.8 Interface Builder iPhone 窗口。

![](img/baa6a987bf81f56f303131b940ee64a8_479_1.png)

图 21.9 Interface Builder Inspector 窗口。

## 470 第 21 章 编写 iPhone 应用程序

![](img/baa6a987bf81f56f303131b940ee64a8_480_0.png)

图 21.10 更改窗口背景颜色。

![](img/baa6a987bf81f56f303131b940ee64a8_480_1.png)

图 21.11 界面窗口更改为黑色。

![](img/baa6a987bf81f56f303131b940ee64a8_481_0.png)

你随时可以通过将标签拖放到窗口内的另一个位置，在将来随时重新定位窗口中的标签。

现在让我们为这个标签设置一些属性。在你的窗口中，如果当前未选中，请单击你刚创建的标签将其选中。请注意，Inspector 窗口会自动更改，以提供你窗口中当前选中对象的信息：我们不希望此标签默认显示任何文本，因此将 Text 值更改为空字符串。（也就是说，从 Inspector 窗口中显示的文本字段中删除字符串 Label1。）

对于 Layout 属性，选择右对齐作为对齐方式。最后，将标签的背景颜色更改为蓝色（或你选择的任何其他颜色），就像你将窗口背景颜色更改为黑色一样。你的 Inspector 窗口应类似于图 21.13。

现在让我们更改标签的大小。返回窗口，只需沿着标签的角和边缘拉伸来调整其大小。调整大小并重新定位标签，使其看起来像图 21.14 中所示的那样。

现在我们向界面添加一个按钮。从库窗口中，将 Round Rect Button 对象拖放到你的界面窗口中，将其放置在窗口的左下角附近，如图 21.15 所示。你可以通过以下两种方式之一更改按钮上的标签：

![](img/baa6a987bf81f56f303131b940ee64a8_482_0.png)

图 21.13 更改标签的属性。

两种方式：双击按钮然后输入你的文本，或在 Inspector 窗口中设置 Title 字段。无论你选择哪种方式，都要使你的窗口与图 21.15 中所示的一致。

现在我们有一个标签，希望将其连接到程序中的 display 实例变量，这样当我们在程序中设置该变量时，标签的文本就会更改。

我们还有一个标记为 1 的按钮，我们希望将其设置为每次按下时都调用我们的 click1: 方法。该方法将 display 的文本字段值设置为 1。并且因为该变量将连接到标签，标签随后会被更新。作为回顾，我们要设置的序列如下：

- 1. 用户按下标记为 1 的按钮。
- 2. 此事件导致调用 click1: 方法。
- 3. click1: 方法将实例变量 display 的文本更改为字符串 1。
- 4. 因为 UILabel 对象 display 连接到 iPhone 窗口中的标签，该标签会更新为相应的文本值，即值 1。

![](img/baa6a987bf81f56f303131b940ee64a8_483_0.png)

图 21.14 调整标签大小和定位。

![](img/baa6a987bf81f56f303131b940ee64a8_483_1.png)

图 21.15 向界面添加按钮。

## 474 第 21 章 编写 iPhone 应用程序

为了使此序列工作，我们只需建立两个连接。让我们讨论如何操作。

首先，让我们将按钮连接到 `touchUpInside` 方法。具体操作是：按住 Control 键的同时单击按钮，并将屏幕上出现的蓝色线拖动到 `MainWindow.xib` 窗口中的应用程序代理。如图 21.16 所示。

当你在代理立方体上释放鼠标时，会出现一个下拉菜单，允许你选择一个 `action` 方法来连接到此按钮。在我们的例子中，我们只有一个名为 `clickMe:` 的此类方法，因此它会出现在下拉菜单中。选择该方法以建立连接，如图 21.17 所示。

现在，让我们将 display 变量连接到标签。虽然按下按钮会导致应用程序中执行一个方法（即，操作流是从界面到应用程序代理），但在应用程序中设置实例变量的值会导致 iPhone 窗口中的标签被更新。（这里的流是从应用程序代理到界面。）因此，你首先按住 Control 键的同时单击应用程序代理图标，并将出现的蓝色线拖动到窗口中的标签。如图 21.18 所示。

![](img/baa6a987bf81f56f303131b940ee64a8_484_0.png)

图 21.16 为按钮添加操作。

![](img/baa6a987bf81f56f303131b940ee64a8_485_0.png)

图 21.17 将事件连接到方法。

![](img/baa6a987bf81f56f303131b940ee64a8_485_1.png)

图 21.18 连接出口变量。

当你释放鼠标时，你会得到相应类的 `IBOutlet` 变量列表作为控件（`IBOutlet`）供你选择。我们的程序中有一个这样的变量，名为 `display`。选择该变量（如图 21.19 所示）并建立连接。

完成了，你已经做完了！从 Interface Builder 的菜单栏中选择“文件->保存”，然后从 Xcode 中选择“构建并运行”。（你也可以从 Interface Builder 发起此操作。）

如果一切顺利，程序将成功构建并开始执行。当执行开始时，你的程序将加载到 iPhone 模拟器中，模拟器将出现在你的计算机显示器上。模拟器窗口应如本章开头所示的图 21.1 所示。你可以通过单击按钮来在模拟器中模拟按下按钮。当你这样做时，我们概述的步骤序列和你建立的连接应该导致显示顶部标签中显示字符串 1，如图 21.2 所示。

![](img/baa6a987bf81f56f303131b940ee64a8_486_0.png)

图 21.19 完成连接。

### iPhone 分数计算器

下一个示例稍微复杂一些，但前一个示例中的概念同样适用。我们不会展示创建此示例的所有步骤，而是将



a summary of the steps and an overview of the design methodology. Of course, we’ll also show all the code.

First, let’s see how the application works. Figure 21.20 shows what the application looks like in the simulator just after launching.

The calculator application allows you to enter fractions by first keying in the numerator, pressing the key labeled Over, and then keying in the denominator. So to enter the fraction 2/5, you would press 2, followed by Over, followed by 5. You’ll note that, unlike other calculators, this one actually shows the fraction in the display, so 2/5 is displayed as 2/5.

After keying in one fraction, you then choose an operation—addition, subtraction, multiplication, or division—by pressing the appropriately labeled key +, -, x, or ÷, respectively.

After keying in the second fraction, you then complete the operation by pressing the = key, just as you would with a standard calculator.

### 注意

This calculator is designed to perform just a single operation between two fractions. It’s left as an exercise at the end of this chapter for you to remove this limitation.

![](img/baa6a987bf81f56f303131b940ee64a8_487_0.png)

图 21.20 Fraction calculator after launch.

The display is continuously updated as keys are pressed. Figure 21.21 shows the display after the fraction 4/6 has been entered and the multiplication key has been pressed. Figure 21.22 shows the result of multiplying fractions 4/6 and 2/8 together. You'll note that the result of 1/6 indicates that the result has first been reduced.

### 启动新的 Fraction_Calculator 项目

The first iPhone program started from a Windows-based project template. Here you did your (minimal) UI work directly in the application controller (the AppDelegate class). This is not the recommended approach for developing UI-rich applications. The AppDelegate class typically just handles changes related to the state of the application itself, such as when the application finishes launching or when it is about to be deactivated.

![](img/baa6a987bf81f56f303131b940ee64a8_488_0.png)

图 21.21 Keying in an operation.

The view controller (implemented with the `UIViewController` class) is where you should perform your actions related to the UI. This might be displaying text, reacting to the pressing of a button, or putting an entirely new view on the iPhone's screen.

For this second program example, you'll start by creating a new project. This time, select View-Based Application from the New Project window. Call your new project `Fraction_Calculator`.

![](img/baa6a987bf81f56f303131b940ee64a8_489_0.png)

图 21.22 The result of multiplying two fractions.

When your project is created, this time you’ll notice you get two class templates defined for you. Fraction_CalculatorAppDelegate.h and Fraction_CalculatorAppDelegate.m define the application’s controller class for your project, while Fraction_CalculatorViewController.h and Fraction_CalculatorViewController.m define the view controller class for your project. As noted, it’s in this latter class where you’ll perform all your work.

We’ll start first with the application controller class. It contains two instance variables: one for referencing the iPhone’s window and another for the view controller instance. These have both been set up for you by Xcode. In fact, there are no changes you need to make to either the application controller’s .h or .m files.

The Fraction_CalculatorAppDelegate interface file is shown in Program 21.2.

## 程序 21.2 Fraction_CalculatorAppDelegate.h 接口文件

```
#import <UIKit/UIKit.h>

@class Fraction_CalculatorViewController;

@interface Fraction_CalculatorAppDelegate : NSObject <UIApplicationDelegate> {
    IBOutlet UIWindow *window;
    IBOutlet Fraction_CalculatorViewController *viewController;
}

@property (nonatomic, retain) UIWindow *window;
@property (nonatomic, retain) Fraction_CalculatorViewController *viewController;

@end
```

The UIWindow instance variable window serves the same purpose as in the first program example: it represents the iPhone's window. The Fraction_CalculatorViewController instance variable represents the view controller that will manage all the interaction with the user, as well as the display. In the implementation file for this class you will put all the work associated with these tasks.

Program 21.2 shows the implementation file for the application controller class. As noted, we're not doing any of the work in this file like we did in Program 21.1; that's all being delegated to the view controller. So this file appears untouched, exactly as it was generated by Xcode for you when you created the new project.

## 程序 21.2 Fraction_CalculatorAppDelegate.m 实现文件

```
#import "Fraction_CalculatorAppDelegate.h"
#import "Fraction_CalculatorViewController.h"

@implementation Fraction_CalculatorAppDelegate

@synthesize window;
@synthesize viewController;

- (void)applicationDidFinishLaunching:(UIApplication *)application {
    // Override point for customization after app launch
    [window addSubview:viewController.view];
    [window makeKeyAndVisible];
}

- (void)dealloc {
    [viewController release];
    [super dealloc];
}
```

### 定义视图控制器

Now let's write the code for the view controller class Fraction_CalculatorViewController. We'll start with the interface file. This is shown in Program 21.2.

## 程序 21.2 Fraction_CalculatorViewController.h 接口文件

```
#import <UIKit/UIKit.h>

#import "Calculator.h"

@interface Fraction_CalculatorViewController : UIViewController {
    UILabel    *display;
    char       *op;
    int currentNumber;
    NSString *displayString;
    BOOL firstOperand, isNumerator;
    Calculator *myCalculator;
}
@property (nonatomic, retain) IBOutlet UILabel *display;
@property (nonatomic, retain) NSString *displayString;
-(void) processDigit: (int) digit;
-(void) processOp: (char) op;
-(void) storeFracPart;

// Numeric keys
-(IBAction) clickDigit: (id) sender;

// Arithmetic Operation keys
-(IBAction) clickPlus: (id) sender;
-(IBAction) clickMinus: (id) sender;
-(IBAction) clickMultiply: (id) sender;
-(IBAction) clickDivide: (id) sender;

// Misc. Keys
-(IBAction) clickOver: (id) sender;
-(IBAction) clickEquals: (id) sender;
-(IBAction) clickClear: (id) sender;
@end
```

There are housekeeping variables for building the fractions (currentNumber, firstOperand, and isNumerator), and for building the string for the display (displayString). There is also a calculator object (myCalculator) that can perform the actual calculation between the two fractions. We will associate a single method called clickDigit: to handle the pressing of any of the digit keys 0-9. Finally we define methods to handle storing the operation to be performed (clickPlus:, clickMinus:, clickMultiply:, clickDivide:), carrying out the actual calculation when the = key is pressed (clickEquals:), clearing the current operation (clickClear:), and separating the numerator from the denominator when the Over key is pressed (clickOver:). Several methods (processDigit:, processOp:, and storeFracPart) are defined to assist in the aforementioned chores.

## 程序 21.2 Fraction_CalculatorViewController.m 实现文件

```
#import "Fraction_CalculatorAppDelegate.h"
#import "Fraction_CalculatorAppDelegate"
@synthesize window, displayString, display;
- (void)applicationDidFinishLaunching:(UIApplication *)application {
    // Override point for customization after application launch
    firstOperand = YES;
    isNumerator = YES;
    self.displayString = [NSMutableString stringWithCapacity: 40];
    myCalculator = [[Calculator alloc] init];
    [window makeKeyAndVisible];
}

-(void) processDigit: (int) digit
{
    currentNumber = currentNumber * 10 + digit;
    [displayString appendString: [NSString stringWithFormat: @"%i", digit]];
    [display setText: displayString];
}

- (IBAction) clickDigit: (id) sender
{
    int digit = [sender tag];
    [self processDigit: digit];
}

-(void) processOp: (char) theOp
{
    NSString *opStr;

    op = theOp;

    switch (theOp) {
    case '+':
        opStr = @" + ";
        break;
    case '-':
        opStr = @" - ";
        break;
    case '*':
        opStr = @" x ";
        break;
    case '/':
        opStr = @" ÷ ";
        break;
    }

    [self storeFracPart];
    firstOperand = NO;
    isNumerator = YES;
    [displayString appendString: opStr];
    [display setText: displayString];
}

-(void) storeFracPart
{



```objc
if (firstOperand) {
    if (isNumerator) {
        myCalculator.operand1.numerator = currentNumber;
        myCalculator.operand1.denominator = 1; // e.g. 3 * 4/5 =
    }
    else
        myCalculator.operand1.denominator = currentNumber;
}
else if (isNumerator) {
    myCalculator.operand2.numerator = currentNumber;
    myCalculator.operand2.denominator = 1; // e.g. 3/2 * 4 =
}
else
    myCalculator.operand2.denominator = currentNumber;
    firstOperand = YES;
}

    currentNumber = 0;
}

-(IBAction) clickOver: (id) sender
{
    [self storeFracPart];
    isNumerator = NO;
    [display setText: [display stringByAppendingString: @" /"]];
    [display setNeedsDisplay];
}

// Arithmetic Operation keys

-(IBAction) clickPlus: (id) sender
{
    [self processOp: @"+"];
}

-(IBAction) clickMinus: (id) sender
{
    [self processOp: @"-"];
}

-(IBAction) clickMultiply: (id) sender
{
    [self processOp: @"*"];
}

-(IBAction) clickDivide: (id) sender
{
    [self processOp: @"/"];
}

// Misc. Keys

-(IBAction) clickEquals: (id) sender
{
    [self storeFracPart];
    [myCalculator performOperation: op];
}

[displayString appendString: @" = "];
[displayString appendString: [myCalculator accumulator convertToString]];
[display setText: displayString];

currentNumber = 0;
isNumerator = YES;
firstOperand = YES;
[displayString setString: @""];
}

-(IBAction) clickClear: (id) sender
{
    isNumerator = YES;
    firstOperand = YES;
    currentNumber = 0;
    [myCalculator clear];
    [displayString setString: @""];
    [display setText: displayString];
}

-(void) dealloc {
    [window release];
    [myCalculator dealloc];
    [super dealloc];
}

@end
```

计算器窗口仍然只包含一个标签，与之前的应用程序一样，我们仍然称其为 display。当用户逐个数字输入数字时，我们需要在输入过程中构建数字。变量 currentNumber 保存正在构建的数字，而 BOOL 变量 firstOperand 和 isNumerator 用于跟踪输入的是第一个操作数还是第二个操作数，以及用户当前是正在输入该操作数的分子还是分母。

当计算器上的数字按钮被按下时，我们设置它，以便将一些标识信息传递给 clickDigit: 方法，以识别按下了哪个数字按钮。这是通过为每个数字按钮将名为 tag 的按钮属性（使用 Interface Builder 的检查器）设置为唯一值来完成的。在此示例中，我们希望将 tag 设置为相应的数字。因此，标记为 0 的按钮的 tag 将设置为 0，标记为 1 的按钮的 tag 将设置为 1，依此类推。然后，通过向传递给 clickDigit: 方法的 sender 参数发送 tag 消息，您可以检索按钮的 tag 值。这在 clickDigit: 方法中完成，如下所示：

```objc
-(IBAction) clickDigit:(id)sender
{
    int digit = [sender tag];
    [self processDigit:digit];
}
```

与第一个应用程序相比，程序 21.2 中有更多的按钮。视图控制器实现文件中的大部分复杂性都围绕构建分数和显示分数。如前所述，当数字按钮 0–9 被按下时，操作方法 clickDigit: 会被执行。该方法调用 processDigit: 方法，将数字附加到变量 currentNumber 中正在构建的数字的末尾。该方法还将数字添加到变量 displayString 中保存的当前显示字符串，并更新显示：

```objc
-(void) processDigit: (int) digit
{
    currentNumber = currentNumber * 10 + digit;

    [displayString appendString: [NSString stringWithFormat: @"%i", digit]];
    [display setText: displayString];
}
```

当按下 = 键时，将调用 clickEquals: 方法来执行操作。计算器在两个分数之间执行操作，并将结果存储在其累加器中。该累加器在 clickEquals: 方法内部获取，结果被添加到显示中。

### 分数类

Fraction 类与本文前面示例中的基本保持不变。新增了一个 convertToString 方法，用于将分数转换为其等效的字符串表示。程序 21.2 显示了 Fraction 接口文件，紧接着是相应的实现文件。

### 程序 21.2 Fraction.h 接口文件

```objc
#import <UIKit/UIKit.h>

@interface Fraction : NSObject {
    int numerator,
        denominator;
}

@property int numerator, denominator;

-(void) print;
-(void) setTo: (int) n over: (int) d;
-(Fraction *) add: (Fraction *) f;
-(Fraction *) subtract: (Fraction *) f;
-(Fraction *) multiply: (Fraction *) f;
-(Fraction *) divide: (Fraction *) f;
-(void) reduce;
-(BOOL) convertToNum;
-(NSString *) convertToString;

@end
```

### 程序 21.2 Fraction.m 实现文件

```objc
#import "Fraction.h"

@implementation Fraction

@synthesize numerator, denominator;

-(void) setTo: (int) n over: (int) d
{
    numerator = n;
    denominator = d;
}

-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return 1.0;
}

-(NSString *) convertToString
{
    if (numerator == denominator)
        if (numerator == 0)
            return @"0";
        else
            return @"1";
    else if (denominator == 1)
        return [NSString stringWithFormat: @"%i", numerator];
    else
        return [NSString stringWithFormat: @"%i/%i",
            numerator, denominator];
}

// add a Fraction to the receiver
-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d + b*c) / (b * d)
    // result will store the result of the addition
    Fraction *result = [[Fraction alloc] init];
    int     resultNum, resultDenom;
    resultNum = numerator * f.denominator + denominator * f.numerator;
    resultDenom = denominator * f.denominator;
    [result setTo: resultNum over: resultDenom];
    [result reduce];
    return [result autorelease];
}
-(Fraction *) subtract: (Fraction *) f
{
// to sub two fractions:
// a/b - c/d = ((a*d) - (b*c)) / (b * d)
Fraction *result = [[Fraction alloc] init];
int resultNum, resultDenom;
resultNum = numerator * f.denominator - denominator * f.numerator;
resultDenom = denominator * f.denominator;
[result setTo: resultNum over: resultDenom];
[result reduce];
return [result autorelease];
}
-(Fraction *) multiply: (Fraction *) f
{
Fraction *result = [[Fraction alloc] init];
[result setTo: numerator * f.numerator over: denominator
* f.denominator];
[result reduce];
return [result autorelease];
}
-(Fraction *) divide: (Fraction *) f
{
Fraction *result = [[Fraction alloc] init];
[result setTo: numerator * f.denominator over: denominator * f.numerator];
[result reduce];
return [result autorelease];
}
-(void) reduce
{
int u = numerator;
int v = denominator;
int temp;
if (u == 0)
return;
else if (u < 0)
u = -u;
```

## 第 488 页 第 21 章 编写 iPhone 应用程序

```objc
while (v != 0) {
    temp = u % v;
    u = v;
    v = temp;
}

numerator /= u;
denominator /= u;
}

@end
```

convertToString: 方法检查分数的分子和分母，以产生更悦目的结果。如果分子和分母相等（但不为零），我们返回 @"1"。如果分子为零，则返回字符串 @"0"。如果分母为 1，则是整数，因此无需显示分母。

convertToString: 内部使用的 stringWithFormat: 方法在给定格式字符串（类似于 NSLog）和逗号分隔的参数列表时返回一个字符串。您通过用逗号分隔参数来向接受可变数量参数的方法传递参数，就像将参数传递给 NSLog 函数时所做的那样。

### 处理分数的计算器类

接下来，是时候来看看计算器类了。其概念与本书前面开发的同名类相似。但是，在此示例中，我们的计算器必须知道如何处理分数。以下是我们新的 Calculator 类接口文件和实现文件。

### 程序 21.2 Calculator.h 接口文件

```objc
#import <UIKit/UIKit.h>
#import "Fraction.h"

@interface Calculator : NSObject {
    Fraction *operand1;
    Fraction *operand2;
    Fraction *accumulator;
}

@property (retain, nonatomic) Fraction *operand1, *operand2, *accumulator;
-(Fraction *) performOperation: (char) op;
-(void) clear;
@end
```

### 程序 21.2 Calculator.m 实现文件

```objc
#import "Calculator.h"

@implementation Calculator
```



```
@synthesize operand1, operand2, accumulator;

-(id) init
{
    self = [super init];

    operand1 = [[Fraction alloc] init];
    operand2 = [[Fraction alloc] init];
    accumulator = [[Fraction alloc] init];

    return self;
}

-(void) clear
{
    if (accumulator) {
        accumulator.numerator = 0;
        accumulator.denominator = 0;
    }
}

-(Fraction *) performOperation: (char) op
{
    Fraction *result;

    switch (op) {
        case '+':
            result = [operand1 add: operand2];
            break;

        case '-':
            result = [operand1 subtract: operand2];
            break;

        case '*':
            result = [operand1 multiply: operand2];
            break;

        case '/':
            result = [operand1 divide: operand2];
            break;
    }

    accumulator.numerator = result.numerator;
    accumulator.denominator = result.denominator;

    return accumulator;
}

-(void) dealloc
{
    [operand1 release];
    [operand2 release];
    [accumulator release];
    [super dealloc];
}

@end
```

### 设计 UI

你可能已经注意到，在项目的 Resources 文件夹中有两个 xib 文件：一个是 MainWindow.xib，另一个是 Fraction_CalculatorViewController.xib。你根本不需要处理前一个文件，因此双击后一个文件的文件名将其打开。当 Interface Builder 启动时，你会看到在标记为 Fraction_CalculatorViewController.xib 的窗口中显示了一个标记为 View 的图标。如图 21.23 所示。如果 View 窗口尚未打开，双击该图标并打开它。在这个 View 窗口内，你将设计计算器的 UI。将每个数字按钮与 clickDigit: 方法建立连接。方法是依次 Control-单击-拖动每个按钮到 Fraction_CalculatorViewController.xib 窗口中的文件的所有者图标，并从 Events 下拉菜单中选择 clickDigit:。另外，对于每个数字按钮，在 Inspector 窗口中将 Tag 值设置为与按钮标题对应的数字。因此，对于标记为 0 的数字按钮，将 Tag 值设置为 0；对于标记为 1 的数字按钮，将 Tag 值设置为 1，以此类推。在 View 窗口中绘制其余按钮并建立相应的连接。不要忘记为计算器的显示屏插入一个标签，并从文件的所有者 Control-单击-拖动到该标签。从出现的 Outlets 下拉菜单中选择 display。就这样！你的界面设计已完成，分数计算器应用程序已准备好投入使用。

![](img/baa6a987bf81f56f303131b940ee64a8_500_0.png)

图 21.23 Fraction_CalculatorViewController.xib 窗口。

### 摘要

图 21.24 显示了 Xcode 项目窗口，以便你可以看到与分数计算器项目相关的所有文件。

![](img/baa6a987bf81f56f303131b940ee64a8_501_0.png)

图 21.24 分数计算器项目文件。

以下总结了你创建 iPhone 分数计算器应用程序所遵循的步骤：

- 1. 创建了一个新的基于 View 的应用程序。
- 2. 将 UI 代码输入到 `Fraction_CalculatorViewController.h` 和 `.m` 文件中。
- 3. 将 Fraction 和 Calculator 类添加到项目中。
- 4. 在 Interface Builder 中打开 `Fraction_CalculatorViewController.xib` 以创建 UI。
- 5. 将视图窗口的背景设置为黑色。
- 6. 创建了一个标签和按钮，并将它们定位在 View 窗口内。
- 7. 从文件的所有者 Control-单击-拖动到 View 窗口中创建的标签，并将其设置为 display。
- 8. 从 View 窗口中的每个按钮 Control-单击-拖动到文件的所有者，并建立到相应操作方法的连接。对于每个数字按钮，你将 tag 按钮属性设置为相应的数字 0–9，以便 clickDigit: 方法可以识别按下了哪个按钮。

学习如何使用视图控制器是一项值得的练习，尽管这比仅仅在应用控制器中完成所有工作要多一些。但是，如果你想在应用程序中做任何复杂的事情，例如动画、响应屏幕旋转、使用导航控制器或构建选项卡式界面，你需要使用视图控制器。

希望这份关于 iPhone 应用程序开发的简要介绍能为你编写自己的 iPhone 应用程序提供一个良好的开端。如前所述，UIKit 提供了许多功能，有很多内容等待你去探索！

我们的分数计算器应用程序存在一些局限性。其中许多局限性将在随后的练习中得到解决。

### 练习

- 1. 向分数计算器应用程序添加一个 Convert 按钮。按下按钮时，使用 Fraction 类的 convertToNum 方法生成分数结果的数字表示。将该结果转换为字符串，并在计算器的显示屏中显示。

- 2. 修改分数计算器应用程序，以便在输入分子之前按下 – 键时可以输入负分数。

- 3. 如果为第一个或第二个操作数的分母输入零值，则在分数计算器的显示屏中显示字符串 Error。

- 4. 修改分数计算器应用程序，以便可以链式计算。例如，允许输入以下操作：1/5 + 2/7 – 3/8 =

- 5. 你可以向应用程序添加一个图标，该图标将出现在 iPhone 的主屏幕上。可以通过将用作图标的图像（.png 文件）添加到应用程序的 Resources 文件夹，并将信息属性列表（Resources 文件夹中的 Info.plist 文件）中“Icon file”键的值设置为该图像文件来实现此操作，如图 21.25 所示。在互联网上找到一个合适的计算器图像供你使用，并设置分数计算器以使用此图像作为其应用程序图标。

![](img/baa6a987bf81f56f303131b940ee64a8_503_0.png)

图 21.25 添加应用程序图标。

# 第四部分

# 附录

- A 术语表
- B Objective-C 语言摘要
- C 通讯录源代码
- D 资源

![](img/baa6a987bf81f56f303131b940ee64a8_505_0.png)

## 术语表

本附录包含你将遇到的许多术语的非正式定义。其中一些术语直接与 Objective-C 语言本身相关，而另一些术语的词源则来自面向对象编程学科。在后一种情况下，我提供了该术语专门适用于 Objective-C 语言的含义。

- **abstract class** 定义用于简化创建子类的类。实例是从子类创建的，而不是从抽象类创建的。另请参阅具体子类。
- **accessor method** 获取或设置实例变量值的方法。使用访问器方法来设置和检索实例变量的值与数据封装的方法论一致。
- **Application Kit** 用于开发应用程序用户界面的框架，其中包括菜单、工具栏和窗口等对象。它是 Cocoa 的一部分，通常称为 AppKit。
- **archiving** 将对象数据的表示转换为以后可以恢复（归档）的格式。
- **array** 有序的值集合。数组可以定义为基本 Objective-C 类型，并通过 NSArray 和 NSMutableArray 类实现为对象。
- **automatic variable** 在进入和退出语句块时自动分配和释放的变量。自动变量的作用域限于定义它们的块，且没有默认初始值。它们可选地由关键字 auto 修饰。
- **autorelease pool** Foundation 框架中定义的一个对象，用于跟踪在池本身释放时要释放的对象。通过向对象发送 autorelease 消息将其添加到池中。
- **bitfield** 包含一个或多个指定位宽度的整数字段的结构。位字段的访问和操作方式与其他结构成员相同。
- **category** 在指定名称下分组在一起的一组方法。类别可以模块化类的方法定义，并可用于向现有类添加新方法。
- **character string** 以空字符结尾的字符序列。
- **class** 一组实例变量和可以访问这些变量的方法。定义类后，可以创建该类的实例（即对象）。
- **class method** 在类对象上调用的方法（以 + 号开头定义）。另请参阅实例方法。
- **class object** 标识特定类的对象。类名可以用作消息的接收者以调用类方法。在其他位置，可以在类上调用类方法以创建类对象。
- **cluster** 将一组私有具体子类分组在一起的抽象类，通过抽象类为用户提供简化的接口。
- **Cocoa** 由 Foundation 和 Application Kit 框架组成的开发环境。
- **Cocoa Touch** 由 Foundation 和 UIKit 框架组成的开发环境。
- **collection** Foundation 框架对象，可以是数组、字典或集合，用于分组和操作相关对象。
- **compile time** 分析源代码并将其转换为称为目标代码的较低级别格式的时间。
- **composite class** 由其他类的对象组成的类；通常用作子类化的替代方案。
- **concrete subclass** 抽象类的子类。可以从具体子类创建实例。
- **conform** 如果类采用协议中的所有必需方法（无论是直接通过实现还是间接通过继承），则该类符合协议。
- **constant character string** 用一对双引号括起来的字符序列。如果以 @ 字符开头，则它标识类型为 NSString 的常量字符串对象。
- **data encapsulation** 这样一种概念：对象的数据存储在其实例变量中，并且仅由对象的方法访问。这维护了数据的完整性。





### 代理
由另一个对象指派执行某个动作的对象。

### 指定初始化器
类中所有其他初始化方法（或子类中通过向 super 发送消息的方法）都会调用的方法。

### 字典
基于 Foundation 框架中 NSDictionary 和 NSMutableDictionary 类实现的键/值对集合。

### 指令
在 Objective-C 中，以 at 符号 (@) 开头的一种特殊结构。@interface、@implementation、@end 和 @class 都是指令的示例。

### 分布式对象
一个应用程序中的 Foundation 对象与另一个应用程序（可能运行在另一台机器上）中的 Foundation 对象进行通信的能力。

### 动态绑定
在运行时而非编译时确定要与对象一起调用的方法。

### 动态类型
在运行时而非编译时确定对象所属的类。另请参阅静态类型。

### 封装
另请参阅数据封装。

### 外部变量
另请参阅全局变量。

### 工厂方法
另请参阅类方法。

### 工厂对象
另请参阅类对象。

### 正式协议
使用 @protocol 指令声明名称下分组在一起的一组相关方法。不同的类（不一定相关）可以通过实现（或继承）其所有必需方法来采用正式协议。另请参阅非正式协议。

### 转发
将消息及其关联参数发送到另一个方法以执行的过程。

### Foundation 框架
构成应用程序开发基础的类、函数和协议的集合，提供内存管理、文件和 URL 访问、归档、使用集合、字符串以及数字和日期对象等基本设施。

### 框架
一组相关的类、函数、协议、文档、头文件和其他资源的集合。例如，Cocoa 框架用于在 Mac OS X 下开发交互式图形应用程序。

### 函数
由名称标识的语句块，可以按值接受一个或多个传递给它的参数，并可选择返回一个值。函数可以是定义所在文件的局部（静态）函数，也可以是全局函数，在这种情况下，可以从其他文件中定义的函数或方法调用它们。

### 垃圾回收
一种自动释放未引用对象所使用内存的内存管理系统。iPhone 运行时环境不支持垃圾回收。

### gcc
自由软件基金会 (FSF) 开发的编译器的名称。gcc 支持多种编程语言，包括 C、Objective-C 和 C++。gcc 是 Mac OS X 中用于编译 Objective-C 程序的标准编译器。

### gdb
用于调试使用 gcc 编译的程序的标准调试工具。

### 获取方法
检索实例变量值的访问器方法。另请参阅设置方法。

### 全局变量
在任何方法或函数之外定义的变量，可以被同一源文件中的任何方法或函数访问，也可以被将该变量声明为 extern 的其他源文件访问。

### 头文件
包含常见定义、宏和变量声明的文件，通过 #import 或 #include 语句包含在程序中。

### id
可以保存指向任何类型对象的指针的通用对象类型。

### 不可变对象
值不可修改的对象。Foundation 框架中的示例包括 NSString、NSDictionary 和 NSArray 对象。另请参阅可变对象。

### 实现部分
类定义中包含相应接口部分（或协议定义指定）所声明方法的实际代码（即实现）的部分。

### 非正式协议
作为类别声明的逻辑相关方法集合，通常作为根类的类别。与正式协议不同，非正式协议中的所有方法不必全部实现。另请参阅正式协议。

### 继承
从类（从根对象开始）向下传递方法和实例变量到子类的过程。

### 实例
类的具体表示。实例通常是通过向类对象发送 alloc 或 new 消息创建的对象。

### 实例方法
可以由类的实例调用的方法。另请参阅类方法。

### 实例变量
在接口部分中声明（或从父类继承）且包含在对象的每个实例中的变量。实例方法可以直接访问其实例变量。

### Interface Builder
Mac OS X 下用于为应用程序构建图形用户界面的工具。

### 接口部分
用于声明类、其超类、实例变量和方法的部分。对于每个方法，还会声明参数类型和返回类型。另请参阅实现部分。

### 国际化
另请参阅本地化。

### isa
所有对象继承的在根对象中定义的特殊实例变量。isa 变量用于在运行时标识对象所属的类。

### 链接
将一个或多个目标文件转换为可执行程序的过程。

### 局部变量
作用域限于定义所在块的变量。变量可以是方法、函数或语句块的局部变量。

### 本地化
使程序适合在特定地理区域内执行的过程，通常通过将消息翻译成本地语言并处理本地时区、货币符号、日期格式等事项来实现。有时本地化仅用于指代语言翻译，而国际化一词用于指代过程的其余部分。

### 消息
发送到对象（接收者）的方法及其关联参数。

### 消息表达式
用方括号括起来的表达式，指定对象（接收者）和要发送到该对象的消息。

### 方法
属于类的过程，可以通过向类对象或类的实例发送消息来执行。另请参阅类方法和实例方法。

### 可变对象
值可以更改的对象。Foundation 框架支持可变和不可变的数组、集合、字符串和字典。另请参阅不可变对象。

### nil
类型为 id 的对象，用于表示无效对象。其值定义为 0。nil 可以接收消息。

### 通知
向在特定事件发生时注册接收警报（通知）的对象发送消息的过程。

### NSObject
Foundation 框架下的根对象。

### 空字符
值为 0 的字符。空字符常量表示为 ‘\0’。

### 空指针
无效指针值，通常定义为 0。

### 对象
一组变量和关联方法。可以向对象发送消息以导致其某个方法执行。

### 面向对象编程
基于类和对象并对这些对象执行操作的编程方法。

### 父类
另一个类继承的类。也称为超类。

### 指针
引用另一个对象或数据类型的值。指针实现为内存中特定对象或值的地址。类的实例是指向内存中对象数据位置的指针。

### 多态
不同类的对象接受相同消息的能力。

### 预处理器
对源代码进行首遍处理的程序，处理以 # 开头的行，这些行推测包含特殊的预处理器语句。常见用途包括使用 #define 定义宏、使用 #import 和 #include 包含其他源文件，以及使用 #if、#ifdef 和 #ifndef 有条件地包含源行。

### 过程式编程语言
程序由对一组数据进行操作的过程和函数定义的语言。





**属性声明** 一种用于为实例变量指定属性的方式，使编译器能够为实例变量生成无泄漏且线程安全的访问器方法。属性声明还可用于为将在运行时动态加载的访问器方法声明属性。

**属性列表** 一种以标准化格式表示不同类型对象的表示形式。属性列表通常以XML格式存储。

**协议** 一个类为符合或采用该协议而必须实现的方法列表。协议提供了一种在类之间标准化接口的方式。另请参阅正式协议和非正式协议。

**接收者** 发送消息的目标对象。在被调用的方法内部，接收者可以称为self。

**引用计数** 另请参阅保留计数。

**保留计数** 对象被引用次数的计数。通过向对象发送retain消息来递增，通过向对象发送release消息来递减。

**根对象** 继承层次结构中最顶层且没有父对象的对象。

**运行时** 程序执行的时间；也指负责执行程序指令的机制。

**选择子** 用于为对象选择要执行的方法的名称。编译后的选择子类型为SEL，可以使用@selector指令生成。

**self** 在方法内部用于引用消息接收者的变量。

**集合** 在Foundation中由NSSet、NSMutableSet和NSCountedSet类实现的无序唯一对象集合。

**设置器方法** 用于设置实例变量值的访问器方法。另请参阅获取器方法。

**语句** 以分号终止的一个或多个表达式。

**语句块** 用一组花括号括起来的一个或多个语句。可以在语句块内声明局部变量，其作用域仅限于该块。

**静态函数** 使用static关键字声明的函数，只能由同一源文件中定义的其他函数或方法调用。

**静态类型** 在编译时显式标识对象所属的类。另请参阅动态类型。

**静态变量** 作用域限于其定义所在块或模块的变量。静态变量的默认初始值为0，并在方法或函数调用之间保留其值。

**结构** 一种聚合数据类型，可以包含不同类型的成员。结构可以赋值给其他结构，作为参数传递给函数和方法，也可以由它们返回。

**子类** 也称为子类，子类从其父类或超类继承方法和实例变量。

**super** 在方法中用于引用接收者父类的关键字。

**超类** 特定类的父类。另请参阅super。

**合成方法** 编译器为你自动创建的设置器或获取器方法。它已添加到Objective-C 2.0语言中。

**UIKit** 用于在iPhone和Touch上开发应用程序的框架。除了提供用于处理窗口、按钮和标签等常规UI元素的类之外，它还定义了用于处理设备特定功能（如加速度计和触摸界面）的类。UIKit是Cocoa Touch的一部分。

**Unicode字符** 一种用于表示包含多达数百万个字符的字符集中字符的标准。NSString和NSMutableString类用于处理包含Unicode字符的字符串。

**联合** 一种聚合数据类型，例如包含共享同一存储区域的成员的结构。任何时候只能有一个成员占用该存储区域。

**Xcode** 用于Mac OS X程序开发的编译和调试工具。

**XML** 可扩展标记语言。Mac OS X上生成的属性列表的默认格式。

**区域** 用于分配数据和对象的指定内存区域。程序可以使用多个区域来更高效地管理内存。

## 附录 B
Objective-C 2.0 语言摘要

本附录以适合快速参考的格式总结了Objective-C语言。它并非旨在提供语言的完整定义，而是对其特性的一种更非正式的描述。在完成正文后，你应该彻底阅读本附录中的材料。这样做不仅能巩固你所学的内容，还能让你更全面地理解Objective-C。

本摘要基于ANSI C99（ISO/IEC 9899:1999）标准及Objective-C 2.0语言扩展。撰写本文时，我Mac OS X v10.5.5系统上使用的GNU gcc编译器的最新版本为4.0.1。

### 双字符和标识符

### 双字符字符

以下特殊的两字符序列（双字符）等效于列出的单字符标点符号：

| 双字符 | 含义 |
| :--- | :--- |
| `<:` | `[` |
| `:>` | `]` |
| `<%` | `{` |
| `%>` | `}` |
| `#:` | `#` |
| `%:%` | `##` |

### 标识符

Objective-C中的标识符由字母（大写或小写）、通用字符名（\u）、数字或下划线字符组成。标识符的第一个字符必须是字母、下划线或通用字符名。标识符的前31个字符在外部名称中保证有意义，前63个字符在内部标识符或宏名称中保证有意义。

### 通用字符名

通用字符名由字符\u后跟四个十六进制数字，或字符\U后跟八个十六进制数字组成。如果标识符的第一个字符由通用字符指定，其值不能是数字字符。当在标识符名称中使用通用字符时，也不能指定值小于A0₁₆（24₁₆、40₁₆或60₁₆除外）或在D800₁₆到DFFF₁₆范围内（包含两端）的字符。通用字符名可用于标识符名称、字符常量和字符串。

### 关键字

- 此处列出的标识符是对Objective-C编译器具有特殊含义的关键字：
  - _Complex
  - _Imaginary
  - auto
  - break
  - _Bool
  - byref
  - byte
  - case
  - char
  - const
  - continue
  - default
  - do
  - double
  - else
  - enum
  - extern
  - float
  - for
  - goto
  - if
  - in
  - inline
  - inout
  - int
  - long
  - oneway
  - out
  - register
  - restrict
  - return
  - self
  - short
  - signed
  - sizeof
  - static
  - struct
  - super
  - switch
  - typedef
  - union
  - unsigned
  - void
  - volatile
  - while

### 指令

编译器指令以@符号开头，专门用于处理类和对象，如表B.1所总结。

| 指令 | 含义 | 示例 |
|---|---|---|
| @"chars" | 定义一个常量NSString字符串对象（相邻字符串会被连接。） | NSString *url = @"http://www.kocham-wood.com"; |
| @class c1, c2,... | 将c1, c2,...声明为类。 | @class Point, Rectangle; |
| @defs (class) | 返回类的结构变量列表。 | struct Fract { @defs(Fraction); } *FractPtr; fractPtr = (struct Fract *) [[Fraction alloc] init]; |
| @dynamic names | names的访问器方法可能会动态提供 | @dynamic drawRect; |
| @encode (type) | 类型的字符串编码。 | @encode (int *) |
| @end | 结束接口部分、实现部分或协议部分。 | @end |
| @implementation | 开始实现部分。 | @implementation Fraction |
| @interface | 开始接口部分。 | @interface Fraction: NSObject <copying> |
| @private | 定义一个或多个实例变量的作用域。 | 另请参阅“实例变量。” |
| @protected | 定义一个或多个实例变量的作用域。 | |
| @public | 定义一个或多个实例变量的作用域。 | |
| @property (list) names | 为names声明列表中的属性。 | @property (retain, nonatomic) NSString *name; |
| @protocol | 为指定协议创建一个Protocol对象。 | @protocol (Copying) {...} if ([myobj conformsTo: protocol) |
| @protocol name | 开始为name定义协议。 | @protocol Copying |
| @selector (method) | 指定方法的SEL对象。 | if ([myobj respondsTo: selector (allocFP)] {...} |
| @synchronized (object) | 开始由单个线程执行的块。执行称为互斥（mutex）信号量。 | |
| @synthesize names | 如果未提供，则为names生成访问器方法。 | @synthesize name, email; 另请参阅“实例变量。” |
| @try | 开始用于捕获异常的块。 | 另请参阅“异常处理。” |
| @catch (exception) | 开始用于处理异常的块。 | |
| @finally | 开始一个块，无论前面的@try块中是否抛出异常，该块都会执行。 | |
| @throw | 抛出异常。 | |





## 预定义标识符

表 B.2 列出了在 Objective-C 程序中具有特殊含义的标识符。

| 标识符 | 含义 |
| :--- | :--- |
| _cmd | 方法中自动定义的局部变量，包含该方法的选择子 |
| __func__ | 函数或方法中自动定义的局部字符串变量，包含该函数或方法的名称 |
| BOOL | 布尔值，通常与 YES 和 NO 一起使用 |
| Class | 类对象类型 |
| id | 泛型对象类型 |
| IMP | 返回 id 类型值的方法的指针 |
| nil | 空对象 |
| Nil | 空类对象 |
| NO | 定义为 (BOOL) 0 |
| NSObject | 在 <Foundation/NSObject.h> 中定义的根 Foundation 对象 |
| Protocol | 用于存储协议信息的类名称 |
| SEL | 编译后的选择子 |
| self | 方法中自动定义的局部变量，引用消息的接收者 |
| super | 消息接收者的父对象 |
| YES | 定义为 (BOOL) 1 |

## 注释

有两种方法可以将注释插入程序中。注释可以以两个字符 // 开头，在这种情况下，该行上随后的任何字符都会被编译器忽略。

注释也可以以两个字符 /* 开头，并在遇到字符 */ 时结束。注释内可以包含任何字符，可以跨越程序的多行。注释可以在程序中允许空白的任何位置使用。但是，注释不能嵌套，这意味着遇到的第一个 /* 字符将结束注释，无论你使用多少个 /* 字符。

## 常量

### 整数常量

整数常量是一串数字，可选地前面加上加号或减号。如果第一个数字是 0，则该整数被视为八进制常量，在这种情况下，随后的所有数字必须是 0–7。如果第一个数字是 0 并且紧随其后的是字母 x（或 X），则该整数被视为十六进制常量，随后的数字可以在 0–9 或 a–f（或 A–F）范围内。

可以在十进制整数常量的末尾添加后缀字母 U 或 u，使其成为 long int 常量。如果该值无法放入 long int 中，则将其视为 long long int。如果在八进制或十六进制常量的末尾添加后缀字母 l 或 L，如果它能放入 long int 中，则将其视为 long int；如果不能放入，则将其视为 long long int。最后，如果它无法放入 long long int 中，则将其视为 unsigned long long int 常量。

可以在十进制整数常量的末尾添加后缀字母 LL 或 ll，使其成为 long long int。当添加到八进制或十六进制常量的末尾时，它首先被视为 long long int，如果不能放入，则将其视为 unsigned long long int 常量。

可以在整数常量的末尾添加后缀 u 或 U，使其成为无符号类型。如果常量太大无法放入 unsigned int 中，则将其视为 unsigned long int。如果它太大无法放入 unsigned long int 中，则将其视为 unsigned long long int。

可以在整数常量的末尾同时添加无符号和 long 后缀，使其成为 unsigned long int。如果常量太大无法放入 unsigned long int 中，则将其视为 unsigned long long int。

可以在整数常量的末尾同时添加无符号和 long-long 后缀，使其成为 unsigned long long int。

如果无后缀的十进制整数常量太大无法放入 signed int 中，则将其视为 long int。如果它太大无法放入 long int 中，则将其视为 long long int。如果无后缀的八进制或十六进制整数常量太大无法放入 signed int 中，则将其视为 unsigned int。如果它太大无法放入 unsigned int 中，则将其视为 long int，如果它太大无法放入 long int 中，则将其视为 unsigned long int。如果它太大无法放入 unsigned long int 中，则将其视为 long long int。最后，如果它太大无法放入 long long int 中，则该常量被视为 unsigned long long int。

### 浮点常量

浮点常量由一串十进制数字、一个小数点和另一串十进制数字组成。可以在值前加上减号以表示负值。此外，小数点前或后的数字序列可以省略，但不能同时省略。

如果浮点常量后紧跟字母 e（或 E）和一个可选的带符号整数，则该常量以科学计数法表示。这个整数（指数）表示值（即字母 e 前面的尾数）乘以 10 的幂（例如，1.5e-2 表示 1.5 X 10^-2 或 .015）。

十六进制浮点常量由前导 0x 或 0X 开头，后跟一个或多个十进制或十六进制数字，后跟可选的 p 或 P，后跟可选的带符号二进制指数。例如，0x3p10 表示值 3 X 2^10。编译器将浮点常量视为双精度值。可以添加后缀字母 f 或 F 以指定 float 常量而非 double 常量，并可以添加后缀字母 l 或 L 以指定 long double 常量。

### 字符常量

单引号括起来的字符是字符常量。单引号内包含多个字符的处理方式由实现定义。可以在字符常量中使用通用字符来指定标准字符集中未包含的字符。

### 转义序列

会识别特殊转义序列，并由反斜杠字符引入。

这些转义序列列于此：

| 字符 | 含义 |
| --- | --- |
| \a | 可听警报 |
| \b | 退格 |
| \f | 换页 |
| \n | 换行 |
| \r | 回车 |
| \t | 水平制表符 |
| \v | 垂直制表符 |
| \\ | 反斜杠 |
| \" | 双引号 |
| \' | 单引号 |
| \? | 问号 |
| \ooo | 八进制字符值 |
| \unnnn | 通用字符名 |
| \Unnnnnnnn | 通用字符名 |
| \xnn | 十六进制字符值 |

在八进制字符的情况下，可以指定一到三个八进制数字。在最后三种情况下，使用十六进制数字。

## 512 附录 B Objective-C 2.0 语言摘要

### 宽字符常量

宽字符常量写作 L'x'。此类常量的类型是 wchar_t，如在标准头文件 <stddef.h> 中定义。宽字符常量提供了一种方式来表示无法用普通 char 类型完全表示的字符集中的字符。

### 字符串常量

由双引号括起来的零个或多个字符序列表示字符串常量。字符串中可以包含任何有效字符，包括先前列出的任何转义字符。编译器会自动在字符串末尾插入一个空字符 ('\0')。

通常，编译器生成指向字符串中第一个字符的指针，类型为 'pointer to char'。但是，当字符串常量与 sizeof 运算符一起用于初始化字符数组，或与 & 运算符一起使用时，字符串常量的类型为 'array of char'。

字符串常量不能由程序修改。

### 字符串连接

预处理器会自动将相邻的字符串常量连接在一起。字符串可以由零个或多个空白字符分隔。因此，下面三个字符串

```
"a" "character" "string"
"string"
```

与连接后的单个字符串等价

```
"a character string"
```

### 多字节字符

可以使用由实现定义的字符序列在字符串中切换不同状态，以便包含多字节字符。

### 宽字符串常量

来自扩展字符集的字符串常量使用格式 L"..." 表示。此类常量的类型为 'pointer to wchar_t'，其中 wchar_t 在 <stddef.h> 中定义。

### 常量字符串对象

可以通过在常量字符串前放置 @ 字符来创建常量字符串对象。该对象的类型为 NSConstantString。

相邻的常量字符串对象会连接在一起。因此，下面三个字符串对象

```
@"a" @"character" @"string"
```

与单个字符串对象等价

```
@"a character string"
```

### 枚举常量

已声明为枚举类型值的标识符被视为该特定类型的常量，否则编译器将其视为 int 类型。

## 数据类型和声明

本节总结了基本数据类型、派生数据类型、枚举数据类型和 typedef。本节还总结了声明变量的格式。

### 声明

在定义特定结构、联合、枚举数据类型或 typedef 时，编译器不会自动保留任何存储。定义只是告诉编译器有关特定数据类型的信息，并（可选地）将名称与其关联。这样的定义可以在函数或方法内部或外部进行。在前一种情况下，只有该函数或方法知道其存在；在后一种情况下，它在文件的其余部分都是已知的。

定义完成后，可以声明变量为该特定数据类型。声明为任何数据类型的变量都会为其保留存储，除非它是 extern 声明，在这种情况下，它可能或可能没有分配存储（参见“存储类和作用域”部分）。





该语言还允许在定义特定结构、联合或枚举数据类型的同时分配存储。只需在定义的终止分号之前列出变量即可。

## 基本数据类型

基本 Objective-C 数据类型在表 B.3 中汇总。可以使用以下格式声明特定基本数据类型的变量：

```
type name = initial_value;
```

为变量赋初始值是可选的，并受“变量”部分汇总规则的约束。可以使用以下通用格式同时声明多个变量：

```
type name = initial_value, name = initial_value, ... ;
```

在类型声明之前，还可以指定可选的存储类，如“变量”部分汇总所示。如果指定了存储类且变量类型为 int，则可以省略 int。例如

```
static counter;
```

此语句将 counter 声明为静态 int 变量。

表 B.3 基本数据类型汇总

| 类型 | 含义 |
| :--- | :--- |
| int | 整数值；即不包含小数点的值；保证至少包含 16 位精度 |
| short int | 精度降低的整数值；在某些机器上占用的内存是 int 的一半；保证至少包含 16 位精度 |
| long int | 扩展精度的整数值；保证至少包含 32 位精度 |
| long long int | 额外扩展精度的整数值；保证至少包含 64 位精度 |
| unsigned int | 正整数值；可存储的正值最大可达 int 的两倍；保证至少包含 16 位精度 |
| float | 浮点值；即可以包含小数位的值；保证至少包含六位精度 |
| double | 扩展精度的浮点值；保证至少包含 10 位精度 |
| long double | 额外扩展精度的浮点值；保证至少包含 10 位精度 |
| char | 单字符值；在某些系统中，在表达式中使用时可能发生符号扩展 |
| unsigned char | 与 char 相同，但确保不会因整型提升而发生符号扩展 |
| signed char | 与 char 相同，但确保会因整型提升而发生符号扩展 |
| _Bool | 布尔类型；足够大以存储值 0 或 1 |
| float _Complex | 复数 |
| double _Complex | 扩展精度的复数 |
| long double _Complex | 额外扩展精度的复数 |
| void | 无类型；用于确保不返回值的函数或方法不会被当作返回值来使用，或显式丢弃表达式的结果；也用作通用指针类型（void *） |

请注意，signed 修饰符也可以放在 short int、int、long int 和 long long int 类型前面。由于这些类型默认就是有符号的，因此这没有任何效果。

_Complex 和 _Imaginary 数据类型允许声明和操作复数和虚数，库中提供了用于支持这些类型算术运算的函数。通常，应在程序中包含文件 <complex.h>，该文件定义宏并声明用于处理复数和虚数的函数。

例如，可以使用如下语句声明并初始化 double _Complex 变量 c1，将其值设为 5 + 10.5i：

```
double _Complex c1 = 5 + 10.5 * i;
```

然后可以使用 creal 和 cimag 等库例程分别提取 c1 的实部和虚部。

实现不需要支持 _Complex 和 _Imaginary 类型，可以可选地支持其中一种而不支持另一种。

## 派生数据类型

派生数据类型是由一个或多个基本数据类型构建而成的类型。派生数据类型包括数组、结构、联合和指针（其中包括对象）。返回指定类型值的函数或方法也被视为派生数据类型。除函数和方法外，这些内容将在以下段落中汇总。函数和方法将分别在“函数”和“类”部分中介绍。

### 数组

### 一维数组

数组可以定义为包含任何基本数据类型或任何派生数据类型。不允许定义函数数组（尽管允许定义函数指针数组）。

数组声明的基本格式如下：

```
type name[n] = { initExpression, initExpression, ... };
```

表达式 n 确定数组 name 中的元素个数，可以省略，前提是指定了初始值列表。在这种情况下，数组的大小基于列出的初始值数量确定，或者如果使用指定初始化器，则基于引用的最大索引元素确定。

如果定义的是全局数组，则每个初始值必须是常量表达式。初始化列表中的值可以少于数组中的元素个数，但不能多于。如果指定的值较少，则只初始化数组中的相应元素——其余元素设置为 0。

数组初始化的一种特殊情况是字符数组，可以用常量字符串对其进行初始化。例如

```
char today[] = "Monday";
```

此语句将 today 声明为字符数组。该数组分别初始化为字符 ‘M’、‘o’、‘n’、‘d’、‘a’、‘y’ 和 ‘\0’。

如果显式指定字符数组的大小且不为终止空字符留出空间，编译器不会在数组末尾放置空字符：

```
char today[6] = "Monday";
```

此语句将 today 声明为包含六个字符的数组，并将其元素分别设置为字符 ‘M’、‘o’、‘n’、‘d’、‘a’ 和 ‘y’。

通过将元素编号放在一对方括号中，可以按任意顺序初始化特定数组元素。例如

```
int x = 1233;
int a[] = { [9] = x + 1, [2] = 3, [1] = 2, [0] = 1 };
```

此语句定义了一个名为 a 的 10 元素数组（基于数组中的最高索引），并将最后一个元素初始化为 x + 1 的值（1234），将前三个元素分别初始化为 1、2 和 3。

### 可变长度数组

在函数、方法或块内部，可以使用包含变量的表达式来指定数组的大小。在这种情况下，大小在运行时计算。例如，函数

```
int makeVals(int n)
{
    int valArray[n];
    ...
}
```

此函数定义了一个名为 valArray 的自动数组，大小为 n 个元素，其中 n 在运行时求值，并且在函数调用之间可以变化。可变长度数组不能初始化。

### 多维数组

声明多维数组的通用格式如下：

```
type name[d1][d2]...[dn] = initializationList;
```

数组名被定义为包含指定类型的 d1 × d2 × ... × dn 个元素。

例如

```
int three_d[5][2][20];
```

此语句定义了一个包含 200 个整数的三维数组 three_d。

引用多维数组中的特定元素时，需将每个维度所需的下标放在各自的一组方括号中。例如，语句

```
three_d[4][0][5] = 100;
```

此语句将 100 存储到数组 three_d 的指示元素中。

多维数组可以像一维数组一样进行初始化。可以使用嵌套的花括号对来控制数组元素的值赋。

以下语句将 matrix 声明为包含四行三列的二维数组：

```
int matrix[4][3] =
{
    { 1, 2, 3 },
    { 4, 5, 6 },
    { 7, 8, 9 },
};
```

## 附录 B Objective-C 2.0 语言摘要

matrix 第一行的元素分别设置为 1、2 和 3；第二行分别设置为 4、5 和 6；第三行分别设置为 7、8 和 9。第四行的元素设置为 0，因为未为该行指定任何值。声明

```
int matrix[4][3] =
{ { 1, 2, 3, 4, 5, 6, 7, 8, 9 } };
```

此声明将 matrix 初始化为相同的值，因为多维数组的元素按维度顺序初始化——即从最左侧维度到最右侧维度。

声明

```
int matrix[4][3] =
{ { 1 },
{ 4 },
{ 7 } };
```

此语句将 matrix 第一行的第一个元素设置为 1，第二行的第一个元素设置为 4，第三行的第一个元素设置为 7。其余所有元素默认设置为 0。

最后，声明

```
int matrix[4][3] = { [0][0] = 1, [1][1] = 5, [2][2] = 9 };
```

此语句将 matrix 的指示元素初始化为指定的值。

## 结构

### 通用格式：

```
struct name
{
memberDeclaration
memberDeclaration
} variablelist;
```

结构名被定义为包含每个成员声明指定的成员。每个此类声明由一个类型说明符后跟一个或多个成员名称的列表组成。

可以在定义结构时通过在终止分号之前列出变量来声明变量，也可以随后使用以下格式声明：

```
struct name variablelist;
```




定义结构体时如果省略了 *name*，则不能使用这种格式。在这种情况下，该结构体类型的所有变量都必须在定义时声明。

初始化结构体变量的格式与数组类似。其成员可以通过将初始值列表放在一对花括号中来初始化。如果初始化的是全局结构体，列表中的每个值都必须是常量表达式。

```
struct point
{
    float x;
    float y;
} start = { 100.0, 200.0 };
```

定义了一个名为 point 的结构体和一个名为 start 的 struct point 变量，并按指定的初始值进行初始化。可以使用以下表示法以任意顺序指定要初始化的特定成员：

.member = value

```
struct point end = { .y = 500, .x = 200 };
```

下面的声明

```
struct entry
{
    char *word;
    char def[];
} dictionary[1000] = {
    { "a", "first letter of the alphabet" },
    { "aardvark", "a burrowing African mammal" },
    { "aback", "to startle" }
};
```

声明 dictionary 包含 1,000 个 entry 结构体，前 3 个元素已初始化为指定的字符串指针。使用指定初始化器，你也可以这样写：

```
struct entry
{
    char *word;
    char def[];
} dictionary[1000] = {
    [0].word = "a", [0].def = "first letter of the alphabet",
    [1].word = "aardvark", [1].def = "a burrowing African mammal",
    [2].word = "aback", [2].def = "to startle"
};
```

## 附录 B Objective-C 2.0 语言摘要

或者等价地这样写：

```
struct entry
{
    char *word;
    char *def;
} dictionary[1000] = {
    { .word = "a", .def = "first letter of the alphabet" },
    { .word = "aardvark", .def = "a burrowing African mammal" },
    { .word = "aback", .def = "to startle" }
};
```

自动结构体变量可以像这样初始化为同一类型的另一个结构体：

```
struct date tomorrow = today;
```

这声明了日期结构体变量 tomorrow，并将其赋值为（先前声明的）日期结构体变量 today 的内容。

具有以下格式的成员声明

```
type fieldName : n
```

在结构体内部定义一个宽度为 n 位的字段，其中 n 是整数值。在某些机器上，字段可以从左到右打包，在其他机器上则从右到左打包。如果省略了 fieldName，则保留指定的位数但无法引用。如果省略了 fieldName 且 n 为 0，则接下来的字段将对齐到下一个存储单元边界，其中单元由实现定义。字段的类型可以是 int、signed int 或 unsigned int。int 字段是被视为有符号还是无符号由实现定义。地址运算符 (&) 不能应用于字段，且不能定义字段数组。

### 联合体

### 一般格式：

```
union name
{
    memberDeclaration
    memberDeclaration
    ...
} variableList;
```

这定义了一个名为 name 的联合体，其成员由每个 memberDeclaration 指定。联合体的每个成员共享重叠的存储空间，编译器确保保留足够的空间来容纳联合体中最大的成员。

变量可以在定义联合体时声明，也可以随后使用以下表示法声明：

```
union name variableList;
```

前提是定义联合体时为其指定了名称。

程序员有责任确保从联合体中检索的值与联合体内最后存储的值一致。联合体的第一个成员可以通过将初始值（在全局联合体变量的情况下，必须是常量表达式）放在一对花括号中来初始化：

```
union shared
{
    long long int l;
    long int w[2];
} swap = { 0xffffffff };
```

或者可以通过指定成员名称来初始化不同的成员，如：

```
union shared swap2 = { .w[0] = 0x0, .w[1] = 0xffffffff };
```

这声明了联合体变量 swap，并将 l 成员设置为十六进制 ffffffff。

自动联合体变量也可以初始化为同一类型的联合体，如：

```
union shared swap2 = swap;
```

### 指针

声明指针变量的基本格式如下：

```
type *name;
```

标识符 name 被声明为“指向类型的指针”类型，该类型可以是基本数据类型或派生数据类型。例如

```
int *ip;
```

声明 ip 为指向 int 的指针，而声明

```
struct entry *ep;
```

声明 ep 为指向 entry 结构体的指针。如果 Fraction 被定义为一个类，则声明

```
Fraction *myFract;
```

## 附录 B Objective-C 2.0 语言摘要

声明 myFract 为 Fraction 类型的对象——或者更明确地说，myFract 用于在对象实例被创建并赋值给变量后，保存指向该对象数据结构的指针。

指向数组中元素的指针被声明为指向数组中所含元素类型的指针。例如，先前的 ip 声明也可用于声明指向整数数组的指针。

也允许更高级形式的指针声明。例如，声明

```
char *tp[100];
```

声明 tp 为 100 个字符指针的数组，而声明

```
struct entry (*fNPtr) (int);
```

声明 fNPtr 为指向返回 entry 结构体并接受单个 int 参数的函数的指针。

可以通过将指针与值为 0 的常量表达式进行比较来测试指针是否为空。实现可以选择在内部使用非 0 值来表示空指针。但是，这种内部表示的空指针与常量值 0 之间的比较必须相等。

指针转换为整数以及整数转换为指针的方式取决于机器，存储指针所需的整数大小也是如此。

类型“指向 void 的指针”是通用指针类型。语言保证任何类型的指针都可以赋值给 void 指针，并可以再赋回而不改变其值。

类型 id 是通用对象指针。任何类的任何对象都可以赋值给 id 变量，反之亦然。

除了这两种特殊情况外，不允许赋值不同类型的指针，如果尝试这样做，通常会导致编译器发出警告消息。

### 枚举数据类型

### 一般格式：

```
enum name { enum_1, enum_2, ... } variableList;
```

枚举类型 name 使用枚举值 enum_1, enum_2, ... 定义，每个枚举值都是一个标识符，或者是一个后跟等号和常量表达式的标识符。variableList 是可选的变量列表（带有可选初始值），声明为 enum name 类型。

编译器从 0 开始为枚举标识符分配连续整数。如果标识符后跟 = 和常量表达式，则该表达式的值被赋给标识符。后续标识符从该常量表达式加一开始赋值。编译器将枚举标识符视为常量整数值。

如果要将变量声明为先前定义（并命名）的枚举类型，可以使用以下结构：

```
enum name variableList;
```

声明为特定枚举类型的变量只能赋予相同数据类型的值，尽管编译器可能不会将其标记为错误。

### typedef

typedef 语句用于为基本或派生数据类型分配新名称。typedef 不定义新类型，只是为现有类型提供新名称。因此，声明为新命名类型的变量会被编译器视为声明为与新名称关联的类型。

在形成 typedef 定义时，请像进行普通变量声明一样操作。然后，将新类型名称放在通常出现变量名称的位置。最后，在最前面放置关键字 typedef。

```
typedef struct
{
    float x;
    float y;
} POINT;
```

将名称 POINT 与包含两个名为 x 和 y 的浮点成员的结构体关联。随后可以声明变量为 POINT 类型，如下所示：

```
POINT origin = { 0.0, 0.0 };
```

### 类型修饰符：const、volatile 和 restrict

关键字 const 可以放在类型声明之前，告诉编译器该值不能被修改。因此，声明

```
const int xs = 100;
```

声明 xs 为常量整数。（也就是说，在程序执行期间它不会被设置为其他值。）编译器不需要标记尝试更改 const 变量值的行为。

volatile 修饰符明确告诉编译器该值会发生变化（通常是动态变化）。当 volatile 变量用于表达式时，其值在每次出现时都会被访问。

要将 port17 声明为“指向 char 的 volatile 指针”类型，请写下这一行：

```
char *volatile port17;
```


restrict 关键字可与指针一起使用。它是给编译器的优化提示（类似于变量的 register 关键字）。restrict 关键字指示编译器，该指针将是特定对象的唯一引用——也就是说，它不会在同一作用域内被任何其他指针引用。下面的代码行

```
int * restrict intPtrA;
int * restrict intPtrB;
```

告诉编译器，在定义 intPtrA 和 intPtrB 的作用域期间，它们永远不会访问相同的值。它们用于指向整数（例如在数组中）是互斥的。

## 表达式

变量名、函数名、消息表达式、数组名、常量、函数调用、数组引用以及结构体和联合体引用均被视为表达式。对其中任何一个表达式应用一元运算符（在适用时）也是表达式，将两个或多个此类表达式与二元或三元运算符组合也是表达式。最后，用括号括起来的表达式也是表达式。

任何非 void 类型且标识数据对象的表达式称为左值（lvalue）。如果可以为其赋值，则称为可修改的左值（modifiable lvalue）。

在某些位置需要可修改的左值表达式。赋值运算符左侧的表达式必须是可修改的左值。一元取地址运算符只能应用于可修改的左值或函数名。最后，自增和自减运算符只能应用于可修改的左值。

## Objective-C 运算符摘要

表 B.4 汇总了 Objective-C 语言中的各种运算符。这些运算符按优先级递减的顺序列出，分组在一起的运算符具有相同的优先级。

作为使用表 B.4 的示例，请考虑以下表达式：

```
b | c & d * e
```

乘法运算符的优先级高于按位或和按位与运算符，因为它在表 B.4 中位于这两者之上。同样，按位与运算符的优先级高于按位或运算符，因为前者在表中位于后者之上。因此，该表达式将被求值为

```
b | ( c & ( d * e ) )
```

现在，请考虑以下表达式：

```
b * c * d
```

## Appendix B Objective-C 2.0 Language Summary

表 B.4 Objective-C 运算符摘要

| 运算符 | 描述 | 结合性 |
| :--- | :--- | :--- |
| () | 函数调用 | |
| [] | 数组元素引用或消息表达式 | |
| -> | 指向结构体成员的引用 | 从左到右 |
| . | 结构体成员引用或方法调用 | |
| - | 一元负号 | |
| + | 一元正号 | |
| ++ | 自增 | |
| -- | 自减 | |
| ! | 逻辑非 | |
| ~ | 按位取反 | 从右到左 |
| * | 指针引用（间接寻址） | |
| & | 取地址 | |
| sizeof | 对象的大小 | |
| (type) | 类型转换（强制转换） | |
| * | 乘法 | |
| / | 除法 | 从左到右 |
| % | 取模 | |
| + | 加法 | 从左到右 |
| - | 减法 | |
| << | 左移 | 从左到右 |
| >> | 右移 | |
| < | 小于 | |
| <= | 小于或等于 | 从左到右 |
| > | 大于 | |
| >= | 大于或等于 | |
| == | 相等 | 从左到右 |
| != | 不相等 | |
| & | 按位与 | 从左到右 |
| ^ | 按位异或 | 从左到右 |
| \| | 按位或 | 从左到右 |
| && | 逻辑与 | 从左到右 |
| \|\| | 逻辑或 | 从左到右 |
| ? : | 条件运算符 | 从右到左 |
| = *= /= %= += -= <<= >>= &= ^= |= | 赋值运算符 | 从右到左 |
| , | 逗号运算符 | 从右到左 |

因为取模运算符和乘法运算符在表 B.4 中出现在同一分组中，所以它们具有相同的优先级。这些运算符列出的结合性为从左到右，表示该表达式将按以下方式求值：

```
( b * c ) * d
```

作为另一个示例，表达式

```
++a--b
```

将被求值为

```
++(a--b)
```

因为 -> 运算符的优先级高于 + 运算符。

最后，因为赋值运算符从右到左分组，语句

```
a = b = 0;
```

将被求值为

```
a = (b = 0);
```

其净结果是将 a 和 b 的值都设置为 0。对于表达式

```
x[i] + ++i
```

未定义编译器会先对加法运算符的左侧还是右侧求值。在这里，求值方式会影响结果，因为 i 的值可能在 x[i] 求值之前被递增。

求值顺序未定义的另一种情况是下面所示的表达式：

```
x[i] = ++i
```

在这种情况下，未定义 i 的值是在其被用作对 x 进行索引之前还是之后递增。

函数和方法参数的求值顺序也是未定义的。因此，在函数调用

```
f (i, ++i);
```

或消息表达式

```
[myFract setTo: i over: ++i];
```

中，i 可能会先被递增，从而导致相同的值作为两个参数发送给函数或方法。

Objective-C 语言保证 && 和 || 运算符将从左到右求值。此外，对于 &&，如果第一个操作数为 0，则保证不会对第二个操作数求值；对于 ||，如果第一个操作数非零，则保证不会对第二个操作数求值。在形成如下表达式时值得考虑这一事实：

```
if ( [dataFlag && [myData checkData] ]
```

因为，在这种情况下，只有当 dataFlag 的值为 0 时，才会调用 checkData。作为另一个示例，如果数组对象定义为包含 n 个元素，则以下开头的语句

```
if (index >= 0 && index < n && (aObjectAtIndex: index) == 0)
```

仅当 index 是数组的有效下标时，才会引用数组中包含的元素。

## 常量表达式

常量表达式是指每个项都是常量值的表达式。在以下情况下需要常量表达式：

- 1. 作为 switch 语句中 case 后面的值
- 2. 用于指定数组的大小
- 3. 用于为枚举标识符赋值
- 4. 用于指定结构体定义中的位字段大小
- 5. 用于为外部或静态变量赋初值
- 6. 用于为全局变量指定初始值
- 7. 作为 #if 预处理器语句中 #if 后面的表达式

在前四种情况下，常量表达式必须由整数常量、字符常量、枚举常量和 sizeof 表达式组成。可以使用的运算符仅限于算术运算符、按位运算符、关系运算符、条件表达式运算符和类型转换运算符。

在第五和第六种情况下，除了前面引用的规则外，还可以隐式或显式地使用取地址运算符。但是，它只能应用于外部或静态变量或函数。例如，表达式

```
&x + 10
```

将是一个有效的常量表达式，前提是 x 是外部或静态变量。此外，如果 a 是外部或静态数组，则表达式

```
&a[10] - 5
```

是一个有效的常量表达式。最后，因为 &a[0] 等同于表达式 a

```
a + sizeof (char) * 100
```

也是一个有效的常量表达式。

对于最后一种需要常量表达式的情况（#if 之后），规则与前四种情况相同，只是不能使用 sizeof 运算符、枚举常量和类型转换运算符。但是，允许使用特殊的 defined 运算符（请参阅“#if 指令”部分）。

## 算术运算符

已知
a, b 是除 void 之外的任何基本数据类型的表达式；
i, j 是任何整数数据类型的表达式；
表达式

- -a 对 a 的值取负；
- +a 返回 a 的值；
- a + b 将 a 与 b 相加；
- a - b 用 a 减去 b；
- a * b 将 a 乘以 b；
- a / b 用 a 除以 b；
- i % j 返回 i 除以 j 的余数。

在每个表达式中，对操作数执行常规算术转换（请参阅“基本数据类型转换”部分）。如果 a 是无符号的，则 -a 的计算方法是先对其应用整型提升，从提升类型的最大值中减去结果，然后将结果加 1。

如果两个整数值相除，结果会被截断。如果任一操作数为负数，截断方向未定义（例如，-3 / 2 在某些机器上可能产生 -1，在其他机器上可能产生 -2）；否则，截断始终朝向 0（3 / 2 始终产生 1）。有关指针算术运算的摘要，请参阅“指针的基本运算”部分。

## 逻辑运算符

已知
a, b 是除 void 之外的任何基本数据类型的表达式，或都是指针；
表达式

- a && b 如果 a 和 b 都非零，则值为 1，否则为 0（且仅当 a 非零时才会对 b 求值）；
- a || b 如果 a 或 b 中任一非零，则值为 1，否则为 0（且仅当 a 为 0 时才会对 b 求值）；
- ! a 如果 a 为 0，则值为 1，否则为 0。





## 530 附录 B Objective-C 2.0 语言摘要

将通常的算术转换应用于 a 和 b（参见章节“基本数据类型的转换”）。在所有情况下，结果的类型均为 int。

## 关系运算符

假设
a、b 为除 void 以外的任何基本数据类型的表达式，或均为指针；
表达式
- 如果 a 小于 b，则 a < b 的值为 1，否则为 0；
- 如果 a 小于或等于 b，则 a <= b 的值为 1，否则为 0；
- 如果 a 大于 b，则 a > b 的值为 1，否则为 0；
- 如果 a 大于或等于 b，则 a >= b 的值为 1，否则为 0；
- 如果 a 等于 b，则 a == b 的值为 1，否则为 0；
- 如果 a 不等于 b，则 a != b 的值为 1，否则为 0。

将通常的算术转换应用于 a 和 b（参见章节“基本数据类型的转换”）。前四个关系测试仅在指针均指向同一数组或同一结构或联合体的成员时才有意义。在每种情况下，结果的类型均为 int。

## 位运算符

假设
i、j、n 为任何整数数据类型的表达式；表达式
- i & j 对 i 和 j 执行按位 AND 运算；
- i | j 对 i 和 j 执行按位 OR 运算；
- i ^ j 对 i 和 j 执行按位 XOR 运算；
- ~i 取 i 的按位取反；
- i << n 将 i 左移 n 位；
- i >> n 将 i 右移 n 位。

对操作数执行通常的算术转换，但 << 和 >> 除外，在这种情况下仅对每个操作数执行整型提升（参见章节“基本数据类型的转换”）。如果移位计数为负数，或大于或等于被移位对象所包含的位数，则移位结果未定义。在某些机器上，右移是算术右移（符号填充），而在其他机器上则是逻辑右移（零填充）。移位操作的结果类型为提升后的左操作数的类型。

## 自增和自减运算符

假设
- `l` 是可修改的左值表达式，其类型未被限定为 `const`；
表达式
- `++l` 先递增 `l`，然后使用其值作为表达式的值；
- `l++` 先使用 `l` 作为表达式的值，然后递增 `l`；
- `--l` 先递减 `l`，然后使用其值作为表达式的值；
- `l--` 先使用 `l` 作为表达式的值，然后递减 `l`。

章节“指针的基本操作”描述了指针上的这些操作。

## 赋值运算符

假设
- `l` 是可修改的左值表达式，其类型未被限定为 `const`；
- `op` 是可用作赋值运算符的任何运算符（参见表 B.4）；
- `a` 是一个表达式；
表达式
- `l = a` 将 `a` 的值存储到 `l` 中；
- `l op= a` 对 `l` 和 `a` 应用 `op`，并将结果存储到 `l` 中。

在第一个表达式中，如果 a 是基本数据类型之一（void 除外），则将其转换为与 l 的类型匹配。如果 l 是指针，则 a 必须是与 l 类型相同的指针、void 指针或空指针。

如果它是 void 指针，则可以是任何指针类型。第二个表达式被视为写作 l = op (a)，但 l 仅被求值一次（考虑 x += 10）。

## 条件运算符

假设
- a、b、c 为表达式；
表达式
a ? b : c 的值为 b（如果 a 非零），否则为 c。仅对表达式 b 或 c 进行求值。

表达式 b 和 c 必须是相同的数据类型。如果不是，但两者都是算术数据类型，则应用通常的算术转换以使其类型相同。如果其中一个是指针而另一个是 0，则后者被视为与前者类型相同的空指针。如果其中一个是 void 指针而另一个是另一种类型的指针，则后者被转换为 void 指针，并且是结果类型。

## 类型转换运算符

假设
Type 是基本数据类型、枚举数据类型（由关键字 enum 修饰）或 typedef 定义的类型的名称，或是派生数据类型；
a 是一个表达式；
表达式
( type ) 将 a 转换为指定类型。

请注意，在方法声明或定义中使用带括号的类型并不是转换运算符的使用示例。

## sizeof 运算符

- 假设
- type 如前所述；
- a 是一个表达式；
- 表达式
- sizeof (type) 的值为包含指定类型的值所需的字节数；
- sizeof a 的值为保存 a 的求值结果所需的字节数。

如果 type 是 char，则结果定义为 1。如果 a 是已定义维数的数组的名称（无论是显式还是通过初始化隐式定义），且不是形参或未定义维数的 extern 数组，则 sizeof a 给出存储 a 中元素所需的字节数。

如果 a 是类的名称，则 sizeof (a) 给出保存 a 的实例所需的数据结构大小。

sizeof 运算符产生的整数类型为 size_t，它在标准头文件 <stddef.h> 中定义。

如果 a 是变长数组，则该表达式在运行时求值；否则，它在编译时求值，并可用于常量表达式（参见章节“常量表达式”）。

## 逗号运算符

- 假设
- a、b 为表达式；
- 表达式
- a, b 导致先对 a 求值，然后对 b 求值。该表达式的类型和值均为 b 的类型和值。

## 数组的基本操作

假设
- `a` 声明为包含 `n` 个元素的数组；
- `i` 是任何整数数据类型的表达式；
- `v` 是一个表达式；
- 表达式
- `a[0]` 引用 `a` 的第一个元素；
- `a[n - 1]` 引用 `a` 的最后一个元素；
- `a[i]` 引用 `a` 的第 `i` 个元素；
- `a[i] = v` 将 `v` 的值存储到 `a[i]` 中。

在每种情况下，结果的类型均为 `a` 中包含的元素的类型。有关指针和数组操作的摘要，请参见章节“指针的基本操作”。

## 结构体的基本操作

> **注意**
> 这也适用于联合体。

假设
- `x` 是类型为 `struct s` 的可修改左值表达式；
- `y` 是类型为 `struct s` 的表达式；
- `m` 是结构体 `s` 的一个成员的名称；
- `obj` 是任何对象；
- `M` 是任何方法；
- `v` 是一个表达式；
- 表达式
- `x` 引用整个结构体，类型为 `struct s`；
- `y.m` 引用结构体 `y` 的成员 `m`，类型为成员 `m` 声明的类型；
- `x.m = v` 将 v 赋值给 x 的成员 m，类型为成员 m 声明的类型；
- `x = y` 将 y 赋值给 x，类型为 struct s；
- `f (y)` 调用函数 f，将结构体 y 的内容作为参数传递（在 f 中，形参必须声明为类型 struct s）；
- `[obj M: y]` 在对象 obj 上调用方法 M，将结构体 y 的内容作为参数传递（在方法中，参数必须声明为类型 struct s）；
- `return y;` 返回结构体 y（函数或方法声明的返回类型必须为 struct s）。

## 指针的基本操作

假设
- `x` 是类型为 t 的左值表达式；
- `pt` 是类型为“指向 t 的指针”的可修改左值表达式；
- `v` 是一个表达式；
- 表达式
- `&x` 生成指向 x 的指针，类型为“指向 t 的指针”；
- `pt = &x` 将 pt 设置为指向 x，类型为“指向 t 的指针”；
- `pt = 0` 将空指针赋值给 pt；
- `pt == 0` 测试 pt 是否为空；
- `*pt` 引用 pt 所指向的值，类型为 t；
- `*pt = v` 将 v 的值存储到 pt 所指向的位置，类型为 t。




## 指向数组的指针

已知

- `a` 是类型 `t` 的元素数组；
- `pa1` 是类型为“指向 `t` 的指针”的可修改的左值表达式，指向 `a` 中的一个元素；
- `pa2` 是类型为“指向 `t` 的指针”的左值表达式，指向 `a` 中的一个元素，或指向 `a` 最后一个元素之后的位置；
- `v` 是一个表达式；
- `n` 是一个整型表达式；
- `the expression`
- `a`、`&a`、`&a[0]` 各自生成指向第一个元素的指针；
- `&a[n]` 生成指向 `a` 中第 `n` 个元素的指针，类型为“指向 `t` 的指针”；
- `*pa1` 引用 `pa1` 所指向的 `a` 的元素，类型为 `t`；
- `*pa1 = v` 将 `v` 的值存储到 `pa1` 所指向的元素中，类型为 `t`；
- `++pa1` 将 `pa1` 设置为指向 `a` 的下一个元素，无论 `a` 包含哪种类型的元素，类型为“指向 `t` 的指针”；
- `--pa1` 将 `pa1` 设置为指向 `a` 的前一个元素，无论 `a` 包含哪种类型的元素，类型为“指向 `t` 的指针”；
- `*++pa1` 先递增 `pa1`，然后引用 `pa1` 所指向的 `a` 中的值，类型为 `t`；
- `*pa1++` 引用 `pa1` 在递增之前所指向的 `a` 中的值，类型为 `t`；
- `pa1 + n` 生成一个指针，该指针比 `pa1` 指向 `a` 中更深处的 `n` 个元素，类型为“指向 `t` 的指针”；
- `pa1 - n` 生成一个指向 `a` 的指针，该指针指向比 `pa1` 所指向的位置更前的 `n` 个元素，类型为“指向 `t` 的指针”；
- `*(pa1 + n)` 将 `v` 的值存储到 `pa1 + n` 所指向的元素中，类型为 `t`；
- `pa1 < pa2` 测试 `pa1` 是否指向 `a` 中比 `pa2` 更早的元素，类型为 `int`（任何关系运算符都可用于比较两个指针）；
- `pa2 - pa1` 生成指针 `pa2` 和 `pa1` 之间 `a` 中包含的元素个数（假设 `pa2` 指向 `a` 中比 `pa1` 更靠后的元素），类型为整型；
- `a + n` 生成指向 `a` 中第 `n` 个元素的指针，类型为“指向 `t` 的指针”，在所有方面都等同于表达式 `&a[n]`；
- `*(a + n)` 引用 `a` 中第 `n` 个元素，类型为 `t`，在所有方面都等同于表达式 `a[n]`。

由两个指针相减产生的整数的实际类型由 `ptrdiff_t` 指定，该类型定义在标准头文件 `<stddef.h>` 中。

## 指向结构体的指针

已知
- `x` 是类型 `struct s` 的左值表达式；
- `ps` 是类型为“指向 `struct s` 的指针”的可修改的左值表达式；
- `m` 是结构体 `a` 的成员名称，类型为 `t`；
- `v` 是一个表达式；

表达式：
- `&x` 生成指向 `x` 的指针，类型为“指向 `struct s` 的指针”；
- `ps = &x` 将 `ps` 设置为指向 `x`，类型为“指向 `struct s` 的指针”；
- `ps->m` 引用 `ps` 所指向结构体的成员 `m`，类型为 `t`；
- `(*ps).m` 也引用此成员，在所有方面都等同于表达式 `ps->m`；
- `ps->m = v` 将 `v` 的值存储到 `ps` 所指向结构体的成员 `m` 中，类型为 `t`

## 复合字面量

复合字面量是用括号括起来的类型名，后跟一个初始化列表。它创建一个指定类型的无名值，其作用域限于创建它的块，或者如果在任何块之外定义，则具有全局作用域。在后一种情况下，初始化器必须全部是常量表达式。

例如，

```
(struct point) { .x = 0, .y = 0 }
```

是一个表达式，生成带有指定初始值的类型 `struct point` 的结构体。这可以赋值给另一个 `struct point` 结构体，如下所示：

```
origin = (struct point) { .x = 0, .y = 0 };
```

或者可以将其传递给期望 `struct point` 类型参数的函数或方法，如下所示：

```
moveToPoint ((struct point) { .x = 0, .y = 0 });
```

除结构体外，其他类型也可以定义——例如，如果 `intPtr` 是类型 `int *`，则语句

```
intPtr = (int [100]) { [0] = 1, [50] = 50, [99] = 99 };
```

（可以出现在程序中的任何位置）将 `intPtr` 设置为指向包含 100 个整数的数组，其中 3 个元素按指定方式初始化。

如果未指定数组的大小，则由初始化列表确定。

## 基本数据类型转换

Objective-C 语言按照预定义顺序转换算术表达式中的操作数，称为常规算术转换：

- 1. 如果任一操作数是类型 `long double`，则将另一个转换为 `long double`，结果类型即为此类型。
- 2. 如果任一操作数是类型 `double`，则将另一个转换为 `double`，结果类型即为此类型。
- 3. 如果任一操作数是类型 `float`，则将另一个转换为 `float`，结果类型即为此类型。
- 4. 如果任一操作数是类型 `_Bool`、`char`、`short int`、`int` 位域或枚举数据类型，则如果 `int` 可以完全表示其值范围，将其转换为 `int`；否则，将其转换为 `unsigned int`。如果两个操作数类型相同，则结果类型即为此类型。
- 5. 如果两个操作数都是有符号或都是无符号，则将较小的整数类型转换为较大的整数类型，结果类型即为此类型。
- 6. 如果无符号操作数的大小等于或大于有符号操作数，则将有符号操作数转换为无符号操作数的类型，结果类型即为此类型。
- 7. 如果有符号操作数可以表示无符号操作数中的所有值，则将后者转换为前者的类型（如果前者可以完全表示其值范围），结果类型即为此类型。
- 8. 如果执行到此步骤，则将两个操作数都转换为与有符号类型对应的无符号类型。

第 4 步更正式地称为 *整型提升*。
在大多数情况下，运算符转换行为良好，但应注意以下几点：

- 1. 将 `char` 转换为 `int` 在某些机器上可能涉及符号扩展，除非 `char` 被声明为 `unsigned`。
- 2. 将有符号整数转换为更长的整数会将符号扩展到左侧；将无符号整数转换为更长的整数会在左侧填充零。
- 3. 将任何值转换为 *布尔型*，如果值为零则结果为 0，否则结果为 1。
- 4. 将较长的整数转换为较短的整数会导致整数左侧被截断。
- 5. 将浮点值转换为整数会导致值的小数部分被截断。如果整数不足以容纳转换后的浮点值，则结果未定义；将负浮点值转换为无符号整数的结果也未定义。
- 6. 将较长的浮点值转换为较短的浮点值可能会在截断前进行四舍五入，也可能不会。

## 存储类与作用域

术语 *存储类* 指的是编译器为变量分配内存的方式，以及特定函数或方法定义的作用域。存储类包括 `auto`、`static`、`extern` 和 `register`。在声明中可以省略存储类，系统会分配一个默认存储类，如下文所述。

术语 *作用域* 指的是特定标识符在程序中的含义范围。在任何函数、方法或语句块（以下称为 *块*）之外定义的标识符可以在文件中随后的任何位置引用。在 *块* 内定义的标识符是该 *块* 的局部标识符，可以局部重新定义在其外部定义的标识符。标签名称在整个 *块* 中都是已知的，形式参数名称也是如此。标签、实例变量、结构体和结构体成员名称、联合体和联合体成员名称以及枚举类型名称不必彼此不同，也不必与变量、函数或方法名称不同。但是，枚举标识符必须与变量名称以及在同一作用域内定义的其他枚举标识符不同。类名具有全局作用域，必须与具有相同作用域的其他变量和类型名称不同。

## 函数

如果在定义函数时指定了存储类，则必须是 `static` 或 `extern`。声明为 `static` 的函数只能从包含该函数的同一文件中引用。指定为 `extern`（或未指定任何类）的函数可以被其他文件中的函数或方法调用。

## 变量

表 B.5 总结了声明变量时可以使用的各种存储类，以及它们的作用域和初始化方法。

### 表 B.5 变量：存储类、作用域和初始化摘要。

| 存储类为 | 变量声明位置 | 可引用位置 | 初始化方式 | 注释 |
|---|---|---|---|---|
| static | 在任何 *块* 之外 | 文件中的任何位置 | 仅限常量表达式 | 变量仅在程序执行开始时初始化一次；值在 *块* 之间保留；默认值为 0 |
| | 在 *块* 内 | 在 *块* 内 | | |
| extern | 在任何 *块* 之外 | 文件中的任何位置 | 仅限常量表达式 | 变量必须至少在一个不带 `extern` 关键字的位置声明，或在一个使用 `extern` 关键字的位置声明并赋予初始值 |
| | 在 *块* 内 | 在 *块* 内 | | |
| auto | 在 *块* 内 | 在 *块* 内 | 任何有效表达式 | 每次进入 *块* 时初始化变量；无默认值 |




## 表 B.5 变量：存储类、作用域和初始化摘要。

| 如果存储类为 | 且变量在以下位置声明 | 则它可以在以下位置引用 | 并可用以下内容初始化 | 注释 |
| :--- | :--- | :--- | :--- | :--- |
| `register` | 在 BLOCK 内部 | 在 BLOCK 内 | 任何有效表达式 | 不保证赋值 `register`；对可声明的变量类型有不同限制；不能获取 `register` 变量的地址；每次进入 `BLOCK` 时初始化；无默认值 |
| `omitted` | 在任何 BLOCK 之外 | 在文件中的任何位置，或由包含适当声明的其他文件引用 | 仅限常量表达式 | 此声明只能出现在一个位置；变量在程序执行开始时初始化；默认值为 0； |
| | 在 BLOCK 内部 | （参见 auto） | （参见 auto） | 默认为 auto |

## 实例变量

实例变量可以被为类定义的任何实例方法访问，无论是在 `interface` 部分中，还是在显式定义该变量的部分，或在为类创建的类别中。继承的实例变量也可以直接访问，无需任何特殊声明。类方法无法访问实例变量。

特殊指令 `@private`、`@protected` 和 `@public` 可用于控制实例变量的作用域。这些指令出现后，一直有效，直到遇到结束实例变量声明的右花括号，或使用另外三个列出的指令之一为止。例如，以下内容开始为名为 Point 的类声明接口，该类包含四个实例变量：

```
@interface Point: NSObject
{
    @private
        int internalID;
    @protected
        float x;
        float y;
    @public
        BOOL valid;
}
```

internalID 变量是私有的，x 和 y 变量是受保护的（默认），valid 变量是公共的。

这些指令在表 B.6 中总结。

| 如果变量在以下指令之后声明... | ...则它可以被引用... | 注释 |
|---|---|---|
| @protected | 由类中的实例方法、子类中的实例方法以及类扩展中的实例方法引用 | 这是默认值。 |
| @private | 由类中的实例方法和类中任何类别扩展的实例方法引用，但不能由任何子类引用 | 这将访问限制在类本身。 |
| @public | 由类中的实例方法、子类中的实例方法以及类扩展中的实例方法引用；还可以通过对类的实例应用结构指针间接运算符（->）后跟实例变量名（如 myRect->numerators）从其他函数或方法访问 | 除非必要，否则不应使用；这违背了数据封装的概念。 |

## 附录 B Objective-C 2.0 语言摘要

## 函数

本节总结了函数的语法和操作。

### 函数定义

**一般格式：**

```
returnType name ( type1 param1, type2 param2, ... )
{
    variableDeclarations

    programStatement
    programStatement
    ...

    return expression;
}
```

定义了名为 _名称_ 的函数，它返回类型 _返回类型_ 的值，并具有形式参数 _参数1, 参数2, ..., 参数n_。_参数1_ 声明为类型 _类型1_，_参数2_ 为类型 _类型2_，以此类推。

局部变量通常在函数开头声明，但这不是必须的。它们可以在任何地方声明，在这种情况下，它们的访问权限仅限于函数中声明之后出现的语句。

如果函数不返回值，_返回类型_ 指定为 void。

如果在括号内仅指定 void，则函数不接受参数。如果 ... 用作列表中的最后一个（或唯一）参数，则函数接受可变数量的参数，如下所示：

```
int printf ( char *format, ... )
{
    ...
}
```

一维数组参数的声明不必指定数组中的元素数量。对于多维数组，必须指定除第一个维度外的每个维度的大小。

有关 return 语句的讨论，请参见"return 语句"部分。

仍然支持一种较旧的函数定义方式。一般格式是

```
returnType name ( param1, param2, ... )
param_declarations
{
    variableDeclarations

    programStatement
    programStatement
    ...

    return expression;
}
```

544 附录 B Objective-C 2.0 语言摘要

在这里，括号内仅列出参数名。如果不预期任何参数，则左括号和右括号之间什么都不出现。每个参数的类型在括号外、函数定义的左花括号之前声明。例如，以下内容定义了一个名为 rotate 的函数，它接受名为 value 和 n 的两个参数。

```
unsigned int rotate (value, n)
unsigned int value;
int n;
{
   ...
}
```

第一个参数是 unsigned int，第二个参数是 int。

关键字 inline 可以放在函数定义前面，作为对编译器的提示。某些编译器会用函数本身的实际代码替换函数调用，从而实现更快的执行。示例如下：

```
inline int min (int a, int b)
{
   return ( a < b ? a : b );
}
```

## 函数调用

一般格式：

```
name ( arg1, arg2, ... )
```

调用名为 name 的函数，并将值 arg1、arg2、... 作为参数传递给该函数。如果函数不接受参数，则仅指定左括号和右括号（如 initialize ()）。

如果你正在调用在调用之后定义的函数，或在另一个文件中定义的函数，则应为该函数包含一个原型声明，其一般格式如下：

```
returnType name (type param1, type2 param2, ... );
```

这告诉编译器函数的返回类型、它接受的参数数量以及每个参数的类型。例如，行

```
long double power (double x, int n);
```

声明 power 是一个返回 long double 并接受两个参数的函数——第一个参数是 double，第二个参数是 int。括号内的参数名实际上是虚拟名称，如果需要可以省略，因此

```
long double power (double, int);
```

同样有效。

如果编译器之前已遇到函数定义或函数的原型声明，则在调用函数时，每个参数的类型会自动转换（在可能的情况下）以匹配函数期望的类型。

如果既未遇到函数定义，也未遇到原型声明，则编译器假设函数返回 int 类型的值，并自动将所有 float 参数转换为 double 类型，并对任何整数参数执行整型提升，如"基本数据类型转换"部分所述。其他函数参数在不转换的情况下传递。

接受可变数量参数的函数必须声明为如此。否则，编译器有权根据调用中实际使用的参数数量，假设函数接受固定数量的参数。

如果函数采用旧式格式定义（请参阅“函数定义”部分），则函数声明采用以下格式：

```
returnType name ( );
```

此类函数的参数按上一段所述进行转换。

返回类型声明为 void 的函数会导致编译器标记任何尝试使用返回值的函数调用。

传递给函数的所有参数均按值传递；因此，函数无法更改它们的值。但是，如果将指针传递给函数，则函数可以更改指针引用的值，但仍无法更改指针变量本身的值。

## 函数指针

函数名（后面不带一组括号）会生成指向该函数的指针。地址运算符也可以应用于函数名以生成指向它的指针。

如果 fp 是指向函数的指针，则可以通过编写以下内容来调用相应的函数：

```
fp ()
```

或

```
(*fp) ()
```

如果函数接受参数，则可以将它们列在括号内。





## 类

本节总结了与类相关的语法和语义。

## 类定义

类定义包括在接口部分中声明实例变量和方法，并在实现部分中定义每个方法的代码。

## 接口部分

### 一般格式：

```
@interface className : parentClass <protocol, ...>
{
    instanceVariableDeclarations
}
methodDeclaration
methodDeclaration
...
@end
```

类 className 与其父类 parentClass 一起被声明。如果 className 还采用一个或多个正式协议，则协议名称会列在 parentClass 后面的一对尖括号内。在这种情况下，相应的实现部分必须包含列出的协议中所有此类方法的定义。

如果省略了冒号和 parentClass，则声明一个新的根类。

## 实例变量声明

可选的 instanceVariableDeclarations 部分列出了类中每个实例变量的类型和名称。className 的每个实例都拥有自己的一组这些变量，加上从 parentClass 继承的任何变量。所有此类变量都可以直接通过名称引用，无论是由 className 中定义的实例方法，还是由 className 的任何子类引用。如果通过 @private 指令限制了访问，子类无法访问以这种方式声明的变量（请参阅“实例变量”部分）。

类方法无法访问实例变量。

## 属性声明

### 一般格式：

```
@property (attributes) namelist;
```

这将使用指定的逗号分隔属性列表来声明属性。

namelist 是已声明类型的属性名称的逗号分隔列表：

```
(type) propertyName1, propertyName2, propertyName3, ...
```

@property 指令可以出现在类、协议或类别的方法声明部分中的任何位置。

### 表 B.7 属性特性

| 特性 | 含义 |
|---|---|
| assign | 在设置方法中使用简单赋值来设置实例变量的值。（这是默认特性。） |
| copy | 使用 copy 方法来设置实例变量的值。 |
| getter=name | 使用 name 作为 getter 方法的名称，而不是 propertyName，后者是合成 getter 方法的默认名称。 |
| nonatomic | 来自合成 getter 方法的值可以直接返回。如果未声明此特性，则访问器方法是原子的——这意味着对实例变量的访问是互斥锁定的。这通过确保 get 或 set 操作在单个线程中运行，在多线程环境中提供保护。此外，默认情况下，在非垃圾回收环境中，合成的 getter 方法在返回其值之前会保留并自动释放该属性。 |
| readonly | 属性的值不能被设置。编译器不期望提供 setter 方法，也不会合成一个。（这是默认特性。） |
| readwrite | 属性的值可以被检索和设置。编译器期望你提供 getter 和 setter 方法，或者如果使用了 @synthesize，则会合成这两个方法。 |
| retain | 属性在赋值时应被保留。这只能针对 Objective-C 类型指定。 |
| setter=name | 使用 name 作为 setter 方法的名称，而不是 setPropertyName，后者是合成访问器方法的默认名称。 |

你只能指定 assign、copy 或 retain 中的一个特性。如果不使用垃圾回收，则应显式使用其中一个特性；否则将收到编译器的警告。如果使用垃圾回收且未指定这三个特性之一，则将使用默认特性 assign。在这种情况下，只有当类符合 NSCopying 协议时，编译器才会发出警告（在这种情况下，你可能希望复制而不是赋值该属性）。

如果使用 copy 特性，合成的 setter 方法将使用对象的 copy 方法。这会产生一个不可变副本。如果你需要可变副本，则必须提供自己的 setter 方法。

## 方法声明

### 一般格式：

```
-(type) name1 : (type1) param1 name2 : (type2) param2, ...;
```

声明了方法 name1:，它返回类型为 type 的值，并带有形式参数 param1、param2、...、paramN。param1 被声明为类型 type1，param2 被声明为类型 type2，依此类推。

name1 之后的任何参数（即 name2...）都可以省略，在这种情况下，冒号仍然用作占位符并成为方法名称的一部分（请参见以下示例）。

如果首字符是 +，则声明类方法；如果是 -，则声明实例方法。

如果声明的方法是从父类继承的，则新定义会覆盖父类的定义。在这种情况下，仍然可以通过向 super 发送消息来访问父类中的方法。

当向类对象发送相应消息时调用类方法，而当向类的实例发送相应消息时调用实例方法。类方法和实例方法可以具有相同的名称。

相同的方法名称也可以由不同的类使用。不同类的对象能够响应同名方法的能力称为多态性。

如果方法不返回值，则 type 为 void。如果函数返回 id 值，则可以省略 type，尽管将 id 指定为返回类型是更好的编程实践。

如果 ... 用作列表中的最后一个（或唯一）参数，则该方法接受可变数量的参数，如下所示：

```
-(void) print: (NSString *) format, ...
{
    ...
}
```

作为类声明的示例，以下接口声明部分声明了一个名为 Fraction、父类为 NSObject 的类：

```
@interface Fraction: NSObject
{
    int numerator, denominator;
}
+(Fraction *) newFract;
-(void) setInt: (int) n andDenominator: (int) d;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
-(int) numerator;
-(int) denominator;
@end
```

Fraction 类有两个名为 numerator 和 denominator 的整数实例变量。它还有一个名为 newFract 的类方法，返回一个 Fraction 对象。它有两个名为 setTo: 和 setNumerator:andDenominator: 的实例方法，每个方法都接受两个参数且不返回值。它还拥有两个名为 numerator 和 denominator 的实例方法，不接受参数并返回一个 int。

## 实现部分

### 一般格式：

```
@implementation className;
methodDefinition
methodDefinition
...
@end
```

定义名为 className 的类。父类和实例变量通常不会在实现部分中重新声明（尽管可以），因为它们已在接口部分中先前声明。

除非正在实现类别的方法（请参阅“类别定义”部分），否则接口部分中声明的所有方法都必须在实现部分中定义。如果接口部分中列出了一个或多个协议，则必须定义所有协议的方法——要么通过继承隐式定义，要么通过在实现部分中显式定义。

每个 methodDefinition 包含调用方法时将执行的代码。

## 方法定义

### 一般格式：

```
mtype (returnType) name1 : (type1) param1 : name2 : (type2) param2, ... {
    variableDeclarations
    programStatement
    programStatement
    ...
    return expression;
}
```

定义了方法 name1:name2: ...，它返回类型为 returnType 的值，并带有形式参数 param1、param2、... paramN。param1 被声明为类型 type1，param2 被声明为类型 type2，依此类推。如果 mtype 是 +，则定义类方法；如果 mtype 是 -，则定义实例方法。此方法声明必须与接口部分或先前定义的协议定义中的相应方法声明一致。





## 附录 B Objective-C 2.0 语言摘要

实例方法可以直接通过名称引用类的实例变量以及它继承的任何变量。如果正在定义类方法，则不能引用任何实例变量。

标识符 self 可以在方法内部用于引用调用该方法的对象——即消息的接收者。

标识符 super 可以在方法内部用于引用调用该方法的对象的父类。

如果 returnType 不是 void，则方法定义中必须出现一个或多个带有 returnType 类型表达式的 return 语句。如果 returnType 是 void，则使用 return 语句是可选的，如果使用，则不能包含要返回的值。

作为方法定义的示例，以下按照其声明定义了一个 setNumerator:andDenominator: 方法（请参阅“方法声明”部分）：

```
-(void) setNumerator: (int) n andDenominator: (int) d
{
    numerator = n;
    denominator = d;
}
```

该方法将其两个实例变量设置为提供的参数，并且不执行 return（尽管可以），因为该方法声明不返回任何值。

一维数组参数的声明不必指定数组中的元素数量。对于多维数组，除了第一个维度外，每个维度的大小都必须指定。

局部变量可以在方法内部声明，通常在方法定义的开头声明。自动局部变量在方法调用时分配，在方法退出时释放。

有关 return 语句的讨论，请参阅“return 语句”部分。

### 合成访问器方法

一般格式：

```
@synthesize property_1, property_2, ...
```

这指定应为列出的属性 property_1、property_2、... 合成方法。

列表中可以使用 property_instance_var 表示法来指定属性将与实例变量 instance_var 关联。合成的方法将基于通过先前的 @property 指令为属性声明的属性具有特性。

### 类别定义

一般格式：

```
@interface ClassName (categoryName) <protocol,...>
methodDeclaration
methodDeclaration
...
@end
```

这为由 className 指定的类定义了带有关联列出方法的 categoryName 类别。如果列出了一个或多个协议，则类别采用列出的协议。

编译器必须通过类的先前 @interface 部分声明了解 className。

你可以在任意数量的不同源文件中定义任意数量的类别。列出的方法将成为类的一部分，并由子类继承。

类别由 className/categoryName 对唯一定义。例如，在给定程序中，只能有一个 NSString (Private) 类别。但是，单个类别名称可以重复使用。因此，给定程序可以包含一个 NSString (Private) 类别和一个 NSString (Private) 类别，两个类别彼此不同。

你不需要实现你不打算使用的类别中定义的方法。

类别只能通过添加方法来扩展类的定义，或者可以覆盖类中的现有方法。它不能为类定义任何新的实例变量。

如果多个类别为同一类声明了同名方法，则不定义调用时将执行哪个方法。

例如，以下为 Complex 类定义了一个名为 ComplexOps 的类别，包含四个实例方法：

```
#import "Complex.h"
@interface Complex (ComplexOps)
-(Complex *) abs;
-(Complex *) exp;
-(Complex *) log;
-(Complex *) sqrt;
@end
```

大概，相应的实现部分会在某个地方出现，实现其中一个或多个方法：

```
#import "ComplexOps.h"
@implementation Complex (ComplexOps)
-(Complex *) abs
{
...
}
- (Complex *) exp
{
    ...
}
- (Complex *) log
{
    ...
}
- (Complex *) sqrt
{
    ...
}
@end
```

定义供其他子类实现的方法的类别称为非正式协议或抽象类别。与正式协议不同，编译器不会对遵守非正式协议进行任何检查。在运行时，对象可能会或可能不会按单个方法的基础测试对非正式协议的遵守情况。例如，一个方法在运行时可能是必需的，而同一协议中的另一个方法可能不是。

### 协议定义

### 一般格式：

```
@protocol protocolName <protocol, ...>
    methodDeclarations
optional
    methodDeclarations
required
    methodDeclarations
...
@end
```

名为 protocolName 的协议带有关联方法被定义。如果列出了其他协议，protocolName 也采用列出的协议。此定义称为正式协议定义。

如果类定义或继承了协议中声明的所有必需方法以及任何其他列出协议的所有方法，则该类符合 protocolName 协议。编译器会检查符合性，如果类不符合声明的正式协议，则会生成警告。对象可能会或可能不会在运行时测试对正式协议的符合性。

@optional 指令可以位于实现可选的方法列表之前。随后可以使用 @required 指令来恢复必须为符合协议而实现的必需方法列表。

协议通常与任何特定类无关，而是提供了一种在类之间定义共享的公共接口的方法。

### 特殊类型修饰符

协议中声明的方法参数和返回类型可以使用表 B.8 中列出的类型限定符。这些限定符用于分布式对象应用程序。

### 表 B.8 特殊协议类型限定符

| Qualifier | Meaning |
| :--- | :--- |
| in | 参数引用的对象其值将由发送方更改并（即复制）发送回接收方。 |
| out | 参数引用的对象其值将由接收方更改并发送回发送方。 |
| inout | 参数引用的对象其值将由发送方和接收方设置并来回发送；这是默认值。 |
| oneway | 它用于返回类型声明；通常（one way void）用于指定调用此方法的方不必等待返回值——即，该方法可以异步执行。 |
| bycopy | 参数或返回值将被复制。 |
| byref | 参数或返回值按引用传递而不复制。 |

### 对象声明

一般格式：

```
className * var1, * var2, ... ,
```

这将 var1、var2、... 定义为 className 类的对象。请注意，这声明了指针变量，并不为每个对象中包含的实际数据保留空间。声明

```
Fraction *myFract;
```

将 myFract 定义为 Fraction 对象，或者从技术上讲，作为指向它的指针。要为 Fraction 的数据结构分配实际空间，通常会在类上调用 alloc 或 new 方法，例如：

```
myFract = [Fraction alloc];
```

这会为 Fraction 对象及其指针保留足够的空间，并将其分配给 myFract。变量 myFract 通常被称为对象或 Fraction 类的实例。由于根对象中定义了 alloc 方法，新分配的对象的所有实例变量都设置为 0。但是，这并不意味着对象已被正确初始化，在使用对象之前应在对象上调用初始化方法（如 init）。

由于 myFract 变量已被明确声明为 Fraction 类的对象，因此该变量被认为是静态类型的。编译器可以通过查阅类定义来检查静态类型变量的使用是否一致，以正确使用方法及其参数和返回类型。

### id 对象声明

一般格式：

```
id <protocol,...> var1, var2, ... ,
```

这将 var1、var2、... 声明为符合尖括号中列出的协议的不确定类的对象。协议列表是可选的。

任何类的对象都可以赋值给 id 变量，反之亦然。如果列出了一个或多个协议，编译器会检查在任何声明的变量上使用的列出协议中的方法是否以一致的方式使用——即，与正式协议中声明的方法的参数和返回类型一致。

例如，在语句中

```
id <MathOps> number;
```

```
...
```

```
result = [number add: number2];
```

编译器检查 MathOps 协议是否定义 add: 方法。如果是，它会进一步检查该方法的参数和返回类型是否一致。





## 消息表达式

### 格式 1：

```
[receiver name: arg1 name2: arg2, name3: arg3 ... ]
```

由 receiver 指定的类中的方法 name:name:name3 ... 被调用，值 arg1、arg2、... 作为参数传递。这称为消息表达式。

该表达式的值是方法返回的值，或者如果方法被声明为不返回值，则为 void。该表达式的类型是所调用方法声明的类型。

### 格式 2：

```
[receiver name];
```

如果方法不带参数，则使用此格式调用由 receiver 指定的类中的方法 name。

如果 receiver 是 id 类型，编译器会在已声明的类中查找指定方法的定义或继承定义。如果未找到此类定义，编译器会发出警告，指出 receiver 可能无法响应指定的消息。它还假设该方法返回 id 类型的值，并将任何 float 参数转换为 double 类型，对任何整数参数执行整型提升，如前面“基本数据类型转换”一节中所述。其他方法参数在不进行转换的情况下传递。

如果 receiver 是类对象（可以通过简单指定类名来创建），则调用指定的类方法。否则，receiver 是类的实例，并调用相应的实例方法。

如果 receiver 是静态类型的变量或表达式，编译器会在类定义中查找方法（或任何继承的方法），并尽可能将任何参数转换为与方法预期参数匹配。因此，如果方法期望浮点值但传递了整数，则在调用方法时会自动转换该参数。

如果 receiver 是空对象指针——即 nil——则可以向其发送消息。如果与消息关联的方法返回对象，则消息表达式的值为 nil。如果该方法不返回对象，则表达式的值未定义。

如果同一方法在多个类中定义（无论是通过显式定义还是继承），编译器会检查各类之间参数和返回类型的一致性。

## 附录 B Objective-C 2.0 语言摘要

传递给方法的所有参数均按值传递；因此，它们的值不能被方法更改。如果将指针传递给方法，则方法可以更改指针引用的值，但仍无法更改指针本身的值。

### 格式 3：

```
receiver.property
```

这会为 receiver 调用 getter 方法（默认为 property）；除非此表达式用作左值（参见格式 4）。getter 方法名称可以通过 property 指令更改，在这种情况下，将调用该方法。

如果使用默认的 getter 方法名称，则上述表达式等效于以下内容：

```
[receiver property]
```

### 格式 4：

```
receiver.property = expression
```

这会调用与属性 property 关联的 setter 方法，并将 expression 的值作为其参数传递。默认情况下，将调用 setter 方法 setProperty:，除非使用先前的 property 指令为属性分配了其他 setter 方法名称。

如果使用默认的 setter 属性名称，则上述表达式等效于编写以下内容：

```
[receiver setProperty: expression]
```

## 语句

程序语句是任何有效的表达式（通常是赋值或函数调用），后面紧跟一个分号，或者是下文描述的特殊语句之一。标签可选择地位于任何语句之前，由标识符后紧跟冒号组成（参见 goto 语句）。

## 复合语句

位于一对花括号内的程序语句统称为复合语句或块，可以出现在允许单个语句的程序中的任何位置。块可以有自己的变量声明集，这些声明会覆盖块外定义的同名变量。此类局部变量的作用域是定义它们的块。

## break 语句

### 一般格式：

```
break;
```

在 for、while、do 或 switch 语句内部执行 break 语句会导致该语句的执行立即终止。执行继续执行紧随循环或 switch 之后的语句。

## continue 语句

### 一般格式：

```
continue;
```

在循环内部执行 continue 语句会导致循环中 continue 之后的任何语句被跳过。否则，循环的执行照常继续。

## do 语句

### 一般格式：

```
do
    programStatement
while ( expression );
```

只要 expression 的求值结果为非零，就会执行 programStatement。请注意，因为 expression 在每次执行 programStatement 之后求值，所以保证 programStatement 至少执行一次。

## for 语句

### 格式 1：

```
for ( expression_1, expression_2, expression_3 )
    programStatement
```

expression_1 在循环开始执行时只求值一次。接下来，求值 expression_2。如果其值为非零，则执行 programStatement，然后求值 expression_3。只要 expression_2 的值为非零，执行 programStatement 和随后的 expression_3 求值就会继续。因为 expression_2 在每次执行 programStatement 之前求值，所以如果在首次进入循环时 expression_2 的值为 0，programStatement 可能永远不会被执行。

可以在 expression_1 中声明 for 循环局部变量。此类变量的作用域是 for 循环的作用域。例如

```
for ( int i = 0; i < 100; ++i)
    ...
```

声明整数变量 i，并在循环开始时将其初始值设置为 0。该变量可以被循环内的任何语句访问，但在循环终止后无法访问。

### 格式 2：

```
for ( var in expression )
programStatement
```

for 循环的这种变体设置了快速枚举。var 是一个变量，其类型也可以声明，使其作用域局限于 for 循环。expression 是一个产生符合 NSFastEnumeration 协议的结果的表达式。通常，expression 是一个集合，例如数组或字典。

每次遍历 for 循环时，expression 初始求值产生的下一个对象会被赋给 var，并执行循环体（由 programStatement 表示）。当 expression 中的所有对象都已枚举时，执行终止。

请注意，for 循环不能更改集合的内容。如果更改，将引发异常。

数组按顺序枚举其每个元素。枚举字典对象会导致每个键被枚举，顺序不固定。枚举集合会导致集合的每个成员被枚举，顺序不固定。

## goto 语句

### 一般格式：

```
goto identifier;
```

执行 goto 会导致控制直接发送到标记为 identifier 的语句。标记的语句必须位于与 goto 相同的函数或方法中。

## if 语句

### 格式 1：

```
if ( expression )
programStatement
```

如果求值 expression 的结果为非零，则执行 programStatement；否则，将其跳过。

### 格式 2：

```
if ( expression )
programStatement_1
else
programStatement_2
```

如果 expression 的值为非零，则执行 programStatement_1；否则，执行 programStatement_2。如果 programStatement_2 是另一个 if 语句，则会形成 if-else if 链，如下所示：

```
if ( expression_1 )
```



```
programStatement_1
else if ( expression_2 )
  programStatement_2
else
  ...
  programStatement_n
```

else 子句始终与最后一个不包含 else 的 if 语句关联。如有必要，可以使用大括号更改此关联。

## 空语句

通用格式：

```
;
```

执行空语句没有任何效果，主要用于满足 for、do 或 while 循环中对程序语句的要求。以下语句将 from 指向的字符串复制到 to 指向的位置：

```
while ( *to++ = *from++ )
  ;
```

在此语句中，空语句用于满足 while 循环表达式后必须出现程序语句的要求。

## return 语句

格式 1：

```
return;
```

执行 return 语句会导致程序执行立即返回到调用函数或方法。此格式仅可用于从不返回值的函数或方法中返回。

如果执行到达函数或方法的末尾且未遇到 return 语句，则会像执行了这种形式的 return 语句一样返回。因此，在这种情况下，不返回任何值。

格式 2：

```
return expression;
```

expression 的值将返回到调用函数或方法。如果 expression 的类型与函数或方法声明中声明的返回类型不一致，则其值会在返回前自动转换为声明的类型。

## switch 语句

通用格式：

```
switch ( expression )
{
    case constant_1:
        programStatement
        programStatement
        ...
        break;
    case constant_2:
        programStatement
        programStatement
        break;
    ...
    case constant_n:
        programStatement
        programStatement
        ...
        break;
    default:
        programStatement
        programStatement
        break;
}
```

对 expression 求值并将其与常量表达式值 constant_1、constant_2、...、constant_n 进行比较。如果 expression 的值与其中某个 case 值匹配，则立即执行其后的程序语句。如果没有 case 值与 expression 的值匹配，则执行 default 情况（如果包含）。如果未包含 default 情况，则 switch 中不执行任何语句。expression 求值的结果必须是整型，且两个 case 不能具有相同的值。省略特定 case 中的 break 语句会导致执行继续进入下一个 case。

## while 语句

通用格式：

```
while ( expression )
    programStatement
```

只要 expression 的值非零，就会执行 programStatement。因为 expression 在每次执行 programStatement 之前都会被求值，所以 programStatement 可能永远不会被执行。

## 异常处理

可以通过将可能生成异常的语句包含在 @try 块中来在运行时处理异常，其通用格式如下：

```
@try
    programStatement 1
@catch (exception)
    programStatement 2
@catch (exception)
    ...
@finally
    programStatement n
```

如果 programStatement 1 抛出异常，则会按顺序测试随后的 @catch 块，以查看相应的异常是否与抛出的异常匹配。如果匹配，则执行相应的 programStatement。无论是否抛出并捕获异常，如果提供了 @finally 块，则会执行该块。

## 预处理器

预处理器在编译器本身看到代码之前分析源文件。预处理器的工作如下：

- 1. 它将三字符序列替换为其等效项（请参阅“复合语句”部分）。
- 2. 它将以反斜杠字符 (\) 结尾的任何行合并为一行。
- 3. 它将程序分成一系列标记。
- 4. 它删除注释，并用一个空格替换它们。
- 5. 它处理预处理器指令（请参阅“预处理器指令”部分）并展开宏。

### 三字符序列

为处理非 ASCII 字符集，程序（以及字符串）中出现的以下三字符序列（称为*三字符*）将被识别并特殊处理：

| 三字符 | 含义 |
| :--- | :--- |
| ??= | # |
| ??( | [ |
| ??) | ] |
| ??< | { |
| ??> | } |
| ??/ | \\ |
| ??' | ^ |
| ??! | \| |
| ??- | ~ |

## 预处理器指令

所有预处理器指令都以字符 # 开头，该字符必须是行上的第一个非空白字符。# 后面可以选择跟一个或多个空格或制表符。

### #define 指令

格式 1：

```
#define name text
```

这会向预处理器定义标识符 name，并将其与 name 后第一个空格之后到行尾的所有文本关联起来。程序中后续使用 name 会导致 text 直接替换到程序中的该点。

格式 2：

```
#define name(param_1, param_2, ..., param_n) text
```

宏名称被定义为接受由 param_1、param_2、...、param_n 指定的参数，每个参数都是一个标识符。程序中后续使用 name 并附带参数列表会导致 text 直接替换到程序中的该点，宏调用的参数将替换 text 中所有对应参数的出现。

如果宏接受可变数量的参数，则在参数列表末尾使用三个点。列表中剩余的参数在宏定义中由特殊标识符 __VA_ARGS__ 统一引用。例如，以下定义了一个名为 myPrintf 的宏，用于接受可变数量的参数：

```
#define myPrintf (...) printf ("DEBUG: " __VA_ARGS__);
```

合法的宏用法包括：

```
myPrintf ("Hello world!\n");
```

以及：

```
myPrintf ("i = %d, j = %f\n", i, j);
```

如果定义需要多行，则每个要继续的行必须以反斜杠字符结尾。定义名称后，可以在文件中的任何位置使用它。

在带参数的 #define 指令中，# 运算符被允许使用，后跟宏的参数名称。预处理器在调用宏时会在传递给宏的实际值周围加上双引号。也就是说，它将其转换为字符串。例如，定义

```
#define printfln(x) printf ( "# x = %d\n", x)
```

与调用

```
printfln (count);
```

由预处理器展开为

```
printf ("count = %i\n", count);
```

或等效地

```
printf ("count = %i\n", count);
```

预处理器在执行此字符串化操作时，会在任何 " 或 \ 字符前加上 \ 字符。因此，使用定义

```
#define str(x) # x
```

调用

```
str (The string "\t" contains a tab)
```

展开为以下内容：

```
"The string "\\t" contains a tab"
```

在带参数的 #define 指令中，## 运算符也被允许使用。它前面（或后面）跟着宏的参数名称。预处理器获取调用宏时传递的值，并从宏的参数及其后面（或前面）的标记创建一个单一标记。例如，宏定义

```
#define printx(n) printf ('%i\n', x ## n);
```

与调用

```
printx(10)
```

生成

```
printf ("x10 = %i\n", x10);
```

在替换和连接字符串后。# 和 ## 运算符周围不需要空格。

### #error 指令

通用格式：

```
#error text
...
```

指定的文本由预处理器写为错误消息。

### #if 指令

格式 1：

```
#if constant_expression
...
#endif
```

对 constant_expression 的值求值。如果结果非零，则处理直到 #endif 指令之前的所有程序行；否则，它们会被自动跳过，不会被预处理器或编译器处理。

格式 2：

```
#if constant_expression_1
#elif constant_expression_2
#elif constant_expression_n
...
#else
...
#endif
```

如果 constant_expression_1 非零，则处理直到 #elif 之前的所有程序行，并跳过直到 #endif 之前的其余行。否则，如果 constant_expression_2 非零，则处理直到下一个 #elif 之前的所有程序行，并跳过直到 #endif 之前的其余行。如果没有任何常量表达式求值为非零，则处理 #else 之后的行（如果包含）。

特殊运算符 defined 可用作常量表达式的一部分，因此

```
#if defined (DEBUG)
```

#endif

导致 #if 和 #endif 之间的代码被处理，前提是标识符 DEBUG 之前已被定义（另请参见下一节中的 #ifdef）。标识符周围的括号不是必需的，因此
#if defined DEBUG
同样有效。

### #ifdef 指令

### 一般格式：

```
#ifdef identifier
...
#endif
```

如果标识符的值之前已被定义（无论是通过 #define 还是在编译程序时使用 -D 命令行选项），则直到 #endif 之前的所有程序行都会被处理；否则，它们会被跳过。与 #if 指令一样，#elif 和 #else 指令可以与 #ifdef 指令一起使用。

### #ifndef 指令

### 一般格式：

```
#ifndef identifier
...
#endif
```

如果标识符的值之前未被定义，则直到 #endif 之前的所有程序行都会被处理；否则，它们会被跳过。与 #if 指令一样，#elif 和 #else 指令可以与 #ifndef 指令一起使用。

### #import 指令⁴

### 格式 1：

```
#import "fileName"
```

如果 fileName 指定的文件之前已在程序中包含，则跳过此语句。否则，预处理器首先在实现定义的目录或目录中搜索文件 fileName。通常首先搜索包含源文件的同一目录，如果在那里未找到该文件，则搜索一系列实现定义的标准位置。找到后，文件的内容会在 #import 指令出现的精确位置包含到程序中。包含文件中包含的预处理指令会被分析；因此，包含的文件本身可以包含其他 #import 或 #include 指令。

## 566 附录 B Objective-C 2.0 语言摘要

### 格式 2：

```
#import <fileName>
```

如果文件之前未被包含，预处理器仅在标准位置中搜索指定文件。具体来说，当前源目录会从搜索中省略。文件找到后采取的操作与之前描述的否则相同。

在任一格式中，都可以提供之前定义的名称并进行展开。因此，以下序列有效：

```
#define ROOTOBJECT <NSObject.h>
...
#import ROOTOBJECT
```

### #include 指令

其行为与 #import 相同，只是不会检查指定头文件是否之前已被包含。

### #line 指令

### 一般格式：

```
#line constant "fileName"
```

此指令导致编译器将程序中的后续行视为源文件名为 fileName，并且所有后续行的行号从 constant 开始。如果未指定 fileName，则使用上一个 #line 指令指定的文件名，或源文件的名称（如果之前未指定文件名）。

#line 指令主要用于控制编译器发出错误消息时显示的文件名和行号。

### #pragma 指令

### 一般格式：

```
#pragma text
```

这会导致预处理器执行某些实现定义的操作。例如，在 pragma

```
#pragma loop_opt(on)
```

下，会在特定编译器上执行特殊循环优化。如果遇到不认识 loop_opt pragma 的编译器，则会忽略它。

### #undef 指令

一般格式：

```
#undef identifier
```

指定的 *identifier* 对预处理器而言变为未定义。随后的 `#ifdef` 或 `#ifndef` 指令的行为就好像该标识符从未被定义过一样。

### # 指令

这是一个空指令，预处理器会忽略它。

### 预定义标识符

以下标识符由预处理器定义：

| 标识符 | 含义 |
| :--- | :--- |
| `__LINE__` | 正在编译的当前行号 |
| `__FILE__` | 正在编译的当前源文件名 |
| `__DATE__` | 编译文件的日期，格式为 "mmm dd yyyy" |
| `__TIME__` | 编译文件的时间，格式为 "hh:mm:ss" |
| `__STDC__` | 如果编译器符合 ANSI 标准则定义为 1，否则定义为 0 |
| `__STDC_HOSTED__` | 如果实现是托管的则定义为 1，否则定义为 0 |
| `__STDC_VERSION__` | 定义为 199901L |

## 附录 C

### 地址簿源代码

出于参考目的，以下是您在第二部分“基础框架”中使用过的地址簿示例的完整接口和实现文件。这包括 AddressCard 和 AddressBook 类的定义。您应该在系统上实现这些类；然后扩展类定义，使其更加实用和强大。这是学习该语言、熟悉构建程序、使用类和对象以及使用基础框架的绝佳方式。

### AddressCard 接口文件

```
#import <Foundation/Foundation.h>

@interface AddressCard : NSObject <NSCopying, NSCoding> {
    NSString    *name;
    NSString    *email;
}

@property (nonatomic, copy) NSString *name, *email;

-(void) setName: (NSString *) theName andEmail: (NSString *) theEmail;
-(void) retainName: (NSString *) theName andEmail: (NSString *) theEmail;
-(NSComparisonResult) compareNames: (id) element;

-(void) print;

@end
```

### AddressBook 接口文件

```
#import <Foundation/Foundation.h>
#import "AddressCard.h"

@interface AddressBook : NSObject <NSCopying, NSCoding>
{
    NSString        *bookName;
    NSMutableArray  *book;
}

@property (nonatomic, copy) NSString *bookName;
@property (nonatomic, copy) NSMutableArray *book;

-(id) initWithName: (NSString *) name;
-(void) sort;
-(void) addCard: (AddressCard *) theCard;
-(void) removeCard: (AddressCard *) theCard;
-(int) entries;
-(void) list;
-(AddressCard *) lookup: (NSString *) theName;

-(void) dealloc;

@end
```

### AddressCard 实现文件

```
#import "AddressCard.h"

@implementation AddressCard

@synthesize name, email;

-(void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    [self setName: theName];
    [self setEmail: theEmail];
}

// Compare the two names from the specified address cards
-(NSComparisonResult) compareNames: (id) element
{
    return [name compare: [element name]];
}

-(void) print
{
    NSLog (@"========================================");
    NSLog (@"|  %-10s  |", [name UTF8String]);
    NSLog (@"|  %-10s  |", [email UTF8String]);
    NSLog (@"|  %-10s  |", [name UTF8String]);
    NSLog (@"|  %-10s  |", [email UTF8String]);
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|   0       0   |");
    NSLog (@"========================================");
}

-(AddressCard *) copyWithZone: (NSZone *) zone
{
    AddressCard *newCard = [[AddressCard allocWithZone: zone] init];

    [newCard retainName: name andEmail: email];

    return newCard;
}

-(void) retainName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = [theName retain];
    email = [theEmail retain];
}

-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}

-(id) initWithCoder: (NSCoder *) decoder
{
    name = [[decoder decodeObjectForKey: @"AddressCardName"] retain];
    email = [[decoder decodeObjectForKey: @"AddressCardEmail"] retain];

    return self;
}

-(void) dealloc
{
    [name release];
    [email release];
    [super dealloc];
}
@end
```

## 572 附录 C 地址簿源代码

### AddressBook 实现文件

```
#import "AddressBook.h"

@implementation AddressBook

@synthesize book, bookName;

// set up the AddressBook's name and an empty book
-(id) initWithName: (NSString *) name {
    self = [super init];
    if (self) {
        bookName = [[NSString alloc] initWithString: name];
        book = [[NSMutableArray alloc] init];
    }

    return self;
}

-(void) sort
{
    [book sortUsingSelector: @selector(compareNames:)];
}

-(void) addCard: (AddressCard *) theCard
{
    [book addObject: theCard];
}

-(void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}

-(int) entries
{
    return [book count];
}
```





```
}
-(void) list
{
    NSLog (@"=========== Contents of: %@ ===========", bookName);
    for ( AddressCard *theCard in book )
        NSLog (@"%*20s %-32@", [theCard.name UTF8String],
               [theCard.email UTF8String]);
    NSLog (@"=========================================");
}
// lookup address card by name – assumes an exact match
-(AddressCard *) lookup: (NSString *) theName
{
    for ( AddressCard *nextCard in book )
        if ( [nextCard.name caseInsensitiveCompare: theName] == NSOrderedSame )
            return nextCard;
    return nil;
}
-(void) dealloc
{
    [bookName release];
    [book release];
    [super dealloc];
}
-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject:bookName forKey: @"AddressBookBookName"];
    [encoder encodeObject:book forKey: @"AddressBookBook"];
}
-(id) initWithCoder: (NSCoder *) decoder
{
    bookName = [[decoder decodeObjectForKey: @"AddressBookBookName"] retain];
    book = [[decoder decodeObjectForKey: @"AddressBookBook"] retain];
    return self;
}
```

## 574 附录 C 地址簿源代码

```
// Method for NSCopying protocol

-(id) copyWithZone: (NSZone *) zone
{
    AddressBook *newBook = [[self class] allocWithZone: zone];

    [newBook initWithName: bookName];
    [newBook setBook: book];
    return newBook;
}
@end
```

## 附录 D 资源

本附录包含一份精选资源列表，您可以参考这些资源获取更多信息。部分信息可能位于您的系统中，或在网站上，或以书籍形式提供。我们为 C 语言、Objective-C、Cocoa 以及 iPhone/iTouch 编程整理了资源。此列表为您提供了一个良好的起点，帮助您查找所需内容。

### 习题答案、勘误表等

您可以访问出版社网站 www.informit.com/register 以获取本书的习题答案和勘误表。

### Objective-C 语言

以下是您可以参考的关于 Objective-C 语言的更多信息资源列表。

#### 书籍

- Objective-C 2.0 编程语言—Apple Computer, Inc., 2008—这是目前可用的关于 Objective-C 语言的最佳参考资料，也是您在读完本书后可以阅读的好书。您可以通过 Xcode 的帮助->文档窗口或直接在 Apple 网站上在线查阅此文本。此文本 PDF 版本的在线链接为：http://developer.apple.com/documentation/Cocoa/Conceptual/ObjectiveC/ObjC.pdf。
- 面向对象编程：一种进化方法，第二版。Brad Cox 和 Andy Novobilski。Addison-Wesley, 1991—这是关于 Objective-C 的基础书籍，由语言设计师 Brad Cox 合著。
- Objective-C 口袋参考—Andrew M. Duncan。O'Reilly Associates Inc., 2003—这是一本关于 Objective-C 语言的简明参考书。

#### 网站

- http://developer.apple.com/documentation/Cocoa/ObjectiveCLanguage.date.html—
  Apple 网站中专门用于 Objective-C 语言的部分。其中包含在线文档、示例代码和技术说明等内容。

### C 编程语言

由于 C 是底层编程语言，您可能希望更深入地学习它。该语言已有 25 多年历史，因此关于该主题的信息资源非常丰富。

#### 书籍

- C 程序设计，第三版。Stephen Kochan。Sams Publishing, 2004—这是我写的第一本书（很久以前），过程中多次修订。这是一本教程，但比第 13 章“底层 C 语言特性”中合并在一起的许多语言特性进行了更详细的介绍。
- C 程序设计语言，第二版。Brian W. Kernighan 和 Dennis M. Ritchie。Prentice Hall, Inc., 1988—这本书一直被视为该语言参考的“圣经”。它是第一本关于 C 的书籍，由创建该语言的 Dennis Ritchie 合著。
- C：参考手册，第五版。Samuel P. Harbison III 和 Guy L. Steele Jr.。Prentice Hall, 2002—另一本面向 C 程序员的优秀参考书。

### Cocoa

如果您认真对待 Mac OS X 下的应用程序开发，则需要学习如何使用 Cocoa 进行编程。市面上有许多关于 Cocoa 的书籍，并且不断有新书出版。您可以在 amazon.com 的搜索窗口中输入“Cocoa”查看搜索结果。以下只是可用书籍中的一部分。

#### 书籍

- Cocoa 基础简介。Apple Computer, Inc., 2007—这是一本涵盖使用 Cocoa 进行应用程序开发的优秀教材。您可以从 Xcode 的文档窗口访问它。您也可以在线访问并从此处获取 PDF 版本：http://developer.apple.com/documentation/Cocoa/Conceptual/CocoaFundamentals/CocoaFundamentals.pdf。
- Mac OS X Cocoa 编程，第三版。Aaron Hillegas，Addison-Wesley, 2008—一本以易读风格编写的 Cocoa 入门好书。
- Cocoa 精要。Michael Beam 和 James Duncan Davidson。O'Reilly & Associates, Inc., 2003—这是一本关于 Cocoa 开发系统中众多不同类和方法的参考资源。
- 使用 Objective-C 学习 Cocoa，第二版。James Duncan Davidson 和 Apple Computer, Inc.。O'Reilly & Associates, Inc., 2002—这是一本关于 Cocoa 编程的入门书籍。

#### 网站

- http://developer.apple.com/cocoa/—Apple 面向 Cocoa 开发者的主要网站，包含文档、示例代码、技术说明和大量信息。
- http://www.cocoadevcentral.com/—这是一个旨在帮助人们学习如何使用 Objective-C 进行 Cocoa 编程的网站。
- http://www.cocoadev.com/—这是一个任何人都可以编辑的开放式网站。这里可以找到大量有用的信息。

### iPhone 和 iTouch 应用程序开发

iPhone 的受欢迎程度必将带来大量与该设备应用程序开发相关的书籍。以下是本书付印时已出版或宣布的部分书籍。

#### 书籍

- iPhone OS 编程指南。Apple Computer, Inc., 2008—这是一本涵盖 iPhone 应用程序开发的优秀教材。您可以从 Xcode 的文档窗口访问它。您也可以在线访问并从此处获取 PDF 版本：http://developer.apple.com/iphone/library/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/iPhoneAppProgrammingGuide.pdf。
- iPhone 开发者食谱：使用 iPhone SDK 构建应用程序。Erica Sadun。Addison-Wesley Professional, 2008—提供编写不同类型 iPhone 应用程序的配方。
- iPhone 开发入门：探索 iPhone SDK。Dave Mark。Apress, 2008—一本关于编写 iPhone 和 iTouch 应用程序的入门教材。
- iPhone 应用程序开发：为 AppStore 构建应用程序。Jonathan Zdziarski, 2009, O'Reilly Media, Inc., 2002—本书付印时尚未出版。

#### 网站

- http://developer.apple.com/iphone/—Apple 面向 iPhone 开发者的主要网站（即 iPhone DevCenter）。在这里您可以找到文档、教程视频、示例代码、技术说明和大量信息。您也可以从此处下载 iPhone SDK。
- http://www.iphonedevcentral.org/—这是一个提供免费教程和交流想法及提问论坛的网站。

