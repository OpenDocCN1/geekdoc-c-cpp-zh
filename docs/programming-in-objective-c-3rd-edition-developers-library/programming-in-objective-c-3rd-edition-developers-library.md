# Objective-C 编程（第3版）（开发者库）






*致 罗伊 和 V，两位我非常怀念的人*

## 关于作者

斯蒂芬·科坎是多本关于 C 语言的畅销书的作者和合著者，包括《C 语言程序设计》（Sams，2004）、《ANSI C 程序设计》（Sams，1994）和《C 语言专题》（Wiley，1991），以及多本 Unix 书籍，包括《探索 Unix 系统》（Sams，1992）和《Unix Shell 编程》（Sams，2003）。他自 1984 年第一台 Macintosh 面世以来一直在 Macintosh 计算机上编程，并作为 Apple Press Library 的一部分编写了《Macintosh C 程序设计》。2003 年，Kochan 编写了《Objective-C 程序设计》（Sams，2003），随后又出版了另一本与 Mac 相关的书籍《AppleScript 入门》（Wiley，2004）。

## 关于技术审阅者

温迪·穆伊是旧金山湾区的一名程序员和软件开发经理。在从史蒂夫·科坎的书第二版学习 Objective-C 后，她在 Bump Technologies 找到了一份工作，在那里她将编程技能用于开发客户端应用程序以及面向 Bump 第三方开发者的 API/SDK。在从事 iOS 开发之前，温迪在硅谷和旧金山的 Sun 以及其他多家科技公司度过了她的成长岁月。她在加州大学伯克利分校攻读数学学士学位期间爱上了编程；不工作时，温迪正在追求跆拳道四段黑带。

迈克尔·特伦特自 1997 年起就开始使用 Objective-C 编程——编程 Mac 的时间更早。他是 Steven Frank 的 www.cocoadev.com 网站的常客撰稿人，众多书籍和杂志文章的技术审阅者，以及 Mac OS X 开源项目的偶尔参与者。目前，他正在使用 Objective-C 和 Apple Computer 的 Cocoa 框架为 Mac OS X 构建专业视频应用程序。Michael 拥有威斯康星比洛伊特学院的计算机科学学士学位和音乐学士学位。他与可爱的妻子安吉拉居住在加利福尼亚州圣克拉拉。

## 我们想听听您的意见！

作为本书的读者，您是我们最重要的批评家和评论员。我们重视您的意见，想知道我们做得好的地方、可以改进的地方、您希望我们出版哪些领域的内容，以及您愿意分享的任何其他宝贵建议。

您可以直接给 Mark 发电子邮件或写信，告诉我们您喜欢或不喜欢本书的哪些方面，以及我们可以做些什么来让我们的书更出色。

请注意，我们无法帮助您解决与本书主题相关的技术问题，并且由于我们收到大量邮件，可能无法回复每一条信息。

来信时，请务必注明本书的书名和作者，以及您的姓名和电话或电子邮件地址。

电子邮件：feedback@developers-library.info
邮件：读者反馈
Addison-Wesley Developer's Library
800 East 96th Street
Indianapolis, IN 46240 USA

## 读者服务

请访问我们的网站并在 www.informit.com/register 注册本书，以便方便地获取本书的任何更新、下载内容或勘误表。

*此页故意留空*

# 简介

丹尼斯·里奇在 AT&T 贝尔实验室于 20 世纪 70 年代初开创了 C 编程语言。然而，这门编程语言直到 20 世纪 70 年代末才开始获得广泛的普及和支持。这是因为，在那之前，C 编译器在贝尔实验室之外并不容易用于商业用途。最初，这种普及程度的增长也部分得益于 UNIX 操作系统同等甚至更快的普及增长，该操作系统几乎完全由 C 语言编写。

布拉德·J·考克斯在 20 世纪 80 年代初设计了 Objective-C 语言。该语言基于一种名为 SmallTalk-80 的语言。Objective-C 在 C 语言之上构建，意味着对 C 语言进行了扩展，以创建一种新的编程语言，使对象能够被创建和操作。

NeXT Software 于 1988 年获得了 Objective-C 语言的许可，并开发了其库以及名为 NEXTSTEP 的开发环境。1992 年，Objective-C 支持被添加到自由软件基金会的 GNU 开发环境中。所有自由软件基金会（FSF）产品的版权均归 FSF 所有。它在 GNU 通用公共许可证下发布。

1994 年，NeXT Computer 和 Sun Microsystems 发布了 NEXTSTEP 系统的标准化规范，称为 OPENSTEP。自由软件基金会对 OPENSTEP 的实现称为 GNUstep。一个包含 Linux 内核和 GNUstep 开发环境的 Linux 版本，名副其实地称为 LinuxSTEP。

1996 年 12 月 20 日，Apple Computer 宣布收购 NeXT Software，NEXTSTEP/OPENSTEP 环境成为 Apple 操作系统下一个主要版本 OS X 的基础。Apple 版本的这个开发环境称为 Cocoa。凭借对 Objective-C 语言的内置支持，以及 Project Builder（或其后继产品 Xcode）和 Interface Builder 等开发工具，Apple 为 Mac OS X 上的应用程序开发创建了一个强大的开发环境。

2007 年，Apple 发布了 Objective-C 语言的更新版本，并将其标记为 Objective-C 2.0。该语言版本构成了本书第二版的基础。





2007 年 iPhone 发布时，开发者们纷纷要求为这款革命性设备开发应用程序。起初，Apple 不欢迎第三方应用程序开发。该公司安抚渴望成为 iPhone 开发者的方式，是允许他们开发基于 Web 的应用程序。基于 Web 的应用程序在 iPhone 内置的 Safari 浏览器中运行，并且要求用户连接到托管该应用程序的网站才能运行它。开发者对基于 Web 的应用程序固有的诸多限制不满意，Apple 随后宣布开发者将能够为 iPhone 开发所谓的 *原生* 应用程序。

原生应用程序是指驻留在 iPhone 上并在 iPhone 操作系统下运行的应用程序，其方式与 iPhone 内置应用程序（例如 Contacts、Stocks 和 Weather）在设备上运行的方式相同。iPhone 的 OS 实际上是 Mac OS X 的一个版本，这意味着例如可以在 MacBook Pro 上开发和调试应用程序。事实上，Apple 很快提供了一个强大的软件开发工具包（SDK），允许快速进行 iPhone 应用程序开发和调试。iPhone 模拟器的可用性使开发者能够直接在其开发系统上调试应用程序，从而无需下载并在实际 iPhone 或 iPod Touch 设备上测试程序。

2010 年 iPad 推出后，Apple 开始概括用于操作系统和 SDK 的术语，这些操作系统和 SDK 现在支持不同物理尺寸和屏幕分辨率的不同设备。iOS SDK 允许你为任何 iOS 设备开发应用程序，撰写本文时，iOS 4 是操作系统的当前版本。

## 你将从本书中学到什么

当我考虑编写一本 Objective-C 教程时，我不得不做出一个根本性的决定。与其他 Objective-C 教材一样，我可以编写我的教材，假设读者已经知道如何编写 C 程序。我也可以从使用丰富的例程库（例如 Foundation 和 UIKit 框架）的角度来教授这门语言。一些教材还采用教授如何使用开发工具的方法，例如 Mac 的 Xcode 和以前称为 Interface Builder 的工具来设计 UI。

采用这种方法时，我遇到了几个问题。首先，在学习 Objective-C 之前先学习整个 C 语言是错误的。C 是一种 *过程式* 语言，包含许多在 Objective-C 编程中不必要的特性，尤其是在初学者级别。事实上，诉诸这些特性中的一些违背了坚持良好面向对象编程方法论的原则。在学习面向对象语言之前先学习过程式语言的所有细节也不是个好主意。这会让程序员走上错误的方向，并为培养良好的面向对象编程风格提供错误的方向和思维方式。仅仅因为 Objective-C 是 C 语言的扩展，并不意味着你必须先学习 C。

因此，我决定既不先教授 C，也不假设读者具备该语言的先验知识。相反，我决定采用非传统的方法，从面向对象编程的角度，将 Objective-C 和底层的 C 语言作为一种单一的集成语言来教授。本书的目的正如其名称所示：教你如何使用 Objective-C 2.0 进行编程。本书不声称详细教授如何使用用于输入和调试程序的开发工具，也不提供关于如何开发交互式图形应用程序的深入说明。你可以在其他地方更详细地学习所有这些材料，在学习如何用 Objective-C 编写程序之后。事实上，当你对如何用 Objective-C 编程有了坚实的基础时，掌握这些材料会容易得多。本书不假设读者有多少（如果有的话）之前的编程经验。事实上，如果你是一名初学者程序员，只要付出一些努力和辛勤工作，你应该能够将 Objective-C 作为你的第一门编程语言来学习。根据我收到的本书之前版本的反馈，其他读者在这方面已经取得了成功。

本书通过示例来教授 Objective-C。在介绍语言的每个新特性时，我通常会提供一个小的完整程序示例来说明该特性。正如一图胜千言一样，一个精心选择的程序示例也同样如此。我们强烈建议你运行每个程序（所有程序均可在线获取），并将你在系统上获得的结果与文中所示的结果进行比较。通过这样做，你不仅会学习这门语言及其语法，还会熟悉编译和运行 Objective-C 程序的过程。

## 本书的组织方式

本书分为三个逻辑部分。第一部分“Objective-C 2.0 语言”教授语言的基础知识。第二部分“Foundation 框架”教授如何使用构成 Foundation 框架的丰富预定义类。第三部分“Cocoa、Cocoa Touch 和 iOS SDK”让你了解 Cocoa 和 Cocoa Touch 框架，然后引导你使用 iOS SDK 开发简单 iOS 应用程序的过程。

框架是一组逻辑上分组在一起的类和例程，以使开发程序更加容易。Objective-C 编程的大部分能力都依赖于可用的广泛框架。

第 2 章“使用 Objective-C 编程”首先教你如何编写第一个 Objective-C 程序。

由于本书不是关于 Cocoa 或 iOS 编程的书籍，因此图形用户界面（GUI）没有被广泛教授，并且直到第三部分才被提及。因此，采用了一种向程序输入数据并产生输出的方法。本书中的大多数示例从键盘获取输入，并在一个窗格中生成输出：如果你从命令行使用 gcc，则是终端窗口；如果你使用 Xcode，则是调试输出窗格。

第 3 章“类、对象和方法”介绍了面向对象编程的基础知识。本章介绍了一些术语，但保持在最低限度。我还介绍了定义类的机制以及向实例或对象发送消息的方式。教师和经验丰富的 Objective-C 程序员会注意到，我使用静态类型来声明对象。我认为这是学生入门的最佳方式，因为编译器可以捕获更多错误，使程序更具自我文档性，并鼓励新程序员在已知数据类型时显式声明它们。因此，id 类型及其强大功能的概念直到第 9 章“多态、动态类型和动态绑定”才得到充分探讨。

第 4 章“数据类型和表达式”描述了基本的 Objective-C 数据类型以及如何在程序中使用它们。

第 5 章“程序循环”介绍了可在程序中使用的三个循环语句：for、while 和 do。

决策制定是任何计算机编程语言的基础。第 6 章“决策制定”详细介绍了 Objective-C 语言的 if 和 switch 语句。

第 7 章“关于类的更多内容”更深入地探讨了使用类和对象的方法。这里讨论了方法、方法的多个参数以及局部变量的详细信息。

第 8 章“继承”介绍了继承的关键概念。此功能使程序开发更加容易，因为你可以利用来自父类的内容。继承和子类的概念使修改和扩展现有类定义变得容易。

第 9 章讨论了 Objective-C 语言的三个基本特征。多态、动态类型和动态绑定是此处涵盖的关键概念。

第 10–13 章总结了对 Objective-C 语言的讨论，涵盖了对象初始化、blocks、协议、类别、预处理器以及一些底层 C 特性（包括函数、数组、结构体和指针）等问题。在首次开发面向对象应用程序时，这些底层特性通常是不必要的（而且通常最好避免使用）。建议你在第一次阅读本文时浏览第 13 章“底层 C 特性”，并且仅在需要了解语言特定功能时才返回阅读。第 13 章还介绍了 C 语言的一个最近添加的特性，称为 blocks。这应该在你学习如何编写函数之后再学习，因为前者的语法源自后者。

第二部分从第 14 章“Foundation 框架简介”开始，该章介绍了 Foundation 框架以及如何使用其海量文档。

第 15–19 章涵盖了 Foundation 框架的重要特性。这些特性包括数字和字符串对象、集合、文件系统、内存管理以及对象的复制和归档过程。

当你完成第二部分的学习时，你将能够使用 Objective-C 开发相当复杂的、与 Foundation 框架协同工作的程序。





第三部分从第20章“Cocoa和Cocoa Touch简介”开始。在这里，你将快速了解为在Mac和iOS设备上开发复杂图形应用程序所需的类所提供的框架。

第21章“编写iOS应用程序”介绍了iOS SDK和UIKit框架。本章展示了编写简单iOS应用程序的逐步方法，随后是一个更复杂的计算器应用程序，它使你能够使用iPhone对分数进行简单的算术计算。

由于面向对象术语涉及大量专业词汇，附录A“术语表”提供了一些常用术语的定义。

附录B“通讯录源代码”给出了本文第一部分中广泛开发和使用的两个类的源代码清单。这些类定义了地址卡和地址簿类。方法使你能够执行简单的操作，例如从地址簿中添加和删除地址、查找某人、列出地址簿的内容等等。

学习如何编写Objective-C程序后，你可以朝几个方向发展。你可能想了解更多关于底层C编程语言的知识——或者你可能想开始编写在Mac OS X上运行的Cocoa程序，或开发更复杂的iOS应用程序。

## Support

如果你访问classroomM.com/objective-c，你会发现一个内容丰富的论坛。在那里你可以获取源代码（注意，你不会在这里找到所有示例的“官方”源代码，因为我坚信学习过程的很大一部分发生在你亲自输入程序示例并学习如何识别和纠正任何错误时），练习答案、勘误表、测验，并向我和其他论坛成员提出问题。该论坛已发展成一个由活跃成员组成的丰富社区，他们乐于帮助其他成员解决问题并回答他们的问题。请去，加入，并参与！

## Acknowledgments

我要感谢几位人士在准备本文第一版时提供的帮助。首先，我想感谢Tony Iannino和Steven Levy审阅手稿。我也感谢Mike Gaines提供他的意见。

我还要感谢我的技术编辑，Jack Purdum（第一版）和Mike Trent。我有幸让Mike审阅了本文的前两版。他提供了我所写过的任何书籍中最彻底的审阅。他不仅指出了弱点，还慷慨地提供了他的建议。由于Mike在第一版中的评论，我改变了教授内存管理的方法，并努力确保本书中的每个程序示例都是“无泄漏”的。Mike还为我的iPhone编程章节提供了宝贵的意见。

来自第一版，Catherine Babin提供了封面照片，并为我提供了许多精美的图片供选择。有朋友提供的封面艺术使本书更加特别。

我非常感激来自Pearson的Mark Taber（所有版本），他容忍了所有延误，并足够友善地围绕我的日程安排工作，并在编写第二版和第三版期间容忍我一贯错过截止日期。来自Pearson，我还要感谢我的开发编辑Michael Thurston、我的复制编辑Krista Hansing，以及我的项目编辑Mandie Frank，她们专业地管理了冲刺终点线的疯狂过程。

我极其感激Michael de Haan和Wendy Mui为第二版进行了出色的、未经请求的校对工作（还要感谢Wendy为第三版所做的工作）。他们对细节的细致关注导致了一份印刷和实质性错误列表，这些错误已在第二次印刷中得到解决。出版社请注意：这两双眼睛是无价的！

最后，我想感谢classroomM.com/objective-c论坛的成员们的所有反馈、支持和善意的话语。

Stephen G. Kochan

February 2011

# Programming in Objective-C

在本章中，我们直接进入主题，向你展示如何编写第一个Objective-C程序。你暂时不会使用对象；那是下一章的主题。我们希望你理解输入程序以及编译和运行程序所涉及的步骤。

首先，让我们选择一个相当简单的例子：一个在屏幕上显示短语"Programming is fun!"的程序。废话不多说，程序2.1展示了一个Objective-C程序来完成这个任务：

## Program 2.1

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

## Compiling and Running Programs

在详细解释这个程序之前，我们需要介绍编译和运行程序所涉及的步骤。你可以使用Xcode同时编译和运行程序，也可以在终端窗口中使用GNU Objective-C编译器。让我们使用这两种方法逐步介绍。然后你可以决定在本书剩余部分中如何处理你的程序。

> **注意**
>
> 你需要访问developer.apple.com并确保你拥有最新版本的Xcode开发工具。在那里你可以免费下载Xcode和iOS SDK。如果你不是注册开发者，你需要先注册。这也可以免费完成。请注意，Xcode也可以从Mac App Store以最低成本获得。

## Using Xcode

Xcode是一个复杂的应用程序，使你能够轻松地输入、编译、调试和执行程序。如果你打算在Mac上进行严肃的应用程序开发，学习如何使用这个强大的工具是值得的。我们只是在这里让你入门。稍后我们将回到Xcode，并带你了解使用它开发图形应用程序所涉及的步骤。

> **注意**
>
> 如前所述，Xcode是一个复杂的工具，Xcode 4的引入增加了更多功能。使用这个工具很容易迷失。如果发生这种情况，请退后一点，尝试阅读Xcode用户指南，可以从Xcode的帮助菜单中访问，以找到方向。

Xcode位于Developer文件夹内名为Applications的子文件夹中。图2.1显示了它的图标。

![](img/5fde706c2403471710635b881cbb8ab4_26_0.png)

图2.1 Xcode图标

启动Xcode。然后你可以从启动屏幕选择“创建新的Xcode项目”。或者，在“文件”菜单下，选择“新建”，然后选择“新建项目...”（参见图2.2）。将出现一个窗口，如图2.3所示。

在左侧窗格中，你会看到一个标记为Mac OS X的部分。选择“应用程序”。在右上角窗格中，选择“命令行工具”，如上一幅图所示。在出现的下一个窗格中，你选择应用程序名称。为产品名称输入prog1，并确保类型选择了Foundation。你的屏幕应该如图2.4所示。

单击“下一步”。出现的下拉菜单允许你指定将包含与项目相关的文件的项目文件夹的名称。在这里，你还可以指定要将该项目文件夹存储在哪里。根据图2.5，我们将把项目存储在桌面上的一个名为prog1的文件夹中。

![](img/5fde706c2403471710635b881cbb8ab4_27_0.png)

图2.2 启动新项目

![](img/5fde706c2403471710635b881cbb8ab4_27_1.png)

图2.3 启动新项目：选择应用程序类型

![](img/5fde706c2403471710635b881cbb8ab4_28_0.png)

图2.4 启动新项目：指定产品名称和类型

![](img/5fde706c2403471710635b881cbb8ab4_28_1.png)

图2.5 选择项目文件夹的位置和名称

单击“保存”按钮以创建新项目。Xcode将打开一个项目窗口，如图2.6所示。请注意，如果你以前使用过Xcode或更改了任何选项，你的窗口可能看起来不同。

现在是时候输入你的第一个程序了。在左侧窗格中选择文件main.m（你可能需要通过单击披露三角形来显示项目名称下的文件）。你的Xcode窗口现在应该如图2.7所示。Objective-C源文件使用.m作为文件名的最后两个字符（称为其扩展名）。表2.1列出了其他常用的文件名扩展名。





![](img/5fde706c2403471710635b881cbb8ab4_29_0.png)

图 2.6 Xcode prog1 项目窗口

![](img/5fde706c2403471710635b881cbb8ab4_29_1.png)

图 2.7 文件 main.m 和编辑窗口

| 扩展名 | 含义 |
|---|---|
| .c | C 语言源文件 |
| .cc, .cpp | C++ 语言源文件 |
| .h | 头文件 |
| .m | Objective-C 源文件 |
| .mm | Objective-C++ 源文件 |
| .pl | Perl 源文件 |
| .o | 目标（已编译）文件 |

返回到 Xcode 项目窗口，右侧窗格显示名为 main.m 的文件的内容，该文件由 Xcode 自动为您创建为模板文件，并包含以下行：

```
//
// main.m
// prog1
//
// Created by Steve Kochan on 1/30/11.
// Copyright 2011 ClassroomM, Inc. All rights reserved.
//
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    // insert code here...
    NSLog (@"Hello World!");
    [pool drain];
    return 0;
}
```

您可以在此窗口中编辑文件。对编辑窗口中显示的程序进行更改，使其与程序 2.1 匹配。以两个斜杠字符（//）开头的行称为注释；我们稍后将详细讨论注释。

### 程序 2.1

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

> **注意**
> 不要担心屏幕上显示的所有颜色。Xcode 使用不同颜色表示值、保留字等。当您开始更多编程时，这将非常有价值，因为它可以指示潜在错误的来源。

现在是时候编译并运行您的第一个程序了——在 Xcode 术语中，这称为 *构建*（和 *运行*）。在此之前，我们需要显示一个窗口窗格，以显示程序的结果（*输出*）。您可以通过选择工具栏中 View 下方的中间图标来最轻松地完成此操作。当您将鼠标悬停在此图标上时，它会显示“隐藏或显示调试区域”。您的窗口现在应如图 2.8 所示。

![](img/5fde706c2403471710635b881cbb8ab4_31_0.png)

图 2.8 已揭示 Xcode 调试区域

现在，如果您按下工具栏左上角的运行按钮，或从产品菜单中选择运行，Xcode 将经历先构建后运行的两步过程。后者仅在程序中未发现错误时发生。

如果您在程序中确实犯了错误，在过程中您会看到带有感叹号的红色停止标志表示的错误——这些被称为 *致命错误*，如果不纠正这些错误，您就无法运行程序。*警告* 由带有感叹号的黄色三角形表示——您仍然可以带着它们运行程序，但通常您应该检查并纠正它们。在删除所有错误后运行程序，右下角窗格将显示程序的输出，并且应类似于图 2.9。不要担心出现的冗长消息。我们感兴趣的输出行是您看到的加粗行。

![](img/5fde706c2403471710635b881cbb8ab4_32_0.png)

图 2.9 Xcode 调试输出

您现在已完成使用 Xcode 编译和运行第一个程序的过程部分（呼！）。以下总结了使用 Xcode 创建新程序所涉及的步骤：

- 1. 启动 Xcode 应用程序。
- 2. 如果是新项目，请选择 文件、新建、新建项目... 或从启动屏幕中选择 创建新的 Xcode 项目。
- 3. 对于应用程序类型，请选择 应用程序、命令行工具，然后单击 下一步。
- 4. 为您的应用程序选择名称，并将其类型设置为 Foundation。单击 下一步。
- 5. 为您的项目文件夹选择名称，并选择存储项目文件的目录。单击 保存。
- 6. 在左侧窗格中，您将看到文件 main.m。突出显示该文件。将您的程序键入最右侧窗格中出现的编辑窗口。
- 7. 在工具栏中，选择 View 下方的中间图标。这将显示调试区域。您将在那里看到输出。
- 8. 通过单击工具栏中的运行按钮或从产品菜单中选择运行来构建和运行您的应用程序。
- 9. 如果遇到任何编译器错误或输出不是您预期的结果，请对程序进行更改并重新运行它。

> **注意**
> Xcode 包含一个名为静态分析器的强大内置工具。它会分析您的代码并可以查找程序逻辑错误。您可以通过从产品菜单中选择 分析 或从工具栏中的运行按钮来使用它。

## 使用终端

有些人可能希望避免学习 Xcode 来开始使用 Objective-C 编程。如果您习惯使用 UNIX shell 和命令行工具，您可能希望使用 终端 应用程序来编辑、编译和运行程序。这里我们将探讨如何进行此操作。

第一步是在 Mac 上启动 终端 应用程序。终端 应用程序位于 应用程序 文件夹中，存放在 实用工具 下。图 2.10 显示了其图标。

![](img/5fde706c2403471710635b881cbb8ab4_33_0.png)

图 2.10 终端程序图标

启动 终端 应用程序。您将看到类似于图 2.11 的窗口。

![](img/5fde706c2403471710635b881cbb8ab4_33_1.png)

图 2.11 终端窗口

在每一行的 $（或 %，具体取决于您的终端应用程序配置）之后键入命令。如果您熟悉使用 UNIX，您会发现这很简单。

首先，您需要将程序 2.1 中的行输入到文件中。您可以先创建一个目录来存储程序示例。然后必须运行文本编辑器，例如 vi 或 emacs，来输入您的程序：

```
sh-2.05a$ mkdir Progs      Create a directory to store programs in
sh-2.05a$ cd Progs         Change to the new directory
sh-2.05a$ vi main.m        Start up a text editor to enter program
..
```

> **注意**
> 在前面的示例以及本文其余部分中，您作为用户输入的命令以粗体表示。

对于 Objective-C 文件，您可以选择任何名称；只需确保最后两个字符是 .m。这向编译器指示您有一个 Objective-C 程序。

将程序输入文件后（这里我们不显示输入和保存文本的编辑命令），您可以使用名为 gcc 的 GNU Objective-C 编译器来编译和链接程序。这是 gcc 命令的一般格式：

```
gcc -framework Foundation files -o progname
```

此选项表示使用有关 Foundation 框架的信息：

```
-framework Foundation
```

只需记住在命令行中使用此选项，files 是要编译的文件列表。在我们的示例中，我们只有一个这样的文件，并将其命名为 main.m。progname 是如果程序没有任何错误编译，将包含可执行文件的文件名。

我们将程序命名为 prog1；那么，以下是编译您的第一个 Objective-C 程序的命令行：

```
$ gcc -framework Foundation main.m -o prog1    Compile main.m & call it prog1
$
```

命令提示符返回且没有任何消息，意味着程序中未发现错误。现在您可以随后在命令提示符下键入名称 prog1 来执行程序：

```
$ prog1        Execute prog1
sh: prog1: command not found
$
```

除非您以前使用过 终端，否则您可能会得到这个结果。UNIX shell（运行您的程序的应用程序）不知道 prog1 位于何处（我们在这里不深入讨论所有细节），因此您有两个选择：一种是在程序名称前加上字符 ./，以便 shell 知道在当前目录中查找要执行的程序。另一种是将目录添加到



将存储你程序的目录（或者简单说就是当前目录）添加到 shell 的 PATH 变量中。这里我们采用第一种方法：

```
$ ./prog1    Execute prog1
2008-06-09 18:48:44.210 prog1[7985:10b] Programming is fun!
$
```

你应该注意，从终端编写和调试 Objective-C 程序是一种可行的方法。然而，这不是一个好的长期策略。如果你想构建 Mac OS X 或 iOS 应用程序，除了可执行文件之外，还需要将更多内容“打包”到应用程序包中。从 Terminal 应用程序中做这件事并不容易，这也是 Xcode 的专长之一。因此，我建议你开始学习使用 Xcode 来开发你的程序。这样做有一个学习曲线，但付出的努力最终会是值得的。

## 你的第一个程序解释

既然你已经熟悉了编译和运行 Objective-C 程序所涉及的步骤，让我们仔细看看这个第一个程序。它再次如下：

```
//
// main.m
// prog1
//
// Created by Steve Kochan on 1/30/11.
// Copyright 2011 ClassroomM, Inc. All rights reserved.
//

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"Programming is fun!");

    [pool drain];
    return 0;
}
```

在 Objective-C 中，小写字母和大写字母是不同的。另外，Objective-C 不在乎你在行中的哪个位置开始输入——你可以在行中的任何位置开始输入你的语句。你可以利用这一点来开发更易读的程序。

程序的前七行介绍了注释的概念。注释语句用于在程序中记录程序并增强其可读性。注释告诉程序的读者——无论是程序员还是负责维护程序的其他人——程序员在编写特定程序或特定语句序列时的想法。

你可以用两种方式将注释插入到 Objective-C 程序中。一种是使用两个连续的斜杠字符（//）。编译器会忽略这些斜杠之后直到行尾的所有字符。

你也可以使用两个字符 / 和 * 来开始注释。这标志着注释的开始。这种类型的注释必须被终止。要结束注释，你使用字符 * 和 /，同样中间没有嵌入空格。开头 /* 和结尾 */ 之间包含的所有字符都被视为注释语句的一部分，并被 Objective-C 编译器忽略。当注释跨越多行代码时，常使用这种形式的注释，如下所示：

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

养成在编写或输入程序到计算机时插入注释语句的习惯，有三个很好的理由。首先，在特定程序逻辑仍然记忆犹新时记录程序，远比在程序完成后回头重新思考逻辑要容易得多。其次，在游戏的如此早期阶段将注释插入程序中，你可以在调试阶段获得注释的好处，此时程序逻辑错误被隔离和调试。注释不仅可以帮助你（和其他人）阅读程序，还可以帮助指出逻辑错误的来源。最后，我还没有发现一个真正喜欢记录程序的程序员。事实上，在你完成程序调试后，你可能不太愿意回头到程序中插入注释。在开发程序时插入注释，使这些有时乏味的任务变得容易处理一些。

Program 2.1 的下一行告诉编译器查找并处理名为 Foundation.h 的文件：

```
#import <Foundation/Foundation.h>
```

这是一个系统文件——也就是说，不是你创建的文件。#import 表示将该文件中的信息导入或包含到程序中，就好像文件的内容在该点被输入到程序中一样。你导入了文件 Foundation.h，因为它包含关于程序后面将使用的其他类和函数的信息。

在 Program 2.1 中，这一行指定程序的名称是 main：

```
int main (int argc, const char * argv[])
```

main 是一个特殊名称，精确指示程序开始执行的位置。位于 main 之前的保留字 int 指定 main 返回的值的类型，即整数（稍后详细介绍）。我们暂时忽略圆括号之间的内容；这些与命令行参数有关，这是我们在第 13 章“理解 C 语言特性”中讨论的主题。

既然你已经向系统标识了 main，你就可以准确指定这个例程要执行的操作了。这是通过将例程的所有程序语句括在一对花括号内来完成的。在最简单的情况下，语句只是一个以分号结束的表达式。系统将花括号之间包含的所有程序语句视为 main 例程的一部分。Program 2.1 有四个语句。Program 2.1 中的第一个语句读作

```
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
```

它在内存中为自动释放池预留空间。我们将在第 17 章“内存管理”中详细讨论这一点。Xcode 会自动将这一行作为模板的一部分放入你的程序中，所以暂时就让它待在那里。

下一个语句指定要调用或执行一个名为 NSLog 的例程。要传递或交给 NSLog 例程的参数或实参是以下字符串：

```
@"Programming is fun!"
```

在这里，@ 符号紧跟在一对双引号括起来的字符串之前。统称为常量 NSString 对象。

> **注意**
> 
> 如果你有 C 语言编程经验，可能会对开头的 @ 字符感到困惑。没有这个开头的 @ 字符，你就是在编写一个常量 C 风格字符串；有了它，你就是在编写一个 NSString 字符串对象。关于这个主题的更多内容在第 15 章。

NSLog 例程是 Objective-C 库中的一个函数，它只是显示或记录其参数（或参数，如你将很快看到的）。然而，在这样做之前，它会显示例程执行的日期和时间、程序名称以及我们在此不描述的一些其他数字。在本书的其余部分，我们不费心显示 NSLog 在你的输出之前插入的这段文本。

在 Objective-C 中，你必须用分号（;）终止所有程序语句。这就是为什么分号紧跟在 NSLog 调用的右括号之后。在退出程序之前，你应该使用类似下面的行来释放分配的池（以及与之关联的对象）：

```
[pool drain];
```

同样，Xcode 会自动将这一行插入到你的程序中。同样，我们将对其作用的详细解释推迟到以后。

main 中的最后一个程序语句如下所示：

```
return 0;
```

它表示终止 main 的执行并发送回去，或 _返回_，状态值 0。按照惯例，0 表示程序正常结束。任何非零值通常表示发生了一些问题——例如，也许程序无法找到它需要的文件。

如果你正在使用 Xcode 并回头查看你的输出窗口（请参阅图 2.9），你会回想起在 `NSLog` 的输出行之后显示了以下内容：

```
Program exited with status value:0.
```

现在你应该理解那条消息的含义了。

既然我们已经讨论完了你的第一个程序，让我们修改它以同时显示短语 “And programming in Objective-C is even more fun!”。你可以通过简单地再添加一次对 `NSLog` 例程的调用来实现，如 Program 2.2 所示。请记住，每个 Objective-C 程序语句都必须以分号结束。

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

如果你输入 Program 2.2 然后编译并执行它，你可以期望以下输出（同样，不显示 `NSLog` 通常在输出前面添加的文本）：

### 程序 2.2 输出

```
Programming is fun!
Programming in Objective-C is even more fun!
```

从下一个程序示例中你会看到，你不需要为每一行输出单独调用 `NSLog` 例程。

首先，让我们谈谈特殊的两字符序列。反斜杠（`\`）和字母 `n` 统称为 _换行_ 字符。换行字符告诉系统做其名称所暗示的准确事情：换行到新的一行。在换行字符之后要打印的任何字符随后会出现在显示器的下一行。事实上，换行字符在概念上与打字机上的回车键非常相似（还记得那些吗？）。





研究 Program 2.3 中列出的程序，并在查看输出之前尝试预测结果（可别作弊哦）。

## Program 2.3

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"Testing...\n\n1\n..2\n...3");
    [pool drain];
    return 0;
}
```

## Program 2.3 Output

Testing...
...
1
..2
...3

## 显示变量的值

不仅可以用 NSLog 显示简单短语，还可以显示变量的值和计算结果。Program 2.4 使用 NSLog 例程来显示两个数字（50 和 25）相加的结果。

## Program 2.4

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

## Program 2.4 Output

The sum of 50 and 25 is 75

在设置好自动释放池后，main 中的第一条程序语句定义了变量 sum，其类型为整数。在程序中使用任何程序变量之前，必须先定义所有程序变量。变量的定义向 Objective-C 编译器说明了程序应如何使用该变量。编译器需要这些信息来生成正确的指令，以便将值存储到变量中并从变量中检索值。定义为 int 类型的变量只能用于保存整数值——即没有小数位的值。整数值的示例包括 3、5、-20 和 0。带有小数位的数字，例如 2.14、2.455 和 27.0，称为浮点数，是实数。

整数变量 sum 存储了两个整数 50 和 25 相加的结果。我们在该变量定义后故意留空一行，以便在视觉上将例程的变量声明与程序语句分开；这纯粹是一种风格问题。有时在程序中添加一个空行可以使程序更易读。

该程序语句的读法与大多数其他编程语言中的读法相同：

```
sum = 50 + 25;
```

数字 50 被加上（由加号指示）数字 25，结果被存储（由赋值运算符，即等号指示）在变量 sum 中。

Program 2.4 中的 NSLog 例程调用现在括号内包含两个参数。这些参数由逗号分隔。传递给 NSLog 例程的第一个参数始终是要显示的字符串。但是，在显示字符串的同时，你通常还希望显示某些程序变量的值。在这种情况下，你希望在显示这些字符后显示变量 sum 的值：

```
The sum of 50 and 25 is
```

第一个参数内的百分字符是 NSLog 函数识别的特殊字符。百分号后紧跟的字符指定了在该点要显示的值的类型。在前一个程序中，NSLog 例程将字母 i 识别为表示要显示整数值。

只要 NSLog 例程在字符串中找到 %i 字符，它就会自动显示传递给该例程的下一个参数的值。因为 sum 是传递给 NSLog 的下一个参数，所以其值会自动显示在 "The sum of 50 and 25 is" 之后。

现在尝试预测 Program 2.5 的输出。

## Program 2.5

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int    value1, value2, sum;

    value1 = 50;
    value2 = 25;
    sum = value1 + value2;

    NSLog (@"The sum of %i and %i is %i", value1, value2, sum);

    [pool drain];
    return 0;
}
```

## Program 2.5 Output

The sum of 50 and 25 is 75

main 中的第二条程序语句定义了三个名为 value1、value2 和 sum 的变量，它们的类型均为 int。该语句也可以用三条独立的语句等价地表示，如下所示：

```
int value1;
int value2;
int sum;
```

定义这三个变量后，程序将值 50 赋给变量 value1，然后将值 25 赋给 value2。接着计算这两个变量的和，并将结果赋给变量 sum。

现在对 NSLog 例程的调用包含四个参数。再次，第一个参数（通常称为格式字符串）向系统描述了如何显示其余参数。value1 的值将显示在短语 "The sum of" 之后。同样，value2 和 sum 的值将在格式字符串中 %i 字符出现的下两个位置打印。

## 总结

阅读完关于 Objective-C 程序开发的这篇入门章节后，你应该对编写 Objective-C 程序所涉及的内容有了很好的了解——并且应该能够独立开发一个小程序。在下一章中，你将开始探讨这种强大且灵活的编程语言的一些复杂之处。但首先，尝试做一下接下来的练习，以确保你理解本章介绍的概念。

## 练习

- 1. 输入并运行本章介绍的五个程序。将每个程序产生的输出与每个程序后面展示的输出进行比较。

- 2. 编写一个程序，显示以下文本：

```
In Objective-C, lowercase letters are significant.
main is where program execution begins.
Open and closed braces enclose program statements in a routine.
All program statements must be terminated by a semicolon.
```

## 3. 你预期以下程序会输出什么？

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int i;

    i = 1;
    NSLog (@"Testing... %i");
    NSLog (@"... %i", i);
    NSLog (@"%i, %i, %i", i, i + 1);
    NSLog (@"w %i", i + 2);

    [pool drain];
    return 0;
}
```

## 4. 编写一个程序，将 15 从 87 中减去，并显示结果以及适当的消息。

## 5. 找出以下程序中的语法错误。然后输入并运行修正后的程序，以确保你已找出所有错误：

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    INT sum;
    /* COMPUTE RESULT */
    sum = 25 + 37 - 19
    /* DISPLAY RESULTS */
    NSLog (@"The answer is %i sum);

    [pool drain];
    return 0;
}
```

## 6. 你预期以下程序会输出什么？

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

此页故意留空

# 类、对象和方法

在本章中，你将了解面向对象编程的一些关键概念，并开始在 Objective-C 中使用类。你需要学习一些术语，但我们会保持相当通俗。我们这里也只介绍一些基本术语，因为你很容易感到不知所措。有关这些术语的更精确定义，请参阅本书末尾的附录 A "术语表"。

## 到底什么是对象？

对象是一个事物。将面向对象编程视为一个事物以及你想对该事物做的某事。这与 C 等编程语言（称为过程式编程语言）形成对比。在 C 中，你通常先考虑想做什么，然后再考虑对象，这几乎与面向对象的思维方式相反。

举个日常生活中的例子。假设你拥有一辆汽车，它显然是一个对象，而且是你拥有的那辆。你不是拥有任意一辆汽车，而是一辆特定的汽车，它是在工厂制造的，也许在底特律，也许在日本，或者也许在其他地方。你的汽车有一个车辆识别号码（VIN），它在美国唯一标识那辆汽车。

在面向对象的术语中，你的特定汽车是汽车的一个实例。继续使用术语，car 是创建该实例的类的名称。因此，每次制造一辆新车时，就会从汽车类中创建一个新实例，而汽车的每个实例都被称为对象。

你的汽车可能是银色的，有黑色内饰，是敞篷车或硬顶车，等等。此外，你还会对汽车执行某些操作。例如，你开汽车、加油、（希望）洗车、送去保养，等等。表 3.1 描绘了这一点。




| 对象 | 你对它做什么 |
| :--- | :--- |
| [你的车] | 开它 |
| | 给它加油 |
| | 洗它 |
| | 保养它 |

表 3.1 中列出的操作可以用于你的汽车，也可以用于其他汽车。例如，你的姐姐开她的车，洗它，给它加油，等等。

## 实例和方法

类的唯一出现称为实例，对实例执行的操作称为*方法*。在某些情况下，方法可以应用于类的实例或类本身。例如，洗你的车适用于实例（事实上，表 3.1 中列出的所有方法都可以视为实例方法）。查明制造商生产多少种汽车适用于类，因此它将是类方法。

假设你有两辆从装配线下来的看似相同的汽车：它们拥有相同的内饰、相同的漆色，等等。它们可能开始时是一样的，但随着每辆车由其各自的车主使用，其独特特征或*属性*会发生变化。例如，一辆车可能最终上面有一道划痕，而另一辆车可能行驶了更多里程。每个实例或对象不仅包含从工厂获得的初始特征信息，还包含其当前特征。这些特征可以动态变化。当你开你的车时，油箱会耗尽，车会变脏，轮胎会更磨损一些。

对对象应用方法可以影响该对象的*状态*。如果你的方法是“给我的车加满油”，执行该方法后，你的车的油箱就会加满。该方法随后将影响汽车油箱的状态。

这里的关键概念是，对象是类的唯一表示，每个对象包含一些通常私有于该对象的信息（数据）。方法提供了访问和更改该数据的手段。

Objective-C 编程语言对类和实例应用方法有以下特定语法：

```
[ClassOrInstance method];
```

在此语法中，左括号后跟类或该类实例的名称，后跟一个或多个空格，后跟你想要执行的方法。最后，用右括号和终止分号将其闭合。当你请求类或实例执行某个操作时，你可以说你正在向它发送消息；该消息的接收者称为接收者。因此，以前描述的通用格式的另一种看法如下：

```
[receiver message];
```

让我们回到之前的列表，用这种新语法写下所有内容。不过，在此之前，你需要先得到你的新车。为此去工厂，如下所示：

```
yourCar = [Car new]; // get a new car
```

你向 Car 类（消息的接收者）发送一条 new 消息，要求它给你一辆新车。生成的对象（代表你的独特汽车）随后存储在变量 yourCar 中。从现在起，yourCar 可以用来引用你从工厂获得的汽车实例。

因为你去工厂取车，方法 new 被称为工厂方法或类方法。你新车上的其余操作将是实例方法，因为它们适用于你的车。以下是你可能为你的车编写的一些示例消息表达式：

```
[yourCar prep]; // get it ready for first-time use
[yourCar drive]; // drive your car
[yourCar wash]; // wash your car
[yourCar getGas]; // put gas in your car if you need it
[yourCar service]; // service your car
```

```
[yourCar topDown]; // if it's a convertible
[yourCar topUp];
currentMileage = [yourCar odometer];
```

最后一个示例显示一个返回信息的实例方法——大概是当前里程，如里程表所示。这里我们将该信息存储在程序中名为 currentMileage 的变量内。

以下是一个示例，其中方法接受一个参数，该参数指定一个特定值，该值可能在不同的方法调用之间有所不同：

```
[yourCar setSpeed: 55]; // set the speed to 55 mph
```

你的妹妹 Sue 可以对她自己的汽车实例使用相同的方法：

```
[sueCar drive];
[sueCar wash];
[sueCar getGas];
```

将相同的方法应用于不同对象是面向对象编程的关键概念之一，你将在以后了解更多相关内容。

你可能不需要在程序中处理汽车。你的对象可能是面向计算机的东西，例如窗口、矩形、文本片段，或者甚至是计算器或歌曲播放列表。就像用于你的汽车的方法一样，你的方法可能看起来相似，如下所示：

| 代码 | 描述 |
|---|---|
| `[myWindow erase];` | 清除窗口 |
| `theArea = [myRect area];` | 计算矩形的面积 |
| `[userText spellCheck];` | 拼写检查一些文本 |
| `[deskCalculator clearEntry];` | 清除最后一项 |
| `[favoritePlaylist showSongs];` | 显示收藏播放列表中的歌曲 |
| `[phoneNumber dial];` | 拨打电话号码 |
| `[myTable reloadData];` | 显示更新后的表格数据 |
| `n = [aTouch tapCount];` | 存储显示被点击的次数 |

## 用于处理分数的 Objective-C 类

现在是时候在 Objective-C 中定义一个实际类并学习如何处理该类的实例了。

再次，你将先学习过程。因此，实际程序示例可能看起来不太实际。我们稍后会深入更实际的内容。

假设你需要编写一个程序来处理分数。也许你需要处理加法、减法、乘法等等。如果你不了解类，你可能会从一个看起来像这样的简单程序开始：

## 程序 3.1

```
// Simple program to work with fractions
#import <Foundation/Foundation.h>
int main (int argc, char argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int numerator = 1,
        denominator = 3;
    NSLog (@"The fraction is %i/%i", numerator, denominator);
    [pool drain];
    return 0;
}
```

## 程序 3.1 输出

分数是 1/3

在程序 3.1 中，分数以其分子和分母来表示。创建自动释放池后，main 中的两行都将变量 numerator 和 denominator 声明为整数，并分别将它们初始值设置为 1 和 3。这相当于以下行：

```
int numerator, denominator;
numerator = 1;
denominator = 3;
```

我们通过将 1 存储在变量 numerator 中、将 3 存储在变量 denominator 中来表示分数 1/3。如果你需要在程序中存储大量分数，这可能会很麻烦。每次你想引用分数时，都必须引用相应的分子和分母。对这些分数执行操作也同样笨拙。

如果你能将分数定义为单个实体，并用单个名称（例如 myFraction）共同引用其分子和分母，那将更好。你可以在 Objective-C 中这样做，它从定义一个新类开始。

程序 3.2 使用名为 Fraction 的新类复制了程序 3.1 的功能。下面是该程序，随后是有关其工作原理的详细说明。

## 程序 3.2

```
// Program to work with fractions - class version
#import <Foundation/Foundation.h>
//---- @interface section ----
@interface Fraction: NSObject
{
    int numerator;
    int denominator;
}
-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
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
@end
//---- program section ----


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
    NSLog (@"The value of myFraction is: ");
    [myFraction print];
    [myFraction release];
    [pool drain];
    return 0;
}

## 程序 3.2 输出

The value of myFraction is:
1/3

如您从程序 3.2 的注释中所见，该程序在逻辑上分为三个部分：

- @interface 部分
- @implementation 部分
- 程序部分

@interface 部分描述了类、其数据组件及其方法，而实现部分包含实现这些方法的实际代码。最后，程序部分包含执行程序预定目的的程序代码。

每个部分都是每个 Objective-C 程序的一部分，即使您可能不需要自己编写每个部分。如您将看到的，每个部分通常放在自己的文件中。但目前，我们将所有内容保持在单个文件中。

## @interface 部分

当您定义新类时，需要做几件事。首先，您必须告诉 Objective-C 编译器该类来自哪里。也就是说，您必须命名其父类。其次，您必须指定该类对象中存储什么类型的数据。也就是说，您必须描述类成员将包含的数据。这些成员称为 *实例变量*。最后，您需要定义可用于处理来自此类对象的操作或 *方法* 的类型。所有这些都在程序的一个特殊部分中完成，称为 `@interface` 部分。此部分的一般格式如下：

```
@interface NewClassName: ParentClassName
{
    memberDeclarations;
}

methodDeclarations;
@end
```

按照惯例，类名以大写字母开头，尽管这不是必需的。这使得阅读您程序的人可以通过仅查看名称的第一个字符来区分类名和其他类型的变量。让我们短暂地转而谈谈在 Objective-C 中形成名称的问题。

### 选择名称

在第 2 章“用 Objective-C 编程”中，您使用了几个变量来存储整数值。例如，您在程序 2.4 中使用了变量 `sum` 来存储两个整数 50 和 25 相加的结果。

Objective-C 语言允许您在变量中存储不仅仅是整数的数据类型，只要在程序中使用变量之前对其进行适当声明。变量可用于存储浮点数、字符，甚至对象（或者更准确地说，对对象的引用）。

形成名称的规则非常简单：它们必须以字母或下划线 (_) 开头，后面可以跟任何字母（大写或小写）、下划线或数字 0–9 的组合。以下是有效名称列表：

- sum
- pieceFlag
- i
- myLocation
- numberOfMoves
- sysFlag
- ChessBoard

另一方面，以下名称因所述原因无效：

- sumValue $—$ 不是有效字符。
- piece flag—不允许嵌入空格。
- 3Spencer—名称不能以数字开头。
- int—这是保留字。

int 不能用作变量名，因为它对 Objective-C 编译器具有特殊含义。这种用法称为 *保留名称* 或 *保留字*。一般来说，任何对 Objective-C 编译器具有特殊意义的名称都不能用作变量名。

请始终记住，在 Objective-C 中，大写和小写字母是不同的。因此，变量名 sum、Sum 和 SUM 各指代不同的变量。如前所述，命名类时，应以大写字母开头。另一方面，实例变量、对象和方法名通常以小写字母开头。为帮助可读性，名称内部使用大写字母来指示新单词的开始，如以下示例所示：

- AddressBook—这可能是类名。
- currentEntry—这可能是对象。
- current_entry—一些程序员使用下划线作为单词分隔符。
- addNewEntry—这可能是方法名。

在决定名称时，请牢记一条建议：不要偷懒。选择能反映变量或对象预定用途的名称。原因显而易见。就像注释语句一样，有意义的名称可以大大提高程序的可读性，并在调试和文档阶段带来回报。事实上，文档任务可能会容易得多，因为程序会更加自解释。

以下是程序 3.2 中的接口部分：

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
```

新类的名称为 Fraction，其父类为 NSObject。（我们将在第 8 章“继承”中更详细地讨论父类。）NSObject 类定义在文件 NSObject.h 中，每当您导入 Foundation.h 时，它都会自动包含在您的程序中。

## 实例变量

memberDeclarations 部分指定了在 Fraction 中存储什么类型的数据，以及这些数据类型的名称。如您所见，此部分括在其自己的花括号内。对于您的 Fraction 类，这些声明表示 Fraction 对象有两个整数成员，分别称为 numerator 和 denominator：

```
int numerator;
int denominator;
```

此部分中声明的成员称为实例变量。如您将看到的，每次创建新对象时，也会创建一组新的唯一实例变量。因此，如果您有两个 Fractions，一个称为 fracA，另一个称为 fracB，每个都有自己的实例变量集。也就是说，fracA 和 fracB 各自都有自己独立的 numerator 和 denominator。Objective-C 系统会自动为您跟踪这一点，这是使用对象的更好之处之一。

## 类方法和实例方法

您必须定义方法来处理 Fractions。您需要能够将分数的值设置为特定值。因为您无法直接访问分数的内部表示（换句话说，无法直接访问其实例变量），所以必须编写方法来设置 numerator 和 denominator。您还将编写一个名为 print 的方法来显示分数的值。以下是接口文件中 print 方法的声明示例：

```
- (void) print;
```

开头的减号 (-) 告诉 Objective-C 编译器该方法是实例方法。唯一的其他选项是加号 (+)，它表示类方法。类方法是对类本身执行某些操作的方法，例如创建类的新实例。

实例方法对类的特定实例执行某些操作，例如设置其值、检索其值、显示其值等等。参照汽车示例，在制造汽车后，您可能需要给它加油。加油操作是针对特定汽车执行的，因此类似于实例方法。

### 返回值

当您声明新方法时，必须告诉 Objective-C 编译器该方法是否返回值，如果返回，返回什么类型的值。您可以通过在开头的减号或加号后用括号括起来的返回类型来完成此操作。因此，此声明指定名为 currentAge 的实例方法返回整数值：

```
- (int) currentAge;
```

同样，此行声明了一个返回双精度值的方法。（您将在第 4 章“数据类型和表达式”中了解更多关于此数据类型的信息。）

```
- (double) retrieveDoubleValue;
```

值使用 Objective-C return 语句从方法返回，类似于我们在之前的程序示例中从 main 返回值的方式。

如果方法不返回值，请使用类型 void 进行指示，如下所示：

```
- (void) print;
```

这声明了一个名为 print 的实例方法，不返回值。在这种情况下，您不需要在方法末尾执行 return 语句。或者，您可以执行不带任何指定值的 return，如下所示：

```
return;
```

### 方法参数

程序 3.2 的 @interface 部分中声明了另外两个方法：

```
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
```

这两个都是不返回值的实例方法。每个方法都接受一个整数参数，由参数名前面的 (int) 指示。对于 setNumerator，参数名为 n。此名称是任意的，是方法用来引用参数的名称。因此，setNumerator 的声明指定将一个名为 n 的整数参数传递给方法，并且不返回值。setDenominator 也是类似，只是其参数名为 d。

请注意这些方法声明的语法。每个方法名以冒号结尾，这告诉 Objective-C 编译器该方法期望看到一个参数。接下来，指定参数的类型，用一组括号括起来，与为方法本身指定返回类型的方式非常相似。最后，指定用于在方法中标识该参数的符号名称。整个声明以分号结束。图 3.1 描绘了此语法。





![](img/5fde706c2403471710635b881cbb8ab4_55_0.png)

## 图 3.1 声明方法

当方法带有参数时，引用方法时也要在方法名后追加冒号。因此，setNumerator: 和 setDenominator: 是标识这两个方法的正确方式，每个方法都接受单个参数。另外，标识不带尾随冒号的 print 方法表示该方法不接受任何参数。在第 7 章“更多关于类”中，你将看到接受多个参数的方法是如何标识的。

## @implementation 部分

如前所述，@implementation 部分包含了在 @interface 部分中声明的方法的实际代码。就术语而言，你在接口部分声明方法，并在 @implementation 部分定义它们（即给出实际代码）。

@implementation 部分的一般格式如下：

```
@implementation NewClassName
methodDefinitions;
@end
```

NewClassName 是 @interface 部分中用于类的同一名称。你可以使用尾随冒号后跟父类名称，就像我们在 @interface 部分中所做的那样：

```
@implementation Fraction: NSObject
```

然而，这是可选的，通常不这样做。

@implementation 部分的 methodDefinitions 部分包含 @interface 部分中指定的每个方法的代码。类似于 @interface 部分，每个方法的定义都从标识方法类型（类方法或实例方法）、其返回类型及其参数和参数类型开始。然而，行尾不是以分号结束，而是方法的代码跟随其后，包含在一组花括号内。

考虑程序 3.2 中的 @implementation 部分：

```
//--- @implementation section -----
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
```

print 方法使用 NSLog 显示实例变量 numerator 和 denominator 的值。但是，这个方法指的是哪个 numerator 和 denominator 呢？它指的是作为消息接收者的对象中包含的实例变量。这是一个重要概念，我们稍后会回到它。

setNumerator: 方法将你调用的整数参数 n 存储在实例变量 numerator 中。同样，setDenominator: 将其参数 d 的值存储在实例变量 denominator 中。

## 程序部分

程序部分包含解决你特定问题的代码，如果需要，可以分布在多个文件中。如前所述，你必须在某处有一个名为 main 的例程。你的程序总是从这里开始执行。以下是程序 3.2 中的程序部分：

```
//--- program section ---
int main (int argc, char *argv[])
{
 NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

 Fraction *myFraction;

 // Create an instance of a Fraction and initialize it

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

在 main 内部，你使用以下行定义一个名为 myFraction 的变量：

```
Fraction *myFraction;
```

这一行表示 myFraction 是 Fraction 类型的对象；也就是说，myFraction 用于存储来自你新 Fraction 类的值。变量名前面的星号将在下面更详细地描述。

现在你有了一个存储 Fraction 的对象，你需要创建一个，就像你要求工厂为你制造一辆新车一样。这是通过以下行完成的：

```
myFraction = [Fraction alloc];
```

alloc 是 allocate 的缩写。你想为新分数分配内存存储空间。这个表达式向你新创建的 Fraction 类发送一条消息：

```
[Fraction alloc]
```

你要求 Fraction 类应用 alloc 方法，但你从未定义过 alloc 方法，那么它从哪里来呢？该方法是从父类继承的。第 8 章“继承”详细讨论了这个主题。

当你向类发送 alloc 消息时，你会得到该类的一个新实例。在程序 3.2 中，返回值存储在你的变量 myFraction 中。alloc 方法保证将对象的所有实例变量清零。然而，这并不意味着对象已正确初始化以供使用。你需要在分配对象后对其进行初始化。

这是通过程序 3.2 中的下一条语句完成的，内容如下：

```
myFraction = [myFraction init];
```

同样，你在这里使用了一个你自己没有编写的方法。init 方法初始化类的实例。请注意，你正在向 myFraction 发送 init 消息。也就是说，你想在这里初始化特定的 Fraction 对象，因此你不向类发送消息，而是向类的实例发送消息。在继续之前，请确保你理解这一点。

init 方法也返回一个值——即初始化后的对象。你将返回值存储在你的 Fraction 变量 myFraction 中。

分配类的新实例然后初始化它的两行序列在 Objective-C 中非常常见，以至于这两条消息通常被组合在一起，如下所示：

```
myFraction = [[Fraction alloc] init];
```

这个内部消息表达式首先被求值：

```
[Fraction alloc]
```

如你所知，这个消息表达式的结果是实际分配的 Fraction。与之前将分配结果存储在变量中不同，你直接将 init 方法应用于它。因此，再次，首先你分配一个新的 Fraction，然后初始化它。初始化的结果随后被赋值给 myFraction 变量。

作为最终的简写技术，分配和初始化通常直接合并到声明行中，如下所示：

```
Fraction *myFraction = [[Fraction alloc] init];
```

在本书的其余部分，我们经常使用这种编码风格，因此理解它很重要。你在到目前为止看到的每个程序中都见过自动释放池的分配：

```
NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
```

这里向 NSAutoreleasePool 类发送一条 alloc 消息，请求创建一个新实例。然后向新创建的对象发送 init 消息以对其进行初始化。

回到程序 3.2，你现在准备好设置分数的值了。这些程序行正好做到了这一点：

```
// Set fraction to 1/3
[myFraction setNumerator: 1];
[myFraction setDenominator: 3];
```

第一条消息语句向 myFraction 发送 setNumerator: 消息。提供的参数是值 1。然后控制权被发送到你为 Fraction 类定义的 setNumerator: 方法。Objective-C 系统知道应该使用这个类的方法，因为它知道 myFraction 是 Fraction 类的一个对象。

在 setNumerator: 方法内部，传递的值 1 存储在变量 n 中。该方法中的单行程序代码将该值设置在实例变量 numerator 中。因此，你有效地将 myFraction 的分子设置为 1。

接下来是调用 myFraction 上的 setDenominator: 方法的消息。参数 3 在 setDenominator: 方法内部被赋值给变量 d。然后该值被存储在实例变量 denominator 中，从而完成将值 1/3 赋给 myFraction。现在你准备显示分数的值，你使用程序 3.2 中的以下代码行：

```
// Display the fraction using the print method
```

```
NSLog (@"The value of myFraction is:");
[myFraction print];
```

NSLog 调用仅显示以下文本：

我的分数的值是：

以下消息表达式调用 print 方法：

```
[myFraction print];
```

在 print 方法内部，实例变量 numerator 和 denominator 的值被显示，中间用斜杠字符分隔。

程序中的消息释放或释放了用于 Fraction 对象的内存：

```
[myFraction release];
```

这是良好编程风格的关键部分。每当你创建一个新对象时，你都在为该对象请求分配内存。同样，当你使用完对象后，你有责任释放它使用的内存。虽然当程序终止时内存确实会被释放，但在开始开发更复杂的应用程序后，你最终可能会处理数百个（或数千个）消耗大量内存的对象。等待程序终止以释放内存是浪费内存的，会减慢程序的执行速度，也不是良好的编程风格。所以，现在就养成在可能时立即释放内存的习惯。

Apple 运行时系统提供了一种称为垃圾回收的机制，有助于自动清理内存。但是，最好学习如何自己管理内存使用，而不是依赖这种自动机制。事实上，在不支持垃圾回收的某些平台（如 iPhone 或 iPad）上编程时，你无法依赖垃圾回收。出于这个原因，我们直到本书后面才讨论垃圾回收。

似乎你必须在程序 3.2 中编写更多代码来复制你在程序 3.1 中所做的事情。对于这里的简单示例来说，这是事实；然而，使用对象的最终目标是使你的程序更容易编写、维护和扩展。你以后会意识到这一点。

让我们回到 myFraction 的声明

```
Fraction *myFraction;
```

以及随后设置其值的操作。





### 注意
请注意，Xcode 在生成 main 中创建 NSAutoreleasePool 对象的第一行代码时，会在 * 后面插入一个空格。这不是必需的，因此我们在创建对象时不会这样做，大多数程序员也不会这样做。

myFraction 声明前面的星号（*）表明 myFraction 实际上是一个指向 Fraction 对象的引用（或指针）。变量 myFraction 并不实际存储分数数据（即其分子和分母值）。相反，它存储一个引用——实际上是一个内存地址——指示对象的数据在内存中的位置。当你按所示首次声明 myFraction 时，其值为未定义，因为它尚未被赋予任何值且没有默认值。我们可以将 myFraction 概念化为一个存储值的盒子。最初，盒子中包含一些未定义的值，因为它尚未被赋值。这在图 3.2 中有所描绘。

![](img/5fde706c2403471710635b881cbb8ab4_60_0.png)

图 3.2 声明 Fraction *myFraction;

当你分配一个新对象（例如使用 alloc）时，内存中会预留足够空间来存储对象的数据，这包括其实例变量的空间，再加上一点额外空间。存储该数据的位置（对数据的引用）由 alloc 例程返回，并赋给变量 myFraction。这一切都在程序 3.2 中执行此语句时发生。myFraction = [Fraction alloc];

对象的分配以及将对象的引用存储在 myFraction 中的过程在图 3.3 中描绘：

![](img/5fde706c2403471710635b881cbb8ab4_60_1.png)

图 3.3 myFraction 与其数据的关系

### 注意
与对象一起存储的数据比所示的要多一些，但你在这里不需要担心这一点。你会注意到实例变量显示为设置为 0。这目前由 alloc 方法处理。然而，对象仍未被正确初始化。你仍然需要在新分配的对象上使用 init 方法。

注意图 3.3 中的指向线。这表示变量 myFraction 与已分配对象之间建立的连接。（存储在 myFraction 内部的值实际上是一个内存地址。对象的数据就存储在该内存地址处。）

随后在程序 3.2 中，分数的分子和分母被设置。图 3.4 描绘了完全初始化的 Fraction 对象，其分子设置为 1，分母设置为 3。

![](img/5fde706c2403471710635b881cbb8ab4_61_0.png)

图 3.4 设置分数的分子和分母

## 程序 3.3

```objc
// Program to work with fractions - cont'd

#import <Foundation/Foundation.h>

//---- @interface section ----

@interface Fraction: NSObject
{
    int   numerator;
    int   denominator;
}
-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
@end

//---- @implementation section ----

@implementation Fraction
-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

- (void) setNumerator: (int) n
{
    numerator = n;
}

- (void) setDenominator: (int) d
{
    denominator = d;
}
@end

//---- program section ----

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *fract1 = [[Fraction alloc] init];
    Fraction *fract2 = [[Fraction alloc] init];

    // Set 1st fraction to 2/3
    [fract1 setNumerator: 2];
    [fract1 setDenominator: 3];

    // Set 2nd fraction to 3/7
    [fract2 setNumerator: 3];
    [fract2 setDenominator: 7];

    // Display the fractions
    NSLog (@"First fraction is: %i");
    [fract1 print];

    NSLog (@"Second fraction is: %i");
    [fract2 print];

    [fract1 release];
    [fract2 release];

    [pool drain];

    return 0;
}
```

## 程序 3.3 输出

第一个分数是：
2/3
第二个分数是：
3/7

@interface 和 @implementation 部分与程序 3.2 保持不变。
程序创建两个名为 fract1 和 fract2 的 Fraction 对象，然后将值 2/3 赋给第一个分数，将 3/7 赋给第二个分数。请注意，当将 setNumerator: 方法应用于 fract1 以将其分子设置为 2 时，实例变量 fract1 的实例变量 numerator 被设置为 2。同样，当 fract2 使用相同的方法将其分子设置为 3 时，其不同的实例变量 numerator 被设置为值 3。每次创建新对象时，它都会获得自己独特的一组实例变量。图 3.5 描绘了这一点。

![](img/5fde706c2403471710635b881cbb8ab4_63_0.png)

## 图 3.5 独立的实例变量

根据哪个对象接收消息，将引用正确的实例变量。因此，每当 setNumerator: 在方法内部使用名称 numerator 时，都会引用 fract1 的分子：

```
[fract1 setNumerator: 2];
```

这是因为 fract1 是消息的接收者。

## 访问实例变量和数据封装

你已经看到处理分数的方法可以直接通过名称访问两个实例变量 numerator 和 denominator。事实上，实例方法始终可以直接访问其实例变量。但是，类方法不能，因为它只处理类本身，而不是类的任何实例（思考一下）。但是，如果你想从其他地方访问实例变量——例如，从 main 例程内部——该怎么办？你不能直接这样做，因为它们是隐藏的。它们对你隐藏这一事实是一个称为数据封装的关键概念。它使编写类定义的人能够扩展和修改类定义，而不必担心程序员（即类的用户）是否在摆弄类的内部细节。数据封装在程序员和类开发者之间提供了良好的绝缘层。

你可以通过编写特殊方法来设置和检索实例变量的值，以干净的方式访问它们。我们编写了 setNumerator: 和 setDenominator: 方法来设置 Fraction 类中两个实例变量的值。要检索这些实例变量的值，你需要编写两个新方法。例如，你将创建两个名为 numerator 和 denominator 的新方法，以访问消息接收者 Fraction 的相应实例变量。结果是相应的整数值，你将其返回。以下是两个新方法的声明：

- - (int) numerator;
- - (int) denominator;

以下是定义：

```objc
-(int) numerator
{
    return numerator;
}

- (int) denominator
{
    return denominator;
}
```

请注意，方法名称和它们访问的实例变量名称相同。这样做没有问题（虽然一开始可能看起来有点奇怪）；事实上，这是常见的做法。程序 3.4 测试你的两个新方法。

## 程序 3.4

```objc
// Program to access instance variables - cont'd

#import <Foundation/Foundation.h>

//---- @interface section ----

@interface Fraction: NSObject
{
    int numerator;
    int denominator;
}

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
- (int) numerator;
- (int) denominator;
@end

//---- @implementation section ----

@implementation Fraction
- (void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

- (void) setNumerator: (int) n
{
    numerator = n;
}

- (void) setDenominator: (int) d
{
    denominator = d;
}

- (int) numerator
{
    return numerator;
}

- (int) denominator
{
    return denominator;
}

@end

//---- program section ----

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *myFraction = [[Fraction alloc] init];

    // Set fraction to 1/3
    [myFraction setNumerator: 1];
    [myFraction setDenominator: 3];

    // Display the fraction using our two new methods
    NSLog (@"The value of myFraction is: %i/%i",
           [myFraction numerator], [myFraction denominator]);
    [pool drain];

    return 0;
}
```

## 程序 3.4 输出

myFraction 的值为 1/3

此 NSLog 语句显示向 myFraction 发送两条消息的结果：第一条用于检索其分子的值，第二条用于检索其分母的值：

NSLog (@"The value of myFraction is: %i/%i",
       [myFraction numerator], [myFraction denominator]);

因此，在第一条消息调用中，numerator 消息将发送给 Fraction 对象 myFraction。在该方法中，代码将返回该分数的 numerator 实例变量的值。请记住，方法执行时的上下文是消息的接收者对象。因此，当 numerator 方法访问并返回 numerator 实例变量的值时，访问并返回的是 myFraction 的 numerator。返回的整数值随后传递给 NSLog 以显示。

对于第二条消息调用，将调用 denominator 方法来访问并返回 myFraction 的 denominator 的值，然后将其传递给 NSLog 以显示。

顺便说一句，用于设置实例变量值的方法通常统称为 setters，而用于检索实例变量值的方法称为 getters。对于 Fraction 类，setNumerator: 和 setDenominator: 是 setters，而 numerator 和 denominator 是 getters。统称为访问器方法（accessor methods）的 setters 和 getters。





### 注意

很快，你将学习到 Objective-C 2.0 的一个便捷特性，它允许自动创建 getter 和 setter 方法。

确保你理解 setters 和 getters 之间的区别。setters 不返回值，因为它们的目的是接受一个参数，并将相应的实例变量设置为该参数的值。在这种情况下，不需要返回任何值。这就是 setter 的目的：设置实例变量的值，因此 setters 通常不返回值。另一方面，getter 的目的是“获取”对象中存储的实例变量的值，并将其发送回程序。为了做到这一点，getter 必须使用 return 语句返回实例变量的值。

再次强调，你无法直接从类外部的方法中设置或获取实例变量的值，而是必须编写 setter 和 getter 方法来完成此操作，这就是数据封装的原则。因此，你必须使用方法来访问这些通常对“外部世界”隐藏的数据。这为实例变量提供了一条集中访问路径，并防止其他代码间接更改这些值，否则会使你的程序更难以跟踪、调试和修改。

还应指出，还有一个名为 new 的方法，它结合了 alloc 和 init 的操作。因此，可以使用此行来分配并初始化一个新的 Fraction：

```
Fraction *myFraction = [Fraction new];
```

通常最好使用两步分配和初始化方法，以便在概念上理解正在发生两个不同的事件：你首先创建一个新对象，然后对其进行初始化。

## 摘要

现在你知道如何定义自己的类、创建该类的对象或实例，并向这些对象发送消息。我们将在后续章节中回到 Fraction 类。你将学习如何向方法传递多个参数、如何将类定义分割到单独的文件中，以及如何使用继承和动态绑定等关键概念。但是，现在是时候深入了解 Objective-C 中的数据类型和表达式编写了。首先，尝试接下来的练习来测试你对本章重要要点的理解。

## 练习

- 1. 以下哪些是无效的名称？为什么？

| Int | playNextSong | 6_05 |
| --- | --- | --- |
| _calloc | Xx | alphaBetaRoutine |
| clearScreen | _1312 | z |
| ReInitialize | _ | A$ |

- 2. 基于本章中汽车的示例，想想你每天使用的一个对象。为该对象确定一个类，并编写你对该对象执行的五个操作。

- 3. 鉴于练习 2 中的列表，使用以下语法将列表重写为此格式：
[instance method];

- 4. 假设你除了汽车还拥有一艘船和一辆摩托车。列出你将对每种物品执行的操作。这些操作之间有任何重叠吗？

- 5. 基于问题 4，假设你有一个名为 Vehicle 的类和一个名为 myVehicle 的对象，它可以是 Car、Motorcycle 或 Boat。假设你编写了以下内容：
[myVehicle prep];
[myVehicle getGas];
[myVehicle service];
你是否看到能够将一个操作应用于可能来自多个类之一的对象的任何优势？

- 6. 在 C 这样的过程式语言中，你会先考虑操作，然后编写代码在各种对象上执行该操作。参考汽车示例，你可能会编写一个 C 过程来清洗车辆，然后在该过程中编写代码来处理清洗汽车、清洗船只、清洗摩托车等等。如果你采用这种方法，然后想要添加一种新的车辆类型（参见上一个练习），你是否看到使用这种过程式方法相对于面向对象方法的优势或劣势？

- 7. 定义一个名为 XYPoint 的类，用于存储笛卡尔坐标 (x, y)，其中 x 和 y 为整数。定义方法来分别设置点的 x 和 y 坐标并检索它们的值。编写一个 Objective-C 程序来实现你的新类并对其进行测试。

本页故意留空

# 数据类型和表达式

在本章中，我们将查看基本数据类型，并描述在 Objective-C 中形成算术表达式的一些基本规则。

## 数据类型和常量

你已经遇到过 Objective-C 的基本数据类型 int。如你所记得，声明为 int 类型的变量只能用于包含整数值——即不包含小数位的值。

Objective-C 编程语言提供了另外三种基本数据类型：float、double 和 char。声明为 float 类型的变量可用于存储浮点数（包含小数位的值）。double 类型与 float 类型相同，通常范围大约是两倍。最后，char 数据类型可用于存储单个字符，例如字母 a、数字 6 或分号（稍后将详细介绍）。

在 Objective-C 中，任何字面数字、单个字符或字符串都称为常量。例如，数字 58 表示一个常量整数值。字符串 @"Programming in C is fun.\n" 是常量字符串对象的示例。完全由常量值组成的表达式称为常量表达式。因此，这个表达式是常量表达式，因为表达式的每个项都是常量值：

```
128 + 7 - 17
```

但如果 i 被声明为整数变量，这个表达式就不表示常量表达式：

```
128 + 7 - i
```

### int 类型

整数常数由一个或多个数字的序列组成。序列前的负号表示该值为负。158、-10 和 0 都是有效的整数常数示例。数字之间不允许有嵌入空格，且不能使用逗号。（因此，值 12,000 不是有效的整数常数，必须写为 12000。）

每个值，无论是字符、整数还是浮点数，都有与之关联的值范围。这个范围与分配用于存储特定数据类型的存储量有关。一般来说，该量在语言中未定义；它通常取决于你运行的计算机，因此称为实现相关或机器相关。例如，整数变量在你的计算机上可能占用 32 位，或者可能存储在 64 位中。如果使用了 64 位，那么整数变量中可以存储的数字将比使用 32 位时大得多。

> **注意**
> 在 Mac OS X 下，你可以选择将应用程序编译为 32 位或 64 位应用程序。在前一种情况下，int 占用 32 位；在后一种情况下，使用 64 位。

### float 类型

你可以使用声明为 float 类型的变量来存储包含小数位的值。浮点常数由小数点的存在来区分。3.、125.8 和 -.0001 都是有效的浮点常数示例。要显示浮点值，可以使用 NSLog 转换字符 %f 或 %g。

浮点常数也可以用所谓的科学计数法表示。值 1.7e4 是用此记法表示的浮点值，表示 1.7 x 10^4。如前所述，double 数据类型与 float 类型相同，只是范围大约是两倍。

### char 类型

你可以使用 char 变量来存储单个字符。字符常数是通过将字符括在一对单引号中形成的。'a'、';' 和 '0' 都是有效的字符常数示例。第一个常数代表字母 a，第二个是分号，第三个字符是字符零——它与数字零不同。不要将字符常数（单引号括起来的单个字符）与 C 风格的字符串（双引号括起来的任意数量的字符）混淆。如上一章所述，以 @ 字符开头并用双引号括起来的字符串是 NSString 字符串对象。

字符常数 '\n'（换行符）是一个有效的字符常数，尽管它似乎与之前引用的规则相矛盾。这是因为反斜杠字符被识别为特殊字符。换句话说，Objective-C 编译器将字符 '\n' 视为单个字符，尽管它实际上由两个字符组成。其他特殊字符是用反斜杠字符引入的。格式字符 %c 可以在 NSLog 调用中用于显示 char 变量的值。

程序 4.1 使用了基本的 Objective-C 数据类型。





## 程序 4.1

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int        integersVar = 100;
    float      floatingVar = 331.79;
    double     doubleVar = 8.44e+11;
    char       charVar = 'W';

    NSLog (@"integersVar = %i", integersVar);
    NSLog (@"floatingVar = %f", floatingVar);
    NSLog (@"doubleVar = %e", doubleVar);
    NSLog (@"doubleVar = %g", doubleVar);
    NSLog (@"charVar = %c", charVar);

    [pool drain];
    return 0;
}
```

## 程序 4.1 输出

```
integersVar = 100
floatingVar = 331.790009
doubleVar = 8.440000e+11
doubleVar = 8.44e+11
charVar = W
```

在程序输出的第二行中，请注意，分配给 floatingVar 的值 331.79 实际上显示为 331.790009。这种不准确的原因在于计算机内部表示数字的特殊方式。你在使用计算器处理数字时，很可能也遇到过同样的不准确情况。如果你在计算器上用 1 除以 3，你会得到 .33333333 的结果，末尾可能还会附加一些 3。这串 3 是计算器对三分之一的近似值。理论上，应该有无限多个 3。但计算器只能容纳有限的位数，因此机器存在固有的不准确性。同样的不准确性也适用于此：某些浮点值无法在计算机内存中精确表示。

## 限定符：long、long long、short、unsigned 和 signed

如果将限定符 long 直接放在 int 声明之前，那么在某些计算机系统上，声明的整数变量将具有扩展范围。long int 声明的示例如下：

```
long int factorial;
```

这将变量 factorial 声明为长整型变量。与 float 和 double 类似，long 变量的特定范围取决于你的计算机系统。

要使用 NSLog 显示 long int 的值，字母 l 用作整数格式字符之前的修饰符。这意味着可以使用格式字符 %li 以十进制格式显示 long int 的值。

你也可以定义 long long int 变量，甚至 long double 变量来存储范围更大的浮点数。

当将限定符 short 放在 int 声明前面时，它告诉 Objective-C 编译器，正在声明的特定变量用于存储相当小的整数值。使用 short 变量的主要动机是节省内存空间，当程序需要大量内存且可用内存有限时，这可能是一个问题。

可以放在 int 变量前面的最后一个限定符用于当整数变量仅用于存储正数时。以下向编译器声明变量 counter 仅用于包含正值：

```
unsigned int counter;
```

将整数变量的使用限制为仅存储正整数，扩展了整数变量的范围。

## 类型 id

id 数据类型用于存储任何类型的对象。从某种意义上说，它是一种通用对象类型。例如，这一行将 graphicObject 声明为 id 类型的变量：

```
id graphicObject;
```

方法可以声明为返回 id 类型的值，如下所示：

```
- (id) newObject: (int) type;
```

这声明了一个名为 newObject 的实例方法，它接受一个名为 type 的单个整数参数，并返回 id 类型的值。

id 数据类型是本书中经常使用的重要数据类型。这里为了完整起见顺便提及它。id 类型是 Objective-C 中非常重要的特性（称为多态性和动态绑定）的基础，第 9 章“多态性、动态类型和动态绑定”将广泛讨论这些内容。

## 表 4.1 基本数据类型

| 类型 | 常量示例 | NSLog 字符 |
| :--- | :--- | :--- |
| unsigned short int | – | %hu, %hx, %ho |
| int | 12, -97, 0xFFEE, 0177 | %i, %x, %o |
| unsigned int | 12u, 100U, 0XFFu | %u, %x, %o |
| long int | 12L, -2001, 0xFFFFL | %li, %lx, %lo |
| unsigned long int | 12UL, 100uL, 0xffeEUL | %lu, %lx, %lo |
| long long int | 0xeeeSeSeLL, 50011 | %lli, %llx, %llo |
| unsigned long long int | 12uLL, 0xFeeULL | %llu, %llx, %llo |
| float | 12.34f, 3.1e-5, 0x1.5p10, 0X1P-1 | %f, %e, %g, %a |
| double | 12.34, 3.1e-5, 0x.1p3 | %f, %e, %g, %a |
| long double | 12.34L, 3.1e-5l | %Lf, %Le, %Lg |
| id | nil | %p |

在表中，整数常量前的前导零表示该常量采用八进制（基数 8）表示法，而前导 0x（或 0X）表示它采用十六进制（基数 16）表示法。写作 0xLp3 的数表示十六进制浮点常量。不要担心这些格式，它们在此表中仅为了完整起见而汇总。此外，后缀如 f、l、u、ul、lu 和 ll（LL）也可用于显式地将常量表示为 float、long、unsigned 和 long long。

## 算术表达式

在 Objective-C 中，如同在几乎所有编程语言中一样，加号（+）用于相加两个值，减号（-）用于相减两个值，星号（*）用于相乘两个值，斜杠（/）用于相除两个值。这些运算符被称为二元算术运算符，因为它们作用于两个值或项。

## 运算符优先级

你已经看到如何在 Objective-C 中执行诸如加法之类的简单操作。下面的程序进一步说明了减法、乘法和除法的操作。程序中执行的最后两个操作引入了这样一个概念：一个运算符可以比另一个运算符具有更高的优先级或优先权。事实上，Objective-C 中的每个运算符都有与之关联的优先级。

这种优先级用于确定包含多个运算符的表达式如何求值：优先级较高的运算符首先求值。包含相同优先级运算符的表达式，根据运算符不同，要么从左到右求值，要么从右到左求值。这被称为运算符的*结合性*属性。

## 程序 4.2

```
// Illustrate the use of various arithmetic operators

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int   a = 100;
    int   b = 2;
    int   c = 25;
    int   d = 4;
    int   result;

    result = a - b;     // subtraction
    NSLog (@"a - b = %i", result);

    result = b * c;     // multiplication
    NSLog (@"b * c = %i", result);

    result = a / c;     // division
    NSLog (@"a / c = %i", result);

    result = a * b + c * d;   // precedence
    NSLog (@"a * b + c * d = %i", result);

    NSLog (@"a * b + c * d = %i", a * b + c * d);

    [pool drain];
    return 0;
}
```

## 程序 4.2 输出

```
a - b = 98
b * c = 50
a / c = 4
a + b * c = 150
a * b * c * d = 300
```

声明整数变量 a、b、c、d 和 result 后，程序将用 a 减 b 的结果赋给 result，然后通过适当的 NSLog 调用显示其值。

下一条语句的作用是将 b 的值乘以 c 的值，并将乘积存储在 result 中：

```
result = b * c;
```

然后使用你现在应该很熟悉的 NSLog 调用显示乘法的结果。

下一条程序语句引入了除法运算符，即斜杠。NSLog 语句显示将 100 除以 25 得到的结果 4，紧随 a 除以 c 之后。

尝试将整数除以零会导致在尝试除法时出现异常终止或异常。即使程序没有异常终止，这种除法得到的结果也是无意义的。在第 6 章“做决策”中，你将看到如何在执行除法操作之前检查除以零的情况。如果确定除数为零，可以采取适当措施并避免除法操作。

该表达式不会产生 2550（102 × 25）的结果；相反，相应的 NSLog 语句显示的结果为 150：

```
a + b / c
```

这是因为 Objective-C 像大多数其他编程语言一样，有关于表达式中多个操作或项的求值顺序的规则。表达式的求值通常从左到右进行。但是，乘法和除法运算优先于加法和减法运算。因此，系统按以下方式求值表达式

```
a + b * c
```

如下：

```
a + (b * c)
```

（如果应用基本代数规则，该表达式的求值方式也是如此。）

如果你想改变表达式内部项的求值顺序，可以使用括号。事实上，前面列出的表达式是完全有效的 Objective-C 表达式。因此，以下语句本可以替换到程序 4.2 中以达到相同的结果：

```
result = a + (b * c);
```

但是，如果改用括号，则分配给 result 的值将是 2550：

```
result = (a + b) * c;
```

这是因为 a 的值（100）将在乘以 c 的值（25）之前先加上 b 的值（2）。括号也可以嵌套，在这种情况下，表达式的求值将从最内层的一组括号向外进行。只需确保右括号的数量与左括号的数量相同即可。

从程序 4.2 的最后一条语句可以看出，将表达式作为参数传递给 NSLog 是完全有效的，无需先将表达式求值结果赋给变量。表达式

```
a * b + c * d
```




根据先前说明的规则进行求值，如下所示

(a * b) + (c * d)

或

(100 * 2) + (25 * 4)

结果 300 传递给了 NSLog 例程。

## 整数运算与一元减运算符

程序 4.3 加强了我们刚才讨论的内容，并介绍了整数运算的概念。

### 程序 4.3

```
// More arithmetic expressions

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int  a = 25;
    int  b = 2;
    float c = 25.0;
    float d = 2.0;

    NSLog (@"%i + %i * %i = %i", 6 + a / 5 * b);
    NSLog (@"%i / %i * %i = %i", a / b * b);
    NSLog (@"%i / %i * %i = %i", c / d * d);
    NSLog (@"%i - %i = %i", -a);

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

我们在前三条语句中，在 int 与变量 a、b 和 result 的声明之间插入了额外的空格，以对齐每个变量的声明。这有助于使程序更易读。你可能还注意到，在迄今为止展示的每个程序中，每个运算符周围都放置了空格。这同样不是必需的，仅出于美观考虑。一般来说，你可以在允许使用单个空格的几乎任何位置添加额外空格。如果最终程序更易读，多按几次空格键是值得的。

程序 4.3 中第一个 NSLog 调用中的表达式加强了运算符优先级的概念。该表达式的求值过程如下：

- 1. 因为除法的优先级高于加法，所以先将 a（25）的值除以 5。这得到中间结果 5。

- 2. 因为乘法的优先级也高于加法，接下来将中间结果 5 乘以 2（即 b 的值），得到新的中间结果 10。

- 3. 最后，执行 6 和 10 的加法，得到最终结果 16。

第二个 NSLog 语句引入了一个新的转折。你可能会期望，先将 a 除以 b，再乘以 b，应该返回 a 的值（已设置为 25）。但情况似乎并非如此，输出显示为 24。难道计算机在某个地方丢失了一位？非常不可能！事实是，这个表达式是使用整数运算求值的。

如果你回头看看变量 a 和 b 的声明，你会回忆起两者都被声明为 int 类型。每当表达式中要求求值的项由两个整数组成时，Objective-C 系统就会使用整数运算执行操作。在这种情况下，数字的所有小数部分都会丢失。因此，当 a 的值除以 b 的值，或 25 除以 2 时，你得到的中间结果是 12，而不是你可能期望的 12.5。将这个中间结果乘以 2，得到最终结果 24，从而解释了“丢失”的数字。

正如你从程序 4.3 中倒数第二个 NSLog 语句可以看到的，如果使用浮点值而不是整数执行相同的操作，你将得到预期的结果。

是使用 float 变量还是 int 变量，应根据变量的预定用途来决定。如果不需要任何小数位，请使用整数变量。生成的程序将更高效——也就是说，在许多计算机上执行速度会更快。另一方面，如果你需要小数位精度，选择就很明确。你随后必须回答的唯一问题是使用 float 还是 double。这个问题的答案取决于你正在处理的数字所需的精度，以及它们的数量级。

在最后一个 NSLog 语句中，变量 a 的值通过使用一元减运算符进行取反。一元运算符是作用于单个值的运算符，与作用于两个值的二元运算符相对。减号实际上有双重作用：作为二元运算符时，它用于减去两个值；作为一元运算符时，它用于对值取反。

一元减运算符的优先级高于所有其他算术运算符，除了与其具有相同优先级的一元加运算符（+）。因此，以下表达式会导致 -a 与 b 相乘：

```
c = -a * b;
```

## 取模运算符

本章要介绍的最后一个算术运算符是取模运算符，它由百分号（%）表示。尝试通过分析程序 4.4 的输出来确定该运算符的工作原理。

### 程序 4.4

```
// The modulus operator

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int a = 25, b = 5, c = 10, d = 7;

    NSLog (@"a %% b = %i", a % b);
    NSLog (@"a %% c = %i", a % c);
    NSLog (@"a %% d = %i", a % d);
    NSLog (@"a / d * d + a %% d = %i", a / d * d + a % d);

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

如你所知，NSLog 使用紧跟在百分号后面的字符来确定如何打印其下一个参数。但是，如果后面跟着的是另一个百分号，NSLog 例程会将其视为你确实打算显示百分号的指示，并在程序输出的适当位置插入一个百分号。

如果你得出结论，取模运算符 % 的功能是返回第一个值除以第二个值的余数，那么你是正确的。在第一个示例中，25 除以 5 后的余数显示为 0。如果将 25 除以 10，你得到的余数是 5，如第二行输出所示。将 25 除以 7 得到的余数是 4，如第三行输出所示。

现在让我们将注意力转向最后一条语句中求值的最后一个算术表达式。你会回想起，在 Objective-C 中，两个整数值之间的任何操作都使用整数运算执行。因此，两个整数值相除产生的任何余数都会被简单地丢弃。如表达式 a / d 所示，将 25 除以 7 得到的中间结果是 3。将此值乘以 d 的值（即 7），得到中间结果 21。最后，如表达式 a % d 所示，将 a 除以 d 的余数相加，得到最终结果 25。这个值与变量 a 的值相同并非巧合。一般来说，这个表达式始终等于 a 的值，当然，前提是 a 和 b 都是整数值：

```
a / b * b + a % b
```

事实上，取模运算符 % 定义为仅适用于整数值。就优先级而言，取模运算符与乘法和除法运算符具有相同的优先级。这当然意味着，诸如下面这样的表达式

```
table + value % TABLE_SIZE
```

将被求值为

```
table + (value % TABLE_SIZE)
```

## 整数与浮点数转换

要有效地开发 Objective-C 程序，你必须了解 Objective-C 中用于浮点值和整数值隐式转换的规则。程序 4.5 演示了数值数据类型之间的一些简单转换。

### 程序 4.5

```
// Basic conversions in Objective-C

#import <Foundation/Foundation.h>

int main (int argc, char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    float   f1 = 123.125, f2;
    int     i1, i2 = -150;

    i1 = f1;  // floating to integer conversion
    NSLog (@"%f assigned to an int produces %i", f1, i1);

    f1 = i2;  // integer to floating conversion
    NSLog (@"%i assigned to a float produces %f", i2, f1);

    f1 = i2 / 100;  // integer divided by integer
    NSLog (@"%i divided by 100 produces %f", i2, f1);

    f2 = i2 / 100.0;  // integer divided by a float
    NSLog (@"%i divided by 100.0 produces %f", i2, f2);

    f2 = (float) i2 / 100;  // type cast operator
    NSLog (@"(float) %i divided by 100 produces %f", i2, f2);

    [pool drain];
    return 0;
}
```




## 程序 4.5 输出

```
123.125000 assigned to an int produces 123
-150 assigned to a float produces -150.000000
-150 divided by 100 produces -1.000000
-150 divided by 100.0 produces -1.500000
(float) -150 divided by 100 produces -1.500000
```

当在 Objective-C 中将浮点值赋给整型变量时，数字的小数部分会被截断。因此，在前一个程序中，当 f1 的值赋给 i1 时，数字 123.125 被截断，这意味着只有其整数部分（即 123）被存储在 i1 中。程序输出的第一行验证了这一点。

将整型变量赋给浮点变量不会改变数字的值；系统只是转换该值并将其存储在浮点变量中。程序输出的第二行验证了 i2（-150）的值已被正确转换并存储在浮点变量 f1 中。

程序输出的接下来两行说明了在形成算术表达式时需要记住的两点。第一点涉及整数运算，我们已在本章中讨论过。每当表达式中的两个操作数都是整数时（这也适用于 short、unsigned 和 long 整数），运算都遵循整数运算规则。因此，除法运算产生的任何小数部分都会被丢弃，即使结果被赋给浮点变量（如我们在程序中所做的那样）。当整型变量 i2 被整型常量 100 除时，系统将其作为整数除法执行。因此，-150 除以 100 的结果（即 -1）就是存储在浮点变量 f1 中的值。

前一个程序中执行的下一个除法涉及一个整型变量和一个浮点常量。在 Objective-C 中，如果两个值中有任何一个是浮点变量或常量，则两个值之间的任何操作都作为浮点操作执行。因此，当 i2 的值被 100.0 除时，系统将除法视为浮点除法并产生结果 -1.5，该结果被赋给浮点变量 f1。

## 类型转换运算符

你已经看到，在声明和定义方法时，将类型括在一组括号内用于声明返回类型和参数类型。当在表达式中使用时，它服务于不同的目的。

程序 4.5 中最后一个除法操作（如下所示）介绍了类型转换运算符：

```
f2 = (float) i2 / 100; // type cast operator
```

类型转换运算符的作用是将变量 i2 的值转换为 float 类型，以用于求值表达式。该运算符绝不会永久影响变量 i2 的值；它是一个一元运算符，表现得像其他一元运算符一样。就像表达式 -a 对变量 a 的值没有永久影响一样，表达式 (float) a 也没有。

类型转换运算符的优先级高于所有算术运算符，除了一元减和一元加。当然，如果需要，你始终可以在表达式中使用括号来强制按任何所需顺序求值。

作为类型转换运算符的另一个示例，表达式

```
(int) 29.55 + (int) 21.99
```

在 Objective-C 中被求值为

```
29 + 21
```

因为将浮点值转换为整数的效果是截断浮点值。表达式

```
(float) 6 / (float) 4
```

产生结果 1.5，以下表达式也是如此：

```
(float) 6 / 4
```

类型转换运算符常用于将泛型 id 类型的对象强制转换为特定类的对象。例如，以下行将 id 变量 myNumber 的值类型转换为 Fraction 对象：

```
id myNumber;
Fraction *myFraction;
...
myFraction = (Fraction *) myNumber;
```

转换的结果被赋给 Fraction 变量 myFraction。

## 赋值运算符

Objective-C 语言允许你使用以下通用格式将算术运算符与赋值运算符结合：

```
op=
```

在这种格式中，op 可以是任何算术运算符，包括 +、-、*、/ 或 %。此外，op 还可以是任何用于移位和掩码的位运算符，将在后面讨论。

考虑以下语句：

```
count += 10;
```

所谓“加等”运算符 += 的作用是将运算符右侧的表达式加到运算符左侧的表达式，并将结果存回运算符左侧的变量。因此，前面的语句等效于以下语句：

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

它将 a 除以等号右侧的任何内容（或 b 和 c 的和），并将结果存储在 a 中。加法首先执行，因为加法运算符的优先级高于赋值运算符。事实上，除了逗号运算符之外，所有运算符的优先级都高于赋值运算符，而所有赋值运算符的优先级都相同。

在这种情况下，该表达式与以下表达式相同：

```
a = a / (b + c)
```

使用赋值运算符的动机有三方面。首先，程序语句更容易编写，因为运算符左侧的内容不需要在右侧重复。其次，生成的表达式通常更易读。第三，使用这些运算符可以使程序执行速度更快，因为编译器有时可以生成更少的代码来求值表达式。

## 计算器类

现在是时候定义一个新类了。我们将创建一个 Calculator 类，它是一个简单的四则运算计算器，可用于加、乘、减和除数字。与普通计算器类似，这个计算器必须跟踪运行总数，通常称为累加器。因此，方法必须允许你将累加器设置为特定值、清除它（或将其设置为零），并在完成时检索其值。程序 4.6 包含新类定义和一个测试程序，供你试用计算器。

### 程序 4.6

```
// Implement a Calculator class
#import <Foundation/Foundation.h>
@interface Calculator: NSObject
{
    double accumulator;
}
// accumulator methods
- (void) setAccumulator: (double) value;
- (void) clear;
- (double) accumulator;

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
    Calculator *deskCalc = [[Calculator alloc] init];

    [deskCalc setAccumulator: 100.0];
    [deskCalc add: 200.0];
    [deskCalc divide: 15.0];
    [deskCalc subtract: 10.0];
    [deskCalc multiply: 5.0];
    NSLog(@"The result is %g", [deskCalc accumulator]);

    [deskCalc release];
    [pool drain];
    return 0;
}
```

## 程序 4.6 输出

结果是 50

Calculator 类只有一个实例变量，一个 double 值，用于保存累加器的值。方法定义本身非常简单。注意调用 multiply 方法的消息：

```
[deskCalc multiply: 5];
```

方法的参数是一个整数，但该方法期望一个 double。这里不会出现问题，因为传递给方法的数值参数会自动转换以匹配预期的类型。multiply: 期望一个 double，因此在调用函数时，整数值 5 会自动转换为双精度浮点值。尽管会发生这种自动转换，但在调用方法时提供正确的参数类型是更好的编程实践。

请注意，与 Fraction 类不同，在 Fraction 类中你可能会处理许多不同的分数，而在程序中你可能只想使用一个 Calculator 对象。然而，定义一个新类以便于处理这个对象仍然是有意义的。某个时候，你可能想为计算器添加图形前端，以便用户可以实际点击屏幕上的按钮，例如你可能已在系统或手机上安装的计算器应用程序。

我们将在第 10 章“更多关于变量和数据类型”中更多地讨论数据类型转换和位操作。

在接下来的几个练习中，你会发现，定义计算器类的一个额外好处在于易于扩展。

## 练习

- 1. 以下哪些是无效常量？为什么？

| 123.456 | 0x10.5 | 0X0G1 |
| --- | --- | --- |
| 0001 | 0xFFFFFF | 1231 |
| 0xAb05 | 0L | -597.25 |
| 123.5e2 | .001 | +12 |
| 98.6F | 98.7U | 17777s |
| 0996 | -.12E-12 | 07777 |
| 1234uL | 1.2F-e7 | 15,000 |
| 1.234L | 197u | 100U |
| 0XABCDEFL | 0xabcu | +123 |





- 2. 编写一个程序，使用以下公式将 27° 从华氏度 (F) 转换为摄氏度 (C)：
C = (F - 32) / 1.8

请注意，执行此计算不需要定义类。仅对表达式求值即可。

- 3. 你预期以下程序会输出什么？

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    char c, d;
    c = 'd';
    d = c;
    NSLog (@"%c %c", d);
    [pool drain];
    return 0;
}
```

- 4. 编写一个程序来计算这里所示的多项式（要计算指数，只需进行直接乘法——Objective-C 中没有幂运算符）：

```
3x^3 - 5x^2 + 6
for x = 2.55
```

- 5. 编写一个程序来计算以下表达式并显示结果（请记住使用指数格式显示结果）：

```
(3.31 x 10^-8 + 2.01 x 10^-) / (7.16 x 10^-6 + 2.01 x 10^8)
```

- 6. 复数是包含两个分量的数：实部和虚部。如果 a 是实部，b 是虚部，则使用此表示法来表示该数：

```
a + b i
```

编写一个 Objective-C 程序，定义一个名为 Complex 的新类。遵循 Fraction 类确立的范式，为新类定义以下方法：

- - (void) setReal: (double) a;
- - (void) setImaginary: (double) b;
- - (void) print; // 按 a + bi 格式显示
- - (double) real;
- - (double) imaginary;

编写一个测试程序来测试你的新类和方法。

- 7. 假设你正在开发一个用于操作图形对象的例程库。首先定义一个名为 Rectangle 的新类。目前，只需跟踪矩形的宽度和高度。开发方法来设置矩形的宽度和高度，检索这些值，并计算矩形的面积和周长。假设这些矩形对象描述的是积分网格（如计算机屏幕）上的矩形。在这种情况下，假设矩形的宽度和高度是整数值。

```
@interface Rectangle : NSObject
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

- 8. 程序 4.6 中的 add、subtract、multiply 和 divide 方法不返回值。修改这些方法，使其在执行计算后返回累加器的值。测试新方法。

- 9. 完成练习 8 后，向 Calculator 类添加以下方法并测试它们：
- - (double) changeSign; // 改变累加器的符号
- - (double) reciprocal; // 1/累加器
- - (double) xSquared; // 累加器的平方

- 10. 为程序 4.6 中的 Calculator 类添加内存功能。实现以下方法声明并测试它们：
- - (double) memoryClear; // 清除内存
- - (double) memoryStore; // 将内存设置为累加器
- - (double) memoryRecall; // 将累加器设置为内存
- - (double) memoryAdd: (double) value; // 将值添加到内存中
- - (double) memorySubtract: (double) value; // 从内存中减去值

最后两个方法除了执行指定的内存操作外，还会设置累加器。所有方法都应返回累加器的值。

# 程序循环

在 Objective-C 中，可以通过多种方式反复执行一段代码。这些循环功能是本章的主题，包括以下内容：

- `for` 语句
- `while` 语句
- `do` 语句

我们从一个简单的例子开始：计数数字。

如果将 15 颗弹珠排列成三角形，你会得到一个可能看起来像图 5.1 这样的排列。

![](img/5fde706c2403471710635b881cbb8ab4_87_0.png)

图 5.1 三角形排列示例

三角形的第一行包含一颗弹珠，第二行包含两颗弹珠，依此类推。一般来说，形成包含 n 行的三角形所需的弹珠数量将是 1 到 n 的整数之和。这个和被称为三角数。

如果从 1 开始，第四个三角数将是连续整数 1–4（1 + 2 + 3 + 4）的和，即 10。

假设你想编写一个程序来计算并显示第八个三角数的值。显然，你可以轻松地在脑海中计算出这个数字，但为了讨论起见，让我们假设你想用 Objective-C 编写一个程序来执行此任务。程序 5.1 说明了这样的程序。

## 程序 5.1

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

## 程序 5.1 输出

第八个三角数是 36

程序 5.1 的技术对于计算相对较小的三角数效果很好，但如果你需要找到第 200 个三角数的值，例如，会发生什么呢？显然，修改程序 5.1 以显式相加 1 到 200 的所有整数将是一项乏味的工作。幸运的是，有一种更简单的方法。

计算机的基本属性之一是其重复执行一组语句的能力。这些循环功能使程序员能够开发包含重复过程的简洁程序，否则这些过程可能需要数千甚至数百万条程序语句才能执行。Objective-C 语言包含三个用于程序循环的程序语句。

## for 语句

让我们看看一个使用 for 语句的程序。程序 5.2 的目的是计算第 200 个三角数。看看你能否确定 for 语句的工作原理。

## 程序 5.2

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

## 程序 5.2 输出

第 200 个三角数是 20100

程序 5.2 需要一些解释。计算第 200 个三角数所采用的方法实际上与前一程序中计算第 8 个三角数所用的方法相同：对 1 到 200 的整数求和。

在到达 for 语句之前，变量 triangularNumber 被设置为 0。一般来说，在程序中使用变量之前，需要将所有变量初始化为某个值（就像对象一样）。正如你稍后将学到的，某些类型的变量会被赋予默认初始值，但最好不要依赖这一点，你仍然应该设置它们。

for 语句使你可以避免显式编写 1 到 200 的每个整数。从某种意义上说，此语句会为你生成这些数字。

for 语句的一般形式如下：

```
for ( init_expression; loop_condition; loop_expression )
    program statement
```

括号内的三个表达式——初始化表达式、循环条件和循环表达式——为程序循环设置环境。紧随其后的程序语句（当然以分号结尾）可以是任何有效的 Objective-C 程序语句，并构成循环体。该语句将执行 for 语句中设置的参数所指定的次数。

for 语句的第一个组件（标记为初始化表达式）用于在循环开始前设置初始值。在程序 5.2 中，for 语句的这部分用于将 n 的初始值设置为 1。如你所见，赋值是表达式的一种有效形式。

for 语句的第二个组件指定循环继续所需的条件。换句话说，只要满足此条件，循环就会继续。再次参考程序 5.2，for 语句的循环条件由以下关系表达式指定：

```
n <= 200
```

此表达式可读作“n 小于或等于 200”。“小于或等于”运算符（即小于字符 [<] 后紧跟等号 [=]）只是 Objective-C 提供的几个关系运算符之一。





编程语言。这些运算符用于测试特定条件。如果条件满足，测试的答案是 yes（或“true”）；如果条件不满足，则是 no（或“false”）。

表 5.1 列出了 Objective-C 中可用的所有关系运算符。

## 表 5.1 关系运算符

| 运算符 | 含义 | 示例 |
| :--- | :--- | :--- |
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

这与你预期的一致。如果 a 的值小于 b + c 的值，则结果为真；否则为假。

请特别注意“等于”运算符 (==)，不要将其用法与赋值运算符 (=) 混淆。表达式

```
a == 2
```

用于测试 a 的值是否等于 2，而表达式

```
a = 2
```

则将数字 2 赋值给变量 a。

选择使用哪个关系运算符取决于所进行的特定测试，在某些情况下也取决于你的个人偏好。例如，关系表达式

```
n <= 200
```

可以等价地表示为

```
n < 201
```

回到前面的示例，构成 for 循环体的程序语句——triangularNumber += n，——会在关系测试结果为真时重复执行，在此例中，即只要 n 的值小于或等于 200 就会重复执行。该程序语句的作用是将 n 的值加到 triangularNumber 的值上。

当 loop_condition 不再满足时，程序执行将继续执行 for 循环后紧随的程序语句。在此程序中，循环终止后，执行将继续执行 NSLog 语句。

for 语句的最后一个组件包含一个表达式，该表达式在每次执行循环体后求值。在程序 5.2 中，此 loop_expression 将 1 加到 n 的值上。因此，每次将 n 的值加到 triangularNumber 的值后，n 的值都会递增 1，其取值范围从 1 到 201。

值得注意的是，n 达到的最后一个值 201 不会被加到 triangularNumber 的值中，因为一旦循环条件不再满足（或一旦 n 等于 201），循环就会立即终止。

总之，for 语句的执行过程如下：

- 1. 求值初始表达式。该表达式通常用于设置循环内使用的变量（通常称为索引变量）的初始值（例如 0 或 1）。
- 2. 求值循环条件。如果条件不满足（表达式为假），循环立即终止。执行继续执行循环后紧随的程序语句。
- 3. 执行构成循环体的程序语句。
- 4. 求值循环表达式。该表达式通常用于更改索引变量的值，通常是对其加 1 或减 1。
- 5. 返回步骤 2。

请记住，循环条件在进入循环时立即求值，在循环体执行一次之前。还请记住，不要在循环末尾的右括号后加分号，因为这会立即结束循环。

程序 5.2 在实现其最终目标的过程中实际上会生成前 200 个三角数，因此生成这些数的表格可能很不错。不过，为了节省空间，让我们假设你只想打印前 10 个三角数的表格。程序 5.3 完成此任务。

## 程序 5.3

```
// Program to generate a table of triangular numbers
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int n, triangularNumber;
NSLog (@"TABLE OF TRIANGULAR NUMBERS");
NSLog (@" n   Sum from 1 to n");
NSLog (@"---   -------------");

triangularNumber = 0;

for ( n = 1; n <= 10; ++n )
{
    triangularNumber += n;
    NSLog (@"%i   %i", n, triangularNumber);
}

[pool drain];
return 0;
}
```

## 程序 5.3 输出

| n | 1 到 n 的累加和 |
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

在程序 5.3 中，前三个 NSLog 语句的目的只是提供一个通用标题并标记输出的列。

显示适当的标题后，程序计算前 10 个三角数。变量 n 用于计算当前正在求其 1 到 n 之和的数字，变量 triangularNumber 用于存储三角数 n 的值。

for 语句的执行始于将变量 n 的值设置为 1。如前所述，for 语句后紧随的程序构成了程序循环体。但是，如果你想重复执行的不是单个程序语句，而是一组程序语句，该怎么办呢？可以通过将所有此类程序语句括在一对大括号内来实现。系统随后将这一组（或块）语句视为单个实体。一般来说，在 Objective-C 程序中允许使用单个语句的任何地方，都可以使用语句块，前提是记住要将块括在一对大括号内。

因此，在程序 5.3 中，将 n 加到 triangularNumber 值中的表达式以及紧随其后的 NSLog 语句共同构成了程序循环体。请特别注意程序语句的缩进方式。乍一看，你可以轻松确定哪些语句属于 for 循环。你还应该注意，程序员使用不同的编码风格；有些人喜欢以这种方式编写循环：

```
for ( n = 1; n <= 10; ++n )
{
    triangularNumber += n;
    NSLog (@" %i %i", n, triangularNumber);
}
```

在此处，左大括号放在 for 之后的下一行。这纯粹是个人偏好问题，对程序没有影响。

下一个三角数通过将 n 的值加到前一个三角数上来计算。第一次执行 for 循环时，前一个三角数为 0，因此当 n 等于 1 时，triangularNumber 的新值就是 n 的值，即 1。然后显示 n 和 triangularNumber 的值，在格式字符串中插入适当数量的空格，以确保两个变量的值在相应的列标题下对齐。

由于循环体现已执行，接下来会求值循环表达式。然而，此 for 语句中的表达式看起来有点奇怪。你肯定是打错了字，本想插入 n = n + 1，而不是这个看起来古怪的表达式：

```
++n
```

但是 ++n 实际上是一个完全有效的 Objective-C 表达式。它在 Objective-C 编程语言中引入了一个新的（且相当独特）运算符：自增运算符。双加号（即自增运算符）的功能是向其操作数加 1。在程序中，加 1 是如此常见的操作，以至于专门为此目的创建了一个特殊运算符。因此，表达式 ++n 等价于表达式 n = n + 1。乍一看，n = n + 1 可能更易读，但你很快就会习惯此运算符的功能，甚至学会欣赏其简洁性。

当然，任何提供用于加 1 的自增运算符的编程语言，如果没有相应的用于减 1 的运算符，都是不完整的。如你所料，此运算符的名称是自减运算符，并以双减号为符号。因此，Objective-C 中读作

```
bean_counter = bean_counter - 1
```

的表达式，可以使用自减运算符等价地表示为：

```
--bean_counter
```

有些程序员喜欢将 ++ 或 -- 放在变量名之后，例如 n++ 或 bean_counter--。在所示的 for 语句示例中，这是个人偏好问题。但是，如你将在第 13 章“Underlying C Language”中了解到的，


功能，”运算符的前置或后置特性在更复杂的表达式中确实会起作用。

你可能已经注意到，程序5.3输出的最后一行没有对齐。

你可以通过用以下NSLog语句替换程序5.3中的相应语句来纠正这个小烦恼：

```
NSLog(@"%2i %i", n, triangularNumber);
```

要验证此更改是否解决了问题，以下是修改后的程序（称为程序5.3A）的输出。

## 程序 5.3A 输出

| n | 1到n的和 |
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

对NSLog语句所做的主要更改是包含字段宽度说明。字符%2i不仅告诉NSLog例程你想在该特定点显示一个整数的值，还告诉它要显示的整数在显示中应至少占用两列。任何通常占用少于两列的整数（即整数0–9）都将带有一个前导空格显示。这称为右对齐。

因此，通过使用%2i的字段宽度说明，你保证至少将使用两列来显示n的值；你还确保triangularNumber的值将对齐。

## 键盘输入

程序5.2仅计算第200个三角数，除此之外什么也不做。如果你想改为计算第50个或第100个三角数怎么办？好吧，如果是这种情况，你将不得不修改程序，使for循环执行正确的次数。你还将不得不更改NSLog语句以显示正确的消息。

一个更简单的解决方案可能是以某种方式让程序询问你想要计算哪个三角数。然后，在你给出答案后，程序可以计算所需的三角数。你可以通过使用一个名为scanf的例程来实现这样的解决方案。

scanf例程在概念上与NSLog例程相似。而NSLog例程用于显示值，scanf例程的目的是使程序员能够将值键入程序。当然，如果你正在编写使用图形用户界面（UI）的Objective-C程序，例如Cocoa或iOS应用程序，那么你在程序中很可能根本不会使用NSLog或scanf。

程序5.4询问用户应该计算哪个三角数，计算该数字，然后显示结果。

## 程序 5.4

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

    NSLog ("Triangular number %i is %i\n", number, triangularNumber);

    [pool drain];
    return 0;
}
```

在以下程序输出中，用户键入的数字（100）设置为粗体，以将其与程序显示的输出区分开来。

## 程序 5.4 输出

```
What triangular number do you want?
100
Triangular number 100 is 5050
```

根据输出，用户键入了数字100。然后程序计算了第100个三角数，并在终端上显示了结果5050。例如，如果用户想要计算那些特定的三角数，他或她同样可以轻松地键入数字10或30。

程序5.4中的第一个NSLog语句用于提示用户键入一个数字。当然，提醒用户你想要输入什么总是很好的。消息打印后，将调用scanf例程。传递给scanf的第一个参数是格式字符串，它不以@字符开头。与NSLog不同，NSLog的第一个参数始终是NSString对象，传递给scanf的第一个参数是C样式字符串。如前文所述，C样式字符串前面没有@字符。

格式字符串告诉scanf要从控制台（或终端窗口，如果你使用终端应用程序编译程序）读取哪些类型的值。与NSLog一样，%i字符用于指定整数值。

传递给scanf例程的第二个参数指定存储用户键入的值的位置。在这种情况下，变量number前面的&字符是必要的。我们不是提供变量number的值，而是指定我们希望存储输入值的位置。现在不用担心这个。当我们在第13章讨论指针时，将详细讨论这个字符，它实际上是一个运算符。

根据前面的讨论，你现在可以看到，程序5.4中的scanf调用指定要读取一个整数值并将其存储到变量number中。这个值表示用户想要计算的特定三角数。

在用户键入这个数字（并按下键盘上的Enter键以表明数字输入完成）后，程序计算所请求的三角数。这与程序5.2的做法相同；唯一的区别是，不再使用200作为限制，而是使用number作为限制。

注意
按下带有数字小键盘的键盘上的Enter键可能不会导致你输入的数字被发送到程序。请改用键盘上的Return键。

## 嵌套for循环

程序5.4让用户可以灵活地让程序计算任何所需的三角数。但是，假设用户有一个包含五个三角数的列表需要计算？在这种情况下，用户可以简单地执行五次程序，每次键入列表中要计算的下一个三角数。

实现相同目标的另一种方法，就学习Objective-C而言，是一种更有趣的方法，即让程序处理这种情况。最好的方法是在程序中插入一个循环，以重复整个计算系列五次。你可以使用for语句来设置这样的循环。程序5.5及其相关输出说明了这种技术。

## 程序 5.5

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int n, number, triangularNumber, counter;

    for ( counter = 1; counter <= 5; ++counter ) {
        NSLog (@"What triangular number do you want?");
        scanf ("%i", &number);
        triangularNumber = 0;
        for ( n = 1; n <= number; ++n )
            triangularNumber += n;
    }
    NSLog (@"Triangular number %i is %i", number, triangularNumber);
    [pool drain];
    return 0;
}
```

## 程序 5.5 输出

你想要计算哪个三角数？
12
三角数12是78
你想要计算哪个三角数？
25
三角数25是325
你想要计算哪个三角数？
50
三角数50是1275
你想要计算哪个三角数？
75
三角数75是2850
你想要计算哪个三角数？
83
三角数83是3486

该程序由两个级别的for语句组成。最外层的for语句如下：

```
for ( counter = 1; counter <= 5; ++counter )
```

这指定程序循环将精确执行五次。counter的值最初设置为1，并以1递增，直到它不再小于或等于5（换句话说，直到它达到6）。

与之前的程序示例不同，变量counter在程序的其他任何地方都没有使用。它的功能仅作为for语句中的循环计数器。尽管如此，因为它是一个变量，你必须在程序中声明它。

程序循环实际上由所有剩余的程序语句组成，如大括号所示。如果你将此程序概念化如下，你可能更容易理解该程序的运行方式：

```
For 5 times
{
 Get the number from the user.
```


```
Calculate the requested triangular number.
Display the results.
}
```

前文中提到的“计算所需的三角数”循环部分，实际上包括将变量 triangularNumber 的值设置为 0，以及计算三角数的 for 循环。因此，一个 for 语句实际上包含在另一个 for 语句中。在 Objective-C 中这是完全有效的，嵌套可以继续到任何所需的层级。

在处理更复杂的程序结构（例如嵌套 for 语句）时，正确使用缩进变得更加关键。乍一看，你可以轻松确定哪些语句包含在每个 for 语句中。

## for 循环变体

在结束对 for 循环的讨论之前，我们应该提及在构建此循环时允许的一些语法变体。编写 for 循环时，你可能会发现希望在循环开始前初始化多个变量，或者希望在每次循环中求值多个表达式。你可以在 for 循环的任何字段中包含多个表达式，只要用逗号分隔这些表达式即可。例如，以下 for 语句开头：

```
for ( i = 0, j = 0; i < 10; ++i )
```

...

在循环开始前，i 的值被设置为 0，j 的值也被设置为 0。两个表达式 i = 0 和 j = 0 之间用逗号分隔，且这两个表达式都被视为循环 init_expression 字段的一部分。另一个例子是，以下 for 循环开始于

```
for ( i = 0, j = 100; i < 10; ++i, j -= 10 )
```

...

它设置了两个索引变量：i 和 j，在循环开始前分别初始化为 0 和 100。每次循环体执行后，i 的值递增 1，j 的值递减 10。

正如你可能需要在 for 语句的特定字段中包含多个表达式一样，你也可能需要从语句中省略一个或多个字段。只需省略所需的字段，并用分号标记其位置即可。for 语句中省略字段最常见的情况是不需要求值任何初始表达式。在这种情况下，你可以将 init_expression 字段留空，只要仍然包含分号即可：

```
for ( ; j != 100; ++j )
```

...

如果在进入循环前 j 已经被设置为某个初始值，则可能会使用此语句。

省略 looping_condition 字段的 for 循环实际上会设置一个无限循环——即理论上将永远执行的循环。只要使用其他方式退出循环（例如执行 return、break 或 goto 语句，如本书后面所述），就可以使用此类循环。

你还可以在 for 循环内的初始表达式中定义变量。这与我们过去定义变量的常规方式相同。例如，以下方式可用于设置一个 for 循环，其中整数变量 counter 既被定义又被初始化为值 1：

```
for ( int counter = 1; counter <= 5; ++counter )
```

变量 counter 仅在 for 循环执行期间可用（它被称为局部变量），无法在循环外部访问。

最后一个 for 循环变体，即用于对对象集合执行所谓快速枚举的方法，将在第 15 章“数字、字符串和集合”中详细介绍。

## while 语句

while 语句进一步扩展了 Objective-C 语言的循环功能。此常用结构的语法如下：

```
while ( expression ) program statement
```

括号内指定的表达式将被求值。如果表达式求值结果为 true，则立即执行紧随其后的程序语句。执行该语句（或若用花括号括起来的多个语句）后，expression 会再次求值。如果求值结果为 true，则再次执行该程序语句。此过程持续进行，直到 expression 最终求值为 false，此时循环终止。程序随后继续执行紧随 program statement 之后的语句。

作为其用法示例，以下程序设置了一个 while 循环，该循环仅从 1 计数到 5。

## 程序 5.6

```
// This program introduces the while statement

#import <Foundation/Foundation.h>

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

## 程序 5.6 输出

```
1
2
3
4
5
```

程序最初将 count 的值设置为 1；然后开始执行 while 循环。因为 count 的值小于或等于 5，所以执行紧随其后的语句。花括号将 NSLog 语句和递增 count 的语句都定义为 while 循环的循环体。从程序输出可以看出，此循环执行五次，或直到 count 的值达到 5。

你可能已经从这个程序中意识到，可以使用 for 语句轻松完成相同的任务。事实上，for 语句始终可以翻译成等效的 while 语句，反之亦然。例如，一般的 for 语句

```
for ( init_expression; loop_condition; loop_expression ) program statement
```

可以等价地表示为 while 语句的形式，如下所示：

```
init_expression;
while ( loop_condition )
{
 program statement
 loop_expression;
}
```

当你熟悉 while 语句的使用后，将更好地了解在什么情况下使用 while 语句更合理，以及在什么情况下应使用 for 语句。一般来说，执行预定次数的循环非常适合实现为 for 语句。另外，如果初始表达式、循环表达式和循环条件都涉及同一个变量，那么 for 语句可能是正确的选择。

下一个程序提供了 while 语句的另一个示例。该程序计算两个整数值的最大公约数。两个整数的最大公约数（此后我们将其缩写为 gcd）是能整除这两个整数的最大整数值。例如，10 和 15 的 gcd 是 5，因为 5 是能同时整除 10 和 15 的最大整数。

可用于求解两个任意整数最大公约数的过程或算法，基于欧几里得在公元前 300 年左右最初开发的方法。其可表述如下：

- 问题：求两个非负整数 u 和 v 的最大公约数。
- 步骤 1：如果 v 等于 0，则完成，最大公约数等于 u。
- 步骤 2：计算 temp = u % v，u = v，v = temp，并返回步骤 1。

无需关心上述算法的具体工作原理——只需深信不疑即可。我们在这里更关注开发一个求最大公约数的程序，而非分析算法的工作原理。

在将求最大公约数问题的解决方案用算法表达后，开发计算机程序就变得简单得多。对算法步骤的分析表明，只要 v 的值不等于 0，步骤 2 就会重复执行。这一认识促使使用 while 语句在 Objective-C 中自然地实现该算法。

程序 5.7 求解用户输入的两个非负整数值的最大公约数。

## 程序 5.7

```
// Find the greatest common divisor of two nonnegative integers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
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

## 程序 5.7 输出

```
Please type in two nonnegative integers.
150 35
Their greatest common divisor is 5
```





## 程序 5.7A 输出（重运行）

```
Please type in two nonnegative integers.
1026 540
Their greatest common divisor is 54
```

两个整数值输入并存储在变量 u 和 v 中（使用 %u 格式字符读取无符号整数值）后，程序进入 while 循环来计算它们的最大公约数。退出 while 循环后，表示 v 和 u 原始值的最大公约数的 u 的值将伴随适当消息显示。

你将在第 7 章中再次使用查找最大公约数的算法，届时你将回到处理分数的工作。在那里，你将使用该算法将分数化简为最简形式。

为了说明 while 语句的使用的下一个程序，让我们考虑从终端输入的整数的数字反转任务。例如，如果用户输入数字 1234，程序应反转该数字的数字并显示结果 4321。

> 注意
> 
> 使用 NSLog 调用会导致每个数字在输出的单独行上显示。熟悉 printf 函数的 C 程序员可以改用该例程，使数字连续显示。

要编写这样的程序，你首先必须想出一个完成所述任务的算法。通常，分析你自己解决问题的方法会得出一个算法。对于反转数字数字的任务，解决方案可以简单地陈述为“从右到左依次读取数字的数字。”你可以通过开发一个过程来依次隔离或提取数字的每个数字（从最右边的数字开始），让计算机程序依次读取数字的数字。提取的数字随后可以作为反转数字的下一个数字在终端上显示。

你可以通过取整数除以 10 后的余数来从整数中提取最右边的数字。例如，1234 % 10 给出值 4，即 1234 的最右边的数字，也是反转数字的第一个数字。（记住，模运算符给出一个整数除以另一个整数的余数。）如果你先将数字除以 10，并牢记整数除法的工作方式，则可以使用相同的过程获取数字的下一个数字。因此，1234 / 10 给出结果 123，而 123 % 10 给出 3，即反转数字的下一个数字。

你可以继续此过程，直到提取了最后一个数字。在一般情况下，当最后一次整数除以 10 的结果为 0 时，你知道数字的最后一个数字已被提取。

程序 5.8 提示用户输入一个数字，然后继续从该数字的最右边数字到最左边数字显示数字。

## 程序 5.8

```
// Program to reverse the digits of a number

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int number, right_digit;

    NSLog (@"Enter your number.");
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

## do 语句

本章迄今讨论的两个循环结构都在循环执行前测试条件。因此，如果条件不满足，循环体可能永远不会执行。在开发程序时，你有时希望在循环结束时而不是开始时进行测试。自然，Objective-C 语言提供了一种特殊的语言结构来处理这种情况，称为 do 语句。该语句的语法如下：

```
do
    program statement
while ( expression );
```

do 语句的执行过程如下：首先执行程序语句。接下来，计算括号内的表达式。如果计算表达式的结果为 true，则循环继续，程序语句再次执行。只要 *表达式* 的计算结果继续为 true，就会重复执行程序 *语句*。当表达式的计算结果为 false 时，循环终止，程序中的下一条语句按正常顺序执行。

do 语句只是 while 语句的一种置换，循环条件放在循环末尾而不是开头。

程序 5.8 使用 while 语句来反转数字的数字。回到该程序，尝试确定如果用户输入 0 而不是 13579 会发生什么。while 语句的循环永远不会执行，输出中将不会显示任何内容。如果你使用 do 语句而不是 while 语句，你可以确保程序循环至少执行一次，从而在所有情况下都保证至少显示一个数字。程序 5.9 说明了 do 语句的使用。

## 程序 5.9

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

## 程序 5.9 输出

```
Enter your number.
135
5
3
1
```

## 程序 5.9A 输出（重运行）

```
Enter your number.
0
0
```

从程序的输出可以看出，当将 0 输入程序时，程序正确显示数字 0。

## break 语句

有时在执行循环时，你希望一旦发生某个条件就立即离开循环——例如，也许你检测到错误条件或在数据列表中找到了要查找的数据。你可以为此目的使用 break 语句。执行 break 语句会导致程序立即退出它正在执行的循环，无论是 for、while 还是 do 循环。循环中的后续语句被跳过，循环执行终止。执行继续执行循环后面的任何语句。

如果在一组嵌套循环中执行 break，则仅终止执行 break 的最内层循环。

break 语句的格式只是关键字 break 后跟一个分号，如下所示：

```
break;
```

## continue 语句

continue 语句类似于 break 语句，只不过它不会导致循环终止。在执行 continue 语句的点上，continue 语句之后直到循环结束的任何语句都被跳过。循环的执行否则照常继续。

continue 语句最常用于根据某些条件绕过循环内的一组语句，但否则继续执行循环。continue 语句的格式如下：

```
continue;
```

在你非常熟悉编写程序循环并优雅地退出它们之前，不要使用 break 或 continue 语句。这些语句太容易被滥用，并可能导致难以跟踪的程序。

## 摘要

现在你已经熟悉 Objective-C 语言提供的所有基本循环结构，你准备好学习另一类语言语句，它使你能够在程序执行期间做出决策。下一章将详细描述这些决策功能。

## 练习

- 1. 编写一个程序来生成并显示 n 和 n² 的表格，n 的整数值范围从 1 到 10。确保打印适当的列标题。

- 2. 三角数也可以通过以下公式为任何整数值 n 生成：

  triangularNumber = n (n + 1) / 2

  例如，第 10 个三角数 55 可以通过将 10 作为 n 的值代入前面的公式来计算。编写一个程序，使用前面的公式生成三角数表。让程序生成 5 到 50 之间的每第五个三角数（即，5, 15, 10, ..., 50）。

- 3. 整数 n 的阶乘，写作 n!，是连续整数 1 到 n 的乘积。例如，5 的阶乘计算如下：

  5! = 5 x 4 x 3 x 2 x 1 = 120

  编写一个程序来生成并打印前 10 个阶乘的表格。

- 4. 字段宽度规范前面的减号会导致字段左对齐显示。将以下 NSLog 语句替换为程序 5.3 中的相应语句，运行程序，并比较两个程序产生的输出：

```
NSLog (@"%2i %i", n, triangularNumber);
```





5. 程序 5.5 只允许用户输入五个不同的数字。修改该程序，使用户可以输入要计算的三角数的个数。

6. 重写程序 5.2 到 5.5，将所有 for 语句的使用替换为等效的 while 语句。运行每个程序以验证两个版本是否相同。

7. 如果在程序 5.8 中输入一个负数会发生什么？试试看。

8. 编写一个程序，计算整数各位数字之和。例如，数字 2155 的各位数字之和为 2 + 1 + 5 + 5，即 13。程序应接受用户输入的任意整数。

本页故意留空

# 做出决策

任何编程语言的一个基本特性是其做出决策的能力。在执行循环语句以确定何时终止循环时，会进行决策。Objective-C 编程语言还提供了几种其他决策构造，本章将介绍这些构造：

- The if 语句
- The switch 语句
- 条件运算符

## The if 语句

Objective-C 编程语言以一种称为 `if` 语句的语言构造形式提供了通用的决策能力。该语句的一般格式如下所示：

```
if ( expression )
    program statement
```

想象一下，你可以将诸如“如果不下雨，那么我将去游泳”这样的语句翻译成 Objective-C 语言。使用前面的 `if` 语句格式，这在 Objective-C 中可能会“写成”如下形式：

```
if ( it is not raining )
    I will go swimming
```

The `if` 语句用于根据指定条件规定程序语句（或若用大括号括起来的多条语句）的执行。如果不下雨，我将去游泳。同样，在程序语句中

```
if ( count > MAXIMUM_SONGS )
    [playlist maxExceeded];
```

The `maxExceeded` 消息 _仅_ 在 `count` 的值大于 `MAXIMUM_SONGS` 的值时才发送给 `playlist`；否则，它将被忽略。

### 程序 6.1

```
// Calculate the absolute value of an integer

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int number;

    NSLog (@"Type in your number: ");
    scanf ("%i", &number);

    if ( number < 0 )
        number = -number;

    NSLog (@"The absolute value is %i", number);

    [pool drain];
    return 0;
}
```

### 程序 6.1 输出

```
Type in your number:
-100
The absolute value is 100
```

### 程序 6.1 输出（重新运行）

```
Type in your number:
2000
The absolute value is 2000
```

该程序运行了两次以验证其运行正常。当然，可能需要多运行几次程序以获得更高的信心，从而确保它确实工作正确，但至少你知道已经检查了程序决策的两种可能结果。

在向用户显示消息并将输入的整数值存储在 number 中后，程序测试 number 的值以查看它是否小于零。如果是，则执行以下程序语句，该语句对 number 的值取反。如果 number 的值不小于零，则自动跳过此程序语句。（如果它已经是正数，你不希望对其取反。）然后程序显示 number 的绝对值，程序执行结束。

让我们看看另一个使用 if 语句的程序。我们将为 Fraction 类添加一个名为 convertToNum 的方法。该方法将提供以实数表示的分数的值。换句话说，它将分子除以分母，并将结果作为双精度值返回。因此，如果你有分数 1/2，你希望该方法返回值 0.5。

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

嗯，不完全是。按目前定义，这个方法实际上有两个严重问题。你能发现它们吗？第一个问题与算术转换有关。回想一下，numerator 和 denominator 都是整数实例变量。那么，当你除以两个整数时会发生什么？没错，这是整数除法！如果你想转换分数 1/2，之前的代码会给你零！这很容易通过使用类型转换运算符在除法进行之前将一个或两个操作数转换为浮点值来纠正：

```
(double) numerator / denominator
```

回想一下，该运算符的优先级相对较高，在除法发生之前，numerator 的值首先被转换为 double。此外，你不需要转换 denominator，因为算术转换规则会为你处理这一点。

此方法的第二个问题是，你应该检查除以零的情况（你应该始终检查这一点！）。调用此方法的人可能无意中忘记设置分数的分母，或者可能将分数的分母设置为零，你不希望程序异常终止。

convertToNum 方法的修改版本如下所示：

```
-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}
```

我们决定，如果分数的分母为零，则返回特殊值 NAN（代表 Not a Number）。该符号在名为 math.h 的系统头文件中定义，该头文件会自动导入到你的程序中。

让我们在程序 6.2 中使用这个新方法。

### 程序 6.2

```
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
    NSLog (@"%i / %i", numerator, denominator);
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
        return NAN;
}
@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];
    [aFraction setNumerator: 1]; // last fraction is 1/4
    [aFraction setDenominator: 4];
    [aFraction print];
    NSLog (@" = ");
    NSLog (@"%g", [aFraction convertToNum]);
    [bFraction print]; // never assigned a value
    NSLog (@" = ");
    NSLog (@"%g", [bFraction convertToNum]);
    [aFraction release];
    [bFraction release];
    [pool drain];
    return 0;
}
```

| 程序 6.2 输出 |
| --- |
| 1 / 4 |
| = |
| 0.25 |
| 0 / 0 |
| = |
| nan |

将 aFraction 设置为 1/4 后，程序使用 convertToNum 方法将分数转换为小数值。然后将该值显示为 0.25。

在第二种情况下，bFraction 的值没有显式设置，因此其分子和分母被初始化为零，这是实例变量的默认值。这解释了 print 方法的结果。它还导致 convertToNum 方法内部的 if 语句返回值 NAN，你会注意到 NSLog 实际上将其显示为 nan。

## The if-else 构造

如果有人问你某个特定数字是偶数还是奇数，你很可能会通过检查该数字的最后一位来判断。如果该数字是 0、2、4、6 或 8，你会很容易地说明该数字是偶数。否则，你会声称该数字是奇数。

计算机确定某个特定数字是偶数还是奇数的更简单方法，不是通过检查该数字的最后一位是否为 0、2、4、6 或 8，而是简单地确定该数字是否能被 2 整除。如果是，则该数字是偶数；否则，它是奇数。





你已经看到，模运算符 % 用于计算一个整数除以另一个整数的余数。这使得它成为判断一个整数是否能被 2 整除的理想运算符。如果除以 2 后的余数为 0，则它是偶数；否则，它是奇数。

现在让我们编写一个程序，判断用户输入的整数值是偶数还是奇数，并在终端显示相应的消息——参见程序 6.3。

## 程序 6.3

```
// Program to determine if a number is even or odd

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int  number_to_test, remainder;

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

## 程序 6.3 输出

请输入要测试的数字：
2455
该数字是奇数。

## 程序 6.3 输出（重新运行）

请输入要测试的数字：
1210
该数字是偶数。

输入数字后，计算除以 2 后的余数。第一个 if 语句测试该余数的值，看它是否等于零。如果是，则显示消息“The number is even.”。

第二个 if 语句测试余数，看它是否不等于零，如果是，则显示一条声明该数字是奇数的消息。

每当第一个 if 语句成功时，第二个必须失败，反之亦然。如果你还记得本节开头关于奇偶数的讨论，我们说过，如果一个数能被 2 整除，则它是偶数；否则，它是奇数。

在编写程序时，这个“else”概念被频繁要求，因此提供了一种特殊结构来处理这种情况。在 Objective-C 中，这被称为 if-else，其一般格式如下：

```
if ( expression )
    program statement 1
else
    program statement 2
```

if-else 实际上只是 if 语句一般格式的扩展。如果表达式求值的结果为真，则执行紧随其后的程序语句 1；否则，执行程序语句 2。在任何一种情况下，程序语句 1 或程序语句 2 会有一个被执行，但不会两个都执行。

你可以将 if-else 语句融入之前的程序中，用一个 if-else 语句替换两个 if 语句。你会看到，这个新的程序结构实际上有助于降低程序的复杂度，并提高其可读性。

## 程序 6.4

```
// Determine if a number is even or odd (Ver. 2)

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int number_to_test, remainder;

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

## 程序 6.4 输出

请输入要测试的数字：
1234
该数字是偶数。

## 程序 6.4 输出（重新运行）

请输入要测试的数字：
6551
该数字是奇数。

不要忘记，双等号 (==) 是相等性测试，而单等号是赋值运算符。忘记这一点并在 if 语句中意外使用赋值运算符，可能会带来很多麻烦。

## 复合关系测试

在本章中，你迄今使用的 if 语句建立了两个数字之间的简单关系测试。程序 6.1 将 number 的值与零进行比较，而程序 6.2 将分数的分母与零进行比较。有时，设置更复杂的测试是可取的，甚至是必要的。例如，假设你想统计考试成绩在 70 到 79 之间（包含两端）的分数数量。在这种情况下，你希望将分数的值不仅与一个极限进行比较，而是与两个极限 70 和 79 进行比较，以确保它在指定范围内。

Objective-C 语言提供了执行这类复合关系测试所需的机制。复合关系测试只是一个或多个简单关系测试，通过逻辑 AND 或逻辑 OR 运算符连接而成。这些运算符分别由字符对 && 和 ||（两个竖线字符）表示。例如，以下 Objective-C 语句仅在 grade 的值大于等于 70 且小于等于 79 时，才会使 grades_70_to_79 的值加 1：

```
if ( grade >= 70 && grade <= 79 )
++grades_70_to_79;
```

类似地，以下语句会在 index 小于 0 或大于 99 时执行 NSLog 语句：

```
if ( index < 0 || index > 99 )
NSLog (@"Error: index out of range");
```

复合运算符可用于在 Objective-C 中形成极其复杂的表达式。Objective-C 语言赋予程序员在形成表达式时的终极灵活性，但这种灵活性往往是程序员滥用的功能。更简单的表达式几乎总是更易于阅读和调试。

在形成复合关系表达式时，请大量使用括号来帮助提高表达式的可读性，并避免因为对逻辑或表达式中运算符优先级的错误假设而惹上麻烦。（&& 运算符的优先级低于任何算术或关系运算符，但高于 || 运算符。）空格也有助于提高表达式的可读性。在 == 和 || 运算符周围加上额外的空格，可以直观地将这些运算符与它们连接的表达式区分开来。

为了说明在实际程序示例中使用复合关系测试，让我们编写一个程序来测试一年是否是闰年。我们都知道，如果一年能被 4 整除，则它是闰年。然而，你可能没有意识到，能被 100 整除的年份不是闰年，除非它也能被 400 整除。

试着思考如何为这种条件设置测试。首先，你可以计算年份除以 4、100 和 400 后的余数，并将这些值分别赋给命名适当的变量，例如 rem_4、rem_100 和 rem_400。然后，你可以测试这些余数，以确定是否满足闰年的所需条件。

如果我们重新表述之前对闰年的定义，可以说，如果一年能被 4 整除但不能被 100 整除，或者能被 400 整除，则它是闰年。停下来片刻，思考这句话，并验证它是否与之前陈述的定义等效。既然我们已用这些术语重新表述了定义，将其转换为程序语句就变成了一项相对简单的任务，如下所示：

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
if ( rem_4 == 0 && rem_100 != 0 || rem_400 == 0 )
```

如果在测试前添加一些语句来声明变量，并使用户能够从终端输入年份，你就会得到一个判断年份是否为闰年的程序，如程序 6.5 所示。

## 程序 6.5

```
// This program determines if a year is a leap year

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int year, rem_4, rem_100, rem_400;

    NSLog (@"Enter the year to be tested: ");
    scanf ("%i", &year);
```


rem_4 = year % 4;
rem_100 = year % 100;
rem_400 = year % 400;

if ( ( rem_4 == 0 && rem_100 != 0 ) || rem_400 == 0 )
    NSLog (@"It's a leap year.");
else
    NSLog (@"Nope, it's not a leap year.");

[pool drain];
return 0;
}

### 程序 6.5 输出

Enter the year to be tested:
1955
Nope, it's not a leap year.

### 程序 6.5 输出（重新运行）

Enter the year to be tested:
2000
It's a leap year.

### 程序 6.5 输出（重新运行）

Enter the year to be tested:
1800
Nope, it's not a leap year.

之前的示例使用了一年不是闰年的情况，因为它不能被 4 整除（1955），一年是闰年因为它能被 400 整除（2000），以及一年不是闰年因为它能被 100 整除但不能被 400 整除（1800）。为了完成测试用例的运行，你还应该尝试一年能被 4 整除但不能被 100 整除的情况。这留作练习由你完成。

我们提到过，Objective-C 为程序员在形成表达式时提供了极大的灵活性。例如，在前面的程序中，你不必计算中间结果 rem_4、rem_100 和 rem_400——你可以直接在 if 语句中执行计算，如下所示：

```
if ( ( year % 4 == 0 && year % 100 != 0 ) || year % 400 == 0 )
```

使用空格来分隔各个运算符仍然使前面的表达式可读。如果你决定忽略这一点并删除不必要的括号，你可能会得到一个如下所示的表达式：

```
if(year%4==0&&year%100!=0||year%400==0)
```

这个表达式完全有效，而且，信不信由你，它与紧挨着它前面显示的表达式执行完全相同。显然，那些额外的空格在很大程度上有助于我们理解复杂表达式。

## 嵌套 if 语句

在讨论 if 语句的一般格式时，我们指出，如果括号内表达式的求值结果为真，则紧随其后的语句会被执行。这个程序语句本身可以是另一个 if 语句，这是完全有效的，如下面的语句所示：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
```

如果向 chessGame 发送 isOver 消息返回的值是 NO，则执行以下语句；而这个语句又是另一个 if 语句。这个 if 语句将 whoseTurn 方法返回的值与 YOU 进行比较。如果两个值相等，则向 chessGame 对象发送 yourMove 消息。因此，yourMove 消息仅在游戏未结束且轮到你时才会发送。事实上，这个语句也可以使用复合关系等价地表述，如下所示：

```
if ( [chessGame isOver] == NO && [chessGame whoseTurn] == YOU )
    [chessGame yourMove];
```

嵌套 if 语句的一个更实际示例可能涉及向前面的示例添加一个 else 子句，如下所示：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame myMove];
```

执行此语句的过程如前所述。但是，如果游戏未结束且不是你的回合，则执行 else 子句。这会向 chessGame 发送 myMove 消息。如果游戏结束，则跳过紧随其后的整个 if 语句，包括其关联的 else 子句。

请注意，else 子句与测试 whoseTurn 方法返回值的 if 语句相关联，而不是与测试游戏是否结束的 if 语句相关联。一般规则是，else 子句始终与最后一个不包含 else 的 if 语句相关联。

你可以进一步在前面示例的最外层 if 语句中添加一个 else 子句。如果游戏结束，则执行此 else 子句：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame finish];
```

当然，即使你使用缩进来指示你认为 Objective-C 语言中语句会如何解释，也可能不总与系统实际解释语句的方式一致。例如，从前面的示例中删除第一个 `else` 子句，不会导致语句按其格式所示的方式被解释：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
else
    [chessGame finish];
```

相反，该语句将被解释如下：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
else
    [chessGame finish];
```

这是因为 `else` 子句与最后一个未被 `else` 包含的 `if` 相关联。当最内层的 `if` 不包含 `else` 但外层的 `if` 包含 `else` 时，你可以使用大括号来强制不同的关联。大括号的作用是关闭 `if` 语句。因此，下面的语句达到了预期效果：

```
if ( [chessGame isOver] == NO ) {
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
}
else
    [chessGame finish];
```

## else if 构造

你已经看到，当针对两个可能条件进行测试时——要么数字是偶数，要么是奇数；要么年份是闰年，要么不是——`else` 语句就会发挥作用。然而，你需要做出的编程决策并不总是如此非黑即白。考虑编写一个程序的任务：如果用户输入的数字小于零，则显示 -1；如果数字等于零，则显示 0；如果数字大于零，则显示 1。（这实际上就是通常所说的 _符号_ 函数的实现。）显然，在这种情况下，你必须进行三次测试来确定输入的数字是负数、零还是正数。简单的 `if`-`else` 结构在这里不起作用。当然，在这种情况下，你可以始终使用三个独立的 `if` 语句，但这个解决方案并不总是有效——尤其是当测试不是互斥的时候。

你可以通过在 else 子句中添加一个 if 语句来处理刚才描述的情况。我们提到过，else 后面跟随的语句可以是任何有效的 Objective-C 程序语句，那么为什么不能是另一个 if 呢？因此，在一般情况下，你可以编写如下内容：

```
if ( expression 1 )
    program statement 1
else if ( expression 2 )
    program statement 2
else
    program statement 3
```

这实际上将 if 语句从二值逻辑决策扩展到了三值逻辑决策。你可以继续按照刚才所示的方式向 else 子句添加 if 语句，从而有效地将决策扩展到 n 值逻辑决策。

前面的结构使用非常频繁，因此通常被称为 else if 构造，并且通常与之前所示的格式不同：

```
if ( expression 1 )
    program statement 1
else if ( expression 2 )
    program statement 2
else
    program statement 3
```

后一种格式化方法提高了语句的可读性，并清楚地表明正在进行三路决策。

下一个程序通过实现前面讨论的 sign 函数来说明 else if 构造的使用。

### 程序 6.6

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
        sign = 0;      // Must be positive
    else
        sign = 1;

    NSLog (@"Sign = %i", sign);
    [pool drain];
    return 0;
}
```

### 程序 6.6 输出

```
Please type in a number:
1121
Sign = 1
```

### 程序 6.6 输出（重新运行）

```
Please type in a number:
-158
Sign = -1
```

### 程序 6.6 输出（重新运行）

```
Please type in a number:
0
Sign = 0
```

如果输入的数字小于零，则 sign 被赋值为 -1；如果数字等于零，则 sign 被赋值为 0；否则，数字必须大于零，因此 sign 被赋值为 1。

下一个程序分析从终端输入的字符，并将其分类为字母字符（a–z 或 A–Z）、数字（0–9）或特殊字符（其他任何内容）。要从终端读取单个字符，scanf 调用中使用格式字符 %c。

### 程序 6.7

```
// This program categorizes a single character
// that is entered from the keyboard
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
char c;
NSLog (@"Enter a single character:");
scanf (" %c", &c);
if ( ( c >= 'a' && c <= 'z' ) || ( c >= 'A' && c <= 'Z' ) )
NSLog (@"It's an alphabetic character.");
else if ( c >= '0' && c <= '9' )
NSLog (@"It's a digit.");
```





```
else
    NSLog (@"It's a special character.");
    [pool drain];
    return 0;
}
```

## 程序 6.7 输出

输入一个字符：
&
这是一个特殊字符。

## 程序 6.7 输出 (重新运行)

输入一个字符：
8
这是一个数字。

## 程序 6.7 输出 (重新运行)

输入一个字符：
B
这是一个字母字符。

## 注意

如程序示例所示，在 scanf 格式字符串中的 %c 前最好加上一个空格（如 " %c"）。这会导致 scanf “跳过”输入中任何所谓的空白字符（例如换行符、回车符、制表符、换进符）。省略该空格可能导致 scanf 读入你不希望的字符。虽然在本示例中这可能不是问题，但在本章处理其他示例（包括练习）时，每当想要读取单个字符，最好牢记这一点。

读取字符后进行的第一个测试用于确定 char 变量 c 是否为字母字符。这是通过测试字符是小写字母还是大写字母来完成的。前一个测试由以下表达式完成：

```
( c >= 'a' && c <= 'z' )
```

如果 c 在字符 'a' 到 'z' 的范围内，则该表达式为真；也就是说，如果 c 是小写字母。后一个测试由以下表达式完成：

```
( c >= 'A' && c <= 'Z' )
```

如果 c 在字符 'A' 到 'Z' 的范围内，则该表达式为真；也就是说，如果 c 是大写字母。这些测试适用于以称为 ASCII 的格式在机器内部存储字符的计算机系统。

如果变量 c 是字母字符，则第一个 if 测试成功，并显示消息 "It's an alphabetic character."。如果测试失败，则执行 else if 子句。

该子句确定字符是否为数字。请注意，此测试将字符 c 与字符 '0' 和 '9' 进行比较，而不是与整数 0 和 9 进行比较。这是因为从终端读入了一个字符，而字符 '0' 到 '9' 与数字 0–9 不同。事实上，在 ASCII 中，字符 '0' 内部实际上表示为数字 48，字符 '1' 表示为数字 49，依此类推。

如果 c 是数字，则显示短语 "It's a digit."。否则，如果 c 不是字母也不是数字，则执行最终的 else 子句并在终端显示短语 "It's a special character."。程序执行则完成。

请注意，尽管此处使用 scanf 仅读取一个字符，但在键入字符后仍必须按 Return 键将输入发送到程序。一般来说，每当从终端读取数据时，程序在按下 Return 键之前都看不到行上键入的任何数据。

假设在下一个示例中，你想要编写一个允许用户键入以下形式的简单表达式的程序：

数字 运算符 数字

程序将计算表达式并在终端显示结果。你希望识别的运算符是加法、减法、乘法和除法的常规运算符。这里使用第 4 章“数据类型和表达式”中的程序 4.6 的 Calculator 类。每个表达式都将交给计算器进行计算。

以下程序使用带有许多 else if 子句的大型 if 语句来确定要执行哪个操作。

> 注意
> 最好使用标准库中名为 islower 和 isupper 的例程，从而完全避免内部表示问题。为此，请在程序中包含行 #import <ctype.h>。但是，我们在此仅为了说明目的而放置此内容。

## 程序 6.8

```
// Program to evaluate simple expressions of the form
// number operator number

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
```

```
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
```

```
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    double value1, value2;
    char operator;
    Calculator *deskCalc = [[Calculator alloc] init];

    NSLog (@"Type in your expression.");
    scanf ("%lf %c %lf", &value1, &operator, &value2);

    [deskCalc setAccumulator: value1];
    if ( operator == '+')
[deskCalc add: value2];
else if ( operator == '-' )
    [deskCalc subtract: value2];
else if ( operator == '*' )
    [deskCalc multiply: value2];
else if ( operator == '/' )
    [deskCalc divide: value2];

NSLog (@"%2.2f", [deskCalc accumulator]);
[deskCalc release];

[pool drain];
return 0;
}
```

## 程序 6.8 输出

键入你的表达式。
123.5 + 59.3
182.80

## 程序 6.8 输出 (重新运行)

键入你的表达式。
190.7 / 26
7.64

## 程序 6.8 输出 (重新运行)

键入你的表达式。
89.3 * 2.5
223.25

scanf 调用指定将三个值读入变量 value1、operator 和 value2。双精度值可以使用 %lf 格式字符读取。这是用于读取变量 value1 值的格式，value1 是表达式的第一个操作数。

接下来，你读取运算符。因为运算符是字符（'+'、'-'、'*'、'/' 或 '%'）而不是数字，所以你将其读入字符变量 operator。%c 格式字符告诉系统从终端读取下一个字符。格式字符串内的空格表示输入中允许任意数量的空格。这使你在键入这些值时可以用空格将操作数与运算符分开。

读取两个值和运算符后，程序将第一个值存储在计算器的累加器中。接下来，你将 operator 的值与四个允许的运算符进行比较。当匹配正确时，将相应的消息发送到计算器以执行操作。在最后的 NSLog 中，检索累加器的值以供显示。程序执行则完成。

此时，有必要就程序的完整性说几句话。尽管前面的程序确实完成了我们着手执行的任务，但该程序并不真正完整，因为它没有考虑用户错误。例如，如果用户错误地将 ? 键入为运算符，会发生什么？程序将简单地跳过 if 语句，终端上永远不会出现任何消息来提醒用户他错误地键入了表达式。

另一个被忽略的情况是，当用户输入除数为零的除法操作时。你现在知道，在 Objective-C 中绝不应该尝试将一个数除以零。程序应检查此情况。

尝试预测程序可能失败或产生不想要结果的方式，然后采取预防措施来处理此类情况，是制作优秀、可靠程序的必要部分。对程序运行足够数量的测试用例通常可以指出程序中未考虑某些情况的部分。但这还远远不够。在编写程序时，必须将其作为一种自律，始终问自己“如果……会怎样？”，并插入必要的程序语句来正确处理情况。

程序 6.8A 是程序 6.8 的修改版本，考虑了除以零和键入未知运算符的情况。

## 程序 6.8A

```
// Program to evaluate simple expressions of the form
// value operator value

#import <Foundation/Foundation.h>

// Insert interface and implementation sections for
// Calculator class here

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    double  value1, value2;
    char    operator;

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
        if ( value2 == 0 )
            NSLog (@"Division by zero.");
        else
            [deskCalc divide: value2];




```
else
    NSLog(@"Unknown operator.");
    NSLog(@"%.2f", [deskCalc accumulator]);
    [deskCalc clear];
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
125 / 28
Unknown operator.
125
```

当输入的运算符是用于除法的斜杠时，会进行另一项测试以确定 value2 是否为 0。如果是，则在终端显示适当的消息；否则，将执行除法操作并显示结果。请仔细注意此处 if 语句的嵌套及其关联的 else 子句。

程序末尾的 else 子句会捕获任何落空情况。因此，operator 的任何值如果与所测试的四个字符都不匹配，都会导致执行此 else 子句，从而在终端显示“Unknown operator。”。

处理除以零问题的更好方法是在处理除法的方法内部执行测试。您可以按如下所示修改 divide: 方法：

```
- (void) divide: (double) value
{
    if (value == 0.0)
        accumulator /= value;
    else
    {
        NSLog(@"Division by zero.");
        accumulator = NAN;
    }
}
```

如果 value 非零，则执行除法；否则，显示消息并将 accumulator 设置为 NaN 值。一般来说，让方法来处理特殊情况，比依赖使用该方法的程序员的机智更好。

## switch 语句

您在上一个程序示例中遇到的这种 if-else 语句链——即将变量的值依次与不同的值进行比较——在程序开发中非常常用，以至于 Objective-C 语言中存在一种专门的程序语句来执行此功能。该语句的名称为 switch 语句，其一般格式如下：

```
switch ( expression )
{
    case value1:
        program statement
        program statement
        break;
    case value2:
        program statement
        program statement
        ...
        break;
    ...
    case valuen:
        program statement
        program statement
        ...
        break;
    default:
        program statement
        program statement
        ...
        break;
}
```

括号内的表达式将依次与值 value1、value2、...、valuen 进行比较，这些值必须是简单常量或常量表达式。如果找到某个 case，其值等于 expression 的值，则执行该 case 后面的程序语句。请注意，当包含多个此类程序语句时，它们不必用大括号括起来。

break 语句标志特定 case 的结束，并导致 switch 语句的执行终止。请记住在每个 case 的末尾包含 break 语句。如果对某个 case 忘记这样做，则每当执行该 case 时，程序执行将继续进入下一个 case。有时这是故意为之；如果您选择这样做，请务必插入注释以提醒他人您的意图。

名为 default 的特殊可选 case 会在 expression 的值与任何 case 值都不匹配时执行。这在概念上等同于前一个示例中使用的兜底 else。实际上，switch 语句的一般形式可以等效地表示为 if 语句，如下所示：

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

牢记前面的代码，您可以将程序 6.8A 中的大型 if 语句转换为等效的 switch 语句。程序 6.9 展示了此过程。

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
    scanf ("%lf %c%lf", &value1, &operator, &value2);

    [deskCalc setAccumulator: value1];

    switch ( operator ) {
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

读取表达式后，operator 的值将依次与每个 case 指定的值进行比较。找到匹配项时，将执行 case 内部包含的语句。然后 break 语句将执行发送到 switch 语句之外，程序执行完成。如果没有任何 case 匹配 operator 的值，则会执行显示“Unknown operator。”的 default case。

在前面的程序中，default case 中的 break 语句实际上是不必要的，因为 switch 内部此 case 后面没有语句。尽管如此，养成在每个 case 末尾包含 break 的良好编程习惯仍然很重要。

编写 switch 语句时，请记住，没有两个 case 的值可以相同。但是，您可以将多个 case 值与特定的一组程序语句关联起来。只需在要执行的公共语句之前列出多个 case 值（每个 case 在值前使用关键字 case，在值后使用冒号）即可。例如，在下面的 switch 语句中，如果 operator 等于星号或小写字母 x，则会执行 multiply: 方法：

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
...
```

## 布尔变量

几乎每个学习编程的人很快都会面临编写程序生成素数表的任务。为了让您回忆一下，正整数 p 是素数，当且仅当它除了 1 和它本身之外不能被任何其他整数整除。第一个素数定义为 2。下一个素数是 3，因为它除了 1 和 3 之外不能被任何整数整除；而 4 不是素数，因为它能被 2 整除。

生成素数表有多种方法。例如，如果您的任务是生成 50 以内的所有素数，那么生成此类表最直接（也是最简单）的算法就是对每个整数 p，测试其能否被 2 到 p–1 之间的所有整数整除。如果有任何这样的整数能整除 p，那么 p 就不是素数；否则，它就是素数。

程序 6.10 生成 2 到 50 之间的素数列表。

## 程序 6.10

```
// Program to generate a table of prime numbers
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int p, d, isPrime;
    for ( p = 2; p <= 50; ++p ) {
        isPrime = 1;
        for ( d = 2; d < p; ++d )
            if ( p % d == 0 )
                isPrime = 0;
        if ( isPrime != 0 )
            NSLog (@"%i ", p);
    }
    [pool drain];
    return 0;
}





## 程序 6.10 输出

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

关于程序 6.10，有几点值得注意。最外层的 for 语句设置了一个循环，用于遍历整数 2–50。循环变量 p 表示你当前正在测试是否为质数的值。循环中的第一条语句将值 1 赋给变量 isPrime。该变量的用途稍后将变得清晰。

设置了第二个循环，用 p 除以 2 到 p–1 的整数。循环内部执行测试，查看 p 除以 d 的余数是否为 0。如果是，则你知道 p 不能是质数，因为除了 1 和它本身之外的一个整数可以整除它。为了表明 p 不再是质数候选，将变量 isPrime 的值设为 0。当最内层循环执行完毕后，测试 isPrime 的值。如果其值不等于零，则未找到可以整除 p 的整数；因此，p 必须是质数，并显示其值。

你可能已经注意到，变量 isPrime 只取 0 或 1，没有其他值。只要 p 仍然符合质数条件，其值就是 1。但一旦找到一个偶数除数，其值就被设为 0，以表明 p 不再满足质数标准。以这种方式使用的变量通常称为布尔变量。标志通常只采用两个不同值中的一个。此外，程序中通常至少会测试一次标志的值，以查看它是开启（true 或 YES）还是关闭（false 或 NO），并根据测试结果采取特定操作。

在 Objective-C 中，标志为真或假的概念最自然地翻译为值 1 和 0。因此，在程序 6.10 中，当你在循环内将 isPrime 的值设为 1 时，实际上是将其设为 true，以表示 p 是质数。在内层 for 循环执行过程中，如果找到一个偶数除数，isPrime 的值将被设为 false，以表示 p 不再“是质数”。

值 1 通常用于表示开启或真状态，0 用于表示关闭或假状态，这并非巧合。这种表示对应于计算机内单个比特的概念。当比特开启时，其值为 1；当关闭时，其值为 0。但在 Objective-C 中，支持这些逻辑值的更有说服力的论点在于，这与 Objective-C 语言处理真和假概念的方式有关。

当我们开始本章的讨论时，我们指出，如果 if 语句中指定的条件满足，则紧随其后的程序语句将被执行。但“满足”究竟是什么意思？在 Objective-C 语言中，满足意味着非零，仅此而已。因此，语句

```
if ( 100 )
    NSLog (@"This will always be printed." );
```

会导致执行 NSLog 语句，因为 if 语句中的条件（在此例中，仅为值 100）是非零的，因此是满足的。

在本章的每个程序中，我们都使用了“非零表示满足”和“零表示不满足”的概念。这是因为，在 Objective-C 中，每当对关系表达式求值时，如果表达式满足，则其值为 1；如果不满足，则其值为 0。因此，语句的求值过程如下：

```
if ( number < 0 )
    number = -number;
```

实际上如下进行：对关系表达式 number < 0 求值。如果条件满足——即 number 小于 0——则表达式的值为 1；否则，其值为 0。

if 语句测试表达式求值的结果。如果结果非零，则执行紧随其后的语句；否则，跳过该语句。

前面的讨论也适用于 for、while 和 do 语句内部条件的求值。如下面语句中复合关系表达式的求值也按前面概述的方式进行：

```
while ( char != 'e' && count != 80 )
```

如果两个指定条件都有效，结果为 1；但如果任一条件无效，求值结果为 0。然后检查求值结果。如果结果为 0，while 循环终止；否则，继续。

回到程序 6.10 和标志的概念，在 Objective-C 中，使用类似下面的表达式来测试标志的值是否为真，是完全有效的：

```
if ( isPrime )
```

该表达式等同于以下内容：

```
if ( isPrime != 0 )
```

要轻松测试标志的值是否为假，你使用逻辑否定运算符，

- 1. 在下面的表达式中，逻辑否定运算符用于测试 isPrime 的值是否为假（将此语句读作“如果 not isPrime”）：

```
if ( ! isPrime )
```

一般来说，类似下面的表达式会否定表达式的逻辑值：

```
! expression
```

所以如果 expression 为 0，逻辑否定运算符产生 1。如果 expression 的求值结果非零，否定运算符产生 0。

逻辑否定运算符可用于轻松翻转标志的值，如下表达式所示：

```
my_move = ! my_move;
```

如你所料，该运算符的优先级与一元减运算符相同，这意味着它的优先级高于所有二元算术运算符和所有关系运算符。要测试变量 x 的值是否不小于变量 y 的值，例如：

```
! ( x < y )
```

需要括号以确保表达式的正确求值。当然，你也可以等价地将前面的语句表示为：

```
x >= y
```

Objective-C 中有几个内置功能使使用布尔变量更加容易。一个是特殊类型 BOOL，可用于声明将包含 true 或 false 值的变量。另一个是内置值 YES 和 NO。在程序中使用这些预定义值可以使它们更易于编写和阅读。请看程序 6.10，重写以利用这些功能。

> 注意
> BOOL 类型实际上是通过称为预处理器的机制添加的。

## 程序 6.10A

```
// Program to generate a table of prime numbers
// second version using BOOL type and predefined values

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int      p, d;
    BOOL     isPrime;

    for ( p = 2;  p <= 50;  ++p ) {
        isPrime =  YES;

        for ( d = 2;  d < p;  ++d )
            if ( p % d == 0 )
                isPrime = NO;

        if ( isPrime == YES )
            NSLog (@"%i", p);
    }

    [pool drain];
    return 0;
}
```

## 程序 6.10A 输出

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

系统库中有许多方法，要么返回 BOOL 类型的值，要么接受一个或多个此类型的参数。你将在后文中看到这些示例。

## 条件运算符

也许 Objective-C 语言中最不寻常的运算符是所谓的条件运算符。与 Objective-C 中所有其他运算符（要么是一元运算符，要么是二元运算符）不同，条件运算符是一个三元运算符；也就是说，它接受三个操作数。用于表示该运算符的两个符号是问号 (?) 和冒号 (:)。第一个操作数放在 ? 之前，第二个放在 ? 和 : 之间，第三个放在 : 之后。

条件表达式的一般格式如下所示：

```
condition ? expression1 : expression2
```

在这种语法中，condition 是一个表达式，通常是关系表达式，Objective-C 系统在每次遇到条件运算符时首先对其求值。如果 condition 的求值结果为真（即非零），则对 expression1 求值，其求值结果成为操作的结果。如果 condition 求值为假（即零），则对 expression2 求值，其结果成为操作的结果。

条件表达式常用于根据某个条件将两个值之一赋给变量。例如，假设你有一个整数变量 x 和另一个整数变量 s。如果你想在 x 小于 0 时将 -1 赋给 s，否则将 x * x 的值赋给 s，可以编写以下语句：

```
s = (x < 0) ? -1 : x * x;
```





条件 x < 0 在执行前一条语句时首先被测试。通常会在条件表达式周围加上圆括号，以帮助提高语句的可读性。不过，这通常不是必需的，因为条件运算符的优先级非常低——事实上，低于所有其他运算符，但赋值运算符和逗号运算符除外。

如果 x 的值小于零，则立即跟在 ? 后面的表达式会被求值。这个表达式只是常数整数值 -1，如果 x 小于零，它会被赋值给变量 s。

如果 x 的值不小于零，则立即跟在 : 后面的表达式会被求值并赋值给 s。因此，如果 x 大于或等于零，则 x * x（即 x^2）的值会被赋值给 s。

作为条件运算符的另一个示例，以下语句将 a 和 b 中的最大值赋给变量 max_value：

```
max_value = ( a > b ) ? a : b;
```

如果 : 后面的表达式（“else”部分）由另一个条件运算符组成，则可以实现 `else if` 子句的效果。例如，Program 6.6 中实现的符号函数可以使用两个条件运算符写在一行程序中，如下所示：

```
sign = ( number < 0 ) ? -1 : ( ( number == 0 ) ? 0 : 1 );
```

如果 number 小于零，则 s 被赋值为 -1；如果 number 等于零，则 s 被赋值为 0；否则，它被赋值为 1。前一个表达式中“else”部分周围的圆括号实际上是不必要的。这是因为条件运算符从右到左结合，这意味着在单个表达式中多次使用此运算符（例如

```
e1 ? e2 : e3 ? e4 : e5
```

）从右到左分组，因此按以下方式求值：

```
e1 ? e2 : ( e3 ? e4 : e5 )
```

条件表达式不必用于赋值语句的右侧——它们可以用于任何可以使用表达式的情况。这意味着你可以使用 NSLog 语句显示变量 number 的符号，而无需先将其赋值给变量，如下所示：

```
NSLog (@"sign = %i", ( number < 0 ) ? -1 : ( number == 0 ) ? 0 : 1 );
```

在 Objective-C 中编写预处理器宏时，条件运算符非常方便。你可以在第 12 章“The Preprocessor”中详细了解这一点。

## 练习

- 1. 编写一个程序，提示用户输入两个整数值。测试这两个数字以确定第一个是否能被第二个整除，然后在终端显示适当的消息。

- 2. Program 6.8A 即使输入了无效运算符或尝试除以零，也会显示累加器的值。修复该问题。

- 3. 修改 Fraction 类的 print 方法，使整数按其本身显示（因此分数 5/1 应仅显示为 5）。同时修改该方法，使分子为 0 的分数仅显示为零。

- 4. 编写一个充当简单打印计算器的程序。程序应允许用户输入以下形式的表达式：number operator 程序应识别以下运算符：+ - * / S E

s 运算符告诉程序将累加器设置为输入的数字，E 运算符告诉程序执行结束。算术运算在累加器的内容上执行，键入的数字充当第二个操作数。以下是示例运行，展示程序应如何操作：

```
Begin Calculations
10 S           Set Accumulator to 10
= 10.000000    Contents of Accumulator
2 /            Divide by 2
= 5.000000     Contents of Accumulator
55 -           Subtract 55
= -50.000000
100.25 S       Set Accumulator to 100.25
= 100.250000
4 *            Multiply by 4
= 401.000000
0 E            End of program
401.000000
End of Calculations.
```

确保程序能检测除以 0 并检查未知运算符。使用 Program 6.8 中开发的计算器类执行计算。注意：请记住在 scanf 格式字符串中使用空格字符（例如，"%f %c"）以跳过输入中的空白字符。

- 5. 我们开发了 Program 5.9 来反转从终端输入的整数的数字。但是，如果输入负数，该程序无法正常工作。找出这种情况下会发生什么，然后修改程序以正确处理负数。也就是说，例如，如果输入数字 -8645，程序的输出应为 5468。

- 6. 编写一个程序，从终端读取一个整数，提取并以英文显示该整数的每个数字。因此，如果用户输入 932，程序应显示以下内容：
  - nine
  - three
  - two

（请记住，如果用户仅输入 0，则显示 zero）。注意：这个练习很难！

- 7. Program 6.10 有几个低效之处。一个低效源于检查偶数。因为任何大于 2 的偶数显然不能是质数，因此程序可以简单地跳过所有偶数作为可能的质数和可能的除数。内部 for 循环也很低效，因为 p 的值始终被 2 到 p-1 之间的所有 d 值除。如果你在 for 循环的条件中添加对 isPrime 值的测试，可以避免这种低效。这样一来，你可以设置 for 循环，只要未找到除数且 d 的值小于 p，循环就继续。修改 Program 6.10 以纳入这两个更改；然后运行程序以验证其操作。

*此页故意留空*

# 关于类的更多内容

在本章中，你将继续学习如何使用类和编写方法。你还将应用上一章学到的一些概念，例如完成程序循环、做出决策和使用表达式。首先，我们讨论将程序拆分为多个文件，以便更轻松地处理较大的程序。

### 分离接口和实现文件

是时候习惯将类声明和定义放在单独的文件中了。如果你使用 Xcode，请启动一个名为 FractionTest 的新项目。将以下程序输入到文件 FractionTest.m 中：

### 程序 7.1 主测试程序：FractionTest.m

```objc
#import "Fraction.h"

int main (int argc, char * argv[])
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

请注意，此文件不包含 Fraction 类的定义。但是，它确实导入了一个名为 Fraction.h 的文件。

通常，类声明（即 @interface 部分）放在其自己的文件中，名为 class.h。定义（即包含代码的 @implementation 部分）通常放在同名文件中，使用 .m 扩展名。因此，让我们将 Fraction 类的声明放在文件 Fraction.h 中，定义放在 Fraction.m 中。

在 Xcode 中执行此操作，从文件菜单中选择新建文件。在左侧窗格中，选择 Cocoa Touch。在右上角窗格中，选择 Objective-C 类。你的窗口应如图 7.1 所示。

![](img/5fde706c2403471710635b881cbb8ab4_142_0.png)

图 7.1 Xcode 新建文件菜单。

单击下一步。确保已选择 NSObject 的子类。再次单击下一步。为另存为：文件名输入 Fraction.m。其他字段可以保留默认值。你的窗口应如图 7.2 所示。

![](img/5fde706c2403471710635b881cbb8ab4_142_1.png)

图 7.2 向项目添加新类。





现在点击保存。Xcode 已向你的项目添加了两个文件：Fraction.h 和 Fraction.m。图 7.3 显示了这一点。请注意，Xcode 在你的接口文件中插入了 @private 指令，并在实现文件中插入了两个“存根”方法。我们暂时忽略这些。

![](img/5fde706c2403471710635b881cbb8ab4_143_0.png)

图 7.3 Xcode 为新类创建文件。

在文件 Fraction.h 中，你现在将为 Fraction 类输入接口部分，如程序 7.1 所示：

## 程序 7.1 接口文件 Fraction.h

```
//
// Fraction.h
// FractionTest
//
// Created by Steve Kochan on 9/29/10.
// Copyright (c) ClassroomM, Inc. All rights reserved.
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

接口文件告诉编译器（以及其他程序员，你稍后将了解）Fraction 类长什么样。它包含两个名为 numerator 和 denominator 的实例变量，两者都是整数。它还具有六个实例方法：print、setNumerator:、setDenominator:、numerator、denominator 和 convertToNum。前三个方法不返回值；接下来两个返回 int，最后一个返回 double。setNumerator: 和 setDenominator: 方法各接受一个整数参数。

Fraction 类的实现细节应输入到文件 Fraction.m 中。

## 程序 7.1 实现文件：Fraction.m

```
// Fraction.m
// FractionTest
//
// Created by Steve Kochan on 9/29/10.
// Copyright (c) ClassroomM, Inc. All rights reserved.
//
#import "Fraction.h"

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
        return NAN;
}

@end
```

请注意，接口文件通过以下语句导入到实现文件中：

```
#import "Fraction.h"
```

这样做是因为我们将接口和实现部分分成了两个独立的文件。编译器将独立编译每个文件。当编译器处理包含实现部分的文件（即文件 `Fraction.m`）时，它需要知道类接口部分中的信息（例如其实例变量的名称和类型）。通过导入 .h 文件，编译器了解你为 `Fraction` 类声明的类和方法，并可以确保两个文件之间的一致性。

另一个需要注意的是，导入的文件用一组双引号括起来，而不是 < 和 > 字符，就像 `<Foundation/Foundation.h>` 的情况一样。双引号用于本地文件（你创建的文件），而不是系统文件，它们告诉编译器在哪里查找指定的文件。使用双引号时，编译器通常首先在项目目录中查找指定的文件，然后在其他位置列表中查找。如果需要，你可以为编译器指定不同的搜索位置。

再次注意，测试程序 `FractionTest.m`（在本章开头所示）包含接口文件 `Fraction.h`，而 *不* 包含实现文件 `Fraction.m`。当你需要在另一个文件中使用类时，接口部分提供了编译器需要知道的关于类的所有信息。实现部分包含方法的实际代码，Xcode 在构建应用程序时会负责将该代码与你编写的任何其他代码一起包含。

> **注意**
> 
> 事实上，代码可能实际上存储在其他地方，例如 Framework 库中，Xcode 在构建应用程序时会自动从库中提取它。

现在你的程序已分成三个独立的文件。对于小型程序示例来说，这可能看起来是很多工作，但当你开始处理较大的程序并与其他程序员共享类声明时，其有用性将变得明显。

你现在可以和以前一样编译和运行程序：从 Product 菜单中选择 Run，或者单击工具栏中的 Run 按钮。

如果你从命令行编译程序，请将两个 `.m` 文件名提供给 Objective-C 编译器。使用 gcc 时，命令行如下所示：

```
gcc -framework Foundation Fraction.m FractionTest.m -o FractionTest
```

这将构建一个名为 FractionTest 的可执行文件。运行程序后的输出如下：

## 程序 7.1 FractionTest 输出

```
The value of myFraction is:
1/3
```

## 合成的访问器方法

从 Objective-C 2.0 开始，你可以让编译器自动为你生成 setter 和 getter 方法（统称为 _访问器方法_）。截至目前，我们还没有向你展示如何这样做，因为你学习如何亲自编写这些方法很重要。然而，这是语言提供的一个便利功能，所以是时候学习如何利用这一特性了。

第一步是在接口部分使用 @property 指令来标识你的属性。这些属性通常是你的实例变量。在我们的 Fraction 类中，两个实例变量 numerator 和 denominator 属于此类。以下是添加了新 @property 指令的新接口部分。

```
@interface Fraction : NSObject
{
    int numerator;
    int denominator;
}

@property int numerator, denominator;

-(void) print;
-(double) convertToNum;
@end
```

请注意，我们不再包含 getter 和 setter 方法的定义：numerator、denominator、setNumerator: 和 setDenominator:。我们将让 Objective-C 编译器自动为我们生成或合成这些方法。如何做到这一点？只需在实现部分使用 @synthesize 指令，如所示。

```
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
        return NAN;
}

@end
```

以下行告诉 Objective-C 编译器为列出的两个实例变量（numerator 和 denominator）中的每一个生成一对 getter 和 setter 方法：

```
@synthesize numerator, denominator;
```

通常，如果你有一个名为 x 的实例变量，在实现部分包含以下行会导致编译器自动合成一个名为 x 的 getter 方法和一个名为 setX 的 setter 方法：

```
@synthesize x;
```

虽然这在这里可能看起来不是什么大事，但让编译器为你做这件事是值得的，因为生成的访问器方法将高效运行，并能在多线程、多机器、多核环境下安全运行。

现在回到程序 7.1，按指示对接口和实现部分进行更改，以便为你合成访问器方法。验证在不对 FractionTest.m 进行任何更改的情况下，程序仍然输出相同的结果。

## 使用点运算符访问属性

Objective-C 语言允许你使用更方便的语法访问属性。要获取 myFraction 中存储的 numerator 的值，你可以这样写：

```
[myFraction numerator]
```

这会向 myFraction 对象发送 numerator 消息，从而返回所需的值。从 Objective-C 2.0 开始，你现在也可以使用点运算符编写以下等效表达式：

```
myFraction.numerator
```



这里的通用格式是：

```
instance.property
```

你也可以使用类似的语法来赋值：

```
instance.property = value
```

这相当于编写以下表达式：[instance setProperty: value] 在程序7.1中，你使用以下两行代码将分数的分子和分母设置为1/3：

```
[myFraction setNumerator: 1];
[myFraction setDenominator: 3];
```

编写这两行的等效方式如下：

```
myFraction.numerator = 1;
myFraction.denominator = 3;
```

在本文其余部分，我们将使用这些新特性来合成方法和访问属性。

## 方法的多个参数

让我们继续使用 Fraction 类并进行一些扩展。你已经定义了六个方法。最好能有一个方法，通过单条消息同时设置分子和分母。定义接受多个参数的方法非常简单，只需列出每个后续参数并加上冒号即可。这将成为方法名称的一部分。例如，名为 addEntryWithName:andEmail: 的方法接受两个参数，大概是一个姓名和一个电子邮件地址。方法 addEntryWithName:andEmail:andPhone: 接受三个参数：姓名、电子邮件地址和电话号码。

一个同时设置分子和分母的方法可以命名为 setNumerator:andDenominator:，你可以这样使用它：

```
[myFraction setNumerator: 1 andDenominator: 3];
```

这还不错。而且这其实是方法名称的第一选择。但我们可以想出一个更易读的方法名称。例如，setTo:over: 怎么样？乍一看可能不太吸引人，但将这条消息与之前的“将 myFraction 设置为 1/3”进行比较：

```
[myFraction setTo: 1 over: 3];
```

我认为这读起来稍好一些，但选择权在你（有些人可能实际上更喜欢第一个名称，因为它明确引用了类中包含的实例变量名称）。同样，选择好的方法名称对于程序可读性很重要。写出实际的消息表达式可以帮助你选择一个好的名称。

让我们把这个新方法用起来。首先，如程序7.2所示，将 `setTo:over:` 的声明添加到接口文件中。

```
Program 7.2 Interface File: Fraction.h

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

```
Program 7.2 Implementation File: Fraction.m

#import "Fraction.h"

@implementation Fraction

@synthesize numerator, denominator;

- (void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

- (double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}

- (void) setTo: (int) n over: (int) d
{
    numerator = n;
    denominator = d;
}

@end
```

新的 setTo:over: 方法只是将其两个整数参数 n 和 d 分配给分数的相应实例变量（分子和分母）。这是一个尝试新方法的测试程序。

## 程序7.2 测试文件：FractionTest.m

```
#import "Fraction.h"
int main (int argc, char * argv[])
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

## 程序7.2 输出

100/200
1/3

## 没有参数名称的方法

在创建方法名称时，参数名称实际上是可选的。例如，你可以这样声明一个方法：

```
- (int) setTo: (int) n: (int) d;
```

请注意，与之前的示例不同，这里没有为方法的第二个参数命名。此方法名为 set::，两个冒号表示该方法接受两个参数，即使它们并非都有名称。

要调用 set: 方法，请使用冒号作为参数分隔符，如下所示：

```
[aFraction set: 1 : 3];
```

在编写新方法时省略参数名不是良好的编程风格，因为这会使程序更难以跟踪，并使方法实际参数的目的不那么直观。

## 分数的操作

让我们继续使用 `Fraction` 类。首先，你将编写一个方法，使你能够将一个分数加到另一个分数上。你将把该方法命名为 `add:`，并让它接受一个分数作为参数。新方法的声明如下：

```
- (void) add: (Fraction *) f;
```

请注意参数 `f` 的声明：

```
(Fraction *) f;
```

这表明 `add:` 方法的参数是对 `Fraction` 类对象的引用。星号是必需的，因此以下声明不正确：

```
(Fraction) f;
```

你将把一个分数作为参数传递给你的 `add:` 方法，并让该方法将其添加到消息的接收器上；以下消息表达式将 `Fraction bFraction` 添加到 `Fraction aFraction`：

```
[aFraction add: bFraction];
```

作为快速数学复习，要相加分数 a/b 和 c/d，请按以下方式进行计算：

\(\frac{a}{b} + \frac{c}{d} = \frac{ad + bc}{bd}\)

将新方法的代码放入 `@implementation` 部分：

```
// add a Fraction to the receiver
```

```
- (void) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)
    numerator = numerator * f.denominator + denominator * f.numerator;
    denominator = denominator * f.denominator;
}
```

不要忘记，你可以通过其字段 `numerator` 和 `denominator` 来引用消息的接收器 `Fraction`。换句话说，在 `add:` 方法内部，你可以直接通过名称引用你发送消息的对象的实例变量。

另一方面，你不能以这种方式直接引用参数 `f` 的实例变量。相反，你必须通过其名称 `f` 来标识该对象。然后，你可以通过对 `f` 应用点运算符（或向 `f` 发送适当的消息）来获取相应的实例变量。

因此，add: 方法中的第一条语句
numerator = numerator * f.denominator + denominator * f.numerator;

表示取第一个分数（消息的接收器）的分子，将其乘以参数的分母（numerator * f.denominator），然后将其加到接收器的分母与参数的分子的乘积上（denominator * f.numerator）。加法的最终结果随后存储在接收器的分子中。

回顾上一段，以确保你完全理解正在执行的操作。关键在于，你要明白何时引用接收器，何时引用参数。

假设你已将新 add: 方法的先前声明和定义添加到接口和实现文件中。程序7.3是一个示例测试程序及其输出。

## 程序7.3 测试文件：FractionTest.m

```
#import "Fraction.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];

    // Set two fractions to 1/4 and 1/2 and add them together
    [aFraction setTo: 1 over: 4];
    [bFraction setTo: 1 over: 2];

    // Print the results
    [aFraction print];
    NSLog (@" + ");
    [bFraction print];
    NSLog (@" = ");

    [aFraction add: bFraction];
    [aFraction print];
    [bFraction release];

    [pool drain];
    return 0;
}
```

```
Program 7.3 Output
1/4
+
1/2
=
6/8
```

测试程序足够简单。两个名为 aFraction 和 bFraction 的 Fraction 被分配和初始化。然后，它们分别被设置为 1/4 和 1/2。接下来，Fraction addFraction 被添加到 Fraction aFraction，然后显示加法结果。请再次注意，add: 方法将参数添加到消息的对象上，因此该对象会被修改。当你在 main 末尾打印 aFraction 的值时，可以验证这一点。你必须在调用 add: 方法之前打印 aFraction 的值，以便在方法更改它之前显示其值。本章稍后，你将重新定义 add: 方法，使 add: 不影响其接收器的值。

## 局部变量

你可能已经注意到，将 1/4 加到 1/2 的结果显示为 6/8，而不是你可能更喜欢（甚至期望）的 3/4。这是因为你的加法例程仅执行数学运算而不做其他事情——它不关心简化结果。因此，为了继续我们添加新方法来处理分数的练习，让我们创建一个新的 reduce 方法，将分数简化为最简形式。

再次回顾高中数学，你可以通过找到能同时整除分数分子和分母的最大数，然后将它们除以该数来简化分数。从技术上讲，你想要找到分子和分母的最大公约数（gcd）。你已经从程序5.7中知道如何做到了。你可能想参考那个程序示例来刷新一下记忆。

有了算法，你现在可以编写新的 reduce 方法了：

```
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
}



```
numerator /= u;
denominator /= u;
}
```

注意这个 reduce 方法有什么新地方：它声明了三个名为 u、v 和 temp 的整数变量。这些变量是局部变量，意味着它们的值仅在 reduce 方法执行期间存在，并且只能从定义它们的方法内部访问。从这个意义上说，它们类似于你在 main 例程中声明的那些变量；那些变量也是 main 的局部变量，只能直接从 main 例程内部访问。你开发的任何方法都不能直接访问在 main 中定义的那些变量。

局部变量没有默认初始值，因此在使用前必须为其赋值。reduce 方法中的三个局部变量在使用前都已赋值，所以这里没有问题。并且与你的实例变量（在方法调用之间保留其值）不同，这些局部变量没有“内存”。因此，方法返回后，这些变量的值就会消失。每次调用方法时，该方法中声明的每个局部变量都会重新初始化为变量声明中指定的值（如果有的话）。

## 方法参数

你用来引用方法参数的名称也是局部变量。执行方法时，传递给方法的任何参数都会被复制到这些变量中。因为方法处理的是参数的副本，所以它不能更改传递给方法的原始值。这是一个重要概念。假设你有一个名为 calculate: 的方法，定义如下：

```
-(void) calculate: (double) x
{
    x *= 2;
    ...
}
```

还假设你使用了以下消息表达式来调用它：

```
[myData calculate: ptVal];
```

当 calculate 方法执行时，变量 ptVal 中包含的任何值都会被复制到局部变量 x 中。因此，在 calculate: 内部更改 x 的值不会影响 ptVal 的值——只会影响存储在 x 中的其值的副本。

顺便说一句，在参数是对象的情况下，你可以更改该对象中存储的实例变量。这是因为当你将对象作为参数传递时，你实际上传递的是对数据存储位置的引用。正因为如此，你可以修改该数据。你将在下一章中了解更多相关内容。

## static 关键字

你可以通过在变量声明前放置关键字 static，使局部变量在多次调用方法时保留其值。例如，以下代码将整数 hitCount 声明为静态变量：

```
static int hitCount = 0;
```

与其他普通局部变量不同，静态变量确实有一个初始值 0，因此之前显示的初始化是多余的。此外，它们仅在程序执行开始时初始化一次，并在连续的方法调用之间保留其值。

以下代码序列可能出现在 showPage 方法中，该方法想要跟踪它被调用的次数（或者，在此示例中，也许是已打印的页数）：

```
-(int) showPage
{
    static int pageCount = 0;
    ...
    ++pageCount;
    ...
    return pageCount;
}
```

局部静态变量仅在程序启动时设置为 0 一次，并通过 showPage 方法的连续调用保留其值。

请注意将 pageCount 设为局部静态变量与将其设为实例变量之间的区别。在前一种情况下，pageCount 可以统计所有调用 showPage 方法的对象打印的页数。在后一种情况下，该变量将统计每个单独对象打印的页数，因为每个对象都有自己的 pageCount 副本。

请记住，静态或局部变量只能从定义它们的方法内部访问。因此，即使是静态 pageCount 变量也只能从 showPage 内部访问。你可以将变量的声明移到任何方法声明之外（通常在实现文件开头附近），以使其可被任何方法访问，如下所示：

```
#import "Printer.h"
static int pageCount;

@implementation Printer

...
@end
```

现在文件中包含的任何实例方法或类方法都可以访问 pageCount 变量。第 10 章“更多关于变量和数据类型”将更详细地介绍变量作用域这一主题。

回到分数，你可以将 reduce 方法的代码合并到 Fraction.m 实现文件中。不要忘记在 Fraction.h 接口文件中也声明 reduce 方法。完成后，你现在可以在程序 7.4 中测试你的新方法。这里我们展示所有三个文件：接口文件、实现文件和测试程序文件。

## 程序 7.4 接口文件：Fraction.h

```objective-c
#import <Foundation/Foundation.h>

// Define the Fraction class

@interface Fraction : NSObject
{
    int numerator;
    int denominator;
}

@property int numerator, denominator;

-(void) print;
-(void) setTo: (int) n over: (int) d;
-(double) convertToNum;
-(void) add: (Fraction *) f;
-(void) reduce;
@end
```

## 程序 7.4 实现文件：Fraction.m

```objective-c
#import "Fraction.h"

@implementation Fraction

@synthesize numerator, denominator;

-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}

-(void) setTo: (int) n over: (int) d
{
    numerator = n;
    denominator = d;
}

// add a Fraction to the receiver
- (void) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    numerator = numerator * f.denominator + denominator * f.numerator;
    denominator = denominator * f.denominator;
}

- (void) reduce
{
    int u = numerator;
    int v = denominator;
    int temp;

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

## 程序 7.4 测试文件 FractionTest.m

```objective-c
#import "Fraction.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];

    [aFraction setTo: 1 over: 4];    // set 1st fraction to 1/4
    [bFraction setTo: 1 over: 2];    // set 2nd fraction to 1/2

    [aFraction print];
    NSLog (@"*");
    [bFraction print];
    NSLog (@"=");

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

## 程序 7.4 输出

```
1/4
+
1/2
=
3/4
```

这样就好多了！

## self 关键字

在程序 7.4 中，我们决定在 add: 方法之外对分数进行约分。我们也可以在 add: 内部这样做，这个决定完全是任意的。但是，我们如何确定要约分的分数呢？我们到底想约分哪个分数？我们想约分的是我们发送 add: 消息的那个分数。

我们知道如何在方法内部直接通过名称标识实例变量，但不知道如何直接标识消息的接收者。幸运的是，有一种方法可以做到这一点。

你可以使用关键字 self 来引用当前消息的接收者对象。如果在你的 add: 方法中写了

```
[self reduce];
```

reduce 方法将应用于 add: 消息的接收者 Fraction 对象，这正是你想要的。你将在本书中看到 self 关键字有多有用，并且它在 iOS 编程中经常使用。目前，你将在 add: 方法中使用它。修改后的方法如下所示：

```
- (void) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    numerator = numerator * f.denominator + denominator * f.numerator;
    denominator = denominator * f.denominator;

    [self reduce];
}
```





## 从方法中分配和返回对象

我们注意到 add: 方法会更改接收消息的对象的值。让我们创建一个新版本的 add:，它将创建一个新的分数来存储加法结果。在这种情况下，我们需要将新的 Fraction 返回给消息发送者。以下是新 add: 方法的定义：

```
-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    // result will store the result of the addition
    Fraction *result = [[Fraction alloc] init];

    result.numerator = numerator * f.denominator +
                       denominator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

方法定义的第一行是这样的：

```
-(Fraction *) add: (Fraction *) f
```

它表明你的 add: 方法将返回一个 Fraction 对象，并且它还将一个 Fraction 对象作为其参数。该参数将被添加到消息的接收者中，该接收者也是一个 Fraction。

该方法分配并初始化一个名为 result 的新 Fraction 对象来存储加法结果。

该方法像以前一样执行加法，将结果的分子和分母分配给你新分配的 Fraction 对象 result。在缩减结果后，你使用 return 语句将其值返回给发送者。请注意，这次我们不想缩减接收者，因为我们没有更改它。相反，我们想缩减 result，这就是为什么这次消息被发送到该对象的原因。

请注意，在 add: 方法内部分配的 Fraction result 所占用的内存被返回且不会被释放。你无法从 add: 方法中释放它，因为方法的调用者需要该对象。因此，使用此方法的用户必须知道返回的对象是一个新实例，并且随后必须释放它。这可以通过提供给类用户的合适文档来传达。

> 注意
> 这里可以利用自动释放池来标记 Fraction 对象以便稍后释放。你将在第 15 章“数字、字符串和集合”和第 17 章“内存管理”中看到如何做到这一点。

## 程序 7.5 测试文件 main.m

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];
    Fraction *resultFraction;

    [aFraction setTo: 1 over: 4]; // set 1st fraction to 1/4
    [bFraction setTo: 1 over: 2]; // set 2nd fraction to 1/2

    [aFraction print];
    NSLog (@"+");
    [bFraction print];
    NSLog (@"=");

    resultFraction = [aFraction add: bFraction];
    [resultFraction print];

    // This time giving the result directly to print
    // memory leakage here!
    [[aFraction add: bFraction] print];

    [aFraction release];
    [bFraction release];
    [resultFraction release];

    [pool drain];

    return 0;
}
```

## 程序 7.5 输出

```
1/4
+
1/2
=
3/4
3/4
```

这里需要一些解释。首先，你定义两个 Fraction——aFraction 和 bFraction——并分别将它们的值设置为 1/4 和 1/2。你还定义了一个名为 resultFraction 的 Fraction。该变量将存储随后的加法操作的结果。

以下代码行将 add: 消息发送给 aFraction，并将 Fraction bFraction 作为其参数传递：

```
resultFraction = [aFraction add: bFraction];
```

在方法内部，分配了一个新的 Fraction 对象并执行了结果加法。存储在 Fraction 对象 result 中的结果随后由方法返回，然后存储在变量 resultFraction 中。你可能已经注意到，我们从未在 main 中为 resultFraction 分配（或初始化）Fraction 对象；这是因为 add: 方法为我们分配了该对象，然后返回了对该对象的引用。该引用随后存储在 resultFraction 中。因此，resultFraction 最终存储了在 add: 方法中分配的 Fraction 对象的引用。

请注意，在程序结束时必须小心释放 resultFraction，即使你没有在 main 中自己分配它。add: 方法分配了它，但清理它仍然是你的责任。

以下消息表达式看起来可能不错，但实际上会造成一个问题：

```
[[aFraction add: bFraction] print];
```

因为你获取 add: 返回的 Fraction 并向其发送 print 消息，你无法随后释放 add: 创建的 Fraction 对象。这是一个内存泄漏的示例。如果你在程序中多次进行这种嵌套消息传递，你最终会累积存储那些内存不会被释放的分数。每次，你都会增加或泄漏一点无法直接恢复的内存。

解决这个问题的一个方法是让 print: 方法返回其接收者，然后你可以释放它。但这似乎有点绕。更好的解决方案是将嵌套消息分为两条独立的消息，就像程序中前面所做的那样。

让我们最后看一下本章中的分数。作为我们的示例，让我们考虑计算以下级数：

![](img/5fde706c2403471710635b881cbb8ab4_161_0.png)

西格玛符号是求和的简写。在这里，它的意思是将 1/2^i 的值相加，其中 i 从 1 变化到 n。也就是说，加 1/2 + 1/4 + 1/8 ... 。如果你使 n 的值足够大，这个级数的和应该趋近于 1。让我们尝试不同的 n 值，看看我们能多接近。

## 程序 7.6 FractionTest.m

```
#import "Fraction.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *sum = [[Fraction alloc] init];
    Fraction *sum2 = [[Fraction alloc] init];
    int i, n, pow2;

    [sum setTo: 0 over: 1]; // set 1st fraction to 0

    NSLog (@"Enter your value for n:");
    scanf ("%i", &n);

    pow2 = 2;
    for (i = 1; i <= n; ++i) {
        [aFraction setTo: 1 over: pow2];
        sum2 = [sum add: aFraction];
        [sum release]; // release previous sum
        sum = sum2;
        pow2 *= 2;
    }

    NSLog (@"After %i iterations, the sum is %g", n, [sum convertToNum]);
    [aFraction release];
    [sum release];

    [pool drain];
    return 0;
}
```

## 程序 7.6 输出

```
Enter your value for n:
5
After 5 iterations, the sum is 0.96875
```

## 程序 7.6 输出（重新运行）

```
Enter your value for n:
10
After 10 iterations, the sum is 0.999023
```

## 程序 7.6 输出（重新运行）

```
Enter your value for n:
15
After 15 iterations, the sum is 0.999969
```

通过将分子设置为 0 并将分母设置为 1，将 Fraction sum 设置为值 0（如果将分子和分母都设置为 0 会发生什么？）。然后程序提示用户输入 n 的值，并使用 scanf 读取它。然后你进入一个 for 循环来计算级数的和。首先，你将变量 pow2 初始化为 2。该变量用于存储 2^i 的值。每次循环时，其值都乘以 2。

for 循环从 1 开始并遍历到 n。每次循环时，你将 aFraction 设置为 1/pow2，即 1/2^1。

让我们逐一查看循环中的三个关键语句：

- 1. sum = [sum add: aFraction];
  这调用 add: 方法，传递参数 aFraction。在该方法中，aFraction 与接收者（sum）相加，结果存储在方法内部分配的分数 result 中。add: 方法返回的分数的引用通过赋值语句存储在变量 sum2 中。在继续下一步之前，请确保你理解这一点。

- 2. [sum release];
  这释放 sum 分数占用的内存。最初，这是程序开始执行时在 main 中分配的分数。但是，每次循环时（由随后的语句），该变量都会被修改以指向不同的分数：即 add: 方法返回的那个分数。

- 3. sum = sum2;
  这获取 add: 方法返回的分数的引用（即我们在 add: 方法中称为 result 的分数，并在上面 #1 中分配给 sum2 的分数），并简单地将其复制到 sum。这是为循环的下一次迭代做准备。在该语句结束时，sum 和 sum2 都指向同一个分数对象，即 add: 方法分配并返回的那个对象。

当 for 循环完成时，你使用 convertToNum 方法以十进制值显示最终结果。你只剩下两个对象需要释放：aFraction 和存储在 sum 中的最终 Fraction 对象。然后程序执行完成。

输出显示了我们在 MacBook Air 上分别运行程序三次时发生的情况。第一次，计算了级数的和并显示了结果值 0.96875。第三次，我们使用 n 的值为 15 运行了程序，这给出了非常接近 1 的结果。




## 扩展类定义和接口文件

你现在已经为处理分数开发了一小套方法。事实上，这里是接口文件，完整列出，以便你可以看到你用这个类完成了所有工作：

```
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
- (Fraction *) add: (Fraction *) f;
- (void) reduce;
@end
```

你可能不需要处理分数，但这些例子展示了你如何通过添加新方法来不断完善和扩展类。你可以将这个接口文件交给其他处理分数的人，这对于此人来说足以编写处理分数的程序。如果此人需要添加新方法，他可以直接通过扩展类定义来完成，也可以通过定义自己的子类并添加自己的新方法来间接完成。你将在下一章学习如何做到这一点。

## 练习

- 1. 将以下方法添加到 Fraction 类中，以完善分数的算术运算。在每种情况下，在方法中缩小结果：
  - // Subtract argument from receiver
  - - (Fraction *) subtract: (Fraction *) f;
  - // Multiply receiver by argument
  - - (Fraction *) multiply: (Fraction *) f;
  - // Divide receiver by argument
  - - (Fraction *) divide: (Fraction *) f;

- 2. 修改 Fraction 类中的 print 方法，使其接受一个额外的 BOOL 参数，指示分数是否应为显示而缩小。如果需要缩小（即参数为 YES），请确保不要对分数本身做任何永久更改。

- 3. 修改程序 7.6，使其也将结果和显示为分数，而不仅仅是实数。

- 4. 你的 Fraction 类能处理负分数吗？例如，你能否将 -1/4 和 -1/2 相加并得到正确结果？当你认为自己有答案时，编写一个测试程序来尝试。

- 5. 修改 Fraction 的 print 方法，将大于 1 的分数显示为带分数。例如，分数 5/3 应显示为 1 2/3。

- 6. 第 4 章“数据类型和表达式”中的练习 6 定义了一个名为 Complex 的新类，用于处理复杂虚数。添加一个名为 add: 的新方法，可用于添加两个复数。要添加两个复数，只需将实部和虚部相加，如下所示：
  (5.3 + 7i) + (2.7 + 4i) = 8 + 11i

  让 add: 方法将结果作为新的 Complex 对象存储并返回，基于以下方法声明：
  -(Complex *) add: (Complex *) complexNum;

  确保在测试程序中解决任何潜在的内存泄漏问题。

- 7. 鉴于第 4 章练习 6 中开发的 Complex 类和本章练习 6 中所做的扩展，创建单独的 Complex.h 和 Complex.m 接口和实现文件。创建一个单独的测试程序文件来测试一切。

本页故意留空

# 继承

### 一切始于根类

你在第 3 章“类、对象和方法”中了解了父类的概念。父类本身可以有父类。没有父类的类位于层次结构的顶部，称为根类。在 Objective-C 中，你有能力定义自己的根类，但通常你不想这样做。相反，你会想利用现有的类。到目前为止我们定义的所有类都是名为 NSObject 的根类的后代，你在接口文件中像这样指定它：

```
@interface Fraction: NSObject
..
..
@end
```

Fraction 类派生自 NSObject 类。因为 NSObject 位于层次结构的顶部（即其上没有类），所以它被称为根类，如图 8.1 所示。Fraction 类称为子类。

![](img/5fde706c2403471710635b881cbb8ab4_167_0.png)

图 8.1 根类和子类

从术语角度来看，我们可以谈论类、子类和父类。类似地，我们可以谈论类、子类和超类。你应该熟悉这两种术语。

每当定义一个新类（新根类除外）时，该类会继承某些内容。例如，来自父类的所有实例变量和方法都隐式成为新类定义的一部分。这意味着子类可以直接访问这些方法和实例变量，仿佛它们是在类定义中直接定义的一样。

一个简单的例子（虽然有些牵强）有助于说明这一继承的关键概念。以下是一个名为 ClassA 的对象的声明，它具有一个名为 initVar 的方法：

```
@interface ClassA: NSObject
{
    int x;
}
-(void) initVar;
@end
```

initVar 方法只是将 ClassA 的实例变量的值设置为 100：

```
@implementation ClassA
-(void) initVar
{
    x = 100;
}
@end
```

现在我们还定义一个名为 ClassB 的类：

```
@interface ClassB: ClassA
-(void) printVar;
@end
```

声明的第一行

```
@interface ClassB: ClassA
```

表示 ClassB 是 ClassA 的子类。因此，尽管 ClassA 的父类（或超类）是 NSObject，但 ClassB 的父类是 ClassA。图 8.2 说明了这一点。

如图 8.2 所示，根类没有超类，而位于层次结构底部的 ClassB 没有子类。因此，ClassA 是 NSObject 的子类，ClassB 是 ClassA 的子类，也是 NSObject 的子类（从技术上讲，它是子子类或孙类）。此外，NSObject 是 ClassA 的超类，而 ClassA 是 ClassB 的超类。NSObject 也是 ClassB 的超类，因为它在其层次结构中更靠下的位置存在。

![](img/5fde706c2403471710635b881cbb8ab4_169_0.png)

以下是 ClassB 的完整声明，它定义了一个名为 printVar 的方法：

```
@interface ClassB: ClassA
-(void) printVar;
@end

@implementation ClassB
-(void) printVar
{
    NSLog (@"x = %i", x);
}
@end
```

printVar 方法打印实例变量 x 的值，但你在 ClassB 中没有定义任何实例变量。这是因为 ClassB 是 ClassA 的子类，因此它继承了 ClassA 的所有实例变量（在此例中，只有一个）。图 8.3 描绘了这一点。

| 类 | 实例变量 | 方法 |
|---|---|---|
| NSObject | | |
| ClassA | x | initVar |
| ClassB | x | initVar printVar |

图 8.3 继承实例变量和方法。

（当然，图 8.3 没有显示从 NSObject 类继承的任何方法或实例变量——有好几个。）让我们通过将所有内容整合到一个完整的程序示例中来看看这是如何工作的。为了简洁起见，我们将所有类声明和定义放入一个文件中（参见程序 8.1）。

### 程序 8.1

```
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

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    ClassB * b = [[ClassB alloc] init];

    [b initVar];   // will use inherited method
    [b printVar];  // reveal value of x;

    [pool drain];
    return 0;
}
```

### 程序 8.1 输出

```
x = 100
```





你首先定义 b 为一个 ClassB 对象。在分配和初始化 b 之后，你向其发送一条消息，应用 initVar 方法。但是回顾 ClassB 的定义，你会发现你从未定义过这样的方法。initVar 是在 ClassA 中定义的，因为 ClassA 是 ClassB 的父类，ClassB 可以使用 ClassA 的所有方法。因此，对于 ClassB 来说，initVar 是一个继承方法。

### 注释

到目前为止，我们简要地提到过，alloc 和 init 是你一直在使用的方法，它们从未在你的类中定义。这是因为你利用了它们是从 NSObject 类继承而来的方法这一事实。

在向 b 发送 initVar 消息后，你调用 printVar 方法来显示实例变量 x 的值。x = 100 的输出证实了 printVar 能够访问这个实例变量。这是因为，与 initVar 方法一样，它也是继承的。

请记住，继承的概念贯穿整个链条。因此，如果你定义了一个名为 ClassC 的新类，其父类为 ClassB，如下所示

```
@interface ClassC: ClassB;
...
@end
```

那么 ClassC 将继承 ClassB 的所有方法和实例变量，而 ClassB 又继承了 ClassA 的所有方法和实例变量，ClassA 又继承了 NSObject 的所有方法和实例变量。

请务必理解，类的每个实例都有自己的实例变量，即使它们是继承的。因此，ClassC 对象和 ClassB 对象各自都有自己不同的实例变量。

## 找到正确的方法

当你向对象发送消息时，你可能会想知道如何为该对象选择正确的方法。规则实际上非常简单。首先，检查对象所属的类，看是否在该类中明确定义了具有特定名称的方法。如果是，则使用该方法。如果没有在那里定义，则检查父类。如果方法在那里定义，则使用该方法。如果没有，搜索继续。

在检查父类时，直到发生以下两种情况之一：要么你找到包含指定方法的类，要么在一直追溯到根类后仍未找到该方法。如果是第一种情况，一切就绪；如果是第二种情况，你就有问题了，并且会生成如下所示的警告消息：

warning: 'ClassB' may not respond to '-initY'

在这种情况下，你无意中试图向类型为 ClassB 的变量发送名为 initY 的消息。编译器告诉你，该类的对象不知道如何响应这样的方法。同样，这是在检查 ClassB 的方法及其父类的方法直到根类（在此例中为 NSObject）后确定的。你将在第 9 章“多态、动态类型和动态绑定”中了解系统如何检查要执行的正确方法的更多信息。

### 通过继承进行扩展：添加新方法

继承通常用于扩展类。例如，假设你刚刚被分配开发一些用于处理 2D 图形对象（如矩形、圆形和三角形）的类的任务。目前，我们只关心矩形。让我们回到第 4 章“数据类型和表达式”的练习 7，并从该示例的 @interface 部分开始：

```
@interface Rectangle: NSObject
{
    int width;
    int height;
}
```

```
@property int width, height;
-(int) area;
-(int) perimeter;
@end
```

你将拥有合成方法来设置矩形的宽度和高度并返回这些值，以及你自己的方法来计算其面积和周长。让我们添加一个方法，允许你用同一条消息调用设置矩形的宽度和高度，如下所示：

```
-(void) setWidth: (int) w andHeight: (int) h;
```

假设你将这个新类声明输入到名为 Rectangle.h 的文件中。以下是实现文件 Rectangle.m 可能的样子：

```
#import "Rectangle.h"
```

```
@implementation Rectangle
@synthesize width, height;
-(void) setWidth: (int) w andHeight: (int) h
{
    width = w;
    height = h;
}
```

```
-(int) area
{
    return width * height;
}
```

```
-(int) perimeter
{
    return (width + height) * 2;
}
@end
```

每个方法定义都足够简单。程序 8.2 显示了一个用于测试它的 main 例程。

### 程序 8.2

```
#import "Rectangle.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Rectangle *myRect = [[Rectangle alloc] init];

    [myRect setWidth: 5 andHeight: 8];

    NSLog (@"Rectangle: w = %i, h = %i", myRect.width, myRect.height);
    NSLog (@"Area = %i, Perimeter = %i", [myRect area],
             [myRect perimeter]);

    [myRect release];

    [pool drain];

    return 0;
}
```

### 程序 8.2 输出

```
Rectangle: w = 5, h = 8
Area = 40, Perimeter = 26
```

myRect 被分配和初始化；然后其宽度设置为 5，高度设置为 8。输出的第一行验证了这一点。接下来，使用适当的消息调用计算矩形的面积和周长，并将返回的值交给 NSLog 进行显示。

假设你现在需要处理正方形。你可以定义一个名为 Square 的新类，并在其中定义与 Rectangle 类中类似的方法。或者，你可以认识到正方形只是矩形的一个特例，其宽度和高度碰巧相同。

因此，处理此问题的一个简单方法是创建一个名为 Square 的新类，并使其成为 Rectangle 的子类。这样，你可以使用 Rectangle 的所有方法和变量，同时定义自己的方法。目前，你可能想要添加的唯一方法是将正方形的边设置为特定值并检索该值。程序 8.3 显示了新 Square 类的接口和实现文件。

### 程序 8.3 Square.h 接口文件

```
#import "Rectangle.h"
@interface Square: Rectangle
-(void) setSide: (int) s;
-(int) side;
@end
```

### 程序 8.3 Square.m 实现文件

```
#import "Square.h"
@implementation Square: Rectangle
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

正方形只有一条边，但你在内部将其表示为两个数字——这没关系。所有这些对 Square 类的用户都是隐藏的。如果有必要，你随时可以稍后重新定义 Square 类；该类的任何用户都不必担心内部细节，因为之前讨论过的数据封装概念。

setSide: 方法利用了你已经从 Rectangle 类继承了一个设置矩形宽度和高度值的方法这一事实。因此，setSide: 调用 Rectangle 类中的 setWidth:andHeight: 方法，将参数 s 作为宽度和高度的值传递。你不需要再做其他事情。使用 Square 对象的人现在可以使用 setSide: 设置正方形的尺寸，并可以利用 Rectangle 类中的方法来计算正方形的面积、周长等。程序 8.3 显示了新 Square 类的测试程序和输出。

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
    NSLog (@"Area = %i, Perimeter = %i",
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

你定义 `Square` 类的方式是使用 Objective-C 处理类的基本技术——扩展你或其他人已经完成的工作以满足你的需求。此外，一种称为 **类别** 的机制使你能够以模块化的方式向现有类定义添加新方法——也就是说，无需不断向相同的接口和实现文件添加新定义。当你想要对没有源代码访问权限的类执行此操作时，这尤其方便。你将在第 11 章“类别和协议”中了解类别。

## 点类和内存分配

`Rectangle` 类仅存储矩形的尺寸。在现实世界的图形应用程序中，你可能需要跟踪各种额外信息，例如矩形的填充颜色、线条颜色、窗口内的位置（原点）等等。你可以轻松扩展类以实现此功能。目前，让我们处理矩形原点的概念。假设“原点”是指矩形左下角在某个笛卡尔坐标系 (x, y) 中的位置。如果你正在编写绘图应用程序，这个点可能表示矩形在窗口内的位置，如图 8.4 所示。





![](img/5fde706c2403471710635b881cbb8ab4_176_0.png)

在图 8.4 中，矩形的原点显示在 (x1, y1)。

你可以扩展 Rectangle 类，将矩形原点的 x、y 坐标作为两个独立的值来存储。或者，你可能意识到，在开发图形应用程序时，你将不得不处理大量坐标，因此决定定义一个名为 XYPoint 的类（你可能还记得第 3 章练习 7 中的这个问题）：

```objc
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

```objc
@interface Rectangle: NSObject
{
    int width;
    int height;
    XYPoint *origin;
}
```

...

添加一个方法来设置和获取矩形的原点似乎是合理的。为了说明一个重要点，我们现在不会合成 origin 的访问器方法。相反，我们将自己编写它们。

## @class 指令

现在你可以处理矩形（以及正方形），并能够设置它们的宽度、高度和原点。首先，让我们完整地查看一下 Rectangle.h 接口文件：

```objc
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

```objc
@class XYPoint;
```

你需要这样做是因为编译器需要知道 XYPoint 是什么，当它作为 Rectangle 声明的实例变量之一出现时。类名也分别用于 setOrigin: 和 origin 方法的参数和返回类型声明中。你还有另一种选择。你可以改为导入头文件，如下所示：

```objc
#import "XYPoint.h"
```

使用 @class 指令更高效，因为编译器不需要导入并因此处理整个 XYPoint.h 文件（尽管它相当小）；它只需要知道 XYPoint 是一个类的名称。如果你需要引用 XYPoint 类的某个方法（例如在实现部分中），@class 指令就不够了，因为编译器需要更多信息；它需要知道该方法接受多少个参数、它们的类型是什么，以及该方法的返回类型是什么。

所以请确保你理解这里 @class 指令的用法。它只是告诉编译器 XYPoint 是一个类的名称。这样，当它看到这一行时：

```objc
XYPoint *origin;
```

它就知道 origin 是一个名为 XYPoint 的类的对象。编译器在这一点上只需要知道这些。

让我们为你的新 XYPoint 类和 Rectangle 方法填空，以便你可以在程序中测试一切。首先，程序 8.4 显示了 XYPoint 类的实现文件。

首先，程序 8.4 显示了 Rectangle 类的新方法。

## 程序 8.4 Rectangle.m 添加的方法

```objc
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

以下是 XYPoint 和 Rectangle 类的完整定义，随后是一个用于试用它们的测试程序。

## 程序 8.4 XYPoint.h 接口文件

```objc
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

## 程序 8.4 XYPoint.m 实现文件

```objc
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

## 程序 8.4 Rectangle.h 接口文件

```objc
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

## 程序 8.4 Rectangle.m 实现文件

```objc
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

## 程序 8.4 测试程序

```objc
#import "Rectangle.h"
#import "XYPoint.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Rectangle *myRect = [[Rectangle alloc] init];
    XYPoint *myPoint = [[XYPoint alloc] init];

    [myPoint setX: 100 andY: 200];

    [myRect setWidth: 5 andHeight: 8];
    myRect.origin = myPoint;

    NSLog (@"Rectangle w = %i, h = %i", myRect.width, myRect.height);
    NSLog (@"Origin at (%i, %i)", myRect.origin.x, myRect.origin.y);

    NSLog (@"Area = %i, Perimeter = %i",
           [myRect area], [myRect perimeter]);

    [myRect release];
    [myPoint release];

    [pool drain];

    return 0;
}
```

## 程序 8.4 输出

```
Rectangle w = 5, h = 8
Origin at (100, 200)
Area = 40, Perimeter = 26
```

在 main 例程中，你分配并初始化了一个名为 myRect 的矩形和一个名为 myPoint 的点。使用 setX:andY: 方法，你将 myPoint 设置为 (100, 200)。在将矩形的宽度和高度分别设置为 5 和 8 之后，你调用了 setOrigin 方法，将矩形的原点设置为 myPoint 指示的点。然后，三个 NSLog 调用检索并打印这些值。表达式 myRect.origin.x 获取访问器方法 origin 返回的 XYPoint 对象，并应用点运算符来获取矩形原点的 x 坐标。以类似的方式，以下表达式检索矩形原点的 y 坐标：myRect.origin.y

## 拥有其对象的类

你能解释程序 8.5 的输出吗？

## 程序 8.5

```objc
#import "Rectangle.h"
#import "XYPoint.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Rectangle *myRect = [[Rectangle alloc] init];
    XYPoint *myPoint = [[XYPoint alloc] init];

    [myPoint setX: 100 andY: 200];

    [myRect setWidth: 5 andHeight: 8];
    myRect.origin = myPoint;

    NSLog (@"Origin at (%i, %i)", myRect.origin.x, myRect.origin.y);

    [myPoint setX: 50 andY: 50];
    NSLog (@"Origin at (%i, %i)", myRect.origin.x, myRect.origin.y);
    [myRect release];

    [pool drain];
    return 0;
}
```

## 程序 8.5 输出

```
Origin at (100, 200)
Origin at (50, 50)
```

你在程序中将 myPoint 从 (100, 200) 更改为 (50, 50)，显然这也更改了矩形的原点！但为什么会这样？你没有显式地重置矩形的原点，那么矩形的原点为什么会改变？如果你回到 setOrigin 方法的定义，也许你就会明白原因：

```objc
-(void) setOrigin: (XYPoint *) pt
{
    origin = pt;
}
```

当使用表达式调用 setOrigin 方法时：

```objc
myRect.origin = myPoint;
```

myPoint 的值作为参数传递给方法。这个值指向内存中存储此 XYPoint 对象的位置，如图 8.5 所示。

![](img/5fde706c2403471710635b881cbb8ab4_182_0.png)

## 图 8.5 内存中的 XYPoint myPoint

存储在 myPoint 内部的那个值（即指向内存的指针）被复制到方法内部定义的局部变量 pt 中。现在 pt 和 myPoint 都引用内存中存储的相同数据。图 8.6 说明了这一点。

![](img/5fde706c2403471710635b881cbb8ab4_182_1.png)

## 图 8.6 将矩形的原点传递给方法

当在方法内部将 origin 变量设置为 pt 时，pt 内部存储的指针被复制到实例变量 origin 中，如图 8.7 所示。





![](img/5fde706c2403471710635b881cbb8ab4_183_0.png)

### 图 8.7 设置矩形的原点

因为 myPoint 和 myRect 中存储的 origin 变量引用内存中的同一区域（局部变量 pt 也是如此），当你随后将 myPoint 的值更改为 (50, 50) 时，矩形的原点也会随之更改。

你可以通过修改 setOrigin 方法来避免这个问题，使其分配自己的点并将原点设置为该点。如下所示：

```
-(void) setOrigin: (XYPoint *) pt
{
    if ( ! origin )
        origin = [[XYPoint alloc] init];

    origin.x = pt.x;
    origin.y = pt.y;
}
```

该方法首先测试实例变量 origin 是否为非零（确保你理解这个测试以及所使用的逻辑否定运算符 !）。回顾一下，所有实例变量最初都设置为零。因此，当分配新的 Rectangle 对象时，其包括 origin 在内的实例变量将被设置为零。

如果 origin 为零，setOrigin 方法将分配并初始化一个新的 XYPoint 对象，并将其引用存储在 origin 中。

然后，该方法将新分配的 XYPoint 对象设置为方法参数的 x、y 坐标。请研究此方法，直到你完全理解其工作原理。

对 setOrigin 方法的更改意味着每个 Rectangle 实例现在拥有其 XYPoint 实例。尽管它现在负责为该 XYPoint 分配内存，但也应该负责释放该内存。一般来说，当一个类包含其他对象时，有时你会希望它拥有其中一些或全部对象。在矩形的情况下，Rectangle 类拥有其原点是合理的，因为这是矩形的基本属性。只有类的访问器方法才能设置或检索该原点。这与数据封装的概念一致。

但是，你如何释放 origin 所使用的内存呢？释放矩形对象的内存不会同时释放你为 origin 分配的内存。它会释放对该对象数据的引用，但不会释放数据本身。释放内存的一种方法是在 main 中插入如下行：

```
[[myRect origin] release];
```

这将释放 origin 方法返回的 XYPoint 对象。你必须在释放 Rectangle 对象本身的内存之前执行此操作，因为对象的内存释放后，对象中包含的任何变量都无效。因此，正确的代码序列如下：

```
[[myRect origin] release]; // Release the origin's memory
[myRect release]; // Release the rectangle's memory
```

自己记住要释放 origin 的内存有点麻烦。毕竟，分配它的人不是你，而是 Rectangle 类。在下一节“重写方法”中，你将学习如何让 Rectangle 类释放内存。

使用修改后的方法重新编译并重新运行程序 8.5 会产生如图 8.8 所示的错误消息。

![](img/5fde706c2403471710635b881cbb8ab4_184_0.png)

### 图 8.8 编译器错误消息

哎呀！这里的问题是，你在修改后的方法中引用了 XYPoint 类的一些实例变量，因此编译器需要比 @class 指令提供的更多关于它的信息。在这种情况下，你必须返回 Rectangle.h 头文件，并用导入替换该指令，如下所示：

```
#import "XYPoint.h"
```

| 程序 8.5B 输出 |
|---|
| 原点位于 (100, 200) |
| 原点位于 (100, 200) |

好多了。这次，在 main 中将 myPoint 的值更改为 (50, 50) 对矩形的原点没有影响，因为在 Rectangle 的 setOrigin: 方法中创建了点的副本。

顺便说一句，我们在这里没有合成 origin 方法，因为合成的 setOrigin: 方法的行为将与你最初编写的方法一样。也就是说，默认情况下，合成 setter 的操作只是简单地复制对象指针，而不是对象本身。

你可以合成另一种类型的 setter 方法，它确实会复制对象。但是，要做到这一点，你需要学习如何编写特殊的复制方法。我们将在第 17 章“内存管理”中重新讨论这个话题。

在离开本节之前，让我们考虑一下 Rectangle 类的 getter 方面。假设在你的程序 8.4 测试程序中，在设置 Rectangle 的值后插入了以下行：

```
XYPoint *theOrigin = myRect.origin;
theOrigin.x = 200;
theOrigin.y = 300;
```

你认为执行此代码后 myRect 的原点会发生什么？没错，它的原点将更改为 (200, 300)。getter 返回的 origin 对象是“脆弱的”。任何人更改其 x 或 y 值都会相应地更改矩形的 x 或 y 值。出于这个原因，编写返回对象的 getter 的最安全方法是实际复制对象并返回该副本。这样，你就可以防止实例变量被意外更改。我们不会在这里做这个更改，而是将其作为练习留给你。请注意，在返回对象之前复制对象会带来性能损失。在设计类时，你需要判断这种权衡是否值得。

## 重写方法

我们在本章前面提到过，你无法通过继承来删除或减少方法。但是，你可以通过重写来更改继承方法的定义。回到你的两个类，ClassA 和 ClassB，假设你想为 ClassB 编写自己的 initVar 方法。你已经知道 ClassB 将继承在 ClassA 中定义的 initVar 方法，但你能定义一个同名的新方法来替换继承的方法吗？答案是肯定的，你只需定义一个同名的新方法即可。与父类同名的方法定义将替换或重写继承的定义。你的新方法必须具有与你要重写的方法相同的返回类型，并采用相同数量和类型的参数。程序 8.6 显示了一个简单示例来说明这个概念。

程序 8.6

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
////////////////////////////////////////////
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
////////////////////////////////////////////
@implementation ClassB
-(void) initVar     // added method
{
    x = 200;
}
-(void) printVar
{
    NSLog (@"x = %i", x);
}
@end
////////////////////////////////////////////
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    ClassB *b = [[ClassB alloc] init];
    [b initVar];    // overrides overriding method in B
    [b printVar];   // reveal value of x;
    [pool drain];
    return 0;
}
```

### 程序 8.6 输出

```
x = 200
```

显然，消息 [b initVar]; 导致使用在 ClassB 中定义的 initVar 方法，而不是在 ClassA 中定义的方法，就像之前的示例那样。图 8.9 说明了这一点。

![](img/5fde706c2403471710635b881cbb8ab4_187_0.png)

## 哪个方法会被选中？

我们介绍了系统如何在层次结构中向上搜索以应用于对象的方法。如果你在不同类中有同名的方法，则根据消息接收者的类来选择正确的方法。程序 8.7 使用与之前相同的 ClassA 和 ClassB 类定义。

### 程序 8.7

```
#import <Foundation/Foundation.h>

// insert definitions for ClassA and ClassB here

int main (int argc, char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    ClassA *a = [[ClassA alloc] init];
    ClassB *b = [[ClassB alloc] init];

    [a printVar]; // uses ClassA method
    [a printVar]; // reveal value of x

    [b initVar]; // overriding ClassB method
    [b printVar]; // reveal value of x
    [a release];
    [b release];

    [pool drain];
    return 0;
}
```

构建此程序时，你会收到此警告消息：

> warning: 'ClassA' 可能不响应 '-printVar'。

发生了什么？我们在前一节中讨论过这个问题。请看一下 ClassA 的声明：



```
// ClassA declaration and definition

@interface ClassA: NSObject
{
    int x;
}

-(void) initVar;
@end
```

请注意，未声明 `printVar` 方法。该方法在 `ClassB` 中声明和定义。因此，尽管 `ClassB` 对象及其后代可以通过继承使用此方法，但 `ClassA` 对象不能，因为该方法在层次结构中更靠下的位置定义。

> **注意**
> 你可以通过某些方式强制使用此方法，但我们在此不深入探讨——此外，这也不是良好的编程实践。

回到我们的示例，让我们向 `ClassA` 添加一个 `printVar` 方法，以便你可以显示其实例变量的值：

```
// ClassA declaration and definition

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
    NSLog(@"x = %i", x);
}

@end
```

ClassB 的声明和定义保持不变。让我们再次尝试编译和运行此程序。

## 程序 8.7 输出

```
x = 100
x = 200
```

现在我们可以讨论实际示例了。首先，a 和 b 分别被定义为 ClassA 和 ClassB 对象。在分配和初始化后，向它发送一条消息，要求它应用 initVar 方法。该方法在 ClassA 的定义中定义，因此选择此方法。该方法只是将实例变量 x 的值设置为 100 并返回。接下来，你刚刚添加到 ClassA 的 printVar 方法被调用，以显示 x 的值。

与 ClassA 对象一样，ClassB 对象 b 被分配和初始化，其实例变量 x 被设置为 200，最后显示其值。

请务必理解如何根据 a 和 b 所属的类为它们选择合适的方法。这是 Objective-C 中面向对象编程的一个基本概念。

作为练习，考虑从 ClassB 中删除 printVar 方法。这样可行吗？为什么或为什么不？

## 重写 dealloc 方法和 super 关键字

既然你已经知道如何重写方法，让我们回到程序 8.5B，学习释放 origin 所占内存的更好方法。setOrigin: 方法现在分配其自己的 XYPoint origin 对象，你有责任释放其内存。程序 8.6 使用的方法是让 main 通过如下语句释放该内存：

```
[myRect origin] release;
```

你不必担心释放类的所有单个成员；你可以重写继承的 dealloc 方法（它从 NSObject 继承），并在其中释放 origin 的内存。

> 注意
> 你不重写 release 方法——而是重写 dealloc。正如你将在后面章节中学到的，release 有时会放弃对象使用的内存，有时不会。只有当没有其他对象引用该对象时，它才会放弃对象占用的内存。它通过调用对象的 dealloc 方法来实现此操作，该方法是在对象即将被销毁时系统实际调用的方法。

如果你决定重写 dealloc，你还必须确保不仅释放自己实例变量占用的内存，还要释放任何继承的实例变量占用的内存。

为此，你需要利用特殊关键字 super，它指的是消息接收者的父类。你可以向 super 发送消息以执行重写的方法。这是此关键字最常见的用法。因此，消息表达式

```
[super dealloc];
```

当在方法内部使用时，会调用父类中定义的（或继承的）dealloc 方法。（想想看——如果你改写 [self dealloc]，你将反复调用类中的同一方法——你会陷入无限循环。）

因此，为你的 Rectangle 类重写 dealloc 方法的策略是：首先释放 origin 占用的内存，然后调用父类的 dealloc 方法来完成工作。这是新方法：

```
-(void) dealloc
{
    if (origin)
        [origin release];
    [super dealloc];
}
```

dealloc 方法被定义为不返回值。在 dealloc 方法内部，在释放之前会测试 origin 是否非零。矩形的 origin 可能从未被设置；在这种情况下，它具有默认值零。然后我们调用父类的 dealloc 方法，这是 Rectangle 类如果没有重写就会继承的相同方法。

你也可以更简单地编写 dealloc 方法，如下所示：

```
-(void) dealloc
{
    [origin release];
    [super dealloc];
}
```

因为向 nil（零）对象发送消息是可以的。另外，你要小心在这里释放 origin 而不是 dealloc 它。如果没有其他对象使用 origin，该 release 消息最终仍会在 origin 上调用 dealloc 方法以释放其空间。

有了新方法，你现在只需释放分配的矩形，而无需担心它们包含的 XYPoint 对象。程序 8.5 中显示的两条 release 消息现在足以释放程序中分配的所有对象，包括 setOrigin: 创建的 XYPoint 对象：

```
[myRect release];
[myPoint release];
```

## 通过继承进行扩展：添加新的实例变量

你不仅可以添加新方法来有效扩展类的定义，还可以添加新的实例变量。在这两种情况下，效果都是累积的。你永远不能通过继承减去方法或实例变量；你只能添加——或者，在方法的情况下，添加或重写。

让我们回到我们简单的 ClassA 和 ClassB 类并做一些更改。向 ClassB 添加一个新的实例变量 y，如下所示：

```
@interface ClassB: ClassA
{
    int y;
}

-(void) printVar;
@end
```

尽管 ClassB 根据前面的声明可能看起来只有一个名为 y 的实例变量，但实际上它有两个：它从 ClassA 继承变量 x 并添加其自身的实例变量 y。

> **注意**
> 当然，它也有从 NSObject 类继承的实例变量，但我们暂时选择忽略这个细节。

让我们将此整合到一个简单的示例中来说明这个概念（参见程序 8.8）。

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
    NSLog(@"x = %i", x);
    NSLog(@"y = %i", y);
}
@end

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    ClassB *b = [[ClassB alloc] init];

    [b initVar]; // uses overriding method in ClassB
    [b printVar]; // reveal values of x and y;

    [b release];
    [pool drain];
    return 0;
}
```

## 程序 8.8 输出

x = 200
y = 300

ClassB 对象 b 通过调用在 ClassA 中定义的 initVar 方法进行初始化。请回顾，此方法重写了 ClassA 的 initVar 方法。该方法还将从 ClassA 继承的 x 的值设置为 200，并将在 ClassB 中定义的 y 的值设置为 300。接下来，使用 printVar 方法显示这两个实例变量的值。

关于响应消息选择正确方法的想法，还有更多细微之处，特别是当接收者可以是几个类中的一个时。这是一个称为动态绑定的强大概念，是下一章的主题。

那么，回顾一下，你为什么要创建子类？这里有三个原因：

- 1. 你想扩展类的功能，也许通过添加一些新方法和/或实例变量。

- 2. 你想制作类的专用版本（例如，特定类型的图形对象）。

- 3. 你需要通过重写一个或多个方法来更改类的默认行为。

## 抽象类

结束本章，比介绍一些术语更好的方式是什么？我们在此介绍它，因为它与继承概念直接相关。

有时创建类只是为了让别人更容易创建子类。

因此，这些类被称为抽象类，或者等价地，抽象超类。方法和实例变量在类中定义，但没有人期望实际从该类创建实例。例如，考虑根对象 NSObject。你能想到从该类定义对象有什么用吗？

第二部分“Foundation 框架”中涵盖的 Foundation 框架，有几个这样的所谓抽象类。例如，Foundation 的 NSNumber 类是一个抽象类，它是为将数字作为对象来处理而创建的。整数和浮点数通常具有不同的存储要求。NSNumber 为每种数值类型存在单独的子类。由于这些子类（与它们的抽象超类不同）实际存在，因此被称为具体子类。每个具体子类都属于 NSNumber 类的范畴，并统称为簇。当你向 NSNumber 类发送消息以创建新的整数对象时，将使用适当的子类来分配整数对象所需的存储并适当设置其值。这些子类实际上是私有的。你不会直接访问它们；它们是通过抽象超类间接访问的。抽象超类为处理所有类型的数字对象提供了一个通用接口，并使你免去了需要知道数字对象中存储的是哪种数字类型以及如何设置和检索其值的负担。

诚然，这场讨论可能有点“抽象”（抱歉）；别担心——这里只需基本掌握该概念即可。

## 练习

- 1. 向程序 8.1 添加一个名为 ClassC 的新类，它是 ClassB 的子类。编写一个 initVar 方法，将其实例变量 x 的值设置为 300。编写一个测试例程，声明 ClassA、ClassB 和 ClassC 对象并调用它们各自的 initVar 方法。





- 2. 处理高分辨率设备时，你可能需要使用一种坐标系统，它允许你将点指定为浮点数值，而不是简单的整数（iOS 使用一种名为 `CGRect` 的结构体来处理矩形。使用此类矩形时，所有坐标和尺寸都表示为浮点数）。修改本章中的 `XYPoint` 和 `Rectangle` 类，使其能够处理浮点数。矩形的宽度、高度、面积和周长也都应使用浮点数。

- 3. 修改程序 8.1，添加一个名为 `ClassB2` 的新类，它与 `ClassB` 一样，是 `ClassA` 的子类。
  - 你能说出 `ClassB` 和 `ClassB2` 之间的关系吗？
  - 识别 `NSObject` 类、`ClassA`、`ClassB` 和 `ClassB2` 之间的层次关系。
  - `ClassB` 的超类是什么？
  - `ClassB2` 的超类是什么？
  - 一个类可以有多少个子类，可以有多少个超类？

- 4. 为 `Rectangle` 类编写一个名为 `translate:` 的方法，该方法接受一个 `XYPoint` 对象作为参数。让它按指定向量平移矩形的原点。注意：平移仅仅是将点从一个位置移动到另一个位置。

- 5. 定义一个名为 `GraphicObject` 的新类，并将其设为 `NSObject` 的子类。在新类中按如下方式定义实例变量：

```
int fillColor; // 32-bit color
BOOL filled; // Is the object filled?
int lineColor; // 32-bit line color
```

编写方法来设置和获取先前定义的变量。

将 `Rectangle` 类设为 `GraphicObject` 的子类。

定义新类 `Circle` 和 `Triangle`，它们也是 `GraphicObject` 的子类。编写方法来设置和获取这些对象的各种参数，并计算圆的周长和面积，以及三角形的周长和面积。

- 6. 为 `Rectangle` 类编写一个名为 `containsPoint:` 的方法，该方法接受一个 `XYPoint` 对象作为参数：

```
-(BOOL) containsPoint: (XYPoint *) aPoint;
```

如果矩形包围指定点，则该方法返回 `BOOL` 值 `YES`；否则返回 `NO`。

- 7. 为 `Rectangle` 类编写一个名为 `intersect:` 的方法，该方法接受一个矩形作为参数，并返回一个表示两个矩形重叠区域的矩形。例如，给定图 8.10 中所示的两个矩形，该方法应返回一个矩形，其原点位于 (400, 420)，宽度为 50，高度为 60。

如果矩形不相交，则返回一个宽度和高度均为零且原点位于 (0, 0) 的矩形。

![](img/5fde706c2403471710635b881cbb8ab4_195_0.png)

图 8.10 相交的矩形

- 8. 为 `Rectangle` 类编写一个名为 `draw` 的方法，该方法使用短划线和竖线字符绘制矩形。以下代码序列

```
Rectangle *myRect = [[Rectangle alloc] init];
[myRect setWidth: 10 andHeight: 3];
[myRect draw];
[myRect release];
```

将产生以下输出：

![](img/5fde706c2403471710635b881cbb8ab4_195_1.png)

> **注意**
> 你应该使用 printf 来绘制字符，因为 NSLog 每次调用时都会显示一个新行。

此页故意留空

# 多态性、动态类型和动态绑定

本章将介绍 Objective-C 语言的那些特性，这些特性使其成为一门功能强大的编程语言，并使其区别于 C++ 等其他面向对象编程语言。本章描述了三个关键概念：多态性、动态类型和动态绑定。多态性使得程序可以这样开发：不同类的对象可以定义共享同一名称的方法。动态类型将对象所属类的确定推迟到程序执行时。动态绑定将对对象调用的实际方法的确定推迟到程序执行时。

### 多态性：同名，不同类

程序 9.1 显示了一个名为 Complex 的类的接口文件，该类用于在程序中表示复数。

### 程序 9.1 接口文件 Complex.h

```
// Interface file for Complex class

#import <Foundation/Foundation.h>

@interface Complex: NSObject
{
    double real,
    double imaginary;
}

@property double real, imaginary;
-(void) print;
-(void) setReal: (double) a andImaginary: (double) b;
-(Complex *) add: (Complex *) f;
@end
```

你应该已在第 7 章“更多关于类”的练习 6 和 7 中完成了该类的实现部分。我们添加了一个额外的 setReal:andImaginary: 方法，以便你可以用单条消息设置数字的实部和虚部，同时也合成访问器方法。如下所示。

### 程序 9.1 实现文件 Complex.m

```
// Implementation file for Complex class

#import "Complex.h"

@implementation Complex

@synthesize real, imaginary;

- (void) print
{
    NSLog(@"(%g + %gi)", real, imaginary);
}

- (void) setReal: (double) a andImaginary: (double) b
{
    real = a;
    imaginary = b;
}

-(Complex *) add: (Complex *) f
{
    Complex *result = [[Complex alloc] init];

    result.real = real + f.real;
    result.imaginary = imaginary + f.imaginary;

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
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *f1 = [[Fraction alloc] init];
    Fraction *f2 = [[Fraction alloc] init];
    Fraction *fracResult;

    Complex *c1 = [[Complex alloc] init];
    Complex *c2 = [[Complex alloc] init];
    Complex *compResult;

    [f1 setTo: 1 over: 10];
    [f2 setTo: 2 over: 15];

    [c1 setReal: 18.0 andImaginary: 2.5];
    [c2 setReal: -5.0 andImaginary: 3.2];

    // add and print 2 complex numbers
    [c1 print]; NSLog(@" = "); [c2 print];
    NSLog(@"\n\n");
    compResult = [c1 add: c2];
    [compResult print];
    NSLog(@"\n");

    [c1 release];
    [c2 release];
    [compResult release];

    // add and print 2 fractions
    [f1 print]; NSLog(@" + "); [f2 print];
    fracResult = [f1 add: f2];
    [fracResult print];

    [f1 release];
    [f2 release];
    [fracResult release];

    [pool drain];
    return 0;
}
```

### 程序 9.1 输出

```
18 + 2.5i
+
-5 + 3.2i
------------
13 + 5.7i

1/10
+
2/15
------
7/30
```

请注意，Fraction 和 Complex 类都包含 `add:` 和 `print` 方法。因此，在执行消息表达式时

```
compResult = [c1 add: c2];
[compResult print];
```

系统如何知道执行哪些方法？很简单：Objective-C 运行时知道第一条消息的接收者 c1 是一个 Complex 对象。因此，它会选择为 Complex 类定义的 `add:` 方法。

Objective-C 运行时系统还确定 compResult 是一个 Complex 对象，因此它会选择 Complex 类中定义的 `print` 方法来显示加法结果。同样的讨论适用于以下消息表达式：

```
fracResult = [f1 add: f2];
[fracResult print];
```

> **注意**
> 如第 13 章“底层 C 语言特性”中更详细地描述，系统始终携带有关对象所属类的信息。这使它能够在运行时而不是编译时做出这些关键决策。

根据 f1 和 fracResult 的类，会选择 Fraction 类中相应的方法来计算消息表达式。

如前所述，跨不同类共享同一方法名称的能力称为多态性。多态性使你能够开发一组类，每个类都可以响应同一方法名称。每个类定义都封装了响应该特定方法所需的代码，这使其独立于其他类定义。这还使你能够稍后添加可以响应同名方法的新类。

> **注意**
> 在离开本节之前，请注意，Fraction 和 Complex 类都应负责释放其 `add:` 方法生成的结果，而不是测试程序。事实上，这些对象可能应该自动释放。我们将在第 17 章“内存管理”中详细讨论这一点。

## 动态绑定和 id 类型

第 4 章简要介绍了 `id` 数据类型，并指出它是一种通用对象类型。也就是说，`id` 可用于存储属于任何类的对象。这种数据类型的真正威力在于在程序执行期间，以这种方式在变量中存储不同类型的对象。请研究程序 9.2 及其相关输出。

### 程序 9.2 测试程序 main.m

```
// Illustrate Dynamic Typing and Binding

#import "Fraction.h"
#import "Complex.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
```





id dataValue;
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

## 程序 9.2 输出

2/5
10 + 2.5i

变量 dataValue 被声明为 id 对象类型。因此，dataValue 可用于保存程序中任何类型的对象。请注意，声明行中未使用星号：

```
id dataValue;
```

分数 f1 设置为 2/5，复数 c1 设置为 (10 + 2.5i)。赋值

```
dataValue = f1;
```

将分数 f1 存储在 dataValue 中。那么，你可以对 dataValue 做什么呢？嗯，你可以使用 dataValue 调用任何可用于 Fraction 对象的方法，即使 dataValue 的类型是 id 而不是 Fraction。但是，如果 dataValue 可以存储任何类型的对象，系统如何知道调用哪个方法呢？也就是说，当它遇到消息表达式

```
[dataValue print];
```

它如何知道调用哪个 print 方法？你为 Fraction 和 Complex 类都定义了 print 方法。

如前所述，答案在于 Objective-C 系统始终跟踪对象所属的类。这也在于动态类型和动态绑定的概念——也就是说，系统在运行时而不是编译时动态决定对象的类，因此决定调用哪个方法。

因此，在程序执行期间，系统在向 dataValue 发送 print 消息之前，首先检查 dataValue 内部存储的对象的类。在程序 9.2 的第一种情况中，该变量包含一个 Fraction 对象，因此使用 Fraction 类中定义的 print 方法。这由程序的输出验证。

在第二种情况下，发生同样的事情。首先，复数 c1 被赋值给 dataValue。接下来，执行以下消息表达式：

```
[dataValue print];
```

这一次，因为 dataValue 包含属于 Complex 类的对象，所以从该类中选择相应的 print 方法进行执行。

这是一个简单的示例，但你可以将此概念推广到更复杂的应用中。当与多态性结合时，动态绑定和动态类型使你能够轻松编写代码，向不同类的对象发送相同的消息。

例如，你可以考虑一个 draw 方法，用于在屏幕上绘制图形对象。你可能为每个图形对象定义不同的 draw 方法，例如文本、圆形、矩形、窗口等等。例如，如果要绘制的特定对象存储在名为 currentObject 的 id 变量中，你可以简单地向它发送 draw 消息来在屏幕上绘制它：

```
[currentObject draw];
```

你甚至可以先对其进行测试，以确保 currentObject 中存储的对象确实响应 draw 方法。你将在本章后面的“询问关于类的问题”部分中看到如何做到这一点。

## 编译时与运行时检查

因为 id 变量中存储的对象类型在编译时可能不确定，因此某些测试会推迟到运行时——即程序执行期间。

考虑以下代码序列：

```
Fraction *f1 = [[Fraction alloc] init];
[f1 setReal: 10.0 andImaginary: 2.5];
```

回想一下，setReal:andImaginary: 方法适用于复数而不是分数，因此在编译包含此行的程序时会发出以下消息：

> "Fraction' may not respond to 'setReal:andImaginary:'"

Objective-C 编译器知道 f1 是一个 Fraction 对象，因为它已这样声明。它还知道，当它看到消息表达式时

```
[f1 setReal: 10.0 andImaginary: 2.5];
```

Fraction 类没有 setReal:andImaginary: 方法（也没有继承一个）。因此，它会发出先前显示的警告消息。

现在考虑以下代码序列：

```
id dataValue = [[Fraction alloc] init];
...
[dataValue setReal: 10.0 andImaginary: 2.5];
```

这些行不会从编译器产生警告消息，因为编译器在处理源文件时不知道 dataValue 内部存储的是什么类型的对象（不，编译器看不到之前一个 Fraction 对象被存储在该变量中！）。

直到你运行包含这些行的程序时，才会报告错误消息。程序会崩溃，错误包含一堆行，其中一行如下所示：

```
-[Fraction setReal:andImaginary:]: unrecognized selector sent to instance 0x103f00
```

当程序执行时，系统首先检查 dataValue 内部存储的对象类型。因为 dataValue 中存储了一个 Fraction，运行时系统会在 Fraction 类中查找定义的 setReal:andImaginary: 方法。因为它找不到这样的方法，所以会发出先前显示的错误消息，程序被终止。

## id 数据类型和静态类型

如果 id 数据类型可用于存储任何对象，为什么不将所有对象都声明为 id 类型呢？出于几个原因，你不想养成过度使用这种通用类数据类型的习惯。

首先，当你定义一个变量为特定类的对象时，你正在使用所谓的静态类型。单词 static 指的是变量中将存储的对象类型被显式声明这一事实。因此，存储在该类型中的对象的类是预定的，即静态的。当你使用静态类型时，编译器会尽力确保变量在整个程序中被一致地使用。编译器可以检查以确保应用于对象的方法由该类定义或继承；如果不是，它会发出警告消息。因此，当你在程序中声明一个名为 myRect 的 Rectangle 变量时，编译器会检查你在 myRect 上调用的任何方法是在 Rectangle 类中定义的，还是从其超类继承的。

> **注意**
> 某些技术使得可以调用由变量指定的方法，在这种情况下，编译器无法为你检查这一点。

但是，如果这个检查在运行时无论如何都会为你执行，为什么你要关心静态类型呢？你关心是因为在程序的编译阶段发现错误，比在执行阶段发现错误更好。如果你把它留到运行时，当错误发生时，你可能甚至不是运行程序的人。如果你的程序投入生产，某个可怜的、毫无戒心的用户可能会在运行程序时发现，某个特定对象不认识某个方法，导致程序在她那里崩溃。

使用静态类型的另一个原因是，它使你的程序更易读。

考虑以下声明：

```
id f1;
versus
Fraction *f1;
```

你认为哪个更易懂——也就是说，哪个更清楚地说明了变量 f1 的预期用途？静态类型与有意义的变量名（我们在前面的示例中故意没有选择）的结合，可以很大程度上使我们的程序更具自我文档性。

## 动态类型下的参数和返回类型

如果你使用动态类型来调用方法，请注意以下规则：如果同名方法在多个类中实现，每个方法必须在每个参数的类型和返回值的类型上达成一致，以便编译器可以为你的消息表达式生成正确的代码。

编译器会对其看到的每个类声明进行一致性检查。如果一个或多个方法在参数或返回类型上存在冲突，编译器会发出警告消息。例如，Fraction 和 Complex 类都包含 add: 方法。但是，Fraction 类将其参数作为 Fraction 对象并返回一个 Fraction 对象，而 Complex 类接受并返回一个 Complex 对象。如果 frac1 和 myFract 是 Fraction 对象，而 compl 和 myComplex 是 Complex 对象，那么诸如

```
result = [myFract add: frac1];
```

和

```
result = [myComplex add: compl];
```

的语句不会引起任何问题。这是因为，在这两种情况下，消息的接收者都是静态类型的，编译器可以检查在接收者的类中定义的方法是否被一致地使用。

如果 dataValue1 和 dataValue2 是 id 变量，语句

```
result = [dataValue1 add: dataValue2];
```

会导致编译器生成代码，通过做出假设来将参数传递给 add: 方法并处理其返回值。

在运行时，Objective-C 运行时系统将检查 dataValue1 内部存储的对象的实际类，并从正确的类中选择适当的方法来执行。但是，在更一般的情况下，编译器可能会生成错误的代码来将参数传递给方法或处理其返回值。例如，如果一个方法将对象作为其参数，而另一个方法将浮点值作为其参数，就会发生这种情况。或者



if one method returned an object and the other returned an integer, for example. If the inconsistency between two methods is just a different type of object (for example, the Fraction’s add: method takes a Fraction object as its argument and returns one, and the Complex’s add: method takes and returns a Complex object), the compiler will still generate the correct code because memory addresses (that is, pointers) are passed as references to objects anyway.

## 关于类的提问

当你开始使用可能包含不同类对象的变量时，你可能需要提出诸如以下的问题：

- Is this object a rectangle?
- Does this object support a print method?
- Is this object a member of the Graphics class or one of its descendants?

然后你可以利用这些问题的答案来执行不同的代码序列、避免错误，或在程序运行时检查程序的完整性。

表 9.1 总结了 NSObject 类支持的一些用于提出此类问题的基本方法。在此表中，class-object 是一个类对象（通常使用 class 方法生成），而 selector 是 SEL 类型的值（通常使用 @selector 指令创建）。

| Method | Question or Action |
|---|---|
| -[BOOL] isKindOfClass: class-object | 对象是 class-object 的成员还是其后代？ |
| -[BOOL] isMemberOfClass: class-object | 对象是 class-object 的成员吗？ |
| -[class-object] respondsToSelector: selector | 对象能否响应 selector 指定的方法？ |
| +[BOOL] instancesRespondToSelector: selector | 指定类的实例能否响应 selector？ |
| +[BOOL] isSubclassOfClass: class-object | 对象是指定类的子类吗？ |
| -(id) performSelector: selector | 应用 selector 指定的方法。 |
| -(id) performSelector: selector withObject: object | 应用 selector 指定的方法，并传递参数 object。 |
| -(id) performSelector: selector withObject: object1 withObject: object2 | 应用 selector 指定的方法，并传递参数 object1 和 object2。 |

此处未介绍其他方法。一种方法允许你询问对象是否符合某个协议（参见第 11 章，“分类和协议”）。其他方法允许你询问关于动态解析方法的问题（本文未介绍）。

要从类名或另一个对象生成类对象，你向它发送 class 消息。因此，要从名为 Square 的类获取类对象，你编写如下内容：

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

要查看变量 myFract 是否是 Fraction 类对象，你测试表达式的结果，如下所示：

```
[myFract isMemberOfClass: [Fraction class]]
```

要生成表 9.1 中列出的所谓选择器之一，你将 @selector 指令应用于方法名。例如，以下内容为名为 alloc 的方法生成一个 SEL 类型的值，该方法是你已知从 NSObject 类继承的方法：

```
@selector (alloc)
```

以下表达式为你在 Fraction 类中实现的 setTo:over: 方法生成一个选择器（请记住方法名中的那些冒号字符）：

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

在此示例中，由 SEL 变量 action 指示的方法被发送到存储在 graphicObject 中的任何图形对象。presumably，action 在程序执行期间可能会变化——也许基于用户的输入——尽管我们将 action 显示为 draw。为了首先确保对象可以响应 action，你可能想使用类似以下的内容：

```
if ([graphicObject respondsToSelector: action] == YES)
    [graphicObject performSelector: action]
else
    // error handling code here
```

**注意**

respondsToSelector: 方法在 iOS 中被广泛用于实现委托概念。如你在第 10 章“更多关于变量和数据类型”中将学到的，系统通常会让你在类中实现一个或多个方法来处理某些事件或提供某些信息（例如表格中的节数）。为了确定你是否确实实现了特定方法，系统将使用 respondsToSelector: 来查看是否可以将事件处理委托给你的方法。如果你没有实现该方法，它将自行处理该事件，使用定义为默认行为的内容。

你还可以采用其他策略：你可以使用 forwardInvocation: 方法将消息转发给另一个对象来处理，但介绍如何做到这一点超出了本文的范围。

程序 9.3 询问了第 8 章“继承”中定义的 Square 和 Rectangle 类的一些问题。在查看实际输出之前，尝试预测此程序的结果（不要偷看！）。

### Program 9.3

```
#import "Square.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Square *mySquare = [[Square alloc] init];

    // isMemberOf:

    if ( [mySquare isMemberOfClass: [Square class]] == YES )
        NSLog (@"mySquare is a member of Square class");

    if ( [mySquare isMemberOfClass: [Rectangle class]] == YES )
        NSLog (@"mySquare is a member of Rectangle class");

    if ( [mySquare isMemberOfClass: [NSObject class]] == YES )
        NSLog (@"mySquare is a member of NSObject class");

    // isKindOf:

    if ( [mySquare isKindOfClass: [Square class]] == YES )
        NSLog (@"mySquare is a kind of Square");

    if ( [mySquare isKindOfClass: [Rectangle class]] == YES )
        NSLog (@"mySquare is a kind of Rectangle");

    if ( [mySquare isKindOfClass: [NSObject class]] == YES )
        NSLog (@"mySquare is a kind of NSObject");

    // respondsTo:

    if ( [mySquare respondsToSelector: @selector (setSide:)] == YES )
        NSLog (@"mySquare responds to setSide: method");

    if ( [mySquare respondsToSelector: @selector (setWidth:andHeight:)] == YES )
        NSLog (@"mySquare responds to setWidth:andHeight: method");

    if ( [Square respondsToSelector: @selector (alloc)] == YES )
        NSLog (@"Square class responds to alloc method");

    // instancesRespondTo:

    if ([Rectangle instancesRespondToSelector: @selector (setSide:)] == YES)
        NSLog (@"Instances of Rectangle respond to setSide: method");

    if ([Square instancesRespondToSelector: @selector (setSide:)] == YES)
        NSLog (@"Instances of Square respond to setSide: method");

    if ([Square isSubclassOfClass: [Rectangle class]] == YES)
        NSLog (@"Square is a subclass of a rectangle");

    [mySquare release];
    [pool drain];
    return 0;
}
```

确保使用第 8 章中介绍的 Square、Rectangle 和 XYPoint 类的实现文件来构建此程序。

### Program 9.3 Output

```
mySquare is a member of Square class
mySquare is a kind of Square
mySquare is a kind of Rectangle
mySquare is a kind of NSObject
mySquare responds to setSide: method
mySquare responds to setWidth:andHeight: method
Square class responds to alloc method
Instances of Square respond to setSide: method
Square is a subclass of a rectangle
```




程序 9.3 的输出应该很清楚。请记住，`isMemberOfClass:` 测试类的直接成员关系，而 `isKindOfClass:` 检查继承层次结构中的成员关系。因此，`mySquare` 是 `Square` 类的成员——但它也是 `Square`、`Rectangle` 和 `NSObject` 的“种类”，因为它存在于该类层次结构中（显然，所有对象在 `NSObject` 类上执行 `isKindOf:` 测试时都应该返回 YES，除非你定义了新的根对象）。测试

```
if ( [Square respondsToSelector: @selector (alloc)] == YES )
```

测试类 `Square` 是否响应类方法 `alloc`，它确实响应，因为它是从根对象 `NSObject` 继承的。请记住，你始终可以在消息表达式中直接使用类名作为接收者，并且不需要在前面的表达式中写出这一点（如果你愿意，当然也可以写）：

```
[Square class]
```

这是唯一可以这样做的地方。在其他地方，你需要应用 `class` 方法来获取类对象。

## 使用 @try 进行异常处理

良好的编程实践要求你尽量预见程序中可能出现的问题。你可以通过测试可能导致程序异常终止的条件并处理这些情况来做到这一点，例如记录一条消息并优雅地终止程序，或采取其他纠正措施。例如，你在本章前面已经看到如何测试对象是否响应特定消息。在错误避免的情况下，在程序执行期间执行此测试可以使你避免向对象发送无法识别的消息。当尝试发送这样的无法识别的消息时，你的程序通常会立即抛出所谓的异常并终止。

### 程序 9.4

```
#import "Fraction.h"

int main (int argc, char *argv [])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *f = [[Fraction alloc] init];
    [f noSuchMethod];
    NSLog (@"Execution continues!");
    [f release];
    [pool drain];
    return 0;
}
```

尽管你会收到警告消息，但可以继续运行程序。如果你这样做，可以预期程序会异常终止，并出现类似以下的错误：

### 程序 9.4 输出

```
*** Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '-[Fraction noSuchMethod:]: unrecognized selector sent to instance 0x1035f00' ***
```

为了避免在出现这种情况时程序异常终止，你可以将一条或多条语句放入一个特殊的语句块中，其格式如下：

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

@try 块中的每条语句都会正常执行。但是，如果块中的某条语句抛出异常，程序不会终止，而是立即转到 @catch 块并继续执行。在该块中，你可以处理异常。这里一种合理的操作顺序是记录错误消息、清理资源并终止执行。

### 程序 9.5 异常处理

```
#import "Fraction.h"

int main (int argc, char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *f = [[Fraction alloc] init];

    @try {
        [f noSuchMethod];
    }
    @catch (NSException *exception) {
        NSLog(@"Caught %@", [exception name], [exception reason]);
    }

    NSLog (@"Exception continues!");
    [f release];
    [pool drain];

    return 0;
}
```

### 程序 9.5 输出

```
*** [Fraction noSuchMethod: unrecognized selector sent to instance 0x103280
Caught NSInvalidArgumentException: -[Fraction noSuchMethod:
unrecognized selector sent to instance 0x103280
Execution continues!
```

当异常发生时，@catch 块会被执行。一个包含异常信息的 NSException 对象会作为参数传入该块。如你所见，name 方法获取异常的名称，reason 方法提供异常的原因（运行时系统也之前自动打印过）。

在 @catch 块中的最后一条语句执行完毕后（这里只有一条），程序会继续执行紧随块之后的语句。在此示例中，我们执行一个 NSLog 调用来验证执行已继续且未被终止。

这是一个非常简单的示例，用于说明如何在程序中捕获异常。可以使用 @finally 块来包含无论 @try 块中的语句是否抛出异常都要执行的代码。

@throw 指令使你能够抛出自己的异常。你可以使用它来抛出特定异常，或者在 @catch 块内部抛出将你带入该块的同一异常，如下所示：

```
@throw;
```

你可能希望在自己处理完异常后（例如执行清理工作后）这样做。然后你可以让系统处理其余工作。

你可以拥有多个按顺序排列的 @catch 块，用于捕获和处理不同类型的异常。

一般来说，你不希望程序运行时发生异常。因此，在错误发生之前进行测试被认为比在错误发生后捕获它们更好的编程实践。在方法中测试错误并返回某个值作为错误指示器，也比抛出异常更好。抛出异常会消耗大量系统资源，因此 Apple 通常不建议不必要地使用异常（例如，你不希望仅因为无法打开文件就抛出异常）。

## 练习

- 1. 如果在执行加法之后（但在释放 `compResult` 之前）将消息表达式 `[compResult reduce];` 插入到程序 9.1 中，会发生什么？尝试一下看看。

- 2. 程序 9.2 中定义的变量 `dataValue` 是否可以赋值为你在第 8 章中定义的 `Rectangle` 对象？也就是说，语句 `dataValue = [[Rectangle alloc] init];` 是否有效？为什么或为什么不？

- 3. 为你在第 8 章中定义的 `XYPoint` 类添加一个 `print` 方法。使其以 (x, y) 格式显示点。然后修改程序 9.2 以包含一个 `XYPoint` 对象。让修改后的程序创建一个 `XYPoint` 对象，设置其值，将其赋给 `id` 变量 `dataValue`，然后显示其值。

- 4. 根据本章中关于参数和返回类型的讨论，修改 `Fraction` 和 `Complex` 类中的两个 `add:` 方法，使其接受并返回 `id` 对象。然后编写一个程序，包含以下代码序列：`result = [dataValue1 add: dataValue2]; [result print];` 这里，`result`、`dataValue1` 和 `dataValue2` 都是 `id` 对象。确保在程序中适当设置 `dataValue1` 和 `dataValue2`，并在程序终止前释放所有对象。

> **注意** 你必须将方法名称改为 `add:` 以外的名称。这是因为系统的 `NSObjectController` 类也有一个 `add:` 方法。如前所述，在本章“使用动态类型的参数和返回类型”部分中，如果不同类中存在同名的多个方法，且接收者的类型在编译时未知，编译器将执行一致性检查，以确保同名方法的参数和返回类型一致。

- 5. 鉴于你在本文中一直使用的 Fraction 和 Complex 类定义以及以下定义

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




本页故意留空

# 关于变量和数据类型的更多内容

在本章中，我们将更详细地介绍变量作用域、对象的初始化方法以及数据类型。对象的初始化值得特别关注，我们将在此给予说明。我们在第7章“关于类的更多内容”中简要讨论了实例变量以及静态变量和局部变量的作用域。我们将在此更多地讨论静态变量，并介绍全局变量和外部变量的概念。此外，你可以向Objective-C编译器提供某些指令，以更精确地控制实例变量的作用域。我们也将在本章中介绍这些指令。

## 初始化对象

你以前见过这种模式：你为对象分配一个新实例，然后对其进行初始化，使用类似下面的熟悉序列：

```
Fraction *myFract = [[Fraction alloc] init];
```

调用这两个方法后，你通常会给新对象赋一些值，如下所示：

```
[myFract setTo: 1 over: 3];
```

初始化对象然后将其设置为某些初始值的过程通常合并为一个方法。例如，你可以定义一个initWithOver:方法，它初始化一个分数，并将其分子和分母设置为提供的两个参数。

包含许多方法和实例变量的类通常也有多个初始化方法。例如，Foundation框架的NSArray类包含以下六个初始化方法：

```
initWithArray:
initWithArray:copyItems:
initWithContentsOfFile:
initWithContentsOfURL:
initWithObjects:
initWithObjects:count:
```

数组可能会被分配，然后使用类似下面的序列进行初始化：

```
myArray = [[NSArray alloc] initWithArray: myOtherArray];
```

类中所有初始化方法都以init...开头是常见做法。如你所见，NSArray的初始化方法遵循这一约定。编写初始化方法时，你应该遵循以下两种策略。

如果你的类包含多个初始化方法，其中一个应该是你的指定初始化方法，所有其他初始化方法都应该使用它。通常，这是你最复杂的初始化方法（通常是接受参数最多的那个）。创建指定初始化方法可以将主要的初始化代码集中在一个方法中。任何子类化你的类的人随后都可以覆盖你的指定初始化方法，以确保新实例被正确初始化。

确保任何继承的实例变量都能被正确初始化。做到这一点的最简单方法是先调用父类的指定初始化方法，这通常是init。之后，你可以初始化自己的实例变量。

基于上述讨论，你Fraction类的初始化方法initWithOver:可能如下所示：

```
-(Fraction *) initWith: (int) n over: (int) d
{
    self = [super init];

    if (self)
        [self setTo: n over: d];

    return self;
}
```

此方法首先调用父类初始化方法，即NSObject的init方法（请回顾，这是Fraction的父类）。你必须将结果赋回self，因为初始化方法有权更改或移动内存中的对象。

在super初始化并成功（由返回非零值表示）后，你使用setTo:over:方法设置Fraction的分子和分母。与其他初始化方法一样，你需要返回初始化后的对象，这里也是如此。

## 程序 10.1

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *a, *b;

    a = [[Fraction alloc] initWith: 1 over: 3];
    b = [[Fraction alloc] initWith: 3 over: 7];

    [a print];
    [b print];

    [a release];
    [b release];

    [pool drain];

    return 0;
}
```

## 程序 10.1 输出

1/3
3/7

为了遵循前面关于指定初始化方法的规则，你还应该在Fraction类中覆盖init。如果你的类可能被子类化，这一点尤其重要。init方法可能如下所示：

```
-(id) init
{
    return [self initWith: 0 over: 0];
}
```

这里我们覆盖了一个继承的方法，因此你会回想起，在这种情况下我们不需要在接口部分声明init。另外，请注意init被定义为返回id类型。这是为可能被子类化的类编写init方法的一般规则。在这种情况下，你不想硬编码类名，因为子类不会是与父类相同的类的对象。为了保持一致，你应该回到initWith:over:方法并将其返回类型更改为id。

当你的程序开始执行时，它会向所有类发送initialize消息。如果你有一个类及其相关子类，父类会先收到该消息。该消息只发送一次给每个类，并且保证在向类发送任何其他消息之前发送。其目的是让你在此时执行任何类初始化。例如，你可能希望此时初始化与该类关联的一些静态变量。

## 作用域再探

你可以通过多种方式影响程序中变量的作用域。你可以对实例变量以及定义在函数内部或外部的普通变量这样做。在以下讨论中，我们使用术语_模块_来指代包含在单个源文件中的任意数量的方法或函数定义。

## 控制实例变量作用域的指令

到现在为止，你知道实例变量的作用域仅限于为类定义的实例方法。因此，任何实例方法都可以直接按名称访问其实例变量，而无需做任何特殊操作。

你还知道实例变量会被子类继承。继承的实例变量也可以从该子类中定义的任何方法内直接按名称访问。同样，这无需做任何特殊操作。

你可以在接口部分声明实例变量时，在其前面放置四个指令，以更精确地控制其作用域：

- @protected—在类及其任何子类中定义的方法可以直接访问随后的实例变量。这是默认情况。
- @private—在类中定义的方法可以直接访问随后的实例变量，但子类不能。
- @public—在类及其他任何类或模块中定义的方法可以直接访问随后的实例变量。
- @package—对于64位映像，实例变量可以在实现该类的映像中的任何位置访问。

如果你想定义一个名为Printer的类，将两个名为pageCount和tonerLevel的实例变量设为私有，并且只能由Printer类中的方法访问，你可以使用如下所示的接口部分：

```
@interface Printer: NSObject
{
@private
    int pageCount;
    int tonerLevel;
@protected
    /* other instance variables
}
...
@end
```

任何子类化Printer的人都无法访问这两个实例变量，因为它们被设为了私有。

这些特殊指令像“开关”一样；在这些指令之后出现的所有变量（直到标记变量声明结束的右花括号）都有



除非使用了其他指令，否则适用于指定的作用域。在前面的示例中，@protected 指令确保其后直到 } 的实例变量可由子类和 Printer 类的方法访问。

@public 指令通过使用指针运算符 (->) 使实例变量可由其他方法或函数访问，该运算符在第 13 章“理解语言特性”中介绍。将实例变量设为公开不被视为良好的编程实践，因为这违背了数据封装的概念（即，类隐藏其实例变量）。

## 外部变量

如果你编写以下语句

```
int gMoveNumber = 0;
```

放在程序开头——任何方法、类定义或函数之外——其值可以在该模块的任何地方被引用。在这种情况下，我们说 gMoveNumber 被定义为全局变量。按照惯例，小写 g 常被用作全局变量的首字母，以向程序读者指示其作用域。

实际上，对变量 gMoveNumber 的相同定义也使其值可从其他文件访问。具体来说，前面的语句将变量 gMoveNumber 不仅定义为全局变量，还定义为外部全局变量。

外部变量是指其值可由任何其他方法或函数访问和修改的变量。在想要访问外部变量的模块中，变量以常规方式声明，并在声明前放置关键字 extern。这向系统表明将访问来自另一文件的全局定义变量。以下是将变量 gMoveNumber 声明为外部变量的示例：

```
extern int gMoveNumber;
```

出现前面声明的模块现在可以访问和修改 gMoveNumber 的值。其他模块也可以通过在文件中使用类似的 extern 声明来访问 gMoveNumber 的值。

使用外部变量时，请遵循这条重要规则：变量必须在你的源文件中的某个位置定义。这是通过在任何方法或函数之外声明变量，且不在其前放置关键字 extern 来完成的，如下所示：

```
int gMoveNumber;
```

在此处，可以选择为变量分配初始值，如前面所示。定义外部变量的第二种方法是在任何函数之外声明变量，在声明前放置关键字 extern，并显式为其分配初始值，如下所示：

```
extern int gMoveNumber = 0;
```

然而，这不是首选的做法，编译器会警告你，你同时声明了变量为 extern 并为其赋值。这是因为使用 extern 关键字使其成为变量的声明，而不是定义。

请记住，声明不会为变量分配存储空间，但定义会。前面的示例通过强制将声明视为定义（通过为其分配初始值）违反了此规则。

处理外部变量时，你可以在许多地方将变量声明为 extern，但只能定义一次。

考虑一个小程序示例来说明外部变量的用法。假设我们已定义一个名为 Foo 的类，并将以下代码键入名为 main.m 的文件中：

```
#import "Foo.h"

int gGlobalVar = 5;

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Foo *myFoo = [[Foo alloc] init];
    NSLog (@"%i", gGlobalVar);

    [myFoo setgGlobalVar: 100];
    NSLog (@"%i", gGlobalVar);

    [myFoo release];
    [pool drain];

    return 0;
}
```

前面程序中全局变量 gGlobalVar 的定义使其值可由任何使用适当 extern 声明的方法（或函数）访问。假设你的 Foo 方法 setgGlobalVar: 如下所示：

```
-(void) setgGlobalVar: (int) val
{
    extern int gGlobalVar;
    gGlobalVar = val;
}
```

该程序将产生以下输出：

5
100

这将验证方法 setgGlobalVar: 能够访问和更改外部变量 gGlobalVar 的值。

如果许多方法需要访问 gGlobalVar 的值，在文件开头仅进行一次 extern 声明会更容易。然而，如果只有一个方法或少数几个方法需要访问此变量，那么在每个此类方法中单独进行 extern 声明也有其道理；这将使程序更有条理，并将特定变量的使用隔离到实际使用它的函数中。请注意，如果变量在包含访问该变量的代码的文件内定义，则不需要单独的 extern 声明。

## 静态变量

刚才所示的示例违背了数据封装和良好面向对象编程技术的概念。然而，你可能需要处理其值在不同方法调用之间共享的变量。尽管将 `gGlobalVar` 设为 Foo 类中的实例变量可能不合理，但更好的方法可能是通过将其访问限制为为该类定义的 setter 和 getter 方法，将其 *隐藏* 在 Foo 类中。

你现在知道，在方法之外定义的任何变量不仅是全局变量，也是外部变量。许多情况下，你希望定义一个全局但非外部的变量。换句话说，你希望定义一个局限于特定模块（文件）的全局变量。如果除了特定定义中包含的方法外，没有其他方法需要访问该特定变量，那么以这种方式定义变量是有意义的。你可以通过在包含特定类实现的文件中将变量定义为 `static` 来实现这一点。如果在任何方法（或函数）之外进行此操作，以下语句将使 `gGlobalVar` 的值可从定义出现的文件中的任何后续位置访问，但不能从其他文件包含的方法或函数访问：

```
static int gGlobalVar = 0;
```

请记住，类方法无法访问实例变量（你可能需要再想想为什么会这样）。然而，你可能希望类方法能够设置和访问变量。一个简单的示例是类分配器方法，你希望它跟踪已分配的对象数量。你可以通过在类的实现文件中设置一个静态变量来完成此任务。分配方法随后可以直接访问此变量，因为它不是实例变量。类的用户不需要知道此变量。因为它在实现文件中定义为静态变量，其作用域将限制在该文件中。因此，用户无法直接访问它，数据封装的概念也不会被违反。如果需要从类外部访问，你可以编写一个方法来检索此变量的值。

程序 10.2 通过添加两个新方法扩展了 Fraction 类定义。`allocF` 类方法分配一个新的 `Fraction` 并跟踪其已分配了多少个 `Fraction`，而 `count` 方法返回该计数。请注意，后者也是一个类方法。它也可以实现为实例方法，但向类询问其已分配了多少个实例，比向类的特定实例发送消息更合理。

以下是要添加到 `Fraction.h` 头文件的两个新类方法的声明：

```
+(Fraction *) allocF;
+(int) count;
```

请注意，此处未重写继承的 alloc 方法；相反，你定义了自己的分配器方法。你的方法将利用继承的 alloc 方法。将此代码放在你的 Fraction.m 实现文件中：

```
static int gCounter;

#pragma mark Implementation Fraction

+(Fraction *) allocF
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
> 重写 alloc 不被视为良好的编程实践，因为该方法涉及内存的物理分配。你不应该介入那个层面。

gCounter 的静态声明使其可由实现部分中定义的任何方法访问，但不会使其可从文件外部访问。allocF 方法只是递增 gCounter 变量，然后使用 alloc 方法创建一个新的 Fraction 并返回其结果。count 方法只是返回计数器的值，从而将其直接访问与用户隔离开来。

请记住，这两个方法中不需要 extern 声明，因为 gCounter 变量是在文件中定义的。这只是帮助方法的读者理解正在访问一个在方法之外定义的变量。变量名中的 g 前缀对读者也起到同样的作用；因此，大多数程序员通常不包含 extern 声明。

程序 10.2 测试新方法。

## 程序 10.2

```
#import "Fraction.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
```



```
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

Fractions allocated: 0
Fractions allocated: 3

当程序开始执行时，gCounter 的值会自动设置为 0（请记住，如果你想对类整体执行任何特殊初始化，例如将其他静态变量设置为某个非零值，可以重写继承的类 initialize 方法）。使用 alloc 方法分配（然后初始化）三个 Fractions 后，count 方法会获取计数器变量，其值正确设置为 3。如果你想重置计数器或将其设置为特定值，也可以向类添加一个 setter 方法。不过，此应用程序不需要这样做。

## 枚举数据类型

Objective-C 语言允许你指定可分配给变量的一组值。枚举数据类型定义由关键字 enum 开始。紧随其后的是枚举数据类型的名称，然后是一组标识符（用一组花括号括起来），这些标识符定义了可分配给该类型的允许值。例如，以下语句定义了一个名为 flag 的数据类型：

```
enum flag { false, true };
```

理论上，该数据类型在程序中只能赋值为 true 和 false，不能有其他值。不幸的是，如果违反此规则，Objective-C 编译器不会生成警告消息。

要声明一个类型为 enum flag 的变量，再次使用关键字 enum，后跟枚举类型名称，然后是变量列表。因此，以下语句定义了两个变量 endOfData 和 matchFound，其类型为 flag：

```
enum flag endOfData, matchFound;
```

这些变量（理论上）只能赋值为名称 true 和 false。因此，诸如

```
endOfData = true;
```

和

```
if ( matchFound == false ) ...
```

的语句是有效的。

如果要将特定整数值与枚举标识符关联，可以在定义数据类型时将整数赋值给标识符。列表中随后出现的枚举标识符将被分配从指定整数值加一开始的连续整数值。

在以下定义中，定义了一个名为 direction 的枚举数据类型，其值为 up、down、left 和 right：

```
enum direction { up, down, left = 10, right };
```

编译器将值 0 分配给 up，因为它在列表中排第一；将值 1 分配给 down，因为它排在下一位；将值 10 分配给 left，因为它被显式赋予该值；并将值 11 分配给 right，因为它是列表中前一个枚举的递增值。

枚举标识符可以共享相同的值。例如，在

```
enum boolean { no = 0, false = 0, yes = 1, true = 1 };
```

将 no 或 false 值赋给 enum boolean 变量会将其值设为 0；将 yes 或 true 赋给它会将值设为 1。

作为枚举数据类型定义的另一个示例，以下定义了类型 enum month，可分配给该类型变量的允许值为一年中的月份名称：

```
enum month { january = 1, february, march, april, may, june, july, august, september, october, november, december };
```

Objective-C 编译器实际上将枚举标识符视为整数常量。如果你的程序包含以下两行，则值 2 会被赋给 thisMonth（而不是名称 february）：

```
enum month thisMonth;
```

...

```
thisMonth = february;
```

程序 10.3 展示了一个使用枚举数据类型的简单程序。该程序读取一个月份编号，然后进入 switch 语句以查看输入的是哪个月。请记住，编译器将枚举值视为整数常量，因此它们是有效的 case 值。变量 days 被赋予指定月份的天数，并在退出 switch 后显示其值。包含一个特殊测试，以查看月份是否为二月。

## 程序 10.3

```
#import <Foundation/Foundation.h>
// Print the number of days in a month
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    enum month { january = 1, february, march, april, may, june,
    july, august, september, october, november,
    december };
    enum month aMonth;
    int days;
    NSLog (@"Enter month number: ");
    scanf ("%i", &aMonth);
    switch (aMonth) {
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
    if ( days != 0 )
        NSLog (@"Number of days is %i", days);
    if ( aMonth == february )
        NSLog (@"..or 29 if it's a leap year");
    [pool drain];
    return 0;
}
```

```
Program 10.3 Output
Enter month number:
5
Number of days is 31
```

```
Program 10.3 Output (Rerun)
Enter month number:
2
Number of days is 28
...or 29 if it's a leap year
```

你可以显式地将整数值赋给枚举数据类型变量；应该使用类型转换运算符来完成此操作。因此，例如，如果 monthValue 是一个值为 6 的整数变量，则以下表达式是允许的：lastMonth = (enum month) (monthValue - 1)；

如果不使用类型转换运算符，编译器（不幸的是）不会对此提出异议。

在使用带有枚举数据类型的程序时，尽量不要依赖枚举数据值被视为整数这一事实。相反，应将其视为不同的数据类型。枚举数据类型为你提供了一种将符号名称与整数关联的方法。如果你随后需要更改该数字的值，只需在定义枚举的位置进行更改即可。如果你根据枚举数据类型的实际值做出假设，就会丧失使用枚举的这一好处。

在定义枚举数据类型时，允许一些变体：可以省略数据类型的名称，并且可以在定义类型时声明变量为特定的枚举数据类型。作为同时展示这两个选项的示例，语句

```
enum { east, west, south, north } direction;
```

定义了一个（未命名的）枚举数据类型，其值为 east、west、south 或 north，并声明了一个变量（direction）为该类型。

在块内定义枚举数据类型会将该定义的作用域限制在该块内。另一方面，在程序开头（任何块之外）定义枚举数据类型会使该定义对整个文件全局。

定义枚举数据类型时，必须确保枚举标识符在同一作用域内定义的其他变量名和枚举标识符中是唯一的。

## typedef 语句

Objective-C 提供了一种功能，使程序员可以为数据类型分配替代名称。这是通过名为 typedef 的语句完成的。以下语句将名称 Counter 定义为等效于 Objective-C 数据类型 int：

```
typedef int Counter;
```

随后可以声明类型为 Counter 的变量，如以下语句所示：

```
Counter j, n;
```

Objective-C 编译器将先前所示的变量 j 和 n 的声明视为普通整数变量。在此情况下使用 typedef 的主要优势在于它为变量定义增加了可读性。声明 j 和 n 明确了这些变量在程序中的预期用途。以传统方式将它们声明为 int 类型并不会使这些变量的预期用途变得清晰。

以下 typedef 定义了一个名为 NumberObject 的类型，作为 Number 对象：

```
typedef Number *NumberObject;
```

随后声明的类型为 NumberObject 的变量，如 NumberObject myValue1, myValue2, myResult；

```
NumberObject myValue1, myValue2, myResult;
```

会被视为在程序中以常规方式声明：Number *myValue1, *myValue2, *myResult；

```
Number *myValue1, *myValue2, *myResult;
```

使用 typedef 定义新类型名称时，请遵循以下步骤：

- 1. 编写语句，仿佛正在声明所需类型的变量。
- 2. 在通常出现声明变量名称的位置，替换为新类型名称。
- 3. 在最前面放置关键字 typedef。

作为此过程的示例，要定义一个名为 Direction 的类型，作为由 east、west、north 和 south 方向组成的枚举数据类型，请写出枚举类型定义，并将名称 Direction 替换为通常出现变量名称的位置。在最前面放置关键字 typedef：

```
typedef enum { east, west, south, north } Direction;
```

有了这个 typedef，随后可以声明类型为 Direction 的变量，如以下所示：

```
Direction step1, step2;
```

## 数据类型转换

第 4 章“数据类型和表达式”简要说明了在评估表达式时系统有时会隐式进行转换。你研究了涉及 float 和 int 数据类型的一个案例。你看到，涉及 float 和 int 的操作被作为浮点操作执行，整数数据项会自动转换为浮点数。




你还了解到，类型转换运算符可以用于显式地指定转换。鉴于 total 和 n 都是整型变量

```
average = (float) total / n;
```

变量 total 的值会在执行操作之前转换为 float 类型，从而保证除法将作为浮点运算执行。

## 转换规则

Objective-C 编译器在求值由不同基本数据类型组成的表达式时，遵循非常严格的规则。

下面总结了表达式中两个操作数求值时转换发生的顺序：

- 如果任一操作数的类型是 long double，则另一个操作数将转换为 long double，且结果的类型即为 long double。
- 如果任一操作数的类型是 double，则另一个操作数将转换为 double，且结果的类型即为 double。
- 如果任一操作数的类型是 float，则另一个操作数将转换为 float，且结果的类型即为 float。
- 如果任一操作数的类型是 _Bool、char、short int、位字段或枚举数据类型，则将其转换为 int。
- 如果任一操作数的类型是 long long int，则另一个操作数将转换为 long long int，且结果的类型即为 long long int。
- 如果任一操作数的类型是 long int，则另一个操作数将转换为 long int，且结果的类型即为 long int。
- 如果执行到此步骤，则两个操作数的类型均为 int，且结果的类型即为 int。

这实际上是表达式中操作数转换步骤的简化版本。当涉及无符号操作数时，规则会更加复杂，但对本文而言，这里的内容已经足够详细。

从这一系列步骤中你可以意识到，每当你到达某个步骤并指出“那就是结果的类型”时，转换过程就结束了。

作为遵循这些步骤的示例，让我们看看下面的表达式将如何求值，其中 f 被定义为 float，i 为 int，l 为 long int，s 为 short int 变量：

```
f * i + 1 / s
```

首先考虑 f 与 i 的乘法，即 float 与 int 的乘法。根据第 3 步，由于 f 的类型是 float，因此另一个操作数（i）也将转换为 float 类型，乘法的结果类型也将是 float。

接下来，1 除以 s，即 long int 除以 short int。第 4 步告诉你，short int 将被提升为 int。继续看，第 6 步表明，由于其中一个操作数（1）是 long int，因此另一个操作数将转换为 long int，结果的类型也将是 long int。因此，此除法将产生 long int 类型的值，除法产生的任何小数部分都会被截断。

最后，第 3 步表明，如果表达式中的一个操作数是 float 类型（如 f * i 乘法的结果），则另一个操作数将转换为 float 类型，结果的类型也将是 float。因此，在 1 除以 s 之后，该操作的结果将转换为 float 类型，然后与 f 和 i 的乘积相加。因此，前面表达式的最终结果将是 float 类型的值。

请记住，类型转换运算符始终可以用于显式强制转换，从而控制特定表达式的求值方式。

因此，如果你不希望前面表达式求值中 1 除以 s 的结果被截断，可以将其中一个操作数强制转换为 float 类型，从而强制将求值作为浮点除法执行：

```
f * i + (float) 1 / s
```

在这个表达式中，f 会在执行除法操作之前转换为 float，因为类型转换运算符的优先级高于除法运算符。由于除法的一个操作数此时为 float 类型，另一个操作数（s）会自动转换为 float 类型，结果的类型也将是 float。

## 位运算符

Objective-C 语言中的各种运算符用于处理表示整数值的特定位。表 10.1 列出了这些运算符。

**表 10.1 位运算符**

| 符号 | 操作 |
| :--- | :--- |
| & | 按位与 |
| \| | 按位包含或 |
| ^ | 按位异或 |
| ~ | 按位取反 |
| << | 左移 |
| >> | 右移 |

### 注意

你在 Objective-C 程序中很少使用按位运算符，甚至可能根本不会用，尽管你会在框架头文件中遇到它们。由于这部分内容对新程序员来说可能稍显晦涩，你可以先浏览本节，必要时稍后再回头查阅。

表 10.1 中列出的所有运算符（按位取反运算符 ~ 除外）都是二元运算符，因此需要两个操作数。位操作可以在任何类型的整数值上执行，但不能在浮点值上执行。

在接下来的示例中，你将学习如何在二进制表示法和十六进制表示法之间进行转换。十六进制（基数为 16）数字由 4 位组成。表 10.2 显示了如何在这两种基数之间进行转换。

### 表 10.2 二进制、十进制和十六进制等效表

| 二进制值 | 十进制值 | 十六进制值 |
|---|---|---|
| 0000 | 0 | 0 |
| 0001 | 1 | 1 |
| 0010 | 2 | 2 |
| 0011 | 3 | 3 |
| 0100 | 4 | 4 |
| 0101 | 5 | 5 |
| 0110 | 6 | 6 |
| 0111 | 7 | 7 |
| 1000 | 8 | 8 |
| 1001 | 9 | 9 |
| 1010 | 10 | a |
| 1011 | 11 | b |
| 1100 | 12 | c |
| 1101 | 13 | d |
| 1110 | 14 | e |
| 1111 | 15 | f |

### 按位与运算符

当两个值进行与运算时，它们的二进制表示将逐位比较。如果第一个值和第二个值中对应的位均为 1，则结果中对应的位位置产生 1；其他情况均产生 0。如果 b1 和 b2 表示两个操作数的对应位，下表（称为真值表）显示了 b1 与 b2 进行与运算的结果，涵盖 b1 和 b2 的所有可能取值。

| b1 | b2 | b1 & b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

例如，如果 w1 和 w2 被定义为 short int，且 w1 设置为十六进制 15，w2 设置为十六进制 0c，则下面的 C 语句将值 0x04 赋给 w3：

```
w3 = w1 & w2;
```

通过将 w1、w2 和 w3 的值视为二进制数，可以更容易地看出这一点。假设你处理的是 16 位的 short int 大小：

```
w1  0000 0000 0001 0101   0x15
w2  0000 0000 0000 1100   & 0x0c
---------------------------
w3  0000 0000 0000 0100   0x04
```

按位与运算常用于掩码操作。也就是说，该运算符可用于轻松将数据项中的特定位设置为 0。例如，下面的语句将 w1 与常量 3 按位与的结果赋给 w3：

```
w3 = w1 & 3;
```

这会将 w3 中除了最右边 2 位之外的所有位设置为 0，并保留 w1 中的最右边 2 位。

与 Objective-C 中所有二元算术运算符一样，二元位运算符也可以通过添加等号用作赋值运算符。因此，语句 `word &= 15;` 将执行与 `word = word & 15;` 相同的功能，并将 word 中除了最右边 4 位之外的所有位设置为 0。

### 按位包含或运算符

在 Objective-C 中，当两个值进行按位包含或运算时，两个值的二进制表示再次逐位比较。这次，如果第一个值或第二个值中某位为 1，则结果中对应的位将产生 1。包含或运算符的真值表如下所示。

| b1 | b2 | b1 \| b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

因此，如果 w1 是等于十六进制 19 的 short int，w2 是等于十六进制 6a 的 short int，则 w1 和 w2 的按位包含或运算将产生十六进制 7b 的结果，如下所示：

| w1 | 0000 0000 0001 1001 | 0x19 |
| w2 | 0000 0000 0110 1010 | 0x6a |
| | | |
| | 0000 0000 0111 1011 | 0x7b |

按位包含或运算（常简称为按位或运算）用于将字中的某些指定位设置为 1。例如，下面的语句将 w1 的三个最右边位设置为 1，无论这些位在操作执行前的状态如何。

```
w1 = w1 | 077;
```

当然，你也可以在语句中使用特殊的赋值运算符，如下面的语句所示：

```
w1 |= 077;
```

说明包含或运算符用法的程序示例将放到后面介绍。

### 按位异或运算符

按位异或运算符（通常称为 XOR 运算符）的工作原理如下：对于两个操作数的对应位，如果其中一位是 1 但不是两位都是 1，则结果中对应的位为 1；否则为 0。该运算符的真值表如下所示。

| b1 | b2 | b1 ^ b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |




如果 w1 和 w2 分别被设置为十六进制 5e 和 d6，那么 w1 与 w2 进行异或（Exclusive-OR）运算的结果将是十六进制 e6，如下所示：

```
w1      0000 0000 0101 1110      0x5e
w2      0000 0000 1101 0110 ^   0xd6
                                -------
0000 0000 1110 1000      0xe8
```

## 一的补运算符

一的补运算符是一个一元运算符，其效果只是将其操作数的位“翻转”。操作数中每个为 1 的位都会变为 0，每个为 0 的位都会变为 1。此处提供真值表仅为了完整性。

| b1 | ~b1 |
|---|---|
| 0 | 1 |
| 1 | 0 |

如果 w1 是一个长度为 16 位的 short int，且设置为十六进制 a52f，则对此值取一的补将产生十六进制 5ad0 的结果：

```
w1      1010 0101 0010 1111      0xa52f
~w1     0101 1010 1101 0000      0x5ad0
```

当你在操作中不知道所处理量的精确位大小时，一的补运算符非常有用，使用它可以帮助使程序不那么依赖于特定的整数数据类型大小。例如，要将名为 w1 的 int 的低位位设置为 0，可以将 w1 与一个由全 1 组成、仅最右位为单个 0 的 int 进行 AND 运算。因此，在整数由 32 位表示的机器上，像这样的 C 语句可以正常工作：

```
w1 &= 0xFFFFFFFF;
```

如果将上述语句替换为以下语句，则 w1 将在任何机器上与正确的值进行 AND 运算：

```
w1 &= ~1;
```

这是因为 1 的一的补将被计算出来，并将包含尽可能多的最左侧 1 位，以填充 int 的大小（在 64 位整数系统上为 63 个最左侧 1 位）。

现在是时候展示一个实际程序示例，以说明各种位运算符的用法（参见程序 10.4）。

## 程序 10.4

```
// Bitwise operators illustrated

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    unsigned int    w1 = 0x0A000A00, w2 = 0xFFFF0000,
                    w3 = 0x00007777;

    NSLog (@"8'x tx' tx', w1 & w2, w1, w2, w1 ^ w2);
    NSLog (@"8'x tx' tx', ~w1, ~w2, ~w3);
    NSLog (@"8'x tx' tx', w1 ^ w2, w1 & w2, w1 | w2 | w3);
    NSLog (@"8'x tx' tx', w1 | w2 & w3, w1 & w2 | w3);
    NSLog (@"8'x tx' tx', ~(w1 & w2), ~(w1 | w2));

    [pool drain];

    return 0;
}
```

## 程序 10.4 输出

```
a0a000a0 ffffa000 55f5a0a0
55f55f55 ffff ffff ffff8888
0 a0a0 ffffff7
a0a0a000 ffffa0a0
fffa0a00 a0a00000
```

逐一计算程序 10.4 中的每个操作，以验证你是否理解结果是如何得出的。

在第四个 NSLog 调用中，需要注意的是位 AND 运算符的优先级高于位 OR 运算符，因为这一事实会影响表达式的结果值。

第四个 NSLog 调用说明了德摩根定律：~(a & b) 等于 a | b，而 ~(a | b) 等于 a & b。

## 左移运算符

当对一个值执行左移操作时，该值中包含的位会被实际向左移动。与此操作相关的是要移动的位数（位）。移出数据项高位位的位会丢失，而 0 总是通过值的低位位移入。因此，如果 w1 等于 3，则表达式

```
w1 = w1 << 1;
```

也可以表示为

```
w1 <<= 1;
```

将导致 3 向左移动一位，从而将 6 赋值给 w1：

```
w1 . . . . 0000 0011 0x03
w1 << 1 . . . . 0000 0110 0x06
```

<< 运算符左侧的操作数是要移动的值，右侧的操作数是要移动的位位数。如果我们将 w1 再向左移动一位，最终将得到十六进制 0c：

```
w1 . . . . 0000 0110 0x06
w1 << 1 . . . . 0000 1100 0x0c
```

## 右移运算符

正如其名称所暗示的，右移运算符 >> 将值的位向右移动。移出值低位位的位会丢失。对无符号值进行右移总是会在左侧（即通过高位位）移入 0。对于有符号值，左侧移入的内容取决于被移动值的符号以及该操作的实现方式。如果符号位为 0（表示值为正），则无论使用什么机器，都会移入 0。但是，如果符号位为 1，在某些机器上会移入 1，而在其他机器上会移入 0。前一种操作称为算术右移，后一种称为逻辑右移。

> 注意
> 切勿对系统是实现算术右移还是逻辑右移做任何假设。对有符号值进行右移的程序可能在一个系统上运行正确，但由于这种假设可能在另一个系统上失败。

如果 w1 是一个由 32 位表示的 unsigned int，且 w1 设置为十六进制 7777EE22，则使用语句将 w1 向右移动一位

```
w1 >>= 1;
```

将把 w1 设置为十六进制 7BBB7711，如下所示：

```
w1 1111 0111 0111 0111 1110 1110 0010 0010 0x7777EE22
w1 >> 1 0111 1011 1011 0111 1111 0111 0001 0001 0x7BBF7711
```

如果 w1 被声明为（有符号）short int，则在某些计算机上会产生相同的结果；在其他计算机上，如果该操作作为算术右移执行，结果将是 FBFF7711。

需要注意的是，Objective-C 语言在尝试将值向左或向右移动的位数大于或等于数据项大小的位数时，不会产生定义的结果。例如，在以 64 位表示整数的机器上，将整数向左或向右移动 64 位或更多位并不能保证在程序中产生定义的结果。还应注意，如果按负数位移动值，结果同样未定义。

## 练习

- 1. 使用第 8 章中的 Rectangle 类，根据以下声明添加一个初始化方法：
  （注意：务必重写 init 以使用此初始化方法）
  -(id) initWithWidth: (int) w andHeight: (int) h;

- 2. 假设你将练习 1 中开发的方法标记为 Rectangle 类的指定初始化方法，并基于第 8 章中的 Square 和 Rectangle 类定义，根据以下声明向 Square 类添加一个初始化方法：
  -(id) initWithSide: (int) side;

- 3. 向 Fraction 类的 add: 方法添加一个计数器，以计算其被调用的次数。如何检索计数器的值？

- 4. 使用 typedef 和枚举数据类型，定义一个名为 Day 的类型，其可能值为 Sunday、Monday、Tuesday、Wednesday、Thursday、Friday 和 Saturday。

- 5. 使用 typedef，定义一个名为 FractionObj 的类型，使你能够编写如下语句：
  FractionObj f1 = [[Fraction alloc] init],
      f2 = [[Fraction alloc] init];

- 6. 基于以下定义
  float f = 1.00;
  short int i = 100;
  long int l = 500;
  double d = 15.00;
  以及本章中关于表达式操作数转换的七个步骤，确定以下表达式的类型和值：
  f + i
  1 / d
  i / 1 + f
  f * i
  f / 2
  i / (d + f)
  1 / (i * 2.0)
  1 + i / (double) 1

# 类别和协议

在本章中，你将学习如何通过使用类别以模块化的方式向类添加方法，以及如何为其他人实现创建标准化的方法列表。

### 类别

有时你可能正在使用一个类定义，并希望向其中添加一些新方法。例如，你可能会决定为你的 `Fraction` 类，除了用于添加两个分数的 `add:` 方法外，还希望拥有用于减去、乘以和除以两个分数的方法。

另一个例子，假设你正在从事一个大型编程项目，作为该项目的一部分，你的小组正在定义一个包含许多不同方法的新类。你被分配了编写与文件系统交互的类方法的任务。其他项目成员被分配了负责创建和初始化类实例、对类中的对象执行操作以及在屏幕上绘制类对象表示的方法。

最后一个例子，假设你已经学习了如何使用库中的一个类（例如，Foundation 框架的名为 `NSArray` 的数组类），并意识到你希望该类实现了一个或多个方法。当然，你可以编写 `NSArray` 类的一个新子类并实现新方法，但也许存在更简单的方法。

针对所有这些情况的一个实用解决方案是 _类别_。类别提供了一种简单的方法，让你将类的定义模块化为相关方法的组或类别。它还为你提供了一种简单的方法来扩展现有类定义，而无需访问类的原始源代码，也无需创建子类。这是一个强大而易于学习的概念。

让我们回到第一个案例，展示如何向 `Fraction` 类添加一个新类别来处理四种基本数学运算。我们首先向你展示 `Fraction` 类的原始接口部分：

```
#import <Foundation/Foundation.h>
```





```
// Define the Fraction class

@interface Fraction : NSObject
{
    int numerator;
    int denominator;
}

@property int numerator, denominator;
-(void) setTo: (int) n over: (int) d;
-(Fraction *) add: (Fraction *) f;
-(void) reduce;
-(double) convertToNum;
-(void) print;
@end
```

接下来，让我们从这个接口部分中移除 `add:` 方法，并将其添加到一个新的分类中，同时添加你想要实现的其他三个数学运算。你的新 MathOps 分类的接口部分如下：

```
#import "Fraction.h"

@interface Fraction (MathOps)
-(Fraction *) add: (Fraction *) f;
-(Fraction *) mul: (Fraction *) f;
-(Fraction *) sub: (Fraction *) f;
-(Fraction *) div: (Fraction *) f;
@end
```

请注意，尽管这是一个接口部分定义，但它是对现有接口的扩展。因此，你必须包含原始接口部分，以便编译器了解 Fraction 类（除非你将新分类直接合并到原始 Fraction.h 头文件中，这也是一种选择）。

在 #import 之后，你会看到以下行：

```
@interface Fraction (MathOps)
```

这告诉编译器，你正在为 Fraction 类定义一个新的分类，且其名称为 MathOps。分类名称位于类名后面的括号中。请注意，这里不列出 Fraction 的父类；编译器已从 Fraction.h 中知道它。同样，你也不需要说明实例变量，就像你在之前定义的所有接口部分中所做的那样。事实上，如果你尝试列出父类或实例变量，编译器会报语法错误。

这个接口部分告诉编译器，你正在为名为 Fraction 的类添加一个名为 MathOps 的分类的扩展。MathOps 分类包含四个实例方法：add:, mul:, sub: 和 div:。每个方法都以一个分数作为参数，并返回一个分数。

你可以将所有方法的定义放入一个实现部分中。也就是说，你可以在一个实现部分中定义 Fraction.h 接口部分中的所有方法，以及 MathOps 分类中的所有方法。或者，你可以将分类的方法定义在单独的实现部分中。在这种情况下，这些方法的实现部分也必须标识方法所属的分类。与接口部分一样，你可以通过在类名后面的括号中括起分类名称来实现这一点，如下所示：

```
@implementation Fraction (MathOps)
// code for category methods
...
@end
```

在 Program 11.1 中，新 MathOps 分类的接口和实现部分连同测试例程一起被分组到一个文件中。

## Program 11.1 MathOps 分类和测试程序

```
#import "Fraction.h"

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

    result.numerator = (numerator * f.denominator) +
                       (denominator * f.numerator);
    result.denominator = denominator * f.denominator;
    [result reduce];

    return result;
}

-(Fraction *) sub: (Fraction *) f
{
    // To sub two fractions:
    // a/b - c/d = ((a*d) - (b*c)) / (b * d)

    Fraction *result = [[Fraction alloc] init];

    result.numerator = (numerator * f.denominator) -
                       (denominator * f.numerator);
    result.denominator = denominator * f.denominator;
    [result reduce];
    return result;
}

-(Fraction *) mul: (Fraction *) f
{
    Fraction *result = [[Fraction alloc] init];
    result.numerator = numerator * f.numerator;
    result.denominator = denominator * f.denominator;
    [result reduce];
    return result;
}

-(Fraction *) div: (Fraction *) f
{
    Fraction *result = [[Fraction alloc] init];
    result.numerator = numerator * f.denominator;
    result.denominator = denominator * f.numerator;
    [result reduce];
    return result;
}
@end
```

```
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *a = [[Fraction alloc] init];
    Fraction *b = [[Fraction alloc] init];
    Fraction *result;

    [a setTo: 2 over: 3];
    [b setTo: 2 over: 5];

    [a print]; NSLog (@" *"); [b print]; NSLog (@" -------");
    result = [a add: b];
    [result print];
    NSLog (@" = %n");
    [result release];

    [a print]; NSLog (@" -"); [b print]; NSLog (@" -------");
    result = [a sub: b];
    [result print];
    NSLog (@" = %n");
    [result release];

    [a print]; NSLog (@" *"); [b print]; NSLog (@" -------");
    result = [a mul: b];
    [result print];
    NSLog (@" = %n");
    [result release];

    [a print]; NSLog (@" /"); [b print]; NSLog (@"-------");
    result = [a div: b];
    [result print];
    NSLog (@"%n", [result numerator]);
    [result release];
    [a release];
    [b release];
    [pool drain];
    return 0;
}
```

## Program 11.1 输出

```
1/3
*
2/5
-------
11/15

1/3
-
2/5
-------
-1/15

1/3
*
2/5
-------
2/15

1/3
/
2/5
-------
5/6
```

Program 11.1 将新分类的接口和实现部分与测试程序放在同一个文件中。如前所述，此分类的接口部分可以放在原始 Fraction.h 头文件中，以便所有方法都在一个地方声明，也可以放在其自己的头文件中。

> 注意
> 按照惯例，分类的 .h 和 .m 文件的基本名称是类名后跟分类名称。在我们的示例中，我们将把分类的接口部分放在名为 FractionMathOps.h 的文件中，并将实现部分放在名为 FractionMathOps.m 的文件中。

如果你将分类放入主类定义文件中，那么该类的所有用户都可以访问分类中的方法。如果你没有能力直接修改原始头文件（例如，如第二部分“Foundation 框架”中所示，向库中的现有类添加分类），那么你别无选择，只能将其保持分离。

## 关于分类的一些说明

关于分类有一些点值得提及。首先，尽管分类可以访问原始类的实例变量，但它不能添加自己的实例变量。如果你需要这样做，请考虑子类化。

此外，分类可以重写类中的另一个方法，但这被视为不良编程实践。一方面，重写方法后，你将无法再访问原始方法。因此，你必须小心在替代方法中复制被重写方法的所有功能。如果你确实需要重写方法，子类化可能是正确的选择。如果你在子类中重写方法，你仍然可以通过向 super 发送消息来引用父类的方法。因此，你不必了解被重写方法的所有复杂细节；你可以简单地调用父类的方法，并将自己的功能添加到子类的方法中。

你可以按照我们概述的规则定义任意数量的分类。如果一个方法在多个分类中定义，语言不会指定将使用哪一个。

与普通接口部分不同，你不需要实现分类中的所有方法。这对于增量式程序开发很有用，因为你可以声明分类中的所有方法，并随时间逐步实现它们。

请记住，通过分类添加新方法来扩展类会影响该类及其所有子类。例如，如果你向根对象 NSObject 添加新方法，这可能会很危险，因为每个人都将继承这些新方法，无论这是否是你的本意。

你通过分类添加到现有类的新方法可以很好地服务于你的目的，但它们可能与类的原始设计或意图不一致。例如，通过添加新分类和一些方法将正方形变成圆形（诚然，这是一种夸张），这会模糊类的定义，并不是良好的编程实践。

此外，对象/分类名称对必须是唯一的。在给定的 Objective-C 命名空间中，只能存在一个 NSString (Private) 分类。这可能很棘手，因为 Objective-C 命名空间在程序代码和所有库、框架及插件之间共享。这对于编写屏幕保护程序、偏好设置面板和其他插件的 Objective-C 程序员尤其重要，因为他们的代码将被注入到他们不控制的应用程序或框架代码中。





## Protocols and Delegation

协议是类之间共享的方法列表。协议中列出的方法没有对应的实现；它们旨由其他人（比如你）来实现。协议提供了一种方式来定义一组与指定名称相关联的方法。这些方法通常会有文档说明，以便你知道它们应如何执行，并且如果需要，可以在你自己的类定义中实现它们。

协议是一组方法的列表，其中一些方法你可以选择实现，而另一些则是必须实现的。如果你决定实现特定协议的所有必需方法，则说明你符合或采用了该协议。你可以定义一个所有方法都是可选的协议，也可以定义一个所有方法都是必需的协议。

定义协议很简单：你只需使用 @protocol 指令，后跟协议名称（由你自行决定）。之后，你声明方法的方式与接口部分相同。直到 @end 指令之前的所有方法声明都成为协议的一部分。

使用 Foundation 框架时，你会发现定义了若干协议。其中一个你已知的协议叫做 NSCopying，它声明了一个方法，如果你的类需要通过 copy（或 copyWithZone:）方法支持对象复制，就必须实现该方法。（第 18 章“复制对象”详细介绍了复制对象的主题。）

NSCopying 协议在标准 Foundation 头文件 NSObject.h 中的定义如下：

```
@protocol NSCopying
- (id)copyWithZone: (NSZone *)zone;
@end
```

如果在你的类中采用 NSCopying 协议，则必须实现一个名为 copyWithZone: 的方法。你通过在 @interface 行的一对尖括号（<...>）中列出协议名称来告诉编译器你正在采用某个协议。协议名称位于类名及其父类名称之后，如下所示：

```
@interface AddressBook: NSObject <NSCopying>
```

这表明 AddressBook 是一个父类为 NSObject 的对象，并声明它符合 NSCopying 协议。因为系统已经知道协议中之前定义的方法（在此示例中，它从头文件 NSObject.h 中得知），所以你不需要在接口部分声明这些方法。但是，你需要在实现部分定义它们。

在此示例中，在 AddressBook 的实现部分，编译器期望看到已定义 copyWithZone: 方法。

如果你的类采用多个协议，只需在尖括号内列出它们，并用逗号分隔：

```
@interface AddressBook: NSObject <NSCopying, NSCoding>
```

这告诉编译器 `AddressBook` 类采用了 `NSCopying` 和 `NSCoding` 协议。同样，编译器期望在 `AddressBook` 实现部分中实现这些协议列出的所有必需方法。

如果你定义自己的协议，不必亲自实现它。然而，你是在提醒其他程序员，如果他们想要采用该协议，就必须实现必需方法。这些方法可以从父类继承。因此，如果一个类符合 `NSCopying` 协议，其子类也符合（尽管这并不意味着这些方法在该子类中被正确实现）。

你可以使用协议来定义希望其他人在子类化你的类时实现的方法。也许你可以为 `GraphicObject` 类定义一个 `Drawing` 协议；在其中，你可以定义 `paint`、`erase` 和 `outline` 方法：

```
@protocol Drawing
-(void) paint;
-(void) erase;
@optional
-(void) outline;
@end
```

作为 `GraphicObject` 类的创建者，你不一定想要实现这些绘图方法。然而，你想要指定那些子类化 `GraphicObject` 类的人需要实现的方法，以符合他试图创建的绘图对象的标准。

请注意此处 `@optional` 指令的用法。该指令之后列出的任何方法都是可选的。也就是说，`Drawing` 协议的采用者不必实现 `outline` 方法即可符合该协议。（之后你可以通过在协议定义中使用 `@required` 指令切换回列出必需方法。）

**注意**

不管怎样，本意如此。编译器允许你声明符合某个协议，只有在你未实现这些方法时才会发出警告消息。

因此，如果你创建一个名为 `Rectangle` 的 `GraphicObject` 子类，并宣传（即 `document`）你的 `Rectangle` 类符合 `Drawing` 协议，那么该类的用户将知道他们可以向该类的实例发送 `paint`、`erase` 和（可能）`outline` 消息。

请注意，协议不引用任何类；它是无类的。任何类都可以符合 `Drawing` 协议，而不仅仅是 `GraphicObject` 的子类。

你可以使用 `conformsToProtocol:` 方法来检查对象是否符合某个协议。例如，如果你有一个名为 `currentObject` 的对象，并想查看它是否符合 `drawing` 协议，以便向其发送绘图消息，可以这样写：

```
id currentObject;
...
if ([currentObject conformsToProtocol: @protocol (Drawing)] == YES)
{
 // Send currentObject paint, erase and/or outline msgs
 ...
}
```

此处使用的特殊 @protocol 指令接受一个协议名称并生成一个 Protocol 对象，这正是 conformsToProtocol: 方法所期望的参数。要测试 currentObject 是否实现了可选的 outline 方法，可以这样写：

```
if ([currentObject respondsToSelector: @selector (outline)] == YES)
 [currentObject outline];
```

你可以通过在类型名称后的尖括号内包含协议名称来借助编译器检查变量的符合性，如下所示：

```
id <Drawing> currentObject;
```

这告诉编译器 currentObject 将引用符合 Drawing 协议的对象。如果你将一个不符合 Drawing 协议的静态类型对象赋值给 currentObject（假设你有一个不符合的 Square 类），编译器会发出类似这样的警告消息：

warning: 类 'Square' 未实现 'Drawing' 协议

这里是编译器检查，因此将 id 变量赋值给 currentObject 不会生成此消息，因为编译器无法得知 id 变量中存储的对象是否符合 Drawing 协议。如果变量将持有符合多个协议的对象，可以列出多个协议，如下行所示：

```
id <NSCopying, NSCoding> myDocument;
```

定义协议时，可以扩展现有协议的定义。此协议声明表示 Drawing3D 协议也采用 Drawing 协议：

```
@protocol Drawing3D <Drawing>
```

因此，任何采用 Drawing3D 协议的类都必须实现该协议列出的方法，以及 Drawing 协议中的方法。

最后，分类也可以采用协议，如下所示：

```
@interface Fraction (Stuff) <NSCopying, NSCoding>
```

在这里，Fraction 有一个名为 Stuff 的分类（好吧，这不是个好的命名选择！），它采用了 NSCopying 和 NSCoding 协议。

与类名一样，协议名称必须是唯一的。

## Delegation

你也可以将协议视为两个类之间的 *接口* 定义。定义协议的类可以被视为将协议中方法定义的工作 *委托* 给实现这些方法的类。这样一来，该类可以定义得更通用，具体操作由委托类响应某些事件或定义特定参数时执行。Cocoa 和 iOS 大量依赖这一委托概念。例如，当你在 iPhone 显示屏上设置表格时，会使用 `UITableView` 类。但该类不知道表格的标题、包含多少个分区或行，以及每行（单元格）中应放置什么内容。因此，它通过定义名为 `UITableViewDataSource` 的协议将该责任委托给你。当它需要信息时，例如表格中每个分区有多少行，它会调用你在类中按照协议定义的相应方法。`UITableView` 类还定义了另一个名为 `UITableViewDelegate` 的协议。该协议中的方法定义了（除其他事项外）当表格中某一行被选中时应采取什么操作。这个类不知道该采取什么操作，因此将该责任委托给你。

## Informal Protocols

你在阅读中可能会遇到 *非正式* 协议的概念。这实际上是一个列出一组方法但不实现它们的分类。几乎所有人都从同一个根对象继承，因此非正式分类通常为根类定义。有时非正式协议也被称为 *抽象* 协议。

如果你查看头文件 `<NSStringWhoseTests.h>`，可能会发现一些看起来如下的方法声明：

```
@interface NSObject (NSComparisonMethods)
- (BOOL)isEqualTo:(id)object;
- (BOOL)isLessThanOrEqualTo:(id)object;
- (BOOL)isLessThan:(id)object;
- (BOOL)isGreaterThanOrEqualTo:(id)object;
- (BOOL)isGreaterThan:(id)object;
- (BOOL)isEqualToString:(id)object;
- (BOOL)isNotEqualTo:(id)object;
- (BOOL)isLike:(NSString *)object;
- (BOOL)isCaseInsensitiveLike:(NSString *)object;
@end
```

这为 `NSObject` 类定义了一个名为 `NSComparisonMethods` 的分类。这个非正式协议列出了一组方法（此处列出了九个），这些方法可以作为该协议的一部分来实现。非正式协议实际上只不过是在一个名称下对方法进行分组。这在文档化和方法模块化方面有一定帮助。

声明非正式协议的类本身并不实现这些方法，而选择实现这些方法的子类需要在其接口部分重新声明它们，并实现其中一个或多个。与正式协议不同，



编译器对非正式协议无能为力；编译器中不存在符合性或测试的概念。

如果对象采用正式协议，则该对象必须符合协议中所有必需的消息。这可以在运行时和编译时强制执行。如果对象采用非正式协议，则该对象可能不需要采用协议中的所有方法，具体取决于协议。对非正式协议的符合性可以在运行时强制执行（通过 `respondsToSelector:`），但不能在编译时强制执行。

注意 先前描述的添加到 Objective-C 2.0 语言中的 `@optional` 指令旨在取代非正式协议的使用。你可以看到这在几个 UIKit 类中被使用（UIKit 是 Cocoa Touch 框架的一部分）。

## 复合对象

你已经学习了通过子类化和使用分类等技术扩展类定义的几种方法。另一种技术涉及定义一个由一个或多个其他类的对象组成的类。来自这个新类的对象被称为 *复合对象*，因为它由其他对象组成。

作为示例，考虑你在第 8 章“继承”中定义的 Square 类。你将其定义为 Rectangle 的子类，因为你认识到正方形只是边长相等的矩形。当你定义子类时，它会继承父类的所有实例变量和方法。在某些情况下，这是不希望的——例如，父类中定义的一些方法可能不适合子类使用。Rectangle 的 `setWidth:andHeight:` 方法被 Square 类继承，但实际上不适用于正方形（即使它能正常工作）。此外，当你创建子类时，必须确保所有继承的方法都能正常工作，因为类的用户可以访问它们。最后，子类依赖于父类。对父类的更改可能会无意中导致子类中的方法停止工作。

作为子类化的替代方案，你可以定义一个新类，其中一个实例变量是你想要扩展的类的对象。然后，你只需在新类中定义适合该类的那些方法。回到 Square 示例，以下是定义 Square 的另一种方法：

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

这里定义的 Square 类有四个方法。与子类版本不同，子类版本让你直接访问 Rectangle 的方法（setWidth:, setHeight:, setWidth:andHeight:, width 和 height），这些方法不在这个 Square 的定义中。这很合理，因为当你处理正方形时，这些方法确实不适用。

如果你以这种方式定义 Square，它就负责为其包含的矩形分配内存。例如，不重写方法的情况下，语句

```
Square *mySquare = [[Square alloc] init];
```

分配一个新的 Square 对象，但不会分配存储在其实例变量 rect 中的 Rectangle 对象。

一个解决方案是重写 init 或添加一个新方法，例如 initWithSide: 来进行分配。该方法可以分配 Rectangle rect 并适当设置其边长。你还需要重写 dealloc 方法（你在第 8 章中学习了如何使用 Rectangle 类来做到这一点），以在释放 Square 本身时释放 Rectangle rect 所使用的内存。

在 Square 类中定义方法时，你仍然可以利用 Rectangle 的方法。例如，以下是实现 area 方法的方法：

```
-(int) area
{
    return [rect area];
}
```

其余方法的实现留给你作为练习（参见随后的练习 5）。

## 练习

- 1. 扩展 Program 11.1 中的 MathOps 分类，添加一个 invert 方法，该方法返回接收者的倒数 Fraction。

- 2. 向 Fraction 类添加一个名为 Comparison 的分类。在此分类中，根据以下声明添加两个方法：

```
-(BOOL) isEqualTo: (Fraction *) f;
-(int) compare: (Fraction *) f;
```

第一个方法如果两个分数相同则应返回 YES，否则应返回 0。比较分数时要小心（例如，将 3/4 与 6/8 进行比较应返回 YES）。

第二个方法如果接收者小于参数表示的分数则应返回 -1，如果两者相等则返回 0，如果接收者大于参数则返回 1。

- 3. 通过添加符合本章前面列出的非正式协议 NSCopyMethods 的方法来扩展 Fraction 类。实现该协议的前六个方法（isEqualTo:, isLessThanOrEqualTo:, isLessThan:, isGreaterThanOrEqualTo:, isGreaterThan:, isNotEqualTo:）并对其进行测试。

- 4. 函数 sin()、cos() 和 tan() 是标准 C 库的一部分（与 scanf() 一样）。这些函数在系统头文件 math.h 中声明，当你导入 Foundation.h 时，它会自动导入到你的程序中。

你可以使用这些函数分别计算其 double 参数的正弦、余弦或正切，该参数以弧度表示。结果也以双精度浮点值返回。因此，你可以使用这一行来计算 d 的正弦，角度 d 以弧度表示：
`result = sin(d);`

向在第 6 章“决策”中定义的 Calculator 类添加一个名为 Trig 的分类。根据以下声明向此分类添加方法来计算正弦、余弦和正切：

```
- (double) sin;
- (double) cos;
- (double) tan;
```

- 5. 鉴于本章中关于复合对象的讨论以及以下接口部分：

```
@interface Square: NSObject
{
    Rectangle *rect;
}
- (Square *) initWithSide: (int) s;
- (void) setSide: (int) s;
- (int) side;
- (int) area;
- (int) perimeter;
@end
```

编写 Square 的实现部分和一个测试程序来检查其方法。注意：确保你也记得重写 init，因为 initWithSide: 将是你的指定初始化器。

# 预处理器

预处理器提供了工具，使你能够开发更易于开发、读取、修改和移植到不同系统的程序。你还可以使用预处理器来定制 Objective-C 语言，以适应特定的编程应用程序或你自己的编程风格。

预处理器是 Objective-C 编译过程的一部分，用于识别可以穿插在整个程序中的特殊语句。正如其名称所暗示的那样，预处理器实际上在分析 Objective-C 程序本身之前处理这些语句。预处理语句由磅符号 (#) 的存在来标识，该符号必须是行上的第一个非空字符。正如你将看到的，预处理语句的语法与正常 Objective-C 语句的语法略有不同。我们首先来看看 #define 语句。

## #define 语句

#define 语句的主要用途之一是为程序常量分配符号名称。预处理语句

```
#define TRUE 1
```

定义名称 TRUE 并使其等效于值 1。随后，名称 TRUE 可以在程序中任何可以使用常量 1 的地方使用。每当出现此名称时，预处理器会自动将其定义的值 1 替换到程序中。例如，你可能有以下使用定义名称 TRUE 的 Objective-C 语句：

```
gameOver = TRUE;
```

该语句将 TRUE 的值赋给 gameOver。你不需要关心为 TRUE 定义的实际值，但因为你知道你将其定义为 1，所以前面的语句的效果是将 1 赋给 gameOver。预处理语句

```
#define FALSE 0
```





定义名为 FALSE，并使其在程序中后续使用等同于指定值 0。因此，语句

```
gameOver = FALSE;
```

将 FALSE 的值赋给 gameOver，而语句

```
if ( gameOver == FALSE )
```

...

将 gameOver 的值与定义的 FALSE 值进行比较。

已定义的名字不是变量。因此，除非替换定义值的结果是一个变量，否则不能给它赋值。每当在程序中使用已定义的名字时，预处理器会自动将 #define 语句中定义名右侧的内容替换到程序中。这类似于使用文本编辑器进行查找和替换；在这种情况下，预处理器将用关联文本替换定义名的所有出现。

请注意，#define 语句有特殊语法：不使用等号将值 1 赋给 TRUE。此外，语句末尾没有分号。你很快就会明白这种特殊语法存在的原因。

#define 语句通常放在程序开头，位于 #import 或 #include 语句之后。这不是必须的；它们可以出现在程序中的任何位置。但是，名字必须在被程序引用之前定义。已定义的名字不像变量：不存在局部定义的概念。定义名字后，随后可以在程序中的任何地方使用它。大多数程序员将定义放在头文件中，以便多个源文件可以使用。

作为使用已定义名字的另一个示例，假设你想编写两个方法来计算圆对象的面积和周长。因为这两个方法都需要使用常数 π，而这个常数不太容易记住，所以在程序开头定义一次这个常数的值，然后在每个方法中需要的地方使用它，可能是有意义的。

因此，你可以在程序中包含以下内容：

```
#define PI 3.141592654
```

然后你可以在两个 Circle 方法中这样使用它（这假设 Circle 类有一个名为 radius 的实例变量）：

```
-(double) area
{
    return PI * radius * radius;
}

-(double) circumference
{
    return 2.0 * PI * radius;
}
```

（注：我们承认已经有一个名为 M_PI 的预定义符号，你可以在需要 π 值时使用。）将常数赋予符号名，使你无需在每次想在程序中使用它时都记住特定的常数值。此外，如果你需要更改常数的值（例如，你发现自己使用了错误的值），你只需在程序的一个地方更改该值：在 #define 语句中。如果不采用这种方法，你将不得不在整个程序中搜索，并在每次使用常数时显式更改其值。

你可能已经意识到，目前为止显示的所有定义（TRUE、FALSE 和 PI）都采用了大写字母。这样做是为了在视觉上将已定义的值与变量区分开来。一些程序员采用所有已定义名字都大写的约定，以便轻松判断一个名字是代表变量、对象、类名还是已定义的名字。另一个常见的约定是将定义前缀设为字母 k。在这种情况下，名字的后续字符不大写。kMaximumValues 和 kSignificantDigits 是遵循此约定的两个已定义名字的示例。

为常数值使用已定义的名字有助于使程序更易于扩展。例如，当你学习如何处理数组时，与其将要分配的数组大小硬编码，不如按如下方式定义一个值：

```
#define MAXIMUM_DATA_VALUES 1000
```

然后你可以基于数组的大小（例如在内存中分配数组）以及该数组的有效索引，所有引用都基于这个已定义的值。另外，如果程序在所有使用数组大小的地方都使用 MAXIMUM_DATA_VALUES，那么如果以后需要更改数组大小，前面的定义可能是程序中唯一需要更改的语句。

## 更高级的定义类型

对名字的定义可以包含不止一个简单的常数值。它可以包含表达式，而且，正如你很快将看到的，几乎可以包含任何其他内容！

以下定义名为 TWO_PI，其值为 2.0 和 3.141592654 的乘积：

```
#define TWO_PI 2.0 * 3.141592654
```

随后，你可以在程序中任何表达式 2.0 * 3.141592654 有效的地方使用这个已定义的名字。因此，你可以用以下语句替换前一个示例中 circumference 方法的 return 语句：

```
return TWO_PI * radius;
```

每当在 Objective-C 程序中遇到已定义的名字时，#define 语句中定义名右侧的所有内容都会在程序中的该点被逐字替换为该名字。因此，当预处理器在先前显示的 return 语句中遇到名字 TWO_PI 时，它会用 #define 语句中为该名字出现的内容替换这个名字。因此，每当程序中出现已定义的名字 TWO_PI 时，预处理器都会逐字替换为 2.0 * 3.141592654。

预处理器每当出现已定义的名字时都会执行逐字文本替换，这解释了为什么你通常不希望 #define 语句以分号结尾。如果你这样做了，分号也会在定义名出现的每个地方被替换到程序中。如果你将 PI 定义为

```
#define PI 3.141592654;
```

然后编写

```
return 2.0 * PI * r;
```

预处理器将把已定义名字 PI 的出现替换为 3.141592654.; 因此编译器会将此语句视为

```
return 2.0 * 3.141592654.; * r;
```

在预处理器进行替换后，这将导致语法错误。请记住，除非你确定确实需要分号，否则不要在 define 语句末尾加分号。

预处理器定义本身不必是有效的 Objective-C 表达式，只要结果表达式在使用的地方是有效的即可。例如，你可以设置这些定义：

```
#define AND &&
#define OR ||
```

然后你可以编写诸如下面的表达式：

```
if ( x > 0 AND x < 10 )
...
```

和

```
if ( y == 0 OR y == value )
...
```

你甚至可以为相等性测试包含一个 #define：

```
#define EQUALS ==
```

然后，你可以编写以下语句：

```
if ( y EQUALS 0 OR y EQUALS value )
...
```

这消除了误用单个等号进行相等性测试的非常真实的可能性。

虽然这些示例说明了 #define 的强大功能，但你应该注意，以这种方式重新定义底层语言的语法通常被认为是不良的编程实践。此外，这会使其他人更难理解你的代码。

为了让事情更有趣，已定义的值本身可以引用另一个已定义的值。因此，这两个 #define 行是完全有效的：

```
#define PI 3.141592654
#define TWO_PI 2.0 * PI
```

名字 TWO_PI 是根据先前定义的名字 PI 定义的，从而无需再次拼写出值 3.141592654。

反转定义的顺序，如本示例所示，也是有效的：

```
#define TWO_PI 2.0 * PI
#define PI 3.141592654
```

规则是，只要在程序中使用已定义的名字时所有内容都已定义，你就可以在定义中引用其他已定义的值。

合理使用 #define 通常可以减少程序中对注释的需求。

考虑以下语句：

```
if ( year % 4 == 0 && year % 100 != 0 || year % 400 == 0 )
...
```

这个表达式测试变量 year 是否为闰年。现在考虑以下 #define 语句和随后的 if 语句：

```
#define IS_LEAP_YEAR year % 4 == 0 && year % 100 != 0 \
|| year % 400 == 0
...
```

```
if ( IS_LEAP_YEAR )
...
```

通常，预处理器假设定义包含在程序的一行中。如果需要第二行，该行的最后一个字符必须是反斜杠字符。这个字符向预处理器发出继续信号，否则会被忽略。对于多个继续行也是如此；每个要继续的行都必须以反斜杠字符结尾。

前面的 if 语句比直接前面显示的那个要容易理解得多。不需要注释，因为该语句不言自明。当然，该定义将你限制为测试变量 year 以查看它是否为闰年。如果你可以编写一个定义来查看任何年份是否为闰年，而不仅仅是变量 year，那将很好。实际上，你可以编写一个接受一个或多个参数的定义，这引出了我们下一个讨论点。

IS_LEAP_YEAR 可以定义为接受名为 y 的参数，如下所示：

```
#define IS_LEAP_YEAR(y) y % 4 == 0 && y % 100 != 0 \
|| y % 400 == 0
```

与方法定义不同，你在这里不定义参数 y 的类型，因为你只是执行逐字文本替换——你并没有调用函数。请注意，在定义带参数的名字时，定义名与参数列表的左括号之间不允许有空格。




有了前面的定义，你可以编写如下语句：

```
if ( IS_LEAP_YEAR ( year ) )
...
```

这用于测试 year 的值是否为闰年。或者你可以这样写来测试 nextYear 的值是否为闰年：

```
if ( IS_LEAP_YEAR ( nextYear ) )
...
```

在前面的语句中，IS_LEAP_YEAR 的定义直接替换到 if 语句内部，参数 nextYear 替换定义中出现的 y。因此，编译器实际看到的语句如下：

```
if ( nextYear % 4 == 0 && nextYear % 100 != 0 || nextYear % 400 == 0 )
...
```

定义通常称为宏。这个术语更多用于带有一个或多个参数的定义。

这个名为 SQUARE 的宏，只是对其参数求平方：

```
#define SQUARE(x) x * x
```

虽然 SQUARE 的宏定义很简单，但在定义宏时必须避免一个有趣的陷阱。如前所述，语句 y = SQUARE (v); 将 v^2 的值赋给 y。想想下面这条语句会发生什么：

```
y = SQUARE (v + 1);
```

这条语句并不会像你预期的那样，将 (v + 1)^2 的值赋给 y。因为预处理器会将参数按原文替换到宏定义中，所以前面的表达式实际求值如下：

```
y = v + 1 * v + 1;
```

这显然无法产生预期结果。为了正确处理这种情况，SQUARE 宏的定义中需要加上括号：

```
#define SQUARE(x) ( (x) * (x) )
```

尽管前面的定义看起来可能很奇怪，但请记住，传递给 SQUARE 宏的整个表达式会按原文替换到定义中出现的 x 处。使用新的 SQUARE 宏定义后，语句 y = SQUARE (v + 1); 会被正确求值为

```
y = ( (v + 1) * (v + 1) );
```

下面的宏可以让你轻松地从 Fraction 类中即时创建新的分数：

```
#define MakeFract(x,y) [[Fraction alloc] initWith: x over: y]
```

然后你可以编写如下表达式：

```
myFract = MakeFract (1, 3); // Make the Fraction 1/3
```

在定义宏时，条件表达式运算格外实用。下面定义了一个名为 MAX 的宏，用于返回两个值中的较大值：

```
#define MAX(a,b) ( (a) > (b) ? (a) : (b) )
```

这个宏使你随后可以编写如下语句：

```
limit = MAX (x + y, minValue);
```

这将 x + y 和 minValue 中的较大值赋给 limit。在整个 MAX 定义周围加上括号，是为了确保如下表达式能被正确求值：

```
MAX (x, y) * 100
```

在每个参数周围分别加上括号，是为了确保如下表达式能被正确求值：

```
MAX (x & y, z)
```

& 运算符是按位与运算符，其优先级低于宏中使用的 > 运算符。如果没有宏定义中的括号，> 运算符会在按位与之前求值，从而产生错误的结果。

下面的宏用于测试字符是否为小写字母：

```
#define IS_LOWER_CASE(x) ( (x) >= 'a' && (x) <= 'z' )
```

因此，你可以编写如下表达式：

```
if ( IS_LOWER_CASE (c) )
...
```

你甚至可以在另一个宏定义中使用这个宏，将字符从小写转换为大写，而不改变任何非小写字符：

```
#define TO_UPPER(x) ( IS_LOWER_CASE (x) ? (x) - 'a' + 'A' : (x) )
```

同样，这里使用的是标准 ASCII 字符集。当你在第二部分学习 Foundation 字符串对象时，你将了解如何执行也适用于国际（Unicode）字符集的大小写转换。

## The #import 语句

当你使用 Objective-C 编程一段时间后，会发现自己开发了一套宏，并希望在每个程序中都能使用。但与其在每个新程序中重新输入这些宏，不如利用预处理器将所有定义收集到一个单独的文件中，然后使用 #import 语句将其包含到程序中。这些文件（类似于你以前见过但自己未编写过的文件）通常以 .h 结尾，被称为头文件或包含文件。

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

假设你将前面的定义输入到系统中名为 metric.h 的单独文件中。任何随后需要使用 metric.h 文件中包含的定义的程序，都可以通过发出以下预处理器指令来实现：

```
#import "metric.h"
```

这条语句必须出现在 metric.h 中包含的任何 #define 语句被引用之前，通常放在源文件的开头。预处理器会在系统中查找指定的文件，并有效地将文件内容复制到 #import 语句出现的精确位置。因此，文件中的任何语句都会被视为直接在该位置输入到程序中。

头文件名周围的双引号指示预处理器在一个或多个文件目录中查找指定的文件（通常首先在包含源文件的目录中查找，但预处理器实际搜索的位置可以在 Xcode 中指定）。

相反，如果将文件名用 < 和 > 字符括起来，如下所示：

```
#import <Foundation/Foundation.h>
```

则会导致预处理器仅在特定的“系统”头文件目录或目录中查找包含文件；不会搜索当前目录。同样，在 Xcode 中，你可以指定要搜索的目录。

导入文件功能最好的一点在于，它使你能够集中定义，从而确保所有程序引用相同的值。此外，如果在包含文件中包含的某个值中发现错误，只需在该位置进行更正，从而无需更正每个使用该值的程序。任何引用了错误值的程序只需重新编译，而无需进行编辑。

## 条件编译

Objective-C 预处理器提供了一种称为条件编译的功能。条件编译常用于创建可以编译为在不同计算机系统上运行的单个程序。它也常用于在程序中开启或关闭各种语句，例如打印变量值或跟踪程序执行流程的调试语句。

### The #ifdef, #endif, #else, and #ifndef 语句

不幸的是，程序有时必须依赖于系统相关参数，这些参数在不同设备（例如 iPhone 与 iPad）或特定操作系统版本（例如 Leopard 与 Snow Leopard）上需要以不同方式指定。

如果你有一个大型程序，其中有许多这样的依赖于特定计算机系统硬件和/或软件的内容（你应尽量减少这种情况），那么你最终可能会有许多需要更改的值，才能在另一个环境中运行。

你可以使用预处理器的条件编译功能，帮助减少更改这些值的问题，并将每台不同机器的这些定义值纳入程序中。作为一个简单示例，下面的语句效果是：如果符号 IPAD 已经被定义，则将 kImageFile 定义为 @"barnHD.png"；否则定义为 @"barn.png"：

```
#ifdef IPAD
# #define kImageFile @"barnHD.png"
#else
# #define kImageFile @"barn.png"
#endif
```

如你所见，在以 # 开头的预处理器语句后，可以放置一个或多个空格。

#ifdef、#else 和 #endif 语句的行为与你预期的一致。如果 #ifdef 行上指定的符号已经被定义（通过 #define 语句或在编译程序时通过命令行），则编译器处理直到 #else、#elif 或 #endif 为止的后续行；否则，这些行将被忽略。




要向预处理器定义符号 IPAD，语句

```
#define IPAD 1
```

或者甚至只需

```
#define IPAD
```

即可。如您所见，在定义名称后不需要出现任何文本即可满足 #ifdef 测试。编译器还允许您在编译程序时通过编译器命令的特殊选项向预处理器定义名称。命令行

```
gcc -framework Foundation -D IPAD program.m -
```

向预处理器定义名称 IPAD，导致 program.m 内部的所有 #ifdef IPAD 语句求值为真（请注意，必须在命令行上在程序名称之前键入 -D IPAD）。这种技术使您能够在不编辑源程序的情况下定义名称。

在 Xcode 中，您可以通过选择 Build Settings，All，LLVM GCC 4.2 – Preprocessing，Preprocessor Macros 来添加新的定义名称并指定其值。您可以在图 12.1 中看到 Xcode 4 中定义的符号 IPAD 的屏幕截图。

![](img/5fde706c2403471710635b881cbb8ab4_260_0.png)

图 12.1 定义预处理器标识符 IPAD

#ifndef 语句与 #ifdef 遵循相同的思路。该语句的使用方式类似，只不过它会在指示的符号未定义时处理随后的行。

如前所述，条件编译在调试程序时很有用。您的程序中可能嵌入了许多 NSLog 调用，用于显示中间结果和跟踪执行流程。如果定义了特定名称（例如 DEBUG），您可以通过条件编译将这些语句编译进程序来启用它们。例如，您可以使用以下语句序列，仅在程序使用定义的名称 DEBUG 编译时才显示某些变量的值：

```
#ifdef DEBUG
NSLog(@"User name = %s, id = %i", UserName, userID);
#endif
```

程序中可能有许多这样的调试语句。在调试程序时，可以使用定义的 DEBUG 进行编译，以编译所有调试语句。当程序正常工作时，可以在未定义 DEBUG 的情况下重新编译。这还有一个额外的好处，即减小程序的大小，因为所有调试语句都不会被编译进去。

## #if 和 #elif 预处理器语句

#if 预处理器语句提供了一种更通用的控制条件编译的方法。#if 语句可用于测试常量表达式是否求值为非零。如果表达式的结果非零，则处理随后直到 #else、#elif 或 #endif 的行；否则，将跳过这些行。

作为这种用法的示例，以下行出现在 Foundation 头文件 NSString.h 中：

```
#if MAC_OS_X_VERSION_MIN_REQUIRED < MAC_OS_X_VERSION_10_5
#define NSMaximumStringLength (INT_MAX-1)
#endif
```

这会测试已定义变量 MAC_OS_X_VERSION_MIN_REQUIRED 的值与已定义变量 MAC_OS_X_VERSION_10_5 的值。如果前者小于后者，则处理随后的 #define；否则，将其跳过。推测，如果程序在 MAC OS X 10.5 或更高版本上编译，这会将字符串的最大长度设置为整数的最大大小减 1。

特殊运算符

```
defined (name)
```

也可用于 #if 语句中。这一组预处理器语句的作用相同：

```
#if defined (DEBUG)
...
#endif
```

和

```
#ifdef DEBUG
...
#endif
```

以下语句出现在 NSObjCRuntime.h 头文件中，目的是根据正在使用的特定编译器来定义 NS_INLINE（如果尚未定义）：

```
#if !defined(NS_INLINE)
#if defined(__GNUC__)
#define NS_INLINE static __inline_attribute__((always_inline))
#elif defined(__MWERKS__) || defined(__cplusplus)
#define NS_INLINE static inline
#elif defined(_MSC_VER)
#define NS_INLINE static __inline
#elif defined(__WINDOWS__)
#define NS_INLINE static __inline__
#endif
#endif
```

#if 的另一种常见用法出现在如下代码序列中：

```
#if defined (DEBUG) && DEBUG
...
#endif
```

这会导致 #if 之后直到 #endif 之前的语句仅在 DEBUG 已定义且具有非零值时才被处理。

由于可以使用表达式，而且 0 始终为假，程序员（包括我自己）通常会通过将代码块包裹在 #if 0 ... #endif 预处理器语句对中来注释掉一段代码。

## #undef 语句

有时您需要使已定义的名称变为未定义。为此，请使用 #undef 语句。要删除特定名称的定义，请编写以下内容：

```
#undef name
```

因此，此语句删除 IPAD 的定义：

```
#undef IPAD
```

随后的 #ifdef IPAD 或 #if defined (IPAD) 语句求值为假。

关于预处理器的讨论到此结束。

## 练习

- 1. 在您的机器上找到系统头文件 limits.h 和 float.h。检查这些文件以查看其中包含的内容。如果这些文件包含其他头文件，也请务必找到它们以检查其内容。

- 2. 定义一个名为 MIN 的宏，用于返回两个值中的较小值。然后编写一个程序来测试该宏定义。

- 3. 定义一个名为 MAX3 的宏，用于返回三个值中的最大值。编写一个程序来测试该定义。

- 4. 编写一个名为 IS_UPPER_CASE 的宏，如果字符是大写字母，则返回非零值。

- 5. 编写一个名为 IS_ALPHABETIC 的宏，如果字符是字母字符，则返回非零值。该宏应使用章节文本中定义的 IS_LOWER_CASE 宏和练习 4 中定义的 IS_UPPER_CASE 宏。

- 6. 编写一个名为 IS_DIGIT 的宏，如果字符是 0 到 9 的数字，则返回非零值。在另一个名为 IS_SPECIAL 的宏的定义中使用此宏，如果字符是特殊字符（即不是字母也不是数字），则返回非零结果。请务必使用练习 5 中开发的 IS_ALPHABETIC 宏。

- 7. 编写一个名为 ABSOLUTE_VALUE 的宏，用于计算其参数的绝对值。确保该宏能正确求值类似以下的表达式：
- ABSOLUTE_VALUE (x + delta)

*本页故意留空*

# 底层 C 语言特性

本章描述了编写 Objective-C 程序不一定需要知道的 Objective-C 语言特性。事实上，其中大部分都来自底层 C 编程语言。函数、结构、指针、联合和数组等特性最好按需学习。由于 C 是过程式语言，其中一些特性与面向对象编程背道而驰。它们还可能干扰 Foundation 框架实现的一些策略，例如内存分配方法或处理包含多字节字符的字符串。

**注意**
在 C 级别有处理多字节字符的方法，但 Foundation 通过其 `NSString` 类提供了一个更优雅的解决方案。

另一方面，某些应用程序可能要求您使用较低级别的方法，也许是为了优化。例如，如果您正在处理大型数据数组，可能希望使用 C 的内置数据结构，而不是 Foundation 的数组对象（在第 15 章“数字、字符串和集合”中有所描述）。如果正确使用，函数也很有用，可用于对重复操作进行分组并模块化程序。

浏览本章以了解材料概览，并在阅读完第二部分“Foundation 框架”后再回来。或者您可以完全跳过本章，直接进入第二部分（涵盖 Foundation 框架）。如果您最终需要支持他人的代码或开始浏览某些 Foundation 框架头文件，您将会遇到本章中涵盖的一些结构。几个 Foundation 数据类型，例如 `NSRange`、`NSPoint` 和 `NSRect`，需要对结构有基本的了解，结构在此章中有所描述。在这种情况下，您可以返回本章并阅读相应部分以理解这些概念。





## 数组

Objective-C 语言允许用户定义一组称为数组的有序数据项。本节介绍如何定义和操作数组。后续章节将说明数组如何与函数、结构、字符串和指针一起工作。

假设你想将一组成绩读入计算机，然后对这些成绩执行一些操作，例如按升序排序、计算平均值或查找中位数。在对一组成绩进行排序的过程中，你可以一直执行此操作，直到输入每个成绩。

在 Objective-C 中，你可以定义一个名为 grades 的变量，它表示的不是单个成绩值，而是一整组成绩。然后，你可以使用称为索引号或下标的数字来引用集合中的每个元素。而在数学中，带下标的变量 x_i 指的是集合中第 i 个元素 x，在 Objective-C 中，等效的表示法如下：

```
x[i]
```

因此，表达式 grades[5]（读作 "grades sub 5"）引用名为 grades 的数组中的第 5 个元素。在 Objective-C 中，数组元素从数字 0 开始，因此 grades[0] 实际上引用数组的第一个元素。

你可以在任何可以使用普通变量的地方使用单个数组元素。例如，你可以使用如下语句将数组值赋给另一个变量：

```
g = grades[50];
```

该语句将 grades[50] 中包含的值赋给 g。更一般地，如果 i 被声明为整数变量，则语句

```
g = grades[i];
```

将 grades 数组中第 i 个元素包含的值赋给 g。

可以通过在等号左侧指定数组元素，将值存储在数组元素中。在语句

```
grades[100] = 95;
```

中，值 95 被存储在 grades 数组的第 100 个元素中。

你可以通过更改用作数组下标的变量的值，轻松遍历数组中的元素。因此，for 循环

```
for ( i = 0; i < 100; ++i )
    sum += grades[i];
```

遍历 grades 数组的前 100 个元素（元素 0–99），并将每个成绩的值加到 sum 中。当 for 循环结束时，变量 sum 包含 grades 数组前 100 个值的总和（假设在进入循环之前 sum 已设置为 0）。

与其他类型的变量一样，在使用数组之前必须声明数组。声明数组涉及声明数组中将包含的元素类型（如 int、float 或对象），以及将存储在数组中的元素最大数量。

定义

```
Fraction *fracts [100];
```

将 fracts 定义为包含 100 个分数的数组。你可以使用下标 0–99 对此数组进行有效引用。

表达式

```
fracts[2] = [fracts[0] add: fracts[1]];
```

调用 Fraction 的 add: 方法，将 fracts 数组中的前两个分数相加，并将结果存储在数组的第三个位置中。

### 程序 13.1

```
// Program to generate the first 15 Fibonacci numbers
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int Fibonacci[15], i;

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

我们称之为 F0 和 F1 的前两个斐波那契数分别定义为 0 和 1。此后，每个后续斐波那契数 Fi 定义为前两个斐波那契数 Fi-2 和 Fi-1 的和。因此，Fi 是通过将 F0 和 F1 的值相加来计算的。在前面的程序中，这直接对应于通过将 Fibonacci[0] 和 Fibonacci[1] 的值相加来计算 Fibonacci[2]。此计算在 for 循环内执行，该循环计算 F2–F14（或等效地，Fibonacci[2] 到 Fibonacci[14]）的值。

### 初始化数组元素

正如你可以在声明变量时为其赋予初始值一样，你可以为数组元素赋予初始值。只需从第一个元素开始列出数组的初始值即可。列表中的值用逗号分隔，整个列表用一对大括号括起来。

语句

```
int integers[5] = { 0, 1, 2, 3, 4 };
```

将 integers[0] 的值设置为 0，integers[1] 的值设置为 1，integers[2] 的值设置为 2，以此类推。

字符数组的初始化方式类似；因此，语句

```
char letters[5] = { 'a', 'b', 'c', 'd', 'e' };
```

定义字符数组 letters，并将五个元素分别初始化为字符 'a'、'b'、'c'、'd' 和 'e'。

你不必完全初始化整个数组。如果指定的初始值较少，则只初始化相同数量的元素；数组中剩余的值设置为零。因此，声明

```
float sample_data[500] = { 100.0, 300.0, 500.5 };
```

将 sample_data 的前三个元素初始化为 100.0、300.0 和 500.5，并将剩余 497 个元素设置为 0。

通过将元素号用一对方括号括起来，你可以按任意顺序初始化特定数组元素。例如，

```
int x = 1233;
int a[] = { [9] = x + 1, [2] = 3, [1] = 2, [0] = 1 };
```

定义一个名为 a 的 10 元素数组（基于数组中的最高索引），并将最后一个元素初始化为 x + 1 的值（1234）。此外，它将前三个元素分别初始化为 1、2 和 3。

### 字符数组

程序 13.2 说明了如何使用字符数组。然而，有一点值得讨论。你能发现吗？

### 程序 13.2

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    char word[] = { 'H', 'e', 'l', 'l', 'o', '!' };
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

在这种情况下，数组的大小根据初始化元素的数量自动确定。因为程序 13.2 为数组 word 列出了六个初始值，Objective-C 语言隐式地将数组维度设置为六个元素。

只要在定义数组时初始化数组中的每个元素，这种方法就很好。如果不是这种情况，则必须显式地对数组进行维度设置。

如果在字符数组末尾放置一个终止空字符 ('\0')，则会创建通常称为字符串的内容。如果你用下面这行代码替换程序 13.2 中 word 的初始化

```
char word[] = { 'H', 'e', 'l', 'l', 'o', '!', '\0' };
```

则可以随后使用单个 NSLog 调用显示该字符串，如下所示：

```
NSLog (@"%s", word);
```

之所以有效，是因为 %s 格式字符告诉 NSLog 继续显示字符，直到遇到终止空字符为止。这就是你放在 word 数组末尾的字符。

### 多维数组

迄今为止你所见到的数组类型都是线性数组——也就是说，它们都只处理单个维度。该语言允许你定义任何维度的数组。本节将介绍二维数组。

二维数组最自然的应用之一出现在矩阵的情况下。考虑这里显示的 4 x 5 矩阵：

```
10 5 -3 17 82
9 0 0 8 -7
32 20 1 0 14
0 0 8 7 6
```

在数学中，矩阵的元素通常使用双下标来引用。如果前面的矩阵称为 M，则表示法 M_i,j 将引用第 i 行、第 j 列的元素，其中 i 的范围是 1 到 4，j 的范围是 1 到 5。表示法 M_3,2 将引用值 20，该值位于矩阵的第三行、第二列。类似地，M_4,5 将引用第四行、第五列中包含的元素（值 6）。

在 Objective-C 中，引用二维数组元素时使用类似的表示法。但是，因为 Objective-C 喜欢从 0 开始编号事物，所以矩阵的第一行实际上是行 0，第一列实际上是列 0。前面的矩阵将具有如下图所示的行和列标识：

| 行 (i) | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 0 | 10 | 5 | -3 | 17 | 82 |
| 1 | 9 | 0 | 0 | 8 | -7 |
| 2 | 32 | 20 | 1 | 0 | 14 |
| 3 | 0 | 0 | 8 | 7 | 6 |





在数学中使用的记法为 Mij，而在 Objective-C 中，等效的记法如下：

```
M[i] [j]
```

请记住，第一个索引号指的是行号，而第二个索引号引用的是列。因此，语句

```
sum = M[0] [2] + M[2] [4];
```

将第 0 行第 2 列（值为 -3）中的值与第 2 行第 4 列（值为 14）中的值相加，并将结果 11 赋给变量 sum。

二维数组的声明方式与一维数组相同；因此，

```
int M [4] [5];
```

该语句将数组 M 声明为一个包含 4 行 5 列（共 20 个元素）的二维数组。数组中的每个位置都定义为包含一个整数值。

二维数组的初始化方式与其一维数组对应物类似。在列出用于初始化的元素时，值按行列出。花括号对用于将一行的初始化列表与下一行分隔开。因此，要定义并初始化数组 M 为前面表格中列出的元素，可以使用如下语句：

```
int M [4] [5] = {
{ 10, 5, -3, 17, 82 },
{ 9, 0, 0, 8, -7 },
{ 32, 20, 1, 0, 14 },
{ 0, 0, 8, 7, 6 }
};
```

请特别注意上述语句的语法。请注意，除了最后一行外，每个结束一行的右花括号后都需要加逗号。内部花括号对的使用实际上是可选的。如果未提供这些花括号，则初始化按行进行。因此，上述语句也可以写成如下形式：

```
int M [4] [5] = {
10, 5, -3, 17, 82, 9, 0, 0, 8, -7, 32, 20, 1, 0, 14, 0, 0, 8, 7, 6 };
```

与一维数组一样，整个数组不必全部初始化。如下语句仅将矩阵中每一行的前三个元素初始化为指定值：

```
int M [4] [5] = {
{ 10, 5, -3 },
{ 9, 0, 0 },
{ 32, 20, 1 },
{ 0, 0, 8 }
};
```

其余值设置为 0。请注意，在这种情况下，内部花括号对是强制正确初始化所必需的。如果没有它们，则会改为初始化前两行和第三行的前两个元素。（请自行验证此情况。）

## 函数

NSLog 例程是迄今为止你在每个程序中都使用过的一个函数示例。事实上，每个程序也都使用过一个名为 main 的函数。让我们回到你编写的第一个程序（程序 2.1），它在终端上显示了短语 "编程很有趣。"：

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

名为 printMessage 的函数产生相同的输出：

```
void printMessage (void)
{
    NSLog (@"Programming is fun.");
}
```

函数定义的第一行向编译器说明了函数的四个方面：

- 调用者是谁
- 返回值的类型
- 函数名
- 接受的参数数量和类型

printMessage 函数定义的第一行告诉编译器，printMessage 是函数名，且该函数不返回值（首次使用关键字 void）。与方法不同，你不将函数的返回类型放在一组括号内。事实上，如果你这样做，会收到编译器错误消息。

在告诉编译器 printMessage 不返回值之后，第二次使用关键字 void 表示它不接受参数。

请记住，main 是 Objective-C 系统中一个特殊认可的名称，它始终指示程序开始执行的位置。必须始终存在 main。因此，你可以向前面的代码添加一个 main 函数，从而得到一个完整的程序，如程序 13.3 所示。

## 程序 13.3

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

## 程序 13.3 输出

编程很有趣。

程序 13.3 包含两个函数：printMessage 和 main。如前所述，调用函数的想法并不新鲜。由于 printMessage 不接受参数，你只需列出其名称，后跟一对打开和关闭的括号即可调用它。

## 参数和局部变量

在第 5 章“程序循环”中，你开发了用于计算三角数的程序。在这里，你定义一个函数来生成三角数，并恰当地将其命名为 calculateTriangularNumber。作为函数的参数，你指定要计算哪个三角数。然后函数计算所需的数字并显示结果。程序 13.4 显示了完成该任务的函数以及一个用于尝试的 main 例程。

## 程序 13.4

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

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    calculateTriangularNumber (10);
    calculateTriangularNumber (20);
    calculateTriangularNumber (50);

    [pool drain];
    return 0;
}
```

## 程序 13.4 输出

```
Triangular number 10 is 55
Triangular number 20 is 210
Triangular number 50 is 1275
```

calculateTriangularNumber 函数的第一行如下：

```
void calculateTriangularNumber (int n)
```

它告诉编译器，calculateTriangularNumber 是一个不返回值（关键字 void）的函数，并且它接受一个名为 n 的单个参数，该参数是 int 类型。请再次注意，你不能将参数类型放在括号内，就像你编写方法时习惯做的那样。

左花括号表示函数定义的开始。因为你想计算第 n 个三角数，所以必须设置一个变量来存储正在计算的三角数的值。你还需要一个变量作为循环索引。变量 triangularNumber 和 i 为此目的而定义，并声明为 int 类型。你以与在以前程序的 main 例程中定义和初始化变量相同的方式来定义和初始化这些变量。

函数中的局部变量的行为与方法中的相同：如果在函数内部为变量赋予初始值，则每次调用函数时都会将该初始值赋给变量。

在函数内部定义的变量（与方法中一样）称为自动局部变量，因为它们在每次调用函数时会自动“创建”，并且它们的值是函数局部的。

静态局部变量使用关键字 static 声明，在函数调用之间保留其值，并且默认初始值为 0。

局部变量的值只能由定义该变量的函数访问。其值不能直接从函数外部访问。

回到我们的程序示例，在定义局部变量后，函数计算三角数并在终端上显示结果。右花括号随后定义了函数的结束。

在 main 例程中，值 10 作为第一次调用 calculateTriangularNumber 的参数传递。然后执行直接转移到函数中，其中值 10 成为函数内部形式参数 n 的值。然后函数计算第 10 个三角数的值并显示结果。

下次调用 calculateTriangularNumber 时，传递参数 20。在类似的过程中，如前所述，此值成为函数内部 n 的值。然后函数计算第 20 个三角数的值并显示答案。

## 返回函数结果

与方法一样，函数可以返回一个值。使用 return 语句返回的值的类型必须与函数声明的返回类型一致。以如下形式开始的函数声明

```
float kmh_to_mph (float kmh_speed)
```

开始定义一个名为 kmh_to_mph 的函数，它接受一个名为 kmh_speed 的 float 参数并返回一个浮点值。同样，

```
int gcd (int u, int v)
```

定义了一个名为 gcd 的函数，带有整数参数 u 和 v 并返回一个整数值。让我们将程序 5.7 中使用的最大公约数算法重写为函数形式。传递给函数的两个参数是你想要计算其最大公约数（gcd）的两个数字（参见程序 13.5）。

## 程序 13.5

```
#import <Foundation/Foundation.h>
// This function finds the greatest common divisor of two
// nonnegative integer values and returns the result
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
main ()
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int result;
```





## 程序 13.5 输出

```
result = gcd (150, 35);
NSLog (@"The gcd of 150 and 35 is %i", result);

result = gcd (1026, 405);
NSLog (@"The gcd of 1026 and 405 is %i", result);

NSLog (@"The gcd of 83 and 240 is %i", gcd (83, 240));
[pool drain];
return 0;
}
```

```
The gcd of 150 and 35 is 5
The gcd of 1026 and 405 is 27
The gcd of 83 and 240 is 1
```

函数 gcd 被定义为接受两个整数参数。该函数通过其形式参数名 u 和 v 来引用这些参数。在将变量 temp 声明为 int 类型后，程序在终端上显示参数 u 和 v 的值，以及一条适当的消息。然后该函数计算并返回两个整数的最大公约数。

```
result = gcd (150, 35);
```

这表示调用函数 gcd，传入参数 150 和 35，并将该函数返回的值存储在变量 result 中。

如果省略函数的返回类型声明，编译器将假设该函数返回一个整数——实际上它会返回一个值。许多程序员利用这一事实，省略返回整数的函数的返回类型声明。然而，这是一种你应该避免的不良编程习惯。编译器会警告你返回类型默认为 int，这表明你做错了什么！

函数的默认返回类型与方法不同。请回顾，如果未为方法指定返回类型，编译器将假设它返回 id 类型的值。同样，你应该始终为方法声明返回类型，而不是依赖这一事实。

## 声明返回类型和参数类型

我们之前提到过，Objective-C 编译器默认假设函数返回 int 类型的值。更具体地说，每当对函数进行调用时，编译器都会假设该函数返回 int 类型的值，除非发生了以下两种情况之一：

- 函数在程序中已在函数调用之前定义。
- 函数返回的值已在函数调用之前声明。为函数声明返回类型和参数类型称为原型声明。

函数声明不仅用于声明函数的返回类型，还用于告诉编译器函数接受多少个参数及其类型。这类似于在定义新类时在 @interface 部分中声明方法。

要将 absoluteValue 声明为返回 float 类型值且接受单个参数（同样为 float 类型）的函数，可以使用以下原型声明：

```
float absoluteValue (float);
```

如你所见，你只需在括号内指定参数类型，而不需要指定其名称。如果需要，可以在类型后可选地指定一个“虚拟”名称：

```
float absoluteValue (float x);
```

这个名称不必与函数定义中使用的名称相同——编译器无论如何都会忽略它。

编写原型声明的一种万无一失的方法是简单地复制函数实际定义的第一行。记得在末尾加上分号。

如果函数接受可变数量的参数（如 NSLog 和 scanf 的情况），则必须通知编译器。声明

```
void NSLog (NSString *format, ...);
```

这告诉编译器，NSLog 将一个 NSString 对象作为其第一个参数，后面跟着任意数量的其他参数（使用 ...）。NSLog 在特殊文件 Foundation/Foundation.h 中声明，这就是为什么你一直在每个程序开头放置以下行的原因之一：

```
#import <Foundation/Foundation.h>
```

如果没有这一行，编译器可能会假设 NSLog 接受固定数量的参数，这可能导致生成错误的代码。

只有在函数调用之前放置了函数的定义或声明了函数及其参数类型时，编译器在调用函数时才会自动将你的数值参数转换为适当的类型。

请参考关于函数的一些提醒和建议：

- 默认情况下，编译器假设函数返回 int。
- 定义返回 int 的函数时，应将其定义为 int。
- 定义不返回值的函数时，应将其定义为 void。
- 只有在先前定义或声明了函数的情况下，编译器才会将你的参数转换为函数期望的类型。

为保险起见，声明程序中的所有函数，即使它们在调用之前定义。你以后可能决定将它们移动到文件的其他位置，甚至移动到另一个文件。一个好的策略是将函数声明放在头文件中，然后将该文件导入到你的模块中。

函数默认是外部的。也就是说，函数的默认作用域是它可以被任何与该函数链接的文件中包含的任何函数或方法调用。你可以通过将函数设为 static 来限制其作用域。方法是在函数声明前放置关键字 static，如下所示：

```
static int gcd (int u, int v)
{
    ...
}
```

静态函数只能由出现在包含函数定义的同一文件中的其他函数或方法调用。

## 函数、方法和数组

要将单个数组元素传递给函数或方法，请以通常的方式将数组元素指定为参数。因此，如果你有一个用于计算平方根的 squareRoot 函数，并想要获取 averages[i] 的平方根并将结果赋给名为 sq_root_result 的变量，那么如下语句即可工作：

```
sq_root_result = squareRoot (averages[i]);
```

将整个数组传递给函数或方法则是完全不同的事情。要传递数组，只需在函数或方法调用中列出数组名，不带任何下标。例如，如果假设 grade_scores 已被声明为包含 100 个元素的数组，则表达式

```
minimum (grade_scores)
```

将数组 grade_scores 中包含的全部 100 个元素传递给名为 minimum 的函数。自然，minimum 函数必须期望将整个数组作为参数传递，并必须做出相应的形式参数声明。

此函数查找包含指定数量元素的数组中的最小整数值：

```
// Function to find the minimum in an array
int minimum (int values[], int numElements)
{
    int minValue, i;

    minValue = values[0];

    for ( i = 1; i < numElements; ++i )
        if ( values[i] < minValue )
            minValue = values[i];

    return (minValue);
}
```

函数 minimum 被定义为接受两个参数：第一个是你想要查找其最小值的数组，第二个是数组中的元素个数。函数头中紧跟在 values 后面的开括号和闭括号告知 Objective-C 编译器，values 是一个整数数组。编译器不关心它的大小。

形式参数 numElements 用作 for 语句中的上限。因此，for 语句遍历数组，从 values[1] 到数组的最后一个元素，即 values[numElements - 1]。

如果函数或方法更改了数组元素的值，则该更改会作用于传递给函数或方法的原始数组。即使在函数或方法执行完成后，此更改仍然有效。

数组与简单变量或数组元素（函数或方法无法更改其值）表现不同的原因，值得稍作解释。我们说过，当调用函数或方法时，作为参数传递的值会被复制到相应的形式参数中。这一说法仍然有效。但是，在处理数组时，数组的全部内容不会被复制到形式参数数组中。相反，会传递一个指针，指示数组在计算机内存中的位置。因此，对形式参数数组所做的任何更改实际上都是对原始数组进行的，而不是对数组的副本。因此，当函数或方法返回时，这些更改仍然有效。

## 块

块是 C 语言的最近扩展。它们不是标准 ANSI C 定义的一部分，而是由 Apple, Inc. 添加到语言中的。块在外观和行为上与函数非常相似。语法需要一些时间来适应。你可以向块传递参数，就像向函数传递参数一样。你也可以从块返回一个值。与函数不同，块可以定义在函数或方法内部，并可以访问其作用域内块之外定义的任何变量。通常，可以访问此类变量，但不能更改它们的值。有一个特殊的 __block 修饰符（即单词 block 前面的两个下划线字符），它使你能够从块内部修改变量的值，你将很快看到它的用法。





块可以作为参数传递给函数和方法，在第二部分“Foundation Framework”中，你将了解一些期望将块作为参数的方法。块的一个优势是，它们可以由系统调度，由其他处理器或应用程序中的其他线程执行。

让我们从一个简单的示例开始。回顾本章中编写的第一个名为 printMessage 的函数：

```
void printMessage (void)
{
    NSLog (@"Programming is fun.");
}
```

下面是一个完成相同任务的块：

```
^(void)
{
    NSLog (@"Programming is fun.");
}
```

块由前导插入符 ^ 字符标识。其后跟随块接受的带括号的参数列表。在我们的例子中，块不接受任何参数，因此我们像在函数定义中一样编写 void。

只要变量声明正确，就可以将此块分配给名为 printMessage 的变量（语法在这里变得棘手）：

```
void (^printMessage)(void) =
    ^(void) {
        NSLog (@"Programming is fun.");
    };
```

在等号左侧，我们指定 printMessage 是指向不接受参数且不返回值的块的指针。请注意，赋值语句以分号结束。

执行由变量引用的块的方式与调用函数相同：

```
printMessage ();
```

程序 13.6 将所有这些整合到一个示例中。

### 程序 13.6

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    void (^print_message)(void) =
        ^(void) {
            NSLog (@"Programming is fun.");
        };

    printMessage ();
    [pool drain];
    return 0;
}
```

### 程序 13.6 输出

```
Programming is fun.
```

程序 13.7 是程序 13.4 的重写版本，使用块而不是函数。块可以定义为全局或局部。在此示例中，我们将在 main 之外定义块，使其具有外部和全局作用域。

### 程序 13.7

```
#import <Foundation/Foundation.h>

// Block to calculate the nth triangular number
void (^calculateTriangularNumber) (int) =
    ^(int n) {
        int i, triangularNumber = 0;

        for ( i = 1; i <= n; ++i )
            triangularNumber += i;

        NSLog (@"Triangular number %i is %i.", n, triangularNumber);
    };

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    calculateTriangularNumber (10);
    calculateTriangularNumber (20);
    calculateTriangularNumber (50);

    [pool drain];

    return 0;
}
```

### 程序 13.7 输出

```
Triangular number 10 is 55
Triangular number 20 is 210
Triangular number 50 is 1275
```

比较程序 13.4 中函数的语法与程序 13.7 中定义的块的语法。块指针变量 calculateTriangularNumber 被定义为接受一个 int 参数且不返回值。

如前所述，块可以返回一个值。下面是程序 13.5 中 gcd 函数的块形式重写：

```
int (^gcd)(int, int) =
^(int u, int v) {
    int temp;

    while ( v != 0 ) {
        temp = u % v;
        u = v;
        v = temp;
    }

    return u;
};
```

块可以访问其定义所在作用域内的变量。该变量的值是块*定义时*的值。程序 13.8 说明了这一点。

### 程序 13.8

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int foo = 10;

    void (^printFoo)(void) =
    ^(void) {
        NSLog (@"foo = %i", foo);
    };

    foo = 15;

    printFoo ();

    [pool drain];
    return 0;
}
```

### 程序 13.8 输出

```
foo = 10
```

printFoo 块可以访问局部变量 foo 的值。请注意，显示的值是 10，而不是 15。这是因为该值是块定义时的值，而不是执行时的值。

默认情况下，你无法修改块外部定义的变量的值。因此，如果你尝试在块内更改 foo 的值（参见程序 13.9），编译器会报出以下错误消息：Assignment of read-only variable 'foo'。

### 程序 13.9

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int foo = 10;

    void (^printFoo) (void) =
    ^(void) {
        NSLog (@"foo = %i", foo);

        foo = 20; // ** THIS LINE GENERATES A COMPILER ERROR
    };

    foo = 15;

    printFoo ();
    NSLog (@"foo = %i", foo);

    [pool drain];
    return 0;
}
```

如果你在程序 13.9 中局部变量 foo 的定义前插入 __block 修饰符，使其读起来如下：

```
__block int foo = 10;
```

并运行程序，你将得到以下两行输出：

```
foo = 10
foo = 20
```

第一行验证传递给块的 foo 的值仍然是块定义时的值。第二行验证块能够将 foo 的值更改为 20。

这结束了我们对块的介绍。在第 15 章中，你将找到更多关于块用法的示例。

## 结构

Objective-C 语言除了数组之外，还提供了另一种对元素进行分组的工具。你也可以使用结构，结构是本节讨论的基础。

假设你想在程序中存储一个日期——例如 7/18/11——也许用于某些程序输出的标题，甚至用于计算目的。存储日期的自然方法是简单地将月份分配给名为 month 的整数变量，将日期分配给名为 day 的整数变量，将年份分配给名为 year 的整数变量。

因此，语句

```
int month = 7, day = 18, year = 2011;
```

将工作得很好。这是一种完全可接受的方法。但是，如果你的程序还需要存储多个日期怎么办？最好能以某种方式将这些三变量组分组。

你可以在 Objective-C 语言中定义一个名为 date 的结构，它由表示月份、日期和年份的三个组件组成。此类定义的语法相当简单：

```
struct date
{
    int month;
    int day;
    int year;
};
```

刚才定义的 date 结构包含三个名为 month、day 和 year 的整数成员。本质上，date 的定义在语言中定义了一个新类型，之后可以声明变量为 struct date 类型，如下面的定义所示：

```
struct date today;
```

你也可以通过单独的定义将名为 purchaseDate 的变量定义为相同类型：

```
struct date purchaseDate;
```

或者你可以简单地将两个定义放在同一行上：

```
struct date today, purchaseDate;
```

与 int、float 或 char 类型的变量不同，处理结构变量时需要特殊语法。结构成员通过指定变量名，后跟句点和成员名来访问。例如，要将变量 today 中 day 的值设置为 21，你会写：

```
today.day = 21;
```

请注意，变量名、句点和成员名之间不允许有空格。

等等！这不是我们用来访问对象属性的同一个运算符吗？回顾一下，我们可以写这样的语句

```
myRect.width = 12;
```

以调用 Rectangle 对象的 setter 方法（名为 setWidth:），并将参数值 12 传递给它。这里不会产生混淆：编译器会确定点运算符左侧是结构还是对象，并妥善处理情况。

回到 struct date 示例，要将 today 中的 year 设置为 2011，可以使用此表达式：

```
today.year = 2011;
```



最后，要测试 month 的值是否等于 12，可以使用这样的语句：

```
if ( today.month == 12 )
    next_month = 1;
```

程序 13.10 将前面的讨论整合到一个实际程序中。

## 程序 13.10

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
    today.year = 2011;

    NSLog (@"Today's date is %i/%i/%.2i.", today.month,
           today.day, today.year % 100);

    [pool drain];
    return 0;
}
```

### 程序 13.10 输出

Today's date is 9/25/11.

main 内的第一条语句定义了名为 date 的结构，由三个名为 month、day 和 year 的整数成员组成。第二条语句将变量 today 声明为 struct date 类型。因此，第一条语句仅定义了日期结构的样子。Objective-C 编译器不会在计算机内部预留存储空间。第二条语句声明一个 struct date 类型的变量，因此确实为结构变量 today 的三个整数成员预留了内存。

赋值之后，适当的 NSLog 调用会显示结构内部包含的值。today.year 除以 100 的余数在传递给 NSLog 函数之前计算，这样年份只显示 11。NSLog 调用中的 %.2i 格式字符指定至少显示两个字符，从而强制显示年份的前导零。

在表达式求值方面，结构成员遵循与 Objective-C 语言中普通变量相同的规则。将整数结构成员除以另一个整数执行整数除法，如下所示：

```
century = today.year / 100 + 1;
```

假设你想编写一个简单程序，接受今天的日期作为输入并向用户显示明天的日期。乍一看，这似乎是一个完全简单的任务。你可以要求用户输入今天的日期，然后通过一系列语句计算明天的日期，如下所示：

```
tomorrow.month = today.month;
tomorrow.day = today.day + 1;
tomorrow.year = today.year;
```

当然，前面的语句对大多数日期都能正常工作，但以下两种情况无法正确处理：

- 如果今天的日期处于月末
- 如果今天的日期处于年末（即今天的日期是 12 月 31 日）

一种简单判断今天的日期是否处于月末的方法是，建立一个与每个月天数对应的整数数组。然后在数组中查找特定月份，即可得到该月的天数。

## 初始化结构

初始化结构类似于初始化数组——元素简单地列在一对花括号内，用逗号分隔每个元素。

要将日期结构变量 today 初始化为 2011 年 7 月 2 日，可以使用此语句：

```
struct date today = { 7, 2, 2011 };
```

与数组初始化一样，列出的值可以少于结构包含的成员。因此，语句

```
struct date today = { 7 };
```

将 today.month 设置为 7，但不为 today.day 或 today.year 提供初始值。在这种情况下，它们的默认初始值未定义。

可以使用表示法

```
.member = value
```

在初始化列表中，如

```
struct date today = { .month = 7, .day = 2, .year = 2011 };
```

和

```
struct date today = { .year = 2011 };
```

最后一条语句仅将结构中的年份设置为 2011。如你所知，其他两个成员未定义。

## 结构中的结构

Objective-C 在定义结构方面提供了极大的灵活性。例如，你可以定义一个结构，其本身包含其他结构作为一个或多个成员，或者定义包含数组的结构。

你在第 10 章“更多关于变量和数据类型”中了解过 typedef 语句。在你的 iOS 程序中，你经常需要处理矩形。例如，矩形定义了 iPhone 或 iPad 屏幕上窗口的大小和位置。它们还定义子视图（或所谓的子视图）的位置和大小。有三种基本数据类型被使用，并通过 typedef 定义：

- 1. CGPoint – 描述一个 (x,y) 点
- 2. CGSize – 描述宽度和高度
- 3. CGRect – 是一个包含原点（一个 CGPoint）和大小（一个 CGSize）的矩形。

以下是来自 Apple 的 CGGeometry.h 头文件中的 typedef 定义：

```
/* Points. */
struct CGPoint {
   CGFloat x;
   CGFloat y;
};
typedef struct CGPoint CGPoint;

/* Sizes. */
struct CGSize {
   CGFloat width;
   CGFloat height;
};
typedef struct CGSize CGSize;

/* Rectangles. */
struct CGRect {
   CGPoint origin;
   CGSize size;
};
typedef struct CGRect CGRect;
```

typedef 提供了一种方便的方式来声明变量，而无需使用关键字 struct。CGPoint 只是基本浮点数据类型的 typedef。因此，如果你想声明一个 CGPoint 变量，并分别将其 x 成员设置为 100、y 成员设置为 200，可以编写以下代码序列：

```
CGPoint startPt;
startPt.x = 100;
startPt.y = 200;
```

请记住，startPt 是一个结构而不是对象。（一个很好的迹象通常是变量名前缺少星号。）Apple 还提供创建 CGPoint、CGSize 和 CGRect 结构的便捷函数。例如，

```
CGPoint startPt = CGPointMake (100.0, 200.0);
```

还有 CGSizeMake 和 CGRectMake 函数，它们的名称暗示了其功能。

假设你想定义一个新矩形并将其大小设置为 200 x 100。你可以这样指定其大小：

```
CGSize rectSize;
rectSize.width = 200;
rectSize.height = 100;
```

或者你可以像这样使用 CGSizeMake 函数：

```
CGSize rectSize = CGSizeMake (200.0, 100.0);
```

现在让我们继续使用指定的大小和原点创建一个矩形：

```
CGRect theFrame;
theFrame.origin = startPt;
theFrame.size = rectSize;
```

（这里我们不会展示 CGRectMake 函数的用法。）假设后来你想获取矩形的宽度（也许它变了？）。你可以通过编写这个表达式来实现：

```
theFrame.size.width
```

要将其宽度更改为 175，可以编写：

```
theFrame.size.width = 175;
```

最后，要将矩形的原点设置为 (0,0)，这些语句就能搞定：

```
theFrame.origin.x = 0.0;
theFrame.origin.y = 0.0;
```

这些只是使用这些结构的一些示例。如前所述，你可能会在应用程序中经常使用它们。

## 关于结构的更多细节

我们应该提到，在定义结构时你有一些灵活性。首先，你可以在定义结构的同时声明一个特定结构类型的变量。你只需在结构定义的终止分号之前包含变量名即可。例如，以下语句定义了结构 date，并声明变量 todaysDate 和 purchaseDate 为该类型：

```
struct date
{
    int month;
    int day;
    int year;
} todaysDate, purchaseDate;
```

你也可以以通常的方式为变量赋予初始值。因此，以下定义了结构 date 和变量 todaysDate，并带有指示的初始值：

```
struct date
{
    int month;
    int day;
    int year;
} todaysDate = { 9, 25, 2011 };
```

如果在定义结构时定义了特定结构类型的所有变量，可以省略结构名。因此，以下语句定义了一个名为 dates、包含 100 个元素的数组：

```
struct
{
    int month;
    int day;
    int year;
} dates[100];
```

每个元素是一个包含三个整数成员的结构：month、day 和 year。因为你没有为结构提供名称，因此后续声明相同类型变量的唯一方法是显式再次定义结构。

## 位字段

Objective-C 中有两种方法可以将信息打包在一起。一种方法是简单地将数据表示为一个整数，然后使用第 4 章“数据类型和表达式”中描述的位运算符访问整数所需的位。

另一种方法是使用 Objective-C 中称为位字段的构造来定义打包信息的结构。此方法在结构定义中使用特殊语法，使你能够定义一个位字段并为该字段指定名称。





要定义位字段赋值，你可以定义一个名为 packedStruct 的结构体，例如如下所示：

```
struct packedStruct
{
    unsigned int f1:1;
    unsigned int f2:1;
    unsigned int f3:1;
    unsigned int type:4;
    unsigned int myIndex:9;
};
```

结构体 packedStruct 被定义为包含五个成员。第一个成员名为 f1，是一个 unsigned int。紧跟在成员名称后面的 1 指定该成员将存储在 1 位中。标志 f2 和 f3 同样被定义为单个位长度。成员 type 被定义为占用 4 位，而成员 index 被定义为 9 位长。

编译器会自动将前面的位字段定义打包在一起。这种方法的好处在于，定义为 packedStruct 类型的变量的字段现在可以以与普通结构体成员相同的便捷方式引用。因此，如果你按如下方式声明了一个名为 packedData 的变量

```
struct packedStruct packedData;
```

你可以使用这个简单的语句轻松将 packedData 的 type 字段设置为 7：

```
packedData.type = 7;
```

你也可以使用类似的语句将此字段设置为 n 的值：

```
packedData.type = n;
```

在这种情况下，你无需担心 n 的值是否太大而无法放入 type 字段；只有 n 的低 4 位会被赋值给 packedData.type。

```
n = packedData.type;
```

从位字段提取值也会自动处理，因此该语句从 packedData 提取 type 字段（根据需要自动将其移至低位），并将其赋值给 n。

你可以在普通表达式中使用位字段，并自动将其转换为整数。因此，该语句

```
i = packedData.index + 5 + 1;
```

是完全有效的，以下语句也是：

```
if ( packedData.f2 )
...
```

这用于测试标志 f2 是开启还是关闭。关于位字段值得注意的一点是，没有保证说明字段在内部是从左到右还是从右到左分配的。因此，如果位字段从右到左分配，f1 将位于低位位置，f2 位于 f1 紧邻左侧的位位置，依此类推。除非你处理的是由不同程序或不同机器创建的数据，否则这不应成为问题。

你也可以在包含位字段的结构体中包含普通数据类型。因此，如果你想定义一个包含一个 int、一个 char 和两个 1 位标志的结构体，以下定义是有效的：

```
struct table_entry
{
    int     count;
    char    c;
    unsigned int f1:1;
    unsigned int f2:1;
};
```

位字段按其在结构体定义中出现的顺序打包到单元中，其中单元的大小由实现定义，且很可能是一个字。Objective-C 编译器不会重新排列位字段定义以尝试优化存储空间。

可以指定一个没有名称的位字段，以跳过字内的某些位。

以下定义定义了一个名为 x_entry 的结构体，它包含一个名为 type 的 4 位字段和一个名为 count 的 9 位字段：

```
struct x_entry
{
    unsigned int type:4;
    unsigned int :3;
    unsigned int count:9;
};
```

未命名字段指定 type 与 count 字段之间隔开 3 位。

关于字段说明的最后一点涉及长度为 0 的未命名字段的特殊情况。你可以使用此方法强制结构体中下一个字段在单元边界的起始处对齐。

## 不要忘记面向对象编程！

现在你知道如何定义一个结构体来存储日期，并且已经编写了各种例程来操作该日期结构体。但是面向对象编程呢？你难道不应该创建一个名为 Date 的类，然后开发用于处理日期对象的方法吗？那难道不是更好的方法吗？好吧，是的，希望在我们讨论在程序中存储日期时，这个想法已经进入了你的脑海。

当然，如果你在程序中需要处理大量日期，定义类和方法来处理日期是一种更好的方法。事实上，Foundation 框架有几个类，名为 NSDate 和 NSCalendarDate，专为此目的而定义。我们将实现一个 Date 类来作为对象而非结构体处理日期，留作你的练习。

## 指针

指针使你能够有效地表示复杂的数据结构，更改作为参数传递给函数和方法的值，并更简洁高效地处理数组。在本章末尾，我们还会让你了解它们对 Objective-C 语言中对象实现的重要性。

我们在第 8 章，“继承”中介绍了指针的概念，当时我们讨论了 Point 和 rectangle 类，并指出你可以对同一个对象有多个引用。

要理解指针的工作方式，你首先必须理解间接的概念。我们在日常生活中就能见到这个概念。例如，假设我需要为打印机购买一个新的墨粉盒。在我工作的公司，采购部门负责所有采购。因此，我会给采购部门的 Jim 打电话，请他为我订购新的墨粉盒。Jim 随后会给当地的供应商店打电话订购墨粉盒。为了获得我的新墨粉盒，我会采取间接方式，因为我不会直接从供应商店订购墨粉盒。

同样的间接概念也适用于 Objective-C 中指针的工作方式。指针提供了一种间接访问特定数据项值的方法。同样，就像有理由通过采购部门订购新墨粉盒（例如，我不需要知道墨粉盒是从哪家特定商店订购的），在 Objective-C 中有时使用指针也是有充分理由的。

话不多说；是时候看看指针实际如何工作了。假设你已按如下方式定义了一个名为 count 的变量：

```
int count = 10;
```

你可以定义另一个名为 intPtr 的变量，使用以下声明来间接访问 count 的值：

```
int *intPtr;
```

星号向 Objective-C 系统定义，变量 intPtr 是指向 int 类型的指针。这意味着程序将使用 intPtr 间接访问一个或多个整数变量的值。

你已经看到我们在以前程序的 scanf 调用中如何使用 & 运算符。这个一元运算符，称为地址运算符，在 Objective-C 中创建指向变量的指针。因此，如果 x 是特定类型的变量，表达式 &x 就是指向该变量的指针。如果你愿意，可以将表达式 &x 赋值给任何已声明为与 x 相同类型的指针的指针变量。

因此，在给定 count 和 intPtr 的定义下，你可以编写如下语句

```
intPtr = &count;
```

以在 intPtr 和 count 之间建立间接引用。地址运算符将变量 count 的指针（而不是 count 的值）赋给变量 intPtr。

图 13.1 说明了 intPtr 和 count 之间建立的链接。有向线说明了 intPtr 不直接包含 count 的值，而是包含指向变量 count 的指针这一概念。

![](img/5fde706c2403471710635b881cbb8ab4_293_0.png)

### 图 13.1 指向整数的指针

要通过指针变量 intPtr 引用 count 的内容，你使用间接运算符，即星号 (*)。如果 x 被定义为 int 类型，语句

```
x = *intPtr;
```

将通过 intPtr 间接引用的值赋给变量 x。由于 intPtr 之前已被设置为指向 count，该语句的效果是将变量 count 中包含的值（即 10）赋给变量 x。程序 13.11 包含了前面的语句，并说明了两个基本的指针运算符：地址运算符 (&) 和间接运算符 (*)。

### 程序 13.11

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

### 程序 13.11 输出

```
count = 10, x = 10
```

变量 count 和 x 按通常方式声明为整数变量。在下一行，变量 intPtr 被声明为“指向 int 类型的指针”。请注意，这两行声明可以合并为一行：

```
int count = 10, x, *intPtr;
```





接下来，对变量 count 应用地址运算符，其效果是创建指向该变量的指针，程序随后将该指针赋给变量 intPtr。

程序中下一条语句的执行过程如下：

```
x = *intPtr;
```

执行过程如下：间接运算符告诉 Objective-C 系统将变量 intPtr 视为包含指向另一个数据项的指针。随后使用该指针访问所需的数据项，其类型由指针变量的声明指定。因为你在声明变量时告诉了编译器 intPtr 指向整数，所以编译器知道表达式 *intPtr 引用的值是整数。另外，因为你在前一条程序语句中将 intPtr 设置为指向整数变量 count，因此该表达式间接访问 count 的值。

程序 13.12 说明了指针变量的一些有趣特性。该程序使用了指向字符的指针。

### 程序 13.12

```objectivec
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

### 程序 13.12 输出

```
Q Q
/ /
( (
```

字符变量 c 已定义并初始化为字符 'Q'。在程序的下一行中，变量 charPtr 被定义为类型 "指向 char 的指针"，这意味着存储在该变量中的任何值都应被视为对字符的间接引用（指针）。请注意，你可以以常规方式为此变量赋初值。你在程序中赋给 charPtr 的值是指向变量 c 的指针，该指针通过对变量 c 应用地址运算符获得。（请注意，如果 c 在此语句之后定义，此初始化会生成编译器错误，因为变量必须始终在其值在表达式中被引用之前声明。）

变量 charPtr 的声明及其初始值的赋值也可以等价地表达为两条独立的语句，如下所示

```c
char *charPtr;
charPtr = &c;
```

（而不是通过以下语句

```c
char *charPtr;
*charPtr = &c;
```

正如单行声明可能暗示的那样）。

请记住，在 Objective-C 中，指针的值在被设置为指向某物之前是没有意义的。

第一个 NSLog 调用仅显示变量 c 的内容以及 charPtr 引用的变量的内容。因为你将 charPtr 设置为指向变量 c，所以显示的值是 c 的内容，这由程序输出的第一行验证。

在程序的下一行中，字符 '/' 被赋给字符变量 c。因为 charPtr 仍然指向变量 c，因此在随后的 NSLog 调用中显示 *charPtr 的值会在终端上正确显示 c 的这个新值。这是一个重要概念。除非 charPtr 的值发生变化，否则表达式 *charPtr 始终访问 c 的值。因此，随着 c 的值变化，*charPtr 的值也随之变化。

前面的讨论可以帮助你理解程序中接下来出现的程序语句的工作原理。我们提到，除非 charPtr 被更改，否则表达式 *charPtr 将始终引用 c 的值。因此，在表达式中

```c
*charPtr = '(';
```

左括号字符正在被赋给 c。更正式地说，字符 '(' 被赋给 charPtr 指向的变量。你知道这个变量是 c，因为你在程序开始时将指向 c 的指针放在了 charPtr 中。

前面的概念是你理解指针操作的关键。如果此时它们仍然有点不清楚，请回顾它们。

## 指针和结构

你已经了解如何定义指向基本数据类型（如 int 或 char）的指针。但你也可以定义指向结构的指针。本章前面，你定义了日期结构，如下所示：

```c
struct date
{
    int month;
    int day;
    int year;
};
```

正如你定义类型为 struct date 的变量，例如 struct date todaysDate；

你可以定义一个变量作为指向 struct date 变量的指针：struct date *datePtr；

然后你可以按预期方式使用刚刚定义的变量 datePtr。例如，你可以使用以下赋值语句将其设置为指向 todaysDate：datePtr = &todaysDate；

进行此类赋值后，你可以通过以下方式间接访问 datePtr 指向的日期结构的任何成员：(*datePtr).day = 21；

该语句将 datePtr 指向的日期结构的 day 设置为 21。需要括号，因为结构成员运算符 . 的优先级高于间接运算符 *。

要测试 datePtr 指向的日期结构中存储的 month 的值，你可以使用类似以下的语句：if ( (*datePtr).month == 12 ) ...

指向结构的指针使用非常频繁，以至于语言有一个特殊的运算符。结构指针运算符 ->（即连字符后跟大于号）允许原本应写为 (*x).y 的表达式更清晰地表示为 x->y

因此你可以方便地将前面的 if 语句写成如下形式：if ( datePtr->month == 12 ) ...

我们使用结构指针的概念重写了程序 13.10（即第一个说明结构的程序）。程序 13.13 展示了该程序。

### 程序 13.13

```objectivec
// Program to illustrate structure pointers
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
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
datePtr->year = 2011;

NSLog(@"Today's date is %i/%i.%i.",
      datePtr->month, datePtr->day, datePtr->year % 100);

[pool drain];
return 0;
}
```

### 程序 13.13 输出

今天的日期是 9/25/11。

## 指针、方法和函数

你可以以常规方式将指针作为参数传递给方法或函数，并且可以让函数或方法将指针作为其结果返回。仔细想想，你的 `alloc` 和 `init` 方法一直在做这件事——返回指针。我们将在本章末尾更详细地介绍这一点。

### 程序 13.14

```objectivec
// Pointers as arguments to functions
#import <Foundation/Foundation.h>

void exchange (int *pint1, int *pint2)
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

### 程序 13.14 输出

| 程序 13.14 输出 |
| :--- |
| i1 = -5, i2 = 66 |
| i1 = 66, i2 = -5 |
| i1 = -5, i2 = 66 |

exchange 函数的目的是交换其两个参数所指向的两个整数值。局部整数变量 temp 用于在交换过程中保存其中一个整数值。其值设置为等于 pint1 指向的整数。然后将 pint2 指向的整数复制到 pint1 指向的整数中，并将 temp 的值存储在 pint2 指向的整数中，从而完成交换。

main 例程定义了值分别为 -5 和 66 的整数 i1 和 i2。然后定义两个整数指针 p1 和 p2，并分别将其设置为指向 i1 和 i2。接下来，程序显示 i1 和 i2 的值并调用 exchange 函数，将两个指针（p1 和 p2）作为参数传递。exchange 函数交换 p1 指向的整数所包含的值与 p2 指向的整数所包含的值。因为 p1 指向 i1，p2 指向 i2，所以该函数交换了 i1 和 i2 的值。第二个 NSLog 调用的输出验证了交换工作正常。

第二次调用 exchange 稍微有趣一些。这次，传递给函数的参数是通过对这两个变量应用地址运算符即时生成的指向 i1 和 i2 的指针。因为表达式 &i1 生成指向整数变量 i1 的指针，这与你的函数对第一个参数所期望的类型（指向整数的指针）一致。第二个参数也是如此。正如你从程序输出中所见，exchange 函数完成了它的工作，并将 i1 和 i2 的值切换回了它们的原始值。

详细研究程序 13.14。它通过一个小示例说明了在处理 Objective-C 中的指针时的关键概念。

## 指针和数组

如果你有一个名为 values 的 100 个整数的数组，你可以定义一个名为 valuesPtr 的指针，并使用以下语句访问该数组中包含的整数：

```c
int *valuesPtr;
```





当你定义一个将用于指向数组元素的指针时，你不会将指针指定为类型“指向数组的指针”；相反，你将指针指定为指向数组中包含的元素类型。

如果你有一个名为 fractions 的 Fraction 对象数组，你可以用以下语句同样定义一个指针，用于指向 fractions 中的元素：

```
Fraction **fractsPtr;
```

请注意，这是用于定义 Fraction 对象的相同声明。

要将 valuesPtr 设置为指向 values 数组的第一个元素，只需编写以下内容：

```
valuesPtr = values;
```

在这种情况下不使用取地址运算符，因为 Objective-C 编译器将没有下标的数组名视为指向数组第一个元素的指针。因此，仅指定没有下标的 values 就会产生指向 values 第一个元素的指针。

产生指向 values 开头的指针的等效方法是将取地址运算符应用于数组的第一个元素。因此，语句

```
valuesPtr = &values[0];
```

的作用相同，即将指向 values 第一个元素的指针放入指针变量 valuesPtr 中。

要显示 fractsPtr 指向的数组 fractions 中的 Fraction 对象，你会编写以下语句：

```
(*fractsPtr print);
```

使用指针访问数组的真正威力在你想要遍历数组元素时才会体现出来。如果 valuesPtr 按前面所述定义，并且指向 values 的第一个元素，你可以使用表达式

```
*valuesPtr
```

来访问 values 数组的第一个整数——即 values[0]。要通过 valuesPtr 变量引用 values[3]，你可以给 valuesPtr 加 3，然后应用间接运算符：

```
*(valuesPtr + 3)
```

一般来说，你可以使用表达式

```
*(valuesPtr + i)
```

来访问 values[i] 中包含的值。

因此，要将 values[10] 设置为 27，你会编写以下表达式：

```
values[10] = 27;
```

或者，使用 valuesPtr，你会编写以下内容：

```
*(valuesPtr + 10) = 27;
```

要将 valuesPtr 设置为指向 values 数组的第二个元素，你将取地址运算符应用于 values[1] 并将结果赋给 valuesPtr：
`valuesPtr = &values[1];`

如果 valuesPtr 指向 values[0]，你可以通过给 valuesPtr 的值加 1 来使其指向 values[1]：
`valuesPtr += 1;`

这是 Objective-C 中完全有效的表达式，可用于任何数据类型的指针。

一般来说，如果 a 是类型 x 元素的数组，px 是类型“指向 x 的指针”，且 i 和 n 是整数常量或变量，则语句
`px = a;`

将 px 设置为指向 a 的第一个元素，表达式
`*(px + i)`

随后引用 a[i] 中包含的值。此外，语句
`px += n;`

将 px 设置为指向数组中再往后 n 个元素的位置，无论数组包含什么类型的元素。

假设 fractionsPtr 指向存储在分数数组中的一个分数。再假设你想将其与数组下一个元素中包含的分数相加，并将结果赋给分数对象 result。你可以通过编写以下内容来实现：
`result = [*fractionsPtr add: *(fractionsPtr + 1)];`

递增和递减运算符（++ 和 --）在处理指针时特别方便。将递增运算符应用于指针的效果等同于给指针加 1，而将递减运算符应用于指针的效果等同于从指针减 1（这里的“1”表示一个单位，即指针声明所指向的数据项的大小）。因此，如果 textPtr 被定义为 char 指针，并指向名为 text 的字符数组的开头，则语句
`++textPtr;`

将使 textPtr 指向 text 中的下一个字符，即 text[1]。同样，语句
`--textPtr;`

将使 textPtr 指向 text 中的前一个字符（当然，假设在该语句执行之前 textPtr 并未指向 text 的开头）。

在 Objective-C 中比较两个指针变量是完全有效的。在比较同一数组中的两个指针时，这特别有用。例如，你可以测试指针 valuesPtr，看它是否指向包含 100 个元素的数组末尾之后，方法是将其与指向数组最后一个元素的指针进行比较。因此，表达式
`valuesPtr > &values[99]`

如果 valuesPtr 指向 values 数组最后一个元素之后，则为 TRUE（非零），否则为 FALSE（零）。根据我们之前的讨论，你可以用其等效表达式替换前面的表达式：

```
valuesPtr > values + 99
```

之所以可能，是因为没有下标的 values 是指向 values 数组开头的指针。（请记住，这与编写 &values[0] 相同。）

程序 13.15 说明了指向数组的指针。arraySum 函数计算整数数组中元素的总和。

### Program 13.15

```
// Function to sum the elements of an integer array
#import <Foundation/Foundation.h>
int arraySum (int array[], int n)
{
    int sum = 0, *ptr;
    int *arrayEnd = array + n;
    for ( ptr = array; ptr < arrayEnd; ++ptr )
        sum += *ptr;
    return (sum);
}
int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int values[10] = { 3, 7, -9, 3, 6, -1, 7, 9, 1, -5 };
    NSLog (@"The sum is %i", arraySum (values, 10));
    [pool drain];
    return 0;
}
```

### Program 13.15 Output

```
The sum is 21
```

在 arraySum 函数内部，定义了整数指针 arrayEnd，并将其设置为指向数组最后一个元素之后的位置。然后设置一个 for 循环来遍历数组的元素；进入循环时，*ptr 的值被设置为数组的开头。每次循环时，ptr 指向的数组元素会被加到 sum 中。for 循环随后递增 ptr 的值，使其指向数组中的下一个元素。当 ptr 指向数组末尾之后时，for 循环退出，并将 sum 的值返回给调用者。

## 它是数组还是指针？

要将数组传递给函数，只需指定数组名，就像你之前调用 arraySum 函数时所做的那样。但我们在本节中也提到，要产生指向数组的指针，只需指定数组名。这意味着在调用 arraySum 函数时，指向数组 values 的指针被传递给了函数。情况正是如此，这也解释了为什么你可以从函数内部更改数组的元素。

但是，如果将指向数组的指针传递给函数，为什么函数内部的形参没有被声明为指针？换句话说，在 arraySum 函数中 array 的声明中，为什么不使用这个声明？
`int *array;`

难道函数内部对数组的所有引用都应该使用指针变量吗？

要回答这些问题，我们必须首先重申我们之前关于指针和数组的说法。我们提到，如果 valuesPtr 指向与名为 values 的数组中包含的元素相同类型的元素，则表达式 *(valuesPtr + i) 等效于表达式 values[i]，前提是 valuesPtr 已被设置为指向 values 的开头。由此可知，你也可以使用表达式 *(values + i) 来引用数组 values 的第 i 个元素——一般来说，如果 x 是任何类型的数组，表达式 x[i] 在 Objective-C 中始终可以等效地表示为 *(x + i)。

如你所见，指针和数组在 Objective-C 中关系密切，这就是为什么你可以在 arraySum 函数内部将 array 声明为“int 数组”类型，或声明为“指向 int 的指针”类型。在前面的程序中，任一声明都可以正常工作——试试看。

如果你将使用索引号来引用数组的元素，请将相应的形参声明为数组。这更准确地反映了函数对数组的使用。同样，如果你将参数用作指向数组的指针，请将其声明为指针类型。

## 指向字符串的指针

使用指向数组的指针最常见的应用之一是作为指向字符串的指针。这样做的原因是记号方便和效率高。为了展示使用指向字符串的指针有多容易，让我们编写一个名为 copyString 的函数，将一个字符串复制到另一个字符串中。如果你使用常规的数组索引方法来编写这个函数，可能会像下面这样编写代码：

```
void copyString (char to[], char from[])
{
    int i;

    for ( i = 0;  from[i] != '\0';  ++i )
        to[i] = from[i];

    to[i] = '\0';
}
```





for 循环在空字符被复制到 to 数组之前就退出了，这解释了函数中最后一条语句的必要性。

如果使用指针编写 copyString，就不再需要索引变量 i 了。

程序 13.16 提供了一个指针版本。

## 程序 13.16

```
#import <Foundation/Foundation.h>
void copyString (char *to, char *from)
{
    for ( ; *from != '\0'; ++from, ++to )
        *to = *from;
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

## 程序 13.16 输出

要复制的字符串。
这也是。

copyString 函数将两个形式参数 to 和 from 定义为字符指针，而不是字符数组，就像之前版本的 copyString 中所做的那样。这反映了函数将如何使用这两个变量。

随后进入一个 for 循环（没有初始条件），将 from 指向的字符串复制到 to 指向的字符串中。每次循环，from 和 to 指针各自加 1。这使得 from 指针指向源字符串中下一个要复制的字符，并使 to 指针指向目标字符串中下一个字符要存储的位置。

当 from 指针指向空字符时，for 循环退出。然后函数将空字符放在目标字符串的末尾。

在 main 例程中，copyString 函数被调用了两次——第一次是将 string1 的内容复制到 string2，第二次是将常量字符串“So is this.”的内容复制到 string2。

## 常量字符串和指针

之前程序中的调用

```
copyString (string2, "So is this.");
```

能够正常工作，这表明当常量字符串作为参数传递给函数时，该字符串实际上是作为指针传递的。这不仅在此例中成立，还可以概括为：在 Objective-C 中，只要使用常量字符串，就会产生一个指向该字符串的指针。

这一点现在听起来可能有点令人困惑，但如我们在第 4 章中简要提到过，这里提到的常量字符串称为 C 风格字符串。它们不是对象。如你所知，通过在字符串前加上 @ 符号来创建常量字符串对象，例如 @"This is okay."。不能互相替代。

因此，如果 textPtr 被声明为字符指针，如

```
char *textPtr;
```

那么语句

```
textPtr = "A character string.";
```

将指向常量字符串“A character string.”的指针赋值给 textPtr。请注意在此处区分字符指针和字符数组，因为之前所示的这种赋值在字符数组中是无效的。例如，如果 text 被定义为 char 数组，使用如下语句：

```
char text[80];
```

你就不能写这样的语句：

```
text = "This is not valid.";
```

Objective-C 允许你对字符数组进行这种类型赋值的唯一情况是在初始化时：

```
char text[80] = "This is okay.";
```

2. 注意程序中字符串“A string to be copied.”和“So is this.”的用法。它们不是字符串对象，而是 C 风格字符串，其区别在于字符串前没有 @ 字符。这两种类型不可互换。如果函数期望 char 数组作为参数，你可以传递 char 类型的数组或 C 风格字符串字面量，但不能传递字符串对象。

以这种方式初始化 text 数组，并不会将指向字符串“This is okay.”的指针存储在 text 中。相反，实际字符本身后面跟着一个终止空字符，存储在 text 数组的相应元素中。

```
char *text = "This is okay.";
```

你将把它赋值给指向字符串“This is okay.”的指针。

## 自增和自减运算符再探

到目前为止，每当你使用自增或自减运算符时，它都是表达式中唯一出现的运算符。当你写出表达式 ++x 时，你知道这会给变量 x 的值加 1。正如你刚才看到的，如果 x 是指向数组的指针，则会使 x 指向数组的下一个元素。

你可以在包含其他运算符的表达式中使用自增和自减运算符。在这种情况下，更精确地了解这些运算符的工作方式变得很重要。

每当你使用自增和自减运算符时，你总是将它们放在被递增或递减的变量之前。因此，要递增变量 i，你只需写出以下内容：

```
++i;
```

你也可以将自增运算符放在变量之后，如下所示：

```
i++;
```

这两个表达式都有效，并且都达到相同的结果——递增 i 的值。在第一种情况中，++ 放在操作数之前，递增操作更准确地标识为前自增。在第二种情况中，++ 放在操作数之后，该操作标识为后自增。

同样的讨论也适用于自减运算符。因此，语句

```
--i;
```

从技术上讲执行 i 的前自减，而语句

```
i--;
```

执行 i 的后自减。两者都有相同的净结果，即从 i 的值中减去 1。

当自增和自减运算符用于更复杂的表达式时，这些运算符的前自增/后自增性质之间的区别就体现出来了。

假设你有两个整数，分别称为 i 和 j。如果将 i 的值设置为 0，然后写出语句

```
j = ++i;
```

则赋给 j 的值是 1——而不是你可能预期的 0。对于前自增运算符，变量在其值用于表达式之前先递增。因此，在前面的表达式中，i 的值先从 0 递增到 1，然后其值被赋给 j，就好像写出了以下两条语句：

```
++i;
j = i;
```

如果在语句

```
j = i++;
```

中使用后自增运算符，i 会在其值被赋给 j 之后递增。因此，如果在执行前面的语句之前 i 为 0，则 0 会被赋给 j，然后 i 加 1，就好像使用了以下语句：

```
j = i;
++i;
```

另一个例子，如果 i 等于 1，语句

```
x = a[--i];
```

的效果是将 a[0] 的值赋给 x，因为变量 i 在其值用于索引 a 之前先递减。改用语句

```
x = a[i--];
```

则将 a[1] 的值赋给 x，因为 i 会在其值用于索引 a 之后递减。

作为前自增/后自增运算符区别的第三个例子，函数调用

```
NSLog (@"%i", ++i);
```

先递增 i，然后将其值发送到 NSLog 函数，而调用

```
NSLog (@"%i", i++);
```

则在将其值发送到函数后递增 i。因此，如果 i 等于 100，第一个 NSLog 调用会在终端显示 101，而第二个 NSLog 调用会显示 100。无论哪种情况，语句执行后 i 的值都将等于 101。

在介绍程序之前，作为本主题的最后一个例子，如果 textPtr 是字符指针，表达式

```
*(++textPtr)
```

先递增 textPtr，然后获取其指向的字符，而表达式

```
*(textPtr++)
```





获取 textPtr 指向的字符，然后再对其值进行递增。无论哪种情况，都不需要括号，因为 * 和 ++ 运算符的优先级相同，但结合方向是从右到左。

让我们回到程序 13.16 中的 copyString 函数，并重写它，将递增操作直接合并到赋值语句中。

因为在 for 循环内部的赋值语句执行后，to 和 from 指针都会递增，所以应将它们作为后置递增操作合并到赋值语句中。程序 13.16 修订后的 for 循环变为：

```
for ( ; *from != '\0'; )
    *to++ = *from++;
```

循环内部赋值语句的执行过程如下。首先检索 from 指向的字符，然后将 from 递增以指向源字符串中的下一个字符。被引用的字符将存储在 to 指向的位置；然后将 to 递增以指向目标字符串中的下一个位置。

之前的 for 语句似乎不太值得，因为它没有初始表达式和循环表达式。事实上，将逻辑表示为 while 循环会更合适。程序 13.17 就是这样做的，它展示了 copyString 函数的新版本。while 循环利用了空字符等于值 0 这一事实，这与经验丰富的 Objective-C 程序员的常见做法一致。

## Program 13.17

```
// Function to copy one string to another
// pointer version 2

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
    NSLog (@"%s", string2);

    copyString (string2, "So is this.");
    NSLog (@"%s", string2);

    [pool drain];
    return 0;
}
```

## Program 13.17 Output

```
A string to be copied.
So is this.
```

## 指针上的操作

如本章所示，您可以从指针中加上或减去整数值。此外，您可以比较两个指针，以查看它们是否相等，或者一个指针是否小于或大于另一个指针。指针上允许的唯一其他操作是减去同一类型的两个指针。在 Objective-C 中，减去两个指针的结果是这两个指针之间包含的元素数量。因此，如果 a 指向任意类型元素的数组，而 b 指向同一数组中更靠后的另一个元素，则表达式 b - a 表示这两个指针之间的元素数量。例如，如果 p 指向数组 x 中的某个元素，则语句

```
n = p - x;
```

将变量 n（此处假设为整数变量）赋值为 p 指向的 x 内部元素的索引号。因此，如果 p 通过诸如

```
p = &x[99];
```

这样的语句被设置为指向 x 中的第 100 个元素，那么在执行上述减法后，n 的值将是 99。

## 函数指针

一种稍微高级一些的概念，但为完整起见在此介绍，即函数指针的概念。使用函数指针时，Objective-C 编译器不仅需要知道指针变量指向一个函数，还需要知道该函数返回的值类型，以及其参数的数量和类型。要声明一个名为 fnPtr 的变量，其类型为“指向返回 int 且不接受参数的函数的指针”，您应编写如下声明：

```
int (*fnPtr) (void);
```

*fnPtr 周围的括号是必需的；否则，Objective-C 编译器会将上述语句视为名为 fnPtr 的函数的声明，该函数返回指向 int 的指针（因为函数调用运算符 () 的优先级高于指针间接运算符 *）。

要将函数指针设置为指向特定函数，只需将函数名赋值给它即可。因此，如果 lookup 是一个返回 int 且不接受参数的函数，则语句

```
fnPtr = lookup;
```

会将指向该函数的指针存储在函数指针变量 fnPtr 中。不带后续括号地编写函数名，其处理方式类似于不带下标地编写数组名。Objective-C 编译器会自动生成指向指定函数的指针。函数名前允许加上取地址符，但不是必须的。

如果 lookup 函数在程序中未先前定义，则必须在进行上述赋值之前声明该函数。在将指向该函数的指针赋值给变量 fnPtr 之前，需要诸如 int lookup (void); 这样的语句。

您可以通过对指针应用函数调用运算符，并在括号内列出函数的任何参数，来间接调用通过指针变量引用的函数。例如，entry = fnPtr (); 调用 fnPtr 指向的函数，并将返回值存储在变量 entry 中。函数指针的一个常见应用是将它们作为参数传递给其他函数。标准库在函数 qsort 中使用了这种方法，该函数对数据元素数组执行快速排序。

该函数的一个参数是指向函数的指针，每当 qsort 需要比较正在排序的数组中的两个元素时就会调用该函数。这样一来，qsort 可用于排序任何类型的数组，因为数组中任意两个元素的实际比较是由用户提供的函数完成的，而不是由 qsort 函数本身完成的。

在 Foundation 框架中，有些方法将函数指针作为参数。例如，sortUsingFunction:context: 方法定义在 NSMutableArray 类中，每当待排序数组中的两个元素需要比较时，就会调用指定的函数。

函数指针的另一个常见应用是创建分派表。您无法将函数本身存储在数组的元素中。但是，您可以将函数指针存储在数组中。基于此，您可以创建包含待调用函数指针的表。例如，您可以创建一个表来处理用户输入的不同命令。表中的每个条目都可以包含命令名称以及用于处理该特定命令的待调用函数的指针。现在，每当用户输入命令时，您都可以在表中查找该命令并调用相应的函数来处理它。

## 指针和内存地址

在结束对 Objective-C 中指针的讨论之前，我们应该说明其实现细节。计算机内存可以被概念化为一系列存储单元的集合。计算机内存中的每个单元都有一个关联的编号，称为地址。通常，计算机内存的第一个地址编号为 0。在大多数计算机系统中，一个单元为 1 字节。

计算机使用内存来存储计算机程序的指令以及与程序关联的变量的值。因此，如果您声明一个名为 count 的 int 类型变量，系统会在程序执行期间分配内存位置来保存 count 的值。例如，该位置可能位于计算机内存中的地址 1000F₁₆。

幸运的是，您无需关心分配给变量的特定内存地址——系统会自动处理它们。但是，了解每个变量都关联一个唯一的内存地址，将有助于您理解指针运算符的工作方式。

每当在 Objective-C 中对变量应用取地址运算符时，生成的值就是该变量在计算机内存中的实际地址。（显然，取地址运算符的名称即源于此。）因此，语句

```
intPtr = &count;
```

将变量 count 在计算机内存中被分配的地址赋值给 intPtr。因此，如果 count 位于地址 1000F₁₆，则该语句会将值 0x1000F 赋给 intPtr。

对指针变量应用间接运算符，如表达式

```
*intPtr
```

的效果是将指针变量中包含的值视为内存地址。然后会获取该内存地址处存储的值，并根据指针变量声明的类型进行解释。因此，如果 intPtr 是指向 int 的指针类型，系统会将 *intPtr 所给出的内存地址中存储的值解释为整数。

## 联合体

Objective-C 编程语言中较为不寻常的构造之一是联合体。该构造主要用于更高级的编程应用，当您需要在同一存储区域中存储不同类型的数据时。例如，如果您想定义一个名为 x 的单个变量，用于存储单个字符、浮点数或整数，则首先应定义一个名为（也许）mixed 的联合体，如下所示：

```
union mixed
{
   char c;
   float f;
   int i;
};
```



联合体的声明与结构体的声明相同，只是在原本应使用关键字 struct 的地方使用了关键字 union。结构体与联合体之间的真正区别在于内存的分配方式。将变量声明为 union mixed 类型，如下所示：

```
union mixed x;
```

这并不定义 x 包含三个名为 c、f 和 i 的不同成员；相反，它定义 x 包含一个单一成员，该成员可以称为 c、f 或 i。这样，你可以使用变量 x 存储 char、float 或 int 中的某一种，但不能同时存储所有三种（甚至不能存储其中的两种）。你可以使用以下语句将字符存储在变量 x 中：

```
x.c = 'K';
```

要在 x 中存储浮点值，请使用 x.f 表示法：

```
x.f = 786.3869;
```

最后，要将整数 count 除以 2 的结果存储到 x 中，请使用此语句：

```
x.i = count / 2;
```

因为 x 的 float、char 和 int 成员共存于内存中的同一位置，所以一次只能在 x 中存储一个值。此外，你必须确保从联合体中检索的值与其在联合体中最后一次存储的方式一致。

定义联合体时，联合体的名称不是必需的，变量可以在定义联合体的同时声明。你还可以声明指向联合体的指针，其语法和操作规则与结构体相同。最后，你可以像这样初始化联合体变量：

```
union mixed x = { '#' };
```

这将 x 的第一个成员（即 c）设置为字符 #。特定成员也可以按名称初始化，如下所示：

```
union mixed x = { .f = 123.4 };
```

你可以将自动联合体变量初始化为同一类型的另一个联合体变量。

联合体使你能够定义数组，用于存储不同数据类型的元素。例如，以下语句设置了一个名为 table 的数组，包含 kTableEntries 个元素：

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
} table [kTableEntries];
```

数组的每个元素包含一个结构体，该结构体由名为 name 的字符指针、名为 type 的整数成员和名为 data 的联合体成员组成。数组的每个 data 成员可以包含 int、float 或 char。你可以使用整数成员 type 来跟踪成员 data 中存储的值的类型。例如，如果它包含 int，则可以将其赋值为 INTEGER（我们假设已适当定义）；如果包含 float，则赋值为 FLOATING；如果包含 char，则赋值为 CHARACTER。这些信息将使你知道如何引用特定数组元素的特定 data 成员。

要将字符 'f' 存储在 table[5] 中，并随后将 type 字段设置为指示该位置存储了字符，你将使用以下两条语句：

```
table[5].data.c = 'f';
table[5].type = CHARACTER;
```

在遍历 table 的元素时，你可以通过设置一组适当的测试语句来确定每个元素中存储的数据值的类型。例如，以下循环将在终端中显示 table 中的每个名称及其关联值：

```
enum symbol_type { INTEGER, FLOATING, CHARACTER };
...
```

```
for ( j = 0; j < kTableEntries; ++j )
{
    NSLog (@"%s", table[j].name);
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

前面说明的这种应用类型可能适用于存储符号表，该表可能包含每个符号的名称、类型及其值（以及可能有关符号的其他信息）。

## 它们不是对象！

现在你知道如何定义数组、结构体、字符串和联合体，以及如何在程序中操作它们。请记住一件基本的事情：它们不是对象。因此，你不能向它们发送消息。你也不能使用它们来充分利用 Foundation 框架提供的内存分配策略等优秀特性。这就是我鼓励你跳过本章并稍后再回来的原因之一。总的来说，你最好学习如何使用 Foundation 的类（这些类将数组和字符串定义为对象），而不是使用语言内置的类型。只有在真正需要时才使用本章中定义的类型——希望你不会需要！

## 其他语言特性

有些语言特性不太适合放在其他章节中，因此我们将它们包含在这里。

### 复合字面量

复合字面量是用括号括起来的类型名，后跟一个初始化列表。它创建一个指定类型的无名值，其作用域限于创建它的块，或者如果在任何块之外定义，则具有全局作用域。在后一种情况下，所有初始化器都必须是常量表达式。

考虑一个示例：

```
(struct date) {.month = 7, .day = 2, .year = 2011}
```

此表达式生成一个类型为 struct date 的结构体，具有指定的初始值。你可以将其赋值给另一个 struct date 结构体，如下所示：

```
theDate = (struct date) {.month = 7, .day = 2, .year = 2011};
```

或者你可以将其传递给期望 struct date 参数的函数或方法，如下所示：

```
setStartDate ((struct date) {.month = 7, .day = 2, .year = 2011});
```

此外，你可以定义结构体以外的类型。例如，如果 intPtr 是 int * 类型，则语句

```
intPtr = (int [100]) {[0] = 1, [50] = 50, [99] = 99 };
```

（可以出现在程序中的任何位置）将 intPtr 指向一个包含 100 个整数的数组，其中 3 个元素按指定方式初始化。
如果未指定数组的大小，则初始化列表决定其大小。

### goto 语句

执行 goto 语句会导致程序直接跳转到指定的位置。要识别程序中跳转的位置，需要一个标签。标签是一个按照变量名相同规则形成的名称；它必须紧跟一个冒号。标签放置在要跳转到的语句之前，并且必须出现在与 goto 相同的函数或方法中。

例如，语句

```
goto out_of_data;
```

会导致程序立即跳转到由标签 out_of_data 前置的语句。该标签可以位于函数或方法中的任何位置，在 goto 之前或之后，并可以如下所示使用：

```
out_of_data: NSLog (@"Unexpected end of data.");
...
```

懒惰的程序员经常滥用 goto 语句来跳转到程序的其他部分。goto 语句会中断程序的正常顺序流。因此，程序更难以跟踪。在程序中使用大量 goto 语句会使其无法解读。出于这个原因，goto 语句不被视为良好编程风格的一部分。

### 空语句

Objective-C 允许你在任何可以出现普通程序语句的地方放置一个单独的分号。这种语句（称为空语句）的效果是不执行任何操作。这可能看起来相当无用，但程序员经常在 while、for 和 do 语句中这样做。例如，以下语句的目的是将从标准输入（默认情况下是你的终端）读取的所有字符存储到 text 指向的字符数组中，直到遇到换行符。该语句使用库例程 getchar，该例程一次从标准输入读取并返回一个字符：

```
while ( *text++ = getchar () != '\n' ) ;
```

所有操作都在 while 语句的循环条件部分中执行。需要空语句是因为编译器将循环表达式后面的语句视为循环体。如果没有空语句，编译器将把程序中后面的任何语句视为程序循环的主体。





## 逗号运算符

可以说，在优先级图腾柱的最底端是逗号运算符。在第 5 章“程序循环”中，我们指出，在 for 语句中，可以通过用逗号分隔每个表达式，在任何字段中包含多个表达式。例如，以下 for 语句开头

```
for ( i = 0, j = 100; i != 10; ++i, j -= 10 ) ...
```

在循环开始前，它将 i 的值初始化为 0，j 的值初始化为 100；在循环体执行后，它将 i 的值加 1，并从 j 的值中减去 10。

因为 Objective-C 中的所有运算符都会产生一个值，所以逗号运算符的值是最右侧表达式的值。

## sizeof 运算符

虽然你绝不应该对程序中数据类型的大小做出假设，但有时你需要知道这些信息。这可能发生在使用诸如 malloc 之类的库例程进行动态内存分配时，或者在将数据写入或存档到文件时。Objective-C 提供了一个名为 sizeof 的运算符，你可以使用它来确定数据类型或对象的大小。sizeof 运算符以字节为单位返回指定项目的大小。sizeof 运算符的参数可以是变量、数组名、基本数据类型名、对象、派生数据类型名或表达式。例如，编写

```
sizeof (int);
```

将给出存储一个整数所需的字节数。在我的 MacBook Air 上，这将产生 4（即 32 位）的结果。如果 x 被声明为包含 100 个 int 的数组，则表达式

```
sizeof (x);
```

将给出存储 x 的 100 个整数所需的存储量。

鉴于 myFract 是一个包含两个 int 实例变量（分子和分母）的 Fraction 对象，表达式

```
sizeof (myFract)
```

在任何使用 4 字节表示指针的系统上，都将产生值 4。事实上，这是 sizeof 对任何对象产生的值，因为在这里你询问的是指向对象数据的指针的大小。要获取存储 Fraction 对象实例的实际数据结构的大小，你应该改为编写以下内容：

```
sizeof (*myFract)
```

在我的 MacBook Air 上，这将给我一个值 12。这分别为分子和分母各 4 字节，再加上本章末尾“事物的工作原理”部分中提到的继承的 isa 成员的另外 4 字节。

表达式
`sizeof (struct data_entry)`
的值为存储一个 `data_entry` 结构所需的存储量。如果 `data` 被定义为 `struct data_entry` 元素的数组，则表达式
`sizeof (data) / sizeof (struct data_entry)`
将给出 `data` 中包含的元素数量（data 必须是先前定义的数组，而非形式参数或外部引用的数组）。表达式
`sizeof (data) / sizeof (data[0])`
产生相同的结果。尽可能使用 `sizeof` 运算符，以避免在程序中计算并硬编码大小。

## 命令行参数

通常会开发出需要用户在终端输入少量信息的程序。这些信息可能包含一个数字，表示你想要计算的三角数，或者一个你想要在字典中查找的单词。

与其让程序向用户请求此类信息，不如在程序执行时向程序提供信息。命令行参数提供了此功能。

我们已经指出，函数 `main` 的唯一区别特征是它的名称是特殊的；它指定程序执行开始的位置。事实上，运行时系统在程序执行开始时实际上会调用函数 `main`，就像你从自己的程序中调用函数一样。当 `main` 完成执行时，控制权返回给运行时系统，它随后知道你的程序已完成。

当运行时系统调用 `main` 时，会向函数传递两个参数。第一个参数，按惯例称为 `argc`（即 **参数计数**），是一个整数值，指定在命令行上键入的参数数量。传递给 `main` 的第二个参数是一个字符指针数组，按惯例称为 `argv`（即 **参数向量**）。此外，该数组中包含 `argc + 1` 个字符指针。该数组的第一个条目要么是指向正在执行的程序名称的指针，要么是指向空字符串的指针（如果系统上不可用程序名称）。数组中的后续条目指向与启动程序执行的命令在同一行上指定的值。`argv` 数组中的最后一个指针，`argv[argc]`，被定义为 null。

要访问命令行参数，main 函数必须适当地声明为接受两个参数。我们在本书所有程序中使用的常规声明就足够了：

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
    int lookup (struct entry dictionary [], char search[]);
    if ( argc != 2 )
    {
        NSLog (@"No word typed on the command line.");
        return (1);
    }
    entryNumber = lookup (dictionary, argv[1], entries);
    if ( entryNumber == -1 )
    NSLog (@"%s", dictionary[entryNumber].definition);
    else
    NSLog (@"Sorry, %s is not in my dictionary.", argv[1]);
    return (0);
}
```

请记住，argv 的声明定义了一个包含“指向 char 的指针”类型元素的数组。作为命令行参数的实际用途，假设你开发了一个程序，用于在字典中查找单词并打印其含义。你可以使用命令行参数，以便在执行程序的同时指定要查找含义的单词，如以下命令所示：

lookup aerie

这消除了程序提示用户输入单词的需要，因为它是在命令行上键入的。

如果执行了上述命令，系统会自动将指向字符串 "aerie" 的指针传递给 main 函数中的 argv[1]。请记住，argv[0] 将包含指向程序名称的指针，在此例中，它将是 "lookup"。

main 例程会测试以确保在执行程序时，在程序名称后输入了一个单词。如果没有，或者输入了多个单词，则 argc 的值不等于 2。在这种情况下，程序将错误消息写入标准错误并终止，返回退出状态 1。

如果 argc 等于 2，则会调用 lookup 函数，在字典中查找 argv[1] 指向的单词。如果找到单词，将显示其定义。

请记住，命令行参数始终作为字符串存储。因此，使用命令行参数 2 和 16 执行程序 power，如下所示：

power 2 16

将指向字符串 "2" 的指针存储在 argv[1] 中，将指向字符串 "16" 的指针存储在 argv[2] 中。如果程序要将参数解释为数字（正如我们怀疑 power 程序的情况那样），程序本身必须将它们转换。程序库中提供了几个例程来执行此类转换：scanf、atof、atoi、strtod 和 strtol。在第二部分，你将学习如何使用名为 NSProcessInfo 的类，以字符串对象而不是 C 字符串的形式访问命令行参数。

## 事物的工作原理

如果我们在结束本章之前不先将一些事情联系起来，那将是有失职责的。因为 Objective-C 语言底层是 C 语言，所以提及两者之间的一些联系是值得的。你可以忽略这些实现细节，或者使用它们来更好地理解事物的工作原理，就像了解指针作为内存地址可以帮助你更好地理解指针一样。这里我们不会过于详细；我们只是陈述关于 Objective-C 和 C 之间关系的四个事实。

### 事实 #1：实例变量存储在结构中

当你定义一个新类及其实例变量时，这些实例变量实际上存储在一个结构中。这就是你可以操作对象的方式；它们实际上是结构，其成员是你的实例变量。因此，继承的实例变量加上你在类中添加的变量组成一个单一结构。当你使用 alloc 分配一个新对象时，会预留足够的空间来容纳其中一个结构。





结构的一个继承成员（它来自根对象）是一个名为 isa 的受保护成员，用于标识对象所属的类。因为它是结构的一部分（因此也是对象的一部分），所以它会随对象一起传递。这样一来，运行时系统可以通过查看其 isa 成员，始终识别对象的类（即使你将其赋值给通用 id 对象变量）。

你可以通过将对象结构的成员设为 @public（参见第 10 章的讨论）来直接访问对象结构的成员。例如，如果你对 Fraction 类的 numerator 和 denominator 成员这样做，就可以在程序中编写如下表达式：

```
myFract->numerator
```

以直接访问 Fraction 对象 myFract 的 numerator 成员。但我们强烈建议不要这样做。如第 10 章所述，这违背了数据封装的原则。

## 事实 #2：对象变量实际上是一个指针

当你定义一个像 Fraction 这样的对象变量时，如

```
Fraction myFract;
```

你实际上是在定义一个名为 myFract 的指针变量。该变量被定义为指向类型为 Fraction 的内容，即你的类名。当你为 Fraction 分配一个新实例时，如

```
myFract = [Fraction alloc];
```

你正在内存中分配空间来存储一个新的 Fraction 对象（即结构体的空间），然后将返回的指向该结构体的指针存储在指针变量 myFract 中。

当你将一个对象变量赋值给另一个对象变量时，如

```
myFract2 = myFract1;
```

你只是在复制指针。两个变量最终都指向内存中某处存储的同一个结构体。因此，对 myFract2 引用（即指向）的成员进行更改，也会更改 myFract1 引用的同一个实例变量（即该结构体成员）。

## 事实 #3：方法就是函数，消息表达式就是函数调用

方法实际上就是函数。当你调用一个方法时，你会调用与接收者类关联的函数。传递给函数的参数是接收者（self）和方法的参数。因此，无论你讨论的是函数还是方法，关于向函数传递参数、返回值以及自动变量和静态变量的所有规则都是相同的。Objective-C 编译器使用类名和方法名的组合为每个函数创建一个唯一名称。

## 事实 #4：id 类型是一种通用指针类型

因为对象是通过指针（即内存地址）来引用的，所以你可以在 id 变量之间自由地赋值对象。因此，返回 id 类型的方法实际上只是返回指向内存中某个对象的指针。然后你可以将该值赋给任何对象变量。因为对象在传递时会携带其 isa 成员变量，所以即使将其存储在类型为 id 的通用对象变量中，其类也始终可以被识别。

## 练习

- 1. 编写一个函数，计算包含 10 个浮点值的数组的平均值并返回结果。

- 2. 你的 Fraction 类中的 reduce 方法会查找分子和分母的最大公约数来约分。修改该方法，使其改用程序 13.5 中的 gcd 函数。你认为应该将函数定义放在哪里？将函数设为 static 有什么好处吗？你认为哪种方法更好：使用 gcd 函数，还是像之前那样将代码直接合并到方法中？为什么？

- 3. 一种名为埃拉托斯特尼筛法（Sieve of Eratosthenes）的算法可以生成素数。该算法如下所示。编写一个程序来实现该算法。让程序找出 n = 150 以下的所有素数。与文中用于计算素数的算法相比，你对该算法有什么评价？
  - Step 1: 定义一个整数数组 p。将所有元素 p_i 设为 0，2 <= i <= n。
  - Step 2: 将 i 设为 2。
  - Step 3: 如果 i > n，算法终止。
  - Step 4: 如果 p_i 为 0，则 i 是素数。
  - Step 5: 对于所有正整数 j，使得 i × j <= n，将 p_{i × j} 设为 1。
  - Step 6: 将 i 加 1 并转到步骤 3。

- 4. 编写一个函数，将传递给它的数组中的所有 Fraction 相加，并将结果作为 Fraction 返回。

- 5. 为名为 Date 的 struct date 编写一个 typedef 定义，以便你可以在程序中进行诸如 Date todayDate; 的声明。

- 6. 如文中所述，定义一个 `Date` 类而不是 `date` 结构体更符合面向对象编程的概念。定义这样一个类，并提供适当的 setter 和 getter 方法。还要添加一个名为 `dateUpdate` 的方法，用于返回其参数的下一天。

你认为将日期定义为类而不是结构体有什么优点吗？你认为有什么缺点吗？

- 7. 给定以下定义

```
char *message1 = "Programming in Objective-C is fun";
char message2[] = "You said it";
int x = 100;
```

判断以下各组中每个 NSLog 调用是否有效，并产生与该组中其他调用相同的输出。

```
/*** set 1 ***/
NSLog(@"Programming in Objective-C is fun");
NSLog(@"%s", "Programming in Objective-C is fun");
NSLog(@"%s", message1);
NSLog(@"%s", message);
```

```
/*** set 2 ***/
NSLog(@"You said it");
NSLog(@"%s", message2);
NSLog(@"%s", &message2[0]);
```

```
/*** set 3 ***/
NSLog(@"%s", it);
NSLog(@"%s", message2 + 4);
NSLog(@"%s", &message2[4]);
```

- 8. 编写一个程序，在终端中逐行打印所有命令行参数。注意将包含空格字符的参数用引号括起来的效果。

- 9. 以下哪些语句会产生输出 `This is a test`？请解释。

```
NSLog(@"This is a test");
NSLog("This is a test");
```

```
NSLog(@"%s", "This is a test");
NSLog(@"%s", @"This is a test");
```

```
NSLog(@"%s", "This is a test");
NSLog(@"%s", @"This is a test");
```

```
NSLog(@"%s", @"This is a test");
NSLog(@"%s", @"This is a test");
```

- 10. 将程序 13.14 中的 exchange 函数重写为块（block）并进行测试。

*此页故意留空*

# Foundation 框架简介

框架是一组逻辑上分组在一起的类、方法、函数和文档，旨在使程序开发更加容易。在 Mac OS X 上，有超过 90 个框架可用于开发应用程序，因此你可以轻松地处理 Mac 的通讯录结构、刻录 CD、播放 DVD、使用 QuickTime 播放电影、播放歌曲等等。

为所有程序开发提供基础或基石的框架称为 Foundation 框架。本书第二部分的主题就是这个框架，它使你能够处理基本对象（如数字和字符串）以及对象集合（如数组、字典和集合）。其他功能还包括处理日期和时间、使用自动内存管理、处理底层文件系统、存储（或归档）对象，以及处理点和矩形等几何数据结构。

Application Kit 框架包含大量用于开发交互式图形应用程序的类和方法。这些功能使你能够轻松处理文本、菜单、工具栏、表格、文档、剪贴板和窗口。在 Mac OS X 中，Cocoa 这个术语统称为 Foundation 框架、Application Kit 框架和第三个名为 Core Data 的框架。Cocoa Touch 这个术语统称为 Foundation、Core Data 和 UIKit 框架。第 III 部分“Cocoa、Cocoa Touch 和 iOS SDK”对此主题提供了更多细节。

## Foundation 文档

你应该充分利用存储在系统上的 Foundation 框架文档（如果你选择下载了本地副本），该文档也可在 Apple 网站上在线查阅。大多数文档以 HTML 文件形式存在，供浏览器查看，或以 Acrobat .pdf 文件形式存在。此文档中包含了所有 Foundation 类以及所有已实现的方法和函数的描述。我保存的 URL 是



将其作为浏览器书签添加到Foundation文档，以便我可以轻松查找有关Foundation类的信息。

如果你使用Xcode开发程序，可以通过多种方式轻松访问文档。你可以从“帮助”菜单打开主文档窗口Xcode Help。该窗口使你能够轻松搜索并访问存储在本地计算机上或在线提供的文档。图14.1显示了在Xcode Help窗口中搜索字符串"NSString"的结果。

![](img/5fde706c2403471710635b881cbb8ab4_324_0.png)

图14.1 使用Xcode查阅参考文档

如果你在Xcode中编辑文件，并希望立即访问特定头文件、方法或类的文档，只需将光标放置在要搜索的类、方法或变量中，按住Option键并单击即可。你将获得所选内容的简要摘要。图14.2显示了当鼠标光标位于文本NSAutoreleasePool、按下Option键并单击鼠标时出现的面板。

在出现的面板右上角，你会注意到两个图标：第一个是书本图标，第二个是带有字母h的页面图标。如果你单击前者，Xcode将搜索所选类、协议、定义或方法的文档。如果你单击后者，你将看到包含所选项目定义的头文件。此快速帮助面板还通过超链接（如有）提供对其他参考资料、相关文档和示例代码的快速访问，这些

![](img/5fde706c2403471710635b881cbb8ab4_325_0.png)

图14.2 NSAutoreleasePool快速参考

使用指定的类或方法。这是一个非常出色且方便的工具，你应该习惯使用它！

你还可以打开快速帮助面板，使其始终显示，并在你输入程序或选择项目时自动更新，方法是选择“查看”>“实用工具”>“快速帮助”。这将使你获得如图14.3所示的窗口布局，默认情况下，快速帮助菜单将出现在最右侧的面板中。

![](img/5fde706c2403471710635b881cbb8ab4_325_1.png)

图14.3 在“查看”窗格中显示的快速帮助。

你可以在线访问Mac OS X参考库 http://developer.apple.com/library/mac/navigation/index.html 并导航到相应的参考资料。在此地址，你还将找到涵盖特定编程问题的大量文档，例如内存管理、字符串和文件管理。

除非你使用Xcode订阅了特定的文档集，否则在线文档可能比存储在磁盘上的文档更及时。

至此，我们对Foundation框架的简要介绍结束。现在是时候了解其中的一些类，并学习如何在应用程序中使用它们了。

# 数字、字符串和集合

本章介绍了如何使用Foundation框架提供的一些基本对象。这些包括数字、字符串和集合，集合是指以数组、字典和集的形式处理对象组的能力。

Foundation框架包含大量可供你使用的类、方法和函数。Mac OS X下提供了约125个头文件。为方便起见，你可以直接使用以下导入：

```
#import <Foundation/Foundation.h>
```

因为Foundation.h文件导入了几乎所有其他Foundation头文件，所以你不必担心是否导入了正确的头文件。Xcode会自动将此头文件插入你的程序中，正如你在本书中看到的每个示例一样。

使用此语句会显著增加编译时间。不过，你可以通过使用预编译头文件来避免这额外的时间。这些是编译器预处理过的文件。默认情况下，所有Xcode项目都受益于预编译头文件。

### 数字对象

到目前为止我们处理的所有数值数据类型，例如整数、浮点数和长整型，都是Objective-C语言中的基本数据类型——也就是说，它们不是对象。例如，你无法向它们发送消息。不过，有时你需要将这些值作为对象来处理。例如，Foundation类`NSArray`使你能够设置一个可以存储值的数组。这些值必须是对象，因此你无法直接将任何基本数据类型存储在这些数组中。相反，要存储任何基本数值数据类型（包括`char`数据类型），你可以使用`NSNumber`类从这些数据类型创建对象。（参见程序15.1。）

### 程序 15.1

```
// Working with Numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSNumber      * myNumber;
    NSInteger     myInt;
    float         *myFloat;
}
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

floatValue = [NSNumber numberWithFloat: 100.00];
NSLog (@"%g", [floatNumber floatValue]);

// double

myNumber = [NSNumber numberWithDouble: 1.2345e+15];
NSLog (@"%lg", [myNumber doubleValue]);

// Wrong access here

NSLog (@"%li", [myNumber integerValue]);

// Test two Numbers for equality

if ([intNumber isEqualToNumber: floatNumber] == YES)
    NSLog (@"Numbers are equal");
else
    NSLog (@"Numbers are not equal");

// Test if one Number is <, ==, or > second Number

if ([intNumber compare: myNumber] == NSOrderedAscending)
    NSLog (@"First number is less than second");

[pool drain];
return 0;
}
```

### 程序 15.1 输出

```
100
abcdef
X
100
1.2345e+15
0
Numbers are equal
First number is less than second
```

### 自动释放池简介

程序15.1中的第一行在本书的每个程序中都出现过。以下行在内存中为你分配给pool的自动释放池预留空间：

```
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
```

自动释放池提供了对添加到该池中的对象所使用的内存进行自动释放的机制。当向对象发送autorelease消息时，该对象会被添加到池中。当池被释放或“排空”时，添加到其中的所有对象都会被释放。因此，除非这些对象已被指定为超出自动释放池的作用域存在（由其引用计数指示），否则所有此类对象都会被销毁。

一般来说，你不需要担心释放Foundation方法返回的对象。有时，该对象由返回它的方法拥有。其他时候，该对象由方法新建并添加到自动释放池中。如第一部分“Objective-C语言”中详细所述，当你使用完通过alloc方法显式创建的任何对象（包括Foundation对象）时，仍然需要释放它们。

> 注意
> 你还需要释放由copy或new方法创建的对象，你将在第17章中了解这一点。

第17章“内存管理”详细描述了引用计数、自动释放池以及自动垃圾回收的概念。

让我们回到程序15.1。NSNumber类包含许多方法，允许你使用初始值创建NSNumber对象。例如，下面这行

```
intNumber = [NSNumber numberWithInteger: 100];
```

它从值为100的整数创建一个对象。

从NSNumber对象中检索的值必须与存储在其中的值类型一致。因此，在程序中接下来的语句中，

```
myInt = [intNumber integerValue]
```

它从intNumber中检索存储的整数值，并将其存储在NSInteger变量myInt中。请注意，NSInteger不是对象，而是基本数据类型的typedef。





它被typedef为64位构建的long或32位构建的int。存在一个类似的NSUInteger typedef，用于在程序中处理无符号整数。

在NSLog调用中，我们将NSInteger myInt强制转换为long，并使用格式字符%li来确保即使程序针对32位架构编译，值也能正确打印和显示。

对于每种基本数据类型，都存在一个类方法，用于分配NSNumber对象并将其设置为指定值。这些方法以numberWith开头，后跟类型，例如numberWithLong:、numberWithFloat:等等。此外，可以使用实例方法将先前alloc过的NSNumber对象设置为指定值。这些方法都以initWith开头，例如initWithLong:和initWithFloat:。

表15.1列出了用于设置NSNumber对象值的类方法和实例方法，以及检索其值的相应实例方法。

| 创建和初始化类方法 | 初始化实例方法 | 检索实例方法 |
| :--- | :--- | :--- |
| numberWithChar: | initWithChar: | charValue |
| numberWithSignedChar: | initWithSignedChar: | unsignedCharValue |
| numberWithShort: | initWithShort: | shortValue |
| numberWithUnsignedShort: | initWithUnsignedShort: | unsignedShortValue |
| numberWithInteger: | initWithInteger: | integerValue |
| numberWithSignedInteger: | initWithSignedInteger: | unsignedIntegerValue |
| numberWithInt: | initWithInt: | intValue |
| numberWithSignedInt: | initWithSignedInt: | unsignedIntValue |
| numberWithLong: | initWithLong: | longValue |
| numberWithUnsignedLong: | initWithUnsignedLong: | unsignedLongValue |
| numberWithLongLong: | initWithLongLong: | longLongValue |
| numberWithSignedLongLong: | initWithSignedLongLong: | unsignedLongLongValue |
| numberWithFloat: | initWithFloat: | floatValue |
| numberWithDouble: | initWithDouble: | doubleValue |
| numberWithBool: | initWithBool: | boolValue |

回到程序15.1，程序接下来使用类方法创建long、char、float和double NSNumber对象。注意使用以下行创建double对象后会发生什么：

```
myNumber = [NSNumber numberWithDouble: 12345e15];
```

然后尝试（错误地）使用以下行检索和显示其值：

```
NSLog (@"%li", (long) [myNumber integerValue]);
```

你会得到此输出：

0

此外，你不会从系统得到任何错误消息。一般来说，由你来确保如果你将值存储在NSNumber对象中，你以一致的方式检索它。

在`if`语句内部，消息表达式

```
[intNumber isEqualToNumber: floatNumber]
```

使用`isEqualToNumber:`方法在数值上比较两个NSNumber对象。程序测试返回的BOOL值，以查看两个数字是否相等。

你可以使用`compare:`方法来测试一个数值是否在数值上小于、等于或大于另一个。消息表达式

```
[intNumber compare: myNumber]
```

如果`intNumber`中存储的数值小于`myNumber`中包含的数值，则返回值`NSOrderedAscending`；如果两个数字相等，则返回值`NSOrderedSame`；如果第一个数字大于第二个数字，则返回值`NSOrderedDescending`。这些值定义在头文件`NSObject.h`中，当你导入`Foundation.h`时会包含该头文件。

请注意，你不能更改先前创建的NSNumber对象的值。例如，这行不通：

```
NSNumber *myNumber = [ [NSNumber alloc] initWithInt: 50 ];
```

```
...
```

```
[myNumber initWithInt: 1000];
```

这最后一条语句在运行时会导致你的程序崩溃。所有数字对象都必须是新创建的，这意味着你必须在NSNumber类上调用表15.1第一列中列出的方法之一，或者使用`alloc`方法的结果调用第二列中列出的方法之一，如上一示例的第一行所示。

当然，基于之前的讨论，如果你以这种方式（使用`alloc`）创建`myNumber`，那么在使用完它后，你有责任使用类似以下的语句将其释放：

```
[myNumber release];
```

为了确保你理解使用`numberWithInt:`与`numberWithInteger:`的区别，请遵循以下规则：

- 1. 如果使用`numberWithInt:`创建整数，则应使用`intValue`检索其值，并可以使用`%i`作为格式字符显示其值。
- 2. 如果使用`numberWithInteger:`创建整数，则应使用`integerValue`检索其值，如果要显示它或使用类似`stringWithFormat:`的方法将其用于格式化字符串，则应将其强制转换为long。在这种情况下，要使用的格式字符是`%li`。

类似的讨论适用于使用numberWithUnsignedInt:与numberWithUnsignedInteger:。

在本章剩余部分的程序中，你将再次遇到NSString对象。在进入下一节之前，你可能希望查看NSDecimalNumber类的文档。该类是NSNumber的子类，提供在对象级别对数字进行算术运算的方法。

## 字符串对象

你之前在程序中遇到过字符串对象。每当你将一系列字符串放在一对双引号内时，如

```
@"Programming is fun!"
```

你就在Objective-C中创建了一个字符串对象。Foundation框架支持一个名为NSString的类，用于处理字符串对象。与由char字符组成的C风格字符串不同，NSString对象由unichar字符组成。根据Unicode标准，unichar字符是一个多字节字符。这使你可以处理包含数百万个字符的字符集。幸运的是，你不必担心字符串中字符的内部表示，因为NSString类会自动为你处理这一点！通过使用此类的方法，你可以更轻松地开发可本地化的应用程序——即可以在世界各地不同语言中工作的应用程序。

如你所知，在Objective-C中，通过在双引号括起来的字符串前面加上@字符来创建常量字符串对象。因此，表达式

```
@"Programming is fun!"
```

创建一个常量字符串对象。具体来说，它是属于NSConstantString类的常量字符串。NSConstantString是字符串对象类NSString的子类。

## 关于NSLog函数的更多内容

接下来的程序15.2展示了如何定义NSString对象并为其赋初值。它还展示了如何使用格式字符%@来显示NSString对象。

### 程序 15.2

```
#import <Foundation/Foundation.h>
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
```

3 目前，unichar字符占用16位，但Unicode标准允许比该大小更大的字符。因此，将来unichar字符可能大于16位。结论是永远不要对Unicode字符的大小做任何假设。

```
NSString *str = @"Programming is fun";

NSLog (@"%@", str);

[pool drain];
return 0;
}
```

### 程序 15.2 输出

Programming is fun

在以下行中

```
NSString *str = @"Programming is fun";
```

常量字符串对象@"Programming is fun"被赋给NSString变量str。然后使用NSLog显示其值。

NSLog格式字符%@不仅可以用于显示NSString对象，还可以用于显示其他对象。例如，给定以下内容

```
NSNumber *intNumber = [NSNumber numberWithInteger: 100];
```

NSLog调用

```
NSLog (@"%@", intNumber);
```

会产生以下输出：

100

## description方法

你还可以使用%@格式字符来显示数组、字典和集合的全部内容。事实上，只要你重写从类继承的description方法，它们也可以用于显示你自己的类中的对象。如果你不重写该方法，NSLog只会显示对象所属类的名称和对象在内存中的地址。这是从NSObject类继承的description方法的默认实现。

以下是一个示例description方法，你可以将其添加到Fraction类的实现部分，以格式化Fraction对象。这使用了NSString的stringWithFormat:方法；这是一个类似NSLog的方法，但与该函数不同，此方法的目的是将格式化的字符串作为结果返回，而不是将其写入控制台：

```
-(NSString *) description
{
return [NSString stringWithFormat: @"%i/%i", numerator, denominator];
}



**注意**
诸如 `stringWithFormat:` 的方法允许提供可变数量的参数（在此情况下为格式字符串和要格式化的数据）。此类参数作为逗号分隔的值列表提供给该方法。

在你的 Fraction 类中定义此方法后（语句以及两个已适当设置的 Fraction 对象 f1 和 f2），你就可以在程序中编写如下语句：

```
sum = [f1 add: f2];
NSLog (@"The sum of %@ and %@ is %@", f1, f2, sum);
```

以获取如下所示的单行输出：

1/2 和 1/4 的和是 3/4

为你的类添加自定义 description 方法是一个很好的调试工具——它允许你以有意义的方式显示对象。

## 可变对象与不可变对象

当你通过编写如下表达式来创建字符串对象时：

```
@"Programming is fun"
```

你将创建一个内容不可更改的对象。这被称为不可变对象。NSString 类处理不可变字符串。通常，你会希望处理那些字符可以更改的字符串。例如，你可能希望从字符串中删除一些字符，或在字符串上执行查找和替换操作。这类字符串通过 NSMutableString 类来处理。

程序 15.3 展示了在程序中处理不可变字符串的基本方法。

## 程序 15.3

```
// Basic String Operations
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *str1 = @"This is string A";
    NSString *str2 = @"This is string B";
    NSString *res;
    NSComparisonResult compareResult;
    // Count the number of characters
    NSLog (@"Length of str1: %lu", [str1 length]);
    // Copy one string to another
    res = [NSString stringWithString: str1];
    NSLog (@"copy: %@", res);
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

```
Length of str1: 14
Copy: This is string A
Concatenation: This is string AThis is string B
str1 == res
str1 < str2
Uppercase conversion: THIS IS STRING A
Lowercase conversion: this is string a
Original string: This is string A
```

程序 15.3 首先声明三个不可变的 NSString 对象：str1、str2 和 res。
前两个被初始化为常量字符串对象。声明
NSComparisonResult compareResult;
将 compareResult 声明为用于保存程序稍后将执行的字符串比较结果。

你可以使用 length 方法来计算字符串中的字符数量。它返回类型为 NSUInteger 的无符号整数值。输出验证字符串 @"This is string A" 包含 16 个字符。语句

```
res = [NSString stringWithString: str1];
```

展示了如何使用另一个字符串的内容创建新的字符串。生成的 NSString 对象被赋值给 res，然后显示以验证结果。这里对字符串内容进行了实际副本，而不仅仅是内存中同一字符串的另一个引用。这意味着 str1 和 res 引用两个不同的字符串对象，这与仅执行如下简单赋值不同：

```
res = str1;
```

如前面所讨论，该语句将简单地创建对内存中同一对象的另一个引用。

stringByAppendingString: 方法可以连接两个字符串。因此，表达式

```
[str1 stringByAppendingString: str2]
```

创建一个新的字符串对象，该对象由 str1 后跟 str2 的字符组成，并返回结果。原始字符串对象 str1 和 str2 不受此操作影响（它们不可能受影响，因为它们都是不可变字符串对象）。

程序接下来使用 isEqualToString: 方法来测试两个字符串是否相等——也就是说，它们是否包含相同的字符。如果你需要确定两个字符串的顺序（例如，如果你想对它们的数组进行排序），可以改用 compare: 方法。与你之前用于比较两个 NSNumber 对象的 compare: 方法类似，如果第一个字符串在词汇上小于第二个字符串，比较结果为 NSOrderedAscending；如果两个字符串相等，则为 NSOrderedSame；如果第一个字符串在词汇上大于第二个字符串，则为 NSOrderedDescending。如果你不想执行区分大小写的比较，请使用 caseInsensitiveCompare: 方法而不是 compare: 来比较两个字符串。在这种情况下，两个字符串对象 @"Gregory" 和 @"gregory" 在使用 caseInsensitiveCompare 时将被视为相等。

uppercaseString 和 lowercaseString 是程序 15.3 中使用的最后两个 NSString 方法，分别用于将字符串转换为大写和小写。同样，转换不会影响原始字符串，正如输出的最后一行所验证的那样。

请务必理解，str1 和 str2 被声明为不可变字符串对象，这意味着它们引用的字符串对象中的字符无法更改。但是，引用 str1 和 str2 可以更改。也就是说，这两个变量可以重新赋值以引用不同的不可变字符串对象。这是一个非常重要的点。让我们通过一些图表再次来看这一点。图 15.1 显示了变量 res 和 str1 在刚刚声明和初始化后的状态。变量 res 未设置任何初始值，因此其内容看起来是空的。另一方面，str1 被设置为指向存储在内存某处的常量字符串对象 @"This is string A"。

![](img/5fde706c2403471710635b881cbb8ab4_337_0.png)

在程序 15.3 中，当我们向 str1 发送 uppercaseString 消息时，我们会得到一个从字符串 str1 创建的新字符串，其中该字符串对象中的任何小写字符都被替换为大写字符。如图 15.2 所示。

![](img/5fde706c2403471710635b881cbb8ab4_337_1.png)

请注意，str1 仍然指向原始字符串对象，并且已创建一个新的字符串对象。

向 str1 发送 lowercaseString 消息的工作方式相同：将创建一个新的字符串对象，该对象由 str1 中的所有大写字符转换为小写后组成。然后将对该新创建字符串对象的引用存储在变量 res 中。如图 15.3 所示。请注意，不再存在对先前步骤中创建的大写字符串的引用。你不必担心这一点；系统的内存管理会为你清理它。

![](img/5fde706c2403471710635b881cbb8ab4_337_2.png)

程序 15.4 说明了处理字符串的其他方法。这些方法使你能够从字符串中提取子字符串，以及在一个字符串中搜索另一个字符串的出现。

某些方法要求你通过指定范围来标识子字符串。范围由起始索引号加上字符数组成。索引号从零开始，因此字符串中的前三个字符将由数字对 {0, 3} 指定。NSString 类（以及其他 Foundation 类）的某些方法使用特殊数据类型 NSRange 来创建范围规范。它实际上是对一个结构体的 typedef 定义，该结构体有两个成员 location 和 length，每个成员都定义为 NSInteger 类型。程序 15.4 使用此数据类型。

> 注意
> 你可以在第 13 章“底层 C 语言特性”中阅读关于结构体的内容。但是，你可能可以从本章后面的讨论中获得足够的信息来使用它们。

## 程序 15.4

```
// Basic String Operations - Continued

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSString *str1 = @"This is string A";
    NSString *str2 = @"This is string B";
    NSString *str3;
    NSRange subRange;

    // Extract first 3 chars from string
    res = [str1 substringToIndex: 3];
    NSLog (@"First 3 chars of str1: %@", res);

    // Extract chars to end of string starting at index 5
    res = [str1 substringFromIndex: 5];
    NSLog (@"Chars from index 5 of str1: %@", res);

    // Extract chars from index 8 through 13 (6 chars)
    res = [[str1 substringFromIndex: 8] substringToIndex: 6];
    NSLog (@"Chars from index 8 through 13: %@", res);

    // An easier way to do the same thing
    res = [str1 substringWithRange: NSMakeRange (8, 6)];
    NSLog (@"Chars from index 8 through 13: %@", res);

    // Locate one string inside another
```





```
subRange = [str1 rangeOfString: @"string A"];
NSLog (@"String is at index %lu, length is %lu",
subRange.location, subRange.length);

subRange = [str1 rangeOfString: @"string B"];
if (subRange.location == NSNotFound)
NSLog (@"String not found");
else
NSLog (@"String is at index %lu, length is %lu",
subRange.location, subRange.length);
[pool drain];
return 0;
}
```

## 程序 15.4 输出

```
First 3 chars of str1: Thi
Chars from index 5 of str1: is string A
Char from index 8 through 13: string
String is at index 8, length is 8
String not found
```

`substringToIndex:` 方法从字符串的开头字符创建一个子字符串，直到但不包括指定的索引号。因为索引从 0 开始，参数 3 从字符串中提取字符 0、1 和 2，并返回生成的字符串对象。对于任何将索引号作为参数之一的字符串方法，如果在字符串中提供无效的索引号，您会收到“范围或索引超出边界”错误消息。

`substringFromIndex:` 方法返回一个子字符串，从接收者中指定索引处的字符开始，一直到字符串末尾。

下面的表达式

```
res = [[str1 substringFromIndex: 8] substringToIndex: 6];
```

展示了如何将这两个方法组合起来，从字符串内部提取子字符串。首先使用 `substringFromIndex:` 方法从索引号 8 提取字符到字符串末尾；然后将 `substringToIndex:` 应用于结果以获取前六个字符。最终结果是一个表示原始字符串中字符范围 (8, 6) 的子字符串。

`substringWithRange:` 方法用一步完成了我们刚才用两步做的事：它接受一个范围，并返回指定范围内的字符。特殊函数

```
NSMakeRange (8, 6)
```

从其参数创建一个范围并返回结果。这作为参数传递给 `substringWithRange:` 方法。

要在一个字符串中定位另一个字符串，可以使用 `rangeOfString:` 方法。如果在接收者中找到指定字符串，返回的范围将精确指定它在字符串中的位置。但是，如果未找到字符串，返回的范围的 location 成员将被设置为 NSNotFound。

```
subRange = [str1 rangeOfString: @"string A"];
```

将方法返回的 NSRange 结构体赋值给 NSRange 变量 subRange。请务必记住，subRange 不是对象变量，而是结构体变量（程序中 subRange 的声明也不包含星号——这通常是一个很好的线索，表明你正在处理的不是对象——一个显著的例外是 id 类型）。可以使用结构体成员运算符点号 (.) 来检索其成员。因此，表达式 subRange.location 给出结构体 location 成员的值，subRange.length 给出 length 成员的值。这些值被传递给 NSLog 函数以显示。

## 可变字符串

NSMutableString 类可用于创建其字符可以更改的字符串对象。由于该类是 NSString 的子类，所有 NSString 的方法也可以使用。

当我们谈论可变与不可变字符串对象时，指的是更改字符串中实际的字符。无论是可变还是不可变字符串对象，在程序执行期间始终可以设置为完全不同的字符串对象。这一点在程序 15.3 的讨论中已强调。例如，请考虑以下情况：

```
str1 = @"This is a string";
...
str1 = [str1 substringFromIndex: 5];
```

在这种情况下，str1 首先被设置为常量字符串对象。稍后在程序中，它被设置为一个子字符串。在这种情况下，str1 可以声明为可变或不可变字符串对象。请务必理解这一点。

程序 15.5 展示了在程序中使用可变字符串的一些方法。

## 程序 15.5

```
// Basic String Operations - Mutable Strings
#import <Foundation/Foundation.h>
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *str1 = @"This is string A";
    NSMutableString *str2, *replace;
    NSMutableString *mstr;
    NSRange subrange;
    // Create mutable string from nonmutable
```

```
mstr = [NSMutableString stringWithString: str1];
NSLog (@"%@", mstr);
```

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

## 程序 15.5 输出

这是字符串 A
这是可变字符串 A
这是可变字符串 A 和字符串 B
这是可变字符串 A 和字符串 B 和字符串 C
这是可变字符串 B 和字符串 C
这是可变字符串 C
这是字符串 A
这是一个可变字符串
可变字符串的一个示例
X 可变字符串的一个示例

### 声明

```
NSMutableString *mstr;
```

声明 mstr 为程序中的一个变量。下面的行

```
mstr = [NSMutableString stringWithString: str1];
```

将 mstr 设置为字符串对象，其内容是 str1 中字符的副本，即 "This is string A"。当将 stringWithString: 方法发送到 NSMutableString 类时，会返回一个可变字符串对象。当将其发送到 NSString 类时，如在程序 15.5 中，您会得到一个不可变字符串对象。
insertString:atIndex: 方法将指定的字符串插入到接收者中，从指定的索引号开始。在此示例中，您将字符串 " mutable" 插入到字符串中，从索引号 7 开始，即在第八个字符之前。与不可变字符串对象的方法不同，这里不返回任何值，因为接收者被修改了——您可以这样做，因为它是一个可变字符串对象。

第二次 insertString:atIndex: 调用使用 length 方法将一个字符串插入到另一个字符串的末尾。appendString: 方法使这项任务稍微简单一些。

通过使用 deleteCharactersInRange: 方法，您可以从字符串中删除指定数量的字符。范围 (16, 13) 应用于字符串

```
This is mutable string A and string B and string C
```

时，将从索引号 16（即字符串中的第 17 个字符）开始删除 13 个字符 "string A and"。这在图 15.4 中有所描绘。

![](img/5fde706c2403471710635b881cbb8ab4_343_0.png)

图 15.4 索引字符串

```
This is mutable string A and string B and string C
```

在程序 15.5 的后续行中，使用了 rangeOfString: 方法来演示如何先定位字符串然后再删除它。在首先验证字符串 @"string B and " 确实存在于 mstr 中之后，使用 deleteCharactersInRange: 方法删除字符，使用 rangeOfString: 方法返回的范围作为其参数。

您可以使用 setString: 方法直接设置可变字符串对象的内容。使用此方法将 mstr 设置为字符串 @"This is string A." 后，replaceCharactersInRange:withString: 方法将字符串中的一些字符替换为另一个字符串。字符串的大小不必相同；您可以用大小相等或不相等的另一个字符串替换一个字符串。因此，在语句

```
[mstr replaceCharactersInRange: NSMakeRange(8, 8) withString: @"a mutable string"];
```

中，8 个字符 "string A" 被 16 个字符 "a mutable string" 替换。

程序示例中的其余行展示了如何执行查找和替换操作。在第一种情况下，您在字符串 mstr 中定位字符串 @"This is"，该字符串已被设置为 @"This is a mutable string."。这个字符串在搜索字符串中被找到，并被字符串 @"An example of" 替换。最终结果是 mstr 被更改为字符串 @"An example of a mutable string"。

接下来，程序设置一个循环来说明如何实现查找并替换所有操作。搜索字符串设置为 @"a"，替换字符串设置为 @"x"。

请注意，如果替换字符串也包含搜索字符串（例如，考虑将字符串 @"a" 替换为字符串 @"ax"），您将陷入无限循环。

其次，如果替换字符串为空（即不包含任何字符），则实际上会删除搜索字符串的所有出现。空常量字符串对象由一对相邻的引号指定，中间没有空格：

```
replace = @"";
```




当然，如果你只是想删除字符串的一个出现，可以改用 deleteCharactersInRange: 方法，就像你已经看到的那样。

最后，NSMutableString 类还包含一个名为 replaceOccurrencesOfString:withString:options:range: 的方法，你可以使用它对字符串执行查找并全部替换。事实上，你可以用这条语句替换程序 15.5 中的 while 循环：

```
[mstr replaceOccurrencesOfString: search
withString: replace
options: nil
range: NSMakeRange (0, [mstr length]));
```

这能达到相同的结果，并避免无限循环的潜在风险，因为该方法会阻止此类情况发生。

## 那些对象去哪儿了？

程序 15.4 和 15.5 涉及许多由各种 NSString 和 NSMutableString 方法创建并返回的字符串对象。如本章开头所讨论，你不负责释放这些对象所使用的内存；对象的创建者负责。据推测，创建者已将所有这些对象添加到自动释放池中，当池被释放时，这些对象将被释放。但是，请注意，如果你正在开发一个创建大量临时对象的程序，这些对象使用的内存可能会累积。在这种情况下，你可能需要采用不同的策略，以便在程序执行期间释放内存，而不仅仅是在自动释放池被释放时。第 17 章描述了这一概念。目前，只需意识到这些对象占用内存，且内存可能随程序执行而扩展。

NSString 类包含超过 100 个可用于处理字符串对象的方法。表 15.2 概括了一些更常用的方法，表 15.3 列出了 NSMutableString 类提供的一些其他方法。本书其余部分将向你介绍一些其他 NSString 方法（例如处理路径名和将文件内容读入字符串）。你应该查看 NSString 类的文档，以便更好地了解可用的各种方法。

### 表 15.2 常用 NSString 方法

| 方法 | 描述 |
| :--- | :--- |
| +(id) stringWithContentsOfFile: path encoding: enc error: err | 创建一个新字符串，并将其设置为由 path 指定的文件的路径内容，使用字符编码 enc，如果 err 非空则在 err 中返回错误 |
| +(id) stringWithContentsOfURL: url encoding: enc error: err | 创建一个新字符串，并将其设置为 url 的内容，使用字符编码 enc，如果 err 非空则在 err 中返回错误 |
| +(id) string | 创建一个新的空字符串 |
| +(id) stringWithString: nstring | 创建一个新字符串，并将其设置为 nstring |
| + (NSString *) stringWithFormat: format, arg1, arg2, arg3 ... | 根据指定的格式和参数 arg1、arg2、arg3 ... 创建一个新字符串 |
| -(id) initWithString: nstring | 将新分配的字符串设置为 nstring |
| -(id) initWithContentsOfFile: path encoding: enc error: err | 将字符串设置为由 path 指定的文件的内容 |
| -(id) initWithContentsOfURL: url encoding: enc error: err | 将字符串设置为 url (NSURL *) 的内容，使用字符编码 enc，如果 err 非空则在 err 中返回错误 |
| -(NSUInteger) length | 返回字符串中的字符数 |
| -(unichar) characterAtIndex: i | 返回索引 i 处的 Unicode 字符 |
| -(NSString *) substringFromIndex: i | 返回从索引 i 处的字符到结尾的子字符串 |
| -(NSString *) substringWithRange: range | 根据指定范围返回子字符串 |
| -(NSString *) substringToIndex: i | 返回从字符串开头到索引 i 处的字符的子字符串 |
| -(NSComparator *) caseInsensitiveCompare: nstring | 比较两个字符串，忽略大小写 |
| -(NSComparator *) compare: nstring | 比较两个字符串 |
| -(BOOL) hasPrefix: nstring | 测试字符串是否以 nstring 开头 |
| -(BOOL) hasSuffix: nstring | 测试字符串是否以 nstring 结尾 |
| -(BOOL) isEqualToString: nstring | 测试两个字符串是否相等 |
| -(NSString *) capitalizedString | 返回一个字符串，其中每个单词的首字母大写（每个单词的其余字母转换为小写） |
| -(NSString *) lowercaseString | 返回转换为小写的字符串 |
| -(NSString *) uppercaseString | 返回转换为大写的字符串 |
| -(const char *) UTF8String | 返回转换为 UTF-8 C 风格字符串的字符串 |
| -(double) doubleValue | 返回字符串的双精度浮点表示 |
| -(float) floatValue | 返回字符串的浮点表示 |
| -(NSInteger) integerValue | 返回字符串的 NSInteger 表示 |
| -(int) intValue | 返回字符串的整数表示 |

在表 15.2 和 15.3 中，url 是一个 NSURL 对象，path 是一个指定文件路径的 NSString 对象，nstring 是一个 NSString 对象，i 是一个表示字符串中有效字符编号的 NSInteger 值，enc 是一个指定字符编码的 NSStringEncoding 对象，error 是一个描述发生错误（如果有）的 NSError 对象，size 和 opts 是 NSUInteger，range 是一个表示字符串中有效字符范围的 NSRange 对象。

表 15.3 中的方法要么创建，要么修改 NSMutableString 对象。

| 方法 | 描述 |
| :--- | :--- |
| + (id) stringWithCapacity: size | 创建一个最初包含 size 个字符的字符串 |
| - (id) initWithCapacity: size | 用 size 个字符的初始容量初始化字符串 |
| - (void) setString: nstring | 将字符串设置为 nstring |
| - (void) appendString: nstring | 将 nstring 追加到接收器的末尾 |
| - (void) deleteCharactersInRange: range | 删除指定范围内的字符 |
| - (void) insertString: nstring atIndex: i | 从索引 i 开始将 nstring 插入到接收器中 |
| - (void) replaceCharactersInRange: range withString: nstring | 用 nstring 替换指定范围内的字符 |
| - (void) replaceOccurrencesOfString: nstring withString: nstring2 options: opts range: range | 在指定范围内并根据选项 opts，将 nstring 的所有出现替换为 nstring2。选项可以包括 NSBackwardsSearch（搜索从范围末尾开始）、NSAnchoredSearch（nstring 仅从范围开头匹配）、NSLiteralSearch（执行逐字符比较）和 NSCaseInsensitiveSearch 的按位或组合 |

NSString 对象在本书其余部分中被广泛使用。如果你需要将字符串解析为标记，可以查看 Foundation 的 NSScanner 类。

## 数组对象

Foundation 数组是对象的有序集合。大多数情况下，数组中的元素属于同一种类型，但这不是必须的。正如有可变字符串和不可变字符串一样，也有可变数组和不可变数组。不可变数组由 NSArray 类处理，而可变数组由 NSMutableArray 处理。后者是前者的子类，这意味着它继承其方法。

程序 15.6 设置一个数组来存储一年中的月份名称，然后打印它们。

### 程序 15.6

```
#import <Foundation/Foundation.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    int i;
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    // Create an array to contain the month names

    NSArray *monthNames = [NSArray arrayWithObjects:
    @"January", @"February", @"March", @"April",
    @"May", @"June", @"July", @"August", @"September",
    @"October", @"November", @"December", nil ];

    // Now list all the elements in the array

    NSLog (@"Month Name");
    NSLog (@"===== ====");

    for (i = 0; i < 12; ++i)
        NSLog (@"%2i %@", i + 1, [monthNames objectAtIndex: i]);

    [pool drain];
    return 0;
}
```

### 程序 15.6 输出

| 月份 | 名称 |
|-------|------|
| 1 | January |
| 2 | February |
| 3 | March |
| 4 | April |
| 5 | May |
| 6 | June |
| 7 | July |
| 8 | August |
| 9 | September |
| 10 | October |
| 11 | November |
| 12 | December |



你可以使用类方法 `arrayWithObjects:` 创建一个以对象列表为元素的数组。在这种情况下，对象按顺序列出，并用逗号分隔。这是可接受可变数量参数的方法所使用的特殊语法。要标记列表的末尾，必须将 `nil` 指定为列表中的最后一个值——它实际上并不存储在数组内部。

在程序 15.6 中，`mainNames` 被设置为 `arrayWithObjects:` 参数所指定的 12 个字符串值。

数组中的元素通过其索引编号进行索引。与 `NSString` 对象类似，索引从零开始。因此，包含 12 个元素的数组的有效索引编号为 0–11。要使用索引编号检索数组中的元素，请使用 `objectAtIndex:` 方法。

该程序只需执行一个 `for` 循环，即可使用 `objectAtIndex:` 方法从数组中提取每个元素。每个检索到的元素都使用 `NSLog` 显示。

程序 15.7 只需创建一个包含 10 个数字对象的数组，其值范围从 0 到 9。这些值使用简单的 `for` 循环检索以供显示，然后再次使用 `NSLog` 格式字符串中的 `%@` 格式字符显示整个数组。

本章稍后你将学习另一种称为快速枚举的技术，你也可以使用它来遍历数组中的元素。

## Program 15.7

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *numbers = [NSMutableArray array];
    NSNumber *myNumber;
    int i;

    // Create an array with the number 0-9
    for (i = 0; i < 10; ++i) {
        myNumber = [NSNumber numberWithInteger: i];
        [numbers addObject: myNumber];
    }

    // Sequence through the array and display the values
    for (i = 0; i < 10; ++i) {
        myNumber = [numbers objectAtIndex: i];
        NSLog (@"%@", myNumber);
    }

    // Look how NSLog can display it with a single @ format
    NSLog (@"======= Using a single NSLog");
    NSLog (@"%@", numbers);
    [pool drain];

    return 0;
}
```

## Program 15.7 Output

```
2010-11-12 15:25:42.701 prog15.7[6379:903] 0
2010-11-12 15:25:42.704 prog15.7[6379:903] 1
2010-11-12 15:25:42.704 prog15.7[6379:903] 2
2010-11-12 15:25:42.704 prog15.7[6379:903] 3
2010-11-12 15:25:42.705 prog15.7[6379:903] 4
2010-11-12 15:25:42.705 prog15.7[6379:903] 5
2010-11-12 15:25:42.705 prog15.7[6379:903] 6
2010-11-12 15:25:42.706 prog15.7[6379:903] 7
2010-11-12 15:25:42.706 prog15.7[6379:903] 8
2010-11-12 15:25:42.706 prog15.7[6379:903] 9
2010-11-12 15:25:42.707 prog15.7[6379:903] ====== Using a single NSLog
2010-11-12 15:25:42.707 prog15.7[6379:903] (
    0,
    1,
    2,
    3,
    4,
    5,
    6,
    7,
    8,
    9
)
```

（此处我们保留了所有 `NSLog` 输出，仅为了区分第一组和第二组输出在外观上的差异。）

`NSMutableArray` 方法 `array` 只是为你创建一个空的可变数组对象。数组中的元素数量未指定，数组可以随意增长。

请记住，你不能将整数等基本数据类型存储到数组等集合中。因此，我们为 `i` 的每个值（范围从 0 到 9）创建一个 `NSNumber` 对象。

`addObject:` 方法将一个对象添加到数组的末尾。在这里，你将从整数值 `i` 创建的每个 `NSNumber` 对象添加进去。

然后程序进入一个 `for` 循环，以显示数组中存储的每个数字对象。

最后，在程序 15.7 中，你将看到如何在 `NSLog` 的格式字符串中使用单个 `%@` 来一次性显示整个 `numbers` 数组。

## 注意

`NSLog` 如何知道如何显示数组中存储的对象？对于数组中的每个元素，`NSLog` 将使用该元素所属类的 `description` 方法。如果它是从 `NSObject` 继承的默认方法，你将只得到对象的类和地址，如前所述。但是，在这种情况下，你会得到一个有意义的显示——这表明 `NSNumber` 类中已实现自定义的 `description` 方法。

用于处理数组的 Foundation 类提供了许多便利。但是，在使用复杂算法操作大型数字数组的情况下，学习使用底层 C 语言提供的较低级别数组构造来执行此类任务可能更高效，无论是内存使用还是执行速度方面。有关更多信息，请参阅第 13 章中标题为“Arrays”的部分。

## 创建通讯录

让我们来看一个示例，该示例通过创建通讯录开始结合你迄今所学的大量内容。² 你的通讯录将包含地址卡。为了简单起见，你的地址卡将仅包含一个人的姓名和电子邮件地址。将此概念扩展到其他信息（例如地址和电话号码）很简单，但我们将此作为本章末尾的练习留给你。我们将创建的两个类（AddressBook 和 AddressCard 类）及其之间的关系如图 15.5 所示。

![](img/5fde706c2403471710635b881cbb8ab4_350_0.png)

## 创建地址卡

我们首先定义 AddressCard 类。你需要能够创建新地址卡、设置其姓名和电子邮件字段、检索这些字段以及打印卡片。在图形环境中，你可以使用许多方便的方法在计算机屏幕或 iOS 设备窗口上绘制卡片。但在这里，我们将坚持使用简单的控制台界面来显示地址卡。程序 15.8 显示了新 AddressCard 类的接口文件。我们暂时不会合成访问器方法；亲自编写它们可以提供宝贵的教训。

² Mac OS X 和 iOS 提供了一个完整的通讯录框架，用于处理通讯录，提供了极其强大的功能。

## 程序 15.8 接口文件 AddressCard.h

```
#import <Foundation/Foundation.h>

@interface AddressCard: NSObject
{
    NSString *name;
    NSString *email;
}

- (void) setName: (NSString *) theName;
- (void) setEmail: (NSString *) theEmail;

- (NSString *) name;
- (NSString *) email;

- (void) print;

@end
```

这很简单，程序 15.8 中的实现文件也是如此。

## 程序 15.8 实现文件 AddressCard.m

```
#import "AddressCard.h"

@implementation AddressCard

- (void) setName: (NSString *) theName
{
    name = [[NSString alloc] initWithString: theName];
}

- (void) setEmail: (NSString *) theEmail
{
    email = [[NSString alloc] initWithString: theEmail];
}

- (NSString *) name
{
    return name;
}

- (NSString *) email
{
    return email;
}

- (void) print
{
    NSLog (@"==============================");
    NSLog (@"|");
    NSLog (@" %-31s |", [name UTF8String]);
    NSLog (@"| %-31s |", [email UTF8String]);
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"| O       O");
    NSLog (@"| ------------------------------------------------");
}
@end
```

你可以让 `setName:` 和 `setEmail:` 方法使用如下方法定义将对象直接存储在各自的实例变量中：

```
-(void) setName: (NSString *) theName
{
    name = theName;
}

-(void) setEmail: (NSString *) theEmail
{
    email = theEmail;
}
```

但是，`AddressCard` 对象将不拥有其成员对象（它只会包含传递给方法的参数的引用）。我们在第 8 章“Inheritance”中讨论了对象获取所有权的动机，即 `Rectangle` 类拥有其原点对象。

以以下方式定义这两种方法也是一种错误的方法，因为 `AddressCard` 方法仍然不会拥有其名称和电子邮件对象：

```
-(void) setName: (NSString *) theName
{
    name = [NSString stringWithString: theName];
}

-(void) setEmail: (NSString *) theEmail
{
    email = [NSString stringWithString: theEmail];
}
```

在这里，这些对象由 `NSString` 类 *自动释放*。你可以通过保留它们来“留住”它们。但我们将把该讨论留到第 17 章。

> **注意**
> 
> 如果你不留住这些对象，当自动释放池被耗尽时，你可能会丢失它们。在本书中我们查看过的示例中，这发生在 `main` 的末尾。但是，一旦你开始编写 iOS 应用程序，你就会想记住，自动释放池会在每次事件循环（也称为 *运行* 循环）结束时被耗尽。




回到程序 15.8，print 方法试图以类似索引卡（Rolodex 卡，有人还记得那些吗？）的格式，为用户呈现一个地址卡的精美显示。传递给 `NSLog` 的 `->` 运算符表示在 31 个字符的字段宽度内左对齐显示 UTF8 C 字符串。这确保了地址卡的右边缘在输出中对齐。在本示例中，它仅出于美观原因使用。

有了 AddressCard 类后，你可以编写一个测试程序来创建地址卡、设置其值并显示它（参见程序 15.8）。

## Program 15.8 测试程序

```
#import "AddressCard.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jewla337@axlc.com";
    AddressCard *card1 = [[AddressCard alloc] init];

    [card1 setName: aName];
    [card1 setEmail: aEmail];

    [card1 print];

    [card1 release];
    [pool drain];

    return 0;
}
```

## Program 15.8 输出

![](img/5fde706c2403471710635b881cbb8ab4_353_0.png)

在这个程序中，这一行

```
[card1 release];
```

用于释放地址卡所使用的内存。你应该从之前的讨论中意识到，以这种方式释放 AddressCard 对象并不会同时释放你为其名称和电子邮件成员分配的内存。为了使 AddressCard 没有内存泄漏，你需要重写 dealloc 方法，以便在释放 AddressCard 对象的内存时释放这些成员。

这是 AddressCard 类的 dealloc 方法：

```
- (void) dealloc
{
    [name release];
    [email release];
    [super dealloc];
}
```

dealloc 方法必须在使用 super 销毁对象本身之前释放其自身的实例变量。这是因为对象在被释放后就不再有效。

为了使 AddressCard 没有内存泄漏，你还必须修改 setName: 和 setEmail: 方法，以释放存储在各自实例变量中的对象所使用的内存。如果有人更改卡片上的名称，你需要在用新名称替换旧名称之前，先释放旧名称所占用的相应内存。同样，对于电子邮件地址，你必须在用新地址替换之前先释放其使用的内存。

这些是新的 setName: 和 setEmail: 方法，它们确保我们有一个正确处理内存管理的类：

```
- (void) setName: (NSString *) theName
{
    if (name != theName) {
        [name release];
        name = [[NSString alloc] initWithString: theName];
    }
}
```

```
- (void) setEmail: (NSString *) theEmail
{
    if (email != theEmail) {
        [email release];
        email = [[NSString alloc] initWithString: theEmail];
    }
}
```

你可以向 nil 对象发送消息；因此，消息表达式

```
[name release];
```

和

```
[email release];
```

即使 name 或 email 之前未被设置也是可以的。if 测试的存在是为了防止有人将设置器中已经存储在实例变量中的同一个对象发送进去。该测试防止对象在 initWithString: 方法有机会使用它之前，可能被 release 方法销毁。如果传入的对象与存储的对象相同，我们根本不需要做任何工作。

## 合成的 AddressCard 方法

现在我们已经讨论了编写访问器方法 setName: 和 setEmail: 的正确方法，并且你理解了重要原则，我们可以回过头来让系统为你生成访问器方法。请考虑 AddressCard 接口文件的第二个版本：

```
#import <Foundation/Foundation.h>
@interface AddressCard: NSObject
{
    NSString *name;
    NSString *email;
}
@property (copy, nonatomic) NSString *name, *email;
-(void) print;
@end
```

这一行

```
@property (copy, nonatomic) NSString *name, *email;
```

列出了属性的 copy 和 nonatomic 特性。copy 特性表示在其设置器方法中制作实例变量的副本，就像你在编写的版本中所做的那样。默认操作是不制作副本，而是执行简单的赋值（即默认属性 assign），正如我们最近讨论的，这是一种不正确的方法。

nonatomic 特性指定 getter 方法在返回其实例变量的值之前不应保留或自动释放该实例变量。第 18 章将更详细地讨论这个主题。

程序 15.9 是新的 AddressCard 实现文件，指定访问器方法应被合成。

## Program 15.9 带有合成方法的 AddressCard.m 实现文件

```
#import "AddressCard.h"
@implementation AddressCard
@synthesize name, email;
-(void) print
{
    NSLog (@"------------------");
    NSLog (@"*");
    NSLog (@" %-31s ", [name UTF8String]);
    NSLog (@" %-31s ", [email UTF8String]);
    NSLog (@"*");
    NSLog (@"*");
    NSLog (@"*");
    NSLog (@"*");
    NSLog (@" 0 0");
    NSLog (@"------------------");
}
```

现在让我们向 AddressCard 类添加另一个方法。你可能希望用一次调用同时设置卡片的名称和电子邮件字段。为此，添加一个新方法 setName:andEmail:。新方法如下所示：

```
- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    self.name = theName;
    self.email = theEmail;
}
```

回顾一下，编写
self.name = theName;
与编写
[self setName: theName];
相同，因此使用实例变量的设置器方法。与之形成对比的是编写
name = theName;
它绕过设置器，直接将参数的值赋给实例变量。

通过依赖合成的设置器方法来设置适当的实例变量（而不是在方法内部直接设置它们），你增加了一层抽象，因此使程序对其内部数据结构稍微更独立一些。你还利用了合成属性的特性，在这种情况下，它是复制而不是赋值给实例变量。
程序 15.9 测试你的新方法。

## Program 15.9 测试程序

```
#import "AddressCard.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jewla337@axlc.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.iannino@techfitness.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];

    [card1 setName: aName andEmail: aEmail];
    [card2 setName: bName andEmail: bEmail];

    [card1 print];
    [card2 print];
    [card1 release];
    [card2 release];

    [pool drain];

    return 0;
}
```

## Program 15.9 输出

```
Julia Kochan
jewla337@axlc.com

0   0
```

```
Tony Iannino
tony.iannino@techfitness.com

0   0
```

## AddressBook 类

你的 AddressCard 类似乎工作正常。如果你想处理大量的 AddressCard 呢？将它们收集在一起是有意义的，这正是你将通过定义一个名为 AddressBook 的新类来做的事情。AddressBook 类将存储地址簿的名称和一组 AddressCard，你将把它们存储在一个数组对象中。首先，你将希望能够创建一个新地址簿、向其中添加新地址卡、查找其中有多少个条目以及列出其内容。稍后，你将希望能够搜索地址簿、删除条目、可能编辑现有条目、对其进行排序，甚至复制其内容。

让我们从一个简单的接口文件开始（参见程序 15.10）。

## Program 15.10 AddressBook.h 接口文件

```
#import <Foundation/Foundation.h>
#import "AddressCard.h"

@interface AddressBook: NSObject
{
    NSString        *bookName;
    NSMutableArray  *book;
}

-(id)   initWithName: (NSString *) name;
-(void) addCard: (AddressCard *) theCard;
-(int)  entries;
-(void) list;
-(void) dealloc;
@end
```

initWithName: 方法设置用于保存地址卡的初始数组并存储簿的名称，而 addCard: 方法将 AddressCard 添加到簿中。entries 方法报告簿中地址卡的数量，list 方法提供其全部内容的简洁列表。程序 15.10 显示了 AddressBook 类的实现文件。

## Program 15.10 AddressBook.m 实现文件

```
#import "AddressBook.h"

implementation AddressBook;

// set up the AddressBook's name and an empty book
- (id) initWithName: (NSString *) name
{
    self = [super init];
```



```objective-c
if (self) {
    bookName = [[NSString alloc] initWithString: name];
    book = [[NSMutableArray alloc] init];
}
return self;
}
```

```objective-c
- (id) init
{
    return [self initWithName: @"NoName"];
}
```

```objective-c
- (void) addCard: (AddressCard *) theCard
{
    [book addObject: theCard];
}
```

```objective-c
- (int) entries
{
    return [book count];
}
```

```objective-c
- (void) list
{
    NSLog (@"==================== Contents of: %@ ====================", bookName);
    for ( AddressCard *theCard in book )
        NSLog (@"%4-20x  %-32x", [theCard.name UTF8String],
               [theCard.email UTF8String]);
    NSLog (@"======================================================");
}
```

```objective-c
- (void) dealloc
{
    [bookName release];
    [book release];
    [super dealloc];
}
end
```

initWithName: 方法首先调用超类的 init 方法来执行其初始化。接下来，它创建一个字符串对象（使用 alloc 以便拥有它），并将其设置为作为 name 传入的地址簿名称。随后是分配和初始化一个空的可变数组，该数组存储在实例变量 book 中。

你将 initWithName: 定义为返回 id 对象，而不是 AddressBook 对象。如果 AddressBook 被子类化，则 initWithName: 消息的接收者（因此也是返回值）不是 AddressBook 对象；其类型是子类的类型。出于这个原因，你将返回类型定义为通用对象类型。

还要注意，在 `initWithName:` 中，你通过使用 `alloc` 来获取 `bookName` 和 `book` 实例变量的所有权。例如，如果你使用 `NSMutableArray` 的 array 方法为 `book` 创建数组，如 `book = [NSMutableArray array];`，你仍然不是 `book` 数组的所有者；它会被自动释放，你需要 retain 它才能持有它（再次，第 17 章会更详细地讨论）。

这里我们重写 `init` 方法，以确保如果有人先执行 `alloc` 然后执行 `init`，他们的地址簿仍能正确设置，只是默认名称为“无名”。因此，这里的 `initWithName:` 方法是我们的指定初始化器，我们希望确保 `init` 使用它。

`addCard:` 方法将作为其参数给出的 `AddressCard` 对象添加到地址簿中。

`count` 方法返回数组中的元素数量。`entries` 方法使用此功能来返回存储在地址簿中的地址卡片数量。

## 快速枚举

`list` 方法中的 for 循环展示了你之前未见过的一种结构：

```
for ( AddressCard *theCard in book )
    NSLog (@"%@ %@ %@", [theCard.name UTF8String],
        [theCard.email UTF8String]);
```

这使用了一种称为 _快速枚举_ 的技术来遍历 book 数组中的每个元素。语法很简单：你定义一个变量来依次保存数组中的每个元素（`AddressCard *theCard`）。随后跟上关键字 `in`，然后列出数组的名称。当 `for` 循环执行时，它将数组的第一个元素赋给指定变量，然后执行循环体。接着它将数组的第二个元素赋给变量，并再次执行循环体。此过程按顺序继续，直到数组的所有元素都已赋给变量，并且每个元素的循环体都已执行。

请注意，如果 `theCard` 之前已定义为 `AddressCard` 对象，那么 `for` 循环会简单地变成这样：

```
for ( theCard in book )
    ...
```

程序 15.10 是你新 `AddressBook` 类的测试程序。

## 程序 15.10 测试程序

```
#import "AddressBook.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

NSString *aName = @"Julia Kochan";
NSString *aEmail = @"jwolfe37@mac.com";
NSString *bName = @"Tony Iannino";
NSString *bEmail = @"tony@iannino-techfitness.com";
NSString *cName = @"Stephen Kochan";
NSString *cEmail = @"steve@classroomM.com";
NSString *dName = @"Jamie Baker";
NSString *dEmail = @"baker@classroomM.com";
AddressCard *card1 = [[AddressCard alloc] init];
AddressCard *card2 = [[AddressCard alloc] init];
AddressCard *card3 = [[AddressCard alloc] init];
AddressCard *card4 = [[AddressCard alloc] init];
// Set up a new address book
AddressBook *myBook = [[AddressBook alloc]
initWithName: @"Linda's Address Book"];
NSLog (@"Entries in address book after creation: %i",
[myBook entries]);
// Now set up four address cards
[card1 setName: aName andEmail: aEmail];
[card2 setName: bName andEmail: bEmail];
[card3 setName: cName andEmail: cEmail];
[card4 setName: dName andEmail: dEmail];
// Add the cards to the address book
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
========== Contents of: Linda's Address Book ==========
Julia Kochan	julia3@mactech.com
Tony Iannino	iannino@techfitness.com
Stephen Kochan	steve@classroomM.com
Jamie Baker	jbaker@classroomM.com
========================================================
```

该程序创建一个名为 Linda's Address Book 的新地址簿，然后设置四张地址卡片。随后使用 addCard: 方法将这四张卡片添加到地址簿中，并使用 list 方法列出并验证地址簿的内容。

## 在地址簿中查找某人

当你拥有一个大型地址簿时，每次想要查找某人时都不希望列出其完整内容。因此，添加一个方法来为你完成这项工作是合理的。我们将该方法命名为 lookup:，并让它以要查找的名称作为参数。该方法将在地址簿中搜索匹配项（不区分大小写），如果找到，则返回匹配的条目。如果名称不在电话簿中，则让它返回 nil。

这是我们的新 lookup 方法：

```
// lookup address card by name -- assumes an exact match
- (AddressCard *) lookup: (NSString *) theName
{
    for ( AddressCard *nextCard in book )
        if ( [nextCard.name caseInsensitiveCompare: theName] == NSOrderedSame )
            return nextCard;
    return nil;
}
```

如果你将此方法的声明放在接口文件中，定义放在实现文件中，就可以编写一个测试程序来试用你的新方法。程序 15.11 展示了这样的程序，紧随其后的是其输出。

## 程序 15.11 测试程序

```
#import "AddressBook.h"
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

NSString *aName = @"Julia Kochan";
NSString *aEmail = @"jjuliej317@aol.com";
NSString *tName = @"Tony Iannino";
NSString *tEmail = @"tony.iannino@techfitness.com";
NSString *sName = @"Stephen Kochan";
NSString *sEmail = @"steve@classroomM.com";
NSString *jName = @"Jamie Baker";
NSString *dName = @"jbaker@classroomM.com";
AddressCard *card1 = [[AddressCard alloc] init];
AddressCard *card2 = [[AddressCard alloc] init];
AddressCard *card3 = [[AddressCard alloc] init];
AddressCard *card4 = [[AddressCard alloc] init];

AddressBook *myBook;
myBook = [[AddressBook alloc] initWithName: @"Linda's Address Book"];

// Now set up four address cards

[card1 setName: aName andEmail: aEmail];
[card2 setName: bName andEmail: bEmail];
[card3 setName: cName andEmail: cEmail];
[card4 setName: dName andEmail: dEmail];

// Add some cards to the address book

[myBook addCard: card1];
[myBook addCard: card2];
[myBook addCard: card3];
[myBook addCard: card4];

// Look up a person by name

NSLog (@"Stephen Kochan:");
myCard = [myBook lookup: @"stephen kochan"];

if (myCard == nil)
    [myCard print];
else
    NSLog (@"Not found!");

// Try another lookup

NSLog (@"Haibo Zhang:");
myCard = [myBook lookup: @"Haibo Zhang"];

if (myCard == nil)
    [myCard print];
else
    NSLog (@"Not found!");

NSLog (@"");
[card1 release];
[card2 release];
[card3 release];
```



[card4 release];
[myBook release];
[pool drain];
return 0;
}

## 程序 15.11 输出

```
Lookup: Stephen Kochan
--------------------------------
Stephen Kochan
steve@ClassroomM.com

0      0
--------------------------------
Lookup: Haibo Zhang
Not found!
```

当查找方法在地址簿中找到 Stephen Kochan（利用了进行不区分大小写的匹配这一事实）时，该方法通过执行 return 语句立即返回了匹配的卡片，该语句终止循环并返回 nextCard 的值。然后将该匹配卡片交给 AddressCard 的 print 方法进行显示。在第二次查找的情况下，未找到名为 Haibo Zhang 的人。

此查找方法非常原始，因为它需要查找整个名称的精确匹配。更好的方法应执行部分匹配并能够处理多个匹配。例如，消息表达式

```
[myBook lookup: @"steve"];
```

可能匹配“Steve Kochan”、“Fred Stevens”和“steve levy”的条目。因为可能存在多个匹配，一个好的方法可能是创建一个包含所有匹配项的数组并将该数组返回给方法调用者（参见本章末尾的练习 2），如下所示：

```
matches = [myBook lookup: @"steve"];
```

## 从通讯录中删除某人

没有能够添加条目的地址簿管理器如果不具备删除条目的功能，就不算完整。你可以创建一个 removeCard: 方法来从地址簿中删除特定的 AddressCard。另一种可能性是创建一个 remove: 方法，根据姓名删除某人（参见本章末尾的练习 6）。

由于你对接口文件做了一些更改，程序 15.12 再次显示了它，其中包含新的 removeCard: 方法。其后是新方法的实现。

## 程序 15.12 AddressBook.h 接口文件

```
#import "AddressBook.h"

@interface AddressBook: NSObject
{
    NSString    *bookName;
    NSMutableArray  *book;
}

- (id) initWithName: (NSString *) name;
- (void) addCard: (AddressCard *) theCard;
- (void) removeCard: (AddressCard *) theCard;

- (AddressCard *) lookup: (NSString *) theName;
- (int) entries;
- (void) list;

@end
```

以下是新的 removeCard: 方法：

```
- (void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}
```

就被视为相同对象的目的而言，我们使用的是完全相同对象的概念，即内存中位置相同的对象。因此，removeObjectIdenticalTo: 方法并 _不_ 认为两个包含相同信息但位于内存不同位置的地址卡是相同的（例如，如果你复制了一个 AddressCard，就可能发生这种情况）。

顺便说一句，removeObjectIdenticalTo: 方法会删除所有与其参数相同的对象。但是，只有当你的数组中存在同一对象的多个实例时，这才是一个问题。

你可以采用更复杂的方法来处理相等对象，即使用 removeObject: 方法，然后编写自己的 isEqual: 方法来测试两个对象是否相等。如果你使用 removeObject:，系统会自动为数组中的每个元素调用 isEqual: 方法，并向其提供两个要比较的元素。在这种情况下，因为你的地址簿包含 AddressCard 对象作为其元素，你必须向 _那个_ 类添加一个 isEqual: 方法（你将覆盖该类从 NSObject 继承的方法）。然后该方法可以自行决定如何确定相等性。比较两个对应的姓名和电子邮件是有意义的。如果两者都相等，你可以从方法中返回 YES；否则，你可以返回 NO。你的方法可能如下所示：

```
- (BOOL) isEqual: (AddressCard *) theCard
{
    if ([name isEqualToString: theCard.name] == YES &&
        [email isEqualToString: theCard.email] == YES)
        return YES;
    else
        return NO;
}
```

请注意，其他 NSArray 方法，例如 containsObject: 和 indexOfObject:，也依赖于这种 isEqual: 策略来确定两个对象是否被视为相等。程序 15.12 测试了新的 removeCard: 方法。

## 程序 15.12 测试程序

```
#import "AddressBook.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jk@whizbangwiz.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.iannino@techfitness.com";
    NSString *cName = @"Stephen Kochan";
    NSString *cEmail = @"steve@classroomM.com";
    NSString *dName = @"Jamie Baker";
    NSString *dEmail = @"bakersclassroomM.com";
    NSString *eEmail = @"bakersclassroomM.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];

    AddressBook *myBook = [[AddressBook alloc] initWithName: @"Linda's Address Book"];

    AddressCard *myCard;

    // Now set up four address cards

    [card1 setName: aName andEmail: aEmail];
    [card2 setName: bName andEmail: bEmail];
    [card3 setName: cName andEmail: cEmail];
    [card4 setName: dName andEmail: dEmail];

    // Add some cards to the address book
    [myBook addCard: card1];
    [myBook addCard: card2];
    [myBook addCard: card3];
    [myBook addCard: card4];

    // Look up a person by name

    NSLog (@"Lookup: Stephen Kochan");
    myCard = [myBook lookup: @"Stephen Kochan"];

    if (myCard != nil)
        [myCard print];
    else
        NSLog (@"Not found!");

    // Now remove the entry from the phone book

    [myBook removeCard: myCard]; // verify it's gone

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

```
Lookup: Stephen Kochan
----------------------------------------
Stephen Kochan
steve@classroomM.com

0   0
----------------------------------------
```

### 琳达的通讯录内容

| 姓名 | 邮箱 |
|------|------|
| Julia Kochan | jewelj337@mac.com |
| Tony Iannino | tony_iannino@techfitness.com |
| Jamie Baker | jbaker@classroomM.com |

在通讯录中查找 Stephen Kochan 并验证他确实存在后，你将生成的 AddressCard 传递给新的 removeCard: 方法进行删除。地址簿的最终列表验证了删除操作。

## 对数组进行排序

如果你的地址簿包含大量条目，按字母顺序排列可能会很方便。你可以通过向 AddressBook 类添加一个 sort 方法，并利用名为 sortUsingSelector: 的 NSMutableArray 方法来轻松实现这一点。该方法将一个选择器作为其参数，sortUsingSelector: 方法使用该选择器来比较两个元素。数组可以包含任何类型的对象，因此实现通用排序方法的唯一方法是让你来决定数组中的元素是否按顺序排列。为此，你必须添加一个方法来比较数组中的两个元素。该方法返回的结果必须是 NSComparisonResult 类型。如果你希望排序方法将第一个元素放在数组中的第二个元素之前，则应返回 NSOrderedAscending；如果两个元素被视为相等，则应返回 NSOrderedSame；如果第一个元素应在排序后的数组中位于第二个元素之后，则应返回 NSOrderedDescending。

```
-(void) sort
{
    [book sortUsingSelector: @selector(compareNames:)];
}
```

如你在第 9 章“多态、动态类型和动态绑定”中所学，表达式

```
@selector (compareNames:);
```

会从指定的方法名称创建一个类型为 SEL 的选择器；这就是 sortUsingSelector: 方法用来比较数组中两个元素的方法。当需要进行此类比较时，它会调用指定的方法，将消息发送到数组中的第一个元素（接收器），以便与其参数进行比较。返回值应为 NSComparisonResult 类型，如前所述。

因为你的地址簿的元素是 AddressCard 对象，所以比较方法必须添加到 AddressCard 类中（确保你完全理解这一点）。你必须返回 AddressCard 类并向其添加一个 compareNames: 方法。如下所示：

```
// Compare the two names from the specified address cards
-(NSComparisonResult) compareNames: (id) element
{
    return [name compare: [element name]];
}
```

> 一个名为 sortUsingFunction:context: 的方法允许你使用函数而不是方法来执行比较。





## 程序 15.13 测试程序

由于你正在对地址簿中的两个名称进行字符串比较，你可以使用 NSString compare: 方法来完成这项工作。

如果你将 sort 方法添加到 AddressBook 类，并将 compareNames: 方法添加到 AddressCard 类，你就可以编写一个测试程序来测试它（参见程序 15.13）。

```
#import "AddressBook.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"julia317@aol.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.Iannino@techfitness.com";
    NSString *cName = @"Joe Carpenter";
    NSString *cEmail = @"steve@classroomM.com";
    NSString *dName = @"James Baker";
    NSString *dEmail = @"jbaker@classroomM.com";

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

## 程序 15.13 输出

```
============ Contents of: Linda's Address Book ============
Julia Kochan    julia317@aol.com
Tony Iannino    tony.iannino@techfitness.com
Joe Carpenter   steve@classroomM.com
James Baker     jbaker@classroomM.com
===========================================================

============ Contents of: Linda's Address Book ============
James Baker     jbaker@classroomM.com
Julia Kochan    julia317@aol.com
Joe Carpenter   steve@classroomM.com
Tony Iannino    tony.iannino@techfitness.com
===========================================================
```

请注意，排序是升序排列。但是，你可以通过修改 AddressCard 类中的 compareNames: 方法来轻松执行降序排列，以反转返回值的含义。

## 使用块进行排序

NSArray 和 NSMutableArray 类中有排序方法，它们以块作为参数来比较数组中的元素，而不是使用选择器。

NSArray 方法的一般格式如下：

```
-(NSArray *) sortedArrayUsingComparator: (NSComparator) block
```

而原地排序的 NSMutableArray 方法的格式如下：

```
-(void) sortUsingComparator: (NSComparator) block
```

NSComparator 在某个系统头文件中定义为如下的 typedef：

```
typedef NSComparisonResult (^NSComparator)(id obj1, id obj2);
```

用自然语言描述，它表示 NSComparator 是一个以两个对象作为参数并返回 NSComparisonResult 类型值的块。由于该方法使用块，对大型数组进行排序可能运行得更快。因此，出于这个原因，请考虑在你的应用程序中使用它。

因此，块将要比较的两个对象作为其参数，并预期返回一个指示器，指示第一个对象应被视为小于、等于或大于第二个对象。这与数组排序方法的非块版本调用的方法一致。

我们作为 sortUsingComparator: 方法参数提供的块可以直接调用我们的 compareNames: 方法来比较地址卡，如下所示：

```
- (void) sort
{
    [book sortUsingComparator:
    ^(id obj1, id obj2) {
        return [obj1 compareNames: obj2];
    }];
}
```

这可以工作，但仔细想想，它根本不会带来任何性能改进，因为我们指定的块调用的 compareNames: 方法与 sortUsingSelector: 方法调用的相同。因此，更好的方法是在块内部完成所有工作；这可能有助于加快速度：

```
- (void) sort
{
    [book sortUsingComparator:
    ^(id obj1, id obj2) {
        return [obj1.name compare: obj2.name];
    }];
}
```

回到程序 15.13，将 AddressBook 的 sort 方法替换为我们刚刚开发的方法。验证程序仍然运行并正确排序你的地址簿。块版本 sort 方法的一个好处是，你不需要向被比较对象的类添加比较方法。那就是 AddressCard 类，你还记得我们在那里放置了之前版本 sort 方法所使用的 compareNames: 方法。

另一个好处是，如果你决定更改地址卡的比较方式，可以直接在 sort 方法中进行更改，这意味着你不需要修改 AddressCard 类。

有超过 50 个方法可用于处理数组对象。表 15.4 和 15.5 分别列出了一些用于处理不可变数组和可变数组的常用方法。由于 NSMutableArray 是 NSArray 的子类，前者继承了后者的方法。

在表 15.4 和 15.5 中，obj、obj1 和 obj2 是任意对象；i 是表示数组中有效索引号的 NSUInteger 整数；selector 是类型为 SEL 的选择器；size 是 NSUInteger 整数。

## 表 15.4 常用 NSArray 方法

| 方法 | 描述 |
| :--- | :--- |
| `+ (id) arrayWithObjects: obj1, obj2, ... nil` | 使用 obj1、obj2、... 作为其元素创建一个新数组 |
| `- (BOOL) containsObject: obj` | 确定数组是否包含 obj（使用 isEqual: 方法） |
| `- (NSUInteger) count` | 指示数组中的元素数量 |
| `- (NSUInteger) indexOfObject: obj` | 指定包含 obj 的第一个元素的索引号（使用 isEqual: 方法） |
| `- (NSUInteger) indexOfObjectPassingTest: BOOL(^)(id obj, NSUInteger idx, BOOL *stop) block` | 将每个对象 obj（带有索引号 idx）传递给块 block，如果 obj 通过测试则应返回 YES，否则返回 NO。将 stop 指向的变量设置为 YES 以结束处理。 |
| `- (id) lastObject` | 返回数组中的最后一个对象 |
| `- (id) objectAtIndex: i` | 指示存储在元素 i 中的对象 |
| `- (void) makeObjectsPerformSelector: (SEL) selector` | 将 selector 指示的消息发送到数组的每个元素 |
| `- (void) enumerateObjectsUsingBlock: void (^)(id obj, NSUInteger idx, BOOL *stop) block` | 为数组中的每个元素执行块，传入数组对象 obj 及其索引号 idx。处理将持续到所有元素都已枚举或 stop 指向的变量设置为 YES。 |
| `- (NSArray *) sortedArrayUsingSelector: (SEL) selector` | 根据 selector 指定的比较方法对数组进行排序 |
| `- (NSArray *) sortedArrayUsingComparator: (NSComparator) block` | 根据块 block 执行的比较对数组进行排序 |
| `- (BOOL) writeToFile: atomically: (BOOL) flag` | 将数组写入指定文件，如果 flag 为 YES，则先创建一个临时文件 |

## 表 15.5 常用 NSMutableArray 方法

| 方法 | 描述 |
| :--- | :--- |
| `+ (id) array` | 创建一个空数组 |
| `+ (id) arrayWithCapacity: size` | 创建具有指定初始大小的数组 |
| `- (id) initWithCapacity: size` | 用指定的初始大小初始化新分配的数组 |
| `- (void) addObject: obj` | 将 obj 添加到数组末尾 |
| `- (void) insertObject: obj atIndex: i` | 将 obj 插入数组的元素 i 中 |
| `- (void) replaceObjectAtIndex: i withObject: obj` | 用 obj 替换数组的元素 i |
| `- (void) removeObject: obj` | 从数组中删除 obj 的所有出现 |
| `- (void) removeObjectAtIndex: i` | 从数组中删除元素 i，并将元素 i+1 到末尾的元素向下移动 |
| `- (void) sortUsingSelector: (SEL) selector` | 根据 selector 指示的比较方法对数组进行排序 |
| `- (void) sortUsingComparator: (NSComparator) block` | 根据块 block 执行的比较对数组进行排序 |

## NSValue 类

正如我们所见，像数组这样的 Foundation 集合只能存储对象。这意味着你不能在其中存储像 `int` 这样的基本数据类型。为了解决这个问题，你可以创建 `NSNumber` 对象的数组，而不是 `int` 的数组。

在开始开发 iOS 应用程序时，你会想在集合中存储其他类型。这些类型是结构体，是 C 语言的派生数据类型，而不是对象。例如，你将使用 `CGPoint`（一个 typedef 名称）来定义应用程序中的 (x, y) 坐标。例如，这就是你指定矩形原点的方式。事实上，矩形是 `CGRect` 类型，它本身是一个包含两个其他结构体的结构体：一个定义矩形原点的 `CGPoint` 结构体，以及一个定义宽度和高度的 `CGSize` 结构体。

此次讨论的要点是让你注意到，这些是你可能想要存储在集合中的结构体。你不能直接这样做。`NSValue` 类来解围，允许将这些结构体之一转换为对象，从而允许你将其存储在集合中。将结构体等数据类型转换为对象的过程有时称为 *包装*。正如你所料，将对象提取其底层数据类型的逆过程通常称为 *解包*。

表 15.6 显示了一些用于将 C 数据类型转换为对象的包装器方法以及相应的逆方法来解包对象。有关更多信息，请查看 `NSValue` 类的文档。





| 定义的数据类型 | 描述 | 包装方法 | 解包方法 |
|---|---|---|---|
| CGPoint | 由 x 和 y 值组成的点 | valueWithPoint: | pointValue |
| CGSize | 由宽度和高度组成的大小 | valueWithSize: | sizeValue |
| CGRect | 由原点和大小组成的矩形 | valueWithRect: | rectValue |
| NSRange | 描述位置和大小的范围 | valueWithRange: | rangeValue |

下面是一个代码片段，它获取一个 CGPoint 结构体并将其添加到名为 touchPoints 的可变数组中：

```
CGPoint myPoint;
NSValue *pointObj;
NSMutableArray *touchPoints = [NSMutableArray array];
...
myPoint.x = 100; // set the point to (100, 200)
myPoint.y = 200;
...
pointObj = [NSValue valueWithPoint: myPoint]; // make it an object
[touchPoints addObject: pointObj];
```

请务必意识到这样做的必要性。由于 myPoint 是一个结构体，你无法将其直接存储在 touchPoints 数组中。因此，你必须先将其转换为对象。我们使用 valueWithPoint: 方法来完成此操作。

如果你随后想要从 touchPoints 数组中获取最后一个点并将其转换回 CGPoint 结构体，这一行就能搞定：

```
myPoint = [(touchPoints lastObject) pointValue];
```

## 字典对象

字典是由键-对象对组成的数据集合。就像你在字典中查找单词定义一样，你可以通过键从 Objective-C 字典中获取值（对象）。字典中的键必须是唯一的，它们可以是任何对象类型，尽管通常是字符串。与键关联的值也可以是任何对象类型，但不能是 nil。

字典可以是可变的或不可变的；可变字典可以动态添加和删除条目。字典可以根据特定键进行搜索，其内容可以被枚举。程序 15.14 设置了一个可变字典，用作 Objective-C 术语的术语表，并填充了前三个条目。

### 程序 15.14

```
#import <Foundation/Foundation.h>
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *glossary = [NSMutableDictionary dictionary];

    // Store three entries in the glossary
    [glossary setObject: @"A class defined so other classes can inherit from it"
                     forKey: @"abstract class" ];
    [glossary setObject: @"To implement all the methods defined in a protocol"
                     forKey: @"adopt" ];
    [glossary setObject: @"Storing an object for later use"
                     forKey: @"archiving" ];
    // Retrieve and display them
    NSLog (@"abstract class: %@", [glossary objectForKey: @"abstract class"]);
    NSLog (@"adopt: %@", [glossary objectForKey: @"adopt"]);
    NSLog (@"archiving: %@", [glossary objectForKey: @"archiving"]);
    [pool drain];
    return 0;
}
```

### 程序 15.14 输出

abstract class: 供其他类继承的类定义
adopt: 实现协议中定义的所有方法
archiving: 存储对象以供以后使用

### 表达式

[NSMutableDictionary dictionary]
创建一个空的可变字典。你可以使用 setObject:forKey: 方法向字典中添加键-值对。构建字典后，你可以使用 objectForKey: 方法检索给定键的值。程序 15.14 展示了如何检索和显示术语表中的三个条目。在更实际的应用中，用户会输入要定义的单词，程序会在术语表中搜索其定义。

### 枚举字典

程序 15.15 说明了如何使用 dictionaryWithObjectsAndKeys: 方法定义带有初始键-值对的字典。将创建一个不可变字典，程序还展示了如何使用快速枚举循环一次按一个键从字典中检索每个元素。与数组对象不同，字典对象是无序的，因此放入字典中的第一个键-对象对在枚举字典时可能不是首先提取的键。

### 程序 15.15

```
#import <Foundation/Foundation.h>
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
     nil
    ];

    // Print all key-value pairs from the dictionary
    for ( NSString *key in glossary )
        NSLog (@"%@: %@", key, [glossary objectForKey: key]);
    [pool drain];
    return 0;
}
```

### 程序 15.15 输出

```
abstract class: A class defined so other classes can inherit from it
adopt: To implement all the methods defined in a protocol
archiving: Storing an object for later use
```

dictionaryWithObjectsAndKeys: 的参数是对象-键对列表（是的，顺序就是这样），每个对之间用逗号分隔。列表必须以特殊的 nil 对象结束。

程序创建字典后，会设置一个循环来枚举其内容。如所述，键会按顺序从字典中检索，没有特定顺序。

如果你想按字母顺序显示字典的内容，可以先从字典中检索所有键，对其进行排序，然后按排序后的键顺序依次从字典中检索所有值。你可以先使用 NSDictionary 的 allKeys 方法将字典中的所有键提取到数组中，然后对该数组进行排序。接下来，你可以枚举排序后的键数组并从字典中检索相应的值。例如，假设你有一个名为 states 的字典，其中包含美国州名作为键，其对应的首府作为值。下面是一个代码片段，它将按字母顺序显示每个州名及其对应的首府：

```
NSArray *keys = [states allKeys];
keys = [keys sortedArrayUsingComparator:
^(id obj1, id obj2) {
    return [obj1 compare: obj2];
}];
for (NSString *aState in keys)
    NSLog (@"State: %@ Capital: %@", aState, [states objectForKey: aState]);
```

这里我们刚刚展示了字典的一些基本操作。表 15.7 和 15.8 分别总结了用于处理不可变字典和可变字典的一些更常用方法。因为 `NSMutableDictionary` 是 `NSDictionary` 的子集，所以它继承了其方法。

在表 15.7 和 15.8 中，`key`、`key1`、`key2`、`obj`、`obj1` 和 `obj2` 是任意对象，而 `size` 是一个 `NSUInteger` 无符号整数。

### 表 15.7 常用 NSDictionary 方法

| 方法 | 描述 |
|---|---|
| + (id) dictionaryWithObjectsAndKeys: obj1, key1, obj2, key2, ..., nil | 使用键-对象对 (key1, obj1), (key2, obj2), ... 创建字典 |
| - (id) initWithObjectsAndKeys: obj1, key1, obj2, key2, ..., nil | 使用键-对象对 (key1, obj1), (key2, obj2), ... 初始化新分配的字典 |
| - (NSArray *) allKeys | 返回包含字典中所有键的数组 |
| - (NSUInteger) count | 返回字典中的条目数 |
| - (NSEnumerator *) keyEnumerator | 返回字典中所有键的 NSEnumerator 对象 |
| - (NSArray *) keysSortedByValueUsingSelector: (SEL) selector | 返回字典中按比较方法 selector 排序的对应值的键数组 |
| - (NSEnumerator *) objectEnumerator | 返回字典中所有值的 NSEnumerator 对象 |
| - (id) objectForKey: key | 返回指定键的对象 |

### 表 15.8 常用 NSMutableDictionary 方法

| 方法 | 描述 |
|---|---|
| + (id) dictionaryWithCapacity: size | 创建具有初始指定大小的可变字典 |
| - (id) initWithCapacity: size | 将新分配的字典初始化为初始指定大小 |
| - (void) removeAllObjects | 从字典中删除所有条目 |
| - (void) removeObjectForKey: key | 从字典中删除指定键的条目 |
| - (void) setObject: obj forKey: key | 将 obj 添加到字典中以供键 key 使用，如果键已存在则替换值 |





## 集合对象

集合是唯一对象的集合，可以是可变的或不可变的。操作包括搜索、添加和删除成员（可变集）；比较两个集；以及查找两个集的交集和并集。

在本节中，我们将快速了解三个集合类：NSSet、NSMutableSet 和 NSIndexSet。我们还会顺便提及 NSCountedSet 类，以便你知道何时可能需要或想要使用该集合。

程序 15.16 展示了集合的一些基本操作。假设你想在程序执行期间多次显示集合的内容。因此，你决定创建一个名为 printing 的新方法。你通过创建一个名为 Printing 的新类别，将 print 方法添加到 NSSet 类。NSMutableSet 是 NSSet 的子类，因此可变集也可以使用新的 print 方法。

## 程序 15.16

```
#import <Foundation/Foundation.h>

// Create an integer object
#define INTOBJ(v) [NSNumber numberWithInteger: v]

// Add a print method to NSSet with the Printing category
@interface NSSet (Printing)
- (void) print;
@end

@implementation NSSet (Printing)
- (void) print {
    printf ("{");

    for (NSNumber *element in self)
        printf (" %li ", (long) [element integerValue]);

    printf ("}\n");
}
@end

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSMutableSet *set1 = [NSMutableSet setWithObjects:
                          INTOBJ(1), INTOBJ(3), INTOBJ(5), INTOBJ(10), nil];
    NSSet *set2 = [NSSet setWithObjects: INTOBJ(7), INTOBJ(10), nil];
    NSSet *set3 = [NSSet setWithObjects: INTOBJ(3), INTOBJ(5), nil];

    NSSet *set1 = [NSSet setWithObjects:
                   INTOBJ(12), INTOBJ(200), INTOBJ(3), nil];

    NSLog(@"set1: ");
    [set1 print];
    NSLog(@"set2: ");
    [set2 print];

    // Equality test
    if ( [set1 isEqualToSet: set2] == YES )
        NSLog(@"set1 equals set2");
    else
        NSLog(@"set1 is not equal to set2");

    // Membership test
    if ( [set1 containsObject: INTOBJ(10)] == YES )
        NSLog(@"set1 contains 10");
    else
        NSLog(@"set1 does not contain 10");

    if ( [set2 containsObject: INTOBJ(10)] == YES )
        NSLog(@"set2 contains 10");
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
    [set1 unionSet: set3];
    NSLog(@"set1 union set3: ");
    [set1 print];

    [pool drain];
    return 0;
}
```

## 程序 15.16 输出

```
set1:
{ 3 10 1 5 }
set2:
{ 100 3 -5 }
set1 is not equal to set2
set1 contains 10
set2 does not contain 10
set1 after adding 4 and removing 10:
{ 3 1 5 4 }
set1 intersect set2:
{ 1 3 }
set1 union set3:
{ 12 3 5 200 }
```

print 方法使用之前描述的快速枚举技术从集合中检索每个元素。你还定义了一个名为 `INTOBJ` 的宏，用于从整数值创建对象。这使你能够使程序更简洁，并节省一些不必要的输入。当然，你的 `print` 方法并不那么通用，因为它仅适用于包含整数成员的集合。但这里很好地提醒了如何通过类别向类添加方法。（请注意，C 库的 `print` 例程在 `print` 方法中用于将每个集合的元素显示在单行上。）

`setWithObjects:` 从以 `nil` 结尾的对象列表创建一个新集合。创建三个集合后，程序使用你的新 `print` 方法显示前两个。然后 `isEqualToSet:` 方法测试 `set1` 是否等于 `set2`——不相等。

`containsObject:` 方法首先检查整数 1 是否在 `set1` 中，然后检查是否在 `set2` 中。该方法返回的布尔值验证它在第一个集合中，而不是第二个集合中。

接下来，程序使用 `addObject:` 和 `removeObject:` 方法分别向 `set1` 添加和删除 4 和 10。显示集合的内容验证了操作是否成功。

你可以使用 `intersect:` 和 `union:` 方法计算两个集合的交集和并集。在这两种情况下，操作的结果都会替换消息的接收者。

Foundation 框架还提供一个名为 `NSCountedSet` 的类。这些集合可以表示同一对象的多次出现；但是，对象在集合中多次出现，而是维护一个出现次数的计数。因此，第一次将对象添加到集合时，其计数为 1。随后再次将对象添加到集合会递增计数，而从集合中删除对象会递减计数。如果计数达到零，则实际对象本身会从集合中删除。`countForObject:` 检索集合中指定对象的计数。

计数集合的一个应用可能是单词计数器应用程序。每次在某些文本中找到单词时，都可以将其添加到计数集合中。当文本扫描完成后，可以从集合中检索每个单词及其计数，该计数指示单词在文本中出现的次数。

我们刚刚展示了集合的一些基本操作。表 15.9 和 15.10 分别总结了用于处理不可变集合和可变集合的常用方法。因为 `NSMutableSet` 是 `NSSet` 的子类，所以它继承其方法。

在表 15.9 和 15.10 中，`obj1`、`obj2` 和 `obj2` 是任意对象；`nset` 是 `NSSet` 或 `NSMutableSet` 对象；`size` 是 `NSUInteger` 整数。

- 更通用的方法可以调用每个对象的 `description` 方法来显示集合的每个成员。这样可以让包含任何类型对象的集合以可读格式显示。还要注意，你可以使用单次 `NSLog` 调用显示任何集合的内容，使用“打印对象”格式字符 "@"。

| 方法 | 描述 |
| :--- | :--- |
| + (id) setWithObjects: obj1, obj2, ..., nil | 从对象列表创建一个新集合 |
| - (id) anyObject | 从集合中返回任意对象 |
| - (id) initWithObjects: obj1, obj2, ..., nil | 使用对象列表初始化新分配的集合 |
| - (NSUInteger) count | 返回集合中的成员数量 |
| - (BOOL) containsObject: obj | 确定集合是否包含 obj |
| - (BOOL) member: obj | 确定集合是否包含 obj（使用 isEqual: 方法） |
| - (NSEnumerator *) objectEnumerator | 返回集合中所有对象的 NSEnumerator 对象 |
| - (BOOL) isSubsetOfSet: nsset | 确定接收者的每个成员是否都存在于 nsset 中 |
| - (BOOL) intersectsSet: nsset | 确定接收者的至少一个成员是否出现在 nsset 中 |
| - (BOOL) isEqualToSet: nsset | 确定两个集合是否相等 |

| 方法 | 描述 |
| :--- | :--- |
| + (id) setWithCapacity: size | 创建一个具有初始容量的新集合，用于存储 size 个成员 |
| - (id) initWithCapacity: size | 将新分配的集合的初始容量设置为 size 个成员 |
| - (void) addObject: obj | 将 obj 添加到集合 |
| - (void) removeObject: obj | 从集合中删除 obj |
| - (void) removeAllObjects | 删除接收者的所有成员 |
| - (void) unionSet: nsset | 将 nsset 的每个成员添加到接收者 |
| - (void) minusSet: nsset | 从接收者中删除 nsset 的所有成员 |
| - (void) intersectSet: nsset | 删除接收者中不在 nsset 中的所有成员 |

## NSIndexSet

让我们看看另一种类型的集合：NSIndexSet。此类用于存储指向其他数据结构（通常是数组）的有序索引。例如，你可以使用此类从对象数组中高效生成索引号列表，其中每个对象都满足你指定的某些条件。你会想要注意，NSIndexSet 类没有可变版本。





以`NSArray`方法`indexOfObjectsPassingTest:`为例，它接受一个块作为其参数。该块会针对数组中的每个元素执行，传入数组元素、索引号以及指向`BOOL`变量的`pointer`。块中的代码大概会将元素与某些标准进行测试，如果数组元素满足标准则返回`YES`，否则返回`NO`。即使方法返回`YES`，该方法也会继续处理数组中的下一个元素，直到所有元素都被处理完毕。你可以随时通过将`BOOL`指针引用的值设置为`YES`来停止处理。（有关指针的讨论，请回顾第13章。）

如果`indexOfObjectsPassingTest:`找到匹配项（意味着你的块至少有一次返回了`YES`），它将返回集合中最低的匹配索引。否则，如果未找到匹配项，它将返回`NSNotFound`。以下是我们`AddressBook`类中`lookup:`方法的修改版本。

```
- (AddressCard *) lookup: (NSString *) theName
{
    NSUInteger result = [book indexOfObjectsPassingTest:
                         ^ (id obj, NSUInteger idx, BOOL *stop)
                         {
                             if ([(obj) name caseInsensitiveCompare: theName] ==
                                 NSOrderedSame) {
                                 *stop = YES;     // found a match, one is enough
                                 return YES;
                             }
                             else
                                 return NO;     // keep looking
                         }];

    // See if we found a match

    if (result != NSNotFound)   // there should only be one element
        return [book objectAtIndex: result];
    else
        return nil;
}
```

如果你想从数组中查找所有匹配项，可以在块内的数组中存储每个匹配项，并且永远不要将`stop`指针设置为`YES`。这样，`indexOfObjectsPassingTest:`方法就会检查数组中的所有元素。这样的方法可能如下所示：

```
- (NSMutableArray *) lookupAll: (NSString *) theName
{
    NSMutableArray *matches = [NSMutableArray array];

    NSIndexSet *result = [book indexOfObjectsPassingTest:
                          ^ (id obj, NSUInteger idx, BOOL *stop)
                          {
                              if ([(obj) name caseInsensitiveCompare: theName] ==
                                  NSOrderedSame) {
                                  [matches addObject: obj];
                                  return YES;
                              }
                              else
                                  return NO;
                          }];

    // See if we found a match
    if ([matches count])
        return matches;
    else
        return nil;
}
```

如果你想从数组中查找多个匹配项，也可以使用`indexesOfObjectsPassingTest:`方法。该方法返回一个包含数组中所有符合标准的元素索引的`NSIndexSet`。以下版本使用这种新方法来查找并返回所有匹配地址卡的索引号。

```
-(NSIndexSet *) lookupAll: (NSString *) theName
{
    NSIndexSet *result = [book indexOfObjectsPassingTest:
        ^(id obj, NSUInteger idx, BOOL *stop)
        {
            if ([[obj name] caseInsensitiveCompare: theName] ==
                NSOrderedSame)
                return YES; // found a match, keep going
            else
                return NO; // keep looking
        }];

// Return the result
return result;
}
```

将第二个版本的`lookupAll:`方法修改为也返回一个包含匹配地址卡的数组（如第一个版本所做的那样），这留给你作为练习。（提示：`indexesOfObjectsPassingTest:`方法完成后，枚举索引集中的每个索引，并将相应的元素添加到你将返回的数组中。）

表15.11列出了一些代表性的`NSIndexSet`方法。在表中，`idx`是一个`NSUInteger`整数。建议你在文档中查找此类并了解更多信息。

| 方法 | 描述 |
| :--- | :--- |
| +(NSIndexSet *) indexSet | 创建一个空索引集 |
| -(BOOL) containIndex: idx | 如果索引集包含索引`idx`，则返回`YES`，否则返回`NO` |
| -(NSUInteger) count | 返回索引集中索引的数量 |
| -(NSUInteger) firstIndex | 返回集合中的第一个索引，如果集合为空则返回`NSNotFound` |
| -(NSUInteger) indexLessThanIndex: idx | 返回集合中小于`idx`的最接近的索引，如果没有小于`idx`的索引则返回`NSNotFound`。另请参阅`indexLessThanOrEqualToIndex:`、`indexGreaterThanIndex:`和`indexGreaterThanOrEqualIndex:` |
| -(NSUInteger) lastIndex | 返回集合中的最后一个索引，如果集合为空则返回`NSNotFound` |
| -(NSIndexSet *) indexesPassingTest: (BOOL (^) (NSUInteger idx, BOOL *stop) block | 块应用于集合中的每个元素。返回`YES`以将`idx`添加到生成的`NSIndexSet`，否则返回`NO`；将`stop`指向的变量设置为`YES`以结束处理 |

## 练习

- 1. 在文档中查找`NSDate`类。然后向`NSDate`添加一个名为`ElapsedDays`的新类别。在该新类别中，根据以下方法声明添加一个方法：
   `-(unsigned long) elapsedDays: (NSDate *) theDate;`
   让新方法返回接收者与方法参数之间经过的天数。编写一个测试程序来测试你的新方法。（提示：查看`years:months:days:hours:minutes:seconds:sinceDate:`方法。）

- 2. 修改本章为`AddressBook`类开发的`lookup:`方法，以便可以进行名称的部分匹配。消息表达式`[myBook lookup: @"steve"]`应匹配名称中任何位置包含字符串`steve`的条目。对使用`sortedArrayUsingSelector:`方法的版本以及本章末尾使用`indexesOfObjectsPassingTest:`方法的版本都进行此更改。

- 3. 使用练习2的结果，修改`lookup:`方法以在通讯录中搜索所有匹配项。让该方法返回所有匹配地址卡的数组，如果没有匹配项则返回`nil`。对使用`sortedArrayUsingSelector:`方法的版本以及本章末尾使用`indexOfObjectsPassingTest:`方法的版本都进行此更改。（注意，本章末尾展示的示例返回`NSIndexSet`结果，但这里我们想要一个`AddressCard`数组。）

- 4. 向`AddressCard`类添加你选择的新字段。一些建议是将名称字段分为名和姓字段，并添加地址（可能包含单独的州、城市、邮编和国家字段）以及电话号码字段。编写适当的设置器和获取器方法，并确保`print`和`list`方法正确显示这些字段。

- 5. 完成练习3后，修改练习2中的`lookup:`方法以搜索地址卡的所有字段。你能想到一种设计`AddressCard`和`AddressBook`类的方法，使后者不必了解前者中存储的所有字段吗？

- 6. 向`AddressBook`类添加`removeName:`方法，根据以下方法声明从通讯录中删除某人：
  `-(BOOL) removeName: (NSString *) theName;`
  使用练习2中开发的`lookup:`方法。如果未找到名称或存在多个条目，则该方法应返回`NO`。如果成功删除该人，则应返回`YES`。

- 7. 使用第一部分定义的`Fraction`类，设置一个包含一些任意值的分数数组。如文中所述，为你的`Fraction`类添加一个`description`方法。然后使用三种不同的技术显示分数的值：1) 普通`for`循环，2) 快速枚举，以及最后，3) 仅使用`@a`。

- 8. 使用第一部分定义的`Fraction`类，设置一个包含任意值的可变分数数组。然后使用`NSMutableArray`类的`sortUsingSelector:`方法对数组进行排序。向`Fraction`类添加一个`Comparison`类别，并在该类别中实现你的比较方法。

- 9. 定义三个新类，分别名为`Song`、`PlayList`和`MusicCollection`。`Song`对象将包含关于特定歌曲的信息，例如其标题、艺术家、专辑和播放时间。`PlayList`对象将包含播放列表的名称和一组歌曲。`MusicCollection`对象将包含一组播放列表，包括一个名为`library`的特殊主播放列表，其中包含集合中的每首歌曲。定义这三个类并编写方法来完成以下操作：
  - 创建一个`Song`对象并设置其信息。
  - 创建一个`PlayList`对象，并向播放列表添加歌曲和从播放列表中删除歌曲。如果新歌曲不在其中，则应将其添加到主播放列表。确保如果从主播放列表中删除一首歌曲，它也会从音乐集合中的所有播放列表中删除。





创建一个 musicCollection 对象，并向集合中添加播放列表和从集合中删除播放列表。

搜索并显示任何歌曲、任何播放列表或整个音乐集合的信息。

确保你的所有类都不会泄漏内存！

- 10. 编写一个程序，该程序接受一个 NSNumber 对象的 NSArray（其中每个 NSNumber 表示一个整数），并生成一个频率图表，列出每个整数及其在数组中出现的次数。使用 NSCountedSet 对象来构建频率计数。

- 11. 当使用 addCard: 方法将地址卡添加到通讯录时，谁拥有该地址卡？卡上的任何信息是否以后可以更改并影响通讯录中存储的卡片？你能想到一种更安全的方法来实现 addCard: 方法吗？

# 使用文件

Foundation 框架使你能够访问文件系统以对文件和目录执行基本操作。这是由 NSFileManager 提供的，其方法包括以下功能：

- 创建新文件
- 从现有文件读取
- 将数据写入文件
- 重命名文件
- 删除（删除）文件
- 测试文件是否存在
- 确定文件大小以及其他属性
- 制作文件副本
- 测试两个文件以查看其内容是否相等

许多这些操作也可以在目录上执行。例如，你可以创建目录、读取其内容或删除它。另一个功能是链接文件的能力。也就是说，能够使同一文件以两个不同的名称存在，甚至可能在不同的目录中。

要打开文件并对文件执行多个读写操作，你使用 NSFileHandle 提供的方法。此类中的方法使你能够：

- 以读取、写入或更新（读取和写入）模式打开文件
- 在文件中定位到指定位置
- 从文件读取或向文件写入指定数量的字节

NSFileHandle 提供的方法也可以应用于设备或套接字。但是，本章将仅关注处理普通文件。

NSURL 类允许你在应用程序中处理 URL。我们将通过一个简单的示例来查看此类，该示例展示如何从 Internet 读取数据。

NSFileManager 类提供方法，允许你处理应用程序的包。这包括搜索包中特定资源的能力，例如所有 JPEG 图像。我们将在本章末尾简要介绍此类。

## 管理文件和目录：NSFileManager

文件或目录通过文件的 `pathname` 唯一地标识给 `NSFileManager`。pathname 是一个 `NSString` 对象，可以是相对路径名或完整路径名。相对路径名是相对于当前目录的路径名。因此，文件名 `copy1.m` 表示当前目录中的文件 `copy1.m`。斜杠字符分隔路径中的目录列表。文件名 `ch16/copy1.m` 也是一个相对路径名，标识存储在目录 `ch16` 中的文件 `copy1.m`，该目录包含在当前目录中。

完整路径名（也称为绝对路径名）以开头的 / 开始。斜杠实际上是一个目录，称为根目录。在我的 Mac 上，到我主目录的完整路径名是 `/Users/stevekochon`。此路径名指定三个目录：/（根目录）、`Users` 和 `stevekochon`。

特殊波浪号字符 (~) 用作用户主目录的缩写。因此，`~linda` 将是用户 `linda` 主目录的缩写，其路径可能是 `/Users/linda`。单独的波浪号字符表示当前用户的主目录，这意味着路径名 `~/copy1.m` 将引用当前用户主目录中存储的文件 `copy1.m`。其他特殊的 UNIX 风格路径名字符，例如表示当前目录的 `.` 和表示父目录的 `..`，应在被任何 Foundation 文件处理方法使用之前从路径名中删除。有各种路径实用程序可供你使用，本章稍后将讨论它们。

你应该尽量避免将路径名硬编码到程序中。如本章所示，有可用的方法和函数，使你能够获取当前目录、用户主目录以及可用于创建临时文件的目录的路径名。你应该尽可能多地利用这些方法。本章稍后你将看到，Foundation 有一个用于获取特殊目录列表的函数，例如用户的 `Documents` 目录。此函数对于开发 Mac OS X 和 iOS 应用程序很有用。

## 表 16.1 常见的 NSFileManager 文件方法

| 方法 | 描述 |
| :--- | :--- |
| `-(NSData *) contentsAtPath: path` | 从文件读取数据 |
| `-(BOOL) createFileAtPath: path contents: (NSData *) data attributes: attr` | 将数据写入文件 |
| `-(BOOL) removeItemAtPath: path error: err` | 删除文件 |
| `-(BOOL) moveItemAtPath: from toPath: to error: err` | 重命名或移动文件（to 不能已存在） |
| `-(BOOL) copyItemAtPath: from toPath: to error: err` | 复制文件（to 不能已存在） |
| `-(BOOL) contentsEqualAtPath: path1 andPath: path2` | 比较两个文件的内容 |
| `-(BOOL) fileExistsAtPath: path` | 测试文件是否存在 |
| `-(BOOL) isReadableFileAtPath: path` | 测试文件是否存在且可读 |
| `-(BOOL) isWritableFileAtPath: path` | 测试文件是否存在且可写 |
| `-(NSDictionary *) attributesOfItemAtPath: path error: err` | 获取文件属性 |
| `-(BOOL) setAttributesOfItemAtPath: attr error: err` | 更改文件属性 |

文件方法中的每一个都是在通过向类发送 defaultManager 消息创建的 NSFileManager 对象上调用的，如下所示：

```
NSFileManager *fm;
...
fm = [NSFileManager defaultManager];
```

例如，要从当前目录删除名为 todolist 的文件，你首先会像之前所示创建 NSFileManager 对象，然后调用 removeItemAtPath: 方法，如下所示：

```
[fm removeItemAtPath: @"todolist" error: NULL];
```

你可以测试返回的结果以确保文件删除成功：

```
if ([fm removeItemAtPath: @"todolist" error: NULL] == NO) {
    NSLog (@"Couldn't remove file todolist");
    return 1;
}
```

属性字典使你能够指定（除其他外）你正在创建的文件的权限，或获取或更改现有文件的信息。对于文件创建，如果为此参数指定 nil，则为文件设置默认权限。attributesOfItemAtPath:traverseLink: 方法返回包含指定文件属性的字典。traverseLink: 参数对于符号链接是 YES 或 NO。如果文件是符号链接且指定 yes，则返回链接目标文件的属性；如果指定 no，则返回链接本身的属性。

对于现有文件，属性字典包括文件所有者、大小、创建日期等信息。字典中的每个属性都可以根据其键提取，所有键均定义在 <Foundation/NSFileManager.h> 中。例如，NSFileSize 是文件大小的键。

程序 16.1 显示了文件的一些基本操作。此示例假设你在当前目录中有一个名为 testfile 的文件，包含以下三行文本：

这是一个包含一些数据的测试文件。
这里是另一行数据。
还有一行。

## 程序 16.1

```
// Basic file operations
// Assumes the existence of a file called "testfile"
// in the current directory

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString    *fName = @"testfile";
    NSFileManager *fm;
    NSDictionary  *attr;

    // Need to create an instance of the file manager
    fm = [NSFileManager defaultManager];

    // Let's make sure our test file exists first
    if ([fm fileExistsAtPath: fName] == NO) {
        NSLog(@"File doesn't exist!");
        return 1;
    }

    //now lets make a copy
    if ([fm copyItemAtPath: fName toPath: @"newfile" error: NULL] == NO) {
        NSLog(@"File Copy failed!");
        return 2;
    }

    // Now let's test to see if the two files are equal
    if ([fm contentsEqualAtPath: fName andPath: @"newfile"] == NO) {
```



```objective-c
NSLog(@"Files are Not Equal!");
    return 3;
}

// Now let's rename the copy

if ([fm moveItemAtPath: @"newfile" toPath: @"newfile2"
    error: NULL] == NO) {
    NSLog(@"Rename Failed");
    return 4;
}

// get the size of the newfile2

if ((attr = [fm attributesOfItemAtPath: @"newfile2" error: NULL])
    == nil) {
    NSLog(@"Couldn't get file attributes");
    return 5;
}

NSLog(@"File size is %llu bytes",
    [(attr objectForKey: NSFileSize) unsignedLongLongValue]);

// And finally, let's delete the original file

if ([fm removeItemAtPath: fname error: NULL] == NO) {
    NSLog(@"File removal failed");
    return 6;
}

NSLog(@"All operations were successful");

// Display the contents of the newly-created file
NSLog(@"%@", (NSString stringWithContentsOfFile:
    @"newfile2" encoding:NSUTF8StringEncoding error:NULL));

    [pool drain];
    return 0;
}
```

## 程序 16.1 输出

文件大小为 84 字节
所有操作均成功！

这是一个包含一些数据的测试文件。
这是另一行数据。
还有第三行。

该程序首先测试 testfile 是否存在。如果存在，它会制作该文件的副本，然后测试两个文件是否相等。有经验的 UNIX 用户应注意，您不能仅通过为 copyItemAtPath:toPath:error: 和 moveItemAtPath:toPath:error: 方法指定目标目录，就将文件移动或复制到某个目录中；必须显式指定该目录中的文件名。

> 注意
> 您可以通过在 Xcode 中选择“文件”、“新建”、“新文件...”来创建 testfile。在出现的左侧窗格中，突出显示“其他”，然后在右侧窗格中选择“空文件”。将 testfile 作为文件名输入，并确保将其创建在与可执行文件相同的目录中。如果您在定位目录时遇到困难，请使用本节后面所述的 currentDirectoryPath: 方法。

moveItemAtPath:toPath: 方法可用于将文件从一个目录移动到另一个目录。（它也可用于移动整个目录。）如果两个路径引用同一目录中的文件（如我们的示例所示），其效果只是重命名文件。因此，在程序 16.1 中，您使用此方法将文件 newfile 重命名为 newfile2。

如表 16.1 所示，在执行复制、重命名或移动操作时，目标文件不能已存在。如果已存在，操作将失败。

newfile2 的大小通过使用 attributesOfItemAtPath:error: 方法来确定。您需要测试以确保返回的不是 nil 字典，然后使用 NSDictionary 方法 objectForKey: 通过键 NSFileSize 从字典中获取文件大小。然后显示来自字典的整数值。

该程序使用 removeItemAtPath:error: 方法删除原始文件 testfile。

最后，使用 NSString 的 stringWithContentsOfFile:encoding:error: 方法将文件 newfile2 的内容读入字符串对象，然后将其作为参数传递给 NSLog 以进行显示。encoding 参数指定文件中的字符数据如何表示。可用于此参数的选项定义在头文件 NSString.h 中。NSUTF8StringEncoding 可用于指定包含普通 UTF8 ASCII 字符的文件。

在程序 16.1 中，对每个文件操作是否成功进行了测试。如果任何操作失败，将使用 NSLog 记录错误，并通过返回非零退出状态退出程序。每个非零值（按惯例表示程序失败）均基于错误类型而唯一。如果您编写命令行工具，这是一种有用的技术，因为另一个程序可以测试返回值，例如从 shell 脚本中。

## 使用 NSData 类

使用文件时，您经常需要将数据读入临时存储区域，通常称为缓冲区。在收集数据以便随后输出到文件时，也经常使用存储区域。Foundation 的 NSData 类提供了一种简单的方法来设置缓冲区、将文件内容读入其中，或将缓冲区内容写入文件。而且，以防您好奇，对于 32 位应用程序，NSData 缓冲区最多可存储 2GB。对于 64 位应用程序，它最多可容纳 2EB（即艾字节）或 80 亿 GB 的数据！如您所料，您可以定义不可变（NSData）或可变（NSMutableData）存储区域。我们将在本章及后续章节中介绍此类中的方法。

程序 16.2 展示了将文件内容读入内存缓冲区是多么容易。

该程序读取文件 newfile2 的内容，并将其写入名为 newfile3 的新文件。从某种意义上说，它实现了文件复制操作，尽管不如 copyItemAtPath:toPath:error: 方法那么直接。

## 程序 16.2

```
// Make a copy of a file
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSFileManager *fm;
    NSData *fileData;

    fm = [NSFileManager defaultManager];

    // Read the file newfile2
    fileData = [fm contentsAtPath: @"newfile2"];

    if (fileData == nil) {
        NSLog (@"File read failed!");
        return 1;
    }

    // Write the data to newfile3
    if ([fm createFileAtPath: @"newfile3" contents: fileData
        attributes: nil] == NO) {
        NSLog (@"Couldn't create the file!");
        return 2;
    }

    NSLog (@"File copy was successful!");

    [pool drain];
    return 0;
}
```

## 程序 16.2 输出

文件复制成功！

contentsAtPath: 方法只需接受一个路径名，即将指定文件的内容读入其创建的存储区域，并将该存储区域作为结果返回；如果读取失败（例如，文件不存在或您无法读取），则返回 nil。

createFileAtPath:contents:attributes: 方法使用指定属性创建文件（如果为 attributes 参数提供 nil，则使用默认值）。然后将指定 NSData 对象的内容写入文件。在我们的示例中，此数据区域包含先前读取的文件内容。

## 使用目录

表 16.2 总结了 NSFileManager 提供的用于处理目录的一些方法。其中许多方法与普通文件的方法相同，如表 16.1 所示。

| Method | Description |
|---|---|
| -(NSString *) currentDirectoryPath | 获取当前目录 |
| -(BOOL) changeCurrentDirectoryPath: path | 更改当前目录 |
| -(BOOL) copyItemAtPath: from toPath: to error: err | 复制目录结构（to 不能先前存在） |
| -(BOOL) createDirectoryAtPath: path withIntermediateDirectories: (BOOL) flag attributes: attr | 创建新目录 |
| -(BOOL) fileExistsAtPath: path isDirectory: (BOOL *) flag | 测试文件是否存在且是否为目录（YES/NO 结果存储在 flag 中） |
| -(NSArray *) contentsOfDirectoryAtPath: path error: err | 列出目录内容 |
| -(NSDirectoryEnumerator *) enumeratorAtPath: path | 枚举目录内容 |
| -(BOOL) removeItemAtPath: path error: err | 删除空目录 |
| -(BOOL) moveItemAtPath: from toPath: to error: err | 重命名或移动目录（to 不能先前存在） |

程序 16.3 展示了目录的基本操作。

## 程序 16.3

```
// Some basic directory operations

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *dirName = @"testdir";
    NSString *path;
    NSFileManager *fm;

    // Need to create an instance of the file manager

    fm = [NSFileManager defaultManager];

    // Get current directory

    path = [fm currentDirectoryPath];
    NSLog(@"Current directory path is %@", path);

    // Create a new directory
    if ([fm createDirectoryAtPath: dirName withIntermediateDirectories: YES
        attributes: nil error: NULL] == NO) {
        NSLog(@"Couldn't create directory!");
        return 1;
    }

    // Rename the new directory
    if ([fm moveItemAtPath: dirName toPath: @"newdir" error: NULL] == NO) {
        NSLog(@"Directory rename failed!");
        return 2;
    }

    // Change directory into the new directory
    if ([fm changeCurrentDirectoryPath: @"newdir"] == NO) {
        NSLog(@"Change directory failed!");
        return 3;
    }

    // Now get and display current working directory
    path = [fm currentDirectoryPath];
    NSLog(@"Current directory path is %@", path);
    NSLog(@"All operations were successful!");

    [pool drain];
    return 0;
}
```

## 程序 16.3 输出

```
Current directory path is /Users/stevekochan/progs/ch16
Current directory path is /Users/stevekochan/progs/ch16/newdir
All operations were successful!
```

程序 16.3 相对不言自明。首先出于信息目的获取当前目录路径。

> **注意**
> 
> 输出显示了我使用终端运行程序时得到的当前目录。如果我使用 Xcode 运行此程序，我的当前目录如下：/Users/steve_kocham/Library/Developer/Xcode/DerivedData/Prog2-g2noljiycneopiodwzdyraqbybiza/Build/Products/Debug。您的当前目录路径将与我的以及所示的不同。





output. 在 iOS 设备上，你的程序运行在所谓的沙盒中，其中对文件的访问受到限制。如果在这样的设备上运行此程序，你会看到当前目录显示为 /。这是在其沙盒中运行的应用程序的根文件夹，而不是整个 iOS 设备文件系统的根目录。

接下来，在当前目录中创建一个名为 testdir 的新目录。然后程序使用 moveItemAtPath:toPath:error: 方法将新目录从 testdir 重命名为 newdir。请记住，此方法也可用于将整个目录结构（这意味着包括其内容）从文件系统的一个位置移动到另一个位置。

重命名新目录后，程序使用 changeCurrentDirectoryPath: 方法将该新目录设为当前目录。然后显示当前目录路径以验证更改是否成功。

## 枚举目录的内容

有时你需要获取目录内容的列表。可以使用 enumeratorAtPath: 或 contentsOfDirectoryAtPath:error: 方法来完成此枚举过程。在前一种情况下，指定目录中的每个文件都会逐个枚举，并且默认情况下，如果其中某个文件是目录，则其内容也会被递归枚举。在此过程中，你可以通过向枚举对象发送 skipDescendents 消息来动态阻止这种递归，以便其内容不会被枚举。

在 contentsOfDirectoryAtPath:error: 的情况下，将枚举指定目录的内容，并由该方法在数组中返回文件列表。如果目录中包含的任何文件本身是目录，则此方法不会递归枚举其内容。

程序 16.4 展示了如何在你的程序中使用这两种方法。

### 程序 16.4

```
// Enumerate the contents of a directory

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString      *path;
    NSFileManager *fm;
    NSDirectoryEnumerator *dirEnum;
    NSArray
    *dirArray;

    // Need to create an instance of the file manager

    fm = [NSFileManager defaultManager];

    // Get current working directory path

    path = [fm currentDirectoryPath];
```

```
// Enumerate the directory
dirEnum = [fm enumeratorAtPath: path];
NSLog (@"Contents of %@", path);
while ((path = [dirEnum nextObject]) != nil)
    NSLog (@"%@", path);
```

```
// Another way to enumerate a directory
dirArray = [fm contentsOfDirectoryAtPath: path error: NULL];
NSLog (@"Current directory path: %@", path);
NSLog (@"Contents using contentsOfDirectoryAtPath:error: %@", dirArray);
for (path in dirArray)
    NSLog (@"%@", path);
[pool drain];
return 0;
}
```

### 程序 16.4 输出

```
Contents of /Users/stevekochan/mysarc/ch16:
a.out
dir1.m
dir1
file1.m
newdir
newdir/file1.m
pathdir/output
testfile
testfile
Contents using contentsOfDirectoryAtPath:error:
a.out
dir1.m
dir1
file1.m
newdir
pathdir
testfile
```

## 注意

在你的系统上，输出将与所示内容不同。

让我们仔细看看以下代码序列：

```
dirEnum = [fm enumeratorAtPath: path];
NSLog (@"Contents of %@", path);
```

```
while ((path = [dirEnum nextObject]) != nil)
    NSLog (@"%@", path);
```

你通过向文件管理器对象（在此例中为 fm）发送 enumeratorAtPath: 消息来开始枚举目录。enumeratorAtPath: 方法返回一个 NSDirectoryEnumerator 对象，该对象存储在 dirEnum 中。现在，每次向此对象发送 nextObject 消息时，你都会得到正在枚举的目录中下一个文件的路径。当没有更多文件可枚举时，将返回 nil。

你可以从程序 16.4 的输出中看到两种枚举技术之间的区别。enumeratorAtPath: 方法列出 newdir 目录的内容，而 contentsOfDirectoryAtPath:error: 则不列出。如果 newdir 包含子目录，它们也会被 enumeratorAtPath: 枚举。

如前所述，在程序 16.4 的 while 循环执行期间，你可以通过对代码进行以下更改来防止枚举任何子目录：

```
while ((path = [dirEnum nextObject]) != nil) {
    NSLog (@"%@", path);

    [fm fileExistsAtPath: path isDirectory: &flag];

    if (flag == YES)
        [dirEnum skipDescendents];
}
```

这里 flag 是一个 BOOL 变量。如果指定的路径是目录，fileExistsAtPath: 将 YES 存储在 flag 中；否则，它存储 NO。

顺便提醒一下，你可以使用单个 NSLog 调用显示 dirArray 的全部内容
NSLog (@"%@", dirArray);
而不是像程序中那样使用快速枚举。

## 使用路径：NSPathUtilities.h

NSPathUtilities.h 包含函数和 NSString 的分类扩展，使你能够操作路径名。你应尽可能使用这些内容，以使你的程序更独立于文件系统的结构以及特定文件和目录的位置。程序 16.5 展示了如何使用 NSPathUtilities.h 提供的几个函数和方法。

### 程序 16.5

```
// Some basic path operations
```

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString
    *fileName = @"path.m";
    NSFileManager
    *fm;
```

```
NSString *path, *tempdir, *extension, *homedir, *fullpath;
NSString *upath = @"~stevekochan/progs/../ch16/.path.m";
NSArray *components;
fm = [NSFileManager defaultManager];
// Get the temporary working directory
tempdir = NSTemporaryDirectory ();
NSLog (@"Temporary Directory is %@", tempdir);
// Extract the base directory from current directory
path = [fm currentDirectoryPath];
NSLog (@"Base dir is %@", [path lastPathComponent]);
// Create a full path to the file fileName in current directory
fullpath = [path stringByAppendingPathComponent: fileName];
NSLog (@"Fullpath to %@ is %@", fileName, fullpath);
// Get the file name extension
extension = [fullpath pathExtension];
NSLog (@"extension for %@ is %@", fullpath, extension);
// Get user's home directory
homedir = NSHomeDirectory ();
NSLog (@"Your home directory is %@", homedir);
// Divide a path into its components
components = [homedir pathComponents];
for ( path in components )
    NSLog (@"%@", path);
// "Standardize" a path
NSLog (@"%@ => %@", upath, [upath stringByStandardizingPath] );
[pool drain];
return 0;
}
```

### 程序 16.5 输出

```
Temporary Directory is /var/folders/HT/HtyGlySNiFTu6bNrMuQ0QE+++TI/-Tmp-/
Base dir is examples
fullpath to path.m is /Users/stevekochan/progs/examples/path.m
extension for /Users/stevekochan/progs/examples/path.m is m
Your home directory is /Users/stevekochan
/
Users
stevekochan
~stevekochan/progs/../ch16/.path.m => /Users/stevekochan/ch16/path.m
```

> **注意**
> 在你的系统上，输出将与所示内容不同。

NSTemporaryDirectory 函数返回系统上可用于创建临时文件的目录的路径名。如果在此目录中创建临时文件，请务必在完成时将其删除。此外，请确保你的文件名是唯一的，特别是如果同一时间可能运行多个应用程序实例。（参见本章末尾的练习 5。）如果系统上有多个用户登录并运行同一应用程序，这很容易发生。请注意，临时文件就是临时文件。如果你在使用完它们后不删除它们，系统会在某个时刻为你删除它们。但是，你不应该依赖这一点，而应该自己删除它们。

lastPathComponent 方法提取路径中的最后一个文件。当你拥有绝对路径名并且只想从中获取基本文件名时，这很有用。

stringByAppendingPathComponent: 方法用于将文件名附加到路径末尾。如果指定为接收者的路径名不以斜杠结尾，该方法会在路径名中插入一个斜杠，以将其与附加的文件名分开。通过将 currentDirectoryPath 方法与 stringByAppendingPathComponent: 方法相结合，你可以创建当前目录中文件的完整路径名。程序 16.5 展示了该技术。

pathExtension 方法为提供的路径名给出文件扩展名。在示例中，文件 path.m 的扩展名是 m，由该方法返回。如果文件没有扩展名，该方法只返回一个空字符串。

NSHomeDirectory 函数返回当前用户的主目录。你可以使用 NSHomeDirectoryForUser 函数来获取任何特定用户的主目录，将用户名作为参数提供给该函数。

pathComponents 方法返回一个数组，包含指定路径的每个组件。程序 16.5 遍历返回数组的每个元素，并在输出的单独行上显示每个路径组件。

最后，如前所述，某些路径名包含波浪号 (~) 字符。NSFileManager 方法将 ~ 视为用户主目录的缩写，或将 ~user 视为指定用户主目录的缩写。如果你的路径名可能包含波浪号



字符，你可以通过使用 stringByStandardizingPath 方法来解决它们。该方法返回一个消除或标准化这些特殊字符的路径。你也可以使用 stringByExpandingTildeInPath 方法来仅扩展路径名中出现的波浪号字符。

## 使用路径的常用方法

表 16.3 汇总了用于处理路径的许多常用方法。在此表中，components 是一个包含路径中每个组件的字符串对象的 NSArray 对象；path 是一个指定文件路径的字符串对象；ext 是一个指示路径扩展名（例如 ".mp3"）的字符串对象。

| Method | Description |
| :--- | :--- |
| `+ (NSString *) pathWithComponents: (NSArray *) components` | 构造来自 components 中元素的有效路径 |
| `- (NSArray *) pathComponents` | 将路径解构为其组成部分 |
| `- (NSString *) lastPathComponent` | 提取路径中的最后一个组件 |
| `- (NSString *) pathExtension` | 从路径中的最后一个组件提取扩展名 |
| `- (NSString *) stringByAppendingPathComponent: path` | 将 path 添加到现有路径的末尾 |
| `- (NSString *) stringByAppendingPathExtension: ext` | 将指定扩展名添加到路径中的最后一个组件 |
| `- (NSString *) stringByDeletingLastPathComponent` | 删除最后一个路径组件 |
| `- (NSString *) stringByDeletingPathExtension` | 从最后一个路径组件中删除扩展名 |
| `- (NSString *) stringByExpandingTildeInPath` | 将路径中的任何波浪号扩展到用户的主目录 (`~`) 或指定用户的主目录 (`~user`) |
| `- (NSString *) stringByResolvingSymlinksInPath` | 尝试解析路径中的符号链接 |
| `- (NSString *) stringByStandardizingPath` | 通过尝试解析 ~、...（父目录）、.（当前目录）和符号链接来标准化路径 |

表 16.4 列出了可用于获取用户、其主目录以及用于存储临时文件的目录信息的函数。

| Function | Description |
| :--- | :--- |
| NSString *NSUserName (void) | 返回当前用户的登录名 |
| NSString *NSFullUserName (void) | 返回当前用户的全名 |
| NSString *NSHomeDirectory (void) | 返回当前用户主目录的路径 |
| NSString *NSHomeDirectoryForUser (NSString *user) | 返回用户的主目录 |
| NSString *NSTemporaryDirectory (void) | 返回可用于创建临时文件的目录的路径 |

你可能还想查看 Foundation 函数 NSSearchPathForDirectoriesInDomains，你可以使用它来定位系统或设备上的特殊目录，例如 Application 和 Documents 目录。例如，以下定义了一个名为 saveFilePath 的方法，它返回 Caches 目录中名为 saveFile 的文件的路径。如果你想将应用程序中的一些数据保存到文件中，可以使用这样的方法。

```
-(NSString *) saveFilePath
{
    NSArray *dirList = NSSearchPathForDirectoriesInDomains
                        (NSCachesDirectory, NSUserDomainMask, YES);
    NSString *docDir = [dirList objectAtIndex: 0];
    return [docDir stringByAppendingPathComponent: @"saveFile"];
}
```

> **注意**
> Caches 目录可用于存储在应用程序一次运行到下一次运行之间都会保留的数据。每个 iOS 应用程序都有自己的 Caches 目录，可以将数据写入其中。NSSearchPathForDirectoriesInDomains 函数的第一个参数指定你想要定位其路径的目录。你在应用程序中可能想要使用的另一个目录是 Documents。该目录也可用于存储数据，以及在 iOS 应用程序之间共享文件。有关常用 iOS 目录的列表，请参见表 16.5。

| Directory | Purpose |
| :--- | :--- |
| Documents (NSDocumentDirectory) | 用于编写应用程序特定数据文件的目录 |
| Library/Caches (NSCachesDirectory) | 用于编写应用程序特定支持文件以在应用程序启动之间持久保存的目录。在此目录中创建的文件不会由 iTunes 备份 |
| tmp (use NSTemporaryDirectory()) | 用于编写可在应用程序终止后删除的临时文件的目录。当不再需要时，应从该目录中删除文件 |
| Library/Preferences | 此目录包含应用程序特定的偏好设置文件。偏好设置文件使用 NSUserDefaults 类创建、读取和修改。 |

该函数的第二个参数可以是多个值之一，用于指定要列出的目录，例如用户的（如示例所示）、系统的或所有目录。最后一个参数指定是否扩展路径中的 ~ 字符。

NSSearchPathForDirectoriesInDomains 返回一个路径数组。如果你只是查找用户的目录，数组将包含单个元素，并可以根据第二个参数指定的值包含多个元素。

> **注意**
> 编写 iOS 应用程序时，NSSearchPathForDirectoriesInDomains 函数的第二个参数应为 NSUserDomainMask，并且你应期望返回一个包含单个路径的数组。

## 复制文件和使用 NSProcessInfo 类

程序 16.6 说明了一个用于实现简单文件复制操作的命令行工具。此命令的用法如下：

```
copy from-file to-file
```

与 NSFileManager 的 copyPath:toPath:handler: 方法不同，你的命令行工具允许 to-file 为目录名。在这种情况下，文件会以 from-file 的名称复制到 to-file 目录中。同样不同于该方法，如果 to-file 已存在，你允许其内容被覆盖。这更符合标准 UNIX 复制命令 cp。

你可以通过使用 main 的 argc 和 argv 参数从命令行获取文件名。这两个参数分别填充命令行上输入的参数数量（包括命令名）和指向 C 样式字符串数组的指针。

与其处理 C 字符串（使用 argv 时不得不这样做），不如改用一个名为 NSProcessInfo 的 Foundation 类。NSProcessInfo 包含允许你设置和检索有关正在运行的应用程序（即你的进程）的各种类型信息的方法。这些方法在表 16.6 中汇总。

## 表 16.6 NSProcessInfo 方法

| Method | Description |
| :--- | :--- |
| `+ (NSProcessInfo *) processInfo` | 返回有关当前进程的信息 |
| `- (NSArray *) arguments` | 将当前进程的参数作为 NSString 对象数组返回 |
| `- (NSDictionary *) environment` | 返回表示当前环境变量（例如 PATH 和 HOME）及其值的变量/值对字典 |
| `- (int) processIdentifier` | 返回进程标识符，这是操作系统分配给每个正在运行的进程的唯一编号 |
| `- (NSString *) processName` | 返回当前执行进程的名称 |
| `- (NSString *) globallyUniqueString` | 每次调用时返回不同的唯一字符串。这可用于生成唯一的临时文件名（参见练习 5） |
| `- (NSString *) hostName` | 返回主机系统的名称（在我的 Mac OS X 系统上返回 Steve-Kochans-Computer.local） |
| `- (NSUInteger) operatingSystem` | 返回指示操作系统的数字（在我的 Mac 上返回值 5） |
| `- (NSString *) operatingSystemName` | 返回操作系统的名称（在我的 Mac 上返回常量 NSMACHOperatingSystem，可能的返回值在 NSProcessInfo.h 中定义） |
| `- (NSString *) operatingSystemVersionString` | 返回操作系统的当前版本（在我的 Mac OS X 系统上返回 Version 10.6.7 (Build 10J869)） |
| `- (void) setProcessName: (NSString *) name` | 将当前进程的名称设置为 name。应谨慎使用，因为可以对你的进程名称做出一些假设（例如，由用户默认设置） |





## 程序 16.6

```objc
// Implement a basic copy utility
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSFileManager *fm;
    NSProcessInfo *proc;
    NSString *source, *dest;
    BOOL isDir;
    NSArray *args;

    fm = [NSFileManager defaultManager];
    proc = [NSProcessInfo processInfo];
    args = [proc arguments];

    // Check for two arguments on the command line
    if ([args count] != 3) {
        NSLog (@"Usage: %s source dest", [proc processName]);
        return 1;
    }

    source = [args objectAtIndex: 1];
    dest = [args objectAtIndex: 2];

    // Make sure the source file can be read
    if ([fm isReadableFileAtPath: source] == NO) {
        NSLog (@"Can't read %@", source);
        return 2;
    }

    // See if the destination file is a directory
    // if it is, add the source to the end of the destination
    [fm fileExistsAtPath: dest isDirectory: &isDir];

    if (isDir == YES)
        dest = [dest stringByAppendingPathComponent:
                [source lastPathComponent]];

    // Remove the destination file if it already exists
    [fm removeItemAtPath: dest error: NULL];

    // Okay, time to perform the copy
    if ([fm copyItemAtPath: source toPath: dest error: NULL] == NO) {
        NSLog (@"Copy failed!");
        return 3;
    }

    NSLog (@"Copy of %@ to %@ succeeded!", source, dest);

    [pool drain];
    return 0;
}
```

## 程序 16.6 输出

```
$ ls -1          see what files we have
total 96
-rwxr-xr-x  1 steveko  staff   19956 Jul 24 14:33 copy
-rw-r--r--  1 steveko  staff   1484 Jul 24 14:32 copy.m
-rw-r--r--  1 steveko  staff   1403 Jul 24 14:30 file1.m
drwxr-xr-x  2 steveko  staff     68 Jul 24 14:40 newdir
-rw-r--r--  1 steveko  staff   1568 Jul 24 14:42 path1.m
-rw-r--r--  1 steveko  staff     84 Jul 24 14:42 path2.m
$ copy           try with no args
Usage: copy source dest
$ copy foo foo22
Can't read foo
$ copy copy.m backup.m
Copy of copy.m to backup.m succeeded!
$ diff copy.m backup.m   compare the files
$ copy copy.m newdir     try copy into directory
Copy of copy.m to newdir/copy.m succeeded!
$ ls -1 newdir
total 8
-rwxr-xr-x  1 steveko  staff   1484 Jul 24 14:44 copy.m
$
```

## 注意

> 显示的输出将因系统而异，具体取决于你在运行本程序时当前目录中存储的文件。

NSProcessInfo 的 arguments 方法返回一个字符串对象数组。数组的第一个元素是进程名称，其余元素包含在命令行上输入的参数。

你首先要检查命令行上是否输入了两个参数。方法是测试从 arguments 方法返回的 args 数组的大小。如果此测试通过，程序将从 args 数组中提取源文件名和目标文件名，并分别将其值赋给 source 和 dest。

接下来，程序检查源文件是否可读，如果不可读，则发出错误消息并退出。

语句

```
[fm fileExistsAtPath: dest isDirectory: &isDir];
```

检查由 dest 指定的文件是否是目录。如前所述，答案——YES 或 NO——存储在变量 isDir 中。

如果 dest 是目录，则要将源文件名的最后一个路径组件追加到目录名称的末尾。你使用路径实用工具方法 stringByAppendingPathComponent: 来完成此操作。因此，如果 source 的值为字符串 ch16/copy1.m，dest 的值为 /Users/stevekochan/progs，且后者是目录，则将 dest 的值更改为 /Users/stevekochan/progs/copy1.m。

copyItemAtPath:toPath:error: 方法不允许覆盖文件。因此，为了避免错误，程序首先尝试使用 removeFileAtPath:handler: 方法删除目标文件。此方法是否成功并不重要，因为如果目标文件不存在，它也会失败。

到达程序末尾时，可以假设一切顺利，并发出相应消息。

## 基本文件操作：NSFileHandle

NSFileHandle 提供的方法使你能够更紧密地处理文件。在本章开头，我们列出了使用这些方法可以执行的一些操作。

通常，在使用对文件的引用时，请遵循以下三个步骤：

- 1. 打开文件并获取一个 NSFileHandle 对象，该对象在后续 I/O 操作中持有对文件的引用。
- 2. 在打开的文件上执行 I/O 操作。
- 3. 关闭文件。

表 16.7 汇总了一些常用的 NSFileHandle 方法。在本表中，fh 是 NSFileHandle 对象，data 是 NSData 对象，path 是 NSString 对象，offset 是无符号长长整型。

## 表 16.7 常用 NSFileHandle 方法

| 方法 | 描述 |
|---|---|
| + (NSFileHandle *) fileHandleForReadingAtPath: path | 以读取方式打开文件 |
| + (NSFileHandle *) fileHandleForWritingAtPath: path | 以写入方式打开文件 |
| + (NSFileHandle *) fileHandleForUpdatingAtPath: path | 以更新方式打开文件（读取和写入） |
| - (NSData *) availableData | 返回可从设备或通道读取的数据 |
| - (NSData *) readDataToEndOfFile | 读取剩余数据直到文件末尾（最多 UINT_MAX 字节） |
| - (NSData *) readDataOfLength: (NSUInteger) bytes | 从文件读取指定数量的字节 |
| - (void) writeData: data | 将数据写入文件 |
| - (unsigned long long) offsetInFile | 获取当前文件偏移量 |
| - (void) seekToFileOffset: offset | 设置当前文件偏移量 |
| - (unsigned long long) seekToEndOfFile | 将当前文件偏移量定位到文件末尾 |
| - (void) truncateFileAtOffset: offset | 将文件大小设置为 offset 字节（如有需要则填充） |
| - (void) closeFile | 关闭文件 |

此处未显示用于获取标准输入、标准输出、标准错误和空设备的 NSFileHandles 的方法。这些方法的形式为 fileHandleWithDevice:，其中 Device 可以是 StandardInput、StandardOutput、StandardError 或 NullDevice。

此处也未显示用于在后台（即异步）读取和写入数据的方法。

你应该注意，NSFileHandle 类不提供创建文件的功能。这必须使用 NSFileManager 方法来完成，正如我们之前所述。因此，fileHandleForWritingAtPath: 和 fileHandleForUpdatingAtPath: 都假设文件存在，如果不存在则返回 nil。在两种情况下，文件偏移量都设置为文件开头，因此写入（或在更新模式下读取）从文件开始处进行。另外，如果你习惯于在 UNIX 下编程，你应该注意，以写入方式打开文件不会截断文件。如果你有此意图，必须自己执行截断操作。

## 程序 16.7

```objc
// Some basic file handle operations
// Assumes the existence of a file called "testfile"
// in the current working directory

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSFileHandle *inFile, *outFile;
    NSData *buffer;

    // Open the file testfile for reading

    inFile = [NSFileHandle fileHandleForReadingAtPath: @"testfile"];

    if (inFile == nil) {
        NSLog (@"Open of testfile for reading failed");
        return 1;
    }

    // Create the output file first if necessary

    [[NSFileManager defaultManager] createFileAtPath: @"testout"
                                              contents: nil attributes: nil);

    // Now open outfile for writing

    outFile = [NSFileHandle fileHandleForWritingAtPath: @"testout"];

    if (outFile == nil) {
        NSLog(@"Open of testout for writing failed");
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
    NSLog(@"%@", [NSString stringWithContentsOfFile: @"testout" encoding:
        NSUTF8StringEncoding error: nil]);

    [pool drain];
    return 0;
}
```

## 程序 16.7 输出

This is a test file with some data in it.
Here's another line of data.
And a third.

方法 readDataToEndOfFile: 一次读取最多 0xFFFFFFFF 字节的数据，
该值在 <limits.h> 中定义，等于 0xFFFFFFFF。这对于你需要编写的任何应用程序都足够大。
你也可以将操作拆分为执行较小的读取和写入。你甚至可以设置一个循环，一次在文件之间传输一个缓冲区的字节，
使用 readDataOfLength: 方法。例如，你的缓冲区大小可能是 8,192（8Kb）或 131,072（128Kb）。
通常使用 2 的幂，因为底层操作系统通常以这种大小的数据块执行其 I/O 操作。
你可能希望在你的系统上尝试不同的值，以查看哪种效果最好。

如果读取方法在未读取任何数据的情况下到达文件末尾，它将返回一个空的 NSData 对象（即一个没有字节的缓冲区）。你可以应用 length



将方法应用到缓冲区，并与零进行相等性测试，以查看文件中是否还有待读取的数据。

如果以更新方式打开文件，文件偏移量将被设置为文件开头。你可以通过在文件中查找来更改该偏移量，然后对文件执行读取或写入操作。因此，要定位到句柄为 databaseHandle 的文件中的第 10 个字节，可以编写以下消息表达式：

```
[databaseHandle seekToFileOffset: 10];
```

相对文件定位是通过获取当前文件偏移量，然后对其进行加法或减法运算来完成的。因此，要跳过文件中的接下来 128 个字节，请编写以下内容：

```
[databaseHandle seekToFileOffset: [databaseHandle offsetInFile] + 128];
```

要在文件中回退相当于五个整数的位置，请编写以下内容：

```
[databaseHandle seekToFileOffset: [databaseHandle offsetInFile] - 5 * sizeof (int)];
```

程序 16.8 将一个文件的内容追加到另一个文件。它通过以写入方式打开第二个文件，定位到文件末尾，然后将第一个文件的内容写入第二个文件来实现这一点。

## 程序 16.8

```
// Append the file "fileA" to the end of "fileB"

#import <Foundation/Foundation.h>

int main (int argc, char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSFileHandle *inFile, *outFile;
    NSData *buffer;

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
    // verify its contents
    NSLog(@"%@", [NSString stringWithContentsOfFile: @"fileB"
        encoding: NSUTF8StringEncoding error: nil]);
    [pool drain];
    return 0;
}
```

运行程序 16.8 之前 fileA 的内容

This is line 1 in the first file.
This is line 2 in the first file.

运行程序 16.8 之前 fileB 的内容

This is line 1 in the second file.
This is line 2 in the second file.

## 程序 16.8 输出

fileB 的内容

This is line 1 in the second file.
This is line 2 in the second file.
This is line 1 in the first file.
This is line 2 in the first file.

从输出可以看出，第一个文件的内容已成功追加到第二个文件的末尾。顺便提一下，seekToEndOfFile 在执行查找后返回当前文件偏移量。我们选择忽略该值；如果需要，可以使用该信息在程序中获取文件的大小。

## NSURL 类

NSURL 类为你在程序中处理 URL 地址提供了一种简便的方法。例如，给定一个指向互联网上某个文件路径的 http 地址，你可以通过几个方法调用轻松读取该文件的内容。你会发现 Foundation 中有许多方法将 NSURL 对象作为参数。请记住，NSURL 对象不是 @"http://www.apple.com" 这样的字符串对象，但可以使用 URLWithString: 方法轻松从字符串对象创建一个。

程序 16.9 展示了如何将网络地址的 HTML 内容读入程序。

## 程序 16.9

```
// Read the contents of a file stored at a URL

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSURL *myURL = [NSURL URLWithString: @"http://classroomM.com"];
    NSString *myHomePage = [NSString stringWithContentsOfURL: myURL
                                         encoding: NSASCIIStringEncoding error: NULL];
    NSLog(@"%@", myHomePage);
    [pool drain];
    return 0;
}
```

## 程序 16.9 部分输出

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"><head>
<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />
<meta name="generator" content="Type...
<meta name="generator" content="Type...
<title>iPhone Online Course and iPhone Programming Training And if you have a dictionary</title>
...
```

你可以看到从互联网获取数据是多么容易。如果你有一个存储在网络地址属性列表中的字典，也可以使用 dictionaryWithContentsOfURL: 方法读取它。或者，如果它是存储为属性列表的数组，则改用 arrayWithContentsOfURL: 方法。你可能还想了解 dataWithContentsOfURL: 方法。

## NSBundle 类

当你创建应用程序时，系统会将与该应用程序关联的所有数据（包括图像、本地化字符串、图标等资源）存储到称为应用程序包的包中。为了从应用程序内部访问这些资源，你需要熟悉 NSBundle 类。

将图像或文本文件等资源添加到应用程序中非常简单：你只需将文件拖入 Xcode 左侧窗格即可。出现提示时，你通常希望将资源复制到项目文件夹中，以便项目完全自包含。

以下语句将返回应用程序包中名为 instructions.txt 的文件的路径：

```
NSString *txtFilePath = [[NSBundle mainBundle] pathForResource: @"instructions" ofType: @"txt"];
```

mainBundle 方法返回应用程序包所在的目录。你可以将此方法用于 Mac OS X 或 iOS 应用程序。pathForResource:ofType: 方法将在该目录中定位指定文件并返回该文件的路径。随后，你可以使用类似以下的语句将该文件的内容读入应用程序：

```
NSString *instructions = [NSString stringWithContentsOfFile: txtFilePath encoding: NSUTF8StringEncoding error: NULL];
```

如果要定位应用程序包 images 目录中所有扩展名为 jpg 的 JPEG 图像，可以像这样使用 pathForResourcesOfType:inDirectory: 方法：

```
NSArray *birds = [[NSBundle mainBundle] pathForResourcesOfType:@"jpg" inDirectory: @"birdsNames"];
```

该方法返回路径名称数组。如果你的 JPEG 图像未存储在应用程序的子目录中，可以将 @"@" 指定为 inDirectory: 参数的值。NSBundle 类中还有更多你需要了解的方法。有关详细信息，请查看文档。

## 练习

- 1. 修改程序 16.6 中开发的复制程序，使其能够接受多个源文件并将其复制到一个目录中，类似于标准 UNIX cp 命令。因此，命令 $ copy copy1.m file1.m file2.m progs 应该将 copy1.m、file1.m 和 file2.m 这三个文件复制到 progs 目录中。请确保当指定多个源文件时，最后一个参数确实是一个现有目录。

- 2. 编写一个名为 myfind 的命令行工具，它接受两个参数。第一个是开始搜索的起始目录，第二个是要定位的文件名。因此，命令行 $ myfind /Users proposal.doc /Users/stevekochian/MyDocuments/proposals/proposal.doc $ 将从 /Users 开始搜索文件系统以定位文件 proposal.doc。如果找到文件，则打印其完整路径（如所示）；如果未找到，则打印适当的消息。

- 3. 编写标准 UNIX 工具 basename 和 dirname 的自己的版本。

- 4. 使用 NSProcessInfo 编写一个程序，显示其每个 getter 方法返回的所有信息。

- 5. 鉴于本章中描述的 NSPathUtilities.h 函数 NSTemporaryDirectory 和 NSProcessInfo 方法 globallyUniqueString，向 NSString 添加一个名为 TempFiles 的类别，并在其中定义一个名为 temporaryFileName 的方法，该方法每次调用时都返回一个不同的、唯一的文件名。

- 6. 修改程序 16.7，使文件每次读取和写入 kBufSize 个字节，其中 kBufSize 在程序开头定义。请务必在大文件（即大于 kBufSize 字节的文件）上测试程序。

- 7. 打开一个文件，每次读取其内容 128 个字节，并将其写入终端。使用 NSFileHandle 的 fileHandleWithStandardOutput 方法获取终端输出的句柄。

- 8. 一个字典作为属性列表存储在此 URL：http://bit.ly/aycNwd。编写一个程序来读取此字典的内容并显示其内容。字典包含什么数据？





# 内存管理

在本书中，我们一直关注内存管理这一主题。到现在，你应该已经明白在什么情况下需要负责释放对象，什么情况下不需要。尽管本书中的示例都很简单，但我们一直强调关注内存管理的重要性，以传授良好的编程实践并开发无泄漏的程序。

根据你编写的应用程序类型，谨慎使用内存可能至关重要。例如，如果你正在编写一个交互式绘图应用程序，该程序在运行过程中会创建许多对象，你必须确保程序在运行过程中不会继续消耗更多的内存资源。在这种情况下，明智地管理这些资源并在不再需要时释放它们就成为你的责任。这意味着在程序执行期间释放资源，而不是仅仅等到结束。

在本章中，你将更详细地了解Foundation的内存分配策略。这涉及对自动释放池和保留对象概念的更深入讨论。你还将了解对象的引用计数或保留计数。最后，我们将讨论一种称为垃圾回收的机制，它减轻了在使用完对象后需要保留并随后释放对象的负担。然而，正如你将看到的，垃圾回收不能用于iOS应用程序，因此你仍然必须理解本书中描述的内存管理技术（本章将更详细地介绍）。

### 自动释放池

你在本书第二部分的先前程序示例中已经熟悉自动释放池了。在处理Foundation程序时，你必须设置此池才能使用Foundation对象。这个池是系统用来跟踪你的对象以便稍后释放的地方。正如你所看到的，你的应用程序可以通过如下调用设置此池：

```
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
```

池设置好后，Foundation会自动将某些数组、字符串、字典和其他对象添加到此池中。当你使用完池后，可以通过向其发送drain消息来释放它所使用的内存：

```
[pool drain];
```

自动释放池之所以得名，是因为任何标记为自动释放并因此记录在池中的对象，在池本身被释放时都会自动释放。事实上，你的程序中可以有多个自动释放池，并且它们也可以嵌套。

如果你的程序生成大量临时对象（在循环内执行代码时很容易发生这种情况），你可能需要在程序中创建多个自动释放池。例如，以下代码片段说明了如何设置自动释放池来释放for循环每次迭代创建的临时对象：

```
NSAutoreleasePool *tempPool;
...
for (i = 0; i < n; ++i) {
    tempPool = [[NSAutoreleasePool alloc] init];
    ... // lots of work with temporary objects here
    [tempPool drain];
}
```

请注意，自动释放池不包含实际对象本身——只包含在池被drain时要释放的对象的引用。

你可以通过向对象发送autorelease消息，将其添加到当前自动释放池中以便稍后释放：

```
[myFraction autorelease];
```

系统随后将myFraction添加到自动释放池中以便稍后自动释放。正如你将看到的，autorelease方法对于从方法内部标记对象以便稍后处理非常有用。

### 引用计数

当我们讨论基本Objective-C对象类NSObject时，我们指出内存是通过alloc方法分配的，并可以随后通过release消息释放。不幸的是，事情并不总是那么简单。一个运行中的应用程序可以在多个地方引用你创建的对象；例如，对象也可以存储在数组中或由其他地方的实例变量引用。在确定所有人都已使用完该对象之前，你无法释放对象所使用的内存。

幸运的是，Foundation框架提供了一种优雅的解决方案来跟踪对象的引用数量。它涉及一种称为引用计数的相当直接的技术。概念如下：当创建对象时，其引用计数设置为1。每次你需要确保对象被保留时，你通过向其发送retain消息将其引用计数加1，如下所示：

```
[myFraction retain];
```

Foundation框架中的一些方法也会增加此引用计数，例如当对象被添加到数组时。

当你不再需要对象时，你通过向其发送release消息将其引用计数减1，如下所示：

```
[myFraction release];
```

当对象的引用计数达到0时，系统知道该对象不再需要了（因为在理论上，它不再被引用），因此会释放（deallocate）其内存。这是通过向对象发送dealloc消息来完成的。

该策略的成功运行需要你作为程序员的勤勉，以确保在程序执行期间适当地增加和减少引用计数。系统处理其中的一部分，但不是全部，正如你将看到的。

让我们更详细地看一下引用计数。可以向对象发送retainCount消息以获取其引用（或保留）计数。你永远不需要使用此方法，但它在这里用于说明目的很有用（参见程序17.1）。请注意，它返回类型为NSUInteger的无符号整数。

### 程序 17.1

```
// Introduction to reference counting

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSNumber    *myInt = [[NSNumber alloc] initWithInteger: 100];
    NSNumber    *myInt2;
    NSMutableArray *myArr = [NSMutableArray array];

    NSLog (@"myInt retain count = %lx",
        (unsigned long) [myInt retainCount]);

    [myArr addObject: myInt];
    NSLog (@"After adding to array = %lx",
        (unsigned long) [myInt retainCount]);

    myInt2 = myInt;
    NSLog (@"After assignment to myInt2 = %lx",
        (unsigned long) [myInt retainCount]);

    [myInt retain];
    NSLog (@"After retain = %lx",
        (unsigned long) [myInt retainCount]);
    NSLog (@"myInt2 after retain = %lx",
        (unsigned long) [myInt2 retainCount]);

    [myInt release];
    NSLog (@"After release = %lx",
           (unsigned long) [myInt retainCount]);

    [myArr removeObjectAtIndex: 0];
    NSLog (@"After removal from array = %lx",
           (unsigned long) [myInt retainCount]);

    [myInt2 release];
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

NSNumber对象myInt被设置为整数值100，输出显示它的初始保留计数为1。接下来，该对象使用addObject:方法被添加到数组myArr中。请注意，其引用计数随后变为2。addObject:方法会自动完成此操作；如果你查看addObject:方法的文档，你会在那里看到这一事实的描述。将对象添加（或插入）到任何类型的集合中都会增加其引用计数。这意味着如果你随后释放已添加的对象，它仍将来自数组中的有效引用，并且不会被deallocate。

接下来，你将myInt赋值给myInt2。请注意，这不会增加引用计数——这可能意味着以后会出现潜在问题。例如，如果myInt的引用计数被减到0并释放其空间，myInt2将拥有一个无效的对象引用（请记住，将myInt赋值给myInt2不会复制实际对象——只复制指向对象所在位置的内存指针）。

因为myInt现在有另一个引用（通过myInt2），你通过向其发送retain消息将其引用计数加1。这在程序17.1的下一行中完成。如你所见，在发送retain消息后，其引用计数变为3。第一个引用是实际对象本身，第二个来自数组，第三个来自赋值。虽然将元素存储在数组中会自动增加引用计数，但将其赋值给另一个变量不会，因此你必须自己执行此操作。从输出中注意到，myInt和myInt2的引用计数都是3；这是因为它们都引用内存中的同一个对象。

假设你已在程序中使用完myInt对象。你可以通过向对象发送release消息来告知系统。如你所见，其引用计数随后从3回到2。因为它不是0，所以对该对象的其他引用...



对象（来自数组和通过 myInt2）仍然有效。只要对象的引用计数不为零，系统就不会释放该对象所使用的内存。

如果使用 `removeObjectAtIndex:` 方法从数组 `myArr` 中移除第一个元素，你会发现 `myInt` 的引用计数会自动递减到 1。一般来说，从任何集合中移除对象都会产生递减其引用计数的副作用。这意味着下面的代码序列可能会导致问题：

```
myInt = [myArr objectAtIndex: 0];
...
[myArr removeObjectAtIndex: 0]
...
```

这是因为，在这种情况下，`myInt` 引用的对象在调用 `removeObjectAtIndex:` 方法后可能会变得无效，如果其引用计数被递减到 0 的话。当然，解决方法是在从数组中获取 `myInt` 后对其进行 retain，这样其他地方对其引用的变化就无关紧要了。

如前所述，一般来说，“添加”或“插入”对象的方法通常会对这些对象进行 retain。这是为了确保对象保持存在，不会在其他地方被意外释放。从某种意义上说，当你 retain 一个对象时，你就在该对象上声明你的所有权，以确保它不会被他人销毁。

在 iOS 应用程序中，诸如 `views`（即包含通常在 iOS 设备屏幕上绘制的图形、图像等的容器）之类的对象，常常被添加到现有视图的子视图中（存在一个视图层次结构，你将在深入 iOS 应用程序开发后了解更多）。这可能是你在这样的应用程序中看到的典型代码序列：

```
[myView addSubview: anotherView];
[anotherView release];
```

由于 `addSubview:` 方法会对作为其参数传递的视图进行 retain，因此可以释放 `anotherView`，而无需担心它被销毁。

另一方面，你可以稍后使用类似这样的方法调用来移除你添加的那个子视图：

```
[anotherView removeFromSuperview];
```

与集合一样，这里视图一旦从视图层次结构中移除就会被释放。如果程序在其他地方没有对 `anotherView` 进行 retain，随后对其的引用可能会导致应用程序崩溃。

## 引用计数与字符串

程序 17.2 展示了引用计数对字符串对象的工作方式。

### 程序 17.2

```
// Reference counting with string objects

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *myStr1 = @"Constant string";
    NSString *myStr2 = [NSString stringWithString: @"string 2"];
    NSMutableString *myStr3 = [NSMutableString stringWithString: @"string 3"];
    NSMutableArray *myArr = [NSMutableArray array];
    NSLog (@"Retain count: myStr1: %lx, myStr2: %lx, myStr3: %lx",
           (unsigned long) [myStr1 retainCount],
           (unsigned long) [myStr2 retainCount],
           (unsigned long) [myStr3 retainCount]);
    [myArr addObject: myStr1];
    [myArr addObject: myStr2];
    [myArr addObject: myStr3];
    NSLog (@"Retain count: myStr1: %lx, myStr2: %lx, myStr3: %lx",
           (unsigned long) [myStr1 retainCount],
           (unsigned long) [myStr2 retainCount],
           (unsigned long) [myStr3 retainCount]);
    [myStr1 retain];
    [myStr2 retain];
    [myStr3 retain];
    NSLog (@"Retain count: myStr1: %lx, myStr2: %lx, myStr3: %lx",
           (unsigned long) [myStr1 retainCount],
           (unsigned long) [myStr2 retainCount],
           (unsigned long) [myStr3 retainCount]);
    // Bring the reference count of myStr3 back down
    [myStr3 release];
    [pool drain];
    return 0;
}
```

### 程序 17.2 输出

```
Retain count: myStr1: ffffffffffffffff, myStr2: ffffffffffffffff, myStr3: 1
Retain count: myStr1: ffffffffffffffff, myStr2: ffffffffffffffff, myStr3: 2
Retain count: myStr1: ffffffffffffffff, myStr2: ffffffffffffffff, myStr3: 3
```

NSString 对象 myStr1 被赋值为 NSConstantString @"Constant string"。常量字符串在内存中的分配方式与其他对象不同。常量字符串不使用引用计数机制，因为它们永远不会被释放。这就是为什么当向 myStr1 发送 retainCount 消息时，它返回的值为 0xFFFFFFFFFFFFFFFF。

同样的情况也适用于用常量字符串初始化的不可变字符串对象。它也没有有意义的保留计数，这一点由 myStr2 显示的保留计数所证实。

**注意**

在这里，系统很聪明，能够确定不可变字符串对象是由常量字符串对象初始化的。在 Leopard 发布之前，并未进行此项优化，myStr2 将会有一个正常的保留计数。

*在语句中*

```
NSMutableString *myStr3 = [NSMutableString stringWithString: @"string 3"];
```

@"string 3"。字符串的副本被设置为由常量字符串 @"string 3" 的副本构成的字符串。必须制作字符串的副本，因为向 NSMutableString 类发送了 stringWithString: 消息，表明字符串的内容在程序执行过程中可能会发生变化。由于常量字符串的内容不能更改，系统不能仅仅将 myStr3 变量指向常量字符串 @"string 3"，就像对 myStr2 所做的那样。

因此，字符串对象 myStr3 确实有一个有意义的引用计数，这一点由输出所证实。可以通过将此字符串添加到数组中或向其发送 retain 消息来更改其引用计数，这一点由最后两个 NSLog 调用的输出所证实。Foundation 的 stringWithString: 方法在创建此对象时将其添加到了自动释放池中。Foundation 的数组方法也将数组 myArr 添加到了池中。

在自动释放池本身被释放之前，myStr3 被释放。这使其引用计数降至 2。然后，自动释放池的释放将该对象的引用计数递减至 0，导致其被释放内存。这是如何发生的呢？当自动释放池被释放时，池中的每个对象都会为每次收到 autorelease 消息而收到一条 release 消息。因为字符串对象 myStr3 在 stringWithString: 方法创建它时被添加到了自动释放池中，所以它会收到一条 release 消息。这使其引用计数降至 1。当自动释放池中的一个数组被释放时，其每个元素也会被释放。因此，当 myArr 从池中被释放时，其每个元素（包括 myStr3）都会收到 release 消息。这使其引用计数降至 0，从而导致其被释放内存。

你必须小心，不要过度释放对象。在程序 17.2 中，如果在池被释放之前将 myStr3 的引用计数降至 2 以下，池最终将持有一个无效对象的引用。然后，当池被释放时，对无效对象的引用很可能会导致程序以段错误异常终止。

## 实例变量

在处理实例变量时，你也必须注意对象引用。例如，回顾 AddressCard 类中的 setName: 方法：

```
- (void) setName: (NSString *) theName
{
    if (name != theName) {
        [name release];
        name = [[NSString alloc] initWithString: theName];
    }
}
```

假设我们以这种方式定义了 setName:，并且不让它获取其 name 对象的所有权：

```
- (void) setName: (NSString *) theName
{
    name = theName;
}
```

这个版本的方法获取一个表示人名的字符串，并将其存储在 name 实例变量中。这看起来足够简单，但请考虑以下方法调用：

```
NSString *newName;
[myCard setName: newName];
...
```

假设 newName 是你想添加到地址卡中的人名的临时存储空间，并且稍后你想释放它。你认为 myCard 中的 name 实例变量会发生什么？它的 name 字段将不再有效，因为它将引用一个已被销毁的对象。这就是为什么你的类需要拥有自己的成员对象。你不必担心这些对象会被意外释放或修改。

接下来的几个示例将更详细地说明这一点。让我们先定义一个名为 ClassA 的新类，它具有一个实例变量：一个名为 attr 的字符串对象。你只需为这个变量编写 setter 和 getter 方法。我们在这里不合成这些方法，而是亲自编写它们，以便清楚地了解正在发生的事情。

### 程序 17.3

```
// Introduction to reference counting

#import <Foundation/Foundation.h>

@interface ClassA: NSObject
{
    NSString *attr;
}

- (void) setStr: (NSString *) s;
- (NSString *) str;
@end

@implementation ClassA
- (void) setStr: (NSString *) s
{
    str = s;
}

-(NSString *) str
{
    return str;
}
@end
```





```objective-c
int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSMutableString *myStr = [NSMutableString stringWithString: @"A string"];
    ClassA *myA = [[ClassA alloc] init];

    NSLog (@"myStr retain count: %lx", [myStr retainCount]);

    [myA setStr: myStr];
    NSLog (@"myStr retain count: %lx", [myStr retainCount]);
    NSLog (@"myStr retain count: %lx", [myStr retainCount]);

    [myA release];
    [pool drain];

    return 0;
}
```

## 程序 17.3 输出

myStr retain count: 1
myStr retain count: 1

该程序仅分配一个名为 myA 的 ClassA 对象，然后调用 setter 方法将其设置为 myStr 指定的 NSString 对象。myStr 的引用计数在调用 setStr: 方法之前和之后都是 1，这正如你所料，因为该方法只是将其参数的值存储在其实例变量 str 中。然而，再次强调，如果程序在调用 setStr: 方法后释放了 myStr，那么存储在 str 实例变量中的值将变得无效，因为其引用计数将递减到 0，占用该对象引用的内存空间将被释放。

这种情况在程序 17.3 中当自动释放池被释放时发生。尽管我们没有显式地将其添加到该池中，但当我们使用 stringWithString: 方法创建字符串对象 myStr 时，该方法将其添加到了自动释放池。当池被释放时，myStr 被释放了。因此，在池被释放后任何尝试访问它的行为都是无效的。

程序 17.4 对 setStr: 方法进行了修改，以保留 str 的值。这可以防止其他人稍后释放 str 引用的对象。

## 程序 17.4

```objective-c
// Retaining objects

#import <Foundation/Foundation.h>

@interface ClassA: NSObject
{
    NSString *str;
}

- (void) setStr: (NSString *) s;
- (NSString *) str;
@end
```

```objective-c
@implementation ClassA
- (void) setStr: (NSString *) s
{
    str = s;
    [str retain];
}

- (NSString *) str
{
    return str;
}

@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableString *myStr = [NSMutableString stringWithString: @"A string"];
    ClassA *myA = [[ClassA alloc] init];

    NSLog (@"myStr retain count: %lx", [myStr retainCount]);

    [myA setStr: myStr];
    NSLog (@"myStr retain count: %lx", [myStr retainCount]);

    [myStr release];
    NSLog (@"myStr retain count: %lx", [myStr retainCount]);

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

你可以看到，在调用 setStr: 方法后，myStr 的引用计数增加到 2，因此这个特定问题已得到解决。随后在程序中释放 myStr 使其通过实例变量的引用仍然有效，因为其引用计数仍为 1。

因为你在程序中使用 alloc 分配了 myStr，你仍然有责任自行释放它。与其担心自己释放它，不如通过向其发送 autorelease 消息将其添加到自动释放池：

```objective-c
[myA autorelease];
```

如果你愿意，可以在对象分配后立即执行此操作。请记住，将对象添加到自动释放池并不会释放它或使其无效；它只是将其标记为稍后释放。你可以继续使用该对象，直到它被释放，这发生在池被释放时，前提是此时该对象的引用计数变为 0。

你可能已经发现了一些潜在问题。你的 setStr: 方法确实完成了保留其作为参数获得的字符串对象的工作，但该字符串对象何时被释放呢？另外，你正在覆盖的实例变量 str 的旧值呢？你不应该释放其值以释放内存吗？程序 17.5 为这个问题提供了解决方案。

## 程序 17.5

```objective-c
// Import to reference counting

#import <Foundation/Foundation.h>

@interface ClassA: NSObject
{
    NSString *str;
}

-(void) setStr: (NSString *) s;
-(NSString *) str;
-(void) dealloc;
@end

@implementation ClassA
-(void) setStr: (NSString *) s
{
    // free up old object since we’re done with it
    [str autorelease];

    // retain argument in case someone else releases it
    str = [s retain];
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
@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableString *myStr =
        [NSMutableString stringWithString: @"A string"];
    ClassA *myA = [[ClassA alloc] init];

    NSLog (@"myStr retain count: %x", [myStr retainCount]);
    [myA autorelease];
```

```objective-c
[myA setStr: myStr];
NSLog (@"myStr retain count: %x", [myStr retainCount]);

[pool drain];
return 0;
}
```

## 程序 17.5 输出

```
myStr retain count: 1
myStr retain count: 2
ClassA dealloc
```

setStr: 方法首先获取当前存储在 str 实例变量中的内容并将其自动释放。也就是说，它使其可供稍后释放。如果该方法在程序执行过程中可能被多次调用，以将同一实例变量设置为不同值，这一点很重要。每次存储新值时，都应将旧值标记为释放。在旧值被自动释放后，新值会被保留并存储在 str 字段中。消息表达式

```objective-c
str = [s retain];
```

利用了 retain 方法返回其接收者这一事实。

dealloc 方法并不新鲜；你在第 15 章“数字、字符串和集合”中使用 AddressBook 和 AddressCard 类时已经遇到过它。重写 dealloc 为你提供了一种整洁的方式，在 str 实例变量引用的最后一个对象即将释放其内存时（即当其引用计数变为 0 时）将其处置。在这种情况下，系统会调用从 NSObject 继承的 dealloc 方法。对于你在方法中保留、使用 alloc 分配或复制（使用下一章讨论的一种复制方法）的对象，你可能需要重写 dealloc，以便有机会释放它们。语句

```objective-c
[str release];
[super dealloc];
```

首先释放 str 实例变量，然后调用父类的 dealloc 方法以完成工作。

NSLog 调用被放置在 dealloc 方法内部，以便在调用时显示一条消息。我们这样做只是为了验证当自动释放池被释放时，ClassA 对象是否被正确释放。

你可能已经发现 setter 方法 setStr: 的最后一个陷阱。再看一遍程序 17.5。假设在调用 setStr 后，myStr 中的一个或多个字符被更改了。对 myStr 引用的字符串所做的更改也会影响实例变量引用的字符串，因为它们引用同一个对象。请再读一遍最后一句，以确保你理解这一点。还要意识到，将 myStr 设置为完全新的字符串对象不会引起这个问题。只有当字符串的一个或多个字符以某种方式被修改时，才会出现这个问题。

解决这个特定问题的方法是，如果你想保护字符串并使其完全独立于 setter 的参数，就在 setter 内部创建该字符串的一个新副本。这就是为什么你在第 15 章的 setName: 和 setEmail: AddressCard 方法中选择复制 name 和 email 成员的原因。

## 自动释放示例

让我们看看本章的最后一个程序示例，以确保你真正理解引用计数、保留以及释放/自动释放对象的工作原理。请检查程序 17.6，它定义了一个名为 Foo 的示例类，具有一个实例变量和仅继承的方法。

## 程序 17.6

```objective-c
#import <Foundation/Foundation.h>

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
    Foo *myFoo = [[Foo alloc] init];

    NSLog (@"myFoo retain count = %lx",
        (unsigned long) [myFoo retainCount]);

    [pool drain];
    NSLog (@"after pool drain = %lx", (unsigned long) [myFoo retainCount]);

    pool = [[NSAutoreleasePool alloc] init];
    [myFoo autorelease];
    NSLog (@"after autorelease = %lx",
        (unsigned long) [myFoo retainCount]);

    [myFoo retain];
    NSLog (@"after retain = %lx", (unsigned long) [myFoo retainCount]);

    [pool drain];
    NSLog (@"after second pool drain = %lx",
        (unsigned long) [myFoo retainCount]);
```


```
[myFoo release];
return 0;
}
```

### 程序 17.6 输出

```
myFoo retain count = 1
after pool drain = 1
after autorelease = 1
after retain = 2
after second pool drain = 1
```

该程序分配一个新的 Foo 对象并将其赋值给变量 myFoo。其初始引用计数为 1，如你之前所见。该对象尚未加入自动释放池，因此释放池不会使该对象失效。随后分配一个新池，并通过向 myFoo 发送 autorelease 消息将其添加到池中。请再次注意，其引用计数不会改变，因为将对象添加到自动释放池不会影响其引用计数——它只是将其标记为稍后释放。

接下来，你向 myFoo 发送一条 retain 消息。这会将其引用计数更改为 2。当你第二次随后释放池时，myFoo 的引用计数会减 1，因为它之前已收到一条 autorelease 消息，因此在池被释放时会收到一条 release 消息。

由于 myFoo 在池被释放前已被保留，因此递减后的引用计数仍大于 0。因此，myFoo 经受住了池释放，仍然是一个有效对象。当然，你现在必须自己释放它，我们在程序 17.6 中这样做，以便正确清理并避免内存泄漏。

如果自动释放池的解释对你来说仍然有些模糊，请重新阅读本段。当你理解程序 17.6 时，你将彻底理解自动释放池及其工作原理。

## 内存管理规则总结

让我们总结一下你在本章中学到的关于内存管理的内容：

- 发送 release 消息不一定会销毁对象。当对象的引用计数递减到 0 时，对象会被销毁。系统通过向对象发送 dealloc 消息来释放其内存。

- 如果你需要保留对象以确保它不会被他人销毁，则应对其执行 retain 操作。使用完对象后，请务必将其释放。

- 释放你已保留或使用 copy、mutableCopy、alloc 或 new 方法创建的任何对象。这包括具有 retain 或 copy 属性的属性。你可以覆盖 dealloc，在对象即将销毁时释放你的实例变量。

- 自动释放池在池本身被释放时提供对象的自动释放。系统通过向池中每个对象发送 release 消息来实现这一点，每次该对象被 autorelease 过就发送一次。自动释放池中引用计数降至 0 的每个对象都会收到一条 dealloc 消息以销毁该对象。

- 如果你在方法中不再需要某个对象但需要返回它，请向其发送一条 autorelease 消息以将其标记为稍后释放。autorelease 消息不会影响对象的引用计数。

- 当你的应用程序终止时，你的对象占用的所有内存都会被释放，无论它们是否在自动释放池中。

- 当你开发 Cocoa 或 iOS 应用程序时，自动释放池会在程序执行期间被创建和释放（每次发生事件时都会发生这种情况）。在这种情况下，如果你希望确保你的对象在自动释放池被释放时能够经受住自动释放，你需要对其执行 retain 操作。所有引用计数大于其收到的 autorelease 消息数量的对象都将经受住池的释放。

## 关于事件循环和内存分配的更多内容

如前一节所述，Cocoa 和 iOS 应用程序运行在所谓的运行循环或事件循环中。通常可以将事件视为由你显式执行某个操作（例如，你在 iPhone 上按下一个按钮）或隐式操作（例如，有东西通过网络到达）所发起的事情。为了处理新事件，系统会创建一个新的自动释放池，并可能调用你应用程序中的某个方法来处理它。当你处理完事件后，你将从方法返回，系统将等待下一个事件发生。但是，在此之前，你的系统会释放自动释放池。这意味着，你在处理该事件时创建的任何自动释放对象都会被销毁，除非你已对这些对象执行 retain 操作，以便它们能够经受住池的释放。

请看下面取自 iOS 应用程序的接口部分。在这里，我们定义了一个名为 myView 的类，其中包含一个名为 data 的实例变量：

```
#import <UIKit/UIKit.h>
@interface myView : UIView
{
    NSMutableArray *data;
}
@property (nonatomic, retain) NSMutableArray *data;
@end
```

假设我们在实现部分为 data 变量合成访问器方法。进一步假设我们有一个名为 viewDidLoad 的方法，每当我们的视图加载到内存中时，系统都会调用它（你在学习 iOS 应用程序编程时会了解更多相关内容。目前，这些细节不那么重要）。

假设在你的 viewDidLoad 方法中，你想要分配你的 data 数组，因此你在该方法中插入以下行：

```
data = [NSMutableArray array];
```

如你所知，array 方法会创建一个自动释放的数组，你将其直接赋值给实例变量 data。问题是，当前事件处理完成后，该数组就会被销毁。这是因为它被添加到一个在事件循环结束时会被释放的自动释放池中。为了确保数组能够经受住事件循环，你有几种替代方案。以下是三行可用的替代代码：

```
data = [[NSMutableArray array] retain]; // survives draining of pool
```

- 或

```
data = [[NSMutableArray alloc] init]; // not autoreleased
```

- 或

```
data = [NSMutableArray array]; // uses the setter method
```

在最后一种情况下，由于 data 属性具有 retain 属性，自动释放的数组会被保留（请记住，为 self.data 赋值会导致使用设置器）。请注意，在所有三种情况下，你都必须覆盖 dealloc 来释放你的数组：

```
- (void) dealloc {
    [data release];
    [super dealloc];
}
```

在许多情况下，使用框架方法创建新对象时，你可以在创建自动释放对象和创建 alloc 对象之间进行选择。如果你的应用程序在事件循环结束和池被释放之前会创建许多对象，你可能希望使用 alloc 方法。这样，你可以在使用完对象后立即释放它们，而无需等待事件处理结束。这可能意味着你的应用程序是因为内存耗尽而被系统终止，还是运行良好，因此这可能是一个重要的考虑因素。在这些情况下，分析你的应用程序在处理事件时创建多少对象可能是值得的。

表 17.1 显示了一些分配自动释放对象的方法示例，以及使用 alloc 分配它们的相应方式。

### 表 17.1 分配对象的方法选择

| 自动释放对象 | 你拥有的对象 |
|---|---|
| [NSMutableDictionary dictionary] | [[NSMutableDictionary alloc] init] |
| [NSArray arrayWithObjects: o1, o2, ... nil] | [[NSArray alloc] initWithObjects: o1, o2, ... nil] |
| [UIImage imageWithData: o1, o2, ... nil] | [[UIImage alloc] initWithData: o1, o2, ... nil] |
| [NSString stringWithString: o1, o2, ... nil] | [[NSString alloc] initWithString: o1, o2, ... nil] |

## 查找内存泄漏

随着你开发更复杂的应用程序，你会发现可能会遇到这样的情况：随着应用程序继续运行，内存使用量持续增长。这可能是由你创建但忘记释放的对象引起的。问题是找出如何找到这些对象，以便你可以纠正问题。通过从 Xcode 的 Product 菜单中选择 Analyze 选项，你可以让代码针对各种问题进行分析。该分析器能够检测的事情之一是简单的内存泄漏。例如，它可以找到你 alloc 了但忘记释放的对象。所以先试试这个。

如果分析器没有帮助，你应该学习如何使用 Instruments。Instruments 是一个非常强大的工具，可以在应用程序运行时监控其内存分配，并帮助追踪内存泄漏。Apple 提供了使用 Instruments 的用户指南，你可以参考该指南开始使用这个强大的工具。

## 垃圾回收

到目前为止，在本书中，你一直在创建在内存管理运行时环境中运行的程序。前几节总结的内存管理规则适用于这种环境，在这种环境中，你需要处理自动释放池、与保留和释放对象相关的问题以及对象所有权。

从 Objective C 2.0 开始，一种称为垃圾回收的替代内存管理形式可用。使用垃圾回收，你不必担心保留和释放对象、自动释放池或保留计数。系统会自动跟踪哪些对象拥有哪些其他对象，并在程序执行期间需要空间时自动释放（或垃圾回收）不再被引用的对象。

如果事情可以那么简单，为什么我们不在整本书中都利用垃圾回收，跳过所有关于内存管理的讨论呢？有三个原因：首先，即使在支持垃圾回收的环境中，最好也要知道谁拥有你的对象，并跟踪你何时不再需要它们。这会让你在编写代码时更加严谨，因为你会理解对象之间的关系以及它们在程序中的生命周期。





第二个原因，如前所述，是 iOS 运行时环境不支持垃圾回收，因此在为该平台开发程序时你没有选择。

第三个原因适用于你，如果你计划编写库例程、插件或共享代码。由于该代码可能被加载到支持垃圾回收或不支持垃圾回收的进程中，因此它必须能够在两种环境下工作。这意味着，你需要使用本书中描述的内存管理技术来编写代码。这也意味着你需要在启用和禁用垃圾回收的情况下测试你的代码。

如果你决定使用垃圾回收，则在使用 Xcode 构建程序时必须将其打开。你可以通过“项目，编辑项目设置”菜单来完成此操作。在“GCC 4.x—代码生成”设置下，你会看到一个名为 Objective-C 垃圾回收的设置。将其从默认值“不支持”更改为“必需”指定你的程序将启用自动垃圾回收进行构建（参见图 17.1）。

![](img/5fde706c2403471710635b881cbb8ab4_432_0.png)

图 17.1 启用垃圾回收。

启用垃圾回收后，你的程序仍然可以发出 retain、autorelease、release 和 dealloc 方法调用。但是，它们都会被忽略。这样一来，你可以开发出既能在内存管理环境下运行，也能在垃圾回收环境下运行的程序。然而，这也意味着，如果你的代码需要在两种环境下运行，那么你在提供的 dealloc 方法中就不能执行任何操作。这是因为，如前所述，启用垃圾回收时，dealloc 调用会被忽略。

> **注意**
> 
> 本章描述的内存管理技术足以应对大多数应用程序。然而，在更高级的情况下，例如编写多线程应用程序时，你可能需要做更多。

## 练习

- 1. 编写一个程序，测试在字典中添加和删除条目对你添加和删除的对象的引用计数的影响。

- 2. 你认为 NSArray 的 replaceObjectAtIndex:withObject: 方法对数组中被替换对象的引用计数会有什么影响？它对放入数组中的对象会有什么影响？编写一个程序来测试。然后查阅有关此方法的文档以验证你的结果。

- 3. 回到你在第一部分“Objective-C 语言”中使用过的 Fraction 类。为方便起见，它列在第 21 章“编写 iOS 应用程序”中。修改各种 MathOps 类别方法，将每个操作产生的分数添加到自动释放池中。完成后，你能写出类似这样的语句吗：[fractionA add: fractionB] print；而不泄漏内存？解释你的答案。

- 4. 选择本书中的任意两个程序，在启用垃圾回收的情况下使用 Xcode 构建并运行它们。验证当垃圾回收开启时，retain、autorelease 和 release 等方法调用会被忽略。

*此页故意留空*

# 复制对象

本章讨论复制对象所涉及的一些细微差别。我们介绍浅拷贝与深拷贝的概念，并讨论如何在 Foundation 框架下制作副本。

第 8 章“继承”讨论了当你使用简单的赋值语句将一个对象赋给另一个对象时会发生什么，例如：

```
origin = pt;
```

在此示例中，origin 和 pt 都是我们这样定义的 XYPoint 对象：

```
@interface XYPoint: NSObject
{
    int x;
    int y;
}
...
@end
```

请记住，赋值的效果只是将对象 pt 的地址复制到 origin。在赋值操作结束时，两个变量都指向内存中的同一位置。使用诸如下面的消息更改实例变量时：

```
[origin setX: 100 andY: 200];
```

这会更改 origin 和 pt 变量所引用的 XYPoint 对象的 x、y 坐标，因为它们都引用内存中的同一个对象。

同样的情况也适用于 Foundation 对象：将一个变量赋给另一个变量只是创建对另一个对象的引用（但不会增加引用计数，如第 17 章“内存管理”中所述）。因此，如果 dataArray 和 dataArray2 都是 NSMutableArray 对象，以下语句将从两个变量都引用的同一数组中删除第一个元素：

```
dataArray2 = dataArray;
[dataArray2 removeObjectAtIndex: 0];
```

## copy 和 mutableCopy 方法

Foundation 类实现了名为 copy 和 mutableCopy 的方法，你可以使用它们来创建对象的副本。这是通过实现符合 <NSCopying> 协议的方法来完成的，用于制作副本。如果你的类需要区分对象的可变副本和不可变副本，你还必须根据 <NSMutableCopying> 协议实现一个方法。你将在本节稍后学习如何做到这一点。

回到 Foundation 类的 copy 方法，给定前一节中描述的两个 NSMutableArray 对象 dataArray2 和 dataArray，语句，

```
dataArray2 = [ dataArray mutableCopy ];
```

在内存中创建 dataArray 的新副本，复制其所有元素。随后，执行语句，

```
[dataArray2 removeObjectAtIndex: 0];
```

这会从 dataArray2 中删除第一个元素，但不会从 dataArray 中删除。程序 18.1 说明了这一点。

## 程序 18.1

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray = [[NSMutableArray arrayWithObjects:
    @"one", @"two", @"three", @"four", nil];
    NSMutableArray *dataArray2;

    // simple assignment
    dataArray2 = dataArray;
    [dataArray2 removeObjectAtIndex: 0];

    NSLog (@"dataArray: ");
    for (NSString *elem in dataArray )
    NSLog (@" %@", elem);

    NSLog (@"dataArray2: ");
    for (NSString *elem in dataArray2 )
    NSLog (@" %@", elem);

    // try a copy, then remove the first element from the copy
    dataArray2 = [dataArray mutableCopy];
    [dataArray2 removeObjectAtIndex: 0];

    NSLog (@"dataArray: ");
for ( NSString *elem in dataArray )
    NSLog( @" %@ ", elem );
NSLog(@"dataArray2: ");
for ( NSString *elem in dataArray2 )
    NSLog( @" %@ ", elem );
[dataArray2 release];
[pool drain];
return 0;
}
```

## 程序 18.1 输出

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
two
three
four
dataArray2:
three
four
```

该程序定义可变数组对象 dataArray，并将其元素设置为字符串对象 @"one"、@"two"、@"three" 和 @"four"。如我们所讨论的，赋值 dataArray2 = dataArray；

只是在内存中创建对同一数组对象的另一个引用。当你从 dataArray2 中删除第一个对象，然后打印两个数组对象的元素时，第一个元素（字符串 @"one"）从两个数组对象引用中消失，这不足为奇。

接下来，你创建 dataArray 的可变副本，并将生成的副本赋给 dataArray2。这在内存中创建了两个不同的可变数组，都包含三个元素。现在，当你从 dataArray2 中删除第一个元素时，它不会影响 dataArray 的内容，正如 dataArray2 的最后输出所验证的那样。

请注意，对象的可变副本并不要求被复制的对象本身是可变的。不可变副本也是如此。你可以对可变对象制作不可变副本。

另外，在复制数组时，请注意复制操作会自动递增数组中每个元素的 retain 计数。因此，如果你复制一个数组，随后释放原始数组，副本仍然包含有效元素。

由于程序使用 mutableCopy 方法创建了 dataArray 的副本，你有责任释放其内存。上一章介绍了这样一条规则：你有责任释放使用 copy 方法创建的对象。这解释了为什么在程序 18.1 末尾附近包含了这一行：

```
[dataArray2 release];
```

## 浅拷贝与深拷贝

程序 18.1 用不可变字符串填充 dataArray 的元素（请记住，常量字符串对象是不可变的）。在程序 18.2 中，你将改用可变字符串填充，以便可以更改数组中的一个字符串。请看程序 18.2，看看你是否理解其输出。

## 程序 18.2

```
#import <Foundation/NSObject.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSString.h>
#import "Foundation/NSAutoreleasePool.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
    [NSString stringWithString: @"one"],
    [NSString stringWithString: @"two"],
    [NSString stringWithString: @"three"],
    nil];
    NSMutableArray *dataArray2;
    NSMutableString *mStr;
    NSLog (@"dataArray:  ");
    for ( NSString *elem in dataArray )
    NSLog (@" %@", elem);

    // make a copy, then change one of the strings
    dataArray2 = [dataArray mutableCopy];

    mStr = [dataArray objectAtIndex: 0];
    [mStr appendString: @" ONE"];

    NSLog (@"dataArray:  ");
    for ( NSString *elem in dataArray )
    NSLog (@" %@", elem);
    NSLog (@"dataArray2:  ");
    for ( NSString *elem in dataArray2 )
    NSLog (@" %@", elem);

    [dataArray2 release];
    [pool drain];
    return 0;
}
```




## 程序 18.2 输出

```
dataArray:
one
two
three
dataArray:
one
ONE
two
three
dataArray2:
one
two
three
```

你使用以下语句检索了 dataArray 的第一个元素：

```
mStr = [dataArray objectAtIndex: 0];
```

然后你使用以下语句将字符串 @"ONE" 追加到它：

```
[mStr appendString: @" ONE"];
```

请注意，原始数组及其副本的第一个元素的值：两者都被修改了。也许你能理解为什么 dataArray 的第一个元素被更改了，但不明白为什么它的副本也被更改了。当你从集合中获取一个元素时，你得到的是对该元素的新引用，而不是一个新副本。因此，当在 dataArray 上调用 objectAtIndex: 方法时，返回的对象指向内存中与 dataArray 第一个元素相同的对象。随后修改字符串对象 mStr 会产生副作用，也会更改 dataArray 的第一个元素，如输出所示。

但是你制作的副本呢？为什么它的第一个元素也被更改了？这与默认情况下副本是浅拷贝这一事实有关。因此，当使用 mutableCopy 方法复制数组时，内存中为新数组对象分配了空间，并将各个元素复制到新数组中。但是，将数组中的每个元素从原始位置复制到新位置，只是意味着将数组中一个元素的引用复制到另一个元素。其净结果是两个数组的元素引用内存中的相同字符串。这与将一个对象赋值给另一个对象没有区别，我们在本章开头已经介绍过。

要对数组中的每个元素制作不同的副本，你必须执行深拷贝。

这意味着制作数组中每个对象内容的副本，而不仅仅是对对象引用的副本（并思考如果数组的一个元素本身就是一个数组对象，这意味着什么）。但是，当你对 Foundation 类使用 copy 或 mutableCopy 方法时，默认情况下不会执行深拷贝。在第 19 章，“归档”中，我们将向你展示如何使用 Foundation 的归档功能来创建对象的深拷贝。

例如，当你复制一个数组、字典或集合时，你会得到这些集合的新副本。但是，如果你想对一个集合进行更改但不更改其副本，你可能需要自己制作各个元素的副本。例如，如果你想在程序 18.2 中更改 dataArray2 的第一个元素但不更改 dataArray，你可以制作一个新字符串（使用诸如 stringWithString: 之类的方法），并将其存储在 dataArray2 的第一个位置，如下所示：

```
mStr = [NSMutableString stringWithString: [dataArray2 objectAtIndex: 0]];
```

然后你可以对 mStr 进行更改，并使用 replaceObjectAtIndex:withObject: 方法将其添加到数组中，如下所示：

```
[mStr appendString: @"ONE"];
[dataArray2 replaceObjectAtIndex: 0 withObject: mStr];
```

希望你意识到，即使在数组中替换了对象后，mStr 和 dataArray2 的第一个元素仍然引用内存中的同一个对象。因此，程序中对 mStr 的后续更改也会更改数组的第一个元素。如果这不是你想要的，你可以随时释放 mStr 并分配一个新实例，因为 replaceObjectAtIndex:withObject: 方法会自动保留添加到数组中的对象。

## 实现 <NSCopying> 协议

如果你尝试在自己的类中使用 copy 方法——例如，在你的地址簿上，如下所示

```
NewBook = [myBook mutableCopy];
```

你会收到类似这样的错误消息：

```
*** -[AddressBook copyWithZone:]: selector not recognized
*** Uncaught exception:
*** -[AddressBook copyWithZone:]: selector not recognized
```

如所述，要为你自己的类实现，你需要根据 <NSCopying> 协议实现一两个方法。

我们现在展示如何向你的 Fraction 类添加一个 copy 方法，你在第一部分“Objective-C 2.0 语言”中广泛使用了该类。请注意，我们在这里描述的复制策略技术对于你自己的类来说工作良好。如果这些类是任何 Foundation 类的子类，你可能需要实现更复杂的复制策略。你必须考虑到超类可能已经实现了其自己的复制策略。

请回顾，你的 Fraction 类包含两个名为 numerator 和 denominator 的整数实例变量。要制作其中一个对象的副本，你必须为新分数分配空间，然后将两个整数的值简单地复制到新分数中。

当你实现 <NSCopying> 协议时，你的类必须实现 copyWithZone: 方法来响应复制消息。（复制消息只是向你的类发送一个参数为 nil 的 copyWithZone: 消息）。如果你想在可变副本和不可变副本之间做出区分，如我们所述，你还需要根据 <NSMutableCopying> 协议实现 mutableCopyWithZone: 方法。如果你实现了这两个方法，copyWithZone: 应该返回一个不可变副本，而 mutableCopyWithZone: 应该返回一个可变副本。制作对象的可变副本并不要求被复制的对象也必须是可变的（反之亦然）；想要制作不可变对象的可变副本是完全合理的（例如，考虑一个字符串对象）。

@interface 指令应该如下所示：

```
@interface Fraction: NSObject <NSCopying>
```

Fraction 是 NSObject 的子类并符合 NSCopying 协议。在实现文件 Fraction.m 中，为你的新方法添加以下定义：

```
-(id) copyWithZone: (NSZone *) zone
{
    Fraction *newFract = [[Fraction allocWithZone: zone] init];

    [newFract setTo: numerator over: denominator];

    return newFract;
}
```

zone 参数与你可以在程序中分配和使用的不同内存区域有关。只有当你编写分配大量内存的应用程序，并希望通过将它们分组到这些区域来优化分配时，才需要处理这些区域。你可以将传递给 copyWithZone: 的值交给一个名为 allocWithZone: 的内存分配方法。该方法在指定区域中分配内存。

在分配一个新的 Fraction 对象后，你将接收者的 numerator 和 denominator 变量复制到其中。copyWithZone: 方法应该返回对象的新副本，你在方法中就是这样做的。程序 18.3 测试你的新方法。

## 程序 18.3

```
// Copying fractions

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

## 程序 18.3 输出

2/5
1/3

该程序创建一个名为 f1 的 Fraction 对象并将其设置为 2/5。然后它调用 copy 方法来制作副本，这会向你的对象发送 copyWithZone: 消息。该方法制作一个新的 Fraction，将 f1 中的值复制到其中，并返回结果。回到 main 中，你将该结果赋值给 f2。随后将 f2 中的值设置为分数 1/3，验证这对原始分数 f1 没有影响。更改程序中读取的行

```
f2 = [f1 copy];
```

以简化为

```
f2 = f1;
```

并删除程序末尾对 f2 的 release，以查看你将获得的不同结果。

如果你的类可能被子类化，你的 copyWithZone: 方法将被继承。在这种情况下，你应该更改方法中读取的行

```
Fraction *newFract = [[Fraction allocWithZone: zone] init];
```

以读取

```
id newFract = [[[self class] allocWithZone: zone] init];
```

这样，你就从是复制接收者的类分配一个新对象。（例如，如果它已被子类化为名为 NewFraction 的类，请确保在继承的方法中分配一个新的 NewFraction 对象，而不是 Fraction 对象。）

如果你正在为一个超类也实现 <NSCopying> 协议的类编写 copyWithZone: 方法，你应该首先在超类上调用 copy 方法来复制继承的实例变量，然后包含你自己的代码来复制你可能添加到类中的任何其他实例变量（如果有）。

你必须决定是要在你的类中实现浅拷贝还是深拷贝。只需为你的类的其他用户记录它，以便他们知道。




## 在设置器和获取器方法中复制对象

每当你实现一个设置器或获取器方法时，都应该思考你在实例变量中存储了什么，你在检索什么，以及是否需要保护这些值。例如，考虑当你使用相应的设置器方法设置其中一个 AddressCard 对象的名称时：

```
newCard.name = newName;
```

假设 newName 是一个包含新卡片名称的字符串对象。假设在设置器例程中，你只是将参数赋值给相应的实例变量：

```
-(void) setName: (NSString *) theName
{
    name = theName;
}
```

那么，你认为如果程序后来改变了 newName 中包含的一些字符会发生什么（如果 newName 是一个可变字符串对象，这种情况可能发生；这样的对象可以在指定 NSString 对象的地方使用，因为前者是后者的子类）？它也会无意中改变你地址卡中的相应字段，因为两者都引用同一个字符串对象。

如你已经看到的，更安全的方法是在设置器例程中复制对象，以防止这种无意的影响。我们通过使用 alloc 方法创建一个新字符串对象，然后使用 initWithString: 将其设置为方法提供的参数值来实现这一点。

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

如果你在属性声明中指定 copy 属性，合成的方法将使用类的 copy 方法（你编写的或继承的）。因此，以下属性声明

```
@property (nonatomic, copy) NSString *name;
```

将生成一个表现如下的合成方法：

```
-(void) setName: (NSString *) theName
{
    if (theName != name) {
        [name release];
        name = [theName copy];
    }
}
```

在此处使用 nonatomic 告诉系统不要用互斥（mutually exclusive）锁保护属性访问器。编写线程安全代码的人使用互斥锁来防止两个线程同时执行相同的代码，这种情况通常会导致严重问题。但这些锁会减慢程序速度，如果你知道这段代码只会在单线程中运行，就可以避免使用它们。

如果未指定 nonatomic 或改为指定 atomic（这是默认值），则你的实例变量将受到互斥锁保护。此外，合成的获取器方法在返回值之前会保留并自动释放实例变量。在非垃圾回收环境中，这可以保护实例变量免遭设置器方法调用可能覆盖（该调用在设置新值之前释放实例变量的旧值）。获取器方法中的 retain 可确保旧值不会被释放。

> 注意
> 尽管在垃圾回收环境中 retain/autorelease 问题无关紧要（回想那些方法调用被忽略），但互斥锁问题不是。因此，如果你的代码将在多线程环境中运行，请考虑使用原子访问器方法。

关于保护实例变量值的相同讨论也适用于获取器例程。如果你返回一个可变对象，你应该确保对返回值的更改不会影响实例变量的值。在这种情况下，你可以复制实例变量并返回该副本，而不是原始值。

回到 copy 方法的实现，如果你正在复制包含不可变对象（例如，不可变字符串对象）的实例变量，你可能不需要复制对象的内容。仅仅通过保留它来创建对对象的新引用可能就足够了。例如，如果你正在为 AddressCard 类实现 copy 方法，该类包含 name 和 email 成员，以下 copyWithZone: 实现就足够了：

```
-(AddressCard *) copyWithZone: (NSZone *) zone
{
    AddressCard *newCard = [[AddressCard allocWithZone: zone] init];
    [newCard retainName: name andEmail: email];
    return newCard;
}
```

```
-(void) retainName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = [theName retain];
    email = [theEmail retain];
}
```

这里没有使用 setName:andEmail: 方法来复制实例变量，因为该方法会对其参数制作新副本，这将违背整个练习的目的。相反，你只是使用一个名为 retainName:andEmail: 的新方法保留了这两个变量。

请注意，你之所以可以在这里保留实例变量（而不是制作它们的完整副本），是因为复制卡片的所有者无法影响原始卡片的 name 和 email 成员（它们包含不可变字符串对象）。你可能需要花点时间验证这是否属实（提示：这与设置器方法有关）。

## 练习

- 1. 根据 NSCopying 协议为 AddressBook 类实现一个 copy 方法。是否也有必要实现 mutableCopy 方法？为什么或为什么不？

- 2. 修改第 8 章中定义的 Rectangle 和 XYPoint 类，使其符合 <NSCopying> 协议。为两个类都添加一个 copyWithZone: 方法。确保 Rectangle 使用 XYPoint 的 copy 方法复制其 XYPoint 成员 origin。为这些类实现可变和不可变副本是否有意义？请解释。

- 3. 创建一个 NSDictionary 字典对象，并用一些键/对象对填充它。然后制作可变和不可变副本。制作的是深拷贝还是浅拷贝？验证你的答案。

- 4. 谁负责释放本章中 copyWithZone: 方法里为新 AddressCard 分配的内存？为什么？

*本页故意留空*

在 Objective-C 术语中，归档是将一个或多个对象以一种格式保存的过程，以便以后可以恢复。通常涉及将对象写入文件，以便随后可以读取回来。本章讨论了两种归档数据的方法：属性列表和键值编码。

# 使用 XML 属性列表进行归档

Mac OS X 应用程序使用 XML 属性列表（或 plists）来存储诸如默认偏好设置、应用程序设置和配置信息之类的内容，因此了解如何创建它们并将其读回是有用的。然而，它们用于归档目的的用途是有限的，因为在为数据结构创建属性列表时，不会保留特定的对象类，不会存储对同一对象的多个引用，并且不会保留对象的可变性。

> 注意
> 所谓的“旧式”属性列表以不同于 XML 属性列表的格式存储数据。如果可能，请在程序中坚持使用 XML 属性列表。

如果你的对象是 NSString、NSDictionary、NSArray、NSData、NSDate 或 NSNumber 类型，你可以使用这些类中实现的 writeToFile:atomically: 方法将数据写入文件。在写入字典或数组的过程中，该方法会将数据以 XML 属性列表的格式写入文件。程序 19.1 展示了如何将你在第 15 章“数字、字符串和集合”中创建的简单术语表字典作为属性列表写入文件。

```
Program 19.1

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSDictionary *glossary =
    [NSDictionary dictionaryWithObjectsAndKeys:
    @"A class defined so other classes can inherit from it.",
```




@"abstract class",
@"To implement all the methods defined in a protocol",
@"adopt",
@"Storing an object for later use. ",
@"archiving",
nil
];
if ((glossary writeToFile: @"glossary" atomically: YES) == NO)
    NSLog (@"Save to file failed");
[pool drain];
return 0;
}

向字典对象 glossary 发送 writeToFile:atomically: 消息，会导致字典以属性列表的形式写入名为 glossary 的文件。atomically 参数设置为 YES，表示你希望写操作先写入临时备份文件；成功后，最终数据再移动到指定的名为 glossary 的文件。这是一种保护措施，可防止文件损坏，例如，如果系统在写操作过程中崩溃。在这种情况下，原始 glossary 文件（如果之前存在）不会受到损害。

如果你查看由程序 19.1 创建的 glossary 文件的内容，它看起来像这样：

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN"
"http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>abstract class</key>
    <string>Class defined so other classes can inherit from it.</string>
    <key>adopt</key>
    <string>To implement all the methods defined in a protocol</string>
    <key>archiving</key>
    <string>Storing an object for later use. </string>
</dict>
</plist>
```

从创建的 XML 文件可以看出，字典是作为一组键（<key>...</key>）值（<string>...</string>）对写入文件的。

从字典创建属性列表时，字典中的键必须全部是 NSString 对象。数组的元素或字典中的值可以是 NSString、NSArray、NSDictionary、NSData、NSDate 或 NSNumber 对象。

要将 XML 属性列表从文件读入程序，请使用 dictionaryWithContentsOfFile: 或 arrayWithContentsOfFile: 方法。要读回数据，请使用 dataWithContentsOfFile: 方法；要读回字符串对象，请使用 stringWithContentsOfFile: 方法。程序 19.2 读回程序 19.1 写入的 glossary，然后显示其内容。

## 程序 19.2

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSDictionary *glossary;
    glossary = [NSDictionary dictionaryWithContentsOfFile: @"glossary"];
    for ( NSString *key in glossary )
        NSLog (@"%@: %@", key, [glossary objectForKey: key]);
    [pool drain];
    return 0;
}
```

## 程序 19.2 输出

```
archiving: Storing an object for later use.
abstract class: A class defined so other classes can inherit from it.
adopt: To implement all the methods defined in a protocol
```

你的属性列表不需要从 Objective-C 程序创建；属性列表可以来自任何来源。你可以使用简单的文本编辑器制作自己的属性列表，也可以使用位于 Mac OS X 系统 /Developer/Applications/Utilities 目录中的 Property List Editor 程序。如果你打算在应用程序中使用属性列表，可能需要查看 NSPropertyListSerialization 类，它允许以机器可移植的方式将属性列表写入文件和从文件读取。

## 使用 NSKeyedArchiver 进行归档

一种更灵活的方法使你能够将任何类型的对象保存到文件中，而不仅仅是字符串、数组和字典。这是通过使用 NSKeyedArchiver 类创建键控归档来实现的。

Mac OS X 自版本 10.2 起即支持键控归档。在此之前，顺序归档是使用 NSArchiver 类创建的。顺序归档要求归档中的数据必须以写入时完全相同的顺序读回。

键控归档是指归档中的每个字段都有一个名称。当你归档一个对象时，你为它指定一个名称，即键。当你从归档中检索它时，你使用相同的键进行检索。这样一来，对象可以以任何顺序写入归档并从中检索。此外，如果向类添加或移除了新的实例变量，你的程序可以对此进行处理。

程序 19.3 显示，可以使用 NSKeyedArchiver 类的 archiveRootObject:toFile: 方法将 glossary 保存到磁盘文件中。

## 程序 19.3

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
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
            nil
        ];

    [NSKeyedArchiver archiveRootObject: glossary
        toFile: @"glossary.archive"];

    [pool release];
    return 0;
}
```

程序 19.3 在终端中不会产生任何输出。但是，语句 [NSKeyedArchiver archiveRootObject: glossary toFile: @"glossary.archive"]; 将字典 glossary 写入文件 glossary.archive。可以为文件指定任何路径名。在此示例中，文件被写入当前目录。

创建的归档文件稍后可以使用 NSKeyedUnarchiver 的 unarchiveObjectWithFile: 方法读入程序，如程序 19.4 所示。

## 程序 19.4

```
#import <Foundation/Foundation.h>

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

## 程序 19.4 输出

```
abstract class: A class defined so other classes can inherit from it.
adopt: To implement all the methods defined in a protocol
archiving: Storing an object for later use.
```

语句 glossary = [NSKeyedUnarchiver unarchiveObjectWithFile: @"glossary.archive"]; 会打开指定文件并读取其内容。该文件必须是先前归档操作的结果。你可以为文件指定完整路径名或相对路径名，如示例所示。

glossary 被恢复后，程序只需枚举其内容以验证恢复是否成功。

## 编写编码和解码方法

基本 Objective-C 类对象，如 NSString、NSArray、NSDictionary、NSSet、NSDate、NSNumber 和 NSData，可以以刚才描述的方式进行归档和恢复。这也包括嵌套对象，例如包含字符串甚至其他数组对象的数组。

这意味着你不能直接使用此技术归档你的 AddressBook，因为 Objective-C 系统不知道如何归档 AddressBook 对象。如果你尝试通过插入类似下面这样的行来归档它：

```
[NSKeyedArchiver archiveRootObject: myAddressBook toFile:
    @"addressbook.archive"];
```

插入到你的程序中，运行程序时会显示以下消息：

```
*** -(AddressBook encodeWithCoder:): selector not recognized
*** Uncaught exception: <NSInvalidArgumentException>
*** -(AddressBook encodeWithCoder:): selector not recognized
archiveTest received signal: Trace/BPT trap
```

从错误消息中可以看出，系统正在 AddressBook 类中查找名为 encodeWithCoder: 的方法，但你从未定义过这样的方法。

要归档列表中未提及的对象，你必须告诉系统如何归档（或编码）你的对象，以及如何取消归档（或解码）它们。这是通过向类定义添加 encodeWithCoder: 和 initWithCoder: 方法来完成的，依据是 <NSCoding> 协议。对于我们的地址簿示例，你需要将这些方法添加到 AddressBook 和 AddressCard 类中。





每次归档器想要编码指定类的对象时，都会调用 encodeWithCoder: 方法，该方法告诉它如何执行此操作。以类似的方式，每次要解码指定类的对象时，都会调用 initWithCoder: 方法。

一般来说，编码器方法应指定如何存档要保存的对象中的每个实例变量。幸运的是，你在做这件事时有帮助。对于之前描述的基本 Objective-C 类，你可以使用 encodeObject:forKey: 方法。对于基本的底层 C 数据类型（如整数和浮点数），你使用表 19.1 中列出的方法之一。解码器方法 initWithCoder: 的工作方式相反：你使用 decodeObject:forKey: 来解码基本 Objective-C 类，并使用表 19.1 中显示的相应解码器方法来处理基本数据类型。

| 编码器 | 解码器 |
|---|---|
| encodeBool:forKey: | decodeBool:forKey: |
| encodeInt:forKey: | decodeInt:forKey: |
| encodeInt32:forKey: | decodeInt32:forKey: |
| encodeInt64:forKey: | decodeInt64:forKey: |
| encodeFloat:forKey: | decodeFloat:forKey: |
| encodeDouble:forKey: | decodeDouble:forKey: |

程序 19.5 将这两个编码和解码方法添加到 AddressCard 和 AddressBook 类中。

## 程序 19.5 AddressCard.h 接口文件

```
#import <Foundation/Foundation.h>

@interface AddressCard: NSObject <NSCoding, NSCopying>
{
NSString *name;
NSString *email;
}
@property (copy, nonatomic) NSString *name, *email;
-(void) setName: (NSString *) theName andEmail: (NSString *) theEmail;
-(NSCComparisonResult) compareNames: (id) element;
-(void) print;
// Additional method for NSCopying protocol
-(void) retainName: (NSString *) theName andEmail: (NSString *) theEmail;
@end
```

以下是用于 AddressCard 类的两个新方法，需添加到实现文件中：

```
-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}
```

```
-(id) initWithCoder: (NSCoder *) decoder
{
    name = [[decoder decodeObjectForKey: @"AddressCardName"] retain];
    email = [[decoder decodeObjectForKey: @"AddressCardEmail"] retain];

    return self;
}
```

编码方法 encodeWithCoder: 将 NSCoder 对象作为其参数传递。由于你的 AddressCard 类直接继承自 NSObject，你不需要担心编码继承的实例变量。如果你需要，并且知道你的类的超类符合 NSCoding 协议，你应该用类似下面的语句开头你的编码方法，以确保你的继承实例变量被编码：

```
[super encodeWithCoder: encoder];
```

你的地址簿有两个名为 name 和 email 的实例变量。由于它们都是 NSString 对象，你可以使用 encodeObject:forKey: 方法依次对它们进行编码。然后将这两个实例变量添加到存档中。

encodeObject:forKey: 方法对对象进行编码，并将其存储在指定的键下，以便稍后使用该键进行检索。键名是任意的，只要你在检索（解码）数据时使用的名称与存档（编码）时使用的名称相同，你就可以指定任何喜欢的键。唯一可能出现冲突的情况是，如果同一个键用于正在编码的对象的子类。为防止这种情况发生，你可以在为存档组合键时将类名插入到实例变量名称前面，如程序 19.5 所示。

请注意，encodeObject:forKey: 可用于任何在其类中实现了相应 encodeWithCoder: 方法的对象。

解码过程的工作方式相反。传递给 initWithCoder: 的参数再次是一个 NSCoder 对象。你不需要担心这个参数，只需记住它是向你要从存档中提取的每个对象发送消息的对象。

> 请注意，解码后的对象会被保留。这是因为 NSKeyedUnarchiver 类会自动释放它解码的对象。如果你正在编写 iOS 应用程序，则保留它们很重要，因为自动释放池会在处理每个事件结束时被释放。如果你有一个具有 retain 或 copy 属性的属性，你也可以使用该属性的设置器来执行赋值。

同样，由于我们的 AddressCard 类直接继承自 NSObject，你不必担心解码继承的实例变量。如果你需要，你会在解码方法开头插入类似下面的一行（假设你的类的超类符合 NSCoding 协议）：

```
self = [super initWithCoder: decoder];
```

然后通过调用 decodeObjectForKey: 方法并传递用于编码变量的相同键来解码每个实例变量。

与你的 AddressCard 类类似，你将编码和解码方法添加到 AddressBook 类中。你在接口文件中需要更改的唯一一行是 @interface 指令，用于声明 AddressBook 类现在符合 NSCoding 协议。更改如下：

```
@interface AddressBook: NSObject <NSCoding, NSCopying>
```

以下是要包含在实现文件中的方法定义：

```
-(void) encodeWithCoder: (NSCoder *) encoder {
 [encoder encodeObject: bookName forKey: @"AddressBookBookName"];
 [encoder encodeObject: book forKey: @"AddressBookBook"];
}
```

```
-(id) initWithCoder: (NSCoder *) decoder {
 bookName = [[decoder decodeObjectForKey: @"AddressBookBookName"] retain];
 book = [[decoder decodeObjectForKey: @"AddressBookBook"] retain];
 return self;
}
```

接下来显示的测试程序为程序 19.6。

## 程序 19.6 测试程序

```
#import "AddressBook.h"

int main (int argc, char *argv[]) {
 NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

 NSString *Name = @"Julia Kochan";
 NSString *aEMail = @"jlewis337@xlco.com";
 NSString *bName = @"Tony Iannino";
 NSString *bEMail = @"tony.iannino@techfitness.com";
 NSString *cName = @"Stephen Kochan";
 NSString *cEMail = @"steven@steve kochan.com";
 NSString *dName = @"Jamie Baker";
 NSString *dEMail = @"jbaker@hitmail.com";

 AddressCard *card1 = [[AddressCard alloc] init];
 AddressCard *card2 = [[AddressCard alloc] init];
 AddressCard *card3 = [[AddressCard alloc] init];
 AddressCard *card4 = [[AddressCard alloc] init];

 AddressBook *myBook = [AddressBook alloc];

 // First set up four address cards
 [card1 setName: Name andEmail: aEMail];
 [card2 setName: bName andEmail: bEMail];
 [card3 setName: cName andEmail: cEMail];
 [card4 setName: dName andEmail: dEMail];

 myBook = [myBook initWithName: @"Steve's Address Book"];

 // Add some cards to the address book
 [myBook addCard: card1];
 [myBook addCard: card2];
 [myBook addCard: card3];
 [myBook addCard: card4];

 [myBook sort];

 if ( [NSKeyedArchiver archiveRootObject: myBook toFile:
     @"addrbook.arch"] == NO)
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

该程序创建地址簿，然后将其存档到文件 addrbook.arch。在创建存档文件的过程中，请注意 AddressBook 和 AddressCard 类的编码方法都已被调用。如果你想要证据，可以向这些方法添加一些 NSLog 调用。程序 19.7 展示了如何将存档读入内存以从文件设置地址簿。

## 程序 19.7

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    AddressBook *myBook;
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    myBook = [NSKeyedUnarchiver unarchiveObjectWithFile: @"addrbook.arch"];

    [myBook list];

    [pool drain];
    return 0;
}
```

## 程序 19.7 输出

```
========== Contents of Steve's Address Book ==========
Jamie Baker        jbaker@hitmail.com
Julia Kochan       jlewis337@xlco.com
Stephen Kochan     steven@steve kochan.com
Tony Iannino       tony.iannino@techfitness.com
=========================================================
```

在解档地址簿的过程中，添加到你两个类中的解码方法会自动调用。注意将地址簿读回程序是多么容易。

如前所述，`encodeObject:forKey:` 方法适用于内置类以及根据 `NSCoding` 协议编写自己的编码方法的类。如果你的实例包含一些基本数据类型，例如整数或浮点数，你需要知道如何对它们进行编码和解码（参见表 19.1）。

以下是名为 `Foo` 的类的简单定义，它包含三个实例变量——一个是 `NSString`，另一个是 `int`，第三个是 `float`。该类具有一个设置器方法、三个获取器方法以及两个用于存档的编码/解码方法：

```
@interface Foo: NSObject <NSCoding>
{
    NSString   *strVal;
    int        intVal;
    float      floatVal;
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
    [encoder encodeObject: strVal forKey: @"FoostrVal"];
    [encoder encodeInt: intVal forKey: @"FooIntVal"];
```





[encoder encodeFloat: floatVal forKey: @"FooFloatVal"];
}
-(id) initWithCoder: (NSCoder *) decoder
{
 strVal = [[decoder decodeObjectForKey: @"FoostrVal"] retain];
 intVal = [decoder decodeIntForKey: @"FooIntVal"];
 floatVal = [decoder decodeFloatForKey: @"FooFloatVal"];
 return self;
}
@end

编码例程首先使用 encodeObject:forKey: 方法对字符串值 strVal 进行编码，如前所示。

在程序 19.8 中，创建了一个 Foo 对象，将其归档到文件，然后解档并显示。

## 程序 19.8 测试程序

```
#import <Foundation/Foundation.h>
#import "Foo.h" // Definition for our Foo class
int main (int argc, char *argv[]) {
 NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
 Foo *myFoo;
 Foo *myFoo2;
 [myFoo setStrVal: @"This is the string"];
 [myFoo setIntVal: 12345];
 [myFoo setFloatVal: 98.6];
 [NSKeyedArchiver archiveRootObject: myFoo toFile: @"foo.arch"];
 myFoo2 = [[NSKeyedUnarchiver unarchiveObjectWithFile: @"foo.arch"]
 NSLog (@"%@\n%@\n%@", [myFoo2 strVal], [myFoo2 intVal],
 [myFoo2 floatVal]);
 [pool drain];
 return 0;
}
```

## 程序 19.8 输出

```
This is the string
12345
98.6
```

以下消息将对象中的三个实例变量进行归档：

```
[encoder encodeObject: strVal forKey: @"FoostrVal"];
[encoder encodeInt: intVal forKey: @"FooIntVal"];
[encoder encodeFloat: floatVal forKey: @"FooFloatVal"];
```

表 19.1 中未列出某些基本数据类型，例如 `char`、`short`、`long` 和 `long long`；你必须确定数据对象的大小并使用相应的例程。例如，`short int` 通常为 16 位，`int` 和 `long` 可以是 32 位或 64 位，而 `long long` 为 64 位。（你可以使用第 13 章“理解 C 语言特性”中描述的 `sizeof` 运算符来确定任何数据类型的大小。）因此，要归档 `short int`，请先将其存储在 `int` 中，然后使用 `encodeIntForKey:` 进行归档。要取回它，请反转过程：使用 `decodeIntForKey:`，然后将其赋值给你的 `short int` 变量。

## 使用 NSData 创建自定义归档

你可能不希望像之前的程序示例中那样，直接使用 `archiveRootObject:toFile:` 方法将对象写入文件。例如，你可能希望收集一些或所有对象，并将它们存储在单个归档文件中。你可以在 Objective-C 中使用名为 `NSData` 的数据对象类来实现这一点，我们在第 16 章“使用文件”中简要介绍过它。

如前所述，第 16 章中提到，`NSData` 对象可用于预留一块内存区域，用于存储数据。此数据区域的典型用途可能是为随后将写入文件的数据提供临时存储，或者用于保存从磁盘读取的文件内容。创建可变数据区域的最简单方法是使用 `data` 方法：

```
dataArea = [NSMutableData data];
```

这将创建一个空缓冲区，其大小会在程序执行过程中根据需要动态扩展。

举个简单的例子，假设你想将通讯录和一个 `Foo` 对象归档到同一个文件中。为此示例，假设你已为 `AddressBook` 和 `AddressCard` 类添加了键控归档方法（参见程序 19.9）。

## 程序 19.9

```
#import "AddressBook.h"
#import "Foo.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Foo
    *myPool = [[Foo alloc] init];
    NSMutableData
    *dataArea;
    NSKeyedArchiver
    *archiver;
    AddressBook
    *myBook;

    // Insert code from Program 19.7 to create an Address Book
    // in myBook containing four address cards

    [myPool setStrVal: @"This is the string"];
    [myPool setIntVal: 12345];
    [myPool setFloatVal: 98.6];

    // Set up a data area and connect it to an NSKeyedArchiver object
    dataArea = [NSMutableData data];

    archiver = [[NSKeyedArchiver alloc]
        initForWritingWithMutableData: dataArea];
    // Now we can begin to archive objects
    [archiver encodeObject: myBook forKey: @"myAddressBook"];
    [archiver encodeObject: myPool forKey: @"myPool"];
    [archiver finishEncoding];

    // Write the data area to a file
    if ([dataArea writeToFile: @"myArchive" atomically: YES] == NO)
        NSLog (@"Archiving failed!");

    [archiver release];

    [myPool release];
    [pool drain];

    return 0;
}
```

分配 NSKeyedArchiver 对象后，会向其发送 initForWritingWithMutableData: 消息以指定写入归档数据的区域；这就是你之前创建的 NSMutableData 区域 dataArea。存储在 archiver 中的 NSKeyedArchiver 对象现在可以接收编码消息，以归档程序中的对象。事实上，在接收到 finishEncoding 消息之前，它会将所有编码消息归档并存储在指定的数据区域中。

这里有两个对象需要编码——第一个是你的通讯录，第二是你的 Foo 对象。你可以对这些对象使用 encodeObject:forKey:，因为你之前已为 AddressBook、AddressCard 和 Foo 类实现了编码器和解码器方法。（理解这一概念很重要。）

归档完两个对象后，向归档器对象发送 finishEncoding 消息。此后无法再编码任何对象，你需要发送此消息以完成归档过程。

你预留并命名为 dataArea 的区域现在包含了你的归档对象，其形式可用于写入文件。消息表达式

```
[dataArea writeToFile: @"myArchive" atomically: YES]
```

向数据流发送 writeToFile:atomically: 消息，要求其将数据写入你命名为 myArchive 的指定文件。

如 if 语句所示，writeToFile:atomically: 方法返回一个 BOOL 值：如果写入操作成功则为 YES，如果失败则为 NO（可能是指定了无效的文件路径名，或者文件系统已满）。

从归档文件恢复数据很简单：只需逆向操作即可。首先，你需要像之前一样分配一个数据区域。接下来，将归档文件读入数据区域；然后创建一个 NSKeyedUnarchiver 对象，并指示其从指定区域解码数据。你必须调用解码方法来提取和解码归档的对象。完成后，向 NSKeyedUnarchiver 对象发送 finishDecoding 消息。

程序 19.10 演示了所有这些操作。

## 程序 19.10

```
#import "AddressBook.h"
#import "Foo.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSData *data;
    NSKeyedUnarchiver *unarchiver;
    Foo
    *myFoo;
    AddressBook
    *myBook;
    // Read in the archive and connect an
    // NSKeyedUnarchiver object to it
    data = [NSData dataWithContentsOfFile: @"myArchive"];
    if (! data) {
    NSLog ("Can't read back archive file!");
    return 1;
    }
    unarchiver = [[NSKeyedUnarchiver alloc]
    initForReadingWithData: data];
    // Decode the objects we previously stored in the archive
    myBook = [unarchiver decodeObjectForKey: @"myAddressBook"];
    myFoo = [unarchiver decodeObjectForKey: @"myFoo"];
    [unarchiver finishDecoding];
    [unarchiver release];
    // Verify that the restore was successful
    [myBook list];
    NSLog (@"%@\n%@\n%g", [myFoo strVal],
    [myFoo intVal], [myFoo floatVal]);
    [pool release];
    return 0;
}
```

## 程序 19.10 输出

```
======= Contents of: Steve's Address Book =======
Jamie Baker jbaker@hitmail.com
Julia Kochan jewls337@axlc.com
Stephen Kochan steve@steve_kochon.com
Tony Iannino tony.iannino@techfitness.com
======= Contents of: Steve's Address Book =======
This is the string
12345
98.6
```

输出验证了通讯录和你的 Foo 对象已成功从归档文件中恢复。

## 使用归档器复制对象

在程序 18.2 中，你尝试复制一个包含可变字符串元素的数组，并了解了如何对数组进行浅拷贝。也就是说，实际的字符串本身并未被复制——只复制了对它们的引用。

你可以使用 Foundation 的归档功能来创建对象的深拷贝。例如，程序 19.11 通过将 dataArray 归档到缓冲区，然后解档并将结果赋值给 dataArray2，从而将 dataArray 复制到 dataArray2。此过程不需要使用文件；归档和解档过程都可以在内存中完成。

## 程序 19.11

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray;

    dataArray = [NSMutableArray arrayWithObjects:
                 [NSMutableString stringWithString: @"one"],
                 [NSMutableString stringWithString: @"two"],
                 [NSMutableString stringWithString: @"three"],
                 nil];

    NSMutableArray *dataArray2;
    NSMutableString *mstr;

    // Make a deep copy using the archiver
    NSData *data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
    dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];

    mstr = [dataArray2 objectAtIndex: 0];
    [mstr appendString: @"ONE!"];

    NSLog (@"dataArray: ");
    for ( NSString *elem in dataArray )
        NSLog (@"%@", elem);

    NSLog (@"dataArray2: ");
    for ( NSString *elem in dataArray2 )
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

输出验证了更改 `dataArray2` 的第一个元素对 `dataArray` 的第一个元素没有影响。这是因为通过归档/解档过程创建了字符串的新副本。

程序 19.11 中的复制操作通过以下两行执行：

```
data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];
```

您甚至可以避免中间赋值，并用单条语句执行复制，如下所示：

```
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData:
[NSKeyedArchiver archivedDataWithRootObject: dataArray]];
```

下次您需要对对象或不支持 `NSCopying` 协议的对象进行深拷贝时，或许会想记住这种技巧。

## 练习

- 1. 在第 15 章中，程序 15.7 生成了一个素数表。修改该程序，将生成的数组作为 XML 属性列表写入文件 primes.pl。然后检查文件的内容。

- 2. 编写一个程序，读取练习 1 中创建的 XML 属性列表，并将值存储在数组对象中。显示数组的所有元素，以验证恢复操作是否成功。

- 3. 修改程序 19.2，以显示存储在 /Library/Preferences 文件夹中的某个 XML 属性列表（.plist 文件）的内容。

- 4. 编写一个程序，读取归档的 AddressBook，并根据提供给命令行的名称查找条目，如下所示：

```
$ lookup gregory
```

# Cocoa 和 Cocoa Touch 简介

在本书中，您开发了具有简单用户界面的程序。您依赖于 NSLog 例程以简单文本行的形式显示输出。然而，尽管此例程很有用，但其功能非常有限。当然，您在 Mac 或 iPhone 上使用的其他程序并不不友好。事实上，Mac 的声誉建立在其用户友好的对话框和易用性之上。幸运的是，Xcode 及其内置的用户界面设计工具正是为此而来。这种组合不仅提供了一个强大的程序开发环境，包括编辑和调试工具以及便捷的在线文档访问，还提供了一个轻松开发复杂图形用户界面（GUI）的环境。

为 Mac OS X 应用程序提供丰富用户体验支持的框架称为 Cocoa，它实际上由三个框架组成：您已熟悉的 Foundation 框架、用于轻松存储和管理数据驱动数据的 Core Data 框架，以及 Application Kit（或 AppKit）框架。最后一个框架提供与窗口、按钮、列表等相关的类。

### 框架层

通常使用图表来说明将最顶层的应用程序与底层硬件分隔开的不同层。其中一种表示形式如图 20.1 所示。

内核以设备驱动程序的形式提供与硬件的低级通信。它管理系统资源，包括调度程序执行、管理内存和电源以及执行基本 I/O 操作。

正如其名称所暗示的，Core Services 提供比上层更低或“核心”级别的支持。例如，在这里您可以找到对集合、网络、调试、文件管理、文件夹、内存管理、线程、时间和电源的支持。

![](img/5fde706c2403471710635b881cbb8ab4_464_0.png)

应用程序服务层包括对打印和图形渲染的支持，包括 Quartz、OpenGL 和 Quicktime。

在您的应用程序直接下方是 Cocoa 层。如前所述，Cocoa 包括 Foundation、Core Data 和 AppKit 框架。Foundation 提供用于处理集合、字符串、内存管理、文件系统、归档等的类。AppKit 提供用于管理视图、窗口、文档以及 Mac OS X 闻名的丰富用户界面的类。

从这个描述来看，某些层之间似乎存在功能重复。集合同时存在于 Cocoa 和 Core Services 层中。然而，前者建立在后者的支持之上。此外，在某些情况下，一个层可以被绕过或“桥接”。例如，某些 Foundation 类（如处理文件系统的类）直接依赖 Core Services 层的功能，因此绕过了应用程序服务层。在许多情况下，Foundation 框架定义了较低级别 Core Services 层（主要用过程式 C 语言编写）中定义的数据结构的面向对象映射。

## Cocoa Touch

iPhone、iPod Touch 和 iPad 等 iOS 设备包含运行缩减版 Mac OS X 的计算机。iPhone 硬件中的一些功能，例如其加速度计，是手机独有的，在其他 Mac OS X 计算机（如 MacBook Pro 或 iMac）中找不到。

> **注意**
> 实际上，Mac 笔记本电脑包含一个加速度计，以便在计算机掉落时可以停靠硬盘驱动器；但是，您无法直接从程序中访问此加速度计。

而 Cocoa 框架专为 Mac OS X 桌面和笔记本电脑应用程序开发而设计，Cocoa Touch 框架则面向 iOS 设备的应用程序。

Cocoa 和 Cocoa Touch 都共享 Foundation 和 Core Data 框架。然而，在 Cocoa Touch 下，UIKit 取代了 AppKit 框架，为许多相同类型的对象（如窗口、视图、按钮、文本字段等）提供支持。此外，Cocoa Touch 提供用于处理加速度计、陀螺仪、通过 GPS 和 WiFi 信号三角定位以及触控驱动界面的类，还消除了不需要的类。

关于 Cocoa 和 Cocoa Touch 的简要概述到此结束。在下一章中，您将学习如何使用 iOS SDK 中包含的模拟器为 iPhone 编写应用程序。

*本页故意留空*

## 编写 iOS 应用程序

在本章中，您将开发两个简单的 iPhone 应用程序。第一个说明了一些基本概念，以让您熟悉使用 Interface Builder、建立连接以及理解代理、出口和操作。对于第二个 iPhone 应用程序，您将构建一个分数计算器。它结合了您在开发第一个应用程序时所学的知识以及在本书其余部分所学的知识。您在这里学到的相同原则也可用于开发其他 iOS 设备的应用程序。

### iOS SDK

要编写 iPhone 应用程序，您需要安装 Xcode 和 iOS SDK。该 SDK 可从 Apple 的网站免费获取。要下载 SDK，您需要先注册成为 Apple 开发者。该过程也是免费的。要获取相应链接，您可以从 developer.apple.com 开始，导航到相应位置。熟悉该网站是个好主意。

本章的讨论基于 Xcode 4 和 iPhone OS 4.3 的 iOS SDK。任一工具的后续版本都应与这里描述的内容兼容。如果您发现屏幕与所示不同，可能是因为您使用的是不同版本的 Xcode。在这种情况下，请查看 classroomM.com/objective-c 论坛以获取最新信息。

### 您的第一个 iPhone 应用程序

第一个应用程序展示了如何在 iPhone 屏幕上放置一个黑色窗口，允许用户按下按钮，然后响应按钮按下显示一些文本。

> > **注意**
> > 第二个应用程序更有趣！您将使用第一个应用程序获得的知识来构建一个执行分数运算的简单计算器。您可以使用之前在本书中使用过的 Fraction 类，以及一个修改后的 Calculator 类。这次，您的计算器需要知道如何处理分数。





让我们直接进入第一个程序。本章采用的教学法并非旨在涵盖所有细节；如前所述，这里根本没有足够的空间来做到这一点。相反，我们将一步步带你走，为你打下必要的基础（此处无意双关！），以便你能够借助单独的 Cocoa 或 iOS 编程教材自行探索和学习更多概念。

图 21.1 显示了你为 iPhone 开发的第一个应用程序，在 iPhone 模拟器上运行（稍后将详细介绍）。

![](img/5fde706c2403471710635b881cbb8ab4_468_0.png)

### 图 21.1 第一个 iPhone 应用程序。

此应用程序的设计是：当你按下标记为“1”的按钮时，相应的数字会出现在显示屏上（参见图 21.2）。它仅此而已！这个简单的应用程序为第二个分数计算器应用程序奠定了基础。

到本书此时为止，如果你一直在使用 Xcode 来输入和测试程序，那么你应该已经相当熟练地使用 Xcode 了。这次我们还将使用 Xcode 的一个功能，该功能允许你通过在类似 iPhone 屏幕的窗口中放置表格、标签和按钮等 UI 元素来设计用户界面。像任何强大的开发工具一样，这个功能确实需要一些时间来适应。

![](img/5fde706c2403471710635b881cbb8ab4_469_0.png)

### 图 21.2 iPhone 应用程序结果。

### 注意
在 Xcode 4 发布之前，UI 是使用名为 Interface Builder 的单独应用程序设计的。

Apple 将 iPhone 模拟器作为 iOS SDK 的一部分提供。模拟器复制了你 iPhone 环境的大部分内容，包括主屏幕、Safari 网页浏览器、联系人应用程序等等。模拟器使调试应用程序变得容易得多；你不需要将应用程序的每个迭代下载到实际的 iPhone 设备上然后在那里进行调试。这可以为你节省大量时间和精力。

要在 iPhone 设备上运行应用程序，你需要注册 iPhone 开发者计划并向 Apple 支付 99 美元的费用（截至撰写本文时）。作为回报，你将收到一个激活代码，该代码允许你获得 iPhone 开发证书，以便在 iPhone 上测试和安装应用程序。不幸的是，如果不经过这个过程，你甚至无法为自己的 iPhone 开发应用程序。请注意，本章开发的应用程序将在 iPhone 模拟器上加载和测试，而不是在 iPhone 设备上。

## 创建新的 iPhone 应用程序项目

让我们回到开发你的第一个应用程序。安装 iOS SDK 后，启动 Xcode 应用程序。选择“文件” > “新建” > “新建项目...”。在 iOS 下（如果在左侧窗格中看不到此项，则表示你尚未安装 iOS SDK），单击“应用程序”。你应该会看到一个窗口，如图 21.3 所示。

![](img/5fde706c2403471710635b881cbb8ab4_470_0.png)

### 图 21.3 开始新的 iOS 项目。

在这里，你会看到为不同类型的应用程序提供起点的模板，如表 21.1 所总结。

### 表 21.1 iPhone 应用程序模板

| 应用程序类型 | 描述 |
| :--- | :--- |
| 基于导航 | 用于使用导航控制器的应用程序。联系人是此类应用程序的示例。 |
| OpenGL ES | 用于基于 OpenGL 图形的应用程序，例如游戏。 |
| 标签栏 | 用于使用标签栏的应用程序。示例是 iPod 应用程序。 |
| 实用工具 | 用于具有翻面视图的应用程序。股票报价应用程序是此类应用程序的示例。 |
| 基于视图 | 用于以单个视图开始的应用程序。你在视图中绘图，然后在窗口中显示该视图。 |
| 基于窗口 | 用于仅以主 iPhone 窗口开始的应用程序。你可以将其作为任何应用程序的起点。 |
| 基于分割视图 | 用于较大屏幕设备（如 iPad）上的应用程序，可以同时显示两个视图（由两个不同的控制器管理）。 |

回到“新建项目”窗口，在最右上角的窗格中选择“基于窗口的应用程序”，然后单击“下一步”按钮。将产品名称输入为 iPhone_1，公司标识符随你选择，设备系列设置为 iPhone，并取消选中“使用 Core Data”和“包含单元测试”。你的屏幕应类似于图 21.4。

![](img/5fde706c2403471710635b881cbb8ab4_471_0.png)

### 图 21.4 选择项目选项。

单击“下一步”，然后保留随后出现的“另存为”字段不做更改。你可以指定创建新项目文件夹的位置，无需担心“源代码管理”复选框是否被选中。你的屏幕现在应类似于图 21.5。

现在单击“保存”。正如你从之前使用 Xcode 创建的项目中所知，现在将为你创建一个新项目，其中包含你想要使用的文件模板。如图 21.6 所示，iPhone_1 文件夹显示三个文件：iPhone_1AppDelegate.h、iPhone_1AppDelegate.m 和 MainWindow.xib。最右侧窗格包含（除其他外）你的应用程序支持的方向和应用程序图标。我们在此处将忽略此窗格。

取决于你的设置和之前对 Xcode 的使用，你的窗口可能不完全如图 21.6 所示。你可以选择按照当前布局的样子跟进，或者尝试使其更紧密地匹配图示。

![](img/5fde706c2403471710635b881cbb8ab4_472_0.png)

### 图 21.5 指定存储项目文件夹的位置。

![](img/5fde706c2403471710635b881cbb8ab4_472_1.png)

### 图 21.6 新 iOS 项目 iPhone_1 已创建。

在 Xcode 窗口的左上角，你会看到一个标记为“方案”的下拉菜单。因为我们不是开发直接在 iPhone 上运行的应用程序，所以你希望 SDK 设置为与 iPhone 模拟器一起运行。如图 21.7 所示，从“方案”下拉菜单中选择 iPhone 模拟器。

![](img/5fde706c2403471710635b881cbb8ab4_473_0.png)

### 图 21.7 选择 iPhone 模拟器。

## 输入你的代码

现在我们准备好修改一些项目文件了。请注意，为你创建了名为 project_nameAppDelegate.h 和 project_nameAppDelegate.m 的类，在本示例中，project_name 是 iPhone_1。每当你创建新的 iOS 应用程序时，都会创建一个应用程序委托子类。通常，在这个类中包含控制应用程序执行的方法。这包括应用程序启动时该做什么、进入和离开后台时该做什么、系统告知其内存使用过多时该做什么，以及终止时该做什么。我们还将使其负责处理按下标记为“1”的按钮的事件！这里我们将定义一个方法来响应该动作，当它在 iPhone 窗口中发生时，在我们的示例中，就是按下按钮。你很快就会看到如何将该事件与特定方法的执行关联起来。

你的对象还可以具有实例变量，其值对应于 iPhone 窗口中的某个控件，例如标签上的名称或可编辑文本框中显示的文本。这些变量称为出口（outlet），你将看到如何将实例变量连接到 iPhone 窗口中的实际控件。

对于我们的第一个应用程序，我们需要一个响应按下标记为 1 的按钮的动作的方法。我们还需要一个出口变量，其中包含（除其他信息外）要在我们在 iPhone 窗口顶部创建的标签中显示的文本。

编辑文件 iPhone_1AppDelegate.h 以添加名为 display 的新 UILabel 属性，并声明名为 click1 的动作方法来响应按钮的按下。你的接口文件应如程序 21.1 所示。（文件头部自动插入的注释行在此处未显示。）

### 程序 21.1 iPhone_1AppDelegate.h

```
#import <UIKit/UIKit.h>

@interface iPhone_1AppDelegate : NSObject <UIApplicationDelegate> {
@private
}

@property (nonatomic, retain) IBOutlet UIWindow *window;
@property (nonatomic, retain) IBOutlet UILabel *display;

-(IBAction) click1;

@end
```

请注意，iPhone 应用程序导入头文件 <UIKit/UIKit.h>。这个头文件反过来导入其他 UIKit 头文件，类似于 Foundation.h 头文件导入你需要的其他头文件，例如 NSString.h 和 NSObject.h。

iPhone_1AppDelegate 类有两个属性。第一个是名为 window 的 UIWindow 对象。当你创建项目时，该属性会自动创建，并且它引用 iPhone 的主窗口。

### 注意
Xcode 不会在花括号内将 window 列为实例变量，如我们在本文中一贯所做的那样。实际上，你将从实现部分看到，此属性与名为 _window 的实例变量相关联。因此，你的应用程序委托类将有一个名为 _window 的实例变量，以及一个名为 window 的关联属性。@private 指令确保其他类（包括子类）中定义的方法不能直接按名称访问该实例变量。访问实例变量的首选方式是通过其访问器。Xcode 生成模板代码以鼓励这样做。

你添加了另一个属于 UILabel 类的名为 display 的属性。这将是一个出口属性，它将连接到一个标签。当你设置此属性的文本字段时，它会更新窗口中标签的相应文本。为 UILabel 类定义的其他方法允许你设置和检索标签的其他属性，例如其颜色、行数和字体大小。

随着你深入学习 iPhone 编程，你将想要在接口中使用其他类，我们在此不予描述。其中一些类的名称能让你了解其用途：UITextField、UIFont、UIImageView、UITableView、UIImageView、UIImage、UISlider 和 UIButton。

window 和 display 属性都是出口，在属性声明中，请注意使用 IBOutlet 标识符。IBOutlet 在 UIKit 头文件 IBOutletDeclarations.h 中实际上被定义为空。（也就是说，它在预处理器中被字面替换为源文件中的空内容）。但是，它是必需的，因为 Xcode 在读取你的头文件时会查找 IBOutlet，以确定哪些变量可以用作出口，并可以连接到界面中的相应 UI 元素。





click1 方法被定义为返回类型为 IBAction 的值。（这在 UI nibDeclarations.h 头文件中定义为 void。）与 IBOutlet 类似，Xcode 在检查你的头文件以识别可用作操作的方法时使用此标识符。

现在是时候修改你的类对应的 iPhone_AppDelegate.m 实现文件了。在这里，你要为 display 属性合成访问器方法（窗口访问方法已为你合成），并添加 click1 方法的定义。

### 注意

在进行任何更改之前，请先查看 Xcode 插入的 @synthesize 指令：

```
@synthesize window=_window;
```

如前所述，这将实例变量 _window 与接口部分中定义的属性 window 关联起来。这样做的原因是鼓励通过合成的访问器方法进行访问，而不是直接通过实例变量访问。

现在编辑你的实现文件，使其类似于程序 21.1 中所示的文件。

## 程序 21.1 iPhone_AppDelegate.m

```
#import "iPhone_AppDelegate.h"

@implementation iPhone_AppDelegate

@synthesize window=_window, display;

- (BOOL)application:(UIApplication *)application
didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // Override point for customization after application launch.
    //self.window makeKeyAndVisible;
    return YES;
}

-(IBAction) click1
{
    display.text = @"1";
}

- (void) dealloc {
    [window release];
    [display release];
    [super dealloc];
}

@end
```

applicationDidFinishLaunchingWithOptions: 方法会由 iPhone 运行时系统自动调用一次，正如其名称所暗示的，你的应用程序已完成启动。这是你可以初始化实例变量、在屏幕上绘制内容并使窗口可见以显示其内容的地方。最后这一操作是在方法末尾向你的窗口发送 makeKeyAndVisible 消息来完成的。

click1 方法通过设置 UILabel 的 text 属性，将出口变量 display 设置为字符串 1。在你将按钮的按下操作与此方法的调用连接后，它就能执行将 1 放入 iPhone 窗口中显示区域的所需操作。要建立此连接，你现在必须学习如何使用 Xcode 内置的界面设计工具。

## 设计界面

在图 21.4 和 Xcode 主窗口中，注意一个名为 MainWindow.xib 的文件。xib 文件包含你程序的用户界面信息，包括其窗口、按钮、标签、选项卡栏、文本字段等信息。当然，你目前还没有用户界面！那是下一步。

从左侧窗格中选择 MainWindow.xib 文件。这将使界面设计工具出现，如图 21.8 所示。右侧面板显示 iPhone 的主窗口，默认情况下它是空白且带有白色背景的。

![](img/5fde706c2403471710635b881cbb8ab4_476_0.png)

### 图 21.8 用户界面设计窗格。

从“查看”菜单中选择“实用工具”、“属性检查器”，然后再选择“实用工具”、“对象库”。你的窗口应以图 21.9 所示的一种显示格式出现。（如果你想尝试让屏幕与图形匹配，请查看编辑器和工具栏中选定的各种选项。此图显示了右上角窗格中的属性检查器和右下角窗格中的对象库，处于图标视图模式。）

我们要做的第一件事是将 iPhone 的窗口设置为黑色。为此，首先单击中间窗格中 iPhone 窗口内部。

如果你向下查看检查器窗格的“查看”部分，你会看到一个名为 Background 的属性。如果你单击 Background 旁边的白色填充矩形内部，它会为你弹出颜色选择。选择 Black Color，这会将检查器中 Background 属性旁边的矩形从白色更改为黑色。

![](img/5fde706c2403471710635b881cbb8ab4_477_0.png)

### 图 21.9 Interface Builder MainWindow.xib。

如果你查看代表 iPhone 窗口的中间窗格，你会发现它已变为黑色，如图 21.10 所示。

![](img/5fde706c2403471710635b881cbb8ab4_477_1.png)

### 图 21.10 iPhone 窗口变为黑色。

你可以通过从对象库窗格将对象拖入 iPhone 窗口来在 iPhone 界面窗口中创建新对象。现在拖动一个标签。当标签靠近窗口左侧、靠近顶部时释放鼠标，如图 21.11 所示。

![](img/5fde706c2403471710635b881cbb8ab4_478_0.png)

当你在窗口内移动标签时，会出现蓝色辅助线。有时它们会出现以帮助你将对象与窗口中先前放置的其他对象对齐。有时，它们会出现以确保你的对象与其他对象以及窗口边缘之间的间距足够大，以符合 Apple 的界面指南。

你随时可以在将来通过选择标签并将其拖动到窗口内的另一个位置来重新定位标签。

现在让我们为这个标签设置一些属性。在你的 iPhone 窗口中，如果它当前未被选中，请单击你刚刚创建的标签将其选中。请注意，检查器窗格会提供你窗口中当前选定对象的信息。我们不希望此标签默认显示任何文本，因此将文本值更改为空字符串。（也就是说，从检查器窗格中显示的文本字段中删除字符串 Label1。）

对于对齐属性，选择右对齐图标。最后，将标签的背景颜色更改为蓝色（或你选择的任何其他颜色），就像你将窗口的背景颜色更改为黑色一样。

现在让我们更改标签的大小。返回窗口，只需沿其角和边缘拉伸来调整标签大小。调整标签大小并重新定位它，使其看起来像图 21.12 中所示的那样。

![](img/5fde706c2403471710635b881cbb8ab4_479_0.png)

### 图 21.12 更改标签的属性和大小。

现在我们将向界面添加一个按钮。从对象库窗格中，将一个圆角矩形按钮对象拖入你的界面窗口，将其放置在窗口的左下角附近，如图 21.12 所示（注意此图显示对象库窗口已从图标视图更改为列表视图）。你可以通过两种方式之一更改按钮上的标签：双击按钮然后键入文本，或在检查器窗格中设置标题字段。无论你选择哪种方式，都要使你的窗口与图 21.13 中所示的窗口一致。

现在我们有一个标签，我们希望将其连接到程序中的 display 实例变量，以便当我们在程序中设置该变量时，标签的文本会发生变化。

我们还有一个标记为 1 的按钮，我们希望将其设置为在每次按下时调用我们的 click1 方法。该方法将 display 的文本字段值设置为 1。并且由于该变量将连接到标签，标签随后会被更新。作为回顾，我们要设置的序列如下：

- 1. 用户按下标记为 1 的按钮。
- 2. 此事件导致 click1 方法被执行。
- 3. click1 方法将实例变量 display 的 text 属性更改为字符串 1。
- 4. 因为 `UILabel` 对象 `display` 连接到 iPhone 窗口中的标签，该标签会更新为相应的文本值，即值 1。

![](img/5fde706c2403471710635b881cbb8ab4_480_0.png)

### 图 21.13 向界面添加按钮。

为了使此序列工作，我们只需建立两个连接。有几种方法可以做到这一点，这里我们只描述一种方法。

首先，让我们在第三个窗格中显示源代码。为此，首先选择“查看”、“实用工具”、“隐藏实用工具”。接下来选择“查看”、“编辑器”、“助手”。希望你的 Xcode 窗口将接近图 21.14 中所示的窗口。

首先，让我们将按钮连接到 `fraction` 方法 `click1`。你可以通过按住 Control 键的同时单击按钮，并将屏幕上出现的蓝色线条拖动到最右侧窗格中显示的 click1 方法来实现此操作（你可以将其拖动到接口部分中声明的方法，也可以拖动到实现部分中定义的方法）。如图 21.15 所示。

现在，让我们将 `display` 变量连接到标签。选择 iPhone 窗口中的标签，按住 Control 键并单击-拖动出现的蓝色线条到接口文件中的 `display` 属性声明。如图 21.16 所示。

当你释放鼠标时，连接即建立。





![](img/5fde706c2403471710635b881cbb8ab4_481_0.png)

图 21.14 在界面旁边显示源代码。

![](img/5fde706c2403471710635b881cbb8ab4_481_1.png)

图 21.15 为按钮添加操作。

![](img/5fde706c2403471710635b881cbb8ab4_482_0.png)

图 21.16 连接出口变量。

搞定了；你完成了！从产品菜单或工具栏中选择运行。如果一切顺利，程序将成功构建并开始执行。当执行开始时，你的程序将被加载到 iPhone 模拟器中，模拟器将出现在你的计算机显示器上。模拟器窗口应如本章开头所示的图 21.1 所示。你可以通过简单点击模拟器来模拟按下按钮。当你这样做时，我们概述的步骤序列和你建立的连接应该会导致显示器顶部显示一个 1，如图 21.2 所示。

## iPhone 分数计算器

下一个示例稍微复杂一些，但前一个示例中的概念同样适用。我们不会展示创建此示例的所有步骤，而是给出步骤摘要和设计方法概述。当然，我们也会展示所有代码。

首先，让我们看看应用程序的工作方式。图 21.17 显示了应用程序在启动后在模拟器中的样子。

计算器应用程序允许你先输入分子，按下标记为 Over 的键，然后输入分母，从而输入分数。因此，要输入分数 2/5，你会按 2，然后按 Over，再按 5。你会注意到，与其他计算器不同，这个计算器实际上在显示屏上显示分数，2/5 显示为 2/5。

输入一个分数后，你通过按下相应标记的键 +、-、x 或 ÷ 来选择一个操作——加法、减法、乘法或除法。

输入第二个分数后，你通过按下 = 键来完成操作，就像使用标准计算器一样。

### 注意

此计算器设计为仅在两个分数之间执行单个操作。将此限制删除留作本章末尾的练习。

![](img/5fde706c2403471710635b881cbb8ab4_483_0.png)

图 21.17 启动后的分数计算器。

按键时显示屏会持续更新。图 21.18 显示了输入分数 4/6 并按下乘法键后的显示屏。图 21.19 显示了将分数 4/6 和 2/8 相乘的结果。你会注意到，1/6 的结果表明结果首先被约分了。

## 启动新的 Fraction_Calculator 项目

第一个 iPhone 程序是从基于 Windows 的项目模板开始的。在这里，你直接在应用程序控制器（AppDelegate 类）中完成了（最少的）UI 工作。这不是开发 UI 丰富型应用程序的推荐方法。AppDelegate 类通常只处理与应用程序本身状态相关的更改，例如当应用程序完成启动或即将被停用时。

视图控制器（使用 `UIViewController` 类实现）是你应该执行与 UI 相关操作的地方。这可能是显示文本、响应按钮按下，或在 iPhone 屏幕上放置一个全新的视图。

![](img/5fde706c2403471710635b881cbb8ab4_484_0.png)

图 21.18 输入操作。

![](img/5fde706c2403471710635b881cbb8ab4_484_1.png)

图 21.19 两个分数相乘的结果。

对于第二个程序示例，你将从创建新项目开始。这次，从新建项目窗口中选择基于视图的应用程序。将新项目命名为 Fraction_Calculator。

创建项目后，这次你会注意到为你定义了两个类模板。Fraction_CalculatorAppDelegate.h 和 Fraction_CalculatorAppDelegate.m 定义了项目的应用程序控制器类，而 Fraction_CalculatorViewController.h 和 Fraction_CalculatorViewController.m 定义了项目的视图控制器类。如前所述，你将在后者类中完成所有工作。

我们将首先从应用程序控制器类开始。它包含两个实例变量：一个用于引用 iPhone 的窗口，另一个用于视图控制器。Xcode 已为你设置好这两者。事实上，你不需要对应用程序控制器的 .h 或 .m 文件进行任何更改。

Fraction_CalculatorAppDelegate 接口文件如程序 21.2 所示。

### 程序 21.2 Fraction_CalculatorAppDelegate.h 接口文件

```
#import <UIKit/UIKit.h>
@class Fraction_CalculatorViewController;
@interface Fraction_CalculatorAppDelegate : NSObject <UIApplicationDelegate> {
@property (nonatomic, retain) IBOutlet UIWindow *window;
@property (nonatomic, retain) IBOutlet Fraction_CalculatorViewController *viewController;
@end
```

UIWindow 实例变量 window 与第一个程序示例中的用途相同：它表示 iPhone 的窗口。Fraction_CalculatorViewController 实例变量表示将管理与用户的所有交互以及显示的视图控制器。在这个类的实现文件中，你将放置与这些任务相关的所有工作。

程序 21.2 显示了应用程序控制器类的实现文件，不包括我们此处未展示的任何“存根”方法。如前所述，我们不会在此文件中完成任何工作，就像我们在程序 21.1 中所做的那样；所有这些都委托给了视图控制器。因此，此文件看起来未经修改，完全与你创建新项目时 Xcode 为你生成的一样。

### 程序 21.2 Fraction_CalculatorAppDelegate.m 实现文件

```
#import "Fraction_CalculatorAppDelegate.h"
#import "Fraction_CalculatorViewController.h"
@implementation Fraction_CalculatorAppDelegate
@synthesize window=_window
@synthesize viewController=_viewController
- (BOOL)applicationDidFinishLaunching:(UIApplication *)application {
// Override point for customization after app launch
self.window.rootViewController = self.viewController;
[self.window makeKeyAndVisible];
return YES;
}
- (void)dealloc {
[_window release];
[_viewController release];
[super dealloc];
}
@end
```

## 定义视图控制器

现在让我们为视图控制器类 Fraction_CalculatorViewController 编写代码。我们将从接口文件开始。这在程序 21.2 中显示。

### 程序 21.2 Fraction_CalculatorViewController.h 接口文件

```
#import <UIKit/UIKit.h>
#import "Calculator.h"

@interface Fraction_CalculatorViewController : UIViewController {
    UILabel     *display;
    char        op;
    int         currentNumber;
    NSMutableString *displayString;
    BOOL        firstOperand, isNumerator;
    Calculator  *myCalculator;
}

@property (nonatomic, retain) IBOutlet UILabel *display;
@property (nonatomic, retain) NSMutableString *displayString;

-(void) processDigit: (int) digit;
-(void) processOp: (char) theOp;
-(void) storeFracPart;

// Numeric keys
- (IBAction) clickDigit: (UIButton *) sender

// Arithmetic Operation keys
-(IBAction) clickPlus;
-(IBAction) clickMinus;
-(IBAction) clickMultiply;
-(IBAction) clickDivide;

// Misc. Keys
-(IBAction) clickOver;
-(IBAction) clickEquals;
-(IBAction) clickClear;

@end
```

有一些辅助变量用于构建分数（currentNumber、firstOperand 和 isNumerator），以及用于构建显示字符串（displayString）。还有一个计算器对象（myCalculator），可以执行两个分数之间的实际计算。我们将把一个名为 clickDigit: 的单一方法关联起来，以处理按下 0-9 中的任何数字键。此方法将接受一个参数，指示实际按下的数字键，你很快就会看到。





最后，我们定义方法来处理存储要执行的操作（clickPlus、clickMinus、clickMultiply、clickDivide），在按下 = 键时执行实际计算（clickEquals），清除当前操作（clickClear），以及在按下 Over 键时分隔分子和分母（clickOver）。定义了几个方法（processDigit:、processOp: 和 storeFracPart）来协助上述工作。程序 21.2 显示了此控制器类的实现文件。

## 程序 21.2 Fraction_CalculatorViewController.m 实现文件

```objc
#import "Fraction_CalculatorViewController.h"
@implementation Fraction_CalculatorViewController
@synthesize display, displayString;
- (void)dealloc {
[display release];
[displayString release];
[myCalculator release];
[super dealloc];
}
- (void) viewDidLoad {
// Override point for customization after application launch
firstOperand = YES;
isNumerator = YES;
self.displayString = [NSMutableString stringWithCapacity: 40];
myCalculator = [[Calculator alloc] init];
}
- (void) processDigit: (int) digit {
currentNumber = currentNumber * 10 + digit;
[displayString appendString:
[NSString stringWithFormat: @"%i", digit]];
display.text = displayString;
}
- (IBAction) clickDigit: (UIButton *) sender {
int digit = sender.tag;
[self processDigit: digit];
}
- (void) processOp: (char) theOp {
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
display.text = displayString;
}
```

```objc
-(void) storeFracPart
{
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
    currentNumber = 0;
}
```

```objc
-(IBAction) clickOver
{
    [self storeFracPart];
    isNumerator = NO;
    [displayString appendString: @" / "];
    display.text = displayString;
}
```

```objc
// Arithmetic Operation keys
-(IBAction) clickPlus
{
    [self processOp: '+'];
}

-(IBAction) clickMinus
{
    [self processOp: '-'];
}

-(IBAction) clickMultiply
{
    [self processOp: '*'];
}

-(IBAction) clickDivide
{
    [self processOp: '/'];
}

// Misc. Keys

-(IBAction) clickEquals
{
    if ( firstOperand == NO ) {
        [self storeFracPart];
        [myCalculator performOperation: op];

        [displayString appendString: @" = "];
        [displayString appendString: [myCalculator.accumulator
            convertToString]];
        display.text = displayString;

        currentNumber = 0;
        isNumerator = YES;
        firstOperand = YES;
        [displayString setString: @""];
    }
}

-(IBAction) clickClear
{
    isNumerator = YES;
    firstOperand = YES;
    currentNumber = 0;
    [myCalculator clear];

    [displayString setString: @""];
    display.text = displayString;
}

@end
```

计算器窗口仍然只包含一个标签，与之前的应用程序一样，我们仍然将其称为 `display`。当用户逐个数字输入数字时，我们需要在过程中构建数字。变量 `currentNumber` 保存正在构建的数字，而 BOOL 变量 `firstOperand` 和 `isNumerator` 跟踪这是输入的第一个还是第二个操作数，以及用户当前是正在输入该操作数的分子还是分母。

当计算器上按下数字按钮时，我们设置它，以便将一些标识信息传递给 clickDigit: 方法，以识别按下了哪个数字按钮。这是通过在检查器窗格中将按钮的 Tag 属性设置为每个数字按钮的唯一值来完成的。在此情况下，我们希望将标记设置为相应的数字。因此，标记为 0 的按钮的标记将设置为 0，标记为 1 的按钮的标记将设置为 1，依此类推。发送到 clickDigit: 方法的 sender 参数是在 iPhone 窗口中按下的实际 UIButton 对象。通过访问此对象的 tag 属性，可以检索按钮的标记值。这在 clickDigit: 方法中完成，如下所示：

```objc
- (IBAction) clickDigit: (UIButton *) sender
{
    int digit = sender.tag;

    [self processDigit: digit];
}
```

与第一个应用程序相比，程序 21.2 中有更多的按钮。视图控制器实现文件中的大部分复杂性都围绕构建分数和显示分数。如前所述，当按下数字按钮 0–9 时，操作方法 clickDigit: 会被执行。该方法调用 processDigit: 方法，将数字附加到变量 currentNumber 中正在构建的数字的末尾。该方法还将数字添加到变量 displayString 中保存的当前显示字符串，并更新显示：

```objc
-(void) processDigit: (int) digit
{
    currentNumber = currentNumber * 10 + digit;

    [displayString appendString:
        [NSString stringWithFormat: @
```

当按下 = 键时，将调用 clickEquals 方法来执行操作。计算器在两个分数之间执行操作，并将结果存储在其累加器中。此累加器在 clickEquals 方法内部获取，并将结果添加到显示中。

## 分数类

分数类与本文前面示例中的基本保持不变。添加了一个新的 convertToString 方法，用于将分数转换为其等效的字符串表示。程序 21.2 显示了分数接口文件，紧随其后的是相应的实现文件。

## 程序 21.2 Fraction.h 接口文件

```objc
#import <UIKit/UIKit.h>

@interface Fraction : NSObject {
    int numerator;
    int denominator;
}

@property int numerator, denominator;

-(void) print;
-(void) setTo: (int) n over: (int) d;
-(Fraction *) add: (Fraction *) f;
-(Fraction *) subtract: (Fraction *) f;
-(Fraction *) multiply: (Fraction *) f;
-(Fraction *) divide: (Fraction *) f;
-(double) convertToNum;
-(NSString *) convertToString;

@end
```

## 程序 21.2 Fraction.m 实现文件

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
        return NAN;
}

-(NSString *) convertToString
{
    if (numerator == denominator) {
        if (numerator == 0)
            return @"0";
        else
            return @"1";
    }
    else if (denominator == 1)
        return [NSString stringWithFormat: @"%i", numerator];
    else
        return [NSString stringWithFormat: @"%i/%i", numerator, denominator];
}
```

```objc
// add a Fraction to the receiver

-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    // result will store the result of the addition
    Fraction *result = [[[Fraction alloc] init] autorelease];

    result.numerator = numerator * f.denominator +
    denominator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

```objc
-(Fraction *) subtract: (Fraction *) f
{
    // To sub two fractions:
    // a/b - c/d = ((a*d) - (b*c)) / (b * d)

    Fraction *result = [[[Fraction alloc] init] autorelease];

    result.numerator = numerator * f.denominator -
    denominator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

```objc
-(Fraction *) multiply: (Fraction *) f
{
    Fraction *result = [[[Fraction alloc] init] autorelease];

    result.numerator = numerator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

```objc
-(Fraction *) divide: (Fraction *) f
{
    Fraction *result = [[[Fraction alloc] init] autorelease];
```





result.numerator = numerator * f.denominator;
result.denominator = denominator * f.numerator;
[result reduce];
return result;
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
    while (v != 0) {
        temp = u % v;
        u = v;
        v = temp;
    }
    numerator /= u;
    denominator /= u;
}
@end

convertToString: 方法会检查分数的分子和分母，以生成更悦目的结果。如果分子和分母相等（但不为零），我们返回 @"1"。如果分子为零，则返回字符串 @"0"。如果分母为 1，则它是整数：无需显示分母。
回顾在 convertToString: 内部使用的 stringWithFormat: 方法，它根据格式字符串（类似于 NSLog）和逗号分隔的参数列表返回一个字符串。你通过用逗号分隔参数来向接受可变数量参数的方法传递参数，就像你将参数传递给 NSLog 函数时一样。

## 处理分数的计算器类

接下来，是时候来看看 Calculator 类了。其概念与本书前面开发的同名类相似。但是，在此情况下，我们的计算器必须知道如何处理分数。以下是我们新的 Calculator 类接口和实现文件。

## 程序 21.2 Calculator.h 接口文件

```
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

## 程序 21.2 Calculator.m 实现文件

```
#import "Calculator.h"

@implementation Calculator

@synthesize operand1, operand2, accumulator;

-(id) init
{
    self = [super init];

    if (self) {
        operand1 = [[Fraction alloc] init];
        operand2 = [[Fraction alloc] init];
        accumulator = [[Fraction alloc] init];
    }

    return self;
}

-(void) clear
{
    accumulator.numerator = 0;
    accumulator.denominator = 0;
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

## 设计 UI

你可能已经注意到，你的项目中有两个 xib 文件：一个名为 MainWindow.xib，另一个名为 Fraction_CalculatorViewController.xib。你根本不需要处理前一个文件，因此在左侧窗格中选择后一个文件将其打开。在出现的 View 窗口中设计你的界面。这是与你的视图控制器（Fraction_CalculatorViewController）关联的视图，并在应用程序开始执行时自动加载。

> 注意
> 随着你对 iOS 应用程序开发了解得更多，你会发现可以使用许多不同的视图控制器，每个控制器通常控制 iPhone 显示屏上的一个视图。你将学习如何在视图之间切换以及如何在它们之间传递数据。在那种情况下，你不仅会有两个以上的 nib 文件，而且通常每个视图控制器都有一个单独的 nib 文件。

将视图中每个数字按钮与 clickDigit: 方法建立连接。为此，依次 Control-点击-拖动每个按钮到视图控制器的接口或实现文件中的 clickDigit: 方法。另外，对于每个数字按钮，在检查器窗格中将 Tag 值设置为与按钮标题对应的数字。因此，对于标记为 0 的数字按钮，将 Tag 值设置为 0；对于标记为 1 的数字按钮，将 Tag 值设置为 1，以此类推。

在 View 窗口中绘制其余按钮并建立相应的连接。就这样！你的界面设计已完成，你的分数计算器应用程序已准备好投入使用。

## 总结

图 21.20 显示了 Xcode 项目窗口，以便你可以看到与分数计算器项目相关的所有文件。

![](img/5fde706c2403471710635b881cbb8ab4_496_0.png)

图 21.20 分数计算器项目文件。

以下总结了你创建 iPhone 分数计算器应用程序所遵循的步骤：

- 1. 创建了一个新的基于视图的应用程序。
- 2. 将 UI 代码输入到 Fraction_CalculatorViewController .h 和 .m 文件中。
- 3. 将 Fraction 和 Calculator 类添加到项目中。
- 4. 打开 Fraction_CalculatorViewController.xib 以创建 UI。
- 5. 将 View 窗口的背景设置为黑色。
- 6. 创建了一个标签和按钮，并将它们定位在 View 窗口内。
- 7. 从 View 窗口中创建的标签 Control-点击-拖动到 UILabel IBOutlet 属性 display。
- 8. 从 View 窗口中的每个按钮 Control-点击-拖动到相应的 IBAction 方法。对于每个数字按钮，你选择了 clickDigit: 方法。另外，对于每个数字按钮，你将 tag 属性设置为相应的数字 0–9，以便 clickDigit: 方法可以识别按下了哪个按钮。

学习如何使用视图控制器是一项值得的练习，尽管这比仅在应用程序委托对象中完成所有工作要多一些工作。希望这篇关于 iOS 应用程序开发的简要介绍能为你编写自己的 iPhone 应用程序提供一个良好的开端。如前所述，UIKit 提供了许多功能，有很多内容等待你去探索！

我们的分数计算器应用程序存在一些局限性。其中许多将在随后的练习中得到解决。

## 练习

- 1. 向分数计算器应用程序添加一个“转换”按钮。按下按钮时，使用 Fraction 类的 convertToNum 方法生成分数结果的数值表示形式。将该结果转换为字符串，并在计算器的显示屏上显示。
- 2. 修改分数计算器应用程序，以便在输入分子之前按下 – 键时，可以输入负分数。
- 3. 如果为第一个或第二个操作数的分母输入零值，则在分数计算器的显示屏上显示字符串 Error。
- 4. 修改分数计算器应用程序，以便可以链式计算。例如，允许键入以下操作：1/5 + 2/7 – 3/8 =
- 5. 你可以向应用程序添加一个图标，该图标将出现在 iPhone 的主屏幕上。可以通过将其拖动到如图 21.6 所示的 App Icons 部分来完成。对于普通尺寸的图标（iPhone 3GS 及更早型号），图标大小应为 57x57 像素。对于 Retina 显示屏 iPhone（iPhone 4 及更晚型号），图标图像文件应为 114x114 像素。

在互联网上找到一个合适的计算器图像供你使用，并设置分数计算器使用此图像作为其应用程序图标。

- 6. 通过为按钮使用自己的图像，为计算器的按钮赋予自定义外观。首先将图像添加到你的项目中（将其拖入左侧窗格）。接下来，在检查器窗口中将按钮的类型设置为 Custom，并将图像设置为你刚刚复制到项目中的文件。图 21.21 显示了一个使用此类自定义图像的分数计算器。此计算器可从 Apple App Store 免费获得，其源代码已发布在本书的论坛上（classroomM.com/objective-c）。

![](img/5fde706c2403471710635b881cbb8ab4_498_0.png)

图 21.21 带有自定义按钮的分数计算器





# 附录 A

# 术语表

本附录包含您将遇到的许多术语的非正式定义。其中一些术语直接与 Objective-C 语言本身相关，而另一些术语的词源则来自面向对象编程学科。在后一种情况下，我提供了该术语在 Objective-C 语言中特定应用下的含义。

- **抽象类** 旨在使创建子类更容易的类。实例是从子类创建的，而不是从抽象类创建的。另请参阅具体子类。

- **访问器方法** 用于获取或设置实例变量值的方法。使用访问器方法来设置和检索实例变量的值与数据封装的方法论一致。

- **应用程序工具包** 用于开发应用程序用户界面的框架，其中包括菜单、工具栏和窗口等对象。它是 Cocoa 的一部分，更常被称为 AppKit。

- **归档** 将对象的数据转换为以后可以恢复（解档）的格式。

- **数组** 值的有序集合。数组可以定义为基本 Objective-C 类型，并通过 Foundation 下的 NSArray 和 NSMutableArray 类实现为对象。

- **自动变量** 在进入和退出语句块时自动分配和释放的变量。自动变量的作用域限于定义它们的块，且没有默认初始值。它们可选地由关键字 auto 修饰。

- **自动释放池** Foundation 框架中定义的一个对象，用于跟踪在池本身释放时应释放的对象。通过向对象发送 autorelease 消息将其添加到池中。

- **位字段** 包含一个或多个指定位宽度的整数字段的结构。位字段的访问和操作方式与其他结构成员相同。

- **块** 由 Apple, Inc. 添加到 C 语言的扩展。块具有类似函数的语法，在定义时会捕获其作用域内变量的值，并可以赋值给变量或作为参数传递给方法或函数。块可以高效地调度到另一个线程或处理器中执行。

- **类别** 在指定名称下分组在一起的一组方法。类别可以模块化类的方法定义，并可用于向现有类添加新方法。

- **字符串** 以空字符结尾的字符序列。

- **类** 一组实例变量和可访问这些变量的方法。定义类后，可以创建该类的实例（即对象）。

- **类方法** 以加号（+）开头定义并在类对象上调用的方法。另请参阅实例方法。

- **类对象** 标识特定类的对象。类名可以用作消息的接收者以调用类方法。在其他位置，可以在类上调用类方法以创建类对象。

- **集群** 一个抽象类，它将一组私有具体子类分组，并通过抽象类为用户提供简化的接口。

- **Cocoa** 由 Foundation、Core Data 和 Application Kit 框架组成的开发环境。

- **Cocoa Touch** 由 Foundation、Core Data 和 UIKit 框架组成的开发环境。

- **集合** Foundation 框架中的对象，可以是数组、字典或集，用于对相关对象进行分组和操作。

- **编译时间** 分析源代码并将其转换为称为目标代码的较低级别格式的时间。

- **组合类** 由其他类的对象组成的类；通常用作子类化的替代方案。

- **具体子类** 抽象类的子类。可以从具体子类创建实例。

- **遵循** 如果类直接通过实现或间接通过继承采用协议中的所有必需方法，则该类遵循该协议。

- **常量字符串** 用一对双引号括起来的字符序列。如果前面带有 @ 字符，则它定义了类型为 NSConstantString 的常量字符串对象。

- **数据封装** 对象的数据存储在其实例变量中，并且仅由对象的方法访问的概念。这保持了数据的完整性。

- **代理** 由另一个对象指示执行操作的对象。

- **指定初始化器** 类中或子类中（通过向 super 发送消息）所有其他初始化方法都将调用的方法。

- **字典** 键/值对的集合，在 Foundation 下通过 NSDictionary 和 NSMutableDictionary 类实现。

- **指令** 在 Objective-C 中，以 at 符号（@）开头的特殊结构。@interface、@implementation、@end 和 @class 是指令的示例。

- **分布式对象** 一个应用程序中的 Foundation 对象与另一个应用程序（可能在另一台机器上运行）中的 Foundation 对象进行通信的能力。

- **动态绑定** 在运行时而不是在编译时确定要与对象一起调用的方法。

- **动态类型** 在运行时而不是在编译时确定对象所属的类。另请参阅静态类型。

- **封装** 另请参阅数据封装。

- **外部变量** 另请参阅全局变量。

- **工厂方法** 另请参阅类方法。

- **工厂对象** 另请参阅类对象。

- **正式协议** 在与 @protocol 指令声明的名称下分组在一起的一组相关方法。不同的类（不一定相关）可以通过实现（或继承）其所有必需方法来采用正式协议。另请参阅非正式协议。

- **转发** 将消息及其关联参数发送到另一个方法以执行的过程。

- **Foundation 框架** 一组类、函数和协议，构成应用程序开发的基础，提供内存管理、文件和 URL 访问、归档和处理集合、字符串以及数字和日期对象等基本设施。

- **框架** 一组相关的类、函数、协议、文档、头文件和其他资源。例如，Cocoa 框架用于在 Mac OS X 下开发交互式图形应用程序。

- **函数** 由名称标识的语句块，可以按值接受一个或多个传递给它的参数，并可选地返回一个值。函数可以是定义它们的文件的局部（静态）函数，也可以是全局函数，在这种情况下，它们可以从其他文件中定义的函数或方法调用。

- **垃圾回收** 一种内存管理系统，会自动释放未引用对象所使用的内存。iPhone 运行时环境不支持垃圾回收。

- **gcc** 自由软件基金会（FSF）开发的编译器的名称。gcc 支持多种编程语言，包括 C、Objective-C 和 C++；gcc 是 Mac OS X 中用于编译 Objective-C 程序的标准编译器。

- **gdb** 用于调试用 gcc 编译的程序的标准调试工具。

- **获取器方法** 检索实例变量值的访问器方法。另请参阅设置器方法。

- **全局变量** 在任何方法或函数之外定义的变量，可以被同一源文件中的任何方法或函数，或者从将该变量声明为 extern 的其他源文件中访问。

- **头文件** 包含常见定义、宏和变量声明的文件，通过 #import 或 #include 语句包含在程序中。

- **id** 可以保存任何类型对象指针的通用对象类型。

- **不可变对象** 值不能被修改的对象。Foundation 框架中的示例包括 NSString、NSDictionary 和 NSArray。另请参阅可变对象。

- **实现部分** 类定义中包含相应接口部分（或协议定义指定）中声明的方法的实际代码（即实现）的部分。

- **非正式协议** 作为类别（通常是根类的类别）声明的一组逻辑相关的方法。与正式协议不同，非正式协议中的所有方法都不必实现。另请参阅正式协议。

- **继承** 从类（从根对象开始）向下传递方法和实例变量到子类的过程。

- **实例** 类的具体表示。实例通常是通过向类对象发送 alloc 或 new 消息创建的对象。

- **实例方法** 可以由类的实例调用的方法。另请参阅类方法。

- **实例变量** 在接口部分（或从父类继承）中声明并在对象的每个实例中包含的变量。实例方法可以直接访问其实例变量。

- **Interface Builder** Mac OS X 下用于构建应用程序图形用户界面的工具。

- **接口部分** 用于声明类、其超类、实例变量和方法的部分。对于每个方法，还会声明参数类型和返回类型。另请参阅实现部分。

- **国际化** 另请参阅本地化。

- **isa** 所有对象继承的在根对象中定义的特殊实例变量。isa 变量用于在运行时标识对象所属的类。

- **链接** 将一个或多个目标文件转换为可执行程序的过程。

- **局部变量** 作用域限于定义它的块的变量。变量可以是方法、函数或语句块的局部变量。

- **本地化** 使程序适合在特定地理区域内执行的过程，通常通过将消息翻译成本地语言并处理本地时区、货币符号、日期格式，


等等，有时候本地化仅用于指代语言翻译，而国际化一词用于指代其余过程。

**消息** 发送给对象（接收者）的方法及其相关参数。

**消息表达式** 用方括号括起来的表达式，用于指定对象（接收者）以及要发送给该对象的消息。

**方法** 属于某个类的过程，可以通过向类对象或类的实例发送消息来执行。另请参阅类方法和实例方法。

**可变对象** 值可以更改的对象。Foundation 框架支持可变和不可变的数组、集合、字符串和字典。另请参阅不可变对象。

**nil** 类型为 id 的对象，用于表示无效对象。其值定义为 0。nil 可以接收消息。

**通知** 当特定事件发生时，向已注册以接收警报（通知）的对象发送消息的过程。

**NSObject** Foundation 框架下的根对象。

**空字符** 值为 0 的字符。空字符常量表示为 '\0'。

**空指针** 无效指针值，通常定义为 0。

**对象** 一组变量和相关方法。可以向对象发送消息，以导致其某个方法被执行。

**面向对象编程** 基于类和对象，并对这些对象执行操作的编程方法。

**父类** 另一个类继承的类。也称为超类。

**指针** 引用另一个对象或数据类型的值。指针被实现为内存中特定对象或值的地址。类的实例是指向对象数据在内存中位置的指针。

**多态性** 不同类的对象接受相同消息的能力。

**预处理器** 一个程序，它对源代码进行第一遍扫描，处理以 # 开头的行，这些行 presumably 包含特殊的预处理器语句。常见用途包括使用 #define 定义宏、使用 #import 和 #include 包含其他源文件，以及使用 #if、#ifdef 和 #ifndef 有条件地包含源行。

**过程式编程语言** 程序由操作一组数据的过程和函数定义的语言。

**属性声明** 一种为实例变量指定属性的方法，使编译器能够为实例变量生成无泄漏且线程安全的访问器方法。属性声明还可用于为将在运行时动态加载的访问器方法声明属性。

**属性列表** 不同类型对象的标准化格式表示。属性列表通常以 XML 格式存储。

**协议** 类必须实现以符合或采用该协议的方法列表。协议提供了一种跨类标准化接口的方式。另请参阅正式协议和非正式协议。

**接收者** 接收消息的对象。接收者可以从被调用的方法内部称为 self。

**引用计数** 另请参阅保留计数。

**保留计数** 对象被引用次数的计数。通过向对象发送 retain 消息来递增，通过向其发送 release 消息来递减。

**根对象** 继承层次结构中最顶层且没有父类的对象。

**运行时** 程序执行的时间；也负责执行程序指令的机制。

**选择器** 用于为对象选择要执行的方法的名称。编译后的选择器类型为 SEL，可以使用 @selector 指令生成。

**self** 方法内部用于引用消息接收者的变量。

**集合** 在 Foundation 下由 NSSet、NSMutableSet 和 NSCountedSet 类实现的唯一对象的无序集合。

**设置器方法** 设置实例变量值的访问器方法。另请参阅获取器方法。

**语句** 以分号结束的一个或多个表达式。

**语句块** 用一组花括号括起来的一个或多个语句。可以在语句块内声明局部变量，其作用域限于该块。

**静态函数** 使用 static 关键字声明的函数，只能由同一源文件中定义的其他函数或方法调用。

**静态类型** 在编译时显式标识对象所属的类。另请参阅动态类型。

**静态变量** 作用域限于其定义所在块或模块的变量。静态变量的默认初始值为 0，并在方法或函数调用之间保留其值。

**结构** 可以包含不同类型成员的聚合数据类型。结构可以赋值给其他结构，作为参数传递给函数和方法，也可以由它们返回。

**子类** 也称为子类，子类从其父类或超类继承方法和实例变量。

**super** 方法中用于引用接收者父类的关键字。

**超类** 特定类的父类。另请参阅 super。

**合成方法** 编译器为您自动创建的设置器或获取器方法。它被添加到 Objective-C 2.0 语言中。

**UIKit** 用于为 iOS 设备开发应用程序的框架。除了提供用于处理窗口、按钮和标签等常规 UI 元素的类之外，它还定义了用于处理设备特定功能（如加速度计和触摸界面）的类。UIKit 是 Cocoa Touch 的一部分。

**Unicode 字符** 用于表示包含多达数百万个字符的字符集中字符的标准。`NSString` 和 `NSMutableString` 类用于处理包含 Unicode 字符的字符串。

**联合** 聚合数据类型，例如包含共享同一存储区域的成员的结构。任何给定时间，只有一个成员可以占用该存储区域。

**Xcode** 用于 Mac OS X 程序开发的编译和调试工具。

**XML** 可扩展标记语言。Mac OS X 上生成的属性列表的默认格式。

**区域** 用于分配数据和对象的指定内存区域。程序可以使用多个区域来更高效地管理内存。

*本页故意留空*

# 附录 B

### 地址簿源代码

出于参考目的，以下是您在第二部分“Foundation 框架”中使用的地址簿示例的完整接口和实现文件。这包括 AddressCard 和 AddressBook 类的定义。您应该在系统上实现这些类；然后扩展类定义，使其更加实用和强大。这是学习语言并熟悉构建程序、使用类和对象以及使用 Foundation 框架的绝佳方式。

### AddressCard 接口文件

```
#import <Foundation/Foundation.h>

@interface AddressCard : NSObject <NSCopying, NSCoding> {
    NSString    *name;
    NSString    *email;
}

@property (nonatomic, copy) NSString *name, *email;

-(void) setName: (NSString *) theName andEmail: (NSString *) theEmail;
-(void) retailName: (NSString *) theName andEmail: (NSString *) theEmail;
-(NSComparisonResult) compareNames: (id) element;

-(void) print;

@end
```

### AddressBook 接口文件

```
#import <Foundation/Foundation.h>
#import "AddressCard.h"

@interface AddressBook: NSObject <NSCopying, NSCoding>
{
    NSString    *bookName;
    NSMutableArray  *book;
}

@property (nonatomic, copy) NSString *bookName;
@property (nonatomic, copy) NSMutableArray *book;

-(id) initWithName: (NSString *) name;
-(void) sort;
-(void) addCard: (AddressCard *) theCard;
-(void) sort2;
-(void) removeCard: (AddressCard *) theCard;
-(int) entries;
-(void) list;
-(AddressCard *) lookup: (NSString *) theName;

@end
```

### AddressCard 实现文件

```
#import "AddressCard.h"

@implementation AddressCard

@synthesize name, email;

-(void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    self.name = theName;
    self.email = theEmail;
}

// Compare the two names from the specified address cards
//-(NSComparisonResult) compareNames: (id) element
{
    return [name compare: [element name]];
}
```




## AddressBook 实现文件

```objective-c
-(void) print
{
    NSLog (@"=====================================");
    NSLog (@"%-3ls ", name UTF8String);
    NSLog (@"%-3ls ", email UTF8String);
    NSLog (@"");
    NSLog (@"");
    NSLog (@"");
    NSLog (@" 0 0");
    NSLog (@"=====================================");
}
```

```objective-c
-(id) copyWithZone: (NSZone *) zone
{
    id newCard = [[[self class] allocWithZone: zone] init];
    [newCard retainName: name andEmail: email];
    return newCard;
}
```

```objective-c
-(void) retainName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = [theName retain];
    email = [theEmail retain];
}
```

```objective-c
-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}
```

```objective-c
-(id) initWithCoder: (NSCoder *) decoder
{
    name = [[decoder decodeObjectForKey: @"AddressCardName"] retain];
    email = [[decoder decodeObjectForKey: @"AddressCardEmail"] retain];
    return self;
}
```

```objective-c
-(void) dealloc
{
    [name release];
    [email release];
    [super dealloc];
}
@end
```

## AddressBook 实现文件

```objective-c
#import "AddressBook.h"

@implementation AddressBook

@synthesize book, bookName;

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

-(id) init
{
    return [self initWithName: @"Unnamed Book"];
}

-(void) sort
{
    [book sortUsingSelector: @selector(compareNames:)];
}

// Alternate sort using blocks
-(void) sort2
{
    [book sortUsingComparator:
        ^(id obj1, id obj2) {
            return [[obj1 name] compare: [obj2 name]];
        }];
}

-(void) addCard: (AddressCard *) theCard
{
    [book addObject: theCard];
}
```

```objective-c
-(void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}

-(int) entries
{
    return [book count];
}

-(void) list
{
    NSLog (@"======= Contents of: %@ =======", bookName);
    for ( AddressCard *theCard in book )
        NSLog (@"%-20s %-32s", [theCard.name UTF8String],
               [theCard.email UTF8String]);
    NSLog (@"======= End of Contents =======");
}

// lookup address card by name - assumes an exact match

-(AddressCard *) lookup: (NSString *) theName
{
    for ( AddressCard *nextCard in book )
        if ( [[nextCard name] caseInsensitiveCompare: theName]
             == NSOrderedSame )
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
    [encoder encodeObject:bookName forKey: @"AddressBookName"];
    [encoder encodeObject:book forKey: @"AddressBookBook"];
}
```

```objective-c
-(id) initWithCoder: (NSCoder *) decoder
{
    bookName = [[decoder decodeObjectForKey: @"AddressBookName"]
                     retain];
    book = [[decoder decodeObjectForKey: @"AddressBookBook"] retain];
    return self;
}

// Method for NSCopying protocol

-(id) copyWithZone: (NSZone *) zone
{
    id newBook = [[self class] allocWithZone: zone];

    [newBook initWithName: bookName];

    // The following will do a shallow copy of the address book

    [newBook setBook: book];

    return newBook;
}
@end
```

# 索引

### 符号

- == (双等号), 98
- ; (分号), 19
- _ (下划线), 33
- \0\ (空字符), 251
- \ (反斜杠), 20
- != (不等于) 运算符, 72
- #define 语句, 233-239
- #else 语句, 243-244
- #else 语句, 241-243
- #ifdef 语句, 241-243
- #ifndef 语句, 241-243
- #if 语句, 243-244
- #import 语句, 234, 240-241
- #include 语句, 234
- #undef 语句, 244
- % (取模运算符), 60-61
- & 运算符, 239
- & (地址) 运算符, 274
- * (星号), 42, 55,
- ++ (自增运算符), 282, 287
- + (加号), 55
- + (一元加运算符), 59
- += (加等于) 运算符, 63
- ++ (自增) 运算符, 287
- , (逗号), 268
- -- (自减运算符), 282
- - (减号), 35, 55
- / (斜杠), 18, 55
- : (冒号), 118, 188
- ; (分号), 236
- < (小于) 运算符, 72
- <= (小于或等于) 运算符, 72
- == (等号), 262
- === (等于) 运算符, 72
- > (大于) 运算符, 72
- >= (大于或等于) 运算符, 72
- ? (问号), 118
- @catch 块, 193
- @class 指令, 159-163
- @finally 块, 193
- @implementation 部分, 37-38
- @interface 指令, 423
- @interface 部分, 32-37
- @optional 指令, 226
- @package 指令, 200
- @private 指令, 200
- @property 指令, 128
- @protected 指令, 200
- @protocol 指令, 225
- @public 指令, 200
- @ 符号, 19
- @throw 指令, 193
- @try, 处理异常, 191-193
- { } (花括号), 256
- ~ (波浪号), 370, 383

### A

- absoluteValue 函数, 259
- 抽象类, 175
- 访问
  - 文档, 306
  - 文件, 369
  - 实例变量, 45-48
  - 局部变量, 137
  - Mac OS X 参考库, 308
  - 属性, 130
- 访问器方法。另请参阅 getter 方法；setter 方法
  - 事件循环, 412
  - 合成的, 128-130
- 操作, 449
- 添加, 462
  - 在对象中, 28
- addCard: 方法, 340
- 添加
  - 操作, 462
  - 类别, 219
  - 类, 124
  - 描述方法, 315
  - else 子句, 101
  - 扩展, 220
  - 分数, 30
  - 实例变量, 173-175
  - 标签, 460
  - 方法, 154-167, 219
- add: 方法, 133, 140, 141, 182, 220
  - 测试, 142
- AddressBook 类, 226, 340-342
  - 归档, 433
- AddressCard 类, 332-337
  - 合成方法, 337-339
- addresscard.h 接口文件, 434
- 地址
  - 地址簿, 格式化, 332-337
  - 内存指针, 291-292
- addSubView: 方法, 401
- 高级类型定义, 235
- 算法
  - 公约数, 257
  - while 语句, 82
- allKeys 方法, 358
- 分配
  - 内存, 19, 39, 423
  - 事件循环, 411-413
  - 继承, 157-158
  - 对象, 141-146, 413, 424
- allocF 类, 203
- alloc 消息, 39
- alloc 方法, 153, 204
- 替代名称, 分配数据类型, 208
- 分析
  - 字符, 104
  - 内存泄漏, 413
- AND 运算符, 213, 239
  - 复合关系测试, 98
- AppKit, 446
- Apple Computer, 1
- 应用程序
  - Fraction_Calculator 项目, 465-467
  - 层次结构, 445
  - iOS
    - SDK (软件开发工具包), 449
    - 编写, 449
  - iPhone
    - 分数计算器, 464-477
    - 模板, 452
    - 编写, 449-464
- 终端, 15-17
- 终止, 411
- Xcode, 8。另请参阅 Xcode
- 应用程序文件夹, 15
- 应用程序服务层, 446
- 应用
  - 目录, 376
  - 分数, 30-32
  - NSData 类, 374
  - 路径, 383
  - Xcode, 8-15
- 归档, 429
  - 解码方法, 433-440
  - 编码方法, 433-440
  - NSData, 440-443
  - NSKeyedArchiver, 431-433
  - 对象, 复制, 443-444
  - XML 属性列表, 429-431
- 参数
  - 命令行, 298
  - 带动态类型, 186-187
  - 函数, 255
  - 实例变量, 引用, 134
  - 方法, 36-37, 136-137
  - 多个, 130-135
  - 名称, 无参数方法, 133
  - 区域, 423
- 算术
  - 表达式, 55-63
  - 整数, 58-59
  - 运算符, 组合赋值运算符, 63
  - 运算符, 63
- 数组, 248-254, 309
  - 字符, 251
  - 复制, 421
  - 元素, 初始化, 250
  - 索引, 330
  - 方法, 412
  - 多维, 252-254
  - 对象, 328-356
    - 地址簿, 332-337
    - 引用, 419
    - 保存, 431
    - 排序, 350-355
  - 传递, 260-261
  - 指针, 280-290
  - 排序, 350-355
  - 二维, 252
- arraySum 函数, 251
- arrayWithObjects: 方法, 330
- 分配
  - 替代名称到数据类型, 208
  - 块, 262
  - 常量, 235
  - 整数值到枚举数据类型, 208
- 赋值运算符, 63-64
- 赋值语句, 417
- 星号 (*), 42, 55,
- atomically 参数, 430
- AT&T 贝尔实验室, 1
- 属性
  - 标签, 修改, 461
  - nonatomic, 337
- attributesFromAttributedPath: 方法, 371
- 自动局部变量, 256
- 自动释放池, 22, 30, 142, 411, 425
  - 示例, 409-410
  - 内存, 397-398
- NSAutoreleasePool, 306
- 数字对象, 311-314
- availableData 方法, 389

### B

- 反斜杠 (), 20
- 备份文件, 430
- 基本数据类型, 54-55
- 二进制表示法转换, 212





## C

- 绑定
  - 动态，54，179
  - id 类型，182-184
- 位字段，271-273
- 位运算符，211-218
- 块
  - printFoo，264
  - 使用，排序，352-355
- BOOL 数据类型，117
- 布尔变量，114-118
- 大括号对，253
- break 语句，87，111，113
- 缓冲区，配置，374
- 按钮，添加操作，462
- 字节，文件，392。另请参阅 文件

- Caches 目录，385
- calculateTriangularNumber 函数，256
- 计算
  - arraySum 函数，283
  - 分数，iPhone 应用程序，464-477
  - 三角形数，77
- Calculator 类，64-66，106，475-477
- Calculator.h 接口文件，475
- Calculator.m 实现文件，240
- 调用，函数，301
- 大小写，235
- 笛卡尔坐标系，157
- 分类，219-224
  - MathOps，220-221
- 集中定义，241
- CGSizeMake 函数，270
- changeCurrentDirectoryPath: 方法，438
- 字符
  - @ 符号，19
  - 分析，104
  - 数组，251
  - 指针，276
  - 斜杠 (/)，18
  - 字符串
    - 不可变，316
    - 指针指向，284-286
  - 波浪号 (~)，370，383
  - 下划线 (_)，33
  - unichar，314
- char 数据类型，52-54
- 检查
  - 编译时，184-185
  - 运行时，184-185
- 子类，147。另请参阅 类
- Circle 方法，234
- C 语言
- 类，27，187-191
  - @interface 部分，35-37
  - 抽象，175
  - 添加，124
  - AddressBook，226，340-342，433
  - AddressCard，332-339
  - alloc，203
  - Calculator，64-66，106，475-477
  - Complex，179，183
  - 复制，422
  - 声明，124
  - 定义，33，229
  - 扩展，146，154
  - Foundation 框架，309
  - Fraction，31，66，128，183，422，472-475
  - GraphicObject，226
  - 初始化，197-199
  - 实例，28。另请参阅 实例
  - 局部变量，135-140
  - 成员，释放，171
  - 方法
    - 多个参数，130-135
    - 应用语法，28
    - 不带参数名，133
  - NSArray，198，329，354
  - NSBundle，370，394-395
  - NSCountedSet，362
  - NSData，应用，374-375
  - NSDictionary 方法，359
  - NSIndexSet，363-366
  - NSMutableArray，329，355
  - NSMutableDictionary 方法，359
  - NSMutableSet 方法，363
  - NSMutableString，326，328
  - NSObject，147
  - NSProcessInfo，复制文件，385
  - NSSet 方法，363
  - NSString 方法，326-328
  - NSURL，370，374-394
  - NSValue，355-356
  - 对象，拥有，163-167
  - 分数运算，133-135
  - 概述，123
  - 多态。另请参阅 多态
  - Printer，200
  - 属性，访问，130
  - Rectangle，155，185，189
  - 根类，147-154
  - self 关键字，140-141
  - 独立文件，123-128
  - Square，155，189
    - 定义，229
    - 测试，157
  - 合成访问器方法，128-130
  - UIKit，299
  - XYPoint，159，190
    - 实现文件，160
    - 接口文件，160
    - 内存，164
- 类方法，191
- 子句，else，110
  - 添加，101
  - if 语句，103
- 清理，内存，41
- clickDigit: 方法，472
- clickEquals 方法，472
- closeFile 方法，390
- Cocoa，411
  - 框架层，445-446
  - 概述，445
- Cocoa Touch，445-447
- 代码，7。另请参阅 编程
  - 接口，查看，462
  - iOS，输入，455-458
  - 循环，69-70
  - 程序部分，38-45
- 集合，309。另请参阅 集合
- 冒号 (:)，118，188
- 颜色
  - 窗口，修改，459
  - Xcode，13
- 命令行参数，298-300
- 命令
  - gcc，16
  - Terminal，15
- 逗号运算符，297
- 逗号 (,)，268
- 注释，12
  - 减少需求，237
  - 语句，18
- 公约数
  - 算法，257
  - 查找，84
- compare: 方法，313
- compareNames: 方法，351
- 比较指针变量，282-290
- 编译器
  - 枚举标识符，206
  - 错误，166
  - 静态类型，185
- 编译时，类型检查，184-185
- 编译
  - 条件编译，241-244
  - 预处理器，233。另请参阅 预处理器
  - 程序，7-17
- Complex 类，179，183
- 复合对象，229-230
- 复合字面量，295
- 复合关系测试，98-101
- 条件编译，241-244
- 条件运算符，118-119
- 配置
  - 缓冲区，374
  - 子类，175
- conformsToProtocol: 方法，227
- 连接出口变量，462
- 控制台接口，332
- 常量
  - 赋值，235
  - 字符，52
  - 数据类型和，51-55
  - 浮点，52
  - 十六进制浮点，55
  - 公制转换，240
- 构造
  - else if，102-111
  - if-else，95-98
- contentsAtPath: 方法，371，375
- contentsEqualAtPath: 方法，371
- contentsOfDirectoryAtPath: 方法，376
- continue 语句，87-88
- 控制器
  - 定义，468-472
  - 视图，465
- 转换
  - 二进制表示法，212
  - 数据类型，209
  - 浮点，61-62
  - 十六进制表示法，212
  - 整数，61-62
  - 公制，240
  - 对象，355
  - 规则，210-211
  - 类型转换运算符，62-63
- convertToString 方法，472
- 坐标，158
- 复制
  - 深拷贝，420-422，443
  - 文件，385-389
  - getter/setter 方法，425-427
  - 对象，417，443-444
  - 浅拷贝，420-422
- copyItemAtPath: 方法，371
- copy 方法，418-424
- copyString 函数，289
- CopyWithZone: 方法，423
- Core Data 框架，445
- 引用计数，398-409
  - 实例变量，403-409
  - 字符串，401-403
- Cox, Brad J.，1
- C 编程语言
  - 数组，248-254
  - 字符，251-252
  - 初始化元素，250-251
  - 多维，252-254
  - 传递，260-261
  - 块，261
  - 命令行参数，298
  - 逗号运算符，297
  - 复合字面量，295
  - 特性，247，295
  - 函数，254
    - 参数/局部变量，255
    - 声明返回/参数类型，258-260
    - 返回结果，257
  - goto 语句，296
  - 空语句，296
  - Objective-C 连接（工作原理），300-302
  - 对象，295
  - 指针，274
    - 数组，280
    - 函数/方法，279
    - 内存地址，291
    - 操作，290
    - 结构体，277
  - sizeof 运算符，297
  - 结构体，265
    - 定义，271
    - 初始化，268
    - OOP（面向对象编程），273
    - 结构体内，269
  - 联合体，292
- createDirectoryAtPath: 方法，376
- createFileAtPath: 方法，371，375
- 花括号 ({ })，256
- 当前目录，378。另请参阅 目录
- currentDirectory 方法，382
- currentDirectoryPath 方法，376
- 自定义
  - 归档，440-443
  - 预处理器，233。另请参阅 预处理器

## D

- dataArray，418，443
- 数据封装，45-48
- 数据类型，51，197
  - 替代名称，赋值，208
  - 基本，54-55
  - BOOL，117
  - char，52-54
  - 常量，51-55
  - 转换，209
  - 枚举，205-208
  - float，52
  - id，54-55，182-187。另请参阅 指针
  - int，22，51-52
  - 存储，33
- 日期结构体，266
- dealloc 方法，336，408
  - 重写，171-172
- 调试
  - Cocoa，445
  - 条件编译，243
  - description 方法，316
  - Terminal，17
  - Xcode，13
- 十进制表示法转换，212
- 决策，制作，91
- 声明
  - 类，124
  - 函数，260
  - 不可变字符串对象，318
  - 方法，36
  - 联合体，292
- 解码方法，433-440
- 递减运算符 (--)，282
- 深拷贝，420-422，443
- defaultManager 消息，371
- 定义
  - 高级类型，235
  - 数组。另请参阅 数组
  - 类，33，146，229
  - 枚举数据类型，206
  - 外部变量，201
  - 分数，31
  - 全局变量，202
  - 方法，35
  - 多个参数，131
  - 新类型名，209
  - 指针，274
  - 预处理器标识符，242
  - 协议，225，227
  - 结构体，266
  - 联合体，293
  - 视图控制器，468-472
- 委托，449
- 代理，协议和，225-229
- deleteCharactersInRange: 方法，325
- 分母实例变量，128
- description 方法，315-316，362
- 设计
  - iPhone 界面，458-464
  - UIs（用户界面），477
- Developer 文件夹，Xcode，8
- 字典，309
  - 复制，422
  - 枚举，357-359
  - 对象，356-359，431
- dictionaryWithObjectsAndKeys: 方法，357
- 数字，int 数据类型，51
- 指令
  - @ class，159-163
  - @interface，423
  - @optional，226
  - @package，200
  - @private，200
  - @property，128
  - @protected，200
  - @protocol，225
  - @public，200
  - 用于控制实例，200-201
- 目录
  - 应用，376
  - Caches，385
  - 枚举，378
  - 文件，369。另请参阅 文件
  - iOS，385
  - 管理，370
  - 方法，376
- 除法
  - 分数，30
  - 整数，268
- 除法，if-else 构造，95-98
- 除以零问题，110
- 文档
  - Foundation 框架，305-308
  - Xcode，306
- do 语句，85-87
- 点 (.) 运算符，266
- 属性，访问，130
- 双等号 (==)，98
- 双引号，127，240，314
- drain 消息，398
- Drawing3D 协议，227
- Drawing 协议，226
- draw 方法，184
- 功能重复，446
- 动态绑定，54，179
- id 数据类型，182-184
- 动态类型，179





- 参数, 186-187
- 方法, 187
- 带返回类型, 186-187

## E

- 编辑文件, 12
- Xcode, 306
- 编辑窗口, 10
- 元素
  - 数组, 250. 另请参见 数组
  - 复制, 421
  - 初始化, 250
  - 引用, 284
  - 结构, 265. 另请参见 结构
- else 子句, 110
  - 添加, 101
  - if 语句, 添加, 103
- else if 构造, 102-111
- 启用垃圾回收, 414
- 封装, 数据, 45-48
- encodeObject: 方法, 435
- encodeWithCoder: 方法, 433
- 编码
  - 方法, 433-440
  - 对象, 441
- 输入代码, iOS, 455-458
- 枚举
  - 数据类型, 205-208
  - 字典, 357-359
  - 目录, 378
  - 快速, 330, 342-344
- enumeratorAPIPath: 方法, 376
- enum 标志, 205
- environment 方法, 386
- 相等性测试, 236
- 等号 (=), 262
- 等于 (==) 运算符, 72
- 错误
  - 编译器, 166
  - Xcode, 13
- 欧几里得, 82
- 求值
  - 表达式, 210
  - 多个操作, 57
- 偶数, if-else 构造, 95-98
- 事件循环, 分配内存, 411-413
- 异常, 处理, 191-193
- 独占或运算符, 214
- 执行
  - break 语句, 87
  - continue 语句, 88
  - do 语句, 85
  - 循环, 布尔变量, 115
  - 方法, 182
  - 程序, 终止, 192
- for 语句, 73
- 表达式, 51
  - 算术, 55-63
  - 复合关系, 99
  - 条件运算符, 118
  - 求值, 210
  - 消息, 40
- 扩展类定义, 146
- 扩展类, 154
- 实例变量, 添加, 173-175
- 可扩展标记语言。另请参见 XML (可扩展标记语言)
- 扩展
  - 添加, 220
  - 文件名, 12
- 外部变量, 201-202

## F

- FALSE, 233
- 快速枚举, 330, 342-344
- 特性, C 编程语言, 247, 295
- 斐波那契数, 249
- 字段, 位, 271-273
- fileExistsAtPath: 方法, 371
- fileHandleForReadingAtPath: 方法, 371
- fileHandleForUpdatingAtPath: 方法, 389
- fileHandleForWritingAtPath: 方法, 389
- 文件名扩展名, 12
- 文件, 369
  - addressbook.h 接口, 434
  - 备份, 430
  - 复制, 385-389
  - 编辑, 12
  - 格式化, 124
  - Foundation.h, 18, 309
  - 术语表, 430
  - 实现, 123, 180
    - AddressBook.m, 340
    - AddressCard.m, 333, 337
    - Calculator.m, 240
    - Fraction_CalculatorAppDelegate.m, 467
    - Fraction_CalculatorViewController.m, 469
    - Fraction.m, 126, 131, 138, 473
    - iPhone_AppDelegate.m, 457
    - Rectangle.m, 154, 161
    - Square.m, 156
    - XYPoint 类, 160
  - 接口, 123, 179
    - AddressBook.h, 340, 347
    - AddressCard.h, 333
    - Calculator.h, 475
    - 扩展, 146
    - Fraction_CalculatorAppDelegate.h, 467
    - Fraction_CalculatorViewController.h, 468
    - Fraction.h, 124, 131, 138, 473
    - Rectangle.h, 161
    - Square.h, 156
    - XYPoint 类, 160
  - 管理, 370
  - NSFileHandle, 389
  - NSPathUtilities.h, 380
  - 对象, 保存, 431
  - 打开, 369
  - 定位, 392
  - 分离, 类, 123-128
  - 临时存储区, 374
  - 故障排除, 373
  - Xcode, 306
  - XML, 430
- 标志, 115
  - enum, 205
  - 测试, 116
- float 数据类型, 52
- 浮点
  - 转换, 61-62
  - 数字, 175
- 文件夹
  - 应用程序, 15
  - 开发者, Xcode, 8
  - 命名, 8
- for 循环, 73, 145
  - 数组, 330
  - 自动释放池, 398
  - 列表方法, 342
  - 嵌套, 78-80
  - 变体, 80-81
- for 语句, 70-81
  - 执行, 73
  - 键盘输入, 76-78
  - 嵌套 for 循环, 78-80
  - 程序, 73
- 格式化
  - @implementation 部分, 37
  - 地址簿, 332-337
  - 归档, 自定义, 440-443
  - 注释, 18
  - 文件, 124
  - iPhone 接口, 458-464
  - dataArray 的可变副本, 419
  - 路径名, 382
  - for 语句, 71
  - 子类, 175
  - UI (用户界面), 477
- forwardInvocation: 方法, 189
- Foundation 框架, 305
  - 抽象类, 175
  - 自动释放池, 397-398
  - copy 方法, 418-420
  - 文档, 305-308
  - 文件, 访问, 18, 369
  - 内存, 397. 另请参见 内存
  - mutableCopy 方法, 418-420
  - NSCountedSet 类, 362
  - 对象, 309
  - 指针, 291
  - 协议, 225
  - 终端窗口, 16
- Foundation.h 文件, 18, 309
- Fraction_CalculatorAppDelegate.h 接口文件, 467
- Fraction_CalculatorAppDelegate.m 实现文件, 467
- Fraction_Calculator 项目, 465-467
- Fraction_CalculatorViewController.h 接口文件, 468
- Fraction_CalculatorViewController.m 实现文件, 469
- Fraction 类, 31, 66, 128, 183, 422, 472-475
- Fraction.h 接口文件, 124, 131, 138, 473
- Fraction.m 实现文件, 126, 131, 138, 473
- 分数, 30-32
  - 计算器, 464-477
  - 乘法, 465
  - 操作, 133-135
  - reduce 方法, 135
- FractionTest.m 文件, 123, 127, 132, 134, 139, 144
- 框架
  - Cocoa, 层, 445-446
  - Cocoa Touch, 447
  - Core Data, 445
  - Foundation, 224-225
- FSF (自由软件基金会), 1
- 功能, 重复, 446
- 函数
  - absoluteValue, 259
  - 参数, 255
  - 数组, 传递, 260-261
  - arraySum, 251
  - calculateTriangularNumber, 256
  - 调用, 301
  - CGSizeMake, 270
  - copyString, 289
  - 声明, 260
  - Foundation 框架, 309
  - gcd, 302
  - 调用, 261
  - 方法, 301
  - 多维数组, 252
  - NSFullUserName, 384
  - NSHomeDirectory, 384
  - NSHomeDirectoryForUser, 384
  - NSLog, 314-315
  - NSSearchPathForDirectoriesInDomains, 384
  - NSTemporaryDirectory, 382
  - NSUserName, 384
  - numberOfDays, 395
  - 路径, 384
  - 结果, 返回, 257
  - 返回, 258
  - 符号, 实现, 103
  - squareRoot, 260

## G

- 垃圾回收, 41, 413-414
- gcc 命令, 16
- gcd 函数, 302
- 生成
  - 对象, 188
  - 质数, 114
  - 选择器, 188
- Getter 方法, 48, 203
  - 对象, 复制, 425-427
- globallyUniqueString 方法, 386
- 全局变量, 定义, 202
- 术语表文件, 430
- gMoveNumber, 201
- GNU 通用公共许可证, 1
- goto 语句, 296
- 图形用户界面。另请参见 GUIs
- GraphicObject 类, 226
- 大于 (>) 运算符, 72
- 大于或等于 (>=) 运算符, 72
- 分组元素, 结构, 265
  - 另请参见 结构
- GUI (图形用户界面), 3, 445

## H

- 处理异常, 191-193
  - 硬编码路径名, 370
- 头文件
  - Foundation 框架, 309
  - NSObjcRuntime.h, 244
- 十六进制浮点常量, 55
- 十六进制表示法转换, 212
- 层次结构
  - 应用程序, 445
  - 继承, 191
- 主目录, 370. 另请参见 目录
- hostName 方法, 386

## I-J

- id 数据类型, 54-55, 182-187
  - 另请参见 指针
- 标识符
  - 枚举, 206
  - 预处理器, 定义, 242
- if-else 构造, 95-98
- if 语句, 91-111
  - 复合关系测试, 98-101
  - else if 构造, 102-111
  - if-else 构造, 95-98
  - 嵌套, 101-102
- 不可变字符串, 316
- 不可变对象, 316-322
- 不可变存储区, 374
- 实现
  - 类别, 223
  - 文件, 123, 180
    - AddressBook.m, 340
    - AddressCard.m, 333, 337
    - Calculator.m, 240
    - Fraction_CalculatorAppDelegate.m, 467
    - Fraction_CalculatorViewController.m, 469
    - Fraction.m, 126, 138, 473
    - iPhone_AppDelegate.m, 457
    - Rectangle.m, 154, 161
    - Square.m, 156
    - XYPoint 类, 160
- NSCopying 协议, 422
- 协议, 225
- 符号函数, 103
- 导入 Foundation 头文件, 309
- 包含或运算符, 214
- 自增 (++) 运算符, 282, 287
- 索引
  - 数组, 330
  - 字符串, 325
- IndexesOfObjectsPassingTest: 方法, 365
- 间接 (*) 运算符, 274. 另请参见 指针
- inDirectory: 参数, 395
- 非正式协议, 228-229
- 继承, 149, 417
  - 抽象类, 175
  - 层次结构, 191
  - 实例变量, 添加, 173-175
  - 内存, 分配, 157-158
  - 方法
    - 添加, 154-167
    - 重写, 167-172
    - 概述, 149-154
- 初始化
  - 数组元素, 250
  - 类, 197-199
  - 注释, 18
  - 不可变字符串对象, 318
  - 方法, 198
  - 结构, 268
  - 二维数组, 252
  - 两步分配方法, 48
- Initialize 方法, 205
- init 方法, 39, 153
- initVar 方法, 150
- initWithCoder: 方法, 433
- initWith: 方法, 198
- 输入, for 语句, 76-78
- 插入。另请参见 添加
  - 注释语句, 18
  - 循环, 78
- 实例
  - @interface 部分, 35-37
  - 控制指令, 200-201
  - 方法和, 28-30
  - 对象, 197
  - 变量
    - @interface 部分, 35
    - 访问, 45-48
    - 添加, 173-175
    - 引用计数, 403-409
    - 继承, 151
    - 存储, 300
    - 唯一, 44
- int 数据类型, 22, 51-52
- 整数, 51. 另请参见 int 数据类型
- 抽象类, 175
- 算术, 58-59
- 转换, 61-62
- 除法, 268
- 欧几里得, 82
- NSUInteger, 365
- 指针, 278. 另请参见 指针
- 变量, 22





- Interface Builder, 449
- MainWindow.xib, 458
- 接口
  - addresscard.h 接口文件, 434
  - 类别, 223
  - 控制台接口, 332
  - 设计, 477
  - 文件, 123, 179
    - AddressBook.h, 340, 347
    - AddressCard.h, 333
    - Calculator.h, 475
    - 扩展, 146
    - Fraction_CalculatorAppDelegate.h, 467
    - Fraction_CalculatorViewController.h, 468
    - Fraction.h, 124, 131, 138, 473
    - Rectangle.h, 161
    - Square.h, 156
    - XYPoint 类, 160
  - GUIs (图形用户界面), 3, 445
  - iPhones, 设计, 458-464
    - 源代码, 查看, 462
  - intersect: 方法, 362
  - INTOBJ 宏, 362
  - intWithName: 方法, 341
  - 调用函数
  - iOS, 411
  - 应用程序, 编写, 449
  - 代码, 输入, 455-458
  - 目录, 385
  - Fraction_Calculator 项目, 465-467
  - 接口, 格式化, 458-464
  - iPhone 应用程序
    - 分数计算器, 464-477
    - 编写, 449-464
  - SDK (软件开发工具包), 449
- iPads, Cocoa Touch, 446
- iPhone_AppDelegate.m 实现文件, 457
- iPhones, 2
  - 应用程序
    - 模板, 452
    - 编写, 449-464
  - Cocoa Touch, 446
  - 分数计算器, 464-477
  - 接口, 设计, 458-464
- iPods, 2
  - Cocoa Touch, 446
- isEqualToNumber: 方法, 313
- isEqualToString: 方法, 318
- islower 例程, 106
- isPrime 变量, 115
- isReadableFileAtPath: 方法, 371
- isupper 例程, 106
- isWritableFileAtPath: 方法, 371

## K

- 键盘输入, for 语句, 76-78
- 带键归档, 431. 另请参阅 归档
- 键控操作, 465
- 键-对象对, 356
- 键, 字典, 357. 另请参阅 字典
- 关键字
  - 重写, 171-172
  - self, 140-141
  - static, 137-140
  - struct, 293

## L

- 标签
  - 添加, 460
  - 修改, 461
- lastPathComponent 方法, 282
- 图层, Cocoa, 445-446
- 内存泄漏, 413
- 闰年, 237
- 左移运算符, 216-217
- length 方法, 318
- 小于 (<) 运算符, 72
- 小于或等于 (<=) 运算符, 72
- 字母, 小写, 239
- 库
  - 引用, 访问 MAC OS X, 308
  - 标准库, 291
- 列表
  - 方法, 342
  - 协议, 225. 另请参阅 协议
  - XML 属性列表, 429-431
- 复合字面量, 295
- 局部静态变量, 137
- 局部变量, 135-140
  - 自动, 256
  - 函数, 255
- 位置, 文件夹, 8
- 逻辑非运算符, 117
- 长修饰符, 53-54
- lookupAll: 方法, 365
- 查找函数, 291
- lookup: 方法, 344-346
- 循环
  - for, 73, 145
  - 数组, 330
  - 自动释放池, 398
  - 列表方法, 342
  - 嵌套, 78-80
  - 变体, 80-81
  - 布尔变量, 115
  - break 语句, 87
  - continue 语句, 87-88
  - 字典, 枚举, 358
  - do 语句, 85-87
  - 事件, 分配内存, 411-413
  - 插入, 78
  - 程序, 69-70
  - while, 326
  - while 语句, 81-85
- 小写字母, 17, 239

## M

- MAC OS X
  - Cocoa Touch, 446-447
  - 参考库, 访问, 308
  - 支持, 445
- 宏, 238
- INTOBJ, 362
- MAX, 239
- SQUARE, 238
- mainBundle 方法, 396
- main 函数, 254
- main.m 程序, 10, 180
- main 例程, 19
- 主测试程序, FractionTest.m, 127, 132-134, 139
- MainWindow.xib, 458
- 决策, 91
- 管理
  - 文件, 370-380
  - 内存, 397. 另请参阅 内存
  - NSFileManager, 369-380
  - 内存规则, 410-411
- MathOps 类别, 220
  - 程序, 221
- 矩阵, 252
- MAX 宏, 239
- 成员
  - 释放, 171
  - 联合体, 294. 另请参阅 联合体
- 成员资格, 191
- 内存
  - add: 方法, 142
  - 地址, 指针, 291
  - 分配, 19, 39, 423
  - 事件循环, 411-413
  - 继承, 157-158
  - 自动释放池, 311, 397-398. 另请参阅 自动释放池
  - 缓冲区, 读取文件, 369
  - 清理, 41
  - dataArray, 418
  - 垃圾回收, 413-414. 另请参阅 垃圾回收
  - 泄漏, 413
  - 管理, 397
  - 引用, 计数, 398-409
  - 规则, 410-411
  - XYPoint 类, 164
- 菜单, 新文件 (Xcode), 124
- 消息
  - alloc, 39
  - 编译器错误, 166
  - defaultManager, 371
  - drain, 398
  - 表达式, 40
  - release, 398, 410
  - retainCount, 399
  - skipDescendents, 378
  - uppercaseString, 发送, 319
- 方法, 27
  - @implementation 部分, 37-38
  - @interface 部分, 35-37
  - 访问器
    - 事件循环, 412
    - 合成, 128-130
  - add:, 133, 140-142, 182, 220
  - addCard:, 340
  - 添加, 219
  - AddressCard 类, 合成, 337-339
  - addSubView:, 401
  - allKeys, 358
  - alloc, 153, 204
  - 参数, 36-37, 136-137
  - 数组, 412
  - arrayWithObjects:, 330
  - attributesOfItemAtPath:, 371
  - 自动释放池, 311
  - availableData, 389
  - changeCurrentDirectoryPath:, 438
  - Circle, 234
  - 类, 191
    - 多个参数, 130-135
    - 无参数名, 133
  - clickDigit:, 472
  - clickEquals:, 472
  - closeFile:, 390
  - compare:, 313
  - compareNames:, 351
  - conformsToProtocol:, 227
  - contentsAtPath:, 371
  - contentsEqualAtPath:, 371
  - contentsOfDirectoryAtPath:, 376
  - convertToString:, 472
  - copy:, 418-424
  - copyItemAtPath:, 371
  - copyWithZone:, 423
  - createDirectoryAtPath:, 376
  - createFileAtPath:, 371
  - currentDirectory:, 382
  - currentDirectoryPath:, 376
  - dealloc, 171-172, 336, 408
  - 声明, 36
  - 解码, 433-440
  - 定义, 35
  - deleteCharactersInRange:, 325
  - description, 315-316, 362
  - dictionaryWithObjectsAndKeys:, 357
  - 目录, 376
  - draw, 184
  - 动态类型, 187
  - encodeObject:, 435
  - encodeWithCoder:, 433
  - 编码, 433-440
  - enumeratorAtPath:, 376
  - 环境, 386
  - 执行, 182
  - fileExistsAtPath:, 371
  - fileHandleForReadingAtPath:, 371
  - fileHandleForUpdatingAtPath:, 389
  - fileHandleForWritingAtPath:, 389
  - forwardInvocation:, 189
  - Foundation 框架, 309
  - 函数, 301
  - getter, 48, 203
  - globallyUniqueString, 386
  - hostName, 386
  - indexesOfObjectsPassingTest:, 365
  - 继承, 151, 154-167
  - init, 39, 153
  - initialize, 205
  - initVar, 150
  - initWith:, 198
  - initWithCoder:, 433
  - 实例和, 28-30
  - intersect:, 362
  - intWithName:, 341
  - isEqualToNumber:, 313
  - isEqualToString:, 318
  - isReadableFileAtPath:, 371
  - isWritableFileAtPath: 方法, 371
  - lastPathComponent, 382
  - length, 318
  - list, 342
  - lookup:, 344-346
  - lookupAll:, 365
  - mainBundle, 386
  - moveToItemAtPath:, 371
  - multiply, 66
  - mutablecopy, 418-420
  - name, 182
  - names, 182
  - newObject, 54
  - NSArray 类, 354
  - NSDictionary 类, 359
  - NSFileHandle, 389
  - NSFileManager, 370
  - NSIndexSet 类, 366
  - NSMutableArray 类, 355
  - NSMutableDictionary 类, 359
  - NSMutableSet 类, 363
  - NSMutableString 类, 328
  - NSProcessInfo 类, 386
  - NSSet 类, 363
  - NSString 类, 326-328
  - numberWithInt:, 313
  - numberWithInteger:, 313
  - objectAtIndex:, 330
  - 对象
    - 分配, 141-146, 413
    - 返回, 141-146
  - offsetInFile:, 389
  - operatingSystem, 386
  - operatingSystemName, 386
  - operatingSystemVersionString, 386
  - 概述, 测试, 227
  - 重写, 167-172, 224
  - pathComponents, 382-383
  - pathExtension, 382-383
  - pathForResource:, 395
  - 路径, 384-385
  - pathWithComponents, 383
  - performSelector:, 188
  - 指针, 279-280
  - print, 35, 182, 335
  - printVar, 170
  - processDigit:, 472
  - processIdentifier, 386
  - processInfo, 386
  - processName, 386
  - rangeOfString:, 325
  - readDataOfLength:, 389-391
  - readDataToEndOfFile:, 389-391
  - reduce, 135, 140
  - release, 171
  - removeCard:, 346-349
  - removeItemAtPath:, 374-376
  - removeObjectAtIndex:, 401
  - respondsToSelector:, 189
  - retain, 408
  - 返回值, 36, 311
  - saveFilePath, 384
  - seekToEndOfFile:, 389
  - seekToFileOffset:, 389
  - 选择, 153-154, 169-171
  - set:, 133
  - setAttributesOfItemAtPath:, 371
  - setDenominator, 41
  - setEmail:, 334
  - setName:, 334, 425
  - setNumerator:, 40
  - setOrigin:, 164, 171
  - setReal:andImaginary:, 184
  - setSide:, 156
  - setStr:, 405, 408
  - setter, 48, 203
  - setToOver:, 188
  - setWidth:, 156
  - setWithObjects:, 362
  - sortUsingFunction:, 350
  - sortUsingSelector:, 350
  - stringByDeletingLastPathComponent, 383
  - stringByDeletingPathExtension, 383
  - stringByExpandingTildeInPath, 383
  - stringByResolvingSymlinksInPath, 383
  - stringByStandardizingPath, 383
  - stringsByAppendingPathComponent, 383
  - stringsByAppendingPathExtension:, 383
  - stringWithString:, 324
  - substringFromIndex:, 321
  - substringWithRange:, 321
  - 语法, 应用于类, 28
  - 测试, 204, 423
  - truncateFileAtOffset:, 390
  - union:, 362
  - unwrapper, 355
  - wrapper, 355
  - writeData:, 388
  - writeToFile:, 430
- 公制换算, 240
- 减号 (-), 35, 55
- 修改
  - 标签, 461
  - 求值顺序, 57
  - 窗口颜色, 459





模块化, 219
取模运算符 (%), 60-61
moveItemAtPath: 方法, 371
多维数组, 252-254
多个参数, 130-135
多个运算, 求值, 57
分数相乘, 30, 465
multiply 方法, 66
mutableCopy 方法, 418-420
可变对象, 316-322
可变字符串, 322-326

## N

name 方法, 387

名称
- 备用名称, 分配给数据类型, 208
- 参数, 无参数方法, 133
- 文件夹, 8
- 方法, 182
- 文件路径名, 370
- 选择, 33-35

嵌套 for 循环, 78-80
嵌套 if 语句, 101-102
Xcode 中的 "New File" 菜单, 124
newObject 方法, 54
"New Project" 窗口, 466
nil 对象, 336, 356
nonatomic 属性, 337
非零, 116

符号
- 多维数组, 252
- 西格玛符号, 144

不等于 (!=) 运算符, 72

NSArray 类, 198, 329
- 方法, 354

NSAutoreleasePool 类, 306
NSBundle 类, 370, 394-395

NSCopying 协议, 225
- 实现, 422-423

NSCountedSet 类, 362

NSData 类
- 应用, 374
- 归档, 440-443

NSDictionary 类方法, 359
NSException 对象, 193
NSFileHandle 类, 369, 389-391
NSFileManager 类, 369-380
NSFullUserName 函数, 384
NSHomeDirectoryForUser 函数, 382-384
NSHomeDirectory 函数, 382-384
NSIndexSet 类, 363-366
NSKeyedArchiver, 431-433
NSLog 函数, 314-315

NSLog 语句, 19, 22, 47, 59, 267
- for 语句, 74
- while 语句, 84

NSMutableArray 类, 329
- 方法, 355

NSMutableCopying 协议, 418
NSMutableDictionary 类方法, 359
NSMutableSet 类方法, 363

NSMutableString 类, 326
- 方法, 328

NSNumber 对象, 311
- 创建/检索方法, 312

NSObjRuntime.h 头文件, 244
NSObject 类, 149
NSPathUtilities.h 文件, 380, 383
NSProcessInfo 类, 复制文件, 385, 388
NSRange 结构, 322
NSSearchPathForDirectoriesInDomains 函数, 384
NSSet 类方法, 363
NSString 对象, 314

NSString 类方法, 326-328
NSTemporaryDirectory 函数, 382-384
NSURL 类, 370, 399
NSUserName 函数, 384
NSValue 类, 355-356
空字符 ('\0'), 248
空语句, 296
numberOfDays 函数, 269

数字, 309
- 自动释放池, 311-314
- 斐波那契数, 249
- 浮点数, 175
- if-else 结构, 95-98
- 索引, 330
- 对象, 309-314
- 质数, 114
- 三角形排列, 255
- 另见 三角形排列

numberWithInteger: 方法, 313
numberWithInt: 方法, 313
分子实例变量, 128

C 编程语言, 295
字典, 356-359
编码, 441
Foundation 框架, 309
生成, 188
getter/setter 方法, 425-427
实例, 197

方法
- 分配, 141-146
- 返回, 141-146

nil, 336, 356
NSException, 193
NSNumber, 311-312
NSString, 314
数字, 309-314
概述, 27-28
释放, 410
圆角矩形按钮, 461
保存, 431
集合, 360-366
存储, id 数据类型, 54-55

字符串, 314-328
- description 方法, 315-316
- 可变, 322-326
- 可变/不可变对象, 316-322
- NSLog 函数, 314-315
- 返回, 326-328
- 结构转换, 355
- 变量, 301-302
- 查看, 439

## O

objectAtIndex: 方法, 330
面向对象编程。另见 OOP (面向对象编程)

对象, 27
- 对象中的操作, 28
- 分配, 413, 424
- 数组, 328-356
    - 通讯录, 332-337
    - 引用, 419
    - 排序, 350-355
- 自动释放池, 311-314, 398
    - 另见 自动释放池
- 复合对象, 229-230
- 复制, 417, 443-444

奇数, if-else 结构, 95-98
offsetInFile 方法, 389
旧式属性列表, 429
取反运算符, 215-216
OOP (面向对象编程), 273
OpenGL, 446
打开文件, 369

操作数, 118
operatingSystem 方法, 386
operatingSystemName 方法, 386
operatingSystemVersionString 方法, 386

运算
- 分数上的运算, 133-135
- 按键, 465
- 指针上的运算, 690-691

运算符
- AND, 98, 213, 239
- ->, 240
- &, 239
- 地址 (&), 274
- 赋值, 63-64
- 位运算, 211-218
- 逗号, 297
- 条件运算, 118-119
- 自减 (--), 282
- 点, 130, 266
- 等于 (==), 72
- 大于 (>), 72
- 大于或等于 (>=), 72
- 自增 (++), 290
- 间接 (*), 276
- 左移, 216-217
- 小于 (<), 72
- 小于或等于 (<=), 72
- 逻辑非, 117
- 取模 (%), 60-61
- 不等于 (!=), 72
- 取反, 215-216
- OR
    - 复合关系测试, 98
    - 异或, 214
    - 或, 214
- 加等于 (+=), 63
- 优先级, 55-58
- 关系运算, 72
- 右移, 217-218
- sizeof, 297-298
- 三元运算, 118
- 类型转换, 62-63, 208, 210
- 一元加 (+), 59

选项, 选择项目, 453

顺序
- 转换顺序, 198
- 求值顺序, 修改, 57

OR 运算符
- 复合关系测试, 98
- 异或, 214
- 或, 214

出口, 449
- 变量, 连接, 462

outline 方法, 测试, 227

重写
- dealloc 方法, 171-172
- 方法, 167-172, 224

拥有对象的类, 163-167

## P

pageCount 变量, 138
键-对象对, 356

参数
- 原子性, 430
- inDirectory:, 380
- 传递
    - 数组, 261, 284
    - 块, 262
    - 指针, 291
    - 矩形原点到方法, 164

pathComponents 方法, 382-383
pathExtension 方法, 382-383
pathForResource: 方法, 395

路径名
- 文件, 370
- 格式化, 382

路径
- 应用, 385
- 函数, 385
- 方法, 384-385
- NSPathUtilities.h, 380
- PATH 变量, 17
- pathWithComponents 方法, 383

performSelector: 方法, 188
PI, 235
加等于 (+=) 运算符, 63
加号 (+), 55

指针, 273
- 数组, 281, 289
- 字符, 280
- 常量字符串, 287
- 函数, 289-290
- 内存地址, 291-292
- 方法, 279-280
- 上的运算, 290-291
- 传递, 290
- 结构, 279

多态, 54, 179-182

池, 自动释放, 22, 30, 142, 411
- 示例, 409-410
- 内存, 397-398
- NSAutoreleasePool, 306

定位
- #define 语句, 234
- 文件, 392

优先级, 运算符, 55-58

预处理器, 233
- #define 语句, 233-239
- #elif 语句, 243-244
- #if 语句, 243-244
- #import 语句, 240-241
- #undef 语句, 244
- 条件编译, 241-244
- 标识符, 定义, 242

质数, 114
Printer 类, 200
printFoo 块, 264
print 方法, 35, 182, 335
printVar 方法, 170
processDigit: 方法, 472
processIdentifier 方法, 386
processInfo 方法, 386
processName 方法, 386

编程, 7
- 指针, 字符, 276
- Xcode, 应用, 8-15

程序。另见 操作
- #import 语句, 240
- @implementation 部分, 37
- add: 方法, 142
- 通讯录, 437
- addresscard.h 接口文件, 434
- 地址 (&) 运算符, 277
- 归档, 自定义, 430
- 参数, 255
- 数组对象, 329
- 位运算符, 215
- 块
    - 访问变量, 264
    - 定义, 263
    - 执行, 262
    - 修改值, 264
- 布尔变量, 114-117
- Calculator 类, 64-66
- 字符数组, 251
- char 数据类型, 52-53
- 类, 189
    - 定义, 404
    - 拥有对象, 163
- 公约数算法, 258
- 编译, 7-17
- 复合关系测试, 99-100
- 转换, 61
- 复制, 420
- copyString 函数, 289
- dataArray, 418
- 日期结构, 268
- 字典, 356-357
- 目录, 376, 378
- do 语句, 86-87
- 虚拟类, 定义, 409
- 动态绑定, 182
- else if 结构, 103-108
- 编码/解码, 436
- 枚举数据类型, 207
- 异常处理, 191-192
- 快速枚举, 330
- 斐波那契数, 249
- 文件, 372, 375
- for 语句, 70, 73
- Fraction 类, 31
- 分数, 30
- FractionTest.m, 123, 144
- if-else 结构, 96-98
- if 语句, 92-94
- 不可变字符串, 316
- 实现文件, 126, 131, 138, 180
- 初始化方法, 199
- 实例变量, 46-47
    - 添加, 173
    - 释放值, 407
- 整数运算, 58
- 接口文件, Fraction.h, 124, 131, 138
- iPhone_1AppDelegate.m
    - 实现文件, 457
- iPhone 应用程序, 456
- 循环, 69-70
- main 函数, 255
- main.m, 10, 180
- 主测试程序, FractionTest.m, 127, 132, 134, 139
- MathOps 类别, 221
- 方法
    - 添加, 149
    - 重写, 167
    - 测试, 423
- 取模运算符 (%), 60
- 可变字符串, 322
- 嵌套 for 循环, 78
- NSFileHandle, 391-392
- NSKeyedArchiver, 432
- NSLog 语句, 22
- NSProcessInfo 类, 395
- NSString 对象, 314
- NSURL 类, 392-394
- 数字对象, 309
- 对象
    - 复制, 443-444
    - 查看, 439
- 运算符优先级, 56
- 概述, 17-21
- 路径, 280
- 指针
    - arraySum 函数, 283
    - 索引, 284
    - 返回, 280
    - 结构, 279
- 多态, 179





- 程序部分, 43-44
- 可读性, 34
- Rectangle.h 接口文件, 161
- Rectangle.m 添加的方法, 160
- Rectangle.m 实现文件, 161
- 引用, 399-401
- 数据恢复, 442
- 根类, 149
- 部分, 38-45
- 集合, 360
- setSrc: 方法, 405
- 语句, 22
- 静态变量, 204
- 字符串, 320
- 结构, 279, 287
- switch 语句, 112-113
- 终端, 15-17
- 终止, 20, 192
- 测试, 109
- 三角形排列, 69, 77
- 变量的值, 显示, 21
- while 语句, 81-84
- XML 属性列表, 429-431
- XYPoint.h 接口文件, 160
- XYPoint.m 实现文件, 160
- 项目
  - 类, 添加, 124
  - Fraction_Calculator, 465-467
  - 选项, 选择, 453
  - 启动, 8
- 属性
  - 访问, 130
  - UILabel, 455
- 协议, 219
  - 定义, 227
  - 与委托, 225-229
  - 绘图, 226
  - 绘图3D, 227
  - 非正式, 228-229
  - NSCopying, 225, 422-423

## Q
- 限定符, 53-54
- Quartz, 446
- 问号 (?), 118
- 快速帮助面板, 307
- QuickTime, 446

## R
- rangeOfString: 方法, 325
- 可读性, 34
- readDataOfLength: 方法, 389-391
- readDataToEndOfFile: 方法, 389-391
- 读取 XML 属性列表, 431
- Rectangle 类, 155, 189
- Rectangle.h 接口文件, 161
- Rectangle.m 实现文件, 161
- 窗口中的矩形, 157
- Rectangle 变量, 185
- 递归, 目录, 378
- reduce 方法, 135, 140
- 引用
  - 数组对象, 419
  - 计数, 398-409
  - 元素, 284
  - 实例变量, 403-409
  - 库, 访问 Mac OS X, 308
  - 字符串, 计数, 401-403
  - 跟踪, 399
- 关系运算符, 72
- 释放消息, 398, 410
- release 方法, 171
- 释放
  - 成员, 171
  - 对象, 398, 410. 另见 自动释放池
- removeCard: 方法, 346-349
- removeItemAtPath: 方法, 374-376
- removeObjectAtIndex: 方法, 401
- 重复, 70
- 保留字, Xcode, 13
- respondsToSelector: 方法, 189
- 结果, 返回函数, 257-258
- retainCount 消息, 399
- retain 方法, 408
- 返回
  - 从方法返回对象, 141-146
  - 从函数返回结果, 257-258
- return 语句, 48
- 动态类型的返回类型, 186-187
- 返回值, 36-37
- 右移运算符, 217-218
- 根类, 147-154
- 圆角矩形按钮对象, 461
- 例程
  - islower, 106
  - isupper, 106
  - main, 19
  - NSLog 语句, 23
  - 程序部分, 38
- 规则
  - 转换, 210-211
  - 外部变量, 201
  - 内存管理, 410-411
  - 多个操作, 求值, 57
  - 名称, 创建, 33
  - 运行程序, 7-17
- 运行时
  - 检查, 184-185
  - 动态类型, 187
  - 垃圾回收, 413
  - 系统, 41

## S
- saveFilePath: 方法, 384
- 保存
  - 文件夹, 8
  - 对象, 431
- scanf 调用, 108
- 作用域
  - 块, 261
  - 枚举标识符, 208
  - 函数, 260
  - 变量, 200-205
  - 控制实例的指令, 200-201
  - 外部变量, 201-202
  - 静态变量, 203-205
- SDK (软件开发工具包), 2
  - iOS, 449
- 部分
  - @implementation, 37-38
  - @interface, 32-37
  - 接口, 224
  - 程序, 38-45
- seekToEndOfFile 方法, 389
- seekToFileOffset: 方法, 389
- 选择
  - 应用程序类型, 8
  - 方法, 153-154, 169-171
  - 名称, 33-35
  - 项目选项, 453
  - 选择器, 生成, 188
- self 关键字, 140-141
- 分号 (;), 19, 236
- 发送
  - 释放消息, 410
  - uppercaseString 消息, 319
- 单独文件, 类, 123-128
- 序列
  - int 数据类型, 51-50
  - 联合体, 294. 另见 联合体
- setAttributesOfItemsAtPath: 方法, 371
- setDenominator: 方法, 41
- setEmail: 方法, 334
- set: 方法, 133
- setName: 方法, 334, 425
- setNumerator: 方法, 40
- setOrigin: 方法, 164, 171
- setReal:andImaginary: 方法, 184
- 集合, 309
  - 复制, 422
  - 对象, 360-366
- setSide: 方法, 156
- setStr: 方法, 405, 408
- setter 方法, 48, 203
  - 对象, 复制, 425-427
  - 结构, 266
- setTo:over: 方法, 188
- setWidth: 方法, 156
- setWithObjects: 方法, 362
- 浅拷贝, 420-422
- shell, UNIX, 17
- 短限定符, 53-54
- 西格玛符号, 144
- 有符号限定符, 53-54
- 符号扩展, 211
- 符号函数, 实现, 103
- 模拟器, iPhone, 450, 455
- 单个字符, char 数据类型, 52-53
- sizeof 运算符, 297-298
- 大小调整, 修改标签, 461
- skipDescendants 消息, 379
- 斜杠 (/), 18, 55
- 软件开发工具包. 另见 SDK
- 排序
  - 数组, 350-355
  - 使用块, 352-355
- sortUsingFunction: 方法, 350
- sortUsingSelector: 方法, 350
- 源代码, 查看接口, 462
- 说明符, 类, 205
- Square 类, 155, 189
  - 定义, 229
  - 测试, 157
- Square.h 接口文件, 156
- SQUARE 宏, 238
- squareRoot 函数, 261
- 标准库, 291
- 启动
  - 项目, 8
  - 终端, 15
- 语句. 另见 构造
  - for, 70-81
    - 执行, 73
    - 键盘输入, 76-78
    - 嵌套 for 循环, 78-80
    - 程序, 73
  - #define, 233-239
  - #elif, 243-244
  - #else, 241-243
  - #endif, 241-243
  - #if, 243-244
  - #ifdef, 241-243
  - #ifndef, 241-243
  - #import, 234, 240-241
  - #include, 234
  - #undef, 244
  - 赋值, 417
  - break, 87, 111-113
  - 注释, 18
  - continue, 87-88
  - 调试, 243
  - do, 85-87
  - goto, 296
  - if, 91-111
    - 复合关系测试, 98-101
    - else if 构造, 102-111
    - if-else 构造, 95-98
    - 嵌套, 101-102
  - NSLog, 19, 22, 47, 59
    - for 语句, 74
    - while 语句, 84
  - null, 296
  - 程序, 22
  - return, 48
  - switch, 111-114
  - 终止, 19
  - typedef, 208-209
  - while, 81-85
- 静态函数, 260. 另见 函数
- static 关键字, 137-140
- 静态类型, id 数据类型, 185-187
- 静态变量, 203-205
- 存储, 203-205
  - 字符, 293
  - 数据类型, 33
  - 实例变量, 300-301
  - 对象, id 数据类型, 54-55
  - 项目, 编写 iPhone 应用程序, 453
  - 临时区域, 文件, 374
- XML 属性列表, 429
- stringByDeletingLastPathComponent 方法, 383
- stringByDeletingPathExtension 方法, 383
- stringByExpandingTildeInPath 方法, 383
- stringByResolvingSymlinksInPath 方法, 383
- stringByStandardizingPath 方法, 383
- 字符串, 309
  - 字符
    - 不可变, 316
    - 字符的指针, 316
  - 索引, 325
  - 对象, 314-328
    - description 方法, 315-316
    - 不可变, 316-322
    - 可变, 322-326
    - NSLog 函数, 314-315
    - 返回, 326-328
    - 保存, 431
    - 引用, 计数, 401-403
- stringsByAppendingPathComponent: 方法, 383
- stringsByAppendingPathExtension: 方法, 383
- stringWithString: 方法, 324
- struct 关键字, 293
- 结构, 265
  - 结构数组, 268
  - 日期, 268
  - 定义, 268-270, 273
  - 初始化, 268-287
  - NSRange, 322
  - 对象转换, 355
  - OOP (面向对象编程), 273
  - 指针, 277-279. 另见 结构体内的指针, 269-270
  - 样式, 注释, 18
- 子类, 147, 229. 另见 类
  - 抽象类, 175
  - 创建, 175
- 子目录, 380. 另见 目录
- 文件夹, 8. 另见 文件夹
- 订阅文档 (Xcode), 308
- 替换, 文本, 236
- substringFromIndex: 方法, 321
- 子字符串, 320. 另见 字符串
- substringWithRange: 方法, 321
- 减去分数, 30
- 超类, 150. 另见 类
- 支持, 5
- Mac OS X, 445
- switch 语句, 111-114
- 语法
  - do 语句, 85
  - 方法, 应用于类, 28
  - 合成访问器方法, 128-130
  - 合成 AddressCard 类方法, 337-339
  - 系统, 运行时, 41
- 测试
  - add: 方法, 142
  - AddressBook 类, 342
  - AddressCard 类, 335
  - 复合关系, 98-101
  - 相等, 236
  - 标志, 116
  - FractionTest.m, 144
    - 另见 FractionTest.m
  - lookup: 方法, 344
  - 小写字母, 239
  - main.m 程序, 180
  - MathOps 类别, 221
  - 方法, 204, 423
  - outline 方法, 227
  - Rectangle 类, 162
  - removeCard: 方法, 348
  - sort 方法, 351
  - Square 类, 157
  - 合成设置器方法, 339
  - 文本, 替换, 236
  - 抛出异常, 193
  - 波浪号 (~), 370, 382
- 工具
  - NSPathUtilities.h, 380, 389
  - 终端, 15-17
  - Xcode 8. 另见 Xcode

## T
- 模板, iPhone 应用程序, 452
- 临时存储区域, 文件, 374
- 终端
  - 调试, 17
  - 程序, 运行, 15-17
  - 窗口, 3
- 终止
  - 应用程序, 411
  - continue 语句, 87-88
  - 程序, 20, 192
  - 语句, 19
- 三元运算符, 118
- 跟踪引用, 399
- 三角形排列, 69, 77, 255
- 故障排除
  - 文件, 374
  - 程序, 109
  - Xcode, 13
- TRUE, 233
- truncateFileToOffset: 方法, 390
- 二维数组, 252
- 两步分配方法, 48




typedef 语句, 208-209, 269

## 类型
- 高级, 定义, 235-240
- 应用程序, 选择, 8
- 强制转换运算符, 62-63, 208, 210
- 注释, 18
- 数据, 51. 另见 数据类型
- 编码/解码, 434
- 异常, 193
- 返回值, 带动态类型, 186-187

## 类型系统
- 动态, 179
  - 参数, 186-187
  - 方法, 187
  - 带返回类型, 186-187
- 静态类型, 185-187

## U
- UIKit 类, 229
- UILabel 属性, 455
- 用户界面 (UI), 设计, 477
- 解归档, 443. 另见 归档
- 一元加运算符 (+), 59
- 下划线 (_), 33
- unichar 字符, 314
- 联合: 方法, 362
- 联合体, 292-294
- 唯一实例变量, 44
- UNIX shell, 17
- 未知运算符, 输入, 109
- 无符号限定符, 53-54
- 解包方法, 355
- 大写字母, 17
- 发送 uppercaseString 消息, 319
- 用户界面设计窗格, 458
- 用户界面, 477

- 使用块, 排序, 352-355
- 实用工具, NSPathUtilities.h, 254, 389

## V
- 有效名称, 33. 另见 名称
### 值
- 数组, 初始化元素, 250
- 浮点数, 62
- nil 对象, 356. 另见 nil 对象
- 返回, 36-37
- switch 语句, 113
- 变量, 查看, 21-23
- Xcode, 13

## 变量, 197
- 块, 赋值, 262
- 布尔值, 114-118
- 字符, 符号扩展, 211
- char 数据类型, 52-54
- 定义, 205
- float 数据类型, 52
- 全局, 定义, 202
### 实例
- @interface 部分, 35
- 访问, 45-48
- 添加, 173-175
- 引用计数, 403-409
- 继承, 151
- 存储, 300-301
- 唯一, 44
- int 数据类型, 52
- 整数, 22
- iPrime, 115
### 局部, 135-140
- 自动, 256
- 函数, 255, 257
- 局部静态, 137
- 对象, 300-301. 另见 指针
- 出口, 连接, 462
- pageCount, 138
- PATH, 17
- 指针, 274
- 限定符, 53-54
- Rectangle, 185
### 作用域, 200-205
- 控制实例的指令, 200-201
- 外部变量, 201-202
- 静态变量, 203-205
- 值, 查看, 21-23
- 循环的变体, 80-81
### 查看
- 代码, 接口, 462
- 对象, 439
- 值, 变量, 21-23

### 视图窗格, 307
### 视图
- 控制器, 465
- 定义, 468-472

## W
- while 循环, 326
- while 语句, 81-85
### 窗口
- 颜色, 修改, 459
- 编辑, 10
- 新建项目, 466
- 窗口中的矩形, 157
- 终端, 3, 15
- Xcode proj1 项目, 10
- 包装方法, 355
- writeData: 方法, 388
- writeToFile: 方法, 430

### 编写应用程序
- iOS, 449. 另见 iOS
- iPhone, 449-464

## X
### Xcode, 6
- 应用, 8-15
- 调试, 13
- 文档, 306
- FractionTest.m, 123
- iOS SDKs (软件开发工具包), 449
- 新建文件菜单, 124
- 项目, 启动, 8
### XML (可扩展标记语言)
- 文件, 430
- 属性列表, 429-431
### XYPoint 类, 159, 190
- 实现文件, 160
- 接口文件, 160
- 内存, 164

## Y
- 年份, 闰年, 237

## Z
### 零
- char 数据类型, 52
- 条件运算符, 118
- 除以零问题, 110
- 非零, 116
- 集合, 362
- 区域参数, 423

