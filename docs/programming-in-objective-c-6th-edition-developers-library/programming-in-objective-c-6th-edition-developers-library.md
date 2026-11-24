# Objective-C 编程（第6版）（开发者文库）









![](img/5c938370611bc26a999128688b854a97_0_0.png)

# 关于本电子书

ePUB 是一种开放的行业标准电子书格式。但是，ePUB 及其众多功能的支持在不同的阅读设备和应用程序中有所差异。使用您的设备或应用程序设置来自定义呈现方式，以符合您的偏好。您可以自定义的设置通常包括字体、字号、单栏或双栏、横向或纵向模式，以及可以点击或轻触以放大的图形。有关阅读设备或应用程序上的设置和功能的更多信息，请访问设备制造商的网站。

许多书名包含编程代码或配置示例。为优化这些元素的呈现，请以单栏横向模式查看电子书，并将字体大小调整为最小设置。除了以可重排文本格式呈现代码和配置外，我们还包含了模拟印刷书籍呈现效果的代码图像；因此，在可重排格式可能影响代码清单呈现的地方，您将看到“单击此处查看代码图像”链接。单击该链接以查看保真度高的代码图像。要返回之前查看的页面，请单击设备或应用程序上的“后退”按钮。


致 Roy 和 Ve，两位我非常怀念的人。

致 Ken Brown，“这只是向左跳一步。”



## 关于作者

Stephen Kochan 是多本关于 C 语言的畅销书的作者和合著者，包括《C 语言程序设计》（Sams，2004）、《ANSI C 程序设计》（Sams，1994）和《C 语言专题》（Wiley，1991），以及多本 UNIX 书籍，包括《探索 Unix 系统》（Sams，1992）和《Unix Shell 编程》（Sams，2003）。他自 1984 年第一台 Mac 推出以来就在 Macintosh 计算机上编程，并作为 Apple Press Library 的一部分编写了《Mac 版 C 语言程序设计》。2003 年，Kochan 编写了《Objective-C 程序设计》（Sams，2003），随后又出版了另一本与 Mac 相关的书籍《AppleScript 入门》（Wiley，2004）。

## 关于技术审阅者

**Michael Trent** 自 1997 年起就一直在使用 Objective-C 编程——编程 Mac 的时间更早。他是编程网站的常客撰稿人，众多书籍和杂志文章的技术审阅者，偶尔也会参与 Mac OS X 开源项目。目前，他正在使用 Objective-C 和 Apple 的 Cocoa 框架为 Mac OS X 构建专业视频应用程序。他拥有威斯康星州比洛伊特学院（Beloit College）的计算机科学理学学士学位和音乐文学学士学位。他与他可爱的妻子 Angela 住在加利福尼亚州圣克拉拉。

**Wendy Mui** 是旧金山湾区的一名程序员和软件开发经理。在学习了 Steve Kochan 书籍的第二版中的 Objective-C 后，她在 Bump Technologies 找到了一份工作，在那里她将编程技能用于客户端应用程序以及面向 Bump 第三方开发者的 API/SDK。在从事 iOS 开发之前，她在硅谷和旧金山的 Sun 以及其他多家科技公司度过了成长岁月。她在加州大学伯克利分校攻读数学文学学士学位期间迷上了编程。

## 我们想听听您的意见！

作为本书的读者，*您*是我们最重要的批评家和评论员。我们重视您的意见，想知道我们做得好的地方、可以改进的地方、您希望我们出版哪些领域的内容，以及您愿意分享给我们的任何其他宝贵建议。

您可以发送电子邮件或直接写信告诉我们您喜欢或不喜欢本书的哪些方面，以及我们可以做些什么来让我们的书籍更出色。

*请注意，我们无法帮助您解决与本书主题相关的技术问题，并且由于我们收到的邮件量很大，可能无法回复每一条消息。*

写信时，请务必包括本书的标题和作者，以及您的姓名和电话或电子邮件地址。

- **Email:** feedback@developers-library.info
- **Mail:** 读者反馈
  Addison-Wesley 开发者图书馆
  800 East 96th Street
  印第安纳波利斯，IN 46240 美国





## 读者服务

访问我们的网站并在 www.informit.com/register 注册此书，以便方便地获取本书可能提供的任何更新、下载内容或勘误表。

# 1. 简介

Dennis Ritchie 在 AT&T 贝尔实验室率先开发了 C 编程语言，时间在 20 世纪 70 年代初。然而，这门编程语言直到 20 世纪 70 年代末才开始获得广泛的普及和支持。这是因为，直到那时，C 编译器在贝尔实验室之外尚不易于商业使用。最初，这种流行度的增长也部分得益于 UNIX 操作系统同等甚至更快的普及增长，UNIX 操作系统几乎完全由 C 语言编写。

Brad J. Cox 在 20 世纪 80 年代初设计了 Objective-C 语言。该语言基于一种名为 SmallTalk-80 的语言。Objective-C 是 *分层* 在 C 语言之上的，这意味着在 C 语言中添加了扩展，以创建一种新的编程语言，使能够创建和操作 *对象*。

NeXT Software 于 1988 年获得了 Objective-C 语言的授权，并开发了其库以及名为 NEXTSTEP 的开发环境。1992 年，Objective-C 支持被添加到自由软件基金会的 GNU 开发环境中。所有自由软件基金会（FSF）产品的版权均归 FSF 所有。它在 GNU 通用公共许可证下发布。

1994 年，NeXT Computer 和 Sun Microsystems 发布了 NEXTSTEP 系统的标准化规范，称为 OPENSTEP。FSF 对 OPENSTEP 的实现称为 GNUstep。一个 Linux 版本（同样包含 Linux 内核和 GNUstep 开发环境）被恰当地命名为 LinuxSTEP。

1996 年 12 月 20 日，Apple Computer 宣布正在收购 NeXT Software，NEXTSTEP/OPENSTEP 环境成为 Apple 操作系统下一个主要版本 OS X 的基础。Apple 版本的这个开发环境被称为 Cocoa。凭借对 Objective-C 语言的内置支持，并结合 Project Builder（或其后继产品 Xcode）和 Interface Builder 等开发工具，Apple 为 Mac OS X 上的应用程序开发创建了一个强大的开发环境。

2007 年，Apple 发布了 Objective-C 语言的更新版本，并将其标记为 Objective-C 2.0。该版本语言构成了本书第二版的基础。

2007 年 iPhone 发布时，开发者们纷纷要求为这款革命性设备开发应用程序的机会。起初，Apple 不欢迎第三方应用程序开发。该公司安抚渴望成为 iPhone 开发者的人的方式是允许他们开发基于 Web 的应用程序。基于 Web 的应用程序在 iPhone 内置的 Safari Web 浏览器下运行，并要求用户连接到托管应用程序的网站才能运行。开发者对基于 Web 的应用程序的许多固有限制不满意，Apple 随后宣布开发者将能够为 iPhone 开发所谓的 *原生* 应用程序。

原生应用程序是指驻留在 iPhone 上并在 iPhone 操作系统下运行的应用程序，方式与 iPhone 的内置应用程序（如“联系人”、“股票”和“天气”）在设备上运行的方式相同。iPhone 的 OS 实际上是 OS X 的一个版本，这意味着应用程序可以在 MacBook Pro 等设备上开发和调试。事实上，Apple 很快提供了一个强大的软件开发工具包（SDK），允许快速进行 iPhone 应用程序开发和调试。iPhone 模拟器的可用性使开发者能够直接在其开发系统上调试应用程序，从而无需下载并在实际的 iPhone 或 iPod touch 设备上测试程序。

随着 2010 年 iPad 的推出，Apple 开始泛化用于操作系统和 SDK 的术语，这些操作系统和 SDK 现在支持具有不同物理尺寸和屏幕分辨率的不同设备。iOS SDK 允许您为任何 iOS 设备开发应用程序，就撰写本文时而言，iOS 7 是操作系统的当前版本。

## 本书将教你什么

当我考虑编写一本 Objective-C 教程时，我不得不做出一个根本性的决定。与其他 Objective-C 教材一样，我可以编写我的书，假设读者已经知道如何编写 C 程序。我也可以从使用丰富的例程库（例如 Foundation 和 UIKit 框架）的角度来教授这门语言。有些教材还采用教授如何使用开发工具（例如 Mac 的 Xcode 和以前称为 Interface Builder 的工具）来设计 UI 的方法。

采用这种方法我遇到了几个问题。首先，在学习 Objective-C 之前先学习整个 C 语言是错误的。C 是一种过程式语言，包含许多在 Objective-C 编程中不必要的特性，尤其是在初学者级别。事实上，诉诸这些特性中的某些违背了遵循良好面向对象编程方法论的原则。在学习面向对象语言之前先学习过程式语言的所有细节也不是个好主意。这会让程序员走上错误的方向，并为培养良好的面向对象编程风格提供错误的方向和思维方式。仅仅因为 Objective-C 是 C 语言的扩展，并不意味着你必须先学习 C。

因此，我决定既不先教授 C，也不假设读者具备该语言的先验知识。相反，我决定采用一种非传统的方法，即从面向对象编程的角度，将 Objective-C 和底层的 C 语言作为一种单一的集成语言来教授。本书的目的，正如其名称所暗示的那样，是教你如何使用 Objective-C 进行编程。本书不声称详细教你如何使用用于输入和调试程序的开发工具，也不提供关于如何开发交互式图形应用程序的深入说明。你可以在其他地方更详细地学习所有这些材料，在学习如何使用 Objective-C 编写程序之后。事实上，当你对如何使用 Objective-C 编程有了坚实的基础后，你会发现掌握那些材料要容易得多。本书不假设读者有多少（如果有的话）先前的编程经验。事实上，如果你是一名初学者程序员，只要付出一些努力和辛勤工作，你应该能够将 Objective-C 作为你的第一门编程语言来学习。根据我收到的本书以前版本的反馈，其他读者在这方面已经取得了成功。

本书通过示例来教授 Objective-C。在介绍语言的每个新特性时，我通常会提供一个小的完整程序示例来说明该特性。正如一图胜千言一样，一个精心选择的程序示例也同样如此。我们强烈建议你运行每个程序，并将在你的系统上获得的结果与文中所示的结果进行比较。通过这样做，你将学习这门语言及其语法，同时也会熟悉编译和运行 Objective-C 程序的过程。

## 本书的组织方式

本书分为三个逻辑部分。第一部分“Objective-C 语言”教授语言的基础知识。第二部分“基础框架”教授如何使用构成 Foundation 框架的丰富预定义类。第三部分“Cocoa、Cocoa Touch 和 iOS SDK”让你了解 Cocoa 和 Cocoa Touch 框架，然后引导你使用 iOS SDK 开发一个简单的 iOS 应用程序的过程。

框架是一组逻辑上分组在一起的类和例程，以使程序开发更加容易。Objective-C 编程的很大一部分能力依赖于可用的广泛框架。

第 2 章“使用 Objective-C 编程”首先教你如何编写第一个 Objective-C 程序。

由于本书不是关于 Cocoa 或 iOS 编程的书，因此图形用户界面（GUI）没有被广泛教授，并且直到第三部分才被提及。因此，需要一种方法将输入传入程序并产生输出。本文中的大多数示例从键盘获取输入，并在窗格中产生输出：如果你使用命令行，则是终端窗口；如果你使用 Xcode，则是调试输出窗格。

第 3 章“类、对象和方法”介绍了面向对象编程的基础知识。本章介绍了一些术语，但保持在最低限度。我还介绍了定义类的机制以及向实例或对象发送消息的方法。

教师和经验丰富的 Objective-C 程序员会注意到，我使用静态类型来声明对象。我认为这是学生入门的最佳方式，因为编译器可以捕获更多错误，使程序更具自我文档化，并鼓励新程序员在已知数据类型时显式声明数据类型。因此，id 类型及其强大功能的概念直到第 9 章“多态性、动态类型和动态绑定”才得到充分探讨。

第 4 章“数据类型和表达式”描述了基本的 Objective-C 数据类型以及如何在程序中使用它们。

第 5 章“程序循环”介绍了可以在程序中使用的三个循环语句：for、while 和 do。

做出决策是任何计算机编程语言的基础。第 6 章“决策”详细介绍了 Objective-C 语言的 if 和 switch 语句。

第 7 章“关于类的更多内容”更深入地探讨了使用类和对象的方法。这里讨论了方法、方法的多个参数以及局部变量的详细信息。

第 8 章“继承”介绍了继承的关键概念。此功能使程序开发更加容易，因为你可以利用从上而来的内容。继承和子类的概念使修改和扩展现有类定义变得容易。

第 9 章讨论了 Objective-C 语言的三个基本特征。多态性、动态类型和动态绑定是此处涵盖的关键概念。

第 10–13 章完成了对 Objective-C 语言的讨论，涵盖了对象初始化、块、协议、类别、预处理器以及一些底层 C 特性（包括函数、数组、结构体和指针）等问题。在首次开发面向对象应用程序时，这些底层特性通常是不必要的（而且通常最好避免使用）。建议你第一次阅读时浏览第 13 章“底层 C 语言特性”，第一次通读时 the



仅在需要深入了解某个语言特性时才回到此处查阅。第 13 章还介绍了 C 语言的一项最近新增特性，称为 _块_。应在学习如何编写函数后再学习此内容，因为前者的语法源自后者。

第二部分从第 14 章“基础框架简介”开始，该章介绍了 Foundation 框架以及如何使用其详尽的文档。

第 15–19 章介绍了 Foundation 框架的重要特性。这些特性包括数字和字符串对象、集合、文件系统、内存管理以及对象的复制和归档过程。

学完第二部分时，你将能够使用 Foundation 框架开发相当复杂的 Objective-C 程序。

第三部分从第 20 章“Cocoa 和 Cocoa Touch 简介”开始。本章将快速概述为你在 Mac 和 iOS 设备上开发复杂图形应用程序所需的类所提供的框架。

第 21 章“编写 iOS 应用程序”介绍了 iOS SDK 和 UIKit 框架。本章通过循序渐进的方法介绍了如何编写一个简单的 iOS 应用程序，随后介绍了一个更复杂的计算器应用程序，该应用程序可让你使用 iPhone 对分数进行简单的算术运算。

由于面向对象术语涉及大量专业词汇，附录 A“术语表”提供了一些常用术语的定义。

附录 B“通讯录示例源代码”给出了在本书第二部分中广泛开发和使用的两个类的源代码清单。这些类定义了地址卡和通讯录类。方法使你能够执行简单的操作，例如从通讯录中添加和删除地址卡、查找某人、列出通讯录的内容等等。

学习如何编写 Objective-C 程序后，你可以朝几个方向发展。你可能想深入了解底层的 C 编程语言，或者想开始编写在 OS X 上运行的 Cocoa 程序，或者想开发更复杂的 iOS 应用程序。

## Support

如果你访问 [classroomM.com/objective-c](classroomM.com/objective-c)，将发现一个内容丰富的论坛。在那里，你可以获取一些源代码（注意，你不会在那里找到所有示例的“官方”源代码；我坚信，学习过程的很大一部分发生在你亲自输入程序示例并学习如何识别和纠正任何错误时），以及练习答案、勘误表和测验；你还可以向我和其他论坛成员提出问题。该论坛已成为一个由活跃成员组成的丰富社区，他们乐于帮助其他成员解决问题并回答疑问。请前往、加入并参与！

## Acknowledgments

我要感谢几位人士在准备本文第一版过程中提供的帮助。首先，我要感谢 Tony Iannino 和 Steven Levy 审阅了手稿。我也感谢 Mike Gaines 提供了意见。

我还要感谢我的技术编辑：Jack Purdum（第一版）、Wendy Mui（第三版）以及 Mike Trent（第一、二、五、六版）。我特别幸运能有 Mike 审阅本书的前两个版本。他提供了我所写过的任何书籍中最彻底的审阅。他不仅指出了不足之处，还慷慨地提供了自己的建议。由于 Mike 在第一版中的意见，我改变了教授内存管理的方法，并努力确保本书中的每个程序示例都是“无泄漏”的。这是在第四版之前，当时内存管理的强烈强调因 ARC 的引入而变得过时。Mike 还为我关于 iOS 编程的章节提供了宝贵的意见。

从第一版开始，Catherine Babin 提供了封面照片，并为我提供了许多精美的图片供选择。来自朋友的封面艺术使本书更加特别。

我非常感谢来自 Pearson 的 Mark Taber（所有版本）能忍受所有延误，并足够友善地配合我的日程安排，容忍我一再错过截止日期。同样感谢来自 Pearson 的 Mandie Frank。Mandie 不辞辛劳地配合我延迟交付，帮助本书的各个版本按时出版。我极其感激 Michael de Haan 和 Wendy Mui 为第二版首次印刷进行了出色的、未经请求的校对工作。

如本引言开头所述，Dennis Ritchie 发明了 C 语言。他还是 Unix 操作系统的共同发明者，Unix 是 OS X 和 iOS 的基础。遗憾的是，2011 年不到一周的时间里，世界失去了 Dennis Ritchie 和 Steve Jobs 两位人物。这两个人对我的职业生涯产生了深远影响；如果没有他们，本书就不会存在。

最后，我想感谢 classroomM.com/objective-c 论坛的所有成员，感谢他们的反馈、支持和善意之言。

## Preface to the Sixth Edition

自上一版以来，变化不大。Xcode 5 已推出，因此所有屏幕截图都已更新。我必须这样做，以便初学者可以跟随当前的屏幕截图操作，而不会在入门前就迷路！语言也有一些小的新增内容，已在本版中体现。

Stephen G. Kochan

October 2013

# I: The Objective-C Language

# 2. Programming in Objective-C

本章将直接进入主题，向你展示如何编写第一个 Objective-C 程序。你暂时不会使用对象；那是下一章的主题。我们希望你理解输入程序以及编译和运行程序所涉及的步骤。

首先，让我们选择一个相当简单的示例：一个在屏幕上显示短语“编程很有趣！”的程序。废话不多说，程序 2.1 展示了一个完成此任务的 Objective-C 程序。

### 程序 2.1

点击此处查看代码图片

```
// First program example

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSLog (@"Programming is fun!");
    }
    return 0;
}
```

### 编译和运行程序

在详细解释此程序之前，我们需要介绍编译和运行程序所涉及的步骤。你可以使用 Xcode 同时编译和运行程序，也可以在终端窗口中使用 Clang Objective-C 编译器。让我们使用这两种方法逐步介绍。然后，你可以决定在本书余下部分中如何处理你的程序。

> **注意**
> 
> Xcode 可从 Mac App Store 获取。不过，你也可以通过注册成为 Apple 开发者（免费）来获取 Xcode 的预发布版本。访问 http://developer.apple.com 以获取 Xcode 开发工具的最新版本。在那里，你可以免费下载 Xcode 和 iOS 软件开发工具包（SDK）。

### 使用 Xcode

Xcode 是一款功能强大的应用程序，可让你轻松输入、编译、调试和执行程序。如果你打算在 Mac 上进行严肃的应用程序开发，学习使用这个强大工具是值得的。我们在这里只是帮你入门。稍后我们将回到 Xcode，带你了解使用它开发图形应用程序所涉及的步骤。

### 注意

如前所述，Xcode 是一款复杂的工具，Xcode 5 的引入增加了更多功能。使用此工具时很容易迷失方向。如果发生这种情况，请稍后退回，尝试阅读可从 Xcode 帮助菜单访问的 Xcode 用户指南，以重新定位。

安装后，Xcode 位于你的应用程序文件夹中。图 2.1 显示了其图标。

![](img/5c938370611bc26a999128688b854a97_28_0.png)

图 2.1 Xcode 图标

启动 Xcode。（首次启动该应用程序时，你需要完成一些一次性操作，例如同意许可协议。）然后，你可以从启动屏幕中选择“创建新的 Xcode 项目”（见图 2.2）。或者，在“文件”菜单下，选择“新建” > “项目”。

![](img/5c938370611bc26a999128688b854a97_28_1.png)

图 2.2 启动新项目

将出现一个窗口，如图 2.3 所示。





![](img/5c938370611bc26a999128688b854a97_29_0.png)

### 图 2.3 启动新项目：选择应用程序类型

在左侧窗格中，你会看到一个标记为 OS X 的部分。选择 Application。在右上角窗格中，选择 Command Line Tool，如上一图所示。在出现的下一个窗格中，为你的应用程序选择名称。为产品名称输入 **prog1**，并在 Company Identifier 和 Bundle Identifier 字段中输入一些内容。后者字段用于创建 iOS 应用程序，因此我们暂时不必太担心那里填写了什么。确保 Type 选择了 Foundation。你的屏幕应该如图 2.4 所示。

![](img/5c938370611bc26a999128688b854a97_30_0.png)

### 图 2.4 启动新项目：指定产品名称和类型

单击 Next。在出现的表单中，你可以指定将包含项目相关文件的项目文件夹的名称。在这里，你还可以指定要将该项目文件夹存储在何处。根据图 2.5，我们将把项目存储在名为 prog1 的文件夹中，位于桌面上。

![](img/5c938370611bc26a999128688b854a97_31_0.png)

### 图 2.5 选择项目文件夹的位置和名称

单击 Create 按钮以创建新项目。Xcode 然后打开一个项目窗口，如图 2.6 所示。请注意，如果你之前使用过 Xcode 或更改了任何选项，你的窗口可能看起来不同。此图显示了 Utilities 窗格（最右侧的窗格）。你可以通过取消选择 Xcode 工具栏右上角 View 类别中列出的第三个图标来关闭该窗格。请注意，默认情况下类别没有标签。要使标签出现，请在工具栏上右键单击并选择 Icon and Text。

![](img/5c938370611bc26a999128688b854a97_32_0.png)

### 图 2.6 Xcode prog1 项目窗口

现在是时候输入你的第一个程序了。在左侧窗格中选择文件 main.m。（你可能需要单击展开三角形来显示项目名称下的文件。）你的 Xcode 窗口现在应该如图 2.7 所示。

![](img/5c938370611bc26a999128688b854a97_32_1.png)

### 图 2.7 文件 main.m 和编辑窗口

Objective-C 源文件使用 .m 作为文件名的最后两个字符（称为其扩展名）。表 2.1 列出了其他常用的文件名扩展名。

| 扩展名 | 含义 |
| :--- | :--- |
| .c | C 语言源文件 |
| .cc, .cpp | C++ 语言源文件 |
| .h | 头文件 |
| .m | Objective-C 源文件 |
| .mm | Objective-C++ 源文件 |
| .pl | Perl 源文件 |
| .o | 目标（已编译）文件 |

### 表 2.1 常见文件名扩展名

你的 Xcode 项目窗口右侧窗格显示名为 main.m 的文件的内容，该文件由 Xcode 作为模板文件自动为你创建，并包含以下行：

![](img/5c938370611bc26a999128688b854a97_33_0.png)

```
//
// main.m
// prog1
//
// Created by Steve Kochan on 10/16/13.
// Copyright (c) 2013 ClassroomM. All rights reserved.
//
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        // insert code here...
        NSLog (@"Hello World!");
    }
    return 0;
}
```

你可以在这个窗口中编辑文件。对编辑窗口中显示的程序进行更改，使其与程序 2.1 匹配。以两个斜杠字符（//）开头的行称为注释；我们稍后会详细讨论注释。

你的编辑窗口中的程序现在应该如下所示。（如果你的注释不匹配，请不要担心。）

### 程序 2.1

![](img/5c938370611bc26a999128688b854a97_33_1.png)

```
//
// main.m
// prog1
//
// Created by Steve Kochan on 10/16/13.
// Copyright (c) 2013 ClassroomM. All rights reserved.
//
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSLog (@"Programming is fun!");
    }
    return 0;
}
```

### 注意

不要担心屏幕上显示的文本的所有颜色。Xcode 使用不同的颜色来指示值、保留字等。当你开始更多编程时，这将非常有价值，因为它可以指示潜在错误的来源。

现在是时候编译并运行你的第一个程序了；在 Xcode 术语中，这称为 *构建并运行*。在这样做之前，我们需要显示一个窗格来显示我们程序的结果（输出）。你可以通过选择工具栏上“视图”（最右侧）类别中的中间图标来最轻松地完成此操作。当你将鼠标悬停在此图标上时，它会显示 Hide or Show the Debug Area。你的窗口现在应该如图 2.8 所示。请注意，Xcode 通常会在任何数据写入调试区域时自动显示调试区域。

![](img/5c938370611bc26a999128688b854a97_34_0.png)

### 图 2.8 显示的 Xcode 调试区域

现在，如果你单击工具栏左上角的“播放”按钮，或从 Product 菜单中选择 Run，Xcode 将经历一个两步过程：先构建，然后运行你的程序。后者仅在程序中未发现任何错误时发生。

> **注意**
> 
> 第一次单击运行按钮时，Xcode 会显示一个表单，询问是否在 Mac 上启用开发者模式。单击 Enable 按钮并输入管理员密码以继续。

如果你在程序中犯了错误，你会沿途看到表示为带有感叹号的红色停止标志的错误；这些被称为 *致命错误*，在纠正这些错误之前，你无法运行程序。*警告* 由带有感叹号的黄色三角形表示。你仍然可以带着警告运行程序，但通常你应该检查并纠正它们。在删除所有错误后运行程序后，右下角窗格将显示程序的输出，并且应该类似于图 2.9。

![](img/5c938370611bc26a999128688b854a97_35_0.png)

图 2.9 Xcode 调试输出

你现在已经完成了使用 Xcode 编译和运行第一个程序的过程部分（呼！）。以下总结了使用 Xcode 创建新程序所涉及的步骤：

- 1. 启动 Xcode 应用程序。
- 2. 如果这是一个新项目，请选择 File, New, Project... 或从启动屏幕中选择 Create a New Xcode Project。
- 3. 对于应用程序类型，请选择 Application, Command Line Tool，然后单击 Next。
- 4. 为你的应用程序选择名称，并将其 Type 设置为 Foundation。填写表单中出现的其他字段。单击 Next。
- 5. 为你的项目文件夹选择名称和存储项目文件的目录。单击 Create。
- 6. 在左侧窗格中，你将看到文件 `main.m`。（你可能需要从具有产品名称的文件夹中显示它。）突出显示该文件。将你的程序输入到最右侧窗格中出现的编辑窗口中。
- 7. 在工具栏上，选择右上角的中间图标以显示调试区域。你将在那里看到输出。
- 8. 通过单击工具栏上的播放按钮或从 Product 菜单中选择 Run 来构建并运行你的应用程序。

### 注意

Xcode 包含一个名为静态分析器的强大内置工具。它会分析你的代码并可以查找程序逻辑错误。你可以通过从 Product 菜单中选择 Analyze 或从工具栏上的播放按钮来使用它。

- 9. 如果你遇到任何编译器错误或输出不是你预期的那样，请对程序进行更改并重新运行它。

## 使用终端

有些人可能希望避免学习 Xcode 来开始使用 Objective-C 编程。如果你习惯使用 UNIX shell 和命令行工具，你可能希望使用 Terminal 应用程序来编辑、编译和运行你的程序。在这里，我们将探讨如何进行此操作。

在尝试从命令行编译程序之前，请确保你的系统上已安装 Xcode 的命令行工具。在 Xcode 中，转到 Xcode, Preferences, Downloads, Components。你会看到类似图 2.10 的内容。此图表示该系统上未安装命令行工具。如果未安装，将显示一个 Install 按钮，你可以单击它来安装这些工具。

![](img/5c938370611bc26a999128688b854a97_36_0.png)

图 2.10 安装命令行工具

安装命令行工具后，下一步是在 Mac 上启动 Terminal 应用程序。Terminal 应用程序位于 Applications 文件夹中，存储在 Utilities 下。图 2.11 显示了它的图标。





## 终端

![](img/5c938370611bc26a999128688b854a97_37_0.png)

图 2.11 终端程序图标

启动终端应用程序。你将看到一个如图 2.12 所示的窗口。

![](img/5c938370611bc26a999128688b854a97_37_1.png)

图 2.12 终端窗口

在每一行的 $（或 %，具体取决于你的终端应用程序配置）之后输入命令。如果你熟悉使用 UNIX，你会发现这很简单。

首先，你需要将程序 2.1 中的行输入到一个文件中。你可以先创建一个目录来存储你的程序示例。然后，你必须运行一个文本编辑器，例如 vi 或 emacs，来输入你的程序：

单击此处查看代码图像

```
sh-2.05a$ mkdir Progs         Create a directory to store programs in
sh-2.05a$ cd Progs            Change to the new directory
sh-2.05a$ vi main.m           Start up a text editor to enter program
--
```

### 注意

在之前的示例以及本文其余部分中，你（用户）输入的命令以粗体表示。

对于 Objective-C 文件，你可以选择任何想要的名称；只需确保最后两个字符是 .m。这向编译器指示你有一个 Objective-C 程序。

在将程序输入到文件中（我们没有显示输入和保存文本的编辑命令）并验证已安装正确工具后，你可以使用 LLVM Clang Objective-C 编译器（称为 clang）来编译和链接你的程序。这是 clang 命令的一般格式：

![](img/5c938370611bc26a999128688b854a97_38_0.png)

```
clang -fobjc-arc files -o program
```

files 是要编译的文件列表。在此示例中，我们只有一个这样的文件，并将其命名为 main.m。program 是如果程序编译无误将包含可执行文件的文件名。

我们将程序命名为 prog1；因此，以下是编译你的第一个 Objective-C 程序的命令行：

![](img/5c938370611bc26a999128688b854a97_38_1.png)

```
$ clang -fobjc-arc main.m -o prog1     Compile main.m & call it prog1
$
```

命令提示符返回且没有任何消息，意味着程序中未发现任何错误。现在你可以在命令提示符下输入 prog1 来随后执行该程序：

```
$ prog1         Execute prog1
sh: prog1: command not found
$
```

除非你以前使用过终端，否则这可能是你得到的结果。UNIX shell（运行你程序的应用程序）不知道 prog1 位于何处（我们在此不深入讨论所有细节），因此你有两个选择：一种是在程序名称前加上字符 ./，以便 shell 知道在当前目录中查找要执行的程序。另一种是将存储程序的目录（或仅当前目录）添加到 shell 的 PATH 变量中。这里我们采用第一种方法：

![](img/5c938370611bc26a999128688b854a97_38_2.png)

```
$ ./prog1        Execute prog1
2012-09-03 18:48:44.210 prog1[7985:10b] Programming is fun!
$
```

请注意，从终端编写和调试 Objective-C 程序是一种有效的方法。

然而，这不是一个良好的长期策略。如果你想构建 OS X 或 iOS 应用程序，除了可执行文件外，还需要将更多内容“打包”到应用程序包中。从终端应用程序做这件事并不容易，这是 Xcode 的专长之一。因此，我建议你开始学习使用 Xcode 来开发你的程序。这样做有一个学习曲线，但最终付出的努力将是值得的。

## 你的第一个程序说明

现在你已经熟悉编译和运行 Objective-C 程序所涉及的步骤，让我们更仔细地看看这个第一个程序。它再次如下：

单击此处查看代码图像

```
// First program example

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSLog (@"Programming is fun!");
    }
    return 0;
}
```

在 Objective-C 中，小写字母和大写字母是不同的。另外，Objective-C 不在乎你在行中的哪个位置开始输入——你可以在行中的任何位置开始输入你的语句。你可以利用这一点来开发更易读的程序。

程序的前七行介绍了 _注释_ 的概念。注释语句用于在程序中记录程序并增强其可读性。注释告诉程序的读者——无论是程序员还是负责维护程序的其他人——程序员在编写特定程序或特定语句序列时心中所想。

你可以通过两种方式将注释插入 Objective-C 程序。一种是使用两个连续的斜杠字符（//）。编译器忽略这些斜杠之后直到行尾的所有字符。

你也可以使用两个字符 /* 来开始注释。这标记着注释的开始。这类注释必须终止。要结束注释，你使用字符 * 和 /，同样不包含任何嵌入空格。开头 /* 和结尾 */ 之间包含的所有字符都被视为注释语句的一部分，并被 Objective-C 编译器忽略。当注释跨越多行代码时，常使用这种形式的注释，如下所示：

单击此处查看代码图像

```
/* This file implements a class called Fraction, which
   represents fractional numbers. Methods allow manipulation of
   fractions, such as addition, subtraction, etc.

   For more information, consult the document:
   /usr/docs/classes/Fraction.pdf */
```

你使用哪种注释风格完全取决于你。只需注意，你不能嵌套 /* 风格的注释。

养成在编写或将程序输入计算机时插入注释语句的习惯，有三个很好的理由。首先，在特定程序逻辑仍然记忆犹新时记录程序，比在程序完成后回去重新思考逻辑要容易得多。其次，在游戏的早期阶段将注释插入程序，你可以在调试阶段获得注释的好处，此时程序逻辑错误被隔离和调试。注释不仅可以帮助你（和其他人）阅读程序，还可以帮助指向逻辑错误的来源。最后，我还没有发现有哪个程序员真正喜欢记录程序。事实上，在调试完程序后，你可能不愿意回去给程序插入注释。在开发程序时插入注释，使这项有时枯燥的任务更容易处理。

程序 2.1 的下一行告诉编译器查找并处理名为 Foundation.h 的文件：

单击此处查看代码图像

```
#import <Foundation/Foundation.h>
```

这是一个系统文件——也就是说，不是你创建的文件。#import 表示将该文件中的信息导入或包含到程序中，就好像文件的内容在该点被输入到程序中一样。你导入文件 Foundation.h 是因为它包含程序后面使用的其他类和函数的信息。

在程序 2.1 中，这一行指定程序的名称是 main：

单击此处查看代码图像

```
int main (int argc, const char * argv[])
```

main 是一个特殊名称，精确指示程序开始执行的位置。位于 main 之前的保留字 int 指定 main 返回的值的类型，即整数（稍后详述）。我们暂时忽略圆括号之间的内容；这些与命令行参数有关，这是我们在第 13 章“底层 C 语言特性”中讨论的主题。

现在你已向系统标识 main，你准备好精确指定此例程要执行什么。这是通过将例程的所有程序语句括在一对花括号内来完成的。在最简单的情况下，语句只是一个以分号结束的表达式。系统将花括号之间包含的所有程序语句视为 main 例程的一部分。

main 中的下一行如下所示：

```
@autoreleasepool {
```

{ 和匹配的闭合 } 之间的任何程序语句都在称为自动释放池的上下文中执行。自动释放池是一种机制，允许系统在应用程序创建新对象时有效地管理其使用的内存。我将在第 17 章“内存管理和自动引用计数”中更详细地提及它。这里，我们在 @autoreleasepool 上下文中有一条语句。

该语句指定将调用或执行名为 NSLog 的例程。要传递或交给 NSLog 例程的参数是以下字符串：



@"Programming is fun!"

这里，@ 符号紧跟在一对双引号括起来的字符串之前。统称为常量 NSString 对象。

> **注意**
> 
> 如果你有 C 语言编程经验，可能会对开头的 @ 字符感到困惑。
> 没有那个开头的 @ 字符，你写的是常量 C 风格字符串；有了它，你写的是 NSString 字符串对象。关于此主题的更多内容在第 15 章“数字、字符串和集合”中。

NSLog 例程是一个函数，用于显示或记录其参数（或参数，如你不久将看到的）。不过，在这样做之前，它会显示执行该例程的日期和时间、程序名称以及此处未描述的一些其他数字。在本书余下部分，我们不显示 NSLog 在输出前插入的这段文本。

在 Objective-C 中，必须用分号 (;) 终止所有程序语句。这就是为什么分号会紧跟在 NSLog 调用的右括号之后。

main 中的最后一条程序语句如下所示：

```
return 0;
```

它表示终止 main 的执行，并返回或发回状态值 0。按照惯例，0 表示程序正常结束。任何非零值通常表示发生了某些问题；例如，程序可能找不到它需要的文件。

既然你已经讨论完了第一个程序，现在让我们修改它，以便也显示短语“And programming in Objective-C is even more fun!”。你可以通过简单地再添加一次 NSLog 例程调用来实现，如程序 2.2 所示。请记住，每条 Objective-C 程序语句都必须以分号终止。请注意，我们已删除了所有后续程序示例中的开头注释行。

## 程序 2.2

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSLog (@"Programming is fun!");
        NSLog (@"Programming in Objective-C is even more fun!");
    }
    return 0;
}
```

如果你输入程序 2.2 然后编译并执行它，可以期望以下输出（同样，不显示 NSLog 通常在输出前添加的文本）。

## 程序 2.2 输出

点击此处查看代码图片

```
Programming is fun!
Programming in Objective-C is even more fun!
```

从下一个程序示例中你会看到，不需要为每行输出单独调用一次 NSLog 例程。

首先，让我们讨论一个特殊的两字符序列。反斜杠 (\) 和字母 n 统称为换行符。换行符告诉系统做其名称所暗示的精确操作：换行。换行符之后要打印的任何字符随后会出现在显示器的下一行。事实上，换行符在概念上与打字机上的回车键非常相似（还记得那些吗？）。

研究程序 2.3 中列出的程序，并在查看输出之前尝试预测结果（可别作弊哦！）。

## 程序 2.3

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSLog (@"Testing...\n.1\n..2\n...3");
    }
    return 0;
}
```

## 程序 2.3 输出

```
Testing...
.1
..2
...3
```

## 显示变量的值

不仅可以用 NSLog 显示简单的短语，还可以显示变量的值和计算结果。程序 2.4 使用 NSLog 例程显示两个数字 50 和 25 相加的结果。

## 程序 2.4

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, const char *argv[])
{
    @autoreleasepool {
        int sum;

        sum = 50 + 25;
        NSLog (@"The sum of 50 and 25 is %i", sum);
    }

    return 0;
}
```

## 程序 2.4 输出

```
The sum of 50 and 25 is 75
```

在设置好自动释放池后，main 内的第一条程序语句定义了类型为整数的变量 sum。在程序中使用所有程序变量之前，必须先定义它们。变量的定义向 Objective-C 编译器说明程序应如何使用它。编译器需要这些信息来生成正确的指令，以将值存入和读出变量。定义为 int 类型的变量只能用于存储整数值——即没有小数位的值。整数值的示例包括 3、5、–20 和 0。带有小数位的数字，例如 2.14、2.455 和 27.0，称为浮点数，是实数。

整数变量 sum 存储两个整数 50 和 25 相加的结果。我们在定义该变量后故意留空一行，以便在视觉上将例程的变量声明与程序语句分开；这纯粹是一种风格问题。有时在程序中添加一个空行可以使程序更易读。

该程序语句的读法与大多数其他编程语言中的读法相同：

```
sum = 50 + 25;
```

数字 50 被加（由加号指示）到数字 25，结果被存储（由赋值运算符即等号指示）在变量 sum 中。

程序 2.4 中的 NSLog 例程调用现在括号内有两个参数。这些参数由逗号分隔。传递给 NSLog 例程的第一个参数始终是要显示的字符串。不过，除了显示字符串外，你通常还希望显示某些程序变量的值。在这种情况下，你希望在显示这些字符后显示变量 sum 的值：

```
The sum of 50 and 25 is
```

第一个参数内的百分号是 NSLog 函数识别的特殊字符。百分号后紧跟的字符指定在该点要显示的值的类型。在前一个程序中，NSLog 例程将字母 i 识别为表示要显示整数值。

每当 NSLog 例程在字符串中找到 %i 字符时，它会自动显示传递给该例程的下一个参数的值。因为 sum 是传递给 NSLog 的下一个参数，所以它的值会自动显示在“The sum of 50 and 25 is”之后。

现在尝试预测程序 2.5 的输出。

## 程序 2.5

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, const char *argv[])
{
    @autoreleasepool {
        int value1, value2, sum;

        value1 = 50;
        value2 = 25;
        sum = value1 + value2;

        NSLog (@"The sum of %i and %i is %i", value1, value2, sum);
    }

    return 0;
}
```

## 程序 2.5 输出

```
The sum of 50 and 25 is 75
```

main 内的第二条程序语句定义了名为 value1、value2 和 sum 的三个变量，类型均为 int。该语句也可以等价地用三条独立语句表示，如下所示：

```
int value1;
int value2;
int sum;
```

定义这三个变量后，程序将值 50 赋给变量 value1，然后将值 25 赋给 value2。然后计算这两个变量的和，并将结果赋给变量 sum。

传递给 NSLog 例程的调用现在包含四个参数。再次，第一个参数（通常称为格式字符串）向系统描述如何显示其余参数。value1 的值会紧跟在短语“The sum of”之后显示。同样，value2 和 sum 的值将在格式字符串中 %i 字符出现的下两个位置打印。

## 摘要

阅读本关于 Objective-C 程序开发的入门章节后，你应该对编写 Objective-C 程序所涉及的内容有良好的了解——并且应该能够独立开发一个小程序。在下一章中，你将开始探讨这种强大而灵活的编程语言的一些复杂之处。但首先，尝试一下接下来的练习，以确保你理解本章介绍的概念。

## 练习

- 1. 输入并运行本章介绍的五个程序。将每个程序产生的输出与每个程序后展示的输出进行比较。

- 2. 编写一个程序，显示以下文本：

![](img/5c938370611bc26a999128688b854a97_45_0.png)

在 Objective-C 中，小写字母有区别。
main 是程序执行开始的地方。
开括号和闭括号括住例程中的程序语句。
所有程序语句都必须以分号终止。

- 3. 你预期以下程序的输出是什么？

![](img/5c938370611bc26a999128688b854a97_45_1.png)

```
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[])
{
 @autoreleasepool {
 int i;
 i = 1;
 NSLog (@"Testing...");
 NSLog (@"%i", i);
 NSLog (@"%i", i + 1);
 NSLog (@"%i", i + 2);
 }
 return 0;
}
```

- 4. 编写一个程序，用 87 减去 15 并显示结果，以及一条适当的消息。

- 5. 找出以下程序中的语法错误。然后输入并运行修正后的程序，以确保你已找出所有错误：

![](img/5c938370611bc26a999128688b854a97_45_2.png)

```
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[]);
{
 @autoreleasepool {
 INT sum;
 /* COMPUTE RESULT //
 sum = 25 + 37 - 19
 /* DISPLAY RESULTS /
 NSLog (@"The answer is %i' sum);
 }
 return 0;
}
```





## 6. 你预期以下程序会输出什么？

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, const char *argv[])
{
    @autoreleasepool {
        int answer, result;

        answer = 100;
        result = answer - 10;

        NSLog (@"The result is %i\n", result + 5);
    }
    return 0;
}
```

# 3. 类、对象和方法

在本章中，你将学习面向对象编程的一些关键概念，并开始在 Objective-C 中使用类。你需要学习一些术语，但我们会保持比较非正式。我们这里也只介绍一些基本术语，因为你很容易被压垮。有关这些术语的更精确定义，请参阅本书末尾的附录 A，“术语表”。

### 到底什么是对象？

对象是一个事物。将面向对象编程视为一个事物以及你想对该事物做的某件事。这与 C 等编程语言（称为过程式编程语言）形成对比。在 C 中，你通常先考虑想做什么，然后再考虑对象，这几乎与面向对象的思维方式相反。

考虑日常生活中的一个例子。假设你拥有一辆汽车，这显然是一个对象，而且是你拥有的。你不是拥有任意一辆车；你拥有一辆特定的汽车，它是在工厂制造的，也许在底特律，也许在日本，或者也许在其他地方。你的汽车有一个车辆识别号码（VIN），它在美国唯一标识那辆车。

在面向对象的术语中，你的特定汽车是汽车的一个 _实例_。继续使用术语，`car` 是创建该实例的 _类_ 的名称。因此，每次制造一辆新车时，就会从汽车类中创建一个新实例，而汽车的每个实例都称为一个 _对象_。

你的车可能是银色的，有黑色内饰，是敞篷车或硬顶车，等等。此外，你会对你的车执行某些操作。例如，你开你的车，给它加油，（希望）洗它，把它送去保养，等等。表 3.1 描绘了这一点。

| 对象 | 你对它做什么 |
| :--- | :--- |
| 你的车 | 开它 |
| | 给它加油 |
| | 洗它 |
| | 保养它 |

表 3.1 对象上的操作

表 3.1 中列出的操作可以对你的车执行，也可以对其他汽车执行。例如，你的姐姐开她的车，洗它，给它加油，等等。

### 实例和方法

类的一个唯一出现是一个 _实例_，对实例执行的操作称为 _方法_。在某些情况下，方法可以应用于类的实例或类本身。例如，洗你的车适用于实例。（事实上，表 3.1 中列出的所有方法都可以被视为实例方法。）查明制造商生产多少种汽车适用于类，因此它将是一个类方法。

假设你有两辆从装配线下来的看似相同的汽车：它们都有相同的内饰、相同的油漆颜色，等等。它们可能开始时是一样的，但随着每辆车被其各自的车主使用，其独特的特征或属性会发生变化。例如，一辆车可能会留下划痕，而另一辆车可能行驶了更多里程。每个实例或对象不仅包含从工厂获得的初始特征的信息，还包含其当前特征。这些特征可以动态变化。当你开你的车时，油箱会耗尽，车会变脏，轮胎会磨损一些。

将方法应用于对象可以影响该对象的状态。如果你的方法是“给我的车加满油”，在执行该方法后，你的车的油箱就会加满。该方法然后影响了汽车油箱的状态。

这里的关键概念是，对象是类的唯一表示，每个对象包含一些通常私有于该对象的信息（数据）。方法提供了访问和更改该数据的手段。

Objective-C 编程语言有以下用于将方法应用于类和实例的特定语法：

```
[ ClassOrInstance method ];
```

在这种语法中，左括号后面跟着类名或该类的实例名，后面跟着一个或多个空格，后面跟着你想要执行的方法。最后，它以右括号和终止分号结束。当你要求类或实例执行某个操作时，你说你正在向它发送消息；该消息的接收者称为接收器。因此，查看先前描述的一般格式的另一种方式如下：

```
[ receiver message ];
```

让我们回到前面的列表，用这种新语法写下所有内容。不过，在此之前，你需要先弄到你的新车。为此去工厂，如下所示：

点击此处查看代码图片

```
yourCar = [Car new];   get a new car
```

你向 Car 类（消息的接收者）发送一条 new 消息，要求它给你一辆新车。生成的对象（代表你的独特汽车）随后存储在变量 yourCar 中。从现在起，yourCar 可以用来引用你从工厂获得的汽车实例。

因为你去工厂拿车，所以方法 new 被称为工厂方法或类方法。你新车上的其余操作将是实例方法，因为它们适用于你的车。

以下是你可能为你的车编写的一些示例消息表达式：

点击此处查看代码图片

```
[yourCar prep];   get it ready for first-time use
[yourCar drive];   drive your car
[yourCar wash];   wash your car
[yourCar getGas];   put gas in your car if you need it
[yourCar service];   service your car

[yourCar topDown];   if it’s a convertible
[yourCar topUp];
currentMileage = [yourCar odometer];
```

这个最后的示例显示了一个返回信息的实例方法——presumably，当前里程，如里程表所示。在这里，我们将该信息存储在程序名为 currentMileage 的变量中。

以下是一个示例，其中方法接受一个参数，该参数指定一个可能在不同方法调用之间有所不同的特定值：

点击此处查看代码图片

```
[yourCar setSpeed: 55]; set the speed to 55 mph
```

你的妹妹 Sue 可以为她自己的汽车实例使用相同的方法：

```
[suesCar drive];
[suesCar wash];
[suesCar getGas];
```

将相同的方法应用于不同对象是面向对象编程的关键概念之一，你将在以后了解更多相关内容。

你可能不需要在程序中处理汽车。你的对象可能是面向计算机的事物，例如窗口、矩形、文本片段，或者甚至是计算器或歌曲播放列表。就像用于汽车的方法一样，你的方法可能看起来相似，如下所示：

| 表达式 | 描述 |
| :--- | :--- |
| `[myWindow erase];` | 清除窗口 |
| `theArea = [myRect area];` | 计算矩形的面积 |
| `[userText spellCheck];` | 拼写检查一些文本 |
| `[deskCalculator clearEntry];` | 清除最后一条输入 |
| `[favoritePlaylist showSongs];` | 显示收藏夹播放列表中的歌曲 |
| `[phoneNumber dial];` | 拨打电话号码 |
| `[myTable reloadData];` | 显示更新后的表格数据 |
| `n = [aTouch tapCount];` | 存储显示被点击的次数 |

### 用于处理分数的 Objective-C 类

现在是时候在 Objective-C 中定义一个实际的类，并学习如何使用该类的实例了。

同样，你将先学习过程。因此，实际的程序示例可能看起来不太实用。我们稍后会深入更实用的内容。

假设你需要编写一个程序来处理分数。也许你需要处理加法、减法、乘法等等。如果你不了解类，你可能会从一个看起来像这样的简单程序开始。

程序 3.1

点击此处查看代码图片

```
// Simple program to work with fractions
#import <Foundation/Foundation.h>
```



```objectivec
int main(int argc, char *argv[])
{
    @autoreleasepool {
        int numerator = 1;
        int denominator = 3;
        NSLog(@"The fraction is %i/%i", numerator, denominator);
    }
    return 0;
}
```

## 程序 3.1 的输出

```
The fraction is 1/3
```

在程序 3.1 中，分数由其分子和分母表示。在 @autoreleasepool 指令之后，main 中的两行都将变量 numerator 和 denominator 声明为整数，并分别赋初值 1 和 3。这等同于以下行：

```objectivec
int numerator, denominator;
numerator = 1;
denominator = 3;
```

我们通过将 1 存储在变量 numerator 中、将 3 存储在变量 denominator 中来表示分数 1 / 3。如果你需要在程序中存储大量分数，这可能会很麻烦。每次想要引用分数时，都必须引用对应的分子和分母。对这些分数进行操作也同样别扭。

如果能将分数定义为单个实体，并用单个名称（如 myFraction）来统一引用其分子和分母，那就更好了。在 Objective-C 中可以做到这一点，这始于定义一个新类。

程序 3.2 使用名为 Fraction 的新类复制了程序 3.1 的功能。下面是该程序，随后是有关其工作原理的详细说明。

## 程序 3.2

单击此处查看代码图像

```objectivec
// Program to work with fractions - class version
#import <Foundation/Foundation.h>
// ---- @interface section ----
@interface Fraction: NSObject
- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
@end
```

```objectivec
//--- @implementation section ---
@implementation Fraction
{
    int numerator;
    int denominator;
}
- (void) print
{
    NSLog(@"%i/%i", numerator, denominator);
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
```

```objectivec
//--- program section ---
int main(int argc, char *argv[])
{
    @autoreleasepool {
        Fraction *myFraction;

        // Create an instance of a Fraction

        myFraction = [Fraction alloc];
        myFraction = [myFraction init];

        // Set fraction to 1/3

        [myFraction setNumerator: 1];
        [myFraction setDenominator: 3];

        // Display the fraction using the print method

        NSLog(@"The value of myFraction is:");
        [myFraction print];
    }
    return 0;
}
```

## 程序 3.2 的输出

myFraction 的值是：
1/3

从程序 3.2 中的注释可以看出，该程序在逻辑上分为三个部分

- @interface 部分
- @implementation 部分
- 程序部分

@interface 部分描述类及其方法，而 @implementation 部分包含实现接口部分中声明的方法的实际代码。程序部分包含用于执行程序预定用途的程序代码。

> **注意**
>
> 你也可以在接口部分中声明类的实例变量。在实现部分中这样做的功能是从 Xcode 4.2 开始添加的，并被认为是定义类的更好方式。你将在后面的章节中了解为什么。

这些部分中的每一部分都是每个 Objective-C 程序的一部分，即使你可能不需要自己编写每个部分。如你将看到的，每个部分通常放在其自己的文件中。但目前，我们将所有内容放在一个文件中。

## @interface 部分

当你定义一个新类时，必须告诉 Objective-C 编译器该类源自哪里。也就是说，你必须命名其父类。接下来，你需要定义使用此类的对象时可以使用的操作类型（即方法）。并且，如你将在后面的章节中学到的，你还需要在此特殊程序部分（称为 @interface 部分）中列出称为属性的项目。此部分的一般格式如下：

单击此处查看代码图像

```objectivec
@interface NewClassName: ParentClassName
propertyAndMethodDeclarations;
@end
```

按照惯例，类名以大写字母开头，即使这不是必需的。这使得阅读你程序的人可以通过仅查看名称的第一个字符来区分类名和其他类型的变量。让我们稍作偏离，谈谈在 Objective-C 中形成名称的一些问题。

## 选择名称

在第 2 章“使用 Objective-C 编程”中，你使用了几个变量来存储整数（int）值。例如，你在程序 2.4 中使用了变量 sum 来存储两个整数 50 和 25 相加的结果。

Objective-C 语言允许你在变量中存储不仅仅是整数的数据类型，只要在程序中使用变量之前对其进行适当声明即可。变量可用于存储浮点数、字符，甚至对象（或者更准确地说，是对对象的引用）。

形成名称的规则非常简单：必须以字母或下划线 (_) 开头，后面可以跟任意组合的字母（大写或小写）、下划线或数字 0 到 9。以下是有效名称列表：

- sum
- pieceFlag
- i
- myLocation
- numberOfMoves
- sysFlag
- ChessBoard

但是，以下名称出于所述原因无效：

- sum$value—不是有效字符。
- piece flag—不允许嵌入空格。
- 3Spencer—名称不能以数字开头。
- int—这是保留字。

int 不能用作变量名，因为它对 Objective-C 编译器具有特殊含义。这种用法称为保留名称或保留字。一般来说，任何对 Objective-C 编译器具有特殊意义的名称都不能用作变量名。

请始终记住，在 Objective-C 中，大写字母和小写字母是不同的。因此，变量名 sum、Sum 和 SUM 各指代不同的变量。如所述，命名类时，应以大写字母开头。但是，实例变量、对象和方法名通常以小写字母开头。为了帮助可读性，大写字母用于名称内部以指示新单词的开始，如以下示例所示：

- AddressBook—这可能是类名。
- currentEntry—这可能是对象。
- addNewEntry—这可能是方法名。

在决定名称时，请记住一条建议：不要偷懒。选择反映变量或对象预定用途的名称。原因显而易见。就像注释语句一样，有意义的名称可以显著提高程序的可读性，并在调试和文档阶段带来回报。事实上，文档任务可能会容易得多，因为程序会更具自我解释性。

这里，再次展示程序 3.2 中的 @interface 部分：单击此处查看代码图像

```objectivec
//---- @interface section ----

@interface Fraction: NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;

@end
```

新类的名称是 Fraction，其父类是 NSObject。（我们将在第 8 章“继承”中更详细地讨论父类。）NSObject 类在文件 NSObject.h 中定义，每当你导入 Foundation.h 时，该文件会自动包含在你的程序中。

## 类方法和实例方法

你必须定义方法来处理你的分数。你需要能够将分数的值设置为特定值。因为你无法直接访问分数的内部表示（换句话说，无法直接访问其实例变量），所以必须编写方法来设置分子和分母。你还将编写一个名为 print 的方法，用于显示分数的值。以下是接口文件中 print 方法的声明：

```objectivec
- (void) print;
```

开头的减号 (-) 告诉 Objective-C 编译器该方法是实例方法。唯一的其他选项是加号 (+)，它表示类方法。类方法是对类本身执行某些操作的方法，例如创建类的新实例。

实例方法对类的特定实例执行某些操作，例如设置其值、检索其值、显示其值等等。参照汽车示例，在制造汽车后，你可能需要给它加油。给汽车加油的操作是针对特定汽车执行的，因此类似于实例方法。

## 返回值

当你声明新方法时，必须告诉 Objective-C 编译器该方法是否返回值，如果返回，返回什么类型的值。你可以通过在开头的减号或加号后用括号括起来的返回类型来实现这一点。因此，此声明指定名为 currentAge 的实例方法返回整数值：

```objectivec
- (int) currentAge;
```

同样，此行声明返回双精度值的方法。（你将在第 4 章“数据类型和表达式”中了解更多有关此数据类型的信息。）

单击此处查看代码图像

```objectivec
- (double) retrieveDoubleValue;
```

值通过 Objective-C return 语句从方法中返回，类似于我们在以前的程序示例中从 main 返回值的方式。

如果方法不返回值，则使用类型 void 来指示，如下所示：

```objectivec
- (void) print;
```

这声明了一个名为 print 的实例方法，该方法不返回值。在这种情况下，你不需要在方法末尾执行 return 语句。或者，你可以执行不带任何指定值的 return，如下所示：

```objectivec
return;
```

## 方法参数

程序 3.2 的 @interface 部分中声明了另外两个方法：

单击此处查看代码图像





-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;

这些都是实例方法，不返回任何值。每个方法都接受一个整数参数，参数名前的 (int) 表明了这一点。对于 setNumerator，参数名为 n。这个名称是任意的，是方法用来引用该参数的名称。因此，setNumerator 的声明指定将一个名为 n 的整数参数传递给该方法，且不返回任何值。setDenominator 的情况类似，只不过其参数名为 d。

注意这些方法声明的语法。每个方法名以冒号结尾，这告诉 Objective-C 编译器该方法期望接收一个参数。接下来，在一组括号中指定参数的类型，方式与为方法本身指定返回类型类似。最后，指定用于在方法中标识该参数的符号名称。整个声明以分号结束。图 3.1 展示了此语法。

![](img/5c938370611bc26a999128688b854a97_55_0.png)

当方法接受参数时，引用方法时也要在方法名后追加冒号。因此，setNumerator: 和 setDenominator: 是标识这两个方法的正确方式，每个方法都接受一个单独的参数。另外，不带尾随冒号地标识 print 方法表示该方法不接受任何参数。在第 7 章“更多关于类”中，你将看到如何标识接受多个参数的方法。

## @implementation 部分

如前所述，@implementation 部分包含你在 @interface 部分中声明的方法的实际代码。你必须指定此类的对象中要存储什么类型的数据。也就是说，你必须描述类的成员将包含的数据。这些成员称为实例变量。就术语而言，你在 @interface 部分中声明方法，并在 @implementation 部分中定义它们（即，给出实际代码）。@implementation 部分的一般格式如下：

[点击此处查看代码图片]()

```
@implementation NewClassName
{
  memberDeclarations;
}
methodDefinitions;
@end
```

NewClassName 是 @interface 部分中用于类的同一名称。你可以使用尾随冒号后跟父类名称，就像我们在 @interface 部分中所做的那样：

[点击此处查看代码图片]()

```
@implementation Fraction: NSObject
```

不过，这是可选的，通常不这样做。

memberDeclarations 部分指定在 Fraction 中存储什么类型的数据，以及这些数据类型的名称。如你所见，此部分包含在其自己的花括号内。对于你的 Fraction 类，这些声明表示 Fraction 对象有两个整数成员，分别名为 numerator 和 denominator：

```
int numerator;
int denominator;
```

在此部分中声明的成员称为实例变量。每次创建新对象时，也会创建一组新的且唯一的实例变量。因此，如果你有两个 Fraction，一个名为 fracA，另一个名为 fracB，每个都将有自己的一组实例变量——也就是说，fracA 和 fracB 各自将有自己独立的 numerator 和 denominator。Objective-C 系统会自动为你跟踪这一点，这是使用对象时更好的特性之一。

@implementation 部分的 methodDefinitions 部分包含 @interface 部分中指定的每个方法的代码。与 @interface 部分类似，每个方法的定义都从识别方法类型（类方法或实例方法）、其返回类型及其参数和参数类型开始。不过，行尾不是分号，而是方法代码紧随其后，包含在一组花括号内。此处需要注意的是，你可以使用特殊的 @synthesize 指令让编译器自动为你生成方法。第 7 章将详细介绍此内容。

考虑来自程序 3.2 的 @implementation 部分：

[点击此处查看代码图片]()

```
// ---- @implementation section ----
@implementation Fraction
{
    int numerator;
    int denominator;
}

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

`print` 方法使用 `NSLog` 显示实例变量 `numerator` 和 `denominator` 的值。但是，此方法指的是哪个 `numerator` 和 `denominator` 呢？它指的是消息接收者对象中包含的实例变量。这是一个重要概念，我们稍后将回到此问题。

`setNumerator:` 方法将你称为 `n` 的整数参数存储在实例变量 `numerator` 中。同样，`setDenominator:` 将其参数 `d` 的值存储在实例变量 `denominator` 中。

## program 部分

`program` 部分包含解决你特定问题的代码，如果需要，可以分布在多个文件中。如前所述，你必须在某处有一个名为 `main` 的例程。程序总是从此处开始执行。以下是来自程序 3.2 的 program 部分：

[点击此处查看代码图片]()

```
// ---- program section ----
int main (int argc, char * argv[])
{
@autoreleasepool {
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
}
return 0;
}
```

在 `main` 内，你使用以下行定义一个名为 `myFraction` 的变量：

```
Fraction *myFraction;
```

这一行表示 `myFraction` 是 `Fraction` 类型的对象；也就是说，`myFraction` 用于存储来自你新 `Fraction` 类的值。变量名前的星号将在稍后详细说明。

现在你有了一个用于存储 `Fraction` 的对象，你需要创建一个，就像要求工厂为你制造一辆新车一样。这是通过以下行完成的：

[点击此处查看代码图片]()

```
myFraction = [Fraction alloc];
```

alloc 是 allocate 的缩写。你想要为新分数分配内存存储空间。此表达式向你新创建的 Fraction 类发送一条消息：

```
[Fraction alloc]
```

你要求 Fraction 类应用 alloc 方法，但你从未定义过 alloc 方法，那么它来自哪里呢？该方法是从父类继承的。第 8 章将详细讨论此主题。

当你向类发送 alloc 消息时，你会得到该类的一个新实例。在程序 3.2 中，返回值存储在你的变量 myFraction 中。alloc 方法保证将对象的所有实例变量清零。然而，这并不意味着对象已正确初始化以供使用。你需要在分配对象后对其进行初始化。

这是通过程序 3.2 中的下一条语句完成的，内容如下：

![](img/5c938370611bc26a999128688b854a97_58_0.png)

```
myFraction = [myFraction init];
```

同样，你在这里使用的是你自己没有编写的方法。init 方法初始化类的实例。请注意，你正在向 myFraction 发送 init 消息。也就是说，你想在这里初始化特定的 Fraction 对象，因此你不将其发送给类，而是将其发送给类的实例。在继续之前，请确保你理解这一点。

init 方法还返回一个值——即初始化后的对象。你将返回值存储在你的 Fraction 变量 myFraction 中。

在 Objective-C 中，分配类的新实例然后初始化它的两行序列非常常见，以至于通常将两条消息组合在一起，如下所示：

![](img/5c938370611bc26a999128688b854a97_58_1.png)

```
myFraction = [[Fraction alloc] init];
```

首先求值此内部消息表达式：

```
[Fraction alloc]
```

如你所知，此消息表达式的结果是实际分配的 Fraction。与之前将分配结果存储在变量中不同，你直接将 init 方法应用于它。因此，同样，首先分配一个新的 Fraction，然后对其进行初始化。初始化结果随后被赋给 myFraction 变量。

作为最后一种简写技巧，分配和初始化通常直接合并到声明行中，如下所示：

![](img/5c938370611bc26a999128688b854a97_58_2.png)

```
Fraction *myFraction = [[Fraction alloc] init];
```

回到程序 3.2，你现在准备好设置分数的值了。这些程序行正是这样做的：

![](img/5c938370611bc26a999128688b854a97_58_3.png)

// 将分数设置为 1/3

```
[myFraction setNumerator: 1];
```





[myFraction setDenominator: 3];

第一条消息语句向 myFraction 发送 setNumerator: 消息。所提供的参数是值 1。然后将控制权发送到你为 Fraction 类定义的 setNumerator: 方法。Objective-C 系统知道应该使用这个类中的方法，因为它知道 myFraction 是 Fraction 类的一个对象。

在 setNumerator: 方法中，传递的值 1 存储在变量 n 内。该方法中的单行程序代码将该值存储在实例变量 numerator 中。因此，你实际上已将 myFraction 的分子设置为 1。

接下来是调用 myFraction 上的 setDenominator: 方法的消息。参数 3 被赋值给 setDenominator: 方法内部的变量 d。然后将该值存储在分母实例变量 denominator 中，从而完成将值 1/3 赋给 myFraction。现在你可以显示分数的值了，方法是使用程序 3.2 中的以下代码行：

Click here to view code image

```
// Display the fraction using the print method
NSLog (@"The value of myFraction is:");
[myFraction print];
```

NSLog 调用仅显示以下文本：

我的分数的值是：

以下消息表达式调用 print 方法：

```
[myFraction print];
```

在 print 方法中，实例变量 numerator 和 denominator 的值被显示，中间用斜杠字符分隔。

### 注意

在过去，iOS 程序员负责通过向对象发送 release 消息来告知系统他们已使用完自己分配的对象。这是根据一种称为手动引用计数的内存管理系统进行的。从 Xcode 4.2 开始，程序员不再需要担心此事，可以依赖系统在必要时处理内存释放。这是通过一种称为自动引用计数（Automatic Reference Counting，简称 ARC）的机制实现的。ARC 默认启用。

乍看之下，似乎在程序 3.2 中重复程序 3.1 的操作需要编写更多代码。对于这里的简单示例来说确实如此；然而，使用对象的最终目标是让你的程序更易于编写、维护和扩展。你以后会明白这一点。

让我们回过头来看一下 myFraction 的声明

```
Fraction *myFraction;
```

以及随后对其值的设置。

声明中 myFraction 前面的星号（*）表示 myFraction 实际上是指向 Fraction 对象的引用（或指针）。变量 myFraction 并不实际存储分数的数据（即其分子和分母值）。相反，它存储一个引用——即一个内存地址——指示对象的数据在内存中的位置。当你首次按所示方式声明 myFraction 时，其值是未定义的，因为它尚未被赋予任何值，也没有默认值。我们可以将 myFraction 概念化为一个存储值的盒子。最初，盒子中包含某个未定义的值，因为它尚未被赋值，如图 3.2 所示。

![](img/5c938370611bc26a999128688b854a97_60_0.png)

### 图 3.2 声明 Fraction *myFraction；

当你分配一个新对象（例如使用 alloc）时，内存中会预留足够空间来存储对象的数据，这包括其实例变量所需的空间，再加上一点额外空间。存储该数据的位置（对数据的引用）由 alloc 例程返回，并赋给变量 myFraction。这一切在程序 3.2 中执行以下语句时发生：

```
myFraction = [Fraction alloc];
```

对象的分配以及将对象的引用存储在 myFraction 中的过程如图 3.3 所示。

![](img/5c938370611bc26a999128688b854a97_60_1.png)

### 图 3.3 myFraction 与其数据的关系

请注意图 3.3 中的有向线。这表示变量 myFraction 与已分配对象之间建立的连接。（存储在 myFraction 内的值实际上是一个内存地址。对象的数据就存储在该内存地址处。）

随后在程序 3.2 中，设置了分数的分子和分母。图 3.4 描绘了完全初始化的 Fraction 对象，其分子设置为 1，分母设置为 3。

![](img/5c938370611bc26a999128688b854a97_60_2.png)

### 图 3.4 设置分数的分子和分母

下一个示例展示了如何在程序中处理多个分数。在程序 3.3 中，你将一个分数设置为 2/3，将另一个设置为 3/7，并同时显示它们。

### 程序 3.3

Click here to view code image

```
// Program to work with fractions - cont'd

#import <Foundation/Foundation.h>

//---- @interface section ----

@interface Fraction: NSObject
- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
@end

//---- @implementation section ----

@implementation Fraction
{
    int numerator;
    int denominator;
}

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
@end

//---- program section ----

int main (int argc, char * argv[])
{
    @autoreleasepool {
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
}
return 0;
}
```

### 程序 3.3 输出

```
First fraction is:
2/3
Second fraction is:
3/7
```

@interface 和 @implementation 部分与程序 3.2 保持不变。程序创建两个名为 frac1 和 frac2 的 Fraction 对象，然后将值 2/3 赋给第一个分数，将 3/7 赋给第二个分数。请注意，当将 setNumerator: 方法应用于 frac1 以将其分子设置为 2 时，实例变量 frac1 的实例变量 numerator 被设置为 2。同样，当 frac2 使用相同方法将其分子设置为 3 时，其不同的实例变量 numerator 被设置为值 3。每次创建新对象时，它都会获得自己独特的一组实例变量。图 3.5 描绘了这一点。

| 对象 | frac1 | frac2 |
|---|---|---|
| 实例变量 | numerator 2<br>denominator 3 | numerator 3<br>denominator 7 |

### 图 3.5 唯一的实例变量

根据哪个对象接收消息，会引用正确的实例变量。因此，每当 setNumerator: 在方法内部使用名称 numerator 时，这里引用的都是 frac1 的分子：

```
[frac1 setNumerator: 2];
```

这是因为 frac1 是消息的接收者。

## 访问实例变量和数据封装

你已经看到，处理分数的方法如何直接通过名称访问两个实例变量 `numerator` 和 `denominator`。事实上，实例方法始终可以直接访问其实例变量。但是，类方法不能，因为它只处理类本身，而不是类的任何实例。（想一想。）但是，如果你想从其他地方访问实例变量（例如，从 `main` 例程内部），该怎么办？你不能直接这样做，因为它们是隐藏的。它们对你隐藏这一事实是一个称为 _数据封装_ 的关键概念。它使编写类定义的人能够扩展和修改类定义，而不必担心程序员（即类的用户）是否在摆弄类的内部细节。数据封装在程序员和类开发者之间提供了一个很好的绝缘层。

你可以通过编写特殊方法来设置和检索实例变量的值，以干净的方式访问它们。我们编写了 `setNumerator:` 和 `setDenominator:` 方法来设置 `Fraction` 类中两个实例变量的值。要检索这些实例变量的值，你需要编写两个新方法。例如，创建两个名为 `numerator` 和 `denominator` 的新方法，以访问消息接收者 `Fraction` 的相应实例变量。结果是相应的整数值，你将其返回。以下是两个新方法的声明：

```
-(int) numerator;
-(int) denominator;
```

以下是定义：

```
- (int) numerator
{
    return numerator;
}

- (int) denominator
{
    return denominator;
}
```

请注意，方法名称与它们访问的实例变量名称相同。这样做没有问题（虽然一开始可能有点奇怪）；事实上，这是常见做法。程序 3.4 测试你的两个新方法。

### 程序 3.4

Click here to view code image

```
// Program to access instance variables - cont'd

#import <Foundation/Foundation.h>

// ---- @interface section ----

@interface Fraction: NSObject
-(void) print;
```




-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
-(int) numerator;
-(int) denominator;

@end

//---- @implementation section ----

@implementation Fraction
{
int numerator;
int denominator;
}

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

//---- program section ----

int main (int argc, char * argv[])
{
@autoreleasepool {
Fraction *myFraction = [[Fraction alloc] init];

// Set fraction to 1/3

[myFraction setNumerator: 1];
[myFraction setDenominator: 3];

// Display the fraction using our two new methods

NSLog (@"The value of myFraction is: %i/%i",
[myFraction numerator], [myFraction denominator]);
}

return 0;

### 程序 3.4 输出

点击此处查看代码图像

```
The value of myFraction is 1/3
```

这条 NSLog 语句显示了向 myFraction 发送两条消息的结果：第一条用于获取其分子的值，第二条用于获取其分母的值：

点击此处查看代码图像

```
NSLog(@"The value of myFraction is: %i/%i",
      [myFraction numerator], [myFraction denominator]);
```

因此，在第一条消息调用中，分子消息被发送给 Fraction 对象 myFraction。在该方法中，代码返回该分数的分子实例变量的值。请记住，方法执行时的上下文是消息的接收对象。因此，当 numerator 方法访问并返回分子实例变量的值时，访问并返回的是 myFraction 的分子。返回的整数值随后被传递给 NSLog 以进行显示。

对于第二条消息调用，会调用 denominator 方法来访问并返回 myFraction 的分母的值，然后将其传递给 NSLog 以进行显示。

顺便说一句，用于设置实例变量值的方法通常统称为 setter，而用于检索实例变量值的方法称为 getter。对于 Fraction 类，setNumerator: 和 setDenominator: 是 setter，而 numerator 和 denominator 是 getter。统称为 setter 和 getter 的方法也被称为访问器方法。

请确保您理解 setter 和 getter 之间的区别。setter 不返回值，因为其目的是接受一个参数，并将相应的实例变量设置为该参数的值。在这种情况下，不需要返回值。这就是 setter 的目的：设置实例变量的值，因此 setter 通常不返回值。相比之下，getter 的目的是“获取”存储在对象中的实例变量的值，并将其发送回程序。为此，getter 必须使用 return 语句返回实例变量的值。

再次强调，您无法直接从类外部设置或获取实例变量的值，而必须编写 setter 和 getter 方法来完成此操作，这是数据封装的原则。因此，您必须使用方法来访问这些通常对“外部世界”隐藏的数据。这为实例变量提供了一条集中访问路径，并防止其他代码间接更改这些值，否则会使您的程序更难以跟踪、调试和修改。

我们还应指出，名为 new 的方法结合了 alloc 和 init 的操作。因此，也可以使用以下行来分配和初始化一个新的 Fraction：

点击此处查看代码图像

```
Fraction *myFraction = [Fraction new];
```

通常，使用两步分配和初始化方法更好，以便您在概念上理解正在发生两个不同的事件：您首先创建一个新对象，然后对其进行初始化。

## 总结

现在您知道如何定义自己的类、创建该类的对象或实例，并向这些对象发送消息。我们将在后续章节中回到 `Fraction` 类。您将学习如何向方法传递多个参数、如何将类定义分割到单独的文件中，以及如何使用继承和动态绑定等关键概念。但是，现在是时候了解更多关于 Objective-C 中数据类型和编写表达式的内容了。首先，尝试以下练习来测试您对本章重要要点的理解。

## 练习

- 1. 以下哪些是无效的名称？为什么？

点击此处查看代码图像

| Int | playNextSong | 6_05 |
| --- | --- | --- |
| _calloc | Xx | alphaBetaRoutine |
| clearScreen | 1312 | z |
| ReInitialize | _ | A$ |

- 2. 基于本章中汽车的示例，想想您每天使用的一个对象。为该对象确定一个类，并编写您与该对象进行的五个操作。

- 3. 鉴于练习 2 中的列表，使用以下语法将您的列表重写为此格式：

```
[instance method];
```

- 4. 想象您除了汽车外还拥有一艘船和一辆摩托车。列出您与每个对象执行的操作。这些操作之间有任何重叠吗？

- 5. 基于问题 4，想象您有一个名为 `Vehicle` 的类和一个名为 `myVehicle` 的对象，它可能是 `Car`、`Motorcycle` 或 `Boat`。假设您编写了以下内容：

```
[myVehicle prep];
[myVehicle getGas];
[myVehicle service];
```

您是否看到能够将操作应用于可能来自多个类之一的对象的任何优势？

- 6. 在 C 等过程式语言中，您会先考虑操作，然后编写代码在各种对象上执行该操作。参考汽车示例，您可能会在 C 中编写一个过程来清洗车辆，然后在该过程中编写代码来处理清洗汽车、清洗船只、清洗摩托车等等。如果您采用这种方法，然后想要添加新的车辆类型（参见上一个练习），您是否看到使用这种过程式方法相对于面向对象方法的任何优势或劣势？

- 7. 定义一个名为 XYPoint 的类，用于存储笛卡尔坐标 (x, y)，其中 x 和 y 为整数。定义方法来单独设置点的 x 和 y 坐标并检索它们的值。编写一个 Objective-C 程序来实现您的新类并对其进行测试。

# 4. 数据类型和表达式

在本章中，我们将查看基本数据类型，并描述在 Objective-C 中形成算术表达式的一些基本规则。

### 数据类型和常量

您已经遇到过 Objective-C 基本数据类型 `int` 了。如您所记得，声明为 `int` 类型的变量只能用于包含整数值——即不包含小数位的值。

Objective-C 编程语言提供了另外三种基本数据类型：`float`、`double` 和 `char`。声明为 `float` 类型的变量可用于存储浮点数（包含小数位的值）。`double` 类型与 `float` 类型相同，通常范围大约是两倍。`char` 数据类型可用于存储单个字符，例如字母 `a`、数字 `6` 或分号（稍后将详细介绍）。

在 Objective-C 中，任何数字常量、单个字符或字符串都称为 _常量_。例如，数字 `58` 表示一个常量整数值。字符串 `@"Programming in Objective-C is fun."` 是常量字符串对象的示例。表达式 `@5` 是常量数值对象的示例，您将在第 15 章“数字、字符串和集合”中了解这一点。

### 类型 int

整数常量由一个或多个数字组成。序列前的负号表示该值为负数。值 `158`、`-10` 和 `0` 都是整数常量的有效示例。数字之间不允许有嵌入空格，且不能使用逗号。（因此，值 `12,000` 不是有效的整数常量，必须写为 `12000`。）

每个值（无论是字符、整数还是浮点数）都有一个关联的 _值范围_。这个范围与分配用于存储特定类型数据的存储量有关。通常，该语言并未定义该量；它通常取决于您运行的计算机，因此称为 _实现相关_ 或 _机器相关_。例如，整数变量在您的计算机上可能占用 32 位，或者可能存储在 64 位中。如果使用 64 位，则可以在整数变量中存储比使用 32 位大得多的数字。

### 类型 float

您可以使用声明为 `float` 类型的变量来存储包含小数位的值。浮点常量由小数点的存在来区分。值 `3.`、`125.8` 和 `-0.0001` 都是浮点常量的有效示例。要显示浮点值，可以使用 `NSLog` 转换字符 `%f` 或 `%g`。

浮点常量也可以用所谓的 _科学计数法_ 表示。值 `1.7e4` 是使用此表示法表示的浮点值，代表 `1.7 x 104` 的值。如前所述，`double` 类型与 `float` 类型相同，只是范围大约是两倍。




## 类型 char

可以使用 char 变量来存储单个字符。字符常量是通过将字符用一对单引号括起来形成的。所以 'a'、';' 和 '0' 都是字符常量的有效示例。第一个常量表示字母 a，第二个是分号，第三个是字符零——它与数字零不同。不要将字符常量（用单引号括起来的单个字符）与 C 风格字符串（用双引号括起来的任意数量字符）混淆。如前一章所述，以 @ 字符开头并用一对双引号括起来的字符串是一个 NSString 字符串对象。

字符常量 '\n'（即换行符）是一个有效的字符常量，尽管它看似与前面引用的规则相矛盾。这样做的原因是反斜杠字符被识别为特殊字符。换句话说，Objective-C 编译器将字符 '\n' 视为单个字符，尽管它实际上由两个字符组成。其他特殊字符均以反斜杠字符开头。格式字符 %c 可用于 NSLog 调用中以显示 char 变量的值。

## 程序 4.1

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int    integerVar = 100;
        float  floatingVar = 331.79;
        double doubleVar = 8.44e+11;
        char   charVar = 'W';

        NSLog (@"integerVar = %i", integerVar);
        NSLog (@"floatingVar = %f", floatingVar);
        NSLog (@"doubleVar = %e", doubleVar);
        NSLog (@"doubleVar = %g", doubleVar);
        NSLog (@"charVar = %c", charVar);

        return 0;
    }
}
```

## 程序 4.1 输出

```
integerVar = 100
floatingVar = 331.790009
doubleVar = 8.440000e+11
doubleVar = 8.44e+11
charVar = W
```

在程序输出的第二行中，请注意，分配给 floatingVar 的值 331.79 实际上显示为 331.790009。这种不准确的原因在于计算机内部表示数字的特殊方式。你在计算器上处理数字时很可能遇到过同类不准确的情况。如果在计算器上用 1 除以 3，你会得到结果 .33333333，末尾可能还会附加一些 3。这一串 3 是计算器对三分之一的近似值。理论上，应该有无限多个 3。但计算器只能容纳有限的位数，因此机器存在固有的不准确性。此处也适用同类不准确性：某些浮点值无法在计算机内存中精确表示。

## 限定符：long、long long、short、unsigned 和 signed

如果将限定符 long 直接放在 int 声明之前，则在某些计算机系统上，声明的整数变量具有扩展范围。long int 声明的示例可能如下：

```
long int factorial;
```

这将变量 factorial 声明为长整型变量。与 float 和 double 类似，long 变量的特定范围取决于你的特定计算机系统。

要使用 NSLog 显示 long int 的值，字母 l 用作整数格式字符前的修饰符。这意味着可以使用格式字符 %li 以十进制格式显示 long int 的值。

你也可以定义 long long int 变量，甚至 long double 变量来存储范围更大的浮点数。

当将限定符 short 放在 int 声明前面时，它告诉 Objective-C 编译器，正在声明的特定变量用于存储相当小的整数值。使用 short 变量的主要动机是节省内存空间，当程序需要大量内存且可用内存有限时，这可能是一个问题。

可以放在 int 变量前面的最后一个限定符用于整数变量仅存储正数的情况。以下向编译器声明变量 counter 仅用于包含正值：

```
unsigned int counter;
```

将整数变量的使用限制为仅存储正整数，扩展了整数变量的范围。

## 类型 id

id 数据类型用于存储任何类型的对象。从某种意义上说，它是一种通用对象类型。例如，此行将 graphicObject 声明为 id 类型的变量：

```
id graphicObject;
```

方法可以声明为返回 id 类型的值，如下所示：

```
-(id) newObject: (int) type;
```

这声明了一个名为 newObject 的实例方法，它接受一个名为 type 的单个整数参数并返回 id 类型的值。

id 数据类型是本书中经常使用的重要数据类型。此处顺便提及它，以确保内容完整。id 类型是 Objective-C 中称为多态性和动态绑定的非常重要特性的基础，第 9 章“多态性、动态类型和动态绑定”对此进行了广泛讨论。

表 4.1 总结了基本数据类型和限定符。

| 类型 | 常量示例 | NSLog 字符 |
|---|---|---|
| char | 'a', '\n' | %c |
| short int | – | %hi, %hx, %ho |
| unsigned short int | – | %hu, %hx, %ho |
| int | 12, -97, 0xFFE0, 0177 | %i, %x, %o |
| unsigned int | 12u, 100U, 0XFFu | %u, %x, %o |
| long int | 12L, -2001, 0xfffffL | %li, %lx, %lo |
| unsigned long int | 12UL, 100ul, 0xffeeUL | %lu, %lx, %lo |
| long long int | 0xe5e5e5e5LL, 500ll | %lli, %llx, %llo |
| unsigned long long int | 12ull, 0xffeeULL | %llu, %llx, %llo |
| float | 12.34f, 3.1e-5f, 0x1.5p10, 0x1P-1 | %f, %e, %g, %a |
| double | 12.34, 3.1e-5, 0x.1p3 | %f, %e, %g, %a |
| long double | 12.34L, 3.1e-5l | %Lf, %Le, %Lg |
| id | nil | %p |

表 4.1 基本数据类型

### 注意

在表中，整数常量前的前导零表示该常量采用八进制（基数 8）表示法，而前导 0x（或 0X）表示它采用十六进制（基数 16）表示法。写作 0x.1p3 的数表示十六进制浮点常量。不必担心这些格式；它们在此表中仅作完整性总结。此外，后缀 f、l (L)、u (U) 和 ll (LL) 也可用于显式将常量表示为 float、long、unsigned 和 long long。

## 算术表达式

在 Objective-C 中，与几乎所有编程语言一样，加号 (+) 用于相加两个值，减号 (–) 用于相减两个值，星号 (*) 用于相乘两个值，斜杠 (/) 用于相除两个值。这些运算符称为二元算术运算符，因为它们作用于两个值或项。

## 运算符优先级

你已经看到如何在 Objective-C 中执行诸如加法之类的简单操作。以下程序进一步说明了减法、乘法和除法的操作。程序中执行的最后两个操作引入了这样一个概念：一个运算符可以比另一个运算符具有更高的优先级。事实上，Objective-C 中的每个运算符都有关联的优先级。

此优先级用于确定具有多个运算符的表达式如何求值：优先级较高的运算符首先求值。包含相同优先级运算符的表达式要么从左到右，要么从右到左求值，具体取决于运算符。这称为运算符的*结合性*属性。

## 程序 4.2

单击此处查看代码图像

```
// Illustrate the use of various arithmetic operators

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int a = 100;
        int b = 2;
        int c = 25;
        int d = 4;
        int result;

        result = a - b;    // subtraction
        NSLog (@"a - b = %i", result);

        result = b * c;    // multiplication
        NSLog (@"b * c = %i", result);

        result = a / c;    // division
        NSLog (@"a / c = %i", result);

        result = a + b * c;    // precedence
        NSLog (@"a + b * c = %i", result);

        NSLog (@"a * b + c * d = %i", a * b + c * d);
    }
    return 0;
}
```

## 程序 4.2 输出

```
a - b = 98
b * c = 50
a / c = 4
a + b * c = 150
a * b + c * d = 300
```





在声明整数变量 a、b、c、d 和 result 之后，程序将 a 减去 b 的结果赋值给 result，然后通过适当的 NSLog 调用显示其值。

下一条语句的作用是将 b 的值乘以 c 的值，并将乘积存储在 result 中：

```
result = b * c;
```

乘法的结果随后使用你现在应该已经熟悉的 NSLog 调用显示出来。

下一条程序语句引入了除法运算符，即斜杠。NSLog 语句显示将 100 除以 25 得到的结果 4，紧随 a 除以 c 的除法操作之后。

尝试将整数除以零会导致在尝试除法时发生异常终止或异常。即使程序没有异常终止，此类除法得到的结果也将毫无意义。在第 6 章“决策制定”中，你将看到如何在执行除法操作之前检查除以零的情况。如果确定除数为零，可以采取适当措施并避免执行除法操作。

该表达式不会产生 2550（102 x 25）的结果；相反，相应的 NSLog 语句显示的结果为 150：

```
a + b * c
```

这是因为 Objective-C 像大多数其他编程语言一样，有关于表达式中多个操作或项的求值顺序的规则。表达式的求值通常从左到右进行。但是，乘法和除法运算优先于加法和减法运算。因此，系统按以下方式对表达式

```
a + b * c
```

进行求值：

```
a + (b * c)
```

（这与应用基本代数规则时对该表达式的求值方式相同。）

如果要更改表达式内项的求值顺序，可以使用括号。事实上，之前列出的表达式是一个完全有效的 Objective-C 表达式。因此，以下语句本可以替换为程序 4.2 中的语句以达到相同的结果：

```
result = a + (b * c);
```

但是，如果改用此表达式，则赋值给 result 的值将是 2550：

```
result = (a + b) * c;
```

这是因为在乘以 c 的值（25）之前，a 的值（100）会先与 b 的值（2）相加。括号也可以嵌套，在这种情况下，表达式的求值从最内层的一组括号开始向外进行。只需确保闭合括号的数量与打开括号的数量相同即可。

从程序 4.2 的最后一条语句可以看出，将表达式作为参数传递给 `NSLog` 是完全有效的，无需先将表达式求值结果赋值给变量。表达式

```
a * b + c * d
```

根据之前所述的规则，其求值为

```
(a * b) + (c * d)
```

或

```
(100 * 2) + (25 * 4)
```

结果 300 将传递给 `NSLog` 例程。

## 整数算术与一元减运算符

程序 4.3 加强了我们刚才讨论的内容，并介绍了整数算术的概念。

### 程序 4.3

单击此处查看代码图像

```
// More arithmetic expressions

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int a = 25;
        int b = 2;
        float c = 25.0;
        float d = 2.0;

        NSLog (@"%i + a / 5 * b = %i", 6 + a / 5 * b);
        NSLog (@"%i * b = %i", a / b * b);
        NSLog (@"%f / d * d = %f", c / d * d);
        NSLog (@"%i - a = %i", -a);
    }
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

我们在前三条语句中在 `int` 与 `a`、`b` 和 `result` 的声明之间插入了额外的空格，以对齐每个变量的声明。这有助于使程序更易读。你可能还注意到，在迄今为止展示的每个程序中，每个运算符周围都放置了空格。这也不是必需的，仅出于美观原因而做。一般来说，你可以在允许单个空格的几乎任何位置添加额外的空格。如果生成的程序更易读，多按几次空格键将是值得的。

程序 4.3 中第一个 NSLog 调用中的表达式加强了运算符优先级的概念。此表达式的求值过程如下：

- 1. 因为除法优先级高于加法，所以先将 a 的值（25）除以 5。这给出中间结果 5。
- 2. 因为乘法优先级也高于加法，所以接下来将中间结果 5 乘以 2（即 b 的值），得到新的中间结果 10。
- 3. 最后，执行 6 和 10 的加法，得到最终结果 16。

第二个 NSLog 语句引入了一个新的变化。你可能会期望将 a 除以 b 然后再乘以 b 会返回 a 的值（已设置为 25）。但情况似乎并非如此，输出显示为 24。计算机在过程中丢失了一位吗？非常不可能。事实是，此表达式使用整数算术进行了求值。

如果回头看变量 a 和 b 的声明，你会回忆起两者都声明为 int 类型。每当表达式中要求求值的项由两个整数组成时，Objective-C 系统就会使用整数算术执行操作。在这种情况下，数字的所有小数部分都会丢失。因此，当 a 的值除以 b 的值，或 25 除以 2 时，你得到的中间结果是 12，而不是你可能期望的 12.5。将此中间结果乘以 2 得到最终结果 24，从而解释了“丢失”的数字。

如你从程序 4.3 中倒数第二个 NSLog 语句所见，如果使用浮点值而不是整数执行相同的操作，你将得到预期的结果。

是使用 float 变量还是 int 变量，应基于变量的预定用途来决定。如果不需要任何小数位，请使用整数变量。生成的程序将更高效；也就是说，它在许多计算机上执行速度更快。但是，如果需要小数位精度，选择就很明确。你随后必须回答的唯一问题是使用 float 还是 double。这个问题的答案取决于你正在处理的数字所需的精度，以及它们的数量级。

在最后一个 NSLog 语句中，变量 a 的值通过使用一元减运算符进行取反。一元运算符是作用于单个值的运算符，与作用于两个值的二元运算符相对。减号实际上有双重作用：作为二元运算符，它用于减去两个值；作为一元运算符，它用于对值取反。

一元减运算符的优先级高于所有其他算术运算符，除了优先级相同的一元加运算符（+）。因此，以下表达式会导致 -a 与 b 相乘：

```
c = -a * b;
```

## 取模运算符

本章将介绍的最后一个算术运算符是取模运算符，用百分号（%）表示。尝试通过分析程序 4.4 的输出来确定此运算符的工作原理。

### 程序 4.4

单击此处查看代码图像

```
// The modulus operator

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int a = 25, b = 5, c = 10, d = 7;

        NSLog (@"a %% b = %i", a % b);
        NSLog (@"a %% c = %i", a % c);
        NSLog (@"a %% d = %i", a % d);
        NSLog (@"a / d * d + a %% d = %i", a / d * d + a % d);
    }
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

请注意 main 内部定义并初始化变量 a、b、c 和 d 的单条语句。

如你所知，NSLog 使用紧跟在百分号后面的字符来确定如何打印其下一个参数。但是，如果紧随其后的是另一个百分号，NSLog 例程会将其视为你确实打算显示百分号的指示，并在程序输出的适当位置插入一个。

如果你得出结论，取模运算符 % 的功能是给出第一个值除以第二个值的余数，那么你是正确的。在第一个示例中，25 除以 5 的余数是 0。如果将 25 除以 10，余数将是 5，如第二行输出所示。将 25 除以 7 给出余数 4，如第三行输出所示。

让我们现在将注意力转向最后一条语句中求值的最后一个算术表达式。你会回忆起，Objective-C 中两个整数值之间的任何操作都使用整数算术执行。因此，两个整数值相除产生的任何余数都会被简单地丢弃。如表达式 a / d 所示，将 25 除以 7 得到中间结果 3。将此值乘以 d 的值（7）产生中间结果 21。最后，加上 a 除以 d 的余数，如表达式 a % d 所示，得到最终结果 25。这个值与变量 a 的值相同并非巧合。一般来说，这个表达式始终等于 a 的值，当然，前提是 a 和 b 都是整数值：

```
a / b * b + a % b
```





事实上，取模运算符 % 仅定义用于整数值。

就优先级而言，取模运算符与乘法和除法运算符具有相同的优先级。这当然意味着，诸如下面这样的表达式

```
table + value % TABLE_SIZE
```

将被求值为

```
table + (value % TABLE_SIZE)
```

## 整数和浮点数转换

要有效地开发 Objective-C 程序，你必须了解 Objective-C 中用于浮点值和整数值隐式转换的规则。程序 4.5 演示了数值数据类型之间的一些简单转换。

### 程序 4.5

![](img/5c938370611bc26a999128688b854a97_77_0.png)

// Basic conversions in Objective-C

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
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
    }
    return 0;
}

### 程序 4.5 输出

![](img/5c938370611bc26a999128688b854a97_77_1.png)

```
123.125000 assigned to an int produces 123
-150 assigned to a float produces -150.000000
-150 divided by 100 produces -1.000000
-150 divided by 100.0 produces -1.500000
(float) -150 divided by 100 produces -1.500000
```

在 Objective-C 中，每当将浮点值赋给整数变量时，数字的小数部分都会被截断。因此，在前面的程序中，当 f1 的值赋给 i1 时，数字 123.125 被截断，这意味着只有其整数部分（即 123）被存储在 i1 中。程序输出的第一行验证了这一点。

将整数变量赋给浮点变量不会改变数字的值；系统只是转换该值并将其存储在浮点变量中。程序输出的第二行验证了 i2（-150）的值已被正确转换并存储在浮点变量 f1 中。

程序输出的接下来两行说明了在形成算术表达式时需要记住的两点。第一点与整数运算有关，我们在本章中已经讨论过。每当表达式中的两个操作数都是整数时（这也适用于短整型、无符号整型和长整型），运算都按照整数运算规则进行。因此，除法运算产生的任何小数部分都会被丢弃，即使结果被赋给浮点变量（如我们在程序中所做的那样）。当整数变量 i2 被整数常量 100 除时，系统将除法作为整数除法执行。因此，将 -150 除以 100 的结果（即 -1）是存储在浮点变量 f1 中的值。

前面程序中执行的下一个除法涉及一个整数变量和一个浮点常量。在 Objective-C 中，如果两个值中有任何一个是浮点变量或常量，则两个值之间的任何操作都作为浮点操作执行。因此，当 i2 的值被 100.0 除时，系统将除法视为浮点除法并产生结果 -1.5，该结果被赋给浮点变量 f1。

## 类型转换运算符

你已经看到，在声明和定义方法时，将类型括在一组括号内用于声明返回类型和参数类型。当在表达式中使用时，它起着不同的作用。

程序 4.5 中的最后一个除法操作（如下所示）引入了类型转换运算符：

点击此处查看代码图像

```
f2 = (float) i2 / 100; // type cast operator
```

类型转换运算符的作用是将变量 i2 的值转换为 float 类型，以便对表达式求值。该运算符绝不会永久影响变量 i2 的值；它是一个一元运算符，表现得像其他一元运算符一样。正如表达式 -a 对变量 a 的值没有永久影响一样，表达式 (float) a 也没有。

类型转换运算符的优先级高于所有算术运算符，除了单元减号和单元加号。当然，如果需要，你始终可以在表达式中使用括号来强制按任何所需顺序对项求值。

作为类型转换运算符的另一个示例，表达式

```
(int) 29.55 + (int) 21.99
```

在 Objective-C 中被求值为

```
29 + 21
```

因为将浮点值转换为整数的效果是截断浮点值。

表达式

```
(float) 6 / (float) 4
```

产生结果 1.5，以下表达式也是如此：

```
(float) 6 / 4
```

类型转换运算符常用于将泛型 id 类型的对象强制转换为特定类的对象。例如，以下行将 id 变量 myNumber 的值类型转换为 Fraction 对象：

点击此处查看代码图像

```
id myNumber;
Fraction *myFraction;
...
myFraction = (Fraction *) myNumber;
```

转换的结果被赋给 Fraction 变量 myFraction。

## 赋值运算符

Objective-C 语言允许你使用以下一般格式将算术运算符与赋值运算符组合：

```
op=
```

在此格式中，op 可以是任何算术运算符，包括 +、-、*、/ 或 %。此外，op 还可以是后面讨论的用于移位和掩码的任何位运算符。

考虑以下语句：

```
count += 10;
```

“加等”运算符 += 的效果是将运算符右侧的表达式加到运算符左侧的表达式，并将结果存回运算符左侧的变量。因此，前面的语句等同于以下语句：

```
count = count + 10;
```

以下表达式使用“减等”赋值运算符从 counter 的值中减去 5：

```
counter -= 5
```

它等同于以下表达式：

```
counter = counter - 5
```

这是一个稍微复杂一点的表达式：

```
a /= b + c
```

它将 a 除以等号右侧出现的任何内容（或 b 和 c 的和），并将结果存储在 a 中。加法首先执行，因为加法运算符的优先级高于赋值运算符。事实上，除了逗号运算符之外，所有运算符的优先级都高于赋值运算符，而赋值运算符都具有相同的优先级。

在这种情况下，此表达式与以下表达式相同：

```
a = a / (b + c)
```

使用赋值运算符的动机有三点。第一，程序语句更容易编写，因为运算符左侧出现的内容不必在右侧重复。第二，生成的表达式通常更易读。第三，使用这些运算符可以使程序执行速度更快，因为编译器有时可以生成更少的代码来求值表达式。

## 计算器类

现在是时候定义一个新类了。我们将创建一个 Calculator 类，这是一个简单的四功能计算器，可用于对数字进行加、乘、减和除运算。与普通计算器类似，这个计算器必须跟踪运行总数，通常称为累加器。因此，方法必须允许你将累加器设置为特定值、清除它（或将其设置为零），并在完成时检索其值。程序 4.6 包含新类定义和一个测试程序，供你试用计算器。

### 程序 4.6

点击此处查看代码图像

// Implement a Calculator class

#import <Foundation/Foundation.h>

@interface Calculator: NSObject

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
{
    double accumulator;
}

-(void) setAccumulator: (double) value
{
    accumulator = value;
}



```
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

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Calculator *deskCalc = [[Calculator alloc] init];

        [deskCalc setAccumulator: 100.0];
        [deskCalc add: 200.];
        [deskCalc divide: 15.0];
        [deskCalc subtract: 10.0];
        [deskCalc multiply: 5];
        NSLog (@"The result is %g", [deskCalc accumulator]);

    }
    return 0;
}
```

### 程序 4.6 输出

结果是 50

方法定义本身非常简单直接。`Calculator` 类只有一个实例变量，即一个 `double` 值，用于保存累加器的值。

请注意调用 `multiply` 方法的消息：

```
[deskCalc multiply: 5];
```

方法的参数是整数，但该方法期望一个 `double`。这里不会出现问题，因为传递给方法的数值参数会自动转换为与预期类型匹配的类型。`multiply:` 期望一个 `double`，因此在调用函数时，整数值 5 会自动转换为双精度浮点值。尽管会发生这种自动转换，但在调用方法时提供正确的参数类型是更好的编程实践。

请注意，与 `Fraction` 类不同，在 `Fraction` 类中你可能会处理许多不同的分数，而在程序中你可能只想使用一个 `Calculator` 对象。尽管如此，定义一个新类来简化对该对象的操作仍然是有意义的。某个时候，你可能想要为计算器添加图形前端，以便用户可以实际点击屏幕上的按钮，就像你系统或手机上可能已安装的计算器应用程序一样。

我们将在第 10 章“更多关于变量和数据类型”中详细讨论数据类型转换和位操作。

在接下来的几个练习中，你会发现，定义 `Calculator` 类的另一个好处在于它易于扩展。

## 练习

- 1. 以下哪些是无效常量？为什么？

点击此处查看代码图像

| | | |
| --- | --- | --- |
| 123.456 | 0x10.5 | 0X0G1 |
| 0001 | 0xFFFF | 123L |
| 0xab05 | 0L | -597.25 |
| 123.5e2 | .0001 | +12 |
| 98.6f | 98.70 | 17777s |
| 0996 | -12E-12 | 07777 |
| 1234uL | 1.2Ee-7 | 15,000 |
| 1.234L | 197u | 100U |
| 0XABCDEFL | 0xabcu | +123 |

- 2. 编写一个程序，使用以下公式将 27° 华氏度（F）转换为摄氏度（C）：

```
C = (F - 32) / 1.8
```

请注意，执行此计算不需要定义类。只需求值该表达式即可。

- 3. 你预期以下程序的输出是什么？

点击此处查看代码图像

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        char c, d;

        c = 'd';
        d = c;

        NSLog (@"%d = %c", d);
    }
    return 0;
}
```

- 4. 编写一个程序来计算这里所示的多项式。（要计算指数，只需进行直接乘法；Objective-C 中没有幂运算运算符。）

```
3x^3 - 5x^2 + 6
for x = 2.55
```

- 5. 编写一个程序来计算以下表达式并显示结果。（记住使用指数格式显示结果。）

点击此处查看代码图像

```
(3.31 x 10^-8 + 2.01 x 10^-7) / (7.16 x 10^-6 + 2.01 x 10^-8)
```

- 6. 复数是包含两个分量的数：实部和虚部。如果 a 是实部，b 是虚部，则使用此表示法来表示该数：
a + bi

编写一个 Objective-C 程序，定义一个名为 Complex 的新类。遵循为 Fraction 类建立的范式，为你的新类定义以下方法：

点击此处查看代码图像

```
-(void) setReal: (double) a;
-(void) setImaginary: (double) b;
-(void) print; // display as a + bi
-(double) real;
-(double) imaginary;
```

编写一个测试程序来测试你的新类和方法。

- 7. 假设你正在开发一个用于操作图形对象的例程库。首先定义一个名为 Rectangle 的新类。目前，只需跟踪矩形的宽度和高度。开发方法来设置矩形的宽度和高度，检索这些值，并计算矩形的面积和周长。假设这些矩形对象描述的是整数网格上的矩形，例如计算机屏幕。在这种情况下，假设矩形的宽度和高度是整数值。

以下是 Rectangle 类的 @interface 部分：

点击此处查看代码图像

```
@interface Rectangle: NSObject
-(void) setWidth: (int) w;
-(void) setHeight: (int) h;
-(int) width;
-(int) height;
-(int) area;
-(int) perimeter;
@end
```

编写实现部分和一个测试程序来测试你的新类和方法。

- 8. 程序 4.6 中的 add:、subtract:、multiply: 和 divide: 方法不返回值。修改这些方法，使其在执行计算后返回累加器的值。测试新方法。

- 9. 完成练习 8 后，将以下方法添加到 `Calculator` 类并测试它们：

点击此处查看代码图像

```
- (double) changeSign; // change sign of accumulator
- (double) reciprocal; // 1/accumulator
- (double) xSquared; // accumulator squared
```

- 10. 为程序 4.6 中的 `Calculator` 类添加内存功能。实现以下方法声明并测试它们：

点击此处查看代码图像

```
- (double) memoryClear; // clear memory
- (double) memoryStore; // set memory to accumulator
- (double) memoryRecall; // set accumulator to memory
- (double) memoryAdd: (double) value; // add value into memory
- (double) memorySubtract: (double) value; // subtract value from memory
```

最后两个方法设置累加器并对内存执行指示的操作。让所有方法都返回累加器的值。

# 5. 程序循环

在 Objective-C 中，你可以以多种方式反复执行一段代码。这些循环功能是本章的主题，包括以下内容：

- for 语句
- while 语句
- do 语句

我们从一个简单的例子开始：计数。

如果将 15 颗弹珠排列成三角形，你会得到一个可能类似于图 5.1 的排列。

![](img/5c938370611bc26a999128688b854a97_85_0.png)

图 5.1 三角形排列示例

三角形的第一行包含一颗弹珠，第二行包含两颗弹珠，依此类推。一般来说，形成包含 n 行的三角形所需的弹珠数量将是 1 到 n 的整数之和。这个和被称为三角数。

如果从 1 开始，第四个三角数将是连续整数 1 到 4（1 + 2 + 3 + 4）的和，即 10。

假设你想编写一个程序来计算并显示第八个三角数的值。显然，你可以轻松地在脑海中计算这个数字，但为了论证起见，让我们假设你想用 Objective-C 编写一个程序来执行此任务。程序 5.1 说明了这样的程序。

### 程序 5.1

点击此处查看代码图像

```objectivec
#import <Foundation/Foundation.h>

// Program to calculate the eighth triangular number

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int triangularNumber;

        triangularNumber = 1 + 2 + 3 + 4 + 5 + 6 + 7 + 8;

        NSLog (@"The eighth triangular number is %i", triangularNumber);
    }
    return 0;
}
```

### 程序 5.1 输出

点击此处查看代码图像

第八个三角数是 36

程序 5.1 的技术对于计算相对较小的三角数效果很好，但如果你需要找到第 200 个三角数的值，例如，会发生什么呢？显然，修改程序 5.1 以显式相加 1 到 200 的所有整数将是乏味的。幸运的是，有一种更简单的方法。

计算机的基本属性之一是其重复执行一组语句的能力。这些循环功能使程序员能够开发包含重复过程的简洁程序，否则这些过程可能需要数千甚至数百万个程序语句才能执行。Objective-C 语言包含三个用于程序循环的程序语句。

### for 语句

让我们看看一个使用 for 语句的程序。程序 5.2 的目的是计算第 200 个三角数。看看你能否确定 for 语句的工作原理。

### 程序 5.2

点击此处查看代码图像

```objectivec
// Program to calculate the 200th triangular number
// Introduction of the for statement

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, triangularNumber;

        triangularNumber = 0;

        for ( n = 1; n <= 200; n = n + 1 )
            triangularNumber += n;

        NSLog (@"The 200th triangular number is %i", triangularNumber);
    }

    return 0;
}
```

### 程序 5.2 输出





单击此处查看代码图像

第200个三角数是20100

对程序5.2需要一些解释。计算第200个三角数所采用的方法，实际上与前一程序中计算第8个三角数所用的方法相同：

将1到200的整数相加。

在到达for语句之前，变量triangularNumber被设置为0。一般来说，在程序中使用所有变量之前，需要将它们初始化为某个值（就像你的对象一样）。稍后你将学到，某些类型的变量会被赋予默认初始值，但最好不要依赖此默认值，你仍应自行设置。

for语句使你无需显式编写1到200的每个整数。从某种意义上说，这条语句会为你生成这些数字。

for语句的一般格式如下：

单击此处查看代码图像

```
for ( init_expression; loop_condition; loop_expression )
    program statement
```

括号内的三个表达式（init_expression、loop_condition和loop_expression）为程序循环设置环境。紧随其后的程序语句（当然，以分号结束）可以是任何有效的Objective-C程序语句，并构成循环体。该语句执行的次数由for语句中设置的参数指定。

for语句的第一个组件（标记为init_expression）用于在循环开始前设置初始值。在程序5.2中，for语句的这部分用于将n的初始值设置为1。如你所见，赋值是表达式的一种有效形式。

for语句的第二个组件指定循环继续所需的条件。换句话说，只要该条件满足，循环就会继续。再次参考程序5.2，for语句的loop_condition由以下关系表达式指定：

```
n <= 200
```

该表达式可读作“n小于或等于200”。“小于或等于”运算符（即紧跟在小于字符[<]之后的等号[=]）只是Objective-C编程语言中提供的几个关系运算符之一。这些运算符用于测试特定条件。如果条件满足，测试结果为是（或true）；如果条件不满足，结果为否（或false）。

表5.1列出了Objective-C中可用的所有关系运算符。

## 表5.1 关系运算符

| 运算符 | 含义 | 示例 |
| :--- | :--- | :--- |
| == | 等于 | count == 10 |
| != | 不等于 | flag != DONE |
| < | 小于 | a < b |
| <= | 小于或等于 | low <= high |
| > | 大于 | points > POINT_MAX |
| >= | 大于或等于 | j >= 0 |

关系运算符的优先级低于所有算术运算符。这意味着，例如，像这样的表达式

```
a < b + c
```

将被求值为

```
a < (b + c)
```

这与你预期的一致。如果a的值小于b + c的值，则结果为true；否则为false。

特别要注意“等于”运算符（==），不要将其用法与赋值运算符（=）混淆。表达式

```
a == 2
```

测试a的值是否等于2，而表达式

```
a = 2
```

将数字2赋值给变量a。

选择使用哪个关系运算符取决于所进行的特定测试，在某些情况下也取决于你的个人偏好。例如，关系表达式

```
n <= 200
```

可以等价地表示为

```
n < 201
```

回到前面的示例，构成for循环体的程序语句（triangularNumber += n;）会重复执行，只要关系测试结果为true，或者在此例中，只要n的值小于或等于200。该程序语句的作用是将n的值加到triangularNumber的值上。

当loop_condition不再满足时，程序执行将继续执行for循环后紧随的程序语句。在此程序中，循环终止后，执行将继续执行NSLog语句。

for语句的最后一个组件包含一个表达式，该表达式在每次执行循环体后求值。在程序5.2中，这个loop_expression将1加到n的值上。因此，在n的值被加到triangularNumber的值之后，n的值每次递增1，其取值范围从1到201。

值得注意的是，n达到的最后一个值201不会被加到triangularNumber的值中，因为一旦循环条件不再满足（即n等于201），循环就会立即终止。

总之，for语句的执行过程如下：

- 1. 首先求值初始表达式。该表达式通常将循环内使用的变量（通常称为索引变量）设置为某个初始值（例如0或1）。
- 2. 求值循环条件。如果条件不满足（表达式为false），循环立即终止。执行继续执行循环后紧随的程序语句。
- 3. 执行构成循环体的程序语句。
- 4. 求值循环表达式。该表达式通常用于更改索引变量的值，通常是给其加1或减1。
- 5. 返回步骤2。

请记住，循环条件在进入循环时立即求值，在循环体执行一次之前。还要记住，不要在循环末尾的右括号后加分号，因为这会立即结束循环。

程序5.2在实现其最终目标的过程中实际上会生成前200个三角数，因此生成这些数字的表格可能不错。不过，为了节省空间，让我们假设你只想打印前10个三角数的表格。程序5.3完成此任务。

## 程序5.3

单击此处查看代码图像

```
// Program to generate a table of triangular numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, triangularNumber;

        NSLog (@"TABLE OF TRIANGULAR NUMBERS");
        NSLog (@" n --- from 1 to n");
        NSLog (@"--- --------");

        triangularNumber = 0;

        for ( n = 1; n <= 10; ++n ) {
            triangularNumber += n;
            NSLog (@" %i %i", n, triangularNumber);
        }
    }
    return 0;
}
```

## 程序5.3 输出

单击此处查看代码图像

三角数表

| n | 1到n的和 |
|---|----------------|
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

在程序5.3中，前三个NSLog语句的目的只是提供一个通用标题并标记输出的列。

显示适当的标题后，程序计算前10个三角数。变量n用于计算当前正在计算其1到n之和的数字，变量triangularNumber用于存储三角数n的值。

for语句的执行始于将变量n的值设置为1。如前所述，紧随for语句之后的程序语句构成程序循环体。但是，如果你想重复执行的不仅仅是单个程序语句，而是一组程序语句，该怎么办呢？你可以将所有此类程序语句括在一对花括号中。系统随后将这一组（或块）语句视为单个实体。一般来说，在Objective-C程序中允许单个语句的任何地方，你都可以使用语句块，只要记住将块括在一对花括号中即可。

因此，在程序5.3中，将n加到triangularNumber值中的表达式以及紧随其后的NSLog语句共同构成程序循环体。请特别注意程序语句的缩进方式。乍一看，你可以轻松确定哪些语句属于for循环。还要注意，程序员使用不同的编码风格；有些人更喜欢以这种方式编写循环：

单击此处查看代码图像

```
for ( n = 1; n <= 10; ++n )
{
    triangularNumber += n;
    NSLog (@" %i %i", n, triangularNumber);
}
```

在这里，左花括号放在for语句的下一行。这纯粹是个人喜好问题，对程序没有任何影响。





下一个三角数是通过将 n 的值加到前一个三角数上来简单计算的。第一次遍历 for 循环时，前一个三角数是 0，所以当 n 等于 1 时，triangularNumber 的新值就是 n 的值，即 1。然后显示 n 和 triangularNumber 的值，在格式字符串中插入适当数量的空格，以确保两个变量的值在相应的列标题下对齐。

由于循环体现已执行，接下来会对循环表达式求值。不过，这个 for 语句中的表达式看起来有点奇怪。你肯定是打错了字，本想插入 n = n + 1，而不是这个看起来古怪的表达式：

```
++n
```

但实际上，++n 是一个完全有效的 Objective-C 表达式。它在 Objective-C 编程语言中引入了一个新的（而且相当独特）运算符：递增运算符。双加号（即递增运算符）的功能是给其操作数加 1。在程序中，加 1 是如此常见的操作，以至于专门为此创建了一个特殊运算符。因此，表达式 ++n 等价于表达式 n = n + 1。乍一看，n = n + 1 可能更易读，但你很快就会习惯这个运算符的功能，甚至学会欣赏它的简洁性。

当然，任何提供用于加 1 的递增运算符的编程语言，如果没有相应的用于减 1 的运算符，都不算完整。如你所料，这个运算符的名字是递减运算符；它由双减号表示。因此，Objective-C 中读作

Click here to view code image

```
bean_counter = bean_counter - 1
```

的表达式，可以等价地使用递减运算符表示，如下所示：

```
--bean_counter
```

有些程序员喜欢将 ++ 或 -- 放在变量名后面，如 n++ 或 bean_counter--。在所示的 for 语句示例中，这只是个人偏好的问题。然而，如你在第 13 章“底层 C 语言特性”中将学到的，当运算符用于更复杂的表达式时，其前置或后置性质确实会起作用。

你可能已经注意到，程序 5.3 输出的最后一行没有对齐。你可以通过用以下 NSLog 语句替换程序 5.3 中对应的语句来纠正这个小问题：

Click here to view code image

```
NSLog ("%2i %i", n, triangularNumber);
```

要验证此更改是否解决了问题，以下是修改后的程序（称为程序 5.3A）的输出。

## 程序 5.3A 输出

Click here to view code image

## 三角数表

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

对 NSLog 语句所做的主要更改是包含字段宽度说明。字符 %2i 不仅告诉 NSLog 例程你想在该特定点显示一个整数的值，还告诉它要显示的整数在显示中应至少占用两列。任何通常占用少于两列的整数（即整数 0 到 9）都将显示带前导空格。这称为右对齐。

因此，通过使用 %2i 的字段宽度说明，你保证至少会使用两列来显示 n 的值；你还确保 triangularNumber 的值会对齐。

## 键盘输入

程序 5.2 只计算第 200 个三角数，仅此而已。如果你想计算第 50 个或第 100 个三角数怎么办？在这种情况下，你必须修改程序，使 for 循环执行正确的次数。你还必须修改 NSLog 语句以显示正确的消息。

一个更简单的解决方案可能是让程序以某种方式询问你想要计算哪个三角数。然后，在你给出答案后，程序可以计算所需的三角数。你可以通过使用名为 scanf 的例程来实现这样的解决方案。scanf 例程在概念上与 NSLog 例程相似。NSLog 例程用于显示值，而 scanf 例程的目的是使程序员能够将值键入程序。当然，如果你正在编写使用图形用户界面（UI）的 Objective-C 程序，例如 Cocoa 或 iOS 应用程序，那么你在程序中很可能根本不会使用 NSLog 或 scanf。

程序 5.4 询问用户应该计算哪个三角数，计算该数字，然后显示结果。

## 程序 5.4

Click here to view code image

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, number, triangularNumber;
        NSLog (@"What triangular number do you want?");
        scanf ("%i", &number);

        triangularNumber = 0;

        for ( n = 1; n <= number; ++n )
            triangularNumber += n;

        NSLog (@"Triangular number %i is %i\n", number, triangularNumber);
    }
    return 0;
}
```

在以下程序输出中，用户键入的数字（100）设置为粗体，以便与程序显示的输出区分开。

## 程序 5.4 输出

Click here to view code image

```
What triangular number do you want?
100
Triangular number 100 is 5050
```

根据输出，用户键入了数字 100。然后程序计算了第 100 个三角数，并在终端上显示了结果 5050。例如，用户同样可以轻松地键入数字 10 或 30，如果他想计算那些特定的三角数的话。

程序 5.4 中的第一个 NSLog 语句用于提示用户键入一个数字。当然，提醒用户要输入什么总是件好事。消息打印后，会调用 scanf 例程。传递给 scanf 的第一个参数是格式字符串，它不以 @ 字符开头。与 NSLog 不同，NSLog 的第一个参数始终是一个 NSString 对象，而传递给 scanf 的第一个参数是一个 C 风格字符串。如前所述，C 风格字符串前面没有 @ 字符。

格式字符串告诉 scanf 要从控制台（或终端窗口，如果你使用终端应用程序编译程序）读取哪些类型的值。与 NSLog 一样，%i 字符用于指定整数值。

传递给 scanf 例程的第二个参数指定存储用户键入的值的位置。在这种情况下，变量 number 前面的 & 字符是必要的。我们不是提供变量 number 的值，而是指定我们希望存储输入值的位置。现在不用担心这个。当我们在第 13 章讨论指针时，我们将详细讨论这个字符，它实际上是一个运算符。

根据前面的讨论，你现在可以看到，程序 5.4 中的 scanf 调用指定要读取一个整数值并将其存储到变量 number 中。这个值表示用户想要计算的特定三角数。

在用户键入这个数字（并按下键盘上的 Enter 键以表示数字输入完成）后，程序计算所请求的三角数。这与程序 5.2 的方式相同；唯一的区别是，不再使用 200 作为限制，而是使用 number 作为限制。

> **注意**
> 
> 在带有数字小键盘的键盘上按 Enter 键可能不会导致你输入的数字发送到程序。请改用键盘上的 Return 键。

计算所需的三角数后，将显示结果。程序执行随后完成。

## 嵌套 for 循环

程序 5.4 让用户有灵活性让程序计算任何想要的三角数。但是，假设用户有一组五个要计算的三角数列表呢？在这种情况下，用户可以简单地执行五次程序，每次键入列表中要计算的下一个三角数。

实现相同目标的另一种方法，就学习 Objective-C 而言，是一种更有趣的方法，即让程序来处理这种情况。你可以通过在程序中插入一个循环来重复整个计算系列五次，从而最好地完成此操作。你可以使用 for 语句来设置这样的循环。程序 5.5 及其相关输出说明了这种技术。

## 程序 5.5

Click here to view code image

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, number, triangularNumber, counter;
        for ( counter = 1; counter <= 5; ++counter ) {
            NSLog (@"What triangular number do you want?");
            scanf ("%i", &number);
            triangularNumber = 0;
            for ( n = 1; n <= number; ++n )
                triangularNumber += n;
            NSLog (@"Triangular number %i is %i", number, triangularNumber);
        }
    }
    return 0;
}
```

## 程序 5.5 输出





点击此处查看代码图像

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

该程序由两层 for 语句组成。最外层的 for 语句如下：

点击此处查看代码图像

```
for ( counter = 1; counter <= 5; ++counter )
```

这指定程序循环将被精确执行五次。counter 的值最初设置为 1，并每次加 1，直到它不再小于或等于 5（换句话说，直到它达到 6）。

与之前的程序示例不同，变量 counter 在程序的其他任何地方都没有被使用。它的功能仅作为 for 语句中的循环计数器。尽管如此，因为它是一个变量，你必须在程序中声明它。

程序循环实际上由所有剩余的程序语句组成，如大括号所示。如果你将其概念化为以下方式，你可能更容易理解该程序的运行方式：

点击此处查看代码图像

```
For 5 times
{
   Get the number from the user.
   Calculate the requested triangular number.
   Display the results.
}
```

前文中称为“计算请求的三角数”的循环部分，实际上包括将变量 triangularNumber 的值设置为 0，加上计算三角数的 for 循环。因此，一个 for 语句实际上包含在另一个 for 语句之中。在 Objective-C 中这是完全有效的，嵌套可以继续到任何所需的层级。

在处理更复杂的程序结构（例如嵌套 for 语句）时，正确使用缩进变得更加关键。乍一看，你可以轻松确定哪些语句包含在每个 `for` 语句中。

## for 循环变体

在结束对 `for` 循环的讨论之前，我们应该提及在形成此循环时允许的一些语法变体。在编写 `for` 循环时，你可能会发现你想在循环开始前初始化多个变量，或者你可能希望在每次循环中求值多个表达式。你可以在 `for` 循环的任何字段中包含多个表达式，只要用逗号分隔这些表达式即可。例如，在以下开始的 `for` 语句中

![](img/5c938370611bc26a999128688b854a97_96_0.png)

```
for ( i = 0, j = 0; i < 10; ++i )
...
```

`i` 的值被设置为 `0`，`j` 的值被设置为 `0`，在循环开始前。两个表达式 `i = 0` 和 `j = 0` 彼此之间用逗号分隔，且两个表达式都被视为循环 `init_expression` 字段的一部分。另一个例子是，以下开始的 `for` 循环

![](img/5c938370611bc26a999128688b854a97_96_1.png)

```
for ( i = 0, j = 100; i < 10; ++i, j -= 10 )
...
```

设置了两个索引变量：`i` 和 `j`，在循环开始前分别被初始化为 `0` 和 `100`。每次循环体执行后，`i` 的值加 `1`，`j` 的值减 `10`。

正如你可能需要在 `for` 语句的特定字段中包含多个表达式一样，你也可能需要从语句中省略一个或多个字段。你可以通过简单地省略所需字段并用分号标记其位置来做到这一点。`for` 语句中省略字段的最常见应用是不需要求值任何初始表达式时。在这种情况下，你可以简单地将 `init_expression` 字段留空，只要仍然包含分号即可：

```
for ( ; j != 100; ++j )
...
```

如果 `j` 在进入循环前已被设置为某个初始值，则可能会使用此语句。

省略 `looping_condition` 字段的 `for` 循环实际上设置了一个无限循环——即理论上将永远执行的循环。只要使用其他手段退出循环（例如执行 `return`、`break` 或 `goto` 语句，如本书后面所述），就可以使用此类循环。

你还可以在 `for` 循环内的初始表达式中定义变量。这是使用我们过去定义变量的典型方式完成的。例如，以下可用于设置一个 `for` 循环，其中整数变量 counter 既被定义又被初始化为值 `1`，如下所示：

![](img/5c938370611bc26a999128688b854a97_96_2.png)

```
for ( int counter = 1; counter <= 5; ++counter )
```

变量 `counter` 仅在 `for` 循环执行期间可用（它被称为 `local` 变量），不能在循环外部访问。

最后一个 `for` 循环变体，用于对对象集合执行所谓的 _快速枚举_，将在第 15 章“数字、字符串和集合”中详细描述。

## while 语句

`while` 语句进一步扩展了 Objective-C 语言的循环功能。此常用结构的语法如下：

```
while ( expression )
    program statement
```

括号内指定的 _表达式_ 将被求值。如果 _表达式_ 求值的结果为 true，则紧随其后的 _程序语句_ 将被执行。执行此语句（或语句，如果用大括号括起来）后，_表达式_ 将再次求值。如果求值结果为 true，则 _程序语句_ 将再次执行。此过程将持续，直到 _表达式_ 最终求值为 false，此时循环终止。程序执行随后将继续执行 _程序语句_ 之后的语句。

作为其用法的示例，以下程序设置了一个 `while` 循环，该循环仅从 1 计数到 5。

### 程序 5.6

点击此处查看代码图像

```
// This program introduces the while statement

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int count = 1;

        while ( count <= 5 ) {
            NSLog (@"%i", count);
            ++count;
        }
    }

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

程序最初将 `count` 的值设置为 1；然后 `while` 循环开始执行。因为 `count` 的值小于或等于 5，所以紧随其后的语句将被执行。大括号将 `NSLog` 语句和递增 `count` 的语句都定义为 `while` 循环的主体。从程序的输出中，你可以看到该循环被执行五次，或者直到 `count` 的值达到 5。

你可能从这个程序中意识到，你可以很容易地使用 `for` 语句来完成相同的任务。事实上，`for` 语句始终可以翻译成等效的 `while` 语句，反之亦然。例如，一般的 `for` 语句

点击此处查看代码图像

```
for ( init_expression; loop_condition; loop_expression )
    program statement
```

可以等价地表示为 `while` 语句的形式，如下所示：

```
init_expression;
while ( loop_condition )
{
    program statement
    loop_expression;
}
```

当你熟悉 `while` 语句的使用后，你将更好地了解在什么情况下使用 `while` 语句更合理，以及在什么情况下应该使用 `for` 语句。一般来说，执行预定次数的循环是实现为 `for` 语句的首选候选。此外，如果初始表达式、循环表达式和循环条件都涉及同一个变量，那么 `for` 语句可能是正确的选择。

下一个程序提供了 `while` 语句用法的另一个示例。该程序计算两个整数值的最大公约数。两个整数的最大公约数（此后我们将其缩写为 gcd）是能均匀整除这两个整数的最大整数值。例如，10 和 15 的 gcd 是 5，因为 5 是均匀整除 10 和 15 的最大整数。

可用于求得两个任意整数最大公约数的过程或算法，基于欧几里得在公元前300年左右最初开发的过程。它可以陈述如下：

- 问题：找出两个非负整数 u 和 v 的最大公约数。
- 步骤 1：如果 v 等于 0，则我们完成，且 gcd 等于 u。
- 步骤 2：计算 temp = u % v，u = v，v = temp，并返回步骤 1。

不要担心之前算法的工作细节；只要相信它即可。我们在这里更关注开发一个查找最大公约数的程序，而不是分析算法的工作原理。

在用算法表达查找最大公约数问题的解决方案后，开发计算机程序变得简单得多。对算法步骤的分析表明，只要 v 的值不等于 0，步骤 2 就会重复执行。这一认识导致使用 `while` 语句在 Objective-C 中自然地实现此算法。

程序 5.7 查找用户输入的两个非负整数值的 gcd。





### 程序 5.7

```
// Find the greatest common divisor of two nonnegative integers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        unsigned int u, v, temp;

        NSLog (@"Please type in two nonnegative integers.");
        scanf ("%u%u", &u, &v);

        while ( v != 0 ) {
            temp = u % v;
            u = v;
            v = temp;
        }

        NSLog (@"Their greatest common divisor is %u", u);
    }

    return 0;
}
```

### 程序 5.7 输出

```
Please type in two nonnegative integers.
150 35
Their greatest common divisor is 5
```

### 程序 5.7A 输出（重新运行）

```
Please type in two nonnegative integers.
1026 540
Their greatest common divisor is 54
```

两个整数值被输入并存储在变量 u 和 v 中（使用 %u 格式字符读取无符号整数值）后，程序进入 while 循环来计算它们的最大公约数。退出 while 循环后，u 的值（即 v 和 u 原始值的最大公约数）会随适当的消息一起显示。

你将在第 7 章“类进阶”中再次使用查找最大公约数的算法，届时你将回到处理分数的工作。在那里，你将使用该算法将分数化简为最简形式。

### 程序 5.8

```
// Program to reverse the digits of a number

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number, right_digit;

        NSLog (@"Enter your number.");
        scanf ("%i", &number);

        while ( number != 0 ) {
            right_digit = number % 10;
            NSLog (@"%i", right_digit);
            number /= 10;
        }
    }

    return 0;
}
```

### 程序 5.8 输出

```
Enter your number.
13579
9
7
5
3
1
```

### 注意

使用 NSLog 调用会导致每个数字在输出中单独占一行。熟悉 printf 函数的 C 程序员可以改用该例程，使数字连续显示。

要编写这样的程序，你首先必须想出一个能完成所述任务的算法。分析你自己解决问题的方法通常能得出一个算法。对于反转数字各位的任务，解决方案可以简单地表述为“从右到左依次读取数字的各位”。你可以通过开发一个过程来依次隔离或提取数字的每一位（从最右边的数字开始），让计算机程序依次读取数字的各位。提取的数字随后可以在终端上显示为反转数字的下一位。

你可以通过取整数除以 10 后的余数来提取整数的最右边一位。例如，1234 % 10 得到值 4，即 1234 的最右边一位，也是反转数字的第一位。（请记住，求模运算符给出一个整数除以另一个整数的余数。）如果你先将数字除以 10，并牢记整数除法的工作方式，则可以使用相同的过程来获取数字的下一位。因此，1234 / 10 的结果是 123，而 123 % 10 得到 3，即反转数字的下一位。

你可以继续此过程，直到提取出最后一位。在一般情况下，当最后一次除以 10 的整数除法结果为 0 时，你知道数字的最后一位已被提取。

程序 5.8 提示用户输入一个数字，然后显示该数字从最右边到最左边的各位。

## do 语句

本章迄今讨论的两个循环结构都在循环执行前测试条件。因此，如果条件不满足，循环体可能永远不会被执行。在开发程序时，你有时希望在循环结束时而不是开始时进行测试。Objective-C 语言自然提供了一种特殊的语言结构来处理这种情况，称为 do 语句。该语句的语法如下：

```
do
   program statement
while ( expression );
```

do 语句的执行过程如下：首先执行程序语句。接下来，对括号内的表达式求值。如果求 expression 的结果为真，则循环继续，并再次执行程序语句。只要对 expression 的求值结果继续为真，程序语句就会重复执行。当对 expression 的求值结果为假时，循环终止，程序按正常的顺序方式执行下一条语句。

do 语句只是 while 语句的一种置换，将循环条件放在循环末尾而不是开头。

程序 5.8 使用 while 语句来反转数字的各位。回到该程序，尝试确定如果用户输入的是 0 而不是 13579 会发生什么。while 语句的循环将永远不会被执行，且不会显示任何输出。如果你使用 do 语句而不是 while 语句，则可以确保程序循环至少执行一次，从而保证在所有情况下都显示至少一位数字。程序 5.9 说明了 do 语句的用法。

### 程序 5.9

```
// Program to reverse the digits of a number

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number, right_digit;

        NSLog (@"Enter your number.");
        scanf ("%i", &number);

        do {
            right_digit = number % 10;
            NSLog (@"%i", right_digit);
            number /= 10;
        }
        while ( number != 0 );
    }

    return 0;
}
```

### 程序 5.9 输出

```
Enter your number.
135
5
3
1
```

### 程序 5.9A 输出（重新运行）

```
Enter your number.
0
0
```

从程序输出可以看出，当向程序输入 0 时，程序正确地显示数字 0。

## break 语句

在执行循环时，你有时希望一旦出现某个条件就立即退出循环——例如，你可能检测到错误条件，或在数据列表中找到所需的数据。你可以为此使用 break 语句。执行 break 语句会导致程序立即退出正在执行的循环，无论是 for、while 还是 do 循环。循环中的后续语句将被跳过，循环执行终止。执行将继续执行循环后面的任何语句。

如果在嵌套循环集合中执行 break，则仅终止执行 break 的最内层循环。

break 语句的格式只是关键字 break 后跟一个分号，如下所示：

```
break;
```

## continue 语句

`continue` 语句与 `break` 语句类似，但不会导致循环终止。在执行 `continue` 语句的位置，`continue` 语句之后直到循环结束的任何语句都将被跳过。除此之外，循环执行照常继续。

`continue` 语句最常用于根据某些条件跳过循环内的一组语句，但随后继续执行循环。`continue` 语句的格式如下：

```
continue;
```

在你非常熟悉编写程序循环并优雅地退出循环之前，请不要使用 `break` 或 `continue` 语句。这些语句太容易被滥用，可能导致难以理解的程序。

## 总结

既然你已经熟悉 Objective-C 语言提供的所有基本循环结构，你就准备好学习另一类能让你在程序执行期间做出决策的语言语句了。下一章将详细描述这些决策功能。

## 练习

- 1. 编写一个程序，生成并显示 n 和 n^2 的表格，n 的整数值范围从 1 到 10。请务必打印适当的列标题。

- 2. 对于任何整数值 n，三角数也可以通过以下公式生成：

```
triangularNumber = n (n + 1) / 2
```

例如，第 10 个三角数 55 可以通过将 10 代入前一个公式中的 n 来计算。编写一个程序，使用前一个公式生成三角数表。让程序生成 5 到 50 之间每第五个三角数（即 5、10、15、...、50）。

- 3. 整数 n 的阶乘，写作 n!，是 1 到 n 的连续整数的乘积。例如，5 的阶乘计算如下：

```
5! = 5 x 4 x 3 x 2 x 1 = 120
```

编写一个程序来生成并打印前 10 个阶乘的表格。

- 4. 在字段宽度说明前放置一个减号会导致字段左对齐显示。将以下 NSLog 语句替换为程序 5.3 中对应的语句，运行程序，并比较两个程序产生的输出：

```
NSLog(@"%2i %i", n, triangularNumber);
```




5. 程序 5.5 只允许用户输入五个不同的数字。修改该程序，使用户可以输入要计算的三角数的数量。

6. 在程序 5.2 到 5.5 中，将所有 `for` 语句的使用替换为等效的 `while` 语句。运行每个程序以验证两个版本是否相同。

7. 如果在程序 5.8 中输入一个负数会发生什么？试试看。

8. 编写一个程序，计算整数各位数字之和。例如，数字 2155 的各位数字之和为 2 + 1 + 5 + 5，即 13。程序应接受用户输入的任意整数。

# 6. 做出决策

任何编程语言的一个基本特性是其做出决策的能力。在执行循环语句以确定何时终止循环时，会进行决策。Objective-C 编程语言还提供了几种其他决策构造，本章将介绍这些构造：

- if 语句
- switch 语句
- 条件运算符

### if 语句

Objective-C 编程语言以一种称为 if 语句的语言构造形式提供了通用的决策功能。该语句的一般格式如下所示：

```
if ( expression )
program statement
```

想象一下，你可以将诸如“如果不下雨，那么我将去游泳”这样的语句翻译成 Objective-C 语言。使用前面的 if 语句格式，这在 Objective-C 中可能“写作”如下：

```
if ( it is not raining )
I will go swimming
```

if 语句用于根据指定条件规定程序语句（或语句，如果用大括号括起来）的执行。如果不下雨，我将去游泳。同样，在程序语句中

```
if ( count > MAXIMUM_SONGS )
[playlist maxExceeded];
```

只有当 count 的值大于 MAXIMUM_SONGS 的值时，maxExceeded 消息才会发送到 playlist；否则，它将被忽略。

一个实际的程序示例将有助于加深理解。假设你想编写一个程序，接受从键盘输入的整数，然后显示该整数的绝对值。计算整数绝对值的简单方法是，如果数字小于零，则对其取反。前一句中的“如果小于零”这句话表明程序必须做出决策。可以通过使用 if 语句来影响此决策，如下面的程序所示。

### 程序 6.1

单击此处查看代码图像

```
// Calculate the absolute value of an integer

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
@autoreleasepool {
    int number;
    NSLog (@"Type in your number: ");
    scanf ("%i", &number);
    if ( number < 0 )
        number = -number;
    NSLog (@"The absolute value is %i", number);
}
return 0;
}
```

### 程序 6.1 输出

单击此处查看代码图像

```
Type in your number:
-100
The absolute value is 100
```

### 程序 6.1 输出（重新运行）

单击此处查看代码图像

```
Type in your number:
2000
The absolute value is 2000
```

该程序运行了两次以验证其功能正常。当然，可能希望多运行几次程序以获得更高的信心，以便你知道它确实工作正确，但至少你知道你已经检查了程序决策的两种可能结果。

在向用户显示一条消息并将输入的整数值存储在 number 中后，程序测试 number 的值以查看它是否小于零。如果是，则执行以下程序语句，该语句对 number 的值取反。如果 number 的值不小于零，则会自动跳过此程序语句。（如果它已经是正数，你不想对其取反。）然后程序显示 number 的绝对值，程序执行结束。

让我们看看另一个使用 if 语句的程序。我们将向 Fraction 类添加一个名为 convertToNum 的方法。该方法将提供以实数表示的分数的值。换句话说，它将分子除以分母，并将结果作为双精度值返回。因此，如果你有分数 1/2，你希望该方法返回值 0.5。

此类方法的声明可能如下所示：

```
-(double) convertToNum;
```

这是你编写其定义的方式：

单击此处查看代码图像

```
-(double) convertToNum
{
    return numerator / denominator;
}
```

嗯，不完全是。按此定义，该方法实际上有两个严重问题。你能发现它们吗？

第一个问题与算术转换有关。回想一下，`numerator` 和 `denominator` 都是整数实例变量。那么当你除以两个整数时会发生什么？没错，它是作为整数除法执行的！如果你想转换分数 1/2，前面的代码会给你零！这可以通过在除法发生之前使用类型转换运算符将一个或两个操作数转换为浮点值来轻松纠正：

单击此处查看代码图像

```
(double) numerator / denominator
```

回想一下，该运算符的优先级相对较高，`numerator` 的值会在除法发生之前先转换为 `double`。此外，你不需要转换 `denominator`，因为算术转换规则会为你处理这一点。

该方法的第二个问题是，你应该检查除以零的情况。（你应该始终检查这一点！）调用此方法的人可能无意中忘记设置分数的分母，或者可能将分数的分母设置为零，你不希望程序异常终止。

`convertToNum` 方法的修改版本如下所示：

单击此处查看代码图像

```
-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}
```

我们决定，如果分数的 `denominator` 为零，则返回特殊值 `NAN`（代表 Not A Number）。该符号在名为 `math.h` 的系统头文件中定义，该头文件会自动导入到你的程序中。

让我们在程序 6.2 中使用这个新方法。

### 程序 6.2

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

@interface Fraction: NSObject

-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
- (int) numerator;
- (int) denominator;
- (double) convertToNum;
@end

@implementation Fraction
{
    int numerator;
    int denominator;
}

- (void) print
{
    NSLog (@" %i/%i ", numerator, denominator);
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

- (double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];
        Fraction *bFraction = [[Fraction alloc] init];

        [aFraction setNumerator: 1]; // 1st fraction is 1/4
        [aFraction setDenominator: 4];

        [aFraction print];
        NSLog (@" = ");
        NSLog (@"%g", [aFraction convertToNum]);

        [bFraction print]; // never assigned a value
        NSLog (@" = ");
        NSLog (@"%g", [bFraction convertToNum]);
    }
    return 0;
}
```

### 程序 6.2 输出

```
1/4
=
0.25
0/0
=
nan
```

将 aFraction 设置为 1/4 后，程序使用 convertToNum 方法将分数转换为十进制值。然后该值显示为 0.25。

在第二种情况下，bFraction 的值没有显式设置，因此其分子和分母初始化为零，这是实例变量的默认值。这解释了 print 方法的结果。它还导致 convertToNum 方法内部的 if 语句返回值 NAN，你会注意到 NSLog 实际上将其显示为 nan。

### if-else 构造

如果有人问你某个特定数字是偶数还是奇数，你很可能会通过检查该数字的最后一位来做出判断。如果该数字是 0、2、4、6 或 8，你会很容易地说明该数字是偶数。否则，你会声称该数字是奇数。

计算机确定某个特定数字是偶数还是奇数的更简单方法不是通过检查该数字的最后一位来看它是否是 0、2、4、6 或 8，而是简单地确定该数字是否能被 2 整除。如果是，则该数字是偶数；否则，它是奇数。

你已经看到模运算符 % 是如何用于计算一个整数除以另一个整数的余数的。这使得它成为确定整数是否能被 2 整除的完美运算符。如果除以 2 后的余数为 0，则它是偶数；否则，它是奇数。

现在让我们编写一个程序，确定用户输入的整数值是偶数还是奇数，然后在终端显示适当的消息；请参见程序 6.3。

### 程序 6.3

单击此处查看代码图像

```
// Program to determine if a number is even or odd
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number_to_test, remainder;
        NSLog (@"Enter your number to be tested: ");




```
scanf ("%i", &number_to_test);

remainder = number_to_test % 2;

if ( remainder == 0 )
NSLog (@"The number is even.");

if ( remainder != 0 )
NSLog (@"The number is odd.");
}

return 0;
}
```

### 程序 6.3 输出

点击此处查看代码图像

```
Enter your number to be tested:
2455
The number is odd.
```

### 程序 6.3 输出（重新运行）

点击此处查看代码图像

```
Enter your number to be tested:
1210
The number is even.
```

在输入数字后，计算除以 2 后的余数。第一个 if 语句测试该余数的值，看它是否等于零。如果是，则显示消息 "The number is even."。

第二个 if 语句测试余数是否不等于零，如果是，则显示一条声明该数字为奇数的消息。

每当第一个 if 语句成功时，第二个必须失败，反之亦然。如果你还记得本节开头关于奇偶数的讨论，我们说过如果一个数能被 2 整除，则它是偶数；否则，它是奇数。

编写程序时，这个 "else" 概念非常常用，因此提供了一种特殊结构来处理这种情况。在 Objective-C 中，这称为 if-else，其一般格式如下：

```
if ( expression )
program statement 1
else
program statement 2
```

if-else 实际上只是 if 语句一般格式的扩展。如果表达式求值结果为真，则执行紧随其后的程序语句 1；否则，执行程序语句 2。在任何一种情况下，都会执行程序语句 1 或程序语句 2，但不会两者都执行。

你可以将 if-else 语句融入之前的程序中，用一个 if-else 语句替换两个 if 语句。你将看到这个新的程序结构实际上如何在某种程度上降低程序的复杂性，并提高其可读性。

### 程序 6.4

点击此处查看代码图像

```
// Determine if a number is even or odd (Ver. 2)

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number_to_test, remainder;

        NSLog (@"Enter your number to be tested:" );
        scanf ("%i", &number_to_test);

        remainder = number_to_test % 2;

        if ( remainder == 0 )
            NSLog (@"The number is even.");
        else
            NSLog (@"The number is odd.");
    }

    return 0;
}
```

### 程序 6.4 输出

点击此处查看代码图像

```
Enter your number to be tested:
1234
The number is even.
```

### 程序 6.4 输出（重新运行）

点击此处查看代码图像

```
Enter your number to be tested:
6551
The number is odd.
```

不要忘记，双等号 (==) 是相等性测试，而单等号是赋值运算符。忘记这一点并在 if 语句中意外使用赋值运算符可能会导致很多麻烦。

## 复合关系测试

本章迄今为止你使用的 if 语句在两个数字之间建立了简单的关系测试。程序 6.1 将 number 的值与零进行比较，而程序 6.2 将分数的分母与零进行比较。有时，设置更复杂的测试是可取的，甚至是必要的。例如，假设你想统计考试成绩在 70 到 79 之间（包含 70 和 79）的分数数量。在这种情况下，你希望将成绩值不仅与一个限度进行比较，而是与 70 和 79 两个限度进行比较，以确保它在指定范围内。

Objective-C 语言提供了执行这类复合关系测试所需的机制。复合关系测试只是一个或多个简单关系测试，通过逻辑 AND 或逻辑 OR 运算符连接而成。这些运算符分别由字符对 && 和 ||（两个竖线字符）表示。例如，以下 Objective-C 语句仅在 grade 的值大于或等于 70 且小于或等于 79 时，才会使 grades_70_to_79 的值加 1：

点击此处查看代码图像

```
if ( grade >= 70 && grade <= 79 )
    ++grades_70_to_79;
```

类似地，以下语句会在 index 小于 0 或大于 99 时导致执行 NSLog 语句：

点击此处查看代码图像

```
if ( index < 0 || index > 99 )
    NSLog (@"Error - index out of range") ;
```

复合运算符可用于在 Objective-C 中形成极其复杂的表达式。Objective-C 语言赋予程序员在形成表达式时的最大灵活性，但这种灵活性是程序员经常滥用的一种能力。更简单的表达式几乎总是更易于阅读和调试。

在形成复合关系表达式时，应大量使用括号以帮助表达式的可读性，并避免因为对或表达式中运算符优先级的错误假设而惹上麻烦。（&& 运算符的优先级低于任何算术或关系运算符，但高于 || 运算符。）空格也有助于提高表达式的可读性。在 && 和 || 运算符周围加上额外的空格，可以在视觉上将这些运算符与它们连接的表达式区分开来。

为了在实际程序示例中说明复合关系测试的用法，让我们编写一个程序来测试一年是否为闰年。我们都知道，如果一年能被 4 整除，则它是闰年。然而，你可能没有意识到的是，能被 100 整除的年份不是闰年，除非它也能被 400 整除。

试着思考一下如何为这种条件设置测试。首先，你可以计算年份除以 4、100 和 400 后的余数，并将这些值分别赋给命名适当的变量，例如 rem_4、rem_100 和 rem_400。然后，你可以测试这些余数，以确定是否满足闰年的所需标准。

如果我们重新表述之前对闰年的定义，可以说，如果一年能被 4 整除但不能被 100 整除，或者能被 400 整除，则它是闰年。停下来思考一下这句话，并验证它是否等同于之前陈述的定义。

既然我们已经用这些术语重新表述了定义，将其转换为程序语句就变成了一项相对简单的任务，如下所示：

点击此处查看代码图像

```
if ( rem_4 == 0 && rem_100 != 0 || rem_400 == 0 )
    NSLog (@"It's a leap year.");
```

以下子表达式周围的括号不是必需的：

```
rem_4 == 0 && rem_100 != 0
```

这是因为表达式无论如何都会以这种方式求值：记住 && 的优先级高于 ||。

事实上，在这个特定示例中，以下测试同样有效：

点击此处查看代码图像

```
if ( rem_4 == 0 && ( rem_100 != 0 || rem_400 == 0 ) )
```

如果在测试前添加一些语句来声明变量并使用户能够从终端输入年份，你就会得到一个确定年份是否为闰年的程序，如程序 6.5 所示。

### 程序 6.5

点击此处查看代码图像

```
// This program determines if a year is a leap year

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int year, rem_4, rem_100, rem_400;

        NSLog (@"Enter the year to be tested: ");
        scanf ("%i", &year);

        rem_4 = year % 4;
        rem_100 = year % 100;
        rem_400 = year % 400;

        if ( (rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
            NSLog (@"It's a leap year.");
        else
            NSLog (@"Nope, it's not a leap year.");
    }

    return 0;
}
```

### 程序 6.5 输出





单击此处查看代码图像

```
Enter the year to be tested:
1955
Nope, it's not a leap year.
```

### 程序 6.5 输出（重运行）

单击此处查看代码图像

```
Enter the year to be tested:
2000
It's a leap year.
```

### 程序 6.5 输出（重运行）

单击此处查看代码图像

```
Enter the year to be tested:
1800
Nope, it's not a leap year.
```

前面的示例使用了一个不是闰年的年份，因为它不能被 4 整除（1955），一个是闰年的年份，因为它能被 400 整除（2000），还有一个不是闰年的年份，因为它能被 100 整除但不能被 400 整除（1800）。为了完成测试用例的运行，你还应该尝试一个能被 4 整除但不能被 100 整除的年份。这留作练习由你完成。

我们提到过，Objective-C 在形成表达式方面为程序员提供了极大的灵活性。例如，在前面的程序中，你不必计算中间结果 rem_4、rem_100 和 rem_400；你可以直接在 if 语句内执行计算，如下所示：

单击此处查看代码图像

```
if ( year % 4 == 0 && year % 100 != 0 ) || year % 400 == 0 )
```

使用空格来分隔各个运算符仍然能让前面的表达式保持可读性。如果你决定忽略这一点并删除不必要的括号，你可能会得到如下所示的表达式：

单击此处查看代码图像

```
if(year%4==0&&year%100!=0||year%400==0)
```

这个表达式完全有效，而且信不信由你，它与紧挨着它之前显示的表达式执行结果完全相同。显然，这些额外的空格在很大程度上有助于我们理解复杂表达式。

## 嵌套 if 语句

在讨论 if 语句的一般格式时，我们指出，如果对括号内表达式求值的结果为真，则立即执行其后的语句。这个程序语句本身也可以是另一个 if 语句，这是完全有效的，如下面的语句所示：

[单击此处查看代码图像]()

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
```

如果向 chessGame 发送 isOver 消息返回的值为 NO，则执行以下语句；而该语句本身又是另一个 if 语句。这个 if 语句将 whoseTurn 方法返回的值与 YOU 进行比较。如果两个值相等，则向 chessGame 对象发送 yourMove 消息。因此，只有在游戏未结束且轮到你行动时，才会发送 yourMove 消息。事实上，这个语句也可以使用复合条件进行等效表述，如下所示：

[单击此处查看代码图像]()

```
if ( [chessGame isOver] == NO && [chessGame whoseTurn] == YOU )
    [chessGame yourMove];
```

嵌套 if 语句的一个更实际示例可能涉及向前面的示例添加 else 子句，如下所示：

[单击此处查看代码图像]()

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame myMove];
```

执行此语句的过程与之前描述的相同。但是，如果游戏未结束且不是你的回合，则执行 else 子句。这会向 chessGame 发送 myMove 消息。如果游戏已结束，则跳过随后的整个 if 语句，包括其关联的 else 子句。

请注意，else 子句与测试 whoseTurn 方法返回值的 if 语句相关联，而不是与测试游戏是否结束的 if 语句相关联。一般规则是，else 子句始终与最后一个不包含 else 的 if 语句相关联。

你可以进一步在前面示例的最外层 if 语句中添加一个 else 子句。如果游戏结束，则执行此 else 子句：

[单击此处查看代码图像]()

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame myMove];
else
    [chessGame finish];
```

当然，即使你使用缩进来表明你认为一条语句在 Objective-C 语言中将如何被解释，它也不一定总是与系统实际解释该语句的方式一致。例如，从前面的示例中删除第一个 `else` 子句，将 `not` 导致该语句不按其格式所示被解释：

![](img/5c938370611bc26a999128688b854a97_116_0.png)

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
else
    [chessGame finish];
```

相反，该语句将按以下方式解释：

![](img/5c938370611bc26a999128688b854a97_116_1.png)

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame finish];
```

这是因为 `else` 子句与最后一个未被 `else` 包含的 `if` 相关联。当最内层的 `if` 不包含 else 而外层的 `if` 包含 else 时，你可以使用花括号来强制不同的关联。花括号的作用是结束 `if` 语句。因此，以下语句能达到预期效果：

![](img/5c938370611bc26a999128688b854a97_116_2.png)

```
if ( [chessGame isOver] == NO ) {
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
}
else
    [chessGame finish];
```

## `else if` 构造

你已经看到，当需要针对两个可能条件进行测试时，`else` 语句如何发挥作用：要么数字是偶数，要么是奇数；要么年份是闰年，要么不是。然而，你需要做出的编程决策并非总是如此非黑即白。考虑编写一个程序的任务：如果用户输入的数字小于零，则显示 –1；如果等于零，则显示 0；如果大于零，则显示 1。（这实际上是通常所说的 `sign` 函数的一个实现。）显然，在这种情况下，你必须进行三次测试，以确定输入的数字是负数、零还是正数。简单的 `if-else` 构造无法实现。当然，在这种情况下，你可以始终使用三个独立的 `if` 语句，但这种解决方案并不总是有效，尤其是当测试不是互斥的时候。

你可以通过在 `else` 子句中添加一个 `if` 语句来处理刚才描述的情况。我们提到过，`else` 后面跟随的语句可以是任何有效的 Objective-C 程序语句，那么为什么不能是另一个 `if` 呢？因此，在一般情况下，你可以编写如下内容：

```
if ( expression 1 )
    program statement 1
else
    if ( expression 2 )
        program statement 2
    else
        program statement 3
```

这实际上将 `if` 语句从二值逻辑决策扩展到了三值逻辑决策。你可以继续按照刚才所示的方式向 `else` 子句添加 `if` 语句，从而有效地将决策扩展到 n 值逻辑决策。

前面的构造使用非常频繁，因此通常被称为 `else if` 构造，并且通常与之前所示的格式不同：

```
if ( expression 1 )
    program statement 1
else if ( expression 2 )
    program statement 2
else
    program statement 3
```

后一种格式化方法提高了语句的可读性，并更清楚地表明正在进行三路决策。

下一个程序通过实现前面讨论的 sign 函数，说明了 `else if` 构造的用法。

### 程序 6.6

单击此处查看代码图像

```
// Program to implement the sign function

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number, sign;

        NSLog (@"Please type in a number: ");
        scanf ("%i", &number);

        if ( number < 0 )
            sign = -1;
        else if ( number == 0 )
            sign = 0;
        else              // Must be positive
            sign = 1;

        NSLog (@"Sign = %i", sign);
    }

    return 0;
}
```

### 程序 6.6 输出

```
Please type in a number:
1121
Sign = 1
```





## 程序 6.6 输出（重运行）

```
Please type in a number:
-158
Sign = -1
```

## 程序 6.6 输出（重运行）

```
Please type in a number:
0
Sign = 0
```

如果输入的数字小于零，则 sign 被赋值为 -1；如果输入的数字等于零，则 sign 被赋值为 0；否则，该数字必然大于零，因此 sign 被赋值为 1。

下一个程序分析从终端输入的字符，并将其分类为字母字符（a–z 或 A–Z）、数字（0–9）或特殊字符（其他任何字符）。要从终端读取单个字符，scanf 调用中使用格式字符 %c。

## 程序 6.7

单击此处查看代码图像

```
// This program categorizes a single character
// that is entered from the keyboard

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        char c;

        NSLog (@"Enter a single character:");
        scanf (" %c", &c);

        if ( ( c >= 'a'  && c <= 'z' )  ||  ( c >= 'A'  && c <= 'Z' ) )
            NSLog (@"It's an alphabetic character.");
        else if ( c >= '0'  && c <= '9' )
            NSLog (@"It's a digit.");
        else
            NSLog (@"It's a special character.");
    }
    return 0;
}
```

## 程序 6.7 输出

```
Enter a single character:
&
It's a special character.
```

## 程序 6.7 输出（重运行）

```
Enter a single character:
8
It's a digit.
```

## 程序 6.7 输出（重运行）

```
Enter a single character:
B
It's an alphabetic character.
```

## 注意

如程序示例所示，最好在 scanf 格式字符串的 %c 前加上一个空格（如 " %c"）。这会导致 scanf “跳过”输入中任何所谓的空白字符（例如换行符、回车符、制表符、换进符）。省略该空格可能导致 scanf 读入你不希望的字符。虽然在本示例中这可能不是问题，但在本章处理其他示例（包括练习）时，每当想要读取单个字符，最好牢记这一点。

读取字符后进行的第一个测试用于确定 char 变量 c 是否为字母字符。这是通过测试字符是小写字母还是大写字母来完成的。前者测试由以下表达式完成：

```
( c >= 'a' && c <= 'z' )
```

如果 c 在字符 'a' 到 'z' 的范围内，则该表达式为真；也就是说，如果 c 是小写字母。后者测试由以下表达式完成：

```
( c >= 'A' && c <= 'Z' )
```

如果 c 在字符 'A' 到 'Z' 的范围内，则该表达式为真；也就是说，如果 c 是大写字母。这些测试适用于以称为 ASCII 的格式在机器内部存储字符的计算机系统。

如果变量 c 是字母字符，则第一个 if 测试成功，并显示消息 "It's an alphabetic character."。如果测试失败，则执行 else if 子句。该子句确定字符是否为数字。请注意，此测试将字符 c 与字符 '0' 和 '9' 进行比较，而不是与整数 0 和 9 进行比较。这是因为从终端读入的是字符，而字符 '0' 到 '9' 与数字 0–9 不同。事实上，在 ASCII 中，字符 '0' 在内部实际上表示为数字 48，字符 '1' 表示为数字 49，依此类推。

如果 c 是数字字符，则显示短语 "It's a digit."。否则，如果 c 不是字母也不是数字，则执行最终的 else 子句并在终端显示短语 "It's a special character."。程序执行至此完成。

请注意，尽管此处使用 `scanf` 仅读取单个字符，但输入字符后仍必须按回车键将输入发送到程序。一般来说，每当从终端读取数据时，程序在按下回车键之前都看不到该行上输入的任何数据。

假设在下一个示例中，你想要编写一个允许用户输入以下形式的简单表达式的程序：

```
number operator number
```

该程序将求值表达式并在终端显示结果。你希望识别的运算符是加法、减法、乘法和除法的常规运算符。此处我们使用第 4 章“数据类型和表达式”中程序 4.6 的 `Calculator` 类。每个表达式都将交给计算器进行计算。

以下程序使用包含许多 `else if` 子句的大型 `if` 语句来确定要执行哪个操作。

## 注意

最好使用标准库中名为 `islower` 和 `isupper` 的例程，从而完全避免内部表示问题。为此，请在程序中包含行 `#import <ctype.h>`。但是，我们在此仅出于说明目的才这样做。

## 程序 6.8

单击此处查看代码图像

```
// Program to evaluate simple expressions of the form
//     number operator number

// Implement a Calculator class

#import <Foundation/Foundation.h>

@interface Calculator: NSObject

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
{
    double accumulator;
}

- (void) setAccumulator: (double) value
{
    accumulator = value;
}

- (void) clear
{
    accumulator = 0;
}

- (double) accumulator
{
    return accumulator;
}

- (void) add: (double) value
{
    accumulator += value;
}

- (void) subtract: (double) value
{
    accumulator -= value;
}

- (void) multiply: (double) value
{
    accumulator *= value;
}

- (void) divide: (double) value
{
    accumulator /= value;
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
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
            [deskCalc divide: value2];

        NSLog (@"%.2f", [deskCalc accumulator]);
    }
    return 0;
}
```

## 程序 6.8 输出

```
Type in your expression.
123.5 + 59.3
182.80
```

## 程序 6.8 输出（重运行）

```
Type in your expression.
198.7 / 26
7.64
```

## 程序 6.8 输出（重运行）

```
Type in your expression.
89.3 * 2.5
223.25
```

scanf 调用指定要将三个值读入变量 value1、operator 和 value2。双精度值可以使用 %lf 格式字符读入。这是用于读取变量 value1 的值的格式，该变量是表达式的第一个操作数。

接下来，你读取运算符。因为运算符是字符（'+'、'-'、'*' 或 '/'）而不是数字，所以你将其读入字符变量 operator。%c 格式字符告诉系统从终端读取下一个字符。格式字符串内的空格表示输入中允许任意数量的空格。这使你在输入这些值时可以使用空格将操作数与运算符分开。

读取两个值和运算符后，程序将第一个值存储在计算器的累加器中。接下来，你将 operator 的值与四个允许的运算符进行测试。当正确匹配时，会向计算器发送相应的消息以执行操作。在最后一个 NSLog 中，检索累加器的值以供显示。程序执行至此完成。

此时，有必要就程序的完备性说几句话。尽管前面的程序确实完成了我们着手执行的任务，但该程序并不真正完整，因为它没有考虑用户错误。例如，如果用户错误地将 ? 输入为运算符，会发生什么？程序将直接跳过 if 语句，终端上永远不会出现任何消息来提醒用户他输入的表达式有误。

另一个被忽略的情况是，当用户输入除数为零的除法运算时。到现在为止，你应该知道在 Objective-C 中绝不应尝试将一个数除以零。程序应检查这种情况。





尝试预测程序可能失败或产生不想要结果的方式，然后采取预防措施来应对这种情况，是编写优秀、可靠程序的必要部分。

对程序运行足够数量的测试用例，通常可以指出程序中未考虑某些情况的部分。

但这还不仅如此。

在编写程序时，这必须成为一种自律：始终自问“如果……会怎样？”，并插入必要的程序语句来妥善处理这种情况。

程序 6.8A 是程序 6.8 的修改版本，它考虑了除以零以及输入未知运算符的情况。

## 程序 6.8A

点击此处查看代码图片

```
// Program to evaluate simple expressions of the form
// value operator value

#import <Foundation/Foundation.h>

// Insert interface and implementation sections for
// Calculator class here

int main (int argc, char * argv[])
{
    @autoreleasepool {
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
            if ( value2 == 0.0 )
                NSLog (@"Division by zero.");
            else
                [deskCalc divide: value2];
        else
            NSLog (@"Unknown operator.");

        NSLog (@"%.2f", [deskCalc accumulator]);
    }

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

当输入的运算符是用于除法的斜杠时，会进行另一项测试以确定 `value2` 是否为 0。如果是，则在终端上显示适当的消息；否则，将执行除法操作并显示结果。请仔细注意此处 `if` 语句的嵌套及其关联的 `else` 子句。

程序末尾的 `else` 子句会捕获任何未匹配的情况。因此，任何与所测试的四个字符都不匹配的 `operator` 值都会导致执行此 `else` 子句，从而在终端上显示“未知运算符。”。

处理除以零问题的更好方法是在处理除法的方法内部执行测试。您可以按如下所示修改 `divide:` 方法：

点击此处查看代码图片

```
-(void) divide: (double) value
{
    if (value != 0.0)
        accumulator /= value;
    else {
        NSLog (@"Division by zero.");
        accumulator = NAN;
    }
}
```

如果 `value` 非零，则执行除法；否则，显示消息并将累加器设置为 NAN 值。一般来说，让方法来处理特殊情况，比依赖使用该方法的程序员的机智更好。

## switch 语句

您在上一个程序示例中遇到的这种 if-else 语句链——一个变量的值依次与不同的值进行比较——在程序开发中使用非常普遍，以至于 Objective-C 语言中存在一种专门的程序语句来精确实现此功能。该语句的名称是 `switch` 语句，其一般格式如下：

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

括号内的 `expression` 将依次与值 `value1`、`value2`、...、`valuen` 进行比较，这些值必须是简单常量或常量表达式。如果找到某个 case，其值等于 `expression` 的值，则执行该 case 后面的程序语句。请注意，当包含多个这样的程序语句时，它们 _不_ 必须用大括号括起来。

`break` 语句标志着某个特定 case 的结束，并导致 `switch` 语句的执行终止。请记住在每个 case 的末尾包含 `break` 语句。如果对某个 case 忘记这样做，那么每当执行该 case 时，程序执行将继续进入下一个 case。有时这是有意为之；如果您选择这样做，请务必插入注释以提醒他人您的意图。

名为 `default` 的特殊可选 case 会在 `expression` 的值与任何 case 值都不匹配时执行。这在概念上等同于前一个示例中使用的兜底 `else`。事实上，`switch` 语句的一般形式可以等价地表示为 `if` 语句，如下所示：

[点击此处查看代码图片](link)

```
if ( expression == value1 )
{
    program statement
    program statement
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

牢记前面的代码，您可以将程序 6.8A 中的大型 if 语句转换为等效的 switch 语句，如程序 6.9 所示。

## 程序 6.9

点击此处查看代码图片

```
// Program to evaluate simple expressions of the form
//     value operator value
#import <Foundation/Foundation.h>
// Insert interface and implementation sections for
// Calculator class here
int main (int argc, char * argv[])
{
   @autoreleasepool {
      double value1, value2;
      char operator;
      Calculator *deskCalc = [[Calculator alloc] init];
      NSLog (@"Type in your expression.");
      scanf ("%lf %c %lf", &value1, &operator, &value2);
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
   }
   return 0;
}
```

## 程序 6.9 输出

请输入您的表达式。
178.99 - 326.8
-147.81

读入表达式后，`operator` 的值将依次与每个 case 指定的值进行比较。找到匹配项时，将执行 case 内部包含的语句。`break` 语句随后将执行发送到 `switch` 语句之外，程序执行随之完成。如果没有任何 case 匹配 `operator` 的值，则会执行 `default` case，该 case 显示“未知运算符。”。

前面程序中 `default` case 内的 `break` 语句实际上是不必要的，因为 `switch` 内部此 case 后面没有语句。尽管如此，养成在每个 case 末尾包含 `break` 的良好编程习惯仍然很重要。

编写 `switch` 语句时，请记住，没有两个 case 值可以相同。但是，您可以将多个 case 值与特定的一组程序语句关联起来。只需在要执行的公共语句之前列出多个 case 值（每个 case 值前使用关键字 `case`，后跟冒号）即可。例如，在以下 `switch` 语句中，如果 `operator` 等于星号或小写字母 x，则会执行 `multiply:` 方法：

点击此处查看代码图片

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




## 布尔变量

几乎所有学习编程的人很快都会面临编写一个生成素数表的程序的任务。为了让你回忆一下，正整数 p 是素数，当且仅当它不能被 1 和它本身以外的任何其他整数整除。第一个素数定义为 2。下一个素数是 3，因为它不能被 1 和 3 以外的任何整数整除；而 4 不是素数，因为它能被 2 整除。

生成素数表有多种方法。例如，如果你的任务是生成所有不超过 50 的素数，那么生成此类表最直接（也最简单）的算法就是对每个整数 p，用 2 到 p–1 之间的所有整数去除它。如果其中任何整数能整除 p，那么 p 就不是素数；否则，它就是素数。

## 程序 6.10

点击此处查看代码图像

```
// Program to generate a table of prime numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int  p, d, isPrime;

        for ( p = 2;  p <= 50;  ++p ) {
            isPrime = 1;

            for ( d = 2;  d < p;  ++d )
                if ( p % d == 0 )
                    isPrime = 0;

            if ( isPrime != 0 )
                NSLog (@"%i", p);
        }
    }

    return 0;
}
```

## 程序 6.10 输出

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

关于程序 6.10，有几点值得注意。最外层的 for 语句设置了一个循环，用于遍历整数 2–50。循环变量 p 表示你当前正在测试是否为素数的值。循环中的第一条语句将值 1 赋给变量 isPrime。这个变量的用途稍后就会明确。

第二个循环用于用 2 到 p–1 之间的整数去除 p。在循环内部，会执行一个测试，以查看 p 除以 d 的余数是否为 0。如果是，那么你知道 p 不可能是素数，因为除了 1 和它本身之外的某个整数能整除它。为了表明 p 不再是素数的候选数，变量 isPrime 的值被设置为 0。

当最内层循环执行完毕后，会测试 isPrime 的值。如果它的值不等于 0，则表示没有找到能整除 p 的整数；因此，p 必须是素数，并显示其值。

你可能已经注意到，变量 isPrime 只能取 0 或 1，没有其他值。只要 p 仍然符合素数条件，它的值就是 1。但一旦找到一个能整除它的数，它的值就会被设置为 0，以表明 p 不再满足素数的条件。以这种方式使用的变量通常被称为布尔变量。标志通常只能采用两个不同值中的一个。此外，程序中通常至少会测试一次标志的值，以查看它是开启（true 或 YES）还是关闭（false 或 NO），并根据测试结果采取特定操作。

在 Objective-C 中，标志为真或假的概念最自然地分别翻译为值 1 和 0。因此，在程序 6.10 中，当你在循环内将 isPrime 的值设置为 1 时，你实际上是将其设置为 true，以表示 p “是素数”。在内层 for 循环执行过程中，如果找到一个能整除它的数，isPrime 的值会被设置为 false，以表示 p 不再“是素数”。

值 1 通常用于表示真或开启状态，而 0 用于表示假或关闭状态，这绝非巧合。这种表示方法对应于计算机内部单个比特的概念。当比特开启时，其值为 1；当比特关闭时，其值为 0。然而，在 Objective-C 中，支持这些逻辑值有一个更有说服力的论点。这与 Objective-C 语言处理真和假概念的方式有关。

当我们在本章开始讨论时，我们指出，如果 if 语句中指定的条件满足，则紧随其后的程序语句将被执行。但是，满足究竟意味着什么？在 Objective-C 语言中，满足意味着非零，仅此而已。因此，下面的语句

点击此处查看代码图像

```
if ( 100 )
    NSLog (@"This will always be printed.");
```

会导致执行 NSLog 语句，因为 if 语句中的条件（在这里，仅仅是值 100）是非零的，因此是满足的。

在本章的每个程序中，我们都使用了“非零意味着满足”和“零意味着不满足”的概念。这是因为在 Objective-C 中，每当对关系表达式求值时，如果表达式满足，则其值为 1；如果不满足，则其值为 0。因此，下面语句的求值实际上如下进行：

```
if ( number < 0 )
    number = -number;
```

对关系表达式 number < 0 进行求值。如果条件满足——也就是说，如果 number 小于 0——则表达式的值为 1；否则，其值为 0。

if 语句测试表达式求值的结果。如果结果非零，则执行紧随其后的语句；否则，跳过该语句。

前面的讨论也适用于 for、while 和 do 语句中条件的求值。像下面语句中这样的复合关系表达式的求值也遵循先前概述的过程：

点击此处查看代码图像

```
while ( char != 'e' && count != 80 )
```

如果两个指定的条件都有效，则结果为 1；但如果任一条件无效，则求值结果为 0。然后会检查求值结果。如果结果为 0，while 循环终止；否则，它继续。

回到程序 6.10 和标志的概念，在 Objective-C 中，使用如下表达式测试标志的值是否为真完全是有效的：

```
if ( isPrime )
```

这个表达式等价于以下表达式：

```
if ( isPrime != 0 )
```

要轻松测试标志的值是否为假，你使用逻辑否定运算符 !。在下面的表达式中，逻辑否定运算符用于测试 isPrime 的值是否为假（将此语句读作“如果 not isPrime”）：

```
if ( ! isPrime )
```

一般来说，像下面这样的表达式会对表达式的逻辑值进行否定：

```
! expression
```

因此，如果 expression 为 0，逻辑否定运算符产生 1。如果 expression 求值的结果非零，则否定运算符产生 0。

逻辑否定运算符可以用于轻松翻转标志的值，如下表达式所示：

```
my_move = ! my_move;
```

如你所料，该运算符的优先级与一元减运算符相同，这意味着它的优先级高于所有二元算术运算符和所有关系运算符。要测试变量 x 的值是否不小于变量 y 的值，例如：

```
! ( x < y )
```

需要括号以确保表达式得到正确求值。当然，你也可以将前面的语句等价地表示为：

```
x >= y
```

Objective-C 中有几个内置特性使得使用布尔变量更加容易。一个是特殊类型 BOOL，可用于声明包含真或假值的变量。另一个是内置值 YES 和 NO。在程序中使用这些预定义值可以使它们更易于编写和阅读。请看程序 6.10A，它已重写以利用这些特性。

### 注意

BOOL 类型实际上是通过称为预处理器的机制添加的。

## 程序 6.10A

![](img/5c938370611bc26a999128688b854a97_131_0.png)

// Program to generate a table of prime numbers
// second version using BOOL type and predefined values

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int     p, d;
        BOOL    isPrime;

        for ( p = 2;  p <= 50;  ++p ) {
            isPrime =  YES;

            for ( d = 2;  d < p;  ++d )
                if ( p % d == 0 )
                    isPrime =  NO;

            if ( isPrime == YES )
                NSLog (@"%i ", p);
        }

        return 0;
    }
}

## 程序 6.10A 输出

2
3
5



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

系统库中的许多方法要么返回类型为 `BOOL` 的值，要么接受一个或多个该类型的参数。你将在后文中看到这些示例。

## 条件运算符

也许 Objective-C 语言中最不寻常的运算符是一个称为 *条件* 运算符的运算符。与 Objective-C 中的所有其他运算符（它们要么是一元运算符，要么是二元运算符）不同，条件运算符是一个 *三元* 运算符；也就是说，它接受三个操作数。用于表示此运算符的两个符号是问号（`？`）和冒号（`：`）。第一个操作数放在 `？` 之前，第二个放在 `？` 和 `：` 之间，第三个放在 `：` 之后。

条件表达式的一般格式如下：

点击此处查看代码图像

```
condition ? expression1 : expression2
```

在此语法中，`condition` 是一个表达式，通常是关系表达式，Objective-C 系统在每次遇到条件运算符时都会首先对其求值。如果 `condition` 的求值结果为真（即非零），则求值 `expression1`，其结果即为操作的结果。如果 `condition` 求值为假（即零），则求值 `expression2`，其结果即成为操作的结果。

条件表达式常用于根据某个条件将两个值之一赋给变量。例如，假设你有一个整数变量 `x` 和另一个整数变量 `s`。如果你想在 `x` 小于 0 时将 –1 赋给 `s`，否则将 x² 的值赋给 `s`，可以编写以下语句：

```
s = ( x < 0 ) ? -1 : x * x;
```

执行上述语句时，首先测试条件 `x < 0`。通常会在条件表达式周围加上括号，以帮助提高语句的可读性。不过，这通常不是必需的，因为条件运算符的优先级非常低（实际上，低于所有其他运算符，但赋值运算符和逗号运算符除外）。

如果 `x` 的值小于零，则求值紧随 `？` 之后的表达式。该表达式只是常数整数值 –1，如果 `x` 小于零，则将其赋给变量 `s`。

如果 `x` 的值不小于零，则求值紧随 `：` 之后的表达式并将其赋给 `s`。因此，如果 `x` 大于或等于零，则将 `x * x`（即 x²）的值赋给 `s`。

作为条件运算符的另一个示例，以下语句将 a 和 b 中的最大值赋给变量 max_value：

点击此处查看代码图像

```
max_value = ( a > b ) ? a : b;
```

如果冒号后面的表达式（“else”部分）由另一个条件运算符组成，则可以实现 else if 子句的效果。例如，程序 6.6 中实现的符号函数可以使用两个条件运算符写在一行程序中，如下所示：

点击此处查看代码图像

```
sign = ( number < 0 ) ? -1 : (( number == 0 ) ? 0 : 1);
```

如果 number 小于零，则 sign 被赋值为 -1；如果 number 等于零，则 sign 被赋值为 0；否则，它被赋值为 1。前一个表达式中“else”部分周围的括号实际上是不必要的。这是因为条件运算符从右到左结合，这意味着在单个表达式中多次使用此运算符，例如在

```
e1 ? e2 : e3 ? e4 : e5
```

从右到左分组，因此求值如下：

```
e1 ? e2 : ( e3 ? e4 : e5 )
```

条件表达式不必用于赋值语句的右侧；它们可以在任何可以使用表达式的情况下使用。这意味着你可以使用 NSLog 语句显示变量 number 的符号，而无需先将其赋给变量，如下所示：

点击此处查看代码图像

```
NSLog(@"Sign = %i", ( number < 0 ) ? -1 : ( number == 0 ) ? 0 : 1);
```

Xcode 支持的条件运算符语法的非 ANSI 扩展如下所示：

```
condition ? expression
```

在此语法中，对 condition 求值，如果为真，则操作的值为 condition。如果 condition 为假，则操作的值为 expression。

从逻辑上讲，此语法与以下语法相同：

点击此处查看代码图像

```
condition ? condition : expression
```

但是，在前一种情况下，condition 只会被求值一次，而在后一种情况下，它可能会被求值两次。

以下是如何将 result 的值设置为 index（如果 index 非零），否则设置为 -1：

```
result = index ? -1;
```

在 Objective-C 中编写预处理器宏时，条件运算符非常有用。你可以在第 12 章“预处理器”中详细了解这一点。

## 练习

- 1. 编写一个程序，提示用户输入两个整数值。测试这两个数字以确定第一个是否能被第二个整除，然后在终端显示适当的消息。

- 2. 程序 6.8A 即使输入了无效运算符或尝试除以零，也会显示累加器中的值。修复该问题。

- 3. 修改 Fraction 类的 print 方法，使整数按其本身显示（因此分数 5/1 应该显示为 5）。还要修改该方法，使分子为 0 的分数显示为零。

- 4. 编写一个充当简单打印计算器的程序。程序应允许用户输入以下形式的表达式：

```
number operator
```

程序应识别以下运算符：

```
+ - * / S E
```

S 运算符告诉程序将累加器设置为输入的数字，E 运算符告诉程序执行结束。算术运算在累加器的内容上执行，输入的数字充当第二个操作数。

以下是示例运行，展示程序的工作方式：

点击此处查看代码图像

```
Begin Calculations
10 S           Set Accumulator to 10
= 10.000000    Contents of Accumulator
/ 2            Divide by 2
= 5.000000     Contents of Accumulator
55 -           Subtract 55
- 50.000000
100.25 S       Set Accumulator to 100.25
= 100.250000
4 *            Multiply by 4
= 401.000000
0 E            End of program
= 401.000000
End of Calculations.
```

确保程序检测除以零，并检查未知运算符。使用程序 6.8 中开发的 Calculator 类执行计算。注意：请记住在 scanf 格式字符串中使用空格字符（例如，"%f %c"）以跳过输入中的空白字符。

- 5. 我们开发了程序 5.9 来反转从终端输入的整数的数字。但是，如果输入负数，该程序无法正常工作。找出这种情况下会发生什么，然后修改程序以正确处理负数。也就是说，例如，如果输入数字 -8645，程序的输出应为 5468-。

- 6. 编写一个程序，从终端读取一个整数，提取并以英文显示该整数的每个数字。因此，如果用户输入 932，程序应显示以下内容：

```
nine
three
two
```

（请记住，如果用户只输入 0，则显示零。）注意：这个练习很难！

- 7. 程序 6.10 有几个低效之处。一个低效源于检查偶数。因为任何大于 2 的偶数显然都不是质数，因此程序可以简单地跳过所有偶数作为可能的质数和可能的除数。内部 for 循环也很低效，因为 p 的值始终被 2 到 p-1 的所有 d 值除。如果你在 for 循环的条件中添加对 isPrime 值的测试，可以避免这种低效。这样，你可以设置 for 循环，只要未找到除数且 d 的值小于 p，循环就继续。修改程序 6.10 以包含这两个更改；然后运行程序以验证其操作。





# 7. 关于类的更多内容

在本章中，你将继续学习如何使用类和编写方法。你还将应用上一章学到的一些概念，例如完成程序循环、做出决策以及处理表达式。不过，首先，我们来讨论将程序拆分为多个文件，以便更轻松地处理较大的程序。

### 分离接口和实现文件

是时候习惯将类的声明和定义放在单独的文件中了。

如果你使用 Xcode，请新建一个名为 FractionTest 的项目。将以下程序输入到文件 main.m 中。

### 程序 7.1 主测试程序：main.m

[点击此处查看代码图片](link)

```objective-c
#import "Fraction.h"

int main (int argc, char * argv[])
{
  @autoreleasepool {
    Fraction *myFraction = [[Fraction alloc] init];

    // set fraction to 1/3
    [myFraction setNumerator: 1];
    [myFraction setDenominator: 3];

    // display the fraction
    NSLog (@"The value of myFraction is:");
    [myFraction print];
  }

  return 0;
}
```

请注意，此文件不包含 Fraction 类的定义。但是，它确实导入了一个名为 Fraction.h 的文件。

通常，类声明（即 @interface 部分）放在其自己的文件中，名为 class.h。定义（即包含代码的 @implementation 部分）通常放在同名文件中，使用 .m 扩展名。因此，让我们将 Fraction 类的声明放在文件 Fraction.h 中，定义放在 Fraction.m 中。

在 Xcode 中执行此操作，从“文件”菜单中选择“新建” > “文件”。在左侧窗格中，选择 Cocoa。在右上角窗格中，选择 Objective-C 类。你的窗口应如图 7.1 所示。为新文件选择模板：

- iOS
- Cocoa Touch
- C 和 C++
- 用户界面
- Core Data
- 资源
- 其他
- OS X
- Cocoa
- C 和 C++
- 用户界面
- Core Data
- 资源
- 其他

- Objective-C 类
- Objective-C 类别
- Objective-C 类扩展
- Objective-C 协议
- Objective-C 测试用例类
- Objective-C 类

Objective-C 类

一个带有实现和头文件的 Objective-C 类。

- 取消
- 上一步
- 下一步

图 7.1 Xcode 新建文件菜单

单击“下一步”。输入类名（Fraction），并为“子类”输入 NSObject（见图 7.2）。再次单击“下一步”。

![](img/5c938370611bc26a999128688b854a97_138_0.png)

图 7.2 向项目添加新类

你应该会看到类似图 7.3 所示的表单。你可以保持屏幕上显示的所有设置，然后单击“创建”。

![](img/5c938370611bc26a999128688b854a97_139_0.png)

图 7.3 向项目添加新类

Xcode 已向你的项目添加了两个文件：Fraction.h 和 Fraction.m。图 7.4 显示了这一点。

![](img/5c938370611bc26a999128688b854a97_140_0.png)

图 7.4 Xcode 为新类创建文件

在文件 Fraction.h 中，你现在将为 Fraction 类输入接口部分，如下所示。

### 程序 7.1 接口文件：Fraction.h

[点击此处查看代码图片](link)

```objective-c
// Fraction.h
// FractionTest
//
// Created by Steve Kochan on 10/6/13.
// Copyright (c) 2013 ClassroomM. All rights reserved.
//

#import <Foundation/Foundation.h>

// The Fraction class

@interface Fraction : NSObject

-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
-(int) numerator;
-(int) denominator;
-(double) convertToNum;
@end
```

接口文件告诉编译器（以及其他程序员，你稍后会了解）Fraction 类长什么样：它有六个实例方法：print、setNumerator:、setDenominator:、numerator、denominator 和 convertToNum。前三个方法不返回值，接下来两个返回 int，最后一个返回 double。setNumerator: 和 setDenominator: 方法各接受一个整数参数。

Fraction 类的实现细节应输入到文件 Fraction.m 中。

### 程序 7.1 实现文件：Fraction.m

[点击此处查看代码图片](link)

```objective-c
// Fraction.m
// FractionTest
//
// Created by Steve Kochan on 10/6/13.
// Copyright (c) 2013 ClassroomM. All rights reserved.
//

#import "Fraction.h"

@implementation Fraction
{
    int numerator;
    int denominator;
}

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

```objective-c
#import "Fraction.h"
```

之所以这样做，是因为我们将接口和实现部分分成了两个独立的文件。编译器将独立编译每个文件。当编译器处理包含实现部分的文件（即文件 `Fraction.m`）时，它需要知道类接口部分的信息（例如其方法的名称和参数类型）。通过导入 `.h` 文件，编译器了解你为 `Fraction` 类声明的类和方法，并可以确保两个文件之间的一致性。

另一个需要注意的是，导入的文件用一组双引号括起来，而不是 `<` 和 `>` 字符，就像 `<Foundation/Foundation.h>` 的情况一样。双引号用于 `local` 文件（你创建的文件，而不是系统文件），它们告诉编译器在哪里查找指定的文件。当你使用双引号时，编译器通常首先在项目目录中查找指定的文件，然后在其他位置列表中查找。如果需要，你可以为编译器指定不同的搜索位置。

再次注意，测试程序 `main.m`（在本章开头显示）包含接口文件 `Fraction.h`，而不是实现文件 `Fraction.m`。当你需要在另一个文件中使用类时，接口部分提供了编译器需要知道的关于类的所有信息。实现部分包含方法的实际代码，Xcode 在构建应用程序时会负责将该代码与你编写的任何其他代码一起包含。

可以将接口文件视为包含类的 `public` 信息——即你与类的用户共享的信息。相比之下，实现部分包含 `private` 信息——即实例变量和代码。

### 注意

实际上，代码可能实际存储在其他地方，例如在框架或库中。

现在你已将程序拆分为三个独立的文件。对于小型程序示例来说，这可能看起来是很多工作，但当你开始处理较大的程序并与其他程序员共享类声明时，其有用性将变得明显。

现在你可以像以前一样编译和运行程序：从“产品”菜单中选择“运行”，或单击工具栏上的播放按钮。

如果你从命令行编译程序，请为 Objective-C 编译器提供两个 `.m` 文件名。使用 `clang`，命令行如下所示：

[点击此处查看代码图片](link)

```objective-c
clang -fobjc-arc Fraction.m main.m -o FractionTest
```

这将构建一个名为 FractionTest 的可执行文件。运行程序后的输出如下。

### 程序 7.1 FractionTest 输出

```
The value of myFraction is:
1/3
```

### 合成的访问器方法

从 Objective-C 2.0 开始，你可以让编译器自动生成 setter 和 getter 方法（统称为访问器方法）。到目前为止，我们没有向你展示如何做到这一点，因为你学习如何自己编写这些方法很重要。然而，这是语言提供的一个方便功能，是时候学习如何利用这一特性了。

第一步是在接口部分使用 @property 指令来标识你的属性。这些属性通常与实例变量同名，但不一定。在我们的 Fraction 类中，两个实例变量 numerator 和 denominator 属于此类。以下是添加了新 @property 指令的新接口部分。

[点击此处查看代码图片](link)

```objective-c
@interface Fraction : NSObject

@property int numerator, denominator;

- (void) print;
- (double) convertToNum;
@end
```

请注意，我们不再包含 getter 和 setter 方法的定义：numerator、denominator、setNumerator: 和 setDenominator:。我们将让 Objective-C 编译器自动为我们生成或合成这些方法。如何做到这一点？只需在实现部分使用 @synthesize 指令，如下所示：

[点击此处查看代码图片](link)

```objective-c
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
```


else
    return NAN;
}
@end

使用 @property 指令后，您不再需要在实现部分中声明相应的实例变量。如果您愿意可以声明，但已不再必要；编译器会为您处理。

下面这行代码指示 Objective-C 编译器为两个属性 numerator 和 denominator 各生成一对 getter 和 setter 方法：

![](img/5c938370611bc26a999128688b854a97_144_0.png)

```
@synthesize numerator, denominator;
```

一般来说，如果您有一个名为 x 的属性，在实现部分中包含以下行会导致编译器自动合成名为 x 的 getter 方法和名为 setX: 的 setter 方法：

```
@synthesize x;
```

虽然这在这里可能看起来不是什么大事，但让编译器为您完成这项工作是值得的，因为生成的访问器方法将高效运行，并能在多线程、多机器、多核环境中安全运行。

> **注意**
> 
> 您不需要使用 @synthesize 指令。使用 @property 指令即可。编译器会自动为您生成 setter 和 getter。但是，请注意，如果省略 @synthesize，编译器将生成相应的实例变量，其名称以下划线 (_) 字符作为首字符。

现在请回到程序 7.1，按指示对接口和实现部分进行更改，以便为您合成访问器方法。验证不对 main.m 进行任何更改的情况下，程序仍能输出相同的结果。

## 使用点运算符访问属性

Objective-C 语言允许您使用更方便的语法访问属性。要获取存储在 myFraction 中的 numerator 的值，您可以这样写：

```
[myFraction numerator]
```

这会向 myFraction 对象发送 numerator 消息，从而返回所需的值。您也可以使用点运算符编写以下等效表达式：

```
myFraction.numerator
```

其一般格式如下：

```
instance.property
```

您也可以使用类似的语法来赋值：

```
instance.property = value
```

这等同于编写以下表达式：

```
[instance setProperty: value]
```

在程序 7.1 中，您使用以下两行代码将分数的 numerator 和 denominator 设置为 1/3：

```
[myFraction setNumerator: 1];
[myFraction setDenominator: 3];
```

编写这两行的等效方式如下：

```
myFraction.numerator = 1;
myFraction.denominator = 3;
```

在本文的其余部分，我们将使用这些新特性来合成方法和访问属性。

### 程序 7.2 主测试程序：main.m 展示点运算符的用法

点击此处查看代码图片

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *myFraction = [[Fraction alloc] init];

        // set fraction to 1/3 using the dot operator

        myFraction.numerator = 1;
        myFraction.denominator = 3;

        // display the fraction's numerator and denominator

        NSLog (@"The numerator is %i, and the denominator is %i",
               myFraction.numerator, myFraction.denominator);
    }

    return 0;
}
```

### 程序 7.2 FractionTest 输出

点击此处查看代码图片

```
The numerator is 1, and the denominator is 3
```

值得注意的是，您可以将点运算符与手动编写的方法一起使用，而不仅限于合成的方法。此外，如果您有一个名为 `numerator` 的 getter 方法，即使 numerator 未定义为属性，您仍可以在程序中编写 myFraction.numerator 这样的表达式。

**注意**

根据前面的讨论，请意识到，虽然编写 myFraction.print 这样的语句在语法上是正确的，但这不被视为良好的编程风格。点运算符本意是用于属性；通常用于设置/获取实例变量的值。执行其他工作的方法通常不使用点运算符来调用；传统的带括号的消息表达式是首选语法。

**注意**

如果您合成访问器方法，请不要将属性名称以 new、alloc、copy 或 init 等单词开头。这与编译器对将要合成的相应方法所做的假设有关，详情请参见第 17 章“内存管理和自动引用计数”。

**注意**

如果在程序 7.2 的 Fraction.m 中省略 @synthesize 指令，编译器将自动将底层实例变量分别命名为 _numerator 和 _denominator。在这种情况下，必须修改程序 7.2 的实现部分才能正确运行。

## 方法的多个参数

让我们继续使用 Fraction 类并进行一些扩展。您已定义了六个方法。最好能有一个方法通过单条消息同时设置 numerator 和 denominator。定义带有多个参数的方法非常简单，只需列出每个后续参数并加上冒号即可。这将成为方法名称的一部分。例如，名为 addEntryWithName:andEmail: 的方法接受两个参数，大概是姓名和电子邮件地址。addEntryWithName:andEmail:andPhone: 方法接受三个参数：姓名、电子邮件地址和电话号码。

一个同时设置 numerator 和 denominator 的方法可以命名为 setNumerator:andDenominator:，您可以这样使用它：

点击此处查看代码图片

```
[myFraction setNumerator: 1 andDenominator: 3];
```

这还不错。而且这实际上是方法名称的首选。但我们可以想出一个更易读的方法名称。例如，setTo:over: 怎么样？乍一看可能不太吸引人，但将这条消息与之前的消息进行比较，即将 myFraction 设置为 1/3：

```
[myFraction setTo: 1 over: 3];
```

我认为这读起来稍好一些，但选择权在您。（有些人可能实际上更喜欢第一个名称，因为它明确引用了类中包含的实例变量名称。）同样，选择好的方法名称对于程序可读性很重要。编写实际的消息表达式可以帮助您选择一个好的名称。

让我们使用这个新方法。首先，如程序 7.2 所示，将 `setTo:over:` 的声明添加到接口文件中。

### 程序 7.2 接口文件：Fraction.h

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

// Define the Fraction class
@interface Fraction : NSObject

@property int numerator, denominator;

- (void) print;
- (void) setTo: (int) n over: (int) d;
- (double) convertToNum;

@end
```

接下来，将新方法的定义添加到实现文件中。

### 程序 7.2 实现文件：Fraction.m

点击此处查看代码图片

```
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

新的 setTo:over: 方法只是将其两个整数参数 n 和 d 赋值给分数的相应实例变量 numerator 和 denominator。

这是一个用于试用新方法的测试程序。

### 程序 7.2 测试文件：main.m

点击此处查看代码图片

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];

        [aFraction setTo: 100 over: 200];
        [aFraction print];

        [aFraction setTo: 1 over: 3];
        [aFraction print];
    }

    return 0;
}
```

### 程序 7.2 输出

```
100/200
1/3
```

## 没有参数名称的方法

在创建方法名称时，参数名称实际上是可选的。例如，您可以这样声明方法：

```
-(int) set: (int) n: (int) d;
```

请注意，与之前的示例不同，这里没有为方法的第二个参数命名。该方法名为 set::，两个冒号表示该方法接受两个参数，尽管它们并非都有名称。

要调用 set:: 方法，请使用冒号作为参数分隔符，如下所示：

```
[aFraction set:1 :3];
```

编写新方法时省略参数名称不是良好的编程风格，因为这会使程序更难以理解，并使方法实际参数的目的不够直观。




## 分数运算

让我们继续使用 `Fraction` 类。首先，你编写一个方法，使你能够将一个分数加到另一个分数上。你将该方法命名为 `add:`，并让它接受一个分数作为参数。这是新方法的声明：

```
- (void) add: (Fraction *) f;
```

请注意参数 `f` 的声明：

```
(Fraction *) f
```

这说明 `add:` 方法的参数是对 `Fraction` 类对象的引用。星号是必需的，因此以下声明是不正确的：

```
(Fraction) f
```

你将把一个分数作为参数传递给你的 `add:` 方法，并让该方法将其添加到消息的接收者上；以下消息表达式将 `Fraction` `bFraction` 添加到 `Fraction` `aFraction`：

```
[aFraction add: bFraction];
```

为了快速复习一下数学知识，要相加分数 a/b 和 c/d，你按以下方式进行计算：

![](img/5c938370611bc26a999128688b854a97_149_0.png)

将新方法的这段代码放入 `@implementation` 部分：

点击此处查看代码图片

```
// add a Fraction to the receiver
- (void) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)
    numerator = numerator * f.denominator + denominator * f.numerator;
    denominator = denominator * f.denominator;
}
```

不要忘记，你可以通过其字段 `numerator` 和 `denominator` 来引用作为消息接收者的 `Fraction`。换句话说，在 `add:` 方法内部，你直接通过名称引用你发送消息的对象的实例变量。

但是，你不能以这种方式直接引用参数 `f` 的实例变量。相反，你必须通过其名称 `f` 来标识该对象。然后你可以通过对 `f` 应用点运算符来获取相应的实例变量。

因此，`add:` 方法中读取的第一条语句是

点击此处查看代码图片

```
numerator = numerator * f.denominator + denominator * f.numerator;
```

表示取第一个分数（消息的接收者）的分子，将其乘以参数的分母（`numerator * f.denominator`），然后加上接收者的分母与参数的分子的乘积（denominator * f.numerator）。加法的最终结果随后存储在接收者的分子中。

请重读上一段，以确保你完全理解正在执行的操作。

关键在于，你要理解何时引用接收者，何时引用参数。

假设你已将新 add: 方法的先前声明和定义添加到你的接口和实现文件中。程序 7.3 显示了所有这些内容，以及示例测试程序和输出。

### 程序 7.3 接口文件：Fraction.h

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

// Define the Fraction class
@interface Fraction : NSObject

@property int numerator, denominator;

-(void) print;
-(void) setTo: (int) n over: (int) d;
-(double) convertToNum;
-(void) add: (Fraction *) f;
@end
```

### 程序 7.3 实现文件：Fraction.m

点击此处查看代码图片

```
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
```

```
}
// add a Fraction to the receiver
- (void) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)
    numerator = numerator * f.denominator + denominator * f.numerator;
    denominator = denominator * f.denominator;
}
@end
```

### 程序 7.3 测试文件：FractionTest.m

点击此处查看代码图片

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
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
    }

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

这个测试程序足够简单。分配并初始化了两个名为 aFraction 和 bFraction 的 Fraction。然后分别将它们设置为 1/4 和 1/2。接下来，将 Fraction bFraction 添加到 Fraction aFraction；然后显示加法结果。请再次注意，add: 方法将参数添加到消息的对象上，因此该对象会被修改。当你在 main 末尾打印 aFraction 的值时，可以验证这一点。你必须在调用 add: 方法之前打印 aFraction 的值，以便在方法更改它之前显示其值。本章稍后，你将重新定义 add: 方法，使 add: 不影响其接收者的值。

## 局部变量

你可能已经注意到，将 1/4 加到 1/2 的结果显示为 6/8，而不是 3/4，而你可能更希望（甚至期望）是 3/4。这是因为你的加法例程只做数学运算，不做其他事情；它不关心约简结果。因此，为了继续我们添加新方法来处理分数的练习，让我们创建一个新的 reduce 方法，将分数约简为最简形式。

再次回顾高中数学知识，你可以通过找到能同时整除分数分子和分母的最大数，然后将它们除以该数来约分分数。从技术上讲，你想要找到分子和分母的最大公约数 (gcd)。你已经从程序 5.7 中知道如何做到了。你可能想参考那个程序示例来刷新一下记忆。

有了算法，你现在可以编写新的 reduce 方法：

点击此处查看代码图片

```
- (void) reduce
{
  int  u = numerator;
  int  v = denominator;
  int  temp;

  while ( v != 0 ) {
    temp = u % v;
    u = v;
    v = temp;
  }

  numerator /= u;
  denominator /= u;
}
```

请注意这个 reduce 方法中有点新的地方：它声明了三个名为 u、v 和 temp 的整数变量。这些变量是局部变量，意味着它们的值仅在 reduce 方法执行期间存在，并且只能从定义它们的方法内部访问。从这个意义上说，它们类似于你在 main 例程中声明的那些变量；那些变量也是 main 局部的，并且只能直接从 main 例程内部访问。你开发的任何方法都不能直接访问在 main 中定义的那些变量。

基本 C 数据类型的局部变量没有默认初始值，因此你必须在使用前将其设置为某个值。reduce 方法中的三个局部变量在使用前都已设置值，因此这里不是问题。局部对象变量默认初始化为 nil。与你的实例变量（在方法调用之间保留其值）不同，这些局部变量没有内存。因此，在方法返回后，这些变量的值会消失。每次调用方法时，该方法中定义的每个局部变量都会重新初始化为变量声明中指定的值（如果有的话）。

## 方法参数

你用来引用方法参数的名称也是局部变量。当方法执行时，传递给方法的任何参数都会被复制到这些变量中。因为方法处理的是参数的副本，所以它不能更改传递给方法的原始值。这是一个重要概念。假设你有一个名为 calculate: 的方法，定义如下：

点击此处查看代码图片

```
- (void) calculate: (double) x
{
    x *= 2;
    ...
}
```

还假设你使用了以下消息表达式来调用它：

```
[myData calculate: ptVal];
```

当 calculate 方法执行时，变量 ptVal 中包含的任何值都会被复制到局部变量 x 中。因此，在 calculate: 内部更改 x 的值不会影响 ptVal 的值——只会影响存储在 x 内部的其值的副本。

顺便说一句，在参数是对象的情况下，你可以更改该对象中存储的实例变量。这是因为当你将对象作为参数传递时，你实际上传递的是对数据存储位置的引用。因此，你可以修改该数据。你将在下一章中了解更多相关内容。

## static 关键字

你可以通过在变量声明前放置关键字 static，使局部变量在多次调用方法时保留其值。例如，以下内容将整数 hitCount 声明为静态变量：

```
static int hitCount = 0;
```

与其他基本数据类型的局部变量不同，静态变量确实具有初始值 0，因此之前显示的初始化是多余的。此外，它们仅在程序执行开始时初始化一次，并在连续的方法调用之间保留其值。

以下代码序列可能出现在 showPage 方法中，该方法想要跟踪它被调用的次数（或者，在此示例中，也许是已打印的页数）：

```
- (int) showPage
{
    static int pageCount = 0;
    ...
    ++pageCount;
    ...
    return pageCount;
}
```





局部静态变量在程序启动时仅会被设置为 0 一次，并在 showPage 方法的连续调用中保留其值。

请注意将 pageCount 设为局部静态变量与将其设为实例变量之间的区别。在前一种情况中，pageCount 可以统计所有调用 showPage 方法的对象所打印的页数。在后一种情况中，该变量将统计每个单独对象所打印的页数，因为每个对象都有 pageCount 的自己的副本。

请记住，静态变量或局部变量只能从定义它们的方法内部访问。因此，即使是静态 pageCount 变量也只能从 showPage 内部访问。你可以将变量的声明移到任何方法声明之外（通常在实现文件开头附近），以使其可被任何方法访问，如下所示：

```
#import "Printer.h"
static int pageCount;

@implementation Printer
...
@end
```

现在，文件中包含的任何实例方法或类方法都可以访问 pageCount 变量。第 10 章“变量与数据类型进阶”将更详细地介绍变量作用域这一主题。

回到分数话题，你可以将 reduce 方法的代码纳入 Fraction.m 实现文件中。别忘了在 Fraction.h 接口文件中也声明 reduce 方法。完成后，你可以在程序 7.4 中测试新方法。这里，我们展示所有三个文件：接口文件、实现文件和测试程序文件。

## 程序 7.4 接口文件：Fraction.h

点击此处查看代码图像

```
#import <Foundation/Foundation.h>
// Define the Fraction class

@interface Fraction : NSObject

@property int numerator, denominator;

-(void) print;
-(void) setTo: (int) n over: (int) d;
-(double) convertToNum;
-(void) add: (Fraction *) f;
-(void) reduce;
@end
```

## 程序 7.4 实现文件：Fraction.m

点击此处查看代码图像

```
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

## 程序 7.4 测试文件：main.m

点击此处查看代码图像

```
#import "Fraction.h"

int main(int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];
        Fraction *bFraction = [[Fraction alloc] init];

        [aFraction setTo: 1 over: 4]; // set 1st fraction to 1/4
        [bFraction setTo: 1 over: 2]; // set 2nd fraction to 1/2

        [aFraction print];
        NSLog (@"++");
        [bFraction print];
        NSLog (@"=");

        [aFraction add: bFraction];

        // reduce the result of the addition and print the result
        [aFraction reduce];
        [aFraction print];
    }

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

在程序 7.4 中，我们决定在 add: 方法之外对分数进行约分。我们也可以在 add: 方法内部这样做；这个决定完全是任意的。然而，我们该如何识别要约分的分数呢？我们到底想约分哪个分数？我们想约分的正是我们发送 add: 消息的那个分数。

我们知道如何在方法内部直接通过名称标识实例变量，但不知道如何直接标识消息的接收者。幸运的是，有一种方法可以做到这一点。

你可以使用关键字 self 来引用当前消息的接收者对象。如果你在 add: 方法中编写了

```
[self reduce];
```

那么 reduce 方法将应用于 add: 消息的接收者 Fraction 对象，这正是你想要的。你将在本书中看到 self 关键字有多有用，并且它在 iOS 编程中被频繁使用。目前，你在 add: 方法中使用它。修改后的方法如下所示：

点击此处查看代码图像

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

执行加法后，分数会被约分。`reduce` 消息会发送给 `add:` 消息的接收者。因此，如果你的测试程序包含以下代码行

```
[aFraction add: bFraction];
```

那么当 `add:` 方法执行时，`self` 指的是 `aFraction`，因此将被约分的正是该分数。

## 从方法中分配和返回对象

我们注意到 `add:` 方法会更改接收消息的对象的值。让我们创建一个新版本的 `add:`，它不再修改原对象，而是创建一个新分数来存储加法结果。在这种情况下，我们需要将新的 `Fraction` 返回给消息发送者。以下是新 `add:` 方法的定义：

点击此处查看代码图像

```
- (Fraction *) add: (Fraction *) f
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

你的方法定义的第一行是这样的：

点击此处查看代码图像

```
- (Fraction *) add: (Fraction *) f
```

这表明你的 `add:` 方法将返回一个 `Fraction` 对象，并且它也会将一个 `Fraction` 对象作为其参数。该参数将被加到消息的接收者上，接收者也是一个 `Fraction`。请注意，你需要修改接口部分，以反映 `add:` 方法现在返回一个 `Fraction` 对象这一事实。

该方法分配并初始化一个名为 `result` 的新 `Fraction` 对象来存储加法结果。

该方法像以前一样执行加法，将结果的分子和分母分配给你新分配的 Fraction 对象 result。在对结果进行约分后，你使用 return 语句将其值返回给消息的发送者。请注意，这次我们不想约分接收者，因为我们没有更改它。相反，我们想约分 result，这就是为什么这次消息被发送到该对象的原因。

## 程序 7.5 测试文件：main.m

点击此处查看代码图像

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];
        Fraction *bFraction = [[Fraction alloc] init];

        Fraction *resultFraction;

        [aFraction setTo: 1 over: 4]; // set 1st fraction to 1/4
        [bFraction setTo: 1 over: 2]; // set 2nd fraction to 1/2

        [aFraction print];
        NSLog (@" + ");
        [bFraction print];
        NSLog (@" = ");

        resultFraction = [aFraction add: bFraction];
        [resultFraction print];
    }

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

这里需要一些解释。首先，你定义两个 Fraction（aFraction 和 bFraction），并将它们的值分别设置为 1/4 和 1/2。你还定义了一个名为 resultFraction 的 Fraction。这个变量存储随后加法操作的结果。

以下代码行向 aFraction 发送 add: 消息，并将 Fraction bFraction 作为其参数传递：



resultFraction = [aFraction add: bFraction];

在方法内部，会分配一个新的 `Fraction` 对象并执行加法运算。存储在 `Fraction` 对象 `result` 中的结果会由方法返回，然后存储在变量 `resultFraction` 中。

你可能已经注意到，我们从未在 `main` 中为 `resultFraction` 分配（或初始化）`Fraction` 对象；这是因为 `add:` 方法为我们分配了该对象，并返回了指向该对象的引用。该引用随后被存储在 `resultFraction` 中。因此，`resultFraction` 最终存储的是我们在 `add:` 方法中分配的 `Fraction` 对象的引用。本段很重要！值得反复阅读，直到完全理解为止。

## 扩展类定义和接口文件

你可能不需要处理分数，但这些示例展示了如何通过添加新方法来不断改进和扩展类。你可以将你的 `Fraction.h` 接口文件交给另一个处理分数的人，那对于此人来说足以编写处理分数的程序了。如果此人需要添加新方法，他可以直接通过扩展类定义来实现，也可以间接地通过定义自己的子类并添加自己的新方法来实现。你将在下一章学习如何做到这一点。

## 练习

- 1. 向 `Fraction` 类添加以下方法，以完善分数的算术运算。在每种情况下，在方法内缩减结果：

```
// Subtract argument from receiver
//-(Fraction *) subtract: (Fraction *) f;
// Multiply receiver by argument
//-(Fraction *) multiply: (Fraction *) f;
// Divide receiver by argument
//-(Fraction *) divide: (Fraction *) f;
```

- 2. 修改你 `Fraction` 类中的 `print` 方法，使其接受一个额外的 `BOOL` 参数，用于指示分数是否应为显示而缩减。如果需要缩减（即参数为 YES），请确保不对分数本身做任何永久更改。

- 3. 你的 `Fraction` 类能处理负分数吗？例如，你能否将 -1/4 和 -1/2 相加并得到正确结果？当你认为自己有答案时，编写一个测试程序来尝试。

- 4. 修改 `Fraction` 类的 `print` 方法，以带分数形式显示大于 1 的分数。例如，分数 5/3 应显示为 1 2/3。

- 5. 从程序 7.2 中删除 `@synthesize` 指令，并修改程序以处理编译器为实例变量赋予的新名称。

- 6. 第 4 章“数据类型和表达式”中的练习 6 定义了一个名为 `Complex` 的新类，用于处理虚数。添加一个名为 `add:` 的新方法，可用于相加两个复数。相加两个复数时，只需分别相加实部和虚部，如下所示：

```
(5.3 + 7i) + (2.7 + 4i) = 8 + 11i
```

让 `add:` 方法将结果作为一个新的 `Complex` 数字存储并返回，基于以下方法声明：

```
-(Complex *) add: (Complex *) complexNum;
```

- 7. 鉴于第 4 章练习 6 中开发的 `Complex` 类以及本章练习 6 中所做的扩展，创建单独的 `Complex.h` 和 `Complex.m` 接口与实现文件。创建一个单独的测试程序文件来测试一切。

# 8. 继承

在本章中，你将学习使面向对象编程如此强大的关键原则之一。通过*继承*的概念，你可以在现有类定义的基础上构建，并将其定制为自己的应用程序。

### 一切皆始于根

你在第 3 章“类、对象和方法”中了解过父类的概念。父类本身也可以有父类。没有父类的类位于层次结构的顶部，称为*根类*。在 Objective-C 中，你可以定义自己的根类，但通常你不希望这样做。相反，你希望利用现有类。到目前为止我们定义的所有类都是名为 `NSObject` 的根类的后代，你在接口文件中像这样指定它：

```
@interface Fraction: NSObject
...
@end
```

`Fraction` 类派生自 `NSObject` 类。由于 `NSObject` 位于层次结构的顶部（即其上没有类），它被称为*根类*，如图 8.1 所示。`Fraction` 类被称为*子类*或*派生类*。

![](img/5c938370611bc26a999128688b854a97_161_0.png)

图 8.1 根类和子类

从术语角度来看，我们可以谈论类、子类和父类。类似地，我们可以谈论类、子类和超类。你应该熟悉这两种术语。

每当定义一个新类（新根类除外）时，该类会继承某些内容。例如，来自父类的（非私有）实例变量和方法会隐式地成为新类定义的一部分。这意味着子类可以访问这些方法和实例变量，就好像它们直接定义在类定义中一样。

请注意，要由子类直接访问的实例变量必须在接口部分中声明，而不是像本书中一直所做的那样在实现部分中声明。在实现部分中声明或合成的实例变量是*私有*实例变量，子类无法直接访问。相反，你希望使用它们显式定义或合成的 getter 和 setter 方法来访问它们的值。

一个简单的例子（尽管有些牵强）有助于说明继承这一关键概念。以下是一个名为 `ClassA` 的对象的声明，它具有一个名为 `initVar` 的方法（请注意，此处我们在接口部分中声明实例变量 x，以使其可被子类访问）：

```
@interface ClassA: NSObject
{
    int x;
}
- (void) initVar;
@end
```

`initVar` 方法只是将 `ClassA` 的实例变量值设置为 100：

```
@implementation ClassA
- (void) initVar
{
    x = 100;
}
@end
```

现在让我们也定义一个名为 `ClassB` 的类：

```
@interface ClassB: ClassA
- (void) printVar;
@end
```

声明的第一行

```
@interface ClassB: ClassA
```

表示 `ClassB` 不是 `NSObject` 的子类，而是 `ClassA` 的子类。因此，尽管 `ClassA` 的父类（或超类）是 `NSObject`，但 `ClassB` 的父类是 `ClassA`。图 8.2 说明了这一点。

![](img/5c938370611bc26a999128688b854a97_162_0.png)

图 8.2 子类和超类

如图 8.2 所示，根类没有超类，而位于层次结构底部的 `ClassB` 没有子类。因此，`ClassA` 是 `NSObject` 的子类，`ClassB` 是 `ClassA` 的子类，同时也是 `NSObject` 的子类。（从技术上讲，它是子子类，即孙类。）此外，`NSObject` 是 `ClassA` 的超类，而 `ClassA` 是 `ClassB` 的超类。`NSObject` 也是 `ClassB` 的超类，因为它在 `ClassB` 的层次结构中位于更上方。

以下是 `ClassB` 的完整声明，它定义了一个名为 `printVar` 的方法：

```
@interface ClassB: ClassA
- (void) printVar;
@end
```

```
@implementation ClassB
- (void) printVar
{
    NSLog(@"x = %i", x);
}
@end
```

`printVar` 方法打印实例变量 x 的值，但你并未在 `ClassB` 中定义任何实例变量。这是因为 `ClassB` 是 `ClassA` 的子类；因此，它继承了 `ClassA` 的公共实例变量。（在此例中，只有一个。）图 8.3 描绘了这一点。

| 类 | 实例变量 | 方法 |
|---|---|---|
| NSObject | | |
| ClassA | x | initVar |
| ClassB | x | initVar printVar |

图 8.3 继承实例变量和方法

（当然，图 8.3 未显示从 `NSObject` 类继承的任何方法或实例变量；有好几个。）

让我们通过将所有内容整合到一个完整的程序示例中来看看这是如何工作的。为简洁起见，我们将所有类声明和定义放入一个文件中（参见程序 8.1）。

### 程序 8.1

```
// Simple example to illustrate inheritance
#import <Foundation/Foundation.h>
// ClassA declaration and definition
@interface ClassA: NSObject
{
    int x;
}
- (void) initVar;
@end
@implementation ClassA
- (void) initVar
{
    x = 100;
}
@end
// Class B declaration and definition





```objectivec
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
    @autoreleasepool {
        ClassB *b = [[ClassB alloc] init];

        [b initVar]; // will use inherited method
        [b printVar]; // reveal value of x;

        return 0;
    }
}
```

## 程序 8.1 输出

```
x = 100
```

你首先定义 b 为一个 ClassB 对象。在为 b 分配内存并初始化后，你向其发送消息以应用 initVar 方法。但回过头来看 ClassB 的定义，你会发现你从未定义过这样的方法。initVar 是在 ClassA 中定义的，因为 ClassA 是 ClassB 的父类，ClassB 可以使用 ClassA 的所有方法。因此，对于 ClassB 来说，initVar 是一个继承方法。

> **注意**
> 
> 我们在此之前简要提到过，但 alloc 和 init 是你一直在使用的方法，它们从未在你的类中定义。这是因为你利用了它们是从 NSObject 类继承而来的继承方法这一事实。

在向 b 发送 initVar 消息后，你调用 printVar 方法来显示实例变量 x 的值。x = 100 的输出证实 printVar 能够访问这个实例变量。这是因为，与 initVar 方法一样，它也是被继承的。

请记住，继承的概念贯穿整个链条。因此，如果你定义一个名为 ClassC 的新类，其父类是 ClassB，如下所示

```
@interface ClassC : ClassB
...
@end
```

那么 ClassC 继承 ClassB 的所有方法和实例变量，而 ClassB 又继承了 ClassA 的所有方法和实例变量，ClassA 又继承了 NSObject 的所有方法和实例变量。

请务必理解，类的每个实例都有自己的实例变量，即使它们是继承的。因此，ClassC 对象和 ClassB 对象各自都会有自己不同的实例变量。

## 找到正确的方法

当你向一个对象发送消息时，你可能会想知道如何为该对象选择正确的方法。规则实际上非常简单。首先，检查对象所属的类，看是否在该类中明确定义了具有特定名称的方法。如果是，则使用该方法。如果没有在那里定义，则检查父类。如果方法在那里定义，则使用该方法。如果没有，搜索将继续。

检查父类，直到发生以下两种情况之一：要么你找到包含指定方法的类，要么你一直追溯到根类后都没有找到该方法。如果是第一种情况，一切就绪；如果是第二种情况，你就有问题了，并且会生成一条如下所示的警告消息：

- 单击此处查看代码图像

```
warning: 'ClassB' may not respond to '-inity'
```

在这种情况下，你无意中正在尝试向类型为 ClassB 的变量发送名为 inity 的消息。编译器告诉你，该类的对象不知道如何响应这样的方法。同样，这是在检查 ClassB 的方法及其父类的方法一直到根类（在此例中为 NSObject）后确定的。

你将在第 9 章“多态、动态类型和动态绑定”中了解系统如何检查要执行的正确方法的更多内容。

## 通过继承进行扩展：添加新方法

继承常用于扩展类。例如，假设你刚刚被分配开发一些用于处理 2D 图形对象（如矩形、圆形和三角形）的类的任务。目前，我们只关注矩形。让我们回到第 4 章“数据类型和表达式”的练习 7，并从该示例的 @interface 部分开始：

- 单击此处查看代码图像

```
@interface Rectangle : NSObject
@property int width, height;
-(int) area;
-(int) perimeter;
@end
```

你将拥有合成方法来设置矩形的宽度和高度并返回这些值，以及你自己的方法来计算其面积和周长。让我们添加一个方法，允许你用同一条消息调用来设置矩形的宽度和高度，如下所示：

- 单击此处查看代码图像

```
-(void) setWidth: (int) w andHeight: (int) h;
```

假设你将这个新类声明输入到名为 Rectangle.h 的文件中。以下是实现文件 Rectangle.m 可能的样子：

- 单击此处查看代码图像

```
#import "Rectangle.h"

@implementation Rectangle

@synthesize width, height;

- (void) setWidth: (int) w andHeight: (int) h
{
    width = w;
    height = h;
}

- (int) area
{
    return width * height;
}

- (int) perimeter
{
    return (width + height) * 2;
}

@end
```

每个方法定义都足够简单。程序 8.2 显示了一个用于测试的 main 例程。

## 程序 8.2

- 单击此处查看代码图像

```
#import "Rectangle.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Rectangle *myRect = [[Rectangle alloc] init];

        [myRect setWidth: 5 andHeight: 8];

        NSLog (@"Rectangle: w = %i, h = %i", myRect.width, myRect.height);
        NSLog (@"Area = %i, Perimeter = %i", [myRect area],
            [myRect perimeter]);
    }

    return 0;
}
```

## 程序 8.2 输出

```
Rectangle: w = 5, h = 8
Area = 40, Perimeter = 26
```

myRect 被分配内存并初始化；然后其宽度设置为 5，高度设置为 8。输出的第一行验证了这一点。接下来，使用适当的消息调用计算矩形的面积和周长，并将返回的值交给 `NSLog` 进行显示。

假设你现在需要处理正方形。你可以定义一个名为 `Square` 的新类，并在其中定义类似于 `Rectangle` 类的方法。或者，你可以认识到正方形只是一个特殊的矩形，其宽度和高度碰巧相同。因此，处理此问题的一个简单方法是创建一个名为 `Square` 的新类，并使其成为 `Rectangle` 的子类。目前，你可能想要添加的唯一方法是将正方形的边设置为特定值并检索该值。程序 8.3 显示了你新 `Square` 类的接口和实现文件。

## 程序 8.3 Square.h 接口文件

```
#import "Rectangle.h"

@interface Square : Rectangle

- (void) setSide: (int) s;
- (int) side;

@end
```

## 程序 8.3 Square.m 实现文件

- 单击此处查看代码图像

```
#import "Square.h"

@implementation Square : Rectangle

- (void) setSide: (int) s
{
    [self setWidth: s andHeight: s];
}

- (int) side
{
    return self.width;
}

@end
```

注意你在这里所做的。你将 `Square` 类定义为 `Rectangle` 的子类，该类在头文件 `Rectangle.h` 中声明。你不需要在这里添加任何实例变量，但你确实添加了名为 `setSide:` 和 `side` 的新方法。请注意，`side` 方法无法直接访问 `Rectangle` 的 width 实例变量；它是私有的，因此 `Square` 类无法访问。但是，从父类继承的 getter 方法可以用来访问 width 的值。你会回忆起，编写表达式

self.width

等同于编写

[self width]

这将 width 消息发送给 side 消息的接收者。换句话说，你执行 getter 方法 width，而不是尝试直接访问实例变量 width（如前所述，你无法这样做）。这是一个你需要理解的重要概念。

正方形只有一条边，但你在内部将其表示为两个数字；这没关系。所有这些对 Square 类的用户都是隐藏的。如果有必要，你随时可以重新定义 Square 类；该类的任何用户都不必担心内部细节，因为前面讨论过的数据封装概念。

setSide: 方法利用了这样一个事实：你已经有一个从 Rectangle 类继承的方法来设置矩形的宽度和高度值。因此，setSide: 从 Rectangle 类调用 setWidth:andHeight: 方法，将参数 s 作为宽度和高度的值传递。你不需要再做任何其他事情。使用 Square 对象的人现在可以使用 setSide: 设置正方形的尺寸，并可以利用 Rectangle 类的方法来计算正方形的面积、周长等等。程序 8.3 显示了你新 Square 类的测试程序和输出。

## 程序 8.3 测试程序

- 单击此处查看代码图像

```
#import "Square.h"
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Square *mySquare = [[Square alloc] init];

        [mySquare setSide: 5];

        NSLog (@"Square s = %i", [mySquare side]);
        NSLog (@"Area = %i, Perimeter = %i",
               [mySquare area], [mySquare perimeter]);
    }
    return 0;
}
```

## 程序 8.3 输出

Square s = 5
Area = 25, Perimeter = 20

你定义 Square 类的方式是使用 Objective-C 处理类的基本技术：扩展你或其他人已经完成的工作以满足你的需求。此外，一种称为类别的机制使你能够以模块化的方式向现有类定义添加新方法——也就是说，无需不断向同一接口和实现文件添加新定义。当你想要对没有源代码访问权限的类执行此操作时，这尤其方便。你将在第 11 章“类别和协议”中了解类别。





## 点类与对象分配

`Rectangle` 类仅存储矩形的尺寸。在实际的图形应用程序中，你可能需要跟踪各种其他信息，例如矩形的填充颜色、线条颜色、窗口内的位置（原点）等等。你可以轻松扩展类以实现此功能。目前，让我们先处理矩形原点的概念。假设 `origin` 指的是矩形左下角在某个笛卡尔坐标系（x, y）中的位置。如果你正在编写一个绘图应用程序，这个点可能表示矩形在窗口中的位置，如图 8.4 所示。

![](img/5c938370611bc26a999128688b854a97_169_0.png)

图 8.4 在窗口中绘制的矩形

在图 8.4 中，矩形的原点显示在 (x1, y1)。

你可以扩展 `Rectangle` 类，将矩形原点的 x、y 坐标作为两个独立的值来存储。或者你可能意识到，在图形应用程序的开发中，你将不得不处理大量坐标，因此决定定义一个名为 `XYPoint` 的类。（你可能从第 3 章的练习 7 中回忆起这个问题。）

单击此处查看代码图像

```objective-c
#import <Foundation/Foundation.h>

@interface XYPoint: NSObject

@property int x, y;

- (void) setX: (int) xVal andY: (int) yVal;
@end
```

现在让我们回到你的 `Rectangle` 类。你希望能够存储矩形的原点，因此向 `Rectangle` 类的定义中添加一个名为 `origin` 的实例变量：

```objective-c
@implementation Rectangle
{
    XYPoint *origin;
}
...
```

添加一个方法来设置矩形的原点并检索它似乎是合理的。为了说明一个重要点，我们现在不会合成原点的访问器方法。相反，我们将自己编写它们。

## @class 指令

现在你可以使用矩形（以及正方形！）并能够设置它们的宽度、高度和原点。首先，让我们完整地看一下你的 `Rectangle.h` 接口文件：

单击此处查看代码图像

```objective-c
#import <Foundation/Foundation.h>

@class XYPoint;

@interface Rectangle: NSObject

@property int width, height;

- (XYPoint *) origin;
- (void) setOrigin: (XYPoint *) pt;
- (void) setWidth: (int) w andHeight: (int) h;
- (int) area;
- (int) perimeter;
@end
```

你在 `Rectangle.h` 头文件中使用了一个新指令：

```objective-c
@class XYPoint;
```

你需要这个，因为当编译器遇到 `XYPoint` 作为 `Rectangle` 定义的实例变量之一时，需要知道 `XYPoint` 是什么。类名也分别用于 `setOrigin:` 和 `origin` 方法的参数和返回类型声明中。你还有另一种选择。你可以导入头文件，如下所示：

```objective-c
#import "XYPoint.h"
```

使用 `@class` 指令更高效，因为编译器不需要导入并因此处理整个 `XYPoint.h` 文件（即使它相当小）；它只需要知道 `XYPoint` 是一个类的名称。如果你需要引用 `XYPoint` 类的方法之一（例如，在实现部分），`@class` 指令就不够了，因为编译器需要更多信息；它需要知道方法接受多少个参数、它们的类型是什么，以及方法的返回类型是什么。

因此，请确保你理解这里 `@class` 指令的用法。它只是告诉编译器 `XYPoint` 是一个类的名称。这样一来，当它看到这一行

```objective-c
XYPoint *origin;
```

它就知道 `origin` 是一个名为 `XYPoint` 的类的对象。编译器此时只需要知道这些。

让我们为你的新 `XYPoint` 类和 `Rectangle` 方法填空，以便你可以在程序中测试一切。

首先，程序 8.4 显示了 `Rectangle` 类的新方法。

### 程序 8.4 Rectangle.m 添加的方法

单击此处查看代码图像

```objective-c
#import "XYPoint.h"
- (void) setOrigin: (XYPoint *) pt
{
    origin = pt;
}
- (XYPoint *) origin
{
    return origin;
}
@end
```

以下是 `XYPoint` 和 `Rectangle` 类的完整定义，随后是一个用于尝试它们的测试程序。

### 程序 8.4 XYPoint.h 接口文件

单击此处查看代码图像

```objective-c
#import <Foundation/Foundation.h>
@interface XYPoint: NSObject
@property int x, y;
- (void) setX: (int) xVal andY: (int) yVal;
@end
```

### 程序 8.4 XYPoint.m 实现文件

单击此处查看代码图像

```objective-c
#import "XYPoint.h"
@implementation XYPoint
@synthesize x, y;
- (void) setX: (int) xVal andY: (int) yVal
{
    x = xVal;
    y = yVal;
}
@end
```

### 程序 8.4 Rectangle.h 接口文件

单击此处查看代码图像

```objective-c
#import <Foundation/Foundation.h>
@class XYPoint;
```

```objective-c
@interface Rectangle: NSObject

@property int width, height;

- (XYPoint *) origin;
- (void) setOrigin: (XYPoint *) pt;
- (void) setWidth: (int) w andHeight: (int) h;
- (int) area;
- (int) perimeter;

@end
```

### 程序 8.4 Rectangle.m 实现文件

单击此处查看代码图像

```objective-c
#import "Rectangle.h"

@implementation Rectangle
{
    XYPoint *origin;
}

@synthesize width, height;

- (void) setWidth: (int) w andHeight: (int) h
{
    width = w;
    height = h;
}

- (void) setOrigin: (XYPoint *) pt
{
    origin = pt;
}

- (int) area
{
    return width * height;
}

- (int) perimeter
{
    return (width + height) * 2;
}

- (XYPoint *) origin
{
    return origin;
}

@end
```

### 程序 8.4 测试程序

单击此处查看代码图像

```objective-c
#import "Rectangle.h"
```

```objective-c
#import "XYPoint.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Rectangle *myRect = [[Rectangle alloc] init];
        XYPoint *myPoint = [[XYPoint alloc] init];
        [myPoint setX: 100 andY: 200];
        [myRect setWidth: 5 andHeight: 8];
        myRect.origin = myPoint;
        NSLog (@"Rectangle w = %i, h = %i", myRect.width, myRect.height);
        NSLog (@"Origin at (%i, %i)", myRect.origin.x, myRect.origin.y);
        NSLog (@"Area = %i, Perimeter = %i",
            [myRect area], [myRect perimeter]);
    }
    return 0;
}
```

### 程序 8.4 输出

```
Rectangle w = 5, h = 8
Origin at (100, 200)
Area = 40, Perimeter = 26
```

在 main 例程中，你分配并初始化了一个名为 myRect 的矩形和一个名为 myPoint 的点。使用 setX:andY: 方法，你将 myPoint 设置为 (100, 200)。在将矩形的宽度和高度分别设置为 5 和 8 之后，你调用了 setOrigin 方法将矩形的原点设置为 myPoint 指示的点。随后的三个 NSLog 调用检索并打印这些值。表达式

```objective-c
myRect.origin.x
```

获取访问器方法 origin 返回的 XYPoint 对象，并应用点运算符来获取矩形原点的 x 坐标。以类似的方式，以下表达式检索矩形原点的 y 坐标：

```objective-c
myRect.origin.y
```

请记住，这个表达式等同于这个表达式

```objective-c
[[myRect origin] y]
```

基于你对点运算符及其被编译器解释方式的了解。

## 类拥有其对象

你能解释程序 8.5 的输出吗？

### 程序 8.5

```objective-c
#import "Rectangle.h"
#import "XYPoint.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Rectangle *myRect = [[Rectangle alloc] init];
        XYPoint *myPoint = [[XYPoint alloc] init];

        [myPoint setX: 100 andY: 200];

        [myRect setWidth: 5 andHeight: 8];
        myRect.origin = myPoint;

        NSLog (@"Origin at (%i, %i)", myRect.origin.x, myRect.origin.y);
        [myPoint setX: 50 andY: 50];
        NSLog (@"Origin at (%i, %i)", myRect.origin.x, myRect.origin.y);
    }
    return 0;
}
```

### 程序 8.5 输出

```
Origin at (100, 200)
Origin at (50, 50)
```

你在程序中将 myPoint 从 (100, 200) 更改为 (50, 50)，并且显然它也更改了矩形的原点！但为什么会发生这种情况？你没有显式地重置矩形的原点。那么，矩形的原点为什么会改变？如果你回到 setOrigin: 方法的定义，也许你就会明白为什么：

单击此处查看代码图像

```objective-c
- (void) setOrigin: (XYPoint *) pt
{
    origin = pt;
}
```

当使用表达式调用 setOrigin: 方法时

```objective-c
myRect.origin = myPoint;
```

myPoint 的值作为参数传递给该方法。这个值指向内存中存储此 XYPoint 对象的位置，如图 8.5 所示。

![](img/5c938370611bc26a999128688b854a97_174_0.png)

图 8.5 内存中的 myPoint 对象引用

存储在 myPoint 中的那个值，即指向内存的指针，被复制到局部变量



方法中定义的 pt。现在 pt 和 myPoint 都引用内存中存储的相同数据。图 8.6 说明了这一点。

![](img/5c938370611bc26a999128688b854a97_175_0.png)

### 图 8.6 将矩形的原点传递给方法

当在方法中将 origin 变量设置为 pt 时，pt 中存储的指针会被复制到实例变量 origin 中，如图 8.7 所示。

![](img/5c938370611bc26a999128688b854a97_175_1.png)

### 图 8.7 设置矩形的原点

因为 myPoint 和 myRect 中存储的 origin 变量引用内存中的同一区域（局部变量 pt 也是如此），当你随后将 myPoint 的值更改为 (50, 50) 时，矩形的原点也会随之更改。

你可以通过修改 setOrigin: 方法来避免此问题，使其分配自己的点并将 origin 设置为该指针。如下所示：

点击此处查看代码图像

```
-(void) setOrigin: (XYPoint *) pt
{
    if (! origin)
        origin = [[XYPoint alloc] init];

    origin.x = pt.x;
    origin.y = pt.y;
}
```

该方法首先测试实例变量 origin 是否为非零。（确保你理解该测试以及所使用的逻辑否定运算符 !。）回顾一下，所有实例变量最初都设置为零。因此，当分配新的 Rectangle 对象时，其包括 origin 在内的实例变量都将被设置为零。

如果 origin 为零，setOrigin: 方法将分配并初始化一个新的 XYPoint 对象，并将其引用存储在 origin 中。

然后，该方法将新分配的 XYPoint 对象设置为方法参数的 x、y 坐标。请研究此方法，直到你完全理解其工作原理。

对 setOrigin: 方法的更改意味着每个 Rectangle 实例现在拥有其 XYPoint 实例。尽管它现在负责为该 XYPoint 分配内存，但也应当负责释放该内存。一般来说，当一个类包含其他对象时，有时你希望它拥有其中一些或全部对象。在矩形的情况下，Rectangle 类拥有其原点是合理的，因为这是矩形的基本属性。只有类的访问器方法才能设置或检索该原点。这与数据封装的概念一致。

使用你修改后的方法，重新编译并重新运行程序 8.5 会产生图 8.8 所示的错误消息。

```
[origin setX: pt.x andY: pt.y];

error: request for member 'x' in something not a structure or union
error: request for member 'y' in something not a structure or union
warning: no '-setXandY:' method found
(Messages without a matching method signature will be assumed to return 'id' and accept '...' as arguments.)
```

### 图 8.8 编译器错误消息

哎呀！这里的问题是，你在修改后的方法中引用了 XYPoint 类的一些实例变量，因此编译器需要比 @class 指令提供的更多关于它的信息。在这种情况下，你必须返回到 Rectangle.h 头文件，并用 import 替换该指令，如下所示：

```
#import "XYPoint.h"
```

### 程序 8.5B 输出

```
Origin at (100, 200)
Origin at (100, 200)
```

这就好多了。这次，在 main 中将 myPoint 的值更改为 (50, 50) 对矩形的原点没有影响，因为在 Rectangle 的 setOrigin: 方法中创建了一个点的副本。

顺便说一句，我们在这里没有合成 origin 方法，因为合成的 setter setOrigin: 方法的行为将与你最初编写的方法一样。也就是说，默认情况下，合成 setter 的操作只是简单地复制对象指针，而不是对象本身。

你可以合成另一种类型的 setter 方法，它确实会复制对象。

但是，要做到这一点，你需要学习如何编写一个特殊的复制方法。我们将在第 18 章“复制对象”中重新讨论这个话题。

在离开本节之前，让我们考虑一下 `Rectangle` 类的 getter 方面。假设在你的程序 8.4 测试程序中，在设置好 `Rectangle` 的值后，你插入了以下行：

点击此处查看代码图像

```
XYPoint *theOrigin = myRect.origin;

theOrigin.x = 200;
theOrigin.y = 300;
```

执行此代码后，你认为 `myRect` 的原点会发生什么？没错，它的原点将更改为 (200, 300)。getter 返回的原点对象是“易受攻击”的。任何更改其 x 或 y 值的人都会相应地更改矩形的 x 或 y 值。出于这个原因，编写返回对象的 getter 的最安全方法是实际复制该对象并返回该副本。这样，你就可以防止实例变量被意外更改。我们不会在这里做出该更改，而是将其作为练习留给你。请注意，如果在返回对象之前复制它们，你会面临性能惩罚。在设计类时，你需要判断这种权衡是否值得。

## 重写方法

我们在本章前面曾指出，你无法通过继承来删除或减少方法。但是，你可以通过重写来更改继承方法的定义。

回到你的两个类 `ClassA` 和 `ClassB`，假设你想为 `ClassB` 编写自己的 `initVar` 方法。你已经知道 `ClassB` 将继承在 `ClassA` 中定义的 `initVar` 方法，但你能否定义一个同名的新方法来替换继承的方法？答案是肯定的，你只需定义一个同名的新方法即可。与父类同名定义的方法将替换或重写继承的定义。你的新方法必须具有与你要重写的方法相同的返回类型，并接受相同数量和类型的参数。

程序 8.6 显示了一个简单示例来说明此概念。

### 程序 8.6

点击此处查看代码图像

```
// Overriding Methods

#import <Foundation/Foundation.h>

// ClassA declaration and definition

@interface ClassA: NSObject
{
    int x; // Will be inherited by subclasses
}

-(void) initVar;
@end
//////////////////////////////////////////////////
// Implementation ClassA
- (void) initVar
{
    x = 100;
}
@end
// ClassB declaration and definition
@interface ClassB: ClassA
- (void) initVar;
- (void) printVar;
@end
//////////////////////////////////////////////////
// Implementation ClassB
- (void) initVar     // added method
{
    x = 200;
}
- (void) printVar
{
    NSLog (@"x = %i", x);
}
@end
//////////////////////////////////////////////////
int main (int argc, char * argv[])
{
    @autoreleasepool {
        ClassB *b = [[ClassB alloc] init];
        [b initVar];     // uses overriding method in B
        [b printVar];    // reveal value of x;
    }
    return 0;
}
```

### 程序 8.6 输出

x = 200

显然，消息 [b initVar]; 导致使用在 ClassB 中定义的 initVar 方法，而不是在 ClassA 中定义的方法，就像之前的示例中那样。图 8.9 说明了这一点。

| 类 | 实例变量 | 方法 |
|---|---|---|
| Object | | |
| ClassA | x | initVar |
| ClassB | x | initVar printVar |

### 图 8.9 重写 initVar 方法

## 选择哪个方法？

我们介绍了系统如何向上搜索层次结构以查找要应用于对象的方法。如果你在不同类中具有同名的方法，则根据消息接收者的类来选择正确的方法。程序 8.7 使用与之前相同的 ClassA 和 ClassB 类定义。

### 程序 8.7

点击此处查看代码图像

```
#import <Foundation/Foundation.h>

// insert definitions for ClassA and ClassB here

int main (int argc, char * argv[])
{
    @autoreleasepool {
        ClassA *a = [[ClassA alloc] init];
        ClassB *b = [[ClassB alloc] init];

        [a initVar]; // uses ClassA method
        [a printVar]; // reveal value of x;

        [b initVar]; // use overriding ClassB method
        [b printVar]; // reveal value of x;
    }
    return 0;
}
```

构建此程序时，你会收到此警告消息：

点击此处查看代码图像

```
warning: 'ClassA' may not respond to '-printVar'
```

发生了什么？我们在前一节中讨论过这一点。请看一下 ClassA 的声明：

点击此处查看代码图像

```
// ClassA declaration and definition

@interface ClassA: NSObject
{
```



int x;
}
-(void) initVar;
@end

请注意，未声明 printVar 方法。该方法在 ClassB 中声明和定义。因此，尽管 ClassB 对象及其后代可以通过继承使用此方法，但 ClassA 对象不能，因为该方法在层次结构中更靠下的位置定义。

### 注意

你可以通过一些方式强制使用此方法，但我们在此不展开讨论——此外，这也不是良好的编程实践。

回到我们的示例，让我们向 ClassA 添加一个 printVar 方法，以便你可以显示其实例变量的值：

单击此处查看代码图像

```
// ClassA declaration and definition
@interface ClassA: NSObject
{
    int x; // Will be inherited by subclasses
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

现在我们可以讨论实际示例了。首先，a 和 b 分别定义为 ClassA 和 ClassB 对象。在分配和初始化后，向 a 发送一条消息，要求它应用 initVar 方法。该方法在 ClassA 的定义中定义，因此选择此方法。该方法只是将实例变量 x 的值设置为 100 并返回。接下来调用你刚刚添加到 ClassA 的 printVar 方法，以显示 x 的值。

与 ClassA 对象一样，ClassB 对象 b 被分配和初始化，其实例变量 x 被设置为 200，最后显示其值。

请务必理解如何根据 a 和 b 所属的类为它们选择正确的方法。这是 Objective-C 中面向对象编程的一个基本概念。

作为练习，考虑从 ClassB 中删除 printVar 方法。这可行吗？为什么或为什么不？

定义子类时，你不仅可以添加新方法来有效扩展类的定义，还可以添加新的实例变量。在两种情况下，效果都是累积的。你永远不能通过继承减去方法或实例变量；你只能添加——或者，在方法的情况下，添加或覆盖。

那么，回顾一下，你为什么想要创建子类？这里有三个原因：

- 1. 你想要扩展类的功能，也许通过添加一些新方法和/或实例变量。
- 2. 你想要制作类的专用版本（例如，特定类型的图形对象）。
- 3. 你需要通过覆盖一个或多个方法来更改类的默认行为。

## 抽象类

结束本章，还有比介绍一些术语更好的方式吗？我们在此介绍它，因为它与继承概念直接相关。

有时，类的创建只是为了让别人更容易创建子类。出于这个原因，这些类被称为抽象类，或者等价地，抽象超类。方法和实例变量在类中定义，但没有人期望实际从该类创建实例。例如，考虑根对象 NSObject。你能想到从该类定义对象有什么用处吗？

在第二部分“Foundation 框架”中介绍的 Foundation 框架，有几个这些所谓的抽象类。例如，Foundation 的 NSNumber 类是一个抽象类，它是为将数字作为对象来处理而创建的。整数和浮点数通常具有不同的存储要求。NSNumber 为每种数值类型都有单独的子类。

由于这些子类（与它们的抽象超类不同）实际存在，因此被称为具体子类。每个具体子类都属于 NSNumber 类的范畴，并统称为类簇。当你向 NSNumber 类发送消息以创建新整数对象时，将使用适当的子类来为整数对象分配所需的存储并适当设置其值。这些子类实际上是私有的。你不会直接访问它们；它们是通过抽象超类间接访问的。抽象超类为你提供了一个用于处理所有类型数字对象的通用接口，并使你免于需要知道你在数字对象中存储了哪种类型的数字，以及如何设置和检索其值。

诚然，这次讨论可能看起来有点“抽象”（抱歉！）。别担心；在这里，只需基本掌握该概念即可。

## 练习

- 1. 向程序 8.1 添加一个名为 ClassC 的新类，它是 ClassB 的子类。创建一个 initVar 方法，将其实例变量 x 的值设置为 300。编写一个测试例程，声明 ClassA、ClassB 和 ClassC 对象，并调用它们各自的 initVar 方法。

- 2. 在处理高分辨率设备时，你可能需要使用一种坐标系统，它允许你将点指定为浮点数值，而不是简单的整数。（iOS 使用名为 CGRect 的结构来处理矩形。处理此类矩形时，所有坐标和大小都表示为浮点数。）修改本章中的 XYPoint 和 Rectangle 类，以处理浮点数。矩形的宽度、高度、面积和周长也都应支持浮点数。

- 3. 修改程序 8.1，添加一个名为 ClassB2 的新类，它与 ClassB 一样，是 ClassA 的子类。

你能说出 ClassB 和 ClassB2 之间的关系吗？

识别 NSObject 类、ClassA、ClassB 和 ClassB2 之间的层次关系。

ClassB 的超类是什么？

ClassB2 的超类是什么？

一个类可以有多少个子类，可以有多少个超类？

- 4. 编写一个名为 translate: 的 Rectangle 方法，它接受一个 XYPoint 对象作为参数。让它按指定向量平移矩形的原点。注意：平移只是将点从一个地方移动到另一个地方。

- 5. 定义一个名为 GraphicObject 的新类，并使其成为 NSObject 的子类。在新类中按如下方式定义实例变量：

```
int    fillColor;    // 32-bit color
BOOL   filled;       // Is the object filled?
int    lineColor;    // 32-bit line color
```

编写方法来设置和检索先前定义的变量。
将 Rectangle 类设为 GraphicObject 的子类。
定义新类 Circle 和 Triangle，它们也是 GraphicObject 的子类。编写方法来设置和检索这些对象的各种参数，并计算圆的周长和面积以及三角形的周长和面积。

- 6. 编写一个名为 containsPoint: 的 Rectangle 方法，它接受一个 XYPoint 对象作为参数：

```
- (BOOL) containsPoint: (XYPoint *) aPoint;
```

如果矩形包围指定点，则该方法返回 BOOL 值 YES；否则返回 NO。

- 7. 编写一个名为 intersect: 的 Rectangle 方法，它接受一个矩形作为参数，并返回一个表示两个矩形重叠区域的矩形。例如，给定图 8.10 中显示的两个矩形，该方法应返回一个矩形，其原点位于 (400, 420)，宽度为 50，高度为 60。

![](img/5c938370611bc26a999128688b854a97_183_0.png)

图 8.10 相交矩形

如果矩形不相交，则返回一个宽度和高度为零且原点位于 (0, 0) 的矩形。

- 8. 为 Rectangle 类编写一个名为 draw 的方法，它使用短划线和垂直条字符绘制矩形。以下代码序列

```
Rectangle *myRect = [[Rectangle alloc] init];
[myRect setWidth: 10 andHeight: 3];
[myRect draw];
```

将产生以下输出：

![](img/5c938370611bc26a999128688b854a97_183_1.png)

## 注意

你应该使用 printf 来绘制字符，因为 NSLog 每次调用时都会显示一个新行。





# 9. 多态、动态类型和动态绑定

本章将介绍 Objective-C 语言的那些特性，这些特性使其成为一门功能强大的编程语言，并使其区别于 C++ 等其他面向对象编程语言。本章将描述三个关键概念：多态、动态类型和动态绑定。多态使得程序可以这样开发：不同类的对象可以定义共享相同名称的方法。动态类型将对象所属类的确定推迟到程序执行时。动态绑定将对象上实际要调用的方法的确定推迟到程序执行时。

### 多态：相同名称，不同类

程序 9.1 显示了名为 Complex 的类的接口文件，该类用于在程序中表示复数。

### 程序 9.1 接口文件 Complex.h

单击此处查看代码图像

```
// Interface file for Complex class

#import <Foundation/Foundation.h>

@interface Complex: NSObject

@property double real, imaginary;

-(void) print;
-(void) setReal: (double) a andImaginary: (double) b;
-(Complex *) add: (Complex *) f;

@end
```

你应该已在第 7 章“关于类的更多内容”的练习 5 和 6 中完成了该类的实现部分。我们添加了一个额外的 setReal:andImaginary: 方法，使你可以用单条消息设置数字的实部和虚部，并且还合成了访问器方法。如下所示。

### 程序 9.1 实现文件 Complex.m

单击此处查看代码图像

```
// Implementation file for Complex class

#import "Complex.h"

@implementation Complex

@synthesize real, imaginary;

-(void) print
{
    NSLog (@"%g + %gi ", real, imaginary);
}

-(void) setReal: (double) a andImaginary: (double) b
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

单击此处查看代码图像

```
// Shared Method Names: Polymorphism

#import "Fraction.h"
#import "Complex.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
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
        [c1 print]; NSLog (@"   +"); [c2 print];
        NSLog (@"----------------");
        compResult = [c1 add: c2];
        [compResult print];
        NSLog (@"\n");

        // add and print 2 fractions
        [f1 print]; NSLog (@"   +"); [f2 print];
        NSLog (@"----------------");
        fracResult = [f1 add: f2];
        [fracResult print];
    }

    return 0;
}
```

### 程序 9.1 输出

```
18 + 2.5i
+
-5 + 3.2i
----------
13 + 5.7i

1/10
+
2/15
------
7/30
```

请注意，Fraction 和 Complex 类都包含 add: 和 print 方法。因此，在执行消息表达式时

```
compResult = [c1 add: c2];
[compResult print];
```

系统如何知道执行哪些方法？很简单：Objective-C 运行时知道第一条消息的接收者 c1 是一个 Complex 对象。因此，它会选择为 Complex 类定义的 add: 方法。

Objective-C 运行时系统还确定 compResult 是一个 Complex 对象，因此它会选择在 Complex 类中定义的 print 方法来显示加法结果。同样的讨论适用于以下消息表达式：

```
fracResult = [f1 add: f2];
[fracResult print];
```

### 注意

如第 13 章“底层 C 语言特性”中更详细地描述的那样，系统始终携带有关对象所属类的信息。这使得它可以在运行时而不是在编译时做出这些关键决策。

根据 f1 和 fracResult 的类，会选择 Fraction 类中相应的方法来计算消息表达式。

如前所述，跨不同类共享相同方法名称的能力称为多态。多态使你能够开发一组类，每个类都可以响应相同的方法名称。每个类定义都封装了响应该特定方法所需的代码，这使其独立于其他类定义。这还使你能够稍后添加可以响应同名方法的新类。

### 动态绑定和 id 类型

第 4 章“数据类型和表达式”简要介绍了 id 数据类型，并指出它是一种通用对象类型。也就是说，id 可用于存储属于任何类的对象。这种数据类型的真正威力在于在程序执行期间，以这种方式在变量中存储不同类型的对象。请研究程序 9.2 及其相关输出。

### 程序 9.2 测试程序 main.m

单击此处查看代码图像

```
// Illustrate Dynamic Typing and Binding

#import "Fraction.h"
#import "Complex.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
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
    }

    return 0;
}
```

### 程序 9.2 输出

```
2/5
10 + 2.5i
```

变量 dataValue 被声明为 id 对象类型。因此，dataValue 可用于保存程序中任何类型的对象。请注意，声明行中未使用星号：

```
id dataValue;
```

Fraction f1 被设置为 2/5，复数 c1 被设置为 (10 + 2.5i)。赋值

```
dataValue = f1;
```

将 Fraction f1 存储在 dataValue 中。那么，你可以对 dataValue 做什么？嗯，你可以使用 dataValue 调用任何可用于 Fraction 对象的方法，即使 dataValue 的类型是 id 而不是 Fraction。但是，如果 dataValue 可以存储任何类型的对象，系统如何知道调用哪个方法？也就是说，当它遇到消息表达式

```
[dataValue print];
```

它如何知道调用哪个 print 方法？你为 Fraction 和 Complex 类都定义了 print 方法。

如前所述，答案在于 Objective-C 系统始终跟踪对象所属的类。这也在于动态类型和动态绑定的概念。也就是说，系统会在运行时而不是在编译时动态决定对象的类以及因此要调用哪个方法。

因此，在程序执行期间，系统在向 dataValue 发送 print 消息之前，会先检查 dataValue 内部存储的对象的类。在程序 9.2 的第一种情况中，该变量包含一个 Fraction 对象，因此使用 Fraction 类中定义的 print 方法。这由程序的输出验证。

在第二种情况下，会发生同样的事情。首先，复数 c1 被赋值给 dataValue。接下来，执行以下消息表达式：

```
[dataValue print];
```

这一次，因为 dataValue 包含属于 Complex 类的对象，所以会选择该类中相应的 print 方法来执行。

这是一个简单的示例，但你可以将此概念推广到更复杂的应用中。当与多态结合时，动态绑定和动态类型使你能够轻松编写代码，这些代码可以向不同类的对象发送相同的消息。

例如，考虑一个可用于在屏幕上绘制图形对象的 draw 方法。你可能为每个图形对象（如文本、圆形、矩形、窗口等）定义了不同的 draw 方法。例如，如果要绘制的特定对象存储在名为 currentObject 的 id 变量中，你可以简单地通过向其发送 draw 消息来在屏幕上绘制它：

```
[currentObject draw];
```

你甚至可以先对其进行测试，以确保 currentObject 中存储的对象确实响应 draw 方法。你将在本章后面的“询问关于类的问题”部分中看到如何执行此操作。

### 编译时与运行时检查

因为 id 变量中存储的对象类型在编译时可能不确定，因此某些测试会推迟到运行时（即程序执行期间）进行。

考虑以下代码序列：

单击此处查看代码图像

```
Fraction *f1 = [[Fraction alloc] init];
```





[f1 setReal: 10.0 andImaginary: 2.5];

回顾一下，setReal:andImaginary: 方法适用于复数而非分数，因此在编译包含该行的程序时会发出以下消息：

'Fraction' may not respond to 'setReal:andImaginary:'

Objective-C 编译器知道 f1 是一个 Fraction 对象，因为它是以这种方式声明的。它还知道，当它看到消息表达式

[f1 setReal: 10.0 andImaginary: 2.5];

时，Fraction 类没有 setReal:andImaginary: 方法（也没有继承此方法）。因此，它会发出先前显示的警告消息。

现在考虑以下代码序列：

id dataValue = [[Fraction alloc] init];
[dataValue setReal: 10.0 andImaginary: 2.5];

这些行不会从编译器产生警告消息，因为编译器在处理源文件时不知道 dataValue 内部存储的是什么类型的对象。（不，编译器看不到之前有一个 Fraction 对象被存储在该变量中！）

直到运行包含这些行的程序时，才会报告错误消息。程序会崩溃，错误包含一堆行，其中一行如下所示：

-[Fraction setReal:andImaginary:]: unrecognized selector sent to instance 0x103f00

当程序执行时，系统首先检查 dataValue 内部存储的对象类型。因为 dataValue 中存储了一个 Fraction，运行时系统会查找为 Fraction 类定义的 setReal:andImaginary: 方法。因为找不到这样的方法，所以会发出先前显示的错误消息，并且程序终止。

## id 数据类型和静态类型

如果 id 数据类型可以用于存储任何对象，为什么不把所有对象都声明为 id 类型呢？出于几个原因，你不想养成过度使用这种通用类数据类型的习惯。

首先，当你将变量定义为特定类的对象时，你正在使用所谓的静态类型。单词 static 指的是将存储在变量中的对象类型显式声明这一事实。因此，存储在该类型中的对象的类是预先确定的，或者说是静态的。当你使用静态类型时，编译器会尽力确保变量在整个程序中被一致地使用。编译器可以检查，以确保应用于对象的方法是由该类定义或继承的；如果不是，它会发出警告消息。因此，当你在程序中声明一个名为 myRect 的 Rectangle 变量时，编译器会检查你在 myRect 上调用的任何方法是否在 Rectangle 类中定义或从其超类继承。

## 注意

你还可以通过将方法名指定为变量来调用对象上的方法，如本章后面所述。在这种情况下，编译器无法为你检查方法参数或返回类型。

但是，如果这个检查在运行时无论如何都会为你执行，为什么还要关心静态类型呢？你关心是因为在程序的编译阶段发现错误，总比在执行阶段发现要好。如果你把它留到运行时，当错误发生时，你甚至可能不是运行程序的人。如果你的程序投入生产，某个可怜的、毫无戒心的用户可能会在运行程序时发现，某个特定对象不认识某个方法，导致程序在她那里崩溃。

使用静态类型的另一个原因是它使你的程序更易读。考虑以下声明：

id f1;

与

Fraction *f1;

相比。

你认为哪个更易理解——也就是说，哪个更清楚地说明了变量 f1 的预期用途？静态类型与有意义的变量名（我们在前面的示例中故意没有选择）的结合，可以很大程度上使你的程序更具自我文档化特征。

## 注意

你不能将点运算符与 id 变量一起使用；如果你尝试这样做，编译器会报错。

## 动态类型下的参数和返回类型

如果你使用动态类型来调用方法，请注意以下规则：如果同名方法在多个类中实现，则每个方法必须在每个参数的类型和返回值的类型上保持一致，以便编译器可以为你的消息表达式生成正确的代码。

编译器会对其所见的每个类声明进行一致性检查。如果一个或多个方法在参数类型或返回类型上存在冲突，编译器会发出警告消息。例如，Fraction 和 Complex 类都包含 add: 方法。但是，Fraction 类将其参数作为 Fraction 对象并返回一个 Fraction 对象，而 Complex 类则接受并返回一个 Complex 对象。如果 frac1 和 myFract 是 Fraction 对象，而 compl 和 myComplex 是 Complex 对象，那么诸如

result = [myFract add: frac1];

和

![](img/5c938370611bc26a999128688b854a97_191_0.png)

result = [myComplex add: compl];

之类的语句不会造成任何问题。这是因为，在这两种情况下，消息的接收者都是静态类型的，编译器可以检查方法在接收者类中定义时的一致性使用。

如果 dataValue1 和 dataValue2 是 id 变量，则语句

![](img/5c938370611bc26a999128688b854a97_191_1.png)

result = [dataValue1 add: dataValue2];

会导致编译器生成代码，通过做出假设将参数传递给 add: 方法并处理其返回值。

在运行时，Objective-C 运行时系统将检查 dataValue1 内部存储的对象的实际类，并从正确的类中选择适当的方法来执行。但是，在更一般的情况下，编译器可能会生成错误的代码来将参数传递给方法或处理其返回值。例如，如果一个方法将对象作为其参数，而另一个方法将浮点值作为其参数，就会发生这种情况。或者，如果一个方法返回对象，而另一个方法返回整数，也是如此。如果两个方法之间的不一致仅仅是不同类型的对象（例如，Fraction 的 add: 方法将 Fraction 对象作为其参数并返回一个，而 Complex 的 add: 方法接受并返回一个 Complex 对象），编译器仍然会生成正确的代码，因为内存地址（即指针）无论如何都作为对象的引用传递。

## 询问关于类的问题

当你开始处理可能包含不同类对象的变量时，你可能需要提出诸如以下的问题：

- 这个对象是矩形吗？
- 这个对象支持 print 方法吗？
- 这个对象是 Graphics 类的成员或其后代之一吗？

然后，你可以使用这些问题的答案来执行不同的代码序列、避免错误，或在程序执行时检查程序的完整性。

表 9.1 总结了 NSObject 类支持的一些基本方法，用于提出这些类型的问题。在此表中，class-object 是一个类对象（通常通过 class 方法生成），selector 是 SEL 类型的值（通常通过 @selector 指令创建）。

| 方法 | 问题或操作 |
| :--- | :--- |
| - (BOOL) isKindOfClass: class-object | 该对象是 class-object 的成员或后代吗？ |
| - (BOOL) isMemberOfClass: class-object | 该对象是 class-object 的成员吗？ |
| - (BOOL) respondsToSelector: selector | 该对象能否响应 selector 指定的方法？ |
| + (BOOL) instancesRespondToSelector: selector | 指定类的实例能否响应 selector？ |
| + (BOOL) isSubclassOfClass: class-object | 该对象是指定类的子类吗？ |
| - (id) performSelector: selector | 应用 selector 指定的方法。 |
| - (id) performSelector: selector withObject: object | 应用 selector 指定的方法，并传递参数对象。 |
| - (id) performSelector: selector withObject: object1 withObject: object2 | 应用 selector 指定的方法，并传递参数对象1和对象2。 |

## 表 9.1 用于处理动态类型的方法

此处未介绍其他方法。一种方法允许你询问对象是否符合某个协议（参见第 11 章，“分类和协议”）。其他方法允许你询问关于动态解析方法的问题（本文未介绍）。

要从类名或另一个对象生成类对象，你向它发送 class 消息。因此，要从名为 Square 的类获取类对象，你编写以下内容：

[Square class]

如果 mySquare 是 Square 对象的实例，你通过编写以下内容来获取其类：

[mySquare class]

要查看变量 obj1 和 obj2 中存储的对象是否来自同一个类，你编写以下内容：

if ([obj1 class] == [obj2 class])
...

要查看变量 myFract 是否是 Fraction 类对象，你测试表达式的结果，如下所示：

[myFract isMemberOfClass: [Fraction class]]

要生成表 9.1 中列出的所谓选择器之一，你将 @selector 指令应用于方法名。例如，以下内容为名为 alloc 的方法生成一个 SEL 类型的值，你知道该方法是从 NSObject 类继承的：



@selector (alloc)

以下表达式为你在 `Fraction` 类中实现的 `setTo:over:` 方法生成一个选择器。（请记住方法名称中的那些冒号字符。）

```
@selector (setTo:over:)
```

要查看 `Fraction` 类的实例是否响应 `setTo:over:` 方法，可以测试该表达式的返回值，如下所示：

```
[Fraction instancesRespondToSelector: @selector (setTo:over:)]
```

请记住，该测试涵盖继承的方法，而不仅仅是类定义中直接定义的方法。

`performSelector:` 方法及其变体（未在表 9.1 中显示）使你能够向对象发送消息，其中消息可以是存储在变量中的选择器。例如，请考虑以下代码序列：

```
SEL     action;
id      graphicObject;
...
action = @selector (draw);
...
[graphicObject performSelector: action];
```

在此示例中，由 `SEL` 变量 `action` 指示的方法会发送到存储在 `graphicObject` 中的任何图形对象。presumably，该操作在程序执行期间可能会有所变化——也许基于用户的输入——尽管我们将该操作显示为 `draw`。首先要确保对象可以响应该操作，你可能希望使用类似以下的内容：

```
if ([graphicObject respondsToSelector: action] == YES)
    [graphicObject performSelector: action]
else
    // error handling code here
```

## 注意

`respondsToSelector:` 方法在 iOS 中被广泛用于实现 *委托* 的概念。如你在第 10 章“更多关于变量和数据类型”中将学到的，系统通常会让你在类中实现一个或多个方法来处理某些事件或提供某些信息（例如表格中的节数）。为了确定你是否确实实现了特定方法，系统会使用 `respondsToSelector:` 来查看是否可以将事件的处理委托给你的方法。如果你没有实现该方法，系统会自行处理该事件，执行定义的默认行为。

你还可以采用其他策略：可以使用 `forwardInvocation:` 方法将消息转发给另一个对象来处理，但介绍如何做到这一点超出了本文的范围。

## 程序 9.3

```
#import "Square.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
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
            NSLog (@"Square responds to alloc method");

        // instancesRespondTo:

        if ([Rectangle instancesRespondToSelector: @selector (setSide:)] == YES)
            NSLog (@"Instances of Rectangle respond to setSide: method");

        if ([Square instancesRespondToSelector: @selector (setSide:)] == YES)
            NSLog (@"Instances of Square respond to setSide: method");

        if ([Square isSubclassOfClass: [Rectangle class]] == YES)
            NSLog (@"Square is a subclass of a rectangle");
    }
    return 0;
}
```

请确保使用在第 8 章中介绍的 Square、Rectangle 和 XYPoint 类的实现文件来构建此程序。

### 程序 9.3 输出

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

程序 9.3 的输出应该很清楚。请记住，isMemberOfClass: 测试类中的直接成员身份，而 isKindOfClass: 检查继承层次结构中的成员身份。因此，mySquare 是 Square 类的成员——但它也是 Square、Rectangle 和 NSObject 的“一种”，因为它存在于该类层次结构中。（显然，所有对象在对 NSObject 类进行 isKindOf: 测试时都应该返回 YES，除非你定义了新的根对象。）

测试

```
if ( [Square respondsToSelector: @selector (alloc)] == YES )
```

测试 Square 类是否响应类方法 alloc，它确实响应，因为它是从根对象 NSObject 继承的。请注意，你始终可以在消息表达式中直接使用类名作为接收者，在前面的表达式中不必这样写（当然，如果你愿意也可以）：

```
[Square class]
```

这是唯一可以这样做的地方。在其他地方，你需要应用类方法来获取类对象。

## 使用 @try 进行异常处理

良好的编程实践要求你尝试预见程序中可能出现的问题。你可以通过测试可能导致程序异常终止的条件并处理这些情况来做到这一点，例如记录一条消息并优雅地终止程序或采取其他纠正措施。例如，你在本章前面已经了解了如何测试对象是否响应特定消息。在错误避免的情况下，在程序执行期间执行此测试可以使你避免向对象发送无法识别的消息。当尝试发送此类无法识别的消息时，你的程序通常会立即终止，抛出所谓的异常。

请查看程序 9.4。Fraction 类中没有定义名为 noSuchMethod 的方法。当你编译程序时，会收到相关警告消息。

### 程序 9.4

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *f = [[Fraction alloc] init];
        [f noSuchMethod];
        NSLog (@"Execution continues!");
    }
    return 0;
}
```

尽管收到警告消息，你仍可以运行程序。如果这样做，你可以预期程序会异常终止，并显示与程序 9.4 中类似的错误。

### 程序 9.4 输出

```
*** Terminating app due to uncaught exception 'NSInvalidArgumentException', reason:
'-[Fraction noSuchMethod]: unrecognized selector sent to instance 0x103f00'
*** Call stack at first throw:
```

为了避免在这种情况下程序异常终止，你可以将一条或多条语句放入特殊语句块中，其格式如下：

```
@try {
    statement
    statement
    ...
}
@catch (NSException *exception) {
    statement
```



语句
} ...

执行将正常进行，@try 块中的每个 _语句_ 都是如此。但是，如果块中的某个语句抛出异常，执行不会终止，而是立即转到 @catch 块，并在其中继续。在该块中，您可以处理异常。这里一组合理的操作顺序是记录错误消息、清理并终止执行。

程序 9.5 说明了异常处理。其后是程序的输出。

## 程序 9.5 异常处理

点击此处查看代码图像

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv []) {
    @autoreleasepool {
        NSArray *myArray = [NSArray array];
        @try {
            [myArray objectAtIndex: 2];
        }
        @catch (NSException *exception) {
            NSLog (@"Caught %@%@", exception.name, exception.reason);
        }
        NSLog (@"Execution continues");
    }
    return 0;
}
```

## 程序 9.5 输出

点击此处查看代码图像

```
Caught NSRangeException*** -[__NSArrayI objectAtIndex:]: index 2 beyond bounds for empty array
Execution continues
```

程序 9.5 设置了一个数组，您将在第 15 章“Numbers, Strings, and Collections”中学习如何执行此操作。然后，它尝试使用 NSArray 类的 objectAtIndex: 方法引用数组中不存在的元素。这会导致发生异常。

当异常发生时，将执行 @catch 块。一个包含异常信息的 NSException 对象将作为参数传入此块。如您所见，name 方法检索异常的名称，reason 方法提供原因（运行时系统也之前自动打印过）。

在 @catch 块中的最后一条语句执行完毕后（此处只有一条），程序将继续执行紧随块之后的语句。在此例中，我们执行一个 NSLog 调用以验证执行已继续且未终止。

这是一个简单示例，用于说明如何在程序中捕获异常。可以使用 @finally 块来包含无论 @try 块中的语句是否抛出异常都要执行的代码。

@throw 指令使您能够抛出自己的异常。您可以使用它来抛出特定异常，或在 @catch 块内抛出将您带入该块的同一异常，如下所示：

```
@throw;
```

在您自己处理完异常后（例如，在执行清理工作之后），您可能希望这样做。然后，您可以让系统为您处理其余工作。

您可以拥有多个按顺序排列的 @catch 块，以捕获和处理不同类型的异常。

一般而言，您不希望程序运行时发生异常。因此，在错误发生之前进行测试，而不是在错误发生后捕获它们，被认为是更好的编程实践。在方法中测试错误并返回某个值作为错误指示符，也比抛出异常更好。强烈建议，如果您捕获异常，其目的应仅限于清理并终止您的应用程序。为什么？因为 Apple 不保证在抛出异常后，您的应用程序会处于可继续执行程序的明确状态。

## 练习

- 1. 如果在执行加法后将消息表达式

```
[compResult reduce];
```

插入到程序 9.1 中，会发生什么？尝试一下并查看结果。

- 2. 如程序 9.2 中所定义的 id 变量 dataValue，能否赋值为您在第 8 章中定义的 Rectangle 对象？也就是说，语句

点击此处查看代码图像

```
dataValue = [[Rectangle alloc] init];
```

是否有效？为什么或为什么不？

- 3. 为您在第 8 章中定义的 XYPoint 类添加一个 print 方法。使其以 (x, y) 格式显示点。然后修改程序 9.2 以包含一个 XYPoint 对象。让修改后的程序创建一个 XYPoint 对象，设置其值，将其赋值给 id 变量 dataValue，然后显示其值。

- 4. 基于本章中关于参数和返回类型的讨论，修改 Fraction 和 Complex 类中的两个 add: 方法，使其接受并返回 id 对象。然后编写一个程序，包含以下代码序列：

点击此处查看代码图像

```
result = [dataValue1 add: dataValue2];
[result print];
```

在此处，result、dataValue1 和 dataValue2 都是 id 对象。请确保在程序中适当地设置 dataValue1 和 dataValue2。

## 注意

您将不得不将方法名称改为 add: 以外的名称。这是因为系统的 NSObjectController 类也有一个 add: 方法。如本章“带动态类型的参数和返回类型”一节中所述，如果不同类中存在多个同名方法，且接收器的类型在编译时未知，编译器将执行一致性检查，以确保同名方法的参数和返回类型一致。

- 5. 鉴于您在本教材中一直使用的 Fraction 和 Complex 类定义以及以下定义

点击此处查看代码图像

```
Fraction *fraction = [[Fraction alloc] init];
Complex *complex = [[Complex alloc] init];
id      number = [[Complex alloc] init];
```

确定以下消息表达式的返回值。然后将它们输入程序以验证结果。

点击此处查看代码图像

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
[[number class] respondsToSelector: @selector (alloc)];
```

# 10. 变量和数据类型进阶

本章更详细地介绍了变量作用域、对象的初始化方法以及数据类型。

对象的初始化值得特别关注，我们将在此进行介绍。

我们在第 7 章“类进阶”中简要讨论了实例变量的作用域以及静态变量和局部变量。在此，我们将更多地讨论静态变量，并介绍全局变量和外部变量的概念。此外，您可以向 Objective-C 编译器提供某些指令，以更精确地控制实例变量的作用域。我们也将在本章中介绍这些指令。

枚举数据类型使您能够为仅用于存储指定值列表的数据类型定义名称。Objective-C 语言的 typedef 语句允许您为内置或派生数据类型分配自己的名称。最后，我们将更详细地描述 Objective-C 编译器在表达式求值过程中转换数据类型时所遵循的确切步骤。

### 初始化对象

您以前见过这种模式：分配对象的新实例，然后使用类似以下的熟悉序列对其进行初始化：

点击此处查看代码图像

```
Fraction *myFract = [[Fraction alloc] init];
```

此处我们没有编写自己的 init 方法；我们使用从父类 NSObject 继承的方法。

调用这两个方法后，您通常会为新对象赋一些值，如下所示：

```
[myFract setTo: 1 over: 3];
```

初始化对象然后为其设置一些初始值的过程通常合并为一个方法。例如，您可以定义一个 initWith:over: 方法，用于初始化分数并将其分子和分母设置为提供的两个参数。

包含许多方法和实例变量的类通常也有多个初始化方法。例如，Foundation 框架的 NSArray 类包含以下六个额外的初始化方法：

- - initWithArray:
- - initWithArray:copyItems:
- - initWithContentsOfFile:
- - initWithContentsOfURL:
- - initWithObjects:
- - initWithObjects:count:

数组可能会被分配，然后使用类似以下的序列进行初始化：

点击此处查看代码图像

```
myArray = [[NSArray alloc] initWithArray: myOtherArray];
```

类中所有初始化器均以 init... 开头是常见做法。如您所见，NSArray 的初始化器遵循此约定。您应遵循以下两种策略


编写初始化方法时。

可能会有这样的情况：你希望在类中的某个对象被初始化时做一些特别的事情。例如，这是创建类所使用并通过一个或多个实例变量引用的对象的完美位置。我们的 Rectangle 类就是一个完美的示例；在 init 方法中分配矩形的 XYPoint 原点是合理的。要做到这一点，我们只需重写继承的 init 方法。

你使用重写 init 的标准“模板”，它看起来像这样：

单击此处查看代码图片

```
- (instancetype) init
{
    self = [super init];
    if (self) {
        // Initialization code here.
    }
    return self;
}
```

此方法首先调用父类初始化器。执行父类的初始化器可确保任何继承的实例变量都已正确初始化。

你必须将执行父类 init 方法的结果重新赋值给 self，因为初始化器有权更改对象在内存中的位置（这意味着其引用将会改变）。

如果父类的初始化成功，则返回的值将非 nil，如 if 语句所测试。如注释所示，在随后的块中，你可以放置针对对象的自定义初始化代码。这通常涉及分配和初始化类中的实例变量。

## 注意

特殊类型 instancetype 表示 init 方法的返回类型将与它正在初始化的对象类型相同（即 init 消息的接收者）。这有助于编译器检查你的程序并标记潜在的类型不匹配——它根据上下文确定返回对象的类；也就是说，如果你向新分配的 Fraction 对象发送 init 消息，编译器将推断该 init 方法（其返回类型声明为 instancetype 类型）返回的值将是一个 Fraction 对象。在过去，初始化方法的返回类型声明为 id 类型。当你考虑子类化时，这种新类型更有意义，因为继承的初始化方法无法显式定义它们将返回的对象类型。

如果你的类包含多个初始化器，其中一个应该是你的指定初始化器，所有其他初始化方法都应该使用它。通常，这是你最复杂的初始化器方法（通常是接受参数最多的那个）。创建指定初始化器将主要初始化代码集中在单个方法中。然后，任何子类化你的类的人都可以重写你的指定初始化器，以确保新实例被正确初始化。

基于上述讨论，你的 Fraction 类的初始化方法 initWith:over: 可能看起来像这样：

单击此处查看代码图片

```
-(instancetype) initWith:(int)n over:(int)d
{
    self = [super init];
    if (self)
        [self setTo:n over:d];
    return self;
}
```

在初始化 super（及其成功，由返回非零值表示）之后，你使用 setTo:over: 方法设置 Fraction 的分子和分母。与其他初始化方法一样，你需要返回初始化后的对象，你在这里就是这样做的。

## 程序 10.1

单击此处查看代码图片

```
#import "Fraction.h"
int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *a, *b;
        a = [[Fraction alloc] initWith: 1 over: 3];
        b = [[Fraction alloc] initWith: 3 over: 7];
        [a print];
        [b print];
    }
    return 0;
}
```

## 程序 10.1 输出

```
1/3
3/7
```

为了遵循前面关于指定初始化器的规则，你还应该在 Fraction 类中修改 init。如果你的类可能被子类化，这一点尤其重要。

init 方法可能如下所示：

单击此处查看代码图片

```
-(instancetype) init
{
    return [self initWith: 0 over: 0];
}
```

再次注意，`init` 被定义为返回 `instancetype` 类型。这是为可能被子类化的类编写 `init` 方法的一般规则。在这种情况下，你不希望硬编码类名，因为子类将不会是与父类相同的类的对象。

当你的程序开始执行时，它会向所有类发送 initialize 方法。如果你有一个类及其关联的子类，父类会先收到该消息。此消息仅发送一次给每个类，并且保证在向类发送任何其他消息之前发送。其目的是让你在此时执行任何类初始化。例如，你可能希望在此时初始化与该类关联的一些静态变量。

## 作用域再探

你可以通过多种方式影响程序中变量的作用域。你可以使用实例变量，也可以使用定义在函数内部或外部的普通变量。在以下讨论中，我们使用术语 *模块* 来指代包含在单个源文件中的任意数量的方法或函数定义。

## 关于属性、合成访问器和实例变量的更多内容

广泛使用的约定是使用下划线 (_) 作为实例变量名称的首字符。因此，你在 Xcode 生成的模板代码中看到的以 _ 开头的任何引用都是直接按名称引用实例变量。

当你看到如下形式的 `@synthesize` 指令时

```
@synthesize window = _window;
```

它表示为名为 `window` 的属性合成 getter 和 setter，并将该属性与名为 `_window` 的实例变量关联（该变量不需要显式声明）。这有助于区分实例变量和属性的使用，并鼓励你通过 setter 和 getter 方法设置和获取实例变量的值。也就是说，编写如下内容

单击此处查看代码图片

```
[window makeKeyAndVisible]; // This won't work
```

将会失败，因为不存在名为 `window` 的实例变量。相反，你必须直接按名称调用实例变量，例如

```
[_window makeKeyAndVisible];
```

或者，更可取的是，使用访问器方法：

单击此处查看代码图片

```
[self.window makeKeyAndVisible];
```

如你所知，在实现部分中显式声明（或通过使用 `@synthesize` 指令隐式声明）的实例变量被设为私有，这意味着子类无法直接按名称访问它们。因此，子类别无他，只能使用继承的访问器方法来访问它们的值。

请记住，合成的方法可能会根据其属性执行额外工作（例如，管理内存、复制值等），而直接向实例变量赋值或从中检索值时不会发生这种情况。因此，属性和实例变量之间存在额外的抽象层。这种抽象层在访问实例变量时为系统提供了执行额外工作（你不一定需要意识到）的机会。

如前面在第 7 章中所述，你不需要使用 @synthesize 指令来合成访问器方法。当你简单地将它们声明为属性时，编译器会在没有此类指令的情况下生成这些方法。当编译器这样做时，它遵循前面提到的编码约定。

也就是说，如果你在 @interface 部分中编写此内容

单击此处查看代码图片

```
@property BOOL isFinishedFlag;
```

就好像你在 @implementation 部分中包含了以下内容：

单击此处查看代码图片

```
@synthesize isFinishedFlag = _isFinishedFlag;
```

因此，在这种情况下，底层实例变量名为 _isFinishedFlag，可以在实现部分中直接按名称引用，如下所示。例如

```
_isFinishedFlag = NO;
```

要通过属性的 setter 方法设置相同的值，你可以编写此内容：

```
self.isFinishedFlag = NO;
```

## 全局变量

如果你编写以下语句

```
int gMoveNumber = 0;
```

在程序开头——在任何方法、类定义或函数之外——则其值可以从该模块中的任何位置引用。在这种情况下，我们说 gMoveNumber 被定义为全局变量。按照惯例，小写 g 通常用作全局变量的首字母，以向程序读者指示其作用域。

实际上，对变量 gMoveNumber 的相同定义还使其值可从其他文件访问。具体来说，前面的语句将变量 gMoveNumber 定义不仅为全局变量，而且为外部全局变量。

外部变量是指其值可以被任何其他方法或函数访问和更改的变量。在想要访问外部变量的模块中，变量以正常方式声明，并在声明前放置关键字 extern。这向系统发出信号，表示要访问来自另一文件的全局定义变量。以下是如何将变量 gMoveNumber 声明为外部变量的示例：

```
extern int gMoveNumber;
```

出现前面声明的模块现在可以访问和修改 gMoveNumber 的值。其他模块也可以通过在文件中使用类似的 extern 声明来访问 gMoveNumber 的值。

使用外部变量时需要遵循的重要规则是：变量必须在你的源文件中的某个位置定义。这是通过在任何


方法或函数，并且*不*由关键字 `extern` 修饰，如下所示：

```
int gMoveNumber;
```

在这里，可以选择为变量分配一个初始值，如前面所示。

定义外部变量的第二种方法是在任何函数之外声明该变量，在声明前面放置关键字 `extern`，并为其显式分配一个初始值，如下所示：

```
extern int gMoveNumber = 0;
```

然而，这不是首选的做法，编译器会警告你，你同时声明了变量 `extern` 并为其赋值。这是因为使用 `extern` 关键字使其成为变量的声明，而不是定义。请记住，声明不会为变量分配存储空间，但定义会。前面的示例通过强制将声明视为定义（通过为其分配初始值）违反了此规则。

在处理外部变量时，你可以在多个地方将变量声明为 `extern`，但只能定义一次。

考虑一个小程序示例，以说明外部变量的用法。假设我们定义了一个名为 `Foo` 的类，并将以下代码输入到名为 `main.m` 的文件中：

单击此处查看代码图片

```
#import "Foo.h"
int gGlobalVar = 5;
int main (int argc, char *argv[])
{
    @autoreleasepool {
        Foo *myFoo = [[Foo alloc] init];
        NSLog (@"%i", gGlobalVar);
        [myFoo setgGlobalVar: 100];
        NSLog (@"%i", gGlobalVar);
    }
    return 0;
}
```

前面程序中全局变量 `gGlobalVar` 的定义使其值可被任何使用适当 `extern` 声明的方法（或函数）访问。假设你的 `Foo` 方法 `setgGlobalVar:` 如下所示：

单击此处查看代码图片

```
- (void) setgGlobalVar: (int) val
{
    extern int gGlobalVar;
    gGlobalVar = val;
}
```

该程序产生以下输出：

```
5
100
```

这验证了方法 `setGlobalVar:` 可以访问并更改外部变量 `gGlobalVar` 的值。

如果许多方法都需要访问 `gGlobalVar` 的值，那么在文件开头只进行一次 `extern` 声明会更容易。但是，如果只有一个方法或少数几个方法需要访问此变量，那么在每个此类方法中分别进行 `extern` 声明也是有道理的；这使程序更加有条理，并将特定变量的使用隔离到实际使用它的函数中。请注意，如果变量在包含访问该变量的代码的文件内定义，则不需要单独的 `extern` 声明。

## 静态变量

刚刚所示的示例违背了数据封装和良好面向对象编程技术的概念。然而，你可能需要处理其值在不同方法调用之间共享的变量。尽管将 `gGlobalVar` 作为 `Foo` 类的实例变量可能说不通，但更好的方法可能是通过将其访问限制为为该类定义的 setter 和 getter 方法，将其“隐藏”在 `Foo` 类中。

你现在知道，在方法之外定义的任何变量不仅是全局变量，也是外部变量。在许多情况下，你希望定义一个全局但不外部的变量。换句话说，你希望定义一个局限于特定模块（文件）的全局变量。如果除了特定类定义中包含的方法之外，没有其他方法需要访问该特定变量，那么以这种方式定义变量是有意义的。你可以通过在包含特定类实现的文件中将变量定义为 `static` 来实现这一点。

如果在任何方法（或函数）之外进行，以下语句使 `gGlobalVar` 的值可从定义出现的文件中的任何后续点访问，但不能从其他文件中包含的方法或函数访问：

```
static int gGlobalVar = 0;
```

请记住，类方法无法访问实例变量。（你可能想再想想为什么会这样。）然而，你可能希望类方法能够设置和访问变量。一个简单的例子是类分配器方法，你希望它跟踪已分配的对象数量。你可以通过在类的实现文件中设置静态变量来完成此任务。分配方法随后可以直接访问此变量，因为它不是实例变量。类的用户不需要知道此变量。因为它在实现文件中定义为静态变量，所以其作用域限制在该文件中。因此，用户无法直接访问它，数据封装的概念也未被违反。如果需要从类外部访问，你可以编写一个方法来检索此变量的值。

程序 10.2 通过添加两个新方法扩展了 `Fraction` 类定义。`allocF` 类方法分配一个新的 `Fraction` 并跟踪它分配了多少个 `Fraction`，而 `count` 方法返回该计数。请注意，后者也是一个类方法。它也可以实现为实例方法，但向类询问它分配了多少个实例，而不是将消息发送到类的特定实例，更有意义。

以下是要添加到 Fraction.h 头文件的两个新类方法的声明：

```
+(Fraction *) allocF;
+(int) count;
```

请注意，这里没有重写继承的 alloc 方法；相反，你定义了自己的分配器方法。你的方法将利用继承的 alloc 方法。将此代码放在你的 Fraction.m 实现文件中：

单击此处查看代码图片

```
static int gCounter;
@implementation Fraction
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

## 注意

> 重写 alloc 不被视为良好的编程实践，因为该方法涉及内存的物理分配。你不应该介入那个层面。

gCounter 的静态声明使其可被实现部分中定义的任何方法访问，但它不能从文件外部访问。allocF 方法只是递增 gCounter 变量，然后使用 alloc 方法创建一个新的 Fraction 并返回结果。count 方法只是返回计数器的值，从而将其直接访问与用户隔离开来。

请记住，这两个方法中不需要 extern 声明，因为 gCounter 变量是在文件中定义的。它只是帮助方法的读者理解正在访问在方法之外定义的变量。变量名中的 g 前缀对读者也起到同样的作用；因此，大多数程序员通常不包含 extern 声明。

程序 10.2 测试新方法。

## 程序 10.2

```
#import "Fraction.h"
int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *a, *b, *c;
        NSLog (@"Fractions allocated: %i", [Fraction count]);
        a = [[Fraction allocF] init];
        b = [[Fraction allocF] init];
        c = [[Fraction allocF] init];
        NSLog (@"Fractions allocated: %i", [Fraction count]);
    }
    return 0;
}
```

## 程序 10.2 输出

```
Fractions allocated: 0
Fractions allocated: 3
```

当程序开始执行时，gCounter 的值会自动设置为 0。（请记住，如果你想对类整体执行任何特殊初始化，例如将其他静态变量的值设置为非零值，可以重写继承的类 initialize 方法。）使用 allocF 方法分配（然后初始化）三个 Fraction 后，count 方法检索计数器变量，该变量正确设置为 3。如果你想重置计数器或将其设置为特定值，也可以向类添加 setter 方法。不过，对于此应用程序，你不需要这样做。

## 枚举数据类型

Objective-C 语言使你能够指定可以分配给变量的一系列值。枚举数据类型定义由关键字 enum 启动。紧随其后的是枚举数据类型的名称，然后是一组标识符（用一组花括号括起来），它们定义了可以分配给该类型的允许值。例如，以下语句定义了一个名为 flag 的数据类型：

```
enum flag { false, true };
```

理论上，该数据类型可以在程序中分配 true 和 false 值，不能有其他值。不幸的是，如果违反此规则，Objective-C 编译器不会生成警告消息。要声明变量为 enum flag 类型，你再次使用关键字 enum，后跟枚举类型名称，然后是变量列表。因此，以下语句定义了两个变量 endOfData 和 matchFound，它们的类型为 flag：

单击此处查看代码图像

```
enum flag endOfData, matchFound;
```

（理论上）只能将这些变量赋值为 true 和 false 这两个名称。因此，诸如下面这样的语句

```
endOfData = true;
```

以及

```
if ( matchFound == false )
...
```

是有效的。

如果希望将特定的整数值与枚举标识符关联，可以在定义数据类型时将整数赋给标识符。列表中随后出现的枚举标识符将被分配从指定整数值加一开始的连续整数值。

在以下定义中，定义了一个名为 direction 的枚举数据类型，其值为 up、down、left 和 right：

单击此处查看代码图像

```
enum direction { up, down, left = 10, right };
```

编译器将值 0 分配给 up，因为它在列表中排第一；将值 1 分配给 down，因为它排在下一位；将值 10 分配给 left，因为它被显式赋予了该值；并将值 11 分配给 right，因为它是列表中前一个枚举值的递增值。

枚举标识符可以共享相同的值。例如，在

单击此处查看代码图像

```
enum boolean { no = 0, false = 0, yes = 1, true = 1 };
```

将 no 或 false 中的任何一个值赋给 enum boolean 变量，都会将其值设为 0；将 yes 或 true 中的任何一个值赋给它，都会将其值设为 1。

作为枚举数据类型定义的另一个示例，以下定义了 enum month 类型，可赋给该类型变量的允许值为一年中的月份名称：

单击此处查看代码图像

```
enum month { january = 1, february, march, april, may, june, july,
august, september, october, november, december };
```

Objective-C 编译器实际上将枚举标识符视为整数常量。如果程序包含以下两行，则值 2 会被赋给 thisMonth（而不是名称 february）：

```
enum month thisMonth;
...
thisMonth = february;
```

程序 10.3 展示了一个使用枚举数据类型的简单程序。该程序读取一个月份编号，然后进入 switch 语句以查看输入的是哪个月。请记住，编译器将枚举值视为整数常量，因此它们是有效的 case 值。变量 days 被赋予指定月份的天数，并在退出 switch 后显示其值。包含一个特殊测试，以查看月份是否为二月。

## 程序 10.3

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

// print the number of days in a month
int main (int argc, char * argv[])
{
    @autoreleasepool {
        enum month { january = 1, february, march, april, may, june,
                     july, august, september, october, november,
                     december };
        enum month aMonth;
        int      days;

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
            NSLog (@"...or 29 if it's a leap year");

        return 0;
    }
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

单击此处查看代码图像

```
lastMonth = (enum month) (monthValue - 1);
```

如果不使用类型转换运算符，编译器（不幸的是）不会对此提出异议。

在使用带有枚举数据类型的程序时，尽量不要依赖枚举值被视为整数这一事实。相反，应将其视为不同的数据类型。枚举数据类型提供了一种将符号名称与整数关联的方法。如果随后需要更改该数字的值，只需在定义枚举的位置进行更改即可。如果基于枚举数据类型的实际值做出假设，则会丧失使用枚举的这一好处。

在定义枚举时，可以将整数数据类型与枚举名称关联。例如，以下定义将枚举类型 iPhoneModels 的底层数据类型设为 unsigned short int：

单击此处查看代码图像

```
enum iPhoneModels : unsigned short int { iPhone, iPhone3G,
iPhone3GS, iPhone4, iPhone4S, iPhone5, iPhone5C, iPhone5S };
```

已添加编译器选项 (-WConversion) 和 (-Wswitch)，以便在表达式中赋值和使用枚举以及在 switch 语句中使用枚举常量时提供更好的类型检查。

定义枚举数据类型时允许一些变体：可以省略数据类型的名称，并在定义类型时声明变量为特定的枚举数据类型。作为同时展示这两个选项的示例，语句

单击此处查看代码图像

```
enum { east, west, south, north } direction;
```

定义了一个（未命名的）枚举数据类型，其值为 east、west、south 或 north，并声明了一个名为 direction 的变量为该类型。

在块内定义枚举数据类型会将该定义的作用域限制在该块内。但是，在程序开头（任何块之外）定义枚举数据类型会使该定义对整个文件全局。

定义枚举数据类型时，必须确保枚举标识符在与同一作用域内定义的其他变量名和枚举标识符相比是唯一的。

## typedef 语句

Objective-C 提供了一种功能，使程序员可以为数据类型分配替代名称。这是通过名为 `typedef` 的语句完成的。以下语句将名称 `Counter` 定义为等同于 Objective-C 数据类型 `int`：

```
typedef int Counter;
```

随后可以声明变量为 `Counter` 类型，如下面的语句所示：

```
Counter j, n;
```

Objective-C 编译器将先前所示的变量 `j` 和 `n` 的声明视为普通整数变量。在此情况下使用 `typedef` 的主要优势在于它为变量定义增加了可读性。对 `j` 和 `n` 的定义清楚地说明了这些变量在程序中的预期用途。以传统方式将它们声明为 `int` 类型并不会使这些变量的预期用途变得清晰。

以下 `typedef` 定义了一个名为 `NumberObject` 的类型，使其为 `NSNumber` 对象：

```
typedef NSNumber *NumberObject;
```

随后声明为 `NumberObject` 类型的变量，如

```
NumberObject myValue1, myValue2, myResult;
```

会被视为在程序中以常规方式声明：

```
NSNumber *myValue1, *myValue2, *myResult;
```

要使用 `typedef` 定义新类型名，请遵循以下步骤：

- 1. 编写语句，仿佛正在声明所需类型的变量。
- 2. 在通常出现声明变量名称的位置，替换为新类型名。
- 3. 在所有内容前面，放置关键字 `typedef`。

作为此过程的示例，要定义一个名为 `Direction` 的类型，使其成为由 east、west、north 和 south 方向组成的枚举数据类型，请写出枚举类型定义，并将名称 `Direction` 替换为通常出现变量名的位置。在所有内容前面，放置关键字 `typedef`：

```
typedef enum { east, west, south, north } Direction;
```

有了这个 `typedef`，随后可以声明变量为 `Direction` 类型，如


如下所示：

```
Direction step1, step2;
```

## 数据类型转换

第 4 章“数据类型和表达式”简要说明了，在求值表达式时，系统有时会隐式进行转换。你曾考察过涉及 float 和 int 数据类型的情况。你了解到，涉及 float 和 int 的运算会作为浮点运算执行，整数数据项会自动转换为浮点数。

你还了解到，可以使用类型转换运算符来显式指定转换。因此，假设 total 和 n 都是整数变量

```
average = (float) total / n;
```

在执行运算之前，变量 total 的值会转换为 float 类型，从而保证除法将作为浮点运算执行。

## 转换规则

Objective-C 编译器在求值由不同基本数据类型组成的表达式时，遵循非常严格的规则。

以下总结了在求值表达式中的两个操作数时，转换发生的顺序：

- 1. 如果任一操作数为 long double 类型，则另一个转换为 long double，且结果类型为 long double。
- 2. 如果任一操作数为 double 类型，则另一个转换为 double，且结果类型为 double。
- 3. 如果任一操作数为 float 类型，则另一个转换为 float，且结果类型为 float。
- 4. 如果任一操作数为 _Bool、char、short int 或位字段类型，或者为枚举数据类型，则将其转换为 int。
- 5. 如果任一操作数为 long long int 类型，则另一个转换为 long long int，且结果类型为 long long int。
- 6. 如果任一操作数为 long int 类型，则另一个转换为 long int，且结果类型为 long int。
- 7. 如果执行到此步骤，则两个操作数均为 int 类型，且结果类型为 int。

这实际上是表达式中操作数转换步骤的简化版本。

当涉及无符号操作数时，规则会更加复杂，但对本教材而言，这里已经足够详细。

从这一系列步骤中可以意识到，只要到达某个步骤并指出“该类型即为结果类型”，转换过程就完成了。

为了举例说明如何遵循这些步骤，让我们来看看下面的表达式将如何求值，其中 f 定义为 float，i 定义为 int，l 定义为 long int，s 定义为 short int

```
f * i + l / s
```

首先考虑 f 与 i 的乘法，即 float 与 int 的乘法。根据步骤 3，由于 f 为 float 类型，另一个操作数 (i) 也会转换为 float 类型，且乘法结果的类型也为 float。

接下来，l 除以 s，即 long int 除以 short int。步骤 4 告诉你，short int 会被提升为 int。继续，步骤 6 显示，由于一个操作数 (l) 为 long int，另一个操作数会转换为 long int，且结果类型也为 long int。因此，此除法产生的值为 long int 类型，除法产生的任何小数部分都会被截断。

最后，步骤 3 表明，如果表达式中的一个操作数为 float 类型（如 f * i 的乘积），则另一个操作数会转换为 float 类型，且结果类型也为 float。因此，在 l 除以 s 之后，运算结果会转换为 float 类型，然后与 f 和 i 的乘积相加。因此，前面表达式的最终结果将是一个 float 类型的值。

请记住，类型转换运算符始终可以用于显式强制转换，从而控制特定表达式的求值方式。

因此，如果你不希望在前面的表达式求值中，l 除以 s 的结果被截断，可以将其中一个操作数强制转换为 float 类型，从而强制将求值作为浮点除法执行：

```
f * i + (float) l / s
```

在这个表达式中，l 在执行除法运算之前会转换为 float，因为类型转换运算符的优先级高于除法运算符。由于除法的一个操作数此时为 float 类型，另一个操作数 (s) 会自动转换为 float 类型，且结果类型也为 float。

## 位运算符

Objective-C 语言中的各种运算符用于处理表示整数值的特定位。表 10.1 列出了这些运算符。

| 符号 | 操作 |
|---|---|
| & | 按位与 |
| \| | 按位包含或 |
| ^ | 按位或 |
| ~ | 按位取反 |
| << | 左移 |
| >> | 右移 |

表 10.1 位运算符

### 注意

在 Objective-C 程序中，你可能很少甚至不会使用位运算符，尽管会在框架头文件中遇到它们。由于此内容对新程序员来说可能稍显晦涩，你可以先浏览本节，必要时稍后再回头查阅。

表 10.1 中列出的所有运算符（除了取反运算符 ~ 之外）都是二元运算符，因此需要两个操作数。位运算可以对任何类型的整数值执行，但不能对浮点值执行。

在接下来的示例中，你需要学习如何在二进制表示法和十六进制表示法之间进行转换。一个十六进制（基数为 16）数字由 4 位组成。表 10.2 展示了如何在这两种基数之间进行转换。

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

表 10.2 二进制、十进制和十六进制等效值

### 按位与运算符

当对两个值进行按位与运算时，会逐位比较它们的二进制表示。如果第一个值和第二个值中对应的位均为 1，则结果中对应的位位置产生 1；其他情况均产生 0。如果 b1 和 b2 表示两个操作数的对应位，则下表（称为真值表）显示了 b1 与 b2 按位与运算在所有可能值下的结果。

| b1 | b2 | b1 & b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

例如，如果 w1 和 w2 被定义为 short int，且 w1 设置为十六进制 15，w2 设置为十六进制 0c，则以下 C 语句将值 0x04 赋给 w3：

```
w3 = w1 & w2;
```

如果将 w1、w2 和 w3 的值视为二进制数，可以更容易地看出这一点。假设你正在处理 16 位的 short int 大小：

单击此处查看代码图像

```
w1      0000 0000 0001 0101   0x15
w2      0000 0000 0000 1100   & 0x0c
w3      0000 0000 0000 0100   0x04
```

按位与运算常用于掩码操作。也就是说，可以使用此运算符轻松地将数据项中的特定位设置为 0。例如，以下语句将 w1 与常数 3 按位与后的值赋给 w3：

```
w3 = w1 & 3;
```

这会将 w3 中除了最右侧 2 位之外的所有位设置为 0，并保留 w1 中的最右侧 2 位。

与 Objective-C 中的所有二元算术运算符一样，二元位运算符也可以通过添加等号用作赋值运算符。因此，语句

```
word &= 15;
```

执行的功能与

```
word = word & 15;
```

并将 word 中除了最右侧 4 位之外的所有位设置为 0。

### 按位包含或运算符

在 Objective-C 中，当对两个值进行按位包含或运算时，会再次逐位比较这两个值的二进制表示。这一次，如果第一个值或第二个值中某位为 1，则结果中对应位产生 1。包含或运算符的真值表如下所示。

| b1 | b2 | b1 \| b2 |





| | | |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

如果 w1 是等于十六进制 19 的 short int，且 w2 是等于十六进制 6a 的 short int，则 w1 和 w2 的按位包含或（bitwise inclusive-OR）产生的结果为十六进制 7b，如所示：

![](img/5c938370611bc26a999128688b854a97_217_0.png)

```
w1 0000 0000 0001 1001 0x19
w2 0000 0000 0110 1010 | 0x6a
--------------------- 
0000 0000 0111 1011 0x7b
```

按位包含或（常简称为按位或）用于将字中的某些指定位设置为 1。例如，以下语句将 w1 的三个最右侧位设置为 1，无论这些位在操作执行前的状态如何。

```
w1 = w1 | 07;
```

当然，你也可以在语句中使用特殊的赋值运算符，如下所示：

```
w1 |= 07;
```

说明包含或运算符使用的程序示例将在后面介绍。

## 按位异或运算符

按位异或运算符（常称为 XOR 运算符）的工作原理如下：对于两个操作数的对应位，如果其中一位是 1（但不是两位都是 1），则结果的对应位为 1；否则为 0。该运算符的真值表如下所示。

| b1 | b2 | b1 ^ b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

如果 w1 和 w2 分别设置为十六进制 5e 和 d6，则 w1 与 w2 异或的结果将是十六进制 e8，如图所示：

![](img/5c938370611bc26a999128688b854a97_217_1.png)

```
w1 0000 0000 0101 1110 0x5e
w2 0000 0000 1101 0110 ^ 0xd6
--------------------- 
0000 0000 1110 1000 0xe8
```

## 按位取反运算符

按位取反运算符是一个一元运算符，其效果仅仅是“翻转”其操作数的位。操作数中每个为 1 的位都会变为 0，每个为 0 的位都会变为 1。此处提供真值表仅为了完整性。

| b1 | ~b1 |
|---|---|
| 0 | 1 |

如果 w1 是长度为 16 位的 short int，且设置为十六进制 a52f，则对该值取按位补码将产生十六进制 5ad0 的结果：

点击此处查看代码图像

| w1 | 1010 | 0101 | 0010 | 1111 | 0xa52f |
|---|---|---|---|---|---|
| ~w1 | 0101 | 1010 | 1101 | 0000 | 0x5ad0 |

当你不知道操作中所处理数量的精确位大小时，按位取反运算符非常有用，且使用它可以帮助使程序对整数数据类型的特定大小不那么依赖。例如，要将名为 w1 的 int 的低阶位设置为 0，可以将 w1 与一个由全 1 组成、仅最右侧位为单个 0 的 int 进行 AND 运算。因此，在整数由 32 位表示的机器上，像这样的 C 语句可以正常工作：

```
w1 &= 0xFFFFFFFE;
```

如果用以下语句替换前面的语句，w1 将在任何机器上与正确的值进行 AND 运算：

```
w1 &= ~1;
```

这是因为将计算 1 的按位补码，它将由尽可能多的左侧 1 位组成，以填充 int 的大小（在 64 位整数系统上为 63 个左侧位）。

现在是时候展示一个实际的程序示例，以说明各种位运算符的用法（参见程序 10.4）。

## 程序 10.4

点击此处查看代码图像

```
// Bitwise operators illustrated
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        unsigned int w1 = 0xA0A0A0A0, w2 = 0xFFFF0000,
                     w3 = 0x00007777;

        NSLog (@"%x %x %x", w1 & w2, w1 | w2, w1 ^ w2);
        NSLog (@"%x %x %x", ~w1, ~w2, ~w3);
        NSLog (@"%x %x %x %x", w1 ^ w1, w1 & ~w1, w1 | w2 | w3);
        NSLog (@"%x %x", w1 | w2 & w3, w1 | w2 & ~w3);
        NSLog (@"%x %x", ~(w1 & ~w2), ~(w1 | ~w2));
    }

    return 0;
}
```

## 程序 10.4 输出

```
a0a00000 ffffa0a0 5f5fa0a0
```

计算程序 10.4 中的每个操作，以验证你是否理解结果是如何得出的。

需要注意的是，在第四个 NSLog 调用中，按位 AND 运算符的优先级高于按位 OR 运算符，因为这一事实会影响表达式的结果值。

第五个 NSLog 调用说明了德摩根定律：~(~a & ~b) 等于 a | b，而 ~(~a | ~b) 等于 a & b。

## 左移运算符

对值执行左移操作时，值中包含的位将被字面意义上向左移动。与此操作相关的是要移动的位数（位）。通过数据项的高阶位移出的位会丢失，而 0 总是通过值的低阶位移入。因此，如果 w1 等于 3，则表达式

```
w1 = w1 << 1;
```

也可以表示为

```
w1 <<= 1;
```

将 3 向左移动一位，结果是 6 被赋值给 w1：

![](img/5c938370611bc26a999128688b854a97_219_0.png)

```
w1        ... 0000 0011  0x03
w1 << 1   ... 0000 0110  0x06
```

<< 运算符左侧的操作数是要移动的值，而右侧的操作数是要移动的位位数。如果我们将 w1 再向左移动一位，最终将得到十六进制 0c：

![](img/5c938370611bc26a999128688b854a97_219_1.png)

```
w1        ... 0000 0110  0x06
w1 << 1   ... 0000 1100  0x0c
```

## 右移运算符

顾名思义，右移运算符 >> 将值的位向右移动。从值的低阶位移出的位会丢失。对无符号值进行右移时，左侧（即通过高阶位）总是移入 0。对于有符号值，左侧移入的内容取决于被移动值的符号，也取决于该操作的实现方式。如果符号位为 0（表示值为正），则无论使用什么机器，都会移入 0。但是，如果符号位为 1，则在某些机器上会移入 1，而在其他机器上会移入 0。前一种操作称为算术右移，后一种称为逻辑右移。

## 注意

切勿对系统是实现算术右移还是逻辑右移做任何假设。对有符号值进行右移的程序可能在一个系统上运行正确，但在另一个系统上因这种假设而失败。

如果 w1 是一个以 32 位表示的 unsigned int，且 w1 设置为十六进制 F777EE22，则使用以下语句将 w1 向右移动一位：

```
w1 >>= 1;
```

将 w1 设置为十六进制 7BBBF711，如所示：

点击此处查看代码图像

```
w1     1111 0111 0111 1110 1110 0010 0010 0xF777EE22
w1 >>= 1 0111 1011 1011 1011 1111 0111 0001 0001 0x7BBBF711
```

如果 w1 被声明为（有符号）short int，则在某些计算机上会产生相同的结果；在其他计算机上，如果该操作作为算术右移执行，结果将是 FBBBF711。

请注意，如果尝试将值向左或向右移动的位数大于或等于数据项大小的位数，Objective-C 语言不会产生定义的结果。例如，在以 64 位表示整数的机器上，将整数向左或向右移动 64 位或更多位，并不能保证在程序中产生定义的结果。还请注意，如果按负数位移动值，结果同样未定义。

## 练习

- 1. 使用第 8 章“*继承*”中的 Rectangle 类，根据以下声明添加一个初始化器方法。（注意：请务必重写 init 以使用此初始化器。）

```
- (id) initWithWidth: (int) w andHeight: (int) h;
```

点击此处查看代码图像

- 2. 假设你将练习 1 中开发的方法标记为 Rectangle 类的指定初始化器，并基于第 8 章中的 Square 和 Rectangle 类定义，根据以下声明向 Square 类添加一个初始化器方法：

```
- (id) initWithSide: (int) side;
```

点击此处查看代码图像

- 3. 向 Fraction 类的 add: 方法添加一个计数器，以统计其被调用的次数。如何获取计数器的值？

- 4. 使用 typedef 和枚举数据类型，定义一个名为 Day 的类型，其可能值为周日、周一、周二、周三、周四、周五和周六。

- 5. 使用 typedef，定义一个名为 FractionObj 的类型，使你能够编写如下语句：

点击此处查看代码图像





Fraction *f1 = [[Fraction alloc] init],
         *f2 = [[Fraction alloc] init];

## 6. 基于以下定义

```objc
float f = 1.00;
short int i = 100;
long int l = 500L;
double d = 15.00;
```

根据本章中关于表达式操作数转换的七个步骤，确定以下表达式的类型和值：

- f + i
- l / d
- i / l + f
- i * i
- f / 2
- i / (d + f)
- l / (i * 2.0)
- l + i / (double) l

# 11. 分类和协议

在本章中，你将学习如何通过使用分类以模块化的方式向类添加方法，以及如何为其他人实现创建标准化的方法列表。

### 分类

有时，你可能正在使用某个类定义，并想要向其添加一些新方法。例如，你可能会为你的 `Fraction` 类决定，除了用于添加两个分数的 `add:` 方法外，还希望拥有用于减法、乘法和除法两个分数的方法。

作为另一个示例，假设你正在从事一个大型编程项目，作为该项目的一部分，你的小组正在定义一个包含许多不同方法的新类。你被分配了为该类编写处理文件的方法的任务。其他项目成员被分配了负责创建和初始化类的实例、对类中的对象执行操作以及在屏幕上绘制类对象表示的方法。

作为最后一个示例，假设你已经学习了如何使用框架库中的类（例如，Foundation 框架的名为 `NSArray` 的数组类），并意识到你希望该类实现了一个或多个方法。当然，你可以编写 `NSArray` 类的新子类并实现新方法，但也许存在更简单的方法。

解决所有这些情况的一个实用方案是 *分类*。分类为你提供了一种简单的方法，将类的定义模块化为相关方法的组或分类。它还为你提供了一种简单的方法来扩展现有类定义，而无需访问类的原始源代码，也无需创建子类。这是一个强大而又易于学习的概念。

让我们回到第一个案例，展示如何向 `Fraction` 类添加新分类来处理四种基本数学运算。我们先向你展示原始的 `Fraction` 接口部分：

单击此处查看代码图片

```objc
#import <Foundation/Foundation.h>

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

接下来，让我们从这个接口部分中删除 `add:` 方法，并将其添加到新分类中，同时添加你想要实现的其他三个数学运算。以下是你的新 `MathOps` 分类的接口部分示例：

单击此处查看代码图片

```objc
#import "Fraction.h"

@interface Fraction (MathOps)
-(Fraction *) add: (Fraction *) f;
-(Fraction *) mul: (Fraction *) f;
-(Fraction *) sub: (Fraction *) f;
-(Fraction *) div: (Fraction *) f;
@end
```

请注意，尽管这是一个接口部分定义，但它是对现有接口的扩展。因此，你必须导入原始接口部分，以便编译器了解 Fraction 类（除非你将新分类直接合并到原始 Fraction.h 头文件中，这是一个选项）。

在 #import 之后，你会看到以下行：

```objc
@interface Fraction (MathOps)
```

这告诉编译器，你正在为 Fraction 类定义一个新分类，其名称为 MathOps。分类名称位于类名后面的括号中。请注意，这里不列出 Fraction 的父类；编译器已经从 Fraction.h 中知道了。此外，你不需要像在之前定义的接口部分那样告诉它属性。这个接口部分告诉编译器，你正在名为 MathOps 的分类下为名为 Fraction 的类添加扩展。MathOps 分类包含四个实例方法：add:、mul:、sub: 和 div:。每个方法都以分数作为参数，并且也返回一个分数。

你可以将所有方法的定义放入单个实现部分中。也就是说，你可以在一个实现部分中定义 Fraction.h 接口部分中的所有方法以及 MathOps 分类中的所有方法。或者，你可以在单独的实现部分中定义分类的方法。在这种情况下，这些方法的实现部分还必须标识方法所属的分类。与接口部分一样，你通过将分类名称放在类名后面的括号内来实现这一点，如下所示：

![](img/5c938370611bc26a999128688b854a97_223_0.png)

```objc
@implementation Fraction (MathOps)
// code for category methods
...
@end
```

在程序 11.1 中，新 MathOps 分类的接口和实现部分连同测试例程一起分组到一个文件中。

## 程序 11.1 MathOps 分类和测试程序

![](img/5c938370611bc26a999128688b854a97_223_1.png)

```objc
#import "Fraction.h"
@interface Fraction (MathOps)
-(Fraction *) add: (Fraction *) f;
-(Fraction *) mul: (Fraction *) f;
-(Fraction *) sub: (Fraction *) f;
-(Fraction *) div: (Fraction *) f;
@end

@implementation Fraction (MathOps)
-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    Fraction *result = [[Fraction alloc] init];

    result.numerator = (self.numerator * f.denominator) +
                   (self.denominator * f.numerator);
    result.denominator = self.denominator * f.denominator;
    [result reduce];

    return result;
}

-(Fraction *) sub: (Fraction *) f
{
    // To sub two fractions:
    // a/b - c/d = ((a*d) - (b*c)) / (b * d)

    Fraction *result = [[Fraction alloc] init];

    result.numerator = (self.numerator * f.denominator) -
                   (self.denominator * f.numerator);
    result.denominator = self.denominator * f.denominator;
    [result reduce];

    return result;
}

-(Fraction *) mul: (Fraction *) f
{
    Fraction *result = [[Fraction alloc] init];

    result.numerator = self.numerator * f.numerator;
    result.denominator = self.denominator * f.denominator;
    [result reduce];

    return result;
}

-(Fraction *) div: (Fraction *) f
{
    Fraction *result = [[Fraction alloc] init];

    result.numerator = self.numerator * f.denominator;
    result.denominator = self.denominator * f.numerator;
    [result reduce];

    return result;
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *a = [[Fraction alloc] init];
        Fraction *b = [[Fraction alloc] init];
        Fraction *result;

        [a setTo: 1 over: 3];
        [b setTo: 2 over: 5];

        [a print]; NSLog (@" +"); [b print]; NSLog (@"-------");
        result = [a add: b];
        [result print];
        NSLog (@"\n");

        [a print]; NSLog (@" -"); [b print]; NSLog (@"-------");
        result = [a sub: b];
        [result print];
        NSLog (@"\n");

        [a print]; NSLog (@" *"); [b print]; NSLog (@"-------");
        result = [a mul: b];
        [result print];
        NSLog (@"\n");

        [a print]; NSLog (@" /"); [b print]; NSLog (@"-------");
        result = [a div: b];
        [result print];
        NSLog (@"\n");
    }
    return 0;
}
```

### 程序 11.1 输出

1/3
+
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

程序 11.1 将新分类的接口和实现部分放在与测试程序相同的文件中。如前所述，此分类的接口部分可以放在原始 Fraction.h 头文件中，以便所有方法都在一个位置声明，也可以放在其


自己的头文件。

> **注意**
>
> 按照惯例，类别的 `.h` 和 `.m` 文件的基本名称是类名，后跟加号，再后跟类别名称。在我们的示例中，我们会将类别的接口部分放在名为 `Fraction+MathOps.h` 的文件中，将实现部分放在名为 `Fraction+MathOps.m` 的文件中。

如果将类别放入主类定义文件中，该类的所有用户都可以访问类别中的方法。如果你没有能力直接修改原始头文件（例如，如第 II 部分“Foundation 框架”中所示，为库中的现有类添加类别），那么你别无选择，只能将其分开保存。

## 类扩展

一种特殊情况允许创建没有名称的类别；也就是说，在 `(` 和 `)` 之间不指定名称。这种特殊语法定义了所谓的 _类扩展_。当你像这样定义一个未命名的类别时，可以通过添加额外的实例变量和属性来扩展类。这对于命名的类别是不允许的。在类扩展中声明的方法在类的主实现部分中实现，而不是在单独的实现部分中。

类扩展很有用，因为它们的方法是私有的。因此，如果你需要编写一个只有类本身内部可以使用的数据和方法的类，类扩展可能正好合适。

> **注意**
>
> 这些方法是私有的，意味着它们不会在接口部分中公开。
>
> 但是，如果有人知道私有方法的名称，她仍然可以调用它。

回顾我们 `Fraction` 类中的 `reduce` 方法。假设你只希望 `Fraction` 类实现部分中定义的方法可以访问该 `reduce` 方法；也就是说，你不希望类的用户直接访问它。你可以通过从原始 `Fraction.h` 头文件中删除其声明，并将以下内容放入 `Fraction.m` 实现文件中，将该方法定义为私有：

[点击此处查看代码图片]

```
#import "Fraction.h"

// Make the reduce method private

@interface Fraction ()
- (void) reduce;
@end

// Define the methods for the Fraction class

@implementation Fraction
@synthesize numerator, denominator;

-(void) setNumerator: (int) n and Denominator: (int) d
{
 ...
}
...
@end
```

## 关于类别的一些说明

类别可以重写类中的另一个方法，但这被视为不良编程习惯。一方面，重写方法后，你将无法再访问原始方法。因此，你必须小心在替代方法中复制被重写方法的所有功能。如果你确实需要重写方法，子类化可能是正确的选择。如果你在子类中重写方法，仍然可以通过向 super 发送消息来引用父类的方法。因此，你不必了解被重写方法的所有细节；你可以只需调用父类的方法，并将自己的功能添加到子类的方法中。

你可以按照这里概述的规则拥有任意数量的类别。如果一个方法在多个类别中定义，语言不指定将使用哪一个。

请记住，通过类别添加新方法来扩展类会影响该类及其所有子类。例如，如果向根对象 NSObject 添加新方法，这可能会很危险，因为每个人都将继承这些新方法，无论这是否是你的本意。

你通过类别向现有类添加的新方法完全可以满足你的目的，但它们可能与类的原始设计或意图不一致。例如，通过添加新类别和一些方法将正方形变成圆形（诚然，这是一种夸张），这会模糊类的定义，并不是良好的编程实践。

另外，对象/类别命名对必须是唯一的。在给定的 Objective-C 命名空间中，只能存在一个名为 Utilities 的 NSString 类别。这可能会很棘手，因为 Objective-C 命名空间在程序代码和所有库、框架及插件之间共享。这对于编写屏幕保护程序、偏好设置面板和其他插件的 Objective-C 程序员尤其重要，因为他们的代码将被注入到他们不控制的应用程序或框架代码中。

## 协议与委托

协议是类之间共享的方法列表。协议中列出的方法没有相应的实现；它们旨由其他人（比如你）来实现。协议提供了一种定义一组以指定名称相关联的方法的方法。这些方法通常会有文档，以便你知道它们应如何执行，并且如果需要，可以在你自己的类定义中实现它们。

协议列出一组方法，其中一些你可以选择实现，而另一些是你必须实现的。如果你决定实现特定协议的所有必需方法，则据说你符合或采用该协议。你可以定义所有方法都是可选的协议，也可以定义所有方法都是必需的协议。

定义协议很简单：你只需使用 @protocol 指令，后跟协议名称（由你决定）。之后，你声明方法，就像在接口部分中声明方法一样。直到 @end 指令之前的所有方法声明都成为协议的一部分。

使用 Foundation 框架时，你会发现定义了多个协议。其中一个名为 NSCopying，它声明了一个方法，如果你的类要通过 copy（或 copyWithZone:）方法支持对象复制，则需要实现该方法。（第 18 章，“复制对象”详细介绍了复制对象的主题。）

NSCopying 协议在标准 Foundation 头文件 NSObject.h 中的定义如下：

[点击此处查看代码图片]

```
@protocol NSCopying
- (id)copyWithZone: (NSZone *) zone;
@end
```

如果在类中采用 NSCopying 协议，则必须实现名为 copyWithZone: 的方法。你通过在 @interface 行的一对尖括号（<...>）中列出协议名称来告诉编译器你正在采用协议。协议名称位于类名及其父类名称之后，如下所示：

[点击此处查看代码图片]

```
@interface AddressBook: NSObject <NSCopying>
```

这表明 AddressBook 是一个父类为 NSObject 的对象，并声明它符合 NSCopying 协议。因为系统已经知道协议中之前定义的方法（在此示例中，它从头文件 NSObject.h 中知道），所以你不需要在接口部分声明这些方法。但是，你需要在实现部分中定义它们。

在此示例中，在 AddressBook 的实现部分，编译器期望看到已定义 copyWithZone: 方法。

如果你的类采用多个协议，只需在尖括号内列出它们，并用逗号分隔：

[点击此处查看代码图片]

```
@interface AddressBook: NSObject <NSCopying, NSCoding>
```

这告诉编译器 AddressBook 类采用了 NSCopying 和 NSCoding 协议。同样，编译器期望看到这些协议列出的所有必需方法都已在 AddressBook 实现部分中实现。

如果你定义自己的协议，不必亲自实现它。但是，你在提醒其他程序员，如果他们想要采用该协议，则必须实现必需方法。这些方法可以从父类继承。因此，如果一个类符合 NSCopying 协议，其子类也符合（但这并不意味着这些方法在该子类中正确实现）。

你可以使用协议来定义你希望其他子类化你的类的人实现的方法。也许你可以为 GraphicObject 类定义一个 Drawing 协议；在其中，你可以定义 paint、erase 和 outline 方法：

```
@protocol Drawing
- (void) paint;
- (void) erase;
@optional
```


- (void) outline;
@end

作为 GraphicObject 类的创建者，你不一定想要实现这些绘图方法。但是，你希望指定那些子类化 GraphicObject 类的人需要实现的方法，以符合他试图创建的绘图对象的标准。

注意此处 @optional 指令的用法。该指令之后列出的任何方法都是可选的。也就是说，采用 Drawing 协议的人不必实现 outline 方法即可符合协议。（之后你可以通过在协议定义中使用 @required 指令，重新切换回列出必需的方法。）

### 注

不管怎么说，本意是这样。编译器允许你声明符合某个协议，只有在你未实现这些方法时才会发出警告消息。

因此，如果你创建一个名为 Rectangle 的 GraphicObject 子类，并宣传（即，文档化）你的 Rectangle 类符合 Drawing 协议，那么该类的用户就会知道他们可以向该类的实例发送 paint、erase 和（可能）outline 消息。

请注意，该协议不引用任何类；它是无类的。任何类都可以符合 Drawing 协议，而不仅仅是 GraphicObject 的子类。

你可以使用 conformsToProtocol: 方法来检查对象是否符合某个协议。例如，如果你有一个名为 currentObject 的对象，并想查看它是否符合 Drawing 协议，以便向其发送绘图消息，可以这样写：

```
id currentObject;
...
if ([currentObject conformsToProtocol: @protocol (Drawing)] == YES)
{
    // Send currentObject paint, erase and/or outline msgs
}...
```

此处使用的特殊 @protocol 指令接受一个协议名称并生成一个协议对象，这就是 conformsToProtocol: 方法所期望的参数。

要测试 currentObject 是否实现了可选的 outline 方法，可以这样写：

```
if ([currentObject respondsToSelector: @selector (outline)] == YES)
    [currentObject outline];
```

你可以通过在类型名称后的尖括号中包含协议名称，来借助编译器检查变量的符合性，如下所示：

```
id <Drawing> currentObject;
```

这告诉编译器，`currentObject` 将引用符合 `Drawing` 协议的对象。如果你将一个不符合 `Drawing` 协议的静态类型对象赋值给 `currentObject`（假设你有一个不符合的 `Square` 类），编译器会发出如下所示的警告消息：

```
warning: class 'Square' does not implement the 'Drawing' protocol
```

这里是编译器检查，因此将 `id` 变量赋值给 `currentObject` 不会生成此消息，因为编译器无法得知 `id` 变量中存储的对象是否符合 `Drawing` 协议。

如果变量将持有符合多个协议的对象，可以列出多个协议，如下行所示：

```
id <NSCopying, NSCoding> myDocument;
```

定义协议时，可以扩展现有协议的定义。此协议声明表示 `Drawing3D` 协议也采用 `Drawing` 协议：

```
@protocol Drawing3D <Drawing>
```

因此，任何采用 `Drawing3D` 协议的类都必须实现该协议列出的方法，以及 `Drawing` 协议中的方法。

分类也可以采用协议，如下所示：

```
@interface Fraction (Stuff) <NSCopying, NSCoding>
```

这里 `Fraction` 有一个名为 `Stuff` 的分类（好吧，这不是最好的命名选择），它采用了 `NSCopying` 和 `NSCoding` 协议。

如果你不想在公共 .h 文件中宣传你的类符合某个特定协议，可以改为在 .m 文件的分类扩展中列出该协议：

```
@interface ProfilePreviewController () <NavigationBarAdjustments>
...
@end
```

与类名一样，协议名称必须唯一。

## 委派

你也可以将协议视为两个类之间 *接口* 的定义。定义协议的类可以被视为将协议中方法所定义的工作 *委派* 给实现这些方法的类。这样一来，该类可以被定义得更通用，而由委托类响应某些事件或定义特定参数时采取具体操作。Cocoa 和 iOS 大量依赖这一委派概念。例如，当你在 iPhone 显示屏上设置表格时，会使用 `UITableView` 类。但该类不知道表格的标题、包含多少个分区或行，以及每一行（单元格）中应放置什么内容。因此，它通过定义名为 `UITableViewDataSource` 的协议，将该责任委派给你。当它需要信息时（例如，表格每个分区中有多少行），它会调用适当的方法（`tableView:numberOfRowsInSection:`），你必须在类中按照协议定义该方法。`UITableView` 类还定义了另一个名为 `UITableViewDelegate` 的协议。该协议中的方法定义了（among other things）当表格中某个特定行被选中时应采取什么操作（`tableView:didSelectRowAtIndexPath:`）。这个类不知道该采取什么操作，因此将该责任委派给你。

## 非正式协议

在阅读中，你可能会遇到 *非正式* 协议的概念。这实际上是一个列出一组方法但不实现它们的分类。几乎所有人都从同一个根对象继承，因此非正式分类通常为根类定义。有时非正式协议也被称为 *抽象* 协议。

如果你查看头文件 `<NSScriptWhoseTests.h>`，可能会发现一些看起来像这样的方法声明：

```
@interface NSObject (NSComparisonMethods)
- (BOOL)isEqualTo: (id)object;
- (BOOL)isLessThanOrEqualTo: (id)object;
- (BOOL)isLessThan: (id)object;
- (BOOL)isGreaterThanOrEqualTo: (id)object;
- (BOOL)isGreaterThan: (id)object;
- (BOOL)isEqualTo: (id)object;
- (BOOL)isNotEqualTo: (id)object;
- (BOOL)doesContain: (id)object;
- (BOOL)isLike: (NSString *)object;
- (BOOL)isCaseInsensitiveLike: (NSString *)object;
@end
```

这为 `NSObject` 类定义了一个名为 `NSComparisonMethods` 的分类。这个非正式协议列出了一组方法（此处列出了九个），这些方法可以作为该协议的一部分来实现。非正式协议实际上只不过是在一个名称下对方法进行分组。这从文档化和方法模块化的角度来说，在某种程度上有所帮助。

声明非正式协议的类不在类中实现这些方法，而选择实现这些方法的子类需要在其接口部分重新声明它们，并实现其中一个或多个。与正式协议不同，编译器对非正式协议不提供任何帮助；没有编译器的符合性或测试概念。

如果对象采用正式协议，则该对象必须符合协议中的所有必需消息。这可以在运行时和编译时强制执行。如果对象采用非正式协议，则该对象可能不需要采用协议中的所有方法，具体取决于协议。对非正式协议的符合性可以在运行时（通过 `respondsToSelector:`）强制执行，但在编译时不能。

### 注

先前描述的添加到 Objective-C 2.0 语言中的 `@optional` 指令旨在取代非正式协议的使用。你可以看到它在几个 UIKit 类中被使用。（UIKit 是 Cocoa Touch 框架的一部分。）

## 组合对象

你已经学习了通过子类化和使用分类等技术扩展类定义的几种方法。另一种技术涉及定义一个由一个或多个其他类的对象组成的类。这个新类的对象被称为 *组合对象*，因为它由其他对象组成。

例如，考虑你在第 8 章“继承”中定义的 `Square` 类。你将其定义为 `Rectangle` 的子类，因为你认识到正方形只是边长相等的矩形。当你定义子类时，它会继承父类的所有实例变量和方法。在某些情况下，这是不可取的（例如，父类中定义的一些方法可能不适合子类使用）。`Rectangle` 的 `setWidth:andHeight:` 方法被 `Square` 类继承，但其实际上不适用于正方形（尽管它能正常工作）。此外，当你创建子类时，必须确保所有继承的方法都能正常工作，因为该类的用户将能够访问它们。最后，子类依赖于父类。对父类的更改可能会无意中导致子类中的方法停止工作。

作为子类化的替代方案，你可以定义一个新类，将其一个实例变量设为你想要扩展的类的一个对象。然后，你只需在新类中定义适用于该类的那些方法。回到 `Square` 示例，以下是定义 `Square` 的另一种方式：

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

此处定义的 `Square` 类包含四个方法。与子类版本不同，子类版本可让你直接访问 `Rectangle` 的方法（`setWidth:`、`setHeight:`、`setWidth:andHeight:`、width 和 height），而这些方法不在此 `Square` 定义中。这很合理，因为在处理正方形时，这些方法确实不合适。





如果你以这种方式定义 `Square`，它就负责为其包含的矩形分配内存。例如，不重写方法的情况下，语句

![](img/5c938370611bc26a999128688b854a97_233_0.png)

```
Square *mySquare = [[Square alloc] init];
```

分配一个新的 `Square` 对象，但不会为其实例变量 `rect` 中存储的 `Rectangle` 对象分配内存。

一个解决方案是重写 `init` 或添加诸如 `initWithSide:` 之类的新方法来执行分配。该方法可以分配 `Rectangle rect` 并适当设置其边长。

在 `Square` 类中定义方法时，你仍然可以利用 `Rectangle` 的方法。例如，以下是实现 `area` 方法的方法：

```
- (int) area
{
    return [rect area];
}
```

实现其余方法留作练习（参见随后的练习 5）。

## 练习

- 1. 扩展程序 11.1 中的 `MathOps` 类别，以包含一个 `invert` 方法，该方法返回一个 `Fraction`，它是接收者的倒数。

- 2. 向 `Fraction` 类添加一个名为 `Comparison` 的类别。在此类别中，根据以下声明添加两个方法：

![](img/5c938370611bc26a999128688b854a97_233_1.png)

```
- (BOOL) isEqualTo: (Fraction *) f;
- (int) compare: (Fraction *) f;
```

第一个方法如果两个分数相同则应返回 YES，否则应返回 NO。比较分数时要小心。（例如，将 3/4 与 6/8 进行比较应返回 YES。）

第二个方法如果接收者小于参数所代表的分数则应返回 -1，如果两者相等则返回 0，如果接收者大于参数则返回 1。

- 3. 通过添加符合非正式协议 `NSComparisonMethods` 的方法来扩展 `Fraction` 类，该协议在本章前面列出。实现该协议的前六个方法（`isEqualTo:`、`isLessThanOrEqualTo:`、`isLessThan:`、`isGreaterThanOrEqualTo:`、`isGreaterThan:`、`isNotEqualTo:`）并对其进行测试。

- 4. 函数 `sin()`、`cos()` 和 `tan()` 是 C 标准库的一部分（`scanf()` 也是如此）。这些函数在系统头文件 `math.h` 中声明，当你导入 `Foundation.h` 时，该头文件会自动导入到你的程序中。

你可以使用这些函数分别计算其 `double` 参数的正弦、余弦或正切，该参数以弧度表示。结果也作为双精度浮点值返回。因此，你可以使用这一行来计算 `d` 的正弦，角度 `d` 以弧度表示：

```
result = sin(d);
```

向在第 6 章“决策制定”中定义的 Calculator 类添加一个名为 Trig 的类别。根据以下声明向此类别添加方法来计算正弦、余弦和正切：

- `- (double) sin;`
- `- (double) cos;`
- `- (double) tan;`

- 5. 鉴于本章关于复合对象的讨论以及以下接口和实现部分

单击此处查看代码图像：

```
@interface Square: NSObject
-(instancetype) initWithSide: (int) s;
-(void) setSide: (int) s;
-(int) side;
-(int) area;
-(int) perimeter;
@end
```

```
#import "Rectangle.h"
@implementation Square
{
    Rectangle *rect;
}
// Insert Square methods here
...
@end
```

完成 Square 的实现部分以及一个用于检查其方法的测试程序。

注意：请确保你也记得重写 init，因为 initWithSide: 将是你的指定初始化器。

# 12. 预处理器

预处理器提供了工具，使你能够开发更易于开发、读取、修改和移植到不同系统的程序。你还可以使用预处理器来定制 Objective-C 语言，以适应特定的编程应用程序或你自己的编程风格。

预处理器是 Objective-C 编译过程的一部分，它识别可以穿插在整个程序中的特殊语句。正如其名称所暗示的那样，预处理器实际上在分析 Objective-C 程序本身之前处理这些语句。预处理语句由磅符号（#）的存在来标识，该符号必须是行上的第一个非空格字符。如你将看到的，预处理语句的语法与普通 Objective-C 语句的语法略有不同。我们首先来看看 #define 语句。

### #define 语句

#define 语句的主要用途之一是为程序常量分配符号名称。预处理语句

```
#define TRUE 1
```

定义名称 TRUE 并使其等同于值 1。随后，名称 TRUE 可以在程序中任何可以使用常量 1 的地方使用。每当出现此名称时，预处理器会自动将其定义的值 1 替换到程序中。例如，你可能有以下使用定义名称 TRUE 的 Objective-C 语句：

```
gameOver = TRUE;
```

该语句将 TRUE 的值赋给 gameOver。你不需要关心你为 TRUE 定义的实际值，但因为你知道你将其定义为 1，所以前面的语句的效果是将 1 赋给 gameOver。预处理语句

```
#define FALSE 0
```

定义名称 FALSE 并使其在程序中的后续使用等同于指定值 0。因此，语句

```
gameOver = FALSE;
```

将 FALSE 的值赋给 gameOver，而语句

```
if ( gameOver == FALSE )
...
```

将 gameOver 的值与定义的 FALSE 值进行比较。

定义的名称不是变量。因此，除非替换定义值的结果是变量，否则你不能为其赋值。每当在程序中使用定义的名称时，预处理器会自动将 #define 语句中定义名称右侧出现的内容替换到程序中。这类似于使用文本编辑器进行查找和替换；在此例中，预处理器将所有定义名称的出现替换为其关联文本。

请注意，#define 语句具有特殊语法：不使用等号将值 1 赋给 TRUE。此外，语句末尾不出现 _不_ 分号。你很快就会明白为什么存在这种特殊语法。

#define 语句通常放在程序开头，位于 #import 或 #include 语句之后。这不是必需的；它们可以出现在程序中的任何位置。但是，名称必须在被程序引用之前定义。定义的名称不像变量那样行为：不存在局部定义这一说。定义名称后，随后可以在程序中的 _任何位置_ 使用它。大多数程序员将他们的定义放在头文件中，以便多个源文件可以使用。

作为使用定义名称的另一个示例，假设你想编写两个方法来查找 Circle 对象的面积和周长。因为这两个方法都需要使用常量 π，而 π 不是一个特别容易记住的常量，因此在程序开始时定义一次此常量的值，然后在每个方法中需要的地方使用此值，可能是有意义的。

因此，你可以在程序中包含以下内容：

```
#define PI 3.141592654
```

然后你可以在两个 Circle 方法中使用它（这假设 Circle 类有一个名为 radius 的实例变量），如下所示：

单击此处查看代码图像

```
- (double) area
{
    return PI * radius * radius;
}

- (double) circumference
{
    return 2.0 * PI * radius;
}
```

（请注意，我们承认已经有一个名为 M_PI 的预定义符号，你可以在需要 π 值时使用它。）将常量分配给符号名称使你无需每次想在程序中使用它时都要记住特定的常量值。此外，如果你需要更改常量的值（例如，你发现自己使用了错误的值），你只需在程序的一个地方更改该值：在 #define 语句中。如果不采用这种方法，你将不得不在整个程序中搜索并在每次使用常量时显式更改其值。

你可能已经意识到，迄今所示的所有定义（TRUE、FALSE 和 PI）都采用大写字母。这样做是为了在视觉上将定义的值与变量区分开来。一些程序员采用所有定义名称都大写的约定，以便轻松确定名称何时表示变量或对象、类名或定义的名称。另一种常见的约定是用字母 k 作为 define 的前缀。在这种情况下，名称的后续字符不大写。kMaxValues 和 kSignificantDigits 是遵循此约定的两个定义名称示例。

为常量值使用定义的名称有助于使程序更易于扩展。例如，当你学习如何处理数组时，与其在要分配的数组大小中硬编码，不如按如下方式定义一个值：



单击此处查看代码图像

```
#define MAXIMUM_DATA_VALUES 1000
```

然后，您可以基于数组的大小（例如内存中数组的分配）和该数组的有效索引，都依据这个定义的值。

另外，如果程序在所有使用数组大小的地方都使用MAXIMUM_DATA_VALUES，那么如果以后需要更改数组大小，前面的定义可能是程序中唯一需要更改的语句。

## 更高级的定义类型

对名称的定义可以不仅仅是一个简单的常量值。它可以包含一个表达式，而且，如您很快将看到的，几乎可以包含任何其他内容！

以下定义名为TWO_PI，其值为2.0和3.141592654的乘积：

单击此处查看代码图像

```
#define TWO_PI 2.0 * 3.141592654
```

随后，您可以在程序中任何表达式2.0 * 3.141592654有效的地方使用这个已定义的名称。因此，您可以用以下语句替换前一示例中圆周长方法的return语句：

```
return TWO_PI * radius;
```

每当在Objective-C程序中遇到已定义的名称时，#define语句中该名称右侧的所有内容都会在程序中的该点被逐字替换为该名称。因此，当预处理器在先前所示的return语句中遇到名称TWO_PI时，它会用该名称在#define语句中出现的任何内容来替换此名称。因此，每当程序中出现已定义的名称TWO_PI时，预处理器都会逐字替换为2.0 * 3.141592654。

预处理器每当遇到已定义的名称时都会执行逐字文本替换，这解释了为什么您通常不希望以分号结束#define语句。如果您这样做了，分号也会在程序中出现已定义名称的每个位置被替换进去。如果您将PI定义为

```
#define PI 3.141592654;
```

然后编写了

```
return 2.0 * PI * r;
```

预处理器会将已定义名称PI的出现替换为3.141592654;。因此，编译器会将此语句视为

```
return 2.0 * 3.141592654; * r;
```

在预处理器完成替换后，这将导致语法错误。请记住，除非您确实希望在那里放置分号，否则不要在define语句末尾加分号。

预处理器定义本身不必是一个有效的Objective-C表达式，只要结果表达式在使用的任何位置都是有效的即可。例如，您可以设置以下定义：

```
#define AND &&
#define OR ||
```

然后，您可以编写诸如下面的表达式：

```
if ( x > 0 AND x < 10 )
...
```

和

```
if ( y == 0 OR y == value )
...
```

您甚至可以为相等性测试包含一个#define：

```
#define EQUALS ==
```

然后，您可以编写以下语句：

单击此处查看代码图像

```
if ( y EQUALS 0 OR y EQUALS value )
...
```

这消除了在相等性测试中错误地使用单个等号的非常真实的可能性。

虽然这些示例说明了#define的强大功能，但您应该注意，以这种方式重新定义底层语言的语法通常被认为是不良的编程实践。此外，这会使其他人更难理解您的代码。

为了使事情更加有趣，已定义的值本身可以引用另一个已定义的值。因此，以下两个#define行是完全有效的：

单击此处查看代码图像

```
#define PI 3.141592654
#define TWO_PI 2.0 * PI
```

名称TWO_PI是根据先前定义的名称PI来定义的，从而无需再次拼写出值3.141592654。

像本示例中那样颠倒define的顺序也是有效的：

单击此处查看代码图像

```
#define TWO_PI 2.0 * PI
#define PI 3.141592654
```

规则是，您可以在定义中引用其他已定义的值，只要在程序中使用已定义名称时，所有内容都已定义即可。

良好地使用#define通常可以减少程序中对注释的需求。考虑以下语句：

单击此处查看代码图像

```
if ( year % 4 == 0 && year % 100 != 0 || year % 400 == 0 )
...
```

此表达式测试变量year是否为闰年。现在考虑以下#define语句和随后的if语句：

单击此处查看代码图像

```
#define IS_LEAP_YEAR year % 4 == 0 && year % 100 != 0 \
|| year % 400 == 0

if ( IS_LEAP_YEAR )
...
```

通常，预处理器假设定义包含在程序的一行中。如果需要第二行，则行上的最后一个字符必须是反斜杠字符。该字符向预处理器发出继续信号，否则会被忽略。对于多个继续行也是如此；每个要继续的行都必须以反斜杠字符结尾。

前面的if语句比直接之前所示的if语句更容易理解。不需要注释，因为该语句不言自明。当然，该定义将您限制为测试变量year以查看它是否为闰年。如果您可以编写一个定义来查看任何年份是否为闰年，而不仅仅是变量year，那将很好。实际上，您可以编写一个接受一个或多个参数的定义，这引出了我们下一个讨论点。

IS_LEAP_YEAR可以定义为接受名为y的参数，如下所示：

单击此处查看代码图像

```
#define IS_LEAP_YEAR(y) y % 4 == 0 && y % 100 != 0 \
|| y % 400 == 0
```

与方法定义不同，您在这里不定义参数y的类型，因为您只是执行逐字文本替换；您不是在调用函数。请注意，在定义带参数的名称时，定义的名称和参数列表的左括号之间不允许有空格。

使用前面的定义，您可以编写如下语句：

```
if ( IS_LEAP_YEAR( year ) )
...
```

这测试year的值是否为闰年。或者，您可以编写以下内容来测试nextYear的值是否为闰年：

```
if ( IS_LEAP_YEAR( nextYear ) )
...
```

在前面的语句中，IS_LEAP_YEAR的定义直接替换在if语句内部，参数nextYear在定义中出现的任何地方都替换y。因此，编译器实际看到的if语句如下：

单击此处查看代码图像

```
if ( nextYear % 4 == 0 && nextYear % 100 != 0 || nextYear % 400 == 0 )
...
```

定义通常被称为宏。这个术语更常用于接受一个或多个参数的定义。

这个名为SQUARE的宏，只是对其参数求平方：

```
#define SQUARE(x) x * x
```

虽然SQUARE宏的定义很简单，但在定义宏时必须避免一个有趣的陷阱。正如我们所描述的，语句

```
y = SQUARE (v);
```

将v的平方赋值给y。考虑以下语句会发生什么：

```
y = SQUARE (v + 1);
```

此语句不会像您预期的那样将(v + 1)的平方赋值给y。因为预处理器将参数逐字替换到宏定义中，前面的表达式实际上被求值为：

```
y = v + 1 * v + 1;
```

这显然无法产生预期的结果。为了正确处理这种情况，SQUARE宏的定义中需要括号：

单击此处查看代码图像

```
#define SQUARE(x) ( (x) * (x) )
```

尽管前面的定义可能看起来奇怪，但请记住，传递给SQUARE宏的整个表达式会在定义中x出现的任何地方被逐字替换。使用您新的SQUARE宏定义，语句

```
y = SQUARE (v + 1);
```

然后会被正确求值为

```
y = ( (v + 1) * (v + 1) );
```

以下宏让您可以轻松地从Fraction类中即时创建新的分数：

单击此处查看代码图像

```
#define MakeFract(x,y) ([[Fraction alloc] initWith: x over: y])
```

然后，您可以编写诸如下面的表达式：

单击此处查看代码图像

```
myFract = MakeFract (1, 3); // Make the fraction 1/3
```

在定义宏时，条件表达式运算符特别有用。以下定义了一个名为MAX的宏，用于返回两个值中的最大值：

单击此处查看代码图像

```
#define MAX(a,b) ( (a) > (b) ? (a) : (b) )
```

此宏使您随后可以编写诸如下面的语句：

单击此处查看代码图像

```
limit = MAX (x + y, minValue);
```

这将x + y和minValue中的最大值赋给limit。在整个MAX定义周围放置括号，以确保诸如下面的表达式得到正确求值：

```
MAX (x, y) * 100
```

在每个参数周围单独放置括号，以确保诸如下面的表达式得到正确求值：



```
MAX (x & y, z)
```

& 运算符是按位与运算符，其优先级低于宏中使用的 > 运算符。如果没有宏定义中的括号，> 运算符将在按位与之前求值，从而产生错误的结果。

以下宏用于测试字符是否为小写字母：

![](img/5c938370611bc26a999128688b854a97_241_0.png)

```
#define IS_LOWER_CASE(x) ( (x) >= 'a' && (x) <= 'z' )
```

因此，它允许你编写诸如下面这样的表达式：

```
if ( IS_LOWER_CASE (c) )
...
```

你甚至可以在另一个宏定义中使用此宏，将字符从小写转换为大写，而不改变任何非小写字符：

![](img/5c938370611bc26a999128688b854a97_241_1.png)

```
#define TO_UPPER(x) ( IS_LOWER_CASE(x) ? (x) - 'a' + 'A' : (x) )
```

同样，这里你使用的是标准 ASCII 字符集。当你在第二部分“The Foundation Framework”中学习 Foundation 字符串对象时，你将了解如何执行也适用于国际（Unicode）字符集的大小写转换。

## #import 语句

当你使用 Objective-C 编程一段时间后，你会发现自己正在开发自己的一组宏，并希望在每个程序中使用它们。但与其在编写的每个新程序中手动输入这些宏，不如让预处理器将所有定义收集到一个单独的文件中，然后使用 #import 语句将其包含到你的程序中。这些文件——类似于你以前遇到过但自己未编写过的文件——通常以字符 .h 结尾，被称为头文件或包含文件。

假设你正在编写一系列用于执行各种公制换算的程序。你可能希望为执行换算所需的各种常量设置一些 #define 语句：

![](img/5c938370611bc26a999128688b854a97_241_2.png)

```
#define INCHES_PER_CENTIMETER 0.394
#define CENTIMETERS_PER_INCH (1 / INCHES_PER_CENTIMETER)

#define QUARTS_PER_LITER 1.057
#define LITERS_PER_QUART (1 / QUARTS_PER_LITER)

#define OUNCES_PER_GRAM 0.035
#define GRAMS_PER_OUNCE (1 / OUNCES_PER_GRAM)
...
```

假设你将前面的定义输入到系统上的一个名为 metric.h 的单独文件中。任何随后需要使用 metric.h 文件中包含的任何定义的程序，都可以通过简单地发出此预处理器指令来实现：

```
#import "metric.h"
```

该语句必须出现在 metric.h 中包含的任何 #define 语句被引用之前，通常放在源文件的开头。预处理器会在系统中查找指定的文件，并有效地将文件内容复制到 #import 语句出现的精确位置的程序中。因此，文件中的任何语句都被视为就好像它们直接在该点输入到程序中一样。

头文件名周围的双引号指示预处理器在一个或多个文件目录中查找指定的文件（通常，首先在包含源文件的目录中查找，但预处理器实际搜索的位置可以在 Xcode 中指定）。

或者，将文件名括在字符 < 和 > 中，如下所示，

```
Click here to view code image
`#import <Foundation/Foundation.h>`
```

这会导致预处理器仅在特殊的“系统”头文件目录或目录中查找包含文件；不会搜索当前目录。同样，使用 Xcode 时，你可以指定要搜索的目录。

导入文件功能最好的一点在于，它使你能够集中管理定义，从而确保所有程序引用相同的值。此外，如果在包含文件中包含的某个值中发现错误，只需在该位置进行更正，从而消除了需要更正每个使用该值的程序的必要性。任何引用了错误值的程序只需重新编译，而无需进行编辑。

从 Xcode 5 开始，你可能会看到如下所示的指令：

```
@import UIKit;
```

这是一项称为模块的功能，它支持更快地预处理系统头文件（通过预编译它们），并避免潜在的命名空间冲突。

## 条件编译

Objective-C 预处理器提供一项称为条件编译的功能。条件编译常用于创建可编译为在不同计算机系统上运行的单个程序。它也常用于打开或关闭程序中的各种语句，例如打印变量值或跟踪程序执行流程的调试语句。

## #ifdef、#endif、#else 和 #ifndef 语句

不幸的是，程序有时必须依赖于系统相关参数，这些参数需要在不同设备（例如 iPhone 与 iPad）或特定操作系统版本（例如 Leopard 与 Snow Leopard）上以不同方式指定。

如果你有一个大型程序，其中有许多此类对计算机系统特定硬件或软件的依赖（你应尽量将此降至最低），你最终可能会得到许多需要更改才能在其他环境中运行的值。

你可以使用预处理器的条件编译功能来帮助减少必须更改这些值的问题，并将每台不同机器的这些定义值纳入程序中。作为一个简单示例，以下语句的效果是：如果符号 IPAD 已事先定义，则将 kImageFile 定义为 @"barnHD.png"，否则定义为 @"barn.png"：

单击此处查看代码图像

```
#ifdef IPAD
### #define KImageFile @"barnHD.png"
#else
### #define KImageFile @"barn.png"
#endif
```

如你所见，在预处理器语句开头的 # 后面可以放置一个或多个空格。

#ifdef、#else 和 #endif 语句的行为符合你的预期。如果 #ifdef 行上指定的符号已经通过 #define 语句或在编译程序时通过命令行定义，则编译器会处理直到 #else、#elif 或 #endif 之间的后续行；否则，这些行将被忽略。

要向预处理器定义符号 IPAD，该语句

```
#define IPAD 1
```

或者甚至只需

```
#define IPAD
```

即可。如你所见，在定义名称后不需要出现任何文本即可满足 #ifdef 测试。编译器还允许你在编译程序时通过编译器命令的特殊选项向预处理器定义名称。命令行

单击此处查看代码图像

```
clang -fobjc-arc -D IPAD program.m
```

这会向预处理器定义名称 IPAD，导致 program.m 内的所有 #ifdef IPAD 语句求值为 TRUE。（注意，你必须在命令行上在程序名称之前键入 -D IPAD。）这种技术使你能够在不编辑源程序的情况下定义名称。

在 Xcode 中，你通过选择“构建设置”、“全部”、“Apple LLVM x.x – 预处理”、“预处理器宏”来添加新的定义名称并指定其值。你可以在图 12.1 中看到在 Xcode 5 中设置的符号 IPAD 和 DEBUG（定义为 1）的屏幕截图。

![](img/5c938370611bc26a999128688b854a97_244_0.png)

## 图 12.1 定义预处理器标识符 IPAD

#ifndef 语句与 #ifdef 遵循相同的思路。该语句以类似方式使用，只不过它会在指示的符号未定义时导致后续行被处理。

如前所述，条件编译在调试程序时很有用。你的程序中可能嵌入了许多 NSLog 调用，用于显示中间结果和跟踪执行流程。你可以通过条件编译将这些语句编译到程序中来启用它们，前提是定义了特定名称，例如 DEBUG。例如，你可以使用以下语句序列，仅在程序已使用定义的名称 DEBUG 进行编译时才显示某些变量的值：

```
#ifdef DEBUG
    NSLog (@"User name = %@, id = %i", userName, userId);
#endif
```

你可能在整个程序中有许多这样的调试语句。每当调试程序时，可以在定义 DEBUG 的情况下进行编译，以编译所有调试语句。当程序正常工作时，可以在未定义 DEBUG 的情况下重新编译。这还有一个额外的好处，即减小程序的大小，因为所有调试语句都不会被编译进去。

## #if 和 #elif 预处理器语句

#if 预处理器语句提供了一种更通用的控制条件编译的方法。#if 语句可用于测试常量表达式是否求值为非零。如果表达式的结果非零，则处理直到 #else、#elif 或 #endif 之间的后续行；否则，将跳过这些行。

作为这种用法的示例，以下行出现在 Foundation 头文件中



NSString.h:

```c
#if MAC_OS_X_VERSION_MIN_REQUIRED < MAC_OS_X_VERSION_10_5
#define NSMaximumStringLength (INT_MAX-1)
#endif
```

这段代码测试已定义变量 `MAC_OS_X_VERSION_MIN_REQUIRED` 与已定义变量 `MAC_OS_X_VERSION_10_5` 的值。如果前者小于后者，则处理随后的 `#define`；否则将其跳过。推测，如果程序在 Mac OS X 10.5 或更高版本上编译，这会将字符串的最大长度设置为整数的最大尺寸减 1。

特殊运算符

```c
defined (name)
```

也可用于 `#if` 语句。这组预处理器语句的作用相同：

```c
#if defined (DEBUG)
...
#endif
```

和

```c
#ifdef DEBUG
...
#endif
```

以下语句出现在 `NSObjCRuntime.h` 头文件中，目的是根据所使用的特定编译器来定义 `NS_INLINE`（如果尚未定义）：

```c
#if !defined(NS_INLINE)
    #if defined(__GNUC__)
        #define NS_INLINE static __inline_attribute__((always_inline))
    #elif defined(__MWERKS__) || defined(__cplusplus)
        #define NS_INLINE static inline
    #elif defined(__MSC_VER)
        #define NS_INLINE static __inline
    #elif defined(__WIN32__)
        #define NS_INLINE static __inline
    #endif
#endif
```

`#if` 的另一种常见用法出现在如下形式的代码序列中：

```c
#if defined (DEBUG) && DEBUG
...
#endif
```

这会导致 `#if` 之后、直到 `#endif` 之前的语句仅在 `DEBUG` 已定义且具有非零值时才被处理。

由于可以使用表达式，且 0 始终为假，程序员（包括我自己）常常通过将一段代码包裹在 `#if 0 ... #endif` 预处理器语句对中来注释掉该段代码。

## #undef 语句

有时你需要使某个已定义的名称变为未定义。你可以使用 `#undef` 语句来实现。要移除某个特定名称的定义，请编写如下内容：

```c
#undef name
```

因此，此语句移除了 `IPAD` 的定义：

```c
#undef IPAD
```

随后的 `#ifdef IPAD` 或 `#if defined (IPAD)` 语句将求值为 FALSE。

至此，我们对预处理器的讨论结束。

## 练习

- 1. 在你的机器上找到系统头文件 `limits.h` 和 `float.h`。检查这些文件以查看其中包含的内容。如果这些文件包含其他头文件，请务必也找到并检查它们的内容。
- 2. 定义一个名为 `MIN` 的宏，用于返回两个值中的较小值。然后编写一个程序来测试该宏定义。
- 3. 定义一个名为 `MAX3` 的宏，用于返回三个值中的最大值。编写一个程序来测试该定义。
- 4. 编写一个名为 `IS_UPPER_CASE` 的宏，如果字符是大写字母，则返回非零值。
- 5. 编写一个名为 `IS_ALPHABETIC` 的宏，如果字符是字母字符，则返回非零值。该宏应使用章节文本中定义的 `IS_LOWER_CASE` 宏以及练习 4 中定义的 `IS_UPPER_CASE` 宏。
- 6. 编写一个名为 `IS_DIGIT` 的宏，如果字符是 0 到 9 的数字，则返回非零值。在另一个名为 `IS_SPECIAL` 的宏的定义中使用此宏，如果字符是特殊字符（即不是字母也不是数字），则该宏返回非零结果。请务必使用练习 5 中开发的 `IS_ALPHABETIC` 宏。
- 7. 编写一个名为 `ABSOLUTE_VALUE` 的宏，用于计算其参数的绝对值。确保该宏能正确求值如下表达式：

`ABSOLUTE_VALUE (x + delta)`

# 13. 底层 C 语言特性

本章描述了 Objective-C 语言的特性，你不一定需要知道这些特性才能编写 Objective-C 程序。事实上，其中大部分都来自底层的 C 编程语言。函数、结构体、指针、联合体和数组等特性最好按需学习。由于 C 是一种过程式语言，其中一些特性与面向对象编程相悖。它们也可能干扰 Foundation 框架实现的一些策略，例如内存分配方法或处理包含多字节字符的字符串。

> 注意
> 在 C 级别有处理多字节字符的方法，但 Foundation 通过其 `NSString` 类提供了更优雅的解决方案。

然而，某些应用程序可能要求你使用较低级别的方法，也许是为了优化。例如，如果你正在处理大型数据数组，你可能希望使用 C 的内置数据结构，而不是 Foundation 的数组对象（后者将在第 15 章“数字、字符串和集合”中介绍）。如果正确使用，函数也很有用，可以将重复操作分组并模块化程序。

浏览本章以了解材料概览，并在读完第二部分“基础框架”后再回来。或者你可以完全跳过本章，直接进入第二部分。如果你最终需要维护他人的代码，或开始浏览某些 Foundation 框架头文件，你将遇到本章中涵盖的一些结构。几种 Foundation 数据类型，例如 `NSRange`、`NSPoint` 和 `NSRect`，需要对结构体有基本的了解，结构体将在本节中介绍。在这种情况下，你可以返回本章并阅读相应章节以理解这些概念。

## 数组

Objective-C 语言允许用户定义一组称为 *数组* 的有序数据项。本节描述如何定义和操作数组。后续章节将说明数组如何与函数、结构体、字符串和指针协同工作。

假设你想将一组成绩读入计算机，然后对这些成绩执行一些操作，例如按升序排序、计算平均值或求中位数。在对一组成绩进行排序的过程中，你必须输入每个成绩后才能执行此类操作。

在 Objective-C 中，你可以定义一个名为 `grades` 的变量，它代表的不是单个成绩值，而是一整套成绩。然后你可以使用一个称为 *索引号* 或 *下标* 的数字来引用集合中的每个元素。而在数学中，带下标的变量 $x_i$ 指的是集合中第 $i$ 个元素 $x`，在 Objective-C 中，等效的表示法如下：

`x[i]`

因此，表达式

`grades[5]`

（读作“grades 下标 5”）指的是名为 grades 的数组中的第 5 个元素。在 Objective-C 中，数组元素从数字 0 开始，因此

`grades[0]`

实际上指的是数组的第一个元素。

你可以在任何可以使用普通变量的地方使用单个数组元素。例如，你可以用如下语句将数组值赋给另一个变量：

`g = grades[50];`

该语句将 `grades[50]` 中包含的值赋给 `g`。更一般地，如果 `i` 被声明为整型变量，则语句

`g = grades[i];`

将 `grades` 数组中第 `i` 个元素包含的值赋给 `g`。

只需在等号左侧指定数组元素，即可将值存储在数组元素中。在语句

`grades[99] = 95;`

中，值 95 被存储在 `grades` 数组的第 99 个元素中。

你可以通过改变用作数组下标的变量的值，轻松地遍历数组中的元素。因此，for 循环

```c
for ( i = 0; i < 100; ++i ) sum += grades[i];
```

遍历 `grades` 数组的前 100 个元素（元素 0–99），并将每个成绩的值加到 `sum` 中。当 for 循环结束时，变量 `sum` 包含 `grades` 数组前 100 个值的总和（假设在进入循环前 `sum` 已设置为 0）。

与其他类型的变量一样，你必须在使用数组之前声明它们。声明数组涉及声明数组中将包含的元素类型（如 `int`、`float` 或对象），以及将存储在数组中的最大元素数量。

### 定义

```c
Fraction *fractions [100];
```

定义 `fractions` 为包含 100 个分数的数组。你可以使用下标 0–99 对此数组进行有效引用。

### 表达式

```c
fractions[2] = [fractions[0] add: fractions[1]];
```

调用 `Fraction` 的 `add:` 方法，将 `fractions` 数组中的前两个分数相加，并将结果存储在数组的第三个位置。

程序 13.1 生成前 15 个斐波那契数的表格。试着预测其输出。表中每个数字之间存在什么关系？





## 程序 13.1

单击此处查看代码图像

```
// Program to generate the first 15 Fibonacci numbers
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int Fibonacci[15], i;

        Fibonacci[0] = 0;  /* by definition */
        Fibonacci[1] = 1;  /* ditto */

        for ( i = 2; i < 15; ++i )
            Fibonacci[i] = Fibonacci[i-2] + Fibonacci[i-1];

        for ( i = 0; i < 15; ++i )
            NSLog (@"%i", Fibonacci[i]);
    }

    return 0;
}
```

## 程序 13.1 输出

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

我们称之为 F0 和 F1 的前两个斐波那契数，分别定义为 0 和 1。此后，每个后续的斐波那契数 Fi 定义为前两个斐波那契数 Fi-2 和 Fi-1 的和。因此，F2 是通过将 F0 和 F1 的值相加来计算的。在前面的程序中，这直接对应于通过将 Fibonacci [0] 和 Fibonacci [1] 的值相加来计算 Fibonacci [2]。此计算在 for 循环内执行，该循环计算 F2–F14（或等价地，Fibonacci [2] 到 Fibonacci [14]）的值。

## 初始化数组元素

正如您在声明变量时可以为其赋初值一样，您也可以为数组元素赋初值。只需从第一个元素开始列出数组的初始值即可。列表中的值用逗号分隔，整个列表用一对花括号括起来。

该语句

单击此处查看代码图像

```
int integers[5] = { 0, 1, 2, 3, 4 };
```

将 integers[0] 的值设置为 0，integers[1] 的值设置为 1，integers[2] 的值设置为 2，以此类推。

字符数组的初始化方式类似；因此，该语句

单击此处查看代码图像

```
char letters[5] = { 'a', 'b', 'c', 'd', 'e' };
```

定义字符数组 letters，并将五个元素分别初始化为字符 'a'、'b'、'c'、'd' 和 'e'。

您不必完全初始化整个数组。如果指定的初始值较少，则仅初始化相同数量的元素；数组中剩余的值设置为零。因此，该声明

单击此处查看代码图像

```
float sample_data[500] = { 100.0, 300.0, 500.5 };
```

将 sample_data 的前三个值初始化为 100.0、300.0 和 500.5，并将剩余 497 个元素设置为 0。

通过用一对方括号括起元素编号，您可以按任意顺序初始化特定的数组元素。例如，

单击此处查看代码图像

```
int x = 1233;
int a[] = { [9] = x + 1, [2] = 3, [1] = 2, [0] = 1 };
```

定义一个名为 a 的 10 元素数组（基于数组中的最高索引），并将最后一个元素初始化为 x + 1（1234）的值。此外，它将前三个元素分别初始化为 1、2 和 3。

## 字符数组

程序 13.2 说明了如何使用字符数组。然而，有一点值得讨论。您能发现吗？

### 程序 13.2

单击此处查看代码图像

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        char word[] = { 'H', 'e', 'l', 'l', 'o', '!' };
        int i;

        for ( i = 0; i < 6; ++i )
            NSLog (@"%c", word[i]);
    }

    return 0;
}
```

## 程序 13.2 输出

```
H
e
l
l
o
!
```

在这种情况下，数组的大小根据初始化元素的数量自动确定。因为程序 13.2 为数组 word 列出了六个初始值，Objective-C 语言隐式地将数组维度设置为六个元素。

只要在定义数组时初始化数组中的每个元素，此方法就很有效。如果不是这种情况，则必须显式地对数组进行维度设置。

如果在字符数组末尾放置一个终止空字符 ('\0')，则创建了通常称为字符串的内容。如果将程序 13.2 中 word 的初始化替换为以下行

单击此处查看代码图像

```
char word[] = { 'H', 'e', 'l', 'l', 'o', '!', '\0' } ;
```

则可以随后用单个 NSLog 调用显示该字符串，如下所示：

```
NSLog(@"%s", word);
```

这样做之所以有效，是因为 %s 格式字符告诉 NSLog 继续显示字符，直到遇到终止空字符为止。那就是您放在 word 数组末尾的字符。

## 多维数组

您迄今所见的数组类型都是线性数组；也就是说，它们都只处理单个维度。该语言使您能够定义任意维度的数组。本节将介绍二维数组。

二维数组最自然的应用之一出现在矩阵的情况下。请考虑这里显示的 4 x 5 矩阵：

| 10 | 5 | -3 | 17 | 82 |
| --- | --- | --- | --- | --- |
| 9 | 0 | 0 | 8 | -7 |
| 32 | 20 | 1 | 0 | 14 |
| 0 | 0 | 8 | 7 | 6 |

在数学中，矩阵的元素通常使用双下标来引用。如果前面的矩阵称为 M，则表示法 Mij 将引用第 i 行、第 j 列的元素，其中 i 从 1 到 4，j 从 1 到 5。表示法 M3,2 将引用值 20，该值位于矩阵的第三行、第二列。（同样，M4,5 将引用第四行、第五列（值 6）中包含的元素。）

在 Objective-C 中，引用二维数组元素时使用类似的表示法。但是，因为 Objective-C 喜欢从 0 开始编号，所以矩阵的第一行实际上是行 0，第一列是列 0。前面的矩阵将具有如下图所示的行和列标识。

| 行 (i) \ 列 (j) | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 0 | 10 | 5 | -3 | 17 | 82 |
| 1 | 9 | 0 | 0 | 8 | -7 |
| 2 | 32 | 20 | 1 | 0 | 14 |
| 3 | 0 | 0 | 8 | 7 | 6 |

而在数学中使用表示法 Mij，在 Objective-C 中等效的表示法如下：

```
M[i][j]
```

请记住，第一个索引号指行号，而第二个索引号引用列。因此，语句

```
sum = M[0][2] + M[2][4];
```

将行 0、列 2（值为 -3）中包含的值与行 2、列 4（值为 14）中包含的值相加，并将结果 11 赋给变量 sum。

二维数组的声明方式与一维数组相同；因此，

```
int M[4][5];
```

将数组 M 声明为由 4 行和 5 列组成的二维数组，总共 20 个元素。数组中的每个位置都定义为包含整数值。

二维数组可以以与其一维对应物类似的方式进行初始化。在列出用于初始化的元素时，值按行列出。花括号对用于分隔一行的初始化器列表与下一行。因此，要定义并初始化数组 M 到前面表中列出的元素，可以使用如下语句：

单击此处查看代码图像

```
int M[4][5] = {
    { 10, 5, -3, 17, 82 },
    { 9, 0, 0, 8, -7 },
    { 32, 20, 1, 0, 14 },
    { 0, 0, 8, 7, 6 }
};
```

请特别注意前面语句的语法。请注意，除了最后一行之外，每个结束一行的花括号后面都需要逗号。内部花括号对的使用实际上是可选的。如果未提供这些，则初始化按行进行。因此，

![](img/5c938370611bc26a999128688b854a97_253_0.png)

```
int M[4][5] = { 10, 5, -3, 17, 82, 9, 0, 0, 8, -7, 32,
20, 1, 0, 14, 0, 0, 8, 7, 6 };
```

与一维数组一样，无需初始化整个数组。如下语句仅将矩阵每行的前三个元素初始化为指定值：

```
int M[4][5] = {
    { 10, 5, -3 },
    { 9, 0, 0 },
    { 32, 20, 1 },
    { 0, 0, 8 }
};
```

剩余值设置为 0。请注意，在这种情况下，需要内部花括号对来强制正确初始化。如果没有它们，则会改为初始化前两行和第三行的前两个元素。（请自行验证这是否属实。）

## 函数

NSLog 例程是您迄今在每个程序中都使用过的一个函数示例。确实，每个程序也都使用了名为 main 的函数。让我们回到您编写的第一个程序（程序 2.1），它在终端上显示了“编程很有趣。”：

![](img/5c938370611bc26a999128688b854a97_253_1.png)

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSLog (@"Programming is fun.");
    }

    return 0;
}
```

名为 printMessage 的函数产生相同的输出：

![](img/5c938370611bc26a999128688b854a97_253_2.png)

```
void printMessage (void)
{
    NSLog (@"Programming is fun.");
}
```

函数定义的第一行告诉编译器关于函数的四件事：

- 调用它的权限
- 它返回的值的类型
- 它的名称
- 它接受的参数的数量和类型

printMessage 函数定义的第一行告诉编译器 printMessage 是函数的名称，并且它不返回值（第一次使用关键字 void）。与方法不同，您不将函数的返回类型放在一组括号内。事实上，您会得到一个



如果你这样做，编译器会报错。
告诉编译器 `printMessage` 不返回值后，第二次使用关键字 `void` 表示它不接受任何参数。
请记住，`main` 是 Objective-C 系统中特别认可的名称，始终指示程序开始执行的位置。必须始终有一个 `main`。因此，你可以向前面的代码添加一个 `main` 函数，从而得到一个完整的程序，如程序 13.3 所示。

## Program 13.3

```
#import <Foundation/Foundation.h>
void printMessage (void)
{
    NSLog (@"Programming is fun.");
}
int main (int argc, char * argv[])
{
    @autoreleasepool {
        printMessage ();
    }
    return 0;
}
```

## Program 13.3 Output

```
Programming is fun.
```

程序 13.3 包含两个函数：`printMessage` 和 `main`。如前所述，调用函数的想法并不新鲜。因为 `printMessage` 不接受参数，你只需列出其名称后跟一对圆括号即可调用它。

## Arguments and Local Variables

在第 5 章“程序循环”中，你开发了计算三角数的程序。在这里，你定义一个函数来生成一个三角数，并恰当地将其命名为 calculateTriangularNumber。作为函数的参数，你指定要计算哪个三角数。然后函数计算所需的数字并显示结果。程序 13.4 展示了完成该任务的函数以及一个用于尝试的 main 例程。

## Program 13.4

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
    @autoreleasepool {
        calculateTriangularNumber (10);
        calculateTriangularNumber (20);
        calculateTriangularNumber (50);
    }

    return 0;
}
```

## Program 13.4 Output

```
Triangular number 10 is 55
Triangular number 20 is 210
Triangular number 50 is 1275
```

calculateTriangularNumber 函数的第一行是：

```
void calculateTriangularNumber (int n)
```

它告诉编译器 calculateTriangularNumber 是一个不返回值（关键字 void）的函数，并且它接受一个名为 n 的单个参数，该参数是 int 类型。请再次注意，你不能将参数类型放在括号内，就像你编写方法时习惯做的那样。

左花括号表示函数定义的开始。因为你想计算第 n 个三角数，你必须设置一个变量来存储正在计算的三角数的值。你还需要一个变量作为循环索引。变量 `triangularNumber` 和 i 为此目的而定义，并声明为 int 类型。你以与在以前程序的 main 例程中定义和初始化变量相同的方式来定义和初始化这些变量。

函数中的局部变量的行为与方法中的相同：如果给函数内的变量赋予一个初始值，那么每次调用函数时，该初始值都会被赋给该变量。如果使用自动引用计数（ARC），请注意，局部对象变量在每次调用函数（或方法）时也默认初始化为零。

在函数内定义的变量（如同在方法中）被称为自动局部变量，因为它们在每次调用函数时会被自动“创建”，并且它们的值仅在函数内部有效。

静态局部变量使用关键字 `static` 声明，在函数调用之间保留其值，并且默认初始值为 0。

局部变量的值只能由定义该变量的函数访问。其值不能直接从函数外部访问。

回到我们的程序示例，在定义局部变量后，函数计算三角数并在终端显示结果。右花括号随后定义了函数的结束。

在 `main` 例程中，值 `10` 作为参数传递给对 `calculateTriangularNumber` 的第一次调用。然后执行直接转移到函数中，其中值 `10` 成为函数内部形式参数 `n` 的值。然后函数计算第 10 个三角数的值并显示结果。

下次调用 `calculateTriangularNumber` 时，传递参数 `20`。在类似的过程中，如前所述，该值成为函数内部 `n` 的值。然后函数计算第 20 个三角数的值并显示答案。

## Returning Function Results

与方法一样，函数可以返回一个值。使用 `return` 语句返回的值的类型必须与函数声明的返回类型一致。像这样开始的函数声明

```
float kmh_to_mph (float km_speed)
```

开始定义一个名为 `kmh_to_mph` 的函数，它接受一个名为 `km_speed` 的 `float` 参数并返回一个浮点值。同样，

```
int gcd (int u, int v)
```

定义了一个名为 `gcd` 的函数，带有整数参数 `u` 和 `v` 并返回一个整数值。

让我们以函数形式重写程序 5.7 中使用的最大公约数算法。函数的两个参数是你想要计算其最大公约数（gcd）的两个数字（参见程序 13.5）。

## Program 13.5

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
int main (int argc, char * argv[])
{
    @autoreleasepool {
        int result;
        result = gcd (150, 35);
        NSLog (@"The gcd of 150 and 35 is %i", result);
        result = gcd (1026, 405);
        NSLog (@"The gcd of 1026 and 405 is %i", result);
        NSLog (@"The gcd of 83 and 240 is %i", gcd (83, 240));
        return 0;
    }
}
```

## Program 13.5 Output

```
The gcd of 150 and 35 is 5
The gcd of 1026 and 405 is 27
The gcd of 83 and 240 is 1
```

函数 gcd 被定义为接受两个整数参数。函数通过其形式参数名 u 和 v 引用这些参数。在将变量 temp 声明为 int 类型后，程序在终端显示参数 u 和 v 的值，以及一条适当的消息。然后函数计算两个整数的最大公约数。

语句

```
result = gcd (150, 35);
```

表示使用参数 150 和 35 调用函数 gcd，并将该函数返回的值存储在变量 result 中。

如果省略函数的返回类型声明，编译器假设该函数将返回一个整数（如果它返回值的话）。许多程序员利用这一事实，省略返回整数的函数的返回类型声明。但是，你应该避免这种不良的编程习惯。编译器会警告你返回类型默认为 int，这表明你做错了什么！

函数的默认返回类型与方法不同。请记住，如果未为方法指定返回类型，编译器假设它返回 id 类型的值。同样，你应该始终为方法声明返回类型，而不是依赖这一事实。

## Declaring Return Types and Argument Types

如前所述，Objective-C 编译器假设函数默认返回 int 类型的值。更具体地说，每当对函数进行调用时，编译器假设该函数返回 int 类型的值，除非发生以下两种情况之一：

- 函数在程序中已在函数调用之前定义。
- 函数返回的值已在函数调用之前声明。

为函数声明返回类型和参数类型称为原型声明。

函数声明不仅用于声明函数的返回类型，还用于告诉编译器函数接受多少个参数以及它们的类型是什么。这类似于在定义新类时在 @interface 部分中声明方法。

要将 absoluteValue 声明为返回 float 类型值且接受单个参数（同样为 float 类型）的函数，可以使用以下原型声明：

```
float absoluteValue (float);
```

如你所见，你只需在括号内指定参数类型，而不需要指定其名称。如果需要，你可以在类型后可选地指定一个“虚拟”名称：

```
float absoluteValue (float x);
```

这个名称不必与函数定义中使用的名称相同——编译器无论如何都会忽略它。

编写原型声明的一种万无一失的方法是简单地复制函数实际定义的第一行。记得在末尾加上分号。

如果函数接受可变数量的参数（如 NSLog 和 scanf 的情况），则必须通知编译器。声明

```
void NSLog (NSString *format, ...);
```

告诉编译器 NSLog 将一个 NSString 对象作为其第一个参数，后面跟着任意数量的其他参数（使用 ...）。NSLog 在特殊文件 Foundation/Foundation.h¹ 中声明，这就是为什么你一直在每个程序开头放置以下行的原因之一：

¹ 从技术上讲，它定义在文件 NSObjCRuntime.h 中，该文件从 Foundation.h 内部导入。

```
#import <Foundation/Foundation.h>
```

如果没有这一行，编译器可能假设 NSLog 接受固定数量的参数，这可能导致生成错误的代码。

只有在函数调用之前放置了函数的定义或声明了函数及其参数类型时，编译器才会在调用函数时自动将数值参数转换为适当的类型。

考虑一些关于函数的提醒和建议：

- 默认情况下，编译器假设函数返回一个 int。





- 定义返回 `int` 的函数时，应如此定义。
- 定义不返回值的函数时，应将其定义为 `void`。
- 只有在先前定义或声明了函数的情况下，编译器才会将你的参数转换为与函数期望的参数一致。

为保险起见，声明程序中的所有函数，即使它们在被调用之前已定义。（你日后可能决定将它们移动到文件的其他位置，甚至移动到另一个文件。）一个好的策略是将函数声明放入头文件中，然后仅将该文件导入到你的模块中。

函数默认是 `external` 的。也就是说，函数的默认作用域是：它可以被与该函数链接的任何文件中包含的任何函数或方法调用。你可以通过将函数设为 `static` 来限制其作用域。具体做法是在函数声明前放置关键字 `static`，如下所示：

Click here to view code image

```
static int gcd (int u, int v)
{
    ...
}
```

静态函数只能由与函数定义出现在同一文件中的其他函数或方法调用。

## 函数、方法和数组

要将单个数组元素传递给函数或方法，请按通常方式将该数组元素指定为参数。因此，如果你有一个用于计算平方根的 `squareRoot` 函数，并想要获取 `averages[i]` 的平方根并将结果赋给名为 `sq_root_result` 的变量，那么如下语句即可：

Click here to view code image

```
sq_root_result = squareRoot (averages[i]);
```

将整个数组传递给函数或方法则是完全不同的事情。要传递数组，只需在函数或方法调用中列出数组名，不带任何下标即可。例如，假设 `grade_scores` 已被声明为包含 100 个元素的数组，则表达式

```
minimum (grade_scores)
```

将数组 `grade_scores` 中包含的全部 100 个元素传递给名为 `minimum` 的函数。自然，`minimum` 函数必须期望将整个数组作为参数传递，并必须做出相应的形式参数声明。

该函数用于查找包含指定数量元素的数组中的最小整数值：

Click here to view code image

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

函数 minimum 被定义为接受两个参数：第一个是你想要查找其最小值的数组，第二个是数组中的元素个数。函数头中紧跟在 values 后面的开闭方括号告知 Objective-C 编译器，values 是一个整数数组。编译器不关心它的大小。

形式参数 numElements 在 for 语句中充当上限。因此，for 语句会遍历数组，从 values[1] 一直到数组的最后一个元素，即 values[numElements - 1]。

如果函数或方法更改了数组元素的值，则该更改会应用于传递给该函数或方法的原始数组。即使在函数或方法执行完成后，此更改仍然有效。

数组与简单变量或数组元素（函数或方法无法更改其值）表现不同的原因，值得稍作解释。我们曾说明，当调用函数或方法时，作为参数传递的值会被复制到相应的形式参数中。这一说法依然成立。然而，在处理数组时，数组的全部内容不会被复制到形式参数数组中。相反，会传递一个指针，指示数组在计算机内存中的位置。因此，对形式参数数组所做的任何更改，实际上都是对原始数组进行的，而不是对其副本进行的。因此，当函数或方法返回时，这些更改仍然有效。

## 块

块是 C 语言的最近扩展。它们不是标准 ANSI C 定义的一部分，而是由 Apple, Inc. 添加到语言中的。块的外观和行为与函数非常相似。语法需要一些时间来适应。你可以向块传递参数，就像向函数传递参数一样。你也可以从块中返回一个值。与函数不同，块可以定义在函数或方法内部，并且可以访问其作用域内块之外定义的任何变量。通常，可以访问此类变量，但无法更改其值。有一个特殊的 __block 修饰符（单词 block 前面有两个下划字符），它使你能够从块内部修改变量的值，你很快就会看到如何使用它。

块可以作为参数传递给函数和方法，在第二部分中，你将了解一些期望将块作为参数传递的方法。块的一个优势是，它们可以由系统分派，由其他处理器或应用程序中的其他线程执行。

让我们从一个简单的示例开始。回顾本章中我们编写的第一个函数，名为 printMessage：

Click here to view code image

```
void printMessage (void)
{
    NSLog (@"Programming is fun.");
}
```

下面是一个完成相同任务的块：

![](img/5c938370611bc26a999128688b854a97_261_0.png)

```
^(void)
{
    NSLog (@"Programming is fun.");
}
```

块由一个开头的插入符号（^）字符标识。其后跟随块所接受的带括号的参数列表。在我们的例子中，我们的块不接受任何参数，因此我们像在函数定义中一样编写 void。

你可以将此块赋给名为 printMessage 的变量，只要该变量已正确声明（而语法变得棘手的地方就在这里）：

![](img/5c938370611bc26a999128688b854a97_261_1.png)

```
void (^printMessage)(void) =
    ^(void) {
        NSLog (@"Programming is fun.");
    };
```

在等号左侧，我们指定 printMessage 是一个不接受参数且不返回值的块。请注意，赋值语句以分号结束，与所有语句一样。

执行由变量引用的块的方式与调用函数相同：

```
printMessage ();
```

### 程序 13.6

![](img/5c938370611bc26a999128688b854a97_261_2.png)

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        void (^printMessage)(void) =
            ^(void) {
                NSLog (@"Programming is fun.");
            };

        printMessage ();

        return 0;
    }
}
```

### 程序 13.6 输出

编程很有趣。

### 程序 13.7

Click here to view code image

```
#import <Foundation/Foundation.h>

// Block to calculate the nth triangular number
void ^(calculateTriangularNumber) (int) =
^(int n) {
    int i, triangularNumber = 0;

    for ( i = 1; i <= n; ++i )
        triangularNumber += i;
    NSLog (@"Triangular number %i is %i", n, triangularNumber);
} ;

int main (int argc, char * argv[])
{
    @autoreleasepool {
        calculateTriangularNumber (10);
        calculateTriangularNumber (20);
        calculateTriangularNumber (50);
    }
    return 0;
}
```

### 程序 13.7 输出

Click here to view code image

```
Triangular number 10 is 55
Triangular number 20 is 210
Triangular number 50 is 1275
```

将程序 13.4 中函数的语法与程序 13.7 中定义的块进行比较。块指针变量 calculateTriangularNumber 被定义为接受一个 int 参数且不返回值。

正如本节开头所述，块可以返回一个值。下面是程序 13.5 中 gcd 函数的块形式重写：

```
int ^(gcd) (int, int) =
^(int u, int v){
    int temp;

    while ( v != 0 )
```





```
{
    temp = u % v;
    u = v;
    v = temp;
}
return u;
} );
```

块可以访问其定义所在作用域内的变量。该变量的值是块*定义时*的值，如程序 13.8 所示。

### 程序 13.8

单击此处查看代码图像

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int foo = 10;

        void (^printFoo) (void) =
            ^(void) {
                NSLog (@"foo = %i", foo);
            };

        foo = 15;

        printFoo ();
    }
    return 0;
}
```

### 程序 13.8 输出

```
foo = 10
```

`printFoo` 块可以访问局部变量 `foo` 的值。请注意，显示的值是 10，而不是 15。这是因为 `foo` 的值是块定义时的值，而不是执行时的值。

默认情况下，你无法修改块外定义的变量的值。因此，如果你尝试在块内更改 `foo` 的值（参见程序 13.9），编译器会报出以下错误信息：Assignment of read-only variable ‘foo.’

### 程序 13.9

单击此处查看代码图像

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int foo = 10;

        void (^printFoo)(void) =
        ^(void) {
            NSLog (@"foo = %i", foo);
            foo = 20; // ** THIS LINE GENERATES A COMPILER ERROR
        };

        foo = 15;

        printFoo ();
        NSLog (@"foo = %i", foo);
    }
    return 0;
}
```

如果在程序 13.9 中局部变量 `foo` 的定义前插入 `__block` 修饰符，使其读起来如下：

```objc
__block int foo = 10;
```

并运行程序，你将得到以下两行输出：

```
foo = 15
foo = 20
```

第一行显示 foo 的值现在是块被调用时的值。第二行验证块能够将 foo 的值更改为 20。

这结束了我们对块的介绍。在第 15 章中，你将找到更多关于它们的用法示例。

## 结构体

Objective-C 语言除了数组之外，还提供了另一种用于分组元素的工具。你也可以使用结构体，它们是本节讨论的基础。

假设你想在程序中存储一个日期（例如 7/18/14），也许用于程序输出的标题，甚至用于计算目的。存储日期的一种自然方法是将月份赋给名为 month 的整型变量，将日期赋给名为 day 的整型变量，将年份赋给名为 year 的整型变量。因此，以下语句

单击此处查看代码图像

```objc
int month = 7, day = 18, year = 2014;
```

这些语句完全可行。这是一种完全可接受的方法。但是，如果你的程序还需要存储多个日期呢？最好能以某种方式将这些三元变量组合在一起。

你可以在 Objective-C 语言中定义一个名为 date 的结构体，它由表示月份、日期和年份的三个组件组成。此类定义的语法相当简单：

```objc
struct date
{
    int month;
    int day;
    int year;
} ;
```

刚才定义的 date 结构体包含三个整型成员，分别名为 month、day 和 year。本质上，date 的定义在语言中定义了一个新类型，之后可以声明变量为 struct date 类型，如下面的定义所示：

```objc
struct date today;
```

你也可以用单独的定义定义一个名为 purchaseDate 的同类型变量：

```objc
struct date purchaseDate;
```

或者你可以将两个定义放在同一行：

单击此处查看代码图像

```objc
struct date today, purchaseDate;
```

与 int、float 或 char 类型的变量不同，处理结构体变量时需要特殊语法。访问结构体的成员时，需指定变量名，后跟一个句点，然后是成员名。例如，要将变量 today 中 day 的值设置为 21，你可以这样写：

```objc
today.day = 21;
```

请注意，变量名、句点和成员名之间不允许有空格。

等等！这不是我们用来访问对象属性的同一个运算符吗？回想一下，我们可以写这样的语句

```objc
myRect.width = 12;
```

以调用 Rectangle 对象的设置方法（名为 setWidth:），并将参数值 12 传递给它。这里不会产生混淆：编译器会判断点运算符左侧是结构体还是对象，并妥善处理。

回到 struct date 示例，要将 today 中的 year 设置为 2014，可以使用以下表达式：

```objc
today.year = 2014;
```

最后，要测试 month 的值是否等于 12，可以使用如下语句：

单击此处查看代码图像

```objc
if ( today.month == 12 )
 next_month = 1;
```

### 程序 13.10

单击此处查看代码图像

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        struct date
        {
            int month;
            int day;
            int year;
        } ;

        struct date today;

        today.month = 9;
        today.day = 25;
        today.year = 2014;

        NSLog (@"Today's date is %i/%i/%.2i.", today.month,
                 today.day, today.year % 100);
    }
    return 0;
}
```

### 程序 13.10 输出

单击此处查看代码图像

今天的日期是 9/25/14。

main 中的第一条语句定义了名为 date 的结构体，由三个名为 month、day 和 year 的整型成员组成。第二条语句声明变量 today 为 struct date 类型。因此，第一条语句只是向 Objective-C 编译器定义 date 结构体的样子，不会在计算机中保留任何存储空间。第二条语句声明一个 struct date 类型的变量，因此会为存储结构体变量 today 的三个整型成员保留内存。

赋值之后，适当的 NSLog 调用会显示结构体中包含的值。today.year 除以 100 的余数在传递给 NSLog 函数之前计算，因此年份只显示 11。NSLog 调用中的 %.2i 格式字符指定至少显示两个字符，从而强制显示年份的前导零。

在表达式求值方面，结构体成员遵循与 Objective-C 语言中普通变量相同的规则。整型结构体成员除以另一个整数时，执行的是整数除法，如下所示：

单击此处查看代码图像

```objc
century = today.year / 100 + 1;
```

假设你想编写一个简单程序，接受用户输入的今天日期，并向用户显示明天的日期。乍一看，这似乎是一个非常简单的任务。你可以让用户输入今天的日期，然后通过一系列语句计算明天的日期，如下所示：

单击此处查看代码图像

```objc
tomorrow.month = today.month;
tomorrow.day = today.day + 1;
tomorrow.year = today.year;
```

当然，上述语句对大多数日期都能正常工作，但以下两种情况无法正确处理：

- 如果今天的日期是月末
- 如果今天的日期是年末（即今天是 12 月 31 日）

一种简单判断今天日期是否为月末的方法是建立一个整数数组，对应每个月的天数。然后在数组中查找特定月份，即可得到该月的天数。

### 初始化结构体

初始化结构体与初始化数组类似；只需在一对花括号内列出元素，并用逗号分隔每个元素。

要将 date 结构体变量 today 初始化为 2014 年 7 月 2 日，可以使用以下语句：

单击此处查看代码图像

```objc
struct date today = { 7, 2, 2014 };
```

与数组初始化一样，列出的值可以少于结构体包含的成员。因此，语句

```objc
struct date today = { 7 };
```

将 today.month 设置为 7，但不会为 today.day 或 today.year 提供初始值。在这种情况下，它们的默认初始值是未定义的。

可以使用以下表示法以任意顺序指定特定成员进行初始化：

```objc
.member = value
```

在初始化列表中，如下所示：

单击此处查看代码图像

```objc
struct date today = { .month = 7, .day = 2, .year = 2014 };
```

和

单击此处查看代码图像

```objc
struct date today = { .year = 2014 };
```

最后一条语句只是将结构体中的年份设置为 2014。如你所知，另外两个成员是未定义的。

### 结构体嵌套

Objective-C 在定义结构体方面提供了极大的灵活性。例如，你可以定义一个结构体，其本身包含其他结构体作为一个或多个成员，或者可以定义包含数组的结构体。

你在第 10 章“更多关于变量和数据类型”中了解了 typedef 语句。在



在你的 iOS 程序中，你通常需要处理矩形。例如，矩形定义了 iPhone 或 iPad 屏幕上窗口的大小和位置。它们还定义子窗口（或称为子视图）的位置和大小。有三种基本数据类型被使用，并通过 typedef 定义：

- 1. CGPoint，描述一个 (x,y) 点
- 2. CGSize，描述宽度和高度
- 3. CGRect，是一个包含原点（一个 CGPoint）和大小（一个 CGSize）的矩形

以下是来自 Apple 的 CGGeometry.h 头文件的 typedef 定义：

![](img/5c938370611bc26a999128688b854a97_268_0.png)

```
/* Points. */
struct CGPoint {
    CGFloat x;
    CGFloat y;
} ;
typedef struct CGPoint CGPoint;
/* Sizes. */
struct CGSize {
    CGFloat width;
    CGFloat height;
} ;
typedef struct CGSize CGSize;
/* Rectangles. */
struct CGRect {
    CGPoint origin;
    CGSize size;
} ;
typedef struct CGRect CGRect;
```

typedef 提供了一种方便的方式来声明变量，而无需使用关键字 struct。CGFloat 只是基本 float 数据类型的一个 typedef。因此，如果你想声明一个 CGPoint 变量，并将其 x 成员设置为 100，y 成员设置为 200，你可以编写以下代码序列：

```
CGPoint startPt;
startPt.x = 100;
startPt.y = 200;
```

请记住，startPt 是一个结构体而不是对象。（一个很好的指示通常是变量名前没有星号。）Apple 还提供创建 CGRect、CGSize 和 CGRect 结构体的便捷函数。例如

![](img/5c938370611bc26a999128688b854a97_268_1.png)

```
CGPoint startPt = CGPointMake (100.0, 200.0);
```

还有 CGSizeMake 和 CGRectMake 函数，它们的名称暗示了其功能。因此，假设你想定义一个新矩形并将其大小设置为 200 x 100。你可以这样指定其大小：

```
CGSize rectSize;
rectSize.width = 200;
rectSize.height = 100;
```

你可以这样使用 CGSizeMake 函数：

点击此处查看代码图像

```
CGSize rectSize = CGSizeMake (200.0, 100.0);
```

现在让我们继续创建一个带有指定大小和原点的矩形：

点击此处查看代码图像

```
CGRect theFrame;
theFrame.origin = startPt;
theFrame.size = rectSize;
```

（我们这里不会展示 CGRectMake 函数的用法。）

假设稍后你想获取矩形的宽度（也许它变了？）。你可以通过编写这个表达式来实现：

```
theFrame.size.width
```

要将其宽度更改为 175，你可以编写：

```
theFrame.size.width = 175;
```

最后，要将矩形的原点设置为 (0, 0)，这些语句就能搞定：

点击此处查看代码图像

```
theFrame.origin.x = 0.0;
theFrame.origin.y = 0.0;
```

这些只是使用这些结构体的一些示例。如前所述，你很可能会在应用程序中经常使用它们。

## 关于结构体的更多细节

我们应该提到，你在定义结构体时有一些灵活性。首先，你可以在定义结构体的同时声明一个特定结构体类型的变量。你只需在结构体定义的终止分号之前包含变量名即可。

例如，以下语句定义了结构体 date，并声明了 todaysDate 和 purchaseDate 变量为这种类型：

点击此处查看代码图像

```
struct date
{
    int month;
    int day;
    int year;
} todaysDate, purchaseDate;
```

你也可以以通常的方式为变量赋初始值。因此，以下定义了结构体 `date` 和变量 `todaysDate`，并赋予如下初始值：

点击此处查看代码图像

```
struct date
{
    int month;
    int day;
    int year;
} todaysDate = { 9, 25, 2014 };
```

如果在定义结构体时定义了特定结构体类型的所有变量，你可以省略结构体名称。因此，以下语句定义了一个名为 `dates` 的数组，包含 100 个元素：

点击此处查看代码图像

```
struct
{
    int month;
    int day;
    int year;
} dates[100];
```

每个元素是一个包含三个整数成员的结构体：month、day 和 year。因为你没有为结构体提供名称，所以之后声明相同类型变量的唯一方法是显式地再次定义结构体。

## 不要忘记面向对象编程！

现在你知道如何定义结构体来存储日期，并且已经编写了各种例程来操作该日期结构体。但是面向对象编程呢？你不应该创建一个名为 `Date` 的类，然后开发方法来处理 `Date` 对象吗？那不是更好的方法吗？嗯，是的。希望当我们讨论在程序中存储日期时，这个想法已经进入了你的脑海。

当然，如果你在程序中需要处理大量日期，定义类和方法来处理日期是更好的方法。事实上，Foundation 框架有一些类，称为 `NSDate` 和 `NSCalendarDate`，专门为此目的而定义。我们将实现一个 `Date` 类来处理日期作为对象而不是结构体，作为练习留给你。

## 指针

指针使你能够有效地表示复杂数据结构，更改作为参数传递给函数和方法的值，并更简洁高效地处理数组。在本章末尾，我们还会让你了解指针对于 Objective-C 语言中对象实现的重要性。

我们在第 8 章“继承”中介绍了指针的概念，当时我们讨论了 `Point` 和 `Rectangle` 类，并指出你可以对同一个对象有多个引用。

要理解指针的工作方式，你首先必须理解*间接*的概念。我们在日常生活中见证了这一概念。例如，假设我需要为我的打印机购买一个新的碳粉盒。在我工作的公司，采购部门处理所有采购。所以，我给采购部门的 Jim 打电话，请他为我订购新的碳粉盒。Jim 然后给当地的供应商打电话订购碳粉盒。为了获得我的新碳粉盒，我采取了一种间接方法，因为我没有直接从供应商那里订购碳粉盒。

同样的间接概念也适用于 Objective-C 中指针的工作方式。指针提供了一种间接访问特定数据项值的方法。就像有理由通过采购部门订购新碳粉盒（例如，我不需要知道碳粉盒是从哪家特定商店订购的）一样，在 Objective-C 中有时使用指针也是有充分理由的。

但别多说了；是时候看看指针实际上是如何工作的。假设你定义了一个名为 count 的变量，如下所示：

```
int count = 10;
```

你可以定义另一个变量，名为 intPtr，它使你能够间接访问 count 的值，声明如下：

```
int *intPtr;
```

星号向 Objective-C 系统定义变量 intPtr 是指向 int 类型的指针。这意味着程序将使用 intPtr 间接访问一个或多个整数变量的值。

你已经看到我们在之前程序的 scanf 调用中如何使用 & 运算符。这个一元运算符，称为地址运算符，在 Objective-C 中创建指向变量的指针。所以如果 x 是特定类型的变量，表达式 &x 就是指向该变量的指针。如果你愿意，可以将表达式 &x 赋给任何已声明为与 x 相同类型的指针的指针变量。

因此，给定 count 和 intPtr 的定义，你可以编写这样的语句：

```
intPtr = &count;
```

以在 intPtr 和 count 之间建立间接引用。地址运算符将变量 count 的指针而不是 count 的值赋给变量 intPtr。图 13.1 说明了 intPtr 和 count 之间建立的链接。有向线说明了 intPtr 不直接包含 count 的值，而是包含指向变量 count 的指针的概念。

![](img/5c938370611bc26a999128688b854a97_271_0.png)

图 13.1 指向整数的指针

要通过指针变量 intPtr 引用 count 的内容，你使用间接运算符，即星号 (*)。如果 x 被定义为 int 类型，语句

```
x = *intPtr;
```

将通过 intPtr 间接引用的值赋给变量 x。因为 intPtr 之前已指向 count，这条语句的效果是将变量 count 中包含的值（即 10）赋给变量 x。

程序 13.11 包含了之前的语句，并说明了两个基本的指针运算符：地址运算符 (&) 和间接运算符 (*)。

程序 13.11





// Program to illustrate pointers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int count = 10, x;
        int *intPtr;

        intPtr = &count;
        x = *intPtr;

        NSLog (@"count = %i, x = %i", count, x);
    }
    return 0;
}

### 程序 13.11 输出

count = 10, x = 10

变量 count 和 x 按照常规方式被声明为整型变量。在下一行，变量 intPtr 被声明为“指向 int 的指针”类型。请注意，你可以将这两行声明合并为一行：

```
int count = 10, x, *intPtr;
```

接下来，将地址运算符应用于变量 count，其效果是创建指向该变量的指针，程序随后将该指针赋值给变量 intPtr。

程序中下一条语句的执行过程如下：

```
x = *intPtr;
```

间接运算符告诉 Objective-C 系统将变量 intPtr 视为包含指向另一个数据项的指针。随后使用该指针来访问所需的数据项，其类型由指针变量的声明指定。因为你在声明变量时告诉了编译器 intPtr 指向整数，所以编译器知道表达式 *intPtr 引用的值是整数。另外，因为你在前一条程序语句中将 intPtr 设置为指向变量 count，因此该表达式间接访问 count 的值。

程序 13.12 说明了指针变量的一些有趣特性。该程序使用了指向字符的指针。

### 程序 13.12

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        char c = 'Q';
        char *charPtr = &c;

        NSLog (@"%c %c", c, *charPtr);

        c = '/';
        NSLog (@"%c %c", c, *charPtr);

        *charPtr = '(';
        NSLog (@"%c %c", c, *charPtr);
    }
    return 0;
}
```

### 程序 13.12 输出

```
Q Q
//
((
```

字符变量 c 被定义并初始化为字符 'Q'。在程序的下一行，变量 charPtr 被定义为“指向 char 的指针”类型，这意味着存储在该变量中的任何值都应被视为对字符的间接引用（指针）。请注意，你可以按照常规方式为此变量赋予初始值。你在程序中赋给 charPtr 的值是指向变量 c 的指针，它是通过对变量 c 应用地址运算符获得的。（请注意，如果 c 在此语句之后才被定义，这种初始化会产生编译器错误，因为变量必须始终在其值在表达式中被引用之前声明。）

变量 charPtr 的声明及其初始值的赋值也可以用两条独立的语句来等价表达，如下所示：

```
char *charPtr;
charPtr = &c;
```

（而不是通过以下语句

```
char *charPtr;
*charPtr = &c;
```

如单行声明所暗示的那样）。

请记住，在 Objective-C 中，指针的值在被设置为指向某个对象之前是没有意义的。

第一次 NSLog 调用仅显示变量 c 的内容以及 charPtr 引用的变量的内容。因为你将 charPtr 设置为指向变量 c，所以显示的值是 c 的内容，这由程序输出的第一行得到验证。

在程序的下一行，字符 '/' 被赋值给字符变量 c。因为 charPtr 仍然指向变量 c，所以在随后的 NSLog 调用中显示 *charPtr 的值会在终端上正确显示 c 的这个新值。这是一个重要概念。除非 charPtr 的值发生变化，否则表达式 *charPtr 始终访问 c 的值。因此，随着 c 的值变化，*charPtr 的值也随之变化。

前面的讨论可以帮助你理解程序中接下来出现的语句是如何工作的。我们提到，除非 charPtr 被更改，否则表达式 *charPtr 将始终引用 c 的值。因此，在表达式

```
*charPtr = '(';
```

中，左括号字符正在被赋值给 c。更正式地说，字符 '(' 被赋值给 charPtr 指向的变量。你知道这个变量是 c，因为你在程序开始时将指向 c 的指针放在了 charPtr 中。

前面的概念是理解指针操作的关键。如果此时它们仍然显得有些不清楚，请回顾它们。

## 指针和结构

你已经了解如何定义指向基本数据类型（如 int 或 char）的指针。但你也可以定义指向结构的指针。本章前面，你定义了 date 结构，如下所示：

```
struct date
{
 int month;
 int day;
 int year;
 };
```

正如你定义 struct date 类型的变量一样，如

```
struct date todaysDate;
```

你可以定义一个变量作为指向 struct date 变量的指针：

```
struct date *datePtr;
```

然后，你可以按预期方式使用刚刚定义的变量 datePtr。例如，你可以使用以下赋值语句将其设置为指向 todaysDate：

```
datePtr = &todaysDate;
```

进行此类赋值后，你可以通过以下方式间接访问 datePtr 指向的日期结构的任何成员：

```
(*datePtr).day = 21;
```

该语句将 datePtr 指向的日期结构的 day 设置为 21。需要括号是因为结构成员运算符句点（.）的优先级高于间接运算符星号（*）。

要测试 datePtr 指向的日期结构中存储的 month 的值，你可以使用如下语句：

```
if ( (*datePtr).month == 12 )
```

指向结构的指针使用非常频繁，以至于语言有一个特殊的运算符。结构指针运算符 ->（由连字符后跟大于号组成）允许原本可以写作

```
(*x).y
```

的表达式更清晰地表示为

```
x->y
```

因此，你可以方便地将前面的 if 语句写成如下形式：

```
if ( datePtr->month == 12 )
```

...

我们使用结构指针的概念重写了程序 13.10，即第一个说明结构的程序。程序 13.13 展示了这个程序。

### 程序 13.13

点击此处查看代码图像

```
// Program to illustrate structure pointers
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        struct date
        {
            int month;
            int day;
            int year;
        } ;

        struct date today, *datePtr;

        datePtr = &today;
        datePtr->month = 9;
        datePtr->day = 25;
        datePtr->year = 2014;

        NSLog (@"Today's date is %i/%i/%.2i.",
            datePtr->month, datePtr->day, datePtr->year % 100);
    }
    return 0;
}
```

### 程序 13.13 输出

Today's date is 9/25/14.

## 指针、方法和函数

你可以按照常规方式将指针作为参数传递给方法或函数，并且可以让函数或方法将指针作为其结果返回。仔细想想，你的 `alloc` 和 `init` 方法一直都在做这件事——返回指针。我们将在本章末尾更详细地介绍这一点。

现在考虑程序 13.14。

### 程序 13.14

点击此处查看代码图像

```
// Pointers as arguments to functions
#import <Foundation/Foundation.h>

void exchange (int *pint1, int *pint2)
{
    int temp;

    temp = *pint1;
    *pint1 = *pint2;
    *pint2 = temp;
}

int main (int argc, char * argv[])
{
    @autoreleasepool {
        void exchange (int *pint1, int *pint2);
        int i1 = -5, i2 = 66, *p1 = &i1, *p2 = &i2;

        NSLog (@"i1 = %i, i2 = %i", i1, i2);
        exchange (p1, p2);
        NSLog (@"i1 = %i, i2 = %i", i1, i2);

        exchange (&i1, &i2);
        NSLog (@"i1 = %i, i2 = %i", i1, i2);
    }
    return 0;
}
```

### 程序 13.14 输出

```
i1 = -5, i2 = 66
i1 = 66, i2 = -5
i1 = -5, i2 = 66
```

`exchange` 函数的目的是交换其两个参数所指向的两个整数值。局部整数变量 `temp` 用于在交换过程中保存其中一个整数值。其值被设置为 `pint1` 所指向的整数。然后将 `pint2` 所指向的整数复制到 `pint1` 所指向的整数中，并将 `temp` 的值存储在 `pint2` 所指向的整数中，从而完成交换。

`main` 例程定义了值分别为 -5 和 66 的整数 `i1` 和 `i2`。两个整数



接着定义指针 p1 和 p2，并分别使其指向 i1 和 i2。程序随后显示 i1 和 i2 的值，并调用 exchange 函数，将两个指针（p1 和 p2）作为参数传递。exchange 函数交换 p1 所指向的整数包含的值与 p2 所指向的整数包含的值。因为 p1 指向 i1，p2 指向 i2，该函数交换了 i1 和 i2 的值。第二次 NSLog 调用的输出验证了交换工作正常。

第二次调用 exchange 稍微有趣一些。这次，传递给函数的参数是通过对这两个变量应用地址运算符即时生成的指向 i1 和 i2 的指针。因为表达式 &i1 生成一个指向整数变量 i1 的指针，这与函数对第一个参数（指向整数的指针）所期望的类型一致。第二个参数也是如此。从程序的输出可以看出，exchange 函数完成了它的工作，并将 i1 和 i2 的值切换回了它们的原始值。

详细研究程序 13.14。它通过一个小示例说明了在 Objective-C 中处理指针时的关键概念。

## 指针和数组

如果你有一个名为 values 的 100 个整数的数组，可以定义一个名为 valuesPtr 的指针，并使用以下语句访问该数组中包含的整数：

```
int *valuesPtr;
```

当你定义一个将用于指向数组元素的指针时，你不应将指针指定为“指向数组的指针”类型，而应将指针指定为指向数组中包含的元素类型。

如果你有一个名为 fracts 的 Fraction 对象数组，可以同样使用以下语句定义一个用于指向 fracts 中元素的指针：

```
Fraction **fractsPtr;
```

要使 valuesPtr 指向 values 数组的第一个元素，只需写出以下内容：

```
valuesPtr = values;
```

在这种情况下不使用地址运算符，因为 Objective-C 编译器将没有下标的数组名视为指向数组第一个元素的指针。因此，仅指定没有下标的 values 就会生成一个指向 values 第一个元素的指针。

生成指向 values 开头的指针的等效方法是将地址运算符应用于数组的第一个元素。因此，语句

```
valuesPtr = &values[0];
```

起到了将指向 values 第一个元素的指针放入指针变量 valuesPtr 的相同目的。

要显示 fractsPtr 指向的数组 fracts 中的 Fraction 对象，你会写出以下语句：

```
[*fractsPtr print];
```

使用指针访问数组的真正威力在你想要遍历数组元素时才体现出来。如果 `valuesPtr` 按前面所述定义，并设置为指向 `values` 的第一个元素，你可以使用表达式

```
*valuesPtr
```

以访问 `values` 数组的第一个整数（即 `values[0]`）。要通过 `valuesPtr` 变量引用 `values[3]`，可以向 `valuesPtr` 加 3，然后应用间接运算符：

```
*(valuesPtr + 3)
```

一般来说，你可以使用表达式

```
*(valuesPtr + i)
```

以访问 `values[i]` 中包含的值。

因此，要将 `values[10]` 设置为 27，你可以写出以下表达式：

```
values[10] = 27;
```

或者，使用 `valuesPtr`，你可以写出：

```
*(valuesPtr + 10) = 27;
```

要使 `valuesPtr` 指向 `values` 数组的第二个元素，你将地址运算符应用于 `values[1]` 并将结果赋给 `valuesPtr`：

```
valuesPtr = &values[1];
```

如果 `valuesPtr` 指向 `values[0]`，你可以通过简单地向 `valuesPtr` 的值加 1 来使其指向 `values[1]`：

```
valuesPtr += 1;
```

这是 Objective-C 中完全有效的表达式，可用于任何数据类型的指针。

一般来说，如果 `a` 是类型 `x` 元素的数组，`px` 是“指向 x 的指针”类型，且 `i` 和 `n` 是整数常量或变量，语句

```
px = a;
```

将 `px` 设置为指向 `a` 的第一个元素，表达式

```
*(px + i)
```

随后引用 `a[i]` 中包含的值。此外，语句

```
px += n;
```

将 `px` 设置为指向数组中再往后 `n` 个元素，无论数组包含什么类型的元素。

假设 `fractionsPtr` 指向存储在分数数组中的一个分数。进一步假设你想将其与数组下一个元素中包含的分数相加，并将结果赋给 `Fraction` 对象 `result`。你可以通过写出以下内容来实现：

单击此处查看代码图像

```
result = [*fractionsPtr add: *(fractionsPtr + 1)];
```

递增和递减运算符（++ 和 --）在处理指针时特别方便。对指针应用递增运算符的效果与向指针加 1 相同，而对指针应用递减运算符的效果与从指针减 1 相同（这里的 1 表示一个单位，即指针声明所指向的数据项的大小）。因此，如果 textPtr 被定义为 char 指针，并设置为指向名为 text 的 char 数组的开头，语句

```
++textPtr;
```

将使 textPtr 指向 text 中的下一个字符，即 text[1]。类似地，语句

```
--textPtr;
```

将使 textPtr 指向 text 中的前一个字符（当然，假设在执行此语句之前 textPtr 并未指向 text 的开头）。

在 Objective-C 中比较两个指针变量是完全有效的。在比较同一数组中的两个指针时，这特别有用。例如，你可以测试指针 valuesPtr，看它是否指向包含 100 个元素的数组末尾之后，方法是将其与指向数组最后一个元素的指针进行比较。因此，表达式

```
valuesPtr > &values[99]
```

如果 valuesPtr 指向 values 数组最后一个元素之后，则该表达式为真（非零），否则为假（零）。根据我们之前的讨论，你可以用其等效表达式替换前面的表达式：

```
valuesPtr > values + 99
```

这是可能的，因为没有下标的 values 是指向 values 数组开头的指针。（请记住，这与写 &values[0] 相同。）

程序 13.15 说明了指向数组的指针。arraySum 函数计算整数数组中包含的元素之和。

## 程序 13.15

单击此处查看代码图像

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
    @autoreleasepool {
        int arraySum (int array[], int n);
        int values[10] = { 3, 7, -9, 3, 6, -1, 7, 9, 1, -5 } ;
        NSLog (@"The sum is %i", arraySum (values, 10));
    }
    return 0;
}
```

## 程序 13.15 输出

和为 21

在 arraySum 函数内部，定义整数指针 arrayEnd，并将其设置为指向数组最后一个元素之后的位置。然后设置一个 for 循环来遍历数组的元素；进入循环时，ptr 的值被设置为指向数组的开头。每次循环时，ptr 指向的数组元素被加到 sum 中。for 循环随后递增 ptr 的值，使其指向数组中的下一个元素。当 ptr 指向数组末尾之后时，for 循环退出，并将 sum 的值返回给调用者。

## 它是数组，还是指针？

要将数组传递给函数，只需指定数组名，就像之前调用 arraySum 函数时所做的那样。但我们在本节中也提到，要生成指向数组的指针，只需指定数组名。这意味着在调用 arraySum 函数时，指向数组 values 的指针被传递给了函数。情况正是如此，这也解释了为什么你可以从函数内部更改数组的元素。

但是，如果将指向数组的指针传递给函数，为什么函数内部的形参没有声明为指针？换句话说，在 arraySum 函数中 array 的声明中，为什么不使用此声明？

```
int *array;
```

从函数内部对数组的所有引用不都应该使用指针变量吗？

要回答这些问题，我们必须首先重申我们之前关于指针和数组的说法。我们提到，如果 valuesPtr 指向与名为 values 的数组中包含的元素相同类型的元素，那么表达式 *(valuesPtr + i) 等价于表达式 values[i]，前提是 valuesPtr 已被设置为指向 values 的开头。由此可知，你也可以使用表达式 *(values + i) 来引用数组 values 的第 i 个元素——并且，一般来说，如果 x 是任何类型的数组，表达式 x[i] 在 Objective-C 中始终可以等价地表示为 *(x + i)。

如你所见，在 Objective-C 中，指针和数组关系密切，这就是为什么你可以在 arraySum 函数中将 array 声明为“int 数组”类型，或声明为“指向 int 的指针”类型。在前面的程序中，任一声明都可以正常工作。试试看吧。

如果你将使用索引号来引用数组的元素，请将相应的形参声明为数组。这更准确地反映了函数对数组的使用。同样，


如果你将参数用作指向数组的指针，请将其声明为指针类型。

## 指向字符串的指针

使用数组指针最常见的应用之一是将其用作指向字符串的指针。这样做的原因是记法方便且高效。为了展示使用指向字符串的指针有多容易，让我们编写一个名为 copyString 的函数，用于将一个字符串复制到另一个字符串中。如果你使用常规的数组索引方法来编写这个函数，可能会像下面这样编写该函数：

单击此处查看代码图片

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

如果使用指针编写 copyString，则不再需要索引变量 i。程序 13.16 展示了指针版本。

### 程序 13.16

单击此处查看代码图片

```
#import <Foundation/Foundation.h>
void copyString (char *to, char *from)
{
    for ( ; *from != '\0'; ++from, ++to )
        *to = *from;
    *to = '\0';
}

int main (int argc, char * argv[])
{
    @autoreleasepool {
        void copyString (char *to, char *from);
        char string1[] = "A string to be copied.";
        char string2[50];
        copyString (string2, string1);
        NSLog (@"%s", string2);
        copyString (string2, "So is this.");
        NSLog (@"%s", string2);
    }
    return 0;
}
```

### 程序 13.16 输出

```
A string to be copied.
So is this.
```

copyString 函数将两个形参 to 和 from 定义为字符指针，而不是字符数组，这与之前版本的 copyString 中的做法不同。这反映了函数将如何使用这两个变量。

然后进入一个 for 循环（没有初始条件），将 from 指向的字符串复制到 to 指向的字符串中。每次循环时，from 和 to 指针各自加 1。这使得 from 指针指向源字符串中下一个要复制的字符，并使 to 指针指向目标字符串中下一个字符要存储的位置。

当 from 指针指向空字符时，for 循环退出。然后函数将空字符放在目标字符串的末尾。

在 main 例程中，copyString 函数被调用了两次——第一次是将 string1 的内容复制到 string2，第二次是将常量字符串 "So is this." 的内容复制到 string2。2

2 注意程序中字符串 "A string to be copied." 和 "So is this." 的用法。这些不是字符串对象，而是 C 风格字符串，区别在于字符串前面没有 @ 字符。这两种类型不能互换。如果函数期望 char 数组作为参数，你可以传递 char 类型的数组或 C 风格字符串常量，但不能传递字符串对象。

## 常量字符串和指针

该调用

![](img/5c938370611bc26a999128688b854a97_282_0.png)

```
copyString (string2, "So is this.");
```

在前面程序中的工作方式表明，当常量字符串作为参数传递给函数时，该字符串实际上是作为指针传递的。这不仅在此情况下成立，还可以概括为：在 Objective-C 中，每当使用常量字符串时，都会生成一个指向该字符串的指针。

这一点现在听起来可能有点令人困惑，但如我们在第 4 章“数据类型和表达式”中简要提到过，这里提到的常量字符串称为 C 风格字符串。它们不是对象。如你所知，常量字符串对象是通过在字符串前加上 @ 符号创建的，例如 @"This is okay."。你不能互相替代。

因此，如果 textPtr 被声明为字符指针，如下所示：

```
char *textPtr;
```

则下面的语句

![](img/5c938370611bc26a999128688b854a97_282_1.png)

```
textPtr = "A character string.";
```

将指向常量字符串“A character string.”的指针赋给 textPtr。请注意在此处区分字符指针和字符数组，因为之前所示的赋值类型对字符数组无效。例如，如果 text 被定义为 char 数组，如下所示：

```
char text[80];
```

你不能编写这样的语句：

```
text = "This is not valid.";
```

Objective-C 只允许你在初始化字符数组时执行这种类型的赋值：

单击此处查看代码图片

```
char text[80] = "This is okay.";
```

以这种方式初始化 text 数组并不会将指向字符串 "This is okay." 的指针存储在 text 中。相反，实际字符本身后面跟着一个终止空字符，存储在 text 数组的相应元素中。

如果 text 是字符指针，使用以下语句初始化 text：

```
char *text = "This is okay.";
```

这将把指向字符串 "This is okay." 的指针赋给它。

## 再谈递增和递减运算符

到目前为止，每当你使用递增或递减运算符时，它都是表达式中唯一出现的运算符。当你编写表达式 ++x 时，你知道这会给变量 x 的值加 1。正如你刚才看到的，如果 x 是指向数组的指针，这会使 x 指向数组的下一个元素。

你可以在包含其他运算符的表达式中使用递增和递减运算符。在这种情况下，更精确地了解这些运算符的工作原理变得很重要。

每当你使用递增和递减运算符时，你总是将它们放在被递增或递减的变量之前。因此，要递增变量 i，你只需编写以下内容：

```
++i;
```

你也可以将递增运算符放在变量之后，如下所示：

```
i++;
```

两种表达式都有效，并且都达到相同的结果：递增 i 的值。在第一种情况中，++ 放在操作数之前，递增操作更准确地标识为前递增。在第二种情况中，++ 放在操作数之后，该操作标识为后递增。

同样的讨论也适用于递减运算符。因此，语句

```
--i;
```

从技术上讲执行 i 的前递减，而语句

```
i--;
```

执行 i 的后递减。两者都有相同的净结果：从 i 的值中减去 1。当递增和递减运算符用于更复杂的表达式时，这些运算符的前置和后置性质之间的区别就体现出来了。

假设你有两个整数，称为 i 和 j。如果将 i 的值设置为 0，然后编写语句

```
j = ++i;
```

赋给 j 的值是 1（而不是你可能期望的 0）。在前递增运算符的情况下，值在其值用于表达式之前先递增。因此，在前面的表达式中，i 的值先从 0 递增到 1，然后其值被赋给 j，就好像编写了以下两条语句：

```
++i;
j = i;
```

如果在语句中使用后递增运算符

```
j = i++;
```

i 在其值被赋给 j 之后才递增。因此，如果在执行前面的语句之前 i 为 0，则 0 会被赋给 j，然后 i 加 1，就好像使用了以下语句：

```
j = i;
i++;
```

作为另一个示例，如果 i 等于 1，语句

```
x = a[--i];
```

的效果是将 a[0] 的值赋给 x，因为变量 i 在其值用于为 a 编制索引之前先递减。语句

```
x = a[i--];
```

代替使用会将 a[1] 的值赋给 x，因为 i 在其值用于为 a 编制索引之后才递减。

作为前递增和后递增运算符以及前递减和后递减运算符之间区别的第三个示例，函数调用

```
NSLog(@"%i", ++i);
```

先递增 i，然后将其值发送到 NSLog 函数，而调用

```
NSLog(@"%i", i++);
```

在其值被发送到函数之后才递增 i。因此，如果 i 等于 100，第一个 NSLog 调用会在终端显示 101，而第二个 NSLog 调用会显示 100。无论哪种情况，语句执行后 i 的值都将等于 101。

在介绍程序之前，作为本主题的最后一个示例，如果 textPtr 是字符指针，表达式

```
* (++textPtr)
```




首先递增 textPtr 然后获取它所指向的字符，而表达式
*(textPtr++)
在其值递增之前获取 textPtr 所指向的字符。在任一情况下，都不需要括号，因为 * 和 ++ 运算符具有相同的优先级，但从右到左结合。

让我们回到 [程序 13.16] 中的 copyString 函数，并重写它以将递增操作直接合并到赋值语句中。

因为在 for 循环内部执行赋值语句后，to 和 from 指针每次都会递增，所以应将它们作为后置递增操作合并到赋值语句中。[程序 13.16] 的修订版 for 循环则变成如下所示：

```
for ( ; *from != '\0'; )
   *to++ = *from++;
```

循环内赋值语句的执行过程如下。将检索 from 所指向的字符，然后递增 from 使其指向源字符串中的下一个字符。被引用的字符将存储在 to 所指向的位置；然后递增 to 使其指向目标字符串中的下一个位置。

之前的 for 语句似乎并不值得，因为它既没有初始表达式也没有循环表达式。事实上，当以 while 循环形式表达时，逻辑会更好，如 [程序 13.17] 所示，该程序展示了 copyString 函数的新版本。while 循环利用了空字符等于值 0 这一事实，这是经验丰富的 Objective-C 程序员常用的做法。

## 程序 13.17

[点击此处查看代码图像]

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

int main (int argc, char * argv[])
{
    @autoreleasepool {
        void copyString (char *to, char *from);
        char string1[] = "A string to be copied.";
        char string2[50];

        copyString (string2, string1);
        NSLog (@"%s", string2);

        copyString (string2, "So is this.");
        NSLog (@"%s", string2);
    }
    return 0;
}
```

## 程序 13.17 输出

```
A string to be copied.
So is this.
```

## 指针上的操作

如本章所示，您可以从指针中加上或减去整数值。此外，您可以比较两个指针，以查看它们是否相等，或者一个指针是否小于或大于另一个指针。指针上允许的唯一其他操作是减去同一类型的两个指针。在 Objective-C 中，减去两个指针的结果是两个指针之间包含的元素数量。因此，如果 a 指向任意类型元素的数组，而 b 指向同一数组中更靠后的另一个元素，则表达式 b - a 表示这两个指针之间的元素数量。例如，如果 p 指向数组 x 中的某个元素，则语句

```
n = p - x;
```

将变量 n（此处假设为整数变量）赋值为 p 所指向的 x 内元素的索引号。因此，如果 p 通过诸如

```
p = &x[99];
```

之类的语句被设置为指向 x 中的第 100 个元素，则在执行上述减法后，n 的值将为 99。

## 函数指针

这是一种稍微高级一些的概念，但为完整起见在此介绍，即函数指针的概念。使用函数指针时，Objective-C 编译器不仅需要知道指针变量指向一个函数，还需要知道该函数返回的值的类型，以及其参数的数量和类型。要声明一个名为 fnPtr 的变量，其类型为“指向返回 int 且不接受参数的函数的指针”，请编写此声明：

```
int (*fnPtr) (void);
```

*fnPtr 周围的括号是必需的；否则，Objective-C 编译器会将上述语句视为名为 fnPtr 的函数的声明，该函数返回指向 int 的指针（因为函数调用运算符 () 的优先级高于指针间接运算符 *）。

要将函数指针设置为指向特定函数，只需将函数名赋值给它即可。因此，如果 lookup 是一个返回 int 且不接受参数的函数，则语句

```
fnPtr = lookup;
```

将把指向该函数的指针存储在函数指针变量 fnPtr 中。在函数名后不跟一组括号的写法，其处理方式类似于不带下标的数组名。Objective-C 编译器会自动生成指向指定函数的指针。允许在函数名前加上取地址符，但不是必须的。

如果 lookup 函数在程序中未先前定义，则必须在进行上述赋值之前声明该函数。诸如

```
int lookup (void);
```

之类的语句在将指向该函数的指针赋值给变量 fnPtr 之前是必需的。

您可以通过对指针应用函数调用运算符，并在括号内列出函数的任何参数，来间接调用通过指针变量引用的函数。例如

```
entry = fnPtr ();
```

调用 fnPtr 所指向的函数，并将返回值存储在变量 entry 中。

函数指针的一个常见应用是将它们作为参数传递给其他函数。标准库在函数 qsort 中使用了这种方法，该函数对数据元素数组执行快速排序。该函数将一个函数指针作为其参数之一，每当 qsort 需要比较正在排序的数组中的两个元素时就会调用该函数。这样一来，qsort 可用于排序任何类型的数组，因为数组中任何两个元素的实际比较是由用户提供的函数完成的，而不是由 qsort 函数本身完成的。

在 Foundation 框架中，某些方法将函数指针作为参数。例如，方法 sortUsingFunction:context: 定义在 NSMutableArray 类中，每当待排序数组中的两个元素需要比较时就会调用指定的函数。

函数指针的另一个常见应用是创建分发表。您无法将函数本身存储在数组的元素中。但是，您可以将函数指针存储在数组中。基于此，您可以创建包含待调用函数指针的表。例如，您可以创建一个表来处理用户输入的不同命令。表中的每个条目可以同时包含命令名和用于处理该特定命令的待调用函数指针。现在，每当用户输入命令时，您都可以在表中查找该命令并调用相应的函数来处理它。

## 指针与内存地址

在结束对 Objective-C 中指针的讨论之前，我们应该指出其实现的细节。计算机内存可以被概念化为一系列存储单元的集合。计算机内存中的每个单元都有一个称为地址的编号与之关联。通常，计算机内存的第一个地址编号为 0。在大多数计算机系统中，一个单元为 1 字节。

计算机使用内存来存储计算机程序的指令，并存储与程序关联的变量的值。因此，如果您声明一个名为 count 的 int 类型变量，系统会在程序执行期间分配内存位置来保存 count 的值。例如，该位置可能位于计算机内存中的地址 1000FF16 处。

幸运的是，您无需关心分配给变量的特定内存地址；系统会自动处理它们。但是，了解每个变量都与唯一的内存地址关联这一知识，将帮助您理解指针的工作方式。

每当您在 Objective-C 中对变量应用取地址运算符时，生成的值是



该变量在计算机内存中的实际地址。（显然，这就是地址运算符名称的由来。）因此，该语句

```
intPtr = &count;
```

将变量 count 在计算机内存中被分配的地址赋值给 intPtr。因此，如果 count 位于地址 1000FF₁₆，该语句将把值 0x1000FF 赋给 intPtr。

将间接运算符应用于指针变量，如表达式所示

```
*intPtr
```

其效果是将指针变量中包含的值视为内存地址。然后获取该内存中存储的值，并根据为指针变量声明的类型进行解释。因此，如果 intPtr 是指向 int 类型的指针，系统将把由 *intPtr 给出的内存地址中存储的值解释为整数。

## 它们不是对象！

现在你已经知道如何定义数组、结构体、字符串和联合体，以及如何在程序中操作它们。请记住一个基本事实：它们不是对象。因此，你不能向它们发送消息。你也无法利用它们充分发挥诸如 Foundation 框架提供的内存分配策略等优秀特性。这就是我曾鼓励你跳过本章、稍后再回来学习的原因之一。总的来说，学习如何使用 Foundation 中将数组和字符串定义为对象的类，要比使用语言内置的类型更有益。只有在真正需要时才使用本章定义的类型——希望你用不着！

## 杂项语言特性

某些语言特性不太适合放入其他章节，因此我们将它们放在这里。

## 复合字面量

复合字面量是用括号括起来的类型名，后跟一个初始化列表。它创建一个指定类型的无名值，其作用域限于创建它的块，或者如果在任何块之外定义，则具有全局作用域。在后一种情况下，所有初始化器都必须是常量表达式。

请看示例：

Click here to view code image

```
(struct date) { .month = 7, .day = 2, .year = 2014 }
```

该表达式生成一个具有指定初始值的 struct date 类型结构体。你可以将其赋值给另一个 struct date 结构体，如下所示：

Click here to view code image

```
theDate = (struct date) { .month = 7, .day = 2, .year = 2014 };
```

或者你可以将其传递给期望 struct date 类型参数的函数或方法，如下所示：

Click here to view code image

```
setStartDate((struct date) { .month = 7, .day = 2, .year = 2014 });
```

此外，你还可以定义非结构体类型。例如，如果 `intPtr` 是 `int *` 类型，则语句

Click here to view code image

```
intPtr = (int [100]) { [0] = 1, [50] = 50, [99] = 99 };
```

（该语句可以出现在程序中的任何位置）将 `intPtr` 设置为指向包含 100 个整数的数组，其中 3 个元素按指定方式初始化。

如果未指定数组的大小，则由初始化列表确定其大小。

## goto 语句

执行 `goto` 语句会导致程序直接跳转到指定的位置。为了标识程序中跳转的目标位置，需要一个标签。`label` 是按照与变量名相同的规则形成的名称；它后面必须紧跟一个冒号。标签放置在要跳转到的语句之前，并且必须出现在与 `goto` 相同的函数或方法中。

例如，语句

```
goto out_of_data;
```

会导致程序立即跳转到由标签 `out_of_data` 前置的语句。该标签可以位于函数或方法中的任何位置，在 `goto` 之前或之后，并可以如下所示使用：

Click here to view code image

```
out_of_data: NSLog(@"Unexpected end of data."); ...
```

懒惰的程序员经常滥用 `goto` 语句来跳转到代码的其他部分。`goto` 语句会中断程序的正常顺序流程。因此，程序更难以跟踪。在程序中使用大量的 `goto` 会使其无法解读。出于这个原因，`goto` 语句不被视为良好编程风格的一部分。

## 空语句

Objective-C 允许你在任何可以出现普通程序语句的地方放置一个单独的分号。这种语句（称为 `null 语句`）的效果是不执行任何操作。这可能看起来相当无用，但程序员经常在 `while`、`for` 和 `do` 语句中这样做。例如，以下语句的目的是将从 `标准输入`（默认情况下是你的终端）读取的所有字符存储到 `text` 指向的字符数组中，直到遇到换行符。该语句使用库例程 `getchar`，它一次从标准输入读取并返回一个字符：

```
while ( *text++ = getchar() ) != '\n' );
```

所有操作都在 `while` 语句的循环条件部分中执行。需要空语句是因为编译器将循环表达式后面的语句视为循环体。如果没有空语句，编译器将把程序中接下来的任何语句视为程序循环的循环体。

## 逗号运算符

可以说，位于优先级图腾柱最底部的是逗号运算符。在第 5 章中，我们指出，在 for 语句中，可以通过用逗号分隔每个表达式，在任何字段中包含多个表达式。例如，以下开头的 for 语句

```
for ( i = 0, j = 100; i != 10; ++i, j -= 10 )
...
```

在循环开始前将 i 的值初始化为 0，j 的值初始化为 100，并在循环体执行后递增 i 的值并从 j 的值中减去 10。

由于 Objective-C 中的所有运算符都会产生一个值，因此逗号运算符的值是最右侧表达式的值。

## sizeof 运算符

虽然你绝不应该对程序中数据类型的大小做出假设，但有时你需要知道这些信息。这可能发生在使用 malloc 等库例程进行动态内存分配时，或者在将数据写入或归档到文件时。

Objective-C 提供了一个名为 sizeof 的运算符，你可以使用它来确定数据类型或对象的大小。sizeof 运算符以字节为单位返回指定项目的大小。sizeof 运算符的参数可以是变量、数组名、基本数据类型名、对象、派生数据类型名或表达式。例如，编写

```
sizeof (int)
```

将给出存储一个整数所需的字节数。在我的 MacBook Air 上，这会产生 4（即 32 位）的结果。如果 x 被声明为包含 100 个 int 的数组，则表达式

```
sizeof (x)
```

将给出存储 x 中 100 个整数所需的存储量。

假设 myFract 是一个包含两个 int 实例变量（分子和分母）的 Fraction 对象，则表达式

```
sizeof (myFract)
```

在任何使用 4 字节表示指针的系统上，这都会产生值 4。事实上，这是 sizeof 对任何对象产生的值，因为这里你询问的是指向对象数据的指针的大小。要获取存储 Fraction 对象实例的实际数据结构的大小，你应改为编写以下内容：

```
sizeof (*myFract)
```

在我的 MacBook Air 上，这会给出 12 的值。分子和分母各占 4 字节，再加上本章末尾“事物的工作原理”部分中提到的继承的 isa 成员的另外 4 字节。

表达式

```
sizeof (struct data_entry)
```

其值为存储一个 `data_entry` 结构体所需的存储量。如果 `data` 被定义为 `struct data_entry` 元素的数组，则表达式

Click here to view code image

```
sizeof (data) / sizeof (struct data_entry)
```

给出 `data` 中包含的元素数量（`data` 必须是先前定义的数组，而不是形式参数或外部引用的数组）。表达式

Click here to view code image

```
sizeof (data) / sizeof (data[0])
```

产生相同的结果。

尽可能使用 `sizeof` 运算符，以避免在程序中计算并硬编码大小。

## 命令行参数

通常会开发出需要用户在终端中输入少量信息的程序。这些信息可能包括一个数字，表示你想要计算的三角数，或者一个你想在字典中查找的单词。

与其让程序向用户请求此类信息，不如在程序执行时向程序提供信息。命令行参数提供了此功能。

我们已经指出，函数 `main` 唯一的特殊之处在于它的名称是特殊的；它指定了程序执行的起始位置。事实上，运行时系统在程序执行开始时实际上会调用函数 `main`，就像你从自己的程序中调用函数一样。当 `main` 执行完成后，控制权将返回给运行时系统，从而知道你的程序已完成。

当运行时系统调用 `main` 时，会向该函数传递两个参数。第一个参数（按惯例称为 `argc`，即参数计数）是一个整数值，指定命令行上键入的参数数量。传递给 `main` 的第二个参数是字符指针数组（按惯例称为 `argv`，即参数向量）。此外，该数组中包含 `argc + 1` 个字符指针。数组中的第一个条目要么是指向正在执行的程序名称的指针，要么是如果系统中不可用程序名称，则是指向空字符串的指针。数组中的后续条目指向与启动程序执行的命令在同一行中指定的值。`argv` 数组中的最后一个指针 `argv[argc]` 被定义为 null。

要访问命令行参数，`main` 函数必须被适当地声明为接受两个参数。本书中所有程序使用的常规声明就足够了：

Click here to view code image

```
int main (int argc, char * argv[])
{
 ...
}
```

请记住，`argv` 的声明定义了一个包含“指向 char 类型的指针”元素的数组。作为命令行参数的实际用途，假设你开发了一个程序



该功能用于在字典中查找单词并打印其含义。你可以使用命令行参数，以便在执行程序的同时指定要查找含义的单词，如下面的命令所示：

```
lookup aerie
```

这样就无需程序提示用户输入单词，因为单词是在命令行上输入的。

如果执行了上述命令，系统会自动将指向字符串 "aerie" 的指针传递给 main 函数中的 argv[1]。请记住，argv[0] 包含指向程序名称的指针，在此例中为 "lookup"。

主程序可能如下所示：

点击此处查看代码图像

```
#include <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    struct entry dictionary[100] =
    ( { "aardvark", "a burrowing African mammal" } ,
      { "abyss", "a bottomless pit" } ,
      { "acumen", "mentally sharp; keen" } ,
      { "addle", "to become confused" } ,
      { "aerie", "a high nest" } ,
      { "affix", "to append; attach" } ,
      { "agar", "a jelly made from seaweed" } ,
      { "ahoy", "a nautical call of greeting" } ,
      { "aigrette", "an ornamental cluster of feathers" } ,
      { "ajar", "partially opened" } );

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

主程序会测试以确保在执行程序时，程序名称后输入了一个单词。如果没有输入，或者输入了多个单词，argc 的值不等于 2。在这种情况下，程序会向标准错误写入一条错误消息并终止，返回退出状态 1。

如果 argc 等于 2，则会调用 lookup 函数，在字典中查找 argv[1] 指向的单词。如果找到该单词，则显示其定义。

请记住，命令行参数始终以字符串形式存储。因此，使用命令行参数 2 和 16 执行程序 power 时，如下所示：

```
power 2 16
```

会将指向字符串 "2" 的指针存储在 argv[1] 中，并将指向字符串 "16" 的指针存储在 argv[2] 中。如果程序要将参数解释为数字（正如我们推测 power 程序的情况一样），则程序本身必须对其进行转换。程序库中提供了几个用于执行此类转换的例程：sscanf、atoi、atol、strtod 和 strtol。在第二部分中，你将学习如何使用名为 NSProcessInfo 的类，以字符串对象而非 C 字符串的形式访问命令行参数。

## 事物的工作原理

如果在本章结束前不先将一些事物关联起来，那我们就失职了。由于 Objective-C 语言底层是 C 语言，因此值得提及两者之间的一些联系。你可以忽略这些实现细节，或利用它们来更好地理解事物的工作原理，就像了解指针作为内存地址可以帮助你更好地理解指针一样。此处我们不会过于深入；我们只是陈述关于 Objective-C 与 C 关系的四个事实。

### 事实 1：实例变量存储在结构体中

当你定义一个新类及其实例变量时，这些实例变量实际上存储在一个结构体内部。这就是你可以操作对象的方式；它们实际上是成员为你的实例变量的结构体。因此，继承的实例变量加上你在类中添加的实例变量共同构成一个单一结构体。当你使用 alloc 分配新对象时，会预留足够的空间来容纳这样的结构体。

结构体中继承的成员之一（它来自根对象）是一个名为 isa 的受保护成员，用于标识对象所属的类。由于它是结构体的一部分（因此也是对象的一部分），它会随对象一起传递。这样一来，运行时系统可以通过查看其 isa 成员，始终识别对象的类（即使你将其赋值给通用 id 对象变量）。

你可以通过将对象结构体的成员设为 @public 来直接访问它们（参见第 10 章的讨论）。例如，如果你对 Fraction 类的 numerator 和 denominator 成员这样做，则可以编写如下表达式：

```
myFract->numerator
```

在你的程序中，以直接访问 Fraction 对象 myFract 的 numerator 成员。但我们强烈建议不要这样做。如第 10 章所述，这违背了数据封装的原则。

### 事实 2：对象变量实际上是指针

当你定义一个对象变量（例如 Fraction），如下所示：

```
Fraction *myFract;
```

你实际上是在定义一个名为 myFract 的指针变量。该变量被定义为指向类型为 Fraction 的对象，即你的类名。当你分配一个 Fraction 的新实例时，如下所示：

```
myFract = [Fraction alloc];
```

你正在内存中分配空间来存储新的 Fraction 对象（即结构体的空间），然后将返回的指向该结构体的指针存储在指针变量 myFract 中。当你将一个对象变量赋值给另一个对象变量时，如下所示：

```
myFract2 = myFract1;
```

你只是在复制指针。两个变量最终都指向内存中某处存储的同一结构体。因此，通过 myFract2 引用（即指向）的成员所做的任何更改，都会更改 myFract1 引用的同一实例变量（即结构体成员）。

### 事实 3：方法是函数，消息表达式是函数调用

方法实际上就是函数。当你调用一个方法时，你会调用与接收者类关联的函数。传递给该函数的参数是接收者（self）和方法的参数。因此，无论你讨论的是函数还是方法，关于向函数传递参数、返回值以及自动变量和静态变量的所有规则都是相同的。Objective-C 编译器使用类名和方法名的组合为每个函数创建一个唯一名称。

### 事实 4：id 类型是通用指针类型

由于对象是通过指针（即内存地址）引用的，因此你可以在 id 变量之间自由地对它们进行赋值。因此，返回 id 类型的方法实际上只是返回指向内存中某个对象的指针。然后你可以将该值赋给任何对象变量。由于对象无论走到哪里都会携带其 isa 成员，因此始终可以识别其类，即使你将其存储在类型为 id 的通用对象变量中。

### 练习

- 1. 编写一个函数，计算 10 个浮点值数组的平均值并返回结果。

- 2. 你的 Fraction 类中的 reduce 方法查找分子和分母的最大公约数以约分。修改该方法，使其改用 Program 13.5 中的 gcd 函数。你认为应该将函数定义放在哪里？将函数设为 static 有什么好处吗？你认为哪种方法更好：使用 gcd 函数，还是像之前那样将代码直接合并到方法中？为什么？

- 3. 一种称为埃拉托斯特尼筛法的算法可以生成素数。此过程的算法如下所示。编写一个程序来实现该算法。让程序找出 n = 150 以内的所有素数。与文本中用于计算素数的算法相比，你对该算法有什么看法？

步骤 1：定义一个整数数组 P。将所有元素 P[i] 设置为 0，其中 2 <= i <= n。





- 步骤 2：将 i 设置为 2。
- 步骤 3：如果 i > n，算法终止。
- 步骤 4：如果 Pi 为 0，则 i 是质数。
- 步骤 5：对于所有正整数 j，使得 i x j <= n，将 Pi x j 设置为 1。
- 步骤 6：向 i 加 1 并转到步骤 3。

- 4. 编写一个函数，将传递给它的数组中的所有 Fraction 相加，并将结果作为 Fraction 返回。

- 5. 为名为 Date 的 struct date 编写 typedef 定义，以便你可以在程序中进行诸如

Date todaysDate;

之类的声明。

- 6. 如文中所述，定义 Date 类而不是 date 结构体更符合面向对象编程的概念。定义这样一个类，包含适当的 setter 和 getter 方法。还要添加一个名为 dateUpdate 的方法，返回其参数之后的一天。
你认为将 Date 定义为类而不是结构体有什么优点吗？你认为有什么缺点吗？

- 7. 给定以下定义

```
char *message = "Programming in Objective-C is fun";
char message2[] = "You said it";
int x = 100;
```

确定以下各组中每个 NSLog 调用是否有效，并产生与该组中其他调用相同的输出。

```
/*** set 1 ***/
NSLog (@"Programming in Objective-C is fun");
NSLog (@"%s", "Programming in Objective-C is fun");
NSLog (@"%s", message);
```

```
/*** set 2 ***/
NSLog (@"You said it");
NSLog (@"%s", message2);
NSLog (@"%s", &message2[0]);
```

```
/*** set 3 ***/
NSLog (@"said it");
NSLog (@"%s", message2 + 4);
NSLog (@"%s", &message2[4]);
```

- 8. 编写一个程序，在终端中逐行打印其所有命令行参数。注意将包含空格字符的参数用引号括起来的效果。

- 9. 以下哪些语句会产生输出 This is a test？请解释。

```
NSLog (@"This is a test");
NSLog(@"This is a test");
NSLog(@"This is a test");
NSLog(@"%s", "This is a test");
NSLog(@"%s", @"This is a test");
NSLog(@"%s", "This is a test");
NSLog(@"%s", @"This is a test");
NSLog(@"%@", @"This is a test");
NSLog(@"%@", @"This is a test");
```

- 10. 将程序 13.14 中的 exchange 函数重写为块并进行测试。

# II: Foundation 框架

# 14. Foundation 框架简介

框架是一组逻辑上分组在一起的类、方法、函数和文档，以便使程序开发更加容易。在 OS X 上，有超过 100 个框架可用于开发应用程序，因此你可以轻松处理 Mac 的通讯录结构、刻录 CD、播放 DVD、使用 QuickTime 播放电影、播放歌曲等等。

为所有程序开发提供基础或基石的框架称为 Foundation 框架。本书第二部分的主题就是这个框架，它使你能够处理基本对象（如数字和字符串）以及对象集合（如数组、字典和集合）。其他功能还包括处理日期和时间、使用自动内存管理、处理底层文件系统、存储（或归档）对象，以及处理点和矩形等几何数据结构。

Application Kit 框架包含大量用于开发交互式图形应用程序的类和方法。这些功能使你能够轻松处理文本、菜单、工具栏、表格、文档、粘贴板和窗口。在 OS X 中，Cocoa 这个术语统称为 Foundation 框架、Application Kit 框架和第三个名为 Core Data 的框架。Cocoa Touch 这个术语统称为 Foundation、Core Data 和 UIKit 框架。第三部分“Cocoa、Cocoa Touch 和 iOS SDK”对该主题提供了更多细节。

### Foundation 框架文档

你应该充分利用存储在系统上的 Foundation 框架文档（如果你选择下载本地副本），这些文档也可在 Apple 网站上在线查阅。大部分文档以 HTML 文件形式存在，供浏览器查看，或以 Acrobat PDF 文件形式存在。此文档中包含了所有 Foundation 类以及所有已实现方法和函数的描述。我将 Foundation 文档的 URL 作为书签保存在浏览器中，以便轻松查找有关 Foundation 类的信息。

如果你使用 Xcode 开发程序，可以通过多种方式轻松访问文档。你可以从“帮助”菜单进入主文档窗口“文档和 API 参考”。该窗口使你能够轻松搜索和访问存储在本地计算机上或在线可用的文档。图 14.1 显示了在 Xcode 帮助窗口中搜索字符串“NSString”的结果。

![](img/5c938370611bc26a999128688b854a97_299_0.png)

图 14.1 使用 Xcode 查阅参考文档

如果你在 Xcode 中编辑文件，并希望立即访问特定头文件、方法或类的文档，只需将光标置于要搜索的类、方法或变量上，按住 Option 键并单击即可。这样会为你所选内容提供快速摘要。图 14.2 显示了当鼠标光标位于文本 NSString 上且你按住 Option 键单击鼠标时出现的窗格。

![](img/5c938370611bc26a999128688b854a97_300_0.png)

图 14.2 NSString 快速参考

你可以通过单击帮助窗格中的相应链接，直接访问 `NSString.h` 头文件或该类的类参考。这是一个非常出色且方便的工具，你应该习惯使用它！

你还可以打开“快速帮助”窗格，使其始终显示，并在你输入或选择程序中的项目时自动更新。只需选择“查看”、“实用工具”、“显示快速帮助检查器”即可打开如图 14.3 所示的窗口布局，默认情况下“快速帮助”菜单将出现在最右侧的窗格中。

![](img/5c938370611bc26a999128688b854a97_301_0.png)

图 14.3 视图窗格中显示的快速帮助

你可以在线访问 Mac OS X 参考库 http://developer.apple.com/library/mac/navigation/index.html 并导航到相应的参考资料。在此地址，你还可以找到涵盖特定编程问题的大量文档，例如内存管理、字符串和文件管理。

除非你订阅了 Xcode 的文档自动更新（查看 Xcode、偏好设置、下载内容、文档），否则在线文档可能比存储在磁盘上的文档更及时。

至此，我们对 Foundation 框架的简要介绍就结束了。现在是时候了解它的一些类，以及如何在应用程序中好好利用它们了。

# 15. 数字、字符串和集合

本章介绍了如何使用 Foundation 框架提供的一些基本对象。这些包括数字、字符串和集合，集合是指以数组、字典和集合形式处理对象组的能力。

Foundation 框架包含大量可供你使用的类、方法和函数。在 OS X 下大约有 125 个头文件可用。为方便起见，你可以直接使用以下导入语句：

```
#import <Foundation/Foundation.h>
```

由于 Foundation.h 文件导入了几乎所有其他 Foundation 头文件，你不必担心是否导入了正确的头文件。正如你在本书中的每个示例中所见，Xcode 会自动将此头文件插入你的程序。

使用此语句会显著增加编译时间。不过，你可以通过使用预编译头文件（编译器已预处理的文件）来避免这额外的时间。默认情况下，所有 Xcode 项目都受益于预编译头文件。此外，从 Xcode 5 开始，一项名为“模块”的新功能可以帮助加快编译时间，并帮助避免应用程序可能使用的不同库之间的名称冲突。

### 数字对象

迄今为止我们所处理的所有数值数据类型，例如整数、浮点数和长整数，都是 Objective-C 语言中的基本数据类型；也就是说，它们不是对象。例如，你不能向它们发送消息。不过，有时你需要将这些值作为对象来处理。例如，Foundation 对象 NSArray 使你能够设置一个可以存储值的数组。这些值必须是对象，因此你不能直接将任何基本数据类型存储在这些数组中。相反，要存储任何基本数值数据类型（包括 char 数据类型），可以使用 NSNumber 类从这些数据类型创建对象（参见程序 15.1）。

### 程序 15.1

```
// Working with Numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSNumber    *myNumber, *floatNumber, *intNumber;
        NSInteger   myInt;

        // integer value
        intNumber = [NSNumber numberWithInteger: 100];
        myInt = [intNumber integerValue];
        NSLog (@"%li", (long) myInt);
```





```
// long value
myNumber = [NSNumber numberWithLong: 0xabcdef];
NSLog(@"%lx", [myNumber longValue]);

// char value
myNumber = [NSNumber numberWithChar: 'X'];
NSLog(@"%c", [myNumber charValue]);

// float value
floatNumber = [NSNumber numberWithFloat: 100.00];
NSLog(@"%g", [floatNumber floatValue]);

// double
myNumber = [NSNumber numberWithDouble: 12345e+15];
NSLog(@"%lg", [myNumber doubleValue]);

// Wrong access here
NSLog(@"%li", (long) [myNumber integerValue]);

// Test two Numbers for equality
if ([intNumber isEqualToNumber: floatNumber] == YES)
    NSLog(@"Numbers are equal");
else
    NSLog(@"Numbers are not equal");

// Test if one Number is <, ==, or > second Number
if ([intNumber compare: myNumber] == NSOrderedAscending)
    NSLog(@"First number is less than second");
}
return 0;
}
```

## 程序 15.1 输出

单击此处查看代码图像

```
100
abcdef
X
100
1.2345e+19
-9223372036854775808
0
Numbers are equal
First number is less than second
```

NSNumber 类包含许多方法，允许你使用初始值创建 NSNumber 对象。例如，下面这行

单击此处查看代码图像

```
intNumber = [NSNumber numberWithInteger: 100];
```

创建一个值为 100 的整数对象。

从 NSNumber 对象中检索的值必须与存储在其中的值类型一致。因此，在程序中接下来的语句中

单击此处查看代码图像

```
myInt = [intNumber integerValue];
```

检索 intNumber 内部存储的整数值，并将其存储在 NSInteger 变量 myInt 中。请注意，NSInteger 不是对象，而是基本数据类型的 typedef。它在 64 位构建中被 typedef 为 long，在 32 位构建中被 typedef 为 int。NSUInteger 也有类似的 typedef，用于在程序中处理无符号整数。

在 NSLog 调用中，我们将 NSInteger myInt 强制转换为 long，并使用格式字符 %li 来确保即使程序针对 32 位架构编译，值也能被正确传递和显示。

对于每种基本数据类型，都有一个类方法可以分配 NSNumber 对象并将其设置为指定值。这些方法以 numberWith 开头，后跟类型，例如 numberWithLong:、numberWithFloat: 等等。此外，还可以使用实例方法将先前 alloc'ed 的 NSNumber 对象设置为指定值。这些方法都以 initWith 开头，例如 initWithLong: 和 initWithFloat:。

表 15.1 列出了用于为 NSNumber 对象设置值的类方法和实例方法，以及用于检索其值的相应实例方法。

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

## 表 15.1 NSNumber 创建和检索方法

## 注意

在 Xcode 4.2 之前的版本中，你使用的方法版本更为重要。类方法会创建一个 *自动释放* 的对象，而 *alloc*'ed 版本创建的对象，你需要在使用完毕后负责释放其内存（在 iOS 下）。自动引用计数（ARC）引入 Objective-C 意味着，不再有强烈的动机去使用一种方法形式而非另一种，因为内存管理现在是自动处理的。

回到程序 15.1，程序接下来使用类方法创建 *long*、*char*、*float* 和 *double* NSNumber 对象。注意在使用下面这行创建 *double* 对象后会发生什么

单击此处查看代码图像

```
myNumber = [NSNumber numberWithDouble: 12345e+15];
```

然后尝试（不正确地）使用下面这行检索并显示其值：

单击此处查看代码图像

```
NSLog(@"%li", (long) [myNumber integerValue]);
```

我们显示的输出为 -9223372036854775808，但你可能会得到不同的结果，因为该访问无效。此外，系统不会给出任何错误消息。通常，由你来确保如果将值存储在 NSNumber 对象中，则以一致的方式检索它。

在 if 语句中，消息表达式

单击此处查看代码图像

```
`[intNumber isEqualToNumber: floatNumber]`
```

使用 isEqualToNumber: 方法在数值上比较两个 NSNumber 对象。程序测试返回的 BOOL 值，以查看两个数字是否相等。

你可以使用 compare: 方法来测试一个数值是否在数值上小于、等于或大于另一个数值。消息表达式

单击此处查看代码图像

```
`[intNumber compare: myNumber]`
```

如果 intNumber 中存储的数值小于 myNumber 中包含的数值，则返回 NSOrderedAscending；如果两个数字相等，则返回 NSOrderedSame；如果第一个数字大于第二个数字，则返回 NSOrderedDescending。这些值定义在头文件 NSObject.h 中，当你导入 Foundation.h 时会包含该头文件。

请注意，你不能更改先前创建的 NSNumber 对象的值。例如，下面的做法行不通：

单击此处查看代码图像

```
NSNumber *myNumber = [[NSNumber alloc] initWithInt: 50];
...
[myNumber initWithInt: 1000];
```

最后这条语句在运行时会导致程序崩溃。所有数字对象都必须是新创建的，这意味着你必须在 NSNumber 类上调用表 15.1 第一列中列出的方法之一，或使用 alloc 方法的结果调用第二列中列出的方法之一，如前面示例的第一行所示。

为了确保你理解使用 numberWithInt: 与 numberWithInteger: 的区别，请遵循以下规则：

- 1. 如果使用 numberWithInt: 创建整数，则应使用 intValue 检索其值，并可以使用 %i 作为格式字符显示其值。
- 2. 如果使用 numberWithInteger: 创建整数，则应使用 integerValue 检索其值，如果要显示它或使用类似 stringWithFormat: 的方法将其用于格式化字符串，则应将其强制转换为 long。在这种情况下，应使用的格式字符为 %li。

类似的讨论适用于使用 numberWithUnsignedInt: 与 numberWithUnsignedInteger:。

Objective-C 语言的最近扩展允许你在程序中使用 @expression 表示法创建数字对象。请查看程序 15.2，了解如何使用此语法。

## 程序 15.2

单击此处查看代码图像

```
// Working with Literal Number Objects

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSNumber    *myNumber, *floatNumber, *intNumber;
        NSInteger   myInt;

        // integer
        intNumber = @100;
        myInt = [intNumber integerValue];
        NSLog (@"%li", (long) myInt);

        // long value
        myNumber = @0xabcdefL;
        NSLog (@"%lx", [myNumber longValue]);

        myNumber = @'X';
        NSLog (@"%c", [myNumber charValue]);

        // float value
        floatNumber = @100.0f;
        NSLog (@"%g", [floatNumber floatValue]);
    }

    return 0;
}
```

## 程序 15.2 输出

```
100
abcdef
X
100
```

程序 15.2 显示了从简单对象创建的数字对象，但你也可以编写如下表达式：

单击此处查看代码图像

```
NSNumber *center = @((start + end) / 2.0);
```

请注意，如果 @ 后面跟的是表达式或变量，则需要在 @ 后使用括号。在本章余下的程序中，你会再次遇到 NSNumber 对象。在进入下一节之前，你可能希望查看 NSDecimalNumber 类的文档。该类是 NSNumber 的子类，并提供用于执行


对象级别上的数字运算。

## 字符串对象

你在程序中之前已经遇到过字符串对象。每当你将一系列字符串放在一对双引号内时，如

```
@"Programming is fun"
```

你在 Objective-C 中创建了一个字符串对象。Foundation 框架支持一个名为 `NSString` 的类，用于处理字符串对象。与由 `char` 字符组成的 C 风格字符串不同，`NSString` 对象由 `unichar` 字符组成。根据 Unicode 标准，`unichar` 字符是多字节字符。这使你可以处理包含数百万个字符的字符集。幸运的是，你不必担心字符串中字符的内部表示，因为 `NSString` 类会自动为你处理这一点。¹ 通过使用该类的方法，你可以更轻松地开发可本地化（_本地化_）的应用程序——即能够在世界各地不同语言中运行的应用程序。

¹ 目前，`unichar` 字符占用 16 位，但 Unicode 标准支持比该尺寸更大的字符。因此，将来 `unichar` 字符可能会大于 16 位。结论是，永远不要对 Unicode 字符的大小做任何假设。

如你所知，在 Objective-C 中，通过在双引号括起来的字符串前加上 `@` 字符来创建常量字符串对象。因此，表达式

```
@"Programming is fun"
```

创建一个常量字符串对象。具体来说，它是属于类 `NSConstantString` 的常量字符串。`NSConstantString` 是字符串对象类 `NSString` 的子类。

## 关于 NSLog 函数的更多内容

接下来的程序 15.3 展示了如何定义一个 `NSString` 对象并为其赋初值。它还展示了如何使用格式字符 `%@` 来显示 `NSString` 对象。

### 程序 15.3

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *str = @"Programming is fun";

        NSLog (@"%@", str);
    }
    return 0;
}
```

### 程序 15.3 输出

在行中

```
NSString *str = @"Programming is fun";
```

常量字符串对象 Programming is fun 被赋给了 NSString 变量 str。然后使用 NSLog 显示其值。

NSLog 格式字符 %@ 不仅可用于显示 `NSString` 对象，也可用于显示其他对象。例如，给定以下内容

```
NSNumber *intNumber = @100;
```

NSLog 调用

```
NSLog (@"%@", intNumber);
```

产生以下输出：

```
100
```

### description 方法

你也可以使用 %@ 格式字符来显示数组、字典和集合的全部内容。事实上，只要你重写类继承的 description 方法，也可以用它们来显示你自己类的对象。如果不重写该方法，NSLog 只会显示对象所属类的名称以及对象在内存中的地址。这是从 NSObject 类继承的 description 方法的默认实现。

以下是一个示例 description 方法，你可以将其添加到 Fraction 类的实现部分，以格式化 Fraction 对象。这使用了 NSString 的 stringWithFormat: 方法，该方法类似于 NSLog，但与该函数不同，此方法的目的是将格式化后的字符串作为结果返回，而不是将其写入控制台：

```
– (NSString *) description
{
    return [NSString stringWithFormat: @"%i/%i", numerator, denominator];
}
```

### 注意

stringWithFormat: 等方法允许提供可变数量的参数（在此例中，为格式字符串和要格式化的数据）。这些参数以逗号分隔的值列表形式提供给该方法。

在 Fraction 类中定义此方法，并适当设置两个 Fraction 对象 f1 和 f2 后，你可以在程序中编写如下语句：

```
sum = [f1 add: f2];
NSLog (@"The sum of %@ and %@ is %@", f1, f2, sum);
```

这将产生如下所示的单行输出：

```
The sum of 1/2 and 1/4 is 3/4
```

为你的类添加自己的 description 方法是一个很好的调试工具；它允许你以有意义的方式显示你的对象。

## 可变对象与不可变对象

当你通过编写如下表达式来创建字符串对象时

```
@"Programming is fun"
```

你会创建一个内容不可更改的对象。这被称为不可变对象。NSString 类处理不可变字符串。你通常希望处理字符可更改的字符串。例如，你可能希望从字符串中删除一些字符，或在字符串上执行查找和替换操作。你通过 NSMutableString 类来处理这类字符串。

程序 15.4 展示了在程序中处理不可变字符串的基本方法。

### 程序 15.4

```
// Basic String Operations

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
@autoreleasepool {
NSString *str1 = @"This is string A";
NSString *str2 = @"This is string B";
NSString *res;
NSComparisonResult compareResult;

// Count the number of characters

NSLog (@"Length of str1: %lu", [str1 length]);

// Copy one string to another

res = [NSString stringWithString: str1];
NSLog (@"Copy: %@", res);

// Copy one string to the end of another

str2 = [str1 stringByAppendingString: str2];
NSLog (@"Concatenation: %@", str2);
// Test if two strings are equal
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
else // must be NSOrderedDescending
NSLog (@"str1 > str2");
// Convert a string to uppercase
res = [str1 uppercaseString];
NSLog (@"Uppercase conversion: %s", [res UTF8String]);
// Convert a string to lowercase
res = [str1 lowercaseString];
NSLog (@"Lowercase conversion: %@", res);
NSLog (@"Original string: %@", str1);
}
return 0;
}
```

### 程序 15.4 输出

```
Length of str1: 16
Copy: This is string A
Concatenation: This is string AThis is string B
str1 == res
str1 < str2
Uppercase conversion: THIS IS STRING A
Lowercase conversion: this is string a
Original string: This is string A
```

程序 15.4 首先声明了三个不可变的 `NSString` 对象：str1、str2 和 res。前两个被初始化为常量字符串对象。声明

```
NSComparisonResult compareResult;
```

声明 compareResult 用于保存程序稍后将执行的字符串比较的结果。

你可以使用 length 方法来计算字符串中的字符数。它返回类型为 NSUInteger 的无符号整数值。输出验证了字符串

```
@"This is string A"
```

包含 16 个字符。语句

```
res = [NSString stringWithString: str1];
```

展示了如何使用另一个字符串的内容创建一个新字符串。生成的 `NSString` 对象被赋给 res，然后显示以验证结果。这里会对字符串内容进行实际副本，而不仅仅是内存中同一字符串的另一个引用。这意味着 str1 和 res 引用两个不同的字符串对象，这与执行简单赋值不同，如：

```
res = str1;
```

如前所述，此语句只是在内存中创建对同一对象的另一个引用。stringByAppendingString: 方法可以连接两个字符串。因此，表达式

```
[str1 stringByAppendingString: str2]
```

创建一个由 str1 字符后跟 str2 字符组成的新字符串对象，并返回结果。原始字符串对象 str1 和 str2 不受此操作影响。（它们不可能受影响，因为它们都是不可变字符串对象。）

程序接下来使用 isEqualToString: 方法来测试两个字符串是否相等——即它们是否包含相同的字符。如果你需要确定两个字符串的顺序（例如，如果你想对它们进行排序），可以改用 compare: 方法。与你之前用于比较两个 NSNumber 对象的 compare: 方法类似，如果第一个字符串在词汇上小于第二个字符串，比较结果为 NSOrderedAscending；如果两个字符串相等，则为 NSOrderedSame；如果第一个字符串在词汇上大于第二个字符串，则为 NSOrderedDescending。如果你不想执行区分大小写的比较，请改用 caseInsensitiveCompare: 方法而不是 compare: 来比较两个字符串。在这种情况下，两个字符串对象 @"Gregory" 和 @"gregory" 在使用 caseInsensitiveCompare 时被视为相等。

uppercaseString 和 lowercaseString 是程序 15.4 中使用的最后两个 `NSString` 方法，分别用于将字符串转换为大写和小写。同样，转换不影响原始字符串，正如输出的最后一行所验证的那样。

请确保你理解 str1 和 str2 被声明为不可变字符串对象，这意味着它们引用的字符串对象中的字符不能更改。但是，引用 str1 和 str2 本身可以更改。也就是说，这两个变量可以被重新赋值以引用不同的不可变字符串对象。这是一个非常重要的点。让我们借助一些图表再次看一下这一点。图 15.1 显示了变量 res 和 str1 在声明和初始化后的状态。变量 res 未设置任何初始值，因此其内容看起来为空。相比之下，str1 被设置为指向存储在内存某处的常量字符串对象 @"This is string A"。




![](img/5c938370611bc26a999128688b854a97_313_0.png)

### 图 15.1 不可变字符串对象的声明和初始化

当我们在程序 15.3 中向 str1 发送 uppercaseString 消息时，我们会得到一个从字符 str1 创建的新字符串，其中该字符串对象的任何小写字符都被替换为大写字符，如图 15.2 所示。

![](img/5c938370611bc26a999128688b854a97_313_1.png)

### 图 15.2 向字符串对象发送 uppercaseString 消息

请注意，str1 仍然指向原始字符串对象，并且已创建一个新的字符串对象。向 str1 发送 lowercaseString 消息的工作方式相同：将创建一个新字符串，该字符串由 str1 中的所有大写字符转换为小写字符组成。对该新创建字符串对象的引用随后存储在变量 res 中。如图 15.3 所示。请注意，之前步骤中创建的大写字符串的引用不再存在。您不必担心这一点；系统的内存管理会为您清理它。

![](img/5c938370611bc26a999128688b854a97_313_2.png)

### 图 15.3 向字符串对象发送 lowercaseString 消息

程序 15.5 说明了处理字符串的其他方法。这些方法使您能够从字符串中提取子字符串，并在一个字符串中搜索另一个字符串的出现。

有些方法要求您通过指定范围来标识子字符串。范围由起始索引号加上字符计数组成。索引号从零开始，因此您可以通过数字对 { 0, 3 } 指定字符串中的前三个字符。NSString 类（以及其他 Foundation 类）的某些方法使用特殊数据类型 `NSRange` 来创建范围规范。它实际上是一个结构体的 `typedef` 定义，该结构体有两个成员，`location` 和 `length`，每个都定义为类型 `NSUInteger`。程序 15.5 使用此数据类型。

**注意**

您可以在第 13 章“底层 C 语言特性”中阅读有关结构体的内容。但是，您可能可以从本章后续的讨论中获得足够的信息来使用它们。

## 程序 15.5

[单击此处查看代码图像](link)

```objective-c
// Basic String Operations - Continued

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
    NSString *str1 = @"This is string A";
    NSString *res;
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

    subRange = [str1 rangeOfString: @"string A"];
    NSLog (@"String is at index %lu, length is %lu",
    subRange.location, subRange.length);

    subRange = [str1 rangeOfString: @"string B"];

    if (subRange.location == NSNotFound)
        NSLog (@"String not found");
    else
        NSLog(@"String is at index %lu, length is %lu",
            subRange.location, subRange.length);
    }
return 0;
}
```

### 程序 15.5 输出

[单击此处查看代码图像](link)

```
First 3 chars of str1: Thi
Chars from index 5 of str1: is string A
Chars from index 8 through 13: string
Chars from index 8 through 13: string
String is at index 8, length is 8
String not found
```

`substringToIndex:` 方法从字符串的开头字符创建一个子字符串，直到但不包括指定的索引号。因为索引从零开始，参数 3 从字符串中提取字符 0、1 和 2，并返回生成的字符串对象。对于任何将索引号作为参数之一的字符串方法，如果在字符串中提供无效的索引号，您会收到“范围或索引越界”错误消息。

`substringFromIndex:` 方法返回一个子字符串，从接收者的指定索引处的字符开始，一直到字符串的末尾。

表达式

```objective-c
res = [[str1 substringFromIndex: 8] substringToIndex: 6];
```

展示了如何将这两种方法组合起来，从字符串内部提取一段字符子字符串。首先使用 `substringFromIndex:` 方法从索引号 8 提取字符到字符串末尾；然后将 `substringToIndex:` 应用于结果以获取前六个字符。净结果是一个表示原始字符串中字符范围 {8, 6} 的子字符串。

`substringWithRange:` 方法在一步中完成我们刚才在两步中所做的事情：它接受一个范围并返回指定范围中的字符。特殊函数

```
NSMakeRange (8, 6)
```

从其参数创建一个范围并返回结果。这作为参数传递给 `substringWithRange:` 方法。

要在一个字符串中定位另一个字符串，可以使用 `rangeOfString:` 方法。如果指定的字符串在接收者中被找到，则返回的范围精确指定了它在字符串中的位置。但是，如果未找到字符串，则返回的范围将其 `location` 成员设置为 `NSNotFound`。

因此，语句

```objective-c
subRange = [str1 rangeOfString: @"string A"];
```

将该方法返回的 NSRange 结构体赋值给 NSRange 变量 subRange。请务必记住，subRange 不是对象变量，而是结构体变量。（程序中 subRange 的声明也不包含星号；这通常是一个很好的线索，表明您不是在处理对象。一个显著的例外是 id 类型。）您可以使用结构体成员运算符点号（.）来检索其成员。因此，表达式 subRange.location 给出结构体 location 成员的值，subRange.length 给出 length 成员。这些值被传递给 NSLog 函数以供显示。

## 可变字符串

您可以使用 NSMutableString 类来创建其字符可以更改的字符串对象。由于此类是 NSString 的子类，您可以使用所有 NSString 的方法。

当我们谈论可变与不可变字符串对象时，我们指的是更改字符串内部的实际字符。可变或不可变字符串对象在程序执行期间始终可以设置为完全不同的字符串对象。这一点在程序 15.4 的讨论中已强调。因此，例如，考虑以下情况：

```objective-c
str1 = @"This is a string";
...
str1 = [str1 substringFromIndex: 5];
```

在这种情况下，str1 首先被设置为一个常量字符串对象。程序稍后，它被设置为一个子字符串。在这种情况下，str1 可以声明为可变或不可变字符串对象。请确保您理解这一点。

程序 15.6 显示了在程序中使用可变字符串的一些方法。

## 程序 15.6

[单击此处查看代码图像](link)

```objective-c
// Basic String Operations - Mutable Strings

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
 @autoreleasepool {
 NSString *str1 = @"This is string A";
 NSString *search, *replace;
 NSMutableString *mstr;
 NSRange substring;

 // Create mutable string from nonmutable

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
substring = [mstr rangeOfString: @"string B and "];
if (substring.location != NSNotFound) {
    [mstr deleteCharactersInRange: substring];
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
substring = [mstr rangeOfString: search];
if (substring.location != NSNotFound) {
    [mstr replaceCharactersInRange: substring
                     withString: replace];
    NSLog (@"%@", mstr);
}

// Search and replace all occurrences
search = @"a";
replace = @"X";
substring = [mstr rangeOfString: search];
while (substring.location != NSNotFound) {
```




```
[mstr replaceCharactersInRange: substr
withString: replace];
substr = [mstr rangeOfString: search];
}
NSLog (@"%@", mstr);
}
return 0;
}
```

## 程序 15.6 输出

点击此处查看代码图像

```
This is string A
This is mutable string A
This is mutable string A and string B
This is mutable string A and string B and string C
This is mutable string B and string C
This is mutable string C
This is string A
This is a mutable string
An example of a mutable string
An example of a mutable string
```

### 声明

```
NSMutableString *mstr;
```

声明 mstr 为一个保存字符串对象的变量，该对象的内容在程序执行期间可能会改变。下面这一行

点击此处查看代码图像

```
mstr = [NSMutableString stringWithString: str1];
```

将 mstr 设置为字符串对象，其内容是 str1 中字符的副本，即 "This is string A"。当将 stringWithString: 方法发送给 NSMutableString 类时，会返回一个可变字符串对象。当将其发送给 NSString 类时（如程序 15.5 中所示），你会得到一个不可变字符串对象。

insertString:atIndex: 方法将指定的字符串插入到接收者中，起始位置为指定的索引号。在此示例中，你将字符串 @" mutable" 插入到字符串中，起始位置为索引号 7，即第八个字符之前。与不可变字符串对象方法不同，这里不返回任何值，因为接收者被修改了；你可以这样做是因为它是一个可变字符串对象。

第二次 insertString:atIndex: 调用使用 length 方法将一个字符串插入到另一个字符串的末尾。appendString: 方法使这项任务更加简单。通过使用 deleteCharactersInRange: 方法，你可以从字符串中删除指定数量的字符。范围 {16, 13} 应用于字符串时

点击此处查看代码图像

This is mutable string A and string B and string C

删除从索引号 16 开始的 13 个字符 "string A and "（即字符串中的第 17 个字符），如图 15.4 所示。

![](img/5c938370611bc26a999128688b854a97_319_0.png)

## 图 15.4 字符串索引

rangeOfString: 方法在程序 15.5 的后续行中使用，以展示如何先定位字符串然后再删除它。在首先验证字符串 @"string B and" 确实存在于 mstr 中之后，使用 deleteCharactersInRange: 方法删除字符，并将 rangeOfString: 方法返回的范围作为其参数。

你可以使用 setString: 方法直接设置可变字符串对象的内容。在使用此方法将 mstr 设置为字符串 @"This is string A" 之后，replaceCharactersInRange:withString: 方法用另一个字符串替换字符串中的一些字符。字符串的大小不必相同；你可以用大小相等或不相等的另一个字符串替换一个字符串。因此，在语句中

点击此处查看代码图像

```
[mstr replaceCharactersInRange: NSMakeRange(8, 8)
withString: @"a mutable string"];
```

8 个字符 "string A" 被 16 个字符 "a mutable string" 替换。

程序示例中的其余行向你展示了如何执行查找和替换操作。在第一种情况下，你在字符串 mstr 中定位字符串 @"This is"，该字符串已被设置为 @"This is a mutable string"。该字符串在搜索字符串中被找到，并被字符串 @"An example of" 替换。净结果是 mstr 被更改为字符串 @"An example of a mutable string"。

程序接下来设置一个循环，以说明如何实现查找并替换所有操作。搜索字符串设置为 @"a"，替换字符串设置为 @"x"。

请注意，如果替换字符串也包含搜索字符串（例如，考虑将字符串 "a" 替换为字符串 "ax"），你将陷入无限循环。

其次，如果替换字符串为空（即不包含任何字符），你实际上会删除所有搜索字符串的出现。空常量字符串对象由一对相邻的引号指定，中间没有空格：

```
replace = @"";
```

当然，如果你只想删除一个字符串的出现，可以改用 deleteCharactersInRange: 方法，正如你已经看到的那样。

最后，NSMutableString 类还包含一个名为 replaceOccurrencesOfString:withString:options:range: 的方法，你可以使用它对字符串执行查找并替换所有操作。事实上，你可以用这条单语句替换程序 15.5 中的 while 循环：

点击此处查看代码图像

```
[mstr replaceOccurrencesOfString: search
withString: replace
options: nil
range: NSMakeRange(0, [mstr length])); 
```

这能达到相同的结果，并避免无限循环的潜在风险，因为该方法防止此类情况发生。

`NSString` 类包含 100 多个可用于处理字符串对象的方法。表 15.2 总结了一些更常用的方法，表 15.3 列出了 `NSMutableString` 类提供的一些其他方法。本书余下部分将向你介绍一些其他 `NSString` 方法（例如处理路径名和将文件内容读入字符串）。你应该查看 `NSString` 类的文档，以便更好地了解可用的各种方法。

| 方法 | 描述 |
| :--- | :--- |
| `+(instancetype) stringWithContentsOfFile: path encoding: enc error: err` | 创建一个新字符串，并使用字符编码 `enc` 将其设置为由 `path` 指定的文件的 `path` 内容，如果 `err` 非空则在其中返回错误 |
| `+(instancetype) stringWithContentsOfURL: url encoding: enc error: err` | 创建一个新字符串，并使用字符编码 `enc` 将其设置为 `url` 的内容，如果 `err` 非空则在其中返回错误 |
| `+(instancetype) string` | 创建一个新的空字符串 |
| `+(instancetype) stringWithString: nsstring` | 创建一个新字符串，并将其设置为 `nsstring` |
| `+(NSString *) stringWithFormat: format, arg1, arg2, arg3 ...` | 根据指定的 `format` 和参数 `arg1, arg2, arg3 ...` 创建一个新字符串 |
| `-(instancetype) initWithString: nsstring` | 将新分配的字符串设置为 `nsstring` |
| `-(instancetype) initWithContentsOfFile: path encoding: enc error: err` | 将字符串设置为由 `path` 指定的文件的内容 |
| `-(instancetype) initWithContentsOfURL: url encoding: enc error: err` | 将字符串设置为 `url` (`NSURL *`) `url` 的内容，使用字符编码 `enc`，如果 `err` 非空则在其中返回错误 |
| `-(NSUInteger) length` | 返回字符串中的字符数 |
| `-(unichar) characterAtIndex: i` | 返回索引 `i` 处的 Unicode 字符 |
| `-(NSString *) substringFromIndex: i` | 返回从字符 `i` 到末尾的子字符串 |

| 方法 | 描述 |
| :--- | :--- |
| +(id) stringWithCapacity: size | 创建一个最初包含 size 个字符的字符串。 |
| -(id) initWithCapacity: size | 用 size 个字符的初始容量初始化字符串。 |
| -(void) setString: nsstring | 将字符串设置为 nsstring。 |
| -(void) appendString: nsstring | 将 nsstring 追加到接收者的末尾。 |
| -(void) deleteCharactersInRange: range | 删除指定范围内的字符。 |
| -(void) insertString: nsstring atIndex: i | 从索引 i 开始将 nsstring 插入到接收者中。 |
| -(void) replaceCharactersInRange: range withString: nsstring | 用 nsstring 替换指定范围内的字符。 |
| -(void) replaceOccurrencesOfString: nsstring withString: nsstring2 options: opts range: range | 在指定范围内并根据选项 opts 将 nsstring 的所有出现替换为 nsstring2。选项可以包括 NSBackwardsSearch（搜索从范围末尾开始）、NSAnchoredSearch（nsstring 仅从范围开头匹配）、NSLiteralSearch（执行逐字符比较）和 NSCaseInsensitiveSearch 的按位或组合。 |
| -(const char *) UTF8String | 返回转换为 C 风格字符串的字符串。 |
| (double) doubleValue | 返回字符串的双精度浮点表示。 |
| (float) floatValue | 返回字符串的浮点表示。 |
| -(int) intValue | 返回字符串的整数表示。 |

在表 15.2 和 15.3 中，url 是一个 NSURL 对象，path 是一个指定文件路径的 NSString 对象，nsstring 是一个 NSString 对象，i 是一个表示字符串中有效字符编号的 NSUInteger 值，enc 是一个指定字符串编码的 NSStringEncoding 常量，err 是一个描述发生错误（如果有）的 NSError 对象，size 和 opts 是 NSUInteger，range 是一个表示字符串中有效字符范围的 NSRange 结构。

表 15.3 中的方法要么创建要么修改 NSMutableString 对象。NSString 对象在本文余下部分被广泛使用。如果你需要将字符串解析为标记，可以查看 Foundation 的 NSString 类。

## 数组对象

Foundation 数组是对象的有序集合。数组中的元素大多数情况下属于同一种类型，但这不是必需的。正如存在可变字符串和不可变字符串一样，也存在可变数组和不可变数组。不可变数组由 NSArray 类处理，而可变数组由 NSMutableArray 类处理。后者是前者的子类，这意味着它继承其方法。





程序 15.7 设置一个数组来存储一年中的月份名称，然后将其打印。

## Program 15.7

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    int i;
    @autoreleasepool {
        // Create an array to contain the month names

        NSArray *monthNames = [NSArray arrayWithObjects:
                               @"January", @"February", @"March", @"April",
                               @"May", @"June", @"July", @"August", @"September",
                               @"October", @"November", @"December", nil];

        // Now list all the elements in the array

        NSLog (@"Month Name");
        NSLog (@"==== ====");

        for (i = 0; i < 12; ++i)
            NSLog (@" %2i %@", i + 1, [monthNames objectAtIndex: i]);
    }
    return 0;
}
```

### Program 15.7 Output

| 月份 | 名称 |
|------|------|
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

你可以使用类方法 arrayWithObjects: 来创建一个以对象列表为元素的数组。在这种情况下，对象按顺序列出，并用逗号分隔。这是可接受可变数量参数的方法所使用的特殊语法。要标记列表的末尾，必须将 nil 指定为列表中的最后一个值；它实际上并未存储在数组内。

在程序 15.7 中，monthNames 被设置为 arrayWithObjects: 参数所指定的 12 个字符串值。

数组中的元素通过其索引号进行标识。类似于 `NSString` 对象，索引从零开始。因此，包含 12 个元素的数组具有有效的索引号 0–11。要使用索引号检索数组中的元素，你使用 `objectAtIndex:` 方法。

该程序只是执行一个 `for` 循环，使用 `objectAtIndex:` 方法从数组中提取每个元素。每个检索到的元素都使用 `NSLog` 显示。

Objective-C 使你能够使用以下语法轻松设置对象的 `NSArray`：

```
@[elem1, elem2, ... elemn]
```

在这种情况下，你不在元素列表的末尾放置 `nil`。

Objective-C 允许你使用以下语法引用数组元素：

```
array[index]
```

这等同于编写以下表达式：

```
[array objectAtIndex: index]
```

你也可以使用以下语法在数组中存储对象的引用：

```
array[index] = object
```

这与编写以下内容相同：

![](img/5c938370611bc26a999128688b854a97_324_0.png)

```
[array setObject: object forIndex: index]
```

程序 15.8 是程序 15.7 的重写，说明了定义数组和引用元素的替代语法。

## Program 15.8

单击此处查看代码图像

![](img/5c938370611bc26a999128688b854a97_324_1.png)

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    int  i;

    @autoreleasepool {
        // Create an array to contain the month names

        NSArray *monthNames = @[@"January", @"February", @"March", @"April",
                                @"May", @"June", @"July", @"August", @"September",
                                @"October", @"November", @"December"];

        // Now list all the elements in the array

        NSLog (@"Month  Name");
        NSLog (@"=====  =====");

        for (i = 0;  i < 12;  ++i)
            NSLog (@" %2i    %@",
                   i + 1, monthNames[i]);
    }

    return 0;
}
```

## Program 15.9

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableArray *numbers = [NSMutableArray array];
        int i;

        // Create an array with the numbers 0-9
        for (i = 0; i < 10; ++i )
            numbers[i] = @(i);

        // Sequence through the array and display the values
        for (i = 0; i < 10; ++i )
            NSLog (@"%@", numbers[i]);

        // Look how NSLog can display it with a single %@ format
        NSLog (@"===== Using a single NSLog");
        NSLog (@"%@", numbers);
    }
    return 0;
}
```

### Program 15.9 Output

单击此处查看代码图像

```
2013-11-12 15:25:42.701 prog15.7[6379:903] 0
2013-11-12 15:25:42.704 prog15.7[6379:903] 1
2013-11-12 15:25:42.704 prog15.7[6379:903] 2
2013-11-12 15:25:42.704 prog15.7[6379:903] 3
2013-11-12 15:25:42.705 prog15.7[6379:903] 4
2013-11-12 15:25:42.705 prog15.7[6379:903] 5
2013-11-12 15:25:42.705 prog15.7[6379:903] 6
2013-11-12 15:25:42.706 prog15.7[6379:903] 7
2013-11-12 15:25:42.706 prog15.7[6379:903] 8
2013-11-12 15:25:42.706 prog15.7[6379:903] 9
2013-11-12 15:25:42.707 prog15.7[6379:903] ===== Using a single NSLog
2013-11-12 15:25:42.707 prog15.7[6379:903] (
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

（此处我们保留了所有 NSLog 输出，仅为了区分第一组和第二组输出在外观上的差异。）

NSMutableArray 方法 array 只是为你创建一个空的可变数组对象。数组中的元素数量未指定，数组可以增长到你喜欢的任何大小。

请记住，你不能将整数等基本数据类型存储到数组这样的集合中。因此，我们将 i 的每个值（范围从 0 到 9）都转换为一个 NSNumber 对象。

如果你想在数组末尾添加一个对象，可以使用 addObject: 方法。因此，在程序 15.9 中，我们本可以编写

```
[numbers addObject: @(i)];
```

以依次将创建的每个 NSNumber 对象添加到数组 numbers 的末尾。

然后程序进入一个 for 循环，以显示数组中存储的每个数字对象。

最后，在程序 15.9 中，你将看到如何在 NSLog 的格式字符串中使用单个 %@ 来一次性显示整个 numbers 数组。

### 注

NSLog 如何知道如何显示数组中存储的对象？对于数组中的每个元素，NSLog 使用该元素所属类的 description 方法。如果它是从 NSObject 继承的默认方法，如前所述，你只能得到对象的类和地址。然而，在这种情况下，你会得到一个有意义的显示，这表明 NSNumber 类中已实现自定义的 description 方法。

用于处理数组的 Foundation 类提供了许多便利。然而，在使用复杂算法操作大型数字数组的情况下，学习如何使用底层 C 语言提供的较低级别数组构造来执行此类任务，在内存使用和执行速度方面可能更高效。有关更多信息，请参阅第 13 章中标题为“数组”的部分。

## 制作通讯录

让我们来看一个示例，该示例通过创建通讯录开始结合你迄今所学的许多内容。2 你的通讯录将包含地址卡。为了简单起见，你的地址卡将仅包含一个人的姓名和电子邮件地址。将此概念扩展到其他信息（例如地址和电话号码）是简单的，但我们将此作为本章末尾的练习留给你。

2 OS X 和 iOS 提供了一个完整的通讯录框架，用于处理通讯录，提供了极其强大的功能。

我们创建的两个类，AddressBook 和 AddressCard 类，以及两者之间的关系在图 15.5 中有所描绘。

![](img/5c938370611bc26a999128688b854a97_327_0.png)

图 15.5 包含 AddressCards 的 AddressBook

## 创建地址卡

我们首先定义 AddressCard 类。你希望能够创建新地址卡、设置其姓名和电子邮件字段、检索这些字段并打印卡片。在图形环境中，你可以使用一些方便的方法在计算机屏幕或 iOS 设备窗口上绘制卡片。但在这里，你将使用简单的控制台界面来显示地址卡。

程序 15.8 显示了新 AddressCard 类的接口文件。我们暂时不会合成访问器方法；亲自编写它们可以提供宝贵的教训。

### Program 15.10 Interface File AddressCard.h

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

@interface AddressCard: NSObject

- (void) setName: (NSString *) theName;
- (void) setEmail: (NSString *) theEmail;
- (NSString *) name;
- (NSString *) email;

- (void) print;

@end
```

这很简单，程序 15.10 中的实现文件也是如此。

### Program 15.10 Implementation File AddressCard.m

单击此处查看代码图像





```objc
#import "AddressCard.h"

@implementation AddressCard
{
    NSString *name;
    NSString *email;
}

- (void) setName: (NSString *) theName
{
    name = [NSString stringWithString: theName];
}

- (void) setEmail: (NSString *) theEmail
{
    email = [NSString stringWithString: theEmail];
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
    NSLog (@"========================================");
    NSLog (@"|                                      |");
    NSLog (@"| %-31s |", [name UTF8String]);
    NSLog (@"| %-31s |", [email UTF8String]);
    NSLog (@"|                                      |");
    NSLog (@"|                                      |");
    NSLog (@"|                                      |");
    NSLog (@"|                                      |");
    NSLog (@"|                                      |");
    NSLog (@"|     O                      O         |");
    NSLog (@"========================================");
}
@end
```

你可以让 `setName:` 和 `setEmail:` 方法直接将对象存储在各自的实例变量中，方法定义如下：

点击此处查看代码图片

```objc
- (void) setName: (NSString *) theName
{
    name = theName;
}

- (void) setEmail: (NSString *) theEmail
{
    email = theEmail;
}
```

但是 `AddressCard` 对象不会拥有其成员对象。（它只包含传递给方法的参数的引用。）我们在第 8 章“继承”中讨论了对象获取其成员对象所有权的动机，即 `Rectangle` 类拥有其原点对象。

`print` 方法试图以类似索引卡片的格式向用户展示一个漂亮的地址卡片显示。（有人还记得那些吗？）传递给 `NSLog` 的 `%31s` 字符表示在 31 个字符的字段宽度内显示左对齐的 UTF8 C 字符串。这确保了地址卡片的右边缘在输出中对齐。在本示例中，它纯粹出于美观原因而使用。

拥有 `AddressCard` 类后，你可以编写一个测试程序来创建地址卡片、设置其值并显示它（参见程序 15.10）。

## 程序 15.10 测试程序

![](img/5c938370611bc26a999128688b854a97_329_0.png)

```objc
#import "AddressCard.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString    *aName = @"Julia Kochan";
        NSString    *aEmail = @"jewls337@axlc.com";
        AddressCard *card1 = [[AddressCard alloc] init];

        [card1 setName: aName];
        [card1 setEmail: aEmail];
        [card1 print];
    }

    return 0;
}
```

## 程序 15.10 输出

![](img/5c938370611bc26a999128688b854a97_329_1.png)

```
---------------------------------------
| Julia Kochan                        |
| jewls337@axlc.com                   |
|                                     |
| O                                   O |
---------------------------------------
```

以下是可以节省一些工作的新 `setName:` 和 `setEmail:` 方法：

![](img/5c938370611bc26a999128688b854a97_329_2.png)

```objc
- (void) setName: (NSString *) theName
{
    if (name != theName)
        name = [NSString stringWithString: theName];
}
```

```objc
- (void) setEmail: (NSString *) theEmail
{
    if (email != theEmail)
        email = [NSString stringWithString: theEmail];
}
```

此处的 `if` 测试是为了防止有人将设置器中已经存储在实例变量中的同一个对象再次传入。如果传入的对象与存储的对象相同，则根本不需要做任何工作。

## 合成的 AddressCard 方法

现在我们已经讨论了编写访问器方法 `setName:` 和 `setEmail:` 的正确方法，并且你理解了重要原则，我们可以回过头来让系统为你生成访问器方法。请考虑 `AddressCard` 接口文件的第二个版本：

点击此处查看代码图片

```objc
#import <Foundation/Foundation.h>

@interface AddressCard: NSObject

@property (copy, nonatomic) NSString *name, *email;
-(void) print;
@end
```

这一行

点击此处查看代码图片

```objc
@property (copy, nonatomic) NSString *name, *email;
```

列出了属性的 `copy` 和 `nonatomic` 特性。`copy` 特性表示在设置器方法中对实例变量进行副本操作，就像你在编写的版本中所做的那样。默认操作是不进行副本，而是执行简单的赋值（即默认特性 `assign`），在这种情况下这是一种错误的方法，正如我们最近讨论的那样。

`nonatomic` 特性表示你不需要担心多个线程同时尝试访问实例变量时可能出现的竞争条件。第 18 章“复制对象”更详细地讨论了此主题。

程序 15.11 是新的 `AddressCard` 实现文件，指定合成访问器方法。（请注意，我们在此处删除了实例变量的显式声明，因为我们现在为它们列出了属性。）

## 程序 15.11 带有合成方法的实现文件 AddressCard.m

点击此处查看代码图片

```objc
#import "AddressCard.h"

@implementation AddressCard

@synthesize name, email;

- (void) print
{
    NSLog (@"---------------------------------------");
    NSLog (@"| %@", @"");
    NSLog (@"| %-31s |", [name UTF8String]);
    NSLog (@"| %-31s |", [email UTF8String]);
    NSLog (@"| %@", @"");
    NSLog (@"| %@", @"");
    NSLog (@"| %@", @"");
    NSLog (@"| %@", @"");
    NSLog (@"| O O |");
    NSLog (@"---------------------------------------");
}
@end
```

现在让我们向 AddressCard 类添加另一个方法。你可能希望用一次调用同时设置卡片的名称和电子邮件字段。为此，请添加一个新方法 setName:andEmail:。新方法如下：

你可能还需要一个 initWithName:andEmail: 初始化方法，但我们在此不展示。

点击此处查看代码图片

```objc
- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    self.name = theName;
    self.email = theEmail;
}
```

请记住，编写 self.name = theName; 与编写 [self setName: theName]; 相同，因此使用实例变量的设置器方法。相比之下，编写 name = theName; 则会绕过设置器，直接将参数的值赋给实例变量。

通过依赖合成的设置器方法来设置适当的实例变量（而不是在方法内部直接设置它们），你增加了一层抽象，因此使程序对其内部数据结构的独立性略高一些。你还利用了合成属性的特性，在此示例中，该特性会将值复制而不是赋值给实例变量。

程序 15.11 测试你的新方法。

## 程序 15.11 测试程序

点击此处查看代码图片

```objc
#import "AddressCard.h"
int main (int argc, char * argv[])
{
  @autoreleasepool {
    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jewls337@axlc.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.iannino@techfitness.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];

    [card1 setName: aName andEmail: aEmail];
    [card2 setName: bName andEmail: bEmail];

    [card1 print];
    [card2 print];
  }
  return 0;
}
```

## 程序 15.11 输出

点击此处查看代码图片

![](img/5c938370611bc26a999128688b854a97_332_0.png)

## AddressBook 类

你的 AddressCard 类似乎工作正常。如果你想处理大量 AddressCard 对象怎么办？将它们收集在一起是有意义的，这正是你将通过定义一个名为 AddressBook 的新类来做的事情。AddressBook 类将存储地址簿的名称和一组 AddressCard 对象，你将把它们存储在数组对象中。首先，你需要能够创建新地址簿、向其中添加新地址卡片、查找其中有多少个条目并列出其内容。稍后，你希望能够搜索地址簿、删除条目、可能编辑现有条目、对其进行排序，甚至复制其内容。

让我们从一个简单的接口文件开始（参见程序 15.12）。




## 程序 15.12 AddressBook.h 接口文件

单击此处查看代码图像

```objectivec
#import <Foundation/Foundation.h>
#import "AddressCard.h"

@interface AddressBook: NSObject

@property (nonatomic, copy) NSString *bookName;
@property (nonatomic, strong) NSMutableArray *book;

-(instancetype) initWithName: (NSString *) name;
-(void) addCard: (AddressCard *) theCard;
-(NSUInteger) entries;
-(void) list;

@end
```

属性的 strong 特性表示每次使用设置器方法时都要对对象做一次额外的引用。这会影响对象的生命周期。第 17 章“内存管理与自动引用计数”对此有更详细的描述。

initWithName: 方法用于设置存放地址卡的初始数组并存储通讯簿的名称，而 addCard: 方法则将 AddressCard 添加到通讯簿中。entries 方法报告通讯簿中地址卡的数量，list 方法则给出其全部内容的简洁列表。程序 15.12 展示了 AddressBook 类的实现文件。

## 程序 15.12 AddressBook.m 实现文件

单击此处查看代码图像

```objectivec
#import "AddressBook.h"

@implementation AddressBook

@synthesize bookName, book;

// set up the AddressBook's name and an empty book
-(instancetype) initWithName: (NSString *) name
{
    self = [super init];

    if (self) {
        bookName = [NSString stringWithString: name];
        book = [NSMutableArray array];
    }

    return self;
}

-(instancetype) init
{
    return [self initWithName: @"NoName"];
}

- (void) addCard: (AddressCard *) theCard
{
    [book addObject: theCard];
}

- (NSUInteger) entries
{
    return [book count];
}

- (void) list
{
    NSLog(@"===== Contents of: %@ =====", bookName);
    for ( AddressCard *theCard in book )
        NSLog(@"%-20s %-32s", [theCard.name UTF8String],
            [theCard.email UTF8String]);
    NSLog(@"=====================================================");
}
@end
```

`initWithName:` 方法首先调用超类的 `init` 方法来执行其初始化。接着，它会复制作为方法参数传入的字符串，并将其存储在 `bookName` 实例变量中。随后，会创建一个空的 `NSMutableArray` 对象并将其赋值给 `book`。

你将 `initWithName:` 定义为返回 `instancetype` 对象，而不是 `AddressBook` 对象（或 `id`）对象。如果 `AddressBook` 被子类化，那么接收 `initWithName:` 消息的对象（因此也是返回值）就不是 `AddressBook` 对象，其类型为子类的类型。当编译器看到返回类型为 `instancetype` 时，它知道被返回对象的类将与接收消息的对象的类相同。这实际上并不影响应用程序的执行，但会为编译器提供更多线索，帮助其标记程序中的潜在问题。

我们在此处重写 `init` 方法，以确保如果有人先执行 `alloc` 再执行 `init`，他们仍然能正确设置通讯簿，只是默认名称为 `NoName`。因此，这里的 `initWithName:` 方法是我们的指定初始化器，我们希望确保 `init` 使用它。

`addCard:` 方法将作为其参数给出的 `AddressCard` 对象添加到通讯簿中。

`count` 方法返回数组中的元素数量。`entries` 方法利用此来返回存储在通讯簿中的地址卡数量。

## 快速枚举

`list` 方法中的 `for` 循环展示了你之前未曾见过的一种结构：

单击此处查看代码图像

```objectivec
for ( AddressCard *theCard in book )
    NSLog(@"%-20s %-32s", [theCard.name UTF8String],
        [theCard.email UTF8String]);
```

这使用了一种称为 *快速枚举* 的技术来遍历 `book` 数组中的每个元素。语法很简单：你定义一个变量来依次保存数组中的每个元素（`AddressCard` *`theCard`）。接着跟上关键字 `in`，然后列出数组的名称。当 `for` 循环执行时，它会将数组的第一个元素赋给指定变量并执行循环体。接着将数组的第二个元素赋给该变量并再次执行循环体。此过程按顺序持续进行，直到数组的所有元素都已赋给该变量，并且每个元素都执行了一次循环体。

请注意，如果 `theCard` 之前已定义为 `AddressCard` 对象，那么 `for` 循环可以更简单地写成如下形式：

```objectivec
for ( theCard in book )
...
```

程序 15.12 是你新 `AddressBook` 类的测试程序。

## 程序 15.12 测试程序

单击此处查看代码图像

```objectivec
#import "AddressBook.h"

int main (int argc, char * argv[])
{
@autoreleasepool {
    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jewls337@axlc.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.iannino@techfitness.com";
    NSString *cName = @"Stephen Kochan";
    NSString *cEmail = @"steve@classroomM.com";
    NSString *dName = @"Jamie Baker";
    NSString *dEmail = @"jbaker@classroomM.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];

    // Set up a new address book

    AddressBook *myBook = [[AddressBook alloc]
    initWithName: @"Linda's Address Book"];

    NSLog (@"Entries in address book after creation: %li",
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

NSLog (@"Entries in address book after adding cards: %li",
      [myBook entries]);

// List all the entries in the book now
[myBook list];
}
return 0;
}
```

## 程序 15.12 输出

单击此处查看代码图像

```
Entries in address book after creation: 0
Entries in address book after adding cards: 4

----- Contents of: Linda's Address Book -----
Julia Kochan             jewls337@axlc.com
Tony Iannino             tony.iannino@techfitness.com
Stephen Kochan           steve@classroomM.com
Jamie Baker              jbaker@classroomM.com
--------------------------------------------------------------------------------
```

该程序创建一个名为 Linda's Address Book 的新通讯簿，然后设置四张地址卡。接着使用 addCard: 方法将这四张卡添加到通讯簿中，并使用 list 方法列出并验证通讯簿的内容。

还有一个名为 enumerateObjectsUsingBlock 的有用方法，可用于快速遍历数组中的元素。与快速枚举类似，数组中的每个元素都会作为参数传入你提供的块中。此外，块还会接收对象在被枚举数组中的索引号，以及一个指向 BOOL 变量的指针（参见第 13 章），你可以使用它来停止枚举的执行。

以下是使用此新方法重写的先前程序示例中的 list 方法：

单击此处查看代码图像

```objectivec
- (void) list
{
    NSLog (@"----- Contents of: %@ -----", bookName);

    [self enumerateObjectsUsingBlock:
        ^(AddressCard *theCard, NSUInteger idx, BOOL *stop) {
            NSLog (@"%-20s  %-32s", [theCard.name UTF8String],
                   [theCard.email UTF8String]);
        }
    ];
    NSLog (@"--------------------------------------------------------------------------------");
}
```

如果该方法的语法让你感到生畏，请不要担心，因为它确实如此！对于 `AddressBook` 中的每个 `AddressCard`，都会执行该块，传入卡片、其在数组中的索引号以及一个我们可用来停止枚举的指针。在这里，我们只是忽略最后一个参数（以及索引号），因为我们想要列出通讯簿中的每个条目。

## 在通讯簿中查找某人

当你拥有一个大型通讯簿时，每次想要查找某人时都不希望列出其全部内容。因此，添加一个方法来为你完成这项工作是合理的。让我们将该方法命名为 `lookup:`，并让它以要查找的名称作为参数。该方法会在通讯簿中搜索匹配项（不区分大小写），如果找到则返回匹配的条目。如果名称不在电话簿中，则让它返回 `nil`。

以下是我们的新 `lookup:` 方法：

单击此处查看代码图像

```objectivec
// lookup address card by name -- assumes an exact match
- (AddressCard *) lookup: (NSString *) theName
{
    for ( AddressCard *nextCard in book )
        if ( [nextCard.name caseInsensitiveCompare: theName] == NSOrderedSame )
            return nextCard;
    return nil;
}
```

如果你将此方法的声明放在接口文件中，定义放在实现文件中，就可以编写一个测试程序来尝试你的新方法。程序 15.13 展示了这样的程序，其输出紧随其后。

## 程序 15.13 测试程序

单击此处查看代码图像

```objectivec
#import "AddressBook.h"
int main (int argc, char * argv[])
{
@autoreleasepool {
    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jewls337@aolcc.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.iannino@techfitness.com";
    NSString *cName = @"Stephen Kochan";
    NSString *cEmail = @"steve@classroomM.com";
    NSString *dName = @"Jamie Baker";
    NSString *dEmail = @"jbaker@classroomM.com";
    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];
}
```




```objectivec
AddressBook *myBook = [[AddressBook alloc]
initWithName: @"Linda's Address Book"];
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

NSLog (@"Stephen Kochan");
myCard = [myBook lookup: @"stephen kochan"];

if (myCard != nil)
[myCard print];
else
NSLog (@"Not found!");

// Try another lookup

NSLog (@"Haibo Zhang");
myCard = [myBook lookup: @"Haibo Zhang"];

if (myCard != nil)
[myCard print];
else
NSLog (@"Not found!");

}
return 0;
}
```

## 程序 15.13 输出

点击此处查看代码图像

```
Lookup: Stephen Kochan
--------------------------------
| Stephen Kochan                 |
| steve@classroomM.com           |
|                                |
| O              O               |
--------------------------------
Lookup: Haibo Zhang
Not found!
```

当 `lookup:` 方法在通讯录中找到 Stephen Kochan 时（利用了进行不区分大小写的匹配这一事实），该方法通过执行 `return` 语句立即返回匹配的卡片，该语句终止循环并返回 `nextCard` 的值。然后将该匹配卡片交给 `AddressCard` 的 `print` 方法进行显示。对于第二次查找，未找到名为 Haibo Zhang 的人。

这个 `lookup:` 方法非常原始，因为它需要查找整个名称的精确匹配。更好的方法将执行部分匹配并能够处理多个匹配。例如，消息表达式

```
[myBook lookup: @"steve"]
```

可能会匹配 Steve Kochan、Fred Stevens 和 steven levy 的条目。因为可能存在多个匹配，一个好的方法可能是创建一个包含所有匹配项的数组，并将数组返回给方法调用者（参见本章末尾的练习 2），如下所示：

点击此处查看代码图像

```
matches = [myBook lookup: @"steve"];
```

## 从通讯录中删除某人

没有一个能够添加条目的通讯录管理器如果没有删除条目的功能就是不完整的。你可以创建一个 `removeCard:` 方法来从通讯录中删除特定的 `AddressCard`。另一种可能性是创建一个 `remove:` 方法，根据名称删除某人。（参见本章末尾的练习 6。）

由于你对接口文件做了一些更改，程序 15.14 再次显示了它，其中包含新的 `removeCard:` 方法。其后是新方法的实现。

## 程序 15.14 AddressBook.h 接口文件

点击此处查看代码图像

```
#import "AddressCard.h"

@interface AddressBook: NSObject

@property (nonatomic, copy) NSString *bookName;
@property (nonatomic, strong) NSMutableArray *book;

-(instancetype) initWithName: (NSString *) name;
-(void) addCard: (AddressCard *) theCard;
-(void) removeCard: (AddressCard *) theCard;

-(AddressCard *) lookup: (NSString *) theName;
-(int) entries;
-(void) list;

@end
```

这是新的 `removeCard:` 方法：

点击此处查看代码图像

```
-(void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}
```

就被视为 *相同* 对象的目的而言，我们使用的是完全相同对象的概念，即内存中 *同一位置* 的对象。因此，removeObjectIdenticalTo: 方法 *不* 认为包含相同信息但位于内存不同位置的两个地址卡是相同的（例如，如果你复制了一个 AddressCard，就可能发生这种情况）。

顺便提一下，removeObjectIdenticalTo: 方法会删除所有与其参数相同的对象。然而，只有当你的数组中存在同一对象的多个实例时，这才是一个问题。

你可以通过使用 removeObject: 方法，然后编写自己的 isEqual: 方法来测试两个对象是否相同，从而使处理相等对象的方法更加复杂。如果你使用 removeObject:，系统会自动为数组中的每个元素调用 isEqual: 方法，并向其提供两个要比较的元素。在这种情况下，因为你的通讯录包含 AddressCard 对象作为其元素，你需要向 *那个* 类添加一个 isEqual: 方法。（你将重写该类从 NSObject 继承的方法。）然后该方法可以自行决定如何确定相等性。比较两个对应的名称和电子邮件是有意义的。如果两者都相等，你可以从方法中返回 YES；否则，你可以返回 NO。你的方法可能如下所示：

点击此处查看代码图像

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

请注意，其他 NSArray 方法，例如 containsObject: 和 indexOfObject:，也依赖于这种 isEqual: 策略来确定两个对象是否被视为相等。

## 程序 15.14 测试程序

点击此处查看代码图像

```
#import "AddressBook.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *aName = @"Julia Kochan";
        NSString *aEmail = @"jlewis337@axlc.com";
        NSString *bName = @"Tony Iannino";
        NSString *bEmail = @"tony.iannino@techfitness.com";
        NSString *cName = @"Stephen Kochan";
        NSString *cEmail = @"steve@classroomM.com";
        NSString *dName = @"Jamie Baker";
        NSString *dEmail = @"jbaker@classroomM.com";

        AddressCard *card1 = [[AddressCard alloc] init];
        AddressCard *card2 = [[AddressCard alloc] init];
        AddressCard *card3 = [[AddressCard alloc] init];
        AddressCard *card4 = [[AddressCard alloc] init];

        AddressBook *myBook = [[AddressBook alloc]
                               initWithName: @"Linda's Address Book"];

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
        [myBook removeCard: myCard];
        [myBook list];    // verify it's gone
    }

    return 0;
}
```

## 程序 15.14 输出

点击此处查看代码图像

```
Lookup: Stephen Kochan
--------------------------------
| Stephen Kochan
| steve@classroomM.com
|
--- Contents of: Linda's Address Book ---
Julia Kochan jlewis337@axlc.com
Tony Iannino tony.iannino@techfitness.com
Jamie Baker jbaker@classroomM.com
---
```

在通讯录中查找 Stephen Kochan 并验证他存在后，你将生成的 AddressCard 传递给新的 removeCard: 方法进行删除。生成的通讯录列表验证了删除操作。

## 对数组进行排序

如果你的通讯录包含大量条目，按字母顺序排列可能会很方便。你可以通过向 AddressBook 类添加一个 sort 方法，并利用名为 sortUsingSelector: 的 NSMutableArray 方法来轻松实现这一点。该方法将一个选择器作为其参数，sortUsingSelector: 方法使用该选择器来比较两个元素。数组可以包含任何类型的对象，因此实现通用排序方法的唯一方式是让你决定数组中的元素是否按顺序排列。为此，你必须添加一个方法来比较数组中的两个元素。4 该方法返回的结果应为 NSComparisonResult 类型。如果你希望排序方法将第一个元素放在数组中的第二个元素之前，则应返回 NSOrderedAscending；如果两个元素被视为相等，则应返回 NSOrderedSame；如果第一个元素应该在排序后的数组中位于第二个元素之后，则应返回 NSOrderedDescending。

4 一个名为 sortUsingFunction:context: 的方法允许你使用函数而不是方法来执行比较。

首先，这是 AddressBook 类中的新 sort 方法：

点击此处查看代码图像

```
- (void) sort
{
    [book sortUsingSelector: @selector(compareNames:)];
}
```

如你在第 9 章“多态、动态类型和动态绑定”中所学，表达式

```
@selector (compareNames:)
```

从指定的方法名创建一个类型为 SEL 的选择器；这是 sortUsingSelector: 方法用于比较数组中两个元素的方法。当它需要进行此类比较时，它会调用指定的方法，将消息发送到数组中的第一个元素（接收器）以与其参数进行比较。返回值应为 NSComparisonResult 类型，如前所述。

因为你的通讯录中的元素是 AddressCard 对象，所以比较方法必须添加到 AddressCard 类中。（确保你完全理解这一点。）你必须返回 AddressCard 类并向其添加一个 compareNames: 方法，如下所示：



点击此处查看代码图像

```
// Compare the two names from the specified address cards
- (NSComparisonResult) compareNames: (id) element
{
    return [name compare: [element name]];
}
```

由于你正在对地址簿中两个名称进行字符串比较，可以使用 NSString compare: 方法来完成这项工作。

如果向 AddressBook 类添加 sort 方法，向 AddressCard 类添加 compareNames: 方法，就可以编写一个测试程序来对其进行测试（参见程序 15.15）。

## 程序 15.15 测试程序

点击此处查看代码图像

```
#import "AddressBook.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *aName = @"Julia Kochan";
        NSString *aEmail = @"jewls337@axlc.com";
        NSString *bName = @"Tony Iannino";
        NSString *bEmail = @"tony.iannino@techfitness.com";
        NSString *cName = @"Stephen Kochan";
        NSString *cEmail = @"steve@classroomM.com";
        NSString *dName = @"Jamie Baker";
        NSString *dEmail = @"jbaker@classroomM.com";

        AddressCard *card1 = [[AddressCard alloc] init];
        AddressCard *card2 = [[AddressCard alloc] init];
        AddressCard *card3 = [[AddressCard alloc] init];
        AddressCard *card4 = [[AddressCard alloc] init];

        AddressBook *myBook = [AddressBook alloc];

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
    }
    return 0;
}
```

## 程序 15.15 输出

点击此处查看代码图像

```
----- Contents of: Linda's Address Book -----
Julia Kochan jewls337@axlc.com
Tony Iannino tony.iannino@techfitness.com
Stephen Kochan steve@classroomM.com
Jamie Baker jbaker@classroomM.com
----- Contents of: Linda's Address Book -----
```

点击此处查看代码图像

```
----- Contents of: Linda's Address Book -----
Jamie Baker jbaker@classroomM.com
Julia Kochan jewls337@axlc.com
Stephen Kochan steve@classroomM.com
Tony Iannino tony.iannino@techfitness.com
----- Contents of: Linda's Address Book -----
```

请注意，排序是升序排列。不过，你可以通过修改 AddressCard 类中的 compareNames: 方法来轻松执行降序排列，方法是反转返回值的含义。

## 使用块进行排序

NSArray 和 NSMutableArray 类中的某些排序方法接受块作为参数，用于比较数组中的元素，以取代选择器。

NSArray 方法的一般格式如下：

点击此处查看代码图像

```
-(NSArray *) sortedArrayUsingComparator: (NSComparator) block
```

NSMutableArray 方法（原地排序）的格式如下：

点击此处查看代码图像

```
-(void) sortUsingComparator: (NSComparator) block
```

NSComparator 在某个系统头文件中定义为以下 typedef：

点击此处查看代码图像

```
typedef NSComparisonResult (^NSComparator)(id obj1, id obj2);
```

通俗地说，这意味着 NSComparator 是一个块，它接受两个对象作为参数，并返回 NSComparisonResult 类型的值。由于此方法使用块，对大型数组进行排序时可能运行得更快。因此，出于这个原因，请考虑在你的应用程序中使用它。

因此，块将要比较的两个对象作为其参数，并预期返回一个指示器，指示第一个对象应被视为小于、等于或大于第二个对象。这与数组排序方法的非块版本所调用的方法一致。

我们作为 `sortUsingComparator:` 方法参数提供的块可以直接调用我们的 `compareNames:` 方法来比较地址卡，如下所示：

点击此处查看代码图像

```
-(void) sort
{
    [book sortUsingComparator:
     ^(id obj1, id obj2) {
         return [obj1 compareNames: obj2];
     }];
}
```

这可以工作，但仔细想想，根本没有任何性能提升，因为我们指定的块调用的正是 `sortUsingSelector:` 方法所调用的相同 `compareNames:` 方法。因此，更好的方法是在块内部完成更多工作，这可能有助于加快速度：

点击此处查看代码图像

```
-(void) sort
{
    [book sortUsingComparator:
     ^(id obj1, id obj2) {
         return [[obj1 name] compare: [obj2 name]];
     }];
}
```

回到程序 15.15，将 AddressBook 的 sort 方法替换为我们刚刚开发的方法。验证程序是否仍能运行并正确排序你的地址簿。

块版本排序方法的一个好处是，你不必向正在比较其对象的类添加比较方法。那就是 AddressCard 类，正如你所记得的，我们之前将 `compareNames:` 方法放在那里，供 sort 方法的早期版本使用。

另一个不错的优势是，如果你决定更改地址卡的比较方式，可以直接在 sort 方法中进行更改，这意味着你不必修改 AddressCard 类。

有 50 多个方法可用于处理数组对象。表 15.4 和 15.5 分别列出了用于处理不可变数组和可变数组的一些常用方法。由于 `NSMutableArray` 是 `NSArray` 的子类，前者继承了后者的方法。

在表 15.4 和 15.5 中，`obj`、`obj1` 和 `obj2` 是任意对象；`i` 是一个 `NSUInteger` 整数，表示数组中的有效索引号；`selector` 是类型为 `SEL` 的选择器对象；`size` 是一个 `NSUInteger` 整数。

| 方法 | 描述 |
| :--- | :--- |
| `+(instancetype) arrayWithObjects: obj1, obj2, ...nil` | 使用 `obj1`、`obj2` 等作为元素创建一个新数组。 |
| `-(BOOL) containsObject: obj` | 确定数组是否包含 `obj`（使用 `isEqual:` 方法）。 |
| `-(NSUInteger) count` | 指示数组中的元素数量。 |
| `-(NSUInteger) indexOfObject: obj` | 指定包含 `obj` 的第一个元素的索引号（使用 `isEqual:` 方法）。 |
| `-(NSUInteger) indexOfObjectPassingTest: (BOOL(^)(id obj, NSUInteger idx, BOOL *stop)) block` | 将每个对象 `obj`（带有索引号 `idx`）传递给块 `block`，如果 `obj` 通过测试则块应返回 `YES`，否则返回 `NO`。将 `stop` 指向的变量设置为 `YES` 以结束处理。 |
| `-(id) lastObject` | 返回数组中的最后一个对象。 |
| `-(id) objectAtIndex: i` | 指示存储在元素 `i` 中的对象。 |
| `-(void) makeObjectsPerformSelector: (SEL) selector` | 将 `selector` 指示的消息发送到数组的每个元素。 |

| 方法 | 描述 |
| :--- | :--- |
| `+(instancetype) array` | 创建一个空数组 |
| `+(instancetype) arrayWithCapacity: size` | 创建一个具有指定初始大小的数组 |
| `-(instancetype) initWithCapacity: size` | 使用指定的初始大小初始化新分配的数组 |
| `-(void) addObject: obj` | 将 obj 添加到数组末尾 |
| `-(void) insertObject: obj atIndex: i` | 将 obj 插入数组的元素 i 中 |
| `-(void) replaceObjectAtIndex: i withObject: obj` | 将数组的元素 i 替换为 obj |
| `-(void) removeObject: obj` | 从数组中删除 obj 的所有出现项 |
| `-(void) removeObjectAtIndex: i` | 从数组中删除元素 i，并将元素 i+1 到末尾的元素下移 |
| `-(void) sortUsingSelector: (SEL) selector` | 根据 selector 指示的比较方法对数组进行排序 |
| `-(void) sortUsingComparator: (NSComparator) block` | 根据块 block 执行的比较对数组进行排序 |

### 表 15.5 常用 NSMutableArray 方法

## NSValue 类

如你所见，像数组这样的 Foundation 集合只能存储对象。因此，你不能将 int 等基本数据类型存储在其中。为了解决这个问题，你可以创建 NSNumber 对象数组，而不是 int 数组。

当你开始开发 iOS 应用程序时，你会想将其他类型存储在集合中。这些类型是结构体，是 C 语言的派生数据类型，而不是对象。例如，你将使用 CGPoint（一个 typedef 的名称）来定义应用程序中的 (x, y) 坐标。这就是你指定矩形原点的方式。事实上，矩形是 CGRect 类型，它本身是一个包含两个其他结构体的结构体：一个 CGPoint 结构体定义矩形的原点，一个 CGSize 结构体定义其宽度和高度。

此次讨论的要点是让你注意到，这些是你可能希望存储在集合中的结构体。你不能直接这样做。NSValue 类通过允许你将其中一个结构体转换为对象来解决这个问题，这样你就可以将其存储在集合中。将结构体等数据类型转换为对象的过程有时称为包装。正如你所料，将对象提取其底层数据类型的逆过程通常称为解包。

表 15.6 显示了一些用于将 C 数据类型转换为对象的包装方法以及相应的逆方法来解包对象。有关更多信息，请查看 NSValue 类的文档。





| Typedef'ed data type | Description | Wrapper Method | Unwrapper Method |
| :--- | :--- | :--- | :--- |
| CGPoint | 由 x 和 y 值组成的点 | valueWithPoint: | pointValue |
| CGSize | 由宽度和高度组成的大小 | valueWithSize: | sizeValue |
| CGRect | 由原点和大小组成的矩形 | valueWithRect: | rectValue |
| NSRange | 描述位置和大小的范围 | valueWithRange: | rangeValue |

## 表 15.6 一些 NSValue 包装和解包方法

下面的代码片段获取一个 CGPoint 结构体，并将其添加到名为 touchPoints 的可变数组中：

单击此处查看代码图片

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

请务必意识到这样做的必要性。因为 myPoint 是一个结构体，你不能将其直接存储在 touchPoints 数组中。因此，你必须先将其转换为对象。我们使用 valueWithPoint: 方法来完成此操作。

如果你随后想要从 touchPoints 数组中获取最后一个点，并将其转换回 CGPoint 结构体，下面这一行就能实现：

单击此处查看代码图片

```
myPoint = [[touchPoints lastObject] pointValue];
```

## 字典对象

字典是由键-对象对组成的数据集合。就像你在字典中查找单词定义一样，你可以通过键从 Objective-C 字典中获取值（对象）。字典中的键必须是唯一的，可以是任何对象类型，虽然通常是字符串。与键关联的值也可以是任何对象类型，但不能是 nil。

字典可以是可变的或不可变的；可变字典可以动态添加和删除条目。字典可以根据特定的键进行搜索，其内容也可以被枚举。程序 15.16 设置了一个可变字典，用作 Objective-C 术语表，并填充了前三个条目。

## 程序 15.16

单击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableDictionary *glossary = [NSMutableDictionary dictionary];

        // Store three entries in the glossary
        [glossary setObject: @"A class defined so other classes can inherit from it"
                        forKey: @"abstract class" ];
        [glossary setObject: @"To implement all the methods defined in a protocol"
                        forKey: @"adopt"];
        [glossary setObject: @"Storing an object for later use"
                        forKey: @"archiving"];

        // Retrieve and display them
        NSLog (@"abstract class: %@", [glossary objectForKey: @"abstract class"]);
        NSLog (@"adopt: %@", [glossary objectForKey: @"adopt"]);
        NSLog (@"Archiving: %@", [glossary objectForKey: @"archiving"]);
    }
    return 0;
}
```

## 程序 15.16 输出

单击此处查看代码图片

abstract class: 一个定义用于让其他类继承的类
adopt: 实现协议中定义的所有方法
archiving: 存储对象以供以后使用

## 表达式

单击此处查看代码图片

```
[NSMutableDictionary dictionary]
```

创建一个空的可变字典。你可以使用 setObject:forKey: 方法向字典中添加键-值对。字典构建完成后，你可以使用 objectForKey: 方法检索给定键的值。程序 15.16 展示了如何检索和显示术语表中的三个条目。在更实际的应用中，用户输入要定义的单词，程序在术语表中搜索其定义。

请注意，Objective-C 中最近添加了一些用于处理字典的语法扩展。编写表达式

```
dict[key]
```

与编写

```
[dict objectForKey: key]
```

是相同的。

要将键/对象对存储到字典中，你可以使用表达式

```
dict[key] = object
```

来代替编写

单击此处查看代码图片

```
[dict setObject: object forKey: key]
```

程序 15.17 是程序 15.16 的重写版本，展示了添加和检索字典条目的替代语法。

## 程序 15.17

单击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableDictionary *glossary = [NSMutableDictionary dictionary];

        // Store three entries in the glossary

        glossary[@"abstract class"] =
            @"A class defined so other classes can inherit from it";
        glossary[@"adopt"] =
            @"To implement all the methods defined in a protocol";
        glossary[@"archiving"] = @"Storing an object for later use";

        // Retrieve and display them

        NSLog (@"abstract class: %@", glossary[@"abstract class"]);
        NSLog (@"adopt: %@", glossary[@"adopt"]);
        NSLog (@"archiving: %@", glossary[@"archiving"]);
    }
    return 0;
}
```

## 枚举字典

程序 15.18 说明了如何使用 `dictionaryWithObjectsAndKeys:` 方法定义带有初始键-值对的字典。创建了一个不可变字典，程序还展示了如何使用快速枚举循环一次检索字典中的一个键。与数组对象不同，字典对象是无序的，因此放入字典中的第一个键-对象对在枚举字典时可能不是第一个被提取的键。

## 程序 15.18

单击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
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
    }
    return 0;
}
```

## 程序 15.18 输出

单击此处查看代码图片

abstract class: 一个定义用于让其他类继承的类
adopt: 实现协议中定义的所有方法
archiving: 存储对象以供以后使用

dictionaryWithObjectsAndKeys: 的参数是对象-键对列表（是的，顺序就是这样），每个对之间用逗号分隔。列表必须以特殊的 nil 对象结束。

程序创建字典后，会设置一个循环来枚举其内容。如前所述，键会按顺序从字典中检索，没有特定的顺序。

你还可以使用特殊语法

单击此处查看代码图片

```
@{ key1 : object1, key2 : object2, ..., keyn : objectn }
```

来创建一个使用列出的键/对象对初始化的不可变字典。因此，程序 15.18 中创建的字典可以这样写：

单击此处查看代码图片

```
NSDictionary *glossary = @{
 @"abstract class" :
 @"A class defined so other classes can inherit from it",
 @"adopt" : @"To implement all the methods defined in a protocol",
 @"archiving" : @"Storing an object for later use"
 };
```

如果你想按字母顺序显示字典的内容，可以先检索字典中的所有键，对其进行排序，然后按排序后的键顺序从字典中检索所有值。你可以先使用 NSDictionary 的 allKeys 方法将字典中的所有键提取到一个数组中，然后对该数组进行排序。接下来，你可以枚举排序后的键数组，并从字典中检索相应的值。例如，假设你有一个名为 `states` 的字典，其中包含美国州名作为键，其对应的首府作为对象。下面的代码片段按字母顺序显示每个州名及其对应的首府：

单击此处查看代码图片

```
NSArray *keys = [states allKeys];
keys = [keys sortedArrayUsingComparator:
          ^(id obj1, id obj2) {
              return [obj1 compare: obj2];
          }];
for (NSString *aState in keys)
    NSLog (@"State: %@ Capital: %@", aState, states[aState]);
```

我们在这里只是展示了字典的一些基本操作。表 15.7 和 15.8 分别总结了用于处理不可变字典和可变字典的一些更常用方法。因为 NSMutableDictionary 是 NSDictionary 的子集，所以它继承了这些方法。

在表 15.7 和 15.8 中，key、key1、key2、obj、obj1 和 obj2 是任何对象，size 是 NSUInteger 无符号整数。





### 表 15.7 常用 NSDictionary 方法

| 方法 | 描述 |
| :--- | :--- |
| `+(instancetype) dictionaryWithObjectsAndKeys:obj1, key1, obj2, key2, ..., nil` | 使用键-对象对 `{key1, obj1}, {key2, obj2}, ...` 创建字典 |
| `-(instancetype) initWithObjectsAndKeys: obj1, key1, obj2, key2, ..., nil` | 使用键-对象对 `{key1, obj1}, {key2, obj2}, ...` 初始化新分配的字典 |
| `-(NSArray *) allKeys` | 返回包含字典中所有键的数组 |
| `-(NSUInteger) count` | 返回字典中的条目数 |
| `-(NSEnumerator *) keyEnumerator` | 返回字典中所有键的 NSEnumerator 对象 |
| `-(NSArray *) keysSortedByValueUsingSelector: (SEL) selector` | 返回字典中按比较方法 `selector` 排序其对应值的键数组 |
| `-(NSEnumerator *) objectEnumerator` | 返回字典中所有值的 NSEnumerator 对象 |
| `-(id) objectForKey: key` | 返回指定 `key` 的对象 |
| `-(void) enumerateKeysAndObjectsUsingBlock: (void (^)(id key, id obj, BOOL *stop)) block` | 对字典中的每个条目执行 block，传入键和对应对象。处理将持续，直到所有条目都已枚举或 `stop` 指向的变量被设置为 YES。 |

### 表 15.8 常用 NSMutableDictionary 方法

| 方法 | 描述 |
| :--- | :--- |
| `+(instancetype) dictionaryWithCapacity: size` | 创建初始指定 `size` 的可变字典 |
| `-(instancetype) initWithCapacity: size` | 将新分配的字典初始化为初始指定 `size` |
| `-(void) removeAllObjects` | 从字典中移除所有条目 |
| `-(void) removeObjectForKey: key` | 从字典中移除指定 `key` 的条目 |
| `-(void) setObject: obj forKey: key` | 将 `obj` 添加到键为 `key` 的字典中，如果 `key` 已存在则替换其值 |

## 集合对象

集合是唯一对象的集合，可以是可变的或不可变的。操作包括搜索、添加和移除成员（可变集合）；比较两个集合；以及查找两个集合的交集和并集。

在本节中，我们将快速了解三个集合类：NSSet、NSMutableSet 和 NSIndexSet。我们还顺便提及 NSCountedSet 类，以便你知道何时可能需要或想要使用该集合。

程序 15.19 展示了集合的一些基本操作。例如，假设你想在程序执行期间多次显示集合的内容。因此，你决定创建一个名为 print 的新方法。你通过创建一个名为 Printing 的新类别，将 print 方法添加到 NSSet 类中。NSMutableSet 是 NSSet 的子类，因此可变集合也可以使用新的 print 方法。

程序 15.19

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

// Add a print method to NSSet with the Printing category

@interface NSSet (Printing)
-(void) print;
@end

@implementation NSSet (Printing)
-(void) print {
    printf (" ( ");
    for (NSNumber *element in self)
        printf (" %li ", (long) [element integerValue]);
    printf (" )\n");
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
    
    NSMutableSet *set1 = [NSMutableSet setWithObjects:
    @1, @3, @5, @10, nil];
    NSSet *set2 = [NSSet setWithObjects:
    @5, @100, @3, @5, nil];
    NSSet *set3 = [NSSet setWithObjects:
    @12, @200, @3, nil];
    
    NSLog (@"set1: ");
    [set1 print];
    NSLog (@"set2: ");
    [set2 print];
    
    // Equality test
    if ([set1 isEqualToSet: set2] == YES)
    NSLog (@"set1 equals set2");
    else
    NSLog (@"set1 is not equal to set2");
    
    // Membership test
    if ([set1 containsObject: @10] == YES)
    NSLog (@"set1 contains 10");
    else
    NSLog (@"set1 does not contain 10");
    
    if ([set2 containsObject: @10] == YES)
    NSLog (@"set2 contains 10");
    else
    NSLog (@"set2 does not contain 10");
    
    // add and remove objects from mutable set set1
    [set1 addObject: @4];
    [set1 removeObject:@10];
    NSLog (@"set1 after adding 4 and removing 10: ");
    [set1 print];
    
    // get intersection of two sets
    [set1 intersectSet: set2];
    NSLog (@"set1 intersect set2: ");
    [set1 print];
    
    // union of two sets
    [set1 unionSet:set3];
    NSLog (@"set1 union set3: ");
    [set1 print];
    
    }
    return 0;
}
```

## 程序 15.19 输出

单击此处查看代码图像

```
set1:
{ 3 10 1 5 }
set2:
{ 100 3 -5 5 }
set1 is not equal to set2
set1 contains 10
set2 does not contain 10
set1 after adding 4 and removing 10:
{ 3 1 5 4 }
set1 intersect set2:
{ 3 5 }
set1 union set3:
{ 12 3 5 200 }
```

print 方法使用之前描述的快速枚举技术从集合中检索每个元素。当然，你的 print 方法不够通用，因为它仅适用于包含整数成员的集合。但这里很好地提醒了如何通过类别向类添加方法。²（请注意，print 方法中使用了 C 库的 printf 例程，以在单行上显示每个集合的元素。）

更通用的方法可以调用每个对象的 description 方法来显示集合中的每个成员。这样，包含任何类型对象的集合都可以以可读格式显示。还要注意，你可以使用 NSLog 的单次调用，使用“打印对象”格式字符“%@”来显示任何集合的内容。

setWithObjects: 从以 nil 结尾的对象列表创建一个新集合。创建三个集合后，程序使用你的新 print 方法显示前两个。然后 isEqualToSet: 方法测试 set1 是否等于 set2。它不相等。

containsObject: 方法首先检查整数 10 是否在 set1 中，然后检查是否在 set2 中。该方法返回的布尔值验证它在第一个集合中，不在第二个集合中。

接下来，程序使用 addObject: 和 removeObject: 方法分别向 set1 添加和移除 4 和 10。显示集合的内容验证了操作是否成功。

你可以使用 intersect: 和 union: 方法计算两个集合的交集和并集。在这两种情况下，操作的结果都会替换消息的接收者。

Foundation 框架还提供一个名为 NSCountedSet 的类。这些集合可以表示同一对象的多次出现；但是，对象在集合中不重复出现多次，而是维护一个出现次数计数。因此，第一次将对象添加到集合时，其计数为 1。随后将对象添加到集合会递增计数，而从集合中移除对象会递减计数。如果计数达到零，则实际对象本身会从集合中移除。countForObject: 检索集合中指定对象的计数。

计数集合的一个应用可能是单词计数器应用程序。每次在某些文本中找到单词时，都可以将其添加到计数集合中。当文本扫描完成后，可以从集合中检索每个单词及其计数，该计数指示单词在文本中出现的次数。

我们刚刚展示了集合的一些基本操作。表 15.9 和 15.10 分别总结了用于处理不可变集合和可变集合的常用方法。因为 `NSMutableSet` 是 `NSSet` 的子类，所以它继承了其方法。

在表 15.9 和 15.10 中，`obj`、`obj1` 和 `obj2` 是任意对象；`nsset` 是 `NSSet` 或 `NSMutableSet` 对象；`size` 是 `NSUInteger` 整数。

### 表 15.9 常用 `NSSet` 方法

| 方法 | 描述 |
| :--- | :--- |
| `+(instancetype) setWithObjects: obj1, obj2, ..., nil` | 从对象列表创建一个新集合 |
| `-(id) anyObject` | 返回集合中的任意对象 |
| `-(instancetype) initWithObjects: obj1, obj2, ..., nil` | 使用对象列表初始化新分配的集合 |
| `-(NSUInteger) count` | 返回集合中的成员数 |
| `-(BOOL) containsObject: obj` | 确定集合是否包含 `obj` |
| `-(BOOL) member: obj` | 确定集合是否包含 `obj`（使用 `isEqual:` 方法） |
| `-(NSEnumerator *) objectEnumerator` | 返回集合中所有对象的 `NSEnumerator` 对象 |
| `-(BOOL) isSubsetOfSet: nsset` | 确定接收者的每个成员是否都存在于 `nsset` 中 |
| `-(BOOL) intersectsSet: nsset` | 确定接收者的至少一个成员是否出现在 `nsset` 中 |
| `-(BOOL) isEqualToSet: nsset` | 确定两个集合是否相等 |






## 表 15.10 常用 NSMutableSet 方法

| 方法 | 描述 |
| :--- | :--- |
| `+(instancetype) setWithCapacity: size` | 创建一个具有初始容量的新集合以存储 |
| `-(instancetype) initWithCapacity: size` | 将新分配集合的初始容量设置为 `size` 个成员 |
| `-(void) addObject: obj` | 将 `obj` 添加到集合中 |
| `-(void) removeObject: obj` | 从集合中移除 `obj` |
| `-(void) removeAllObjects` | 移除接收器的所有成员 |
| `-(void) unionSet: nsset` | 将 `nsset` 的每个成员添加到接收器中 |
| `-(void) minusSet: nsset` | 从接收器中移除 `nsset` 的所有成员 |
| `-(void) intersectSet: nsset` | 移除接收器中不在 `nsset` 中的所有成员 |

## NSIndexSet

让我们来看看另一种集合类型：NSIndexSet。这个类用于存储指向其他数据结构（通常是数组）的有序索引。例如，你可以使用这个类，从对象数组中高效生成一组索引号，其中每个对象都满足你指定的某些条件。请注意，NSIndexSet 类没有可变版本。

例如，NSArray 方法 indexOfObjectPassingTest: 将一个块作为其参数。该块会为数组中的每个元素执行一次，传入数组元素、索引号和指向 BOOL 变量的指针。块中的代码大概会根据某些标准测试该元素，如果数组元素满足标准则返回 YES，否则返回 NO。你可以随时通过将 BOOL 指针引用的值设置为 YES 来停止处理。（有关指针的讨论，请回顾第 13 章。）

如果 indexOfObjectPassingTest: 找到匹配项（即你的块有一次返回了 YES），它将从集合中返回最小的匹配索引。否则，如果未找到匹配项，它将返回 NSNotFound。

下面是我们 AddressBook 类中 lookup: 方法的修改版本。

单击此处查看代码图片

```
- (AddressCard *) lookup: (NSString *) theName
{
    NSUInteger result = [book indexOfObjectPassingTest:
                         ^ (id obj, NSUInteger idx, BOOL *stop)
                         {
                             if ([[obj name] caseInsensitiveCompare: theName] == NSOrderedSame) {
                                 return YES;
                             }
                             else
                                 return NO; // keep looking
                         } ];
    // See if we found a match
    if (result != NSNotFound) // there should only be one element
        return book[result];
    else
        return nil;
}
```

如果你要从数组中查找多个匹配项，可以使用 indexesOfObjectsPassingTest: 方法。该方法返回一个 NSIndexSet，包含数组中所有符合条件的元素的索引。下面使用这个新方法来查找并返回所有匹配地址卡的索引号：

单击此处查看代码图片

```
-(NSIndexSet *) lookupAll: (NSString *) theName
{
    NSIndexSet *result = [book indexesOfObjectsPassingTest:
        ^(id obj, NSUInteger idx, BOOL *stop)
        {
            if ([[obj name] caseInsensitiveCompare: theName] == NSOrderedSame)
                return YES; // found a match, keep going
            else
                return NO; // keep looking
        } ];
    // Return the result
    return result;
}
```

将 lookupAll: 方法修改为也返回匹配地址卡的数组（如第一个版本所做的那样）留作练习。（提示：在 indexesOfObjectsPassingTest: 方法完成后，枚举索引集中的每个索引，并将相应的元素添加到你将返回的数组中。更好的做法是，查看 NSArray 方法 objectsAtIndexes:。）

表 15.11 描述了一些具有代表性的 NSIndexSet 方法。在表中，idx 是一个 NSUInteger 整数。建议你在文档中查找此类并了解更多信息。另外，请查看 NSOrderedSet 和 NSMutableOrderedSet 类，它们用于处理有序集合（类似于数组）的不同对象。

## 表 15.11 NSIndexSet 的一些方法

| 方法 | 描述 |
| :--- | :--- |
| +(instancetype) indexSet | 创建一个空索引集。 |
| -(BOOL) containsIndex: idx | 如果索引集包含索引 idx，则返回 YES，否则返回 NO。 |
| -(NSUInteger) count | 返回索引集中索引的数量。 |
| -(NSUInteger) firstIndex | 返回集合中的第一个索引，如果集合为空则返回 NSNotFound。 |
| -(NSUInteger) indexLessThanIndex: idx | 返回集合中小于 idx 的最接近的索引，如果没有小于 idx 的索引则返回 NSNotFound（另请参见 indexLessThanOrEqualToIndex:、indexGreaterThanIndex: 和 indexGreaterThanOrEqualToIndex:）。 |
| -(NSUInteger) lastIndex | 返回集合中的最后一个索引，如果集合为空则返回 NSNotFound。 |
| -(NSIndexSet *) indexesPassingTest: (BOOL (^) (NSUInteger idx, BOOL *stop) block | 块应用于集合中的每个元素。返回 YES 可将 idx 添加到生成的 NSIndexSet 中，否则返回 NO。将 stop 指向的变量设置为 YES 以结束处理。 |

## 练习

- 1. 在文档中查找 NSDate 类。然后向 NSDate 添加一个名为 ElapsedDays 的新类别。在该新类别中，根据以下方法声明添加一个方法：
  - 单击此处查看代码图片
  - `-(unsigned long) elapsedDays: (NSDate *) theDate;`
  - 让新方法返回接收器与方法参数之间经过的天数。编写一个测试程序来测试你的新方法。

- 2. 修改本章为 AddressBook 类开发的 lookup: 方法，以便可以对名称进行部分匹配。消息表达式 [myBook lookup: @"steve"] 应该匹配名称中任何位置包含字符串 steve 的条目。

- 3. 使用练习 2 的结果，修改 lookup: 方法以在通讯录中搜索所有匹配项。让该方法返回所有匹配地址卡的数组，如果没有匹配项则返回 nil。（注意，本章末尾展示的示例返回 NSIndexSet 结果，但我们这里想要一个 AddressCard 数组。）

- 4. 向 AddressCard 类添加你选择的新字段。一些建议是将名称字段分为名和姓字段，并添加地址（也许包含单独的 state，

- 5. 完成练习 4 后，修改练习 3 中的 `lookup:` 方法，以搜索地址卡的所有字段。你能想到一种设计 `AddressCard` 和 `AddressBook` 类的方法吗，使得后者不必了解前者中存储的所有字段？

- 6. 向 `AddressBook` 类添加 `removeName:` 方法，根据以下方法声明从通讯录中删除某人：

  单击此处查看代码图片

  `-(BOOL) removeName: (NSString *) theName;`

  使用练习 3 中开发的 `lookup:` 方法。如果未找到名称或存在多个条目，则让该方法返回 NO。如果人员成功删除，则让它返回 YES。

- 7. 使用第一部分“Objective-C 语言”中定义的 `Fraction` 类，设置一个带有一些任意值的分数数组。按照文中描述为你的 `Fraction` 类添加一个 description 方法。然后使用三种不同的技术显示分数的值：1) 普通 for 循环，2) 快速枚举，最后，3) 仅使用 %@。

- 8. 使用第一部分中定义的 `Fraction` 类，设置一个带有任意值的可变分数数组。然后使用 `NSMutableArray` 类的 `sortUsingSelector:` 方法对数组进行排序。向 `Fraction` 类添加一个 `Comparison` 类别，并在该类别中实现你的比较方法。

- 9. 定义三个新类，分别名为 `Song`、`Playlist` 和 `MusicCollection`。`Song` 对象将包含特定歌曲的信息，例如其标题、艺术家、专辑和播放时间。`Playlist` 对象将包含播放列表的名称和一组歌曲。`MusicCollection` 对象将包含一组播放列表，包括一个名为 `library` 的特殊主播放列表，其中包含集合中的每首歌曲。定义这三个类并编写方法来完成以下操作：

  创建一个 `Song` 对象并设置其信息。

  创建一个 `Playlist` 对象，并向播放列表添加歌曲和从中删除歌曲。如果新歌曲尚未存在，则应将其添加到主播放列表。确保如果从主播放列表中删除一首歌曲，则它也会从音乐集合中的所有播放列表中删除。

  创建一个 `MusicCollection` 对象，并向集合中添加播放列表和从中删除播放列表。

  搜索并显示任何歌曲、任何播放列表或整个音乐集合的信息。





## Note

这可能是全文中最具指导意义的练习，但并不容易！图 15.6 显示了名为 myMusic 的示例 MusicCollection 可能的样子。它包含三个播放列表，其中包括主播放列表库。库中包含五首歌曲。playlist1 包含两首歌曲，playlist2 包含一首。以下是一些提示：充分利用 NSMutableArray 类，在每个新播放列表中仅存储歌曲的引用（而非副本）。（使用 addObject: 方法来实现。）

![](img/5c938370611bc26a999128688b854a97_362_0.png)

### Figure 15.6 Example music collection data structures

- 10. 编写一个程序，接受一个包含 NSNumber 对象的 NSArray（其中每个 NSNumber 表示一个整数），并生成一个频率图表，列出每个整数及其在数组中出现的次数。使用 NSCountedSet 对象来构建频率计数。

- 11. 当使用 addCard: 方法将地址卡添加到地址簿时，谁拥有该地址卡？该卡上的任何信息以后是否可以更改，从而影响地址簿中存储的卡片？你能想到一种更安全的方法来实现 addCard: 方法吗？

# 16. Working with Files

Foundation 框架使你能够访问文件系统，以便对文件和目录执行基本操作。这由 `NSFileManager` 提供，其方法包括以下功能：

- 创建新文件
- 从现有文件读取
- 将数据写入文件
- 重命名文件
- 删除（删除）文件
- 测试文件是否存在
- 确定文件的大小以及其他属性
- 制作文件副本
- 测试两个文件以查看其内容是否相等

许多这些操作也可以在目录上执行。例如，你可以创建目录、读取其内容或删除它。另一个功能是能够 `link` 文件。也就是说，能够让同一文件以两个不同的名称存在，甚至可能位于不同的目录中。

要打开文件并对文件执行多个读写操作，你使用 `NSFileHandle` 提供的方法。此类中的方法使你能够：

- 打开文件以进行读取、写入或更新（读取和写入）
- 定位到文件中的指定位置
- 从文件读取或向文件写入指定数量的字节

`NSFileHandle` 提供的方法也可以应用于设备或套接字。但是，本章我们仅专注于处理普通文件。

`NSURL` 类允许你在应用程序中处理 URL。我们通过一个简单的示例来了解此类，该示例展示了如何从 Internet 读取数据。

`NSBundle` 类提供方法，允许你处理你的 *应用程序包*。这包括搜索包中特定资源的能力（例如，所有 JPEG 图像）。我们将在本章末尾简要介绍此类。

### Managing Files and Directories: `NSFileManager`

`NSFileManager` 使用文件的 *路径名* 唯一标识文件或目录。路径名是一个 `NSString` 对象，可以是相对路径名或全路径名。*相对路径名* 是相对于当前目录的路径名。因此，文件名 `copy1.m` 表示当前目录中的文件 `copy1.m`。斜杠字符分隔路径中的目录列表。文件名 `ch16/copy1.m` 也是一个相对路径名，标识存储在目录 `ch16` 中的文件 `copy1.m`，该目录包含在当前目录中。

全路径名，也称为 *绝对路径名*，以开头的 `/` 开头。斜杠实际上是一个目录，称为 *根目录*。在我的 Mac 上，我主目录的全路径名是 `/Users/stevekochan`。此路径名指定三个目录：`/`（根目录）、Users 和 stevekochan。

特殊波浪号字符 (~) 用作用户主目录的缩写。因此，~linda 是用户 linda 主目录的缩写，其路径可能是 /Users/linda/linda。单独的波浪号字符表示当前用户的主目录，这意味着路径名 ~/copy1.m 将引用存储在当前用户主目录中的文件 copy1.m。其他特殊的 UNIX 风格路径名字符，例如表示当前目录的 . 和表示父目录的 ..，应在被任何 Foundation 文件处理方法使用之前从路径名中删除。有多种路径实用程序可供你使用，我们将在本章后面讨论它们。

尽量避免将路径名硬编码到程序中。如你在本章中将看到的，有可用的方法和函数，使你能够获取当前目录、用户主目录以及可用于创建临时文件的目录的路径名。你应尽可能多地利用这些方法。你将在本章后面看到，Foundation 有一个用于获取特殊目录列表的函数，例如用户的 Documents 目录。此函数对于开发 OS X 和 iOS 应用程序很有用。

表 16.1 总结了一些用于处理文件的基本 NSFileManager 方法。在该表中，path、path1、path2、from 和 to 均为 NSString 对象；attr 是 NSDictionary 对象；err 是指向 NSError 对象的指针，你可以提供它以获取有关特定错误的更多信息。如果为 err 指定 NULL，将采用默认操作，对于返回 BOOL 的方法，如果操作成功则返回 YES，如果失败则返回 NO。本章不介绍此对象的用法。

| 方法 | 描述 |
| :--- | :--- |
| - (NSData *) contentsAtPath: path | 从文件读取数据 |
| - (BOOL) createFileAtPath: path contents: (NSData *) data attributes: attr | 将数据写入文件 |
| - (BOOL) removeItemAtPath: path error: err | 删除文件 |
| - (BOOL) moveItemAtPath: fromPath: toPath: to error: err | 重命名或移动文件（to 不能已存在） |
| - (BOOL) copyItemAtPath: fromPath: toPath: to error: err | 复制文件（to 不能已存在） |
| - (BOOL) contentsEqualAtPath: path1 andPath: path2 | 比较两个文件的内容 |
| - (BOOL) fileExistsAtPath: path | 测试文件是否存在 |
| - (BOOL) isReadableFileAtPath: path | 测试文件是否存在且可读 |
| - (BOOL) isWritableFileAtPath: path | 测试文件是否存在且可写 |
| - (NSDictionary *) attributesOfItemAtPath: path error: err | 获取文件属性 |
| - (BOOL) setAttributesOfItemAtPath: attr error: err | 更改文件属性 |

### Table 16.1 Common NSFileManager File Methods

每个文件方法都在通过向类发送 defaultManager 消息创建的 NSFileManager 对象上调用，如下所示：

单击此处查看代码图像

```
NSFileManager *fm;
...
fm = [NSFileManager defaultManager];
```

例如，要从当前目录删除名为 todolist 的文件，你首先像以前所示创建 NSFileManager 对象，然后调用 removeItemAtPath: 方法，如下所示：

单击此处查看代码图像

```
[fm removeItemAtPath: @"todolist" error: NULL];
```

你可以测试返回的结果，以确保文件删除成功：

单击此处查看代码图像

```
if ([fm removeItemAtPath: @"todolist" error: NULL] == NO) {
    NSLog (@"Couldn't remove file todolist");
    return 1;
}
```

属性字典使你能够指定（among other things）你正在创建的文件的权限，或获取或更改现有文件的信息。对于文件创建，如果为此参数指定 nil，则为文件设置默认权限。attributesOfItemAtPath: traverseLink: 方法返回包含指定文件属性的字典。traverseLink: 参数对于符号链接是 YES 或 NO。如果文件是符号链接且指定 YES，则返回链接目标文件的属性；如果指定 NO，则返回链接本身的属性。

对于预先存在的文件，属性字典包括文件所有者、大小、创建日期等信息。字典中的每个属性都可以根据其键提取，所有键均定义在 <Foundation/NSFileManager.h> 中。例如，NSFileSize 是文件大小的键。

程序 16.1 展示了文件的一些基本操作。此示例假设你在当前目录中有一个名为 testfile 的文件，包含以下三行文本：

单击此处查看代码图像

```
This is a test file with some data in it.
Here's another line of data.
And a third.
```

### Program 16.1

单击此处查看代码图像

```
// Basic File operations
// Assumes the existence of a file called "testfile"
// in the current directory

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    @autoreleasepool {
        NSString        *fName = @"testfile";
        NSFileManager   *fm;
        NSDictionary    *attr;

        // Need to create an instance of the file manager

        fm = [NSFileManager defaultManager];

        // Let's make sure our test file exists first

        if ([fm fileExistsAtPath: fName] == NO) {
            NSLog(@"File doesn't exist!");
            return 1;
        }

        //now let's make a copy

        if ([fm copyItemAtPath: fName toPath: @"newfile" error: NULL] == NO) {
            NSLog(@"File Copy failed!");
            return 2;
        }

        // Now let's test to see if the two files are equal
```



```
if ([fm contentsEqualAtPath: fName andPath: @"newfile"] == NO) {
    NSLog(@"Files are Not Equal!");
    return 3;
}

// Now let's rename the copy

if ([fm moveItemAtPath: @"newfile" toPath: @"newfile2"
    error: NULL] == NO) {
    NSLog(@"File rename Failed");
    return 4;
}

// get the size of the newfile2

if ((attr = [fm attributesOfItemAtPath: @"newfile2" error: NULL])
    == nil) {
    NSLog(@"Couldn't get file attributes!");
    return 5;
}

NSLog(@"File size is %llu bytes",
    [[attr objectForKey: NSFileSize] unsignedLongLongValue]);

// And finally, let's delete the original file

if ([fm removeItemAtPath: fName error: NULL] == NO) {
    NSLog(@"file removal failed");
    return 6;
}

NSLog(@"All operations were successful");

// Display the contents of the newly created file

NSLog(@"%@", [NSString stringWithContentsOfFile:
    @"newfile2" encoding:NSUTF8StringEncoding error:NULL]);

return 0;
}
```

### 程序 16.1 输出

点击此处查看代码图像

```
File size is 84 bytes
All operations were successful!

This is a test file with some data in it.
Here's another line of data.
And a third.
```

程序首先测试 `testfile` 是否存在。如果存在，它会复制该文件，然后测试两个文件是否相等。有经验的 UNIX 用户应注意，您不能通过为 `copyItemAtPath:toPath:error:` 和 `moveItemAtPath:toPath:error:` 方法指定目标目录，就将文件移动或复制到某个目录中；必须显式指定该目录中的文件名。

### 注意

您可以通过选择“文件”、“新建”、“新文件”在 Xcode 中创建 `testfile`。在出现的左侧窗格中，突出显示“其他”，然后在右侧窗格中选择“空白”。将 **testfile** 作为文件名输入，并确保将其创建在与可执行文件相同的目录中。如果您难以找到该目录，请使用本节后面所述的 `currentDirectoryPath:` 方法。或者，您可以使用文件的完整路径名，例如 /Users/steve/testfile（将 steve 替换为您的用户名）。

`moveItemAtPath:toPath:` 方法可用于将文件从一个目录移动到另一个目录。（它也可用于移动整个目录。）如果两个路径引用同一目录中的文件（如我们的示例所示），其效果只是重命名文件。因此，在 [程序 16.1](#) 中，您使用此方法将文件 `newfile` 重命名为 `newfile2`。

如 [表 16.1](#) 所示，在执行复制、重命名或移动操作时，目标文件不能已存在。如果已存在，操作将失败。

`newfile2` 的大小是通过使用 `attributesOfItemAtPath:error:` 方法确定的。您需要测试以确保返回非 nil 字典，然后使用 `NSDictionary` 方法 `objectForKey:` 使用键 `NSFileSize` 从字典中获取文件的大小。然后显示来自字典的整数值。

程序使用 `removeItemAtPath:error:` 方法删除原始文件 `testfile`。

最后，`NSString` 的 `stringWithContentsOfFile:encoding:error:` 方法用于将文件 `newfile2` 的内容读入 `string` 对象，然后将其作为参数传递给 `NSLog` 以进行显示。编码参数指定文件中字符数据的表示方式。此参数的可用选项定义在头文件 `NSString.h` 中。`NSUTF8StringEncoding` 可用于指定包含普通 UTF8 ASCII 字符的文件。

[程序 16.1](#) 中的每个文件操作都会测试是否成功。如果任何操作失败，将使用 `NSLog` 记录错误，并且程序通过返回非零退出状态退出。每个非零值（按惯例表示程序失败）均基于错误类型而唯一。如果您编写命令行工具，这是一种有用的技术，因为另一个程序可以测试返回值，例如从 shell 脚本中。

## 使用 `NSData` 类

使用文件时，您通常需要将数据读入临时存储区，这通常称为 *缓冲区*。在为后续输出到文件收集数据时，也会使用存储区。Foundation 的 `NSData` 类提供了一种简单的方法来设置缓冲区、将文件内容读入其中，或将缓冲区的内容写入文件。而且，以防您好奇，对于 32 位应用程序，`NSData` 缓冲区最多可存储 2GB。对于 64 位应用程序，它最多可容纳 8EB（即艾字节）或 80 亿千兆字节的数据！如您所料，您可以定义不可变（`NSData`）或可变（`NSMutableData`）存储区。我们将在本章及后续章节中介绍此类中的方法。

程序 16.2 演示了将文件内容轻松读入内存缓冲区是多么容易。

该程序读取文件 newfile2 的内容，并将其写入名为 newfile3 的新文件。从某种意义上说，它实现了文件复制操作，但不如 `copyItemAtPath:toPath:error:` 方法那样直接。

### 程序 16.2

点击此处查看代码图像

```
// Make a copy of a file
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSFileManager    *fm;
        NSData           *fileData;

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
            NSLog (@"Couldn't create the copy!");
            return 2;
        }

        NSLog (@"File copy was successful!");

        return 0;
    }
}
```

### 程序 16.2 输出

文件复制成功！

`contentsAtPath:` 方法只需接受一个路径名，即将指定文件的内容读入其创建的存储区，并将存储区对象作为结果返回；如果读取失败（例如，文件不存在或您无法读取它），则返回 nil。

`createFileAtPath:contents:attributes:` 方法使用指定属性创建文件（如果为 `attributes` 参数提供 nil，则使用默认值）。然后将指定 `NSData` 对象的内容写入文件。在我们的示例中，此数据区包含先前读取的文件的内容。

## 使用目录

表 16.2 总结了 `NSFileManager` 提供的一些用于处理目录的方法。其中许多方法与普通文件的方法相同，如表 16.1 所示。

| 方法 | 描述 |
| :--- | :--- |
| - (NSString *) currentDirectoryPath | 获取当前目录 |
| - (BOOL) changeCurrentDirectoryPath: path | 更改当前目录 |
| - (BOOL) copyItemAtPath: from toPath: to error: err | 复制目录结构（目标不能预先存在） |
| - (BOOL) createDirectoryAtPath: path withIntermediateDirectories: (BOOL) flag attributes: attr | 创建新目录 |
| - (BOOL) fileExistsAtPath: path isDirectory: (BOOL *) flag | 测试文件是否存在且是否为目录（YES/NO 结果存储在 flag 中） |
| - (NSArray *) contentsOfDirectoryAtPath: path error: err | 列出目录的内容 |
| - (NSDirectoryEnumerator *) enumeratorAtPath: path | 枚举目录的内容 |
| - (BOOL) removeItemAtPath: path error: err | 删除空目录 |
| - (BOOL) moveItemAtPath: from toPath: to error: err | 重命名或移动目录（目标不能预先存在） |

### 表 16.2 常用的 `NSFileManager` 目录方法

程序 16.3 演示了目录的基本操作。

### 程序 16.3

点击此处查看代码图像

```
// Some basic directory operations

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString     *dirName = @"testdir";
        NSString     *path;
        NSFileManager *fm;

        // Need to create an instance of the file manager
        fm = [NSFileManager defaultManager];

        // Get current directory
        path = [fm currentDirectoryPath];
        NSLog (@"Current directory path is %@", path);

        // Create a new directory
        if ([fm createDirectoryAtPath: dirName withIntermediateDirectories: YES
                             attributes: nil error: NULL] == NO) {
            NSLog (@"Couldn't create directory!");
            return 1;
        }

        // Rename the new directory
        if ([fm moveItemAtPath: dirName toPath: @"newdir" error: NULL] == NO) {
            NSLog (@"Directory rename failed!");
            return 2;
        }

        // Change directory into the new directory
        if ([fm changeCurrentDirectoryPath: @"newdir"] == NO) {
            NSLog (@"Change directory failed!");
            return 3;
        }

        // Now get and display current working directory
        path = [fm currentDirectoryPath];
        NSLog (@"Current directory path is %@", path);

        NSLog (@"All operations were successful!");
    }
    return 0;
}
```

### 程序 16.3 输出

点击此处查看代码图像

```
Current directory path is /Users/stevekochans/progs/ch16
Current directory path is /Users/stevekochans/progs/ch16/newdir
All operations were successful!
```

程序 16.3 相对自解释。首先获取当前目录路径，用于



### Note

输出显示了我在使用终端运行程序时当前目录的情况。如果我使用 Xcode 运行此程序，我的当前目录为：/Users/steve_kochan/Library/Developer/Xcode/DerivedData/prog2-cnoljvycenoopiddzwoyraybqlza/Build/Products/Debug。您的当前目录路径将与我的以及输出中显示的不同。在 iOS 设备上，您的程序运行在所谓的沙盒中，其中对文件的访问受到限制。如果在这样的设备上运行此程序，您会看到当前目录显示为 /。这是在沙盒中运行的应用程序的根文件夹，而不是整个 iOS 设备文件系统的根目录。

接下来，在当前目录中创建一个名为 testdir 的新目录。程序随后使用 moveItemAtPath:toPath:error: 方法将新目录从 testdir 重命名为 newdir。请记住，此方法也可用于将整个目录结构（即包括其内容）从文件系统的一个位置移动到另一个位置。

重命名新目录后，程序使用 changeCurrentDirectoryPath: 方法将该新目录设为当前目录。随后会显示当前目录路径以验证更改是否成功。

## Enumerating the Contents of a Directory

有时您需要获取目录内容的列表。此枚举过程可以使用 enumeratorAtPath: 或 contentsOfDirectoryAtPath:error: 方法来完成。在前一种情况下，指定目录中的每个文件都会逐个枚举，并且默认情况下，如果其中某个文件是目录，则其内容也会被递归枚举。在此过程中，您可以通过向枚举对象发送 skipDescendents 消息来动态阻止此递归，以便其内容不会被枚举。

在 contentsOfDirectoryAtPath:error: 的情况下，指定目录的内容会被枚举，并且文件列表会以数组形式由该方法返回。如果目录中包含的任何文件本身是目录，则其内容不会由此方法递归枚举。

程序 16.4 展示了如何在您的程序中使用任一这些方法。

## Program 16.4

![](img/5c938370611bc26a999128688b854a97_372_0.png)

```
// Enumerate the contents of a directory
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString    *path;
        NSFileManager    *fm;
        NSDirectoryEnumerator    *dirEnum;
        NSArray    *dirArray;

// Need to create an instance of the file manager

fm = [NSFileManager defaultManager];

// Get current working directory path

path = [fm currentDirectoryPath];

// Enumerate the directory

dirEnum = [fm enumeratorAtPath: path];

NSLog (@"Contents of %@", path);

while ( (path = [dirEnum nextObject]) != nil)
    NSLog (@"%@", path);

// Another way to enumerate a directory

dirArray = [fm contentsOfDirectoryAtPath:
    [fm currentDirectoryPath] error: NULL];

NSLog (@"Contents using contentsOfDirectoryAtPath:error:");

for ( path in dirArray )
    NSLog (@"%@", path);

return 0;
}
```

## Program 16.4 Output

点击此处查看代码图像

```
Contents of /Users/stevekochan/mysrc/ch16:
a.out
dir1.m
dir2.m
file1.m
newdir
newdir/file1.m
newdir/output
path1.m
testfile
```

```
Contents using contentsOfDirectoryAtPath:error:
a.out
dir1.m
dir2.m
file1.m
newdir
path1.m
testfile
```

### Note

在您的系统上，输出将与所示不同。

让我们仔细看看以下代码序列：

点击此处查看代码图像

```
dirEnum = [fm enumeratorAtPath: path];
NSLog (@"Contents of %@", path);
while ((path = [dirEnum nextObject]) != nil)
    NSLog (@"%@", path);
```

您通过向文件管理器对象（在此例中为 fm）发送 enumeratorAtPath: 消息来开始枚举目录。由 enumeratorAtPath: 方法返回一个 NSDirectoryEnumerator 对象，并将其存储在 dirEnum 中。现在，每次您向该对象发送 nextObject 消息时，都会返回您正在枚举的目录中下一个文件的路径。当没有更多文件可枚举时，会返回 nil。

您可以从程序 16.4 的输出中看到两种枚举技术之间的区别。enumeratorAtPath: 方法列出 newdir 目录的内容，而 contentsOfDirectoryAtPath:error: 则不列出。如果 newdir 包含子目录，它们也会被 enumeratorAtPath: 枚举。

如前所述，在程序 16.4 的 while 循环执行期间，您可以通过对代码进行以下更改来阻止枚举任何子目录：

点击此处查看代码图像

```
while ((path = [dirEnum nextObject]) != nil) {
    NSLog (@"%@", path);
    [fm fileExistsAtPath: path isDirectory: &flag];
    if (flag == YES)
        [dirEnum skipDescendents];
}
```

这里 flag 是一个 BOOL 变量。如果指定路径是目录，fileExistsAtPath: 会在 flag 中存储 YES；否则，它会存储 NO。

顺便提醒一下，您可以使用这一条 NSLog 调用来显示 dirArray 的全部内容

```
NSLog (@"%@", dirArray);
```

而不是像程序中那样使用快速枚举。

## Working with Paths: NSPathUtilities.h

NSPathUtilities.h 包含函数和 NSString 的分类扩展，以便您操作路径名。您应尽可能使用这些内容，以使您的程序更不依赖于文件系统的结构以及特定文件和目录的位置。

程序 16.5 展示了如何使用 NSPathUtilities.h 提供的几个函数和方法。

## Program 16.5

点击此处查看代码图像

```
// Some basic path operations

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString         *fName = @"path.m";
        NSFileManager    *fm;
        NSString         *path, *tempdir, *extension, *homedir, *fullpath;
        NSArray          *components;

        fm = [NSFileManager defaultManager];

        // Get the temporary working directory
        tempdir = NSTemporaryDirectory ();

        NSLog (@"Temporary Directory is %@", tempdir);

        // Extract the base directory from current directory
        path = [fm currentDirectoryPath];
        NSLog (@"Base dir is %@", [path lastPathComponent]);

        // Create a full path to the file fName in current directory
        fullpath = [path stringByAppendingPathComponent: fName];
        NSLog (@"fullpath is %@", fName, fullpath);

        // Get the filename extension
        extension = [fullpath pathExtension];
        NSLog (@"extension for %@ is %@", fullpath, extension);

        // Get user's home directory
        homedir = NSHomeDirectory ();
        NSLog (@"Your home directory is %@", homedir);

        // Divide a path into its components
        components = [homedir pathComponents];

        for ( path in components )
            NSLog (@"%@", path);
    }
    return 0;
}
```

## Program 16.5 Output

点击此处查看代码图像

```
Temporary Directory is /var/folders/HT/HTyGLvSNHtUNb6NrMuo7QE+++TI/-Tmp-/
Base dir is examples
full path to path.m is /Users/stevekochan/progs/examples/path.m
extension for /Users/stevekochan/progs/examples/path.m is m
Your home directory is /Users/stevekochan
/
Users
stevekochan
```

### Note

在您的系统上，输出将与所示不同。

函数 NSTemporaryDirectory 返回系统上可用于创建临时文件的目录的路径名。如果在此目录中创建临时文件，请务必在使用完后将其删除。此外，请确保您的文件名是唯一的，特别是如果同一时间可能运行多个应用程序实例。（参见本章末尾的练习 5。）如果多个登录到您系统的用户正在运行同一应用程序，这很容易发生。请注意，临时文件就是临时文件。如果您在使用完后不删除它们，系统会在某个时刻为您删除它们。但是，您不应该依赖这一点，而应该自己删除它们。

lastPathComponent 方法提取路径中的最后一个文件。当您拥有绝对路径名并且只想从中获取基本文件名时，这很有用。

stringByAppendingPathComponent: 方法用于将文件名附加到路径末尾。如果指定为接收者的路径名不以斜杠结尾，该方法会在路径名中插入一个斜杠，以将其与附加的文件名分开。通过将 currentDirectoryPath 方法与 stringByAppendingPathComponent: 方法相结合，您可以创建当前目录中文件的完整路径名。程序 16.5 展示了这种技术。

pathExtension 方法提供所给路径名的文件扩展名。在示例中，文件 path.m 的扩展名是 m，由该方法返回。如果文件没有扩展名，该方法只是返回一个空字符串。

NSHomeDirectory 函数返回当前用户的主目录。您可以改用 NSHomeDirectoryForUser 函数来获取任何特定用户的主目录，将用户名作为参数提供给该函数。

pathComponents 方法返回一个数组，包含指定路径的每个组件。程序 16.5 遍历返回数组的每个元素，并在输出的单独行上显示每个路径组件。

## Common Methods for Working with Paths

表 16.3 总结了许多用于处理路径的常用方法。在此表中，components 是一个包含路径中每个组件的字符串对象的 NSArray 对象；path 是一个指定文件路径的字符串对象；ext 是一个指示路径扩展名的字符串对象（例如 @"mp4"）。





## 表 16.3 常见路径实用方法

| 方法 | 描述 |
|---|---|
| + (NSString *) pathWithComponents: components | 从 components 中的元素构建有效路径 |
| - (NSArray *) pathComponents | 将路径解构为其组成部分 |
| - (NSString *) lastPathComponent | 提取路径中的最后一个组件 |
| - (NSString *) pathExtension | 从路径中最后一个组件提取扩展名 |
| - (NSString *) stringByAppendingPathComponent: path | 将 path 添加到现有路径的末尾 |
| - (NSString *) stringByAppendingPathExtension: ext | 将指定扩展名添加到路径中最后一个组件 |
| - (NSString *) stringByDeletingLastPathComponent | 删除最后一个路径组件 |
| - (NSString *) stringByDeletingPathExtension | 从最后一个路径组件中删除扩展名 |
| - (NSString *) stringByExpandingTildeInPath | 将路径中的波浪号扩展为用户主目录 (~) 或指定用户的主目录 (~user) |
| - (NSString *) stringByResolvingSymlinksInPath | 尝试解析路径中的符号链接 |
| - (NSString *) stringByStandardizingPath | 通过尝试解析 ~、.. (父目录)、. (当前目录) 和符号链接来标准化路径 |

表 16.4 列出了可用于获取用户、其主目录以及用于存储临时文件的目录信息的 *函数*。

## 表 16.4 常见路径实用函数

| 函数 | 描述 |
| :--- | :--- |
| `NSString *NSUserName (void)` | 返回当前用户的登录名 |
| `NSString *NSFullUserName (void)` | 返回当前用户的全名 |
| `NSString *NSHomeDirectory (void)` | 返回当前用户主目录的路径 |
| `NSString *NSHomeDirectoryForUser (NSString *user)` | 返回用户的主目录 |
| `NSString *NSTemporaryDirectory (void)` | 返回可用于创建临时文件的目录路径 |

你可能还想查看 Foundation 函数 NSSearchPathForDirectoriesInDomains，你可以使用它来定位系统或设备上的特殊目录，例如应用程序和文稿目录。例如，以下定义了一个名为 saveFilePath 的方法，它返回文稿目录中名为 saveFile 的文件的路径。如果你想将应用程序中的一些数据保存到文件中，可以使用这样的方法：

单击此处查看代码图片

```objc
- (NSString *) saveFilePath
{
    NSArray *dirList = NSSearchPathForDirectoriesInDomains
    (NSDocumentDirectory, NSUserDomainMask, YES);
    NSString *docDir = dirList[0];
    return [docDir stringByAppendingPathComponent: @"saveFile"];
}
```

## 注意

你可以使用 Documents 目录来存储在应用程序多次运行之间保留的数据。每个 iOS 应用程序都有自己的 Documents 目录，可以向其中写入数据。NSSearchPathForDirectoriesInDomains 函数的第一个参数指定你想要定位其路径的目录。你在应用程序中可能还想使用的另一个目录是 Caches。你也可以使用该目录来存储数据。从 iOS 5 开始，Apple 鼓励开发者将持久数据存储在云中。有关常用 iOS 目录的列表，请参见表 16.5。

## 表 16.5 常用 iOS 目录

| 目录 | 用途 |
|---|---|
| Documents (NSDocumentDirectory) | 用于编写应用程序特定数据文件的目录。在 iOS 下在此处写入的文件可以共享并从 iTunes 访问。此处存储的文件会自动备份到 iCloud。 |
| Library/Caches (NSCachesDirectory) | 用于编写应用程序特定支持文件以在应用程序启动之间持久保存的目录。在此目录中创建的文件不会被 iTunes 备份。 |
| tmp (使用 NSTemporaryDirectory()) | 用于编写可在应用程序终止后删除的临时文件的目录。当不再需要时，应从该目录中删除文件。 |
| Library/Preferences | 此目录包含应用程序特定的偏好设置文件。偏好设置文件使用 NSUserDefaults 类创建、读取和修改。 |

该函数的第二个参数可以是多个值之一，用于指定要列出的目录，例如用户的（如示例所示）、系统的或所有目录。最后一个参数指定是否在路径中扩展 ~ 字符。

NSSearchPathForDirectoriesInDomains 返回路径数组。如果你只是查找用户目录，数组将包含单个元素，并可根据第二个参数指定的值包含多个元素。

> **注意**
> 
> 编写 iOS 应用程序时，NSSearchPathForDirectoriesInDomains 函数的第二个参数应为 NSUserDomainMask，并且你应期望得到一个包含单个路径的数组作为返回值。

## 复制文件和使用 NSProcessInfo 类

程序 16.6 说明了一个命令行工具，用于实现简单的文件复制操作。此命令的用法如下：

```
copy from-file to-file
```

与 NSFileManager 的 copyPath:toPath:handler: 方法不同，你的命令行工具允许 to-file 为目录名。在这种情况下，文件会以 from-file 的名称复制到 to-file 目录中。同样不同于该方法，如果 to-file 已存在，则允许覆盖其内容。这更符合标准 UNIX 复制命令 cp。

你可以通过使用 main 的 argc 和 argv 参数从命令行获取文件名。这两个参数分别填充命令行上的参数类型数量（包括命令名）和指向 C 样式字符串数组的指针。

与其处理 C 字符串（使用 argv 时必须这样做），不如改用一个名为 NSProcessInfo 的 Foundation 类。NSProcessInfo 包含允许你设置和检索有关正在运行的应用程序（即你的进程）的各种信息的方法。表 16.6 总结了这些方法。

## 表 16.6 NSProcessInfo 方法

| 方法 | 描述 |
| :--- | :--- |
| `+(NSProcessInfo *) processInfo` | 返回有关当前进程的信息。 |
| `-(NSArray *) arguments` | 将当前进程的参数作为 `NSString` 对象数组返回。 |
| `-(NSDictionary *) environment` | 返回表示当前环境变量（如 `PATH` 和 `HOME`）及其值的变量/值对字典。 |
| `-(int) processIdentifier` | 返回进程标识符，这是操作系统分配给每个正在运行的进程的唯一编号。 |
| `-(NSString *) processName` | 返回当前执行进程的名称。 |
| `-(NSString *) globallyUniqueString` | 每次调用时返回不同的唯一字符串。这可用于生成唯一的临时文件名（参见练习 5）。 |
| `-(NSString *) hostName` | 返回主机系统的名称（在我的 OS X 系统上返回 Steve-Kochans-Computer.local）。 |
| `-(NSUInteger) operatingSystem` | 返回指示操作系统的数字（在我的 Mac 上返回值 5）。 |
| `-(NSString *) operatingSystemName` | 返回操作系统的名称（在我的 Mac 上返回常量 `NSMACHOperatingSystem`，可能的返回值在 `NSProcessInfo.h` 中定义）。 |
| `-(NSString *) operatingSystemVersionString` | 返回操作系统的当前版本（在我的 Mac OS X 系统上返回 Version 10.6.7 (Build 10J869)）。 |
| `-(void) setProcessName: (NSString *) name` | 将当前进程的名称设置为 `name`。应谨慎使用，因为可以对你的进程名称做出一些假设（例如，由用户默认设置）。 |

单击此处查看代码图片

// Implement a basic copy utility

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
@autoreleasepool {
NSFileManager *fm;
NSString *source, *dest;
BOOL isDir;
NSProcessInfo *proc = [NSProcessInfo processInfo];
NSArray *args = [proc arguments];

fm = [NSFileManager defaultManager];

// Check for two arguments on the command line
if ([args count] != 3) {
NSLog (@"Usage: %@ src dest", [proc processName]);
return 1;
}

source = args[1];
dest = args[2];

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
}
}
```



return 3;
}
NSLog (@"Copy of %@ to %@ succeeded!", source, dest);
}
return 0;
}

## 程序 16.6 输出

点击此处查看代码图像

```
$ ls -1             see what files we have
total 96
-rwxr-xr-x  1 stevekoc  staff  19956 Jul 24 14:33 copy
-rw-r--r--  1 stevekoc  staff  1484  Jul 24 14:32 copy.m
-rw-r--r-- 1 stevekoc  staff  1403 Jul 24 14:00 file1.m
drwxr-xr-x  2 stevekoc  staff    68  Jul 24 14:40 newdir
-rw-r--r-- 1 stevekoc  staff  1567 Jul 24 14:12 path1.m
-rw-r--r-- 1 stevekoc  staff    84  Jul 24 13:22 testfile
$ copy              try with no args
Usage: copy src dest
$ copy foo foo2
Can't read foo
Can't copy foo
$ copy copy.m backup.m
Copy of copy.m to backup.m succeeded!
$ diff copy.m backup.m   compare the files
$ copy copy.m newdir     try copy into directory
Copy of copy.m to newdir/copy.m succeeded!
$ ls -l newdir
total 8
-rwxr-xr-x  1 stevekoc  staff  1484 Jul 24 14:44 copy.m
$
```

## 注意

显示的输出将因系统而异，这取决于你在运行此程序时当前目录中存储的文件。

NSProcessInfo 的 arguments 方法返回一组字符串对象。数组的第一个元素是进程的名称，其余元素包含在命令行中输入的参数。

首先检查命令行中是否输入了两个参数。这是通过测试从 arguments 方法返回的数组 args 的大小来完成的。如果此测试成功，程序将从 args 数组中提取源文件名和目标文件名，并分别将其值赋给 source 和 dest。

接下来，程序检查源文件是否可读，如果不可读，则发出错误消息并退出。

语句

点击此处查看代码图像

```
[fm fileExistsAtPath: dest isDirectory: &isDir];
```

检查由 dest 指定的文件是否为目录。如前面所见，答案（YES 或 NO）存储在变量 isDir 中。

如果 dest 是目录，则要将源文件名的最后一个路径组件追加到目录名称的末尾。为此，请使用路径实用方法 stringByAppendingPathComponent:。因此，如果 source 的值为字符串 ch16/copy1.m，dest 的值为 /Users/stevekochan/progs，且后者是目录，则将 dest 的值更改为 /Users/stevekochan/progs/copy1.m。

copyPath:ToPath:handler: 方法不允许覆盖文件。因此，为避免出错，程序首先尝试使用 removeFileAtPath:handler: 方法删除目标文件。此方法是否成功并不重要，因为如果目标文件不存在，它无论如何都会失败。

当程序运行到末尾时，可以假设一切顺利，并发出相应消息。

## 基本文件操作：NSFileHandle

NSFileHandle 提供的方法使你能够更紧密地处理文件。在本章开头，我们列出了可以使用这些方法执行的一些操作。

通常，处理文件时请遵循以下三个步骤：

- 1. 打开文件并获取 NSFileHandle 对象，以便在后续 I/O 操作中引用该文件。
- 2. 在打开的文件上执行 I/O 操作。
- 3. 关闭文件。

表 16.7 总结了一些常用的 NSFileHandle 方法。在此表中，fh 是 NSFileHandle 对象，data 是 NSData 对象，path 是 NSString 对象，offset 是 unsigned long long。

| 方法 | 描述 |
|---|---|
| +(id) fileHandleForReadingAtPath: path | 以只读方式打开文件 |
| +(id) fileHandleForWritingAtPath: path | 以写入方式打开文件 |
| +(id) fileHandleForUpdatingAtPath: path | 以更新方式打开文件（读取和写入） |
| -(NSData *) availableData | 返回可从设备或通道读取的数据 |
| -(NSData *) readDataToEndOfFile | 读取文件剩余数据直到文件末尾（最多 UINT_MAX 字节） |
| -(NSData *) readDataOfLength: (NSUInteger) bytes | 从文件读取指定数量的字节 |
| -(void) writeData: data | 将数据写入文件 |
| -(unsigned long long) offsetInFile | 获取当前文件偏移量 |
| -(void) seekToFileOffset: offset | 设置当前文件偏移量 |
| -(unsigned long long) seekToEndOfFile | 将当前文件偏移量定位到文件末尾 |
| -(void) truncateFileAtOffset: offset | 将文件大小设置为 offset 字节（如有需要则填充） |
| -(void) closeFile | 关闭文件 |

## 表 16.7 常用 NSFileHandle 方法

此处未显示用于获取标准输入、标准输出、标准错误和空设备 NSFileHandle 的方法。这些方法的形式为 fileHandleWithDevice，其中 Device 可以是 StandardInput、StandardOutput、StandardError 或 NullDevice。此处也未显示用于在后台（即异步）读取和写入数据的方法。

请注意，NSFileHandle 类不提供创建文件的功能。这必须使用已描述过的 NSFileManager 方法来完成。因此，fileHandleForWritingAtPath: 和 fileHandleForUpdatingAtPath: 都假设文件存在，如果不存在则返回 nil。在这两种情况下，文件偏移量都设置为文件开头，因此写入（或更新模式下的读取）从文件开始处进行。此外，如果你习惯于在 UNIX 下编程，则知道以写入方式打开文件不会截断文件。如果你有此意图，则需要自行执行此操作。

程序 16.7 打开你在本章开头创建的原始 testfile 文件，读取其内容，并将其复制到名为 testout 的文件中。

```
// Some basic file handle operations
// Assumes the existence of a file called "testfile"
// in the current working directory

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSFileHandle     *inFile, *outFile;
        NSData           *buffer;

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

        NSLog (@"%@", [NSString stringWithContentsOfFile: @"testout"
                                  encoding: NSUTF8StringEncoding error: NULL]);
    }

    return 0;
}
```

## 程序 16.7 输出

点击此处查看代码图像

```
This is a test file with some data in it.
Here's another line of data.
And a third.
```

readDataToEndOfFile: 方法一次最多读取 UINT_MAX 字节的数据，该值在 <limits.h> 中定义，等于 0xFFFFFFFF。这对于你需要编写的任何应用程序来说都足够大。你还可以将操作分解为执行较小大小的读取和写入。你甚至可以设置一个循环，使用 readDataOfLength: 方法一次在文件之间传输一个缓冲区的字节。例如，你的缓冲区大小可能是 8,192（8KB）或 131,072（128KB）字节。通常使用 2 的幂，因为底层操作系统通常以此类大小的数据块执行其 I/O 操作。你可能希望在系统上尝试不同的值，以查看哪种效果最好。

如果读取方法在未读取任何数据的情况下到达文件末尾，则它返回一个空的 NSData 对象（即一个没有字节的缓冲区）。你可以对缓冲区应用 length 方法并测试其是否等于零，以查看文件中是否还有数据可读。

如果以更新方式打开文件，文件偏移量将设置为文件开头。你可以通过在文件中查找来更改该偏移量，然后在文件上执行读取或写入操作。因此，要查找到句柄为 databaseHandle 的文件中的第 10 个字节，可以编写以下消息表达式：

点击此处查看代码图像

```
[databaseHandle seekToFileOffset: 10];
```

相对文件定位是通过获取当前文件偏移量，然后对其进行加法或减法来完成的。因此，要跳过文件中的接下来的 128 个字节，请编写以下内容：

点击此处查看代码图像

```
[databaseHandle seekToFileOffset:
    [databaseHandle offsetInFile] + 128];
```

要在文件中向后移动相当于五个整数的位置，请编写以下内容：

点击此处查看代码图像

```
[databaseHandle seekToFileOffset:
    [databaseHandle offsetInFile] - 5 * sizeof (int)];
```

程序 16.8 将一个文件的内容追加到另一个文件。它通过以写入方式打开第二个文件，查找到文件末尾，然后将第一个文件的内容写入第二个文件来实现这一点。

## 程序 16.8

点击此处查看代码图像

```
// Append the file "fileA" to the end of "fileB"
```



```objective-c
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSFileHandle    *inFile, *outFile;
        NSData          *buffer;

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
        NSLog (@"%@", [NSString stringWithContentsOfFile: @"fileB"
                             encoding: NSUTF8StringEncoding error: NULL]);

        return 0;
    }
}
```

## 运行程序 16.8 之前 fileA 的内容：

点击此处查看代码图像

这是第一个文件中的第 1 行。
这是第一个文件中的第 2 行。

## 运行程序 16.8 之前 fileB 的内容：

点击此处查看代码图像

这是第二个文件中的第 1 行。
这是第二个文件中的第 2 行。

## 程序 16.8 输出

+   点击此处查看代码图像

```
Contents of fileB
This is line 1 in the second file.
This is line 2 in the second file.
This is line 1 in the first file.
This is line 2 in the first file.
```

你可以从输出中看到，第一个文件的内容已成功追加到第二个文件的末尾。顺便提一下，seekToEndOfFile 在执行查找操作后返回当前文件偏移量。我们选择忽略该值；如果需要，你可以利用该信息在程序中获取文件的大小。

## NSURL 类

NSURL 类为你在程序中处理 URL 地址提供了一种简便的方法。例如，给定一个指向互联网上某个文件的 HTTP 地址，你可以通过几次方法调用轻松读取该文件的内容。你会发现 Foundation 中有许多方法以 NSURL 对象作为参数。请记住，NSURL 对象并不是像 @"http://www.apple.com" 这样的字符串对象，但使用 URLWithString: 方法可以轻松地从字符串对象创建一个。
程序 16.9 展示了如何从 Web 地址读取 HTML 内容到程序中。

## 程序 16.9

+   点击此处查看代码图像

```
// Read the contents of a file stored at a URL

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    @autoreleasepool {
        NSURL *myURL = [NSURL URLWithString: @"http://classroomM.com"];

        NSString *myHomePage = [NSString stringWithContentsOfURL: myURL
                                 encoding: NSASCIIStringEncoding error: NULL];

        NSLog(@"%@", myHomePage);
    }
    return 0;
}
```

## 程序 16.9 部分输出

+   点击此处查看代码图像

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"><head>
<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />
<meta http-equiv="Content-Style-Type" content="text/css" />
<meta name="google-site-verification" content=
"J75blyb6mDQitZHDxWDphlbNC8RvuCoo0ZjJ8gzlj9yb8" />
<title>iPhone Online Course and iPhone Programming Training - Home</title>
...
```

你可以看到从互联网获取数据是多么容易。如果你有一个存储为属性列表并在 Web 地址上的字典，你也可以使用 `dictionaryWithContentsOfURL:` 方法读取它。或者，如果它是存储为属性列表的数组，则改用 `arrayWithContentsOfURL:` 方法。你可能还想了解 `dataWithContentsOfURL:` 方法，用于从 Web 地址读取任何类型的数据。

## NSBundle 类

当你创建一个应用程序时，系统会将与该应用程序关联的所有数据（其中包括图像、本地化字符串、图标等资源）存储到一个称为 _应用程序包_ 的包中。要从应用程序内部访问这些资源，你需要熟悉 NSBundle 类。

向应用程序添加图像或文本文件等资源非常简单：你只需将文件拖入 Xcode 左侧的面板中。出现提示时，你通常希望将资源复制到项目文件夹中，以便项目是完全自包含的。

下面是一条语句，用于返回存储在应用程序包中名为 `instructions.txt` 的文件的路径：

点击此处查看代码图像

```
NSString *txtFilePath = [[NSBundle mainBundle]
    pathForResource: @"instructions" ofType: @"txt"];
```

`mainBundle` 方法返回应用程序包所在的目录。你可以将此方法用于 OS X 或 iOS 应用程序。`pathForResource:ofType:` 方法在该目录中定位指定文件并返回该文件的路径。随后，你可以使用类似下面的语句将该文件的内容读入应用程序：

点击此处查看代码图像

```
NSString *instructions = [NSString stringWithContentsOfFile: txtFilePath
    encoding: NSUTF8StringEncoding error: NULL];
```

如果你想定位应用程序包的 images 目录中所有扩展名为 .jpg 的 JPEG 图像，可以像下面这样使用 `pathsForResourcesOfType:inDirectory:` 方法：

点击此处查看代码图像

```
NSArray *birds = [[NSBundle mainBundle] pathsForResourcesOfType:@"jpg"
    inDirectory: @"birdImages"];
```

该方法返回一个路径名数组。如果你的 JPEG 图像未存储在应用程序的子目录中，可以将 @"" 指定为 `inDirectory:` 参数的值。

NSBundle 类中还有更多你需要了解的方法。请查阅你的

## 练习

1. 修改在程序 16.6 中开发的复制程序，使其能够接受多个源文件并将其复制到一个目录中，类似于标准 UNIX cp 命令。因此，命令

点击此处查看代码图像

```
$ copy copy1.m file1.m file2.m progs
```

应将三个文件 copy1.m、file1.m 和 file2.m 复制到目录 progs 中。请确保在指定多个源文件时，最后一个参数确实是一个现有目录。

2. 编写一个名为 myfind 的命令行工具，它接受两个参数。第一个是开始搜索的起始目录，第二个是要定位的文件名。因此，命令行

点击此处查看代码图像

```
$ myfind /Users/proposal.doc
/Users/stevekochian/MyDocuments/proposals/proposal.doc
$
```

将从 /Users 开始搜索文件系统以定位文件 proposal.doc。如果找到该文件，则打印其完整路径（如所示）；如果未找到，则打印适当的消息。

3. 编写标准 UNIX 工具 basename 和 dirname 的自己的版本。

4. 使用 NSProcessInfo，编写一个程序以显示其每个 getter 方法返回的所有信息。

5. 鉴于本章中描述的 NSPathUtilities.h 函数 NSTemporaryDirectory 和 NSProcessInfo 方法 globallyUniqueString，向 NSString 添加一个名为 TempFiles 的类别，并在其中定义一个名为 temporaryFileName 的方法，该方法每次被调用时都返回一个不同且唯一的文件名。

6. 修改程序 16.7，使文件每次读取和写入 kBufSize 字节，其中 kBufSize 在程序开头定义。请务必在大文件（即大于 kBufSize 字节的文件）上测试该程序。

7. 打开一个文件，每次读取其内容 128 字节，并将其写入终端。使用 NSFileHandle 的 fileHandleWithStandardOutput 方法获取终端输出的句柄。

8. 一个字典存储为位于此 URL 的属性列表：http://bit.ly/aycNwd。编写一个程序来读取该字典的内容并显示其内容。该字典包含什么数据？





# 17. 内存管理与自动引用计数

回顾 `NSMutableArray` 类，它使你能够创建一个可以向其中添加对象并从中移除对象的数组。假设在程序执行开始时，你需要将文件内容读入数组。假设你想将新数组命名为 `myData`，并希望从以 _属性列表_ 形式存储的文件中初始化其内容（第 19 章“归档”中将详细介绍）。你可以使用 `NSArray` 的 `arrayWithContentsOfFile:` 方法通过单次方法调用来完成此操作，如下所示：

单击此处查看代码图像

```
NSArray *myData = [NSArray arrayWithContentsOfFile:@"database1"];
```

这将读取并解析文件，并将生成的元素存储到新创建的数组中，将数组的引用返回给你。该引用随后存储到变量 `myData` 中。

假设在处理 `myData` 中的数据后，你想从另一个文件读取数据并以类似方式处理其内容；你执行以下语句：

单击此处查看代码图像

```
myData = [NSArray arrayWithContentsOfFile:@"database2"];
```

在这里，变量 `myData` 被更改，因此它现在引用一个不同的数组，其内容来自第二个文件。但第一个数组发生了什么？你不再持有对它的引用。（当你覆盖 `myData` 时，你丢失了引用。）那么第一个数组中的所有元素呢？它们发生了什么？并且假设你需要重复这个从不同文件读取数据的过程数百次甚至数千次。那些不再被引用且因此不再被应用程序需要的数组对象及其元素会发生什么？这些对象可能仍然停留在内存中的某个位置，即使你不再使用它们。嗯，如果没有某种“清理”过程，内存将继续充满未引用的对象，可能会将你的应用程序推向崩溃边缘，届时它将 literally 没有可用内存来执行任何更多工作。

本章介绍了内存管理的概念，尽管层面相当高。内存管理的核心在于清理（回收）未使用的内存，以便其可以再次使用。如果一个对象不再被使用，让我们重用其内存。这听起来足够简单。然而，事情并非如此简单。有人必须弄清楚这个简单的事实。也就是说，有人——这个人可以是你、计算机，或两者兼有——必须能够以某种方式确定对象何时不再被使用，以及其占用的内存因此可以被回收。

已经开发出几种不同的内存管理策略来协助这些工作。其中两种是自动化方法；也就是说，计算机会跟踪对象并在必要时释放其内存。第三种方法是混合方法；系统会为你完成部分工作，但也要求你作为程序员，要勤勉并负责告诉系统对象何时不再被使用。

在 Xcode 4.2 发布之前，内存管理一直是令人苦恼的主题，这要求程序员具备大量的理解和前瞻性。程序员必须小心地在引用计数、retain、release 和 autorelease 的世界中导航，以生成明智地使用内存且不会在最不合时宜时崩溃的应用程序，这通常是由于试图引用一个在其寿命真正结束之前被意外销毁的对象所导致的。

随着 Xcode 4.2 中一项名为自动引用计数（Automatic Reference Counting，简称 ARC）的功能的发布，程序员不再需要考虑内存管理问题；一切都为你处理好了！你需要了解几个特殊情况（有关详细信息，我们恭敬地建议你参阅 Apple 的文档）。但总体而言，ARC 对 iOS 开发者来说真是天赐之物。其证明在于，直到本章之前，我几乎根本不需要提及内存管理。在这本书的早期版本中，我贯穿全文费尽心思，以确保读者完全理解并明智地应用正确的内存管理技术。

在本章中，你将了解适用于 Cocoa 和 iOS 开发者的不同内存管理方案的概述。我们还将简要描述手动内存管理的工作原理。这是以防你需要支持旧代码，或出于某种原因决定不使用当前可用的自动内存管理功能。

虽然你不再需要担心对象的生命周期（以及在使用完它们时释放其内存之类的事情），但根据你编写的应用程序类型，明智地使用内存仍然很重要。例如，如果你正在编写一个交互式绘图应用程序，该程序在执行期间会创建许多对象，你必须确保程序在运行过程中不会继续消耗更多内存资源。在这种情况下，明智地管理这些资源并确保你不会不必要地分配对象，就成为你的责任了。

Objective-C 开发者支持三种基本的内存管理模型：

- 1. 自动垃圾回收
- 2. 手动引用计数和自动释放池
- 3. 自动引用计数（ARC）

## 自动垃圾回收

从 Objective-C 2.0 开始，一种称为垃圾回收的内存管理形式变得可用。使用垃圾回收时，系统会自动确定哪些对象拥有哪些其他对象，并在程序执行期间需要空间时，自动释放（或垃圾回收）不再被引用的对象。

iOS 运行时环境不支持垃圾回收，因此在为该平台开发程序时，你没有使用它的选项。并且，从 OS X 10.8（Mountain Lion）开始，垃圾回收已被弃用（意味着在不久的将来将不再受支持）。因此，Apple 现在不鼓励使用它，并建议你改用 ARC。

## 手动引用计数

如果你打算在不使用垃圾回收或 ARC 的情况下创建应用程序，或者如果你需要支持无法迁移到 ARC 运行的代码，那么你需要知道如何管理内存。也就是说，你需要了解如何使用引用计数。

一般概念如下：创建对象时，其初始引用计数设置为 1。每次你需要确保对象保留存在时，你实际上通过将其引用计数加 1 来创建对它的引用。这是通过向对象发送 retain 消息来完成的，如下所示：

```
[myFraction retain];
```

当你不再需要对象时，你通过向其发送 release 消息将其引用计数减 1，如下所示：

```
[myFraction release];
```

当对象的引用计数达到 0 时，系统知道该对象不再被使用（因为从理论上讲，它在应用程序中的任何地方都不再被引用），因此会释放（deallocate）其内存。此过程通过向对象发送 dealloc 消息来启动。在许多情况下，你使用从 NSObject 继承的 dealloc 方法。但是，你可能需要覆盖 dealloc 以释放你的对象可能分配或保留的任何实例变量或其他对象。例如，如果你的类有一个 NSArray 对象作为其实例变量之一，并且你 alloc 了该数组，那么在销毁你的对象时，你有责任释放该数组。你在 dealloc 中执行此操作。

这种手动引用计数策略的成功运行需要你作为程序员的勤勉，以确保在程序执行期间适当地递增和递减引用计数。系统会为你处理其中的一部分，但不是全部。

使用手动引用计数时，你应该注意，Foundation 框架中的某些方法可能会递增对象的引用计数，例如当使用 NSArray 的 addObject: 方法将对象添加到数组中，或使用 UIView 的 addSubview: 方法将视图添加为子视图时。同样，某些方法可能会递减对象的引用计数。removeObjectAtIndex: 和 removeFromSuperview 就是两个这样的方法。

对象销毁后（即其引用计数已递减到零并调用了 dealloc），对该对象的进一步引用将变得无效。如果你持有这样的引用，这通常被称为悬空指针引用。向该悬空指针发送消息通常会导致意外行为，包括应用程序崩溃。有时程序员会向已经 deallocated 的对象发送 release 消息，因为他们没有准确跟踪对象的 retains 和 releases。这被称为过度释放对象，通常会导致崩溃。

## 对象引用和自动释放池

你可能需要编写一个方法，该方法首先创建一个对象（例如使用 alloc），然后将该对象作为方法调用的结果返回。这里的难题在于：即使方法已完成对对象的使用，它也无法释放该对象，因为它需要返回其值。NSAutoreleasePool 类的创建就是为了帮助解决此类问题，它通过跟踪要在稍后释放的对象来实现这一点，这些对象存储在一个称为自动释放池的对象中。那个“稍后”是指池被 drain 时，这是通过向自动释放池对象发送 drain 消息来完成的。

要将对象添加到自动释放池维护的对象列表中，你向该对象发送 autorelease 消息，如下所示：

```
[result autorelease];
```

在处理使用 Foundation、UIKit 或 AppKit 框架中类的程序时，你必须创建一个自动释放池，因为这些框架中的类可以创建并返回 autoreleased 对象。你在应用程序中使用 @autoreleasepool 指令来执行此操作，如下所示：



```
@autoreleasepool {
    statements
}
```

Xcode 在 main 的开头生成一个包含此指令的模板文件，即使你创建新项目时未启用 ARC。

当自动释放块结束时，系统会释放池。这会导致向每个收到 autorelease 消息并因此被添加到池中的对象发送 release 消息。而且，如你所知，如果这些对象中的任何一个引用计数减为零，这些对象将收到 dealloc 消息，其内存被释放。

请注意，自动释放池不包含实际对象本身，只包含对在池被释放时要释放的对象的引用。

并非所有新创建的对象都会被添加到自动释放池。事实上，任何由名称以 alloc、copy、mutableCopy 或 new 开头的方法创建的对象都不是自动释放的。在这种情况下，你被认为拥有该对象。当你拥有一个对象时，你就有责任在不再使用它时释放该对象占用的内存。这是通过向该对象发送 release 消息来完成的。或者，你可以通过向它发送 autorelease 消息将其自行添加到自动释放池中。

如果我们使用手动引用计数，Program 3.3 中的 main 例程将如下所示：

点击此处查看代码图像

```
int main (int argc, char * argv[]) {
    @autoreleasepool {
        Fraction *frac1 = [[Fraction alloc] init];
        Fraction *frac2 = [[Fraction alloc] init];
        // Set 1st fraction to 2/3
        [frac1 setNumerator: 2];
        [frac1 setDenominator: 3];
        // Set 2nd fraction to 3/7
        [frac2 setNumerator: 3];
        [frac2 setDenominator: 7];
        // Display the fractions
        NSLog (@"First fraction is: ");
        [frac1 print];
        NSLog (@"Second fraction is: ");
        [frac2 print];
        [frac1 release];
        [frac2 release];
    }
    return 0;
}
```

请注意，我们在 main 结束时释放了两个 alloc'ed 的分数对象。尽管当应用程序终止时所有内存都会被释放，但该示例说明了在不再使用你拥有的对象时释放它们的理念。

让我们再看一下 Program 7.5 中使用的 Fraction 类的 add: 方法：

点击此处查看代码图像

```
-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)
    // result will store the result of the addition

    Fraction *result = [[Fraction alloc] init];

    result.numerator = numerator * f.denominator + denominator *
        f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

使用手动内存管理时，此方法会出现一个问题。计算执行完毕后，result 对象被 alloc 并从方法返回。因为方法必须返回该对象，所以它不能释放它——那会导致对象立即被销毁。解决此问题的最佳方法可能是对对象进行 autorelease，以便可以返回其值，且其释放被推迟到自动释放池被释放时。你可以利用 autorelease 方法返回其接收者的事实，并将其嵌入到类似这样的表达式中：

点击此处查看代码图像

```
Fraction *result = [[Fraction alloc] init] autorelease;
```

或者像这样：

```
return [result autorelease];
```

## 事件循环与内存分配

Cocoa 和 iOS 应用程序运行在所谓的运行循环或事件循环中。将事件视为通常由你执行某些操作（例如，你在 iPhone 上按下一个按钮）或由隐式操作（例如，有东西通过网络到达）而发生的事情。为了处理新事件，系统会创建一个新的自动释放池，并可能调用你应用程序中的某个方法来处理它。当你处理完事件后，你从方法返回，系统等待下一个事件发生。但是，在此之前，系统会释放自动释放池。这意味着你在处理该事件时创建的任何自动释放对象都会被销毁，除非你已对这些对象执行 retain 操作，以便它们能够存活于池的释放。当使用手动引用计数时，你需要考虑自动释放池以及你的对象在事件循环结束时存活于池的释放。

请看以下来自 iOS 应用程序的接口部分。在这里，我们定义了一个名为 MyView 的类，包含一个名为 data 的属性：

点击此处查看代码图像

```
#import <UIKit/UIKit.h>

@interface MyView : UIView
@property (nonatomic, retain) NSMutableArray *data;
@end
```

data 属性的 retain 属性（仅在非 ARC 编译的代码中被识别）表示设置器方法应该对分配给该属性的任何对象执行 retain 操作，先释放旧值。假设我们在实现部分为 data 属性合成访问器方法。进一步假设我们有一个名为 viewDidLoad 的方法，每当我们的视图被加载到内存中时，系统都会调用它。（当你学习 iOS 应用程序编程时，你会了解更多关于这一点的内容。目前，这些细节并不重要。）

假设在你的 viewDidLoad 方法中，你想要分配你的 data 数组。你在该方法中插入以下行：

点击此处查看代码图像

```
data = [NSMutableArray array];
```

如前所述，Foundation 方法默认创建自动释放对象，array 方法创建一个自动释放数组，你将其直接分配给实例变量 data。问题是，当前事件处理完成后，数组就会被销毁。这是因为它是在一个将在事件循环结束时被释放的自动释放池中创建的。为了确保数组在事件循环中存活，你有几种替代方案。以下是三个可以使用的不同代码行，它们都有效：

点击此处查看代码图像

```
data = [[NSMutableArray array] retain]; // survives draining of pool
```

或者

点击此处查看代码图像

```
data = [[NSMutableArray alloc] init]; // not autoreleased
```

或者

点击此处查看代码图像

```
self.data = [NSMutableArray array]; // uses the setter method
```

在最后一种情况下，因为 data 属性具有 retain 属性，自动释放数组会被 retain。（回顾，给 self.data 赋值会导致使用设置器方法。）请注意，在所有三种情况下，当你的 myView 对象即将被销毁时，你都必须覆盖 dealloc 来释放你的数组：

```
-(void) dealloc {
[data release];
[super dealloc];
}
```

（调用 super 允许释放任何继承的对象。使用手动内存管理的另一个烦恼是，你必须记住在释放自己的对象后最后执行 [super dealloc]。）在许多情况下，使用框架方法创建新对象时，你可以在创建自动释放对象或创建 alloc'ed 对象之间进行选择。如果你的应用程序在事件循环结束和池被释放之前会创建许多对象，你可能希望使用 `alloc` 方法。这样，你可以在不再使用对象时立即释放它们，而无需等待事件处理结束。

在手动引用计数环境中，除了属性可以具有 `atomic`（默认）或 `nonatomic` 属性外，它们还可以具有 `assign`（默认）、`retain` 或 `copy` 属性。

以下是使用设置器方法设置属性值时，最后提到的三个属性的实现方式示例：

```
self.property = newValue;
```

`assign` 属性的工作方式如下：

```
property = newValue;
```

`retain` 属性的工作方式如下：

点击此处查看代码图像

```
if (property != newValue) {
    [property release];
    property = [newValue retain];
}
```

`copy` 属性的工作方式如下：

点击此处查看代码图像

```
if (property != newValue) {
    [property release];
    property = [newValue copy];
}
```

## 手动内存管理规则摘要

在使用未启用 ARC 或垃圾回收的项目时，以下是一些需要记住的规则：

- 如果你需要保留一个对象以确保它不会被其他人销毁，你应该对其执行 `retain` 操作。在使用完该对象后，请务必对其执行 `release` 操作。
- 发送 `release` 消息并不一定会销毁对象。当对象的引用计数减为 0 时，对象会被销毁。系统通过向对象发送 `dealloc` 消息来释放其内存。
- 释放你已执行 retain 操作或使用 `copy`、`mutableCopy`、`alloc` 或 `new` 方法创建的任何对象。这包括具有 `retain` 或 `copy` 属性的属性。你可以覆盖 `dealloc` 在对象即将被销毁时释放你的实例变量。
- 自动释放池在池本身被释放时提供对象的自动释放。系统通过向池中每个对象发送 `release` 消息（每次该对象被 autorelease 时发送一次）来实现这一点。自动释放池中每个引用计数减为 0 的对象都会收到 `dealloc` 消息以销毁该对象。
- 如果你不再需要方法中的某个对象但需要返回它，请向其发送 `autorelease` 消息以将其标记为稍后释放。`autorelease` 消息并不会



影响对象的引用计数。

- 当您的应用程序终止时，您的对象占用的所有内存都会被释放，无论它们是否在自动释放池中。
- 当您开发 Cocoa 或 iOS 应用程序时，自动释放池会在程序执行期间被创建和销毁。（每次发生事件时都会发生这种情况。）在这种情况下，如果您希望确保自动释放对象在自动释放池被销毁时能够幸免于自动释放，则需要对其执行 retain 操作。所有引用计数大于其收到的自动释放消息数量的对象都将在池释放时幸存。

## 自动引用计数

ARC 消除了与手动引用计数相关的所有潜在陷阱。在底层，引用计数仍然被维护和跟踪。但是，系统决定何时保留对象以及何时自动释放或释放它。您完全不必担心此问题。

您也不必担心从方法中返回分配的对象。编译器会通过生成正确的代码来自动释放或保留返回对象（视需要），从而弄清楚该对象的内存需要如何管理。

## 强变量

默认情况下，所有对象指针变量都是强变量。这意味着将对象引用赋给此类变量会导致该对象被自动保留。此外，在进行赋值之前，旧的对象引用会被释放。最后，强变量默认初始化为零。无论它是实例变量、局部变量还是全局变量，情况都是如此。

请查看此代码，它创建并设置两个 Fraction 对象。

单击此处查看代码图像

```
Fraction *f1 = [[Fraction alloc] init];
Fraction *f2 = [[Fraction alloc] init];

[f1 setTo: 1 over: 2];
[f2 setTo: 2 over: 3];
```

现在当您使用手动内存管理编写以下代码时

```
f2 = f1;
```

其效果只是将指向 Fraction 对象 f1 的引用复制到 f2。因此，f2 引用的 Fraction 对象将丢失，因为其值被覆盖。这会创建所谓的内存泄漏（不再被引用且因此无法释放的变量）。

如果您使用 ARC，f1 和 f2 都是强变量。因此，前面的赋值实际上是这样工作的：

单击此处查看代码图像

```
[f1 retain]; // retain new value
[f2 release]; // release the old value
f2 = f1; // copy the reference
```

当然，您看不到这种情况发生，因为编译器会为您完成所有工作。您只需编写赋值语句然后忘记它即可。

由于所有对象变量默认都是强变量，您不需要将其声明为强变量。但是，您可以使用 `__strong` 关键字为变量显式声明：

```
__strong Fraction *f1;
```

需要注意的是，属性 _不是_ 默认强属性。它们的默认属性是 `unsafe_unretained`（或等效的 `assign`）。您已经看到如何为属性声明 `strong` 属性：

单击此处查看代码图像

```
@property (strong, nonatomic) NSMutableArray *birdNames;
```

编译器通过在赋值时保留强属性，确保强属性能够存活于事件循环。对于 `unsafe_unretained`（又称 `assign`）或 weak 属性，不会采取此类操作。

## 弱变量

有时，您会在两个对象之间建立一种关系，其中每个对象都需要引用另一个对象。（这可能简单到两个对象，也可能复杂到形成循环的一组对象链。）例如，iOS 应用程序通过称为 _视图_ 的对象在屏幕上呈现图形。视图被维护在一个层次结构中。因此，一个视图可能显示一张图像，而您可能希望在该图像视图内显示该图像的标题。您可以这样设置：图像视图是主视图，标题是 _子视图_。当主视图显示时，子视图也会自动显示。您可以将主图像视图视为父视图，将标题视图视为子视图。主图像视图拥有子视图。

在处理此视图层次结构时，父视图当然希望持有对其子视图的引用。但是，在处理子视图时，子视图知道其父视图是谁也很有用。因此，父视图持有对子视图的引用，而子视图反过来持有对父视图的引用。这种循环引用可能会引起问题。例如，当我们销毁父视图时会发生什么？子视图到父视图的引用将不再有效。事实上，尝试引用该不存在的父视图可能会导致应用程序崩溃。

当两个对象互相持有强引用时，您会创建所谓的 _保留循环_。如果对象仍有引用，系统不会销毁该对象。因此，如果两个对象互相持有强引用，则两者都永远无法被销毁。

解决此问题的方法是创建另一种对象变量，允许在两个对象之间建立一种称为 _弱_ 引用的不同类型的引用。在此示例中，弱引用将从子视图建立到父视图。为什么？因为我们认为拥有另一个对象（在此示例中为父视图）的对象是强引用，而另一个对象是弱引用。

通过让父视图对其子视图持有强引用，而子视图对其父视图持有弱引用，不会创建保留循环。弱变量不会阻止其引用对象的释放。

当您声明弱变量时，会发生几件事；系统会跟踪赋给该变量的引用。当被引用对象被释放时，弱变量会自动设置为 nil。这可以防止因意外向该变量发送消息而可能发生的任何崩溃。由于变量将被设置为 nil，向 nil 对象发送消息不会执行任何操作，从而防止崩溃。

要声明弱变量，请使用 `__weak` 关键字：

```
__weak UIView *parentView;
```

或者为属性使用 weak 属性：

单击此处查看代码图像

```
@property (weak, nonatomic) UIView *parentView;
```

弱变量在处理委托时也很有用。通过将持有委托引用的变量设为弱变量，您可以确保如果委托对象被释放，该变量将被置零。同样，这可以防止在 ARC 发明之前曾令许多程序员头疼的那种系统崩溃。

请注意，弱变量在 iOS 4 或 Mac OS X 10.6 中不受支持。在这种情况下，您仍然可以使用 `unsafe_unretained`（或 `assign`）属性属性，或将变量声明为 `__unsafe_unretained`。但是，请注意，当被引用对象被释放时，这些变量不会自动置零。

## @autoreleasepool 块

在本书迄今所示的每个示例中，您都看到了编译器如何在主例程中生成 @autoreleasepool 指令。该指令包围一组定义自动释放池上下文的语句。在该上下文中创建的任何自动释放对象，默认情况下将在该自动释放池块结束时被销毁（除非编译器已采取措施确保它们在块结束后仍然存活）。

如果您的程序生成大量临时对象（在循环内执行代码时很容易发生这种情况），您可能希望在程序中创建多个自动释放池块。例如，以下代码片段说明了如何设置自动释放池块来管理 for 循环每次迭代创建的临时对象：

单击此处查看代码图像

```
for (i = 0; i < n; ++i) {
    @autoreleasepool {
        ... // lots of work with temporary objects here
    }
}
```

如前所述，Cocoa 和 iOS 应用程序在事件循环中运行。在处理新事件之前，系统会创建一个新的自动释放池上下文，并可能调用应用程序中的某个方法来处理事件。处理完事件后，您从方法返回，系统等待下一个事件发生。但是，在此之前，自动释放池上下文结束，这意味着自动释放对象随后可能会被销毁。

请注意，此处关于自动释放池的讨论同样适用于使用或不使用 ARC 编译的程序。





## 方法名称和非 ARC 编译的代码

ARC 可以与未使用 ARC 编译的代码一起工作。例如，当你链接到较旧的框架时可能会出现这种情况。只要非 ARC 代码符合标准 Cocoa 命名约定，一切都没问题。也就是说，当 ARC 看到方法调用时，它会检查方法的名称。如果名称以 alloc、new、copy、mutableCopy 或 init 等单词开头，它会假设该方法将对象的所有权返回给方法调用者。

这里提到的“单词”是指采用所谓的 camelCase 编写的单词。也就是说，名称中每个新单词的首字母都大写。因此，编译器假设名为 allocFraction、newAddressCard 和 initWithWidth:andHeight: 的方法返回对象的所有权，而 newlyWeds、copycat 和 initials 则不返回。同样，这在 ARC 中会自动处理，因此你不需要担心这个问题，除非你使用的方法不遵循这些标准命名约定。在这些情况下，有方法可以明确告诉编译器，无论方法名称如何，该方法是否返回对象的所有权。

请注意，如果你尝试合成名称以本节第一段中提到的任何特殊单词开头的属性，编译器会报错。

# 18. 对象的复制

本章讨论了复制对象所涉及的一些细微差别。我们介绍了浅拷贝与深拷贝的概念，并讨论了如何在 Foundation 框架下制作副本。

第 8 章“继承”讨论了当你使用简单的赋值语句将一个对象赋给另一个对象时会发生什么，例如：

```
origin = pt;
```

在此示例中，origin 和 pt 都是 XYPoint 对象，包含两个名为 x 和 y 的整型实例变量。

请记住，赋值的效果只是将对象 pt 的地址复制到 origin。赋值操作结束时，两个变量都指向内存中的同一位置。使用诸如下面这样的消息更改实例变量时：

```
[origin setX: 100 andY: 200];
```

这会更改 origin 和 pt 变量所引用的 XYPoint 对象的 x、y 坐标，因为它们都引用内存中的同一个对象。

Foundation 对象也是如此：将一个变量赋给另一个变量只是创建对另一个对象的引用。因此，如果 dataArray 和 dataArray2 都是 NSMutableArray 对象，以下语句会从两个变量都引用的同一数组中删除第一个元素：

点击此处查看代码图像

```
dataArray2 = dataArray;
[dataArray2 removeObjectAtIndex: 0];
```

### copy 和 mutableCopy 方法

Foundation 类实现了名为 copy 和 mutableCopy 的方法，你可以使用它们来创建对象的副本。这是通过实现符合 <NSCopying> 协议的方法来完成的，用于制作副本。如果你的类需要区分对象的可变副本和不可变副本，还必须根据 <NSMutableCopying> 协议实现一个方法。你将在本节稍后学习如何做到这一点。

回到 Foundation 类的 copy 方法，给定前一节中描述的两个 NSMutableArray 对象 dataArray2 和 dataArray，语句

点击此处查看代码图像

```
dataArray2 = [dataArray mutableCopy];
```

在内存中创建 dataArray 的新副本，复制其所有元素。随后，执行语句

点击此处查看代码图像

```
[dataArray2 removeObjectAtIndex: 0];
```

从 dataArray2 中删除第一个元素，但不从 dataArray 中删除。程序 18.1 说明了这一点。

### 程序 18.1

点击此处查看代码图像

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
                                     @"one", @"two", @"three", @"four", nil];
        NSMutableArray *dataArray2;

        // simple assignment
        dataArray2 = dataArray;
        [dataArray2 removeObjectAtIndex: 0];

        NSLog (@"dataArray: ");
        for ( NSString *elem in dataArray )
            NSLog (@"  %@", elem);

        NSLog (@"dataArray2: ");

        for ( NSString *elem in dataArray2 )
            NSLog (@"  %@", elem);

        // try a copy, then remove the first element from the copy
        dataArray2 = [dataArray mutableCopy];
        [dataArray2 removeObjectAtIndex: 0];

        NSLog (@"dataArray: ");

        for ( NSString *elem in dataArray )
            NSLog (@"  %@", elem);

        NSLog (@"dataArray2: ");

        for ( NSString *elem in dataArray2 )
            NSLog (@"  %@", elem);
    }
    return 0;
}
```

### 程序 18.1 输出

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

该程序定义可变数组对象 dataArray，并将其元素设置为字符串对象 @"one"、@"two"、@"three" 和 @"four"。如我们所讨论的，赋值

```
dataArray2 = dataArray;
```

只是在内存中创建对同一数组对象的另一个引用。当你从 dataArray2 中删除第一个对象，随后打印两个数组对象的元素时，第一个元素（字符串 @"one"）从两个数组对象引用中消失，这并不奇怪。

接下来，你创建 dataArray 的可变副本，并将生成的副本赋给 dataArray2。这在内存中创建两个不同的可变数组，都包含三个元素。现在，当你从 dataArray2 中删除第一个元素时，它不会影响 dataArray 的内容，正如 dataArray 的最后输出所验证的那样。

请注意，制作对象的可变副本并不要求被复制的对象是可变的。不可变副本也是如此：你可以制作可变对象的不可变副本。

### 浅拷贝与深拷贝

程序 18.1 用不可变字符串填充 dataArray 的元素。（请记住，常量字符串对象是不可变的。）在程序 18.2 中，你改用可变字符串填充它，以便可以更改数组中的一个字符串。请看程序 18.2，看看你是否理解其输出。

### 程序 18.2

点击此处查看代码图像

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
                                     [NSMutableString stringWithString: @"one"],
                                     [NSMutableString stringWithString: @"two"],
                                     [NSMutableString stringWithString: @"three"],
                                     nil
                                     ];
        NSMutableArray *dataArray2;
        NSMutableString *mStr;

        NSLog (@"dataArray: ");
        for ( NSString *elem in dataArray )
            NSLog (@" %@", elem);

        // make a copy, then change one of the strings
        dataArray2 = [dataArray mutableCopy];
        mStr = dataArray[0];
        [mStr appendString: @"ONE"];
        NSLog (@"dataArray: ");
        for ( NSString *elem in dataArray )
            NSLog (@" %@", elem);
        NSLog (@"dataArray2: ");
        for ( NSString *elem in dataArray2 )
            NSLog (@" %@", elem);
    }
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

你使用以下语句检索了 dataArray 的第一个元素：

```
mStr = dataArray[0];
```

然后你使用以下语句将字符串 @"ONE" 追加到它：

```
[mStr appendString: @"ONE"];
```

请注意原始数组及其副本的第一个元素的值：两者都被修改了。也许你能理解为什么 dataArray 的第一个元素被更改了，但不明白为什么它的副本也被更改了。当你从集合中获取一个元素时，你得到的是对该元素的新引用，而不是新副本。因此，当你写 dataArray[0] 时，检索到的对象指向内存中与 dataArray 的第一个元素相同的对象。随后修改字符串对象 mStr 会产生副作用，也会更改 dataArray 的第一个元素，如输出所示。

但你制作的副本呢？为什么它的第一个元素也被更改了？这是因为默认情况下副本是浅拷贝。因此，当使用 mutableCopy 方法复制数组时，内存中为新数组对象分配了空间，并将各个元素复制到新数组中。但是，将数组中的每个元素从原始位置复制到新位置，只是意味着将数组中一个元素的引用复制到另一个元素。净结果是两个数组的元素都引用内存中的相同字符串。这与本章开头介绍的将一个对象赋给另一个对象没有区别。





要为数组中的每个元素制作独立的副本，你必须执行 *深拷贝*。这意味着要复制数组中每个对象的内容，而不仅仅是复制对象的引用（并思考如果数组的一个元素本身就是一个数组对象，这意味着什么）。但是，当你在使用 Foundation 类时调用 `copy` 或 `mutableCopy` 方法，默认情况下不会执行深拷贝。在第 19 章，“归档”中，你将学习如何使用 Foundation 的归档功能来创建对象的深拷贝。

例如，当你复制一个数组、字典或集合时，你会得到这些集合的新副本。但是，如果你想对一个集合进行更改而不更改其副本，你可能需要为各个元素制作自己的副本。例如，如果你想更改 Program 18.2 中 `dataArray2` 的第一个元素，但不更改 `dataArray`，你可以创建一个新字符串（使用诸如 `stringWithString:` 之类的方法），并将其存储到 `dataArray2` 的第一个位置，如下所示：

Click here to view code image

```
mStr = [NSMutableString stringWithString: dataArray2[0]];
```

然后你可以对 `mStr` 进行更改，并使用 `replaceObject:atIndex:withObject:` 方法将其添加到数组中，如下所示：

Click here to view code image

```
[mStr appendString @"ONE"];
[dataArray2 replaceObjectAtIndex: 0 withObject: mStr];
```

希望你意识到，即使在数组中替换了对象之后，`mStr` 和 `dataArray2` 的第一个元素在内存中仍引用同一个对象。因此，程序中对 `mStr` 的后续更改也会更改数组的第一个元素。

## 实现 <NSCopying> 协议

如果你尝试在自己的某个类上使用 `copy` 方法（例如，在你的地址簿上），如下所示

Click here to view code image

```
newBook = [myBook mutableCopy];
```

你会收到类似这样的错误消息：

Click here to view code image

```
*** -[AddressBook copyWithZone:]: selector not recognized
*** Uncaught exception:
*** -[AddressBook copyWithZone:]: selector not recognized
```

如前所述，要为自己的类实现复制功能，你需要根据 <NSCopying> 协议实现一两个方法。

我们现在展示如何为你的 `Fraction` 类添加一个 `copy` 方法，你在第一部分，“Objective-C 语言”中广泛使用了该类。请注意，我们在这里描述的复制策略技术对于你自己的类来说工作良好。如果这些类是任何 Foundation 类的子类，你可能需要实现更复杂的复制策略。你必须考虑到超类可能已经实现了自己的复制策略。

请记住，你的 `Fraction` 类包含两个名为 `numerator` 和 `denominator` 的整数实例变量。要复制其中一个对象，你必须为新分数分配空间，然后将两个整数的值简单地复制到新分数中。

当你实现 <NSCopying> 协议时，你的类必须实现 `copyWithZone:` 方法来响应复制消息。（`copy` 消息只是向你的类发送一个参数为 `nil` 的 `copyWithZone:` 消息。）如果你想在可变副本和不可变副本之间做出区分，如前所述，你还需要根据 <NSMutableCopying> 协议实现 `mutableCopyWithZone:` 方法。如果你实现了这两个方法，`copyWithZone:` 应该返回不可变副本，而 `mutableCopyWithZone:` 应该返回可变副本。对对象制作可变副本并不要求被复制的对象也必须是可变的（反之亦然）；想要对不可变对象制作可变副本是完全合理的（例如，考虑一个字符串对象）。

@interface 指令应该如下所示：

Click here to view code image

```
@interface Fraction: NSObject <NSCopying>
```

`Fraction` 是 `NSObject` 的子类，并符合 `NSCopying` 协议。

在实现文件 Fraction.m 中，为你的新方法添加以下定义：

Click here to view code image

```
– (id) copyWithZone: (NSZone *) zone
{
    Fraction *newFract = [[Fraction allocWithZone: zone] init];

    [newFract setTo: numerator over: denominator];
    return newFract;
}
```

zone 参数与你可以在程序中分配和使用的不同内存区域有关。只有在你编写分配大量内存的应用程序，并且希望通过将内存分组到这些区域来优化分配时，才需要处理这些区域。你可以将传递给 `copyWithZone:` 的值交给一个名为 `allocWithZone:` 的内存分配方法。该方法在指定区域中分配内存。

在分配新的 Fraction 对象后，你将接收者的 `numerator` 和 `denominator` 变量复制到其中。`copyWithZone:` 方法应该返回对象的新副本，你在方法中就是这样做的。Program 18.3 测试你的新方法。

### Program 18.3

Click here to view code image

```
// Copying fractions

#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *f1 = [[Fraction alloc] init];
        Fraction *f2;
        [f1 setTo: 2 over: 5];
        f2 = [f1 copy];

        [f2 setTo: 1 over: 3];

        [f1 print];
        [f2 print];
    }
    return 0;
}
```

### Program 18.3 输出

```
2/5
1/3
```

该程序创建一个名为 f1 的 Fraction 对象并将其设置为 2/5。然后它调用 copy 方法来制作副本，这会向你的对象发送 `copyWithZone:` 消息。该方法创建一个新的 Fraction，将 f1 的值复制到其中，并返回结果。回到 main 中，你将该结果赋值给 f2。随后将 f2 中的值设置为分数 1/3，验证这对原始分数 f1 没有影响。将程序中读取为

```
f2 = [f1 copy];
```

的行更改为简单地

```
f2 = f1;
```

以查看你将获得的不同结果。

如果你的类可能被子类化，你的 `copyWithZone:` 方法将被继承。在这种情况下，你应该更改方法中读取为

Click here to view code image

```
Fraction *newFract = [[Fraction allocWithZone: zone] init];
```

的行，改为读取

Click here to view code image

```
id newFract = [[self class] allocWithZone: zone] init];
```

这样，你就从是复制接收者的类分配一个新对象。（例如，如果它已被子类化为名为 NewFraction 的类，请确保在继承的方法中分配一个新的 NewFraction 对象，而不是 Fraction 对象。）

如果你为一个超类也实现了 <NSCopying> 协议的类编写 `copyWithZone:` 方法，你应该首先在超类上调用 copy 方法来复制继承的实例变量，然后包含你自己的代码来复制你可能添加到类中的任何其他实例变量（如果有）。

你必须决定在你的类中是实现浅拷贝还是深拷贝。只需为你的类的其他用户记录它，以便他们知道。

## 在设置器和获取器方法中复制对象

每当你实现设置器或获取器方法时，都要考虑你在实例变量中存储什么，你在检索什么，以及是否需要保护这些值。例如，当你使用相应的设置器方法设置 AddressCard 对象的名称时，请考虑这一点：

`newCard.name = newName;`

假设 newName 是一个包含新卡名称的字符串对象。假设在设置器例程中，你只是将参数赋值给相应的实例变量：

Click here to view code image

```
- (void) setName: (NSString *) theName
{
    name = theName;
}
```

现在，你认为如果程序后来更改了 newName 中包含的一些字符，会发生什么？（如果 newName 是一个可变字符串对象，就会发生这种情况；这样的对象可以在指定 NSString 对象的地方使用，因为前者是后者的子类。）它还会无意中更改地址卡中相应的字段，因为两者都引用同一个字符串对象。

如你已经看到，更安全的方法是在设置器例程中复制对象，以防止这种无意的影响。

如果你没有合成设置器，你也可以编写一个使用 copy 的 setName: 方法版本，如下所示：

Click here to view code image

```
- (void) setName: (NSString *) theName
{
    name = [theName copy];
}
```

如你在第 15 章，“数字、字符串和集合”中所见，如果你在属性声明中指定 copy 属性，合成的方法将使用类的 copy 方法（你编写的或继承的）。因此，以下属性声明

Click here to view code image

```
@property (nonatomic, copy) NSString *name;
```

与适当的 @synthesize 指令结合时，会生成一个表现如下的方法：

Click here to view code image

```
- (void) setName: (NSString *) theName
{
    if (theName != name)
        name = [theName copy];
}
```

这里使用 nonatomic 告诉系统不要用互斥量保护属性访问器



（互斥）锁。编写线程安全代码的人使用互斥锁来防止两个线程同时执行相同的代码，这种情况往往会导致严重问题。但是，这些锁会减慢程序运行速度，如果你知道这段代码只会在单线程中运行，就可以避免使用它们。

如果未指定 nonatomic 或改为指定 atomic（这是默认值），则你的实例变量将受到互斥锁保护。这确保了对实例变量的独占访问，并防止了在多线程应用程序中多个线程同时尝试访问同一实例变量时可能出现的潜在竞态条件。

### 注意

属性没有 mutableCopy 特性。因此，使用 copy 特性，即使是针对可变实例变量，也会导致执行 copyWithZone: 方法，按惯例，该方法会生成对象的不可变副本。

关于保护实例变量值的相同讨论也适用于 getter 方法。如果你返回一个可变对象，请确保对返回值的更改不会影响实例变量的值。在这种情况下，你可以复制实例变量并返回该副本，而不是原始值。

回到 copy 方法的实现，如果你要复制包含不可变对象（例如不可变字符串对象）的实例变量，可能不需要重新复制对象的内容。仅通过赋值创建对象的新引用可能就足够了。例如，如果你正在为 AddressCard 类实现 copy 方法，该类包含 name 和 email 成员，那么 copyWithZone: 的以下实现就足够了：

单击此处查看代码图像

```
- (AddressCard *) copyWithZone: (NSZone *) zone
{
    AddressCard *newCard = [[AddressCard allocWithZone: zone] init];
    [newCard assignName: name andEmail: email];
    return newCard;
}
```

```
- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = theName;
    email = theEmail;
}
```

此处未使用 setName:andEmail: 方法来设置实例变量，因为该方法会对其参数创建新副本，这将违背本练习的整个目的。相反，你只是使用名为 assignName:andEmail: 的新方法为这两个变量赋值。

请注意，在此处直接为实例变量赋值（而非创建其完整副本）是可行的，因为复制卡片的所有者无法影响原始卡片的 name 和 email 成员。（它们包含不可变字符串对象。）由于我们的两个实例变量默认都是“强”变量，对它们进行简单赋值会创建对象的另一个引用，如第 17 章“内存管理和自动引用计数”中详细说明。

## 练习

- 1. 根据 NSCopying 协议为 AddressBook 类实现 copy 方法。同时实现 mutableCopy 方法是否有意义？为什么或为什么不？另外，考虑一下如果有人使用 AddressBook 类中 book 属性的 setter 方法会发生什么。作为 setter 方法参数传递的地址簿应该由谁拥有？如何修复这个问题。

- 2. 修改第 8 章中定义的 Rectangle 和 XYPoint 类，使其符合 <NSCopying> 协议。为这两个类都添加 copyWithZone: 方法。确保 Rectangle 使用 XYPoint 的 copy 方法复制其 XYPoint 成员 origin。为这些类同时实现可变和不可变副本是否有意义？请解释。

- 3. 创建一个 NSDictionary 对象并用一些键/对象对填充它。然后创建可变和不可变副本。创建的是深拷贝还是浅拷贝？验证你的答案。

# 19. 归档

在 Objective-C 术语中，归档是将一个或多个对象以某种格式保存，以便日后恢复的过程。这通常涉及将对象写入文件，以便随后读取。本章讨论了两种归档数据的方法：属性列表和键值编程。

### 使用 XML 属性列表进行归档

Mac OS X 应用程序使用 XML 属性列表（或 plists）来存储默认偏好设置、应用程序设置和配置信息等内容，因此了解如何创建它们并读取它们很有用。但是，它们用于归档目的的使用是有限的，因为在为数据结构创建属性列表时，不会保留特定的对象类，不会存储对同一对象的多个引用，并且不会保留对象的可变性。

> **注意**
> 
> 所谓的“旧式”属性列表存储数据的格式与 XML 属性列表不同。如果可能，请在程序中坚持使用 XML 属性列表。

如果你的对象是 NSString、NSDictionary、NSArray、NSDate、NSData 或 NSNumber 类型，可以使用这些类中实现的 writeToFile:atomically: 方法将数据写入文件。在写出字典或数组的情况下，该方法会将数据以 XML 属性列表的格式写入文件。程序 19.1 展示了如何将你在第 15 章“数字、字符串和集合”中创建的简单术语表作为属性列表写入文件。

### 程序 19.1

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSDictionary *glossary = @{
            @"abstract class":
            @"A class defined so other classes can inherit from it.",
            @"adopt":
            @"To implement all the methods defined in a protocol",
            @"archiving":
            @"Storing an object for later use. "
        };

        if ([glossary writeToFile: @"glossary" atomically: YES] == NO)
            NSLog (@"Save to file failed!");
    }
    return 0;
}
```

将 writeToFile:atomically: 消息发送到你的字典对象 glossary，导致字典以属性列表的形式写入名为 glossary 的文件。atomically 参数设置为 YES，意味着你希望写入操作先在临时备份文件上执行；成功后，最终数据将移动到指定的名为 glossary 的文件。这是一种保护措施，可防止文件损坏，例如，如果系统在写入操作过程中崩溃。在这种情况下，原始 glossary 文件（如果之前存在）不会受到损害。

如果你检查程序 19.1 创建的 glossary 文件的内容，它看起来如下：

单击此处查看代码图像

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>abstract class</key>
	<string>A class defined so other classes can inherit from it.</string>
	<key>adopt</key>
	<string>To implement all the methods defined in a protocol</string>
	<key>archiving</key>
	<string>Storing an object for later use. </string>
</dict>
</plist>
```

从创建的 XML 文件可以看出，字典是作为一组键（<key>...</key>）值（<string>...</string>）对写入文件的。

从字典创建属性列表时，字典中的键必须全部是 NSString 对象。数组的元素或字典中的值可以是 NSString、NSArray、NSDictionary、NSData、NSDate 或 NSNumber 对象。

要将 XML 属性列表从文件读入程序，请使用 dictionaryWithContentsOfFile: 或 arrayWithContentsOfFile: 方法。要读取数据，请使用 dataWithContentsOfFile: 方法；要读取字符串对象，请使用 stringWithContentsOfFile: 方法。程序 19.2 读取程序 19.1 中写入的 glossary，然后显示其内容。

### 程序 19.2

单击此处查看代码图像

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[]) {
	@autoreleasepool {
		NSDictionary *glossary;
		glossary = [NSDictionary dictionaryWithContentsOfFile: @"glossary"];
		for ( NSString *key in glossary )
			NSLog (@"%@: %@", key, glossary[key]);
	}
}
```




```
return 0;
}
```

## 程序 19.2 输出

点击此处查看代码图片

> 归档：为以后使用而存储对象。
> 抽象类：定义供其他类继承的类。
> 采用：实现协议中定义的所有方法。

你的属性列表不需要由 Objective-C 程序创建；属性列表可以来自任何来源。你可以使用简单的文本编辑器创建自己的属性列表，也可以使用 OS X 系统中 /Developer/Applications/Utilities 目录下的 Property List Editor 程序。如果你打算在应用程序中使用属性列表，可能需要查看 NSPropertyListSerialization 类，它允许以机器可移植的方式将属性列表写入文件和从文件读取。

## 使用 NSKeyedArchiver 进行归档

一种更灵活的方法使你能够将任何类型的对象保存到文件中，而不仅仅是字符串、数组和字典。这是通过使用 NSKeyedArchiver 类创建键归档来完成的。

Mac OS X 自 10.2 版本起就支持键归档。在此之前，顺序归档是使用 NSArchiver 类创建的。顺序归档要求归档中的数据必须以写入时完全相同的顺序读回。

键归档是指归档中的每个字段都有一个名称。当你归档一个对象时，你为它指定一个名称，即键。当你从归档中检索它时，你使用相同的键进行检索。这样一来，对象可以以任意顺序写入归档并从中检索。此外，如果向类添加或移除了新的实例变量，你的程序可以对此进行处理。

程序 19.3 显示，可以使用 NSKeyedArchiver 类的 archiveRootObject:toFile: 方法将词汇表保存到磁盘上的文件中。

## 程序 19.3

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSDictionary *glossary = @{
            @"abstract class":
            @"A class defined so other classes can inherit from it.",
            @"adopt":
            @"To implement all the methods defined in a protocol",
            @"archiving":
            @"Storing an object for later use. "
        };
    }
    [NSKeyedArchiver archiveRootObject: glossary toFile: @"glossary.archive"];
    return 0;
}
```

程序 19.3 在终端中不会产生任何输出。但是，语句

点击此处查看代码图片

```
[NSKeyedArchiver archiveRootObject: glossary toFile: @"glossary.archive"];
```

将字典 glossary 写入文件 glossary.archive。可以为文件指定任何路径名。在此示例中，文件被写入当前目录。

创建的归档文件稍后可以通过使用 NSKeyedUnarchiver 的 unarchiveObjectWithFile: 方法读入你的程序，如程序 19.4 所示。

## 程序 19.4

点击此处查看代码图片

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSDictionary *glossary;
        glossary = [NSKeyedUnarchiver unarchiveObjectWithFile:
            @"glossary.archive"];
        for ( NSString *key in glossary )
            NSLog (@"%@: %@", key, [glossary key]);
    }
    return 0;
}
```

## 程序 19.4 输出

点击此处查看代码图片

抽象类：可供其他类继承的类。
采用：实现协议中定义的所有方法。
归档：为以后使用而存储对象。

## 该语句

点击此处查看代码图片

```
glossary = [NSKeyedUnarchiver unarchiveObjectWithFile:
    @"glossary.archive"];
```

会打开指定的文件并读取其内容。该文件必须是先前归档操作的结果。你可以为文件指定完整路径名或相对路径名，如示例所示。

词汇表恢复后，程序只需枚举其内容以验证恢复是否成功。

## 编写编码和解码方法

正如刚才所述，NSString、NSArray、NSDictionary、NSSet、NSDate、NSNumber 和 NSData 等基本 Objective-C 类对象可以以这种方式进行归档和恢复。这还包括嵌套对象，例如包含字符串甚至其他数组对象的数组。

这意味着你不能直接使用这种技术归档在第 15 章中开发的 AddressBook，因为 Objective-C 系统不知道如何归档 AddressBook 对象。如果你尝试通过插入类似下面这样的行来归档它：

点击此处查看代码图片

```
[NSKeyedArchiver archiveRootObject: myAddressBook toFile: @"addrbook.arch"];
```

到你的程序中，运行程序时会得到以下消息：

点击此处查看代码图片

```
*** -[AddressBook encodeWithCoder:]: selector not recognized
*** Uncaught exception: <NSInvalidArgumentException>
*** -[AddressBook encodeWithCoder:]: selector not recognized
archiveTest: received signal: Trace/BPT trap
```

从错误消息中可以看出，系统正在 AddressBook 类中查找名为 encodeWithCoder: 的方法，但你从未定义过这样的方法。

要归档列表中未提及的对象，你必须告诉系统如何归档（或编码）你的对象，以及如何解档（或解码）它们。这是通过根据 <NSCoding> 协议向类定义中添加 encodeWithCoder: 和 initWithCoder: 方法来完成的。对于我们的地址簿示例，你需要将这些方法添加到 AddressBook 和 AddressCard 类中。

每次归档器想要编码指定类的对象时，都会调用 encodeWithCoder: 方法，该方法告诉它如何执行编码。类似地，每次要解码指定类的对象时，都会调用 initWithCoder: 方法。

通常，编码方法应指定如何归档要保存的对象中的每个实例变量。幸运的是，你在做这件事时有帮助。对于前面描述的基本 Objective-C 类，你可以使用 encodeObject:forKey: 方法。对于基本的底层 C 数据类型（例如整数和浮点数），你使用表 19.1 中列出的方法之一。解码方法 initWithCoder: 的工作方式相反：你使用 decodeObject:forKey: 来解码基本 Objective-C 类，并使用表 19.1 中显示的相应解码方法来处理基本数据类型。

| 编码器 | 解码器 |
|---|---|
| encodeBool:forKey: | decodeBool:forKey: |
| encodeInt:forKey: | decodeInt:forKey: |
| encodeInt32:forKey: | decodeInt32:forKey: |
| encodeInt64:forKey: | decodeInt64:forKey: |
| encodeFloat:forKey: | decodeFloat:forKey: |
| encodeDouble:forKey: | decodeDouble:forKey: |

## 表 19.1 键归档中基本数据类型的编码和解码

程序 19.5 将两个编码和解码方法添加到 AddressCard 和 AddressBook 类中。

## 程序 19.5 AddressCard.h 接口文件

![](img/5c938370611bc26a999128688b854a97_417_0.png)

```
#import <Foundation/Foundation.h>

@interface AddressCard: NSObject <NSCoding, NSCopying>

@property (copy, nonatomic) NSString *name, *email;

- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail;
- (NSCComparisonResult) compareNames: (id) element;
- (void) print;

// Additional method for NSCopying protocol
- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail;

@end
```

以下是要添加到实现文件中用于 AddressCard 类的两个新方法：

![](img/5c938370611bc26a999128688b854a97_417_1.png)

```
- (void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}

- (id) initWithCoder: (NSCoder *) decoder
{
    name = [decoder decodeObject:forKey: @"AddressCardName"];
    email = [decoder decodeObject:forKey: @"AddressCardEmail"];

    return self;
}
```

编码方法 `encodeWithCoder:` 将 `NSCoder` 对象作为其参数传递。因为你的 `AddressCard` 类直接继承自 `NSObject`，所以你不需要担心编码继承的实例变量。如果你需要，并且知道你的类的超类符合 `NSCoding` 协议，则应该用类似下面的语句开头你的编码方法，以确保继承的实例变量被编码：

点击此处查看代码图片

```
[super encodeWithCoder: encoder];
```

你的地址簿有两个名为 `name` 和 `email` 的实例变量。因为它们都是 `NSString` 对象，所以你可以使用 `encodeObject:forKey:` 方法依次对它们进行编码。然后将这两个实例变量添加到归档中。

`encodeObject:forKey:` 方法对对象进行编码，并在指定的键下存储它，以便以后使用该键进行检索。键名是任意的，只要你在检索（解码）数据时使用的名称与归档（编码）时使用的名称相同，就可以指定任何喜欢的键。唯一可能出现冲突的情况是，如果同一个键用于正在编码的对象的子类。为防止这种情况发生，你可以在构建归档的键时将类名放在实例变量名称前面，如程序 19.5 所示。

请注意，`encodeObject:forKey:` 可用于任何在其类中实现了相应 `encodeWithCoder:` 方法的对象。

解码过程正好相反。传递给 `initWithCoder:` 的参数同样是一个 `NSCoder` 对象。你不需要担心这个参数；只需记住，它是用于向你想要从归档中提取的每个对象发送消息的对象。

同样，因为 `AddressCard` 类直接继承自 `NSObject`，你不需要担心解码继承的实例变量。如果你需要，则会在解码方法开头插入类似下面的行（假设你的类的超类符合 `NSCoding` 协议）：

点击此处查看代码图片

```
self = [super initWithCoder: decoder];
```

然后通过调用 `decodeObject:forKey:` 方法并传递用于编码该变量的相同键来解码每个实例变量。

与你的 `AddressCard` 类类似，你将编码和解码方法添加到 `AddressBook` 类中。你在接口文件中需要更改的唯一一行是 `@interface` 指令，用于声明 `AddressBook` 类现在符合 `NSCoding` 协议。更改如下：

点击此处查看代码图片

```
@interface AddressBook: NSObject <NSCoding, NSCopying>
```

以下是要包含在实现文件中的方法定义：

点击此处查看代码图片

```
- (void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: bookName forKey: @"AddressBookBookName"];
    [encoder encodeObject: book forKey: @"AddressBookBook"];
}
```




-(id) initWithCoder: (NSCoder *) decoder
{
    bookName = [decoder decodeObjectForKey: @"AddressBookBookName"];
    book = [decoder decodeObjectForKey: @"AddressBookBook"];
    return self;
}

测试程序如下所示，即程序 19.6。

## 程序 19.6 测试程序

```objectivec
#import "AddressBook.h"
int main (int argc, char * argv[])
{
    @autoreleasepool {
    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jewls337@axlc.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.iannino@techfitness.com";
    NSString *cName = @"Stephen Kochan";
    NSString *cEmail = @"steve@steve_kocham.com";
    NSString *dName = @"Jamie Baker";
    NSString *dEmail = @"jbaker@hitmail.com";
    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];
    AddressBook *myBook = [AddressBook alloc];
    // First set up four address cards
    [card1 setName: aName andEmail: aEmail];
    [card2 setName: bName andEmail: bEmail];
    [card3 setName: cName andEmail: cEmail];
    [card4 setName: dName andEmail: dEmail];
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
    return 0;
}
```

该程序创建通讯录，并将其归档到文件 addrbook.arch 中。在创建归档文件的过程中，请注意 AddressBook 和 AddressCard 类的编码方法都已被调用。如果你想要证据，可以向这些方法中添加一些 NSLog 调用。

程序 19.7 展示了如何将归档读入内存，以便从文件设置通讯录。

## 程序 19.7

```objectivec
#import "AddressBook.h"

int main (int argc, char * argv[])
{
    AddressBook *myBook;
    @autoreleasepool {
        myBook = [NSKeyedUnarchiver unarchiveObjectWithFile: @"addrbook.arch"];
        [myBook list];
    }
    return 0;
}
```

## 程序 19.7 输出

```
============== Contents of: Steve's Address Book ==============
Jamie Baker   jbaker@hitmail.com
Julia Kochan  jewls337@axlc.com
Stephen Kochan steve@steve_kocham.com
Tony Iannino  tony.iannino@techfitness.com
============================================================
```

在对通讯录进行解归档的过程中，你添加到这两个类中的解码方法会被自动调用。请注意将通讯录重新读入程序是多么容易。

如前所述，encodeObject:forKey: 方法适用于内置类以及你按照 NSCoding 协议编写编码和解码方法的类。如果你的实例包含一些基本数据类型，例如整数或浮点数，你需要知道如何对它们进行编码和解码（参见表 19.1）。

下面是一个名为 Foo 的类的简单定义，它包含三个实例变量：一个是 NSString，另一个是 int，第三个是 float。该类具有一个设置方法、三个获取方法，以及两个用于归档的编码/解码方法：

```objectivec
@interface Foo: NSObject <NSCoding>

@property (copy, nonatomic) NSString *strVal;
@property int intVal;
@property float floatVal;

@end
```

实现文件如下：

```objectivec
@implementation Foo

@synthesize strVal, intVal, floatVal;

- (void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: strVal forKey: @"FoostrVal"];
    [encoder encodeInt: intVal forKey: @"FoointVal"];
    [encoder encodeFloat: floatVal forKey: @"FoofloatVal"];
}

- (id) initWithCoder: (NSCoder *) decoder
{
    strVal = [decoder decodeObjectForKey: @"FoostrVal"];
    intVal = [decoder decodeIntForKey: @"FoointVal"];
    floatVal = [decoder decodeFloatForKey: @"FoofloatVal"];

    return self;
}
@end
```

编码例程首先使用 encodeObject:forKey: 方法对字符串值 strVal 进行编码，如前面所示。

在程序 19.8 中，将创建一个 Foo 对象，将其归档到文件，然后解归档并显示。

## 程序 19.8 测试程序

```objectivec
#import <Foundation/Foundation.h>
#import "Foo.h"   // Definition for our Foo class

int main (int argc, char * argv[])
{
    @autoreleasepool
    {
        Foo *myFoo1 = [[Foo alloc] init];
        Foo *myFoo2;

        myFoo1.strVal = @"This is the string";
        myFoo1.intVal = 12345;
        myFoo1.floatVal = 98.6;

        [NSKeyedArchiver archiveRootObject: myFoo1 toFile: @"foo.arch"];

        myFoo2 = [NSKeyedUnarchiver unarchiveObjectWithFile: @"foo.arch"];
        NSLog (@"%@\n%i\n%g", myFoo2.strVal, myFoo2.intVal,
            myFoo2.floatVal);
    }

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

```objectivec
[encoder encodeObject: strVal forKey: @"FoostrVal"];
[encoder encodeInt: intVal forKey: @"FoointVal"];
[encoder encodeFloat: floatVal forKey: @"FoofloatVal"];
```

表 19.1 中未列出一些基本数据类型，例如 char、short、long 和 long long；你必须确定数据对象的大小并使用相应的例程。例如，short int 通常为 16 位，int 和 long 可以是 32 位或 64 位，而 long long 是 64 位。（你可以使用第 13 章“底层 C 语言特性”中描述的 sizeof 运算符来确定任何数据类型的大小。）因此，要归档一个 short int，请先将其存储在 int 中，然后使用 encodeIntForKey: 对其进行归档。要取回它，请反向操作：使用 decodeIntForKey:，然后将其赋值给你的 short int 变量。

## 使用 NSData 创建自定义归档

你可能不想像之前的程序示例中那样，直接使用 archiveRootObject:toFile: 方法将对象写入文件。例如，你可能想要收集一些或所有对象，并将它们存储在单个归档文件中。你可以在 Objective-C 中使用名为 NSData 的数据对象类来实现这一点，这在第 16 章“使用文件”中简要提及。

如第 16 章中所述，NSData 对象可用于预留一块内存区域，用于存储数据。此数据区域的典型用途可能是为随后将写入文件的数据提供临时存储，或者用于保存从磁盘读取的文件内容。创建可变数据区域的最简单方法是使用 data 方法：

```objectivec
dataArea = [NSMutableData data];
```

这将创建一个空缓冲区，其大小会在程序执行过程中根据需要扩展。

举个简单的例子，假设你想要将通讯录和一个 Foo 对象归档到同一文件中。为本示例假设你已向 AddressBook 和 AddressCard 类添加了键控归档方法（参见程序 19.9）。

## 程序 19.9

```objectivec
#import "AddressBook.h"
#import "Foo.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Foo *myFoo = [[Foo alloc] init];
        NSMutableData *dataArea;
        NSKeyedArchiver *archiver;
        AddressBook *myBook;
        // Insert code from Program 19.7 to create an Address Book
        // in myBook containing four address cards
        myFoo.strVal = @"This is the string";
        myFoo.intVal = 12345;
        myFoo.floatVal = 98.6;
        // Set up a data area and connect it to an NSKeyedArchiver object
        dataArea = [NSMutableData data];
        archiver = [[NSKeyedArchiver alloc]
        initForWritingWithMutableData: dataArea];
        // Now we can begin to archive objects
        [archiver encodeObject: myBook forKey: @"myaddrbook"];
        [archiver encodeObject: myFoo forKey: @"myFoo"];
        [archiver finishEncoding];
        // Write the archived data area to a file
        if ([dataArea writeToFile: @"myArchive" atomically: YES] == NO)
        NSLog (@"Archiving failed!");
        }
        return 0;
    }
}
```

分配 NSKeyedArchiver 对象后，会向其发送 initForWritingWithMutableData: 消息以指定写入归档数据的区域；这就是你之前创建的 NSMutableData 区域 dataArea。存储在 archiver 中的 NSKeyedArchiver 对象现在可以接收编码消息，以归档程序中的对象。事实上，在接收到 finishEncoding 消息之前，它会将所有编码消息归档并存储在指定的数据区域中。

这里你有两个对象需要编码：第一个是你的通讯录，第二是你的 Foo 对象。你可以对这些对象使用 encodeObject:forKey:，因为你之前已为 AddressBook、AddressCard 和 Foo 类实现了编码器和解码器方法。（理解这个概念很重要。）

在完成对两个对象的归档后，你需要向归档器对象发送 finishEncoding 消息。此后无法再编码任何对象，你需要发送此消息以完成归档过程。

你预留并命名为 dataArea 的区域现在包含了你的归档对象，其形式可用于写入文件。消息表达式

```objectivec
[dataArea writeToFile: @"myArchive" atomically: YES]
```

向你的数据流发送 writeToFile:atomically: 消息，要求其将数据写入你命名为 myArchive 的指定文件。

如 if 语句所示，writeToFile:atomically: 方法返回一个 BOOL



value: 如果写入操作成功则为 YES，如果失败则为 NO（也许指定了无效的文件路径名，或者文件系统已满）。

从归档文件恢复数据很简单：你只需按相反顺序操作即可。首先，你需要像之前一样分配一个数据区域。接下来，你需要将归档文件读入数据区域；然后，你必须创建一个 NSKeyedUnarchiver 对象，并指示它从指定区域解码数据。你必须调用解码方法来提取和解码你的归档对象。完成后，你向 NSKeyedUnarchiver 对象发送一条 finishDecoding 消息。所有这些都在 Program 19.10 中完成。

### Program 19.10

![](img/5c938370611bc26a999128688b854a97_424_0.png)

```
#import "AddressBook.h"
#import "Foo.h"
int main (int argc, char * argv[])
{
@autoreleasepool {
NSData *dataArea;
NSKeyedUnarchiver *unarchiver;
Foo *myFoo;
AddressBook *myBook;
// Read in the archive and connect an
// NSKeyedUnarchiver object to it
dataArea = [NSData dataWithContentsOfFile: @"myArchive"];
if (! dataArea) {
NSLog (@"Can't read back archive file!");
return 1;
}
unarchiver = [[NSKeyedUnarchiver alloc]
initForReadingWithData: dataArea];
// Decode the objects we previously stored in the archive
myBook = [unarchiver decodeObjectForKey: @"myaddrbook"];
myFoo = [unarchiver decodeObjectForKey: @"myfoo"];
[unarchiver finishDecoding];
// Verify that the restore was successful
[myBook list];
NSLog (@"%@\n%i\n%f", myFoo.strVal, myFoo.intVal, myFoo.floatVal);
}
return 0;
}
```

### Program 19.10 Output

![](img/5c938370611bc26a999128688b854a97_424_1.png)

```
----- Contents of: Steve's Address Book -----
Jamie Baker           jbaker@hitmail.com
Julia Kochan          jewls337@axlc.com
Stephen Kochan        steve@steve_kochan.com
Tony Iannino          tony.iannino@techfitness.com
-------------------------------------------
This is the string
12345
98.6
-------------------------------------------
```

输出验证了地址簿和你的 Foo 对象已成功从归档文件中恢复。

### 使用归档器复制对象

在 Program 18.2 中，你尝试复制一个包含可变字符串元素的数组，并了解了如何对数组进行浅拷贝。也就是说，实际的字符串本身并未被复制——只复制了对它们的引用。

你可以使用 Foundation 的归档功能来创建对象的深拷贝。例如，Program 19.11 通过将 dataArray 归档到缓冲区，然后对其进行解档，并将结果赋值给 dataArray2，从而将 dataArray 复制到 dataArray2。此过程不需要使用文件；归档和解档过程都可以在内存中完成。

### Program 19.11

点击此处查看代码图像

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSData    *data;
        NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
                                     [NSMutableString stringWithString: @"one"],
                                     [NSMutableString stringWithString: @"two"],
                                     [NSMutableString stringWithString: @"three"],
                                     nil
                                    ];

        NSMutableArray  *dataArray2;
        NSMutableString *mStr;

        // Make a deep copy using the archiver
        data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
        dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];

        mStr = dataArray2[0];
        [mStr appendString: @"ONE"];

        NSLog (@"dataArray: ");
        for ( NSString *elem in dataArray )
            NSLog (@"%@", elem);

        NSLog (@"\ndataArray2: ");
```

```
for ( NSString *elem in dataArray2 )
    NSLog (@"%@", elem);
}
return 0;
}
```

### Program 19.11 Output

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

输出验证了更改 dataArray2 的第一个元素不会影响 dataArray 的第一个元素。这是因为通过归档/解档过程创建了字符串的新副本。

Program 19.11 中的复制操作通过以下两行代码执行：

[点击此处查看代码图像](#)

```
data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];
```

你甚至可以避免中间赋值，使用单条语句执行复制，如下所示：

[点击此处查看代码图像](#)

```
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData:
    [NSKeyedArchiver archivedDataWithRootObject: dataArray]];
```

下次当你需要对对象或不支持 NSCopying 协议的对象进行深拷贝时，或许会想起这种技术。

## 练习

- 1. 在第 6 章“做决策”中，Program 6.10A 生成了一个素数表。修改该程序，将数字存储在一个 NSMutableArray 对象中。然后将生成的数组作为 XML 属性列表写入文件 primes.pl。检查文件的内容。

- 2. 编写一个程序，读取练习 1 中创建的 XML 属性列表，并将值存储在数组对象中。显示数组的所有元素，以验证恢复操作是否成功。

- 3. 修改 Program 19.2，以显示存储在 /Library/Preferences 文件夹中的某个 XML 属性列表（.plist 文件）的内容。

- 4. 编写一个程序，读取归档的 AddressBook，并根据命令行提供的名称查找条目，如下所示：

```
$ lookup gregory
```

# III：Cocoa、Cocoa Touch 和 iOS SDK

# 20. Cocoa 和 Cocoa Touch 简介

在本书中，你开发的程序都具有简单的用户界面。你依赖 `NSLog` 例程以简单文本行的形式显示输出。然而，尽管这个例程很有用，但其功能非常有限。当然，你在 Mac 或 iPhone 上使用的其他程序并不那么不友好。事实上，Mac 的声誉建立在其用户友好的对话框和易用性之上。幸运的是，Xcode 及其内置的用户界面设计工具正是在此处提供帮助。这种组合不仅为程序开发提供了一个强大的环境（包括编辑和调试工具，以及便捷的在线文档访问），还提供了一个轻松开发复杂图形用户界面（GUI）的环境。

为你的 Mac OS X 应用程序提供丰富用户体验支持的框架称为 Cocoa，它实际上由三个框架组成：你已经熟悉的 Foundation 框架；用于轻松存储和管理数据驱动数据的 Core Data 框架；以及 Application Kit (AppKit) 框架。最后一个框架提供与窗口、按钮、列表等相关的类。

### 框架层

通常使用图表来说明将最顶层的应用程序与底层硬件分隔开的不同层。图 20.1 描绘了其中一种表示。

![](img/5c938370611bc26a999128688b854a97_429_0.png)

图 20.1 应用程序层次结构

内核以设备驱动程序的形式提供与硬件的低级通信。它管理系统资源，包括调度程序执行、管理内存和电源，以及执行基本 I/O 操作。

正如其名称所暗示的，Core Services 提供比上层更低级或“核心”级别的支持。例如，在这里你可以找到对集合、网络、调试、文件管理、文件夹、内存管理、线程、时间和电源的支持。

应用程序服务层包括对打印和图形渲染的支持，包括 Quartz、OpenGL 和 QuickTime。

在你的应用程序下方直接是 Cocoa 层。如前所述，Cocoa 包括 Foundation、Core Data 和 AppKit 框架。Foundation 提供用于处理集合、字符串、内存管理、文件系统、归档等的类。AppKit 提供用于管理视图、窗口、文档以及 Mac OS X 闻名的丰富用户界面的类。

从这个描述来看，某些层之间似乎存在功能重复。集合同时存在于 Cocoa 和 Core Services 层中。然而，前者建立在后者的支持之上。此外，在某些情况下，一个层可以被绕过或“桥接”。例如，某些 Foundation 类（如处理文件系统的类）直接依赖 Core Services 层中的功能，从而绕过应用程序服务层。在许多情况下，Foundation 框架定义了较低级别 Core Services 层（主要用过程式 C 语言编写）中定义的数据结构的面向对象映射。

### Cocoa Touch

iPhone、iPod touch 和 iPad 等 iOS 设备包含运行缩减版 Mac OS X 的计算机。iOS 设备中存在的一些功能，例如加速度计和近接传感器，是这些设备特有的，在其他 Mac OS X 计算机（如 MacBook Pro 或 iMac）上找不到。

> 注意
> 
> 实际上，Mac 笔记本包含一个加速度计，以便在计算机掉落时可以停靠硬盘；但是，你无法直接从程序中访问此加速度计。

而 Cocoa 框架是为 Mac OS X 桌面和笔记本电脑应用程序开发设计的，Cocoa Touch 框架则是针对 iOS 设备的应用程序。

Cocoa 和 Cocoa Touch 都共享 Foundation 和 Core Data 框架。然而，UIKit 在 Cocoa Touch 下取代了 AppKit 框架，为许多相同类型的对象（如窗口、视图、按钮、文本字段等）提供支持。此外，Cocoa Touch 提供用于处理加速度计、陀螺仪、使用 GPS 和 Wi-Fi 信号进行三角定位以及触控驱动界面的类，并且还消除了不需要的类。

至此结束了对 Cocoa 和 Cocoa Touch 的简要概述。在下一章中，你将学习如何使用 iOS 软件开发工具包 (SDK) 中包含的模拟器为 iPhone 编写应用程序。





# 21. 编写 iOS 应用程序

在本章中，你将开发两个简单的 iPhone 应用程序。第一个应用程序说明了与使用 Xcode 内置的界面设计工具、建立连接以及理解 *委托、出口* 和 *动作* 相关的一些基本概念。对于第二个 iPhone 应用程序，你将构建一个分数计算器。它结合了你在开发第一个应用程序时所学的内容，以及你在本书其余部分所学的内容。你在这里学到的相同原理也可用于开发其他 iOS 设备的应用程序。

### iOS SDK

要编写 iPhone 应用程序，你必须安装 Xcode 和 iOS 软件开发工具包（SDK）。该 SDK 可从 Apple 网站免费获取。要下载 SDK，你必须先注册成为 Apple 开发者。该过程也是免费的。要获取相应链接，可以从 [Apple 开发者网站](developer.apple.com) 开始，然后导航到相应位置。熟悉该网站是个好主意。

本章的讨论基于 Xcode 5 和 iOS 7 的 iOS SDK。任一工具的更高版本都应与这里描述的内容兼容。如果你注意到屏幕与所示不同，可能使用的是不同版本的 Xcode。在这种情况下，请查看 [Objective-C 论坛](classroomM.com/objective-c) 获取最新信息。

### 你的第一个 iPhone 应用程序

第一个应用程序展示了如何在 iPhone 屏幕上放置一个黑色窗口，允许用户按下按钮，然后响应按钮按下显示一些文本。

> **注意**
> 第二个应用程序更有趣！你将使用第一个应用程序获得的知识来构建一个简单的计算器，用于执行分数运算。你可以使用本书前面使用过的 `Fraction` 类，以及修改后的 `Calculator` 类。这次，你的计算器需要知道如何处理分数。

让我们直接进入第一个程序。本章不涵盖所有细节；如前所述，这里根本没有足够的空间来做到这一点。相反，我们将一步步引导你，为你提供必要的基础，以便你可以借助单独的 Cocoa 或 iOS 编程教材自行探索和学习更多概念。

[图 21.1](Figure 21.1) 显示了你为 iPhone 开发并在 iPhone 模拟器上运行的第一个应用程序（稍后将详细介绍）。

![](img/5c938370611bc26a999128688b854a97_432_0.png)

### 图 21.1 第一个 iPhone 应用程序

此应用程序的设计是：当你按下标记为 1 的按钮时，相应的数字会出现在显示屏中（参见图 21.2）。它就只能做这些！这个简单的应用程序为第二个分数计算器应用程序奠定了基础。

![](img/5c938370611bc26a999128688b854a97_433_0.png)

### 图 21.2 iPhone 应用程序结果

到本书此时为止，如果你一直使用 Xcode 来输入和测试程序，那么你应该已经熟悉使用 Xcode 了。这次，我们还使用 Xcode 的一个功能，该功能允许你通过在类似 iPhone 屏幕的窗口中放置表格、标签和按钮等 UI 元素来设计用户界面（UI）。像任何强大的开发工具一样，这个功能需要一些时间来适应。

> **注意**
> 在 Xcode 4 发布之前，UI 是使用名为 Interface Builder 的单独应用程序设计的。

Apple 将 iPhone 模拟器作为 iOS SDK 的一部分分发。模拟器复制了你 iPhone 环境的大部分，包括主屏幕、Safari 网页浏览器、联系人应用程序等等。模拟器使调试应用程序变得容易得多；你不需要将应用程序的每个迭代下载到实际的 iPhone 设备上然后在那里进行调试。这可以节省大量时间和精力。

要在 iOS 设备上运行应用程序，你需要注册 iOS 开发者计划，并向 Apple 支付 99 美元的费用（截至撰写本文时）。作为回报，你将获得 iOS 开发证书的激活码，该证书允许你在 iOS 设备上测试和安装应用程序。不幸的是，如果不经过此过程，你无法开发应用程序（即使是为你自己的 iOS 设备）。请注意，本章开发的应用程序将在 iPhone 模拟器上加载和测试，而不是在 iPhone 设备上。

### 创建新的 iPhone 应用程序项目

让我们回到开发你的第一个应用程序。安装 iOS SDK 后，启动 Xcode 应用程序。选择 File，New，New Project。在 iOS 下（如果在左侧窗格中看不到此项，则表示你尚未安装 iOS SDK），单击 Application。你应该会看到类似图 21.3 所示的窗口。

![](img/5c938370611bc26a999128688b854a97_434_0.png)

### 图 21.3 启动新的 iOS 项目

这里，你可以看到为不同类型的应用程序提供起点的模板，如表 21.1 所总结。

| 应用程序类型 | 描述 |
|---|---|
| Master-Detail | 适用于使用导航控制器的应用程序。Contacts 是此类应用程序的示例。为 iPad 等大屏幕设备生成基于分割视图的应用程序。 |
| OpenGL Game | 适用于基于 OpenGL ES 图形的应用程序，例如游戏。 |
| Page-Based Application | 适用于使用页面视图控制器来管理页面显示的应用程序。 |
| Single View Application | 适用于从单个视图开始的应用程序。你在视图中绘图，然后在窗口中显示该视图。 |
| Tabbed Application | 适用于使用选项卡栏的应用程序。示例是 Music 应用程序。 |
| Utility Application | 适用于具有翻面视图的应用程序。Stock Quote 应用程序是此类应用程序的示例。 |
| Empty Application | 适用于仅以主 iPhone 窗口开始的应用程序。你可以将其用作任何应用程序的起点。 |
| SpriteKit Game | 适用于使用 SpriteKit 的应用程序。这为开发游戏应用程序提供了良好的起点。 |

### 表 21.1 iOS 应用程序模板

回到你的新建项目窗口，在最右上角的窗格中选择 Single View Application，然后单击 Next 按钮。为产品名称输入 iPhone_1，为组织名称和公司标识符输入你选择的任何内容，为类前缀输入 CM，并将设备设置为 iPhone。你的屏幕应类似于图 21.4。

> **注意**
> 你可能希望遵循常规路径，将 com.company 指定为公司标识符。这被称为反向域名，并构成了应用程序中所谓的包标识符的基础。

![](img/5c938370611bc26a999128688b854a97_436_0.png)

### 图 21.4 选择项目选项

单击 Next。你可以指定创建新项目文件夹的位置；不必担心 Source Control 复选框是否被选中。你的屏幕现在应类似于图 21.5。

![](img/5c938370611bc26a999128688b854a97_437_0.png)

### 图 21.5 指定存储项目文件夹的位置

现在，单击 Create。正如你从之前使用 Xcode 创建的项目中所知，现在为你创建了一个新项目，其中包含你想要使用的文件模板。图 21.6 显示了这一点，其中 iPhone_1 文件夹显示五个文件：CMAppDelegate.h、CMAppDelegate.m、CMViewController.h、CMViewController.m 和 CMViewController.xib。请注意，Xcode 为你创建的每个自定义类前都使用前缀字符 CM。大多数公司通常选择（通常为两个）字符作为前缀来命名其自定义类，这是惯例。你之前见过 Apple 在 NSArray 和 NSString 等类名前使用前缀字符 NS 的情况。

取决于你的设置和之前使用 Xcode 的情况，你的窗口可能不完全如图 21.6 所示。你可以选择按照当前布局的样子跟进，或者尝试使其更紧密地匹配图示。





![](img/5c938370611bc26a999128688b854a97_438_0.png)

图 21.6 新建 iOS 项目 iPhone_1

在 Xcode 窗口左上角（状态窗口之前），有一个下拉菜单，可让你选择运行应用程序的位置。因为我们不是开发直接在 iPhone 上运行的应用程序，所以你希望 SDK 设置为与 iPhone 模拟器一起运行。从下拉菜单中选择 iPhone Retina（4 英寸 64 位）模拟器，如图 21.7 所示。如果你想在较小的屏幕尺寸上测试应用程序，例如 iPhone 4 的 3.5 英寸屏幕，可以在此处选择。对于本练习，我们将只针对 4 英寸屏幕。

![](img/5c938370611bc26a999128688b854a97_439_0.png)

图 21.7 选择 iPhone 模拟器

## 输入你的代码

现在我们准备好修改一些项目文件了。请注意，为你创建了一个名为 `CMAppDelegate` 的类。你创建的每个新 iOS 应用程序都会创建一个 _应用程序委托_ 子类。通常，在这个类中包含控制应用程序执行的方法。这包括应用程序启动时、进入和离开后台时、系统告知其内存使用过多时以及终止时该做什么。本章中的两个示例都不会对这个类进行任何更改。

还为你创建了第二个类，名为 `CMViewController`。如你所见，Xcode 在相应的 `.h` 和 `.m` 文件中为你创建了接口和实现部分。视图控制器负责管理 iPhone 显示器上一个或多个“视图”的显示。本应用程序中只有一个视图，如图 21.1 所示。应用程序呈现许多不同的视图，因此拥有多个视图控制器来管理它们，这并不罕见。

因此，我们的视图控制器类将负责处理按下标记为 1 的按钮的事件。我们将在那里定义一个方法来响应该动作，当它在 iPhone 窗口中发生时，在我们的示例中，即按下按钮。你很快就会看到如何建立该事件与特定方法执行之间的连接。

你的对象还可以具有实例变量，其值对应于 iPhone 窗口中的某个控件，例如标签上的名称或可编辑文本框中显示的文本。这些被称为 _出口_，你将看到如何将实例变量连接到 iPhone 窗口中的实际控件（出口）。

对于我们的第一个应用程序，我们需要一个响应按下标记为 1 的按钮动作的方法。我们还需要一个出口变量，它包含（除其他信息外）要在 iPhone 窗口顶部创建的标签中显示的文本。

编辑文件 CMViewController.h 以添加名为 display 的新 UILabel 属性，并声明名为 click1 的操作方法来响应按钮的按下。你的接口文件应如程序 21.1 所示。（文件头部自动插入的注释行在此不显示。）

## 程序 21.1 CMViewController.h

单击此处查看代码图像

```
#import <UIKit/UIKit.h>

@interface CMViewController : UIViewController

@property (strong, nonatomic) IBOutlet UILabel *display;

- (IBAction) click1;

@end
```

请注意，iPhone 应用程序导入头文件 <UIKit/UIKit.h>。该头文件反过来导入其他 UIKit 头文件，类似于 Foundation.h 头文件导入你需要的其他头文件，例如 NSString.h 和 NSObject.h。

你添加了一个属于 UILabel 类的名为 display 的属性。这将是一个出口属性，它将连接到一个标签。当你设置此属性的文本字段时，它会更新窗口中标签的相应文本。为 UILabel 类定义的其他方法允许你设置和检索标签的各种属性，例如其颜色、行数和文本大小。

随着你深入了解 iOS 编程，你会想在接口中使用其他类，我们在此不予描述。其中一些类的名称能让你了解其用途：UITextField、UIFont、UIView、UITableView、UIImageView、UIImage、UISlider 和 UIButton。

display 属性是一个出口，在属性声明中，请注意使用 IBOutlet 标识符。IBOutlet 在 UIKit 头文件 UINibDeclarations.h 中实际上被 #define 为空。（也就是说，它在源文件中被预处理器字面替换为空。）然而，它是必需的，因为 Xcode 在读取你的头文件时会查找 IBOutlet，以确定哪些变量可以用作出口，并可以连接到接口中的相应 UI 元素。

click1 方法被定义为返回 IBAction 类型的值。（这在 UINibDeclarations.h 头文件中被定义为 void。）与 IBOutlet 类似，Xcode 在检查你的头文件时使用此标识符来识别可以用作操作的方法，即可以响应在用户界面编辑器中布置的控件激活时发生的事件的方法。

现在是时候修改你类的相应 CMViewController.m 实现文件了。在这里，你将为 `display` 属性合成访问器方法。
现在编辑你的实现文件，添加 `@synthesize` 指令和 `click1` 方法定义，如程序 21.1 所示。（请注意，Xcode 在你的实现文件中添加了一些“存根”方法，我们不会对其进行修改。）

## 程序 21.1 CMViewController.m

单击此处查看代码图像

```
#import "CMViewController.h"

@interface CMViewController ()

@end

@implementation CMViewController

@synthesize display;

- (IBAction) click1
{
    display.text = @"1";
}

- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view, typically from a nib.
}

- (void)didReceiveMemoryWarning
{
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can be recreated.
}

@end
```

请注意，Xcode 为你的类添加了一个类扩展，你可以使用它来定义私有方法和属性：

@interface ViewController ()

@end

私有方法是仅在类的实现部分内使用的方法。（第 11 章“类别和协议”介绍了类扩展。）

`click1` 方法通过设置 `UILabel` 的 `text` 属性，将出口变量 `display` 设置为字符串 `1`。在将按钮按下连接到此方法的调用后，它可以执行将 `1` 放入 iPhone 窗口显示区的所需操作。要建立连接，你现在必须学习如何使用 Xcode 内置的界面设计工具。

## 设计界面

在图 21.4 和 Xcode 主窗口中，请注意一个名为 Main.storyboard 的文件。故事板文件包含有关程序用户界面的信息，包括其窗口、按钮、标签、选项卡栏、文本字段等信息。它还可以描述程序执行过程中采取的操作所要进行的过渡信息（例如，如果有人按下选项卡栏上的第一个选项卡按钮会发生什么）。在过去，iOS 开发者传统上使用 XIB（或历史上称为 NIB）文件来设计用户界面。这仍然可以做，但故事板是 Xcode 创建的默认文件，并且比使用 XIB 文件更强大。

当然，你还没有用户界面！那是下一步。

从左侧窗格中选择 Main.storyboard 文件。这将使界面设计工具出现，如图 21.8 所示。右侧窗格显示 iPhone 的主窗口，默认情况下它是空的并且带有灰色背景。

![](img/5c938370611bc26a999128688b854a97_442_0.png)

图 21.8 UI 设计窗格

## 注意

此处描绘的窗口是针对 iPhone 5 提供的更长屏幕。如果你想编写也支持 iPhone 4（或更早型号）的应用程序，请考虑窗口的布局以适应较小的屏幕长度。

从“查看”菜单中选择“实用工具”，然后选择“显示属性检查器”。你的窗口应如图 21.9 所示以其显示格式之一出现。

![](img/5c938370611bc26a999128688b854a97_443_0.png)

图 21.9 查看实用工具窗格

（如果你想尝试将屏幕与图示匹配，请查看编辑器和视图栏中选定的各种选项。此图显示了最右上角窗格中的属性检查器和最右下角窗格中的对象库，处于图标视图模式。我们还折叠了“视图控制器场景”，即第二个最左侧窗格，以节省空间。）

我们要做的第一件事是将 iPhone 的窗口设置为浅灰色。为此，首先单击中间窗格中 iPhone 窗口内部。

如果你向下查看检查器窗格的“视图”部分，你会看到一个名为背景的属性。单击背景旁边白色填充矩形内部以调出颜色选择器


为您提供面板。选择浅灰色（Mercury）蜡笔，它会将检查器中背景属性旁边的矩形从白色改为灰色。

如果你查看中间的窗格（代表 iPhone 的窗口），你会发现它已变为灰色，如图 21.10 所示。

![](img/5c938370611bc26a999128688b854a97_444_0.png)

图 21.10 iPhone 的窗口变为灰色

你可以通过从对象库窗格将对象拖入 iPhone 窗口来在 iPhone 界面窗口中创建新对象。现在找到并拖动一个标签。当标签靠近窗口左侧、靠近顶部时释放鼠标，如图 21.11 所示。

![](img/5c938370611bc26a999128688b854a97_445_0.png)

图 21.11 添加标签

当你在窗口内移动标签时，会出现蓝色辅助线。有时它们可以帮助你将对象与窗口中先前放置的其他对象对齐。在其他时候，它们确保你的对象与其他对象以及窗口边缘之间的间距足够大，以符合 Apple 的人机界面指南。

你随时可以在将来的任何时候通过选择标签并将其拖到窗口内的另一个位置来重新定位标签。

现在让我们为这个标签设置一些属性。在你的 iPhone 窗口中，如果当前未选中，请点击你刚刚创建的标签将其选中。请注意，检查器窗格会提供有关窗口中当前选中对象的信息。

将标签的背景颜色更改为 Silver（或你选择的任何其他颜色），就像你将窗口的背景颜色更改为 Mercury 一样。我们不希望此标签默认显示任何文本，因此将 Text 值更改为空字符串。（也就是说，删除检查器窗格中显示的文本字段中的字符串 Label。）

对于 Alignment 属性，选择右对齐图标。通过将 Font 属性设置为 System 28.0 来增大文本大小。最后，让我们现在更改标签的大小。返回窗口，通过沿其角和边缘拉伸来简单调整标签大小。调整并重新定位标签，使其看起来如图 21.12 所示。

![](img/5c938370611bc26a999128688b854a97_446_0.png)

图 21.12 更改标签的属性和大小

现在我们要向界面添加一个按钮。从对象库窗格将一个圆角矩形按钮对象拖入你的界面窗口，将其放置在窗口的左下角附近，如图 21.13 所示。（将按钮的背景颜色设置为与你的标签匹配——在这种情况下，该颜色将是 Silver。）你可以通过两种方式之一更改按钮上的文本：双击按钮然后输入文本，或设置检查器窗格中 Title 字段的第二行。无论你选择哪种方式，都要使你的窗口与图 21.13 所示一致。

![](img/5c938370611bc26a999128688b854a97_447_0.png)

图 21.13 向界面添加按钮

现在我们有一个标签，希望将其连接到程序中的 `display` 实例变量，以便当我们在程序中设置该变量时，标签的文本将发生变化。

我们还有一个标记为 1 的按钮，我们希望将其设置为在每次按下时调用我们的 `click1` 方法。该方法将 `display` 的文本字段值设置为 1。由于该变量将连接到标签，标签随后将被更新。作为回顾，我们要设置的序列如下：

- 1. 用户按下标记为 1 的按钮。
- 2. 此事件导致 `click1` 方法被执行。
- 3. `click1` 方法将实例变量 `display` 的 text 属性更改为字符串 1。
- 4. 因为 `UILabel` 对象 `display` 连接到 iPhone 窗口中的标签，该标签将更新为相应的文本值，即值 1。

为了使此序列工作，我们只需建立两个连接。你可以用几种不同的方法来做，但这里我们只描述一种方法。

首先，让我们在最右侧窗格中显示源代码。为此，我们首先通过按下 View 下工具栏最右侧分组中的第三个图标来隐藏实用工具窗格。这会取消其高亮并关闭实用工具窗格。接下来，通过选择工具栏 Editor 分组中的中间图标（那个看起来像燕尾服的图标）在最右侧窗格中打开编辑器。你的 Xcode 窗口现在应类似于图 21.14 所示。如果显示的是实现文件而不是接口文件，请从最右侧窗格顶部显示的面包屑路径中选择后者。

![](img/5c938370611bc26a999128688b854a97_448_0.png)

图 21.14 与界面一起显示源代码

让我们将按钮连接到 IBAction 方法 click1。你可以按住 Control 键的同时点击按钮，并将屏幕上出现的蓝色线拖动到最右侧窗格中显示的 click1 方法（你可以将其拖到接口部分中声明的方法，或实现部分中定义的方法）。如图 21.15 所示。

![](img/5c938370611bc26a999128688b854a97_449_0.png)

图 21.15 为按钮添加动作

现在，让我们将 display 变量连接到标签。在 iPhone 窗口中选择标签，按住 Control 键，然后将出现的蓝色线拖动到接口文件中的 display 属性声明。如图 21.16 所示。

![](img/5c938370611bc26a999128688b854a97_450_0.png)

图 21.16 连接出口变量

当你释放鼠标时，连接即建立。

就这样；你完成了！从 Product 菜单中选择 Run，或从工具栏中按下 Play 按钮。如果一切顺利，程序将成功构建并开始执行。当执行开始时，你的程序将加载到 iPhone 模拟器中，该模拟器出现在你的计算机显示器上。模拟器窗口应如本章开头所示的图 21.1 所示。你可以通过简单点击按钮来在模拟器中模拟按下按钮。当你这样做时，我们概述的步骤序列和你建立的连接应该导致 1 出现在显示器的顶部，如图 21.2 所示。

## iPhone 分数计算器

下一个示例稍微复杂一些，但前一个示例中的概念同样适用于此。我们不会展示创建此示例的所有步骤，而是给出步骤摘要和设计方法概述。当然，我们也会展示所有代码。

首先，让我们看看应用程序是如何工作的。图 21.17 显示了应用程序在启动后在模拟器中的样子。

![](img/5c938370611bc26a999128688b854a97_451_0.png)

图 21.17 启动后的分数计算器

计算器应用程序允许你先输入分子，按下标记为 Over 的键，然后输入分母来输入分数。因此，要输入分数 2/5，你按 2，然后按 Over，再按 5。请注意，与其他计算器不同，这个计算器实际上会在显示器中显示分数，因此 2/5 显示为 2/5。

输入一个分数后，你通过按下相应标记的键 +、-、× 或 ÷ 来选择一个操作（加法、减法、乘法或除法）。

输入第二个分数后，你按下 = 键来完成操作，就像使用标准计算器一样。

> 注意
> 
> 此计算器设计为仅在两个分数之间执行单个操作。将此限制删除作为本章末尾的练习留给你。

按键时显示器会持续更新。图 21.18 显示了在输入分数 4/6 并按下乘法键后的显示器。

![](img/5c938370611bc26a999128688b854a97_452_0.png)

图 21.18 输入操作

图 21.19 显示了将分数 4/6 和 2/8 相乘的结果。请注意，结果 1/6 表示结果已被约分。




![](img/5c938370611bc26a999128688b854a97_453_0.png)

图 21.19 两个分数相乘的结果

## 启动新的分数计算器项目

对于第二个程序示例，你将从创建一个新项目开始。与之前一样，从新建项目窗口中选择“单视图应用”。将新项目命名为 Fraction_Calculator，并让我们使用 FC 作为类名的前缀字符。

项目创建完成后，这次你会注意到为你定义了两个类模板。FCAppDelegate.h 和 FCAppDelegate.m 定义了项目的应用程序委托类，而 FCViewController.h 和 FCViewController.m 定义了项目的视图控制器类。与本章第一个示例一样，所有工作都在这个后一个类中完成。

## 定义视图控制器

现在，让我们为视图控制器类 FCViewController 编写代码。我们从接口文件程序 21.2 开始。

### 程序 21.2 FCViewController.h 接口文件

单击此处查看代码图像

```
#import <UIKit/UIKit.h>

@interface FCViewController : UIViewController

@property (strong, nonatomic) IBOutlet UILabel *display;

- (void) processDigit: (int) digit;
- (void) processOp: (char) theOp;
- (void) storeFracPart;

// Numeric keys
- (IBAction) clickDigit: (UIButton *) sender;

// Arithmetic Operation keys
- (IBAction) clickPlus;
- (IBAction) clickMinus;
- (IBAction) clickMultiply;
- (IBAction) clickDivide;

// Misc. Keys
- (IBAction) clickOver;
- (IBAction) clickEquals;
- (IBAction) clickClear;

@end
```

有一些辅助变量用于构建分数（currentNumber、firstOperand 和 isNumerator）以及用于构建显示字符串（displayString）。还有一个 Calculator 对象（myCalculator），它可以执行两个分数之间的实际计算。我们将一个名为 clickDigit: 的单一方法关联起来，以处理按下 0–9 中的任何数字键。该方法接受一个参数，指示实际按下的数字键，如你不久将看到。最后，我们定义方法来处理存储要执行的操作（clickPlus、clickMinus、clickMultiply、clickDivide），在按下 = 键时执行实际计算（clickEquals），清除当前操作（clickClear），以及在按下 Over 键时将分子与分母分开（clickOver）。定义了几个方法（processDigit:、processOp: 和 storeFracPart）来协助上述工作。

程序 21.2 显示了此控制器类的实现文件。请注意，我们在实现部分中声明实例变量。我们本可以声明属性并综合它们。两种方法都可以。我们在此处采用的方法使实例变量保持私有，并清楚地说明它们在类中使用。

### 程序 21.2 FCViewController.m 实现文件

单击此处查看代码图像

```
#import "FCViewController.h"
#import "Calculator.h"

@implementation FCViewController
{
    char        op;
    int         currentNumber;
    BOOL        firstOperand, isNumerator;
    Calculator  *myCalculator;
    NSMutableString *displayString;
}

@synthesize display;

- (void) viewDidLoad {
    // Override point for customization after application launch
    firstOperand = YES;
    isNumerator = YES;
    displayString = [NSMutableString alloc stringWithCapacity: 40];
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
    else {
        myCalculator.operand2.denominator = currentNumber;
        firstOperand = YES;
    }

    currentNumber = 0;
}

-(IBAction) clickOver
{
    [self storeFracPart];
    isNumerator = NO;
    [displayString appendString: @"\""];
    display.text = displayString;
}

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
```

计算器窗口仍然只包含一个标签，与之前的应用程序一样，我们仍然将其称为 display。当用户逐个数字输入数字时，我们需要一路构建数字。变量 currentNumber 保存正在进行的数字，而 BOOL 变量 firstOperand 和 isNumerator 跟踪这是输入的第一个还是第二个操作数，以及用户当前是否正在输入该操作数的分子或分母。

当计算器上的数字按钮被按下时，我们设置它，以便将一些识别信息传递给 clickDigit: 方法来识别按下了哪个数字按钮。这是通过在属性检查器窗格中将按钮的 Tag 值设置为每个数字按钮的唯一值来完成的。在此情况下，我们希望将标记设置为相应的数字。因此，标记为 0 的按钮的标记将设置为 0，标记为 1 的按钮的标记将设置为 1，依此类推。发送到 clickDigit: 方法的 sender 参数是在 iPhone 窗口中按下的实际 UIButton 对象。通过访问此对象的 tag 属性，你可以检索按钮的标记值。这是在 clickDigit: 方法中完成的，如下所示：

单击此处查看代码图像

```
-(IBAction) clickDigit: (UIButton *) sender
{
    int digit = sender.tag;

    [self processDigit: digit];
}
```

程序 21.2 比第一个应用程序有更多的按钮。视图控制器实现文件中的大部分复杂性都围绕构建分数和显示它们。如前所述，当数字按钮 0–9 被按下时，操作方法 `clickDigit:` 将被执行。该方法调用 `processDigit:` 方法将数字附加到变量 `currentNumber` 中正在构建的数字的末尾。该方法还将数字添加到变量 `displayString` 中保存的当前显示字符串，并更新显示：

单击此处查看代码图像

```
-(void) processDigit: (int) digit
{
    currentNumber = currentNumber * 10 + digit;

    [displayString appendString:
        [NSString stringWithFormat: @
```

当按下 = 键时，将调用 `clickEquals` 方法来执行操作。计算器在两个分数之间执行操作，并将结果存储在其累加器中。这个累加器在 `clickEquals` 方法内部获取，结果被添加到显示中。

## 分数类

`Fraction` 类与本文中较早示例相比基本保持不变。添加了一个新的 `convertToString` 方法，用于将分数转换为其等效的字符串表示。程序 21.2 显示了 `Fraction` 接口文件，后面紧跟相应的实现文件。

### 程序 21.2 Fraction.h 接口文件

单击此处查看代码图像

```
#import <UIKit/UIKit.h>

@interface Fraction : NSObject

@property int numerator, denominator;

-(void)    print;
-(void)    setTo: (int) n over: (int) d;
-(Fraction *)  add: (Fraction *) f;
-(Fraction *)  subtract: (Fraction *) f;
-(Fraction *)  multiply: (Fraction *) f;
-(Fraction *)  divide: (Fraction *) f;
-(void)        reduce;
-(double)      convertToNum;
-(NSString *)  convertToString;

@end
```

### 程序 21.2 Fraction.m 实现文件

单击此处查看代码图像

```
#import "Fraction.h"
```





```objectivec
@implementation Fraction

@synthesize numerator, denominator;

-(void) setTo: (int) n over: (int) d
{
    numerator = n;
    denominator = d;
}

-(void) print
{
    NSLog(@"%i/%i", numerator, denominator);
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
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    // result will store the result of the addition
    Fraction *result = [[Fraction alloc] init];

    result.numerator = numerator * f.denominator +
                       denominator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}

-(Fraction *) subtract: (Fraction *) f
{
    // To sub two fractions:
    // a/b - c/d = ((a*d) - (b*c)) / (b * d)

    Fraction *result = [[Fraction alloc] init];
    result.numerator = numerator * f.denominator -
                       denominator * f.numerator;
    result.denominator = denominator * f.denominator;
    [result reduce];
    return result;
}

-(Fraction *) multiply: (Fraction *) f
{
    Fraction *result = [[Fraction alloc] init];

    result.numerator = numerator * f.numerator;
    result.denominator = denominator * f.denominator;
    [result reduce];

    return result;
}

-(Fraction *) divide: (Fraction *) f
{
    Fraction *result = [[Fraction alloc] init];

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
```

convertToString: 方法会检查分数的分子和分母，以生成更悦目的结果。如果分子和分母相等（但不为零），则返回 @"1"。如果分子为零，则返回字符串 @"0"。如果分母为 1，则它是一个整数：无需显示分母。

请回顾，在 `convertToString:` 内部使用的 `stringWithFormat:` 方法会根据格式字符串（类似于 `NSLog`）和逗号分隔的参数列表返回一个字符串。你通过用逗号分隔参数来向接受可变数量参数的方法传递参数，就像你将参数传递给 `NSLog` 函数时所做的那样。

## 处理分数的计算器类

接下来，是时候来看看 `Calculator` 类了。其概念与本书前面开发的同名类类似。不过，在此例中，我们的计算器必须知道如何处理分数。以下是我们新的 `Calculator` 类接口和实现文件。

## 程序 21.2 Calculator.h 接口文件

单击此处查看代码图像

```objectivec
#import <UIKit/UIKit.h>
#import "Fraction.h"

@interface Calculator : NSObject

@property (strong, nonatomic) Fraction *operand1;
@property (strong, nonatomic) Fraction *operand2;
@property (strong, nonatomic) Fraction *accumulator;

-(Fraction *) performOperation: (char) op;
-(void) clear;

@end
```

## 程序 21.2 Calculator.m 实现文件

单击此处查看代码图像

```objectivec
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
@end
```

## 设计用户界面

你将通过选择 Main.storyboard 文件并按图 21.17 所示布局按钮和标签来设计界面。（当然，你可以随心所欲地设计界面。）

将视图中布局的每个数字按钮与 clickDigit: 方法建立连接。为此，依次 Control-单击拖动每个按钮到视图控制器的接口或实现文件中的 clickDigit: 方法。另外，对于每个数字按钮，在检查器面板中将 Tag 值设置为与按钮标题对应的数字。例如，对于标记为 0 的数字按钮，将 Tag 值设置为 0；对于标记为 1 的数字按钮，将 Tag 值设置为 1，以此类推。

在 View 窗口中绘制其余按钮并建立相应的连接。就这样！你的界面设计已完成，分数计算器应用已准备就绪。

## 总结

图 21.20 显示了 Xcode 项目窗口，以便你可以查看与分数计算器项目相关的所有文件。

![](img/5c938370611bc26a999128688b854a97_463_0.png)

## 图 21.20 分数计算器项目文件

以下总结了你创建 iPhone 分数计算器应用所遵循的步骤：

- 1. 创建一个新的单视图应用程序。
- 2. 将 UI 代码输入到 FCViewController .h 和 .m 文件中。
- 3. 将 Fraction 和 Calculator 类添加到项目中。
- 4. 打开 Main.storyboard 以创建 UI。
- 5. 将主窗口的背景设置为浅灰色（Mercury）。
- 6. 创建一个标签和按钮，并将它们定位在 View 窗口内。
- 7. 从 View 窗口中创建的标签 Control-单击拖动到 UILabel IBOutlet 属性 display。
- 8. 从 View 窗口中的每个按钮 Control-单击拖动到相应的 `IBAction` 方法。对于每个数字按钮，你选择了 `clickDigit:` 方法。另外，对于每个数字按钮，你将 `tag` 属性设置为相应的数字 0–9，以便 `clickDigit:` 方法能识别按下了哪个按钮。

希望这篇关于开发 iOS 应用程序的简要介绍能为你编写自己的 iPhone 应用程序提供良好的开端。如前所述，UIKit 提供了许多功能，有很多内容等你去探索！

我们的分数计算器应用存在若干限制。其中许多限制将在随后的练习中得到解决。

## 练习

- 1. 向分数计算器应用添加一个“转换”按钮。按下按钮时，使用 `Fraction` 类的 `convertToNum` 方法生成分数结果的数值表示。将该结果转换为字符串并在计算器的显示屏中显示。

- 2. 修改分数计算器应用，以便在输入分子之前按下 – 键时可以输入负分数。

- 3. 如果为第一个或第二个操作数的分母输入零值，则在分数计算器的显示屏中显示字符串 `Error`。

- 4. 修改分数计算器应用，以便可以链式计算。例如，允许输入以下操作：

```
1/5 + 2/7 - 3/8 =
```

# 附录

## 附录 A. 术语表

本附录包含你将遇到的许多术语的非正式定义。其中一些术语直接与 Objective-C 语言本身相关，而另一些术语的词源则来自面向对象编程学科。在后一种情况下，提供了该术语专门应用于 Objective-C 语言时的含义。

### 抽象类
为方便创建子类而定义的类。实例是从子类创建的，而不是从抽象类创建的。另请参阅 [具体子类]。

### 访问器方法
用于获取或设置实例变量值的方法。使用访问器方法来设置和检索实例变量的值与数据封装的方法论一致。

### 应用程序工具包
用于开发应用程序用户界面的框架，其中包括菜单、工具栏和窗口等对象。它是 Cocoa 的一部分，更常被称为 AppKit。

### ARC
另请参阅 [自动引用计数]。

### 归档
将对象数据的表示转换为以后可以恢复（解档）的格式。

### 数组
值的有序集合。数组可以定义为基本 Objective-C 类型，并在 Foundation 中通过 `NSArray` 和 `NSMutableArray` 类作为对象实现。

### 自动引用计数 (ARC)
一项由编译器管理与对象关联的内存的功能。在 Xcode 4.2 之前，iOS 程序员需要使用手动技术来管理内存。这需要使用 `retain`、`release`、`autorelease` 和 `dealloc` 方法。

### 自动变量
在进入和退出语句块时自动分配和释放的变量。自动变量的作用域限于定义它们的块，且没有默认初始值。它们可选择性地由关键字 `auto` 修饰。

### 自动释放池
在 ARC 出现之前由 `NSAutoreleasePool` 类管理的对象。现在它通过 `@autoreleasepool` 指令实现。自动释放池会跟踪系统延迟释放的目标对象。对于 iOS 和 Cocoa 应用程序，这通常发生在运行循环结束时。

### 位字段
包含一个或多个指定位宽度的整数字段的结构。位字段可以


可以像其他结构体成员一样被访问和操作。

## 块

Apple, Inc. 添加到 C 语言的扩展。块具有类似函数的语法，在定义时会捕获其作用域内变量的值，并可以赋值给变量或作为参数传递给方法或函数。块可以被高效地分发到另一个线程或处理器上执行。

## 类别

在指定名称下分组在一起的一组方法。类别可以模块化类的方法定义，并可用于向现有类添加新方法。

## 字符串

以空字符结尾的字符序列。

## 类

一组可以访问这些变量的实例变量和方法。定义类后，可以创建该类的实例（即对象）。

## 类方法

在类对象上调用的方法（以加号 + 开头定义）。另请参阅实例方法。

## 类对象

标识特定类的对象。类名可以用作消息的接收者以调用类方法。在其他位置，可以在类上调用 `class` 方法来创建类对象。

## 类簇

一个抽象类，用于分组一组私有具体子类，并通过抽象类为用户提供简化的接口。

## Cocoa

一个由 Foundation、Core Data 和 Application Kit 框架组成的开发环境。

## Cocoa Touch

一个由 Foundation、Core Data 和 UIKit 框架组成的开发环境。

## 集合

Foundation 框架中的对象，可以是数组、字典或集合，用于对相关对象进行分组和操作。

## 编译时

源代码被分析并转换为称为目标代码的较低级别格式的时间。

## 组合类

由其他类的对象组成的类；通常用作子类化的替代方案。

## 具体子类

抽象类的子类。可以从具体子类创建实例。

## 符合

如果类采用了协议中的所有必需方法（无论是直接通过实现还是间接通过继承），则该类符合该协议。

## 常量字符串

一对双引号内封闭的字符序列。如果前面带有 @ 字符，则它定义了类型为 NSStringConstantString 的常量字符串对象。

## 数据封装

对象的数据存储在其实例变量中，并且仅由对象的方法访问的概念。这保持了数据的完整性。

## 委托

由另一个对象指示执行操作的对象。

## 指定初始化器

类中或子类中（通过向 super 发送消息）所有其他初始化方法都将调用的方法。

## 字典

在 Foundation 下使用 NSDictionary 和 NSMutableDictionary 类实现的键值对集合。

## 指令

在 Objective-C 中，以 at 符号 (@) 开头的特殊构造。@interface、@implementation、@end 和 @class 是指令的示例。

## 分布式对象

一个应用程序中的 Foundation 对象与另一个应用程序（可能在另一台机器上运行）中的 Foundation 对象进行通信的能力。

## 动态绑定

在运行时而不是在编译时确定要与对象一起调用的方法。

## 动态类型

在运行时而不是在编译时确定对象所属的类。另请参阅静态类型。

## 封装

另请参阅数据封装。

## 外部变量

另请参阅全局变量。

## 工厂方法

另请参阅类方法。

## 工厂对象

另请参阅类对象。

## 正式协议

一组使用 @protocol 指令声明的名称下分组在一起的相关方法。不同的类（不一定相关）可以通过实现（或继承）其所有必需方法来采用正式协议。另请参阅非正式协议。

## 转发

将消息及其关联参数发送到另一个方法以执行的过程。

## Foundation 框架

一组类、函数和协议的集合，构成了应用程序开发的基础，提供内存管理、文件和 URL 访问、归档以及使用集合、字符串、数字和日期对象等基本设施。

## 框架

一组相关的类、函数、协议、文档、头文件和其他资源的集合。例如，Cocoa 框架用于在 OS X 下开发交互式图形应用程序。

## 函数

由名称标识的语句块，可以按值接受一个或多个传递给它的参数，并可选择返回一个值。函数可以是定义它们的文件中的局部（静态）函数，也可以是全局函数，在这种情况下，它们可以从其他文件中定义的函数或方法调用。

## 垃圾回收

一种运行时内存管理系统，会自动释放未引用对象使用的内存。iOS 运行时环境不支持垃圾回收。

## gcc

自由软件基金会 (FSF) 开发的编译器的名称。gcc 支持多种编程语言，包括 C、Objective-C 和 C++。

## gdb

用于调试使用 gcc 编译的程序的标准调试工具。

## 获取器方法

检索实例变量值的访问器方法。另请参阅设置器方法。

## 全局变量

在任何方法或函数之外定义的变量，可以被同一源文件中的任何方法或函数访问，也可以被将该变量声明为 extern 的其他源文件访问。

## 头文件

包含常见定义、宏和变量声明的文件，使用 #import 或 #include 语句将其包含在程序中。

## id

可以保存指向任何类型对象的指针的通用对象类型。

## 不可变对象

值不可修改的对象。Foundation 框架中的示例包括 NSString、NSDictionary 和 NSArray 对象。另请参阅可变对象。

## 实现部分

类定义中包含相应接口部分（或协议定义指定）中声明的方法的实际代码（即实现）的部分。

## 非正式协议

作为类别声明的逻辑相关方法集，通常作为根类的类别。与正式协议不同，非正式协议中的所有方法不必全部实现。另请参阅正式协议。

## 继承

将方法和实例变量从类（从根对象开始）传递到子类的过程。

## 实例

类的具体表示。实例通常是通过向类对象发送 alloc 或 new 消息创建的对象。

## 实例方法

可以由类的实例调用的方法。另请参阅类方法。

## 实例变量

在接口部分（或从父类继承）中声明的、包含在对象的每个实例中的变量。实例方法可以直接访问其实例变量。

## Interface Builder

OS X 下用于为应用程序构建图形用户界面的工具。

## 接口部分

用于声明类、其超类、实例变量和方法的部分。对于每个方法，还会声明参数类型和返回类型。另请参阅实现部分。

## 国际化

另请参阅本地化。

## isa

所有对象继承的在根对象中定义的特殊实例变量。isa 变量用于在运行时标识对象所属的类。最近，它还被用于存储关于对象的其他信息。

## 链接

将一个或多个目标文件转换为可执行程序的过程。

## 局部变量

作用域限于定义它的块的变量。变量可以是方法、函数或语句块中的局部变量。

## 本地化

使程序适合在特定地理区域内执行的过程，

通常是通过将消息翻译成本地语言，并处理本地时区、货币符号、日期格式等事项来实现的。有时本地化仅用于指代语言翻译，而国际化一词则用于指代其余过程。

## message

发送到对象（接收者）的方法及其相关参数。

## message expression

用方括号括起来的表达式，用于指定对象（接收者）以及要发送给该对象的消息。

## method

属于某个类的过程，可以通过向类对象或该类的实例发送消息来执行。另请参阅类方法和实例方法。

## module

Xcode 5 中添加的一项功能，允许在项目中更方便、高效地包含框架和头文件。由 @import 指令支持。

## 可变对象

其值可以更改的对象。Foundation 框架支持可变和不可变数组、集合、字符串和字典。另请参阅不可变对象。

## nil

id 类型的对象，用于表示无效对象。其值定义为 0。可以向 nil 发送消息。

## 通知

向在特定事件发生时注册接收警报（通知）的对象发送消息的过程。

## NSObject

Foundation 框架下的根对象。

## 空字符

值为 0 的字符。空字符常量表示为 '\0'。

## 空指针

无效指针值，通常定义为 0。

## 对象

一组变量及其关联方法。可以向对象发送消息，以导致执行其某个方法。

## 面向对象编程

基于类和对象，并对这些对象执行操作的编程方法。

## 父类

另一个类继承自的类。也称为超类。

## 指针

引用另一个对象或数据类型的值。指针在内存中实现为特定对象或值的地址。类的实例是指向对象数据在内存中位置的指针。

## 多态性

不同类的对象接受相同消息的能力。

## 预处理器

一种程序，对源代码进行首次遍历，处理以 # 开头的行（这些行可能包含特殊的预处理器语句）。常见用途包括使用 `#define` 定义宏，使用 `#import` 和 `#include` 包含其他源文件，以及使用 `#if`、`#ifdef` 和 `#ifndef` 有条件地包含源代码行。

## 过程式编程语言

由过程和函数定义程序的语言，这些过程和函数对一组数据进行操作。

## 属性声明

一种为实例变量指定属性的方法，使编译器能够为实例变量生成无泄漏且线程安全的访问器方法。属性声明还可用于为将在运行时动态加载的访问器方法声明属性。

## 属性列表

以标准化格式表示不同类型对象的方式。属性列表通常以 XML 格式存储。

## 协议

类必须实现的一组方法列表，以符合或采用该协议。协议提供了一种在类之间标准化接口的方式。另请参阅 [正式协议](#) 和 [非正式协议](#)。

## 接收者

接收消息的对象。在被调用的方法内部，接收者可以称为 `self`。

## 引用计数

另请参阅 [保留计数](#)。

## 保留计数

对象被引用次数的计数。通过向对象发送 `retain` 消息来递增，通过向对象发送 `release` 消息来递减。

## 根对象

继承层次结构中最顶层且没有父类的对象。

## 运行时

程序执行时的时间；也负责执行程序指令的机制。

## 选择器

用于为对象选择要执行的方法的名称。编译后的选择器类型为 `SEL`，可以使用 @selector 指令生成。

## self

在方法内部用于引用消息接收者的变量。

## 集合

由 Foundation 中的 NSSet、NSMutableSet 和 NSCountedSet 类实现的唯一对象的无序集合。

## 设置器方法

设置实例变量值的访问器方法。另请参阅获取器方法。

## 语句

以分号结束的一个或多个表达式。

## 语句块

用一组花括号括起来的一个或多个语句。可以在语句块内声明局部变量，其作用域仅限于该块。

## 静态函数

使用 static 关键字声明的函数，只能由同一源文件中定义的其他函数或方法调用。

## 静态类型

在编译时显式标识对象所属的类。另请参阅动态类型。

## 静态变量

作用域限于定义它的块或模块的变量。静态变量的默认初始值为 0，并在方法或函数调用之间保留其值。

## 结构

一种聚合数据类型，可以包含不同类型的成员。结构可以赋值给其他结构，作为参数传递给函数和方法，并由它们返回。

## 子类

也称为 *子类*，子类从其父类或超类继承方法和实例变量。

## super

在方法中用于引用接收者父类的关键字。

## 超类

特定类的父类。另请参阅 super。

## 合成方法

编译器为你自动创建的设置器或获取器方法。它已添加到 Objective C 2.0 语言中。

## UIKit

用于为 iOS 设备开发应用程序的框架。除了提供用于处理窗口、按钮和标签等常规 UI 元素的类之外，它还定义了用于处理设备特定功能（如加速度计和触摸界面）的类。UIKit 是 Cocoa Touch 的一部分。

## Unicode 字符

一种用于表示包含多达数百万个字符的字符集中字符的标准。`NSString` 和 `NSMutableString` 类用于处理包含 Unicode 字符的字符串。

## 联合体

一种聚合数据类型，例如包含共享同一存储区域的成员的结构。任何给定时间，只有一个成员可以占用该存储区域。

## Xcode

用于 OS X 和 iOS 程序开发的编译和调试工具。

## XML

可扩展标记语言。OS X 上生成的属性列表的默认格式。

## 附录 B. 通讯录示例源代码

供您参考，以下是您在第二部分“Foundation 框架”中使用的通讯录示例的完整接口和实现文件。其中包括 AddressCard 和 AddressBook 类的定义。您应该在系统上实现这些类；然后扩展类定义，使其更加实用和强大。这是您学习该语言并熟悉构建程序、使用类和对象以及使用 Foundation 框架的绝佳方式。

### AddressCard 接口文件

点击此处查看代码图像

```
#import <Foundation/Foundation.h>

@interface AddressCard : NSObject <NSCopying, NSCoding>

@property (nonatomic, copy) NSString *name, *email;

- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail;
- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail;
- (NSComparisonResult) compareNames: (id) element;

- (void) print;

@end
```

### AddressBook 接口文件

点击此处查看代码图像

```
#import <Foundation/Foundation.h>
#import "AddressCard.h"

@interface AddressBook: NSObject <NSCopying, NSCoding>

@property (nonatomic, copy) NSString *bookName;
@property (nonatomic, strong) NSMutableArray *book;

- (id) initWithName: (NSString *) name;
- (void) sort;
- (void) sort2;
- (void) addCard: (AddressCard *) theCard;
- (void) removeCard: (AddressCard *) theCard;
- (NSUInteger) entries;
- (void) list;
- (AddressCard *) lookup: (NSString *) theName;

@end
```

### AddressCard 实现文件




```objective-c
#import "AddressCard.h"

@implementation AddressCard

@synthesize name, email;

- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    self.name = theName;
    self.email = theEmail;
}

// Compare the two names from the specified address cards
- (NSComparisonResult) compareNames: (id) element
{
    return [name compare: [element name]];
}

- (void) print
{
    NSLog (@"-------------------------------------------");
    NSLog (@"|");
    NSLog (@"| %-31s |", [name UTF8String]);
    NSLog (@"| %-31s |", [email UTF8String]);
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|     O                 O     |");
    NSLog (@"-------------------------------------------");
}

- (id) copyWithZone: (NSZone *) zone
{
    id newCard = [[[self class] allocWithZone: zone] init];
    [newCard assignName: name andEmail: email];
    return newCard;
}

- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = theName;
    email = theEmail;
}

- (void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}

- (id) initWithCoder: (NSCoder *) decoder
{
    name = [decoder decodeObjectForKey: @"AddressCardName"];
    email = [decoder decodeObjectForKey: @"AddressCardEmail"];
    return self;
}
@end
```

## AddressBook 实现文件

[点击此处查看代码图片]()

```objective-c
#import "AddressBook.h"

@implementation AddressBook

@synthesize book, bookName;

// set up the AddressBook's name and an empty book
-(instancetype) initWithName: (NSString *) name
{
    self = [super init];

    if (self) {
        bookName = [NSString stringWithString: name];
        book = [NSMutableArray array];
    }

    return self;
}

-(instancetype) init
{
    return [self initWithName: @"Unnamed Book"];
}

// Write our own book setter to create a mutable copy
-(void) setBook: (NSArray *) theBook
{
    book = [theBook mutableCopy];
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
         return [obj1 name] compare: [obj2 name]];
     }];
}

-(void) addCard: (AddressCard *) theCard
{
    [book addObject: theCard];
}

-(void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}

-(NSUInteger) entries
{
    return [book count];
}

-(void) list
{
    NSLog(@"========== Contents of: %@ =========", bookName);

    for ( AddressCard *theCard in book )
    NSLog(@"%-20s %-32s", [theCard.name UTF8String],
        [theCard.email UTF8String]);

    NSLog(@"==============================================");
}

// lookup address card by name – assumes an exact match
-(AddressCard *) lookup: (NSString *) theName
{
    for ( AddressCard *nextCard in book )
    if ( [nextCard name] caseInsensitiveCompare: theName) == NSOrderedSame )
        return nextCard;

    return nil;
}

-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject:bookName forKey: @"AddressBookBookName"];
    [encoder encodeObject:book forKey: @"AddressBookBook"];
}

-(id) initWithCoder: (NSCoder *) decoder
{
    bookName = [decoder decodeObjectForKey: @"AddressBookBookName"];
    book = [decoder decodeObjectForKey: @"AddressBookBook"];

    return self;
}

// Method for NSCopying protocol
-(id) copyWithZone: (NSZone *) zone
{
    id newBook = [[[self class] allocWithZone: zone] init];

    [newBook setBookName: bookName];

    // The following will do a shallow copy of the address book
    [newBook setBook: book];

    return newBook;
}
```

# Index

### Symbols

- +（加法）运算符；54-58
- &（地址）运算符；278
- +=（赋值）运算符；64
- =（赋值）运算符；64-65, 74
- -=（赋值）运算符；64
- *（星号），42
- @（at符号），20, 317
- &（按位与）运算符；215
- |（按位或）运算符；216
- ^（按位异或）运算符；216-217
- ^（插入符号），267
- :（冒号），123
- ,（逗号）运算符；299
- /* */ 注释语法；19
- // 注释语法；19
- { }（花括号），20
- --（递减）运算符；78, 291-294
- /（除法）运算符；54-58
- $（美元符号），16
- .（点）运算符；135-136
- “（双引号），132
- ==（等于）运算符；74
- >（大于）运算符；74
- >=（大于或等于）运算符；74
- ++（递增）运算符；78, 291-294
- *（间接）运算符；278
- <<（左移）运算符；218-219
- <（小于）运算符；74
- <=（小于或等于）运算符；74
- &&（逻辑与）运算符；101
- !（逻辑非）运算符；121
- ||（逻辑或）运算符；101
- -（减号），35
- %（取模）运算符；60-61
- *（乘法）运算符；54-58
- !=（不等于）运算符，74
- ~（按位取反）运算符，217-218
- #（井号），237
- ?（问号），123
- >>（右移）运算符，219-220
- ;（分号），84
- -（减法）运算符，54
- ~（波浪号），378
- -（一元负号）运算符，58-60
- _（下划线），34, 201

### A

- 绝对值，计算，94
- 抽象类，176, 485
- 访问
- 实例变量，45-49
- 带点运算符的属性，135-136
- 访问器方法
- 定义，485
- 说明，48-49
- 合成的访问器，133-135, 201-202, 491
- add: 方法，139-143, 149-151, 411
- 加法（+）运算符，54-58
- addObject: 方法，359, 370
- 地址（&）运算符，278
- 通讯录程序，2
- 自定义归档，442-445
- 定义，344-347
- 编码-解码方法，438-441
- 快速枚举，347-348
- @implementation 部分，345-346
- @implementation 部分，495-498
- @interface 部分，345, 494
- lookup: 方法，349-351
- removeCard: 方法，352-355
- sortedArrayUsingComparator: 方法，357
- sortUsingComparator: 方法，358-359
- sortUsingSelector: 方法，355-359
- AddressCard 类
- 定义，338-341
- @implementation 部分，339-342
- @implementation 部分，494-495
- @interface 部分，338-339, 493
- 合成的方法，341-344
- 条目
- 查找，349-351
- 删除，352-355
- 排序，355-359
- 快速枚举，347-348
- 概述，338
- 源代码，493-498

### AddressBook class

- 自定义归档，442-445
- 定义，344-347
- 编码/解码方法，438-441
- 快速枚举，347-348
- @implementation 部分，345-346
- @implementation 部分，495-498
- @interface 部分，345, 494
- lookup: 方法，349-351
- removeCard: 方法，352-355
- sortedArrayUsingComparator: 方法，357
- sortUsingComparator: 方法，358-359
- sortUsingSelector: 方法，355-359

### AddressCard class

- 定义，338-341
- @implementation 部分，339-342
- @implementation 部分，494-495
- @interface 部分，338-339, 493
- 合成的方法，341-344

### addresses

- 内存地址，296-297
- URL 地址，从中读取文件，403-404

- 算法，最大公约数（gcd），86-87
- allKeys 方法，365
- alloc 方法，40

### allocation

- 实例，40
- 内存，135-137
- 对象，149-151, 162-163
- allocF 方法，205-206
- allocWithZone: 方法，425
- 替代名称，分配给数据类型，210-211
- AND 运算符
- &（按位与），215
- &&（逻辑与），101
- anyObject 方法，370
- 追加文件，402-403
- appendString: 方法，333
- AppKit，307, 485
- 应用程序包，404-405
- Application Kit，307, 485
- Application Services 层，450
- 应用程序模板，457
- ARC（自动引用计数），41
- @autoreleasepool 块，417-418
- 定义，486
- 说明，415
- 与非 ARC 编译的代码一起使用，418
- 强变量，415-416
- 弱变量，416-417
- archiveRootObject: 方法，434
- 归档
- 使用它复制对象，446-447
- 定义，431, 485
- 编码/解码方法，435-442
- 与 NSData 一起使用，442-445
- 与 NSKeyedArchiver 一起使用，434-435
- 与 XML 属性列表一起使用，431-433
- 参数
- 参数类型，263-265
- 命令行参数，300-302
- 函数参数，259-261
- 方法参数
- 声明，36-37
- 局部变量，144
- 没有参数名的方法，139
- 多个参数，137-143
- arguments 方法，396
- 算术运算符



- 二元算术运算符，54-58
- 整数和浮点数转换，61-63
- 整数运算，58-60
- 取模（%）运算符，60-61
- 优先级，54-58
- 类型转换运算符，63-64
- 一元负号（-）运算符，58-60
- **数组方法，359**
- **数组**
  - 数组对象
    - 通讯录示例。参见[通讯录程序](#)
    - 定义，331-337
    - NSValue 类，359-361
  - 字符数组，255-256
  - 声明，252-254
  - 定义，485
  - 初始化，254-255
  - 局限性，297
  - 多维数组，256-258
  - NSArray 类，311
  - 传递给方法/函数，265-266
  - 指向数组的指针，284-294
    - 自增和自减运算符，291-294
    - 指向字符串的指针，289-291
    - valuesPtr 示例，284-288
- **arrayWithCapacity: 方法，359**
- **arrayWithContentsOfFile: 方法，407, 433**
- **arrayWithObjects: 方法，334, 360**
- 赋值运算符，64-65, 74
- 星号（*），42, 54-58
- at 符号（@），20, 317
- AT&T 贝尔实验室，1
- attributesOfItemAtPath: 方法，378
- 自动垃圾回收，409
- 自动局部变量，261
- 自动引用计数（ARC）。参见[ARC（自动引用计数）](#)
- 自动变量，486
- autorelease 消息，410
- 自动释放池，20, 410-412, 486
- @autoreleasepool，20, 410, 417-418

- availableData 方法，398

## B

- 反斜杠（\），22
- 八进制（octal）表示法，54
- 十六进制（hexadecimal）表示法，54
- 二元算术运算符，54-58
- 绑定，动态，182-184, 487
- 位运算符
  - 二进制、十进制和十六进制等效值，214
  - 按位与（&），215
  - 按位或（|），216
  - 按位异或（^），216-217
  - 左移（<<）运算符，218-219
  - 按位取反（~）运算符，217-218
  - 右移（>>）运算符，219-220
  - 表，213
- 位域，486
- 按位与（&）运算符，215
- 按位或（|）运算符，216
- 按位异或（^）运算符，216-217
- 块。另请参阅语句
  - @autoreleasepool 块，417-418
  - 定义，486, 490
  - 详解，266-270
- BOOL 数据类型，122-123
- 布尔变量，118-123
- 大括号（{}），20
- break 语句，91
- 缓冲区，读取文件到/从，383-384
- 包（应用程序），404-405
- 按钮，添加，466-468

## C

- C 编程语言，1
- calculate: 方法，144
- calculateTriangularNumber 方法，259-261
- 计算器。参见分数计算器
- Calculator 类，65-67, 480-482
  - @implementation 部分，481-482
- @interface 部分，481
- capitalizedString 方法，332
- 插入符号（^），216-217, 267
- 区分大小写，19, 34
- caseInsensitiveCompare: 方法，322, 332
- @catch 块，192-194
- 类别
  - 最佳实践，229
  - 类扩展，228-229
  - 定义，223-228
  - 定义，486
  - 详解，223-232
  - MathOps，223-228
- CGPoint 数据类型，274
- CGRect 数据类型，274
- CGSize 数据类型，274
- changeCurrentDirectoryPath: 方法，385
- char 字符，317
- char 数据类型，52-53
- 字符数组，255-256
- 字符串对象。参见字符串对象
- characterAtIndex: 方法，332
- 子类，153-155
- clang 编译器，17-18
- @class 指令，163-167
- 类扩展，228-229
- 类方法，29, 35, 486
- 类对象。参见对象
- 类
  - 抽象类，176, 485
  - 添加到项目，127-130
  - AddressBook
    - 自定义归档，442-445
    - 定义，344-347
    - 编码/解码方法，438-441
    - 快速枚举，347-348
    - @implementation 部分，345-346
    - @implementation 部分，495-498
    - @interface 部分，345, 494
    - lookup: 方法，349-351
    - removeCard: 方法，352-355
    - sortedArrayUsingComparator: 方法，357
    - sortUsingComparator: 方法，358-359
    - sortUsingSelector: 方法，355-359
  - AddressCard
    - 定义，338-341
    - @implementation 部分，339-342
    - @implementation 部分，494-495
    - @interface 部分，338-339, 493
    - 合成方法，341-344
  - Calculator，65-67, 480-482
    - @implementation 部分，481-482
    - @interface 部分，481
  - 类别
    - 最佳实践，229
    - 类扩展，228-229
    - 定义，223-228
    - 定义，486
    - 详解，223-232
  - 子类，153-155
  - 类扩展，228-229
  - CMAppDelegate，460
  - CMViewController，460-462
  - Complex，179-182
  - 组合类，486
  - 具体子类，486
  - 定义
    - Fraction 示例，30-33
    - @implementation 部分，37, 127-133
    - @interface 部分，33-37, 127-133
    - 程序部分，39-45
  - 定义，486
  - 动态绑定，182-184
  - 通过继承扩展
    - @class 指令，163-167
    - 类拥有其对象，167-171
    - 详解，158-162
    - 对象分配，162-163
  - FCViewController，471-477
- Fraction，30-33, 477-480
  - add: 方法，139-143, 149-151, 411
  - 添加到项目，127-130
  - allocF 方法，205-206
  - convertToNum 方法，95-98
  - count 方法，205-206
  - 数据封装，45-49
  - @implementation 部分，37, 131-132, 141-142, 146-147, 478-480
  - initWith:over: 方法，197-200
  - 实例变量，访问，45-49
  - @interface 部分，33-37, 130-131, 141, 146, 477
  - 程序部分，39-45
  - SetTo:over: 方法，137-139
- 继承，153-157, 488
- 实例
  - 分配，40
  - 定义，488
  - 详解，28-30
  - 初始化，40
- 局部变量
  - 详解，143-144
  - 方法参数，144
  - 静态变量，144-148
- 方法。另请参阅特定方法
  - 访问器方法，48-49, 133-135
  - 参数，36-37, 137-143, 144
  - 类方法与实例方法，29, 35
  - 声明，35-37
  - 详解，28-30
  - 不带参数名的方法，139
  - 重写，171-175
  - 返回值，36
  - self 关键字，148-149
  - 语法，28-29
- MusicCollection，374-375
- 命名约定，34-35
- NSArray，311
  - 归档，431-433
  - 定义，331-337
  - 方法，360
- NSBundle，404-405
- NSCountedSet，370
- NSData，383-384, 431-433, 442-445
- NSDictionary
  - 归档，431-433
  - 定义，362-363
  - 枚举，364-365
  - 方法，365
- NSFileHandle，377, 398-403
- NSFileManager，377
  - 目录枚举，387-389
  - 目录管理，384-387
  - 文件管理，378-383
- NSIndexSet，371-372
- NSKeyedArchiver，434-435
- NSMutableArray
  - 定义，331-337
  - 方法，359
- NSMutableDictionary
  - 定义，362-363
  - 枚举，364-365
  - 方法，365
- NSMutableString，326-333
- NSNumber，311-317, 431-433
- NSProcessInfo，394-398
- NSSet，367-370
- NSString
  - 归档，431-433
  - description 方法，318-319
  - 可变对象与不可变对象，319-326
  - NSLog 函数，317-318
- NSURL，403-404
- NSValue，359-361
- 对象
  - 分配，149-151
  - 从方法返回，149-151
- 父类，153-155, 489
- Playlist，374-375
- 多态性，179-182, 489
- 属性，使用点运算符访问，135-136
- Rectangle，158-171
- 返回有关信息，187-192
- 根类，153
- Song，374-375
- Square，160-162, 234-235
- 子类，490
- 超类，491
- XYPoint，162-165
- classroomM.com/objective-c，5
- clickDigit: 方法，476, 482
- closeFile 方法，398
- 簇，486
- CMAppDelegate 类，460
- CMViewController 类，460-462
- Cocoa
  - 定义，307, 486
  - 发展，1
  - 框架层，449-450
- Cocoa Touch，307, 450-451, 486
- 集合
  - 定义，486
  - 集合，490
- 冒号（:），123
- 逗号（,）运算符，299
- 命令行工具，16
- 命令行参数，300-302
- 注释，19-20
- compare: 方法，315, 322, 332
- 比较字符串对象，322
- 编译
  - 条件编译，245-248
  - 使用 Terminal，16-18
  - 使用 Xcode，8-15
- 编译时间，184-185, 486
- 编译器
  - gcc，488
  - LLVM Clang Objective-C 编译器，17-18
- Complex 类，179-182
- 组合类，486
- 组合对象，234-235
- 复合字面量，297-298
- 复合关系测试，101-104
- 具体子类，486
- 条件编译，245-248
- 条件运算符，123-125
- 符合，487
- conformsToProtocol: 方法，232
- 常量字符串，487
- 常量
  - 定义的名称，237-244
  - 定义，51
  - PI，238-239
  - TWO_PI，239-241
- containIndex: 方法，372
- containsObject: 方法，360, 369-370
- contentsAtPath: 方法，378, 384
- contentsEqualAtPath: 方法，378
- contentsOfDirectoryAtPath: 方法，377, 387-389
- continue 语句，91
- 转换（数据类型）
  - 转换规则，211-213
  - 整数和浮点数转换，61-63
- convertToNum 方法，95-98
- copy 方法，419-421
- 复制，419
  - 文件
    - 使用 NSFileHandle 类，399-402
    - 使用 NSProcessInfo 类，394-398
  - 对象
    - 使用归档器，446-447
    - copy 方法，419-421
    - 深拷贝，422-424, 446-447
    - mutableCopy 方法，419-421
    - <NSCopying> 协议，424-426
    - 在 setter/getter 方法中，427-429
    - 浅拷贝，422-424
- copyItemAtPath: 方法，378, 385





### copyString 函数，293-294

### copyWithZone: 方法，425-426，428

### Core Data，307

### Core Services 层，449

### count 方法，205-206，360，365，372

### countForObject: 方法，370

### Cox, Brad J.，1

### createDirectoryAtPath: 方法，385

### createFileAtPath: 方法，378，384

### 花括号 ({})，20

### currentDirectoryPath 方法，385

### 自定义归档，442-445

## D

### 数据封装，45-49，487

### data 方法，443

### 数据类型
- 参数类型，263-265
- 为其指定别名，210-211
- BOOL，122-123
- CGPoint，274
- CGRect，274
- CGSize，274
- char，52-53
- 转换
  - 转换规则，211-213
  - 整数和浮点数转换，61-63
- 确定其大小，299-300
- 动态类型
  - 参数和返回类型，186-187
  - 定义，487
  - 说明，182-184
  - 使用的方法，187-189
- 枚举数据类型，207-210
- 说明，51
- float，52
- id，54，304
  - 定义，488
  - 动态类型和绑定，182-183，186-187
  - 静态类型，185-186
- int，20，51-52。另请参见整数
- 整数和浮点数转换，61-63
- 指向其的指针，277-281
- 限定符，53-55
- 返回类型，263-265
- 静态类型，185-186，490
- 数据类型表，55

### dataWithContentsOfURL: 方法，404

### 日期结构
- 定义，270-273
- 初始化，273-274

### 调试
- gdb 工具，488
- Xcode 项目，14-15

### 决策构造，93。另请参见循环
- 布尔变量，118-123
- 条件运算符，123-125
- if 语句
  - 复合关系测试，101-104
  - else if 构造，105-115
  - 说明，93-98
  - if-else 构造，98-101
  - 嵌套 if 语句，104-105
- switch 语句，115-118

### 声明。另请参见定义
- 参数类型，263-265
- 数组，252-254
- 方法，35
  - 参数，36-37
  - 返回值，36
- 返回类型，263-265
- 强变量，415-416
- 弱变量，416-417

### decodableIntForKey: 方法，442

### decodeObject: 方法，436

### 编写解码方法，435-442

### 递减 (--) 运算符，78，291-294

### 深拷贝，422-424，446-447

### #define 语句，237-244

### 已定义名称，237-244

### 定义。另请参见声明
- 数组对象，331-337
- 类别，223-228
- 类扩展，228-229
- 类
  - AddressBook 类，344-347
  - AddressCard 类，338-341
  - Fraction 类，30-33
  - @implementation 部分，37，127-133
  - @interface 部分，33-37，127-133
  - 程序部分，39-45
- 指针
  - 指向数据类型，277-281
  - 指向结构，281-283
- 协议，230-233
- 字符串对象，317-318
- 结构，270-276

### 委托
- 定义，487
- 协议，233

### deleteCharactersInRange: 方法，329，333

### 删除文件，379

### denominator 方法，46-48

### description 方法，318-319

### 指定初始化器，487

### Objective-C 的发展，1-2

### 字典对象
- 创建，362-363
- 枚举，364-365
- NSDictionary 方法，365
- NSMutableDictionary 方法，365

### dictionaryWithCapacity: 方法，365

### dictionaryWithContentsOfFile: 方法，433

### dictionaryWithContentsOfURL: 方法，404

### dictionaryWithObjectsAndKeys: 方法，364-365

### 数字的各位反转，89-90

### 指令
- @autoreleasepool，20，410
- @catch，192-194
- @class，163-167
- 定义，487
- @finally，194
- @import，245
- @optional，231
- @property，133
- @protocol，232
- @selector，188-189
- @synthesize，134，201
- @throw，194
- @try，192-194

### 目录。另请参见文件
- 常见 iOS 目录，393
- 枚举，387-389
- 使用 NSFileManager 类管理，384-387

### 创建分发表，296

### 显示变量值，22-25

### 分布式对象，487

### 除算 (/) 运算符，54-58

### do 语句，89-90

### Foundation 框架文档，307-310

### Documents 目录，393

### 美元符号 ($)，16

### 点 (.) 运算符，135-136

### 双引号 (")，132

### doubleValue 方法，332

### 下载
- iOS SDK (软件开发工具包)，453
- Xcode，8

### Drawing 协议，231-233

### 动态绑定，182-184，487

### 动态类型
- 参数和返回类型，186-187
- 定义，487
- 说明，182-184
- 使用的方法，187-189

## E

### #elif 语句，245-247

### else if 构造，105-115

### #else 语句，245-247

### 空应用程序模板，457

### 封装，45-49，487

### encodeIntForKey: 方法，442

### encodeWithCoder: 方法，436-442

### 编写编码方法，435-442

### #endif 语句，245-247

### enum 关键字，207

### 枚举数据类型，207-210

### enumerateKeysAndObjectsUsingBlock: 方法，360

### enumerateObjectsUsingBlock: 方法，360

### 枚举
- 字典的枚举，364-365
- 目录的枚举，387-389
- 快速枚举，347-348

### enumeratorAtPath: 方法，385-389

### environment 方法，396

### 等于 (==) 运算符，74

### 事件循环和内存分配，135-137

### 异常处理，192-194

### exchange 函数，284

### 通过继承扩展类
- @class 指令，163-167
- 拥有其对象的类，167-171
- 说明，158-162
- 对象分配，162-163

### 可扩展标记语言 (XML)。另请参见 XML (可扩展标记语言)

### 扩展 (类)，228-229

### extern 变量。另请参见全局变量

## F

### 工厂方法。另请参见类方法

### 工厂对象。另请参见对象

### 快速枚举，347-348

### FCViewController 类，471-477
- @implementation 部分，473-476
- @interface 部分，472

### 生成斐波那契数，253-254

### fileExistsAtPath: 方法，378，385

### fileHandleForReadingAtPath: 方法，398

### fileHandleForUpdatingAtPath: 方法，398

### fileHandleForWritingAtPath: 方法，398

### 文件扩展名，12

### 文件
- 追加，402-403
- 应用程序包，404-405
- 使用 NSFileHandle 类的基本文件操作，377，398-403
- 复制
  - 使用 NSFileHandle 类，399-402
  - 使用 NSProcessInfo 类，394-398
- 删除，379
- 目录
  - 常见 iOS 目录，393
  - 枚举，387-389
  - 使用 NSFileManager 类管理，384-387
- 文件扩展名，12
- 头文件，488
- main.m，13
- 使用 NSFileManager 类管理，377-383
- 移动，382
- 路径
  - 基本路径操作，389-392
  - 路径实用函数，393
  - 路径实用方法，392-394
- 读取/写入缓冲区，383-384
- 移除，382
- 系统文件，20
- Web 文件，使用 NSURL 类读取，403-404
- xib 文件，462

### @finally 指令，194

### finishEncoding 消息，444

### 第一个 iPhone 应用程序
- 应用程序模板，457
- CMAppDelegate 类，460
- CMViewController 类，460-462
- 界面设计，462-469
  - 按钮，466-468
  - 标签，464-465
- 概述，453-469
- 项目，创建，456-459

### firstIndex 方法，372

### float 数据类型，52，61-63

### floatValue 方法，332

### fnPtr 指针，363-365

### for 语句
- 执行顺序，75
- 说明，72-79
- 无限循环，84
- 键盘输入，79-83
- 嵌套循环，81-83
- 语法，73-75
- 变体，83-84

### 正式协议，487

### 论坛，classroomM.com/objective-c，5

### 转发，487

### forwardInvocation: 方法，189

### Foundation 框架
- 通讯簿程序。另请参见通讯簿程序
- 归档
  - 使用其复制对象，446-447
  - 定义，431
  - 编码/解码方法，435-442
  - 使用 NSData，442-445
  - 使用 NSKeyedArchiver，434-435
  - 使用 XML 属性列表，431-433

### 数组对象
- 通讯簿示例。另请参见通讯簿程序
- 定义，331-337

### 类
- 抽象类，176
- NSArray，311，331-337，360
- NSBundle，404-405
- NSCountedSet，370
- NSData，383-384，442-445
- NSFileHandle，377，398-403
- NSFileManager，377-387
- NSIndexSet，371-372
- NSKeyedArchiver，434-435
- NSMutableArray，331-337，359
- NSMutableSet，367-370




- NSMutableString，326-333
- NSNumber，311-317
- NSProcessInfo，394-398
- NSSet，367-370
- NSString，317-331
- NSURL，403-404
- NSValue，359-361
- Cocoa，449-450
- Cocoa Touch，450-451
- 对象复制，419
  - copy 方法，419-421
  - 深度复制，422-424
  - mutableCopy 方法，419-421
  - <NSCopying> 协议，424-426
  - 在 setter/getter 方法中，427-429
  - 浅复制，422-424
- 定义，487
- 字典对象
  - 创建，362-363
  - 枚举，364-365
  - NSDictionary 方法，365
  - NSMutableDictionary 方法，365
- 目录
  - 枚举，387-389
  - 使用 NSFileManager 类管理，384-387
- 文档，307-310
- 练习，373-375
- 说明，307
- 文件路径
  - 基本路径操作，389-392
  - 路径实用函数，393
  - 路径实用方法，392-394
- 文件，377-378
  - 追加，402-403
  - 应用程序包，404-405
  - 使用 NSFileHandle 类的基本文件操作，398-403
  - 使用 NSFileHandle 类复制，399-402
  - 使用 NSProcessInfo 类复制，394-398
  - 删除，379
  - 使用 NSFileManager 类管理，378-383
  - 移动，382
  - 移除，382
  - Web 文件，使用 NSURL 类读取，403-404

- 内存管理
  - ARC（自动引用计数），415-418
  - 自动释放池，20
  - 说明，407-408
  - 垃圾回收，409, 488
  - 手动引用计数，409-415
- 数字对象，311-317
- 集合对象
  - NSCountedSet 类，370
  - NSIndexSet，371-372
  - NSMutableSet，367-370
  - NSSet，367-370
- 字符串对象
  - 比较，322
  - 定义，317-318
  - description 方法，318-319
  - 说明，317
  - 不可变字符串，319-326
  - 连接，321
  - 可变字符串，326-330
  - NSLog 函数，317-318
  - NSString 方法，331-332
  - 子字符串，323-326
  - 测试相等性，322
- 分数计算器
  - Calculator 类，480-482
    - @implementation 部分，481-482
    - @interface 部分，481
  - 创建项目，471
  - FCViewController 类，471-477
    - @implementation 部分，473-476
    - @interface 部分，472
  - Fraction 类，477-480
    - @implementation 部分，478-480
    - @interface 部分，477
  - 概述，469-470
  - 总结，483-484
  - 用户界面设计，482
- Fraction 类，30-33, 477-480
- add: 方法，139-143, 149-151, 411
- 添加到项目，127-130
- allocF 方法，205-206
- convertToNum 方法，95-98
- count 方法，205-206
- 数据封装，45-49
- @implementation 部分，37, 131-132, 138, 146-147, 478-480
- initWithOver: 方法，197-200
- 实例变量，访问，45-49
- @interface 部分，33-37, 130-131, 141, 146, 477
- 程序部分，39-45
- setToOver: 方法，137-139
- Fraction.h 接口文件，130-131
- Fraction.m 实现文件，131-132
- FractionTest 项目
- Fraction.h 接口文件，130-131
- Fraction.m 实现文件，131-132
- main.m，127-128
- 输出，133
- 框架层，449-450
- 框架，487。另请参阅 Foundation 框架
- FSF（自由软件基金会），1
- 函数。另请参阅 方法
  - 参数，259-261
  - 指针，283-284
  - copyString，293-294
  - 定义，487
  - 交换，284
  - 说明，258-259
  - gcd，261-263
  - 局部变量，259-261
  - 最小值，265-266
  - NSFullUserName，393
  - NSHomeDirectory，392-393
  - NSHomeDirectoryForUser，393
  - NSLog，317-318
  - NSSearchPathForDirectoriesInDomains，393
  - NSTemporaryDirectory，391-393
  - NSUserName，393
  - 传递数组给，265-266
  - 函数指针，295-296
  - qsort，296
  - 返回值，261-265
  - 静态函数，490

## G

- 垃圾回收，409, 488
- gcc，488
- gcd（最大公约数），计算，86-87, 261-263
- gcd 函数，261-263
- gdb，488
- Getter 方法
  - 在其中复制对象，427-429
  - 定义，488
  - 说明，48-49
  - 合成，133-135, 201-202
- 全局变量
  - 定义，488
  - 作用域，202-204
- globallyUniqueString 方法，396
- GNU 通用公共许可证，1
- GNUStep，1
- goto 语句，298
- 大于 (>) 运算符，74
- 大于或等于 (>=) 运算符，74
- 最大公约数 (gcd)，计算，86-87, 261-263

## H

- 处理异常，192-194
- hasPrefix: 方法，332
- hasSuffix: 方法，332
- 头文件，488
- 帮助
  - classroomM.com/objective-c，5
  - Foundation 框架文档，307-310
  - Mac OS X 参考库，309
  - Quick Help 面板，309-310
- 十六进制（基数 16）表示法，54
- Objective-C 的历史，1-2
- hostName 方法，396
- 连字符 (-)，35

## I

- id 数据类型，54, 304
  - 定义，488
  - 动态类型和绑定，182-183, 186-187
  - 静态类型，185-186
- #if 语句，245-247
- if 语句
  - 复合关系测试，101-104
  - else if 构造，105-115
  - 说明，93-98
  - if-else 构造，98-101
  - 嵌套 if 语句，104-105
- #ifdef 语句，245-247
- if-else 构造，98-101
- #ifndef 语句，245-247
- 不可变对象
  - 定义，488
  - 不可变字符串，319-326
- @implementation 部分，37
- AddressBook 类，345-346, 495-498
- AddressCard 类，494-495
- Calculator 类，481-482
- Complex 类，180
- 定义，488
- FCViewController 类，473-476
- Fraction 类，127-133, 138, 141-142, 146-147, 478-480
- @import 指令，245
- #import 语句，244-245
- 自增 (++) 运算符，78, 291-294
- indexesOfObjectsPassingTest: 方法，372
- indexesOfObjectsPassingTest: 方法，372
- indexLessThanIndex: 方法，372
- indexOfObject: 方法，360
- indexOfObjectPassingTest: 方法，360, 371
- indexSet 方法
- 间接 (*) 运算符，278
- 无限循环，84
- 非正式协议，233–234, 488
- 继承
  - 定义，488
  - 说明，153–158
  - 使用继承扩展类，158–171
- init 方法，40, 197
  - 重写，198
- 初始化
  - 数组，254–255
  - 指定初始化器，487
  - 实例，40
  - 对象，197–200
  - 结构，273–274
- initWithCapacity: 方法，333, 359, 365, 370
- initWithCoder: 方法，436–442
- initWithContentsOfFile: 方法，332
- initWithContentsOfURL: 方法，332
- initWithName: 方法，346
- initWithObjects: 方法，370
- initWithObjectsAndKeys: 方法，365
- initWith:over: 方法，197–200
- initWithString: 方法，332
- insertObject:，359
- insertString: 方法，333
- insertString:atIndex: 方法，329
- 安装，Xcode 命令行工具，16
- 实例方法，29, 35, 488
- 实例变量，38
  - 访问，45–49
  - 定义，488
  - 作用域，202
  - 在结构中存储，303
- 实例
  - 分配，40
  - 定义，488
  - 说明，28–30
  - 使用扩展类
    - @class 指令，163–167
    - 拥有其对象的类，167-171
    - 说明，158-162
    - 对象分配，162-163
    - 初始化，40
- instancesRespondToSelector: 方法，187
- int 数据类型，20, 51-52。另请参阅 整数
- 整数
  - 算术，58-60
  - 计算绝对值，94
  - 转换，61-63
  - int 数据类型，20, 51-52
  - NSInteger，313
  - integerValue 方法，332
- Interface Builder，488
- 界面设计（第一个 iPhone 应用程序），462-469
  - 按钮，466-468
  - 标签，464-465
- @interface 部分，33-37
- AddressBook 类，345, 494
- AddressCard 类，338-339, 493
- Calculator 类，481
- 类名，34-35
- 定义，488
- FCViewController 类，472
- Fraction 类，127-133, 141, 146, 477
- 方法声明，35
  - 参数，36-37
  - 类方法与实例方法，35
  - 返回值，36
- 国际化。另请参阅 本地化
- intersect: 方法，369
- intersectSet: 方法，370
- intersectsSet: 方法，370
- intNumber 方法，313
- intValue 方法，332
- iOS 应用程序，453
  - 应用程序模板，457
  - 第一个 iPhone 应用程序，453-469
    - CMAppDelegate 类，460
    - CMViewController 类，460-462




- 接口设计, 462-469
- 概述, 453-456
- 项目, 创建, 456-459
### 分数计算器
- Calculator 类, 480-482
- 创建项目, 471
- FCViewController 类, 471-477
- Fraction 类, 477-480
- 概述, 469-470
- 总结, 483-484
- 用户界面设计, 482
- iOS SDK, 453

- iOS SDK (软件开发工具包), 2, 453
- iPhone 应用程序。参见 iOS 应用程序
- IS_LOWER_CASE 宏, 243
- isa 变量, 488

- isEqual: 方法, 353
- isEqualToNumber: 方法, 315
- isEqualToSet: 方法, 370
- isEqualToString: 方法, 322, 332
- isKindOfClass: 方法, 187
- isMemberOfClass: 方法, 187
- isReadableFileAtPath: 方法, 378
- isSubclassOfClass: 方法, 187
- isSubsetOfSet: 方法, 370
- isWritableFileAtPath: 方法, 378

## J-K
- 连接字符串, 321
- 键控归档, 434-435
- keyEnumerator 方法, 365
- keysSortedByValueUsingSelector: 方法, 365
### 关键字
- enum, 207
- main, 20
- self, 148-149
- static, 144-148
- __strong, 416
- super, 490
- __weak, 417

## L
- 标签, 添加, 464-465
- lastIndex 方法, 372
- lastObject 方法, 360
- lastPathComponent 方法, 391-392
- 层 (框架), 449-450
- 闰年, 确定, 102-103
- 左移 (<<) 运算符, 218-219
- length 方法, 332
- 小于 (<) 运算符, 74
- 小于或等于 (<=) 运算符, 74
- Library/Caches 目录, 393
- Library/Preferences 目录, 393
- 链接, 488
- LinuxSTEP, 1
- list 方法, 348
- 字面量, 复合, 297-298
- LLVM Clang Objective-C 编译器, 17-18
### 局部变量
- 定义, 489
- 说明, 143-144
- 函数参数, 259-261
- 方法参数, 144
- 静态变量, 144-148
- 本地化, 489
- 逻辑 AND (&&) 运算符, 101
- 逻辑非 (!) 运算符, 121
- 逻辑 OR (||) 运算符, 101
- long 限定符, 53
- 查找通讯录条目, 349-351
- lookup: 方法, 349-351, 371-372
### 循环
- break 语句, 91
- continue 语句, 91
- do 语句, 89-90
- 说明, 71-72
- for 语句
  - 执行顺序, 75
  - 说明, 72-84
- 无限循环, 84
- 键盘输入, 79-83
- 嵌套循环, 81-83
- 语法, 73-75
- 变体, 83-84
- while 语句, 84-89

## M
- **M_PI**, 239
- **Mac OS X 参考库**, 309
### 宏
- IS_LOWER_CASE, 243
- MakeFract, 243
- MAX, 243
- SQUARE, 242-243
- TO_UPPER, 244
- **main 关键字**, 20
- **mainBundle 方法**, 405
- **main.m**, 13
- **MakeFract 宏**, 243
- **makeObjectsPerformSelector: 方法**, 360
- **手动内存管理规则**, 414-415
### 手动引用计数
- 自动释放池, 410-412
- 事件循环和内存分配, 135-137
- 说明, 409-410
- 手动内存管理规则, 414-415
- **主从式应用程序模板**, 457
- **MathOps 类别, 定义**, 223-228
- **MAX 宏**, 243
- **member: 方法**, 370
- **memberDeclarations (@implementation 部分)**, 37
- **内存地址, 指向**, 296-297
### 内存管理
- ARC (自动引用计数)
  - @autoreleasepool 块, 417-418
  - 说明, 415
  - 与非 ARC 编译的代码一起使用, 418
  - 强变量, 415-416
- 弱变量, 416-417
- 自动释放池, 20
- 说明, 407-408
- 垃圾回收, 409, 488
### 手动引用计数
- 自动释放池, 410-412
- 事件循环和内存分配, 135-137
- 说明, 409-410
- 手动内存管理规则, 414-415
### 消息
- autorelease, 410
- 定义, 489
- finishEncoding, 444
- 消息表达式, 489
- release, 409
- retain, 409
- methodDefinitions (@implementation 部分), 38
### 方法。另请参阅 函数
- 访问器方法
  - 定义, 485
  - 说明, 48-49
  - 合成的访问器, 133-135, 201-202, 491
- add:, 139-143, 149-151, 411
- 添加到类
  - @class 指令, 163-167
  - 拥有其对象的类, 167-171
  - 说明, 158-162
  - 对象分配, 162-163
- addObject:, 359, 370
- allKeys, 365
- alloc, 40
- allocF, 205-206
- allocWithZone:, 425
- anyObject, 370
- appendString:, 333
- archiveRootObject:, 434
- 参数, 396
  - 局部变量, 144
  - 没有参数名的方法, 139
  - 多个参数, 137-143
- 指针, 283-284
- 数组, 359
- arrayWithCapacity:, 359
- arrayWithContentsOfFile:, 407, 433
- arrayWithObjects:, 334, 360
- attributesOfItemAtPath:, 378
- availableData, 398
- calculate:, 144
- calculateTriangularNumber, 259-261
- capitalizedString, 332
- caseInsensitiveCompare:, 322, 332
- changeCurrentDirectoryPath:, 385
- characterAtIndex:, 332
- 类方法与实例方法, 29, 35, 486-488
- clickDigit:, 476, 482
- closeFile, 398
- compare:, 315, 322, 332
- conformsToProtocol:, 232
- containsIndex:, 372
- containsObject:, 360, 369-370
- contentsAtPath:, 378, 384
- contentsEqualAtPath:, 378
- contentsOfDirectoryAtPath:, 377, 387-389
- convertToNum, 95-98
- copy, 419-421
- copyItemAtPath:, 378, 385
- copyWithZone:, 425-428
- count, 205-206, 360, 365, 372
- countForObject:, 370
- createDirectoryAtPath:, 385
- createFileAtPath:, 378, 384
- currentDirectoryPath, 385
- data, 443
- dataWithContentsOfURL:, 404
- 声明, 35
  - 参数, 36-37
  - 返回值, 36
- decodeIntForKey:, 442
- decodeObject:, 436
- 定义, 489
- deleteCharactersInRange:, 329, 333
- description, 318-319
- dictionaryWithCapacity:, 365
- dictionaryWithContentsOfFile:, 433
- dictionaryWithContentsOfURL:, 404
- dictionaryWithObjectsAndKeys:, 364-365
- doubleValue, 332
- encodeIntForKey:, 442
- encodeWithCoder:, 436-442
- 编码/解码方法, 435-442
- enumerateKeysAndObjectsUsingBlock:, 365
- enumerateObjectsUsingBlock:, 360
- enumeratorAtPath:, 385-389
- 环境, 396
- 说明, 28-30, 304
- fileExistsAtPath:, 378, 385
- fileHandleForReadingAtPath:, 398
- fileHandleForUpdatingAtPath:, 398
- fileHandleForWritingAtPath:, 398
- firstIndex, 372
- floatValue, 332
- forwardInvocation:, 189
- 获取器
  - 在其中复制对象, 427-429
  - 定义, 488
  - 说明, 48-49
  - 合成, 133-135, 201-202
- globallyUniqueString, 396
- hasPrefix:, 332
- hasSuffix:, 332
- hostName, 396
- indexesOfObjectsPassingTest:, 372
- indexesPassingTest:, 372
- indexLessThanIndex:, 372
- indexOfObject:, 360
- indexOfObjectPassingTest:, 360, 371
- indexSet
- init, 40, 197
  - 重写, 198
- initWithCapacity:, 333, 359, 365, 370
- initWithCoder:, 436-442
- initWithContentsOfFile:, 332
- initWithContentsOfURL:, 332
- initWithName:, 346
- initWithObjects:, 370
- initWithObjectsAndKeys:, 365
- initWith:over:, 197-200
- initWithString:, 332
- insertObject:, 359
- insertString:, 333
- insertString:atIndex:, 329
- instancesRespondToSelector:, 187
- integerValue, 332
- intersect:, 369
- intersectSet:, 370
- intersectsSet:, 370
- intNumber, 313
- intValue, 332
- isEqual:, 353
- isEqualToNumber:, 315
- isEqualToSet:, 370
- isEqualToString:, 322, 332
- isKindOfClass:, 187
- isMemberOfClass:, 187
- isReadableFileAtPath:, 378
- isSubclassOfClass:, 187
- isSubsetOfSet:, 370
- isWritableFileAtPath:, 378
- keyEnumerator, 365
- keysSortedByValueUsingSelector:, 365
- lastIndex, 372
- lastObject, 360
- lastPathComponent, 391
- length, 332
- list, 348
- lookup:, 349-351, 371-372
- lowercaseString, 332
- mainBundle, 405
- makeObjectsPerformSelector:, 360
- member:, 370




- minusSet:，370
- moveItemAtPath:，378，385
- mutableCopy，419-421
- mutableCopyWithZone:，425
- new，49
- numberWithInt:，315
- numberWithInteger:，315
- objectAtIndex:，334，360
- objectEnumerator，365，370
- objectForKey:，363-365
- offsetInFile，398
- operatingSystem，396
- operatingSystemName，396
- operatingSystemVersionString，396
- overriding，171-175
- 将数组传递给它，265-266
- pathComponents，392
- pathExtension，391-392
- pathsForResourcesOfType:，405
- pathWithComponents:，392
- performSelector:，187-189
- print，369
- processDigit:，476
- processIdentifier，396
- processInfo，396
- processName，396
- rangeOfString:，325，329
- readDataToEndOfFile，398
- reduce，143-144
- removeAllObjects，365，370
- removeItemAtPath:，378，385
- removeObject:，359，370
- removeObjectAtIndex:，359
- removeObjectForKey:，365
- replaceCharactersInRange:，333
- replaceObject:，424
- replaceObjectAtIndex:，359
- replaceOccurrencesOfString:withString:options:range:，330，333
- respondsToSelector:，187，189
- 从其中返回对象，149-151

- seekToEndOfFile，398
- seekToFileOffset:，398
- self 关键字，148-149
- set:，139
- setAttributesOfItemAtPath:，378
- setDenominator:，39，41
- setEmail:，340
- setName:，340
- setName:andEmail:，343
- setNumerator:，39-41
- setNumerator:andDenominator: 方法，137
- setObject:，365
- setProcessName:，396
- setString:，330，333
- 设置器
  - 在其中复制对象，427-429
  - 定义，490
  - 说明，48-49
  - 合成，133-135，201-202
- setTo:over:，137-139
- setWithCapacity:，370
- setWithObjects:，369-370
- sortedArrayUsingSelector:，360
- sortedArrayUsingComparator:，357，360
- sortUsingComparator:，358-359
- sortUsingSelector:，355-359
- string，332
- stringByAppendingPathComponent:，391-392
- stringByAppendingPathExtension:，392
- stringByAppendingString:，321
- stringByDeletingLastPathComponent:，392
- stringByDeletingPathExtension:，392
- stringByExpandingTildeInPath:，392
- stringByResolvingSymlinksInPath:，392
- stringByStandardizingPath:，392
- stringWithCapacity:，333
- stringWithContentsOfFile:，332，433
- stringWithContentsOfURL:，332
- stringWithFormat:，319，332
- stringWithString:，329，332，424

- substringFromIndex:，325，332
- substringToIndex:，325，332
- substringWithRange:，325，332
- 语法，28-29
- truncateFileAtOffset:，398
- unarchiveObjectWithFile:，435
- union:，369
- unionSet:，370
- uppercaseString，332
- URLWithString:，403
- UTF8String，332
- writeData:，398
- writeToFile:，360
- writeToFile:atomically:，431-432
- minimum 函数，265-266
- 减号 (-)，35，54，58-60
- minusSet: 方法，370
- 模块，311，489
- 取模 (%) 运算符，60-61
- moveItemAtPath: 方法，378，385
- 移动文件，382
- 多维数组，256-258
- 方法的多个参数，137-143，139
- 乘法 (*) 运算符，54-58
- MusicCollection 类，374-375
- 可变对象
  - 定义，489
  - NSMutableArray 类
    - 定义，331-337
    - 方法，359
  - NSMutableDictionary 类
    - 定义，362-363
    - 枚举，364-365
    - 方法，365
  - NSMutableSet 类，367-370
  - NSMutableString 类，326-333
- mutableCopy 方法，419-421
- mutableCopyWithZone: 方法，425
- myFraction 变量，39

## N

- \n (换行符)，22
- 名称
  - 分配给数据类型，210-211
  - 类名，34-35
  - 定义的名称，237-244
- 原生应用程序，2
- 嵌套 for 循环，81-83
  - 嵌套 if 语句，104-105
- new 方法，49
- 换行符，22
- NeXT Software，1
- NEXTSTEP，1
- nib 文件，462
- nil 对象，489
- 不等于 (!=) 运算符，74
- 通知，489
- NSArray 类，311
  - 归档，431-433
  - 定义，331-337
  - 方法，360
- NSBundle 类，404-405
- NSCopying 协议，230-231
  - <NSCopying> 协议，424-426
- NSCountedSet 类，370
- NSData 类，383-384，431-433，442-445
- NSDate 类，归档，431-433
- NSDictionary 类
  - 归档，431-433
  - 定义，362-363
  - 枚举，364-365
  - 方法，365
- NSFileHandle 类，377，398-403
- NSFileManager 类，377
  - 目录枚举，387-389
  - 目录管理，384-387
  - 管理，378-383
- NSFullUserName 函数，393
- NSHomeDirectory 函数，392-393
- NSHomeDirectoryForUser 函数，393
- NSIndexSet 类，371-372
- NSInteger，313
- NSKeyedArchiver 类，434-435
- NSLog 例程，317-318
  - 显示文本，21-22
  - 显示变量值，22-25
- NSMutableArray 类
  - 定义，331-337
  - 方法，359
- NSMutableDictionary 类
  - 定义，362-363
  - 枚举，364-365
  - 方法，365
- NSMutableSet 类，367-370
- NSMutableString 类，326-331
- NSNumber 类，311-317，431-433
- NSObject，489
- NSPathUtilities.h，389-392
- NSProcessInfo 类，394-398
- NSSearchPathForDirectoriesInDomains 函数，393
- NSSet 类，367-370
- NSString 类
  - 归档，431-433
  - description 方法，318-319
  - 说明，317
  - 可变对象与不可变对象，319-326
  - NSLog 函数，317-318
- NSTemporaryDirectory 函数，391-393
- NSURL 类，403-404
- NSUserName 函数，393
- NSValue 类，359-361
- 空字符，489
- 空指针，489
- 空语句，298-299
- 数字
  - 判断奇偶，93-98
  - 斐波那契数，生成，253-254
  - 整数
    - 算术，58-60
    - 计算绝对值，94
    - 转换，61-63
    - int 数据类型，20，51-52
    - 整数和浮点数转换，61-63
    - 数字对象，311-317
    - 素数，生成，119-123
    - 反转数字，89-90
    - 三角数，生成，259-261
  - numberWithInt: 方法，315
  - numberWithInteger: 方法，315
  - numerator 方法，46-48，71-82

## O

- 对象变量，303
- objectAtIndex: 方法，334，360
- objectEnumerator 方法，365，370
- objectForKey: 方法，363-365
- 面向对象编程，489
- 对象
  - 分配，149-151，162-163
  - 归档
    - 使用归档复制对象，446-447
    - 定义，431，485
    - 编码/解码方法，435-442
    - 与 NSData，442-445
    - 与 NSKeyedArchiver，434-435
    - 与 XML 属性列表，431-433
  - 数组对象
    - 地址簿示例。参见地址簿程序
    - 定义，331-337
  - 类对象，486
  - 复合对象，234-235
  - 复制，419
    - 与归档器，446-447
    - copy 方法，419-421
    - 深拷贝，422-424，446-447
    - mutableCopy 方法，419-421
    - <NSCopying> 协议，424-426
    - 在 setter/getter 方法中，427-429
  - 浅拷贝，422-424
  - 定义，486，489
  - 字典对象
    - 创建，362-363
    - 枚举，364-365
    - NSDictionary 方法，365
    - NSMutableDictionary 方法，365
  - 分布式对象，487
  - 说明，27-28
  - 不可变对象
    - 定义，488
    - 不可变字符串，319-326
  - 初始化，197-200
  - 可变对象，326-330，489
  - nil 对象，489
  - NSObject，489
  - 数字对象，311-317
  - 从方法返回，149-151
  - 根对象，490
  - 集合对象
    - NSCountedSet 类，370
    - NSIndexSet，371-372
    - NSMutableSet，367-370
    - NSSet，367-370
  - 字符串对象
    - 比较，322
    - 定义，317-318
    - description 方法，318-319
    - 说明，317
    - 不可变字符串，319-326
    - 连接，321
    - 可变字符串，326-330
    - NSLog 函数，317-318
    - NSMutableString 方法，331-333
    - NSString 方法，331-332
    - 子字符串，323-326
    - 测试相等性，322
- 八进制（基数 8）表示法，54
- offsetInFile 方法，398
- 按位取反 (~) 运算符，217-218
- OOP (面向对象编程)，489
- OpenGL 游戏应用程序模板，457
- OPENSTEP，1
- operatingSystem 方法，396
- operatingSystemName 方法，396
- operatingSystemVersionString 方法，396
- 运算符
  - 地址 (&)，278
  - 二进制算术运算符，54-58
  - 整数和浮点数转换，61-63
  - 取模 (%) 运算符，60-61
  - 类型转换运算符，63-64
  - 一元减号 (-) 运算符，58-60
  - 赋值运算符，64-65，74
  - 位运算符
    - 二进制、十进制和十六进制等价值，214
    - 按位与 (&)，215
    - 按位或 (|)，216
    - 按位异或 (^)，216-217
    - 左移 (<<) 运算符，218-219
    - 按位取反 (~) 运算符，217-218
    - 右移 (>>) 运算符，219-220
    - 表，213
  - 逗号 (,)，299
  - 条件运算符，123-125
  - 递减 (--)，78，291-294
  - 点 (.)，135-136
  - 递增 (++)，78，291-294
  - 间接 (*)，278
  - 逻辑与 (&&)，101
  - 逻辑非 (!)，121
  - 逻辑或 (||)，101
  - 关系运算符，74-75
  - sizeof，299-300
  - @optional 指令，231
  - 或运算符 (|)，216
- OS X，1
- 重写方法，171-175，198

## P




- 基于页面的应用程序模板，457
- 父类，153-155, 489
- pathComponents 方法，392
- pathExtension 方法，391-392
- 路径
  - 基本路径操作，389-392
  - 路径实用函数，393
  - 路径实用方法，392-394
- pathsForResourcesOfType: 方法，405
- pathWithComponents: 方法，392
- performSelector: 方法，187-189
- PI 常量，238-239
- Playlist 类，374-375
- plists。另请参阅“属性列表”
- 加号 (+)，54-58
- 指针
  - 指向数组，284-294
    - 自增和自减运算符，291-294
    - 指向字符串的指针，289-291
    - valuesPtr 示例，284-288
  - 指向字符串，289-291
  - 指向数据类型，277-281
  - 定义，489
  - 指向函数，295-296
  - 与内存地址，296-297
  - 对象变量作为，303
  - 操作，294-295
  - 传递给方法/函数，283-284
  - 指向结构，281-283
- 多态，179-182, 489
- 井号 (#)，237
- 优先级
  - 算术运算符，54-58
  - 关系运算符，74
- 预处理器
  - 条件编译，245-248
  - 定义，489
  - 说明，237
  - 语句
    - #define, 237-244
    - #elif, 245-247
    - #else, 245-247
    - #endif, 245-247
    - #if, 245-247
    - #ifdef, 245-247
    - #ifndef, 245-247
    - #import, 244-245
    - #undef, 245-247
- 质数，生成，119-123
- print 方法，38, 41, 369
- 过程式编程语言，490
- processDigit: 方法，476
- processIdentifier 方法，396
- processInfo 方法，396
- processName 方法，396
- “编程很有趣！”示例程序
  - 代码清单，7, 18-22
  - 编译和运行，7-8
  - 使用 Terminal，16-18
  - 使用 Xcode，8-15
  - 说明，18-22
- 程序，编译和运行，7-8。另请参阅 iOS 应用程序
  - 使用 Terminal，16-18
  - 使用 Xcode，8-15
- 项目 (Xcode)。另请参阅 iOS 应用程序
  - 向其中添加类，127-130
  - 应用程序模板，457
  - 创建，15
  - 调试，14-15
  - 文件扩展名，12
  - 第一个 iPhone 应用程序
    - CMAppDelegate 类，460
    - CMViewController 类，460-462
    - 创建项目，456-459
    - 界面设计，462-469
    - 概述，453-456
  - 分数计算器
    - Calculator 类，480-482
    - 创建项目，471
    - FCViewController 类，471-477
    - Fraction 类，477-480
    - 概述，469-470
    - 总结，483-484
    - 用户界面设计，482
- FractionTest
  - Fraction.h 接口文件，130-131
  - Fraction.m 实现文件，131-132
  - main.m，127-128
  - 输出，133
  - main.m，13
  - 项目窗口，10-11
  - 运行，14
  - 启动，8-11
- 属性
  - 使用点运算符访问，135-136
  - 属性声明，490
  - 属性列表。另请参阅“属性列表”
  - 属性声明，490
  - @property 指令，133
- 属性列表
  - 使用归档，431-433
  - 定义，490
- @protocol 指令，232
- 协议
  - 定义，230-233
  - 定义，490
  - 委托，233
  - 说明，230
  - 正式协议，487
  - 非正式协议，233-234, 488
  - NSCopying，230-231
  - <NSCopying> 协议，424-426

## Q
- qsort 函数，296
- 限定符，53-54
  - long，53
  - short，54
  - unsigned，54
- 问号 (?)，123

## R
- rangeOfString: 方法，329
- readDataToEndOfFile 方法，398
- 将文件读入缓冲区，383-384
- 接收者，490
- Rectangle 类，158-171
- reduce 方法，143-144
- 引用计数
  - ARC (自动引用计数)
    - @autoreleasepool 块，417-418
    - 说明，415
    - 与非 ARC 编译的代码一起使用，418
    - strong 变量，415-416
    - weak 变量，416-417
  - 手动引用计数
    - 自动释放池，410-412
    - 事件循环和内存分配，135-137
    - 说明，409-410
    - 手动内存管理规则，414-415
- 关系运算符，74-75
- release 消息，409
- removeAllObjects 方法，365, 370
- removeCard: 方法，352-355
- removeItemAtPath: 方法，378, 385
- removeObject: 方法，359, 370
- removeObjectAtIndex: 方法，359
- removeObjectForKey: 方法，365
- 移除
  - 通讯录条目，352-355
  - 从目录中删除文件，382
- replaceCharactersInRange: 方法，333
- replaceObject: 方法，424
- replaceObjectAtIndex: 方法，359
- replaceOccurrencesOfString:withString:options:range: 方法，330, 333
- 保留字。另请参阅“关键字；语句”
- respondsToSelector: 方法，187-189
- retain 计数，490。另请参阅“引用计数”
- retain 消息，409
- 声明返回类型，263-265
- 返回值
  - 函数返回值，261-265
  - 方法返回值，36
- 从方法返回对象，149-151
- 反转数字的位数，89-90
- 右移 (>>) 运算符，219-220
- Ritchie, Dennis，1
- 根类，153
- 根对象，490
- 例程
  - NSLog
    - 使用它显示文本，21-22
    - 使用它显示变量值，22-25
  - scanf，79-83
- 运行程序，7-8
  - 使用 Terminal，16-18
  - 使用 Xcode，8-15
- 运行时，184-185, 490

## S
- scanf 例程，79-83
- 作用域
  - 全局变量，202-204
  - 实例变量，202
  - 静态变量，204-206
- SDK (软件开发工具包)。另请参阅“软件开发工具包 (SDK)”
- seekToEndOfFile 方法，398
- seekToFileOffset: 方法，398
- @selector 指令，188-189
- 选择器，490
- self 关键字，148-149
- self 变量，490
- 分号 (;)，84
- set 集合，490
- set:: 方法，139
- set 对象
  - NSCountedSet 类，370
  - NSIndexSet，371-372
  - NSMutableSet，367-370
  - NSSet，367-370
- setAttributesOfItemAtPath: 方法，378
- setDenominator: 方法，39-41
- setEmail: 方法，340
- setName: 方法，340
- setName:andEmail:, 343
- setNumerator: 方法，39-41
- setNumerator:andDenominator: 方法，137
- setObject: 方法，365
- setProcessName: 方法，396
- setString: 方法，330, 333
- 设置方法
  - 在其中复制对象，427-429
  - 定义，490
  - 说明，48-49
  - 合成，133-135, 201-202
- setTo:over: 方法，137-139
- setWithCapacity: 方法，370
- setWithObjects: 方法，369-370
- 浅拷贝，422-424
- short 限定符，54
- 实现 sign 函数，106-107
- Single View Application 模板，457
- 确定数据类型的大小，299-300
- sizeof 运算符，299-300
- 斜杠 (/)，54-58
- 软件开发工具包 (SDK)，2, 453
- Song 类，374-375
- sortedArrayUsingSelector: 方法，360
- sortedArrayUsingComparator: 方法，357, 360
- 对通讯录条目进行排序，355-359
- sortUsingComparator: 方法，358-359
- sortUsingSelector: 方法，355-359
- SpriteKit Game 模板，457
- Square 类，160-162, 234-235
- SQUARE 宏，242-243
- 启动 Xcode 项目，8-11
- 语句块。另请参阅“块”
- 语句
  - break，91
  - continue，91
  - 定义，490
  - do，89-90
    - 执行顺序，75
    - 说明，72-79
    - 无限循环，84
    - 键盘输入，79-83
    - 嵌套循环，81-83
    - 语法，73-75
    - 变体，83-84
  - goto，298
  - if
    - 复合关系测试，101-104
    - else if 构造，105-115
    - 说明，93-98
    - if-else 构造，98-101
    - 嵌套 if 语句，104-105
  - null，298-299
- 预处理器语句
  - #define, 237-244
  - #elif, 245-247
  - #else, 245-247
  - #endif, 245-247
  - #if, 245-247
  - #ifdef, 245-247
  - #ifndef, 245-247
  - #import, 244-245
  - #undef, 245-247
- switch，115-118
- typedef，210-211, 274
- while，84-89
- 静态分析器 (Xcode)，15
- 静态函数，490
- static 关键字，144-148
- 静态局部变量，261
- 静态类型，185-186, 490
- 静态变量，144-148
  - 定义，490
  - 作用域，204-206
- storyboard 文件，462
- string 方法，332
- string 对象
  - 字符串，486
  - 比较，322
  - 常量字符串，487
  - 定义，317-318
  - 定义，486
  - description 方法，318-319
  - 说明，317
  - 不可变字符串，319-326
  - 连接，321
  - 限制，297
  - 可变字符串，326-330
  - NSLog 函数，317-318
  - NSMutableString 方法，331-333
  - NSString 方法，331-332
  - 指向它们的指针，289-291
  - 子字符串，323-326
  - 测试相等性，322
- stringByAppendingPathComponent: 方法，391-392
- stringByAppendingPathExtension: 方法，392
- stringByAppendingString: 方法，321
- stringByDeletingLastPathComponent: 方法，392
- stringByDeletingPathExtension: 方法，392
- stringByExpandingTildeInPath: 方法，392
- stringByResolvingSymlinksInPath: 方法，392
- stringByStandardizingPath: 方法，392
- stringWithCapacity: 方法，333
- stringWithContentsOfFile: 方法，332, 433
- stringWithContentsOfURL: 方法，332
- stringWithFormat: 方法，319, 332
- stringWithString: 方法，329, 332, 424
- __strong 关键字，416
- strong 变量，415-416
- 结构
  - 日期
    - 定义，270-273





### I

- 初始化, 273-274
- 定义, 270-276
- 定义, 490
- 初始化, 273-274
- 存储在其中的实例变量, 303
- 限制, 297
- 指向...的指针, 281-283
- 结构体中的结构体, 274-276
- 子类, 153-155
- 具体子类, 486
- 定义, 490
- substringFromIndex: 方法, 325, 332
- 子字符串, 323-326
- substringToIndex: 方法, 325, 332
- substringWithRange: 方法, 325, 332
- 减法 (-) 运算符, 54
- super 关键字, 490
- 超类, 153-155, 491
- 支持
  - classroomM.com/objective-c, 5
  - Foundation 框架文档, 307-310
  - Mac OS X 参考库, 309
  - Quick Help 面板, 309-310
- switch 语句, 115-118
- @synthesize 指令, 134, 201
- 合成的访问器, 133-135, 201-202, 341-344, 491
- 系统文件, 20

### T

- 标签页应用程序模板, 457
- 表, 调度表, 296
- 模板, 应用程序模板, 457
- 终端, 使用它编译程序, 16-18
- 文本, 使用 NSLog 例程显示, 21-22
- @throw 指令, 194
- 波浪号 (~), 217-218, 378
- tmp 目录, 393
- TO_UPPER 宏, 244
- 三角数
  - 计算, 71-82
  - 生成, 259-261
- triangularNumber 程序, 71-72
- truncateFileAtOffset: 方法, 398
- @try 块, 192-194
- TWO_PI 常量, 239-241
- 二维数组, 256-258
- 类型转换运算符, 63-64
- typedef 语句, 210-211, 274
- 类型. 另见 数据类型

### U

- UIKit, 491
- unarchiveObjectWithFile: 方法, 435
- 一元负号 (-) 运算符, 58-60
- #undef 语句, 245-247
- 下划线 (_), 34, 201
- unichar 字符, 317
- Unicode 字符, 491
- union: 方法, 369
- 联合体, 491
- unionSet: 方法, 370
- unsigned 限定符, 54
- uppercaseString 方法, 332
- URL 地址, 从中读取文件, 403-404
- URLWithString: 方法, 403
- UTF8String 方法, 332
- 实用工具应用程序模板, 457

### V

- 值
  - 显示, 22-25
  - 返回值
    - 函数返回值, 261-265
    - 方法返回值, 36
- valuesPtr 指针, 284-288
- 变量
  - 自动变量, 486
  - 布尔变量, 118-123
  - 全局变量
    - 定义, 488
    - 作用域, 202-204
  - 实例变量, 38
    - 访问, 45-49
    - 定义, 488
    - 作用域, 202
    - 在结构体中存储, 303
  - isa, 488
  - 局部变量
    - 定义, 489
    - 说明, 143-144
    - 在函数中, 259-261
    - 方法参数, 144
    - 静态变量, 144-148
  - myFraction, 39
  - 对象变量, 303
  - 作用域
    - 全局变量, 202-204
    - 实例变量, 202
    - 静态变量, 204-206
  - self, 490
  - 静态变量
    - 定义, 490
    - 作用域, 204-206
  - 强变量, 415-416
  - 值, 显示, 22-25
  - 弱变量, 416-417

### W

- __weak 关键字, 417
- 弱变量, 416-417
- Web 文件, 使用 NSURL 类读取, 403-404
- 基于 Web 的应用程序, 2
- while 语句, 84-89
- writeData: 方法, 398
- writeToFile: 方法, 360
- writeToFile:atomically: 方法, 431-432
- 从缓冲区写入文件, 383-384

### X-Y-Z

- Xcode, 8-15
  - 命令行工具, 16
  - 定义, 491
  - 下载, 8
  - 项目
    - 向其中添加类, 127-130
    - 创建, 15
    - 调试, 14-15
    - 文件扩展名, 12
    - FractionTest, 127-133
    - main.m, 13
    - 项目窗口, 10-11
    - 运行, 14
    - 启动, 8-11
  - 静态分析器, 15
  - xib 文件, 462
  - XML (可扩展标记语言)
    - 定义, 491
    - XML 属性列表, 使用它归档, 431-433
  - XYPoint 类, 162-165

InformIT 是 Pearson 的品牌，也是全球领先技术出版社的在线存在。它是您获取可靠和合格内容与知识的来源，提供来自技术社区的顶级品牌、作者和贡献者。

Addison-Wesley Cisco Press EXAM/CRAM IBM Press QUE Prentice Hall SAMS Safari

## InformIT 上的 LearnIT

想要了解新技术的图书、电子书或培训视频吗？寻求及时相关的信息和教程吗？想要专家意见、建议和技巧吗？InformIT 有解决方案。

- 通过订阅各种新闻通讯，了解新版本和特别促销。访问 informit.com/newsletters。
- 从 informit.com/podcasts 访问专家提供的免费播客。
- 在 informit.com/articles 阅读最新的作者文章和样章。
- 在 safari.informit.com 的 Safari Books Online 数字库中访问数千本书籍和视频。
- 在 informit.com/blogs 获取专家博客的技巧。

访问 informit.com/learn 了解所有可以获取最热门技术内容的方式。

## 你是 IT 人群的一员吗？

通过 RSS 源、Facebook、Twitter、YouTube 等方式与 Pearson 作者和编辑联系！访问 informit.com/socialconnect。

![](img/5c938370611bc26a999128688b854a97_533_0.png)

// First program example

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSLog (@"Programming is fun!");
    }
    return 0;
}
```

//
// main.m
// prog1
//
// Created by Steve Kochan on 10/16/13.
// Copyright (c) 2013 ClassroomM. All rights reserved.
//

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {

        // insert code here...
        NSLog (@"Hello World!");
    }
    return 0;
}
```

- `sh-2.05a$ mkdir Progs` 创建一个目录来存储程序

- `sh-2.05a$ cd Progs` 切换到新目录

- `sh-2.05a$ vi main.m` 启动文本编辑器以输入程序

// First program example

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSLog (@"Programming is fun!");
    }
    return 0;
}
```

clang -fobjc-arc files -o program
```

$ clang -fobjc-arc main.m -o prog1   Compile main.m & call it prog1
$
```

$ ./prog1       Execute prog1
2012-09-03 18:48:44.210 prog1[7985:10b] Programming is fun!
$
```

```objective-c
// First program example

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSLog (@"Programming is fun!");
    }

    return 0;
}
```

/*
This file implements a class called Fraction, which
represents fractional numbers. Methods allow manipulation of
fractions, such as addition, subtraction, etc.

For more information, consult the document:
/usr/docs/classes/Fraction.pdf
*/
```

#import <Foundation/Foundation.h>
```

int main(int argc, const char * argv[])
```

```objective-c
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSLog (@"Programming is fun!");
        NSLog (@"Programming in Objective-C is even more fun!");
    }
    return 0;
}
```

编程很有趣！

在 Objective-C 中编程更有趣！

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
@autoreleasepool {
NSLog (@"Testing...\n.1\n..2\n...3");
}
return 0;
}
```

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        int sum;

        sum = 50 + 25;
        NSLog (@"The sum of 50 and 25 is %i", sum);
    }

    return 0;
}
```

```objective-c
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        int value1, value2, sum;

        value1 = 50;
        value2 = 25;
        sum = value1 + value2;

        NSLog (@"The sum of %i and %i is %i", value1, value2, sum);
    }

    return 0;
}
```

在 Objective-C 中，小写字母有区别。
main 是程序执行开始的地方。
打开和关闭的大括号括住例程中的程序语句。
所有程序语句都必须以分号结束。

#import <Foundation/Foundation.h>
int main (int argc, const char * argv[])
{
    @autoreleasepool {
        int i;
        i = 1;
        NSLog (@"Testing...");
        NSLog (@"....%i", i);
        NSLog (@"....%i", i + 1);
        NSLog (@"....%i", i + 2);
    }
    return 0;
}





```objective-c
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        int sum;
        /* COMPUTE RESULT */
        sum = 25 + 37 - 19;
        // DISPLAY RESULTS
        NSLog (@"The answer is %i", sum);
    }
    return 0;
}
```

```objective-c
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        int answer, result;
        answer = 100;
        result = answer - 10;
        NSLog (@"The result is %i\n", result + 5);
    }
    return 0;
}
```

yourCar = [Car new];   // get a new car

[yourCar prep];                 // get it ready for first-time use
[yourCar drive];                // drive your car
[yourCar wash];                 // wash your car
[yourCar getGas];               // put gas in your car if you need it
[yourCar service];              // service your car

[yourCar topDown];              // if it's a convertible
[yourCar topUp];
currentMileage = [yourCar odometer];

[yourCar setSpeed: 55];         // set the speed to 55 mph

```objective-c
// Simple program to work with fractions
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        int numerator = 1;
        int denominator = 3;
        NSLog (@"The fraction is %i/%i", numerator, denominator);
    }
    return 0;
}
```

```objective-c
// Program to work with fractions - class version

#import <Foundation/Foundation.h>

//---- @interface section ----

@interface Fraction: NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;

@end

//---- @implementation section ----

@implementation Fraction
{
    int  numerator;
    int  denominator;
}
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

@end

//---- program section ----

int main (int argc, char * argv[])
{
    @autoreleasepool {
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
    }
    return 0;
}
```

@interface NewClassName: ParentClassName
    propertyAndMethodDeclarations;
@end

```objective-c
//---- @interface section ----

@interface Fraction: NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;

@end
```

- (double) retrieveDoubleValue;

- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;

@implementation NewClassName
{
    memberDeclarations;
}
methodDefinitions;
@end

```objective-c
//--- @implementation section ---
@implementation Fraction
{
    int numerator;
    int denominator;
}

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

@end
```

```objective-c
//--- program section ---

int main (int argc, char * argv[])
{
    @autoreleasepool {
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
    }

    return 0;
}
```

myFraction = [Fraction alloc];

myFraction = [myFraction init];

myFraction = [[Fraction alloc] init];

Fraction *myFraction = [[Fraction alloc] init];

// Set fraction to 1/3
[myFraction setNumerator: 1];
[myFraction setDenominator: 3];

// Display the fraction using the print method
NSLog (@"The value of myFraction is:");
[myFraction print];

```objective-c
// Program to work with fractions - cont'd

#import <Foundation/Foundation.h>

//---- @interface section ----

@interface Fraction: NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;

@end

//---- @implementation section ----

@implementation Fraction
{
   int numerator;
   int denominator;
}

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

@end
```

```objective-c
//---- program section ----

int main (int argc, char * argv[])
{
    @autoreleasepool {
    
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
    
    }
    return 0;
}
```

```objective-c
// Program to access instance variables - cont'd

#import <Foundation/Foundation.h>

//---- @interface section ----

@interface Fraction: NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
- (int) numerator;
- (int) denominator;

@end

//---- @implementation section ----

@implementation Fraction
{
   int numerator;
   int denominator;
}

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
    @autoreleasepool {
        Fraction *myFraction = [[Fraction alloc] init];

        // Set fraction to 1/3

        [myFraction setNumerator: 1];
        [myFraction setDenominator: 3];

        // Display the fraction using our two new methods

        NSLog (@"The value of myFraction is: %i/%i",
               [myFraction numerator], [myFraction denominator]);
    }

    return 0;
}
```

myFraction 的值是 1/3

```objective-c
NSLog (@"The value of myFraction is: %i/%i",
       [myFraction numerator], [myFraction denominator]);
```

Fraction *myFraction = [Fraction new];

Int playNextSong 6_05 _callloc Xx alphaBetaRoutine clearScreen _1312 z ReInitialize _ A$

```objective-c
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int   integerVar = 100;
        float floatingVar = 331.79;
        double doubleVar = 8.44e+11;
        char   charVar = 'W';

        NSLog (@"integerVar = %i", integerVar);
        NSLog (@"floatingVar = %f", floatingVar);
        NSLog (@"doubleVar = %e", doubleVar);
        NSLog (@"doubleVar = %g", doubleVar);
        NSLog (@"charVar = %c", charVar);
    }

    return 0;
}
```

```objective-c
// Illustrate the use of various arithmetic operators

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int a = 100;
        int b = 2;
        int c = 25;
        int d = 4;
        int result;

        result = a - b;      // subtraction
        NSLog (@"a - b = %i", result);

        result = b * c;      // multiplication
        NSLog (@"b * c = %i", result);

        result = a / c;      // division
        NSLog (@"a / c = %i", result);

        result = a + b * c;  // precedence
        NSLog (@"a + b * c = %i", result);

        NSLog (@"a * b + c * d = %i", a * b + c * d);
    }

    return 0;
}
```




```
// More arithmetic expressions

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int   a = 25;
        int   b = 2;
        float c = 25.0;
        float d = 2.0;

        NSLog (@"6 + a / 5 * b = %i", 6 + a / 5 * b);
        NSLog (@"a / b * b = %i", a / b * b);
        NSLog (@"c / d * d = %f", c / d * d);
        NSLog (@"-a = %i", -a);
    }

    return 0;
}
```

```
// The modulus operator

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int a = 25, b = 5, c = 10, d = 7;

        NSLog (@"a %% b = %i", a % b);
        NSLog (@"a %% c = %i", a % c);
        NSLog (@"a %% d = %i", a % d);
        NSLog (@"a / d * d + a %% d = %i", a / d * d + a % d);
    }

    return 0;
}
```

```
// Basic conversions in Objective-C

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        float   f1 = 123.125, f2;
        int     i1, i2 = -150;

        i1 = f1;  // floating to integer conversion
        NSLog(@"%f assigned to an int produces %i", f1, i1);

        f1 = i2;  // integer to floating conversion
        NSLog(@"%i assigned to a float produces %f", i2, f1);

        f1 = i2 / 100;  // integer divided by integer
        NSLog(@"%i divided by 100 produces %f", i2, f1);

        f2 = i2 / 100.0;  // integer divided by a float
        NSLog(@"%i divided by 100.0 produces %f", i2, f2);

        f2 = (float) i2 / 100;  // type cast operator
        NSLog(@"(float) %i divided by 100 produces %f", i2, f2);
    }
    return 0;
}
```

123.125000 赋给 int 产生 123
-150 赋给 float 产生 -150.000000
-150 除以 100 产生 -1.000000
-150 除以 100.0 产生 -1.500000
(float) -150 除以 100 产生 -1.500000

```
f2 = (float) i2 / 100; // type cast operator
```

```
id myNumber;
Fraction *myFraction;
...
myFraction = (Fraction *) myNumber;
```

```
// Implement a Calculator class

#import <Foundation/Foundation.h>

@interface Calculator: NSObject

// accumulator methods
- (void) setAccumulator: (double) value;
- (void) clear;
- (double) accumulator;

// arithmetic methods
- (void) add: (double) value;
- (void) subtract: (double) value;
- (void) multiply: (double) value;
- (void) divide: (double) value;
@end

@implementation Calculator
{
    double accumulator;
}

- (void) setAccumulator: (double) value
{
    accumulator = value;
}
- (void) clear
{
    accumulator = 0;
}
```

```
- (double) accumulator
{
    return accumulator;
}

- (void) add: (double) value
{
    accumulator += value;
}

- (void) subtract: (double) value
{
    accumulator -= value;
}

- (void) multiply: (double) value
{
    accumulator *= value;
}

- (void) divide: (double) value
{
    accumulator /= value;
}

@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Calculator *deskCalc = [[Calculator alloc] init];
        [deskCalc setAccumulator: 100.0];
        [deskCalc add: 200.];
        [deskCalc divide: 15.0];
        [deskCalc subtract: 10.0];
        [deskCalc multiply: 5];
        NSLog (@"The result is %g", [deskCalc accumulator]);
    }
    return 0;
}
```

```
123.456       0x10.5      0X0G1
0001          0xFFFFF     123L
0Xab05        0L          -597.25
123.5e2       .0001       +12
98.6F         98.7U       17777s
0996          -12E-12     07777
1234uL        1.2Fe-7     15,000
1.234L        197u        100U
0XABCDEFL     0xabcu      +123
```

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        char c, d;
        c = 'd';
        d = c;
        NSLog (@"d = %c", d);
    }
    return 0;
}
```

```
-(void) setReal: (double) a;
-(void) setImaginary: (double) b;
-(void) print; // display as a + bi
-(double) real;
-(double) imaginary;
```

```objective-c
@interface Rectangle: NSObject
-(void) setWidth: (int) w;
-(void) setHeight: (int) h;
-(int) width;
-(int) height;
-(int) area;
-(int) perimeter;
@end
```

```
- (double) changeSign; // change sign of accumulator
- (double) reciprocal; // 1/accumulator
- (double) xSquared; // accumulator squared
```

```
- (double) memoryClear; // clear memory
- (double) memoryStore; // set memory to accumulator
- (double) memoryRecall; // set accumulator to memory
- (double) memoryAdd: (double) value; // add value into memory
- (double) memorySubtract: (double) value; // subtract value from memory
```

```
// Program to calculate the eighth triangular number

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int triangularNumber;

        triangularNumber = 1 + 2 + 3 + 4 + 5 + 6 + 7 + 8;

        NSLog (@"The eighth triangular number is %i", triangularNumber);
    }

    return 0;
}
```

第八个三角数是 36

```objectivec
// Program to calculate the 200th triangular number
// Introduction of the for statement
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, triangularNumber;

        triangularNumber = 0;

        for ( n = 1; n <= 200; n = n + 1 )
            triangularNumber += n;

        NSLog (@"The 200th triangular number is %i", triangularNumber);
    }

    return 0;
}
```

第 200 个三角数是 20100

```
for ( init_expression; loop_condition; loop_expression )
program statement.
```

```
// Program to generate a table of triangular numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, triangularNumber;

        NSLog (@"TABLE OF TRIANGULAR NUMBERS");
        NSLog (@" n Sum from 1 to n");
        NSLog (@"-- -----------------");

        triangularNumber = 0;

        for ( n = 1; n <= 10; ++n ) {
            triangularNumber += n;
            NSLog (@" %i              %i", n, triangularNumber);
        }
    }

    return 0;
}
```

## 三角数表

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

```
for ( n = 1; n <= 10; ++n )
{
    triangularNumber += n;
    NSLog (@" %i %i", n, triangularNumber);
}
```

```
bean_counter = bean_counter - 1
```

```
NSLog(@"%2i %i", n, triangularNumber);
```

## 三角数表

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

```
// Program to calculate triangular number based on user input

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, number, triangularNumber;

        NSLog (@"What triangular number do you want? ");
        scanf ("%i", &number);

        triangularNumber = 0;

        for ( n = 1; n <= number; ++n )
            triangularNumber += n;

        NSLog (@"Triangular number %i is %i\n", number, triangularNumber);
    }

    return 0;
}
```

你想要哪个三角数？

100

三角数 100 是 5050

```
// Program to calculate multiple triangular numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, number, triangularNumber, counter;

        for ( counter = 1; counter <= 5; ++counter ) {
            NSLog (@"What triangular number do you want?");
            scanf ("%i", &number);

            triangularNumber = 0;

            for ( n = 1; n <= number; ++n )
                triangularNumber += n;

            NSLog (@"Triangular number %i is %i", number, triangularNumber);
        }
    }

    return 0;
}
```

你想要哪个三角数？
12
三角数 12 是 78

你想要哪个三角数？
25
三角数 25 是 325

你想要哪个三角数？
50
三角数 50 是 1275

你想要哪个三角数？
75
三角数 75 是 2850

你想要哪个三角数？
83
三角数 83 是 3486





```
for ( counter = 1; counter <= 5; ++counter )
```

```
For 5 times
{
    Get the number from the user.
    Calculate the requested triangular number.
    Display the results.
}
```

```
for ( i = 0, j = 0; i < 10; ++i )
...
```

```
for ( i = 0, j = 100; i < 10; ++i, j -= 10 )
...
```

```
for ( int counter = 1; counter <= 5; ++counter )
```

```
// This program introduces the while statement

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int count = 1;

        while ( count <= 5 ) {
            NSLog (@"%i", count);
            ++count;
        }
    }

    return 0;
}
```

```
for ( init_expression; loop_condition; loop_expression )
program statement.
```

```
// Find the greatest common divisor of two nonnegative integers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        unsigned int u, v, temp;

        NSLog (@"Please type in two nonnegative integers.");
        scanf ("%u%u", &u, &v);

        while ( v != 0 ) {
            temp = u % v;
            u = v;
            v = temp;
        }

        NSLog (@"Their greatest common divisor is %u", u);
    }

    return 0;
}
```

请输入两个非负整数。

150 35

它们的最大公约数是 5

请输入两个非负整数。

1026 540

它们的最大公约数是 54

```
// Program to reverse the digits of a number

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int  number, right_digit;

        NSLog (@"Enter your number.");
        scanf ("%i", &number);

        while ( number != 0 ) {
            right_digit = number % 10;
            NSLog (@"%i", right_digit);
            number /= 10;
        }
    }

    return 0;
}
```

```
// Program to reverse the digits of a number

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number, right_digit;

        NSLog (@"Enter your number.");
        scanf ("%i", &number);

        do {
            right_digit = number % 10;
            NSLog (@"%i", right_digit);
            number /= 10;
        }
        while ( number != 0 );
    }

    return 0;
}
```

triangularNumber = n (n + 1) / 2

NSLog (@"%d %d %d", n, triangularNumber);

// Calculate the absolute value of an integer

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number;

        NSLog (@"Type in your number: ");
        scanf ("%i", &number);

        if ( number < 0 )
            number = -number;

        NSLog (@"The absolute value is %i", number);
    }
    return 0;
}

请输入您的数字：
-100
绝对值是 100

请输入您的数字：

2000

绝对值是 2000

- (double) convertToNum
{
    return numerator / denominator;
}

(double) numerator / denominator

- (double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}

#import <Foundation/Foundation.h>

@interface Fraction : NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
- (int) numerator;
- (int) denominator;
- (double) convertToNum;
@end

@implementation Fraction
{
    int  numerator;
    int  denominator;
}

- (void) print
{
    NSLog (@" %i/%i ", numerator, denominator);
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

- (double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];
        Fraction *bFraction = [[Fraction alloc] init];

        [aFraction setNumerator: 1]; // 1st fraction is 1/4
        [aFraction setDenominator: 4];

        [aFraction print];
        NSLog (@" = ");
        NSLog (@"%g", [aFraction convertToNum]);

        [bFraction print]; // never assigned a value
        NSLog (@" = ");
        NSLog (@"%g", [bFraction convertToNum]);
    }

    return 0;
}

// Program to determine if a number is even or odd

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number_to_test, remainder;

        NSLog (@"Enter your number to be tested: ");
        scanf ("%i", &number_to_test);

        remainder = number_to_test % 2;

        if ( remainder == 0 )
            NSLog (@"The number is even.");

        if ( remainder != 0 )
            NSLog (@"The number is odd.");
    }

    return 0;
}

请输入要测试的数字：

2455

该数字是奇数。

请输入要测试的数字：

1210

该数字是偶数。

// Determine if a number is even or odd (Ver. 2)

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number_to_test, remainder;

        NSLog (@"Enter your number to be tested:");
        scanf ("%i", &number_to_test);

        remainder = number_to_test % 2;

        if ( remainder == 0 )
            NSLog (@"The number is even.");
        else
            NSLog (@"The number is odd.");
    }

    return 0;
}

请输入要测试的数字：

1234

该数字是偶数。

请输入要测试的数字：

6551

该数字是奇数。

if ( grade >= 70 && grade <= 79 )
++grades_70_to_79;

if ( index < 0 || index > 99 )
NSLog (@"Error - index out of range");

if ( ( rem_4 == 0 && rem_100 != 0 ) || rem_400 == 0 )
NSLog (@"It's a leap year.");

if ( rem_4 == 0 && ( rem_100 != 0 || rem_400 == 0 ) )

// This program determines if a year is a leap year

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int year, rem_4, rem_100, rem_400;

        NSLog (@"Enter the year to be tested: ");
        scanf ("%i", &year);

        rem_4 = year % 4;
        rem_100 = year % 100;
        rem_400 = year % 400;

        if ( (rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
            NSLog (@"It's a leap year.");
        else
            NSLog (@"Nope, it's not a leap year.");
    }

    return 0;
}

请输入要测试的年份：

1955

不，这不是闰年。

请输入要测试的年份：
2000
这是闰年。

请输入要测试的年份：
1800
不，这不是闰年。

if ( ( year % 4 == 0 && year % 100 != 0 ) || year % 400 == 0 )

if (year%4==0&&year%100!=0||year%400==0)

if ( [chessGame isOver] == NO )
if ( [chessGame whoseTurn] == YOU )
[chessGame yourMove];

if ( [chessGame isOver] == NO && [chessGame whoseTurn] == YOU )
[chessGame yourMove];

if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame myMove];

if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame myMove];
else
    [chessGame finish];

if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
else
    [chessGame finish];

if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame finish];

if ( [chessGame isOver] == NO ) {
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
}
else
    [chessGame finish];





```
// Program to implement the sign function

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number, sign;

        NSLog (@"Please type in a number: ");
        scanf ("%i", &number);

        if ( number < 0 )
            sign = -1;
        else if ( number == 0 )
            sign = 0;
        else      // Must be positive
            sign = 1;

        NSLog (@"Sign = %i", sign);
    }

    return 0;
}
```

```
// This program categorizes a single character
//     that is entered from the keyboard

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        char c;

        NSLog (@"Enter a single character:");
        scanf (" %c", &c);

        if  ( ( c >= 'a'  &&  c <= 'z' )  ||  ( c >= 'A'  &&  c <= 'Z' ) )
            NSLog (@"It's an alphabetic character.");
        else if ( c >= '0'  &&  c <= '9' )
            NSLog (@"It's a digit.");
        else
            NSLog (@"It's a special character.");
    }

    return 0;
}
```

```
// Program to evaluate simple expressions of the form
//     number operator number
//

// Implement a Calculator class

#import <Foundation/Foundation.h>

@interface Calculator: NSObject

// accumulator methods
- (void) setAccumulator: (double) value;
- (void) clear;
- (double) accumulator;

// arithmetic methods
- (void) add: (double) value;
- (void) subtract: (double) value;
- (void) multiply: (double) value;
- (void) divide: (double) value;
@end

@implementation Calculator
{
    double accumulator;
}

- (void) setAccumulator: (double) value
{
    accumulator = value;
}

- (void) clear
{
    accumulator = 0;
}

- (double) accumulator
{
    return accumulator;
}

- (void) add: (double) value
{
    accumulator += value;
}

- (void) subtract: (double) value
{
    accumulator -= value;
}

- (void) multiply: (double) value
{
    accumulator *= value;
}

- (void) divide: (double) value
{
    accumulator /= value;
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        double      value1, value2;
        char        operator;
        Calculator  *deskCalc = [[Calculator alloc] init];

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

        NSLog(@"%.2f", [deskCalc accumulator]);
    }

    return 0;
}
```

```
// Program to evaluate simple expressions of the form
// value operator value

#import <Foundation/Foundation.h>

// Insert interface and implementation sections for
// Calculator class here

int main (int argc, char * argv[])
{
    @autoreleasepool {
        double  value1, value2;
        char    operator;

        Calculator *deskCalc = [[Calculator alloc] init];

        NSLog (@"Type in your expression.");
        scanf ("%lf %c %lf", &value1, &operator, &value2);

        [deskCalc setAccumulator: value1];

        if  ( operator == '+' )
            [deskCalc add: value2];
        else if ( operator == '-' )
            [deskCalc subtract: value2];
        else if ( operator == '*' )
            [deskCalc multiply: value2];
        else if ( operator == '/' )
            if  ( value2 == 0 )
                NSLog (@"Division by zero.");
            else
                [deskCalc divide: value2];
        else
            NSLog (@"Unknown operator.");

        NSLog (@"%.2f", [deskCalc accumulator]);
    }

    return 0;
}
```

```
- (void) divide: (double) value
{
    if (value != 0.0)
        accumulator /= value;
    else {
        NSLog (@"Division by zero.");
        accumulator = NAN;
    }
}
```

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

```
// Program to evaluate simple expressions of the form
//     value operator value
//

#import <Foundation/Foundation.h>

// Insert interface and implementation sections for
// Calculator class here

int main (int argc, char * argv[])
{
    @autoreleasepool {
        double value1, value2;
        char operator;

        Calculator *deskCalc = [[Calculator alloc] init];

        NSLog (@"Type in your expression.");
        scanf ("%lf %c %lf", &value1, &operator, &value2);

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
    }

    return 0;
}
```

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

```
// Program to generate a table of prime numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int   p, d, isPrime;

        for ( p = 2; p <= 50; ++p ) {
            isPrime = 1;

            for ( d = 2; d < p; ++d )
                if ( p % d == 0 )
                    isPrime = 0;

            if ( isPrime != 0 )
                NSLog (@"%i ", p);
        }
    }

    return 0;
}
```

```
if ( 100 )
NSLog (@"This will always be printed.");
```

```
while ( char != 'e' && count != 80 )
```

```
// Program to generate a table of prime numbers
// second version using BOOL type and predefined values

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int  p, d;
        BOOL  isPrime;

        for ( p = 2;  p <= 50;  ++p ) {
            isPrime =  YES;

            for ( d = 2;  d < p;  ++d )
                if ( p % d == 0  )
                    isPrime =  NO;

            if ( isPrime == YES )
                NSLog (@"%i ", p);
        }

        return 0;
    }
}
```

```
condition ? expression1 : expression2
```

```
max_value = ( a > b ) ? a : b;
```

```
sign = ( number < 0 ) ? -1 : ( ( number == 0 ) ? 0 : 1);
```

```
NSLog (@"Sign = %i", ( number < 0 ) ? -1
 : ( number == 0 ) ? 0 : 1);
```

```
condition ? condition : expression
```

```
Begin Calculations
10 S       Set Accumulator to 10
= 10.000000 Contents of Accumulator
2 /        Divide by 2
= 5.000000 Contents of Accumulator
55 -       Subtract 55
= -50.000000
100.25 S   Set Accumulator to 100.25
= 100.250000
4 *        Multiply by 4
= 401.000000
0 E        End of program
= 401.000000
End of Calculations.
```

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction * myFraction = [[Fraction alloc] init];

        // set fraction to 1/3

        [myFraction setNumerator: 1];
        [myFraction setDenominator: 3];

        // display the fraction

        NSLog (@"The value of myFraction is:");
        [myFraction print];
    }

    return 0;
}
```

```
//
// Fraction.h
// FractionTest
//
// Created by Steve Kochan on 10/6/13.
// Copyright (c) 2013 ClassroomM. All rights reserved.
//

#import <Foundation/Foundation.h>

// The Fraction class

@interface Fraction : NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
- (int) numerator;
- (int) denominator;
- (double) convertToNum;

@end
```





```objective-c
//
// Fraction.m
// FractionTest
//
// Created by Steve Kochan on 10/6/13.
// Copyright (c) 2013 ClassroomM. All rights reserved.
//

#import "Fraction.h"

@implementation Fraction
{
    int numerator;
    int denominator;
}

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

- (int) denominator
{
    return denominator;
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

```objective-c
@interface Fraction : NSObject

@property int numerator, denominator;

- (void) print;
- (double) convertToNum;

@end
```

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
@end
```

```objective-c
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *myFraction = [[Fraction alloc] init];

        // set fraction to 1/3 using the dot operator

        myFraction.numerator = 1;
        myFraction.denominator = 3;

        // display the fraction's numerator and denominator

        NSLog (@"The numerator is %i, and the denominator is %i",
                 myFraction.numerator, myFraction.denominator);
    }

    return 0;
}
```

分子是 1，分母是 3

```objective-c
[myFraction setNumerator: 1 andDenominator: 3];
```

```objective-c
#import <Foundation/Foundation.h>

// Define the Fraction class

@interface Fraction : NSObject

@property int numerator, denominator;

- (void) print;
- (void) setTo: (int) n over: (int) d;
- (double) convertToNum;

@end
```

```objective-c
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

```objective-c
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];

        [aFraction setTo: 100 over: 200];
        [aFraction print];

        [aFraction setTo: 1 over: 3];
        [aFraction print];
    }

    return 0;
}
```

```objective-c
// add a Fraction to the receiver
- (void) add: (Fraction *) f
{
// To add two fractions:
// a/b + c/d = ((a*d) + (b*c)) / (b * d)
numerator = numerator * f.denominator + denominator * f.numerator;
denominator = denominator * f.denominator;
}
```

```objective-c
numerator = numerator * f.denominator + denominator * f.numerator;
```

```objective-c
#import <Foundation/Foundation.h>

// Define the Fraction class

@interface Fraction : NSObject

@property int numerator, denominator;

- (void) print;
- (void) setTo: (int) n over: (int) d;
- (double) convertToNum;
- (void) add: (Fraction *) f;

@end
```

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

@end
```

```objective-c
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];
        Fraction *bFraction = [[Fraction alloc] init];

        // Set two fractions to 1/4 and 1/2 and add them together

        [aFraction setTo: 1 over: 4];
        [bFraction setTo: 1 over: 2];

        // Print the results

        [aFraction print];
        NSLog (@" + ");
        [bFraction print];
        NSLog (@"=");

        [aFraction add: bFraction];
        [aFraction print];
    }

    return 0;
}
```

```objective-c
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
```

```objective-c
-(void) calculate: (double) x
{
    x *= 2;
    ...
}
```

```objective-c
#import <Foundation/Foundation.h>

// Define the Fraction class

@interface Fraction : NSObject

@property int numerator, denominator;

-(void) print;
-(void) setTo: (int) n over: (int) d;
-(double) convertToNum;
-(void) add: (Fraction *) f;
-(void) reduce;

@end
```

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

-(void) add: (Fraction *) f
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

```objective-c
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];
        Fraction *bFraction = [[Fraction alloc] init];

        [aFraction setTo: 1 over: 4];   // set 1st fraction to 1/4
        [bFraction setTo: 1 over: 2];   // set 2nd fraction to 1/2

        [aFraction print];
        NSLog (@" + ");
        [bFraction print];
        NSLog (@"=");

        [aFraction add: bFraction];

        // reduce the result of the addition and print the result

        [aFraction reduce];
        [aFraction print];
    }

    return 0;
}
```

```objective-c
- (void) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)
    numerator = numerator * f.denominator + denominator * f.numerator;
    denominator = denominator * f.denominator;
    [self reduce];
}
```

```objective-c
- (Fraction *) add: (Fraction *) f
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

```objective-c
-(Fraction *) add: (Fraction *) f
```

```objective-c
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];
        Fraction *bFraction = [[Fraction alloc] init];

        Fraction *resultFraction;

        [aFraction setTo: 1 over: 4]; // set 1st fraction to 1/4
        [bFraction setTo: 1 over: 2]; // set 2nd fraction to 1/2

        [aFraction print];
        NSLog (@" = ");
        [bFraction print];
        NSLog (@" = ");

        resultFraction = [aFraction add: bFraction];
        [resultFraction print];
    }

    return 0;
}
```





```
resultFraction = [aFraction add: bFraction];
```

```
// Subtract argument from receiver
-(Fraction *) subtract: (Fraction *) f;
// Multiply receiver by argument
-(Fraction *) multiply: (Fraction *) f;
// Divide receiver by argument
-(Fraction *) divide: (Fraction *) f;
```

(5.3 + 7i) + (2.7 + 4i) = 8 + 11i

```
- (Complex *) add: (Complex *) complexNum;
```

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
- (void) initVar
{
    x = 100;
}
@end

// Class B declaration and definition

@interface ClassB : ClassA
-(void) printVar;
@end

@implementation ClassB
- (void) printVar
{
    NSLog(@"x = %i", x);
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        ClassB *b = [[ClassB alloc] init];

        [b initVar]; // will use inherited method
        [b printVar]; // reveal value of x;

    }
    return 0;
}
```

warning: 'ClassB' 可能不响应 '-init'

```
@interface Rectangle: NSObject

@property int width, height;
-(int) area;
-(int) perimeter;
@end
```

```
- (void) setWidth: (int) w andHeight: (int) h;
```

```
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

```
#import "Rectangle.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Rectangle *myRect = [[Rectangle alloc] init];

        [myRect setWidth: 5 andHeight: 8];

        NSLog (@"Rectangle: w = %i, h = %i", myRect.width, myRect.height);
        NSLog (@"Area = %i, Perimeter = %i", [myRect area],
            [myRect perimeter]);
    }

    return 0;
}
```

```
#import "Square.h"

@implementation Square: Rectangle

-(void) setSide: (int) s
{
    [self setWidth: s andHeight: s];
}

-(int) side
{
    return self.width;
}
@end
```

```
#import "Square.h"
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Square *mySquare = [[Square alloc] init];

        [mySquare setSide: 5];

        NSLog (@"Square s = %i", [mySquare side]);
        NSLog (@"Area = %i, Perimeter = %i",
               [mySquare area], [mySquare perimeter]);
    }

    return 0;
}
```

```
#import <Foundation/Foundation.h>

@interface XYPoint: NSObject

@property int x, y;

-(void) setX: (int) xVal andY: (int) yVal;
@end
```

```
#import <Foundation/Foundation.h>

@class XYPoint;

@interface Rectangle: NSObject

@property int width, height;

- (XYPoint *) origin;
- (void) setOrigin: (XYPoint *) pt;
- (void) setWidth: (int) w andHeight: (int) h;
- (int) area;
- (int) perimeter;

@end
```

```
#import "XYPoint.h"

- (void) setOrigin: (XYPoint *) pt
{
    origin = pt;
}

- (XYPoint *) origin
{
    return origin;
}

@end
```

```
#import <Foundation/Foundation.h>

@interface XYPoint: NSObject

@property int x, y;

-(void) setX: (int) xVal andY: (int) yVal;

@end
```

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

```
#import <Foundation/Foundation.h>

@class XYPoint;
@interface Rectangle: NSObject
@property int width, height;

-(XYPoint *) origin;
-(void) setOrigin: (XYPoint *) pt;
-(void) setWidth: (int) w andHeight: (int) h;
-(int) area;
-(int) perimeter;
@end
```

```
#import "Rectangle.h"

@implementation Rectangle
{
    XYPoint *origin;
}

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

```
#import "Rectangle.h"
#import "XYPoint.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Rectangle *myRect = [[Rectangle alloc] init];
        XYPoint *myPoint = [[XYPoint alloc] init];

        [myPoint setX: 100 andY: 200];

        [myRect setWidth: 5 andHeight: 8];
        myRect.origin = myPoint;

        NSLog (@"Rectangle w = %i, h = %i", myRect.width, myRect.height);

        NSLog (@"Origin at (%i, %i)", myRect.origin.x, myRect.origin.y);

        NSLog (@"Area = %i, Perimeter = %i",
               [myRect area], [myRect perimeter]);
    }

    return 0;
}
```

```
#import "Rectangle.h"
#import "XYPoint.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Rectangle *myRect = [[Rectangle alloc] init];
        XYPoint   *myPoint = [[XYPoint alloc] init];

        [myPoint setX: 100 andY: 200];

        [myRect setWidth: 5 andHeight: 8];
        myRect.origin = myPoint;

        NSLog (@"Origin at (%i, %i)", myRect.origin.x, myRect.origin.y);

        [myPoint setX: 50 andY: 50];
        NSLog (@"Origin at (%i, %i)", myRect.origin.x, myRect.origin.y);
    }

    return 0;
}
```

```
- (void) setOrigin: (XYPoint *) pt
{
    origin = pt;
}
```

```
- (void) setOrigin: (XYPoint *) pt
{
    if (! origin)
        origin = [[XYPoint alloc] init];
    origin.x = pt.x;
    origin.y = pt.y;
}
```

```
XYPoint *theOrigin = myRect.origin;
theOrigin.x = 200;
theOrigin.y = 300;
```

```
// Overriding Methods

#import <Foundation/Foundation.h>

// ClassA declaration and definition

@interface ClassA: NSObject
{
    int x; // Will be inherited by subclasses
}

-(void) initVar;
@end

////////////////////////////////////////////////
// @implementation ClassA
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

////////////////////////////////////////////////
// @implementation ClassB
-(void) initVar     // added method
{
    x = 200;
}

-(void) printVar
{
    NSLog (@"x = %i", x);
}
@end
////////////////////////////////////////////////
int main (int argc, char * argv[])
{
    @autoreleasepool {
        ClassB *b = [[ClassB alloc] init];

        [b initVar]; // uses overriding method in B
        [b printVar]; // reveal value of x;
    }
    return 0;
}
```

```
#import <Foundation/Foundation.h>

// insert definitions for ClassA and ClassB here

int main (int argc, char * argv[])
{
    @autoreleasepool {
        ClassA *a = [[ClassA alloc] init];
        ClassB *b = [[ClassB alloc] init];

        [a initVar]; // uses ClassA method
        [a printVar]; // reveal value of x;

        [b initVar]; // use overriding ClassB method
        [b printVar]; // reveal value of x;
    }
    return 0;
}
```

warning: 'ClassA' 可能不响应 '-printVar'

```
// ClassA declaration and definition
@interface ClassA: NSObject
{
    int x;
}
- (void) initVar;
@end
```

```
// ClassA declaration and definition

@interface ClassA: NSObject
{
    int x; // Will be inherited by subclasses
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

```
int fillColor; // 32-bit color
BOOL filled; // Is the object filled?
int lineColor; // 32-bit line color
```

```
- (BOOL) containsPoint: (XYPoint *) aPoint;
```

```
Rectangle *myRect = [[Rectangle alloc] init];
[myRect setWidth: 10 andHeight: 3 ];
[myRect draw];
```

```
// Interface file for Complex class

#import <Foundation/Foundation.h>

@interface Complex: NSObject

@property double real, imaginary;
- (void) print;
- (void) setReal: (double) a andImaginary: (double) b;
-(Complex *) add: (Complex *) f;

@end
```





```objc
// Implementation file for Complex class

#import "Complex.h"

@implementation Complex

@synthesize real, imaginary;

- (void) print
{
    NSLog(@" %g + %gi ", real, imaginary);
}

- (void) setReal: (double) a andImaginary: (double) b
{
    real = a;
    imaginary = b;
}

- (Complex *) add: (Complex *) f
{
    Complex *result = [[Complex alloc] init];

    result.real = real + f.real;
    result.imaginary = imaginary + f.imaginary;

    return result;
}

@end
```

```objc
// Shared Method Names: Polymorphism

#import "Fraction.h"
#import "Complex.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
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

        [c1 print]; NSLog (@"   +"); [c2 print];
        NSLog (@"-----------");
        compResult = [c1 add: c2];
        [compResult print];
        NSLog (@"\n");

        // add and print 2 fractions
        [f1 print]; NSLog (@"   +"); [f2 print];
        NSLog (@"-----");
        fracResult = [f1 add: f2];
        [fracResult print];
    }

    return 0;
}
```

```objc
// Illustrate Dynamic Typing and Binding

#import "Fraction.h"
#import "Complex.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        id  dataValue;
        Fraction *f1 = [[Fraction alloc] init];
        Complex  *c1 = [[Complex alloc] init];

        [f1 setTo: 2 over: 5];
        [c1 setReal: 10.0 andImaginary: 2.5];

        // first dataValue gets a fraction

        dataValue = f1;
        [dataValue print];

        // now dataValue gets a complex number

        dataValue = c1;
        [dataValue print];
    }

    return 0;
}
```

```objc
Fraction *f1 = [[Fraction alloc] init];
[f1 setReal: 10.0 andImaginary: 2.5];
```

```
'Fraction' may not respond to 'setReal:andImaginary:'
```

```objc
[f1 setReal: 10.0 andImaginary: 2.5];
```

```objc
id dataValue = [[Fraction alloc] init];
...
[dataValue setReal: 10.0 andImaginary: 2.5];
```

```
-[Fraction setReal:andImaginary:]: unrecognized selector sent to instance 0x103f00
```

```objc
result = [myFract add: frac1];
```

```objc
result = [myComplex add: compl];
```

```objc
result = [dataValue1 add: dataValue2];
```

```objc
if ([obj1 class] == [obj2 class])
...
```

```objc
[myFract isMemberOfClass: [Fraction class]]
```

```objc
[Fraction instancesRespondToSelector: @selector (setTo:over:)]
```

```objc
SEL action;
id graphicObject;
...
action = @selector (draw);
...
[graphicObject performSelector: action];
```

```objc
if ([graphicObject respondsToSelector: action] == YES)
[graphicObject performSelector: action]
else
// error handling code here
```

```objc
#import "Square.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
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

        if ( [Rectangle instancesRespondToSelector: @selector (setSide:)] == YES )
            NSLog (@"Instances of Rectangle respond to setSide: method");

        if ( [Square instancesRespondToSelector: @selector (setSide:)] == YES )
            NSLog (@"Instances of Square respond to setSide: method");

        if ( [Square isSubclassOfClass: [Rectangle class]] == YES )
            NSLog (@"Square is a subclass of a rectangle");
    }
    return 0;
}
```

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

```objc
if ( [Square respondsToSelector: @selector (alloc)] == YES )
```

```objc
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *f = [[Fraction alloc] init];
        [f noSuchMethod];
        NSLog (@"Execution continues!");
    }
    return 0;
}
```

```
*** Terminating app due to uncaught exception 'NSInvalidArgumentException', reason:
'-[Fraction noSuchMethod]: unrecognized selector sent to instance 0x103f00'
*** Call stack at first throw:
```

```objc
@try {
    statement
    statement
    ...
} @catch (NSException *exception) {
    statement
    statement
    ...
}
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSArray *myArray = [NSArray array];

        @try {
            [myArray objectAtIndex: 2];
        } @catch (NSException *exception) {
            NSLog (@"Caught %@%@", exception.name, exception.reason);
        }

        NSLog (@"Execution continues");
    }

    return 0;
}
```

```
Caught NSRangeException*** -[__NSArrayI objectAtIndex:]: index 2 beyond bounds for empty array
Execution continues
```

```objc
dataValue = [[Rectangle alloc] init];
```

```objc
result = [dataValue1 add: dataValue2];
[result print];
```

```objc
Fraction *fraction = [[Fraction alloc] init];
Complex *complex = [[Complex alloc] init];
id       number = [[Complex alloc] init];
```

```objc
[fraction isMemberOfClass: [Complex class]];
[complex isMemberOfClass: [NSObject class]];
[complex isKindOfClass: [NSObject class]];
[fraction isKindOfClass: [Fraction class]];
[fraction respondsToSelector: @selector (print)];
[complex respondsToSelector: @selector (print)];
[Fraction instancesRespondToSelector: @selector (print)];
[number respondsToSelector: @selector (print)];
[number isKindOfClass: [Complex class]];
[[number class] respondsToSelector: @selector (alloc)];
```

```objc
Fraction *myFract = [[Fraction alloc] init];
```

```objc
myArray = [[NSArray alloc] initWithArray: myOtherArray];
```

```objc
- (instancetype) init
{
    self = [super init];
    if (self) {
    // Initialization code here.
    }
    return self;
}
```

```objc
-(instancetype) initWith: (int) n over: (int) d
{
    self = [super init];
    if (self)
        [self setTo: n over: d];
    return self;
}
```

```objc
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *a, *b;

        a = [[Fraction alloc] initWith: 1 over: 3];
        b = [[Fraction alloc] initWith: 3 over: 7];

        [a print];
        [b print];

    }
    return 0;
}
```

```objc
-(instancetype) init
{
    return [self initWith: 0 over: 0];
}
```

```objc
[window makeKeyAndVisible]; // This won't work
```

```objc
[self.window makeKeyAndVisible];
```

```objc
@property BOOL isFinishedFlag;
```

```objc
@synthesize isFinishedFlag = _isFinishedFlag;
```





```objc
#import "Foo.h"

int gGlobalVar = 5;

int main (int argc, char *argv[])
{
  @autoreleasepool {
    Foo *myFoo = [[Foo alloc] init];
    NSLog (@"%i ", gGlobalVar);

    [myFoo setgGlobalVar: 100];
    NSLog (@"%i", gGlobalVar);
  }
  return 0;
}
```

```objc
-(void) setgGlobalVar: (int) val
{
    extern int gGlobalVar;
    gGlobalVar = val;
}
```

```objc
static int gCounter;

@implementation Fraction

+ (Fraction *) allocF
{
    extern int gCounter;
    ++gCounter;

    return [Fraction alloc];
}

+ (int) count
{
    extern int gCounter;

    return gCounter;
}

// other methods from Fraction class go here
...
@end
```

```objc
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *a, *b, *c;

        NSLog (@"Fractions allocated: %i", [Fraction count]);

        a = [[Fraction alloc] init];
        b = [[Fraction alloc] init];
        c = [[Fraction alloc] init];

        NSLog (@"Fractions allocated: %i", [Fraction count]);
    }
    return 0;
}
```

已分配的分数: 0

已分配的分数: 3

```objc
enum flag { endOfData, matchFound };
```

```objc
enum direction { up, down, left = 10, right };
```

```objc
enum boolean { no = 0, false = 0, yes = 1, true = 1 };
```

```objc
enum month { january = 1, february, march, april, may, june, july,
august, september, october, november, december };
```

```objc
#import <Foundation/Foundation.h>

// print the number of days in a month
int main (int argc, char * argv[])
{
    @autoreleasepool {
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
            NSLog (@"...or 29 if it's a leap year");
    }
    return 0;
}
```

```objc
lastMonth = (enum month) (monthValue - 1);
```

```objc
enum iPhoneModels : unsigned short int { iPhone, iPhone3G,
iPhone3GS, iPhone4, iPhone4S, iPhone5, iPhone5C, iPhone5S };
```

```objc
enum { east, west, south, north } direction;
```

```objc
typedef NSNumber *NumberObject;
```

```objc
NumberObject myValue1, myValue2, myResult;
```

```objc
NSNumber *myValue1, *myValue2, *myResult;
```

```objc
typedef enum { east, west, south, north } Direction;
```

| w1 | 0000 0000 0001 0101 | 0x15 |
|---|---|---|
| w2 | 0000 0000 0000 1100 | & 0x0c |
| w3 | 0000 0000 0000 0100 | 0x04 |

```
w1 0000 0000 0001 1001       0x19
w2 0000 0000 0110 1010 |      0x6a
0000 0000 0111 1011       0x7b
```

| w1 | 0000 | 0000 | 0101 | 1110 | ^ | 0x5e |
|---|---|---|---|---|---|---|
| w2 | 0000 | 0000 | 1011 | 0110 | ^ | 0xd6 |
| | 0000 | 0000 | 1110 | 1000 | | 0xe8 |

```
w1 1010 0101 0010 1111 0xa52f
~w1 0101 1010 1101 0000 0x5ad0
```

```objc
// Bitwise operators illustrated

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        unsigned int w1 = 0xA0A0A0A0, w2 = 0xFFFFFF00,
        w3 = 0x00007777;

        NSLog (@"%x %x %x", w1 & w2, w1 | w2, w1 ^ w2);
        NSLog (@"%x %x %x", ~w1, ~w2, ~w3);
        NSLog (@"%x %x %x", w1 ^ w1, w1 & ~w2, w1 | w2 | w3);
        NSLog (@"%x %x", w1 | w2 & w3, w1 | w2 & ~w3);
        NSLog (@"%x %x", ~(~w1 & ~w2), ~(~w1 | ~w2));
    }
    return 0;
}
```

```
w1 .... 0000 011 0x03
w1 << 1 .... 0000 0110 0x06
```

```
w1 .... 0000 0110 0x06
w1 << 1 .... 0000 1100 0x0c
```

```
w1   1111 0111 0111 0111 1110 1110 0010 0010   0xF777EE22
w1 >> 1  0111 1011 1011 1011 1111 0111 0001 0001   0x7BBBF711
```

```objc
-(id) initWithWidth: (int) w andHeight: (int) h;
```

```objc
-(id) initWithSide: (int) side;
```

```objc
FractionObj f1 = [[Fraction alloc] init],
f2 = [[Fraction alloc] init];
```

```objc
#import <Foundation/Foundation.h>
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

```objc
#import "Fraction.h"

@interface Fraction (MathOps)
- (Fraction *) add: (Fraction *) f;
- (Fraction *) mul: (Fraction *) f;
- (Fraction *) sub: (Fraction *) f;
- (Fraction *) div: (Fraction *) f;
@end
```

```objc
@implementation Fraction (MathOps)
// code for category methods
...
@end
```

```objc
#import "Fraction.h"

@interface Fraction (MathOps)
-(Fraction *) add: (Fraction *) f;
-(Fraction *) mul: (Fraction *) f;
-(Fraction *) sub: (Fraction *) f;
-(Fraction *) div: (Fraction *) f;
@end

@implementation Fraction (MathOps)
-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    Fraction *result = [[Fraction alloc] init];

    result.numerator = (self.numerator * f.denominator) +
    (self.denominator * f.numerator);
    result.denominator = self.denominator * f.denominator;
    [result reduce];

    return result;
}
```

```objc
-(Fraction *) sub: (Fraction *) f
{
  // To sub two fractions:
  // a/b - c/d = ((a*d) - (b*c)) / (b * d)

  Fraction *result = [[Fraction alloc] init];

  result.numerator = (self.numerator * f.denominator) -
  (self.denominator * f.numerator);
  result.denominator = self.denominator * f.denominator;
  [result reduce];

  return result;
}
```

```objc
-(Fraction *) mul: (Fraction *) f
{
  Fraction *result = [[Fraction alloc] init];

  result.numerator = self.numerator * f.numerator;
  result.denominator = self.denominator * f.denominator;
  [result reduce];

  return result;
}
```

```objc
-(Fraction *) div: (Fraction *) f
{
  Fraction *result = [[Fraction alloc] init];

  result.numerator = self.numerator * f.denominator;
  result.denominator = self.denominator * f.numerator;
  [result reduce];

  return result;
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *a = [[Fraction alloc] init];
        Fraction *b = [[Fraction alloc] init];
        Fraction *result;

        [a setTo: 1 over: 3];
        [b setTo: 2 over: 5];

        [a print]; NSLog (@" +"); [b print]; NSLog (@"-----");
        result = [a add: b];
        [result print];
        NSLog (@"\n");

        [a print]; NSLog (@" -"); [b print]; NSLog (@"-----");
        result = [a sub: b];
        [result print];
        NSLog (@"\n");

        [a print]; NSLog (@" *"); [b print]; NSLog (@"-----");
        result = [a mul: b];
        [result print];
        NSLog (@"\n");

        [a print]; NSLog (@" /"); [b print]; NSLog (@"-----");
        result = [a div: b];
        [result print];
        NSLog (@"\n");
    }
    return 0;
}
```

```objc
#import "Fraction.h"

// Make the reduce method private

@interface Fraction ()
- (void) reduce;
@end

// Define the methods for the Fraction class

@implementation Fraction
@synthesize numerator, denominator;

- (void) setNumerator: (int) n andDenominator: (int) d
{
    ...
}
@end
```

```objc
@protocol NSCopying
- (id)copyWithZone: (NSZone *) zone;
@end
```




```objective-c
@interface AddressBook: NSObject <NSCopying>
```

```objective-c
@interface AddressBook: NSObject <NSCopying, NSCoding>
```

```objective-c
id currentObject;
...
if ( [currentObject conformsToProtocol: @protocol (Drawing)] == YES)
{
    // Send currentObject paint, erase and/or outline msgs
    ...
}
```

```objective-c
if ([currentObject respondsToSelector:@selector (outline)] == YES)
[currentObject outline];
```

警告: 类 'Square' 未实现 'Drawing' 协议

```objective-c
id <NSCopying, NSCoding> myDocument;
```

```objective-c
@interface Fraction (Stuff) <NSCopying, NSCoding>
```

```objective-c
@interface ProfilePreviewController () <NavigationBarAdjustments>
...
@end
```

```objective-c
@interface NSObject (NSComparisonMethods)
- (BOOL)isEqualTo:(id)object;
- (BOOL)isLessThanOrEqualTo:(id)object;
- (BOOL)isLessThan:(id)object;
- (BOOL)isGreaterThanOrEqualTo:(id)object;
- (BOOL)isGreaterThan:(id)object;
- (BOOL)isNotEqualTo:(id)object;
- (BOOL)doesContain:(id)object;
- (BOOL)isLike:(NSString *)object;
- (BOOL)isCaseInsensitiveLike:(NSString *)object;
@end
```

```objective-c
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

```objective-c
Square *mySquare = [[Square alloc] init];
```

```objective-c
- (BOOL) isEqualTo: (Fraction *) f;
- (int) compare: (Fraction *) f;
```

```objective-c
#import "Rectangle.h"
@implementation Square
{
    Rectangle *rect;
}
// Insert Square methods here
...
@end
```

```objective-c
- (double) area
{
    return PI * radius * radius;
}

- (double) circumference
{
    return 2.0 * PI * radius;
}
```

```c
#define MAXIMUM_DATA_VALUES 1000
```

```c
#define TWO_PI 2.0 * 3.141592654
```

```c
if ( y == 0 || y == value )
...
```

```c
#define PI 3.141592654
#define TWO_PI 2.0 * PI
```

```c
#define TWO_PI 2.0 * PI
#define PI 3.141592654
```

```c
if ( year % 4 == 0 && year % 100 != 0 || year % 400 == 0 )
...
```

```c
#define IS_LEAP_YEAR year % 4 == 0 && year % 100 != 0 \
|| year % 400 == 0
```

...

```c
if ( IS_LEAP_YEAR )
```

...

```c
#define IS_LEAP_YEAR(y) y % 4 == 0 && y % 100 != 0 \
|| y % 400 == 0
```

```c
if ( nextYear % 4 == 0 && nextYear % 100 != 0 || nextYear % 400 == 0 )
```

...

```c
#define SQUARE(x) ( (x) * (x) )
```

```objective-c
#define MakeFract(x,y) ([[Fraction alloc] initWith: x over: y])
```

```objective-c
myFract = MakeFract (1, 3); // Make the fraction 1/3
```

```c
#define MAX(a,b) ( (a) > (b)) ? (a) : (b) 
```

```c
limit = MAX (x + y, minValue);
```

```c
#define IS_LOWER_CASE(x) ( ((x) >= 'a') && ((x) <= 'z') )
```

```c
#define TO_UPPER(x) ( IS_LOWER_CASE (x) ? (x) - 'a' + 'A' : (x) )
```

```c
#define INCHES_PER_CENTIMETER 0.394
#define CENTIMETERS_PER_INCH (1 / INCHES_PER_CENTIMETER)

#define QUARTS_PER_LITER 1.057
#define LITERS_PER_QUART (1 / QUARTS_PER_LITER)

#define OUNCES_PER_GRAM 0.035
#define GRAMS_PER_OUNCE (1 / OUNCES_PER_GRAM)

...
```

```objective-c
#import <Foundation/Foundation.h>
```

```c
#ifdef IPAD
### #define kImageFile @"barnHD.png"
#else
### #define kImageFile @"barn.png"
#endif
```

clang -fobjc-arc -D IPAD program.m

```objective-c
#ifdef DEBUG
NSLog (@"User name = %@, id = %i", userName, userId);
#endif
```

```c
#if MAC_OS_X_VERSION_MIN_REQUIRED < MAC_OS_X_VERSION_10_5
#define NSMaximumStringLength (INT_MAX-1)
#endif
```

```c
#if !defined(NS_INLINE)
#if defined(__GNUC__)
#define NS_INLINE static __attribute__((always_inline))
#elif defined(__MWERKS__) || defined(__cplusplus)
#define NS_INLINE static inline
#elif defined(_MSC_VER)
#define NS_INLINE static __inline
#elif defined(_WIN32_)
#define NS_INLINE static __inline__
#endif
#endif
```

```c
#if defined (DEBUG) && DEBUG
...
#endif
```

```c
for ( i = 0; i < 100; ++i )
sum += grades[i];
```

```objective-c
fracts[2] = [fracts[0] add: fracts[1]];
```

```objective-c
// Program to generate the first 15 Fibonacci numbers
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int Fibonacci[15], i;

        Fibonacci[0] = 0; /* by definition */
        Fibonacci[1] = 1; /* ditto */

        for ( i = 2; i < 15; ++i )
            Fibonacci[i] = Fibonacci[i-2] + Fibonacci[i-1];

        for ( i = 0; i < 15; ++i )
            NSLog(@"%i", Fibonacci[i]);
    }

    return 0;
}
```

```c
int integers[5] = { 0, 1, 2, 3, 4 } ;
```

```c
char letters[5] = { 'a', 'b', 'c', 'd', 'e' };
```

```c
float sample_data[500] = { 100.0, 300.0, 500.5 };
```

```c
int x = 1233;
int a[] = { [9] = x + 1, [2] = 3, [1] = 2, [0] = 1 } ;
```

```objective-c
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        char word[] = { 'H', 'e', 'l', 'l', 'o', '!' };
        int i;

        for ( i = 0; i < 6; ++i )
            NSLog (@"%c", word[i]);
    }
    return 0;
}
```

```c
char word[] = { 'H', 'e', 'l', 'l', 'o', '!', '\0' } ;
```

```c
int M[4] [5] = {
    { 10, 5, -3, 17, 82 } ,
    { 9, 0, 0, 8, -7 } ,
    { 32, 20, 1, 0, 14 } ,
    { 0, 0, 8, 7, 6 }
} ;
```

```c
int M[4][5] = { 10, 5, -3, 17, 82, 9, 0, 0, 8, -7, 32,
20, 1, 0, 14, 0, 0, 8, 7, 6 } ;
```

```objective-c
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSLog (@"Programming is fun.");
    }
    return 0;
}
```

```cpp
void printMessage (void)
{
    NSLog (@"Programming is fun.");
}
```

```objective-c
#import <Foundation/Foundation.h>

void printMessage (void)
{
    NSLog (@"Programming is fun.");
}

int main (int argc, char * argv[])
{
    @autoreleasepool {
        printMessage ();
    }
    return 0;
}
```

```objective-c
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
    @autoreleasepool {
        calculateTriangularNumber (10);
        calculateTriangularNumber (20);
        calculateTriangularNumber (50);
    }
    return 0;
}
```

三角数 10 是 55
三角数 20 是 210
三角数 50 是 1275

```objective-c
void calculateTriangularNumber (int n)
```

```objective-c
float kmh_to_mph (float km_speed)
```

```objective-c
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
    @autoreleasepool {
        int result;

        result = gcd (150, 35);
        NSLog (@"The gcd of 150 and 35 is %i", result);

        result = gcd (1026, 405);
        NSLog (@"The gcd of 1026 and 405 is %i", result);

        NSLog (@"The gcd of 83 and 240 is %i", gcd (83, 240));
    }

    return 0;
}
```

```objective-c
void NSLog (NSString *format, ...);
```

```objective-c
#import <Foundation/Foundation.h>
```

```objective-c
static int gcd (int u, int v)
{
   ...
}
```

```objective-c
sq_root_result = squareRoot (averages[i]);
```

```c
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




```objc
void printMessage (void)
{
    NSLog (@"Programming is fun.");
}
```

```objc
^(void)
{
    NSLog (@"Programming is fun.");
}
```

```objc
void (^printMessage)(void) =
^(void) {
    NSLog (@"Programming is fun.");
} ;
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        void (^printMessage)(void) =
        ^(void) {
            NSLog (@"Programming is fun.");
        } ;

        printMessage ();
    }
    return 0;
}
```

```objc
#import <Foundation/Foundation.h>

// Block to calculate the nth triangular number
void (^calculateTriangularNumber)(int) =
^(int n) {
    int i, triangularNumber = 0;
    for ( i = 1; i <= n; ++i )
        triangularNumber += i;
    NSLog (@"Triangular number %i is %i", n, triangularNumber);
} ;

int main (int argc, char * argv[])
{
    @autoreleasepool {
        calculateTriangularNumber (10);
        calculateTriangularNumber (20);
        calculateTriangularNumber (50);
    }
    return 0;
}
```

三角数 10 是 55
三角数 20 是 210
三角数 50 是 1275

```objc
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    @autoreleasepool {
        int foo = 10;

        void (^printFoo)(void) =
        ^(void) {
            NSLog (@"foo = %i", foo);
        } ;

        foo = 15;

        printFoo ();
    }
    return 0;
}
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int foo = 10;

        void (^printFoo)(void) =
        ^(void) {
            NSLog (@"foo = %i", foo);
            foo = 20; // ** THIS LINE GENERATES A COMPILER ERROR
        } ;

        foo = 15;

        printFoo ();
        NSLog (@"foo = %i", foo);
    }

    return 0;
}
```

int month = 7, day = 18, year = 2014;

struct date today, purchaseDate;

if ( today.month == 12 )
next_month = 1;

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        struct date
        {
            int month;
            int day;
            int year;
        } ;

        struct date today;

        today.month = 9;
        today.day = 25;
        today.year = 2014;

        NSLog (@"Today's date is %i/%i/%.2i.", today.month,
            today.day, today.year % 100);
    }
    return 0;
}
```

century = today.year / 100 + 1;

tomorrow.month = today.month;
tomorrow.day = today.day + 1;
tomorrow.year = today.year;

struct date today = { 7, 2, 2014 } ;

struct date today = { .month = 7, .day = 2, .year = 2014 } ;

struct date today = { .year = 2014 };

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

CGPoint startPt = CGPointMake (100.0, 200.0);

CGSize rectSize = CGSizeMake (200.0, 100.0);

CGRect theFrame;
theFrame.origin = startPt;
theFrame.size = rectSize;

theFrame.origin.x = 0.0;
theFrame.origin.y = 0.0;

struct date
{
    int month;
    int day;
    int year;
} todaysDate, purchaseDate;

struct date
{
    int month;
    int day;
    int year;
} todaysDate = { 9, 25, 2014 } ;

```objc
// Program to illustrate pointers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int count = 10, x;
        int *intPtr;

        intPtr = &count;
        x = *intPtr;

        NSLog (@"count = %i, x = %i", count, x);
    }
    return 0;
}
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    @autoreleasepool {
        char c = 'Q';
        char *charPtr = &c;

        NSLog (@"%c %c", c, *charPtr);

        c = '/';
        NSLog (@"%c %c", c, *charPtr);

        *charPtr = '!';
        NSLog (@"%c %c", c, *charPtr);
    }

    return 0;
}
```

// Program to illustrate structure pointers
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
	@autoreleasepool {

	struct date
	{
		int month;
		int day;
		int year;
	} ;

	struct date today, *datePtr;

	datePtr = &today;
	datePtr->month = 9;
	datePtr->day = 25;
	datePtr->year = 2014;

	NSLog (@"Today's date is %i/%i/%.2i",
		datePtr->month, datePtr->day, datePtr->year % 100);
	}

	return 0;
}
```

```objc
// Pointers as arguments to functions
#import <Foundation/Foundation.h>

void exchange (int *pint1, int *pint2)
{
    int temp;

    temp = *pint1;
    *pint1 = *pint2;
    *pint2 = temp;
}

int main (int argc, char * argv[])
{
    @autoreleasepool {
        void exchange (int *pint1, int *pint2);
        int i1 = -5, i2 = 66, *p1 = &i1, *p2 = &i2;

        NSLog (@"i1 = %i, i2 = %i", i1, i2);
        exchange (p1, p2);
        NSLog (@"i1 = %i, i2 = %i", i1, i2);

        exchange (&i1, &i2);
        NSLog (@"i1 = %i, i2 = %i", i1, i2);
    }
    return 0;
}
```

result = [*fractsPtr add: *(fractsPtr + 1)];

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
    @autoreleasepool {
        int arraySum (int array[], int n);
        int values[10] = { 3, 7, -9, 3, 6, -1, 7, 9, 1, -5 } ;

        NSLog (@"The sum is %i", arraySum (values, 10));
    }

    return 0;
}
```

void copyString (char to[], char from[])
{
   int i;

   for ( i = 0; from[i] != '\0'; ++i )
       to[i] = from[i];

   to[i] = '\0';
}
```

```objectivec
#import <Foundation/Foundation.h>
void copyString (char *to, char *from)
{
    for ( ; *from != '\0'; ++from, ++to )
        *to = *from;
    *to = '\0';
}

int main (int argc, char * argv[])
{
    @autoreleasepool {
        void copyString (char *to, char *from);
        char string1[] = "A string to be copied.";
        char string2[50];

        copyString (string2, string1);
        NSLog (@"%s", string2);

        copyString (string2, "So is this.");
        NSLog (@"%s", string2);
    }
    return 0;
}
```

copyString (string2, "So is this.");

textPtr = "A character string.";

char text[80] = "This is okay.";

// Function to copy one string to another
//     pointer version 2

#import <Foundation/Foundation.h>
void copyString (char *to, char *from)
{
    while ( *from )
        *to++ = *from++;
    *to = '\0';
}

int main (int argc, char * argv[])
{
    @autoreleasepool {
        void copyString (char *to, char *from);
        char string1[] = "A string to be copied.";
        char string2[50];

        copyString (string2, string1);
        NSLog (@"%s", string2);

        copyString (string2, "So is this.");
        NSLog (@"%s", string2);
    }
    return 0;
}
```

(struct date) { .month = 7, .day = 2, .year = 2014 }

theDate = (struct date) { .month = 7, .day = 2, .year = 2014} ;

setStartDate((struct date) { .month = 7, .day = 2, .year = 2014} );

intPtr = (int [100]) { [0] = 1, [50] = 50, [99] = 99 } ;

out_of_data: NSLog (@"Unexpected end of data.");

...

sizeof (data) / sizeof (data[0])

int main (int argc, char * argv[])
{
   ...
}



```objective-c
#include <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    struct entry dictionary[100] =
    { { "aardvark", "a burrowing African mammal" },
    { "abyss", "a bottomless pit" },
    { "acumen", "mentally sharp; keen" } ,
    { "addle", "to become confused" } ,
    { "aerie", "a high nest" } ,
    { "affix", "to append; attach" } ,
    { "agar", "a jelly made from seaweed" } ,
    { "ahoy", "a nautical call of greeting" } ,
    { "aigrette", "an ornamental cluster of feathers" } ,
    { "ajar", "partially opened" } } ;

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

```c
char *message = "Programming in Objective-C is fun";
char message2[] = "You said it";
int x = 100;
```

```objective-c
/*** set 1 ***/
NSLog (@"Programming in Objective-C is fun");
NSLog (@"%s", "Programming in Objective-C is fun");
NSLog (@"%s", message);

/*** set 2 ***/
NSLog (@"You said it");
NSLog (@"%s", message2);
NSLog (@"%s", &message2[0]);

/*** set 3 ***/
NSLog (@"said it");
NSLog (@"%s", message2 + 4);
NSLog (@"%s", &message2[4]);
```

```objective-c
NSLog (@"This is a test");
NSLog ("This is a test");

NSLog (@"%s", "This is a test");
NSLog (@"%s", @"This is a test");

NSLog ("%s", "This is a test");
NSLog ("%s", @"This is a test");

NSLog (@"%@", @"This is a test");
NSLog (@"%@", "This is a test");
```

```objective-c
#import <Foundation/Foundation.h>
```

```objective-c
// Working with Numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSNumber      *myNumber, *floatNumber, *intNumber;
        NSInteger     myInt;

        // integer value

        intNumber = [NSNumber numberWithInteger: 100];
        myInt = [intNumber integerValue];
        NSLog (@"%li", (long) myInt);

        // long value

        myNumber = [NSNumber numberWithLong: 0xabcdef];
        NSLog (@"%lx", [myNumber longValue]);

        // char value

        myNumber = [NSNumber numberWithChar: 'X'];
        NSLog (@"%c", [myNumber charValue]);

        // float value

        floatNumber = [NSNumber numberWithFloat: 100.00];
        NSLog (@"%g", [floatNumber floatValue]);

        // double

        myNumber = [NSNumber numberWithDouble: 12345e+15];
        NSLog (@"%lg", [myNumber doubleValue]);

        // Wrong access here

        NSLog (@"%li", (long) [myNumber integerValue]);

        // Test two Numbers for equality

        if ([intNumber isEqualToNumber: floatNumber] == YES)
            NSLog (@"Numbers are equal");
        else
            NSLog (@"Numbers are not equal");

        // Test if one Number is <, ==, or > second Number

        if ([intNumber compare: myNumber] == NSOrderedAscending)
            NSLog (@"First number is less than second");
    }
    return 0;
}
```

100
abcdef
X
100
1.2345e+19
-9223372036854775808
0

数值相等
第一个数值小于第二个

```objective-c
intNumber = [NSNumber numberWithInteger: 100];
```

```objective-c
myInt = [intNumber integerValue];
```

```objective-c
myNumber = [NSNumber numberWithDouble: 12345e+15];
```

```objective-c
NSLog (@"%li", (long) [myNumber integerValue]);
```

```objective-c
[intNumber isEqualToNumber: floatNumber]
```

```objective-c
[intNumber compare: myNumber]
```

```objective-c
NSNumber *myNumber = [[NSNumber alloc] initWithInt: 50];
...
[myNumber initWithInt: 1000];
```

```objective-c
// Working with Literal Number Objects

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSNumber        *myNumber, *floatNumber, *intNumber;
        NSInteger       myInt;

        // integer

        intNumber = @100;
        myInt = [intNumber integerValue];
        NSLog (@"%li", (long) myInt);

        // long value

        myNumber = @0xabcdefL;
        NSLog (@"%lx", [myNumber longValue]);

        myNumber = @'X';
        NSLog (@"%c", [myNumber charValue]);

        // float value

        floatNumber = @100.0f;
        NSLog (@"%g", [floatNumber floatValue]);
    }

    return 0;
}
```

```objective-c
NSNumber *center = @((start + end) / 2.0);
```

```objective-c
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *str = @"Programming is fun";
        
        NSLog (@"%@", str);
    }
    return 0;
}
```

```objective-c
NSString *str = @"Programming is fun";
```

```objective-c
NSNumber *intNumber = @100;
```

`NSLog (@"%@", intNumber);`

```objective-c
- (NSString *) description
{
    return [NSString stringWithFormat: @"%i/%i", numerator, denominator];
}
```

```objective-c
sum = [f1 add: f2];
NSLog (@"The sum of %@ and %@ is %@", f1, f2, sum);
```

1/2 和 1/4 的和是 3/4

```objective-c
// Basic String Operations

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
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

        // Test if two strings are equal

        if ([str1 isEqualToString: res] == YES)
            NSLog (@"str1 == res");
        else
            NSLog (@"str1 != res");

        // Test if one string is <, == or > than another

        compareResult = [str1 compare: str2];

        if (compareResult == NSOrderedAscending)
            NSLog (@"str1 < str2");
        else if (compareResult == NSOrderedSame)
            NSLog (@"str1 = str2");
        else // must be NSOrderedDescending
            NSLog (@"str1 > str2");

        // Convert a string to uppercase

        res = [str1 uppercaseString];
        NSLog (@"Uppercase conversion: %@", [res UTF8String]);

        // Convert a string to lowercase

        res = [str1 lowercaseString];
        NSLog (@"Lowercase conversion: %@", res);

        NSLog (@"Original string: %@", str1);
    }
    return 0;
}
```

str1 的长度: 16
副本: This is string A
连接: This is string AThis is string B
str1 == res
str1 < str2
大写转换: THIS IS STRING A
小写转换: this is string a
原始字符串: This is string A

```objective-c
NSComparisonResult compareResult;
```

```objective-c
res = [NSString stringWithString: str1];
```

```objective-c
[str1 stringByAppendingString: str2]
```

```objective-c
// Basic String Operations - Continued

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *str1 = @"This is string A";
        NSString *res;
        NSRange  subRange;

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

        subRange = [str1 rangeOfString: @"string A"];
        NSLog (@"String is at index %lu, length is %lu",
            subRange.location, subRange.length);

        subRange = [str1 rangeOfString: @"string B"];

        if (subRange.location == NSNotFound)
            NSLog (@"String not found");
        else
            NSLog (@"String is at index %lu, length is %lu",
                subRange.location, subRange.length);
    }
    return 0;
}
```


str1 的前 3 个字符: Thi
从索引 5 开始的 str1 字符: is string A
从索引 8 到 13 的字符: string
从索引 8 到 13 的字符: string
字符串位于索引 8，长度为 8
未找到字符串

res = [[str1 substringFromIndex: 8] substringToIndex: 6];

subRange = [str1 rangeOfString: @"string A"];

```objectivec
str1 = @"This is a string";
...
str1 = [str1 substringFromIndex: 5];
```

## 基本字符串操作 - 可变字符串

```objectivec
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *str1 = @"This is string A";
        NSString *search, *replace;
        NSMutableString *mstr;
        NSRange substr;

        // Create mutable string from nonmutable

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
    }
    return 0;
}
```

这是字符串 A
这是可变字符串 A
这是可变字符串 A 和字符串 B
这是可变字符串 A 和字符串 B 和字符串 C
这是可变字符串 B 和字符串 C
这是可变字符串 C
这是字符串 A
这是一个可变字符串
一个可变字符串的示例
An exXmple of X mutXble string

mstr = [NSMutableString stringWithString: str1];

这是可变字符串 A 和字符串 B 和字符串 C

[mstr replaceCharactersInRange: NSMakeRange(8, 8)
withString: @"a mutable string"];

[mstr replaceOccurrencesOfString: search
withString: replace
options: nil
range: NSMakeRange (0, [mstr length]));]

```objectivec
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    int i;
    @autoreleasepool {
        // Create an array to contain the month names

        NSArray *monthNames = [NSArray arrayWithObjects:
           @"January", @"February", @"March", @"April",
           @"May", @"June", @"July", @"August", @"September",
           @"October", @"November", @"December", nil];

        // Now list all the elements in the array

        NSLog (@"Month Name");
        NSLog (@"====== ==========");

        for (i = 0; i < 12; ++i)
            NSLog (@" %2i %@ ", i + 1, [monthNames objectAtIndex: i]);
    }
    return 0;
}
```

```objectivec
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    int i;
    @autoreleasepool {
        // Create an array to contain the month names
        NSArray *monthNames = @[@"January", @"February", @"March", @"April",
                                @"May", @"June", @"July", @"August", @"September",
                                @"October", @"November", @"December"];
        // Now list all the elements in the array
        NSLog (@"Month  Name");
        NSLog (@"=====  =====");
        for (i = 0; i < 12; ++i)
            NSLog (@" %2i  %@", i + 1, monthNames[i]);
    }
    return 0;
}
```

```objectivec
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableArray *numbers = [NSMutableArray array];
        int     i;

        // Create an array with the numbers 0-9

        for (i = 0; i < 10; ++i )
            numbers[i] = @(i);

        // Sequence through the array and display the values

        for (i = 0; i < 10; ++i )
            NSLog (@"%@", numbers[i]);

        // Look how NSLog can display it with a single @ format

        NSLog (@"===== Using a single NSLog");
        NSLog (@"%@", numbers);
    }
    return 0;
}
```

2013-11-12 15:25:42.701 prog15.7[6379:903] 0
2013-11-12 15:25:42.704 prog15.7[6379:903] 1
2013-11-12 15:25:42.704 prog15.7[6379:903] 2
2013-11-12 15:25:42.704 prog15.7[6379:903] 3
2013-11-12 15:25:42.705 prog15.7[6379:903] 4
2013-11-12 15:25:42.705 prog15.7[6379:903] 5
2013-11-12 15:25:42.705 prog15.7[6379:903] 6
2013-11-12 15:25:42.706 prog15.7[6379:903] 7
2013-11-12 15:25:42.706 prog15.7[6379:903] 8
2013-11-12 15:25:42.706 prog15.7[6379:903] 9
2013-11-12 15:25:42.707 prog15.7[6379:903] ===== Using a single NSLog
2013-11-12 15:25:42.707 prog15.7[6379:903] (
    0,
    1,
    2,
    3,
    4,
    5,
    6,
    7,
    8,
    9,
)

```objectivec
#import <Foundation/Foundation.h>

@interface AddressCard: NSObject

- (void) setName: (NSString *) theName;
- (void) setEmail: (NSString *) theEmail;
- (NSString *) name;
- (NSString *) email;

- (void) print;

@end
```

```objectivec
#import "AddressCard.h"

@implementation AddressCard
{
    NSString *name;
    NSString *email;
}

- (void) setName: (NSString *) theName
{
    name = [NSString stringWithString: theName];
}

- (void) setEmail: (NSString *) theEmail
{
    email = [NSString stringWithString: theEmail];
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
    NSLog (@"========================================");
    NSLog (@"|");
    NSLog (@"| %-31s |", [name UTF8String]);
    NSLog (@"| %-31s |", [email UTF8String]);
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|       O              O       |");
    NSLog (@"========================================");
}

@end
```

- (void) setName: (NSString *) theName
{
    name = theName;
}

- (void) setEmail: (NSString *) theEmail
{
    email = theEmail;
}

```objectivec
#import "AddressCard.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *aName = @"Julia Kochan";
        NSString *aEmail = @"jewls337@axlc.com";
        AddressCard *card1 = [[AddressCard alloc] init];

        [card1 setName: aName];
        [card1 setEmail: aEmail];
        [card1 print];
    }
    return 0;
}
```

- (void) setName: (NSString *) theName
{
    if (name != theName)
        name = [NSString stringWithString: theName];
}

- (void) setEmail: (NSString *) theEmail
{
    if (email != theEmail)
        email = [NSString stringWithString: theEmail];
}

```objectivec
#import <Foundation/Foundation.h>

@interface AddressCard: NSObject

@property (copy, nonatomic) NSString *name, *email;
-(void) print;

@end
```

@property (copy, nonatomic) NSString *name, *email;

```objectivec
#import "AddressCard.h"

@implementation AddressCard

@synthesize name, email;

- (void) print
{
    NSLog (@"=====================================");
    NSLog (@"|");
    NSLog (@"| %-31s |", [name UTF8String]);
    NSLog (@"| %-31s |", [email UTF8String]);
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"| O O |");
    NSLog (@"|=====================================");
}

@end
```




```
- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    self.name = theName;
    self.email = theEmail;
}
```

```
#import "AddressCard.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *aName = @"Julia Kochan";
        NSString *aEmail = @"jewls337@axlc.com";
        NSString *bName = @"Tony Iannino";
        NSString *bEmail = @"tony.iannino@techfitness.com";

        AddressCard *card1 = [[AddressCard alloc] init];
        AddressCard *card2 = [[AddressCard alloc] init];

        [card1 setName: aName andEmail: aEmail];
        [card2 setName: bName andEmail: bEmail];

        [card1 print];
        [card2 print];
    }
    return 0;
}
```

Julia Kochan
jewls337@axlc.com

Tony Iannino
tony.iannino@techfitness.com

```
#import <Foundation/Foundation.h>
#import "AddressCard.h"

@interface AddressBook: NSObject

@property (nonatomic, copy) NSString *bookName;
@property (nonatomic, strong) NSMutableArray *book;

- (instancetype) initWithName: (NSString *) name;
- (void) addCard: (AddressCard *) theCard;
- (NSUInteger) entries;
- (void) list;

@end
```

```
#import "AddressBook.h"

@implementation AddressBook

@synthesize bookName, book;

// set up the AddressBook's name and an empty book

- (instancetype) initWithName: (NSString *) name
{
    self = [super init];

    if (self) {
        bookName = [NSString stringWithString: name];
        book = [NSMutableArray array];
    }

    return self;
}

- (instancetype) init
{
    return [self initWithName: @"NoName"];
}

- (void) addCard: (AddressCard *) theCard
{
    [book addObject: theCard];
}

- (NSUInteger) entries
{
    return [book count];
}

- (void) list
{
    NSLog (@"========== Contents of: %@ ==========", bookName);

    for ( AddressCard *theCard in book )
        NSLog (@"%-20s %-32s", [theCard.name UTF8String],
                [theCard.email UTF8String]);

    NSLog (@"================================================");
}

@end
```

```
for ( AddressCard *theCard in book )
    NSLog (@"%-20s %-32s", [theCard.name UTF8String],
           [theCard.email UTF8String]);
```

```
#import "AddressBook.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *aName = @"Julia Kochan";
        NSString *aEmail = @"jewls337@axlc.com";
        NSString *bName = @"Tony Iannino";
        NSString *bEmail = @"tony.iannino@techfitness.com";
        NSString *cName = @"Stephen Kochan";
        NSString *cEmail = @"steve@classroomM.com";
        NSString *dName = @"Jamie Baker";
        NSString *dEmail = @"jbaker@classroomM.com";

        AddressCard *card1 = [[AddressCard alloc] init];
        AddressCard *card2 = [[AddressCard alloc] init];
        AddressCard *card3 = [[AddressCard alloc] init];
        AddressCard *card4 = [[AddressCard alloc] init];

        // Set up a new address book

        AddressBook *myBook = [[AddressBook alloc]
                initWithName: @"Linda's Address Book"];

        NSLog (@"Entries in address book after creation: %li",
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

        NSLog (@"Entries in address book after adding cards: %li",
               [myBook entries]);

        // List all the entries in the book now

        [myBook list];
    }
    return 0;
}
```

创建地址簿后的条目数: 0
添加卡片后地址簿中的条目数: 4

========== 内容: Linda's Address Book ==========

- Julia Kochan: jewls337@axlc.com
- Tony Iannino: tony.iannino@techfitness.com
- Stephen Kochan: steve@classroomM.com
- Jamie Baker: jbaker@classroomM.com

================================================

```
- (void) list
{
    NSLog (@"============ Contents of: %@ ============", bookName);

    [self enumerateObjectsUsingBlock:
     ^(AddressCard *theCard, NSUInteger idx, BOOL *stop) {
         NSLog (@"%-20s %-32s", [theCard.name UTF8String],
                [theCard.email UTF8String]);

         NSLog (@"==============================================");
     }
    ];
}
```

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

```
#import "AddressBook.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *aName = @"Julia Kochan";
        NSString *aEmail = @"jewls337@axlc.com";
        NSString *bName = @"Tony Iannino";
        NSString *bEmail = @"tony.iannino@techfitness.com";
        NSString *cName = @"Stephen Kochan";
        NSString *cEmail = @"steve@classroomM.com";
        NSString *dName = @"Jamie Baker";
        NSString *dEmail = @"jbaker@classroomM.com";
        AddressCard *card1 = [[AddressCard alloc] init];
        AddressCard *card2 = [[AddressCard alloc] init];
        AddressCard *card3 = [[AddressCard alloc] init];
        AddressCard *card4 = [[AddressCard alloc] init];
        AddressBook *myBook = [[AddressBook alloc]
            initWithName: @"Linda's Address Book"];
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
        NSLog(@"Stephen Kochan");
        myCard = [myBook lookup: @"stephen kochan"];

        if (myCard != nil)
            [myCard print];
        else
            NSLog(@"Not found!");

        // Try another lookup
        NSLog(@"Haibo Zhang");
        myCard = [myBook lookup: @"Haibo Zhang"];

        if (myCard != nil)
            [myCard print];
        else
            NSLog(@"Not found!");
    }
    return 0;
}
```

查找: Stephen Kochan

Stephen Kochan
steve@classroomM.com

查找: Haibo Zhang

未找到!

```
matches = [myBook lookup: @"steve"];
```

```
#import "AddressCard.h"

@interface AddressBook: NSObject

@property (nonatomic, copy) NSString *bookName;
@property (nonatomic, strong) NSMutableArray *book;

- (instancetype) initWithName: (NSString *) name;

- (void) addCard: (AddressCard *) theCard;
- (void) removeCard: (AddressCard *) theCard;

- (AddressCard *) lookup: (NSString *) theName;
- (int) entries;
- (void) list;

@end
```

```
- (void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}
```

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

```
#import "AddressBook.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *aName = @"Julia Kochan";
        NSString *aEmail = @"jewls337@axlc.com";
        NSString *bName = @"Tony Iannino";
        NSString *bEmail = @"tony.iannino@techfitness.com";
        NSString *cName = @"Stephen Kochan";
        NSString *cEmail = @"steve@classroomM.com";
        NSString *dName = @"Jamie Baker";
        NSString *dEmail = @"jbaker@classroomM.com";

        AddressCard *card1 = [[AddressCard alloc] init];
        AddressCard *card2 = [[AddressCard alloc] init];
        AddressCard *card3 = [[AddressCard alloc] init];
        AddressCard *card4 = [[AddressCard alloc] init];

        AddressBook *myBook = [[AddressBook alloc]
                               initWithName: @"Linda's Address Book"];

        AddressCard *myCard;

        // Now set up four address cards

        [card1 setName: aName andEmail: aEmail];
        [card2 setName: bName andEmail: bEmail];
        [card3 setName: cName andEmail: cEmail];
        [card4 setName: dName andEmail: dEmail];

        // Add some cards to the address book

        [myBook addCard: card1];
    }
}
```





```objc
[myBook addCard: card2];
[myBook addCard: card3];
[myBook addCard: card4];
```

// Look up a person by name
NSLog (@"Lookup: Stephen Kochan");
myCard = [myBook lookup: @"Stephen Kochan"];

if (myCard != nil)
    [myCard print];
else
    NSLog (@"Not found!");

// Now remove the entry from the phone book
[myBook removeCard: myCard];
[myBook list]; // verify it's gone

}
return 0;
}

## 查找：Stephen Kochan

Stephen Kochan
steve@classroomM.com

## Linda's 地址簿内容

- Julia Kochan jewls337@axlc.com
- Tony Iannino tony.iannino@techfitness.com
- Jamie Baker jbaker@classroomM.com

```objc
-(void) sort
{
    [book sortUsingSelector:@selector(compareNames:)];
}
```

// Compare the two names from the specified address cards
-(NSComparisonResult) compareNames: (id) element
{
    return [name compare: [element name]];
}
```

```objc
#import "AddressBook.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *aName = @"Julia Kochan";
        NSString *aEmail = @"jewls337@axlc.com";
        NSString *bName = @"Tony Iannino";
        NSString *bEmail = @"tony.iannino@techfitness.com";
        NSString *cName = @"Stephen Kochan";
        NSString *cEmail = @"steve@classroomM.com";
        NSString *dName = @"Jamie Baker";
        NSString *dEmail = @"jbaker@classroomM.com";

        AddressCard *card1 = [[AddressCard alloc] init];
        AddressCard *card2 = [[AddressCard alloc] init];
        AddressCard *card3 = [[AddressCard alloc] init];
        AddressCard *card4 = [[AddressCard alloc] init];

        AddressBook *myBook = [AddressBook alloc];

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
    }
    return 0;
}
```

===== Linda's 地址簿内容 =====
Julia Kochan jewls337@axlc.com
Tony Iannino tony.iannino@techfitness.com
Stephen Kochan steve@classroomM.com
Jamie Baker jbaker@classroomM.com
===== Linda's 地址簿内容 =====

===== Linda's 地址簿内容 =====
Jamie Baker jbaker@classroomM.com
Julia Kochan jewls337@axlc.com
Stephen Kochan steve@classroomM.com
Tony Iannino tony.iannino@techfitness.com
===== Linda's 地址簿内容 =====

## - (NSArray *) sortedArrayUsingComparator: (NSComparator) block

```objc
- (void) sortUsingComparator:(NSComparator) block
```

```objc
typedef NSComparisonResult (^NSComparator)(id obj1, id obj2);
```

```objc
- (void) sort
{
    [book sortUsingComparator:
    ^(id obj1, id obj2) {
        return [obj1 compareNames: obj2];
    } ];
}
```

```objc
-(void) sort
{
  [book sortUsingComparator:
    ^(id obj1, id obj2) {
      return [[obj1 name] compare: [obj2 name]];
    } ];
}
```

```objc
CGPoint myPoint;
NSValue *pointObj;
NSMutableArray *touchPoints = [NSMutableArray array];
...
myPoint.x = 100; // set the point to (100, 200)
myPoint.y = 200;
...
pointObj = [NSValue valueWithPoint: myPoint]; // make it an object
[touchPoints addObject: pointObj];
...
myPoint = [[touchPoints lastObject] pointValue];
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableDictionary *glossary = [NSMutableDictionary dictionary];
    
        // Store three entries in the glossary
    
        [glossary setObject: @"A class defined so other classes can inherit from it"
                     forKey: @"abstract class" ];
        [glossary setObject: @"To implement all the methods defined in a protocol"
                     forKey: @"adopt"];
        [glossary setObject: @"Storing an object for later use"
                     forKey: @"archiving"];
    
        // Retrieve and display them
    
        NSLog (@"abstract class: %@", [glossary objectForKey: @"abstract class"]);
        NSLog (@"adopt: %@", [glossary objectForKey: @"adopt"]);
        NSLog (@"archiving: %@", [glossary objectForKey: @"archiving"]);
    }
    return 0;
}
```

abstract class: 为其他类可继承而定义的类
adopt: 实现协议中定义的所有方法
archiving: 将对象存储以供以后使用

```objc
[NSMutableDictionary dictionary]
```

```objc
[dict setObject: object forKey: key]
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableDictionary *glossary = [NSMutableDictionary dictionary];

        // Store three entries in the glossary

        glossary[@"abstract class"] =
            @"A class defined so other classes can inherit from it";
        glossary[@"adopt"] =
            @"To implement all the methods defined in a protocol";
        glossary[@"archiving"] = @"Storing an object for later use";

        // Retrieve and display them

        NSLog (@"abstract class: %@", glossary[@"abstract class"]);
        NSLog (@"adopt: %@", glossary[@"adopt"]);
        NSLog (@"archiving: %@", glossary[@"archiving"]);
    }

    return 0;
}
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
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
    }
    return 0;
}
```

abstract class: 为其他类可继承而定义的类
adopt: 实现协议中定义的所有方法
archiving: 将对象存储以供以后使用

```objc
@{ key1 : object1, key2 : object2, ...., keyn : objectn }
```

```objc
NSDictionary *glossary = @{
    @"abstract class" :
        @"A class defined so other classes can inherit from it",
    @"adopt" : @"To implement all the methods defined in a protocol",
    @"archiving" : @"Storing an object for later use"
};
```

```objc
NSArray *keys = [states allKeys];

keys = [keys sortedArrayUsingComparator:
    ^(id obj1, id obj2) {
        return [obj1 compare: obj2];
    } ];

for (NSString *aState in keys)
    NSLog (@"State: %@ Capital: %@", aState, states[aState]);
```

```objc
#import <Foundation/Foundation.h>

// Add a print method to NSSet with the Printing category

@interface NSSet (Printing)
- (void) print;
@end

@implementation NSSet (Printing)
- (void) print {
    printf("{ ");

    for (NSNumber *element in self)
        printf(" %li ", (long) [element integerValue]);

    printf("}\n");
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {

        NSMutableSet *set1 = [NSMutableSet setWithObjects:
                              @1, @3, @5, @10, nil];
        NSSet *set2 = [NSSet setWithObjects:
                       @-5, @100, @3, @5, nil];
        NSSet *set3 = [NSSet setWithObjects:
                       @12, @200, @3, nil];

        NSLog (@"set1: ");
        [set1 print];
        NSLog (@"set2: ");
        [set2 print];

        // Equality test
        if ([set1 isEqualToSet: set2] == YES)
            NSLog (@"set1 equals set2");
        else
            NSLog (@"set1 is not equal to set2");

        // Membership test
        if ([set1 containsObject: @10] == YES)
            NSLog (@"set1 contains 10");
        else
            NSLog (@"set1 does not contain 10");

        if ([set2 containsObject: @10] == YES)
            NSLog (@"set2 contains 10");
        else
            NSLog (@"set2 does not contain 10");

        // add and remove objects from mutable set set1
        [set1 addObject: @4];
        [set1 removeObject:@10];
        NSLog (@"set1 after adding 4 and removing 10: ");
        [set1 print];

        // get intersection of two sets
        [set1 intersectSet: set2];
        NSLog (@"set1 intersect set2: ");
        [set1 print];

        // union of two sets
        [set1 unionSet:set3];
        NSLog (@"set1 union set3: ");
        [set1 print];
    }
    return 0;
}
```



set1:
{ 3 10 1 5 }
set2:
{ 100 3 -5 5 }
set1 不等于 set2
set1 包含 10
set2 不包含 10
set1 在添加 4 并移除 10 后：
{ 3 1 5 4 }
set1 与 set2 的交集：
{ 3 5 }
set1 与 set3 的并集：
{ 12 3 5 200 }

```objective-c
-(AddressCard *) lookup: (NSString *) theName
{
    NSUInteger result = [book indexOfObjectPassingTest:
    ^ (id obj, NSUInteger idx, BOOL *stop)
    {
        if ([[obj name] caseInsensitiveCompare: theName] == NSOrderedSame) {
            return YES;
        }
        else
            return NO; // keep looking
    } ];

// See if we found a match
if (result != NSNotFound) // there should only be one element
    return book[result];
else
    return nil;
}
```

```objective-c
- (NSIndexSet *) lookupAll: (NSString *) theName
{
    NSIndexSet *result = [book indexesOfObjectsPassingTest:
        ^(id obj, NSUInteger idx, BOOL *stop)
        {
            if ([[obj name] caseInsensitiveCompare: theName] == NSOrderedSame)
                return YES; // found a match, keep going
            else
                return NO; // keep looking
        } ];

    // Return the result

    return result;
}
```

```objective-c
- (unsigned long) elapsedDays: (NSDate *) theDate;
```

```objective-c
- (BOOL) removeName: (NSString *) theName;
```

```objective-c
NSFileManager *fm;
...
fm = [NSFileManager defaultManager];
```

```objective-c
[fm removeItemAtPath: @"todolist" error: NULL];
```

```objective-c
if ([fm removeItemAtPath:@"/todolist" error: NULL] == NO) {
NSLog (@"Couldn't remove file todolist");
return 1;
}
```

这是一个包含一些数据的测试文件。
这里还有另一行数据。
这是第三行。

```objective-c
// Basic File operations
// Assumes the existence of a file called "testfile"
// in the current directory

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    @autoreleasepool {
        NSString    *fName = @"testfile";
        NSFileManager   *fm;
        NSDictionary    *attr;

        // Need to create an instance of the file manager

        fm = [NSFileManager defaultManager];

        // Let's make sure our test file exists first

        if ( [fm fileExistsAtPath: fName] == NO ) {
            NSLog(@"File doesn't exist!");
            return 1;
        }

        //now let's make a copy

        if ( [fm copyItemAtPath: fName toPath: @"newfile" error: NULL] == NO ) {
            NSLog(@"File Copy failed!");
            return 2;
        }

        // Now let's test to see if the two files are equal

        if ( [fm contentsEqualAtPath: fName andPath: @"newfile"] == NO ) {
            NSLog(@"Files are Not Equal!");
            return 3;
        }

        // Now let's rename the copy

        if ( [fm moveItemAtPath: @"newfile" toPath: @"newfile2"
            error: NULL] == NO ) {
            NSLog(@"File rename Failed");
            return 4;
        }

        // get the size of the newfile2

        if ((attr = [fm attributesOfItemAtPath: @"newfile2" error: NULL])
        == nil) {
            NSLog(@"Couldn't get file attributes!");
            return 5;
        }

        NSLog(@"File size is %llu bytes",
            [[attr objectForKey: NSFileSize] unsignedLongLongValue]);

        // And finally, let's delete the original file

        if ([fm removeItemAtPath: fName error: NULL] == NO) {
            NSLog(@"file removal failed");
            return 6;
        }

        NSLog(@"All operations were successful");

        // Display the contents of the newly created file

        NSLog(@"%@", [NSString stringWithContentsOfFile:
            @"newfile2" encoding:NSUTF8StringEncoding error:NULL]);

        return 0;
    }
}
```

文件大小为 84 字节
所有操作均成功！

这是一个包含一些数据的测试文件。
这里还有另一行数据。
这是第三行。

```objective-c
// Make a copy of a file
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSFileManager   *fm;
        NSData          *fileData;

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
            NSLog (@"Couldn't create the copy!");
            return 2;
        }

        NSLog (@"File copy was successful!");
    }
    return 0;
}
```

```objective-c
// Some basic directory operations

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString     *dirName = @"testdir";
        NSString     *path;
        NSFileManager *fm;

        // Need to create an instance of the file manager
        fm = [NSFileManager defaultManager];

        // Get current directory
        path = [fm currentDirectoryPath];
        NSLog (@"Current directory path is %@", path);

        // Create a new directory
        if ([fm createDirectoryAtPath: dirName withIntermediateDirectories: YES
                    attributes: nil error: NULL] == NO) {
            NSLog (@"Couldn't create directory!");
            return 1;
        }

        // Rename the new directory
        if ([fm moveItemAtPath: dirName toPath: @"newdir" error: NULL] == NO) {
            NSLog (@"Directory rename failed!");
            return 2;
        }
    }
}
```

```objective-c
// Change directory into the new directory

if ([fm changeCurrentDirectoryPath: @"newdir"] == NO) {
    NSLog (@"Change directory failed!");
    return 3;
}

// Now get and display current working directory

path = [fm currentDirectoryPath];
NSLog (@"Current directory path is %@", path);

NSLog (@"All operations were successful!");
}
return 0;
}
```

当前目录路径是 /Users/stevekochan/progs/ch16
当前目录路径是 /Users/stevekochan/progs/ch16/newdir
所有操作均成功！

```objective-c
// Enumerate the contents of a directory

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString    *path;
        NSFileManager   *fm;
        NSDirectoryEnumerator *dirEnum;
        NSArray     *dirArray;

        // Need to create an instance of the file manager
        fm = [NSFileManager defaultManager];

        // Get current working directory path
        path = [fm currentDirectoryPath];

        // Enumerate the directory
        dirEnum = [fm enumeratorAtPath: path];

        NSLog (@"Contents of %@", path);

        while ( (path = [dirEnum nextObject]) != nil)
            NSLog (@"%@", path);

        // Another way to enumerate a directory
        dirArray = [fm contentsOfDirectoryAtPath:
                    [fm currentDirectoryPath] error: NULL];
        NSLog (@"Contents using contentsOfDirectoryAtPath:error:");

        for ( path in dirArray )
            NSLog (@"%@", path);
    }
    return 0;
}
```

/Users/stevekochan/mysrc/ch16 的内容：
a.out
dir1.m
dir2.m
file1.m
newdir
newdir/file1.m
newdir/output
path1.m
testfile

使用 contentsOfDirectoryAtPath:error: 获取的内容：
a.out
dir1.m
dir2.m
file1.m
newdir
path1.m
testfile

```objective-c
dirEnum = [fm enumeratorAtPath: path];

NSLog (@"Contents of %@", path);
while ((path = [dirEnum nextObject]) != nil)
    NSLog (@"%@", path);
```

```objective-c
while ((path = [dirEnum nextObject]) != nil) {
    NSLog (@"%@", path)
}

[fm fileExistsAtPath: path isDirectory: &flag];
if (flag == YES)
    [dirEnum skipDescendents];
}
```

```objective-c
// Some basic path operations

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString            *fName = @"path.m";
        NSFileManager       *fm;
        NSString            *path, *tempdir, *extension, *homedir, *fullpath;
        
        NSArray             *components;
        
        fm = [NSFileManager defaultManager];
        
        // Get the temporary working directory
        
        tempdir = NSTemporaryDirectory ();
        
        NSLog (@"Temporary Directory is %@", tempdir);
        
        // Extract the base directory from current directory
        
        path = [fm currentDirectoryPath];
        NSLog (@"Base dir is %@", [path lastPathComponent]);
        
        // Create a full path to the file fName in current directory
        
        fullpath = [path stringByAppendingPathComponent: fName];
        NSLog (@"fullpath to %@ is %@", fName, fullpath);
        
        // Get the filename extension
        
        extension = [fullpath pathExtension];
    }
}
```



```
NSLog (@"extension for %@ is %@", fullpath, extension);

// Get user's home directory
homedir = NSHomeDirectory ();
NSLog (@"Your home directory is %@", homedir);

// Divide a path into its components
components = [homedir pathComponents];

for ( path in components )
    NSLog (@"%@", path);
}
return 0;
}
```

临时目录是 /var/folders/HT/HTyGIvSNHTuNb6rNMu0Q7E++-+TI/-Tmp-/
基目录是 examples
path.m 的完整路径是 /Users/stevekochan/progs/examples/path.m
/Users/stevekochan/progs/examples/path.m 的扩展名是 m
你的主目录是 /Users/stevekochan
/
Users
stevekochan

```
-(NSString *) saveFilePath
{
    NSArray *dirList = NSSearchPathForDirectoriesInDomains
    (NSDocumentDirectory, NSUserDomainMask, YES);
    NSString *docDir = dirList[0];

    return [docDir stringByAppendingPathComponent: @"saveFile"];
}
```

```
// Implement a basic copy utility

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSFileManager     *fm;
        NSString          *source, *dest;
        BOOL              isDir;
        NSProcessInfo     *proc = [NSProcessInfo processInfo];
        NSArray           *args = [proc arguments];

        fm = [NSFileManager defaultManager];

        // Check for two arguments on the command line
        if ([args count] != 3) {
            NSLog (@"Usage: %@ src dest", [proc processName]);
            return 1;
        }

        source = args[1];
        dest = args[2];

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
    NSLog(@"Copy failed!");
    return 3;
}

NSLog(@"Copy of %@ to %@ succeeded!", source, dest);
}
return 0;
}
```

$ ls -l             查看我们有哪些文件
total 96
-rwxr-xr-x 1 steveboc staff 19956 Jul 24 14:33 copy
-rw-r--r-- 1 steveboc staff 1484 Jul 24 14:32 copy.m
-rw-r----- 1 steveboc staff 1403 Jul 24 13:00 file1.m
drwxr-xr-x 2 steveboc staff 68 Jul 24 14:40 newdir
-rw-r--r-- 1 steveboc staff 1567 Jul 24 14:12 path1.m
-rw-r--r-- 1 steveboc staff 84 Jul 24 13:22 testfile
$ copy              不带参数尝试
用法：copy src dest
$ copy foo copy2
无法读取 foo
$ copy copy.m backup.m
从 copy.m 复制到 backup.m 成功！
$ diff copy.m backup.m  比较文件
$ copy copy.m newdir   尝试复制到目录中
从 copy.m 复制到 newdir/copy.m 成功！
$ ls -l newdir
total 8
-rw-r--r-- 1 steveboc staff 1484 Jul 24 14:44 copy.m
$

```
[fm fileExistsAtPath: dest isDirectory: &isDir];
```

```
// Some basic file handle operations
// Assumes the existence of a file called "testfile"
// in the current working directory

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
  @autoreleasepool {
    NSFileHandle   *inFile, *outFile;
    NSData         *buffer;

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
  }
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
    NSUTF8StringEncoding error: NULL]);
}
return 0;
}
```

这是一个包含一些数据的测试文件。
这里是另一行数据。
还有第三行。

```
[databaseHandle seekToFileOffset: 10];
```

```
[databaseHandle seekToFileOffset:
[databaseHandle offsetInFile] + 128];
```

```
[databaseHandle seekToFileOffset:
[databaseHandle offsetInFile] - 5 * sizeof (int));
```

```
// Append the file "fileA" to the end of "fileB"

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSFileHandle      *inFile, *outFile;
        NSData            *buffer;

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
    encoding: NSUTF8StringEncoding error: NULL]);
}
return 0;
}
```

这是第一个文件中的第 1 行。
这是第一个文件中的第 2 行。

这是第二个文件中的第 1 行。
这是第二个文件中的第 2 行。

fileB 的内容
这是第二个文件中的第 1 行。
这是第二个文件中的第 2 行。
这是第一个文件中的第 1 行。
这是第一个文件中的第 2 行。

```objective-c
// Read the contents of a file stored at a URL

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    @autoreleasepool {
        NSURL *myURL = [NSURL URLWithString: @"http://classroomM.com"];

        NSString *myHomePage = [NSString stringWithContentsOfURL: myURL
                             encoding: NSASCIIStringEncoding error: NULL];

        NSLog(@"%@", myHomePage);
    }
    return 0;
}
```

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"><head>
<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />
<meta http-equiv="Content-Style-Type" content="text/css" />
<meta name="google-site-verification" content=
"J75bIyb6mDQITzHDxWDph1bNC8rvUc0OzLj8gzlj9y8" />
<title>iPhone Online Course and iPhone Programming Training - Home</title>
...
```

```
NSString *txtFilePath = [[NSBundle mainBundle]
pathForResource: @"instructions" ofType: @"txt"];
```

```
NSString *instructions = [NSString stringWithContentsOfFile: txtFilePath
encoding: NSUTF8StringEncoding error: NULL];
```

```
NSArray *birds = [[NSBundle mainBundle] pathsForResourcesOfType:@".jpg"
inDirectory:@".birdImages"];
```

```
$ copy copy1.m file1.m file2.m progs
```

```
$ myfind /Users proposal.doc
/Users/stevekochan/MyDocuments/proposals/proposal.doc
$
```

```
NSArray *myData = [NSArray arrayWithContentsOfFile: @"database1"];
```

```
myData = [NSArray arrayWithContentsOfFile: @"database2"];
```

```
int main (int argc, char * argv[]) {
  @autoreleasepool {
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
  }

  return 0;
}
```





```objective-c
- (Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)
    // result will store the result of the addition

    Fraction *result = [[Fraction alloc] init];
    result.numerator = numerator * f.denominator + denominator *
                       f.numerator;

    result.denominator = denominator * f.denominator;

    [result reduce];
    return result;
}
```

```objective-c
Fraction *result = [[Fraction alloc] init] autorelease;
```

```objective-c
#import <UIKit/UIKit.h>

@interface myView : UIView
@property (nonatomic, retain) NSMutableArray *data;
@end
```

```objective-c
data = [NSMutableArray array];
```

```objective-c
data = [[NSMutableArray array] retain]; // survives draining of pool
```

```objective-c
data = [[NSMutableArray alloc] init]; // not autoreleased
```

```objective-c
self.data = [NSMutableArray array]; // uses the setter method
```

```objective-c
if (property != newValue) {
    [property release];
    property = [newValue retain];
}
```

```objective-c
if (property != newValue) {
    [property release];
    property = [newValue copy];
}
```

```objective-c
Fraction *f1 = [[Fraction alloc] init];
Fraction *f2 = [[Fraction alloc] init];

[f1 setTo: 1 over: 2];
[f2 setTo: 2 over: 3];
```

```objective-c
[f1 retain]; // retain new value
[f2 release]; // release the old value
f2 = f1; // copy the reference
```

```objective-c
@property (strong, nonatomic) NSMutableArray *birdNames;
```

```objective-c
@property (weak, nonatomic) UIView *parentView;
```

```cpp
for (i = 0; i < n; ++i) {
    @autoreleasepool {
        ... // lots of work with temporary objects here
    }
}
```

```objective-c
dataArray2 = dataArray;
[dataArray2 removeObjectAtIndex: 0];
```

```objective-c
dataArray2 = [dataArray mutableCopy];
```

```objective-c
[dataArray2 removeObjectAtIndex: 0];
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
                                     @"one", @"two", @"three", @"four", nil];
        NSMutableArray *dataArray2;

        // simple assignment
        dataArray2 = dataArray;
        [dataArray2 removeObjectAtIndex: 0];

        NSLog (@"dataArray: ");
        for ( NSString *elem in dataArray )
            NSLog (@" %@", elem);

        NSLog (@"dataArray2: ");
        for ( NSString *elem in dataArray2 )
            NSLog (@" %@", elem);

        // try a copy, then remove the first element from the copy
        dataArray2 = [dataArray mutableCopy];
        [dataArray2 removeObjectAtIndex: 0];

        NSLog (@"dataArray: ");
        for ( NSString *elem in dataArray )
            NSLog (@" %@", elem);

        NSLog (@"dataArray2: ");
        for ( NSString *elem in dataArray2 )
            NSLog (@" %@", elem);
    }
    return 0;
}
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableArray  *dataArray = [NSMutableArray arrayWithObjects:
                                      [NSMutableString stringWithString: @"one"],
                                      [NSMutableString stringWithString: @"two"],
                                      [NSMutableString stringWithString: @"three"],
                                      nil
                                      ];
        NSMutableArray  *dataArray2;
        NSMutableString *mStr;

        NSLog (@"dataArray:  ");
        for ( NSString *elem in dataArray )
            NSLog (@"  %@", elem);

        // make a copy, then change one of the strings

        dataArray2 = [dataArray mutableCopy];

        mStr = dataArray[0];
        [mStr appendString: @"ONE"];

        NSLog (@"dataArray:  ");
        for ( NSString *elem in dataArray )
            NSLog (@"  %@", elem);

        NSLog (@"dataArray2: ");
        for ( NSString *elem in dataArray2 )
            NSLog (@"  %@", elem);
    }
    return 0;
}
```

```objective-c
mStr = [NSMutableString stringWithString: dataArray2[0]];
```

```objective-c
[mStr appendString:@"ONE"];
[dataArray2 replaceObjectAtIndex: 0 withObject: mStr];
```

```objective-c
newBook = [myBook mutableCopy];
```

```
*** -[AddressBook copyWithZone:]: selector not recognized
*** Uncaught exception:
*** -[AddressBook copyWithZone:]: selector not recognized
```

```objective-c
@interface Fraction: NSObject <NSCopying>
```

```objective-c
-(id) copyWithZone: (NSZone *) zone
{
    Fraction *newFract = [[Fraction allocWithZone: zone] init];
    [newFract setTo: numerator over: denominator];
    return newFract;
}
```

```objc
// Copying fractions

#import "Fraction.h"

int main (int argc, char * argv[])
{
  @autoreleasepool {
    Fraction *f1 = [[Fraction alloc] init];
    Fraction *f2;

    [f1 setTo: 2 over: 5];
    f2 = [f1 copy];

    [f2 setTo: 1 over: 3];
    [f1 print];
    [f2 print];
  }

  return 0;
}
```

```objective-c
Fraction *newFract = [[Fraction allocWithZone: zone] init];
```

```objective-c
id newFract = [[[self class] allocWithZone: zone] init];
```

```objective-c
- (void) setName: (NSString *) theName
{
   name = theName;
}
```

```objective-c
- (void) setName: (NSString *) theName
{
    name = [theName copy];
}
```

```objective-c
@property (nonatomic, copy) NSString *name;
```

```objective-c
- (void) setName: (NSString *) theName
{
    if (theName != name)
        name = [theName copy];
}
```

```objective-c
- (AddressCard *) copyWithZone: (NSZone *) zone
{
    AddressCard *newCard = [[AddressCard allocWithZone: zone] init];
    [newCard assignName: name andEmail: email];
    return newCard;
}

- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = theName;
    email = theEmail;
}
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSDictionary *glossary = @{
            @"abstract class":
            @"A class defined so other classes can inherit from it.",
            @"adopt":
            @"To implement all the methods defined in a protocol",
            @"archiving":
            @"Storing an object for later use. "
        };

        if ([glossary writeToFile: @"glossary" atomically: YES] == NO)
            NSLog (@"Save to file failed!");
    }
    return 0;
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN"
"http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>abstract class</key>
	<string>A class defined so other classes can inherit from it.</string>
	<key>adopt</key>
	<string>To implement all the methods defined in a protocol</string>
	<key>archiving</key>
	<string>Storing an object for later use. </string>
</dict>
</plist>
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSDictionary *glossary;

        glossary = [NSDictionary dictionaryWithContentsOfFile: @"glossary"];

        for ( NSString *key in glossary )
            NSLog (@"%@: %@", key, glossary[key]);
    }

    return 0;
}
```

```
archiving: Storing an object for later use.

abstract class: A class defined so other classes can inherit from it.

adopt: To implement all the methods defined in a protocol
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSDictionary *glossary = @{
            @"abstract class":
            @"A class defined so other classes can inherit from it.",
            @"adopt":
            @"To implement all the methods defined in a protocol",
            @"archiving":
            @"Storing an object for later use. "
        };

        [NSKeyedArchiver archiveRootObject: glossary toFile: @"glossary.archive"];
    }
    return 0;
}
```

```objective-c
[NSKeyedArchiver archiveRootObject: glossary toFile: @"glossary.archive"];
```

```objc
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSDictionary *glossary;

        glossary = [NSKeyedUnarchiver unarchiveObjectWithFile:
                    @"glossary.archive"];

        for ( NSString *key in glossary )
            NSLog(@"%@: %@", key, [glossary key]);
    }
    return 0;
}
```



- 抽象类：可由其他类继承的类。
- 遵循：实现协议中定义的所有方法
- 归档：将对象存储以供以后使用

```objective-c
glossary = [NSKeyedUnarchiver unarchiveObjectWithFile:
            @"glossary.archive"];
```

```objective-c
[NSKeyedArchiver archiveRootObject: myAddressBook toFile: @"addrbook.arch"];
```

```
*** -[AddressBook encodeWithCoder:]: selector not recognized
*** Uncaught exception: <NSInvalidArgumentException>
*** -[AddressBook encodeWithCoder:]: selector not recognized
archiveTest: received signal: Trace/BPT trap
```

```objective-c
#import <Foundation/Foundation.h>

@interface AddressCard: NSObject <NSCoding, NSCopying>
@property (copy, nonatomic) NSString *name, *email;

- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail;
- (NSComparisonResult) compareNames: (id) element;
- (void) print;

// Additional method for NSCopying protocol
- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail;

@end
```

```objective-c
- (void)encodeWithCoder: (NSCoder *) encoder
{
    [super encodeWithCoder: encoder];
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}

- (id) initWithCoder: (NSCoder *) decoder
{
    self = [super initWithCoder: decoder];
    name = [decoder decodeObjectForKey: @"AddressCardName"];
    email = [decoder decodeObjectForKey: @"AddressCardEmail"];

    return self;
}
```

```objective-c
@interface AddressBook: NSObject <NSCoding, NSCopying>
```

```objective-c
- (void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: bookName forKey: @"AddressBookBookName"];
    [encoder encodeObject: book forKey: @"AddressBookBook"];
}

- (id) initWithCoder: (NSCoder *) decoder
{
    bookName = [decoder decodeObjectForKey: @"AddressBookBookName"];
    book = [decoder decodeObjectForKey: @"AddressBookBook"];

    return self;
}
```

```objective-c
#import "AddressBook.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *aName = @"Julia Kochan";
        NSString *aEmail = @"jewls337@axlc.com";
        NSString *bName = @"Tony Iannino";
        NSString *bEmail = @"tony.iannino@techfitness.com";
        NSString *cName = @"Stephen Kochan";
        NSString *cEmail = @"steve@steve_kochan.com";
        NSString *dName = @"Jamie Baker";
        NSString *dEmail = @"jbaker@hitmail.com";

        AddressCard *card1 = [[AddressCard alloc] init];
        AddressCard *card2 = [[AddressCard alloc] init];
        AddressCard *card3 = [[AddressCard alloc] init];
        AddressCard *card4 = [[AddressCard alloc] init];

        AddressBook *myBook = [AddressBook alloc];

        // First set up four address cards

        [card1 setName: aName andEmail: aEmail];
        [card2 setName: bName andEmail: bEmail];
        [card3 setName: cName andEmail: cEmail];
        [card4 setName: dName andEmail: dEmail];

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
    }
    return 0;
}
```

```objective-c
#import "AddressBook.h"

int main (int argc, char * argv[])
{
    AddressBook *myBook;
    @autoreleasepool {
        myBook = [NSKeyedUnarchiver unarchiveObjectWithFile: @"addrbook.arch"];

        [myBook list];
    }
    return 0;
}
```

### 

| 姓名 | 电子邮件 |
|------|-------|
| Jamie Baker | jbaker@hitmail.com |
| Julia Kochan | jewls337@axlc.com |
| Stephen Kochan | steve@steve_kochan.com |
| Tony Iannino | tony.iannino@techfitness.com |

```objective-c
@interface Foo: NSObject <NSCoding>

@property (copy, nonatomic) NSString *strVal;
@property int intVal;
@property float floatVal;
@end
```

```objective-c
@implementation Foo

@synthesize strVal, intVal, floatVal;

- (void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: strVal forKey: @"FoostrVal"];
    [encoder encodeInt: intVal forKey: @"FoointVal"];
    [encoder encodeFloat: floatVal forKey: @"FoofloatVal"];
}

- (id) initWithCoder: (NSCoder *) decoder
{
    strVal = [decoder decodeObjectForKey: @"FoostrVal"];
    intVal = [decoder decodeIntForKey: @"FoointVal"];
    floatVal = [decoder decodeFloatForKey: @"FoofloatVal"];

    return self;
}

@end
```

```objective-c
#import <Foundation/Foundation.h>
#import "Foo.h" // Definition for our Foo class

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Foo *myFoo1 = [[Foo alloc] init];
        Foo *myFoo2;

        myFoo1.strVal = @"This is the string";
        myFoo1.intVal = 12345;
        myFoo1.floatVal = 98.6;

        [NSKeyedArchiver archiveRootObject: myFoo1 toFile: @"foo.arch"];

        myFoo2 = [NSKeyedUnarchiver unarchiveObjectWithFile: @"foo.arch"];
        NSLog (@"%@\n%i\n%g", myFoo2.strVal, myFoo2.intVal,
            myFoo2.floatVal);
    }
    return 0;
}
```

```objective-c
[encoder encodeObject: strVal forKey: @"FoostrVal"];
[encoder encodeInt: intVal forKey: @"FoointVal"];
[encoder encodeFloat: floatVal forKey: @"FoofloatVal"];
```

```objective-c
#import "AddressBook.h"
#import "Foo.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Foo                        *myFoo = [[Foo alloc] init];
        NSMutableData              *dataArea;
        NSKeyedArchiver            *archiver;
        AddressBook                *myBook;

        // Insert code from Program 19.7 to create an Address Book
        // in myBook containing four address cards

        myFoo.strVal = @"This is the string";
        myFoo.intVal = 12345;
        myFoo.floatVal = 98.6;

        // Set up a data area and connect it to an NSKeyedArchiver object
        dataArea = [NSMutableData data];

        archiver = [[NSKeyedArchiver alloc]
                    initForWritingWithMutableData: dataArea];

        // Now we can begin to archive objects
        [archiver encodeObject: myBook forKey: @"myaddrbook"];
        [archiver encodeObject: myFoo forKey: @"myfoo"];
        [archiver finishEncoding];

        // Write the archived data area to a file
        if ([dataArea writeToFile: @"myArchive" atomically: YES] == NO)
            NSLog (@"Archiving failed!");
    }

    return 0;
}
```

```objective-c
[dataArea writeToFile: @"myArchive" atomically: YES]
```

```objective-c
#import "AddressBook.h"
#import "Foo.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSData    *dataArea;
        NSKeyedUnarchiver *unarchiver;
        Foo       *myFoo;
        AddressBook   *myBook;
        // Read in the archive and connect an
        // NSKeyedUnarchiver object to it

        dataArea = [NSData dataWithContentsOfFile: @"myArchive"];

        if (! dataArea) {
            NSLog(@"Can't read back archive file!");
            return 1;
        }

        unarchiver = [[NSKeyedUnarchiver alloc]
                      initForReadingWithData: dataArea];

        // Decode the objects we previously stored in the archive
        myBook = [unarchiver decodeObjectForKey: @"myaddrbook"];
        myFoo = [unarchiver decodeObjectForKey: @"myFoo"];

        [unarchiver finishDecoding];

        // Verify that the restore was successful
        [myBook list];
        NSLog(@"%@\n%i\n%g", myFoo.strVal, myFoo.intVal,
              myFoo.floatVal);
    }
    return 0;
}
```

### 

| 姓名 | 电子邮件 |
|------|-------|
| Jamie Baker | jbaker@hitmail.com |
| Julia Kochan | jewls337@axlc.com |
| Stephen Kochan | steve@steve_kochan.com |
| Tony Iannino | tony.iannino@techfitness.com |

==================================================

这是字符串

12345

98.6

```objective-c
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSData    *data;
        NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
                                     [NSMutableString stringWithString: @"one"],
                                     [NSMutableString stringWithString: @"two"],
                                     [NSMutableString stringWithString: @"three"],
                                     nil
                                     ];

        NSMutableArray *dataArray2;
        NSMutableString *mStr;

        // Make a deep copy using the archiver
        data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
        dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];

        mStr = dataArray2[0];
        [mStr appendString: @"ONE"];

        NSLog (@"dataArray: ");
        for ( NSString *elem in dataArray )
            NSLog (@"%@", elem);

        NSLog (@"\ndataArray2: ");
        for ( NSString *elem in dataArray2 )
            NSLog (@"%@", elem);
    }
    return 0;
}
```





```objective-c
data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];
```

```objective-c
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData:
[NSKeyedArchiver archivedDataWithRootObject: dataArray]];
```

```objective-c
#import <UIKit/UIKit.h>

@interface CMViewController : UIViewController

@property (strong, nonatomic) IBOutlet UILabel *display;

- (IBAction) click1;

@end
```

```objective-c
#import "CMViewController.h"

@interface CMViewController ()

@end

@implementation CMViewController

@synthesize display;

- (IBAction) click1
{
    display.text = @"1";
}

- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view, typically from a nib.
}

- (void)didReceiveMemoryWarning
{
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can be recreated.
}

@end
```

```objective-c
#import <UIKit/UIKit.h>

@interface FCViewController : UIViewController

@property (strong, nonatomic) IBOutlet UILabel *display;

- (void) processDigit: (int) digit;
- (void) processOp: (char) theOp;
- (void) storeFracPart;

// Numeric keys

- (IBAction) clickDigit: (UIButton *) sender;

// Arithmetic Operation keys

- (IBAction) clickPlus;
- (IBAction) clickMinus;
- (IBAction) clickMultiply;
- (IBAction) clickDivide;

// Misc. Keys

- (IBAction) clickOver;
- (IBAction) clickEquals;
- (IBAction) clickClear;

@end
```

```objective-c
#import "FCViewController.h"
#import "Calculator.h"

@implementation FCViewController
{
    char            op;
    int             currentNumber;
    BOOL            firstOperand, isNumerator;
    Calculator      *myCalculator;
    NSMutableString *displayString;
}

@synthesize display;

- (void) viewDidLoad {
    // Override point for customization after application launch

    firstOperand = YES;
    isNumerator = YES;
    displayString = [NSMutableString stringWithCapacity: 40];
    myCalculator = [[Calculator alloc] init];
}

- (void) processDigit: (int) digit
{
    currentNumber = currentNumber * 10 + digit;

    [displayString appendString:
        [NSString stringWithFormat: @"%i", digit]];
    display.text = displayString;
}

- (IBAction) clickDigit: (UIButton *) sender
{
    int digit = sender.tag;

    [self processDigit: digit];
}

- (void) processOp: (char) theOp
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
        opStr = @" / ";
        break;
    }

    [self storeFracPart];
    firstOperand = NO;
    isNumerator = YES;

    [displayString appendString: opStr];
    display.text = displayString;
}

-(void) storeFracPart
{
    if (firstOperand) {
        if (isNumerator) {
            myCalculator.operand1.numerator = currentNumber;
            myCalculator.operand1.denominator = 1; // e.g. 3 * 4/5 =
        } else {
            myCalculator.operand1.denominator = currentNumber;
        }
    } else if (isNumerator) {
        myCalculator.operand2.numerator = currentNumber;
        myCalculator.operand2.denominator = 1; // e.g. 3/2 * 4 =
    } else {
        myCalculator.operand2.denominator = currentNumber;
        firstOperand = YES;
    }

    currentNumber = 0;
}

-(IBAction) clickOver
{
    [self storeFracPart];
    isNumerator = NO;
    [displayString appendString: @"/"];
    display.text = displayString;
}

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
    }

    [displayString appendString: @" = "];
    [displayString appendString: [myCalculator.accumulator
    convertToString]];
    display.text = displayString;

    currentNumber = 0;
    isNumerator = YES;
    firstOperand = YES;
    [displayString setString: @""];
}

- (IBAction) clickClear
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

```objective-c
- (IBAction)clickDigit: (UIButton *) sender
{
    int digit = sender.tag;

    [self processDigit: digit];
}
```

```objective-c
- (void) processDigit: (int) digit
{
    currentNumber = currentNumber * 10 + digit;

    [displayString appendString:
        [NSString stringWithFormat: @"%i", digit]];
    display.text = displayString;
}
```

```objective-c
#import <UIKit/UIKit.h>

@interface Fraction : NSObject

@property int numerator, denominator;

- (void)                 print;
- (void)                 setTo: (int) n over: (int) d;
- (Fraction *)           add: (Fraction *) f;
- (Fraction *)           subtract: (Fraction *) f;
- (Fraction *)           multiply: (Fraction *) f;
- (Fraction *)           divide: (Fraction *) f;
- (void)                 reduce;
- (double)               convertToNum;
- (NSString *)           convertToString;

@end
```

```objective-c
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

- (Fraction *) add: (Fraction *) f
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

- (Fraction *) subtract: (Fraction *) f
{
    // To sub two fractions:
    // a/b - c/d = ((a*d) - (b*c)) / (b * d)

    Fraction *result = [[Fraction alloc] init];

    result.numerator = numerator * f.denominator -
                       denominator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];
    return result;
}

-(Fraction *) multiply: (Fraction *) f
{
    Fraction *result = [[Fraction alloc] init];

    result.numerator = numerator * f.numerator;
    result.denominator = denominator * f.denominator;
    [result reduce];

    return result;
}

-(Fraction *) divide: (Fraction *) f
{
    Fraction *result = [[Fraction alloc] init];

    result.numerator = numerator * f.denominator;
    result.denominator = denominator * f.numerator;

    [result reduce];
    return result;
}

- (void) reduce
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
```

```objective-c
#import <UIKit/UIKit.h>
#import "Fraction.h"

@interface Calculator : NSObject

@property (strong, nonatomic) Fraction *operand1;
@property (strong, nonatomic) Fraction *operand2;
@property (strong, nonatomic) Fraction *accumulator;

-(Fraction *) performOperation: (char) op;
-(void) clear;

@end
```

```objective-c
#import "Calculator.h"

@implementation Calculator

@synthesize operand1, operand2, accumulator;

- (id) init
{
    self = [super init];
    if (self) {
        operand1 = [[Fraction alloc] init];
        operand2 = [[Fraction alloc] init];
        accumulator = [[Fraction alloc] init];
    }

    return self;
}

- (void) clear
{
    accumulator.numerator = 0;
    accumulator.denominator = 0;
}

- (Fraction *) performOperation: (char) op
{
    Fraction *result;
    switch (op) {
```



```objectivec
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

@end

#import <Foundation/Foundation.h>

@interface AddressCard : NSObject <NSCopying, NSCoding>

@property (nonatomic, copy) NSString *name, *email;

- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail;
- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail;
-(NSComparisonResult) compareNames: (id) element;

- (void) print;

@end

#import <Foundation/Foundation.h>
#import "AddressCard.h"

@interface AddressBook: NSObject <NSCopying, NSCoding>

@property (nonatomic, copy) NSString *bookName;
@property (nonatomic, strong) NSMutableArray *book;

- (id) initWithName: (NSString *) name;
- (void) sort;
- (void) sort2;
- (void) addCard: (AddressCard *) theCard;
- (void) removeCard: (AddressCard *) theCard;
- (NSUInteger) entries;
- (void) list;
- (AddressCard *) lookup: (NSString *) theName;

@end

#import "AddressCard.h"

@implementation AddressCard

@synthesize name, email;

- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    self.name = theName;
    self.email = theEmail;
}

// Compare the two names from the specified address cards
- (NSComparisonResult) compareNames: (id) element
{
    return [name compare: [element name]];
}

- (void) print
{
    NSLog (@"========================================");
    NSLog (@"|");
    NSLog (@"| %-31s |", [name UTF8String]);
    NSLog (@"| %-31s |", [email UTF8String]);
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|     O             O     |");
    NSLog (@"========================================");
}

- (id) copyWithZone: (NSZone *) zone
{
    id newCard = [[[self class] allocWithZone: zone] init];
    [newCard assignName: name andEmail: email];
    return newCard;
}
- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = theName;
    email = theEmail;
}
- (void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}
- (id) initWithCoder: (NSCoder *) decoder
{
    name = [decoder decodeObjectForKey: @"AddressCardName"];
    email = [decoder decodeObjectForKey: @"AddressCardEmail"];
    return self;
}
@end

#import "AddressBook.h"

@implementation AddressBook

@synthesize book, bookName;

// set up the AddressBook's name and an empty book
-(instancetype) initWithName: (NSString *) name
{
    self = [super init];

    if (self) {
        bookName = [NSString stringWithString: name];
        book = [NSMutableArray array];
    }

    return self;
}

-(instancetype) init
{
    return [self initWithName: @"Unnamed Book"];
}

// Write our own book setter to create a mutable copy
-(void) setBook: (NSArray *) theBook
{
    book = [theBook mutableCopy];
}

- (void) sort
{
    [book sortUsingSelector: @selector(compareNames:)];
}

// Alternate sort using blocks

- (void) sort2
{
    [book sortUsingComparator:
        ^(id obj1, id obj2) {
            return [ [obj1 name] compare: [obj2 name] ];
        }];
}

- (void) addCard: (AddressCard *) theCard
{
    [book addObject: theCard];
}

- (void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}

- (NSUInteger) entries
{
    return [book count];
}

- (void) list
{
    NSLog (@"===== Contents of: %@ =====", bookName);

    for ( AddressCard *theCard in book )
        NSLog (@"%-20s %-32s", [theCard.name UTF8String],
               [theCard.email UTF8String]);

    NSLog (@"==========================================");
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

-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject:bookName forKey: @"AddressBookBookName"];
    [encoder encodeObject:book forKey: @"AddressBookBook"];
}

- (id) initWithCoder: (NSCoder *) decoder
{
    bookName = [decoder decodeObjectForKey: @"AddressBookBookName"];
    book = [decoder decodeObjectForKey: @"AddressBookBook"];

    return self;
}

// Method for NSCopying protocol
- (id) copyWithZone: (NSZone *) zone
{
    id newBook = [[[self class] allocWithZone: zone] init];

    [newBook setBookName: bookName];

    // The following will do a shallow copy of the address book

    [newBook setBook: book];

    return newBook;
}
@end
```

