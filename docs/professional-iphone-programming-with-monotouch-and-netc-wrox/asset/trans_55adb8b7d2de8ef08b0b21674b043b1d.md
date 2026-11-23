

由于许多书籍的标题相似，您可能会发现按ISBN搜索最为简便；本书的ISBN是978-0-470-63782-1。

下载代码后，只需使用您喜欢的压缩工具将其解压缩。或者，您可以访问Wrox主要代码下载页面www.wrox.com/dynamic/books/download.aspx，查看本书及其他所有Wrox图书的可用代码。

## ERRATA

我们会尽一切努力确保文本和代码中没有错误。然而，没有人是完美的，错误确实会发生。如果您在我们的某本书中发现错误，例如拼写错误或有故障的代码片段，我们将不胜感激您的反馈。通过提交勘误，您可能会为其他读者节省数小时的沮丧，同时，您也将帮助我们提供更高质量的信息。

要查找本书的勘误页面，请访问www.wrox.com，使用搜索框或书籍列表之一查找书名。然后，在书籍详情页面，单击“Book Errata”链接。在此页面上，您可以查看已提交并由Wrox编辑发布的本书的所有勘误。包含每本书勘误链接的完整书籍列表也可在www.wrox.com/misc-pages/booklist.shtml上查看。

如果您在Book Errata页面上未发现“您”的错误，请访问www.wrox.com/contact/techsupport.shtml并填写表格，将您发现的错误发送给我们。我们将检查信息，如果合适，会在书籍勘误页面发布消息，并在书籍后续版本中修复问题。

## P2P.WROX.COM

如需与作者和同行讨论，请加入p2p.wrox.com上的P2P论坛。论坛是一个基于Web的系统，用于您发布与Wrox图书及相关技术相关的消息，并与其他读者和技术用户互动。论坛提供订阅功能，可在论坛有新帖子时，向您发送您选择的感兴趣主题的电子邮件。Wrox作者、编辑、其他行业专家以及您的同行读者都出现在这些论坛上。

在http://p2p.wrox.com上，您会发现许多不同的论坛，它们不仅能在您阅读本书时提供帮助，还能在您开发自己的应用程序时提供帮助。要加入论坛，只需按照以下步骤操作：

- 1. 访问p2p.wrox.com并单击“Register”链接。
- 2. 阅读使用条款并单击“Agree”。
- 3. 填写加入所需的信息，以及您希望提供的任何可选信息，然后单击“Submit”。
- 4. 您将收到一封电子邮件，其中包含有关如何验证您的帐户并完成加入流程的信息。

> 您可以在不加入P2P的情况下阅读论坛中的消息，但若要发布自己的消息，则必须加入。

加入后，您可以发布新消息并回复其他用户发布的消息。您可以随时在Web上阅读消息。如果您希望将特定论坛的新消息通过电子邮件发送给您，请在论坛列表中单击论坛名称旁的“Subscribe to this Forum”图标。

有关如何使用Wrox P2P的更多信息，请务必阅读P2P常见问题解答，以了解论坛软件的工作原理，以及许多特定于P2P和Wrox图书的常见问题。要阅读常见问题解答，请单击任何P2P页面上的“FAQ”链接。

## Introduction to iPhone Development with MonoTouch for C# Developers

### WHAT'S IN THIS CHAPTER?

- iPhone的历史及其市场占有率
- Mono的简史及其与.NET Framework的关系
- MonoTouch如何向.NET开发者开放iPhone
- MonoTouch为何对开发者如此有吸引力

过去几年，智能手机的使用呈现出惊人的增长，USA Today最近报道了智能手机如何成为人们生活中不可或缺的一部分。

虽然运行32位x86或64位x64处理器的Windows计算机主导了桌面计算机市场，而.NET Framework是Windows平台的主导开发环境，但没有单一供应商或平台主导移动设备市场；基于Symbian、Research in Motion（Blackberry）、Windows Mobile、Android和其他平台的设备均可获得。此外，设备可能运行相同的操作系统，并以不同的外形规格呈现给用户。市场的这种分化对开发者来说是个问题——他们如何将自己已熟知的开发框架或工具，应用到拥有庞大且不断增长市场份额的设备上呢？

本章探讨了最大规模的开发者群体如何针对市场占有率最高的智能手机进行开发，以及智能手机的市场份额增长速度快于任何其他设备。

### PRODUCT COMPARISON

本节简要介绍了.NET Framework、Mono和MonoTouch——这三款产品使最大规模的开发者群体能够针对iPhone（当前市场上最令人兴奋的移动平台）进行开发。

### .NET Framework

20世纪90年代末，Microsoft开始开发.NET Framework。该框架的第一个版本于2002年发布。Microsoft随后推出了后续版本的.NET Framework，并最近推出了.NET Framework 4。.NET Framework有多种版本，包括32位版本、64位版本、适用于XBOX游戏平台的版本，以及适用于Microsoft移动设备的版本（称为Compact Framework (CF)）。关于.NET Framework的几个事实：

- Microsoft随框架发布了一款开发工具Visual Studio .NET。该工具是.NET的集成开发环境。
- 它基于一个虚拟机，用于执行为该框架编写的软件。这个虚拟机环境称为公共语言运行库(CLR)，负责安全性、内存管理、程序执行和异常处理。
- 用.NET Framework编写的应用程序最初会从源代码（如Visual Basic或C#）编译为一种中间语言（称为MSIL）。初始编译是通过调用特定于语言的命令行编译器、Visual Studio或其他某些生成工具来执行的。通常在应用程序执行时会进行第二组编译。第二次编译将中间语言编译为可在操作系统上运行的可执行代码。第二次编译称为即时编译。
- 它与语言无关，框架提供了多种语言。在Visual Studio中，Microsoft已提供包括Visual Basic、F#、C++和C#在内的多种语言。
- 它有一系列库，可在各种语言中提供一致的功能。这些库称为基类库。
- Microsoft已将.NET Framework的各个部分提交给各种标准组织。其中包括C#语言、公共语言基础结构、公共类型系统(CTS)、公共语言规范(CLS)和虚拟执行系统(VES)。
- 它是目前任何开发框架中开发者数量最多的。因此，比任何其他开发框架都有更多的开发者熟悉.NET Framework。
- .NET Framework的一个缺点是它不适用于非Microsoft平台。

### Mono

Mono是一个开源项目，为非Windows操作系统提供C#编译器和公共语言运行库。Mono目前根据GPL版本2、LGPL版本2、MIT以及双重许可证授权。Mono运行在Mac、Linux、BSD和其他操作系统上。

Mono于2001年正式宣布，是Miguel de Icaza的心血之作。Mono 1.0版于2004年发布，目前Mono处于2.6版。Mono继续由Miguel de Icaza领导，并在Novell的总体领导和支持下进行。

尽管人们希望匹配.NET Framework的功能，但由于Microsoft拥有更多资源并在开发这些功能方面占据先机，这并非可能。同时，Mono项目提供了与大量.NET Framework功能相当的IDE。

与Mono一起，还有一个名为MonoDevelop的开源IDE，它最初是SharpDevelop IDE的移植版。MonoDevelop最初是一个旨在在Linux上实现Mono开发的项目，但随着MonoDevelop 2.2的发布，使用Mono进行开发的功能已扩展到Mac、Windows以及其他几个非Linux UNIX平台。

尽管.NET Framework非常流行，但有两个问题使其不适合在iPhone上运行：

- 在某种程度上，Apple和Microsoft是竞争对手，可能不太愿意合作。
- .NET Framework本质上是在运行时动态编译的。这是.NET Framework的即时编译。这违反了Apple的许可协议和iPhone OS的运行原则。

鉴于运行在Microsoft .NET Framework上的代码是使用即时编译在运行时编译为机器代码，人们可能会预期为Mono编写的应用程序会有相同的行为，因此不适合在iPhone上运行。然而，Mono有一种技术允许应用程序提前编译，称为AOT技术。

.NET/Mono与iPhone的一个缺点是，.NET/Mono开发者无法将其.NET/Mono/C#知识应用到iPhone平台。如图1-1所示，.NET/Mono开发者无法针对iPhone开发的原因是它们是两个独立的实体。

![](img/8b5a616556444d23bb432b7d662a9d57_32_0.png)

### MonoTouch

2009年，Novell宣布并发布了MonoTouch，它允许.NET开发者使用C#创建原生iPhone应用程序。使用MonoTouch，应用程序会被编译为在iPhone上运行的可执行代码。这一点的重要性不容低估。.NET/Mono开发者可以通过MonoTouch针对iPhone进行开发。如图1-2所示。

MonoTouch如何实现这一点？它是否以某种方式允许Windows Forms应用程序被翻译或重新编译并部署到iPhone上？MonoTouch提供了一

![](img/8b5a616556444d23bb432b7d662a9d57_32_1.png)

