# Windows 编程 第6版







获取、开发和项目编辑：Devon Musgrave
技术审稿人：Marc Young
封面：Twist Creative • 西雅图


## 作者简介..........................................................................................293

## 引言

本书——《编程 Windows》第 6 版——是一本指导您编写在 Microsoft Windows 8 下运行的应用程序的书籍。在撰写本书时（2012 年 5 月 1 日），Windows 8 尚未完成，本书亦是如此。您此刻正在阅读的是本书的预览电子书版本。此预览版基于于 2012 年 2 月 29 日发布的 Windows 8 消费者预览版。微软已宣布，Windows 8 的下一个预览版（称为发布预览版）将于 6 月提供。本书的第二个预览电子书版本将更新此处包含的七章并增加更多章节，可能于 7 月提供。如果您在 2012 年 8 月或之后阅读此内容，那么您很可能不是在阅读最新版本。

要使用本书，您需要下载并安装 Windows 8 消费者预览版，以及适用于 Windows 8 的 Microsoft Visual Studio 11 Express Beta。这两项下载均可从 Windows 8 开发者门户访问：

http://msdn.microsoft.com/windows/apps

要安装 Visual Studio，请在该页面上关注“下载工具和 SDK”链接。

### Windows 8 的版本

大体而言，Windows 8 旨在运行于与 Windows 7 相同类别的个人计算机上，即围绕 32 位或 64 位 Intel x86 微处理器系列构建的机器。当 Windows 8 于今年晚些时候发布时，它将提供一个名为 Windows 8 的常规版本，以及一个名为 Windows 8 Pro 的专业版，后者具有吸引技术爱好者和专业人士的附加功能。

Windows 8 和 Windows 8 Pro 都将运行两种类型的程序：

- 桌面应用程序
- 目前称为“Metro 风格”应用程序

桌面应用程序是传统的 Windows 程序，目前在 Windows 7 下运行，并通过 Windows 应用程序编程接口（通常称为 Win32 API）与操作系统交互。Windows 8 包含一个用于运行这些应用程序的熟悉的 Windows 桌面屏幕。

被称为“Metro 风格”的应用程序是 Windows 8 的新产物。这些应用程序采用了在微软开发的“Metro”设计范式，之所以得名，是因为它受到大都市地区常见的公共标志的启发。Metro 设计的特点是使用朴素的字体、简洁开放的样式以及基于磁贴的界面。

从内部和外部来看，Metro 风格应用程序与传统 Windows 有着根本性的决裂。这些程序通常以全屏模式运行——尽管两个程序可以在“snap”模式下共享屏幕——并且其中许多程序可能会针对触摸和平板电脑使用进行优化。Metro 风格应用程序只能从由微软运营的应用商店购买和安装。

除了运行在 x86 处理器上的 Windows 8 版本之外，还将有一个运行在 ARM 处理器上的 Windows 8 版本，很可能用于低成本的智能手机和平板电脑。此版本的 Windows 8 将被称为 Windows RT，并且将预装在这些机器上。除一些预装的桌面应用程序外，Windows RT 将仅运行 Metro 风格应用程序。

许多开发人员最初是通过 Windows Phone 7 接触 Metro 设计原则的，因此看看微软关于大型和小型计算机的思路是如何演变的很有趣。在过去的岁月里，微软曾试图将传统 Windows 桌面的设计调整为适应手持式计算机和手机等较小的设备。现在，手机的用户界面设计正在向平板电脑和桌面电脑迁移。

这个新环境的一个重要特征是强调多点触控，这极大地改变了人与计算机之间的关系。事实上，“多点触控”这一术语现在已经过时，因为几乎所有新的触摸设备都响应多个手指。简单的“触摸”一词现在就足够了。Metro 风格应用程序的新编程接口的一部分以统一的方式处理触摸、鼠标和触控笔，因此应用程序自动可与所有三种输入设备一起使用。

## 本书的重点

本书专门专注于编写 Metro 风格应用程序。已经有大量其他书籍用于编写桌面应用程序，包括《编程 Windows》第 5 版。

对于编写 Metro 风格应用程序，引入了一种新的面向对象 API，称为 Windows 运行时或 WinRT（不要与运行在 ARM 处理器上的 Windows 8 版本混淆，后者称为 Windows RT）。在内部，Windows 运行时基于 COM（组件对象模型），并通过位于 /Windows/System32/WinMetadata 目录中、扩展名为 .winmd 的元数据文件公开接口。

从应用程序程序员的角度来看，Windows 运行时类似于 Silverlight，尽管在内部它不是托管 API。对于 Silverlight 程序员来说，最直接的差异可能涉及命名空间名称：以 System.Windows 开头的 Silverlight 命名空间已被以 Windows.UI.Xaml 开头的命名空间取代。

大多数 Metro 风格应用程序将由代码和标记构建，无论是行业标准的超文本标记语言 (HTML) 还是 Microsoft 的可扩展应用程序标记语言 (XAML)。将应用程序在代码和标记之间拆分的一个优势是可能拆分



应用程序在程序员和设计师之间的开发。

目前编写 Metro 风格应用程序有三种主要选项，每种选项都涉及一种编程语言和一种标记语言：

- C++ 与 XAML
- C# 或 Visual Basic 与 XAML
- JavaScript 与 HTML5

在每种情况下，Windows Runtime 都会辅以另一种适用于该语言的编程接口。虽然你不能在单个应用程序中混合使用语言，但可以创建带有自己的 .winmd 文件的语言无关库。

C++ 程序员使用一种称为 C++ with Component Extensions（或 C++/CX）的 C++ 方言，该方言允许语言更好地利用 WinRT。C++ 程序员还可以访问 Win32 和 COM API 的子集，以及 DirectX。

使用托管语言 C# 或 Visual Basic .NET 的程序员会发现 WinRT 非常熟悉。用这些语言编写的 Metro 风格应用程序无法访问 Win32、COM 或 DirectX API，但可使用精简版 .NET 来执行低级任务。

对于 JavaScript，Windows Runtime 由 Windows Library for JavaScript（或 WinJS）辅助，它为用 JavaScript 编写的 Metro 风格应用提供了许多系统级功能。

经过深思熟虑（以及一些痛苦），我决定这本书将专门使用 C# 和 XAML 选项。至少十年来，我一直坚信托管语言在开发和调试方面的优势，而对我来说，C# 是与 Windows Runtime 最契合的语言。我希望 C++ 程序员能发现 C# 代码足够容易阅读，从本书中获得一些益处。

我也相信，一本专注于一种语言选项的书比试图在多种语言之间实现均等覆盖的书更有价值。无疑会有大量其他 Windows 8 书籍展示如何使用其他选项编写 Metro 风格应用程序。

## 方法

在编写本书时，我对你（读者）做出了几个假设。我假设你精通 C#。如果不是，你可能需要辅以 C# 教程。如果你是从 C 或 C++ 背景转到 C#，我的免费在线书籍《.NET Book Zero: What the C or C++ Programmer Needs to Know About C# and the .NET Framework》可能足够。本书可在 www.charlespetzold.com/dotnet 获取 PDF 或 XPS 格式。（我希望今年晚些时候更新本书，使其更具体地针对 Windows 8。）我还假设你了解 XML（可扩展标记语言）的基本语法，因为 XAML 基于 XML。

这是一本 API 书籍，而非工具书。本书中我使用的唯一编程工具是 Microsoft Visual Studio 11 Express Beta for Windows 8（我通常简称为 Visual Studio）以及 XAML Cruncher，这是我编写的程序，并在第 7 章中介绍。

标记语言通常比编程代码更易于工具化。确实，有些程序员甚至认为 XAML 之类的标记应该完全由机器生成。Visual Studio 内置了交互式 XAML 设计器，涉及将控件拖放到页面上，许多程序员已经了解并喜爱 Microsoft Expression Blend，用于为其应用程序生成复杂的 XAML。

虽然这些工具对经验丰富的程序员很有帮助，但我认为初次接触该环境的程序员更适合通过手写 XAML 来学习。我将在本书中采用这种方法处理 XAML。第 7 章中介绍的 XAML Cruncher 工具非常符合这一理念：它允许你输入 XAML 并交互式查看生成的对象，但它不会尝试为你编写 XAML。

另一方面，有些程序员在使用 XAML 时变得非常熟练，以至于忘记了如何在代码中创建和初始化某些对象！我认为两种技能都很重要，因此我经常展示如何在代码和标记中完成类似任务。

### 源代码

学习新 API 类似于学习打篮球或演奏双簧管：仅仅看着别人做无法获得全部益处。你自己的手指必须参与进来。这些页面中的源代码可从你购买本书的同一网页下载，方法是点击该页面上的“Companion Content”链接，但你最好亲自输入代码来学习。

在开始编写本书时，我曾思考过关于 Windows Runtime 教程可以如何构建的不同方法。一种方法是从相当低级别的图形和用户输入开始，演示如何构建控件，然后描述已经为你构建好的控件。

我选择的方法则是最初专注于我认为大多数主流程序员最重要的技能：在应用程序中组装预定义控件，并将其与代码和数据关联。这正是我打算作为本书第一部分“基础”重点内容的部分。最终将构成第一部分的 10 章左右中的前 7 章已包含在此首个预览版本中。我在第一部分的目标之一是让 Visual Studio 在其支持的各种项目模板中生成的所有代码和标记都变得易于理解，因此第一部分的其余章节显然需要涵盖模板、集合控件（及数据）和导航。

在本书的当前计划中，书会随着篇幅变长而变得更有趣：第二部分“基础设施”将涵盖更多低级任务，例如触摸、文件、网络、安全、全球化以及与 Windows 8 魅力栏集成。第三部分“专题”将处理更晦涩的主题，例如使用传感器（GPS 和方向）、矢量图形、位图图形、媒体、文本、打印以及从触控笔和手写识别器获取输入。

## 我的设置

编写本书时，我使用了一款特殊版本的三星 700T 平板电脑，该版本于 2011 年 9 月分发给 Microsoft Build Conference 的与会者。这款机器配备 Intel Core i5 处理器，主频 1.6 GHz，4 GB 内存和 64 GB 硬盘。屏幕（本书中所有截图均由此拍摄）拥有 8 个触摸点，分辨率为 1366 × 768 像素，这是 snap 支持支持的最低分辨率。

虽然这些机器在 Build 上分发时预装了 Windows 8 Developer Preview，但我于 2012 年 3 月将其替换为完整安装的 Consumer Preview（build 8250）。

除测试方向或传感器外，我通常将平板电脑用于扩展坞，并连接外部 1920×1080 HDMI 显示器、外部 Microsoft Natural Ergonomic Keyboard 4000 和 Microsoft Comfort Mouse 300。

在大屏幕上运行 Visual Studio 并在平板电脑上运行生成的应用程序，结果证明这是一个很好的开发环境，尤其是与我编写《Programming Windows》第一版时使用的设置相比。

但那是 25 年前的事了。

## 《Windows 编程》的传承

当我看到我第一本图书合同的样子时，我仍然感到激动：

![](img/9d61d99743d35bdf4f16b955a5508be2_9_0.png)

也许这份合同中最有趣的部分出现在第一页的更下方：

### 二、手稿

作者同意准备并提交作品最终手稿的一份清晰副本和一份可读的 ASCII 磁盘，字数约为 100,000 字，且不迟于 1987 年 4 月 30 日。

截止日期（一整页手稿文本约包含 250 个单词）。作者的最终手稿应为双倍行距的打字稿或其等效形式，在组织、格式、内容和风格方面令出版商满意，并附有适当的插图材料、目录、表格、参考书目和教学辅助手段以供复制。

对“打字稿”的引用意味着页面至少必须类似于打字机打印出来的东西。如描述所示，使用等宽字体的双倍行距手稿页约有 250 个单词。书页的字数大约在 400 个左右，因此 Microsoft Press 显然并不期望一本非常长的书。

编写本书时，我使用了一台 IBM PC/AT，配备 8 MHz 运行的 80286 微处理器、512 KB 内存和两个 30 MB 硬盘。显示器是 IBM Enhanced Graphics Adapter，最大分辨率为 640 × 350，支持 16 种同时颜色。我使用 Windows 1（在一年多前的 1985 年 11 月推出）编写了早期的一些章节，但 Windows 2 的测试版很快也可用了。

在那些年里，编辑和编译 Windows 程序是在 Windows 之外的 MS-DOS 中进行的。编辑源代码时，我使用 WordStar 3.3，即我用来编写章节的同一款字处理器。从 MS-DOS 命令行，你会运行 Microsoft C 编译器，然后启动 Windows 并运行你的程序进行测试。每次编辑-编译-运行周期都需要退出 Windows 并返回 MS-DOS。

随着我深入编写本书，我生活中的大部分其他事情都淡�出了。我熬夜越来越晚。当时我没有电视，但当地公共电台 WNYC-FM 几乎不间断地播放古典音乐和其他节目。有一段时间，我设法将自己的作息调整到这样的程度：在 Morning Edition 之后上床睡觉，但能及时醒来收听 All Things Considered。

正如合同所规定的，我将章节以磁盘和纸质形式寄送给 Microsoft Press。（我们当然都有电子邮件，但当时电子邮件不支持附件。）经过编辑的章节通过邮寄退回给我，上面布满了校对标记和大量便利贴。我记得有一页，有人画了一个温度计，表示我提交的页数在增加，下面写着“温度在上升！”的标题。

一路上，本书的焦点发生了变化。为“程序员和其他高级用户”编写书籍被证明是一个有缺陷的概念。我不知道是谁想出了《Windows 编程》这个标题的。





The contract had a completion date of April, but I didn't finish until August and the book wasn't published until early 1988. The final page total was about 850. If these were normal book pages (that is, without program listings or diagrams) the word count would be about 400,000 rather than the 100,000 indicated in the contract.

合同规定的完成日期是四月，但我直到八月才完成，书籍直到1988年初才出版。最终页码总数约为850页。如果这些是普通书籍页面（即，没有程序清单或图表），字数大约会是400,000，而不是合同中注明的100,000。

The cover of the first edition of Programming Windows described it as “The Microsoft Guide to Programming for the MS-DOS Presentation Manager: Windows 2.0 and Windows/386.” The reference to Presentation Manager reminds us of the days when Windows and the OS/2 Presentation Manager were supposed to peacefully coexist as similar environments for two different operating systems.

《Windows 编程》第一版的封面将其描述为“面向 MS-DOS Presentation Manager 的 Microsoft 编程指南：Windows 2.0 和 Windows/386”。提及 Presentation Manager 让我们想起，当时 Windows 和 OS/2 Presentation Manager 本应作为两种不同操作系统的类似环境和平共处。

The first edition of Programming Windows went pretty much unnoticed by the programming community. When MS-DOS programmers gradually realized they needed to learn about the brave new environment of Windows, it was mostly the 2nd edition (published in 1990 and focusing on Windows 3) and the 3rd edition (1992, Windows 3.1) that helped out.

《Windows 编程》第一版几乎未引起编程社区的注意。当 MS-DOS 程序员逐渐意识到需要了解 Windows 这个勇敢的新环境时，主要是第 2 版（1990 年出版，侧重 Windows 3）和第 3 版（1992 年，Windows 3.1）提供了帮助。

When the Windows API graduated from 16-bit to 32-bit, Programming Windows responded with the 4th edition (1996, Windows 95) and 5th edition (1998, Windows 98). Although the 5th edition is still in print, the email I receive from current readers indicates that the book is most popular in India and China.

当 Windows API 从 16 位升级到 32 位时，《Windows 编程》随之推出了第 4 版（1996 年，Windows 95）和第 5 版（1998 年，Windows 98）。尽管第 5 版仍在印刷，但我收到当前读者的电子邮件表明，该书在印度和中国最受欢迎。

From the 1st edition to the 5th, I used the C programming language. Sometime between the 3rd and 4th editions, my good friend Jeff Proise said that he wanted to write Programming Windows with MFC, and that was fine by me. I didn't much care for the Microsoft Foundation Classes, which seemed to me a fairly light wrapper on the Windows API, and I wasn't that thrilled with C++ either.

从第 1 版到第 5 版，我都使用 C 编程语言。在第 3 版和第 4 版之间的某个时候，我的好友 Jeff Proise 说他想用 MFC 编写《Windows 编程》，我对此毫无异议。我并不太喜欢 Microsoft 基础类库，在我看来它只是 Windows API 上一个相当轻量的封装层，而且我对 C++ 也不太感兴趣。

As the years went by, Programming Windows acquired the reputation of being the book for programmers who needed to get close to the metal without any extraneous obstacles between their program code and the operating system.

多年来，《Windows 编程》获得了这样的声誉：它是那些需要贴近底层、且程序代码与操作系统之间没有任何多余障碍的程序员的书。

But to me, the early editions of Programming Windows were nothing of the sort. In those days, getting close to the metal involved coding in assembly language, writing character output directly into video display memory, and resorting to MS-DOS only for file I/O. In contrast, programming for Windows involved a high-level language, completely unaccelerated graphics, and accessing hardware only through a heavy layer of APIs and device drivers.

但在我看来，《Windows 编程》早期的版本并非如此。在那个年代，贴近底层涉及使用汇编语言编码、将字符输出直接写入视频显存，并且仅在文件 I/O 时才求助于 MS-DOS。相比之下，为 Windows 编程涉及高级语言、完全未加速的图形，以及仅通过厚重的 API 和设备驱动程序层来访问硬件。

This switch from MS-DOS to Windows represented a deliberate forfeit of speed and efficiency in return for other advantages. But what advantages? Many veteran programmers just couldn't see the point. Graphics? Pictures? Color? Fancy fonts? A mouse? That's not what computers are all about! The skeptics called it the WIMP (window-icon-menu-pointer) interface, which was not exactly a subtle implication about the people who chose to use such an environment or code for it.

从 MS-DOS 到 Windows 的这一转变，代表了有意放弃速度和效率，以换取其他优势。但是什么优势呢？许多资深程序员就是看不出其中的意义。图形？图片？颜色？花哨的字体？鼠标？那可不是计算机的全部用途！怀疑论者称其为 WIMP（窗口-图标-菜单-指针）界面，这对选择使用此类环境或为其编码的人来说，绝非什么含蓄的暗示。

Wait long enough, and a high-level language becomes a low-level language and multiple layers of interface seemingly shrink down (at least in logo) to a native API. Some C and C++ programmers of today reject a managed language like C# on grounds of efficiency, and Windows has even sparked some energetic controversy once again. Windows 8 is easily the most revolutionary updating to Windows since its very first release in 1985, but many old-time Windows users are wondering about the wisdom of bringing a touch-based interface tailored for smartphones and tablets to the mainstream desktop.

只要等得足够久，高级语言就会变成低级语言，多层接口看似会缩减（至少在标识上）为原生 API。当今一些 C 和 C++ 程序员以效率为由拒绝使用 C# 之类的托管语言，而 Windows 甚至再次引发了一些激烈的争议。Windows 8 无疑是自 1985 年首次发布以来对 Windows 最具革命性的更新，但许多老派 Windows 用户正在怀疑，将为智能手机和平板电脑量身定制的基于触摸的界面引入主流桌面是否明智。

I suppose that *Programming Windows* could only be persuaded to emerge from semi-retirement with an exciting and controversial new user interface on Windows and an API and programming language suited to its modern aspirations.

我想，只有当 Windows 上出现一个令人兴奋且颇具争议的新用户界面，以及适合其现代愿景的 API 和编程语言时，《Windows 编程》才会被说服从半退休状态中重新出现。

## Behind the Scenes

## 幕后

This book exists only because Ben Ryan and Devon Musgrave at Microsoft Press developed an interesting way to release early content to the developer community and get advances sales of the final book simultaneously. We are all quite eager to see the results of this experiment.

本书之所以存在，仅仅是因为 Microsoft Press 的 Ben Ryan 和 Devon Musgrave 开发了一种有趣的方式，可以同时向开发者社区发布早期内容并获得最终图书的预售。我们都非常渴望看到这项实验的结果。

Part of the job duties of Devon and my technical reviewer Marc Young is to protect me from embarrassment by identifying blunders in my prose and code, and I thank them both for finding quite a few. Thanks also to Andrew Whitechapel for giving me feedback on the C++ sample code.

Devon 和我的技术审稿人 Marc Young 的部分工作职责是通过识别我散文和代码中的错误来保护我免受尴尬，我感谢他们俩发现了不少错误。还要感谢 Andrew Whitechapel 对 C++ 示例代码提供反馈。

The errors that remain in these chapters are my own fault, of course. I'll try to identify the worst ones on my website at [www.charlespetzold.com/pw6](http://www.charlespetzold.com/pw6). And also give me feedback about pacing and the order that I cover material in these early chapters with an email to [cp@charlespetzold.com](mailto:cp@charlespetzold.com).

当然，这些章节中残留的错误都是我自己的责任。我会尝试在我的网站上找出最严重的错误：[www.charlespetzold.com/pw6](http://www.charlespetzold.com/pw6)。同时，也欢迎通过电子邮件 [cp@charlespetzold.com](mailto:cp@charlespetzold.com) 向我反馈这些早期章节的节奏和内容覆盖顺序。

Finally, I want to thank my wife Deirdre Sinnott for love and support and the necessary adjustments to our lives that writing a book inevitably entails.

最后，我想感谢我的妻子 Deirdre Sinnott 的爱与支持，以及撰写一本书不可避免地需要对我们生活所做的必要调整。

Charles Petzold
New York City
May 1, 2012

Charles Petzold
纽约市
2012 年 5 月 1 日

## Errata & Book Support

## 勘误与图书支持

We've made every effort to ensure the accuracy of this book and its companion content. Any errors that have been reported since this book was published are listed on our Microsoft Press site at oreilly.com. Search for the book at [http://microsoftpress.oreilly.com](http://microsoftpress.oreilly.com), and then click the “View/Submit Errata” link. If you find an error that is not already listed, you can report it to us through the same page.

我们已尽全力确保本书及其配套内容的准确性。自本书出版以来报告的任何错误均列在我们的 Microsoft Press 网站 oreilly.com 上。在 [http://microsoftpress.oreilly.com](http://microsoftpress.oreilly.com) 上搜索本书，然后单击“查看/提交勘误”链接。如果您发现未列出的错误，可以通过同一页面向我们报告。

If you need additional support, email Microsoft Press Book Support at [mspinput@microsoft.com](mailto:mspinput@microsoft.com).

如果您需要额外支持，请发送电子邮件至 Microsoft Press 图书支持：[mspinput@microsoft.com](mailto:mspinput@microsoft.com)。

Please note that product support for Microsoft software is not offered through the addresses above.

请注意，上述地址不提供 Microsoft 软件的产品支持。

## We Want to Hear from You

## 我们希望听取您的意见

At Microsoft Press, your satisfaction is our top priority, and your feedback our most valuable asset. Please tell us what you think of this book at http://www.microsoft.com/learning/booksurvey

在 Microsoft Press，您的满意度是我们的首要任务，您的反馈是我们最宝贵的资产。请在 http://www.microsoft.com/learning/booksurvey 告诉我们您对本书的看法。

The survey is short, and we read every one of your comments and ideas. Thanks in advance for your input!

调查问卷很简短，我们会阅读您的每一条评论和建议。提前感谢您的反馈！

## Stay in Touch

## 保持联系

Let's keep the conversation going! We're on Twitter: http://twitter.com/MicrosoftPress

让我们继续交流！我们在 Twitter 上：http://twitter.com/MicrosoftPress

# Chapter 1

# 第 1 章

## Markup and Code

## 标记与代码

Ever since the publication of Brian Kernighan and Dennis Ritchie's classic book _The C Programming Language_ (Prentice Hall, 1978), it has been customary for programming tutorials to begin with a simple program that displays a short text string such as “hello, world.” Let’s create a few similar programs for Windows 8, and let’s do it in what’s referred to as “Metro style.”

自 Brian Kernighan 和 Dennis Ritchie 的经典著作 _《C 程序设计语言》_ (Prentice Hall, 1978) 出版以来，编程教程惯例是从一个显示类似“hello, world”的简短文本字符串的简单程序开始。让我们为 Windows 8 创建一些类似的程序，并采用所谓的“Metro 风格”。

I’ll assume you have the Windows 8 Consumer Preview installed with the development tools and software development kit, specifically Microsoft Visual Studio 11 Express Beta for Windows 8, which hereafter I’ll simply refer to as Visual Studio.

我假设您已安装带有开发工具和软件开发工具包的 Windows 8 Consumer Preview，具体是 Microsoft Visual Studio 11 Express Beta for Windows 8，以下我将简单地称其为 Visual Studio。

Launch Visual Studio from the Windows 8 start screen, and let’s get coding.

从 Windows 8 开始屏幕启动 Visual Studio，让我们开始编码吧。

## The First Project

## 第一个项目

On the opening screen in Visual Studio, the Get Started tab should already be selected. Over at the right you’ll see a New Project option. Click that item, or select New Project from the File menu.

在 Visual Studio 的开始屏幕上，“开始”选项卡应已被选中。右侧您会看到“新建项目”选项。单击该项，或从“文件”菜单中选择“新建项目”。

When the New Project dialog box comes up, select Templates in the left panel, then Visual C#, and Windows Metro Style. From the list of available templates in the central area, select Blank Application. Towards the bottom of the dialog box, type a project name in the Name field: **Hello**, for example. Let the Solution Name be the same. Use the Browse button to select a directory location for this project, and click OK. (I’ll generally use mouse terminology such as “click” when referring to Visual Studio, but I’ll switch to touch terminology such as “tap” for the applications you’ll be creating. A version of Visual Studio that is optimized for touch is probably at least a few years away.)

当“新建项目”对话框出现时，在左侧面板中选择“模板”，然后选择 Visual C#，再选择 Windows Metro 样式。从中央区域的可用模板列表中，选择“空白应用程序”。在对话框底部附近，在“名称”字段中键入项目名称：例如 **Hello**。让解决方案名称保持相同。使用“浏览”按钮为此项目选择目录位置，然后单击“确定”。（提及 Visual Studio 时，我通常会使用“单击”之类的鼠标术语，但对于您将要创建的应用程序，我会切换到“轻触”之类的触摸术语。针对触摸优化的 Visual Studio 版本可能还要几年才会推出。）

Visual Studio creates a solution named Hello and a project within that solution named Hello, as well as a bunch of files in the Hello project. These files are listed in the Solution Explorer on the far right of the Visual Studio screen. Every Visual Studio solution has at least one project, but a solution might contain additional application projects and library projects.

Visual Studio 创建了一个名为 Hello 的解决方案，以及该解决方案中名为 Hello 的项目，还有 Hello 项目中的一堆文件。这些文件列在 Visual Studio 屏幕最右侧的“解决方案资源管理器”中。每个 Visual Studio 解决方案至少包含一个项目，但解决方案可能包含其他应用程序项目和库项目。

The list of files for this project includes one called BlankPage.xaml, and if you click the little arrowhead next to that file, you’ll see a file named BlankPage.xaml.cs indented underneath BlankPage.xaml:

此项目的文件列表中包含一个名为 BlankPage.xaml 的文件，如果您单击该文件旁边的小箭头，将看到缩进在 BlankPage.xaml 下方的一个名为 BlankPage.xaml.cs 的文件：



![](img/9d61d99743d35bdf4f16b955a5508be2_15_0.png)

你可以通过双击文件名，或右键单击文件名并选择“打开”来查看这两个文件中的任意一个。

BlankPage.xaml 和 BlankPage.xaml.cs 文件在“解决方案资源管理器”中相互关联，因为它们共同参与定义名为 BlankPage 的类。对于像 Hello 这样的简单程序，这个 BlankPage 类定义了应用程序的所有视觉元素和用户界面。正如类名所暗示的，这些视觉元素最初是“空白”的，但不会保持很久。

尽管文件名听起来有点奇怪，BlankPage.xaml.cs 确实带有 .cs 扩展名，它代表“C Sharp”。去掉所有注释后，空白的 BlankPage.xaml.cs 文件包含如下所示的 C# 代码：

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using Windows.Foundation;
using Windows.Foundation.Collections;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Data;
using Windows.UI.Xaml.Input;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Navigation;

namespace Hello
{
    public sealed partial class BlankPage : Page
    {
        public BlankPage()
        {
            this.InitializeComponent();
        }

        protected override void OnNavigatedTo(NavigationEventArgs e)
        {
        }
    }
}
```

该文件主要由 using 指令组成，用于引用你预计需要的所有命名空间。你会发现，大多数 BlankPage.xaml.cs 文件并不需要所有这些命名空间名称，而许多其他文件则需要一些额外的命名空间。

根据名称中的第一个单词，这些命名空间分为两大类：

- System.* 用于 Metro 风格应用程序的 .NET
- Windows.* Windows 运行时（或 WinRT）

正如 using 指令列表所示，以 Windows.UI.Xaml 开头的命名空间在 Windows 运行时中起着重要作用。

在 using 指令之后，这个 BlankPage.xaml.cs 文件定义了一个名为 Hello 的命名空间（与项目名称相同）和一个名为 BlankPage 的类，该类派生自 Page 类，而 Page 类是 Windows 运行时的一部分。

Windows 8 API 的文档按命名空间组织，因此如果你想查找 Page 类的文档，了解其定义所在的命名空间很有用。让鼠标指针悬停在 BlankPage.xaml.cs 源代码中的 Page 名称上，你会发现 Page 位于 Windows.UI.Xaml.Controls 命名空间中。

BlankPage 类的构造函数会调用 InitializeComponent 方法（我稍后会讨论），该类还包含一个名为 OnNavigatedTo 的方法的重写。Metro 风格应用程序通常具有一个类似网站的页面导航结构，因此它们通常由多个派生自 Page 的类组成。出于导航目的，Page 定义了名为 OnNavigatingFrom、OnNavigatedFrom 和 OnNavigatedTo 的虚拟方法。OnNavigatedTo 的重写是在页面变为活动状态时执行初始化的便利位置。但那是以后的事了；本书早期章节中的大多数程序只有一个页面。我倾向于更多地引用应用程序的“页面”而非“窗口”。应用程序下方仍然存在一个窗口，但它的作用远不如页面大。

请注意 BlankPage 类定义中的 partial 关键字。这个关键字通常意味着类定义在另一个 C# 源代码文件中继续。实际上（正如你将看到的），情况正是如此。但在概念上，BlankPage 类缺失的部分不是另一个 C# 代码文件，而是 BlankPage.xaml 文件：

```
<Page
x:Class="Hello.BlankPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:local="using:Hello"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
mc:Ignorable="d">
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
</Grid>
</Page>
```

该文件包含符合名为 eXtensible Application Markup Language（可扩展应用程序标记语言，或 XAML，发音为“zammel”）的标准的标记。正如名称所暗示的，XAML 基于 eXtensible Markup Language（可扩展标记语言，或 XML）。

通常，你会使用 XAML 文件来定义页面的所有可视元素，而 C# 文件处理标记中无法完成的工作，例如数值计算和响应用户输入。C# 文件通常被称为相应 XAML 文件的“代码隐藏”文件。

这个 XAML 文件的根元素是 Page，你已经知道它是 Windows 运行时中的一个类。但请注意 x:Class 特性：

```
<x:Class="Hello.BlankPage">
```

x:Class 特性只能出现在 XAML 文件的根元素上。这个特定的 x:Class 特性可翻译为“在 Hello 命名空间中定义了一个名为 BlankPage、派生自 Page 的类。”它与 C# 文件中的类定义含义相同！

x:Class 特性后面跟着一堆 XML 命名空间声明。和往常一样，这些 URI 并不实际引用有趣的网页，而是作为特定公司或组织维护的唯一标识符。前两个最重要：

```
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
```

2006 年这一日期追溯到微软推出 Windows Presentation Foundation 以及 XAML 首次亮相的时期。WPF 是 .NET Framework 3.0 的一部分，在发布之前被称为 WinFX，因此 URI 中包含了“winfx”。在某种程度上，XAML 文件在 WPF、Silverlight、Windows Phone 和 Windows 运行时之间是兼容的，但前提是它们使用所有环境中共有的类、属性和功能。

第一个不带前缀的命名空间声明引用了在 Windows 运行时中定义的公共类、结构和枚举，其中包括可以出现在 XAML 文件中的所有控件和其他所有内容，包括本文件中的 Page 和 Grid 类。此 URI 中的单词“presentation”指的是可视用户界面，这使其区别于其他可以使用 XAML 的应用程序类型。例如，如果你正在为 Windows Workflow Foundation (WF) 使用 XAML，则会使用以单词“workflow”结尾的默认命名空间 URI。

第二个命名空间声明将“x”前缀与 XAML 本身固有的元素和特性相关联。其中只有九个适用于 Windows 运行时应用程序，而显然，x:Class 特性是其中最重要的一个。

第三个命名空间声明很有趣：

```
xmlns:local="using:Hello"
```

这将 XML 前缀 local 与此特定应用程序的 Hello 命名空间关联起来。你可能会在应用程序中创建自定义类，并使用 *local* 前缀在 XAML 中引用它们。如果你需要引用代码库中的类，则会定义其他引用这些库的程序集名称和命名空间名称的 XML 命名空间声明。你将在后面的章节中了解如何执行此操作。

其余的命名空间声明用于 Microsoft Expression Blend。Expression Blend 可能会插入其自身的特殊标记，这些标记应被 Visual Studio 编译器忽略，这就是 *Ignorable* 特性存在的原因，而该特性又需要另一个命名空间声明。对于本书中的任何程序，*Page* 根元素的最后三行都可以删除。

*Page* 元素是一个名为 *Grid* 的子元素，*Grid* 是 Windows.UI.Xaml.Controls 命名空间中定义的另一个类。Grid 将变得非常熟悉：它有时被称为“容器”，因为它可以包含其他可视对象，但更正式地被归类为“面板”，因为它派生自 *Panel* 类。派生自 *Panel* 的类在 Metro 风格应用程序的布局中起着非常重要的作用。在 Visual Studio 为你创建的 BlankPage.xaml 文件中，Grid 根据预定义标识符被分配了一个背景颜色（实际上是一个 *Brush* 对象），使用的语法我将在第 2 章“XAML 语法”中讨论。

通常，你会将 *Grid* 划分为行和列以定义单个单元格（如我将在第 5 章“控件交互”中演示），这有点像 HTML 表格的一个大幅改进版本。没有行和列的 *Grid* 有时被称为“单元格 Grid”，并且仍然非常有用。

要在 Windows 运行时中显示最多一段文本，你通常会使用 *TextBlock*（Windows.UI.Xaml.Controls 命名空间中定义的另一个类），因此让我们在单元格 *Grid* 中放置一个 *TextBlock* 并分配一堆特性。这些特性实际上是由 *TextBlock* 类定义的属性：

```
Project Hello | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Text="Hello, Windows 8!"
               FontFamily="Times New Roman"
               FontSize="96"
               FontStyle="Italic"
               Foreground="Yellow"
               HorizontalAlignment="Center"
               VerticalAlignment="Center" />
</Grid>
```

> **注意** 在本书中，每当代码或标记块前面带有这样的标题时，你就会在本书的可下载配套内容中找到该代码。通常，我只会显示整个文件的摘录，但会提供足够的上下文，让你确切知道它所在的位置。

这些特性的顺序无关紧要，当然缩进也无关紧要，如果你赶时间，除了 *Text* 特性之外的所有特性都可以跳过。在输入时，你会注意到 Visual Studio 的 IntelliSense 功能会为你推荐特性名称和可能的值。通常你只需选择想要的那个即可。在输入完 *TextBlock* 后，Visual Studio 的设计视图会为你提供一个



页面外观预览。

你也可以跳过所有输入，直接从 Visual Studio 工具箱拖放一个 TextBlock，然后在属性表中设置属性，但我在这本书中不会那样做。我将相反地描述这些程序的创建过程，仿佛你和我真的像程序员一样输入代码和标记。

按 F5 编译并运行此程序，或从“调试”菜单中选择“开始调试”。即使对于像这样的简单程序，最好也在 Visual Studio 调试器下运行程序。如果一切顺利，你将看到：

![](img/9d61d99743d35bdf4f16b955a5508be2_19_0.png)

TextBlock 上的 HorizontalAlignment 和 VerticalAlignment 属性已导致文本居中，显然无需你作为程序员显式确定视频显示的大小和呈现文本的大小。你也可以将 HorizontalAlignment 设置为 Left 或 Right，并将 VerticalAlignment 设置为 Top 或 Bottom，以将 TextBlock 定位在 Grid 的九个位置之一。如你在第 4 章“使用面板进行呈现”中将看到的，Windows 运行时提供对可视对象的精确像素定位，但通常你会希望依赖内置的布局功能。

TextBlock 具有 Width 和 Height 属性，但通常你不需要费心去设置它们。事实上，如果你在这个特定的 TextBlock 上设置 Width 和 Height 属性，可能会导致部分文本被裁剪，或干扰页面上文本的居中。TextBlock 比你更清楚它应该有多大。

你可能正在运行一个响应方向变化的设备上的此程序，例如平板电脑。如果是这样，你会注意到页面内容会动态适应方向和宽高比的变化，表面上无需程序任何交互。Grid、TextBlock 和 Windows 8 布局系统正在完成大部分工作。

要终止 Hello 程序，请在 Visual Studio 中按 Shift+F5，或从“调试”菜单中选择“停止调试”。你会注意到该程序不仅仅是被执行，而是已实际部署到 Windows 8，现在可以从开始屏幕执行。图标不太好看，但程序的图标都存储在项目的 Assets 目录中，如果你愿意，可以对它们进行美化。你可以直接从 Windows 8 开始屏幕在 Visual Studio 调试器之外再次运行该程序。

## 图形问候

传统的“hello”程序以文本形式显示问候语，但这并非唯一方法。HelloImage 项目使用一小段 XAML 从我的网站访问位图：

```
Project: HelloImage | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Source="http://www.charlespetzold.com/pwc/PetzoldJersey.jpg" />
</Grid>
```

Image 元素定义在 Windows.UI.Xaml.Controls 命名空间中，它是在 Windows 运行时程序中显示位图的标准方式。默认情况下，位图会拉伸以适应可用空间，同时保持原始宽高比：

![](img/9d61d99743d35bdf4f16b955a5508be2_20_0.png)

如果你缩小页面——例如通过更改方向或调用 snapped 视图——图像将改变大小以适应页面的新大小。

你可以通过使用 Image 定义的 Stretch 属性来替换此位图的默认显示。默认值是枚举成员 Stretch.Uniform。尝试将其设置为 Fill：

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Source="http://www.charlespetzold.com/pwc/PetzoldJersey.jpg" Stretch="Fill" />
</Grid>
```

现在忽略宽高比，位图填充容器：

![](img/9d61d99743d35bdf4f16b955a5508be2_21_0.png)

将 Stretch 属性设置为 None 以按像素尺寸（320 x 400）显示图像：

![](img/9d61d99743d35bdf4f16b955a5508be2_21_1.png)

你可以使用与 TextBlock 相同的 HorizontalAlignment 和 VerticalAlignment 属性来控制图像在页面上的位置。

Stretch 属性的第四个选项是 UniformToFill，它保持宽高比但无论如何都会填充容器。它通过唯一可能的方式实现这一壮举：裁剪图像。图像的哪部分被裁剪取决于 HorizontalAlignment 和 VerticalAlignment 属性。

通过 Internet 访问位图依赖于网络连接，即使如此也可能需要一些时间。更好的保证是将位图绑定到应用程序本身，以便图像立即可用。

你可以直接在 Windows 画图中创建简单的位图。让我们运行画图，并使用“文件属性”选项设置 480 x 320（例如）的大小。使用鼠标、手指或触控笔，你可以创建自己的个性化问候：

![](img/9d61d99743d35bdf4f16b955a5508be2_22_0.png)

Windows 运行时支持流行的 BMP、JPEG、PNG 和 GIF 格式，以及几种不太常见的格式。对于像上面这样的图像，PNG 很常见，因此请将其保存为类似 Greeting.png 的名称。

现在创建一个新项目，例如 HelloLocalImage。将项目使用的位图存储在名为 Images 的目录中是常见的做法。在“解决方案资源管理器”中，右键单击项目名称，然后选择“添加” > “新建文件夹”。（或者，如果在“解决方案资源管理器”中选中了项目，则从“项目”菜单中选择“新建文件夹”。）为文件夹命名，例如 Images。

现在右键单击 Images 文件夹，然后选择“添加” > “现有项”。导航到你保存的 Greeting.png 文件并单击“添加”按钮。文件添加到项目后，你需要右键单击 Greeting.png 文件名并选择“属性”。在“属性”面板中，确保“生成操作”设置为“内容”。你希望此图像成为应用程序内容的一部分。

引用此图像的 XAML 文件与访问 Web 上图像的文件非常相似：

```
Project: HelloLocalImage | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Source="Images/Greeting.png"
           Stretch="None" />
</Grid>
```

请注意，Source 属性设置为文件夹和文件名。它的外观如下：

![](img/9d61d99743d35bdf4f16b955a5508be2_23_0.png)

有时程序员更喜欢将存储应用程序位图的文件夹命名为 Assets。你会注意到，标准项目已经包含一个存储程序图标的 Assets 文件夹。你可以使用同一文件夹存储其他图像，而不是创建单独的文件夹。

## 文本变体

你可能会诱惑将 Grid、TextBlock 和 Image 称为“控件”，也许是基于这些类位于 Windows.UI.Xaml.Controls 命名空间中的知识。然而，严格来说，它们不是控件。Windows 运行时确实定义了一个名为 Control 的类，但这三个类都不继承自 Control。下面是迄今所遇到的类的 Windows 运行时类层次结构的一小部分：

- Object
  - DependencyObject
    - UIElement
      - FrameworkElement
        - TextBlock
        - Image
        - Panel

Page 继承自 Control，但 TextBlock 和 Image 不继承。TextBlock 和 Image 相反地继承自 UIElement 和 FrameworkElement。因此，TextBlock 和 Image 更准确地被称为“元素”，这个词通常用于描述出现在 XAML 文件中的项目。

元素与控件之间的区别并不总是显而易见。从视觉上看，控件是由元素构建的，控件的视觉外观可以通过模板进行自定义。但尽管如此，这种区别仍然有用。Grid 也是一个元素，但它更常被称为“面板”，而这（正如你将看到的）是一个非常有用的区别。

试试这个：在原始 Hello 程序中，将 Foreground 属性和所有与字体相关的属性从 TextBlock 元素移动到 Page。整个 BlankPage.xaml 文件现在如下所示：

```
<Page
x:Class="Hello.BlankPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:local="using:Hello"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
mc:Ignorable="d"
FontFamily="Times New Roman"
FontSize="26"
FontStyle="Italic"
Foreground="Yellow">
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Text="Hello, Windows 8!"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
</Grid>
</Page>
```

你会发现结果完全相同。当这些属性在 Page 元素上设置时，它们适用于该页面上的所有内容。

现在尝试将 TextBlock 的 Foreground 属性设置为红色：

```
<TextBlock Text="Hello, Windows 8!"
Foreground="Red"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
```

本地红色设置会覆盖 Page 上的黄色设置。

Page、Grid 和 TextBlock 构成了所谓的元素“可视树”，只不过在 XAML 文件中这棵树是倒置的。Page 是树的干枝，其后代（Grid 和


TextBlock 形成分支。你可能会想象，在 Page 上定义的字体属性和 Foreground 属性的值会通过可视化树从父级向下传播到子级。情况大体如此，只是有一点小特殊性：这些属性在 Grid 中不存在。这些属性由 TextBlock 定义，也由 Control 分别定义，这意味着尽管中间有一个 DNA 截然不同的元素，这些属性仍能从 Page 传播到 TextBlock。

如果你开始查看 TextBlock 或 Page 类中这些属性的文档，你会发现它们似乎以略有不同的名称出现了两次。在 TextBlock 的文档中，你会看到一个名为 FontSize 的 double 类型属性：

```
public double FontSize { get; set; }
```

你还会看到一个名为 FontSizeProperty 的 DependencyProperty 类型属性：

```
public static DependencyProperty FontSizeProperty { get; }
```

请注意，这个 FontSizeProperty 属性也是只读且静态的。

FontSizeProperty 的类型是 DependencyProperty，而一个名称相似的类——DependencyObject——在我刚才向你展示的类层次结构中占据着非常突出的位置。这两种类型是相关的。从 DependencyObject 派生的类通常会声明 DependencyProperty 类型的静态只读属性。DependencyObject 和 DependencyProperty 都定义在 Windows.UI.Xaml 命名空间中，这表明它们对整个系统有多么基础。

在 Metro 风格应用程序中，属性可以通过多种方式设置。例如，你已经看到，属性可以直接在对象上设置，也可以通过可视化树继承。如你在第 2 章中将看到的，属性也可能由 Style 定义设置。在后面的章节中，你将看到属性从动画设置。DependencyObject 和 DependencyProperty 类是系统的一部分，该系统通过为属性可能的设置方式建立优先级，帮助在这样的环境中保持秩序。我暂时不想深入探讨机制；当你开始定义自己的控件时，你会更亲身体验到这一点。

FontSize 属性有时被认为是由名为 FontSizeProperty 的依赖属性“支持”的。但有时会使用语义快捷方式，将 FontSize 本身称为依赖属性。通常这不会令人困惑。

UIElement 及其派生类定义的许多属性都是依赖属性，但只有其中少数属性会通过可视化树传播。Foreground 和所有与字体相关的属性都会传播，还有我会在遇到时务必提醒你注意的其他几个属性。依赖属性还具有内在默认值。如果你移除除 Text 之外的所有 TextBlock 和 Page 属性，你将在页面左上角看到使用 11 像素系统字体显示的白色文本。

FontSize 属性以像素为单位，指的是字体的设计高度。这个设计高度包括下降字符和变音符号所需的空间。如你所知，字体大小通常以点数指定，在电子排版中，点数是 1/72 英寸的单位。像素和点数之间的等价关系需要知道视频显示器的分辨率（每英寸点数，DPI）。如果没有该信息，通常假设视频显示器的分辨率为 96 DPI，因此 96 像素字体即为 72 点字体（高一英寸），而默认的 11 像素字体则是 84 点字体。

Windows 用户可以选择设置所需的屏幕分辨率。Metro 风格应用程序可以从 DisplayProperties 类获取用户设置，该类几乎主导了 Windows.Graphics.Display 命名空间。然而，对于大多数用途，假设分辨率为 96 DPI 是可以的，你也会对打印机使用相同的假设。根据这一假设，我倾向于使用表示英寸简单分数的像素尺寸：48（1/2"）、24（1/4"）、12（1/8"）和 6（1/16"）。

你已经看到，如果移除 Foreground 属性，你会在深色背景上得到白色文本。背景并非纯黑，但 Grid 引用的预定义 ApplicationPageBackgroundBrush 标识符非常接近黑色。

Hello 项目还包括一对另外两个文件：App.xaml 和 App.xaml.cs 共同定义一个名为 App、从 Application 派生的类。虽然应用程序可以有多个 Page 派生类，但只有一个 Application 派生类。这个 App 类负责影响整个应用程序的设置或活动。

试试看：在 App.xaml 文件的根元素中，将 RequestedTheme 属性设置为 Light。

```
<Application
    x:Class="Hello.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:Hello"
    RequestedTheme="Light">
    ...
</Application>
```

唯一的选项是 Light 和 Dark。现在你得到一个浅色背景，这意味着 ApplicationPageBackgroundBrush 标识符引用的颜色不同。如果 Page 或 TextBlock 上的 Foreground 属性没有显式设置，你也会得到黑色文本，这意味着在这种主题下 Foreground 属性具有不同的默认值。

在本书余下的许多示例程序中，我将使用浅色主题而不加说明。我认为屏幕截图在页面上看起来更好，如果你决定打印书中的页面，它们也不会消耗太多墨水。但是，请记住，许多小型设备和越来越多的大型设备都采用有机发光二极管（OLED）技术构建显示屏，如果屏幕不像广告牌那样亮起，这些显示屏会消耗更少的电力。降低功耗是深色配色方案越来越受欢迎的原因之一。

当然，你可以通过显式设置 Grid 的 Background 和 TextBlock 的 Foreground 来完全指定自己的颜色：

```
<Grid Background="Blue">
    <TextBlock Text="Hello, Windows 8!"
        Foreground="Yellow"
        />
</Grid>
```

对于这些属性，Visual Studio 的 IntelliSense 提供 140 个标准颜色名称，外加 Transparent。这些实际上是 Colors 类的静态属性。或者，你可以直接以十六进制指定红绿蓝（RGB）值，值范围从 00 到 FF，前面加上井号：

```
Foreground="#FF8000"
```

这是最大红色、一半绿色和没有蓝色。开头可选的第四个字节是 Alpha 通道，00 表示透明，FF 表示不透明。这是一个半透明的红色：

```
Foreground="#80FF0000"
```

UIElement 类还定义了一个 Opacity 属性，可以设置为 0（透明）到 1（不透明）之间的值。在 HelloImage 中，尝试将 Grid 的 Background 属性设置为非黑色（也许是 Blue），并将 Image 元素的 Opacity 属性设置为 0.5。

当你使用字节指定颜色时，这些值符合熟悉的 sRGB（“标准 RGB”）颜色空间。这个颜色空间可以追溯到阴极射线管显示器时代，当时这些字节直接控制照亮像素的电压。非常幸运的是，像素亮度的非线性和人眼对亮度感知的非线性大致相互抵消，因此这些字节值通常在感知上呈线性，或接近线性。

另一种选择是 scRGB 颜色空间，它使用 0 到 1 之间与光强度成比例的值。这是一个中灰色的值：

```
Foreground="#cc 0.5 0.5 0.5"
```

由于人眼对光强度的对数响应，这个灰色看起来会太亮，不足以被归类为中灰色。

如果你需要显示键盘上没有的文本字符，可以使用标准 XML 字符转义以 Unicode 指定它们。例如，如果你想显示文本 "This costs €55"，但只能使用美国键盘，你可以像这样以十进制指定 Unicode 欧元符号：

```
<TextBlock Text="This costs &#8364;55" ...
```

或者你可能更喜欢十六进制：

```
<TextBlock Text="This costs &#x20AC;55" ...
```

或者你可以直接将文本粘贴到 Visual Studio 中，就像我本章后面的程序中显然做的那样。

与标准 XML 一样，字符串可以包含以 & 开头的特殊字符：

- &amp; 是 & 符号
- &apos; 是单引号（撇号）
- &quot; 是双引号



- &lt; 是左尖括号（“小于”）
- &gt; 是右尖括号（“大于”）

设置 TextBlock 的 Text 属性的另一种方法是将元素分为开始标记和结束标记，并将文本指定为内容：

```
<TextBlock >
    Hello, Windows 8!
</TextBlock>
```

正如我将在第 2 章中讨论的那样，将文本作为 TextBlock 的内容并不完全等同于设置 Text 属性。它实际上更强大。但即使不利用其他功能，将文本作为内容指定对于显示大量文本也很有用，因为与处理引用文本相比，你不必太担心多余的空白。WrappedText 项目通过将此文本指定为 TextBlock 的内容来显示整个段落：

项目：WrappedText 文件：BlankPage.xaml（摘录）

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock FontSize="48"
        TextWrapping="Wrap">
    For a long time I used to go to bed early. Sometimes, when I had put out
    my candle, my eyes would close so quickly that I had not even time to
    say "I'm going to sleep." And half an hour later the thought that it was
    time to go to sleep would awaken me; I would try to put away the book
    which, I imagined, was still in my hands, and to blow out the light; I
    had been thinking all the time, while I was asleep, of what I had just
    been reading, but my thoughts had run into a channel of their own,
    until I myself seemed actually to have become the subject of my own
    book: a church, a quartet, the rivalry between François I and Charles V.
    This impression would persist but it would be disturbed by me falling
    asleep again; then, as I slept, I thought of the book, and it did not
    disturb my mind, but it lay like scales upon my eyes and prevented them
    from registering the fact that the candle was no longer burning. Then
    it would begin to seem unintelligible, as the thoughts of a former
    existence must be to a reincarnate spirit; the subject of my book would
    separate itself from me, leaving me free to choose whether I would form
    part of it or no; and at the same time my sight would return and I
    would be astonished to find myself in a state of darkness, pleasant and
    restful enough for the eyes, and even more, perhaps, for my mind, to
    which it appeared incomprehensible, without a cause, a matter dark indeed.
    </TextBlock>
</Grid>
```

注意 TextWrapping 属性。默认值是 TextWrapping.NoWrap 枚举成员；Wrap 是唯一的替代项。你还可以将 TextAlignment 属性设置为 TextAlignment 枚举的成员：Left、Right 或 Center。虽然 TextAlignment 枚举还包含 Justify 成员，但当前版本的 Windows Runtime 不支持它。

你可以以纵向模式或横向模式运行此程序：

很长一段时间我都习惯早睡。有时，当我吹灭蜡烛后，我的眼睛会如此迅速地合上，以至于我甚至来不及说“我要睡觉了。”半小时后，该去睡觉的想法会唤醒我；我会试图放下那本我以为还在手中的书，并吹灭灯光；我一直在思考，在睡觉时，我刚刚读过的内容，但我的思绪已自成一条河道，直到我本人似乎真的成了自己书的主题：一座教堂，一个四重奏，弗朗索瓦一世与查理五世之间的竞争。这种印象在醒来后会持续片刻；它并没有打扰我的心思，而是像鳞片一样覆盖在我的眼睛上，阻止它们意识到蜡烛已不再燃烧的事实，

如果你的显示器响应方向变化，文本会自动重新格式化。Windows Runtime 会在空格或连字符处换行，但不会在不间断空格 (&#x00A0;) 或不间断连字符 (&#x2011;) 处换行。任何软连字符 (&#x00AD;) 都会被忽略。

XAML 中的不是每个元素都支持类似 TextBlock 的文本内容。例如，你不能在 Page 或 Grid 中包含文本内容。

但是 Grid 可以支持多个 TextBlock 子元素。OverlappedStackedText 项目在 Grid 中有两个颜色和字体大小不同的 TextBlock 元素：

```
Project: OverlappedStackText | File: BlankPage.xaml
<Grid Background="Yellow">
    <TextBlock Text="9"
        FontSize="864"
        Foreground="Red"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
    <TextBlock Text="Windows"
        FontSize="192"
        FontStyle="Italic"
        Foreground="Blue"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
</Grid>
```

结果如下：

![](img/9d61d99743d35bdf4f16b955a5508be2_30_0.png)

请注意，第二个元素在视觉上位于第一个元素之上。这通常被称为“Z 顺序”，因为在三维坐标空间中，一条想象中的 Z 轴从屏幕射出。在第 4 章中，你将看到一种覆盖此行为的方法。

当然，覆盖并不是显示多个文本项的通用解决方案！在第 5 章中，你将看到如何为布局目的在 Grid 中定义行和列，但在单元格 Grid 中组织多个元素的另一种方法是使用 HorizontalAlignment 和 VerticalAlignment 的各种值来防止它们重叠。InternationalHelloWorld 程序以九种不同的语言显示“hello, world”。（谢谢 Google 翻译！）

```
Project: InternationalHelloWorld | File: BlankPage.xaml (excerpt)
<Page
    x:Class="InternationalHelloWorld.BlankPage"
    ...
    FontSize="40">
    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
        <!-- Chinese (simplified) -->
        <TextBlock Text="你好，世界。"
            HorizontalAlignment="Left"
            VerticalAlignment="Top" />
        <!-- Urdu -->
        <TextBlock Text="السلام علیکم۔"
            HorizontalAlignment="Center"
            VerticalAlignment="Top" />
        <!-- Japanese -->
        <TextBlock Text="こんにちは、世界中のみなさん"
            HorizontalAlignment="Right"
            VerticalAlignment="Top" />
<!-- Hebrew -->
<TextBlock Text="שלום, עולם"
           HorizontalAlignment="Left"
           VerticalAlignment="Center" />

<!-- Esperanto -->
<TextBlock Text="Saluton, mondo"
           HorizontalAlignment="Center"
           VerticalAlignment="Center" />

<!-- Arabic -->
<TextBlock Text="مرحبا بالعالم"
           HorizontalAlignment="Right"
           VerticalAlignment="Center" />

<!-- Korean -->
<TextBlock Text="안녕하세요, 세상"
           HorizontalAlignment="Left"
           VerticalAlignment="Bottom" />

<!-- Russian -->
<TextBlock Text="Здравствуй, мир"
           HorizontalAlignment="Center"
           VerticalAlignment="Bottom" />

<!-- Hindi -->
<TextBlock Text="नमस्ते दुनिया,"
           HorizontalAlignment="Right"
           VerticalAlignment="Bottom" />

    </Grid>
</Page>
```

请注意在根元素中设置的 FontSize 属性，它适用于所有九个 TextBlock 元素。属性继承显然是减少 XAML 中重复的一种方法，你还将在下一章中看到其他方法。

![](img/9d61d99743d35bdf4f16b955a5508be2_32_0.png)

## 多媒体也是

到目前为止，你已经看到了文本和位图形式的问候。HelloAudio 项目从我的网站上的一个文件播放音频问候。我使用 Windows 8 录音机应用程序制作了录音，它会自动以 WMA 格式保存。XAML 文件如下：

```
Project: HelloAudio | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <MediaPlayer Source="http://www.charlespetzold.com/pw6/AudioGreeting.wma"
        VerticalAlignment="Center" />
</Grid>
```

MediaPlayer 类派生自 Control，并具有自己的内置用户界面，该界面会自动淡出，直到你用鼠标或手指在其上轻扫。或者，你可以使用 MediaElement 来播放声音。MediaElement 是 FrameworkElement 的派生类，本身没有用户界面，尽管它提供了足够的信息供你构建自己的界面。

你可以使用 MediaPlayer 或 MediaElement 来播放电影。HelloVideo 程序从我的网站播放视频：

```
Project: HelloVideo | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <MediaPlayer Source="http://www.charlespetzold.com/pw6/VideoGreeting.wma" />
</Grid>
```




## 代码替代方案

在 XAML 中无需实例化元素或控件。你也可以完全在代码中创建它们。事实上，XAML 中能做的大部分事情都可以用代码来完成。代码在创建大量相同类型的对象时特别有用，因为 XAML 中不存在 for 循环。

让我们创建一个名为 HelloCode 的新项目，但只需在 BlankPage.xaml 文件中停留足够长的时间，为 Grid 命名：

```
Project HelloCode | File: BlankPage.xaml (excerpt)
<Grid Name="contentGrid"
      Background="{StaticResource ApplicationPageBackgroundBrush}">
</Grid>
```

设置 Name 属性可以从代码隐藏文件访问 Grid。或者你可以使用 x:Name：

```
<Grid x:Name="contentGrid"
      Background="{StaticResource ApplicationPageBackgroundBrush}">
</Grid>
```

Name 和 x:Name 之间实际上没有实际区别。正如 "x" 前缀所指示的，x:Name 属性是 XAML 本身固有的，你可以用它来标识 XAML 文件中的任何对象。Name 属性更具限制性：Name 由 FrameworkElement 定义，因此你只能将其用于从 FrameworkElement 派生的类。对于未从 FrameworkElement 派生的类，你需要改用 x:Name。有些程序员喜欢始终使用 x:Name 以保持一致。我倾向于在可能的情况下使用 Name，否则使用 x:Name。

无论你使用 Name 还是 x:Name，所选名称的规则与变量名的规则相同。例如，名称不能包含空格或以数字开头。特定 XAML 文件中的所有名称必须唯一。

在 BlankPage.xaml.cs 文件中，你需要两个额外的 using 指令：

```
Project HelloCode | File: BlankPage.xaml.cs (excerpt)
using Windows.UI.X;
using Windows.UI.Text;
```

第一个用于 Colors 类；第二个用于 FontStyle 枚举。你不必严格手动安装这些 using 指令。如果你使用 Colors 类或 FontStyle 枚举，Visual Studio 会用红色波浪线指示它无法解析标识符，此时你可以右键单击它并从上下文菜单中选择 Resolve。新的 using 指令将按正确的字母顺序添加到其他指令中（前提是现有的 using 指令已按字母顺序排列）。当你完成代码文件的编辑后，可以在文件中任何位置右键单击并选择 Organize Usings 和 Remove Unused Usings 来清理列表。（我已对这个 BlankPage.xaml.cs 文件执行了此操作。）

Page 类的构造函数是创建 TextBlock、分配属性，然后将其添加到 Grid 的便利位置：

```
Project: HelloCode | File: BlankPage.xaml.cs (excerpt)
public BlankPage()
{
    this.InitializeComponent();

    TextBlock txtblk = new TextBlock();
    txtblk.Text = "Hello, Windows 8!";
    txtblk.FontFamily = new FontFamily("Times New Roman");
    txtblk.FontSize = 96;
    txtblk.Foreground = new SolidColorBrush(Colors.Yellow);
    txtblk.HorizontalAlignment = HorizontalAlignment.Center;
    txtblk.VerticalAlignment = VerticalAlignment.Center;

    contentGrid.Children.Add(txtblk);
}
```

请注意，此处最后一行代码引用了 XAML 文件中名为 contentGrid 的 Grid，就像引用一个普通对象（可能存储为字段）一样。（如你将看到，它实际上是一个普通对象，也是一个字段。）虽然在 XAML 中不明显，但 Grid 有一个名为 Children 的属性，它从 Panel 继承而来。此 Children 属性的类型为 UIElementCollection，这是一个实现 IList<UIElement> 和 IEnumerable<UIElement> 接口的集合。这就是 Grid 能够支持多个子元素的原因。

代码通常比 XAML 冗长一些，部分原因是 XAML 解析器在幕后工作以创建额外对象并执行转换。代码揭示，FontFamily 属性需要创建 FontFamily 对象，而 Foreground 是 Brush 类型，需要一个 Brush 派生类的实例，例如 SolidColorBrush。Colors 是一个包含 141 个 Color 类型静态属性的类。你可以使用静态 Color.FromArgb 方法从 ARGB 字节创建 Color 对象。

FontSize、HorizontalAlignment 和 VerticalAlignment 属性都是枚举类型，枚举名称与属性名称相同。确实，Text 和 FontSize 属性似乎很奇怪，因为它们是原始类型：一个字符串和一个双精度浮点数。

你可以通过使用 C# 3.0 引入的属性初始化样式来稍微减少代码量：

```
TextBlock txtblk = new TextBlock
{
    Text = "Hello, Windows 8!",
    FontFamily = new FontFamily("Times New Roman"),
    FontSize = 96,
    FontStyle = FontStyle.Italic,
    Foreground = new SolidColorBrush(Colors.Yellow),
    HorizontalAlignment = HorizontalAlignment.Center,
    VerticalAlignment = VerticalAlignment.Center
};
```

无论哪种方式，你现在都可以编译并运行 HelloCode 项目，结果应该与 XAML 版本看起来相同。它看起来相同是因为它基本上就是相同的。

你也可以在 OnNavigatedTo 重写中创建 TextBlock 并将其添加到 Grid 的 Children 集合中。或者你可以在构造函数中创建 TextBlock，将其保存为字段，并在 OnNavigatedTo 中将其添加到 Grid。

请注意，我将代码放在 Page 构造函数中 InitializeComponent 调用之后。你可以在 InitializeComponent 之前创建 TextBlock，但必须在 InitializeComponent 之后将其添加到 Grid，因为在该调用之前 Grid 不存在。InitializeComponent 方法基本上在运行时解析 XAML，实例化所有 XAML 对象，并将它们组合成一个树。InitializeComponent 显然是一个重要方法，这就是为什么当你在文档中找不到它时可能会感到困惑。

事情是这样的：当 Visual Studio 编译应用程序时，它会生成一些中间文件。你可以通过 Windows 资源管理器导航到 HelloCode 解决方案、HelloCode 项目，然后是 obj 和 Debug 目录来找到这些文件。文件列表中包括 BlankPage.g.cs 和 BlankPage.g.i.cs。"g" 代表 "generated"。这两个文件都使用 partial 关键字定义了从 Page 派生的 BlankPage 类。因此，组合的 BlankPage 类由你控制的 BlankPage.xaml.cs 文件加上这两个生成的文件（你不应修改它们）组成。虽然你不编辑这些文件，但了解它们很重要，因为如果涉及 XAML 文件的运行时错误发生，它们可能会在 Visual Studio 中出现。

BlankPage.g.i.cs 文件是这两个文件中更有趣的一个。在这里你会找到 InitializeComponent 方法的定义，它调用名为 Application.LoadComponent 的静态方法来加载 BlankPage.xaml 文件。还要注意，这个 partial 类定义包含一个名为 contentGrid 的私有字段，这是你在 XAML 文件中分配给 Grid 的名称。InitializeComponent 方法最后将该字段设置为 Application.LoadComponent 创建的实际 Grid 对象。

因此，contentGrid 字段在整个 BlankPage 类中都可访问，但直到调用 InitializeComponent 之前，其值都将为 null。

总之，解析 XAML 是一个两阶段过程。在编译时，XAML 被解析以提取所有元素名称（以及其他任务）并在 obj 目录中生成中间 C# 文件。这些生成的 C# 文件会与你控制的 C# 文件一起编译。在运行时，XAML 文件会再次被解析，以实例化所有元素，将它们组装成可视化树，并获取对它们的引用。

作为任何 C# 程序入口点的标准 Main 方法在哪里？它在 App.g.i.cs 中，这是 Visual Studio 根据 App.xaml 生成的两个文件之一。

让我向你展示另一件事，这将作为依赖属性的一个小预览：



如前所述，我们一直在处理的许多属性——FontFamily、FontSize、FontStyle、Foreground、Text、HorizontalAlignment 和 VerticalAlignment——都有相应的静态依赖属性，名为 FontFamilyProperty、FontSizeProperty，等等。你或许会觉得，把像这样的普通语句：

```
txtBlk.FontStyle = FontStyle.Italic;
```

改成看起来可能相当古怪的替代写法，很有趣：

```
txtBlk.SetValue(TextBlock.FontStyleProperty, FontStyle.Italic);
```

你在这里所做的是，调用由 DependencyObject 定义并由 TextBlock 继承的名为 SetValue 的方法。你是在 TextBlock 对象上调用这个方法，但向它传递了由 TextBlock 定义的类型为 DependencyProperty 的静态 FontStyleProperty 对象，以及你想要为该属性设置的值。这两种设置 FontStyle 属性的方式之间没有真正的区别。在 TextBlock 内部，FontStyle 属性很可能是这样定义的：

```
public FontStyle FontStyle
{
    set
    {
        SetValue(TextBlock.FontStyleProperty, value);
    }
    get
    {
        return (FontStyle)GetValue(TextBlock.FontStyleProperty);
    }
}
```

我说“很可能”，是因为我无法查阅 Windows Runtime 的源代码，但如果 FontStyle 属性像所有其他由依赖属性支持的属性一样定义，那么 set 和 get 访问器只是使用 TextBlock.FontStyleProperty 依赖属性调用 SetValue 和 GetValue。这是极其标准的代码，是一种你会变得非常熟悉的模式，以至于你通常会定义自己的依赖属性，而不会使用这么多空白字符，像这样：

```
public FontStyle FontStyle
{
    set { SetValue(TextBlock.FontStyleProperty, value); }
    get { return (FontStyle)GetValue(TextBlock.FontStyleProperty); }
}
```

此前你已经了解过，可以在 Page 而非 TextBlock 上设置 Foreground 和与字体相关的属性，并且这些属性会被 TextBlock 继承。当然，你也可以在代码中做同样的事情：

```
public BlankPage()
{
    this.InitializeComponent();
    this.FontFamily = new FontFamily("Times New Roman");
    this.FontSize = 96;
    this.FontStyle = FontStyle.Italic;
    this.Foreground = new SolidColorBrush(Colors.Yellow);

    TextBlock txtblk = new TextBlock();
    txtblk.Text = "Hello, Windows 8!";
    txtblk.HorizontalAlignment = HorizontalAlignment.Center;
    txtblk.VerticalAlignment = VerticalAlignment.Center;

    contentGrid.Children.Add(txtblk);
}
```

C# 不需要 `this` 前缀来访问类的属性和方法，但在 Visual Studio 中编辑文件时，键入 `this` 前缀会调用 Intellisense，为你提供可用方法、属性和事件的列表。

## 代码中的图像

仅根据 HelloImage 和 HelloLocalImage 项目中的 XAML 文件来判断，你可能会认为 Image 的 Source 属性被定义为字符串，或者可能是 Uri 类型。在 XAML 中，该 Source 字符串是 ImageSource 类型对象的快捷方式，ImageSource 封装了 Image 元素负责显示的实际图像。ImageSource 本身不定义任何内容，也无法实例化，但有几个重要的类继承自 ImageSource，如下所示的部分类层次结构所示：

- Object
- DependencyObject
- ImageSource
- BitmapSource
- BitmapImage
- WriteableBitmap

ImageSource 定义在 Windows.UI.Xaml.Media 命名空间中，但派生类位于 Windows.UI.Xaml.Media.Imaging 中。BitmapSource 也无法实例化，但它定义了公共的 PixelWidth 和 PixelHeight 属性，以及一个 SetSource 方法，该方法允许你从文件或网络流中读取位图数据。BitmapImage 继承这些成员，还定义了一个 UriSource 属性。

你可以使用 BitmapImage 从代码中显示位图。除了定义这个 UriSource 属性，BitmapImage 还定义了一个接受 Uri 对象的构造函数。在 HelloImageCode 项目中，Grid 已被赋予名为 "contentGrid" 的名称，并且代码隐藏文件中已添加了 Windows.UI.Xaml.Media.Imaging 的 using 指令。以下是 BlankPage 构造函数：

```
Project: HelloImageCode | File: BlankPage.xaml.cs (excerpt)
public BlankPage()
{
    this.InitializeComponent();

    Uri uri = new Uri("http://www.charlespetzold.com/pw6/PetzoldJersey.jpg");
    BitmapImage bitmap = new BitmapImage(uri);
    Image image = new Image();
    image.Source = bitmap;
    contentGrid.Children.Add(image);
}
```

在 Grid 上设置名为 "contentGrid" 的 Name 并非从代码访问 Grid 所必需。Grid 实际上被设置为 Page 的 Content 属性，因此你不必像这样访问 Grid：

```
contentGrid.Children.Add(image);
```

你可以这样做：

```
Grid grid = this.Content as Grid;
grid.Children.Add(image);
```

事实上，在如此简单的程序中，Grid 甚至不是必需的。你可以通过将 Image 直接设置为 Page 的 Content 属性，从而有效地将 Grid 从可视化树中移除：

```
this.Content = image;
```

Page 从 UserControl 继承的 Content 属性是 UIElement 类型，因此它只能支持一个子项。通常 Page 的子项是支持多个子项的 Panel 派生类，但如果你只需要一个子项，可以直接使用 Page 的 Content 属性。

也可以采用 XAML 和代码的混合方法：在 XAML 中实例化 Image 元素并在代码中创建 BitmapImage，或者在 XAML 中同时实例化 Image 元素和 BitmapImage，然后从代码中设置 BitmapImage 的 UriSource 属性。我在 HelloLocalImageCode 项目中使用了第一种方法，该项目具有一个包含 Greeting.png 文件的 Images 目录。XAML 文件中已经包含了 Image 元素，但它不引用实际的位图。

Project: HelloLocalImageCode 文件: BlankPage.xaml (摘录)

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Name="image"
           Stretch="None" />
</Grid>
```

代码隐藏文件在一行中设置了 Image 元素的 Source 属性：

Project: HelloLocalImageCode 文件: BlankPage.xaml.cs (摘录)

```
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
        image.Source = new BitmapImage(new Uri("ms-appx:///Images/Greeting.png"));
    }
}
```

看看那个用于从代码引用内容位图文件的特殊 URL。在 XAML 中，该特殊前缀是可选的。

有没有一般规则来确定何时使用 XAML、何时使用代码？并没有。我倾向于尽可能使用 XAML，除非重复变得荒谬。我对代码的通常规则是“三个或更多：使用 for 循环”，但在将内容移至代码之前，我通常会允许 XAML 中有更多的重复。这很大程度上取决于你将 XAML 制作得多么简洁优雅，以及更改某项内容需要付出多少努力。

## 甚至没有页面

可以通过检查标准 App.xaml.cs 文件中的 OnLaunched 重写，了解 Windows Runtime 程序启动的过程。你会发现，它创建一个 Frame 对象，使用这个 Frame 对象导航到 BlankPage 的一个实例（这就是 BlankPage 被实例化的方式），然后将这个 Frame 对象设置为可通过 Window.Current 静态属性访问的预先创建的 Window 对象：

```
var rootFrame = new Frame();
rootFrame.Navigate(typeof(BlankPage));
Window.Current.Content = rootFrame;
Window.Current.Activate();
```

Metro 风格应用程序不需要 Page、Frame，甚至不需要任何 XAML 文件。让我们通过创建一个名为 StrippedDownHello 的新项目来结束本章，并首先删除 App.xaml、App.xaml.cs、BlankPage.xaml 和 BlankPage.xaml.cs 文件，以及整个 Common 文件夹。是的，全部删除！现在项目没有代码文件和 XAML 文件。它只剩下应用清单、程序集信息和一些 PNG 文件。

右键单击项目名称，选择“添加”和“新建项”。选择一个新类或代码文件，并将其命名为 App.cs。你希望它看起来像这样：

```
Project StrippedDownHello File: App.cs
using Windows.ApplicationModel.Activation;
using Windows.UI;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Media;

namespace TryStrippedDown
{
    public class App : Application
    {
        static void Main(string[] args)
        {
            Application.Start(p => new App());
        }
    }
}





protected override void OnLaunched(LaunchActivatedEventArgs args)
{
    TextBlock txtblk = new TextBlock
    {
        Text = "Stripped-Down Windows 8",
        FontFamily = new FontFamily("Lucida sans Typewriter"),
        FontSize = 96,
        Foreground = new SolidColorBrush(Colors.Red),
        HorizontalAlignment = Windows.UI.Xaml.HorizontalAlignment.Center,
        VerticalAlignment = Windows.UI.Xaml.VerticalAlignment.Center
    };

    Window.Current.Content = txtblk;
    Window.Current.Activate();
}
}

这就是你所需要的全部（如果你希望TextBlock使用默认属性，那显然还要少得多）。静态Main方法是入口点，它创建一个新的App对象并启动它，而OnLaunched重写创建一个TextBlock并将其设为应用程序默认窗口的内容。我不会在本书中继续探讨这种创建Metro风格应用程序的方法，但显然它是可行的。

## XAML 语法

Metro风格应用程序被分为代码和标记，因为各有所长。尽管标记在执行复杂逻辑或计算任务方面存在局限，但还是应该尽可能将程序放入标记中。标记更易于使用工具进行编辑，并且能更清晰地展示页面的视觉布局。当然，标记中的一切都是字符串，因此标记在表示复杂对象时有时会变得笨拙。由于标记没有编程语言中常见的循环处理，它也容易出现重复。

### 代码中的渐变画刷

Grid中的Background属性和TextBlock的Foreground属性均为Brush类型。目前为止展示的程序已将这些属性设置为名为SolidColorBrush的Brush派生类。如第1章“标记与代码”中所示，你可以在代码中创建SolidColorBrush并为其赋予Color值；在XAML中，这会在幕后为你完成。

SolidColorBrush仅是四种可用画刷中的一种，如下所示的类层级结构：

- Object
    - DependencyObject
        - Brush
            - SolidColorBrush
            - GradientBrush
                - LinearGradientBrush
            - TileBrush
                - ImageBrush
                - WebViewBrush

只有SolidColorBrush、LinearGradientBrush、ImageBrush和WebViewBrush可实例化。与许多其他图形相关类一样，这些画刷大多数定义在Windows.UI.Xaml.Media命名空间中，尽管WebViewBrush定义在Windows.UI.Xaml.Controls中。

LinearGradientBrush在两种或多种颜色之间创建渐变。例如，假设你想显示一些文本，从左侧的蓝色逐渐过渡到右侧的红色。顺便提一下，我们也可以在Grid的Background属性上设置类似的渐变，但方向相反。

在GradientBrushCode程序中，TextBlock在XAML中被实例化，Grid和TextBlock都有名称：

```
Project: GradientBrushCode | File: BlankPage.xaml (excerpt)
<Grid Name="contentGrid"
    Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Name="txtblk"
        Text="Hello, Windows 8!"
        FontSize="96"
        FontWeight="Bold"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
</Grid>
```

代码隐藏文件的构造函数创建两个独立的LinearGradientBrush对象，分别用于设置Grid的Background属性和TextBlock的Foreground属性：

```
Project: GradientBrushCode | File: BlankPage.xaml.cs (excerpt)
public BlankPage()
{
    this.InitializeComponent();

    // Create the foreground brush for the TextBlock
    LinearGradientBrush foregroundBrush = new LinearGradientBrush();
    foregroundBrush.StartPoint = new Point(0, 0);
    foregroundBrush.EndPoint = new Point(1, 0);

    GradientStop gradientStop = new GradientStop();
    gradientStop.Offset = 0;
    gradientStop.Color = Colors.Blue;
    foregroundBrush.GradientStops.Add(gradientStop);

    gradientStop = new GradientStop();
    gradientStop.Offset = 1;
    gradientStop.Color = Colors.Red;
    foregroundBrush.GradientStops.Add(gradientStop);

    txtblk.Foreground = foregroundBrush;

    // Create the background brush for the Grid
    LinearGradientBrush backgroundBrush = new LinearGradientBrush
    {
        StartPoint = new Point(0, 0),
        EndPoint = new Point(1, 0)
    };
    backgroundBrush.GradientStops.Add(new GradientStop
    {
        Offset = 1,
        Color = Colors.Blue
    });
    contentGrid.Background = backgroundBrush;
}
```

这两个画刷采用两种不同的属性初始化样式创建，但除此之外它们基本相同。LinearGradientBrush类定义了名为StartPoint和EndPoint的两个属性，类型为Point，这是一个带有X和Y属性的结构，表示二维坐标点。StartPoint和EndPoint属性相对于画刷应用的对象，基于标准绕组坐标系统：X值向右增加，Y值向下增加。相对点(0, 0)是左上角，(1, 1)是右上角，因此画刷渐变沿着这两点之间的想象线延伸，以及所有与该线平行的线。StartPoint和EndPoint的默认值分别为(0, 0)和(1, 1)，这定义了从目标对象左上角到右下角的渐变。

LinearGradientBrush还有一个名为GradientStops的属性，它是GradientStop对象的集合。每个GradientStop指示相对于渐变线的Offset以及该偏移处的Color。通常偏移范围从0到1，但出于特殊目的，它们可以超出画刷涵盖的范围。LinearGradientBrush定义了其他属性，以指示渐变的计算方式以及在最小Offset和最大Offset之外会发生什么。

结果如下：

![](img/9d61d99743d35bdf4f16b955a5508be2_43_0.png)

如果你现在考虑在XAML中定义相同的画刷，标记的局限性立刻变得显而易见。XAML允许你仅通过指定颜色来定义SolidColorBrush，但你究竟如何将Foreground或Background属性设置为定义两个点以及两个或多个偏移和颜色的文本字符串呢？

## 属性元素语法

幸运的是，有办法。如你所见，在XAML中，你通常只需指定画刷的颜色即可表示想要SolidColorBrush：

```
<TextBlock Text="Hello, Windows 8!"
			Foreground="Blue"
			FontSize="96" />
```

SolidColorBrush会在幕后为你创建。

然而，可以使用这种语法的变体，让你更明确地说明画刷的性质。删除该Foreground属性，并将TextBlock元素分为开始标签和结束标签：

```
<TextBlock Text="Hello, Windows 8!"
			FontSize="96">
</TextBlock>
```

在这些标签内，插入由元素名、句点和属性名组成的额外开始和结束标签：

```
<TextBlock Text="Hello, Windows 8!"
			FontSize="96">
		<TextBlock.Foreground>
		</TextBlock.Foreground>
</TextBlock>
```

然后在这些标签内放置你想要设置到该属性的对象：

```
<TextBlock Text="Hello, Windows 8!"
			FontSize="96">
		<TextBlock.Foreground>
			<SolidColorBrush Color="Blue" />
		</TextBlock.Foreground>
</TextBlock>
```

现在明确Foreground被设置为SolidColorBrush的一个实例。

这被称为属性元素语法，是XAML的一个重要特性。起初你可能会觉得（就像我当初一样）这种语法是标准XML的扩展或变体，但绝非如此。句点在XML元素名称中是完全有效的字符。

有了最后这段XAML代码片段，现在可以将XAML语法分为三种类型：

- TextBlock和SolidColorBrush都是“对象元素”的示例，因为它们是导致创建对象的XML元素。

- Text、FontSize和Color设置是“属性特性”的示例。它们是XML



指定属性设置的特性。

- TextBlock.Foreground 标签是一个“属性元素”。它是以 XML 元素形式表达的属性。

XAML 对属性元素标签有一个限制：开始标签中不能包含其他内容。被设置为属性的对象必须是位于开始标签和结束标签之间的内容。

以下示例为 SolidColorBrush 的 Color 属性使用了另一组属性元素标签：

```xml
<TextBlock Text="Hello, Windows 8!"
      FontSize="96">
  <TextBlock.Foreground>
    <SolidColorBrush>
      <SolidColorBrush.Color>
        Blue
      </SolidColorBrush.Color>
    </SolidColorBrush>
  </TextBlock.Foreground>
</TextBlock>
```

如果需要，也可以以类似方式设置 TextBlock 的其他两个属性：

```xml
<TextBlock>
  <TextBlock.Text>
    Hello, Windows 8
  </TextBlock.Text>
  <TextBlock.FontSize>
    96
  </TextBlock.FontSize>
  <TextBlock.Foreground>
    <SolidColorBrush>
      <SolidColorBrush.Color>
        Blue
      </SolidColorBrush.Color>
    </SolidColorBrush>
  </TextBlock.Foreground>
</TextBlock>
```

但这真的没有意义。对于这些简单属性，属性属性语法更短、更清晰。属性元素语法派上用场的地方是表达像 LinearGradientBrush 这样更复杂的对象。让我们重新从属性元素标签开始：

```xml
<TextBlock Text="Hello, Windows 8!"
      FontSize="96">
  <TextBlock.Foreground>
  </TextBlock.Foreground>
</TextBlock>
```

将 LinearGradientBrush 放入其中，分为开始标签和结束标签。在此开始标签中设置 StartPoint 和 EndPoint 属性：

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

请注意，类型为 Point 的两个属性是用空格分隔的两个数字指定的。如果愿意，可以用逗号分隔这两个数字。

LinearGradientBrush 具有一个 GradientStops 属性，它是 GradientStop 对象的集合，因此请使用另一个属性元素来包含 GradientStops 属性：

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <LinearGradientBrush.GradientStops>
            </LinearGradientBrush.GradientStops>
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

GradientStops 属性的类型是 GradientStopCollection，因此我们也添加它：

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
        <LinearGradientBrush.GradientStops>
            <GradientStopCollection>
            </GradientStopCollection>
        </LinearGradientBrush.GradientStops>
    </LinearGradientBrush>
</TextBlock>
```

最后，将两个 GradientStop 对象添加到集合中：

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <LinearGradientBrush.GradientStops>
                <GradientStopCollection>
                    <GradientStop Offset="0" Color="Blue" />
                    <GradientStop Offset="1" Color="Red" />
                </GradientStopCollection>
            </LinearGradientBrush.GradientStops>
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

```xml
</GradientStopCollection>
</LinearGradientBrush.GradientStops>
</LinearGradientBrush>
</TextBlock.Foreground>
</TextBlock>
```

就这样：一个完全由标记表示的相当复杂的对象。

## 内容属性

我刚刚向你展示的实例化和初始化 LinearGradientBrush 的语法，实际上比你实际需要的要繁琐一些。当你考虑到目前为止看到的所有 XAML 文件显然都缺少了一些属性和元素时，你可能会相信这一点。请看这段小小的标记片段：

```xml
<Page ... >
    <Grid ... >
        <TextBlock ... />
        <TextBlock ... />
        <TextBlock ... />
    </Grid>
</Page>
```

通过在代码中使用类，我们知道 TextBlock 元素被添加到 Grid 的 Children 集合中，而 Grid 被设置为 Page 的 Content 属性。但是，这些 Children 和 Content 属性在标记中在哪里呢？

好吧，如果你愿意，可以包含它们。以下是 Page.Content 和 Grid.Children 属性元素，它们可以出现在 XAML 文件中：

```xml
<Page ... >
    <Page.Content>
        <Grid.Children>
            <TextBlock ... />
            <TextBlock ... />
            <TextBlock ... />
        </Grid.Children>
    </Page.Content>
</Page>
```

此标记仍然缺少设置为 Grid Children 属性的 UIElementCollection 对象。无法显式包含它，因为只有具有无参数公共构造函数的元素才能在 XAML 文件中实例化，而 UIElementCollection 类缺少该构造函数。

真正的问题是：为什么 XAML 文件中不需要 Page.Content 和 Grid.Children 属性元素？

简单来说：在 XAML 中引用的所有类都可以有一个（且只有一个）被指定为“内容”属性的属性。对于这个内容属性，且仅此属性，不需要属性元素标签。

特定类的内容属性是作为 .NET 特性指定的。在 Panel 类（Grid 派生自该类）的实际类定义中，有以下 ContentProperty 特性：

```
[ContentProperty(Name="Children")]
public class Panel : FrameworkElement
{
    ...
}
```

这意味着很简单。每当 XAML 解析器遇到如下标记时：

```xml
<Grid >
    <TextBlock ... />
    <TextBlock ... />
    <TextBlock ... />
</Grid>
```

它就会检查 Grid 的 ContentProperty 特性，并发现这些 TextBlock 元素应添加到 Children 属性中。

同样，UserControl 类（Page 派生自该类）的定义将 Content 属性定义为其内容属性（如果你大声说出来，可能会听起来适当地多余）：

```
[ContentProperty(Name="Content")]
public class UserControl : Control
{
    ...
}
```

你可以在自己的类中定义 ContentProperty 特性。为此所需的 ContentPropertyAttribute 类位于 Windows.UI.Xaml.Markup 命名空间中。

不幸的是，Windows 运行时的当前文档仅指示类上何时设置了 ContentProperty 特性——例如，请查看 Panel 类主页的 Attributes 部分——但没有说明该属性实际上是什么！你只能通过示例学习并凭习惯记住。

幸运的是，许多内容属性被定义为类中最方便的属性。对于 LinearGradientBrush，内容属性是 GradientStops。虽然 GradientStops 的类型是 GradientStopCollection，但 XAML 不要求显式包含集合对象。以下是 LinearGradientBrush 语法的冗长形式：

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <LinearGradientBrush.GradientStops>
                <GradientStopCollection>
                    <GradientStop Offset="0" Color="Blue" />
                    <GradientStop Offset="1" Color="Red" />
                </GradientStopCollection>
            </LinearGradientBrush.GradientStops>
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

LinearGradientBrush.GradientStops 属性元素和 GradientStopCollection 标签都不是必需的，因此它简化为：

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <GradientStop Offset="0" Color="Blue" />
            <GradientStop Offset="1" Color="Red" />
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

现在很难想象它还能更简单，同时仍然是有效的 XML。

现在可以重写 GradientBrushCode 程序，使所有内容都在 XAML 中完成：

项目：GradientBrushMarkup | 文件：BlankPage.xaml（摘录）

```xml
<Grid>
    <Grid.Background>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <GradientStop Offset="0" Color="Red" />
            <GradientStop Offset="1" Color="Blue" />
        </LinearGradientBrush>
    </Grid.Background>
    <TextBlock Name="txtblk"
        Text="Hello, Windows 8!"
        FontSize="96"
        FontWeight="Bold"
        HorizontalAlignment="Center"
        VerticalAlignment="Center">
        <TextBlock.Foreground>
            <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
                <GradientStop Offset="0" Color="Blue" />
                <GradientStop Offset="1" Color="Red" />
            </LinearGradientBrush>
        </TextBlock.Foreground>
    </TextBlock>
</Grid>
```

即使使用属性元素语法，它也比代码版本更具可读性。代码最清楚地说明了某物是如何构建的。标记显示了已完成的构建。

这里有个需要注意的地方——假设你在一个带有多个的 Grid 上定义了一个属性元素



children:

```
<Grid>
    <Grid.Background>
        <SolidColorBrush Color="Blue" />
    </Grid.Background>

    <TextBlock Text="one" />
    <TextBlock Text="two" />
    <TextBlock Text="three" />
</Grid>
```

你也可以将属性元素放在底部：

```
<Grid>
    <TextBlock Text="one" />
    <TextBlock Text="two" />
    <TextBlock Text="three" />

    <Grid.Background>
        <SolidColorBrush Color="Blue" />
    </Grid.Background>
</Grid>
```

但你不能在属性元素之前放一些内容，之后再放一些内容：

```
<!-- This doesn't work! -->
<Grid>
    <TextBlock Text="one" />

    <Grid.Background>
        <SolidColorBrush Color="Blue" />
    </Grid.Background>

    <TextBlock Text="two" />
    <TextBlock Text="three" />
</Grid>
```

为什么禁止这样做？当你为 Children 属性包含属性元素标记时，问题就非常明显了：

```
<!-- This doesn't work! -->
<Grid>
    <Grid.Children>
        <TextBlock Text="one" />
    </Grid.Children>

    <Grid.Background>
        <SolidColorBrush Color="Blue" />
    </Grid.Background>

    <Grid.Children>
        <TextBlock Text="two" />
        <TextBlock Text="three" />
    </Grid.Children>
</Grid>
```

现在很明显，Children 属性被定义了两次，拥有两个独立的集合，这是不合法的。

## TextBlock 的内容属性

如你在第 1 章的 WrappedText 程序中所见，TextBlock 允许你将文本作为内容指定。但是，TextBlock 的内容属性不是 Text 属性。相反，它是一个名为 Inlines 的属性，类型为 InlineCollection，即 Inline 对象的集合，或者更准确地说，是 Inline 派生类的实例。Inline 类及其派生类都可以在 Windows.UI.Xaml.Documents 命名空间中找到。层次结构如下：

```
Object
    DependencyObject
        TextElement
            Block
                Paragraph
            Inline
                InlineUIContainer
                LineBreak
                Run (defines Text property)
                Span (defines Inlines property)
                    Bold
                    Italic
                    Underline
```

这些类允许你在单个 TextBlock 中指定各种格式化的文本。TextElement 定义了 Foreground 和所有与字体相关的属性：FontFamily、FontSize、FontStyle、FontWeight（用于设置粗体）、FontStretch（用于支持扩展和压缩的字体）以及 CharacterSpacing，这些属性都被所有子孙类继承。

Block 和 Paragraph 类主要与名为 RichTextBlock 的增强版 TextBlock 一起使用，我将在后面的章节中讨论它。本讨论的其余部分将完全专注于从 Inline 派生的类。

Run 元素是这里唯一定义 Text 属性的类，而 Text 也是 Run 的内容属性。InlineCollection 中的任何文本内容都会被转换为 Run，除非该文本已经是 Run 的内容。你也可以显式使用 Run 对象来指定文本字符串的不同字体属性。

Span 定义了一个与 TextBlock 相同的 Inlines 属性。这允许 Span 及其子孙类嵌套。Span 的三个子孙类是快捷方式。例如，Bold 类相当于将 FontWeight 属性设置为 Bold 的 Span。

例如，这是一个使用带嵌套的快捷方式类的小型 Inlines 集合的 TextBlock：

```
<TextBlock>
    Text in <Bold><Bold/ and <Italic><Italic/> and
    <Bold><Italic>bold italic</Italic></Bold>
</TextBlock>
```

在解析过程中，所有这些零散的文本片段都会被转换为 Run 对象，因此 TextBlock 的 Inlines 集合包含六个实例：Run、Bold、Run、Italic、Run 和 Bold 的实例。第一个 Bold 项的 Inlines 集合包含一个 Run 对象，第一个 Italic 项的 Inlines 集合也是如此。第二个 Bold 项的 Inlines 集合包含一个 Italic 对象，其 Inlines 集合包含一个 Run 对象。

在 TextBlock 中使用 Bold 和 Italic 清楚地表明，XAML 的语法是基于支持这些元素的类和属性的。如果 Bold 没有 Inlines 集合，就不可能在 Bold 标记中嵌套 Italic 标记。

这是一个更详尽的 TextBlock，展示了更多格式功能：

```
Project: TextFormatting | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Width="400"
    FontSize="24"
    TextWrapping="Wrap"
    HorizontalAlignment="Center"
    VerticalAlignment="Center">
Here is text in a
<Run FontFamily="Times New Roman">Times New Roman</Run> font,
as well as text in a
<Run FontSize="36">36-pixel</Run> height.
<LineBreak />
<LineBreak />
Here is some <Bold>Bold</Bold> and here is some
<Italic>Italic</Italic> and here is some
<Underline>Underline</Underline> and here is some
<Bold><Italic><Underline>bold italic underline and
<Span FontSize="36">bigger and</Span> as well</Span>
</Underline></Italic></Bold>.
</TextBlock>
</Grid>
```

TextBlock 被赋予了明确的 400 像素宽度，以防止其过宽。单个 Run 元素始终可以用于格式化文本片段，如本段前几行所示，但如果你想要嵌套格式化——尤其是与快捷方式类配合使用时——你会想要切换到 Span 及其快捷方式派生类：

这里是 Times New Roman 字体的文本，还有 36 像素高度的文本。

这里有一些 **粗体** 和一些 *斜体* 以及一些下划线和一些 **粗体斜体下划线** 以及 ***更大*** 和 *红色* 文本。

如你所见，LineBreak 元素可以任意换行。理论上，InlineUIContainer 类允许你在文本中嵌入任何 UIElement（例如 Image 元素），但它未被实现。尝试使用它，你将收到错误“Value does not fall within the expected range.”。

## 共享画笔（和其他资源）

假设页面上有多个 TextBlock 元素，你希望其中几个使用相同的画笔。如果是 SolidColorBrush，重复的标记还不算太糟糕。但是，如果是 LinearGradientBrush，情况就会变得混乱。LinearGradientBrush 至少需要六个标签，所有这些重复的标记都会变得非常痛苦，特别是当需要更改某些内容时。

Windows 运行时具有一个名为“XAML 资源”的功能，允许你在多个元素之间共享对象。共享画笔是 XAML 资源的一个常见应用，但最常见的是定义和共享样式。

XAML 资源存储在 ResourceDictionary 中，这是一个键和值类型均为 object 的字典。不过，键通常是字符串。FrameworkElement 和 Application 都定义了名为 Resources 的 ResourceDictionary 类型属性。

SharedBrush 项目展示了在页面上多个元素之间共享 LinearGradientBrush（以及其他一些对象）的典型方法。在 XAML 文件顶部附近，我为该页面的资源集合定义了一个 Resources 属性元素：

Project: SharedBrush | File: BlankPage.xaml (excerpt)

```
<Page ... >
<Page.Resources>
<x:String x:Key="appName">Shared Brush App</x:String>
<LinearGradientBrush x:Key="rainbowBrush">
    <GradientStop Offset="0" Color="Red" />
    <GradientStop Offset="0.17" Color="Orange" />
    <GradientStop Offset="0.33" Color="Yellow" />
    <GradientStop Offset="0.5" Color="Green" />
    <GradientStop Offset="0.67" Color="Blue" />
    <GradientStop Offset="0.83" Color="Indigo" />
    <GradientStop Offset="1" Color="Violet" />
</LinearGradientBrush>
<FontFamily x:Key="fontFamily">Times New Roman</FontFamily>
<x:Double x:Key="fontSize">96</x:Double>
</Page.Resources>
</Page>
```

通常，XAML 文件顶部附近的资源定义被称为“资源部分”。这个特定的 Resources 字典初始化了四个不同类型的项：String、LinearGradientBrush、FontFamily 和 Double。请注意 String 和 Double 上的 ‘x’ 前缀。当然，这些是 .NET 原始类型，但它们不是 Windows 运行时类型，因此不在默认 XAML 命名空间中。x:Boolean 和 x:Int32 类型也可用。

还要注意，这些对象中的每一个都有一个 x:Key 属性。x:Key 属性仅在 Resources 字典中有效。顾名思义，x:Key 属性是字典中该项的键。

在 XAML 文件的主体中，元素通过在一种称为 XAML 标记扩展的特殊标记中使用此键来引用资源。

XAML 标记扩展只有几个，你总能通过花括号识别它们。引用资源的标记扩展由关键字 StaticResource 和键名组成。事实上，你已经多次见过 StaticResource 标记扩展：它为标准 Grid 提供背景画笔。此 XAML 文件的其余部分使用 StaticResource 来获取 Resources 字典中定义的项：

Project: SharedBrush | File: BlankPage.xaml (excerpt)

```
<Page >
...
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Text="{StaticResource appName}"
FontSize="48"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
<TextBlock Text="Top Text"
Foreground="{StaticResource rainbowBrush}"
FontFamily="{StaticResource fontFamily}"
FontSize="{StaticResource fontSize}"
HorizontalAlignment="Center" />
VerticalAlignment="Top" />
```





```
<TextBlock Text="Left Text"
           Foreground="{StaticResource rainbowBrush}"
           FontFamily="{StaticResource fontFamily}"
           FontSize="{StaticResource fontSize}"
           HorizontalAlignment="Left"
           VerticalAlignment="Center" />
```

```
<TextBlock Text="Right Text"
           Foreground="{StaticResource rainbowBrush}"
           FontFamily="{StaticResource fontFamily}"
           FontSize="{StaticResource fontSize}"
           HorizontalAlignment="Right"
           VerticalAlignment="Center" />
```

```
<TextBlock Text="Bottom Text"
           Foreground="{StaticResource rainbowBrush}"
           FontFamily="{StaticResource fontFamily}"
           FontSize="{StaticResource fontSize}"
           HorizontalAlignment="Center"
           VerticalAlignment="Bottom" />
```

```
</Grid>
</Page>
```

结果如下

![](img/9d61d99743d35bdf4f16b955a5508be2_55_0.png)

几点说明：

在四个 TextBlock 元素中引用相同的三个资源，这迫切需要一种更高效的方法，即样式，我将在本章后面讨论。

资源必须在 XAML 文件中按词法顺序在其使用之前定义。这就是为什么 Resources 字典通常位于 XAML 文件的顶部，并且最方便地定义在根元素上的原因。

但是，每个 FrameworkElement 后代都可以支持 Resources 字典，因此您可以将它们放在可视化树中更靠下的位置。任何 Resources 字典中的键必须是唯一的，但您可以在其他 Resources 字典中使用重复键。当 XAML 解析器遇到 StaticResource 标记扩展时，它会开始向上搜索可视化树，查找具有匹配键的 Resources 字典，并使用它遇到的第一个字典。您可以有效地使用更本地字典中的值来覆盖 Resources 键的值。

如果 XAML 解析器无法通过向上搜索可视化树来找到匹配的键，它会检查 Application 对象中的 Resources 字典。App.xaml 文件是定义整个应用程序中使用的资源的理想位置。要在多个应用程序中使用一组资源，您可以在具有 ResourceDictionary 根元素的单独 XAML 文件中定义它们。将该文件包含在项目中，在 App.xaml 文件中引用它，然后您就可以使用该字典中的项了。

事实上，在 Metro 风格应用程序的标准 Visual Studio 项目中，已经为您提供了一个示例。Common 文件夹包含一个名为 StandardStyles.xaml 的文件，其根元素为 ResourceDictionary：

```xml
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    ...
</ResourceDictionary>
```

此文件在标准 App.xaml 文件中被引用。事实上，引用此资源集几乎是标准 App.xaml 文件所做的全部工作：

```xml
<Application
    x:Class="SharedBrush.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:SharedBrush">
    <Application.Resources>
    <ResourceDictionary>
    <ResourceDictionary.MergedDictionaries>
    <ResourceDictionary Source="Common/StandardStyles.xaml"/>
    </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
    </Application.Resources>
</Application>
```

您可以通过在 MergedDictionaries 集合中插入其他 ResourceDictionary 标记来包含您自己的资源集。或者，您可以直接将自己的资源包含在 App 对象的 Resources 字典中。

您也可以从代码中引用 Resources 字典。在 InitializeComponent 调用之后，您可以使用索引器从字典中检索一项：

```
FontFamily fntfam = this.Resources["FontFamily"] as FontFamily;
```

现在试试这个：在 BlankPage.xaml 文件中注释掉 "fontFamily" 条目，但在 InitializeComponent 调用之前，将该项添加到 BlankPage 构造函数的字典中。

```
this.Resources.Add("FontFamily", new FontFamily("Times New Roman"));
```

当 XAML 文件由 InitializeComponent 解析时，此对象将在此 XAML 文件中可用。

就本文撰写时而言，ResourceDictionary 类未定义用于向上搜索可视化树中祖先类字典的公共方法。如果您需要类似的功能来在代码中搜索资源，您可以轻松地自己编写，方法是使用 FrameworkElement 定义的 Parent 属性或 Windows.UI.Xaml.Media 命名空间中定义的 VisualTreeHelper 类来“攀爬可视化树”。应用程序的 Application 对象可从静态 Application.Current 属性获取。

预定义资源（例如 Grid 引用的 ApplicationPageBackgroundBrush）似乎无法以编程方式枚举。它们也没有文档记录。但是，在 Visual Studio 中，您可以单击 BlankPage.xaml 文件中的 Grid，并在 Visual Studio 右下角的“属性”视图中查看可用的 Background 画笔标识符，从而查看预定义画笔列表。

在 ApplicationPageBackgroundBrush 之后，下一个最重要的预定义资源标识符是 ApplicationTextBrush，在浅色主题下为黑色，在深色主题下为白色。如果您需要一种颜色以便与背景正确对比（如我稍后将说明），这就是它。ControlHighlightBrush 也很方便，可用于与背景和前景都形成对比的色彩点缀。

## 资源是共享的

资源对象是否真的在引用它们的元素之间共享？还是为每个 StaticResource 引用创建单独的实例？

尝试在 SharedBrush.xaml.cs 文件的 InitializeComponent 调用之后插入以下代码：

```
TextBlock txtblk = (this.Content as Grid).Children[1] as TextBlock;
LinearGradientBrush brush = txtblk.Foreground as LinearGradientBrush;
brush.StartPoint = new Point(0, 1);
brush.EndPoint = new Point(0, 0);
```

此代码引用 Grid Children 集合中第二个 TextBlock 的 LinearGradientBrush，并更改其 StartPoint 和 EndPoint 属性。请看，所有引用该 LinearGradientBrush 的 TextBlock 元素都受到影响：

![](img/9d61d99743d35bdf4f16b955a5508be2_58_0.png)

结论：资源是共享的。

也很容易验证，即使资源未被任何元素引用，它仍然会被实例化。

## 矢量图形简介

如您所见，在 Metro 风格应用程序中显示文本和位图涉及创建 TextBlock 和 Image 类型的对象并将它们附加到可视化树。在应用程序级别，至少没有“绘制”或“绘画”的概念。在 Windows Runtime 内部，TextBlock 和 Image 元素正在自行呈现。

同样，如果您希望显示一些矢量图形——线条、曲线和填充区域——您不是通过调用 DrawLine 和 DrawBezier 等方法来实现的。这些方法不存在！相反，您创建 Line、Polyline、Polygon 和 Path 类型的元素。这些类派生自 Shape 类（其本身派生自 FrameworkElement），全部位于 Windows.UI.Xaml.Shapes 命名空间中，该命名空间有时被称为 Shapes 库。

对矢量图形的深入探索将在未来的章节中等待我们。目前，让我们只考察 Shapes 库中两个最强大的成员：Polyline 和 Path。

Polyline 渲染一组连接的直线，但它的真正目的是绘制复杂曲线。您只需保持各条线段较短并提供大量线段即可。不要犹豫，给 Polyline 提供成千上万条线段。这就是它存在的目的。

让我们使用 Polyline 绘制阿基米德螺旋线。Spiral 程序的 XAML 文件实例化了 Polyline 对象，但不包括定义图形的点：




```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Polyline Name="polyline"
        Stroke="{StaticResource ApplicationTextBrush}"
        StrokeThickness="3"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
</Grid>
```

Stroke 属性（继承自 Shape）是用于绘制实际线条的画笔。通常，这是一个 SolidColorBrush，但你很快就会看到它不一定非得是。我使用了 StaticResource 与预定义标识符，该标识符在深色主题下提供白色画笔，在浅色主题下提供黑色画笔。StrokeThickness（同样继承自 Shape）是线条的宽度（以像素为单位），你之前已经见过 HorizontalAlignment 和 VerticalAlignment 了。

为一段矢量图形指定 HorizontalAlignment 和 VerticalAlignment 可能看起来有点奇怪，因此有必要做一点解释。

二维矢量图形涉及在笛卡尔坐标系中使用 (X, Y) 形式的坐标点，其中 X 是水平轴上的位置，Y 是垂直轴上的位置。Windows Runtime 中的矢量图形使用通常与窗口环境相关联的坐标约定：X 值向右增加（如常），但 Y 值向下增加（这与数学惯例相反）。

当仅使用 X 和 Y 的正值时，原点——即点 (0, 0)——是图形图形的左上角。

负坐标可用于指示原点左侧或上方的点。但是，当 Windows Runtime 为布局目的计算矢量图形对象的尺寸时，这些负坐标会被忽略。例如，假设你绘制一条折线，其点的 X 坐标范围从 -100 到 300，Y 坐标范围从 -200 到 400。这意味着该折线的宽度为 400 像素，高度为 600 像素，这当然是事实。但就布局和对齐而言，该折线被视为宽 300 像素、高 400 像素。

为了使矢量图形图形在 Windows Runtime 布局系统中以可预测的方式处理，所需要的只是将点 (0, 0) 视为左上角。就布局而言，最大正 X 坐标成为元素的宽度，最大正 Y 坐标成为元素的高度。

要指定坐标点，Windows.Foundation 命名空间包含一个 Point 结构，它具有名为 X 和 Y 的两个 double 类型属性。此外，Windows.UI.Xaml.Media 命名空间包含一个 PointCollection，它是 Point 对象的集合。

Polyline 自身定义的唯一属性是类型为 PointCollection 的 Points 属性。点集合可以在 XAML 中分配给 Points 属性，但对于算法计算的非常多的点，代码是理想的。在 Spiral 类的构造函数中，一个 for 循环从 0 度到 3600 度，实际上是围绕圆圈旋转 10 次：

Project: Spiral | File: BlankPage.xaml.cs (excerpt)

```csharp
public BlankPage()
{
    this.InitializeComponent();

    for (int angle = 0; angle < 3600; angle++)
    {
        double radians = Math.PI * angle / 180;
        double radius = angle / 10;
        double x = 360 + radius * Math.Sin(radians);
        double y = 360 + radius * Math.Cos(radians);
        polyline.Points.Add(new Point(x, y));
    }
}
```

radians 变量将度数转换为弧度以供 .NET 三角函数使用，而 radius 根据角度计算范围从 0 到 360，这意味着最大半径将为 360 像素。Math.Sin 和 Math.Cos 静态方法返回的值乘以 radius，这意味着这些乘积将在 -360 到 360 像素之间。

为了将此图形移位，使所有像素相对于左上角原点都具有正值，360 被加到两个乘积中。因此，螺旋以点 (360, 360) 为中心，在所有方向上延伸不超过 360 像素。

循环通过实例化一个 Point 值并将其添加到 Polyline 的 Points 集合中来结束。如下所示：

![](img/9d61d99743d35bdf4f16b955a5508be2_60_0.png)

如果没有 HorizontalAlignment 和 VerticalAlignment 设置，该图形将对齐到页面的左上角。如果从计算中也移除了螺旋中心的调整，则中心将位于页面的左上角，且图形的 ¼ 将不可见。如果保持 HorizontalAlignment 和 VerticalAlignment 设置为 Center 但移除了螺旋中心的调整，你将看到图形的定位方式是右下角象限居中。

螺旋几乎填满了屏幕，但这仅是因为我用于这些图像的屏幕高度为 768 像素。如果我们想确保无论屏幕大小如何，螺旋都能填满屏幕，该怎么办？

一种解决方案是将计算螺旋坐标所用的数字直接基于屏幕的像素大小。你将在第 3 章“Basic Event Handling”中看到如何做到这一点。

另一种解决方案需要注意到 Shape 类定义了一个名为 Stretch 的属性，你使用它的方式与使用 Image 的 Stretch 属性完全相同。默认情况下，Polyline 的 Stretch 属性是枚举成员 Stretch.None，这意味着不拉伸，但你可以将其设置为 Uniform，以便图形在填充容器的同时保持其宽高比。

StretchedSpiral 项目演示了这一点。XAML 文件还设置了更大的描边宽度：

Project: StretchedSpiral\ File: BlankPage.xaml (excerpt)

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Polyline Name="polyLine"
              Stroke="{StaticResource ApplicationTextBrush}"
              StrokeThickness="6"
              Stretch="Uniform" />
</Grid>
```

代码隐藏文件使用任意坐标计算螺旋的坐标，在此我选择了半径为 1000：

Project: StretchedSpiral\ File: BlankPage.xaml.cs (excerpt)

```csharp
public BlankPage()
{
    this.InitializeComponent();

    for (int angle = 0; angle < 3600; angle++)
    {
        double radians = Math.PI * angle / 180;
        double radius = angle / 3.6;
        double x = 1000 + radius * Math.Sin(radians);
        double y = 1000 - radius * Math.Cos(radians);
        polyLine.Points.Add(new Point(x, y));
    }
}
```

你可能还会注意到，我在 y 计算中将加号改为了减号，以便螺旋在顶部而不是底部结束。切换到浅色主题演示了将 ApplicationTextBrush 用于 Stroke 颜色的便利性：

![](img/9d61d99743d35bdf4f16b955a5508be2_62_0.png)

尝试将 Stretch 属性设置为 Fill，看看这个圆形螺旋如何被扭曲成椭圆螺旋。

你会回忆起 LinearGradientBrush 如何适应其应用到的任何元素的大小。在将该画笔与矢量图形一起使用时也是如此。让我们改为尝试 ImageBrush，它是从位图创建的画笔。

ImageBrushedSpiral 的代码隐藏文件与 StretchedSpiral 相同。XAML 文件大幅加宽了描边并实例化了一个 ImageBrush：

Project: ImageBrushedSpiral | File: BlankPage.xaml (excerpt)

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Polyline Name="polyline"
        StrokeThickness="25"
        Stretch="Uniform">
        <Polyline.Stroke>
            <ImageBrush ImageSource="http://www.charlespetzold.com/pw6/PetzoldJersey.jpg"
                Stretch="UniformToFill"
                AlignmentX="Top" />
        </Polyline.Stroke>
    </Polyline>
</Grid>
```

ImageBrush 的 ImageSource 属性的类型为 ImageSource，就像 Image 的 Source 属性一样。在 XAML 中，你可以直接将其设置为 URL。ImageBrush 有其自己的 Stretch 属性，默认值为 Fill。这意味着位图会被拉伸以填充区域而不考虑宽高比。对于我使用的图像，这会让我看起来很胖，因此我切换到了 UniformToFill，它在填充区域的同时保持图像的宽高比。这样做需要裁剪图像的一部分。使用 AlignmentX 和 AlignmentY 属性来指示位图应如何与图形图形对齐，并因此确定图像应在哪里裁剪。对于此位图，我更喜欢裁剪底部而不是我的头部：



![](img/9d61d99743d35bdf4f16b955a5508be2_63_0.png)

请注意，图像的对齐似乎基于螺旋的几何线，而不是渲染宽度为 25 像素的线。这会导致顶部、左侧和右侧的区域被切掉。可以使用 ImageBrush 的 Transform 属性来修复此问题，但对于本章来说，这有点过于高级了。

你可能已经注意到 ImageBrush 派生自 TileBrush。这种继承关系可能暗示你可以水平和垂直重复位图图像来平铺表面，但 Windows 运行时不支持这样做。

任何可以用参数公式定义的曲线，都可以使用 Polyline 来渲染。但是，如果你需要的复杂曲线是圆弧（即椭圆周长上的曲线）、三次贝塞尔样条线（标准类型）或二次贝塞尔样条线（只有一个控制点），则不需要使用 Polyline。Path 元素支持所有这些曲线。

Path 自身只定义一个名为 Data 的属性，类型为 Geometry，这是在 Windows.UI.Xaml.Media 中定义的类。在 Windows 运行时，Geometry 及相关类表示纯解析几何。Geometry 对象使用坐标点定义线条和曲线，而 Path 使用特定的描边画笔和粗细来渲染这些线条。

最强大且灵活的 Geometry 派生类是 PathGeometry。PathGeometry 的内容属性名为 Figures，它是 PathFigure 对象的集合。每个 PathFigure 是一系列连接的直线和曲线。PathFigure 的内容属性是 Segments，它是 PathSegment 对象的集合。PathSegment 是 LineSegment、PolyLineSegment、BezierSegment、PolyBezierSegment、QuadraticBezierSegment、PolyQuadraticBezierSegment 和 ArcSegment 的父类。

让我们使用 Path 和 PathGeometry 来显示单词 HELLO：

```
Project HelloVectorGraphics | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Path Stroke="Red"
    StrokeThickness="12pt"
    StrokeLineJoin="Round"
    HorizontalAlignment="Center"
    VerticalAlignment="Center">
    <Path.Data>
        <PathGeometry>
            <PathFigure>
                <!-- H -->
                <PathFigure StartPoint="0 0">
                    <LineSegment Points="0 100" />
                </PathFigure>
                <PathFigure StartPoint="0 50">
                    <LineSegment Points="50 50" />
                </PathFigure>
                <PathFigure StartPoint="50 0">
                    <LineSegment Points="50 100" />
                </PathFigure>
                <!-- E -->
                <PathFigure StartPoint="125 0">
                    <BezierSegment Point1="160 -10" Point2="60 60" Point3="125 50" />
                    <BezierSegment Point1="60 40" Point2="60 110" Point3="125 100" />
                </PathFigure>
                <!-- L -->
                <PathFigure StartPoint="150 0">
                    <LineSegment Points="150 100" />
                    <LineSegment Points="200 100" />
                </PathFigure>
                <!-- L -->
                <PathFigure StartPoint="225 0">
                    <LineSegment Points="225 0" />
                    <LineSegment Points="275 100" />
                </PathFigure>
                <!-- O -->
                <PathFigure StartPoint="300 50">
                    <ArcSegment Size="25 50" Point="300 49.9" IsLargeArc="True" />
                </PathFigure>
            </PathGeometry>
        </Path.Data>
    </Path>
</Grid>
```

每个字母是一个或多个 PathFigure 对象，它们始终为一系列连接的线条指定一个起点。PathSegment 派生类从该点继续图形。例如，要绘制“E”，BezierSegment 指定两个控制点和一个终点。下一个 BezierSegment 则从前一段的终点继续。（在 ArcSegment 中，圆弧的终点不能与起点相同，否则将不会绘制任何内容。这就是为什么它设置为差 1/100 像素。）

结果表明，一对贝塞尔样条线或许不是渲染大写 E 的最佳方式：

![](img/9d61d99743d35bdf4f16b955a5508be2_65_0.png)

尝试将 Path 的 Stretch 属性设置为 Fill，来实现“真的很大的 hello”：

![](img/9d61d99743d35bdf4f16b955a5508be2_65_1.png)

当然，你可以在代码中组装 PathFigure 和 PathSegment 对象，但让我向你展示在 XAML 中实现这一点的更简单方法。有一种名为 Path Markup Syntax 的语法，它由单个字母、坐标点、偶尔的尺寸以及几个布尔值组成，可以大幅减少标记量。HelloVectorGraphicsPath 项目创建的图形与 HelloVectorGraphics 相同：

Project: HelloVectorGraphicsPath | File: BlankPage.xaml (excerpt)

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Path Stroke="Red"
          StrokeThickness="12"
          StrokeLineJoin="Round"
    HorizontalAlignment="Center"
    VerticalAlignment="Center"
    Data="M 0 0 L 100 M 0 50 L 50 0 50 100
    M 125 L 0 C 60 100, 60 60, 125 50, 60 40, 60 110, 125 100
    M 125 L 125 100, 200 100
    M 225 L 0 225 100, 275 100
    M 300 50 A 25 50 0 1 0 300 49.9" />
</Grid>
```

Data 属性现在是一个大字符串，但我已将其分为五行，分别对应五个字母。M 代码是“移动”，后跟 x 和 y 坐标点。L 是一条线（或者更准确地说是一条多段线），后跟一个或多个点；C 是三次贝塞尔曲线，后跟控制点和一个终点，但可以包含多个；A 是圆弧。圆弧是其中最复杂的：前两个数字表示椭圆的水平半径和垂直半径，该椭圆按下一个参数给出的角度旋转。随后是 IsLargeArc 属性和扫描方向的两个标志，然后是终点。

使用 Path Markup Syntax 定义复杂几何图形，是只能在 XAML 中完成的事情的一个示例。执行此转换的任何类在 Windows 运行时都未公开公开。它仅可供 XAML 解析器使用。要在代码中将 Path Markup Syntax 字符串转换为 Geometry，需要某种方法将 XAML 转换为代码中的对象。

幸运的是，这样的东西是可用的。它是 Windows.UI.Xaml.Markup 命名空间中名为 XamlReader.Load 的静态方法。向它传递一个 XAML 字符串，即可获得一个根元素的实例，树中的所有其他部分都已实例化并组装。XamlReader.Load 有一些限制——例如，它解析的 XAML 不能引用外部代码中的事件处理程序——但它是一个非常强大的设施。在第 7 章“构建应用程序”中，我将向你展示一个名为 XamlCruncher 的工具的源代码，该工具允许你交互式地尝试 XAML。

同时，这里有一个完全在代码中创建的、使用 Path Markup Syntax 的 Path：

```
Project: PathMarkupSyntaxCode | File: BlankPage.xaml.cs
using Windows.UI; // for Colors
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Markup; // for XamlReader
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Shapes; // for Path

namespace PathMarkupSyntaxCode
{
    public sealed partial class BlankPage : Page
    {
        public BlankPage()
        {
            this.InitializeComponent();

            Path path = new Path
            {
                Stroke = new SolidColorBrush(Colors.Red),
                StrokeThickness = 22,
                StrokeLineJoin = PenLineJoin.Round,
                HorizontalAlignment = HorizontalAlignment.Center,
                VerticalAlignment = VerticalAlignment.Center,
                Data = PathMarkupToGeometry(
                    "M 0 0 C 100 0 50 50 L 50 50 L 0 50 100 " +
                    "M 125 0 C 60 -100, 60 60, 125 50, 60 40, 60 110, 125 100 " +
                    "M 150 0 L 150 100, 200 100 " +
                    "M 225 0 L 225 100, 275 100 " +
                    "M 300 50 A 25 50 0 1 0 300 49.9");
            };
            (this.Content as Grid).Children.Add(path);
        }
    }
}

Geometry PathMarkupToGeometry(string pathMarkup)
{
    string xaml =
        "<Path " +
        "xmlns='http://schemas.microsoft.com/winfx/2006/xaml/presentation'>" +
        "<Path.Data>" + pathMarkup + "</Path.Data></Path>";

    Path path = XamlReader.Load(xaml) as Path;

    // Detach the PathGeometry from the Path
    Geometry geometry = path.Data;
    path.Data = null;
    return geometry;
}
```

在代码中使用 Path 类时要小心：Visual Studio 生成的 BlankPage.xaml.cs 文件不包含 Path 所在的 Windows.UI.Xaml.Shape 的 using 指令，但包含 System.IO 的 using 指令，后者有一个非常不同的 Path 类，用于处理文件和目录。

这个神奇的方法位于底部。它组装了一小段合法的 XAML，以 Path 作为根元素，并使用属性元素语法来封装 Path Markup Syntax 字符串。请注意，XAML 必须包含标准的 XML 命名空间声明。如果 XamlReader.Load 没有遇到任何错误，它将返回一个 Data 属性设置为 PathGeometry 的 Path。但是，除非将其从此 Path 断开连接，否则不能将此 PathGeometry 用于另一个 Path，这需要将返回的 Path 的 Data 属性设置为 null。

## 样式

你已经了解如何将画笔定义为资源并在元素之间共享。资源最常见的用途是定义样式，即 Style 类的实例。样式基本上是一组可以在多个元素之间共享的属性定义。样式的使用不


不仅减少了重复的标记，还允许更轻松的全局更改。

在本次讨论之后，Visual Studio 项目 Common 文件夹中包含的 StandardStyles.xaml 文件的大部分内容都将可以理解，但 ControlTemplate 标签内的大部分内容除外。这将在后面的章节中介绍。

SharedBrushWithStyle 项目与 SharedBrush 项目非常相似，只是它使用 Style 来整合多个属性。以下是带有底部 Style 的新 Resources 部分：

项目：SharedBrushWithStyle | 文件：BlankPage.xaml（摘录）

```xml
<Page.Resources>
<x:String x:Key="appName">Shared Brush with Style</x:String>
<LinearGradientBrush x:Key="rainbowBrush">
<GradientStop Offset="0" Color="Red" />
<GradientStop Offset="0.17" Color="Orange" />
<GradientStop Offset="0.33" Color="Yellow" />
<GradientStop Offset="0.5" Color="Green" />
<GradientStop Offset="0.67" Color="Blue" />
<GradientStop Offset="0.83" Color="Indigo" />
<GradientStop Offset="1" Color="Violet" />
</LinearGradientBrush>
<Style x:Key="rainbowStyle" TargetType="TextBlock">
<Setter Property="FontFamily" Value="Times New Roman" />
<Setter Property="FontSize" Value="96" />
<Setter Property="Foreground" Value="{StaticResource rainbowBrush}" />
</Style>
</Page.Resources>
```

与所有资源一样，Style 的开始标记包含 x:Key 属性。Style 还需要 TargetType 属性，指示 FrameworkElement 或从 FrameworkElement 派生的类。样式只能应用于 FrameworkElement 派生类。

Style 的主体包含一组 Setter 标记，每个标记都指定 Property 和 Value 属性。请注意，最后一个 Setter 的 Value 属性设置为先前定义的 LinearGradientBrush 的 StaticResource。要使此资源正常工作，此特定 Style 必须在 XAML 文件中定义在画笔之后，尽管它可以位于可视化树更深处的不同 Resources 部分中。

与其他资源一样，元素通过在其 Style 属性上使用 StaticResource 标记扩展来引用样式：

项目：SharedBrushWithStyle | 文件：BlankPage.xaml（摘录）

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Text="{StaticResource appName}"
FontSize="48"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
<TextBlock Text="Top Text"
Style="{StaticResource rainbowStyle}"
HorizontalAlignment="Center"
VerticalAlignment="Top" />
<TextBlock Text="Left Text"
Style="{StaticResource rainbowStyle}"
HorizontalAlignment="Left"
VerticalAlignment="Center" />
<TextBlock Text="Right Text"
Style="{StaticResource rainbowStyle}"
HorizontalAlignment="Right"
VerticalAlignment="Center" />
<TextBlock Text="Bottom Text"
Style="{StaticResource rainbowStyle}"
HorizontalAlignment="Center"
VerticalAlignment="Bottom" />
</Grid>
```

除了应用程序名称外，视觉效果与 SharedBrush 程序相同。

对于此特定样式，还有一种替代方法来包含 LinearGradientBrush。正如你可以在元素上使用属性元素语法来定义具有复杂标记的对象一样，你可以在 Setter 类的 Value 属性上使用属性元素语法：

```xml
<Style x:Key="rainbowStyle" TargetType="TextBlock">
<Setter Property="FontFamily" Value="Times New Roman" />
<Setter Property="FontSize" Value="96" />
<Setter Property="Foreground">
<Setter.Value>
<LinearGradientBrush>
<GradientStop Offset="0" Color="Red" />
<GradientStop Offset="0.17" Color="Orange" />
<GradientStop Offset="0.33" Color="Yellow" />
<GradientStop Offset="0.5" Color="Green" />
<GradientStop Offset="0.67" Color="Blue" />
<GradientStop Offset="0.83" Color="Indigo" />
<GradientStop Offset="1" Color="Violet" />
</LinearGradientBrush>
</Setter.Value>
</Setter>
</Style>
```

我知道乍一看有点奇怪，但在样式中定义画笔非常常见。请注意，此处的 LinearGradientBrush 没有自己的 x:Key。只有在 Resources 集合的根级别定义的项目才能具有 x:Key 属性。

你可以在代码中定义样式，例如：

```csharp
Style style = new Style(typeof(TextBlock));
style.Setters.Add(new Setter(TextBlock.FontSizeProperty, 96));
style.Setters.Add(new Setter(TextBlock.FontFamilyProperty,
new FontFamily("Times New Roman")));
```

然后，你可以在 InitializeComponent 调用之前将此添加到 Page 的 Resources 集合中，以便 XAML 文件中定义的 TextBlock 元素可以使用它。或者，你可以将此 Style 对象直接分配给 TextBlock 的 Style 属性。然而，这并不常见，因为代码提供了其他解决方案来在多个不同元素上定义相同的属性，即 for 或 foreach 循环。

请仔细注意 Setter 构造函数的第一个参数。它定义为 DependencyProperty，你指定的是样式目标类定义的（或继承的）静态依赖属性。这是依赖属性如何允许类的属性独立于该类的特定实例进行指定的绝佳示例。

代码还清楚地说明，样式所针对的属性只能是依赖属性。我之前提到过，依赖属性对属性设置方式施加了层次结构。例如，假设你在本程序中有以下标记：

```xml
<TextBlock Text="Top Text"
           Style="{StaticResource rainbowStyle}"
           FontSize="24"
           HorizontalAlignment="Center"
           VerticalAlignment="Top" />
```

样式定义了 FontSize 值，但 FontSize 属性也在 TextBlock 上本地设置。正如你所希望和期望的那样，本地设置优先于样式设置，两者都优先于通过可视化树传播的 FontSize 值。

一旦 Style 对象设置到元素的 Style 属性，该样式就无法再更改。你可以稍后将不同的 Style 对象设置到元素，并可以更改样式引用的对象（例如画笔）的属性，但不能设置或移除 Setter 对象或更改其 Value 属性。

样式可以通过名为 BasedOn 的样式属性从其他样式继承属性设置，该属性通常设置为引用先前定义的样式定义的 StaticResource 标记扩展：

```xml
<Style x:Key="baseTextBlockStyle" TargetType="TextBlock">
    <Setter Property="FontFamily" Value="Times New Roman" />
    <Setter Property="FontSize" Value="24" />
</Style>

<Style x:Key="gradientStyle" TargetType="TextBlock"
       BasedOn="{StaticResource baseTextBlockStyle}">
    <Setter Property="FontSize" Value="96" />
    <Setter Property="Foreground">
        <Setter.Value>
            <LinearGradientBrush>
                <GradientStop Offset="0" Color="Red" />
                <GradientStop Offset="1" Color="Blue" />
            </LinearGradientBrush>
        </Setter.Value>
    </Setter>
</Style>
```

键为 "gradientStyle" 的样式基于先前的键为 "baseTextBlockStyle" 的样式，这意味着它继承 FontFamily 设置，重写 FontSize 设置，并定义新的 Foreground 设置。

以下是另一个示例：

```xml
<Style x:Key="centeredStyle" TargetType="FrameworkElement">
    <Setter Property="HorizontalAlignment" Value="Center" />
    <Setter Property="VerticalAlignment" Value="Center" />
</Style>

<Style x:Key="rainbowStyle" TargetType="TextBlock"
      BasedOn="{StaticResource centeredStyle}">
    <Setter Property="FontSize" Value="96" />
    <Setter Property="Foreground">
        <Setter.Value>
            <LinearGradientBrush>
                <GradientStop Offset="0.0" Color="Red" />
                <GradientStop Offset="1" Color="Blue" />
            </LinearGradientBrush>
        </Setter.Value>
    </Setter>
</Style>
```

在这种情况下，第一个样式的 TargetType 为 FrameworkElement，这意味着它只能包含 FrameworkElement 定义或由 FrameworkElement 继承的属性。你仍然可以将此属性用于 TextBlock，因为 TextBlock 派生自 FrameworkElement。第二个样式基于 "centeredStyle"，但 TargetType 为 TextBlock，这意味着它还可以包含特定于 TextBlock 的属性设置。TargetType 必须与 BasedOn 类型相同或从 BasedOn 类型派生。

尽管我之前说过资源需要键，但样式实际上是这条规则的唯一例外。没有 x:Key 的样式是一种非常特殊的情况，称为隐式样式。ImplicitStyle 项目的 Resources 部分有一个示例：

项目：ImplicitStyle 文件：BlankPage.xaml（摘录）

```xml
<Page.Resources>
    <x:String x:Key="appName">Implicit Style App</x:String>

    <Style TargetType="TextBlock">
        <Setter Property="FontFamily" Value="Times New Roman" />
        <Setter Property="FontSize" Value="96" />
        <Setter Property="Foreground">
            <Setter.Value>
                <LinearGradientBrush>
                    <GradientStop Offset="0" Color="Red" />
                    <GradientStop Offset="0.17" Color="Orange" />
                    <GradientStop Offset="0.33" Color="Yellow" />
                    <GradientStop Offset="0.5" Color="Green" />
                    <GradientStop Offset="0.67" Color="Blue" />
                </LinearGradientBrush>
            </Setter.Value>
        </Setter>
    </Style>
```




<GradientStop Offset="0.63" Color="Indigo" />
<LinearGradientStop Offset="1" Color="Violet" />
</LinearGradientBrush>
</Setter.Value>
</Setter>
</Style>
</Page.Resources>

实际上在幕后创建了一个键。它是 RuntimeType 类型的对象（不是公共类型），指示 TextBlock 类型。

隐式样式非常强大。可视化树中更下方的任何未设置 Style 属性的 TextBlock 都会改为获取隐式样式。如果你有一个页面全是 TextBlock 元素，并且突然决定让它们全部以相同方式设置样式，隐式样式会让这变得非常容易。请注意，这些 TextBlock 元素都没有设置其 Style 属性：

```
Project: ImplicitStyle | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Text="{StaticResource AppName}"
        FontFamily="Portable User Interface"
        FontSize="48"
        Foreground="{StaticResource ApplicationTextBrush}"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
    <TextBlock Text="Top Text"
        HorizontalAlignment="Center"
        VerticalAlignment="Top" />
    <TextBlock Text="Left Text"
        HorizontalAlignment="Left"
        VerticalAlignment="Center" />
    <TextBlock Text="Right Text"
        HorizontalAlignment="Right"
        VerticalAlignment="Center" />
    <TextBlock Text="Bottom Text"
        HorizontalAlignment="Center"
        VerticalAlignment="Bottom" />
</Grid>
```

虽然我显然本意是让隐式样式应用于页面上大多数 TextBlock 元素，但我不希望它应用于第一个（位于中心）元素。如果你希望页面上的某些元素不带有此隐式样式，必须为这些元素提供显式样式，或提供覆盖 Style 对象中包含属性的本地设置，或将 Style 属性设置为 null。（我将稍后在 XAML 中向你展示如何操作。）在此示例中，我通过为第一个 TextBlock 提供默认 FontFamily 名称、显式 FontSize 以及基于预定义资源的 Foreground 来覆盖了隐式样式。

你不能从隐式样式派生样式。但是，隐式样式可以基于非隐式样式。只需提供 TargetType 和 BasedOn 属性并省略 x:Key。

隐式样式非常强大，但请记住：能力越大，责任越大……你懂的。在大型应用程序中，样式可以定义在各处，可视化树可以跨越多个 XAML 文件。有时样式会隐式地应用于某个元素，但要确定该样式实际上在哪里定义却非常困难！

此时，你可以开始使用（或至少开始查看）StandardStyles.xaml 文件中定义的 TextBlock 样式。它们分别名为 BasicTextStyle、BaselineTextStyle、HeaderTextStyle、SubheaderTextStyle、TitleTextStyle、ItemTextStyle、BodyTextStyle 和 CaptionTextStyle，显然它们用于比我在此处所做的更广泛的文本布局。

## 数据绑定初探

在 XAML 文件中共享对象的另一种方式是通过数据绑定。基本上，数据绑定在不同对象的两个属性之间建立连接。如你在第 6 章“WinRT 和 MVVM”中将看到的，数据绑定最大的应用在于将页面上的可视元素与数据源关联，并且它们是实现流行的模型-视图-视图模型（MVVM）架构模式的关键部分。在 MVVM 中，绑定的目标是 View 中的可视元素，绑定的源是相应 View Model 中的属性。

你也可以使用数据绑定来关联两个元素的属性。与 StaticResource 类似，Binding 通常表达为标记扩展，这意味着它出现在一对花括号之间。但是，Binding 比 StaticResource 更复杂，也可以使用属性元素语法来表达。

以下是 SharedBrushWithBinding 项目中的 Resources 部分：

```
Project: SharedBrushWithBinding | File: BlankPage.xaml (excerpt)
<Page.Resources>
    <x:String x:Key="appName">Shared Brush with Binding</x:String>
    <Style TargetType="TextBlock">
        <Setter Property="FontFamily" Value="Times New Roman" />
        <Setter Property="FontSize" Value="96" />
    </Style>
</Page.Resources>
```

TextBlock 的隐式样式不再具有 Foreground 属性。LinearGradientBrush 定义在使用该画笔的四个 TextBlock 元素中的第一个上，后续 TextBlock 元素通过绑定引用同一个画笔：

```
Project: SharedBrushWithBinding | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Text="{StaticResource appName}"
        FontFamily="Portable User Interface"
        FontSize="48"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
    <TextBlock Name="topTextBlock"
        Text="Top Text"
        HorizontalAlignment="Center"
        VerticalAlignment="Top" />
    <TextBlock.Foreground>
        <LinearGradientBrush>
            <GradientStop Offset="0.0" Color="Red" />
            <GradientStop Offset="0.17" Color="Orange" />
            <GradientStop Offset="0.33" Color="Yellow" />
            <GradientStop Offset="0.5" Color="Green" />
            <GradientStop Offset="0.67" Color="Blue" />
            <GradientStop Offset="0.83" Color="Indigo" />
            <GradientStop Offset="1.0" Color="Violet" />
        </LinearGradientBrush>
    </TextBlock.Foreground>
    </TextBlock>
    <TextBlock Text="Left Text"
        HorizontalAlignment="Left"
        VerticalAlignment="Center"
        Foreground="{Binding ElementName=topTextBlock, Path=Foreground}" />
    <TextBlock Text="Right Text"
        HorizontalAlignment="Right"
        VerticalAlignment="Center"
        Foreground="{Binding ElementName=topTextBlock, Path=Foreground}" />
    <TextBlock Text="Bottom Text"
        HorizontalAlignment="Center"
        VerticalAlignment="Bottom">
        <TextBlock.Foreground>
            <Binding ElementName="topTextBlock" Path="Foreground" />
        </TextBlock.Foreground>
    </TextBlock>
</Grid>
```

据说数据绑定具有源和目标。目标始终是设置绑定的属性，源是绑定引用的属性。名为 "topTextBlock" 的 TextBlock 被视为这些数据绑定的源；共享 Foreground 属性的三个 TextBlock 元素是目标。其中两个目标展示了将 Binding 对象表示为 XAML 标记扩展的更标准方式：

```
Foreground="{Binding ElementName=topTextBlock, Path=Foreground}"
```

XAML 标记扩展始终出现在花括号中。在 Binding 的标记扩展中，通常需要设置几个属性和值。这些属性由逗号分隔。ElementName 属性指示设置所需属性的元素的名称，Path 提供属性的名称。

当我输入 Binding 标记扩展时，我总是想在属性值周围加上引号，但这是错误的。绑定表达式中不会出现引号。

最后一个 TextBlock 展示了使用较少见的属性元素语法表达的 Binding：

```
<TextBlock.Foreground>
    <Binding ElementName="topTextBlock" Path="Foreground" />
</TextBlock.Foreground>
```

使用此语法时，元素名称和路径周围的引号是必需的。

你也可以在代码中创建 Binding 对象，并使用 FrameworkElement 定义的 SetBinding 方法将其设置在目标属性上。这样做时，你会发现绑定目标必须是依赖属性。

Binding 类的 Path 属性之所以称为 Path，是因为它实际上可以是由句点分隔的多个属性名称。例如，将此项目中的某个 Text 设置替换为以下内容：

```
Text="{Binding ElementName=topTextBlock, Path=FontFamily.Source}"
```

Path 的第一部分表示我们想要从 FontFamily 属性获取某个内容。该属性设置为 FontFamily 类型的对象，该对象具有名为 Source 的属性，指示字体系列名称。因此，此 TextBlock 显示的文本是 "Times New Roman"。

在本项目中的任何 TextBlock 上尝试此操作：

```
Text="{Binding RelativeSource={RelativeSource Self}, Path=FontSize}"
```

这是 Binding 标记扩展内部的 RelativeSource 标记扩展，你使用它来引用设置绑定的同一元素上的属性。

有了 StaticResource、Binding 和 RelativeSource，你现在已经看到了 Windows 运行时支持的 XAML 标记扩展中的 60%。TemplateBinding 标记扩展要到后面的章节才会出现。

剩下的标记扩展使用频率不高，但当你需要它时，它是必不可少的。假设你为 Grid 定义了一个包含 Background 属性的隐式样式，它完全符合你的要求，但有一个 Grid 除外，你希望该 Grid 的 Background 属性为其默认值 null。如何在标记中指定 null？如下所示：

```
Background="{x:Null}"
```

或者，假设你定义了一个隐式样式，但有一个元素你不希望应用样式的任何部分。像这样禁用隐式样式：

```
Style="{x:Null}"
```

你现在已经看到了 Windows 中带有 "x" 前缀的几乎所有元素和属性





运行时 XAML 文件。这些是 x:Boolean、x:Double、x:Int32、x:String 等数据类型，以及 x:Class、x:Name 和 x:Key 特性以及 x:Null 标记扩展。我未提及的唯一一个是 x:Uid，它必须设置为应用程序范围内唯一的字符串，用于引用国际化目的的资源。这将在后面的章节中介绍。

# 第 3 章
## 基本事件处理

前面的章节已经演示了如何在 XAML 或代码中实例化和初始化元素及其他对象。最常见的做法是使用 XAML 定义页面上元素的初始布局和外观，然后在程序运行时从代码更改这些元素的属性。

如你所见，在 XAML 中为元素分配 Name 或 x:Name 会在页面类中定义一个字段，使代码隐藏文件能够轻松访问该元素。这是代码和 XAML 交互的两种主要方式之一。第二种是通过事件。事件是一种通用机制，允许一个对象向其他对象传达感兴趣的信息。据说事件由第一个对象“触发”，由另一个对象“处理”。在 Windows 运行时中，事件的一个重要应用是指示来自触摸、鼠标、触控笔或键盘的用户输入存在。

初始化后，Windows 运行时程序通常在内存中处于休眠状态，等待有趣的事情发生。此后程序所做的几乎所有事情都是对事件的响应，因此事件处理的工作将占据本书其余部分的大部分篇幅。

## Tapped 事件

UIElement 类定义了所有基本的用户输入事件。这些包括以 Pointer 一词开头的八个事件，用于整合来自触摸、鼠标和触控笔的输入；以 Manipulation 一词开头的五个事件，用于组合来自多个手指的输入；两个用于键盘输入的 Key 事件；以及名为 Tapped、DoubleTapped、RightTapped 和 Holding 的更高级别事件。（不，RightTapped 事件不是由你右手的手指生成的；它主要用于注册鼠标右键单击，但你可以通过按住手指片刻然后抬起来模拟右击，该手势也会生成 Holding 事件。由你的应用程序决定如何处理这些事件。）

对这些用户输入事件的完整探讨将留待未来的章节。目前，让我们将 Tapped 作为一个简单的代表性事件来关注。派生自 UIElement 的事件会触发 Tapped 事件，以指示用户已用手指短暂触摸了元素，或用鼠标单击了它，或用触控笔点了一下它。要符合 Tapped 事件的条件，手指（或鼠标或触控笔）不能移动太多，并且必须在短时间内释放。

所有用户输入事件都有类似的模式。UIElement 定义 Tapped 事件如下：

```
public event TappedEventHandler Tapped;
```

TappedEventHandler 在 Windows.UI.Xaml.Input 命名空间中定义。它是一个委托类型，用于定义事件处理程序的签名：
public delegate void TappedEventHandler(object sender, TappedRoutedEventArgs e);

在事件处理程序中，第一个参数指示事件的源（始终是派生自 UIElement 的类的实例），第二个参数提供特定于 Tapped 事件的属性和方法。

TapTextBlock 程序的 XAML 文件定义了一个带有 Name 特性的 TextBlock，以及 Tapped 事件的处理程序：

```
Project: TapTextBlock File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Name="txtblk"
        Text="Tap Text!"
        FontSize="96"
        HorizontalAlignment="Center"
        VerticalAlignment="Center"
        Tapped="txtblk_Tapped_1" />
</Grid>
```

在 XAML 中键入 TextBlock 特性时，IntelliSense 会推荐事件和属性。这些通过小图标区分：扳手图标表示属性，闪电图标表示事件。（你还会看到一些带有花括号对的项。这些是附加属性，我将在第 4 章“使用面板进行演示”中介绍。）如果你允许，IntelliSense 还会为事件处理程序推荐一个名称，我让它选择了这个名称。仅根据 XAML 语法，你确实无法判断哪些特性是属性，哪些是事件。

实际的事件处理程序在代码隐藏文件中实现。如果你允许 Visual Studio 为你选择处理程序名称，你会发现 Visual Studio 还在 BlankPage.xaml.cs 文件中创建了一个事件处理程序框架：

```
private void txtblk_Tapped_1(object sender, TappedRoutedEventArgs e)
{
}
```

当用户轻触 TextBlock 时，将调用此方法。在未来的项目中，我会更改事件处理程序的名称，使其更符合我的喜好。我会删除 private 关键字（因为这是默认值），我会更改名称以消除下划线并用 On 一词作为前缀（例如 OnTextBlockTapped），并将参数名称 e 改为 args。理论上，你应该能够在代码文件中重命名方法，然后单击一个全局重命名图标来同时重命名 XAML 文件中的方法，但这似乎在当前版本的 Visual Studio 中无法正常工作。

对于此示例程序，我决定通过将 TextBlock 设置为随机颜色来响应轻触。为准备这项工作，我定义了一个 Random 对象的字段和一个用于红、绿、蓝字节的字节数组：

```
Project: TapTextBlock | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    Random rand = new Random();
    byte[] rgb = new byte[3];

    public BlankPage()
    {
        this.InitializeComponent();
    }

    private void txtblk_Tapped_1(object sender, TappedRoutedEventArgs e)
    {
        rand.NextBytes(rgb);
        Color clr = Color.FromArgb(255, rgb[0], rgb[1], rgb[2]);
        txtblk.Foreground = new SolidColorBrush(clr);
    }
}
```

我已删除 OnNavigatedTo 方法，因为此处未使用它。在 Tapped 事件处理程序中，Random 对象的 NextBytes 方法获取三个随机字节，并使用这些字节通过静态 Color.FromArgb 方法构造 Color 值。处理程序最后将 TextBlock 的 Foreground 属性设置为基于该 Color 值的 SolidColorBrush。

运行此程序时，你可以用手指、鼠标或触控笔轻触 TextBlock，它将变为随机颜色。如果你在 TextBlock 外部的屏幕区域轻触，则不会发生任何情况。如果你使用鼠标或触控笔，可能会注意到你不需要轻触构成字母的实际笔画。你可以在笔画之间和内部轻触，TextBlock 仍然会响应。仿佛 TextBlock 有一个不可见的背景，涵盖了字体的完整高度（包括变音符号和下伸字母），情况确实如此。

如果你查看 Visual Studio 生成的 BlankPage.g.cs 文件，你会看到一个 Connect 方法，其中包含将事件处理程序附加到 TextBlock Tapped 事件的代码。你也可以在代码中自行执行此操作。尝试删除 XAML 文件中分配的 Tapped 处理程序，而是在代码隐藏文件的构造函数中附加事件处理程序：

```
public BlankPage()
{
    this.InitializeComponent();
    txtblk.Tapped += txtblk_Tapped_1;
}
```

没有实际区别。

为了使 Tapped 事件正常工作，TextBlock 的几个属性需要设置正确。IsHitTestVisible 和 IsTabEnabled 属性都必须设置为默认值 true。Visibility 属性必须设置为默认值 Visibility.Visible。如果设置为 Visibility.Collapsed，TextBlock 将完全不可见，也不会响应用户输入。

txtblk_Tapped_1 事件处理程序的第一个参数是发送事件的元素，在 this



处理 TextBlock。第二个参数提供有关此特定事件的信息，包括发生轻击的坐标点，以及轻击是来自手指、鼠标还是触控笔。此信息将在后续章节中更详细地探讨。

## 路由事件处理

因为 Tapped 事件处理程序的第一个参数是生成事件的元素，所以您无需为 TextBlock 命名即可在事件处理程序内访问它。您只需将 sender 参数强制转换为 TextBlock 类型的对象即可。这对于在多个元素之间共享事件处理程序特别有用，我在 RoutedEvents0 项目中正是如此做的。

RoutedEvents0 是演示路由事件处理概念的多个项目中的第一个，这是 Windows 运行时的一个重要功能。但这个特定的程序并未展示任何特定于路由事件的功能。因此后缀为零。对于这个项目，我首先使用正确的签名和我偏好的名称创建了 Tapped 处理程序：

```
Project: RoutedEvents0 | File: BlankPage.xaml.cs (excerpt)

public sealed partial class BlankPage : Page
{
    Random rand = new Random();
    byte[] rgb = new byte[3];

    public BlankPage()
    {
        this.InitializeComponent();
    }

    void OnTextBlockTapped(object sender, TappedRoutedEventArgs args)
    {
        TextBlock txtblk = sender as TextBlock;
        rand.NextBytes(rgb);
        Color clr = Color.FromArgb(255, rgb[0], rgb[1], rgb[2]);
        txtblk.Foreground = new SolidColorBrush(clr);
    }
}
```

请注意，事件处理程序的第一行将 sender 参数强制转换为 TextBlock。

由于此事件处理程序已存在于代码隐藏文件中，因此在 XAML 文件中键入事件名称时，Visual Studio 会建议该名称。这很方便，因为我向 Grid 添加了九个 TextBlock 元素：

```
Project: RoutedEvents0 | File: BlankPage.xaml (excerpt)

<Page
    x:Class="RoutedEvents0.BlankPage"
    ...
    FontSize="48">
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Text="Left / Top"
HorizontalAlignment="Left"
VerticalAlignment="Top"
Tapped="OnTextBlockTapped" />
...
<TextBlock Text="Right / Bottom"
HorizontalAlignment="Right"
VerticalAlignment="Bottom"
Tapped="OnTextBlockTapped" />
</Grid>
</Page>
```

我相信您无需全部查看即可了解大致情况。请注意，FontSize 已为 Page 设置，以便所有 TextBlock 元素都继承它。运行程序时，您可以轻击各个元素，每个元素都会独立于其他元素更改其颜色：

![](img/9d61d99743d35bdf4f16b955a5508be2_81_0.png)

如果在元素之间的任何位置轻击，则不会发生任何事情。

您可能会觉得在 XAML 文件中为九个不同的元素设置相同的事件处理程序很麻烦。如果是这样，您可能会欣赏程序的以下变体。RoutedEvents1 程序使用路由输入处理，这是一个用于描述如何由发生事件的元素触发 Tapped 等输入事件，但随后事件沿可视树向上路由的术语。与为单个 TextBlock 元素设置 Tapped 处理程序不同，您可以改为将其设置在其中一个元素的父级上（例如 Grid）。以下是 RoutedEvents1 程序 XAML 文件的摘录：

项目：RoutedEvents1 文件：BlankPage.xaml（摘录）

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}"
Tapped="OnGridTapped">
<TextBlock Text="Left / Top"
    HorizontalAlignment="Left"
    VerticalAlignment="Top" />
...
<TextBlock Text="Right / Bottom"
    HorizontalAlignment="Right"
    VerticalAlignment="Bottom" />
</Grid>
```

在将 Tapped 处理程序从单个 TextBlock 元素移动到 Grid 的过程中，我也将其重命名，以更准确地描述事件的源。

事件处理程序也必须进行修改。之前的 Tapped 处理程序将 sender 参数强制转换为 TextBlock。它可以放心地执行此转换，因为事件处理程序仅设置在 TextBlock 类型的元素上。但是，当事件处理程序设置在 Grid 上（如本示例所示）时，事件处理程序的 sender 参数将是 Grid。我们如何确定哪个 TextBlock 被轻击了？

简单：TappedRoutedEventArgs 类（其实例作为事件处理程序的第二个参数出现）具有一个名为 OriginalSource 的属性，该属性指示事件的源。在此示例中，OriginalSource 可以是 TextBlock（如果您轻击文本）或 Grid（如果您在文本之间轻击），因此新事件处理程序必须在强制转换之前进行检查：

```
Project: RoutedEvents1 | File: BlankPage.xaml.cs (excerpt)
void OnGridTapped(object sender, TappedRoutedEventArgs args)
{
    if (args.OriginalSource is TextBlock)
    {
        TextBlock txtblk = args.OriginalSource as TextBlock;
        rand.NextBytes(rgb);
        Color clr = Color.FromArgb(255, rgb[0], rgb[1], rgb[2]);
        txtblk.Foreground = new SolidColorBrush(clr);
    }
}
```

TappedRoutedEventArgs 派生自 RoutedEventArgs，后者定义了 OriginalSource 且没有其他属性。显然，OriginalSource 属性是路由事件处理的核心概念。该属性允许祖先元素处理由其后代元素发起的事件，并知道这些事件的源。

或者，您可以将 Tapped 处理程序设置在 Page 上，而不是 Grid 上。但是，使用 Page 时有一种更简单的方法。我之前提到过，UIElement 定义了所有用户输入事件。这些事件被所有派生类继承，但 Control 类添加了其自身的事件接口，由与这些事件对应的一整套虚方法组成。对于由 UIElement 定义的 Tapped 事件，Control 类定义了一个名为 OnTapped 的虚方法。这些虚方法始终以单词 On 开头，后跟事件名称，因此有时被称为“On 方法”。Page 通过 UserControl 派生自 Control，因此这些方法在 Page 类上被继承。

以下是 RoutedEvents2 XAML 文件的摘录，显示 XAML 文件未定义任何事件处理程序：

```
Project: RoutedEvents2 | File: BlankPage.xaml (excerpt)
<Page
  x:Class="RoutedEvents2.BlankPage"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  xmlns:local="using:RoutedEvents2"
  xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
  xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
  mc:Ignorable="d"
  FontSize="48">
  <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Text="Left / Top"
               HorizontalAlignment="Left"
               VerticalAlignment="Top" />
    ...
    <TextBlock Text="Right / Bottom"
               HorizontalAlignment="Right"
               VerticalAlignment="Bottom" />
  </Grid>
</Page>
```

相反，代码隐藏文件中有一个 OnTapped 方法的重写：

```
Project: RoutedEvents2 | File: BlankPage.xaml.cs (excerpt)
protected override void OnTapped(TappedRoutedEventArgs args)
{
  if (args.OriginalSource is TextBlock)
  {
    TextBlock txtblk = args.OriginalSource as TextBlock;
    rand.NextBytes(rgb);
    Color clr = Color.FromArgb(255, rgb[0], rgb[1], rgb[2]);
    txtblk.Foreground = new SolidColorBrush(clr);
  }
  base.OnTapped(args);
}
```

在 Visual Studio 中键入时，如果要重写类似 OnTapped 的虚方法，只需键入关键字 override 并按空格键，Visual Studio 将提供为该类定义的所有虚方法列表。选择其中一个后，Visual Studio 将创建带有对基方法调用的骨架方法。这里并不真正需要调用基方法，但在重写虚方法时养成包含它的习惯是件好事。

On 方法基本上与事件处理程序相同，但它们没有 sender 参数，因为不再需要它。在此上下文中，sender 将与 this 相同，即类的实例



正在处理该事件的页面。

下一个项目是 RoutedEvents3。我决定如果被点击的元素是 Grid，就给它一个随机背景颜色。XAML 文件看起来是一样的，但修改后的 OnTapped 方法如下：

```
Project: RoutedEvents3 | File: BlankPage.xaml.cs (excerpt)
protected override void OnTapped(TappedRoutedEventArgs args)
{
    rand.NextBytes(rgb);
    Color clr = Color.FromArgb(255, rgb[0], rgb[1], rgb[2]);
    SolidColorBrush brush = new SolidColorBrush(clr);

    if (args.OriginalSource is TextBlock)
    {
        (args.OriginalSource as TextBlock).Foreground = brush;
    }
    else if (args.OriginalSource is Grid)
    {
        (args.OriginalSource as Grid).Background = brush;
    }

    base.OnTapped(args);
}
```

现在当你点击 TextBlock 元素时，它会改变颜色，但当你点击屏幕上的任何其他位置时，Grid 会改变颜色。

现在假设出于某种原因，你决定回到原始方案，即为每个 TextBlock 元素单独显式定义事件处理程序来更改文本颜色，但你也希望保留 OnTapped 重写以更改 Grid 背景颜色。在 RoutedEvents4 项目中，XAML 文件为 TextBlock 元素恢复了 Tapped 事件，并且 Grid 已被赋予名称：

```
Project: RoutedEvents4 | File: BlankPage.xaml (excerpt)
<Grid Name="contentGrid"
      Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Text="Left / Top"
               HorizontalAlignment="Left"
               VerticalAlignment="Top"
               Tapped="OnTextBlockTapped" />

    ...

    <TextBlock Text="Right / Bottom"
               HorizontalAlignment="Right"
               VerticalAlignment="Bottom"
               Tapped="OnTextBlockTapped" />
</Grid>
```

一个优势是，设置 TextBlock 和 Grid 颜色的方法现在是分开且独立的，因此不需要 if-else 块。TextBlock 元素的 Tapped 处理程序可以放心地将 sender 参数强制转换，而 OnTapped 重写可以简单地通过名称访问 Grid：

```
Project: RoutedEvents4 | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    Random rand = new Random();
    byte[] rgb = new byte[3];

    public BlankPage()
    {
        this.InitializeComponent();
    }

    void OnTextBlockTapped(object sender, TappedRoutedEventArgs args)
    {
        TextBlock txtblk = sender as TextBlock;
        txtblk.Foreground = GetRandomBrush();
    }

    protected override void OnTapped(TappedRoutedEventArgs args)
    {
        contentGrid.Background = GetRandomBrush();
        base.OnTapped(args);
    }

    Brush GetRandomBrush()
    {
        rand.NextBytes(rgb);
        Color clr = Color.FromArgb(255, rgb[0], rgb[1], rgb[2]);
        return new SolidColorBrush(clr);
    }
}
```

然而，代码可能不完全是你想要的。当你点击 TextBlock 时，不仅 TextBlock 会改变颜色，事件还会继续沿视觉树向上传递，由 OnTapped 重写进行处理，Grid 也会随之改变颜色！如果你想要的就是这个，那你运气不错。如果不是，那么你肯定会感兴趣地知道，TappedRoutedEventArgs 有一个专门用于防止这种情况的属性。如果 OnTextBlockTapped 处理程序将事件参数的 Handled 属性设置为 true，则该事件将被有效地阻止，不再在视觉树中更高层级进行处理。

这在 RoutedEvents5 项目中得到演示，该项目与 RoutedEvents4 相同，只是 OnTextBlockTapped 方法中有一条不同的语句：

```
Project: RoutedEvents5 | File: BlankPage.xaml.cs (excerpt)
void OnTextBlockTapped(object sender, TappedRoutedEventArgs args)
{
    TextBlock txtblk = sender as TextBlock;
    txtblk.Foreground = GetRandomBrush();
    args.Handled = true;
}
```

## 重写 Handled 设置

你刚刚看到，当一个元素处理诸如 Tapped 之类的事件，并通过将事件参数的 Handled 属性设置为 true 来结束其事件处理时，事件的路由实际上就会停止。该事件对视觉树中更高层级的元素不可见。

在某些情况下，这种行为可能不可取。假设你正在使用一个元素，该元素在其事件处理程序中将 Handled 属性设置为 true，但你仍然希望在视觉树中更高层级看到该事件。一个解决方案是简单地更改代码，但该选项可能不可用。该元素可能在动态链接库中实现，你可能无法访问源代码。

在 RoutedEvents6 中，XAML 文件与 RoutedEvents5 中的相同：每个 TextBlock 都为其 Tapped 事件设置了处理程序。Tapped 处理程序将 Handled 属性设置为 true。该类还定义了一个单独的 OnPageTapped 处理程序，用于设置 Grid 的背景颜色：

```
Project: RoutedEvents6 | File: BlankPage.xaml.cs (excerpt)

public sealed partial class BlankPage : Page
{
    Random rand = new Random();

    byte[] rgb = new byte[3];

    public BlankPage()
    {
        this.InitializeComponent();

        this.AddHandler(UIElement.TappedEvent,
            new TappedEventHandler(OnPageTapped),
            true);
    }

    void OnTextBlockTapped(object sender, TappedRoutedEventArgs args)
    {
        TextBlock txtblk = sender as TextBlock;
        txtblk.Foreground = GetRandomBrush();

        args.Handled = true;
    }

    void OnPageTapped(object sender, TappedRoutedEventArgs args)
    {
        contentGrid.Background = GetRandomBrush();
    }

    Brush GetRandomBrush()
    {
        rand.NextBytes(rgb);
        Color clr = Color.FromArgb(255, rgb[0], rgb[1], rgb[2]);
        return new SolidColorBrush(clr);
    }
}
```

请看构造函数为 Page 设置 Tapped 处理程序的有趣方式。通常它会像这样附加事件处理程序：

```
this.Tapped += OnPageTapped;
```

在这种情况下，OnPageTapped 处理程序不会收到源自 TextBlock 的 Tapped 事件，因为 TextBlock 处理程序将 Handled 设置为 true。相反，它使用名为 AddHandler 的方法附加处理程序：

```
this.AddHandler(UIElement.TappedEvent,
new TappedEventHandler(OnPageTapped),
true);
```

AddHandler 由 UIElement 定义，UIElement 还定义了静态 UIElement.TappedEvent 属性。该属性的类型为 RoutedEvent。

就像 FontSize 之类的属性由名为 FontSizeProperty 的 DependencyProperty 类型的静态属性支持一样，诸如 Tapped 之类的路由事件由名为 TappedEvent 的 RoutedEvent 类型的静态属性支持。RoutedEvent 本身不定义任何公共成员；它主要存在是为了允许在代码中引用事件，而无需元素的实例。

AddHandler 方法将处理程序附加到该事件上。AddHandler 的第二个参数定义为仅一个对象，因此需要创建委托对象来引用事件处理程序。这里有个诀窍：如果你希望此处理程序也接收已标记为 Handled 的路由事件，请将最后一个参数设置为 true。

AddHandler 方法不常用，但当你需要它时，它非常有用。

## 输入、对齐和背景

RoutedEvents 系列中我只有一个非常简短的程序，用于说明关于输入事件的几个重要点。

RoutedEvents7 的 XAML 文件只有一个 TextBlock，且未定义任何事件处理程序：

Project: RoutedEvents7 | File: BlankPage.xaml (excerpt)

```
<Page ...
FontSize="48">
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Text="Hello, Windows 8!"
Foreground="Red" />
</Grid>
</Page>
```

TextBlock 上缺少 HorizontalAlignment 和 VerticalAlignment 设置，导致它出现在 Grid 的左上角。

与 RoutedEvents3 类似，代码隐藏文件包含对源自 TextBlock 的事件和来自 Grid 的事件的单独处理：

```
Project: RoutedEvents7 | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    Random rand = new Random();
    byte[] rgb = new byte[3];

    public BlankPage()
    {
        this.InitializeComponent();
    }

    protected override void OnTapped(TappedRoutedEventArgs args)
    {
        rand.NextBytes(rgb);
        Color clr = Color.FromArgb(255, rgb[0], rgb[1], rgb[2]);
        SolidColorBrush brush = new SolidColorBrush(clr);

        if (args.OriginalSource is TextBlock)
        {
            (args.OriginalSource as TextBlock).Foreground = brush;
        }
        else if (args.OriginalSource is Grid)
        {
            (args.OriginalSource as Grid).Background = brush;
        }
        base.OnTapped(args);
    }
}
```

如下所示：

![](img/9d61d99743d35bdf4f16b955a5508be2_88_0.png)

当你点击 TextBlock 时，它会像往常一样变为随机颜色，但当你点击 TextBlock 外部时


TextBlock，Grid 不再像之前那样改变颜色。相反，TextBlock 改变了颜色！仿佛……是的，仿佛 TextBlock 现在占据了整个页面，并独自攫取了所有 Tapped 事件。

情况正是如此。这个 TextBlock 的 HorizontalAlignment 和 VerticalAlignment 具有默认值，但这些默认值并非视觉上可能暗示的 Left 和 Top。默认值名为 Stretch，这意味着 TextBlock 被拉伸到其父元素（即 Grid）的大小。很难看出来，因为文本仍然使用 48 像素字体，但 TextBlock 具有透明背景，现在填满了整个页面。

事实上，在整个 Windows Runtime 中，所有元素的 HorizontalAlignment 和 VerticalAlignment 默认值均为 Stretch，这是 Windows Runtime 布局系统的重要组成部分。更多细节将在第 4 章中介绍。

让我们在此 TextBlock 中设置 HorizontalAlignment 和 VerticalAlignment 值：

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Text="Hello, Windows 8!"
               HorizontalAlignment="Left"
               VerticalAlignment="Top"
               Foreground="Red" />
</Grid>
```

现在 TextBlock 仅占据页面左上角的一个小区域，当你在 TextBlock 外部轻触时，Grid 会改变颜色。

现在将 HorizontalAlignment 改为 TextAlignment：

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Text="Hello, Windows 8!"
               TextAlignment="Left"
               VerticalAlignment="Top"
               Foreground="Red" />
</Grid>
```

程序看起来相同。文本仍然位于左上角。但现在当你在 TextBlock 右侧轻触时，TextBlock 会改变颜色，而不是 Grid。TextBlock 具有默认的 HorizontalAlignment 属性 Stretch，因此它现在占据了整个屏幕宽度，但在 TextBlock 占据的总宽度内，文本左对齐。

教训：HorizontalAlignment 和 TextAlignment 不等价，尽管仅从视觉上判断可能会觉得它们等价。

现在尝试另一个实验：恢复 HorizontalAlignment 设置并移除 Grid 的 Background 属性：

```xml
<Grid>
    <TextBlock Text="Hello, Windows 8!"
               HorizontalAlignment="Left"
               VerticalAlignment="Top"
               Foreground="Red" />
</Grid>
```

在浅色主题下，Grid 具有米白色背景。移除 Background 属性后，页面背景变为黑色。但你还会体验到程序行为的变化：轻触 TextBlock 时它仍会改变颜色，但当你在 TextBlock 外部轻触时，Grid 根本不会改变颜色。

Panel（由 Grid 继承）定义的 Background 属性默认值为 null，在背景为 null 时，Grid 不会拦截触摸事件。这些事件会直接穿透过去。

在不改变视觉外观的情况下，修复此问题的一种方法是为 Grid 设置 Background 属性为 Transparent：

```xml
<Grid Background="Transparent">
    <TextBlock Text="Hello, Windows 8!"
               HorizontalAlignment="Left"
               VerticalAlignment="Top"
               Foreground="Red" />
</Grid>
```

它看起来与 null 相同，但现在你会收到 OriginalSource 为 Grid 的 Tapped 事件。

这里的教训很重要。外观可能具有欺骗性。具有 HorizontalAlignment 和 VerticalAlignment 默认设置的元素可能看起来与设置为 Left 和 Top 的元素相同，但实际上它占据了容器的整个区域，并可能阻止事件到达底层元素。具有默认 Background 属性 null 的 Panel 派生类可能看起来与设置为 Transparent 的相同，但它不响应触摸事件。

我几乎可以保证，将来某个时候，这两个问题中的一个会在你的某个程序中引起一个错误，让你抓狂整整一天，即使在使用 XAML 布局系统多年之后，这种情况仍会发生。

这是我亲身经历的。

## 大小和方向变化

杂志文章中描述的第一个 Windows 程序名为 WHATSIZE（当然全大写），它出现在 1986 年 12 月的 Microsoft Systems Journal 上，这是 MSDN Magazine 的前身。该程序几乎只做了一件事：显示程序窗口的当前大小，但随着窗口大小的变化，显示的大小也会随之改变。

显然，最初的 WHATSIZE 程序是为当时的 Windows API 编写的，因此它会响应 WM_PAINT 消息重写显示。在原始 Windows API 中，每当程序窗口部分内容变为“无效”并需要重绘时，就会出现此消息。程序可以定义其窗口，使得每当窗口大小改变时，整个窗口都会失效。

Windows Runtime 没有 WM_PAINT 消息的等价物，事实上，整个图形范式都截然不同。早期版本的 Windows 实现了一种“直接模式”图形系统，应用程序直接向实际视频内存绘图。当然，这是通过软件层（图形设备接口）和设备驱动程序实现的，但在实际绘图函数的某个时刻，代码正在向视频显存写入。

Windows Runtime 截然不同。在其公共编程接口中，它甚至没有绘图或油漆的概念。相反，Metro 风格应用程序创建元素——即从派生自 FrameworkElement 的类实例化的对象——并将它们添加到应用程序的可视化树中。这些元素负责自行呈现。当 Metro 风格应用程序想要显示文本时，它不会绘制文本，而是创建一个 TextBlock。当应用程序想要显示位图时，它会创建一个 Image 元素。程序不再绘制线条、贝塞尔样条和椭圆，而是创建 Polyline 和 Path 元素。

Windows Runtime 实现了一种“保留模式”图形系统。在你的应用程序和视频显示之间有一个合成层，所有呈现的输出在呈现给用户之前都会在此层上汇编。保留模式图形最重要的好处或许就是无闪烁动画，你将在本章末尾和本书其余大部分内容中亲眼目睹这一点。

尽管 Windows Runtime 中的图形系统与早期版本的 Windows 截然不同，但在另一种意义上，Metro 风格应用程序与其早期的同类程序相似。一旦程序加载到内存并开始运行，它大部分时间通常都处于内存中的休眠状态，等待有趣的事情发生。这些通知以事件和回调的形式出现。这些事件通常表示用户输入，但也可能有其他有趣的活动。这样的一个回调是 OnNavigatedTo 方法。在简单的单页程序中，此方法在构造函数返回后不久被调用。

另一个可能引起 Metro 风格应用程序兴趣的事件——特别是那些执行旧 WHATSIZE 程序所做工作的程序——名为 SizeChanged。以下是 Metro 风格 WhatSize 程序的 XAML 文件。请注意，根元素为 SizeChanged 事件定义了一个处理程序：

```
Project: WhatSize | File: BlankPage.xaml (excerpt)
<Page
    x:Class="WhatSize.BlankPage"
    ...
    FontSize="36"
    SizeChanged="OnPageSizeChanged">
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock HorizontalAlignment="Center"
                VerticalAlignment="Top">
&#x21AA; Run: x:Name="widthText" /> pixels &#x21A6;
    </TextBlock>
    <TextBlock HorizontalAlignment="Center"
                VerticalAlignment="Center"
```




```
<TextAlignment="Center">
&#x21A5;
<LineBreak />
<Run x:Name="heightText" /> pixels
<LineBreak />
&#x21A7;
</TextBlock>
</Grid>
</Page>
```

XAML 文件的其余部分定义了两个包含一些被箭头字符包围的 Run 对象的 TextBlock 元素。（你很快就会看到它们的样子。）在第二个 TextBlock 中将三个属性都设置为 Center 可能看起来有些过度，但它们都是必要的。前两个属性将 TextBlock 在页面中居中；将 TextAlignment 设置为 Center 会使两个箭头相对于文本居中。这两个 Run 元素被赋予了 x:Name 属性，以便可以在代码中设置 Text 属性。这发生在 SizeChanged 事件处理程序中：

```
Project: WhatSize | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
    }

    void OnPageSizeChanged(object sender, SizeChangedEventArgs args)
    {
        widthText.Text = args.NewSize.Width.ToString();
        heightText.Text = args.NewSize.Height.ToString();
    }
}
```

非常方便的是，事件参数以 Size 结构的形式提供新大小，处理程序只需将 Width 和 Height 属性转换为字符串，并将其设置为两个 Run 元素的 Text 属性：

![](img/9d61d99743d35bdf4f16b955a5508be2_93_0.png)

如果你在响应方向变化的设备上运行程序，可以尝试翻转屏幕并观察数字如何变化。你也可以从屏幕左侧向右滑动手指以调出 snapped 视图，然后将屏幕在此程序与另一个程序之间划分，以查看宽度值如何变化。

你不需要在 XAML 中设置 SizeChanged 事件处理程序。可以在代码中设置，例如在 Page 构造函数中：

```
this.SizeChanged += OnPageSizeChanged;
```

SizeChanged 由 FrameworkElement 定义，并被所有派生类继承。尽管 SizeChangedEventArgs 派生自 RoutedEventArgs，但这并不是一个路由事件。你可以从以下几点判断它不是路由事件：事件参数的 OriginalSource 属性始终为 null；不存在 SizeChangedEvent 属性；无论你在哪个元素上设置此事件，得到的都是该元素的大小。但是，你可以在任何元素上设置 SizeChanged 处理程序。通常，事件触发的顺序是沿着可视化树向下进行：首先是 Page（在本示例中），然后是 Grid 和 TextBlock。

如果你需要在 SizeChanged 处理程序上下文之外获取元素的呈现大小，可以从 FrameworkElement 定义的 ActualWidth 和 ActualHeight 属性中获取该信息。事实上，在 WhatSize 中访问这些属性时，SizeChanged 处理程序实际上会更短一些：

```
void OnPageSizeChanged(object sender, SizeChangedEventArgs args)
{
    widthText.Text = this.ActualWidth.ToString();
    heightText.Text = this.ActualHeight.ToString();
}
```

你可能不想要的是 Width 和 Height 属性。这些属性也由 FrameworkElement 定义，但它们的默认值为“非数字”或 NaN。程序可以将 Width 和 Height 设置为显式值（例如在第 2 章“XAML 语法”的 TextFormatting 项目中），但通常这些属性保持默认值，对确定元素实际大小无用。FrameworkElement 还定义了 MinWidth、MaxWidth、MinHeight 和 MaxHeight 属性，但这些属性很少使用。

但是，如果你在页面的构造函数中访问 ActualWidth 和 ActualHeight 属性，会发现它们的值为零。尽管 InitializeComponent 已经构建了可视化树，但该可视化树尚未经历布局过程。构造函数完成后，页面会按顺序接收到多个事件：

- OnNavigatedTo
- SizeChanged
- LayoutUpdated
- Loaded

如果页面随后更改大小，将触发额外的 SizeChanged 事件和 LayoutUpdated 事件。如果元素被添加到可视化树或从中移除，或者元素发生影响布局的更改，也会触发 LayoutUpdated 事件。

如果你需要在初始布局完成后、可视化树中所有元素都具有非零大小时执行初始化，那么你需要的事件是 Loaded。Page 类为 Loaded 事件附加处理程序是非常常见的。通常，Loaded 事件在 Page 对象的生命周期中只发生一次。我说“通常”是因为如果 Page 对象从其父级（一个 Frame）分离并重新附加，Loaded 事件会再次发生。但除非你刻意使其发生，否则不会这样。另外，Unloaded 事件可以告知你页面是否已从可视化树分离。

每个 FrameworkElement 派生类都有 Loaded 事件。在构建可视化树时，Loaded 事件按顺序沿着可视化树向上发生，以 Page 结束。当 Page 收到 Loaded 事件时，它可以假设所有子元素都已触发了各自的 Loaded 事件，并且一切已正确调整大小。

在 Page 类中处理 Loaded 事件非常常见，以至于一些程序员使用匿名处理程序直接在构造函数中执行 Loaded 处理：

```
public BlankPage()
{
    this.InitializeComponent();

    Loaded += (sender, args) =>
    {
        ...
    };
}
```

有时 Metro 风格应用程序需要知道屏幕方向何时更改。在第 1 章“标记和代码”中，我展示了一个 InternationalHelloWorld 程序，它在横向模式下看起来没问题，但切换到纵向模式后可能会导致文本重叠。出于这个原因，代码隐藏文件在纵向模式下将页面的 FontSize 属性更改为 24：

```
Project: InternationalHelloWorld | File: BlankPage.xaml.cs
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
        SetFont();
        DisplayProperties.OrientationChanged += OnDisplayPropertiesOrientationChanged;
    }

    void OnDisplayPropertiesOrientationChanged(object sender)
    {
        SetFont();
    }

    void SetFont()
    {
        bool isLandscape =
            DisplayProperties.CurrentOrientation == DisplayOrientations.Landscape ||
            DisplayProperties.CurrentOrientation == DisplayOrientations.LandscapeFlipped;
        this.FontSize = isLandscape ? 40 : 24;
    }
}
```

DisplayProperties 类和 DisplayOrientations 枚举定义在 Windows.Graphics.Display 命名空间中。DisplayProperties.OrientationChanged 是一个静态事件，当该事件触发时，静态 DisplayProperties.CurrentOrientation 属性提供当前方向。

Windows.UI.ViewManagement 命名空间中 ApplicationView 类的 ViewStateChanged 事件提供了一些更多信息，包括 snapped 状态，但使用此事件必须等待未来的章节。

## 绑定到 Run？

在第 2 章中，我讨论了数据绑定。数据绑定可以链接两个元素的属性，以便当源属性更改时，目标属性也会更改。当数据绑定消除了对事件处理程序的需求时，它们尤其令人满意。

是否可以将 WhatSize 改写为使用数据绑定而不是 SizeChanged 处理程序？值得一试。

在 WhatSize 项目中，从 BlankPage.xaml.cs 文件中删除 OnPageSizeChanged 处理程序（或者如果你不想对文件造成太大破坏，只需将其注释掉）。在 BlankPage.xaml 文件的根标记中，删除 SizeChanged 属性并为 Page 命名为“page”。然后在两个 Run 对象上设置引用页面 ActualWidth 和 ActualHeight 属性的 Binding 标记扩展：

```
<Page ...
    FontSize="36"
    Name="page">

<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock HorizontalAlignment="Center"
               VerticalAlignment="Top">
        &#x2144;
        <Run Text="{Binding ElementName=page, Path=ActualWidth}" />
        pixels &#x2146;
    </TextBlock>

    <TextBlock HorizontalAlignment="Center"
               VerticalAlignment="Center"
               TextAlignment="Center">
        &#x2145;
        <LineBreak />
        <Run Text="{Binding ElementName=page, Path=ActualHeight}" /> pixels
        <LineBreak />
        &#x2147;
    </TextBlock>
</Grid>
</Page>
```

程序编译正常，运行流畅，没有任何运行时异常。唯一的问题是：数字应该出现的地方什么也没有。

这可能看起来很奇怪，特别是当你将相同的绑定设置为 TextBlock 的 Text 属性而不是 Run 时：

```
<Page ...
    FontSize="36"
    Name="page">

<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock HorizontalAlignment="Center"
               VerticalAlignment="Top"
               Text="{Binding ElementName=page, Path=ActualWidth}" />

    <TextBlock HorizontalAlignment="Center"
               VerticalAlignment="Center"
               TextAlignment="Center"
               Text="{Binding ElementName=page, Path=ActualHeight}" />
</Grid>
</Page>
```

这行得通。它行得太好了，以至于大小显示精确到像素的百万分之一：



当你更改页面的方向或大小时，数字会被更新。这就是数据绑定如此出色的原因。在内部，当源属性发生变化时，数据绑定会收到通知，以便它可以更改目标属性，但应用程序源代码似乎没有事件处理程序和活动部件。

不幸的是，由于放弃了对 Run 的绑定，我们也失去了信息箭头。那么，为什么数据绑定在 TextBlock 的 Text 属性上有效，但在 Run 的 Text 属性上无效呢？

这很简单。数据绑定的目标必须是依赖属性。当你在代码中使用 SetBinding 方法定义数据绑定时，这一事实显而易见。这就是区别：TextBlock 的 Text 属性由 TextProperty 依赖属性支持，但 Run 的 Text 属性不是。它是一个普通的旧属性，不能作为数据绑定的目标。XAML 解析器可能不应该允许在 Run 的 Text 属性上设置绑定，但它确实允许。

在第 4 章中，我将向你展示如何使用 StackPanel 在使用数据绑定的 WhatSize 版本中找回箭头。

## 计时器和动画

有时，Metro 风格的应用程序需要以固定间隔接收周期性事件。例如，时钟应用程序可能需要每秒更新一次显示。DispatcherTimer 类非常适合这项工作。设置计时器间隔，为 Tick 事件设置处理程序，然后开始运行。

下面是数字时钟应用程序的 XAML 文件。它只是一个大的 TextBlock：

```
Project: DigitalClock | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Name="txtblk"
    FontFamily="Lucida Console"
    FontSize="120"
    HorizontalAlignment="Center"
    VerticalAlignment="Center" />
</Grid>
```

代码隐藏文件创建一个间隔为 1 秒的 DispatcherTimer，并在事件处理程序中设置 TextBlock 的 Text 属性。

项目：DigitalClock | 文件：BlankPage.xaml.cs (摘录)

```
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();

        DispatcherTimer timer = new DispatcherTimer();
        timer.Interval = TimeSpan.FromSeconds(1);
        timer.Tick += OnTimerTick;
        timer.Start();
    }

    void OnTimerTick(object sender, object e)
    {
        txtblk.Text = DateTime.Now.ToString("h:mm:ss tt");
    }
}
```

效果如下：

![](img/9d61d99743d35bdf4f16b955a5508be2_98_0.png)

对 Tick 处理程序的调用发生在与用户界面其余部分相同的执行线程中，因此如果程序正在该线程中忙于做某事，这些调用不会中断该工作，并且可能会变得有些不规律，甚至会跳过几个节拍。在多页应用程序中，你可能希望在 OnNavigatedTo 重写中启动计时器，并在 OnNavigatedFrom 中停止它，以避免程序在页面不可见时浪费时间执行工作。

这很好地说明了桌面 Windows 应用程序和 Metro 风格应用程序更新视频显示的方式之间的区别。两种类型的应用程序都使用计时器来实现时钟，但 Metro 风格应用程序不是通过每秒无效化窗口内容来绘制和重绘文本，而是仅通过更改现有元素的某个属性来改变其视觉外观。

你可以将 DispatcherTimer 设置为任意低的间隔，但你无法以快于视频显示帧率的速度收到 Tick 处理程序的调用，该帧率可能是 60 Hz 或大约 17 毫秒的周期。当然，以快于帧率的速度更新视频显示没有意义。在帧率处精确更新显示可以让你获得尽可能平滑的动画。如果你想以这种方式执行动画，请不要使用 DispatcherTimer。更好的选择是静态 CompositionTarget.Rendering 事件，它专门设计为在屏幕刷新之前被调用。

比 CompositionTarget.Rendering 更好的选择是 Windows Runtime 提供的所有动画类。这些类允许你在 XAML 或代码中定义动画，它们有很多选项，并且其中一些在后台线程中执行。

但在我介绍动画类之前——也许即使在介绍之后——CompositionTarget.Rendering 事件也非常适合执行动画。这些动画有时被称为“手动”动画，因为程序本身必须根据经过时间执行一些计算。

下面是一个名为 ExpandingText 的小项目，它在 CompositionTarget.Rendering 事件处理程序中更改 TextBlock 的 FontSize，使文本大小变化。XAML 文件只是实例化一个 TextBlock：

```
Project: ExpandingText | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Name="txtblk"
        Text="Hello, Windows 8!"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
</Grid>
```

在代码隐藏文件中，构造函数只需设置一个事件处理程序即可启动 CompositionTarget.Rendering 事件。传递给该处理程序的第二个参数定义为 object 类型，但实际上是 RenderingEventArgs 类型，它有一个名为 RenderingTime 的 TimeSpan 属性，可让你获取应用程序启动以来的经过时间：

```
Project: ExpandingText | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
        CompositionTarget.Rendering += OnCompositionTargetRendering;
    }
    void OnCompositionTargetRendering(object sender, object args)
    {
        RenderingEventArgs renderingArgs = args as RenderingEventArgs;
        double t = (0.25 * renderingArgs.RenderingTime.TotalSeconds) % 1;
        double scale = t < 0.5 ? 2 * t : 2 - 2 * t;
        txtblk.FontSize = 1 + scale * 143;
    }
```

我稍微对这段代码进行了泛化。对 t 的计算会使其在 4 秒内反复从 0 增加到 1。在同样的 4 秒内，scale 的值从 0 变到 1 再变回 0，因此 FontSize 从 1 变到 144 再变回 1。（代码确保 FontSize 永远不会设置为零，否则会引发异常）当你运行此程序时，一开始可能会看到一点卡顿，因为字体需要以多种不同的大小进行光栅化。但一旦进入节奏，它就相当平滑，而且绝对没有闪烁。

还可以对颜色进行动画，我将向你展示两种不同的方法。第二种方法比第一种更好，但我想在这里说明一个问题，因此下面是 ManualBrushAnimation 项目的 XAML 文件：

```
Project: ManualBrushAnimation | File: BlankPage.xaml (excerpt)
<Grid Name="contentGrid">
    <TextBlock Name="txtblk"
        Text="Hello, Windows 8!"
        FontFamily="Times New Roman"
        FontSize="96"
        FontWeight="Bold"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
</Grid>
```

Grid 和 TextBlock 都没有定义显式画笔。根据动画颜色创建这些画笔是 CompositionTarget.Rendering 事件处理程序的工作：

```
Project: ManualBrushAnimation | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
        CompositionTarget.Rendering += OnCompositionTargetRendering;
    }
    void OnCompositionTargetRendering(object sender, object args)
    {
        RenderingEventArgs renderingArgs = args as RenderingEventArgs;
        double t = (0.25 * renderingArgs.RenderingTime.TotalSeconds) % 1;
        t = t < 0.5 ? 2 * t : 2 - 2 * t;
    }
```

// Background
byte gray = (byte)(255 * t);
Color clr = Color.FromArgb(255, gray, gray, gray);
contentGrid.Background = new SolidColorBrush(clr);

// Foreground
gray = (byte)(255 - gray);
clr = Color.FromArgb(255, gray, gray, gray);
txtblk.Foreground = new SolidColorBrush(clr);
}
}

随着 Grid 的背景颜色从黑色变为白色再变回，TextBlock 的前景颜色从白色变为黑色再变回，两者在中途相遇。

效果不错，但请注意，两个 SolidColorBrush 对象正在以视频显示的帧率（可能是每秒约 60 次）创建，并且这些对象也同样迅速被丢弃。这不是必须的。一种更好的方法是在 XAML 文件中最初创建两个 SolidColorBrush 对象：

```
Project: ManualColorAnimation | File: BlankPage.xaml (excerpt)
<Grid>
    <Grid.Background>
        <SolidColorBrush x:Name="gridBrush" />
    </Grid.Background>

    <TextBlock Text="Hello, Windows 8!"
        FontFamily="Times New Roman"
        FontSize="96"
        FontWeight="Bold"
        HorizontalAlignment="Center"
        VerticalAlignment="Center">
        <TextBlock.Foreground>
            <SolidColorBrush x:Name="txtblkBrush" />
        </TextBlock.Foreground>
    </TextBlock>
</Grid>
```

这些 SolidColorBrush 对象在整个程序运行期间都存在，并且它们被赋予名称，以便从 CompositionTarget.Rendering 处理程序轻松访问：

```
Project: ManualColorAnimation | File: BlankPage.xaml.cs (excerpt)
void OnCompositionTargetRendering(object sender, object args)
{
    RenderingEventArgs renderingArgs = args as RenderingEventArgs;
    double t = (0.25 * renderingArgs.RenderingTime.TotalSeconds) % 1;
    t = t < 0.5 ? t * 2 : t * 2 - 2 * t;

    // Background
    byte gray = (byte)(255 * t);
    gridBrush.Color = Color.FromArgb(255, gray, gray, gray);





```
// Foreground
gray = (byte)(255 - gray);
txtblkBrush.Color = Color.FromArgb(255, gray, gray, gray);
}
```

乍一看，这似乎没什么不同，因为两个 Color 对象正在以视频帧率被创建和丢弃。但这里说对象是不对的，因为 Color 是一个结构体而不是类。更准确地说，是 Color 值。这些 Color 值存储在栈上，而不是需要从堆分配内存。

尽可能避免频繁从堆分配内存，尤其是当这种情况每秒发生 60 次时。但我最喜欢这个例子的一点是，SolidColorBrush 对象在 Windows 运行时合成系统中保持存活的理念。这个程序实际上是深入到那个合成层，更改画笔的一个属性，以便它以不同的方式呈现。

这个程序还说明了依赖属性的部分奇妙之处。依赖属性的设计目的是以非常结构化的方式响应更改。正如你将发现的，Windows 运行时内置的动画设施只能针对依赖属性，而使用 CompositionTarget.Rendering 进行的“手动”动画几乎有相同的限制。幸运的是，TextBlock 的 Foreground 属性和 Grid 的 Background 属性都是 Brush 类型的依赖属性，SolidColorBrush 的 Color 属性也是一个依赖属性。

确实，每当你遇到一个依赖属性时，可能会问自己：“我该如何为其添加动画？” 例如，GradientStop 类中的 Offset 属性是一个依赖属性，你可以为其添加动画以产生一些有趣的效果。

以下是 RainbowEight 项目的 XAML 文件：

```
Project: RainbowEight File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Name="txtblk"
        Text="8"
        FontFamily="Cooper Black"
        FontSize="1"
        HorizontalAlignment="Center">
    </TextBlock>
    <TextBlock Foreground>
    <LinearGradientBrush x:Name="gradientBrush">
        <GradientStop Offset="0.0" Color="Red" />
        <GradientStop Offset="0.14" Color="Orange" />
        <GradientStop Offset="0.28" Color="Yellow" />
        <GradientStop Offset="0.43" Color="Green" />
        <GradientStop Offset="0.57" Color="Blue" />
        <GradientStop Offset="0.71" Color="Indigo" />
        <GradientStop Offset="0.86" Color="Violet" />
        <GradientStop Offset="1.00" Color="Red" />
        <GradientStop Offset="1.14" Color="Orange" />
        <GradientStop Offset="1.28" Color="Yellow" />
        <GradientStop Offset="1.43" Color="Green" />
        <GradientStop Offset="1.57" Color="Blue" />
        <GradientStop Offset="1.71" Color="Indigo" />
        <GradientStop Offset="1.86" Color="Violet" />
        <GradientStop Offset="2.00" Color="Red" />
    </LinearGradientBrush>
    </TextBlock.Foreground>
    </TextBlock>
</Grid>
```

其中许多 GradientStop 对象的 Offset 值高于 1，因此它们不会可见。此外，TextBlock 本身也不太明显，因为它的 FontSize 为 1。但是，在其 Loaded 事件期间，Page 类会获取该微小 TextBlock 的 ActualHeight 并将其保存在一个字段中。然后它启动一个 CompositionTarget.Rendering 事件：

```
Project: RainbowEight | File: BlankPage.xaml (excerpt)
public sealed partial class BlankPage : Page
{
    double txtblkBaseSize; // ie, for 1-pixel FontSize

    public BlankPage()
    {
        this.InitializeComponent();
        Loaded += OnPageLoaded;
    }

    void OnPageLoaded(object sender, RoutedEventArgs args)
    {
        txtblkBaseSize = txtblk.ActualHeight;
        CompositionTarget.Rendering += OnCompositionTargetRendering;
    }

    void OnCompositionTargetRendering(object sender, object args)
    {
        // Set FontSize as large as it can be
        txtblk.FontSize = this.ActualHeight / txtblkBaseSize;

        // Calculate t from 0 to 1 repetitively
        RenderingEventArgs renderingArgs = args as RenderingEventArgs;
        double t = (0.25 * renderingArgs.RenderingTime.TotalSeconds) % 1;

        // Loop through GradientStop objects
        for (int index = 0; index < gradientBrush.GradientStops.Count; index++)
        {
            gradientBrush.GradientStops[index].Offset = index / 7.0 - t;
        }
    }
}
```

在 CompositionTargetRendering 处理程序中，TextBlock 的 FontSize 根据 Page 的 ActualHeight 属性进行增大。它不会是页面的完整高度，因为 TextBlock 的 ActualHeight 包含下降字符和变音符号的空间，但它会尽可能地大，并且在显示切换方向时会发生变化。

此外，CompositionTargetRendering 处理程序还会更改 LinearGradientBrush 的所有 Offset 属性，以实现动画彩虹效果，恐怕这个效果无法在本书的静态页面上完全呈现：

![](img/9d61d99743d35bdf4f16b955a5508be2_104_0.png)

你可能会问：以视频显示的帧率更改 TextBlock 的 FontSize 属性是不是效率低下？为 Page 设置 SizeChanged 处理程序并在那时执行是不是更合理？

也许有一点。但是，依赖属性的另一个特性是，除非属性真正发生更改，否则对象不会注册更改。如果将属性设置为它已经具有的值，则什么都不会发生，你可以通过在 TextBlock 本身上附加 SizeChanged 处理程序来验证这一点。

## 使用面板的布局

Windows 运行时程序通常由一个或多个从 Page 派生的类组成。每个页面都包含一个由父子层次结构连接的元素可视化树。Page 对象只能将其 Content 属性设置为一个子项，但在大多数情况下，这个子项是从 Panel 派生的类的实例。Panel 定义了一个名为 Children 的属性，其类型为 UIElementCollection——一个 UIElement 派生项的集合，包括其他面板。

这些 Panel 派生类构成了 Windows 运行时动态布局系统的核心。当页面的大小或方向发生变化时，面板可以重新组织其子项以最佳方式填充可用空间。每种类型的面板安排其子项的方式不同。例如，Grid 以行和列排列其子项。StackPanel 水平或垂直堆叠其子项。VariableSizedWrapGrid 也水平或垂直堆叠其子项，但如果需要，则会使用额外的行或列，很像 Windows 8 开始屏幕。Canvas 允许其子项位于特定的像素位置。

使布局系统变得复杂的是平衡父项和子项之间冲突的需求。在某种程度上，布局系统需要是“子驱动”的，即每个子项都应该被允许确定自己需要多大，并为自己获取足够的屏幕空间。但布局系统也需要是“父驱动”的。随时，页面的大小都是固定的，不能给可视化树中的后代提供比它可用空间更多的空间。

例如，一个简单的 HTML 页面的宽度是父驱动的，因为它受视频显示或浏览器窗口宽度的限制。但是，页面的高度是子驱动的，因为它取决于页面的内容。如果该高度超过了浏览器窗口的高度，则需要滚动条。

Windows 8 开始屏幕则正好相反：能够垂直容纳的应用程序磁贴数量是父驱动的，因为它基于屏幕高度。此磁贴显示的宽度是子驱动的。如果磁贴水平延伸到屏幕之外，则必须通过滚动将其移入视图中。

## 边框元素

与布局相关的两个最重要的属性是 HorizontalAlignment 和 VerticalAlignment。这些属性由 FrameworkElement 定义，并设置为同名枚举的成员：HorizontalAlignment 和 VerticalAlignment。

如你在第 3 章“基本事件处理”中所见，HorizontalAlignment 和 VerticalAlignment 的默认值不是 Left 和 Top。相反，它们是 HorizontalAlignment.Stretch 和



VerticalAlignment.Stretch。这些默认的 Stretch 设置暗示了父级驱动的布局：元素会自动拉伸以变得与其父级一样大。这并不总是直观可见，但在上一章中，你已经看到 TextBlock 如何拉伸到父级的大小，从而在父级内的任何位置接收所有 Tapped 事件。

当 HorizontalAlignment 或 VerticalAlignment 属性设置为 Stretch 以外的值时，元素会根据其内容自行设置宽度或高度，布局变得更偏向子级驱动。

当你开始向页面添加更多父级和子级时，HorizontalAlignment 和 VerticalAlignment 的重要作用也会变得明显。例如，假设你想显示一个带有边框的 TextBlock。你可能会发现（或许有些沮丧）TextBlock 没有与边框相关的属性。但是，Windows.UI.Xaml.Controls 命名空间包含一个名为 Child 的属性的 Border 元素。因此，你将 TextBlock 放入 Border 中，并将 Border 放入 Grid 中，如下所示：

```
Project: NaiveBorderedText | File: BlankPage.xaml (excerpt)
<Page >
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Border BorderBrush="Red"
BorderThickness="12"
CornerRadius="24"
Background="Yellow">
<TextBlock Text="Hello Windows 8!"
FontSize="96"
Foreground="Blue"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
</Border>
</Grid>
</Page>
```

由 Border 定义的 BorderThickness 属性可以为四个边设置不同的值。只需按左、上、右、下的顺序指定四个不同的值即可。如果只指定两个值，则第一个值应用于左和右，第二个值应用于上和下。CornerRadius 属性定义角的圆度。你可以将其设置为统一值，或按左上、右上、右下、左下的顺序指定四个不同的值。

注意 TextBlock 上设置的 HorizontalAlignment 和 VerticalAlignment 属性。标记看起来合理，但结果可能不是你想要的：

![](img/9d61d99743d35bdf4f16b955a5508be2_107_0.png)

因为 Border 派生自 FrameworkElement，它也具有 HorizontalAlignment 和 VerticalAlignment 属性，且它们的默认值为 Stretch，这会导致 Border 的大小拉伸到与其父级相同。为了获得你可能想要的效果，你需要将 HorizontalAlignment 和 VerticalAlignment 设置从 TextBlock 移动到 Border。

项目：BetterBorderedText | 文件：BlankPage.xaml（节选）

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Border BorderBrush="Red"
BorderThickness="12"
CornerRadius="24"
Background="Yellow"
HorizontalAlignment="Center"
VerticalAlignment="Center">
<TextBlock Text="Hello Windows 8!"
FontSize="96"
Foreground="Blue"
Margin="24" />
</Border>
</Grid>
```

我还通过设置 TextBlock 的 Margin 属性为其添加了四分之一英寸的边距。这会导致 Border 在四边上都比文本大四分之一英寸：

![](img/9d61d99743d35bdf4f16b955a5508be2_108_0.png)

Margin 属性由 FrameworkElement 定义，因此可用于每个元素。该属性的类型为 Thickness（与 BorderThickness 属性的类型相同）——一个具有名为 Left、Top、Right 和 Bottom 的四个属性的结构。Margin 非常适合在元素周围定义一点呼吸空间，使它们不会互相挤在一起，并且在实际 XAML 中经常出现。与 BorderThickness 类似，Margin 可能具有四个不同的值。在 XAML 中，它们按左、上、右、下的顺序出现。只需指定两个值，第一个值应用于左和右，第二个值应用于上和下。

此外，Border 定义了一个 Padding 属性，它与 Margin 类似，只不过它应用于元素的内部而不是外部。尝试从 TextBlock 中删除 Margin 属性，而是在 Border 上设置 Padding。

```xml
<Border BorderBrush="Red"
        BorderThickness="12"
        CornerRadius="24"
        Background="Yellow"
        HorizontalAlignment="Center"
        VerticalAlignment="Center"
        Padding="24">
    <TextBlock Text="Hello Windows 8!"
               FontSize="96"
               Foreground="Blue" />
</Border>
```

结果是一样的。无论哪种情况，TextBlock 上的任何 HorizontalAlignment 或 VerticalAlignment 设置现在都无关紧要了。

出于布局目的，Margin 被视为元素大小的一部分，但除此之外，它完全不受元素控制。例如，元素无法控制其边距的背景颜色。该颜色取决于元素的父级。元素也不会从边距区域获取用户输入。如果你在元素的边距区域轻触，元素的父级将接收 Tapped 事件。

Padding 属性也是 Thickness 类型，但只有少数几个类定义了 Padding 属性：Control、Border、TextBlock、RichTextBlock 和 RichTextBlockOverflow。Padding 属性定义元素内部的一个区域。出于所有目的（包括用户输入），该区域都被视为元素的一部分。

如果你希望 TextBlock 不仅响应文本本身的轻触，还响应文本周围 100 像素区域内的轻触，请将 TextBlock 的 Padding 属性设置为 100，而不是 Margin 属性。

## 矩形和椭圆

如你在第 2 章“XAML 语法”中所见，Windows.UI.Xaml.Shapes 命名空间包含用于呈现矢量图形的类：直线、曲线和填充区域。Shape 类本身派生自 FrameworkElement，并定义了各种属性，包括 Stroke（用于指定呈现直线和曲线所用的画笔）、StrokeThickness 和 Fill（用于指定呈现封闭区域所用的画笔）。

有六个类派生自 Shape。Line、Polyline 和 Polygon 基于坐标点呈现直线，而 Path 使用 Windows.UI.Xaml.Media 中的一系列类来呈现一系列直线、圆弧和贝塞尔曲线。

派生自 Shape 的剩余两个类是 Rectangle 和 Ellipse。尽管名称看起来无害，但这些元素是真正的奇特之处，因为它们在不使用坐标点的情况下定义图形。例如，下面是一小段用于呈现椭圆的 XAML：

项目：SimpleEllipse | 文件：BlankPage.xaml（节选）

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Ellipse Stroke="Red"
        StrokeThickness="24"
        Fill="Blue" />
</Grid>
```

注意椭圆如何填充其容器：

![](img/9d61d99743d35bdf4f16b955a5508be2_110_0.png)

与所有其他 FrameworkElement 派生类一样，Ellipse 的默认 HorizontalAlignment 和 VerticalAlignment 设置为 Stretch，但 Ellipse 最决然地揭示了这些设置的含义。

如果在此 Ellipse 元素上设置非默认的 HorizontalAlignment 或 VerticalAlignment，会发生什么？试试看！椭圆会缩小到消失。它不见了。事实上，很难想象它能有其他合法行为。如果你不希望 Ellipse 或 Rectangle 元素填充其容器，你唯一真正的替代方案是在其上设置显式的 Height 和 Width 值。

Shape 类还定义了一个 Stretch 属性，它与 Image 定义的 Stretch 属性类似。例如，在 SimpleEllipse 程序中，如果将 Stretch 属性设置为 Uniform，你将得到一个水平和垂直半径相等的特殊椭圆。这是一个圆，其直径设置为容器宽度和高度中的较小值。将 Stretch 属性设置为 UniformToFill 也会得到一个圆，但此时直径是容器宽度和高度中的较大值，因此圆的一部分会被裁剪：

![](img/9d61d99743d35bdf4f16b955a5508be2_111_0.png)

你可以使用 HorizontalAlignment 和 VerticalAlignment 属性来控制裁剪哪部分。

Rectangle 与 Ellipse 非常相似，并且与 Border 共享多个特征，尽管属性名称不同：

| Border | Rectangle |
| :--- | :--- |
| BorderBrush | Stroke |
| BorderThickness | StrokeThickness |
| Background | Fill |
| CornerRadius | RadiusX / RadiusY |

Border 与 Rectangle 之间的最大区别在于 Border 具有 Child 属性，而 Rectangle 没有。

## StackPanel 面板

Panel 及其派生类构成了 Windows Runtime 布局系统的核心。Panel 本身只定义了几个属性，但其中一个是 Children，这一点至关重要。Panel 派生类是唯一支持多个子元素的元素类型。

这个类层次结构显示了 Panel 及其一些派生类：

```
Object
    DependencyObject
        UIElement
            FrameworkElement
                Panel
                    Canvas
                    Grid
```



还有其他的，但它们有限制，阻止它们被使用，除非是在 ItemsControl 类型的控件中（我将在未来章节中讨论）。我将把 Grid 留到第 5 章“控件交互”中，这里我将介绍另外三个。

在这些标准面板中，StackPanel 无疑是最易于使用的。顾名思义，它会堆叠其子元素，但默认是垂直方向。子元素可以有不同的高度，但每个子元素只能获得其所需的高度。SimpleVerticalStack 程序展示了具体做法：

项目：SimpleVerticalStack | 文件：BlankPage.xaml（节选）

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel>
        <TextBlock Text="Right-Aligned Text"
            FontSize="48"
            HorizontalAlignment="Right" />
        <Image Source="http://www.charlespetzold.com/pw6/PetzoldJersey.jpg"
            Stretch="None" />
        <TextBlock Text="Figure 1. Petzold heading to the basketball court"
            FontSize="24"
            HorizontalAlignment="Center" />
        <Ellipse Stroke="Red"
            StrokeThickness="12"
            Fill="Blue" />
        <TextBlock Text="Left-Aligned Text"
            FontSize="36"
            HorizontalAlignment="Left" />
    </StackPanel>
</Grid>
```

在 XAML 中，StackPanel 的子元素按顺序列出，它们在屏幕上的显示顺序也是如此：

![](img/9d61d99743d35bdf4f16b955a5508be2_113_0.png)

请注意，我将这个 StackPanel 作为 Grid 的子元素。面板可以嵌套，而且经常被嵌套。在这种情况下，我本可以用 StackPanel 替换 Grid，并在其上设置相同的 Background 属性。

StackPanel 中的每个元素只能获得其所需的高度，但可以拉伸到面板的全宽，这一点由第一个和最后一个 TextBlock（分别右对齐和左对齐）所证明。在垂直 StackPanel 中，子元素上的任何 VerticalAlignment 设置都无关紧要，基本上会被忽略。

请注意，Image 元素的 Stretch 属性设置为 None，以按像素尺寸显示位图。如果保持默认值 Uniform，Image 会被拉伸到 StackPanel 的宽度（与 Page 的宽度相同），其垂直尺寸会按比例增加。这可能导致 Image 下方的所有元素被推到屏幕底部之外，消失不见。

XAML 中还包含一个 Ellipse。它怎么了？和 StackPanel 的所有其他子元素一样，Ellipse 只能获得其所需的垂直空间，而它实际上不需要任何空间，因此会缩小到不可见。如果你希望 Ellipse 可见，请给它至少一个非零的 Height，例如 48：

![](img/9d61d99743d35bdf4f16b955a5508be2_114_0.png)

如果你还将 Ellipse 的 Stretch 属性设置为 Uniform，你会得到一个圆，而不是一个非常宽的椭圆。

这个 StackPanel 占据了整个页面。我怎么知道这一点？在尝试面板时，一种非常有用的技术是给每个面板设置唯一的 Background，以便你可以看到面板在屏幕上占据的区域。例如：

```
<StackPanel Background="Blue">
```

和所有其他 FrameworkElement 派生类一样，StackPanel 也具有 HorizontalAlignment 和 VerticalAlignment 属性。当设置为非默认值时，这些属性会导致 StackPanel 紧贴其内容，变化可能非常显著。以下是 StackPanel 设置为蓝色 Background 以及 Center 的 HorizontalAlignment 和 VerticalAlignment 时的效果：

![](img/9d61d99743d35bdf4f16b955a5508be2_115_0.png)

## 水平堆叠

还可以通过将 `Orientation` 属性设置为 `Horizontal`，使用 `StackPanel` 水平堆叠元素。`SimpleHorizontalStack` 程序展示了一个示例：

项目：SimpleHorizontalStack | 文件：BlankPage.xaml（节选）

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel Orientation="Horizontal"
        VerticalAlignment="Center"
        HorizontalAlignment="Center">
        <TextBlock Text="Rectangle: "
            VerticalAlignment="Center" />
        <Rectangle Stroke="Blue"
            Fill="Red"
            Width="72"
            Height="72"
            Margin="12 0"
            VerticalAlignment="Center" />
        <TextBlock Text="Ellipse: "
            VerticalAlignment="Center" />
        <Ellipse Stroke="Red"
            Fill="Blue"
            Width="72"
            Height="72"
            Margin="12 0"
            VerticalAlignment="Center" />
        <TextBlock Text="Petzold: "
            VerticalAlignment="Center" />
        <Image Source="http://www.charlespetzold.com/pw6/PetzoldJersey.jpg"
            Stretch="Uniform"
            Width="72"
            Margin="12 0"
            VerticalAlignment="Center" />
    </StackPanel>
</Grid>
```

效果如下：

![](img/9d61d99743d35bdf4f16b955a5508be2_116_0.png)

你可能会质疑看似过多的对齐设置。尝试删除所有 VerticalAlignment 和 HorizontalAlignment 设置，结果如下所示：

![](img/9d61d99743d35bdf4f16b955a5508be2_117_0.png)

StackPanel 现在占据了整个页面，每个单独的元素都占据了 StackPanel 的全高。TextBlock 将自身对齐到顶部，其他元素位于中心。将 Panel 的 HorizontalAlignment 和 VerticalAlignment 设置为 Center 可以收紧面板占用的空间，并将其移动到显示区域的中心，如下所示：

![](img/9d61d99743d35bdf4f16b955a5508be2_117_1.png)

StackPanel 的高度现在由其最高元素的高度决定，但所有元素都被拉伸到该高度。要使所有元素相互居中，最简单的方法是给它们都设置 VerticalAlignment 为 Center。

## 带绑定的 WhatSize（以及转换器）

在第 3 章中，我讨论了 WhatSize 程序如何无法容纳数据绑定，因为 Run 类中的 Text 属性不是依赖属性。只有依赖属性才能成为数据绑定的目标。

幸运的是，对于单行文本，你可以在水平 StackPanel 中使用多个 TextBlock 元素来模拟多个 Run 对象。以下是 WhatSizeWithBindings：

项目：WhatSizeWithBindings | 文件：BlankPage.xaml（节选）

```xaml
<Page
    x:Class="WhatSizeWithBindings.BlankPage"
    ...
    FontSize="36"
    Name="page">

    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
        <StackPanel Orientation="Horizontal"
                    HorizontalAlignment="Center"
                    VerticalAlignment="Top">
            <TextBlock Text="&quot;" FontSize="24" />
            <TextBlock Text="{Binding ElementName=page, Path=ActualWidth}" />
            <TextBlock Text=" pixels &#x2014;" />
        </StackPanel>

        <StackPanel HorizontalAlignment="Center"
                    VerticalAlignment="Center">
            <TextBlock Text="&#x2192;" FontSize="24" TextAlignment="Center" />

            <StackPanel Orientation="Horizontal"
                        HorizontalAlignment="Center">
                <TextBlock Text="{Binding ElementName=page, Path=ActualHeight}" />
                <TextBlock Text=" pixels" />
            </StackPanel>
        </StackPanel>

        <TextBlock Text="&#x2194;" FontSize="24" TextAlignment="Center" />
    </StackPanel>
    </Grid>
</Page>
```

请注意，根元素现在被命名为 page，两个数据绑定引用它以获取 ActualWidth 和 ActualHeight 属性。与之前版本相比，最大的优势是不再需要在代码隐藏文件中编写事件处理程序。效果如下：

![](img/9d61d99743d35bdf4f16b955a5508be2_119_0.png)

怎么？你不喜欢它精确到百万分之一像素吗？

当然，问题是 ActualWidth 和 ActualHeight 是双精度浮点值，当这些值转换为字符串以用于 TextBlock 的 Text 属性时，有时就会出现这种情况。

在这种情况下，可以向 Binding 对象提供一小段代码，以便它以你想要的方式执行数据转换。Binding 类有一个名为 Converter 的属性，类型为 IValueConverter，这是一个包含两个方法的接口：Convert（用于从绑定源转换到绑定目标）和 ConvertBack（用于在双向绑定中从目标转换回源）。

要创建自定义转换器，你需要从 IValueConverter 派生一个类并实现这两个方法。以下是一个示例，展示这些方法什么也不做：

```
public class NothingConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, string language)
    {
        return value;
    }

    public object ConvertBack(object value, Type targetType, object parameter, string language)
    {
        return value;
    }
}
```

如果你只以单向模式使用绑定，可以忽略 ConvertBack 方法。在 Convert 方法中，value 参数是来自源的值。在 WhatSize 示例中，这是一个 double。TargetType 是目标的类型——在 WhatSize 示例中，是 string。





如果你正在为 WhatSize 编写一个专门的绑定转换器，用于将浮点数转换为没有小数点的字符串，那么 Convert 方法可以像这样简单：

```csharp
public object Convert(object value, Type targetType, object parameter, string language)
{
    return ((double)value).ToString("F0");
}
```

但更常见的是将绑定转换器进行泛化。例如，让转换器处理任何实现 IFormattable 接口的类型的值参数可能很有用，这包括 double 以及所有其他数值类型和 DateTime。IFormattable 接口定义了一个带有两个参数的 ToString 方法：一个格式字符串和一个实现 IFormatProvider 的对象，后者通常是 CultureInfo 对象。

除了 value 和 targetType，Convert 方法还有 parameter 和 language 参数。它们来自 Binding 类的两个属性，名为 ConverterParameter 和 ConverterLanguage，通常直接在 XAML 文件中设置。这意味着 ToString 的格式规范可以由 Convert 的 parameter 参数提供，并且可以从 language 参数创建 CultureInfo 对象。下面是一种可能性：

Project: WhatSizeWithBindingConverter | File: FormattedStringConverter.cs

```csharp
using System;
using System.Globalization;
using Windows.UI.Xaml.Data;

namespace WhatSizeWithBindingConverter
{
    public class FormattedStringConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, string language)
        {
            if (value is IFormattable &&
                parameter is string &&
                !String.IsNullOrEmpty(parameter as string) &&
                targetType == typeof(string))
            {
                if (String.IsNullOrEmpty(language))
                    return ((IFormattable)value).ToString(parameter as string, null);
                return (value as IFormattable).ToString(parameter as string,
                    new CultureInfo(language));
            }

            return value;
        }

        public object ConvertBack(object value, Type targetType, object parameter, string language)
        {
            return value;
        }
    }
}
```

Convert 方法仅在满足多个条件时才使用 ToString。如果条件不满足，则简单地返回传入的 value 参数作为回退。

在 XAML 文件中，绑定转换器通常定义为资源，以便可以在多个绑定之间共享：

Project: WhatSizeWithBindingConverter | File: BlankPage.xaml (excerpt)

```xml
<Page
    x:Class="WhatSizeWithBindingConverter.BlankPage"
    ...
    FontSize="36"
    Name="page">
<Page.Resources>
    <local:FormattedStringConverter x:Key="stringConverter" />
</Page.Resources>
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel Orientation="Horizontal"
        HorizontalAlignment="Center"
        VerticalAlignment="Top">
        <TextBlock Text="{Binding ElementName=page,
            Path=ActualWidth,
            Converter={StaticResource stringConverter},
            ConverterParameter=F0}" />
        <TextBlock Text=" pixels #d421A6;" />
    </StackPanel>
    <StackPanel HorizontalAlignment="Center"
        VerticalAlignment="Center">
        <TextBlock Text="{Binding ElementName=page,
            Path=ActualHeight,
            Converter={StaticResource stringConverter},
            ConverterParameter=F0}" />
        <TextBlock Text=" pixels" />
    </StackPanel>
    <TextBlock Text="#d421A7;" TextAlignment="Center" />
</Grid>
</Page>
```

显示效果与第 3 章中的原始 WhatSize 程序完全一样。请仔细注意此处的语法：

```xml
<TextBlock Text="{Binding ElementName=page,
    Path=ActualWidth,
    Converter={StaticResource stringConverter},
    ConverterParameter=F0}" />
```

Binding 标记分四行书写，目的是为了清晰（并且为了适应图书页面的页边距），但请注意，Binding 标记扩展包含一个附加的 StaticResource 标记扩展，用于引用绑定转换器资源。两个标记扩展内均不出现引号。

标准 Visual Studio 项目的 Common 文件夹包含两个绑定转换器。BooleanToVisibilityConverter 用于控制 Visibility 属性，该属性的值为 Visibility.Visible 和 Visibility.Collapsed。BooleanNegationConverter 将 true 更改为 false，将 false 更改为 true。

## ScrollViewer 解决方案

如果 StackPanel 中的元素太多无法在屏幕上显示，会发生什么情况？在实际生活中，这种情况经常发生，这就是为什么包含多个元素的 StackPanel 几乎总是放在 ScrollViewer 内部的原因。

ScrollViewer 具有一个名为 Content 的属性，你可以将其设置为任何可能太大而无法在允许的空间内显示的内容——例如一个大的 Image。ScrollViewer 为鼠标用户提供滚动条。否则，你可以直接用手指滚动它。默认情况下，ScrollViewer 还添加了捏合界面，以便你可以使用两个手指放大或缩小内容。如果需要，可以通过将 ZoomMode 属性设置为 Disabled 来禁用此功能。

ScrollViewer 定义了另外几个关键属性。你最常会将 ScrollViewer 用于垂直滚动，例如与垂直 StackPanel 一起使用。因此，VerticalScrollBarVisibility 属性的默认值是枚举成员 ScrollBarVisibility.Visible。此设置并不意味着滚动条始终可见。对于鼠标用户，滚动条仅在鼠标移动到 ScrollViewer 右侧时出现，如果鼠标移开，则会逐渐消失。使用手指滚动时，会出现一个更细的滑块。

水平滚动则不同：HorizontalScrollBarVisibility 属性的默认值是 Disabled，因此你需要将其更改以启用水平滚动。其他两个选项是 Hidden，它允许使用手指滚动但不允许使用鼠标；以及 Auto，如果内容需要滚动，则与 Visible 相同，否则与 Disabled 相同。

StackPanelWithScrolling 程序的 XAML 文件在 ScrollViewer 中包含一个 StackPanel。请注意，FontSize 属性在根标记中基于预定义标识符设置：

Project: StackPanelWithScrolling | File: BlankPage.xaml (excerpt)

```xml
<Page
x:Class="StackPanelWithScrolling.BlankPage"
...
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
FontSize="{StaticResource HeaderMediumFontSize}">
```

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<ScrollViewer>
<StackPanel Name="stackPanel" />
</ScrollViewer>
</Grid>
</Page>
```

现在，代码隐藏文件中所需要的就是为 StackPanel 生成足够多的项目，使它们无法一次全部可见。我们从哪里获得这么多项目？一个方便的解决方案是使用 .NET 反射来获取 Colors 类中定义的所有 141 个静态 Color 属性：

Project: StackPanelWithScrolling | File: BlankPage.xaml.cs (excerpt)

```csharp
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();

        IEnumerable<PropertyInfo> properties =
            typeof(Colors).GetTypeInfo().DeclaredProperties;

        foreach (PropertyInfo property in properties)
        {
            Color clr = (Color)property.GetValue(null);
            TextBlock txtblk = new TextBlock();
            txtblk.Text = String.Format("{0} \x2014 {1:X2}-{2:X2}-{3:X2}-{4:X2}",
                property.Name, clr.A, clr.R, clr.G, clr.B);
            stackPanel.Children.Add(txtblk);
        }
    }
}
```

Windows 8 反射与 .NET 反射的工作方式略有不同。通常，要从 Type 对象中获取任何有趣的信息，你需要调用 Windows 8 扩展方法 GetTypeInfo。返回的 TypeInfo 对象提供了关于 Type 的其他信息。在此程序中，TypeInfo 的 DeclaredProperties 属性以 PropertyInfo 对象的形式获取 Colors 类的所有属性。因为 Colors 类中的所有属性都是静态的，所以可以通过在每个 PropertyInfo 对象上以 null 参数调用 GetValue 来获取这些静态属性的值。每个 TextBlock 获取颜色名称、一个破折号（Unicode 0x2014）和十六进制颜色字节。显示效果如下：


| 颜色 | 值 |
|-------|-------|
| GreenYellow | FF FF AD FF |
| Honeydew | FF F0 FF F0 |
| HotPink | FF FF 69 B4 |
| IndianRed | FF CD 5C 5C |
| Indigo | FF 4B 00 82 |
| Ivory | FF FF FF F0 |
| Khaki | FF F0 E6 8C |
| Lavender | FF E6 E6 FA |
| LavenderBlush | FF FF F0 F5 |
| LawnGreen | FF 7C FC 00 |
| LemonChiffon | FF FF AC CD |
| LightBlue | FF AD D8 E6 |
| LightCoral | FF F0 80 80 |
| LightCyan | FF E0 FF FF |
| LightGoldenrodYellow | FF FA FA D2 |
| LightGray | FF D3 D3 D3 |
| LightGreen | FF 90 EE 90 |
| LightPink | FF FF B6 C1 |
| LightSalmon | FF FA 80 7A |
| LightSeaGreen | FF 20 B2 AA |
| LightSkyBlue | FF 87 CE FA |
| LightSlateGray | FF 77 88 99 |
| LightSlateBlue | FF 80 C4 DE |
| LightYellow | FF FF FF E0 |

当然，你也可以用手指或鼠标滚动它。

在使用该程序的过程中，你会发现 ScrollViewer 对手指移动具有出色的流畅响应，包括惯性和回弹效果。几乎所有滚动需求你都会想使用 ScrollViewer。你会发现，许多带有滚动功能的控件——例如即将在后续章节中介绍的 ListBox 和 GridView——内置了这个 ScrollViewer。如果这个相同的 ScrollViewer 被用在 Windows 8 开始屏幕上，我也不会感到惊讶。

能够同时看到实际颜色以及它们的名称和值，不是很棒吗？这一改进即将推出！

在这本书中，我已经多次向你展示了部分类层次结构。你可能已经发现，每个类的文档仅显示祖先类层次结构，而不显示派生类，因此你可能好奇我是如何为这些页面组装类层次结构的。它们来自分我编写的一个名为 DependencyObjectClassHierarchy 的程序，该程序使用 ScrollViewer 和 StackPanel 来显示所有从 DependencyObject 派生的类。

该 XAML 文件与前一个文件类似，只是我指定了更小的字体：

项目：DependencyObjectClassHierarchy | 文件：BlankPage.xaml（摘录）

```
<Page
    x:Class="DependencyObjectClassHierarchy.BlankPage"
    ...
>
    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
        <ScrollViewer>
            <StackPanel Name="stackPanel" />
        </ScrollViewer>
    </Grid>
</Page>
```

该程序构建一个类及其派生类的树。每个节点是一个特定的类及其直接派生类的集合，因此我向项目中添加了另一个代码文件，用于表示此节点的类：

项目：DependencyObjectClassHierarchy | 文件：ClassAndSubclasses.cs

```
using System;
using System.Collections.Generic;
namespace DependencyObjectClassHierarchy
{
    class ClassAndSubclasses
    {
        public ClassAndSubclasses(Type parent)
        {
            this.Type = parent;
            this.Subclasses = new List<ClassAndSubclasses>();
        }
        public Type Type { protected set; get; }
        public List<ClassAndSubclasses> Subclasses { protected set; get; }
    }
}
```

正如可以使用反射获取类定义的所有属性一样，你也可以使用反射获取程序集中定义的所有公共类。这些类可从 Assembly 对象的 ExportedTypes 属性中获得。这是简单的部分。困难的部分是获取你需要的所有 Assembly 对象。从概念上讲，Windows Runtime 中的每个命名空间都与同名的程序集相关联。如果你知道在特定程序集中定义的某个类，则定义该类的程序集可从该类的 TypeInfo 对象的 Assembly 属性中获得。

为了编写这个程序，我必须找出哪些命名空间包含从 DependencyObject 派生的类，然后从每个命名空间中选取一个示例类。这就是这里长长的 AddToClassList 调用列表的目的（我不能保证我全部都包含了）：

项目：DependencyObjectClassHierarchy | 文件：BlankPage.xaml.cs（摘录）

```
public sealed partial class BlankPage : Page
{
    Type rootType = typeof(DependencyObject);
    TypeInfo rootTypeInfo = typeof(DependencyObject).GetTypeInfo();
    List<Type> classes = new List<Type>();
    Brush highlightBrush;
    public BlankPage()
    {
        this.InitializeComponent();
        highlightBrush = this.Resources["ControlHighlightBrush"] as Brush;
        // Accumulate all the classes that derive from DependencyObject
        AddToClassList(typeof(Windows.UI.Xaml.DependencyObject));
        AddToClassList(typeof(Windows.UI.Xaml.Automation.Peers.AppBarAutomationPeer));
        AddToClassList(typeof(Windows.UI.Xaml.Automation.Provider.IRawElementProviderSimple));
        AddToClassList(typeof(Windows.UI.Xaml.Controls.Button));
        AddToClassList(typeof(Windows.UI.Xaml.Controls.Primitives.ButtonBase));
        AddToClassList(typeof(Windows.UI.Xaml.Data.Binding));
        AddToClassList(typeof(Windows.UI.Xaml.Input.FocusManager));
        AddToClassList(typeof(Windows.UI.Xaml.Input.FocusManager));
        AddToClassList(typeof(Windows.UI.Xaml.Media.Brush));
        AddToClassList(typeof(Windows.UI.Xaml.Media.Animation.BackEase));
        AddToClassList(typeof(Windows.UI.Xaml.Media.Imaging.BitmapImage));
        AddToClassList(typeof(Windows.UI.Xaml.Printing.PrintDocument));
        AddToClassList(typeof(Windows.UI.Xaml.Shapes.Ellipse));

        // Sort them alphabetically by name
        classes.Sort((t1, t2) =>
        {
            return String.Compare(t1.GetTypeInfo().Name, t2.GetTypeInfo().Name);
        });

        // Put all these sorted classes into a tree structure
        ClassAndSubclasses rootClass = new ClassAndSubclasses(rootType);
        AddToTree(rootClass, classes);

        // Display the tree using TextBlock's added to StackPanel
        Display(rootClass, 0);
    }
}
```

```
void AddToClassList(Type sampleType)
{
    Assembly assembly = sampleType.GetTypeInfo().Assembly;

    foreach (Type type in assembly.ExportedTypes)
    {
        TypeInfo typeInfo = type.GetTypeInfo();

        if (typeInfo.IsPublic && rootTypeInfo.IsAssignableFrom(typeInfo))
            classes.Add(type);
    }
}
```

```
void AddToTree(ClassAndSubclasses parentClass, List<Type> classes)
{
    foreach (Type type in classes)
    {
        Type baseType = type.GetTypeInfo().BaseType;

        if (baseType == parentClass.Type)
        {
            ClassAndSubclasses subClass = new ClassAndSubclasses(type);
            parentClass.Subclasses.Add(subClass);

            AddToTree(subClass, classes);
        }
    }
}
```

```
void Display(ClassAndSubclasses parentClass, int indent)
{
    TypeInfo typeInfo = parentClass.Type.GetTypeInfo();

    // Create TextBlock with name
    TextBlock txtblk = new TextBlock();
    txtblk.Inlines.Add(new Run { Text = new string(' ', 8 * indent) });
    txtblk.Inlines.Add(new Run { Text = typeInfo.Name });

    // Indicate if the class is sealed
    if (typeInfo.IsSealed)
    {
        txtblk.Inlines.Add(new Run
        {
            Text = " (sealed)",
            Foreground = highlightBrush
        });
    }

    // Indicate if the class can't be instantiated
    IEnumerable<ConstructorInfo> constructorInfos = typeInfo.DeclaredConstructors;
    int publicConstructorCount = 0;

    foreach (ConstructorInfo constructorInfo in constructorInfos)
    {
        if (constructorInfo.IsPublic)
        {
            publicConstructorCount += 1;
        }
    }

    if (publicConstructorCount == 0)
    {
        txtblk.Inlines.Add(new Run
        {
            Text = " (non-instantiable)",
            Foreground = highlightBrush
        });
    }

    // Add to the StackPanel
    stackPanel.Children.Add(txtblk);

    // Call this method recursively for all subclasses
    foreach (ClassAndSubclasses subclass in parentClass.Subclasses)
    {
        Display(subclass, indent + 1);
    }
}
```

请注意，每个类的 TextBlock 是通过向其 Inlines 集合添加 Run 项来构建的。

为类层次结构显示其他信息有时很有用，因此程序还会检查类是否标记为 sealed 以及是否可以实例化。在 Windows Presentation Foundation 和 Silverlight 中，无法实例化的类通常定义为 abstract。在 Windows Runtime 中，它们则使用 protected 构造函数。

以下是带有 Panel 派生类的类层次结构部分：


![](img/9d61d99743d35bdf4f16b955a5508be2_128_0.png)

## 布局的怪异与正常？

假设你有一个 StackPanel，并决定其中的一项应该是一个包含另一个 StackPanel 的 ScrollViewer。为了确定这种情况下可能发生的情况，你可以尝试 StackPanelWithScrolling 项目，并像这样更改 XAML 文件：

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel>
        <ScrollViewer>
            <StackPanel Name="stackPanel" />
        </ScrollViewer>
    </StackPanel>
</Grid>
```

当你尝试时，你会发现它不起作用。你无法滚动。发生了什么？

熟悉布局机制是成为一名熟练的 Windows Runtime 开发人员的重要部分，而建立这种熟悉度的最佳方法是编写自己的 Panel 派生类。这项工作将在未来的章节中等待我们。

这里的冲突源于 StackPanel 和 ScrollViewer 计算所需高度的不同方式。StackPanel 根据其所有子项的总高度计算所需高度。在垂直维度（默认情况下），StackPanel 完全由子项驱动。为了计算总高度，它为每个子项提供无限高度。（当你编写自己的 Panel 派生类时，你会看到我不是在比喻或抽象地说话。Double.PositiveInfinity 值实际上会发挥作用！）子项根据其自然大小计算所需高度来响应。StackPanel 将这些高度相加以计算其自身的所需高度。

然而，ScrollViewer 的高度是由父项驱动的。它的高度仅为其父项提供的高度，在我们的简单示例中，这一直是 Grid 的高度，即 Page 的高度，即窗口的高度。ScrollViewer 能够确定如何滚动其内容，因为它知道其子项（通常是 StackPanel）的高度与其自身高度之间的差异。

现在将一个垂直滚动的 ScrollViewer 作为垂直 StackPanel 的子项。为了确定此 ScrollViewer 子项的所需大小，StackPanel 为其提供无限高度。ScrollViewer 到底想要多高？ScrollViewer 的高度现在由子项驱动而非父项驱动，其所需高度是其子项的高度，即内部 StackPanel 的总高度，即该 StackPanel 中所有子项的累积总高度。

从 ScrollViewer 的角度来看，其高度与其内容的高度相同，这意味着没有什么可滚动的。

换句话说，当一个垂直滚动的 ScrollViewer 被放置在垂直 StackPanel 中时，失去滚动能力是完全预期的行为！

这里还有一个看似奇怪但实际上非常正常的布局奇观：尝试给一个 TextBlock 提供一段很长的文本进行显示，并将 TextWrapping 属性设置为 Wrap。在大多数情况下，文本会像我们预期的那样换行。现在将该 TextBlock 放入 Orientation 属性设置为 Horizontal 的 StackPanel 中。为了确定 TextBlock 需要多宽，StackPanel 为其提供无限宽度，作为对该无限宽度的响应，TextBlock 停止换行文本。

在 WhatSizeWithBindings 和 WhatSizeWithBindingConverter 中，你看到水平 StackPanel 可以有效地串联 TextBlock 元素，其中一个在其 Text 属性上具有绑定。但是，你不能将此技术用于一段换行文本，因为文本在水平 StackPanel 中永远不会换行。如果你需要在段落中串联不同的文本字符串，你需要使用一个带有 Inlines 集合的单个 TextBlock。如果一段文本需要设置为变量数据项，你不能使用绑定，因为 Run 的 Text 属性没有依赖属性支持。你需要从代码中设置该项。

因为垂直 StackPanel 具有有限宽度，它是承载换行文本的 TextBlock 元素的理想宿主，如你接下来将看到的。

## 制作电子书

放入垂直 StackPanel 的 TextBlock 项可以将其 TextWrapping 属性设置为 Wrap，这意味着它可以是一个完整的段落，而不仅仅是一两个词。Image 元素也可以放入同一个 StackPanel，结果可以是一本简单的图文电子书。

在著名的 Project Gutenberg 网站上，我找到了 Beatrix Potter 经典儿童书籍《汤姆猫的故事》（The Tale of Tom Kitten）的图文版（http://www.gutenberg.org/ebooks/14837），因此我创建了一个名为 TheTaleOfTomKitten 的 Visual Studio 项目，并创建了一个名为 Images 的文件夹。从 Project Gutenberg 的书籍 HTML 版本中，很容易以下载所有插图，形式为 JPEG 文件。这些文件的名称类似于 tomxx.jpg，其中 xx 是该插图出现的书籍原始页码。然后，我在 Visual Studio 项目中将所有 28 个 JPEG 文件添加到 Images 文件夹中。

其余大部分工作涉及 BlankPage.xaml 文件。书中的每个段落都变成了一个 TextBlock，我将这些 TextBlock 与引用 Images 文件夹中 JPEG 文件的 Image 元素交错排列。

然而，我觉得有必要在某种程度上偏离 Project Gutenberg HTML 文件中文本和图像的顺序。Internet Archive 网站上《汤姆猫的故事》原版的 PDF（http://archive.org/details/taleoftomkitten00pottuoft）揭示了 Miss Potter 的插图如何与书籍文本相关联。有两种模式：

- 1. 文本出现在对页（左侧页，偶数页），并伴有插图出现在奇页（右侧页，奇数页）。
- 2. 文本出现在奇页，并伴有插图出现在对页。

将这本分页书籍改编为连续格式需要改变第二本书中文本和图像的顺序，使文本出现在伴随插图之前。这就是为什么你会在 XAML 文件中看到一些页面交换。

鉴于有大量的 TextBlock 和 Image 元素，样式似乎几乎是必不可少的：

项目:TheTaleOfTomKitten | 文件: BlankPage.xaml (摘录)

```
<Page.Resources>
<Style x:Key="commonTextStyle" TargetType="TextBlock">
<Setter Property="FontFamily" Value="Century Schoolbook" />
<Setter Property="FontSize" Value="36" />
<Setter Property="Foreground" Value="Black" />
<Setter Property="Margin" Value="0 12" />
</Style>
<Style x:Key="paragraphTextStyle" TargetType="TextBlock"
BasedOn="{StaticResource commonTextStyle}">
<Setter Property="TextWrapping" Value="Wrap" />
</Style>
<Style x:Key="frontMatterTextStyle" TargetType="TextBlock"
BasedOn="{StaticResource commonTextStyle}">
<Setter Property="TextAlignment" Value="Center" />
</Style>
<Style x:Key="imageStyle" TargetType="Image">
<Setter Property="Stretch" Value="None" />
<Setter Property="HorizontalAlignment" Value="Center" />
</Style>
</Page.Resources>
```

注意 Margin 值，它在段落之间提供了一点间距。每个 TextBlock 元素引用 paragraphTextStyle（用于书籍的实际段落）或 frontMatterTextStyle（用于书籍前面出现的所有标题和其他信息）。我本可以通过简单地删除 x:Key 属性并从 Image 元素中删除 Style 属性，使 Image 元素的样式成为隐式样式。

构成前言的许多 TextBlock 元素都有各种本地 FontSize 设置。书籍通常使用黑色油墨印在白色页面上，因此我将 TextBlock 的 Foreground 硬编码为黑色，并将 Grid 的 Background 设置为白色。为了将文本限制在合理的行长度内，StackPanel 被赋予 640 的 MaxWidth 并在 ScrollViewer 中居中。以下是交替的 TextBlock 元素和 Image 元素的小片段：

```
Project: TheTaleOfTomKitten | File: BlankPage.xaml (excerpt)
<Grid Background="White">
<ScrollViewer>
<StackPanel MaxWidth="640"
HorizontalAlignment="Center">
...
<-- pg. 38 -->
<TextBlock Style="{StaticResource paragraphTextStyle}">
&#x2003;&#x2003;Mittens laughed so that she fell off the
wall. Moppet and Tom descended after her; the pinafores
and all the rest of Tom's clothes came off on the way down.
</TextBlock>
<TextBlock Style="{StaticResource paragraphTextStyle}">
&#x2003;&#x2003;&#x2003;"Come! Mr. Drake Puddle-Duck," said Moppet
-- "Come and help us to dress him! Come and button up Tom!"
</TextBlock>
<Image Source="Images/tom39.jpg" Style="{StaticResource imageStyle}" />
<-- pg. 41 -->
<TextBlock Style="{StaticResource paragraphTextStyle}">
&#x2003;&#x2003;&#x2003;Mr. Drake Puddle-Duck advanced in a slow
sideways manner, and picked up the various articles.
</TextBlock>
<Image Source="Images/tom40.jpg" Style="{StaticResource imageStyle}" />
...
</StackPanel>
</ScrollViewer>
</Grid>
```

每个段落开头的两个 &#x2003; 字符是 em 空格。这些提供首行缩进，不幸的是，这是 TextBlock 属性不提供的功能。

你可以以横向或纵向模式阅读这本书：


塔比莎太太给莫佩特和米滕斯穿上干净的围裙和胸衣；然后她从抽屉柜里拿出各种优雅而不舒适的衣服，给她的儿子托马斯打扮一番。

![](img/9d61d99743d35bdf4f16b955a5508be2_132_0.png)

汤姆·小猫非常肥胖，而且他长大了；好几颗纽扣崩开了。他母亲又把它们缝了上去。

![](img/9d61d99743d35bdf4f16b955a5508be2_132_1.png)

## 更花哨的 StackPanel 项目

我之前提到过，我会向你展示一个程序，该程序显示所有141个可用的Windows运行时颜色，以及它们的名称和RGB值。我的第一个示例名为ColorList1，但让我们先从完成程序的屏幕截图开始，以便你可以看到目标：

![](img/9d61d99743d35bdf4f16b955a5508be2_133_0.png)

该程序总共包含283个StackPanel元素。141种颜色中的每一种都有一对：一个垂直StackPanel是两个TextBlock元素的父级，一个水平StackPanel是一个Rectangle和垂直StackPanel的父级。然后，所有水平StackPanel元素都是ScrollViewer中主垂直StackPanel的子级。XAML文件负责居中该StackPanel：

项目：ColorList | 文件：BlankPage.xaml（摘录）

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <ScrollViewer>
        <StackPanel Name="StackPanel"
            HorizontalAlignment="Center" />
    </ScrollViewer>
</Grid>
```

在枚举Colors类的静态属性时，代码隐藏文件中的构造函数为每个项构建嵌套的StackPanel元素：

项目：ColorList | 文件：BlankPage.xaml（摘录）

```csharp
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();

        IEnumerable<PropertyInfo> properties = typeof(Colors).GetTypeInfo().DeclaredProperties;

        foreach (PropertyInfo property in properties)
        {
            Color clr = (Color)property.GetValue(null);

            StackPanel vertStackPanel = new StackPanel
            {
                VerticalAlignment = VerticalAlignment.Center
            };
            TextBlock txtblkName = new TextBlock
            {
                Text = property.Name,
                FontSize = 24
            };
            vertStackPanel.Children.Add(txtblkName);

            TextBlock txtblkRgb = new TextBlock
            {
                Text = String.Format("{0:X2}-{1:X2}-{2:X2}-{3:X2}",
                                     clr.A, clr.R, clr.G, clr.B),
                FontSize = 18
            };
            vertStackPanel.Children.Add(txtblkRgb);

            StackPanel horzStackPanel = new StackPanel
            {
                Orientation = Orientation.Horizontal
            };

            Rectangle rectangle = new Rectangle
            {
                Width = 72,
                Height = 72,
                Fill = new SolidColorBrush(clr),
                Margin = new Thickness(6)
            };

            horzStackPanel.Children.Add(rectangle);
            horzStackPanel.Children.Add(vertStackPanel);
            stackPanel.Children.Add(horzStackPanel);
        }
    }
}
```

现在，这段代码本身并没有什么真正的问题，只是有很多更好的做法，而我所说的“更好”并不是指更快或更高效，而是指更简洁、更优雅——最重要的是——更易于维护和修改。

让我们来看看更好的解决方案，但同时要意识到，我不会在未来的一章之前完成这个示例，在那里你将看到不仅更好的做法，而且最好的做法。

改进这个程序的关键是将那些颜色项目——嵌套的StackPanel、TextBlock和Rectangle——用XAML来表达。乍一看，这似乎不可能。我们不能把这个XAML放在BlankPage.xaml文件中，因为除非我们实际粘贴141份副本，否则无法告诉XAML制作141个该项目的实例，而且我猜我们都同意那将是最糟糕的做法。

ColorList2程序展示了如何做到这一点。创建项目后，我在解决方案资源管理器中右键单击项目名称，选择“添加新建项”。在“添加新建项”对话框中，我选择了“用户控件”，并将其命名为ColorItem.xaml。此过程会创建一对文件：

ColorItem.xaml附带一个代码隐藏文件ColorItem.xaml.cs。

Visual Studio创建的ColorItem.xaml.cs文件在ColorList2命名空间中定义了一个从UserControl派生的ColorItem类：

```csharp
namespace ColorList2
{
    public sealed partial class ColorItem : UserControl
    {
        public ColorItem()
        {
            this.InitializeComponent();
        }
    }
}
```

Visual Studio创建的ColorItem.xaml文件用XAML表达了相同的内容：

```xml
<UserControl
    x:Class="ColorList2.ColorItem"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:ColorList2"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300"
    d:DesignWidth="400">
    <Grid>
    </Grid>
</UserControl>
```

你实际上之前已经见过UserControl类了，因为Page派生自UserControl。这里的“用户”指的不是你的应用程序的最终用户，而是你，程序员。从UserControl派生是你（程序员）创建自定义控件的最简单方法，因为你可以在这个XAML文件中定义控件的可视效果。UserControl定义了一个名为Content的属性，这也是该类的内容属性，因此你在UserControl标签内添加的任何内容都会设置为这个Content属性。

不要担心ColorItem.xaml文件中的d:DesignHeight和d:DesignWidth属性。那些是用于Microsoft Expression Blend的。此控件的实际大小取决于其内容。

下一步是在此ColorItem.xaml文件中定义颜色项目的可视效果：

项目 ColorList2 | 文件：ColorItem.xaml（摘录）

```xml
<UserControl
    x:Class="ColorList2.ColorItem" ... >
    <Grid>
        <StackPanel Orientation="Horizontal">
            <Rectangle Name="rectangle"
                       Width="72"
                       Height="72"
                       Margin="6" />
            <StackPanel VerticalAlignment="Center">
                <TextBlock Name="txtblkName"
                           FontSize="24" />
                <TextBlock Name="txtblkRgb"
                           FontSize="18" />
            </StackPanel>
        </StackPanel>
    </Grid>
</UserControl>
```

它与ColorList1中在代码中定义的相同元素层次结构，但现在实际上很容易读取。Rectangle和两个TextBlock元素都有名称，因此可以在代码隐藏文件中引用它们：

项目：ColorList1 | 文件：ColorItem.xaml.cs（摘录）

```csharp
public sealed partial class ColorItem : UserControl
{
    public ColorItem(string name, Color clr)
    {
        this.InitializeComponent();

        rectangle.Fill = new SolidColorBrush(clr);
        txtblkName.Text = name;
        txtblkRgb.Text = String.Format("{0:X2}-{1:X2}-{2:X2}-{3:X2}",
                                        clr.A, clr.R, clr.G, clr.B);
    }
}
```

代码隐藏文件定义了一个接受颜色名称和Color值作为参数的构造函数。它使用这些参数来设置Rectangle和两个TextBlock元素的相应属性。

让我警告你，在UserControl派生类中定义参数化构造函数是非常不寻常的。一个好得多的方法是改为定义属性，但我现在不想这样做，因为这些属性实际上应该是依赖属性，而这目前太复杂了。

如果没有无参数构造函数，这个ColorItem类就无法在XAML中实例化。但对于这个程序来说没关系，因为我不会尝试在XAML中实例化它。ColorList2项目的BlankPage.xaml文件与ColorList1的看起来相同。不同之处在于代码隐藏文件的简洁性：

项目：ColorList2 | 文件：BlankPage.xaml.cs（摘录）

```csharp
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();

        IEnumerable<PropertyInfo> properties = typeof(Colors).GetTypeInfo().DeclaredProperties;

        foreach (PropertyInfo property in properties)
        {
            Color clr = (Color)property.GetValue(null);
            ColorItem clrItem = new ColorItem(property.Name, clr);
            stackPanel.Children.Add(clrItem);
        }
    }
}
```

每个ColorItem都使用名称和Color进行实例化，然后添加到StackPanel中。

## 创建Windows运行时库

让我们创建这个程序的另一个版本，但这次ColorItem类将位于一个可以与其他项目共享的库中。

你可以创建一个仅包含库项目的Visual Studio解决方案，但对于新库来说，这样做很少见。在开发库中的代码时，你想对其进行测试，在同一个解决方案中拥有一个应用程序项目对此很有帮助。通常的做法是与应用程序一起开发库，然后在需要时稍后共享这些库。

所以让我们创建一个名为ColorList3的新应用程序项目。在解决方案资源管理器中，通过右键单击解决方案名称并选择“添加新建项目”将库项目添加到解决方案中。（或者从“文件”菜单中选择“添加新建项目”。）在“添加新建项目”对话框中，左侧选择Visual C#和Windows Metro风格，在可用模板中选择类库。

通常，库有一个由句点分隔的多级名称。这个名称也成为该项目的默认命名空间。库名称通常以公司名称（或其等价物）开头，因此对于此示例，我选择了库名称Petzold.Windows8.Controls。

在新库中，Visual Studio会自动创建一个名为Class1.cs的文件，但你可以将其删除。现在右键单击库项目并选择“添加新建项”，在“添加新建项”对话框中，选择“用户控件”并将其命名为ColorItem。我决定将此ColorItem的可视效果稍微增强，超出你之前见过的那个：

解决方案：ColorList3 | 项目：Petzold.Windows8.Controls | 文件：ColorItem.xaml（摘录）

```xml
<UserControl ... >
    <Grid>
        <Border BorderBrush="{StaticResource ApplicationTextBrush}"
                BorderThickness="1"
                Width="336"
                Margin="6">


```
<StackPanel Orientation="Horizontal">
    <Rectangle Name="Rectangle"
               Width="72"
               Height="72"
               Margin="6" />
    <StackPanel VerticalAlignment="Center">
        <TextBlock Name="txtBlkName"
                   FontSize="24" />
        <TextBlock Name="txtBlkRgb"
                   FontSize="18" />
    </StackPanel>
</StackPanel>
</Border>
</Grid>
</UserControl>
```

请注意，我为它添加了一个带有显式 Width 属性和 Margin 的 Border。我根据最长的颜色名称（LightGoldenrodYellow）经验性地选择了这个宽度。还请注意，BorderBrush 被设置为一个预定义的标识符，在浅色主题下为黑色，在深色主题下为白色。主题是在应用程序而非库上设置的——事实上，库没有用于设置主题的 App 类——因此此画笔将基于使用 ColorItem 的应用程序的主题。

我们仍然没有涉及 ColorList3 应用程序项目。尽管它们在同一个解决方案中，但此应用程序项目需要引用该库，因此请右键单击 ColorList3 项目下的 References 项并选择 Add Reference。在 Reference Manager 对话框中，左侧选择 Solution（表示您希望在同一解决方案中获取程序集），单击 Petzold.Windows8.Controls，然后单击 OK。

将这两个项目放在同一个解决方案中有一个明显的优势：每当您生成 ColorList3 时，如果 Petzold.Windows8.Controls 库不是最新的，Visual Studio 也会重新生成它。

ColorList3 中的 BlankPage.xaml 文件与前两个项目中的相同。代码隐藏文件需要为库添加 using 指令，但除此之外它与 ColorList2 相同：

```
Project: ColorList3 | File: BlankPage.xaml.cs
using System.Collections.Generic;
using System.Reflection;
using System.Windows.UI;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls;
using Petzold.Windows8.Controls;
namespace ColorList3
{
    public sealed partial class BlankPage : Page
    {
        public BlankPage()
        {
            this.InitializeComponent();
        }
    }
}
```

```
IEnumerable<PropertyInfo> properties =
    typeof(Colors).GetTypeInfo().DeclaredProperties;

foreach (PropertyInfo property in properties)
{
    Color clr = (Color)property.GetValue(null);
    ColorItem clrItem = new ColorItem(property.Name, clr);
    stackPanel.Children.Add(clrItem);
}
}
}
```

![](img/9d61d99743d35bdf4f16b955a5508be2_139_0.png)

## 包装替代方案

现在让我们在另一个项目中使用该库。有三种方法可以做到这一点

- 方法 1：将新的应用程序项目添加到现有库所在的同一解决方案中：在本示例中为 ColorList3 解决方案。这是最简单的方法，如果两个应用程序之间存在某种关联，这当然是有意义的。

相反，我将使用另外两种方法中的一种。这两种方法都涉及创建一个新的解决方案和应用程序项目，我将其命名为 ColorWrap。此项目需要引用 Petzold.Windows8.Controls 库。

- 方法 2：右键单击 ColorWrap 项目中的 References 项，并选择 Add Reference。在 Reference Manager 的左侧列中选择 Browse，然后单击右下角的 Browse 按钮。这将允许您浏览到 Petzold.Windows8.Controls.dll 文件所在的目录位置（即 ColorList3 解决方案中 Petzold.Windows8.Controls 项目的 bin/Debug 目录），然后您可以选择该 DLL。

此方法的缺点在于，您假设库已经完成并最终定型，且不需要进行任何更改。您引用的是 DLL 而不是带有源代码的项目。然而，根据我的经验，此方法的真正重大缺点是，当涉及 XAML 文件时，它与当前版本的 Windows 8 配合使用并不完全正常。

这就留给了我们：

- 方法 3：在 ColorWrap 解决方案中，右键单击解决方案名称并选择 Add an Existing Project。您要添加的现有项目是该库。在 Add Existing Project 对话框中，导航到 Petzold.Windows8.Controls.csproj 文件。这是 Visual Studio 在 ColorList3 解决方案中维护的 C# 项目文件。选择该项目。该项目不会被复制！相反，仅创建对该库项目的引用。无论如何，Visual Studio 仍然可以确定库是否需要重新生成，并在必要时执行该重新生成。

现在 Petzold.Windows8.Controls 项目已成为 ColorWrap 解决方案的一部分，但 ColorWrap 应用程序项目仍然需要引用该库。右键单击 ColorWrap 项目下的 References 部分，并从解决方案中选择该库，就像您在 ColorList3 中所做的那样。

您可能正在运行两个 Visual Studio 实例，也许分别加载了 ColorList3 和 ColorWrap 解决方案，两者都允许您对 Petzold.Windows8.Controls 库进行更改。只要在更改后保存或编译，这通常没问题。如果同一文件在两个 Visual Studio 实例中都打开，并且您对该文件进行了更改，则当该文件保存到磁盘时，另一个 Visual Studio 实例会通知您有更改。

在完成这些初步工作后，让我们专注于 ColorWrap 程序，它演示了如何使用 VariableSizedWrapGrid 面板显示这些颜色。尽管这个面板的名字如此，但它实际上希望所有项目都具有相同的大小，这就是为什么我在 ColorItem 的 Border 中添加了显式 Width 的原因。

与 StackPanel 类似，VariableSizedWrapGrid 有一个 Orientation 属性，默认值为 Vertical。Children 集合中的第一个项目显示在一列中。不同之处在于 VariableSizedWrapGrid 将使用多个列，就像 Windows 8 开始屏幕一样。这意味着默认的 VariableSizedWrapGrid 必须水平滚动，因此必须相应地设置 ScrollViewer 属性。以下是 XAML 文件：

项目：ColorWrap | 文件：BlankPage.xaml（节选）

```
<Grid Background="StaticResource ApplicationPageBackgroundBrush">
    <ScrollViewer HorizontalScrollBarVisibility="Visible"
        VerticalScrollBarVisibility="Disabled">
        <VariableSizedWrapGrid Name="wrapPanel" />
    </ScrollViewer>
</Grid>
```

代码隐藏文件与之前的程序类似，只不过现在它将项目放入 wrapPanel 中：

```
Project: ColorWrap | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();

        IEnumerable<PropertyInfo> properties = typeof(Colors).GetTypeInfo().DeclaredProperties;

        foreach (PropertyInfo property in properties)
        {
            Color clr = (Color)property.GetValue(null);
            ColorItem clrItem = new ColorItem(property.Name, clr);
            wrapPanel.Children.Add(clrItem);
        }
    }
}
```

效果如下：

![](img/9d61d99743d35bdf4f16b955a5508be2_141_0.png)

### 画布和附加属性

本章将讨论的最后一个 Panel 派生类是 Canvas。从某种意义上说，Canvas 是最“传统”的面板类型，因为它允许您将元素定位到精确的像素位置。但是，如果您在 UIElement 和 FrameworkElement 定义的属性中搜索 Location、Position、X 或 Y，却找不到这样的属性。这样的属性不存在，因为它不具备广义适用性。迄今为止，我们在定位元素时无需指定像素位置，唯一需要这样做的时候是当元素是 Canvas 的子元素时。

出于这个原因，Canvas 本身定义了用于相对于自身定位元素的属性。这些属性是一种非常特殊的属性，称为附加属性，是依赖属性的子集。一个类（本示例中的 Canvas）定义的附加属性实际上是设置在其他类的实例上的（本例中为 Canvas 的子元素）。设置附加属性的对象不需要知道该属性的作用或来源。

让我们看看这是如何工作的。TextOnCanvas 项目有一个 XAML 文件，其中在标准 Grid 内包含一个 Canvas。（您也可以用 Canvas 替换 Grid。）Canvas 包含三个

```
Project: TextOnCanvas | File: BlankPage.xaml (excerpt)
<Page
  x:Class="TextOnCanvas.BlankPage"
  FontSize="48">

  <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Canvas>
      <TextBlock Text="Text on Canvas at (0, 0)"
                 Canvas.Left="0"
                 Canvas.Top="0" />

      <TextBlock Text="Text on Canvas at (200, 100)"
                 Canvas.Left="200"
                 Canvas.Top="100" />

      <TextBlock Text="Text on Canvas at (400, 200)"
                 Canvas.Left="400"
                 Canvas.Top="200" />
    </Canvas>
  </Grid>
</Page>
```

以下是（相当平淡无奇的）结果：


画布 (0, 0) 处的文本

画布 (200, 100) 处的文本

画布 (400, 200) 处的文本

再看一遍那个标记，特别注意这种奇怪的语法：

```xml
<TextBlock Text="Text on Canvas at (200, 100)"
    Canvas.Left="200"
    Canvas.Top="100" />
```

从它们的名称来看，Canvas.Left 和 Canvas.Top 属性似乎由 Canvas 类定义，但它们却是设置在 Canvas 的子元素上以指示其位置。带有类名和属性名这样的属性始终是附加属性。

有趣的是，Canvas 实际上并不定义任何名为 Left 和 Top 的属性！它定义了名称相似但不完全相同的属性和方法。

通过检查这些附加属性在代码中是如何设置的，它们的本质可能会变得稍微清晰一些。TapAndShowPoint 程序的 XAML 文件在标准 Grid 中仅包含一个命名的 Canvas：

项目：TapAndShowPoint | 文件：BlankPage.xaml（摘录）

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Canvas Name="canvas" />
</Grid>
```

其他所有内容均由代码隐藏文件负责。它重写 OnTapped 方法来创建一个点（实际上是一个 Ellipse 元素）和一个 TextBlock，并将两者都添加到屏幕被点击位置的 Canvas 中：

项目：TapAndShowPoint | 文件：BlankPage.xaml.cs（摘录）

```csharp
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
    }
}
protected override void OnTapped(TappedRoutedEventArgs args)
{
    Point pt = args.GetPosition(this);

    // Create dot
    Ellipse ellipse = new Ellipse
    {
        Width = 3,
        Height = 3,
        Fill = this.Foreground
    };

    Canvas.SetLeft(ellipse, pt.X);
    Canvas.SetTop(ellipse, pt.Y);
    canvas.Children.Add(ellipse);

    // Create text
    TextBlock txtblk = new TextBlock
    {
        Text = String.Format("({0})", pt),
        FontSize = 24,
    };

    Canvas.SetLeft(txtblk, pt.X);
    Canvas.SetTop(txtblk, pt.Y);
    canvas.Children.Add(txtblk);

    args.Handled = true;
    base.OnTapped(args);
}
```

当您在屏幕上点击时，点和文本会出现在点击位置：

![](img/9d61d99743d35bdf4f16b955a5508be2_145_0.png)

以下是将点添加到 Canvas 的 Children 集合之前在代码中指定其位置的方式：

```csharp
Canvas.SetLeft(ellipse, pt.X);
Canvas.SetTop(ellipse, pt.Y);
canvas.Children.Add(ellipse);
```

顺序无关紧要：您可以先将元素添加到 Canvas，然后再设置其位置。Canvas.SetLeft 和 Canvas.SetTop 静态方法在这里的作用与 XAML 中的 Canvas.Left 和 Canvas.Top 属性相同。它们允许您指定特定元素应放置的坐标点。

如果将 Ellipse 稍微放大一些，您会看到我所用方法中的一个小缺陷。Canvas.SetLeft 和 Canvas.SetTop 方法将 Ellipse 的左上角定位在指定点上，而不是其中心。如果您希望 Ellipse 的中心位于点 pt，则需要从 pt.X 中减去其宽度的一半，从 pt.Y 中减去其高度的一半。

我提到过 Canvas 并不专门定义 Left 和 Top 属性。相反，Canvas 定义了静态 SetLeft 和 SetTop 方法，以及类型为 DependencyProperty 的静态属性：

```csharp
public static DependencyProperty LeftProperty { get; }
public static DependencyProperty TopProperty { get; }
```

如您在后面章节中将看到的，这些是特殊类型的依赖属性，因为它们可以设置在 Canvas 以外的元素上。

与通过调用 Canvas.SetLeft 和 Canvas.SetTop 来设置元素位置不同，您可以通过在子元素上调用 SetValue 并引用静态 DependencyProperty 对象来设置位置：

```csharp
ellipse.SetValue(Canvas.LeftProperty, pt.X);
ellipse.SetValue(Canvas.TopProperty, pt.Y);
```

这些语句与 Canvas.SetLeft 和 Canvas.SetTop 调用完全等价。事实上，虽然我从未见过 Canvas 类的内部源代码，但我可以几乎向您保证，Canvas 中的 SetLeft 和 SetTop 静态方法的定义如下：

```csharp
public static void SetLeft(DependencyObject element, double value)
{
    element.SetValue(LeftProperty, value);
}

public static void SetTop(DependencyObject element, double value)
{
    element.SetValue(TopProperty, value);
}
```

这些方法非常清楚地表明，依赖属性实际上是设置在元素上而不是 Canvas 上的。

Canvas 还定义了 GetLeft 和 GetTop 方法：

```csharp
public static double GetLeft(DependencyObject element)
{
    return (double)element.GetValue(LeftProperty);
}

public static double GetTop(DependencyObject element)
{
    return (double)element.GetValue(TopProperty);
}
```

Canvas 类在内部使用这些方法来获取其每个子元素的左侧和顶部设置，以便在布局过程中定位它们。

您会记得，SetValue 和 GetValue 方法由 DependencyObject 定义，这是 Windows Runtime 中一个非常基本的类。像 FontSize 这样的属性实际上是通过静态依赖属性定义的：

```csharp
public double FontSize
{
    set { SetValue(FontSizeProperty, value); }
    get { return (double)GetValue(FontSizeProperty); }
}
```

静态 SetLeft、SetTop、GetLeft 和 GetTop 方法表明，依赖属性系统涉及一种字典。SetValue 方法允许将像 Canvas.LeftProperty 这样的附加属性存储在对该属性及其用途一无所知的元素中。Canvas 稍后可以检索此属性，以确定子元素应相对于自身出现在何处。

## Z 索引

Canvas 有一个第三个附加属性，您可以在 XAML 中使用属性 Canvas.ZIndex 来设置。ZIndex 中的 "Z" 指的是一个三维坐标系，其中 Z 轴从屏幕延伸向用户。

当同级元素重叠时，它们通常按其在可视化树中出现的顺序显示，这意味着面板 Children 集合中较早的元素可能会被 Children 集合中较晚的元素覆盖。例如，请考虑以下内容：

```xml
<Grid>
    <TextBlock Text="Blue Text" Foreground="Blue" FontSize="96" />
    <TextBlock Text="Red Text" Foreground="Red" FontSize="96" />
</Grid>
```

红色文本遮挡了部分蓝色文本。

您可以使用 Canvas.ZIndex 附加属性来覆盖该行为，而奇怪的是：它适用于所有面板，而不仅仅是 Canvas。要使蓝色文本出现在红色文本之上，请为其赋予更高的 z-index：

```xml
<Grid>
    <TextBlock Text="Blue Text" Foreground="Blue" FontSize="96" Canvas.ZIndex="1" />
    <TextBlock Text="Red Text" Foreground="Red" FontSize="96" Canvas.ZIndex="0" />
</Grid>
```

## Canvas 的怪异之处

我描述的布局内容中有很多不适用于 Canvas。Canvas 内的布局始终由子元素驱动。Canvas 始终为其子元素提供无限大小，这意味着每个子元素为自己设置自然大小，并且这正是子元素所占用的唯一空间。HorizontalAlignment 和 VerticalAlignment 设置对 Canvas 的子元素没有影响。同样，当 Image 是 Canvas 的子元素时，Image 的 Stretch 属性也没有影响：Image 始终以其像素大小显示位图。除非给出明确的宽度和高度，否则 Rectangle 和 Ellipse 在 Canvas 中会缩小到无。

虽然 HorizontalAlignment 和 VerticalAlignment 对 Canvas 的子元素没有影响，但当设置在 Canvas 本身上时，它们确实有影响。对于其他面板，当您将对齐属性设置为 Stretch 以外的值时，面板会在仍然包含其子元素的前提下变得尽可能小。然而，Canvas 不同。将 HorizontalAlignment 和 VerticalAlignment 设置为 Stretch 以外的值，Canvas 会无论其子元素如何都缩小到无。

即使 Canvas 缩小到零大小，其子元素的显示也不受影响。从概念上讲，Canvas 更像是一个参考点，而不是容器。

您可以利用 Canvas 的这一特性。例如，假设您尝试在一个明显太小的 Grid 中显示一个 TextBlock：

```xml
<Grid Width="200" Height="100">
    <TextBlock Text="Text in a Small Grid" FontSize="144" />
</Grid>
```

</Grid>

TextBlock 被裁剪到 Grid 的尺寸。你当然可以把 Grid 做得更大，但你可能不得不使用这个 Grid 大小，也许是因为其他子元素。尽管如此，你仍希望 TextBlock 与这些其他元素对齐，而不被 Grid 裁剪。

极其简单的解决方案是在 Grid 中放置一个 Canvas，然后将 TextBlock 放入该 Canvas 中：

```
<Grid Width="200" Height="100">
    <Canvas>
        <TextBlock Text="Text in a Small Grid" FontSize="144" />
    </Canvas>
</Grid>
```

尽管 Canvas 现在被裁剪到 Grid 的大小，但 TextBlock 没有。TextBlock 仍然在你想要的位置——与 Grid 的左上角对齐——但现在它显示时没有任何裁剪。

这是一种非常简单的技术，在需要时非常有用。

## 控件交互

在本书早期，我区分了派生自 FrameworkElement 的类和派生自 Control 的类。我倾向于将 FrameworkElement 的派生类（例如 TextBlock 和 Image）称为“元素”，以保持这一区别，但现在需要更深入的阐述。

本章标题可能暗示元素用于展示，而控件用于交互，但未必如此。UIElement 定义了触摸、鼠标、触控笔和键盘的所有用户输入事件，这意味着元素和控件都可以以非常复杂的方式与用户交互。

元素在布局、样式或数据绑定能力方面也不欠缺。正是 FrameworkElement 类定义了 Width、Height、HorizontalAlignment、VerticalAlignment 和 Margin 等布局属性，以及 Style 属性和 SetBinding 方法。

### 控件的区别

从视觉和功能上看，FrameworkElement 的派生类是原语——可以说是原子——而 Control 的派生类是这些原语的组合，或者用这个类比来说是分子。Button 实际上由 Border 和 TextBlock 构成（在许多情况下）。Slider 由几个 Rectangle 元素和一个 Thumb 组成，Thumb 本身也是一个 Control，可能由 Rectangle 构建。凡是具有文本、位图或矢量图形之外的可视内容的东西，几乎肯定是 Control 的派生类。

因此，Control 定义的最重要属性之一称为 Template。正如我将在未来章节中演示的，该属性允许你通过定义自己发明的可视树来完全重新定义控件的外观。重新定义 Button 的外观是有意义的，因为（例如）你可能希望它是圆形而不是矩形，以便在应用程序栏中看起来合适。重新定义 TextBlock 或 Image 的外观没有意义，因为除了文本或位图本身之外，你无法对其做任何事情。如果你想向 TextBlock 或 Image 添加内容，你就是在定义一个 Control，因为你正在构建一个包含元素原语的可视树。

虽然你可以从 FrameworkElement 派生自定义类，但你能用结果做的事情很少。你无法为其提供任何可视内容。但是，当你从 Control 派生时，你通过在 XAML 中定义可视树来为你的类提供默认的可视外观。

Control 为派生类定义了一堆 Control 类本身不需要的属性。这些属性大多与 TextBlock（CharacterSpacing、FontFamily、FontSize、FontStretch、FontStyle、FontWeight 和 Foreground）以及 Border（Background、BorderBrush、BorderThickness 和 Padding）相关。并非每个 Control 派生类都有文本或边框，但在创建新控件或为现有控件创建新模板时，如果需要这些属性，它们会方便地提供。Control 还提供了两个名为 HorizontalContentAlignment 和 VerticalContentAlignment 的新属性，用于定义控件可视内容。

Control 的派生类通常会定义一些自己的属性和事件。通常，Control 的派生类会处理来自指针、鼠标、触控笔和键盘的用户输入事件，并将该输入转换为更高级别的事件。例如，ButtonBase 类（所有按钮都派生自此类）定义了 Click 事件。Slider 定义了 ValueChanged 事件，指示其 Value 属性何时更改。TextBox 定义了 TextChanged 事件，指示其 Text 属性何时更改。

事实证明，在现实生活中，Control 的派生类确实与用户交互更多，因此本章标题是准确的。为了方便处理用户输入，Control 为 UIElement 定义的所有用户输入事件提供了相应的受保护虚拟方法。例如，UIElement 定义了 Tapped 事件，但 Control 定义了受保护虚拟方法 OnTapped。Control 还定义了 IsEnabled 属性，以便在当前不适用时控件可以避免用户输入，并且它定义了 IsEnabledChanged 事件，在属性更改时触发。这是 Control 实际定义的唯一公共事件。

控件具有“输入焦点”的概念在 Windows 8 中仍然适用。当控件具有输入焦点时，用户期望该特定控件接收大多数键盘事件。（当然，某些键盘事件，例如 Windows 键，超越了输入焦点。）为此，Control 定义了 Focus 方法，以及 OnGotFocus 和 OnLostFocus 虚拟方法。

与键盘焦点相关的是使用键盘 Tab 键在控件之间导航的概念。Control 通过定义 IsTabStop、TabIndex 和 TabNavigation 属性来实现这一点。

许多 Control 派生类位于 Windows.UI.Xaml.Controls 命名空间中，但少数位于 Windows.UI.Xaml.Controls.Primitives 命名空间中。后者命名空间通常保留给那些通常仅作为其他控件部分出现的控件，但这只是一个建议而非限制。

大多数 Control 派生类直接从 Control 派生，但有四个重要类从 Control 派生以定义他们自己的控件子类别。它们如下：

- Object
  - DependencyObject
    - UIElement
      - FrameworkElement
        - Control
          - ContentControl
          - ItemsControl

ContentControl——Button、ScrollViewer 和 AppBar 等重要类都从此类派生——看似只不过是定义一个名为 Content 的 object 类型属性。例如，对于 Button，这个 Content 属性就是你用来设置希望在 Button 内部显示的内容的属性。这通常是文本或位图，但你也可以使用包含其他内容的面板。

有趣的是，ContentControl 的 Content 属性是 object 类型而不是 UIElement 类型。这有充分的理由。你实际上可以将几乎任何类型的对象作为 Button 的内容，并可以提供一个模板（以可视树的形式）来告诉 Button 如何显示此内容。此功能在 Button 中用得不多，但在 ItemsControl 派生类的项目中用得很多。我将在未来章节中向你展示如何定义内容模板。

ItemsControl 是一组显示项集合的控件的父类。在这里你会找到熟悉的 ListBox 和 ComboBox，以及新的 Windows 8 控件 GridView 和 ListView。这是一个如此重要的控件类别，以至于未来有一整章将专门介绍它。

创建自定义控件有几种方法。最简单的方法是为控件定义一个 Style，但更广泛的更改需要一个模板。在某些情况下，你可以从现有控件派生来为其添加一些功能，或者如果这些控件提供你需要的功能，可以从 ContentControl 或 ItemsControl 派生。

但是，创建自定义控件最常见的方法之一是从 UserControl 派生。如果你想推广自定义控件库，这不是你会采用的方法，但对于你在应用程序上下文中自己使用的控件来说，它非常好。

## 用于范围的 Slider

最后一个从 Control 派生的重要父类是 RangeBase，它有三个派生类：ProgressBar、ScrollBar 和 Slider。

这些中哪一个与众不同？显然是 ProgressBar，它在这个层次结构中主要存在是为了从 RangeBase 继承几个属性：Minimum、Maximum、SmallChange、LargeChange 和 Value。在每个 RangeBase 控件中，Value 属性采用 double 类型的值，范围从 Minimum 到 Maximum。对于 ScrollBar 和 Slider，当用户操作控件时 Value 属性会发生变化；而对于 ProgressBar，Value 属性是以编程方式设置的，以指示长时间操作的进度。

ProgressBar 有一个不确定模式，用于显示一排在屏幕上滑过的点，但还有 ProgressRing，它显示一系列围绕圆圈游行的点。

在 Windows 四分之一世纪的演进过程中，ScrollBar 从控件层次结构中的高位滑落，如今通常只在 ScrollViewer 控件中看到。尝试实例化 Windows Runtime 版本的 ScrollBar，你甚至看不到它。如果你想使用 ScrollBar，你会


不得不为它提供一个模板。与 RangeBase 类似，ScrollBar 定义在 Windows.UI.Xaml.Controls.Primitives 命名空间中，表明它不是应用程序程序员通常使用的东西。

对于几乎所有涉及从一系列值中进行选择的应用程序，ScrollBar 已被 Slider 取代，并且随着触摸界面的出现，Slider 变得比以往更加简单。在其默认表现形式中，Slider 没有箭头。它只是跳转到你触摸 Slider 或拖动手指/鼠标所对应点的值。

Slider 的 Value 属性可以通过编程方式或用户操作进行更改。要在 Value 属性更改时获得通知，请为 ValueChanged 事件附加事件处理程序，如 SliderEvents 项目所示：

```
Project: SliderEvents | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel>
        <Slider ValueChanged="OnSliderValueChanged" />
        <TextBlock HorizontalAlignment="Center"
                   FontSize="48" />
        <Slider ValueChanged="OnSliderValueChanged" />
        <TextBlock HorizontalAlignment="Center"
                   FontSize="48" />
    </StackPanel>
</Grid>
```

这里的两个 Slider 控件共享同一个事件处理程序。这个简单程序的思路是，每个 Slider 的当前 Value 由其下方的 TextBlock 显示。当你注意到这个 XAML 文件中没有任何内容被赋予名称时，这可能被认为有些挑战性。然而，事件处理程序做了一些假设。它假设 Slider 的父级是一个 Panel，并且该 Panel 中的下一个子项是一个 TextBlock：

```
Project: SliderEvents | File: BlankPage.xaml.cs (excerpt)
void OnSliderValueChanged(object sender, RangeBaseValueChangedEventArgs args)
{
    Slider slider = sender as Slider;
    Panel parentPanel = slider.Parent as Panel;
    int childIndex = parentPanel.Children.IndexOf(slider);
    TextBlock txtblk = parentPanel.Children[childIndex + 1] as TextBlock;
    txtblk.Text = args.NewValue.ToString();
}
```

这点小“技巧”仅仅是为了演示访问可视化树中元素有不止一种方法。在最后一步，TextBlock 的 Text 属性被赋予事件参数中的 NewValue 参数，并转换为字符串。同样有效的方法是使用 Slider 的 Value 属性：

```
txtblk.Text = slider.Value.ToString();
```

尽管 RangeBaseValueChangedEventArgs 派生自 RoutedEvent，但这并不是一个路由事件。该事件不会沿可视化树向上传播。sender 参数始终是 Slider，而事件参数的 OriginalSource 属性始终为 null。

当你运行程序时，你会注意到 TextBlock 元素最初不显示任何内容。ValueChanged 事件只有在 Value 实际从其默认值零更改时才会触发。

当你触摸 Slider 或用鼠标单击它时，值会跳转到该位置。然后你可以来回拖动手指或鼠标指针来更改值。当你操作 Slider 控件时，你会发现它们允许你选择从 0 到 100（包含）的值：

![](img/9d61d99743d35bdf4f16b955a5508be2_153_0.png)

这个默认范围是 Minimum 和 Maximum 属性默认值的结果，分别为 0 和 100。尽管 Value 属性是 double 类型，但由于默认 StepFrequency 属性为 1，它会采用整数值。

默认情况下，Slider 是水平方向的，但你可以通过 Orientation 属性切换为垂直方向。滑块区域的高度无法更改（除非你使用模板重新定义可视效果）。控件在布局中的总高度包含一些额外空间。在布局中，水平 Slider 的默认高度为 60 像素；垂直 Slider 的默认宽度为 45 像素。在使用中，这些尺寸足以满足触摸目的。

如果在程序运行时反复按 Tab 键，你可以将键盘输入焦点从一个 Slider 切换到另一个，然后使用键盘箭头键使值上升或下降。按 Home 和 End 键会跳转到最小值和最大值。

SliderBindings 项目展示了一些其他变体，其中所有更新逻辑都直接包含在 XAML 文件中。三个 Slider 控件在 StackPanel 中实例化，并与绑定到每个 Slider Value 属性的 TextBlock 元素交替出现。为 TextBlock 定义了一个隐式样式以减少标记：

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Grid.Resources>
        <Style TargetType="TextBlock">
            <Setter Property="FontSize" Value="48" />
            <Setter Property="HorizontalAlignment" Value="Center" />
        </Style>
    </Grid.Resources>

    <StackPanel>
        <Slider Name="slider1" />

        <TextBlock Text="{Binding ElementName=slider1, Path=Value}" />

        <Slider Name="slider2"
                IsDirectionReversed="True"
                StepFrequency="0.01" />

        <TextBlock Text="{Binding ElementName=slider2, Path=Value}" />

        <Slider Name="slider3"
                Minimum="-1"
                Maximum="1"
                StepFrequency="0.01"
                SmallChange="0.01"
                LargeChange="0.1" />

        <TextBlock Text="{Binding ElementName=slider3, Path=Value}" />
    </StackPanel>
</Grid>
```

绑定会获取初始值，而不会等待第一个 ValueChanged 事件触发。显然，绑定使用了一种略有不同的方法来将 double 值转换为字符串：

![](img/9d61d99743d35bdf4f16b955a5508be2_154_0.png)

第二个 Slider 的标记将 StepFrequency 属性设置为 0.01，并将 IsDirectionReversed 设置为 true，以便当滑块手柄定位到最右侧时出现最小值 0。对于水平滑块将 IsDirectionReversed 设置为 true 相当罕见，但对于垂直滑块则更常见。默认垂直滑块在滑块完全向下时具有最小值，而对于某些目的来说，这应该是最大值。

然而，对于那个第二个 Slider，键盘箭头键以 1 为增量更改值，而不是 StepFrequency 的 0.01。键盘界面由 SmallChange 属性控制，默认值为 1。

第三个 Slider 的范围是 -1 到 1。当 Slider 首次显示时，滑块手柄位于默认 Value 0 的中心位置。我已将 StepFrequency 和 SmallChange 都设置为 0.01，LargeChange 设置为 0.1，但我未找到通过鼠标或键盘触发 LargeChange 跳转的方法。

Slider 类定义了 TickFrequency 和 TickPlacement 属性以在 Slider 旁边显示刻度标记，但根据我的经验，在当前的 Windows 8 版本中，这些刻度标记几乎不可见。它们处理颜色的方式有问题。

如果设置了 Slider 的 Background 和 Foreground 属性，Slider 将使用 Foreground 作为与最小值关联的滑块区域，使用 Background 作为与最大值关联的区域，但在操作 Slider 或鼠标悬停在上方时，它会切换到默认颜色。

当我们开始创建更多 Slider 控件时，有必要在页面上找到更好的布局方式。是时候熟悉一下网格了。

## 网格

到这一点，网格可能看起来像个老朋友，因为它几乎出现在本书的每个程序中，但显然我们并没有深入了解它。本书其余部分的许多程序将使用网格，而不仅仅是其单元格模式，而是使用实际的行和列。

网格与 HTML 表格有表面上的相似之处，但两者差异很大。网格没有为单个单元格定义边框或边距的功能。它严格用于布局目的。任何用于展示的修饰都必须在父元素或子元素上进行。例如，网格可以位于 Border 中，Border 元素可以装饰单个网格单元格的内容。

网格中的行数和列数必须明确指定；网格无法通过子元素的数量来确定此信息。网格的子元素通常位于特定单元格中（即行和列的交点），但子元素也可以跨越多行和多列。

虽然行数和列数可以在运行时以编程方式更改，但这并不常见。最常见的是在 XAML 文件中固定所需的行数和列数。这



通过将类型为 RowDefinition 和 ColumnDefinition 的对象添加到 Grid 定义的两个集合（名为 RowDefinitions 和 ColumnDefinitions）中来完成。

每行和每列的大小可以用以下三种方式之一定义：

- 以像素为单位的显式行高或列宽
- Auto，即基于子元素的大小
- 星号（或称 star），按比例分配剩余空间

在 XAML 中，使用属性元素语法来填充 RowDefinitions 和 ColumnDefinitions 集合，因此典型的 Grid 如下所示：

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="55" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>

    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="100" />
        <ColumnDefinition Width="2*" />
        <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>

    <!-- Children go here -->
</Grid>
```

请注意，Grid 集合属性名为 RowDefinitions 和 ColumnDefinitions（复数），但包含的对象类型为 RowDefinition 和 ColumnDefinition（单数）。对于只有一行或一列的 Grid，可以省略 RowDefinitions 或 ColumnDefinitions。

这个特定的 Grid 有三行四列，展示了定义行和列大小的各种方式。单独的数字表示以像素为单位的宽度（或高度）。显式行高和列宽通常不如其他两种选项常用。

Auto 这个词的意思是让子元素决定。该行的计算高度（或列的计算宽度）基于该行（或列）中子元素的最大高度（或宽度）。

与 HTML 类似，星号（读作 "star"）指示 Grid 分配可用空间。在此 Grid 中，第三行的高度是通过从 Grid 的总高度中减去第一行和第二行的高度来计算的。对于列，第二列和第三列分配的剩余空间是通过从 Grid 的总宽度中减去第一列和第四列的宽度来计算的。星号前面的数字表示比例，这里意味着第三列的宽度是第二列的两倍。

星号值仅在 Grid 的大小由父级驱动时才适用！例如，假设此 Grid 是垂直方向 StackPanel 的子元素。StackPanel 向 Grid 提供不受约束的无限高度。Grid 如何将该无限高度分配给其中间行？它做不到。星号规范将退化为 Auto。

同样，如果 Grid 是 Canvas 的子元素且未为 Grid 提供显式 Height 和 Width，则所有星号规范都将退化为 Auto。对于没有默认 Stretch 值的 HorizontalAlignment 和 VerticalAlignment 的 Grid，也会发生同样的情况。在上面所示的 Grid 示例中，如果那些列中子元素的大小如此规定，第二列实际上可能比第三列更宽。

但是，如果没有带有星号规范的 RowDefinition 对象，则 Grid 的高度由子元素驱动。Grid 可以放在垂直 StackPanel 或 Canvas 中，或设置非默认的 VerticalAlignment，而不会出现奇怪的情况。

RowDefinition 的 Height 属性和 ColumnDefinition 的 Width 属性均为 GridLength 类型，这是在 Windows.UI.Xaml 中定义的一种结构，允许你从代码指定 Auto 或星号大小。RowDefinition 还定义了 MinHeight 和 MaxHeight 属性，ColumnDefinition 定义了 MinWidth 和 MaxWidth。这些属性均为 double 类型，表示以像素为单位的最小和最大尺寸。你可以使用 RowDefinition 的 ActualHeight 属性和 ColumnDefinition 的 ActualWidth 属性获取实际尺寸。

Grid 还定义了四个附加属性，用于设置 Grid 的子元素：Grid.Row 和 Grid.Column 的默认值为 0，Grid.RowSpan 和 Grid.ColumnSpan 的默认值为 1。这就是用来指示特定子元素所在的单元格以及它跨越多少行和多少列的方法。一个单元格可以包含多个元素。

你可以将 Grid 嵌套在 Grid 中，或在 Grid 单元格中放置其他面板，但面板嵌套可能会降低布局性能，因此如果深度嵌套的元素基于动画改变大小，或者子元素频繁添加到或从 Children 集合中移除，请务必小心。你不希望页面布局以视频帧率重新计算！

在第 3 章“基本事件处理”中，我介绍了 WHATSIZE 的 Windows 8 版本，这是第一个出现在关于 Windows 编程的杂志文章中的程序。关于 Windows 编程的第三篇文章发表在 1987 年 5 月的 Microsoft Systems Journal 上，并介绍了一个名为 COLORSCR（“颜色滚动”）的程序。以下是该程序在该文章中运行于 Windows 2 Beta 版本下时的样子：

![](img/9d61d99743d35bdf4f16b955a5508be2_158_0.png)

操作滚动条来混合红、绿、蓝值，你会在右侧看到结果。（在那个年代，大多数图形显示器没有完整的颜色范围，因此使用抖动来近似设备无法呈现的颜色。）每个滚动条的值也显示在滚动条下方。该程序对动态布局进行了一次相当粗糙（且涉及大量算术运算）的尝试，甚至在窗口大小改变时也会更改滚动条的宽度。

这似乎是一个演示简单 Grid 的理想程序。考虑到需要六个 TextBlock 实例和三个 Slider 实例，SimpleColorScroll 项目的 XAML 文件以两个隐式样式开头：

```
Project: SimpleColorScroll | File: BlankPage.xaml (excerpt)
<Page.Resources>
<Style TargetType="TextBlock">
<Setter Property="Text" Value="00" />
<Setter Property="FontSize" Value="24" />
<Setter Property="HorizontalAlignment" Value="Center" />
<Setter Property="Margin" Value="0 12" />
</Style>

<Style TargetType="Slider">
<Setter Property="Orientation" Value="Vertical" />
<Setter Property="IsDirectionReversed" Value="True" />
<Setter Property="Maximum" Value="255" />
<Setter Property="HorizontalAlignment" Value="Center" />
</Style>
</Page.Resources>
```

我决定以十六进制显示每个 Slider 的当前值，因此 TextBlock 初始化的 Style 将 Text 属性设置为 "00"，这是与最小 Slider 位置对应的十六进制值。

Grid 首先定义三行（每个 Slider 及其两个伴随的 TextBlock 标签各一行）和四列。请注意，前三列宽度相同，但第四列宽度是前三列的三倍：

### 项目：SimpleColorScroll | 文件：BlankPage.xaml（摘录）

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="3*" />
    </Grid.ColumnDefinitions>

    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
...
</Grid>
```

XAML 文件的其余部分实例化了 Grid 的 10 个子元素。每个子元素都设置了 Grid.Row 和 Grid.Column 附加属性，尽管对于值为 0 这些属性不是必需的。我倾向于将这些附加属性放在属性列表的前面，但在至少一个属性（例如 Name 或 Text）之后，以便快速直观地识别元素：

### 项目：SimpleColorScroll | 文件：BlankPage.xaml（摘录）

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
...
<!-- Red -->
<TextBlock Text="Red"
    Grid.Column="0"
    Grid.Row="0"
    Foreground="Red" />
<Slider Name="redSlider"
    Grid.Column="0"
    Grid.Row="1"
    Orientation="Vertical"
    Foreground="Red"
    ValueChanged="OnSliderValueChanged" />
<TextBlock Name="redValue"
    Grid.Column="0"
    Grid.Row="2"
    Foreground="Red" />
<!-- Green -->
<TextBlock Text="Green"
    Grid.Column="1"
    Grid.Row="0"
    Foreground="Green" />
```





```
<Slider Name="greenSlider"
        Grid.Column="1"
        Grid.Row="1"
        Orientation="Vertical"
        Foreground="Green"
        ValueChanged="OnSliderValueChanged" />
<TextBlock Name="greenValue"
           Grid.Column="1"
           Grid.Row="2"
           Foreground="Green" />
```

```
<!-- Blue -->
<TextBlock Text="Blue"
           Grid.Column="2"
           Grid.Row="0"
           Foreground="Blue" />
```

```
<Slider Name="blueSlider"
        Grid.Column="2"
        Grid.Row="1"
        Orientation="Vertical"
        Foreground="Blue"
        ValueChanged="OnSliderValueChanged" />
<TextBlock Name="blueValue"
           Grid.Column="2"
           Grid.Row="2"
           Foreground="Blue" />
```

```
<!-- Result -->
<Rectangle Grid.ColumnSpan="3"
           Grid.Row="0"
           Grid.RowSpan="3">
    <Rectangle.Fill>
        <SolidColorBrush x:Name="brushResult"
                         Color="Black" />
    </Rectangle.Fill>
</Rectangle>
</Grid>
```

请注意，所有 TextBlock 和 Slider 元素都根据其所代表的颜色分配了 Foreground 属性。

底部的 Rectangle 将 Grid.RowSpan 附加属性设置为 3，表示它跨越所有三行。SolidColorBrush 设置为 Black，因此这与三个初始 Slider 值一致。如果无法在 XAML 文件中正确初始化所有内容，则代码隐藏文件的构造函数是执行此操作的位置。

你可能会好奇，为什么每个 Slider 上都设置了 Orientation 属性，而该属性在隐式样式中也已设置。结果发现，在我用来撰写本章的 Windows 8 版本中，样式中的属性设置不“生效”。它在 Visual Studio 预览中看起来不错，但在实际运行时却不是这样。

所有三个 Slider 控件都为 ValueChanged 事件使用相同的处理程序。该处理程序位于代码隐藏文件中：

```
Project: SimpleColorScroll File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
    }

    void OnSliderValueChanged(object sender, RangeBaseValueChangedEventArgs args)
    {
        byte r = (byte)redSlider.Value;
        byte g = (byte)greenSlider.Value;
        byte b = (byte)blueSlider.Value;

        redValue.Text = r.ToString("X2");
        greenValue.Text = g.ToString("X2");
        blueValue.Text = b.ToString("X2");

        brushResult.Color = Color.FromArgb(255, r, g, b);
    }
}
```

事件处理程序可以通过 sender 参数获取实际触发事件的 Slider，并从 RangeBaseValueChangedEventArgs 对象中获取新值。但无论哪个 Slider 实际更改了值，事件处理程序都需要创建一个全新的 Color 值，而这需要所有三个值。这段代码中略显浪费的部分是，即使只有一个值在变化，也会设置所有三个文本值，但要修复这一点，需要访问与特定触发事件的 Slider 关联的 TextBlock。

以下是 16,777,216 种可能结果中的一种：

![](img/9d61d99743d35bdf4f16b955a5508be2_162_0.png)

## 方向和宽高比

如果在平板电脑上运行 SimpleColorScroll 并将其旋转为纵向模式，布局开始看起来有点奇怪，即使在横向模式下运行，snapped 视图也可能导致一些文本标签重叠。在代码隐藏文件中添加一些根据显示器的方向或宽高比调整布局的逻辑可能是有意义的。

如果将单个 `Grid` 分成两个（互相嵌套），使用此特定程序调整布局会容易得多。内部 `Grid` 有三行三列，用于 `TextBlock` 元素和 `Slider` 控件。外部 `Grid` 只有两个子元素：内部 `Grid` 和 `Rectangle`。在横向模式下，外部 `Grid` 有两列；在纵向模式下，它有两行。

OrientableColorScroll 项目的 XAML 文件与 SimpleColorScroll 具有相同的 `Style` 定义。外部 `Grid` 如下所示：

```
Project: OrientableColorScroll | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}"
      SizeChanged="OnGridSizeChanged">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition x:Name="secondColDef" Width="*" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition x:Name="secondRowDef" Height="0" />
    </Grid.RowDefinitions>
```

```
<Grid Grid.Row="0"
      Grid.Column="0">
...
</Grid>
<!-- Result -->
<Rectangle Name="rectangleResult"
           Grid.Column="1"
           Grid.Row="0">
<Rectangle.Fill>
<SolidColorBrush x:Name="brushResult"
                 Color="Black" />
</Rectangle.Fill>
</Rectangle>
</Grid>
```

外部 Grid 的 RowDefinitions 和 ColumnDefinitions 集合已初始化为两种连续配置之一：两列或两行。在每个集合中，第二个项都已命名，以便可以从代码中访问。第二行的高度为零，因此初始配置假设为横向模式。

内部 Grid（包含 TextBlock 元素和 Slider 控件）始终位于第一列或第一行：

```
<Grid Grid.Row="0"
      Grid.Column="0">
...
</Grid>
```

在我看，在 Grid 上设置 Grid.Row 和 Grid.Column 属性总是显得有点奇怪。它们指的不是此 Grid 的行和列，而是父 Grid 的行和列。这些附加属性的默认值均为零，因此这些特定的属性设置实际上并非必需。

Rectangle 最初位于第二列和第一行：

```
<Rectangle Name="rectangleResult"
           Grid.Column="1"
           Grid.Row="0">
...
</Rectangle>
```

在此版本的程序中，Rectangle 有一个名称，因此可以从代码隐藏文件更改这些附加属性。这是在外部 Grid 上设置的 SizeChanged 事件处理程序中完成的：

```
{
    // Landscape mode
    if (args.NewSize.Width > args.NewSize.Height)
    {
        secondColDef.Width = new GridLength(1, GridUnitType.Star);
        secondRowDef.Height = new GridLength(0);

        Grid.SetColumn(rectangleResult, 1);
        Grid.SetRow(rectangleResult, 0);
    }
    // Portrait mode
    else
    {
        secondColDef.Width = new GridLength(0);
        secondRowDef.Height = new GridLength(1, GridUnitType.Star);

        Grid.SetColumn(rectangleResult, 0);
        Grid.SetRow(rectangleResult, 1);
    }
}
```

此代码更改外部 Grid 中的第二个 RowDefinition 和 ColumnDefinition。这两者都适用于 Rectangle，其列和行附加属性已更改，因此它位于第二列（用于纵向模式）或第二行（用于横向模式）。

以下是程序在 snapped 模式下运行的情况：

![](img/9d61d99743d35bdf4f16b955a5508be2_164_0.png)

在更改大小和方向时，有时 Slider 控件似乎无法正确更新自身，但我确信这在 Windows 8 的发行版中不会是问题。

## Slider 和格式化字符串转换器

在迄今介绍的两个 ColorScroll 程序中，底部的 TextBlock 标签以十六进制显示 Slider 的当前值。无需从代码隐藏文件提供这些值。可以通过从 Slider 到 TextBlock 的数据绑定来完成。唯一需要的是一个绑定转换器，它能将 double 转换为两位十六进制字符串。

令人不安的是，我在第 4 章“带面板的演示”中介绍的 FormattedStringConverter 类（与 WhatSizeWithBindingConverter 项目相关）在这种情况下无法使用。你可以尝试一下，但你会发现（如果你还不知道的话）十六进制格式说明“X2”只能用于整型类型，而 Slider 的 Value 属性是 double。

但是，在这种情况下，编写一个非常简短的临时绑定转换器可能更有意义，特别是当你意识到它可以用于两个目的时，我将在下文讨论。

## 提示和转换

在操作任一 ColorScroll 程序中的 Slider 控件时，你可能已经注意到一个奇怪的地方：Slider 有一个内置的工具提示，在一个小框中显示当前值。这是一个不错的功能，只是该工具提示以十进制显示值，而程序却坚持以十六进制显示当前值。

如果你认为 Slider 值同时以十进制和十六进制显示很棒，请跳到下一节。如果你希望两个值保持一致——并且都以十六进制显示值——那么你会很高兴地知道，Slider 定义了一个 ThumbToolTipValueConverter 属性，允许你提供一个执行所需格式的类。该类必须实现 IValueConverter 接口，这是编写绑定转换器时实现的同一接口。

但是，ThumbToolTipValueConverter 属性的转换器类不能像数据绑定的转换器类那样复杂，因为你没有提供转换参数的选项。从积极的一面来看，转换器类可以非常简单，只需完成特定情况所需的操作。

ColorScrollWithValueConverter 项目定义了一个专门用于将 double 转换为表示十六进制值的两位字符串的转换器。这个类的名称几乎比实际代码还要长：

```
Project: ColorScrollWithValueConverter | File: DoubleToStringHexByteConverter.cs
using System;
using Windows.UI.Xaml.Data;
namespace ColorScrollWithValueConverter
{
```



public class DoubleToStringHexByteConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, string language)
    {
        return ((int)(double)value).ToString("X2");
    }
    public object ConvertBack(object value, Type targetType, object parameter, string language)
    {
        return value;
    }
}
```

此转换器不仅适用于格式化工具提示值，还适用于作为绑定转换器在 TextBlock 中显示 Slider 的值。ColorScroll 程序的以下变体演示了如何操作。（为保持简单，此版本不调整宽高比。）XAML 文件在 Resources 部分实例化了转换器：

```
Project: ColorScrollWithValueConverter | File: BlankPage.xaml (excerpt)
<Page.Resources>
    <local:DoubleToStringHexByteConverter x:Key="hexConverter" />
</Page.Resources>
```

以下是第一组 TextBlock 标签和 Slider。hexConverter 资源由 Slider 通过简单的 StaticResource 标记扩展引用。TextBlock 上的 Binding 被拆分为三行，以便于阅读：

```
Project: ColorScrollWithValueConverter | File: BlankPage.xaml (excerpt)
<!-- Red -->
<TextBlock Text="Red"
           Grid.Column="0"
           Grid.Row="0"
           Foreground="Red" />
```

```
<Slider Name="redSlider"
        Grid.Column="0"
        Grid.Row="1"
        Grid.RowSpan="2"
        ToolTip.ToolTipValueConverter="{StaticResource hexConverter}"
        Orientation="Vertical"
        Foreground="Red"
        ValueChanged="OnSliderValueChanged" />
```

```
<TextBlock Text="{Binding ElementName=redSlider,
                          Path=Value,
                          Converter={StaticResource hexConverter}}"
           Grid.Column="0"
           Grid.Row="2"
           Foreground="Red" />
```

由于 ValueChanged 处理程序不再需要更新 TextBlock 标签，因此已删除该代码：

```
Project: ColorScrollWithValueConverter | File: BlankPage.xaml.cs (excerpt)
void OnSliderValueChanged(object sender, RangeBaseValueChangedEventArgs args)
{
    byte r = (byte)redSlider.Value;
    byte g = (byte)greenSlider.Value;
    byte b = (byte)blueSlider.Value;
    brushResult.Color = Color.FromArgb(255, r, g, b);
}
```

是否可以进一步定义足够的数据绑定，从而完全消除 ValueChanged 处理程序？如果可以在 Color 的各个属性上建立绑定，那肯定可行，例如：

```
<--- Doesn't work! --->
<Rectangle Grid.Column="3"
    Grid.Row="0"
    Grid.RowSpan="3">
    <Rectangle.Fill>
        <SolidColorBrush>
            <SolidColorBrush.Color>
                <Color A="255"
                    R="{Binding ElementName=redSlider, Path=Value}"
                    G="{Binding ElementName=greenSlider, Path=Value}"
                    B="{Binding ElementName=blueSlider, Path=Value}" />
            </SolidColorBrush.Color>
        </SolidColorBrush>
    </Rectangle.Fill>
</Rectangle>
```

此标记的最大问题是，绑定目标需要由依赖属性支持，而 Color 的属性不是。它们不能这样做，因为依赖属性只能在派生自 DependencyObject 的类中实现，而 Color 根本不是一个类。它是一个结构。

SolidColorBrush 的 Color 属性由依赖属性支持，可以作为数据绑定的目标。但是，在此程序中，Color 属性需要计算三个值，而 Windows 运行时不支持具有多个源的数据绑定。

解决方案是拥有一个专门用于从红、绿、蓝值创建 Color 对象的独立类，我将在第 6 章“WinRT 和 MVVM”中向您展示如何操作。

## 使用滑块进行草图绘制

我不会向您展示下一个程序的屏幕截图。它名为 SliderSketch，是约 50 年前发明的一种流行玩具的滑块版本。SliderSketch 的用户必须熟练地同时操作一个水平滑块和一个垂直滑块，以控制一个概念性触笔，该触笔会逐步延伸一条连续的折线。我不会展示屏幕截图，因为该程序非常难以使用，而我目前对它还处于入门阶段。

XAML 文件定义了一个 2x2 的 Grid，但屏幕由一个包含大型 Border 和 PolyLine 的单元格主导。垂直滑块位于最左侧，水平滑块位于底部。左下角的单元格为空：

```
Project: SliderSketch | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Grid.RowDefinitions>
<RowDefinition Height="*" />
<RowDefinition Height="Auto" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="Auto" />
<ColumnDefinition Width="*" />
</Grid.ColumnDefinitions>
<Slider Name="ySlider"
Grid.Row="0"
Grid.Column="0"
Orientation="Vertical"
IsSnapToTickEnabled="True"
Margin="0 18 0 0"
ValueChanged="OnSliderValueChanged" />
<Slider Name="xSlider"
Grid.Row="1"
Grid.Column="1"
Margin="18 0 0 0"
ValueChanged="OnSliderValueChanged" />
<Border Grid.Row="0"
Grid.Column="1"
BorderBrush="{StaticResource ApplicationTextBrush}"
BorderThickness="3 0 0 3"
Background="#0C0C00"
Padding="24"
SizeChanged="OnBorderSizeChanged">
<Polyline Name="polyline"
Stroke="#404040"
StrokeThickness="3"
Points="0 0" />
</Border>
</Grid>
```

Grid 在边缘使用 Auto 定义行和列，然后使用星号规范使整个内部尽可能大，这非常常见。边缘的内容实际上是停靠的。Windows 8 没有 DockPanel，但可以使用 Grid 轻松模拟。

Slider 控件的 Margin 属性是根据实验开发的。为了使程序直观易用，Slider 值的范围应设置为等于最小位置和最大位置之间的像素数，并且 Slider 拇指应与该值对应的像素大致齐平。每个 Slider 的 Minimum 和 Maximum 值的计算发生在显示区域大小发生变化时：

```
Project: SliderSketch File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
    }

    void OnBorderSizeChanged(object sender, SizeChangedEventArgs args)
    {
        Border border = sender as Border;
        xSlider.Maximum = args.NewSize.Width - border.Padding.Left
                          - border.Padding.Right
                          - polyline.StrokeThickness;

        ySlider.Maximum = args.NewSize.Height - border.Padding.Top
                          - border.Padding.Bottom
                          - polyline.StrokeThickness;
    }

    void OnSliderValueChanged(object sender, RangeBaseValueChangedEventArgs args)
    {
        polyline.Points.Add(new Point(xSlider.Value, ySlider.Value));
    }
}
```

经历了这一切之后，看到底部的实际“绘制”方法确实令人惊叹：只有一行代码，将一个新 Point 添加到 PolyLine。

但是，不要试图将平板电脑倒置并摇晃它以重新开始。我尚未定义擦除功能。

## 按钮体验的多样性

Windows 运行时支持多个派生自 ButtonBase 类的按钮：

- Object
- DependencyObject
- UIElement
- FrameworkElement
- Control
- ContentControl
- ButtonBase
- Button
- HyperlinkButton
- RepeatButton
- ToggleButton
- CheckBox
- RadioButton

ButtonVarieties 程序演示了所有这些按钮的默认外观和功能：

```
Project: ButtonVarieties | File: BlankPage.xaml (excerpt)

<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel>
        <Button Content="Just a plain old Button" />
        <HyperlinkButton Content="HyperlinkButton" />
        <RepeatButton Content="RepeatButton" />
        <ToggleButton Content="ToggleButton" />
        <CheckBox Content="CheckBox" />
        <RadioButton Content="RadioButton #1" />
        <RadioButton GroupName="2" />
        <RadioButton>
            <RadioButton.Content>
                RadioButton #3
            </RadioButton.Content>
        </RadioButton>
        <RadioButton>
            <RadioButton.Content>
                <TextBlock Text="RadioButton #4" />
            </RadioButton.Content>
        </RadioButton>
        <ToggleSwitch />
    </StackPanel>
</Grid>
```

我包含了四个 RadioButton 实例，它们都采用不同的方法设置 Content 属性，并且基本上都等效：



![](img/9d61d99743d35bdf4f16b955a5508be2_171_0.png)

如果你不喜欢这些中的任何一个的外观，请记住，你可以使用 ControlTemplate 完全重新设计它们，我将在未来的章节中探讨。

与所有 FrameworkElement 派生类一样，HorizontalAlignment 和 VerticalAlignment 属性的默认值均为 Stretch。但是，在按钮加载时，HorizontalAlignment 属性已设置为 Left，VerticalAlignment 设置为 Center，并且还设置了非零的 Padding。虽然 Margin 属性为零，但视觉效果中包含围绕 Border 的少量内置边距。

ButtonBase 定义 Click 事件，当手指、鼠标或触控笔按下控件然后释放时触发，但可以通过 ClickMode 属性更改该行为。或者，程序可以通过我将在第 6 章中讨论的命令接口获知按钮已被单击。

经典按钮是 Button。HyperlinkButton 并没有什么特别之处，只是因为使用了不同的模板而外观不同。RepeatButton 在按住片刻后会生成一系列 Click 事件；这主要用于 ScrollBar 的重复行为。

ToggleButton 的每次单击都会在开启和关闭之间切换。屏幕截图显示的是开启状态。CheckBox 自身未定义任何公共成员；它只是继承 ToggleButton 的所有功能，并通过模板实现不同的外观。

ToggleButton 定义 IsChecked 属性以指示当前状态，以及 Checked 和 Unchecked 事件以在切换到开启或关闭状态时发出信号。通常，你会想为这两个事件都安装处理程序，但可以共用一个处理程序来完成这项工作。

ToggleButton 的 IsChecked 属性不是 bool。它是 Nullable<bool>，这意味着它可以具有 null 值。这种特性是为了容纳具有第三个“不确定”状态的切换按钮。经典示例是文字处理程序中标记为“粗体”的 CheckBox：如果选定的文本是粗体，则框应处于选中状态。如果选定的文本不是粗体，则应处于未选中状态。但是，如果选定的文本包含部分粗体和部分非粗体，则 CheckBox 应显示不确定状态。你需要将 IsThreeState 属性设置为 true 以启用此功能，并且你会想为 Indeterminate 事件安装处理程序。ToggleButton 不为不确定状态提供独特的外观；CheckBox 显示一个小方框而不是复选标记。

说了这么多，你可能会倾向于使用 ToggleSwitch 控件来满足切换需求，因为它专为 Metro 风格应用程序中的触摸操作而设计。虽然 ToggleSwitch 不派生自 ButtonBase，但它仍被列在列表底部。如你所见，它提供默认标签“关”和“开”，但你可以更改这些标签。还可用标题，你将在第 7 章“构建应用程序”中发现。

RadioButton 是 ToggleButton 的一种特殊形式，用于从一组互斥选项中选择一项。该控件的名称来源于带有预选电台按钮的旧式收音机：按下一个按钮，先前按下的按钮就会弹出。同样，当 RadioButton 控件被选中时，它会取消选中所有其他同级 RadioButton 控件。你只需要做的一件事是将它们都设为同一面板的子元素。（注意：如果将 RadioButton 放在 Border 中，它就不再与任何其他 RadioButton 为同级。）如果你希望在同一面板中将 RadioButton 控件分为多个互斥组，则提供了 GroupName 属性用于此目的。

Control 类定义 Foreground 属性、许多与字体相关的属性以及若干与 Border 关联的属性，设置这些属性将更改按钮外观。例如，假设你像这样初始化一个 Button：

```
<Button Content="Was just a plain old Button anymore"
    Background="Yellow"
    BorderBrush="Red"
    BorderThickness="12"
    FontFamily="Verdana"
    FontSize="48"
    FontStyle="Italic" />
```

现在它看起来像这样：

![](img/9d61d99743d35bdf4f16b955a5508be2_173_0.png)

但是，某些视觉特征仍由模板控制。例如，当你将鼠标移到此按钮上方或按下它时，黄色背景会短暂消失，按钮背景会更改为标准颜色。此外，虽然你可以更改 Border 的颜色和粗细，但无法为其设置圆角。

ButtonBase 派生自 ContentControl，后者定义名为 Content 的属性。虽然 Content 属性通常设置为文本，但也可以设置为 Image 或面板。这显然非常强大。例如，下面展示了 Button 如何包含位图及其说明：

```xml
<Button>
    <StackPanel>
        <Image Source="http://www.charlespetzold.com/pw6/PetzoldJersey.jpg"
               Width="100" />
        <TextBlock Text="Figure 1."
                   HorizontalAlignment="Center" />
    </StackPanel>
</Button>
```

在未来的章节中，我将展示 Content 属性可以设置为几乎任何对象，以及如何提供模板以理想方式显示该对象。

让我们制作一个类似电话的键盘。按键是 Button 控件，结果在 TextBlock 中显示。

在以下 XAML 文件中，键盘被包含在一个 Grid 中，该 Grid 的 HorizontalAlignment 和 VerticalAlignment 均设置为 Center，以便它位于屏幕中央。无论此键盘的大小和按钮的内容如何，它都应有 12 个大小完全相同的按钮。我以两种不同的方式处理了这些按钮的宽度和高度。键盘 Grid 本身强制设置了 288（即 3 英寸）的宽度。我们想要特定宽度，因为我意识到用户可能会输入许多数字，并且我不希望键盘宽度扩展以容纳超宽的 TextBlock。但是，每个 Button 的高度是在隐式样式中指定的：

Project: SimpleKeypad | File: BlankPage.xaml (excerpt)

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Grid HorizontalAlignment="Center"
VerticalAlignment="Center"
Width="288">
<Style.Resources>
<Style TargetType="Button">
<Setter Property="ClickMode" Value="Press" />
<Setter Property="HorizontalAlignment" Value="Stretch" />
<Setter Property="Height" Value="72" />
<Setter Property="FontSize" Value="36" />
</Style>
</Style.Resources>
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="*" />
<ColumnDefinition Width="*" />
<ColumnDefinition Width="*" />
</Grid.ColumnDefinitions>
<Grid Grid.Row="0" Grid.Column="0" Grid.ColumnSpan="3">
<Grid.ColumnDefinitions>
<ColumnDefinition Width="*" />
<ColumnDefinition Width="Auto" />
</Grid.ColumnDefinitions>
<Border Grid.Column="0" HorizontalAlignment="Left">
<TextBlock Name="resultText"
HorizontalAlignment="Right"
VerticalAlignment="Center"
FontSize="24" />
</Border>
<Button Name="deleteButton"
Content="&#x21E6;"
Grid.Column="1"
IsEnabled="False"
FontFamily="Segoe Symbol"
HorizontalAlignment="Left"
Padding="0"
BorderThickness="0"
Click="OnDeleteButtonClick" />
</Grid>
<Button Content="1"
Grid.Row="1" Grid.Column="0"
Click="OnCharButtonClick" />
<Button Content="2"
Grid.Row="1" Grid.Column="1"
Click="OnCharButtonClick" />
<Button Content="3"
Grid.Row="1" Grid.Column="2"
Click="OnCharButtonClick" />
<Button Content="4"
Grid.Row="2" Grid.Column="0"
Click="OnCharButtonClick" />
<Button Content="5"
Grid.Row="2" Grid.Column="1"
Click="OnCharButtonClick" />
<Button Content="6"
Grid.Row="2" Grid.Column="2"
Click="OnCharButtonClick" />
<Button Content="7"
Grid.Row="3" Grid.Column="0"
Click="OnCharButtonClick" />
<Button Content="8"
Grid.Row="3" Grid.Column="1"
Click="OnCharButtonClick" />
<Button Content="9"
Grid.Row="3" Grid.Column="2"
Click="OnCharButtonClick" />
<Button Content="+"
Grid.Row="4" Grid.Column="0"
Click="OnCharButtonClick" />
<Button Content="0"
Grid.Row="4" Grid.Column="1"
Click="OnCharButtonClick" />
<Button Content="#"
Grid.Row="4" Grid.Column="2"
Click="OnCharButtonClick" />
</Grid>
</Grid>
```





最难的是第一行。这一行既要容纳一个 TextBlock 来显示输入的结果，又要容纳一个删除按钮。我不想让删除按钮太大，于是把 Grid 的整个第一行做成一个独立的 Grid，仅用于放置这两个项目。删除按钮的属性会覆盖隐式样式中设置的许多属性。请注意，删除按钮初始处于禁用状态。只有当有字符可删除时，才应启用它。

TextBlock 处理起来有点棘手。正常输入时，我希望它左对齐；但如果字符串太长无法显示，我希望 TextBlock 在左侧被裁剪，而不是在右侧。我的解决方案是将 TextBlock 放入一个 Border 中。

```
<Border Grid.Column="0"
HorizontalAlignment="Left">
<TextBlock Name="resultText"
HorizontalAlignment="Right"
VerticalAlignment="Center"
FontSize="24" />
</Border>
```

Border 的宽度有固定限制：它不能比整个 Grid 的宽度减去删除按钮的宽度更宽。但在该区域内，Border 左对齐，TextBlock 完全位于该 Border 内，也左对齐。随着输入的字符增多，TextBlock 会变宽，直到宽度超过 Border。此时，Right 的 HorizontalAlignment 设置开始起作用，TextBlock 的左侧部分会被裁剪。

处理完顶部那一行后，其余部分就迎刃而解了。隐式样式有助于将每个按钮的标记保持在尽可能小的范围内。

代码隐藏文件处理删除按钮的 Click 事件，并为其他 12 个按钮提供一个共享处理程序：

```
Project: SimpleKeypad | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
string inputString = "";
char[] specialChars = { '*', '#' };
public BlankPage()
{
this.InitializeComponent();
}
void OnCharButtonClick(object sender, RoutedEventArgs args)
{
Button btn = sender as Button;
inputString += btn.Content as string;
FormatText();
}
void OnDeleteButtonClick(object sender, RoutedEventArgs args)
{
inputString = inputString.Substring(0, inputString.Length - 1);
	FormatText();
}
void FormatText()
{
	bool hasNonNumbers = inputString.IndexOfAny(specialChars) != -1;
	if (hasNonNumbers || inputString.Length < 4 || inputString.Length > 10)
	resultText.Text = inputString;
	else if (inputString.Length < 8)
	resultText.Text = String.Format("{0}-{1}", inputString.Substring(0, 3), inputString.Substring(3));
	else
	resultText.Text = String.Format("{0} ({1}) {2}-{3}", inputString.Substring(0, 3), inputString.Substring(3, 3), inputString.Substring(6));
	deleteButton.IsEnabled = inputString.Length > 0;
}
}
```

删除按钮的处理程序会从 inputString 字段中移除一个字符，而另一个处理程序则添加一个字符。每个处理程序随后都会调用 FormatText，尝试对字符串进行格式化。在方法结束时，只有当输入字符串包含字符时，删除按钮才会被启用。

![](img/9d61d99743d35bdf4f16b955a5508be2_177_0.png)

OnCharButtonClick 事件处理程序使用被按下按钮的 Content 属性来确定要向字符串添加什么字符。按钮的 Content 视觉效果与按钮功能之间这种简单的等效关系并不总是可用。有时，在多个控件之间共享事件处理程序要求处理程序从被单击的按钮中提取更多信息。FrameworkElement 定义了一个类型为 object 的 Tag 属性，专门用于此目的。
你可以在 XAML 文件中将 Tag 设置为标识字符串或对象，并在事件处理程序中检查它。

## 依赖属性

也许你正在编写一个应用程序，希望所有 Button 控件都使用渐变画笔显示文本。当然，你可以简单地将每个 Button 的 Foreground 属性定义为 LinearGradientBrush，但标记可能会变得有些令人难以承受。你可以尝试使用一个样式，将 Foreground 属性设置为 LinearGradientBrush，但那样每个 Button 都会共享具有相同渐变颜色的同一个 LinearGradientBrush，而你可能需要更多的灵活性。

你真正想要的是一个具有名为 Color1 和 Color2 的两个属性的 Button，你可以将它们设置为渐变颜色。这听起来像是一个自定义控件。它是一个从 Button 派生的类，在其构造函数中创建一个 LinearGradientBrush，并定义 Color1 和 Color2 属性来控制此渐变。

Color1 和 Color2 属性可以只是带有 set 和 get 访问器的普通旧式 .NET 属性吗？
可以。但是，这样定义属性会在某些关键方面限制它们。此类属性不能作为样式、绑定或动画的目标。只有依赖属性才能做到所有这些。

依赖属性比常规属性多一点开销，但学习如何在自己的类中定义依赖属性是一项重要技能。在新项目中，首先向项目添加新项，从列表中选择 Class。将其命名为 GradientButton，并在文件中将类设为 public 并从 Button 派生：

```
public class GradientButton : Button
{
}
```

现在让我们填充这个类。过程中你需要添加一些 using 指令。

这两个新属性名为 Color1 和 Color2，类型为 Color。这两个属性需要两个名为 Color1Property 和 Color2Property 的 DependencyProperty 类型的依赖属性。它们必须是 public 和 static 的，但只能从类内部设置：

```
public static DependencyProperty Color1Property { private set; get; }
public static DependencyProperty Color2Property { private set; get; }
```

这些 DependencyProperty 对象必须在静态构造函数中创建。DependencyProperty 类定义了一个名为 Register 的静态方法，用于创建 DependencyProperty 对象：

```
static GradientButton()
{
    Color1Property =
DependencyProperty.Register("Color1",
 typeof(Color),
 typeof(GradientButton),
 new PropertyMetadata(Colors.White, OnColorChanged));

 Color2Property =
 DependencyProperty.Register("Color2",
 typeof(Color),
 typeof(GradientButton),
 new PropertyMetadata(Colors.Black, OnColorChanged));
 }
```

一个略有不同的名为 DependencyProperty.RegisterAttached 的静态方法用于创建附加属性。

DependencyProperty.Register 的第一个参数是属性的文本名称。XAML 解析器有时会使用它。第二个参数是属性的类型。第三个参数是注册此依赖属性的类的类型。

第四个参数是 PropertyMetadata 类型的对象。构造函数有两个版本。在一个版本中，你只需指定属性的默认值。在另一个版本中，你还要指定一个在属性更改时被调用的方法。如果属性被设置为与其当前值相同的值，则不会调用此方法。

你作为 PropertyMetadata 构造函数的第一个参数指定的默认值必须与第二个参数指示的类型匹配，否则会导致运行时异常。这听起来并不像听起来那么容易。例如，程序员经常为 double 类型的属性提供默认值 0。在编译期间，0 被假定为整数，因此在运行时会发现类型不匹配并抛出异常。如果你正在定义 double 类型的依赖属性，请将其默认值设为 0.0，以便编译器知道此参数的正确数据类型。

GradientButton 类还需要 Color1 和 Color2 的常规 .NET 属性定义，但这些属性始终采用非常特定的形式：

```
public Color Color1
{
 set { SetValue(Color1Property, value); }
 get { return (Color)GetValue(Color1Property); }
 }

 public Color Color2
{
 set { SetValue(Color2Property, value); }
 get { return (Color)GetValue(Color2Property); }
 }
```

set 访问器始终调用 SetValue（从 DependencyObject 类继承），引用依赖属性对象，而 get 访问器始终调用 GetValue 并将返回值强制转换为属性的适当类型。如果你不希望属性从类外部设置，可以将 set 访问器设为 protected 或 private。




在我的 GradientButton 控件中，我希望 Foreground 属性是一个 LinearGradientBrush，并且希望 Color1 和 Color2 属性是两个 GradientStop 对象的颜色。因此定义了两个 GradientStop 对象作为字段：

```
GradientStop gradientStop1, gradientStop2;
```

类的常规实例构造函数会创建这些对象以及 LinearGradientBrush，并将其设置为 Foreground 属性：

```
public GradientButton()
{
    gradientStop1 = new GradientStop
    {
        Offset = 0,
        Color = this.Color1
    };

    gradientStop2 = new GradientStop
    {
        Offset = 1,
        Color = this.Color2
    };

    LinearGradientBrush brush = new LinearGradientBrush();
    brush.GradientStops.Add(gradientStop1);
    brush.GradientStops.Add(gradientStop2);
    this.Foreground = brush;
}
```

请注意，两个 GradientStop 对象的属性初始化器如何访问 Color1 和 Color2 属性。LinearGradientBrush 中的颜色就是通过这种方式设置为两个依赖属性所定义的默认颜色的。

你可能还记得，在定义两个依赖属性时，指定了一个名为 OnColorChanged 的方法，以便在 Color1 或 Color2 属性值更改时调用。由于此属性更改方法在静态构造函数中被引用，因此该方法本身也必须是静态的：

```
static void OnColorChanged(DependencyObject obj, DependencyPropertyChangedEventArgs args)
{
```

现在这有点奇怪，因为定义这个 GradientButton 类的整个目的是在应用程序中多次使用它，而现在我们却定义了一个静态属性，每当此类实例中的 Color1 或 Color2 属性更改时就会调用它。你怎么知道此方法调用适用于哪个实例？

简单：它是第一个参数。传递给此 OnColorChanged 方法的第一个参数始终是一个 GradientButton 对象，你可以安全地将其强制转换为 GradientButton，然后访问特定 GradientButton 实例中的字段和属性。

我在静态属性更改方法中喜欢做的事情是调用同名的实例方法，并将第二个参数传递给它：

```
static void OnColorChanged(DependencyObject obj, DependencyPropertyChangedEventArgs args)
{
    (obj as GradientButton).OnColorChanged(args);
}

void OnColorChanged(DependencyPropertyChangedEventArgs args)
{
    OnColorChanged(DependencyPropertyChangedEventArgs args)
}
```

然后，第二个方法完成所有工作，访问类的实例字段和属性。

DependencyPropertyChangedEventArgs 对象包含一些有用信息。Property 属性的类型是 DependencyProperty，指示更改的属性。在此示例中，Property 属性将是 Color1Property 或 Color2Property。DependencyPropertyChangedEventArgs 还具有名为 OldValue 和 NewValue 的属性，类型为 object。

在 GradientButton 中，属性更改处理程序从 NewValue 设置相应 GradientStop 对象的 Color 属性：

```
void OnColorChanged(DependencyPropertyChangedEventArgs args)
{
    if (args.Property == Color1Property)
        gradientStop1.Color = (Color)args.NewValue;

    if (args.Property == Color2Property)
        gradientStop2.Color = (Color)args.NewValue;
}
```

GradientButton 就介绍完了。剩下的唯一工作是以对你有意义的方式将所有这些部分排列在类中。我喜欢将所有字段放在顶部，然后是静态构造函数、静态属性，接着是实例构造函数、实例属性和所有方法。以下是 DependencyProperties 项目中的完整 GradientButton 类：

项目：DependencyProperties | 文件：GradientButton.cs

```
using Windows.UI;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Media;

namespace DependencyProperties
{
    public class GradientButton : Button
    {
        GradientStop gradientStop1, gradientStop2;

        static GradientButton()
        {
            Color1Property =
                DependencyProperty.Register("Color1",
                    typeof(Color),
                    typeof(GradientButton),
                    new PropertyMetadata(Colors.White, OnColorChanged));

            Color2Property =
                DependencyProperty.Register("Color2",
                    typeof(Color),
                    typeof(GradientButton),
                    new PropertyMetadata(Colors.Black, OnColorChanged));
        }

        public static DependencyProperty Color1Property { private set; get; }
        public static DependencyProperty Color2Property { private set; get; }

        public GradientButton()
        {
            gradientStop1 = new GradientStop
            {
                Offset = 0,
                Color = this.Color1
            };

            gradientStop2 = new GradientStop
            {
                Offset = 1,
                Color = this.Color2
            };

            LinearGradientBrush brush = new LinearGradientBrush();
            brush.GradientStops.Add(gradientStop1);
            brush.GradientStops.Add(gradientStop2);

            this.Foreground = brush;
        }

        public Color Color1
        {
            set { SetValue(Color1Property, value); }
            get { return (Color)GetValue(Color1Property); }
        }

        public Color Color2
        {
            set { SetValue(Color2Property, value); }
            get { return (Color)GetValue(Color2Property); }
        }

        static void OnColorChanged(DependencyObject obj,
            DependencyPropertyChangedEventArgs args)
        {
            (obj as GradientButton).OnColorChanged(args);
        }

        void OnColorChanged(DependencyPropertyChangedEventArgs args)
        {
            if (args.Property == Color1Property)
                gradientStop1.Color = (Color)args.NewValue;

            if (args.Property == Color2Property)
                gradientStop2.Color = (Color)args.NewValue;
        }
    }
}
```

编写属性更改处理程序还有其他一些方法。如果为每个属性指定单独的处理程序，则不需要查看事件参数的 Property 属性。与其访问 NewValue 属性，不如直接从类中获取属性值，例如：

```
gradientStop1.Color = this.Color1;
```

在调用属性更改处理程序时，Color1 属性已经设置为新值。

此项目中的 XAML 文件定义了几个样式，其中一个样式包含用于 Color1 和 Color2 的 Setter 元素，并将这些样式应用于两个 GradientButton 实例。此 XAML 文件中对 GradientButton 的任何引用都必须前面加上与定义 GradientButton 的 DependencyProperties 命名空间关联的本地 XML 命名空间。请注意 Style 的 TargetType 中以及实例化按钮时的 local 前缀：

项目：DependencyProperties | 文件：BlankPage.xaml（摘录）

```
<Page ...
    xmlns:... >
    <Page.Resources>
        <Style x:Key="baseButtonStyle" TargetType="local:GradientButton">
            <Setter Property="FontSize" Value="48" />
            <Setter Property="HorizontalAlignment" Value="Center" />
            <Setter Property="Margin" Value="0 12" />
        </Style>

        <Style x:Key="blueRedButtonStyle"
               TargetType="local:GradientButton"
               BasedOn="{StaticResource baseButtonStyle}">
            <Setter Property="Color1" Value="Blue" />
            <Setter Property="Color2" Value="Red" />
        </Style>
    </Page.Resources>

    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
        <StackPanel>
            <local:GradientButton Content="GradientButton #1"
Style="{StaticResource baseButtonStyle}" />
            <local:GradientButton Content="GradientButton #2"
Style="{StaticResource blueRedButtonStyle}" />
        </StackPanel>
    </Grid>
</Page>
```

第一个获取 Color1 和 Color2 的默认设置，第二个获取样式中定义的设置。如下所示：

![](img/9d61d99743d35bdf4f16b955a5508be2_184_0.png)

我无法做到的是在 GradientButton 标记中本地设置 Color1 和 Color2，但我假设这只是一个怪癖，会在 Windows 8 发布之前消失。

我想向你展示一种创建 GradientButton 类的替代方法，它允许你在 XAML 中定义 LinearGradientBrush 并消除属性更改处理程序。感兴趣吗？

在单独的项目中，不要添加新项目并从列表中选择类，而是添加新项目，从列表中选择用户控件，并将其命名为 GradientButton。和往常一样，你会得到一对文件：GradientButton.xaml 和 GradientButton.xaml.cs。GradientButton 类派生自 UserControl。以下是 GradientButton.xaml.cs 文件中的类定义：

```
public sealed partial class GradientButton : UserControl
{
public GradientButton()
{
this.InitializeComponent();
}
}
```

将基类从 UserControl 更改为 Button：


```csharp
public sealed partial class GradientButton : Button
{
    public GradientButton()
    {
        this.InitializeComponent();
    }
}
```

这个类的主体与第一个 GradientButton 类非常相似，只是实例构造函数除了调用 InitializeComponent 之外不做任何其他操作。没有属性更改处理程序。它在 DependencyPropertiesWithBindings 项目中的样子如下：

项目：DependencyPropertiesWithBindings / 文件：GradientButton.xaml.cs

```csharp
public sealed partial class GradientButton : Button
{
    static GradientButton()
    {
        Color1Property =
            DependencyProperty.Register("Color1",
                                        typeof(Color),
                                        typeof(GradientButton),
                                        new PropertyMetadata(Colors.White));

        Color2Property =
            DependencyProperty.Register("Color2",
                                        typeof(Color),
                                        typeof(GradientButton),
                                        new PropertyMetadata(Colors.Black));
    }

    public static DependencyProperty Color1Property { private set; get; }
    public static DependencyProperty Color2Property { private set; get; }

    public GradientButton()
    {
        this.InitializeComponent();
    }

    public Color Color1
    {
        set { SetValue(Color1Property, value); }
        get { return (Color)GetValue(Color1Property); }
    }

    public Color Color2
    {
        set { SetValue(Color2Property, value); }
        get { return (Color)GetValue(Color2Property); }
    }
}
```

首次创建时，GradientButton.xaml 文件有一个根元素，指示该类派生自 UserControl：

```xaml
<UserControl
    x:Class="DependencyPropertiesWithBindings.GradientButton">
</UserControl>
```

同样将其更改为 Button：

```xaml
<Button
    x:Class="DependencyPropertiesWithBindings.GradientButton">
    ...
</Button>
```

通常，当你在 XAML 文件的根标签之间放置内容时，你隐式地设置了 Content 属性。但在这种情况下，我们不想设置 Button 的 Content 属性。我们想将 GradientButton 的 Foreground 属性设置为 LinearGradientBrush。这需要使用 Button.Foreground 的属性元素标签。以下是完整的 XAML 文件：

项目：DependencyPropertiesWithBindings | 文件：GradientButton.xaml

```xaml
<Button
    x:Class="DependencyPropertiesWithBindings.GradientButton"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Name="root">
    <Button.Foreground>
        <LinearGradientBrush>
            <GradientStop Offset="0"
                Color="{Binding ElementName=root,
                Path=Color1}" />
            <GradientStop Offset="1"
                Color="{Binding ElementName=root,
                Path=Color2}" />
        </LinearGradientBrush>
    </Button.Foreground>
</Button>
```

请注意设置 GradientStop 对象的 Color 属性的巧妙方式：根元素被命名为 "root"，以便它可以成为两个引用自定义依赖属性的数据绑定的源。

此项目的 BlankPage.xaml 文件与前一个项目相同，结果也相同。

## RadioButton 标签

一组 RadioButton 控件允许用户在多个互斥项中进行选择。从程序的角度来看，通常将特定组中的每个 RadioButton 与枚举的一个成员对应，并能从 RadioButton 对象识别枚举值是很方便的。这样可以让组中的所有按钮共享同一个事件处理程序。

Tag 属性非常适合此目的。例如，假设你想编写一个程序来试验由 Shape 类定义的 StrokeStartLineCap、StrokeEndLineCap 和 StrokeLineJoin 属性。在渲染粗线时，这些属性控制线条末端的形状以及两条线连接处的形状。前两个属性设置为 PenLineCap 枚举类型的成员，第三个属性设置为 PenLineJoin 枚举的成员。

例如，PenLineJoin 枚举的一个成员是 Bevel。你可以定义一个 RadioButton 来表示此选项，如下所示：

```xaml
<RadioButton Content="Bevel Join"
    Tag="Bevel" />
```

问题是，“Bevel”被 XAML 解析器解释为字符串，因此在代码隐藏文件的事件处理程序中，你需要使用 switch 和 case 来区分不同的字符串，或者使用 Enum.TryParse 将字符串转换为实际的 PenLineJoin.Bevel 值。

定义 Tag 属性的更好方法是将其拆分为属性元素，并明确指示它被设置为 PenLineJoin 类型的值：

```xaml
<RadioButton Content="Bevel Join">
    <RadioButton.Tag>
        <PenLineJoin>Bevel</PenLineJoin>
    </RadioButton.Tag>
</RadioButton>
```

当然，这有点麻烦。尽管如此，我在 LineCapsAndJoins 项目中使用了这种方法。XAML 文件为三个 Shape 属性定义了三组 RadioButton 控件。每组包含三个或四个控件，分别对应相应的枚举成员。

项目：LineCapsAndJoins | 文件：Page.xaml（摘录）

```xaml
<Grid Background="{StaticResource PageBackgroundBrush}">
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>

    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>

    <StackPanel Name="startLineCapPanel"
        Grid.Row="0" Grid.Column="0"
        Margin="24">
        <RadioButton Content="Flat start"
            Checked="OnStartLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Flat</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Round start"
            Checked="OnStartLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Round</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Square start"
            Checked="OnStartLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Square</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Triangle start"
            Checked="OnStartLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Triangle</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
    </StackPanel>
    <StackPanel Name="endLineCapPanel"
        Grid.Row="0" Grid.Column="2"
        Margin="24">
        <RadioButton Content="Flat end"
            Checked="OnEndLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Flat</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Round end"
            Checked="OnEndLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Round</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Square end"
            Checked="OnEndLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Square</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Triangle End"
            Checked="OnEndLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Triangle</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
    </StackPanel>
    <StackPanel Name="lineJoinPanel"
        Grid.Row="1" Grid.Column="1"
        HorizontalAlignment="Center"
        Margin="24">
        <RadioButton Content="Bevel join"
            Checked="OnLineJoinRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineJoin>Bevel</PenLineJoin>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Miter join"
            Checked="OnLineJoinRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineJoin>Miter</PenLineJoin>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Round join"
            Checked="OnLineJoinRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineJoin>Round</PenLineJoin>
            </RadioButton.Tag>
        </RadioButton>
    </StackPanel>
    <Polyline Name="polyline"
        Grid.Row="0"
        Grid.Column="1"
        Points="0 0, 500 0, 1000 0"
        Stroke="{StaticResource ApplicationTextBrush}"
        StrokeThickness="100"
        Stretch="Fill"
        Margin="24" />
</Grid>
```

三组 RadioButton 控件各自位于自己的 StackPanel 中，每个 StackPanel 内的所有控件都共享 Checked 事件的同一个处理程序。

标记中没有将任何 RadioButton 设置为选中状态。这是代码隐藏文件中构造函数的责任。在标记底部有一个粗线条 Polyline，等待设置其 StrokeStartLineCap、StrokeEndLineCap 和 StrokeLineJoin 属性。这发生在代码隐藏文件中的三个 Checked 事件处理程序中：



```
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();

        foreach (UIElement child in startLineCapPanel.Children)
        {
            (child as RadioButton).IsChecked =
                (PenLineCap)(child as RadioButton).Tag == polyline.StrokeStartLineCap;
        }

        foreach (UIElement child in endLineCapPanel.Children)
        {
            (child as RadioButton).IsChecked =
                (PenLineCap)(child as RadioButton).Tag == polyline.StrokeEndLineCap;
        }

        foreach (UIElement child in lineJoinPanel.Children)
        {
            (child as RadioButton).IsChecked =
                (PenLineJoin)(child as RadioButton).Tag == polyline.StrokeLineJoin;
        }
    }

    void OnStartLineCapRadioButtonChecked(object sender, RoutedEventArgs args)
    {
        polyline.StrokeStartLineCap = (PenLineCap)(sender as RadioButton).Tag;
    }

    void OnEndLineCapRadioButtonChecked(object sender, RoutedEventArgs args)
    {
        polyline.StrokeEndLineCap = (PenLineCap)(sender as RadioButton).Tag;
    }

    void OnLineJoinRadioButtonChecked(object sender, RoutedEventArgs args)
    {
        polyline.StrokeLineJoin = (PenLineJoin)(sender as RadioButton).Tag;
    }
}
```

构造函数遍历每组中的所有 RadioButton 控件，如果 Tag 值与 Polyline 的相应属性匹配，则将 IsChecked 属性设置为 true。任何进一步的 RadioButton 检查都在用户控制下进行。事件处理程序只需根据选中 RadioButton 的 Tag 属性设置 Polyline 的一个属性。结果如下：

![](img/9d61d99743d35bdf4f16b955a5508be2_191_0.png)

看来我使用的 Windows 8 版本中未实现 Round 连接。

尽管标记非常明确地将 Tag 属性设置为 PenLineCap 或 PenLineJoin 枚举的成员，但 XAML 解析器实际上会将 Tag 分配为对应底层枚举值的整数。此整数可以轻松转换为正确的枚举成员，但它绝对不是枚举成员本身。

通过定义几个简单的自定义控件，可以消除 LineCapsAndJoins 中大部分笨拙的标记。这些自定义控件不需要具有依赖属性；它们可以只有一个非常简单的常规 .NET 属性，用于对应特定类型的标记。

LineCapsAndJoinsWithCustomClass 演示了此工作原理。以下是专门用于表示 PenLineCap 值的 RadioButton 派生类：

Project: LineCapsAndJoinsWithCustomClass | 文件：LineCapRadioButton.cs

```
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Media;

namespace LineCapsAndJoinsWithCustomClass
{
    public class LineCapRadioButton : RadioButton
    {
        public PenLineCap LineCapTag { set; get; }
    }
}
```

同样，以下是用于 PenLineJoin 值的类：

Project: LineCapsAndJoinsWithCustomClass | 文件：LineJoinRadioButton.cs

```
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Media;

namespace LineCapsAndJoinsWithCustomClass
{
    public class LineJoinRadioButton : RadioButton
    {
        public PenLineJoin LineJoinTag { set; get; }
    }
}
```

让我向你展示一小段 XAML（最后一组三个 `RadioButton` 控件），以演示如何消除属性元素语法：

Project: LineCapsAndJoinsWithCustomClass | 文件：BlankPage.xaml（摘录）

```
<StackPanel Name="lineJoinPanel"
    Grid.Row="1" Grid.Column="1"
    HorizontalAlignment="Center"
    Margin="24">
    <local:LineJoinRadioButton Content="Bevel join"
        LineJoinTag="Bevel"
        Checked="OnLineJoinRadioButtonChecked" />
    <local:LineJoinRadioButton Content="Miter join"
        LineJoinTag="Miter"
        Checked="OnLineJoinRadioButtonChecked" />
    <local:LineJoinRadioButton Content="Round join"
        LineJoinTag="Round"
        Checked="OnLineJoinRadioButtonChecked" />
</StackPanel>
```

你会注意到，在键入此标记时，IntelliSense 会正确识别 `LineCapTag` 和 `LineJoinTag` 属性为枚举类型，并为你提供输入枚举成员之一的选项。很不错！

切换到自定义 `RadioButton` 派生类主要影响 XAML 文件。代码隐藏文件基本相同，只是代码稍微少一些：

Project: LineCapsAndJoinsWithCustomClass | 文件：BlankPage.xaml.cs（摘录）

```
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
        foreach (UIElement child in startLineCapPanel.Children)
        {
            (child as LineCapRadioButton).IsChecked =
                (child as LineCapRadioButton).LineCapTag == polyline.StrokeStartLineCap;
        }
        foreach (UIElement child in endLineCapPanel.Children)
        {
            (child as LineCapRadioButton).IsChecked =
                (child as LineCapRadioButton).LineCapTag == polyline.StrokeStartLineCap;
        }
        foreach (UIElement child in lineJoinPanel.Children)
        {
            (child as LineJoinRadioButton).IsChecked =
                (child as LineJoinRadioButton).LineJoinTag == polyline.StrokeLineJoin;
        }
    }

    void OnStartLineCapRadioButtonChecked(object sender, RoutedEventArgs args)
    {
        polyline.StrokeStartLineCap = (sender as LineCapRadioButton).LineCapTag;
    }

    void OnEndLineCapRadioButtonChecked(object sender, RoutedEventArgs args)
    {
        polyline.StrokeEndLineCap = (sender as LineCapRadioButton).LineCapTag;
    }

    void OnLineJoinRadioButtonChecked(object sender, RoutedEventArgs args)
    {
        polyline.StrokeLineJoin = (sender as LineJoinRadioButton).LineJoinTag;
    }
}
```

## 键盘输入和 TextBox

Metro 风格应用程序中的键盘输入在一定程度上受到屏幕触摸键盘的复杂影响，该键盘允许用户通过点击屏幕来输入文本。尽管触摸键盘对于平板电脑和其他未连接真实键盘的设备很重要，但它也可以作为真实键盘的补充被调用。

确保触摸键盘不会以令人烦恼的方式弹出和消失至关重要。出于此原因，许多控件（包括自定义控件）不会自动接收键盘输入。如果它们这样做，系统将需要在这些控件接收输入焦点时调用触摸键盘。因此，如果你创建自定义控件并为 KeyUp 和 KeyDown 事件（或重写 OnKeyUp 和 OnKeyDown 方法）安装事件处理程序，你会发现没有任何内容传入。

如果你只对从物理键盘获取键盘输入感兴趣，而不关心触摸键盘——也许是为仅供自己或测试目的编写的程序——有一个相当简单的方法。在页面的构造函数中，获取应用程序的 CoreWindow 对象：

```
CoreWindow coreWindow = Window.Current.CoreWindow;
```

此类定义在 Windows.UI.Core 命名空间中。然后可以在此对象上为 KeyDown 和 KeyUp（指示键盘上的键）以及 CharacterReceived（将键转换为文本字符）安装事件处理程序。

如果你需要创建一个从物理键盘和触摸键盘都获取键盘输入的自定义控件，过程则更为复杂。你需要从 FrameworkElementAutomationPeer 派生一个实现 ITextProvider 和 IValueProvider 接口的类，并在自定义控件的 OnCreateAutomationPeer 方法重写中返回此类。

显然这是一项非平凡的任务，我将在即将出版的章节中提供完整详情。

与此同时，如果你的程序需要文本输入，最佳方法是使用专门为此目的提供的控件之一：

- TextBox 提供单行或多行输入，使用统一字体，非常类似于传统的 Windows 记事本程序。
- RichEditBox 提供格式化文本，非常类似于传统的 Windows 写字板程序。
- PasswordBox 允许单行屏蔽输入。

在这次简短的讨论中，我将重点介绍 TextBox，并在后续章节中提供更多示例。

TextBox 定义一个 Text 属性，用于设置 TextBox 中的文本或获取当前文本。SelectedText 属性是选定的文本（如果有），SelectionStart 和 SelectionLength 属性指示选择的偏移量和长度。如果 SelectionLength 为 0，SelectionStart 是光标的位置。将 IsReadOnly 属性设置为 true 会禁止键入输入，但允许选择文本并将其复制到剪贴板。所有剪切、复制和粘贴交互都通过上下文菜单进行。TextBox 定义 TextChanged 和 SelectionChanged 事件。

默认情况下，TextBox 只允许单行输入。两个属性可以更改该行为。通常 TextBox 会忽略 Return 键，但将 AcceptsReturn 设置为 true 会导致 TextBox 在按下 Return 时开始新行。TextWrapping 属性的默认设置是 NoWrap。将其设置为 Wrap 会导致 TextBox 在用户键入超过当前行末尾时生成新行。这些属性可以独立设置。其中任何一个都会导致 TextBox 在添加更多行时垂直增长。TextBox 具有内置的 ScrollViewer。如果你不希望 TextBox 无限增长，请设置 MaxLength 属性。

触摸键盘不止一种，有些更适合输入数字、电子邮件地址或 URI。TextBox 通过 InputScope 属性指定它想要的键盘类型。在当前版本的 Windows 8 中，在 XAML 中设置此属性特别笨拙（涉及两层属性元素），这解释了以下 TextBoxInputScopes 程序的 XAML 文件中大部分内容。此程序让你尝试这些不同的键盘布局，以及多行 TextBox 实例的不同模式，（作为额外奖励）PasswordBox。

Project: TextBoxInputScopes | 文件：BlankPage.xaml（摘录）

```
<Page
    x:Class="TextBoxInputScopes.BlankPage" >
    <Page.Resources>
    <Style TargetType="TextBlock">
    <Setter Property="FontSize" Value="24" />
    <Setter Property="VerticalAlignment" Value="Center" />
    <Setter Property="Margin" Value="6" />
```



```xml
<Style>
<Style TargetType="TextBox">
<Setter Property="Width" Value="320" />
<Setter Property="VerticalAlignment" Value="Center" />
<Setter Property="Margin" Value="0 6" />
</Style>
</Style>
<Page.Resources>
```

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Grid HorizontalAlignment="Center">
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="Auto" />
<ColumnDefinition Width="Auto" />
</Grid.ColumnDefinitions>
```

```xml
<!-- Multiline with Return, no wrapping -->
<TextBlock Text="Multiline (accepts Return, no wrap):"
Grid.Row="0" Grid.Column="0" />
<TextBox AcceptsReturn="True"
Grid.Row="0" Grid.Column="1" />
```

```xml
<!-- Multiline with no Return, wrapping -->
<TextBlock Text="Multiline (ignores Return, wraps):"
Grid.Row="1" Grid.Column="0" />
<TextBox TextWrapping="Wrap"
Grid.Row="1" Grid.Column="1" />
```

```xml
<!-- Multiline with Return and wrapping -->
<TextBlock Text="Multiline (accepts Return, wraps):"
Grid.Row="2" Grid.Column="0" />
<TextBox AcceptsReturn="True"
TextWrapping="Wrap"
Grid.Row="2" Grid.Column="1" />
```

```xml
<!-- Default input scope -->
<TextBlock Text="Default input scope:"
Grid.Row="3" Grid.Column="0" />
<TextBox Grid.Row="3" Grid.Column="1">
    <TextBox.InputScope>
        <InputScope>
            <InputScopeName NameValue="Default" />
        </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
```

```xml
<!-- Email address input scope -->
<TextBlock Text="Email address input scope:"
    Grid.Row="4" Grid.Column="0" />
<TextBox Grid.Row="4" Grid.Column="1">
    <TextBox.InputScope>
        <InputScope>
            <InputScope.Names>
                <InputScopeName NameValue="EmailSmtpAddress" />
            </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
```

```xml
<!-- Number input scope -->
<TextBlock Text="Number input scope:"
    Grid.Row="5" Grid.Column="0" />
<TextBox Grid.Row="5" Grid.Column="1">
    <TextBox.InputScope>
        <InputScope>
            <InputScope.Names>
                <InputScopeName NameValue="Number" />
            </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
```

```xml
<!-- Search input scope -->
<TextBlock Text="Search input scope:"
    Grid.Row="6" Grid.Column="0" />
<TextBox Grid.Row="6" Grid.Column="1">
    <TextBox.InputScope>
        <InputScope>
            <InputScope.Names>
                <InputScopeName NameValue="Search" />
            </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
```

```xml
<!-- Telephone number input scope -->
<TextBlock Text="Telephone number input scope:"
           Grid.Row="7" Grid.Column="0" />
<TextBox Grid.Row="7" Grid.Column="1">
    <TextBox.InputScope>
        <InputScope>
            <InputScope.Names>
                <InputScopeName NameValue="TelephoneNumber" />
            </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
```

```xml
<!-- URL input scope -->
<TextBlock Text="URL input scope:"
           Grid.Row="8" Grid.Column="0" />
<TextBox Grid.Row="8" Grid.Column="1">
    <TextBox.InputScope>
        <InputScope.Names>
            <InputScopeName NameValue="Url" />
        </InputScope.Names>
    </TextBox.InputScope>
</TextBox>
```

```xml
<!-- PasswordBox -->
<TextBlock Text="PasswordBox:"
           Grid.Row="9" Grid.Column="0" />
<PasswordBox Grid.Row="9" Grid.Column="1" />
</Grid>
</Page>
```

这是一个你在选择多行模式或 InputScope 值之前会想要尝试的程序。

## 触摸和 Thumb

在后续章节中，我将讨论触摸输入以及如何使用它来操作屏幕上的对象。与此同时，一个名为 Thumb 的简易控件提供了一些基本的触摸功能。Thumb 定义在 Windows.UI.Xaml.Controls.Primitives 命名空间中，主要旨在作为 Slider 和 Scrollbar 的构建基块。在第 7 章中，我将在自定义控件中使用它。

Thumb 控件会根据相对于自身的鼠标、触控笔或触摸移动生成三个事件：DragStarted、DragDelta 和 DragCompleted。当你将手指放在 Thumb 控件上，或将鼠标移动到其表面并单击时，会发生 DragStarted 事件。此后，DragDelta 事件指示手指或鼠标的移动方式。你可以使用这些事件来移动 Thumb（以及任何其他内容），最方便的是在 Canvas 上。

在 AlphabetBlocks 程序中，一系列标有字母、数字和一些标点符号的按钮环绕在边缘。单击其中一个，会出现一个字母块，你可以用手指或鼠标拖动它。我知道你不会想用手指轻轻一拂就让这个字母块在屏幕上乱跑，但它不会以这种方式响应。Thumb 不包含触摸惯性。要实现惯性，你需要利用实际的触摸事件。

对于字母块本身，一个名为 Block 的 UserControl 派生类拥有一个 XAML 文件，该文件定义了一个带有 Thumb、一些图形和 TextBlock 的 144 像素正方形图像：

### 项目：AlphabetBlocks | 文件：Block.xaml

```xml
<UserControl
    x:Class="AlphabetBlocks.Block"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:lc="using:AlphabetBlocks"
    Width="144"
    Height="144"
    Name="root">

    <Grid>
        <Thumb DragStarted="OnThumbDragStarted"
               DragDelta="OnThumbDragDelta"
               Margin="18 0 6 6" />

        <!-- Left -->
        <Polygon Points="0 6, 12 18, 12 138, 0 126"
                 Fill="#E0C080" />

        <!-- Top -->
        <Polygon Points="6 0, 18 12, 138 12, 126 0"
                 Fill="#0D090" />

        <!-- Edge -->
        <Polygon Points="6 0, 18 12, 12 18, 18 0 6"
                 Fill="#EBC888" />

        <Border BorderBrush="{Binding ElementName=root, Path=Foreground}"
                BorderThickness="12"
                Background="#FFE0A0"
                CornerRadius="6"
                Margin="12 0 0"
                IsHitTestVisible="False" />

        <TextBlock FontFamily="Courier New"
                   FontSize="156"
                   FontWeight="Bold"
                   Text="{Binding ElementName=root, Path=Text}"
                   HorizontalAlignment="Center"
                   VerticalAlignment="Center" />
    </Grid>
</UserControl>
```

```xml
<Grid Margin="12 18 0 0"
   IsHitTestVisible="False" />
</UserControl>
```

Polygon 与 Polyline 类似，但它会自动闭合图形，然后使用 Fill 属性引用的画笔填充图形。

Thumb 已安装 DragStarted 和 DragDelta 事件处理程序。位于 Thumb 上方的两个元素——Border 和 TextBlock——会在视觉上隐藏 Thumb，但它们的 IsHitTestVisible 属性设置为 false，以便不阻止触摸输入到达 Thumb。

Border 的 BorderBrush 属性与根元素的 Foreground 属性进行绑定。你会回想，Foreground 由 Control 类定义，由 UserControl 继承并通过可视化树传播。TextBlock 的 Foreground 属性会自动获得相同的画笔。TextBlock 元素的 Text 属性绑定到控件的 Text 属性。UserControl 没有 Text 属性，这强烈暗示 Text 是由它定义的。

代码隐藏文件证实了这一推测。该类的大部分内容用于定义一个由依赖属性支持的 Text 属性：

### 项目 AlphabetBlocks | 文件：Block.xaml.cs

```csharp
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;

namespace AlphabetBlocks
{
    public sealed partial class Block : UserControl
    {
        static int zindex;

        static Block()
        {
            TextProperty = DependencyProperty.Register("Text",
                typeof(string),
                typeof(Block),
                new PropertyMetadata("?"));
        }

        public static DependencyProperty TextProperty { private set; get; }

        public static int ZIndex
        {
            get { return ++zindex; }
        }

        public Block()
        {
            this.InitializeComponent();
        }
    }
}
```





public string Text
{
    set { SetValue(TextProperty, value); }
    get { return (string)GetValue(TextProperty); }
}

void OnThumbDragStarted(object sender, DragStartedEventArgs args)
{
    Canvas.SetZIndex(this, ZIndex);
}

void OnThumbDragDelta(object sender, DragDeltaEventArgs args)
{
    Canvas.SetLeft(this, Canvas.GetLeft(this) + args.HorizontalChange);
    Canvas.SetTop(this, Canvas.GetTop(this) + args.VerticalChange);
}
}

此 Block 类还定义了一个需要解释的静态 ZIndex 属性。当你在此程序中单击按钮，Block 对象被创建并添加到 Canvas 时，每个随后的 Block 都会出现在之前的 Block 对象之上，因为它们在集合中的排列方式。然而，当你后来将手指放在一个 Block 上时，你希望该对象跳到堆叠的顶部，这意味着它应该具有比其他所有 Block 更高的 z-index。

此处定义的静态 ZIndex 属性有助于实现这一点。请注意，每次调用时该值都会递增。每当发生 DragStarted 事件（意味着用户已触摸其中一个控件）时，Canvas.SetZIndex 方法会为 Block 提供比所有其他 Block 更高的 z-index。当然，当 ZIndex 属性达到其最大值时，此过程最终会失效，但这种情况发生的可能性极低。

Thumb 的 DragDelta 事件以 HorizontalChange 和 VerticalChange 属性的形式报告触摸或鼠标相对于自身的移动情况。这些属性仅用于递增 Canvas.Left 和 Canvas.Top 附加属性。

BlankPage.xaml 文件非常简单。XAML 主要由一些文本组成，这些文本在页面中央显示程序名称：

项目：AlphabetBlocks | 文件：BlankPage.xaml（摘录）

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}" SizeChanged="OnGridSizeChanged">

<TextBlock Text="Alphabet Blocks" FontStyle="Italic" FontWeight="Bold" FontSize="96" TextWrapping="Wrap" HorizontalAlignment="Center" VerticalAlignment="Center" TextAlignment="Center" Opacity="0.1" />
<Canvas Name="buttonCanvas" />
<Canvas Name="blockcanvas" />
</Grid>
```

请注意 Grid 上的 SizeChanged 处理程序。每当页面大小更改时，该处理程序负责重新创建所有 Button 对象，并将它们均匀分布在页面边缘周围。该代码主导着该代码隐藏文件。

## 项目 AlphabetBlocks [文件：BlankPage.xaml.cs（摘录）]

```
public sealed partial class BlankPage : Page
{
    const double BUTTON_SIZE = 60;
    const double BUTTON_FONT = 18;
    string blockChars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!?-+/=%";
    Color[] colors = { Colors.Red, Colors.Magenta, Colors.Yellow, Colors.Green, Colors.Orange, Colors.Blue, Colors.Purple };
    Random rand = new Random();
}
public BlankPage()
{
    this.InitializeComponent();
}
void OnGridSizeChanged(object sender, SizeChangedEventArgs args)
{
    buttonCanvas.Children.Clear();
    double widthFraction = args.NewSize.Width /
        (args.NewSize.Width + args.NewSize.Height);
    int horzCount = (int)(widthFraction * blockChars.Length / 2);
    int vertCount = (int)(blockChars.Length / 2 - horzCount);
    int index = 0;
    double slotWidth = (args.NewSize.Width - BUTTON_SIZE) / horzCount;
    double slotHeight = (args.NewSize.Height - BUTTON_SIZE) / vertCount + 1;
    // Across top
    for (int i = 0; i < horzCount; i++)
    {
        Button button = MakeButton(index++);
        Canvas.SetLeft(button, i * slotWidth);
        Canvas.SetTop(button, 0);
        buttonCanvas.Children.Add(button);
    }
    // Down right side
    for (int i = 0; i < vertCount; i++)
    {
        Button button = MakeButton(index++);
        Canvas.SetLeft(button, this.ActualWidth - BUTTON_SIZE);
        Canvas.SetTop(button, i * slotHeight);
        buttonCanvas.Children.Add(button);
    }
    // Across bottom from right
    for (int i = 0; i < horzCount; i++)
    {
        Button button = MakeButton(i++);
        Canvas.SetLeft(button, this.ActualWidth - i * slotWidth - BUTTON_SIZE);
        Canvas.SetTop(button, this.ActualHeight - BUTTON_SIZE);
        buttonCanvas.Children.Add(button);
    }
    // Up left side
    for (int i = 0; i < vertCount; i++)
    {
        Button button = MakeButton(i++);
        Canvas.SetLeft(button, 0);
        Canvas.SetTop(button, this.ActualHeight - i * slotHeight - BUTTON_SIZE);
        buttonCanvas.Children.Add(button);
    }
}

Button MakeButton(int index)
{
    Button button = new Button
    {
        Content = blockChars[index].ToString(),
        Width = BUTTON_SIZE,
        Height = BUTTON_SIZE,
        FontSize = BUTTON_FONT,
        Tag = new SolidColorBrush(colors[index % colors.Length]),
    };
    button.Click += OnButtonClick;
    return button;
}

void OnButtonClick(object sender, RoutedEventArgs e)
{
    Button button = sender as Button;

    Block block = new Block
    {
        Text = button.Content as string,
        Foreground = button.Tag as Brush
    };

    Canvas.SetLeft(block, this.ActualWidth / 2 - 144 * rand.NextDouble());
    Canvas.SetTop(block, this.ActualHeight / 2 - 144 * rand.NextDouble());
    Canvas.SetZIndex(block, Block.ZIndex);
    blockcanvas.Children.Add(block);
}
```

在 Button 的 Click 处理程序中创建一个 Block，并将其放置在屏幕中心附近的随机位置。用户的责任是随后移动这些块，以发现向 Windows 8 说 Hello 的又一种方式。

## 你好，Windows 8！

# 第 6 章
## WinRT 和 MVVM

在构建软件时，主要的指导原则之一是关注点分离。大型应用程序最好通过分离为专门的层来进行开发、调试和维护。在高度交互的图形环境中，一种明显的分离是表现层与内容层之间的分离。表现层是程序中显示控件和其他图形并与用户交互的部分。在这一表现层之下是业务逻辑和数据提供程序。

为了帮助程序员概念化和实现关注点分离，架构模式应运而生。在基于 XAML 的编程环境中，一种变得极其流行的模式是 Model-View-ViewModel，即 MVVM。MVVM 特别适合在 XAML 中实现表现层，并通过数据绑定和命令链接到底层业务逻辑。

不幸的是，像本书这样的书籍往往包含非常小的程序来阐述特定的功能和概念。非常小的程序在被迫适应架构模式时往往会变得大得多！MVVM 对于小型应用程序来说大材小用，而且很可能会使事情变得更加晦涩而非澄清。

尽管如此，数据绑定和命令是 Windows Runtime 的重要组成部分，你应该了解它们如何帮助实现 MVVM 架构。

## MVVM（简要且简化版）

正如名称所示，使用 Model-View-ViewModel 模式的应用程序被分为三个层：

- 模型层处理数据和原始内容。它通常涉及从文件或 Web 服务获取和维护数据。
- 视图层是控件和图形的表现层，通常在 XAML 中实现。
- 视图模型位于模型和视图之间。在一般情况下，它负责使模型中的数据或内容更适合视图使用。

模型层不必要因而缺失的情况并不罕见，而本章所示的程序正是这种情况。

如果这三个层之间的所有交互都通过过程式方法调用进行，则会强加一个调用层次结构：除事件外，不允许反向调用。模型可以定义一个由视图模型处理的事件，视图模型可以定义一个由视图处理的事件。事件允许视图模型（例如）向视图发出信号，表明更新后的数据可用。然后视图可以调用视图模型以获取该更新后的数据。

大多数情况下，视图和视图模型通过数据绑定和命令进行交互。因此，许多方法调用和事件处理实际上是在幕后进行的。这些数据绑定和命令用于允许三种类型的交互：

- 视图可以将用户输入传递给视图模型。
- 当更新后的数据可用时，视图模型可以通知视图。
- 视图可以从视图模型获取并显示更新后的数据。

MVVM 固有的目标之一是尽量减少代码隐藏文件——至少在页面或窗口级别。当视图和视图模型之间的所有连接都通过 XAML 文件中的绑定完成时，MVVM 拥护者最为满意。

## 数据绑定通知

在第 5 章“控件交互”中，你看到了如下形式的数据绑定：

```
<TextBlock Text="{Binding ElementName=slider, Path=Value}" />
```

这是两个 FrameworkElement 派生类之间的绑定。此数据绑定的目标是 TextBlock 的 Text 属性。绑定源是名为 slider 的 Slider 的 Value 属性。目标和源属性都由依赖属性支持。这是绑定目标的要求，但（如你将看到的）源不需要。

每当 Slider 的 Value 属性更改时，TextBlock 显示的文本会相应更改。这是如何工作的？当绑定源是依赖属性时，实际机制是 Windows Runtime 内部的。无疑涉及一个事件。Binding 为一个事件安装处理程序，当 Slider 的 Value 属性更改时，该事件提供通知，并且 Binding 对象将更改后的值设置到 TextBlock 的 Text 属性。考虑到 Slider 有一个公共 ValueChanged 事件，当 Value 属性更改时也会触发该事件，这不应该很神秘。

在实现视图模型时，数据绑定略有不同：绑定目标仍然是 XAML 文件中的元素，但绑定源是视图模型类中的属性。这是视图模型和视图（XAML 文件）之间来回传输数据的基本方式。

绑定源不需要由依赖属性支持。但是，为了使绑定正常工作，绑定源必须实现某种其他类型的通知


用于在属性更改时向 `Binding` 对象发出信号的机制。此通知不会自动发生；必须通过事件实现。

View Model 作为绑定源的标准方式是实现 `System.ComponentModel` 命名空间中定义的 `INotifyPropertyChanged` 接口。此接口的定义异常简单：

```csharp
public interface INotifyPropertyChanged
{
    event PropertyChangedEventHandler PropertyChanged;
}
```

`PropertyChangedEventHandler` 委托与 `PropertyChangedEventArgs` 类相关联，该类定义一个属性：类型为 `string` 的 `PropertyName`。当类实现 `INotifyPropertyChanged` 时，每当其任一属性更改时，都会触发 `PropertyChanged` 事件。

下面是一个实现 `INotifyPropertyChanged` 的类的简单示例。名为 `TotalScore` 的单个属性在属性更改时触发 `PropertyChanged` 事件：

```csharp
public class SimpleViewModel : INotifyPropertyChanged
{
    double totalScore;

    public event PropertyChangedEventHandler PropertyChanged;

    public double TotalScore
    {
        set
        {
            if (totalScore != value)
            {
                totalScore = value;
                if (PropertyChanged != null)
                    PropertyChanged(this, new PropertyChangedEventArgs("TotalScore"));
            }
        }
        get
        {
            return totalScore;
        }
    }
}
```

`TotalScore` 属性由 `totalScore` 字段支持。请注意，`TotalScore` 属性会将传入 `set` 访问器的值与 `totalScore` 字段进行比较，并且仅在属性实际更改时才触发 `PropertyChanged` 事件。不要为了让这些 `set` 访问器稍微短一点而跳过此步骤！该事件名为 `PropertyChanged`，而不是 `PropertySetAndPerhapsChangedOrMaybeNot`。

还要注意，类可以合法地实现 `INotifyPropertyChanged` 但不实际触发任何 PropertyChanged 事件，但这会被视为非常不良的行为。

当类拥有多个属性时，定义一个名为 OnPropertyChanged 的受保护方法并让该方法执行实际的事件触发就开始变得有意义。你也可以自动化此类的一部分，如你不久将看到。

在设计 View 和 View Model 时，有助于开始将控件视为数据类型的可视化表现。View 中的控件绑定到 View Model 中这些类型的属性。例如，Slider 是 double，TextBox 是 string，CheckBox 或 ToggleSwitch 是 bool，一组 RadioButton 控件是枚举。

## ColorScroll 的 View Model

第 5 章中的 ColorScroll 程序展示了如何使用数据绑定从 Slider 的值属性更新 TextBlock。但是，定义基于三个 Slider 值更改颜色的数据绑定却证明要难得多。这到底可能吗？

解决方案是拥有一个专门用于从 Red、Green 和 Blue 属性的值创建 Color 对象的独立类。对这三个属性中的任何一个进行更改都会触发 Color 属性的重新计算。在 XAML 文件中，绑定将 Slider 控件与 Red、Green 和 Blue 属性相连接，并将 SolidColorBrush 与 Color 属性相连接。即使我们不将此类称为 View Model，它也是 View Model。

下面是一个 RgbViewModel 类，它实现了 INotifyPropertyChanged 接口，以便在其 Red、Green、Blue 或 Color 属性更改时触发 PropertyChanged 事件：

项目：ColorScrollWithViewModel | 文件：RgbViewModel.cs

```csharp
using System.ComponentModel; // for INotifyPropertyChanged
using Windows.UI; // for Color

namespace ColorScrollWithViewModel
{
    public class RgbViewModel : INotifyPropertyChanged
    {
        double red, green, blue;
        Color color = Color.FromArgb(255, 0, 0, 0);

        public event PropertyChangedEventHandler PropertyChanged;

        public double Red
        {
            set
            {
                if (red != value)
                {
                    red = value;
                    OnPropertyChanged("Red");
                    Calculate();
                }
            }
            get
            {
                return red;
            }
        }

        public double Green
        {
            set
            {
                if (green != value)
                {
                    green = value;
                    OnPropertyChanged("Green");
                    Calculate();
                }
            }
            get
            {
                return green;
            }
        }

        public double Blue
        {
            set
            {
                if (blue != value)
                {
                    blue = value;
                    OnPropertyChanged("Blue");
                    Calculate();
                }
            }
            get
            {
                return blue;
            }
        }

        public Color Color
        {
            protected set
            {
                if (color != value)
                {
                    color = value;
                    OnPropertyChanged("Color");
                }
            }
            get
            {
                return color;
            }
        }

        void Calculate()
        {
            this.Color = Color.FromArgb(255, (byte)this.Red, (byte)this.Green,
                            (byte)this.Blue);
        }

        protected void OnPropertyChanged(string propertyName)
        {
            if (PropertyChanged != null)
                PropertyChanged(this, new PropertyChangedEventArgs(propertyName));
        }
    }
}
```

类底部的 OnPropertyChanged 方法的工作是使用属性名称实际触发 PropertyChanged 事件。

我将 Red、Green 和 Blue 属性定义为 double 以便于数据绑定。这些属性基本上是 View Model 的输入，它们可能来自 Slider 等控件，因此 double 类型是最通用的。

Red、Green 和 Blue 属性的每个 set 访问器都会触发一个 PropertyChanged 事件，然后调用 Calculate，该方法设置一个新的 Color 值，从而为 Color 属性触发另一个 PropertyChanged 事件。Color 属性本身有一个受保护的 set 访问器，表明此类不是设计用于从新的 Color 值计算 Red、Green 和 Blue 值。（我将在稍后讨论此问题。）

RgbViewModel 类是 ColorScrollWithViewModel 项目的一部分。BlankPage.xaml 文件在其 Resources 部分中实例化 RgbViewModel。

项目：ColorScrollWithViewModel | 文件：BlankPage.xaml（摘录）

```xml
<Page.Resources>
<local:RgbViewModel x:Key="rgbViewModel" />
...
</Page.Resources>
```

请注意 local 命名空间前缀。

将 View Model 定义为资源是 XAML 文件访问对象的两种基本方式之一。如第 2 章“XAML 语法”中所示，包含在 Resources 部分中的类仅实例化一次，并由所有 StaticResource 引用共享。这种行为对于此类应用程序至关重要，其中所有绑定都需要引用同一个对象。

每个 Slider 控件都类似。这里只显示一个：

项目：ColorScrollWithViewModel | 文件：BlankPage.xaml（摘录）

```xml
<!-- Red -->
<TextBlock Text="Red"
    Grid.Column="0"
    Grid.Row="0"
    Foreground="Red" />
<Slider Grid.Column="0"
        Grid.Row="1"
        Value="{Binding Source={StaticResource rgbViewModel},
            Path=Red,
            Mode=TwoWay}"
        ThumbToolTipValueConverter="{StaticResource hexConverter}"
        Orientation="Vertical"
        Foreground="Red" />
<TextBlock Text="{Binding Source={StaticResource rgbViewModel},
        Path=Red,
        Converter={StaticResource hexConverter}}"
        Grid.Column="0"
        Grid.Row="2"
        Foreground="Red" />
```

请注意，Slider 元素不再具有 Name 属性，因为 XAML 文件中的其他元素不引用此元素，代码隐藏文件也不引用。没有 ValueChanged 事件处理程序，因为也不需要。代码隐藏文件除了调用 InitializeComponent 之外不包含任何内容。

请仔细注意 Slider 上的绑定。

```xml
<Slider
    Value="{Binding Source={StaticResource rgbViewModel},
        Path=Red,
        Mode=TwoWay}" ... />
```

此绑定稍长，因此我将其分成了三行。它不指定 ElementName，因为它不引用 XAML 文件中的另一个元素。相反，它引用的是作为 XAML 资源实例化的对象，因此必须将 Source 与 StaticResource 一起使用。此绑定的语法暗示绑定目标是 Slider 的 Value 属性，而绑定源是 RgbViewModel 实例的 Red 属性。

RgbViewModel 必须是绑定源而不是绑定目标。它不能是绑定目标，因为它没有依赖属性。尽管语法暗示 Value 是绑定目标，但实际上我们希望 Slider 向 Red 属性提供值。因此，Binding 的 Mode 属性必须设置为 TwoWay，这意味着更新的源值会导致目标属性更改（正常情况），并且更新的目标值会导致源属性更改（这实际上是这里的基本传输）。

默认 Mode 设置是 OneWay。唯一的其他选项是 OneTime，这意味着仅在建立绑定时才从源属性更新目标。使用 OneTime 时，当源属性稍后更改时不会发生更新。如果源没有通知机制，可以使用 OneTime。

还要注意，显示当前值的 TextBlock 现在有一个指向 RgbViewModel 的绑定。




object:
```
<TextBlock Text="{Binding Source={StaticResource rgbViewModel},
    Path=Red,
    Converter={StaticResource HexConverter}"> ... />
```

此绑定也可以像之前的项目中那样直接引用 Slider，但我认为最好同时引用 RgbViewModel 实例。默认的 OneWay 模式在此处完全可行，因为数据只需从源流向目标。

OneWay 模式也适用于 SolidColorBrush 的 Color 属性上的绑定：

## 项目：ColorScrollWithViewModel | 文件：BlankPage.xaml（摘录）

```
<Rectangle Grid.Column="3"
    Grid.Row="0"
    Grid.RowSpan="3">
    <Rectangle.Fill>
        <SolidColorBrush Color="{Binding Source={StaticResource rgbViewModel},
            Path=Color}" />
    </Rectangle.Fill>
</Rectangle>
```

SolidColorBrush 不再具有 x:Name 属性，因为代码隐藏文件中没有任何内容引用它。

当然，RgbViewModel 类中的代码比我们从代码隐藏文件中移除的 ValueChanged 事件处理程序要长得多。我一开始就警告过你，MVVM 对于小型程序来说大材小用。即使在较大的应用程序中，为了更清晰的架构通常也需要支付一定的初始代价，但将表现层与业务逻辑分离当然具有长期优势。

在 RgbViewModel 类中，我将 Color 的 set 访问器设为 protected，以便只能从类内部访问。这真有必要吗？也许可以定义 Color 属性，使得对属性的外部更改会导致重新计算 Red、Green 和 Blue 属性的新值：

```
public Color Color
{
    set
    {
        if (color != value)
        {
            color = value;
            OnPropertyChanged("Color");
            this.Red = color.R;
            this.Green = color.G;
            this.Blue = color.B;
        }
    }
    get
    {
        return color;
    }
}
```

乍看之下，这似乎是在自找麻烦，因为它会导致递归属性更改和递归调用 OnPropertyChanged。但情况并非如此，因为如果属性没有实际更改，set 访问器不会执行任何操作，因此这应该是安全的。

但实际上是有缺陷的。假设 Color 属性当前的 RGB 值为 (0, 0, 0)，然后将其设置为 (255, 128, 0)。当代码中将 Red 属性设置为 255 时，会触发 PropertyChanged 事件，但此时 Color（和 color）已被设置为 (255, 0, 0)，因此代码继续将 Green 和 Blue 设置为新颜色值 0。

不过，此版本可以正常工作，尽管它会引发大量 PropertyChanged 事件：

```
public Color Color
{
    set
    {
        if (color != value)
        {
            color = value;
            OnPropertyChanged("Color");
            this.Red = value.R;
            this.Green = value.G;
            this.Blue = value.B;
        }
    }
    get
    {
        return color;
    }
}
```

我将在程序的下一个版本中将 Color 属性的 set 访问器设为 public。

## 从 BindableBase 派生

你可能从 RgbViewModel 代码中得出结论，实现 INotifyPropertyChanged 有点麻烦，确实如此。为了稍微简化这一点，Visual Studio 在项目的 Common 文件夹中创建了一个 BindableBase 类。（不要将此类与 Binding 派生自的 Binding 类混淆。）

BindableBase 类定义在一个命名空间中，该命名空间由项目名称、一个句点和单词 Common 组成。去掉注释和特性后，它的样子如下：

```
public abstract class BindableBase : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;

    protected bool SetProperty<T>(ref T storage, T value,
        [CallerMemberName] String propertyName = null)
{
    if (object.Equals(storage, value)) return false;
    storage = value;
    this.OnPropertyChanged(propertyName);
    return true;
}
protected void OnPropertyChanged([CallerMemberName] string propertyName = null)
{
    var eventHandler = this.PropertyChanged;
    if (eventHandler != null)
    {
        eventHandler(this, new PropertyChangedEventArgs(propertyName));
    }
}
}
```

从 BindableBase 派生的类会在其属性定义的 set 访问器中调用 SetProperty。SetProperty 方法的签名看起来有点复杂，但使用起来非常简单。例如，对于名为 Red 且类型为 double 的属性，你会定义一个支持字段，如下所示：

```
double red;
```

你在 set 访问器中这样调用 SetProperty：

```
SetProperty<double>(ref red, value, "Red");
```

请注意 BindableBase 中 CallerMemberName 的用法。这是 .NET 4.5 中添加的一个特性，C# 5.0 可以使用它来获取调用特定属性或方法的代码信息，这意味着你可以在调用 SetProperty 时省略最后一个参数。如果你从 Red 属性的 set 访问器中调用 SetProperty，名称将自动提供：

```
SetProperty<double>(ref red, value);
```

如果属性正在更改，SetProperty 的返回值为 true。你可能希望在处理新值的逻辑中使用该返回值。对于下一个名为 ColorScrollWithDataContext 的项目，我创建了一个从 BindableBase 派生的 RgbViewModel 替代版本，并为 Color 提供了一个公共 set 访问器：

```
Project ColorScrollWithDataContext | File RgbViewModel.cs
using Windows.UI;
using ColorScrollWithDataContext.Common;
namespace ColorScrollWithDataContext
{
public class RgbViewModel : BindableBase
{
double red, green, blue;
Color color = Color.FromArgb(255, 0, 0, 0);
public double Red
{
    set
    {
        if (SetProperty<double>(ref red, value))
            Calculate();
    }
    get
    {
        return red;
    }
}
public double Green
{
    set
    {
        if (SetProperty<double>(ref green, value))
            Calculate();
    }
    get
    {
        return green;
    }
}
public double Blue
{
    set
    {
        if (SetProperty<double>(ref blue, value))
            Calculate();
    }
    get
    {
        return blue;
    }
}
public Color Color
{
    set
    {
        if (SetProperty<Color>(ref color, value))
        {
            this.Red = value.R;
            this.Green = value.G;
            this.Blue = value.B;
        }
    }
    get
    {
        return color;
    }
}
void Calculate()
{
    this.Color = Color.FromArgb(255, (byte)this.Red, (byte)this.Green, (byte)this.Blue);
}
}
```

这种 INotifyPropertyChanged 实现形式更加简洁，也更精炼。我将在下一节的 ColorScrollWithDataContext 项目中使用此版本。

## DataContext 属性

到目前为止，你已经了解了在绑定中指定源对象的三种方式。ElementName 适用于引用 XAML 中的命名元素，RelativeSource 允许绑定引用目标对象中的属性。（RelativeSource 实际上还有一个更重要但也更深奥的用途，你将在未来章节中发现。）第三个选项是 Source 属性，它通常与 StaticResource 一起用于访问 Resources 集合中的对象。

指定绑定源的第四种方式是：如果 ElementName、RelativeSource 和 Source 都是 null，则 Binding 对象会检查绑定目标的 DataContext 属性。

DataContext 属性由 FrameworkElement 定义，并具有向视觉树下方传播的奇妙（且必不可少）特性。不属性能以这种方式通过视觉树传播。Foreground 和所有与字体相关的属性可以这样做，但其他属性不多。DataContext 是这一规则的重大例外之一。

代码隐藏文件的构造函数可以实例化一个 View Model，并将该实例设置为页面的 DataContext。以下是在 ColorScrollWithDataContext 项目的 BlankPage.xaml.cs 文件中的实现方式：

```
Project: ColorScrollWithDataContext | File: BlankPage.xaml.cs
public BlankPage()
{
    this.InitializeComponent();
    this.DataContext = new RgbViewModel();
}
// Initialize to highlight color
(this.DataContext as RgbViewModel).Color =
(this.Resources["ControlHighlightBrush"] as SolidColorBrush).Color;
}
```

出于各种原因，在代码中实例化 View Model 可能是必要的或可取的。也许 View Model 的构造函数需要一个参数，这是 XAML 无法做到的。

请注意，我还趁机通过将 Color 属性初始化为系统高亮颜色来测试其可设置性。





采用 DataContext 方法的一大优势是简化了数据绑定。由于不再需要 Source 设置，它们可以如下所示：

```
<Slider Value="{Binding Path=Red, Mode=TwoWay}" />
```

此外，如果 Path 项是绑定标记中的第一个项目，则可以删除 Path= 部分：

```
<Slider Value="{Binding Red, Mode=TwoWay}" />
```

这才是简单的 Binding 语法！

无论数据源如何，你都可以删除任何绑定规范中的 Path= 部分，但前提是 Path 是第一个项目。每当我使用 Source 或 ElementName 时，我都希望绑定规范的那部分出现在第一位，因此只有在使用 DataContext 时才会删除 Path=。

下面是 XAML 文件中显示新绑定的摘录。它们变得如此简短，以至于我已不再将它们拆分为多行：

```
Project: ColorScrollWithDataContext | File: BlankPage.xaml (excerpt)
<!-- Red -->
<TextBlock Text="{Binding Red}"
    Grid.Column="0"
    Grid.Row="0"
    Foreground="Red" />
<Slider Grid.Column="0"
    Grid.Row="1"
    Value="{Binding Red, Mode=TwoWay}"
    ThumbToolTipValueConverter="{StaticResource hexConverter}"
    Orientation="Vertical"
    Foreground="Red" />
<TextBlock Text="{Binding Red, Converter={StaticResource hexConverter}}"
    Grid.Column="0"
    Grid.Row="2"
    Foreground="Red" />
...
<!-- Result -->
<Rectangle Grid.Column="3"
    Grid.Row="0"
    Grid.RowSpan="3">
    <Rectangle.Fill>
    <SolidColorBrush Color="{Binding Color}" />
    </Rectangle.Fill>
</Rectangle>
```

可以混合使用这两种方法。例如，你可以在 XAML 文件的资源集合中实例化 View Model：

```
<Page.Resources>
...
<local:RgbViewModel x:Key="rgbViewModel" />
...
</Page.Resources>
```

然后在可视化树中最早方便的位置，你可以设置 `DataContext` 属性：

```
<Grid ... DataContext="{StaticResource rgbViewModel}" ... >
```

或者：

```
<Grid ... DataContext="{Binding Source={StaticResource rgbViewModel}}" ... >
```

如果你想将 `DataContext` 设置为 View Model 的某个属性，第二种形式特别有用。当我开始讨论集合时，你会看到示例。

## 绑定和 TextBox

隔离底层业务逻辑的一大优势是，可以在不触及 View Model 的情况下彻底改造用户界面。例如，假设你想要一个类似于 ColorScroll 的颜色选择程序，但每个颜色分量都在 `TextBox` 中输入。这样的程序使用起来可能有点笨拙，但应该是可行的。

`ColorTextBoxes` 项目与 `ColorScrollWithDataContext` 程序具有相同的 `RgbViewModel` 类。代码隐藏文件也具有与该项目相同的构造函数：

项目：ColorTextBoxes | 文件：BlankPage.xaml.cs（摘录）

```
public BlankPage()
{
    this.InitializeComponent();
    this.DataContext = new RgbViewModel();

    // Initialize to highlight color
    (this.DataContext as RgbViewModel).Color =
        (this.Resources["ControlHighlightBrush"] as SolidColorBrush).Color;
}
```

XAML 文件实例化三个 `TextBox` 控件，并定义 `RgbViewModel` 的 `Red`、`Green` 和 `Blue` 属性之间的数据绑定：

项目：ColorTextBoxes | 文件：BlankPage.xaml（摘录）

```
<Page ... >
    <Style TargetType="TextBlock">
        <Setter Property="FontSize" Value="24" />
        <Setter Property="Margin" Value="24 0 0 0" />
        <Setter Property="VerticalAlignment" Value="Center" />
    </Style>

    <Style TargetType="TextBox">
        <Setter Property="Margin" Value="24 48 96 48" />
        <Setter Property="VerticalAlignment" Value="Center" />
    </Style>
</Page.Resources>
<Page Background="{StaticResource ApplicationPageBackgroundBrush}">
<Grid.ColumnDefinitions>
<ColumnDefinition Width="*" />
<ColumnDefinition Width="*" />
</Grid.ColumnDefinitions>
<Grid Grid.Column="0">
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="Auto" />
<ColumnDefinition Width="*" />
</Grid.ColumnDefinitions>
<TextBlock Text="Red: "
Grid.Row="0"
Grid.Column="0" />
<TextBox Text="{Binding Red, Mode=TwoWay}"
Grid.Row="0"
Grid.Column="1" />
<TextBlock Text="Green: "
Grid.Row="1"
Grid.Column="0" />
<TextBox Text="{Binding Green, Mode=TwoWay}"
Grid.Row="1"
Grid.Column="1" />
<TextBlock Text="Blue: "
Grid.Row="2"
Grid.Column="0" />
<TextBox Text="{Binding Blue, Mode=TwoWay}"
Grid.Row="2"
Grid.Column="1" />
</Grid>
<!--- Result --->
<Rectangle Grid.Column="1">
<Rectangle.Fill>
<SolidColorBrush Color="{Binding Color}" />
</Rectangle.Fill>
</Rectangle>
</Grid>
</Page>
```

程序运行时，各个 TextBox 控件将用带有过多小数位数的颜色值进行初始化（这我们现在可能已经预料到了），但这些值是正确的：

![](img/9d61d99743d35bdf4f16b955a5508be2_219_0.png)

现在点击其中一个 TextBox 控件，尝试输入另一个数字。没有任何反应。现在点击另一个 TextBox，或按 Tab 键将输入焦点移至下一个 TextBox。啊哈！你在第一个 TextBox 中输入的数字终于被确认，并用于更新颜色。

在尝试使用此程序时，你会发现 Windows Runtime 对在这些文本字符串中接受字母和符号非常宽松，而不会引发异常，但你输入的任何新值只有在 TextBox 失去输入焦点时才会生效。

这种行为是出于设计考虑。假设绑定到 TextBox 的 View Model 正在使用 Model 通过网络连接更新数据库。当用户在 TextBox 中输入文本时——也许会出错并退格删除——你真的希望每一次更改都通过网络传输吗？出于这个原因，只有在 TextBox 失去输入焦点时，其中的用户输入才被视为已完成并准备好进行处理。

不幸的是，目前没有选项可以更改此行为。此外，无法在这些数据绑定中包含验证。如果 TextBox 的绑定行为无法接受，你唯一的真正选择是放弃此情况的绑定，改用 TextChanged 事件处理程序。

ColorTextBoxesWithEvents 项目展示了一种可能的方法。该项目仍然使用相同的 RgbViewModel 类。XAML 文件与之前的项目类似，只是 TextBox 控件现在有名称并分配了 TextChanged 处理程序：

项目：ColorTextBoxesWithEvents | 文件：BlankPage.xaml（摘录）

```
<TextBlock Text="Red: "
 Grid.Row="0"
 Grid.Column="0" />

<TextBox Name="redTextBox"
 Grid.Row="0"
 Grid.Column="1"
 Text="0"
 TextChanged="OnTextBoxTextChanged" />

<TextBlock Text="Green "
 Grid.Row="1"
 Grid.Column="0" />

<TextBox Name="greenTextBox"
 Grid.Row="1"
 Grid.Column="1"
 Text="0"
 TextChanged="OnTextBoxTextChanged" />

<TextBlock Text="Blue "
 Grid.Row="2"
 Grid.Column="0" />

<TextBox Name="blueTextBox"
 Grid.Row="2"
 Grid.Column="1"
 Text="0"
 TextChanged="OnTextBoxTextChanged" />
```

不过，Rectangle 仍然与早期程序中具有相同的数据绑定。

由于我们正在替换双向绑定，不仅需要在 TextBox 控件上添加事件处理程序，还需要为 RgbViewModel 的 PropertyChanged 事件安装处理程序。当 View Model 属性更改时更新 TextBox 相当容易——这可以防止出现小数点和一串零——但我还决定要实际验证用户输入的文本：

项目：ColorTextBoxesWithEvents | 文件：BlankPage.xaml.cs（摘录）

```
public sealed partial class BlankPage : Page
{
    RgbViewModel rgbViewModel;
    Brush textBoxTextBrush;
    Brush textBoxErrorBrush = new SolidColorBrush(Colors.Red);

    public BlankPage()
    {
        this.InitializeComponent();

        // Get TextBox brush
        textBoxTextBrush = this.Resources["TextBoxTextBrush"] as SolidColorBrush;

        // Create RgbViewModel and save as field
        rgbViewModel = new RgbViewModel();
        rgbViewModel.PropertyChanged += OnRgbViewModelPropertyChanged;
        this.DataContext = rgbViewModel;
    }
```




```
// Initialize to highlight color
grbViewModel.Color = (this.Resources["ControlHighlightBrush"] as SolidColorBrush).Color;
}
```

```
void OnRgbViewModelPropertyChanged(object sender, PropertyChangedEventArgs args)
{
    switch (args.PropertyName)
    {
        case "Red":
            redTextBox.Text = rgbViewModel.Red.ToString("F0");
            break;
        case "Green":
            greenTextBox.Text = rgbViewModel.Green.ToString("F0");
            break;
        case "Blue":
            blueTextBox.Text = rgbViewModel.Blue.ToString("F0");
            break;
    }
}
```

```
void OnTextBoxTextChanged(object sender, TextChangedEventArgs args)
{
    byte value;
    if (sender == redTextBox && Validate(redTextBox, out value))
        rgbViewModel.Red = value;
    if (sender == greenTextBox && Validate(greenTextBox, out value))
        rgbViewModel.Green = value;
    if (sender == blueTextBox && Validate(blueTextBox, out value))
        rgbViewModel.Blue = value;
}
```

```
bool Validate(TextBox textbox, out byte value)
{
    bool valid = byte.TryParse(textbox.Text, out value);
    textbox.Foreground = valid ? textBoxTextBrush : textBoxErrorBrush;
    return valid;
}
```

Validate 方法使用标准的 TryParse 方法将文本转换为字节值。如果成功，则使用该值更新视图模型。如果不成功，则以红色显示文本，指示存在问题。

这在大多数情况下都能正常工作，但当输入的数字前面带有前导空格或零时除外。例如，假设你在第一个 TextBox 中输入 0。这是一个有效的字节，因此 RgbViewModel 中的 Red 属性会使用此值进行更新，这会触发 PropertyChanged 方法，并将 TextBox 的 Text 值设置为 "0"。没有问题。现在输入 5。TextBox 包含 "05"。TryParse 方法认为这是一个有效的字节字符串，并将 Red 属性更新为值 5。现在 PropertyChanged 处理程序将 TextBox 的 Text 属性设置为字符串 "5"，替换 "05"。但光标位置未更改，因此它位于 0 和 5 之间，而不是位于 5 之后。

也许防止此问题的最佳方法是在从 TextChanged 处理程序为视图模型设置属性时，忽略来自视图模型的 PropertyChanged 事件。你可以使用一个简单的标志来实现这一点：

```
bool bLockViewModelUpdates;

...

void OnRgbViewModelPropertyChanged(object sender, PropertyChangedEventArgs args)
{
    if (bLockViewModelUpdates)
        return;
    ...
}

...

void OnTextBoxTextChanged(object sender, TextChangedEventArgs args)
{
    bLockViewModelUpdates = true;
    ...
    bLockViewModelUpdates = false;
}
```

你可能还希望在每个 TextBox 失去输入焦点时清理显示的值。

## 按钮与 MVVM

起初，使用 MVVM 消除大部分代码隐藏文件的想法似乎仅适用于生成值的控件。当你考虑按钮时，这一概念就开始动摇了。Button 会触发 Click 事件。该 Click 事件必须在代码隐藏文件中处理。如果视图模型实际上正在实现该按钮的逻辑（这很可能），则 Click 处理程序必须调用视图模型中的方法。这在架构上可能是合法的，但仍然相当麻烦。

幸运的是，有一种 Click 事件的替代方案非常适合 MVVM。这有时非正式地被称为“命令接口”。ButtonBase 定义了名为 Command（类型为 ICommand）和 CommandParameter（类型为 object）的属性，这些属性允许 Button 有效地调用视图模型。Command 和 CommandParameter 都由依赖属性支持，这意味着它们可以是绑定目标。Command 几乎始终是数据绑定的目标。CommandParameter 是可选的。它用于区分绑定到同一 Command 对象的按钮，并且通常被视为 Tag 属性。

也许你编写过一个计算器应用程序，其中将引擎实现为设置为 DataContext 的视图模型。计算器中用于 +（加号）命令的按钮可能在 XAML 中这样实例化：

```
<Button Content="+"
        Command="{Binding CalculateCommand}"
        CommandParameter="add" />
```

这意味着视图模型具有一个名为 CalculateCommand、类型为 ICommand 的属性，可能定义如下：

```
public ICommand CalculateCommand { protected set; get; }
```

视图模型必须通过将 CalculateCommand 属性设置为实现 ICommand 接口的类的实例来初始化该属性，该接口定义如下：

```
public interface ICommand
{
    void Execute(object param);
    bool CanExecute(object param);
    event EventHandler<object> CanExecuteChanged;
}
```

当单击此特定 Button 时，会在 CalculateCommand 引用的类中调用 Execute 方法，参数为 "add"。这就是 Button 基本上直接调用视图模型（或者更准确地说，是包含该 Execute 方法的类）的方式。

ICommand 接口的其余三分之二包含“can execute”短语，并涉及特定命令在特定时间的有效性。如果该命令当前无效——例如，计算器现在无法执行加法，因为尚未输入任何数字——则应禁用该 Button。

其工作原理如下：在运行时解析和加载 XAML 时，Button 的 Command 属性会被分配一个绑定到（在此示例中）CalculateCommand 对象的绑定。Button 会为 CanExecuteChanged 事件安装一个处理程序，并使用参数（在此示例中）为 "add" 调用此对象中的 CanExecute 方法。如果 CanExecute 返回 false，则 Button 会禁用自身。此后，每当触发 CanExecuteChanged 事件时，Button 都会再次调用 CanExecute。

要在视图模型中包含命令，必须提供一个实现 ICommand 接口的类。但是，这个类很可能需要访问视图模型类中的属性，反之亦然。

因此你可能会想：这两个类可以是同一个类吗？

理论上，是的，它们可以，但前提是页面上所有按钮都使用相同的 Execute 和 CanExecute 方法，这意味着每个按钮都必须有一个唯一的 CommandParameter，以便方法可以区分它们。

然而，我未能使其正常工作，因此让我向你展示在视图模型中实现命令的标准方法。

## DelegateCommand 类

让我们重写第 5 章中的 SimpleKeypad 应用程序，使其使用视图模型来累积按键并生成格式化的文本字符串。除了通过 BindableBase 类实现 INotifyPropertyChanged 接口外，视图模型还将处理键盘中所有按钮的命令。将不再有 Click 处理程序。

问题在于：为了让视图模型处理按钮命令，它必须具有一个或多个 ICommand 类型的属性，这意味着我们需要一个或多个实现 ICommand 接口的类。要实现 ICommand，这些类必须包含 Execute 和 CanExecute 方法以及 CanExecuteChanged 事件。然而，这些方法的主体无疑需要与视图模型的其他部分进行交互。

解决方案是在视图模型类中定义所有 Execute 和 CanExecute 方法，但使用不同且唯一的名称。然后，可以定义一个特殊类，该类实现 ICommand 但实际上会调用视图模型中的方法。

这个特殊类通常命名为 DelegateCommand，如果你搜索一下，会发现这个类有几种略有不同的实现，包括 Microsoft Prism 框架中的一个实现，该框架帮助开发人员在 Windows Presentation Foundation (WPF) 和 Silverlight 中实现 MVVM。这里的版本是我的变体。

DelegateCommand 实现 ICommand 接口，这意味着它具有 Execute 和 CanExecute 方法以及 CanExecuteChanged 事件，但事实证明 DelegateCommand 还需要另一个方法来触发 CanExecuteChanged 事件。让我们将这个额外的方法命名为 RaiseCanExecuteChanged。第一项工作是定义一个实现 ICommand 但包含此额外方法的接口：

```
Project: KeypadWithViewModel | File: IDelegateCommand.cs
using System.Windows.Input;

namespace KeypadWithViewModel
{
    public interface IDelegateCommand : ICommand
    {
        void RaiseCanExecuteChanged();
    }
}
```

这就足够了。DelegateCommand 类实现 IDelegateCommand 接口，并使用 System 命名空间中定义的几个简单（但有用）的委托。Action<object> 委托表示具有一个 object 参数和 void 返回值的方法；这并非巧合，这是 Execute 方法的签名。Func<object, bool> 委托表示带有 object 参数并返回 bool 的方法；这是 CanExecute 方法的签名。DelegateCommand 定义了这两种类型的两个字段，用于存储具有这些签名的方法：



此类实现了 Execute 和 CanExecute 方法，但这些方法仅调用保存为字段的方法。这些字段由类的构造函数从构造函数参数中设置。

例如，如果计算器视图模型有一个计算命令，它可以像这样定义 CalculateCommand 属性：

```csharp
public IDelegateCommand CalculateCommand { protected set; get; }
```

视图模型还定义了两个名为 ExecuteCalculate 和 CanExecuteCalculate 的方法：

```csharp
void ExecuteCalculate(object param)
{
    ...
}
bool CanExecuteCalculate(object param)
{
    ...
}
```

视图模型类的构造函数通过使用这两个方法实例化 DelegateCommand 来创建 CalculateCommand 属性：

```csharp
this.CalculateCommand = new DelegateCommand(ExecuteCalculate, CanExecuteCalculate);
```

现在你已经了解了大致思路，让我们来看看键盘的视图模型。该类派生自 BindableBase 以实现 INotifyPropertyChanged。对于键盘输入和显示的文本，此视图模型定义了两个名为 InputString 和 DisplayText 的属性，后者是格式化后的版本。

视图模型还定义了两个 IDelegateCommand 类型的属性，分别名为 AddCharacterCommand（用于所有数字和符号键）和 DeleteCharacterCommand。这些属性通过使用 ExecuteAddCharacter、ExecuteDeleteCharacter 和 CanExecuteDeleteCharacter 方法实例化 DelegateCommand 来创建。没有 CanExecuteAddCharacter，因为按键始终有效。

项目：KeypadWithViewModel | 文件：KeypadViewModel.cs

```csharp
using System;
using KeypadWithViewModel.Common;

namespace KeypadWithViewModel
{
    public class KeypadViewModel : BindableBase
    {
        string inputString = "";
        string displayText = "";
        char[] specialChars = { '*', '#' };

        // Constructor
        public KeypadViewModel()
        {
            this.AddCharacterCommand = new DelegateCommand(ExecuteAddCharacter);
            this.DeleteCharacterCommand =
                new DelegateCommand(ExecuteDeleteCharacter, CanExecuteDeleteCharacter);
        }

        // Public properties
        public string InputString
        {
            protected set
            {
                bool previousCanExecuteDeleteChar = this.CanExecuteDeleteCharacter(null);
                if (this.SetProperty<string>(ref inputString, value))
                {
                    this.DisplayText = FormatText(inputString);
                    if (previousCanExecuteDeleteChar != this.CanExecuteDeleteCharacter(null))
                        this.DeleteCharacterCommand.RaiseCanExecuteChanged();
                }
            }
            get { return inputString; }
        }

        public string DisplayText
        {
            protected set { this.SetProperty<string>(ref displayText, value); }
            get { return displayText; }
        }

        // ICommand implementations
        public IDelegateCommand AddCharacterCommand { protected set; get; }
        public IDelegateCommand DeleteCharacterCommand { protected set; get; }

        // Execute and CanExecute methods
        void ExecuteAddCharacter(object param)
        {
            this.InputString += param as string;
        }
        void ExecuteDeleteCharacter(object param)
        {
            this.InputString = this.InputString.Substring(0, this.InputString.Length - 1);
        }
        bool CanExecuteDeleteCharacter(object param)
        {
            return this.InputString.Length > 0;
        }

        // Private method called from InputString
        string FormatText(string str)
        {
            bool hasNonNumbers = str.IndexOfAny(specialChars) != -1;
            string formatted = str;
            if (hasNonNumbers || str.Length < 4 || str.Length > 10)
            {
            }
            else if (str.Length < 8)
            {
                formatted = String.Format("{0}-{1}", str.Substring(0, 3),
                    str.Substring(3));
            }
            else
            {
                formatted = String.Format("{0} ({1}-{2}", str.Substring(0, 3),
                    str.Substring(3, 3),
                    str.Substring(6));
            }
            return formatted;
        }
    }
}
```

ExecuteAddCharacter 方法期望参数是用户输入的字符。这就是单个命令在多个按钮之间共享的方式。

CanExecuteDeleteCharacter 仅在有可删除字符时才返回 true。否则，删除按钮应被禁用。但此方法仅在首次建立绑定时初始调用，之后仅在触发 CanExecuteChanged 事件时调用。触发此事件的逻辑位于 InputString 的 set 访问器中，它会比较输入字符串修改前后的 CanExecuteDeleteCharacter 返回值。

XAML 文件将视图模型实例化为资源，然后在网格中定义 DataContext。请注意 thirteen 个 Button 控件上的 Command 绑定多么简单，以及数字和符号键上 CommandParameter 的使用：

项目：KeypadWithViewModel | 文件：BlankPage.xaml（摘录）

```xml
<Page ... >
    <Page.Resources>
        <local:KeypadViewModel x:Key="viewModel" />
    </Page.Resources>
    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}"
        DataContext="{StaticResource viewModel}">
        <Grid HorizontalAlignment="Center"
            VerticalAlignment="Center"
            Width="288">
            <Grid.Resources>
                <Style TargetType="Button">
                    <Setter Property="ClickMode" Value="Press" />
                    <Setter Property="HorizontalAlignment" Value="Stretch" />
                    <Setter Property="Height" Value="72" />
                    <Setter Property="FontSize" Value="36" />
                </Style>
            </Grid.Resources>
            <Grid.RowDefinitions>
                <RowDefinition Height="Auto" />
                <RowDefinition Height="Auto" />
                <RowDefinition Height="Auto" />
                <RowDefinition Height="Auto" />
            </Grid.RowDefinitions>

            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="*" />
                <ColumnDefinition Width="*" />
                <ColumnDefinition Width="*" />
            </Grid.ColumnDefinitions>

            <Grid Grid.Row="0" Grid.Column="0" Grid.ColumnSpan="3">
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="*" />
                    <ColumnDefinition Width="Auto" />
                </Grid.ColumnDefinitions>

                <Border Grid.Column="0"
                    HorizontalAlignment="Left">

                    <TextBlock Text="{Binding DisplayText}"
                        HorizontalAlignment="Right"
                        VerticalAlignment="Center"
                        FontSize="24" />
                </Border>

                <Button Content="&#x21E6;"
                    Command="{Binding DeleteCharacterCommand}"
                    Grid.Column="1"
                    FontFamily="Segoe Symbol"
                    HorizontalAlignment="Left"
                    Padding="0"
                    BorderThickness="0" />
            </Grid>

            <Button Content="1"
                Command="{Binding AddCharacterCommand}"
                CommandParameter="1"
                Grid.Row="1" Grid.Column="0" />

            ...

            <Button Content="#"
                Command="{Binding AddCharacterCommand}"
                CommandParameter="#"
                Grid.Row="4" Grid.Column="2" />
        </Grid>
    </Grid>
</Page>
```

这个项目中真正无聊的部分是代码隐藏文件，现在它只包含对 InitializeComponent 的调用。

任务完成。





# 第 7 章

# 构建应用程序

即使熟悉了 Windows 运行时的各种功能，将所有功能整合起来创建应用程序仍然可能是一项挑战。因此，本章主要致力于构建一个比本书中其他任何内容都更大的应用程序。

XamlCruncher 包含一个多行 TextBox，用于编辑 XAML 文件，以及一个显示区域，用于显示通过 XamlReader.Load 方法运行该 XAML 后创建的可视化树。我在第 2 章“XAML 语法”中简要演示了 XamlReader.Load，当时我使用它将一些 XAML 路径标记语法转换为 PathGeometry 对象。该方法可以处理更复杂的可视化树，而 XamlCruncher 之类的工具对于交互式尝试 XAML 并了解它非常有用。

XamlCruncher 还包含一些自定义控件，并演示了常见的应用程序需求：

- 应用程序栏
- 弹出式对话框（或“弹出窗口”），用于自定义程序设置
- 在隔离的应用程序存储中保存和检索用户设置
- 在“文档”区域中保存和检索文件

我将在后续章节为 XamlCruncher 添加更多功能。

这项工作的两个方面——文件输入/输出和异步操作——也是后续章节的主题，但本章至少需要了解这些主题。为了让我能更专注于这两个主题，我将讨论一个名为 MetroPad 的更简单程序，该程序功能较少，类似于传统的 Windows 记事本程序。

## 命令、选项和设置

Windows 运行时支持多种方法供应用程序实现命令和程序选项。最重要的是应用程序栏，它旨在以类似于传统菜单或工具栏的方式实现基本程序命令。应用程序栏是一个名为 AppBar 的类，当用户在屏幕顶部或底部滑动手指时会调用它。选择命令后，应用程序栏通常会消失。

应用程序栏可以出现在页面顶部、底部或两者同时出现。Page 类定义了两个名为 TopAppBar 和 BottomAppBar 的属性，通常在 XAML 中将其设置为 AppBar 标记。

AppBar 派生自 ContentControl，通常将 Content 属性设置为包含应用程序栏上出现的控件的面板。

也许熟悉实际程序中应用程序栏用法的最佳方法是探索 Windows 8 中包含的一些标准 Metro 风格应用程序。

Internet Explorer Metro 风格版本中的应用程序栏演示了应用程序栏可以包含各种控件。但是，BottomAppBar 通常只包含一排圆形 Button 控件。在 Visual Studio 在标准应用程序的 Common 文件夹中创建的 StandardStyles.xaml 文件中，你会找到名为 AppBarButtonStyle 的 Style 定义，它定义了这个圆形按钮。此外，StandardStyles.xaml 还定义了基于 AppBarButtonStyle 的另外 29 种样式，用于 Play、Edit、Save 和 Delete 等常见命令。这些样式包含一个模板，引用了 AutomationProperties.Name 附加属性，用于按钮下方显示的文本。这 29 种样式中的按钮内容设置为 0xE100 到 0xE11C 范围的字符代码。这是 Unicode 标准中的专用区域，仅对 Segoe UI Symbol 字体有意义。该字体在 0xE11C 之外还有其他符号字符，你也可以将其用于应用程序栏按钮。

此外，Segoe UI Symbol 字体支持从 0xF1300 到 0xF15FF 的字符代码，这些代码映射到 emoji 字符。这些图标字符起源于日本，但也已进入 Microsoft Windows Phone 和 Apple iPhone。其中一些字符也可能适合用于应用程序栏按钮。（即将推出一个显示这些符号的应用程序。）

不幸的是，AppBarButtonStyle 的 TargetType 为 Button，即使将其更改为 ButtonBase，也无法将该样式用于 ToggleButton 或 RadioButton。这很遗憾，因为一些标准 Metro 风格应用程序以这种方式使用应用程序栏按钮。例如，在日历应用程序中，Day、Week 和 Month 按钮的工作方式类似于一组 RadioButton 控件，而地图应用程序中的 Show Traffic 按钮的工作方式类似于 ToggleButton。我怀疑在 StandardStyles.xaml 的未来版本中，我们会看到 AppBarToggleButtonStyle 和 AppBarRadioButtonStyle，或者也许会出现专门为应用程序栏设计的控件。

天气应用程序中展示了在应用程序栏中实现类似 ToggleButton 功能的另一种方法。轻触时，标记为“更改为摄氏度”的按钮会变为“更改为华氏度”。

应用程序栏上的按钮也可以调用弹出式对话框。例如，按下 Metro 风格 Internet Explorer 中带扳手图标且鼠标悬停提示为“页面工具”的按钮。会出现一个带有两个附加命令的小弹出窗口：“查找页面内容”和“在桌面上查看”。或者尝试地图中的“地图样式”按钮，查看两个互斥选项“道路视图”和“航拍视图”，并带有勾选标记指示当前选择。或者按下相机应用程序中的“相机选项”命令。你会得到一个带有组合框、切换开关和“更多”链接的弹出窗口，该链接会显示一个更大的弹出式对话框。

所有这些对话框很可能都是 Popup 的实例，定义在 Windows.UI.Xaml.Controls.Primitives 命名空间中。Popup 有一个名为 Child 的属性，通常将其设置为 Panel 的派生类以显示一组控件。我将很快向你展示如何使用 Popup。

Windows.UI.Popups 命名空间中还有一个名为 PopupMenu 的类。顾名思义，PopupMenu 主要用于上下文菜单，例如在 TextBox 控件中按住所选文本时出现的“剪切/复制/粘贴”菜单。你可以自己创建 PopupMenu，但它仅限于文本命令，并且你无法控制格式。

Windows.UI.Popups 命名空间中还有 MessageDialog，它是消息框的 Metro 风格版本。本章后面我会提供一些 MessageDialog 的示例。

在应用程序运行时，如果在屏幕右侧滑动手指，你会调出标准的常用操作列表：搜索、共享、设备和设置。我将在后续章节演示如何让你的应用程序挂钩这些常用操作。特别是，设置按钮通常会调出一个选项列表，其中可以包含“关于”、“帮助”以及“设置”。但是，一些应用程序在应用程序栏上包含一个“选项”项，应用程序栏也可以包含一个“设置”项。确实，StandardStyles.xaml 包含一个 SettingsAppBarButtonStyle，它显示一个齿轮图标和单词“设置”。你如何在这些项目之间分配程序功能由你决定，但通常你会使用应用程序栏上的“选项”按钮来访问比“设置”更频繁的项目，并使用应用程序栏上的“设置”按钮来访问比常用操作上的“设置”更频繁的项目。

## Segoe UI Symbol 字体

为了帮助你（和我）为应用程序栏选择符号，我编写了一个名为 SegoeSymbols 的程序，它显示 Segoe UI Symbol 字体中从 0x0000 到 0x1FFFF 的所有字符，这是 AppBarButtonStyle 指定的字体。

如你所知，Unicode 最初是一种 16 位字符编码，代码范围从 0x0000 到 0xFFFF。当显然 65,536 个代码点不够用时，Unicode 开始纳入 0x10000 到 0x10FFFF 范围的字符代码，将字符数量增加到超过 110 万个。Unicode 的这一扩展还包括一种使用一对 16 位值来表示这些附加字符的系统。

使用 32 位值来表示字符代码称为 UTF-32，即 32 位 Unicode 转换格式。但这有点名不副实，因为使用 UTF-32 时没有转换：32 位数值代码与 Unicode 字符之间存在一对一映射。

大多数现代编程语言和操作系统改为支持 UTF-16。例如，Windows 运行时编程的 Char 结构基本上是一个 16 位整数，这是 C# 中 char 数据类型的基础。为了表示 0x10000 到 0x10FFFF 范围内的附加字符，UTF-16 依次使用两个 16 位字符。这些被称为代理项，Unicode 中保留了一个特殊的 16 位代码范围供其使用。前导代理项在 0xD800 到 0xDBFF 范围内，后继代理项在 0xDC00 到 0xDFFF 范围内。那是



1,024 个可能的前导代用项和 1,024 个可能的后继代用项，足以表示 0x10000 到 0x10FFFF 范围内的 1,048,576 个代码。（你很快就会看到实际算法。）

使用拉丁字母的语言中的文本大多限制在 0x0020 到 0x007E 范围内的 ASCII 字符代码，因此大多数网页和其他文件使用一种称为 UTF-8 的系统来存储文本，从而节省大量空间。UTF-8 直接对这些 7 位字符进行编码，但对其他 Unicode 字符使用一到三个额外字节。

由于我编写 SegoeSymbols 主要是为了让我检查可能在应用栏中有用的符号，因此该程序只支持最高 0x1FFFF 的字符代码。XAML 文件包含一个简单的标题、一个等待行和列以显示 256 个字符块的 Grid，以及一个 Slider。

项目：SegoeSymbols | 文件：BlankPage.xaml（摘录）

```
<Page ... >
  <Page.Resources>
    <local:DoubleToStringHexByteConverter x:Key="hexByteConverter" />
  </Page.Resources>

  <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Grid.RowDefinitions>
      <RowDefinition Height="Auto" />
      <RowDefinition Height="*" />
      <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>

    <TextBlock Name="titleText"
               Grid.Row="0"
               Text="Segoe UI Symbol"
               HorizontalAlignment="Center"
               Style="{StaticResource HeaderTextStyle}" />

    <Grid Name="characterGrid"
          Grid.Row="1"
          HorizontalAlignment="Center"
          VerticalAlignment="Center" />

    <Slider Grid.Row="2"
            Orientation="Horizontal"
            Margin="24 0"
            Minimum="0"
            Maximum="511"
            SmallChange="1"
            LargeChange="16"
            ThumbToolTipValueConverter="{StaticResource hexByteConverter}"
            ValueChanged="OnSliderValueChanged" />
  </Grid>
</Page>
```

请注意，Slider 的 Maximum 值为 511，这是我想要显示的最大字符代码（0x1FFFF 除以 256）。Resources 部分引用的 DoubleToStringHexByteConverter 类与你之前见过的类似，但它还显示了一对下划线，以与屏幕视觉效果保持一致：

```
public class DoubleToStringHexByteConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, string language)
    {
        return (int)(double)value.ToString("X2") + "__";
    }

    public object ConvertBack(object value, Type targetType, object parameter, string language)
    {
        return value;
    }
}
```

每个 Slider 值对应显示 16 × 16 数组中的 256 个字符。构建显示这 256 个字符的 Grid 的代码相当混乱，因为我决定字符的所有行和列之间都应该有线条，并且这些线条在 Grid 中应该有自己的行和列。

项目：SegoeSymbols | 文件：BlankPage.xaml.cs（摘录）

```
public sealed partial class BlankPage : Page
{
    const int CellSize = 36;
    const int LineLength = (CellSize + 1) * 16 + 18;
    FontFamily SymbolFont = new FontFamily("Segoe UI Symbol");

    TextBlock[] txtblkColumnHeads = new TextBlock[16];
    TextBlock[,] txtblkCharacters = new TextBlock[16, 16];

    public BlankPage()
    {
        this.InitializeComponent();

        for (int row = 0; row < 34; row++)
        {
            RowDefinition rowdef = new RowDefinition();

            if (row == 0 || row % 2 == 1)
            rowdef.Height = GridLength.Auto;
            else
            rowdef.Height = new GridLength(CellSize, GridUnitType.Pixel);

            characterGrid.RowDefinitions.Add(rowdef);

            if (row == 0 & row % 2 == 0)
            {
                TextBlock txtblk = new TextBlock
                {
                    Text = (row / 2 - 1).ToString("X1"),
                    VerticalAlignment = VerticalAlignment.Center
                };
                Grid.SetRow(txtblk, row);
                Grid.SetColumn(txtblk, 0);
                characterGrid.Children.Add(txtblk);
            }
        }

        if (row % 2 == 1)
        {
            Rectangle rectangle = new Rectangle
            {
                Stroke = this.Foreground,
                StrokeThickness = row == 1 || row == 33 ? 1.5 : 0.5,
                Height = 1
            };
            Grid.SetRow(rectangle, row);
            Grid.SetColumn(rectangle, 0);
            Grid.SetColumnSpan(rectangle, 34);
            characterGrid.Children.Add(rectangle);
        }

        for (int col = 0; col < 34; col++)
        {
            ColumnDefinition coldef = new ColumnDefinition();
            if (col == 0 || col % 2 == 1)
                coldef.Width = GridLength.Auto;
            else
                coldef.Width = new GridLength(CellSize);
            characterGrid.ColumnDefinitions.Add(coldef);
        }

        if (col == 1 & col % 2 == 0)
        {
            TextBlock txtblk = new TextBlock
            {
                Text = "0" + (col / 2 - 1).ToString("X1") + " ",
                HorizontalAlignment = HorizontalAlignment.Center
            };
            Grid.SetRow(txtblk, 0);
            Grid.SetColumn(txtblk, col);
            characterGrid.Children.Add(txtblk);
            txtblkColumnHeads[col / 2 - 1] = txtblk;
        }

        if (col % 2 == 1)
        {
            Rectangle rectangle = new Rectangle
            {
                Stroke = this.Foreground,
                StrokeThickness = col == 1 || col == 33 ? 1.5 : 0.5,
                Width = 1
            };
            Grid.SetRow(rectangle, 0);
            Grid.SetColumn(rectangle, col);
            Grid.SetRowSpan(rectangle, 34);
            characterGrid.Children.Add(rectangle);
        }
    }

    for (int col = 0; col < 16; col++)
    for (int row = 0; row < 16; row++)
    {
        TextBlock txtblk = new TextBlock
        {
            Text = ((char)(16 * col + row)).ToString(),
            FontFamily = SymbolFont,
            FontSize = 24,
            HorizontalAlignment = HorizontalAlignment.Center,
            VerticalAlignment = VerticalAlignment.Center
        };
        Grid.SetRow(txtblk, 2 * row + 2);
        Grid.SetColumn(txtblk, 2 * col + 2);
        characterGrid.Children.Add(txtblk);
        txtblkCharacters[col, row] = txtblk;
    }
    ...
}
```

Slider 的 ValueChanged 处理程序的工作相对容易，即将正确的文本插入现有的 TextBlock 元素中，但处理高于 0xFFFF 的字符代码这件事令人烦恼：

```
void OnSliderValueChanged(object sender, RangeBaseValueChangedEventArgs args)
{
int baseCode = 256 * (int)args.NewValue;
for (int col = 0; col < 16; col++)
{
txtblkColumnHeads[col].Text = (baseCode / 16 + col).ToString("X3") + " -";
for (int row = 0; row < 16; row++)
{
int code = baseCode + 16 * col + row;
string strChar = null;
if (code < 0xFFFF)
{
strChar = ((char)code).ToString();
}
else
{
code -= 0x10000;
int lead = 0xD800 + code / 1024;
int trail = 0xDC00 + code % 1024;
strChar = (char)lead + (char)trail;
}
txtblkCharacters[col, row].Text = strChar;
}
}
}
```

处理程序末尾的四条语句演示了将 0x10000 到 0x10FFFF 之间的 Unicode 字符代码分离为两个 10 位值以构建前导和后继代用项的数学方法，这些代用项在字符串中按顺序定义一个单个字符。

如果你是那种不喜欢看“香肠是怎么做出来”的人，可以用以下代码替换那四行：

```
strChar = Char.ConvertFromUtf32(code);
```

对于 16 位代码，Char.ConvertFromUtf32 返回由一个字符组成的字符串；对于高于 0xFFFF 的代码，字符串包含两个字符。将代用项代码（0xD800 到 0xDFFF）传递给该方法会引发异常。

构建应用栏按钮时最感兴趣的区域从 0xE100（Segoe UI Symbol 字体使用的专用区域）和 0x1F300（表情符号）开始。以下是表情符号字符的第一屏：

![](img/9d61d99743d35bdf4f16b955a5508be2_237_0.png)

你可以在 XAML 中这样指定高于 0xFFFF 的字符：

```
<TextBlock FontFamily="Segoe UI Symbol"
FontSize="24"
Text="&#xF1F387;" />
```

这是萨克斯风符号。Visual Studio 设计器在遇到五位字符代码时会报错，但它仍会编译应用程序，并且 Windows 8 会运行它。





## 应用程序栏

接下来的两个 MetroPad 程序可能代表了创建 Metro 风格记事本应用程序的第一步。这些程序不使用菜单，而是通过应用程序栏公开其命令。为了保持程序适当简短，我省略了一些在真正的记事本类应用程序中可能预期的功能。MetroPad1 和 MetroPad2 功能等效，但使用不同的异步文件 I/O 方法。以下是 MetroPad1 的 BlankPage.xaml 文件：

```
<Page >

<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBox Name="textBox"
             FontSize="24"
             AcceptsReturn="True" />
</Grid>

<Page.BottomAppBar>
    <AppBar Padding="10 0">
        <Grid>
            <StackPanel Orientation="Horizontal"
                        HorizontalAlignment="Left">

                <Button Style="{StaticResource AppBarButtonStyle}"
                        Content="&#xE11E;"
                        AutomationProperties.Name="Wrap options"
                        Click="OnWrapOptionsAppBarButtonClick" />
            </StackPanel>

            <StackPanel Orientation="Horizontal"
                        HorizontalAlignment="Right">

                <Button Style="{StaticResource AppBarButtonStyle}"
                        Content="&#xE184;"
                        AutomationProperties.Name="Open"
                        Click="OnOpenAppBarButtonClick" />

                <Button Style="{StaticResource SaveAppBarButtonStyle}"
                        AutomationProperties.Name="Save As"
                        Click="OnSaveAsAppBarButtonClick" />
            </StackPanel>
        </Grid>
    </AppBar>
</Page.BottomAppBar>
</Page>
```

我给 TextBox 设置了稍大的字体，以便更容易尝试滚动和换行。在代码隐藏文件的构造函数中，Loaded 事件的处理程序会给 TextBox 输入焦点，以便程序准备好接受您的输入：

```
public BlankPage()
{
    this.InitializeComponent();

    Loaded += (sender, args) =>
    {
        textBox.Focus(FocusState.Keyboard);
    };
}
```

如 XAML 文件所示，通过将 Page 的 BottomAppBar 属性拆分为属性元素并将其设置为 AppBar 元素，将应用程序栏添加到页面中。'10 0' 的 Padding 值是标准值，在左右两侧各放置 10 像素的填充，以防止内容靠得太靠近边缘。

通常，应用程序栏左侧有一些按钮，右侧有一些按钮。握持平板电脑时，这些按钮比中间的按钮更方便。您可以用几种 XAML 方式将按钮分配到左右两侧。也许最简单的方法是将两个水平 StackPanel 元素放在单单元格 Grid 中，并分别将其对齐到右侧和左侧。

建议将新建（或添加）按钮放在最右侧，虽然此程序没有新建按钮，但其他与文件相关的按钮也应出现在右侧，因为它们与新建相关。我能够使用预定义的 SaveAppBarButtonStyle，但不得不为其他两个项目指定自己的符号和文本。

运行 MetroPad 时，可能不明显有任何事情发生，因为程序完全由一个具有浅白色背景的 TextBox 组成。但您可以在 TextBox 中输入一些诗歌（或其他文本），当您在屏幕顶部或底部滑动手指时，您将看到以下内容：

![](img/9d61d99743d35bdf4f16b955a5508be2_239_0.png)

使用应用程序栏时，请勿将 RequestedTheme 指定为 Light。无论何种情况，AppBar 都有黑色背景，按钮的深色轮廓和文本将几乎不可见。

AppBar 定义了一个 IsOpen 属性，如果您希望应用程序栏在用户首次运行程序时可见，可以将其初始化为 true。如果程序在用户执行某个命令之前无法使用，这样做可能有意义。

单击其中一个按钮不会自动关闭应用程序栏。必须在代码中通过将 IsOpen 设置为 false 来关闭。但是，用户可以通过两种方式之一手动关闭应用程序栏：再次在顶部或底部滑动手指，或触摸应用程序栏外的任何位置。第一种关闭方式始终有效。第二种称为轻量关闭，您可以通过将 IsSticky 属性设置为 true 来覆盖默认行为。

AppBar 还定义了 Opened 和 Closed 事件，如果您需要在应用程序栏打开时对其进行初始化，或在关闭时保存设置。

## 弹出窗口和对话框

当单击 MetroPad1 应用程序栏中标记为“换行选项”的按钮时，程序会显示一个带有“换行”和“不换行”项的小对话框。此类对话框通常定义为 UserControl，我将其命名为 WrapOptionsDialog。XAML 文件使用 RadioButton 控件表示这两个选项：

```
Project: MetroPad1 | File: WrapOptionsDialog.xaml (excerpt)
<UserControl ... >
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel Name="StackPanel"
        Margin="724">
        <RadioButton Content="Wrap"
            Checked="OnRadioButtonChecked">
            <RadioButton.Tag>
                <TextWrapping>Wrap</TextWrapping>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="No wrap"
            Checked="OnRadioButtonChecked">
            <RadioButton.Tag>
                <TextWrapping>NoWrap</TextWrapping>
            </RadioButton.Tag>
        </RadioButton>
    </StackPanel>
</Grid>
</UserControl>
```

关于颜色的几点说明。您会注意到，此 Grid 具有标准背景画笔。它需要某种画笔，否则背景将是透明的。我之前提到过，在实现应用程序栏时不能将 RequestedTheme 设置为 Light，否则按钮会融入背景。由于此处启用了深色主题，此对话框将具有黑色背景和白色前景。

我在 Metro 风格应用程序中看到的所有对话框都有白色背景和黑色前景。但是，我在尝试翻转对话框中的颜色时遇到了令人沮丧的经历。您可以将 Grid 背景设置为 ApplicationBrush 或明确设置为白色，但在根元素上设置 Foreground 不会传播到 RadioButton 控件，即使在单个控件上明确设置 Foreground（或使用样式）也无法正确地为它们着色。

这意味着，本书中的对话框将具有黑色背景和白色前景，直到控件得到修复或来自上级的更多指导出现为止。

对话框的代码隐藏文件定义了一个名为 TextWrapping 的依赖属性，类型为 TextWrapping。属性更改处理程序在设置此属性时会检查一个 RadioButton，当用户检查一个 RadioButton 时，会设置此属性：

```
Project: MetroPad | File: WrapOptionsDialog.xaml.cs (excerpt)
public sealed partial class WrapOptionsDialog : UserControl
{
    static WrapOptionsDialog()
    {
        TextWrappingProperty = DependencyProperty.Register("TextWrapping",
        typeof(TextWrapping),
        typeof(WrapOptionsDialog),
        new PropertyMetadata(TextWrapping.NoWrap, OnTextWrappingChanged));
    }

    public static DependencyProperty TextWrappingProperty { private set; get; }

    public WrapOptionsDialog()
    {
        this.InitializeComponent();
    }

    public TextWrapping TextWrapping
    {
        set { SetValue(TextWrappingProperty, value); }
        get { return (TextWrapping)GetValue(TextWrappingProperty); }
    }

    static void OnTextWrappingChanged(DependencyObject obj,
        DependencyPropertyChangedEventArgs args)
    {
        (obj as WrapOptionsDialog).OnTextWrappingChanged(args);
    }

    void OnTextWrappingChanged(DependencyPropertyChangedEventArgs args)
    {
        foreach (UIElement child in stackPanel1.Children)
        {
```





```
RadioButton radioButton = child as RadioButton;
    radioButton.IsChecked = (TextWrapping)radioButton.Tag == (TextWrapping)args.NewValue;
}
```

```
void OnRadioButtonChecked(object sender, RoutedEventArgs args)
{
    this.TextWrapping = (TextWrapping)(sender as RadioButton).Tag;
}
```

“Wrap options”应用栏按钮的事件处理程序位于 BlankPage 代码隐藏文件中。该事件处理程序实例化一个 WrapOptionsDialog 对象，并从 TextBox 的 TextWrapping 属性初始化其 TextWrapping 属性。然后它在代码中定义两个 TextWrapping 属性之间的绑定。这允许用户直接在 TextBox 中查看更改此属性的结果。然后将 WrapOptionsDialog 对象设为新 Popup 对象的子级：

项目：MetroPad | 文件：BlankPage.xaml.cs (节选)

```
void OnWrapOptionsAppBarButtonClick(object sender, RoutedEventArgs args)
{
    // Create dialog
    WrapOptionsDialog wrapOptionsDialog = new WrapOptionsDialog
    {
        TextWrapping = txtbox.TextWrapping
    };

    // Bind dialog to TextBox
    Binding binding = new Binding
    {
        Source = wrapOptionsDialog,
        Path = new PropertyPath("TextWrapping"),
        Mode = BindingMode.TwoWay
    };
    txtbox.SetBinding(TextBox.TextWrappingProperty, binding);

    // Create popup
    Popup popup = new Popup
    {
        Child = wrapOptionsDialog,
        IsLightDismissEnabled = true
    };

    // Adjust location based on content size
    wrapOptionsDialog.SizeChanged += (dialogSender, dialogArgs) =>
    {
        popup.VerticalOffset = this.ActualHeight - wrapOptionsDialog.ActualHeight -
                               this.BottomAppBar.ActualHeight - 48;
        popup.HorizontalOffset = 48;
    };

    // Open the popup
    popup.IsOpen = true;
}
```

如您所见，Popup 还具有“轻量级关闭”模式，允许您通过点击弹出窗口外部任意位置来关闭它。默认情况下未启用此属性，但在大多数情况下应启用它。

难点在于定位 Popup。它具有 VerticalOffset 和 HorizontalOffset 属性用于此目的，但通常此类弹出窗口位于应用栏正上方，这意味着您需要知道弹出窗口的高度、页面的高度和应用栏的高度才能正确定位。我发现，在对话框控件上设置 SizeChanged 事件是获取此信息并执行计算的好方法。

Click 处理程序通过将 Popup 的 IsOpen 属性设置为 true 来结束，如下所示：

![](img/9d61d99743d35bdf4f16b955a5508be2_243_0.png)

当用户点击 Popup 外部任意位置时，Popup 会自动关闭，然后用户需要再次点击以关闭应用栏。与 AppBar 类似，Popup 具有 Opened 和 Closed 事件，如果您需要执行某些初始化或清理操作。例如，可以为 Popup 的 Closed 事件安装处理程序，并使用它将 AppBar 的 IsOpen 属性设置为 false。

## Windows 运行时文件 I/O

MetroPad1 具有“打开”和“另存为”按钮。如果它是真实应用程序，还将具有“新建”和“保存”按钮，并且如果您在未保存先前工作的情况下按下“新建”或“打开”，它会提示您保存文件。该逻辑将在 XamlCruncher 中介绍。此处更谦逊的目标是向您介绍 Windows 运行时 FileOpenPicker 和 FileSavePicker 类，以及一些基本的 Windows 运行时文件 I/O。

如果您熟悉 .NET System.IO 命名空间，可以利用已有的知识，但与之相比，Windows 8 版本的 System.IO 可能看起来有些“瘦削”。请做好准备，迎接大量新的文件 I/O 类和概念。整个文件和流接口已被重新设计，任何访问磁盘的方法都是异步的。幸运的是，C# 5.0 引入了两个新关键字 await 和 async，这使得使用异步方法非常容易。但首先，我想向您展示如何在不使用 await 和 async 的情况下使用这些异步方法。

FileOpenPicker 和 FileSavePicker 类定义在 Windows.Storage.Pickers 命名空间中。这些选择器会接管应用程序的屏幕，并在完成之前不将控制权返回给应用程序。如果这对您来说不可接受，您可能需要探索 Windows.Storage.BulkAccess 命名空间中的 FolderInformation 类，以自行获取文件和子目录。

FileOpenPicker 和 FileSavePicker 类会将 StorageFile 类型的对象返回给您的应用程序。StorageFile 定义在 Windows.Storage 命名空间中，表示一个未打开的文件。在此 StorageFile 对象上调用 Open 方法之一，会为您提供一个表示为 InputStream 或 IRandomAccessStream 等接口的流对象。然后，您可以将 DataReader 或 DataWriter 对象附加到此流上以进行读取或写入。流类和接口位于 Windows.Storage.Streams 中。通过 System.IO 中定义的扩展方法，还可以从 Windows 运行时对象创建 .NET Stream 对象，然后使用一些熟悉的 .NET 对象（例如 StreamReader 或 StreamWriter）来处理这些文件。您可能能够挽救一些使用 .NET 流的现有代码，并且还需要这些 .NET 流对象来读取和写入 XML 文件。

调用 FileOpenPicker 的唯一先决条件是向 FileTypeFilter 集合添加至少一个字符串（例如 ".txt"）。然后调用 PickSingleFileAsync 方法。

请注意该方法名称的最后五个字母：Async，即“asynchronous”的缩写。这是 Windows 运行时中非常重要的五个字母序列。

如您所知，Windows Metro 程序与 Windows 桌面程序类似，都是事件驱动的，并且结构很像状态机。初始化后，程序会在内存中处于休眠状态，等待事件。这些事件通常表示用户界面中的活动。有时它们表示系统范围的更改，例如显示方向的切换。有时它们表示文件下载已进度、完成或失败。

应用程序尽快处理事件，然后将控制权返回给操作系统以等待更多事件，这一点很重要。如果应用程序不能快速处理事件，可能会变得无响应。出于此原因，应用程序应将非常耗时的工作交给次要执行线程。专用于用户界面的线程应保持空闲，不承担重型处理。

但是，如果 Windows 运行时本身中的某个特定方法调用耗时较长怎么办？应用程序程序员是否需要预料到该问题并将该调用放在次要线程中？

不，这似乎不合理。出于此原因，当 Microsoft 开发人员设计 Windows 运行时时，他们试图识别任何可能需要超过 50 毫秒才能将控制权返回给应用程序的方法调用。大约 10–15% 的 Windows 运行时符合条件。这些方法被设为异步，这意味着这些方法本身会分派次要线程来执行耗时处理。它们会非常快地将控制权返回给应用程序，并在完成后稍后通知应用程序。

这些异步方法都带有 Async 后缀，并且都具有相似的定义模式。

FileOpenPicker 类中显示选择器并返回用户所选文件的方法调用肯定不会在 50 毫秒以内将控制权返回给程序。因此，它没有名为 PickSingleFile 的方法调用，而是有一个名为 PickSingleFileAsync 的方法调用。

以下是 MetroPad1 中应用栏“打开”按钮的 Click 处理程序，展示了 FileOpenPicker 的创建和初始化，以及 PickSingleFileAsync 调用：

项目：MetroPad1 | 文件：BlankPage.xaml.cs (节选)

```
void OnOpenAppBarButtonClick(object sender, RoutedEventArgs args)
{
    FileOpenPicker picker = new FileOpenPicker();
    picker.FileTypeFilter.Add(".txt");

    IAsyncOperation<StorageFile> asyncOp = picker.PickSingleFileAsync();
    asyncOp.Completed = OnPickSingleFileCompleted;
}

void OnPickSingleFileCompleted(IAsyncOperation<StorageFile> asyncInfo, AsyncStatus asyncStatus)
{
    ...
}
```

PickSingleFileAsync 会快速返回，但它不是返回用户所选的 StorageFile，而是返回泛型类型 IAsyncOperation<StorageFile> 的对象。该 StorageFile 类型很重要，因为 PickSingleFileAsync 最终会将其交付给您的程序，只是不会立即交付。出于此原因，像 IAsyncOperation 这样的对象有时被称为 "future" 或 "promise"。

IAsyncOperation<T> 派生自 IAsyncInfo 接口，该接口定义了名为 Cancel 和 Close 的方法，以及名为 Id、Status 和 ErrorCode 的属性。IAsyncOperation<T> 接口还定义了一个名为 Completed 的属性，您会注意到在本代码中对其进行了设置。

此 Completed 属性是 AsyncOperationCompletedHandler<T> 类型的委托。尽管它定义为属性，但其功能类似于事件。（区别在于，事件可以有多个处理程序，但属性只能有一个。）

要实际启动 FileOpenPicker 的显示，您的程序只需将 IAsyncOperation<StorageFile> 对象的 Completed 属性设置为所需类型的方法，此处名为 OnPickSingleFileCompleted。

没有单独的 Start 方法。设置 Completed 属性会启动它，但可能不会立即启动。如果您的方法在设置 Completed 属性后包含任何代码，则会先执行该代码。只有在 OnOpenAppBarButtonClick 将控制权返回给操作系统之后，才是 the



文件选择器已显示。用户随后与其交互。

当用户从选择器中选择文件并按下 OK（或按下 Cancel）时，Windows 准备将文件传回你的程序。你程序中的 Completed 回调方法（此处称为 OnPickSingleFileCompleted）会被调用，其第一个参数是 PickSingleFileAsync 返回的同一个对象，但我给它起了一个略有不同的名字（asyncInfo），因为现在它实际上为我们提供了一些信息。

如果发生错误（在这种情况下不太可能），此 asyncInfo 参数的 ErrorCode 属性不为 null，并且等于描述问题的 Exception 对象。（在大部分情况下，我将忽略这个小练习中的错误。）否则，Completed 处理程序会在 IAsyncOperation 对象上调用 GetResults。这将返回一个 StorageFile 类型的对象，指示用户选择的文件。但是，如果 GetResults 返回 null，则用户通过按下 Cancel 关闭了文件选择器，没有进一步的操作要做。到目前为止的代码如下：

```
Project: MetroPad | File: BlankPage.xaml.cs (excerpt)
void OnPickSingleFileCompleted(IAsyncOperation<StorageFile> asyncInfo, AsyncStatus asyncStatus)
{
    if (asyncInfo.ErrorCode != null)
    return;

    StorageFile storageFile = asyncInfo.GetResults();

    if (storageFile == null)
    return;
    ...
}
```

要打开该 StorageFile 对象以进行读取，可以在其上调用 OpenReadAsync。哦不！这又是一个异步操作！当然，打开文件是异步的这是合理的，因为该调用必须访问磁盘，这可能需要超过 50 毫秒。因此，与第一种情况类似，OpenReadAsync 返回一个类型为（屏住呼吸）IAsyncOperation<IRandomAccessStreamWithContentType> 的对象。再次，设置 Completed 处理程序以启动操作。

以下是带有 OpenReadAsync 的 Completed 事件处理程序的完整 OnPickSingleFileCompleted 处理程序：

```
Project: MetroPad | File: BlankPage.xaml.cs (excerpt)
void OnPickSingleFileCompleted(IAsyncOperation<StorageFile> asyncInfo, AsyncStatus asyncStatus)
{
    if (asyncInfo.ErrorCode != null)
    return;

    StorageFile storageFile = asyncInfo.GetResults();

    if (storageFile == null)
    return;
}
```

```
IAsyncOperation<IRandomAccessStreamWithContentType> asyncOp = storageFile.OpenReadAsync();
asyncOp.Completed = OnFileOpenReadCompleted;
}
```

```
void OnFileOpenReadCompleted(IAsyncOperation<IRandomAccessStreamWithContentType> asyncInfo,
    AsyncStatus asyncStatus)
{
    ...
}
```

当调用 OnFileOpenReadCompleted 时，文件已打开并准备好进行读取，asyncInfo 参数的 GetResults 方法返回一个 IRandomAccessStreamWithContentType 类型的对象。你基于此流创建一个 DataReader 对象，下一步是调用 LoadAsync 以将文件内容实际读入内部缓冲区。另一个异步操作需要另一个 Completed 处理程序：

```
Project: MetroPad | File: BlankPage.xaml.cs (excerpt)
DataReader dataReader;

void OnFileOpenReadCompleted(IAsyncOperation<IRandomAccessStreamWithContentType> asyncInfo,
    AsyncStatus asyncStatus)
{
    if (asyncInfo.ErrorCode != null)
        return;
    using (IRandomAccessStreamWithContentType stream = asyncInfo.GetResults())
    {
        using (dataReader = new DataReader(stream))
        {
            uint length = (uint)stream.Size;
            DataReaderLoadOperation asyncOp = dataReader.LoadAsync(length);
            asyncOp.Completed = OnDataReaderLoadCompleted;
        }
    }
}
```

```
void OnDataReaderLoadCompleted(IAsyncOperation<uint> asyncInfo, AsyncStatus asyncStatus)
{
    ...
}
```

IRandomAccessStreamWithContentType 和 DataReader 都实现了 IClosable（这与 .NET 的 IDisposable 相同），因此它们出现在 using 语句中，以便在不再需要对象时自动关闭和释放对象。还要注意，DataReader 被保存为一个字段。

对 OnDataReaderLoadCompleted 处理程序的调用表明文件现在已存在内存中，因此可以将内容传输到 TextBox。

别太快！

当你为 LoadAsync 等方法设置 Completed 属性时，DataReader 类会创建一个辅助执行线程，该线程负责访问文件并将其读入内存。

然后会调用你代码中的 Completed 处理程序，它在该辅助线程中运行。你不能从该线程访问用户界面对象。

对于任何特定窗口，只能有一个应用程序线程来处理用户输入并显示与该输入交互的图形。因此，这个“UI 线程”（如其所称）对 Windows 应用程序来说非常重要且非常特殊，因为所有与用户的交互都必须通过此线程进行。

这一禁止可以推广：DependencyObject 不是线程安全的。基于从 DependencyObject 派生的类的任何对象，只能由创建该对象的线程访问。

在我们遇到的特定问题中，将文本传输到 TextBox 的代码必须在 UI 线程中运行。幸运的是，有一种方法可以做到这一点。为了补偿其非线程安全的事实，DependencyObject 具有一个名为 Dispatcher 的属性，该属性返回 CoreDispatcher 类型的对象。CoreDispatcher 的 HasThreadAccess 属性会让你知道是否可以从正在运行代码的线程访问此特定 DependencyObject。如果不能（即使可以），你可以将一段代码放入队列，由创建该对象的线程执行。你可以通过调用 Invoke 方法来实现这一点，该方法引用你代码中将在正确线程中运行的方法。

以下是 OnDataReaderLoadCompleted 方法，它在页面的 Dispatcher 属性上调用 Invoke。你使用哪个 CoreDispatcher 对象无关紧要；因为所有用户界面对象都是在同一个 UI 线程中创建的，它们的工作方式完全相同。传递给 Invoke 的最后一个参数会作为事件参数的 Context 属性传递给处理程序：

```
Project: MetroPad | File: BlankPage.xaml.cs (excerpt)
void OnDataReaderLoadCompleted(IAsyncOperation<uint> asyncInfo, AsyncStatus asyncStatus)
{
    if (asyncInfo.ErrorCode != null)
        return;

    uint length = asyncInfo.GetResults();
    string text = dataReader.ReadString(length);
    this.Dispatcher.Invoke(CoreDispatcherPriority.Normal,
        SetTextBox, this, text);
}

void SetTextBox(object sender, InvokedHandlerArgs args)
{
    string text = args.Context as string;
    textbox.Text = text;
}
```

SetTextBox 方法在 UI 线程中运行，以便可以安全地将文件中的文本设置到 TextBox 中。

非常常见的是，要在 UI 线程中执行的方法作为匿名方法传递给 Invoke，如下所示：

```
this.Dispatcher.Invoke(CoreDispatcherPriority.Normal, (sender, args) =>
{
    textbox.Text = text;
}, this, null);
```

实际上，所有 Completed 方法都可以定义为匿名方法，我正是在 MetroPad1 的保存文件逻辑中这样做的。

即便如此，保存到文件可能比打开文件更复杂，因为涉及四个异步操作：FileSavePicker 上的 PickSaveFileAsync、StorageFile 上的 OpenAsync 以获取用于创建 DataWriter 的流，然后在该 DataWriter 上调用 WriteString 之后，调用 StoreAsync 和 FlushAsync。但是，有一些快捷方式。Windows.Storage 中的 FileIO 类包含静态方法，可以一次性读取和写入整个 StorageFile 对象。

总结一下，在实现“另存为”按钮时，我对文件 I/O 使用了快捷方法，对 Completed 处理程序和 Invoke 方法使用了匿名方法。所有内容都放在按钮的 Click 处理程序中：

Project: MetroPad1 | File: BlankPage.xaml.cs (excerpt)

```
void OnSaveAsAppBarButtonClick(object sender, RoutedEventArgs args)
{
    FileSavePicker picker = new FileSavePicker();
    picker.DefaultFileExtension = ".txt";
    picker.FileTypeChoices.Add("Text", new List<string> { ".txt" });

    picker.PickSaveFileAsync().Completed = (asyncInfo, asyncStatus) =>
    {
        if (asyncInfo.ErrorCode != null)
            return;

        StorageFile storageFile = asyncInfo.GetResults();

        if (storageFile == null)
            return;

        string text = null;

        this.Dispatcher.Invoke(CoreDispatcherPriority.Normal,
            (dispatcherSender, dispatcherArgs) =>
            {
                text = textbox.Text;
            },
            this, null);

        FileIO.WriteTextAsync(storageFile, text).Completed = (asyncInfo2, asyncStatus2) =>
        {
        };
    });
}
```

这实际上并不太糟糕，但随着嵌套匿名处理程序数量的增加，结构



追踪程序流程或实现一个简单的 return 语句会变得相当笨拙，尤其是非常混乱。

迫切需要另一种解决方案。幸运的是，它已经存在。

## Await 和 Async

C# 5.0 关键字 await 允许我们像处理相对普通的方法调用一样处理异步操作。MetroPad2 程序与 MetroPad1 相同，只是对应用程序栏上的“打开”和“另存为”按钮的处理方式不同。以下是“另存为”按钮的 Click 处理程序：

```
Project: MetroPad2 — File: MainPage.xaml.cs (excerpt)
async void OnSaveAsAppBarButtonClick(object sender, RoutedEventArgs args)
{
    FileSavePicker picker = new FileSavePicker();
    picker.DefaultFileExtension = ".txt";
    picker.FileTypeChoices.Add("Text", new List<string> { ".txt" });

    // Asynchronous call!!
    StorageFile storageFile = await picker.PickSaveFileAsync();

    if (storageFile == null)
        return;

    // Asynchronous call!!
    await FileIO.WriteTextAsync(storageFile, textbox.Text);
}
```

注意前面带有注释的两个 await 出现。PickSaveFileAsync 实际上返回一个 IAsyncOperation，你通常必须为其设置 Completed 处理程序，然后在 Completed 回调中调用 GetResults 来获取 StorageFile 对象。await 运算符似乎绕过了所有混乱的细节，直接返回 StorageFile 对象。它确实是这样做的，只不过不是立即返回。

这看起来像魔术，但大部分混乱的实现细节现在都被隐藏了。C# 编译器生成回调和 GetResults 调用。但 await 运算符还会做一件事：将使用它的方法转换为状态机。OnSaveAsAppBarButtonClick 方法开始正常执行，直到调用 PickSaveFileAsync 并出现第一个 await。

尽管名字叫 await，但那个 await 并不会等待操作完成。相反，Click 处理程序会在那个点退出。控制权返回给 Windows。程序用户界面线程上的其他代码可以随之运行，文件选择器本身也可以运行。当文件选择器被关闭，结果准备就绪，且 UI 线程准备好运行一些代码时，Click 处理程序的执行将继续对 storageFile 变量进行赋值，然后继续直到下一个 await 运算符。依此类推，可以使用任意数量的 await 运算符，直到方法完成。

这个 Click 处理程序的最后一行调用静态 FileIO.WriteTextAsync 方法。严格来说，这里不需要 await 运算符，因为 Click 处理程序的结束不需要等待该方法完成。FileIO.WriteTextAsync 方法不返回任何内容，Click 处理程序中也没有其他内容依赖于它的完成。在这种情况下可以移除那个 await 运算符，程序的工作方式相同：

```
FileIO.WriteTextAsync(storageFile, textbox.Text);
```

编译器会给出一条警告消息，但没关系。只有当你需要从异步方法获取返回值，或者方法必须在程序逻辑继续之前完成时，await 运算符才至关重要。

以下是“打开”按钮的 Click 处理程序，现在使用静态 FileIO.ReadTextAsync 捷径方法：

```
Project: MetroPad2 — File: BlankPage.xaml.cs (excerpt)
async void OnOpenAppBarButtonClick(object sender, RoutedEventArgs args)
{
    FileOpenPicker picker = new FileOpenPicker();
    picker.FileTypeFilter.Add(".txt");

    // Asynchronous call!
    StorageFile storageFile = await picker.PickSingleFileAsync();

    if (storageFile == null)
    return;

    // Asynchronous call!
    textbox.Text = await FileIO.ReadTextAsync(storageFile);
}
```

在 await 出现之前，在 C# 中调用异步操作总是让我觉得违反了语言的命令式结构。await 运算符带回了这种命令式结构，并将异步调用变成看起来像是一系列顺序的普通方法调用。此外，这些 Click 处理程序中的所有内容现在都在 UI 线程中运行，因此你不必担心访问用户界面对象。但尽管 await 很方便，你可能还是要记住，出现 await 的方法实际上在幕后被切割成了多个片段。

await 运算符有一些限制。它不能出现在异常处理程序的 catch 或 finally 子句中。但是，它可以出现在 try 子句中，这就是你捕获异步方法中发生的错误的方式。还有取消操作的方法，一些异步方法也会报告进度。更多细节将在后面专门介绍异步操作的章节中介绍。

出现 await 运算符的方法必须标记为 async，但 async 关键字本身并不起什么作用。在早期版本的 C# 中，await 不是关键字，因此程序员可以将该词用作变量名、属性名或其他用途。向 C# 5.0 添加新的 await 关键字会破坏这段代码，但将 await 限制在标记为 async 的方法中避免了这个问题。async 修饰符不会更改方法的签名——上面的方法仍然是一个有效的 Click 处理程序。但你不能将 async（因此也不能 await）与用作入口点的方法一起使用，例如 Main 或类构造函数。

如果在初始化 FrameworkElement 派生类时需要调用异步方法，请在 Loaded 事件的处理程序中执行，并将其标记为 async：

```
public BlankPage()
{
    this.InitializeComponent();
    ...
    Loaded += OnLoaded;
}

async void OnLoaded(object sender, RoutedEventArgs args)
{
    ...
}
```

或者，如果你更喜欢将 Loaded 处理程序定义为匿名方法：

```
public BlankPage()
{
    this.InitializeComponent();
    ...
    Loaded += async (sender, args) =>
    {
        ...
    };
}
```

看到参数列表前面的 async 了吗？

## 调用你自己的异步方法

假设你想将文件保存逻辑隔离到类似这样的方法中：

```
async void SaveFile(string text)
{
    FileSavePicker picker = new FileSavePicker();
    picker.DefaultFileExtension = ".txt";
    picker.FileTypeChoices.Add("Text", new List<string>() { ".txt" });
    StorageFile storageFile = await picker.PickSaveFileAsync();

    if (storageFile == null)
        return;

    await FileIO.WriteTextAsync(storageFile, textbox.Text);
}
```

该方法必须标记为 async，因为它包含 await 关键字。然后你可以像这样从 OnSaveAsAppBarButtonClick 调用此方法：

```
void OnSaveAsAppBarButtonClick(object sender, RoutedEventArgs args)
{
    SaveFile(textbox.Text);
}
```

这里发生的情况是，OnSaveAsAppBarButtonClick 调用 SaveFile，SaveFile 开始执行，直到 PickSaveFileAsync 调用上的第一个 await。此时，SaveFile 将控制权返回给 OnSaveAsAppBarButtonClick，该方法随即终止。当 PickSaveFileAsync 准备好结果时，SaveFile 方法的其余部分将继续执行。

在这种情况下，这可能没问题。但是，如果你希望 OnSaveAsAppBarButtonClick 方法等待 SaveFile 的执行，它必须包含 await 关键字并标记为 async：

```csharp
async void OnSaveAsAppBarButtonClick(object sender, RoutedEventArgs args)
{
    await SaveFile(textbox.Text);
}
```

但当你这样做时，SaveFile 也必须更改。它不能再返回 void。你可以以多种方式修改 SaveFile，但也许最简单的方法是将返回类型更改为 Task：

```csharp
async Task SaveFile(string text)
{
    ...
}
```

此时，你可能还希望将方法名改为 SaveFileAsync，以表明它是一个可以被 await 的异步方法。尽管你在 SaveFileAsync 方法中编写的代码不在次要线程中运行，但 SaveFileAsync 调用的其他异步方法确实如此。

OnOpenAppBarButtonClick 与 ReadFileAsync 方法的类似分离略有不同。你可能希望 ReadFileAsync 方法返回文件的文本内容，因此返回类型不是 Task，而是 Task<string>：

```csharp
async Task<string> ReadFileAsync()
{
    FileOpenPicker picker = new FileOpenPicker();
    picker.FileTypeFilter.Add(".txt");
    StorageFile storageFile = await picker.PickSingleFileAsync();

    if (storageFile == null)
        return null;

    return await FileIO.ReadTextAsync(storageFile);
}
```

然后你可以像这样调用 ReadFileAsync：

```csharp
async void OnOpenAppBarButtonClick(object sender, RoutedEventArgs args)
{
    string text = await ReadFileAsync();

    if (text != null)
        textbox.Text = text;
}
```





重要的是要意识到，所有这些代码都在用户界面线程中运行。您不必担心访问用户界面对象。FileIO 类中的两个方法确实会启动辅助线程来执行工作，但我展示的 ReadFileAsync 方法之所以被认为是异步的，仅仅是因为它调用了其他异步方法。该方法中的其他代码在用户界面线程中运行。

如果您正在编写需要大量处理时间的代码，则不希望在用户界面线程中执行该任务。但与其使用传统技术来创建和执行线程，不如考虑使用类似于 Windows Runtime 的任务基础方法。您可以通过将代码作为方法传递给静态 Task.Run 方法来异步执行程序代码。通常这是作为匿名方法完成的：

```csharp
Task<double> BigJobAsync(int arg1, int arg2)
{
    return Task.Run<double>(() =>
    {
        double val = 0;
        // ... lengthy code
        return val;
    });
}
```

该匿名方法中的所有内容都在辅助线程中运行，因此它无法访问用户界面对象。您可以这样调用此方法：
double val = await BigJobAsync(22, 33);

如果碰巧 BigJobAsync 中的匿名方法包含其自身的 await 运算符，则需要将匿名方法标记为 async：

```csharp
Task<double> BigJobAsync(int arg1, int arg2)
{
    return Task.Run<double>(async () =>
    {
        double val = 0;
        // ... lengthy code
        return val;
    });
}
```

我将在专门讨论该主题的章节中详细介绍异步处理。

## XamlCruncher 的控件

既然您已经了解了一些基本的文件 I/O 和异步处理，现在是时候开始查看 XamlCruncher 了。我不会假装这个程序是商业级的，甚至不会假装它没有一些严重的缺陷。但它是一个具有真正 Metro 风格功能的真实程序，我肯定会对其进行增强，以修复第一个版本可能存在的任何问题或不足。

XamlCruncher 允许您输入 XAML 并查看生成的对象和可视化树。XamlCruncher 使用的神奇方法是 XamlReader.Load，您在第 2 章的 PathMarkupSyntaxCode 项目中曾短暂一睹其风采。XamlReader.Load 处理的 XAML 不能引用事件处理程序或外部程序集。

下面是程序的视图，左侧编辑器中有一些 XAML，右侧显示区域中有生成的对象：

![](img/9d61d99743d35bdf4f16b955a5508be2_255_0.png)

编辑器不包含任何便利功能。当您输入开始标签时，它甚至不会自动生成结束标签；它不为元素、属性和字符串使用不同的颜色；也没有任何类似于 IntelliSense 的功能。但是，页面的配置是可更改的：您可以将编辑窗口放在顶部、右侧或底部。

应用程序栏具有 Add、Open、Save 和 Save As 按钮，以及 Refresh 按钮和应用程序选项按钮：

![](img/9d61d99743d35bdf4f16b955a5508be2_256_0.png)

您可以选择 XamlCruncher 是在每次按键时重新解析 XAML，还是仅在按下 Refresh 按钮时重新解析。按下 Options 按钮时调用的对话框中提供了该选项和其他选项：

![](img/9d61d99743d35bdf4f16b955a5508be2_256_1.png)

我已打开 Ruler 和 Grid Lines 选项，以向您显示右侧显示区域中的结果。所有这些选项都将保存到下次运行程序时。

页面的大部分是一个名为 SplitContainer 的自定义 UserControl 派生类。中心是一个 Thumb 控件，可让您选择左侧和右侧面板（或顶部和底部面板）中空间的比例。在屏幕截图中，这个 Thumb 是屏幕中央较浅灰色的垂直条。SplitContainer 的 XAML 文件由为水平和垂直配置定义的 Grid 组成：

```xml
<x:Class="XamlCruncher.SplitContainer"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:XamlCruncher">

<Grid>
    <!-- Default Orientation is Horizontal -->
    <Grid.ColumnDefinitions>
        <ColumnDefinition x:Name="coldef1" Width="*" MinWidth="100" />
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition x:Name="coldef2" Width="*" MinWidth="100" />
    </Grid.ColumnDefinitions>

    <!-- Alternative Orientation is Vertical -->
    <Grid.RowDefinitions>
        <RowDefinition x:Name="rowdef1" Height="*" />
        <RowDefinition Height="Auto" />
        <RowDefinition x:Name="rowdef2" Height="0" />
    </Grid.RowDefinitions>

    <Grid Name="grid1"
        Grid.Row="0"
        Grid.Column="0" />

    <Thumb Name="thumb"
        Grid.Row="0"
        Grid.Column="1"
        Width="12"
        DragStarted="OnThumbDragStarted"
        DragDelta="OnThumbDragDelta" />

    <Grid Name="grid2"
        Grid.Row="0"
        Grid.Column="2" />
</Grid>
</UserControl>
```

您在 OrientableColorScroll 程序中见过类似的标记，该程序在页面宽高比在横向和纵向之间变化时会更改 Grid。

代码隐藏文件定义了五个由依赖项属性支持的属性。通常您会将 Child1 和 Child2 属性设置为要出现在控件左侧和右侧的元素，但它们实际出现的位置由 Orientation 和 SwapChildren 属性控制：

项目：XamlCruncher | 文件：SplitContainer.xaml.cs（摘录）

```csharp
public sealed partial class SplitContainer : UserControl
{
    // Static constructor and properties
    static SplitContainer()
    {
        Child1Property =
            DependencyProperty.Register("Child1",
            typeof(UIElement), typeof(SplitContainer),
            new PropertyMetadata(null, OnChildChanged));

        Child2Property =
            DependencyProperty.Register("Child2",
            typeof(UIElement), typeof(SplitContainer),
            new PropertyMetadata(null, OnChildChanged));

        OrientationProperty =
            DependencyProperty.Register("Orientation",
            typeof(Orientation), typeof(SplitContainer),
            new PropertyMetadata(Orientation.Horizontal, OnOrientationChanged));

        SwapChildrenProperty =
            DependencyProperty.Register("SwapChildren",
            typeof(bool), typeof(SplitContainer),
            new PropertyMetadata(false, OnSwapChildrenChanged));

        MinimumSizeProperty =
            DependencyProperty.Register("MinimumSize",
            typeof(double), typeof(SplitContainer),
            new PropertyMetadata(100.0, OnMinSizeChanged));
    }

    public static DependencyProperty Child1Property { private set; get; }
    public static DependencyProperty Child2Property { private set; get; }
    public static DependencyProperty OrientationProperty { private set; get; }
    public static DependencyProperty SwapChildrenProperty { private set; get; }
    public static DependencyProperty MinimumSizeProperty { private set; get; }

    // Instance constructor and properties
    public SplitContainer()
    {
        this.InitializeComponent();
    }

    public UIElement Child1
    {
        set { SetValue(Child1Property, value); }
        get { return (UIElement)GetValue(Child1Property); }
    }

    public UIElement Child2
    {
        set { SetValue(Child2Property, value); }
        get { return (UIElement)GetValue(Child2Property); }
    }

    public Orientation Orientation
    {
        set { SetValue(OrientationProperty, value); }
        get { return (Orientation)GetValue(OrientationProperty); }
    }

    public bool SwapChildren
    {
        set { SetValue(SwapChildrenProperty, value); }
        get { return (bool)GetValue(SwapChildrenProperty); }
    }

    public double MinimumSize
    {
        set { SetValue(MinimumSizeProperty, value); }
        get { return (double)GetValue(MinimumSizeProperty); }
    }
    ...
}
```

Orientation 属性的类型为 Orientation，这是 StackPanel 和 VariableSizedWrapGrid 所使用的同一枚举。为依赖项属性使用现有类型而不是自行发明，总是很好。请注意，MinimumSize 的类型为 double，因此初始化为 100.0 而不是 100，以防止运行时出现类型不匹配。

属性更改处理程序展示了程序员在从静态处理程序调用实例属性更改处理程序时使用的两种不同方法。我已经向您展示了静态处理程序仅使用相同的 DependencyPropertyChangedEventArgs 对象调用实例处理程序的方法。有时——如 Orientation、SwapChildren 和 MinimumSize 属性的处理程序——静态处理程序将旧值和新值强制转换为适当类型后调用实例处理程序，这更方便：

项目：XamlCruncher | 文件：SplitContainer.xaml.cs（摘录）

```csharp
public sealed partial class SplitContainer : UserControl
{
    ...
    // Property changed handlers
    static void OnChildChanged(DependencyProperty obj,
        DependencyPropertyChangedEventArgs args)
    {
        (obj as SplitContainer).OnChildChanged(args);
    }

    void OnChildChanged(DependencyPropertyChangedEventArgs args)
    {
        Grid targetGrid = (args.Property == Child1Property ^ this.SwapChildren) ? grid1 : grid2;
        targetGrid.Children.Clear();

        if (args.NewValue != null)
            targetGrid.Children.Add(args.NewValue as UIElement);
    }

    static void OnOrientationChanged(DependencyObject obj,
        DependencyPropertyChangedEventArgs args)
    {
        (obj as SplitContainer).OnOrientationChanged((Orientation)args.OldValue,
            (Orientation)args.NewValue);
    }
}
```



```
}
```

```csharp
void OnOrientationChanged(Orientation oldOrientation, Orientation newOrientation)
{
    // Shouldn't be necessary, but...
    if (newOrientation == oldOrientation)
    {
        return;
    }

    if (newOrientation == Orientation.Horizontal)
    {
        coldef1.Width = rowdef1.Height;
        coldef2.Width = rowdef2.Height;

        coldef1.MinWidth = this.MinimumSize;
        coldef2.MinWidth = this.MinimumSize;

        coldef1.Width = new GridLength(1, GridUnitType.Star);
        rowdef2.Height = new GridLength(0);

        rowdef1.MinHeight = 0;
        rowdef2.MinHeight = 0;

        thumb.Height = 12;
        thumb.Width = Double.NaN;

        Grid.SetRow(thumb, 0);
        Grid.SetColumn(thumb, 1);

        Grid.SetRow(grid2, 0);
        Grid.SetColumn(grid2, 2);
    }
    else
    {
        rowdef1.Height = coldef1.Width;
        rowdef2.Height = coldef2.Width;

        rowdef1.MinHeight = this.MinimumSize;
        rowdef2.MinHeight = this.MinimumSize;

        coldef1.Width = new GridLength(1, GridUnitType.Star);
        coldef2.Width = new GridLength(0);

        coldef1.MinWidth = 0;
        coldef2.MinWidth = 0;

        thumb.Height = 12;
        thumb.Width = Double.NaN;

        Grid.SetRow(thumb, 1);
        Grid.SetColumn(thumb, 0);

        Grid.SetRow(grid2, 2);
        Grid.SetColumn(grid2, 0);
    }
}
```

```csharp
}
static void OnSwapChildrenChanged(DependencyObject obj,
    DependencyPropertyChangedEventArgs args)
{
    (obj as SplitContainer).OnSwapChildrenChanged((bool)args.OldValue,
        (bool)args.NewValue);
}

void OnSwapChildrenChanged(bool oldOrientation, bool newOrientation)
{
    grid1.Children.Clear();
    grid2.Children.Clear();

    grid1.Children.Add(newOrientation ? this.Child2 : this.Child1);
    grid2.Children.Add(newOrientation ? this.Child1 : this.Child2);
}
```

```csharp
static void OnMinSizeChanged(DependencyObject obj,
    DependencyPropertyChangedEventArgs args)
{
    (obj as SplitContainer).OnMinSizeChanged((double)args.OldValue,
        (double)args.NewValue);
}

void OnMinSizeChanged(double oldValue, double newValue)
{
    if (this.Orientation == Orientation.Horizontal)
    {
        coldef1.MinWidth = newValue;
        coldef2.MinWidth = newValue;
    }
    else
    {
        rowdef1.MinHeight = newValue;
        rowdef2.MinHeight = newValue;
    }
}
```

我最初编写的 Orientation 属性更改处理程序假设 Orientation 属性确实在更改，这应该是在每次调用属性更改处理程序时都会发生的情况。然而，我发现有时当属性设置为其现有值时，也会调用属性更改处理程序。

剩下的就是查看 Thumb 的事件处理程序。这里的思路是，Grid 的两列（或两行）根据星号规范分配大小，以便在 Grid 的大小或宽高比发生变化时，列（或行）的相对大小保持不变。然而，为了使 Thumb 拖动逻辑保持相对简单，如果与星号规范关联的数值比例是实际像素尺寸，会有所帮助。这些值在 OnThumbDragStarted 方法中初始化，并在 OnDragThumbDelta 中更改。

```csharp
public sealed partial class SplitContainer : UserControl
{
    // Thumb event handlers
    void OnThumbDragStarted(object sender, DragStartedEventArgs args)
    {
        if (this.Orientation == Orientation.Horizontal)
        {
            coldef1.Width = new GridLength(coldef1.ActualWidth, GridUnitType.Star);
            coldef2.Width = new GridLength(coldef2.ActualWidth, GridUnitType.Star);
        }
        else
        {
            rowdef1.Height = new GridLength(rowdef1.ActualHeight, GridUnitType.Star);
            rowdef2.Height = new GridLength(rowdef2.ActualHeight, GridUnitType.Star);
        }
    }

    void OnThumbDragDelta(object sender, DragDeltaEventArgs args)
    {
        if (this.Orientation == Orientation.Horizontal)
        {
            double newWidth1 = Math.Max(0, coldef1.Width.Value + args.HorizontalChange);
            double newWidth2 = Math.Max(0, coldef2.Width.Value - args.HorizontalChange);

            coldef1.Width = new GridLength(newWidth1, GridUnitType.Star);
            coldef2.Width = new GridLength(newWidth2, GridUnitType.Star);
        }
        else
        {
            double newHeight1 = Math.Max(0, rowdef1.Height.Value + args.VerticalChange);
            double newHeight2 = Math.Max(0, rowdef2.Height.Value - args.VerticalChange);

            rowdef1.Height = new GridLength(newHeight1, GridUnitType.Star);
            rowdef2.Height = new GridLength(newHeight2, GridUnitType.Star);
        }
    }
}
```

XamlCruncher 早期屏幕截图中的最后一张显示了显示区域中的尺子和网格线。尺子以英寸为单位，基于每英寸 96 像素，因此网格线间距为 24 像素。如果您正在交互式设计矢量图形或其他精确布局，尺子和网格线非常有用。

尺子和网格线是独立可选的。显示它们的 UserControl 派生类称为 RulerContainer。如您在构建 XamlCruncher 页面时将看到，RulerContainer 的实例被设置为 SplitContainer 对象的 Child2 属性。以下是 RulerContainer 的 XAML 文件：

```xml
<Grid SizeChanged="OnGridSizeChanged">
    <Canvas Name="rulerCanvas" />
    <Grid Name="innerGrid">
        <Grid Name="gridLinesGrid" />
        <Border Name="border" />
    </Grid>
</Grid>
</UserControl>
```

此 RulerContainer 控件具有一个 Child 属性，该控件的子元素被设置为 Border 的 Child 属性。在该 Border 的视觉背后是水平和垂直线条的网格，它们是名为 "gridLinesGrid" 的 Grid 的子元素。如果尺子也存在，则名为 "innerGrid" 的 Grid 在左侧和顶部被赋予非零边距，以容纳此尺子。构成尺子的刻度和数字是名为 "rulerCanvas" 的 Canvas 的子元素。

项目：XamarinCruncher | 文件：RulerContainer.xaml.cs (摘录)

```csharp
public sealed partial class RulerContainer : UserControl
{
    ...
    static RulerContainer()
    {
        ChildProperty =
            DependencyProperty.Register("Child",
                typeof(UIElement), typeof(RulerContainer),
                new PropertyMetadata(null, OnChildChanged));

        ShowRulerProperty =
            DependencyProperty.Register("ShowRuler",
                typeof(bool), typeof(RulerContainer),
                new PropertyMetadata(false, OnShowRulerChanged));

        ShowGridLinesProperty =
            DependencyProperty.Register("ShowGridLines",
                typeof(bool), typeof(RulerContainer),
                new PropertyMetadata(false, OnShowGridLinesChanged));
    }

    public static DependencyProperty ChildProperty { private set; get; }
    public static DependencyProperty ShowRulerProperty { private set; get; }
    public static DependencyProperty ShowGridLinesProperty { private set; get; }

    public RulerContainer()
    {
        this.InitializeComponent();
    }

    public UIElement Child
    {
        set { SetValue(ChildProperty, value); }
        get { return (UIElement)GetValue(ChildProperty); }
    }
}
```

```csharp
public bool ShowRuler
{
    set { SetValue(ShowRulerProperty, value); }
    get { return (bool)GetValue(ShowRulerProperty); }
}

public bool ShowGridLines
{
    set { SetValue(ShowGridLinesProperty, value); }
    get { return (bool)GetValue(ShowGridLinesProperty); }
}
```

```csharp
// Property changed handlers
static void OnChildChanged(DependencyObject obj,
    DependencyPropertyChangedEventArgs args)
{
    (obj as RulerContainer).border.Child = (UIElement)args.NewValue;
}

static void OnShowRulerChanged(DependencyObject obj,
    DependencyPropertyChangedEventArgs args)
{
    (obj as RulerContainer).RedrawRuler();
}

static void OnShowGridLinesChanged(DependencyObject obj,
    DependencyPropertyChangedEventArgs args)
{
    (obj as RulerContainer).RedrawGridLines();
}

void OnGridSizeChanged(object sender, SizeChangedEventArgs args)
{
    RedrawRuler();
    RedrawGridLines();
}
```

此处还显示了属性更改处理程序（这些处理程序足够简单，可以在静态版本中使用）以及 Grid 的 SizeChanged 处理程序。两个重绘方法处理所有绘图工作，这涉及创建 Line 元素和 TextBlock 元素，并将它们组织在两个面板中：

```csharp
public sealed partial class RulerContainer : UserControl
{
    const double RULER_WIDTH = 12;
    ...
    void RedrawGridLines()
    {
        gridLinesGrid.Children.Clear();
    }
}





```csharp
if (!this.ShowGridLines)
    return;
```

```csharp
// Vertical grid lines every 1/4"
for (double x = 24; x < grdlinesGrid.ActualWidth; x += 24)
{
    Line line = new Line
    {
        X1 = x,
        Y1 = 0,
        X2 = x,
        Y2 = grdlinesGrid.ActualHeight,
        Stroke = this.Foreground,
        StrokeThickness = x % 96 == 0 ? 1 : 0.5
    };
    grdlinesGrid.Children.Add(line);
}
```

```csharp
// Horizontal grid lines every 1/4"
for (double y = 24; y < grdlinesGrid.ActualHeight; y += 24)
{
    Line line = new Line
    {
        X1 = 0,
        Y1 = y,
        X2 = grdlinesGrid.ActualWidth,
        Y2 = y,
        Stroke = this.Foreground,
        StrokeThickness = y % 96 == 0 ? 1 : 0.5
    };
    grdlinesGrid.Children.Add(line);
}
```

```csharp
void RedrawRuler()
{
    rulerCanvas.Children.Clear();
    if (!this.ShowRuler)
    {
        innerGrid.Margin = new Thickness();
        return;
    }
    innerGrid.Margin = new Thickness(RULER_WIDTH, RULER_WIDTH, 0, 0);

    // Ruler across the top
    for (double x = 0; x < grdlinesGrid.ActualWidth - RULER_WIDTH; x += 12)
    {
        // Numbers every inch
        if (x != 0 && x % 96 == 0)
        {
            TextBlock txtblk = new TextBlock
            {
                Text = (x / 96).ToString("F0"),
                FontSize = RULER_WIDTH - 2
            };
            txtblk.Measure(new Size());
            Canvas.SetLeft(txtblk, RULER_WIDTH + x - txtblk.ActualWidth / 2);
            Canvas.SetTop(txtblk, 0);
            rulerCanvas.Children.Add(txtblk);
        }

        // Tick marks every 1/8"
        else
        {
            Line line = new Line
            {
                X1 = RULER_WIDTH + x,
                Y1 = x % 48 == 0 ? 2 : 4,
                X2 = RULER_WIDTH + x,
                Y2 = x % 48 == 0 ? RULER_WIDTH - 2 : RULER_WIDTH - 4,
                Stroke = this.Foreground,
                StrokeThickness = 1
            };
            rulerCanvas.Children.Add(line);
        }
    }

    // Heavy line underneath the tick marks
    Line topline = new Line
    {
        X1 = RULER_WIDTH - 1,
        Y1 = RULER_WIDTH - 1,
        X2 = rulerCanvas.ActualWidth,
        Y2 = RULER_WIDTH - 1,
        Stroke = this.Foreground,
        StrokeThickness = 2
    };
    rulerCanvas.Children.Add(topline);

    // Ruler down the left side
    for (double y = 0; y < grdlinesGrid.ActualHeight - RULER_WIDTH; y += 12)
    {
        // Numbers every inch
        if (y > 0 && y % 96 == 0)
        {
            TextBlock txtblk = new TextBlock
            {
                Text = (y / 96).ToString("F0"),
                FontSize = RULER_WIDTH - 2,
            };

            txtblk.Measure(new Size());
            Canvas.SetLeft(txtblk, 2);
            Canvas.SetTop(txtblk, RULER_WIDTH + y - txtblk.ActualHeight / 2);
            rulerCanvas.Children.Add(txtblk);
        }

        // Tick marks every 1/8"
        else
        {
            Line line = new Line
            {
                X1 = y % 48 == 0 ? 2 : 4,
                Y1 = RULER_WIDTH + y,
                X2 = y % 48 == 0 ? RULER_WIDTH - 2 : RULER_WIDTH - 4,
                Y2 = RULER_WIDTH + y,
                Stroke = this.Foreground,
                StrokeThickness = 1
            };
            rulerCanvas.Children.Add(line);
        }
    }
    Line leftLine = new Line
    {
        X1 = RULER_WIDTH - 1,
        Y1 = RULER_WIDTH - 1,
        X2 = RULER_WIDTH - 1,
        Y2 = rulerCanvas.ActualHeight,
        Stroke = this.Foreground,
        StrokeThickness = 2
    };
    rulerCanvas.Children.Add(leftLine);
}
```

这两个方法大量使用 Line 元素，该元素在点 (X1, Y1) 和 (X2, Y2) 之间绘制一条直线。此 RedrawRuler 代码还说明了一种获取 TextBlock 呈现大小的技术。

当你创建一个新 TextBlock 时，ActualWidth 和 ActualHeight 属性均为零。这些属性通常在 TextBlock 成为可视化树的一部分并经过布局之前不会被计算。不过，你可以通过调用其 Measure 方法强制 TextBlock 自行计算大小。该方法由 UIElement 定义，是布局系统的重要组成部分。

Measure 方法的参数是一个 Size 值，指示可用于该元素的大小，但为此目的，你可以将大小设置为零：

```csharp
txtBlk.Measure(new Size());
```

如果需要查找自动换行的 TextBlock 的大小，必须向 Size 构造函数提供非零的第一个参数，以便 TextBlock 知道在哪个宽度内换行文本。

调用 Measure 之后，TextBlock 的 ActualWidth 和 ActualHeight 属性即为有效，可用于在 Canvas 中定位 TextBlock。仅在 Canvas 中定位 TextBlock 元素时才需要调用 Canvas.SetLeft 和 Canvas.SetTop 属性。在单单元格 Grid 或 Canvas 中，Line 元素均基于其坐标进行定位。

如你所见，`RulerContainer` 的一个实例被设置为主导 `XamlCruncher` 页面的 `SplitContainer` 的 `Child2` 属性。`Child1` 属性看似是一个 `TextBox`，但实际上是另一个名为 `TabbableTextBox` 的自定义控件的实例，该控件派生自 `TextBox`。

标准 `TextBox` 不响应 Tab 键，而在编辑器中输入 XAML 时，你确实需要制表符。这就是 `TabbableTextBox` 的主要功能，此处完整展示：

项目：XamarinCrunch | 文件：TabbableTextBox.cs

```csharp
using Windows.System;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Input;

namespace XamarinCruncher
{
    public class TabbableTextBox : TextBox
    {
        static TabbableTextBox()
        {
            TabsSpacesProperty = Register("TabSpaces",
                typeof(int), typeof(TabbableTextBox),
                new PropertyMetadata(4));
        }

        public static DependencyProperty TabsSpacesProperty { private set; get; }

        public int TabSpaces
        {
            set { SetValue(TabsSpacesProperty, value); }
            get { return (int)GetValue(TabsSpacesProperty); }
        }

        public bool IsModified { set; get; }

        protected override void OnKeyDown(KeyEventArgs args)
        {
            this.IsModified = true;

            if (args.Key == VirtualKey.Tab)
            {
                int line, col;
                GetPositionFromIndex(this.SelectionStart, out line, out col);
                int insertCount = this.TabSpaces - col % this.TabSpaces;
                this.SelectedText = new string(' ', insertCount);
                this.SelectionStart += insertCount;
                this.SelectionLength = 0;
                args.Handled = true;
                return;
            }

            base.OnKeyDown(args);
        }
    }
}
```

```csharp
public void GetPositionFromIndex(int index, out int line, out int col)
{
    if (index > Text.Length)
    {
        line = col = -1;
        return;
    }

    line = col = 0;
    bool justFoundEol = false;

    for (int i = 0; i < index; i++)
    {
        if (Text[i] == '\r' || Text[i] == '\n')
        {
            if (!justFoundEol)
            {
                line++;
            }

            col = 0;
            justFoundEol = true;
        }
        else
        {
            col++;
            justFoundEol = false;
        }
    }

    return;
}
```

该类拦截 OnKeyDown 方法以判断是否正在按下 Tab 键。如果是，它会向 Text 对象插入空格，使光标移动到 TabSpaces 属性整数倍的文本列。此计算需要知道光标在当前行上的字符位置。为获取此信息，它使用该类中也定义的 GetPositionFromIndex 方法。该方法是公开的，同时也被 XamlCruncher 用于显示光标的当前位置和当前选区（如果有）。

TabbableTextBox 还定义了另一个属性——该属性不由依赖项属性支持。这就是 IsModified，每当发生 KeyDown 事件时，它都会被设置为 true。

与许多处理文档的程序一样，XamlCruncher 会跟踪文本文件自上次保存以来是否已更改。如果用户发起创建新文件或打开现有文件的操作，且当前文档处于已修改状态，程序会询问用户是否要保存该文档。

通常，此逻辑完全在 TextBox 控件之外进行。程序在加载新文件或保存文件时将 IsModified 标志设置为 true，在收到 TextChanged 事件时设置为 false。但是，当以编程方式设置 TextBox 的 Text 属性时，会触发 TextChanged 事件，因此即使 TextBox 正在被设置为新加载的文件，TextChanged 事件也会 is



触发，IsModified 标志将由 TextChanged 处理程序设置。你可能会认为，在以编程方式设置 Text 属性时设置一个标志，就可以避免在这种情况下设置 IsModified 标志。但是，直到设置 Text 属性的方法将控制权返回给操作系统后，才会调用 TextChanged 处理程序，这使得逻辑相当混乱。在 TextBox 派生类中实现 IsModified 标志有所帮助。

## 应用程序设置和独立存储

许多应用程序在程序调用之间维护用户设置和首选项。Windows 运行时提供了一个应用程序数据存储区域（有时称为“独立存储”），专门供应用程序用于存储此类信息。程序通过 Windows.Storage 命名空间中的 ApplicationData 类访问此存储。

适用于当前应用程序的 ApplicationData 实例可从静态 ApplicationData.Current 方法获得。从该对象中，TemporaryFolder 属性提供适合临时数据的磁盘区域。其他属性——LocalFolder、LocalSettingsFolder、RoamingFolder 和 RoamingSettings——也可用于存储更持久的数据。

LocalSettings 属性让你可以访问一个字典，在其中可以使用名称和值存储程序设置。但我不喜欢使用它。我更喜欢将程序设置存储在一个 XML 文件中，该文件从程序中我通常称为 AppSettings 的类序列化而来。该类实现了 INotifyPropertyChanged，以便可用于数据绑定。它基本上是一个视图模型，或者（在较大的应用程序中）视图模型的一部分。从 AppSettings 序列化的 XML 文件可以存储在 ApplicationData.Current.LocalFolder 目录中，你会发现，该目录映射到计算机主驱动器上的以下位置：

```
/Users/[username]/AppData/Local/Packages/[package family name]/LocalState
```

[username] 是计算机上的用户名，[package family name] 大多是一个唯一标识应用程序的 GUID。对于任何 Visual Studio 应用程序项目，你可以通过打开 Package.appxmanifest 文件并单击“打包”选项卡来找到此名称。

应保存的一个程序选项是编辑和显示区域的方向。如你所记得，SplitContainer 具有名为 Orientation 和 SwapChildren 的两个属性。对于存储用户设置，我想要更特定于此应用程序的内容。TextBox（或者更确切地说，TabbableTextBox）可以位于左侧、顶部、右侧或底部，此枚举封装了这些选项：

```
Project: XamlCruncher | File EditOrientation.cs
namespace XamlCruncher
{
    public enum EditOrientation
    {
        Left, Top, Right, Bottom
    }
}
```

以下是 AppSettings 的前半部分，显示了构成程序设置的所有属性。该类派生自 BindableBase 以实现 INotifyPropertyChanged。所有属性值均由使用程序默认设置初始化的字段支持。请注意，EditOrientation 属性基于 EditOrientation 枚举：

```
Project: XamlCruncher | File: AppSettings.cs
public class AppSettings : XamlCruncher.Common.BindableBase
{
    // Application settings initial values
    EditOrientation editOrientation = EditOrientation.Left;
    Orientation orientation = Orientation.Horizontal;
    bool swapEditAndDisplay = false;
    bool autoParsing = false;
    bool showRuler = false;
    bool showGridLines = false;
    double fontSize = 18;
    int tabSpaces = 8;

    public EditOrientation EditOrientation
    {
        set
        {
            if (SetProperty<EditOrientation>(ref editOrientation, value))
            {
                switch (editOrientation)
                {
                    case EditOrientation.Left:
                        this.Orientation = Orientation.Horizontal;
                        this.SwapEditAndDisplay = false;
                        break;

                    case EditOrientation.Top:
                        this.Orientation = Orientation.Vertical;
                        this.SwapEditAndDisplay = false;
                        break;

                    case EditOrientation.Right:
                        this.Orientation = Orientation.Horizontal;
                        this.SwapEditAndDisplay = true;
                        break;

                    case EditOrientation.Bottom:
                        this.Orientation = Orientation.Vertical;
                        this.SwapEditAndDisplay = true;
                        break;
                }
            }
        }
        get { return editOrientation; }
    }
}
```

```csharp
[XmlIgnore]
public Orientation Orientation
{
    protected set { SetProperty<Orientation>(ref orientation, value); }
    get { return orientation; }
}
```

```csharp
[XmlIgnore]
public bool SwapEditAndDisplay
{
    protected set { SetProperty<bool>(ref swapEditAndDisplay, value); }
    get { return swapEditAndDisplay; }
}
```

```csharp
public bool AutoParsing
{
    set { SetProperty<bool>(ref autoParsing, value); }
    get { return autoParsing; }
}
```

```csharp
public bool ShowRuler
{
    set { SetProperty<bool>(ref showRuler, value); }
    get { return showRuler; }
}
```

```csharp
public bool ShowGridLines
{
    set { SetProperty<bool>(ref showGridLines, value); }
    get { return showGridLines; }
}
```

```csharp
public double FontSize
{
    set { SetProperty<double>(ref fontSize, value); }
    get { return fontSize; }
}
```

```csharp
public int TabSpaces
{
    set { SetProperty<int>(ref tabSpaces, value); }
    get { return tabSpaces; }
}
```

...

除了 EditOrientation，AppSettings 还定义了两个与 SplitContainer 属性更直接对应的其他属性。它们是 Orientation 和 SwapEditAndDisplay。set 访问器是受保护的，并且这些属性仅从 EditOrientation 的 set 访问器设置。这两个属性还标记了 XmlIgnore 特性，指示在将 AppSettings 对象序列化为 XML 时应忽略这些属性。它们实际上不是应用程序设置的一部分，但可以轻松地从应用程序设置派生，并使绑定更容易。

AppSettings 还具有将其实例序列化为 XML 并将其保存为文件，以及将该文件反序列化回 AppSettings 实例的方法。用于加载和保存这些文件的 LoadAsync 和 SaveAsync 方法，顾名思义，是异步的。它们使用 Windows 运行时类（StorageFolder、StorageFile 和 FileIO）与 .NET 类（XmlSerializer、StringReader 和 StringWriter）的组合。

LoadAsync 方法必须是静态的，因为这是创建 AppSettings 实例的唯一方法。一些程序员喜欢使用名为 Current 的静态属性来实现此目的，以确保 AppSettings 是单例——换句话说，就是确保程序中任何地方只存在一个 AppSettings 实例。

```
Project: XamarinCruncher | File: AppSettings.cs (excerpt)
public class AppSettings : XamarinCruncher.Common.BindableBase
{
    const string FILENAME = "applicationsettings.xml";

    ...

    public async static Task<AppSettings> LoadAsync()
    {
        StorageFolder storageFolder = ApplicationData.Current.LocalFolder;
        StorageFile appSettingsFile = null;
        AppSettings appSettings = null;

        try
        {
            appSettingsFile = await storageFolder.GetFileAsync(FILENAME);
        }
        catch (Exception)
        {
            // This happens the first time the program is run
        }

        if (appSettingsFile == null)
        {
            appSettings = new AppSettings();
        }
        else
        {
            string str = await FileIO.ReadTextAsync(appSettingsFile);
            XmlSerializer xmlSerializer = new XmlSerializer(typeof(AppSettings));

            using (StringReader reader = new StringReader(str))
            {
                appSettings = xmlSerializer.Deserialize(reader) as AppSettings;
            }
        }

        return appSettings;
    }

    public async Task SaveAsync()
    {



```
string settingsXml = null;

using (StringWriter stringWriter = new StringWriter())
{
    XmlSerializer xmlSerializer = new XmlSerializer(typeof(AppSettings));
    xmlSerializer.Serialize(stringWriter, this);
    settingsXml = stringWriter.ToString();
}

StorageFolder storageFolder = ApplicationData.Current.LocalFolder;
StorageFile storageFile = null;

try
{
    storageFile = await storageFolder.CreateFileAsync(FILENAME,
        CreationCollisionOption.ReplaceExisting);
}
catch (Exception)
{
    // TODO: This shouldn't happen, but it might
}
await FileIO.WriteTextAsync(storageFile, settingsXml);
}
```

程序首次运行时，AppSettings.LoadAsync 尝试访问设置文件，但该文件不存在。会抛出一个异常，因此该方法只是简单地实例化 AppSettings。该实例将具有所有默认值。

## XamlCruncher 页面

现在已创建足够的部件，让我们开始组装此应用程序。以下是 BlankPage.xaml：

项目：XamlCruncher | 文件：BlankPage.xaml（摘录）

```
<Page ... >
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="*" />
<RowDefinition Height="Auto" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="*" />
<ColumnDefinition Width="Auto" />
</Grid.ColumnDefinitions>
<TextBlock Name="filenameText"
Grid.Row="0"
Grid.Column="0"
Grid.ColumnSpan="2"
FontSize="18"
TextTrimming="WordEllipsis" />
<local:SplitContainer x:Name="splitContainer"
    Orientation="{Binding Orientation}"
    SwapChildren="{Binding SwapEditAndDisplay}"
    MinimumSize="200"
    Grid.Row="1"
    Grid.Column="0"
    Grid.ColumnSpan="2">
    <local:SplitContainer.Child1>
        <local:TabbableTextBox x:Name="editBox"
            AcceptsReturn="True"
            FontSize="{Binding FontSize}"
            TabSpaces="{Binding TabSpaces}"
            TextChanges="{Binding TextChanges}"
            TextChanged="OnEditTextChanged"
            SelectionChanged="OnEditBoxSelectionChanged"/>
    </local:SplitContainer.Child1>
    <local:SplitContainer.Child2>
        <local:RulerContainer x:Name="resultContainer"
            ShowRuler="{Binding ShowRuler}"
            ShowGridLines="{Binding ShowGridLines}" />
    </local:SplitContainer.Child2>
</local:SplitContainer>
<TextBlock Name="statusText"
    Text="OK"
    Grid.Row="2"
    Grid.Column="0"
    FontSize="18"
    TextWrapping="Wrap" />
<TextBlock Name="lineInfoText"
    Grid.Row="2"
    Grid.Column="1"
    FontSize="18" />
</Grid>
```

```
<Page.BottomAppBar>
    <AppBar Padding="0 10">
        <Grid>
            <StackPanel Orientation="Horizontal" HorizontalAlignment="Left">
                <Button Style="{StaticResource RefreshAppBarButtonStyle}"
                    Click="OnRefreshAppBarButtonClick" />
                <Button Style="{StaticResource AppBarButtonStyle}"
                    Content="&#xE15E;"
                    AutomationProperties.Name="Options"
                    Click="OnOptionsAppBarButtonClick" />
            </StackPanel>
            <StackPanel Orientation="Horizontal" HorizontalAlignment="Right">
                <Button Style="{StaticResource AppBarButtonStyle}"
                    Content="&#xE184;"
                    AutomationProperties.Name="Open"
                    Click="OnOpenAppBarButtonClick" />
                <Button Style="{StaticResource SaveAppBarButtonStyle}"
                    AutomationProperties.Name="Save As"
                    Click="OnSaveAsAppBarButtonClick" />
                <Button Style="{StaticResource AppBarButtonStyle}"
                    Content="&#xE159;"
                    AutomationProperties.Name="Save"
                    Click="OnSaveAppBarButtonClick" />
                <Button Style="{StaticResource AddAppBarButtonStyle}"
                    Click="OnAddAppBarButtonClick" />
            </StackPanel>
        </Grid>
    </AppBar>
</Page.BottomAppBar>
</Page>
```

主 Grid 包含三行：

- 用于加载的文件名（名为 "filenameText" 的 TextBlock），
- SplitContainer，
- 以及底部的状态栏。

状态栏由两个名为 "statusText"（用于指示可能的 XAML 解析错误）和 "lineColText"（用于 TabbableTextBox 的行和列）的 TextBlock 元素组成。Grid 进一步划分为两列，以容纳该状态栏的两个组件。

页面的大部分由 SplitContainer 占据，你会发现它包含绑定到 AppSettings 的 Orientation 和 SwapEditAndDisplay 属性。SplitContainer 包含一个 TabbableTextBox（绑定到 AppSettings 的 FontSize 和 TabSpaces 属性）和一个 RulerContainer（绑定到 ShowRuler 和 ShowGridLines）。所有这些绑定强烈表明 BlankPage 的 DataContext 设置为 AppSettings 的一个实例。

XAML 文件底部包含应用程序栏的 Button 定义。

如你所料，代码隐藏文件是项目中最长的文件，但我将以多个模块化部分来讨论它，以免讨论过于令人难以承受。以下是构造函数、Loaded 处理程序和一些简单方法：

项目：XamlCruncher | 文件：BlankPage.xaml.cs（摘录）

```
public sealed partial class BlankPage : Page
{
	...
	AppSettings appSettings;
```

```
StorageFile loadedStorageFile;
public BlankPage()
{
    this.InitializeComponent();
    --
    // Why aren't these set in the generated C# files?
    editBox = splitContainer.Child1 as TabbableTextBox;
    resultContainer = splitContainer.Child2 as RulerContainer;
    --
    // Set a fixed-pitch font for the TextBox
    Language language = new Language();
    LanguageFontGroup languageFontGroup = new LanguageFontGroup(language.LanguageTag);
    LanguageFont languageFont = languageFontGroup.FixedWidthTextFont;
    editBox.Font.Family = new FontFamily(languageFont.FontFamily);
    Loaded += OnLoaded;
}
```

```
async void OnLoaded(object sender, RoutedEventArgs args)
{
    // Load AppSettings and set to DataContext
    appSettings = await AppSettings.LoadAsync();
    this.DataContext = appSettings;
    --
    // Other initialization
    await SetDefaultXamlFile();
    ParseText();
    editBox.Focus(FocusState.Keyboard);
    DisplayLineAndColumn();
}
```

```
async Task SetDefaultXamlFile()
{
    editBox.Text =
        "<Page xmlns=\"http://schemas.microsoft.com/winfx/2006/xaml/presentation\"\r\n" +
        "       xmlns:x=\"http://schemas.microsoft.com/winfx/2006/xaml\"\r\n" +
        "       <TextBlock Text=\"Hello, Windows 8!\" \r\n" +
        "       FontSize=\"48\" />\r\n\r\n" +
        "</Page>";
    editBox.IsModified = false;
    loadedStorageFile = null;
    filenameText.Text = "";
}
```

```
void OnEditBoxSelectionChanged(object sender, RoutedEventArgs args)
{
    DisplayLineAndColumn();
}
```

```
void DisplayLineAndColumn()
{
    int line, col;
    editBox.GetPositionFromIndex(editBox.SelectionStart, out line, out col);
    LineColText.Text = String.Format("Line {0} Col {1}", line + 1, col + 1);

    if (editBox.SelectionLength > 0)
    {
        editBox.GetPositionFromIndex(editBox.SelectionStart + editBox.SelectionLength - 1,
            out line, out col);
        LineColText.Text += String.Format(" - Line {0} Col {1}", line + 1, col + 1);
    }
}
```

构造函数首先修复了一个涉及 editBox 和 resultContainer 字段的小错误。XAML 解析器在编译期间肯定会创建这些字段，但在运行时它们不会由 InitializeComponent 调用设置。

构造函数的其余部分根据 LanguageFontGroup 类中可用的预定义字体，在 TabbableTextBox 中设置等宽字体。这显然是从 Windows Runtime 获取实际字体系列名称的唯一方法。

其余的初始化发生在 Loaded 事件处理程序中，因为它需要调用 AppSettings.LoadAsync 异步方法，而异步方法不能在构造函数中调用。页面的 DataContext 设置为 AppSettings 实例，你可能已经从 BlankPage.xaml 文件中的数据绑定中预料到了这一点。

OnLoaded 方法首先在 TabbableTextBox 中设置一段默认的 XAML，并调用 ParseText 来解析它。（你很快就会看到它是如何工作的。）TabbableTextBox 获得键盘输入焦点，OnLoaded 最后显示初始行和列，此后每当 TextBox 选择更改时都会更新。

你可能会好奇，为什么 SetDefaultXamlFile 被定义为 async 并返回 Task，而它实际上并不包含任何异步代码。你将在后面看到，此方法被用作文件 I/O 逻辑中另一个方法的参数，这就是我不得不这样奇怪定义它的唯一原因。编译器会生成一条警告消息，因为它不包含任何 await 逻辑。

## 解析 XAML

XamlCruncher 的主要工作是将一段 XAML 传递给 XmlReader.Load 并获取一个对象。AppSettings 类中名为 AutoParsing 的属性允许在每次按键时发生这种情况，或者它会等待直到你按下应用程序栏上的 Refresh 按钮。

如果 XmlReader.Load 遇到错误，它会引发异常，程序随后会在页面底部的状态栏中以红色显示该错误，并还会给 TabbableTextBox 中的文本着色。





```
Project: XamlCruncher | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    Brush textBlockBrush, textBoxBrush, errorBrush;

    public BlankPage()
    {
    — // Set brushes
    textBlockBrush = Resources["ApplicationTextBrush"] as SolidColorBrush;
    textBoxBrush = Resources["TextBoxTextBrush"] as SolidColorBrush;
    errorBrush = new SolidColorBrush(Colors.Red);
    }
    —
    void OnRefreshAppBarButtonClick(object sender, RoutedEventArgs args)
    {
    ParseText();
    this.BottomAppBar.IsOpen = false;
    }
    —
    void OnEditBoxTextChanged(object sender, RoutedEventArgs e)
    {
    if (appSettings.AutoParsing)
    ParseText();
    }
    void ParseText()
    {
    object result = null;
    try
    {
    result = XamlReader.Load(editBox.Text);
    }
    catch (Exception exc)
    {
    SetErrorText(exc.Message);
    return;
    }
    if (result == null)
    {
    SetErrorText("Null result");
    }
    else if ((result is UIElement))
    {
    SetErrorText("Result is " + result.GetType().Name);
    }
    else
{
    resultContainer.Child = result as UIElement;
    SetOkText();
    return;
}
```

```
void SetErrorText(string text)
{
    SetStatusText(text, errorBrush, errorBrush);
}
```

```
void SetOkText()
{
    SetStatusText("OK", textBlockBrush, textBoxBrush);
}
```

```
void SetStatusText(string text, Brush statusBrush, Brush editBrush)
{
    statusText.Text = text;
    statusText.Foreground = statusBrush;
    editBox.Foreground = editBrush;
}
```

一段 XAML 可能成功通过 XamlReader.Load 加载且没有错误，但随后会引发异常。这种情况尤其发生在涉及 XAML 动画时，因为动画直到可视化树加载后才会启动。

唯一真正的解决方案是为 Application 对象定义的 UnhandledException 事件安装处理程序，这在 Loaded 处理程序的结尾处完成：

```
Project: XamlCruncher | File: BlankPage.xaml.cs (exception)
async void OnLoaded(object sender, RoutedEventArgs args)
{
    ...
    Application.Current.UnhandledException += (excSender, excArgs) =>
    {
        SetErrorText(excArgs.Message);
        excArgs.Handled = true;
    };
}
```

像这样做的问题是，你希望确保程序不会出现其他不是由错误 XAML 导致的未处理异常。

另外，当 Visual Studio 在调试器中运行程序时，它想要捕获未处理的异常以便向你报告。使用“调试”菜单中的“异常”对话框来指示你希望 Visual Studio 拦截哪些异常，哪些应留给程序处理。

## XAML 文件的输入与输出

每当我涉及加载和保存文档的代码时，总觉得会比实际情况更简单。基本问题如下。每当出现“新建”或“打开”命令时，你需要检查当前文档是否已修改但未保存。如果是这种情况，应显示一个消息框，询问用户是否要保存文件。选项有“保存”、“不保存”和“取消”。

简单的答案是“取消”。程序不需要再做任何其他事情。如果用户选择“不保存”选项，可以放弃当前文档，并继续执行“新建”或“打开”命令。

如果用户回答“保存”，则需要在现有文件名下保存现有文档。但如果文档不是从磁盘文件加载或之前未保存过，该文件名可能不存在。此时，需要显示“另存为”对话框。但用户也可以从该对话框中选择“取消”，那么“新建”或“打开”操作将结束。否则，先保存现有文件。

首先来看保存文档所涉及的方法。应用程序按钮有“保存”和“另存为”按钮，但如果文档没有文件名，“保存”按钮需要调用“另存为”对话框：

```
Project: XamlCruncher | File: BlankPage.xaml.cs (excerpt)
async void OnSaveAsAppBarButtonClick(object sender, RoutedEventArgs args)
{
    StorageFile storageFile = await GetFileFromSavePicker();

    if (storageFile == null)
        return;

    await SaveXamlToFile(storageFile);
}
```

```
async void OnSaveAppBarButtonClick(object sender, RoutedEventArgs args)
{
    Button button = sender as Button;
    button.IsEnabled = false;

    if (loadedStorageFile != null)
    {
        await SaveXamlToFile(loadedStorageFile);
    }
    else
    {
        StorageFile storageFile = await GetFileFromSavePicker();

        if (storageFile != null)
        {
            await SaveXamlToFile(storageFile);
        }
    }
}
button.IsEnabled = true;
}
```

```
async Task<StorageFile> GetFileFromSavePicker()
{
    FileSavePicker picker = new FileSavePicker();
    picker.DefaultFileExtension = ".xaml";
    picker.FileTypeChoices.Add("XAML", new List<string> { ".xaml" });
    picker.SuggestedSaveFile = loadedStorageFile;
    return await picker.PickSaveFileAsync();
}
```

```
async Task SaveXamlToFile(StorageFile storageFile)
{
    loadedStorageFile = storageFile;
    string exception = null;

    try
    {
        await FileIO.WriteTextAsync(storageFile, editBox.Text);
    }
    catch (Exception exc)
    {
        exception = exc.Message;
    }

    if (exception != null)
    {
        string message = String.Format("Could not save file {0}: {1}",
            storageFile.Name, exception);
        MessageDialog msgdlg = new MessageDialog(message, "XAML Cruncher");
        await msgdlg.ShowAsync();
    }
    else
    {
        editBox.IsModified = false;
        filenameText.Text = storageFile.Path;
    }
}
```

对于“保存”按钮，处理程序会禁用该按钮，并在完成后重新启用它。我担心在文件保存期间按钮可能会被重新按下，而且如果第一次保存未完成时处理程序尝试再次保存，甚至可能出现重入问题。当然，有必要进一步研究此问题如何发生。

在最后一个方法中，FileIO.WriteTextAsync 调用位于 try 块中。如果在保存文件时发生异常，程序希望使用消息对话框通知用户。但是，ShowAsync 等异步方法不能在 catch 块中调用，因此异常仅被保存以供之后检查。

对于“添加”和“打开”操作，XamlCruncher 需要检查文件是否已修改。如果是，必须显示一个消息框来通知用户并请求进一步指示。这发生在一个名为 CheckIfOkToTrashFile 的方法中。由于此方法同时适用于“添加”和“打开”按钮，我为该方法提供了一个名为 commandAction 的参数，类型为 Func<Task>，这是一个委托，表示一个无参数并返回 Task 的方法。Open 事件的 Click 处理程序将 LoadFileFromOpenPicker 方法作为该参数传递，而“添加”按钮的处理程序使用前述的 SetDefaultXamlFile。

```
```csharp
Project: XamlCruncher | File: BlankPage.xaml.cs (excerpt)

async void OnAddAppBarButtonClick(object sender, RoutedEventArgs args)
{
    Button button = sender as Button;
    button.IsEnabled = false;
    await CheckIfOkToTrashFile(SetDefaultXamlFile);
    button.IsEnabled = true;
    this.BottomAppBar.IsOpen = false;
}
```
```

```
```csharp
async void OnOpenAppBarButtonClick(object sender, RoutedEventArgs args)
{
    Button button = sender as Button;
    button.IsEnabled = false;
    await CheckIfOkToTrashFile(LoadFileFromOpenPicker);
    button.IsEnabled = true;
    this.BottomAppBar.IsOpen = false;
}
```
```

```
```csharp
async Task CheckIfOkToTrashFile(Func<Task> commandAction)
{
    if (!editBox.IsModified)
    {
        await commandAction();
        return;
    }

    string message =
        String.Format("Do you want to save changes to {0}?",
        loadedStorageFile == null ? "(untitled)" : loadedStorageFile.Name);

    MessageDialog msgdlg = new MessageDialog(message, "XAML Cruncher");
    msgdlg.Commands.Add(new UICommand("Save", null, "save"));
    msgdlg.Commands.Add(new UICommand("Don't Save", null, "dont"));
    msgdlg.Commands.Add(new UICommand("Cancel", null, "cancel"));
    msgdlg.DefaultCommandIndex = 0;
    msgdlg.CancelCommandIndex = 2;

    IUICommand command = await msgdlg.ShowAsync();

    if ((string)command.Id == "cancel")
    {
        return;
    }

    if ((string)command.Id == "dont")
    {
        await commandAction();
        return;
    }
```
```




```
}
if (loadedStorageFile == null)
{
    StorageFile storageFile = await GetFileFromSavePicker();

    if (storageFile == null)
    {
        return;
    }
    loadedStorageFile = storageFile;
}

await SaveXamlToFile(loadedStorageFile);
await commandAction();
}

async Task LoadFileFromOpenPicker()
{
    FileOpenPicker picker = new FileOpenPicker();
    picker.FileTypeFilter.Add(".xaml");
    StorageFile storageFile = await picker.PickSingleFileAsync();

    if (storageFile != null)
    {
        string exception = null;

        try
        {
            editBox.Text = await FileIO.ReadTextAsync(storageFile);
        }
        catch (Exception exc)
        {
            exception = exc.Message;
        }

        if (exception != null)
        {
            string message = String.Format("Could not load file {0}: {1}",
                storageFile.Name, exception);
            MessageDialog msgDlg = new MessageDialog(message, "XAML Cruncher");
            await msgDlg.ShowAsync();
        }
        else
        {
            editBox.IsModified = false;
            loadedStorageFile = storageFile;
            filenameText.Text = loadedStorageFile.Path;
        }
    }
}
```

CheckIfOkToTrashFile 方法还演示了如何向 MessageDialog 添加其他命令。默认情况下，唯一的按钮标记为 Close。

## 设置对话框

当用户单击 Options 按钮时，处理程序会实例化一个名为 `SettingsDialog` 的 `UserControl` 派生类，并将其设为 `Popup` 的子项。这些选项中包括显示方向。你可能还记得，我为四种可能性定义了一个 `EditOrientation` 枚举。因此，该项目还包含一个 `EditOrientationRadioButton`，用于将四个值之一存储为自定义标签：

```
Project: XamarinCrunch | File: EditOrientationRadioButton.cs
using Windows.UI.Xaml.Controls;
namespace XamarinCruncher
{
    public class EditOrientationRadioButton : RadioButton
    {
        public EditOrientation EditOrientationTag { set; get; }
    }
}
```

SettingsDialog.xaml 文件在 `StackPanel` 中排列所有控件：

```
<UserControl ... >
<Style x:Key="DialogCaptionTextStyle"
    TargetType="TextBlock"
    BasedOn="{StaticResource CaptionTextStyle}">
    <Setter Property="FontSize" Value="14.67" />
    <Setter Property="FontWeight" Value="SemiLight" />
    <Setter Property="Margin" Value="7 0 0 0" />
</Style>
</UserControl.Resources>
<Border Background="{StaticResource ApplicationPageBackgroundBrush}"
    BorderBrush="{StaticResource ApplicationTextBrush}"
    BorderThickness="1">
    <StackPanel Margin="24">
        <TextBlock Text="XamarinCruncher settings"
            Style="{StaticResource SubheaderTextStyle}"
            Margin="0 0 0 12" />
        <!-- Auto parsing -->
        <ToggleSwitch Header="Automatic parsing"
            IsOn="{Binding AutoParsing, Mode=TwoWay}" />
        <!-- Orientation -->
        <TextBlock Text="Orientation"
            Style="{StaticResource DialogCaptionTextStyle}" />
        <Grid Name="OrientationRadioButtonGrid"
            Margin="7 0 0 0">
            <Grid.RowDefinitions>
                <RowDefinition Height="Auto" />
                <RowDefinition Height="Auto" />
            </Grid.RowDefinitions>
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="Auto" />
                <ColumnDefinition Width="Auto" />
            </Grid.ColumnDefinitions>
            <Grid.Resources>
                <Style TargetType="Border">
                    <Setter Property="BorderBrush"
                        Value="{StaticResource ApplicationTextBrush}" />
                    <Setter Property="BorderThickness" Value="1" />
                    <Setter Property="Padding" Value="3" />
                </Style>
                <Style TargetType="TextBlock">
                    <Setter Property="TextAlignment" Value="Center" />
                </Style>
                <Style TargetType="local:EditOrientationRadioButton">
                    <Setter Property="Margin" Value="0 6 12 6" />
                </Style>
            </Grid.Resources>
            <local:EditOrientationRadioButton Grid.Row="0" Grid.Column="0"
                EditOrientationTag="Left"
                Checked="OnOrientationRadioButtonChecked">
                <StackPanel Orientation="Horizontal">
                    <Border>
                        <TextBlock Text="edit" />
                    </Border>
                    <Border>
                        <TextBlock Text="display" />
                    </Border>
                </StackPanel>
            </local:EditOrientationRadioButton>
            <local:EditOrientationRadioButton Grid.Row="0" Grid.Column="1"
                EditOrientationTag="Bottom"
                Checked="OnOrientationRadioButtonChecked">
                <StackPanel>
                    <Border>
                        <TextBlock Text="display" />
                    </Border>
                    <Border>
                        <TextBlock Text="edit" />
                    </Border>
                </StackPanel>
            </local:EditOrientationRadioButton>
            <local:EditOrientationRadioButton Grid.Row="1" Grid.Column="0"
                EditOrientationTag="Top"
                Checked="OnOrientationRadioButtonChecked">
                <StackPanel Orientation="Horizontal">
                    <Border>
                        <TextBlock Text="edit" />
                    </Border>
                    <Border>
                        <TextBlock Text="display" />
                    </Border>
                </StackPanel>
            </local:EditOrientationRadioButton>
            <local:EditOrientationRadioButton Grid.Row="1" Grid.Column="1"
                EditOrientationTag="Right"
                Checked="OnOrientationRadioButtonChecked">
                <StackPanel Orientation="Horizontal">
                    <Border>
                        <TextBlock Text="display" />
                    </Border>
                    <Border>
                        <TextBlock Text="edit" />
                    </Border>
                </StackPanel>
            </local:EditOrientationRadioButton>
        </Grid>
        <!-- Ruler -->
        <ToggleSwitch Header="Ruler"
            OnContent="Show"
            OffContent="Hide"
            IsOn="{Binding ShowRuler, Mode=TwoWay}" />
        <!-- Grid lines -->
        <ToggleSwitch Header="Grid lines"
            OnContent="Show"
            OffContent="Hide"
            IsOn="{Binding ShowGridLines, Mode=TwoWay}" />
        <!-- Font size -->
        <TextBlock Text="Font size"
            Style="{StaticResource DialogCaptionTextStyle}" />
        <Slider Value="{Binding FontSize, Mode=TwoWay}"
            Minimum="10"
            Maximum="48"
            Margin="7 0 0 0" />
        <!-- Tab spaces -->
        <TextBlock Text="Tab spaces"
            Style="{StaticResource DialogCaptionTextStyle}" />
        <Slider Value="{Binding TabSpaces, Mode=TwoWay}"
            Minimum="1"
            Maximum="12"
            Margin="7 0 0 0" />
    </StackPanel>
</Border>
</UserControl>
```

所有这些双向绑定强烈表明 DataContext 设置为 AppSettings 的一个实例，就像 BlankPage 一样。实际上是同一个 AppSettings 实例，这意味着对话框中的任何更改都会自动应用到程序中。

这意味着你不能在对话框中做一堆更改然后点击 Cancel。没有 Cancel 按钮。为了补偿，对话框有一个 Defaults 按钮可能有意义，它可以将所有内容恢复到出厂新状态。

XAML 文件的很大一部分用于这四个 EditOrientationRadioButton 控件。每个控件的内容都是一个带有两个带边框 TextBlock 元素的 StackPanel，用于创建一个小图形，类似于你在早期屏幕截图中看到的四个布局选项（即“Controls for XamlCruncher”部分中的第三个屏幕截图）。

对话框包含三个 ToggleSwitch 实例。默认情况下，OnContent 和 OffContent 属性设置为文本字符串 "On" 和 "Off"，但我认为 "Show" 和 "Hide" 对于尺子和网格显示更合适。

ToggleSwitch 还有一个 Header 属性，用于在开关上方显示文本。在刚才提到的屏幕截图中，“Automatic parsing”、“Ruler”和“Grid lines”标签均由 ToggleSwitch 显示。我认为这些标签看起来不错，因此努力使用标记为“DialogCaptionTextStyle”的 Style 来复制字体和位置。

使用 Slider 来设置字体大小，这似乎合理，但我也想到使用 Slider 来设置制表符空格数，我承认这完全不合理。尽管 AppSettings 类将 TabSpaces 属性定义为整数，但与 Slider 的 Value 属性的绑定却很容易工作，Slider 证明是更改该属性的一种便捷方式。

代码隐藏文件剩下的唯一工作就是管理 RadioButton 控件：

```
Project: XamlCruncher | File: SettingsDialog.xaml.cs
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
namespace XamlCruncher
{
    public sealed partial class SettingsDialog : UserControl
    {
        public SettingsDialog()
        {
            this.InitializeComponent();
            Loaded += OnLoaded;
        }
    }

    // Initialize RadioButton for edit orientation
    void OnLoaded(object sender, RoutedEventArgs args)
```


```csharp
{
    AppSettings appSettings = DataContext as AppSettings;

    if (appSettings != null)
    {
        foreach (UIElement child in orientationRadioButtonGrid.Children)
        {
            EditOrientationRadioButton radiobutton = child as EditOrientationRadioButton;
            radiobutton.IsChecked =
                appSettings.EditOrientation == radioButton.EditOrientationTag;
        }
    }

    // Set EditOrientation based on checked RadioButton
    void OnOrientationRadioButtonChecked(object sender, RoutedEventArgs args)
    {
        AppSettings appSettings = DataContext as AppSettings;
        EditOrientationRadioButton radiobutton = sender as EditOrientationRadioButton;

        if (appSettings != null)
            appSettings.EditOrientation = radioButton.EditOrientationTag;
    }
}
```

对话框的显示与 MetroPad 程序非常相似：

项目：XamlCruncher | 文件：BlankPage.xaml.cs（节选）

```csharp
public sealed partial class BlankPage : Page
{
    ...

    void OnOptionsAppBarButtonClick(object sender, RoutedEventArgs args)
    {
        SettingsDialog settingsDialog = new SettingsDialog();
        settingsDialog.DataContext = appSettings;

        Popup popup = new Popup
        {
            Child = settingsDialog,
            IsLightDismissEnabled = true
        };

        settingsDialog.SizeChanged += (dialogSender, dialogArgs) =>
        {
            popup.VerticalOffset = this.ActualHeight - settingsDialog.ActualHeight
                - this.BottomAppBar.ActualHeight - 24;
            popup.HorizontalOffset = 24;
        };

        popup.Closed += OnPopupClose;
        popup.IsOpen = true;
    }
}
```

```csharp
async void OnPopupClose(object sender, object args)
{
    try
    {
        await appSettings.SaveAsync();
    }
    catch (Exception exc)
    {
    }
    this.BottomAppBar.IsOpen = false;
    ...
}
```

Popup 的 Closed 事件处理程序会保存更新后的设置。

如果 XamlCruncher 在 SettingsDialog 仍然显示时终止（无论是正常还是意外终止），会发生什么情况？嗯，用户对设置所做的任何更改都不会被保存。已修改的文档也是如此，这可能是一个更大的损失。

待办事项中的一项重要工作是处理 App 对象的 Suspending 事件。此事件指示 Windows 8 何时正在挂起应用程序，也指示应用程序即将终止。我现在的想法是，程序应将任何已编辑的文档保存在 LocalFolder 区域中，然后在程序下次启动时检查该文档是否存在。一种理念认为，即使应用程序被终止并重新启动，也应该给人一种连续体验的感觉。

## 超越 Windows 运行时

我之前提到过，在 XamlCruncher 中可以输入的 XAML 存在一些限制。元素不能设置事件，因为事件需要事件处理程序，而事件处理程序必须在代码中实现。XAML 也不能包含对外部类或程序集的引用。

但是，解析后的 XAML 在 XamlCruncher 进程中运行，这意味着它可以访问 XamlCruncher 可访问的任何类，包括我为该程序创建的自定义类。下面是一段包含 local 命名空间声明的 XAML。这使得它可以使用 SplitContainer 并嵌套两个其实例：

```xml
<Page xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
          xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
          xmlns:local="using:XamlCruncher"
          xmlns:localSplitters="local:Splitters"
          local:SplitContainer.Orientation="Vertical">
        <local:SplitContainer.Children>
            <localSplitters:HorizontalSplitter>
                <localSplitter:HorizontalSplitter.Children>
                    <localSplitter:Splitter.Children>
                        <Image Source="http://www.charlespetzold.com/pdnet/Petzold OldPhoto.jpg" />
                    </localSplitter:Splitter.Children>
                </localSplitter:HorizontalSplitter.Children>
            </localSplitters:HorizontalSplitter>
            <localSplitters:HorizontalSplitter>
                <localSplitter:HorizontalSplitter.Children>
                    <localSplitter:Splitter.Children>
                        ...
                    </localSplitter:Splitter.Children>
                </localSplitter:HorizontalSplitter.Children>
            </localSplitters:HorizontalSplitter>
        </local:SplitContainer.Children>
</Page>
```

![](img/9d61d99743d35bdf4f16b955a5508be2_291_0.png)

> > 很久以前，我习惯早点上床睡觉，有时……
> > 我吹灭了
> > 蜡烛，我的眼睛会
> > 合得那么快，以至于我
> > 甚至来不及
> > 说“我要
> > 睡了。”而我
> > 一个小时后
> > 才想到是时候
> > 去睡觉；我会
> > 醒来；我会
> > 拿起那本书
> > 我以为自己刚读过，我以为自己刚
> > 读完，我的眼睛
> > 在书页上合上了
> > 而我还在
> > 灯光下；我
> > 关掉了灯，
> > 在我
> > 睡着的时候，或者我
> > 一直在做的事情。

这段 XAML 包含在本章的可下载代码中，之前屏幕截图中使用的 XAML 也是如此。

这很有趣，因为这意味着 XamlCruncher 确实可以超越 Windows 运行时，让你尝试自定义类。

更多内容即将推出。

## 作者简介

![](img/9d61d99743d35bdf4f16b955a5508be2_292_0.png)

Charles Petzold 27 年前便开始使用 Windows 1 的测试版为 Windows 编程。他撰写了杂志上发表的第一批关于 Windows 编程的文章，并撰写了该主题的第一批书籍之一《Programming Windows》，该书最初出版于 1988 年。在过去十年中，他撰写了七本关于 .NET 编程的书籍，包括最近的《Programming Windows Phone 7》（Microsoft Press, 2010），目前他还为 MSDN Magazine 撰写关于面向触摸的用户界面的专栏。Petzold 的书还包括《Code: The Hidden Language of Computer Hardware and Software》（Microsoft Press, 1999），这是对数字技术的独特探索，以及《The Annotated Turing: A Guided Tour through Alan Turing’s Historic Paper on Computability and the Turing Machine》（Wiley, 2008）。他的网站是 www.charlespetzold.com。

## 你对这本书有什么看法？

我们希望听取您的意见！
如要参与简短的在线调查，请访问：

microsoft.com/learning/booksurvey

告诉我们这本书在多大程度上满足您的需求——哪些方面有效，我们还可以做得更好。您的反馈将帮助我们不断改进我们的图书和学习资源，以造福于您。

感谢您宝贵的意见！

![](img/9d61d99743d35bdf4f16b955a5508be2_293_0.png)

